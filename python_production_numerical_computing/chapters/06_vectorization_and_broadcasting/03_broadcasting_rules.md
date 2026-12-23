## Broadcasting Rules

### Advance Organizer

**Where this fits.** You can already apply one operation to every element of an array without a Python loop. So far the main cases have been two arrays of the same shape, or an array and one number.

**The problem.** Real data often has shapes that differ. A sales table has 3 shops and 4 drinks, but the price list has only 4 numbers. You want every shop's row multiplied by those prices, with no loop and no hand-made copies.

**Refreshers**

- **Universal functions:** a universal function (such as `+` or `*` on arrays) runs its element-by-element loop in compiled code instead of in Python.
- **Reshape:** `reshape` gives the same elements a new shape, reading them in row-major order (row by row).

**Words used in this unit**

| Word | Meaning |
| --- | --- |
| Shape | The tuple of sizes, such as `(3, 4)` for 3 rows and 4 columns |
| Axis | One position in the shape. In `(3, 4)`, axis 0 has size 3 and axis 1 has size 4 |
| Broadcasting | NumPy's rule for combining arrays of different shapes element by element |
| Trailing axis | The rightmost axis in a shape |
| Stretching | Reading the same value again along an axis of size 1 |

> [!question] Entry Prediction  
> Before reading on, write down a result shape or the word "error" for each of the last two lines.
>
> 
>
```python
import numpy as np

units = np.array([[2, 1, 3, 4],
                  [5, 2, 1, 1],
                  [1, 4, 2, 3]])         # 3 shops x 4 drinks
price = np.array([100, 120, 150, 90])    # one per drink
bonus = np.array([1, 2, 3])              # one per shop

units * price
units * bonus
```

> [!check]- Answer & Why  
> `units * price` has shape `(3, 4)`. The 4 prices line up with the 4 columns, and they are reused for each of the 3 rows.
>
> `units * bonus` raises `ValueError`. You meant "one per shop", but NumPy does not know what your numbers mean. It compares shapes from the **right**, so the 3 in `bonus` is compared with the 4 columns.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scaling by column

`units * price` multiplies every column by its own number.

|  | drink 0 (×100) | drink 1 (×120) | drink 2 (×150) | drink 3 (×90) |
| --- | --- | --- | --- | --- |
| shop 0 | 2 → 200 | 1 → 120 | 3 → 450 | 4 → 360 |
| shop 1 | 5 → 500 | 2 → 240 | 1 → 150 | 1 → 90 |
| shop 2 | 1 → 100 | 4 → 480 | 2 → 300 | 3 → 270 |

#### Step 2: Concrete scaling by row

To give each shop its own multiplier, turn `bonus` into a column with 3 rows and 1 column.

```python
units * bonus.reshape(3, 1)
# [[ 2  1  3  4]     row 0 times 1
#  [10  4  2  2]     row 1 times 2
#  [ 3 12  6  9]]    row 2 times 3
```

#### Step 3: Picture the stretch

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 170" width="100%" role="img" aria-label="Stretching size-1 dimensions (svg_diagram)">  
<title>Stretching size-1 dimensions (svg_diagram)</title>  
<g fill="currentColor" font-family="monospace" font-size="13" text-anchor="middle">  
<text x="90" y="18">price (4,) acts as (3,4)</text>  
<text x="420" y="18">bonus (3,1) acts as (3,4)</text>  
<text x="30" y="49">100</text><text x="70" y="49">120</text><text x="110" y="49">150</text><text x="150" y="49">90</text>  
<text x="30" y="77" opacity="0.6">100</text><text x="70" y="77" opacity="0.6">120</text><text x="110" y="77" opacity="0.6">150</text><text x="150" y="77" opacity="0.6">90</text>  
<text x="30" y="105" opacity="0.6">100</text><text x="70" y="105" opacity="0.6">120</text><text x="110" y="105" opacity="0.6">150</text><text x="150" y="105" opacity="0.6">90</text>  
<text x="360" y="49">1</text><text x="400" y="49" opacity="0.6">1</text><text x="440" y="49" opacity="0.6">1</text><text x="480" y="49" opacity="0.6">1</text>  
<text x="360" y="77">2</text><text x="400" y="77" opacity="0.6">2</text><text x="440" y="77" opacity="0.6">2</text><text x="480" y="77" opacity="0.6">2</text>  
<text x="360" y="105">3</text><text x="400" y="105" opacity="0.6">3</text><text x="440" y="105" opacity="0.6">3</text><text x="480" y="105" opacity="0.6">3</text>  
<text x="280" y="160">solid box = stored values; dashed box = same values read again</text>  
</g>  
<g fill="none" stroke="currentColor">  
<rect x="10" y="30" width="160" height="28" stroke-width="2" />  
<rect x="10" y="58" width="160" height="56" stroke-dasharray="4 3" opacity="0.6" />  
<rect x="340" y="30" width="40" height="84" stroke-width="2" />  
<rect x="380" y="30" width="120" height="84" stroke-dasharray="4 3" opacity="0.6" />  
<path d="M188 34 V108 M183 100 L188 110 L193 100" />  
<path d="M344 128 H494 M486 123 L496 128 L486 133" />  
</g>  
</svg>

