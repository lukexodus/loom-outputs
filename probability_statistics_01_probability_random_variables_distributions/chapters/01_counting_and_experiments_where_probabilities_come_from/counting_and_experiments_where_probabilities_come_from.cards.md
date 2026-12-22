---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Long-Run Frequency] A fair coin starts with 8 heads in 10 flips. Why can $f_n$ approach 0.5 without extra tails to "repay" the streak?
A: Later flips enlarge $n$, so the early surplus becomes a smaller fraction of the total.
Extra: If the next 990 flips split evenly, the 3-head surplus remains, but $f_n = 503/1000 = 0.503$.

---

Q: [Ch01 / Long-Run Frequency] A fair coin shows $f_{100} = 0.50$ and later $f_{1000} = 0.52$. Does this contradict long-run settling?
A: No. Settling is a long-run tendency, and $f_n$ need not get closer at every step.
Extra: More trials reduce the pull of each new result but do not force monotonic improvement.

---

Q: [Ch01 / Long-Run Frequency] A software deploy changes a service's error rate halfway through a log. What does the all-time error fraction describe?
A: A blend of the two periods, not the error rate under either set of conditions.
Extra: If conditions keep shifting the overall mix, the fraction may never settle.

---

Q: [Ch01 / Sample Spaces] For one die roll, why is {even, odd, greater than 4} not a valid sample space?
A: Its entries overlap: a roll of 5 is both "odd" and "greater than 4".
Extra: A sample space needs exactly one listed outcome for every possible trial result.

---

Q: [Ch01 / Sample Spaces] You record two coin flips only as the number of heads: {0, 1, 2}. Why can't you express the event "the first flip is heads"?
A: The record discards order, so 1 head could mean HT or TH.
Extra: The level of detail in the outcomes limits which events can be expressed.

---

Q: [Ch01 / Events] For an ordinary six-sided die, is "roll a 7" an event?
A: Yes. It is the empty event, which never occurs.
Extra: An event is any set of outcomes, so it may contain none, one, many or all of them.

---

Q: [Ch01 / Equally Likely Counting] Why are the 11 possible sums of two fair dice not equally likely?
A: Each sum groups a different number of equally likely ordered rolls.
Extra: A sum of 7 has 6 of the 36 cells, while a sum of 2 has only 1.

---

Q: [Ch01 / Equally Likely Counting] A bag has 3 red marbles and 1 blue. Why is listing {red, blue} not enough to conclude $P(\text{red}) = 1/2$?
A: The colors are not equally likely; the 4 individual marbles are, giving $P(\text{red}) = 3/4$.
Extra: This assumes each physical marble has the same chance of being drawn.

---

Q: [Ch01 / Product Rule] When does a staged count allow you to multiply one "next choices" number across all branches?
A: When every branch at that stage has the same number of next choices.
Extra: The available items may differ between branches as long as their number matches.

---

Q: [Ch01 / Trees] A menu has 2 meat mains with 3 side choices each and 1 vegetarian main with 5. How many one-main, one-side meals exist?
A: $2 \times 3 + 1 \times 5 = 11$.
Extra: Branch sizes differ, so count each group and then add.

---

Q: [Ch01 / Product Rule] How many 4-digit PINs can be made from digits 0–9 with no digit repeated?
A: $10 \times 9 \times 8 \times 7 = 5040$.
Extra: Each used digit is removed from the choices for later positions.

---

Q: [Ch01 / Trees] Flip a fair coin and stop on heads; after tails, flip once more. Why is $P(H) \ne 1/3$ despite the leaves H, TH and TT?
A: The leaves are not equally likely; H occurs with probability $1/2$.
Extra: TH and TT share the other half, so each has probability $1/4$.

---

Q: [Ch01 / Order] From 5 people, why are there more ways to choose a president and treasurer than to choose 2 delegates?
A: Swapping the officers changes the result, but swapping the delegates does not.
Extra: There are 20 officer assignments and 10 delegate pairs.

---

Q: [Ch01 / Selections] Why does dividing an ordered count of $k$ distinct items by $k!$ give the number of unordered groups?
A: Every group appears exactly $k!$ times, once for each arrangement.
Extra: Division is valid only when all groups are overcounted equally.

---

Q: [Ch01 / Mixed Roles] From 6 people, how many ways can you choose 1 captain and 2 other members with identical roles?
A: $6 \times C(5,2) = 60$.
Extra: Captain versus member matters, but order between the two members does not.

---

Q: [Ch01 / Repetition] Why can't you divide the 36 ordered two-die rolls by $2!$ to count unordered results?
A: Mixed results appear twice, but doubles appear only once.
Extra: There are 21 unordered results, and they are not equally likely.

---

Q: [Ch01 / Consistent Counting] For two aces from a standard deck, what is wrong with $C(4,2)/(52 \times 51)$?
A: The numerator is unordered and the denominator is ordered; use $C(4,2)/C(52,2) = 1/221$.
Extra: Ordered counting, $(4 \times 3)/(52 \times 51)$, gives the same answer.

---

Q: [Ch01 / Birthday Experiment] With 23 people, why is "some pair shares a birthday" far likelier than "someone shares my birthday"?
A: The first allows any of 253 pairs to match; the second checks only 22 pairs involving me.
Extra: With 365 equally likely, independent birthdays, the chances are about 50.7% and 5.9%.

---

Q: [Ch01 / Complements] Why calculate "no collisions" first when finding the chance of at least one collision?
A: "No collisions" is one simple staged count, while "at least one" includes many match patterns.
Extra: Subtract the no-collision probability from 1.

---

Q: [Ch01 / Hash Collisions] Three keys independently choose among 10 equally likely buckets. What is the chance of a collision?
A: $1 - (10 \times 9 \times 8)/10^3 = 0.28$.
Extra: Each occupied bucket leaves one fewer safe choice for the next key.

---

Q: [Ch01 / Collision Boundary] With 10 buckets, what changes between storing 10 keys and storing 11?
A: A collision goes from possible but not certain to guaranteed.
Extra: Eleven keys cannot all occupy different buckets, whatever the probabilities are.

---

Q: [Ch01 / Uneven Buckets] If all keys independently follow the same uneven bucket distribution, can collision chance be lower than under a uniform one?
A: No. Unevenness cannot reduce it.
Extra: "Same distribution" is essential: two keys each fixed to a different bucket never collide.

---

Q: [Ch01 / Simulation] A simulation using uniform random buckets matches your collision formula. Why doesn't this establish your real hash function's collision rate?
A: The simulation tests the assumed rules, not whether the real hash and its inputs follow them.
Extra: Agreement supports the calculation under those assumptions but is not a proof.
