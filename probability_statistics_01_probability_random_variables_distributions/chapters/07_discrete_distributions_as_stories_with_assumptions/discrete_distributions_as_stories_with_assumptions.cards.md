---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Binomial] Why does $P(X=k)$ include the factor $\binom{n}{k}$?
A: It counts the distinct paths, one for each choice of positions for the $k$ successes.
Extra: The paths cannot happen together, so their probabilities add.

---

Q: [Ch07 / Binomial] Why does every path with exactly $k$ successes have the same probability?
A: Each path multiplies $k$ factors of $p$ and $n-k$ factors of $1-p$, only in a different order.
Extra: This needs independent trials and the same $p$ on every trial.

---

Q: [Ch07 / Binomial boundary] Why does drawing 3 items without replacement from a batch of 10 break the binomial story?
A: Each draw changes what remains, so later chances depend on earlier results.
Extra: With a small sample from a very large batch, the change is slight and binomial is a good approximation.

---

Q: [Ch07 / Binomial transfer] Four independent requests each fail with probability $0.1$. What is $P(\text{exactly one fails})$?
A: $\binom{4}{1}(0.1)(0.9)^3=0.2916$
Extra: Here "success" means failure, because failure is the outcome being counted.

---

Q: [Ch07 / Binomial tails] Which complement gives $P(X\ge k)$ for an integer count $X$?
A: $1-P(X\le k-1)$
Extra: Subtracting $P(X\le k)$ would wrongly remove the outcome $X=k$.

---

Q: [Ch07 / Indicators] Why can a count's mean be found by adding indicator probabilities, even when the events are dependent?
A: Expectation is linear, and each indicator's mean is its event's probability.
Extra: Dependence can change the count's spread without changing this sum.

---

Q: [Ch07 / Indicator variance] What must you check before adding the variances of indicators?
A: Independence between the trials.
Extra: Dependence introduces covariance terms. Pairwise zero covariance is also enough for the variances to add.

---

Q: [Ch07 / Binomial spread] A component is used in 100 independent trials, each with failure probability $0.1$. What is the standard deviation of the failure count?
A: $\sqrt{100(0.1)(0.9)}=3$
Extra: The variance is 9. Take the square root after adding across trials.

---

Q: [Ch07 / Expected count] Why is $np$ not a prediction that exactly $np$ successes will occur?
A: It is the long-run average across repetitions, while each run's count varies.
Extra: $np$ may not even be a possible count, such as 2.5 successes.

---

Q: [Ch07 / Independence trap] Why does "every trial has the same $p$" not establish independence?
A: Equal individual chances say nothing about whether one result changes another's chance.
Extra: If all servers succeed together or fail together, each can have the same $p$ while being fully dependent.

---

Q: [Ch07 / Geometric] Why is $P(X=k)=(1-p)^{k-1}p$ with no binomial coefficient?
A: Only one path works: $k-1$ failures followed by the first success.
Extra: The success position is fixed at try $k$.

---

Q: [Ch07 / Binomial vs Geometric] What is fixed in a binomial setting but random in a geometric setting?
A: The number of trials.
Extra: Binomial counts successes in $n$ trials. Geometric counts trials until the first success.

---

Q: [Ch07 / Geometric tail] Why is $P(X>k)=(1-p)^k$?
A: Waiting more than $k$ tries means exactly that the first $k$ tries all failed.
Extra: This uses independent tries with constant $p$.

---

Q: [Ch07 / Memorylessness] Independent tries each succeed with probability $0.2$. After 5 failures, what is the chance of needing more than 3 additional tries?
A: $0.8^3=0.512$
Extra: The remaining wait starts fresh, so the 5 earlier failures do not enter the calculation.

---

Q: [Ch07 / Geometric mean] In $E=1+(1-p)E$, why does $E$ appear again on the right?
A: After a failure, the remaining wait has the same expected length as the original wait.
Extra: One try is always spent, and the restart happens with probability $1-p$. Solving gives $E=1/p$ for $p>0$.

