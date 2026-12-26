---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Context Budget] The window is 100k tokens, the reply reserve 8k, instructions plus tools 12k, and the largest result 20k. History is empty on call 1 and grows 6k on each later call. Which call first overflows the budget?
A: Call 12. History has 60k of room, and call 12 needs 66k.
Extra: Call 11 uses exactly 60k and still fits, while dividing the whole window by 6k would wrongly suggest about 16 calls.

---

Q: [Ch07 / Context Budget] Why should the latest-result share be sized from the largest possible result instead of a typical one?
A: The budget must hold on every call, and one outsized result can overflow a run whose average looks safe.
Extra: If the tool sets no upper bound on its result, the budget has no reliable worst case.

---

Q: [Ch07 / Context Budget] You enable parallel tool calls without changing any tool. Which budget term must you resize?
A: The latest-result share, because several results can now arrive in the same call.
Extra: Size it for the largest combination that can arrive together, not the largest single result.

---

Q: [Ch07 / Context Budget] How does a whole-run token budget differ from the context window limit?
A: The run budget caps total tokens across all calls, while the window caps what a single call can hold.
Extra: A run can be well within its spending budget and still overflow on one oversized call.

---

Q: [Ch07 / Context Rot] A record was correct when a tool returned it, but the database has since changed. Is this dilution, a stale fact, or a contradiction?
A: A stale fact.
Extra: It becomes a visible contradiction only if the newer value for the same field also enters the context.

---

Q: [Ch07 / Context Rot] Why can a stale argument produce a wrong side effect without raising any error?
A: It still has a valid shape, so the call passes schema checks and can return success.
Extra: A conflict is detected only if your code explicitly compares the value with current data.

---

Q: [Ch07 / Context Rot] Why is "use the most recently mentioned value" an unsafe way to resolve a conflict?
A: A later mention can repeat old information, so position does not show which value is true now.
Extra: Each time the model restates a value, it adds a newer-looking copy to history.

---

Q: [Ch07 / Context Rot] History shows two shipping addresses for one order, and the agent is about to ship. What should code do?
A: Read the current address from the authoritative database at the moment of acting.
Extra: This reduces reliance on whatever the prompt happens to remember.

---

Q: [Ch07 / Result Shaping] A user asks how many invoices are overdue, but the tool displays only 20 rows per page. Where should the count be computed?
A: Inside the tool, in code, over all matching invoices.
Extra: Show a few rows if useful, and label what the total covers.

---

Q: [Ch07 / Result Shaping] A list is truncated but remains valid JSON. Why is that still unsafe?
A: The model may treat the partial list as complete.
Extra: Every cut needs to be visible and to offer a way to reach the rest.

---

Q: [Ch07 / Result Shaping] Every one of 500 matching accounts must be updated. Why loop in code instead of relying on the model to follow `next_cursor`?
A: The model may stop early, while a code loop can enforce and check full coverage.
Extra: Pagination suits selective inspection, not a requirement that every item be processed.

---

Q: [Ch07 / Result Shaping] Why can paging by numeric position skip or repeat records?
A: Insertions, deletions, or reordering between requests move records to different positions.
Extra: A stable ordering with a key-based cursor, or a saved snapshot, avoids the shifting-offset problem.

---

Q: [Ch07 / Result Handles] A caller presents a valid handle to a saved result. Why must the fetch tool still check authorization?
A: A handle identifies data but grants no permission to read it.
Extra: Holding or guessing a reference is not proof of access rights.

---

Q: [Ch07 / External State] Why must intent be recorded before a write is executed?
A: So that recovery after a crash knows the write may have happened.
Extra: Recording only afterward leaves a gap where the side effect exists but the journal shows nothing.

---

Q: [Ch07 / External State] A journal has a payment intent but no outcome. How is "unknown" different from "failed"?
A: Unknown means the payment may have succeeded, so it must be checked before anything is redone.
Extra: A lost response does not show that the server rejected or skipped the operation.

---

Q: [Ch07 / Recovery] Why should recovery reuse the journaled arguments instead of asking the model to generate them again?
A: Regenerated arguments can differ and turn a retry into a different action.
Extra: The journal preserves what was actually attempted.

---

