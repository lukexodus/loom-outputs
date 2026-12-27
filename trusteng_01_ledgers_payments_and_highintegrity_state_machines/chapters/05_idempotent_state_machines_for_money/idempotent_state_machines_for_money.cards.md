---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Explicit States] Why can independent booleans like `is_captured` and `is_refunded` store payments that make no sense?
A: Each flag varies on its own, so the schema permits every combination, including contradictory ones.
Extra: `n` booleans allow `2^n` combinations, whether or not the business recognizes them.

---

Q: [Ch5 / Explicit States] You replace the flags with one `status` column. Which integrity problem is still unsolved?
A: Illegal moves. A row holds one state at a time, but a write can still jump to any other state.
Extra: A transition diagram protects nothing unless code or a database rule refuses the moves it omits.

---

Q: [Ch5 / Guarded Transitions] Why is "read the status, check it in code, then update by `id`" unsafe under concurrency?
A: The status can change between the read and the write, so the decision rests on stale data.
Extra: Put the check in the write: `SET status = Y WHERE id = ? AND status = X`.

---

Q: [Ch5 / Guarded Transitions] A guarded capture update changes 0 rows. What should the handler do before reporting an error?
A: Read the row and work out why: it is missing, the capture already happened, or the move is not allowed.
Extra: A harmless duplicate and an illegal request both change 0 rows but need different answers.

---

Q: [Ch5 / Guarded Transitions] A capture event is redelivered, and the payment is now `refunded`. Why is testing `status == 'captured'` wrong?
A: `refunded` already proves the capture happened, so the event should be treated as already applied.
Extra: "Already applied" covers the target state and any later state that can only be reached through it.

---

Q: [Ch5 / Guarded Transitions] When is a status-only compare-and-set insufficient to reject a stale request?
A: When the machine has loops, because a row can leave a state and return to it before the stale write arrives.
Extra: Guard on something that only moves forward, such as a version number.

---

Q: [Ch5 / Atomic State and Money] The state commits as `captured`, and a later job posts the ledger entry. Why can a redelivered event fail to repair a lost posting?
A: The transition guard sees `captured`, treats the event as already applied and never reaches the posting.
Extra: Commit the state change and the journal entry in one database transaction.

---

Q: [Ch5 / Atomic State and Money] Why is a provider's event ID a poor uniqueness key for a journal entry?
A: It identifies a message, and two different messages can report the same money movement.
Extra: Key on the business transition, using the specific capture, refund or payout record.

---

Q: [Ch5 / Atomic State and Money] Every journal entry balances to zero. Why can a captured payment still be missing from the ledger?
A: An entry that was never posted contributes no lines, so it cannot unbalance anything.
Extra: Also reconcile state against ledger: each completed money transition has exactly one entry.

---

Q: [Ch5 / Atomic State and Money] A completed capture is requested again with the same facts. Should an idempotent handler return an error or success?
A: Success, with no new state change or posting.
Extra: An error can make the caller believe the capture failed and start another attempt.

---

Q: [Ch5 / Atomic State and Money] A database transaction wraps a provider call and a local update, then rolls back. What happens to the provider's side?
A: Nothing is undone by the rollback. The money may still have moved.
Extra: A local transaction is atomic only for the writes inside that database.

---

Q: [Ch5 / Waiting States] A capture call times out. Why should you avoid recording it as `failed`?
A: A timeout leaves the outcome unknown, and calling it failure invites a new attempt that could charge twice.
Extra: Record an in-flight state that has a resolver and a deadline.

---

Q: [Ch5 / Waiting States] A `pending` state is resolved only by webhook. What failure does this design permit?
A: One missed webhook can leave the payment pending forever.
Extra: Add an active status check, a clock and an escalation path.

---

Q: [Ch5 / Late Events] What separates a late event from a contradictory one?
A: A late event can be true alongside the current record. A contradictory one cannot.
Extra: "Authorized" after capture is late. "Payout succeeded" after you recorded certain failure is contradictory.

---

Q: [Ch5 / Contradictions] A success report arrives for a payout you already marked failed and released. What should the system do?
A: Keep the evidence, freeze automatic changes to the payout and assign a person to resolve it.
Extra: Discarding the report would leave possibly wrong money records with nothing to reveal them.

