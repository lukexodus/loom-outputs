## Bagging and Random Forests

### Advance Organizer

**Where you are.** You can grow a regression tree, and you have seen its weakness: change a few training rows and the tree can change a lot. This unit turns that weakness into a method: grow many different trees and average them.

**Three refreshers**

- **Expectation, variance, covariance:** $E[T]$ is the long-run average of a random quantity $T$, $\text{Var}(T)$ is its average squared distance from that average, and $\text{Cov}(T_1,T_2)=E[(T_1-E[T_1])(T_2-E[T_2])]$ measures whether two quantities stray together.
- **Honest comparison:** a score computed from finite data is a noisy estimate, so small differences between models may be luck.
- **Regression trees:** each split is chosen to minimize squared error, each leaf predicts the mean of its training rows, and deep trees have high variance.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| Ensemble | Several models whose outputs are combined into one prediction |
| Base learner | The kind of model being copied (here, a tree) |
| Stump | A tree with exactly one split |
| Bootstrap sample | $n$ rows drawn **with replacement** from your $n$ rows, so some repeat and some are missing |

> [!question] Entry Prediction  
> A single fully grown tree has test error 3.0. The noise in the data alone accounts for 1.0. You grow $B$ trees, each on its own bootstrap sample, and average them. As $B$ goes from 1 to 10 to 100 to 10,000, what do you expect?
>
> - **A.** Error keeps falling until it reaches the noise level, 1.0.
> - **B.** Error falls, then levels off at some value that more trees cannot beat.
> - **C.** Error falls, then rises again because too many trees overfit.

> [!check]- Answer & Why  
> **B.** Averaging cancels the part of each tree's error that differs from tree to tree. All the trees learned from the same original rows, so part of their error is shared, and averaging cannot cancel a shared part. Adding trees does not make any individual tree more complex, so there is no mechanism for C.

### Concrete-to-Abstract Model

#### A case you can compute by hand

| Row | A | B | C | D |
| --- | --- | --- | --- | --- |
| $x$ | 1 | 2 | 5 | 6 |
| $y$ | 2 | 3 | 8 | 9 |

Fit a stump to three bootstrap samples, then predict at $x=3.2$. A row goes left if $x \le t$, where $t$ is the split threshold.

| Tree | Rows drawn | Best $t$ | Left leaf | Right leaf | Prediction at 3.2 |
| --- | --- | --- | --- | --- | --- |
| 1 | A, A, C, D | 3 | 2 | 8.5 | **8.5** |
| 2 | A, B, B, D | 4 | 8/3 | 9 | **8/3** |
| 3 | B, C, C, D | 3.5 | 3 | 25/3 | **3** |

The three answers range from 2.67 to 8.5, only because different rows were drawn. Their average is

$$
\frac{8.5 + 8/3 + 3}{3} \approx 4.72
$$

We do not know the true value at 3.2, so this does not show that 4.72 is correct. It shows that the average depends less on the luck of any one draw.

This procedure is **bootstrap aggregation**, shortened to **bagging**:

$$
\hat f_{\text{bag}}(x)=\frac{1}{B}\sum_{b=1}^{B}\hat f_b(x)
$$

Here $\hat f_b$ is the tree fitted to bootstrap sample $b$. For classification, you either take a majority vote or average the class fractions found in the leaves.

#### The structure

```mermaid
flowchart LR
    D["Training data: n rows"] --> S1["Bootstrap sample 1"]
    D --> S2["Bootstrap sample 2"]
    D --> SB["Bootstrap sample B"]
    S1 --> T1["Deep tree 1"]
    S2 --> T2["Deep tree 2"]
    SB --> TB["Deep tree B"]
    T1 --> A["Average the predictions at x"]
    T2 --> A
    TB --> A
    T1 -. "predicts only rows it never drew" .-> O["Out-of-bag score"]
    T2 -.-> O
    TB -.-> O
```

#### Why the average is steadier, and where it stops

Fix one query point $x$. Let $T_b$ be tree $b$'s prediction there. It is random, because it depends on which training set you collected and which rows the bootstrap drew.

