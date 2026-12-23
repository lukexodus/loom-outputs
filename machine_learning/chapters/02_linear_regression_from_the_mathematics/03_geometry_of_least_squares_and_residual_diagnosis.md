## Geometry of Least Squares and Residual Diagnosis

### Advance Organizer

In the last unit you found the best weights by solving the normal equations. This unit answers two further questions:

1. **What did that solution do, geometrically?**
2. **How can you tell that your model has the wrong shape**, even when its score looks good?

```mermaid
flowchart LR
    A["Squared error"] --> B["Normal equations"]
    B --> C["Geometry: predictions are a shadow of y"]
    C --> D["R²: how much error was removed"]
    C --> E["Residual plot: what was left behind"]
```

**Three refreshers**

- **Dot product:** multiply matching entries and add them. A result of zero means the two vectors are **orthogonal** (at right angles).
- **Independence:** columns are independent when none of them can be built from the others, and only then are the least squares weights unique.
- **Normal equations:** the best weights satisfy $X^\top X w = X^\top y$.

**Four new ideas**

| Term | Plain meaning |
| --- | --- |
| Column space | Every prediction vector your columns can produce |
| Orthogonal projection of $y$ | The producible vector closest to $y$ |
| $R^2$ | The share of the baseline's squared error that the model removes |
| Residual plot | A picture of the misses, used to look for patterns |

Throughout, $\hat y = Xw$ holds the predictions (**fitted values**) and $r = y - \hat y$ holds the residuals.

> [!question] Entry Prediction  
> Two orders contain 3 items and 1 item. **Both** took 5 minutes to pack. Your model is `time = w × items`, with no intercept. So the predictions are $w\cdot(3,1)$ and the truth is $(5,5)$.
>
> 1. Guess the $w$ with the smallest squared error.
> 2. Picture all possible predictions $w\cdot(3,1)$ as a line. At what angle do you think the best miss meets that line?

> [!check]- Answer & Why  
> $w = 2$, and the miss meets the line at a **right angle**. If the miss leaned along the line, you could slide along the line in that direction and get closer. You can stop improving only when no lean is left.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Try numbers

| $w$ | Predictions | Miss $y - \hat y$ | Squared error |
| --- | --- | --- | --- |
| 1 | $(3,1)$ | $(2,4)$ | 20 |
| **2** | $(6,2)$ | $(-1,3)$ | **10** |
| 3 | $(9,3)$ | $(-4,2)$ | 20 |

#### Step 2: Draw it

One change of viewpoint matters here. In a scatter plot, each **row** is a point. In this picture, each **axis is a row** and each **column of data** is an arrow. With two orders, there are two axes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 360" role="img" style="max-width:460px;width:100%;font-family:sans-serif;font-size:13px">  
<title>Projection of y onto the column space (svg_diagram)</title>  
<line x1="60" y1="320" x2="400" y2="320" stroke="currentColor" />  
<line x1="60" y1="320" x2="60" y2="45" stroke="currentColor" />  
<line x1="60" y1="320" x2="390" y2="210" stroke="`#888888`" stroke-dasharray="6 4" />  
<line x1="60" y1="320" x2="260" y2="120" stroke="`#3b82f6`" stroke-width="2.5" />  
<line x1="60" y1="320" x2="300" y2="240" stroke="`#10b981`" stroke-width="3" />  
<line x1="300" y1="240" x2="260" y2="120" stroke="`#ef4444`" stroke-width="2.5" />  
<path d="M288.6,243.8 L284.8,232.4 L296.2,228.6" fill="none" stroke="currentColor" />  
<circle cx="180" cy="280" r="4" fill="currentColor" />  
<circle cx="260" cy="120" r="5" fill="`#3b82f6`" />  
<circle cx="300" cy="240" r="5" fill="`#10b981`" />  
<text x="165" y="300" fill="currentColor">x = (3,1)</text>  
<text x="268" y="115" fill="`#3b82f6`">y = (5,5)</text>  
<text x="305" y="258" fill="`#10b981`">ŷ = (6,2)</text>  
<text x="290" y="175" fill="`#ef4444`">r = (−1,3)</text>  
<text x="215" y="295" fill="`#888888`">dashed: every w·x</text>  
<text x="190" y="345" fill="currentColor">value for order 1</text>  
<text x="20" y="30" fill="currentColor">value for order 2</text>  
</svg>

