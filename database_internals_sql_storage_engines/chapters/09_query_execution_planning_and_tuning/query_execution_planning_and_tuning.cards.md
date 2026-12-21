---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / Pull Model] A plan has `Limit` above a streaming filter and scan. Why does the scan stop once the limit is satisfied?

A: Rows are produced on request, and `Limit` stops requesting them.

Extra: A blocking node in between would still consume its whole input before returning its first row.

---

Q: [Ch9 / Pull Model] `ORDER BY created_at LIMIT 10` reads the whole table. What access path could let it stop early?

A: An index that supplies rows in `created_at` order, removing the need for a Sort.

Extra: With a selective filter, the ordered scan may still travel far if matches are rare or late.

---

Q: [Ch9 / Nested Loop] The inner node shows `actual time=0.010..0.030 rows=3 loops=5000`. About how much total time and how many rows does it represent?

A: About 150 ms and 15,000 rows.

Extra: Time and rows are per-loop averages, so a tiny figure can add up to major work.

---

Q: [Ch9 / Nested Loop] The outer side reads 10 pages and returns 200 rows. Each inner index lookup costs 3 index pages plus 2 heap pages. What is the modeled page count?

A: $10 + 200 \times (3 + 2) = 1010$ pages.

Extra: The multiplier is the number of rows the outer input returns, not the outer table's total row count.

---

Q: [Ch9 / Join Choice] Two large inputs already arrive sorted on the equality join key. Why is a merge join attractive compared with a hash join?

A: It can advance through both inputs in key order without building a hash table.

Extra: Duplicate keys require revisiting a group, and the output order may also save a later sort.

---

Q: [Ch9 / Hash Join] A hash join finds two keys in the same bucket. Why must it still compare them?

A: Different keys can share a bucket.

Extra: Equal keys must hash alike, but the reverse is not guaranteed.

---

Q: [Ch9 / Hash Join] When a hash join splits into batches, why must both inputs be partitioned by the same rule?

A: So that matching keys land in the same batch.

Extra: `Batches` above 1 means temporary-file I/O, not incorrect results.

---

Q: [Ch9 / Sorts] In an external merge sort, why can a larger merge fan-in reduce I/O?

A: More runs are combined at once, so fewer merge passes may be needed.

Extra: Each extra pass writes and rereads the data; if one pass already suffices, more fan-in saves no pass.

---

Q: [Ch9 / Aggregates] How do hash aggregation and sorted aggregation differ in what they must keep in memory while grouping?

A: Hash aggregation keeps state for every group; sorted aggregation keeps state for the current group.

Extra: Sorted aggregation needs ordered input, and producing that order may itself require a memory-hungry sort.

---

Q: [Ch9 / work_mem] 100 queries run at once, each with two sort nodes that can use 64 MB apiece. Why is `work_mem = 64MB` not a 64 MB cap, and what is this scenario's potential use?

A: The limit applies per operation, so the total is about 12,800 MB.

Extra: Parallel workers can raise it further, and hash operations also apply `hash_mem_multiplier`.

---

Q: [Ch9 / Top-N Sort] Why does `ORDER BY ... LIMIT k` often avoid a disk spill?

A: A top-N heapsort retains only the best $k$ rows seen so far.

Extra: This is not a guarantee: a large $k$, wide rows or a large `OFFSET` can exceed memory.

---

Q: [Ch9 / Row Estimates] A table has 100,000 rows. `make = 'Toyota'` has selectivity 0.20 and `model = 'Corolla'` has 0.05. What does the independence assumption estimate, and why is it wrong?

A: 1,000 rows; it is too low because the model already implies the make.

Extra: If every Corolla is a Toyota, the true count is 5,000.

---

Q: [Ch9 / Statistics] Why can heavy writes without a fresh `ANALYZE` lead to a poor access path?

A: The planner estimates rows from outdated statistics and prices paths for the wrong amount of data.

Extra: Fresh statistics can still mislead because of sampling error or related columns.

---

Q: [Ch9 / Cost Model] With default prices, what is the Seq Scan cost for 1,000 pages, 100,000 rows and one simple filter operator per row?

A: $1000 + 100000 \times (0.01 + 0.0025) = 2250$.

Extra: This is in planner cost units, not milliseconds.

---

Q: [Ch9 / Cost Model] Why can a small `LIMIT` make the planner prefer a path with a higher total cost?

A: That path has a low startup cost and can deliver the few needed rows before doing all its work.

