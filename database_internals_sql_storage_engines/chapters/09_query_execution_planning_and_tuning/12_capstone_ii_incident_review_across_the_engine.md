## Capstone II: Incident Review Across the Engine

### Advance Organizer

**Where this sits.** This is the last unit of the curriculum. Earlier units each studied one layer: SQL (what a query means), storage (pages, B+trees, LSM-trees), the log (WAL and recovery), concurrency (MVCC, locks, isolation) and the plan (`EXPLAIN ANALYZE`). Real trouble is not labelled by layer. An on-call engineer sees a **symptom**, meaning something wrong that a human noticed, and must decide which layer to open first.

**Four refreshers (one sentence each).**

- *Capstone I:* rank statements by total time, form a hypothesis from plan evidence, change one thing, then verify before and after.
- *B+tree versus LSM:* amplification is the bytes physically written (or read, or stored) divided by the bytes the application asked for.
- *Recovery and point-in-time restore:* a base backup plus replayed WAL rebuilds the database, and the log is the ordered record of what committed.
- *Serializable Snapshot Isolation:* snapshots plus tracking of read-write dependencies abort one transaction of a risky pair, and the application must retry it.

**Three new ideas (budget: three).**

| Idea | Plain meaning | Why you need it |
| --- | --- | --- |
| Symptom-to-layer mapping | A rule of the form "symptom X is proven or disproven by artifact Y in layer Z" | Stops you from guessing a layer |
| History and log reconstruction | Rebuild the ordered sequence of events from durable records (log positions, `xmin`/`xmax`, commit status, timestamps), then replay the layer's rules over it | Tells you what *must* have happened, not what you remember |
| Layered remedy | Make the smallest change in the layer that holds the proof, check neighbouring layers for the same symptom, then verify | Prevents "turn every safety knob up" fixes |

**Problem solved.** By the end you can take one incident packet and unaided trace the recovery, name the isolation anomaly, justify a storage-engine choice and propose remedies layer by layer. *Boundary: one symptom can have causes in more than one layer.*

*Note: the packet below is constructed. Its numbers are chosen so you can check them by hand. The PostgreSQL behaviours it relies on are standard.*

---

> [!question] Entry Prediction  
> At 02:09:58.40 a checkout service received "COMMIT succeeded" for order 7731 and emailed the customer. At 02:09:58.85 the server lost power. After restart, order 7731 does not exist. Pick the most likely explanation and name the one artifact you would read to test it.
>
> 1. PostgreSQL corrupted its data files.
> 2. The commit was acknowledged before its commit record reached disk.
> 3. Recovery skipped a committed log record.
> 4. The page cache was full.
>
> Commit to one choice and write one sentence of reasoning before opening the answer.

> [!check]- Answer & Why  
> Choice 2 is the most likely, **but only as a hypothesis that depends on configuration**. The artifact to read is the WAL: compare the position of order 7731's commit record with the last position flushed to disk.
>
> - Choice 1: corruption shows up as invalid pages or checksum failures. A clean restart that merely lacks one order is not that pattern.
> - Choice 3: recovery replays the valid log in order. It cannot skip a record that is on disk, and it cannot replay one that is not.
> - Choice 4: the page cache is volatile memory. A full cache forces eviction (writes), not loss.
> - The 450 ms gap is the hint. It is shorter than a typical flush interval, so a recent commit record could still have been in memory.

---

### Concrete-to-Abstract Model

#### Concrete: the incident packet

Kestrel Logistics runs one PostgreSQL primary. During one night and the next morning, four artifacts reach the on-call engineer:

