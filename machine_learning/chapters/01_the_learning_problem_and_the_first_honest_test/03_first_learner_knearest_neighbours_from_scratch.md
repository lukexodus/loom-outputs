## First Learner: k-Nearest Neighbours from Scratch

### Advance Organizer

**Goal.** By the end you can trace a k-nearest-neighbours (k-NN) prediction by hand, write vectorized `fit` and `predict` methods, and explain how $k$ and feature units change the answers.

**Refreshers**

- **Objects (ch00.it02):** `fit` stores state in an object, and `predict` uses it later.
- **Distance (ch00.it05):** Euclidean distance is the square root of the dot product of a difference vector with itself.
- **Broadcasting (ch00.it06):** NumPy can stretch length-1 axes to compare every row of one array with every row of another.
- **Loss (ch01.it02):** the mean is the best constant under squared loss, and the median under absolute loss.

**Terms for this unit**

| Term | Plain meaning |
| --- | --- |
| Query | A new input you want an answer for |
| Label / target | The known answer attached to a stored example |
| Classification | Predicting a category, such as shirt size S or L |
| Regression | Predicting a number, such as minutes |
| Neighbour | A stored example close to the query |

**When the procedure applies.** You have labelled examples, their features are numbers, and it is reasonable to believe that *examples with similar features tend to have similar answers*. That belief is an assumption. k-NN cannot create it for you.

> [!question] Entry Prediction  
> A program answers each query by copying the label of the closest stored example.
>
> 1. You ask it to label each of its own stored examples. How many will it get right, and does that show it is a good predictor?
> 2. You rewrite every person's height from centimetres to metres. Nobody changes size. Can a prediction change?

> [!check]- Answer & Why
>
> 1. Normally **all of them**, because each stored example is at distance 0 from itself. This happens even if some labels are wrong, so it shows only that the program can look up what it stored.
> 2. **Yes.** Distance adds up differences measured in your chosen units. Changing one unit changes how much that feature counts, so a different example can become closest.

### Conceptual Why + Worked Example

#### The idea: answer from nearby examples

A shop wants to suggest a shirt size. The data below are invented.

| Index | Person | Height (cm) | Weight (kg) | Size |
| --- | --- | --- | --- | --- |
| 0 | A | 168 | 66 | S |
| 1 | B | 171 | 68 | L |
| 2 | C | 174 | 66 | L |
| 3 | D | 169 | 60 | S |
| 4 | E | 165 | 63 | S |
| 5 | F | 178 | 74 | L |

The query is a customer $q = (170, 65)$.

**Distance-based prediction** means: measure how far the query is from every stored example, keep the closest ones, and combine their labels.

#### Step 1: Measure every distance

$$
d(q, x_i) = \sqrt{\sum_{j=1}^{d} (q_j - x_{ij})^2}
$$

Here $x_{ij}$ is feature $j$ of stored example $i$, and $d$ is the number of features.

| Person | Height difference² | Weight difference² | Squared distance | Rank | Size |
| --- | --- | --- | --- | --- | --- |
| A | $2^2=4$ | $(-1)^2=1$ | **5** | 1 | S |
| B | $(-1)^2=1$ | $(-3)^2=9$ | **10** | 2 | L |
| C | $(-4)^2=16$ | $(-1)^2=1$ | **17** | 3 | L |
| D | $1^2=1$ | $5^2=25$ | **26** | 4 | S |
| E | $5^2=25$ | $2^2=4$ | **29** | 5 | S |
| F | $(-8)^2=64$ | $(-9)^2=81$ | **145** | 6 | L |

**Why skip the square root?** For non-negative numbers, $a < b$ exactly when $\sqrt a < \sqrt b$. The ranking is the same, so the neighbours are the same.

#### Step 2: Choose k and combine

The number of neighbours, $k$, is a **hyperparameter**: a setting you choose before predicting, which `fit` as written here does not calculate from the data.

| $k$ | Neighbours | Votes | Prediction |
| --- | --- | --- | --- |
| 1 | A | S:1 | **S** |
| 3 | A, B, C | S:1, L:2 | **L** |
| 5 | A, B, C, D, E | S:3, L:2 | **S** |

The same data and query give different answers for different $k$.

#### Why vote, and why average?

