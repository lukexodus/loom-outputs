---
deck: Learning::ctf_00_competition_craft_triage
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Scoreboard Anatomy] A scoreboard row shows category, points, solve count, and first-solve time. Which two kinds of information must you get from other pages before attacking?  
A: The challenge's delivery and the competition's rules.  
Extra: The row only prices and ranks the challenge. It doesn't say how you get it or what submissions are allowed.

---

Q: [Ch1 / Scoreboard Anatomy] Why read a challenge's delivery (file / service / both / neither) before opening any tool?  
A: Delivery decides what you need to download, connect to, or set up, so reading it first stops you from preparing the wrong environment.  
Extra: Opening a tool first spends your first minutes on a guess that the delivery line would have settled.

---

Q: [Ch1 / Submission Pipeline] A submission comes back "refused" by the platform. Was your flag compared against the answer?  
A: No. The flag was never checked.  
Extra: A submission is gated first (limits, format) and compared second, so a refusal means it never reached the comparison.

---

Q: [Ch1 / Submission Pipeline] Why does a correct flag typed in the wrong format still cost you?  
A: A wrong format counts as a wrong flag and burns an attempt.  
Extra: The comparison is against the accepted string, so format is part of correctness.

---

Q: [Ch1 / Submission Pipeline] Rate limit vs attempt cap: how do their effects on you differ?  
A: A rate limit only delays your next submission, while an attempt cap permanently shrinks the number of submissions you have.  
Extra: Under a rate limit you can wait and retry. Under a cap, every sloppy submission is spent for good.

---

Q: [Ch1 / Submission Pipeline] "Flag printed" vs "flag accepted": what does each tell you?  
A: Printed means a flag-looking string appeared in your tooling. Accepted means it passed the gate and matched the stored answer.  
Extra: Only acceptance scores points, so printed output is a candidate to verify, not a solve.

---

Q: [Ch1 / Scoreboard Anatomy] Solve count vs first-solve time: how do the two signals differ?  
A: Solve count is a running total of how many teams have cracked it, and first-solve time is how quickly the fastest team did.  
Extra: Treat them as separate evidence of difficulty. One high count can come with a slow first solve.

---

Q: [Ch1 / Rules Page] The rules page doesn't say whether failed submissions count against a cap. What should you do before submitting?  
A: Ask the organizers instead of guessing.  
Extra: Ambiguity about the cap means a guess could burn an attempt you can't recover.

---

Q: [Ch1 / EV0] A 500-point challenge has a snapped base rate of 0.2 (solves ÷ teams, snapped to the grid). What is EV0?  
A: 100 (500 × 0.2).  
Extra: EV0 = points × snapped base rate, which gives a first price before any team-specific adjustment.

---

Q: [Ch1 / EV0] When should a low base rate make you skip a challenge outright?  
A: When the base rate is far below the grid floor.  
Extra: Snapping to the grid can't rescue a rate that is already that far below the floor, so EV0 is effectively negligible.

---

Q: [Ch1 / Dynamic Scoring] The board shows a challenge at 500 with 8 solves and the rules say nothing about scoring. What value do you plan around?  
A: The value at the solve count you expect at the end of the event, not the 500 shown.  
Extra: With dynamic or unstated scoring, the shown number is a snapshot taken before further solves lower it.

---

Q: [Ch1 / Dynamic Scoring] Why is "500 stays 500" a trap even for challenges you solve early?  
A: Earlier solvers' points fall as the solve count rises, and at the end every solver of that challenge holds the same value.  
Extra: Solving early doesn't lock in a price. It only helps with the tie-break.

---

Q: [Ch1 / Dynamic Scoring] For the pinned formula, where is dynamic value most sensitive to one more solve?  
A: In the middle of the decay, where it falls fast.  
Extra: It falls slowly at first, so a challenge at few solves has a shown value that is still a decent proxy.

---

