## Growing a Classification Tree by Recursion

### Advance Organizer

**Goal.** Build a complete classification tree by hand and in code, then forecast how its training and test errors change as it grows deeper.

**What you need from earlier**

- **Fit and predict:** `fit` learns from data and stores what it learned on the object, and `predict` only reads that stored state.
- **Training and test error:** training error is measured on rows the model learned from, while test error on unseen rows estimates how well it generalizes.
- **Choosing a split:** try each axis-aligned question "is feature $j \le t$?" and keep the one with the largest impurity decrease.

For two classes with fractions $p_0$ and $p_1$, Gini impurity is $G = 1 - p_0^2 - p_1^2$. A split's score is the size-weighted impurity of its two groups, and **lower is better**:

$$
\text{score} = \frac{n_L}{n}G_L + \frac{n_R}{n}G_R
$$

**When this procedure applies.** You have labelled rows, numeric features, and want to predict a class by asking a sequence of yes/no questions.

**Words used below.** A **node** is a group of rows at one point in the tree. The **root** is the first node, holding all rows. A split gives a node two **children**. A node that asks no further question is a **leaf**. A node's **depth** is the number of questions asked to reach it, so the root has depth 0.

> [!question] Entry Prediction  
> Eight students, with $x_0$ = hours studied, $x_1$ = hours slept, and $y$ = 1 for pass, 0 for fail:
>
| Row | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x_0$ | 1 | 2 | 3 | 8 | 5 | 6 | 7 | 9 |
| $x_1$ | 6 | 8 | 5 | 3 | 7 | 7 | 6 | 9 |
| $y$ | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |
>
> Commit to an answer for each:
>
> 1. Can a tree get all eight rows right?
> 2. Would that tree beat a tree limited to depth 2 on **new** students?
> 3. Will every path through the tree ask the same number of questions?

> [!check]- Answer & Why
>
> 1. **Yes.** It keeps splitting until F, an odd fail among passing students, has its own leaf.
> 2. **Not here.** On the fresh rows used below, the full tree makes 3 mistakes in 8 and the depth-2 tree makes 1. The extra questions were built around one unusual row.
> 3. **No.** The paths ask between 1 and 4 questions. Each node decides for itself whether to continue.

### Conceptual Why + Worked Example

#### The one new idea: solve the same problem on smaller groups

After the first split you have two smaller tables of rows. Each poses the original question again: "what is the best way to separate *these* rows?" So the same function can answer it by calling itself.

**Recursion** means a function calls itself on a smaller input. A **base case** is a condition where it returns an answer without calling itself. Without base cases, the calls would never end.

For a tree, each call does this:

```mermaid
flowchart TD
    S["grow(rows, depth)"] --> B{"Base case?<br/>pure, depth limit reached,<br/>or no allowed split helps"}
    B -- yes --> L["Return a leaf<br/>holding the majority label"]
    B -- no --> P["Pick the best split"]
    P --> Lc["grow(left rows, depth + 1)"]
    P --> Rc["grow(right rows, depth + 1)"]
```

**Leaf prediction** is the label a leaf gives to any row that lands in it: the most common training label there. This choice makes the fewest training mistakes. If a leaf has $n$ rows and $n_c$ of them have class $c$, predicting $c$ makes $n - n_c$ mistakes, which is smallest when $n_c$ is largest. For exact ties, this unit picks the smaller label (0).

#### Trace on the eight rows

Thresholds are midpoints between neighbouring values of a feature.

**Call 1: root, depth 0, rows A–H (5 fail, 3 pass).** $G = 1 - (5/8)^2 - (3/8)^2 = 0.469$.

The best question is $x_0 \le 4$. The left group is A, B, C (all fail, $G=0$). The right group is D–H (2 fail, 3 pass, $G=0.48$). The score is $\frac{5}{8}(0.48) = 0.300$. Every other candidate scores 0.357 or worse.

**Call 2: left child, depth 1, rows A, B, C.** All fail. This is a base case (**pure**: only one label), so return leaf **0**. *Why stop:* no question can reduce an impurity that is already zero.

**Call 3: right child, depth 1, rows D–H.** Mixed, so split again. The best question is $x_1 \le 4.5$, with score $\frac{4}{5}(0.375) = 0.300$. It separates D (little sleep, failed). D becomes leaf **0** at depth 2.

**Call 4: depth 2, rows E, F, G, H (1 fail, 3 pass).** The best question is $x_0 \le 6.5$, with score $\frac{2}{4}(0.5) = 0.250$. Rows G and H become leaf **1** at depth 3.