In ch01.it02 you chose one constant $c$ with the lowest loss over all examples. k-NN does the same thing over **only the neighbours**. Write $N_k(q)$ for the indices of the $k$ nearest examples:

$$
\hat y(q) = \arg\min_c \sum_{i \in N_k(q)} L(y_i, c)
$$

- **Classes, zero-one loss** (1 if wrong, 0 if right). Choosing class $c$ costs $k - \text{count}(c)$. The cost is smallest when the count is largest, which is a **majority vote**.
- **Numbers, squared loss.** Set the derivative to zero: $-2\sum (y_i - c) = 0$, so $kc = \sum y_i$ and $c$ is the **mean**. The second derivative is $2k > 0$, so this is a minimum.

#### Step 3: Turn the trace into code

```mermaid
flowchart TD
    F["fit: store X (n,d) and y (n,)"] --> D
    Q["queries Q (m,d)"] --> D["differences (m,n,d)"]
    D --> S["square, sum over features (m,n)"]
    S --> O["sort, keep first k indices (m,k)"]
    K["k, chosen beforehand"] --> O
    O --> V["look up labels, count votes (m,classes)"]
    V --> P["predictions (m,)"]
```

Here $m$ counts queries and $n$ counts stored examples.

```python
import numpy as np

class KNNClassifier:
    def __init__(self, k):
        self.k = k                                  # chosen by you

    def fit(self, X, y):
        X, y = np.array(X, dtype=float), np.array(y)  # our own copies
        assert X.ndim == 2 and y.shape == (X.shape[0],)
        assert 1 <= self.k <= X.shape[0]
        self.X, self.y = X, y                       # learning = remembering
        return self

    def predict(self, Q):
        Q = np.array(Q, dtype=float)
        assert Q.ndim == 2 and Q.shape[1] == self.X.shape[1]
        diff = Q[:, None, :] - self.X[None, :, :]   # (m, n, d)
        d2 = (diff ** 2).sum(axis=2)                # (m, n)
        order = np.argsort(d2, axis=1, kind="stable")
        idx = order[:, :self.k]                     # (m, k)
        labels = self.y[idx]                        # (m, k)
        classes = np.unique(self.y)                 # sorted class names
        votes = (labels[:, :, None] == classes).sum(axis=1)  # (m, classes)
        return classes[np.argmax(votes, axis=1)]

X = [[168, 66], [171, 68], [174, 66], [169, 60], [165, 63], [178, 74]]
y = ["S", "L", "L", "S", "S", "L"]
q = [[170, 65]]

for k, expected in [(1, "S"), (3, "L"), (5, "S")]:
    assert KNNClassifier(k).fit(X, y).predict(q)[0] == expected
```

**Why each unfamiliar line works**

- `Q[:, None, :]` inserts a length-1 axis, so broadcasting pairs every query with every stored row.
- `argsort` returns the **indices** that would sort the distances, so they can be used to look up labels.
- `kind="stable"` keeps equal distances in their original order, so the earlier stored row wins.
- `argmax` picks the first largest count. A vote tie therefore goes to the alphabetically first class. At $k=6$ here (3 votes each), the answer is `"L"`.

These tie rules are choices. Making them explicit keeps results repeatable.

#### Step 4: Change the units

Now write height in metres. Height differences shrink by a factor of 100.

| Person | Squared distance (cm, kg) | Squared distance (m, kg) | Size |
| --- | --- | --- | --- |
| A | 5 | 1.0004 | S |
| B | 10 | 9.0001 | L |
| C | 17 | 1.0016 | L |
| D | 26 | 25.0001 | S |
| E | 29 | 4.0025 | S |

F stays farthest in both. With $k=3$, the neighbours change from **A, B, C → L** to **A, C, E → S**.

**You can watch a boundary move.** A **decision boundary** separates queries that get one class from queries that get another. Take just two stored people, (170 cm, 60 kg) S and (180 cm, 70 kg) L, with $k=1$. The boundary is where the two squared distances are equal. Expand the squares and cancel:

- In cm and kg, the boundary is $h + w = 240$, a diagonal line on which both features matter.
- In m and kg (with $H$ the height in metres), it is $w = 65.0175 - 0.01H$. This is almost flat, so it is nearly "is the weight above 65?"

