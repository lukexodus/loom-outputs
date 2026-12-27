---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Proportions] A town has 200 flooded households and 50 uninsured ones, and 40 households are both. What proportion of **flooded** households were uninsured?

A: $40 / 200 = 20\%$.

Extra: "Among flooded" makes the flooded group the whole. Using 50 would answer how many of the uninsured flooded.

---

Q: [Ch0 / Proportions] Branch A and Branch B each have 30 failed loans. Why can their failure rates still differ widely?

A: A rate depends on the whole: 30 of 200 is 15%, but 30 of 1,000 is 3%.

Extra: Always ask "out of how many?" before comparing counts.

---

Q: [Ch0 / Proportions] 12 defective units are 3% of a batch. How large is the batch?

A: $12 / 0.03 = 400$ units.

Extra: The part divided by the proportion recovers the whole.

---

Q: [Ch0 / Natural frequencies] A risk is 0.0004. How do you state it as a count of at least one whole case?

A: 4 out of 10,000.

Extra: Out of 1,000 it would be 0.4 of a case, so enlarge the named group.

---

Q: [Ch0 / Natural frequencies] A test failed 2 of 8 units. A memo says "250 out of every 1,000 fail." What has the restatement hidden?

A: That only 8 units were tested.

Extra: Rescaling adds no evidence, so report the real count too.

---

Q: [Ch0 / Multipliers] A value of 100 falls 40%, then rises 40%. Why does it not return to 100?

A: The rise acts on the smaller base of 60, so it ends at 84.

Extra: Each percentage change applies to the latest result.

---

Q: [Ch0 / Recovery] A portfolio loses 60%. What gain restores it?

A: 150%, because the repair factor is $1 / (1 - 0.6) = 2.5$.

Extra: A factor of 2.5 means a 150% gain, not a 250% gain.

---

Q: [Ch0 / Recovery] Why does a 90% loss require a 900% gain to recover?

A: Only 10 of every 100 remain, and the missing 90 is nine times that remainder.

Extra: The required gain rises steeply as the remaining base shrinks.

---

Q: [Ch0 / Fixed vs proportional change] Stock of 200 units falls for 3 years. When do you use $200 \times 0.9^3$ instead of $200 - 3 \times 20$?

A: When each year removes 10% of what is **currently** there, not a fixed 20 units.

Extra: The results are 145.8 and 140.

---

Q: [Ch0 / Order of factors] You start at 100 and must quit if you fall below 60. Why does the order of $\times 0.5$ and $\times 2$ matter?

A: Halving first drops you to 50 and forces you out. Doubling first never takes you below 100.

Extra: Order leaves a pure product unchanged, but not the path.

---

Q: [Ch0 / Per-step factor] A value grows from 100 to 144 in two years. What is the per-year factor?

A: $\sqrt{144/100} = 1.2$.

Extra: It reproduces the end value but does not show what happened in each year.

---

Q: [Ch0 / Compounding with cash flows] Start with 100, gain 10%, add 50, then gain 10%. Why is $100 \times 1.1 \times 1.1 + 50$ wrong?

A: The added 50 also earns the second gain: $(110 + 50) \times 1.1 = 176$.

Extra: Apply each deposit or withdrawal at the step where it happens.

---

Q: [Ch0 / Ruin] A sequence of multipliers contains one factor of 0. Can later large gains repair it?

A: No. Every later product remains 0.

Extra: This assumes nothing new is added from outside.

---

Q: [Ch0 / Mean vs median] Losses are 1, 2, 3, 4 and 90. If 90 becomes 990, what happens to the mean and median?

A: The mean rises from 20 to 200, while the median stays 3.

Extra: The mean uses every value's size. The median depends on the middle position.

---

Q: [Ch0 / Mean] One value sits 100 above all the others, which are equal. Why does it move the mean less in a group of 50 than in a group of 5?

A: The extra 100 is shared across more values: it adds 2 instead of 20.

Extra: The mean is still affected, and a large enough gap can dominate even a big group.

---

