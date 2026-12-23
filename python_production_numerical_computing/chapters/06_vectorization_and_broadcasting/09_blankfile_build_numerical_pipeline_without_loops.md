## Blank-File Build: Numerical Pipeline Without Loops

The code and results below were run with Python 3.12.3 and NumPy 2.5.4. Timings depend on the machine.

### Advance Organizer

**Goal.** From a blank file, write a typed, tested module that does three jobs on a table of numbers with no element-by-element loops:

1. **Standardize** each column, which means rewriting each value as "how many standard deviations above or below its column's mean".
2. Compute a **weighted score** for each row: multiply each value by its column's importance (its **weight**), then add.
3. Find each row's **nearest neighbour**, which is the other row most similar to it.

A chain of steps like this, where one output feeds the next, is called a **pipeline**.

**When this applies.** Rows are items, columns are numeric measurements, and the columns use different units or scales.

**Your learning arc.** You can already write each operation. The new work is choosing the right axis and joining the steps. We need column statistics first, because scores and distances are both built from standardized values.

**Refreshers**

- Conditional and ordering operations: `np.where` chooses per element, and `argsort` returns the indices that would sort an array.
- Matrix multiplication: `@` multiplies matching values and adds them.
- Numerical correctness: compare floats with a tolerance, check for NaN, and seed random data.
- Loop-free grids: `np.newaxis` adds a size-1 axis, which broadcasting can then stretch.

**One new term: distance.** Take two rows, `(0, 0)` and `(3, 4)`. The differences are 3 and 4. Square and add them to get 25, the **squared distance**. Its square root, 5, is the **distance**. A smaller squared distance always means a smaller distance, so finding the nearest row needs no square root.

> [!question] Readiness check  
> `X` has shape `(4, 3)`. What are the shapes of `X.mean(axis=0)` and `X - X.mean(axis=0)`?

> [!check]- Answer & Why  
> `(3,)` and `(4, 3)`. Axis 0 (rows) collapses, leaving one mean per column. Shapes are compared from the right, so the 3 matches the columns and the means are reused for all 4 rows.

### Entry Prediction

Four students, three measurements each:

| Row | Quiz points | Reading minutes | Sessions attended |
| --- | --- | --- | --- |
| 0 | 3 | 360 | 40 |
| 1 | 9 | 520 | 40 |
| 2 | 11 | 480 | 60 |
| 3 | 17 | 640 | 60 |

> [!question] Predict before reading on  
> You run `G = (X - X.mean()) / X.std()`, with no `axis`.
>
> 1. Will every column of `G` have mean 0?
> 2. Will the nearest neighbours differ from those found in the raw table?

> [!check]- Answer & Why  
> **No to both.**
>
> 1. `X.mean()` averages all 12 cells into one number, about 186.67. The column means of `G` are about `[-0.77, 1.36, -0.60]`.
> 2. Raw and `G` both give neighbours `[2, 2, 1, 1]`. Subtracting one number from every cell cancels out in row differences. Dividing every cell by one number shrinks all distances equally. The order cannot change.
>
> Reading minutes still dominates, only because its numbers are large. **This refutes "one global mean standardizes every column."**

### Conceptual Why + Worked Example

#### 1. One column by hand

As in the sum, mean, and spread lesson, take the quiz column. Its sum is 40, so its mean is 10.

| Value | Deviation | Squared | Standardized |
| --- | --- | --- | --- |
| 3 | −7 | 49 | −1.4 |
| 9 | −1 | 1 | −0.2 |
| 11 | 1 | 1 | 0.2 |
| 17 | 7 | 49 | 1.4 |

The squares total 100. Divided by 4 that is 25, so the standard deviation is 5. Each standardized value (also called a **z-score**) is:

$$
z = \frac{\text{value} - \text{column mean}}{\text{column std}}
$$

This is **column standardization**: every column gets its own mean and its own std. Afterwards each non-constant column has mean 0 and std 1, so no column dominates just because of its units.

#### 2. The loop-to-array translation workflow

1. Write a tiny, slow **loop reference**: plain code you can check by eye.
2. Write down the input and output shapes.
3. Ask what each loop index does.
4. Translate one loop at a time, predicting each shape.
5. Assert that both versions agree on non-square data. Only then time them.

