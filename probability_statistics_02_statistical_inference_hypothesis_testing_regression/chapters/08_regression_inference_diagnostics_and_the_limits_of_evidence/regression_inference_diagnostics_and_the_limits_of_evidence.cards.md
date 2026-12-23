---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Slope Wobble] An experiment is repeated on the same true line with the same $x$ values. Why does $b_1$ change while $\beta_1$ does not?

A: Fresh noise produces new $y$ values, so least squares fits a different line. $\beta_1$ belongs to the underlying process.

Extra: Refitting over many fresh noise draws and plotting every $b_1$ gives the slope's sampling distribution.

---

Q: [Ch08 / Study Design] Two studies have the same $n$ and noise level. Study A uses $x$ from 4 to 6; Study B spreads $x$ from 0 to 10. Which gives the steadier slope, and why?

A: Study B. Its larger $S_{xx}$ gives more leverage for pinning down the tilt, so noise moves the slope less.

Extra: This helps only if the straight-line model still holds across the wider range.

---

Q: [Ch08 / Sample Size] You quadruple $n$ while keeping the same noise and the same mix of $x$ values. What happens to the slope's standard error?

A: It roughly halves.

Extra: $S_{xx}$ grows about fourfold, and $\text{SE}(b_1)$ scales with $1/\sqrt{S_{xx}}$.

---

Q: [Ch08 / Precision vs Correctness] Repeated samples give tightly clustered slopes. Why can they all still be misleading?

A: If the model is wrong, the procedure can consistently settle on the wrong value.

Extra: A tight spread measures repeatability, not whether the model describes the signal.

---

Q: [Ch08 / Pairs vs Residual Bootstrap] A scatterplot's noise spread grows with $x$. Which bootstrap should you use for the slope's uncertainty?

A: The pairs bootstrap, assuming the rows are independent draws.

Extra: The residual bootstrap moves residuals to any $x$, which erases the changing spread.

---

Q: [Ch08 / Bootstrap Mechanics] Why must a pairs bootstrap draw its $n$ rows **with** replacement?

A: Drawing all $n$ without replacement only reorders the original data, so every refit gives the same slope.

Extra: Repeating some rows and omitting others is what creates variation between resamples.

---

Q: [Ch08 / Bootstrap vs Shuffle] Why do pairs-bootstrap slopes center near the observed slope, while shuffled-$y$ slopes center near 0?

A: The pairs bootstrap preserves each $(x_i, y_i)$ link; shuffling deliberately breaks it.

Extra: The bootstrap measures uncertainty in the slope; the shuffle shows what slopes arise under no association.

---

Q: [Ch08 / Grouped Resampling] Your regression has 600 students from 20 classrooms, and classmates tend to score alike. What should you resample for a bootstrap?

A: Whole classrooms, with replacement.

Extra: Resampling students as independent rows overstates the information and usually understates uncertainty.

---

Q: [Ch08 / Regression Table] As you collect more data from the same process, why can $\text{SE}(b)$ shrink while $s$ stays about the same?

A: $s$ estimates the noise around the line; $\text{SE}(b)$ measures uncertainty in the slope, which more information reduces.

Extra: $\text{SE}(b)=s/\sqrt{S_{xx}}$, and $S_{xx}$ accumulates as rows are added.

---

Q: [Ch08 / Slope Interval] A regression gives $b=3.0$, $\text{SE}(b)=1.2$ and $t^*=2.0$. Which true slopes are compatible with the data at this confidence level?

A: About $0.6$ to $5.4$.

Extra: $b\pm t^*\text{SE}(b)=3.0\pm2.4$, provided the model assumptions are reasonable.

---

Q: [Ch08 / Stars vs Importance] A slope has three stars, but each extra study hour predicts only 0.02 more points on a 100-point exam. What do the stars fail to show?

A: That the effect is large enough to matter.

Extra: A very small SE can make a tiny slope clearly distinguishable from zero.

---

Q: [Ch08 / No Star] A slope estimate is 5 with a 95% interval from $-1$ to $11$. Why is "there is no effect" an unjustified conclusion?

A: The interval includes zero but also includes substantial positive slopes.

Extra: A nonsignificant result can reflect too little precision, not a zero effect.

---

Q: [Ch08 / Mean vs New Point] A customer asks how long **their** next 10 km delivery might take. Which interval answers this: mean-response or prediction?

A: The prediction interval.

Extra: A mean-response interval concerns the average of all 10 km deliveries, not one outcome.

---

Q: [Ch08 / Prediction Floor] Why can't unlimited data shrink a prediction interval to zero width?

A: A new outcome still has its own noise, even if the true line is known.

Extra: This is the extra **1** under the square root in the prediction-interval formula.

---

Q: [Ch08 / Distance from the Mean] Why do regression intervals widen as $x_0$ moves away from $\bar{x}$?

A: An error in the slope produces a larger error in the line's height farther from the center.

Extra: Outside the observed range, model failure adds a risk that the widening interval does not cover.

---

Q: [Ch08 / Inner Band] Most observed points fall outside a narrow 95% mean-response band. Why is this not by itself a problem?

A: The band is meant to cover the mean at a given $x$, not individual observations.

