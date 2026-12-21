## Fix It and Prove It

### Advance Organizer

**Goal.** Take a slow query you have already diagnosed, apply the smallest change that addresses the cause, and prove three things: **the results did not change**, **the plan got better**, and **you know what the change costs**.

**What you bring.**

- From *Diagnosing a Bad Plan*: find the first large gap between estimated and actual rows, and the nodes that waste work.
- From *PostgreSQL Row and Table Locks*: two lock modes can be compatible (both proceed) or conflicting (one waits in a queue).

**When this applies.** One particular statement is slow, and its `EXPLAIN (ANALYZE, BUFFERS)` output shows why.

**Four new terms**

| Term | Plain meaning |
| --- | --- |
| **Query rewrite** | Different SQL text that asks the *same question*, so it returns the same rows in every possible case, but can run more cheaply |
| **Evidence-based index** | An index built to remove a specific waste you can point to in a plan |
| **Extended statistics** | Extra information that `ANALYZE` collects about how columns behave *together* |
| **Before/after verification** | A record comparing results, plan and cost before and after the change |

> [!question] Entry Prediction  
> A query asks for orders placed on 15 March:  
> `WHERE date_trunc('day', created_at) = timestamp '2026-03-15'`  
> It takes 61 ms. A colleague changes it to  
> `WHERE created_at BETWEEN '2026-03-15' AND '2026-03-16'`  
> and it takes 0.27 ms. `created_at` is indexed. Would you ship this? What would you check first?

> [!check]- Answer & Why  
> Do not ship it yet. `BETWEEN` includes **both** ends, so an order stamped exactly `2026-03-16 00:00:00` is now counted as 15 March. In the lab below, the original returns 1,440 rows and the "fast" version returns 1,441. Speed tells you nothing about correctness, so you must compare results.

---

### Conceptual Why + Worked Example

#### Why the procedure has this order

A fix changes something. Each kind of change has a different price, so you pick the narrowest one that addresses the evidence.

```mermaid
flowchart TD
    P["Plan shows a bad estimate or wasted work"] --> E{"Row estimate badly wrong?"}
    E -- "yes" --> S["ANALYZE. If still wrong and columns move together: extended statistics"]
    E -- "no" --> Q{"Can the same question be written so an existing index applies?"}
    Q -- "yes" --> R["Query rewrite"]
    Q -- "no" --> I["Evidence-based index"]
    S --> V["Verify results, plan and cost"]
    R --> V
    I --> V
    V -- "check fails" --> U["Undo, then re-read the plan"]
```

A rewrite touches one statement. An index adds work to later writes on the table. Extended statistics can change the plans of *other* queries that filter on the same columns.

#### Lab setup (disposable database)

Save this as `setup.sql`, then run `createdb lab` and `psql -d lab -f setup.sql`.

```sql
DROP TABLE IF EXISTS orders, order_items, users;

CREATE TABLE orders (
  order_id int PRIMARY KEY, customer_id int NOT NULL,
  created_at timestamp NOT NULL, ship_city text NOT NULL,
  ship_country text NOT NULL, note text NOT NULL);
INSERT INTO orders
SELECT g, (1 + (g::bigint * 7919) % 10000)::int,
       timestamp '2026-01-01' + (g - 1) * interval '1 minute',
       'city' || (g % 100), 'country' || ((g % 100) / 5), repeat('x', 60)
FROM generate_series(1, 500000) AS g;
CREATE INDEX orders_created_at_idx ON orders (created_at);

CREATE TABLE order_items (order_id int, line_no int, qty int NOT NULL,
  PRIMARY KEY (order_id, line_no));
INSERT INTO order_items SELECT o, l, 1 + (o + l) % 3
FROM generate_series(1, 500000) o, generate_series(1, 3) l;

CREATE TABLE users (user_id int PRIMARY KEY, email text NOT NULL);
INSERT INTO users SELECT g,
  CASE g WHEN 777 THEN 'Ana@Example.com' WHEN 778 THEN 'ana@example.com'
         ELSE 'user' || g || '@example.com' END
FROM generate_series(1, 200000) g;
CREATE INDEX users_email_idx ON users (email);

VACUUM ANALYZE orders;
VACUUM ANALYZE order_items;
VACUUM ANALYZE users;
```

