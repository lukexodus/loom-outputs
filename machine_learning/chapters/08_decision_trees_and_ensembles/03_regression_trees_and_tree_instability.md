## Regression Trees and Tree Instability

### Advance Organizer

**Where you are.** You grew a classification tree that predicts a *category*. A **regression tree** uses the same yes/no questions to predict a *number*.

**Three refreshers:**

- **Best constant (ch01.it02):** if you must give one number to every row and you pay squared loss, the best choice is the mean of the targets.
- **Bias and variance (ch04.it01):** bias is how far a learner's average prediction is from the truth, and variance is how much its prediction moves when the training sample changes.
- **Recursion (ch08.it02):** a tree picks the best split, sends each row left or right, and repeats inside each group until a stopping rule applies.

**Words used here:**

| Term | Meaning |
| --- | --- |
| Root | The first question in the tree |
| Threshold $t$ | The cut point in the question "is $x \le t$?" |
| Leaf | An end group that gets no further questions |
| Depth | The number of questions along a path from root to leaf |

**The problem.** How should a tree choose its splits and leaf numbers when the target is numeric, and how much should you trust the tree it draws?

**Running data.** Six flats, where $x$ is floor area in tens of square metres and $y$ is monthly rent in thousands.

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $y$ | 2 | 4 | 10 | 12 | 18 | 20 |

> [!question] Entry Prediction  
> Write down both answers before reading on.
>
> 1. A depth-2 regression tree is trained on these six flats. What will it predict at $x = 10$: about 19, about 36, or something else?
> 2. Only the last rent changes, from 20 to 23. At which of the six $x$ values can the tree's prediction change?

> [!check]- Answer & Why
>
> 1. **19.** The rising trend suggests about 36, but a tree answers with the average of a group of training rents. It has no slope to extend.
> 2. **At $x = 3, 4, 5, 6$.** The predictions at $x=3$ and $x=4$ change even though those rows did not. The edited row changes which first question wins, and that regroups the other rows.

---

### Concrete-to-Abstract Model

#### Step 1: try one cut by hand

Cut at $t = 3.5$. The left group has rents $\{2, 4, 10\}$ and the right group has $\{12, 18, 20\}$. Each group must answer with a single number. Which number?

For the left group, compare the total squared error of a few guesses:

| Guess $c$ | $(2-c)^2 + (4-c)^2 + (10-c)^2$ |
| --- | --- |
| 4 | $4 + 0 + 36 = 40$ |
| $16/3$ (the mean) | $11.11 + 1.78 + 21.78 = 34.67$ |
| 7 | $25 + 9 + 9 = 43$ |

The mean does best of the three. The next step shows that it beats *every* number.

#### Step 2: why a leaf predicts its mean

Let a leaf hold the set of rows $S$, with $n$ rows and mean target $\bar{y}$. We want the constant $c$ that minimizes

$$
L(c) = \sum_{i \in S} (y_i - c)^2
$$

Write $y_i - c = (y_i - \bar{y}) + (\bar{y} - c)$ and expand the square:

$$
L(c) = \sum_{i \in S}(y_i - \bar{y})^2 + 2(\bar{y} - c)\sum_{i \in S}(y_i - \bar{y}) + n(\bar{y} - c)^2
$$

Deviations from a mean add to zero, so the middle term vanishes:

$$
L(c) = \underbrace{\sum_{i \in S}(y_i - \bar{y})^2}_{\text{SSE}(S)} + n(\bar{y} - c)^2
$$

The first part does not depend on $c$. The second is never negative, and it is zero only when $c = \bar{y}$. So **the leaf predicts its mean**. The leftover error, $\text{SSE}(S)$, is the **sum of squared errors** of the group around its own mean.

#### Step 3: the squared-error split criterion

A classification tree scored splits with Gini impurity or entropy. A regression tree scores them with SSE: **choose the split with the smallest $\text{SSE}(\text{left}) + \text{SSE}(\text{right})$.** Candidate thresholds are the midpoints between neighbouring $x$ values.

