## Creating and Indexing Arrays

### Advance Organizer

**Goal:** build an array, write the index expression for any rectangular region of a drawn grid, and state the result's shape before running the code.

**Refresher (ch05.it01):** an `ndarray` is one buffer of elements that all share one `dtype`, with `.shape` giving the length of each axis and `.ndim` giving the number of axes.

**Terms used here:**

- A **constructor** is a function that builds a new object, here an array.
- An **axis** is one direction you can count along. In a 2-D grid, axis 0 picks the row and axis 1 picks the column.
- An **index expression** is what you write inside the square brackets.

**Use this procedure when** the data you want is a single cell, or a rectangle or regularly spaced pattern of rows and columns.

**Setup** (inside your virtual environment): `python -m pip install numpy`

### Entry Prediction

> [!question] Entry Prediction  
> Here is a grid where each value is `10 * row + column`, so `23` means row 2, column 3.
>
> 
>
```text
a =  0   1   2   3
    10  11  12  13
    20  21  22  23
```
>
> 1. What does `a[:2, 0]` give?
> 2. What does `a[:2][0]` give?
> 3. Do `a[1]` and `a[1:2]` have the same shape?

> [!check]- Answer & Why
>
> 1. `[0, 10]`: rows 0 and 1, column 0. Both axes are chosen inside **one** pair of brackets.
> 2. `[0, 1, 2, 3]`: `a[:2]` first produces a two-row grid. Then `[0]` takes the first **row** of that grid, because a new pair of brackets starts again at axis 0.
> 3. No. `a[1]` has shape `(4,)`, while `a[1:2]` has shape `(1, 4)`. They hold the same numbers with a different number of axes.

### Conceptual Why + Worked Example

#### Three ways to build an array

| Constructor | You give it | You get | Example |
| --- | --- | --- | --- |
| `np.array(...)` | the values, as nested lists | those values | `np.array([[1, 2], [3, 4]])` |
| `np.zeros(shape, dtype=...)` | a shape tuple | a grid filled with zeros (`float64` unless you say otherwise) | `np.zeros((2, 3))` |
| `np.arange(start, stop, step)` | range-like bounds | a 1-D run of values, `stop` excluded | `np.arange(2, 11, 3)` gives 2, 5, 8 |

#### The one indexing rule

Write **one pair of brackets with one slot per axis**, separated by commas: `a[row_choice, column_choice]`.

- An **integer** slot picks one position and **removes that axis** from the result.
- A **slice** slot (`start:stop:step`) picks a run of positions and **keeps that axis**, even if the run has length 1.
- A bare `:` means every position on that axis.

**Why one pair of brackets works:** the comma builds a tuple, so `a[1, 2]` passes `(1, 2)` to the array in a single operation. NumPy sees both choices at once.

#### Worked example: a runnable module

Save this as `grid_tour.py` and run `python grid_tour.py`. The method `.tolist()` converts an array back to plain Python lists, which makes `==` checks easy.

```python
import numpy as np

def main() -> None:
    # Step 1: build from nested lists, one inner list per row.
    a = np.array(
        [
            [0, 1, 2, 3],
            [10, 11, 12, 13],
            [20, 21, 22, 23],
        ]
    )
    assert a.shape == (3, 4)

    # Step 2: integer, integer. Both axes are removed.
    assert a[1, 2] == 12
    assert a[1, 2].shape == ()

    # Step 3: integer, slice. The row axis is removed.
    assert a[1, :].tolist() == [10, 11, 12, 13]
    assert a[1, :].shape == (4,)

    # Step 4: slice, slice. The same row, kept as a one-row grid.
    assert a[1:2, :].tolist() == [[10, 11, 12, 13]]
    assert a[1:2, :].shape == (1, 4)

    # Step 5: slice, integer. The column axis is removed.
    assert a[:, 0].tolist() == [0, 10, 20]
    assert a[:, 0].shape == (3,)

    # Step 6: a rectangular block in the lower right.
    assert a[1:, 2:].tolist() == [[12, 13], [22, 23]]
    assert a[1:, 2:].shape == (2, 2)

    # Step 7: every other column.
    assert a[:, ::2].tolist() == [[0, 2], [10, 12], [20, 22]]
    assert a[:, ::2].shape == (3, 2)

    # Step 8: start with zeros, then set one cell.
    seats = np.zeros((2, 3), dtype=np.int64)
    seats[0, 2] = 7
    assert seats.tolist() == [[0, 0, 7], [0, 0, 0]]

    # Step 9: row-major position, using a flat 1-D run.
    flat = np.arange(12)
    n_cols = 4
    assert flat[1 * n_cols + 2] == 6

    print("all checks passed")

if __name__ == "__main__":
    main()
```

