## Shape-Debugging Drills II: Silent Broadcast Bugs

### Advance Organizer

**Goal.** Find bugs that raise no error at all, by tracing shapes and by testing fast array code against a tiny loop that you can check by eye.

**What you bring:**

- **Adding axes (ch06.it04):** `np.newaxis` inserts a dimension of size 1, so you control which dimensions pair up.
- **Shape drills I (ch05.it06):** you predict every intermediate shape before running the code.
- **Parametrize (ch02.it08):** one test body runs on many inputs, including edge cases.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| Silent wrong-shape broadcasting | NumPy stretches arrays in a way you did not intend, raises nothing, and returns a wrong result. The result may have the wrong shape, or the right shape with wrong numbers. |
| Non-square test data | Test arrays whose dimensions differ, such as `(2, 3)`, so that rows and columns cannot be swapped unnoticed. |
| Tiny loop reference | A slow, obvious loop used only to compute the expected answer in a test. |

**When to use this procedure:** whenever an array expression combines two different shapes, or uses a reduction (`sum`, `mean`, `max`) whose result goes back into arithmetic.

Drills I dealt mostly with *loud* failures, where a traceback tells you where to look. Here there may be no traceback.

> [!question] Entry Prediction  
> Three orders each have a subtotal and a shipping cost. You want three totals. What prints?
>
> 
>
```python
import numpy as np

subtotal = np.array([10.0, 20.0, 30.0])      # shape (3,)
shipping = np.array([[1.0], [2.0], [3.0]])   # shape (3, 1)
total = subtotal + shipping
print(total.shape)
print(total)
```

> [!check]- Answer & Why
>
> 
>
```text
(3, 3)
[[11. 21. 31.]
 [12. 22. 32.]
 [13. 23. 33.]]
```
>
> Line the shapes up from the right. A missing dimension counts as size 1.
>
> 
>
```text
subtotal     1  3
shipping     3  1
result       3  3
```
>
> Each pair contains a 1, so both arrays stretch. NumPy adds *every* shipping cost to *every* subtotal. The totals you wanted (11, 22, 33) sit on the diagonal, the cells where the row number equals the column number.
>
> **Misconception refuted:** "No exception, so broadcasting did what I meant." NumPy checks only whether shapes are *compatible*. It has no knowledge of what you meant.

---

### Conceptual Why + Worked Example

#### The problem

Each row of `readings` belongs to one sensor, and each column to one time. Each sensor has its own error amount (its *offset*) to subtract from all of its readings.

```text
readings: (n_sensors, n_times)
offsets:  (n_sensors,)
result:   (n_sensors, n_times)
```

The tempting code is `readings - offsets`. Run it on a 3 by 3 example:

```python
import numpy as np

readings = np.array([[10.0, 11.0, 12.0],
                     [20.0, 21.0, 22.0],
                     [30.0, 31.0, 32.0]])
offsets = np.array([1.0, 2.0, 3.0])

result = readings - offsets   # BUG
print(result.shape)
print(result)
```

```text
(3, 3)
[[ 9.  9.  9.]
 [19. 19. 19.]
 [29. 29. 29.]]
```

The shape is exactly what you wanted. The numbers are wrong: `result[0, 1]` should be `11 - 1 = 10`, but it is `9`.

#### Why it happens

Broadcasting matches dimensions from the **right**. A 1-D array therefore pairs with the *columns*, even if you think of its entries as belonging to rows.

