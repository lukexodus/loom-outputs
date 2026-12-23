---
deck: Learning::machine_learning
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Bias–Variance · Contrast] Bias and variance both involve the average prediction over training sets. What is that average compared with in each?

A: Bias compares the average with the truth. Variance compares each training set's prediction with the average.

Extra: A model can be very stable and consistently wrong (low variance, high bias).

---

Q: [Ch04 / Bias–Variance · Transfer] At one input the truth is 10 and noise variance is 1. Two equally likely training sets give predictions 7 and 11. What is the expected squared error against a fresh label?

A: $1 + 1 + 4 = 6$ (noise + bias² + variance).

Extra: The average prediction is 9, so bias is $-1$, and each prediction sits 2 away from that average.

---

Q: [Ch04 / Bias–Variance · Causal] Why do the cross terms vanish when noise + (truth − average) + (average − prediction) is squared and averaged?

A: Noise has mean zero and is independent of training, the bias term is a constant, and the deviation from the average prediction has mean zero.

Extra: If evaluation noise depends on the training data, the noise–prediction cross term need not vanish.

---

Q: [Ch04 / Bias–Variance · Boundary] You measure one trained model's test error. Why can't you read its "variance" from that number?

A: Variance describes how predictions change across training sets, and one trained model comes from only one.

Extra: The decomposition is about the learning procedure averaged over training sets.

---

Q: [Ch04 / Bias–Variance · Boundary] Can the additive noise + bias² + variance split shown for squared loss be applied unchanged to 0-1 loss?

A: No. The derivation relies on expanding a square.

Extra: The flexibility intuition can still help for classification, but this identity does not carry over.

---

Q: [Ch04 / Bias–Variance · Boundary] In what sense can "irreducible" noise become smaller?

A: By adding inputs that explain some of the label's scatter.

Extra: Noise is irreducible relative to the inputs you currently have; more rows of the same inputs do not remove it.

---

Q: [Ch04 / Bias–Variance · Transfer] A straight-line model is fitted to a strongly curved truth. Which error component will many more rows fail to remove?

A: Bias.

Extra: More data usually steadies the fitted line, but it remains a line.

---

Q: [Ch04 / Bias–Variance · Causal] Why does increasing $k$ in k-NN typically trade variance for bias?

A: Averaging more labels damps their noise, but brings in neighbors farther from the query.

Extra: This is a typical tendency; if the truth is flat over the wider neighborhood, bias need not rise.

---

Q: [Ch04 / Validation · Contrast] What job separates validation data from test data?

A: Validation data helps make choices. Test data estimates performance after all choices are final.

Extra: Once a test score changes a choice, that set has started acting as validation data.

---

Q: [Ch04 / Cross-Validation · Transfer] You run 5-fold CV on 1,000 development rows. How many rows fit each fold model, and how many fit the model you ship?

A: 800 for each fold model and 1,000 for the final model.

Extra: CV selects the setting; you then refit that setting on all development data.

---

Q: [Ch04 / Cross-Validation · Causal] Why should all candidate settings use the same folds?

A: So score differences reflect the candidates more than differences in the data split.

Extra: Shared folds reduce split-related noise in the comparison but do not eliminate uncertainty.

---

Q: [Ch04 / Cross-Validation · Causal] Why is the winning CV score usually optimistic as an estimate of expected performance?

A: It was picked for being the best, so favorable chance variation helped decide the winner.

Extra: Report from data that played no part in the choice.

---

Q: [Ch04 / Cross-Validation · Transfer] A pipeline standardizes all development rows and then runs CV. What is leaking?

A: Validation-fold means and spreads are influencing how the training rows are transformed.

Extra: Fit the scaler, and any feature selector, inside each training fold only.

---

Q: [Ch04 / Splitting · Transfer] Each patient contributes many rows and the model must work on new patients. How should folds be formed?

A: Keep all of a patient's rows in the same fold.

Extra: Random row splits let the model be validated on people it has already seen.

---

Q: [Ch04 / Splitting · Transfer] A model will forecast next month from past records. Why is a shuffled split misleading?

A: It can train on the future and validate on the past.

Extra: Use splits where training data precedes validation data, matching deployment.

---

Q: [Ch04 / Learning Curves · Contrast] What goes on the horizontal axis of a learning curve, as opposed to a plot of CV score against polynomial degree?

A: A learning curve uses the number of training rows; the other uses model flexibility (degree).

Extra: The first asks whether more data may help; the second asks which complexity to choose.

---

Q: [Ch04 / Learning Curves · Transfer] Training and validation errors have both leveled off close together at an unacceptably high value. What should you try before collecting more rows?

A: A more flexible model or more informative features.

Extra: This pattern suggests bias or missing information, which more of the same data is unlikely to fix.

---

Q: [Ch04 / Ridge · Causal] Why must $\lambda$ not be chosen by training error?

A: Training error would favor the least penalty, since raising $\lambda$ never lowers training RSS.

Extra: Choose $\lambda$ on validation folds, where generalization can be compared.