| Step | Expression | Why the result looks this way |
| --- | --- | --- |
| 2 | `a[1, 2]` | Two integers remove two axes, leaving a single value with shape `()`. |
| 3 | `a[1, :]` | One row is chosen, so only the column direction is left. |
| 4 | `a[1:2, :]` | A slice asks for "a run of rows". The run happens to contain one row. |
| 5 | `a[:, 0]` | The result is 1-D. NumPy prints it sideways, but it is not a "row" or a "column" any more. |
| 7 | `a[:, ::2]` | Step 2 keeps columns 0 and 2, the same slice rule you used on lists. |
| 8 | `seats[0, 2] = 7` | The same index expression also names where to write. |
| 9 | `flat[6]` | A grid position `(1, 2)` with 4 columns sits at `1 * 4 + 2` in row-major order. |

#### See the trap

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 165" font-family="monospace" font-size="13" fill="#111">  
<title>Comparing a[:2, 0] with a[:2][0] (svg_diagram)</title>  
<rect x="0" y="0" width="460" height="165" fill="`#ffffff`" />  
<rect x="40" y="50" width="44" height="68" fill="`#ffd166`" />  
<rect x="270" y="50" width="176" height="34" fill="`#8ecae6`" />  
<path d="M40 50h176M40 84h176M40 118h176M40 152h176M40 50v102M84 50v102M128 50v102M172 50v102M216 50v102M270 50h176M270 84h176M270 118h176M270 152h176M270 50v102M314 50v102M358 50v102M402 50v102M446 50v102" stroke="#333" fill="none" />  
<g text-anchor="middle">  
<text x="128" y="20">a[:2, 0] → shape (2,)</text>  
<text x="358" y="20">a[:2][0] → shape (4,)</text>  
<text x="62" y="43">c0</text><text x="106" y="43">c1</text><text x="150" y="43">c2</text><text x="194" y="43">c3</text>  
<text x="292" y="43">c0</text><text x="336" y="43">c1</text><text x="380" y="43">c2</text><text x="424" y="43">c3</text>  
<text x="25" y="72">r0</text><text x="25" y="106">r1</text><text x="25" y="140">r2</text>  
<text x="255" y="72">r0</text><text x="255" y="106">r1</text><text x="255" y="140">r2</text>  
<text x="62" y="72">0</text><text x="106" y="72">1</text><text x="150" y="72">2</text><text x="194" y="72">3</text>  
<text x="62" y="106">10</text><text x="106" y="106">11</text><text x="150" y="106">12</text><text x="194" y="106">13</text>  
<text x="62" y="140">20</text><text x="106" y="140">21</text><text x="150" y="140">22</text><text x="194" y="140">23</text>  
<text x="292" y="72">0</text><text x="336" y="72">1</text><text x="380" y="72">2</text><text x="424" y="72">3</text>  
<text x="292" y="106">10</text><text x="336" y="106">11</text><text x="380" y="106">12</text><text x="424" y="106">13</text>  
<text x="292" y="140">20</text><text x="336" y="140">21</text><text x="380" y="140">22</text><text x="424" y="140">23</text>  
</g>  
</svg>

```mermaid
flowchart LR
    A["a: shape (3, 4)"] -->|"[:2, 0] is one operation"| B["shape (2,)<br/>0, 10"]
    A -->|"[:2] is the first operation"| C["shape (2, 4)"]
    C -->|"[0] is the second operation"| D["shape (4,)<br/>0, 1, 2, 3"]
```

**Connect to lists (ch01.it01):** with a nested list `rows`, `rows[:2][0]` is also the first row, for the same reason. A list has no second axis to address, so `rows[:2, 0]` raises `TypeError`. To get a column from a list you need a comprehension: `[row[0] for row in rows[:2]]`.

