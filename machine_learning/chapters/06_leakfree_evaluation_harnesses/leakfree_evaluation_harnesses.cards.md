---
deck: Learning::machine_learning
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Thresholds] Why can lowering the flagging threshold never reduce recall on a fixed set of scored rows?
A: Every row already flagged stays flagged, so TP cannot fall, while the number of real positives stays fixed.
Extra: Precision has no such guarantee, because its denominator also changes.

---

Q: [Ch06 / Precision] You lower the threshold and precision rises. What must be true of the newly flagged rows?
A: Their share of positives is higher than the precision you had before.
Extra: Precision is a ratio, so adding a better-than-average batch pulls it up.

---

Q: [Ch06 / Cost-Based Threshold] A false block costs 10 and a missed fraud costs 190. With calibrated probabilities, above what fraud probability should you flag?
A: $10/(10+190)=0.05$
Extra: This assumes correct decisions cost nothing and each error type has a constant cost.

---

Q: [Ch06 / Total Cost] A missed fraud costs 200 and a false alarm costs 5. Threshold A gives FN = 4 and FP = 30. Threshold B gives FN = 2 and FP = 150. Which is cheaper?
A: A, at 950 against 1150 for B.
Extra: B avoids two misses worth 400 but adds false alarms worth 600.

---

Q: [Ch06 / Prevalence] In 10,000 transactions, 100 are fraud. A model has recall 0.80 and false positive rate 0.01. Roughly what is its precision?
A: About 0.45 (80 TP and 99 FP).
Extra: A small error rate on a very large negative class can still outnumber the true positives.

---

Q: [Ch06 / AUC] Positives score 0.9 and 0.4. Negatives score 0.4 and 0.1. What is the AUC?
A: 0.875 (3.5 of 4 pairs).
Extra: A tied positive-negative pair counts as half correct.

---

Q: [Ch06 / Ranking vs Calibration] You square every predicted probability. What happens to AUC?
A: It does not change.
Extra: Squaring preserves order on [0, 1], although it changes what the scores claim as probabilities.

---

Q: [Ch06 / Calibration Boundary] A model gives every case the base rate as its probability. What does it show about calibration versus discrimination?
A: It can be calibrated overall while having no ability to separate the classes (AUC = 0.5).
Extra: Calibration checks probability values against frequencies, not who ranks above whom.

---

Q: [Ch06 / Leakage Definition] What comparison decides whether information used in an evaluation is a leak?
A: Whether deployment would have that information at the moment of prediction.
Extra: A column can exist in the historical table and still arrive too late to be used.

---

Q: [Ch06 / Target Leakage] A churn model uses "number of retention-team calls", logged after a customer asks to cancel. It predicts before any request. What kind of leak is this?
A: Target leakage.
Extra: The feature is a consequence of the outcome being predicted.

---

Q: [Ch06 / Cross-Validation and Leakage] Why does averaging more folds not remove a leak built into the feature table?
A: Every fold carries the same bias, so the average keeps it.
Extra: Averaging can reduce noise, but it cannot cancel an error that all folds share.

---

Q: [Ch06 / Preprocessing Contamination] Columns are selected using labels from all rows, then cross-validation is run on pure noise. Why can the score be far above chance?
A: The columns were chosen partly for matching the validation labels by chance.
Extra: Feature selection is a fitting step, so it belongs inside each training fold.

---

Q: [Ch06 / Pipelines] A scaler recomputes its mean from each batch passed to `predict`. Which harness invariant does this break?
A: Only `fit` may learn state, and only from training rows. `predict` applies stored state unchanged.
Extra: Otherwise a row's prediction can depend on which other rows are scored with it.

---

Q: [Ch06 / Group Split] When do repeated rows from one patient call for splitting by patient?
A: When the model must work on patients it has not seen.
Extra: A row-wise split lets the model score well by recognising the patient.

---

Q: [Ch06 / Time Split] Why can a shuffled split look far better than real forecasting performance?
A: It lets the model train on information from after the rows it is tested on.
Extra: The splitter should preserve what would have been known at prediction time.

---

Q: [Ch06 / Stratify vs Group] When is stratifying by class enough on its own to address a rare class in splitting?
A: When rows are unrelated and no group or time structure has to be respected.
Extra: Stratification controls class proportions, not who or when appears on each side.

---

Q: [Ch06 / Shuffled-Label Test] Why can a row-level shuffled-label test pass even though a group leak gives a near-perfect real score?
A: Shuffling rows breaks the link between entity and label that the leak exploits.
Extra: A passed shuffle test rules out only some kinds of label leak.

---

Q: [Ch06 / Shuffled-Label Test] Why must the shuffled-label test start from data not yet processed with the real labels?
A: Every label-dependent step must be rerun on the shuffled labels for the test to exercise it.
Extra: Otherwise the test skips the very step that may leak.

---

Q: [Ch06 / Selection Optimism] Each configuration's validation score is unbiased on its own. Why is the winner's score still optimistic on average?
A: Picking the maximum favours configurations whose noise happened to be positive.
Extra: Fewer validation rows or more similar-quality candidates tend to enlarge the effect.

---

Q: [Ch06 / Nested CV] What are the separate jobs of the inner and outer loops?
A: The inner loop chooses a configuration, and the outer loop scores that way of choosing on rows it did not use.
Extra: The result estimates the tune-and-fit procedure, not one particular fitted model.

---

Q: [Ch06 / Nested CV Boundary] After seeing outer-fold scores, you drop a model family and rerun. Why is the new nested score no longer clean?
A: The outer rows influenced a choice, so they have become selection data.
Extra: Choices made outside the nested procedure are not accounted for by it.

---

Q: [Ch06 / Sealed Test Set] You check the test set, adjust the threshold and check again. What is the second score now?
A: A validation score, not a test score.
Extra: Freeze features, model and threshold before the single test look.

---

Q: [Ch06 / Confidence Intervals] What does the "95%" in a 95% confidence interval describe?
A: The approximate long-run rate at which the interval-building procedure captures the true value.
Extra: The stated rate depends on the procedure's assumptions holding.

---

Q: [Ch06 / Paired Comparison] Why is a paired bootstrap often more precise than treating two models' scores on the same test set as independent?
A: Shared easy and hard rows move both scores together, and subtracting cancels much of that noise.
Extra: The gain comes from positive covariance between the two models' scores.

---

Q: [Ch06 / Bootstrap Units] A test set has 5,000 images from 200 patients. What should the bootstrap resample?
A: Patients, keeping each sampled patient's images together.
Extra: Treating related images as independent usually makes the interval too narrow.

---

Q: [Ch06 / Interpreting Differences] A paired interval for the AUC gap is [-0.01, 0.04]. What can you conclude about a difference?
A: A difference is not established, and equality is not proven either.
Extra: The interval includes zero but also includes gaps that might matter.

---

Q: [Ch06 / Fold Scores] Why should cross-validation fold scores not be treated as independent samples for a confidence interval?
A: Their training sets overlap, so the fitted models and their scores are related.
Extra: The usual independent-sample standard error can misstate the uncertainty.

---

Q: [Ch06 / Interval Boundary] A bootstrap resamples only the test predictions of one fitted model. Which modelling uncertainty is missing?
A: Variation from retraining the model.
Extra: The interval also does not repair leakage, distribution shift or test-set reuse.
