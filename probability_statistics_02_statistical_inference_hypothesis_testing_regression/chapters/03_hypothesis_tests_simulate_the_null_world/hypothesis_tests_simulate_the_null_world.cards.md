---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Build the Null World] A researcher sees that 30 sampled users of a new layout finished faster on average than 30 sampled users of the old one. Why should $H_0$ not read "the two sample means are equal"?
A: The sample means are already observed. $H_0$ must be a claim about the underlying process or population, such as "layout has no effect on completion time."
Extra: A test asks whether chance under that process claim could plausibly produce the sample gap.

---

Q: [Ch3 / Build the Null World] Why must the simulation copy how the data were collected, in addition to assuming $H_0$?
A: The design determines how chance could have changed $T$, so it determines the spread of the null distribution.
Extra: Simulating a different design gives a tail share for a different experiment.

---

Q: [Ch3 / Null World vs Bootstrap] A student bootstraps each group from its own observed values and calls the resulting gaps a null distribution. What reveals the error?
A: The gaps centre near the observed gap instead of the no-effect value.
Extra: An ordinary bootstrap describes uncertainty around the data; a null distribution must have $H_0$ built into it.

---

Q: [Ch3 / p-Value] A one-sided test predicts an increase. Which simulated statistics count toward the p-value when $T$ is "new minus old"?
A: Those greater than or equal to the observed $T$.
Extra: Ties count, and a large decrease is not extreme under this preplanned alternative.

---

Q: [Ch3 / p-Value] Why does choosing the one-sided direction after seeing the data inflate false alarms?
A: Either direction now gets a chance to count as success, so there are two routes to rejection.
Extra: With a continuous symmetric null statistic and $\alpha < 0.5$, the real false-alarm rate is $2\alpha$.

---

Q: [Ch3 / p-Value Boundary] A test gives $p = 0.03$. What is the 0.03 a probability of?
A: Getting a statistic at least as extreme as the observed one, calculated assuming the null model.
Extra: It is not the probability that $H_0$ is true; the calculation already assumes $H_0$.

---

Q: [Ch3 / p-Value vs α] What distinguishes $p$ from $\alpha$?
A: $p$ is computed from the observed data; $\alpha$ is a cutoff chosen before seeing them.
Extra: For a valid test, $\alpha$ limits false alarms across repeated studies where the null is true.

---

Q: [Ch3 / Multiple Testing] You run 20 independent tests at $\alpha = 0.05$ with every null true. Why is at least one "significant" result unsurprising?
A: Each test is another chance for a false alarm; the chance of at least one is $1 - 0.95^{20} \approx 0.64$.
Extra: One $\alpha$ covers one planned test, not the best result selected from many.

---

Q: [Ch3 / Monte Carlo Error] A simulation with 1,000 runs returns $\hat p = 0.049$ and $\alpha = 0.05$. Why is this decision fragile?
A: The Monte Carlo standard error is about 0.007, much larger than the 0.001 distance to the cutoff.
Extra: More simulation runs reduce computing noise but add no evidence to the dataset.

---

Q: [Ch3 / Permutation vs Bootstrap] "Could the labels alone explain this gap?" versus "How uncertain is this gap?" Which resampling method answers each?
A: Shuffling labels answers the first; bootstrapping the observed groups answers the second.
Extra: Shuffling imposes no effect, while the ordinary bootstrap preserves the observed difference.

---

Q: [Ch3 / Permutation Design] Whole classrooms were randomly assigned to two teaching methods. What should be shuffled?
A: The method labels of whole classrooms.
Extra: Shuffling individual students would create assignments the experiment could never have produced.

---

Q: [Ch3 / Permutation Transfer] Each person receives treatments A and B in a randomly assigned order. How should the null shuffle work?
A: Swap the A/B labels within each person, never between people.
Extra: This preserves the pairing and mirrors the random assignment, assuming no order or carryover effects.

---

Q: [Ch3 / Permutation p-Value] None of 999 random shuffles is as extreme as the observed result. Why report 0.001 instead of 0?
A: The observed labelling is included as one possible arrangement: $(0+1)/(999+1) = 0.001$.
Extra: Finding no extreme shuffle does not show that such an outcome is impossible under the null.

---

Q: [Ch3 / Permutation Boundary] Why might a small permutation p-value for a difference in means not establish that the population means differ?
A: The shuffle assumes exchangeability, which can fail because of unequal spreads even when the means match.
Extra: Unequal group sizes can make this problem especially serious; random assignment instead justifies testing "no effect on anyone."

---

Q: [Ch3 / Evidence and Silence] An improvement matters if it is at least 5 points. A study gives $p = 0.20$ and a 95% interval of $[-3, 12]$. What can you conclude?
A: The result is inconclusive: no effect and an important improvement are both compatible with the interval.
Extra: A large p-value is not by itself evidence of no effect.

---

Q: [Ch3 / Evidence and Importance] An improvement matters if it is at least 5 points. A huge study gives $p < 0.001$ and a 95% interval of $[0.2, 0.4]$. What is the practical reading?
A: There is strong evidence of an effect, but it is far too small to matter.
Extra: Statistical significance measures surprise under the null, not practical importance.

---

Q: [Ch3 / Effect Size vs p-Value] Why can a smaller effect have a smaller p-value than a larger effect?
A: The smaller effect may have been measured much more precisely, through more data or less spread.
Extra: Compare effect estimates and intervals to judge size; do not rank effects by p-value.

---

Q: [Ch3 / Test Inversion] What makes a parameter value belong to a 95% confidence set built by test inversion?
A: The test of that candidate value is not rejected at $\alpha = 0.05$.
Extra: "Not rejected" means compatible under this test, not proven true.

---

Q: [Ch3 / Coverage Simulation] Why can a coverage simulation test only the true parameter instead of rebuilding the whole confidence set each time?
A: The set contains the truth exactly when the test of the true value does not reject it.
Extra: The same test and rejection rule must define both the check and the set.

---

Q: [Ch3 / Confidence Level] Why does lowering $\alpha$ from 0.05 to 0.01 usually widen the confidence set?
A: Rejection now requires stronger evidence, so more candidate values survive.
Extra: For the same data and test family, the 99% set is at least as wide as the 95% set.

---

Q: [Ch3 / Test vs Interval] A formula interval for a proportion and a formula test disagree near an endpoint. What is a likely cause?
A: They use different standard errors, for example one based on $\hat p$ and the other on the tested value $p_0$.
Extra: Exact agreement requires the interval to be the inversion of that same test.

---

Q: [Ch3 / Overlap Trap] Two independent estimates each have standard error 1 and differ by 3. Their 95% normal intervals overlap. Why can the difference still be significant at 0.05?
A: The difference has standard error $\sqrt{2}$, giving $z \approx 2.12$ and two-sided $p \approx 0.034$.
Extra: Judge a difference using its own test or interval, not visual overlap.
