---
deck: Learning::dataeng_01_production_data_pipelines_cdc_and_data_reliability
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Check blind spot] What makes a particular corruption invisible to a particular check?

A: The corruption cannot change the check's verdict, because it doesn't alter anything the check evaluates.

Extra: A check depends on limited information, so changes outside that information pass.

---

Q: [Ch7 / Structural vs semantic validity] A `price` column silently switches from dollars to cents but stays an integer. Which kind of validity is broken?

A: Semantic validity. The shape is right, but the meaning is wrong.

Extra: Detecting it needs knowledge from outside the value, such as a declared unit, a reference price or a historical range.

---

Q: [Ch7 / Source-born error] Why can a source-to-sink comparison pass when every price is wrong?

A: The source itself holds the wrong prices, and CDC copied them faithfully.

Extra: Reconciliation tests agreement between two places, not agreement with reality.

---

Q: [Ch7 / Replay boundary] A producer wrote bad values, and CDC logged them. Why won't replaying the log repair them?

A: Replay reproduces the recorded values.

Extra: Replay can repair downstream logic errors, but source-born errors need a correction from outside that log history.

---

Q: [Ch7 / Violation queries] A violation query returns zero rows. What has been established?

A: Only that this rule held for the rows examined.

Extra: It says nothing about other rules, or about rows that are missing or were filtered out.

---

Q: [Ch7 / NULL in range checks] `amount` is required and must be between 0 and 100. Why is `WHERE amount < 0 OR amount > 100` insufficient?

A: It misses `NULL` amounts. Add `amount IS NULL OR`.

Extra: Comparing with `NULL` yields unknown, and `WHERE` keeps only true.

---

Q: [Ch7 / NOT IN trap] What happens to `status NOT IN ('paid', 'void', NULL)` when `status = 'garbage'`?

A: It evaluates to unknown, so the bad row is not returned.

Extra: One `NULL` in the list means `NOT IN` can never be true, so the check falsely appears clean.

---

Q: [Ch7 / Referential check] You need orders whose customer doesn't exist in the sink. What query pattern finds them?

A: Left join orders to customers, then keep rows where the customer's non-nullable key `IS NULL`.

Extra: An inner join removes exactly the evidence you are looking for.

---

Q: [Ch7 / Source vs sink constraints] The source enforces a unique key. Why must the sink still check uniqueness?

A: Source constraints protect source writes, not what the pipeline does afterward.

Extra: Redelivery or a faulty apply step can create duplicates only in the sink. The check detects them, while an idempotent write prevents them.

---

Q: [Ch7 / Markers] Why send a source fingerprint through the change log as a marker?

A: It fixes the position at which source and sink are compared.

Extra: Comparing different source positions can raise false alarms from changes that are merely still in flight.

---

Q: [Ch7 / Fingerprint] Two rows swap amounts, so count and total still match. Which part of the fingerprint can expose this?

A: The summed row hashes, provided each hash covers both the row key and the amount.

Extra: A checksum speaks only for the rows and columns it hashed. Hashing amounts alone would miss the swap.

---

Q: [Ch7 / Fan-out] An order has 3 items and 2 payments. You join all three tables and then sum. What goes wrong?

A: The join makes 6 rows, so item amounts are counted twice and payment amounts three times.

Extra: Aggregate each child table to order grain before joining them.

---

Q: [Ch7 / Business invariant vs reconciliation] Source and sink agree that an order total differs from the sum of its lines. Which kind of check can catch this?

A: A business invariant across the order and line tables.

Extra: The invariant tests a rule rather than a copy, but must allow legitimate exceptions such as documented adjustments.

---

Q: [Ch7 / Trailing baseline] What do you trade away by increasing $k$ in "median $\pm k \times$ typical wobble"?

A: Sensitivity: there are fewer false alarms but more misses.

Extra: A baseline detects the unusual, not the incorrect.

---

Q: [Ch7 / Check status] A reconciliation job times out without finding a mismatch. Should the batch count as passed?

A: No. The check produced no passing verdict.

Extra: "No failure reported" and "verified" are different states, so a gate should record them separately.

---

Q: [Ch7 / Schema compatibility] Why can a compatibility check approve a change that makes every consumer compute wrong results?

A: A field can keep its type while its unit or meaning changes.

Extra: Compatibility means records can be decoded across schema versions, not that they mean the same thing.

---

