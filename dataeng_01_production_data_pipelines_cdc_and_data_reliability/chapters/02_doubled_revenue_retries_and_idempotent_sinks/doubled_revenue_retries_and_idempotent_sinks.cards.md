---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Retry Incident] Why does rerunning a partly committed, append-only load from the start inflate revenue?
A: The committed rows survive the crash, and the rerun appends them again.
Extra: Only committed rows double; rows from an uncommitted batch never persisted.

---

Q: [Ch02 / Retry Incident] A load has three batches, each worth 300. It commits two, crashes, then reruns all three successfully into the same append-only table. What does `SUM` return?
A: 1,500 (600 left by the failed run plus 900 from the rerun).
Extra: The excess over the true 900 is exactly what the failed run had committed.

---

Q: [Ch02 / Retry Incident] A whole load runs in one transaction. It commits, but the scheduler misses the success signal and reruns it. Are append-only rows protected?
A: No. The rerun is a new transaction and appends every row again.
Extra: A transaction prevents a half-applied attempt, not a second complete one.

---

Q: [Ch02 / Ambiguity] A sink write times out with no acknowledgment. What can the sender conclude about whether it was applied?
A: Nothing. It may never happen, may still be pending, or may already be applied.
Extra: A timeout reports missing information, not a failed write.

---

Q: [Ch02 / Delivery Semantics] What risk do you trade away, and what risk do you accept, when you resend until you receive an OK?
A: You guard against loss and accept duplicates.
Extra: This at-least-once promise avoids loss only if retrying continues and eventually succeeds.

---

Q: [Ch02 / Delivery Semantics] A consumer advances its bookmark before the sink confirms the write, then crashes. What delivery behavior does this create, and what can go wrong?
A: At-most-once: the record can be skipped and lost.
Extra: Advancing only after confirmation gives at-least-once, where the record may instead repeat.

---

Q: [Ch02 / Verification] Source and sink have equal row counts. How can the load still be wrong even if every row looks well formed?
A: One record can be missing while another is duplicated, so the errors cancel in the count.
Extra: Reconcile which keys are present and what values they hold.

---

Q: [Ch02 / Idempotency] Why is `SET balance = 100` safe to repeat while `SET balance = balance + 100` is not?
A: The first assigns a fixed state; the second changes whatever state is already there.
Extra: Repeatability is about the effect on state, not about how often the code runs.

---

Q: [Ch02 / Idempotency] Is `UPDATE orders SET status = 'paid', updated_at = now() WHERE id = 7` strictly idempotent across separate retries?
A: No. `updated_at` can receive a different value on each attempt.
Extra: Using `UPDATE` does not itself make an operation idempotent; both values and target rows must be stable.

---

Q: [Ch02 / Idempotency] A retry runs `UPDATE accounts SET reviewed = true WHERE created_at < now() - interval '1 day'`. Why might it change additional rows?
A: The cutoff moves, so the retry can target rows the first attempt did not.
Extra: Capture the cutoff once and reuse it across attempts to hold that boundary fixed.

---

Q: [Ch02 / Replay Safety] An idempotent write sets an address to A. A newer write sets it to B, then the first write is retried. What goes wrong?
A: The retry restores stale address A.
Extra: Repeating safely in isolation does not mean replaying safely after newer changes.

---

Q: [Ch02 / Identity] How does a business key differ from an event identity?
A: A business key identifies which thing; an event identity identifies which occurrence.
Extra: One order can have many distinct events under the same business key.

---

Q: [Ch02 / Identity] Why does generating a fresh random event ID on every attempt defeat deduplication?
A: Each replay looks like a new event.
Extra: A deterministic ID must come from facts that stay fixed across attempts.

---

Q: [Ch02 / Identity] An event ID is built from `order_id` alone, though one order can emit several distinct events. What happens in a deduplicating sink?
A: Distinct events share an ID and are wrongly merged or discarded.
Extra: The identity needs a recorded fact that separates one occurrence from another.

---

