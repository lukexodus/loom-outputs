---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Choosing the evaluator] When several evaluators can decide a criterion reliably, which should you use?
A: The cheapest one.
Extra: Reliability comes first; a cheap evaluator that decides wrongly does not qualify.

---

Q: [Ch04 / Choosing the evaluator] What property of a criterion makes a code check unsuitable and an LLM judge a candidate?
A: The verdict depends on meaning that no list of wordings can cover.
Extra: A judge remains only a candidate until it has been compared with human labels.

---

Q: [Ch04 / Choosing the evaluator] A bot quotes the wrong return window because the window is missing from its prompt. What should you do before building an evaluator?
A: Add the missing fact to the prompt.
Extra: Afterwards, add a guard check only if the risk of regression still justifies it.

---

Q: [Ch04 / Choosing the evaluator] A criterion needs expert knowledge and applies to only a handful of replies a month. Why might human review beat building a judge?
A: Building and validating the judge may cost more than reviewing the replies by hand.
Extra: Evaluator cost includes setup and validation, not just the price of each verdict.

---

Q: [Ch04 / Text checks] A check forbids the word "guaranteed" and flags "Delivery is not guaranteed." What kind of limitation is this?
A: Matching the word cannot tell whether the statement is affirmed or denied.
Extra: If negation matters, narrow the rule carefully or use a judge or human.

---

Q: [Ch04 / Text checks] You widen a forbidden-phrase pattern to remove several false alarms. What must you recount besides false alarms?
A: Misses: real violations the pattern no longer flags or never flagged.
Extra: Any pattern edit can move both error types, so measure both again.

---

Q: [Ch04 / Text checks] A reply is empty. Why can it pass a forbidden-phrase check?
A: There is no text for the forbidden pattern to match.
Extra: A clean result means only "this violation was not found", so require needed content separately.

---

Q: [Ch04 / Structure checks] Why must business-rule code wait until the schema layer has passed?
A: Rules assume the fields exist with the right types.
Extra: Otherwise the checker may crash or compare meaningless values instead of reporting the fault.

---

Q: [Ch04 / Structure checks] "`end_date` must not precede `start_date`." Is this a value rule or a cross-field rule?
A: A cross-field rule.
Extra: Each date can be valid alone while the pair is invalid.

---

Q: [Ch04 / Structure checks] A validator accepts `true` as a `quantity` because it uses `isinstance(x, int)`. Why?
A: In Python, `bool` is a subclass of `int`.
Extra: Exclude booleans explicitly when a field must be a number.

---

Q: [Ch04 / Structure checks] Why does `if x < 0 or x > 100: fail()` let `NaN` through?
A: Both comparisons with `NaN` are false, so the failure branch never runs.
Extra: Test for the valid range instead: `if not (0 <= x <= 100): fail()`.

---

Q: [Ch04 / Structure checks] Your checker strips code fences before parsing, but production does not. Why is the pass rate misleading?
A: It scores a repaired output that the production system never receives.
Extra: Evaluation may apply a repair only if production applies the same one.

---

Q: [Ch04 / Structure checks] 98% of replies are valid JSON. Why is this not a 98% quality rate?
A: Parsing says nothing about whether the content is correct.
Extra: A perfectly formed object can contain the wrong order, amount or decision.

---

Q: [Ch04 / Tool-call checks] A reply says "I've issued your refund." What evidence in the trace supports that claim?
A: A matching refund call with a successful result.
Extra: The reply is a claim and the call is only a request.

---

Q: [Ch04 / Tool-call checks] A forbidden `delete_account` call returns an error. Pass or fail?
A: Fail.
Extra: The application attempted a forbidden action; the error only stopped its effect.

---

Q: [Ch04 / Tool-call checks] A state-changing call appears in the log with no result. How should you record its outcome?
A: Unknown, and investigate it.
Extra: A missing result shows neither that the action happened nor that it did not.

---

Q: [Ch04 / Tool-call checks] Why must the expected refund amount come from the test case or specification, not from the logged call?
A: Comparing the log with itself cannot reveal a wrong argument.
Extra: Expected values must be independent of the behavior being judged.

---

Q: [Ch04 / Tool-call checks] An export shows two identical-looking refund rows. What should decide whether to remove one?
A: Whether they record the same call (for example, the same call ID) or two real calls.
Extra: Removing a real repeat hides a double refund.

---

Q: [Ch04 / Retrieval] An app that looks up documents gives a wrong answer. What should you check before blaming the model?
A: Whether the needed documents actually reached the model.
Extra: Editing the system message cannot supply a document that never arrived.

---

Q: [Ch04 / Retrieval] A case needs 4 documents and 3 of them appear in the top 10. What is recall@10?
A: 0.75.
Extra: The denominator is the needed documents (4), not $k$ (10).

---

Q: [Ch04 / Retrieval] Search returns 20 documents but only the top 5 enter the prompt. Which $k$ should you score?
A: $k = 5$.
Extra: A needed document ranked sixth or lower was never available to the model.