Q: [Ch7 / Producer ownership] Why should the producer, rather than the consumer who detects a failure, own a contract promise?

A: The producer can prevent the breaking change.

Extra: Accountability belongs where there is control. The consumer may still be a named recipient of the alert.

---

Q: [Ch7 / Testable clauses] A contract says "data should be fresh." What must be defined before this can be enforced?

A: The observation that would prove it broken, such as the newest record's age exceeding a stated limit.

Extra: The clause also needs a scheduled check and a named recipient.

---

Q: [Ch7 / Change gate boundary] Application code starts storing a different unit, but the contract file is unchanged. Why does the contract change gate stay green?

A: It sees edits to the contract, not undeclared changes in application code.

Extra: Producer tests or data checks must observe the behavior itself.

---

Q: [Ch7 / Bronze acknowledgement] Why acknowledge the source only after the bronze append is durable?

A: The acknowledgement may let the source discard that part of its log.

Extra: Acknowledging first creates a crash window in which neither side retains the change.

---

Q: [Ch7 / Bronze vs snapshot] Bronze is lost. Why can't a fresh source snapshot fully replace it?

A: A snapshot restores the present state, not the past changes.

Extra: Overwritten values and intermediate states cannot be recovered from current rows.

---

Q: [Ch7 / Deletes in latest-per-key] Why filter out delete events only after ranking versions by source position?

A: Filtering first lets an older version rank first and brings the deleted row back.

Extra: The delete must compete as the newest event before its key is removed from current state.

---

Q: [Ch7 / Deletes in history] Why must delete events participate in `LEAD` when building history?

A: The delete supplies the `valid_to` that closes the last live version.

Extra: Remove it first and the deleted row appears to remain open.

---

Q: [Ch7 / Replay vs real change] A value changes A → B → A. Why remove replays by event identity rather than by the value?

A: Both A states are real events and must be kept.

Extra: A replay is the same event delivered again, not a later event with equal contents.

---

Q: [Ch7 / Arrival vs source order] Why can ordering by `raw_id` first give a repeatable but wrong current state?

A: `raw_id` records arrival, so a late or replayed old event can outrank a newer change.

Extra: Order by source position first. Determinism does not prove correctness.

---

Q: [Ch7 / Point-in-history] In history query `valid_from <= T AND (T < valid_to OR valid_to IS NULL)`, why is the end strict?

A: At a transition instant, the new version matches and the old one does not.

Extra: Half-open intervals prevent two adjacent versions from both matching.

---

Q: [Ch7 / Gold recomputation] A late change dirties an already published window. Why overwrite that window instead of adding the change to its total?

A: Recomputing and overwriting is safe to repeat, while blindly adding can count a replay twice.

Extra: Overwriting also removes the old contribution of an updated or deleted row.

---

Q: [Ch7 / Quarantine vs halt] A batch has a few identifiable malformed rows, and the rest are independently trustworthy. What should the gate do?

A: Quarantine the bad rows visibly and continue with the rest.

Extra: If completeness or meaning of the whole batch is in doubt, halt instead.

---

Q: [Ch7 / Audit before publishing] Why is an alert not equivalent to a blocking gate?

A: Consumers can read the bad data before anyone responds.

Extra: Consumers should be able to read only audited data.

---

Q: [Ch7 / Atomic publication] Why commit published data, rejects and the cursor together?

A: So a crash cannot advance progress while losing a row's publication or rejection.

Extra: Every batch key must be upserted, deleted or visibly quarantined.

---

Q: [Ch7 / Circuit breaker] Why should capture continue while publication is halted?

A: So changes remain safely collected while untrusted data is kept from consumers.

Extra: The halt must persist across restarts, or a restart could silently resume publication.

---

Q: [Ch7 / Point-in-time join] A feature value was effective before prediction time $T$ but arrived after $T$. May training use it for that example?

A: No. The live model could not have read it at $T$.

Extra: Select by when a version became readable, not just by when the event occurred.

---

Q: [Ch7 / Shrinking documents] A document changes from five passages to three. Why does upserting the new three leave the index wrong?

A: The two old extra passages remain searchable.

Extra: Replace the document's whole passage set, including removing entries that no longer exist.

---

Q: [Ch7 / Deleted text resurrection] After a document is deleted from an index, what stops an older redelivered upsert from restoring it?

A: A source-position guard that rejects events older than the delete.

Extra: The delete position must be retained even after the passages are gone.