Think of light falling **at right angles onto the dashed line**. The shadow of $y$ is $\hat y$. This is the projection onto a direction you already know:

$$
w = \frac{x\cdot y}{x\cdot x} = \frac{20}{10} = 2,\qquad x\cdot r = 3(-1) + 1(3) = 0
$$

#### Step 3: Worked example with two columns

Take $x = (1,2,3)$ and $y = (2,3,7)$, and fit `ŷ = a + b·x`. The intercept is a column of ones, written $\mathbf 1$.

**1. Build the pieces**, because the normal equations need them:

$$
X^\top X = \begin{bmatrix}3&6\\6&14\end{bmatrix},\qquad X^\top y = \begin{bmatrix}12\\29\end{bmatrix}
$$

**2. Solve.** The first equation gives $a = 4 - 2b$. Substituting into the second gives $b = 2.5$, so $a = -1$.

**3. Predict and subtract**, to see what the model could not reach:

| Row | $x$ | $y$ | $\hat y$ | $r$ |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | 1.5 | 0.5 |
| 2 | 2 | 3 | 4.0 | −1.0 |
| 3 | 3 | 7 | 6.5 | 0.5 |

**4. Check the right angles**, against **each** column:

- $\mathbf 1\cdot r = 0.5 - 1 + 0.5 = 0$
- $x\cdot r = 0.5 - 2 + 1.5 = 0$

There are now three rows, so we are in 3D. The predictions $a\mathbf 1 + bx$ fill a flat **plane** through the origin. The vector $y$ sticks out of that plane, $\hat y$ is its shadow on it, and $r$ stands straight up from the plane.

#### Step 4: The general rule

- The **column space** of $X$ is the set of all $Xw$, meaning all linear combinations of the columns.
- The **orthogonal projection** $\hat y$ is the vector in that space whose miss is at right angles to every column:

$$
X^\top (y - \hat y) = 0 \quad\Longleftrightarrow\quad X^\top r = 0
$$

This is the normal equations rearranged: $X^\top X w = X^\top y$ becomes $X^\top(y - Xw) = 0$.

### First-Principles Mechanism & Misconceptions

#### Why a right angle means "closest"

**Claim:** if $X^\top r = 0$, no other weights give a smaller squared error.

**Proof.** Take any other weights $v$. Split its miss into two parts:

$$
y - Xv = \underbrace{(y - Xw)}_{r} + \underbrace{X(w - v)}_{d}
$$

The part $d$ lies in the column space, so $r\cdot d = (X^\top r)\cdot(w-v) = 0$. Expanding the square, the cross term therefore vanishes:

$$
\lVert y - Xv\rVert^2 = \lVert r\rVert^2 + \lVert d\rVert^2 \ge \lVert r\rVert^2
$$

This is Pythagoras. Any move away from $\hat y$ only adds error. ∎

**When the picture changes**

| Situation | What happens |
| --- | --- |
| Columns are independent | One $\hat y$ and one $w$ |
| Columns are dependent | Still one $\hat y$, but many $w$ produce it |
| Rank equals the number of rows | The column space holds everything, so $\hat y = y$ and $r = 0$ |
| No column of ones | The residuals need not sum to zero |

#### $R^2$: compared with doing almost nothing

The baseline predicts the mean $\bar y$ for every row. Define:

$$
SSE = \sum_i (y_i - \hat y_i)^2,\qquad SST = \sum_i (y_i - \bar y)^2,\qquad R^2 = 1 - \frac{SSE}{SST}
$$

For the three-row example, $\bar y = 4$, $SST = 4 + 1 + 9 = 14$ and $SSE = 1.5$. So $R^2 = 1 - 1.5/14 \approx 0.893$. The model removed about 89% of the baseline's squared error.

| $R^2$ | Meaning |
| --- | --- |
| 1 | No error |
| 0 | No better than the constant $\bar y$ |
| below 0 | Worse than the constant $\bar y$ |