**Call 5: depth 3, rows E, F (1 fail, 1 pass).** $x_1$ is 7 for both, so only $x_0$ can separate them. Asking $x_0 \le 5.5$ gives leaf **1** (E) and leaf **0** (F) at depth 4.

```mermaid
flowchart TD
    R{"x0 ≤ 4 ?<br/>A to H"}
    R -- yes --> L1["predict 0<br/>A B C, depth 1"]
    R -- no --> N1{"x1 ≤ 4.5 ?<br/>D to H"}
    N1 -- yes --> L2["predict 0<br/>D, depth 2"]
    N1 -- no --> N2{"x0 ≤ 6.5 ?<br/>E F G H"}
    N2 -- no --> L3["predict 1<br/>G H, depth 3"]
    N2 -- yes --> N3{"x0 ≤ 5.5 ?<br/>E F"}
    N3 -- yes --> L4["predict 1<br/>E, depth 4"]
    N3 -- no --> L5["predict 0<br/>F, depth 4"]
```

This refutes a common belief: **branches do not need equal depth.** The left branch finished after one question because its rows were already pure.

#### Why the recursion always ends

Every accepted split puts at least one row on each side. So each child has **fewer rows** than its parent. A group cannot shrink forever: at worst it reaches one row, which is pure. Every chain of calls therefore reaches a base case.

#### Code: `fit` builds the tree, `predict` walks it

```python
def gini(y):
    n = len(y)
    return 1.0 - sum((y.count(c) / n) ** 2 for c in sorted(set(y)))

def majority(y):
    # max keeps the first winner, so a tie gives the smaller label
    return max(sorted(set(y)), key=y.count)

def best_split(X, y, min_leaf):
    n = len(y)
    best, best_score = None, gini(y)          # a split must beat the parent
    for j in range(len(X[0])):                # feature 0 first
        values = sorted(set(row[j] for row in X))
        for lo, hi in zip(values, values[1:]):
            t = (lo + hi) / 2
            left = [i for i in range(n) if X[i][j] <= t]
            right = [i for i in range(n) if X[i][j] > t]
            if len(left) < min_leaf or len(right) < min_leaf:
                continue                      # leaf-size limit
            score = (len(left) * gini([y[i] for i in left])
                     + len(right) * gini([y[i] for i in right])) / n
            if score < best_score - 1e-12:    # ties keep the earlier split
                best, best_score = (j, t, left, right), score
    return best

class TreeClassifier:
    def __init__(self, max_depth=None, min_samples_leaf=1):
        self.max_depth = max_depth
        self.min_samples_leaf = min_samples_leaf

    def fit(self, X, y):
        self.root_ = self._grow(X, y, depth=0)
        return self

    def _grow(self, X, y, depth):
        node = {"label": majority(y)}
        if len(set(y)) == 1:                  # base case: pure
            return node
        if self.max_depth is not None and depth >= self.max_depth:
            return node                       # base case: depth limit
        split = best_split(X, y, self.min_samples_leaf)
        if split is None:                     # base case: nothing helps
            return node
        j, t, left, right = split
        node["feature"], node["threshold"] = j, t
        node["left"] = self._grow([X[i] for i in left],
                                  [y[i] for i in left], depth + 1)
        node["right"] = self._grow([X[i] for i in right],
                                   [y[i] for i in right], depth + 1)
        return node

    def _predict_one(self, row, node):
        if "feature" not in node:             # base case: at a leaf
            return node["label"]
        side = "left" if row[node["feature"]] <= node["threshold"] else "right"
        return self._predict_one(row, node[side])

    def predict(self, X):
        return [self._predict_one(row, self.root_) for row in X]
```

The learned state is `self.root_`, a set of nested dictionaries. `predict` never looks at training labels or recomputes a split.

#### Limits on growth, and what they do to error

- A **depth limit** (`max_depth`) stops any node at that depth from splitting. It is a ceiling, so branches may still stop sooner.
- A **leaf-size limit** (`min_samples_leaf`) rejects any split that would give a child fewer rows than the minimum.

Both are hyperparameters, like $k$ in nearest neighbours: they control model flexibility.

Now run the experiment with eight fresh students:

