## Conditional, Cumulative, and Ordering Operations

### Advance Organizer

**Goal.** Replace three kinds of slow Python loop with NumPy array operations, typed from memory.

| Your loop does this | Plain meaning | New tool |
| --- | --- | --- |
| `if ... else` on each element | **choose** | `np.where(cond, a, b)`: take from `a` where `cond` is `True`, otherwise from `b` |
| keeps a running total, or compares neighbors | **accumulate** or **difference** | `np.cumsum(x)`: all the running totals. `np.diff(x)`: each element minus the one before it |
| remembers where the biggest value was, or ranks items | **locate** or **order** | `np.argmax(x)`: the *position* of the largest value. `np.argsort(x)`: the positions that would put `x` in sorted order |

**Prerequisite refreshers.**

- *Silent broadcast bugs:* NumPy can stretch mismatched shapes into a valid but wrong result, so predict and assert shapes.
- *Masks and integer-array indexing:* `x[mask]` selects where the mask is `True`, and `x[idx]` selects the listed positions.

**When this applies.** Use these tools when NumPy has a ready-made operation for your loop's rule. Some loops have no clean replacement, and you will meet one below.

> [!question] Entry Prediction  
> Predict both results before reading on.
>
> 
>
```python
import numpy as np

# A: intended to be the mean of every 3 neighboring values
x = np.array([2.0, 4.0, 6.0, 8.0, 10.0])
c = np.cumsum(x)
print((c[3:] - c[:-3]) / 3)

# B: intended to avoid dividing by zero
d = np.array([4.0, 0.0, 5.0])
print(np.where(d != 0, 100.0 / d, 0.0))
```
>
> How many numbers does A print? Does B show any message besides its result?

> [!check]- Answer & Why  
> **A prints two numbers, 6 and 8.** There are three windows, with means 4, 6 and 8. The first one is silently lost. `c` is `[2, 6, 12, 20, 30]`, and every subtraction removes a total that ends *before* a window. No entry of `c` stands for "nothing added yet", so the first window has nothing to subtract.
>
> **B gives the values 25, 0, 20, and also a `RuntimeWarning: divide by zero encountered in divide`.** `100.0 / d` is computed for all three elements before `np.where` gets to choose.

---

### Conceptual Why + Worked Example

Our concrete data is five days of sales:

```python
sales = np.array([80.0, 120.0, 100.0, 60.0, 140.0])   # shape (5,)
```

#### Step 1: Choose with `np.where`

The task is to find how far each day went above a target of 100. Here is the loop:

```python
excess = np.zeros(sales.shape)
for i in range(sales.shape[0]):
    if sales[i] >= 100.0:
        excess[i] = sales[i] - 100.0
    else:
        excess[i] = 0.0
```

The array version states the same three things (test, value if true, value if false) in one call:

```python
excess = np.where(sales >= 100.0, sales - 100.0, 0.0)   # values: 0, 20, 0, 0, 40
```

The three inputs follow the broadcasting rules, so the single number `0.0` stretches to shape `(5,)`.

**Misconception 1: "`np.where` computes only the branch it picks."** It does not. `np.where` is a function, and Python computes every argument *before* calling a function. It selects between finished results.

```mermaid
flowchart LR
    C["d != 0<br/>shape (3,)"] --> W["np.where selects<br/>element by element"]
    A["100.0 / d<br/>all 3 divisions already run<br/>shape (3,)"] --> W
    B["0.0<br/>one number"] --> W
    W --> R["result<br/>shape (3,)"]
```

When an operation must not run on some elements, apply a mask to the **input** first:

```python
d = np.array([4.0, 0.0, 5.0])
out = np.zeros(d.shape)          # default answer for skipped positions
ok = d != 0                      # which positions are safe
out[ok] = 100.0 / d[ok]          # divide only those: values 25, 0, 20
```

#### Step 2: Accumulate with `cumsum`

You have traced an accumulator loop in a state table before:

| `i` | `sales[i]` | `total` after adding |
| --- | --- | --- |
| 0 | 80 | 80 |
| 1 | 120 | 200 |
| 2 | 100 | 300 |
| 3 | 60 | 360 |
| 4 | 140 | 500 |

