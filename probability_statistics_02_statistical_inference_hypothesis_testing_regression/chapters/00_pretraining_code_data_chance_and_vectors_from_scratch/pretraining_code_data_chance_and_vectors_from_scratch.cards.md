---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Simulation Loops] In a "count the matches" function, `count = 0` is moved to the first line *inside* the loop. For a non-empty list, what does the function now report?
A: Only whether the **last** item matched (1 if it did, 0 if not).
Extra: The reset on every pass erases the history that the accumulator is meant to keep.

---

Q: [Ch00 / Simulation Loops] A summing function has `return total` indented into the loop body, after the update. What does it return for `[4, 5, 6]`?
A: 4
Extra: `return` exits the whole function, so only the first pass runs.

---

Q: [Ch00 / Simulation Loops] You are summing `[2, 7, 1, 9]`. Using the loop invariant, what must `total` be right after the third pass?
A: 10
Extra: After each pass, the accumulator holds the correct answer for exactly the items visited so far.

---

Q: [Ch00 / Simulation Loops] Why should a loop comparing each Python list item with the previous one start at index 1?
A: Index 0 has no previous item.
Extra: Starting at 0 reads index `-1`, which silently gives the last item instead of raising an error.

---

Q: [Ch00 / Simulation Loops] A function prints its total but has no `return`. What is in `x` after `x = f([1, 2])`?
A: `None`
Extra: `print` shows a value to you, while `return` hands it back to the calling code.

---

Q: [Ch00 / Replayable Randomness] Two runs with the same seed, code and Python version give the identical estimate. What does the match establish, and does it establish accuracy?
A: It establishes repeatability, not accuracy.
Extra: Replaying the same draws also replays the same chance error.

---

Q: [Ch00 / Replayable Randomness] A simulation encodes the wrong rules. What does running far more trials do?
A: It tends to settle more steadily on the **wrong** answer.
Extra: More trials reduce chance wobble, not errors in the model.

---

Q: [Ch00 / Replayable Randomness] A 10,000-trial run lands farther from the true chance than a 100-trial run. Does this by itself prove a bug?
A: No.
Extra: More trials make large misses less likely but do not guarantee that every longer run is closer.

---

Q: [Ch00 / Center] In the list 1, 2, 10, you change the 2 to 9. Which moves more, the mean or the median?
A: The median (up 7, while the mean rises only $7/3$).
Extra: A large gap near the middle can make the median more sensitive to a particular change.

---

Q: [Ch00 / Center] Why can one value moved ever farther out drag the mean without limit, but not the median?
A: The mean uses the value's size in the total, while the median depends on what sits in the middle of the sorted order.
Extra: This contrast is about moving one value in a list of at least three.

---

Q: [Ch00 / Summation] You code $\sum_{i=1}^{4} i^2$ as a loop over `range(1, stop)`. What must `stop` be?
A: 5
Extra: The top number of Σ is included, but the stop value of `range` is excluded.

---

Q: [Ch00 / Center] What is the median of the list `[9, 2, 7, 4]`?
A: 5.5
Extra: Sort first, then average the two middle values because the count is even.

---

Q: [Ch00 / Spread] Why can't the average raw deviation from the mean measure spread?
A: Positive and negative deviations cancel, so it is always 0.
Extra: Squaring each deviation before averaging prevents the cancellation.

---

Q: [Ch00 / Spread] Every value in a dataset is multiplied by $-3$. By what factor does the SD change?
A: 3
Extra: Variance is multiplied by $(-3)^2 = 9$, and SD is its non-negative square root.

---

Q: [Ch00 / Spread] Why does adding the same constant to every value leave the SD unchanged?
A: The mean shifts by the same constant, so every deviation stays the same.
Extra: Spread measures distances from the center, not where the center is.

---

Q: [Ch00 / Spread] Two tools report slightly different SDs for the same data. What convention should you check first?
A: Whether each divides by $n$ or by $n - 1$.
Extra: Dividing by $n - 1$ gives the larger result unless all values are equal.

---

Q: [Ch00 / Spread] Lists 4, 5, 6 and 1, 5, 9 share a mean and median. How many times larger is the SD of the second?
A: 4 times
Extra: Every deviation from 5 is four times as large.

---

Q: [Ch00 / Histograms] Bin A has width 10 and holds 30% of values. Bin B has width 5 and holds 20%. Which is more densely packed?
A: Bin B
Extra: Density is share ÷ width: $0.04$ for B versus $0.03$ for A.

---

Q: [Ch00 / Histograms] A bar in a density histogram has height 0.1 and width 4. What share of the values does it contain?
A: 40%
Extra: With density heights, share is area (height × width), not height.

---

Q: [Ch00 / Quantiles] Using the round-up rule, which position in 25 sorted values gives the 90th percentile?
A: The 23rd
Extra: $90 \times 25 / 100 = 22.5$, which rounds up to 23; other software may use a different percentile rule.

---

Q: [Ch00 / Quantiles] How does "the 95th percentile" differ from "95% of the maximum"?
A: The percentile is found by position in the sorted data; the other is a fraction of the largest value's size.
Extra: One extreme maximum can change "95% of the maximum" greatly while leaving the 95th percentile alone.

