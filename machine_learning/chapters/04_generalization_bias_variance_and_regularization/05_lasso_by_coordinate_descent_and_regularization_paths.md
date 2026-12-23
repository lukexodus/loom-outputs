## Lasso by Coordinate Descent and Regularization Paths

### Advance Organizer

**Goal.** You will solve the lasso by hand and in code, trace how the weights change as λ changes, choose λ without leaking data, and say what a zero weight does and does not tell you.

**Three refreshers:**

- **Variance and covariance:** if a column has mean 0, the average of its squares is its variance, and the average product of two such columns is their covariance.
- **Cross-validation:** split the training data into k parts, fit on k−1 of them, score on the remaining one, and rotate.
- **Soft-thresholding:** $S(z,\lambda)$ moves $z$ toward zero by $\lambda$, and returns exactly 0 if $|z|\le\lambda$. So $S(3,1)=2$, $S(-3,1)=-2$ and $S(0.4,1)=0$.

**The problem to solve.** We have $n$ rows and $p$ features. We pick the weights $w$ that minimize

$$
J(w)=\frac{1}{2n}\sum_{i=1}^{n}\Big(y_i-\sum_{j=1}^{p}x_{ij}w_j\Big)^2+\lambda\sum_{j=1}^{p}|w_j|
$$

The first part measures error and the second is the L1 penalty. The factor $\frac{1}{2n}$ is a convention, also used by the scikit-learn library. A different scaling in front of the error changes what number λ means.

**When this applies:** a numeric target, a model that is linear in its parameters, and a wish for some weights to be exactly zero.

**Preparation.** Subtract each column's mean from it, and subtract the mean of $y$ from $y$. The unpenalized intercept is then handled by adding the mean of $y$ back at prediction time. Also **standardize** each column (divide by its standard deviation), so the penalty treats all features on the same scale.

> [!question] Entry Prediction  
> Two standardized features have correlation 0.6. Their average products with $y$ are $c_1=5$ and $c_2=4$, and $\lambda=1$.
>
> A shortcut says to soft-threshold each one once: $w_1=S(5,1)=4$ and $w_2=S(4,1)=3$. Is this the minimizer? If not, should the true weights be larger or smaller?

> [!check]- Answer & Why  
> It is not, and the true weights are **smaller**: $(3.4375,\ 0.9375)$.
>
> The two features carry overlapping information. The shortcut lets each one claim the shared part of $y$, so it gets counted twice. Each weight must be computed from what the *other* features have not yet explained.

---

### Conceptual Why + Worked Example

#### Step 1: Change one weight at a time

**Coordinate descent** means: freeze every weight but one, minimize exactly over that one, then move to the next. A "coordinate" is one weight, and one pass through all of them is a **sweep**.

In *Walking Downhill in One and Two Dimensions*, gradient descent moved all weights together along the slope. Here we move parallel to one axis at a time. This suits the lasso because $|w_j|$ has a kink (a sharp corner with no derivative) at zero, yet the one-weight problem still has an exact answer.

**Derivation.** Define the **partial residual**, which is what is left of $y$ after all features *except* $j$ have made their contribution:

$$
r^{(j)}_i=y_i-\sum_{k\ne j}x_{ik}w_k
$$

As a function of $w_j$ alone, expanding the square gives

$$
J=\text{constant}-\rho_j w_j+\frac{z_j}{2}w_j^2+\lambda|w_j|,\qquad \rho_j=\frac1n\sum_i x_{ij}r^{(j)}_i,\quad z_j=\frac1n\sum_i x_{ij}^2
$$

Divide by $z_j>0$, which does not move the minimizer, and complete the square:

$$
\frac12\Big(w_j-\frac{\rho_j}{z_j}\Big)^2+\frac{\lambda}{z_j}|w_j|+\text{constant}
$$

This is the one-variable problem that soft-thresholding solves:

$$
\boxed{w_j\leftarrow \frac{S(\rho_j,\lambda)}{z_j}}
$$

For standardized columns $z_j=1$.

#### Step 2: Trace it by hand

For standardized columns, linearity of sums gives a shortcut:

$$
\rho_j=c_j-\sum_{k\ne j}G_{jk}w_k
$$

Here $c_j$ is the average product of feature $j$ with $y$, and $G_{jk}$ is the average product of features $j$ and $k$ (their correlation).

A real dataset with $c_1=5$, $c_2=4$ and $G_{12}=0.6$:

| row | $x_1$ | $x_2$ | $y$ |
| --- | --- | --- | --- |
| 1 | 1 | 1.4 | 6.25 |
| 2 | 1 | −0.2 | 3.75 |
| 3 | −1 | 0.2 | −3.75 |
| 4 | −1 | −1.4 | −6.25 |

Start at $w=(0,0)$ with $\lambda=1$. Each update uses the **newest** value of the other weight.

| sweep | $\rho_1=5-0.6w_2$ | $w_1=S(\rho_1,1)$ | $\rho_2=4-0.6w_1$ | $w_2=S(\rho_2,1)$ |
| --- | --- | --- | --- | --- |
| 1 | 5 | 4 | 1.6 | 0.6 |
| 2 | 4.64 | 3.64 | 1.816 | 0.816 |
| 3 | 4.5104 | 3.5104 | 1.894 | 0.894 |
| limit | 4.4375 | **3.4375** | 1.9375 | **0.9375** |

The limit comes from solving $w_1=4-0.6w_2$ and $w_2=3-0.6w_1$ together.

#### Step 3: Verify the answer independently

Let $g_j=\frac1n\sum_i x_{ij}r_i$, where $r$ is the **full** residual. This measures how strongly feature $j$ still lines up with the error. The subgradient condition for a minimum says:

- If $w_j\ne0$, then $g_j=\lambda\cdot\text{sign}(w_j)$.
- If $w_j=0$, then $|g_j|\le\lambda$.

At our answer, $g_1=5-3.4375-0.6(0.9375)=1$ and $g_2=4-0.6(3.4375)-0.9375=1$. Both equal $+\lambda$, so the answer is correct.

The shortcut $(4,3)$ gives $g_1=-0.8$ and $g_2=-1.4$. The negative signs show that it overshot.

**Why it converges.** Each update is an exact minimization, so $J$ never goes up. For a convex squared error plus a penalty that splits into one term per weight, coordinate descent reaches the global minimum (an established theorem, not proved here).

**Why correlation slows it.** With both weights nonzero, the distance to the answer shrinks by a factor of $G_{12}^2$ per sweep. Here that is $0.36$. At correlation 0.999 it is about 0.998, which can require thousands of sweeps.

#### Step 4: The code

```python
import numpy as np

def soft(z, t):
    return np.sign(z) * max(abs(z) - t, 0.0)

def lasso_cd(X, y, lam, w0=None, tol=1e-9, max_sweeps=200_000):
    # X: centred columns, none constant. y: centred.
    n, p = X.shape
    w = np.zeros(p) if w0 is None else w0.copy()
    z = (X ** 2).sum(axis=0) / n
    r = y - X @ w                      # invariant: r is always y - Xw
    for sweep in range(max_sweeps):
        biggest = 0.0
        for j in range(p):
            old = w[j]
            rho = X[:, j] @ r / n + z[j] * old   # adds feature j back
            w[j] = soft(rho, lam) / z[j]
            r -= X[:, j] * (w[j] - old)          # restore the invariant
            biggest = max(biggest, abs(w[j] - old))
        if biggest < tol:
            return w
    raise RuntimeError("did not converge")

def check_optimal(X, y, w, lam, tol=1e-6):
    g = X.T @ (y - X @ w) / len(y)
    on = w != 0
    assert np.allclose(g[on], lam * np.sign(w[on]), rtol=0, atol=tol)
    assert np.all(np.abs(g[~on]) <= lam + tol)

x1 = np.array([1., 1., -1., -1.])
u  = np.array([1., -1., 1., -1.])
X = np.column_stack([x1, 0.6*x1 + 0.8*u])
y = 5*x1 + 1.25*u
w = lasso_cd(X, y, 1.0)
check_optimal(X, y, w, 1.0)
print(w)                               # [3.4375 0.9375]
```