Q: [Ch0 / Median and ruin] Nine outcomes are +10 and one is −500. Why is "the median outcome is +10" unsafe reassurance?

A: The median hides the size of the large loss. The mean is −41.

Extra: Report the most extreme value beside any average.

---

Q: [Ch0 / Weighted mean] 90% of claims average 2,000 and 10% average 52,000. What is the overall mean claim?

A: $0.9 \times 2{,}000 + 0.1 \times 52{,}000 = 7{,}000$.

Extra: Averaging 2,000 and 52,000 equally would wrongly treat both groups as the same size.

---

Q: [Ch0 / Typical value] In $0, 0, 0, 100, 100, 100$, the mean and median agree. Does that make 50 a typical value?

A: No. Nobody is at or near 50.

Extra: Agreement between averages does not describe the shape of the data.

---

Q: [Ch0 / Loops] What does this print, and what is the bug if 3 years of 10% growth were intended?

```python
for year in range(1, 4):
    value = 100
    value = value * 1.1
print(value)
```

A: About 110. The starting value is reset on every turn.

Extra: Set `value = 100` once, before the loop.

---

Q: [Ch0 / Variables] Inside a growth loop, the line is `value * 1.1`. Why does `value` never change?

A: The result is calculated but not stored. Use `value = value * 1.1`.

Extra: `=` stores the result of the right side under the name on the left.

---

Q: [Ch0 / Loop bounds] You need turns for years 1 through 5. Why is `range(1, 5)` wrong?

A: It stops before 5, giving only 4 turns. Use `range(1, 6)`.

Extra: In general, turns 1 through $n$ need `range(1, n + 1)`.

---

Q: [Ch0 / Average yearly change] A memo reports a 0% average yearly change after +50% and −50%. Why can't you conclude the value is unchanged?

A: The factors compound to $1.5 \times 0.5 = 0.75$, a 25% loss.

Extra: Compound the actual sequence before believing an end value.

---

Q: [Ch0 / Simulating chance] Why can ten flips of a coin weighted 0.7 toward heads give something other than 7 heads?

A: Each flip is a fresh random draw. The weight does not set a quota.

Extra: One run's proportion is an estimate, while 0.7 is the input.

---

Q: [Ch0 / Simulating chance] A loop is meant to flip many times, but `draw = random.random()` sits above the loop. What goes wrong?

A: One draw is reused, so every flip has the same result.

Extra: Each try needs its own fresh draw inside the loop.

---

Q: [Ch0 / Simulation limits] An event never appears in 20 simulated tries. Does this show it is impossible?

A: No. A short run can easily miss an event with a small but nonzero chance.

Extra: Report "0 out of 20 tries", not "never happens".

---

Q: [Ch0 / Weight vs estimate] You code a weight of 0.7, run a million flips and get close to 0.7. Has this shown the real-world chance is 0.7?

A: No. It shows how your program behaves with the weight you chose.

Extra: Support for the weight must come from outside the simulation.

---

Q: [Ch0 / Functions] A function computes a run's final value but has no `return`. Why is the list of its results useless?

A: Each call hands back `None` instead of the final value.

Extra: Printing a value displays it, while `return` passes it back for later use.

---

Q: [Ch0 / Mean vs median over runs] From 100, each of two rounds multiplies by 1.5 or 0.6 with equal chance. Why is the mean end value above 100 while the median is below it?

A: The outcomes are 225, 90, 90 and 36. The single large result lifts the mean to 110.25, while the median is 90.

Extra: A rising average across runs need not mean the typical run gained.

---

Q: [Ch0 / Extremes] The lowest result in 100 runs is 40. Why is 40 not a guaranteed floor?

A: It is only the lowest **seen**. Rarer, worse results may not have occurred in those runs.

Extra: With few runs, extremes are especially easy to miss.

---

Q: [Ch0 / Histograms] A histogram of 10,000 runs shows no severe losses. What must you ask before trusting that for a real decision?

A: What rules produced the runs, and do they match the world?

Extra: More runs cannot supply a risk that the coded rules leave out.
