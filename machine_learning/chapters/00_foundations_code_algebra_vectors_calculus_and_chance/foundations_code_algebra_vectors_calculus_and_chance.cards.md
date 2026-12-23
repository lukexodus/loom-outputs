---
deck: Learning::machine_learning
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Functions: return vs print] A caller must reuse a function's result in a later calculation. Why is printing it inside the function not enough?
A: `print` only shows the value. `return` hands it back to the caller.
Extra: A function that finishes without `return` gives `None`.

---

Q: [Ch00 / Functions: best-item accumulator] A "find the largest" loop starts with `best = 0`. What does it wrongly return for `[-5, -2, -9]`, and what should `best` start as?
A: It returns `0`, which is not in the list. Start with `best = values[0]`.
Extra: A best-so-far value should be a real candidate, which assumes the list is non-empty.

---

Q: [Ch00 / Functions: return placement] A summing function returns only the first item of a list. Where should you look first?
A: For a `return` indented inside the loop.
Extra: `return` exits the whole function immediately, so later passes never run.

---

Q: [Ch00 / Functions: assert trap] Why can `assert (total == 6, "wrong total")` never fail?
A: The parentheses create a two-item tuple, and a non-empty tuple counts as true.
Extra: Write `assert total == 6, "wrong total"`.

---

Q: [Ch00 / fit and predict: responsibility] A model subtracts the training mean from each input. Why must that mean be computed in `fit` and not in `predict`?
A: It is learned state. Computed in `predict`, it would depend on whichever rows are in the current batch.
Extra: Store it as `self.mean_` and have `predict` only read it.

---

Q: [Ch00 / fit and predict: batch dependence] `predict` returns each input minus the mean of the current batch. What happens to `7` predicted alone versus in the batch `[7, 3]`?
A: Alone it gives `0`; in the batch it gives `2`.
Extra: With a deterministic model, the same case on the same fitted instance should get the same answer.

---

Q: [Ch00 / fit and predict: leakage] A score looks excellent and no error was raised. Which check on `fit` should come before trusting it?
A: Check which rows were passed to `fit`, and that the scoring rows were not among them.
Extra: Fitting on scoring rows inflates the score silently.

---

Q: [Ch00 / Objects: alias vs instance] How does `b = a` differ from building a second model with the class?
A: `b = a` gives the same object a second name. Calling the class creates a separate object with its own values.
Extra: Refitting through `b` therefore changes what `a` predicts.

---

Q: [Ch00 / Summation: constants] What is $\sum_{i=1}^{8} 5$?
A: $40$
Extra: A term with no $i$ is added once per term, so $\sum k = nk$.

---

Q: [Ch00 / Summation: product vs sums] For $x=(1,2)$ and $y=(3,4)$, compare $\sum x_iy_i$ with $\left(\sum x_i\right)\left(\sum y_i\right)$.
A: $11$ versus $21$.
Extra: The product of sums also includes every mismatched pair $x_iy_j$.

---

Q: [Ch00 / Summation: why the mean wins] In $\sum(y_i-c)^2=\sum(y_i-\bar y)^2+n(\bar y-c)^2$, why does this show $c=\bar y$ is the best single guess?
A: The first part does not depend on $c$, and the second is never negative and is zero only at $c=\bar y$.
Extra: The middle term vanishes because $\sum(y_i-\bar y)=0$.

---

Q: [Ch00 / Exponentials: solving] Solve $3e^{2t}=12$. What must you do before taking $\ln$, and what is $t$?
A: Isolate the exponential: $e^{2t}=4$, so $t=\ln 4/2=\ln 2\approx 0.693$.
Extra: $\ln$ undoes $e^x$ and needs a positive argument.

---

Q: [Ch00 / Logarithms: underflow] You need to combine 1000 probabilities of $0.1$ in float64. Why add their logs instead of multiplying first?
A: The product $10^{-1000}$ underflows to `0.0`, while the log sum is about $-2302.6$.
Extra: Logging after the product is too late, and `exp` of the log sum underflows again.

---

Q: [Ch00 / Logarithms: ranking] You maximize a positive likelihood by minimizing its negative log. Why is the chosen parameter the same?
A: $\ln$ preserves ranking and the minus sign reverses it, so the largest likelihood has the smallest negative log.
Extra: The value of the objective changes, but the location of the best point does not.

---

Q: [Ch00 / Logarithms: comparing losses] Why is it misleading to compare total log loss on 100 examples with total log loss on 1000?
A: The total grows with the number of examples. Compare the average loss per example.
Extra: Averages are comparable only if the two sets are similarly hard.

---

Q: [Ch00 / Vectors: dot product vs distance] With $\mathbf{a}=(1,0)$, is $\mathbf{b}=(10,10)$ closer to $\mathbf{a}$ than $\mathbf{c}=(1,0)$ because $\mathbf{a}\cdot\mathbf{b}$ is larger?
A: No. $\mathbf{c}$ is at distance $0$ and $\mathbf{b}$ is at distance $\sqrt{181}$.
Extra: A dot product grows with arrow length, so it does not measure closeness.

