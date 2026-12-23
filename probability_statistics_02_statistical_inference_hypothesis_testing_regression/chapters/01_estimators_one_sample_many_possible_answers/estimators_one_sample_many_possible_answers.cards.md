---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch01]
status: draft
---

Q: [Estimators / Parameter vs Statistic] Two researchers draw separate random samples from the same unchanged population and get different means. What changed, and what did not?
A: The sample members and the statistic $\bar{x}$ may change; the parameter $\mu$ does not.
Extra: Sampling changes which part of the population you see, not what is there.

---

Q: [Estimators / Simple Random Sample] You randomly pick one of two classrooms and survey everyone in it. Every student has a 50% chance of selection. Why is this not a simple random sample of students?
A: Not every group of that size is equally likely; a group mixing both classrooms can never be chosen.
Extra: Equal chances for individuals are not enough to make a simple random sample.

---

Q: [Estimators / Coverage] A survey draws at random from a list that omits people without internet. Why can't a much larger sample fix this?
A: Every extra draw still comes from the incomplete list, so the omitted group stays omitted.
Extra: If the missing group differs on the measured outcome, the estimate can be biased at any sample size.

---

Q: [Sampling Distribution / Simulation] In a histogram built from 10,000 simulated samples of 50 people, each summarized by its mean, what is one dot?
A: The mean of one whole sample of 50.
Extra: A dot is a possible study result, not an individual person.

---

Q: [Sampling Distribution / SD vs SE] How do the things being compared differ between a standard deviation of the data and a standard error of the mean?
A: The data SD compares individuals; the SE compares the means from possible samples.
Extra: SE is the standard deviation of the estimator's sampling distribution.

---

Q: [Sampling Distribution / Simulation Repeats] With sample size fixed at 40, you raise the simulation from 1,000 to 100,000 repeats. What happens to the true SE?
A: Nothing; you only approximate it more steadily.
Extra: Sample size changes the study, while repeat count changes how precisely you simulate it.

---

Q: [Judging Estimators / Bias vs Variance] An estimator gives nearly the same answer in every sample, but that answer centers far from the truth. Which property is good and which is bad?
A: Variance is low (good), but bias is large (bad).
Extra: Low variance measures steadiness, not correctness.

---

Q: [Judging Estimators / MSE] Estimator A has bias 0 and variance 9. Estimator B has bias 2 and variance 1. Which has lower MSE?
A: B, with $2^2 + 1 = 5$ against A's 9.
Extra: A biased estimator can win when it buys a large enough reduction in variance.

---

Q: [Judging Estimators / Scope] Rule A beats rule B on MSE in a simulation at $n=10$. Why can't you conclude that A is better in general?
A: The ranking can change with the target, population, parameter value, sample size or score.
Extra: A comparison of estimators holds only under the conditions that were compared.

---

Q: [Bessel / Why SS/n Is Low] Why are squared deviations from $\bar{x}$ systematically too small for estimating spread around $\mu$?
A: $\bar{x}$ is fitted to the same data, and it is the center that makes the sum of squared deviations smallest.
Extra: Deviations from $\mu$ give a total at least as large, equal only when $\bar{x}=\mu$.

---

Q: [Bessel / Degrees of Freedom] Five deviations are taken from their own sample mean. Four are $-2, -1, 0, 1$. What must the fifth be, and what does this show?
A: It must be $2$; only four deviations are free to vary.
Extra: Deviations from $\bar{x}$ must sum to zero, giving $n-1$ degrees of freedom.

---

Q: [Bessel / Known Mean] The population mean $\mu$ is known, and you have $n$ independent draws. How should you estimate $\sigma^2$ without bias?
A: Average the squared deviations from $\mu$, dividing by $n$.
Extra: No center was fitted from the data, so there is no degree of freedom to give up.

---

Q: [Bessel / s vs s²] If $s^2$ is unbiased for $\sigma^2$, why is $s$ generally biased low for $\sigma$?
A: The square root is concave, so the average of the roots falls below the root of the average.
Extra: Unbiasedness does not generally survive a nonlinear transformation.

---

Q: [Bessel / Code] Your Python list is the entire population. Should you use `statistics.variance` or `statistics.pvariance`?
A: `pvariance`, which divides by the population size.
Extra: `variance` divides by $n-1$, which is meant for estimating from a sample.

---

Q: [Maximum Likelihood / Meaning] What does $L(0.7)=P(\text{data}\mid p=0.7)$ measure, and what does it not measure?
A: It measures how probable the observed data are if $p=0.7$, not the probability that $p=0.7$.
Extra: A probability for $p$ itself needs more ingredients, such as a prior in Bayesian inference.

---

Q: [Maximum Likelihood / Grid Limits] You see 7 heads in 10 independent flips and test only $p=0.5, 0.6, 0.9$. The winner is 0.6. What can you claim?
A: Only that 0.6 is the best value tried; a finer grid finds a higher likelihood at 0.7.
Extra: A grid search cannot choose a value that it never scores.

---

Q: [Maximum Likelihood / Log Scores] Why can you maximize log-likelihood instead of likelihood?
A: The logarithm is strictly increasing on positive numbers, so the ranking of candidates is unchanged.
Extra: Logs also turn products into sums, which helps avoid numerical underflow.

---

