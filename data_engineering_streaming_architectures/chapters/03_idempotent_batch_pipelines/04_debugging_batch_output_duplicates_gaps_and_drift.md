## Debugging Batch Output: Duplicates, Gaps, and Drift

### Advance Organizer

**Goal.** Given wrong totals from a batch job, find which rows are wrong, explain why, repair the job, and show that the repair works.

**When to use this.** A job read a slice of data, wrote a table, and someone doubts the numbers. You also use it before trusting a new job.

**Words used throughout**

| Term | Meaning |
| --- | --- |
| Source | The table you treat as the truth for this check |
| Target | The table the job writes |
| Drift | The target's numbers no longer agree with the source |
| Gap | A row that should be in the target but is missing |
| Exit code | The number a program returns when it ends. `0` means "no error was reported" |

**Refreshers**

- **Idempotent write:** running the job again on the same input leaves the same output, for example by replacing one day's slice or upserting by key.
- **Join multiplication (fan-out):** a join produces one output row per matching pair, so one input row with two matches appears twice.
- **Event design:** each record needs an identity, an event time, and a **grain**, meaning what one row stands for.

Your tools are ones you already know: `WHERE`, `GROUP BY`, `HAVING`, inner join, and left join.

**Three new tools**

1. **Run-twice test:** run the job twice on the same input and compare the two outputs.
2. **Uniqueness check at the declared grain:** ask whether any key appears more often than the grain allows.
3. **Source-to-target reconciliation:** compare the output against the source, first by totals and then key by key.

> [!question] Entry Prediction  
> A nightly job ends with exit code `0`. The source has 4 orders for the day, and the target has 4 rows for that day. Which can you conclude?
>
> - (a) The data is correct.
> - (b) No order is missing.
> - (c) No order is counted twice.
> - (d) None of these.

> [!check]- Answer & Why  
> **(d).** An exit code reports how the program ended, not what the table contains. A row count says how many rows exist, not which ones. If one order is missing and another is stored twice, the count is still 4. The worked example shows exactly this.

---

### Conceptual Why + Worked Example

#### The situation

The table `fact_sales` has the declared grain **one row per order**. A job loads the orders for 2026-12-20 (UTC). It runs a query, then inserts the rows one at a time:

```python
for row in rows_from(query):     # query filters orders to one day
    try:
        insert_and_commit(row)   # blind append: always adds a row
    except TimeoutError:         # no acknowledgement: did it commit?
        insert_and_commit(row)   # try again
```

The job exits with code `0`, because the code caught the timeout and carried on. Finance says the day's total is wrong.

#### Lab setup (PostgreSQL)

Run all the blocks in one `psql` session. `TEMP` tables disappear when you disconnect. `TIMESTAMPTZ` is a column type that stores a UTC instant.

```sql
SET timezone = 'UTC';

CREATE TEMP TABLE orders (order_id int, ordered_at timestamptz, amount int);
INSERT INTO orders VALUES
  (101, '2026-12-20 00:00:00+00',   100),
  (102, '2026-12-20 09:15:00+00',   250),
  (103, '2026-12-20 17:40:00+00',   400),
  (104, '2026-12-20 23:59:59.5+00',  50),
  (105, '2026-12-21 00:00:00+00',   900);

CREATE TEMP TABLE fact_sales
  (order_id int, ordered_at timestamptz, amount int, sales_date date);

-- What the job did
INSERT INTO fact_sales
SELECT order_id, ordered_at, amount, DATE '2026-12-20'
FROM orders
WHERE ordered_at >= '2026-12-20 00:00:00+00'
  AND ordered_at <= '2026-12-20 23:59:59+00';

-- The retry: the first insert of order 103 had in fact committed
INSERT INTO fact_sales
SELECT order_id, ordered_at, amount, DATE '2026-12-20'
FROM orders WHERE order_id = 103;
```

#### The procedure at a glance