`np.cumsum(sales)` returns that whole last column: `80, 200, 300, 360, 500`. A plain `sum` keeps only the final row.

`np.diff(sales)` goes the other way and subtracts neighbors: `40, -20, -40, 80`. Five values have only four gaps, so the shape goes from `(n,)` to `(n-1,)`.

#### Step 3: Rolling mean from a prefix array

A **window** is a run of `w` neighboring values. A **rolling mean** is the mean of each window as it slides right by one.

A loop re-adds `w` numbers for every window. To reuse work, put a `0` in front of the running totals. This is called a **prefix array**: `prefix[i]` is the sum of the first `i` values.

| `i` | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| `prefix[i]` | 0 | 80 | 200 | 300 | 360 | 500 |

The window starting at position 1 with `w = 3` is `120 + 100 + 60 = 280`. That equals `prefix[4] - prefix[1] = 360 - 80`. In general, a window's sum is `prefix[start + w] - prefix[start]`.

Slicing does this for every `start` at once:

```mermaid
flowchart TD
    X["x<br/>(n,)"] -->|"np.cumsum"| C["running totals<br/>(n,)"]
    C -->|"concatenate a 0 in front"| P["prefix<br/>(n+1,)"]
    P -->|"prefix from w onward"| R["total at each window's end<br/>(n+1-w,)"]
    P -->|"prefix without last w"| L["total before each window<br/>(n+1-w,)"]
    R --> S["subtract, then divide by w<br/>(n-w+1,)"]
    L --> S
```

#### Step 4: Locate and order

`sales.max()` answers "what is the largest value?" (140). `np.argmax(sales)` answers "**where** is it?" (position 4).

`np.argsort(sales)` returns positions in smallest-to-largest order: `3, 0, 2, 1, 4`. Positions are useful because they can reorder a partner array, such as day names, the same way.

For largest first, sort the negated values: `np.argsort(-sales, kind="stable")` gives `4, 1, 2, 0, 3`. A **stable** sort keeps tied items in their original order.

#### The complete module

Save this as `shop_signals.py` and run `python shop_signals.py`. No output means every check passed.

```python
"""Conditional, cumulative, and ordering operations on daily sales."""

import numpy as np
from numpy.typing import NDArray

def excess_over(sales: NDArray[np.float64], target: float) -> NDArray[np.float64]:
    """Amount above target per day, else 0. (n,) -> (n,)"""
    assert sales.ndim == 1
    return np.where(sales >= target, sales - target, 0.0)

def rolling_mean(x: NDArray[np.float64], w: int) -> NDArray[np.float64]:
    """Mean of every full window of width w. (n,) -> (n-w+1,)"""
    assert x.ndim == 1
    if not 1 <= w <= x.shape[0]:        # bad widths fail loudly here
        raise ValueError(f"w must be in 1..{x.shape[0]}, got {w}")
    prefix = np.concatenate((np.zeros(1), np.cumsum(x)))   # (n+1,)
    window_sums = prefix[w:] - prefix[:-w]                 # (n+1-w,)
    return window_sums / w

def rolling_mean_loop(x: NDArray[np.float64], w: int) -> NDArray[np.float64]:
    """Slow, obvious reference used only to check rolling_mean."""
    out = np.zeros(x.shape[0] - w + 1)
    for start in range(out.shape[0]):
        total = 0.0
        for j in range(start, start + w):
            total += x[j]
        out[start] = total / w
    return out

def first_day_reaching(sales: NDArray[np.float64], goal: float) -> int | None:
    """First position where the running total reaches goal, or None."""
    assert sales.ndim == 1
    if sales.shape[0] == 0:             # argmax rejects empty arrays
        return None
    hit = np.cumsum(sales) >= goal      # booleans, (n,)
    i = int(np.argmax(hit))             # True counts above False: first True
    if not hit[i]:                      # all False also gives position 0
        return None
    return i

def rank_days(sales: NDArray[np.float64]) -> NDArray[np.intp]:
    """Positions from largest to smallest; ties keep original order."""
    assert sales.ndim == 1
    return np.argsort(-sales, kind="stable")   # intp: NumPy's index integer

if __name__ == "__main__":
    s = np.array([80.0, 120.0, 100.0, 60.0, 140.0])
    np.testing.assert_allclose(excess_over(s, 100.0), [0, 20, 0, 0, 40])
    np.testing.assert_allclose(np.diff(s), [40, -20, -40, 80])
    np.testing.assert_allclose(rolling_mean(s, 3), [100, 280 / 3, 100])
    for width in range(1, 6):
        np.testing.assert_allclose(rolling_mean(s, width), rolling_mean_loop(s, width))
    assert first_day_reaching(s, 300.0) == 2
    assert first_day_reaching(s, 501.0) is None
    np.testing.assert_array_equal(rank_days(s), [4, 1, 2, 0, 3])
```

