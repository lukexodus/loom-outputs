## Building the Harness: Pipelines and Splitters

### Advance Organizer

**Goal.** You will build, in plain NumPy, an evaluation harness in which every number learned from data comes from training rows only. A **harness** is the code that splits the rows, fits, predicts and scores.

**What you already have**

- **Your own `fit` and `predict`** (ch00.it02): an object stores what it learned in `fit` and reuses it in `predict`.
- **Cross-validation** (ch04.it02): cut the rows into $k$ parts called **folds**, let each fold be the validation set once, and average the $k$ scores.
- **A taxonomy of leakage** (ch06.it03): information a real prediction would not have can enter through the target, preprocessing, related rows (groups) or time.

**Four new ideas:** the fit/transform/predict contract, fold-local preprocessing, stratified, group and time-ordered splits, and the shuffled-label leak test.

**When to use this procedure.** Use it whenever you report a score meant to describe unseen data, especially if any step before the model computes something from the data. Such a computed, reused number is a **learned statistic**: a mean, a median, a list of chosen columns.

> [!question] Entry Prediction  
> You have 60 rows and 2000 columns of pure random noise. The labels are 30 zeros and 30 ones, assigned at random. You keep the 20 columns most correlated with the labels, using all 60 rows, and then run 5-fold cross-validation on a simple classifier.
>
> What accuracy do you expect: about 0.50, 0.65 or 0.90? Write down your reason.

> [!check]- Answer & Why  
> **About 0.90.** The run below gives 0.92, although there is nothing to learn.
>
> With 2000 noise columns and only 60 rows, some columns line up with the labels by luck. Choosing them with all rows means the validation labels helped choose them. Cross-validating only the classifier cannot undo that.

### Conceptual Why + Worked Example

#### Step 1: Watch one leak by hand

A column has training values $[2, 4, 6]$ and one validation value, $20$. **Standardizing** means subtracting a mean and dividing by a standard deviation (std).

| Where mean and std come from | Mean | Std | Validation 20 becomes | Training 2 becomes |
| --- | --- | --- | --- | --- |
| Training rows only | $4$ | $\sqrt{8/3}\approx 1.63$ | $(20-4)/1.63\approx 9.80$ | $-1.22$ |
| All four rows (leaky) | $8$ | $\sqrt{50}\approx 7.07$ | $(20-8)/7.07\approx 1.70$ | $-0.85$ |

The validation row is very unusual compared with the training data. The leaky version hides this, because the row helped define what "usual" means. It also changed the training values, so the model itself was built differently.

#### Step 2: State the contract

| Method | What it may read | What it does | Changes stored state? |
| --- | --- | --- | --- |
| `fit(X, y)` | Training rows and their labels | Learns statistics | Yes |
| `transform(X)` | Any rows, no labels | Applies the stored statistics to the columns | No |
| `predict(X)` | Any rows, no labels | Returns guesses from the stored model | No |

A **transformer** has `fit` and `transform`. A **model** has `fit` and `predict`. A **pipeline** chains transformers and ends in a model, so the whole chain behaves like one model.

**Fold-local preprocessing** means that for every fold, the whole chain is fitted again on that fold's training rows.

```mermaid
flowchart TD
    A["All rows: X and y"] --> S["Splitter picks row numbers"]
    S --> TR["Training rows"]
    S --> VA["Validation rows"]
    TR -->|"fit every step"| ST["Stored state: means, stds, kept columns, class means"]
    VA --> P["transform, then predict"]
    ST -.->|"read only"| P
    P --> SC["Score"]
    VA -->|"validation labels used only here"| SC
```

#### Step 3: Write the parts

Save the next three blocks, in order, as `harness.py`.