Extra: With more data the mean band can become very narrow while the points stay just as scattered.

---

Q: [Ch08 / Normality and Prediction] Why does a prediction interval remain sensitive to the noise distribution's shape even with a large sample?

A: It concerns one new noise draw, so there is no averaging to smooth out skew or heavy tails.

Extra: The mean-response interval benefits from averaging in the estimate; a single future outcome does not.

---

Q: [Ch08 / Pointwise Bands] A plot shows a pointwise 95% mean-response band. Why can't you claim 95% confidence that it contains the true line at every $x$ simultaneously?

A: The 95% guarantee applies to one chosen $x$ at a time.

Extra: Covering the whole line at once requires a wider simultaneous band.

---

Q: [Ch08 / Curved Residuals] A model has $R^2=0.96$, but its residuals form a clear U shape. Which assumption is in doubt?

A: The straight-line signal.

Extra: High $R^2$ can accompany the wrong shape; try a term or transform, then check the residuals again.

---

Q: [Ch08 / Funnel Residuals] Residuals spread into a funnel as fitted values rise. Why are the usual prediction intervals untrustworthy?

A: They assume one noise spread everywhere, so they can be too wide in quiet regions and too narrow in noisy ones.

Extra: A log transform may help, but it changes the scale on which the results are interpreted.

---

Q: [Ch08 / Leverage vs Influence] A point has a far-off $x$ but lies almost exactly on the line fitted without it. How would you classify its leverage and its influence on the line?

A: High leverage, but little influence.

Extra: Leverage is unusual position in $x$; influence is how much the fit changes because of the point.

---

Q: [Ch08 / Hidden Influence] Why can a highly influential point have a small residual?

A: With high leverage, it can pull the fitted line toward itself.

Extra: Compare the fits with and without the point instead of relying on its residual.

---

Q: [Ch08 / Suspect Point] One verified, far-off observation reverses the slope's sign. How should you report the result?

A: Show the fits with and without it, and state that the conclusion depends on that point.

Extra: Being influential is not a reason to delete it; more data in the unsampled gap would help settle the question.

---

Q: [Ch08 / Independence] A study records 20 patients 10 times each and analyzes 200 independent rows. Why are its p-values suspect?

A: Measurements from the same patient are related, so the rows are not 200 independent pieces of evidence.

Extra: Ask how rows were collected before reading p-values; use an analysis that respects patient clusters.

---

Q: [Ch08 / Training Fit] You add a column of random numbers and training SSE falls. Why is this not evidence that the column helps predict?

A: An added column gives least squares more freedom to fit accidents in the training rows.

Extra: Training SSE cannot rise when a column is added to a nested least-squares model fitted on the same rows.

---

Q: [Ch08 / Winner Selection] You test 50 predictors and report only the best one with its ordinary $p=0.02$. Why does that p-value overstate the evidence?

A: It treats the predictor as chosen in advance and ignores the 50 chances to find a lucky winner.

Extra: A correction or a search-redone test must account for the whole search, including any other choices tried.

---

Q: [Ch08 / Holdout Reuse] You check the holdout rows, revise the model, then score it on those rows again. Why is the second score no longer a clean test?

A: The holdout rows helped choose the revised model.

Extra: Ask: did these rows help choose what I am now testing on them?

---

Q: [Ch08 / Holdout Splitting] Each patient has many visits, and you randomly split individual visits into training and holdout sets. Why can holdout performance look too good for new patients?

A: The same patients appear on both sides, so the holdout rows are not truly new cases.

Extra: Split by patient when the goal is to predict for unseen patients.

---

Q: [Ch08 / Assignment vs Sampling] Volunteers are randomly assigned to two treatments. What is the key limit on the resulting causal claim?

A: Its reach: the effect need not generalize beyond people like those volunteers.

Extra: Random assignment supports causation; random sampling supports generalizing to a population.

---

Q: [Ch08 / Confounding] Why can an observational study with a million rows still fail to establish causation?

A: More rows reduce chance variation but do not remove confounding.

Extra: A narrow interval can be centered on a biased association.

---

Q: [Ch08 / Meaning of p] A test gives $p=0.03$. Why is it wrong to say the null hypothesis has a 3% probability of being true?

A: The p-value is calculated assuming the null is true, so it is not the probability of that assumption.

Extra: It is the probability of a result at least as extreme as the observed one under the null model.

---

Q: [Ch08 / Planned Analysis] Why does fixing the outcome and analysis before seeing data make the stated error rate more trustworthy?

A: It prevents the data from steering hidden choices toward an impressive result.

Extra: Outcomes or subgroups explored afterward need correction or fresh confirmation.

---

Q: [Ch08 / Broken Randomization] A randomized trial loses many more participants from one arm than the other. Why can the comparison of those remaining be biased?

A: The reasons for leaving may make the remaining groups differ in ways unrelated to chance.

Extra: Random assignment balances the groups at the start, not necessarily after uneven drop-out.

---

Q: [Ch08 / Limitations Statement] A report states, "Participants were volunteers, so we cannot generalize to all adults." What element is still missing from this limitations statement?

A: The evidence that would change the verdict, such as a replication in a random sample of adults.

Extra: A complete limitation links the limit, the blocked claim and the evidence needed.
