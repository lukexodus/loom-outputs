## Feature Importance Without Fooling Yourself

### Advance Organizer

You can now grow a tree, bag many trees into a forest, and score it on held-out rows. The next question people ask is **"which columns is the model using?"** A **feature importance score** answers with one number per column.

This unit builds two such scores by hand, breaks both on purpose, and shows what they can and cannot tell you.

Two refreshers:

- **Harness (ch06.it04):** a splitter decides which rows are held out, and a pipeline fits every learned step on the training rows only.
- **Random forest (ch08.it04):** many trees are each grown on a bootstrap sample, each split looks at a random subset of columns, and the trees vote.

> [!question] Entry Prediction  
> Eight parcels are used for training. `Rain` records whether it rained on delivery day. `Tag` is a **random number** printed on the label, with no connection to anything.
>
| Parcel | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rain | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| Tag | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Late | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |
>
> A tree is grown until every leaf is pure (all one label). Which column will get more credit for reducing impurity, `Rain` or `Tag`? Write down a guess for each one's percentage.

> [!check]- Answer & Why  
> `Tag` gets **75%** and `Rain` gets **25%**. `Rain` is chosen first, but it leaves mistakes behind. Only `Tag`, which is different on every row, can separate the leftovers. The trace below shows each step.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Worked example, credit from impurity

**Gini impurity** measures how mixed a group is: $G = 2p(1-p)$, where $p$ is the fraction of late parcels.

1. **Root.** 4 of 8 are late, so $G = 2(0.5)(0.5) = 0.5$.
2. **Split on Rain.** Rainy parcels are 3 late, 1 on time. Dry parcels are 1 late, 3 on time. Each group has $G = 0.375$, so the decrease is $0.5 - 0.375 = 0.125$. No `Tag` threshold does better (the best gives about $0.071$).
3. **Rainy node.** `Rain` is now constant here, so it cannot split again. `Tag ≤ 6` makes both sides pure.
4. **Dry node.** For the same reason, only `Tag` can help. `Tag ≤ 7` makes both sides pure.

```mermaid
graph TD
    A["All 8 parcels, G = 0.5<br/>split: Rain"] -->|Rain = 1| B["4 parcels, G = 0.375<br/>split: Tag ≤ 6"]
    A -->|Rain = 0| C["4 parcels, G = 0.375<br/>split: Tag ≤ 7"]
    B -->|yes| D["Late"]
    B -->|no| E["On time"]
    C -->|yes| F["On time"]
    C -->|no| G["Late"]
```

Each split earns its impurity decrease, **weighted by the fraction of rows that reach it**.

| Column | Credit earned | Total | Share |
| --- | --- | --- | --- |
| Rain | $\frac{8}{8}(0.125)$ | 0.125 | 25% |
| Tag | $\frac{4}{8}(0.375) + \frac{4}{8}(0.375)$ | 0.375 | 75% |

This is **impurity-based importance**. The totals add to $0.5$, the root impurity, because every leaf ended pure.

#### Step 2: Worked example, credit from shuffling

A different question: **if I scramble one column on new rows, how much worse does the finished model do?**

To **permute** (shuffle) a column means to reorder its values randomly across rows. The other columns, the labels, and the tree stay as they are. There is no refitting.

Here are eight **held-out** parcels (not used to grow the tree). Instead of rolling one random shuffle, we compute the average over all shuffles. When a column is shuffled, each row is equally likely to receive any of that column's 8 values.

| Parcel | Rain | Tag | Late | Tree says | Correct now | Chance correct, Tag shuffled | Chance correct, Rain shuffled |
| --- | --- | --- | --- | --- | --- | --- | --- |
| v1 | 1 | 2 | 1 | 1 | ✓ | 6/8 | 1/2 |
| v2 | 1 | 4 | 1 | 1 | ✓ | 6/8 | 1/2 |
| v3 | 1 | 7 | 1 | 0 | ✗ | 6/8 | 0 |
| v4 | 1 | 5 | 0 | 1 | ✗ | 2/8 | 1/2 |
| v5 | 0 | 1 | 0 | 0 | ✓ | 7/8 | 1/2 |
| v6 | 0 | 3 | 0 | 0 | ✓ | 7/8 | 1/2 |
| v7 | 0 | 8 | 0 | 1 | ✗ | 7/8 | 1/2 |
| v8 | 0 | 6 | 1 | 0 | ✗ | 1/8 | 1/2 |
| **Sum** |  |  |  |  | **4** | **5.25** | **3.5** |

