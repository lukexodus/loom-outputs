## Adding Axes for Pairwise Computation

### Advance Organizer

**Goal.** From a blank file, you will write a function that compares **every** item in one collection with **every** item in another, with no Python loop over the items. You will label the shape of each array along the way and estimate its memory use before running it.

**What you already know:**

- **Broadcasting rules:** NumPy lines shapes up from the right, and two sizes are compatible if they are equal or one of them is 1 (the size-1 side is stretched).
- **Reductions along an axis:** in `a.sum(axis=k)`, axis `k` is the one that disappears.

**New words:**

| Term | Plain meaning |
| --- | --- |
| **Pairwise / all-pairs** | One answer for every possible (first item, second item) combination |
| **Intermediate array** | An array created partway through a calculation, on the way to the answer |
| **View** | A new way of looking at the same stored numbers, without copying them |

**When this procedure applies.** Use it for questions containing "each ... against every ...": distances from every home to every shop, or gaps between every arrival and every departure. If you only need item 0 with item 0, item 1 with item 1, and so on, ordinary `a - b` is enough.

---

### Entry Prediction

> [!question] Predict before running
>
> 
>
```python
import numpy as np

x = np.array([1.0, 4.0, 9.0])   # shape (3,)
col = x.reshape(3, 1)           # shape (3, 1), same three numbers

a = x - x
b = col - x
```
>
> What are the **shape** and **values** of `a` and of `b`?

> [!check]- Answer & Why  
> `a` has shape `(3,)` and values `[0, 0, 0]`. The shapes match, so each element is subtracted from its partner.
>
> `b` has shape `(3, 3)`:
>
> 
>
```text
[[ 0. -3. -8.]
 [ 3.  0. -5.]
 [ 8.  5.  0.]]
```
>
> **Why:** `(3,)` is padded on the left to `(1, 3)`. Now `(3, 1)` meets `(1, 3)`. Each size-1 axis stretches, giving `(3, 3)`.
>
> **Misconception refuted:** "`(n,)` and `(n, 1)` behave the same in arithmetic." They hold the same numbers, but `(n,)` has one axis and `(n, 1)` has two. That difference turns `n` answers into `n × n` answers.

---

### Conceptual Why + Worked Example

#### Step 1: `np.newaxis` inserts an axis of size 1

`np.newaxis` is written inside square brackets. It adds a new axis of length 1 **at the position where you write it**.

```python
x = np.array([1.0, 4.0, 9.0])       # (3,)
column = x[:, np.newaxis]           # (3, 1)  new axis after the existing one
row = x[np.newaxis, :]              # (1, 3)  new axis before the existing one
print(np.shares_memory(x, column))  # True: a view, no numbers copied
```

`np.newaxis` is another name for `None`, so you will also see `x[:, None]`. Both mean the same thing.

#### Step 2: Put the two collections on different axes

To get every pair, the first collection must vary **down the rows** and the second must vary **across the columns**. Broadcasting then fills in the grid. This is the **all-pairs pattern**, also called the **outer** pattern.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 230" width="100%" style="max-width:420px" role="img" aria-label="(svg_diagram) A column and a row broadcast into a 3 by 3 grid of differences">  
<title>(svg_diagram) All-pairs grid: column minus row</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<path d="M30 90h60v120h-60z M30 130h60 M30 170h60" />  
<path d="M130 30h180v40h-180z M190 30v40 M250 30v40" />  
<path d="M130 90h180v120h-180z M130 130h180 M130 170h180 M190 90v120 M250 90v120" />  
<path d="M96 150h26 M116 145l6 5-6 5 M220 72v14 M215 80l5 6 5-6" />  
</g>  
<g fill="currentColor" font-family="monospace" font-size="14" text-anchor="middle">  
<text x="220" y="20">row (1, 3)</text>  
<text x="60" y="80">column (3, 1)</text>  
<text x="160" y="55">1</text><text x="220" y="55">4</text><text x="280" y="55">9</text>  
<text x="60" y="115">1</text><text x="60" y="155">4</text><text x="60" y="195">9</text>  
<text x="160" y="115">0</text><text x="220" y="115">-3</text><text x="280" y="115">-8</text>  
<text x="160" y="155">3</text><text x="220" y="155">0</text><text x="280" y="155">-5</text>  
<text x="160" y="195">8</text><text x="220" y="195">5</text><text x="280" y="195">0</text>  
<text x="220" y="226">column - row → (3, 3)</text>  
</g>  
</svg>

