## Views, Copies, and Strides

**Two refreshers.** You create an array with `np.array` and select from it with `a[row, col]`, where an integer drops an axis and a slice keeps it. With a mutable object, two names can refer to the same data, so a change made through one name shows through the other (*aliasing*).

### Advance Organizer

**Where this fits:** creating and indexing arrays → **views, copies, and strides** → masks and integer-array indexing (next unit).

**The problem it solves:** you write a function that tidies up part of an array, and it silently overwrites the caller's original data. No error appears. By the end of this unit you can predict when that happens and write functions that prevent it.

Every array here uses `dtype=np.int64` (8 bytes per element), so your byte counts will match these.

### Entry Prediction

> [!question] Entry Prediction  
> Write down both printed lines before reading on.
>
> 
>
```python
import numpy as np

scores = np.array([10, 20, 30, 40], dtype=np.int64)
first_two = scores[:2]
first_two[0] = 99
print(scores)

marks = [10, 20, 30, 40]
head = marks[:2]
head[0] = 99
print(marks)
```

> [!check]- Answer & Why
>
> 
>
```
[99 20 30 40]
[10, 20, 30, 40]
```
>
> The syntax is the same, but the behaviour differs. Slicing a list builds a new list. Slicing an array gives a new array object that reads and writes the **same memory** as `scores`.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one strip of memory

```python
grid = np.array(
    [[0, 1, 2, 3],
     [4, 5, 6, 7],
     [8, 9, 10, 11]],
    dtype=np.int64,
)
```

You picture 3 rows and 4 columns. Memory has no rows. It holds 12 numbers side by side, row after row (row-major order), in one **buffer** (a single block of byte slots).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" role="img" aria-label="(svg_diagram) Column 1 is read from the shared buffer by jumping 32 bytes at a time">  
<rect x="0" y="0" width="660" height="200" fill="`#ffffff`" />  
<text x="330" y="20" text-anchor="middle" font-size="14" fill="`#111111`">(svg_diagram) One buffer: grid[:, 1] visits bytes 8, 40, 72</text>  
<g fill="`#111111`" font-size="12" text-anchor="middle">  
<text x="122" y="50">row 0</text><text x="330" y="50">row 1</text><text x="538" y="50">row 2</text>  
</g>  
<path d="M20 58 H224 M228 58 H432 M436 58 H640" stroke="`#495057`" stroke-width="2" fill="none" />  
<g stroke="`#495057`" fill="`#f1f3f5`">  
<rect x="18" y="70" width="52" height="40" /><rect x="70" y="70" width="52" height="40" fill="`#ffd8a8`" /><rect x="122" y="70" width="52" height="40" /><rect x="174" y="70" width="52" height="40" />  
<rect x="226" y="70" width="52" height="40" /><rect x="278" y="70" width="52" height="40" fill="`#ffd8a8`" /><rect x="330" y="70" width="52" height="40" /><rect x="382" y="70" width="52" height="40" />  
<rect x="434" y="70" width="52" height="40" /><rect x="486" y="70" width="52" height="40" fill="`#ffd8a8`" /><rect x="538" y="70" width="52" height="40" /><rect x="590" y="70" width="52" height="40" />  
</g>  
<g fill="`#111111`" font-size="15" text-anchor="middle">  
<text x="44" y="95">0</text><text x="96" y="95">1</text><text x="148" y="95">2</text><text x="200" y="95">3</text><text x="252" y="95">4</text><text x="304" y="95">5</text><text x="356" y="95">6</text><text x="408" y="95">7</text><text x="460" y="95">8</text><text x="512" y="95">9</text><text x="564" y="95">10</text><text x="616" y="95">11</text>  
</g>  
<g fill="`#495057`" font-size="11" text-anchor="middle">  
<text x="44" y="126">byte 0</text><text x="96" y="126">8</text><text x="148" y="126">16</text><text x="200" y="126">24</text><text x="252" y="126">32</text><text x="304" y="126">40</text><text x="356" y="126">48</text><text x="408" y="126">56</text><text x="460" y="126">64</text><text x="512" y="126">72</text><text x="564" y="126">80</text><text x="616" y="126">88</text>  
</g>  
<path d="M96 134 Q200 180 304 134 Q408 180 512 134" stroke="`#d9480f`" stroke-width="2" fill="none" />  
<g fill="`#d9480f`" font-size="12" text-anchor="middle">  
<text x="200" y="176">+32 bytes</text><text x="408" y="176">+32 bytes</text>  
</g>  
</svg>

