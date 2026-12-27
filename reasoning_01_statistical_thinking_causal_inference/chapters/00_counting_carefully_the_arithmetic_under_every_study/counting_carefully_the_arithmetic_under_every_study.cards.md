---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Shares and Rates] Town A has 30 cases among 1,000 people. Town B has 50 among 5,000 over the same period. Which has the higher rate?
A: Town A, at 3% against 1%.
Extra: B has more cases because its group is larger, so raw counts alone cannot compare risk.

---

Q: [Ch0 / Shares and Rates] Which is higher: 4 per 1,000 or 250 per 100,000?
A: 4 per 1,000, which equals 400 per 100,000.
Extra: Rates can be compared directly only after they are put on the same scale.

---

Q: [Ch0 / Shares and Rates] A report divides cycling injuries by the city's whole population to give the risk to cyclists. What is wrong?
A: The denominator should be the group at risk, which is cyclists.
Extra: Including people who never cycle shrinks the share without making any cyclist safer.

---

Q: [Ch0 / Gaps and Multiples] A rate rises from 4% to 6%. How do the change in points and the relative change differ here?
A: The gap is +2 points, and the relative change is 50% more.
Extra: The gap subtracts the two rates, while relative change divides that gap by the starting 4%.

---

Q: [Ch0 / Gaps and Multiples] Why is a rise from 6% to 8% a different percent change from a fall from 8% to 6%?
A: The starting rates differ: $2/6$ is about 33% more, while $2/8$ is 25% less.
Extra: The same 2-point gap is measured against whichever rate you started from.

---

Q: [Ch0 / Gaps and Multiples] A headline says a risk "doubled," from 1 in 10,000 to 2 in 10,000. How many extra cases is that per 10,000 people?
A: One extra case.
Extra: A large multiple of a tiny starting rate can still be a small gap.

---

Q: [Ch0 / Two-Way Tables] How do "the share of late students who ride the bus" and "the share of bus riders who are late" differ?
A: Both count late bus riders on top. The first divides by all late students, the second by all bus riders.
Extra: The words after "of" name the group that goes underneath.

---

Q: [Ch0 / Two-Way Tables] Late arrivals are 24 of 200 bus riders and 12 of 40 walkers. Most late students ride the bus. Are bus riders more likely to be late?
A: No. Bus riders are late 12% of the time and walkers 30%.
Extra: A large group can supply most of the late cases while having the lower late rate.

---

Q: [Ch0 / Two-Way Tables] "Most successful founders wake early." Why does this not show that early risers usually succeed?
A: It counts early risers among the successful, not the successful among early risers.
Extra: Reversing the question keeps the same box on top but changes the denominator.

---

Q: [Ch0 / Weighted Averages] A class of 90 students has a 80% pass rate and a class of 10 has 50%. What is the combined rate?
A: 77%, from 77 passes among 100 students.
Extra: The plain midpoint, 65%, would give the small class as much weight as the large one.

---

Q: [Ch0 / Mix] A school's overall pass rate falls although no class's pass rate changed. How can that happen?
A: A larger share of students moved into classes with lower pass rates.
Extra: The overall rate depends on both the group rates and the mix.

---

Q: [Ch0 / Mix] Hospital A has better recovery rates than B for mild cases and for severe cases, yet worse overall. What should you check?
A: Whether A treats a much larger share of severe cases.
Extra: A very unequal mix can reverse the overall comparison, so compare like with like.

---

Q: [Ch0 / Averages and Spread] Two bus routes both average a 10-minute wait. Why might one still be much worse for catching a connection?
A: Its waits may be spread more widely, with more very long ones.
Extra: An average records the center and says nothing by itself about spread.

---

Q: [Ch0 / Squares and Roots] A square holds 9 tiles and another holds 16. Why is the side of one square holding all 25 not $3 + 4$?
A: Areas add first, so the side is $\sqrt{25} = 5$.
Extra: A side of 7 would need 49 tiles, because $\sqrt{9} + \sqrt{16}$ is not $\sqrt{9 + 16}$.

---

Q: [Ch0 / Squares and Roots] A square's tile count becomes four times as large. What happens to its side length?
A: It doubles.
Extra: Doubling a side doubles both dimensions, so area grows by $2 \times 2$.

---

Q: [Ch0 / Squares and Roots] Without a calculator, between which two whole numbers is $\sqrt{50}$, and which is it nearer?
A: Between 7 and 8, much nearer 7.
Extra: 50 is trapped between 49 and 64 and sits only 1 above 49.

---

Q: [Ch0 / Long-Run Chance] A fair coin lands heads five times running. Why does the long-run share still approach one half without tails becoming "due"?
A: Many later flips swamp the early streak.
Extra: Each flip still has a one-half chance of tails because the coin has no memory.

---

Q: [Ch0 / At Least One] What is the chance of at least one six in two rolls of a fair die?
A: $1 - (5/6)^2 = 11/36$.
Extra: Adding $1/6 + 1/6$ counts the double-six outcome twice.

---

Q: [Ch0 / Independence] Three backup drives sit in one basement. Why can't you simply multiply their failure chances to get the chance all fail?
A: A shared event such as a flood links their failures.
Extra: The simple product rule requires that one result does not change the chance of another.

---

Q: [Ch0 / Scatterplots] A plot shows one dot per school, giving average study hours and average score. What can it not tell you directly?
A: How study hours and scores pair up among individual students.
Extra: Averaging removes individual pairings, so the student-level trend may differ or even reverse.

---

Q: [Ch0 / Scatterplots] A scatterplot forms a clear U shape with no overall upward or downward tilt. Are the variables associated?
A: Yes, in a curved pattern.
Extra: A measure of straight-line correlation can miss a strong curved association.

---

Q: [Ch0 / Association] Students who use a study app score higher. Why is that not enough to say the app raised their scores?
A: The plot or comparison only shows that the two go together.
Extra: Something else, such as motivation, could lead students both to use the app and to score higher.

---

Q: [Ch0 / Transfer] "District X had more thefts than District Y." What must you ask before calling X riskier?
A: Out of how many, who was counted, and over what time?
Extra: A fair risk comparison needs matching groups, measures and time periods.
