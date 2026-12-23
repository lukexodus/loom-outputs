---
deck: Learning::machine_learning
tags: [weave, ch05]
status: draft
---

Q: [Logistic Regression / Odds] A model reports odds of 4 for the positive class. What probability does that imply?
A: $p = 4/(1+4) = 0.8$.
Extra: Odds compare success to failure (4 to 1), while probability compares success to all outcomes.

---

Q: [Logistic Regression / Weight Meaning] Why does a weight $w_j$ have a constant multiplicative effect on the odds?
A: The score is the log-odds, so adding $w_j$ to it multiplies the odds by $e^{w_j}$.
Extra: This describes a one-unit increase in $x_j$ with all other model inputs held fixed.

---

Q: [Logistic Regression / Odds Transfer] A feature has weight $\ln 2$. A row starts at $p = 0.9$ and the feature rises by 1, with all else fixed. What is the new $p$?
A: Odds go from 9 to 18, so $p = 18/19 \approx 0.947$.
Extra: The same change would move $p = 0.5$ to about 0.667, so the probability step depends on the starting point.

---

Q: [Logistic Regression / Threshold Transfer] You predict positive only when $p \ge 0.8$. What score cutoff is equivalent?
A: $z \ge \ln(0.8/0.2) = \ln 4 \approx 1.386$.
Extra: The cutoff $z = 0$ applies only to the threshold $p = 0.5$.

---

Q: [Logistic Regression / vs Least Squares] Logistic regression and least squares on 0/1 labels both form a linear score. How does logistic regression treat that score differently?
A: It passes the score through a sigmoid and fits the weights by Bernoulli likelihood.
Extra: Least squares on 0/1 labels can predict values below 0 or above 1.

---

Q: [Logistic Regression / Decision Boundary] XOR data cannot be split using $x_1$ and $x_2$ alone. What change lets logistic regression separate it?
A: Add a suitable nonlinear feature, such as the product $x_1x_2$.
Extra: The boundary stays linear in the supplied features but can curve in the original inputs.

---

Q: [Cross-Entropy / Origin] Why does a 0/1 target with a predicted probability lead to cross-entropy loss?
A: Cross-entropy is the negative log of the Bernoulli likelihood of the observed labels.
Extra: Minimizing it is maximum likelihood, assuming the rows are conditionally independent given their inputs.

---

Q: [Cross-Entropy / Row Loss] A row has label $y = 0$ and predicted $p = P(y=1) = 0.8$. What is its loss?
A: $-\ln(0.2) \approx 1.609$.
Extra: The loss uses the probability assigned to what actually happened, here $1-p$.

---

Q: [Cross-Entropy / Gradient] In $\frac1n X^\top(p-y)$, what determines how strongly one row pushes on weight $w_j$?
A: The row's error $(p-y)$ multiplied by its input $x_j$.
Extra: A zero input gives that row no direct push on $w_j$, however wrong the prediction is.

---

Q: [Cross-Entropy / Sign Error] Your code computes $g = \frac1n X^\top(y-p)$ and updates $w \leftarrow w - \eta g$. What goes wrong?
A: The update steps up the loss gradient, so the loss rises for a small enough step.
Extra: Use $p-y$ with subtraction; $y-p$ belongs with gradient ascent on log-likelihood.

---

Q: [Cross-Entropy / Gradient Check] A finite-difference check is off by a factor equal to the number of rows $n$. What mismatch should you suspect?
A: One of the loss or gradient is summed over rows while the other is averaged.
Extra: Both must use the same reduction, because it rescales the derivative.

---

Q: [Cross-Entropy / Numerical Stability] Why replace `log(sigmoid(z))` with `-np.logaddexp(0, -z)`?
A: It avoids taking the log of a sigmoid that has underflowed to zero.
Extra: The matching stable form of $\ln(1-\sigma(z))$ is `-np.logaddexp(0, z)`.

---

