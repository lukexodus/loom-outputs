## Ridge Regression: Shrinking Weights

### Advance Organizer

**Where you are.** You can fit a line by least squares, and you know that a learner's test error splits into bias², variance and irreducible noise. This unit gives you a dial that trades one of those for another.

**The problem it solves.** Least squares chooses whatever weights best match the training data. With noisy data, or with feature columns that nearly repeat each other, those weights can be large and unstable, or not unique at all.

**Refreshers**

- **Rank:** if feature columns are linearly dependent, different weight vectors give identical predictions, so least squares has no single answer.
- **Normal equations:** least-squares weights solve $X^\top X w = X^\top y$.
- **Leak-safe scaling:** compute each column's mean and standard deviation from training data only, then apply those same numbers to other data.
- **Cross-validation:** split the training data into $k$ parts, fit on $k-1$, score on the remaining one, rotate, and average.

**Words used here**

- A **penalty** is an extra cost added to the loss.
- **Regularization** means deliberately restraining a fit, here with a penalty.
- **Centring** a column means subtracting its mean, so the new column averages zero.

> [!question] Entry Prediction  
> Data: $x = (1,2,3)$, $y = (3,4,11)$. Least squares gives slope $4$ and intercept $-2$.
>
> Now you must minimize **squared error + 2 × slope²**. Before reading on, commit to answers:
>
> 1. Is the new slope $4$, somewhere between $0$ and $4$, or exactly $0$?
> 2. Does the training squared error go up, down, or stay the same?
> 3. The intercept is not in the penalty. Does it still change?

> [!check]- Answer & Why
>
> 1. **Between: the slope becomes $2$.** Each unit of slope now costs something, so the fit gives up some accuracy to get a smaller slope. It does not give up all of it.
> 2. **Up, from $6$ to $14$.** Slope $4$ was already the best possible for squared error alone, so any other slope does worse on the training data.
> 3. **Yes, from $-2$ to $2$.** The best line still passes through the average point $(2, 6)$. A flatter line through that point crosses the vertical axis higher up.

### Concrete-to-Abstract Model

#### Grounded case: three points, one weight

Centre the data. The means are $\bar x = 2$ and $\bar y = 6$, so:

$$
x_c = (-1,0,1), \qquad y_c = (-3,-2,5)
$$

On centred data the line has no intercept to worry about: predict $w\,x_c$. Try several slopes and charge each one $2w^2$.

| slope $w$ | residuals $y_c - w x_c$ | squared error (RSS) | penalty $2w^2$ | total |
| --- | --- | --- | --- | --- |
| 1 | $(-2,-2,4)$ | 24 | 2 | 26 |
| **2** | $(-1,-2,3)$ | 14 | 8 | **22** |
| 3 | $(0,-2,2)$ | 8 | 18 | 26 |
| 4 | $(1,-2,1)$ | **6** | 32 | 38 |

RSS (residual sum of squares) alone prefers $4$. The total prefers $2$.

The **L2 penalty** is $\lambda \lVert w\rVert^2 = \lambda(w_1^2 + \dots + w_d^2)$, the squared length of the weight vector times a number. That number $\lambda \ge 0$ (lambda) is the **regularization strength**. It is a hyperparameter: you choose it, and the fit does not learn it. Above, $\lambda = 2$.

Least squares with this penalty is **ridge regression**:

$$
J(w) = \lVert y - Xw\rVert^2 + \lambda\lVert w\rVert^2
$$

