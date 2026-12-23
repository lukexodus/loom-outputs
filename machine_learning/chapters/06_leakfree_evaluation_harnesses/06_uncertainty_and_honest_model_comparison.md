## Uncertainty and Honest Model Comparison

### Advance Organizer

You can build a leak-free harness and get one honest score from a sealed test set. That score still depends on **which rows happened to land in the test set**.

Three refreshers:

- **Samples and sampling noise (ch00.it17):** a number computed from a sample is an estimator, so a different sample gives a different value, and the standard error (SE) measures the typical size of that wobble.
- **Confusion matrices (ch06.it01):** accuracy is the share of rows a model gets right at a chosen decision threshold.
- **Sealed test set (ch06.it05):** the test set is used only after all modelling choices are fixed.

This also extends ch01.it04: test error is an *estimate* of expected risk on unseen data. Here you attach an uncertainty range to that estimate, and to the **difference** between two models.

> [!question] Entry Prediction  
> Models A and B are scored on the same 200 test rows. A gets 80% right and B gets 85% right. Is that enough to say B is better? If not, what one extra piece of information would you ask for?

> [!check]- Answer & Why  
> It is not enough. You need to know **how often the models disagree, and in which direction**. A net gain of 10 rows could come from B winning 12 and losing 2, which is a lopsided record. It could also come from B winning 35 and losing 25, which is close to what two evenly matched models might produce by luck.

### Concrete-to-Abstract Model

#### Step 1: Resample five rows by hand

A 1 means the model got that row right.

| Row index | 0 | 1 | 2 | 3 | 4 | Accuracy |
| --- | --- | --- | --- | --- | --- | --- |
| A correct | 1 | 0 | 1 | 1 | 0 | 0.6 |
| B correct | 1 | 1 | 1 | 1 | 0 | 0.8 |

We would like to collect many new test sets, but we have only one. So we let it **stand in for the population** and draw new test sets from it.

**Bootstrap resampling** means drawing $n$ rows from your $n$ rows *with replacement*: after picking a row, you put it back, so it can be picked again. Then you recompute the metric.

The key move for comparing models is to draw **one** list of indices and score **both** models on it.

| Draw | Indices drawn | A | B | B − A |
| --- | --- | --- | --- | --- |
| 1 | 1, 1, 3, 4, 0 | 0.4 | 0.8 | 0.4 |
| 2 | 2, 0, 4, 4, 3 | 0.6 | 0.6 | 0.0 |
| 3 | 1, 2, 2, 3, 0 | 0.8 | 1.0 | 0.2 |

The spread of the last column shows how much the gap depends on which rows you got. Five rows are far too few for a trustworthy range, so this table shows only the mechanics.

#### Step 2: The procedure

```mermaid
flowchart TD
    T["Sealed test set: y, predictions of A, predictions of B (all frozen)"] --> I["Draw n row indices with replacement"]
    I --> A["Metric of A on these rows"]
    I --> B["Metric of B on the SAME rows"]
    A --> D["Store difference: B minus A"]
    B --> D
    D --> Q{"R differences collected?"}
    Q -- "no" --> I
    Q -- "yes" --> S["Sort them and keep the middle 95 percent"]
```

No model is refitted. Only the test rows are redrawn.

#### Step 3: Name the objects

- $\Delta$ is the **true** difference, accuracy of B minus accuracy of A, on new rows from the same process. You never see it.
- $\hat\Delta$ is the difference on your actual test set.
- $\Delta^*$ is the difference on one bootstrap resample.
- $R$ is the number of resamples. This unit uses $R = 10{,}000$.

A **confidence interval** is a range computed from data by a procedure with a stated long-run success rate. For a 95% interval: if you repeated the whole study on fresh test sets, about 95% of the intervals built this way would contain the true value. For the bootstrap, the "95%" is approximate.

The simplest bootstrap interval takes the 2.5th and 97.5th **percentiles** of the sorted $\Delta^*$ values, meaning the values with 2.5% and 97.5% of the list below them.

**Paired model comparison** means comparing two models row by row on identical rows, so that an easy or hard draw of rows affects both together.

The **null hypothesis of no difference** is the claim $H_0: \Delta = 0$. You check it against the interval:

| 95% interval for $\Delta$ | What it licenses | What it does **not** license |
| --- | --- | --- |
| Entirely above 0 | The data are hard to square with $H_0$; evidence favours B | "B is better by exactly $\hat\Delta$" |
| Contains 0 | This test set has not established a difference | "A and B are equally good" |
| Entirely below 0 | Evidence favours A | "A is better on every kind of data" |

