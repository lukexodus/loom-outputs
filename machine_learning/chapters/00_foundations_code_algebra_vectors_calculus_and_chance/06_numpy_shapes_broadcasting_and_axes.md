## NumPy Shapes, Broadcasting and Axes

### Advance Organizer

**Goal:** predict the shape of a NumPy result *before* running the code, and replace a loop with one whole-array expression that gives the same answer.

**You already have:** functions with a clear input and output contract, loops that build up a total, a vector as one data row, and the Euclidean distance between two rows.

**Use this procedure when** you apply the same arithmetic to many rows or columns of numbers.

**Words used below:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **array** | NumPy's grid of numbers | `np.array([1, 2, 3])` |
| **shape** | the length of the array in each direction | `(3,)` or `(3, 2)` |
| **axis** | one of those directions, numbered from 0 | rows are axis 0 in a table |

`(3,)` means one direction holding 3 numbers. The comma is how Python writes a list of shape lengths with only one entry. `(3, 1)` means two directions: 3 rows and 1 column.

> [!question] Entry Prediction  
> The predictions below match the targets exactly, so the error should be zero. What two things get printed?
>
> 
>
```python
import numpy as np
target = np.array([1, 2, 3])        # shape (3,)
pred = np.array([[1], [2], [3]])    # shape (3, 1)
diff = pred - target
print(diff.shape)
print((diff ** 2).mean())           # square each entry, then average
```

> [!check]- Answer & Why  
> It prints `(3, 3)` and `1.3333333333333333`.
>
> NumPy did not pair the first prediction with the first target only. It subtracted **every** target from **every** prediction:
>
|  | target 1 | target 2 | target 3 |
| --- | --- | --- | --- |
| pred 1 | 0 | −1 | −2 |
| pred 2 | 1 | 0 | −1 |
| pred 3 | 2 | 1 | 0 |
>
> The squares add to 12, and $12/9 = 4/3$. There is no error message, yet the reported score is wrong. The broadcasting rule below explains why.

### Conceptual Why + Worked Example

#### Idea 1: Shape and axis

```python
X = np.array([[4, 5],
              [1, 1],
              [7, 9]])
```

`X.shape` is `(3, 2)`: 3 data rows, each with 2 measurements. `X.ndim` is the number of axes, here 2.

`X[2, 1]` is row 2, column 1 (counting from 0), which is `9`. `X[2]` is the whole row `[7, 9]`, with shape `(2,)`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 250" role="img" aria-label="Axes and sums of a 3 by 2 array (svg_diagram)" width="100%">  
<title>Axes and sums of a 3 by 2 array (svg_diagram)</title>  
<rect x="0" y="0" width="440" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="220" y="18" font-weight="bold">Which direction gets collapsed? (svg_diagram)</text>  
<text x="230" y="45">axis 1: across columns (length 2)</text>  
<line x1="150" y1="57" x2="302" y2="57" stroke="`#1d4ed8`" stroke-width="2" />  
<polygon points="310,57 300,52 300,62" fill="`#1d4ed8`" />  
<line x1="135" y1="70" x2="135" y2="182" stroke="`#b45309`" stroke-width="2" />  
<polygon points="135,190 130,180 140,180" fill="`#b45309`" />  
<text x="70" y="120">axis 0:</text>  
<text x="70" y="137">down rows</text>  
<text x="70" y="154">(length 3)</text>  
<g fill="none" stroke="`#111111`">  
<rect x="150" y="70" width="80" height="40" /><rect x="230" y="70" width="80" height="40" />  
<rect x="150" y="110" width="80" height="40" /><rect x="230" y="110" width="80" height="40" />  
<rect x="150" y="150" width="80" height="40" /><rect x="230" y="150" width="80" height="40" />  
</g>  
<text x="190" y="95">4</text><text x="270" y="95">5</text>  
<text x="190" y="135">1</text><text x="270" y="135">1</text>  
<text x="190" y="175">7</text><text x="270" y="175">9</text>  
<text x="375" y="60">sum(axis=1)</text>  
<g fill="`#dbeafe`" stroke="`#1d4ed8`">  
<rect x="345" y="72" width="60" height="36" /><rect x="345" y="112" width="60" height="36" /><rect x="345" y="152" width="60" height="36" />  
</g>  
<text x="375" y="95">9</text><text x="375" y="135">2</text><text x="375" y="175">16</text>  
<g fill="`#fef3c7`" stroke="`#b45309`">  
<rect x="160" y="202" width="60" height="36" /><rect x="240" y="202" width="60" height="36" />  
</g>  
<text x="190" y="225">12</text><text x="270" y="225">15</text>  
<text x="75" y="225">sum(axis=0)</text>  
</g>  
</svg>

