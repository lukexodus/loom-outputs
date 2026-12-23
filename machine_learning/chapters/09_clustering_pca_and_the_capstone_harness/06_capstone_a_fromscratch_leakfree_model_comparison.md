## Capstone: A From-Scratch, Leak-Free Model Comparison

### Advance Organizer

This final unit assembles your earlier pieces into one **harness**, a program that trains and scores competing models under identical rules. It answers one practical question: **which model should I ship, and how sure am I?**

| Prerequisite | One-sentence refresher |
| --- | --- |
| Nested cross-validation and sealed test (ch06.it05) | Inner folds choose settings, outer folds score that choosing procedure, and a locked test set is opened once. |
| Honest comparison (ch06.it06) | Compare two models row by row on the same rows, and put an interval around the difference. |
| RBF kernels (ch07.it07) | $\gamma$ and $C$ control how flexible the SVM is, so tune them together on validation data. |
| Random forests (ch08.it04) | Averaging trees grown on resampled rows and random features reduces variance. |
| Gradient boosting (ch08.it06) | Trees are added one at a time to fit $y-p$; it could be another candidate here, but this unit uses a forest. |
| k-means (ch09.it01) | Alternating "assign to nearest centre" and "move centre to mean" never increases within-cluster squared distance. |
| PCA (ch09.it05) | PCA finds perpendicular directions along which the fitted data varies most. |

Three new ideas complete the picture:

1. **An evaluation plan fixed before modelling:** the rules are written down before any score is seen.
2. **Fold-fitted unsupervised transforms:** PCA or clustering learns only from the current training rows.
3. **A report with stated limits:** the result says where it applies and where it is unknown.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You run PCA on all rows, then cross-validate a classifier on the PCA outputs. PCA never reads a label. Is each held-out row still unseen?
> 2. An SVM has 10.9% error and logistic regression has 11.5% on the same 800 rows. Which should ship?

> [!check]- Answer & Why
>
> 1. **No.** PCA's directions were computed partly from the held-out row's inputs. Ignoring labels does not stop a row from shaping the transform that later processes it.
> 2. **The scores alone cannot decide.** The gap is 5 rows out of 800. You need the interval on the paired difference, plus a statement, made in advance, of how much worse a simpler model may be.

### Concrete-to-Abstract Model

#### Grounded case: one row moves the ruler

A factory flags defective parts from sensor readings. Take one sensor, two training rows with readings $1$ and $3$, and one held-out row reading $11$. The transform subtracts the mean.

| Fitted on | Mean | Training rows become | Held-out row becomes |
| --- | --- | --- | --- |
| Training rows only | $2$ | $-1,\ 1$ | $9$ |
| All three rows | $5$ | $-4,\ -2$ | $6$ |

In the second line, changing the held-out reading changes the **training features**, so it changes the fitted model. No label was used. PCA does the same thing with directions instead of a mean, and k-means does it with cluster centres.

#### Structure of the harness

```mermaid
flowchart TD
    P["Write and freeze the plan"] --> S["Split once"]
    S --> T["Sealed test rows"]
    S --> D["Development rows"]
    D --> O["Outer fold: hold out V"]
    O --> I["Inner folds on the rest: fit transform and model, pick settings"]
    I --> R["Refit on all outer-training rows"]
    R --> L["Record one loss for each row in V"]
    L -->|"repeat for every outer fold"| C["Paired intervals and the planned decision rule"]
    C --> F["Refit the chosen model on all development rows"]
    F --> E["Open the test set once"]
    T --> E
    E --> W["Report with limits"]
```

#### The invariant

Let $V$ be a set of held-out rows and $\hat f_{-V}$ the **whole fitted pipeline** (scaling, PCA or clusters, settings, model) built without them:

$$
\hat R_V=\frac{1}{|V|}\sum_{i\in V}\ell\big(y_i,\ \hat f_{-V}(x_i)\big)
$$

Here $\ell$ is the loss on one row. The rule is: **nothing inside $\hat f_{-V}$ may depend on the inputs or labels of $V$.**

Each row gets one **out-of-fold** loss, meaning a loss from a pipeline that was not built using that row. The average of these estimates how well the *procedure* "tune, then fit this model family" performs.

#### The plan, decided first