Q: [Maximum Likelihood / Model Check] You found the exact likelihood maximum, yet the model predicts the data badly. How is that possible?
A: Maximization picks the best value within the chosen model, and the model itself may be wrong.
Extra: Best available does not mean adequate.

---

Q: [1/√n / Variances Add] For independent draws, why does the spread of their sum grow like $\sqrt{n}$ rather than $n$?
A: Variances add to $n\sigma^2$, and the SD is its square root, $\sqrt{n}\,\sigma$.
Extra: Independence removes the cross terms; standard deviations themselves do not simply add.

---

Q: [1/√n / Planning] An SE is 12 with 100 independent draws. About how many draws are needed for an SE of 4?
A: 900.
Extra: Cutting SE by a factor of 3 takes $3^2=9$ times as many draws.

---

Q: [1/√n / Gambler's Fallacy] A fair coin starts with 10 heads in a row. Why can the long-run proportion still approach 0.5 without extra tails being "due"?
A: The fixed early surplus becomes a tiny share of an ever-larger number of flips.
Extra: Independent flips have no memory; dilution does the work, not compensation.

---

Q: [1/√n / Copied Data] You paste every row of a dataset three more times. Why is the SE not really halved?
A: The copies add no new independent information.
Extra: $\sigma/\sqrt{n}$ counts independent draws, not rows.

---

Q: [CLT / Raw Data vs Means] With 100,000 observations from a skewed population, the data histogram is still skewed. Does this contradict the CLT?
A: No; the CLT describes standardized sample means across samples, not the raw values.
Extra: More raw data reveals the population's shape more clearly.

---

Q: [CLT / z-score of a Mean] The center is 50 and $\sigma=10$. What are the z-scores of a sample mean of 54 at $n=25$ and at $n=100$?
A: $2$ at $n=25$ and $4$ at $n=100$.
Extra: A mean must be divided by its SE, $\sigma/\sqrt{n}$, not by the SD of individuals.

---

Q: [CLT / Rule of 30] Why can $n=30$ be enough for one population but far too small for another?
A: The speed of approach to normality depends on the population's skew and tails, and on the accuracy needed.
Extra: The classical CLT assumes independent, identically distributed draws with finite, nonzero variance; differing distributions need extra conditions.

---

Q: [CLT / Checking Shape] About 95% of simulated values lie within 2 SDs of the center. Why does this not establish a bell shape?
A: Very different shapes can have that same share.
Extra: Check the overall shape and each tail separately, since opposite tail errors can cancel in a central percentage.

---

Q: [Bell Curve Failure / Rare Values] A large loss occurs in 1 of every 1,000 claims. Why can a normal approximation for the mean of 100 claims be poor?
A: About 90% of samples contain no large loss, while the rest are pulled far upward, so the means are lopsided.
Extra: $0.999^{100}\approx0.905$; rare but important values call for a much larger $n$.

---

Q: [Bell Curve Failure / Cauchy] How does the spread of the mean of 10,000 independent standard Cauchy draws compare with that of one draw?
A: It is the same; the mean has the same standard Cauchy distribution.
Extra: Cauchy has no mean or finite variance, so neither the usual law of large numbers nor the CLT applies.

---

Q: [Bell Curve Failure / Slow vs No Convergence] How does a very skewed finite-variance source differ from a Cauchy source as $n$ grows, assuming i.i.d. draws?
A: Standardized means of the first eventually approach normal; Cauchy means never settle or become normal.
Extra: "Eventually" gives no promise that your particular $n$ is large enough.

---

Q: [Bell Curve Failure / Effective Sample Size] You have 400 dependent readings with $\sigma=10$, and the actual SE of their mean is 1. What is $n_{\text{eff}}$?
A: $10^2/1^2=100$.
Extra: For the mean, these readings are as precise as 100 independent ones; the naive SE of 0.5 is too small.

---

Q: [One-Sample SE / Mean] A random sample of 25 independent values has $s=10$. What is the estimated SE of the mean, and what does it describe?
A: $10/\sqrt{25}=2$, the typical scale of variation in $\bar{x}$ across samples.
Extra: It is not the spread of individuals, which $s=10$ estimates.

---

Q: [One-Sample SE / Proportion] In a random sample of 400 independent responses, half say yes. What is the estimated SE of $\hat{p}$?
A: $\sqrt{0.5\times0.5/400}=0.025$, or 2.5 percentage points.
Extra: Sampling a sizable fraction of a finite population without replacement calls for a finite-population correction.

---

Q: [One-Sample SE / Zero SE] A sample has 0 successes in 20 trials, so the plug-in SE is 0. Why is this not certainty that $p=0$?
A: A small positive $p$ can easily produce no successes in 20 trials.
Extra: The formula substitutes $\hat{p}$ for the unknown $p$ and breaks down badly at 0 or 1.

---

Q: [One-Sample SE / Uncertain SE] The population and sample size stay fixed, yet two random samples report different SEs for the mean. Why?
A: Each computes SE from its own $s$, which varies from sample to sample.
Extra: A computed SE is an estimate of the true SE.

---

Q: [One-Sample SE / Bias] A voluntary online poll has a million responses and a tiny computed SE. Why can it still be far from the population value?
A: Self-selection can cause bias, which the SE does not measure or remove.
Extra: A very precise-looking answer can be centered in the wrong place.
