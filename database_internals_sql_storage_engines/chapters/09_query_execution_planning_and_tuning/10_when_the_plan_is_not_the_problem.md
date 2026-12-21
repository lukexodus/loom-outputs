## When the Plan Is Not the Problem

### Advance Organizer

**Where you are.** You can take one slow statement and dissect its plan. This unit covers the earlier decision of which statement, or which session, deserves that attention.

**What you bring:**

- `EXPLAIN (ANALYZE, BUFFERS)` runs a statement once and reports time, rows and pages touched for each plan node.
- Row and table locks make a session wait until a conflicting holder ends its transaction.
- Updates and deletes leave dead row versions. Vacuum makes their space reusable, but usually does not shrink the file.

**The problem.** `EXPLAIN` describes one execution that you chose, at the moment you ran it. It does not tell you how often the statement runs, or who was holding a lock five minutes ago. To find out, you ask the server's **system views**, which are read-only, table-like windows onto what the server records about itself.

> [!question] Entry Prediction  
> In one hour, a database runs:
>
> - a **report**, 4 times, averaging 9,000 ms per run
> - a **cart lookup**, 200,000 times, averaging 4.5 ms per run
>
> 1. You can make one of them twice as fast. Which choice saves more server time?
> 2. A third statement takes 0.08 ms under `EXPLAIN ANALYZE`. Could a user still wait 40 seconds for it?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The cart lookup.** The report uses $4 \times 9{,}000 = 36{,}000$ ms, so halving it saves 18 s. The lookup uses $200{,}000 \times 4.5 = 900{,}000$ ms, so halving it saves 450 s. Time per run says nothing about the number of runs.
> 2. **Yes.** If another transaction holds a lock that the statement needs, it waits before it can finish. A test on a quiet system has nobody to wait for.

### Concrete-to-Abstract Model

#### Case 1: a fast statement that hangs

Run this on your disposable database. Create the table once:

```sql
CREATE TABLE stock (product_id int PRIMARY KEY, qty int NOT NULL);
INSERT INTO stock VALUES (7, 100);
```

Open three `psql` windows:

```sql
-- Window A: update, then do NOT commit
BEGIN;
UPDATE stock SET qty = qty - 1 WHERE product_id = 7;

-- Window B: this one hangs
UPDATE stock SET qty = qty - 1 WHERE product_id = 7;

-- Window C: look at who is doing what
SELECT pid, state, wait_event_type, wait_event,
       pg_blocking_pids(pid) AS blocked_by,
       now() - xact_start AS xact_age, query
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid();
```

`pg_stat_activity` shows one row per server process, including the process serving each connection. Each process has an identifying number, its **PID**.

A **wait event** is the server's label for what a process is waiting for right now:

| What you see | Meaning |
| --- | --- |
| `wait_event_type = Lock` | Waiting for a lock that conflicts with someone else's |
| `wait_event_type = IO` | Waiting for storage |
| `wait_event_type = Client` | Waiting for the application on the other end |
| `NULL` while `state = active` | No wait is being reported; it is generally running |

Window B shows `Lock`, and `blocked_by` contains A's PID. Window A shows `idle in transaction`: its transaction is open, but it is running nothing. Type `COMMIT;` in A, and B finishes at once.

#### Case 2: a cheap statement, run very often

