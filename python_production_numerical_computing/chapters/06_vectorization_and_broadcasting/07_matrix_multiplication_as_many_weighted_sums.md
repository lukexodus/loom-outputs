## Matrix Multiplication as Many Weighted Sums

### Advance Organizer

**Where this fits.** You can already do two things with arrays:

- **Broadcasting refresher:** shapes are compared from the right, and each pair of sizes must be equal or contain a 1.
- **Reduction refresher:** a reduction such as `sum(axis=1)` collapses the axis you name.

**The problem.** Many calculations follow one pattern: *multiply matching numbers, then add them up.* Examples are a course grade, a bill total and a nutrition label. Often you need that pattern for every person and every weighting scheme at once.

NumPy writes the whole job as one operator, `@`.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| Dot product | Multiply two equal-length lists position by position, then add. One number comes out. |
| `@` and the inner-dimension rule | Do a dot product for every row on the left with every column on the right. |
| `*` vs `@` | `*` only multiplies matched elements. `@` multiplies **and adds**. |

Two words used below: a **matrix** is a 2-D array (a grid), and a **vector** is a 1-D array.

The `@` symbol is already familiar from decorators. Above a `def`, it decorates a function. **Between two arrays**, it means matrix multiplication.

---

### Entry Prediction

> [!question] Entry Prediction  
> Two students have scores on three parts (quiz, lab, exam). Two grading schemes give a weight to each part.
>
> 
>
```python
import numpy as np

scores = np.array([[8, 6, 9],     # Ana
                   [5, 9, 7]])    # Ben
weights = np.array([[2, 3],       # quiz weight in scheme 0, scheme 1
                    [3, 5],       # lab
                    [5, 2]])      # exam
```
>
> 1. You want every student's total under every scheme. What shape should the answer have?
> 2. What happens if you run `scores * weights`?
>
> Write both answers down before opening the key.

> [!check]- Answer & Why
>
> 1. **`(2, 2)`**: 2 students by 2 schemes. The 3 parts disappear because they are added together inside each total.
> 2. **It raises `ValueError`.** `*` uses broadcasting. Right-aligning `(2, 3)` and `(3, 2)` compares 3 with 2. They differ and neither is 1.
>
> So `*` cannot express this job. You need an operation that pairs a **row** of one array with a **column** of the other.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One student, one scheme

Ana scored `[8, 6, 9]`. Scheme 0 weighs those parts `[2, 3, 5]`.

| Part | Score | Weight | Score × weight |
| --- | --- | --- | --- |
| quiz | 8 | 2 | 16 |
| lab | 6 | 3 | 18 |
| exam | 9 | 5 | 45 |
| **total** |  |  | **79** |

This is a **dot product**. In code, the two forms below give the same number:

```python
ana = np.array([8, 6, 9])
w = np.array([2, 3, 5])

print(np.sum(ana * w))   # 79: multiply element-wise, then reduce
print(ana @ w)           # 79: both steps in one operator
```

#### Step 2: Every student, every scheme

Now repeat that for each **row** of `scores` (a student) and each **column** of `weights` (a scheme).

|  | scheme 0: column `[2, 3, 5]` | scheme 1: column `[3, 5, 2]` |
| --- | --- | --- |
| **Ana:** row `[8, 6, 9]` | 16 + 18 + 45 = **79** | 24 + 30 + 18 = **72** |
| **Ben:** row `[5, 9, 7]` | 10 + 27 + 35 = **72** | 15 + 45 + 14 = **74** |

That 2×2 grid is exactly `scores @ weights`. Notice that Ana leads under scheme 0 and Ben leads under scheme 1.

How one output cell is built:

```mermaid
flowchart LR
    R["Row 0 of scores (Ana)<br/>8, 6, 9"] --> P["Pair by position<br/>8×2, 6×3, 9×5"]
    C["Column 0 of weights (scheme 0)<br/>2, 3, 5"] --> P
    P --> S["Add<br/>16 + 18 + 45"]
    S --> O["totals at row 0, column 0<br/>79"]
```