Extra: The saving depends on the estimate of how soon matching rows appear.

---

Q: [Ch9 / EXPLAIN] A Hash Join ends at 120 ms; its two child subtrees end at 30 ms and 70 ms, all with `loops=1`. What is the join's approximate self time?

A: $120 - 30 - 70 = 20$ ms.

Extra: Parent time includes the children; simple subtraction needs care with parallel plans.

---

Q: [Ch9 / EXPLAIN Buffers] A node shows `loops=5000` and `Buffers: shared hit=20000`. Should you multiply 20,000 by 5,000?

A: No. Buffer counts are already totals across all loops.

Extra: This differs from printed time and rows, which are per-loop averages.

---

Q: [Ch9 / Safe Measurement] You need actual timings for an `UPDATE`. Why is plain `EXPLAIN ANALYZE` risky, and how do you contain it?

A: It executes the update; run it between `BEGIN` and `ROLLBACK`, preferably on a disposable database.

Extra: Rollback does not undo every side effect, such as sequence advances, and locks are held until it ends.

---

Q: [Ch9 / Bad Plans] A top join has a large row misestimate. Why inspect its leaf nodes before changing the join?

A: The error may start in a child and propagate upward.

Extra: Compare estimated and actual rows per loop to find where they first diverge.

---

Q: [Ch9 / Rewrite] How can `WHERE date(created_at) = DATE '2026-03-05'` on a `timestamp` column be rewritten to use a plain B-tree index?

A: `created_at >= '2026-03-05' AND created_at < '2026-03-06'`

Extra: The half-open range includes the whole day and excludes the next midnight.

---

Q: [Ch9 / Verification] Why compare old and new query results with `EXCEPT ALL` in both directions?

A: One direction detects only rows, including duplicate copies, that the other result lacks.

Extra: This does not verify row order, so check that separately when order is part of the answer.

---

Q: [Ch9 / Planner Toggles] Disabling a join method produces a faster plan. What has this established, and what has it not?

A: It shows a faster alternative in that test; it does not establish the cause or a production fix.

Extra: Use `SET LOCAL` inside a rolled-back transaction, then investigate estimates, prices and access paths.

---

Q: [Ch9 / Waiting] A statement takes 8 seconds, but its plan nodes do little work when run on a quiet system. Why check for blocking?

A: Elapsed time in production can be spent waiting rather than executing plan work.

Extra: `pg_stat_activity` shows current waits; a quiet-system `EXPLAIN` cannot reproduce contention.

---

Q: [Ch9 / Lock Queue] A long `SELECT` is running and `ALTER TABLE` waits for `ACCESS EXCLUSIVE`. Why can new `SELECT`s also stall?

A: They queue behind the pending conflicting lock request.

Extra: A short `lock_timeout` limits how long such a schema change can hold up the queue.

---

Q: [Ch9 / Bloat] Why can one old snapshot make later queries read more pages?

A: It can prevent vacuum from removing dead row versions, so the table may grow.

Extra: Removing those versions later usually leaves reusable space rather than shrinking the file.

---

Q: [Ch9 / Triage] Query A runs 200,000 times at 5 ms; query B runs 20 times at 8 s. Which consumes more total execution time?

A: A: 1,000 seconds versus B's 160 seconds.

Extra: B may still take priority if it causes greater user harm or threatens a deadline.

---

Q: [Ch9 / Index Trade-off] Why can a new index speed up reads but make updates more expensive?

A: Writes must maintain it, and indexing a changed column can prevent a HOT update.

Extra: It also uses storage, so compare the measured gain with the write workload.

---

Q: [Ch9 / Durability] A commit was acknowledged before its WAL was flushed. After a crash, the insert record is replayed but the commit record is missing. Why is the row invisible?

A: Recovery has no durable evidence that the inserting transaction committed.

Extra: `synchronous_commit=off` permits this loss window; replaying a change does not make it committed.

---

Q: [Ch9 / Isolation] Transactions lock a parent row without updating it, then check its child rows. Why can this protection work at Read Committed but fail at Repeatable Read?

A: After waiting, Read Committed takes a new snapshot for the check; Repeatable Read keeps its old one.

Extra: The old snapshot can miss the other transaction's committed child change and allow write skew.

---

Q: [Ch9 / Join Fan-out] A query sums order totals after joining each order to several items. Why is the sum too large?

A: Each order total is repeated once per matching item before summation.

Extra: Aggregate to one row per order before joining when item-level detail must be combined.
