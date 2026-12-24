---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Accumulators] A per-customer total processes ("ana", 10), ("ben", 5), ("ana", 7) using `totals[name] = amount`. What does Ana show, and why?
A: 7, because assignment replaces the old total instead of adding to it.
Extra: An accumulator's new value must depend on both its old value and the current record.

---

Q: [Ch00 / Accumulators] A grouped-total function returns a result reflecting only the first record. What is misplaced?
A: The `return` is inside the loop, so the function exits during the first pass.
Extra: Contrast with `totals = {}` inside the loop, where only the last record survives.

---

Q: [Ch00 / Accumulators] You adapt a "total per device" loop into "largest reading per device". What should a new device's entry start as?
A: Its first reading. Later readings replace it only if they are larger.
Extra: Starting at 0 gives a wrong maximum when every reading is negative.

---

Q: [Ch00 / Postgres Keys] A column is `UNIQUE` but not `NOT NULL`. Why can Postgres accept two rows with `NULL` in it?
A: By default, `NULL` values count as distinct from one another.
Extra: `PRIMARY KEY` forbids `NULL`; `UNIQUE NULLS NOT DISTINCT` allows just one.

---

Q: [Ch00 / Postgres Constraints] One `INSERT` statement supplies three rows, and only the second breaks a constraint. How many are added?
A: None. The whole statement is rejected.
Extra: The table stays as it was, so no partial batch needs cleaning up.

---

Q: [Ch00 / Postgres Constraints] A `NOT NULL` price column stores 1 for an item that really costs 100. Why does Postgres not object?
A: The value satisfies the declared rule. Constraints cannot know whether it is true.
Extra: Factual correctness needs checking against a trusted source.

---

Q: [Ch00 / SQL Filtering] For "customers whose paid orders total over 100", where do the paid test and the total test belong?
A: `status = 'paid'` goes in `WHERE`; `SUM(amount) > 100` goes in `HAVING`.
Extra: `WHERE` chooses rows before grouping; `HAVING` chooses groups afterwards.

---

Q: [Ch00 / SQL Aggregation] Paid rows add to 500, but your hand-worked customer group sums, before `HAVING`, add to 460. What can you conclude?
A: A row or value was missed or miscalculated, because the two totals must match.
Extra: After `HAVING`, a smaller total can be correct because whole groups may be removed.

---

Q: [Ch00 / SQL Ordering] A query without `ORDER BY` has returned names alphabetically for weeks. Why is a report still unsafe relying on that?
A: Row order is not guaranteed without `ORDER BY`.
Extra: Observed order is a result of how that run executed, not a promise.

---

Q: [Ch00 / Join Multiplication] An order worth 50 is joined to its 3 items. What does `SUM(order_amount)` return for that order?
A: 150, because the order row is copied once per matching item.
Extra: Before summing after a join, check whether the measured table's rows can repeat.

---

Q: [Ch00 / Join Repair] Why is `SUM(DISTINCT amount)` an unsafe fix for a join-inflated revenue total?
A: It removes repeated values, not repeated orders, so two real orders of 50 count once.
Extra: Deduplication must respect row identity, or aggregation must happen before the multiplying join.

---

Q: [Ch00 / Left Join] You `LEFT JOIN` customers to orders, then add `WHERE orders.status = 'paid'`. Why do customers with no orders disappear?
A: Their `status` is `NULL`, so the test is unknown and `WHERE` drops the row.
Extra: To keep every customer, put the order condition in `ON`.

---

Q: [Ch00 / Join Cardinality] Four customers: one has 2 orders, one has 1, and two have none. How many rows does customers `LEFT JOIN` orders produce?
A: 5: three matching pairs plus two unmatched customers.
Extra: The inner join would produce only the 3 matching pairs.

---

Q: [Ch00 / Durability] After `write` and `flush` without `fsync`, why can data survive a program crash yet be lost in a power cut?
A: It has left the program buffer but may still be only in the OS cache.
Extra: A program crash leaves the OS running; a power cut erases its cache.

---

Q: [Ch00 / Durability] Why can calling `fsync` without first calling `flush` leave a record unsaved?
A: The record may still be in the program's buffer, which `fsync` cannot see.
Extra: The required path is program buffer, then OS cache, then disk.

---

Q: [Ch00 / Append Logs] After a crash, the last line of a line-per-record log has no terminating newline. How should the reader treat it?
A: Do not accept it as a record; it may be a torn append.
Extra: This relies on the writer ending every complete record with a newline.

---