Step 3 uses this table:

| In the loop you see | Array move | Effect on shape |
| --- | --- | --- |
| Same index reads input and writes output | Element-wise operator | Axis kept |
| `total += ...` over an index | `sum` or `mean` on that axis | Axis disappears |
| One value per column, reused on every row | Broadcast `(d,)` against `(n, d)` | Stretched |
| Two indices over the same rows | `np.newaxis` twice | Becomes `(n, n, ...)` |
| "Best so far" tracking | `argmin` or `argmax` | Axis disappears |
| Skip when `k == i` | Set the diagonal to infinity | Unchanged |

Here `n` is the number of rows and `d` the number of columns. `argmin` is the partner of `argmax`: it gives the position of the smallest value. **Infinity** (`np.inf`) is a float larger than every finite number.

> [!question] Checkpoint  
> A loop computes `total += X[i, j] * w[j]` over `j`, for every `i`. Which array operation replaces it, and what shape results?

> [!check]- Answer & Why  
> `X @ w`, shape `(n,)`. Index `j` is multiplied and accumulated, so that axis disappears. Index `i` appears in the output, so it stays.

#### 3. Write the tests first: `test_pipeline.py`

`dtype=np.float64` stores the table as floats. In the loop, `float("inf")` is plain Python's infinity.

```python
import numpy as np
import pytest

from pipeline import (
    FloatArray,
    nearest_neighbour,
    standardize,
    weighted_scores,
)

X: FloatArray = np.array(
    [[3, 360, 40], [9, 520, 40], [11, 480, 60], [17, 640, 60]],
    dtype=np.float64,
)

def standardize_loop(X: FloatArray) -> FloatArray:
    """Slow, plain reference. Assumes no constant column."""
    n, d = X.shape
    out = np.zeros((n, d))
    for j in range(d):
        total = 0.0
        for i in range(n):
            total += X[i, j]
        mean = total / n
        squares = 0.0
        for i in range(n):
            squares += (X[i, j] - mean) ** 2
        std = (squares / n) ** 0.5
        for i in range(n):
            out[i, j] = (X[i, j] - mean) / std
    return out

def nearest_loop(Z: FloatArray) -> list[int]:
    """Slow, plain reference for nearest_neighbour."""
    n, d = Z.shape
    out = []
    for i in range(n):
        best = float("inf")
        winner = -1
        for k in range(n):
            if k != i:
                total = 0.0
                for j in range(d):
                    total += (Z[i, j] - Z[k, j]) ** 2
                if total < best:
                    best = total
                    winner = k
        out.append(winner)
    return out

def test_standardize_matches_loop() -> None:
    np.testing.assert_allclose(standardize(X), standardize_loop(X))

def test_scores() -> None:
    scores = weighted_scores(standardize(X), np.array([0.5, 0.3, 0.2]))
    np.testing.assert_allclose(scores, [-1.32, -0.24, 0.24, 1.32])

def test_neighbours() -> None:
    got = nearest_neighbour(standardize(X))
    np.testing.assert_array_equal(got, [1, 0, 3, 2])

def test_neighbours_match_loop() -> None:
    Z = np.random.default_rng(0).normal(size=(7, 3))
    np.testing.assert_array_equal(nearest_neighbour(Z), nearest_loop(Z))

def test_constant_column_becomes_zero() -> None:
    Z = standardize(np.array([[0.1, 1.0], [0.1, 2.0], [0.1, 3.0]]))
    np.testing.assert_array_equal(Z[:, 0], [0.0, 0.0, 0.0])

def test_input_is_not_changed() -> None:
    before = X.copy()
    standardize(X)
    np.testing.assert_array_equal(X, before)

@pytest.mark.parametrize(
    "bad",
    [np.zeros(3), np.zeros((0, 3)), np.array([[1.0, np.nan]])],
)
def test_bad_tables_are_rejected(bad: FloatArray) -> None:
    with pytest.raises(ValueError):
        standardize(bad)

def test_wrong_weight_count() -> None:
    with pytest.raises(ValueError):
        weighted_scores(X, np.array([1.0, 2.0]))

def test_one_row_has_no_neighbour() -> None:
    with pytest.raises(ValueError):
        nearest_neighbour(np.zeros((1, 3)))
```