#### Picture: adding a second bowl moves the minimum

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img">  
<title>Ridge loss in one weight (svg_diagram)</title>  
<line x1="60" y1="250" x2="490" y2="250" stroke="`#888888`" stroke-width="1.5" />  
<line x1="60" y1="250" x2="60" y2="30" stroke="`#888888`" stroke-width="1.5" />  
<g fill="`#888888`" font-size="12" text-anchor="middle">  
<text x="60" y="267">0</text><text x="144" y="267">1</text><text x="228" y="267">2</text><text x="312" y="267">3</text><text x="396" y="267">4</text><text x="480" y="267">5</text>  
<text x="270" y="290">slope w (svg_diagram)</text>  
</g>  
<path d="M60 110.7 Q270 257.3 480 220.7" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<path d="M60 250 Q270 250 480 66.7" fill="none" stroke="`#d97706`" stroke-width="2.5" />  
<path d="M60 110.7 Q270 257.3 480 37.3" fill="none" stroke="`#10b981`" stroke-width="3" />  
<line x1="228" y1="169.3" x2="228" y2="250" stroke="`#10b981`" stroke-dasharray="4 4" />  
<line x1="396" y1="228" x2="396" y2="250" stroke="`#3b82f6`" stroke-dasharray="4 4" />  
<circle cx="228" cy="169.3" r="5" fill="`#10b981`" />  
<circle cx="396" cy="228" r="5" fill="`#3b82f6`" />  
<g font-size="13">  
<text x="150" y="30" fill="`#10b981`">total J = RSS + penalty</text>  
<text x="150" y="49" fill="`#3b82f6`">squared error (RSS)</text>  
<text x="150" y="68" fill="`#d97706`">penalty 2w²</text>  
<text x="228" y="140" fill="`#10b981`" text-anchor="middle">J lowest at w = 2</text>  
<text x="396" y="214" fill="`#3b82f6`" text-anchor="middle">RSS lowest at w = 4</text>  
</g>  
</svg>

The penalty bowl is centred on zero. Adding it pulls the lowest point of the total from the least-squares answer toward zero. This pull is **shrinkage**.

#### From numbers to a formula: one weight

Let $S_{xx} = \sum x_{c,i}^2$ and $S_{xy} = \sum x_{c,i}\,y_{c,i}$. Here $S_{xx} = 2$ and $S_{xy} = 8$. Set the derivative of $J$ to zero:

$$
-2S_{xy} + 2S_{xx}w + 2\lambda w = 0 \;\Rightarrow\; w_\lambda = \frac{S_{xy}}{S_{xx}+\lambda} = \underbrace{\frac{S_{xx}}{S_{xx}+\lambda}}_{\text{shrinkage factor } s}\, w_{\text{LS}}
$$

Here $w_{\text{LS}}$ is the ordinary least-squares slope. The second derivative is $2(S_{xx}+\lambda) > 0$, so this is a minimum.

| $\lambda$ | factor $s$ | slope $w$ | intercept $\bar y - \bar x w$ | training RSS |
| --- | --- | --- | --- | --- |
| 0 | 1 | 4 | $-2$ | 6 |
| 2 | 1/2 | 2 | 2 | 14 |
| 14 | 1/8 | 0.5 | 5 | 30.5 |
| $\to\infty$ | $\to 0$ | $\to 0$ | $\to 6 = \bar y$ | $\to 38$ |

At the far end, ridge becomes the baseline that always predicts the training mean.

#### Many features: handle the intercept first

The model is $\hat y_i = b + x_i \cdot w$. Penalize $w$ but **not** $b$. Differentiate with respect to $b$:

$$
\frac{\partial J}{\partial b} = -2\sum_i (y_i - b - x_i\cdot w) = 0 \;\Rightarrow\; b = \bar y - \bar x \cdot w
$$

Substituting this back into the model gives $\hat y_i - \bar y = (x_i - \bar x)\cdot w$. So you centre $X$ and $y$, solve for $w$, then recover $b$. **From here on, $X$ and $y$ mean the centred versions.**

#### Ridge closed form

A **closed form** is an answer you get by a fixed calculation, with no iterative search. For each weight:

$$
\frac{\partial J}{\partial w_j} = \underbrace{-2\sum_i x_{ij}\,(y_i - x_i\cdot w)}_{\text{from squared error}} + \underbrace{2\lambda w_j}_{\text{from penalty}}
$$

Stack these into the gradient and set it to zero:

$$
\nabla J = -2X^\top(y - Xw) + 2\lambda w = 0
$$

$$
X^\top X w + \lambda w = X^\top y
$$

$$
\boxed{(X^\top X + \lambda I)\,w = X^\top y}
$$

$I$ is the identity matrix (ones on the diagonal, zeros elsewhere). Since $Iw = w$, it lets you factor $w$ out.

#### Three invariants

An **invariant** is something that stays true however the numbers change.