**Why this is faster.** The loop does about $(n-w+1) \times w$ additions, one Python step at a time. The prefix version does about $n$ additions and at most $n$ subtractions inside NumPy's compiled code (code already translated into machine instructions).

---

### Faded Example

Now the data has two dimensions: 3 stores (rows) by 4 days (columns). `axis=1` means "move along the days, separately for each store".

> [!question] Fill the five blanks  
> Write each result's **shape** first, then the code.
>
> 
>
```python
sales = np.array([[3, 9, 4, 1],
                  [7, 2, 8, 5],
                  [6, 6, 1, 2]])        # (3, 4)
n_stores, n_days = sales.shape

running  = ...   # 1: running total for each store
change   = ...   # 2: day-to-day change for each store
best_day = ...   # 3: column of each store's best day
best_val = ...   # 4: each store's value on its best day (use best_day)
met      = ...   # 5: 1 if the store's total >= 16, else 0
```

> [!check]- Answer & Why
>
> 
>
```python
running  = np.cumsum(sales, axis=1)               # (3, 4)
change   = np.diff(sales, axis=1)                 # (3, 3)
best_day = np.argmax(sales, axis=1)               # (3,)
best_val = sales[np.arange(n_stores), best_day]   # (3,)
met      = np.where(sales.sum(axis=1) >= 16, 1, 0)  # (3,)
```
>
> 1. Rows are `[3, 12, 16, 17]`, `[7, 9, 17, 22]`, `[6, 12, 13, 15]`. Accumulating keeps the shape.
> 2. Rows are `[6, -5, -3]`, `[-5, 6, -3]`, `[0, -5, 1]`. There is one fewer column because 4 days have 3 gaps.
> 3. The result is `[1, 2, 0]`. The `axis=1` dimension collapses. Store 2 has a tie (6, 6), and `argmax` returns the first.
> 4. The result is `[9, 8, 6]`. The two index arrays are paired up: (0, 1), (1, 2), (2, 0).
> 5. The totals are `[17, 22, 15]`, so the result is `[1, 1, 0]`.

> [!question] Shape debugging  
> A teammate writes these two lines. Neither raises an error. What does each produce?
>
> 
>
```python
a = sales[:, best_day]
b = np.argmax(sales)
```

> [!check]- Answer & Why  
> **`a` has shape `(3, 3)`, not `(3,)`.** The `:` keeps every row, and `best_day` then selects three columns for *each* row: `[[9, 4, 3], [2, 8, 7], [6, 1, 6]]`. The wanted values sit only on the diagonal. `assert a.shape == (n_stores,)` catches this.
>
> **`b` is the single number 1.** Without `axis`, `argmax` reads the grid as one flat row-major line. Recover the location with `b // n_days` (row 0) and `b % n_days` (column 1).

---

### Boundary Conditions & Failure Modes

#### Defaults and shapes

| Call without `axis` on a 2D array | What happens |
| --- | --- |
| `np.cumsum(a)` | flattens first, giving 1D |
| `np.argmax(a)` | flattens first, giving one flat position |
| `np.diff(a)` | works along the **last** axis |
| `np.argsort(a)` | works along the **last** axis |

Write `axis=` explicitly on 2D data. Two `np.where` traps also involve shape:

- A condition of shape `(3, 1)` with values of shape `(3,)` broadcasts to `(3, 3)`.
- `np.where(cond)` with no `a` and `b` returns a tuple of position arrays, not chosen values.

#### Values that mislead

