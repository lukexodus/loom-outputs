---
deck: Learning::trusteng_01_ledgers_payments_and_highintegrity_state_machines
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Transactional Outbox] Why must the outbox row be written in the same commit as the business change?
A: So the change and the obligation to announce it both exist or neither does.
Extra: With separate commits, a crash between them leaves a change that nobody is told about, or a message about a change that never happened.

---

Q: [Ch06 / Transactional Outbox] An in-process retry loop publishes after commit. Why is it weaker than an outbox with a relay?
A: The obligation to send lives in process memory and dies with the process.
Extra: A saved row lets a restarted relay discover what is still owed.

---

Q: [Ch06 / Outbox Relay] A relay publishes, gets an ack, then crashes before setting `sent_at`. What happens after restart?
A: It sends the same message again.
Extra: The receiver must therefore be idempotent, because publish-then-mark does not give exactly-once delivery.

---

Q: [Ch06 / Outbox Relay] Compare mark-then-publish with publish-then-mark: what failure does each risk on a crash between the two steps?
A: Mark-then-publish can lose the message. Publish-then-mark can duplicate it.
Extra: Choose the duplicate, since a stable `message_id` lets the receiver recognise it, while a falsely marked row hides the loss.

---

Q: [Ch06 / Outbox Relay] Why must a resent business event keep its original `message_id`?
A: The receiver uses it to recognise the event as already handled.
Extra: A new ID per attempt makes each resend look like new business intent.

---

Q: [Ch06 / Outbox Relay] Several relay copies pull independent outbox jobs. Which row-locking clause lets them avoid waiting on each other?
A: `FOR UPDATE SKIP LOCKED`
Extra: It prevents overlapping claims while locks are held, but not a resend after a crash.

---

Q: [Ch06 / Locking Boundary] Why is `SKIP LOCKED` wrong for concurrent requests spending from the same balance?
A: Contenders must see each other's result, and `SKIP LOCKED` passes over the contested row.
Extra: Use plain `FOR UPDATE` or another suitable concurrency control from Chapter 3.

---

Q: [Ch06 / Outbox Relay] A relay remembers only the highest outbox ID it has sent. How can a committed message be skipped forever?
A: A transaction holding a lower ID commits after the relay has already moved past it.
Extra: ID allocation order is not commit order, so track unsent rows rather than a high-water mark.

---

Q: [Ch06 / Outbox Relay] Before replaying a very old message, what must you check about the receiver?
A: Whether it can still recognise that message as a duplicate.
Extra: If its deduplication record has expired, the replay may take effect a second time.

---

Q: [Ch06 / Idempotent Consumer] Why must the inbox row and the access grant commit in one transaction?
A: So "recorded as handled" and "effect applied" cannot disagree after a crash.
Extra: Inbox first can lose the effect; effect first can apply it twice.

---

Q: [Ch06 / Idempotent Consumer] Why is it unsafe to ack a message before committing its effect?
A: A crash can leave the broker believing it was handled when nothing was saved.
Extra: Commit then ack may redeliver, which the inbox is built to absorb.

---

Q: [Ch06 / Per-Order Sequencing] An order's `applied_seq` is 4 and event 6 arrives. What should the consumer do?
A: Retry it later, without applying or discarding it.
Extra: Event 6 may be valid but early; applying it now would skip event 5.

---

Q: [Ch06 / Per-Order Sequencing] A repeat arrives at or below `applied_seq`. What distinguishes a safe ack from an escalation?
A: Ack if it is the same event already recorded at that number; escalate if it is a different one.
Extra: Two different events claiming one number signals a broken producer invariant.

---

Q: [Ch06 / Per-Order Sequencing] Why can't sequence-gap detection reveal that an order's final event is missing?
A: A gap appears only when a higher-numbered event arrives, and nothing follows the final one.
Extra: Detecting it needs another signal, such as a deadline or a comparison with the producer.

---

Q: [Ch06 / Two-Phase Commit] In 2PC, why can't a participant that voted yes simply abort when the coordinator disappears?
A: The coordinator may already have decided to commit, and the participant gave up its right to decide alone.
Extra: It stays in doubt, holding locks that can stall other writers.