All trees are built by the same random recipe, so assume each has variance $\sigma^2$ and every pair has correlation $\rho$. That gives $\text{Cov}(T_b,T_c)=\rho\sigma^2$.

The variance of a sum is the total of every cell in the table of covariances. For $B=3$:

|  | $T_1$ | $T_2$ | $T_3$ |
| --- | --- | --- | --- |
| $T_1$ | $\sigma^2$ | $\rho\sigma^2$ | $\rho\sigma^2$ |
| $T_2$ | $\rho\sigma^2$ | $\sigma^2$ | $\rho\sigma^2$ |
| $T_3$ | $\rho\sigma^2$ | $\rho\sigma^2$ | $\sigma^2$ |

For general $B$ there are $B$ diagonal cells and $B(B-1)$ other cells. Dividing by $B$ to form an average divides the variance by $B^2$:

$$
\text{Var}\Big(\tfrac1B\sum_b T_b\Big)=\frac{B\sigma^2+B(B-1)\rho\sigma^2}{B^2}=\frac{\sigma^2}{B}+\frac{(B-1)\rho\sigma^2}{B}
$$

Regrouping gives the **variance of a correlated average**:

$$
\boxed{\text{Var}=\rho\sigma^2+\frac{(1-\rho)\,\sigma^2}{B}}
$$

With $\sigma^2=10$:

| $\rho$ | $B=1$ | $B=10$ | $B=100$ | $B\to\infty$ |
| --- | --- | --- | --- | --- |
| 0 | 10 | 1 | 0.1 | 0 |
| 0.5 | 10 | 5.5 | 5.05 | **5** |
| 1 | 10 | 10 | 10 | 10 |