To walk down column 1, start at byte 8 and keep jumping 32 bytes. Nothing needs to be moved or duplicated.

#### Representational: strides

A **stride** is the number of bytes you move in the buffer to take one step along one axis. `grid.strides` is `(32, 8)`:

- One row down = 4 elements × 8 bytes = **32**
- One column right = 1 element × 8 bytes = **8**

This is your paper-grid formula `row * n_cols + col`, measured in bytes:

$$
\text{byte position} = \text{start} + \text{row} \times 32 + \text{col} \times 8
$$

So an array is a **buffer** plus a **reading recipe**: start byte, shape, strides, and dtype. You can print `shape`, `strides` and `dtype`. The start byte you work out by hand.

| Selection | start byte | shape | strides |
| --- | --- | --- | --- |
| `grid` | 0 | (3, 4) | (32, 8) |
| `grid[1]` | 32 | (4,) | (8,) |
| `grid[:, 1]` | 8 | (3,) | (32,) |
| `grid[:, ::2]` | 0 | (3, 2) | (32, 16) |
| `grid[::2]` | 0 | (2, 4) | (64, 8) |

#### Abstract: the rule

**Basic indexing** means selecting with only integers and slices. It returns a **view**: a new recipe over the same buffer. (One exception, a single value, is covered below.)

| Index on an axis | Start byte | That axis in the result |
| --- | --- | --- |
| integer `i` | add `i × stride` | removed |
| slice `first:stop:step` | add `first × stride` | stride becomes `step × stride`; length is the count picked |

#### Worked example: `sel = grid[1:, ::2]`

| Step | Reasoning | Result |
| --- | --- | --- |
| 1. Which rows and columns? | `1:` picks rows 1, 2. `::2` picks columns 0, 2 | shape (2, 2) |
| 2. Where does it start? | First picked element is `grid[1, 0]`: 1×32 + 0×8 | byte 32 |
| 3. How far is one step? | Row step 1 gives 1×32. Column step 2 gives 2×8 | strides (32, 16) |
| 4. Where does `sel[1, 1] = -7` land? | 32 + 1×32 + 1×16 = 80 | slot 10, which is `grid[2, 2]` |

Step 4 is the payoff: **the recipe tells you exactly which original element a write hits.**

> [!question] Faded example  
> Let `sel = grid[::2, 1:]`. Rows picked are 0 and 2. Columns picked are 1, 2, 3. Fill in:
>
> 1. shape = ____
> 2. start byte = ____
> 3. strides = ____
> 4. `sel[1, 0] = -1` changes `grid[__, __]`

> [!check]- Answer & Why
>
> 1. **(2, 3)**: two picked rows, three picked columns.
> 2. **8**: the first picked element is `grid[0, 1]`.
> 3. **(64, 8)**: a row step of 2 doubles 32. A column step of 1 leaves 8 unchanged.
> 4. **`grid[2, 1]`**: 8 + 1×64 + 0×8 = 72, which is slot 9.

### First-Principles Mechanism & Misconceptions

#### Why NumPy does this

Copying takes time and memory that grow linearly with the number of elements selected. A new recipe is a few numbers, so it costs about the same for 3 elements or 3 million. NumPy makes the cheap choice by default and leaves copying for you to request.

Two tools put you in control:

- `a.copy()` allocates a **new buffer** and writes the values into it.
- `np.shares_memory(a, b)` returns `True` if the two arrays use at least one of the same bytes.

```python
col_view = grid[:, 1]
col_copy = grid[:, 1].copy()
print(col_view.strides, np.shares_memory(grid, col_view))  # (32,) True
print(col_copy.strides, np.shares_memory(grid, col_copy))  # (8,) False
```

The copy's stride is 8 because its three values now sit next to each other in their own buffer.