| Trap | Why it happens | Defense |
| --- | --- | --- |
| `argmax(mask)` returns 0 when nothing is `True` | all values tie at `False` | check `mask[i]` |
| `argmax` on an empty array raises `ValueError` | there is no position to return | check the length |
| tied items change order | default `argsort` does not promise tie order | `kind="stable"` |
| `argsort(x)[::-1]` with a stable sort reverses ties | the whole order is flipped | sort `-x` (signed or float types) |
| `-x` or `np.diff(x)` gives huge numbers on unsigned types | unsigned integers cannot hold negatives and wrap around | create the array with a signed dtype |
| rolling width `w = 0` raises a shape error | `-0` is `0`, so `prefix[:-0]` is empty | validate `1 <= w` |
| `w` far too large returns an empty array | out-of-range slices are empty, not errors | validate `w <= n` |

#### When a loop is the right answer

**Misconception 2: "Every loop can be vectorized cleanly."** Consider a tank that starts empty, cannot go below 0, and cannot exceed a capacity of 10.

```python
def tank_levels(changes: NDArray[np.float64], cap: float) -> NDArray[np.float64]:
    out = np.zeros(changes.shape)
    level = 0.0
    for i in range(changes.shape[0]):
        level = min(cap, max(0.0, level + changes[i]))  # uses the LIMITED level
        out[i] = level
    return out
```

For changes `5, -8, 12, -3`:

| Method | Levels |
| --- | --- |
| loop (correct) | 5, 0, **10**, **7** |
| `cumsum`, then limit to 0..10 | 5, 0, **9**, **6** |

`cumsum` remembers the impossible level of -3 and carries it forward. Limiting afterward cannot repair the history.

Depending on the previous step does not by itself force a loop, since `cumsum` does that too. The question is whether a ready-made operation implements **your** update rule. If none does so clearly, keep a tested loop. If it is too slow, you can compile it with a tool such as Numba, which turns Python numeric loops into machine code.

---

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Work from blank files, then run your tests before opening any answer.

> [!question] Unassisted: `signals.py` and `test_signals.py`  
> Write three typed functions for 1D float arrays, using no Python loops.
>
> 1. `biggest_jump(temps)`: return the position of the **later** reading in the largest change, up or down. Raise `ValueError` for fewer than 2 readings. For `[20, 22, 15, 16, 24]` the answer is `4`.
> 2. `window_flags(x, w, limit)`: for every full window of width `w`, give 1 if its total is **greater than** `limit`, else 0. Reject invalid `w`. For `[4, 1, 6, 2, 7]`, `w=2`, `limit=7`, the answer is `[0, 0, 1, 1]`.
> 3. `top_k_indices(x, k)`: return the positions of the `k` largest values, largest first, ties in original order. Allow `0 <= k <= n`. For `[5, 9, 9, 1]`, `k=3`, the answer is `[1, 2, 0]`.
>
> Include tests for a downward jump and for invalid inputs.

> [!check]- Answer & Why  
> `signals.py`:
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def biggest_jump(temps: NDArray[np.float64]) -> int:
    assert temps.ndim == 1
    if temps.shape[0] < 2:
        raise ValueError("need at least 2 readings")
    size = np.abs(np.diff(temps))          # (n-1,)
    return int(np.argmax(size)) + 1        # gap i ends at reading i+1


def window_flags(x: NDArray[np.float64], w: int, limit: float) -> NDArray[np.intp]:
    assert x.ndim == 1
    if not 1 <= w <= x.shape[0]:
        raise ValueError("invalid window width")
    prefix = np.concatenate((np.zeros(1), np.cumsum(x)))
    sums = prefix[w:] - prefix[:-w]        # (n-w+1,)
    return np.where(sums > limit, 1, 0)


def top_k_indices(x: NDArray[np.float64], k: int) -> NDArray[np.intp]:
    assert x.ndim == 1
    if not 0 <= k <= x.shape[0]:
        raise ValueError("invalid k")
    return np.argsort(-x, kind="stable")[:k]
```
>
> `test_signals.py`:
>
> 
>
```python
import numpy as np
import pytest

from signals import biggest_jump, top_k_indices, window_flags


def test_jumps_up_and_down() -> None:
    assert biggest_jump(np.array([20.0, 22.0, 15.0, 16.0, 24.0])) == 4
    assert biggest_jump(np.array([10.0, 3.0, 5.0])) == 1