#### Idea 2: Vectorized reduction

A **vectorized** expression works on a whole array at once, with no Python loop written by you. A **reduction** combines many numbers into fewer.

**The axis you name is the one that disappears.**

| Expression (`X` is `(3, 2)`) | Result | Shape |
| --- | --- | --- |
| `X.sum(axis=0)` | `[12, 15]`, one per column | `(2,)` |
| `X.sum(axis=1)` | `[9, 2, 16]`, one per row | `(3,)` |
| `X.sum()` | `27`, everything | `()`, a single number |
| `X.sum(axis=1, keepdims=True)` | `[[9], [2], [16]]` | `(3, 1)` |

`keepdims=True` keeps the collapsed axis with length 1. `mean` (average), `max` and `min` take `axis` the same way. So do `argmax` and `argmin`, which return the *position* of the largest or smallest value.

Ordinary arithmetic such as `X ** 2` or `X * X` is not a reduction. It works entry by entry and keeps the shape.

#### Idea 3: The broadcasting rule

**Broadcasting** is how NumPy does arithmetic on arrays whose shapes differ:

1. Write the two shapes one under the other, **aligned at the right**.
2. Treat a missing position on the left as length 1.
3. At each position, the lengths must be equal, or one of them must be 1. Otherwise NumPy raises `ValueError`.
4. A length-1 axis is reused as many times as needed to match the other length.

For `X - q`, where `q` has shape `(2,)`:

|  | left position | right position |
| --- | --- | --- |
| `X` | 3 | 2 |
| `q` | (1) | 2 |
| result | **3** | **2** |

So the same `q` is subtracted from every row.

For the entry problem, `pred - target`:

|  | left position | right position |
| --- | --- | --- |
| `pred` | 3 | 1 |
| `target` | (1) | 3 |
| result | **3** | **3** |

This refutes a common belief: **`(3,)` and `(3, 1)` are not interchangeable.** They can hold the same numbers and still behave differently.

A related tool: `reshape` keeps the values and changes the shape. `pred.reshape(-1)` turns `(3, 1)` into `(3,)`. The `-1` means "work out this length for me".

#### Worked example: from loop to one expression

**Task:** find the distance from a query row `q` to every row of `X`.

$$
d_i = \sqrt{\sum_{j=0}^{1} (X_{ij} - q_j)^2}
$$

Here $i$ picks the row and $j$ picks the column. The sum runs over $j$, so we reduce **axis 1**. There is one answer for each $i$, so **axis 0 survives**.

```python
import numpy as np

X = np.array([[4, 5], [1, 1], [7, 9]])   # (3, 2)
q = np.array([1, 1])                     # (2,)

def distances_loop(X, q):
    out = np.zeros(X.shape[0])           # 3 zeros, one slot per row
    for i in range(X.shape[0]):          # each row
        total = 0
        for j in range(X.shape[1]):      # each column
            total = total + (X[i, j] - q[j]) ** 2
        out[i] = np.sqrt(total)
    return out

def distances_vec(X, q):
    assert X.ndim == 2 and q.shape == (X.shape[1],)   # contract
    diff = X - q                  # (3,2) with (2,) -> (3,2): q reused per row
    squared = diff ** 2           # (3,2): entry by entry
    totals = squared.sum(axis=1)  # (3,):  replaces the inner loop over j
    return np.sqrt(totals)        # (3,):  one distance per row

result = distances_vec(X, q)
assert result.shape == (3,)                          # check shape
assert np.allclose(result, distances_loop(X, q))     # check against the loop
assert np.allclose(result, [5, 0, 10])               # check against hand work
```

`np.allclose` means "equal apart from tiny rounding differences".

| row | `diff` | `squared` | `totals` | distance |
| --- | --- | --- | --- | --- |
| 0 | `[3, 4]` | `[9, 16]` | 25 | 5 |
| 1 | `[0, 0]` | `[0, 0]` | 0 | 0 |
| 2 | `[6, 8]` | `[36, 64]` | 100 | 10 |

