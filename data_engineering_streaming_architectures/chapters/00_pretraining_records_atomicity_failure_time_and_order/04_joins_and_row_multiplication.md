## Joins and Row Multiplication

### Advance Organizer

**Goal.** Before you run a query that combines two tables, you will predict exactly how many rows it returns, and you will catch a total that has been counted more than once.

**What you already have.** From ch00.it03: `WHERE` keeps rows, `GROUP BY` makes one output row per group, `SUM` and `COUNT` summarize rows, and `HAVING` filters groups.

**Link to ch00.it02.** A primary or unique key promises **at most one row per key value**. That promise tells you whether combining tables can copy rows.

**When this applies.** Use this procedure whenever a query, report or pipeline step puts two tables together. Combining tables this way is called a **join**.

#### The data

All SQL here is PostgreSQL. Paste this into `psql` in an empty practice database.

```sql
CREATE TABLE customers (customer_id int PRIMARY KEY, name text);
CREATE TABLE orders    (order_id int PRIMARY KEY, customer_id int, total int);
CREATE TABLE payments  (payment_id int PRIMARY KEY, order_id int, paid int);

INSERT INTO customers VALUES (1,'Ana'), (2,'Ben'), (3,'Cora');
INSERT INTO orders    VALUES (101,1,50), (102,1,30), (103,2,20);
INSERT INTO payments  VALUES (1,101,25), (2,101,25), (3,102,30),
                             (4,103,10), (5,103,10);
```

Ana has two orders, Ben has one, and Cora has none. Every order is fully paid, so both the order totals and the payments add up to 100.

> [!question] Entry Prediction  
> Write down both numbers before reading on.
>
> 1. If you list every real (customer, order) pair, how many rows do you get?
> 2. If you pair each order with each of its payments, then add up the `total` column, what do you get?

> [!check]- Answer & Why
>
> 1. **3 rows.** Ana contributes 2, Ben 1, and Cora 0, because she has no order to pair with.
> 2. **170, not 100.** Orders 101 and 103 each have two payments, so each of those orders appears twice and its `total` is added twice.

### Conceptual Why + Worked Example

#### Step 1: An inner join keeps matching pairs

A join builds wider rows out of pairs. The test written after `ON` is the **join condition**. A pair that passes it is a **match**. The table named before `JOIN` is the **left** table, and the one named after it is the **right** table.

An **inner join** outputs one row for every matching pair, and nothing else.

```sql
SELECT customers.name, orders.order_id, orders.total
FROM customers                       -- left table
INNER JOIN orders                    -- right table
  ON orders.customer_id = customers.customer_id;
```

`orders.total` means "the `total` column of `orders`". Plain `JOIN` means the same as `INNER JOIN`.

| Left row | Matching orders | Output rows |
| --- | --- | --- |
| Ana | 101, 102 | 2 |
| Ben | 103 | 1 |
| Cora | none | 0 |
| **Total** |  | **3** |

#### Step 2: A left join also keeps unmatched left rows

A **left join** (`LEFT JOIN`) outputs every matching pair. It then adds **one** row for each left row that had no match, with `NULL` in all the right-table columns.

Replace `INNER JOIN` with `LEFT JOIN` above and you get those 3 rows plus `Cora, NULL, NULL`, for **4 rows**.

#### Step 3: The same logic in Python

Each record is a dictionary, and `result` is an accumulator.

```python
def left_join(customers, orders):
    result = []
    for c in customers:                  # visit every left row
        found = False
        for o in orders:                 # test it against every right row
            if o["customer_id"] == c["customer_id"]:
                result.append((c["name"], o["order_id"]))  # one row PER match
                found = True
        if not found:                    # keep the unmatched left row once
            result.append((c["name"], None))
    return result
```

The `append` sits **inside** the inner loop, so one customer can produce many rows. Postgres may use a faster method, but it returns the same rows. This sketch assumes no key is missing, since Python and SQL treat missing values differently.

#### Step 4: Count rows before running

