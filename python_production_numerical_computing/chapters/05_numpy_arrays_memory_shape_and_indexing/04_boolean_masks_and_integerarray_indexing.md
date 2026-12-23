## Boolean Masks and Integer-Array Indexing

### Advance Organizer

**Goal.** From a blank file, you will filter table rows by several conditions, pick specific cells by position, and state the shape of each result before running the code.

**Refreshers**

- **Views (ch05.it03):** a basic slice such as `a[1:3]` is a *view*, a new window onto the same memory, so writing through it changes `a`.
- **Comparisons (ch00.it03):** `x > 3` gives one `True` or `False`, and `and`, `or`, `not` combine those single answers for an `if`.

**When to use which tool**

| You want to choose by... | Example request | Tool |
| --- | --- | --- |
| a condition | "orders farther than 10 km" | Boolean mask |
| listed positions | "rows 3 and 0, in that order" | integer array |

**Three terms**

- **Element-wise** means position by position: first with first, second with second, and so on.
- A **Boolean mask** is an array of `True`/`False` values that says which positions to keep.
- An **index array** is an array (or list) of whole-number positions to fetch.

All code below assumes `import numpy as np`.

> [!question] Entry Prediction  
> Write down what each `print` does, including the result's shape.
>
> 
>
```python
a = np.array([[10, 11, 12],
              [20, 21, 22],
              [30, 31, 32]])
print(a[[0, 1], [0, 1]])
print((a > 11) and (a < 31))
```

> [!check]- Answer & Why  
> The first prints `[10 21]`, shape `(2,)`. It is **not** a 2×2 block. NumPy pairs the two lists position by position, giving cells `(0, 0)` and `(1, 1)`.
>
> The second raises `ValueError`. `and` needs **one** truth value from its left side, but `a > 11` holds nine of them. NumPy refuses to guess which one you mean.

---

### Conceptual Why + Worked Example

#### Part A: Filtering with a mask

Start with a concrete table of five orders. The columns are `order_id`, `distance_km`, and `late` (1 means late).

```python
orders = np.array([[101,  3, 0],
                   [102, 12, 0],
                   [103,  8, 1],
                   [104, 15, 1],
                   [105, 11, 0]])   # shape (5, 3)
```

The request is to **keep orders that are at least 10 km away and were on time.**

Comparing an array with one number compares every element and returns a Boolean array of the same shape. Trace it row by row:

| row | distance | `far`: distance >= 10 | late | `on_time`: late == 0 | `far & on_time` |
| --- | --- | --- | --- | --- | --- |
| 0 | 3 | False | 0 | True | False |
| 1 | 12 | True | 0 | True | **True** |
| 2 | 8 | False | 1 | False | False |
| 3 | 15 | True | 1 | False | False |
| 4 | 11 | True | 0 | True | **True** |

```mermaid
flowchart LR
    A["orders, shape (5, 3)"] --> B["far = orders[:, 1] >= 10, shape (5,)"]
    A --> C["on_time = orders[:, 2] == 0, shape (5,)"]
    B --> D["keep = far & on_time, shape (5,)"]
    C --> D
    A --> E["orders[keep], shape (2, 3), new copy"]
    D --> E
```

#### The same steps as a runnable module

Save this as `late_orders.py` and run `python late_orders.py`. The method `.tolist()` turns an array into ordinary Python lists, which makes `assert` comparisons simple.

```python
"""Filter and adjust an order table without loops."""
import numpy as np

def far_on_time(orders: np.ndarray, min_km: int) -> np.ndarray:
    """Return rows at least min_km away that were not late."""
    far = orders[:, 1] >= min_km    # one answer per row, shape (n,)
    on_time = orders[:, 2] == 0     # same length, so they line up
    return orders[far & on_time]    # keep True rows: shape (k, 3)

def cap_distance(orders: np.ndarray, cap_km: int) -> np.ndarray:
    """Return a new table with no distance above cap_km."""
    out = orders.copy()                   # protect the caller's data
    out[out[:, 1] > cap_km, 1] = cap_km   # [row mask, column] writes into out
    return out

if __name__ == "__main__":
    orders = np.array([[101, 3, 0], [102, 12, 0], [103, 8, 1],
                       [104, 15, 1], [105, 11, 0]])
    picked = far_on_time(orders, 10)
    assert picked.shape == (2, 3)
    assert picked.tolist() == [[102, 12, 0], [105, 11, 0]]
    assert cap_distance(orders, 10)[:, 1].tolist() == [3, 10, 8, 10, 10]
    assert orders[:, 1].tolist() == [3, 12, 8, 15, 11]   # input unchanged
    assert far_on_time(orders, 99).shape == (0, 3)       # no match is fine
    print("ok")
```

