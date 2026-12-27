---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Three Outcomes] Your charge request may have left your server, but no usable reply came back. How should you classify the outcome, and why?

A: **Unknown**, because your evidence does not settle whether the charge happened or will happen.

Extra: A timeout tells you that you stopped waiting, not that the provider stopped processing.

---

Q: [Ch04 / Three Outcomes] What separates a definitive failure from an ambiguous failure?

A: A definitive failure proves the operation did not and will not happen. An ambiguous failure is an error without that proof.

Extra: Receiving an error response is not enough, because the error itself must rule out processing.

---

Q: [Ch04 / Three Outcomes] A wallet has a hold for a payment whose provider call timed out. Why is releasing the hold dangerous?

A: The charge may still succeed, so the released funds could be spent a second time.

Extra: Query for evidence before you capture, release, post or give up.

---

Q: [Ch04 / Three Outcomes] A status query after a timeout returns no record of the charge. What may you conclude by default?

A: The outcome is usually still **unknown**.

Extra: Missing evidence of success is not proof that the charge will never happen.

---

Q: [Ch04 / Outbound Idempotency] Why must the intent and its idempotency key be committed before the first send?

A: So that after a crash you can still find the operation and retry or query it using the same identity.

Extra: Calling first and saving later can leave a charge that your system has no record of.

---

Q: [Ch04 / Outbound Idempotency] A developer generates a fresh idempotency key inside the retry loop. What failure does this enable?

A: Duplicate charges, because the provider sees each attempt as a new operation.

Extra: The key identifies the business intent, not the network attempt.

---

Q: [Ch04 / Outbound Idempotency] A provider keeps keys for 24 hours, and your `pending` intent is 30 hours old. What should you do instead of resending?

A: Query the provider for what happened before taking any further action.

Extra: Once the key may have been forgotten, a resend can create a new charge; an inconclusive query means escalate or keep checking, not resend.

---

Q: [Ch04 / Outbound Idempotency] One order legitimately needs a deposit charge and a later balance charge. Why is a single per-order key wrong?

A: The provider may treat the balance charge as a repeat of the deposit and swallow or reject it.

Extra: One business intent gets one row and one key, and an order can contain several intents.

---

Q: [Ch04 / Idempotent Server] Why is "`SELECT` the key, then `INSERT` if missing" unsafe for incoming requests?

A: Two concurrent requests can both find nothing and both go on to act.

Extra: A unique constraint decides the race; insert first and read the rows-affected count.

---

Q: [Ch04 / Idempotent Server] Why must the key claim, the database effect and the saved response commit together?

A: A crash between separate commits could leave a claimed key with no effect, or an effect with no record for replaying the answer.

Extra: This guarantee covers only effects inside that database transaction.

---

Q: [Ch04 / Idempotent Server] A request reuses a client's earlier idempotency key but carries a different amount. What must the server do?

A: Reject the mismatch and move no money.

Extra: The stored request fingerprint distinguishes a true retry from accidental or improper key reuse.

---

Q: [Ch04 / Idempotent Server] A withdrawal uses `UPDATE ... WHERE balance >= amount`. What does this protect against, and what does it miss?

A: It prevents overspending, but it does not prevent the same request from being paid twice.

Extra: If the balance covers two withdrawals, a duplicate passes the condition again unless a unique key stops it.

---

Q: [Ch04 / Idempotent Server] Why are integer minor units safer than floating-point amounts in a fingerprinted payment request?

A: They give the amount an exact representation and avoid floating-point rounding or serialization differences.

Extra: A change in representation can affect both the money arithmetic and the request comparison.

---

Q: [Ch04 / Signed Webhooks] Why can a perfectly balanced journal entry still be completely false?

A: Balance checks only internal arithmetic; they cannot show that the reported payment came from the provider or happened.

Extra: Authenticate at the door, before an event can reach the ledger.

---

Q: [Ch04 / Signed Webhooks] A webhook arrives with no user login session. What establishes the provider's identity?

A: A valid signature checked against the provider's signing secret or key.

Extra: User identity comes from login; provider identity comes from the signature.

