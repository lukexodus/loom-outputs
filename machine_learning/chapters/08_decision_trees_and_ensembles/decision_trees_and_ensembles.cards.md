---
deck: Learning::machine_learning
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Split Impurity] Why must child impurities be weighted by row count when scoring a cut?
A: Each child should count in proportion to the share of parent rows it receives.
Extra: A plain average lets a tiny pure child make a cut look far better than it is for most rows.

---

Q: [Ch08 / Information Gain] A node has 5 A and 5 B. A cut sends 2 A left, and 3 A plus 5 B right. What is the Gini decrease?
A: $0.5 - (0.2 \cdot 0 + 0.8 \cdot 0.46875) = 0.125$.
Extra: A plain average of the children would wrongly give about 0.266.

---

Q: [Ch08 / Zero-Gain Splits] On balanced XOR data, a cut on $x_1$ scores $\Delta = 0$. Why doesn't this show that $x_1$ is useless?
A: $x_1$ becomes informative once the rows are also split on $x_2$.
Extra: Greedy search scores one cut at a time, so a rule requiring $\Delta > 0$ would stop at this root.

---

Q: [Ch08 / Feature Scaling] Why does standardizing a feature leave the training partitions found by tree split search unchanged?
A: It preserves the order of the values, so the same groups of rows can be separated.
Extra: Nonlinear increasing transforms also preserve training partitions, but midpoint thresholds may then route unseen values differently.

---

Q: [Ch08 / Training vs Held-out] A cut has a large training $\Delta$. Why can predictions from that cut still do poorly on unseen rows?
A: The cut and its leaf predictions were chosen to fit the training labels, possibly by chance or through leakage.
Extra: Searching many thresholds gives noise many opportunities to look like signal.

---

Q: [Ch08 / Recursion] What guarantees that recursive tree growth ends on a finite dataset?
A: Every accepted split gives each child fewer rows than its parent.
Extra: This requires rejecting splits that leave one side empty.

---

Q: [Ch08 / Depth Selection] Why can't training error be used to choose `max_depth`?
A: Splitting a leaf never increases training error, so it cannot penalize harmful extra depth.
Extra: Choose depth on validation data and keep the final test set untouched.

---

Q: [Ch08 / Depth Limit] With `max_depth=4`, why can some leaves still sit at depth 2?
A: The setting is a ceiling, and each node stops independently.
Extra: A node can stop early because it is pure or has no allowed helpful split.

---

Q: [Ch08 / Tree Overfitting] A tree has 0.5% training error and 22% validation error. Which growth limits should you tune first?
A: Try a smaller maximum depth or a larger minimum leaf size.
Extra: The gap suggests memorization, and both limits reduce the tree's ability to isolate noisy rows.

---

Q: [Ch08 / Regression Leaves] Why does a regression leaf under squared loss predict the mean target?
A: The mean is the constant that minimizes the sum of squared errors.
Extra: A leaf holding targets 2, 4 and 9 therefore predicts 5.

---

Q: [Ch08 / Regression Split Score] Why can $\text{SSE}_L + \text{SSE}_R$ be added without row-fraction weights?
A: SSE is a total over rows, so each child's size is already reflected in it.
Extra: Gini and entropy are per-node proportions and need explicit weighting.

---

Q: [Ch08 / Extrapolation] A mean-leaf regression tree trained on targets from 10 to 50 gets an input far beyond the training range. What limits its prediction?
A: It must lie between 10 and 50.
Extra: This need not hold for linear leaves or for boosted sums of trees.

---

Q: [Ch08 / Tree Instability] Why can changing a few training rows reshape a whole tree?
A: They can flip a near-tied early split, which changes the rows seen by every descendant.
Extra: Hard, nested choices produce high variance, while wide split margins make the structure more stable.

---

Q: [Ch08 / Forest Variance] With $\rho=0.25$, $\sigma^2=4$ and $B=100$, what is the variance of the averaged prediction?
A: $\rho\sigma^2 + (1-\rho)\sigma^2/B = 1.03$.
Extra: The floor is 1, so adding more trees can remove at most 0.03 here (assuming equal variances and pairwise correlations).

---

Q: [Ch08 / Bagging Bias] Why doesn't adding more bagged trees reduce bias?
A: The expected prediction of the average is the same for every number of trees.
Extra: Averaging reduces only the part of variance that is not shared between trees.

---

Q: [Ch08 / Bagging Fit] Why does bagging help deep trees more than a stable learner such as ordinary linear regression?
A: Deep trees vary much more across bootstrap samples, leaving more variance to average away.
Extra: The best candidates for bagging are unstable learners with low bias.

