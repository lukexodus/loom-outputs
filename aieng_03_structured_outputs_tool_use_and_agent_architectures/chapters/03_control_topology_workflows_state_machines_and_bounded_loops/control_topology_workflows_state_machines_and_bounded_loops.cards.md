---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Next-Step Control] A program calls a model inside a `for` loop, but code fixes which step runs on each pass and when to stop. Workflow or model-driven loop?
A: A code-defined workflow.
Extra: The test is who picks the next step and the stop, not whether the source contains a loop.

---

Q: [Ch3 / Reachable Paths] Why is "the prompt says never to refund without a lookup" weaker than a code check requiring the lookup?
A: The prompt changes how likely the bad path is. The check removes it from what can execute.
Extra: The reachable set $R$ includes every sequence the code permits, however unlikely the model is to choose it.

---

Q: [Ch3 / Freedom Trade-off] Why does letting the model choose more steps make a system harder to test?
A: It permits more distinct execution sequences, each of which may need to be tested or bounded.
Extra: The extra flexibility is bought with predictability.

---

Q: [Ch3 / Chain vs Router] Every input's steps are known in advance, but billing and bug reports need different steps. Which shape fits?
A: A router that selects a code-defined branch, with a default branch.
Extra: A single chain fits only when the same steps apply to every input.

---

Q: [Ch3 / Router Boundary] A router has a default branch. Why can it still misroute?
A: The model can return a valid, recognized label that is wrong for the input.
Extra: The default catches unrecognized results, not plausible mistakes.

---

Q: [Ch3 / Gate Placement] A model extracts an order ID that a later step will use to look up and refund an order. Where does the gate go?
A: Right after extraction, before any step depends on the ID: parse, validate, then act.
Extra: Valid JSON establishes shape, not that the value is right.

---

Q: [Ch3 / Gate Arithmetic] A stage succeeds with $p = 0.9$. It has a trustworthy gate and one retry with unrelated attempts. What is its success rate?
A: $1 - (0.1)^2 = 0.99$.
Extra: Hard inputs tend to fail twice, so correlated attempts make this estimate optimistic.

---

Q: [Ch3 / Gate vs Retry] What does a gate without a retry change about failures and success?
A: It exposes failures but does not raise the success rate.
Extra: Recovery needs another path, such as a capped, safe retry or escalation.

---

Q: [Ch3 / Retry Boundary] Why place an automatic retry around a model call rather than around a database write?
A: Regenerating a proposal is safe to repeat before anything acts on it, while repeating a write may apply its effect twice.
Extra: Every retry still needs a cap and a destination when attempts run out.

---

Q: [Ch3 / State Machine Roles] In a booking state machine, why must the model not emit the `booked` event?
A: Only code that received the booking service's result can report that a booking happened.
Extra: The model proposes, the table moves, and code performs writes.

---

Q: [Ch3 / Legal vs Correct] The model proposes an event that the transition table allows in the current state. What has this not established?
A: That the event is the correct choice for this case.
Extra: A table enforces legal moves, while correctness needs its own evidence.

---

Q: [Ch3 / Unknown Writes] A payment request times out and the code cannot tell whether the charge happened. `FAILED` or `NEEDS_HUMAN`?
A: `NEEDS_HUMAN`.
Extra: `FAILED` means known unchanged, and a timeout does not prove that.

---

Q: [Ch3 / State Persistence] Why save the new state before performing its action?
A: After a crash, the record shows that the action may have started, so code does not treat it as never attempted.
Extra: The saved state shows intent, not that the action succeeded.

---

Q: [Ch3 / History Growth] A loop resends history that grows by $g$ tokens per step. Why is its input bill not the first call's input times $n$?
A: Each later call also pays for the accumulated history, giving $nc + g\frac{n(n-1)}{2}$.
Extra: The formula assumes history only grows, by the same amount at each step.

---

Q: [Ch3 / Budget Calculation] With $c = 1000$, $g = 500$, and $n = 10$, what is the total input token count?
A: $10{,}000 + 500 \times 45 = 32{,}500$.
Extra: At $n = 20$ it is 115,000, so doubling the steps more than triples input.

---

Q: [Ch3 / Attempt Cap vs Step Budget] Each tool call is capped at three attempts. Why can the agent still run forever?
A: The cap limits retries of one call, not how many new calls the loop makes.
Extra: Bound the whole run for steps, tokens, money, and time.

---

Q: [Ch3 / Unknown Usage] A model call fails without reporting token usage. What should the budget be charged?
A: The worst case for that call.
Extra: Charging zero would let failures spend past the limit unnoticed.

---

