---
deck: Learning::machine_learning
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Learning Rate] For $L(w)=3(w-2)^2$, which positive learning rates make gradient descent converge from any start?
A: $0<\eta<1/3$.
Extra: The limit is $2/c$, where the curvature is $c=L''=6$, not the leading coefficient 3.

---

Q: [Ch03 / Error Dynamics] On a 1D quadratic, the error $w-w^*$ goes $8,\,-4,\,2,\,-1$. What is $\eta c$?
A: $1.5$.
Extra: $1-\eta c=-0.5$; a negative factor flips the side, and a magnitude below 1 shrinks the error.

---

Q: [Ch03 / Sharp vs Flat] A separable quadratic has curvatures 100 and 1. Why can't you speed up the flat direction by setting $\eta=0.5$?
A: The sharp direction diverges, since it requires $\eta<0.02$.
Extra: Its error is multiplied by $1-0.5(100)=-49$ on every step.

---

Q: [Ch03 / Stopping] A quadratic has curvature $0.002$ along one direction, and the gradient there has size $0.01$. How far is $w$ from the minimum?
A: 5 units.
Extra: Distance is $|g|/c$, so a small gradient on a flat surface can hide a large error.

---

Q: [Ch03 / Debugging] A smooth loss still rises on each full-batch step after $\eta$ is made extremely small. What should you suspect?
A: A wrong gradient or a sign error in the update.
Extra: A small enough step along the correct negative gradient lowers a smooth loss wherever the gradient is nonzero, barring numerical precision limits.

---

Q: [Ch03 / Convexity] Why is every local minimum of a convex loss also global?
A: A better point anywhere would force better points arbitrarily close by, along the line toward it.
Extra: The graph lies on or below the chord, so moving toward a lower endpoint must go below the starting loss.

---

Q: [Ch03 / Convexity Boundary] $L(w)=e^w$ is convex. Why can't gradient descent reach a global minimum?
A: No minimum exists.
Extra: The loss approaches 0 as $w\to-\infty$ but never attains it.

---

Q: [Ch03 / Hessian Test] $L(w)=w^4-w^2$ has $L''(1)>0$. Why does this not show that $L$ is convex?
A: Curvature must be nonnegative everywhere on the domain, and $L''(0)=-2$.
Extra: Positive curvature at one point is only local information.

---

Q: [Ch03 / Squared Error] Why is $L(w)=\lVert Xw-y\rVert^2$ convex for any data matrix $X$?
A: Its curvature in any direction $a$ is $2\lVert Xa\rVert^2\ge 0$.
Extra: A squared length cannot be negative.

---

Q: [Ch03 / Multiple Minimizers] A linear model with squared error has two identical feature columns. Why is the best weight vector not unique?
A: Adding to one weight and subtracting the same amount from the other leaves every prediction unchanged.
Extra: The direction $a$ satisfies $Xa=0$ with $a\ne0$, so the loss is flat along it.

---

Q: [Ch03 / Leakage] Why must the standardization mean and standard deviation come from training rows only?
A: Otherwise test data influences the system that it is supposed to evaluate independently.
Extra: At deployment, future rows are not available when the preprocessing is fitted.

---

Q: [Ch03 / Map Back] A feature has $m=50$, $s=10$, and the standardized model is $\hat y=3z+20$. What is the model in raw $x$?
A: $\hat y=0.3x+5$.
Extra: $w=v/s$ and $b=c-wm$; both models give 23 at $x=60$.

---

Q: [Ch03 / Correlation] Two highly correlated features are standardized. Why can gradient descent still be slow?
A: Standardization equalizes their scales but leaves their correlation, so the surface can remain ill-conditioned.
Extra: The loss forms a narrow valley running diagonally to the weight axes.

---

Q: [Ch03 / Constant Feature] Why does ordinary standardization fail on a column that is constant in the training data?
A: Its standard deviation is 0, so $(x-m)/s$ divides by zero.
Extra: Drop the column or apply an explicit zero-variance rule.

---

Q: [Ch03 / Rescaling] With nonconstant features and an intercept, why does standardization leave exact unpenalized least-squares predictions unchanged but possibly change ridge predictions?
A: Weights can compensate for the rescaling exactly, but the ridge penalty changes when the weights change size.
Extra: Distance-based and early-stopped models can also depend on feature scale.

---

Q: [Ch03 / Mini-Batch Gradient] A randomly drawn mini-batch gradient is "unbiased." Does this mean each step lowers the full training loss?
A: No. It is correct on average, while a single batch can point the wrong way.
Extra: This assumes rows are sampled so that each has equal weight in expectation.

---

Q: [Ch03 / Gradient Noise] With independently sampled rows, what happens to mini-batch gradient noise when $B$ rises from 25 to 100?
A: Its standard deviation is halved.
Extra: Noise scales as $1/\sqrt B$, so 4 times the work gives only 2 times less noise.

---

Q: [Ch03 / Constant Step] Why can constant-step SGD keep jittering near the minimum when the data cannot be fit exactly?
A: Individual batch gradients remain nonzero even where the full-data gradient is zero.
Extra: A smaller $\eta$, a larger batch or decay reduces the jitter.

---

Q: [Ch03 / Mean vs Sum] Code sums per-row gradients instead of averaging them. What happens to the step when $B$ goes from 32 to 256 at fixed $\eta$?
A: It becomes about 8 times larger in expectation.
Extra: Summing makes batch size a hidden multiplier on the learning rate.

---

Q: [Ch03 / Epochs vs Updates] With $n=1050$ and $B=100$, keeping the last partial batch, how many updates occur in 3 epochs?
A: 33.
Extra: Each epoch has $\lceil 1050/100\rceil=11$ updates, so compare batch sizes with update counts in view.

---

Q: [Ch03 / Decay Schedule] A decaying learning rate shows a repeated jump in loss at each epoch start, and the code resets $t=0$ every epoch. Why is that a bug under a run-wide schedule?
A: Each reset restores the large initial step size.
Extra: The update counter $t$ should continue across epochs.

---

Q: [Ch03 / Drifting Target] Why is decaying the step size to zero risky when the target changes over time?
A: The model gradually loses its ability to follow the target.
Extra: Keeping a nonzero step trades some jitter for adaptability.

---

Q: [Ch03 / Shuffling] Training rows are sorted by target value. Why can unshuffled mini-batches produce a repeating loss pattern each epoch?
A: Successive batches pull the weights in systematically different directions, in the same order every time.
Extra: Shuffling each epoch breaks this order, although random batch noise remains.

---

Q: [Ch03 / Generalization] Training has converged to a very low loss. Why is this not enough to trust predictions on new data?
A: It measures optimization and fit on the training rows, not performance on unseen rows.
Extra: Judge generalization with held-out data that played no part in fitting or model selection.
