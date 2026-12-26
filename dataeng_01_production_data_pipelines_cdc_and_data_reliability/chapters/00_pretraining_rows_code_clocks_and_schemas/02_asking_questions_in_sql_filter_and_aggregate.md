## Asking Questions in SQL: Filter and Aggregate

### Advance Organizer

**The incident.** A shop's dashboard reports more revenue than the finance team can find in the bank. No program crashed and no error appeared. A program that copies orders from the shop's database had tried again after a network hiccup (a **retry**), and one order landed in the copy twice.

To catch this, you need to ask a database precise questions. **SQL** (Structured Query Language) is the language for that, and one question written in it is called a **query**.

**Goal.** From a blank text file, write a query such as "revenue per day", then work out its result by hand.

**You already know** (from Tables, Rows and Keys): a table is a grid of rows and columns, a primary key is a column (or set of columns) that identifies each row uniquely, and a foreign key is a value that points to a key in another table. You also need ordinary decimal addition and comparison.

**Use this procedure when** you need to pick out some rows from one table, summarize them, or both.

| Idea | Question it answers |
| --- | --- |
| `SELECT` with `WHERE` | Which columns, and which rows? |
| Aggregate functions `COUNT`, `SUM`, `MAX` | How many, how much, what is the largest? |
| `GROUP BY` | The same summaries, but for each day or each customer |
| `ORDER BY` | In what order should the answer appear? |

**The data.** The shop's live database, which the application writes to as customers act, is called an **OLTP** (online transaction processing) database. Reports often read a separate copy. This is that copy, `orders_copy`:

| order_id | customer_id | order_date | status | amount (₱) | coupon_code |
| --- | --- | --- | --- | --- | --- |
| 104 | 7 | 2026-11-03 | paid | 250.00 | NULL |
| 101 | 3 | 2026-11-02 | paid | 400.00 | SAVE10 |
| 103 | 5 | 2026-11-02 | cancelled | 900.00 | NULL |
| 102 | 7 | 2026-11-02 | paid | 150.50 | *(empty text)* |
| 105 | 3 | 2026-11-03 | paid | 600.00 | SAVE10 |
| 104 | 7 | 2026-11-03 | paid | 250.00 | NULL |
| 106 | 9 | 2026-11-03 | paid | NULL | NULL |
| 107 | 5 | 2026-11-03 | pending | 80.00 | NULL |

`NULL` is SQL's marker for "no value recorded here". `customer_id` is a foreign key to a customers table that we don't need yet. In the live `orders` table, `order_id` is the primary key, so a second order 104 would be rejected. This copy was set up **without** that rule, which is why the duplicate got in.

> [!question] Entry Prediction  
> Someone writes this to get revenue per day. Read it as "for each date, add up the amounts."
>
> 
>
```sql
SELECT order_date, SUM(amount)
FROM orders_copy
GROUP BY order_date;
```
>
> Before opening the answer, write down two totals. Then list every reason they might not be real revenue. Which date will appear first?

> [!check]- Answer & Why
>
> - **2026-11-02:** 400.00 + 900.00 + 150.50 = **1450.50**
> - **2026-11-03:** 250.00 + 600.00 + 250.00 + 80.00 = **1180.00** (the `NULL` amount is skipped)
>
> The query runs without complaint, but it counts a cancelled order (900.00), a pending order (80.00) and order 104 twice. It also says nothing about the paid order whose amount is missing.
>
> **Which date comes first is not promised**, because the query has no `ORDER BY`.

### Conceptual Why + Worked Example

#### Step 1: Choose columns with `SELECT ... FROM`

```sql
SELECT order_id, amount     -- which columns to show
FROM orders_copy;           -- which table to read
```

Text after `--` is a note for humans, and the database ignores it. A semicolon ends the query. The result has all 8 rows, with 2 columns each. Writing `SELECT *` means "all columns".

**Rows do not come back in the order they were added.** A table promises no order. The database has a component, the query planner, that picks how to fetch the data, and it may pick a different route after the table grows or changes. You might see the same order a hundred times and a different one tomorrow.

If order matters, ask for it:

