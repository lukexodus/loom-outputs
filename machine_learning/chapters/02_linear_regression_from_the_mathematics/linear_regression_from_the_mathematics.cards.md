---
deck: Learning::machine_learning
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / One Feature: Deriving the fit] After writing the mean squared error for $\hat y = wx + b$, why set both partial derivatives to zero?
A: At a minimum of this smooth score, a small change in either $w$ or $b$ gives no first-order change.
Extra: A zero gradient marks a minimum here because the squared-error score is convex.

---

Q: [Ch2 / One Feature: Transfer] Fit a least squares line to $(1,2), (2,4), (3,9)$. What are $w$ and $b$?
A: $w = 3.5$, $b = -2$.
Extra: $\bar x = 2$ and $\bar y = 5$, so $w = 7/2$, and $b = \bar y - w\bar x$ puts the line through the means.

---

Q: [Ch2 / One Feature: Intercept] Why must a least squares line with an intercept have residuals that sum to zero?
A: Setting the partial derivative with respect to $b$ to zero gives $\sum r_i = 0$.
Extra: If the sum of $y - \hat y$ were positive, raising $b$ slightly would lower the squared error.

---

Q: [Ch2 / One Feature: Fit check] At $x = 1, 2, 3$, a claimed least squares line has residuals $1, 0, -1$. Can the claim be true?
A: No. The residuals sum to zero, but $\sum x_i r_i = -2$.
Extra: A nonzero $\sum x_i r_i$ means changing the slope would still reduce the error.

---

Q: [Ch2 / One Feature: Boundary] Why is there no unique slope when every $x_i$ is the same?
A: The data show no change in $x$, so different slopes can give the same predictions there.
Extra: Algebraically, the denominator $\sum (x_i - \bar x)^2$ is zero.

---

Q: [Ch2 / One Feature: Changed loss] You replace squared error with absolute error. Can you keep the closed-form slope and intercept?
A: No. Start again from the new score.
Extra: The formulas come from the derivatives of squared error, so they are tied to that loss.

---

Q: [Ch2 / One Feature: Outlier] One point lies far from the rest. What two checks come before deciding how to treat it?
A: Check whether it is an error, and compare the fits with and without it.
Extra: Being far away alone does not show that a point is wrong.

---

Q: [Ch2 / One Feature: Cause] Ice cream sales have a positive fitted slope for predicting drownings. Why does this not show that ice cream causes drowning?
A: A third factor, such as hot weather, could raise both.
Extra: A slope describes how the variables move together in the data, not what an intervention would do.

---

Q: [Ch2 / Many Features: Ones column] What restriction do you impose by leaving the column of ones out of $X$?
A: The prediction is forced to be zero when all features are zero.
Extra: The ones column lets the intercept be learned as an ordinary weight.

---

Q: [Ch2 / Many Features: Shapes] With 100 rows and 3 features plus an intercept, what is the size of $X^\top X$, and what is its top-left entry when the ones column is first?
A: $4 \times 4$, with top-left entry $100$.
Extra: That entry is the ones column dotted with itself, so it counts the rows.

---

Q: [Ch2 / Many Features: Collinearity] A model has an intercept, temperature in °C, and temperature in °F. Why does solving the normal equations hit a missing pivot?
A: °F is built from the other columns: $F = 32 \cdot 1 + 1.8C$.
Extra: Different weight vectors then give identical predictions, so no unique solution exists.

---

Q: [Ch2 / Many Features: Joint fit] Why can combining slopes from separate one-feature fits fail when features are correlated?
A: Shared information can be counted more than once.
Extra: A joint fit estimates each weight while accounting for the other columns.

---

Q: [Ch2 / Many Features: Optimality] If $X^\top(y - Xw) = 0$, why can no step $d$ lower the summed squared error?
A: $L(w+d) = L(w) + \|Xd\|^2$, and the added term cannot be negative.
Extra: The minimum is unique only if $Xd = 0$ forces $d = 0$.

---

Q: [Ch2 / Many Features: Scale] A distance feature changes from kilometres to metres. What happens to its least squares weight and to the predictions?
A: The weight is divided by 1000, and the predictions stay the same.
Extra: Raw coefficient size depends on units, so it cannot rank importance by itself.

---

Q: [Ch2 / Many Features: Computation] Why solve $X^\top Xw = X^\top y$ directly instead of first computing $(X^\top X)^{-1}$?
A: You need only $w$, and solving avoids extra work and rounding error.
Extra: For ill-conditioned data, methods based on QR or SVD also avoid forming $X^\top X$.

---

Q: [Ch2 / Geometry: Projection] Why is the residual at right angles to the column space at the least squares solution?
A: If part of the residual lay along that space, moving $\hat y$ that way would get closer to $y$.
Extra: Right angles to every column is exactly $X^\top r = 0$.

---

Q: [Ch2 / Geometry: Validation boundary] What does $X^\top r = 0$ confirm, and what does it leave open?
A: It confirms a least squares solution for these columns. It leaves open whether these columns are a suitable model.
Extra: A straight line fitted to curved data still satisfies it.