**1. For $\lambda > 0$ there is exactly one answer.** Take any nonzero vector $v$:

$$
v^\top (X^\top X + \lambda I)\, v = \lVert Xv\rVert^2 + \lambda \lVert v\rVert^2 > 0
$$

So $(X^\top X + \lambda I)v$ cannot be the zero vector. The columns are therefore independent, and the square matrix is invertible (the system has one solution). The same expression, doubled, is the curvature of $J$ (its Hessian is $2(X^\top X+\lambda I)$), so $J$ is convex with a single minimum.

**2. The residual is no longer orthogonal to the columns.** With $r = y - Xw$, the boxed equation rearranges to:

$$
X^\top r = \lambda w
$$

Least squares had $X^\top r = 0$, so its predictions were the orthogonal projection of $y$. Ridge deliberately stops short of that. Check with $\lambda=2$: $x_c \cdot r = (-1)(-1) + 0 + (1)(3) = 4 = 2 \times 2$. ✓

**3. Raising $\lambda$ never lengthens $w$ and never lowers training RSS.** Take $\lambda_1 < \lambda_2$ with solutions $w_1, w_2$. Write $R$ for RSS and $N$ for $\lVert w\rVert^2$. Each solution is best for its own $\lambda$:

$$
R_1 + \lambda_1 N_1 \le R_2 + \lambda_1 N_2, \qquad R_2 + \lambda_2 N_2 \le R_1 + \lambda_2 N_1
$$

Adding them gives $(\lambda_2 - \lambda_1)(N_2 - N_1) \le 0$, so $N_2 \le N_1$. Putting that into the first inequality gives $R_1 \le R_2$. ∎

It follows that **training error can never be used to choose $\lambda$**: it would always pick $0$.

#### What $\lambda$ does to bias and variance

Assume the inputs are fixed and the truth is $y_i = a + \beta x_i + \varepsilon_i$. The noise $\varepsilon_i$ is independent, with mean $0$ and variance $\sigma^2$. Here $\beta$ is the true slope.

Centring removes $a$, so $S_{xy} = \beta S_{xx} + \sum x_{c,i}\varepsilon_i$. Divide by $S_{xx}+\lambda$, then take the expectation and variance:

$$
\text{bias} = E[w_\lambda] - \beta = -\frac{\lambda\beta}{S_{xx}+\lambda}, \qquad \text{Var}(w_\lambda) = \frac{\sigma^2 S_{xx}}{(S_{xx}+\lambda)^2}
$$

Now put in numbers: $S_{xx}=2$, $\beta = 2$, $\sigma^2 = 8$.

| $\lambda$ | bias² | variance | bias² + variance |
| --- | --- | --- | --- |
| 0 | 0 | 4 | 4 |
| 2 | 1 | 1 | **2** |
| 14 | 3.0625 | 0.0625 | 3.125 |
| $\to\infty$ | 4 | 0 | 4 |

Some bias buys a large drop in variance, until the bias costs more than you save.

For a new centred input $x_0$ and $n$ training rows:

$$
\text{expected squared error} = \underbrace{\sigma^2}_{\text{irreducible}} + \underbrace{\sigma^2/n}_{\text{intercept}} + x_0^2\,(\text{bias}^2 + \text{variance of } w_\lambda)
$$

```mermaid
flowchart TD
    L["λ goes up"] --> C["Large weights cost more"]
    C --> S["Weight vector gets no longer"]
    S --> T["Training RSS cannot fall"]
    S --> V["Variance falls"]
    S --> B["Bias typically grows in size"]
    V --> E["Expected test error: often falls, then rises"]
    B --> E
```

In this one-weight model, setting the derivative of bias² + variance to zero gives a best value of $\lambda = \sigma^2/\beta^2 = 8/4 = 2$. You cannot compute it on real data, because $\beta$ and $\sigma^2$ are unknown. That is why you choose $\lambda$ by cross-validation.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: two identical columns

Both features equal $(1,2,3)$, and $y = (3,4,11)$.

**Step 1: centre.** Both columns become $(-1,0,1)$, and $y_c = (-3,-2,5)$. *Why: this keeps the intercept out of the penalty.*

**Step 2: build the pieces.**

