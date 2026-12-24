## Filtering and Aggregating with SQL

### Advance Organizer

**Goal.** Write a revenue-per-customer query without help, and work out its result by hand from six rows.

**Refresher (ch00.it02).** A table holds rows with typed columns, a primary key identifies each row, `INSERT`, `UPDATE` and `DELETE` change rows, and `NULL` means "unknown".

**When to use this procedure.** You have **many detail rows** (one per order) and want **fewer summary rows** (one per customer). This unit works with one table at a time.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Query | A question you send to the database. Its answer comes back as rows. |
| `SELECT ... FROM ...` | "Show these columns from this table." `*` means all columns. |
| Clause | One named part of a query, such as the `WHERE` part. |
| Aggregate function | A function that takes many values and returns one, such as a sum. |

**The data.** Here are six orders. In this unit, **revenue** means the total `amount` of orders whose status is `paid`.

| order_id | customer | status | amount |
| --- | --- | --- | --- |
| 1 | ana | paid | 40 |
| 2 | ben | paid | 25 |
| 3 | ana | cancelled | 90 |
| 4 | cy | paid | 15 |
| 5 | ben | paid | 35 |
| 6 | ana | paid | 20 |

> [!question] Entry Prediction  
> You want customers whose total is above 50. Predict two things.
>
> 1. What does this query do?
>
> 
>
```sql
SELECT customer, SUM(amount)
FROM orders
WHERE SUM(amount) > 50
GROUP BY customer;
```
>
> 2. You inserted order 1 first. Will `SELECT * FROM orders;` always list it first?

> [!check]- Answer & Why
>
> 1. It fails with `ERROR: aggregate functions are not allowed in WHERE`. `WHERE` judges **one row at a time**, before any rows have been added together, so no sum exists yet.
> 2. No. A table does not promise any row order. Only `ORDER BY` does. You will test this below.

---

### Conceptual Why + Worked Example

#### Set up the table

Open `psql` (the Postgres terminal program) and paste this. `TEMP` means the table disappears when you quit, `NOT NULL` means the column refuses `NULL`, and `--` starts a comment.

```sql
CREATE TEMP TABLE orders (
  order_id integer PRIMARY KEY,
  customer text    NOT NULL,
  status   text    NOT NULL,
  amount   integer NOT NULL    -- whole dollars, to keep hand arithmetic easy
);

INSERT INTO orders (order_id, customer, status, amount) VALUES
  (1, 'ana', 'paid',      40),
  (2, 'ben', 'paid',      25),
  (3, 'ana', 'cancelled', 90),
  (4, 'cy',  'paid',      15),
  (5, 'ben', 'paid',      35),
  (6, 'ana', 'paid',      20);
```

#### Step 1: `WHERE` filters rows

```sql
SELECT order_id, customer, amount
FROM orders
WHERE status = 'paid';   -- SQL compares with one = sign; text uses single quotes
```

**Why this works.** The database asks the condition of each row separately: "is your status `paid`?" A row survives only if the answer is **true**. Order 3 answers false, so it is removed from the result. It is still stored in the table.

Five rows survive: orders 1, 2, 4, 5 and 6.

**Why filter first.** If order 3 stayed in, its cancelled 90 would be counted as Ana's revenue.

#### Step 2: `GROUP BY` makes piles, an aggregate shrinks each pile

```sql
SELECT customer, SUM(amount) AS revenue   -- AS names the output column
FROM orders
WHERE status = 'paid'
GROUP BY customer;                        -- one pile per distinct customer
```

Picture the five surviving rows sorted into piles by hand:

| Pile (group) | Amounts in the pile | `SUM(amount)` |
| --- | --- | --- |
| ana | 40, 20 | 60 |
| ben | 25, 35 | 60 |
| cy | 15 | 15 |

**Why this works.** `GROUP BY customer` puts rows with the same customer together. Each pile then produces **exactly one output row**.

**Check yourself.** The pile totals must add up to the total of the surviving rows: $60 + 60 + 15 = 135 = 40 + 25 + 15 + 35 + 20$.

**You have built this before.** In ch00.it01 you used an accumulator loop. `GROUP BY` with `SUM` means one accumulator per customer:

```python
totals = {}                                  # one running total per customer
for row in orders:                           # each row is a dictionary
    if row["status"] == "paid":              # WHERE
        name = row["customer"]               # GROUP BY
        totals[name] = totals.get(name, 0) + row["amount"]   # SUM
for name, total in totals.items():
    if total > 50:                           # HAVING (Step 3)
        print(name, total)
```

`totals.get(name, 0)` reads the running total, or 0 if this name is new. The loop describes what the query **means**. Postgres may compute it another way. Python also prints these names in the order it first saw them, and SQL makes no such promise.

Other aggregates you will use:

