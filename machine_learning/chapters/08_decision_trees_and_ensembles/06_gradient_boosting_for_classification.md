## Gradient Boosting for Classification

### Advance Organizer

**Goal:** derive the two numbers that drive a boosted classifier, then code it with NumPy:

1. what each new tree is **fitted to**
2. what each leaf **outputs**

**Refreshers**

- **Cross-entropy (ch05.it02):** it penalises a predicted probability $p$ for a label $y\in\{0,1\}$ by $-[y\ln p+(1-y)\ln(1-p)]$.
- **Boosting as gradient descent (ch08.it05):** each new tree nudges the current predictions in the direction that lowers the loss.

**Use this procedure when** the target is binary, the data are rows and columns of features, and a single tree or a linear boundary is not accurate enough.

**Terms used below**

| Term | Meaning |
| --- | --- |
| Stump | A tree with one split, so two leaves |
| Leaf | The group of rows that reach the same end of a tree |
| Score $F$ | The model's running total for a row, before it becomes a probability |
| $\nu$ ("nu") | Per-tree step size: the fraction of each tree's output that is added |

> [!question] Entry Prediction  
> The model currently says $p=1/3$ for every row. One leaf holds three rows, all with $y=0$. Their errors $y-p$ average $-1/3$.
>
> 1. What goes wrong if several trees each add $-1/3$ to the **probability**?
> 2. If you instead add $-1/3$ to the **log-odds** $\ln\frac{p}{1-p}$, is the correction large or small?

> [!check]- Answer & Why
>
> 1. $1/3 \to 0 \to -1/3$. The second tree already produces an impossible probability.
> 2. Small. The log-odds start at $\ln(0.5)=-0.693$ and move to $-1.026$, so $p$ only moves from $0.333$ to $0.264$, although all three labels are $0$.
>
> **Why:** corrections must be added on a scale with no upper or lower limit, and an error measured in probability units is not the right step size on that scale.

---

### Conceptual Why + Worked Example

#### 1. Add trees on the log-odds scale

This is **boosting in log-odds space**. From ch05.it01, the sigmoid turns any real number into a probability:

$$
p=\sigma(F)=\frac{1}{1+e^{-F}},\qquad F=\ln\frac{p}{1-p}
$$

Trees add to $F$, which can be any real number. You apply $\sigma$ only when you need a probability:

$$
F(x)=F_0+\nu\sum_{m=1}^{M}T_m(x),\qquad p(x)=\sigma\big(F(x)\big)
$$

Here $T_m(x)$ is the value of the leaf that row $x$ reaches in tree $m$, and $M$ is the number of trees.

> **Misconception: "the summed tree outputs are already probabilities."** They are log-odds. A sum of $-1.76$ means $p=0.147$, and a sum of $1.03$ means $p=0.737$. Neither sum is a valid probability on its own.

**Starting score.** Before any tree, use the one constant that minimises total cross-entropy. It gives $p$ equal to the fraction of positives $\bar y$ in the **training** data, so $F_0=\ln\frac{\bar y}{1-\bar y}$.

#### 2. What the tree fits: the pseudo-residual

Substitute $p=\sigma(F)$ into the loss for one row. Since $\ln p = F-\ln(1+e^F)$ and $\ln(1-p)=-\ln(1+e^F)$:

$$
L(y,F)=\ln(1+e^F)-yF
$$

Differentiate with respect to the score:

$$
\frac{\partial L}{\partial F}=\frac{e^F}{1+e^F}-y=p-y
$$

Gradient descent moves against the gradient, so the target for the next tree is

$$
r=y-p
$$

This is the **pseudo-residual**. It looks like an ordinary residual (truth minus prediction), but it is the negative slope of the loss with respect to the log-odds.

**Link to logistic regression:** there $F=w^\top x$, and the chain rule carries $p-y$ on to the weights, giving $X^\top(p-y)$. Boosting has no weight vector, so it stops at $p-y$ and lets a tree approximate the correction.

#### 3. What a leaf outputs: the Newton-step value

