---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch08]
status: draft
---

[Ch08 / Density / Meaning of height]  
Q: A density of response times has $f(2) = 0.4$ per second. How do you turn this into an approximate probability of landing near 2 seconds?
A: Multiply by a small width. For a 0.1 s window around 2 s, the probability is about $0.4 \times 0.1 = 0.04$.
Extra: Height is share per unit width, so it becomes a probability only after a width is applied.

---

[Ch08 / Density / Height above 1]  
Q: A quantity is spread evenly from 0 to 0.2 m. Why is a density height of 5 per metre legitimate?
A: The area is $5 \times 0.2 = 1$, and only area has to stay within 1.
Extra: Squeezing the same total probability into a narrower range forces a taller density.

---

[Ch08 / Density / Exact values]  
Q: In a continuous model, why can a value that actually occurs have probability 0?
A: A single point has zero width, so the area above it is zero.
Extra: Probability 0 does not mean impossible here; positive probability belongs to intervals.

---

[Ch08 / Density / Lumps]  
Q: Many customers wait exactly 0 minutes, and the rest wait a continuously varying time. Why can't a density alone describe this?
A: The exact value 0 holds a positive share, but the area under a density at a single point is always 0.
Extra: As the bin around 0 narrows, its share levels off above zero instead of vanishing.

---

[Ch08 / CDF / Density vs CDF]  
Q: What is the difference between what a density $f(x)$ and a CDF $F(x)$ tell you at a point $x$?
A: $F(x)$ is the probability collected up to $x$; $f(x)$ is how fast it is being collected at $x$.
Extra: This is why $F(d) - F(c)$ equals the area under $f$ from $c$ to $d$.

---

[Ch08 / Uniform / Application]  
Q: A delivery time is uniform from 10 to 30 minutes. By what time have 90% of deliveries arrived?
A: 28 minutes, from solving $(x - 10)/20 = 0.9$.
Extra: "Time by which a share $q$ has happened" means solve $F(x) = q$.

---

[Ch08 / Uniform / Model choice]  
Q: You know only that a task takes at least 2 and at most 10 minutes. Why is that not enough to model it as uniform?
A: The endpoints say nothing about how probability is spread between them; uniform also claims that equal widths are equally likely.
Extra: Values could cluster near the middle or one end while keeping the same minimum and maximum.

---

[Ch08 / Uniform / Slicing weights]  
Q: When finding the mean of a non-flat density by slicing, why is it wrong to give each of $n$ equal-width slices weight $1/n$?
A: Each slice's probability is its area, and slices of different height have different areas.
Extra: Equal weights are correct only when the density is flat.

---

[Ch08 / Uniform / Coarse slices]  
Q: You approximate a uniform variable by placing each slice's probability at its midpoint. Why is the resulting variance too small?
A: It discards the spread inside each slice.
Extra: Refining the slices shrinks the missing within-slice spread toward zero.

---

[Ch08 / Exponential / Link to Poisson]  
Q: Arrivals are Poisson with rate $\lambda$. Why is the chance of still waiting at time $t$ equal to $e^{-\lambda t}$?
A: Still waiting at $t$ is the same event as zero arrivals by $t$, whose Poisson probability is $e^{-\lambda t}$.
Extra: This turns a question about waiting time into a question about a count.

---

[Ch08 / Exponential / Interval]  
Q: Calls arrive as a Poisson process at 2 per hour. What is the chance the first call comes between 0.5 and 1 hour from now?
A: $e^{-1} - e^{-2} \approx 0.233$.
Extra: Subtract the survival at the later time from the survival at the earlier time.

---

[Ch08 / Exponential / Mean vs median]  
Q: Why is the median of an exponential wait, $\ln 2 / \lambda$, shorter than its mean, $1/\lambda$?
A: The long right tail of rare large waits pulls the mean above the halfway point.
Extra: More than half of the waits are shorter than the average wait.

---

[Ch08 / Exponential / Memorylessness]  
Q: A wait is exponential with mean 5 minutes and you have already waited 10. What is the expected additional wait?
A: 5 minutes.
Extra: With a constant rate and independent time slices, elapsed time tells you nothing about what remains.

---

[Ch08 / Exponential / Mixed cases]  
Q: Each support ticket is either fast or slow to resolve, with exponential times at different rates. Why does the combined wait lose memorylessness?
A: A long elapsed time is evidence that the ticket is a slow one, which changes the remaining-wait probabilities.
Extra: Each type is memoryless on its own, but the unknown type makes age informative.

---

[Ch08 / Exponential / Rejecting the model]  
Q: Data show that older parts are more likely than new ones to fail in the next week. Why does this alone rule out an exact exponential lifetime?
A: An exponential lifetime gives the same next-week failure probability at every age.
Extra: Wear-out means the failure rate rises with age.