### Faded Example

Fill each `___`. The shaded block for part (d) is marked with brackets:

```text
        c0    c1    c2    c3    c4
r0       0     1     2     3     4
r1      10   [11]  [12]  [13]   14
r2      20   [21]  [22]  [23]   24
r3      30    31    32    33    34
```

> [!question] Complete the module
>
> 
>
```python
import numpy as np

board = np.array(
    [
        [0, 1, 2, 3, 4],
        [10, 11, 12, 13, 14],
        [20, 21, 22, 23, 24],
        [30, 31, 32, 33, 34],
    ]
)

cell = board[___]        # (a) the single value 23
col = board[___]         # (b) column 3, all rows, 1-D
col_2d = board[___]      # (c) column 3, all rows, 2-D
block = board[___]       # (d) the bracketed block
blank = np.___(___, dtype=np.int64)   # (e) zeros, same shape as block
ticks = np.___(___)      # (f) the values 5, 10, 15, 20

assert cell == 23
assert col.shape == (4,)
assert col_2d.shape == (4, 1)
assert block.tolist() == [[11, 12, 13], [21, 22, 23]]
assert blank.shape == (2, 3)
assert ticks.tolist() == [5, 10, 15, 20]
```

> [!check]- Answer & Why
>
> - (a) `board[2, 3]`: row first, then column.
> - (b) `board[:, 3]`: the integer `3` removes the column axis.
> - (c) `board[:, 3:4]`: a slice of length 1 keeps the column axis.
> - (d) `board[1:3, 1:4]`: each `stop` is one past the last index you want.
> - (e) `np.zeros((2, 3), dtype=np.int64)`: the shape is **one tuple**, hence the double parentheses.
> - (f) `np.arange(5, 21, 5)`: `stop` is excluded, so it must be greater than 20 and at most 25.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| `a[1][2]` | Works for two integers, because step one leaves a row and step two indexes it | Still write `a[1, 2]` |
| `a[:2][0]` | No error, but you silently get a row | Put both choices in one pair of brackets |
| `a[3, 0]` on 3 rows | Raises `IndexError` | Valid row indices are 0 to 2 (or -3 to -1) |
| `a[1:10]` | No error: the slice stops at the end, giving shape `(2, 4)` | Do not expect slices to catch bad bounds |
| `a[3:, 0]` | No error: an empty result with shape `(0,)` | Check `.shape` when bounds are computed |
| `np.zeros(3, 4)` | Raises `TypeError`, because `4` is read as the dtype | `np.zeros((3, 4))` |
| `np.array([[0, 1], [2]])` | Raises `ValueError` (NumPy 1.24 and later): rows differ in length | Make the data rectangular |
| `seats[0, 0] = 2.9` on an integer array | Stores `2`: the fraction is dropped | Choose a float `dtype` if you need fractions |
| `np.arange(1.0, 1.3, 0.1)` | Gives **four** values, ending near 1.3, because of floating-point rounding | Prefer integer bounds and steps with `np.arange` |

#### Shape-debugging drill

> [!question] Find and fix both bugs  
> Using `board` (shape `(4, 5)`):
>
> 
>
```python
top_of_col0 = board[:2][0]   # wanted shape (2,), got (5,)
last_row = board[3:4]        # wanted shape (5,), got (1, 5)
```
>
> For each line, name the cause and write the fix.

> [!check]- Answer & Why
>
> - Line 1: the second bracket pair indexes axis 0 **again**, so it picks row 0 of the two-row result. Fix: `board[:2, 0]`.
> - Line 2: a slice always keeps its axis. Fix: `board[3]` or `board[-1]`, since an integer removes the axis.
>
> Debugging habit: count the integers in your brackets. Result `ndim` = original `ndim` minus that count.

### Exit Check (Unassisted Problem & Transfer)

The grid is 3 rows by 5 columns, with value `10 * row + column`. Letters mark three separate regions.

```text
        c0    c1    c2    c3    c4
r0        0   B 1   B 2   B 3     4
r1     C 10    11  C 12    13  A 14
r2     C 20    21  C 22    23  A 24
```

