---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch08]
status: draft
---

[Ch8 / Audit Trail vs Debug Log]

Q: A log line says "refund posted", but the transaction later rolled back. What property must an audit record have to prevent this false evidence?

A: It must commit or roll back in the same transaction as the change it describes.

Extra: The shared commit rules out both a change without a record and a record without a change.

---

[Ch8 / Audit Capture]

Q: Why should the single posting function require actor and reason as arguments, instead of relying on callers to log them?

A: A caller then cannot post while silently skipping the explanation.

Extra: This holds only if writes cannot bypass the function, and a required field does not prove the reason is true.

---

[Ch8 / Correlation ID]

Q: Your service calls a payment provider and may crash before the reply. When must the flow's correlation ID be stored, and why?

A: Before the call, so a later webhook can still be linked to the flow that caused it.

Extra: The provider must echo the ID, or you must store a mapping from a reference it will return.

---

[Ch8 / Hash Chains: Row Digest vs Chain]

Q: Why does a chain expose a deleted middle row when independent per-row digests do not?

A: The next row's hash depends on the deleted predecessor, while an independent digest says nothing about its neighbors.

Extra: In $h_n = H(h_{n-1} \Vert \text{record}_n)$, verification starts from a fixed genesis value.

---

[Ch8 / Hash Chains: Truncation]

Q: An insider deletes the newest 20 rows and the chain check passes. Why?

A: The remaining prefix is still a valid chain.

Extra: Detecting this needs an earlier external anchor that covers at least one removed row.

---

[Ch8 / Hash Chains: Encoding Boundaries]

Q: Why can hashing plain `payee || amount` let two different records produce the same digest?

A: The field boundary is lost, so ("A1", "23") and ("A", "123") give identical bytes.

Extra: Use an unambiguous encoding, such as length-prefixed fields; a stronger hash does not fix identical input.

---

[Ch8 / Hash Chains: Deterministic Bytes]

Q: After a library upgrade, chain verification fails although no row was edited. What invariant should you check first?

A: That the same record still serializes to exactly the same bytes.

Extra: Field order, number formats or timestamp precision can change bytes without changing meaning.

---

[Ch8 / Hash Chains: Failure Position]

Q: Verification first fails at row 812. Why is that not proof that someone edited row 812?

A: It shows where stored values stop agreeing, which could come from a change to that row, its predecessor link or the encoding.

Extra: The failure position starts an investigation; it does not name a culprit or an action.

---

[Ch8 / Hashing vs Secrecy]

Q: Why can publishing the hash of a record with mostly known fields and a small possible amount leak that amount?

A: An observer can hash every candidate value and find the match.

Extra: Hashing is not encryption; low-entropy inputs are guessable.

---

[Ch8 / Anchors]

Q: An anchor table sits in the same database as the chain. Why does it give little protection against a database administrator?

A: The administrator can rewrite the chain and replace the anchors to match.

Extra: The anchor must be somewhere the ledger's writers cannot change it.

---

[Ch8 / Anchor Interval]

Q: What risk grows when you move from hourly anchoring to daily anchoring?

A: More recent entries can be rewritten or cut off without any external anchor covering them.

Extra: Anchor interval limits exposure; verification frequency limits how long detection takes.

---

[Ch8 / Independent Verification]

Q: Why is a verifier that only compares the application's stored hashes with the anchors inadequate?

A: Someone could edit a record and leave its stored hash unchanged, so the verifier must recompute from raw contents.

Extra: It should also run outside the insider's control, or its result can be faked.

---

[Ch8 / Tamper-Evident Boundary]

Q: A clerk records a false amount, which is then chained and anchored. What can detect the falsehood?

A: A check against an independent source, such as usage evidence or a counterparty statement.

Extra: Tamper evidence shows later alteration, not whether the original entry was true.

---

[Ch8 / Concurrent Append: Fork]

Q: Two writers each read the newest chain row and then append. What control prevents both from linking to it?

A: A single shared head that each writer locks or conditionally updates.

Extra: The invariant is that each link has at most one successor.

---

[Ch8 / Serialized vs Batched Chaining]

Q: Writers are queuing too long on the chain head, and sealing may lag by one minute. Which design fits?

A: Batched chaining, with the one-minute sealing delay stated as residual risk.

Extra: If each event must be sealed at its own commit and throughput fits, keep the serialized head.

---