Count the matches for each left row, then add:

$$
\text{inner join rows} = \sum (\text{matches})
$$

$$
\text{left join rows} = \sum \max(\text{matches},\ 1)
$$

$\sum$ means "add this up over every left row". $\max(\text{matches}, 1)$ means an unmatched row still counts as 1.

#### Step 5: Join fan-out copies values

**Join fan-out** happens when one row matches several rows on the other side, so it appears several times in the result. All its values are copied along with it.

```sql
SELECT orders.order_id, orders.total, payments.payment_id, payments.paid
FROM orders
LEFT JOIN payments ON payments.order_id = orders.order_id;
```

```mermaid
flowchart LR
  O1["order 101, total 50"]
  O2["order 102, total 30"]
  O3["order 103, total 20"]
  O1 -->|payment 1| R1["101, total 50, paid 25"]
  O1 -->|payment 2| R2["101, total 50, paid 25"]
  O2 -->|payment 3| R3["102, total 30, paid 30"]
  O3 -->|payment 4| R4["103, total 20, paid 10"]
  O3 -->|payment 5| R5["103, total 20, paid 10"]
```

**Predict the count:** the matches are 2, 1 and 2, so there are $2+1+2 = 5$ rows.

**Check each sum:**

- `SUM(orders.total)` is $50+50+30+20+20 = 170$. This is **wrong**, because orders were copied.
- `SUM(payments.paid)` is $25+25+30+10+10 = 100$. This is **right**, because each payment appears exactly once.

The same result can give one correct sum and one inflated sum. Always ask: **"Does each row of the table I am summing appear only once?"**

#### Step 6: Fix it by summarizing first, then joining

Reduce `payments` to one row per order **before** the join. The query in parentheses below is used as a temporary table, and `AS per_order` names it.

```sql
SELECT SUM(orders.total)   AS ordered,
       SUM(per_order.paid) AS paid
FROM orders
LEFT JOIN (
    SELECT order_id, SUM(paid) AS paid
    FROM payments
    GROUP BY order_id            -- guarantees one row per order_id
) AS per_order
  ON per_order.order_id = orders.order_id;
```

Each order now matches at most one row. The join has 3 rows, and the result is `ordered = 100`, `paid = 100`.

#### Step 7: `ON` and `WHERE` act at different moments

```mermaid
flowchart LR
  A["ON decides which pairs match"] --> B["LEFT JOIN adds NULL-filled rows for unmatched left rows"] --> C["WHERE filters the joined rows"]
```

**Misconception: "A left join always keeps Cora, even if I filter the right table in `WHERE`."**

```sql
-- Query A: filter AFTER the join
SELECT customers.name, orders.order_id
FROM customers
LEFT JOIN orders ON orders.customer_id = customers.customer_id
WHERE orders.total > 25;

-- Query B: filter WHILE matching
SELECT customers.name, orders.order_id
FROM customers
LEFT JOIN orders ON orders.customer_id = customers.customer_id
                AND orders.total > 25;
```

| Query | Result | Why |
| --- | --- | --- |
| A | Ana 101, Ana 102 (**2 rows**) | Ben's total of 20 fails. Cora's `NULL > 25` is unknown, and `WHERE` keeps only true. |
| B | Ana 101, Ana 102, Ben `NULL`, Cora `NULL` (**4 rows**) | Ben's order does not count as a match, so Ben is kept as unmatched, like Cora. |

Both queries are valid. They answer different questions: A lists customers' large orders, while B lists **all** customers along with any large orders.

#### Step 8: A join can exceed both inputs

**Misconception: "A join never returns more rows than its larger input."**

```sql
CREATE TABLE contacts (email text PRIMARY KEY, customer_id int);
INSERT INTO contacts VALUES ('ana@work',1), ('ana@home',1),
                            ('ana@old',1),  ('ben@work',2);

SELECT orders.order_id, contacts.email
FROM orders
JOIN contacts ON contacts.customer_id = orders.customer_id;
```

