---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch03]
status: draft
---

Q: [Ch3 First Calibration Test / Resolvable forecast] "The launch will go well by 30 June, as judged by the ops lead." What still stops this from being resolvable?
A: "Go well" is not an observable claim.
Extra: Without an agreed mark, the result cannot test your confidence.

---

Q: [Ch3 First Calibration Test / Timing] Why must a confidence level be written down before the result is known?
A: So hindsight cannot rewrite it.
Extra: An honest comparison needs the number you actually held at the time.

---

Q: [Ch3 First Calibration Test / Single miss] You gave one claim 90% and it turned out false. What does this show about whether your 90% was justified?
A: Very little. A 90% forecast should still miss sometimes.
Extra: Only a claim of 100% is refuted outright by one miss.

---

Q: [Ch3 First Calibration Test / Transfer across domains] Your trivia confidence is well matched. Why not assume the same for your project deadline estimates?
A: Calibration on one kind of question may not carry over to another.
Extra: Keep a record on the kind of question your decision depends on.

---

Q: [Ch3 First Calibration Test / Decision use] Your "90%" claims have often failed, and a go/no-go choice rests on a new "90%". What should you do before deciding?
A: Run a sensitivity check: lower the probability and see whether the choice changes.
Extra: The check matters most when confidence sits well above the hit rate.

---

Q: [Ch3 Calibration Tables / Evidence] A colleague says, "My 80% claims come true 60% of the time." What do you ask first?
A: "Out of how many?"
Extra: 3 of 5 and 300 of 500 give the same rate but very different evidence.

---

Q: [Ch3 Calibration Tables / Gap direction] Average stated confidence is 80% and the hit rate is 65%. What is the gap, and which way does it point?
A: −15 points, toward overconfidence.
Extra: Gap = hit rate − average confidence. Sample size decides how much to trust it.

---

Q: [Ch3 Calibration Tables / 50% condition] Why can't a negative gap be read as overconfidence when stated probabilities are below 50%?
A: Low probabilities express confidence that the claim is false, so the direction reverses.
Extra: Saying 20% for events that happen 5% of the time is underconfidence, despite a negative gap.

---

Q: [Ch3 Calibration Tables / Luck] A forecaster misses 2 of 10 claims made at 90%. Why is this weak evidence of miscalibration?
A: A calibrated forecaster would miss two or more about 26% of the time.
Extra: Ask how often luck alone would produce a result at least this surprising.

---

Q: [Ch3 Calibration Tables / Gap vs evidence] At 90% confidence, bin A has 1 hit in 2 and bin B has 80 hits in 100. Which is stronger evidence of overconfidence?
A: Bin B, despite its smaller gap.
Extra: A miss in 2 claims happens 19% of the time by luck; 20 or more misses in 100 happens under 1% of the time.

---

Q: [Ch3 Calibration Tables / No flag] A four-claim bin raises no statistical flag. Why doesn't that show the forecaster is calibrated?
A: A small bin has little power to reveal even a real problem.
Extra: "No evidence of a gap" differs from "evidence of no gap."

---

Q: [Ch3 Calibration Tables / Ruin] A forecaster with a well-matched 95% record proposes staking everything on a 95% claim. What is the flaw?
A: The remaining 5% can still mean ruin.
Extra: Before a large stake, ask what happens on a miss.

---

Q: [Ch3 Reference Classes / Outside view] You expect your renovation to take 6 weeks because your plan adds up to 6. What does the outside view do first?
A: It finds how long comparable past renovations actually took.
Extra: Start from the class result, then adjust for your case.

---

Q: [Ch3 Reference Classes / Why it works] Why can past cases capture risks that a careful plan misses?
A: Their results already include problems nobody listed in advance.
Extra: This helps only if those cases share relevant causes with yours.

---

Q: [Ch3 Reference Classes / Rival classes] One plausible reference class gives a 20% success rate and another gives 60%. What should you check?
A: Whether your decision changes between the two.
Extra: If it does, the choice of class is decision-critical and needs justification.

---

Q: [Ch3 Reference Classes / Adjustment] "Our team is unique." What would justify moving away from the base rate?
A: Evidence of a difference that actually affects the outcome.
Extra: Unique details can coexist with the same underlying causes.

---

Q: [Ch3 Reference Classes / Sample size] One base rate is 3 of 4 and another is 150 of 200. Why treat the first with more caution?
A: A small class gives a noisier rate.
Extra: One different outcome moves 3 of 4 by 25 points, but 150 of 200 by only 0.5.

---

