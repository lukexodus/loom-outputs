---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch07]
status: draft
---

Q: [Formal Decision Rules / Risk Premium] A gamble pays ₱0 or ₱1,000 with equal chance. Mara would swap it for a sure ₱420, but no less. What risk attitude does this show, and by what premium?
A: Risk-averse, with a premium of ₱80 (EV ₱500 − CE ₱420).
Extra: The sign of EV − CE gives the attitude for this gamble and stake: positive is averse, zero neutral, negative seeking.

---

Q: [Formal Decision Rules / Reading Risk Attitude] An analyst sees someone reject a sure amount below their computed EV and labels them risk-seeking. Which input must be checked before trusting the label?
A: The probabilities used to compute the EV.
Extra: Wrong chances give a wrong EV, so the sign of EV − CE can be misread.

---

Q: [Formal Decision Rules / Growth Matching] You stake your whole bankroll on a bet with a 90% chance to triple it and a 10% chance to lose it all. What is its growth-matched certainty equivalent, and why?
A: Zero, because one outcome multiplies wealth by zero, which makes the growth factor zero.
Extra: The high EV does not rescue a compounding path that can be wiped out.

---

Q: [Formal Decision Rules / Stake Size] With wealth of 100, a 50/50 win-or-lose bet has a growth-matched premium of about 0.50 at a stake of 10, but 13.40 at a stake of 50. Why does the premium grow far faster than the stake?
A: Deeper losses damage compounded growth disproportionately, because the remaining base needs a much larger proportional gain to recover.
Extra: Losing 10% needs about 11% to recover, while losing 50% needs 100%.

---

Q: [Formal Decision Rules / Repetition] Why can many small independent bets justify a smaller risk premium than one large bet with the same total expected value?
A: Their results partly offset, so the total has less relative spread.
Extra: Boundary: if the bets share a common cause and lose together, this argument weakens sharply.

---

Q: [Formal Decision Rules / Positive EV] A solvent person declines a single positive-EV bet that would bankrupt them if lost. Why is this not automatically irrational?
A: They live one path, and ruin removes the chance to recover or benefit from the long-run average.
Extra: Stake size, repetition and ruin all matter alongside EV.

---

Q: [Formal Decision Rules / Diminishing Value] Why does diminishing value of money push the certainty equivalent of a gamble below its expected value?
A: A loss removes more utility than an equal-sized gain adds, so a smaller sure amount matches the gamble's expected utility.
Extra: This follows from the concave shape of the utility curve; a linear curve would give CE = EV.

---

Q: [Formal Decision Rules / Expected Utility] Utility is the square root of money. A gamble pays ₱0 or ₱100 with equal chance. What is its certainty equivalent?
A: ₱25. Expected utility is 0.5×0 + 0.5×10 = 5, and the amount with utility 5 is ₱25.
Extra: Score each outcome before averaging; scoring the ₱50 average instead erases the effect of risk.

---

Q: [Formal Decision Rules / EV vs Growth] Each round multiplies your wealth by 1.5 or 0.6 with equal chance. Why can EV favor playing while one repeatedly exposed path is expected to shrink?
A: The average multiplier is 1.05, but the typical compounding factor is √(1.5×0.6) ≈ 0.95 per round.
Extra: In a non-ergodic bet, the average across many players is not one player's outcome over time.

---

Q: [Formal Decision Rules / Utility Ownership] You reuse a large company's utility table to choose for a small cooperative. What is wrong, even if money and probabilities are identical?
A: The table states the company's valuation of outcomes, not the cooperative's.
Extra: A different utility table can reverse the ranking.

---

Q: [Formal Decision Rules / Ruin Check] An option has the highest expected utility but includes a zero-wealth branch. What must you still do before accepting it?
A: Examine the ruin branch and the effect of repeated exposure separately.
Extra: A high weighted score can hide a small chance of an outcome you cannot recover from.

---

Q: [Formal Decision Rules / Value of Information] A colleague says, "Let's study it first." What question tests whether the study can have decision value?
A: "Which result would make us act differently?"
Extra: Judged by expected value, a study whose every result leaves the choice unchanged is worth zero, even if it changes beliefs.

---

Q: [Formal Decision Rules / Perfect vs Imperfect Information] Judging by expected value, a launch gains 100 with 60% chance and loses 80 otherwise; not launching gives 0. An imperfect study costs 40. Should you buy it?
A: No. Even perfect information is worth only 60 − 28 = 32.
Extra: The perfect-information value is a ceiling, not the price an imperfect study deserves.

---

Q: [Formal Decision Rules / Detection Rate vs Updated Chance] A part has a 10% chance of being defective. A test flags 90% of defective parts and 20% of good ones. After a flag, what is the chance of a defect?
A: One third: 0.09 / (0.09 + 0.18).
Extra: The 90% detection rate is P(flag given defect), not P(defect given flag).

---

Q: [Formal Decision Rules / Prior Consistency] The prior chance of success is 30%. A proposed model says the updated chance is below 30% after every possible study result. Why must the model be wrong?
A: Updated chances weighted by how often each result occurs must average back to the 30% prior.
Extra: If some result lowers the chance, another possible result must raise it.

---

Q: [Formal Decision Rules / Maximin vs Minimax Regret] Across two states, A pays (50, 50) and B pays (40, 200). Which does each rule choose?
A: Maximin chooses A; minimax regret chooses B (largest regret 10 versus A's 150).
Extra: Maximin reads each row's worst payoff, while regret compares payoffs within each column.

---

Q: [Formal Decision Rules / New Option] Why can adding an option change which of two existing options minimax regret prefers?
A: The new option can raise a column's best payoff, which changes the existing options' regrets.
Extra: This can happen even when the newly added option is not the one chosen.

---

Q: [Formal Decision Rules / Equal Odds] A pays 100 if demand is high and 0 if low; B pays 40 either way. Equal odds favors A. What happens if "low" is relisted as two states with the same payoffs, again weighted equally?
A: The choice flips to B, since A now averages 33.3 against B's 40.
Extra: Equal odds is a specific probability claim that depends on how the states are listed.

---

Q: [Formal Decision Rules / Staged Commitment] A project is paid in four installments, but the contract forbids cancellation. Why is it not a staged bet?
A: No gate lets you stop after learning, so the full commitment is already made.
Extra: Staging requires a step, learning, and a real choice to continue or stop.

---

Q: [Formal Decision Rules / Structural Cap vs Forecast] Why is a contract that limits your loss to ₱10,000 a different protection from a confident forecast that losses will stay below ₱10,000?
A: The enforceable cap holds even if the forecast is wrong.
Extra: It assumes the cap itself is enforceable and the loss is survivable; confidence is not accuracy.

---

Q: [Formal Decision Rules / Precaution] Why can a precautionary approach require action rather than waiting?
A: Inaction can itself allow permanent harm.
Extra: Compare what is irreversible on both the "act" and "wait" branches.

---

Q: [Formal Decision Rules / Calibration] A planner says "90% sure" about many forecasts, but only 60% of those come true. What should this change before using a new 90% claim in a decision tree?
A: Do not take 90% at face value; adjust it in light of the track record.
Extra: A formal rule inherits input errors, so careful arithmetic cannot repair poor calibration.

---

Q: [Formal Decision Rules / Fat Tails] Why can a bell-curve model make a risky choice look safer than it is?
A: If the real tail is fat, the model can badly understate the chance of extreme losses.
Extra: When the downside could be ruinous, a cap that does not depend on the distribution is valuable.