**A remedy: rescale inside the training step.** Divide each feature by its standard deviation (the square root of its variance), computed from the **stored examples only**. Subtracting the mean is customary, although it cancels in every difference.

```python
X_train = np.array(X, dtype=float)
centre, spread = X_train.mean(axis=0), X_train.std(axis=0)
assert (spread > 0).all()          # a constant column would divide by zero

model = KNNClassifier(3).fit((X_train - centre) / spread, y)
pred = model.predict((np.array(q) - centre) / spread)  # reuse stored scale
assert pred[0] == "L"
```

**Why units now stop mattering:** multiplying a feature by a positive number multiplies both its differences and its standard deviation by that number, so their ratio stays the same. Scaling still involves a judgement: it treats one typical spread in height as comparable to one typical spread in weight.

#### Step 5: See how k changes flexibility

**Model flexibility** is how sharply a method's predictions can bend to follow individual stored examples.

Use one feature, with stored points at 1, 2, 3, 4, 7, 8, 9 and labels A, A, **B**, A, B, B, B.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 235" width="100%" role="img">  
<title>(svg_diagram) k-NN class regions on a line for k = 1, 3 and 7</title>  
<rect x="0" y="0" width="640" height="235" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#1a202c`">  
<text x="10" y="39">Stored points</text>  
<text x="10" y="82">k = 1</text>  
<text x="10" y="127">k = 3</text>  
<text x="10" y="172">k = 7</text>  
<g fill="`#2b6cb0`"><circle cx="127.5" cy="34" r="8" /><circle cx="182.5" cy="34" r="8" /><circle cx="292.5" cy="34" r="8" /></g>  
<g fill="`#c05621`"><rect x="229.5" y="26" width="16" height="16" /><rect x="449.5" y="26" width="16" height="16" /><rect x="504.5" y="26" width="16" height="16" /><rect x="559.5" y="26" width="16" height="16" /></g>  
<g text-anchor="middle" font-size="12"><text x="127.5" y="18">A</text><text x="182.5" y="18">A</text><text x="237.5" y="18">B</text><text x="292.5" y="18">A</text><text x="457.5" y="18">B</text><text x="512.5" y="18">B</text><text x="567.5" y="18">B</text></g>  
<g fill="`#cfe3ff`"><rect x="100" y="65" width="110" height="26" /><rect x="265" y="65" width="110" height="26" /><rect x="100" y="110" width="220" height="26" /></g>  
<g fill="`#ffd9b3`"><rect x="210" y="65" width="55" height="26" /><rect x="375" y="65" width="220" height="26" /><rect x="320" y="110" width="275" height="26" /><rect x="100" y="155" width="495" height="26" /></g>  
<g text-anchor="middle"><text x="155" y="83">A</text><text x="237.5" y="83">B</text><text x="320" y="83">A</text><text x="485" y="83">B</text><text x="210" y="128">A</text><text x="457.5" y="128">B</text><text x="347.5" y="173">B</text></g>  
<line x1="100" y1="198" x2="595" y2="198" stroke="`#1a202c`" stroke-width="1.5" />  
<g text-anchor="middle" font-size="12"><text x="127.5" y="216">1</text><text x="182.5" y="216">2</text><text x="237.5" y="216">3</text><text x="292.5" y="216">4</text><text x="347.5" y="216">5</text><text x="402.5" y="216">6</text><text x="457.5" y="216">7</text><text x="512.5" y="216">8</text><text x="567.5" y="216">9</text></g>  
</g>  
</svg>

| $k$ | Boundaries | Stored points labelled correctly |
| --- | --- | --- |
| 1 | 2.5, 3.5, 5.5 | 7 of 7 |
| 3 | 4.5 | 6 of 7 |
| 7 | none (always B) | 4 of 7 |

The **training score** is the fraction of stored examples whose labels the model reproduces.

**Refuting "k = 1 is best because it scores highest."** If no two identical inputs carry different labels, each stored point's nearest neighbour is itself (or an identical copy), so $k=1$ scores 100%. It would do so even if every label came from a coin toss.

The B at position 3 might be a real pocket of B, or a recording mistake. If it is a mistake, $k=1$ gives wrong answers to nearby queries. If it is real, $k=3$ misses it. **The training score cannot tell you which.**