In your `psql` session, run `SET max_parallel_workers_per_gather = 0;`. This stops PostgreSQL from splitting scans across helper processes, which keeps the plans easier to read.

The plans below come from a PostgreSQL 16 run of this script, with some lines trimmed. Your timings will differ, estimates vary a little because `ANALYZE` samples rows, and newer versions format the output slightly differently.

---

#### Worked Example A: Query rewrite

**Step 1. Read the evidence.**

```text
Seq Scan on orders  (rows=2500) (actual time=11.059..61.127 rows=1440 loops=1)
  Filter: (date_trunc('day', created_at) = '2026-03-15 00:00:00')
  Rows Removed by Filter: 498560
  Buffers: shared hit=2314 read=5379
```

*Why this matters:* the scan touched 7,693 pages and threw away 498,560 rows to keep 1,440. An index on `created_at` exists but is unused, because it is sorted by `created_at`, not by `date_trunc(...)` of it.

**Step 2. Rewrite from the meaning.**

"The day of `t` is 15 March" is true exactly when 15 March 00:00 ≤ `t` < 16 March 00:00. This is a **half-open range**: the start is included and the end is excluded.

```sql
WHERE created_at >= timestamp '2026-03-15'
  AND created_at <  timestamp '2026-03-16'
```

*Why:* the bare column can now be searched in the B-tree. The logic above holds for every timestamp, not only the ones stored today.

**Step 3. Verify the results.**

`EXCEPT ALL` subtracts one bag from another and keeps track of duplicate counts. You need **both directions**: one finds lost rows, the other finds extra rows.

```sql
(SELECT order_id FROM orders
  WHERE date_trunc('day', created_at) = timestamp '2026-03-15'
 EXCEPT ALL
 SELECT order_id FROM orders
  WHERE created_at >= '2026-03-15' AND created_at < '2026-03-16')
UNION ALL
(SELECT order_id FROM orders
  WHERE created_at >= '2026-03-15' AND created_at < '2026-03-16'
 EXCEPT ALL
 SELECT order_id FROM orders
  WHERE date_trunc('day', created_at) = timestamp '2026-03-15');
-- expected: 0 rows
```

Run the same test on the `BETWEEN` version and it returns order 106561, stamped `2026-03-16 00:00:00`.

**Step 4. Verify the plan.**

```text
Index Scan using orders_created_at_idx on orders (rows=1319) (actual time=0.012..0.205 rows=1440 loops=1)
  Index Cond: ((created_at >= '2026-03-15') AND (created_at < '2026-03-16'))
  Buffers: shared hit=30
```

**Step 5. Write the record.**

| Check | Before | After |
| --- | --- | --- |
| Rows returned | 1,440 | 1,440, difference empty |
| Pages touched | 7,693 | 30 |
| Execution time | 61 ms | 0.27 ms |
| Cost |  | Application SQL must change. No new storage, no extra write work |

---

#### Worked Example B: Evidence-based index

The query is `SELECT user_id FROM users WHERE lower(email) = 'ana@example.com';`

**Step 1. Evidence.**

```text
Seq Scan on users  (rows=1000) (actual rows=2 loops=1)
  Filter: (lower(email) = 'ana@example.com')
  Rows Removed by Filter: 199998
  Buffers: shared hit=1470
Execution Time: 40.840 ms
```

**Step 2. Try a rewrite first, and reject it.** `WHERE email = 'ana@example.com'` could use the existing index, but it returns only user 778. The original returns 777 **and** 778. It is a different question, so it is not a rewrite.

**Step 3. Choose the index from the evidence.** The query searches by `lower(email)`, so index exactly that expression.

**Step 4. Check what building it does to writers.** Try this with two terminals.

| Order | Terminal A | Terminal B |
| --- | --- | --- |
| 1 | `BEGIN;` |  |
| 2 | `CREATE INDEX demo_idx ON users (lower(email));` |  |
| 3 | (transaction stays open) | `SET lock_timeout = '1s';` (give up after waiting 1 s for a lock) |
| 4 |  | `SELECT count(*) FROM users;` **succeeds** |
| 5 |  | `INSERT INTO users VALUES (900001, 'n@x.com');` **fails: lock timeout** |
| 6 | `ROLLBACK;` |  |