---

Q: [Ch06 / Two-Phase Commit] Why can't your database use 2PC to include a payment API that has no prepare operation?
A: Atomic commit needs every participant to make a binding prepare promise.
Extra: A coordinator cannot create that guarantee on a participant's behalf.

---

Q: [Ch06 / Two-Phase Commit] Why is payment authorization not equivalent to a 2PC prepare?
A: It does not bind the provider to succeed: the authorization can expire and capture can be rejected.
Extra: A prepared participant must be able to commit whenever the decision is commit.

---

Q: [Ch06 / Local Transaction Boundary] A charge API call succeeds inside a database transaction that then rolls back. What remains?
A: The charge remains, while your local record of it may be gone.
Extra: Commit the intent first so there is durable evidence from which to resolve the call.

---

Q: [Ch06 / Saga Compensation] How does a compensation differ from a rollback?
A: Compensation is a new committed action that counteracts earlier work; rollback discards uncommitted work.
Extra: History stays visible, and some costs may not be recoverable.

---

Q: [Ch06 / Saga Pivot] A saga step can legitimately refuse. Where should it sit relative to the point of no return?
A: At or before it.
Extra: After the pivot the saga only goes forward, so later steps must be able to complete through retries or intervention.

---

Q: [Ch06 / Saga Isolation] Why can another request observe a half-finished saga?
A: Each step commits on its own, so its result is visible before the saga ends.
Extra: A saga does not provide the isolation of one transaction.

---

Q: [Ch06 / Saga Selection] All changes in a multi-step workflow fit in one database transaction. Saga or local transaction?
A: Local transaction.
Extra: A saga adds intermediate states and compensation logic that are unnecessary when one commit covers the work.

---

Q: [Ch06 / Orchestrated Saga] Why can't a `try/except` block be the saga's undo mechanism?
A: A dead process runs no exception handler.
Extra: The saga's position must be in the database so another process can resume it.

---

Q: [Ch06 / Orchestrated Saga] Why should a saga's state change and its next command commit together?
A: So the saga cannot advance while losing the command that should follow.
Extra: The next command goes into the outbox in that same commit.

---

Q: [Ch06 / Orchestrated Saga] A participant receives a command it has already completed. Why is silently ignoring it insufficient?
A: The orchestrator may never have received the result, so it must be reported again.
Extra: Return the stored result without repeating the effect.

---

Q: [Ch06 / Unknown Outcome] A refund request times out. What should happen before the saga records success or failure?
A: Resolve the outcome by querying, or by safely repeating with the same idempotency key.
Extra: A timeout means unknown, and a repeat is safe only while the provider still protects that key.

---

Q: [Ch06 / Failed Compensation] A provider reports a refund as `PENDING`. Should the saga mark it compensated?
A: No. It should stay in a waiting state that will be checked again.
Extra: Success requires evidence of completion, not merely acceptance of the request.

---

Q: [Ch06 / Stuck Saga] A compensation exhausts its retries. Why mark it `STUCK` with an owner instead of just logging the error?
A: The unfinished work becomes durable and someone is accountable for resolving it.
Extra: Commit the state, owner and outbox alert together; `STUCK` is not a resolution.

---

Q: [Ch06 / External Integrity] Why can't a ledger uniqueness constraint prevent a duplicate refund at the provider?
A: The constraint controls database rows, not effects in an external system.
Extra: Preventing it relies on provider-side idempotency and checking the outcome before unsafe resends.

---

Q: [Ch06 / Crash Testing] Why is a mock that throws an exception a poor substitute for a process crash?
A: Exception and cleanup handlers can still run, which a sudden process death would not allow.
Extra: Kill the process around commits, remote calls and message handoffs.

---

Q: [Ch06 / Crash Testing] A crash test passes, but its injection point never executed. What has it proved about that crash?
A: Nothing.
Extra: Assert that the crash actually fired before trusting the recovery checks.

---

Q: [Ch06 / Financial Invariants] Every ledger transaction sums to zero. Why can money still be wrong?
A: A balanced entry can be duplicated, and a required one can be missing altogether.
Extra: Also reconcile money, ledger and entitlement for each business reference.