#### Why this works

1. **A mask on the first axis selects whole rows.** It needs exactly one `True`/`False` per row.
2. **Selection makes a copy.** A slice can be a view because its positions are evenly spaced, so strides can describe them. A mask can keep any irregular set of rows, so NumPy gathers them into new memory.
3. **Assignment writes into the original.** When `a[mask]` is on the left of `=`, nothing is extracted first. NumPy writes straight into the chosen positions of `a`.

#### The three mask operators

With `x = np.array([2, 7, 9, 4])`:

| Meaning | Single values (ch00) | Arrays | Result |
| --- | --- | --- | --- |
| both | `and` | `(x > 3) & (x < 8)` | `[False, True, False, True]` |
| either | `or` | `(x < 3) | (x > 8)` | `[True, False, True, False]` |
| opposite | `not` | `~(x > 3)` | `[True, False, False, False]` |

**Misconception: "`and` and `or` combine masks element by element."** They do not. They ask for one truth value from a whole object. Use `&`, `|`, `~`.

**The parentheses are required.** Python applies `&` and `|` *before* comparisons, much as it applies `*` before `+`. So `x > 3 & x < 8` is read as `x > (3 & x) < 8`. That is a chained comparison, which secretly uses `and`, so it raises `ValueError`.

> [!question] Quick Check A  
> For `x = np.array([2, 7, 9, 4])`, what is `x[~((x < 3) | (x > 8))]`, and what is its shape?

> [!check]- Answer & Why  
> `[7, 4]`, shape `(2,)`. The inner mask is `[True, False, True, False]`, and `~` flips it to `[False, True, False, True]`. The kept values stay in their original order.

#### Part B: Picking by position

An index array lists *which positions* to fetch. Order is preserved and repeats are allowed:

```python
v = np.array([50, 60, 70, 80])
v[[3, 0, 0]]        # array([80, 50, 50]), shape (3,)
```

The outer brackets mean "index `v`". The inner brackets build the list of positions.

On a 2-D array, **two index arrays pair up element by element**. To get every combination of the listed rows and columns instead, wrap them in `np.ix_`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" role="img" style="max-width:100%;height:auto">  
<title>Paired picks versus sub-grid (svg_diagram)</title>  
<g fill="`#4a90d9`" fill-opacity="0.45">  
<rect x="50" y="50" width="44" height="44" />  
<rect x="94" y="94" width="44" height="44" />  
<rect x="320" y="50" width="88" height="88" />  
</g>  
<g fill="none" stroke="currentColor">  
<path d="M50 50H182M50 94H182M50 138H182M50 182H182M50 50V182M94 50V182M138 50V182M182 50V182" />  
<path d="M320 50H452M320 94H452M320 138H452M320 182H452M320 50V182M364 50V182M408 50V182M452 50V182" />  
</g>  
<g fill="currentColor" font-family="monospace" font-size="14" text-anchor="middle">  
<text x="116" y="30">a[[0, 1], [0, 1]]</text>  
<text x="386" y="30">a[np.ix_([0, 1], [0, 1])]</text>  
<text x="72" y="77">10</text><text x="116" y="77">11</text><text x="160" y="77">12</text>  
<text x="72" y="121">20</text><text x="116" y="121">21</text><text x="160" y="121">22</text>  
<text x="72" y="165">30</text><text x="116" y="165">31</text><text x="160" y="165">32</text>  
<text x="342" y="77">10</text><text x="386" y="77">11</text><text x="430" y="77">12</text>  
<text x="342" y="121">20</text><text x="386" y="121">21</text><text x="430" y="121">22</text>  
<text x="342" y="165">30</text><text x="386" y="165">31</text><text x="430" y="165">32</text>  
<text x="116" y="210">pairs: shape (2,)</text>  
<text x="386" y="210">sub-grid: shape (2, 2)</text>  
</g>  
</svg>

**Misconception: "`a[[0, 1], [0, 1]]` returns a 2×2 block."** Read it as zipping coordinates: `(0, 0)`, then `(1, 1)`. Two coordinates give two values.

Using the `orders` table:

```python
rows = np.array([0, 3])
cols = np.array([1, 2])

orders[rows]                 # whole rows 0 and 3, shape (2, 3)
orders[rows, cols]           # cells (0,1), (3,2): [3, 1], shape (2,)
orders[np.ix_(rows, cols)]   # [[3, 0], [15, 1]], shape (2, 2)
```