```mermaid
flowchart TD
    C["0. Write the contract: grain, interval, source"] --> R["1. Compare totals: source vs target"]
    R --> U["2. Uniqueness check at the declared grain"]
    U --> K["3. Compare key by key, in both directions, then compare values"]
    K --> A["4. Explain the whole difference, row by row"]
    A --> F["5. Fix the cause and rebuild the slice"]
    F --> T["6. Run-twice test, then repeat steps 1 to 3"]
```

Do steps 1 to 3 even if an earlier one looks clean, because each one sees different defects.

#### Step 0: Write the contract

- **Grain:** one row per `order_id`.
- **Interval:** `[2026-12-20 00:00, 2026-12-21 00:00)` in UTC. The interval is half-open: the start is included and the end is excluded.
- **Source:** `orders`.

*Why:* "wrong" only means something when compared with a stated expectation. Write it from the business definition, **not by copying the job's `WHERE` clause**. A copied filter repeats the job's mistake and then agrees with it.

#### Step 1: Compare totals

```sql
SELECT COUNT(*), SUM(amount) FROM orders
WHERE ordered_at >= '2026-12-20 00:00+00'
  AND ordered_at <  '2026-12-21 00:00+00';     -- 4 rows, 800

SELECT COUNT(*), SUM(amount) FROM fact_sales
WHERE sales_date = DATE '2026-12-20';          -- 4 rows, 1150
```

*Why:* totals are cheap and tell you that something is wrong and by how much (here +350). They do not tell you which rows. Note that the **counts match** while the sum is far off.

#### Step 2: Uniqueness check at the declared grain

```sql
SELECT order_id, COUNT(*)
FROM fact_sales
GROUP BY order_id
HAVING COUNT(*) > 1;                           -- 103 | 2
```

*Why:* the grain promises one row per order, so this query must return nothing. Now look at the copies:

```sql
SELECT * FROM fact_sales WHERE order_id = 103; -- two identical rows
```

Identical rows fit a repeated append. This job has no join, so the retry is the cause. An acknowledgement timeout does not tell you whether the insert failed.

#### Step 3: Compare key by key

**Missing keys** (in the source, not in the target). A left join keeps every source row. Where no target row matches, the target columns are `NULL`.

```sql
SELECT o.order_id, o.amount
FROM orders o
LEFT JOIN fact_sales f
  ON f.order_id = o.order_id AND f.sales_date = DATE '2026-12-20'
WHERE o.ordered_at >= '2026-12-20 00:00+00'
  AND o.ordered_at <  '2026-12-21 00:00+00'
  AND f.order_id IS NULL;                      -- 104 | 50
```

**Extra keys** (in the target, not in the source). Swap the direction. The source's time filter goes in `ON`, so that it decides what counts as a match.

```sql
SELECT f.order_id, f.amount
FROM fact_sales f
LEFT JOIN orders o
  ON o.order_id = f.order_id
 AND o.ordered_at >= '2026-12-20 00:00+00'
 AND o.ordered_at <  '2026-12-21 00:00+00'
WHERE f.sales_date = DATE '2026-12-20'
  AND o.order_id IS NULL;                      -- no rows
```

**Different values** for the same key. `IS DISTINCT FROM` means "not equal", and it also notices when only one side is `NULL`.

```sql
SELECT f.order_id, f.amount, o.amount
FROM fact_sales f
JOIN orders o ON o.order_id = f.order_id
WHERE f.sales_date = DATE '2026-12-20'
  AND f.amount IS DISTINCT FROM o.amount;      -- no rows
```

#### Step 4: Explain the whole difference

$$
1150 - 800 = \underbrace{(+400)}_{\text{extra copy of 103}} + \underbrace{(-50)}_{\text{missing 104}} = 350
$$

*Why:* if part of the difference is unexplained, there is another defect you have not found.

Order 104 happened at `23:59:59.5`. The job's end condition, `<= 23:59:59`, stops half a second before the day ends.

| Order | Time | `<= 23:59:59` | `<= next midnight` | `< next midnight` |
| --- | --- | --- | --- | --- |
| 101 | day start, `00:00:00` | in | in | in |
| 104 | `23:59:59.5` | **lost** | in | in |
| 105 | next day, `00:00:00` | out | **in, and in the next day too** | out |

