## Choosing a Split: Impurity and Information Gain

### Advance Organizer

**Goal.** Given a small table of labelled rows, you will score every possible yes/no cut by hand, pick the best one, and then code that search.

**When this applies.** You have a **classification** task: each row has some **features** (the input columns) and a **label** (the category to predict). You want a question such as "is distance at most 2.5 km?" that sorts the rows into less mixed groups. A **decision tree** is built out of such questions, and this unit is about choosing one of them.

**Prerequisite refreshers**

- **Logarithms (ch00.it04):** $\log_2 x$ is the power you raise 2 to in order to get $x$, so $\log_2 4 = 2$ and $\log_2 (1/p) = -\log_2 p$.
- **Probability and independence (ch00.it14):** for two independent draws, the probability that both events happen is the product of their probabilities.
- **Expectation (ch00.it16):** an expectation is an average in which each value is weighted by its probability.
- **Empirical risk (ch01.it02):** it is the average loss over the rows, and the best constant is the single predicted number that makes it smallest.

**The running table.** Will a parcel arrive late? Label 1 means late, and 0 means on time. Both features are known when the parcel is sent out.

| Row | Distance (km) | Mass (g) | Late? |
| --- | --- | --- | --- |
| A | 1 | 420 | 0 |
| B | 1.5 | 150 | 0 |
| C | 2 | 900 | 0 |
| D | 3 | 300 | 1 |
| E | 3.5 | 1200 | 1 |
| F | 4 | 250 | 0 |
| G | 5 | 700 | 1 |
| H | 6 | 1000 | 1 |

> [!question] Entry Prediction
>
> 1. Cut P is "distance ≤ 1.25 km". One side is a single on-time row, so that side is perfectly unmixed. Cut Q is "distance ≤ 3.25 km". Neither side is unmixed. Which cut separates the labels better overall?
> 2. You replace distance with its standardized values (subtract the mean, divide by the standard deviation). Does the best grouping of rows change?
>
> Write down both answers and a reason before opening the key.

> [!check]- Answer & Why
>
> 1. **Q scores higher** (0.125 against about 0.071, using the score defined below). P's clean side holds only 1 of 8 rows, and the other 7 are still badly mixed. "Pick the cut with the cleanest side" is the naive step that fails, because it ignores how many rows each side holds.
> 2. **No.** A cut only asks which values are at or below a threshold. Standardizing keeps the values in the same order, so the same rows can be grouped together. The threshold's number changes, but the groups do not.

### Conceptual Why + Worked Example

#### Step 1: What kind of question are we allowed to ask?

An **axis-aligned split** tests **one feature** against **one number**, called the **threshold** $t$:

$$
\text{left: } x_j \le t \qquad \text{right: } x_j > t
$$