---

[Ch08 / Normal / Upper tail]  
Q: Latency is modelled as normal with $\mu = 200$ ms and $\sigma = 20$ ms. What share exceeds 240 ms?
A: $z = 2$, so $1 - \Phi(2) \approx 2.3\%$.
Extra: The table gives left area, so "more than" needs the complement.

---

[Ch08 / Normal / Inverse lookup]  
Q: Latency is normal with $\mu = 200$ ms and $\sigma = 20$ ms. Which value is exceeded by only 10% of requests? ($\Phi(1.28) \approx 0.90$)
A: $200 + 1.28 \times 20 = 225.6$ ms.
Extra: Convert the share to a left area first, then use $x = \mu + z\sigma$.

---

[Ch08 / Normal / z-score vs probability]  
Q: Why can't you turn $z = 2$ into "2.3% lie above this" from the mean and SD alone?
A: The z-score gives only distance in SDs; the tail share also depends on the shape, and 2.3% assumes a normal one.
Extra: Very different distributions can share the same mean and SD.

---

[Ch08 / Normal / Conditional direction]  
Q: A healthy system trips an alarm 1% of the time. Why does this not mean an alarming system has a 1% chance of being healthy?
A: The 1% is $P(\text{alarm} \mid \text{healthy})$; the reverse, $P(\text{healthy} \mid \text{alarm})$, also depends on the base rate and on how often faulty systems alarm.
Extra: When faults are very rare, most alarms can come from healthy systems.

---

[Ch08 / CLT / Raw data vs means]  
Q: A skewed measurement is sampled 10,000 times. What becomes approximately normal as sample size grows: the raw values or the sample mean?
A: The sample mean, across repeated samples (given independent draws with finite variance). The raw values keep their skew.
Extra: More data reveals the source shape more clearly; it does not change it.

---

[Ch08 / CLT / Why a bell]  
Q: Why do totals of many comparable independent terms pile up in the middle?
A: Far more combinations of term values produce a middling total than an extreme one.
Extra: An extreme total needs many terms to lean the same way at once.

---

[Ch08 / CLT / Matched curve]  
Q: You add 100 independent delays, each with mean 5 ms and SD 2 ms. Which normal curve approximates the total?
A: Mean 500 ms and SD 20 ms.
Extra: The mean grows with $n$, but the SD grows only with $\sqrt{n}$.

---

[Ch08 / CLT / Half-step]  
Q: Using a normal curve for a count $X$, what cut-off do you use for $P(X \ge 12)$?
A: 11.5.
Extra: The count 12 occupies the bar from 11.5 to 12.5, and all of it must be included.

---

[Ch08 / CLT / Rule of thumb]  
Q: Why is $n = 100$ with $p = 0.01$ a poor case for a normal approximation, despite being well above 30?
A: Only 1 success is expected, so the count is piled near zero and strongly skewed.
Extra: The sample size needed depends on the source's skew, not on a universal threshold.

---

[Ch08 / CLT / Shared cause]  
Q: Thousands of users' delays all rise when one shared database slows. Why might their total stay far from bell-shaped even with more users?
A: The delays are not independent, so the common slowdown does not average out.
Extra: A dominant shared source of variation can defeat the CLT at any $n$.

---

[Ch08 / Model defense / Base rate]  
Q: Incidents occur in 1% of windows, alerts catch 90% of them, and 5% of normal windows also alert. About what share of alerts are real incidents?
A: About 15%: per 1,000 windows, 9 true alerts against 49.5 false ones.
Extra: $P(\text{incident} \mid \text{alert})$ is low because normal windows vastly outnumber incidents.

---

[Ch08 / Model defense / Mean vs variance]  
Q: Two delays are strongly positively correlated. Which shortcut remains valid for their total: adding the means or adding the variances?
A: Adding the means.
Extra: Linearity of expectation ignores dependence; the variance of the total also includes a covariance term.

---

[Ch08 / Model defense / Simulation agreement]  
Q: Your formula assumes independent failures, and your simulation that also assumes this agrees with it. What has been checked?
A: The calculation under that model, not whether failures are really independent.
Extra: Real-world support needs evidence that does not come from the assumption being tested.

---

[Ch08 / Model defense / More trials]  
Q: A simulation is built on the wrong arrival rate. What does running 100 times more trials achieve?
A: A more precise estimate of the wrong model's answer.
Extra: More trials reduce random wobble, not model error.

---

[Ch08 / Model defense / Stress test]  
Q: You suspect two backup servers share a power supply. How do you stress-test an outage estimate that assumed independent failures?
A: Keep the measured failure rates, add a shared-failure cause consistent with them, and report how far the outage probability moves.
Extra: Changing one assumption at a time shows what the answer depends on, but covers only the alternatives tried.