| # | Symptom | Evidence in the packet |
| --- | --- | --- |
| S1 | Order 7731 was confirmed by email, then vanished after the power loss | A WAL excerpt (below). `synchronous_commit` is `off` for role `checkout_app` |
| S2 | Depot D1 had **0** drivers on duty from 02:41 to 02:58, although the rule is "at least 1". No error was logged | Two driver transactions, both at `REPEATABLE READ` |
| S3 | The 06:00 monthly report shows 1,200,000 November orders, but `orders` holds 240,000 for November. It also took 9.35 s | An `EXPLAIN ANALYZE` plan. `orders` has `autovacuum_enabled = false`, and its `last_analyze` is 2026-10-02 |
| S4 | Writes attributed to `scan_events` are 48,000,000 B/s while the app inserts 20,000 events/s of 100 B each. Someone proposes "move everything to an LSM engine" | Monitoring numbers |

#### Representational: symptom-to-layer map

```mermaid
flowchart LR
  S1["S1: acknowledged commit missing after crash"] --> E1["Evidence: commit record LSN vs last flushed LSN"] --> L1["Layer: log and durability"]
  S2["S2: rule broken, no error raised"] --> E2["Evidence: row versions xmin/xmax and snapshots"] --> L2["Layer: transactions and isolation"]
  S3["S3: wrong totals, no error raised"] --> E3["Evidence: row count after each join, result grain"] --> L3["Layer: SQL meaning"]
  S3b["S3: same report takes 9.35 s"] --> E4["Evidence: estimated vs actual rows per node"] --> L4["Layer: plan and statistics"]
  S4["S4: high write volume"] --> E5["Evidence: bytes written divided by bytes requested"] --> L5["Layer: storage engine"]
  L3 -.->|"one query, two layers"| L4
```

The dotted edge is the boundary condition. The S3 report is both wrong (SQL layer) and slow (plan layer), and fixing one does not fix the other.

#### Abstract: the invariant

> A symptom points to a layer only when you can name an **artifact in that layer** whose contents prove or disprove the hypothesis. The layer's own rules are the machine you replay that artifact through.

If you cannot name the artifact, you hold a guess, not a diagnosis.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: S1, reconstruct the log

The WAL around the crash is below. LSNs are simplified; real ones look like `0/16B3748`. A *winner* is a transaction whose commit record is durable.

| LSN | xid | Record | On disk at crash? |
| --- | --- | --- | --- |
| 100 | 41 | INSERT order 7730, page 9 | yes |
| 110 | 41 | COMMIT | yes |
| 120 | 42 | INSERT order 7731, page 9 | yes |
| 130 | 42 | COMMIT | **no**, still in memory |
| 140 | 43 | INSERT order 7732, page 9 | no |

1. **What was promised?** The app emails only after `COMMIT` returns, so the acknowledgement happened at 58.40. With `synchronous_commit = off`, `COMMIT` returns once the commit record is in memory. A background WAL writer flushes later. PostgreSQL documents the exposure window as up to three times `wal_writer_delay`, which is 600 ms at the default 200 ms.
2. **Where does the durable log end?** At LSN 120. Everything after it died with the memory.
3. **Replay the rules.** Recovery redoes records up to 120. T41 has a durable commit record, so order 7730 survives. T42's insert is replayed, so the tuple physically exists on page 9 with `xmin = 42`. But T42 has no commit record, so its commit status is "not committed" and it is treated as aborted. Visibility fails and order 7731 is invisible. It stays as a dead tuple until vacuum removes it.
4. **Cross-check the timing.** $58.85 - 58.40 = 0.45$ s $= 450$ ms, which is below 600 ms. The story is consistent.
5. **Order 7732.** T43 never got a commit answer, so nothing was promised to anyone.

**Verdict:** the database kept its contract. The contract itself was too weak for a checkout that emails customers. This is the same commit-latency trade you saw in the torn-pages unit: waiting for the flush costs time, and skipping the wait costs the last few hundred milliseconds.

#### Worked Example 2: S2, reconstruct the row versions

Rule: at least one driver on duty per depot. Both rows start as `on_duty = true` with `xmin = 10`.