---

Q: [Ch04 / Grounding] The answer's "30 days" appears in the retrieved context. Why is that not yet proof of grounding?
A: The number may belong to a different rule.
Extra: Read the source sentence and confirm that it supports this particular claim.

---

Q: [Ch04 / Grounding] An answer's total appears nowhere in the retrieved context. Why should you not immediately call it invented?
A: It may have been calculated from supplied values or taken from the question.
Extra: A failed string match is a reason to inspect, not a verdict.

---

Q: [Ch04 / Testing checks] With "violation" as the positive class, a check flags 8 of 100 real clean traces. What is its TNR?
A: 92%.
Extra: TNR divides unflagged clean traces by all real clean traces.

---

Q: [Ch04 / Testing checks] A check raises 20 flags, 15 of them on real violations. There are 30 real violations. What is its precision?
A: 75% (15/20).
Extra: Precision divides by flags; the 30 real violations are the denominator for TPR.

---

Q: [Ch04 / Testing checks] A check passes all its fixtures. Why does this not tell you how often it is right on real traffic?
A: Fixtures test chosen, known behaviors rather than a representative sample.
Extra: Estimate performance on suitably drawn labeled traces that the check was not built from.

---

Q: [Ch04 / Testing checks] Why is a deterministic check not automatically a correct one?
A: Determinism gives repeatability, so a wrong rule repeats the same mistake.
Extra: Correctness is established by comparison with labels.

---

Q: [Ch04 / Harness core] A new check needs the tool log, but the adapter returns only reply text. Which component should change?
A: The adapter, so that it returns the tool log with the raw output.
Extra: Checks should judge recorded evidence, not reconstruct or re-request it.

---

Q: [Ch04 / Harness core] Why should every check for a case judge the same reply?
A: So that all verdicts in the record describe one behavior.
Extra: Calling the model again for each check can mix verdicts from different outputs.

---

Q: [Ch04 / Harness core] A case lists no checks. Why is treating it as a pass dangerous?
A: Nothing was tested, yet it raises the success count.
Extra: In Python, `all([])` returns `True`, so handle the empty list explicitly.

---

Q: [Ch04 / Harness core] Why avoid using Python `assert` statements to judge replies in a harness?
A: The first failure raises an exception instead of recording each check's verdict.
Extra: Assertions are also skipped when Python runs with `-O`.

---

Q: [Ch04 / Harness core] A check returns a surprising verdict. What should you inspect before changing the prompt or the check?
A: The unedited raw output.
Extra: The record shows whether the fault lies in the application's behavior or in the judging.

---

Q: [Ch04 / Stochastic runs] What separates an `error` from a `fail`?
A: An error yields no completed reply to judge; a fail is a reply that breaks a requirement.
Extra: Classify this before running any content check.

---

Q: [Ch04 / Stochastic runs] Of 100 planned trials, 81 pass, 9 fail and 10 error. Why is reporting only "90% passed" misleading?
A: It silently drops the 10 errored trials from the denominator.
Extra: Report planned, passed, failed, errored and replayed counts.

---

Q: [Ch04 / Stochastic runs] You run 20 cases for 5 trials each. How many distinct cases does your evidence cover?
A: 20.
Extra: Repeated trials reveal variation within cases, not behavior on new inputs.

---

Q: [Ch04 / Stochastic runs] You change the system message, but the cache key is built only from the user input. What goes wrong?
A: Replies produced under the old message are replayed and scored as new ones.
Extra: The key must cover everything relevant that can change the reply.

---

Q: [Ch04 / Stochastic runs] Five trials of a case share one cache entry. Why do they add no information about variation?
A: They replay a single sampled reply five times.
Extra: Cache each planned trial separately, for example by including the trial number in the key.

---

Q: [Ch04 / Stochastic runs] Why is retrying a timeout acceptable, but retrying until an answer passes a check not?
A: A timeout gives nothing to judge, whereas a bad answer is real system behavior.
Extra: Retrying bad answers removes failures from the report, not from the system.

---

Q: [Ch04 / Deterministic harness] A rule checks a structured `escalate` flag but also requires a suitably empathetic explanation. Why is code coverage only partial?
A: The flag is checkable by code, but empathy depends on meaning.
Extra: Mark the meaning-dependent part as residual and state it in the report.

---

Q: [Ch04 / Deterministic harness] Why keep a failure mode in the coverage map when no check detects it?
A: The blank row makes the coverage gap visible.
Extra: Omitting it lets an all-clear run look more complete than it is.

---

Q: [Ch04 / Deterministic harness] Why must `not_flagged` not be reported as "good"?
A: It means only that the checks which ran found no violation.
Extra: Failures outside their coverage may still be present.

---

Q: [Ch04 / Deterministic harness] A change raises the overall pass rate but adds a new forbidden action in one slice. Why not accept it on the overall score?
A: An average can hide a serious regression behind gains elsewhere.
Extra: Compare slices and inspect newly failing cases, not just totals.