#### Boundary: dependent rows

The procedure above assumes rows are independent draws. Suppose instead each patient contributes many rows. Those rows resemble each other, so 30 rows from one patient carry much less information than 30 different patients.

In that case, **resample whole patients**. With patients 0, 1 and 2, a draw of `[2, 0, 2]` means all rows of patient 2, all rows of patient 0, then all rows of patient 2 again.

For data ordered in time, cut the timeline into contiguous blocks and resample whole blocks. Blocks must be long enough that dependence *between* blocks is weak.

**Fold scores are not independent either.** In 5-fold cross-validation, any two training sets share 3 of their 4 training folds. Dividing the standard deviation of the 5 fold scores by $\sqrt{5}$ treats them as independent samples, so it is not a valid standard error.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: same scores, opposite conclusions

Two scenarios use 200 test rows. In both, A scores 0.80 and B scores 0.85.

| Scenario | Both right | Only A right | Only B right | Both wrong |
| --- | --- | --- | --- | --- |
| 1: rarely disagree | 158 | 2 | 12 | 28 |
| 2: often disagree | 135 | 25 | 35 | 5 |

```python
import numpy as np

def make(both, only_a, only_b, neither):
    counts = [both, only_a, only_b, neither]
    a = np.repeat([1, 1, 0, 0], counts)   # repeat each 0/1 value "count" times
    b = np.repeat([1, 0, 1, 0], counts)
    return a, b

def paired_bootstrap(a, b, R=10_000, seed=0):
    assert a.shape == b.shape
    n = len(a)
    rng = np.random.default_rng(seed)
    idx = rng.integers(0, n, size=(R, n))  # each row of idx is one resample
    acc_a = a[idx].mean(axis=1)
    acc_b = b[idx].mean(axis=1)            # same idx, so the draws are paired
    return acc_a, acc_b, acc_b - acc_a

for counts in [(158, 2, 12, 28), (135, 25, 35, 5)]:
    for values in paired_bootstrap(*make(*counts)):
        print(np.percentile(values, [2.5, 97.5]).round(3))
    print()
```

| 95% interval | Scenario 1 | Scenario 2 |
| --- | --- | --- |
| Accuracy of A | [0.745, 0.855] | [0.745, 0.855] |
| Accuracy of B | [0.800, 0.895] | [0.800, 0.895] |
| **Difference B − A** | **[0.015, 0.085]** | **[−0.025, 0.125]** |

The per-model intervals are identical across scenarios. Only the paired difference tells them apart.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Overlapping model intervals versus paired difference intervals (svg_diagram)</title>  
<text x="10" y="20" font-weight="bold">Each model alone (svg_diagram)</text>  
<text x="10" y="55">Model A</text>  
<line x1="206" y1="50" x2="418" y2="50" stroke="currentColor" stroke-width="4" />  
<circle cx="312" cy="50" r="6" />  
<text x="10" y="90">Model B</text>  
<line x1="312" y1="85" x2="494" y2="85" stroke="currentColor" stroke-width="4" />  
<circle cx="408" cy="85" r="6" />  
<line x1="120" y1="110" x2="600" y2="110" stroke="currentColor" />  
<text x="120" y="128" text-anchor="middle">0.70</text>  
<text x="216" y="128" text-anchor="middle">0.75</text>  
<text x="312" y="128" text-anchor="middle">0.80</text>  
<text x="408" y="128" text-anchor="middle">0.85</text>  
<text x="504" y="128" text-anchor="middle">0.90</text>  
<text x="600" y="128" text-anchor="middle">0.95</text>  
<text x="10" y="170" font-weight="bold">Paired difference B − A</text>  
<line x1="240" y1="180" x2="240" y2="285" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="10" y="210">Scenario 1</text>  
<line x1="276" y1="205" x2="444" y2="205" stroke="currentColor" stroke-width="4" />  
<circle cx="360" cy="205" r="6" />  
<text x="10" y="250">Scenario 2</text>  
<line x1="180" y1="245" x2="540" y2="245" stroke="currentColor" stroke-width="4" />  
<circle cx="360" cy="245" r="6" />  
<line x1="120" y1="285" x2="600" y2="285" stroke="currentColor" />  
<text x="120" y="303" text-anchor="middle">−0.05</text>  
<text x="240" y="303" text-anchor="middle">0</text>  
<text x="360" y="303" text-anchor="middle">0.05</text>  
<text x="480" y="303" text-anchor="middle">0.10</text>  
<text x="600" y="303" text-anchor="middle">0.15</text>  
</svg>