#### Step 4: The aligned shape table

Write the two shapes so their **right ends** line up. A missing position on the left counts as 1.

| `units * price` | axis 0 | axis 1 |
| --- | --- | --- |
| `units` `(3, 4)` | 3 | 4 |
| `price` `(4,)` | *1 (filled in)* | 4 |
| **result** | **3** | **4** |

| `units * bonus` | axis 0 | axis 1 |
| --- | --- | --- |
| `units` `(3, 4)` | 3 | 4 |
| `bonus` `(3,)` | *1 (filled in)* | 3 |
| **result** |  | **4 vs 3: error** |

| `units * bonus.reshape(3, 1)` | axis 0 | axis 1 |
| --- | --- | --- |
| `units` `(3, 4)` | 3 | 4 |
| reshaped `bonus` `(3, 1)` | 3 | 1 |
| **result** | **3** | **4** |

#### Step 5: The invariant rule

1. Align the two shapes on the right.
2. Pad the shorter shape with 1s on the left.
3. In each column the sizes must be **equal**, or **one of them must be 1**. The result takes the size that is equal, or the size that is not the 1.
4. If any column fails, the whole operation raises `ValueError`.

For one column with sizes $a$ and $b$, the result size $r$ is:

$$
r = \begin{cases} a & \text{if } a = b \text{ or } b = 1 \\ b & \text{if } a = 1 \\ \text{error} & \text{otherwise} \end{cases}
$$

```mermaid
flowchart TD
    A["Align both shapes on the right"] --> B["Pad the shorter shape with 1s on the left"]
    B --> C{"Next column: sizes equal?"}
    C -- yes --> D["Result keeps that size"]
    C -- no --> E{"Is one of them 1?"}
    E -- yes --> F["Result takes the other size"]
    E -- no --> G["ValueError: no result"]
    D --> H{"Columns left?"}
    F --> H
    H -- yes --> C
    H -- no --> I["Result shape is complete"]
```

### First-Principles Mechanism & Misconceptions

#### Why size 1 can stretch

An array has **strides**: the number of bytes to move in memory when an index goes up by 1 along an axis. NumPy can treat a stretched axis as having stride 0. The index moves on, but the memory position stays put, so the same value is read again.

This also explains why only size 1 stretches. With one value there is only one thing to repeat. With 2 values and 4 slots, you might mean `1,2,1,2` or `1,1,2,2`. NumPy does not guess.

#### Misconception 1: "Shapes are aligned from the left"

> [!question] Predict  
> `g` has shape `(2, 5)`, `v` has shape `(2,)`, and `w` has shape `(5,)`. Which of `g + v` and `g + w` works?

> [!check]- Answer & Why  
> **Refute.** Left alignment would accept `g + v` (2 matches 2) and reject `g + w`. NumPy does the opposite.
>
|  | axis 0 | axis 1 |
| --- | --- | --- |
| `g` | 2 | 5 |
| `v` | *1* | 2 → **error** (5 vs 2) |
| `w` | *1* | 5 → **works**, result `(2, 5)` |
>
> 
>
```text
ValueError: operands could not be broadcast together with shapes (2,5) (2,)
```
>
> **Repair.** If `v` holds one value per row, write `g + v.reshape(2, 1)`. NumPy adds 1s only on the left, so you must add a trailing 1 yourself.

#### Misconception 2: "Broadcasting first builds full-size copies of the inputs"

`np.broadcast_to(a, shape)` shows how `a` looks when stretched to `shape`, so you can inspect it.

> [!question] Predict  
> `price` holds four 8-byte integers, so `price.strides` is `(8,)`. A real `(3, 4)` copy would have strides `(32, 8)`. What does this print?
>
> 
>
```python
price = np.array([100, 120, 150, 90], dtype=np.int64)
wide = np.broadcast_to(price, (3, 4))
print(wide.shape, wide.strides, np.shares_memory(price, wide))
```