How to read row v1: its `Rain` stays 1, so the tree says "late" whenever the incoming `Tag` is at most 6. That covers 6 of the 8 tags.

| Situation | Accuracy | Importance = original − shuffled |
| --- | --- | --- |
| Original | $4/8 = 0.5$ |  |
| Tag shuffled | $5.25/8 \approx 0.656$ | $\approx -0.156$ |
| Rain shuffled | $3.5/8 \approx 0.438$ | $\approx +0.063$ |

The ranking has flipped. **Negative** importance means the model did *better* with `Tag` scrambled, because it had memorized noise.

#### Step 3: Faded example

> [!question] Your turn: the same shuffle on the training rows  
> Use the same tree and shuffle `Tag` on the **training** parcels, whose tags are also 1 to 8. Fill the blanks.
>
| Group | Rows | Chance correct per row |
| --- | --- | --- |
| Rainy, late | 3 | ____ |
| Rainy, on time | 1 | ____ |
| Dry, on time | 3 | ____ |
| Dry, late | 1 | ____ |
>
> Shuffled accuracy = ____. Original training accuracy = ____. Importance of `Tag` = ____.

> [!check]- Answer & Why  
> The chances are $6/8, 2/8, 7/8, 1/8$. Shuffled accuracy is $(18+2+21+1)/64 = 42/64 \approx 0.656$. Original accuracy is $1.0$, so importance is $\approx +0.344$.
>
> **Why it matters:** the same tree and the same useless column score $+0.344$ on training rows and $-0.156$ on held-out rows. On training rows, breaking a memorized pattern looks like losing real skill. Compute permutation importance on held-out rows.

#### Step 4: The general rules

**Impurity-based importance** of column $j$ in one tree, summed over the nodes $t$ that split on $j$:

$$
I_j = \sum_{t \text{ splits on } j} \frac{n_t}{n}\,\Delta G_t
$$

Here $n_t$ is the number of rows reaching node $t$, $n$ is the number of rows at the root, and $\Delta G_t$ is the impurity decrease there. A forest averages $I_j$ over its trees, and the results are often rescaled to sum to 1.

**Permutation importance**, with score $S$ (higher is better) and $R$ random shuffles:

$$
PI_j = S(X, y) - \frac{1}{R}\sum_{r=1}^{R} S\big(X^{(j,r)}, y\big)
$$

$X^{(j,r)}$ is the held-out table with column $j$ shuffled the $r$-th time.

|  | Impurity-based | Permutation |
| --- | --- | --- |
| Asks | Where did training splits reduce mixing? | How much does this fitted model lose without the column's row-by-row information? |
| Data used | Training rows | Whatever you give it (use held-out) |
| Works for | Trees and forests | Any fitted model |

### First-Principles Mechanism & Misconceptions

#### Why many-valued columns win impurity credit

- **More tries.** A yes/no column offers one threshold. A column with $m$ distinct values offers $m-1$. More tries give more chances of a lucky cut.
- **Never used up.** Once a path splits on a yes/no column, that column is constant below. A many-valued column can split again and again.
- **No exam.** The credit is computed on training rows, so a lucky cut is never tested.

Depth and leaf-size limits reduce this effect by stopping some of the lucky cuts. They do not guarantee its removal.

#### Correlated-feature masking

**Correlated-feature masking** happens when columns carry overlapping information, so the model can lean on one when you disturb another. Each then looks less important than the shared information is.

Take balanced data where `Late` equals `Rain` exactly, plus `RainCopy`, a duplicate. A forest has 5 one-split trees: by random draw, **2 use Rain and 3 use RainCopy**.

| Action | What the vote does | Accuracy | Permutation importance |
| --- | --- | --- | --- |
| Nothing | All 5 agree | 1.0 |  |
| Shuffle Rain | 3 intact trees outvote 2 | 1.0 | **0** |
| Shuffle RainCopy | 3 scrambled trees win | 0.5 on average | **0.5** |
| Shuffle both together | All 5 scrambled | 0.5 on average | **0.5** for the pair |