| Item | Choice in this unit | Why it must come first |
| --- | --- | --- |
| Population and window | Parts from line A, weeks 1–8, rows assumed exchangeable (order carries no information) | Sets the boundary of the claim |
| Metric | Error rate (average 0-1 loss) | Stops you picking the most flattering metric later |
| Data budget | 800 development rows, 400 sealed | Stops test rows drifting into tuning |
| Baseline | Majority class, the best constant under 0-1 loss (ch01.it02) | A model must earn its existence |
| Simplicity order | Logistic, then SVM, then forest | Stops "simple" being redefined afterwards |
| Margin $\delta$ | $0.03$: up to 3 extra errors per 100 is acceptable for a simpler model | This is a business judgement, not a statistic |

**Decision rule.** Let "best" be the model with the lowest out-of-fold error. Walk from simplest to most complex and ship the first model where both of these hold:

- The 95% interval for (baseline loss − model loss) lies entirely above 0.
- The upper end of the interval for (model loss − best loss) is at most $\delta$.

If no model qualifies, ship the baseline.

### Worked → Faded Practice + Misconception Repair

#### A small hand trace of the comparison

| Row | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Simple model loss | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| Complex model loss | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| Difference | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |

The mean difference is $0.1$. Bootstrapping these ten differences gives an interval of about $[0,\ 0.3]$. The upper end far exceeds $0.03$, so ten rows cannot show that the simple model is close enough.

#### Worked example: the full harness

Save the next four blocks, in order, as `harness.py`. The data are synthetic: two hidden causes drive eight noisy sensors. I constructed it so that the models land close together.

**Step A: freeze the plan and make the data.**

```python
import numpy as np

PLAN = dict(
    population="parts from line A, one row per part",
    window="weeks 1-8; rows assumed exchangeable",
    metric="error rate (mean 0-1 loss)",
    n_dev=800, n_test=400, outer=5, inner=3,
    margin=0.03,
    order=["logistic", "svm", "forest"],
    seed=0,
    grids={
        "baseline": [dict()],
        "logistic": [dict(k=k, lam=l) for k in (2, None) for l in (0.001, 0.1)],
        "svm": [dict(k=k, C=C, gamma=g) for k in (2, None)
                for C in (0.3, 3.0) for g in (0.03, 0.3)],
        "forest": [dict(k=k, max_depth=m) for k in (2, None) for m in (3, 6)],
    },
)

# ---------- data (synthetic stand-in for the sensor table) ----------
def make_data(n, seed):
    rng = np.random.default_rng(seed)
    z = rng.normal(size=(n, 2))                            # 2 hidden causes
    A = np.random.default_rng(123).normal(size=(2, 8))     # fixed wiring
    X = z @ A + 0.5 * rng.normal(size=(n, 8))              # 8 noisy sensors
    s = 1.6*z[:, 0] + z[:, 1] + 0.65*z[:, 0]*z[:, 1] + 0.5*rng.normal(size=n)
    return X, (s > 0).astype(int)
```

*Why:* the grids are in the plan, so you cannot quietly give your favourite model extra tries. `k=2` means "use two principal components", and `k=None` means "no PCA". The inner folds choose between them.

**Step B: write transforms as separate fit and apply functions.**

```python
# ---------- transforms: fit on training rows only ----------
def top_components(Z, k, iters=200):
    C = Z.T @ Z / (len(Z) - 1)
    rng = np.random.default_rng(0)
    W = []
    for _ in range(k):                        # power iteration + deflation
        w = rng.normal(size=C.shape[0])
        for _ in range(iters):
            w = C @ w
            w /= np.linalg.norm(w)
        W.append(w)
        C = C - (w @ C @ w) * np.outer(w, w)
    return np.column_stack(W)

def fit_prep(Xtr, k):
    mu, sd = Xtr.mean(0), Xtr.std(0)
    W = np.eye(Xtr.shape[1]) if k is None else top_components((Xtr - mu)/sd, k)
    return mu, sd, W

def apply_prep(prep, X):
    mu, sd, W = prep
    return ((X - mu) / sd) @ W
```

*Why:* `apply_prep` can only reuse stored numbers. It has no way to learn from the rows it is transforming.

**Step C: implement the models. Each fit returns a predict function.**

