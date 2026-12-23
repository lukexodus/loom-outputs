---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Bootstrap] Why must a size-$n$ bootstrap resample be drawn **with** replacement?

A: Without replacement, every resample is just the original sample reordered, so the statistic never varies.

Extra: This assumes an order-independent statistic such as the mean or median.

---

Q: [Ch2 / Bootstrap] Why can the spread of resampled statistics estimate a standard error?

A: The sample stands in for the population, so resampling it imitates repeated sampling.

Extra: The imitation is only as good as the sample's representation of the population.

---

Q: [Ch2 / Bootstrap: $B$ vs $n$] You raise $B$ from 2,000 to 200,000 with the same data. What improves?

A: Computational stability. You gain no new information about the population.

Extra: A smaller sampling uncertainty typically requires more real observations.

---

Q: [Ch2 / Bootstrap bias] A survey reached only heavy users. Why can't bootstrapping correct its estimate of average usage?

A: Every resample draws from the same biased sample, so the bootstrap distribution inherits the bias.

Extra: A narrow interval can be precisely centered in the wrong place.

---

Q: [Ch2 / Bootstrap debugging] With 200 independent observations, your bootstrap SE for the mean is five times $s/\sqrt{n}$. What should you suspect first?

A: A code error.

Extra: For a mean at moderate $n$, the two calculations should be close.

---

Q: [Ch2 / Percentile interval] After computing the bootstrap means, how do you obtain a 90% percentile interval?

A: Sort them, cut 5% from each end, and report the remaining endpoints.

Extra: The confidence level is split equally between the two discarded tails.

---

Q: [Ch2 / Mean interval vs data range] You need the range covering the middle 95% of individual delivery times. Use a 95% interval for the mean, or quantiles of the data?

A: Quantiles of the data.

Extra: The interval for the mean shrinks as $n$ grows, but individual delivery times do not become less variable.

---

Q: [Ch2 / Interval width] You want an interval about half as wide, with similar data spread and the same confidence level. How should $n$ change?

A: Make it about four times as large.

Extra: Width scales roughly as $1/\sqrt{n}$.

---

Q: [Ch2 / Confidence vs precision] Why does moving from 90% to 99% confidence on the same data usually widen the interval?

A: The method must include more plausible estimation error to capture the parameter more often.

Extra: Higher confidence buys coverage at the cost of precision.

---

Q: [Ch2 / Meaning of 95%] A computed 95% confidence interval is $[12, 18]$. What does "95%" describe?

A: The long-run capture rate the interval-building procedure aims for.

Extra: It is not a 95% probability for this finished interval; a probability about the parameter needs a prior.

---

Q: [Ch2 / Nominal vs actual coverage] What is the difference between confidence level and actual coverage?

A: The confidence level is the target; actual coverage is the share of intervals that really capture the parameter over repeated sampling.

Extra: Small skewed samples or biased sampling can make actual coverage fall below the label.

---

Q: [Ch2 / Future means] Why is a 95% confidence interval not a range expected to contain 95% of future sample means?

A: Both the current interval's center and each future mean vary from sample to sample.

Extra: The difference between two independent means of equal size has about $\sqrt{2}$ times the SD of one mean's sampling error.

---

Q: [Ch2 / Coverage simulation: $B$ vs $R$] Your estimated coverage fluctuates too much between simulation runs. Which should you increase to sharpen it: resamples $B$ or repetitions $R$?

A: $R$, the number of fresh samples and intervals tested.

Extra: $B$ stabilizes the endpoints within one interval.

---

Q: [Ch2 / Monte Carlo error] A nominal 95% method covers 93% of the time in $R=1000$ repetitions. Is simulation wobble a likely sole explanation?

A: Not very. The estimate is over two Monte Carlo SEs below 95%.

Extra: $\sqrt{0.93(0.07)/1000}\approx0.008$, or about 0.8 percentage points.

---

Q: [Ch2 / z to t] Why does estimating $\sigma$ with $s$ call for a t critical value larger than the corresponding z value?

A: $s$ varies between samples, which gives the t-score thicker tails.

Extra: As $n$ grows, $s$ becomes steadier and the 95% critical value approaches 1.96.

---

Q: [Ch2 / t interval application] For $n=16$, $s=8$ and $t^*=2.131$, what is the margin of error for the mean?

A: About $4.26$.

Extra: The standard error is $8/\sqrt{16}=2$, using $15$ degrees of freedom for $t^*$.

---

Q: [Ch2 / t-score coverage] In a coverage experiment for $\bar{x}\pm c\,s/\sqrt{n}$, what event involving the t-score means the interval captured $\mu$?

A: $-c \le (\bar{x}-\mu)/(s/\sqrt{n}) \le c$.

Extra: Coverage is therefore the long-run fraction of t-scores within those limits.

---

Q: [Ch2 / Small skewed sample] You have eight strongly right-skewed observations. Does switching from a t interval to a percentile bootstrap solve the coverage problem?

A: Not automatically. Both can under-cover.

Extra: Resampling cannot supply population features that the small sample missed.

---

Q: [Ch2 / Proportion at the boundary] You observe $x=0$ successes in $n=25$ trials. Why is the Wald interval unacceptable?

A: It has zero width, falsely suggesting certainty that $p=0$.

Extra: With $\hat p=0$, the estimated standard error is also zero.

---

Q: [Ch2 / Add-two adjustment] For 1 success in 20 trials, what proportion centers the adjusted 95% interval?

A: $(1+2)/(20+4)=0.125$.

Extra: The added outcomes are a calculation device, so still report the real data as $x=1$, $n=20$.

---

Q: [Ch2 / Rare proportions] Why can a Wald interval still perform poorly when $n$ is large?

A: If $p$ is very close to 0 or 1, the sample may still contain very few successes or failures.

Extra: Check coverage at the relevant combination of $p$ and $n$.

---

Q: [Ch2 / Cluster resampling] You have 10 readings from each of 30 independent patients. What should you resample to estimate a population-level mean?

A: Whole patients, with replacement, keeping each patient's readings together.

Extra: Treating 300 dependent rows as independent can make the interval too narrow.

---

Q: [Ch2 / Extreme values] Why does an ordinary percentile bootstrap struggle to estimate a population's upper limit from the sample maximum?

A: No resampled maximum can exceed the largest observed value.

Extra: If the true limit lies above that value, the interval cannot reach it.

---

Q: [Ch2 / Ordinary vs parametric bootstrap] What changes about the source of new samples in a parametric bootstrap?

A: They are simulated from a fitted model instead of drawn from the observed values.

Extra: This can go beyond the observed edge, but a wrong model can give confidently wrong results.

---

Q: [Ch2 / Method agreement] Bootstrap and formula intervals nearly match on data from a biased sample. Why is that weak evidence of correctness?

A: Both methods can share the same sampling error.

Extra: Agreement checks consistency between calculations, not the quality of data collection.