On **training** data **with an intercept**, $0 \le R^2 \le 1$. The reason: "predict $\bar y$ always" is one of the candidate weight choices, so the best fit cannot do worse than it. If every $y$ is identical, $SST = 0$ and $R^2$ is undefined.

#### Faded example

> [!question] Fill the gaps  
> Data: $x = (0,1,2,3)$, $y = (1,2,2,5)$. The solver returned $a = 0.7$, $b = 1.2$. Find $\hat y$, $r$, both right-angle checks, and $R^2$.

> [!check]- Answer & Why
>
> - $\hat y = (0.7, 1.9, 3.1, 4.3)$
> - $r = (0.3, 0.1, -1.1, 0.7)$
> - $\mathbf 1\cdot r = 0$ and $x\cdot r = 0 + 0.1 - 2.2 + 2.1 = 0$, so $r$ is at right angles to the column space.
> - $\bar y = 2.5$, $SSE = 1.8$, $SST = 9$, so $R^2 = 0.8$.
>
> The checks confirm that the weights solve least squares. They say nothing about whether a straight line suits the world.

#### Misconception 1: "A high $R^2$ means the model has the right form"

A **residual plot** puts each residual (vertical) against its fitted value or a feature (horizontal). You look for leftover structure.

> [!question] Predict  
> For $x = 1,\dots,7$ and $y = x^2$, the best straight line is $\hat y = -12 + 8x$, with $R^2 = 0.955$. Is a straight line the right shape? What will the residuals look like, left to right?

> [!check]- Answer & Why (Refute)  
> No. The residuals are $5, 0, -3, -4, -3, 0, 5$: a clean **U shape**. The line predicts too low at both ends and too high in the middle. It also predicts $-4$ at $x=1$, although every true value is positive.
>
> $R^2$ is high because the line beats a flat constant by a wide margin. Beating a weak baseline is a different claim from having the right shape.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 245" role="img" style="max-width:460px;width:100%;font-family:sans-serif;font-size:13px">  
<title>Residuals against fitted values, showing a U shape (svg_diagram)</title>  
<line x1="70" y1="30" x2="70" y2="215" stroke="currentColor" />  
<line x1="70" y1="130" x2="400" y2="130" stroke="currentColor" stroke-dasharray="6 4" />  
<polyline points="84,50 132,130 180,178 228,194 276,178 324,130 372,50" fill="none" stroke="`#888888`" />  
<g fill="`#ef4444`">  
<circle cx="84" cy="50" r="5" /><circle cx="132" cy="130" r="5" /><circle cx="180" cy="178" r="5" /><circle cx="228" cy="194" r="5" /><circle cx="276" cy="178" r="5" /><circle cx="324" cy="130" r="5" /><circle cx="372" cy="50" r="5" />  
</g>  
<text x="45" y="54" fill="currentColor">+5</text>  
<text x="55" y="134" fill="currentColor">0</text>  
<text x="45" y="198" fill="currentColor">−4</text>  
<text x="30" y="20" fill="currentColor">residual</text>  
<text x="200" y="232" fill="currentColor">fitted value ŷ</text>  
</svg>

**Repair:** $R^2$ measures the **size** of the leftover error. A residual plot shows its **shape**. You need both.

Because $X^\top r = 0$, training residuals can never show an overall **straight tilt** against the fitted values or against any included column. The fit has already used up every such trend. Look for bends, changes in spread and isolated points. If you do see a clear tilt, suspect a bug.

```mermaid
flowchart TD
    A["Fit on training rows"] --> B{"Is Xᵀr close to zero?"}
    B -- "No" --> C["Solver or code bug"]
    B -- "Yes" --> D{"What does the residual plot show?"}
    D -- "Bend or U shape" --> E["The model's shape misses something"]
    D -- "Funnel" --> F["Error size changes with the level"]
    D -- "Lone far point" --> G["Inspect that row"]
    D -- "No visible pattern" --> H["Form not contradicted"]
    H --> I["Still score on held-out rows"]
```

"No visible pattern" is not proof. Also plot residuals against each feature, and against things you left out, such as the date of collection. A point far out in $x$ can pull the line toward itself and end up with a deceptively small residual.

#### Misconception 2: "$R^2$ is a square, so it cannot be negative"