#### Why pairing matters: the derivation

For row $i$, let $a_i, b_i \in \{0,1\}$ record correctness, and let $d_i = b_i - a_i$. Then $\hat\Delta$ is the mean of the $d_i$. For independent rows:

$$
\operatorname{Var}(\hat\Delta) = \frac{\operatorname{Var}(a) + \operatorname{Var}(b) - 2\operatorname{Cov}(a,b)}{n}
$$

This comes from expanding the square in $\operatorname{Var}(b-a)$. When both models tend to succeed on the same rows, the covariance is positive and **subtracts** noise.

Scenario 1, step by step:

1. $\operatorname{Var}(a) = 0.80 \times 0.20 = 0.16$, because each $a_i$ is Bernoulli.
2. $\operatorname{Var}(b) = 0.85 \times 0.15 = 0.1275$.
3. $\operatorname{Cov}(a,b) = P(\text{both right}) - 0.80 \times 0.85 = 0.79 - 0.68 = 0.11$.
4. $\text{SE} = \sqrt{(0.16 + 0.1275 - 0.22)/200} \approx 0.0184$.
5. When $\hat\Delta$ has a roughly Gaussian shape, $\hat\Delta \pm 1.96\,\text{SE}$ is an approximate 95% interval: $0.05 \pm 0.036 = [0.014, 0.086]$. This agrees with the bootstrap.

If you wrongly draw separate indices for A and B, the covariance term disappears. The SE becomes about $0.038$ and the interval about $[-0.024, 0.124]$. You would have thrown away the evidence.

The bootstrap is most useful for metrics without such a short formula, such as AUC, precision or a cost-based score.

#### Misconception repair

**"A higher point score proves B is better."** Scenario 2 refutes this. B leads by 5 points, yet the interval includes zero and negative values.

**"The two models' intervals overlap, so there is no difference."** Scenario 1 refutes this. The intervals overlap from 0.800 to 0.855, yet the paired interval lies wholly above zero. Per-model intervals answer "how uncertain is each score?", while your question is "how uncertain is the gap?"

#### Faded Practice 1: finish the arithmetic

> [!question] Judge a new comparison  
> On 400 independent rows: both right 300, only A right 30, only B right 34, both wrong 36.
>
> 1. $\hat\Delta = (\_\_ - \_\_)/400$
> 2. The mean of $d_i^2$ is the share of rows where the models disagree: $\_\_$
> 3. $\text{SE} = \sqrt{(\text{mean of } d_i^2 - \hat\Delta^2)/400}$
> 4. Give the approximate 95% interval and your conclusion.

> [!check]- Answer & Why
>
> 1. $\hat\Delta = (34 - 30)/400 = 0.01$. Rows where both agree contribute zero.
> 2. $64/400 = 0.16$.
> 3. $\text{SE} = \sqrt{(0.16 - 0.0001)/400} \approx 0.020$.
> 4. $0.01 \pm 0.039 = [-0.029, 0.049]$.
>
> No difference has been established. This is **not** proof of equality: the data remain compatible with B being about 4.9 points better or about 2.9 points worse.

#### Faded Practice 2: move to a regression metric

> [!question] Fill the blanks  
> MAE is the mean absolute error, so lower is better.
>
> 
>
```python
def paired_mae_bootstrap(y, pred_a, pred_b, R=10_000, seed=0):
    err_a = np.abs(y - pred_a)
    err_b = np.abs(y - pred_b)
    n = len(y)
    rng = np.random.default_rng(seed)
    idx = rng.integers(0, ____, size=(R, ____))
    delta = err_a[idx].mean(axis=1) - err_b[____].mean(axis=1)
    return np.percentile(delta, [____, ____])
```
>
> Which model does a positive `delta` favour?

> [!check]- Answer & Why  
> The blanks are `n`, `n`, `idx`, `2.5`, `97.5`.
>
> - Each resample has the same size as the test set, because uncertainty depends on sample size.
> - Reusing `idx` preserves the pairing.
> - `delta` is A's error minus B's error, so a positive value favours **B**. Always write down the direction of subtraction.

#### What the interval leaves out