```mermaid
flowchart LR
    G["grid<br/>shape (3,4), strides (32,8)"] --> A[("buffer A: 12 slots")]
    V["grid[:, 1]<br/>shape (3,), strides (32,)"] --> A
    C["grid[:, 1].copy()<br/>shape (3,), strides (8,)"] --> B[("buffer B: 3 new slots")]
```

#### Misconception 1: "An array slice is a copy, like a list slice"

> [!question] Predict
>
> 
>
```python
temps = np.array([21, 22, 23, 24], dtype=np.int64)
backup = temps[:]
temps[0] = 0
print(backup[0])
```

> [!check]- Answer & Why  
> **Refute:** it prints `0`. `temps[:]` is a view of the whole buffer, so it is no backup at all. `backup is temps` is `False` (two array objects), yet they read the same bytes.
>
> **Repair:** write `backup = temps.copy()`, and `backup[0]` stays `21`.

#### Misconception 2: "A function gets its own private copy of my array"

> [!question] Predict
>
> 
>
```python
def zero_first(values: np.ndarray) -> np.ndarray:
    values[0] = 0
    return values


data = np.array([5, 6, 7], dtype=np.int64)
result = zero_first(data)
print(data, np.shares_memory(data, result))
```

> [!check]- Answer & Why  
> **Refute:** it prints `[0 6 7] True`. Calling a function binds the parameter name `values` to the same object that `data` names. Using `return` does not copy it either.
>
> **Repair:** copy before the first write.
>
> 
>
```python
def zero_first(values: np.ndarray) -> np.ndarray:
    out = values.copy()
    out[0] = 0
    return out
```
>
> `out = values` would not work, because it only adds another name for the same array.

#### Worked module: a function that does not mutate its input

In a new folder, save this as `cleanup.py`. Two notes first: assigning one number to a selection writes it into every selected slot, and `.tolist()` turns an array into ordinary nested lists, so `==` gives a single `True` or `False`.

```python
"""Edits to sensor grids that leave the caller's data alone."""

import numpy as np

def with_column_cleared(grid: np.ndarray, col: int) -> np.ndarray:
    """Return a new grid with column col set to 0."""
    out = grid.copy()  # new buffer, so later writes are private
    out[:, col] = 0  # writes through a selection of out, not of grid
    return out

if __name__ == "__main__":
    readings = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.int64)
    cleared = with_column_cleared(readings, 1)
    print(readings.tolist())  # [[1, 2, 3], [4, 5, 6]]
    print(cleared.tolist())  # [[1, 0, 3], [4, 0, 6]]
    print(np.shares_memory(readings, cleared))  # False
```

Save this beside it as `test_cleanup.py`. It checks the result **and** that the input survived.

```python
import numpy as np

from cleanup import with_column_cleared

def test_clears_column_without_touching_input() -> None:
    grid = np.array([[1, 2], [3, 4]], dtype=np.int64)
    out = with_column_cleared(grid, 0)
    assert out.tolist() == [[0, 2], [0, 4]]
    assert grid.tolist() == [[1, 2], [3, 4]]
    assert not np.shares_memory(grid, out)
```

Run these in your virtual environment:

```bash
python -m pip install numpy pytest mypy ruff
python cleanup.py
python -m pytest -q
python -m mypy cleanup.py test_cleanup.py
python -m ruff check .
```

> [!question] Faded module  
> Complete the function so that it returns a new array with the first and last samples replaced.
>
> 
>
```python
def mark_ends(samples: np.ndarray, marker: int) -> np.ndarray:
    out = ______
    out[0] = marker
    out[______] = marker
    return ______
```

> [!check]- Answer & Why
>
> 
>
```python
def mark_ends(samples: np.ndarray, marker: int) -> np.ndarray:
    out = samples.copy()
    out[0] = marker
    out[-1] = marker
    return out
```
>
> The copy comes **before** any write. Index `-1` is the last element. Returning `samples` would hand back the untouched input.

#### Where the model stops applying