```text
BUG                               FIX
readings   3  3                   readings                3  3
offsets       3  <- columns       offsets[:, np.newaxis]  3  1  <- 3 pairs with rows
result     3  3                   result                  3  3
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" role="img" aria-label="Which offset each cell receives, buggy versus intended (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Which offset each cell receives (svg_diagram)</title>  
<text x="260" y="18" text-anchor="middle" font-size="14">Which offset lands in which cell? (svg_diagram)</text>  
<text x="115" y="44" text-anchor="middle">Bug: varies by column</text>  
<text x="395" y="44" text-anchor="middle">Intended: varies by row</text>  
<g fill="`#e89b00`" fill-opacity="0.35">  
<rect x="40" y="56" width="50" height="36" /><rect x="90" y="92" width="50" height="36" /><rect x="140" y="128" width="50" height="36" />  
<rect x="320" y="56" width="50" height="36" /><rect x="370" y="92" width="50" height="36" /><rect x="420" y="128" width="50" height="36" />  
</g>  
<g fill="none" stroke="currentColor">  
<path d="M40 56H190M40 92H190M40 128H190M40 164H190M40 56V164M90 56V164M140 56V164M190 56V164" />  
<path d="M320 56H470M320 92H470M320 128H470M320 164H470M320 56V164M370 56V164M420 56V164M470 56V164" />  
</g>  
<g text-anchor="middle">  
<text x="65" y="79">−1</text><text x="115" y="79">−2</text><text x="165" y="79">−3</text>  
<text x="65" y="115">−1</text><text x="115" y="115">−2</text><text x="165" y="115">−3</text>  
<text x="65" y="151">−1</text><text x="115" y="151">−2</text><text x="165" y="151">−3</text>  
<text x="345" y="79">−1</text><text x="395" y="79">−1</text><text x="445" y="79">−1</text>  
<text x="345" y="115">−2</text><text x="395" y="115">−2</text><text x="445" y="115">−2</text>  
<text x="345" y="151">−3</text><text x="395" y="151">−3</text><text x="445" y="151">−3</text>  
</g>  
<text x="260" y="196" text-anchor="middle">Shaded diagonal cells agree, so checking only those proves nothing.</text>  
</svg>

#### The procedure

```mermaid
flowchart TD
    A["1. Write the intended output shape from the spec"] --> B["2. Trace every intermediate shape"]
    B --> C["3. Write a tiny loop reference"]
    C --> D["4. Build non-square data with distinct values"]
    D --> E{"5. Same shape as reference?"}
    E -- "no, or an error" --> F["Fix which axes pair up"]
    E -- yes --> G{"6. Same values?"}
    G -- no --> F
    F --> B
    G -- yes --> H["Ship the array code and keep the loop in the test"]
```

#### Step 3: why a loop can judge the array code

The spec, for one cell, is:

$$
\text{result}_{ij} = \text{readings}_{ij} - \text{offsets}_i
$$

The loop copies that sentence directly. Writing `offsets[i]` states outright that offsets follow rows. No shapes are stretched, so there is no broadcasting rule to get wrong.

#### The finished module

Save this as `calibrate.py`. This is the **production** code, meaning the code your program actually runs on real data.

```python
import numpy as np
from numpy.typing import NDArray

def subtract_offsets(
    readings: NDArray[np.float64], offsets: NDArray[np.float64]
) -> NDArray[np.float64]:
    """readings (n, t) and offsets (n,) -> result (n, t)."""
    # Guard: reject inputs whose shapes do not match the spec.
    if readings.ndim != 2 or offsets.shape != (readings.shape[0],):
        raise ValueError(
            f"need (n, t) and (n,), got {readings.shape} and {offsets.shape}"
        )
    # (n, t) - (n, 1): the offsets now pair with rows.
    return readings - offsets[:, np.newaxis]
```

The guard checks the *inputs*. It cannot check your arithmetic: the buggy line would pass the same guard. That is why you also need a test.

Save this as `test_calibrate.py` in the same folder. Following the test-first habit from ch02.it07, you would write it *before* the function body, and watch it fail against a body that only says `raise NotImplementedError`.