#### Step 3: The general rule

```text
   A      @      B      ->      C
(n, k)        (k, m)         (n, m)
     ^         ^
     inner sizes: must be equal, and both disappear
 ^                 ^
 outer sizes: both survive
```

Each cell of `C` is one dot product:

$$
C[i,j] = \sum_{t=0}^{k-1} A[i,t] \times B[t,j]
$$

The symbol $\sum$ means "add up". Here `t` walks along row `i` of `A` and, at the same time, down column `j` of `B`.

#### When one side is 1-D

A vector has only one axis, so that axis is the one used for pairing. It does not appear in the result.

| Expression | Shapes | Result shape |
| --- | --- | --- |
| matrix `@` vector | `(n, k) @ (k,)` | `(n,)` |
| vector `@` matrix | `(k,) @ (k, m)` | `(m,)` |
| vector `@` vector | `(k,) @ (k,)` | `()`, a single number |

#### Worked Example: a runnable module

Save this as `scoring.py` and run `python scoring.py`.

```python
"""Weighted course totals using matrix multiplication."""

import numpy as np
from numpy.typing import NDArray

def weighted_totals(
    scores: NDArray[np.int64],
    weights: NDArray[np.int64],
) -> NDArray[np.int64]:
    """Return totals[i, j]: the total for student i under scheme j.

    scores:  (n_students, n_parts)
    weights: (n_parts, n_schemes)
    """
    if scores.ndim != 2 or weights.ndim != 2:
        raise ValueError("scores and weights must both be 2-D")
    if scores.shape[1] != weights.shape[0]:
        raise ValueError(
            f"inner sizes differ: {scores.shape} and {weights.shape}"
        )
    totals = scores @ weights
    assert totals.shape == (scores.shape[0], weights.shape[1])
    return totals

def loop_totals(
    scores: NDArray[np.int64],
    weights: NDArray[np.int64],
) -> NDArray[np.int64]:
    """Tiny loop reference, used only to check the @ version."""
    n, k = scores.shape
    m = weights.shape[1]
    out = np.zeros((n, m), dtype=np.int64)
    for i in range(n):              # each student
        for j in range(m):          # each scheme
            for t in range(k):      # each part
                out[i, j] += scores[i, t] * weights[t, j]
    return out

if __name__ == "__main__":
    scores = np.array([[8, 6, 9], [5, 9, 7]], dtype=np.int64)
    weights = np.array([[2, 3], [3, 5], [5, 2]], dtype=np.int64)

    totals = weighted_totals(scores, weights)

    np.testing.assert_array_equal(totals, np.array([[79, 72], [72, 74]]))
    np.testing.assert_array_equal(totals, loop_totals(scores, weights))
    print(totals)
```

Output:

```text
[[79 72]
 [72 74]]
```

**Why each part is there:**

1. The docstring records what each **axis means**. The shape rule checks sizes only.
2. The two `if` checks reject bad input at the boundary with a message in your own words.
3. The `assert` states the predicted output shape.
4. The loop shows what `@` computes. It is a check, not the version you ship, because every step pays Python's per-element overhead.
5. The test data has 2 students and 3 parts. Unequal sizes make orientation mistakes easier to catch.

#### Faded Example: order totals

Two orders contain quantities of three items. Each item has a cost and a mass in grams.

```python
qty = np.array([[2, 0, 1],
                [1, 3, 0]])          # (orders, items)
per_item = np.array([[50, 200],
                     [30, 100],
                     [20, 500]])     # (items, [cost, grams])
```

> [!question] Faded step 1: predict the shape  
> What is the shape of `qty @ per_item`, and what does each column mean?

> [!check]- Answer & Why  
> `(2, 3) @ (3, 2)` gives **`(2, 2)`**. Rows are orders. Column 0 is total cost and column 1 is total grams. The item axis (size 3) is added away.