| Aggregate | Returns, for each group |
| --- | --- |
| `COUNT(*)` | the number of rows |
| `COUNT(amount)` | the number of rows where `amount` is not `NULL` |
| `SUM(amount)` | the total, skipping `NULL`s |
| `MIN(amount)`, `MAX(amount)` | the smallest or largest value, skipping `NULL`s |
| `AVG(amount)` | the average of the non-`NULL` values |

#### Step 3: `HAVING` filters groups

```sql
SELECT customer, SUM(amount) AS revenue
FROM orders
WHERE status = 'paid'       -- question about one ROW
GROUP BY customer
HAVING SUM(amount) > 50     -- question about one GROUP
ORDER BY revenue DESC,      -- DESC: largest first
         customer;          -- breaks ties alphabetically
```

| customer | revenue |
| --- | --- |
| ana | 60 |
| ben | 60 |

**Why this works.** After grouping, each pile has a total, so now you can ask about it. Cy's 15 fails the test, and Cy's whole group is dropped.

**Why `ORDER BY` has two parts.** Ana and Ben tie at 60. Sorting by revenue alone would leave their relative order unspecified.

#### The order in which the query takes effect

You **write** `SELECT` first, but you should **reason** in this order:

```mermaid
flowchart TD
    A["FROM orders: 6 rows"] --> B["WHERE: tests each ROW, 5 rows remain"]
    B --> C["GROUP BY customer: 3 groups"]
    C --> D["HAVING: tests each GROUP, 2 groups remain"]
    D --> E["SELECT: builds one output row per group"]
    E --> F["ORDER BY: fixes the output order"]
```

This is the **logical** order, meaning the order that determines the answer. The database may physically do the work differently, but it must produce the result this order describes.

#### `WHERE` and `HAVING` ask different questions

| Condition added to the paid-orders query | Question asked | Result |
| --- | --- | --- |
| `WHERE ... AND amount > 50` | Is this **single order** above 50? | no rows |
| `HAVING SUM(amount) > 50` | Is this **customer's total** above 50? | ana, ben |

No single paid order exceeds 50, yet two customers do in total.

---

### Faded Example

A new table, `sales`. One paid amount was never recorded.

| sale_id | customer | status | amount |
| --- | --- | --- | --- |
| 1 | dee | paid | 30 |
| 2 | eli | paid | NULL |
| 3 | dee | paid | 45 |
| 4 | fay | refunded | 80 |
| 5 | eli | paid | 70 |
| 6 | fay | paid | 20 |

> [!question] Fill the blanks, then compute the result by hand  
> **Requirement:** for paid sales, show each customer's number of paid sales and revenue. Keep customers with revenue of **at least 70**, largest first, ties by name.
>
> 
>
```sql
SELECT customer,
       COUNT(*)  AS paid_sales,
       ________  AS revenue
FROM sales
WHERE ________
GROUP BY ________
HAVING ________
ORDER BY ________;
```
>
> Also answer: what would `COUNT(amount)` give for eli?

> [!check]- Answer & Why
>
> 
>
```sql
SELECT customer,
       COUNT(*)    AS paid_sales,
       SUM(amount) AS revenue
FROM sales
WHERE status = 'paid'
GROUP BY customer
HAVING SUM(amount) >= 70
ORDER BY revenue DESC, customer;
```
>
| customer | paid_sales | revenue |
| --- | --- | --- |
| dee | 2 | 75 |
| eli | 2 | 70 |
>
> - **`WHERE`** removes fay's refunded 80. Without it, fay would total 100 and appear at the top.
> - **`>=`** is required because "at least 70" includes 70. Using `>` would lose eli.
> - **`COUNT(amount)` for eli is 1**, while `COUNT(*)` is 2. The row exists, but its amount is unknown.
> - **Eli's 70 is only the known part.** `SUM` skipped the `NULL` silently. It did not learn that the missing amount was zero, so a real report should flag this row.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "Rows come back in the order I inserted them"

Test it on the `orders` table:

```sql
SELECT order_id FROM orders;                          -- likely 1,2,3,4,5,6
UPDATE orders SET amount = amount WHERE order_id = 1; -- no value changes
SELECT order_id FROM orders;                          -- likely 2,3,4,5,6,1
```

Postgres may store an updated row in a different place, and a plain `SELECT` may simply return rows as it finds them. Neither output above is guaranteed. `GROUP BY` does not guarantee sorted output either. **If order matters, write `ORDER BY`, with enough columns to break every tie.**

#### Misconception 2: "`WHERE` can filter on `SUM(amount)`"

It cannot. `WHERE` runs on rows, before groups exist. Conditions on aggregates go in `HAVING`.

#### Where else the procedure surprises you