| Step | Txn | Action | Result |
| --- | --- | --- | --- |
| 1 | T50, T51 | both `BEGIN` at `REPEATABLE READ` | each snapshot sees Ana and Ben on duty |
| 2 | T50 | `SELECT count(*) … WHERE depot='D1' AND on_duty` | 2 |
| 3 | T51 | same query | 2 |
| 4 | T50 | `UPDATE` Ana to false | Ana v1 gets `xmax=50`. Ana v2 (false) gets `xmin=50` |
| 5 | T51 | `UPDATE` Ben to false | Ben v1 gets `xmax=51`. Ben v2 (false) gets `xmin=51` |
| 6, 7 | T50, T51 | both `COMMIT` | zero rows with `on_duty = true` |

**Why no error?** The concurrent-update check only fires when two transactions write the *same row*. Here the writes are on different rows.

**Name the anomaly.** This is **write skew**. T50 read Ben's version, which T51 then replaced, giving a read-write edge T50 → T51. T51 read Ana's version, which T50 replaced, giving T51 → T50. A two-node cycle means no serial order explains the outcome. In a serial run, whichever goes second would count 1 and refuse. This is the dangerous structure from the SSI unit.

**Replay it in a disposable database** (two `psql` sessions, A and B):

```sql
-- setup (once)
CREATE TABLE roster(depot text, driver text, on_duty boolean);
INSERT INTO roster VALUES ('D1','Ana',true), ('D1','Ben',true);

-- A: BEGIN ISOLATION LEVEL REPEATABLE READ;
-- B: BEGIN ISOLATION LEVEL REPEATABLE READ;
-- A: SELECT count(*) FROM roster WHERE depot='D1' AND on_duty;  -- 2
-- B: SELECT count(*) FROM roster WHERE depot='D1' AND on_duty;  -- 2
-- A: UPDATE roster SET on_duty=false WHERE driver='Ana';
-- B: UPDATE roster SET on_duty=false WHERE driver='Ben';
-- A: COMMIT;   B: COMMIT;   -- both succeed: skew
```

Repeat with `ISOLATION LEVEL SERIALIZABLE`. One transaction fails with SQLSTATE `40001`, either at its `UPDATE` or at `COMMIT`. The contract is the same either way: roll back, retry, and the retry sees count 1.

**Remedies for S2:**

- **Serializable plus a retry loop.** The cost is occasional aborts.
- **Materialize the conflict, at Read Committed.** First lock the parent row with `SELECT 1 FROM depots WHERE id='D1' FOR UPDATE`. Only then run the count. The second driver waits, then takes a fresh snapshot and sees count 1. If one transaction locks several depots, lock them in the same order and retry the deadlock victim. This is the protect-rows-that-do-not-exist-yet idea from the phantom unit. *Boundary:* under `REPEATABLE READ` this fix **fails**. The snapshot is fixed when the `FOR UPDATE` statement starts, before the wait, so the later count would still see 2.

#### Misconception Repair

> [!question] Misconception check 1  
> True or false: if a commit the client was told succeeded is missing after a crash, the database has a bug. Answer in one sentence, then name the artifact that would decide it.

> [!check]- Answer & Why  
> **False as a rule.** A missing acknowledged commit has several candidate causes in different layers:
>
> - Asynchronous commit (S1): the database kept its weaker contract. This is the most likely cause when `synchronous_commit = off`.
> - A layer below the database broke the contract: `fsync = off`, or a drive's volatile write cache reported a flush it had not done.
> - The application acted before the commit finished.
> - A genuine database defect, which needs proof: the commit record is in the flushed, valid log and recovery still did not honour it.
>
> The deciding artifact is the commit record's position compared with the last flushed position, plus the settings in force for that session. Calling it a bug before reading them skips the evidence step.

> [!question] Misconception check 2  
> True or false: raising everything to `SERIALIZABLE` fixes every correctness fault. Test the claim against S1, S3 and the S2 lock fix.