> [!question] Faded step 2: compute by hand  
> Fill in all four cells. The first one is done: order 0 cost = 2×50 + 0×30 + 1×20 = 120.

> [!check]- Answer & Why
>
|  | cost | grams |
| --- | --- | --- |
| order 0 | 120 | 2×200 + 0×100 + 1×500 = **900** |
| order 1 | 1×50 + 3×30 + 0×20 = **140** | 1×200 + 3×100 + 0×500 = **500** |
>
> Each cell uses one order's **row** and one property's **column**.

> [!question] Faded step 3: fill the blanks
>
> 
>
```python
def order_totals(
    qty: NDArray[np.int64], per_item: NDArray[np.int64]
) -> NDArray[np.int64]:
    if qty.shape[____] != per_item.shape[____]:
        raise ValueError("item counts differ")
    return qty ____ per_item
```

> [!check]- Answer & Why
>
> 
>
```python
def order_totals(
    qty: NDArray[np.int64], per_item: NDArray[np.int64]
) -> NDArray[np.int64]:
    if qty.shape[1] != per_item.shape[0]:
        raise ValueError("item counts differ")
    return qty @ per_item
```
>
> The inner sizes are the **last** axis of the left array (`qty.shape[1]`) and the **first** axis of the 2-D right array (`per_item.shape[0]`).

---

### First-Principles Mechanism & Misconceptions

#### Why the shape rule has to be this way

- **Inner sizes must match** because a dot product pairs values one to one. A row with 3 scores cannot pair with a column of 2 weights.
- **Outer sizes survive** because there is one output cell for each (left row, right column) choice.
- **The work is `n × m × k` multiplications.** The example does 2 × 2 × 3 = 12. NumPy runs these loops in compiled code, so your Python code has no loop.

#### Misconception 1: "`*` performs matrix multiplication on arrays"

> [!question] Predict
>
> 
>
```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
print(A * B)
print(A @ B)
```

> [!check]- Answer & Why  
> **Refute:**
>
> 
>
```text
A * B            A @ B
[[ 5 12]         [[19 22]
 [21 32]]         [43 50]]
```
>
> `A * B` multiplies cells in the same position: the top-left is 1×5 = 5. `A @ B` pairs row 0 of `A` with column 0 of `B`: 1×5 + 2×7 = 19.
>
> **Repair:** ask "Do I need to **add along a shared axis**?" If yes, use `@`. If you only need to scale matched elements, use `*`.

**The danger:** both arrays are square here, so both operators run without any error. A wrong choice is silent.

#### Misconception 2: "`A @ B` equals `B @ A`"

> [!question] Predict  
> Using the same `A` and `B`, what is `B @ A`? Then, with `scores` of shape `(2, 3)` and `weights` of shape `(3, 2)`, what shape is `weights @ scores`?

> [!check]- Answer & Why  
> **Refute:**
>
> 
>
```text
B @ A
[[23 34]
 [31 46]]
```
>
> This differs from `A @ B`. And `weights @ scores` is `(3, 2) @ (2, 3)`, which gives `(3, 3)`, while `scores @ weights` gives `(2, 2)`.
>
> **Repair:** order decides which array supplies **rows** and which supplies **columns**. The left supplies rows, the right supplies columns. Swapping them asks a different question.

#### Boundary conditions

| Situation | What happens |
| --- | --- |
| Inner sizes differ | `@` raises `ValueError`. It never stretches the inner axis. |
| Inner sizes match but the item **order** differs (scores are quiz, lab, exam; weights are exam, lab, quiz) | Runs and gives **wrong numbers**. NumPy does not know what your axes mean. |
| One side is a plain number, such as `A @ 2` | Raises `ValueError`. Use `A * 2` to scale. |
| Small integer dtype, such as `int8` | Totals can overflow the fixed-width range. Choose a wide enough dtype. |
| Arrays with 3 or more dimensions | `@` has extra rules that this unit does not cover. Stay with 1-D and 2-D here. |

A typical mismatch message, from `(2, 3) @ (2, 3)`:

```text
ValueError: matmul: Input operand 1 has a mismatch in its core dimension 0,
with gufunc signature (n?,k),(k,m?)->(n?,m?) (size 2 is different from 3)
```

Read it from the end: the right array offered **2** where **3** was needed. "Operand 1" is the second array, because counting starts at 0. The "signature" is NumPy's shorthand for the shape rule.

---

### Contrasting Cases

Here `scores` is `(2, 3)`, `w = np.array([2, 3, 5])` and `weights` is `(3, 2)`.

| Code | Shapes | Outcome | Meaning |
| --- | --- | --- | --- |
| `scores[0] @ w` | `(3,) @ (3,)` | `79` | one student, one scheme |
| `scores @ w` | `(2, 3) @ (3,)` | `[79 72]` | all students, one scheme |
| `scores @ weights` | `(2, 3) @ (3, 2)` | `(2, 2)` grid | all students, all schemes |
| **Non-example:** `scores * w` | `(2, 3) * (3,)` | `[[16 18 45] [10 27 35]]` | products **not yet added** |
| **Non-example:** `scores @ scores` | `(2, 3) @ (2, 3)` | `ValueError` | inner sizes are 3 and 2 |

The fourth row shows the link to reductions:

```python
(scores * w).sum(axis=1)   # [79 72]
scores @ w                 # [79 72]
```

`*` broadcasts `w` across each student. `sum(axis=1)` collapses the parts. `@` does both.

---

### Exit Check (Unassisted Production)

Close the material above. Answer on paper or in an empty file before opening any key.

> [!question] 1. Mechanism recall  
> From memory:
>
> 1. How is the single cell `C[i, j]` of `C = A @ B` built?
> 2. Why must the inner sizes match?
> 3. What shape does `(n, k) @ (k, m)` produce?

> [!check]- Answer & Why
>
> 1. Take row `i` of `A` and column `j` of `B`, multiply them position by position, and add.
> 2. Every value in the row needs exactly one partner in the column.
> 3. `(n, m)`. The shared size `k` is consumed by the addition.

> [!question] 2. Discrimination  
> Let `A` be `(4, 3)`, `B` be `(3, 5)`, `v` be `(3,)` and `u` be `(4,)`. Give the result shape or say "error".
>
> `A @ B` · `B @ A` · `A * v` · `A @ v` · `u @ A` · `A * B`

> [!check]- Answer & Why
>
| Expression | Result | Why |
| --- | --- | --- |
| `A @ B` | `(4, 5)` | inner 3 and 3 match |
| `B @ A` | error | inner 5 and 4 differ |
| `A * v` | `(4, 3)` | broadcasting, nothing is added |
| `A @ v` | `(4,)` | each row dotted with `v` |
| `u @ A` | `(3,)` | `u` dotted with each column |
| `A * B` | error | right-aligned, 3 and 5 differ |

> [!question] 3. Spiral link: shape debugging (reshape vs transpose)  
> A colleague stores weights with one **scheme per row**:
>
> 
>
```python
by_scheme = np.array([[2, 3, 5],
                      [3, 5, 2]])
scores @ by_scheme                  # ValueError
scores @ by_scheme.reshape(3, 2)    # "fixed": it runs
```
>
> 1. Why did the first line fail?
> 2. What array does `reshape(3, 2)` actually build?
> 3. What is Ana's "scheme 0" total from the "fix"?
> 4. Write the correct line.

> [!check]- Answer & Why
>
> 1. `(2, 3) @ (2, 3)` has inner sizes 3 and 2.
> 2. Reshape keeps the row-major element order `2, 3, 5, 3, 5, 2` and cuts it into pairs: `[[2, 3], [5, 3], [5, 2]]`.
> 3. 8×2 + 6×5 + 9×5 = **91**, but the correct total is 79. The columns no longer hold complete schemes.
> 4. `scores @ by_scheme.T`
>
> Transpose **swaps the axes**, so each scheme row becomes a scheme column. Reshape only **regroups** elements. A matching shape does not prove a correct calculation.