Like mask selection, integer-array selection returns a **copy**. Used on the left of `=`, it writes into the original.

#### Shape rules

Here `a` has shape `(R, C)`, and `k` is the number of items selected.

| Expression | What you choose | Result shape |
| --- | --- | --- |
| `a[row_mask]` | rows | `(k, C)` |
| `a[row_mask, 1]` | column 1 of those rows | `(k,)` |
| `a[full_mask]`, mask shape `(R, C)` | single cells, read row by row | `(k,)` |
| `a[rows]` | listed rows | `(k, C)` |
| `a[:, cols]` | listed columns | `(R, k)` |
| `a[rows, cols]`, both of length `k` | paired cells | `(k,)` |
| `a[np.ix_(rows, cols)]` | every row with every column | `(len(rows), len(cols))` |

> [!question] Quick Check B  
> `a` has shape `(3, 3)`. Give the shapes of `a[0, 1]`, `a[[0, 1]]`, and `a[:, [2]]`.

> [!check]- Answer & Why
>
> - `a[0, 1]` has shape `()`, a single value. Two plain integers each remove an axis.
> - `a[[0, 1]]` has shape `(2, 3)`. One list means "these rows".
> - `a[:, [2]]` has shape `(3, 1)`. A list keeps the axis even when it holds one item, whereas `a[:, 2]` would give `(3,)`.

---

### Faded Example

> [!question] Fill the seven blanks  
> The columns are `sensor_id`, `temp_c`, `battery_pct`. A sensor needs attention if its temperature is below 0 or above 40, **or** its battery is under 20. Predict the shapes of `ids`, `healthy`, `cells`, and `block` before running.
>
> 
>
```python
readings = np.array([[1, 18, 90],
                     [2, 31, 75],
                     [3, 22, 10],
                     [4, -5, 60],
                     [5, 45,  5]])
temp = readings[:, 1]
battery = readings[:, 2]

bad_temp = ____                 # (1)
low = ____                      # (2)
flag = ____                     # (3)
ids = readings[____]            # (4) ids of flagged sensors
healthy = readings[____]        # (5) complete unflagged rows
cells = readings[____]          # (6) temp of row 0, battery of row 2
block = readings[____]          # (7) ids and temps of rows 1 and 4
```

> [!check]- Answer & Why
>
> 
>
```python
bad_temp = (temp < 0) | (temp > 40)
low = battery < 20
flag = bad_temp | low
ids = readings[flag, 0]                  # [3, 4, 5], shape (3,)
healthy = readings[~flag]                # shape (2, 3)
cells = readings[[0, 2], [1, 2]]         # [18, 10], shape (2,)
block = readings[np.ix_([1, 4], [0, 1])] # [[2, 31], [5, 45]], shape (2, 2)
```
>
> - (1) One temperature cannot be both below 0 and above 40, so this needs `|`. Using `&` would flag nothing.
> - (4) The mask picks rows and the `0` picks the id column. The integer removes the column axis.
> - (5) `~flag` is the exact opposite, so you never have to rewrite the conditions.
> - (6) The row list comes first and the column list second. The pairs are `(0, 1)` and `(2, 2)`.
> - (7) You want every listed row with every listed column, so use `np.ix_`.

---

### Boundary Conditions & Failure Modes

| What you write | What happens | What to do |
| --- | --- | --- |
| `m1 and m2`, `not m1` | `ValueError` for arrays with several elements. A one-element array can pass silently. | `m1 & m2`, `~m1` |
| `a[mask][:, 1] = 0` | **No error, and `a` is unchanged.** `a[mask]` made a temporary copy. | `a[mask, 1] = 0` |
| Mask length differs from axis length | `IndexError` | Build the mask from the same array you index. |
| `a[np.array([1, 0, 1])]` | Fetches positions 1, 0, 1. Integers are not a mask. | `a[flags == 1]` |
| `~` on an integer array | `[0, 1]` becomes `[-1, -2]`, because `~` flips the stored bits of integers. | Apply `~` only to Boolean arrays. |
| Index arrays of lengths 3 and 2 | `IndexError` | Give paired arrays equal lengths, or use `np.ix_`. |
| `a[[99]]` past the end | `IndexError`, although a slice like `a[0:99]` just stops early. | Check the positions. |
| `a[np.array([])]` | `IndexError`: an empty array defaults to floating point. | `np.array(rows, dtype=int)` |
| `int_array[mask] = 2.7` | Stores `2`, because the array keeps its dtype. | Use a float array if you need fractions. |