```python
import numpy as np
import pytest
from numpy.typing import NDArray

from calibrate import subtract_offsets

def reference(
    readings: NDArray[np.float64], offsets: NDArray[np.float64]
) -> NDArray[np.float64]:
    """Slow and obvious. For verification only."""
    n_rows, n_cols = readings.shape
    out = np.zeros((n_rows, n_cols))
    for i in range(n_rows):
        for j in range(n_cols):
            out[i, j] = readings[i, j] - offsets[i]
    return out

@pytest.mark.parametrize(
    "n_rows, n_cols", [(2, 3), (3, 2), (3, 3), (1, 4), (4, 1)]
)
def test_matches_reference(n_rows: int, n_cols: int) -> None:
    readings = np.arange(n_rows * n_cols, dtype=np.float64).reshape(n_rows, n_cols)
    offsets = np.arange(1, n_rows + 1, dtype=np.float64) * 100.0  # all distinct
    expected = reference(readings, offsets)
    got = subtract_offsets(readings, offsets)
    assert got.shape == expected.shape          # shape first
    np.testing.assert_allclose(got, expected)   # then values

def test_rejects_column_offsets() -> None:
    with pytest.raises(ValueError):
        subtract_offsets(np.zeros((2, 3)), np.zeros((2, 1)))
```

Run it with `python -m pytest test_calibrate.py`.

#### Step 4: why the test shapes matter

Put the buggy line back into `calibrate.py`. Here is what each test shape does:

| `readings` shape | What the bug does | Is it detected? |
| --- | --- | --- |
| `(2, 3)` | `ValueError` | Yes, loudly |
| `(3, 2)` | `ValueError` | Yes, loudly |
| `(3, 3)` | Right shape, wrong values | Only by comparing values |
| `(1, 4)` | Right answer by luck | **No**, the single offset belongs everywhere |
| `(4, 1)` | Returns `(4, 4)` | Yes, by comparing shapes |

**Misconception refuted:** "Testing with square arrays is enough." A square array lets a vector pair with the wrong axis without complaint. A test that checks only the shape would pass.

---

### Faded Example

**Spec:** `scores` has shape `(n_students, n_tests)`. Return each score minus *that student's* mean score. A colleague wrote:

```python
result = scores - scores.mean(axis=1)
```

> [!question] Fill the blanks  
> Use this square input:
>
> 
>
```python
scores = np.array([[1.0, 2.0, 6.0],
                   [10.0, 20.0, 30.0],
                   [4.0, 5.0, 6.0]])
```
>
> **A.** The shape of `scores.mean(axis=1)` is ______.
>
> **B.** The buggy `result` has shape ______. Its first row is ______.
>
> **C.** Complete the fix and the reference:
>
> 
>
```python
def deviations(scores: NDArray[np.float64]) -> NDArray[np.float64]:
    means = scores.mean(axis=1, keepdims=____)
    return scores - means


def reference(scores: NDArray[np.float64]) -> NDArray[np.float64]:
    n_students, n_tests = scores.shape
    out = np.zeros(____)
    for i in range(n_students):
        total = 0.0
        for j in range(n_tests):
            total += ____
        for j in range(n_tests):
            out[i, j] = ____
    return out
```
>
> **D.** With a `(2, 3)` input, the buggy line would ______.

> [!check]- Answer & Why  
> **A.** `(3,)`. `axis=1` names the dimension that collapses, leaving one mean per student: `[3, 20, 5]`.
>
> **B.** Shape `(3, 3)`, first row `[-2, -18, 1]`. The three means were subtracted across the *columns*.
>
> **C.** `keepdims=True` gives means of shape `(3, 1)`, which pairs with rows. The other blanks are `(n_students, n_tests)`, `scores[i, j]`, and `scores[i, j] - total / n_tests`.
>
> The correct result is:
>
> 
>
```text
[[ -2.  -1.   3.]
 [-10.   0.  10.]
 [ -1.   0.   1.]]
```
>
> Quick extra check: deviations from a mean add up to zero, so every row must sum to 0. The buggy first row sums to -19.
>
> **D.** Raise `ValueError`, because `(2, 3)` and `(2,)` are incompatible. Non-square data turns this silent bug into a loud one.

---

### Boundary Conditions & Failure Modes

Non-square data is a strong tool, but it does not catch everything.

