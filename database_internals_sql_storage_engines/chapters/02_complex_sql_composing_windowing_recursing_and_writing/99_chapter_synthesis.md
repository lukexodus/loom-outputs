## Chapter 2 Synthesis: Complex SQL: Composing, Windowing, Recursing and Writing

One question ties this chapter together: **what does one row mean at this step?** Ask it before you filter, join, aggregate, rank, recurse or write.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    G["Grain: what one row means"]

    SQ["Subqueries: value, list or table"]
    CO["Correlated subquery: reads the outer row"]
    EX["EXISTS / NOT EXISTS"]
    EV["For every: no requirement lacks a match"]
    CTE["CTE: named step"]
    FAN["Fan-out control: aggregate, then join"]
    WIN["Window: compute and keep rows"]
    FR["Frames, LAG, LEAD"]
    OUT["Filter a rank one level out"]
    REC["Recursive CTE: anchor, then newest rows"]
    CYC["Cycle guard"]
    WR["Write: preview, BEGIN, change, verify"]
    END["COMMIT or ROLLBACK"]

    SQ -->|"inner query refers outward"| CO
    CO -->|"only existence matters"| EX
    EX -->|"nest two negations"| EV
    SQ -->|"name a derived table"| CTE
    CTE -->|"makes each grain visible"| G
    G -->|"two child lists under one parent"| FAN
    G -->|"need detail beside a summary"| WIN
    WIN -->|"window order defines position"| FR
    WIN -->|"result not visible to same-level WHERE"| OUT
    CTE -->|"can supply the outer level"| OUT
    CTE -->|"step refers to itself"| REC
    REC -->|"data may loop"| CYC
    EX -->|"chooses target rows"| WR
    G -->|"one source row per target"| WR
    WR --> END
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| Scalar subquery vs `IN` | You compare with **one value** | You test membership in a **list** | `= (SELECT ...)` errors if two rows come back |
| `IN` vs join | You only filter the outer rows | You need columns from both sides | A join repeats the outer row once per match |
| `NOT IN` vs `NOT EXISTS` | The inner column cannot be `NULL` | You want a safe "no match exists" test | One inner `NULL` stops `NOT IN` from ever being true |
| Derived table vs CTE | A short step is used in one place | Named steps make the query readable | Assuming a CTE is always computed once and stored |
| `GROUP BY` vs window aggregate | You want one row per group | You want every row plus the group figure | `GROUP BY` collapses detail; a window keeps it |
| `ROW_NUMBER` vs `RANK` | You need exactly N rows | Tied rows should share a place | `ROW_NUMBER` without a tie-breaker picks arbitrarily among ties |
| `RANK` vs `DENSE_RANK` | Skip places after a tie | Count distinct values without gaps | "Top 3" returns different rows |
| `ROWS` vs `RANGE` | Each physical row is its own step | Peers should share one result | A tied running total jumps all at once |
| `LAG` vs running frame | You need one earlier row | You need to combine many rows | Missing `PARTITION BY` crosses groups |
| Ordinary join vs recursive CTE | The number of steps is fixed | The depth is unknown | Extra levels are silently missed |
| `UNION ALL` vs `UNION` in recursion | You want every path and the data cannot loop, or you guard it | You want each distinct row once | `UNION` will not stop a loop if a depth or path column keeps changing |
| `UPDATE ... FROM` vs `ON CONFLICT` | You change existing rows only | You insert or update | `UPDATE` silently skips missing targets |

### Interleaved Practice Set

Try each one before opening its answer.

> [!question] Problem 1: The cleanup that does nothing  
> `customers(customer_id, name)` and `orders(order_id, customer_id)`. Walk-in orders have a `NULL` `customer_id`, and at least one exists. A teammate wants to delete customers who never ordered:
>
> 
>
```sql
DELETE FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);
```
>
> What happens? Rewrite it and describe how you would run it safely.

