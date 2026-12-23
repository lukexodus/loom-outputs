## Numerical Correctness: Precision, NaN, and Seeds

### Advance Organizer

**Where you are:** Chapter 6, Vectorization and Broadcasting. You can compute on whole arrays without Python loops. This unit checks whether the numbers that come out can be trusted. Next, you will build a complete numerical pipeline from a blank file.

**Refreshers:**

- **Reductions (ch06.it02):** `grid.sum(axis=1)` collapses the column dimension and leaves one total per row.
- **Float bytes (ch00.it08):** a float has a fixed number of bytes, so most real numbers, including `0.1`, are stored as the nearest available value.

**The problem solved.** Your loop-free grid functions can have correct shapes and still go wrong in three ways:

| Failure | What you see | Tool in this unit |
| --- | --- | --- |
| Small rounding errors pile up | A total is slightly, or badly, off | Tolerances chosen on purpose |
| A missing or undefined value slips in | `nan` spreads, or silently disappears | `np.isnan`, `np.isfinite` |
| Random test data changes every run | A failure you cannot reproduce | `np.random.default_rng(seed)` |

> [!question] Entry Prediction  
> Write down both outputs before opening the answer. `np.cumsum(a)[-1]` is the total of `a`, added strictly from left to right.
>
> 
>
```python
import numpy as np

a = np.array([1e16, 1.0, 1.0])
print(np.cumsum(a)[-1] == np.cumsum(a[::-1])[-1])   # A

x = np.array([3.0, np.nan, 5.0])
print((x == np.nan).sum())                          # B
```

> [!check]- Answer & Why  
> **A prints `False`.** The same three numbers added in a different order give different totals, because each intermediate total is rounded before the next addition.
>
> **B prints `0`.** `nan` is defined to compare unequal to everything, including itself, so `==` can never find it.

---

### Concrete-to-Abstract Model

#### 1. Rounding error accumulates

**Concrete case.** Near `1e16`, neighboring `float64` values are 2 apart. That gap is called the **spacing**. A result that falls between two neighbors must be rounded to one of them.

| Order | Addition | Exact answer | Stored answer |
| --- | --- | --- | --- |
| Forward | `1e16 + 1` | 10000000000000001 | 10000000000000000 |
| Forward | previous `+ 1` | 10000000000000001 | 10000000000000000 |
| Reversed | `1 + 1` | 2 | 2 |
| Reversed | `2 + 1e16` | 10000000000000002 | 10000000000000002 |

In the forward order, each `1` is lost separately. In the reversed order, the two small values first combine into a `2`, which is large enough to survive.

**`float32` hits this much sooner.** It uses 4 bytes per value instead of 8.

| Property | `float32` | `float64` (default) |
| --- | --- | --- |
| Reliable decimal digits, roughly | 7 | 15 to 16 |
| Spacing near 1.0 | about `1.2e-7` | about `2.2e-16` |
| Spacing near 16,777,216 | `2.0` | about `3.7e-9` |

You can check any of these with `np.spacing(np.float32(16_777_216))`. In `float32`, `16_777_216 + 1` gives `16_777_216` again.

**Scale it up.** Add one million copies of `0.1`. The ideal answer is 100000.

```python
import numpy as np

small = np.zeros(1_000_000, dtype=np.float32) + 0.1

print(np.cumsum(small)[-1])           # about 100958.34
print(small.sum())                    # about 100000.01
print(small.sum(dtype=np.float64))    # about 100000.0015
```

| Method | Error | Why |
| --- | --- | --- |
| `cumsum` in `float32` | about 958 | Each addition rounds a large running total coarsely |
| `.sum()` in `float32` | about 0.008 | NumPy can add in blocks and combine them, keeping partial totals smaller |
| `.sum(dtype=np.float64)` | about 0.0015 | The running total is precise. What remains comes from `0.1` already being rounded in `float32` |

NumPy's block method does not apply to every axis and memory layout, so do not rely on it for accuracy. `float32` halves the memory (4 MB here instead of 8 MB). That is its benefit, and early precision loss is its cost.

#### 2. So compare with a chosen tolerance

`np.testing.assert_allclose(actual, expected, rtol=..., atol=...)` passes when every element satisfies:

$$
|\text{actual} - \text{expected}| \le \text{atol} + \text{rtol} \times |\text{expected}|
$$

- `rtol`, the **relative tolerance**, is an allowed error as a fraction of the expected value.
- `atol`, the **absolute tolerance**, is an allowed error in the value's own units.

The defaults are `rtol=1e-7` and `atol=0`. Near zero, a relative allowance shrinks to nothing:

```python
leftover = 0.1 + 0.2 - 0.3                          # about 5.6e-17, not 0
np.testing.assert_allclose(leftover, 0.0)               # fails
np.testing.assert_allclose(leftover, 0.0, atol=1e-12)   # passes
```