> [!check]- Answer & Why
>
> 
>
```text
(3, 4) (0, 8) True
```
>
> **Refute.** The stride along the rows is **0** and the memory is shared. `wide` is a view that looks like 12 values but reads the 4 stored ones.
>
> **Repair.** Broadcasting reuses input values while it calculates. The **result** of `units * price` is still a new, real `(3, 4)` array with 12 stored values. You do not need to call `broadcast_to` before doing arithmetic.

#### Boundary conditions

| Situation | What happens |
| --- | --- |
| Sizes 2 and 4 in one column | Error. A length-2 axis never repeats to fill length 4, even though 4 is a multiple of 2 |
| Shorter shape | 1s are added on the left only |
| In-place form, `price *= units` | Error. The left side must keep shape `(4,)` and cannot hold a `(3, 4)` result |
| Joining with `np.concatenate` | This rule does not apply. It is for element-by-element operations |

### Contrasting Cases

| Shapes | Result | Reason |
| --- | --- | --- |
| `(3, 4)` and `()` (one number) | `(3, 4)` | Both axes are padded with 1 |
| `(3, 4)` and `(4,)` | `(3, 4)` | One value per column |
| `(3, 4)` and `(3, 1)` | `(3, 4)` | One value per row |
| `(2, 3, 4)` and `(3, 4)` | `(2, 3, 4)` | The same `(3, 4)` table is used for both blocks |
| **Non-example:** `(3, 4)` and `(3,)` | Error | Trailing sizes 4 and 3 differ |
| **Non-example:** `(3, 4)` and `(2,)` | Error | Trailing sizes 4 and 2 differ |

#### Worked Example A: predict a 3-axis shape

Find the shape of `x * y` where `x` is `(2, 3, 4)` and `y` is `(3, 1)`.

|  | axis 0 | axis 1 | axis 2 |
| --- | --- | --- | --- |
| `x` | 2 | 3 | 4 |
| `y`, padded | 1 | 3 | 1 |
| result | 2 | 3 | 4 |

- **Axis 2:** `y` has 1, so each of its values is reused 4 times.
- **Axis 1:** 3 equals 3, so they pair up one to one.
- **Axis 0:** `y` had no such axis. The padded 1 means `y` is reused for both blocks.

So element `x[i, j, k]` is multiplied by `y[j, 0]`.

#### Worked Example B: a typed, tested module

Activate your virtual environment, run `python -m pip install numpy pytest mypy ruff`, and put both files in one folder.

`scaling.py`

```python
"""Per-column and per-row scaling of a 2-D table."""

import numpy as np
from numpy.typing import NDArray

def scale_columns(
    table: NDArray[np.float64], factors: NDArray[np.float64]
) -> NDArray[np.float64]:
    """Multiply column j of table by factors[j]."""
    if table.ndim != 2:
        raise ValueError(f"table must be 2-D, got shape {table.shape}")
    n_cols = table.shape[1]
    if factors.shape != (n_cols,):
        raise ValueError(f"factors must have shape ({n_cols},), got {factors.shape}")
    return table * factors  # (n_rows, n_cols) * (n_cols,)

def scale_rows(
    table: NDArray[np.float64], factors: NDArray[np.float64]
) -> NDArray[np.float64]:
    """Multiply row i of table by factors[i]."""
    if table.ndim != 2:
        raise ValueError(f"table must be 2-D, got shape {table.shape}")
    n_rows = table.shape[0]
    if factors.shape != (n_rows,):
        raise ValueError(f"factors must have shape ({n_rows},), got {factors.shape}")
    return table * factors.reshape(n_rows, 1)  # (n_rows, n_cols) * (n_rows, 1)
```

`test_scaling.py`

```python
import numpy as np
import pytest

from scaling import scale_columns, scale_rows

UNITS = np.array([[2, 1, 3, 4], [5, 2, 1, 1], [1, 4, 2, 3]], dtype=np.float64)

def test_scale_columns() -> None:
    price = np.array([100.0, 120.0, 150.0, 90.0])
    expected = np.array(
        [[200, 120, 450, 360], [500, 240, 150, 90], [100, 480, 300, 270]]
    )
    np.testing.assert_array_equal(scale_columns(UNITS, price), expected)

def test_scale_rows() -> None:
    bonus = np.array([1.0, 2.0, 3.0])
    expected = np.array([[2, 1, 3, 4], [10, 4, 2, 2], [3, 12, 6, 9]])
    np.testing.assert_array_equal(scale_rows(UNITS, bonus), expected)

@pytest.mark.parametrize("bad_shape", [(3,), (2,), (4, 1)])
def test_scale_columns_rejects_wrong_shape(bad_shape: tuple[int, ...]) -> None:
    with pytest.raises(ValueError, match="factors"):
        scale_columns(UNITS, np.ones(bad_shape))

@pytest.mark.parametrize("bad_shape", [(4,), (2,), (3, 1)])
def test_scale_rows_rejects_wrong_shape(bad_shape: tuple[int, ...]) -> None:
    with pytest.raises(ValueError, match="factors"):
        scale_rows(UNITS, np.ones(bad_shape))
```