Cell `[i, j]` holds `x[i] - x[j]`. The row number picks the first item, and the column number picks the second.

#### Step 3: The same idea for points with several coordinates

Now take 3 points on a flat map, each with 2 coordinates. The shape is `(n, d) = (3, 2)`, where `n` is the number of points and `d` is the number of coordinates per point.

The straight-line (**Euclidean**) distance comes from Pythagoras: subtract the coordinates, square, add, and take the square root.

$$
\text{dist}_{ij}=\sqrt{\sum_{k}(p_{ik}-p_{jk})^2}
$$

Here $\sum_k$ means "add over every coordinate $k$".

The plan is to give each role its own axis:

| Array | Axis 0: first point | Axis 1: second point | Axis 2: coordinate |
| --- | --- | --- | --- |
| `points[:, np.newaxis, :]` | 3 | **1** | 2 |
| `points[np.newaxis, :, :]` | **1** | 3 | 2 |
| difference | 3 | 3 | 2 |

Save this as `distances.py` (in your virtual environment, with NumPy installed):

```python
import numpy as np
from numpy.typing import NDArray

def pairwise_dist(points: NDArray[np.float64]) -> NDArray[np.float64]:
    """Return (n, n) distances between the rows of an (n, d) array."""
    if points.ndim != 2:  # fail early with a clear message
        raise ValueError(f"expected shape (n, d), got {points.shape}")

    first = points[:, np.newaxis, :]   # (n, 1, d): varies down the rows
    second = points[np.newaxis, :, :]  # (1, n, d): varies across columns
    diff = first - second              # (n, n, d): every pair, per coordinate
    squared = diff ** 2                # (n, n, d): removes the signs
    sq_dist = squared.sum(axis=-1)     # (n, n): coordinate axis collapses
    return np.sqrt(sq_dist)            # (n, n): back to distance units

if __name__ == "__main__":
    pts = np.array([[0.0, 0.0], [3.0, 4.0], [6.0, 0.0]])  # (3, 2)
    result = pairwise_dist(pts)
    expected = np.array([[0.0, 5.0, 6.0], [5.0, 0.0, 5.0], [6.0, 5.0, 0.0]])
    np.testing.assert_allclose(result, expected)
    print(result)
```

Run `python distances.py`:

```text
[[0. 5. 6.]
 [5. 0. 5.]
 [6. 5. 0.]]
```

`axis=-1` means "the last axis", which here is the coordinate axis.

**Trace one cell, `[0, 1]`:**

| Stage | Value |
| --- | --- |
| `first[0, 0]` | `[0, 0]` |
| `second[0, 1]` | `[3, 4]` |
| `diff[0, 1]` | `[-3, -4]` |
| `squared[0, 1]` | `[9, 16]` |
| `sq_dist[0, 1]` | `25` |
| result `[0, 1]` | `5` |

#### Step 4: Pin the behaviour with tests

Save as `test_distances.py` and run `python -m pytest`:

```python
import numpy as np
import pytest

from distances import pairwise_dist

def test_one_point_has_zero_distance_to_itself() -> None:
    np.testing.assert_allclose(pairwise_dist(np.array([[2.0, 7.0]])), [[0.0]])

def test_rejects_one_dimensional_input() -> None:
    with pytest.raises(ValueError):
        pairwise_dist(np.array([1.0, 2.0]))
```

#### Step 5: Debugging a shape error

Suppose the new axis lands in the wrong slot:

```python
pts = np.zeros((3, 2))
pts[:, :, np.newaxis] - pts[np.newaxis, :, :]
# ValueError: operands could not be broadcast together with shapes (3,2,1) (1,3,2)
```

Read the two shapes from the error and line them up from the right:

| Position | Left | Right | Verdict |
| --- | --- | --- | --- |
| last | 1 | 2 | OK, the 1 stretches |
| middle | **2** | **3** | **fails** |
| first | 3 | 1 | OK |