#### 4. Write the module: `pipeline.py`

Two design choices are made here. The std divides by `n` (NumPy's default). A **constant column** (every value equal) becomes all zeros, because it cannot tell rows apart.

`np.isfinite` marks values that are neither NaN nor infinite, and `.all()` asks whether every mark is True. `np.intp` is NumPy's integer type for indices.

```python
"""Loop-free standardization, weighted scoring, and nearest neighbours."""

import numpy as np
from numpy.typing import NDArray

FloatArray = NDArray[np.float64]
IntArray = NDArray[np.intp]

def check_table(X: FloatArray) -> None:
    """Reject input the arithmetic cannot handle."""
    if X.ndim != 2:
        raise ValueError(f"expected 2 axes, got shape {X.shape}")
    if X.shape[0] == 0 or X.shape[1] == 0:
        raise ValueError(f"empty table, shape {X.shape}")
    if not np.isfinite(X).all():
        raise ValueError("table contains NaN or infinity")

def standardize(X: FloatArray) -> FloatArray:
    """Give each column mean 0 and std 1; constant columns become 0."""
    check_table(X)                             # X: (n, d)
    constant = X.max(axis=0) == X.min(axis=0)  # (d,)
    mean = X.mean(axis=0)                      # (d,)
    std = X.std(axis=0)                        # (d,)
    safe_std = np.where(constant, 1.0, std)    # (d,)
    Z = (X - mean) / safe_std                  # (n, d)
    return np.where(constant, 0.0, Z)          # (n, d)

def weighted_scores(Z: FloatArray, weights: FloatArray) -> FloatArray:
    """Return one weighted total per row."""
    check_table(Z)
    if weights.shape != (Z.shape[1],):
        raise ValueError(f"need {Z.shape[1]} weights, got {weights.shape}")
    return Z @ weights                         # (n, d) @ (d,) -> (n,)

def nearest_neighbour(Z: FloatArray) -> IntArray:
    """For each row, return the index of the closest OTHER row."""
    check_table(Z)
    n = Z.shape[0]
    if n < 2:
        raise ValueError("need at least 2 rows")
    diff = Z[:, np.newaxis, :] - Z[np.newaxis, :, :]  # (n, n, d)
    d2 = (diff**2).sum(axis=2)                        # (n, n)
    rows = np.arange(n)                               # (n,)
    d2[rows, rows] = np.inf                           # block self-matches
    return d2.argmin(axis=1)                          # (n,)
```

#### 5. Why each shape is what it is

```mermaid
flowchart TD
    X["X (4,3)"] -->|"axis=0 collapses rows"| S["mean (3,), std (3,)"]
    X --> Z["Z (4,3)"]
    S -->|"broadcast down rows"| Z
    Z -->|"@ weights (3,)"| SC["scores (4,)"]
    Z -->|"two new axes, subtract"| D["diff (4,4,3)"]
    D -->|"sum axis=2"| D2["squared distances (4,4)"]
    D2 -->|"block diagonal, argmin axis=1"| NN["neighbours (4,)"]
```

For the student table, the standardized rows and scores with weights `[0.5, 0.3, 0.2]` are:

| Row | Z | Score | Nearest (squared distance) |
| --- | --- | --- | --- |
| 0 | `[-1.4, -1.4, -1]` | −1.32 | row 1 (4.0) |
| 1 | `[-0.2, 0.2, -1]` | −0.24 | row 0 (4.0) |
| 2 | `[0.2, -0.2, 1]` | 0.24 | row 3 (4.0) |
| 3 | `[1.4, 1.4, 1]` | 1.32 | row 2 (4.0) |

The neighbours are now `[1, 0, 3, 2]` instead of the raw `[2, 2, 1, 1]`.

#### 6. Run the checks, then think about speed

In your virtual environment:

```bash
python -m pip install numpy pytest mypy ruff
python -m pytest -q
python -m mypy pipeline.py test_pipeline.py
python -m ruff check .
```

**Refuting "tune speed first, check correctness later."** The global-mean version also has no loops and returns the expected shape, yet its answers are wrong. With global scaling, the scores are about `[-0.30, -0.08, -0.11, 0.11]`, which swaps the ranking of rows 1 and 2. A timer cannot detect that. The reference test can.

In one run on 100,000 rows and 3 columns, after the two versions passed `assert_allclose`, `standardize_loop` took about 0.148 s and `standardize` about 0.011 s.

> [!question] Checkpoint  
> Why is `d2[rows, rows] = np.inf` needed, and why does it change only 4 cells when `n = 4`?

> [!check]- Answer & Why  
> Each row has distance 0 to itself, so it would always win. The two index arrays are paired position by position: `(0,0)`, `(1,1)`, `(2,2)`, `(3,3)`. That is the diagonal, not every row-column combination.

### Faded Example

New task: return each row's `k` closest other rows, nearest first. `1 <= k <= n - 1` means k must be at least 1 and at most n − 1. `kind="stable"` keeps tied values in their original order.

> [!question] Fill in blanks A to E and write each missing shape
>
> 
>
```python
from pipeline import FloatArray, IntArray, check_table
import numpy as np


def k_nearest(Z: FloatArray, k: int) -> IntArray:
    check_table(Z)
    n = Z.shape[0]
    if not 1 <= k <= n - 1:
        raise ValueError(f"k must be from 1 to {n - 1}, got {k}")
    diff = ___A___                      # shape ?
    d2 = (diff**2).sum(axis=___B___)    # shape ?
    rows = np.arange(n)
    d2[___C___] = np.inf
    order = np.argsort(d2, axis=___D___, kind="stable")
    return order[___E___]               # shape ?
```
>
> Predict the result for the standardized student table with `k=2`.

> [!check]- Answer & Why
>
> - **A:** `Z[:, np.newaxis, :] - Z[np.newaxis, :, :]`, shape `(n, n, d)`. Every row is paired with every row.
> - **B:** `2`, shape `(n, n)`. The column differences are added up.
> - **C:** `rows, rows`. This blocks self-matches.
> - **D:** `1`. Sort the candidates within each query row.
> - **E:** `:, :k`, shape `(n, k)`. Keep all rows and the first k candidates.
>
> Result: `[[1, 2], [0, 2], [3, 1], [2, 1]]`.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Handling |
| --- | --- | --- |
| Constant column | 0 / 0 gives NaN | Detect with `max == min` |
| NaN or infinity | Results are contaminated | Reject with `ValueError` |
| Empty table or one row | No statistics, or no other row | Validate first |
| Tied distances | `argmin` picks the first | State this tie rule |
| One extreme value | It inflates std and squeezes the other z-scores | Inspect the data before trusting results |
| Very many rows | `diff` holds `n × n × d` floats | For n = 10,000 and d = 3, about 2.4 GB; process in blocks |

**Why not test `std == 0`?** For `[0.1, 0.1, 0.1]`, NumPy returned a std of about `1.4e-17` because of rounding. `max == min` correctly identified the column as constant.

A further limit: extremely tiny differences can make std round to zero even when `max != min`. For `[0, 1e-200, 0]`, std is `0.0`. This module does not handle that case.

#### Shape-debugging drill

> [!question] For `X` of shape `(4, 3)`, predict an error or a shape for each
>
> 1. `X - X.mean(axis=1)`
> 2. `(X - X.mean(axis=1, keepdims=True)) / X.std(axis=1, keepdims=True)`
> 3. In `nearest_neighbour`, you write `.sum(axis=1)` instead of `.sum(axis=2)`.

> [!check]- Answer & Why
>
> 1. `ValueError`: shapes `(4,3)` and `(4,)` do not broadcast. The trailing sizes are 3 and 4.
> 2. Shape `(4, 3)` and **no error**, but it standardizes each row. A shape check alone misses this.
> 3. `d2` has shape `(4, 3)`. The diagonal assignment then raises `IndexError` at column index 3. If `n` equaled `d`, it could run silently, which is why test data should be non-square.

### Exit Check (Unassisted Problem & Transfer)

Close the code above. Start from empty files.

> [!question] Problem 1: build `ranker.py` and `test_ranker.py`  
> Columns are price, quality, and warranty years:
>
> 
>
```python
A = [[130, 9, 3], [190, 5, 3], [210, 9, 3], [270, 5, 3]]
```
>
> Write typed functions to standardize, score with weights `[-0.5, 0.5, 1.0]`, rank rows best first, and find nearest neighbours. A negative weight means a higher price lowers the score. Reject bad input. Predict the results by hand, then pass pytest, mypy, and ruff.

> [!question] Problem 2 (transfer): match new items to the catalogue  
> Add `match_queries(reference, queries)`. It returns the nearest reference row for each new item.
>
> 
>
```python
queries = [[262, 9, 3], [272, 9, 3]]
```
>
> A colleague standardizes `queries` using the queries' own mean and std. Is that right? Predict both shapes and results.

> [!check]- Answer & Why  
> **Problem 1:** scores `[1.2, -0.4, 0.4, -1.2]`, ranking `[0, 2, 1, 3]`, neighbours `[2, 3, 0, 1]`. Warranty is constant, so it contributes 0 despite its weight of 1.0.
>
> **Problem 2:** the colleague is wrong. New items must be measured on the **same ruler** as the catalogue: the reference mean and std. The correct matches are `[2, 2]`. The colleague gets `[0, 3]`, because the two similar expensive items are forced to opposite z-scores.
>
> Shapes: queries `(2, 3)`, reference `(4, 3)`, differences `(2, 4, 3)`, distances `(2, 4)`, result `(2,)`. No diagonal is blocked, since queries are not the reference rows. A column that is constant in the reference is ignored under our rule.
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray

FloatArray = NDArray[np.float64]
IntArray = NDArray[np.intp]


def check_table(X: FloatArray) -> None:
    # size is the total number of elements
    if X.ndim != 2 or X.size == 0:
        raise ValueError(f"expected a non-empty 2-axis table, got {X.shape}")
    if not np.isfinite(X).all():
        raise ValueError("table contains NaN or infinity")


def scale_with(X: FloatArray, reference: FloatArray) -> FloatArray:
    """Standardize X using the column statistics of reference."""
    check_table(X)
    check_table(reference)
    if X.shape[1] != reference.shape[1]:
        raise ValueError(f"column mismatch: {X.shape} vs {reference.shape}")
    constant = reference.max(axis=0) == reference.min(axis=0)
    safe_std = np.where(constant, 1.0, reference.std(axis=0))
    Z = (X - reference.mean(axis=0)) / safe_std
    return np.where(constant, 0.0, Z)


def standardize(X: FloatArray) -> FloatArray:
    return scale_with(X, X)


def weighted_scores(Z: FloatArray, weights: FloatArray) -> FloatArray:
    check_table(Z)
    if weights.shape != (Z.shape[1],):
        raise ValueError(f"need {Z.shape[1]} weights, got {weights.shape}")
    return Z @ weights


def squared_distances(A: FloatArray, B: FloatArray) -> FloatArray:
    diff = A[:, np.newaxis, :] - B[np.newaxis, :, :]  # (a, b, d)
    return (diff**2).sum(axis=2)                      # (a, b)


def rank_rows(scores: FloatArray) -> IntArray:
    return np.argsort(-scores, kind="stable")


def nearest_neighbour(Z: FloatArray) -> IntArray:
    check_table(Z)
    if Z.shape[0] < 2:
        raise ValueError("need at least 2 rows")
    d2 = squared_distances(Z, Z)
    rows = np.arange(Z.shape[0])
    d2[rows, rows] = np.inf
    return d2.argmin(axis=1)


def match_queries(reference: FloatArray, queries: FloatArray) -> IntArray:
    ref_z = standardize(reference)
    query_z = scale_with(queries, reference)
    return squared_distances(query_z, ref_z).argmin(axis=1)
```
>
> Your tests should assert the four results from Problem 1 and `[2, 2]` for Problem 2.

**Ready to advance when** you can write both solutions unaided and explain why each `axis` was chosen.

### Retention Anchors

**Decision triggers**

- "Per column" means reduce with `axis=0`.
- "Per row" usually means the result has length `n`.
- "Every item against every item" means new axes and pairwise shapes.
- "New data against old data" means reuse the old data's statistics.

**Invariants**

- Standardized non-constant columns have mean 0 and std 1, within tolerance.
- Scoring turns `(n, d)` into `(n,)`.
- A row is never its own neighbour.

**Error traps**

- A missing `axis` mixes unrelated units.
- A correct shape does not prove correct values.
- Square test data can hide axis mistakes.
- Correctness comes first, timing second.
