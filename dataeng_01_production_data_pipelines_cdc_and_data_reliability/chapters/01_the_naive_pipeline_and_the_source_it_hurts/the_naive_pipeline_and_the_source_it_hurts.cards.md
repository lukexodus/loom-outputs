---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Shop Database] Why can a heavy read-only report slow down checkout?
A: It uses the same limited database resources that checkout needs.
Extra: Read-only limits what a query changes, not how much CPU, I/O or memory it uses.

---

Q: [Ch1 / Separate Sink] A team moves dashboards from the shop database to a separate sink. What new data risk do they take on in exchange for less competition with checkout?
A: The sink can diverge from the source, through delay or copying errors.
Extra: Extraction still reads the source, so a separate sink reduces the load problem without automatically removing it.

---

Q: [Ch1 / Consumers] A retrieval system answers from a product record with the wrong price. Why won't searching across many other records fix this?
A: Retrieval can select that specific bad record and pass its value straight into the answer.
Extra: Other correct records do not repair the one that was retrieved.

---

Q: [Ch1 / Full Refresh] A 6,000,000-row table is copied at 50,000 rows per second. How long does the copy take at that rate?
A: 120 seconds.
Extra: $6{,}000{,}000 / 50{,}000 = 120$; recompute as the table grows, because a once-acceptable full refresh can stop fitting its schedule.

---

Q: [Ch1 / Atomic Publish] A job empties the live table and then refills it in separately committed steps. It takes only two seconds. What should replace this design?
A: Build the new copy privately, check it, then publish it atomically.
Extra: Readers can arrive during any window, and a crash can leave the partial state in place long after two seconds.

---

Q: [Ch1 / Atomic Publish] A full-refresh job crashes before its publish transaction commits. What should readers see?
A: The complete old copy.
Extra: This holds only if all preparation is private and the switch to the new copy is atomic.

---

Q: [Ch1 / Freshness] A full copy runs every 15 minutes and takes 2 minutes. About how old can published data get just before the next publish?
A: About 17 minutes.
Extra: Atomic publish prevents partial views, not staleness; the age can reach the schedule gap plus the run time.

---

Q: [Ch1 / Job Success] Why is a zero exit code insufficient evidence that a copy job succeeded?
A: The job may have copied too little or never committed, yet still exited cleanly.
Extra: Failures must produce a nonzero exit, but success also needs checks on the published result.

---

Q: [Ch1 / Stalled Checkout] A poller takes row locks, then does slow processing before `COMMIT`. Why does checkout stall?
A: Writers to the locked rows must wait until the poller's transaction ends.
Extra: A blocked writer keeps the locks it already holds, so further transactions can queue behind it.

---

Q: [Ch1 / Source Harm] Contrast how locking reads and non-locking heavy reads can slow writers.
A: Locking reads make conflicting writers queue; heavy non-locking reads crowd them for shared resources.
Extra: Removing row locks fixes the queue but not the load from rows read and poll frequency.

---

Q: [Ch1 / Indexes] A frequent poller switches from a full scan to an index lookup. Which cost does the index reduce?
A: The work of searching for matching rows.
Extra: Polls still run and matching rows are still read, while writes now pay to maintain the index.

---

Q: [Ch1 / Long Transactions] A poller's transaction holds row locks but is sitting idle. Why can it still harm checkout?
A: The locks remain held until the transaction ends, whether or not it is doing work.
Extra: Keep slow work outside the lock-holding transaction.

---

Q: [Ch1 / Cursor Ties] With `updated_at > saved_time` and batches, when are rows permanently skipped?
A: When a batch ends partway through rows sharing one timestamp.
Extra: The next query excludes the unread tied rows; a unique key as tie-breaker gives every row a distinct position.

---

Q: [Ch1 / Cursor Ties] Why can `updated_at >= saved_time` with a batch limit stop making progress?
A: If the tied rows fill more than a batch, the cursor time never advances and rows are re-read.
Extra: A compound `(updated_at, id)` cursor moves through the tie group.

---

Q: [Ch1 / Keyset Paging] Why can `OFFSET` paging skip rows while the source is changing, when keyset paging does not skip them this way?
A: Rows leaving earlier positions shift later rows past the offset; keyset resumes after a value, not a row count.
Extra: Keyset paging still cannot see a late commit whose position is already behind the cursor.

---

Q: [Ch1 / Cursor State] A poller saves its new cursor, then crashes before committing that batch's rows. What goes wrong?
A: The restart resumes past rows the sink never stored.
Extra: Commit rows and cursor together, taking the cursor from the last row of that batch.

---

Q: [Ch1 / Soft vs Hard Delete] Why can an `updated_at` poller observe a soft delete but not a hard delete?
A: A soft delete leaves an updated row to read; a hard delete leaves no row to return.
Extra: The soft-delete mark must advance `updated_at` and survive until a poll reads it.

---

Q: [Ch1 / Intermediate States] An order changes from `paid` to `held` to `shipped` between two polls. Why can't polling faster guarantee that `held` is captured?
A: A state can still begin and end entirely between two polls.
Extra: Polling samples current state; it does not record every change.

---

Q: [Ch1 / Late Commit] Transaction A stamps a row at 10:00 but commits after the cursor has passed 10:01. Why is A's change missed?
A: It becomes visible with a position behind the cursor.
Extra: `updated_at` order does not record commit visibility order.

---

Q: [Ch1 / Lookback] A poller uses a 5-minute lookback. A transaction stamps a row and commits 12 minutes later, after the cursor has advanced past it. Why is a guarantee impossible here?
A: The delay exceeds the lookback window, so the row can fall before every later starting point.
Extra: The chapter's safety condition is that commit delay plus run time stays within $L$.

---

Q: [Ch1 / Lookback Trade-off] What is the price of increasing lookback to tolerate longer commit delays?
A: More repeated reads at the source and repeated processing at the sink.
Extra: The sink must handle re-reads safely, for example with an upsert by source key.

---

Q: [Ch1 / Lookback Boundary] Contrast what lookback can recover for a late update and for a hard delete.
A: It can re-read a late updated row within the window, but cannot re-read a deleted row.
Extra: Lookback widens the time range queried; it does not create evidence of a removal.

---

Q: [Ch1 / Invariants] Why express a pipeline invariant as a query that should return no rows?
A: Every returned row is a concrete violation to investigate.
Extra: An empty result covers only what the query compares, at the point it is meaningful to compare.

---

Q: [Ch1 / Reconciliation] Source and sink both have 1,000 rows. How can the sink still have the wrong key set?
A: One source key can be missing while one extra key is present.
Extra: Offsetting errors, such as a missed insert and a ghost row, leave the counts equal.

---

Q: [Ch1 / Key vs Value Checks] A late update was missed, but key-set reconciliation passes. What additional check is needed?
A: A comparison of values for matching keys.
Extra: Value checks detect differences only in the columns they compare.

---

Q: [Ch1 / Load Errors] Each source key should appear once, but a newly added join produces repeated sink keys. What mechanism should you suspect?
A: Join fan-out.
Extra: Reconciliation exposes the symptom; inspect the join's matches to establish the cause.

---

Q: [Ch1 / Moving Source] A live reconciliation reports a source-only key just created at the source. What must you do before calling it a pipeline violation?
A: Apply a comparison cut-off and recheck.
Extra: A moving source can produce temporary differences that are only replication delay.

---

Q: [Ch1 / Invariant Boundary] Source-to-sink checks all pass. Why does that not show the pipeline is safe for checkout?
A: Data checks do not measure the load or blocking that extraction caused at the source.
Extra: Judge source safety separately: what the poller holds and for how long, what it reads and how often.