Only the half-open form puts every instant in exactly one day.

#### Step 5: Fix the job and rebuild the slice

```sql
BEGIN;
DELETE FROM fact_sales WHERE sales_date = DATE '2026-12-20';
INSERT INTO fact_sales (order_id, ordered_at, amount, sales_date)
SELECT order_id, ordered_at, amount, DATE '2026-12-20'
FROM orders
WHERE ordered_at >= TIMESTAMPTZ '2026-12-20 00:00:00+00'
  AND ordered_at <  TIMESTAMPTZ '2026-12-21 00:00:00+00';
COMMIT;
```

*Why:* `BEGIN ... COMMIT` makes the delete and insert one all-or-nothing change. Retrying the whole block replaces the slice instead of adding to it, and it also removes the old duplicate.

#### Step 6: Run-twice test

Run the Step 5 block. Save the result. Run the block again. Then compare:

```sql
CREATE TEMP TABLE after_run_1 AS SELECT * FROM fact_sales;
-- run the Step 5 block again here
SELECT * FROM fact_sales  EXCEPT ALL SELECT * FROM after_run_1;  -- no rows
SELECT * FROM after_run_1 EXCEPT ALL SELECT * FROM fact_sales;   -- no rows
```

`A EXCEPT ALL B` returns the rows of A that B cannot account for, counting copies. You need both directions. Finally, repeat steps 1 to 3: totals are 4 and 800, and there are no duplicate, missing, or extra keys.

*Why both kinds of check:* the run-twice test shows the job is **repeatable**. Reconciliation shows the output **agrees with the source**. A job can be repeatably wrong.

#### Which check sees which defect

| Defect | Run-twice | Uniqueness | Missing/extra keys | Totals |
| --- | --- | --- | --- | --- |
| Blind append, job rerun | **Catches** | **Catches** | Misses | **Catches** |
| Join fan-out in a delete-and-insert job | Misses | **Catches** | Misses | **Catches** |
| Wrong interval in a delete-and-insert job | Misses | Misses | **Catches** | May catch |
| Source itself is wrong | Misses | Misses | Misses | Misses |

**Two misconceptions, refuted**

- *"Exit code 0 means the data is correct."* This job exited `0` with one duplicate and one gap.
- *"Matching row counts prove the output is right."* Source and target both had 4 rows, and the total was 44% too high.

---

### Faded Example

A second job reports sales by city. `dim_customer` is a versioned dimension: each row is valid during `[valid_from, valid_to)`. Customer `c1` moved from Cebu to Davao on 2026-06-01.

```sql
CREATE TEMP TABLE shop_orders
  (order_id int, customer_id text, ordered_at timestamptz, amount int);
INSERT INTO shop_orders VALUES
  (201, 'c1', '2026-12-22 08:00+00', 300),
  (202, 'c2', '2026-12-22 10:00+00', 120),
  (203, 'c1', '2026-12-22 15:00+00',  80);

CREATE TEMP TABLE dim_customer
  (customer_id text, city text, valid_from timestamptz, valid_to timestamptz);
INSERT INTO dim_customer VALUES
  ('c1', 'Cebu',   '2026-01-01+00', '2026-06-01+00'),
  ('c1', 'Davao',  '2026-06-01+00', '9999-01-01+00'),
  ('c2', 'Iloilo', '2026-01-01+00', '9999-01-01+00');

CREATE TEMP TABLE fact_city_sales
  (order_id int, city text, amount int, sales_date date);

-- The job
BEGIN;
DELETE FROM fact_city_sales WHERE sales_date = DATE '2026-12-22';
INSERT INTO fact_city_sales
SELECT o.order_id, d.city, o.amount, DATE '2026-12-22'
FROM shop_orders o
JOIN dim_customer d ON d.customer_id = o.customer_id
WHERE o.ordered_at >= TIMESTAMPTZ '2026-12-22 00:00+00'
  AND o.ordered_at <  TIMESTAMPTZ '2026-12-23 00:00+00';
COMMIT;
```

