---
deck: Learning::machine_learning
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Row unit] A hospital wants to predict, at each discharge, whether that stay will be followed by readmission. Patients can be discharged many times. What should one row represent?
A: One discharge (one hospital stay), not one patient.
Extra: The row unit must match what each prediction is about, or features and targets get attached to the wrong moment.

---

Q: [Ch1 / Feature availability] You predict loan default at approval time. Why can't you use "number of collection calls" as a feature, even though it predicts default very well?
A: It is not known at approval time (a_ij > t_i).
Extra: Later information can look impressive on past data but be unusable for new applicants.

---

Q: [Ch1 / Prediction vs cause] Ice-cream sales help predict drownings. Why doesn't it follow that restricting sales would reduce drownings?
A: A shared cause, such as hot weather, can drive both.
Extra: Prediction uses association. An intervention claim needs evidence about what changes when you act.

---

Q: [Ch1 / Supervised vs unsupervised] You have customer purchase records and want to discover natural groups, with no group labels recorded. Which kind of learning is this, and what tells you?
A: Unsupervised, because there is no target to predict.
Extra: If a known label per row were being predicted, it would be supervised.

---

Q: [Ch1 / Loss vs empirical risk] What is the difference between loss and empirical risk?
A: Loss prices one miss. Empirical risk averages that loss over the recorded rows.
Extra: Risks are comparable only under the same loss on the same rows.

---

Q: [Ch1 / Squared loss] Why is the best constant under squared loss the mean?
A: Each row's pull grows with its miss, and the pulls cancel exactly at the mean.
Extra: The derivative of average squared loss is −2 × (average of y − c), which is zero when c is the mean.

---

Q: [Ch1 / Absolute loss] The largest target value moves much farther upward. Why does the best constant under absolute loss stay put?
A: That row still pulls upward with the same strength, so the balance of rows above and below is unchanged.
Extra: This holds while the value stays on the same side of the median.

---

Q: [Ch1 / Loss changes ranking] On four rows, model A has absolute errors 3, 3, 3, 3 and model B has 0, 0, 0, 8. Which wins under mean absolute loss, and which under mean squared loss?
A: B wins under absolute loss (2 vs 3). A wins under squared loss (9 vs 16).
Extra: Squaring penalizes the single large miss much more heavily, so choose the loss from the real cost of errors.

---

Q: [Ch1 / Asymmetric loss] Under-forecasting demand costs three times as much per unit as over-forecasting. Why shouldn't you automatically use the median as the baseline?
A: The median is optimal when both directions cost the same per unit. Here the best constant shifts upward.
Extra: With these linear costs, it is the 0.75 quantile.

---

Q: [Ch1 / Baseline] A model has test risk 4.1, while the training-fitted best constant scores 4.0 under the same loss on the same rows. What can you conclude?
A: There is no evidence here that the model's use of features improves on ignoring them.
Extra: This does not prove the features are useless. The learner or its settings may be poor, and small gaps can be noise.

---

Q: [Ch1 / k-NN fit vs predict] A k-NN system stores a million rows and must answer each request very quickly. Where is the main cost?
A: In `predict`, which computes distances from the query to the stored rows.
Extra: A cheap `fit` that only stores data does not mean a cheap model to serve.

---

Q: [Ch1 / k-NN shapes] A pairwise difference array has shape (m, n, d). Which axis do you reduce to get distances, and along which remaining axis do you select neighbours?
A: Reduce the feature axis d to get (m, n), then select along the stored-row axis n to get (m, k).
Extra: Each query needs its own neighbours, so the m axis is never mixed.

---

Q: [Ch1 / k-NN scaling] Why can changing income from thousands of pesos to pesos change a k-NN prediction when no person has changed?
A: Income differences become numerically 1,000 times larger and can dominate the distance, changing who counts as a neighbour.
Extra: Units act as implicit feature weights unless you set the scaling deliberately.

---

Q: [Ch1 / Query scaling] Why should queries be standardized with the stored training mean and standard deviation, not those of the query batch?
A: Queries and stored rows must be measured on the same ruler.
Extra: Otherwise one query's prediction can change just because different queries share its batch.

---

Q: [Ch1 / Irrelevant features] Why can adding many unrelated columns make k-NN worse, even if every column is correctly scaled?
A: Their differences add to the distance and can drown out the columns that determine similarity.
Extra: Scaling fixes unit imbalance, not relevance.

---

Q: [Ch1 / Meaningless queries] k-NN returns an age prediction for a query with age-unrelated, impossible sensor readings. Why is the output no sign of reliability?
A: There are always k nearest stored rows, even when all of them are very far away.
Extra: Validate inputs and inspect neighbour distances.

---

Q: [Ch1 / Training error] Why does 1-NN's zero training error say little about its quality?
A: Each training row can retrieve itself and copy its own target.
Extra: It can score zero on coin flips. This assumes there are no identical inputs with conflicting targets.

---

Q: [Ch1 / Test error vs expected risk] What is the relationship between test error and expected risk R(f)?
A: R(f) is the average loss over new population cases. Test error is a finite-sample estimate of it.
Extra: The estimate is noisy, and it is unbiased only if the test rows are representative fresh draws that did not influence f.

---

Q: [Ch1 / Small vs large k] With n stored rows, what does uniform k-NN regression become at k = n, and what problem does this illustrate?
A: It predicts the training mean for every query, which is underfitting whenever features carry useful signal.
Extra: Smaller k gives more flexibility, usually with lower bias and higher variance.

---

Q: [Ch1 / Test-set size] Roughly how many times more independent test rows do you need to halve the standard error?
A: Four times as many.
Extra: Standard error shrinks like 1/√m, so extra precision gets increasingly expensive.

---

Q: [Ch1 / Selection optimism] You try 30 values of k and report the lowest test error. Why is that number optimistic?
A: The winner may have benefited from luck on those particular test rows.
Extra: Choose k using validation data taken from the training side, then score the chosen model on an untouched test set.

---

Q: [Ch1 / Group split] A model will serve new patients, but each patient has several similar scans. How should you split the data?
A: By patient, keeping all of one patient's scans on the same side.
Extra: Otherwise the test can reward recognizing a familiar patient instead of generalizing to a new one.

---

Q: [Ch1 / Time split] A model trained today will forecast next month's demand. Why is a random row split misleading?
A: It can train on later periods while testing on earlier ones, which deployment cannot do.
Extra: Train on the past and test on a later period, using only features available at forecast time.
