---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch06]
status: draft
---

Q: [p-Values / Shuffle Test] In a shuffle test, why can you move the group labels while keeping every result fixed?

A: If the label makes no difference, each person's result would have been the same under either label.

Extra: Shuffling builds the gaps that chance alone would produce under that assumption, keeping group sizes unchanged.

---

Q: [p-Values / Shuffle Test] You run 1,000 label shuffles, and 30 give a gap at least as extreme as the real one. What does this estimate, in plain words?

A: p ≈ 0.03: if nothing were going on, gaps this extreme or more would turn up about 3% of the time.

Extra: Ties count as "at least as extreme".

---

Q: [p-Values / Interpretation] Why can't p = 0.03 mean "there is a 3% chance that nothing is going on"?

A: p is calculated by assuming nothing is going on, so it cannot also measure how likely that assumption is.

Extra: P(data this extreme given no effect) is not P(no effect given these data).

---

Q: [p-Values / Base Rates] Of 1,000 tested ideas, 100 are true. Tests catch 80% of true ones and pass 5% of false ones. What share of the "significant" results are false?

A: 36%: there are 45 false positives among 125 significant results.

Extra: The 5% uses all false ideas as its denominator, while the 36% uses all significant results.

---

Q: [p-Values / Base Rates] Two research fields use p < 0.05 with equal power. Why can one have a much larger share of false "discoveries"?

A: Its tested ideas are true less often, so there are fewer real finds to set against the false positives.

Extra: Ask how believable the claim was before the study.

---

Q: [p-Values / Causation] A randomly sampled survey of 2 million people links a habit to better health, with a tiny p. Why is causation still unsettled?

A: People were not assigned the habit, so confounding or reverse causation could produce the gap.

Extra: A huge sample shrinks luck noise but cannot make an unfair comparison fair.

---

Q: [p-Values / Selection] A tiny p compares users who finished a program with everyone who never joined. What should you check about the missing people?

A: Whether those who dropped out were removed from the program group in a way related to the outcome.

Extra: Filtering on who finishes can create a gap even if the program does nothing.

---

Q: [p-Values / Multiple Comparisons] Why does testing 20 subgroups make a lone p < 0.05 result much less impressive?

A: Luck had 20 chances to clear the bar, and any one of them could have become the headline.

Extra: With 20 independent tests of nothing, the chance of at least one false alarm is $1 - 0.95^{20}$, about 64%.

---

Q: [p-Values / Multiple Comparisons] Your 20 subgroups overlap heavily. Why shouldn't you quote 64% as the chance of at least one false alarm?

A: That figure assumes independent tests, and overlapping groups are not independent.

Extra: With every test null at a 5% rate, the chance still lies between 5% and 100% for 20 tests.

---

Q: [p-Values / Exploration] A drug shows a gap only in left-handed patients, a subgroup noticed after looking. How should you treat this finding?

A: As a lead to check with a new test on new data.

Extra: A subgroup found afterward is not proven false, but the same data cannot both suggest and confirm it cleanly.

---

Q: [p-Values / Pre-registration] What does fixing the group, outcome and test before looking protect against?

A: Letting the results choose which question gets reported.

Extra: It does not remove false alarms, confounding or selection bias, and 20 planned tests are still 20 tests.

---

Q: [p-Values / Optional Stopping] A team checks an A/B test daily and stops the first time p < 0.05. Why is the usual 5% false-alarm rate no longer valid?

A: Every look is another chance for luck to cross the line, and the team stops when it does.

Extra: Ten equally spaced looks give about 19% false alarms unless the plan adjusts the threshold for them.

---

Q: [p-Values / Forking Paths vs Multiple Tests] An analyst reports only one test. How can there still have been many chances for a false finding?

A: The data may have guided which outcome, group or method was chosen for that one test.

Extra: Ask whether the same analysis would have been run if the data had looked different.

---

Q: [p-Values / Effect Size] Two studies both report p = 0.001. Why can't you conclude that their effects are equally large?

A: p mixes the size of the gap with how much data there is, so a small gap in a big study can match a large gap in a small one.

Extra: Read the gap in real units and its compatible range.

---

Q: [p-Values / Practical Importance] A gap is 2 percentage points, the compatible range is 0.6 to 3.4, and a change is worth making only above 5 points. What is the verdict?

A: The gap is distinguishable from zero but too small to justify the change.

Extra: The whole range sits below the worth-it line, which comes from costs, harms and goals.

---

Q: [p-Values / Inconclusive Results] A gap is 4 points, the range is −10 to +18, and 5 points would matter. Why is "no difference" the wrong summary?

A: The range includes zero but also includes harm and worthwhile benefit.

Extra: The study is inconclusive on the decision, which differs from showing the effect is negligible.

---

Q: [p-Values / Rough Margin] Two separate groups of 100 people each have success rates near 50%. About how large is the 95% luck margin on their gap?

A: About 14 percentage points, from $1.4/\sqrt{100}$.

Extra: The rule needs equal-sized groups and rates in the middle range, and it says nothing about bias.

---

Q: [p-Values / Sample Size] Using the $1.4/\sqrt{n}$ rule, how much must each group grow to cut the luck margin in half?

A: To four times as many people.

Extra: The margin shrinks with the square root of $n$.

---

Q: [p-Values / Rare Outcomes] Why is $1.4/\sqrt{n}$ a poor margin for an outcome affecting a few people per 1,000?

A: It is built for rates in the middle range and can be far too wide for rare outcomes.

Extra: Use the study's reported range and state the gap per 1,000 or 100,000.

---

Q: [p-Values / Adjusted Analyses] A regression "controlling for age and income" gives a narrow range. Why might the causal answer still be far off?

A: The range covers luck, not confounders that were left out or badly measured.

Extra: A precise estimate can be precisely biased.

---

Q: [p-Values / Power] A study had little chance of detecting an effect large enough to matter, and found p = 0.40. What can you say about that effect?

A: Very little: missing it would be likely even if it were real.

Extra: Check whether the compatible range still includes effects that matter.

---

Q: [p-Values / Power] The true gap is about equal to the $1.4/\sqrt{n}$ significance bar. Roughly how often will a study of that size clear the bar in the right direction?

A: About half the time.

Extra: Observed gaps scatter roughly evenly above and below the true gap, so "big enough to matter" needs more data than just reaching the bar.

---

Q: [p-Values / Winner's Curse] Why do significant results from small studies tend to overstate effect sizes?

A: The bar is high, so mostly the estimates that luck pushed upward in size get through.

Extra: Expect a well-run larger replication to often find a smaller effect.

---

Q: [p-Values / Low Power vs False Share] With the same plausibility and threshold, why does lower power make a significant result less trustworthy?

A: It yields fewer real finds while the false-positive rate stays the same, so false ones make up a larger share.

Extra: With 100 true ideas in 1,000 and a 5% threshold, cutting power from 80% to 20% raises the false share from 36% to about 69%.