Q: [Cross-Entropy / vs Squared Error] For $y=1$ and $p \approx 0.001$, why does cross-entropy correct the score far more strongly than squared error on the sigmoid output?
A: The squared-error gradient includes the factor $p(1-p)$, which is nearly zero here.
Extra: With respect to $z$, the cross-entropy gradient is just $p-y$, which is about $-1$.

---

Q: [Logistic Regression / Separable Data] Why does unpenalized logistic regression have no finite best weights on linearly separable data?
A: Once every row is strictly on the correct side, scaling the weights and intercept up lowers the loss further.
Extra: The loss approaches 0 but never reaches it with finite scores.

---

Q: [Regularization / Intercept] Why is the intercept usually left out of the L2 penalty?
A: It sets the baseline log-odds, and shrinking it would pull that baseline toward $p = 0.5$.
Extra: This matters most when the classes are imbalanced.

---

Q: [Regularization / Mini-Batches] The objective is mean data loss plus $\frac{\lambda}{2}\lVert w\rVert^2$. Why is dividing $\lambda w$ by the batch size wrong?
A: The penalty is not a sum over rows, so dividing it weakens the intended regularization.
Extra: Only the data gradient is averaged over the batch.

---

Q: [Preprocessing / Prediction] What happens if `predict` standardizes a single incoming row using that row's own mean and standard deviation across the batch?
A: The centered values all become zero and the standard deviation is zero, so the input information is lost.
Extra: Store the training mean and standard deviation and reuse them unchanged.

---

Q: [Optimization / Loss vs Accuracy] How can the training objective $J$ keep falling while training accuracy stays unchanged?
A: Probabilities or weight sizes can improve $J$ without any prediction crossing the threshold.
Extra: Accuracy is piecewise constant, so its zero slope almost everywhere gives gradient descent no direction.

---

Q: [Optimization / Convergence vs Generalization] A convex logistic model has converged on the training set. Why can it still perform poorly on new data?
A: Convergence only shows the training objective was optimized, not that the features or model generalize.
Extra: Judge generalization on held-out data.

---

Q: [Diagnostics / Weak Model] Your logistic classifier has converged but performs no better than a baseline. What should you question before the optimizer?
A: Whether the features carry usable information in a form a linear score can express.
Extra: More iterations cannot improve an objective that is already at its minimum.

---

Q: [Softmax / Competition] Why can raising one class's score, with the others fixed, lower every other class's probability?
A: All classes share one softmax denominator, which grows while their numerators stay fixed.
Extra: The probabilities must sum to 1.

---

Q: [Softmax / Stability Transfer] Scores are $[1000, 999]$. How do you compute softmax without overflow?
A: Subtract the maximum to get $[0, -1]$, then apply softmax, giving about $[0.731, 0.269]$.
Extra: Adding the same constant to every score leaves softmax unchanged.

---

Q: [Softmax / Gradient Direction] Under gradient descent on one example's cross-entropy, why does the true class's score go up?
A: Its error $p_k - y_k = p_k - 1$ is negative, and descent subtracts it.
Extra: Other classes have error $p_k > 0$, so their scores are pushed down.

---

Q: [Softmax / Two Classes] How does two-class softmax reduce to logistic regression?
A: $P(y=1) = \sigma(z_1 - z_0)$, so only the score difference acts as the binary score.
Extra: The two separate weight vectors are redundant because only $w_1 - w_0$ affects predictions.

---

Q: [Softmax / vs Independent Sigmoids] A photo can be tagged both "beach" and "sunset". Why is a single softmax over tags the wrong output?
A: Softmax assumes exactly one listed class is true, but these labels can co-occur.
Extra: Use an independent sigmoid for each tag in this multi-label case.

---

Q: [Softmax / Confidence] All class scores are doubled and they are not all tied. What happens to the predicted class and its probability?
A: The predicted class stays the same, while its probability increases.
Extra: Larger score gaps express more confidence but add no evidence that the prediction is correct.
