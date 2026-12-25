---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Log profiling] Why profile a new production log before writing any cleaning rule?
A: So the rules respond to what is actually in the data, not to what you assume is there.
Extra: A rule written on assumptions can run without errors and still remove your worst failures.

---

Q: [Ch03 / Audit trail] A 50-row log ends with 44 kept rows, and the audit trail lists 4 drops. What must you conclude?
A: Two rows are unaccounted for, so the cleaning cannot be trusted until they are traced.
Extra: Raw rows = kept rows + dropped rows; a shrinking total can quietly change every rate.

---

Q: [Ch03 / Parse failures] One row in a new log fails to parse. What should the pipeline do with it instead of skipping it?
A: Keep it, flag it under a named rule, and read it.
Extra: A parse failure may itself be the product failure you are trying to find.

---

Q: [Ch03 / Rule order] Why can swapping two cleaning rules change the number of drops credited to each rule?
A: A row matching both rules is credited to whichever rule sees it first.
Extra: Per-rule counts are comparable between runs only if the rule order is the same.

---

Q: [Ch03 / Duplicates] Two rows contain the same user text. What decides whether one of them should be removed?
A: Whether they record one event (an export copy) or two events (a repeat request).
Extra: Repeated text is not proof of a repeated event, and matching by ID alone can also mislead.

---

Q: [Ch03 / Traffic vs cases] A user really sent the same request three times. How should this count in traffic shares and in the test set?
A: Three times in traffic, once as a test case.
Extra: Traffic measures how often something happens; cases measure which behaviors are checked.

---

Q: [Ch03 / Input dimensions] Why is "the reply was impolite" not a valid input dimension?
A: It describes the reply, while an input dimension must be fixed before the reply exists.
Extra: Slicing by an outcome mixes what you are measuring into how you group the rows.

---

Q: [Ch03 / Choosing dimensions] The bot promises correct refund eligibility. What question turns this promise and a failure mode into a candidate dimension?
A: "What about the input makes this failure possible?"
Extra: The answer may be a property such as purchase age that is not yet a log column.

---

Q: [Ch03 / Combinations] What is the cost of slicing on more dimensions at once?
A: Each combination holds fewer rows, so its rate is more uncertain.
Extra: Keep a split when comparing its groups, with intervals, shows that it is useful.

---

Q: [Ch03 / Empty-looking slices] A slice has a true failure rate of 10% and only 5 independent cases. How likely is it to show zero failures?
A: $0.9^5 \approx 59\%$.
Extra: Zero observed failures in a small slice is weak evidence of safety.

---

Q: [Ch03 / Slice regression] Shipping has a 90% share and moves from 80% to 86% passing; refunds has a 10% share and falls from 90% to 60%. What happens to the overall pass rate?
A: It rises from 81.0% to 83.4%.
Extra: $0.9(+6) + 0.1(-30) = +2.4$ points, so a small share can hide a severe regression.

---

Q: [Ch03 / Mix shift] Two slices stay at 90% and 60% passing, but their shares move from 50/50 to 80/20. Did the model improve, even though the overall rate rose from 75% to 84%?
A: No. Only the input mix changed.
Extra: A slice regression changes rates inside a group; a mix shift changes the groups' weights.

---

Q: [Ch03 / Decomposing change] When is $\Delta p_{\text{overall}} = \sum_s w_s \Delta p_s$ valid for comparing two runs?
A: When both runs have the same slice shares $w_s$.
Extra: If shares also move, part of the overall change comes from the mix.

---

Q: [Ch03 / Hidden slices] Every slice in your table improved, including "shipping". Why can a group of shipping requests still have regressed?
A: The "shipping" rate is also an average and can hide a subgroup you did not split out.
Extra: A slice table reveals only the groups you chose to define.

---

Q: [Ch03 / Stratified sampling] Refund errors are rare in traffic but costly. How should the test-set sampling guarantee enough refund cases?
A: Give refunds their own stratum with a quota, then pick randomly with a seed inside it.
Extra: Each row must belong to exactly one stratum, or the weights no longer describe the traffic.

---

