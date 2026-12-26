---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Backfill Nondeterminism] You rerun March today with unchanged code and input, but every "account age in days" value has grown. What kind of hidden input caused this?
A: A clock read: the code measures against the run time instead of a time tied to the data.
Extra: Replace "now" with a recorded business or event time, so the answer does not depend on the run day.

---

Q: [Ch8 / Backfill Nondeterminism] Why can joining old orders to the *current* customer table rewrite history during a backfill?
A: It attaches today's attributes to events that happened when different values applied.
Extra: Join as of the business time, using an unchanging copy of the reference data.

---

Q: [Ch8 / Backfill Nondeterminism] "Keep the latest row per key" picks different winners on two runs over identical input. What must the ordering have?
A: A tie-breaker that makes the order total and stable.
Extra: Sorting on a non-unique column leaves the choice among tied rows to execution details.

---

Q: [Ch8 / Stale Overwrite] A backfill reads a row, the live pipeline then updates it, and the backfill writes its result. Why is the outcome wrong even though the backfill overwrites rather than appends?
A: The older read replaces the newer value.
Extra: Overwriting stops rows piling up, but it does not make them fresh.

---

Q: [Ch8 / Version Guard] What kind of backfill error gets past a version guard: an older record version, or a changed lookup table?
A: The changed lookup table.
Extra: The guard compares record versions only, so it cannot see changes in lookups, clocks or tie ordering.

---

Q: [Ch8 / Reprocessing] Why record an end position for each input partition, as well as a start position?
A: So a rerun cannot pick up records that arrived after the original range.
Extra: A pinned range fixes which input is read. Code and reference data still need their own pins.

---

Q: [Ch8 / Reprocessing] A job is deterministic but writes with plain append. Is it safe to rerun?
A: No. It computes the same rows and stores them again.
Extra: Safe reruns need both a deterministic calculation and an idempotent write.

---

Q: [Ch8 / Reprocessing] A job upserts by key but reads a live exchange rate. What can still change on a rerun?
A: The stored values: the write is idempotent, but the calculation is not deterministic.
Extra: An idempotent write prevents accumulation from repeated keys, not drift from hidden inputs.

---

Q: [Ch8 / Reprocessing] Why can't the live source database usually stand in for lost log history during a replay?
A: It holds current state, not the sequence of past values.
Extra: Once retention removes raw history, replay from that log is no longer possible.

---

Q: [Ch8 / Schema Versions] The newest schema change passed its compatibility check. Why might a backfill over two years of data still fail to decode?
A: The check may not cover every older writer version in the pinned range.
Extra: List all writer versions in the range first, then decode each record according to its own.

---

Q: [Ch8 / Schema Versions] Old records lack `visibility`. What must be true before you fill them with `"public"`?
A: There is evidence that those records really were public, such as a documented fact or as-of reference data.
Extra: Without evidence, mark the value unknown, because a convenient default invents history.

---

Q: [Ch8 / Schema Versions] Converting a `discount` field with `if value:` silently damages which legitimate records?
A: Records whose discount is zero, because they are treated as missing.
Extra: Test for absence explicitly, for example with `is None` in Python.

---

Q: [Ch8 / Schema Versions] A record cannot be converted to the current shape with any supported source for its values. What should the backfill do with it?
A: Quarantine it with a reason.
Extra: Every input record should end up converted or accounted for, never silently dropped.

---

Q: [Ch8 / Validation] A backfilled table has exactly the same row count as expected. What has this *not* shown?
A: That the keys and values are correct.
Extra: A lost row plus a duplicate, or a wrong amount, can leave the count unchanged.

---

Q: [Ch8 / Resumable Backfill] A job crashes partway and someone proposes restarting "from roughly where it failed". What should decide the restart point instead?
A: Stored chunk checkpoints, with unfinished chunks recomputed and overwritten.
Extra: Guessing risks both skipped input and doubled effects.

---

Q: [Ch8 / Resumable Backfill] In a resumable backfill, what is the difference between the jobs of chunk overwrite and the checkpoint?
A: Overwrite makes redoing a chunk safe; the checkpoint records which chunks can be skipped.
Extra: A checkpoint alone cannot protect a chunk that wrote data and crashed before being marked.

---

Q: [Ch8 / Resumable Backfill] The sink and checkpoint store cannot share a transaction. Why write the data *before* marking the chunk done?
A: A crash then causes a safe redo, whereas marking first could skip data that was never written.
Extra: This order is safe only if the data write is idempotent.

---

Q: [Ch8 / Resumable Backfill] A rebuilt chunk should no longer contain one key, but the job only upserts. What goes wrong?
A: The obsolete row stays in the target.
Extra: A true chunk overwrite replaces the chunk's whole contents, including removals.

---

Q: [Ch8 / Deduplication] Bronze holds repeated deliveries and you are summing immutable payments. At what grain do you deduplicate before `SUM`?
A: One row per event ID.
Extra: For a changing entity, where you want current state, the grain is instead the latest version per business key.

---

Q: [Ch8 / Shadow Build] A migration runs `SET amount = amount / 100` in place and is retried after a partial commit. Why is this dangerous?
A: Already converted rows get divided again.
Extra: Rebuilding a shadow table from pinned input derives each value from the original, not from the previous attempt.

---