| Situation | Why it slips through | Defence |
| --- | --- | --- |
| `(n,)` combined with `(n, 1)` | Gives `(n, n)` for every `n` | Assert the shape of the intermediate array |
| Forgotten `axis`, as in `scores - scores.mean()` | A single number (a *scalar*) broadcasts with every shape | Compare values with the reference |
| A dimension of size 1 | The wrong pairing may happen to be correct | Also test sizes of 2 or more |
| All offsets equal | Wrong pairing gives the same numbers | Use distinct values |

**The test itself can broadcast.** This assertion is unsafe:

```python
assert (got == expected).all()
```

If `got` is `(3, 3)` with three identical rows, and `expected` is one such row with shape `(3,)`, the comparison stretches `expected` and passes. Assert `got.shape == expected.shape` first. The `np.testing` helpers reject most shape mismatches, but by default they still let a scalar stand in for a whole array, so keep the explicit shape check.

**The reference can be wrong too.** If you misread the spec, both versions may agree on the same mistake. Work out one off-diagonal cell by hand from the spec. In the sensor example, `readings[0, 1] - offsets[0]` is `11 - 1 = 10`.

**The reference is never the production path.** It runs Python instructions for every element, which is slow on large arrays. Keep it in the test file and feed it tiny inputs.

---

### Exit Check (Unassisted Problem & Transfer)

Start from blank files. Do not scroll up while writing.

> [!question] Unassisted problem: stall revenue
>
> - `units`: shape `(n_stalls, n_products)`
> - `price`: shape `(n_products,)`
> - `line_fee`: shape `(n_stalls,)`, a fee that a stall pays on each of its product lines
> - Result: `net[s, p] = units[s, p] * price[p] - line_fee[s]`
>
> 1. Predict what `units * price - line_fee` does when `units` has shape `(3, 3)`, `(2, 3)`, and `(3, 1)`.
> 2. Write `revenue.py` with type annotations and a shape guard.
> 3. Write `test_revenue.py` with a loop reference, parametrized shapes, shape and value checks, and one rejection test.
> 4. Run it with `python -m pytest test_revenue.py`.

> [!check]- Answer & Why  
> **Predictions:**
>
> - `(3, 3)`: returns `(3, 3)` with wrong values, because the fees pair with products.
> - `(2, 3)`: raises `ValueError`, because 3 and 2 cannot pair.
> - `(3, 1)`: returns `(3, 3)` instead of `(3, 1)`, because a length-3 vector meets a size-1 column.
>
> `revenue.py`:
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def net_revenue(
    units: NDArray[np.float64],
    price: NDArray[np.float64],
    line_fee: NDArray[np.float64],
) -> NDArray[np.float64]:
    if units.ndim != 2:
        raise ValueError(f"units must be 2-D, got {units.shape}")
    n_stalls, n_products = units.shape
    if price.shape != (n_products,) or line_fee.shape != (n_stalls,):
        raise ValueError(f"bad shapes: {price.shape}, {line_fee.shape}")
    return units * price - line_fee[:, np.newaxis]
```
>
> `price` needs no new axis because it already belongs to the last dimension, the columns. `line_fee` belongs to rows, so it needs the shape `(n_stalls, 1)`.
>
> `test_revenue.py`:
>
> 
>
```python
import numpy as np
import pytest
from numpy.typing import NDArray

from revenue import net_revenue


def reference(
    units: NDArray[np.float64],
    price: NDArray[np.float64],
    line_fee: NDArray[np.float64],
) -> NDArray[np.float64]:
    n_stalls, n_products = units.shape
    out = np.zeros((n_stalls, n_products))
    for s in range(n_stalls):
        for p in range(n_products):
            out[s, p] = units[s, p] * price[p] - line_fee[s]
    return out