The code keeps the full residual `r` up to date, so it never has to rebuild a partial residual from scratch.

#### Step 5: The regularization path

A **regularization path** is the whole set of solutions as λ goes from strong to weak. Each feature's weight becomes a curve.

**Where it starts.** At $w=0$ we have $g_j=c_j$. So all weights are zero exactly when $\lambda\ge\max_j|c_j|$. Call this $\lambda_{\max}$. Here it is 5.

**Feature 1 enters.** Just below 5, only $w_1$ is nonzero: $w_1=5-\lambda$.

**Feature 2 enters.** Its alignment with the error is then $g_2=4-0.6(5-\lambda)=1+0.6\lambda$. It stays out while $g_2\le\lambda$, which means $\lambda\ge2.5$.

**Both active.** Solving the two equations gives $w_1=4.0625-0.625\lambda$ and $w_2=1.5625-0.625\lambda$.

| λ | 5 | 4 | 3 | 2.5 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $w_1$ | 0 | 1 | 2 | 2.5 | 2.8125 | 3.4375 | 4.0625 |
| $w_2$ | 0 | 0 | 0 | 0 | 0.3125 | 0.9375 | 1.5625 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img" style="max-width:100%;height:auto">  
<title>Lasso path for the worked example (svg_diagram)</title>  
<text x="260" y="22" text-anchor="middle" font-size="14" fill="#888">Lasso path for the worked example (svg_diagram)</text>  
<line x1="60" y1="240" x2="470" y2="240" stroke="#888" />  
<line x1="60" y1="240" x2="60" y2="45" stroke="#888" />  
<g font-size="12" fill="#888" text-anchor="middle">  
<text x="60" y="258">5</text><text x="140" y="258">4</text><text x="220" y="258">3</text><text x="300" y="258">2</text><text x="380" y="258">1</text><text x="460" y="258">0</text>  
<text x="260" y="282">λ (strong penalty on the left, weak on the right)</text>  
<text x="46" y="244">0</text><text x="46" y="199">1</text><text x="46" y="154">2</text><text x="46" y="109">3</text><text x="46" y="64">4</text>  
</g>  
<line x1="260" y1="240" x2="260" y2="50" stroke="#888" stroke-dasharray="4 4" />  
<text x="266" y="62" font-size="12" fill="#888">x2 enters at λ = 2.5</text>  
<polyline points="60,240 260,127.5 460,57.2" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="60,240 260,240 460,169.7" fill="none" stroke="`#d97706`" stroke-width="3" />  
<text x="468" y="60" font-size="13" fill="`#2563eb`">w1</text>  
<text x="468" y="173" font-size="13" fill="`#d97706`">w2</text>  
</svg>

The curves are straight between the points where a feature enters or leaves. In code, we walk from large λ to small and start each solve from the previous answer. This is a **warm start**, and it saves sweeps.

```python
def lasso_path(X, y, lams):            # lams ordered large -> small
    W, w = [], None
    for lam in lams:
        w = lasso_cd(X, y, lam, w0=w)
        W.append(w)
    return np.array(W)                 # shape (number of lams, p)
```

#### Step 6: Choose λ without leakage

The path offers many models. As in *Validation, Cross-Validation and Learning Curves*, we let held-out folds choose. Scaling statistics must be computed **inside** each fold.

```mermaid
flowchart TD
    A[All data] --> T[Test set: locked away]
    A --> B[Training set]
    B --> C[Split into 5 folds]
    C --> D[Compute means and scales on 4 folds only]
    D --> E[Fit the path on those 4 folds]
    E --> F[Score every lambda on the 5th fold]
    F -->|repeat for each fold| D
    F --> G[Average the errors and pick the best lambda]
    G --> H[Refit scaler and weights on the whole training set]
    H --> I[Score once on the test set]
    T --> I
```

The experiment below has 20 features, but only the first 3 truly affect $y$ (true weights 3, −2, 1.5). The noise variance is 4, so no model can be expected to have an error below 4 on new data.