- **Every axis gets an integer.** `x = grid[1, 2]` gives a single value, not a view. But `grid[1, 2] = 5`, with the selection on the left of `=`, writes into `grid`.
- **Rebinding is not writing.** After `row = grid[1]`, the line `row = 0` only moves the name `row`. The line `row[:] = 0` changes `grid`.
- **Masks and lists of positions** (next unit) are not basic indexing. Selecting with them gives a copy, but assigning through them on the left of `=` still writes into the original.
- **`np.shares_memory` compares bytes, not family history.** `grid[0]` and `grid[1]` are both views of `grid`, yet they share nothing with each other. An empty selection such as `grid[5:]` also gives `False`.
- **When to copy:** copy if you will write and the original must survive. Also copy if you keep a small piece of a huge array for a long time, because a view keeps the whole parent buffer in memory.

### Contrasting Cases

| Expression `x` | shape | strides | shares memory with `grid`? | What it is |
| --- | --- | --- | --- | --- |
| `grid[1]` | (4,) | (8,) | True | view of a row |
| `grid[1].copy()` | (4,) | (8,) | False | independent copy |
| `grid[:, 1]` | (3,) | (32,) | True | view of a column |
| `grid[:, 1:2]` | (3, 1) | (32, 8) | True | view, column axis kept |
| `grid[1, 2]` | () | () | False | **non-example:** one value |
| `x = grid` | (3, 4) | (32, 8) | True | **non-example:** an alias, the same array object |

Compare the first two rows. Their shape and strides are identical, but only one is a view. **Strides tell you where a step lands in a buffer. They do not tell you whose buffer it is.** To predict a write, first ask how the array was made (basic indexing or `.copy()`), then use the start byte and strides to find the element.

### Exit Check (Unassisted Production)

Close the sections above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Mechanism recall  
> Explain why NumPy can build `grid[:, ::2]` without copying anything. Give its start byte, shape and strides.

> [!check]- Answer & Why  
> Start byte 0, shape (3, 2), strides (32, 16). The wanted elements are evenly spaced in the existing buffer, so a new recipe can describe them: doubling the column stride from 8 to 16 skips every other column.

> [!question] 2. Discrimination  
> What does the last line print?
>
> 
>
```python
a = np.array([[1, 2, 3], [4, 5, 6]], dtype=np.int64)
b = a
c = a[0]
d = a[:, 1]
e = a[1].copy()
f = a[1, 1]

b[0, 0] = 10
c[1] = 20
d[1] = 50
e[0] = 40
f = 60
print(a.tolist())
```

> [!check]- Answer & Why  
> `[[10, 20, 3], [4, 50, 6]]`
>
> - `b` is an alias, so its write reaches `a`.
> - `c` and `d` are views, so their writes reach `a`.
> - `e` has its own buffer, so `40` stays in `e`.
> - `f = 60` rebinds the name `f` and writes into no array.

> [!question] 3. Shape debugging  
> **(a)** A teammate's `view` came from the 3×4 `grid`. It reports shape `(3,)` and strides `(32,)`. Running `view[2] = -5` changed `grid[2, 3]`. What expression created `view`?
>
> **(b)** With `a = np.array([1, 2, 3, 4, 5], dtype=np.int64)` and `r = a[::-1]`, give `r.strides`, then give `a` after `r[0] = 99`.

> [!check]- Answer & Why  
> **(a)** `view = grid[:, 3]` (or `grid[:, -1]`). A stride of 32 means each step goes one row down, so this is a column. `grid[2, 3]` is at byte 88. Subtract 2×32 to get start byte 24, which is column 3.
>
> **(b)** `r.strides` is `(-8,)` and `a` becomes `[1, 2, 3, 4, 99]`. A step of -1 makes the stride negative. `r` starts at the last element and walks backwards through the same buffer.

> [!question] 4. Novel transfer: write a module from a blank file  
> A grayscale image is a 2D integer array. Write `frames.py` and `test_frames.py`:
>
> - `crop(frame, top, left, size)` returns a `size × size` cut that is **independent** of `frame`.
> - `blanked(frame, top, left, size)` returns a new frame with that square set to 0, leaving `frame` unchanged.
> - Both raise `ValueError` if `top < 0`, `left < 0` or `size < 1`. Squares that run past the far edge are outside this spec.
> - Add type annotations, a `__main__` demo, and tests that use a fixture and `pytest.mark.parametrize`.
>
> It passes when `pytest`, `mypy` and `ruff check` are all clean.

