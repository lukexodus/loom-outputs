---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch04]
status: draft
---

Q: [Ch4 · Proportion tests] In a one-proportion z test, why does the standard error use $p_0$ rather than $\hat p$?

A: The p-value is computed in the null world, where the true proportion is $p_0$, so $p_0$ sets the spread.

Extra: $SE_0=\sqrt{p_0(1-p_0)/n}$ describes chance variation if $H_0$ is true.

---

Q: [Ch4 · Proportion tests] You test $p_0=0.05$ with $n=20$. Should you rely on the z test or the exact binomial test?

A: The exact test, since only $np_0=1$ success is expected.

Extra: Rare outcomes make the null distribution lopsided, so a symmetric bell curve can be a poor approximation.

---

Q: [Ch4 · Exact vs simulated] What is the essential difference between how exact and simulated proportion tests get the null probability of extreme results?

A: Exact adds the binomial probabilities of every qualifying count; simulation estimates that total from random null runs.

Extra: Both need the same null value and the same rule for which results count as extreme.

---

Q: [Ch4 · Simulated p-value] None of 9,999 null simulations is as extreme as the observed result. What p-value do you report?

A: $(0+1)/(9999+1)=0.0001$.

Extra: A finite simulation cannot show that the probability is zero; the added one prevents reporting it as such.

---

Q: [Ch4 · Error sources] Why does running many more simulations not make a z test's p-value more accurate?

A: Extra runs reduce only the simulation's Monte Carlo error; the z calculation does not use them.

Extra: z's error comes from approximating a discrete binomial distribution with a smooth bell curve.

---

Q: [Ch4 · One-sample vs paired t] Twelve people are each measured before and after a program. What single list do you analyze, and against what null mean?

A: The 12 within-person differences, against 0.

Extra: Here $n=12$ pairs and df $=11$, not 24 observations.

---

Q: [Ch4 · Paired t] A study has $n=16$ pairs, mean difference 3 and SD of differences 6. What is $t$?

A: $t=3/(6/\sqrt{16})=2.0$.

Extra: The SD must be that of the differences, not of the before or after readings.

---

Q: [Ch4 · t cutoff] With df $=15$, $t=2.0$ and a two-sided 5% level, why is it wrong to reject because $2.0>1.96$?

A: The t cutoff is about 2.13, so the result does not reach the 5% level.

Extra: Estimating the spread from a small sample adds uncertainty, which widens the reference distribution's tails.

---

Q: [Ch4 · Sign-flip test] Why is it legitimate to flip the signs of paired differences at random under the null?

A: If differences are symmetric about 0 and pairs are independent, each size was equally likely to be positive or negative.

Extra: Resampling still has assumptions; strong asymmetry undermines this one.

---

Q: [Ch4 · p-value meaning] A paired test gives $p=0.014$. What has probability 0.014?

A: Getting a result at least this extreme, assuming the null hypothesis and the test's assumptions hold.

Extra: It is not the chance that there is no effect, because the calculation starts by assuming none.

---

Q: [Ch4 · Significance vs cause] A before-and-after program study with no control group gives a significant paired test. Why can't you credit the program?

A: The test detects a change but does not rule out other causes of that change.

Extra: Time trends, practice effects or regression to the mean can also move later readings.

---

Q: [Ch4 · Welch SE] Group 1 has $s=6$, $n=9$; group 2 has $s=8$, $n=16$. What is Welch's standard error for the difference in means?

A: $\sqrt{36/9+64/16}=\sqrt{8}\approx2.83$.

Extra: For independent groups the variances of the two means add; their standard errors do not.

---

Q: [Ch4 · Welch vs shuffle] What extra condition does shuffling group labels build into the null that Welch's test does not require?

A: That both groups share the same distribution, including the same spread.

Extra: Labels are interchangeable only if swapping them would not change how the data were generated.

---

Q: [Ch4 · Unequal spreads] Group A has 8 people with SD 20; group B has 60 people with SD 5. Which way is a shuffle of the raw mean difference likely to err?

A: It tends to give too small a p-value, overstating the evidence.

Extra: Mixing labels hides that the small group is the noisy one; if the large group were noisier, the tendency would reverse.

---

Q: [Ch4 · Effect size] Why report the raw mean difference alongside Cohen's d?

A: The raw difference shows the change in real units; d shows it relative to the pooled SD.

Extra: Neither is a p-value, so judge size separately from evidence against the null.

---

Q: [Ch4 · Chi-square expected count] A cell's row total is 40, its column total is 30 and the table total is 100. What is its expected count?

A: $40\times30/100=12$.

Extra: "Expected" means what independence predicts given these margins.

---

Q: [Ch4 · Chi-square df] Why does a $2\times3$ table have only 2 degrees of freedom?

A: With the margins fixed, choosing two suitable cells determines the other four.

Extra: In general, df $=(\text{rows}-1)(\text{columns}-1)$.

---

Q: [Ch4 · Chi-square vs strength] Every count in a table is multiplied by 5. What happens to $\chi^2$ and to the row percentages?

A: $\chi^2$ becomes 5 times as large; the percentages stay the same.

Extra: $\chi^2$ reflects sample size as well as association, so it does not measure strength on its own.

---

Q: [Ch4 · Small expected counts] A table has an expected count of 2. How should you get the p-value in this course's method?

A: Use the shuffle rather than the chi-square curve.

Extra: The curve is a large-sample shortcut; the threshold of about 5 is a guide, and shuffling does not fix dependent data.

---

Q: [Ch4 · Independent unit] Eight patients each give 50 readings. Why is it wrong to treat this as 400 independent observations?

A: Readings from one patient are related, so the separate information comes mainly from the 8 patients.

Extra: Counting rows usually makes the standard error too small and overstates the evidence.

---

Q: [Ch4 · Clusters] Whole classrooms are assigned to teaching methods. Why is averaging each student's repeated scores still not enough?

A: Students within a classroom are linked, and the classroom is what was assigned, so it is the independent unit.

Extra: Analyze at the classroom level or use a method that models the clustering.

---

Q: [Ch4 · Plot check] What can a plot in collection order reveal that a histogram of the same values hides?

A: Drift or other patterns over time.

Extra: A histogram discards order, and drift can undermine the independence or common-distribution assumption.

---

Q: [Ch4 · Sensitivity check] Why can two methods agree and still both give a misleading answer?

A: They may share a wrong assumption, such as treating linked observations as independent.

Extra: A second method is informative mainly about the assumptions on which it differs from the first.

---

Q: [Ch4 · Method choice] You try three tests and report only the smallest p-value. Why does that number overstate the evidence?

A: The real procedure was "pick the best of three", which the single-test p-value does not account for.

Extra: Choose the main test before seeing results, and report every sensitivity check.

---

Q: [Ch4 · Limits of the test map] The same people answer a yes/no question before and after. Why shouldn't you run an ordinary chi-square test on a time-by-answer table?

A: That test treats the two sets of answers as independent, but they are paired.

Extra: This falls outside the chapter's test map; McNemar's test is a standard method for paired yes/no data.

---

Q: [Ch4 · Parametric vs resampling] A sample is very small and has an extreme value. Why doesn't switching to resampling automatically solve the problem?

A: Resampling has little information to work with and still relies on assumptions about how the data arose.

Extra: Few units give weak checks, whichever calculation turns them into a p-value.