```mermaid
flowchart LR
    X["X (3,2)"] --> D["diff = X - q (3,2)"]
    Q["q (2,)"] --> D
    D --> S["squared (3,2)"]
    S --> T["sum over axis 1 (3,)"]
    T --> R["square root (3,)"]
```

The loops still happen, but inside NumPy's compiled code, which is usually much faster for large arrays.

#### Idea 4: Seeded random generator

Experiments often need random numbers, for example to make practice data. A **random generator** is an object that produces a sequence of random-looking numbers. The **seed** is the number that fixes where that sequence starts. Like any instance, the generator stores state: each draw moves it forward.

```python
a = np.random.default_rng(7)    # seed 7
b = np.random.default_rng(7)    # same seed

first_a = a.random(3)           # 3 numbers, each in [0, 1)
first_b = b.random(3)
second_a = a.random(3)          # a has moved on

assert np.array_equal(first_a, first_b)        # same seed, same calls
assert not np.array_equal(first_a, second_a)   # next part of the sequence
```

`np.array_equal` is true only when both shape and values match. Seeding lets someone else rerun your experiment and check your numbers.

### Faded Example

**Task:** *centre* data, meaning subtract each column's average. The averages must be learned from training rows only, then reused on new rows. This is your fit/predict separation, with `transform` in the predict role.

Fill in the three blanks, then predict `out` and its shape.

> [!question] Faded Step
>
> 
>
```python
class Centerer:
    def fit(self, X_train):
        self.mean = X_train.mean(axis=____)     # blank 1
        return self

    def transform(self, X):
        assert self.mean.shape == (____,)       # blank 2
        return ____                             # blank 3

X_train = np.array([[1, 10], [3, 20], [5, 30]])
X_new = np.array([[3, 20], [7, 0]])
out = Centerer().fit(X_train).transform(X_new)
```

> [!check]- Answer & Why
>
> 1. `axis=0`. We want one average per column, so the rows must collapse. The stored mean is `[3, 20]`.
> 2. `X.shape[1]`. New data may have any number of rows but needs the same number of columns.
> 3. `X - self.mean`. Shapes `(2, 2)` and `(2,)` give `(2, 2)`, reusing the stored mean on each row.
>
> `out` is `[[0, 0], [4, -20]]`.
>
> If `transform` recomputed the average from `X_new`, it would use `[5, 10]` and return `[[-2, 10], [2, -10]]`. The shape would still be correct, but new data would have changed the rule learned in training. A later evaluation on those rows would not be honest.

### Boundary Conditions & Failure Modes

**"It ran, so the shapes are right" is false.** NumPy checks only the broadcasting rule. It does not know what you meant.

**1. A square table can hide a wrong shape.** Suppose you want to subtract each *row's* average:

```python
S = np.array([[1, 3],
              [10, 30]])
S - S.mean(axis=1)                  # runs: [[-1, -17], [8, 10]]  WRONG
S - S.mean(axis=1, keepdims=True)   # runs: [[-1, 1], [-10, 10]]  intended
```

The averages `[2, 20]` have shape `(2,)`, so they line up with **columns**. With a `(3, 2)` table, the same mistake raises `ValueError`. Test with unequal row and column counts so this kind of bug is visible.

**2. Check shapes before values.** `np.allclose` also broadcasts, so it can compare arrays of different shapes without complaint. Guard the entry problem like this:

```python
def mean_squared_error(target, pred):    # average of squared differences
    assert target.ndim == 1
    assert pred.shape == target.shape    # stops (3,1) against (3,)
    return ((pred - target) ** 2).mean()
```

**3. Broadcasting can exhaust memory.** With 100,000 predictions, the `(n, 1)` with `(n,)` mistake asks for $10^{10}$ entries. At 8 bytes each, that is about 80 GB.

**4. Not every loop converts directly.** If each step needs the previous step's result, entry-by-entry arithmetic cannot replace it. NumPy has special functions for some such cases.

**5. A seed has limits.** Repeating results requires the same calls in the same order. NumPy does not guarantee identical sequences across versions, so record the version too. A repeatable result can still be wrong or lucky.

### Exit Check (Unassisted Problem & Transfer)

Work on paper first, then run your code.

