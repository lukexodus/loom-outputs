---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Spec to promises] Why can a rule like "replies should be professional" make the pass rate depend on who is grading?

A: It names no observable behavior, so each grader invents their own standard.

Extra: The same reply can then pass for one grader and fail for another, with no change in the application.

---

Q: [Ch01 / Testable requirement] A requirement says: "When a user asks for order status, state the status." Which of the three parts of a testable requirement still needs to be specified?

A: The evidence used to check it, for example that the stated status matches the order lookup result.

Extra: The condition and the behavior alone would let a confidently wrong status look compliant.

---

Q: [Ch01 / Testable requirement] Why does adding a 1 to 5 scale to "be helpful" not make it testable?

A: The scale records a judgment but supplies no rule for reaching it.

Extra: Graders still have to decide for themselves what separates a 3 from a 4.

---

Q: [Ch01 / Constraint vs preference] A reply is warm and well written but reveals another customer's address, which the spec forbids. Can the good writing offset the violation?

A: No. Not revealing the address is a hard constraint, which cannot be traded for quality.

Extra: A quality preference makes a reply better when met. A hard constraint decides whether it is acceptable.

---

Q: [Ch01 / Scoring] Why should serious violations be reported separately from an average quality score?

A: Many good scores on other things can hide them inside the average.

Extra: A rare severe failure may barely move the total while still being unacceptable.

---

Q: [Ch01 / Promise design] A bot's only rules are "do not invent prices" and "do not insult users". It returns an empty reply and passes. What kind of rule is missing?

A: A positive requirement stating what the reply must do in that situation.

Extra: Saying nothing violates no "must not" rule.

---

Q: [Ch01 / Pass rate] A rule applies to 2 of 10 replies, and 1 of those 2 passes. What is its pass rate?

A: 50% (1 of 2 applicable replies). The other 8 are n/a.

Extra: Counting n/a as pass would report 90% (9 of 10) and hide that the rule failed half the time it applied.

---

Q: [Ch01 / Rerun variation] Correct replies to one input are worded differently on each run. What should the test check?

A: Properties that every acceptable reply must share, such as the correct order ID and status.

Extra: An exact-wording match would fail valid replies.

---

Q: [Ch01 / Open question] The spec says nothing about refunds requested after 30 days. How should a grader handle that missing decision?

A: Record it as an open question and get a decision before grading replies against it.

Extra: A rule invented by the grader is not an agreed promise of the application.

---

Q: [Ch01 / Trace: found vs sent] Retrieval finds the correct policy, but the reply ignores it. What should you check before blaming the model?

A: Whether the policy text actually entered that model request.

Extra: Text that was found but not sent cannot inform the output.

---

Q: [Ch01 / Trace: requested vs done] A trace shows the model asked to run `cancel_order`. What evidence shows what actually happened?

A: The matching tool result.

Extra: A tool call is only a request. The app has to run it, and the run can fail.

---

Q: [Ch01 / Trace: tool flow] After the app runs a tool, what must happen for the model to use the result?

A: The result must be included in a later model request.

Extra: Running a function does not by itself make its output visible to the model.

---

Q: [Ch01 / Trace: plausible vs supported] A reply about a delivery date sounds reasonable. How do you tell whether it is supported?

A: Check the earlier steps for information sent to the model that backs the date.

Extra: Fluent wording is not evidence, since a guess can read as well as a looked-up fact.

---

Q: [Ch01 / Trace limits] A tool execution is missing from the log. What can you conclude about whether it ran?

A: You cannot tell from this trace.

Extra: A trace holds only what was logged, so filling the gap by guesswork turns an assumption into evidence.

---

Q: [Ch01 / Trace limits] Why can a complete request and response trace still leave part of a model's behavior unexplained?

A: It does not show everything inside the model, such as what it learned in training.

Extra: The trace shows what this run supplied and produced, not every internal cause.

---

Q: [Ch01 / First broken step] Why is reading log rows in file order risky when looking for the first failure?

A: File order may differ from the order in which the steps ran.

Extra: A wrong order can make an inherited error look like the original one.

---

Q: [Ch01 / First broken step] Retrieval returns an outdated policy against its promise, and the model accurately summarizes it with no sign it is outdated. Which step broke first?

A: Retrieval.

Extra: The model kept its promise given its input, so the wrong final answer is inherited.

---

Q: [Ch01 / Inherited vs new error] Step 2 returns the wrong order. Step 3 uses that order and also miscalculates its refund. How should step 3's two errors be classified?

A: The wrong order is inherited. The miscalculation is new.