| $t$ | Left rents | Right rents | SSE left | SSE right | **Total** |
| --- | --- | --- | --- | --- | --- |
| 1.5 | 2 | 4, 10, 12, 18, 20 | 0 | 164.8 | 164.8 |
| 2.5 | 2, 4 | 10, 12, 18, 20 | 2 | 68 | 70 |
| 3.5 | 2, 4, 10 | 12, 18, 20 | 34.67 | 34.67 | **69.33** |
| 4.5 | 2, 4, 10, 12 | 18, 20 | 68 | 2 | 70 |
| 5.5 | 2, 4, 10, 12, 18 | 20 | 164.8 | 0 | 164.8 |

The cut at 3.5 wins, but only just: 69.33 against 70. Remember this.

**The same rule as an impurity decrease.** Let $\bar{y}$ be the parent's mean, and $\bar{y}_L, \bar{y}_R$ the children's means. Apply the Step 2 identity to each child with $c = \bar{y}$. The result is

$$
\Delta = \text{SSE(parent)} - \text{SSE}_L - \text{SSE}_R = n_L(\bar{y}_L - \bar{y})^2 + n_R(\bar{y}_R - \bar{y})^2
$$

So a good split is one that pushes the children's means far from the parent's mean. Also, $\Delta$ can never be negative. Here the parent SSE is 262, so $\Delta = 262 - 69.33 = 192.67$.

#### Step 4: recurse, then read the shape

Apply the same rule inside each child. On the left, $\{2,4,10\}$ is cut at 2.5. On the right, $\{12,18,20\}$ is cut at 4.5.

```mermaid
flowchart TD
    A["x ≤ 3.5 ?"] -->|yes| B["x ≤ 2.5 ?"]
    A -->|no| C["x ≤ 4.5 ?"]
    B -->|yes| D["predict 3<br/>rents 2, 4"]
    B -->|no| E["predict 10<br/>rent 10"]
    C -->|yes| F["predict 12<br/>rent 12"]
    C -->|no| G["predict 19<br/>rents 18, 20"]
```

Every $x$ in the same leaf gets the same number. The prediction is therefore **piecewise-constant**: flat steps with sudden jumps at the thresholds.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 340" role="img" style="max-width:100%;height:auto">  
<title>Tree steps versus a straight line beyond the data (svg_diagram)</title>  
<line x1="50" y1="300" x2="535" y2="300" stroke="currentColor" />  
<line x1="50" y1="300" x2="50" y2="25" stroke="currentColor" />  
<line x1="338" y1="300" x2="338" y2="40" stroke="currentColor" stroke-dasharray="2 5" opacity="0.6" />  
<line x1="98" y1="289" x2="530" y2="31" stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="7 5" />  
<path d="M50 277.5 H170 M170 225 H218 M218 210 H266 M266 157.5 H530" fill="none" stroke="`#e8590c`" stroke-width="4" />  
<g fill="currentColor">  
<circle cx="98" cy="285" r="5" /><circle cx="146" cy="270" r="5" /><circle cx="194" cy="225" r="5" />  
<circle cx="242" cy="210" r="5" /><circle cx="290" cy="165" r="5" /><circle cx="338" cy="150" r="5" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="94" y="318">1</text><text x="142" y="318">2</text><text x="190" y="318">3</text><text x="238" y="318">4</text><text x="286" y="318">5</text><text x="334" y="318">6</text><text x="522" y="318">10</text>  
<text x="270" y="335">floor area x</text>  
<text x="55" y="20">rent y (svg_diagram)</text>  
<text x="345" y="290">no training data past here</text>  
</g>  
<g font-size="13" font-family="sans-serif">  
<text x="420" y="178" fill="`#e8590c`">tree: stays at 19</text>  
<text x="380" y="65" fill="`#1c7ed6`">line: about 36</text>  
</g>  
</svg>

The dashed line is the least-squares line from your linear regression work, $\hat{y} = 3.83x - 2.4$.

