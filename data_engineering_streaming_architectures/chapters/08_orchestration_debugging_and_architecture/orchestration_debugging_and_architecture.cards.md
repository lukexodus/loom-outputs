---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Data Intervals] The run owning `[1 Mar 00:00, 2 Mar 00:00)` is delayed and executes on 5 March. Why should its filter use the interval instead of `now()`?

A: The interval is fixed by the planned tick, so a late or repeated run still selects the same slice. `now()` moves with execution time.

Extra: The same slice gives the same result only if input and code are unchanged and the output is overwritten.

---

Q: [Ch08 / Data Intervals] A daily run owns `[1 Mar 00:00, 2 Mar 00:00)`. A record is stamped exactly `2 Mar 00:00`. Which run owns it?

A: The next run, for the interval starting 2 March. A half-open interval includes its start and excludes its end.

Extra: Adjacent half-open intervals neither overlap nor leave a gap at the boundary.

---

Q: [Ch08 / Data Intervals] A run's interval has closed. Why does that not prove its input is complete?

A: The clock closes the interval, but records belonging to it can still arrive late.

Extra: Completeness needs its own readiness signal or check, plus a policy for late data.

---

Q: [Ch08 / DAGs] What is the difference between a DAG's control flow and its data flow?

A: Control flow decides who may start and when. Data flow is where records are written and read.

Extra: An edge `A → B` orders the tasks but does not by itself move A's records to B.

---

Q: [Ch08 / DAGs] An hourly job overwrites one daily output path. Every run succeeds. What goes wrong?

A: Each run replaces the earlier hours' output. The output partition must be as fine as the interval each run replaces.

Extra: Overwrite makes reruns safe only when the replaced scope matches the run's owned slice.

---

Q: [Ch08 / Retries] A task has `retries = 3`. What question must you answer before trusting that setting?

A: "What happens if each step runs twice?"

Extra: Retries repeat work. Fixed input, replaceable output and all-or-nothing effects are what make repetition safe.

---

Q: [Ch08 / Task Boundaries] One task writes to a database and then charges a card. Why split it and put the charge last?

A: A failed database step can then retry without reaching the card call, and the charge starts only after the write has succeeded.

Extra: The charge task can still be retried, so the call also needs a stable idempotency key.

---

Q: [Ch08 / Zombies] The orchestrator marks an attempt dead and starts another. Why can the old attempt still corrupt the output?

A: "Dead" is only the orchestrator's judgment, such as after missed heartbeats. The old process may still be running and able to write.

Extra: Safe to rerun is not the same as safe against a late writer.

---

Q: [Ch08 / Fencing] A worker generates a fencing token and logs it, but storage accepts every write. Why is nothing fenced?

A: The system receiving the protected write must reject stale tokens. A token nobody enforces stops nothing.

Extra: For any proposed token, ask which system rejects the old number.

---

Q: [Ch08 / Fencing] Why must the token check and the protected write be one atomic step?

A: Otherwise a newer attempt can take over between the check and the write, and the old attempt still writes after passing the check.

Extra: A conditional write or a check inside the same transaction closes this gap.

---

Q: [Ch08 / Retries] Across attempts of one operation, how does a fencing token differ from an idempotency key?

A: The fencing token changes on every attempt, to shut out older writers. The idempotency key stays the same, to recognize a repeated effect.

Extra: One identifies who is current; the other identifies which operation this is.

---

Q: [Ch08 / Backfills] You fix a bug and recompute last March's sales, which join an exchange-rate lookup. Which rates should the join use?

A: The rates that applied at each event's time, not today's rates.

Extra: New logic does not imply new reference facts.

---

Q: [Ch08 / Backfills] Each day's balance adds to the previous day's. You correct 3 March. Why is rerunning only 3 March insufficient?

A: Every later balance was built on the old value. Rerun in date order from 3 March through the latest published date.

Extra: A date should run only after the dates it depends on are final.

---

Q: [Ch08 / Backfills] A backfill's input partition has expired, and the job is idempotent with overwrite. What must happen, and why?

A: The run must fail without writing. Otherwise it can faithfully replace good output with an empty result.

Extra: Check input retention before anything deletes or replaces output.

---

Q: [Ch08 / Backfills] A corrected recompute no longer produces a row that exists in the target. Why is upsert alone not enough?

A: Upsert inserts or updates the rows it receives, so the obsolete row stays behind.

Extra: Replace the whole owned slice atomically, or delete the missing keys explicitly.

---

Q: [Ch08 / Backfills] A team wants 30 backfill runs in parallel to finish sooner. What determines the safe limit?

A: The spare capacity of the tightest shared resource after live work is served.

Extra: Where dates depend on each other, parallelism can also produce wrong results.

---

Q: [Ch08 / Quality Gates] In write-audit-publish, why must the audit happen while the new data is still hidden?