@pytest.mark.parametrize("n, m", [(2, 3), (3, 2), (3, 3), (1, 4), (3, 1)])
def test_matches_reference(n: int, m: int) -> None:
    units = np.arange(1, n * m + 1, dtype=np.float64).reshape(n, m)
    price = np.arange(1, m + 1, dtype=np.float64) * 10.0
    line_fee = np.arange(1, n + 1, dtype=np.float64)
    expected = reference(units, price, line_fee)
    got = net_revenue(units, price, line_fee)
    assert got.shape == expected.shape
    np.testing.assert_allclose(got, expected)


def test_rejects_wrong_fee_length() -> None:
    with pytest.raises(ValueError):
        net_revenue(np.zeros((2, 3)), np.zeros(3), np.zeros(3))
```

> [!question] Transfer: the perfect model that scores badly  
> Mean squared error is the average of the squared differences between predictions and true values. Here `pred` has shape `(n, 1)` and `target` has shape `(n,)`.
>
> 
>
```python
def mse(pred: NDArray[np.float64], target: NDArray[np.float64]) -> float:
    return float(((pred - target) ** 2).mean())


pred = np.array([[1.0], [2.0], [3.0]])
target = np.array([1.0, 2.0, 3.0])
print(mse(pred, target))
```
>
> 1. What prints, and why is it not `0.0`?
> 2. Why can't a check on the final output's shape find this?
> 3. Would a "non-square" input help?
> 4. From memory, write a loop reference and a fixed version.

> [!check]- Answer & Why
>
> 1. About `1.333`. `pred - target` is `(3, 3)`, holding every prediction minus every target:
>
> 
>
```text
[[ 0. -1. -2.]
 [ 1.  0. -1.]
 [ 2.  1.  0.]]
```
>
> The squares add to 12, and 12 / 9 is about 1.333.
>
> 2. `.mean()` with no `axis` collapses everything into one number. The wrong `(3, 3)` shape is created and destroyed inside one line. You must check the **intermediate** shape.
> 3. No. The number of rows in `pred` must equal the length of `target`, and `pred` must have one column. The `(n,)` with `(n, 1)` mistake is silent for any `n`. A loop reference with non-matching predictions and targets exposes it for `n` of 2 or more.
> 4. Reference and fix:
>
> 
>
```python
def mse_reference(
    pred: NDArray[np.float64], target: NDArray[np.float64]
) -> float:
    n = target.shape[0]
    total = 0.0
    for i in range(n):
        total += (pred[i, 0] - target[i]) ** 2
    return float(total / n)


def mse(pred: NDArray[np.float64], target: NDArray[np.float64]) -> float:
    if target.ndim != 1 or pred.shape != (target.shape[0], 1):
        raise ValueError(f"need (n, 1) and (n,), got {pred.shape}, {target.shape}")
    errors = pred[:, 0] - target   # integer index drops the column axis
    assert errors.shape == target.shape
    return float((errors ** 2).mean())
```
>
> The guard matters: without it, `pred[:, 0]` would quietly ignore extra columns.
>
> A useful test is `pred = [[2], [4], [9]]` against `target = [1, 2, 3]`. The differences are 1, 2, and 6, so both functions should give `41 / 3`.

**You pass this gate** if you wrote both modules unaided, predicted each shape before running, and can explain why `(3, 3)` test data alone is not enough. If not, redo the stall problem tomorrow from a blank file.

---

### Retention Anchors

**Decision triggers**

- A 1-D array should follow **rows**: add an axis with `[:, np.newaxis]`.
- A reduction result goes back into arithmetic: state `axis`, and consider `keepdims=True`.
- `(n, 1)` appears near `(n,)`: trace it, because `(n, n)` is likely.

**Invariants** (facts that must always hold)

- You write the intended output shape *before* running the code.
- Tests check shape first, then values.
- The loop reference lives in the test file, and production uses array operations.

**Error traps**

- "It ran, so it is right." Running proves only that nothing raised.
- "It passed on 3 by 3." Square data can hide swapped axes.
- "It passed on non-square data, so all shapes are fine." Intermediate arrays can still expand silently.

**One line to remember:** name the shape you want, trace the shape you get, and compare against a loop you can read.