---

Q: [Ch00 / Vectors: projection] Project $\mathbf{a}=(3,4)$ onto $\mathbf{b}=(1,0)$. What is left over, and how is it oriented to $\mathbf{b}$?
A: The projection is $(3,0)$ and the residual $(0,4)$ is perpendicular to $\mathbf{b}$.
Extra: That right angle marks the closest point on the line through a nonzero $\mathbf{b}$.

---

Q: [Ch00 / Vectors: feature units] Rows hold height in metres and annual income in pesos. Why can raw Euclidean distance mislead?
A: Income's numerically large differences dominate the sum, so height barely affects the distance.
Extra: Make feature scales comparable before using distance.

---

Q: [Ch00 / NumPy: axis] `X` has shape `(100, 3)`. What shape is `X.mean(axis=0)`, and what does each entry summarize?
A: Shape `(3,)`, with one mean per column.
Extra: The named axis is the one that disappears.

---

Q: [Ch00 / NumPy: keepdims] Why use `keepdims=True` in `X / X.sum(axis=1, keepdims=True)`?
A: It keeps the row totals as `(n, 1)`, so each row is divided by its own total.
Extra: Without it, `(n,)` aligns with the columns: an error for most shapes, a silent wrong answer when `X` is square.

---

Q: [Ch00 / NumPy: accidental broadcasting] Predictions have shape `(n, 1)` and targets `(n,)`. What shape is their difference, and why is that dangerous?
A: `(n, n)`: every prediction is paired with every target, with no error raised.
Extra: Assert matching shapes before averaging residuals.

---

Q: [Ch00 / NumPy: all pairs] `A` is `(m, d)` and `B` is `(n, d)`. Which indexing forms every row-to-row difference?
A: `A[:, None, :] - B[None, :, :]`, with shape `(m, n, d)`.
Extra: Reducing `axis=2` then collapses the features into an `(m, n)` table.

---

Q: [Ch00 / Matrix multiplication: order] $A$ is $4\times 3$ and $B$ is $3\times 2$. Why does $AB$ exist but not $BA$?
A: $AB$ has matching inner sizes $3$ and $3$. $BA$ has inner sizes $2$ and $4$.
Extra: Each entry is a dot product, which needs equal lengths.

---

Q: [Ch00 / Matrix multiplication: column view] Besides one dot product per row, what is $Xw$ in terms of the columns of $X$?
A: A weighted sum of the columns, with the entries of $w$ as weights.
Extra: So every possible $Xw$ is a linear combination of the feature columns.

---

Q: [Ch00 / Matrix multiplication: transpose transfer] $X$ is $100\times 3$ and $r$ holds 100 residuals. What size is $X^Tr$, and what does one entry represent?
A: Length $3$: each entry is the dot product of one feature column with the residuals.
Extra: Transposing turns feature columns into the rows that meet $r$.

---

Q: [Ch00 / Elimination: partial pivoting] Why swap in the largest-size pivot candidate even when the current pivot is not exactly zero?
A: A tiny pivot creates huge multipliers that can swamp the other numbers with rounding error.
Extra: Partial pivoting keeps every multiplier at size 1 or less.

---

Q: [Ch00 / Elimination: residual vs accuracy] $Aw-b$ is tiny for your computed $w$. Why does this not prove $w$ is accurate?
A: With nearly dependent columns, quite different values of $w$ can give almost the same $Aw$.
Extra: A small residual checks the equations, not the closeness to the true weights.

---

Q: [Ch00 / Rank: non-unique weights] In $X$, column 3 equals column 1 plus column 2. Why are the weights in $Xw=b$ never unique when a solution exists?
A: Adding any multiple of $(1,1,-1)$ to $w$ leaves $Xw$ unchanged.
Extra: A nonzero recipe that produces $\mathbf{0}$ means the columns are dependent.

---

Q: [Ch00 / Rank: more equations than unknowns] When can a system with 5 equations and 2 unknowns still have a solution?
A: When $b$ is a linear combination of the two columns of $A$.
Extra: Extra equations rule out solutions only if they conflict.

---

Q: [Ch00 / Derivatives: stationary vs minimum] Why is $f'(x)=0$ not enough to declare a minimum? Test $f(x)=x^3$.
A: Its slope is $0$ at $x=0$, yet it takes lower values just to the left.
Extra: Also check the shape around the point, plus corners and ends.

---

Q: [Ch00 / Derivatives: corners] Where is $f(x)=|x|$ smallest, and why would solving $f'(x)=0$ miss it?
A: At $x=0$, a corner where no derivative exists.
Extra: Minima can occur where the slope is undefined.

---

Q: [Ch00 / Chain rule: inside value] For $y=(3x+1)^2$, what is $\frac{dy}{dx}$ at $x=1$?
A: $2(4)\times 3=24$
Extra: The outer slope is read at the inside value $4$, not at $x=1$.

---