#### The invariant: predictions stay inside the training range

Every leaf value is a mean of some training targets. Let $y_{\min}$ and $y_{\max}$ be the smallest and largest targets in the whole training set. For the $n$ rows in any leaf,

$$
n\,y_{\min} \le \sum_{i \in S} y_i \le n\,y_{\max} \quad\Longrightarrow\quad y_{\min} \le \bar{y}_S \le y_{\max}
$$

So for **any** input, however extreme, this tree predicts a value between 2 and 20.

**When this applies:** to trees whose leaves predict a constant taken from the training targets, such as the mean or median. **When it does not:** if you modify the tree to fit a straight line inside each leaf, that line can leave the range.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: one edited row

Change the rent at $x = 6$ from 20 to 23. Regrow with depth 2.

**1. Rescore every root threshold.** We rescore all of them because the winner is whichever total is smallest *now*.

| $t$ | 1.5 | 2.5 | 3.5 | 4.5 | 5.5 |
| --- | --- | --- | --- | --- | --- |
| Old total | 164.8 | 70 | **69.33** | 70 | 164.8 |
| New total | 215.2 | 106.75 | 95.33 | **80.5** | 164.8 |

The root moves to 4.5. That cut puts the raised rent in a small group with another high rent, where it adds the least error among the cuts near the old winner. The 5.5 cut isolates it completely but leaves the other five rows badly mixed.

**2. Regrow the children.** The old child splits belonged to old groups, so they cannot be reused.

- Left group, rents $\{2,4,10,12\}$: cutting at 2.5 gives total SSE $2 + 2 = 4$. Cuts at 1.5 or 3.5 each give 34.67.
- Right group, rents $\{18, 23\}$: the only cut is 5.5.

**3. Compare predictions.** This is what a user of the model would notice.

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Before | 3 | 3 | 10 | 12 | 19 | 19 |
| After | 3 | 3 | **11** | **11** | **18** | **23** |

#### Why single trees have high variance

```mermaid
flowchart TD
    A["A few rows change"] --> B["Split scores shift"]
    B --> C["A different threshold wins<br/>all or nothing"]
    C --> D["Rows are regrouped"]
    D --> E["Every split below is chosen<br/>from different rows"]
    E --> F["Predictions move, even for<br/>rows that did not change"]
```

Three things combine:

- **Winner takes all.** A tiny change in scores can swap the winner completely. There is no halfway split.
- **Inherited decisions.** Each split depends on every split above it.
- **Small leaves.** Deep leaves average very few rows, so one noisy target moves the answer a lot.

This is the **high variance of single trees**. It is the same kind of behaviour as Lasso's selection instability: a near-tie gets reported as a firm choice.

#### Run it: a tree with no black boxes

This version handles one feature. With several features, run the same search on each and keep the best (feature, threshold) pair.

```python
import numpy as np

def sse(y):
    return float(np.sum((y - y.mean()) ** 2))

def best_split(x, y, min_leaf=1):
    """Return (score, threshold) with the lowest child SSE, or None."""
    values = np.unique(x)                      # sorted distinct values
    best = None
    for t in (values[:-1] + values[1:]) / 2:   # midpoints
        left = x <= t
        if left.sum() < min_leaf or (~left).sum() < min_leaf:
            continue
        score = sse(y[left]) + sse(y[~left])
        if best is None or score < best[0]:    # exact tie: keep the first
            best = (score, float(t))
    return best

def build(x, y, max_depth, min_leaf=1, depth=0):
    split = None
    if depth < max_depth and np.any(y != y[0]):
        split = best_split(x, y, min_leaf)
    if split is None:                          # base case: make a leaf
        return {"value": float(y.mean())}
    t = split[1]
    left = x <= t
    return {"t": t,
            "left": build(x[left], y[left], max_depth, min_leaf, depth + 1),
            "right": build(x[~left], y[~left], max_depth, min_leaf, depth + 1)}

def predict(node, x0):
    while "t" in node:
        node = node["left"] if x0 <= node["t"] else node["right"]
    return node["value"]

x = np.arange(1.0, 7.0)
y = np.array([2., 4., 10., 12., 18., 20.])
tree = build(x, y, max_depth=2)
assert tree["t"] == 3.5
assert [predict(tree, v) for v in [1, 3, 4, 6, 100]] == [3, 10, 12, 19, 19]

y_new = y.copy()
y_new[5] = 23
assert build(x, y_new, max_depth=2)["t"] == 4.5
```

