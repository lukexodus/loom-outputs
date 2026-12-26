---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Tool Contract] Why is one tool with a free-form `command` input riskier than several task-specific tools?
A: Its reach is everything the input and the code behind it allow, not just the task you intended.
Extra: Judge a tool by what it can do, not by what its description says it is for.

---

Q: [Ch4 / Tool Contract] A `get_my_records` tool accepts `user_id` as an argument. What is the correct redesign?
A: Remove the argument and read the identity from the authenticated session.
Extra: Model-supplied arguments can be wrong or manipulated, so they cannot establish who is asking.

---

Q: [Ch4 / Tool Contract] A tool description says "Only cancel the user's own pending orders." Why does this not protect anything?
A: A description informs the model but enforces nothing; code must check ownership and status as preconditions.
Extra: The same boundary applies to tool annotations.

---

Q: [Ch4 / Tool Contract] A write tool has a strict output schema. Why can't that check protect the database?
A: Output validation runs after the write has already happened.
Extra: Protection must act before or during the write: input schema, preconditions and database constraints.

---

Q: [Ch4 / Tool Contract] When can splitting one tool into two smaller tools make a system less safe?
A: When the split separates a write from the checks that must govern it.
Extra: The caller could then skip the check, or state could change between the two calls.

---

Q: [Ch4 / Errors as Data] What separates a transient failure from a caller-fixable one?
A: Transient can clear with time and an unchanged call; caller-fixable needs the caller to change something without breaking user intent.
Extra: The first assumes the failed call changed nothing. If neither applies, or you cannot tell, treat it as permanent.

---

Q: [Ch4 / Errors as Data] In a tool error record, why should code branch on `class` instead of `message`?
A: `class` is the stable field for control flow; `message` is wording for the model or a person.
Extra: Every failure uses the same record shape, and stack traces go to the log.

---

Q: [Ch4 / Errors as Data] The user asks for a Friday booking, Friday is full, and the error says "Try another date." What is wrong?
A: It pushes the model to change what the user asked for; the failure should be handed back to the user.
Extra: A fix is caller-fixable only if it preserves the user's intent.

---

Q: [Ch4 / Errors as Data] A valid search matches zero records. Should the tool return an error?
A: No. Return a successful empty result.
Extra: Marking it as failure invites pointless retries or argument changes.

---

Q: [Ch4 / Retries] After a write times out, what does the caller actually know?
A: Only that it stopped waiting.
Extra: The write may have happened, may still happen, or may never happen.

---

Q: [Ch4 / Retries] Why doesn't exponential backoff make a non-idempotent write safe to retry?
A: Delay changes when the write repeats, not what repeating it does.
Extra: Retry safety comes from the tool contract, and a missing declaration means "not safe."

---

Q: [Ch4 / Retries] Three nested layers each allow 3 total attempts. What is the worst-case number of calls reaching the bottom service for one request?
A: 27.
Extra: Attempt limits multiply across layers (3 × 3 × 3), so a small local limit can create large load.

---

Q: [Ch4 / Retries] A tool exhausts its retries, then the model requests the same action again. What happens to the retry count?
A: It carries over; a new request for the same action does not reset it.
Extra: Otherwise the model loop bypasses the code's cap.

---

Q: [Ch4 / Retries] What does a deadline bound that an attempt cap does not?
A: Total elapsed time.
Extra: A few slow attempts and their waits can overrun the caller's time limit while staying under the cap.

---

Q: [Ch4 / Idempotency] Why does generating a fresh random idempotency key on each retry protect nothing?
A: The receiver sees every attempt as a new action.
Extra: One intent keeps one key across all attempts.

---

Q: [Ch4 / Idempotency] A user intentionally sends two identical ₱500 payments. Why is a key hashed only from the arguments wrong?
A: The second real payment would be treated as a replay of the first.
Extra: The key must identify one intended real-world action, not the content of a request.

---

Q: [Ch4 / Idempotency] A known key arrives with different arguments. What should the tool do?
A: Reject it with an error.
Extra: Replaying would report a result for a request that was never made; executing would break the key's meaning.

