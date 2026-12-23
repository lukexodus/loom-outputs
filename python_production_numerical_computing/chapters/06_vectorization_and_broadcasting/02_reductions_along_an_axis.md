## Reductions Along an Axis

### Advance Organizer

**Goal.** Given a 2-D or 3-D array, you will write a sum, mean, standard deviation or maximum along the correct axis, predict the output shape before running it, and check one value by hand.

**Refreshers**

- **ch06.it01:** NumPy does array arithmetic in fast compiled code, so you avoid slow Python-level loops.
- **ch00.it10:** mean is sum divided by count, and standard deviation measures the typical distance of values from their mean.
- **ch05.it02:** `a.shape` lists the size of each direction, and `a[i, j]` picks row `i`, column `j`, counting from zero.

**When this applies.** Use it when you have many numbers arranged by labels, such as (students, quizzes), and want one summary for each value of some labels.

| Term | Plain meaning |
| --- | --- |
| **Reduction** | An operation that turns many values into one, such as a sum |
| **Axis** | One direction of an array, numbered by its position in `shape` |
| **Collapse** | That direction disappears from the result |
| **Lane** | The values you visit by changing one index while the others stay fixed |

> [!question] Entry Prediction  
> Rows are students and columns are quizzes.
>
> 
>
```python
scores = np.array([[7, 8, 9],
                   [4, 2, 6]], dtype=np.float64)   # shape (2, 3)
print(scores.sum(axis=0))
```
>
> How many numbers print? Is there one per student or one per quiz? Write your guess down.

> [!check]- Answer & Why  
> It prints `[11. 10. 15.]`: three numbers, **one per quiz**.
>
> `axis=0` names the student direction as the one to **remove**. Each lane walks down a column: `7+4`, `8+2`, `9+6`. If you guessed `[24, 12]`, you read the axis as "what to keep". It means "what to collapse".

### Conceptual Why + Worked Example

#### One table, two ways to total it

(svg_diagram) **Which direction collapses**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" width="100%" role="img" aria-label="(svg_diagram) A 2 by 3 grid. Summing down axis 0 gives three column totals. Summing across axis 1 gives two row totals." fill="currentColor" font-family="sans-serif" font-size="14">  
 <title>(svg_diagram) axis=0 sums downward, axis=1 sums across</title>  
 <text x="210" y="24" text-anchor="middle">axis 1: quizzes →</text>  
 <text x="54" y="95" text-anchor="middle">axis 0:</text>  
 <text x="54" y="113" text-anchor="middle">students ↓</text>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <path d="M120 60H300V140H120Z M180 60V140 M240 60V140 M120 100H300" />  
 <path d="M150 143V172 M210 143V172 M270 143V172" />  
 <path d="M303 80H362 M303 120H362" />  
 <path d="M120 180H300V220H120Z M180 180V220 M240 180V220" stroke-dasharray="5 3" />  
 <path d="M370 60H430V140H370Z M370 100H430" stroke-dasharray="5 3" />  
 </g>  
 <path d="M145 170H155L150 178Z M205 170H215L210 178Z M265 170H275L270 178Z M360 75V85L368 80Z M360 115V125L368 120Z" />  
 <g text-anchor="middle">  
 <text x="150" y="85">7</text><text x="210" y="85">8</text><text x="270" y="85">9</text>  
 <text x="150" y="125">4</text><text x="210" y="125">2</text><text x="270" y="125">6</text>  
 <text x="150" y="205">11</text><text x="210" y="205">10</text><text x="270" y="205">15</text>  
 <text x="400" y="85">24</text><text x="400" y="125">12</text>  
 <text x="210" y="240">sum(axis=0) → shape (3,)</text>  
 <text x="400" y="50">sum(axis=1)</text>  
 <text x="400" y="160">shape (2,)</text>  
 </g>  
</svg>

#### Why the named axis disappears

In `scores[i, j]`, index `i` belongs to axis 0 and index `j` to axis 1. With `axis=0`, NumPy varies `i` and holds `j` fixed:

| Fixed `j` | Values added as `i` varies | `result[j]` |
| --- | --- | --- |
| 0 | `scores[0,0] + scores[1,0]` = 7 + 4 | 11 |
| 1 | `scores[0,1] + scores[1,1]` = 8 + 2 | 10 |
| 2 | `scores[0,2] + scores[1,2]` = 9 + 6 | 15 |

The index `i` has been used up by the addition, so the result can only be indexed by `j`. That gives the shape rule: **output shape = input shape with the entry at position `axis` deleted.**

`(2, 3)` with `axis=0` gives `(3,)`. With `axis=1` it gives `(2,)`.

**Misconception 1: "`axis=0` gives one result per row."** For a 2-D array it gives one result per **column**. Rows are what get combined.

If you give no axis, NumPy sums every element of the input, and the result is a single number with shape `()`. [numpy](https://numpy.org/doc/1.13/reference/generated/numpy.sum.html)

#### Four reductions, one rule

| Call on `scores` | no axis | `axis=0` (per quiz) | `axis=1` (per student) |
| --- | --- | --- | --- |
| `.sum()` | 36 | `[11, 10, 15]` | `[24, 12]` |
| `.mean()` | 6 | `[5.5, 5, 7.5]` | `[8, 4]` |
| `.max()` | 9 | `[7, 8, 9]` | `[9, 6]` |
| `.std()` | about 2.38 | `[1.5, 3, 1.5]` | about `[0.816, 1.633]` |

Hand-check the spread of student 0, whose lane is `[7, 8, 9]`:

1. Mean: $24 / 3 = 8$.
2. Deviations from the mean: $-1, 0, 1$.
3. Mean of the squared deviations: $(1 + 0 + 1)/3 = 2/3$.
4. Square root: $\sqrt{2/3} \approx 0.816$.

By default, NumPy's `std` divides by `N - ddof`, and `ddof` is zero, so step 3 divides by the full count. Passing `ddof=1` divides by one less, which is called the *sample* standard deviation. [numpy](https://numpy.org/doc/stable/reference/generated/numpy.std.html)

`scores.sum(axis=1)` and `np.sum(scores, axis=1)` do the same job.

#### `keepdims`: same numbers, different shape

```python
print(scores.sum(axis=1))                  # [24. 12.]      shape (2,)
print(scores.sum(axis=1, keepdims=True))   # [[24.]         shape (2, 1)
                                           #  [12.]]
```

With `keepdims=True`, each reduced axis stays in the result with size one. **Misconception 2: "`keepdims` changes the computed values."** It does not. The totals are 24 and 12 either way. Only the number of dimensions differs. [docs.scipy.org](https://docs.scipy.org/doc/numpy-1.9.3/reference/generated/numpy.sum.html)

That matters when you want to glue the totals back on as a column. `np.concatenate` needs both pieces to have the same number of dimensions, and a `(2, 1)` column fits beside a `(2, 3)` table.

#### The procedure, from a blank file

1. Write the input shape in words: `(students, quizzes)`.
2. Name the label you want to **get rid of**.
3. Its position in the shape is your `axis`.
4. Delete that entry to predict the output shape.
5. Add `keepdims=True` if later code needs the same number of dimensions.
6. Hand-check one lane.

#### Worked module: `quiz_report.py`

```python
"""Reductions on a (students, quizzes) score table."""

import numpy as np
from numpy.typing import NDArray

def quiz_means(scores: NDArray[np.float64]) -> NDArray[np.float64]:
    """Mean of each quiz: (students, quizzes) -> (quizzes,)."""
    assert scores.ndim == 2, "expected (students, quizzes)"
    # "Per quiz" keeps quizzes, so students (axis 0) must collapse.
    out: NDArray[np.float64] = scores.mean(axis=0)
    # Catches a wrong axis whenever the two sizes differ.
    assert out.shape == (scores.shape[1],)
    return out

def student_spread(scores: NDArray[np.float64]) -> NDArray[np.float64]:
    """Std of each student's marks: (students, quizzes) -> (students,)."""
    assert scores.ndim == 2, "expected (students, quizzes)"
    # "Per student" keeps students, so quizzes (axis 1) must collapse.
    out: NDArray[np.float64] = scores.std(axis=1)
    assert out.shape == (scores.shape[0],)
    return out

def with_student_totals(scores: NDArray[np.float64]) -> NDArray[np.float64]:
    """Append a total column: (students, quizzes) -> (students, quizzes + 1)."""
    assert scores.ndim == 2, "expected (students, quizzes)"
    # keepdims gives a 2-D column, which concatenate can join to the table.
    totals: NDArray[np.float64] = scores.sum(axis=1, keepdims=True)
    assert totals.shape == (scores.shape[0], 1)
    # Joining along axis 1 adds columns.
    return np.concatenate([scores, totals], axis=1)

def main() -> None:
    scores = np.array([[7, 8, 9], [4, 2, 6]], dtype=np.float64)

    # Expected values were worked out by hand above.
    np.testing.assert_allclose(quiz_means(scores), [5.5, 5.0, 7.5])
    np.testing.assert_allclose(student_spread(scores), [0.8165, 1.6330], rtol=1e-4)
    np.testing.assert_allclose(
        with_student_totals(scores), [[7, 8, 9, 24], [4, 2, 6, 12]]
    )
    print(with_student_totals(scores))

if __name__ == "__main__":
    main()
```

Run `python quiz_report.py`. It prints:

```text
[[ 7.  8.  9. 24.]
 [ 4.  2.  6. 12.]]
```

#### Three axes, same deletion rule

Take `a = np.arange(24, dtype=np.float64).reshape(2, 3, 4)`, read as (days, sensors, readings).

| Call | What collapses | Shape | With `keepdims=True` | One value by hand |
| --- | --- | --- | --- | --- |
| `a.sum(axis=0)` | days | `(3, 4)` | `(1, 3, 4)` | `[0,0]`: 0 + 12 = 12 |
| `a.sum(axis=1)` | sensors | `(2, 4)` | `(2, 1, 4)` | `[0,0]`: 0 + 4 + 8 = 12 |
| `a.sum(axis=2)` | readings | `(2, 3)` | `(2, 3, 1)` | `[1,2]`: 20 + 21 + 22 + 23 = 86 |

"Rows" and "columns" stop being enough here. Name the axes and delete one.

### Faded Example

> [!question] Fill the blanks in `sensor_summary.py`  
> The shape is (days, sensors, readings) = `(2, 2, 3)`. Fill every `____`. Write the shapes on paper before running anything.
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def peak_reading(temps: NDArray[np.float64]) -> NDArray[np.float64]:
    """Highest reading for each sensor on each day."""
    out: NDArray[np.float64] = temps.max(axis=____)
    assert out.shape == ____
    return out


def slot_means(temps: NDArray[np.float64]) -> NDArray[np.float64]:
    """For each sensor and reading position, the mean across days."""
    out: NDArray[np.float64] = temps.mean(axis=____)
    assert out.shape == ____
    return out


def reading_spread(temps: NDArray[np.float64]) -> NDArray[np.float64]:
    """Std of each sensor's readings per day, keeping three dimensions."""
    out: NDArray[np.float64] = temps.std(axis=____, keepdims=____)
    assert out.shape == ____
    return out


def main() -> None:
    temps = np.array(
        [[[1, 2, 3], [4, 4, 4]], [[5, 7, 9], [0, 6, 0]]], dtype=np.float64
    )
    print(peak_reading(temps))
    print(slot_means(temps))
    print(reading_spread(temps))


if __name__ == "__main__":
    main()
```

> [!check]- Answer & Why
>
| Function | `axis` | Asserted shape | Why |
| --- | --- | --- | --- |
| `peak_reading` | `2` | `(temps.shape[0], temps.shape[1])` | Days and sensors survive, so readings collapse |
| `slot_means` | `0` | `(temps.shape[1], temps.shape[2])` | "Across days" means days collapse |
| `reading_spread` | `2`, `keepdims=True` | `(temps.shape[0], temps.shape[1], 1)` | Readings collapse but leave a size-one position |
>
> Output values:
>
> - Peaks: `[[3, 4], [9, 6]]`
> - Slot means: `[[3, 4.5, 6], [2, 5, 2]]`. The first value is (1 + 5) / 2 = 3.
> - Spreads, rounded and written compactly: `[[[0.816], [0]], [[1.633], [2.828]]]`. The lane `[4, 4, 4]` has no spread, so its value is 0.

### Boundary Conditions & Failure Modes

#### One NaN poisons its lane

**NaN** ("not a number") is a special floating-point value that can stand for a missing or undefined result. You write it as `np.nan`.

```python
n = np.array([[7, np.nan, 9],
              [4, 2,      6]])
```

| Call | Result | What happened |
| --- | --- | --- |
| `n.sum(axis=0)` | `[11, nan, 15]` | Only column 1 contains the NaN |
| `n.mean(axis=1)` | `[nan, 4]` | Only row 0 contains it |
| `np.nansum(n, axis=0)` | `[11, 2, 15]` | NaN skipped on purpose |
| `np.nanmean(n, axis=0)` | `[5.5, 2, 7.5]` | Column 1 is the mean of one value |

`max` also passes NaNs through to the result, and so did `std` in my run. `np.nanmean` divides by the number of non-NaN values, and for a lane that is entirely NaN it returns NaN with a RuntimeWarning. Skipping is a decision about your data: a mean of one value is weaker evidence than a mean of two. A later unit covers how to find NaNs. [numpy](https://numpy.org/doc/1.17/reference/generated/numpy.nanmax.html)[numpy](https://numpy.org/doc/2.1/reference/generated/numpy.nanmean.html)

#### Other places the model needs care

- **Empty lanes.** For `e = np.zeros((0, 3))`, `e.sum(axis=0)` gives zeros, `e.mean(axis=0)` gives NaNs with a warning, and `e.max(axis=0)` raises `ValueError`, because no element exists to be the largest.
- **Integer overflow.** Integer sums wrap around without raising an error when they exceed the type's range. [numpy](https://numpy.org/doc/2.0/reference/generated/numpy.sum.html)
- **Equal sizes.** For a `(3, 3)` array, both axes give shape `(3,)`. A shape assertion cannot catch a wrong axis, so check a value by hand.

#### Shape-debugging drill

> [!question] Diagnose all three  
> `scores` has shape `(2, 3)`. For each line, say what goes wrong and how to fix it.
>
> 
>
```python
# A
scores.sum(axis=2)
# B
np.concatenate([scores, scores.sum(axis=1)], axis=1)
# C  (intended: one mean per student)
means = scores.mean(axis=0)
assert means.shape == (2,), f"got {means.shape}"
```

> [!check]- Answer & Why  
> **A** raises `AxisError: axis 2 is out of bounds for array of dimension 2`. A 2-D array has only axes 0 and 1. Use the position of the label you mean to remove.
>
> **B** raises `ValueError: all the input arrays must have same number of dimensions...`. The totals have shape `(2,)`, which is 1-D. Add `keepdims=True` to get `(2, 1)`.
>
> **C** raises `AssertionError: got (3,)`. The mean itself ran without complaint; your assertion exposed the mistake. "Per student" means quizzes collapse, so use `axis=1`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write `region_sales.py` from a blank file  
> Close the examples above. The input shape is (stores, months).
>
> 1. `store_totals`: one total per store.
> 2. `month_peaks`: the highest sale in each month.
> 3. `with_totals_row`: the table with one extra bottom row holding each month's total.
> 4. Type annotations, a shape assertion in every function, and a `__main__` guard.
> 5. Check against hand-computed values for `[[3, 5, 4, 8], [6, 2, 4, 0]]`.
>
> Predict all three output shapes first. Then run `python region_sales.py`, `mypy region_sales.py` and `ruff check region_sales.py`.

> [!check]- Answer & Why  
> Shapes are `(2,)`, `(4,)` and `(3, 4)`.
>
> 
>
```python
"""Reductions on a (stores, months) sales table."""

import numpy as np
from numpy.typing import NDArray


def store_totals(sales: NDArray[np.float64]) -> NDArray[np.float64]:
    """(stores, months) -> (stores,)."""
    assert sales.ndim == 2
    out: NDArray[np.float64] = sales.sum(axis=1)  # months collapse
    assert out.shape == (sales.shape[0],)
    return out


def month_peaks(sales: NDArray[np.float64]) -> NDArray[np.float64]:
    """(stores, months) -> (months,)."""
    assert sales.ndim == 2
    out: NDArray[np.float64] = sales.max(axis=0)  # stores collapse
    assert out.shape == (sales.shape[1],)
    return out


def with_totals_row(sales: NDArray[np.float64]) -> NDArray[np.float64]:
    """(stores, months) -> (stores + 1, months)."""
    assert sales.ndim == 2
    totals: NDArray[np.float64] = sales.sum(axis=0, keepdims=True)
    assert totals.shape == (1, sales.shape[1])
    return np.concatenate([sales, totals], axis=0)  # add a row


def main() -> None:
    sales = np.array([[3, 5, 4, 8], [6, 2, 4, 0]], dtype=np.float64)
    np.testing.assert_allclose(store_totals(sales), [20, 12])
    np.testing.assert_allclose(month_peaks(sales), [6, 5, 4, 8])
    np.testing.assert_allclose(
        with_totals_row(sales), [[3, 5, 4, 8], [6, 2, 4, 0], [9, 7, 8, 8]]
    )
    print("all checks passed")


if __name__ == "__main__":
    main()
```
>
> The third function collapses stores to make a `(1, 4)` row, then joins along axis 0 because it is adding a row.

> [!question] Problem 2 (transfer): two reductions in a chain  
> `marks` has shape (students, exams, questions) = `(2, 2, 3)`:
>
> 
>
```python
marks = np.array([[[1, 0, 1], [1, 1, 1]],
                  [[0, 0, 1], [1, 0, 0]]])
```
>
> 1. Find each student's **best exam total**. Give the code, both shapes and both results.
> 2. If both reductions use `keepdims=True`, what are the two shapes?
> 3. A separate array is `x = np.array([[10, np.nan, 20], [1, 2, 3]])`. What do `x.mean(axis=1)` and `np.nanmean(x, axis=1)` give?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
totals = marks.sum(axis=2)   # (2, 2): [[2, 3], [1, 1]]
best = totals.max(axis=1)    # (2,):   [3, 1]
```
>
> Questions collapse first. In the **new** array, shaped (students, exams), exams are axis 1. Axis numbers always refer to the array you are reducing now.
>
> **2.** `(2, 2, 1)`, then `(2, 1, 1)`. The axis positions stay where they were, and the values do not change.
>
> **3.** `[nan, 2]` and `[15, 2]`. The NaN affects only row 0. The second call averages just 10 and 20 there.

### Retention Anchors

**Decision triggers**

- "One result **per X**" means keep X and collapse the others.
- "**Across** Y" or "**over** Y" means Y is the axis to name.
- "I need to join the result back" means consider `keepdims=True`.

**Invariants**

- The named axis is removed from the shape, or becomes 1 with `keepdims=True`.
- `keepdims` changes the shape, never the values.
- One NaN in a lane makes that lane's `sum`, `mean`, `std` and `max` NaN.

**Error traps**

- Reading `axis=0` as "per row".
- Trusting a shape check when two sizes are equal.
- Using an old axis number after a reduction has removed a dimension.
- Switching to `nansum` or `nanmean` without deciding that skipping is correct.

**Verification.** The listed results and error messages were run on NumPy 2.5.4 with Python 3.12.3. The three completed modules passed `mypy --strict` and `ruff check`. Some linked pages document older NumPy releases.

**References:** [numpy.sum](https://numpy.org/doc/2.0/reference/generated/numpy.sum.html), [numpy.std](https://NumPy.org/doc/stable/reference/generated/numpy.std.html), [numpy.nanmean](https://numpy.org/doc/2.1/reference/generated/numpy.nanmean.html), [numpy.nanmax](https://numpy.org/doc/1.17/reference/generated/numpy.nanmax.html)