Q: [Ch1 / Dynamic Scoring] A challenge's displayed value hasn't changed after one solve. Does that prove static scoring?  
A: No. The initial decay can be slow enough that the number looks unchanged.  
Extra: Treating one unchanged number as proof of static scoring is a named error trap. Read the rules to confirm.

---

Q: [Ch1 / Dynamic Scoring] The formula is unpublished. What do you assume, and what do you check?  
A: Assume it decays and treat it as unknown. Then check whether your challenge order holds at the shown value and at half of it.  
Extra: If the order survives both, an unknown formula can't flip your decision.

---

Q: [Ch1 / Dynamic Scoring] A third-party calculator disagrees with the published scoring docs. Which do you trust?  
A: The published docs.  
Extra: A calculator may implement a different formula than the one the event actually scores with.

---

Q: [Ch1 / Tie-Breaks] How does the tie-break interact with the score?  
A: It rewards the team that reached the total earlier, but it never beats a higher score.  
Extra: It only separates equal totals, so you can't rely on early solves to outrank a team with more points.

---

Q: [Ch1 / Dynamic Scoring] In the scored decision, what are the 90-minute timebox and the re-triage trigger for the chosen challenge P?  
A: Timebox P for 90 minutes, and re-triage at 45 minutes or 20 solves, whichever comes first.  
Extra: Either trigger means the price or your odds have moved, so the earlier choice may no longer be best.

---

Q: [Ch1 / Team-Hour Budget] A team has N = 4 people, the event lasts L = 48 hours, and sleep and unavailable time totals S = 14 hours per person. What is H, and why not 192?  
A: H = N(L − S) = 4 × 34 = 136. The 192 figure forgets that sleeping hours can't be reassigned.  
Extra: H must contain only hours that can actually be worked, or every later number built on it is inflated.

---

Q: [Ch1 / Team-Hour Budget] What chain of events follows from overstating H?  
A: Overstated H leads to over-commitment, which stretches timeboxes, so the stop rule never fires.  
Extra: A stop rule only works when the budget it protects is real.

---

Q: [Ch1 / Team-Hour Budget] With 2 people, H = 8 team-hours, and T = 90 minutes per attempt, what are A and a, and what do you do?  
A: A = 60×8/90 ≈ 5.3 attempts, so a ≈ 2.7 per person. That is below the gate of 3, so re-triage.  
Extra: The gate a ≥ 3 checks that each person gets enough attempts for the plan to be credible.

---

Q: [Ch1 / Team-Hour Budget] Why can't you just shrink T to get more attempts?  
A: A shorter T lowers p, so you get more attempts but fewer solves.  
Extra: Attempts are only valuable if each one still has a decent chance of succeeding.

---

Q: [Ch1 / Objective] Gate objective vs rank objective: how does each change the value of the next hour?  
A: Once a score gate is met, further hours toward it are worth zero. Rank is relative, so the next hour's value depends on what other teams do.  
Extra: This is why you state the objective in one sentence with a number or place before pricing any hour.

---

Q: [Ch1 / Objective] What is the correct measure of whether a plan is good, if "solve as many as possible" is wrong?  
A: Points toward the stated objective per team-hour.  
Extra: Solve count ignores both price and objective, so it can reward grinding easy points you don't need.

---

Q: [Ch1 / Objective] Why is "all hours are equal" wrong?  
A: An hour is priced by the best remaining use of it toward the objective.  
Extra: Marginal value is the best remaining rate, so an hour's price changes as better or worse options appear.

---

Q: [Ch1 / Objective] After a failed attempt, why might the next team-hour move to a different challenge?  
A: A failed attempt lowers p by one grid step, which lowers the rate, so another challenge can now offer a better marginal rate.  
Extra: The reallocation follows from the numbers, not from frustration.

---

Q: [Ch1 / Objective] What are the two lines of the header, and how long should setting it up take?  
A: An objective line (one sentence with a number or place) and a budget line (H, A, a). It should take about 5 minutes.  
Extra: Writing it down turns the first scored decision into a fixed reference you can re-check later.