> [!check]- Answer & Why  
> It deletes **0 rows**. For a customer with no orders, comparing against the `NULL` gives unknown, so `NOT IN` is not TRUE. For a customer with orders, it is FALSE.
>
> 
>
```sql
BEGIN;

-- preview
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
)
RETURNING c.customer_id, c.name;

-- compare with the preview, then COMMIT; or ROLLBACK;
```
>
> "No error" did not mean "correct". The row count was the clue.

> [!question] Problem 2: The strange running total  
> `orders(order_id, customer_id, order_date)` and `order_items(order_id, amount)`. Customer 1 has:
>
| order_id | order_date | item amounts |
| --- | --- | --- |
| 10 | 2026-03-01 | 100, 50 |
| 11 | 2026-03-01 | 30 |
| 12 | 2026-03-04 | 20 |
>
> You want **one row per customer per ordering day**, with the day total, running total and change from the previous ordering day. This was the first attempt:
>
> 
>
```sql
SELECT o.customer_id, o.order_date,
       SUM(i.amount) OVER (PARTITION BY o.customer_id
                           ORDER BY o.order_date) AS running_total
FROM orders o
JOIN order_items i ON i.order_id = o.order_id;
```
>
> What does it return, and how do you fix it?

> [!check]- Answer & Why  
> It returns **four rows**, one per item. The three rows dated 03-01 all show 180 because they are peers under the default `RANGE` frame. The 03-04 row shows 200.
>
> The window is not collapsing rows because windows never do. Change the grain first:
>
> 
>
```sql
WITH daily AS (
    SELECT o.customer_id, o.order_date, SUM(i.amount) AS day_total
    FROM orders o
    JOIN order_items i ON i.order_id = o.order_id
    GROUP BY o.customer_id, o.order_date
)
SELECT customer_id, order_date, day_total,
       SUM(day_total) OVER (PARTITION BY customer_id ORDER BY order_date
                            ROWS UNBOUNDED PRECEDING) AS running_total,
       day_total - LAG(day_total) OVER (PARTITION BY customer_id
                                        ORDER BY order_date) AS change
FROM daily
ORDER BY customer_id, order_date;
```
>
| order_date | day_total | running_total | change |
| --- | --- | --- | --- |
| 2026-03-01 | 180 | 180 | NULL |
| 2026-03-04 | 20 | 200 | -160 |
>
> No tie-breaker is needed because `(customer_id, order_date)` is now unique.

> [!question] Problem 3: Fully trained, at any depth  
> `employees(emp_id, name, manager_id)`: Ana (1, no manager), Ben (2, reports to 1), Cara (3, reports to 1), Dan (4, reports to 2).
>
> `required_courses(course_id)`: safety, privacy.
>
> `completions(emp_id, course_id)`: Ben has both, Cara has safety only, Dan has both.
>
> List everyone under Ana, at any depth, who completed **every** required course. The hierarchy has no cycles.

> [!check]- Answer & Why
>
> 
>
```sql
WITH RECURSIVE team AS (
    SELECT emp_id, name FROM employees WHERE manager_id = 1
  UNION ALL
    SELECT e.emp_id, e.name
    FROM team t
    JOIN employees e ON e.manager_id = t.emp_id
)
SELECT t.name
FROM team t
WHERE NOT EXISTS (
    SELECT 1 FROM required_courses r
    WHERE NOT EXISTS (
        SELECT 1 FROM completions c
        WHERE c.emp_id = t.emp_id
          AND c.course_id = r.course_id
    )
)
ORDER BY t.name;
```
>
> Result: **Ben, Dan**. Recursion builds the candidates, then the double `NOT EXISTS` tests each one. If `required_courses` were empty, Ben, Cara and Dan would all qualify.

> [!question] Problem 4: Two boxes of the same product  
> `products(product_id PRIMARY KEY, stock)` holds A = 10 and B = 5. `deliveries(product_id, qty)` holds A 3, A 4, B 2, C 6.
>
> 
>
```sql
UPDATE products p
SET stock = p.stock + d.qty
FROM deliveries d
WHERE p.product_id = d.product_id;
```
>
> What goes wrong? Write one statement that applies the whole delivery.