Two notes on error messages:

- The `ValueError` for `and` suggests `a.any()` or `a.all()`. Do not use them here. They shrink the mask to a single answer, which is not a filter.
- The unequal-length error says the arrays could not be "broadcast". That is NumPy's name for a shape-matching rule taught later. Here, read it as "these cannot be paired". Some unequal lengths, such as 1 and 3, *are* accepted by that rule, so check lengths yourself when exact pairing matters.

#### Shape-debugging drill

> [!question] Find three bugs  
> Treat each numbered case separately, starting from the original `a`. Give what the code **actually** produces, then fix it.
>
> 
>
```python
a = np.array([[ 5,  6,  7],
              [ 8,  9, 10],
              [11, 12, 13],
              [14, 15, 16]])   # shape (4, 3)

# 1. Intent: the block from rows 1, 3 and columns 0, 2
block = a[[1, 3], [0, 2]]

# 2. Intent: zero column 2 where column 0 exceeds 7
a[a[:, 0] > 7][:, 2] = 0

# 3. Intent: keep rows flagged with 1
flags = np.array([1, 0, 1, 0])
chosen = a[flags]
```

> [!check]- Answer & Why
>
> 1. You get `[8, 16]`, shape `(2,)`, because the lists paired up. Fix: `a[np.ix_([1, 3], [0, 2])]` gives `[[8, 10], [14, 16]]`, shape `(2, 2)`.
> 2. `a` does not change, because the zeros went into a temporary copy. Fix: `a[a[:, 0] > 7, 2] = 0`, which is a single indexing step.
> 3. You get shape `(4, 3)`, made of rows 1, 0, 1, 0, because the integers were read as positions. Fix: `a[flags == 1]` gives rows 0 and 2, shape `(2, 3)`.
>
> None of these raises an error. Checking the shape and values is how you catch them.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build a module from a blank file  
> Close the examples. Create `shipments.py` and `test_shipments.py`. Use type annotations and no `for` or `while` loops. The table columns are `id`, `weight_kg`, `zone`, `priority`.
>
> 
>
```python
[[1,  5, 2, 0],
 [2, 30, 9, 1],
 [3, 25, 4, 0],
 [4,  8, 4, 1],
 [5, 40, 2, 0]]
```
>
> Write these four functions:
>
> 1. `urgent_or_heavy(table, heavy_kg)`: rows that have priority 1 or weigh at least `heavy_kg`, **excluding** zone 9.
> 2. `zero_priority_in_zone(table, zone)`: a new table with priority set to 0 in that zone. The input must not change.
> 3. `pick_cells(table, rows, cols)`: paired cells. Raise `ValueError` if the list lengths differ. Empty lists must work.
> 4. `sub_table(table, rows, cols)`: every listed row with every listed column.
>
> Before running, write down the result shapes for `urgent_or_heavy(t, 25)`, `pick_cells(t, [0, 4], [1, 2])`, and `sub_table(t, [0, 4], [1, 2])`. Test normal, empty, and invalid cases. Then run `python -m pytest -q`, `ruff check .`, and your type checker.