```python
import numpy as np

class Standardizer:
    def fit(self, X, y=None):
        self.mean_ = X.mean(axis=0)              # one mean per column
        std = X.std(axis=0)
        self.std_ = np.where(std == 0, 1.0, std) # avoid dividing by zero
        return self                              # allows .fit(...).transform(...)
    def transform(self, X):
        return (X - self.mean_) / self.std_      # stored values, never X's own

class TopCorrelation:                            # keeps k columns
    def __init__(self, k):
        self.k = k
    def fit(self, X, y):
        Xc, yc = X - X.mean(axis=0), y - y.mean()
        bottom = np.sqrt((Xc**2).sum(axis=0) * (yc**2).sum())
        r = (Xc.T @ yc) / np.where(bottom == 0, 1.0, bottom)
        self.keep_ = np.argsort(np.abs(r))[-self.k:]  # positions of the k largest
        return self                              # uses y, so it can leak labels
    def transform(self, X):
        return X[:, self.keep_]

class NearestMean:                               # guess the class with the closer mean
    def fit(self, X, y):
        self.classes_ = np.unique(y)
        self.means_ = np.array([X[y == c].mean(axis=0) for c in self.classes_])
        return self
    def predict(self, X):
        d2 = ((X[:, None, :] - self.means_[None, :, :])**2).sum(axis=2)
        return self.classes_[d2.argmin(axis=1)]  # squared distances, by broadcasting

class OneNN:                                     # copy the label of the closest row
    def fit(self, X, y):
        self.X_, self.y_ = X.copy(), y.copy()
        return self
    def predict(self, X):
        d2 = ((X[:, None, :] - self.X_[None, :, :])**2).sum(axis=2)
        return self.y_[d2.argmin(axis=1)]
```

The pipeline and the cross-validation loop enforce the contract.

```python
class Pipeline:
    def __init__(self, transformers, model):
        self.transformers, self.model = transformers, model
    def fit(self, X, y):
        for t in self.transformers:
            X = t.fit(X, y).transform(X)   # learn, apply, pass to the next step
        self.model.fit(X, y)
        return self
    def predict(self, X):
        for t in self.transformers:
            X = t.transform(X)             # apply only: no fit here
        return self.model.predict(X)

def cross_validate(make_model, X, y, splits):
    scores = []
    for train, val in splits:
        assert len(np.intersect1d(train, val)) == 0   # no row on both sides
        model = make_model().fit(X[train], y[train])  # fresh object each fold
        scores.append(np.mean(model.predict(X[val]) == y[val]))
    return float(np.mean(scores))
```

`make_model` is a function that builds a new, unfitted object. This ensures nothing stored in one fold can carry into the next.

#### Step 4: Write the splitters

A **splitter** produces pairs of row numbers, `(train, val)`. Which one you need depends on how the rows are related and how the model will be used.