> [!check]- Answer & Why  
> **False.** Serializable guarantees only that the outcome equals *some serial order of the transactions as written*.
>
> - S1 is a durability fault. Isolation does not decide whether a commit record reached disk.
> - S3 is a SQL grain fault: it counts scan rows as orders. A serial run of the same query is equally wrong.
> - The S2 lock fix needs Read Committed's fresh per-statement snapshot. Raising to `REPEATABLE READ` breaks it.
> - Deadlocks are a lock-order problem, not an isolation-level problem. Serializable adds a new failure to handle: `40001` aborts, which require retry code.
>
> Serializable fixes the *anomaly class* it covers, and nothing else.

---

#### Faded Practice 1: S3, read the plan

The report query, with the plan the engineer captured:

```sql
SELECT o.depot_id, count(*) AS orders, sum(o.amount) AS revenue
FROM orders o JOIN scan_events e ON e.order_id = o.id
WHERE o.created_at >= DATE '2026-11-01' AND o.created_at < DATE '2026-12-01'
GROUP BY o.depot_id;
```

```
HashAggregate  (cost=15210.00..15210.08 rows=8)   (actual time=9350.0..9350.1 rows=8 loops=1)
  -> Nested Loop  (cost=0.85..15150.00 rows=12000) (actual time=0.9..8980.0 rows=1200000 loops=1)
       -> Index Scan using orders_created_idx on orders o
            (cost=0.42..300.00 rows=2400)          (actual time=0.8..400.0 rows=240000 loops=1)
            Index Cond: (created_at >= '2026-11-01' AND created_at < '2026-12-01')
       -> Index Only Scan using scan_events_order_idx on scan_events e
            (cost=0.43..2.90 rows=5)               (actual time=0.034..0.034 rows=5 loops=240000)
            Index Cond: (order_id = o.id)
            Heap Fetches: 0
```

**Worked step (done for you).** The inner node's time is per loop, so its total is $0.034 \times 240{,}000 = 8{,}160$ ms. That is $8{,}160 / 9{,}350 \approx 87\%$ of the runtime.

> [!question] Faded step  
> Complete the rest unaided:
>
> 1. The Nested Loop's self time (subtract its children).
> 2. The first large misestimate, and whether the join's error is new or inherited.
> 3. The fan-out factor, and how it explains the report's wrong numbers.
> 4. A two-part remedy, one SQL-layer and one statistics-layer, and one hand-computed test case plus the before/after checks that would verify them.

> [!check]- Answer & Why
>
> 1. Self time $= 8{,}980 - 400 - 8{,}160 = 420$ ms. The time is in the inner probes, not in the join node itself.
> 2. The first large misestimate is the `orders` index scan: 2,400 estimated against 240,000 actual, which is $100\times$. The Nested Loop's $12{,}000 \to 1{,}200{,}000$ is also $100\times$, but it is **inherited**. The planner thought November was nearly empty and chose a probe-per-order plan. The cause lies outside the plan: statistics last gathered on 2026-10-02, with `autovacuum_enabled = false` so no automatic refresh.
> 3. $1{,}200{,}000 / 240{,}000 = 5$ scan rows per order. `count(*)` counts joined rows, and `sum(o.amount)` adds each order's amount once per scan, so both are inflated $5\times$. The join grain is "one row per scan", not "one row per order".
> 4. **SQL layer:** replace the join with a semi-join, `WHERE … AND EXISTS (SELECT 1 FROM scan_events e WHERE e.order_id = o.id)`. This removes the fan-out and lets each order stop at its first match. **Statistics layer:** run `ANALYZE orders` and re-enable autovacuum, since the same setting also stops dead-tuple cleanup. [Inference] After fresh statistics the planner will likely choose a different join strategy. Only a new `EXPLAIN ANALYZE` can confirm that. **Test case:** one order with amount 40 and 5 scans must give `orders=1, revenue=40` (the original gives 5 and 200). **Before/after checks:** estimate versus actual on the `orders` scan, and total time.

#### Faded Practice 2: S4, justify an engine

