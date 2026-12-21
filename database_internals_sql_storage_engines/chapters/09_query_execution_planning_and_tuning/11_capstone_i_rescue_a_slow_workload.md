## Capstone I: Rescue a Slow Workload

### Advance Organizer

**Where you are.** You can read a plan, design an index, rewrite a predicate and spot a lock wait. This unit puts those skills in order on a database you have not tuned before.

**Three refreshers**

- *Fix It and Prove It:* make one change, then compare plans and results before and after.
- *When the Plan Is Not the Problem:* a query can be slow because it is waiting, even with a good plan.
- *Design Capstone:* every extra stored structure buys speed with upkeep, so name the price.

**The problem.** A courier company says "the database is slow". You have several suspect queries and limited time.

**Three new ideas.** A **workload** is the mix of queries a database actually receives, including how often each one runs.

| Idea | Plain meaning |
| --- | --- |
| **Workload triage** | Ranking problems by how much they matter before fixing any |
| **Evidence-to-hypothesis chain** | Linking what you observed to one cause, a prediction, one change and a check |
| **Trade-off defense** | Stating what a decision gains, what it costs and when you would reverse it |

> [!question] Entry Prediction  
> These figures resemble a `pg_stat_statements` report. Which query do you work on **first**? Which one would you probably leave alone?
>
| Query | What it does | Calls per day | Mean time |
| --- | --- | --- | --- |
| Q1 | "My parcels" web page | 40,000 | 58 ms |
| Q2 | Dispatcher's count for one day | 2,000 | 61 ms |
| Q3 | Totals per depot report | 1 | 157 ms |
| Q4 | Mark a parcel delivered | 300 | 900 ms |
| Q5 | Queue of held parcels at a depot | 5,000 | 11 ms |

> [!check]- Answer & Why  
> Start with **Q1** and leave **Q3** alone. Multiply calls by mean time.
>
> $$
> \text{total time} = \text{calls} \times \text{mean time}
> $$
>
| Rank | Query | Total per day |
| --- | --- | --- |
| 1 | Q1 | 2,320 s |
| 2 | Q4 | 270 s |
| 3 | Q2 | 122 s |
| 4 | Q5 | 55 s |
| 5 | Q3 | 0.16 s |
>
> Sorting by mean time would put Q3 second, yet all of its daily cost is under one second. Total time is the first ranking key. Then adjust for harm: who is waiting, and is there a deadline?

### Concrete-to-Abstract Model

#### Build the case

Save this as `setup.sql`. In a **disposable** database, run `createdb rescue`, then `psql -d rescue -f setup.sql`.

```sql
DROP TABLE IF EXISTS parcels;
CREATE TABLE parcels (
  parcel_id   int PRIMARY KEY,
  customer_id int NOT NULL,
  depot_id    int NOT NULL,
  status      text NOT NULL,
  created_at  timestamp NOT NULL,
  weight_g    int NOT NULL,
  address     text NOT NULL
);
-- generate_series makes one row per whole number; % is the remainder
INSERT INTO parcels
SELECT g,
       CASE WHEN g % 5 = 0 THEN 1 ELSE 2 + g % 49999 END,  -- customer 1 is huge
       1 + g % 20,
       CASE WHEN g % 101 = 0 THEN 'held' ELSE 'delivered' END,
       timestamp '2026-01-01' + g * interval '30 seconds',
       100 + g % 5000,
       repeat('x', 60)
FROM generate_series(1, 1000000) AS g;
CREATE INDEX parcels_created_idx ON parcels (created_at);
VACUUM ANALYZE parcels;
CHECKPOINT;  -- skip this line if permission is refused
```

In every `psql` session you use for measuring, run these first:

```sql
SET max_parallel_workers_per_gather = 0;  -- no helper processes splitting a scan
SET jit = off;                            -- no on-the-fly machine-code compiling
```

Both settings keep the plans easier to read. The plans below were measured on PostgreSQL 16 and have their planning lines trimmed. Your times, and the split between `hit` and `read`, will differ. Call counts, and Q4's mean time, are invented for the scenario.

#### The loop

```mermaid
flowchart TD
    A["Workload: calls and mean time"] --> B["Triage: rank by total time and harm"]
    B --> C["Evidence: plan or wait event"]
    C --> D["Hypothesis: one named cause"]
    D --> E["Prediction: what must change if true"]
    E --> F["Make one change, or decide on none"]
    F --> G{"Prediction met and answers unchanged?"}
    G -->|No| H["Undo the change"]
    H --> C
    G -->|Yes| I["Defense: gain, cost, rejected option, reversal condition"]
    I --> B
```

**Invariant:** no change without a saved "before", a stated prediction and a checked "after".

The arrow back to triage matters. Once Q1 is fixed, the ranking changes and another query becomes the biggest cost.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: Q1, the "My parcels" page

