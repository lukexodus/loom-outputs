## Chapter 9 Synthesis: Query Execution, Planning and Tuning

### Cross-Unit Mental Model Map

The chapter is one loop: the planner **guesses**, the executor **does**, and you **compare** the two.

```mermaid
flowchart TD
    A["ANALYZE samples the table"] --> B["Row estimates"]
    B --> C["Cost model prices candidate plans"]
    C --> D["Cheapest estimated plan is chosen"]
    D --> E["Operator tree: parents pull rows from children"]
    E --> F["Access paths: how rows are found"]
    E --> G["Joins: nested loop, hash, merge"]
    E --> H["Sorts and aggregates: limited by work_mem"]
    F --> I["EXPLAIN ANALYZE, BUFFERS: what really happened"]
    G --> I
    H --> I
    I --> J["Diagnose: where did time go, where did the guess first fail?"]
    J --> K["One change: rewrite, index, statistics or memory"]
    K --> L["Prove it: same results, expected plan, lower cost"]
    L -->|"workload totals change"| M["Triage again"]
    M --> N{"Is the plan the problem?"}
    N -->|"yes"| J
    N -->|"no"| O["Check call frequency, lock waits, bloat"]
    O --> P["Fix outside the plan, then measure"]
```

**Reading the map:** an error near the top (a bad estimate) can flow all the way down. You see the symptom at execution time, but the cause may sit several steps earlier.

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Streaming node **B:** Blocking node | Rows can leave before the input is finished | All input must be read before the first output row | Expecting `LIMIT` to save work below a Sort |
| **A:** Nested loop **B:** Hash join | Few outer rows and a cheap inner lookup | Large unsorted inputs joined on equality | Running a costly inner side thousands of times |
| **A:** Hash join **B:** Merge join | Order is not needed, and one side fits well in memory | Inputs already arrive sorted, or that order is useful later | Paying for sorts that bring no benefit |
| **A:** Sort spill **B:** Hash spill | `external merge Disk` | `Batches` above 1 | Looking for only one kind of evidence and missing the other |
| **A:** `ANALYZE` **B:** `EXPLAIN ANALYZE` | You want to refresh planner statistics | You want to **run** a query and measure it | Running a real `DELETE` while "only checking" |
| **A:** Cost **B:** Actual time | Comparing the planner's choices | Measuring what happened | Reading cost as milliseconds |
| **A:** Stale statistics **B:** Related columns | Data changed since the last `ANALYZE` | The guess stays wrong after `ANALYZE`, with conditions on columns that move together | Re-running `ANALYZE` and expecting it to learn the relationship |
| **A:** Rewrite **B:** New index | The same question can be asked in an index-friendly form | No suitable access path exists | Adding write and storage cost you did not need |
| **A:** Slow plan **B:** Waiting | Time is spent doing work inside plan nodes | The statement is stuck behind a lock | Adding an index to a lock problem |

### Interleaved Practice Set

> [!question] Problem 1: The LIMIT that did not help  
> A screen shows 20 rows but takes about 0.9 seconds. `orders` has 1,000,000 rows.
>
> 
>
```sql
SELECT o.id, o.created_at, i.sku
FROM orders o
JOIN order_items i ON i.order_id = o.id
WHERE o.region = 'NCR' AND o.channel = 'app'
ORDER BY o.created_at
LIMIT 20;
```
>
> 
>
```plaintext
Limit (rows=20) (actual time=912.4..912.4 rows=20 loops=1)
  -> Sort (rows=200) (actual time=912.4..912.4 rows=20 loops=1)
       Sort Method: top-N heapsort  Memory: 27kB
       -> Nested Loop (rows=200) (actual time=0.1..880.0 rows=60000 loops=1)
            -> Seq Scan on orders o (rows=100) (actual time=0.02..120.0 rows=30000 loops=1)
                 Filter: region = 'NCR' AND channel = 'app'
                 Rows Removed by Filter: 970000
            -> Index Scan on order_items i (rows=2) (actual time=0.010..0.024 rows=2 loops=30000)
                 Index Cond: order_id = o.id
```
>
> 1. Where does the time go?
> 2. Where did the planner's belief first go wrong?
> 3. Why did `LIMIT 20` save so little?
> 4. Propose one change to try, and predict what you would see.