Facts: records are 100 B, the ingest rate is 20,000/s, and measured writes are 48,000,000 B/s. Reads are "latest events for one parcel". Simplified LSM rule for this exercise (real systems vary): write amplification $\approx 1\ (\text{log}) + 1\ (\text{flush}) + (\text{levels} \times \text{rewrites per level})$, with 3 levels, 1 rewrite per level for tiered, and about 10 (the size ratio) for leveled.

> [!question] Faded step
>
> 1. Compute today's write amplification.
> 2. Compute the bytes/s a tiered and a leveled LSM would write.
> 3. Give a verdict for `scan_events` and for `orders`, with one reason and one cost each.

> [!check]- Answer & Why
>
> 1. Requested bytes are $20{,}000 \times 100 = 2{,}000{,}000$ B/s. Amplification is $48{,}000{,}000 / 2{,}000{,}000 = 24\times$.
> 2. Tiered: $1+1+3 = 5\times$, so $10{,}000{,}000$ B/s. Leveled: $1+1+30 = 32\times$, so $64{,}000{,}000$ B/s, which is *worse* than today. "LSM" alone is not a win. The layout decides.
> 3. **`scan_events`:** append-only and write-heavy, with reads on recent keys, which sit in the newest runs and are helped by Bloom filters. A tiered LSM could cut writes about $4.8\times$ (48,000,000 / 10,000,000). The costs are higher read amplification (several runs may be checked) and space amplification (duplicates wait for a merge). Splitting stores also means no foreign key or cross-store transaction to `orders`. Try cheap changes first (drop unused indexes, use a time-ordered key) and measure what makes up the 48 MB/s. **`orders`:** keep the B+tree. It needs updates by key, foreign keys, row locks and the S2 fix, all of which are transactional machinery that a bulk-write engine does not give you for free.

---

#### Layered remedy table

Order by harm: silent data loss and rule breaks first, wrong numbers second, speed last. One change at a time, verified.

| Symptom | Layer holding the proof | Smallest remedy | Cost | Verification |
| --- | --- | --- | --- | --- |
| S1 | Log / durability | `ALTER ROLE checkout_app SET synchronous_commit = on`, or `SET LOCAL` in checkout transactions | Each commit waits for a flush. Group commit shares it | Crash test: every acknowledged commit's LSN is at or below the flushed LSN |
| S2 | Transactions | Serializable plus retry, or parent-row lock at Read Committed | Aborts, or lock waits | Replay the two-session script: count never reaches 0 |
| S3 (wrong) | SQL | `EXISTS` semi-join | None | The hand-computed test case |
| S3 (slow) | Plan / statistics | `ANALYZE`, re-enable autovacuum | A short sample scan | Estimate versus actual close. Total time before and after |
| S4 | Storage engine | Measure first, cheap layout changes, then a tiered LSM for `scan_events` only | A second system to run | Bytes written per second, before and after |

If the rewritten report is still too slow, a materialized view of daily depot totals is a deliberate denormalization. Its cost is derived-data upkeep: it must be refreshed.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: causal explanation  
> A teammate writes: "Order 7731 vanished and the report is wrong, so the database is corrupt. Set everything to `SERIALIZABLE` and `synchronous_commit = on` to be safe." In 4–6 sentences, say which parts of this are supported by S1–S3, which are not, and what evidence you would collect for each.

> [!check]- Answer & Why
>
> - **Corruption is not supported.** The WAL was valid through LSN 120, and replay left a consistent state with one uncommitted transaction invisible. Evidence: the log excerpt and `synchronous_commit` for that role.
> - **`synchronous_commit = on` for checkout is supported.** It closes the S1 window. It trades commit latency for durability.
> - **Blanket `SERIALIZABLE` is only partly supported.** It would address S2, at the price of retries. It does not touch S1 or the S3 fan-out, and it breaks the S2 parent-lock fix if that fix runs at Repeatable Read.
> - **The report error is a SQL grain bug.** Evidence: row counts after the join (1,200,000 against 240,000).

