---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Interval Functions] Why does calling `now()` inside a transformation threaten reruns?
A: It adds a hidden input that changes on every run, so identical code and parameters can select or compute different data.
Extra: Pass `start` and `end` in from outside, so a rerun names the same interval.

---

Q: [Ch3 / Interval Functions] A "last 24 hours" job fails at 02:00 and is rerun at 08:00. What goes wrong?
A: The window slides 6 hours, so the rerun processes a different slice and skips the first 6 hours of the intended one.
Extra: A relative phrase describes a moving window; explicit boundaries name a fixed one.

---

Q: [Ch3 / Interval Boundaries] An event is stamped exactly at `end` of one daily interval. Which run owns it?
A: The next one, because membership is `start <= event_time < end`.
Extra: Half-open intervals let neighbors touch without overlap or gap.

---

Q: [Ch3 / Late Data] A job filtering on a closed `event_time` interval gives a higher total on rerun, with unchanged code and parameters. How can this happen?
A: Events that happened inside the interval arrived after the first run.
Extra: An event-time filter fixes which times qualify, not which records have arrived. Reproduction also needs a snapshot or an ingestion cutoff.

---

Q: [Ch3 / Hidden Inputs] Last month's event rows are frozen, but a rerun moves revenue between regions. What should you suspect first, given unchanged code and parameters?
A: A joined lookup table, such as customer-to-region, has changed.
Extra: Every source is an input, so version it or read it as of the required time.

---

Q: [Ch3 / Time Zones] Why can `end = start + 24h` be wrong for a local-calendar day?
A: Daylight saving transitions can make that day 23 or 25 hours long.
Extra: Build both local midnights in the named zone, then convert each one.

---

Q: [Ch3 / Determinism] A top-10 job returns a different tenth row from identical data. There is a tie for tenth place. What is the fix?
A: Sort explicitly with a unique tie-breaker, such as score then `id`.
Extra: `ORDER BY score` alone does not define the order among tied rows.

---

Q: [Ch3 / Idempotent Writes] Why does wrapping an `INSERT` in a transaction not make a job idempotent?
A: A transaction makes one attempt all-or-nothing, but a second successful attempt inserts the rows again.
Extra: Atomicity covers partial execution; idempotency covers repeated execution.

---

Q: [Ch3 / Write Strategy] When do you replace a slice instead of upserting by key?
A: When you hold the complete slice, so anything absent from the new result should disappear. Upsert when you hold only some keyed records.
Extra: A plain upsert never removes a key that it did not receive.

---

Q: [Ch3 / Deletions] A source order is deleted, and the incremental job only upserts. What happens in the target?
A: The old row lingers. You need slice replacement or an explicit deletion marker.
Extra: A uniqueness check will not catch this stale row.

---

Q: [Ch3 / Delete-and-Insert] A job deletes June 5 but its `INSERT` also emits some June 4 rows. Why is this unsafe on rerun?
A: The June 4 rows are never cleared, so each run adds them again or hits a key conflict.
Extra: Every inserted row must lie inside the deleted slice.

---

Q: [Ch3 / Upsert Semantics] Why does `ON CONFLICT ... DO UPDATE SET total = t.total + EXCLUDED.total` break reruns?
A: Each replay adds the same contribution again. Assign the recomputed value: `total = EXCLUDED.total`.
Extra: This assumes `EXCLUDED.total` is the complete value for that key, not a delta.

---

Q: [Ch3 / Upsert Keys] A job assigns a random UUID to each output row and upserts on it. Why do reruns duplicate data?
A: The same business record gets a new key each run, so no conflict occurs.
Extra: The conflict key must be stable across reruns and enforced as unique.

---

Q: [Ch3 / Unknown Outcomes] The client times out while waiting for a commit. What may you assume about the write?
A: Nothing: it may or may not have committed.
Extra: An idempotent write makes retrying safe in either case.

---

Q: [Ch3 / Concurrent Runs] A slower run using older input finishes after a newer run for the same slice. What must the write protocol prevent?
A: The older result overwriting the newer one, for example with a version check at write time.
Extra: Taking turns prevents interleaving, but a lock alone does not stop a stale run from going last.

---

Q: [Ch3 / Atomic Publish] How does the guarantee of atomic publish differ from that of an idempotent write?
A: Atomic publish controls what readers see during the change. Idempotency controls the result after repeating it.
Extra: An atomic append can still duplicate data on every rerun.

---

Q: [Ch3 / Direct Writes] A job rewrites a live file in place and nearly always succeeds. Why is it still unsafe?
A: Readers can act on partial output during an otherwise successful run.
Extra: Wrong results can spread downstream before the job finishes.

---

Q: [Ch3 / Staging] Why validate in a staging area before the swap?
A: A failed check can then stop the publish while readers still see the old complete version.
Extra: Staging must be outside every reader's path, or it is already published.

---

Q: [Ch3 / Pointer Reads] A reader resolves the "current run" pointer once for each of two files. What can go wrong?
A: A swap between the lookups gives the reader files from different versions.
Extra: Resolve the pointer once and use that run folder for the whole read.

---

Q: [Ch3 / Storage Semantics] A rename-based publish works on a local filesystem. Why can it fail to be atomic on a basic object store?
A: The "folder rename" may be many per-object copies and deletes, which readers can observe midway.
Extra: Switch a single manifest or pointer object instead, if the store can replace it atomically.

---

Q: [Ch3 / Durability] In a rename-based publish, what is the risk of skipping `fsync` on the staged data before the swap?
A: After power loss, the published name can point to missing or incomplete data.
Extra: Atomic visibility does not imply durability.

---

Q: [Ch3 / Durability] Why `fsync` the parent directory after an atomic rename on a POSIX filesystem?
A: To make the name change itself durable; otherwise a crash can undo the publish.
Extra: Syncing file contents does not necessarily persist the directory entry.

---

Q: [Ch3 / Debugging] A daily-sales total is too high. Why check uniqueness at the declared grain first?
A: It quickly exposes duplicate rows from repeated appends or join fan-out.
Extra: If keys are unique, compare values, since a single row can still be double-counted.

---

Q: [Ch3 / Debugging] An output total is too low. What query turns the gap into specific rows?
A: A missing-key query: an anti-join from independently selected source records to the output.
Extra: If no keys are missing, compare values key by key.

---

Q: [Ch3 / Reconciliation] Why is copying the job's filter into the reconciliation query dangerous?
A: A bug in the filter is reproduced on both sides, so the totals agree while rows are missing.
Extra: Derive the check independently from the output's definition.

---

Q: [Ch3 / Reconciliation] Source and output have equal row counts and sums. How can the output still be wrong?
A: Values can be assigned to the wrong keys, or errors can offset each other.
Extra: Compare key by key and value by value.

---

Q: [Ch3 / Fan-out] A join multiplies order rows. Why is adding `DISTINCT` a poor fix?
A: It leaves the wrong join cardinality in place and can remove legitimately identical values.
Extra: Fix the join keys, or aggregate the many side to the required grain before joining.

---

Q: [Ch3 / Verification] A job passes a run-twice test. What has this not shown?
A: That the output is correct.
Extra: A job can produce the same wrong answer every time.