> [!check]- Answer & Why  
> **1. Time per node** (end time × loops, then subtract the children):
>
| Node | Own time |
| --- | --- |
| Inner Index Scan | 0.024 × 30,000 = **720 ms** |
| Seq Scan | **120 ms** |
| Nested Loop | 880 − 720 − 120 = **40 ms** |
| Sort | 912.4 − 880 = **32.4 ms** |
>
> The tiny 0.024 ms lookup dominates because it runs 30,000 times.
>
> **2.** At the Seq Scan leaf: 100 rows expected, 30,000 actual, which is 300 times more. The join estimate inherits this error.
>
> A good hypothesis is that `region` and `channel` are related. Stale statistics are another possibility. To test, run `ANALYZE` first. If the guess stays low, create extended statistics (for example `dependencies, mcv`) on both columns and run `ANALYZE` again. If the estimate still does not move, your hypothesis needs revisiting.
>
> **3.** The Sort is blocking. It must see all 60,000 joined rows before it knows the earliest 20. `top-N heapsort` saves memory, but it does not save reading.
>
> **4.** Try an index on `orders (region, channel, created_at)`, built with `CREATE INDEX CONCURRENTLY` on a live table.
>
> Prediction: orders arrive already in date order, the Sort disappears, and `Limit` stops the nested loop early. At about 2 items per order, roughly 10 orders are enough, so inner `loops` should fall from 30,000 to about 10.
>
> **Watch out:** tied `created_at` values allow different valid sets of 20 rows. Use a unique tie-breaker when comparing before and after.

> [!question] Problem 2: "Just give it more memory"  
> A report's plan shows these three memory-using nodes:
>
> - `Sort Method: quicksort Memory: 40MB`
> - `Hash ... Batches: 1`
> - `HashAggregate ... Batches: 5 Disk Usage: 310MB`
>
> A teammate wants to set `work_mem = '512MB'` for the whole server. There are 200 connections. Assume `hash_mem_multiplier = 2`, and that each query may run in 3 processes (a leader and 2 workers), each running its own copy of all three nodes.
>
> 1. Which node needs help?
> 2. What is the paper worst-case memory ceiling under the proposal?
> 3. What would you do instead?