> [!question] Problem 1: Predict  
> `np.zeros` and `np.ones` make arrays of the given shape filled with 0 or 1.
>
> 
>
```python
A = np.zeros((4, 3))
b = np.ones(3)
c = np.ones(4)
d = np.ones((4, 1))
```
>
> Give the shape, or say "error": (a) `A + b` (b) `A + c` (c) `A + d` (d) `c + d` (e) `A.sum(axis=0)` (f) `A.sum(axis=1, keepdims=True)` (g) `A.mean()`
>
> (h) Which of `p`, `r`, `s` are equal?
>
> 
>
```python
rng = np.random.default_rng(3)
p = rng.random(4)
r = rng.random(4)
s = np.random.default_rng(3).random(4)
```

> [!check]- Answer & Why
>
> - (a) `(4, 3)`: the right-hand lengths are both 3.
> - (b) Error: aligned at the right, 3 meets 4, and neither is 1.
> - (c) `(4, 3)`: the length 1 is reused across 3 columns.
> - (d) `(4, 4)`: `(4,)` is read as `(1, 4)`, combined with `(4, 1)`.
> - (e) `(3,)`: axis 0 disappears.
> - (f) `(4, 1)`: axis 1 stays with length 1.
> - (g) `()`: no axis named, so all axes collapse.
> - (h) `p` equals `s`, because both are the first draw from seed 3. `r` is the second draw.

> [!question] Problem 2: Write it  
> Write `row_scores(X, u)` with no loop. It returns the dot product of every row of `X` with `u`. Include a shape check. Then find the position of the highest-scoring row.
>
> 
>
```python
X = np.array([[2, 1], [0, 3], [4, 4]])
u = np.array([1, 2])
```

> [!check]- Answer & Why
>
> 
>
```python
def row_scores(X, u):
    assert X.ndim == 2 and u.shape == (X.shape[1],)
    return (X * u).sum(axis=1)

scores = row_scores(X, u)
assert scores.shape == (3,)
assert np.array_equal(scores, [4, 6, 12])
assert scores.argmax() == 2
```
>
> A dot product multiplies matching positions, then adds. `X * u` does the multiplying for all rows at once, giving `(3, 2)`. Summing axis 1 does the adding within each row. Using `axis=0` would mix different rows and return 2 numbers.

> [!question] Transfer: every point against every centre  
> Without loops, build a table `D` of shape `(3, 2)`, where `D[i, k]` is the distance from point `i` to centre `k`. Then find the nearest centre for each point.
>
> 
>
```python
X = np.array([[4, 5], [1, 1], [7, 9]])   # 3 points
C = np.array([[1, 1], [4, 5]])           # 2 centres
```
>
> Hint: arrays may have three axes, and the same rule applies. Consider `X.reshape(3, 1, 2)`.
>
> Also explain why plain `X - C` is unsafe, even if it had run for some other number of centres.

> [!check]- Answer & Why
>
> 
>
```python
diff = X.reshape(3, 1, 2) - C            # (3, 2, 2)
D = np.sqrt((diff ** 2).sum(axis=2))     # (3, 2)
nearest = D.argmin(axis=1)               # (3,)

assert D.shape == (3, 2)
assert np.allclose(D, [[5, 0], [0, 5], [10, 5]])
assert np.array_equal(nearest, [1, 0, 1])
```
>
|  | point axis | centre axis | measurement axis |
| --- | --- | --- | --- |
| reshaped `X` | 3 | 1 | 2 |
| `C` | (1) | 2 | 2 |
| result | **3** | **2** | **2** |
>
> The added length-1 axis tells NumPy to pair each point with every centre. Axis 2 is summed because distance adds over measurements. `argmin(axis=1)` searches across centres, leaving one answer per point.
>
> Plain `X - C` compares `(3, 2)` with `(2, 2)` and fails, since 3 meets 2. With exactly 3 centres it would **run**, but pair point 0 only with centre 0, point 1 only with centre 1, and so on.

### Retention Anchors

**Decision triggers**

| When you want to... | Reach for... |
| --- | --- |
| get one answer per column | reduce with `axis=0` |
| get one answer per row | reduce with `axis=1` |
| use a row summary on that same row | `keepdims=True` |
| replace a sum over $j$ | reduce the axis that $j$ indexes |
| compare every item with every other | add a length-1 axis, then broadcast |

**Invariants**

- The named axis disappears, unless `keepdims=True` keeps it at length 1.
- Broadcasting aligns shapes from the **right**.
- Before trusting a result: predict the shape, assert it, then check values on a small hand-worked case.

**Error traps**

- `(n,)` combined with `(n, 1)` gives `(n, n)`.
- No error message does not mean the answer is correct.
- Square test data can hide axis mistakes.
- A second draw from one generator does not repeat the first.