All rows in a leaf receive the same addition $\gamma$. The best $\gamma$ is where the slope of the leaf's total loss is zero:

$$
g(\gamma)=\sum_{i\in\text{leaf}}\big(\sigma(F_i+\gamma)-y_i\big)=0
$$

This equation generally has no simple rearrangement for $\gamma$. Instead, replace the curve $g$ with its **tangent line** at $\gamma=0$ and find where that line crosses zero:

$$
g(\gamma)\approx g(0)+g'(0)\,\gamma
$$

- $g(0)=-\sum(y_i-p_i)=-\sum r_i$
- $g'(0)=\sum p_i(1-p_i)$, because the derivative of $\sigma(F)$ is $p(1-p)$

Solving gives the **Newton-step leaf value** (a Newton step means jumping to the tangent line's zero):

$$
\boxed{\gamma=\frac{\sum_{i\in\text{leaf}}(y_i-p_i)}{\sum_{i\in\text{leaf}}p_i(1-p_i)}}
$$

The numerator says which way to move and how strongly. The denominator is the **curvature** $h=p(1-p)$ summed over the leaf: how fast the slope changes as the score moves.

> **Misconception: "the mean pseudo-residual is the right leaf value for every loss."** It is right for squared loss $\tfrac12(y-F)^2$, where the curvature is $1$ per row, so the denominator is just the row count. For cross-entropy the curvature is at most $0.25$, so the mean residual is at least 4 times smaller than the Newton value.

```mermaid
flowchart TD
    A["F0 = log-odds of training base rate"] --> B["Score F for each row"]
    B --> C["p = sigmoid of F"]
    C --> D["r = y - p"]
    C --> E["h = p times (1 - p)"]
    D --> S["Choose split by squared error on r"]
    S --> G["Leaf value = sum of r / sum of h"]
    D --> G
    E --> G
    G --> H["F = F + nu times leaf value"]
    H -->|"next round"| B
    H -->|"stop"| I["Output sigmoid of final F"]
```

The tree's **shape** comes from the squared-error split criterion applied to $r$. Its **leaf values** are then replaced by $\gamma$.

#### 4. Worked trace: two rounds by hand

Data: $x=[1,2,3,4,5,6]$, $y=[0,0,0,1,0,1]$, stumps, $\nu=0.5$ (deliberately large, so changes are visible).

**Start.** $\bar y=1/3$, so $F_0=\ln(0.5)=-0.693$ and every $p=1/3$.

**Round 1**

- **Residuals:** $r=-\tfrac13$ for each $y=0$ and $+\tfrac23$ for each $y=1$. *Why:* rows the model underrates get positive targets.
- **Split:** $x\le 3.5$ gives the lowest squared error on $r$. *Why:* it separates three pure zeros from the mixed rows.
- **Curvature:** $h=\tfrac13\cdot\tfrac23=\tfrac29$ per row.
- **Leaves:** left $\gamma=\frac{-1}{2/3}=-1.5$, right $\gamma=\frac{+1}{2/3}=+1.5$.
- **Update:** left $F=-0.693-0.75=-1.443$, so $p=0.191$. Right $F=-0.693+0.75=0.057$, so $p=0.514$.

How good is the Newton value? Compare the three options for each leaf:

| Leaf (labels) | Mean residual | Newton $\gamma$ | Exact best $\gamma$ |
| --- | --- | --- | --- |
| Left $(0,0,0)$ | $-0.33$ | $-1.5$ | $-\infty$ (pure leaf) |
| Right $(1,0,1)$ | $+0.33$ | $+1.5$ | $+1.386$ (gives $p=2/3$) |

Newton is an approximation. It is close on the mixed leaf and stays finite on the pure one.

**Round 2** uses the new probabilities.

| $x$ | $y$ | $p$ | $r=y-p$ | $h=p(1-p)$ |
| --- | --- | --- | --- | --- |
| 1, 2, 3 | 0 | 0.191 | $-0.191$ | 0.155 |
| 4 | 1 | 0.514 | $+0.486$ | 0.250 |
| 5 | 0 | 0.514 | $-0.514$ | 0.250 |
| 6 | 1 | 0.514 | $+0.486$ | 0.250 |

- **Split:** now $x\le 5.5$ wins. *Why:* the residuals changed, so the most useful question changed.
- **Leaves:** left $\gamma=\frac{-0.602}{0.963}=-0.625$, right $\gamma=\frac{0.486}{0.250}=1.945$. *Why:* each row contributes its own curvature.
- **Probabilities after the update:** $0.147$ for $x=1,2,3$; $0.436$ for $x=4,5$; $0.737$ for $x=6$.

Mean training loss falls from $0.637$ to $0.448$ to $0.364$. Row 4 got worse in round 2 ($p$ fell from $0.514$ to $0.436$) while the total improved.

#### 5. The same procedure in code

```python
import numpy as np

def sigmoid(F):
    return np.exp(-np.logaddexp(0, -F))           # no overflow for large |F|

def log_loss(y, F):
    return np.mean(np.logaddexp(0, F) - y * F)    # ln(1 + e^F) - yF

def best_split(X, r, min_leaf):
    best_sse, best = np.inf, None
    for j in range(X.shape[1]):
        values = np.unique(X[:, j])
        for t in (values[:-1] + values[1:]) / 2:  # midpoints
            left = X[:, j] <= t
            if min(left.sum(), (~left).sum()) < min_leaf:
                continue
            sse = sum(((r[s] - r[s].mean()) ** 2).sum() for s in (left, ~left))
            if sse < best_sse:
                best_sse, best = sse, (j, t)
    return best

class BoostedStumps:
    def __init__(self, n_rounds=100, step=0.1, min_leaf=1, lam=0.0):
        self.n_rounds, self.step = n_rounds, step
        self.min_leaf, self.lam = min_leaf, lam

    def fit(self, X, y):
        base = y.mean()
        assert 0 < base < 1, "training data needs both classes"
        self.F0 = np.log(base / (1 - base))
        self.stumps = []
        F = np.full(len(y), self.F0)
        for _ in range(self.n_rounds):
            p = sigmoid(F)
            r, h = y - p, p * (1 - p)
            split = best_split(X, r, self.min_leaf)
            if split is None:
                break
            j, t = split
            left = X[:, j] <= t
            # 1e-12 guards against 0/0; lam is explained under Boundary Conditions
            g_left, g_right = (r[s].sum() / (h[s].sum() + self.lam + 1e-12)
                               for s in (left, ~left))
            F = F + self.step * np.where(left, g_left, g_right)
            self.stumps.append((j, t, g_left, g_right))
        return self

    def decision_function(self, X):               # log-odds
        F = np.full(len(X), self.F0)
        for j, t, g_left, g_right in self.stumps:
            F += self.step * np.where(X[:, j] <= t, g_left, g_right)
        return F

    def predict_proba(self, X):
        return sigmoid(self.decision_function(X))

X = np.arange(1, 7, dtype=float).reshape(-1, 1)
y = np.array([0, 0, 0, 1, 0, 1])
model = BoostedStumps(n_rounds=2, step=0.5).fit(X, y)
assert np.allclose(model.stumps[0][1:], (3.5, -1.5, 1.5))
assert np.allclose(model.stumps[1][1:], (5.5, -0.62454, 1.94474), atol=1e-4)
assert np.allclose(model.predict_proba(X),
                   [0.14737] * 3 + [0.43649] * 2 + [0.73676], atol=1e-4)

# Central finite-difference check: r really is minus the slope of the loss
F, t, eps = np.array([-1.0, 0.0, 2.0]), np.array([1, 0, 0]), 1e-5
row_loss = lambda s: np.logaddexp(0, s) - t * s
numeric = -(row_loss(F + eps) - row_loss(F - eps)) / (2 * eps)
assert np.allclose(numeric, t - sigmoid(F))
```

---

### Faded Example

Data: $x=[1,2,3,4,5]$, $y=[1,1,0,1,0]$, one stump, $\nu=0.3$. The split $x\le 2.5$ is given.

> [!question] Fill the gaps
>
> 1. $\bar y=$ ___, $F_0=$ ___
> 2. Residuals $r=$ [___, ___, ___, ___, ___]
> 3. Curvature per row $h=$ ___
> 4. $\gamma_{\text{left}}=$ ___, $\gamma_{\text{right}}=$ ___
> 5. New $p$: left ___, right ___
> 6. Complete the code:
>
> 
>
```python
gamma = ________________________        # leaf value for the rows in mask s
F = F + ________________________        # update every row
```

> [!check]- Answer & Why
>
> 1. $\bar y=0.6$, $F_0=\ln 1.5=0.405$. The start is the training base rate, written as log-odds.
> 2. $r=[0.4,\,0.4,\,-0.6,\,0.4,\,-0.6]$. Each is $y-0.6$.
> 3. $h=0.6\times0.4=0.24$.
> 4. Left: $0.8/0.48=1.667$. Right: $-0.8/0.72=-1.111$. Sum $r$ and $h$ **within each leaf**.
> 5. Left: $F=0.405+0.3(1.667)=0.905$, so $p=0.712$. Right: $F=0.405-0.3(1.111)=0.072$, so $p=0.518$. Apply $\sigma$ after adding, never before.
> 6. Code:
>
> 
>
```python
gamma = r[s].sum() / h[s].sum()
F = F + step * np.where(left, g_left, g_right)
```
>
> Mean loss drops from $0.673$ to $0.559$, which confirms the direction of both leaves.

---

### Boundary Conditions & Failure Modes

#### Noisy labels keep attracting corrections

Suppose a row is mislabelled $y=0$ while the model, correctly reading its features, says $p=0.9$.

- Its residual is $-0.9$. A correctly labelled neighbour ($y=1$, $p=0.9$) has only $+0.1$.
- Later trees are therefore pulled toward "fixing" the wrong label.
- If it sits alone in a leaf, $\gamma=-0.9/0.09=-10$. At $p=0.99$ it would be $-100$.

The tangent-line step is unreliable when the summed curvature is close to zero and the residual is not.

**Depth alone does not stop memorisation.** On one feature with distinct values, enough stumps can build any step pattern, including one that isolates each noisy row.

| Control | What it limits | Cost if too strict |
| --- | --- | --- |
| Tree depth | How many features can interact in one tree | Misses combined effects |
| `min_leaf` | Leaves built around one or two rows | Misses small real groups |
| Step size $\nu$ | Influence of any single tree | Needs more rounds |
| Rounds (early stopping) | Total fitting to the training data | Underfitting |
| `lam` $=\lambda$ | Size of leaf values | Corrections shrink toward zero |

**Where $\lambda$ comes from:** add an L2 penalty $\tfrac{\lambda}{2}\gamma^2$ to the leaf's loss. It adds $\lambda$ to the slope of the tangent line, giving $\gamma=\sum r/(\sum h+\lambda)$. With $\lambda=1$, the $-10$ above becomes $-0.83$.

#### Other breaking points

- **One class only in training:** $F_0$ is infinite. The code stops with an assertion.
- **Overconfident probabilities:** many rounds can push $p$ toward $0$ or $1$. Check calibration on held-out data.
- **Leaky evaluation:** choosing the number of rounds is model selection. Use validation data or inner folds, and keep the test set for the final estimate. Grouped or time-ordered data need matching splits.
- **Scope:** this derivation covers two classes. More classes need one score per class and a softmax.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before attempting these.

> [!question] 1. One round by hand  
> $x=[1,2,3,4]$, $y=[0,1,1,1]$, $\nu=0.5$. Choose the best stump, compute both leaf values and the new probabilities. Then find the left-leaf probability if you had wrongly used the mean residual.

> [!check]- Answer & Why
>
> - $F_0=\ln 3=1.099$, $p=0.75$, $r=[-0.75,\,0.25,\,0.25,\,0.25]$, $h=0.1875$.
> - Split $x\le1.5$: both sides then have identical residuals, so the squared error is zero.
> - $\gamma_{\text{left}}=-0.75/0.1875=-4$ and $\gamma_{\text{right}}=0.75/0.5625=1.333$.
> - Left: $F=1.099-2=-0.901$, $p=0.289$. Right: $F=1.765$, $p=0.854$.
> - With the mean residual: $F=1.099-0.375=0.724$, $p=0.673$.
>
> **Why:** the mean residual ignores curvature and barely corrects the confidently wrong row. The value $-4$ from a single row is also a warning that `min_leaf=1` allows aggressive steps.

> [!question] 2. Code it from a blank file  
> Write `fit_with_early_stopping(X_tr, y_tr, X_va, y_va)`. It must return a boosted-stump model cut off at the round with the lowest validation log loss, and stop searching after `patience` rounds without improvement. Write your own fitting class first, then add this function. State which data may be used for the final performance report.

> [!check]- Answer & Why  
> Using the class above:
>
> 
>
```python
def fit_with_early_stopping(X_tr, y_tr, X_va, y_va,
                            max_rounds=500, step=0.1, patience=20, min_leaf=5):
    model = BoostedStumps(max_rounds, step, min_leaf).fit(X_tr, y_tr)
    F = np.full(len(y_va), model.F0)
    best_loss, best_m = log_loss(y_va, F), 0
    for m, (j, t, g_left, g_right) in enumerate(model.stumps, start=1):
        F = F + step * np.where(X_va[:, j] <= t, g_left, g_right)
        loss = log_loss(y_va, F)
        if loss < best_loss:
            best_loss, best_m = loss, m
        elif m - best_m >= patience:
            break
    model.stumps = model.stumps[:best_m]
    return model
```
>
> **Why it is valid:** tree $m$ never depends on later trees, so cutting the list afterwards gives the same model as stopping at round $m$. This version fits all rounds first, which is simple but wastes time.
>
> **Reporting:** neither the training loss nor `best_loss` is an unbiased estimate, because `best_loss` was used to choose the round. Report performance on an untouched test set.

> [!question] 3. Transfer: a different loss  
> Recode the labels as $s=2y-1\in\{-1,+1\}$ and use $L=e^{-sF}$. Derive the pseudo-residual and the Newton leaf value. Is this loss more or less sensitive to mislabelled rows than cross-entropy?

> [!check]- Answer & Why
>
> - $\partial L/\partial F=-se^{-sF}$, so $r=se^{-sF}$.
> - $\partial^2L/\partial F^2=e^{-sF}$, because $s^2=1$.
> - $\gamma=\dfrac{\sum s_ie^{-s_iF_i}}{\sum e^{-s_iF_i}}$, a weighted average of the signs.
>
> **More sensitive.** A confidently wrong row has $sF<0$, so $e^{-sF}$ grows exponentially: at $sF=-5$ its weight is about $148$. The cross-entropy residual never exceeds $1$ in size.
>
> **Why it transfers:** the procedure is unchanged. Differentiate once for the tree's target, differentiate twice for the curvature, then divide.

---

### Retention Anchors

**Decision triggers**

- New loss: derive the negative slope (target) and second derivative (curvature) before writing code.
- Training loss falls while validation loss rises: stop earlier, then consider a smaller $\nu$, a larger `min_leaf` or a larger $\lambda$.
- Very large leaf values: check for near-zero $\sum h$, tiny leaves and suspicious labels.

**Invariants**

- Trees add in **log-odds**; $\sigma$ converts to probability at the end.
- Target: $r=y-p$. Curvature: $h=p(1-p)$. Leaf: $\sum r/\sum h$.
- Recompute $p$, $r$ and $h$ after every tree.
- Prediction uses the same $F_0$, $\nu$ and stored trees as training.

**Error traps**

| Trap | Correction |
| --- | --- |
| Reading $F$ as a probability | Apply $\sigma(F)$ |
| Using the mean residual as the leaf value | Divide the residual sum by the curvature sum |
| Averaging the ratios $r_i/h_i$ | Sum first, then divide once |
| Choosing rounds on the test set | Choose on validation data |