```sql
SELECT order_id, amount
FROM orders_copy
ORDER BY order_id;          -- smallest first; add DESC for largest first
```

The two rows for order 104 tie, so their order relative to each other is still not promised. Here they look identical, so you cannot tell.

#### Step 2: Keep rows with `WHERE`

```sql
SELECT order_id, status, amount
FROM orders_copy
WHERE status = 'paid'       -- test every row; keep it only if the test is true
ORDER BY order_id;
```

Put text values in single quotes. You can compare with `=`, `<>` (not equal), `>`, `>=`, `<` and `<=`.

By hand, cross out 103 (cancelled) and 107 (pending). **Six rows remain:** 101, 102, 104, 104, 105, 106.

Combine tests with `AND` (both must be true) or `OR` (at least one must be true).

#### Step 3: Handle `NULL`, which is neither zero nor empty text

`NULL` means the value is unknown or absent. Is an unknown coupon equal to `'SAVE10'`? The database cannot say yes or no, so the test gives a third result, **unknown**. `WHERE` keeps only rows where the test is **true**.

Test each of these against all 8 rows:

| Condition | Rows kept (order_id) | Why |
| --- | --- | --- |
| `coupon_code = ''` | 102 | Empty text is a real value with no characters |
| `coupon_code IS NULL` | 103, 104, 104, 106, 107 | `IS NULL` is the test for a missing value |
| `coupon_code = NULL` | none | Comparing with `NULL` always gives unknown |
| `coupon_code <> 'SAVE10'` | 102 | The five `NULL` rows are unknown, so they drop out |

The last line surprises most people. "Not SAVE10" silently loses every order with no recorded coupon.

Arithmetic behaves the same way: `NULL + 10` is `NULL`, not 10.

#### Step 4: Collapse many rows into one with aggregate functions

An **aggregate function** is a named calculation that reads many rows and returns one value.

```sql
SELECT COUNT(*)      AS paid_rows,         -- counts rows
       COUNT(amount) AS rows_with_amount,  -- counts non-NULL amounts
       SUM(amount)   AS revenue,           -- adds non-NULL amounts
       MAX(amount)   AS largest            -- largest non-NULL amount
FROM orders_copy
WHERE status = 'paid';
```

`AS` gives an output column a readable name.

| paid_rows | rows_with_amount | revenue | largest |
| --- | --- | --- | --- |
| 6 | 5 | 1650.50 | 600.00 |

The sum is 250.00 + 400.00 + 150.50 + 600.00 + 250.00 = 1650.50. The gap between 6 and 5 is a warning: one paid order has no amount. `SUM` will not tell you that.

#### Step 5: One summary per day with `GROUP BY`

`GROUP BY order_date` sorts the surviving rows into buckets, one per distinct date. Each aggregate then runs once **inside each bucket**.

```sql
SELECT order_date,
       COUNT(*)      AS paid_rows,
       COUNT(amount) AS rows_with_amount,
       SUM(amount)   AS revenue,
       MAX(amount)   AS largest
FROM orders_copy
WHERE status = 'paid'
GROUP BY order_date
ORDER BY order_date;
```

```mermaid
flowchart LR
    W["6 paid rows"] --> G1["Bucket 2026-11-02<br/>101: 400.00<br/>102: 150.50"]
    W --> G2["Bucket 2026-11-03<br/>104: 250.00<br/>105: 600.00<br/>104: 250.00 (copy)<br/>106: NULL"]
    G1 --> O1["One output row<br/>2, 2, 550.50, 400.00"]
    G2 --> O2["One output row<br/>4, 3, 1100.00, 600.00"]
```

| order_date | paid_rows | rows_with_amount | revenue | largest |
| --- | --- | --- | --- | --- |
| 2026-11-02 | 2 | 2 | 550.50 | 400.00 |
| 2026-11-03 | 4 | 3 | 1100.00 | 600.00 |

Check your hand work: 550.50 + 1100.00 = 1650.50, matching Step 4.

**Why the clauses work together this way.** A **clause** is one labelled part of a query. You write `SELECT` first, but reason about the query in this order:

```mermaid
flowchart LR
    A["1. FROM<br/>read the table"] --> B["2. WHERE<br/>keep true rows"]
    B --> C["3. GROUP BY<br/>make buckets"]
    C --> D["4. SELECT<br/>summarize each bucket"]
    D --> E["5. ORDER BY<br/>arrange the output"]
```

This is the order of **meaning**. The database may do the physical work differently, but the result must match. It explains why `WHERE SUM(amount) > 500` is an error: `WHERE` runs before any bucket or total exists.

#### Step 6: Question the data, not only the query

The query above is valid SQL, yet 1100.00 is too high. Group by the column that **should** be unique:

```sql
SELECT order_id, COUNT(*) AS copies
FROM orders_copy
GROUP BY order_id
ORDER BY copies DESC, order_id;   -- most copies first, then by id
```

The result starts with `104 | 2`. Every other id has 1. Now look at the suspects:

```sql
SELECT *
FROM orders_copy
WHERE order_id = 104;
```

Both rows match in every column. Counting order 104 once gives revenue for 2026-11-03 of 1100.00 − 250.00 = **850.00**, with order 106 still unknown. You have **detected** the problem. Repairing it in the pipeline comes later in the course.

### Faded Example

> [!question] Fill the blanks  
> For **2026-11-03 only**, show each customer's number of paid rows, revenue and largest amount, ordered by customer. Fill the five blanks, then compute the output by hand.
>
> 
>
```sql
SELECT customer_id,
       COUNT(*)    AS paid_rows,
       ____(amount) AS revenue,
       ____(amount) AS largest
FROM orders_copy
WHERE status = 'paid' AND ______________
________ customer_id
________ customer_id;
```

> [!check]- Answer & Why  
> The blanks are `SUM`, `MAX`, `order_date = '2026-11-03'`, `GROUP BY`, `ORDER BY`.
>
| customer_id | paid_rows | revenue | largest |
| --- | --- | --- | --- |
| 3 | 1 | 600.00 | 600.00 |
| 7 | 2 | 500.00 | 250.00 |
| 9 | 1 | NULL | NULL |
>
> - The date test belongs in `WHERE` because it decides which **rows** enter the buckets.
> - Customer 9 shows `NULL`, not 0. There was no known amount to add.
> - Customer 7's revenue is doubled by the duplicate, but `MAX` is unchanged. Repeating a value changes counts and sums, never the largest value.

### Boundary Conditions & Failure Modes

**A column that is neither grouped nor aggregated.** In `SELECT order_date, customer_id, SUM(amount) ... GROUP BY order_date`, one date has several customers, so which one should appear? PostgreSQL rejects this query. SQLite, among others, may silently show the value from one of the rows. As a beginner rule, put every plain selected column in `GROUP BY`.

**No rows match.** Without `GROUP BY`, `COUNT(*)` returns 0, while `SUM` and `MAX` return `NULL`. With `GROUP BY`, you get no output rows at all. A day with no paid orders is **missing** from your report, not shown as zero.

**Mixing `AND` with `OR`.** `AND` is applied before `OR`. Use parentheses to say what you mean: `WHERE order_date = '2026-11-03' AND (status = 'paid' OR status = 'pending')`.

**The data changes its spelling or meaning.** Suppose the application starts recording `PAID` instead of `paid`. In databases where text comparison is case-sensitive, such as PostgreSQL by default, `status = 'paid'` then drops those orders without any error. This is one form of **silent drift**: the data changes, and the reader's assumptions do not.

**Differences between database products.**

- Where `NULL` lands under `ORDER BY` differs: by default PostgreSQL puts it last in ascending order, while SQLite puts it first.
- Oracle Database treats empty text as `NULL`, unlike the behavior shown in Step 3.

**Large summaries on the live database.** Running them repeatedly competes with the application for the same machine. This is one reason reports read a copy, and why the copy must be checked.

### Exit Check (Unassisted Problem & Transfer)

Open a blank text file. Write your queries without looking above, but you may look at the data table.

> [!question] Unassisted problem  
> **A.** For all orders that are **not cancelled**, show per day: the number of rows, the number with an amount, the total amount and the largest amount. Put the newest day first. Compute the result.
>
> **B.** Write a query listing every row whose coupon is not `SAVE10`, **including** rows with no recorded coupon. How many rows result?

