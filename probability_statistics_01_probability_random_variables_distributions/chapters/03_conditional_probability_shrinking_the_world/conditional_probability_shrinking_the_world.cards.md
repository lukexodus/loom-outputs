---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch03]
status: draft
---

Q: [Conditional Probability / Filter, Then Recount] Why does $P(A \mid B)$ divide by $P(B)$?
A: Only the outcomes in $B$ survive, with total weight $P(B)$. Dividing rescales that smaller world to total 1.
Extra: The numerator is $P(A \text{ and } B)$ because the part of $A$ outside $B$ has been crossed out.

---

Q: [Conditional Probability / "And" vs "Given"] $P(A \text{ and } B)$ and $P(A \mid B)$ both involve the overlap. What makes them different?
A: The reference whole. "And" measures the overlap out of everything, while "given $B$" measures it out of $B$ only.
Extra: Say "out of the ___ where $B$ is true, ___ also have $A$."

---

Q: [Conditional Probability / Two-Way Table] Of 200 commuters, 50 cycle, and 10 of those cyclists were late. What is $P(\text{late} \mid \text{cycles})$?
A: $10/50 = 0.2$
Extra: The condition picks the cyclist group, so its total of 50 replaces 200 as the denominator.

---

Q: [Conditional Probability / Meaning of "Given"] A wet pavement raises the probability that it rained. Why does $P(\text{rain} \mid \text{wet})$ not show that wetness causes rain?
A: Conditioning only selects which cases are counted. It says nothing about which event produced the other.
Extra: Information can run from effect back to cause.

---

Q: [Conditional Probability / Boundary] A fair die is rolled and you learn the result is at most 4. Does the probability of an even number change?
A: No. It was $3/6$ and is now $2/4$, both $1/2$.
Extra: Shrinking the world can raise, lower or preserve a probability.

---

Q: [Conditional Probability / Boundary] Why does the ratio definition of $P(A \mid B)$ require $P(B) > 0$?
A: With $P(B) = 0$, the ratio would divide by zero, so this definition gives no value.
Extra: There is no surviving weight to rescale to 1.

---

Q: [Conditional Probability / Simulation] Two conditional estimates come from runs of 10,000 trials. One condition survives in 25 trials and the other in 4,000. Which estimate is less reliable, and why?
A: The one with 25, because a conditional estimate uses only the surviving trials.
Extra: A large total run can still leave a tiny sample after filtering.

---

Q: [Inversion Trap / Why They Differ] $P(A \mid B)$ and $P(B \mid A)$ share a numerator. What can make them unequal?
A: Their denominators: one is $P(B)$ and the other is $P(A)$.
Extra: With both denominators positive, the two are equal only if $P(A) = P(B)$ or the overlap has probability zero.

---

Q: [Inversion Trap / Spam] An inbox has 100 spam emails, of which 90 say *free*, and 900 other emails, of which 90 say *free*. What is $P(\text{spam} \mid \text{free})$?
A: $90/(90+90) = 0.5$
Extra: $P(\text{free} \mid \text{spam}) = 0.9$, but that is out of spam rather than out of *free* emails.

---

Q: [Inversion Trap / Changing the Mix] Spam becomes rarer, while the rate of *free* within spam and within non-spam stays the same (both above zero). What happens to $P(\text{spam} \mid \text{free})$?
A: It falls, because spam now makes up a smaller part of the *free* emails.
Extra: $P(\text{free} \mid \text{spam})$ stays fixed because it never looks outside spam.

---

Q: [Inversion Trap / Base Rates] Module X contains 60% of all bugs. Why is that not enough to call X the buggiest code?
A: X may also hold most of the code. You need bugs per unit of code, compared across modules.
Extra: $P(\text{in X} \mid \text{bug})$ is a share of bugs, not the bug rate inside X.

---

Q: [Probability Trees / Why Multiply] Why do you multiply the probabilities along one path of a tree?
A: Each later branch is a fraction of the cases that already reached that fork, so you take a fraction of a fraction.
Extra: $P(A \text{ and } B) = P(A)\,P(B \mid A)$, when $P(A) > 0$.

---

Q: [Probability Trees / Multiply vs Add] In a tree, when do you add probabilities instead of multiplying them?
A: Add across different complete paths that each satisfy the event. Multiply stages within one path.
Extra: Complete paths are mutually exclusive, so their probabilities add without double-counting.

---

Q: [Probability Trees / Without Replacement] A bag has 3 red and 2 blue balls. You draw two without replacement. What is $P(\text{both red})$?
A: $\frac{3}{5} \times \frac{2}{4} = \frac{3}{10}$
Extra: The second label changes because one red ball is already gone.

---

Q: [Probability Trees / Either Order] A bag has 3 red and 2 blue balls. You draw two without replacement. What is $P(\text{exactly one red})$?
A: $\frac{3}{5} \times \frac{2}{4} + \frac{2}{5} \times \frac{3}{4} = \frac{3}{5}$
Extra: Red-then-blue and blue-then-red are separate leaves, so count both.

---

Q: [Probability Trees / Branch vs Joint] On a second-stage branch, what is the difference between its label and the probability of reaching its leaf?
A: The label is conditional on having reached that fork. The leaf probability also includes the chance of getting there.
Extra: Branches leaving one fork total 1, while all the leaves of the whole tree also total 1.

---

Q: [Total Probability / Weighted Average] Machine A makes 80% of parts with a 1% defect rate. Machine B makes 20% with a 6% defect rate. What is the overall defect rate?
A: $0.8(0.01) + 0.2(0.06) = 0.02$, or 2%.
Extra: A plain average gives 3.5%, which wrongly treats the machines as equal producers.

---

Q: [Total Probability / Mix Shift] How can an overall failure rate rise when no group's failure rate has changed?
A: The mix shifts toward groups with higher failure rates.
Extra: The overall rate depends on both the group rates and the group shares.

---

Q: [Total Probability / Sanity Check] Two groups that cover everyone have pass rates of 40% and 70%. Why must an overall pass rate of 75% be wrong?
A: A weighted average cannot lie outside the range of the group rates.
Extra: With nonnegative shares totalling 1, the result must be from 40% to 70%.

---

Q: [Total Probability / Partition Boundary] On a fair die, "even" and "at most 3" each have probability $1/2$. Why can't they serve as the groups in total probability?
A: They are not a partition: 2 is in both and 5 is in neither.
Extra: Shares adding to 1 does not rule out overlaps and gaps.