A plain `CREATE INDEX` holds a `SHARE` table lock. It is compatible with reads but conflicts with the lock that `INSERT`, `UPDATE` and `DELETE` take.

`CREATE INDEX CONCURRENTLY` takes a weaker lock (`SHARE UPDATE EXCLUSIVE`) that lets those writes continue. In exchange it does more work, waits for older transactions to finish, and cannot run inside `BEGIN ... COMMIT`.

**Step 5. Save the old results, build, and verify.**

```sql
CREATE TEMP TABLE before_b AS
  SELECT user_id FROM users WHERE lower(email) = 'ana@example.com';

CREATE INDEX CONCURRENTLY users_lower_email_idx ON users (lower(email));
ANALYZE users;   -- collects statistics on the new expression

CREATE TEMP TABLE after_b AS
  SELECT user_id FROM users WHERE lower(email) = 'ana@example.com';
(TABLE before_b EXCEPT ALL TABLE after_b)
UNION ALL (TABLE after_b EXCEPT ALL TABLE before_b);   -- 0 rows

EXPLAIN (ANALYZE, BUFFERS)
  SELECT user_id FROM users WHERE lower(email) = 'ana@example.com';
```

```text
Index Scan using users_lower_email_idx on users (rows=1) (actual rows=2 loops=1)
  Buffers: shared hit=4
Execution Time: 0.027 ms
```

**Record:** same two users; pages 1,470 → 4; time 41 ms → 0.03 ms. **Cost:** about 8 MB on an 11 MB table, an extra index entry to maintain on inserts, and more work for some updates.

---

#### Worked Example C: Extended statistics

```sql
SELECT o.order_id, sum(i.qty)
FROM orders o JOIN order_items i ON i.order_id = o.order_id
WHERE o.ship_city = 'city7' AND o.ship_country = 'country1'
GROUP BY o.order_id;
```

**Step 1. Find the first large misestimate.**

```text
Nested Loop  (rows=759) (actual rows=15000 loops=1)
  -> Seq Scan on orders o  (rows=253) (actual rows=5000 loops=1)
  -> Index Scan using order_items_pkey (rows=3) (actual rows=3 loops=5000)
```

The scan of `orders` is off by about 20 times.

**Step 2. Explain the error.** The city filter keeps 1/100 of rows and the country filter keeps 1/20. Assuming independence, the planner multiplies:

$$
500{,}000 \times 0.01 \times 0.05 = 250
$$

But each city lies in exactly one country, so the country condition removes nothing extra. The truth is $500{,}000 \times 0.01 = 5{,}000$.

This connects to deliberate denormalization: storing `ship_country` beside `ship_city` repeats a fact, and those two columns now mislead the estimate.

**Step 3. Tell PostgreSQL about the dependency.**

```sql
CREATE STATISTICS orders_city_country_stx (dependencies)
  ON ship_city, ship_country FROM orders;
ANALYZE orders;   -- the object stays empty until this runs
```

`dependencies` measures how strongly one column determines another.

**Step 4. Verify. Read this one carefully.**

| Measure | Before | After |
| --- | --- | --- |
| Estimated rows from `orders` (actual 5,000) | 253 | 5,150 |
| Join method | Nested Loop | Hash Join |
| Pages touched | 37,696 | 15,802 |
| Typical execution time, repeated runs | about 112 ms | about 260 ms |
| Results (both-direction `EXCEPT ALL`) |  | identical |

The estimate is fixed, yet **the query got slower**.

*Why:* by default the planner prices a randomly fetched page at 4 times a sequentially read one (`random_page_cost`). Here most pages were already in memory, so 5,000 index lookups were cheaper than the planner believed.

**Step 5. Probe, then decide.** A **diagnostic probe** is a temporary setting used to test an explanation, then thrown away.

```sql
BEGIN;
SET LOCAL random_page_cost = 1.1;   -- lasts only until ROLLBACK
EXPLAIN ANALYZE /* the same query */ ;
ROLLBACK;
```

With the new statistics and this probe, the planner chose a Nested Loop again and ran in about 75 ms in one test. That supports the explanation. It does not justify changing the setting for the whole server, which would affect every query.

**Decision:** do not ship the statistics as a speed fix for this query on this evidence. Undo with `DROP STATISTICS orders_city_country_stx; ANALYZE orders;`. A better estimate is an intermediate result; measured behaviour is what you verify.

