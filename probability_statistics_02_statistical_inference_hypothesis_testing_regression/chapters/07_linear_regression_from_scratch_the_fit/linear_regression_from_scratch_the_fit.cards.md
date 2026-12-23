---
deck: Learning::probability_statistics_02_statistical_inference_hypothesis_testing_regression
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Covariance] Why does a point that is below average in both $x$ and $y$ push covariance upward?
A: Both deviations are negative, so their product is positive.
Extra: Covariance tracks whether deviations tend to fall on the same side of their means.

---

Q: [Ch7 / Covariance vs Correlation] You convert $y$ from metres to centimetres. What happens to the covariance with $x$, and to $r$?
A: Covariance is multiplied by 100, while $r$ is unchanged.
Extra: $r$ divides by $s_x s_y$, so units cancel. A negative rescaling factor would flip the sign of $r$.

---

Q: [Ch7 / Correlation Boundary] For $x=-2,-1,0,1,2$ and $y=x^2$, $r=0$. What does this rule out, and what does it leave open?
A: It rules out a nonzero straight-line association but leaves other relationships open. Here $y$ is completely determined by $x$.
Extra: Positive and negative deviation products cancel across the symmetric curve.

---

Q: [Ch7 / Correlation vs Slope] Two datasets lie exactly on rising lines, one steep and one shallow. How do their $r$ values compare?
A: Both have $r=1$.
Extra: $r$ measures tightness around a straight line, while slope measures steepness.

---

Q: [Ch7 / Influential Points] Why can one extreme point reverse the sign of $r$?
A: Its two large deviations can give a product big enough to outweigh the combined products of the other points.
Extra: Plot before computing, because a single number can hide what is driving it.

---

Q: [Ch7 / Many Comparisons] You scan hundreds of unrelated variable pairs and find one with a large $r$. Why is that weak evidence of a real link?
A: With many chances, some large sample correlations are expected by chance alone.
Extra: Check the pattern on fresh data, since the winner was picked for being large.

---

Q: [Ch7 / Residuals] A line predicts $\hat y=3+2x$. What is the residual at the observed point $(4,9)$?
A: $9-11=-2$.
Extra: Residual is observed minus predicted, so a negative value means the point lies below the line.

---

Q: [Ch7 / Vertical vs Perpendicular] Why does least-squares prediction of $y$ from $x$ measure errors vertically?
A: The error being scored is the miss in predicted $y$ at the given $x$.
Extra: Minimizing perpendicular distances solves a different problem and generally gives a different line.

---

Q: [Ch7 / SSE vs SAE] Why can the lowest-SSE line and the lowest-SAE line disagree sharply when one point is unusual?
A: Squaring gives large residuals much more weight than taking absolute values does.
Extra: Disagreement is a reason to investigate the point, not automatic permission to delete it.

---

Q: [Ch7 / Outlier Diagnosis] Why can an influential outlier have a smaller residual than some ordinary points?
A: It can pull the fitted line toward itself, shrinking its own miss and enlarging others.
Extra: This is especially likely when its $x$ value is far from the rest.

---

Q: [Ch7 / Grid Search] Your best slope is the largest slope you tried. What should you do?
A: Widen the slope grid in that direction and search again.
Extra: A winner on the edge suggests that a better value may lie outside the grid.

---

Q: [Ch7 / Grid Search Debugging] A line search accumulates `total` but never resets it between candidate lines. Why does the comparison fail?
A: Later lines inherit earlier lines' errors, so their scores are not their own.
Extra: Set `total = 0` inside the candidate-line loop, before looping over the points.

---

Q: [Ch7 / Least Squares Geometry] In list space, what is the least-squares fit of $y$?
A: The projection of $y$ onto the space spanned by $\mathbf{1}$ and $x$.
Extra: The right angle is between the residual list and that space, not necessarily visible in the scatterplot.

---

Q: [Ch7 / Centering] Why does replacing $x$ with $x-\bar x\,\mathbf{1}$ let level and slope be found separately?
A: The centered column is orthogonal to $\mathbf{1}$, so the projection splits into two independent one-column projections.
Extra: The column space, and therefore the fitted values, stay the same.

---

Q: [Ch7 / Optimality] The least-squares line has SSE $=6$. Another line's fitted values differ from it by $d=(-1,0,1)$. What is the other line's SSE?
A: $6+d\cdot d=8$.
Extra: The best residual is orthogonal to $d$, so the cross term vanishes.