Q: [Ch3 / Exhausted Budget] A run stops after a write because its step budget is spent. Why is returning its latest text as a normal answer wrong?
A: It disguises a cut-off run as finished. Return `budget_exhausted` with the state, reason, usage, and writes.
Extra: The caller needs to know what already changed before deciding what to do next.

---

Q: [Ch3 / Fingerprint Boundary] A loop repeatedly rewords the same search query. Why can fingerprinting miss the stall?
A: Different argument text produces a different hash, even when the meaning is the same.
Extra: A code-computed progress measure can still show that the run is not getting closer.

---

Q: [Ch3 / Canonical Arguments] Why order validated tool arguments consistently before hashing them with the tool name?
A: So the same call does not get different fingerprints just because its fields arrived in a different order.
Extra: This normalizes representation, not meaning.

---

Q: [Ch3 / Progress Measure] A score moves $3 \to 2 \to 3$. Should the final 3 reset the idle count?
A: No. It only returns to the previous best.
Extra: Resetting only on a new best stops oscillation from looking like progress.

---

Q: [Ch3 / Detector vs Budget] A run keeps reaching new bests but has spent its token allowance. Should it continue?
A: No. The budget stops it even though it is making progress.
Extra: Progress asks whether the run is getting closer, while the budget limits what that may cost.

---

Q: [Ch3 / ReAct vs Workflow] When might a bounded ReAct loop be worth testing against a fixed workflow?
A: When the path is unpredictable but the outcome can be checked by code.
Extra: This justifies a measurement, not automatic adoption.

---

Q: [Ch3 / Fair Comparison] A loop and a workflow are compared using different models. Why can't the score difference be credited to topology?
A: Model quality changed along with who chooses the next step.
Extra: Hold everything else the same, then compare success, failure kind, cost, and latency.

---

Q: [Ch3 / Trace Evaluation] A run skips a required eligibility check but ends in the correct state. Why is final-state scoring insufficient?
A: It counts a lucky result as sound even though required behavior was skipped.
Extra: Read the trace, and enforce any mandatory check in code.

---

Q: [Ch3 / Parallel Latency] Independent branches take 2 s, 3 s, and 9 s. How long does the parallel wave take, ignoring overhead?
A: 9 s, compared with 14 s in series.
Extra: The slowest branch sets the latency, so one dominant branch limits the saving.

---

Q: [Ch3 / Write Conflict] Two branches read a balance of 100, then one writes 100 − 20 and the other writes 100 − 30. What is the hazard?
A: A lost update: the later write overwrites the other deduction.
Extra: Branches conflict when they touch the same thing and at least one writes.

---

Q: [Ch3 / Merge Validation] Two workers each propose a refund within the order total. Why must the merge step still check them?
A: Their combined refunds may exceed the total.
Extra: Individually valid results can be invalid together.

---

Q: [Ch3 / Cross-Run Race] A refund workflow runs its steps serially. Why can two copies still refund the same order, and what should each do first?
A: Serial order holds only inside one run. Atomically claim the open row and continue only if exactly one row changed.
Extra: `UPDATE orders SET state = 'refunding' WHERE id = ? AND state = 'open'`

---

Q: [Ch3 / Self-Critique vs Verification] A second model call reviews an answer using the same facts and says it is correct. Why is that not grounded verification?
A: It adds another judgment but no outside evidence.
Extra: The critic may approve the same error or spoil a correct answer.

---

Q: [Ch3 / Verification Verdict] A required database check cannot run. Should the verdict be `pass`, or `cannot_check`?
A: `cannot_check`, and the guarded side effect does not proceed.
Extra: Absence of a detected problem is not evidence when no check took place.

---

Q: [Ch3 / Handoff Loss] A customer's deadline is omitted from one agent's summary to the next. Why might the run fail silently?
A: The next agent cannot see the deadline and may produce a plausible action without it.
Extra: A code-held record passes exact fields, though it cannot recover facts never recorded.

---

Q: [Ch3 / Roles vs Modular State] Why can splitting a system into agents with shorter prompts still increase its complexity?
A: The complexity can move into handoffs, extra model writers, and uncapped send-backs.
Extra: Count $H$, $W$, and $U$, not only prompt length.

---

Q: [Ch3 / Topology Choice] One segment of an otherwise drawable process is open-ended. Should the whole job become a model-driven loop?
A: No. Keep the workflow and consider a bounded loop only for the segment that needs it.
Extra: First name the exact case that fails on the simpler design.

---

Q: [Ch3 / Path vs Fences] After choosing the simplest topology that can express the path, what should decide the safeguards around judgments and writes?
A: Whether each result can be checked and whether each action can be undone.
Extra: A rule that must always hold belongs in code, whatever the topology.