Q: [Ch03 / Reweighting] A test set is half common cases (90% pass) and half rare cases (50% pass); production is 95% common and 5% rare. What overall production pass rate do you estimate?
A: 88%, not the raw test-set 70%.
Extra: $0.95(90) + 0.05(50) = 88$; quotas change the sample mix, so production weights must restore it.

---

Q: [Ch03 / Limits of weights] Why can't reweighting repair a stratum whose rows were hand-picked?
A: Weights correct each stratum's share, not selection bias inside the stratum.
Extra: Random picks within a stratum are what let its rows stand for that stratum.

---

Q: [Ch03 / Synthetic inputs] A colleague says, "Just ask the model for 100 more inputs." What must be decided before generating?
A: Which combinations of dimension values those inputs are meant to fill.
Extra: You choose the situations and the model writes the words; message count alone is not coverage.

---

Q: [Ch03 / Synthetic rejects] Most generated inputs for one combination are unrealistic. What should you change?
A: The generation request, not your acceptance standard.
Extra: Reject for being unrealistic, never merely for being hard.

---

Q: [Ch03 / Freezing synthetic data] Why is regenerating synthetic inputs on every evaluation run a problem?
A: The runs test different inputs, so a score change cannot be attributed to the system.
Extra: Read each input once, save it, and keep its `synthetic` tag through every edit.

---

Q: [Ch03 / Synthetic vs real] Refunds are 40% of a dataset after synthetic cases are added. Why is that not the refund share of production traffic?
A: The dataset share reflects what you chose to generate, while traffic shares come from real rows only.
Extra: A synthetic pass rate likewise does not establish real-world reliability.

---

Q: [Ch03 / Frozen context] A test case stores the user's question but not the order record the reply depended on. What can go wrong between runs?
A: The record can change, silently turning it into a different question.
Extra: Freeze the context with the input so that runs are comparable.

---

Q: [Ch03 / Grading rules] When should a test case use acceptance criteria instead of an exact match to a sampled reply?
A: When more than one wording of the reply is acceptable.
Extra: Exact match suits only a single permitted output; otherwise it rejects good replies.

---

Q: [Ch03 / Testing criteria] A new acceptance criterion passes every good reply you try. What else must you check?
A: That it fails replies that should fail.
Extra: A criterion that accepts everything also passes all the good replies.

---

Q: [Ch03 / Policy boundaries] Refunds are denied after 30 days, except for defective items. What must the test set cover around the exception?
A: Cases on both sides: late requests that qualify as defective and late requests that do not.
Extra: One side alone cannot separate "applies the exception" from "always approves" or "always denies".

---

Q: [Ch03 / Dataset versions] Last week's pass rate was 82% on dataset v3; today's is 88% on v4. Why is this not yet evidence of improvement?
A: The cases or criteria changed, so the two rates do not measure the same test.
Extra: Run both systems on one dataset version before comparing them.

---

Q: [Ch03 / Leakage] Why does editing a prompt until the development cases pass overstate general performance?
A: The edits fit those particular cases, so their score rises more than performance on new inputs.
Extra: Random sampling of the cases cannot protect against edits made after you have seen them.

---

Q: [Ch03 / Best of many] You try 20 prompts and report the best development score. Why is that score likely optimistic?
A: Picking the maximum also picks up favorable chance variation.
Extra: Measure the chosen prompt on held-out cases that played no part in the choice.

---

Q: [Ch03 / Held-out status] You never read the held-out traces, but you kept whichever prompt edit raised the held-out score. Is that split still held out?
A: No. Its results shaped the prompt, so it now functions as development data.
Extra: A case can be contaminated through its score as well as its content.

---

Q: [Ch03 / Near-copies] One wording of a request is in the development split and a rewording is held out. What is wrong?
A: Tuning on one can leak into the measurement of the other.
Extra: Assign the whole family of rewordings to one side of the split.

---

Q: [Ch03 / Coverage planning] Why list the planned slices before counting rows in a new log?
A: So a missing slice appears as a visible zero instead of never entering the plan.
Extra: Each planned slice needs a coverage row; fill it with tagged synthetic cases or declare the gap.

---

Q: [Ch03 / Rows vs coverage] A dataset doubles in size, but every new row is another common order-status question. What happens to coverage?
A: It does not extend to any new combination.
Extra: More rows can tighten an existing slice's estimate without testing anything new.