> [!question] Fill the missing steps  
> **A.** Will this job pass the run-twice test? Why?
>
> **B.** Complete the uniqueness check and predict its result.
>
> 
>
```sql
SELECT order_id, COUNT(*) FROM fact_city_sales
GROUP BY ______ HAVING ______;
```
>
> **C.** Predict the target's row count and sum, then account for the difference from the source.
>
> **D.** Complete the join.
>
> 
>
```sql
JOIN dim_customer d ON d.customer_id = o.customer_id
 AND ______
 AND ______
```

> [!check]- Answer & Why  
> **A. Yes, it passes.** It deletes and reinserts the same slice from the same input, so it produces the same wrong rows every time.
>
> **B.** `GROUP BY order_id HAVING COUNT(*) > 1` returns `201 | 2` and `203 | 2`. Both belong to `c1`, which has two dimension rows.
>
> **C.** The target has 5 rows summing to 880. The source has 3 rows summing to 500. The difference of 380 is one extra copy of 201 (300) plus one extra copy of 203 (80).
>
> **D.**
>
> 
>
```sql
 AND o.ordered_at >= d.valid_from
 AND o.ordered_at <  d.valid_to
```
>
> This as-of join picks the one version that was valid when the order happened. After rerunning, you get 3 rows, 500, and `c1` under Davao.
>
> **Why not `SELECT DISTINCT`?** The two copies have different cities, so `DISTINCT` keeps both. It would hide nothing and fix nothing.
>
> **Check for gaps too.** An inner join drops any order with no valid dimension version. After changing a join condition, rerun the missing-key query.

---

### Boundary Conditions & Failure Modes

**Reconciliation is only as trustworthy as the source you compare against.** A match means "the target agrees with this source", not "the target is true".

| Situation | What you see | What to do |
| --- | --- | --- |
| Source rows are updated or deleted after the run | Differences that the job did not cause | Compare against the saved, immutable input slice of that run |
| Rows arrive late, after the run | Missing keys, even with correct code | Rerun that slice, and decide how long to wait for late data |
| Source already lost or duplicated rows | Every check passes | Compare with an independent total from further upstream |
| Job writes a load time or random ID | Run-twice reports differences | Exclude load times from the comparison. Make IDs stable |
| Run-twice on a live table with a non-idempotent job | The test itself damages data | Test on a scratch copy |
| A key is `NULL` | Key joins never match it, because `NULL = NULL` is not true | Check for `NULL` keys first |
| Grain is one row per order **line** | Checking `order_id` flags valid rows | Group by `order_id, line_no` |
| Measure is not additive, such as a percentage | Its sum is meaningless | Reconcile the numbers it is calculated from |
| Money stored as floating point | Sums may differ in the last digits | Use integers or `NUMERIC` |

**About unique constraints.** If your database can enforce a unique key on the target, declare it. A silent duplicate then becomes a visible error. It still cannot detect gaps or wrong values, and many analytical table systems do not enforce such keys.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the report everyone signed off  
> A shop defines a **business date** as a calendar day in `Asia/Manila` (UTC+8). The report for 2026-12-23 is doubted.
>
> 
>
```sql
CREATE TEMP TABLE pos_orders (order_id int, ordered_at timestamptz, amount int);
INSERT INTO pos_orders VALUES
  (301, '2026-12-22 17:00+00', 500),
  (302, '2026-12-23 03:00+00', 200),
  (303, '2026-12-23 12:00+00', 300),
  (304, '2026-12-23 18:00+00', 500);

CREATE TEMP TABLE fact_manila_sales
  (order_id int, amount int, sales_date date);

BEGIN;
DELETE FROM fact_manila_sales WHERE sales_date = DATE '2026-12-23';
INSERT INTO fact_manila_sales
SELECT order_id, amount, DATE '2026-12-23'
FROM pos_orders
WHERE ordered_at >= TIMESTAMPTZ '2026-12-23 00:00+00'
  AND ordered_at <  TIMESTAMPTZ '2026-12-24 00:00+00';
COMMIT;
```
>
> A teammate reports: exit code `0`, run-twice passes, no duplicate keys, and "reconciled: 3 rows and 1000 on both sides". Their source query used the job's `WHERE` clause.
>
> 1. Is the report correct?
> 2. Write queries that prove your answer, key by key.
> 3. Fix the job. Which dates need rebuilding?