Q: [Ch00 / File Updates] Why is emptying and rewriting a file riskier than appending to it?
A: The old good data can be destroyed before the new data is safely on disk.
Extra: An interrupted append may damage the new tail, but it does not overwrite earlier records.

---

Q: [Ch00 / Serialization] A Python tuple is serialized to JSON and loaded again. What type comes back?
A: A list.
Extra: JSON has fewer types than Python, so restore special types explicitly.

---

Q: [Ch00 / Transactions] A transfer runs two correct `UPDATE`s without `BEGIN`, then crashes between them. Why can money vanish?
A: The debit committed on its own before the credit ran.
Extra: One transaction makes the two changes commit or fail together.

---

Q: [Ch00 / Recovery] A transaction's change records are on disk, but its commit record is not. What should recovery make of those changes?
A: They do not count.
Extra: Being in the log is not the same as being committed.

---

Q: [Ch00 / Write-Ahead Log] Why must the log reach disk before the table files are changed?
A: So that recovery has a durable record if a crash leaves the table files partly updated.
Extra: Replaying the log restores committed work.

---

Q: [Ch00 / Atomicity Boundary] A transaction inserts an order, calls an email service, then rolls back. Why might the customer still get the email?
A: The email happened in a second system, outside the database transaction.
Extra: Rollback cannot undo an external action that already happened.

---

Q: [Ch00 / Lost Updates] Two workers each read stock 10, subtract 1 in application code, and write the result. Why can the final stock be 9?
A: Both calculate from the same old value, so one write erases the other's change.
Extra: Wrapping a plain read then write in a Read Committed transaction does not by itself prevent this.

---

Q: [Ch00 / Atomic Increment] Why is `SET stock = stock - 1` safer than writing back a number computed from an earlier read?
A: The database calculates from the latest row as part of the update.
Extra: Stricter isolation levels may instead abort a conflicting transaction, which you then retry.

---

Q: [Ch00 / Compare-and-Swap] Your compare-and-swap fails. Why is resending the same new value with the new expected version wrong?
A: That value was calculated from old data. Read again, recalculate, then retry.
Extra: A failed comparison means the basis of your decision has changed.

---

Q: [Ch00 / Multi-row Rules] At least one of two doctors must stay on call. Each goes off call using a version check on their own row. How can the rule still break?
A: Both checks pass because the doctors change different rows, leaving nobody on call.
Extra: A one-row comparison does not protect a condition spanning several rows.

---

Q: [Ch00 / Timeouts] A payment request times out. What does that establish about the payment?
A: Nothing about its outcome. It may never happen, still be pending, or be done.
Extra: A timeout reports only that the caller stopped waiting.

---

Q: [Ch00 / Retries] You check the database, find no order, and retry. Why can this still create a duplicate?
A: The first request may still be on its way and arrive after your check.
Extra: Absence now does not prove the action will never happen.

---

Q: [Ch00 / Idempotency] Each retry gets a fresh request ID, and the ID column is unique. Why are duplicates still possible?
A: The database sees each attempt as a new action. Retries must reuse one ID.
Extra: The ID identifies the intended action, not the individual send.

---

Q: [Ch00 / Commit and Retry] A database commits a payment, but the reply is lost. What makes retrying the same database write safe?
A: Reuse a client-chosen ID, enforced by a unique constraint in the same transaction as the payment.
Extra: Saving the marker separately lets a crash separate "recorded as handled" from the effect.

---

Q: [Ch00 / Async Replication] A leader acknowledges a write and dies before its follower copies it. What happens if that follower is promoted?
A: The acknowledged write is missing from the new system state.
Extra: An acknowledgement protects only what it waited for.

---

Q: [Ch00 / Sync Replication] A leader must wait for a follower that becomes unreachable. What is the cost of keeping that rule?
A: Writes stall until the requirement can be met.
Extra: Waiting trades latency and availability for safer acknowledged writes.

---

Q: [Ch00 / Failover] Leader replies wait for follower F1, while F2 copies asynchronously. Why is promoting F1 safer for acknowledged writes?
A: F1 had each write before the reply was sent; F2 might not.
Extra: This assumes F1 retained those writes durably.

---

Q: [Ch00 / Failover] Why stop the old leader before promoting a follower after a timeout?
A: The old leader may be slow rather than dead and could keep accepting writes.
Extra: Two active leaders can produce conflicting histories.

---

Q: [Ch00 / Replica vs Backup] An accidental `DELETE` commits on the leader. Why is an up-to-date follower no protection?
A: It copies the deletion too.
Extra: Recovery needs history from before the mistake, such as a backup.