**Step 1: say what the query means.** As in *From English to Algebra to SQL*, state the grain first: one row per parcel of one customer, newest first, at most 20.

```sql
SELECT parcel_id, status, created_at
FROM parcels
WHERE customer_id = 4242
ORDER BY created_at DESC
LIMIT 20;
```

**Step 2: capture evidence** with `EXPLAIN (ANALYZE, BUFFERS)`.

```text
Limit  (rows=20) (actual time=58.049..58.053 rows=16 loops=1)
  Buffers: shared hit=13061 read=3336
  ->  Sort  (rows=21) (actual time=58.048..58.049 rows=16 loops=1)
        Sort Key: created_at DESC
        ->  Seq Scan on parcels  (rows=21) (actual time=3.640..58.000 rows=16 loops=1)
              Filter: (customer_id = 4242)
              Rows Removed by Filter: 999984
              Buffers: shared hit=13058 read=3336
Execution Time: 58.081 ms
```

Read it from the inside out:

- The Seq Scan accounts for almost all the time. The Sort adds about 0.05 ms.
- It touched $13058 + 3336 = 16394$ pages, which is the whole table, to keep 16 rows.
- The estimate (21) is close to the actual count (16), so bad statistics are not the explanation.

**Step 3: state the chain.**

| Link | Content |
| --- | --- |
| Evidence | 999,984 rows read and then discarded |
| Hypothesis | No index leads to this customer's rows |
| Prediction | With an index on `(customer_id, created_at DESC)`, the Seq Scan and Sort disappear, and pages fall from thousands to dozens |
| Change | `CREATE INDEX parcels_cust_created_idx ON parcels (customer_id, created_at DESC);` |

The column order is **equality first** (`customer_id`), then the ordering column. One customer's entries then sit together, already sorted by date. A B+tree can also be read backwards, so ascending `created_at` would work here too.

**Step 4: verify.**

```text
Limit  (rows=20) (actual time=0.023..0.060 rows=16 loops=1)
  Buffers: shared hit=13 read=6
  ->  Index Scan using parcels_cust_created_idx on parcels  (rows=21) (actual time=0.022..0.058 rows=16 loops=1)
        Index Cond: (customer_id = 4242)
Execution Time: 0.073 ms
```

The prediction holds: 19 pages, no Sort, and 58 ms became 0.07 ms. Also compare the returned rows. Here `created_at` is unique. If two rows could tie, add `parcel_id` to `ORDER BY`, or `LIMIT` may pick different rows under different plans.

**Step 5: defend the trade-off.**

| Part | Answer |
| --- | --- |
| Gain | About 2,320 s per day falls to about 3 s, if other calls resemble this one |
| Cost | A 30 MB index beside a 128 MB table |
| Cost | Loading 100,000 rows took 0.6–0.8 s with it, against about 0.2 s without, on the test machine |
| Rejected | `(customer_id)` alone, because a large customer's rows might then need sorting |
| Reverse if | Insert speed becomes the bigger problem, or the page is retired |

The write cost is the **write amplification** you counted in *B+Tree versus LSM*. Each new parcel now goes into three B+trees, and the new one receives keys scattered by customer. An LSM-tree engine would also pay for an extra index, mainly later, through compaction and space.

#### Worked example 2: Q2, a fix with no new index

```sql
SELECT count(*) FROM parcels WHERE created_at::date = DATE '2026-06-15';
```

`::date` converts each timestamp to a calendar date.

```text
Aggregate  (actual time=61.070..61.071 rows=1 loops=1)
  ->  Index Only Scan using parcels_created_idx on parcels  (rows=5000) (actual rows=2880 loops=1)
        Filter: ((created_at)::date = '2026-06-15'::date)
        Rows Removed by Filter: 997120
```

"Index Only Scan" sounds good, but look at the next line. It says `Filter`, not `Index Cond`. PostgreSQL walked the **entire** index and tested every entry.

**Hypothesis:** the index is ordered by `created_at`, while the predicate asks about a converted value, so it cannot jump to the right place.

**Change:** ask for a range on the bare column. It includes the start and excludes the end.

```sql
SELECT count(*) FROM parcels
WHERE created_at >= TIMESTAMP '2026-06-15'
  AND created_at <  TIMESTAMP '2026-06-16';
```

**Verify:** the line becomes `Index Cond`, and time falls from 61 ms to 0.36 ms. Both queries return 2880.

**Defense:** no extra storage and no extra write cost, but the application code must change. **Boundary:** with `timestamptz` (a type that records an exact instant), "June 15" starts at different instants in different time zones. Choose the zone explicitly.

#### Worked example 3: two cases that need no index

**Q3** groups all 1,000,000 parcels by depot. Its plan is a Seq Scan feeding a HashAggregate. Every row is needed, so a filtering index has nothing to skip.