`Rain` scores zero although it predicts perfectly. Which column "won" was decided by the random draw. Impurity credit is split too: $\frac{2}{5}(0.5) = 0.2$ against $\frac{3}{5}(0.5) = 0.3$.

**Repair:** shuffle related columns as one group, using the same row order for all of them. Dropping one column and refitting does not solve this, since the model simply switches to the copy.

#### Runnable experiment: both traps at once

The data has 400 training and 2000 held-out rows. `rain` agrees with `late` about 80% of the time, and `tag` is pure noise.

> [!question] Predict before running  
> You add an exact copy of `rain`. What happens to (a) `rain`'s impurity share, (b) `tag`'s impurity share, and (c) the drop when `rain` and its copy are shuffled together?

> [!check]- Answer & Why  
> (a) It falls, often to around half, because the two copies divide the same splits. (b) It stays about the same, since the copy adds no new information. (c) It stays close to what `rain` alone scored before, because the model's total reliance on rain has hardly changed.

```python
import numpy as np

def gini(y):
    p = y.mean()
    return 2 * p * (1 - p)

def grow(X, y, rng, n_total, credit):
    """Grow to pure leaves; add each split's weighted Gini decrease to credit[column]."""
    if gini(y) == 0:
        return int(y[0])
    best = None
    for j in rng.permutation(X.shape[1]):          # random column order
        values = np.unique(X[:, j])
        if len(values) < 2:
            continue
        for t in (values[:-1] + values[1:]) / 2:   # every threshold
            left = X[:, j] <= t
            drop = gini(y) - left.mean() * gini(y[left]) - (~left).mean() * gini(y[~left])
            if best is None or drop > best[0] + 1e-12:
                best = (drop, j, t, left)
        break                                      # one random usable column per node
    if best is None:
        return int(y.mean() >= 0.5)
    drop, j, t, left = best
    credit[j] += len(y) / n_total * drop
    return (j, t, grow(X[left], y[left], rng, n_total, credit),
                  grow(X[~left], y[~left], rng, n_total, credit))

def predict_tree(node, X):
    if not isinstance(node, tuple):
        return np.full(len(X), node)
    j, t, lo, hi = node
    left = X[:, j] <= t
    out = np.empty(len(X), dtype=int)
    out[left] = predict_tree(lo, X[left])
    out[~left] = predict_tree(hi, X[~left])
    return out

def accuracy(forest, X, y):
    votes = np.mean([predict_tree(tree, X) for tree in forest], axis=0)
    return np.mean((votes > 0.5) == y)

def make_data(n, rng, copy):
    rain = rng.integers(0, 2, n)
    y = np.where(rng.random(n) < 0.2, 1 - rain, rain)   # 20% of labels disagree with rain
    tag = rng.random(n)                                 # pure noise, all values distinct
    cols = [rain, tag] + ([rain.copy()] if copy else [])
    return np.column_stack(cols).astype(float), y

def run(copy, seed=0):
    rng = np.random.default_rng(seed)
    X, y = make_data(400, rng, copy)
    Xv, yv = make_data(2000, rng, copy)
    credit = np.zeros(X.shape[1])
    forest = []
    for _ in range(101):
        rows = rng.integers(0, len(y), len(y))          # bootstrap sample
        forest.append(grow(X[rows], y[rows], rng, len(y), credit))
    names = ["rain", "tag"] + (["rain_copy"] if copy else [])
    base = accuracy(forest, Xv, yv)
    print("copy =", copy, "| validation accuracy", round(base, 3))
    share = credit / credit.sum()
    groups = [[j] for j in range(len(names))] + ([[0, 2]] if copy else [])
    for g in groups:
        scores = []
        for _ in range(10):
            Xs = Xv.copy()
            order = rng.permutation(len(yv))
            Xs[:, g] = Xv[order][:, g]                  # one shared shuffle per group
            scores.append(accuracy(forest, Xs, yv))
        label = "+".join(names[j] for j in g)
        imp = f"{share[g].sum():.3f}"
        print(f"  {label:15s} impurity share {imp}   permutation {base - np.mean(scores):+.3f}")

for seed in (0,1,2):
    print("seed", seed)
    run(False, seed)
    run(True, seed)
```

