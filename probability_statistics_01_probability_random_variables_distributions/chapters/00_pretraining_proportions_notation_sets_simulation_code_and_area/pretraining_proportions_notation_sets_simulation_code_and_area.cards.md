---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Proportions: combining groups] Server A fails 30 of 1,000 requests and server B fails 10 of 100. What is the overall failure percentage?

A: $40 / 1100 \approx 3.6\%$

Extra: Averaging $3\%$ and $10\%$ gives $6.5\%$, which wrongly gives both groups equal weight despite their different sizes.

---

Q: [Ch00 / Proportions: reference whole] Server A fails 30 of 1,000 requests and server B fails 10 of 100. What percentage of **all failures** came from A?

A: $30 / 40 = 75\%$

Extra: A's failure rate is only $3\%$ because that question uses A's requests as the whole, not all failures.

---

Q: [Ch00 / Proportions: boundary] Why is `failed ÷ ok` not the proportion of requests that failed?

A: The failed requests are not inside the "ok" group, so the division compares two groups.

Extra: For the failed proportion, divide by all requests in the reference whole.

---

Q: [Ch00 / Proportions: small whole] Why should "$50\%$ of requests failed" be reported with counts when it means 1 of 2?

A: The arithmetic is right, but two requests are weak evidence about future requests.

Extra: The counts show how little data supports the percentage.

---

Q: [Ch00 / Fraction of a fraction] In a service, $40\%$ of users are on mobile, and $5\%$ **of those** crashed. What percentage of all users are mobile users who crashed?

A: $0.40 \times 0.05 = 0.02 = 2\%$

Extra: With 1,000 users, 400 are mobile and 20 of those 400 crashed.

---

Q: [Ch00 / Fraction of a fraction: direction] There are 400 mobile users, 50 crashed users and 20 who are both. What percentage of **crashed users** are on mobile?

A: $20 / 50 = 40\%$

Extra: The percentage of mobile users who crashed is $20 / 400 = 5\%$, because the whole is different.

---

Q: [Ch00 / Fraction of a fraction: invariant] Why can the share of all users with traits A and B never exceed the share with trait A?

A: Everyone with both traits is already inside group A.

Extra: In multiplication terms, you take a fraction from 0 to 1 of A's share.

---

Q: [Ch00 / Fraction of a fraction: subgroup rates] $40\%$ of users are on mobile and the overall crash rate is $3\%$. Why is $0.40 \times 0.03$ not yet justified as the share who are mobile and crashed?

A: There is no evidence that the overall $3\%$ rate applies to mobile users.

Extra: A subgroup can have a different rate from everyone combined.

---

Q: [Ch00 / Counting: repeats allowed] How many 4-digit codes can be made from the digits 0–9 when repeats and a leading 0 are allowed?

A: $10^4 = 10{,}000$

Extra: Every position has the same 10 choices, so the choices form a power.

---

Q: [Ch00 / Counting: factorial] In how many orders can 5 different tasks be run, each exactly once?

A: $5! = 120$

Extra: The choices fall from 5 to 1 because a used task cannot be chosen again.

---

Q: [Ch00 / Counting: neither power nor full factorial] How many ways can 1st, 2nd and 3rd place be awarded among 10 people, with no ties and one place each?

A: $10 \times 9 \times 8 = 720$

Extra: Choices shrink, so it is not $10^3$, and not everyone is ordered, so it is not $10!$.

---

Q: [Ch00 / Factorials: cancelling] What is $\dfrac{6!}{4!}$?

A: $6 \times 5 = 30$

Extra: Unroll the factorials before cancelling. It is not $(6/4)!$.

---

Q: [Ch00 / Square roots] What is $\sqrt{3^2 + 4^2}$?

A: $5$

Extra: Evaluate everything under the root first. Taking separate roots would wrongly give $7$.

---

Q: [Ch00 / Notation: inequalities] When can "more than 3" safely be rewritten as "at least 4"?

A: Only when the values must be whole numbers.

Extra: A value of $3.5$ is more than 3 but is not at least 4.

---

Q: [Ch00 / Notation: Σ to code] Which Python `range` visits the indices of $\sum_{x=2}^{5} f(x)$?

A: `range(2, 6)`

Extra: $\Sigma$ includes its top value, while `range` excludes its stop.

---

Q: [Ch00 / Notation: term count] How many terms are in $\sum_{x=4}^{9} f(x)$?

A: $9 - 4 + 1 = 6$

Extra: The $+1$ counts both endpoints. This rule applies when the top is at least the bottom.

---

Q: [Ch00 / Notation: parentheses] Why does $\sum_{x=1}^{3} (x+1)$ differ from $\left(\sum_{x=1}^{3} x\right) + 1$?

A: The first adds 1 in every term (total 9), while the second adds 1 once (total 7).

Extra: Parentheses determine what belongs inside the repeated term.

---

Q: [Ch00 / Sets: union size] $|A| = 12$, $|B| = 9$ and $|A \cap B| = 4$. What is $|A \cup B|$?

A: $12 + 9 - 4 = 17$

Extra: The overlap is counted in both sizes, so subtract it once.

---

Q: [Ch00 / Sets: OR] A user is both on mobile and premium. Is this user in $\text{Mobile} \cup \text{Premium}$?

A: Yes, and the user is counted once.

Extra: Set OR means "at least one", so it includes both.

---

Q: [Ch00 / Sets: NOT] Why is "NOT premium" undefined until a universe is declared?