---

Q: [Ch7 / Residual Checks] Residuals sum to zero and are orthogonal to $x$. Why does this not show that a straight line is appropriate?
A: These conditions hold for the least-squares line even when the data are curved.
Extra: They certify the best line, so inspect a residual plot to judge the shape.

---

Q: [Ch7 / Unique Slope] Why is there no unique fitted slope when every $x$ value is the same?
A: The centered $x$ column is all zeros, so changing the slope with a matching intercept changes no fitted value.
Extra: A unique slope needs at least two different $x$ values.

---

Q: [Ch7 / Slope Language] Observational data give a slope of 5 exam points per study hour. State the defensible reading.
A: One more hour of study is associated with a predicted score 5 points higher.
Extra: This does not say that making a student study one more hour will raise the score by 5.

---

Q: [Ch7 / Intercept Boundary] When should you avoid interpreting the intercept as a meaningful prediction?
A: When $x=0$ is impossible or lies outside the observed data.
Extra: The intercept can still be needed to position the line.

---

Q: [Ch7 / R²] A fit has SST $=200$ and SSE $=50$. What does its $R^2$ say?
A: $R^2=1-50/200=0.75$, so the line accounts for 75% of the variance in $y$ in these data.
Extra: It is not a 75% probability that the model is correct.

---

Q: [Ch7 / Units] A slope is 0.8 kg per cm. If height is re-expressed in metres, what happens to the slope and $R^2$?
A: The slope becomes 80 kg per metre, and $R^2$ is unchanged.
Extra: The predictions are identical; only the size of one $x$ unit has changed.

---

Q: [Ch7 / Prediction Range] Why is being inside the observed $x$ range not enough to trust a straight-line prediction?
A: The relationship may curve within that range, so the line can miss systematically.
Extra: Outside the range, the data alone give even less basis for the prediction.

---

Q: [Ch7 / Confounding] Why can a confounder produce a slope even when $x$ has no effect on $y$?
A: It influences both $x$ and $y$, so they vary together.
Extra: Random assignment of $x$ breaks the systematic link between $x$ and the confounder.

---

Q: [Ch7 / Regression to the Mean] If $r=0.5$ and someone has $z_x=+2$, what is the least-squares prediction of $z_y$?
A: $\hat z_y=0.5\times 2=+1$.
Extra: This is a prediction, so an individual's actual $z_y$ can be above $+2$.

---

Q: [Ch7 / Skill and Luck] Why does a group selected for very high first scores tend to score lower on a retest?
A: Selection favors people with good first-test luck, and that luck does not reliably repeat.
Extra: This assumes stable underlying skill and fresh luck that averages zero.

---

Q: [Ch7 / Intervention Claims] The worst performers improve after coaching. What comparison helps separate coaching from regression to the mean?
A: Compare them with similarly selected performers randomly assigned to no coaching.
Extra: Both groups should regress similarly, apart from chance differences.

---

Q: [Ch7 / p-value Boundary] Why can a before-and-after test give a tiny p-value for a useless treatment given to the worst scorers?
A: Regression to the mean can produce a real average change without any treatment effect.
Extra: The p-value addresses whether the change fits a no-change null, not what caused it.

---

Q: [Ch7 / Adjusted Coefficient] What does the coefficient of $x$ measure in a regression of $y$ on $x$ and $z$?
A: The slope of the part of $y$ not fitted by $z$ on the part of $x$ not fitted by $z$.
Extra: Both residualizing fits include an intercept.

---

Q: [Ch7 / Simple vs Adjusted Slope] The fit is $\hat y=a-x+2z$, and the slope from regressing $z$ on $x$ is 2. What is the one-predictor slope of $y$ on $x$?
A: $-1+2(2)=+3$.
Extra: The one-predictor slope includes the part of $z$ that moves with $x$, so it can have the opposite sign.

---

Q: [Ch7 / Collinearity] Why can a coefficient be unstable when two predictors are nearly collinear?
A: After removing the other predictor, little variation in $x$ remains to determine its slope.
Extra: With a tiny $\sum r_x^2$, small changes in $y$ can move $b_x$ a lot.

---

Q: [Ch7 / Controls vs Causation] Two models fit the same scores exactly: one gives tutoring a nonzero effect, while another, with an unmeasured variable, gives it zero. What follows?
A: These scores alone cannot establish tutoring's causal effect.
Extra: Causal interpretation needs design or defensible assumptions, not just fit or added controls.