Here `customer_id` repeats on **both** sides. For each value, multiply the left count by the right count:

| `customer_id` | Order rows | Contact rows | Output rows |
| --- | --- | --- | --- |
| 1 | 2 | 3 | 6 |
| 2 | 1 | 1 | 1 |
| **Total** | **3** | **4** | **7** |

Seven rows is more than either input.

### Faded Example

A shop records stock per product and one row per sale.

| `products`: product_id (primary key) | name | stock |
| --- | --- | --- |
| 1 | Mug | 10 |
| 2 | Pen | 40 |
| 3 | Bag | 5 |

| `sales`: sale_id (primary key) | product_id | qty |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 1 | 1 |
| 3 | 1 | 4 |
| 4 | 2 | 5 |

The report runs:

```sql
SELECT SUM(products.stock), SUM(sales.qty)
FROM products
LEFT JOIN sales ON sales.product_id = products.product_id;
```

> [!question] Fill the missing steps
>
> 1. One row means: one product, or one sale. *(done)*
> 2. `product_id` is unique in `products` but repeats in `sales`. *(done)*
> 3. Matches per product: Mug = 3, Pen = ____, Bag = ____
> 4. Left join rows = ____. Inner join rows would be ____.
> 5. `SUM(products.stock)` = ____ and `SUM(sales.qty)` = ____. Which is wrong?
> 6. Complete the fix:
>
> 
>
```sql
SELECT SUM(products.stock) AS stock, SUM(per_product.sold) AS sold
FROM products
LEFT JOIN (
    SELECT product_id, SUM(qty) AS sold
    FROM sales
    GROUP BY ________
) AS per_product
  ON ________________________;
```

> [!check]- Answer & Why  
> 3. Pen = **1**, Bag = **0**.  
> 4. Left join: $3+1+1 = $ **5**. Inner join: $3+1+0 =$ **4**. The left join keeps Bag once.  
> 5. Stock: $10 \times 3 + 40 + 5 =$ **75**. Sold: $2+1+4+5 =$ **12**. Stock is wrong (the true value is 55) because Mug's row was copied three times. Each sale appears once, so 12 is right.  
> 6. `GROUP BY product_id`, then `ON per_product.product_id = products.product_id`. Grouping leaves at most one row per product, so no product can be copied. The result is stock 55, sold 12.

### Boundary Conditions & Failure Modes

#### When does a left join keep the left row count?

**Only when each left row matches at most one right row.** A primary or unique key on the right table's join column guarantees this. Without that constraint, it may be true today and false after one extra `INSERT`.

If there is no such constraint, check the data:

```sql
SELECT order_id, COUNT(*)
FROM payments
GROUP BY order_id
HAVING COUNT(*) > 1;      -- any row returned can cause fan-out
```

This query returns orders 101 and 103. If a key spans two columns, uniqueness of the **pair** says nothing about either column alone, so joining on just one can still multiply rows.

#### Other cases that change the answer

| Situation | What happens |
| --- | --- |
| Join column is `NULL` | It matches nothing, not even another `NULL`. An inner join drops the row. A left join keeps it once if it is on the left. |
| You swap left and right | `customers LEFT JOIN orders` gives 4 rows. `orders LEFT JOIN customers` gives 3, since each order finds one customer. |
| `COUNT` after a left join | For Cora, `COUNT(*)` is 1 (the filled row), but `COUNT(orders.order_id)` is 0 (it skips `NULL`). |
| You want only unmatched rows | `WHERE orders.order_id IS NULL` returns Cora. This deliberately uses the filled-in `NULL`. |
| You want one row per payment | Fan-out is expected. It becomes a bug only when you treat copied values as separate facts. |

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers or running any SQL.