| Situation | What happens | What to do |
| --- | --- | --- |
| A customer has no paid orders | They are **absent** from the result, not shown with 0. | Do not read "missing" as "a row with zero". |
| Every amount in a group is `NULL` | `SUM` returns `NULL`, not 0, and `HAVING SUM(amount) > 50` drops the group. | Check for missing amounts with `WHERE amount IS NULL`. |
| No rows match and there is **no** `GROUP BY` | You get one row: `COUNT(*)` is 0 and `SUM(amount)` is `NULL`. | Expect `NULL` for an empty sum. |
| `WHERE status <> 'cancelled'` (`<>` means "not equal") and a status is `NULL` | The row is dropped, because the comparison is unknown, not true. | Add `OR status IS NULL` if you want it kept. |
| `SELECT customer, order_id, SUM(amount) ... GROUP BY customer` | Error: `order_id` must be grouped or aggregated. Ana's pile has several IDs and no single one to show. | Remove it, or group by it if you really want one row per order. |
| `HAVING revenue > 50` in Postgres | Error: column `revenue` does not exist. | Repeat the expression: `HAVING SUM(amount) > 50`. |

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Write your answers before opening either key.

> [!question] Unassisted problem  
> Table `shop_orders`:
>
| order_id | customer | status | amount |
| --- | --- | --- | --- |
| 101 | gus | paid | 15 |
| 102 | hal | paid | 50 |
| 103 | gus | paid | 55 |
| 104 | ivy | cancelled | 200 |
| 105 | hal | pending | 40 |
| 106 | ivy | paid | 60 |
>
> Write a query for paid revenue per customer, keeping only customers whose revenue is **above 55**, largest first, ties by name. Then compute the result by hand, showing the surviving rows, the groups and the final output.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT customer, SUM(amount) AS revenue
FROM shop_orders
WHERE status = 'paid'
GROUP BY customer
HAVING SUM(amount) > 55
ORDER BY revenue DESC, customer;
```
>
> 1. **Rows surviving `WHERE`:** 101, 102, 103, 106. Cancelled and pending orders are not revenue under our definition.
> 2. **Groups:** gus = 15 + 55 = 70; hal = 50; ivy = 60. The check holds: $70 + 50 + 60 = 180$, the total of the paid rows.
> 3. **After `HAVING`:** hal is dropped.
>
| customer | revenue |
| --- | --- |
| gus | 70 |
| ivy | 60 |
>
> **Diagnose a wrong answer:**
>
> - Only ivy appeared: you probably filtered `amount > 55` in `WHERE`, which tests single orders.
> - Ivy shows 260: you left out the status filter.

> [!question] Transfer: a new setting  
> Table `readings` records machine checks:
>
| reading_id | device | level | temp |
| --- | --- | --- | --- |
| 1 | pump | error | 71 |
| 2 | fan | ok | 40 |
| 3 | pump | error | 88 |
| 4 | fan | error | NULL |
| 5 | pump | ok | 95 |
| 6 | valve | error | 60 |
>
> 1. Find devices with **at least 2 error readings**. Show each one's error count and highest error temperature, sorted by device name. Write the query and its result.
> 2. What happens if you move the `level = 'error'` test from `WHERE` into `HAVING`?
> 3. If the threshold were 1, what highest temperature would `fan` show?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```sql
SELECT device, COUNT(*) AS errors, MAX(temp) AS hottest_error
FROM readings
WHERE level = 'error'
GROUP BY device
HAVING COUNT(*) >= 2
ORDER BY device;
```
>
| device | errors | hottest_error |
| --- | --- | --- |
| pump | 2 | 88 |
>
> The pump's 95 is excluded because that reading was `ok`. Fan and valve have only one error each.
>
> **2.** Postgres raises an error saying `level` must appear in `GROUP BY` or be used in an aggregate function. A device's group can hold several levels, so "this group's level" has no single value.
>
> **3.** `NULL`. Fan's only error reading has an unknown temperature. The `ok` reading of 40 was already removed by `WHERE`.

---

### Retention Anchors

**Decision triggers**

| You want to... | Use |
| --- | --- |
| keep or discard individual rows | `WHERE` |
| get one result per customer, device or other category | `GROUP BY` with aggregates |
| keep or discard whole groups by a total or count | `HAVING` |
| get a specific output order | `ORDER BY` |

**Invariants (always true for these single-table queries)**

- `WHERE` is applied before grouping, and `HAVING` after it.
- With `GROUP BY`, each surviving group produces one output row.
- Before `HAVING`, the group sums add up to the total of the rows that passed `WHERE` (ignoring `NULL`s). Use this to check hand calculations.
- Without `ORDER BY`, row order is not guaranteed.

**Common traps**

- Putting `SUM(...)` in `WHERE`.
- Forgetting the business rule, such as `status = 'paid'`.
- Reading a `NULL` as zero.
- Trusting an order because it looked right once.

**One-line recall:** filter rows, make piles, summarize each pile, filter piles, then sort.