*Decision: change nothing.* It costs 0.16 s a day. Revisit if someone starts running it on every page load or it misses a deadline.

**Q4** is `UPDATE parcels SET status = 'delivered' WHERE parcel_id = 5`. Reproduce it with three `psql` windows:

1. In window A, run `BEGIN;` and then the update. Leave the transaction open.
2. In window B, run `BEGIN;` and then `EXPLAIN ANALYZE` on the same update. It hangs.
3. In window C, run `SELECT pid, wait_event_type, wait_event, pg_blocking_pids(pid) FROM pg_stat_activity;`. The last column lists who is blocking each session.
4. Run `ROLLBACK;` in A, wait for B's plan, then run `ROLLBACK;` in B.

`EXPLAIN ANALYZE` really performs an update, which is why B has a rollback safety net.

```text
Update on parcels  (actual time=2503.105..2503.106 rows=0 loops=1)
  ->  Index Scan using parcels_pkey on parcels  (actual time=0.014..0.018 rows=1 loops=1)
```

Finding the row took 0.018 ms. Window C showed `Lock | transactionid`, meaning B was waiting for another transaction to finish. The remedy is to find the blocker and shorten its transaction. Another index cannot help.

#### Faded example: Q5, the held queue

```sql
SELECT parcel_id, created_at FROM parcels
WHERE depot_id = 7 AND status = 'held'
ORDER BY created_at LIMIT 50;
```

```text
Limit  (actual time=0.057..10.699 rows=50 loops=1)
  Buffers: shared hit=293 read=1615
  ->  Index Scan using parcels_created_idx on parcels  (actual rows=50 loops=1)
        Filter: ((depot_id = 7) AND (status = 'held'::text))
        Rows Removed by Filter: 99536
```

> [!question] Complete the chain  
> The evidence is that 99,536 rows were discarded to find 50. Write the hypothesis, the prediction, one `CREATE INDEX` statement and at least one cost. Note that only about 1% of parcels are held.

> [!check]- Answer & Why  
> **Hypothesis:** the date index gives the right order but cannot narrow by depot or status.
>
> **Prediction:** an index holding only held parcels, ordered by depot and then date, removes the `Filter` and the discarded rows.
>
> 
>
```sql
CREATE INDEX parcels_held_idx ON parcels (depot_id, created_at)
WHERE status = 'held';
```
>
> **Measured:** `Index Cond: (depot_id = 7)`, 52 pages, about 0.10 ms, and an index of only 320 kB. A partial index fits because the query always asks for the rare status.
>
> **Hidden cost:** `status` now appears in an index condition, so updates that change it can no longer be HOT (heap-only) updates. In a test copy with spare room on each page, 1,000 of 1,000 status updates were HOT without this index and 0 of 1,000 with it. That means more index upkeep and potential bloat.
>
> **Defense:** the gain is only about 55 s a day. Keep the index if the queue's response time matters and status-update cost stays acceptable. "Not worth it" is also defensible if you state those numbers.

#### Misconception repair

**"Every slow query should get its own index."** Look at what the five cases needed:

| Query | Cause | Action |
| --- | --- | --- |
| Q1 | No suitable access path | New index |
| Q2 | Predicate hid the column | Rewrite |
| Q3 | Needs every row | None |
| Q4 | Waiting for a lock | Fix the blocking transaction |
| Q5 | Filtered after reading | Small partial index, with a HOT cost |

An index is a structure that must be stored and maintained. It is justified by a diagnosed cause and a measured gain.

**"A plan tuned on tiny data behaves the same at scale."** Make a 200-row copy, which includes the new indexes:

```sql
CREATE TABLE parcels_small (LIKE parcels INCLUDING ALL);
INSERT INTO parcels_small SELECT * FROM parcels WHERE parcel_id <= 200;
ANALYZE parcels_small;
EXPLAIN ANALYZE SELECT parcel_id, status, created_at FROM parcels_small
WHERE customer_id = 43 ORDER BY created_at DESC LIMIT 20;
```

It uses a **Seq Scan** and finishes in 0.03 ms, despite the index. Reading a few pages directly is cheap, so this test cannot show whether the index helps at 1,000,000 rows.

Size is only half of it. The **distribution** of values matters too. These runs all use the same large table:

| Query | Matching rows | What PostgreSQL did | Pages | Time |
| --- | --- | --- | --- | --- |
| Newest 20, customer 4242 | 16 | Used the new index | 19 | 0.07 ms |
| Newest 20, customer 1 | 200,000 | Walked the **date** index backwards | 8 | 0.05 ms |
| Sum of weights, customer 4242 | 16 | Bitmap heap scan | 19 | 0.05 ms |
| Sum of weights, customer 1 | 200,000 | Bitmap heap scan of every table page | 17,163 | 77 ms |