Results from running this script (a **seed** fixes the random draws):

| Seed | Columns | Impurity share: rain / tag / copy | Permutation: rain / tag / copy | Pair shuffled |
| --- | --- | --- | --- | --- |
| 0 | no copy | 0.355 / 0.645 / none | +0.168 / +0.014 / none | none |
| 0 | with copy | 0.188 / 0.641 / 0.172 | +0.125 / +0.010 / +0.035 | +0.173 |
| 1 | no copy | 0.325 / 0.675 / none | +0.163 / −0.003 / none | none |
| 1 | with copy | 0.147 / 0.674 / 0.179 | +0.046 / −0.009 / +0.125 | +0.162 |
| 2 | no copy | 0.323 / 0.677 / none | +0.176 / +0.003 / none | none |
| 2 | with copy | 0.133 / 0.670 / 0.197 | +0.030 / −0.001 / +0.148 | +0.184 |

The noise column takes about two thirds of the impurity credit. The forest's held-out accuracy is only 0.66 to 0.69, while the one-line rule "late if rain" would score about 0.80 by design. Importance scores describe this flawed model, not an ideal one.

#### A dominant feature is a reason to audit

Suppose you add `refund_issued`, and refunds are given *because* a parcel was late. It will dominate both scores, held-out accuracy will look superb, and the model will be useless at dispatch time. Held-out rows carry the same leak, so **permutation importance cannot detect it**.

```mermaid
graph TD
    A["One feature dominates"] --> B{"Value known at prediction time?"}
    B -->|No| L["Leak: remove it and re-evaluate"]
    B -->|Yes| C{"Was it produced by, or after, the outcome?"}
    C -->|Yes| L
    C -->|No| D{"Do groups, time order or preprocessing cross the split?"}
    D -->|Yes| M["Fix the harness and re-evaluate"]
    D -->|No| E["Keep it: the model relies on it<br/>(still not proof of cause)"]
```

#### Misconception 1: "An important feature causes the outcome"

> [!question] Predict  
> `support_calls` (calls a customer made before the delivery window) is the top feature for predicting lateness. If you disconnect the support phone line, will fewer parcels be late?

> [!check]- Answer & Why  
> **Refute:** there is no reason to expect it. Calls may be a *symptom* of a delay already under way. Blocking the symptom leaves the trucks where they are.
>
> **Repair:** importance describes **what the model relies on**. A causal claim needs evidence about what happens when you *change* the thing, ideally in an experiment where the change is assigned at random. Shuffling a column changes the model's input, not the world.

#### Misconception 2: "Impurity importance treats all feature types fairly"

> [!question] Predict  
> A random customer ID and a real yes/no column go into a full-depth forest. Can the ID rank first on impurity importance?

> [!check]- Answer & Why  
> **Refute:** yes. In the experiment, pure noise received about 65 to 68% of the credit.
>
> **Repair:** impurity credit reflects opportunities to split as well as real signal. Check it against held-out permutation importance.

#### Boundary conditions

- **A score belongs to a model, a dataset and a metric.** Change any of them and the ranking can change.
- **Low importance does not mean irrelevant.** Masking can hide a strong signal.
- **Shuffling can invent impossible rows.** If `rain` and `rain_millimetres` are linked, shuffling one can produce "no rain, 30 mm", and the model is judged on inputs it never learned from.
- **Few rows mean noisy scores.** More shuffles reduce shuffle randomness, but not the uncertainty from having a small held-out set.
- **Choosing features is selection.** If you drop columns using importance, do it on validation data, not on the final test set.

### Contrasting Cases

| Case | Impurity score | Held-out permutation | What is going on | Action |
| --- | --- | --- | --- | --- |
| Random many-valued column | Can be high | Near zero or negative | Memorized noise | Distrust the impurity rank |
| Two duplicated useful columns | Split between them | Each can be low, pair is high | Masking | Shuffle as a group |
| Leaked column (`refund_issued`) | Very high | Very high | Model reads the answer | Remove it, re-evaluate |
| **Non-example:** `distance_km`, known at dispatch | High | High | Legitimate reliance, passes the audit | Keep it, make no causal claim from the score |