`pg_stat_statements` is an **extension** (an optional add-on) that keeps running totals for each kind of statement. To turn it on, add it to `shared_preload_libraries` in `postgresql.conf` and restart the server, then run `CREATE EXTENSION pg_stat_statements;`. [postgresql](https://postgresql.org/docs/13/pgstatstatements.html)

Statements that differ only in their constants are grouped, and the constant is shown as a placeholder such as `$1`. The three columns to learn first are: [postgresql](https://postgresql.org/docs/current/pgstatstatements.html)

- `calls`: the number of executions
- `total_exec_time`: execution time summed over all of them, in ms
- `mean_exec_time`: the average per execution

$$
\text{total} = \text{calls} \times \text{mean}
$$

**Total** ranks what consumes the server's time. **Mean** describes what one caller typically experiences.

#### Case 3: the same rows, more pages

A cart table holds 4,000 live rows, and about 80 rows fit on a page. Packed well, it needs $4{,}000 / 80 = 50$ pages. After heavy inserting and deleting, it occupies 400 pages.

A sequential scan now reads 400 pages instead of 50. The plan is still `Seq Scan`, and the row estimate can be accurate. The extra cost is **hidden bloat**: nothing in the plan's shape says that the pages are mostly empty space.

#### The structure: four boxes

```mermaid
flowchart TD
    S["Report: something is slow"] --> N{"Sessions waiting on a Lock now?<br/>pg_stat_activity"}
    N -- yes --> B["BLOCKED<br/>Follow blocked_by to the first holder"]
    N -- no --> T["Rank statements by total time<br/>pg_stat_statements"]
    T --> Q{"Why is the total large?"}
    Q -- "high mean" --> E["EXPENSIVE, or waited in the past<br/>Check with EXPLAIN"]
    Q -- "huge call count" --> F["FREQUENT"]
    E --> K{"Far more pages than live rows need?"}
    F --> K
    K -- yes --> L["BLOATED as well"]
```

| Box | What is true | First move |
| --- | --- | --- |
| Expensive | Each run does a lot of work | Read its plan |
| Frequent | Runs add up through sheer number | Call it less, or trim each call |
| Blocked | It is waiting for someone else | Find the session at the head of the chain |
| Bloated | It reads pages holding little live data | Compact the table and stop the cause |

**Invariant:** a large elapsed time can be work or waiting, one run or many. No single measurement separates all of these. The boxes can also overlap: a statement can be both frequent and bloated.

### Worked → Faded Practice + Misconception Repair

#### Worked example: "Checkout is slow"

**Step 1: look at the present.** Start here because a blockage is visible only while it lasts.

| pid | state | wait_event_type / event | blocked_by | xact_age | query |
| --- | --- | --- | --- | --- | --- |
| 101 | idle in transaction | Client / ClientRead | {} | 6 min 12 s | `UPDATE stock ... = 7` |
| 102 | active | Lock / transactionid | {101} | 41 s | `UPDATE stock ... = 7` |
| 103 | active | Lock / tuple | {102} | 38 s | `UPDATE stock ... = 7` |

Follow the chain: 103 waits for 102, which waits for 101. Session 101 waits for no other session, so **101 is the root blocker**. The two labels `transactionid` and `tuple` are two stages of queuing for the same row.

For an idle session, `query` shows the *last* statement it ran. That may not be the one that took the lock, although here it is.

**Act.** `SELECT pg_terminate_backend(101);` closes that connection and rolls back its uncommitted work. This is an emergency action with a real cost. The lasting fix is in the application: commit before waiting on a person or an outside service.

**Step 2: look at the accumulated record.** The counters were reset an hour ago.

```sql
SELECT calls, round(total_exec_time) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms, rows,
       shared_blks_hit + shared_blks_read AS blocks, query
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database
              WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 3;
```

| calls | total_ms | mean_ms | rows | blocks | query |
| --- | --- | --- | --- | --- | --- |
| 200,000 | 900,000 | 4.50 | 600,000 | 80,000,000 | `SELECT ... FROM cart_items WHERE cart_id = $1` |
| 5,000 | 190,000 | 38.00 | 5,000 | 20,000 | `UPDATE stock ... WHERE product_id = $1` |
| 4 | 36,000 | 9,000.00 | 40 | 200,000 | the report |

Read it row by row:

- **Cart lookup:** it takes $900 / 1{,}126 \approx 80\%$ of the time in these rows. Each call touches $80{,}000{,}000 / 200{,}000 = 400$ pages to return 3 rows. It is frequent, and each call is wasteful.
- **Stock update:** each call touches only 4 pages, and a quiet test takes 0.08 ms. The mean of 38 ms is 475 times larger. Little work plus much time points to waiting, which matches Step 1.
- **Report:** it is by far the slowest per run, but only about 3% of the time shown.

**Step 3: inspect the table behind the wasteful lookup.**

```sql
SELECT n_live_tup, n_dead_tup, last_autovacuum,
       pg_relation_size(relid) / 8192 AS pages
FROM pg_stat_user_tables
WHERE relname = 'cart_items';
```

The result is 4,000 live tuples, 600 dead tuples, a recent autovacuum (vacuum started automatically by the server), and **400 pages** of 8 KiB each. The tuple counts are estimates.

The table needs about 50 pages, so it is 8 times larger than necessary. The low dead count does not clear it. Vacuum has removed most dead versions, but the space they left is still spread through the file.

**Step 4: change, then verify.** There are two separate defects.

- **No index on `cart_id`.** `CREATE INDEX CONCURRENTLY ON cart_items (cart_id);` builds one while still allowing writes. This lets a call go to its 3 rows without reading the whole table.
- **Bloat.** `VACUUM FULL cart_items;` rewrites the table compactly. It also takes an `ACCESS EXCLUSIVE` lock, blocking reads and writes, so schedule it for a quiet period. Otherwise your bloat fix creates a blocking incident.

Then call `SELECT pg_stat_statements_reset();` and compare an equally busy period. Blocks per call should fall from 400 to single digits.

#### Faded example: you finish it

A different application is slow. No session is waiting on a lock. These are one hour's counters:

| Statement | calls | mean_ms | total_ms | blocks | rows |
| --- | --- | --- | --- | --- | --- |
| A: fetch a user by primary key | 1,800,000 | 0.40 | ? | 5,400,000 | 1,800,000 |
| B: monthly summary | 30 | 4,000 | ? | 900,000 | 600 |

> [!question] Complete the steps
>
> 1. Compute both totals and A's share of their sum.
> 2. Compute A's blocks per call.
> 3. Name A's box, and propose one first action.

> [!check]- Answer & Why
>
> 1. A: $1{,}800{,}000 \times 0.40 = 720{,}000$ ms. B: $30 \times 4{,}000 = 120{,}000$ ms. A's share is $720 / 840 \approx 86\%$.
> 2. $5{,}400{,}000 / 1{,}800{,}000 = 3$ pages per call.
> 3. **Frequent.** Three pages for one row is about what a short B-tree descent plus one heap fetch costs, so there is little waste to remove from each call. The count, 500 calls per second on average, is the target. Have the application fetch many users in one statement, or remember an answer briefly instead of asking again. Remembered answers can be out of date, so decide how stale is acceptable.

#### Misconception repair

**"The plan is good, so this query cannot be slow in production."**

A plan describes how the work is done. In Step 1, a statement with 0.08 ms of work had waited 41 seconds. A good plan also says nothing about 500 calls per second.

**"The slowest single execution is always the best tuning target."**

The report was 2,000 times slower per run than the cart lookup, yet used 25 times *less* total time. Rank by total when the goal is to reduce server load.

The boundary matters here. A rare slow statement can still come first if a person with a deadline is waiting on it, or if it holds locks or an old snapshot for a long time.

#### Where these views mislead

- `pg_stat_activity` is one instant. Sample it several times *while the problem is happening*.
- `pg_stat_statements` adds a statement when it completes successfully. A statement that is still stuck, or was cancelled, is missing from the totals.
- A mean can hide a few very slow runs. Check `max_exec_time`.
- None of this measures network time or delays inside the application.

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A colleague says: "The query takes 0.3 ms under `EXPLAIN ANALYZE` on our quiet test server, so it cannot be why a page takes 8 seconds in production." Give two different mechanisms that break this argument, and say what you would check for each.

> [!check]- Answer & Why  
> Any two of these:
>
> - **Blocking.** Production has concurrent transactions holding locks, and the test server does not. During the slowness, check `wait_event_type` and `pg_blocking_pids`.
> - **Frequency.** One page load may call the statement thousands of times: $20{,}000 \times 0.3 \text{ ms} = 6$ s. Compare the growth in `calls` with the number of page loads.
> - **Different physical state.** A freshly loaded test table is compact, while production may be bloated or hold different data. Compare table pages with live rows, and blocks per call in production.
>
> The test establishes only what one execution cost under the test server's conditions.

> [!question] 2. A new situation  
> A clinic's booking screen has frozen. You see:
>
| pid | state | wait_event_type / event | blocked_by | xact_age | query |
| --- | --- | --- | --- | --- | --- |
| 201 | active | NULL | {} | 20 min | a long report reading `appointments` |
| 202 | active | Lock / relation | {201} | 30 s | `ALTER TABLE appointments ADD COLUMN note text` |
| 203 | active | Lock / relation | {202} | 25 s | `SELECT * FROM appointments WHERE id = 55` |
>
> The statistics for `appointments` show 100,000 live tuples, 90,000 dead tuples, and an autovacuum that finished 2 minutes ago.
>
> a. Why is a simple read stuck behind a change that has not even started?  
> b. What is the least destructive action that frees the booking screen?  
> c. Why can so many dead tuples remain just after an autovacuum?

> [!check]- Answer & Why  
> **a.** The `ALTER TABLE` asks for `ACCESS EXCLUSIVE`, which conflicts with every table lock, including a reader's. It waits for the report, and the new reader queues behind it. Two reads do not conflict with each other, but a waiting exclusive request stands between them.
>
> **b.** Run `SELECT pg_cancel_backend(202);`, which cancels the waiting `ALTER`. The readers behind it can then run alongside the report, and no report work is lost. Retry the change later, with a `lock_timeout` setting so that it gives up quickly instead of holding up the queue. Terminating 201 would also unblock the chain, but it throws away 20 minutes of work.
>
> **c.** The report's old snapshot holds back the removal horizon. Autovacuum ran but could not remove versions that the report might still need to see. This table has a **blocked** problem now and a **bloat** risk from the same long-running statement.

### Retention Anchors

**Core primitives**

- Four boxes: **expensive, frequent, blocked, bloated**.
- `pg_stat_activity`: who is waiting **now**.
- `pg_stat_statements`: what has consumed time **over a period**.
- Table statistics plus size: how much space the live rows **occupy**.

**Causal edges**

- Many calls × small mean → large total.
- Open transaction holding a lock → waiters → high elapsed time with little work.
- Old snapshot → dead versions retained → table growth → more pages per query.
- Waiting exclusive lock request → later readers queue behind it.

**Boundary conditions**

- One `EXPLAIN` run on a quiet system cannot reveal contention.
- A blocker is found by following `blocked_by` to its start, not by picking the longest waiter.
- A low dead-tuple count does not rule out bloat.
- Total time measures server consumption, not how much a particular user is hurting.