---

Q: [Ch04 / Signed Webhooks] Why verify a webhook signature over the raw bytes before parsing and re-serializing the body?

A: Re-serialization can change the bytes even when the parsed meaning looks the same.

Extra: The signature protects the exact signed input, including its encoding and formatting.

---

Q: [Ch04 / Signed Webhooks] A webhook has a valid signature and a timestamp inside the allowed window. Why is deduplication still required?

A: The same authentic message can be delivered or replayed again within that window.

Extra: A time window limits replay exposure but does not make a message single-use.

---

Q: [Ch04 / Signed Webhooks] How does a request fingerprint differ from an HMAC in this chapter's design?

A: A fingerprint uses no secret and compares content; an HMAC uses a secret key and authenticates the sender's message.

Extra: Anyone can compute an unkeyed fingerprint, so a matching one proves nothing about who sent it.

---

Q: [Ch04 / Webhook Inbox] Why must a webhook be committed to durable storage before returning `2xx`?

A: The sender may stop retrying after `2xx`, so a crash before storage could lose the event.

Extra: Acknowledgment means the event is safely received, not necessarily applied.

---

Q: [Ch04 / Webhook Inbox] Why does an in-memory set of seen event IDs fail as deduplication?

A: It is lost on restart and is not shared across servers.

Extra: Put a durable unique constraint on `(provider, event_id)`.

---

Q: [Ch04 / Webhook Inbox] A worker commits a ledger posting, then separately marks the event processed. What can a crash between the commits cause?

A: The event can be processed again and post the effect twice if no other guard stops it.

Extra: Commit the database effect and the processed mark in one transaction.

---

Q: [Ch04 / Webhook Inbox] Two webhooks have different event IDs but describe the same successful payment. What prevents double posting?

A: A uniqueness rule on the underlying business fact, such as the payment's journal reference.

Extra: Event deduplication identifies repeated messages, not different messages about the same money.

---

Q: [Ch04 / Recovery Sweeper] An older `processing` event arrives after a payment is already recorded as succeeded. Why not copy its status?

A: Arrival order is not event order, so copying it could move the record backward.

Extra: Guard state transitions, and fetch the provider's authoritative state when needed.

---

Q: [Ch04 / Recovery Sweeper] Why can't webhook handling alone recover every unresolved payment?

A: A lost message triggers nothing, so your system must start checks from its own aging `pending` records.

Extra: The sweeper can find only intents that were saved before the outbound call.

---

Q: [Ch04 / Recovery Sweeper] A webhook and the sweeper learn of the same success simultaneously. What design lets only one post it?

A: Both use one apply function that makes a single-winner state update and posts with a unique reference.

Extra: Only the caller whose update changes one row may move money, within the same transaction as that update.

---

Q: [Ch04 / Recovery Sweeper] A payment is already marked succeeded and is reversed later. Why might a `pending`-only sweeper miss this?

A: It no longer selects resolved records, so it never asks about their later changes.

Extra: Later changes need separate coverage, such as their own event handling or reconciliation.

---

Q: [Ch04 / Retry Discipline] With `base = 2 s` and `cap = 60 s`, what full-jitter wait range applies at `n = 6`?

A: A random wait from 0 to 60 seconds.

Extra: `min(60, 2 × 2^6) = 60`, and jitter samples below that ceiling.

---

Q: [Ch04 / Retry Discipline] What problem does jitter solve that exponential backoff alone does not?

A: It spreads out clients that would otherwise retry at the same moments.

Extra: Backoff lengthens the gaps; jitter breaks synchronization.

---

Q: [Ch04 / Retry Discipline] For the same delay ceiling, how does full jitter affect the expected wait compared with waiting the whole ceiling?

A: It halves the expected wait.

Extra: A uniform value between 0 and `d_n` averages `d_n / 2`.

---

Q: [Ch04 / Retry Discipline] Automatic attempts are exhausted and the outcome is still unknown. What should happen to the item?

A: Escalate it to a visible queue while keeping its outcome unresolved.

Extra: Running out of retries limits your automation and says nothing about whether money moved.