> [!question] Predict  
> Keep the line $\hat y = -12 + 8x$. Score it on new rows $x = (10, 11, 12)$ with $y = (100, 121, 144)$. What range will $R^2$ fall in?

> [!check]- Answer & Why (Refute)  
> Predictions are $(68, 76, 84)$ and misses are $(32, 45, 60)$, so $SSE = 6649$. The mean of these $y$ values is about 121.7, giving $SST \approx 968.7$.
>
> $$
> R^2 = 1 - \frac{6649}{968.7} \approx -5.86
> $$
>
> The line has about seven times the squared error of a constant. These rows lie outside the training range, where the wrong shape hurts badly.

**Repair:** read $R^2$ as "1 minus a ratio of errors". A ratio above 1 makes it negative. This can also happen on training data without an intercept: for $x=(1,2,3)$, $y=(5,4,3)$, the fit `ŷ = w·x` gives $R^2 \approx -6.71$.

On test data, this unit uses the mean of the **test** targets in $SST$, as scikit-learn's `r2_score` does. That mean is only a scoring ruler. You would not know it at prediction time.

#### Why training $R^2$ never falls when you add a column

The old weights are still available: give the new column weight 0. The column space can only stay the same or grow, so the smallest $SSE$ cannot rise. $SST$ depends only on $y$.

> [!question] Predict, then run  
> There are 20 training rows and one useful feature. You add up to 18 columns of pure random numbers. What happens to training $R^2$ and to test $R^2$?

```python
import numpy as np

def fit_least_squares(X, y):
    return np.linalg.solve(X.T @ X, X.T @ y)

def r_squared(y, y_hat):
    sse = np.sum((y - y_hat) ** 2)
    sst = np.sum((y - y.mean()) ** 2)
    assert sst > 0, "R^2 is undefined when all targets are equal"
    return 1 - sse / sst

rng = np.random.default_rng(0)
n_train, n_test, max_junk = 20, 200, 18

def make_data(n):
    x = rng.uniform(0, 10, n)
    y = 3 + 2 * x + rng.normal(0, 4, n)          # trend plus random scatter
    junk = rng.standard_normal((n, max_junk))    # unrelated to y
    return np.column_stack([np.ones(n), x, junk]), y

X_tr, y_tr = make_data(n_train)
X_te, y_te = make_data(n_test)

previous = -np.inf
for k in [0, 1, 5, 10, 15, 18]:
    A, B = X_tr[:, :2 + k], X_te[:, :2 + k]
    w = fit_least_squares(A, y_tr)               # training rows only
    assert np.allclose(A.T @ (y_tr - A @ w), 0, atol=1e-6)
    train, test = r_squared(y_tr, A @ w), r_squared(y_te, B @ w)
    assert train >= previous - 1e-9              # never falls
    previous = train
    print(f"junk={k:2d}  train={train:.3f}  test={test:.3f}")
```

> [!check]- Answer & Why
>
| Junk columns | Train $R^2$ | Test $R^2$ |
| --- | --- | --- |
| 0 | 0.817 | 0.596 |
| 1 | 0.818 | 0.598 |
| 5 | 0.882 | 0.459 |
| 10 | 0.947 | 0.250 |
| 15 | 0.983 | −0.541 |
| 18 | 1.000 | −0.927 |
>
> Training $R^2$ climbs to 1 because 20 independent columns span all 20 row directions. Test $R^2$ collapses because the junk weights fit accidents of the training rows. It can rise slightly by luck, as it did at one junk column.

### Contrasting Cases

|  | A: wrong shape | B: wide scatter | C: **non-example** of evidence |
| --- | --- | --- | --- |
| Data | $y=x^2$, 7 rows | 8 rows, below | 2 rows, intercept and slope, different $x$ and $y$ values |
| Training $R^2$ | 0.955 | 0.247 | 1 |
| Residuals | U shape | No clear bend or funnel | All zero |
| Conclusion | Straight line misses structure | Line not contradicted; $x$ explains little | Nothing learned about the form |

Case B uses $x = 1,\dots,8$ and $y = (12.5, 9, 9.5, 14, 10.5, 15, 15.5, 12)$. The fit is $10 + 0.5x$, and every residual is $+2$ or $-2$.