| Splitter | Rule | Use when |
| --- | --- | --- |
| **Stratified** k-fold | Each fold keeps about the same class mix | Rows are unrelated, especially if a class is rare |
| **Group** k-fold | All rows of one group stay on the same side | Deployment means new patients, users or machines |
| **Time-ordered** | Train on the past, validate on what comes next | Deployment means predicting the future |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 530 260" width="100%" font-family="sans-serif" font-size="13">  
<title>Three splitters on 12 rows (svg_diagram)</title>  
<rect x="0" y="0" width="530" height="260" fill="`#ffffff`" />  
<text x="10" y="20" fill="`#111827`" font-weight="bold">Three splitters on 12 rows (svg_diagram)</text>  
<text x="10" y="50" fill="`#111827`">Stratified, 1 fold</text>  
<g fill="`#bfdbfe`"><rect x="130" y="34" width="62" height="24" /><rect x="226" y="34" width="62" height="24" /><rect x="322" y="34" width="94" height="24" /><rect x="450" y="34" width="62" height="24" /></g>  
<g fill="`#f59e0b`"><rect x="194" y="34" width="30" height="24" /><rect x="290" y="34" width="30" height="24" /><rect x="418" y="34" width="30" height="24" /></g>  
<g fill="`#111827`" text-anchor="middle"><text x="145" y="51">0</text><text x="177" y="51">0</text><text x="209" y="51">0</text><text x="241" y="51">0</text><text x="273" y="51">0</text><text x="305" y="51">0</text><text x="337" y="51">0</text><text x="369" y="51">0</text><text x="401" y="51">1</text><text x="433" y="51">1</text><text x="465" y="51">1</text><text x="497" y="51">1</text></g>  
<text x="10" y="95" fill="`#111827`">Group, 1 fold</text>  
<g fill="`#bfdbfe`"><rect x="130" y="79" width="94" height="24" /><rect x="322" y="79" width="190" height="24" /></g>  
<rect x="226" y="79" width="94" height="24" fill="`#f59e0b`" />  
<g fill="`#111827`" text-anchor="middle"><text x="145" y="96">A</text><text x="177" y="96">A</text><text x="209" y="96">A</text><text x="241" y="96">B</text><text x="273" y="96">B</text><text x="305" y="96">B</text><text x="337" y="96">C</text><text x="369" y="96">C</text><text x="401" y="96">C</text><text x="433" y="96">D</text><text x="465" y="96">D</text><text x="497" y="96">D</text></g>  
<text x="10" y="140" fill="`#111827`">Time, fold 1</text>  
<text x="10" y="170" fill="`#111827`">Time, fold 2</text>  
<text x="10" y="200" fill="`#111827`">Time, fold 3</text>  
<g fill="`#bfdbfe`"><rect x="130" y="124" width="94" height="24" /><rect x="130" y="154" width="190" height="24" /><rect x="130" y="184" width="286" height="24" /></g>  
<g fill="`#f59e0b`"><rect x="226" y="124" width="94" height="24" /><rect x="322" y="154" width="94" height="24" /><rect x="418" y="184" width="94" height="24" /></g>  
<g fill="`#e5e7eb`"><rect x="322" y="124" width="190" height="24" /><rect x="418" y="154" width="94" height="24" /></g>  
<text x="130" y="224" fill="`#111827`">earlier → later</text>  
<rect x="130" y="234" width="16" height="16" fill="`#bfdbfe`" /><text x="152" y="247" fill="`#111827`">train</text>  
<rect x="210" y="234" width="16" height="16" fill="`#f59e0b`" /><text x="232" y="247" fill="`#111827`">validation</text>  
<rect x="320" y="234" width="16" height="16" fill="`#e5e7eb`" /><text x="342" y="247" fill="`#111827`">not used in this fold</text>  
</svg>

```python
def stratified_kfold(y, k, rng):
    fold = np.empty(len(y), dtype=int)        # fold number of each row
    dealt = 0
    for c in np.unique(y):                    # one class at a time
        rows = rng.permutation(np.flatnonzero(y == c))  # its row numbers, shuffled
        fold[rows] = (dealt + np.arange(len(rows))) % k # deal like cards
        dealt += len(rows)                    # next class continues the deal
    for f in range(k):
        yield np.flatnonzero(fold != f), np.flatnonzero(fold == f)

def group_kfold(groups, k, rng):
    ids = rng.permutation(np.unique(groups))  # shuffle group IDs, not rows
    for held in np.array_split(ids, k):       # k nearly equal bundles of IDs
        is_val = np.isin(groups, held)        # True if the row's group is held out
        yield np.flatnonzero(~is_val), np.flatnonzero(is_val)

def time_splits(times, k):
    order = np.argsort(times, kind="stable")  # row numbers, earliest first
    blocks = np.array_split(order, k + 1)     # one extra block for the first training set
    for i in range(1, k + 1):
        yield np.concatenate(blocks[:i]), blocks[i]
```

`yield` hands back one split at a time to the loop that asked for it.

**Trace of the stratified splitter.** Take 8 rows of class 0 (rows 0–7), 4 rows of class 1 (rows 8–11) and $k=4$. Dealing gives every fold two 0s and one 1. With seed 0, the validation folds are `[2 5 9]`, `[0 4 10]`, `[1 3 8]` and `[6 7 11]`.

#### Step 5: Reproduce the inflated score, then repair it