Q: [Ch8 / Shadow Validation] You expected a fix to change 500 rows, and the comparison shows no unexplained differences but only 300 changed. Is the shadow ready?
A: No. Some expected corrections did not happen.
Extra: Validation must show both no unexplained changes and all intended ones.

---

Q: [Ch8 / Shadow Validation] Why require at least one check from outside the old and shadow tables?
A: Comparing the two cannot reveal an error they both share.
Extra: An independent control, such as a source total produced by separate logic, can expose it.

---

Q: [Ch8 / Swap] Why can removing delete records *before* selecting the latest version per key bring a deleted row back?
A: An older insert or update then appears to be the latest version.
Extra: Pick the latest change first, then drop keys whose latest change is a delete.

---

Q: [Ch8 / Swap] Keeping the old table is not enough for rollback after a swap. What two other things must remain available?
A: The old code and a replayable offset to catch the old table up.
Extra: Without replay, rolling back loses every change applied since the swap.

---

Q: [Ch8 / Swap Incident] Values look wrong minutes after a table swap. What do you do before renaming tables or moving offsets?
A: Pause the writer.
Extra: Stopping further writes keeps the state from changing while you diagnose it.

---

Q: [Ch8 / Live Backfill] A key changes between the low and high markers of a chunk read. Why discard that key from the chunk buffer?
A: You cannot know whether the read saw the old or new value, so the logged change wins.
Extra: The markers and changes must be observed in one log order for the window to mean anything.

---

Q: [Ch8 / Live Backfill] What breaks if a chunk read misses a change that was logged *before* its low marker?
A: The stale chunk row is not removed by the window and can overwrite the newer value.
Extra: The read must include everything logged before the low marker.

---

Q: [Ch8 / Catch-up] Changes arrive at 1,000 per second and your backfill applier handles 900. Will waiting longer reach cutover?
A: No. The lag grows by about 100 changes per second.
Extra: Catch-up requires the apply rate to exceed the arrival rate.

---

Q: [Ch8 / Live Backfill] Why can't the current-state-by-key merge recipe be reused unchanged for a consumer that adds every event into a running total?
A: Replaying or merging events can count contributions more than once or lose them.
Extra: Recompute totals safely, for example by overwriting pinned partitions from deduplicated input.

---

Q: [Ch8 / CDC Design] A PostgreSQL table with no replica identity is added to a publication that publishes updates and deletes. Where does the failure appear?
A: At the source: `UPDATE` and `DELETE` statements on that table fail.
Extra: Check every captured table's identity before publishing it, since this can break the application itself.

---

Q: [Ch8 / CDC Design] Why can confirming a log position before durably storing its changes lose data permanently?
A: The source may discard that history, so a crash leaves nothing to replay.
Extra: Persist first, then confirm; the resulting redelivery must be harmless.

---

Q: [Ch8 / Lost Slot] After losing a replication slot, why is upserting a fresh snapshot insufficient?
A: Rows deleted during the gap are absent from the snapshot and remain as ghosts in the sink.
Extra: Recovery needs ghost-row removal, coordinated with the new change stream.

---

Q: [Ch8 / Polling Capture] How can a poller using `updated_at > last_seen` miss a row that was not deleted?
A: A transaction with an earlier timestamp commits after the cursor has already passed it.
Extra: Polling also misses hard deletes and intermediate states, so these must be ruled out or repaired.

---

Q: [Ch8 / Watermarks] A watermark says the 10:00 window can be published. Does it guarantee no more 10:00 events will arrive?
A: No. It is a decision about when to publish.
Extra: The design still needs a rule for late events.

---

Q: [Ch8 / Capstone Build] One transaction updates the same row twice with the same LSN. What lets the sink keep the final version?
A: Ordering by `(lsn, seq)`, where `seq` gives the order within the transaction.
Extra: Comparing LSN alone leaves the two changes tied.

---

Q: [Ch8 / Aggregates] An order moves from region A to region B. Which regional totals must be recomputed?
A: Both A and B.
Extra: Updating only the new group leaves the order's old contribution behind.

---

Q: [Ch8 / Chaos Test] Every component passes its own test. Why run faults that overlap?
A: To test the assumptions between components, where individually correct parts can fail together.
Extra: Passing covers that run only, not every possible ordering of faults.

---

Q: [Ch8 / Incident Triage] A dashboard total is wrong. After naming the broken invariant, which layer do you fix first?
A: The earliest layer that violates it.
Extra: Patching gold over bad silver lets the next recomputation restore the wrong number.

---

Q: [Ch8 / Recovery] A corrected value has the same log position as the bad one, and the sink accepts only newer positions. How do you repair it?
A: Rebuild into a shadow table, validate and swap.
Extra: The guard cannot tell a deliberate same-position correction from a duplicate delivery.

---

Q: [Ch8 / Verification] Source and sink match perfectly. Why can the values still be wrong?
A: Agreement proves faithful copying, not that the source values are correct.
Extra: Correctness needs independent truth, which fails if the same faulty code produced both sides.

---

Q: [Ch8 / Incident Closure] A rebuild has corrected every bad balance. Why might the incident still be open?
A: Emails or decisions based on the bad values may already have had effects.
Extra: A data rebuild corrects stored state, so downstream actions need separate follow-up.