---

Q: [Ch04 / Ridge · Transfer] For one centered feature, $S_{xx}=10$, the least-squares weight is 4 and $\lambda=10$. What is the ridge weight for RSS $+\ \lambda w^2$?

A: $4 \times \frac{10}{10+10} = 2$.

Extra: The shrink factor is $S_{xx}/(S_{xx}+\lambda)$, so a feature with more spread is shrunk less at the same $\lambda$.

---

Q: [Ch04 / Ridge · Causal] Why does $\lambda>0$ give a unique ridge solution even when two feature columns are identical?

A: $X^\top X+\lambda I$ is positive definite, so it is invertible.

Extra: The penalty adds curvature in directions where the data alone cannot distinguish weight vectors.

---

Q: [Ch04 / Ridge · Transfer] A loss is $\frac1n\text{RSS}+\lambda'\lVert w\rVert^2$ with $n=200$ and $\lambda'=0.05$. Which $\lambda$ matches it in RSS $+\ \lambda\lVert w\rVert^2$?

A: $\lambda = n\lambda' = 10$.

Extra: Check sum versus mean scaling before comparing $\lambda$ across libraries or dataset sizes.

---

Q: [Ch04 / Ridge · Boundary] Why leave the intercept unpenalized?

A: Penalizing it would pull the model's baseline toward zero, making the fit depend on where the target's origin is.

Extra: With centered data, solve for $w$ first and recover $b=\bar y-\bar x\cdot w$.

---

Q: [Ch04 / Ridge · Causal] Why can changing a feature from meters to millimeters change ridge predictions?

A: Its weight becomes 1,000 times smaller for the same effect, so the penalty on it is far weaker.

Extra: Standardize using training statistics so the penalty does not depend on arbitrary units.

---

Q: [Ch04 / Ridge · Causal] Gradient descent was stable on ridge, but diverges after $\lambda$ is increased. Why can this happen?

A: The penalty steepens the loss surface, which lowers the largest safe learning rate.

Extra: Reduce the learning rate as $\lambda$ grows.

---

Q: [Ch04 / L1 vs L2 · Contrast] Why can L1 hold a weight at exactly zero when a squared penalty typically cannot?

A: L1 has a kink with a range of slopes at zero; the squared penalty has zero slope there.

Extra: L1 can absorb a range of data gradients, while L2 offers no resistance at exactly zero.

---

Q: [Ch04 / Soft-Threshold · Transfer] Evaluate $S(-2.5,\,1)$ and $S(0.8,\,1)$.

A: $-1.5$ and $0$.

Extra: Move toward zero by $\lambda$, and stop at zero rather than crossing it.

---

Q: [Ch04 / Soft-Threshold · Boundary] When can lasso with loss $\frac{1}{2n}\lVert y-Xw\rVert^2+\lambda\lVert w\rVert_1$ be solved by thresholding each $c_j=\frac1n x_j^\top y$ once?

A: When $\frac1nX^\top X=I$.

Extra: With correlated features, changing one weight changes what the others should be.

---

Q: [Ch04 / Coordinate Descent · Causal] Why must $\rho_j$ exclude feature $j$'s own current contribution?

A: The update solves for that whole weight again, holding only the other weights fixed.

Extra: Here $\rho_j=\frac1n x_j^\top(y-Xw+x_jw_j)$ and $z_j=\frac1n x_j^\top x_j$.

---

Q: [Ch04 / Coordinate Descent · Transfer] The code maintains `r = y - Xw`. After `w[j]` changes from `old` to `new`, what update keeps `r` correct?

A: `r -= X[:, j] * (new - old)`

Extra: This costs one column operation instead of recomputing all of `Xw`.

---

Q: [Ch04 / Optimality Check · Transfer] With $\lambda=0.5$, a zero weight has $g_j=\frac1n x_j^\top r=0.8$. Is the solution optimal?

A: No. A zero weight requires $|g_j|\le\lambda$.

Extra: A tiny change per sweep can hide this when features are highly correlated, so check the conditions directly.

---

Q: [Ch04 / Regularization Path · Transfer] For centered data, $\frac1nX^\top y=(0.4,\,-1.5,\,0.9)$. At what $\lambda$ should a lasso path start under the $\frac{1}{2n}$ loss?

A: $\lambda_{\max}=1.5$, the largest absolute entry.

Extra: All weights are zero there; decrease $\lambda$ and warm-start each fit from the previous one.

---

Q: [Ch04 / Feature Selection · Boundary] Lasso gives a feature zero weight. What can you conclude?

A: Only that this fit, with this sample, feature set, scaling and $\lambda$, did not use it.

Extra: A correlated feature may be carrying the same information.

---

Q: [Ch04 / Feature Selection · Transfer] You want to report which features matter, not just predict well. What check should you add to cross-validated lasso?

A: Refit across subsamples and record how often each feature is selected.

Extra: The best-predicting $\lambda$ need not recover the true feature set, and stable selection is not proof of causation.
