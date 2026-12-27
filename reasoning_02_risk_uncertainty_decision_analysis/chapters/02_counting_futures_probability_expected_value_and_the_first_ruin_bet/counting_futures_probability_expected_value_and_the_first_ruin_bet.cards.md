---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Probability as Futures] You hear "70% chance the migration finishes on schedule", and it then runs late. Why doesn't this single result show the forecast was wrong?
A: The forecast also claimed 30 futures in 100 where it runs late.
Extra: One outcome can land in the minority share. It does not by itself test the number.

---

Q: [Ch02 / Probability as Futures] Contrast a long-run proportion with a degree of belief: what is each one a share of?
A: A long-run proportion is a share of actual repeated runs. A degree of belief is a share of imagined futures, set by current evidence.
Extra: A one-off event can still carry a degree of belief, but weak evidence makes that number shaky.

---

Q: [Ch02 / Complement Rule] A plan puts 70% on "delivered Friday" and treats the other 30% as "delivered Monday". What is the error?
A: The complement is "not delivered Friday", which also covers other days and non-delivery.
Extra: A narrowed complement silently drops branches, even though $P(\text{not } A) = 1 - P(A)$ is correct.

---

Q: [Ch02 / Sharp Events] Why can't you cleanly assign counted futures to "the rollout goes well"?
A: Some futures are neither clearly yes nor clearly no. Define a checkable event first.
Extra: Counting requires every future to fall in exactly one group.

---

Q: [Ch02 / Multiplying Along Paths] A primary server fails with probability 0.1. *Given that it fails*, the backup fails with probability 0.5. What is the chance both fail?
A: $0.1 \times 0.5 = 0.05$
Extra: Each branch uses the chance given how you got there.

---

Q: [Ch02 / Adding Across Paths] Rain has probability 0.3. A delivery is late with probability 0.4 if it rains and 0.1 if it doesn't. What is $P(\text{late})$?
A: $0.3(0.4) + 0.7(0.1) = 0.19$
Extra: Multiply within each path, then add the separate leaves that count as "late".

---

Q: [Ch02 / Independence] Two servers each fail with probability 0.02, and both share one power supply. Why is $0.02 \times 0.02$ unjustified for a joint failure?
A: The shared cause can make them fail together, so independence is not supported.
Extra: A simple product can then badly understate joint failure. Ask what could make both happen at once.

---

Q: [Ch02 / Independence in Data] In recorded data, the share of B among A cases differs very slightly from the share of B overall. Does this establish dependence?
A: No. Recorded shares rarely match exactly.
Extra: A tiny gap alone is not enough, and it does not prove independence either.

---

Q: [Ch02 / Expected Value] A bet wins 200 with probability 0.1 and loses 10 otherwise (both net). How can the usual result be a loss while the EV is positive?
A: $EV = 0.1(200) + 0.9(-10) = +11$. The rare large win outweighs the frequent small losses.
Extra: EV is a long-run average, not the most common or next result.

---

Q: [Ch02 / Break-even Probability] A two-branch bet wins 400 or loses 100 (net). What winning probability breaks even?
A: $p^* = L/(G+L) = 100/500 = 0.2$
Extra: Here $G$ and $L$ are positive sizes. This shortcut does not apply directly to three or more branches.

---

Q: [Ch02 / Expected Value Boundary] Why does a positive EV alone not settle whether to take a bet?
A: It does not show how bad a single result can be.
Extra: Two bets can share an EV while only one can wipe you out.

---

Q: [Ch02 / Rollback] At a decision box, the two options are worth 40 and 70 after folding back. What value moves left, and why not 55?
A: 70, because you control the choice and keep the better option.
Extra: Circles average, boxes choose. This assumes higher values are better and EV is the decision rule.

---

Q: [Ch02 / Net Payoffs] Every leaf already subtracts a 20 inspection fee. After rolling back, should you subtract 20 again at the inspection branch?
A: No. The fee is already counted.
Extra: Put each cost into the leaves exactly once.

---

Q: [Ch02 / Dominance] Option A pays at least as much as B in every case and more in one. When does this guarantee A's EV is not lower?
A: When choosing A or B does not change the case probabilities.
Extra: If the choice changes the chances, calculate each EV with its own probabilities.

---

Q: [Ch02 / Flip Points] Option A pays 100 with probability $p$ and 0 otherwise. Option B pays a sure 40. Where is the flip point?
A: $100p = 40$, so $p = 0.4$.
Extra: Above 0.4, A has the higher EV. Below it, B does.

---

Q: [Ch02 / Fragile vs Robust] A flip point is at $p = 0.4$ and the evidence supports $p$ between 0.3 and 0.6. What does this say about the recommendation?
A: It is fragile to $p$: plausible values favour different options.
Extra: Fragile does not mean wrong. It means the evidence has not settled which side of the flip point you are on.

---

Q: [Ch02 / Plausible Range] Why should you set an input's plausible range *before* seeing its flip point?
A: So the flip point does not steer the range toward the answer you prefer.
Extra: The flip point comes from the tree, but the range must come from the evidence.

---

Q: [Ch02 / Sensitivity Boundary] Each input, varied alone, leaves your choice unchanged. Why can't you yet call the whole decision safe?
A: Several inputs moving together may still flip it.
Extra: One-at-a-time testing does not check combined errors, such as those from a shared cause.

---

Q: [Ch02 / Mean vs Median] You stake your whole bankroll on a fair coin each round: heads +50%, tails −40%. Why does the typical player shrink although each round's EV is positive?
A: The mean multiplier is $0.5(1.5) + 0.5(0.6) = 1.05$, but one win and one loss give $1.5 \times 0.6 = 0.9$.
Extra: Averaging multipliers tracks the mean. Multiplying along a typical path tracks the median.

---

Q: [Ch02 / Ruin] An all-in bet triples your stake with probability 0.9 and loses everything otherwise. What is the chance of still being in after 10 independent rounds?
A: $0.9^{10} \approx 0.35$
Extra: The mean multiplier is 2.7 per round, yet about 65% are ruined by round 10.

---

Q: [Ch02 / Stake Size] With a fair coin paying +50% or −40% on the amount staked, what changes if you stake half your bankroll instead of all of it?
A: A win and a loss give $1.25 \times 0.8 = 1.00$, so the typical path no longer shrinks.
Extra: The mean multiplier falls from 1.05 to 1.025. That is the price of protecting the typical path.

---

Q: [Ch02 / Memo Transfer] A memo says a repeated, all-in venture "makes money on average". What question must you ask before accepting it?
A: Is that the average across many players, or what happens to one player living through it repeatedly?
Extra: Rare huge winners can lift the mean while the median falls.