> [!question] Exit 2: novel application  
> A different app, *Ledgerly*, runs at Read Committed. Account 88 holds 300. Two simultaneous 100 withdrawals both succeed and the final balance is 200. The code reads the balance, computes the new value in the app, and runs `UPDATE accounts SET balance = 200 WHERE id = 88`.
>
> **(a)** Name the anomaly and give one SQL-layer fix and one transaction-layer fix.
>
> **(b)** This query takes 480 ms although `users(email)` is indexed. The plan is below. Name the layer, the cause and the remedy.
>
> 
>
```
Seq Scan on users (cost=0.00..24846.00 rows=5000) (actual time=0.02..478.0 rows=1 loops=1)
  Filter: (lower(email) = 'sam@example.org')
  Rows Removed by Filter: 999999
```
>
> **(c)** After a crash, the log is valid through LSN 400. `synchronous_commit = on`, yet a client-acknowledged commit whose record sat at LSN 410 is missing. List the candidate layers and the first two artifacts to read.

> [!check]- Answer & Why  
> **(a) Lost update.** Both transactions read 300 and wrote 200, so one withdrawal vanished.
>
> - *SQL-layer fix:* `UPDATE accounts SET balance = balance - 100 WHERE id = 88 AND balance >= 100 RETURNING balance;`. The row lock makes the second update wait, then re-evaluate against the committed value.
> - *Transaction-layer fix:* `SELECT … FOR UPDATE` before computing, or `REPEATABLE READ`/`SERIALIZABLE` plus a retry loop. The concurrent writer then fails with `40001`, and the retry reads 200 and writes 100.
>
> **(b) Plan layer, index-unusable predicate.** The index is on `email`, but the filter applies `lower()` to it, so the index cannot answer it. The plan scans 1,000,000 rows to find 1 (the 999,999 removed is the wasted work). Remedy: `CREATE INDEX users_lower_email_idx ON users (lower(email));` then `ANALYZE users`. Verify that the plan shows an index scan, the removed-row count collapses and time drops to milliseconds. The expression index also gives the planner statistics for `lower(email)`, which fixes the 5,000-versus-1 estimate.
>
> **(c) The contract was violated, so the cause is probably below the database.** Candidates, in order:
>
> - `fsync = off`, or a drive or virtualization layer with a volatile write cache that acknowledged a flush it had not done.
> - The session did not actually use `on` (a session-level `SET` or role setting overrode it).
> - A genuine database defect, which needs proof.
>
> Read first `SHOW fsync` and the *effective* `synchronous_commit` for that session. Then read the hardware or filesystem cache settings, and confirm with a pull-the-plug commit loop. This is the boundary case of misconception 1: "not always a bug" does not mean "never a bug", and the evidence differs.

---

### Retention Anchors

**Core primitives**

- *Symptom-to-layer mapping:* a symptom names a layer only through an artifact (WAL positions, `xmin`/`xmax`, row counts per join, estimated versus actual rows, bytes written over bytes requested).
- *History and log reconstruction:* order the durable records, then replay the layer's rules over them.
- *Layered remedy:* the smallest change in the layer that holds the proof, a check of neighbouring layers, then a before/after verification.

**Causal edges**

- Acknowledged before flushed, then crash → the commit is absent, and the transaction is invisible even though its insert was replayed.
- Disjoint row writes plus predicate reads → write skew, with a read-write cycle.
- Join fan-out → inflated `count` and `sum`. Stale statistics → a $100\times$ misestimate that is inherited up the plan.
- Leveled LSM rewrites each byte many times, so its write amplification can exceed a B+tree's.

**Boundary conditions**

- One symptom can have causes in more than one layer: S3 is wrong *and* slow, and S1 can sit in the database or below it.
- Higher isolation fixes only the anomaly classes it covers, and it adds an abort-and-retry duty.
- The parent-row lock fix works at Read Committed and fails at Repeatable Read.
- The simplified LSM write-amplification rule is a model. Measure before you switch engines.

**Curriculum end.** You can now take one packet of symptoms and evidence and unaided reconstruct the history, name the layer, defend the engine choice and propose verified remedies.