---

Q: [Ch5 / Late Events] A second success message has the same charge ID but a different amount. Is it a harmless duplicate?
A: No. It states a different fact and should be escalated.
Extra: A repeat must agree on the material facts, including amount, currency and charge ID.

---

Q: [Ch5 / Late Events] An early event is deferred until its prerequisite arrives. Why must the deferral have a limit?
A: The prerequisite may never arrive, which turns deferral into a silent permanent wait.
Extra: When the limit is reached, escalate the event and keep it.

---

Q: [Ch5 / Paying Out] Why must the hold and payout intent be committed before calling the provider?
A: The funds stop being spendable, and a crash during the call leaves a record to resolve.
Extra: Deducting only after success lets the same balance be spent while it is leaving.

---

Q: [Ch5 / Paying Out] The provider replies "accepted" to a payout request. Which state should follow?
A: `pending`, with the funds still held.
Extra: Acceptance means the request was received. Mark it `paid` only on evidence of completion.

---

Q: [Ch5 / Paying Out] What must be true before an error lets you release held payout funds?
A: The evidence shows that the payout did not happen and will not happen later.
Extra: A read timeout or exhausted retry limit proves neither, so keep the hold and escalate.

---

Q: [Ch5 / Paying Out] Why must a retry of an uncertain payout reuse the original idempotency key?
A: The provider can then recognize the same intent instead of creating a second payout.
Extra: Providers may expire keys, so check the retention window before a late retry.

---

Q: [Ch5 / Paying Out Invariants] You are checking that held balances equal unfinished payouts. Why start from `seller_balance` with a `LEFT JOIN`?
A: To catch money still held when no unfinished payout exists to explain it.
Extra: An inner join drops that row. Use `COALESCE(SUM(...), 0)` so the missing total compares as zero.

---

Q: [Ch5 / Refunds] A refund has an unknown outcome. Why does its amount still count against the refundable limit?
A: The money may already have moved, so freeing the amount could allow an over-refund.
Extra: The limit covers confirmed, pending and newly requested refunds together.

---

Q: [Ch5 / Refunds] Why can two concurrent refunds exceed the limit when each checks `SUM(refunds)` and inserts its own row?
A: Both can read the same old total and write different rows, so neither write conflicts. This is write skew.
Extra: Make both compete on one parent row that stores the reserved total.

---

Q: [Ch5 / Refunds] A 10-cent fee is returned across three equal refunds. How do you avoid losing a cent to rounding?
A: Round the cumulative fee due, then subtract what was already returned, giving 3, 4 and 3 cents.
Extra: Rounding each third independently gives 3, 3 and 3, which totals only 9.

---

Q: [Ch5 / Disputes] A provider has already withdrawn disputed funds, but posting it would make the seller's balance negative. Do you post?
A: Yes. Post the withdrawal and let the balance show what is owed.
Extra: Limits can block actions you are deciding whether to take, but must not hide events that already happened.

---

Q: [Ch5 / Disputes] A chargeback is later won. Why is deleting the original dispute entry wrong?
A: The withdrawal really happened. The win is a new money movement and needs its own entry.
Extra: The dispute fee may not come back, so post only what was actually returned.

---

Q: [Ch5 / Replay Testing] What can a "twin" test catch that redelivering the same message cannot?
A: Double effects when two different messages report the same business fact.
Extra: Deduplicating by event ID handles the redelivery but lets the twin through.

---

Q: [Ch5 / Replay Testing] A shuffled event test ends in the correct state. Why should it also assert after every step?
A: Money or access may have been wrong temporarily before a later event hid the error.
Extra: A temporary error matters if someone can act on it, such as by spending the balance.

---

Q: [Ch5 / Replay Testing] A handler discards every early event and never breaks a per-step invariant. Which assertion exposes it?
A: An end assertion that the records match what really happened and nothing is left waiting.
Extra: "Nothing bad occurred" does not show that the required work was done.

---

Q: [Ch5 / Replay Testing] All shuffle and duplicate tests pass with events processed one at a time. What remains untested?
A: Concurrent execution, where handlers interleave between each other's reads and writes.
Extra: Test overlapping transactions against the real database and isolation level.