---

Q: [Ch08 / Bagging vs Random Forest] What extra source of randomness does a random forest add to bagged trees?
A: A fresh random subset of $m$ features at every split.
Extra: The subset is drawn per split, not once per tree.

---

Q: [Ch08 / Choosing m] Why can making $m$ too small hurt a random forest even if it lowers tree correlation?
A: Individual trees may gain bias or variance because useful features are often unavailable at a split.
Extra: Forest performance depends on both tree correlation and individual tree quality.

---

Q: [Ch08 / OOB Small Forests] Why can the OOB estimate be pessimistic when a forest has few trees?
A: Each row is scored by only the roughly 37% of trees that did not draw it.
Extra: The smaller voting group is noisier than the full forest.

---

Q: [Ch08 / OOB Boundary] A dataset has several rows per patient. Why can OOB error be optimistic for predicting new patients?
A: A tree that omits one row may have trained on other rows from the same patient.
Extra: Use validation that holds out whole patients.

---

Q: [Ch08 / Boosting Targets] Under $\tfrac12(y-F)^2$ loss, what does the next boosted tree fit?
A: The residual $y-F$ from the current ensemble.
Extra: This is the negative gradient with respect to the prediction, so it changes after every round.

---

Q: [Ch08 / Boosting vs Bagging] Why is adding trees riskier in boosting than in bagging?
A: Each boosting tree further changes the fit to the training data, while bagging averages more independently randomized fits.
Extra: If training loss falls while validation loss rises, keep fewer boosting rounds.

---

Q: [Ch08 / Learning Rate] If you lower the boosting learning rate $\eta$, what should you expect to change about the number of rounds?
A: You will likely need more rounds.
Extra: Each tree now makes a smaller correction, so tune the two settings together.

---

Q: [Ch08 / Boosting Stability] With residual-mean leaves, why can't training squared error rise when $0<\eta<2$?
A: A leaf with $n$ rows and mean residual $\bar r$ changes SSE by $-\eta(2-\eta)n\bar r^2 \le 0$.
Extra: This guarantees nothing about validation error.

---

Q: [Ch08 / Boosted Prediction] A boosting implementation returns the raw sum of its tree outputs. Which two pieces of the model may be missing?
A: The initial prediction $F_0$ and the learning rate $\eta$.
Extra: With constant $\eta$, prediction is $F_0 + \eta\sum_m \text{tree}_m(x)$.

---

Q: [Ch08 / Log-Odds] In boosted binary classification, why must $F(x)$ pass through a sigmoid before being read as a probability?
A: $F(x)$ is a log-odds score, which can take any real value.
Extra: Trees add in log-odds space, and $p=\sigma(F)$.

---

Q: [Ch08 / Newton Leaf] Rows in one leaf have residuals 0.5 and 0.1 with curvatures 0.25 and 0.09. What is the unregularized leaf value?
A: $0.6/0.34 \approx 1.76$.
Extra: Sum first and divide once, because averaging the two ratios solves a different calculation.

---

Q: [Ch08 / Leaf Instability] Why can a confidently wrong prediction produce a very large classification leaf value?
A: The residual is near $\pm1$ while the curvature $p(1-p)$ is near zero.
Extra: A positive $\lambda$ in $\sum r/(\sum h+\lambda)$ limits the step, and suspicious labels deserve a check.

---

Q: [Ch08 / Impurity vs Permutation] How does the evidence used by permutation importance differ from that used by impurity importance?
A: Permutation measures score loss after shuffling a column, while impurity importance totals training split gains.
Extra: Permutation can use held-out rows and does not refit the model.

---

Q: [Ch08 / Cardinality Bias] Why can impurity importance favor a noise column with many distinct values?
A: It offers more thresholds, giving more chances to find an apparently useful split.
Extra: The credit comes from training rows, so it need not reflect generalization.

---

Q: [Ch08 / Correlated Features] Two near-duplicate features each show almost no permutation importance. What should you test next?
A: Shuffle them together as a group.
Extra: Either intact column can cover for the other when only one is shuffled.

---

Q: [Ch08 / Leakage Audit] Why might held-out permutation importance fail to reveal a leaked feature?
A: The leak can exist in the held-out rows too, so the feature simply appears valuable.
Extra: Check where the value comes from and whether it is available at prediction time.

---

Q: [Ch08 / Importance vs Causation] A model relies heavily on a feature. Why doesn't that show changing the feature would change the real outcome?
A: Importance measures the model's reliance, not a causal effect.
Extra: The feature may be a proxy for a confounder or a consequence of the outcome.