def test_flags_and_ranking() -> None:
    x = np.array([4.0, 1.0, 6.0, 2.0, 7.0])
    np.testing.assert_array_equal(window_flags(x, 2, 7.0), [0, 0, 1, 1])
    ties = np.array([5.0, 9.0, 9.0, 1.0])
    np.testing.assert_array_equal(top_k_indices(ties, 3), [1, 2, 0])


def test_invalid_inputs() -> None:
    with pytest.raises(ValueError):
        biggest_jump(np.array([1.0]))
    with pytest.raises(ValueError):
        window_flags(np.array([1.0, 2.0]), 0, 1.0)
    with pytest.raises(ValueError):
        top_k_indices(np.array([1.0]), 2)
```
>
> **Key reasoning:** `np.abs` makes a fall of 7 count as size 7. The `+ 1` converts a gap position into a reading position. The leading zero preserves the first window.

> [!question] Transfer: rolling mean for every row  
> Write `rolling_mean_rows(x, w)` for shape `(rows, n)`, returning `(rows, n-w+1)` with no loops. Test it on `[[1, 2, 3, 4], [10, 20, 30, 40]]` with `w=2`. Predict every intermediate shape before running.

> [!check]- Answer & Why
>
> 
>
```python
def rolling_mean_rows(x: NDArray[np.float64], w: int) -> NDArray[np.float64]:
    assert x.ndim == 2
    n_rows, n_cols = x.shape
    if not 1 <= w <= n_cols:
        raise ValueError("invalid window width")
    zeros = np.zeros((n_rows, 1))                                   # (rows, 1)
    totals = np.cumsum(x, axis=1)                                   # (rows, n)
    prefix = np.concatenate((zeros, totals), axis=1)                # (rows, n+1)
    return (prefix[:, w:] - prefix[:, :-w]) / w                     # (rows, n-w+1)
```
>
> The expected values are `[[1.5, 2.5, 3.5], [15, 25, 35]]`. The idea matches the 1D version, but every step must preserve the rows: a **column** of zeros, `axis=1` twice, and `:` before each column slice. The two rows have very different sizes, so mixing them would be obvious.

> [!question] Debug and decide  
> **(a)** With 2D `x`, this line raises `ValueError: all the input arrays must have same number of dimensions`. Why?
>
> 
>
```python
np.concatenate((np.zeros(1), np.cumsum(x, axis=1)), axis=1)
```
>
> **(b)** Which needs a loop: a running total since the start, or a running total that resets to 0 after it exceeds 100?

> [!check]- Answer & Why  
> **(a)** `np.zeros(1)` is 1D with shape `(1,)`, while the totals are 2D. Joining side by side needs one zero per row: `np.zeros((x.shape[0], 1))`.
>
> **(b)** The **resetting** total is the one to write as a loop. Where the next reset happens depends on the total since the previous reset. A plain running total is exactly the rule `cumsum` implements.

---

### Retention Anchors

**Decision triggers**

| When you think... | Reach for... |
| --- | --- |
| "for each element, A or B" | `np.where(cond, A, B)` |
| "A must not run on some elements" | mask the input, then assign |
| "total so far" | `np.cumsum` |
| "change from the previous one" | `np.diff` |
| "sum of every window" | prefix array, then `prefix[w:] - prefix[:-w]` |
| "where is the biggest?" | `np.argmax` |
| "rank them" or "top k" | `np.argsort(-x, kind="stable")[:k]` |
| "my rule needs its own earlier, altered output" | look for a matching operation; otherwise loop |

**Invariants**

- `where` output has the broadcast shape of its three inputs.
- `cumsum` along an axis keeps the shape. `diff` shortens that axis by 1.
- A prefix array has length `n+1`. The number of full windows is `n-w+1`.
- `argmax` and `argsort` return **positions**, not values.

**Common error traps**

- Expecting `np.where` to skip the unchosen calculation.
- Forgetting the leading zero and losing the first window.
- Treating a position of 0 from `argmax` as proof of a match.
- Omitting `axis` on 2D data.
- Using `a[:, idx]` when you meant one value per row: `a[np.arange(n_rows), idx]`.