> [!check]- Answer & Why  
> `frames.py`
>
> 
>
```python
"""Cut and blank squares of a grayscale frame without mutating it."""

import numpy as np


def check_square(top: int, left: int, size: int) -> None:
    if top < 0 or left < 0 or size < 1:
        raise ValueError("need top >= 0, left >= 0, size >= 1")


def crop(frame: np.ndarray, top: int, left: int, size: int) -> np.ndarray:
    """Return an independent size x size cut of frame."""
    check_square(top, left, size)
    return frame[top : top + size, left : left + size].copy()


def blanked(frame: np.ndarray, top: int, left: int, size: int) -> np.ndarray:
    """Return a new frame with one square set to 0."""
    check_square(top, left, size)
    out = frame.copy()
    out[top : top + size, left : left + size] = 0
    return out


if __name__ == "__main__":
    demo = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]], dtype=np.int64)
    print(crop(demo, 0, 1, 2).tolist())
    print(blanked(demo, 1, 1, 2).tolist())
    print(demo.tolist())
```
>
> `test_frames.py`
>
> 
>
```python
import numpy as np
import pytest

from frames import blanked, crop


@pytest.fixture
def frame() -> np.ndarray:
    return np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]], dtype=np.int64)


def test_crop_values_and_independence(frame: np.ndarray) -> None:
    piece = crop(frame, 0, 1, 2)
    assert piece.tolist() == [[2, 3], [5, 6]]
    piece[0, 0] = 99
    assert frame[0, 1] == 2


def test_blanked_leaves_input_alone(frame: np.ndarray) -> None:
    out = blanked(frame, 1, 1, 2)
    assert out.tolist() == [[1, 2, 3], [4, 0, 0], [7, 0, 0]]
    assert frame.tolist() == [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    assert not np.shares_memory(frame, out)


@pytest.mark.parametrize(("top", "left", "size"), [(-1, 0, 1), (0, -1, 1), (0, 0, 0)])
def test_bad_square_rejected(frame: np.ndarray, top: int, left: int, size: int) -> None:
    with pytest.raises(ValueError):
        crop(frame, top, left, size)
    with pytest.raises(ValueError):
        blanked(frame, top, left, size)
```
>
> **Why each choice:** `crop` slices and then copies, so only the small square is duplicated. `blanked` copies the whole frame and then writes, because the result must contain the whole frame. Negative values are rejected because a negative slice bound counts from the end and would select the wrong region without complaint.

> [!question] 5. Spiral link  
> **(a)** An `int32` array has shape (5, 6). Give its strides and the byte position of `[2, 3]`. How does this match `row * n_cols + col`?
>
> **(b)** With `rows = [[1, 2], [3, 4]]` and `snap = rows[:]`, what is `rows` after `snap[0][0] = 9`? If `rows` were an array and `snap = rows.copy()`, what would `snap[0, 0] = 9` do to it?

> [!check]- Answer & Why  
> **(a)** Each element is 4 bytes, so the strides are (24, 4). The position is 2×24 + 3×4 = 60 bytes. Row-major gives 2×6 + 3 = 15 elements, and 15 × 4 = 60.
>
> **(b)** `rows` becomes `[[9, 2], [3, 4]]`, because a shallow list copy still shares the inner lists. The array's `.copy()` leaves `rows` unchanged: its numbers live directly in the buffer, and all of them are duplicated.

### Retention Anchors

**Primitives**

- **Stride:** bytes moved per step along one axis.
- **View:** a new reading recipe over the same buffer.
- **Copy:** a new buffer holding the values.
- **`np.shares_memory(a, b)`:** do these two use any of the same bytes?

**Causal edges**

- Basic slicing → new start, shape and strides → same buffer → writes reach the original.
- `.copy()` → new buffer → writes stay private.
- Function call → same object bound to a new name → writes inside are visible to the caller.

**Refuted misconceptions**

- ✗ "An array slice is a copy." It is a view.
- ✗ "Functions receive private copies." They receive the same object.
- ✗ "Strides reveal whether something is a view." A row view and a row copy can have identical strides.