Q: [Ch00 / Chain rule: multiple paths] $L=uv$ with $u=x^2$ and $v=3x$. At $x=2$, how do the two paths give $\frac{dL}{dx}$?
A: $v\cdot 2x+u\cdot 3=6(4)+4(3)=36$
Extra: Multiply along each path, then add across paths.

---

Q: [Ch00 / Gradients: steepest vs minimum] For $f=x^2+3y^2$ at $(1,1)$, why does the negative gradient miss the minimum at $(0,0)$?
A: It points along $(-2,-6)$, while the minimum lies along $(-1,-1)$.
Extra: Steepest descent is a local direction, not a route to the destination.

---

Q: [Ch00 / Gradients: contour] Why is a nonzero gradient at a right angle to the contour through that point?
A: Moving along the contour has zero rate of change, so $\nabla f\cdot u=0$.
Extra: This assumes $f$ is smooth at the point.

---

Q: [Ch00 / Gradient check: step size] Why not make $h$ as small as possible in a central-difference check?
A: Subtracting two nearly equal values then lets rounding error dominate.
Extra: Too large an $h$ fails differently, by measuring the slope over too wide a stretch.

---

Q: [Ch00 / Gradient check: kinks] A central difference gives $0$ for $|x|$ at $x=0$. Why does this not show the derivative is $0$?
A: The symmetric points cancel, but the left slope is $-1$ and the right slope is $+1$.
Extra: A numeric check is evidence, not a proof of differentiability.

---

Q: [Ch00 / Proofs: examples vs counterexample] Why can one counterexample settle a "for every" claim when a thousand passing examples cannot?
A: One failure contradicts "every", while passing examples leave other cases unchecked.
Extra: A counterexample must satisfy the assumptions and break the conclusion.

---

Q: [Ch00 / Proofs: converse] "If $x>2$ then $x^2>4$" is true. Which number disproves its converse?
A: $x=-3$: its square exceeds $4$, but it is not greater than $2$.
Extra: A converse needs its own proof or counterexample.

---

Q: [Ch00 / Probability: rare-event alarms] Prevalence is $1\%$, catch rate $99\%$, false-alarm rate $5\%$. What is $P(\text{condition}\mid\text{alarm})$?
A: $\dfrac{0.0099}{0.0099+0.0495}=\dfrac16\approx 16.7\%$
Extra: False alarms from the large unaffected group outnumber true ones.

---

Q: [Ch00 / Probability: exclusive vs independent] Why can two mutually exclusive events with positive probabilities never be independent?
A: $P(A\cap B)=0$, but $P(A)\,P(B)>0$.
Extra: Learning that one happened tells you the other did not.

---

Q: [Ch00 / Distributions: density] A uniform variable on $[0,0.5]$ has density $2$. Why is that not an impossible probability?
A: Density is probability per unit width. Probability is the area, and the total is $2\times 0.5=1$.
Extra: For a continuous variable with a density, any single exact value has probability $0$.

---

Q: [Ch00 / Expectation vs variance: dependence] Does $E[X+Y]=E[X]+E[Y]$ need independence, and does $\mathrm{Var}(X+Y)=\mathrm{Var}(X)+\mathrm{Var}(Y)$?
A: Expectations add without it. Variances add only when $\mathrm{Cov}(X,Y)=0$.
Extra: Independence guarantees zero covariance for finite variances but is not required for it.

---

Q: [Ch00 / Covariance: zero vs independent] $X$ is uniform on $\{-1,0,1\}$ and $Y=X^2$. Why does $\mathrm{Cov}(X,Y)=0$ not mean they are independent?
A: $Y$ is fully determined by $X$, but the link is not a straight line.
Extra: Covariance measures only linear co-movement.

---

Q: [Ch00 / Variance: Bernoulli] For which success probability $q$ is a Bernoulli variable's variance largest, and why there?
A: At $q=0.5$, where the outcome is hardest to call.
Extra: The variance is $q(1-q)$.

---

Q: [Ch00 / Estimators: standard error] For i.i.d. draws with $\sigma=10$, how does the SE of the mean change from $n=25$ to $n=100$?
A: It halves, from $2$ to $1$.
Extra: SE is $\sigma/\sqrt n$, so halving it takes four times the data.

---

Q: [Ch00 / Estimators: unbiased] What does "unbiased" promise about the estimate from your one sample?
A: Nothing about its individual accuracy. It says estimates are correct on average over repeated sampling.
Extra: A single unbiased estimate can still miss by a lot if variance is high.

---

Q: [Ch00 / Estimators: bias-variance] Estimator A has bias $0$ and variance $4$; B has bias $1$ and variance $1$. Which has the smaller average squared miss?
A: B: $1+1^2=2$, versus $4$ for A.
Extra: Average squared miss is variance plus bias squared.

---

Q: [Ch00 / Sampling: correlated rows] Your dataset holds many near-copies of each record. Why is the naive $s/\sqrt n$ too small?
A: Positively correlated rows carry less information than $n$ independent ones, and the formula omits their covariances.
Extra: Count the independent sources of information, not just the rows.