A: NOT means everything else **in the universe** that is outside the set.

Extra: "All users" and "all active users" can give different complements.

---

Q: [Ch00 / Trial loop: draw placement] A simulation returns only exactly `0.0` or `1.0` across runs, though the event is uncertain. What should you suspect first?

A: The random draw is outside the loop.

Extra: One value gets tested on every pass, so every pass succeeds or every pass fails.

---

Q: [Ch00 / Trial loop: counter reset] Why does resetting `hits = 0` inside the loop make the final proportion tiny or zero?

A: Each pass erases earlier hits, so `hits` ends as only 0 or 1.

Extra: Initialize the counter once, before the loop.

---

Q: [Ch00 / Trial loop: division operator] `hits = 480` and `trials = 1000`. Why does `hits // trials` fail to give the proportion?

A: `//` is floor division, so it returns `0`.

Extra: Use `/` to keep the fraction, $0.48$.

---

Q: [Ch00 / Trial loop: divisor] A loop runs 1,000 passes, but `hits` is divided by 100. How is the result distorted?

A: It is 10 times too large and can exceed 1.

Extra: The divisor must equal the number of passes.

---

Q: [Ch00 / Trial functions: return] A trial function calls `print("heads")` but has no `return`. What does `result = trial()` store?

A: `None`

Extra: Printing displays a value, while returning gives it to the caller for tallying.

---

Q: [Ch00 / Tallies: invariant] After 1,000 trials, the result counts add to only 940. What does this reveal?

A: The tallying is wrong: 60 trials are missing from the counts.

Extra: Each trial must add exactly 1 to exactly one counter.

---

Q: [Ch00 / Seeds: placement] Why does calling `random.seed(7)` inside every loop pass break a simulation that draws once per pass?

A: It restarts the random sequence each time, so every pass gets the same draw.

Extra: Seed once, before any draws.

---

Q: [Ch00 / Seeds: repeatability vs accuracy] A seeded simulation prints the same estimate every run. Why does this not show that the estimate is accurate?

A: A seed repeats the same draws, including any sampling error or code bug.

Extra: Repeatability helps debugging and checking.

---

Q: [Ch00 / Simulation: chance variation] A fair-coin simulation gives 517 heads and 483 tails. Why is unequal counts alone not evidence of a bug?

A: No preference between outcomes does not guarantee equal counts.

Extra: Random trials vary, so judge the size of the gap relative to the number of trials.

---

Q: [Ch00 / Histograms: height] A bin from 10 to 30 holds a proportion of $0.4$. What is its density height?

A: $0.4 / (30 - 10) = 0.02$

Extra: Area represents proportion, so height is proportion divided by width.

---

Q: [Ch00 / Histograms: area vs height] Bin A has width 1 and height $0.3$. Bin B has width 5 and height $0.1$. Which holds the larger share?

A: B, with area $0.5$ compared with A's $0.3$.

Extra: The tallest bar need not have the largest area.

---

Q: [Ch00 / Histograms: height above 1] How can a bin of width $0.2$ holding a proportion of $0.6$ have height 3 without being wrong?

A: Its area is $0.2 \times 3 = 0.6$.

Extra: A bin's area cannot exceed 1, but its height can.

---

Q: [Ch00 / Area: triangle] A triangular density shape has base 4. What peak height gives it a total area of 1?

A: $0.5$

Extra: $\tfrac{1}{2} \times 4 \times h = 1$.

---

Q: [Ch00 / Claims: examples vs argument] Why does $4 + 6 = 10$ not prove that any two even numbers have an even sum, while $2a + 2b = 2(a+b)$ does, for whole numbers $a$ and $b$?

A: The first checks one case, while the second covers every allowed pair.

Extra: A supporting example is not a general argument.

---

Q: [Ch00 / Claims: repeated passes] A formula gives primes for the first 40 inputs tried, then fails at $n = 40$. What had those 40 passes established?

A: Only that the formula worked for those 40 inputs.

Extra: One allowed failure refutes an "always" claim, however many cases passed before it.

---

Q: [Ch00 / Counterexamples: assumptions] The claim is "For every $x > 0$, $x^2 > 0$." Why is $x = 0$ not a counterexample?

A: It does not satisfy the assumption $x > 0$.

Extra: A counterexample meets every assumption and breaks the conclusion.

---

Q: [Ch00 / Claims: "usually" vs "always"] Why does one failed request refute "requests always succeed" but not "requests usually succeed"?

A: "Always" permits no failures, while "usually" depends on the share of successes.

Extra: To assess "usually", define the cases and examine how many satisfy the claim.

---

Q: [Ch00 / Claims: changed assumptions] A claim about all whole numbers fails at 0, so you restrict it to positive whole numbers. Is it now proved?

A: No. It is a new claim that needs its own argument.

Extra: Removing a known counterexample does not rule out others.

---

Q: [Ch00 / Reference wholes: illness test] $1\%$ of people are ill. A test flags $90\%$ of ill people and $10\%$ of healthy people. What share of flagged people are ill?

A: $9 / 108 \approx 8.3\%$

Extra: Per 1,000 people, there are 9 true flags and 99 false flags.

---

Q: [Ch00 / Reference wholes: how common the illness is] With the same test behaviour, why are fewer flags correct when an illness is rarer?

A: There are fewer ill people to produce true flags and more healthy people to produce false flags.

Extra: The share of ill people who are flagged can stay fixed while the share of flagged people who are ill changes.