Compare the last two rows. **The scores look the same.** Only knowledge of how and when each value was recorded separates them.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A tree starts with 10 rows, 4 of them positive. It splits on A into 4 rows (all negative) and 6 rows (4 positive). The 6-row node then splits on B into two pure leaves. Compute each column's impurity-based importance and share. Then state how permutation importance would be computed instead.

> [!check]- Answer & Why  
> Root: $G = 2(0.4)(0.6) = 0.48$. The 6-row node: $G = 2(\tfrac23)(\tfrac13) = \tfrac49$.
>
> A: $0.48 - \tfrac{6}{10}\cdot\tfrac49 \approx 0.213$, a share of about 44%.
>
> B: $\tfrac{6}{10}\cdot\tfrac49 \approx 0.267$, a share of about 56%.
>
> They add to $0.48$ because all leaves are pure. For permutation importance, score the finished tree on held-out rows, shuffle one column, score again without refitting, subtract, and average over several shuffles.

> [!question] 2. Discrimination  
> Diagnose each report.  
> (a) Column P has high impurity importance and about zero held-out permutation importance.  
> (b) Columns Q and R each score about zero when shuffled alone, but shuffling both drops accuracy by 0.30.  
> (c) Column S dominates both scores, and accuracy is 0.99.

> [!check]- Answer & Why  
> (a) Likely a many-valued column that was used to memorize training rows. It does not help on new rows.
>
> (b) Masking. Q and R share information the model needs, and either one can cover for the other.
>
> (c) Not yet diagnosable. Audit it for leakage. A strong legitimate feature can produce the same scores, so the numbers alone cannot decide.

> [!question] 3. Novel transfer  
> A forest predicts whether a factory machine will fail within 24 hours. Rows are hourly readings, randomly split into training and validation. `machine_serial` has high importance on **both** scores. Explain how a serial number can matter on held-out rows, what you would change, and what you still could not conclude.

> [!check]- Answer & Why  
> A random split of rows puts readings from the same machine, often from neighbouring hours, on both sides. The serial number lets the forest look up which machines were failing in training. This is **group and temporal leakage**, so the held-out score is real for this split but misleading for the intended use.
>
> Decide what deployment means. For unseen machines, split by machine. For future hours of known machines, split by time, leaving a 24-hour gap so that training labels do not reach into the validation period. Then recompute accuracy and importance.
>
> Even a clean result would not show that the serial number causes failure. It may stand in for age, location or workload.

> [!question] 4. Spiral link: normal equations (ch02.it02)  
> A linear regression has $\hat y = w_0 + w_1x + w_2x$, with the same column $x$ twice. What happens when you solve the normal equations, and how is this related to masking? What would an L2 penalty on $w_1, w_2$ do?

> [!check]- Answer & Why  
> The two columns are linearly dependent, so $X^\top X$ is not invertible and there is no unique solution. Only the sum $w_1 + w_2$ is determined. For example, $(3, 0)$, $(0, 3)$ and $(1.5, 1.5)$ give identical predictions.
>
> The cause is the same as in masking: the data cannot say which copy deserves the credit. An L2 penalty picks the equal split, because it gives the smallest $w_1^2 + w_2^2$ for a fixed sum. That is a preference added by the penalty, not a fact discovered about the columns.

### Retention Anchors

**Primitives**

- **Impurity-based importance:** training-row impurity decreases, weighted by node size and summed per column.
- **Permutation importance:** original score minus shuffled score, with no refitting.
- **Correlated-feature masking:** shared information lets one column cover for another.

**Causal edges**

- More distinct values → more split opportunities → inflated impurity credit.
- Shuffling on training rows → memorization can look like skill.
- Duplicated information → divided or hidden credit → shuffle the group.
- Dominant feature → audit availability, origin and split.

**Refuted**

- ✗ "Important means causal." Importance is model reliance.
- ✗ "Impurity importance is fair to every column type."
- ✗ "Zero importance means useless."
- ✗ "Held-out permutation importance will expose leakage."