**A fourth pattern, the funnel:** residuals sit within ±1 for small fitted values and within ±20 for large ones. The trend may be right, but one overall error number hides that large predictions are far less reliable.

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> Explain why the best predictions must satisfy $X^\top r = 0$. Use the words "column space" and "closest".

> [!check]- Answer & Why  
> Every possible prediction lies in the column space, and least squares picks the one closest to $y$. If $r$ had a nonzero dot product with some column, a small move along that column (in the matching direction) would reduce the distance. So at the closest point, $r$ is at right angles to every column, and therefore to the whole column space.

> [!question] 2. Produce and diagnose  
> Fit `ŷ = a + b·x` by hand to $x = (1,2,3,4)$, $y = (2,3,5,10)$. Report $a$, $b$, $r$ and $R^2$. Then say what the residuals suggest.

> [!check]- Answer & Why  
> $a = -1.5$, $b = 2.6$, $r = (0.9, -0.7, -1.3, 1.1)$, and $R^2 = 1 - 4.2/38 \approx 0.889$.
>
> The signs run $+, -, -, +$, which suggests a bend despite the high $R^2$. Four rows are weak evidence, so collect more before concluding.

> [!question] 3. Implement  
> Write `project(X, y)` returning `y_hat`, `r` and training $R^2$. Include an assert that would catch wrong weights.

> [!check]- Answer & Why
>
> 
>
```python
def project(X, y):
    w = np.linalg.solve(X.T @ X, X.T @ y)
    y_hat = X @ w
    r = y - y_hat
    assert np.allclose(X.T @ r, 0, atol=1e-8)
    sst = np.sum((y - y.mean()) ** 2)
    assert sst > 0
    return y_hat, r, 1 - np.sum(r ** 2) / sst
```
>
> The assert tests the defining right-angle property. It checks the computation, not the model's form. On question 2's data you should get $R^2 \approx 0.889$. For much larger numbers, the tolerance would need to scale with the data.

> [!question] 4. Discriminate  
> All three reports are training results for a fit **with** an intercept. Which claim a result that cannot be correct?  
> (a) $R^2 = 0.02$. (b) Residuals sum to 37.5. (c) Residuals form a U shape.

> [!check]- Answer & Why  
> **(b).** The column of ones forces $\mathbf 1\cdot r = 0$, apart from tiny rounding. (a) is a weak but legal fit. (c) is a legal fit with a poorly chosen shape.

> [!question] 5. Novel transfer  
> A house-price model has test $R^2 = 0.62$. A teammate adds the column "agent commission paid on this sale", and test $R^2$ becomes 0.999. Should you ship it?

> [!check]- Answer & Why  
> No. Commission is typically calculated from the sale price and is unknown before the sale, so it fails **prediction-time availability**. This is leakage. A held-out test set does not catch it, because the test rows contain the same forbidden information. Geometrically, you added a column that points almost along $y$.

> [!question] 6. Spiral link: independence and projection  
> $X$ has columns $\mathbf 1$ and distance in metres. You add the same distance in kilometres. What happens to the column space, $\hat y$, $R^2$ and the weights?

> [!check]- Answer & Why  
> The new column is $0.001$ times an existing one, so the column space, $\hat y$ and $R^2$ are **unchanged**. The weights are **not unique**, because weight can be traded between the two distance columns. $X^\top X$ is not invertible, so `np.linalg.solve` may raise an error or, because of rounding, return unreliable weights.

### Retention Anchors

**Primitives**

- Column space: everything $Xw$ can be.
- $\hat y$: the shadow of $y$ on that space.
- $X^\top r = 0$: the right-angle check.
- $R^2 = 1 - SSE/SST$: improvement over a constant.
- Residual plot: the shape of what is left.

**Causal edges**

- Closest point → right angle → normal equations.
- Column of ones → residuals sum to zero.
- More columns → column space never shrinks → training $R^2$ never falls.
- Fitting accidents of the training rows → test $R^2$ can fall below zero.

**Refuted**

- ~~High $R^2$ means the right form.~~ A curve can hide under 0.955.
- ~~$R^2$ cannot be negative.~~ A model can be worse than the mean.
- ~~$X^\top r = 0$ validates the model.~~ It only validates the least squares solution.