For customer 1, one row in five matches, so walking by date finds 20 quickly. Summing needs all 200,000 matches. Test with realistic sizes, with typical values **and** with extreme ones.

### Exit Check (Production & Transfer)

Close your notes and write your answers before opening either key.

> [!question] 1. Rescue a new workload  
> A clinic's `patients` table has 300,000 rows. `email` is `NOT NULL UNIQUE`, so it already has an index. Emails are stored in mixed case.
>
| Query | What it does | Calls per day | Mean time |
| --- | --- | --- | --- |
| E1 | Sign-in lookup by email | 30,000 | 66 ms |
| E2 | One patient's visit history | 8,000 | 45 ms |
| E3 | Yearly totals per clinic | 1 | 2,000 ms |
| E4 | Check a patient in (update by primary key) | 200 | 600 ms |
>
> E1 has this plan:
>
> 
>
```text
Seq Scan on patients  (rows=1500) (actual time=1.459..65.675 rows=1 loops=1)
  Filter: (lower(email) = 'patient4242@example.org'::text)
  Rows Removed by Filter: 299999
  Buffers: shared hit=3704
```
>
> E4's row is found by an index scan in 0.02 ms, but its session shows `wait_event_type = Lock`.
>
> 1. Rank the four queries.
> 2. Write the full chain for the top one, including how you would verify it.
> 3. Defend your change against one alternative.
> 4. Say what you would do about E2, E3 and E4.

> [!check]- Answer & Why  
> **1. Ranking by total:** E1 is 1,980 s, E2 is 360 s, E4 is 120 s and E3 is 2 s. E3 has the worst mean and the smallest total.
>
> **2. Chain**
>
> - **Evidence:** one row is kept and 299,999 are discarded, across 3,704 pages.
> - **Hypothesis:** the existing index is ordered by `email`, while the query compares `lower(email)`.
> - **Prediction:** an expression index turns `Filter` into `Index Cond` and cuts pages to single digits.
> - **Change:** `CREATE UNIQUE INDEX patients_lower_email_idx ON patients (lower(email));`
> - **Verify:** compare plans, pages, time and returned rows. A measured run gave an Index Scan, 4 pages and 0.04 ms. After `ANALYZE`, the estimate also moved from 1,500 rows to 1, because PostgreSQL now had statistics on the expression.
>
> **3. Defense:** the cost is a 14 MB index plus upkeep on inserts and email changes. `UNIQUE` also rejects addresses that differ only in capital letters. That is a business rule to confirm, and index creation fails if such duplicates already exist.
>
> The alternative is to store all emails in lowercase, enforce this with `CHECK`, and compare the plain column with a lowercased input. It can reuse the existing index, but it requires changing stored data and every writer. Either choice is defensible if you state these costs.
>
> On a live system, plain `CREATE INDEX` blocks writes while it builds. `CREATE INDEX CONCURRENTLY` allows writes to continue, at the price of a slower build.
>
> **4. The others**
>
> - **E2:** capture its plan first. You have no evidence yet, so you should not name an index. A foreign key does not automatically create an index on the referencing column, which is one thing to check.
> - **E3:** leave it unless it has a deadline that it misses.
> - **E4:** find the blocking session and shorten or reorder its transaction. Do not add an index.

> [!question] 2. Challenge the test result  
> A teammate loads 200 patients, runs E1, gets a Seq Scan in under 0.1 ms even with your new index, and says: "The index is useless. Drop it." Explain what is happening and what test would settle the question.

> [!check]- Answer & Why  
> The planner chooses the access path with the lowest **estimated** cost. A 200-row table fits in a few pages, so scanning it can be cheaper than going through an index. At 300,000 rows, the same scan reads thousands of pages on every call, while the index reads a handful.
>
> So the tiny test shows the right plan **for tiny data** and says little about production. Test on a resettable copy with a realistic row count, value distribution and set of parameter values. Compare plans and pages as well as time.
>
> Even that copy cannot reproduce everything. Concurrent users, cache contents and lock waits also differ, so check the production figures again after the change.

### Retention Anchors

**Core primitives**

- Triage: total time is calls × mean; then weigh harm and deadlines.
- Chain: evidence → hypothesis → prediction → one change → verification.
- Defense: gain, cost, rejected option, reversal condition.

**Causal edges**

- Many discarded rows → look for a missing or unusable access path.
- Function or conversion on a column → a plain index on that column may not be searchable → rewrite or index the expression.
- Fast plan nodes but a slow statement → check for waiting.
- Another index → faster chosen reads, more storage and write work, and possibly fewer HOT updates.
- One fix → new totals → triage again.

**Boundaries**

- A plan is evidence for one data size, distribution, parameter value and PostgreSQL version.
- "Do nothing" is a valid decision when you can defend it.
- A faster result counts only if it is still the correct result.