Choose a tolerance from the error your problem can accept, before running the test. Rough starting points are `rtol=1e-12` for short `float64` calculations and `rtol=1e-5` for short `float32` ones. Set `atol` when the expected value can be zero. If a test fails, find the size of the error and its cause before loosening anything.

#### 3. NaN: the value that means "no valid number"

**NaN** ("Not a Number") is a special float. It appears when data is marked missing with `np.nan`, or from undefined operations such as `np.sqrt(-1.0)` or an array `0.0 / 0.0`. NumPy usually prints a warning and keeps running.

**Propagation** means a calculation that receives NaN returns NaN:

```python
grid = np.array([[1.0, 2.0,    3.0],
                 [4.0, np.nan, 6.0]])      # shape (2, 3)
```

| Expression | Result | What happened |
| --- | --- | --- |
| `grid.sum(axis=1)` | `[6., nan]` | Only row 1 is affected |
| `grid.sum(axis=0)` | `[5., nan, 9.]` | Only column 1 is affected |
| `grid.sum()` | `nan` | Everything collapses into one poisoned value |
| `grid.argmax(axis=1)` | `[2, 1]` | In row 1 it returns the **position of the NaN** |

To detect it, use `np.isnan(grid)`, which returns a boolean array of the same shape. `np.isfinite(grid)` is stricter: it is `False` for NaN, `inf`, and `-inf`.

#### 4. Seeds make randomness repeatable

`np.random.default_rng(seed)` creates a **generator**: an object that produces numbers that look random but follow from its starting number, the **seed**. Each request for numbers (a **draw**) advances the generator's internal position.

```python
a = np.random.default_rng(7)
b = np.random.default_rng(7)

first = a.random(3)
print(np.array_equal(first, b.random(3)))   # True: same seed, same position
print(np.array_equal(first, a.random(3)))   # False: a has moved on
```

| Call | Produces |
| --- | --- |
| `rng.random(3)` | 3 floats from 0 up to, not including, 1 |
| `rng.integers(0, 10, size=5)` | 5 integers from 0 to 9 |
| `rng.normal(loc=20.0, scale=2.0, size=(4, 3))` | A (4, 3) grid with mean near 20 and standard deviation near 2 |

With no seed, `default_rng()` starts somewhere new on every run.

#### Structural model

```mermaid
flowchart TD
    S["Seed"] --> G["Generator with internal position"]
    G -->|"each draw advances it"| A["Input array"]
    A --> C{"All values finite?"}
    C -->|"no"| E["Raise ValueError with location"]
    C -->|"yes"| F["Vectorized computation in a chosen dtype"]
    F --> T["Compare to expected with rtol and atol"]
```

**Invariant:** same code, same NumPy version, same seed, and same order of draws give the same inputs. Those inputs are checked before computing, and float results are compared within a stated tolerance.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Spec:** return the total of each row of a 2-D grid. Reject non-finite input, and name the bad rows.

Rejecting is a deliberate policy: a total built from unknown data should not look like a real total.

Save as `quality.py`:

```python
import numpy as np
from numpy.typing import NDArray

def require_finite(grid: NDArray[np.float64]) -> None:
    bad = ~np.isfinite(grid)                      # same shape as grid
    if bad.any():
        row_has_bad = bad.any(axis=1)             # shape (n_rows,)
        bad_rows = np.arange(grid.shape[0])[row_has_bad]
        raise ValueError(f"non-finite values in rows {bad_rows.tolist()}")

def row_totals(grid: NDArray[np.float64]) -> NDArray[np.float64]:
    if grid.ndim != 2:
        raise ValueError(f"expected 2 dimensions, got {grid.ndim}")
    require_finite(grid)
    return grid.sum(axis=1)                       # shape (n_rows,)

def make_readings(
    rng: np.random.Generator, n_rows: int, n_cols: int
) -> NDArray[np.float64]:
    return rng.normal(loc=20.0, scale=2.0, size=(n_rows, n_cols))
```

| Step | Choice | Causal reason |
| --- | --- | --- |
| 1 | Check `ndim` first | `axis=1` only makes sense if there are two axes |
| 2 | `~np.isfinite` | One mask catches NaN and both infinities |
| 3 | `.any(axis=1)` | Like `max` along an axis: `True` if any entry in that row is `True` |
| 4 | Mask `np.arange(n_rows)` | Turns `[False, True]` into the row number `[1]`; `.tolist()` makes it a plain list |
| 5 | Pass `rng` as an argument | The caller controls the seed, so the function is testable |

Save as `test_quality.py` in the same folder:

```python
import numpy as np
import pytest

from quality import make_readings, row_totals

def test_row_totals_known_values() -> None:
    grid = np.array([[0.1, 0.2, 0.3], [1.0, 2.0, 3.0]])
    result = row_totals(grid)
    assert result.shape == (2,)
    np.testing.assert_allclose(result, [0.6, 6.0], rtol=1e-12)

def test_nan_is_rejected() -> None:
    grid = np.array([[1.0, 2.0, 3.0], [4.0, np.nan, 6.0]])
    with pytest.raises(ValueError, match=r"rows \[1\]"):
        row_totals(grid)

def test_same_seed_same_data() -> None:
    first = make_readings(np.random.default_rng(7), 4, 3)
    second = make_readings(np.random.default_rng(7), 4, 3)
    np.testing.assert_array_equal(first, second)

def test_random_grid_matches_tiny_loop() -> None:
    grid = make_readings(np.random.default_rng(7), 4, 3)   # not square
    expected = np.zeros(4)
    for row in range(4):
        for col in range(3):
            expected[row] += grid[row, col]
    np.testing.assert_allclose(row_totals(grid), expected, rtol=1e-12)
```

Run `python -m pytest test_quality.py`. All four tests should pass. In `pytest.raises`, `match=` also checks the error message; the backslashes make `[` and `]` count as ordinary characters.

None of these tests hard-codes a random value. NumPy does not guarantee that a seed yields identical numbers across NumPy versions, so compare two generators or compare against a reference computation.

#### Faded step: column means from `float32` data

> [!question] Fill the five blanks  
> Add this to `quality.py`. The input is stored as `float32`, but the running total must be `float64`. Errors must name bad **columns**. Before filling anything, write the shape of `bad` and of the result for input shape `(2, 3)`.
>
> 
>
```python
def column_means(grid: NDArray[np.float32]) -> NDArray[np.float64]:
    if grid.ndim != 2:
        raise ValueError(f"expected 2 dimensions, got {grid.ndim}")
    bad = ____                                           # 1
    if bad.any():
        bad_cols = np.arange(grid.shape[__])[bad.any(axis=__)]   # 2, 3
        raise ValueError(f"non-finite values in columns {bad_cols.tolist()}")
    return grid.mean(axis=__, dtype=____)                # 4, 5
```

> [!check]- Answer & Why
>
> 1. `~np.isfinite(grid)`, shape `(2, 3)`.
> 2. `1`, because there is one label per column.
> 3. `0`, which collapses rows and leaves shape `(3,)`.
> 4. `0`, giving one mean per column, shape `(3,)`.
> 5. `np.float64`, which sets the precision used for the calculation. The stored input stays `float32`.
>
> A test to add, importing `column_means` alongside the other functions:
>
> 
>
```python
def test_column_means() -> None:
    grid = np.array([[1, 2, 3], [3, 4, 8]], dtype=np.float32)
    result = column_means(grid)
    assert result.dtype == np.float64
    np.testing.assert_allclose(result, [2.0, 3.0, 5.5], rtol=1e-6)
```

> [!question] Shape debugging  
> Someone writes `bad.any(axis=1)` for blank 3. Predict what happens on a `(2, 3)` grid containing a NaN. What changes on a `(3, 3)` grid?

> [!check]- Answer & Why  
> On `(2, 3)`, `bad.any(axis=1)` has shape `(2,)`, but `np.arange(3)` has shape `(3,)`. NumPy raises `IndexError` because the boolean index does not match the array's length.
>
> On `(3, 3)`, the lengths happen to match. No error appears, and the message reports **row numbers labeled as columns**. Non-square test data exposes this bug.

#### Misconception repair 1: "`x == np.nan` finds missing values"

```python
x = np.array([3.0, np.nan, 5.0])
print(x == np.nan)    # [False False False]
print(np.isnan(x))    # [False  True False]
```

A related trap is that NaN does **not** always propagate. Comparisons with `<`, `>`, `<=`, `>=`, and `==` return an ordinary `False`:

```python
print(np.where(x > 0, x, 0.0))   # [3. 0. 5.]  the NaN became a plausible 0
print((x < 0).any())             # False       a "no negatives" check lets NaN pass
```

Check for NaN explicitly, before any comparison can hide it.

Testing tools differ here too. `np.testing.assert_allclose` treats NaNs in matching positions as equal by default, while `np.isclose(np.nan, np.nan)` is `False`. A passing `assert_allclose` therefore does not prove your result is free of NaN.

#### Misconception repair 2: "Float sums are the same in any order"

```python
print((0.1 + 0.2) + 0.3)   # 0.6000000000000001
print(0.1 + (0.2 + 0.3))   # 0.6
```

Integer addition within range can be regrouped freely. Float addition rounds after every step, so regrouping can change the result. Python 3.12's built-in `sum` uses extra error correction for floats, which can hide this effect. NumPy sums do not promise that correction.

