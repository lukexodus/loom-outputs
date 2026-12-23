## Training Error, Test Error and Generalization

### Advance Organizer

In the last unit you built k-nearest neighbours (k-NN): to predict at a new input $x$, average the targets $y$ of the $k$ training rows whose inputs are closest to $x$. You also saw that $k$ controls flexibility. Small $k$ lets the predictions follow individual rows closely, and large $k$ smooths them out.

This unit answers the next question: **how good will the predictor be on rows it has never seen?** That ability to carry over to new rows is called **generalization**. Every later model in this course is judged by the method you build here.

From "Samples, Estimators and Sampling Noise" you need one idea: a number computed from a random sample is itself random, and it has a standard error (its typical size of fluctuation).

---

> [!question] Entry Prediction  
> A world produces rows with $y = 10 + 5\sin(x) + \text{random scatter}$, where the scatter is Gaussian with mean 0 and variance 4. You fit 1-NN on 100 rows. Its average squared error on **those same 100 rows** is exactly 0.
>
> On new rows from the same world, will its average squared error be (a) about 0, (b) about 4, or (c) well above 4? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c).** In the experiment below it comes out at 8.73. 1-NN copies one stored $y$, including that row's random scatter. A new row has its own, different scatter. You pay for the copied scatter *and* for the new scatter, roughly $4 + 4 = 8$, plus a little because the neighbour sits at a slightly different $x$.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a worked example by hand

You predict delivery time $y$ (minutes) from distance $x$ (km). Six rows are used to build the predictor. These are the **training rows**. Three more rows are locked away and used only for scoring. These are the **test rows**.

| Training $x$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Training $y$ | 12 | 18 | 17 | 25 | 24 | 30 |

| Test $x$ | 1.4 | 3.2 | 5.7 |
| --- | --- | --- | --- |
| Test $y$ | 15 | 20 | 28 |

The score is the **mean squared error (MSE)**: square each miss (actual minus predicted), then average. This is the empirical risk under squared loss.

**Step 1: $k = 1$.** When we predict at a training $x$, the closest stored row is that row itself, at distance 0. So every prediction equals its own $y$, and the training MSE is **0**.

For the test rows, the nearest training inputs are 1, 3 and 6, which predict 12, 17 and 30:

$$
\text{test MSE} = \frac{(15-12)^2 + (20-17)^2 + (28-30)^2}{3} = \frac{9+9+4}{3} = 7.33
$$

**Step 2: $k = 3$.** A training row still counts as one of its own neighbours, because the finished predictor has stored it.

| Training $x$ | Neighbours used | Prediction | Actual | Squared miss |
| --- | --- | --- | --- | --- |
| 1 | 1, 2, 3 | 15.67 | 12 | 13.44 |
| 2 | 1, 2, 3 | 15.67 | 18 | 5.44 |
| 3 | 2, 3, 4 | 20.00 | 17 | 9.00 |
| 4 | 3, 4, 5 | 22.00 | 25 | 9.00 |
| 5 | 4, 5, 6 | 26.33 | 24 | 5.44 |
| 6 | 4, 5, 6 | 26.33 | 30 | 13.44 |

Training MSE $= 55.78/6 = 9.30$. The test predictions are 15.67, 20.00 and 26.33, so test MSE $= (0.44 + 0 + 2.78)/3 = 1.07$.

**Step 3: $k = 6$.** Every prediction uses all six rows, so it is always their mean, 21. This is exactly the **best constant** baseline from the loss and empirical risk unit. Training MSE $= 212/6 = 35.33$ and test MSE $= 86/3 = 28.67$.

#### Representational: line the scores up

| $k$ | Flexibility | Training MSE | Test MSE | What happened |
| --- | --- | --- | --- | --- |
| 1 | highest | 0.00 | 7.33 | Copies each row's scatter |
| 3 | medium | 9.30 | **1.07** | Averages scatter, keeps the trend |
| 6 | lowest | 35.33 | 28.67 | Ignores distance entirely |

Training error only rose as we lost flexibility here. Test error fell and then rose.