**Why each step is there**

| Step | Reason |
| --- | --- |
| Check `ndim` | "Row" and "column" only make sense here for a 2-D table |
| Check `factors.shape` | It states the contract (one factor per column or row) and names the bad argument |
| No reshape for columns | `(n_cols,)` already lines up with the trailing axis |
| `reshape(n_rows, 1)` for rows | It puts `n_rows` on axis 0 and a stretchable 1 on axis 1 |

**Run the quality gate**

```bash
python -m pytest test_scaling.py      # 8 passed
python -m mypy --strict scaling.py test_scaling.py
ruff check .
```

#### Faded Example: you supply the axes

> [!question] Fill the three blanks  
> `row_shares` divides each value by its row's total. `column_peak_fraction` divides each value by the largest value in its column.
>
> 
>
```python
"""Fractions of a row total and of a column peak."""

import numpy as np
from numpy.typing import NDArray


def row_shares(table: NDArray[np.float64]) -> NDArray[np.float64]:
    totals = table.sum(axis=____, keepdims=____)
    return table / totals


def column_peak_fraction(table: NDArray[np.float64]) -> NDArray[np.float64]:
    peaks = table.max(axis=____)
    return table / peaks
```
>
> Before running, write the shapes of `totals` and `peaks` for a `(2, 3)` table.

> [!check]- Answer & Why  
> The blanks are `axis=1`, `keepdims=True`, and `axis=0`.
>
> - `axis=1` collapses the columns and leaves one total per row. `keepdims=True` gives shape `(2, 1)`, which stretches across the 3 columns. Without it the shape is `(2,)`, which would be compared with 3 and fail.
> - `axis=0` collapses the rows and leaves one peak per column, shape `(3,)`. It already aligns on the right.
>
> `test_shares.py`
>
> 
>
```python
import numpy as np

from shares import column_peak_fraction, row_shares

TABLE = np.array([[1.0, 1.0, 2.0], [2.0, 4.0, 2.0]])


def test_row_shares() -> None:
    expected = np.array([[0.25, 0.25, 0.5], [0.25, 0.5, 0.25]])
    np.testing.assert_allclose(row_shares(TABLE), expected)


def test_column_peak_fraction() -> None:
    expected = np.array([[0.5, 0.25, 1.0], [1.0, 1.0, 1.0]])
    np.testing.assert_allclose(column_peak_fraction(TABLE), expected)
```

### Exit Check (Unassisted Production)

Close the notes above. Answer on paper or in a blank file before opening each key.

#### 1. Mechanism recall

> [!question] Explain it from memory  
> State the broadcasting rule. Then explain how a size-1 axis can be reused without being copied.

> [!check]- Answer & Why  
> Align the shapes on the right and pad the shorter one with 1s on the left. Each pair of sizes must be equal or contain a 1. The 1 takes the other size.
>
> Reuse works through a stride of 0: the index advances while the memory position stays the same. If your answer started from the left, redo Misconception 1.

#### 2. Discrimination

> [!question] Shape or error?  
> Draw an aligned table for each.
>
> - a) `(4, 3)` and `(3,)`
> - b) `(4, 3)` and `(4,)`
> - c) `(4, 3)` and `(4, 1)`
> - d) `(2, 5, 3)` and `(5, 1)`
> - e) `(6, 4)` and `(2,)`
> - f) `(7, 1, 5)` and `(1, 5)`

> [!check]- Answer & Why
>
| Case | Result | Why |
| --- | --- | --- |
| a | `(4, 3)` | Trailing 3 matches 3 |
| b | Error | Trailing 3 against 4. Matching the first axis does not help |
| c | `(4, 3)` | 4 matches 4, and the 1 stretches to 3 |
| d | `(2, 5, 3)` | Padded to `(1, 5, 1)` |
| e | Error | 4 against 2. Being a multiple does not help |
| f | `(7, 1, 5)` | Padded to `(1, 1, 5)` |

#### 3. Shape debugging

> [!question] Diagnose and repair  
> `readings` has shape `(2, 3)`.
>
> 
>
```python
totals = readings.sum(axis=1)
shares = readings / totals
```
>
> 
>
```text
ValueError: operands could not be broadcast together with shapes (2,3) (2,)
```
>
> Name the failing pair of sizes, give the cause, and write the fix. Then add a shape assertion that states what `totals` should be.