**The trade behind k.** Suppose the neighbours' numeric targets vary independently, each with variance $\sigma^2$. Their mean then has variance $\sigma^2/k$, so a larger $k$ gives steadier predictions. But a larger $k$ also reaches farther away, where the typical answer may differ, which can add bias. A small $k$ is more flexible and more sensitive to individual examples. A large $k$ is less flexible and can erase real local patterns.

### Faded Example

Estimate delivery minutes from distance (km) and number of items. The query is $(3, 4)$ and $k=3$.

| Order | Distance (km) | Items | Minutes | Squared distance |
| --- | --- | --- | --- | --- |
| P1 | 2 | 4 | 20 | 1 |
| P2 | 3 | 7 | 35 | 9 |
| P3 | 5 | 5 | 31 | ___ |
| P4 | 7 | 4 | 44 | ___ |

> [!question] Fill the missing steps
>
> 1. Complete the two squared distances.
> 2. Name the three neighbours and compute the prediction.
> 3. Fill the four blanks in the code.
> 4. Convert distance to **metres**. What happens to the predictions for $k=3$ and for $k=1$?
>
> 
>
```python
class KNNRegressor:
    def __init__(self, k):
        self.k = k
    def fit(self, X, y):
        self.X = np.array(X, dtype=float)
        self.y = np.array(y, dtype=float)
        return self
    def predict(self, Q):
        Q = np.array(Q, dtype=float)
        diff = ______________________
        d2 = (diff ** 2).sum(axis=____)
        idx = np.argsort(d2, axis=1, kind="stable")[:, :____]
        return self.y[idx].______
```

> [!check]- Answer & Why
>
> 1. P3: $2^2+1^2=5$. P4: $4^2+0^2=16$.
> 2. P1, P3, P2. The prediction is $(20+31+35)/3 = 86/3 \approx 28.67$ minutes. The mean minimises squared loss over these three.
> 3. The blanks are:
>    - `Q[:, None, :] - self.X[None, :, :]`, which pairs each query with each stored row.
>    - `2`, which sums across features.
>    - `self.k`, which keeps the nearest $k$.
>    - `mean(axis=1)`, which averages within each query.
> 4. The squared distances become P1: 1,000,000; P2: 9; P3: 4,000,001; P4: 16,000,000. For $k=3$ the **set** is still P2, P1, P3, so the mean is unchanged. For $k=1$ the neighbour changes from P1 to P2, and the prediction from 20 to 35. A unit change *can* change an answer, but does not have to.

### Boundary Conditions & Failure Modes

#### Many irrelevant features

Suppose one feature is useful. The query has value 0, stored example P (class A) has value 1, and R (class B) has value 5. Their squared distances are 1 and 25, so P is clearly closer.

Now add 1,000 meaningless 0/1 features, all 0 for the query. If P happens to have 515 ones and R has 478, the totals become:

- P: $1 + 515 = 516$
- R: $25 + 478 = 503$

**R is now "closer"** purely because of irrelevant values.

More generally, if each of $d$ independent features adds a random amount to squared distance, with the same distribution for each, the total's mean grows like $d$ but its standard deviation grows like $\sqrt d$. The relative spread shrinks like $1/\sqrt d$, so near and far points look increasingly alike. You can observe this:

```python
rng = np.random.default_rng(0)
for d in [2, 10, 100, 1000]:
    points, query = rng.random((500, d)), rng.random(d)
    dist = np.sqrt(((points - query) ** 2).sum(axis=1))
    print(d, dist.max() / dist.min())   # watch the ratio move toward 1
```

This does **not** mean every dataset with many columns fails. Columns that carry related, useful information can behave much better than independent random ones.

#### Other limits

| Situation | What goes wrong | What to check |
| --- | --- | --- |
| $k = n$ | Every query gets the overall majority class (or mean), which is the baseline predictor | Compare smaller $k$ values against this |
| One class is much more common | A large $k$ can outvote the rare class | Count labels and inspect neighbours |
| Query far from all data | An answer still appears, with no warning | Look at the nearest distance |
| Regression beyond observed targets | A mean of targets cannot exceed their maximum or fall below their minimum | Do not expect trends to continue |
| Arbitrary codes such as ID numbers | Numeric closeness has no meaning | Remove them |
| A feature known only after the outcome | The model uses information it will not have | Apply prediction-time availability |
| Large data | The code builds $m \times n \times d$ differences | Predict queries in batches |

