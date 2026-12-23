## Validation, Cross-Validation and Learning Curves

### Advance Organizer

**Goal.** You will write k-fold index splitting yourself, use it to choose a polynomial degree, and read learning curves to judge whether more data or more flexibility would help.

**Refreshers.**

- **Leak-safe scaling (ch03.it03):** means and standard deviations are computed from training rows only, then applied unchanged to all other rows.
- **Bias and variance (ch04.it01):** expected squared error splits into bias² (systematically wrong shape), variance (sensitivity to which rows you drew) and irreducible noise.

**Link back to ch01.it04.** Training error does not tell you how a model does on unseen data. A held-out test set does, provided it influenced no decision. This unit answers the next question: **what do you use to make decisions?**

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Candidate | One setting you are considering, such as polynomial degree 3 |
| Hyperparameter | A setting you choose before fitting, such as degree $d$ or $k$ in k-NN |
| Development data | All rows except the test set |
| MSE | Mean squared error: the average of (prediction − truth)² |
| Fold | One of $k$ roughly equal, non-overlapping groups of rows |

**When the procedure applies.** You must choose between candidates, and the rows can reasonably be treated as independent draws from the population you care about.

### Entry Prediction

> [!question] Predict before reading on  
> You have 40 rows for fitting and fit polynomials of degree 0 to 10.
>
> 1. Which degree will have the lowest **training** MSE?
> 2. Suppose you instead pick the degree with the lowest **test** MSE. What is wrong with reporting that number as the model's performance?

> [!check]- Answer & Why
>
> 1. **Degree 10.** A degree-10 polynomial can reproduce every lower-degree polynomial by setting the extra weights to zero. Least squares therefore cannot do worse on the training rows as the degree rises. Training error cannot tell you when to stop.
> 2. The test set helped make the choice, so it is no longer unseen. Among 11 noisy scores, the smallest one is partly small by luck. The number you report is biased in your favour.

### Conceptual Why + Worked Example

#### Step 1: Give each row one job

A **validation set** is a part of the development data that is not used to fit, and is used to compare candidates.

| Set | Used to | May influence decisions? |
| --- | --- | --- |
| Training | Fit weights and scaling statistics | Yes |
| Validation | Compare candidates | Yes |
| Test | Estimate performance of the finished choice, once | **No** |

```mermaid
flowchart TD
    A["All rows"] --> B["Development data"]
    A --> T["Test set, locked away"]
    B --> C["Compare candidates using validation folds"]
    C --> D["Pick one degree"]
    D --> E["Refit that degree on ALL development data"]
    E --> F["Score once on the test set"]
    T --> F
```

One fixed validation set has a weakness when data is small. With 40 development rows and 8 held out, the score rests on only 8 rows, and a different 8 could crown a different winner.

#### Step 2: Rotate the validation role