**A picture of $\rho$.** Write each tree as $T_b = S + P_b$: a shared part $S$ (from which data you happened to collect) plus a private part $P_b$ (from that tree's own random draws), all independent. Averaging keeps $S$ whole and shrinks only the average of the $P_b$. So $\rho\sigma^2$ is the variance of the shared part.

Note that $\rho$ compares two trees **at the same $x$ across repeated training sets**. It is not a correlation across the rows of your dataset.

#### Bias does not move

By linearity of expectation,

$$
E\Big[\tfrac1B\sum_b T_b\Big]=E[T_1]
$$

The average of $B$ trees has exactly the bias of **one** randomized tree. So the expected squared error at $x$, with noise variance $\sigma_\varepsilon^2$ and true function $f$, is

$$
\underbrace{\sigma_\varepsilon^2}_{\text{noise}}+\underbrace{(E[T_1]-f(x))^2}_{\text{bias}^2}+\underbrace{\rho\sigma^2+\frac{(1-\rho)\sigma^2}{B}}_{\text{variance}}
$$

Only the last fraction contains $B$. This is why we bag **deep** trees: they start with low bias and high variance, and averaging works on the variance.

#### Random feature subsets: lowering the floor

Suppose one feature is much stronger than the others. Nearly every bagged tree will split on it first, so the trees resemble each other and $\rho$ stays high.

A **random forest** adds one rule: at **every split**, draw $m$ of the $p$ features at random and search only those. With $p=10$ and $m=3$, the strong feature is available at any given split with probability $3/10$. Trees are forced to take different routes.

The price is that each tree is restricted, which can raise both its $\sigma^2$ and its bias. Forests help when the drop in $\rho\sigma^2$ outweighs that price. Common starting points are $m\approx\sqrt p$ for classification and $m\approx p/3$ for regression, but treat $m$ as a hyperparameter.

#### Out-of-bag: a free set of unseen rows

One draw misses row $i$ with probability $1-1/n$. All $n$ independent draws miss it with probability

$$
\left(1-\tfrac1n\right)^n \to e^{-1}\approx 0.368
$$

So each tree never sees about 37% of the rows. The **out-of-bag (OOB) estimate** predicts each row using **only the trees that did not draw it**, then scores those predictions.

### Worked -> Faded Practice + Misconception Repair

#### Worked: OOB by hand

Use the three stumps above.

| Row | Which trees missed it? | OOB prediction | Squared error |
| --- | --- | --- | --- |
| A ($x=1,\ y=2$) | Only tree 3 | $x\le3.5$, so 3 | $(2-3)^2=1$ |
| B ($x=2,\ y=3$) | Only tree 1 | $x\le3$, so 2 | $(3-2)^2=1$ |

**Why not use all three trees for row A?** Trees 1 and 2 trained on row A. Their leaves were built partly from its answer, so scoring them on it would reward memory.

> [!question] Faded step: finish the OOB score  
> Compute the OOB squared error for C $(5, 8)$ and for D $(6, 9)$, then the OOB mean squared error.

> [!check]- Answer & Why  
> **C** was missed only by tree 2. Since $5>4$, it predicts 9, so the error is $(8-9)^2=1$.
>
> **D** was drawn by all three trees, so it has **no OOB prediction** and is left out of the score. With many trees this becomes very unlikely.
>
> **OOB MSE** $=(1+1+1)/3=1.0$.
>
> Averaging all three trees on all four rows gives a training MSE of about 0.26. That is much lower because each row is partly scored by trees that already saw its answer.

#### Worked: the forest in code

No library models are used. Save this as `forest.py`.

```python
import numpy as np

class Tree:
    def __init__(self, max_depth=None, min_leaf=1, m=None, rng=None):
        self.max_depth, self.min_leaf, self.m = max_depth, min_leaf, m
        self.rng = rng if rng is not None else np.random.default_rng(0)

    def fit(self, X, y):
        self.root = self._grow(X, y, 0)
        return self

    def _grow(self, X, y, depth):
        leaf = float(y.mean())
        if depth == self.max_depth or np.all(y == y[0]):
            return leaf
        p = X.shape[1]
        m = p if self.m is None else self.m
        best = None
        for j in self.rng.choice(p, size=m, replace=False):   # fresh subset at EVERY split
            v = np.unique(X[:, j])
            for t in (v[:-1] + v[1:]) / 2:
                left = X[:, j] <= t
                if min(left.sum(), (~left).sum()) < self.min_leaf:
                    continue
                sse = sum(((s - s.mean()) ** 2).sum() for s in (y[left], y[~left]))
                if best is None or sse < best[0]:
                    best = (sse, j, t, left)
        if best is None:
            return leaf
        _, j, t, left = best
        return (j, t, self._grow(X[left], y[left], depth + 1),
                      self._grow(X[~left], y[~left], depth + 1))

    def _one(self, row):
        node = self.root
        while isinstance(node, tuple):
            j, t, lo, hi = node
            node = lo if row[j] <= t else hi
        return node

    def predict(self, X):
        return np.array([self._one(row) for row in X], dtype=float)

class Forest:
    def __init__(self, B=100, m=None, max_depth=None, min_leaf=1, seed=0):
        self.B, self.m, self.max_depth = B, m, max_depth
        self.min_leaf, self.seed = min_leaf, seed

    def fit(self, X, y):
        rng = np.random.default_rng(self.seed)
        n = len(y)
        total, count = np.zeros(n), np.zeros(n)
        self.trees = []
        for _ in range(self.B):
            idx = rng.integers(0, n, size=n)      # bootstrap: n draws with replacement
            tree = Tree(self.max_depth, self.min_leaf, self.m, rng).fit(X[idx], y[idx])
            out = np.ones(n, dtype=bool)
            out[idx] = False                      # True = row this tree never saw
            total[out] += tree.predict(X[out])
            count[out] += 1
            self.trees.append(tree)
        seen = count > 0
        self.oob_count_ = count
        self.oob_mse_ = float(np.mean((y[seen] - total[seen] / count[seen]) ** 2))
        return self

    def predict(self, X):
        return np.mean([t.predict(X) for t in self.trees], axis=0)
```

Check the code against the hand trace before trusting it:

```python
from forest import *

X = np.array([[1.], [2.], [5.], [6.]]); y = np.array([2., 3., 8., 9.])
q = np.array([[3.2]])
for idx, want in [([0,0,2,3], 8.5), ([0,1,1,3], 8/3), ([1,2,2,3], 3.0)]:
    assert np.isclose(Tree(max_depth=1).fit(X[idx], y[idx]).predict(q)[0], want)
```

#### Run it

The data have 6 features, one of them dominant, plus noise of variance 1.

```python
def make(n, seed):
    r = np.random.default_rng(seed)
    X = r.random((n, 6))
    y = 6*X[:,0] + 2*X[:,1:4].sum(1) + r.normal(0, 1, n)
    return X, y

Xtr, ytr = make(150, 1); Xte, yte = make(2000, 2)
mse = lambda pred: float(np.mean((yte - pred) ** 2))

print("single tree", mse(Tree().fit(Xtr, ytr).predict(Xte)))
for name, kw in [("bagged", {}), ("forest m=2", {"m": 2}), ("stumps", {"max_depth": 1})]:
    for B in (1, 10, 100):
        f = Forest(B=B, seed=0, **kw).fit(Xtr, ytr)
        print(name, B, mse(f.predict(Xte)), f.oob_mse_)
```

A single tree on all rows scores **3.00** on the test set. The ensembles score:

| Model | Test, $B=1$ | Test, $B=10$ | Test, $B=100$ | OOB, $B=100$ |
| --- | --- | --- | --- | --- |
| Bagged deep trees ($m=6$) | 2.25 | 1.65 | 1.51 | 1.61 |
| Random forest ($m=2$) | 3.58 | 1.77 | 1.56 | 1.54 |
| Bagged stumps | 2.94 | 2.73 | 2.61 | 2.34 |

Each $B=1$ score is a single random draw, so read little into it. Notice that $m=2$ did **not** beat plain bagging here. Random feature subsets are a trade, not a guaranteed gain.

#### Measure the trade instead of guessing

Because this data is simulated, we can collect 200 fresh training sets and measure $\sigma^2$, $\rho$ and bias directly. This run takes several minutes.

```python
def measure(m, reps=200, B=10):
    Q = make(200, 999)[0]                              # fixed query points
    P = np.empty((reps, B, len(Q)))
    for r in range(reps):
        X, y = make(150, 1000 + r)                     # a fresh training set
        f = Forest(B=B, m=m, seed=r).fit(X, y)
        P[r] = [t.predict(Q) for t in f.trees]
    D = P - P.mean(axis=(0, 1))
    var = (D ** 2).mean()
    cov = (D.sum(1) ** 2 - (D ** 2).sum(1)).mean() / (B * (B - 1))  # pairs of different trees
    truth = 6*Q[:,0] + 2*Q[:,1:4].sum(1)
    bias2 = ((P.mean(axis=(0, 1)) - truth) ** 2).mean()
    print(m, var, cov / var, cov, bias2)

for m in (6, 4, 2):
    measure(m)
```

| $m$ | $\sigma^2$ | $\rho$ | Floor $\rho\sigma^2$ | Bias² | Bias² + floor |
| --- | --- | --- | --- | --- | --- |
| 6 | 1.84 | 0.139 | 0.26 | 0.16 | 0.42 |
| 4 | 2.01 | 0.108 | 0.22 | 0.17 | **0.39** |
| 2 | 2.71 | 0.059 | 0.16 | 0.29 | 0.45 |

As $m$ shrinks, $\rho$ and the floor fall, while $\sigma^2$ and bias rise. The middle setting wins here for large $B$, though only narrowly, and another dataset could favor a different $m$.

#### Misconception 1: "Adding more trees overfits, like adding depth"

**Why it is tempting:** both make the model bigger.

**Why it is wrong:** depth changes what each tree can memorize. $B$ only changes how many draws of the same recipe you average. Bias stays fixed, and the variance formula never increases with $B$, since trees built independently from the same data have $\rho\ge0$.

**Boundaries:** a measured test curve can still wiggle upward slightly by chance. A forest can also still overfit, because averaging more trees converges to a fixed predictor whose floor and bias may be poor. Control those with $m$ and leaf size. More trees mainly cost time and memory.

#### Misconception 2: "Bagging rescues an underfitting learner"

**Counterexample.** Take four equally likely points where $y=1$ if exactly one of $x_1,x_2$ is 1, and $y=0$ otherwise (this pattern is called XOR).

Each stump looks at only one feature. So any average of stumps has the form $g(x_1)+h(x_2)$, and every such function satisfies

$$
F(0,0)+F(1,1)=F(0,1)+F(1,0)
$$

since both sides add up to $g(0)+g(1)+h(0)+h(1)$. XOR needs $0+0=1+1$, which is false. **No number of bagged stumps can fit it.** The best they can do is predict 0.5 everywhere, with MSE 0.25, although a single depth-2 tree can represent XOR exactly.

The table above shows the same thing in practice: 100 stumps (2.61) remain far behind 100 deep trees (1.51). Bagging can smooth a weak learner and change its error somewhat, but it is not a cure for high bias.

#### When OOB misleads: grouped rows

Here are 30 patients with 10 rows each. The features identify the patient but say nothing about the patient's outcome level.

```python
from forest import *

def patients(n_pat, seed, rows=10):
    r = np.random.default_rng(seed)
    who = np.repeat(np.arange(n_pat), rows)
    body = r.random((n_pat, 3))                 # stable per-patient measurements
    effect = r.normal(0, 2, n_pat)              # unrelated to those measurements
    X = body[who] + r.normal(0, .01, (len(who), 3))
    y = effect[who] + r.normal(0, .5, len(who))
    return X, y, who

X, y, who = patients(30, 0)
Xn, yn, _ = patients(300, 1)                    # new patients
f = Forest(B=100).fit(X, y)
print(f.oob_mse_, np.mean((f.predict(Xn) - yn) ** 2))
```

Row-level OOB reports **0.51**. On new patients the error is **6.16**.

The cause is that a row can be out-of-bag while its nine siblings are in-bag. For that row, the chance that the sample also missed all nine is about $e^{-9}\approx0.0001$. The tree has almost always met this patient.

> [!question] Faded step: make the bootstrap respect patients  
> Fill in the two blanks so that whole patients are drawn or left out.
>
> 
>
```python
rng = np.random.default_rng(0)
ids = np.unique(who)
total, count = np.zeros(len(y)), np.zeros(len(y))
for b in range(100):
    drawn = rng.choice(ids, size=len(ids), replace=True)
    idx = ________    # all rows of each drawn patient, repeats included
    out = ________    # rows of patients never drawn
    tree = Tree(rng=rng).fit(X[idx], y[idx])
    total[out] += tree.predict(X[out]); count[out] += 1
s = count > 0
print(np.mean((y[s] - total[s] / count[s]) ** 2))
```

> [!check]- Answer & Why
>
> 
>
```python
idx = np.concatenate([np.flatnonzero(who == g) for g in drawn])
out = ~np.isin(who, drawn)
```
>
> The score becomes **4.89**, in the same region as the new-patient error of 6.16 and far from the misleading 0.51. It will not match exactly, since 30 patients give a noisy estimate.
>
> The `concatenate` keeps a twice-drawn patient twice, which preserves sampling with replacement. The `isin` removes every row of a drawn patient from scoring. The unit you resample must be the unit that is new at deployment.

**Time-ordered data fails in a similar way.** A bootstrap sample mixes past and future, so a tree can use next week's rows to "predict" today. Use time-ordered splits instead.

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Explain and transfer: air sensors  
> You average 25 sensors reading the same air. Each reading's error has variance 4, and every pair of errors has correlation 0.25.
>
> (a) Derive or recall the variance of the average and compute it.  
> (b) Is buying 75 more sensors worthwhile? Explain causally.  
> (c) All sensors also read 3 units high. What does averaging do about that?

> [!check]- Answer & Why  
> **(a)** $\rho\sigma^2+(1-\rho)\sigma^2/B = 1 + 3/25 = 1.12$.
>
> **(b)** With 100 sensors it is $1+3/100=1.03$, a gain of only 0.09. The private errors have nearly cancelled already. What remains is error the sensors share, so a different kind of sensor or a fix for the common cause would help more. This is the same reason forests use random feature subsets.
>
> **(c)** Nothing. The average of readings that are each 3 high is still 3 high. The expected squared error is $3^2+1.12=10.12$. You need calibration, which means correcting the offset against a trusted reference.

> [!question] 2. Diagnose a new case  
> A team predicts daily electricity demand. They pick the 10 of 200 features most correlated with demand using **all** rows, then fit a random forest and report an excellent OOB error. Next-month forecasts are much worse. Name two distinct leaks and design an honest evaluation.

> [!check]- Answer & Why  
> **Temporal leakage:** the trees scoring an out-of-bag day were trained on neighboring and later days, which is information a real forecast would not have.
>
> **Preprocessing contamination:** feature selection used the demand values of the rows later treated as out-of-bag. OOB withholds rows only from tree fitting, not from earlier steps.
>
> **Honest design:** use time-ordered splits that train on the past and predict a following month. Redo feature selection inside each training window, confirm every feature is available at forecast time, tune $m$ and leaf size on those splits, and score a final untouched period once. Compare against a simple baseline, with an uncertainty estimate.

> [!question] 3. Build it unaided  
> Using only your `Tree` class and NumPy, write `oob_error_rate(X, y, B, m, seed)` for 0/1 labels with majority voting. Then state one test that would expose a leak in your function.

> [!check]- Answer & Why
>
> 
>
```python
def oob_error_rate(X, y, B=50, m=None, seed=0):
    rng = np.random.default_rng(seed)
    n = len(y)
    votes, count = np.zeros(n), np.zeros(n)
    for _ in range(B):
        idx = rng.integers(0, n, size=n)
        out = ~np.isin(np.arange(n), idx)
        tree = Tree(m=m, rng=rng).fit(X[idx], y[idx])
        votes[out] += tree.predict(X[out]) > 0.5     # one vote per tree
        count[out] += 1
    seen = count > 0
    return np.mean((votes[seen] / count[seen] > 0.5) != y[seen])
```
>
> A squared-error tree works here because, for 0/1 labels, a group with fraction $q$ of ones has squared error $nq(1-q)$. That is proportional to $n$ times its Gini impurity, $2q(1-q)$, so both criteria rank splits the same way.
>
> **Leak test:** shuffle `y`. There is then nothing to learn, so with balanced classes the error should be near 0.5. An error far below 0.5 means answers are leaking. On a 200-row test problem with `m=2`, this function gave 0.09 with real labels and 0.40 to 0.53 across five shuffles.

### Retention Anchors

**Core primitives**

- **Bagging:** fit on bootstrap samples, then average or vote.
- **Correlated average:** $\text{Var}=\rho\sigma^2+(1-\rho)\sigma^2/B$.
- **Random forest:** bagged trees with a fresh random subset of $m$ features at every split.
- **OOB:** score each row using only the trees that never drew it.

**Causal edges**

- More trees → the private part of the variance shrinks → error levels off at a floor.
- Smaller $m$ → usually lower $\rho$, but possibly higher $\sigma^2$ and bias.
- Same expected prediction for every $B$ → more trees never changes bias.

**Boundary conditions**

- The formula assumes numeric predictions with equal variances and equal pairwise correlations, at a fixed $x$.
- Bagging pays off mainly for unstable, low-bias learners such as deep trees.
- OOB is optimistic for grouped or time-ordered data, and when earlier preprocessing saw all the labels.
- Choosing many settings by their OOB score makes the winning score optimistic. Keep a final test set.
- With few trees, OOB is noisy. Each row is scored by only about 37% of the forest, so it can read pessimistic on independent rows.

**Next:** boosting builds trees one after another instead of independently, which gives a way to reduce the bias that averaging leaves in place.