```python
def fit_scaler(X, y):
    return X.mean(axis=0), X.std(axis=0), y.mean()

def cv_mse(X, y, lams, k=5, seed=0):
    idx = np.random.default_rng(seed).permutation(len(y))
    folds = np.array_split(idx, k)
    err = np.zeros((k, len(lams)))
    for i, va in enumerate(folds):
        tr = np.concatenate([f for m, f in enumerate(folds) if m != i])
        mu, sd, ym = fit_scaler(X[tr], y[tr])      # training folds only
        W = lasso_path((X[tr] - mu) / sd, y[tr] - ym, lams)
        pred = (X[va] - mu) / sd @ W.T + ym        # (rows, lams)
        err[i] = ((y[va][:, None] - pred) ** 2).mean(axis=0)
    return err.mean(axis=0)

def run(seed):
    rng = np.random.default_rng(seed)
    w_true = np.zeros(20); w_true[:3] = [3, -2, 1.5]
    X = rng.normal(size=(1100, 20))
    y = X @ w_true + rng.normal(0, 2, 1100)
    Xtr, ytr, Xte, yte = X[:100], y[:100], X[100:], y[100:]

    mu, sd, ym = fit_scaler(Xtr, ytr)
    Xs, yc = (Xtr - mu) / sd, ytr - ym
    lam_max = np.abs(Xs.T @ yc).max() / len(yc)
    lams = lam_max * np.logspace(0, -3, 60)        # candidate values only
    best = lams[np.argmin(cv_mse(Xtr, ytr, lams))]

    w = lasso_cd(Xs, yc, best)
    check_optimal(Xs, yc, w, best)
    test_mse = np.mean((yte - ((Xte - mu) / sd @ w + ym)) ** 2)
    base_mse = np.mean((yte - ym) ** 2)
    print(seed, round(best, 3), np.count_nonzero(w),
          np.count_nonzero(w[:3]), round(test_mse, 2), round(base_mse, 2))

for seed in range(5):
    run(seed)
```

The λ grid is built from the whole training set. This only decides which candidates get tried. Every fold score still comes from a fit that never saw that fold, and the test set plays no part.

| data seed | chosen λ | nonzero weights | true features kept | test MSE | baseline MSE |
| --- | --- | --- | --- | --- | --- |
| 0 | 0.187 | 6 | 3 | 5.32 | 20.54 |
| 1 | 0.144 | **11** | 3 | 4.22 | 18.88 |
| 2 | 0.221 | 6 | 3 | 5.10 | 21.08 |
| 3 | 0.281 | 3 | 3 | 4.13 | 18.78 |
| 4 | 0.245 | 8 | 3 | 4.25 | 18.45 |

Prediction is far better than the baseline (always predicting the training mean). The selected set is often much larger than the true set.

To **plot weights against λ**, add these lines inside `run`:

```python
    import matplotlib.pyplot as plt
    plt.plot(lams, lasso_path(Xs, yc, lams))   # one curve per feature
    plt.xscale("log"); plt.gca().invert_xaxis()
    plt.axvline(best, color="k", linestyle="--")
    plt.xlabel("lambda (strong -> weak)"); plt.ylabel("weight")
    plt.show()
```

---

### Faded Example

Two standardized features have $G_{12}=0.5$, $c_1=2$, $c_2=6$, and $\lambda=1$. Fill in every blank before opening the key.

> [!question] Complete the trace
>
> 1. $\lambda_{\max}=$ ____
> 2. Sweep 1: $\rho_1=2$, so $w_1=1$. Then $\rho_2=$ ____ and $w_2=$ ____
> 3. Sweep 2: $\rho_1=$ ____, $w_1=$ ____, $\rho_2=$ ____, $w_2=$ ____
> 4. Check at the end: $g_1=$ ____, $g_2=$ ____. Are both conditions met?
> 5. From memory, write the line of `lasso_cd` that keeps `r` equal to `y - Xw`.