```python
X = [[1,6],[2,8],[3,5],[8,3],[5,7],[6,7],[7,6],[9,9]]
y = [0,0,0,0,1,0,1,1]
X_new = [[9,6],[3,9],[7,3],[9,4],[5,8],[6,9],[6,6],[8,8]]
y_new = [1,0,0,0,1,1,1,0]

def error(model, X, y):
    return sum(p != t for p, t in zip(model.predict(X), y)) / len(y)

for d in [0, 1, 2, 3, 4]:
    m = TreeClassifier(max_depth=d).fit(X, y)
    print(d, error(m, X, y), error(m, X_new, y_new))

assert error(TreeClassifier().fit(X, y), X, y) == 0.0
```

| `max_depth` | What changes | Training error | Fresh-row error |
| --- | --- | --- | --- |
| 0 | one leaf, always predicts 0 | 0.375 | 0.500 |
| 1 | study question | 0.250 | 0.375 |
| 2 | adds sleep question | 0.125 | **0.125** |
| 3 | E and F share a tied leaf | 0.125 | 0.500 |
| 4 | F gets its own leaf | **0.000** | 0.375 |

**Why training error never rises with depth.** When a leaf splits, each child *could* reuse the parent's label and make the same mistakes as before. Each child picks its own majority, so it does at least as well. Training error can fall or stay flat (depth 2 to 3), but it cannot go up.

That is why **zero training error does not mark a good tree**. Deeper trees get at least as good a training score whether the new splits capture a real pattern or one odd row.

**What to forecast for test error.** It typically falls while splits capture real structure, then stalls or worsens as splits start fitting noise. This is a tendency, not a law. It need not be a smooth curve, especially with eight rows where each mistake is worth 0.125.

**Keep the evaluation honest.** If you use these fresh rows to pick depth 2, they have become a validation set. Choose depth with validation or k-fold cross-validation, then report on a test set you have not used for any choice.

### Faded Example

One feature, six rows. You supply the missing steps.

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $y$ | 1 | 1 | 1 | 0 | 0 | 1 |

> [!question] Fill the gaps  
> The root has $G = 0.444$. Candidate scores are:
>
| Threshold | 1.5 | 2.5 | 3.5 | 4.5 | 5.5 |
| --- | --- | --- | --- | --- | --- |
| Score | 0.400 | 0.333 | **(a) ?** | 0.417 | 0.400 |
>
> - **(b)** What happens to the left child of the winning split?
> - **(c)** With no limits, how is the right child split?
> - **(d)** With `min_samples_leaf=2`, what does the right child become?
> - **(e)** For each tree, give the prediction at $x=6$ and the training error.

> [!check]- Answer & Why
>
> - **(a)** Left is $\{1,1,1\}$ with $G=0$. Right is $\{0,0,1\}$ with $G=4/9$. The score is $\frac{3}{6}\cdot\frac{4}{9} = 0.222$, the lowest, so split at 3.5.
> - **(b)** It is pure, so it becomes a leaf predicting 1.
> - **(c)** Split at 5.5. This gives $\{0,0\}$ and $\{1\}$, both pure, with score 0.
> - **(d)** Threshold 4.5 leaves one row on the left, and 5.5 leaves one row on the right. Both are illegal, so the node stays a leaf. Its majority is 0.
> - **(e)** With no limits, the prediction is 1 and the error is 0. With the leaf-size limit, the prediction is 0 and the error is 1/6. The limit refuses to build a leaf around a single row, whether that row is noise or real.

### Boundary Conditions & Failure Modes

**Unlimited trees memorize label noise.** If feature values are all distinct, this code can always find a helpful split in a mixed node: peeling off the row with the smallest value creates a pure child. It therefore reaches zero training error even when some labels are wrong.

**Identical rows with different labels.** No question can separate them. The leaf stays mixed, and training error cannot reach zero at any depth.

**One-step-ahead splitting can miss a pattern.** The procedure is **greedy**: it takes the best split available now and never looks further ahead. Consider this pattern:

| $(x_0, x_1)$ | (0,0) | (1,1) | (0,1) | (1,0) |
| --- | --- | --- | --- | --- |
| $y$ | 0 | 0 | 1 | 1 |

Either first split leaves both children half and half, so the impurity decrease is zero. This code stops at the root, although two levels of questions would separate all four rows. Some implementations accept zero-gain splits for this reason.

**Limits cannot tell noise from a rare real case.** On the eight students, `min_samples_leaf=2` forbids the split that isolates D alone, even though little sleep might be a real cause of failure.

**Ties change the tree.** Two splits can score equally on training rows yet disagree on new rows. State your tie rule so results can be reproduced.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back at the trace.