---

### Exit Check (Production & Transfer)

Close the sections above and answer from memory.

> [!question] 1. Explain the cause  
> A colleague's `float32` total changes after the data is re-sorted, and their `==` test starts failing. They say the sort must have corrupted the data. Give the causal explanation and two changes you would make.

> [!check]- Answer & Why  
> Sorting changes the order of addition. Each running total is rounded to the available spacing, so different orders lose different small amounts. The values themselves can be intact.
>
> Possible changes: accumulate with `dtype=np.float64`, and replace `==` with `assert_allclose` using a tolerance justified by the required accuracy. To check the data itself, compare the sorted values of the input and output.

> [!question] 2. Build from a blank file  
> Write `hot.py` and `test_hot.py`. `flag_hot(readings, limit)` takes a `float64` array of shape `(n_sensors, n_times)` and returns one boolean per sensor: did its peak exceed `limit`?
>
> Requirements:
>
> - Full type annotations and no loops in the function.
> - Raise `ValueError` for a wrong number of dimensions or any non-finite value.
> - Test a known case, NaN rejection, and seeded non-square data against a loop reference.
>
> Then explain what would happen to a sensor with one NaN if you left out the guard.

> [!check]- Answer & Why
>
> 
>
```python
# hot.py
import numpy as np
from numpy.typing import NDArray


def flag_hot(readings: NDArray[np.float64], limit: float) -> NDArray[np.bool_]:
    if readings.ndim != 2:
        raise ValueError(f"expected 2 dimensions, got {readings.ndim}")
    if not np.isfinite(readings).all():
        raise ValueError("readings contain NaN or infinity")
    return readings.max(axis=1) > limit      # (n_sensors,)
```
>
> 
>
```python
# test_hot.py
import numpy as np
import pytest

from hot import flag_hot


def test_known_case() -> None:
    readings = np.array([[20.0, 31.0, 22.0], [19.0, 21.0, 30.0]])
    np.testing.assert_array_equal(flag_hot(readings, 30.0), [True, False])


def test_nan_rejected() -> None:
    with pytest.raises(ValueError):
        flag_hot(np.array([[20.0, np.nan]]), 30.0)


def test_matches_loop() -> None:
    readings = np.random.default_rng(3).normal(25.0, 4.0, size=(5, 4))
    expected = []
    for s in range(5):
        hot = False
        for t in range(4):
            if readings[s, t] > 28.0:
                hot = True
        expected.append(hot)
    np.testing.assert_array_equal(flag_hot(readings, 28.0), expected)
```
>
> Without the guard, that sensor's maximum is NaN, and `nan > limit` is `False`. The sensor is silently reported as not hot, even if its other readings were far above the limit.
>
> Booleans are exact, so `assert_array_equal` is appropriate and needs no tolerance.

> [!question] 3. Audit and repair  
> Find three weaknesses in this test of `row_totals`.
>
> 
>
```python
def test_totals() -> None:
    grid = np.random.default_rng().normal(20.0, 2.0, size=(3, 3))
    result = row_totals(grid)
    assert (result == grid.sum(axis=0)).all()
```

> [!check]- Answer & Why
>
> 1. **No seed:** a failing input cannot be recreated by rerunning.
> 2. **Wrong reference on a square grid:** `axis=0` gives column totals. The square shape lets the comparison run; a `(4, 3)` grid would expose the shape mismatch.
> 3. **Exact float equality:** a reference computed by a different addition order may differ by rounding.
>
> Repair it with a seeded `(4, 3)` grid, a loop reference for row totals, and `assert_allclose(result, expected, rtol=1e-12)`.

---

### Retention Anchors

**Core primitives**

- `np.testing.assert_allclose(actual, expected, rtol=..., atol=...)`
- `np.isnan(x)` and `np.isfinite(x)`
- `rng = np.random.default_rng(seed)`
- `.sum(dtype=np.float64)` and `.mean(dtype=np.float64)`

**Causal edges**

- Fixed bytes → gaps between floats → rounding at each step → order affects totals.
- NaN in arithmetic → NaN result. NaN in an ordered or `==` comparison → `False`, which can hide it.
- Same seed and same draws → same test data → reproducible failure.

**Boundary conditions**

- `float32` saves memory but loses precision sooner, especially in long accumulations.
- `float64` also rounds; it only does so at a finer scale.
- Integer arrays cannot hold NaN: assigning `np.nan` into one raises `ValueError`.
- Finite input does not guarantee finite output. Very large values can overflow to `inf`, and the mean of an empty array is NaN.
- A seed gives repeatability, not correctness or good coverage. Keep hand-picked edge cases.
- Seeded streams are not guaranteed to match across NumPy versions.