> [!check]- Answer & Why  
> The shapes are `(3, 4)`, `(2,)`, and `(2, 2)`.
>
> `shipments.py`:
>
> 
>
```python
import numpy as np


def urgent_or_heavy(table: np.ndarray, heavy_kg: int) -> np.ndarray:
    wanted = (table[:, 3] == 1) | (table[:, 1] >= heavy_kg)
    allowed = table[:, 2] != 9
    return table[wanted & allowed]


def zero_priority_in_zone(table: np.ndarray, zone: int) -> np.ndarray:
    out = table.copy()
    out[out[:, 2] == zone, 3] = 0
    return out


def pick_cells(
    table: np.ndarray, rows: list[int], cols: list[int]
) -> np.ndarray:
    if len(rows) != len(cols):
        raise ValueError("rows and cols must have the same length")
    return table[np.array(rows, dtype=int), np.array(cols, dtype=int)]


def sub_table(
    table: np.ndarray, rows: list[int], cols: list[int]
) -> np.ndarray:
    return table[np.ix_(rows, cols)]
```
>
> `test_shipments.py`:
>
> 
>
```python
import numpy as np
import pytest

from shipments import (
    pick_cells,
    sub_table,
    urgent_or_heavy,
    zero_priority_in_zone,
)


@pytest.fixture
def table() -> np.ndarray:
    return np.array([[1, 5, 2, 0], [2, 30, 9, 1], [3, 25, 4, 0],
                     [4, 8, 4, 1], [5, 40, 2, 0]])


def test_filter(table: np.ndarray) -> None:
    result = urgent_or_heavy(table, 25)
    assert result.shape == (3, 4)
    assert result[:, 0].tolist() == [3, 4, 5]


def test_filter_no_match(table: np.ndarray) -> None:
    zone_nine = table[table[:, 2] == 9]
    assert urgent_or_heavy(zone_nine, 25).shape == (0, 4)


def test_zeroing_keeps_input(table: np.ndarray) -> None:
    before = table.tolist()
    result = zero_priority_in_zone(table, 4)
    assert result[:, 3].tolist() == [0, 1, 0, 0, 0]
    assert table.tolist() == before


def test_pairs_and_grid(table: np.ndarray) -> None:
    assert pick_cells(table, [0, 4], [1, 2]).tolist() == [5, 2]
    grid = sub_table(table, [0, 4], [1, 2])
    assert grid.tolist() == [[5, 2], [40, 2]]


def test_empty_pick(table: np.ndarray) -> None:
    assert pick_cells(table, [], []).shape == (0,)


@pytest.mark.parametrize(
    ("rows", "cols"), [([0, 1, 2], [0, 1]), ([0], [1, 2, 3])]
)
def test_unequal_lengths(
    table: np.ndarray, rows: list[int], cols: list[int]
) -> None:
    with pytest.raises(ValueError):
        pick_cells(table, rows, cols)
```
>
> **Why these choices**
>
> - The "or" condition is grouped into `wanted` before `&` applies the exclusion. Without that grouping, `&` would bind first and zone 9 priority rows could slip through.
> - The single step `out[mask, 3] = 0` writes into `out`.
> - The explicit length check matters for the `[0]` with `[1, 2, 3]` case. NumPy would otherwise reuse row 0 three times without complaint.
> - `dtype=int` makes empty lists valid index arrays.

> [!question] Transfer: a new setting  
> A tiny grayscale image stores one brightness value per pixel.
>
> 
>
```python
img = np.array([[ 12, 250,  90,   3],
                [255,  40,   7, 200],
                [ 60,   5, 245, 130]])
```
>
> Do these in order, predicting each result first:
>
> 1. What are the values and shape of `img[img > 240]`?
> 2. In one line, set every pixel below 10 or above 240 to 0.
> 3. Extract the four corner pixels as a 2×2 array.
> 4. Take one pixel from each row, using columns 3, 1, 0 respectively.

> [!check]- Answer & Why
>
> 1. `[250, 255, 245]`, shape `(3,)`. A 2-D mask picks single cells and returns them in row-major order. The survivors need not form a rectangle, so the result is 1-D.
> 2. `img[(img < 10) | (img > 240)] = 0`. The image becomes `[[12, 0, 90, 0], [0, 40, 0, 200], [60, 0, 0, 130]]`.
> 3. `img[np.ix_([0, 2], [0, 3])]` gives `[[12, 0], [60, 130]]`. `img[[0, 2], [0, 3]]` would give only two diagonally opposite corners.
> 4. `img[np.arange(3), [3, 1, 0]]` gives `[0, 40, 60]`, shape `(3,)`. `np.arange(3)` supplies row numbers 0, 1, 2, which pair with the columns.

**Pass standard:** your tests pass, you predicted every shape, and you used no reference while writing. If you missed one, redo that function from a blank file tomorrow.

---

### Retention Anchors

**Decision triggers**

- "Rows **where**..." → mask: `a[(cond1) & (cond2)]`
- "**Change** values where..." → `a[mask, col] = value`
- "These rows, in this order" → `a[[3, 0]]`
- "These exact **cells**" → `a[rows, cols]`
- "These rows **crossed with** these columns" → `a[np.ix_(rows, cols)]`

**Invariants**

- Masks and index arrays **select copies**.
- The same indexing on the left of `=` **writes into the original**.
- Paired index arrays of length `k` give `k` values.
- A row mask needs one entry per row.

**Error traps**

- Use `& | ~` for arrays and `and or not` for single truth values.
- Put parentheses around every comparison.
- Never assign through two separate indexing steps.
- Zeros and ones are integers, not Booleans.

**One-line memory hook:** *Masks ask "which ones pass?", index arrays say "fetch these", and two index arrays zip unless `np.ix_` crosses them.*