#### Measure the variance

Now draw many training sets from one unchanging truth, $y = 2x + \text{noise}$, and watch one prediction.

```python
rng = np.random.default_rng(0)
x = np.linspace(0, 10, 20)
sigma, x0 = 3.0, 1.0
deep, shallow, roots = [], [], []

for _ in range(2000):
    y = 2 * x + rng.normal(0, sigma, size=x.size)
    d = build(x, y, max_depth=x.size)              # fully grown
    s = build(x, y, max_depth=2, min_leaf=5)       # restricted
    deep.append(predict(d, x0))
    shallow.append(predict(s, x0))
    roots.append(s["t"])

print(np.var(deep), np.var(shallow))
print(np.unique(roots, return_counts=True))        # how often each root won
assert abs(np.var(deep) - sigma**2) < 0.2 * sigma**2
assert np.var(shallow) < np.var(deep)
```

The fully grown tree puts every row in its own leaf. With one feature, it then copies the target of the nearest training $x$, just like nearest-neighbour prediction with $k=1$. Its variance at $x_0$ is therefore the noise variance, $\sigma^2 = 9$. The restricted tree averages at least five rows, which lowers variance here. The price is that wide flat steps fit a sloped truth poorly, which adds bias at many inputs.

**Honest evaluation.** Training SSE never rises as you allow more depth, so it cannot choose the depth. Choose `max_depth` and `min_leaf` by cross-validation, grow each tree from that fold's training rows only, and keep the test set for the final estimate.

#### Faded example: your turn

> [!question] Complete the missing steps  
> Start from the original rents and change **only** $x=5$, from 18 to 15: the rents are $2, 4, 10, 12, 15, 20$.
>
| $t$ | 1.5 | 2.5 | 3.5 | 4.5 | 5.5 |
| --- | --- | --- | --- | --- | --- |
| Total SSE | 140.8 | ___ | ___ | 80.5 | 119.2 |
>
> 1. Fill both blanks and name the root.
> 2. Grow each child once more.
> 3. List all six predictions. How many differ from the original tree?

> [!check]- Answer & Why
>
> 1. At 2.5: $\{2,4\}$ has SSE 2, and $\{10,12,15,20\}$ (mean 14.25) has SSE 56.75, for a total of **58.75**. At 3.5: $34.67 + 32.67 =$ **67.33**. The root is **2.5**.
> 2. $\{2,4\}$ is cut at 1.5. For $\{10,12,15,20\}$, the totals are 32.67 at 3.5, 14.5 at 4.5, and 12.67 at 5.5, so the cut is **5.5**.
> 3. The predictions are $2,\ 4,\ 12.33,\ 12.33,\ 12.33,\ 20$. **All six** differ from $3, 3, 10, 12, 19, 19$.
>
> **Why:** lowering one rent made the low pair $\{2,4\}$ the best group to split off first. Even $x=1$ and $x=2$ changed, because the new root gave them a separate branch with room for one more split.

#### Misconception repair

**Misconception 1: "A regression tree continues the trend beyond the data."**  
It does not. At $x=10$, and also at $x=1000$, the original tree follows the same path to the same leaf and predicts 19. The rows showed a rise, but the tree stored only thresholds and group means. If continuing a trend matters, use a model that has a slope, and remember that extending any trend is still an assumption about data you have not seen.

**Misconception 2: "The tree shows that 3.5 is *the* important cut in this data."**  
The tree shows which cut won on *this sample* under *this scoring rule*. Here the winner beat two rivals by less than 1 unit of SSE, and editing one row moved it. Read a tree as one fitted model, not as a discovered law.