Q: [Ch07 / Recovery] Why must retries of one write keep the same idempotency key?
A: The key lets the server recognize them as one operation.
Extra: A new key can look like a new request, and the protection depends on the server honoring the key.

---

Q: [Ch07 / External State] You delete every message halfway through a task. What shows that the agent's state is stored in the right place?
A: Code can rebuild the correct next request and make no duplicate write.
Extra: The message list should be generated from state, not serve as the only copy of it.

---

Q: [Ch07 / Compaction] History crosses the compaction trigger. Why clear old result bodies before summarizing older steps?
A: It can free bulky space without asking a model to rewrite the history's meaning.
Extra: Keep the identifiers and outcomes, and summarize only if history remains above the target.

---

Q: [Ch07 / Compaction] Why should compaction cut only between complete steps?
A: Splitting a step can separate a tool call from its result.
Extra: That can produce an invalid message sequence or hide whether the action happened.

---

Q: [Ch07 / Commitments] Why should code, not the summarizer, write the "never contact this customer by phone" constraint into each request?
A: Code can carry the stored constraint forward exactly, while a summary may omit or weaken it.
Extra: The constraint must be captured when it arrives, before compaction is needed.

---

Q: [Ch07 / Commitments] A summary says a refund is "eligible." What is needed before the agent may treat it as completed?
A: An explicit completion outcome with its receipt.
Extra: Permission or eligibility to act is not evidence that the action occurred.

---

Q: [Ch07 / Commitments] A commitment record lists a completed charge. Why is that record alone not duplicate protection?
A: It only informs the model, which can still request the charge again.
Extra: Enforcement comes from idempotency and server-side checks.

---

Q: [Ch07 / Compaction Probes] Why must a probe's answer key come from trusted sources instead of the compaction summary?
A: A key built from the summary inherits its omissions and errors.
Extra: Grading a summary against itself cannot reveal what it lost.

---

Q: [Ch07 / Compaction Probes] A probe still passes after you remove its supporting evidence. What is wrong with it?
A: It does not test whether that evidence survived.
Extra: The answer may come from guessing, general knowledge, or a clue elsewhere in context.

---

Q: [Ch07 / Compaction Checks] Every order ID survives, but "refund only after the item is returned" is lost. Why does an ID invariant still pass?
A: It checks that identifiers are present, not that their conditions kept their meaning.
Extra: Use a probe for meaning and a behavior comparison for whether the information is used.

---

Q: [Ch07 / Behavior Comparison] The agent chooses the same action before and after compaction. Why does that not prove the action is correct?
A: Both runs can be wrong in the same way.
Extra: Judge critical actions against trusted facts, and run comparisons dry so no write is executed.

---

Q: [Ch07 / Scoped Calls] One notice period must be found in a very long contract, and the question can be fully stated. Why is this a good use of a fresh call?
A: The bulky contract stays out of the caller's history, and only a small conclusion comes back.
Extra: Isolation also adds delay and another point of failure, so small single-use material rarely justifies it.

---

Q: [Ch07 / Scoped Calls] You need the exact total of one column across 5,000 rows. Should you use an isolated model call or code?
A: Code.
Extra: Isolation reduces what the caller carries but does not make model arithmetic exact.

---

Q: [Ch07 / Task Packet] A sub-call is not told that the customer is on a legacy plan. What failure can this boundary cause?
A: It may confidently answer using assumptions that do not apply to this customer.
Extra: Check whether a capable stranger could do the job from the packet alone.

---

Q: [Ch07 / Return Contract] A sub-call notices a serious risk outside the narrow question. What must the return contract provide?
A: A place for relevant warnings.
Extra: A finding that is not returned stays on the other side of the context boundary.

---

Q: [Ch07 / Return Validation] A sub-call's answer matches the required schema. What does a separate evidence check add?
A: It tests whether the cited material actually supports the claim.
Extra: Neither check guarantees that the sub-call found everything relevant.

---

Q: [Ch07 / Choosing a Remedy] A search tool floods each call with rows the agent never needed. Should the first fix be history compaction or result shaping in the tool?
A: Result shaping in the tool.
Extra: Compaction cleans up older history, but source limits keep the excess from entering even the latest call.