A: So readers never see data that fails a blocking check; they keep the old version until an atomic publish.

Extra: Passing proves only that the encoded checks passed, not that the data is correct.

---

Q: [Ch08 / Quality Gates] How does a failed blocking check differ from a failed warning check for readers?

A: Blocking keeps readers on the old version. Warning lets the new version publish and records the failure for follow-up.

Extra: A warning with nobody assigned to look at it protects nothing.

---

Q: [Ch08 / Quality Gates] Two concurrent runs share one staging table. How can unaudited data reach readers despite write-audit-publish?

A: One run can overwrite staging after the other's audit but before its publish, so the published data is not the audited data.

Extra: Give each run its own staging area.

---

Q: [Ch08 / Quarantine] A change stream's `insert` for an order fails validation and the order's later `update` events depend on it. Why is skipping only the insert unsafe?

A: Later records would be applied to missing or wrong state. Hold the affected key or stop, instead of continuing past it.

Extra: Quarantine keeps healthy records moving only when they do not depend on the skipped one.

---

Q: [Ch08 / Quarantine] Why wait for the dead-letter write to be acknowledged before committing the source offset?

A: A crash in between then causes reprocessing, possibly a duplicate quarantine entry, instead of losing the record at this step.

Extra: A stable quarantine key makes that duplicate harmless, and topic retention still limits repair time.

---

Q: [Ch08 / Observability] A daily total is wrong but every task is green. Where should you measure first?

A: Compare the same slice at a middle boundary of the pipeline, using the same grain and filter.

Extra: The result shows which half holds the fault; green status says nothing about data correctness.

---

Q: [Ch08 / Observability] Total consumer lag is rising. Why check per-partition arrival and processing rates before adding consumers?

A: One hot or stalled partition may cause the lag, and more consumers in the same group cannot split a single partition's work.

Extra: Totals and averages can hide one stuck partition or key.

---

Q: [Ch08 / Observability] An event-time job has zero consumer lag but its windowed output is stale. What should you inspect?

A: The per-partition watermark inputs, especially each partition's newest event time.

Extra: A quiet partition can hold back the combined watermark unless idleness is handled.

---

Q: [Ch08 / Observability] Yesterday's report was wrong, but the table contains all the rows today. Why query it as of the report run's snapshot?

A: To learn whether the data was there when the report read it. Present completeness does not prove past completeness.

Extra: This depends on the old snapshot still being retained.

---

Q: [Ch08 / Debugging] Two rows share an event ID. What does comparing their source log positions tell you?

A: The same position means one log record took effect twice downstream. Different positions mean the log holds two records with that ID, so look at or before the append.

Extra: Compare topic, partition and offset together, since offsets are unique only within a partition.

---

Q: [Ch08 / Fault Drill] You deploy a fix for a job that double-counted last week. Why is the incident still open?

A: Old output and everything derived from it remain wrong until repaired and rechecked.

Extra: Repair is complete only when the affected data passes the original check.

---

Q: [Ch08 / Fault Drill] Why can removing duplicates only in the final report be an inadequate fix?

A: Stored data stays duplicated, so other consumers and derived tables can still use the repeats.

Extra: Stop the repeat where it takes effect, then repair what was already stored.

---

Q: [Ch08 / Capstone] A replay is planned after three days, but the sink remembers event IDs for only 24 hours. What is the risk?

A: Replayed events whose IDs were forgotten can be accepted again as new, creating duplicate effects.

Extra: Deduplication guarantees end at the scope and time for which IDs are remembered.

---

Q: [Ch08 / Capstone] A pipeline uses Kafka transactions and also calls a payment service. Why can a retry still charge twice?

A: The Kafka transaction does not cover the external payment call.

Extra: The payment side needs its own protection, such as an idempotency key it enforces.

---

Q: [Ch08 / Capstone] Arrivals are 8,000 events/s, capacity is 10,000 events/s and the backlog is 7,200,000 events. How long does draining take at these rates?

A: One hour: 7,200,000 ÷ (10,000 − 8,000) = 3,600 seconds.

Extra: Backlog drains only with spare capacity, not total capacity.

---

Q: [Ch08 / Capstone] What do you trade for fresher tables when you shorten the commit interval?

A: More small files.

Extra: Choose the interval from the stated freshness need, and budget for compaction.

---

Q: [Ch08 / Capstone] Source and warehouse counts and sums match. Why can a real sale still be missing?

A: If it never reached the source, both compared sides omit it.

Extra: Reconciliation shows agreement only between the boundaries you compare.

---

Q: [Ch08 / Capstone] For any arrow in a proposed pipeline, what two-part question exposes its failure behavior?

A: "If it crashes right here, what is left behind, and what happens next?"

Extra: A lost reply is a key case: the write may have succeeded even though the sender retries.