Extra: Fixing step 2 would not necessarily fix the arithmetic.

---

Q: [Ch01 / Evidence] Why quote a suspected failure exactly, with its step number and broken promise, instead of paraphrasing it?

A: A paraphrase can lose the detail that is the failure, such as `A-1047` becoming `A-1074`.

Extra: An exact quote lets someone else check the claim against the trace.

---

Q: [Ch01 / Spec gap vs generalization failure] What separates a specification gap from a generalization failure?

A: Whether the wanted behavior was clearly written in what the model received. If not, it is a gap. If so and the model still breaks it, it is a generalization failure.

Extra: A rule that exists only in the team's heads or in an unsent document is still a gap.

---

Q: [Ch01 / Choosing the fix] The app places another customer's order data in the model request. What should you fix first?

A: The code that selects and inserts the data.

Extra: A better instruction does not correct wrong input.

---

Q: [Ch01 / Evaluator effort] A failure comes from a rule missing in the instruction. Why fix that before building an automated evaluator?

A: The model is guessing, and supplying the rule may remove the failure cheaply.

Extra: Save evaluators for failures that persist or whose recurrence would be costly.

---

Q: [Ch01 / Improvement loop] A clearly written rule still fails on some inputs. What do you need before changing anything, so you can judge the change?

A: A measured baseline failure rate.

Extra: Without a before value, you cannot tell whether the change improved, worsened or did nothing.

---

Q: [Ch01 / Improvement loop] You swap the model but keep the instruction. Why re-run the evaluation?

A: Results measured on the old model may not hold for the new one.

Extra: The same applies to changes in instructions, inputs or code.

---

Q: [Ch01 / LLM judge] How should you check whether an LLM judge's verdicts can be relied on?

A: Compare them with your own labels on the same examples.

Extra: The judge is also a model that can make errors.

---

Q: [Ch01 / Group results] A change raises the total passes from 80 to 86 out of 100. Why is that not enough to ship it?

A: Some group or promise may have become worse while gains elsewhere raised the total.

Extra: Check results by group, especially for serious violations.

---

Q: [Ch01 / Spot checks] A system fails on 10% of independent, randomly drawn inputs. What is the chance that 5 checks show no failure?

A: $0.9^5 \approx 59\%$.

Extra: A clean run is more likely than not, even with 1 in 10 inputs failing.

---

Q: [Ch01 / Spot checks] You observe one failure in one run and none in another set of runs. What is the difference in what each observation can prove?

A: One failure proves that failures happen. Zero failures does not prove that they never happen.

Extra: A small clean sample is compatible with a nonzero failure rate.

---

Q: [Ch01 / Failure rate and sample size] With 5 random checks, why is a 2% failure rate easier to miss than a 20% one?

A: The chance of a clean run is about 90% at 2%, but about 33% at 20%.

Extra: Rarer failures need more checks before one is likely to appear.

---

Q: [Ch01 / Independence] Why is rerunning one input five times not the same as testing five random user inputs?

A: It samples variation on that one input, not the range of inputs the system receives.

Extra: Applying $(1-f)^n$ to real traffic requires independent random draws from that traffic.

---

Q: [Ch01 / Sampling bias] A developer tests only short, clearly worded questions they wrote themselves, and all pass. Why might the result mislead?

A: Hand-picking easy inputs can inflate the pass rate compared with real use.

Extra: How inputs were chosen is tied to how likely they are to fail.

---

Q: [Ch01 / Benchmark vs task set] What can a task-specific evaluation set tell you that a general leaderboard rank cannot?

A: How candidates do on your kind of inputs under your promises and pass rules.

Extra: Use the leaderboard to shortlist, then measure on your own task.

---

Q: [Ch01 / Ranking reversal] Model A beats Model B on a benchmark. How can B beat A on your task under the same scoring rule?

A: Your input mix can give more weight to kinds of input where B is stronger.

Extra: A total depends on how often each kind of input appears.

---

Q: [Ch01 / Scoring rule] One scoring rule rewards detail and another penalizes unsupported claims. Why can they pick different winners?

A: Each rule defines "better" differently.

Extra: A score is meaningful only for what its rule measures.

---

Q: [Ch01 / Benchmark size] Why does enlarging a general benchmark not make it a test of your application?

A: It reduces uncertainty about the benchmark's own question, not yours.

Extra: More of the wrong inputs or pass rules does not fix the mismatch.

---

Q: [Ch01 / Model comparison] Why run every candidate model on the same inputs?

A: It allows a row-by-row comparison of where each one passes or fails.

Extra: With different inputs, a score gap may come from input difficulty rather than the model.