> [!question] Unassisted problem  
> From a **blank file**, write `stage_plan.py`:
>
> 1. Build `grid` with `np.array`.
> 2. Write three typed functions, `region_a`, `region_b` and `region_c`. Each takes the grid and returns one region. Annotate the parameter and return value as `np.ndarray`, NumPy's array type.
>    - A must have shape `(2,)`.
>    - B must have shape `(1, 3)`.
>    - C must have shape `(2, 2)`.
> 3. In `main()`, assert each region's shape and values.
> 4. Make an `int64` zero array with C's shape and set its bottom-right cell to 1.
> 5. Use `np.arange` to make the column numbers 0, 2, 4.
> 6. Add the `__main__` guard and run the file.

> [!check]- Answer & Why
>
> 
>
```python
import numpy as np


def region_a(grid: np.ndarray) -> np.ndarray:
    return grid[1:, 4]


def region_b(grid: np.ndarray) -> np.ndarray:
    return grid[0:1, 1:4]


def region_c(grid: np.ndarray) -> np.ndarray:
    return grid[1:, 0:3:2]


def main() -> None:
    grid = np.array(
        [
            [0, 1, 2, 3, 4],
            [10, 11, 12, 13, 14],
            [20, 21, 22, 23, 24],
        ]
    )

    a = region_a(grid)
    assert a.shape == (2,)
    assert a.tolist() == [14, 24]

    b = region_b(grid)
    assert b.shape == (1, 3)
    assert b.tolist() == [[1, 2, 3]]

    c = region_c(grid)
    assert c.shape == (2, 2)
    assert c.tolist() == [[10, 12], [20, 22]]

    blank = np.zeros(c.shape, dtype=np.int64)
    blank[1, 1] = 1
    assert blank.tolist() == [[0, 0], [0, 1]]

    cols = np.arange(0, 5, 2)
    assert cols.tolist() == [0, 2, 4]

    print("all checks passed")


if __name__ == "__main__":
    main()
```
>
> - **A:** the integer `4` removes the column axis, giving 1-D.
> - **B:** `0:1` keeps a row axis of length 1. Writing `0` would give `(3,)`.
> - **C:** `0:3:2` visits columns 0 and 2. A stop of `4` also works, but `::2` would include column 4.

> [!question] Transfer: three axes  
> `hall = np.zeros((2, 3, 4), dtype=np.int64)` means 2 theatres, 3 rows each, 4 seats per row.
>
> Predict the shape of each:
>
> 1. `hall[1]`
> 2. `hall[:, 0]`
> 3. `hall[:, 0:1]`
> 4. `hall[1, 2, 3]`
> 5. `hall[:1][0]`
>
> Then write the expression for "seat 0 in every row of theatre 1".

> [!check]- Answer & Why
>
> 1. `(3, 4)`: one integer removes the theatre axis. Unwritten trailing axes are kept whole.
> 2. `(2, 4)`: the row axis is removed.
> 3. `(2, 1, 4)`: the row axis is kept with length 1.
> 4. `()`: all three axes are removed.
> 5. `(3, 4)`: `[:1]` gives `(1, 3, 4)`, then `[0]` indexes the first axis again and removes it.
>
> Seat expression: `hall[1, :, 0]`, with shape `(3,)`. Two integers remove two of the three axes.

### Retention Anchors

**Decision triggers**

- "I want one row or column as 1-D": use an integer on that axis.
- "I need to keep it a grid": use a length-1 slice such as `2:3`.
- "I want a region across several axes": use one pair of brackets with commas.

**Invariants**

- Slots go in axis order: row, then column.
- Each integer removes one axis. Each slice keeps one.
- `stop` is excluded, in both slices and `np.arange`.

**Error traps**

- `a[:2][0]` is a row, while `a[:2, 0]` is part of a column.
- `a[1]` has shape `(4,)`, while `a[1:2]` has shape `(1, 4)`.
- `np.zeros` takes its shape as a tuple and defaults to floats.

**Related Topics:** ch00.it09 (Grids on Paper: Shape, Indices, Row-Major Order) and ch01.it01 (Lists, Methods, and Slices).

**Next Steps:** ch05.it03, Views, Copies, and Strides.