> [!check]- Answer & Why  
> The failing pair is 3 (columns of `readings`) against 2 (length of `totals`). The sum removed axis 1, so the row totals moved into the trailing position.
>
> 
>
```python
totals = readings.sum(axis=1, keepdims=True)
assert totals.shape == (readings.shape[0], 1)
shares = readings / totals
```
>
> `keepdims=True` keeps the collapsed axis with size 1, which is exactly the size that can stretch.

#### 4. Novel transfer: write a module from a blank file

> [!question] `tint.py` and `test_tint.py`  
> A colour image is an array of shape `(height, width, 3)`. The last axis holds red, green, and blue.
>
> Write `tint(image, gains, fade)` with type annotations:
>
> - `gains` has shape `(3,)`, one multiplier per colour.
> - `fade` has shape `(height,)`, one multiplier per image row.
> - Element `[r, c, k]` of the result is `image[r, c, k] * gains[k] * fade[r]`.
> - Wrong shapes raise `ValueError`.
> - Use no loops.
>
> Write the aligned shape table first. Then write at least one value test and one error test, using a height and width that you choose.

> [!check]- Answer & Why
>
|  | axis 0 | axis 1 | axis 2 |
| --- | --- | --- | --- |
| `image` | H | W | 3 |
| `gains`, padded | 1 | 1 | 3 |
| `fade` reshaped | H | 1 | 1 |
| result | H | W | 3 |
>
> `tint.py`
>
> 
>
```python
"""Colour gains per channel and a fade per image row."""

import numpy as np
from numpy.typing import NDArray


def tint(
    image: NDArray[np.float64],
    gains: NDArray[np.float64],
    fade: NDArray[np.float64],
) -> NDArray[np.float64]:
    """Return image[r, c, k] * gains[k] * fade[r] for every r, c, k."""
    if image.ndim != 3 or image.shape[2] != 3:
        raise ValueError(f"image must be (height, width, 3), got {image.shape}")
    height = image.shape[0]
    if gains.shape != (3,):
        raise ValueError(f"gains must have shape (3,), got {gains.shape}")
    if fade.shape != (height,):
        raise ValueError(f"fade must have shape ({height},), got {fade.shape}")
    return image * gains * fade.reshape(height, 1, 1)
```
>
> `test_tint.py`
>
> 
>
```python
import numpy as np
import pytest

from tint import tint


def test_tint_values_and_shape() -> None:
    got = tint(np.ones((2, 4, 3)), np.array([1.0, 2.0, 3.0]), np.array([1.0, 10.0]))
    assert got.shape == (2, 4, 3)
    np.testing.assert_array_equal(got[0, 0], [1.0, 2.0, 3.0])
    np.testing.assert_array_equal(got[1, 3], [10.0, 20.0, 30.0])


def test_tint_rejects_wrong_fade_length() -> None:
    with pytest.raises(ValueError, match="fade"):
        tint(np.ones((2, 4, 3)), np.ones(3), np.ones(4))
```
>
> `gains` needs no reshape because it already sits on the trailing axis. `fade` belongs to axis 0, so it needs two trailing 1s.

#### 5. Spiral link: grids, indices, row-major order

> [!question] Which factors touched this element?  
> The result of `units * price` has shape `(3, 4)` and is read in row-major order. Which `(row, column)` is at flat position 6? Which price was used there? Which `bonus` value would be used there in `units * bonus.reshape(3, 1)`?

> [!check]- Answer & Why  
> Row is `6 // 4 = 1` and column is `6 % 4 = 2`, so the element is `(1, 2)`. Check: `1 * 4 + 2 = 6`.
>
> The price is `price[2] = 150`, chosen by the column alone. The bonus is `bonus[1] = 2`, chosen by the row alone. A stretched axis means that index does not change which stored value is read.

### Retention Anchors

**Primitives**

- Align on the right.
- Fill missing left positions with 1.
- Each pair is equal, or one of them is 1.

**Causal edges**

- Size 1 → one possible value → it can be reused.
- Reused axis → stride 0 → no full-size copy of that input.
- `(n_cols,)` → aligns with columns → per-column scaling.
- `(n_rows, 1)` → aligns with rows → per-row scaling.
- `keepdims=True` → collapsed axis stays as 1 → the result can broadcast back against the table.

**Refuted**

- ~~Shapes align from the left.~~
- ~~Inputs are first copied to full size.~~
- ~~Length 2 can repeat to fill length 4.~~