Q: [Ch3 Reference Classes / Averages and tails] A repeated bet has a good average outcome. Why might it still be unacceptable?
A: An extreme loss can ruin you before the average helps.
Extra: Check tail cases and repeated exposure separately from the average.

---

Q: [Ch3 Brier Score / Calculation] You forecast 80% and the event does not happen. What is the penalty?
A: (0.8 − 0)² = 0.64
Extra: Lower is better. The Brier score is the mean of these penalties.

---

Q: [Ch3 Brier Score / Propriety] The expected penalty is (r − p)² + p(1 − p). Why does this reward honest reporting?
A: Only (r − p)² depends on your report r, and it is zero when r equals your belief p.
Extra: p(1 − p) is uncertainty that changing the report cannot remove.

---

Q: [Ch3 Brier Score / Expected vs realised] An exaggerator beats an honest forecaster this week. Why doesn't this contradict the scoring rule being proper?
A: Propriety guarantees honesty is best in expectation, not on every set of outcomes.
Extra: Short runs can reward luck.

---

Q: [Ch3 Brier Score / Calibration vs skill] Why can a forecaster who always states the base rate be calibrated yet have no skill?
A: The forecasts can match overall frequency without telling cases apart.
Extra: Skill means improving on the base-rate score.

---

Q: [Ch3 Brier Score / Overconfidence] The base rate is 50%. You say 100% or 0% each time and are right 70% of the time. Why do you score worse than always saying 50%?
A: Your Brier score is 0.30, versus 0.25, because the misses are penalised heavily.
Extra: Overconfidence can make useful information score worse than none.

---

Q: [Ch3 Brier Score / Incentives] A team uses the Brier score but promotes whoever sounds most decisive. Why might forecasts still be exaggerated?
A: The reward people care about is not the score.
Extra: The honesty guarantee assumes the expected penalty is what the forecaster wants to minimise.

---

Q: [Ch3 Brier Score / Comparison] Ana scores 0.10 and Ben 0.18 on different questions. Why can't you conclude that Ana is better?
A: Her questions may simply have been easier.
Extra: Compare on the same questions, with enough of them to limit noise.

---

Q: [Ch3 Brier Score / Skill scores] Why use skill to interpret results but reward forecasters on the Brier score itself?
A: Converting to a skill score can lose propriety.
Extra: Where possible, fix the reference base rate before outcomes are known.

---

Q: [Ch3 Breaking Down Forecasts / Chain] Success needs three steps, each 80% likely given that the earlier ones succeeded. What is the overall chance?
A: 0.8³ ≈ 51%
Extra: Every added uncertain required step lowers the chance that all succeed.

---

Q: [Ch3 Breaking Down Forecasts / Conditional steps] In a chain, why ask for P(launch | approval) rather than P(launch) on its own?
A: Each later chance must reflect that the earlier steps succeeded.
Extra: Multiplying unconditional chances is wrong when the steps are dependent.

---

Q: [Ch3 Breaking Down Forecasts / Routes] A goal can be reached by route A (30%) or route B (20%), and both cannot happen. What is the overall chance?
A: 30% + 20% = 50%
Extra: If routes can both happen, adding them double-counts the overlap.

---

Q: [Ch3 Breaking Down Forecasts / Decision impact] A project gains 100 on success and loses 150 on failure. Why does correcting its chance from 80% to 51% matter?
A: Expected value changes from +50 to about −22, which can reverse the decision.
Extra: A better probability matters most when it crosses a decision threshold.

---

Q: [Ch3 Breaking Down Forecasts / Missing pieces] Your breakdown has careful step estimates. How could its total still be badly wrong?
A: It may omit a required step or a route to success.
Extra: Compare the total with a base rate as an outside check.

---

Q: [Ch3 Combining Forecasts / Why averaging helps] Two forecasts say 60% and 90%, and the event happens. How does the averaged forecast's penalty compare with their mean penalty?
A: It is lower: 0.0625 versus 0.085.
Extra: Squaring makes the average forecast's penalty no worse than the mean penalty, and strictly better when forecasts differ.

---

Q: [Ch3 Combining Forecasts / Limit of averaging] Must an average of forecasts beat the best individual forecaster?
A: No. It is only guaranteed to do no worse than their mean Brier score.
Extra: In the 60% and 90% case where the event happens, the 90% forecaster beats the average.

---

Q: [Ch3 Combining Forecasts / Shared error] Three people separately forecast from the same flawed report. Why might averaging not fix the result?
A: Averaging does not remove a mistake they all share.
Extra: Making forecasts separately helps, but shared sources can still produce correlated errors.