```python
from harness import *

rng = np.random.default_rng(0)
X = rng.normal(size=(60, 2000))                  # pure noise
y = rng.permutation(np.repeat([0, 1], 30))       # labels unrelated to X

def leaky(X, y):
    Z = Standardizer().fit(X).transform(X)       # LEAK: all rows
    Z = TopCorrelation(20).fit(Z, y).transform(Z)  # LEAK: all rows AND all labels
    splits = stratified_kfold(y, 5, np.random.default_rng(1))
    return cross_validate(NearestMean, Z, y, splits)

def clean(X, y):
    make = lambda: Pipeline([Standardizer(), TopCorrelation(20)], NearestMean())
    splits = stratified_kfold(y, 5, np.random.default_rng(1))
    return cross_validate(make, X, y, splits)

print(leaky(X, y), clean(X, y))
```

(`lambda:` writes a small function in one line.)

| Result (NumPy 2.5.4) | Leaky | Clean |
| --- | --- | --- |
| This dataset | 0.92 | 0.50 |
| Average over 100 noise datasets (seeds 0–99) | 0.93 | 0.49 |
| Lowest to highest of those 100 | 0.87 to 0.98 | 0.32 to 0.68 |

**Why the repair works.** On this dataset, the 20 columns chosen from all rows have correlations with `y` between 0.33 and 0.47 in size. That looks like real signal. In the clean version, columns are chosen using 48 training rows. Their luck on those rows says nothing about the other 12, so the score falls to chance.

This refutes the belief that **selecting features before cross-validation is harmless**. It turned noise into 92% accuracy.

Notice the spread in the clean column. With 60 rows, a single honest score can land well above or below 0.50.

#### Step 6: Run the shuffled-label leak test

**Idea:** shuffle `y` to destroy any real link between rows and labels. Then rerun the *entire* procedure. A clean procedure should fall to chance. If it still scores well, labels are travelling into the predictions by some forbidden route.

```python
def shuffled_label_test(procedure, X, y, n=20):
    rng = np.random.default_rng(123)
    scores = [procedure(X, rng.permutation(y)) for _ in range(n)]  # raw X goes in
    return np.mean(scores), min(scores), max(scores)
```

| Procedure | Mean over 20 shuffles | Verdict |
| --- | --- | --- |
| `leaky` | 0.94 | Fails: labels reach the predictions |
| `clean` | 0.52 | No label leak detected by this test |

Use several shuffles, because individual clean scores here ranged from 0.37 to 0.77. Compare the mean with what a **baseline** that ignores `X` would get, which is 0.50 for these balanced classes.

The test also works on data with real signal. After adding a genuine class difference to 10 columns, `clean` scored 0.97 on the true labels and averaged 0.51 on shuffled ones.

### Faded Example

Fill in the four blanks before opening the key.

```python
def group_kfold(groups, k, rng):
    ids = rng.permutation(np.unique(groups))
    for held in np.array_split(ids, k):
        is_val = __________                     # (1)
        yield __________, np.flatnonzero(is_val)  # (2)

def time_splits(times, k):
    order = __________                          # (3)
    blocks = np.array_split(order, k + 1)
    for i in range(1, k + 1):
        yield __________, blocks[i]             # (4)
```

Then trace both by hand.

- **Trace A:** `groups = [7,7,7,3,3,9,9,9,5,5]`, and one fold holds out groups 3 and 5. List `train` and `val`.
- **Trace B:** `times = [30,10,50,20,60,40]` and `k = 2`. List both folds.

> [!question] Faded Production  
> Write blanks (1) to (4) and both traces. For each blank, say what would go wrong with a careless choice.

> [!check]- Answer & Why
>
> 1. `np.isin(groups, held)`. It marks **every** row of a held-out group. Picking only some of them would leave relatives of validation rows in training.
> 2. `np.flatnonzero(~is_val)`. `~` flips True and False, so training is exactly the rows not held out.
> 3. `np.argsort(times, kind="stable")`. The file's row order need not be time order. `"stable"` keeps tied times in their original order, which makes the result repeatable.
> 4. `np.concatenate(blocks[:i])`. Only blocks before block `i` are used. Joining all other blocks would train on the future.
>
> **Trace A:** `train = [0,1,2,5,6,7]`, `val = [3,4,8,9]`. These are row numbers, not group IDs.
>
> **Trace B:** sorted by time, the row numbers are `[1,3,0,5,2,4]`, giving blocks `[1,3]`, `[0,5]`, `[2,4]`.
>
> - Fold 1: train `[1,3]`, val `[0,5]`
> - Fold 2: train `[1,3,0,5]`, val `[2,4]`
>
> Using `[0,1]` as the first training set would be the usual slip. It follows file order instead of time order.