Here $x_j$ is feature number $j$. "Axis-aligned" describes the picture: the boundary is a straight line at right angles to that feature's axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 300" role="img" style="max-width:520px;width:100%;color:inherit">  
<title>Axis-aligned split at distance 2.5 km (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M60 20 V250 H440" />  
<path d="M196 20 V250" stroke-dasharray="6 4" />  
<circle cx="114" cy="176" r="6" /><circle cx="141" cy="223" r="6" /><circle cx="169" cy="91" r="6" /><circle cx="277" cy="206" r="6" />  
</g>  
<g fill="currentColor" font-size="12">  
<circle cx="223" cy="197" r="6" /><circle cx="250" cy="38" r="6" /><circle cx="331" cy="126" r="6" /><circle cx="386" cy="73" r="6" />  
<text x="124" y="180">A</text><text x="151" y="227">B</text><text x="179" y="95">C</text><text x="233" y="201">D</text><text x="260" y="42">E</text><text x="287" y="210">F</text><text x="341" y="130">G</text><text x="396" y="77">H</text>  
<text x="60" y="266" text-anchor="middle">0</text><text x="196" y="266" text-anchor="middle">2.5</text><text x="440" y="266" text-anchor="middle">7</text>  
<text x="250" y="284" text-anchor="middle">distance (km)</text>  
<text x="66" y="18">mass (g)</text>  
<text x="128" y="42" text-anchor="middle">left side</text><text x="330" y="24" text-anchor="middle">right side</text>  
<text x="250" y="298" text-anchor="middle">filled = late, hollow = on time (svg_diagram)</text>  
</g>  
</svg>

**Which thresholds need checking?** There are infinitely many numbers, but the groups change only when $t$ passes a data value. So try **one threshold halfway between each pair of neighbouring distinct values**. For distance these are 1.25, 1.75, 2.5, 3.25, 3.75, 4.5 and 5.5.

#### Step 2: How mixed is a group?

Call any set of rows that we are looking at a **node**. Let $p_k$ be the fraction of its rows with label $k$. A node is **pure** when all its rows share one label. An **impurity** is a number that is 0 for a pure node and grows as the labels get more mixed.

**Gini impurity** is the probability that two rows drawn at random from the node, with replacement, have *different* labels. Both draws show label $k$ with probability $p_k^2$, so

$$
G = 1 - \sum_k p_k^2
$$

With two labels and late fraction $p$, this simplifies to $G = 2p(1-p)$.

**Entropy** measures the average **surprise** of a random row's label. A label with probability $p_k$ gets surprise $\log_2(1/p_k)$, so rare labels surprise more. Taking the expectation gives

$$
H = \sum_k p_k \log_2 \frac{1}{p_k}
$$

A label that is absent ($p_k = 0$) contributes 0. The unit of $H$ is the **bit**.

| Late fraction $p$ | 0 | 0.1 | 0.2 | 0.5 |
| --- | --- | --- | --- | --- |
| Gini | 0 | 0.18 | 0.32 | 0.50 |
| Entropy (bits) | 0 | 0.469 | 0.722 | 1.00 |

Both are zero when pure and largest at an even mix.

#### Step 3: Score a whole split

A split makes two **child** nodes from one **parent**. Average the children's impurities, **weighting each by its share of the rows**, and subtract from the parent:

$$
\Delta = I(\text{parent}) - \left[\frac{n_L}{n} I(\text{left}) + \frac{n_R}{n} I(\text{right})\right]
$$

- $I$ is either Gini or entropy.
- $n_L$ and $n_R$ count the rows on each side, and $n = n_L + n_R$.
- $\Delta$ is the **impurity decrease**. With entropy it is usually called **information gain**.

**Why weight?** A randomly chosen row lands on the left with probability $n_L/n$, so the bracket is the expected impurity that row ends up in. A plain average would give cut P a decrease of 0.255 and rank it above cut Q (0.125), all on the strength of one row.

#### Step 4: Worked example for the cut "distance ≤ 2.5"

1. **Parent.** 4 of 8 are late, so $p = 0.5$ and $G = 2(0.5)(0.5) = 0.5$. This is the mixing before we ask anything.
2. **Left** holds A, B, C with labels 0, 0, 0. It is pure, so $G_L = 0$.
3. **Right** holds D, E, F, G, H with labels 1, 1, 0, 1, 1. Here $p = 4/5$, so $G_R = 2(0.8)(0.2) = 0.32$.
4. **Weight.** $\frac38(0) + \frac58(0.32) = 0.20$. The bigger child counts for more.
5. **Decrease.** $\Delta = 0.50 - 0.20 = 0.30$.

```mermaid
flowchart TD
    P["Parent: 8 rows<br/>4 late, 4 on time<br/>Gini 0.50"] --> Q{"distance ≤ 2.5 km ?"}
    Q -->|yes| L["Left: 3 rows<br/>0 late, 3 on time<br/>Gini 0.00, share 3/8"]
    Q -->|no| R["Right: 5 rows<br/>4 late, 1 on time<br/>Gini 0.32, share 5/8"]
    L --> S["Weighted child Gini 0.20<br/>Decrease 0.50 − 0.20 = 0.30"]
    R --> S
```

**The same cut with entropy.** The parent has $H = 1$ and the left child has $H = 0$. The right child has

$$
H_R = 0.8\log_2 1.25 + 0.2\log_2 5 \approx 0.722
$$

So the information gain is $1 - \frac58(0.722) \approx 0.549$ bits. Gini and entropy are on different scales, so **compare cuts using one measure only**.

#### Step 5: Score every distance threshold

Sorted by distance, the labels read **0 0 0 1 1 0 1 1**. Move the cut one row to the right at a time and count.

| $t$ (km) | Left: rows, late | Right: rows, late | $G_L$ | $G_R$ | $\Delta$ |
| --- | --- | --- | --- | --- | --- |
| 1.25 | 1, 0 | 7, 4 | 0 | 0.490 | 0.071 |
| 1.75 | 2, 0 | 6, 4 | 0 | 0.444 | 0.167 |
| **2.5** | **3, 0** | **5, 4** | **0** | **0.320** | **0.300** |
| 3.25 | 4, 1 | 4, 3 | 0.375 | 0.375 | 0.125 |
| 3.75 | 5, 2 | 3, 2 | 0.480 | 0.444 | 0.033 |
| 4.5 | 6, 2 | 2, 2 | 0.444 | 0 | 0.167 |
| 5.5 | 7, 3 | 1, 1 | 0.490 | 0 | 0.071 |

The best distance cut is $t = 2.5$. To finish, you must also score every mass threshold, which is your job in the Faded Example.

#### Step 6: Why this connects to loss

In ch01.it02 you found the best constant for a set of rows. For 0/1 labels under squared loss, that constant is $p$, and its empirical risk is $p(1-p)$. That is exactly **half the Gini impurity**. Under log loss, the best constant probability is also $p$, and its risk is the **entropy** (measured with natural logs; divide by $\ln 2$ to get bits).

So $\Delta$ measures **how much training loss drops when two constants replace one** (halved, in the Gini case). It also shows that $\Delta$ is never negative: each child could reuse the parent's constant, so its own best constant does at least as well.

#### Step 7: Code the search

The code is your hand procedure with two loops: over features, then over thresholds.

```python
import numpy as np

def gini(y):
    _, counts = np.unique(y, return_counts=True)   # rows per class present
    p = counts / counts.sum()
    return 1.0 - np.sum(p ** 2)

def entropy(y):
    _, counts = np.unique(y, return_counts=True)   # only classes present, so p > 0
    p = counts / counts.sum()
    return np.sum(p * np.log2(1.0 / p))

def best_split(X, y, impurity=gini):
    """Return (decrease, feature index, threshold), or None if no cut exists."""
    n, d = X.shape
    parent = impurity(y)
    best = None
    for j in range(d):                              # every feature
        values = np.unique(X[:, j])                 # sorted, duplicates removed
        for t in (values[:-1] + values[1:]) / 2:    # every midpoint
            left = X[:, j] <= t                     # True/False per row
            n_left = left.sum()
            child = (n_left * impurity(y[left])
                     + (n - n_left) * impurity(y[~left])) / n   # ~ means "not"
            decrease = parent - child
            if best is None or decrease > best[0] + 1e-12:   # first wins a tie
                best = (float(decrease), j, float(t))
    return best

km    = [1, 1.5, 2, 3, 3.5, 4, 5, 6]
grams = [420, 150, 900, 300, 1200, 250, 700, 1000]
X = np.column_stack([km, grams]).astype(float)
y = np.array([0, 0, 0, 1, 1, 0, 1, 1])

dec, j, t = best_split(X, y)
assert j == 0 and t == 2.5 and np.isclose(dec, 0.30)
dec, j, t = best_split(X, y, entropy)
assert j == 0 and t == 2.5 and np.isclose(dec, 0.5488, atol=1e-4)
```

The `1e-12` stops tiny rounding differences from deciding between cuts that are really tied.

#### Step 8: Refute "trees need standardized features"

Run this after the code above:

```python
Z = (X - X.mean(axis=0)) / X.std(axis=0)            # standardized copy
dec_z, j_z, t_z = best_split(Z, y)
assert j_z == 0 and np.isclose(dec_z, 0.30)
assert np.array_equal(Z[:, 0] <= t_z, X[:, 0] <= 2.5)   # same rows go left
print(round(t_z, 3))                                # -0.463
```

The threshold moves from 2.5 to about −0.463, while the groups and score stay the same. The search never adds or compares values from *different* features, so units cannot let one feature dominate, as they can in a distance-based predictor.

This argument covers this split search. It does not remove the need for standardization in other models, such as SVMs or penalized logistic regression.

### Faded Example

Now score **mass**. Sorted by mass, the rows are B, F, D, A, G, C, H, E, and the labels read **0 0 1 0 1 0 1 1**. The parent Gini is 0.5.

| $t$ (g) | Left: rows, late | Right: rows, late | $G_L$ | $G_R$ | $\Delta$ |
| --- | --- | --- | --- | --- | --- |
| 200 | 1, 0 | 7, 4 | 0 | 0.490 | 0.071 |
| 275 | 2, 0 | 6, 4 | 0 | 0.444 | 0.167 |
| 360 | 3, 1 | 5, 3 | 0.444 | 0.480 | 0.033 |
| 560 | ___ | ___ | ___ | ___ | ___ |
| 800 | ___ | ___ | ___ | ___ | ___ |
| 950 | ___ | ___ | ___ | ___ | ___ |
| 1100 | ___ | ___ | ___ | ___ | ___ |

> [!question] Fill the gaps
>
> 1. Complete the four missing rows.
> 2. Which feature and threshold win across the whole table?
> 3. Complete this line for the weighted child impurity, without looking back:  
>    `child = (n_left * impurity(y[left]) + ______ * impurity(______)) / ______`

> [!check]- Answer & Why
>
| $t$ (g) | Left | Right | $G_L$ | $G_R$ | $\Delta$ |
| --- | --- | --- | --- | --- | --- |
| 560 | 4, 1 | 4, 3 | 0.375 | 0.375 | 0.125 |
| 800 | 5, 2 | 3, 2 | 0.480 | 0.444 | 0.033 |
| 950 | 6, 2 | 2, 2 | 0.444 | 0 | 0.167 |
| 1100 | 7, 3 | 1, 1 | 0.490 | 0 | 0.071 |
>
> **Winner:** distance ≤ 2.5 with $\Delta = 0.30$. The best mass cuts (275 and 950) tie at only 0.167, because no mass threshold isolates as large a pure group.
>
> **Code:** `(n - n_left)`, `y[~left]`, `n`. The right child holds the rows that are *not* on the left, and dividing by `n` turns the counts into shares.

### Boundary Conditions & Failure Modes

#### Failure 1: No single cut helps, although the data are perfectly predictable

The label is 1 when **exactly one** of two switches is on. This pattern is called **XOR** ("exclusive or").

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 240" role="img" style="max-width:340px;width:100%;color:inherit">  
<title>XOR layout where each single cut leaves both sides evenly mixed (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M150 20 V200" stroke-dasharray="6 4" />  
<path d="M40 115 H260" stroke-dasharray="2 4" />  
<circle cx="80" cy="180" r="8" /><circle cx="220" cy="50" r="8" />  
</g>  
<g fill="currentColor" font-size="12" text-anchor="middle">  
<circle cx="80" cy="50" r="8" /><circle cx="220" cy="180" r="8" />  
<text x="80" y="32">(0, 1) label 1</text><text x="220" y="32">(1, 1) label 0</text>  
<text x="80" y="202">(0, 0) label 0</text><text x="220" y="202">(1, 0) label 1</text>  
<text x="150" y="220">points are (switch 1, switch 2); lines are the two possible cuts</text>  
<text x="150" y="236">(svg_diagram)</text>  
</g>  
</svg>

Either cut leaves one label 1 and one label 0 on each side, so $\Delta = 0$. Yet cutting on one switch and *then* cutting each side on the other gives four pure groups.

This refutes **"the best split now guarantees the best tree overall."** A **greedy** search picks whatever scores best at this step and never checks what later cuts could do with it. A zero score therefore does not prove that a feature is useless. It may matter in combination with another.

#### Other limits

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The true boundary is diagonal, such as $x_1 > x_2$ | One axis-aligned cut can only approximate it | Expect to need several cuts, or build the feature $x_1 - x_2$ |
| A column is only known after the outcome, such as "minutes overdue" | It can produce a huge $\Delta$ through **target leakage** | Check prediction-time availability before searching |
| A feature has very many distinct values | It gets many tries, so it can score well by luck (**selection optimism**) | Judge the chosen cut on rows that the search did not use |
| You search on all rows, then evaluate | The feature and threshold have already seen the test labels | Run the search inside each training fold only |
| No feature has two distinct values | There is no threshold to try | `best_split` returns `None` |

Gini and entropy often choose the same cut, but not always.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> Six rows have one feature:
>
| $x$ | 2 | 4 | 4 | 5 | 7 | 9 |
| --- | --- | --- | --- | --- | --- | --- |
| label | 0 | 0 | 1 | 1 | 1 | 1 |
>
> 1. List the candidate thresholds.
> 2. Find the best cut by Gini decrease, showing every score.
> 3. Compute the information gain of that cut.
> 4. From a blank file, write `best_split` and add an `assert` for your answer to part 2.

> [!check]- Answer & Why  
> **1.** The distinct values are 2, 4, 5, 7, 9, so the thresholds are **3, 4.5, 6, 8**. The two rows with $x = 4$ cannot be separated, since any rule on $x$ treats them alike.
>
> **2.** The parent has $p = 4/6$, so $G = 4/9 \approx 0.444$.
>
| $t$ | Left labels | Right labels | Weighted child Gini | $\Delta$ |
| --- | --- | --- | --- | --- |
| 3 | 0 | 0 1 1 1 1 | $\frac56(0.32) = 0.267$ | 0.178 |
| **4.5** | 0 0 1 | 1 1 1 | $\frac36(0.444) = 0.222$ | **0.222** |
| 6 | 0 0 1 1 | 1 1 | $\frac46(0.5) = 0.333$ | 0.111 |
| 8 | 0 0 1 1 1 | 1 | $\frac56(0.48) = 0.400$ | 0.044 |
>
> **3.** The parent has $H \approx 0.918$. The left child (one third late) also has $H \approx 0.918$ and holds half the rows. The right child is pure. The gain is $0.918 - 0.459 = 0.459$ bits.
>
> **4.** Your function should pass this test:
>
> 
>
```python
x2 = np.array([[2], [4], [4], [5], [7], [9]], float)
y2 = np.array([0, 0, 1, 1, 1, 1])
dec, j, t = best_split(x2, y2)
assert j == 0 and t == 4.5 and np.isclose(dec, 2/9)
```
>
> Common bugs are building thresholds from values that still contain duplicates, forgetting the row shares, and mistaking "lowest child impurity" for "lowest sum of the two impurities".

> [!question] Transfer: a new case  
> A machine has two valves (a, b) and a warning light (c). Each is 0 or 1.
>
| a | b | c | fault |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |
>
> 1. Which feature does a greedy Gini search cut on first?
> 2. After that cut, make the best cut inside each of the two groups. What weighted Gini remains across the four groups?
> 3. Instead, cut on **a** first and then on **b** inside each group. What remains?
> 4. What do you conclude, and does standardizing the columns fix it?

> [!check]- Answer & Why  
> **1. It picks c.** Cutting on a or b leaves each side half faulty, so $\Delta = 0$. Cutting on c gives sides that are 1/4 and 3/4 faulty, each with Gini 0.375, so $\Delta = 0.125$.
>
> **2. 0.25 remains.** In each group the best next cut is on b. It makes one pure pair and one evenly mixed pair, giving $\frac12(0) + \frac12(0.5) = 0.25$. Both groups do the same.
>
> **3. 0 remains.** The first cut scores nothing, but cutting each side on b then gives four pure groups.
>
> **4.** The fault is exactly the XOR of the two valves. The light often agrees with it, so it looks best at step one and leads to a worse result after two levels of cuts. Standardizing does **not** help, because it keeps each column's order and so leaves every possible grouping unchanged. The problem lies in looking only one step ahead.

### Retention Anchors

**Procedure:** for every feature, take each midpoint between distinct values, split the rows, compute the decrease, and keep the largest.

| Trigger | Recall |
| --- | --- |
| "How mixed is this node?" | Gini $= 1 - \sum_k p_k^2$; entropy $= \sum_k p_k \log_2(1/p_k)$ |
| "How good is this cut?" | Parent impurity minus the **row-weighted** child impurity |
| "Should I standardize first?" | Not for this search, since only the order of values matters |
| "This cut scores zero" | The feature may still help in combination (XOR) |
| "This cut scores suspiciously well" | Check for leakage and for luck among many thresholds |

**Invariants**

- $\Delta \ge 0$ on the rows used to choose the cut.
- A pure node has impurity 0.
- With two labels, Gini is at most 0.5 and entropy at most 1 bit.

**Error traps**

- Taking a plain average of the two child impurities.
- Comparing a Gini score with an entropy score.
- Treating a high training $\Delta$ as evidence of performance on unseen rows.
- Assuming the best first cut leads to the best set of cuts.