$$
X^\top X = \begin{bmatrix}2&2\\2&2\end{bmatrix}, \qquad X^\top y = \begin{bmatrix}8\\8\end{bmatrix}
$$

*Why it matters: the rank is 1. With $\lambda = 0$, every pair with $w_1 + w_2 = 4$ fits equally well.*

**Step 3: add $\lambda = 2$ to the diagonal.**

$$
\begin{bmatrix}4&2\\2&4\end{bmatrix}\begin{bmatrix}w_1\\w_2\end{bmatrix} = \begin{bmatrix}8\\8\end{bmatrix}
$$

**Step 4: eliminate.** Row 2 minus half of row 1 gives $3w_2 = 4$, so $w_2 = 4/3$. Back substitution gives $4w_1 + 8/3 = 8$, so $w_1 = 4/3$.

*Why equal: among all pairs with the same sum, the equal split has the smallest $w_1^2 + w_2^2$.*

**Step 5: intercept.** $b = 6 - 2(4/3) - 2(4/3) = 2/3$.

**Notice:** the combined slope is $8/3$, compared with $2$ for a single copy of the feature. Splitting a weight across two copies halves its penalty, so duplicating a column weakens the regularization on it.

#### Worked Example 2: gradient descent reaches the same place

Return to one feature with $\lambda = 2$. The derivative is $J'(w) = -16 + 8w$. Use learning rate $\eta = 0.1$ and start at $0$.

| step | $w$ | $J'(w)$ | new $w = w - 0.1\,J'(w)$ |
| --- | --- | --- | --- |
| 1 | 0 | $-16$ | 1.6 |
| 2 | 1.6 | $-3.2$ | 1.92 |
| 3 | 1.92 | $-0.64$ | 1.984 |

The distance to $2$ is multiplied by $1 - 8\eta = 0.2$ at each step. In general the factor is $1 - 2\eta(S_{xx}+\lambda)$, so convergence needs $\eta < 1/(S_{xx}+\lambda)$. **A larger $\lambda$ steepens the bowl and lowers the safe learning rate.**

#### Run it: two independent routes must agree

```python
import numpy as np

def ridge_closed(X, y, lam):
    x_mean, y_mean = X.mean(axis=0), y.mean()
    Xc, yc = X - x_mean, y - y_mean          # intercept stays unpenalized
    A = Xc.T @ Xc + lam * np.eye(X.shape[1])
    w = np.linalg.solve(A, Xc.T @ yc)        # solve; no explicit inverse
    return w, y_mean - x_mean @ w

def ridge_gd(X, y, lam, eta, steps):
    x_mean, y_mean = X.mean(axis=0), y.mean()
    Xc, yc = X - x_mean, y - y_mean
    w = np.zeros(X.shape[1])
    for _ in range(steps):
        grad = -2 * Xc.T @ (yc - Xc @ w) + 2 * lam * w
        w = w - eta * grad
    return w, y_mean - x_mean @ w

X = np.array([[1.0], [2.0], [3.0]])
y = np.array([3.0, 4.0, 11.0])
w1, b1 = ridge_closed(X, y, 2.0)
w2, b2 = ridge_gd(X, y, 2.0, eta=0.1, steps=50)
assert np.allclose(w1, [2.0]) and np.isclose(b1, 2.0)
assert np.allclose(w1, w2) and np.isclose(b1, b2)

X_dup = np.hstack([X, X])
assert np.allclose(ridge_closed(X_dup, y, 2.0)[0], [4/3, 4/3])
```

#### Faded practice

> [!question] Your turn: λ = 6  
> Use the original one-feature data: $x_c = (-1,0,1)$, $y_c = (-3,-2,5)$, $\bar x = 2$, $\bar y = 6$.
>
> 1. $w = S_{xy}/(\;\_\_ + \_\_\;) = \_\_$
> 2. $b = \_\_$
> 3. Training RSS $= \_\_$. Check that $x_c\cdot r = \lambda w$.
> 4. With $\eta = 0.1$ from $w=0$, compute two gradient descent steps. What is odd about them?

