---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Two Ways to Be Wrong] A filter change truly does nothing, but your test declares an improvement. Which error is this?
A: A Type I error, a false alarm.
Extra: It rejects a true $H_0$; a Type II error instead misses a real effect.

---

Q: [Ch05 / Error Rates] Why does a stricter cutoff cause more misses when $n$ and the true effect are fixed?
A: Rejection now needs stronger evidence, so more real effects fail to clear the bar.
Extra: Lowering α trades false alarms for misses; it does not reduce both.

---

Q: [Ch05 / Meaning of α] A result is significant at $\alpha = 0.05$. Why can't you say it has a 5% chance of being wrong?
A: α is the rejection rate when $H_0$ is true, not the probability that $H_0$ is true given a rejection.
Extra: It describes the rule's long-run behavior in a stated world, not the truth of one result.

---

Q: [Ch05 / Checking a Rule] You want to estimate a new test's false-alarm rate by simulation. What kind of world must you generate?
A: One with no real effect, then count how often the rule rejects.
Extra: To count misses, simulate a world with a specified real effect; either answer is only as good as the simulated model.

---

Q: [Ch05 / Changed Procedure] You peek after every few observations and stop when $p < 0.05$. Why might the false-alarm rate no longer be 5%?
A: Repeated looks give a true null several chances to cross the cutoff.
Extra: The advertised α assumes the planned procedure; sequential designs need stopping rules built to control it.

---

Q: [Ch05 / Power] A study has 80% power. What exactly happens 80% of the time?
A: The test rejects $H_0$, across repeats in which the assumed effect and other conditions hold.
Extra: This is not an 80% chance that a significant result is true.

---

Q: [Ch05 / Sample Size] You halve the smallest difference in means you want to detect. Holding spread, α and power fixed, how does required $n$ change?
A: It becomes about four times as large.
Extra: Required $n$ scales roughly with $(\sigma/\delta)^2$.

---

Q: [Ch05 / Sample Size] A power calculation for two equal independent groups returns $n = 64$ per group. How many participants must be analyzed in total?
A: 128.
Extra: Expected dropout means you must enroll more than this.

---

Q: [Ch05 / Target Effect] Why is it risky to set the target effect in a power calculation from a small pilot's estimate?
A: The estimate is very noisy, and an inflated one yields a sample size that is too small.
Extra: Base the target on the smallest effect worth detecting.

---

Q: [Ch05 / Tiny Significant Studies] Why should a significant effect from a tiny, low-powered study be suspected of exaggeration?
A: With so much noise, mainly unusually large estimates clear the significance bar.
Extra: Filtering on significance selects overestimates, often called the winner's curse.

---

Q: [Ch05 / Non-significance] The smallest worthwhile gain is 5 points. A non-significant result has a confidence interval of $[-1, 12]$. What can you conclude?
A: The study is inconclusive: both no effect and a worthwhile gain remain compatible with the data.
Extra: An interval of $[-1, 2]$ would instead argue against a gain as large as 5.

---

Q: [Ch05 / Sampling vs Assignment] Volunteers are randomly assigned to two study apps. What does the random assignment support, despite the lack of random sampling?
A: A causal comparison of the apps among those volunteers.
Extra: Generalizing to a wider population needs representative sampling or a separate argument.

---

Q: [Ch05 / Confounding] Motivated students choose tutoring more often and would score higher anyway. Why can tutored students outperform even if tutoring does nothing?
A: Motivation affects both who gets tutoring and the score.
Extra: A confounder creates a group difference that is easy to mistake for a treatment effect.

---

Q: [Ch05 / Observational Data] Why doesn't collecting millions more observational records remove confounding?
A: More data reduces random noise but leaves the biased way people entered the groups unchanged.
Extra: The result can be a very precise answer to the wrong question.

---

Q: [Ch05 / Dropout] A randomized trial loses many struggling participants from only the treatment group. Why is the final comparison now suspect?
A: The people remaining are no longer balanced by the original random assignment.
Extra: Selective dropout can make a treatment look better even if it helps no one.

---

Q: [Ch05 / Blocking] Why does blocking on prior skill increase power when skill strongly affects the outcome?
A: Comparing within skill blocks removes much of the skill-related noise from the treatment comparison.
Extra: Block on a pre-treatment trait, then randomize inside each block.

---

Q: [Ch05 / Mirrored Analysis] In a matched-pair experiment with random assignment inside each pair, which label shuffles belong in a randomization test?
A: Swaps within each pair only.
Extra: Shuffling across pairs imitates an assignment process that was never used.

---

Q: [Ch05 / Small Paired Studies] With 5 pairs and nonzero differences, can an exact two-sided sign-flip test of the mean difference give $p < 0.05$?
A: No. Its smallest possible p-value is $2/32 = 0.0625$.
Extra: A smaller p-value from a formula test here would lean on its distributional assumptions.

---

Q: [Ch05 / Simpson's Paradox] Treatment A beats B on easy cases (9/10 vs 80/100) and hard cases (30/100 vs 2/10). Why can B still win overall?
A: A mostly received hard cases, while B mostly received easy ones.
Extra: The totals are weighted averages with very different weights: 39/110 for A and 82/110 for B.

---

Q: [Ch05 / Confounder vs Middle Step] You want a treatment's total effect on recovery, and the treatment works partly by lowering blood pressure. Should you stratify on post-treatment blood pressure?
A: No. Blood pressure is a middle step on the causal path.
Extra: Holding it fixed can remove part of the effect you want; a pre-treatment common cause is a different case.

---

Q: [Ch05 / Common Effect] Admission depends on test score and interview. Why can the two appear negatively related among admitted students even if unrelated among applicants?
A: Among those admitted, weakness in one tends to be offset by strength in the other.
Extra: Filtering on a common effect (a collider) can manufacture an association.

---

Q: [Ch05 / Analysis Plan] After seeing results, you find a sensible reason to remove some participants. How should the new analysis be labelled?
A: Exploratory.
Extra: A sensible choice is still not one made in advance; report the planned analysis too.

---

Q: [Ch05 / Exploration vs Confirmation] An unplanned subgroup shows a striking effect. What is the appropriate next step to confirm it?
A: Test that specific claim in a new study with a plan written beforehand.
Extra: The data that suggested a hypothesis do not provide an independent test of it.

---

Q: [Ch05 / Limits of Planning] A preregistered observational study follows its plan exactly. Why might its causal claim still be biased?
A: A plan restricts analytic choices but does not randomize who receives the treatment.
Extra: Following a plan cannot repair confounding or selection in the design.
