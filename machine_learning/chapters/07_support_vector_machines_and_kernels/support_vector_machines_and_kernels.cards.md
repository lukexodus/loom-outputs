---
deck: Learning::machine_learning
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Margins] You replace $(w,b)$ with $(10w,10b)$. What happens to a point's functional margin and to its geometric margin?
A: The functional margin grows tenfold. The geometric margin is unchanged.
Extra: Dividing by $\lVert w\rVert$ cancels the arbitrary scale, so only the geometric margin measures distance.

---

Q: [Ch7 / Margins] For $w=(3,4)$, $b=-5$ and $x=(3,1)$, what is the signed distance to the boundary?
A: $(9+4-5)/5 = 1.6$, on the positive side.
Extra: The raw score 8 is a scaled distance, not a probability.

---

Q: [Ch7 / Hard margin] Why does minimizing $\tfrac12\lVert w\rVert^2$ maximize the street width?
A: With the closest $y_if(x_i)$ scaled to 1, the width is $2/\lVert w\rVert$, so a shorter $w$ means a wider street.
Extra: The constraints $y_if(x_i)\ge1$ are what stop $w$ from shrinking to zero.

---

Q: [Ch7 / Support vectors] You delete a training point lying strictly outside the hard-margin street and retrain. What changes in the boundary?
A: Nothing.
Extra: Its constraint was slack, so it was not holding the solution in place.

---

Q: [Ch7 / Support vectors] A point satisfies $y_if(x_i)=1$. Does that guarantee that deleting it moves the boundary?
A: No. Other tight points may still hold the same boundary.
Extra: Being a support vector (tight) is different from being indispensable.

---

Q: [Ch7 / Soft margin] A point is correctly classified with margin $m=y f(x)=0.4$. What is its hinge loss, and is it active?
A: Loss $=0.6$, and it is active.
Extra: Activity begins when the margin falls below 1, not only when the point is misclassified.

---

Q: [Ch7 / Soft margin] Why does the best slack $\xi_i$ equal the hinge loss $\max(0,1-m_i)$?
A: $\xi_i$ must satisfy both $\xi_i\ge0$ and $\xi_i\ge1-m_i$, and its penalty pushes it down to the larger of those two bounds.
Extra: This turns the constrained soft-margin problem into an unconstrained loss.

---

Q: [Ch7 / Tuning C] A linear SVM scores far higher on training data than on validation data. Which way should you try moving $C$?
A: Smaller.
Extra: Smaller $C$ means stronger regularization. Confirm the choice by cross-validation.

---

Q: [Ch7 / Tuning C] Training and validation scores are both poor and the weights are near zero. What change to $C$ should you try?
A: Increase it.
Extra: The penalty on $w$ may be overwhelming the data loss. If a larger $C$ does not help, look for better features.

---

Q: [Ch7 / Subgradient descent] With active set $A$, what is the subgradient of the soft-margin objective with respect to $w$?
A: $g_w=w-C\sum_{i\in A}y_ix_i$
Extra: Inactive points are on the flat part of the hinge and contribute nothing.

---

Q: [Ch7 / Subgradient descent] The objective $J$ rises after one step of an otherwise checked implementation. Is this proof of a bug?
A: No. A single subgradient step may increase $J$.
Extra: Keep the best iterate seen, rather than assuming the last one is best.

---

Q: [Ch7 / Gradient check] Why should a finite-difference check of the hinge objective avoid points near margin $=1$?
A: The hinge has a kink there, so the two probes can fall on different linear pieces.
Extra: A mismatch at the kink does not by itself show that the subgradient code is wrong.

---

Q: [Ch7 / Preprocessing] In cross-validation, where should the standardization mean and scale come from?
A: Only the training part of each fold.
Extra: Statistics from all the data leak information about the validation rows.

---

Q: [Ch7 / KKT] Why must an inequality constraint with room to spare have multiplier $\mu_i=0$?
A: Complementary slackness requires $\mu_ig_i=0$, and here $g_i<0$.
Extra: The converse can fail: an active constraint may also have a zero price.

---

Q: [Ch7 / KKT transfer] Minimize $x^2$ subject to $x\ge1$. What is the optimal multiplier?
A: $\mu=2$, at $x^*=1$.
Extra: With $L=x^2+\mu(1-x)$, balance requires $2x=\mu$. The wall is blocking downhill motion.

---

Q: [Ch7 / Weak duality] A feasible primal point costs 5.2 and a feasible dual point scores 5.0. What do you know about the optimum $p^*$ of this minimization?
A: $5.0\le p^*\le5.2$
Extra: The 0.2 gap bounds how far the primal point is from optimal.

---