**Boundary:** instability is a tendency, not a certainty. When one split wins by a wide margin, modest edits leave it in place. The same data with the same tie rule also gives the same tree every time: the variance comes from changes in the *training data*.

---

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Explain the mechanism  
> Explain (a) why squared loss makes a leaf predict its mean, and (b) how editing one row can change the prediction for a different, unedited row.

> [!check]- Answer & Why  
> (a) The leaf's loss splits into $\text{SSE}(S) + n(\bar{y}-c)^2$. Only the second term depends on $c$, and it is smallest, at zero, when $c=\bar{y}$.
>
> (b) The edit changes split scores. If a new threshold wins, rows are regrouped. The unedited row may now share a leaf with different neighbours, so its leaf mean changes. An edit can also move a prediction without changing any split, if the two rows share a leaf.

> [!question] 2. Produce it unaided  
> In an empty file, write `sse`, `best_split`, `build` and `predict` from the mathematics. Then, for $x = 1,2,3,4$ and $y = 5,7,6,30$, find the root by hand and check it with your code. Would raising the first target from 5 to 8 change the root?

> [!check]- Answer & Why
>
| $t$ | 1.5 | 2.5 | 3.5 |
| --- | --- | --- | --- |
| Total SSE | 368.67 | 290 | **2** |
>
> The root is **3.5**, and the leaves of a depth-1 tree predict 6 and 30. Raising 5 to 8 does **not** move the root: the 3.5 cut still has total SSE 2, far below the alternatives. A wide winning margin gives a stable split.
>
> Your code should return `(2.0, 3.5)` from `best_split`. If it does not, check that you *add* the two children's SSEs, not their variances or means, so that larger groups carry more weight.

> [!question] 3. Transfer: forecasting growth  
> A shop's yearly sales rose every year from 2019 to 2025. A colleague trains a regression tree with `year` as the only feature and forecasts 2028. What goes wrong, and what could you change?

> [!check]- Answer & Why  
> Every year after the last threshold lands in the same rightmost leaf, so the forecast for 2028 equals the forecast for 2025. It cannot exceed the largest sales figure in training.
>
> One option is a model with a slope, such as linear regression. Another is to predict the *change* from the previous year and add it to the last known level, chaining forward one year at a time. The range limit then applies to the yearly change, so the level can keep rising. Errors can also pile up along the chain, so test this with time-ordered splits at the same three-year horizon.

> [!question] 4. Bias and variance  
> Training inputs are fixed, and targets are a true function plus independent noise with $\sigma = 3$. A one-feature tree is fully grown. What is its expected squared error on a **new** noisy observation at one of the training inputs?

> [!check]- Answer & Why  
> **18.** The leaf copies that input's training target. Its average over training sets equals the truth, so bias is 0. Its variance is $\sigma^2 = 9$. The new observation adds irreducible noise of 9:
>
> $$
> 0^2 + 9 + 9 = 18
> $$
>
> The training error is 0, yet the expected error on new data is twice the noise variance.

---

### Retention Anchors

**Core primitives**

- **Leaf value:** the mean of the training targets in that leaf.
- **Split rule:** minimize $\text{SSE}_L + \text{SSE}_R$.
- **Shape:** flat steps, with jumps at thresholds.

**Causal edges**

- Squared loss → mean in each leaf.
- Mean of training targets → predictions stay within $[y_{\min}, y_{\max}]$.
- Hard, nested choices → a few rows can reshape the tree → high variance.
- Deeper trees and smaller leaves → more flexibility, usually less bias and more variance.

**Boundary conditions**

- The range limit holds for constant leaves built from training targets. It does not hold for leaves that fit lines.
- Near-ties make splits fragile. Wide margins make them stable.
- A tree describes one fitted sample. It does not establish that a threshold is real or causal.

**Coming next:** you now know that a single tree can change sharply with its training sample. The next unit asks how to get steadier predictions from trees.