[Ch8 / Batched Sealer]

Q: A sealer remembers the last event ID it sealed and reads only higher IDs. How can it miss an event forever?

A: A transaction holding a lower ID can commit after a higher ID has already been sealed.

Extra: Select events not yet sealed, and make the sealed event ID unique to block double sealing.

---

[Ch8 / Sequence IDs vs Chain Positions]

Q: Why is a gap in database sequence IDs weaker evidence of deletion than a gap in chain positions?

A: Sequences can skip values normally, while chain positions are required to run from 1 to the head without gaps.

Extra: No gap in positions still does not rule out removal of the newest entries.

---

[Ch8 / Entitlements: Reserve vs Consume]

Q: A user starts a video render that may fail. Why reserve credits first instead of consuming them immediately?

A: Reserve makes the credits unavailable while still allowing release if the render fails.

Extra: Consume only on success; an unknown outcome keeps the hold until resolved.

---

[Ch8 / Entitlements: Flag vs Ledger]

Q: A product stores `has_lessons = true` for a 10-lesson bundle. What makes a unit ledger necessary?

A: The bundle is a countable quantity that moves, so you must know how many remain and why.

Extra: A flag records neither quantity nor history.

---

[Ch8 / Balanced vs Correct]

Q: A retried grant creates two entries that each sum to zero. Which preventive control should reject the second?

A: A unique constraint on the business reference for that grant intent.

Extra: Balance checks prove each entry is internally consistent, not that it should exist.

---

[Ch8 / Transfer: Order of Work]

Q: Given an unfamiliar system, why list its promises before designing tables and endpoints?

A: Promises reveal debts and obligations that no endpoint may name.

Extra: Then work through units, accounts, states, invariants and gaps.

---

[Ch8 / Transfer: Check Then Write]

Q: A parking system checks that one space is free and then books it. How do you stop two drivers from taking it?

A: Claim it with one conditional update on the shared row and proceed only if that update succeeds.

Extra: Separating the check from the write lets both requests pass on the same old state.

---

[Ch8 / Transfer: Provider Timeout]

Q: A payout request times out. What should happen to the held funds before you know the result?

A: Keep them held, mark the payout unknown and query the provider.

Extra: A timeout does not prove failure; releasing the hold can allow the money to be spent twice.

---

[Ch8 / Transfer: Commit Then Send]

Q: A booking commits, then the process dies before notifying the supplier. What should the booking transaction have included?

A: An outbox record for the supplier message.

Extra: The sender may repeat delivery, so the receiving side still needs a way to deduplicate.

---

[Ch8 / Inbox vs One Business Effect]

Q: A provider reports one payment in two events with different event IDs. Why does inbox deduplication not prevent two credits?

A: It recognizes repeated messages, not repeated business intent.

Extra: Add a guarded state transition or a unique business reference on the credit.

---

[Ch8 / Transfer: Remainders]

Q: You split 100 centavos equally among three payees. What must the design decide beyond the division formula?

A: Which account receives the leftover centavo, by a stated rule.

Extra: All shares must still total exactly 100 in whole units.

---

[Ch8 / Invariants With Deadlines]

Q: Why is "every captured payment eventually gets an order" not yet an operable invariant?

A: It has no deadline, so no query can say when a missing order is a violation.

Extra: State the time limit and who acts on an overdue item.

---

[Ch8 / Preventive vs Detective]

Q: A nightly job compares ledger payouts with the bank statement. Why is this detective rather than preventive?

A: It finds bad state after the fact and does not reject the write or transfer.

Extra: It cannot reverse an external payment, so state how late detection can be.

---

[Ch8 / Control Limits]

Q: Why can serializable isolation not guarantee that an external payment happens only once?

A: Database isolation does not extend to the provider's side effects.

Extra: Persist the intent and use one idempotency key per intent, within the provider's documented guarantees.

---

[Ch8 / Residual Risk]

Q: "We reconcile nightly" states how long an error may go unseen. What else must the residual risk statement say?

A: What can still go wrong, how much can be affected and who acts.

Extra: Where prevention is impossible, bound the loss and write the gap down.

---

[Ch8 / Capstone: Attack Testing]

Q: A fault suite passes because no bad records appear, even when every request is rejected. What assertion is missing?

A: That each valid request produces its intended effect.

Extra: Test safety and the expected outcome together, then sabotage a control to show the suite notices.