### Boundary Conditions & Failure Modes

#### A passed shuffle test can still hide a wrong split

**Time experiment.** There are 400 days in 40 stretches of 10 days, and each stretch has a random label, like a weather regime. The only feature is the day number. The model is `OneNN`.

**Group experiment.** There are 40 patients with 5 nearly identical rows each, and one random label per patient. The model is again `OneNN`.

| Experiment | Random stratified 5-fold | Correct splitter | Row-by-row shuffled labels, random split |
| --- | --- | --- | --- |
| Time | 0.97 | 0.50 (time-ordered, `k=4`) | 0.51 |
| Group | 1.00 | 0.55 (group, `k=5`) | 0.51 |

In both, the shuffle test "passes" while the reported score is badly inflated. Shuffling row by row destroys the very resemblance between neighbors that caused the leak.

This also refutes the belief that **random shuffling is right for time-ordered data**. With a random split, day 57 is predicted from day 56 or 58. At forecasting time, day 58 has not happened yet.

In the group experiment, shuffling labels *between patients*, while keeping each patient's rows equal, still scores 1.00 with the random split. That exposes the leak, but only because you already knew which grouping to preserve.

#### What the test can and cannot see

The test sees labels that travel from validation rows into predictions **through code run after the shuffle**.

| Problem | Caught by row-by-row shuffle? | What protects you |
| --- | --- | --- |
| Column selection using all labels, inside the procedure | Yes, in the demonstration above | Fit inside the fold |
| Scaling or median filling on all rows (uses no labels) | No | Fit inside the fold |
| Related rows split apart | No | Group splitter |
| Future rows in training | No | Time-ordered splitter |
| A column recorded after the outcome (target leakage) | No, shuffling breaks its link to the label | Check prediction-time availability |

#### The order trap

Suppose you select columns first, save them as `Z`, and test only the cross-validation on `Z`. The selection used the **real** labels, so shuffled labels have no relation to `Z`. In the noise experiment, the real score is 0.93, yet the shuffled mean is 0.50. This is a **false pass**. Always give the test the raw data and a procedure containing every step that reads `y`.

(The 0.93 differs slightly from the earlier 0.92 because this variant skips standardizing.)

#### Where the splitters break

- **Stratified:** a class with fewer than $k$ rows cannot appear in every validation fold.
- **Group:** you need at least $k$ groups. This simple version does not balance classes, so check the class counts in each fold.
- **Time-ordered:** rows with the same timestamp can land on both sides of a cut. Move the cut if that matters.
- **Delayed labels:** if an outcome is known only 7 days later, remove the last 7 days of each training set. Those labels would not yet exist when you predict.

### Exit Check (Unassisted Problem & Transfer)

#### Problem 1: Repair a diagnosis script

There are 50 patients with 4 visits each (200 rows) and one diagnosis per patient. Some measurements are missing (`NaN`). The model will be used on **new patients**.

```python
X = np.where(np.isnan(X), np.nanmedian(X, axis=0), X)    # line A
X = TopCorrelation(10).fit(X, y).transform(X)            # line B
score = cross_validate(NearestMean, X, y,
                       stratified_kfold(y, 5, rng))      # line C
```

> [!question] Unassisted Production
>
> 1. A column has training values `[3, NaN, 9, 6]` and validation values `[NaN, 100]`. What fills the blanks under a clean fit, and under line A?
> 2. Write a `MedianImputer` class that obeys the contract. (**Imputing** means filling in missing values.)
> 3. Rewrite lines A to C as a leak-free harness.
> 4. Someone runs the shuffled-label test on line C only, with `X` already processed by A and B. What is wrong with that?

