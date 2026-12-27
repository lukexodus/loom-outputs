---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Multi-Party Value Flow] A buyer's payment to a marketplace succeeds at the provider. Why can't you yet treat the seller's share as cash in hand?
A: The provider now owes the marketplace, and the marketplace owes the seller. The money has not necessarily arrived.
Extra: Payment success creates obligations; settlement is a separate movement of cash.

---

Q: [Ch1 / Records vs Money] A transaction that recorded a successful provider charge is rolled back. What happens to the buyer's money?
A: Nothing. The charge stands until money is actually moved back, for example by a refund.
Extra: Rollback undoes your database's claims, not a provider's actions.

---

Q: [Ch1 / Value-Integrity Invariant] How does a value-integrity invariant differ from a passing function test?
A: The invariant must hold across the whole history and every execution path. The test checks the cases it runs.
Extra: Each function can behave correctly alone while repeats, overlaps or crashes break the total.

---

Q: [Ch1 / Balanced Books] A sale is recorded twice, each time with matching debits and credits. Why does a balance check miss it?
A: Each copy balances, so the totals still agree.
Extra: Detection needs comparison with an independent record of what actually happened.

---

Q: [Ch1 / Provider Channels] What distinguishes a webhook from a response in terms of who initiates?
A: A response answers your request. A webhook is the provider contacting you.
Extra: A webhook handler must cope with messages whose timing and repetition you do not control.

---

Q: [Ch1 / Timeouts] Your charge request times out. What payment state should you record?
A: Unknown, neither failed nor succeeded.
Extra: The provider may have completed the charge even though its answer never reached you.

---

Q: [Ch1 / HTTP Status vs Payment Status] A status lookup returns `200`. What must you read before fulfilling the order?
A: The payment status in the payload.
Extra: `200` says the request was handled, not that the buyer paid.

---

Q: [Ch1 / Event Ordering] A "pending" notice arrives after a "paid" notice for the same payment. Why must the handler not simply apply the latest arrival?
A: Arrival order is not event order, so old news could regress a paid order.
Extra: Check the order's current state and which transitions it permits.

---

Q: [Ch1 / Your Reference First] Why save your own payment reference before sending the charge request?
A: If the reply is lost or the process dies, you still have a local record to look up and match.
Extra: A reference saved only after the reply disappears in exactly the case where you need it.

---

Q: [Ch1 / Missing Webhook] An order has stayed unresolved and no webhook has arrived. What should your system do?
A: Ask the provider with a status lookup.
Extra: Absence of news is not evidence of failure.

---

Q: [Ch1 / Money in JSON] How should an API represent ₱125.50?
A: As whole minor units plus a currency code: `12550` and `PHP`.
Extra: An amount without a currency is ambiguous, and fractional floats invite representation error.

---

Q: [Ch1 / Check-Then-Act] What makes a check-then-act sequence unsafe?
A: The checked fact can change before the action that relies on it is made permanent.
Extra: Review question: what keeps this decision true until the write commits?

---

Q: [Ch1 / READ COMMITTED] Two sessions each use a plain `SELECT` on one wallet before either commits. Why can both approve a spend?
A: Both see the same committed balance, and the read does not stop the other from changing it.
Extra: One balance has authorised two spends, which is a double-spend.

---

Q: [Ch1 / Computed Write] A wallet holds 10000. Two overlapping 8000 spends each check it, then write `SET balance = 2000`. Why is the final balance misleading?
A: One update overwrites the other, so 16000 was approved while only 8000 was deducted.
Extra: The result is both a lost update and a double-spend.

---

Q: [Ch1 / Relative Write] At READ COMMITTED, two approved spends use `SET balance = balance - amount`. Does this alone prevent overspending?
A: No. Both subtractions apply, so the balance can go below zero.
Extra: A constraint such as `CHECK (balance >= 0)` can reject the second update.

---

Q: [Ch1 / Overlap Boundary] Why can a sequential test of the double-spend pass on vulnerable code?
A: The second session reads after the first commits, sees the reduced balance and refuses.
Extra: The failure needs overlap.

---

Q: [Ch1 / Reproducible Interleaving] How do you turn an intermittent double-spend into a repeatable failure?
A: Drive two sessions and fix the order of their steps: both check before either commits.
Extra: Controlling the interleaving removes reliance on timing luck.

---

Q: [Ch1 / REPEATABLE READ] In PostgreSQL, why does REPEATABLE READ stop the wallet double-spend but not necessarily the meal-allowance one?
A: The wallet sessions update the same row, so one fails. Write skew can change different rows without that conflict.
Extra: The level detects concurrent updates to a row, not every broken decision based on reads.

---

Q: [Ch1 / Penny Drift] Split 10000 centavos equally among three parties. How do you make the shares exact?
A: Floor each to 3333, then assign the leftover 1 by a written rule.
Extra: `sum(parts) === total` must hold before the parts are saved.