> [!check]- Answer & Why
>
> 1. $w = 8/(2+6) = 1$. The shrinkage factor is $2/8 = 1/4$.
> 2. $b = 6 - 2(1) = 4$. The line still passes through $(2,6)$.
> 3. $r = (-2,-2,4)$, so RSS $= 24$. Also $x_c \cdot r = 2 + 0 + 4 = 6 = 6 \times 1$ ✓.
> 4. $J'(w) = 16w - 16$, giving $0 \to 1.6 \to 0.64$. The steps **overshoot** and alternate around $1$. The factor is $1 - 1.6 = -0.6$. Its size is below 1, so it still converges. It would diverge for $\eta > 0.125$.

#### Misconception 1: "Regularization always lowers test error"

**Refutation by counterexample.** Keep $S_{xx}=2$ and $\beta=2$, but make the data clean: $\sigma^2 = 0.02$.

- $\lambda = 0$: bias² + variance $= 0 + 0.01 = 0.01$.
- $\lambda = 2$: bias² + variance $= 1 + 0.0025 = 1.0025$.

The same $\lambda$ that helped on noisy data is now about 100 times worse. There was little variance to remove, so you paid bias for almost nothing.

**Precisely:** in this idealized model, a small enough $\lambda > 0$ lowers *expected* error, but a particular $\lambda$ can raise it. On one particular dataset, validation may well pick $\lambda = 0$. Treat $\lambda$ as something to test.

#### Misconception 2: "Penalize the intercept like any other weight"

Add $100$ to every target, so $y = (103,104,111)$. Nothing about the *relationship* changed, so the slope should stay the same and the intercept should rise by exactly $100$.

| with $\lambda = 2$ | slope | prediction at $x = 2$ | true mean of $y$ |
| --- | --- | --- | --- |
| intercept not penalized | 2 | 106 | 106 |
| intercept penalized | 2 | $318/5 = 63.6$ | 106 |

Penalizing the intercept drags predictions toward zero, an origin that depends only on how you record $y$.

If you use a design matrix with a column of ones instead of centring, replace $I$ with a copy whose intercept entry is $0$.

#### Boundary: the penalty depends on units

Measure the same feature in centimetres instead of metres, so every $x$ is multiplied by $100$. Keep $\lambda = 2$.

| units | $S_{xx}$ | $S_{xy}$ | slope | effect per metre |
| --- | --- | --- | --- | --- |
| metres | 2 | 8 | 2 | 2 |
| centimetres | 20000 | 800 | about 0.04 | about 4 |

The data are identical, yet shrinkage has almost vanished. A larger-numbered feature needs a smaller weight, and a smaller weight is penalized less.

**Default practice:** standardize features using training statistics, inside every fold. With NumPy's default standard deviation, each standardized column has $S_{xx} = n$. A lone feature therefore shrinks by $n/(n+\lambda)$.

#### Boundary: individual weights need not shrink steadily

Invariant 3 is about the length of the whole vector. Suppose $X^\top X = \begin{bmatrix}1&0.9\quad 0.9&1\end{bmatrix}$ and $X^\top y = (1, 0.7)$.

- At $\lambda=0$, $w \approx (1.95, -1.05)$.
- At $\lambda=1$, $w \approx (0.43, 0.16)$.

The second weight **changed sign**. With correlated features, do not read a ridge weight as that feature's effect on its own.

### Exit Check (Production & Transfer)

Attempt each one in writing before opening its answer.

> [!question] 1. Explain the cause  
> A colleague's least-squares fit fails because one column is the sum of two others. Explain why $\lambda > 0$ fixes this, and what it costs.

> [!check]- Answer & Why  
> Dependent columns mean some nonzero $v$ has $Xv = 0$. Moving $w$ along $v$ changes no prediction, so squared error cannot choose between those weights. The penalty can, because they have different lengths. In the algebra, $v^\top(X^\top X+\lambda I)v = \lambda\lVert v\rVert^2 > 0$ removes the flat direction.
>
> The cost is that the fit no longer minimizes training error, and the weights are biased toward zero. The unique answer comes from your preference for short weights. The data did not reveal which weights are "true".

> [!question] 2. Apply it to a new case  
> Two centred features give $X^\top X = \begin{bmatrix}10&0\quad 0&1\end{bmatrix}$ and $X^\top y = (20, 3)$. Find $w$ at $\lambda=0$ and at $\lambda=1$. Which weight shrinks by the larger fraction, and why?