```python
def fit_baseline(X, y):
    c = int(y.mean() >= 0.5)
    return lambda Xn: np.full(len(Xn), c)

def fit_logistic(X, y, lam, eta=0.5, steps=500):
    A = np.column_stack([np.ones(len(X)), X])
    w = np.zeros(A.shape[1])
    for _ in range(steps):                    # gradient A^T(p - y)/n + L2
        p = 1 / (1 + np.exp(-np.clip(A @ w, -30, 30)))
        w -= eta * (A.T @ (p - y) / len(y) + lam * np.r_[0.0, w[1:]])
    return lambda Xn: (w[0] + Xn @ w[1:] > 0).astype(int)

def rbf(A, B, gamma):
    d2 = (A**2).sum(1)[:, None] + (B**2).sum(1)[None, :] - 2 * A @ B.T
    return np.exp(-gamma * d2)

def fit_svm(X, y, C, gamma, sweeps=20):
    s = 2*y - 1                               # labels as -1 / +1
    K = rbf(X, X, gamma) + 1.0                # +1 acts as the intercept
    a, f = np.zeros(len(y)), np.zeros(len(y))
    rng = np.random.default_rng(0)
    for _ in range(sweeps):
        for i in rng.permutation(len(y)):     # one-variable dual update
            new = min(max(a[i] + (1 - s[i]*f[i]) / K[i, i], 0.0), C)
            f += (new - a[i]) * s[i] * K[:, i]
            a[i] = new
    return lambda Xn: ((rbf(Xn, X, gamma) + 1.0) @ (a*s) > 0).astype(int)

def grow(X, y, depth, max_depth, n_feat, rng, min_leaf=5):
    p = y.mean()
    leaf = int(p >= 0.5)
    if depth == max_depth or p in (0.0, 1.0) or len(y) < 2*min_leaf:
        return leaf
    best = None
    for j in rng.choice(X.shape[1], n_feat, replace=False):
        for t in np.quantile(X[:, j], np.linspace(0.1, 0.9, 9)):
            L = X[:, j] <= t
            nL = L.sum()
            nR = len(y) - nL
            if nL < min_leaf or nR < min_leaf:
                continue
            pL, pR = y[L].mean(), y[~L].mean()
            gini = nL*pL*(1 - pL) + nR*pR*(1 - pR)   # half the weighted Gini
            if best is None or gini < best[0]:
                best = (gini, j, t, L)
    if best is None:
        return leaf
    _, j, t, L = best
    return (j, t,
            grow(X[L], y[L], depth+1, max_depth, n_feat, rng),
            grow(X[~L], y[~L], depth+1, max_depth, n_feat, rng))

def tree_predict(node, X):
    if not isinstance(node, tuple):
        return np.full(len(X), node)
    j, t, left, right = node
    L = X[:, j] <= t
    out = np.empty(len(X), int)
    out[L] = tree_predict(left, X[L])
    out[~L] = tree_predict(right, X[~L])
    return out

def fit_forest(X, y, max_depth, n_trees=60):
    rng = np.random.default_rng(0)
    n_feat = max(1, int(np.sqrt(X.shape[1])))
    trees = []
    for _ in range(n_trees):
        i = rng.integers(0, len(y), len(y))   # bootstrap rows
        trees.append(grow(X[i], y[i], 0, max_depth, n_feat, rng))
    return lambda Xn: (np.mean([tree_predict(t, Xn) for t in trees], 0) >= 0.5).astype(int)

FIT = dict(baseline=fit_baseline, logistic=fit_logistic,
           svm=fit_svm, forest=fit_forest)
```

*Why:* one shared interface means the harness treats every model the same way. To keep the code short, the trees try only nine candidate thresholds per feature.

**Step D: add the pipeline, the nested folds, the intervals and the rule.**