Q: [Ch7 / KKT boundaries] For a convex differentiable problem, what does Slater's condition add to the meaning of KKT?
A: It makes KKT necessary for optimality, in addition to sufficient.
Extra: Sufficiency already follows from convexity. A non-convex KKT point carries no such guarantee.

---

Q: [Ch7 / Dual derivation] Which multiplier condition produces the upper bound $\alpha_i\le C$?
A: Stationarity in $\xi_i$ gives $C-\alpha_i-\mu_i=0$ with $\mu_i\ge0$.
Extra: Omitting $\mu_i$, the price of $\xi_i\ge0$, would wrongly force $\alpha_i=C$.

---

Q: [Ch7 / Dual and bias] When does the dual include the constraint $\sum_i\alpha_iy_i=0$?
A: Only when the bias $b$ is unpenalized.
Extra: It comes from differentiating in $b$. An absorbed, penalized bias gives no such constraint.

---

Q: [Ch7 / Primal vs dual] You have 200 points and 100,000 features. Which SVM form is the natural one to consider?
A: The dual.
Extra: It has one variable per point, while the primal has one weight per feature.

---

Q: [Ch7 / Coordinate ascent] Why can't you update one $\alpha_i$ at a time when the dual requires $\sum_i\alpha_iy_i=0$?
A: Changing one alone would break the equality, so at least two must move together.
Extra: SMO updates pairs. With a penalized or absent bias, single-coordinate ascent works.

---

Q: [Ch7 / Coordinate ascent] Start with $w=0$, $\alpha_i=0$, $z_i=(1,2)$, $y_i=1$, $C=0.1$. What is $w$ after updating coordinate $i$?
A: $w=(0.1,0.2)$
Extra: The unclipped target is $\alpha_i=0.2$, but $w$ must move by the actual clipped change of 0.1.

---

Q: [Ch7 / Dual solution] At optimality a point has $\alpha_i=0$. Can it still lie exactly on the margin?
A: Yes.
Extra: $\alpha_i=0$ implies margin $\ge1$, which includes equality.

---

Q: [Ch7 / Duality gap] The gap $P(w)-D(\alpha)$ is nearly zero. What does this certify?
A: The optimization is nearly solved for this objective and this training data.
Extra: It says nothing by itself about error on new data.

---

Q: [Ch7 / Kernel trick] What property of the SVM dual allows a kernel to replace explicit features?
A: The training data enter only through pairwise dot products.
Extra: $k(x,z)=\phi(x)\cdot\phi(z)$ supplies each product without building $\phi$.

---

Q: [Ch7 / Kernel validity] A symmetric similarity gives $K=\begin{pmatrix}1&2\quad 2&1\end{pmatrix}$. Why is it not a valid kernel? Test $c=(1,-1)$.
A: $c^\top Kc=-2<0$, but a squared feature-space length cannot be negative.
Extra: Validity requires symmetry and $c^\top Kc\ge0$ for every finite set of rows and every $c$.

---

Q: [Ch7 / Kernel cost] You have 100,000 training rows. About how much memory does a full Gram matrix need at 8 bytes per entry?
A: About 80 GB ($10^{10}$ entries).
Extra: Memory grows as $n^2$, however cheap each kernel value is.

---

Q: [Ch7 / RBF reach] In $K(x,z)=e^{-\gamma\lVert x-z\rVert^2}$, what does increasing $\gamma$ do to each training point's influence?
A: It makes the influence more local.
Extra: Training fit can improve, but the risk of memorizing isolated points rises.

---

Q: [Ch7 / RBF, far field] What does an RBF SVM score $f(x)=\sum_i\alpha_iy_iK(x_i,x)+b$ approach far from all training data?
A: The bias term $b$.
Extra: Every kernel value fades to zero, so a prediction there rests on almost no local evidence.

---

Q: [Ch7 / C vs γ] In an RBF SVM, how do the roles of $C$ and $\gamma$ differ?
A: $C$ caps each point's weight, while $\gamma$ sets how far that point's similarity reaches.
Extra: Their effects interact, so search them jointly rather than one after the other.

---

Q: [Ch7 / Honest tuning] You pick $(C,\gamma)$ by best cross-validation score. Why is that score optimistic as a performance estimate?
A: The same validation results both chose the winner and are being used to grade it.
Extra: Use nested CV to estimate the whole tuning procedure, or a test set untouched by tuning.

---

Q: [Ch7 / Diagnosing tuning] Performance differs sharply across $(C,\gamma)$ settings, but some runs hit the solver's iteration limit. What should you rule out first?
A: That incomplete convergence is causing the differences.
Extra: Check convergence or the duality gap before interpreting the settings.