**Diagnosis:** the left array should be `(3, 1, 2)` but is `(3, 2, 1)`. Move `np.newaxis` to the middle slot.

#### Step 6: Count the memory before you run

**Memory cost** is the number of elements multiplied by the bytes per element. A `float64` takes 8 bytes. NumPy reports the total as `.nbytes`.

```python
import numpy as np

points = np.zeros((1000, 3))
diff = points[:, np.newaxis, :] - points[np.newaxis, :, :]
print(diff.shape, diff.nbytes)  # (1000, 1000, 3) 24000000
```

That is 24 million bytes (24 MB) produced from an input of only 24,000 bytes. Here is `pairwise_dist` with 10,000 points in 3 coordinates (1 GB = one billion bytes):

```mermaid
flowchart TD
    P["points (n, d): 240 KB"] --> A["first (n, 1, d): view, no new numbers"]
    P --> B["second (1, n, d): view, no new numbers"]
    A --> D["diff (n, n, d): 2.4 GB"]
    B --> D
    D --> S["squared (n, n, d): 2.4 GB"]
    S --> Q["sq_dist (n, n): 0.8 GB"]
    Q --> R["result (n, n): 0.8 GB"]
```

Each named array stays alive until the function returns, so the **peak** (the most memory in use at one moment) is about **6.4 GB**. The views are free, but the arrays computed from them are not.

**Misconception refuted:** "Vectorizing never needs more memory than looping." Suppose you only want the single largest distance. This loop keeps just a few extra numbers at a time:

```python
largest = 0.0
n, d = points.shape
for i in range(n):
    for j in range(n):
        total = 0.0
        for k in range(d):
            total += (points[i, k] - points[j, k]) ** 2
        largest = max(largest, total ** 0.5)
```

The vectorized `pairwise_dist(points).max()` is much faster, but it builds gigabytes of arrays at `n = 10_000`. You trade memory for speed. Both versions still do work that grows with `n × n × d`, so doubling `n` roughly quadruples it.

---

### Faded Example

Now compare **two different** collections: `a` with shape `(n, d)` and `b` with shape `(m, d)`. The result must be `(n, m)`.

> [!question] Fill the five blanks  
> Add this to `distances.py`. Write down every shape **before** running.
>
> 
>
```python
def cross_dist(
    a: NDArray[np.float64], b: NDArray[np.float64]
) -> NDArray[np.float64]:
    """Return (n, m) distances from each row of a to each row of b."""
    if a.ndim != 2 or b.ndim != 2 or a.shape[1] != b.shape[1]:
        raise ValueError(f"need (n, d) and (m, d), got {a.shape}, {b.shape}")

    diff = a[____] - b[____]              # shape: ____
    sq_dist = (diff ** 2).sum(axis=____)  # shape: ____
    return np.sqrt(sq_dist)
```
>
> Then predict the output for:
>
> 
>
```python
a = np.array([[0.0, 0.0], [6.0, 8.0]])
b = np.array([[3.0, 4.0], [0.0, 8.0], [6.0, 0.0]])
```

> [!check]- Answer & Why
>
> 
>
```python
    diff = a[:, np.newaxis, :] - b[np.newaxis, :, :]  # (n, m, d)
    sq_dist = (diff ** 2).sum(axis=-1)                # (n, m)
```
>
> Output, with shape `(2, 3)`:
>
> 
>
```text
[[5. 8. 6.]
 [5. 6. 8.]]
```
>
> **Why:** `a` owns axis 0 and `b` owns axis 1, so each gets a size-1 placeholder where the other one varies. The coordinate axis stays last in both, so matching coordinates are subtracted. Summing over it leaves one number per pair.
>
> `n` and `m` may differ. `d` must match, because a distance needs the same coordinates on both sides.

---

### Boundary Conditions & Failure Modes

#### The intermediates do not fit: process in chunks

A **chunk** is a small batch of rows. Compare one chunk against all points, shrink that block to the answer you need, then move on.

Add this to `distances.py`, below your `cross_dist`:

```python
def farthest_per_point(
    points: NDArray[np.float64], chunk: int
) -> NDArray[np.float64]:
    """For each row, return the distance to its farthest row. Shape (n,)."""
    if chunk < 1:
        raise ValueError("chunk must be at least 1")
    n = points.shape[0]
    result = np.zeros(n)                                # (n,)
    for start in range(0, n, chunk):                    # 0, chunk, 2*chunk, ...
        stop = start + chunk
        block = cross_dist(points[start:stop], points)  # (c, n)
        result[start:stop] = block.max(axis=1)          # (c,)
    return result
```

Here `c` is the number of rows in the current chunk. It can be smaller on the last pass, and slicing past the end is safe.

This still has a Python loop, but it runs once per **chunk**, not once per pair. With `n = 10_000`, `d = 3` and `chunk = 100`:

- There are only 100 loop passes.
- `diff` is `(100, 10000, 3)`, which is 24 MB.
- Peak extra memory is roughly 64 MB, instead of several GB. The arrays inside `cross_dist` are released when it returns.

#### Where the model breaks

| Situation | What happens | What to do |
| --- | --- | --- |
| You must **return** the full matrix and `n = 100_000` | The result alone is 80 GB | Chunking the intermediates is not enough. Keep only a smaller summary, if that answers the question |
| Input type is `uint8` (whole numbers 0 to 255) | `5 - 10` wraps around to `251` | Convert first: `np.array(raw, dtype=np.float64)` |
| Memory is tight but the arrays nearly fit | `float64` uses 8 bytes per element | `float32` uses 4, at the price of fewer digits of precision |
| You need matched pairs only | All-pairs does far more work than needed | Use `a - b` directly |

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked code. Start each program from an empty file.

#### Problem 1: Write a module and its tests

> [!question] Arrival and departure gaps  
> Write `gaps.py` with two typed functions:
>
> - `gap_table(arrivals, departures)`: inputs of shapes `(n,)` and `(m,)`. Cell `[i, j]` of the `(n, m)` result is `departures[j] - arrivals[i]`. Raise `ValueError` unless both inputs are 1-D.
> - `longest_wait(arrivals, departures)`: shape `(n,)`, the largest gap for each arrival. Assume `m` is at least 1.
>
> Comment every array shape. Write `test_gaps.py` using arrivals `[9.0, 12.0]` and departures `[10.0, 13.0, 15.0]`, plus one invalid-input test. No loops.

> [!check]- Answer & Why
>
> 
>
```python
# gaps.py
import numpy as np
from numpy.typing import NDArray


def gap_table(
    arrivals: NDArray[np.float64], departures: NDArray[np.float64]
) -> NDArray[np.float64]:
    if arrivals.ndim != 1 or departures.ndim != 1:
        raise ValueError("both inputs must be 1-D")
    rows = arrivals[:, np.newaxis]    # (n, 1)
    cols = departures[np.newaxis, :]  # (1, m)
    return cols - rows                # (n, m)


def longest_wait(
    arrivals: NDArray[np.float64], departures: NDArray[np.float64]
) -> NDArray[np.float64]:
    return gap_table(arrivals, departures).max(axis=1)  # (n,)
```
>
> 
>
```python
# test_gaps.py
import numpy as np
import pytest

from gaps import gap_table, longest_wait

ARRIVALS = np.array([9.0, 12.0])
DEPARTURES = np.array([10.0, 13.0, 15.0])


def test_gap_table() -> None:
    expected = [[1.0, 4.0, 6.0], [-2.0, 1.0, 3.0]]
    np.testing.assert_allclose(gap_table(ARRIVALS, DEPARTURES), expected)


def test_longest_wait() -> None:
    np.testing.assert_allclose(longest_wait(ARRIVALS, DEPARTURES), [6.0, 3.0])


def test_rejects_2d() -> None:
    with pytest.raises(ValueError):
        gap_table(np.zeros((2, 1)), DEPARTURES)
```
>
> **Why:** the position of the new axis decides which input labels the rows. The order of subtraction decides only the sign. `max(axis=1)` collapses the departure axis, leaving one value per arrival.

#### Problem 2: Shape debugging

> [!question] Diagnose without running  
> `a` has shape `(4, 3)` and `b` has shape `(6, 3)`.
>
> 
>
```python
diff = a[:, np.newaxis, :] - b[:, np.newaxis, :]
```
>
> State both operand shapes, find the failing position, fix the line, and give the result shape.