---

### Faded Example

A customer page runs:

```sql
SELECT order_id, created_at FROM orders
WHERE customer_id = 4242
ORDER BY created_at DESC LIMIT 10;
```

```text
Limit (actual time=0.412..18.902 rows=10 loops=1)
  Buffers: shared hit=352 read=1599
  -> Index Scan Backward using orders_created_at_idx on orders (rows=50) (actual rows=10 loops=1)
       Filter: (customer_id = 4242)
       Rows Removed by Filter: 93352
```

The customer has 50 orders in total.

> [!question] Fill in the blanks
>
> 1. **Evidence:** the scan discarded ______ rows in order to return ______.
> 2. **Why not extended statistics?** ______
> 3. **Fix:**  
>    `CREATE INDEX ______ orders_cust_created_idx ON orders (______, ______);`  
>    Explain the column order.
> 4. **Verify:** write the SQL that proves the results are unchanged.
> 5. **Cost:** name two costs.

> [!check]- Answer & Why
>
> 1. It discarded **93,352** rows to return **10**. It walks all orders from newest to oldest, hoping to meet this customer.
> 2. The estimate of 50 matches the 50 orders that exist, and only one column is filtered. The problem is the access path, not the estimate.
> 3. `CREATE INDEX CONCURRENTLY orders_cust_created_idx ON orders (customer_id, created_at);`  
>    The equality column goes first, so this customer's entries sit together. Within them, dates are already sorted, so a backward scan can stop after 10. With `(created_at, customer_id)`, entries for one customer would still be scattered across all dates.
> 4. Save the old result **before** building the index:
>
>    
>
   ```sql
   CREATE TEMP TABLE before_c AS
     SELECT order_id, created_at FROM orders WHERE customer_id = 4242
     ORDER BY created_at DESC LIMIT 10;
   -- build the index here, then:
   CREATE TEMP TABLE after_c AS
     SELECT order_id, created_at FROM orders WHERE customer_id = 4242
     ORDER BY created_at DESC LIMIT 10;
   (TABLE before_c EXCEPT ALL TABLE after_c)
   UNION ALL (TABLE after_c EXCEPT ALL TABLE before_c);
   ```
>
>    The difference should be empty. `EXCEPT ALL` ignores order, so also compare the two ordered outputs.
> 5. The lab index takes about **15 MB** beside a 60 MB table. Every insert must add an entry. Building it also consumes reading, processing and disk-writing capacity.
>
> Measured result: pages 1,951 → 13, time about 19 ms → 0.03 ms.

---

### Boundary Conditions & Failure Modes

#### Two misconceptions to drop

**"It is faster, so it is fixed."** The `BETWEEN` version was about 200 times faster and wrong.

**"Adding an index does not affect anyone who is writing."** A plain build blocks writes. If it is itself queued behind an open write transaction, later writers can queue behind the waiting build. `CONCURRENTLY` allows writes, but it is not free of locks or waiting.

#### Where each tool breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Result difference is empty on today's data | A boundary row may simply not exist yet | Also argue from the logic, and test boundary values and NULLs |
| `LIMIT` with tied sort values | Different plans may return different tied rows | Add a unique tiebreaker such as `order_id`, and note that this defines the order more tightly |
| Others are writing while you compare | The data changes between the two queries | For rewrites, compare inside one `REPEATABLE READ` transaction, or use a quiet copy |
| `timestamp with time zone` column | "Which day" depends on the session's time zone | State the time zone in the question and the range |
| `dependencies` with a contradictory pair | `city7` with `country3`: estimated 5,150, actual 0 | It assumes the values you ask for are compatible |
| Range, `LIKE`, or join conditions | `dependencies` helps equality and `IN` tests against constants within one table | Do not expect it to fix these |
| `CONCURRENTLY` build fails | It leaves an `INVALID` index (shown by `\d`) that writes may still have to maintain | `DROP INDEX CONCURRENTLY`, fix the cause, rebuild |
| Query returns most of a table, or the table is tiny | A Seq Scan is already a good choice | Do not add an index to remove it |
| First run versus later runs | Cached pages change the timing | Run several times on each side, under the same conditions |
| Measuring an `UPDATE` or `DELETE` | `EXPLAIN ANALYZE` really executes it | Wrap it in `BEGIN; ... ROLLBACK;` |