---

Q: [Ch00 / Hash Placement] Why can Python's built-in `hash()` send the same string key to a different bucket after a restart?
A: String hashing is randomized per Python process by default.
Extra: Persistent placement needs a deterministic function over the same bytes.

---

Q: [Ch00 / Modulo Resharding] With evenly spread hashes, roughly what fraction of keys move when `hash mod N` changes from 4 to 5 buckets?
A: About 4/5.
Extra: Changing the divisor changes most remainders, not just those for one new bucket's share.

---

Q: [Ch00 / Hot Keys] One hash bucket has far more rows than the others. Why count rows per key before replacing the hash function?
A: A single frequent key sends all its rows to one bucket, even with good hashing.
Extra: Adding buckets alone does not split that key.

---

Q: [Ch00 / Time Zones] An event occurs at 20:00 UTC on 31 December 2026. What is its date in Manila (UTC+8)?
A: 1 January 2027, at 04:00.
Extra: Convert to the reporting zone before assigning a calendar day.

---

Q: [Ch00 / Future Times] Why store a future 9:00 New York appointment as local date, time and zone name rather than only as UTC?
A: Zone rules may change, and the intended 9:00 local time would then map to a different UTC instant.
Extra: For events that already happened, preserving the UTC instant is appropriate.

---

Q: [Ch00 / Ambiguous Time] Why can a bare local reading of 01:30 fail to identify an instant on a daylight-saving changeover?
A: When clocks move back, that reading can occur twice.
Extra: An offset or other disambiguating information is needed.

---

Q: [Ch00 / Clock Skew] Machine A stamps 12:00:00.200 and B stamps 12:00:00.150. Each clock may be wrong by up to 100 ms. Can you say B's event came first?
A: No. The stamps differ by 50 ms, while the clocks may disagree by up to 200 ms.
Extra: Timestamp order is reliable only when the gap exceeds the combined error bound.

---

Q: [Ch00 / Backlogs] Capacity is 100 records/s. Arrivals are 150/s for 2 minutes, then 80/s. How long after the spike does it take to drain an initially empty queue?
A: 300 seconds: a backlog of 6,000 divided by 20 spare records/s.
Extra: Drain time uses spare capacity, not total capacity.

---

Q: [Ch00 / Spare Capacity] A spike ends and arrivals now exactly equal processing capacity. What happens to the backlog?
A: It stays the same size.
Extra: A backlog shrinks only when processing is faster than arrivals.

---

Q: [Ch00 / Idle Capacity] Why can an idle hour not offset a rush that happens later?
A: Unused processing capacity is not stored, and a backlog cannot fall below zero.
Extra: Work that has not arrived cannot be completed in advance in this model.

---

Q: [Ch00 / Nearest-rank Percentile] With 10 sorted samples, which position gives the p95?
A: The 10th, because 9.5 rounds up.
Extra: In small samples, a high percentile can equal the maximum.

---

Q: [Ch00 / Mean vs Median] Nine requests take 10 ms and one takes 1,000 ms. Why is the 109 ms average a poor description of a typical request?
A: One slow value pulls it far above the 10 ms that most requests took.
Extra: p50 describes the middle; a tail measure and the maximum reveal slow cases.

---

Q: [Ch00 / Combining Percentiles] Why can you not average two servers' p95 latencies to get the overall p95?
A: A percentile depends on rank within all the values, which the two summaries do not preserve.
Extra: Pool the raw observations, then sort and rank them.

---

Q: [Ch00 / Missing Latencies] Why can excluding requests that never replied make p99 look better than users' experience?
A: It removes some of the worst outcomes from the sample.
Extra: Count them as failures or as exceeding the time cutoff.

---

Q: [Ch00 / DAG Parallelism] When may two tasks in a DAG overlap?
A: When neither depends on the other through any path, and each task's own parents have succeeded.
Extra: Lack of a direct edge is not enough, since an indirect path still imposes order.

---

Q: [Ch00 / DAG Cycles] Nothing is running or has failed, tasks remain, and none is ready. What does this reveal about the dependencies?
A: They contain a cycle.
Extra: Each task in the cycle waits on another, so none can become the first to run.

---

Q: [Ch00 / Missing Dependency] Why can a scheduler run a valid topological order and still produce wrong output?
A: The graph may omit a real dependency, allowing a task to run too early.
Extra: The scheduler enforces only the edges that were declared.