> [!check]- Answer & Why  
> The operands are `(4, 1, 3)` and `(6, 1, 3)`. From the right: `3` matches `3`, `1` matches `1`, then **4 against 6 fails**, so NumPy raises `ValueError`.
>
> Fix:
>
> 
>
```python
diff = a[:, np.newaxis, :] - b[np.newaxis, :, :]  # (4, 6, 3)
```
>
> **Why:** both inputs had claimed axis 0 for their own rows. For all pairs, `a` must vary along axis 0 and `b` along axis 1.

#### Problem 3: Transfer

> [!question] Count neighbours when the full grid cannot fit  
> You have `n = 200_000` map points with shape `(n, 2)`, stored as `float64`. For each point, count the **other** points within distance `radius`.
>
> 1. How large would the full `(n, n, 2)` difference array be?
> 2. Write a typed `count_within(points, radius, chunk)` returning shape `(n,)`.
> 3. How large is one chunk's difference array when `chunk = 100`?
>
> Hint: adding up `True`/`False` values counts the `True` ones.

> [!check]- Answer & Why  
> **1.** $200{,}000 \times 200{,}000 \times 2 \times 8 = 640$ billion bytes, or **640 GB**.
>
> **2.**
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def _count_block(
    block: NDArray[np.float64], points: NDArray[np.float64], radius: float
) -> NDArray[np.int64]:
    diff = block[:, np.newaxis, :] - points[np.newaxis, :, :]  # (c, n, d)
    near = (diff ** 2).sum(axis=-1) <= radius ** 2             # (c, n), bool
    return near.sum(axis=1) - 1                                # (c,)


def count_within(
    points: NDArray[np.float64], radius: float, chunk: int
) -> NDArray[np.int64]:
    if points.ndim != 2 or radius < 0 or chunk < 1:
        raise ValueError("need (n, d) points, radius >= 0, chunk >= 1")
    n = points.shape[0]
    counts = np.zeros(n, dtype=np.int64)  # (n,)
    for start in range(0, n, chunk):
        stop = start + chunk
        counts[start:stop] = _count_block(points[start:stop], points, radius)
    return counts


if __name__ == "__main__":
    pts = np.array([[0.0, 0.0], [1.0, 0.0], [5.0, 0.0]])
    np.testing.assert_array_equal(count_within(pts, 2.0, chunk=2), [1, 1, 0])
```
>
> **3.** $100 \times 200{,}000 \times 2 \times 8 = 320$ million bytes, or **320 MB**. The squared copy and the smaller arrays add to the peak, so lower `chunk` if memory is short.
>
> **Why:**
>
> - Each block is reduced to counts straight away, so the `n × n` grid never exists.
> - Subtracting 1 removes each point's match with itself. A duplicate point at the same location still counts as another point.
> - Comparing squared distance with `radius ** 2` gives the same yes/no answer for a non-negative radius, and skips the square root.
> - Chunking saves memory, but the amount of arithmetic still grows with `n × n`.

**Pass standard:** all three solved without looking back, with shapes written down before running. If Problem 2 was hard, redraw the Step 3 axis table. If Problem 3 was hard, rewrite `farthest_per_point` from memory.

---

### Retention Anchors

**Decision triggers**

| When you hear... | Reach for... |
| --- | --- |
| "every A against every B", 1-D | `a[:, np.newaxis]` with `b[np.newaxis, :]` |
| "every A against every B", points | `a[:, np.newaxis, :]` with `b[np.newaxis, :, :]` |
| "one number per pair" | Reduce over the coordinate axis, `axis=-1` |
| "one number per A" | Then reduce over the B axis, `axis=1` |
| "`n` is large" | Count bytes first, then chunk and reduce |

**Invariants**

- `np.newaxis` adds an axis of size 1 and copies no numbers.
- Shapes go `(n, 1, d)` with `(1, m, d)` → `(n, m, d)` → `(n, m)`.
- Intermediate bytes are `n × m × d × bytes per element`.

**Error traps**

- `(n,)` is not `(n, 1)`.
- A short line of code can allocate gigabytes.
- Both inputs getting the new axis in slot 0 does not give all pairs.
- Chunking cannot shrink a result that you insist on keeping in full.
