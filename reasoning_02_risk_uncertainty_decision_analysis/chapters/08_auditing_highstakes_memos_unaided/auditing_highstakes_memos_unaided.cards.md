---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch08]
status: draft
---

[Ch08 / Real Decision: Missing Options]  
Q: A memo asks you to choose between Vendor A and Vendor B for a new system. What must you do before comparing them?
A: Reopen the option set, including doing nothing and doing only part (such as a pilot).
Extra: The best-ranked option on an incomplete list can still be a poor choice.

---

[Ch08 / Real Decision: Status Quo]  
Q: Why is entering 0 as the payoff for "do nothing" risky?
A: It silently assumes present conditions continue at no gain or loss.
Extra: Customers, costs or competitors may move even if you don't, so state what you assume continues.

---

[Ch08 / Real Decision: Who Bears the Loss]  
Q: A plan has a positive expected value for the firm, but its failure would fall mainly on tenants who never agreed to the risk. Why is the expected value not enough?
A: It omits who pays, whether they chose the risk, and whether they can recover.
Extra: A net total can hide a gain to one party paid for by another's unrecoverable loss.

---

[Ch08 / Real Decision: Group vs One Decider]  
Q: A venture succeeds on average across 1,000 founders. Why might this badly describe your prospects as one founder?
A: The average can be carried by a few large winners, while the typical founder loses.
Extra: You receive one path (or one sequence of paths), not a share of everyone's results.

---

[Ch08 / Evidence: Confidence vs Hit Rate]  
Q: An adviser with 20 years' experience says she is "90% sure." What would tell you how much that 90% is worth?
A: The scored hit rate of her earlier claims made at that confidence.
Extra: Stated confidence and accuracy are different quantities, and seniority is not a score.

---

[Ch08 / Evidence: Common Origin]  
Q: Three reports confirm a forecast, but all rely on the same supplier survey. How many updates does this justify?
A: One.
Extra: Repeating evidence from one origin adds no independent information.

---

[Ch08 / Evidence: Base Rate]  
Q: A condition affects 2% of cases. A test detects 90% of them and falsely flags 10% of the rest. Roughly how likely is the condition after a positive result?
A: About 16% (18 true positives among 116 positives per 1,000).
Extra: The detection rate is P(positive | condition), not P(condition | positive).

---

[Ch08 / Evidence: Unbacked Prior]  
Q: A memo's Bayesian arithmetic is flawless, but its starting probability has no source. How should you treat the result?
A: As unsupported: find a base rate, or show how the decision changes across a justified range.
Extra: Correct arithmetic carries an input's weakness through to the answer.

---

[Ch08 / Evidence: Clean Record]  
Q: "No failure in 20 years." Assuming independent, comparable years, why does this not show the annual risk is near zero?
A: A risk of several percent a year could easily produce 20 clean years.
Extra: The rule of three puts the rough 95% upper bound at 3/20, or 15% a year.

---

[Ch08 / Ruin: Repeated Exposure]  
Q: A strategy carries an independent 2% chance of ruin each year. What is the approximate chance of surviving 30 years?
A: About 55%, from 0.98^30.
Extra: A risk that looks small once compounds with every repetition.

---

[Ch08 / Ruin: Expected vs Time Average]  
Q: All your capital gains 50% or loses 40% each round at even odds. Why does wealth typically shrink despite a +5% expected return?
A: A win and a loss multiply to 1.5 × 0.6 = 0.9, a loss over two rounds.
Extra: Under compounding, typical growth follows the average of log returns, not the average return.

---

[Ch08 / Ruin: Stake Size]  
Q: In a repeated even-odds bet (+50% / −40%), you stake half your capital and rebalance each round, with the rest in zero-return cash. What is the typical growth?
A: Zero, because 1.25 × 0.80 = 1.
Extra: Growth peaks at a 25% stake here, although expected value keeps rising with stake size.

---

[Ch08 / Tails: Shared Cause]  
Q: Ten sites each have a 10% failure chance. Why can a shared cause be far more dangerous than independent faults with the same average?
A: It makes failures arrive together, sharply raising the chance that all fail at once.
Extra: Adding more units does not diversify away a force that hits all of them.

---

[Ch08 / Tails: Thin vs Heavy]  
Q: A bell-curve model says extra flood protection is wasteful. What assumption should you challenge first?
A: That extreme losses become rare as quickly as the thin tail implies.
Extra: Two models can fit ordinary years similarly yet disagree enormously about extremes.

---

[Ch08 / Tails: Flip Point and Shape]  
Q: Why is "buy protection if the annual disaster chance exceeds 1%" incomplete when losses vary in size?
A: The flip point also depends on the assumed distribution of loss severity, or tail shape.
Extra: Report the flip point together with the tail model that produced it.

---

[Ch08 / Stress Test: Repairs]  
Q: You add a backup supplier to fix a ruin path. What must you do before recommending the repaired plan?
A: Stress-test the repaired plan again, including causes that could disable both suppliers.
Extra: A repair changes the system and can add costs or shared dependencies.

---

[Ch08 / Verdict: Flip Point Inside Range]  
Q: A project gains 4M on success and loses 1M on failure. Its plausible success chance is 10% to 40%. Why is a risk-neutral "go" verdict shaky?
A: The break-even chance, 20%, lies inside the plausible range.
Extra: Look for a cheap test or a staged step before committing fully.

---

[Ch08 / Verdict: Value of Information]  
Q: A study would sharpen your estimate, but you would take the same action whatever it found. Should you buy it for this decision?
A: No.
Extra: Information has decision value only if it can change the action, and that value must beat fee plus delay.

---

[Ch08 / Verdict: Positive EV vs Ruin]  
Q: A bet has a strongly positive expected value but includes a path to unrecoverable loss. What verdict moves should you consider?
A: Cap the loss to remove the ruin path, or decline.
Extra: Future gains cannot compound for a player who has been wiped out.

---

[Ch08 / Verdict: Scorable Claims]  
Q: Why is "70% chance of at least 500 subscribers by 30 June" more useful than "adoption looks promising"?
A: It can be scored against what happens.
Extra: Scoring many dated, numerical claims shows whether your confidence is calibrated.

---

[Ch08 / Verdict: Decision vs Outcome]  
Q: A reckless gamble pays off. Why does this not vindicate the verdict behind it?
A: Verdict quality depends on the options, evidence and risks available when it was made.
Extra: One outcome mixes judgment with luck.

---

[Ch08 / Verdict: Deep Uncertainty]  
Q: A memo assigns 50/50 odds to an unprecedented regulatory change with no basis. How should you analyze the choice instead?
A: Compare payoffs, worst cases and regrets across scenarios, favoring reversible or staged steps.
Extra: "Two possibilities" does not make them equally likely.

---

[Ch08 / Capstone: When EV Guides Well]  
Q: Why is expected value a better guide for many small independent bets than for one bet that risks everything?
A: Small independent results tend to average out, while a single ruinous loss cannot be offset later.
Extra: This still requires trustworthy probabilities and survivable stakes.

---

[Ch08 / Capstone: Optimal Stake Limits]  
Q: A calculation gives a growth-optimal stake of 25%. Why might staking less be defensible?
A: The success probability or payoffs may be overestimated, making 25% too large.
Extra: A growth-optimal stake is only as reliable as the inputs behind it.

---

[Ch08 / Capstone: Strongest Rival]  
Q: Your memo recommends expansion. Why answer the best case for a pilot rather than a weak case for doing nothing?
A: The strongest rival is the real test of whether your recommendation holds.
Extra: Beating a straw option says little about the choice actually at stake.