> [!check]- Answer & Why  
> **1. No.** Manila date 2026-12-23 is `[2026-12-22 16:00, 2026-12-23 16:00)` in UTC. Order 301 is missing, and order 304 belongs to 12-24. Both are worth 500, so **count and sum match even against the correct source interval**.
>
> **2.** `TIMESTAMP '...' AT TIME ZONE 'Asia/Manila'` reads a clock time as Manila time and returns the matching UTC instant.
>
> 
>
```sql
-- Missing: returns 301
SELECT o.order_id FROM pos_orders o
LEFT JOIN fact_manila_sales f
  ON f.order_id = o.order_id AND f.sales_date = DATE '2026-12-23'
WHERE o.ordered_at >= TIMESTAMP '2026-12-23 00:00' AT TIME ZONE 'Asia/Manila'
  AND o.ordered_at <  TIMESTAMP '2026-12-24 00:00' AT TIME ZONE 'Asia/Manila'
  AND f.order_id IS NULL;

-- Extra: returns 304
SELECT f.order_id FROM fact_manila_sales f
LEFT JOIN pos_orders o
  ON o.order_id = f.order_id
 AND o.ordered_at >= TIMESTAMP '2026-12-23 00:00' AT TIME ZONE 'Asia/Manila'
 AND o.ordered_at <  TIMESTAMP '2026-12-24 00:00' AT TIME ZONE 'Asia/Manila'
WHERE f.sales_date = DATE '2026-12-23' AND o.order_id IS NULL;
```
>
> **3.** Replace the job's two time bounds with the Manila-based expressions above, then rerun. Rebuild **every date built with the old bounds**, not only 12-23. For example, order 301 would have been filed under 12-22, and 304 belongs under 12-24.
>
> **Why the teammate was misled:** copying the filter compared the job with itself. The run-twice and uniqueness checks cannot see a wrong interval in this job.

> [!question] Transfer: all green, still short  
> After your fix, every check passes: 3 orders totalling 1000. The card payment provider's statement for the same shop shows 4 payments totalling 1450. All sales at this shop are paid by card. What have your checks proved, and what do you do next?

> [!check]- Answer & Why  
> **Proved:** the target agrees with `pos_orders` for the interval you chose. **Not proved:** that `pos_orders` holds every sale.
>
> **Next:**
>
> 1. Confirm the statement uses the same business-date boundaries, and check how it treats refunds and fees.
> 2. Match payments to orders by a shared transaction ID, if one exists.
> 3. Find the unmatched payment, and trace where its order was lost on the way into `pos_orders`.
> 4. Repair the load, then rebuild the affected slice.
>
> Do not insert a 450 row by hand into the target. It would hide the loss, and the next rebuild would delete it.

---

### Retention Anchors

**Decision triggers**

| You notice | Do first |
| --- | --- |
| Total too high | Uniqueness check at the grain |
| Total too low | Missing-key query |
| Numbers change on every rerun | Look for blind appends, or input that was not held fixed |
| Trouble near the start or end of a day | Check half-open bounds and the time zone |
| Totals match but someone still doubts them | Compare key by key and value by value |

**Invariants**

- One declared grain, so one row per key.
- Intervals are `[start, end)`: every instant belongs to exactly one slice.
- Same input and same interval give the same output.
- Every unit of a difference has a named row behind it.

**Error traps**

- Trusting exit code `0`.
- Trusting matching counts, or even matching counts and sums.
- Copying the job's filter into the reconciliation query.
- Hiding fan-out with `DISTINCT` instead of fixing the join.
- Treating a passed run-twice test as proof of correctness.
- Treating a matched source as proof that the source is right.