> [!check]- Answer & Why  
> There are two problems. A matches two source rows but is updated **once**, so it becomes 13 or 14, and you cannot rely on which. C has no target row, so it is ignored.
>
> 
>
```sql
INSERT INTO products AS p (product_id, stock)
SELECT product_id, SUM(qty)
FROM deliveries
GROUP BY product_id
ON CONFLICT (product_id) DO UPDATE
SET stock = p.stock + EXCLUDED.stock
RETURNING p.product_id, p.stock;
```
>
> Result: **A 17, B 7, C 6**. Grouping gives one source row per product. Without it, `ON CONFLICT DO UPDATE` raises an error because one command would affect the same row twice.
>
> Running this again would add the delivery again. An upsert is not automatically safe to repeat.

### Novel Transfer Challenge

> [!question] Food recall  
> Ingredient lot `F1` is contaminated. Lots are used to make other lots, and leftover product is sometimes reworked into an earlier stage.
>
> `lot_inputs(input_lot, output_lot)`, both `text`:
>
| input_lot | output_lot |
| --- | --- |
| F1 | D1 |
| F1 | D2 |
| D1 | B1 |
| D2 | B1 |
| B1 | D1 |
>
> `shipments(shipment_id, lot_id, store_id, ship_date, units)`:
>
| shipment_id | lot_id | store_id | ship_date | units |
| --- | --- | --- | --- | --- |
| 1 | D1 | S1 | 2026-05-03 | 10 |
| 2 | B1 | S1 | 2026-05-05 | 20 |
| 3 | B1 | S2 | 2026-05-04 | 15 |
| 4 | X9 | S2 | 2026-05-01 | 50 |
| 5 | F1 | S3 | 2026-05-06 | 15 |
| 6 | X9 | S4 | 2026-05-02 | 8 |
>
> `recall_notices(store_id PRIMARY KEY, units_affected, first_ship_date)` is for this recall only.
>
> 1. Save one notice per affected store. Rerunning after late shipment records arrive must not double-count.
> 2. Produce a call list ordered by affected units, where ties share a place.

> [!check]- Answer & Why  
> **Plan the grains:** one row per affected lot, then one row per affected store.
>
> 
>
```sql
BEGIN;

WITH RECURSIVE affected(lot_id) AS (
    SELECT 'F1'::text
  UNION
    SELECT li.output_lot
    FROM affected a
    JOIN lot_inputs li ON li.input_lot = a.lot_id
),
per_store AS (
    SELECT s.store_id,
           SUM(s.units) AS units_affected,
           MIN(s.ship_date) AS first_ship_date
    FROM shipments s
    WHERE EXISTS (SELECT 1 FROM affected a WHERE a.lot_id = s.lot_id)
    GROUP BY s.store_id
)
INSERT INTO recall_notices (store_id, units_affected, first_ship_date)
SELECT store_id, units_affected, first_ship_date
FROM per_store
ON CONFLICT (store_id) DO UPDATE
SET units_affected = EXCLUDED.units_affected,
    first_ship_date = EXCLUDED.first_ship_date
RETURNING *;

SELECT store_id, units_affected,
       RANK() OVER (ORDER BY units_affected DESC) AS call_place
FROM recall_notices
ORDER BY call_place, store_id;

-- verify both results, then COMMIT; or ROLLBACK;
```
>
| store_id | units_affected | first_ship_date | call_place |
| --- | --- | --- | --- |
| S1 | 30 | 2026-05-03 | 1 |
| S2 | 15 | 2026-05-04 | 2 |
| S3 | 15 | 2026-05-06 | 2 |
>
> **Why it works**
>
> - The affected lots are F1, D1, D2 and B1. The data loops from D1 to B1 and back.
> - `UNION` stops here because each row holds only `lot_id`, so a repeated lot is discarded. `UNION ALL` without a guard would not stop.
> - The upsert **replaces** totals with freshly calculated ones. Problem 4 **added** a new delivery to existing stock. Decide which meaning you need before writing `SET`.
> - A limit of this statement: if a corrected record removes a store from the recall, its old notice remains. An upsert does not delete.
