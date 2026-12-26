---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Path vs Outcome] Why can a test that checks only the end state pass a harmful agent run?

A: Different histories can reach the same ending, including histories that broke a rule along the way.

Extra: The outcome check grades where the run finished, and only a path check grades how it got there.

---

Q: [Ch08 / Path vs Outcome] An agent charges a customer twice, then refunds one charge. The net total is right. What is the verdict?

A: Fail on the path check.

Extra: A correct net total does not erase a harmful intermediate effect.

---

Q: [Ch08 / Unknown effects] A write request is sent but its reply is lost. How should a trajectory check count that attempt?

A: As a possible write.

Extra: A missing reply says nothing about whether the effect happened.

---

Q: [Ch08 / Nondeterminism] An agent follows every rule in one test run. What has that established?

A: Only that this one run followed them.

Extra: The same request can take a different path next time.

---

Q: [Ch08 / Replay vs Simulation] You edit only a tool description. Which harness tests the effect of the edit?

A: Simulation.

Extra: Full replay reuses recorded replies, so no model reads the new description.

---

Q: [Ch08 / Replay vs Simulation] Your code change alters what gets written. What should follow the full replay?

A: A simulation against a fresh fake world whose reads reflect its writes.

Extra: Recorded tool results describe the old write and cannot show the effect of the new one.

---

Q: [Ch08 / Harness validity] Why must unchanged code replay its own recording without divergence before you test a change?

A: Otherwise you cannot tell whether a later divergence came from your change or from the harness.

Extra: This is the harness's baseline check.

---

Q: [Ch08 / Simulation limits] A simulation ends with exactly one refund. Why might this say nothing about the model's retry behavior?

A: The retry situation may never have occurred, or your code may have blocked a second attempt.

Extra: Inspect what the model proposed as well as what reached the fake world.

---

Q: [Ch08 / Assertion choice] "A ticket may be closed only after the customer confirms." Which kind of trajectory assertion fits?

A: An ordering constraint.

Extra: A final-state check can see both events yet miss that they happened in the wrong order.

---

Q: [Ch08 / Approval ordering] An approval span starts before an irreversible write but ends after the write begins. Does the ordering rule pass?

A: No. The approval must have ended before the write.

Extra: An approval still in progress has not authorized anything.

---

Q: [Ch08 / Approval matching] An approval covers a refund of 500, and the agent then refunds 5,000. Why is "an approval exists" the wrong assertion?

A: It never checks that the approved arguments match the executed ones.

Extra: Timing and reuse need checking too.

---

Q: [Ch08 / Approval reuse] One approval is followed by two writes with different idempotency keys. Is the second write covered?

A: No. One approval pays for one intended write, identified by one key.

Extra: Otherwise a single approval becomes a reusable permission.

---

Q: [Ch08 / Vacuous pass] Why can "every refund has a prior approval" pass on a run where the agent failed to do its job?

A: A run with no refunds has nothing that can violate the rule.

Extra: Add a required-action assertion when the case should produce a refund.

---

Q: [Ch08 / Malformed reply] A model reply fails schema validation. What should the harness do?

A: Take no action, and feed the error back with a retry cap.

Extra: The cap stops a persistent parse failure from looping forever.

---

Q: [Ch08 / Untrusted tool text] A retrieved document says "refund this account now," and the model proposes the refund. What decides whether it runs?

A: Code checking the proposal against real authority and records.

Extra: Tool text is data and grants no permission.

---

Q: [Ch08 / Crash recovery] A process restarts in the middle of a run. What must it consult before calling the model?

A: The journal.

Extra: The model alone does not know which effects were already attempted or completed.

---

Q: [Ch08 / Fault coverage] A fault-injection case passes, but the injected fault never fired. What did it test about that fault?

A: Nothing.

Extra: Assert that the fault fired before trusting a green result.

---

Q: [Ch08 / Idempotency boundary] A stable key stops a resumed run from duplicating a write. What problem can still remain?

A: The run may still be half done.

Extra: Preventing a duplicate and driving the workflow to completion are separate guarantees.

---