#### Faded example: your turn

> [!question] Fill in $k=2$ and $k=4$  
> Training rows $(x, y)$: $(0,4), (2,10), (3,6), (7,14)$. Test rows: $(1.6, 8), (6, 12)$.
>
> Done for you, $k=1$: training MSE $= 0$. The test predictions are 10 and 14, so test MSE $= (4+4)/2 = 4$.
>
> Compute training and test MSE for $k=2$ and $k=4$. Then say which of the three you would call too flexible and which too rigid.

> [!check]- Answer & Why  
> **$k=2$:** the training predictions are 7, 8, 8, 10. The squared misses are 9, 4, 4, 16, so training MSE $= 8.25$. The test predictions are 8 and 10, so test MSE $= (0+4)/2 = 2$.
>
> **$k=4$:** every prediction is the mean, 8.5. Training MSE $= (20.25+2.25+6.25+30.25)/4 = 14.75$. Test MSE $= (0.25+12.25)/2 = 6.25$.
>
> $k=1$ is too flexible: it has lower training error than $k=2$ but higher test error. $k=4$ is too rigid: both of its errors are higher than at $k=2$. With only two test rows, treat this verdict as very shaky.

#### Code it: a seeded split and two curves

A **seeded split** shuffles the row numbers with a seeded random generator, so anyone can reproduce which rows went where. Because this world is simulated, we can also draw 20,000 extra rows and see what really happens on new data.

```python
import numpy as np

def make_rows(rng, n):
    x = rng.uniform(0, 10, size=n)
    y = 10 + 5*np.sin(x) + rng.normal(0, 2, size=n)
    return x, y

def knn_predict(x_train, y_train, x_query, k):
    dist = np.abs(x_query[:, None] - x_train[None, :])      # (queries, train)
    nearest = np.argsort(dist, axis=1, kind="stable")[:, :k]
    return y_train[nearest].mean(axis=1)

def mse(y_true, y_pred):
    return np.mean((y_true - y_pred)**2)

rng = np.random.default_rng(0)
x, y = make_rows(rng, 150)
order = rng.permutation(150)                 # shuffle first
train, test = order[:100], order[100:]       # then cut
assert np.intersect1d(train, test).size == 0

new_x, new_y = make_rows(np.random.default_rng(999), 20000)

for k in [1, 3, 5, 9, 15, 25, 50, 100]:
    scores = [mse(yy, knn_predict(x[train], y[train], xx, k))
              for xx, yy in [(x[train], y[train]), (x[test], y[test]), (new_x, new_y)]]
    print(k, np.round(scores, 2))

# Self-checks that follow from the mathematics
assert mse(y[train], knn_predict(x[train], y[train], x[train], 1)) == 0
assert np.allclose(knn_predict(x[train], y[train], x[test], 100), y[train].mean())
```

> [!question] Predict before you run  
> As $k$ goes from 100 down to 1, sketch the training curve and the test curve. Where does each reach its lowest point?

> [!check]- Answer & Why  
> The training curve falls all the way to 0 at $k=1$, because each row has more and more say in its own prediction. The test curve falls, bottoms out at a middle $k$, then rises, because at small $k$ the predictor copies scatter that does not repeat in other rows.