> [!check]- Answer & Why  
> **A.**
>
> 
>
```sql
SELECT order_date,
       COUNT(*)      AS row_count,
       COUNT(amount) AS rows_with_amount,
       SUM(amount)   AS total_amount,
       MAX(amount)   AS largest
FROM orders_copy
WHERE status <> 'cancelled'
GROUP BY order_date
ORDER BY order_date DESC;
```
>
| order_date | row_count | rows_with_amount | total_amount | largest |
| --- | --- | --- | --- | --- |
| 2026-11-03 | 5 | 4 | 1180.00 | 600.00 |
| 2026-11-02 | 2 | 2 | 550.50 | 400.00 |
>
> `DESC` puts the later date first. The total is not called revenue because it includes a pending order and a duplicate. An honest column name is part of a correct report.
>
> **B.**
>
> 
>
```sql
SELECT *
FROM orders_copy
WHERE coupon_code <> 'SAVE10' OR coupon_code IS NULL;
```
>
> **6 rows** (8 minus the two SAVE10 rows). Without the `IS NULL` part you would get only 1, because unknown is not true.

> [!question] Transfer: the check that passed  
> A ride service copies its trips into `trips_copy`. The source system reports 3 trips on each day, and the copy agrees.
>
| trip_id | trip_date | fare (₱) |
| --- | --- | --- |
| 1 | 2026-12-01 | 120.00 |
| 2 | 2026-12-01 | 95.00 |
| 3 | 2026-12-01 | 210.00 |
| 4 | 2026-12-02 | 130.00 |
| 5 | 2026-12-02 | 11500.00 |
| 6 | 2026-12-02 | 160.00 |
>
> **A.** Write one query that could expose a problem the row counts miss, and compute it.  
> **B.** What might have happened?  
> **C.** Describe a different fault that would also leave the row counts matching.

> [!check]- Answer & Why  
> **A.**
>
> 
>
```sql
SELECT trip_date, COUNT(*) AS trips, SUM(fare) AS total, MAX(fare) AS largest
FROM trips_copy
GROUP BY trip_date
ORDER BY trip_date;
```
>
| trip_date | trips | total | largest |
| --- | --- | --- | --- |
| 2026-12-01 | 3 | 425.00 | 210.00 |
| 2026-12-02 | 3 | 11790.00 | 11500.00 |
>
> **B.** One possibility is that the application began sending this fare in centavos, so 11500 means ₱115.00. The column name stayed the same while its meaning changed. This is a **hypothesis**: it could be a genuine long trip, so confirm it with the source record or its owner. If it is centavos, the day's true total is 130.00 + 115.00 + 160.00 = 405.00.
>
> **C.** One trip could be copied twice while another is lost, for example ids 4, 5, 5. The count is still 3. `GROUP BY trip_id` would expose the repeat, and comparing ids with the source would expose the missing trip.
>
> **Why this matters:** a matching row count shows only that the counts match. It does not show that the rows or their values are right. `MAX` catches this large jump, but it would miss a believable wrong value, such as 120.00 recorded as 210.00.

### Retention Anchors

**Decision triggers**

| The question says | Reach for |
| --- | --- |
| "only the ...", "where ..." | `WHERE` |
| "how many" | `COUNT` |
| "total" | `SUM` |
| "largest", "latest date" | `MAX` |
| "per ...", "for each ..." | `GROUP BY` |
| "sorted", "newest first" | `ORDER BY` |

**Invariants** (things that always hold)

- No `ORDER BY` means no promised order.
- `WHERE` keeps only rows whose condition is true.
- `COUNT(*)` counts rows. `COUNT(column)` counts non-`NULL` values.
- `GROUP BY` yields one output row per group.

**Error traps**

- Writing `= NULL` instead of `IS NULL`.
- Reading `NULL` as 0 or as empty text.
- Trusting a total without asking whether each real-world thing appears exactly once.
- Treating a matching row count as proof that the data is correct.

**Self-test habit:** before trusting a result, say aloud what **one input row** represents, what **one output row** represents, and which rows were left out.

**Next:** answering questions that need two tables at once, and why that can multiply rows.