**k-fold cross-validation (CV)** cuts the development rows into $k$ folds. In round $j$, fold $j$ is the validation set and the other $k-1$ folds are the training set. Every row is validated exactly once.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" role="img" style="max-width:100%">  
<title>Five-fold cross-validation grid (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13">  
<text x="10" y="18" fill="currentColor">5-fold CV (svg_diagram): orange = validate, blue = fit</text>  
<g fill="currentColor"><text x="10" y="52">Round 1</text><text x="10" y="84">Round 2</text><text x="10" y="116">Round 3</text><text x="10" y="148">Round 4</text><text x="10" y="180">Round 5</text></g>  
<g fill="`#2f81f7`" stroke="`#ffffff`" stroke-width="2">  
<rect x="80" y="35" width="500" height="26" /><rect x="80" y="67" width="500" height="26" /><rect x="80" y="99" width="500" height="26" /><rect x="80" y="131" width="500" height="26" /><rect x="80" y="163" width="500" height="26" />  
</g>  
<g fill="`#f0a04b`" stroke="`#ffffff`" stroke-width="2">  
<rect x="80" y="35" width="100" height="26" /><rect x="180" y="67" width="100" height="26" /><rect x="280" y="99" width="100" height="26" /><rect x="380" y="131" width="100" height="26" /><rect x="480" y="163" width="100" height="26" />  
</g>  
<g fill="currentColor" text-anchor="middle"><text x="130" y="208">fold 1</text><text x="230" y="208">fold 2</text><text x="330" y="208">fold 3</text><text x="430" y="208">fold 4</text><text x="530" y="208">fold 5</text></g>  
</g>  
</svg>

The score of candidate degree $d$ is the average of its $k$ validation errors:

$$
\text{CV}(d)=\frac{1}{k}\sum_{j=1}^{k}\text{MSE}_j(d)
$$

**Why average?** Each $\text{MSE}_j$ rests on few rows and is noisy. Averaging uses every row as evidence. The folds share training rows, so these $k$ numbers are **not** independent.

#### Step 3: Trace it by hand

The data are four rows, with $x = 1,2,3,4$ and $y = 1,3,4,8$. Use $k=2$: fold A is $x=\{1,3\}$ and fold B is $x=\{2,4\}$. Compare a constant (predict the training mean) with a straight line. A line through two training points is easy to find.

| Round | Fit on | Candidate | Model | Squared errors on the other fold | MSE |
| --- | --- | --- | --- | --- | --- |
| 1 | B: (2,3), (4,8) | constant | $5.5$ | 20.25, 2.25 | 11.25 |
| 1 | B | line | $2.5x-2$ | 0.25, 2.25 | 1.25 |
| 2 | A: (1,1), (3,4) | constant | $2.5$ | 0.25, 30.25 | 15.25 |
| 2 | A | line | $1.5x-0.5$ | 0.25, 6.25 | 3.25 |

So CV(constant) $=13.25$ and CV(line) $=2.25$. **The line wins.** Its training error was 0 in both rounds (two points, two weights), yet its CV error is not 0.

Now refit the line on all four rows with the closed-form slope and intercept: $\hat y = 2.2x-1.5$.

> [!warning] Misconception: "Cross-validation hands back the final trained model"  
> The final line $2.2x-1.5$ appeared in **neither** round. CV produced temporary models only to score the **recipe** "fit a straight line". After choosing the recipe, you fit it again on all development data.

#### Step 4: Write the splitter and scorer

```python
import numpy as np

def kfold_indices(n, k, seed):
    """Yield (train_rows, val_rows) index arrays, once per fold."""
    assert 2 <= k <= n
    order = np.random.default_rng(seed).permutation(n)   # shuffle row numbers
    folds = np.array_split(order, k)                     # sizes differ by at most 1
    for j in range(k):
        val = folds[j]
        train = np.concatenate([folds[i] for i in range(k) if i != j])
        yield train, val
```

The shuffle stops a sorted file from putting all small $x$ values in one fold. The seed makes the split repeatable. Every candidate must get the **same** seed, so all are compared on the same rows.

```python
def fit_poly(x, y, d):
    P = (np.column_stack([x**p for p in range(1, d+1)])
         if d > 0 else np.empty((len(x), 0)))
    mu, sd = P.mean(axis=0), P.std(axis=0)        # from the rows passed in ONLY
    X = np.column_stack([np.ones(len(x)), (P - mu) / sd])
    w = np.linalg.solve(X.T @ X, X.T @ y)         # normal equations
    return w, mu, sd

def predict_poly(x, model):
    w, mu, sd = model
    d = len(mu)
    P = (np.column_stack([x**p for p in range(1, d+1)])
         if d > 0 else np.empty((len(x), 0)))
    X = np.column_stack([np.ones(len(x)), (P - mu) / sd])   # reuse fitted mu, sd
    return X @ w

def mse(x, y, model):
    return float(np.mean((predict_poly(x, model) - y)**2))
```

Because `fit_poly` computes the scaling itself, calling it on training rows keeps validation rows out of `mu` and `sd`.

```python
def cv_mse(x, y, d, k, seed):
    tr, va = [], []
    for train, val in kfold_indices(len(x), k, seed):
        model = fit_poly(x[train], y[train], d)
        tr.append(mse(x[train], y[train], model))
        va.append(mse(x[val], y[val], model))
    return float(np.mean(tr)), float(np.mean(va))

def make_data(n, seed):
    rng = np.random.default_rng(seed)
    x = rng.uniform(-1, 1, n)
    y = np.sin(3*x) + rng.normal(0, 0.3, n)       # noise variance = 0.09
    return x, y
```

#### Step 5: Choose the degree

```python
x, y = make_data(40, 0)          # development data
xt, yt = make_data(1000, 1000)   # test data (this large only because it is synthetic)

for d in range(11):
    print(d, cv_mse(x, y, d, k=5, seed=0))
```

| Degree | Mean training MSE | CV MSE | Reading |
| --- | --- | --- | --- |
| 0 | 0.564 | 0.575 | Underfits |
| 1 | 0.250 | 0.298 | Underfits |
| 2 | 0.249 | 0.312 | Underfits |
| **3** | 0.107 | **0.126** | Lowest CV |
| 4 | 0.104 | 0.128 | Nearly tied |
| 5 | 0.094 | 0.128 | Nearly tied |
| 7 | 0.088 | 0.145 | Gap widening |
| 9 | 0.086 | 0.195 | Overfits |
| 10 | 0.081 | 0.159 | Overfits |

Choose degree 3, refit on all 40 rows, then score once:

```python
final = fit_poly(x, y, 3)
print(mse(xt, yt, final))        # about 0.104
```

Degrees 3, 4 and 5 are practically tied. Across shuffle seeds 0 to 19, the winner was degree 3 three times, 5 fourteen times, 6 once and 7 twice. CV rules out poor candidates more reliably than it separates close ones.

#### Step 6: Why the winning score is optimistic

Take one validation set. Fix the training rows. Let $V_d$ be the validation score of candidate $d$ and $R_d$ its true expected risk, so that $\mathbb{E}[V_d]=R_d$. Let $\hat d$ be the winner.

1. For **every** candidate $e$: $\min_d V_d \le V_e$.
2. Take expectations: $\mathbb{E}[\min_d V_d] \le R_e$, again for every $e$.
3. So it is at most the smallest $R_e$, and the chosen model cannot have a true risk below that:

$$
\mathbb{E}\big[\min_d V_d\big]\;\le\;\min_e R_e\;\le\;\mathbb{E}\big[R_{\hat d}\big]
$$

On average, the winning score promises more than the chosen model delivers. The same selection effect occurs with CV, although the proof above covers only the single validation set.

This experiment repeats the whole procedure on 500 datasets:

```python
xt, yt = make_data(5000, 99999)                  # stands in for "the world"
win_cv, win_new, fix_cv, fix_new = [], [], [], []
for s in range(500):
    x, y = make_data(40, s)
    scores = [cv_mse(x, y, d, 5, s)[1] for d in range(11)]
    b = int(np.argmin(scores))
    win_cv.append(scores[b]); win_new.append(mse(xt, yt, fit_poly(x, y, b)))
    fix_cv.append(scores[3]); fix_new.append(mse(xt, yt, fit_poly(x, y, 3)))
print(np.mean(win_cv), np.mean(win_new))         # 0.103  0.127
print(np.mean(fix_cv), np.mean(fix_new))         # 0.108  0.102
```

| Procedure | Average CV score | Average error on new data |
| --- | --- | --- |
| Pick the best of 11 degrees | 0.103 | 0.127 (worse than promised) |
| Degree 3 fixed in advance | 0.108 | 0.102 (slightly better than promised) |

With nothing to select, CV is slightly **pessimistic** here, because each of its models trains on 32 rows while the final model gets 40. Selection reverses the direction. "Optimistic" is a statement about averages: in the single run of Step 5, the CV score (0.126) happened to be higher than the test score (0.104).

> [!warning] Misconception: "With scarce data, tuning on the test set is acceptable"  
> Scarcity makes it **worse**: scores from few rows are noisier, so the luckiest one can look much better than it is. The remedy for scarce data is k-fold CV on the development data. The test set stays out of every choice.

#### Step 7: Ask whether more data would help

A **learning curve** plots training error and validation error against the **number of training rows** $m$, with the recipe held fixed. Within each CV round, you fit on only the first $m$ training rows and validate on the whole validation fold.

The curves below suppose you could afford 200 development rows from the same generator, with 5-fold CV.

| $m$ | Degree 1 train / val | Degree 3 train / val | Degree 9 train / val |
| --- | --- | --- | --- |
| 15 | 0.172 / 0.389 | 0.038 / 0.157 | 0.014 / 55.359 |
| 30 | 0.226 / 0.329 | 0.068 / 0.117 | 0.053 / 0.293 |
| 60 | 0.230 / 0.323 | 0.070 / 0.109 | 0.061 / 0.158 |
| 120 | 0.278 / 0.303 | 0.093 / 0.103 | 0.085 / 0.100 |
| 160 | 0.291 / 0.305 | 0.097 / 0.102 | 0.090 / 0.097 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" style="max-width:100%">  
<title>Learning curves for degree 1 and degree 9 (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12">  
<g fill="currentColor"><text x="60" y="14">Degree 1: high bias (svg_diagram)</text><text x="370" y="14">Degree 9: high variance at small m</text><text x="8" y="49">0.3</text><text x="8" y="106">0.2</text><text x="8" y="163">0.1</text><text x="8" y="220">0</text><text x="52" y="238">30</text><text x="282" y="238">160</text><text x="362" y="238">30</text><text x="592" y="238">160</text><text x="300" y="250">training rows m</text></g>  
<path d="M50 20V220H300M360 20V220H610" fill="none" stroke="currentColor" />  
<path d="M50 168.6H300M360 168.6H610" stroke="`#888888`" stroke-dasharray="5 4" />  
<g fill="none" stroke="`#2f81f7`" stroke-width="2.5"><polyline points="60,90.9 113,88.6 219,61.1 290,53.7" /><polyline points="370,189.7 423,185.1 529,171.4 600,168.6" /></g>  
<g fill="none" stroke="`#e8891d`" stroke-width="2.5"><polyline points="60,32 113,35.4 219,46.9 290,45.7" /><polyline points="370,52.6 423,129.7 529,162.9 600,164.6" /></g>  
<g fill="currentColor"><text x="60" y="264">blue = training, orange = validation, dashed = noise variance 0.09</text></g>  
</g>  
</svg>

**How to read them**

| Pattern | Diagnosis | Likely to help | Unlikely to help |
| --- | --- | --- | --- |
| Curves close together, both well above the error you need | High bias | More flexibility or better features | More rows of the same kind |
| Low training error, much higher validation error, gap still shrinking | High variance | More rows, or less flexibility | Still more flexibility |
| Curves close together, both at an acceptable level | Good enough | Stop | Extra effort with little to gain |

Training error **rises** with $m$ because a fixed number of weights cannot chase the noise in ever more rows.

Flexibility and data interact. At 30 rows degree 3 clearly beats degree 9. At 160 rows degree 9 is slightly ahead. The best degree depends on how much data you have.

### Faded Example

Complete the learning-curve function. It uses `kfold_indices`, `fit_poly` and `mse` from above.

```python
def learning_curve(x, y, d, sizes, k, seed):
    rows = []
    for m in sizes:
        tr, va = [], []
        for train, val in kfold_indices(len(x), k, seed):
            sub = ______                      # (1)
            model = fit_poly(______, ______, d)   # (2)
            tr.append(mse(______, ______, model)) # (3)
            va.append(mse(______, ______, model)) # (4)
        rows.append((m, float(np.mean(tr)), float(np.mean(va))))
    return rows
```

> [!question] Fill blanks (1) to (4)  
> Write down, for each blank, which rows it uses and why.

> [!check]- Answer & Why
>
> 
>
```python
sub = train[:m]                        # (1)
model = fit_poly(x[sub], y[sub], d)    # (2)
tr.append(mse(x[sub], y[sub], model))  # (3)
va.append(mse(x[val], y[val], model))  # (4)
```
>
> (1) `train` is already in shuffled order, so its first `m` entries are a random subset.  
> (2) Weights and scaling statistics come from those `m` rows only.  
> (3) Training error means error on the rows actually fitted. Using all of `train` would mix in rows the model never saw.  
> (4) The whole validation fold is used at every `m`, so points along the curve are compared on the same rows.
>
> `sizes` must not exceed the number of training rows in a round (160 for 200 rows and $k=5$). Slicing past the end raises no error, so an oversized `m` would be mislabelled silently.

> [!question] Interpret a new curve  
> A degree-5 model gives these (training, validation) errors: at $m=15$, (0.030, 0.146); at $m=60$, (0.065, 0.108); at $m=160$, (0.091, 0.097). The noise variance is 0.09. Is collecting 1,000 more rows worthwhile?

> [!check]- Answer & Why  
> Probably not for this error measure. Validation error (0.097) is already close to training error (0.091) and to the noise floor (0.09). Only about 0.007 separates it from the best any model could expect to achieve here. In real data the noise floor is unknown, so you would judge against the error your application requires.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Several rows come from one person or machine | Near-copies land on both sides of a split | Keep each group entirely inside one fold |
| Rows are ordered in time and you predict the future | Shuffling lets the model learn from later rows | Validate only on rows later than the training rows |
| Scaling or feature choice done before splitting | Validation rows leak into fitting | Put every data-dependent step inside the loop |
| Training rows fewer than distinct weights ($m < d+1$) | $X^TX$ is not invertible | Lower the degree or use more rows |
| Very high degree, few rows | Wild predictions between or beyond training points can dominate the average (the 55.359 above) | Inspect per-fold errors, not only the mean |
| Candidates nearly tied | The winner changes with the seed | Report the closeness; preferring the simpler one is a reasonable rule |
| Extending a learning curve far past your data | The trend is a guess | Claim only what the observed sizes support |

**Choosing $k$.** A larger $k$ lets each model train on nearly all the rows, but costs more fits and makes each validation fold smaller. At $k=n$ each fold is one row. Values of 5 or 10 are common defaults, not laws.

**The central boundary.** Once a score has been used to choose, it is a selection score, not an honest performance estimate. This also applies to choosing $k$, the seed or the feature set by looking at scores.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted A: by hand  
> Rows $(x,y)$: (1,1), (2,3), (4,4), (7,8), (11,9), (16,12). Folds by row number: {1,4}, {2,5}, {3,6}.  
> Compare **predict the training mean** with **1-nearest neighbour** (predict the $y$ of the closest training $x$) using 3-fold CV MSE. Then state what the final model is, and whether the winning score is an honest estimate of its performance.

> [!check]- Answer & Why
>
| Validation rows | Training mean | Mean MSE | 1-NN predictions | 1-NN MSE |
| --- | --- | --- | --- | --- |
| x = 1, 7 | 7 | (36 + 1)/2 = 18.5 | 3, 4 | (4 + 16)/2 = 10 |
| x = 2, 11 | 6.25 | (10.5625 + 7.5625)/2 = 9.0625 | 1, 8 | (4 + 1)/2 = 2.5 |
| x = 4, 16 | 5.25 | (1.5625 + 45.5625)/2 = 23.5625 | 3, 9 | (1 + 9)/2 = 5 |
>
> CV(mean) ≈ 17.04 and CV(1-NN) ≈ 5.83, so 1-NN wins.  
> The final model is 1-NN storing **all six** rows.  
> The score 5.83 was used to choose, so it is optimistic as a selection effect. An honest estimate needs rows that played no part in the choice.

> [!question] Unassisted B: code from a blank file  
> Without looking above, write `kfold_indices(n, k, seed)` and `choose_degree(x, y, degrees, k, seed)`. The second returns the best degree, a dictionary of CV scores and the final model. You may reuse `fit_poly`, `predict_poly` and `mse`. Add assert checks showing that the folds are correct and that a known quadratic is recovered.

> [!check]- Answer & Why
>
> 
>
```python
def kfold_indices(n, k, seed):
    assert 2 <= k <= n
    order = np.random.default_rng(seed).permutation(n)
    folds = np.array_split(order, k)
    for j in range(k):
        train = np.concatenate([folds[i] for i in range(k) if i != j])
        yield train, folds[j]

def choose_degree(x, y, degrees, k, seed):
    scores = {}
    for d in degrees:
        errs = []
        for train, val in kfold_indices(len(x), k, seed):
            model = fit_poly(x[train], y[train], d)
            errs.append(mse(x[val], y[val], model))
        scores[d] = float(np.mean(errs))
    best = min(scores, key=scores.get)
    return best, scores, fit_poly(x, y, best)   # refit on ALL rows

folds = list(kfold_indices(10, 3, 0))
assert sorted(np.concatenate([v for _, v in folds]).tolist()) == list(range(10))
assert all(len(np.intersect1d(t, v)) == 0 and len(t) + len(v) == 10
           for t, v in folds)

x = np.linspace(-1, 1, 30)
y = 1 + 2*x - 3*x**2
best, scores, model = choose_degree(x, y, [0, 1, 2], 5, 0)
assert best == 2 and scores[2] < 1e-20
assert np.allclose(predict_poly(np.array([0.5]), model), 1.25)
```
>
> The first assert checks that every row is validated exactly once. The second checks that no row is on both sides. The quadratic has no noise, so degree 2 should score essentially zero. The final line of the function is what turns a chosen recipe into a usable model.

> [!question] Transfer C: a new setting  
> You have 50 sensor readings from each of 20 machines. Row-shuffled 5-fold CV reports very low error. The model will be used on **new** machines, where it performs far worse. Explain why, and redesign the evaluation.

> [!check]- Answer & Why  
> Shuffling rows puts readings from the same machine in both training and validation. The model can exploit machine-specific quirks that will not exist for a new machine. CV answered "new reading from a known machine", which is the wrong question.  
> Split by **machine**: set some machines aside as the test set, then divide the remaining machines into folds, keeping all 50 rows of a machine together. The effective amount of independent evidence is closer to the number of machines than to 1,000 rows.

> [!question] Transfer D: advise a teammate  
> The target validation MSE is 0.20. Model P gives (training, validation) = (0.41, 0.43) at $m=100, 200, 400$. Model Q gives (0.05, 0.60), (0.07, 0.31), (0.09, 0.22) at the same sizes. The teammate tried 300 variants of Q, and the best CV score was 0.18. They want to report 0.18. What do you advise?

> [!check]- Answer & Why  
> **P:** high bias. The curves are close, flat and far above 0.20. Improve flexibility or features; more of the same rows is unlikely to help.  
> **Q:** high variance with a shrinking gap. More rows are a promising option, although reaching 0.20 is not guaranteed.  
> **0.18:** it is the minimum of 300 noisy scores, so it is optimistic. Refit the chosen variant on all development data and score it once on an untouched test set. Report that number, even if it misses the target. If the test set already guided any choice, new unseen data is needed.

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| A choice between settings | Use validation or CV, never the test set |
| A small dataset | Use k-fold CV instead of one small validation set |
| "Should we collect more data?" | Plot a learning curve |
| Grouped or time-ordered rows | Redesign the split before modelling |

**Invariants**

- In each round, no validation row influences fitting.
- Every development row is validated exactly once per k-fold pass.
- All candidates use the same folds.
- After choosing, refit on all development data.
- The test set is scored after all choices are final.

**Error traps**

- Treating a fold model as the final model.
- Reporting the winning CV score as expected performance.
- Scaling or selecting features before splitting.
- Treating a tiny CV difference as a clear victory.
- Confusing a learning curve (horizontal axis: rows) with a plot of CV score against degree (horizontal axis: flexibility).

**One sentence to keep:** fit on training rows, choose on validation folds, report from data that chose nothing.