> [!check]- Answer & Why  
> **1.** Only the HashAggregate spilled. The sort and the hash join already fit.
>
> **2.** There are two hash nodes (the join's Hash and the HashAggregate) and one Sort.
>
> - Per process: 512 + 2 × (512 × 2) = 2,560 MB
> - Per query: 2,560 × 3 = 7,680 MB
> - Across 200 connections: 7,680 × 200 = 1,536,000 MB, or about **1,500 GB**
>
> This is a ceiling on paper, not a forecast. Server worker limits would stop all 200 queries from getting helpers, and nodes use only what they need. It still shows why a per-node setting is not a per-query cap.
>
> **3.** Raise the setting only for the report, using `SET LOCAL work_mem` inside its transaction. Increase it in measured steps until the aggregate stops spilling or the runtime stops improving. Also check the group estimate, since a bad guess can lead to a poor aggregation choice.

> [!question] Problem 3: Which one first?  
> `pg_stat_statements` shows one day of work:
>
| Query | Calls | Mean time |
| --- | --- | --- |
| Customer lookup | 2,000,000 | 1.5 ms |
| Daily sales report | 40 | 9 s |
>
> The report filters with `WHERE date(created_at) = DATE '2026-12-20'`. There is a plain index on `created_at`, which is a `timestamp without time zone`. Managers are waiting on the report.
>
> 1. Which query used more server time?
> 2. Does that settle which to fix first?
> 3. Rewrite the filter and say how you would prove the fix.

> [!check]- Answer & Why  
> **1.** The lookup: 2,000,000 × 1.5 ms = **3,000 s**. The report used 40 × 9 s = **360 s**.
>
> **2.** No. Total time ranks server consumption. It does not measure user harm or how easy a fix is. The report is a reasonable first target because people are waiting and the filter has a visible problem. Keep the lookup on the list, perhaps by asking whether it needs to be called that often.
>
> **3.**
>
> 
>
```sql
WHERE created_at >= TIMESTAMP '2026-12-20'
  AND created_at <  TIMESTAMP '2026-12-21'
```
>
> Prove it in three parts:
>
> - **Results:** save the old output first, then run `EXCEPT ALL` in both directions.
> - **Plan:** check whether the range now appears as an `Index Cond`. The planner may still prefer another path if many rows match.
> - **Cost:** compare buffers and timings over several runs.

> [!question] Problem 4: The fast query that takes forever  
> Users report that a simple `SELECT` on `accounts` hangs. On a quiet test copy it takes 2 ms. On production you find:
>
| PID | State | Statement (last or current) | Blocked by |
| --- | --- | --- | --- |
| 101 | idle in transaction | a `SELECT` on `accounts` | none |
| 202 | active, waiting | `ALTER TABLE accounts ADD COLUMN ...` | 101 |
| 303 | active, waiting | the users' `SELECT` | 202 |
>
> Why does a reader wait, and what do you do?

> [!check]- Answer & Why  
> Session 101 finished its read, but its open transaction still holds a shared table lock. The `ALTER TABLE` needs an exclusive lock, so it waits. Session 303 would be compatible with 101, but it **queues behind the pending exclusive request**.
>
> The root blocker is 101. Contact its owner to commit or roll back. If that is not possible, `pg_terminate_backend(101)` ends the session. `pg_cancel_backend` will not help, because no statement is running to cancel.
>
> For faster relief to readers, you can cancel the `ALTER TABLE` (202) and retry it later.
>
> To prevent a repeat, set `lock_timeout` for schema changes and consider `idle_in_transaction_session_timeout`. An index would not help, because the query is waiting rather than working.

### Novel Transfer Challenge

> [!question] The leak alerts that are slow only for good buildings  
> A water utility stores 50,000,000 rows in `meter_events`. The app runs:
>
> 
>
```sql
SELECT id, created_at, detail
FROM meter_events
WHERE building_id = 8812 AND kind = 'leak'
ORDER BY created_at DESC
LIMIT 20;
```
>
> The only relevant index is on `(created_at)`. The planner expects **5,000** matching rows and walks that index backward, filtering as it goes. Building 8812 has had only **12** leaks ever. Buildings with frequent leaks load quickly.
>
> 1. Roughly how far did the planner expect to walk, assuming matches are evenly spread?
> 2. How far does it really walk, and why?
> 3. Would better statistics alone solve this?
> 4. Design a fix. Give its benefit, its cost, one rejected alternative and when you would reverse your decision.

> [!check]- Answer & Why  
> **1.** It expected 5,000 matches in 50,000,000 rows, or 1 per 10,000. To collect 20, it expected to visit about **200,000** entries.
>
> **2.** It walks all **50,000,000**. Only 12 matches exist, so the `LIMIT` of 20 is never reached. The scan is streaming, but it can stop early only if enough matches appear.
>
> **3.** Not reliably. Better statistics could correct the estimate, but there is still no index that jumps to building 8812. The planner would be choosing among weak paths, such as this walk or a full table scan.
>
> **4. Fix:** add an index on `(building_id, kind, created_at)` with `CREATE INDEX CONCURRENTLY`. A B-tree can be read backward, so it supplies newest-first order.
>
> - **Benefit (predicted):** `Index Cond` covers building and kind, there is no Sort, and only about 12 matching entries are visited.
> - **Cost:** more storage and more work on every insert, which matters for a busy event table.
> - **Alternative set aside:** raising `work_mem`, because this plan has no spilling sort or hash.
> - **Worth comparing:** a partial index on `(building_id, created_at) WHERE kind = 'leak'`. It is smaller and cheaper to maintain if leaks are uncommon, but it serves only queries whose conditions imply `kind = 'leak'`.
> - **Reverse if:** the measured write slowdown or storage growth outweighs the read gain, or the app stops asking this question.
>
> **Verify** with a quiet building and a leak-heavy one. Compare results (with `id` as a tie-breaker), plans, buffers and repeated timings. Check insert performance too.

**One sentence to carry forward:** follow the rows, find where time or waiting builds up, change one thing, and prove that the answer stayed the same.