> [!check]- Answer & Why
>
> 1. $\lambda_{\max}=\max(2,6)=6$. Above this, no feature lines up with $y$ strongly enough to pay the penalty.
> 2. $\rho_2=6-0.5(1)=5.5$, so $w_2=4.5$. It uses the new $w_1$.
> 3. $\rho_1=2-0.5(4.5)=-0.25$, so $w_1=0$. Then $\rho_2=6$ and $w_2=5$.
> 4. $g_1=2-0.5(5)=-0.5$, and $|-0.5|\le1$, so zero is correct. $g_2=6-5=1=+\lambda$. Both hold.
> 5. `r -= X[:, j] * (w[j] - old)`. Only feature $j$ changed, so only its contribution needs correcting.
>
> **What to notice:** $w_1$ switched on and then off again. Although $c_1=2$ exceeds λ, what feature 1 has in common with $y$ is covered once feature 2 gets its weight. A sweep's early zeros and nonzeros are not final.

---

### Boundary Conditions & Failure Modes

#### Selection instability under correlation

**Selection instability** means that *which* features get nonzero weights changes when the data changes only slightly. It is most severe among strongly correlated features.

**Extreme case: two identical columns.** Let $c_1=c_2=5$, $G_{12}=1$, $\lambda=1$. Updating feature 1 first gives $w_1=4$. Then $\rho_2=5-4=1$, so $w_2=0$. Updating feature 2 first gives $(0,4)$ instead.

Every split $(a,\,4-a)$ with $0\le a\le4$ gives the same predictions and the same penalty. The minimizer is not unique, and the update order picked the "winner."

**Near-identical columns.** The following data has two noisy copies of one hidden signal. We refit 200 times, each time on a random 90 of the 100 rows.

```python
rng = np.random.default_rng(17)
s = rng.normal(size=100)
a = s + 0.03 * rng.normal(size=100)
b = s + 0.03 * rng.normal(size=100)
y = 3 * s + rng.normal(0, 2, 100)
X = np.column_stack([a, b])

picker = np.random.default_rng(100)
counts, sums = {}, []
for t in range(200):
    keep = picker.choice(100, 90, replace=False)
    mu, sd, ym = fit_scaler(X[keep], y[keep])
    w = lasso_cd((X[keep] - mu) / sd, y[keep] - ym, 0.5)
    key = (bool(w[0] != 0), bool(w[1] != 0))
    counts[key] = counts.get(key, 0) + 1
    sums.append(w.sum())
print(np.corrcoef(a, b)[0, 1], counts, min(sums), max(sums))
```

| Result over 200 refits (correlation 0.999) | Count |
| --- | --- |
| both features selected | 97 |
| only `a` | 54 |
| only `b` | 49 |

One refit gave weights $(0,\ 2.69)$ and another $(2.36,\ 0)$. Yet the **sum** of the two weights stayed between 2.11 and 2.79. The combined effect is far more stable than the way it is split. This data seed was picked to show the flip clearly, and how often it happens varies from dataset to dataset.

#### Misconception 1: "A zero weight proves the feature is irrelevant"

It does not, for two separate reasons:

- **Another feature covers it.** In the experiment above, `b` is zero in some refits, although it tracks the signal as well as `a` does.
- **The relationship is not linear.** Take $x=(-1,0,1)$ and $y=x^2=(1,0,1)$. Here $x$ determines $y$ completely, but their covariance is 0, so the lasso gives $x$ zero weight at every λ. Adding $x^2$ as a feature (a basis expansion) reveals the link.

A zero means: *this fit, with these features in this form, at this λ, did not use it.*

#### Misconception 2: "The best λ for prediction recovers the true features"

In the table from Step 6, seed 1 kept 11 features when only 3 were real. A weaker penalty shrinks the real weights less, which helps prediction. It also admits small noise weights, which cost little prediction error.

Cross-validation scores prediction, not correctness of the selected set. Theoretical work (Meinshausen and Bühlmann, 2006) also shows that prediction-optimal tuning need not select the right features.

#### Other ways it breaks

- **Unscaled features.** Measuring a feature in metres instead of millimetres makes its weight 1000 times larger, and so changes its penalty.
- **Constant column in a fold.** Its standard deviation is 0, and standardizing divides by zero. Drop such columns using the training data.
- **Kinks that link weights.** Coordinate descent can get stuck. For $f=|w_1-w_2|+0.1(w_1^2+w_2^2)$ at $(1,1)$, changing either weight alone raises $f$. Moving both to $(0,0)$ lowers it from 0.2 to 0. The lasso penalty is safe because each term involves only one weight.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper with nothing above in view.