Q: [Ch02 / Identity] A pipeline hashes every column to make event IDs. Why can a schema change cause old events to be applied twice?
A: A new column can change the hash input, giving the same event a different ID.
Extra: Hash only stable, identity-defining fields in a fixed representation.

---

Q: [Ch02 / Identity] Two regional databases can each issue payment number 501. What must the event identity include?
A: A fixed label for the source database, along with the payment number.
Extra: A source-local key is unique only within its source and only while it is not reused, including after a restore.

---

Q: [Ch02 / Identity] Two real events are identical in every field recorded at the source. Can a better hash function tell them apart?
A: No. The source must record something that distinguishes them.
Extra: Hashing cannot add information that its input lacks.

---

Q: [Ch02 / Upsert Sink] Why can two workers still create duplicates with "check whether the key exists, then insert"?
A: Both can find it absent before either insert, and both then insert.
Extra: Use a database-enforced unique rule with one upsert statement.

---

Q: [Ch02 / Upsert Sink] A table has a unique constraint on a random ID generated per attempt. Why does its upsert not stop replayed orders?
A: Each replay has a new ID, so no conflict occurs.
Extra: The unique rule must match the identity you intend to protect.

---

Q: [Ch02 / Upsert Sink] A message carries an account's full current balance. On key conflict, should the upsert add that value or assign it?
A: Assign it.
Extra: Adding a full-state value counts the existing balance again.

---

Q: [Ch02 / Version Guard] Why should a sink compare per-key source versions instead of trusting arrival order?
A: An older change can arrive after a newer one, and the version guard rejects it.
Extra: This depends on trustworthy versions and every writer respecting the guard.

---

Q: [Ch02 / Tombstones] Why can physically removing a deleted row allow it to reappear?
A: A delayed older upsert finds no stored version and inserts the row again.
Extra: A retained, versioned tombstone gives the old message something to lose against.

---

Q: [Ch02 / Reprocessing] You fix transformation code and replay unchanged source data into a sink that accepts only higher source versions. What happens?
A: The corrected rows are rejected because their source versions have not increased.
Extra: Plan a separate processing version or a controlled rebuild that keeps source-order protection.

---

Q: [Ch02 / Progress] Data and bookmark can live in the same database. How should they be committed?
A: In one transaction.
Extra: Both then move together, so a crash cannot leave only one of them committed.

---

Q: [Ch02 / Progress] Data and bookmark live in separate systems without a shared transaction. What write order avoids skipping data?
A: Commit the data idempotently first, then advance the bookmark.
Extra: A crash between the two causes a replay, which the idempotent sink must absorb.

---

Q: [Ch02 / Crash Analysis] A job performs `n` durable steps one after another. How many crash-left states should you examine?
A: `n + 1`, from none committed through all `n` committed.
Extra: Back-to-back commits still have a gap where a crash can occur.

---

Q: [Ch02 / Progress] Why keep sink writes idempotent even when data and bookmark commit atomically?
A: Records can still be delivered or reread again.
Extra: Atomic commit keeps progress consistent; it does not by itself deduplicate a replay or manual reset.

---

Q: [Ch02 / Effectively-Once] How does effectively-once differ from delivering each event exactly once?
A: Delivery may repeat, but the results match applying each event once.
Extra: The claim is only as broad as the effects actually protected from repetition.

---

Q: [Ch02 / Deduplication Ledger] Why must a processed-event ID and its balance increment commit in the same transaction?
A: Otherwise a crash can record the ID without the increment, or apply the increment without the ID.
Extra: The first case loses the change on retry; the second applies it twice.

---

Q: [Ch02 / Side Effects] A transaction charges a card through an external API, then rolls back its database changes. Why is retrying dangerous?
A: The rollback cannot undo the charge, so the retry may charge again.
Extra: The receiver needs deduplication with a stable request ID; otherwise you must choose between risking a missed or repeated action.

---

Q: [Ch02 / End-to-End Audit] A messaging system advertises exactly-once processing, and its consumer also sends email. Why is that advertisement insufficient?
A: The guarantee stops at the system's controlled boundary and may not cover the email.
Extra: For each outgoing effect, ask what happens if it fires twice, late, or during a later replay.