---

Q: [Ch1 / Integer Money] Why does storing money as integers not eliminate rounding decisions?
A: Percentages, division and proration can still produce fractions of a minor unit.
Extra: Integers force the question of where the remainder goes; they do not answer it.

---

Q: [Ch1 / Half-Even] Split 5 centavos 50/50, rounding each share half-even. What goes wrong?
A: Each 2.5 rounds to 2, so only 4 centavos are allocated.
Extra: A rounding mode acts on each part separately and does not enforce the total.

---

Q: [Ch1 / Currency Conversion] What must you store with an exchange to explain it later?
A: Both amounts, plus the rate and rounding rule that connect them.
Extra: Converting back is not guaranteed to return the original amount.

---

Q: [Ch1 / Refunds] Why should a refund start from the stored sale amounts instead of rerunning today's formula?
A: The reversal must match what was actually charged and allocated.
Extra: A changed rate, rule or remainder assignment would give different figures.

---

Q: [Ch1 / Duplicate Delivery] Your handler credited a wallet, but the provider never saw the success reply. Why is an unguarded `balance + amount` dangerous?
A: The provider can deliver the event again, crediting it twice.
Extra: Repeated news must produce a single effect.

---

Q: [Ch1 / Handler Check-Then-Act] A webhook handler checks "already processed?" and then credits in a separate step. What breaks it?
A: Two overlapping deliveries can both pass the check before either records completion.
Extra: A sequential replay test does not expose this.

---

Q: [Ch1 / Conditional Status Update] What must accompany a guarded `pending → paid` update for it to protect a wallet credit?
A: The credit must follow in the same transaction, only when the update changed the row.
Extra: Committing them separately creates a crash window.

---

Q: [Ch1 / Orphaned Charge] The provider charge succeeds, then your process dies before committing the only local record. What is left?
A: An orphaned charge: the buyer is charged and you have no record of it.
Extra: A database transaction does not cover the provider.

---

Q: [Ch1 / Crash Window] Why can't `except` or `finally` be relied on to repair a half-completed payment?
A: Neither runs if the process is killed.
Extra: Recovery must work from state that survived outside the process.

---

Q: [Ch1 / Webhook Acknowledgement] Why is replying `200` to an event you could not process risky?
A: The provider treats it as received and may not send it again.
Extra: The acknowledgement can discard your chance at redelivery.

---

Q: [Ch1 / Dual Write] What turns "save the order, then publish a message" into a dual write?
A: Two systems make the change permanent independently, with no shared commit point.
Extra: Code placed between `BEGIN` and `COMMIT` does not bring the queue into the transaction.

---

Q: [Ch1 / Commit Then Publish] The process dies after COMMIT and before publishing. What kind of inconsistency results?
A: A missing announcement: saved, but never told.
Extra: A short window is still a real window.

---

Q: [Ch1 / Publish Then Commit] A message is published, then the commit fails. What does the consumer now hold?
A: A false announcement of a change that does not exist.
Extra: Reordering a dual write changes which system is wrong.

---

Q: [Ch1 / Premature Announcement] The commit will succeed, but a worker acts on the message before it happens. Why can the worker still fail?
A: It cannot yet see the uncommitted change.
Extra: "Eventually true" does not mean true when consumed.

---

Q: [Ch1 / Guard Plus Redelivery] A handler commits `paid`, then crashes before publishing. Why can redelivery fail to recover the message?
A: The status guard sees `paid` and skips the handler, including the publish.
Extra: Deduplicating the database change does not complete its downstream effects.

---

Q: [Ch1 / Invariant Checks] What should an invariant check return when it finds a violation?
A: The specific broken cases.
Extra: Identified rows can be investigated; a bare pass/fail flag does not locate the damage.

---

Q: [Ch1 / Independent Records] Why prefer comparing records produced by different paths?
A: One faulty path is less likely to corrupt both in the same way.
Extra: A value checked against its own derivation can agree while both are wrong.

---

Q: [Ch1 / Comparison Direction] You must find provider charges missing locally. Which side should the check start from?
A: The provider's charges.
Extra: Starting from local records can never list a charge that has no local record; check the reverse direction separately.

---

Q: [Ch1 / Empty Result] An invariant query returns no rows. What must you verify before trusting it?
A: What was loaded, compared and excluded.
Extra: Empty input or an over-narrow join can also produce no rows.

---

Q: [Ch1 / Testing the Check] How do you show that a never-failing invariant check can detect its target?
A: Plant the failure and confirm the check reports it.
Extra: A check that has only ever passed has not demonstrated detection.

---

Q: [Ch1 / Detection vs Prevention] A reconciliation report catches double credits. Why are the double credits not thereby prevented?
A: The report runs on damage that already exists.
Extra: Prevention belongs on the write path; reconciliation finds what got through.