| $k$ | Training MSE | Test MSE (50 rows) | MSE on 20,000 new rows |
| --- | --- | --- | --- |
| 100 | 15.31 | 15.01 | 15.57 |
| 50 | 12.80 | 12.50 | 13.85 |
| 25 | 6.80 | 6.62 | 6.27 |
| 15 | 5.65 | 5.09 | 4.93 |
| 9 | 4.73 | 4.43 | **4.64** |
| 5 | 4.38 | 4.12 | 4.82 |
| 3 | 3.54 | **3.85** | 5.39 |
| 1 | **0.00** | 6.90 | 8.73 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 370" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Error against flexibility in k-NN (svg_diagram)</title>  
<text x="310" y="16" text-anchor="middle" fill="currentColor" font-size="14">Error against flexibility (svg_diagram)</text>  
<path d="M60 30 V300 H595" fill="none" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="52" y="304">0</text><text x="52" y="236">4</text><text x="52" y="169">8</text><text x="52" y="101">12</text><text x="52" y="34">16</text></g>  
<path d="M60 232.5 H595" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<text x="90" y="250" fill="currentColor">floor = 4</text>  
<g fill="currentColor" text-anchor="middle"><text x="80" y="318">100</text><text x="150" y="318">50</text><text x="220" y="318">25</text><text x="290" y="318">15</text><text x="360" y="318">9</text><text x="430" y="318">5</text><text x="500" y="318">3</text><text x="570" y="318">1</text><text x="325" y="338">k (rigid on the left, flexible on the right)</text></g>  
<polyline fill="none" stroke="`#2b7bba`" stroke-width="2.5" points="80,41.6 150,84 220,185.3 290,204.7 360,220.2 430,226.1 500,240.3 570,300" />  
<polyline fill="none" stroke="`#e8710a`" stroke-width="2.5" points="80,46.7 150,89.1 220,188.3 290,214.1 360,225.2 430,230.5 500,235 570,183.6" />  
<polyline fill="none" stroke="`#2a9d55`" stroke-width="2.5" stroke-dasharray="7 4" points="80,37.3 150,66.3 220,194.2 290,216.8 360,221.7 430,218.7 500,209 570,152.7" />  
<g stroke-width="3"><path d="M120 357 h24" stroke="`#2b7bba`" /><path d="M240 357 h24" stroke="`#e8710a`" /><path d="M350 357 h24" stroke="`#2a9d55`" stroke-dasharray="7 4" /></g>  
<g fill="currentColor"><text x="150" y="361">training</text><text x="270" y="361">test (50 rows)</text><text x="380" y="361">20,000 new rows</text></g>  
</svg>

Look closely: the test set prefers $k=3$, but on 20,000 new rows $k=9$ does better. The test score is a **noisy estimate**.

#### Abstract: the three quantities

Let $f$ be a finished predictor and $L$ a loss function.

**Training error** is the empirical risk on the $n$ rows used to build $f$:

$$
\hat R_{\text{train}}(f) = \frac1n\sum_{i \in \text{train}} L\big(y_i, f(x_i)\big)
$$

**Expected risk** is the average loss on a new, unseen row $(X, Y)$ drawn from the same population, with $f$ held fixed:

$$
R(f) = E\big[L(Y, f(X))\big]
$$

This is what you care about. With real data you cannot compute it, because you do not have the whole population.

A **held-out test set** is $m$ rows set aside before anything is built, and used only to score the finished predictor. **Test error** is the empirical risk on those rows, and it estimates $R(f)$:

$$
\hat R_{\text{test}}(f) = \frac1m\sum_{j \in \text{test}} L\big(y_j, f(x_j)\big)
$$

```mermaid
flowchart TD
  P["Population: the process that produces rows"] -->|draw a sample| D["Your data"]
  D -->|seeded shuffle and cut| TR["Training rows"]
  D -->|seeded shuffle and cut| TE["Held-out test rows"]
  TR -->|build| F["Predictor f"]
  TR -->|score f| E1["Training error: rows f has seen"]
  F --> E1
  F --> E2["Test error: estimate of R of f"]
  TE -->|score once| E2
  P -.->|average over all new rows| R["Expected risk R of f: not observable"]
  F -.-> R
```

---

### First-Principles Mechanism & Misconceptions

#### Why test error estimates expected risk

Assume the rows are **i.i.d.** (independent draws from one population), and that $f$ was built without the test rows. Hold the training rows fixed, so $f$ is a fixed function. Write $\ell_j$ for the loss on test row $j$.

1. Each test row is a fresh draw from the population, so by definition $E[\ell_j] = R(f)$.
2. By linearity of expectation, $E\big[\frac1m\sum_j \ell_j\big] = \frac1m\sum_j E[\ell_j] = R(f)$.