> [!question] Problem 1: Teams and members  
> `teams(team_id, name, budget)`, where `team_id` is the primary key: (1, Red, 100), (2, Blue, 200), (3, Green, 300).
>
> `members(member_id, team_id)`, where `member_id` is the primary key: (1, 1), (2, 1), (3, 1), (4, 3), (5, `NULL`).
>
> Give the row counts for:
>
> - (a) `teams JOIN members`
> - (b) `teams LEFT JOIN members`
> - (c) `members LEFT JOIN teams`
>
> All three join on `team_id`.
>
> - (d) What is `SUM(teams.budget)` over (b), and what is the true total budget?
> - (e) Add `WHERE members.member_id > 3` to (b). How many rows remain? How many if that test moves into `ON` with `AND`?

> [!check]- Answer & Why  
> Matches per team are Red 3, Blue 0, Green 1. Member 5 has a `NULL` key and matches nothing.
>
> - (a) $3+0+1 =$ **4**.
> - (b) $3+1+1 =$ **5**, because Blue is kept once.
> - (c) **5**. Every member appears once, since `team_id` is unique in `teams`. Member 5 is kept with `NULL` team columns.
> - (d) $100 \times 3 + 200 + 300 =$ **800**. The true total is **600**, because Red's budget was copied three times.
> - (e) In `WHERE`: **1 row** (Green with member 4). Blue's `NULL` fails the test. In `ON`: **3 rows** (Red with `NULL`, Blue with `NULL`, Green with member 4), because every team survives the left join.

> [!question] Transfer: A dashboard with two one-to-many tables  
> A dashboard joins each order to its items **and** its payments. These are new example tables:
>
> - `orders`: 101, 102 (`order_id` is the primary key)
> - `items(order_id, price)`: (101, 10), (101, 20), (101, 30), (102, 15)
> - `payments(order_id, paid)`: (101, 40), (101, 20)
>
> 
>
```sql
SELECT SUM(items.price), SUM(payments.paid)
FROM orders
LEFT JOIN items    ON items.order_id = orders.order_id
LEFT JOIN payments ON payments.order_id = orders.order_id;
```
>
> The second join applies to the **result** of the first. Predict the row count and both sums. Then write a query that returns the correct sums.

> [!check]- Answer & Why  
> **Rows:** order 101 has 3 items, and each of those 3 rows matches 2 payments, giving $3 \times 2 = 6$. Order 102 has 1 item and no payment, giving 1. The total is **7**.
>
> **Sums:**
>
> - Items: $(10+20+30) \times 2 + 15 =$ **135**. The true value is 75.
> - Paid: $(40+20) \times 3 =$ **180**. The true value is 60.
>
> **Both are wrong.** The payments copy the items, and the items copy the payments.
>
> **Fix:** reduce each table to one row per order before joining.
>
> 
>
```sql
SELECT SUM(per_items.item_value) AS item_value,
       SUM(per_payments.paid)    AS paid
FROM orders
LEFT JOIN (SELECT order_id, SUM(price) AS item_value
           FROM items GROUP BY order_id) AS per_items
  ON per_items.order_id = orders.order_id
LEFT JOIN (SELECT order_id, SUM(paid) AS paid
           FROM payments GROUP BY order_id) AS per_payments
  ON per_payments.order_id = orders.order_id;
```
>
> The result is **75** and **60**. Each join now matches at most one row, so the row count stays at 2.

### Retention Anchors

**Decision triggers**

- You see a `JOIN`: ask, "What does one row stand for on each side, and can the key repeat?"
- You see a `SUM` or `COUNT` after a join: ask, "Was the table I am measuring copied?"
- You see `LEFT JOIN` followed by `WHERE` on a right-table column: ask, "Did I mean to drop unmatched rows?"

**Invariants**

- Inner join rows equal the number of matching pairs.
- Left join rows equal matching pairs plus unmatched left rows.
- At most one match per left row means a left join keeps the left row count.

**Error traps**

- One correct sum does not prove the other sums in the same query are correct.
- Do not "repair" an inflated total with `SUM(DISTINCT ...)`, which adds each different **value** once. Two separate orders worth 50 would be counted as one.
- Compare a joined total with the total taken directly from the source table. If they differ, find out whether rows were copied or dropped.