---

Q: [Ch2 / Geometry: R² and form] A line fitted to $y = x^2$ at $x = 0,1,2,3,4$ has $R^2 \approx 0.92$. Why is the line still the wrong form?
A: The residuals $2, -1, -2, -1, 2$ show a clear U-shaped pattern.
Extra: $R^2$ measures improvement over a constant, not whether structure remains.

---

Q: [Ch2 / Geometry: Negative R²] What does a test $R^2$ below zero mean?
A: The model's squared error on the test rows exceeds that of predicting their mean.
Extra: This follows from $R^2 = 1 - SSE/SST$ whenever $SSE > SST$.

---

Q: [Ch2 / Geometry: Added columns] Why can training $R^2$ not fall when you add a column and refit by least squares?
A: The old predictions remain available by giving the new column weight zero.
Extra: This guarantee covers the training rows only, not test rows.

---

Q: [Ch2 / Diagnosis: Transfer] Residuals spread out like a funnel as $\hat y$ grows. Which assumption of the Gaussian maximum likelihood argument is in doubt?
A: Constant error variance.
Extra: The line can still be computed, but the equal-variance argument no longer justifies it.

---

Q: [Ch2 / Likelihood: Meaning] In $L(w)$, what is held fixed and what varies?
A: The observed data are fixed, and the weights vary.
Extra: $L(w)$ is not the probability that the weights are correct.

---

Q: [Ch2 / Likelihood: Logarithm] Why does maximizing $\ln L$ give the same weights as maximizing $L$?
A: The logarithm is strictly increasing, so it preserves which likelihood is larger.
Extra: It also turns the product from independent observations into a sum.

---

Q: [Ch2 / Likelihood: Gaussian link] Why does maximizing a Gaussian likelihood with one shared $\sigma$ minimize the sum of squared residuals?
A: $\ln L = \text{constant} - SSR/(2\sigma^2)$, so a smaller $SSR$ gives a larger $\ln L$.
Extra: This assumes independent errors, and the value of the shared $\sigma$ does not change the best $w$.

---

Q: [Ch2 / Likelihood: Changed noise] Errors are independent Laplace with one shared scale. What does maximum likelihood minimize?
A: The sum of absolute residuals.
Extra: The Laplace log-density penalizes $|r|$, whereas the Gaussian penalizes $r^2$.

---

Q: [Ch2 / Likelihood: Unequal variance] Errors are independent Gaussian with known standard deviations $\sigma_i$. What replaces ordinary squared error?
A: Weighted squared error, $\sum r_i^2/\sigma_i^2$.
Extra: Noisier observations receive less weight.

---

Q: [Ch2 / Likelihood: Feature distribution] A feature is strongly skewed. Does this alone break the link between Gaussian maximum likelihood and least squares?
A: No. The Gaussian assumption is about the errors, not the features.
Extra: The other conditions still apply: a correct mean form, independent errors and constant variance.

---

Q: [Ch2 / Feature Maps: Linear or not] Why is $w_0 + w_1\sin x$ linear in the parameters while $w_0 + \sin(w_1 x)$ is not?
A: In the first, $\sin x$ is a fixed column. In the second, the column itself changes with $w_1$.
Extra: Linear least squares requires weights to multiply weight-free values and be added.

---

Q: [Ch2 / Feature Maps: Interaction] In $\hat y = b + w_1x_1 + w_2x_2 + w_3x_1x_2$, how much does $\hat y$ change per unit of $x_1$?
A: $w_1 + w_3x_2$.
Extra: The product term makes the effect of $x_1$ depend on $x_2$.

---

Q: [Ch2 / Feature Maps: Independent columns] An input takes only the values 0 and 1. Why does $\phi(x) = (1, x, x^2)$ give no unique solution?
A: $x^2 = x$ on every row, so two columns are identical.
Extra: Columns that differ as formulas can still be dependent on the observed data.

---

Q: [Ch2 / Feature Maps: Train vs test] Why can a more flexible model lower training MSE yet raise test MSE?
A: It can fit accidents of the training rows that do not recur in new rows.
Extra: Added flexibility can also lower test MSE when the simpler model underfits.

---

Q: [Ch2 / Feature Maps: New rows] A feature is centred using the training mean. Which mean should you subtract from a new row?
A: The same training mean.
Extra: The weights were learned for that $\phi$, so changing the recipe changes what they mean.

---

Q: [Ch2 / Feature Maps: Leakage] When predicting house price, why is "price per square metre" an invalid input if computed from each house's sale price?
A: It is built from the target being predicted.
Extra: That information is unavailable for an unsold house, so evaluation using it is misleading.

---

Q: [Ch2 / Feature Maps: Extrapolation] Why does a small training error not justify using a high-degree polynomial far outside the training range?
A: No training rows constrain its behaviour there.
Extra: High powers can make the curve swing sharply, including in large gaps within the range.
