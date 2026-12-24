---
deck: Learning::data_engineering_streaming_architectures
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Log and Offsets] Why does adding records to an append-only log leave existing offsets valid?
A: New records go only at the end, so no earlier record changes position.
Extra: Deleting old records can make an offset unavailable, even though later records keep their own offsets.

---

Q: [Ch01 / Reader Position] A reader has finished processing offsets 0 through 4. What next-read position should it save?
A: 5.
Extra: A reader position names the next record wanted, not the last one handled.

---

Q: [Ch01 / Reader Independence] Why can a slow reader and a fast reader use one log without taking records from each other?
A: Reading changes only that reader's own position, not the log.
Extra: [Verified] The unit ran its slow-reader example in Python. Retention can still remove records before a slow reader reaches them.

---

Q: [Ch01 / Corrections] A payment event with the wrong amount is already in the log, and other readers have processed it. How should you fix it?
A: Append a correction event that readers understand.
Extra: [Inference] Editing the old record would not make readers that already passed it process it again.

---

Q: [Ch01 / Derived State] An operator edits a derived balance table directly, without appending an event. What happens to that edit after a rebuild?
A: It disappears.
Extra: In a log-first design, the rebuild computes the table from events, so an edit outside the log is not an input.

---

Q: [Ch01 / Replay] A fold reads today's exchange rate from a changeable table for each old purchase. Why can a replay give different totals?
A: The result depends on a hidden input that may have changed.
Extra: The same events are not enough. The rule's other inputs and the event order must also be the same.

---

Q: [Ch01 / Deterministic Replay] An event's processing depends on a random discount. How can replay reproduce the original discount?
A: Choose it once and record the value in the event.
Extra: Recording the result turns a changing input into fixed history.

---

Q: [Ch01 / Idempotence] Which is idempotent when repeated back to back: "set quantity to 8" or "add 8 to quantity"?
A: "Set quantity to 8."
Extra: A second set leaves the same state, while a second add builds on the first. This does not protect against stale, out-of-order sets.

---

Q: [Ch01 / Event Identity] Why must a retry reuse the original event ID instead of creating a new one?
A: The ID lets the processor recognize both attempts as the same action.
Extra: Create the ID per intended action, not per delivery attempt.

---

Q: [Ch01 / Atomic Deduplication] A processor saves a balance change and its event ID in separate transactions. It crashes between them, after saving the balance. What can a retry do?
A: Apply the change a second time.
Extra: [Inference] Save the effect and ID in one transaction so that neither can persist alone.

---

Q: [Ch01 / Deduplication Boundary] A transaction records an event ID and queues nothing, then the processor sends an email directly. Why can a retry still cause a problem?
A: The email is outside the database transaction, so the two cannot commit together.
Extra: [Inference] A crash around the send can lead to a repeated or missing email, depending on whether the ID was committed first.

---

Q: [Ch01 / Rebuild] You reset derived state but keep the memory of applied event IDs, then replay from the beginning. What goes wrong?
A: Previously applied events are skipped, so the state is not rebuilt.
Extra: [Inference] Reset the state and its deduplication memory together.

---

Q: [Ch01 / Kafka Commit Timing] A consumer commits its offset only after finishing the work. What failure can cause repeated work?
A: A crash after the work but before the commit.
Extra: [Inference] On restart it resumes from the older committed offset, so the work needs protection against repeats.

---

Q: [Ch01 / Kafka Commit Timing] A consumer commits before doing the work, then crashes before finishing. What is the risk after restart?
A: The unfinished record is skipped.
Extra: [Inference] The committed offset already says to resume after it, unless someone rewinds the offset.

---

Q: [Ch01 / Kafka Recovery] A consumer returns after an outage and its committed offset is older than the retained log. Which setting governs where it resets?
A: `auto.offset.reset`.
Extra: Resetting cannot recover deleted records. The setting can choose a position or cause an error.

---

Q: [Ch01 / Kafka Retention] Why can a lagging consumer group lose access to records it has never read?
A: Retention removes old data by age or size, without waiting for that group's committed offset.
Extra: `retention.ms` is not an exact deletion time, so records older than it may still be present for a while.

---

Q: [Ch01 / Retention vs Compaction] What makes a record eligible for removal under key-based compaction, unlike age or size retention?
A: A newer record exists for the same key.
Extra: Eligibility does not mean immediate removal. Tombstones also have their own later cleanup.

---

Q: [Ch01 / Compaction Lag] Why must a changelog reader still handle several records for one key in a compacted topic?
A: Compaction runs lazily in the background.
Extra: The reader applies records in order, so a later value replaces an earlier one.

---

Q: [Ch01 / Compaction and Deltas] A key has the delta records `+5`, then `+3`, in a compacted topic. If compaction removes `+5`, what total does a fresh reader compute from zero?
A: 3 instead of 8.
Extra: [Inference] Each changelog record should carry the value needed for current state, such as `8`, not depend on discarded deltas.

---

Q: [Ch01 / Tombstones] A lagging reader has an old row, and the tombstone that deletes it is removed before the reader sees it. What can remain wrong?
A: The reader can keep the deleted row.
Extra: [Inference] Removing the tombstone does not reach into state the reader saved earlier.

---

Q: [Ch01 / Tombstones] A product's stock falls to zero, but the product still exists. Should its changelog record be `0` or null?
A: `0`.
Extra: [Inference] A null value is a tombstone, which means the key should be deleted.

---

Q: [Ch01 / Bounded vs Unbounded] Two jobs read the same log. One stops at offset 999, and the other waits for new records. Which read is bounded?
A: The one that stops at offset 999.
Extra: The boundary belongs to the read, so one log can serve both bounded and unbounded jobs.

---

Q: [Ch01 / Incremental Processing] A full recompute and an incremental job report different totals at the same cutoff. Should this be accepted as normal incremental approximation?
A: No. Investigate the saved state, input records, order and processing logic.
Extra: With correct saved state, the same records and order, and deterministic logic, the totals should agree.

---

Q: [Ch01 / Saved State] An incremental job restores its totals and read position but loses its applied event IDs. Why can a later retry be counted twice?
A: The job no longer recognizes that the event is already in the total.
Extra: When deduplication is needed, the ID memory is part of the saved state.

---

Q: [Ch01 / Completeness] A batch report finishes successfully, then a sale from the reporting day arrives after its input cutoff. Why is the report missing it?
A: The batch includes only the records it read before its boundary.
Extra: A finished job does not prove that all real-world data for the period had arrived.

---

Q: [Ch01 / Latency and Completeness] What is the cost and possible benefit of waiting longer before publishing a result?
A: The answer is later, but it may include more late-arriving records.
Extra: Waiting longer does not by itself guarantee that nothing else will arrive.