> [!question] Problem 1: solve and trace  
> Two standardized features have $G_{12}=0.5$, $c_1=-4$, $c_2=1$.
>
> 1. With $\lambda=1$, do two sweeps starting from zero, updating feature 1 first.
> 2. Find the exact solution and verify it.
> 3. Find $\lambda_{\max}$ and the λ at which the second feature enters the path.
> 4. A classmate says, "$|c_2|\le\lambda$, so $w_2$ must be 0." Respond.

> [!check]- Answer & Why  
> **1.** Sweep 1: $w_1=S(-4,1)=-3$. Then $\rho_2=1-0.5(-3)=2.5$, so $w_2=1.5$. Sweep 2: $\rho_1=-4-0.75=-4.75$, so $w_1=-3.75$. Then $\rho_2=2.875$, so $w_2=1.875$.
>
> **2.** With $w_1<0$ and $w_2>0$: $w_1=-3-0.5w_2$ and $w_2=-0.5w_1$. So $(w_1,w_2)=(-4,\,2)$. Check: $g_1=-4+4-1=-1$, which is $\lambda\cdot\text{sign}(w_1)$. And $g_2=1+2-2=1$. Both hold.
>
> **3.** $\lambda_{\max}=4$. Just below it, $w_1=-(4-\lambda)$, so $g_2=1+0.5(4-\lambda)=3-0.5\lambda$. This reaches λ at $\lambda=2$.
>
> **4.** Wrong. The test for a zero weight uses alignment with the **residual** $g_2$, not with the raw target. Once feature 1 is in the model, the residual contains something feature 2 can explain.

> [!question] Problem 2: transfer to a new case  
> An analyst predicts a hospital patient's recovery time from 40 measurements. She standardizes the full table, runs 5-fold cross-validation on all of it, and reports the lowest fold-average error as the expected error on new patients.
>
> The largest weight is on "number of follow-up visits," counted after discharge. Of two closely related blood pressure readings, one has weight zero, and she reports that it does not matter. Predictions are meant to be made at admission.
>
> Find four problems and give a fix for each.

> [!check]- Answer & Why
>
> 1. **Scaling leaks held-out information.** The validation folds helped set the means and scales. Fix: fit the scaler inside each training fold.
> 2. **The reported error is optimistic.** The same scores both chose λ and were reported, and the minimum of many noisy scores tends to flatter. Fix: lock away a test set first and score it once.
> 3. **A feature is unavailable at prediction time.** Follow-up visits happen later and may be a consequence of slow recovery. Fix: remove the column and refit everything. No choice of λ repairs this.
> 4. **The zero is over-read.** Correlated readings can swap places. Fix: refit on many subsamples, report how often each is selected, and treat the two as a group when interpreting. None of this shows that either one *causes* recovery.

---

### Retention Anchors

**Decision triggers**

- Want exact zeros in a linear model → lasso, solved by coordinate descent.
- Features in different units → standardize using training data only.
- Need λ → compute the path from $\lambda_{\max}$ downward with warm starts, then cross-validate.
- Want to report *which* features matter → check how often each is selected across subsamples.

**Invariants**

- Update: $w_j\leftarrow S(\rho_j,\lambda)/z_j$, where $\rho_j$ excludes feature $j$'s own contribution.
- In code: `r` always equals `y - Xw`.
- At the solution: $g_j=\lambda\cdot\text{sign}(w_j)$ if nonzero, and $|g_j|\le\lambda$ if zero.
- $\lambda\ge\lambda_{\max}$ → every weight is zero.

**Error traps**

- Soft-thresholding each $c_j$ once is exact only when features are uncorrelated.
- A small change per sweep does not guarantee you are close when correlation is high, so run the optimality check.
- Zero weight ≠ irrelevant.
- Best predicting λ ≠ true feature set.

**Next:** so far the target has been a number. The next unit turns to yes-or-no targets, starting with how to turn a model's score into a probability.