So test error is an **unbiased** estimator of $R(f)$: it is right on average. Since the $\ell_j$ are independent, its standard error is $\sigma_\ell/\sqrt m$, where $\sigma_\ell$ is the standard deviation of one row's loss. You estimate it with the standard deviation of your test losses:

```python
losses = (y[test] - knn_predict(x[train], y[train], x[test], 9))**2
print(losses.mean(), losses.std(ddof=1) / np.sqrt(losses.size))   # 4.43, 0.87
```

"$4.43$ with standard error $0.87$" is an honest report. Scoring the same $k=9$ predictor on five other test sets of 50 rows gives 2.91, 3.98, 5.40, 5.10 and 4.08. The predictor never changed, only the rows did.

#### Why there is a floor at 4

In this world $Y = g(X) + \varepsilon$, where $g(x) = 10+5\sin x$ and the scatter $\varepsilon$ has mean 0, variance 4, and is independent of $X$. Expand the square for any fixed $f$:

$$
E\big[(Y-f(X))^2\big] = E\big[(g(X)-f(X))^2\big] + 2\,E\big[(g(X)-f(X))\,\varepsilon\big] + E[\varepsilon^2]
$$

The middle term is 0 by independence and $E[\varepsilon]=0$. The last term is 4. So $R(f) \ge 4$ for **every** predictor. A test score of 3.85 is therefore a lucky draw of test rows.

#### Misconception 1: "Training error tells me how I will do on new data"

> [!question] Predict  
> Replace every training $y$ with a random coin flip (0 or 1) that has nothing to do with $x$. All the $x$ values are different. What is 1-NN's training MSE?

> [!check]- Answer & Why  
> Exactly 0. Each row's nearest neighbour is itself (distance 0, and no other row shares its $x$), so the prediction equals its own $y$.

**Refute.** A perfect training score appears even when there is nothing to learn. On new rows the stored flip matches the new flip only half the time, so the MSE is 0.5.

**Repair.** The argument above needed the scored rows to play no part in building $f$. For training rows, $f(x_i)$ depends on $y_i$, so step 1 fails. Training error describes fit to stored rows. It is usually optimistic about new ones.

#### Overfitting and underfitting

Both are comparisons between predictors of different flexibility:

- $f$ **overfits** if some less flexible predictor has *higher* training error but *lower* expected risk. Here, $k=1$ compared with $k=9$.
- $f$ **underfits** if some more flexible predictor has *lower* training error and *lower* expected risk. Here, $k=100$ compared with $k=9$.

The cause connects to bias and variance. The prediction at one point is an estimator of $g(x_0)$, because it changes when the training sample changes. At $x_0 = 1.5$, over 5,000 training sets of 100 rows:

| $k$ | Bias | Variance | Cause of error |
| --- | --- | --- | --- |
| 1 | 0.01 | 3.95 | Prediction swings with the sample: overfitting |
| 9 | −0.22 | 0.48 | Small amounts of both |
| 100 | −4.07 | 0.15 | Stable but systematically wrong: underfitting |

```python
rng, x0 = np.random.default_rng(2), np.array([1.5])
preds = {1: [], 9: [], 100: []}
for t in range(5000):
    a, b = make_rows(rng, 100)
    for k in preds:
        preds[k].append(knn_predict(a, b, x0, k)[0])
for k, p in preds.items():
    print(k, np.mean(p) - (10 + 5*np.sin(1.5)), np.var(p))
```

#### Misconception 2: "I can check the test set as often as I like"

> [!question] Predict  
> Two predictors both have expected risk 5. On your test set, each independently scores 4 or 6 with equal chance. You report the lower of the two scores. What do you report on average?

> [!check]- Answer & Why  
> You report 6 only if both score 6, which has probability $1/4$. So the average report is $\frac34(4) + \frac14(6) = 4.5$. It is below the true 5, even though each score alone was unbiased.

**Refute.** This holds generally. For two scores $A$ and $B$, $\min(A,B) \le A$ always, so $E[\min(A,B)] \le E[A]$. The same holds for $B$. Picking the winner by its test score therefore tends to pick a lucky score.