> [!question] 1. Grow a tree by hand
>
| Row | P | Q | R | S | T | U | V |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $x_0$ | 2 | 6 | 4 | 1 | 3 | 5 | 7 |
| $x_1$ | 1 | 2 | 3 | 6 | 7 | 8 | 5 |
| $y$ | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
>
> Use the tie rules from the code: feature 0 first, then smaller thresholds; a tied leaf predicts 0.
>
> - **(a)** Grow the unlimited tree.
> - **(b)** Give the training error for `max_depth` 0, 1 and 2.
> - **(c)** Grow the tree with `min_samples_leaf=2` and give its training error.
> - **(d)** What does each tree from (a) and (c) predict for $(7, 6)$?

> [!check]- Answer & Why  
> **(a)** The root (4 zeros, 3 ones, $G=0.490$) splits at $x_1 \le 4$. P, Q, R form a pure leaf 0. S, T, U, V have score $\frac{4}{7}(0.375)=0.214$ for this split. That node then splits at $x_1 \le 7.5$, giving leaf 1 (V, S, T) and leaf 0 (U). Both are pure.
>
> **(b)** Depth 0 predicts 0 everywhere: error 3/7. Depth 1 misses only U: error 1/7. Depth 2: error 0.
>
> **(c)** The root split is still legal (3 and 4 rows). In the right node, only 2-and-2 splits are allowed. Both $x_0 \le 4$ and $x_1 \le 6.5$ score 0.25, so feature 0 wins. $\{S,T\}$ predicts 1. $\{U,V\}$ is tied and predicts 0. It cannot split again without making one-row leaves. The error is 1/7, from V.
>
> **(d)** The unlimited tree predicts **1**, because $4 < 6 \le 7.5$. The limited tree predicts **0**, because $x_1 > 4$ and $x_0 > 4$. These training rows cannot tell you which is right for new data. You need held-out evidence.

> [!question] 2. Write a recursive function  
> Write `tree_depth(node)`, returning the number of questions on the longest path. It must pass:
>
> 
>
```python
assert tree_depth(TreeClassifier().fit(X, y).root_) == 4
assert tree_depth(TreeClassifier(max_depth=0).fit(X, y).root_) == 0
```
>
> Here `X, y` are the eight students.

> [!check]- Answer & Why
>
> 
>
```python
def tree_depth(node):
    if "feature" not in node:      # base case: a leaf asks nothing
        return 0
    return 1 + max(tree_depth(node["left"]),
                   tree_depth(node["right"]))
```
>
> The `1` counts this node's question. `max` picks the longer branch, which matters because branches can have different depths. Each call moves to a child, so it must eventually reach a leaf.

> [!question] 3. Transfer: a tree trained on coin flips  
> You have 1,000 training rows and 1,000 test rows. Each has two random decimal features (all values distinct) and a label from a fair coin flip, unrelated to the features.
>
> Forecast training and test error for `max_depth=0` and for an unlimited tree. A teammate says, "Zero training error shows the tree found a pattern." How do you reply?

> [!check]- Answer & Why
>
| Tree | Training error | Test error |
| --- | --- | --- |
| depth 0 | about 0.5 (at most 0.5) | about 0.5 |
| unlimited | exactly 0 | about 0.5 |
>
> Distinct values mean a mixed node can always be split further, so the tree eventually records every training label. A test label is an independent fair flip, so *any* prediction for it is wrong with probability 0.5.
>
> Reply: zero training error is reachable with no pattern at all, so it is no evidence of one. For the same reason, when you run a shuffled-label leak test on a tree, judge it by **held-out** error. Held-out performance clearly better than chance on shuffled labels would point to a problem in the evaluation pipeline.

### Retention Anchors

**Procedure:** check base cases → find the best allowed split → recurse on each side. To predict, follow the answers down to a leaf.

**Decision triggers**

- The node is pure, at the depth limit, or has no allowed helpful split: **make a leaf**.
- Training error is near zero but held-out error is much worse: **suspect memorization** and try a smaller depth or larger leaf size.
- Choosing either limit: **use validation data**, never the final test set.

**Invariants**

- Each child has fewer rows than its parent, so recursion ends.
- Training error never increases when a leaf is split.
- `predict` only reads the tree that `fit` stored.

**Error traps**

- "Zero training error means a good tree." It may mean every noisy label was memorized.
- "All branches grow to the same depth." Each node stops on its own.
- "`max_depth=4` gives depth 4 everywhere." It is only a ceiling.