---

Q: [Ch4 / Idempotency] A replayed result says an order is "pending". Why is that not evidence of its status now?
A: A replay returns the original result, which is history.
Extra: Read current state before making a decision that depends on it.

---

Q: [Ch4 / Check-Then-Write] Two workers both find no row for a key and both insert. What prevents the duplicate?
A: A database unique constraint on the key.
Extra: The earlier read reports what was true; the constraint controls what may become true.

---

Q: [Ch4 / Check-Then-Write] Why can wrapping check-then-insert in a transaction still allow duplicates?
A: A transaction's all-or-nothing guarantee does not by itself make competing transactions run one at a time.
Extra: The outcome depends on isolation level and constraints; PostgreSQL's default is Read Committed.

---

Q: [Ch4 / Check-Then-Write] Parallel workers must never take stock below zero. Where should the "enough stock" condition go?
A: Inside the write itself, such as `UPDATE ... SET qty = qty - n WHERE id = x AND qty >= n`, then check the affected row count.
Extra: A separate read leaves a gap in which another worker can spend the same stock.

---

Q: [Ch4 / Check-Then-Write] A test calls a create tool twice in sequence and gets one row. Why is concurrency safety still unproven?
A: The calls never overlap, so the check-then-write gap is never exercised.
Extra: Test with calls that are forced to reach the check before either one writes.

---

Q: [Ch4 / Journals] Why must the intent be committed to the journal before the external call?
A: So a crash during the call leaves evidence that the action may have happened.
Extra: An uncommitted intent can disappear with the crash.

---

Q: [Ch4 / Journals] After a restart, why must a step's key be read from the journal rather than regenerated?
A: A different key would turn a resumed attempt into a new action.
Extra: Arguments are reused from the journal for the same reason.

---

Q: [Ch4 / Compensation] How does compensation differ from database rollback?
A: Rollback discards uncommitted database changes; compensation is a new action that counteracts an effect already made.
Extra: Both the original and compensating actions remain in the history, and compensation needs its own journal entry and key.

---

Q: [Ch4 / Compensation] A workflow has started compensating and the originally failed service recovers. Should it resume forward?
A: No. A run that has turned back stays on the compensation path.
Extra: Later steps would build on effects that are being undone.

---

Q: [Ch4 / Unknown Outcomes] Why is labelling a lost reply as "failure" dangerous for a write?
A: It can trigger a retry or compensation based on something that may be false.
Extra: Record the observed signal (timeout) separately from the outcome (unknown).

---

Q: [Ch4 / Unknown Outcomes] A status read right after a timed-out write finds nothing. Why is this not yet proof of absence?
A: The read may lag, or the request may still arrive and execute.
Extra: If evidence stays inconclusive within the limits, fail closed and escalate.

---

Q: [Ch4 / Unknown Outcomes] A resend of an unresolved write is refused. What does this establish about the first attempt?
A: Nothing by itself; the first attempt is still unresolved.
Extra: The refusal answers the second request.

---

Q: [Ch4 / Unknown Outcomes] When failing closed on an unresolved write, which later steps must stop?
A: Every step that depends on that write.
Extra: The halt must survive a restart, so the unresolved write is not sent again.

---

Q: [Ch4 / Approval] Why is `approved = True` insufficient authorization for a commit?
A: It is not bound to the specific action and arguments the person saw.
Extra: One approval covers one action, one time.

---

Q: [Ch4 / Approval] A price is shown at preview and may change before commit. How should commit handle it?
A: Fix the shown price in the approved arguments and never silently look up a new one.
Extra: If that price can no longer be honored, refuse and require a new preview and approval.

---

Q: [Ch4 / Approval] Why show the stored arguments at preview instead of the model's summary?
A: A summary can omit or misstate what will actually run.
Extra: What is shown, approved and executed must match.

---

Q: [Ch4 / Approval vs Idempotency] What risk does approval address that an idempotency key does not?
A: Execution of an action the person never authorized.
Extra: The key addresses duplicate execution; consequential irreversible writes need both.