In a larger experiment, we try $k = 1$ to $30$, keep the best test score, and repeat 500 times:

```python
rng = np.random.default_rng(1)
big_x, big_y = make_rows(np.random.default_rng(5), 5000)
reported, actual = [], []
for trial in range(500):
    a, b = make_rows(rng, 100)     # training rows
    c, d = make_rows(rng, 30)      # test rows
    scores = [mse(d, knn_predict(a, b, c, k)) for k in range(1, 31)]
    best_k = 1 + int(np.argmin(scores))
    reported.append(min(scores))
    actual.append(mse(big_y, knn_predict(a, b, big_x, best_k)))
print(np.mean(reported), np.mean(actual))                    # 4.28  5.00
print(np.mean(np.array(reported) < np.array(actual)))        # 0.76
```

The reported score averages 4.28, while the chosen predictor's risk on new rows averages 5.00. The report was too low in 76% of runs.

**Repair.** Once a test score influences any choice ($k$, which inputs to use, which model), those rows have helped build $f$. Make your choices without them, and score once at the end. For this unit, fix $k$ before looking. A later unit shows how to *choose* $k$ honestly. The curves above are a teaching device for seeing the behaviour, not a licence to select from them.

#### Boundary: when does a random split stand in for the future?

Only if rows are **independent** and **resemble the data met in actual use** (called *deployment*).

Suppose each customer places 5 orders. Orders from one customer have nearly the same distance $x$ and share a personal habit that shifts delivery time. Your goal is to predict for **new customers**.

```python
def make_customers(rng, n_customers, orders=5):
    centre = np.repeat(rng.uniform(0, 10, n_customers), orders)
    habit  = np.repeat(rng.normal(0, 3, n_customers), orders)
    x = centre + rng.normal(0, 0.001, centre.size)
    y = 10 + 5*np.sin(centre) + habit + rng.normal(0, 0.5, centre.size)
    return x, y

random_rows, new_customers = [], []
for seed in range(200):
    rng = np.random.default_rng(seed)
    x, y = make_customers(rng, 40)
    order = rng.permutation(200)
    tr, te = order[:150], order[150:]
    nx, ny = make_customers(np.random.default_rng(10_000 + seed), 1000)
    random_rows.append(mse(y[te], knn_predict(x[tr], y[tr], x[te], 1)))
    new_customers.append(mse(ny, knn_predict(x[tr], y[tr], nx, 1)))
print(np.mean(random_rows), np.mean(new_customers))          # 0.72  19.03
```

The random row split reports 0.72, but the error on new customers is 19.03. A test order almost always has a near-copy from the same customer in training. The fix is to split by **customer**, so that all of one customer's orders land on the same side.

---

### Contrasting Cases

**Three fits on the same data**

| Predictor | Training | New rows | Verdict |
| --- | --- | --- | --- |
| $k=100$ | 15.31 | 15.57 | Underfits: both high, close together |
| $k=9$ | 4.73 | 4.64 | Good: both near the floor of 4 |
| $k=1$ | 0.00 | 8.73 | Overfits: large gap |

The difference $R(f) - \hat R_{\text{train}}(f)$ is called the **generalization gap**. A small gap alone is not success: $k=100$ has a small gap and is useless.

**Which split matches the question?**

| Situation | Is a random row split honest? | Why |
| --- | --- | --- |
| One order per customer, stable conditions | Yes | Rows are independent and resemble future ones |
| Many orders per customer, goal: new customers | No, split by customer | Near-copies cross the cut |
| Many orders per customer, goal: their *next* order | Not quite, split by time | Knowing the customer is fair, but using later orders to predict earlier ones is not available at prediction time |
| Trained on dry season, used in rainy season | No | Deployment rows differ from the sample |

**Non-example of a test set:** 50 rows you held out, then used to pick $k$. They were held out from the averaging but not from the *choice*, so their score is no longer an unbiased estimate for the chosen predictor.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why is a test score unbiased for $R(f)$, while a training score generally is not? Name the assumptions.