```python
# ---------- harness ----------
def fit_pipeline(X, y, family, cfg):
    params = dict(cfg)
    if family == "baseline":
        return FIT[family](X, y)
    prep = fit_prep(X, params.pop("k"))
    model = FIT[family](apply_prep(prep, X), y, **params)
    return lambda Xn: model(apply_prep(prep, Xn))

def stratified_folds(y, K, seed):
    rng = np.random.default_rng(seed)
    fold = np.empty(len(y), int)
    for c in (0, 1):
        idx = rng.permutation(np.where(y == c)[0])
        fold[idx] = np.arange(len(idx)) % K
    return fold

def losses(X, y, tr, va, family, cfg):
    predict = fit_pipeline(X[tr], y[tr], family, cfg)
    return (predict(X[va]) != y[va]).astype(float)

def tune(X, y, family, plan):
    grid = plan["grids"][family]
    if len(grid) == 1:
        return grid[0]
    fold = stratified_folds(y, plan["inner"], plan["seed"] + 1)
    scores = [np.mean([losses(X, y, fold != i, fold == i, family, c).mean()
                       for i in range(plan["inner"])]) for c in grid]
    return grid[int(np.argmin(scores))]

def nested_oof(X, y, family, plan):
    fold = stratified_folds(y, plan["outer"], plan["seed"])
    out = np.empty(len(y))
    for i in range(plan["outer"]):
        tr, va = fold != i, fold == i
        cfg = tune(X[tr], y[tr], family, plan)   # sees outer-train only
        out[va] = losses(X, y, tr, va, family, cfg)
    return out

def interval(d, B=4000, seed=1):
    rng = np.random.default_rng(seed)
    means = d[rng.integers(0, len(d), (B, len(d)))].mean(1)
    return np.quantile(means, [0.025, 0.975])

def choose(oof, plan):
    best = min(plan["order"], key=lambda m: oof[m].mean())
    for m in plan["order"]:                      # simplest first
        beats_base = interval(oof["baseline"] - oof[m])[0] > 0
        close = interval(oof[m] - oof[best])[1] <= plan["margin"]
        if beats_base and close:
            return m
    return "baseline"

if __name__ == "__main__":
    X, y = make_data(PLAN["n_dev"] + PLAN["n_test"], PLAN["seed"])
    n = PLAN["n_dev"]
    Xd, yd, Xt, yt = X[:n], y[:n], X[n:], y[n:]      # test set sealed here

    oof = {m: nested_oof(Xd, yd, m, PLAN) for m in ["baseline"] + PLAN["order"]}
    best = min(PLAN["order"], key=lambda m: oof[m].mean())
    for m, v in oof.items():
        lo, hi = interval(v - oof[best])
        print(f"{m:9s} error={v.mean():.4f}  minus best: [{lo:+.4f}, {hi:+.4f}]")
    pick = choose(oof, PLAN)
    print("best:", best, "| ship:", pick)

    # open the test set once
    cfg = tune(Xd, yd, pick, PLAN)
    lt = (fit_pipeline(Xd, yd, pick, cfg)(Xt) != yt).astype(float)
    lb = (fit_pipeline(Xd, yd, "baseline", {})(Xt) != yt).astype(float)
    print("cfg:", cfg)
    print(f"test error {pick}={lt.mean():.4f} {interval(lt).round(4)}  baseline={lb.mean():.4f}")
    print("gain over baseline", round((lb - lt).mean(), 4), interval(lb - lt).round(4))
```

#### Reading the output

Running this file gave:

| Model | Out-of-fold error | Model minus best, 95% interval | Within $\delta=0.03$? |
| --- | --- | --- | --- |
| Baseline | 0.4462 | $[+0.299,\ +0.378]$ | No |
| Logistic | 0.1150 | $[-0.008,\ +0.020]$ | **Yes** |
| SVM (best) | 0.1087 | $[0,\ 0]$ | Yes |
| Forest | 0.1087 | $[-0.014,\ +0.014]$ | Yes |

1. **SVM is named best.** It ties the forest, and the code takes the one listed first.
2. **Logistic is checked first.** It beats the baseline, and its worst plausible shortfall under this interval is $0.020 \le 0.03$.
3. **Logistic ships.** The test set is then opened once: error **0.1325**, interval $[0.100,\ 0.165]$, against 0.4275 for the baseline.

The bias-variance view (ch04.it01) offers a reading: SVM and forest can bend to fit the interaction term, reducing bias, while their extra flexibility can add variance. The table shows only the net result and does not separate the two.

#### Faded step: fold-fitted cluster features