> [!check]- Answer & Why  
> **1.** Clean: the median of $3, 9, 6$ is **6**. Line A: the median of $3, 9, 6, 100$ is **7.5**, so the validation value 100 has changed what training rows are filled with.
>
> **2.**
>
> 
>
```python
class MedianImputer:
    def fit(self, X, y=None):
        self.median_ = np.nanmedian(X, axis=0)  # ignores NaN; training rows only
        return self
    def transform(self, X):
        return np.where(np.isnan(X), self.median_, X)
```
>
> A column that is entirely missing in a training fold has no median, so you would need to drop it or define a rule.
>
> **3.** `groups` holds one patient ID per row.
>
> 
>
```python
make = lambda: Pipeline(
    [MedianImputer(), Standardizer(), TopCorrelation(10)], NearestMean())
score = cross_validate(make, X, y, group_kfold(groups, 5, rng))
```
>
> Imputing comes first because the later steps cannot handle `NaN`. Standardizing matters because nearest-mean uses distances, and large-scale columns would dominate them (ch03.it03). The group splitter matches the use on new patients.
>
> **4.** Line B already used the real labels, so the test can falsely pass. It must start from raw `X` and run imputing, selection, splitting and scoring on each shuffled `y`. Even then, a pass would not show that patients were kept apart.

#### Transfer: Late parcel deliveries

You predict whether a parcel will arrive late, using two years of records. One column is `driver_id`. A colleague replaces each ID with that driver's late rate, computed over the whole table, then runs random 5-fold and reports 0.91. Each driver has thousands of parcels. A row-by-row shuffled-label test of the whole script gives chance. The model will predict **next month's** parcels.

> [!question] Novel Case
>
> 1. Name the leaks.
> 2. Why might the shuffle test miss them?
> 3. Sketch `fit` and `transform` for this step, including a driver never seen in training.
> 4. Which splitter do you use?

> [!check]- Answer & Why  
> **1.** The late rate is a learned statistic computed from validation labels (preprocessing that leaks labels). It also includes parcels delivered after the one being predicted (temporal leakage).
>
> **2.** With thousands of parcels per driver, one row's own label barely moves its driver's average. After row-by-row shuffling, every driver's rate is close to the overall rate, so there is almost nothing to exploit. The future information in the real driver rates is destroyed by the shuffle.
>
> **3.**
>
> 
>
```python
class CategoryRate:
    def __init__(self, col):
        self.col = col
    def fit(self, X, y):
        ids = X[:, self.col]
        self.rate_ = {i: y[ids == i].mean() for i in np.unique(ids)}
        self.default_ = y.mean()            # for unseen drivers
        return self
    def transform(self, X):
        out = X.astype(float)               # a copy; the input is not altered
        out[:, self.col] = [self.rate_.get(i, self.default_) for i in X[:, self.col]]
        return out
```
>
> Within a training set, each row's own label still contributes to its driver's rate. The validation score stays clean because validation labels are never used. For drivers with very few rows, however, the model may lean too heavily on this column.
>
> **4.** Time-ordered, with validation blocks about one month long. `time_splits` makes equal-sized blocks by row count, so you would adapt it to cut on month boundaries. Leave a gap if late/on-time outcomes are recorded with a delay. A group split by driver would answer a different question: performance on new drivers.

### Retention Anchors

**Decision triggers**

| If you notice... | Then... |
| --- | --- |
| A step computes something from data | Make it a `fit`/`transform` class inside the pipeline |
| Several rows share a person, device or document, and new ones will arrive | Split by group |
| The model will predict the future | Split by time |
| A class is rare and rows are unrelated | Stratify |
| A score looks surprisingly good | Run the shuffled-label test **and** check groups, time and column availability |

**Invariants**

- `fit` sees training rows only. `transform` and `predict` never update stored state.
- Every fold starts with fresh, unfitted objects.
- The splitter imitates how the model will meet new data.
- A failed shuffle test signals a problem. A passed one rules out only some label leaks.

**Error traps**

- "I only selected columns first." That gave 0.92 on noise.
- "Shuffling is always fair." It gave 0.97 where forecasting gave 0.50.
- "The shuffle test passed, so there is no leak." It passed with a score of 1.00 from a group leak.
- Testing data that was already processed with the real labels.
