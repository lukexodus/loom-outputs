---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Complement] Why is $P(\text{not } A) = 1 - P(A)$?
A: Every outcome is either in $A$ or outside it, never both, so the two probabilities make up the whole, which is 1.
Extra: The argument needs both "no overlap" and "no gap".

---

Q: [Ch2 / Addition rule] Why is $P(A \text{ and } B)$ subtracted when finding $P(A \text{ or } B)$?
A: $P(A) + P(B)$ counts each shared outcome twice, so one copy must be removed.
Extra: With mutually exclusive events there is no shared outcome, so the subtracted term is 0.

---

Q: [Ch2 / Addition rule] On a fair 12-sided die (faces 1–12), what is $P(\text{even or greater than } 8)$?
A: $\frac{6}{12} + \frac{4}{12} - \frac{2}{12} = \frac{2}{3}$
Extra: Faces 10 and 12 belong to both events, so they must be counted only once.

---

Q: [Ch2 / Inclusive vs exclusive OR] How does the formula for "exactly one of $A$ or $B$" differ from the one for "$A$ or $B$"?
A: It removes both copies of the overlap: $P(A) + P(B) - 2P(A \text{ and } B)$.
Extra: The probability "or" is inclusive, so it keeps one copy of the outcomes where both happen.

---

Q: [Ch2 / Complement vs mutually exclusive] On a fair 12-sided die (faces 1–12), why are "less than 3" and "greater than 9" not complements?
A: They do not overlap, but they leave faces 3 through 9 uncovered.
Extra: Complements are mutually exclusive and also cover every outcome.

---

Q: [Ch2 / Complement in use] How would you find the probability of at least one six in three rolls of a fair six-sided die?
A: Subtract the probability of no six from 1: $1 - \left(\frac{5}{6}\right)^3 = \frac{91}{216}$.
Extra: "None" is one simple case to count ($5^3$ of $6^3$ equally likely sequences), while "at least one" spans several overlapping cases.

---

Q: [Ch2 / Three events] For three overlapping events, why is it not enough to add the three probabilities and subtract the three pairwise overlaps?
A: An outcome in all three is added three times and subtracted three times, so it ends up not counted.
Extra: Add the triple overlap back once, or draw the regions and count each exactly once.

---

Q: [Ch2 / Axioms] How do the axioms force $P(A) \le 1$?
A: $A$ and "not $A$" are disjoint and make up $S$, so $P(A) + P(\text{not } A) = 1$, and $P(\text{not } A)$ cannot be negative.
Extra: The upper limit is derived, so it does not need to be its own axiom.

---

Q: [Ch2 / Axioms] The additivity axiom covers only disjoint events. How can it be used on overlapping $A$ and $B$?
A: Cut "$A$ or $B$" into two disjoint pieces: $A$, and the part of $B$ outside $A$.
Extra: That second piece has probability $P(B) - P(A \text{ and } B)$, which gives the general addition rule.

---

Q: [Ch2 / Totals] When must a list of event probabilities total exactly 1?
A: When the events have no overlaps and no gaps.
Extra: Overlaps can push the total above 1, and gaps can leave it below 1.

---

Q: [Ch2 / Legality check] A model gives three disjoint outcomes, covering everything, the weights $0.6$, $0.6$, $-0.2$. They total 1, so why is the model illegal?
A: One weight is negative, which breaks $P(A) \ge 0$.
Extra: A correct total is necessary but not sufficient.

---

Q: [Ch2 / Legal vs accurate] Two different probability tables for the same die both satisfy the axioms. What decides which describes the die better?
A: Evidence about the real die, such as its construction or observed rolls.
Extra: The axioms test consistency only and do not supply the numbers.

---

Q: [Ch2 / Unequal outcomes] A loaded four-sided die has weights $0.4, 0.3, 0.2, 0.1$ on faces 1–4. What is $P(\text{even})$?
A: $0.3 + 0.1 = 0.4$
Extra: Add the weights of the outcomes in the event; counting faces (2 of 4) works only with equal weights.

---

Q: [Ch2 / Model building] Why is a list of three possible results not enough reason to give each one probability $\frac{1}{3}$?
A: Naming the outcomes says nothing about how likely each is; equal weights need their own justification, such as a relevant symmetry.
Extra: Unequal weights are just as legal if they are non-negative and total 1.

---

Q: [Ch2 / Predicted vs observed] An event has model probability $0.4$. In 500 trials it happens 212 times. Which number is the predicted count, and where does it come from?
A: 200, from trials × event probability $(500 \times 0.4)$.
Extra: 212 is the observed count, which records what happened and can differ from the prediction by chance.

---

Q: [Ch2 / Testing a model] Why does getting 56 heads in 100 tosses not by itself refute a fair-coin model?
A: Counts wobble by chance, and 56 is within the ordinary range around 50 for 100 independent fair tosses.
Extra: Judge a gap against the model's chance band, not against zero.

---

Q: [Ch2 / Number of trials] Why can 56% heads be consistent with a fair coin in 100 tosses but strong evidence against it in 10,000?
A: The chance band, measured as a share of tosses, narrows as trials increase.
Extra: The band measured in counts still widens, only more slowly than the number of tosses.

---

Q: [Ch2 / Consistent vs proven] An observed count falls inside the model's chance band. What may you conclude?
A: The data are consistent with the model, but the model is not proven.
Extra: Other models with nearby probabilities could also have produced that count.

---

Q: [Ch2 / Drift] A fixed $p = 0.5$ model is tested on 1,000 tosses: the first 500 give 300 heads and the last 500 give 200. Why is checking only the total misleading?
A: The total of 500 matches the prediction exactly while hiding that the rate changed over time.
Extra: Compare successive blocks with the model, not just the grand total.

---

Q: [Ch2 / Simulated band] A simulation treats trials as independent, but the real process tends to produce streaks. Why might a real count outside the simulated band not mean the event probability is wrong?
A: The failed assumption may be independence, with streaks making real counts vary more than the simulated ones.
Extra: A simulated band tests all the assumptions in the trial function together.