> [!question] 4. Novel transfer: write it from a blank file  
> Write `nutrition.py` and `test_nutrition.py`.
>
> - `servings` has shape `(n_meals, n_foods)`.
> - `per_food` has shape `(n_nutrients, n_foods)`.
> - `meal_nutrients(servings, per_food)` returns shape `(n_meals, n_nutrients)`.
> - Raise `ValueError` for non-2-D input or unequal food counts.
> - Use type annotations and no Python loops.
> - Test a normal case, the one-meal case and a mismatch.
>
> Use this data, and **calculate the expected array by hand** before running anything:
>
> 
>
```python
servings = np.array([[1, 2, 0, 1],
                     [0, 1, 3, 2]])
per_food = np.array([[10, 5, 2, 0],    # protein
                     [1, 4, 3, 2],     # fiber
                     [0, 6, 1, 8]])    # sugar
```
>
> Run `python -m pytest`, then your type checker and `ruff check .`.

> [!check]- Answer & Why  
> `nutrition.py`:
>
> 
>
```python
"""Total nutrients per meal."""

import numpy as np
from numpy.typing import NDArray


def meal_nutrients(
    servings: NDArray[np.int64],
    per_food: NDArray[np.int64],
) -> NDArray[np.int64]:
    """Return an array of shape (n_meals, n_nutrients)."""
    if servings.ndim != 2 or per_food.ndim != 2:
        raise ValueError("both inputs must be 2-D")
    if servings.shape[1] != per_food.shape[1]:
        raise ValueError("food counts differ")
    totals = servings @ per_food.T
    assert totals.shape == (servings.shape[0], per_food.shape[0])
    return totals
```
>
> `test_nutrition.py`:
>
> 
>
```python
import numpy as np
import pytest

from nutrition import meal_nutrients

SERVINGS = np.array([[1, 2, 0, 1], [0, 1, 3, 2]], dtype=np.int64)
PER_FOOD = np.array(
    [[10, 5, 2, 0], [1, 4, 3, 2], [0, 6, 1, 8]], dtype=np.int64
)
EXPECTED = np.array([[20, 11, 20], [11, 17, 25]], dtype=np.int64)


def test_two_meals() -> None:
    result = meal_nutrients(SERVINGS, PER_FOOD)
    np.testing.assert_array_equal(result, EXPECTED)


def test_one_meal_stays_2d() -> None:
    result = meal_nutrients(SERVINGS[:1], PER_FOOD)
    assert result.shape == (1, 3)
    np.testing.assert_array_equal(result, EXPECTED[:1])


def test_rejects_different_food_counts() -> None:
    with pytest.raises(ValueError):
        meal_nutrients(SERVINGS, PER_FOOD[:, :3])
```
>
> **Why `.T`:** foods are the shared axis, so they must be last on the left and first on the right. `(2, 4) @ (4, 3)` gives `(2, 3)`.
>
> **Why the sizes 2, 4 and 3 help:** all three differ, so a swapped axis shows up as an error or a wrong shape. If the nutrient and food counts were equal, forgetting `.T` would run silently.

---

### Retention Anchors

**Primitives**

- **Dot product:** multiply matching positions, then add.
- **`A @ B`:** every row of `A` dotted with every column of `B`.
- **`A * B`:** element-wise multiplication with broadcasting and no adding.

**Causal edges**

- Values pair one to one → inner sizes must be equal.
- Shared axis is added away → `(n, k) @ (k, m)` gives `(n, m)`.
- A 1-D operand's only axis is the shared one → it disappears from the result.
- Storage orientation is wrong → use `.T` to swap axes, not `reshape`.

**Refuted misconceptions**

- ✗ "`*` is matrix multiplication." → `*` matches positions; `@` takes rows by columns.
- ✗ "`A @ B` equals `B @ A`." → Order can change the values, the shape, or whether it runs at all.
- ✗ "If the shapes fit, the answer is right." → Check what each axis means.