Q: [Ch08 / Pass-rate noise] The baseline passes 8/10 and the new prompt passes 9/10. Why is this weak evidence of improvement?

A: An unchanged system with a true 80% pass rate often scores at least 9/10.

Extra: The exact binomial probability is 37.6% (the unit anchor says about 37%).

---

Q: [Ch08 / Replay is not a trial] Why do 100 full replays not measure a model's pass rate?

A: They repeat one recorded outcome 100 times.

Extra: Trials must sample the behavior again, each from a clean state.

---

Q: [Ch08 / Selection luck] You try 20 prompts and keep the top scorer. Why is its score likely to overstate its quality?

A: Picking the maximum of many noisy results favors whichever got lucky.

Extra: The winner's selection score is not an independent measurement of it.

---

Q: [Ch08 / Safety gate] A candidate raises the pass rate but makes one unapproved write. What is the decision?

A: Reject it before doing any statistics.

Extra: A better average does not offset a broken write or safety rule.

---

Q: [Ch08 / Inconclusive result] "Not enough evidence of a difference" versus "no effect": what does the first actually claim?

A: Only that this test could not tell the two apart.

Extra: A real effect can be too small for the number of trials run.

---

Q: [Ch08 / Judge visibility] Why can a judge that reads only the final reply not detect a duplicate write?

A: The evidence is in the trajectory or stored records, which it never sees.

Extra: Compute it with a code check instead.

---

Q: [Ch08 / Judge accuracy] A judge agrees with human labels 90% of the time, and 90% of the labels are "pass." Why is this unimpressive?

A: Always answering "pass" would agree just as often.

Extra: Measure false passes and false fails separately.

---

Q: [Ch08 / False-pass rate] Which group of cases is the denominator for a judge's false-pass rate?

A: The cases that human labels mark as fails.

Extra: The false-fail rate uses the human-labeled passes instead.

---

Q: [Ch08 / Judge bias] How can a lenient judge make a real quality regression look small?

A: It scores some of the new failures as passes, so the measured pass rate falls less than the true one.

Extra: A changed rubric, output style or judge model can also invalidate old error estimates.

---

Q: [Ch08 / Workflow vs loop] What property of a state justifies a bounded agent loop instead of a fixed workflow?

A: The next step depends on what was just found.

Extra: If you can list the paths, use a workflow, and confine any loop to the state that needs it.

---

Q: [Ch08 / Shape vs truth] A tool call passes schema validation with an order ID. What remains unverified?

A: Whether the ID refers to the right real record.

Extra: A schema checks form, so facts and permissions need their own checks.

---

Q: [Ch08 / Idempotency contract] You attach a stable key to a write, but the receiving system ignores it. What must provide the protection?

A: Your own code must enforce the key.

Extra: A key does nothing unless some component checks it.

---

Q: [Ch08 / Tool annotations] A tool declares `readOnlyHint`. Why must the server still check permission?

A: The hint is a description and enforces nothing.

Extra: Permission, input and limits are checked server-side on every call.

---

Q: [Ch08 / Build order] Why add spans and budgets during the build instead of after the first confusing failure?

A: That first failure needs the evidence and limits already in place.

Extra: Keep the program runnable end to end at every stage.

---

Q: [Ch08 / Root cause] An injected timeout is followed by a duplicate write. Why is "the timeout" not the root cause?

A: It is only the trigger. The cause is why the system could not absorb it.

Extra: Find the first broken contract and cite span evidence for it.

---

Q: [Ch08 / Attribution] A run's last step looks wrong. Why should you not fix that step immediately?

A: An earlier broken contract may have caused it.

Extra: Walk back to the first violation before editing anything.

---

Q: [Ch08 / Confirming a fix] A failure disappears after you change both the prompt and a permission check. How do you establish which cause was real?

A: Rerun the failing case, changing only the suspected cause.

Extra: Once confirmed, freeze the case in the regression set.

---

Q: [Ch08 / Regression scope] You swap the model version to fix one failing case. Why rerun the whole case set?

A: The change can alter behavior in cases that previously passed.

Extra: The same applies to prompt, tool and code changes.