---

Q: [Ch00 / Conditioning] Among 60 music students, 15 also play chess. There are 30 chess players in all. What is $P(\text{music} \mid \text{chess})$?
A: $15/30 = 1/2$
Extra: The group after the bar sets the denominator; $P(\text{chess} \mid \text{music})$ is $15/60$.

---

Q: [Ch00 / Independence] Events $A$ and $B$ cannot both happen, and each has positive probability. Why are they dependent?
A: Learning that $B$ happened drops the probability of $A$ to 0.
Extra: Independence requires $P(A \mid B) = P(A)$, which is positive here.

---

Q: [Ch00 / Conditioning] Of 1,000 people, 10 have a condition and 9 of them test positive. Of the other 990, 50 test positive. What is $P(\text{condition} \mid \text{positive})$?
A: $9/59$, about 15%
Extra: When a condition is rare, false alarms can outnumber true ones.

---

Q: [Ch00 / Expectation] A fair die has expected value 3.5. Why is it no contradiction that 3.5 can never be rolled?
A: Expected value is a probability-weighted balance point, not a predicted outcome.
Extra: It need not be likely or even possible.

---

Q: [Ch00 / Binomial] You draw 5 cards without replacement and count hearts. Why is the count not binomial?
A: Each draw changes the chances for later draws, so the draws are not independent.
Extra: Binomial also requires a fixed $n$, two results per trial and constant $p$.

---

Q: [Ch00 / Binomial] In $P(\text{exactly 2 successes in 3 trials}) = 3p^2(1-p)$, why is there a factor of 3?
A: There are three possible positions for the single failure, giving three separate orderings.
Extra: Independence gives each ordering the same probability, $p^2(1-p)$.

---

Q: [Ch00 / Rare Results] You flip each of 1,000 fair coins 10 times and find one that gave all heads. Why is that unsurprising?
A: With $1000$ searches at chance $1/1024$ each, about one such coin is expected.
Extra: Judge a rare find against how many places you looked.

---

Q: [Ch00 / Rare Results] A result has probability 0.01 under a model. Why can't you say the model has a 1% chance of being true?
A: 0.01 is the chance of the result given the model, not of the model given the result.
Extra: This is the same direction swap as confusing $P(A \mid B)$ with $P(B \mid A)$.

---

Q: [Ch00 / Logarithms] Two long products of probabilities both round to `0.0`. Why can comparing their log sums still work?
A: Logs turn products into manageable sums and, for a base above 1, keep the order.
Extra: Take the log of each factor and add; taking the log after the product has become zero is too late.

---

Q: [Ch00 / Logarithms] Which has a general splitting rule for positive $a$ and $b$: $\log(ab)$ or $\log(a+b)$?
A: $\log(ab) = \log a + \log b$
Extra: Logs convert multiplication into addition; they do not split an existing sum.

---

Q: [Ch00 / Logarithms] $\log_{10} x$ exceeds $\log_{10} y$ by 2. How are $x$ and $y$ related?
A: $x = 100y$
Extra: A difference between logs describes a ratio, not a difference, between the original numbers.

---

Q: [Ch00 / Lines] In $y = 3 + 200x$, $x$ is in metres. What is the slope if $x$ is recorded in centimetres?
A: 2
Extra: The relationship is unchanged; only the size of one unit of $x$ changed.

---

Q: [Ch00 / Dot Product] For nonzero vectors, why does $u \cdot v = 0$ mean they are at right angles?
A: Then $\lVert u - v\rVert^2 = \lVert u\rVert^2 + \lVert v\rVert^2$, which is the Pythagorean condition.
Extra: In general the right side also has the term $-2\,u \cdot v$.

---

Q: [Ch00 / Dot Product] Code gives a dot product of `1e-17` for two vectors built from rounded decimals. How should you test for a right angle?
A: Check whether it is within a small tolerance of 0, not exactly equal to 0.
Extra: Rounding error can leave a tiny nonzero value; choose the tolerance to suit the size of the numbers.

---

Q: [Ch00 / Projection] If the residual still has a nonzero dot product with $a$, why is $t\,a$ not the closest multiple?
A: Sliding a little along $a$ in the right direction would shorten the residual.
Extra: At the closest point, $r \cdot a = 0$.

---

Q: [Ch00 / Projection] What multiple $t$ of $a = (1, 1)$ is closest to $b = (3, 4)$?
A: $t = 7/2$
Extra: $t = (b \cdot a)/(a \cdot a)$, which requires a nonzero $a$.

---

Q: [Ch00 / Projection] When is the projection coefficient $t$ negative, for nonzero $a$?
A: When $b \cdot a < 0$, so the closest point lies opposite to the direction of $a$.
Extra: $t$ is not restricted to the range 0 to 1.

---

Q: [Ch00 / Projection] On the line of multiples of $(1, 1)$, is the closest point to $(0, 2)$ the one straight below it, $(0, 0)$?
A: No, it is $(1, 1)$.
Extra: "Closest" means the residual is perpendicular to the line, not vertical on the page.