For scale: 1,000 queries, 100,000 stored rows and 20 features make $2 \times 10^9$ differences, about 16 GB as 64-bit numbers.

With only **one** feature, a positive unit conversion multiplies every distance equally, so the neighbours do not change. The unit problem comes from changing features **relative to each other**.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Build and trace (close the worked code first)  
> A fish classifier uses length (cm) and mass (kg). The query is $(30, 1.0)$.
>
| Length | Mass | Species |
| --- | --- | --- |
| 31 | 1.8 | P |
| 33 | 1.1 | Q |
| 28 | 1.6 | P |
| 36 | 1.0 | Q |
| 30 | 2.5 | Q |
>
> 1. By hand, predict for $k=1$ and $k=3$.
> 2. Convert mass to grams and repeat.
> 3. What does $k=5$ predict for *any* query, and what is its training score?
> 4. From an empty file, write `KNNClassifier` with `fit` and `predict`. Use asserts to confirm your four answers from parts 1 and 2.

> [!check]- Answer & Why
>
> 1. In cm and kg, the squared distances in table order are 1.64, 9.01, 4.36, 36, 2.25. The order is rows 1, 5, 3. So $k=1$ gives **P**, and $k=3$ (P, Q, P) gives **P**.
> 2. In cm and g, they are 640,001; 10,009; 360,004; 36; 2,250,000. The order is rows 4, 2, 3. So $k=1$ gives **Q**, and $k=3$ (Q, Q, P) gives **Q**. Mass now dominates.
> 3. All five points vote: Q has 3 and P has 2, so it **always predicts Q**. Its training score is 3/5.
> 4. Compare your code with Step 3, then run:
>
> 
>
```python
X = np.array([[31,1.8],[33,1.1],[28,1.6],[36,1.0],[30,2.5]])
y = ["P","Q","P","Q","Q"]
for factor, expected in [(1, "P"), (1000, "Q")]:
    units = np.array([1, factor])
    for k in [1, 3]:
        model = KNNClassifier(k).fit(X * units, y)
        assert model.predict(np.array([[30, 1.0]]) * units)[0] == expected
```

> [!question] B. Transfer to a new loss  
> Three neighbours have targets 20, 31 and 95. You want the prediction that minimises **absolute** loss on them. What do you return, and how would you change the regressor?

> [!check]- Answer & Why  
> Return the **median, 31**, using `np.median(self.y[idx], axis=1)`. The mean is about 48.67 and is pulled strongly toward 95. The neighbours are found the same way. Only the rule for combining their targets changes, because the loss changed.

> [!question] C. Audit a proposal  
> A library wants to predict whether a book will be returned late. Its features are loan length allowed (days), number of books borrowed, member ID (for example 10482), and number of days the book ended up overdue. A colleague says, "$k=1$ scores 100% on the stored loans, so ship it." Find three problems.

> [!check]- Answer & Why
>
> 1. **Days overdue is known only after the outcome.** It reveals the answer and is unavailable when the loan is made.
> 2. **Member ID is an arbitrary code.** Its large numeric differences can dominate the distance even though closeness between IDs means nothing here.
> 3. **The 100% score is expected by construction.** Each stored loan can retrieve itself, so the score does not show how well new loans are predicted.
>
> After removing the two bad features, the remaining ones still need sensible scales. Identical inputs with different outcomes could then occur.

### Retention Anchors

**Decision triggers**

- "Similar inputs should have similar answers" → consider k-NN.
- Features in different units → decide on scaling before trusting distances.
- Many columns → ask which ones are actually relevant.

**Invariants**

- `fit` stores the data, and `predict` does the distance work.
- Shapes go $(m,n,d) \to (m,n) \to (m,k)$, then to one answer per query.
- Any scaling numbers come from stored training data and are reused on queries.

**Error traps**

- "$k=1$ scored 100%, so it is best." It can look itself up.
- "Units are only labels." They set how much each feature counts.
- "A prediction came out, so it is reliable." k-NN answers even meaningless queries.

**Next:** the $k=1$ puzzle leaves a question open. How do you measure performance on examples the model has not stored? Unit ch01.it04 takes that up.
