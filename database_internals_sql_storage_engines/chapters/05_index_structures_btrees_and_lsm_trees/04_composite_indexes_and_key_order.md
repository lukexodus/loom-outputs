## Composite Indexes and Key Order

### Advance Organizer

**Where you are:** Chapter 5, Index Structures. You can already search a one-column B+Tree. This unit puts two or more columns into the search key.

**Refreshers**

- **B+Tree search:** descend from the root using separator keys to one leaf, then follow the linked leaves along.
- **Logical order of a query:** `WHERE` filters rows before `ORDER BY` sorts them and `LIMIT` cuts the result.

**Problem solved:** real queries often filter on several columns and sort on one. A **composite index** is one index whose key has two or more columns. The column order decides how much of it a query has to read.

> [!question] Entry Prediction  
> A table of orders has 12 rows, written here as `(customer_id, order_day)`:  
> `(1,3) (1,9) (1,15) (2,2) (2,5) (2,11) (2,20) (3,1) (3,5) (3,11) (4,5) (4,18)`
>
> Index A sorts by customer, then day. Index B sorts by day, then customer. The query is `customer_id = 2 AND order_day BETWEEN 5 AND 11`.
>
> Both indexes give the same 2 rows. In each, how many entries lie in the stretch you must walk to be sure of finding them? Write two numbers before opening.

> [!check]- Answer & Why  
> **A: 2 entries. B: 6 entries.**
>
> In A, customer 2's entries sit together, sorted by day, so days 5 to 11 are `(2,5) (2,11)`.
>
> B, written as `(order_day, customer_id)`, is:  
> `(1,3) (2,2) (3,1) [(5,2) (5,3) (5,4) (9,1) (11,2) (11,3)] (15,1) (18,4) (20,2)`
>
> The day range is one block of 6, and customer 2's two entries are mixed with other customers inside it. The rows returned are the same, but the work differs.

---

### Concrete-to-Abstract Model

#### The concrete case

Here is Index A as a small B+Tree. `p1` to `p12` are just position labels. Each entry also holds a record id pointing to its row, omitted here.

```mermaid
flowchart TD
    R["Root: separators (2,5) and (3,5)"]
    R --> L1["Leaf 1: p1 (1,3), p2 (1,9), p3 (1,15), p4 (2,2)"]
    R --> L2["Leaf 2: p5 (2,5), p6 (2,11), p7 (2,20), p8 (3,1)"]
    R --> L3["Leaf 3: p9 (3,5), p10 (3,11), p11 (4,5), p12 (4,18)"]
    L1 <-. linked .-> L2
    L2 <-. linked .-> L3
```

Now flatten the leaves into one line and mark three filters:

- **Q-A:** `customer_id = 2`
- **Q-B:** `customer_id = 2 AND order_day BETWEEN 5 AND 11`
- **Q-C:** `order_day = 5`

```text
          p1  p2  p3  p4  p5  p6  p7  p8  p9 p10 p11 p12
customer   1   1   1   2   2   2   2   3   3   3   4   4
day        3   9  15   2   5  11  20   1   5  11   5  18

Q-A                   [============]
Q-B                       [====]
Q-C                        *               *       *
```

Q-A and Q-B each form **one unbroken block**. The database can descend to the start, walk right, and stop at the first entry that no longer fits. Q-C's matches are **scattered**. With only this simple walk, it has to read all 12 entries.

#### Idea 1: lexicographic key order

**Lexicographic** order means dictionary order. Compare the first column. Only if the first values **tie**, compare the second.

So `(2,20)` comes before `(3,1)`: 2 is less than 3, and the days never get compared. The day column is sorted only *within* one customer. Across the whole index it reads 3, 9, 15, 2, 5, …, which is not sorted.

#### Idea 2: leading-column prefix

A **leading-column prefix** is a run of index columns counted from the left without gaps. For an index on `(a, b, c)`, the prefixes are `(a)`, `(a, b)` and `(a, b, c)`. The columns `(b)` and `(b, c)` are not prefixes.

Fixing a prefix with `=` selects one unbroken block.

#### Idea 3: equality before range

A **range condition** is `<`, `<=`, `>`, `>=` or `BETWEEN`. A condition can do one of two jobs:

- **Narrow:** it moves where the walk starts or stops.
- **Check:** entries are walked anyway, then tested one by one.

> **Invariant (basic rule).** Reading index columns left to right, each `=` narrows and lets you continue. The first range narrows, and narrowing stops there. A column with no condition also stops it. Later conditions only check.

This matches the PostgreSQL manual: equalities on leading columns, plus inequalities on the first column lacking an equality, always limit the part of the index scanned. There is one PostgreSQL 18 refinement, covered below. [postgresql](https://www.postgresql.org/docs/current/interactive/indexes-multicolumn.html)

#### What about ORDER BY?

Inside a block where the earlier columns are fixed, entries are **already sorted by the next column**. If `ORDER BY` asks for that column, no separate sort step is needed. The database can walk forward (ascending) or backward (descending), and `LIMIT` lets it stop early.

This does not change the logical order of the query. The answer is still "filter, then sort, then cut". The index is simply a cheaper physical way to produce that same answer.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: mark the range

Index on `(customer_id, order_day)`.

```sql
SELECT * FROM orders
WHERE customer_id = 2 AND order_day BETWEEN 5 AND 11
ORDER BY order_day DESC;
```

| Step | Action | Why |
| --- | --- | --- |
| 1. Classify | `customer_id`: equality. `order_day`: range. | The two kinds behave differently. |
| 2. Walk the columns | Customer narrows. Day narrows. | Equality first, then the first range. |
| 3. Pick an end | Descending order, so start at `(2,11)`, which is `p6` in Leaf 2. | Start where the first output row is. |
| 4. Walk and stop | Read `p6`, `p5`. At `p4`, day 2 is below 5, so stop. | All earlier entries are smaller still. |
| 5. Sort needed? | No. | With customer fixed, days are in order. |

**Contrast:** `customer_id BETWEEN 2 AND 3 ORDER BY order_day`. The block is `p4` to `p10`, and its days read `2, 5, 11, 20, 1, 5, 11`. The order restarts at customer 3, so a sort step is required.

#### Worked example 2: choose the order from blank

```sql
WHERE customer_id = $1 AND order_day >= $2
ORDER BY order_day LIMIT 10
```

(`$1` and `$2` stand for values supplied later.)

1. **Equality columns go first:** `customer_id`. This pins one block.
2. **Then the range or sort column:** `order_day`. Here it is both, which is ideal.
3. **Result:** `(customer_id, order_day)`. It narrows, needs no sort, and stops after 10 entries. It also serves `customer_id` alone, because that is a prefix.

**When the range and sort columns differ,** say `customer_id = $1 AND amount > 100 ORDER BY order_day LIMIT 5`, you face a real trade-off:

- `(customer_id, order_day)` needs no sort, but `amount` cannot be tested from the index key. Rows are fetched and tested until 5 pass.
- `(customer_id, amount)` narrows to large orders, but they must then be sorted by day.

Which is cheaper depends on the data, so measure both.

#### Faded practice

A support-ticket index on `(team, priority, opened_day)`:

```text
p1 (app,1,4)    p2 (app,1,12)   p3 (app,2,7)    p4 (app,2,15)
p5 (net,1,3)    p6 (net,1,18)   p7 (net,2,6)    p8 (net,2,10)
p9 (net,2,14)   p10 (net,3,2)   p11 (net,3,11)  p12 (net,3,20)
```

> [!question] Faded Step  
> Use the basic rule. Give the positions walked, the positions returned, and whether a sort is needed.
>
> 1. `team='net' AND priority=2 AND opened_day >= 10`  
>    Classification is done for you: equality, equality, range. All three narrow. **You finish.**
> 2. `team='net' AND opened_day >= 10`
> 3. `team='net' AND priority=2 ORDER BY opened_day DESC LIMIT 1`

> [!check]- Answer & Why
>
> 1. **Walk `p8`–`p9`, return both.** The full key narrows to 2 entries. No ordering was requested.
> 2. **Walk `p5`–`p12` (8 entries), return `p6, p8, p9, p11, p12`.** `priority` has no condition, so narrowing stops after `team`. `opened_day` only checks, rejecting 3 entries.
> 3. **Walk `p9` only, return it, no sort.** The two equalities pin `p7`–`p9`, which is sorted by day. Walking backward, the first entry is the answer.

#### Run it: see both misconceptions fail

Use a disposable database and run this in `psql`. `generate_series` produces the numbers 1 to 200000, `setseed` makes the random days repeatable, and `VACUUM ANALYZE` refreshes the table facts PostgreSQL uses to pick a plan. The two `SET` lines keep the plans simple: no helper processes, and one plan shape from a later unit switched off.

```sql
DROP TABLE IF EXISTS lab_orders;
SELECT setseed(0.42);
CREATE TABLE lab_orders AS
SELECT g AS order_no,
       (g % 10000) + 1 AS customer_id,
       1 + floor(random() * 365)::int AS order_day,
       g % 4 AS region,
       repeat('x', 60) AS note
FROM generate_series(1, 200000) AS g;
CREATE INDEX lab_cust_day ON lab_orders (customer_id, order_day);
VACUUM ANALYZE lab_orders;
SET max_parallel_workers_per_gather = 0;
SET enable_bitmapscan = off;

-- Q1
EXPLAIN ANALYZE SELECT * FROM lab_orders
WHERE customer_id = 42 ORDER BY order_day DESC LIMIT 3;
-- Q2
EXPLAIN ANALYZE SELECT * FROM lab_orders WHERE order_day = 100;
-- Q3
EXPLAIN ANALYZE SELECT * FROM lab_orders
WHERE customer_id BETWEEN 42 AND 43 ORDER BY order_day LIMIT 3;
-- Q4, customer first
EXPLAIN ANALYZE SELECT * FROM lab_orders
WHERE customer_id = 42 AND order_day BETWEEN 100 AND 200
ORDER BY order_day;
-- Q4 again, day first (ROLLBACK restores the old index)
BEGIN;
DROP INDEX lab_cust_day;
CREATE INDEX lab_day_cust ON lab_orders (order_day, customer_id);
EXPLAIN ANALYZE SELECT * FROM lab_orders
WHERE customer_id = 42 AND order_day BETWEEN 100 AND 200
ORDER BY order_day;
ROLLBACK;
-- Q5
CREATE INDEX lab_region_no ON lab_orders (region, order_no);
EXPLAIN ANALYZE SELECT * FROM lab_orders WHERE order_no = 123456;
```

**How to read the plans**

- `Index Scan` means: walk an index, then fetch each matching row from the table.
- `Index Cond` lists the conditions handled using the index.
- `Index Searches` counts how many times the scan positioned itself in the tree.
- **Pages touched** is `shared hit` plus `read` on the top plan line.

These are measured results from PostgreSQL 18.4. Your timings will differ, and other versions may show other plans.

| Query | Plan shape | Searches | Pages |
| --- | --- | --- | --- |
| Q1 | Backward index scan, no sort | 1 | 6 |
| Q2 | `Seq Scan` of the whole table | none | 2688 |
| Q3 | `Sort` above an index scan | 1 | 43 |
| Q4, customer first | Index scan, no sort | 1 | 8 |
| Q4, day first | Index scan | 101 | 311 |
| Q5 | Index scan | 6 | 19 |

Q1 stopped after 3 rows. Q3 had to read all 40 matching rows and sort them before it could keep 3.

#### Misconception repair

❌ **"An index on `(a, b)` serves a filter on `b` alone just as well."**  
Q2 filters only on the second column, and PostgreSQL read the entire table. The matching days are spread across 10,000 customers' blocks, like Q-C in the drawing.

❌ **"Column order in a composite index does not matter."**  
Q4 returns the same 5 rows both ways, but touches 8 pages with customer first and 311 with day first.

The precise version: if *every* indexed column has `=`, either order gives one unbroken block for that query. Order still matters for ranges, for sorting, and for which *other* queries can use a prefix. The order you type conditions in `WHERE` does not matter, because `AND` gives the same result either way.

⚠️ **A reading trap:** in Q4 day-first, `customer_id = 42` appears in `Index Cond`. Appearing there does **not** prove that a condition narrowed the block. Check pages and searches too.

#### Boundary: skip scan in PostgreSQL 18+

**Skip scan** lets PostgreSQL get around a column that lacks an `=`. It internally tries each possible value of that column as if it were an equality, searching repeatedly so that it can jump over useless parts of the index. [postgresql](https://www.postgresql.org/docs/18/indexes-multicolumn.html)

- **Q5:** `region` has only 4 values, so a few searches (6 here) find `order_no` without reading the whole index.
- **Q4, day first:** it made 101 searches, matching the 101 days in the range. This beat walking the whole day block, but was still far worse than the right column order.
- **Q2:** with 10,000 customers, that many jumps would not pay off. The manual says skipping is generally used only when the skipped column has very few distinct values. [postgresql](https://www.postgresql.org/docs/18/indexes-multicolumn.html)

So the hand-drawn blocks show the **basic walk**. PostgreSQL 18 can sometimes do better, but skip scan is no reason to stop choosing the order carefully.

**Another limit:** `ORDER BY a ASC, b DESC` across several values of `a` cannot come from walking a plain `(a, b)` index in either direction. An index declared as `(a, b DESC)` can provide it.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> For an index on `(a, b)`, why are the entries with `a = 3 AND b = 7` together, while those with `b = 7` alone generally are not?

> [!check]- Answer & Why  
> Entries are sorted by `a`, and by `b` only among equal `a` values. Fixing `a = 3` gives one block that is sorted by `b`, so `b = 7` is a single run inside it. Without fixing `a`, each value of `a` has its own separate `b = 7` run, with other entries in between.

> [!question] 2. Design from blank  
> Table `messages(room_id, sender_id, sent_at, body)`.
>
> - **M1:** `WHERE room_id = $1 ORDER BY sent_at DESC LIMIT 20`
> - **M2:** `WHERE room_id = $1 AND sender_id = $2 AND sent_at >= $3 ORDER BY sent_at`
>
> (a) Choose the best index for each. (b) Why can't either index serve the other query equally well? (c) Now add **M3:** `WHERE sender_id = $1`. How could you change one index to help it without harming M2?

> [!check]- Answer & Why  
> **(a)** M1: `(room_id, sent_at)`. M2: `(room_id, sender_id, sent_at)`. Equalities come first, then the range and sort column.
>
> **(b)** Using M2's index for M1, `sender_id` sits between `room_id` and `sent_at`. Times restart for each sender, so the room's entries must be read and sorted before taking 20. Using M1's index for M2, room and time narrow and no sort is needed, but `sender_id` is not in the key, so other senders' rows are fetched and discarded.
>
> **(c)** Use `(sender_id, room_id, sent_at)`. M2 has equality on both leading columns, so it gets the same kind of block. M3 now has a leading-column prefix. Keep `(room_id, sent_at)` for M1.

> [!question] 3. Diagnose  
> An index is on `(created_day, account_id)`. The query `WHERE account_id = 9 AND created_day >= 100` returns 3 rows but touches thousands of pages, and both conditions appear in `Index Cond`. Explain the cause, propose a fix, and say how you would verify it.

> [!check]- Answer & Why  
> **Cause:** the range column comes first. Under the basic walk, `created_day` narrows only to "day 100 onward", and `account_id` is checked inside that large stretch. Skip scan may jump between days, but that can still take many searches.
>
> **Fix:** an index on `(account_id, created_day)`: equality first, then range.
>
> **Verify:** run `EXPLAIN ANALYZE` before and after, comparing pages touched and `Index Searches`. The rows returned must be identical. Check which other queries depend on the old index before removing it.

---

### Retention Anchors

**Core primitives**

- **Lexicographic key order:** sort by column 1, and use column 2 only to break ties.
- **Leading-column prefix:** columns taken from the left with no gaps.
- **Equality before range:** `=` columns first, then one range or sort column.

**Causal edges**

- Fixed prefix → one unbroken block → less to walk.
- Range or missing column → later conditions only check (basic rule).
- Earlier columns fixed → the next column is already sorted → no sort step, and `LIMIT` can stop early.

**Boundary conditions**

- PostgreSQL 18+ skip scan can help, mainly when the skipped column has few distinct values.
- When range and sort columns differ, neither order wins on all data.
- `Index Cond` alone does not show how much was read.

**Blank-page routine:** list the equality, range and sort columns → put equalities first → add the range or sort column → draw the block → check other queries' prefixes → measure.