`SET enable_seqscan = off` is also a probe. It heavily discourages sequential scans so you can see what the alternative costs. It is not a fix.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem
>
> 
>
```sql
SELECT order_id FROM orders
WHERE created_at + interval '7 days' >= timestamp '2026-12-01';
```
>
> 
>
```text
Seq Scan on orders  (rows=166667) (actual rows=29120 loops=1)
  Filter: ((created_at + '7 days') >= '2026-12-01')
  Rows Removed by Filter: 470880
  Buffers: shared hit=1134 read=6559
Execution Time: 41.500 ms
```
>
> Produce the complete fix: choose the change and justify why it is the narrowest, write the result check, name a boundary row to test, predict the new plan, and state the cost.

> [!check]- Answer & Why  
> **Change: rewrite only.** Subtract 7 days from both sides:  
> `WHERE created_at >= timestamp '2026-11-24'`  
> The existing `created_at` index now applies, so a new index would add write cost for nothing. The estimate of 166,667 was a rough default guess for an expression with no statistics. The rewrite lets the planner use the column's own statistics, so extended statistics are not needed.
>
> **Result check:** run `old EXCEPT ALL new` and `new EXCEPT ALL old`. Both must be empty.
>
> **Boundary row:** `2026-11-24 00:00:00` (order 470881) must be included. Writing `>` instead of `>=` would lose it.
>
> **Expected plan:** an index-based access with an `Index Cond` on `created_at` and far fewer pages. The lab run used an Index Scan: about 29,000 rows, 535 pages, 4.3 ms.
>
> **Cost:** application SQL changes. No added storage or write work.

> [!question] Transfer: a parcel depot  
> A table `parcels` has `postal_code` and `province`. Each postal code belongs to one province. A query filters on both. The parcel scan estimates 40 rows but finds 3,200, then drives a Nested Loop into `scan_events`. Scanners insert rows all day.
>
> A colleague proposes, at noon: (1) switch off `enable_nestloop` for the whole server, and (2) run a plain `CREATE INDEX ON parcels (postal_code, province)`.
>
> Respond to both, give your own plan, and say what result would make you withdraw your own fix.

> [!check]- Answer & Why  
> **Proposal 1: reject it.** It discourages nested loops in *every* query, including ones where they are the best choice. Use `SET LOCAL enable_nestloop = off` inside a transaction only as a probe.
>
> **Proposal 2: reject it as stated.** A plain build would block the scanners' inserts. An ordinary two-column index also does not teach the planner that these columns depend on each other, so it does not address the misestimate.
>
> **Plan:**
>
> 1. Record the current results, plan, pages and repeated timings.
> 2. `CREATE STATISTICS ... (dependencies) ON postal_code, province FROM parcels;` followed by `ANALYZE parcels;`.
> 3. Check that the estimate is near 3,200, the results match, and the measured time improves. Check other important queries that filter on these columns.
> 4. If the plan then shows that finding parcels still wastes work, consider a `CONCURRENTLY` index. `postal_code` alone may be enough, because `province` adds no further filtering for valid pairs. Measure it.
>
> **Withdraw if:** results differ, or runtime does not improve or gets worse, even when the estimate is better. Drop the statistics, run `ANALYZE` again, and re-read the plan.

---

### Retention Anchors

**Decision triggers**

| You see | You consider |
| --- | --- |
| A function or arithmetic wrapped around an indexed column | A rewrite to a bare-column range |
| Large `Rows Removed by Filter`, few rows kept, no equivalent rewrite | An index matching the filter and order |
| A large misestimate on filters over related columns | Extended statistics, then `ANALYZE` |
| A table receiving writes | `CREATE INDEX CONCURRENTLY` |

**Invariants**

- A fix preserves the answer to the question.
- Verification has three parts: **results, plan, cost**.
- A corrected estimate still needs a measured runtime.
- Planner toggles are for probing, inside `BEGIN ... ROLLBACK`.

**Error traps**

- `BETWEEN` on timestamps when you mean "up to but not including".
- Comparing only row counts, which can match while the rows differ.
- Running `EXCEPT ALL` in one direction only.
- Saving the "before" results *after* the change.
- Reporting one lucky timing as proof.