> [!question] Fill the three blanks  
> These features are the standardised sensors plus the distance to each of $K$ cluster centres.
>
> 
>
```python
def fit_cluster(Xtr, K=4, iters=30, seed=0):
    mu, sd = ______, ______                      # blank 1
    Z = (Xtr - mu) / sd
    rng = np.random.default_rng(seed)
    C = Z[rng.choice(len(Z), 1)]
    while len(C) < K:                            # k-means++ start
        d2 = ((Z[:, None] - C[None])**2).sum(2).min(1)
        C = np.vstack([C, Z[rng.choice(len(Z), p=d2/d2.sum())]])
    for _ in range(iters):
        lab = ______                             # blank 2
        C = np.array([Z[lab == j].mean(0) if np.any(lab == j) else C[j]
                      for j in range(K)])
    return mu, sd, C

def apply_cluster(prep, X):
    mu, sd, C = prep
    Z = ______                                   # blank 3
    D = np.sqrt(((Z[:, None] - C[None])**2).sum(2))
    return np.column_stack([Z, D])
```

> [!check]- Answer & Why
>
> 1. `Xtr.mean(0), Xtr.std(0)`: scaling is learned from training rows only.
> 2. `((Z[:, None] - C[None])**2).sum(2).argmin(1)`: each training row joins its nearest centre.
> 3. `(X - mu) / sd`: new rows use the **stored** mean and spread. Recomputing them from `X` would make a row's features depend on which other rows arrived with it.
>
> To use this in the harness, call these two functions inside `fit_pipeline` in place of the PCA pair. Put $K$ in the grid so the inner folds choose it.

#### Misconception 1: "Unsupervised preprocessing cannot leak"

Run these two tests in a second file. The first scrambles held-out inputs and checks whether the fitted numbers move. The second runs PCA on pure noise, where there is no real structure to find.

```python
import numpy as np, harness as h
X, y = h.make_data(1200, 0); Xd, yd = X[:800], y[:800]
fold = h.stratified_folds(yd, 5, 0); tr, te = fold != 0, fold == 0

def check(fit, X, tr, te):
    X2 = X.copy()
    X2[te] = 1000*np.random.default_rng(9).normal(size=(te.sum(), X.shape[1]))
    return all(np.allclose(p, q) for p, q in zip(fit(X, tr), fit(X2, tr)))

print("honest", check(lambda X, tr: h.fit_prep(X[tr], 2), Xd, tr, te))  # True
print("leaky ", check(lambda X, tr: h.fit_prep(X, 2), Xd, tr, te))      # False

def recon_error(prep, X):                     # squared distance to rebuild
    mu, sd, W = prep
    Z = (X - mu) / sd
    return ((Z - Z @ W @ W.T)**2).sum(1).mean()

honest, leaky = [], []
for s in range(20):
    N = np.random.default_rng(s).normal(size=(80, 100))   # 100 noise features
    a, b = N[:60], N[60:]
    honest.append(recon_error(h.fit_prep(a, 5), b))
    leaky.append(recon_error(h.fit_prep(N, 5), b))
print(np.mean(honest), np.mean(leaky))
```

The held-out reconstruction error was about **100.9 honestly and 80.3 with leakage**, and the leaky value was lower in all 20 repeats. Leaked PCA appears to explain part of noise it could never predict.

A shuffled-label test would **not** catch this. It detects some label-related leaks, but a transform that reads only inputs cannot make random labels predictable. On the honest harness, shuffled labels gave errors of 0.446 (baseline), 0.446, 0.453 and 0.478, so no model beat the baseline.

| Leak type (ch06.it03) | Harness defence (ch06.it04) | What you must still check |
| --- | --- | --- |
| Preprocessing contamination | Transforms fitted inside `fit_pipeline` | Any step run before the split |
| Target leakage | None automatic | Is each feature available at prediction time? |
| Group leakage | None in this splitter | Keep related rows together when deploying to new groups |
| Temporal leakage | None in this splitter | Train on the past and score the future |

**Boundary:** if every input to be scored is genuinely available before fitting, using those inputs in PCA can be legitimate. The evaluation must copy that exact arrangement, and the claim does not extend to later arrivals.

#### Misconception 2: "The top score should always ship"

The SVM's lead over logistic is $0.0063$, which is 5 rows. The plan says a shortfall up to $0.03$ is acceptable for the simpler model.

The reverse slogan, "always ship the simplest", is also wrong. If the interval reaches beyond $\delta$, closeness has not been shown. An interval containing zero does not prove the models are equal either.

#### The report with stated limits