- It measures test-row sampling noise for **these two fitted models**. It does not show what would happen if you retrained on different training data.
- It does not repair leakage, an unrepresentative test set or a shift in the data after deployment.
- It does not undo selection optimism. If you tried many models on this test set and kept the winner, the interval is too favourable. Computing it also does not restore your test-set budget.
- Excluding zero does not make a gap important. A tiny gain can be clear on a huge test set and still be worth less than its cost.
- It can mislead when there are very few rows, groups or rare-class cases. If two models never disagree in your sample, the paired interval is exactly $[0, 0]$, which does not prove they never disagree on new data.

### Exit Check (Production & Transfer)

Attempt all three without looking back.

> [!question] 1. Causal explanation  
> Why can a paired interval exclude zero while the two per-model intervals overlap? Why must the resampling be with replacement?

> [!check]- Answer & Why  
> Each per-model interval includes noise from whether the drawn rows are easy or hard. That noise is largely **shared** by two models that succeed and fail on the same rows, and subtracting on identical rows cancels much of it. In the formula, this is the $-2\operatorname{Cov}(a,b)$ term. Pairing helps most when the covariance is large and positive.
>
> Without replacement, drawing $n$ rows from $n$ returns every row exactly once. Every resample would give the same metric, and the spread would be falsely zero.

> [!question] 2. Transfer judgement  
> A test set has 1,200 rows from 40 patients. The difference "MAE of ridge minus MAE of a tree ensemble" is 0.4. Resampling rows gives the interval [0.2, 0.6]. Resampling patients gives [−0.3, 1.1]. The goal is to predict for **new patients**. Which interval do you report, and what do you conclude?

> [!check]- Answer & Why  
> Report the **patient** interval. The unit that arrives fresh in deployment is a patient, and rows within a patient are dependent. The row interval behaves as if there were 1,200 independent pieces of information, so it is too narrow.
>
> The patient interval contains zero, so an advantage for the ensemble has not been established. It also has not been shown that the models are equal. The data are compatible with ridge being somewhat better or the ensemble being considerably better. More patients would help far more than more rows from the same patients.
>
> This assumes the test patients were also kept out of training. Resampling cannot fix group leakage.

> [!question] 3. Unassisted production  
> Write `group_bootstrap(y, pred_a, pred_b, groups, R=2000, seed=0)`. It should return a 95% interval for MAE of A minus MAE of B, resampling whole groups and keeping the models paired. Then write one assert-based self-check.

> [!check]- Answer & Why
>
> 
>
```python
def group_bootstrap(y, pred_a, pred_b, groups, R=2000, seed=0):
    err_a = np.abs(y - pred_a)
    err_b = np.abs(y - pred_b)
    # one array of row positions per group
    rows = [np.flatnonzero(groups == g) for g in np.unique(groups)]
    G = len(rows)
    rng = np.random.default_rng(seed)
    delta = np.empty(R)
    for r in range(R):
        picked = rng.integers(0, G, size=G)                # draw groups
        idx = np.concatenate([rows[g] for g in picked])    # keep all their rows
        delta[r] = err_a[idx].mean() - err_b[idx].mean()   # same rows for both
    return np.percentile(delta, [2.5, 97.5])

y = np.arange(12.0)
groups = np.repeat([0, 1, 2], 4)
low, high = group_bootstrap(y, y + 2, y + 1, groups)
assert low == 1.0 and high == 1.0
```
>
> In the check, A is always off by 2 and B by 1, so every resample must give a difference of exactly 1. The check catches sign errors and gross indexing mistakes. It does **not** prove that whole groups are being resampled; to check that, inspect the group labels in `idx`.

### Retention Anchors

**Core primitives**

- **Bootstrap resampling:** redraw $n$ units from $n$, with replacement, and recompute.
- **Confidence interval:** a range whose *procedure* captures the true value at about the stated rate.
- **Paired comparison:** same resampled units for both models, then subtract.
- **Null hypothesis of no difference:** $\Delta = 0$.

**Causal edges**

- Finite test set → scores vary from sample to sample.
- Shared hard and easy rows → positive covariance → pairing reduces the noise in the gap.
- Dependent rows treated as independent → interval usually too narrow → false confidence.

**Boundary conditions**

- Independent rows: resample rows. Grouped rows: resample groups. Time-ordered dependence: resample blocks.
- Fold scores are not independent samples.
- An interval containing zero means "not established", never "proven equal".
- Overlapping per-model intervals do not settle the comparison.
- The interval does not cover retraining variation, leakage, distribution shift or test-set reuse.