> [!check]- Answer & Why  
> At $\lambda=0$, $w = (2, 3)$. At $\lambda=1$, $w = (20/11,\; 3/2) \approx (1.82, 1.5)$.
>
> The first keeps $10/11$ of its value and the second only $1/2$. The second feature varies less, so the data give weaker evidence about its weight and the same penalty has more influence. Ridge restrains most where the data constrain least.

> [!question] 3. Audit a harness  
> "I standardized the whole dataset. Then I ran 5-fold cross-validation over ten values of $\lambda$. I report the best fold-average as the model's test error."
>
> Find both faults and give the corrected procedure.

> [!check]- Answer & Why  
> **Fault 1, leakage:** validation rows contributed to the means and standard deviations used in training. At prediction time those rows would not be available. Fit the scaling inside each fold, on its training part only.
>
> **Fault 2, optimistic reporting:** the best of ten scores was picked *because* it was low, partly through luck. A score used for selection is no longer an honest estimate.
>
> **Correct:** set aside a test set first. On the remaining data, run cross-validation with scaling inside each fold and choose $\lambda$. Refit the scaling and the model on all of that remaining data. Score the test set once.

> [!question] 4. Unassisted production  
> Close this page and open a blank file. Write:
>
> - `ridge_closed(X, y, lam)` returning `(w, b)`.
> - `cv_mse(X, y, lam, k=5, seed=0)` with leak-free standardization.
>
> Then assert that on exactly linear data, $\lambda=0$ gives near-zero error and $\lambda = 100$ gives more. Assume no column is constant within a training fold.

> [!check]- Answer & Why  
> `ridge_closed` is shown above. The harness is:
>
> 
>
```python
def cv_mse(X, y, lam, k=5, seed=0):
    rng = np.random.default_rng(seed)        # same folds for every lam
    folds = np.array_split(rng.permutation(len(y)), k)
    errors = []
    for i in range(k):
        val = folds[i]
        train = np.concatenate([folds[j] for j in range(k) if j != i])
        mean = X[train].mean(axis=0)         # training rows only
        std = X[train].std(axis=0)
        w, b = ridge_closed((X[train] - mean) / std, y[train], lam)
        pred = (X[val] - mean) / std @ w + b
        errors.append(np.mean((y[val] - pred) ** 2))
    return np.mean(errors)

X = np.arange(10.0).reshape(-1, 1)
y = 2 * X[:, 0] + 1
assert cv_mse(X, y, 0.0) < 1e-20
assert cv_mse(X, y, 100.0) > cv_mse(X, y, 0.0)
```
>
> Why each choice matters: a fixed seed compares all values of $\lambda$ on the same folds. Validation rows reuse the training `mean` and `std`. The error is measured without the penalty, because the goal is prediction error.

### Retention Anchors

**Core primitives**

- **L2 penalty:** $\lambda\lVert w\rVert^2$, added to squared error.
- **Regularization strength $\lambda$:** chosen by validation, never by training error.
- **Ridge closed form:** $(X^\top X + \lambda I)w = X^\top y$ on centred data, then $b = \bar y - \bar x\cdot w$.
- **Shrinkage:** for one weight, multiply the least-squares answer by $S_{xx}/(S_{xx}+\lambda)$.

**Causal edges**

- $\lambda$ up → weight vector no longer, training RSS no lower.
- $\lambda$ up → variance down and, typically, bias up.
- $\lambda > 0$ → one unique solution, even with dependent columns.
- $\lambda$ up → steeper bowl → smaller safe learning rate.

**Boundary conditions**

- Do not penalize the intercept.
- Units change the answer, so standardize using training data only.
- A shrunk weight is smaller, not necessarily zero, and correlated weights can change sign.
- The formula here uses the **sum** of squared errors. If your loss uses the **mean**, $\frac1n\text{RSS} + \lambda'\lVert w\rVert^2$, then the matching value is $\lambda = n\lambda'$. Check this before comparing values across libraries or dataset sizes.
- The bias and variance formulas assume a correct linear model, fixed inputs, and independent noise of constant variance.