> **Claim.** For line A parts from weeks 1–8, L2 logistic regression ($\lambda=0.001$, no PCA) had a test error of 13.25% (95% interval 10.0–16.5%). It made 29.5 fewer errors per 100 parts than the baseline (interval 23.8–35.5).
>
> **Why this model.** On development data it met the planned 3-point margin against the best-scoring model.
>
> **Limits.**
>
> - The data are synthetic, so this says nothing about a real factory.
> - Nothing is known about other lines, later weeks, or cost-weighted metrics.
> - The intervals resample rows with predictions held fixed. They omit variation from retraining and are probably too narrow during cross-validation.
> - "Best" was picked from the same development rows used to compare against it, and no adjustment was made for multiple comparisons.
> - The choice is not perfectly stable: on four further synthetic data draws, logistic was chosen three times and SVM once.

### Exit Check (Production & Transfer)

Attempt all three with the unit closed.

> [!question] 1. Causal explanation  
> A colleague fits PCA on all development rows, then cross-validates. Their shuffled-label test passes, and they declare the harness leak-free. Explain the error and give a test that would expose it.

> [!check]- Answer & Why  
> PCA used each validation row's inputs to choose directions, so the training features and the model depend on validation rows. Shuffled labels remain unpredictable from inputs however the inputs were transformed, so that test can pass anyway. Scramble only the held-out inputs and refit: the stored means and components must not change. Fitting PCA inside each training fold repairs it.

> [!question] 2. Design transfer  
> A clinic predicts missed appointments at booking time. It has 18 months of data, patients return repeatedly, and the model will be used next month on new and returning patients. A missed no-show costs 4 units and a false alarm costs 1. The no-show rate is 15%.
>
> Hypothetical development results: logistic mean cost is 0.41, forest is 0.38, both clearly beat the baseline, and the 95% interval for (logistic − forest) is $[+0.012,\ +0.048]$. The planned margin is 0.02.
>
> State (a) the baseline and its cost, (b) the splits, (c) which model ships, and (d) two feature or interval hazards.

> [!check]- Answer & Why  
> **(a)** Always predicting "show" costs $4\times0.15=0.60$ per row. Always predicting "no-show" costs $1\times0.85=0.85$. The baseline is therefore "show".
>
> **(b)** Seal the latest month. Within the earlier 17, train on past months and validate on a later month, for both tuning and comparison. Returning patients may appear on both sides because this matches use, provided their features use only earlier visits. Also report new patients separately, which the plan should state in advance.
>
> **(c)** **Forest.** The upper end, 0.048, exceeds 0.02, so logistic has not been shown close enough. Simplicity does not override the rule.
>
> **(d)** Features known only after booking, such as a reply to a later reminder, leak the future. Rows from one patient are related, so resample patients rather than rows for intervals. The classification threshold should also reflect costs: for a calibrated probability, flag when $p>0.2$.

> [!question] 3. Unassisted code  
> Write `forward_splits(month, n_val=3)`. It should yield `(train_mask, val_mask)` pairs where each of the last `n_val` development months is scored by training only on earlier months. Then write one assert that checks the time order.

> [!check]- Answer & Why
>
> 
>
```python
def forward_splits(month, n_val=3):
    for m in np.unique(month)[-n_val:]:
        yield month < m, month == m

for tr, va in forward_splits(month):
    assert month[tr].max() < month[va].min()
```
>
> The strict `<` keeps the validation month and everything after it out of training. `month` must be a sortable number that increases across years, and it must contain only development rows. This assert checks the split, not whether individual features peek into the future.

### Retention Anchors

**Core primitives**

- Plan: population, window, metric, data budget, baseline, simplicity order, margin, decision rule.
- Pipeline: every learned step is fitted on training rows and only applied to others.
- Evidence: one loss per row, compared in pairs, with an interval.

**Causal edges**

- A held-out row influences a fitted step → the score no longer measures performance on unseen data.
- Choosing after seeing scores → optimism in the reported result.
- Fewer rows or more disagreement between models → wider intervals.

**Boundary conditions**

- Conclusions hold for the evaluated population, time window and metric.
- Random folds assume exchangeable rows. Time or group structure needs splits that mimic deployment.
- A row bootstrap assumes roughly independent rows and does not capture all training variability.

**Related Topics:** drift monitoring after deployment, probability calibration under new class rates, and neural networks evaluated with this same discipline.