---

Q: [Ch07 / Geometric convention] With $p=0.25$, what is the expected number of failures before the first success?
A: $1/0.25-1=3$
Extra: The expected number of tries is 4 because it includes the successful one.

---

Q: [Ch07 / Retry cap] Why is the number of attempts not geometric when a client gives up after 3?
A: It cannot exceed 3, while a geometric variable can take any positive integer.
Extra: Stopping at attempt 3 includes both success on that attempt and giving up after it fails.

---

Q: [Ch07 / Hidden state] Why can repeated failures lower the chance that the next retry succeeds when an outage may be persistent?
A: The failures are evidence that the server is in the outage state.
Extra: Update the state's probability using its base rate. The attempts are not independent overall.

---

Q: [Ch07 / Poisson limit] In $n$ tiny slots with $p=\lambda/n$, where does $e^{-\lambda}$ come from?
A: It is the limit of $(1-\lambda/n)^n$, the probability that every slot is empty.
Extra: The limit takes $n$ to infinity while holding $np=\lambda$ fixed.

---

Q: [Ch07 / Poisson spread] Why does the Poisson variance match its mean in the tiny-slot limit?
A: In the binomial variance $np(1-p)$, $np$ stays at $\lambda$ while $1-p$ approaches 1.
Extra: The standard deviation is $\sqrt\lambda$, not $\lambda$.

---

Q: [Ch07 / Poisson window] Events follow a Poisson process at a constant 3 per hour. What is the probability of none in 20 minutes?
A: $\lambda=1$, so $P(X=0)=e^{-1}\approx0.368$.
Extra: Rescale $\lambda$ to the window before using the formula.

---

Q: [Ch07 / Poisson boundary] Why can't you scale $\lambda$ by window length alone when the event rate varies through the day?
A: Equal-length windows can have different expected counts depending on when they occur.
Extra: A morning average need not describe the same duration overnight.

---

Q: [Ch07 / Poisson bursts] Why does one failure that triggers several error events undermine a Poisson model of the event count?
A: The events arrive in clumps instead of independently one at a time.
Extra: Clumping typically makes the variance larger than the mean.

---

Q: [Ch07 / Binomial vs Poisson] You have only 5 trials, each with $p=0.4$. Why prefer binomial to Poisson?
A: The trial count is small and $p$ is not small, so the Poisson limit is a poor approximation.
Extra: This assumes independence. Poisson would also allow counts above 5.

---

Q: [Ch07 / Model diagnostics] Across many comparable windows, counts have mean 4 and variance 15. What does this suggest about a simple Poisson model?
A: It is doubtful because the spread is far above the predicted variance of about 4.
Extra: Check for bursts or a changing rate. The diagnostic alone does not identify which caused it.

---

Q: [Ch07 / Shared cause] Why can a randomly varying server load make request failures cluster?
A: It raises or lowers many requests' failure chances together.
Extra: The requests may be independent at a given load but dependent when load is unknown.

---

Q: [Ch07 / Model audit] Why does a close histogram not verify a model's assumptions?
A: Different mechanisms can produce similar-looking distributions.
Extra: Examine how each number is produced, and use time order to look for drift or bursts.

---

Q: [Ch07 / Fit vs truth] Why is $P(\text{fit}\mid\text{model})$ not the probability that the model is true?
A: The reverse probability, $P(\text{model}\mid\text{fit})$, also depends on base rates and how well alternatives explain the fit.
Extra: A model can pass a test without being proven.

---

Q: [Ch07 / Model defense] You propose Poisson for hourly support tickets. What observation would give you a reason to reject it?
A: Repeated ticket bursts after shared incidents, contrary to independent one-at-a-time arrivals.
Extra: A defense states the supporting evidence, the remaining doubts and what would count against the model.