> [!check]- Answer & Why  
> Test rows are independent draws from the target population that played no part in building $f$. So each loss has expectation $R(f)$, and by linearity so does their average. Training rows helped determine $f$, so their losses are not fresh draws: $f$ has been shaped to fit them.

> [!question] 2. Discrimination  
> Training and test MSE: A = (0.1, 9.0), B = (8.0, 8.3), C = (2.1, 2.6). Label each. You then pick C because its test score is lowest. May you report 2.6 as C's expected performance?

> [!check]- Answer & Why  
> A overfits relative to C (lower training error, much worse test error). B underfits relative to C (both errors higher). C is the best of the three on this evidence. But 2.6 is now the *winner's* score, so it tends to be optimistic. An honest figure needs rows that played no part in the choice.

> [!question] 3. Novel transfer: write it from scratch  
> Sensors on 30 machines record one row per minute. You must predict overheating on machines **not yet installed**. Write `split_groups(groups, n_test_groups, seed)` returning train and test row indices, with assert checks. `groups[i]` is the machine ID of row `i`. Then say why shuffling rows would mislead.

> [!check]- Answer & Why
>
> 
>
```python
def split_groups(groups, n_test_groups, seed):
    ids = np.random.default_rng(seed).permutation(np.unique(groups))
    is_test = np.isin(groups, ids[:n_test_groups])
    return np.flatnonzero(~is_test), np.flatnonzero(is_test)

g = np.array([7, 7, 2, 2, 2, 9, 9, 4])
tr, te = split_groups(g, 2, 0)
assert np.intersect1d(g[tr], g[te]).size == 0    # no machine on both sides
assert tr.size + te.size == g.size               # no row lost
assert np.unique(g[te]).size == 2
```
>
> Neighbouring minutes from one machine are near-copies. A row shuffle puts them on both sides, so the score measures recall of a known machine instead of performance on a new one. Note that the effective amount of independent test evidence depends on the number of **machines**, not just rows, so $\sigma_\ell/\sqrt{\text{rows}}$ would understate the uncertainty.

> [!question] 4. Spiral link: sampling noise  
> A test set of 36 independent rows gives MSE 6.0, and the standard deviation of the per-row losses is 9. A colleague's model scores 5.0 on another independent test set of the same size and spread. Is theirs clearly better?

> [!check]- Answer & Why  
> No. Each score has standard error $9/\sqrt{36} = 1.5$. The standard error of the difference of two independent scores is $\sqrt{1.5^2+1.5^2} \approx 2.1$, about twice the observed gap of 1.0. Sampling luck could easily produce it.

> [!question] 5. Spiral link: the best constant  
> Prove that k-NN with $k = n$ (all training rows) is the best constant predictor under squared loss. Can it overfit badly?

> [!check]- Answer & Why  
> With $k=n$, every query averages all $n$ training targets, so the output is $\bar y$ whatever $x$ is. You showed earlier that the mean minimizes empirical squared risk among constants. It has very little flexibility and low variance, so serious overfitting is not the concern. Underfitting is, whenever $y$ really does depend on $x$.

---

### Retention Anchors

**Primitives**

- **Training error:** average loss on rows that built the predictor.
- **Expected risk $R(f)$:** average loss on new rows from the population. This is the target.
- **Test error:** average loss on held-out rows. It is a noisy, unbiased estimate of $R(f)$.
- **Overfitting / underfitting:** too much / too little flexibility, judged by risk on new rows.

**Causal edges**

- Row helps build $f$ → its loss is no longer a fresh draw → training error misleads.
- Smaller $k$ → higher variance and usually lower bias.
- More test rows → smaller standard error (shrinks like $1/\sqrt m$).
- Choosing by test score → lucky scores win → optimistic report.
- Near-copies on both sides of the split → score looks far better than deployment.

**Refuted**

- ✗ "Zero training error means a great model." 1-NN reaches it on coin flips.
- ✗ "Looking at the test set is free." Every choice it influences uses it up a little.

**One-line rule:** split the way the future will arrive, decide everything without the test rows, score once, and report the uncertainty.
