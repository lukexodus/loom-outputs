## Blank-File Build: Loop-Free Grid Toolkit

### Advance Organizer

**Goal.** Starting from empty files, build a small typed and tested package that crops, flips, thresholds and channel-splits image grids **using indexing only**, with no `for` or `while`.

**Refreshers**

- **Shape-debugging drills (ch05.it06):** write down the shape you expect from every indexing or reshaping step *before* running it.
- **Typed, tested package (ch02.it09):** code lives in `src/`, tests live in `tests/`, and pytest, a type checker and ruff must all pass.

**When this procedure applies:** the output is made of values you can pick by *position* (a window, a reversed order, one layer) or replace by a *condition* (a mask).

**Words used here**

| Term | Plain meaning |
| --- | --- |
| Grayscale grid | 2-D array of shape `(rows, cols)`; each number is a brightness from 0 (black) to 255 (white), stored as `uint8` |
| Channel | One colour layer. An RGB grid has shape `(rows, cols, 3)`: red, green, blue |
| Crop | Keep a rectangular window |
| Flip | Mirror left-to-right or top-to-bottom |
| Threshold | Turn each value into 255 or 0 depending on a cutoff |
| Stub | A function with its full header but no working body yet |

**Two new tools:** `NDArray` type annotations and `np.testing` assertions.

**Contract for every function:** it returns a **new** array, leaves the input unchanged, and rejects input with the wrong number of dimensions.

> [!question] Entry Prediction  
> You test a flip the way you would test a list:
>
> 
>
```python
import numpy as np

flipped = np.array([3, 2, 1])
expected = np.array([3, 2, 1])
assert flipped == expected
```
>
> Does it (A) pass, (B) raise `AssertionError`, or (C) raise something else? Why?

> [!check]- Answer & Why  
> **(C).** It raises `ValueError: The truth value of an array with more than one element is ambiguous...`
>
> `flipped == expected` does not answer "are these arrays equal?". It produces a mask, `[True, True, True]`. `assert` needs a single True or False, and NumPy refuses to guess how to combine three.
>
> The trap is that with **one-element** arrays the same line runs without complaint, so a small test can hide the problem. The error message suggests `.any()` or `.all()`; for tests, use `np.testing` instead, which also reports *where* arrays differ.

### Conceptual Why + Worked Example

#### The concrete grid

```python
img = np.array(
    [[10, 20, 30, 40],
     [50, 60, 70, 80],
     [90, 100, 110, 120]],
    dtype=np.uint8,
)  # shape (3, 4)
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 280" role="img">  
<title>Crop, horizontal flip and threshold on a 3 by 4 grid (svg_diagram)</title>  
<rect x="0" y="0" width="420" height="280" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="10" y="20">img (svg_diagram): crop window boxed</text>  
<text x="230" y="20">crop(img, 1, 1, 2, 2)</text>  
<text x="10" y="160">flip_horizontal(img)</text>  
<text x="230" y="160">threshold(img, 60)</text>  
</g>  
<g fill="`#cccccc`">  
<rect x="274" y="200" width="132" height="30" />  
<rect x="230" y="230" width="176" height="30" />  
</g>  
<g stroke="`#999999`" fill="none">  
<path d="M10 30H186M10 60H186M10 90H186M10 120H186M10 30V120M54 30V120M98 30V120M142 30V120M186 30V120" />  
<path d="M230 30H318M230 60H318M230 90H318M230 30V90M274 30V90M318 30V90" />  
<path d="M10 170H186M10 200H186M10 230H186M10 260H186M10 170V260M54 170V260M98 170V260M142 170V260M186 170V260" />  
<path d="M230 170H406M230 200H406M230 230H406M230 260H406M230 170V260M274 170V260M318 170V260M362 170V260M406 170V260" />  
</g>  
<rect x="54" y="60" width="88" height="60" fill="none" stroke="`#d9480f`" stroke-width="3" />  
<g font-family="monospace" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="32" y="50">10</text><text x="76" y="50">20</text><text x="120" y="50">30</text><text x="164" y="50">40</text>  
<text x="32" y="80">50</text><text x="76" y="80">60</text><text x="120" y="80">70</text><text x="164" y="80">80</text>  
<text x="32" y="110">90</text><text x="76" y="110">100</text><text x="120" y="110">110</text><text x="164" y="110">120</text>  
<text x="252" y="50">60</text><text x="296" y="50">70</text>  
<text x="252" y="80">100</text><text x="296" y="80">110</text>  
<text x="32" y="190">40</text><text x="76" y="190">30</text><text x="120" y="190">20</text><text x="164" y="190">10</text>  
<text x="32" y="220">80</text><text x="76" y="220">70</text><text x="120" y="220">60</text><text x="164" y="220">50</text>  
<text x="32" y="250">120</text><text x="76" y="250">110</text><text x="120" y="250">100</text><text x="164" y="250">90</text>  
<text x="252" y="190">0</text><text x="296" y="190">0</text><text x="340" y="190">0</text><text x="384" y="190">0</text>  
<text x="252" y="220">0</text><text x="296" y="220">255</text><text x="340" y="220">255</text><text x="384" y="220">255</text>  
<text x="252" y="250">255</text><text x="296" y="250">255</text><text x="340" y="250">255</text><text x="384" y="250">255</text>  
</g>  
</svg>

#### Why indexing is enough

Each operation only chooses *which positions*, in *what order*. With `r` as the output row, `c` as the output column and `C` as the number of columns:

- Crop: `out[r, c] = img[top + r, left + c]`
- Horizontal flip: `out[r, c] = img[r, C - 1 - c]`

One indexing expression states the whole rule at once.

| Operation | Expression | Result shape | Before `.copy()` |
| --- | --- | --- | --- |
| crop | `img[top:top+height, left:left+width]` | `(height, width)` | view |
| flip left-right | `img[:, ::-1]` | `(rows, cols)` | view |
| flip top-bottom | `img[::-1, :]` | `(rows, cols)` | view |
| threshold | zeros, then mask assignment | `(rows, cols)` | new array |
| one channel | `rgb[:, :, k]` | `(rows, cols)` | view |

#### Why `.copy()` matters (link to ch05.it03)

```python
>>> a = np.arange(12, dtype=np.uint8).reshape(3, 4)
>>> v = a[:, ::-1]
>>> v[0, 0] = 99
>>> a[0]
array([ 0,  1,  2, 99], dtype=uint8)
>>> a.strides, v.strides
((4, 1), (4, -1))
```

A flip moves no data. It is a view that walks the same bytes with a negative column stride. Writing through `v` changes `a`, so our contract requires `.copy()`.

#### New tool 1: `NDArray` annotations

```python
from numpy.typing import NDArray

def flip_horizontal(img: NDArray[np.uint8]) -> NDArray[np.uint8]: ...
```

Read `NDArray[np.uint8]` as "a NumPy array whose elements are `uint8`". It says **nothing about how many dimensions** the array has.

**Misconception to refute:** "`NDArray[np.float64]` guarantees a 2-D input." Save this as `demo.py`:

```python
import numpy as np
from numpy.typing import NDArray

def mirror(img: NDArray[np.float64]) -> NDArray[np.float64]:
    return img[:, ::-1].copy()

line = np.array([1.0, 2.0, 3.0])
mirror(line)
```

`mypy demo.py` reports success. `python demo.py` raises `IndexError: too many indices for array: array is 1-dimensional, but 2 were indexed`.

A 3-D input is worse: `img[:, ::-1]` runs on it **silently**. So the annotation states the dtype you intend, and an `if img.ndim != 2` check enforces the dimensions while the program runs.

#### New tool 2: `np.testing` assertions

```python
np.testing.assert_array_equal(actual, expected, strict=True)
```

It passes silently or raises `AssertionError` with a report. `strict=True` requires the **shapes and dtypes** to match as well as the values. Without it, `uint8` output matches `float64` expected values, and a single number such as `3` matches an array full of 3s.

A failure looks like this (excerpt):

```plaintext
Mismatched elements: 2 / 4 (50%)
Mismatch at indices:
 [1, 0]: 80 (ACTUAL), 70 (DESIRED)
 [1, 1]: 70 (ACTUAL), 80 (DESIRED)
```

Read it as: row 1 is in the wrong order.

For computed floats, exact equality is too strict. `0.1 + 0.2` gives `0.30000000000000004`:

```python
actual = np.array([0.1 + 0.2, 0.5])
expected = np.array([0.3, 0.5])
np.testing.assert_array_equal(actual, expected)  # fails
np.testing.assert_allclose(actual, expected)     # passes
```

`assert_allclose` accepts `|actual - expected| <= atol + rtol * |expected|`, with defaults `rtol=1e-7` and `atol=0`.

#### The build order (link to ch02.it07)

```mermaid
flowchart TD
    A["Spec"] --> B["Typed stubs"]
    B --> C["Tests with np.testing"]
    C --> D["Run pytest and see red"]
    D --> E["Check ndim and bounds"]
    E --> F["Index, then copy"]
    F --> G{"pytest green?"}
    G -- "no: read shapes in the report" --> E
    G -- "yes" --> H["mypy and ruff"]
```

#### Worked build, step 1: the project

```plaintext
gridkit/
  pyproject.toml
  src/gridkit/__init__.py     (empty)
  src/gridkit/py.typed        (empty; tells mypy the package has type hints)
  src/gridkit/toolkit.py
  tests/test_toolkit.py
```

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "gridkit"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["numpy>=2.0"]
```

From inside `gridkit/`:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e .
python -m pip install pytest mypy ruff
```

#### Step 2: stubs in `toolkit.py`

Headers come first because they force you to decide inputs and outputs before thinking about indexing.

```python
"""Loop-free operations on 2-D grayscale and 3-D RGB image grids."""

import numpy as np
from numpy.typing import NDArray

def crop(
    img: NDArray[np.uint8], top: int, left: int, height: int, width: int
) -> NDArray[np.uint8]:
    """Return a copy of the height x width window starting at (top, left)."""
    raise NotImplementedError

def flip_horizontal(img: NDArray[np.uint8]) -> NDArray[np.uint8]:
    """Return a copy mirrored left-to-right."""
    raise NotImplementedError

def threshold(img: NDArray[np.uint8], cutoff: int) -> NDArray[np.uint8]:
    """Return a grid holding 255 where img >= cutoff and 0 elsewhere."""
    raise NotImplementedError
```

#### Step 3: tests in `test_toolkit.py`

Expected arrays are written by hand, so they do not repeat the code's own logic.

```python
import numpy as np
import pytest
from numpy.typing import NDArray

from gridkit.toolkit import crop, flip_horizontal, threshold

@pytest.fixture
def img() -> NDArray[np.uint8]:
    return np.array(
        [[10, 20, 30, 40], [50, 60, 70, 80], [90, 100, 110, 120]],
        dtype=np.uint8,
    )

def test_crop_takes_window(img: NDArray[np.uint8]) -> None:
    expected = np.array([[60, 70], [100, 110]], dtype=np.uint8)
    out = crop(img, top=1, left=1, height=2, width=2)
    np.testing.assert_array_equal(out, expected, strict=True)
    assert not np.shares_memory(out, img)

def test_crop_zero_height(img: NDArray[np.uint8]) -> None:
    assert crop(img, top=0, left=0, height=0, width=2).shape == (0, 2)

@pytest.mark.parametrize(
    ("top", "left", "height", "width"),
    [(-1, 0, 1, 1), (0, 0, 4, 1), (0, 3, 1, 2)],
)
def test_crop_rejects_bad_window(
    img: NDArray[np.uint8], top: int, left: int, height: int, width: int
) -> None:
    with pytest.raises(ValueError):
        crop(img, top, left, height, width)

def test_flip_horizontal(img: NDArray[np.uint8]) -> None:
    expected = np.array(
        [[40, 30, 20, 10], [80, 70, 60, 50], [120, 110, 100, 90]],
        dtype=np.uint8,
    )
    out = flip_horizontal(img)
    np.testing.assert_array_equal(out, expected, strict=True)
    assert not np.shares_memory(out, img)

def test_threshold_includes_cutoff(img: NDArray[np.uint8]) -> None:
    expected = np.array(
        [[0, 0, 0, 0], [0, 255, 255, 255], [255, 255, 255, 255]],
        dtype=np.uint8,
    )
    before = img.copy()
    np.testing.assert_array_equal(threshold(img, 60), expected, strict=True)
    np.testing.assert_array_equal(img, before, strict=True)

def test_rejects_wrong_ndim() -> None:
    line = np.zeros(4, dtype=np.uint8)
    with pytest.raises(ValueError):
        flip_horizontal(line)
```

Run `pytest -q`. All 8 test cases should fail with `NotImplementedError`. This "red" run shows that the tests really call your code.

#### Step 4: implement

Replace the stubs, keeping the docstring and imports at the top of the file.

```python
def _require_2d(img: NDArray[np.uint8]) -> None:
    # One shared boundary check; annotations cannot do this job.
    if img.ndim != 2:
        raise ValueError(f"expected a 2-D grid, got shape {img.shape}")

def crop(
    img: NDArray[np.uint8], top: int, left: int, height: int, width: int
) -> NDArray[np.uint8]:
    """Return a copy of the height x width window starting at (top, left)."""
    _require_2d(img)
    rows, cols = img.shape
    # A negative start would count from the end instead of failing.
    if min(top, left, height, width) < 0:
        raise ValueError("top, left, height and width must be >= 0")
    # A slice past the edge is silently shortened, so check first.
    if top + height > rows or left + width > cols:
        raise ValueError(f"window does not fit inside shape {img.shape}")
    # Slice stops are start + size. Copy to detach from img.
    return img[top : top + height, left : left + width].copy()

def flip_horizontal(img: NDArray[np.uint8]) -> NDArray[np.uint8]:
    """Return a copy mirrored left-to-right."""
    _require_2d(img)
    # Keep every row; walk the columns backwards.
    return img[:, ::-1].copy()

def threshold(img: NDArray[np.uint8], cutoff: int) -> NDArray[np.uint8]:
    """Return a grid holding 255 where img >= cutoff and 0 elsewhere."""
    _require_2d(img)
    # Start all-zero: the "below cutoff" case is then already done.
    out = np.zeros(img.shape, dtype=np.uint8)
    # The mask has the same shape as out and selects what becomes 255.
    out[img >= cutoff] = 255
    return out
```

#### Step 5: quality gate

```bash
pytest -q
mypy src tests
ruff check .
ruff format .
```

The completed build, including the pieces you write below, passes these checks on NumPy 2.5.5, pytest 9.2.0 and mypy 2.5.0.

### Faded Example

Add these to the same two files: write the tests, see them fail, then implement.

> [!question] Part A: vertical flip  
> Fill blanks 1 to 3. Then hand-write `expected` for the 3×4 `img`.
>
> 
>
```python
def flip_vertical(img: NDArray[np.uint8]) -> NDArray[np.uint8]:
    """Return a copy mirrored top-to-bottom."""
    ___(1)___
    return img[___(2)___].___(3)___()
```
>
> 
>
```python
def test_flip_vertical(img: NDArray[np.uint8]) -> None:
    expected = np.array(___, dtype=np.uint8)
    out = flip_vertical(img)
    np.testing.assert_array_equal(out, expected, strict=True)
    assert not np.shares_memory(out, img)
```

> [!check]- Answer & Why  
> (1) `_require_2d(img)` (2) `::-1, :` (3) `copy`
>
> 
>
```python
expected = np.array(
    [[90, 100, 110, 120], [50, 60, 70, 80], [10, 20, 30, 40]],
    dtype=np.uint8,
)
```
>
> The first position in the brackets is the row axis, so `::-1` there reverses row order and leaves each row's contents alone. Without `.copy()` the values would be right, but the `shares_memory` assertion would fail.
>
> Add `flip_vertical` to the import line in the test file.

> [!question] Part B, shape drill: predict first  
> `rgb = np.arange(24, dtype=np.uint8).reshape(2, 4, 3)`
>
> Give the shapes of `rgb[0]`, `rgb[:, 0]` and `rgb[:, :, 0]`. Which one is the red channel?

> [!check]- Answer & Why
>
| Expression | Axis removed | Shape | Meaning |
| --- | --- | --- | --- |
| `rgb[0]` | rows | `(4, 3)` | first row of pixels |
| `rgb[:, 0]` | columns | `(2, 3)` | first column of pixels |
| `rgb[:, :, 0]` | channels | `(2, 4)` | **red channel** |
>
> An integer index drops the axis in *its position*. The channel axis is third, so the integer goes third.

> [!question] Part B, code: split the channels
>
> 
>
```python
def split_channels(
    rgb: NDArray[np.uint8],
) -> tuple[NDArray[np.uint8], NDArray[np.uint8], NDArray[np.uint8]]:
    """Split a (rows, cols, 3) grid into red, green and blue copies."""
    if rgb.ndim != ___ or rgb.shape[___] != 3:
        raise ValueError(f"expected shape (rows, cols, 3), got {rgb.shape}")
    red = rgb[___].copy()
    green = rgb[___].copy()
    blue = rgb[___].copy()
    return red, green, blue
```
>
> Then write two tests: one for the three outputs using `np.arange(24, ...)` above, and one showing that a 2-D input is rejected.

> [!check]- Answer & Why  
> The blanks are `3`, `2`, then `:, :, 0`, then `:, :, 1`, then `:, :, 2`.
>
> 
>
```python
def test_split_channels() -> None:
    rgb = np.arange(24, dtype=np.uint8).reshape(2, 4, 3)
    red, green, blue = split_channels(rgb)
    np.testing.assert_array_equal(
        red,
        np.array([[0, 3, 6, 9], [12, 15, 18, 21]], dtype=np.uint8),
        strict=True,
    )
    np.testing.assert_array_equal(
        green,
        np.array([[1, 4, 7, 10], [13, 16, 19, 22]], dtype=np.uint8),
        strict=True,
    )
    np.testing.assert_array_equal(
        blue,
        np.array([[2, 5, 8, 11], [14, 17, 20, 23]], dtype=np.uint8),
        strict=True,
    )
    assert not np.shares_memory(red, rgb)


def test_split_rejects_2d() -> None:
    with pytest.raises(ValueError):
        split_channels(np.zeros((2, 3), dtype=np.uint8))
```
>
> `ndim` is tested first, so `rgb.shape[2]` is only read when a third axis exists. `or` stops as soon as its left side is True. Remember to import `split_channels`.

### Boundary Conditions & Failure Modes

| Situation | What happens | Defence |
| --- | --- | --- |
| Slice runs past the edge: `a[1:10]` on 3 rows | Shortened result, no error | Check bounds, raise `ValueError` |
| Negative start, such as `top=-1` | Counts from the end; may return an empty or unintended window | Reject negatives |
| Wrong number of dimensions | May raise, or may run silently | Check `ndim` |
| `.copy()` forgotten | Editing the output edits the input | `assert not np.shares_memory(...)` |
| `cutoff=300` | All zeros, no error | Allowed by this spec; add a range check if yours forbids it |
| `assert_array_equal` without `strict=True` | dtype mistakes pass | Use `strict=True` |
| `assert_allclose` with expected `0.0` | `1e-12` fails because `atol=0` | Pass a justified `atol`, such as `atol=1e-9` |

#### What the type checker can and cannot see

```python
def f(img: NDArray[np.uint8]) -> None: ...

f(np.zeros((2, 2)))       # mypy reports an error: float64
f(np.array([[1.5]]))      # mypy accepts this
```

The hint is useful when mypy can work out the dtype of what you pass. In the second call it cannot (on the versions above). Neither call is stopped by Python itself at runtime, since annotations are not enforced. If wrong dtypes can arrive from outside, check `img.dtype` and raise.

**Where indexing alone stops working:** operations that *calculate new values from several positions*, such as blurring or averaging channels, need tools beyond this unit.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. Blank-file build in a new setting  
> Create `src/gridkit/readings.py` and `tests/test_readings.py`.
>
> `clean_readings(table)` takes a `float64` table of shape `(days, sensors)` and returns a **new** table with:
>
> - the newest day (the last row) first,
> - only sensors 0, 2, 4, and so on,
> - every negative reading replaced by `0.0`.
>
> It raises `ValueError` if the input is not 2-D and never changes the input.
>
> Your tests must cover a normal case (include `0.1 + 0.2` as a reading), zero days, a 1-D input, and an unchanged input. Write the expected output shape for a `(2, 3)` input before coding. Finish with pytest, mypy and ruff all passing.

> [!check]- Answer & Why  
> A `(2, 3)` input gives `(2, 2)`: both days, sensors 0 and 2.
>
> 
>
```python
"""Clean a (days, sensors) table of readings."""

import numpy as np
from numpy.typing import NDArray


def clean_readings(table: NDArray[np.float64]) -> NDArray[np.float64]:
    """Newest day first, sensors 0, 2, 4, ..., negatives replaced by 0.0."""
    if table.ndim != 2:
        raise ValueError(f"expected (days, sensors), got shape {table.shape}")
    out = table[::-1, ::2].copy()
    out[out < 0] = 0.0
    return out
```
>
> 
>
```python
import numpy as np
import pytest

from gridkit.readings import clean_readings


def test_reorders_selects_and_clamps() -> None:
    table = np.array([[1.0, 9.0, -2.0], [0.1 + 0.2, 9.0, 4.0]])
    before = table.copy()
    out = clean_readings(table)
    expected = np.array([[0.3, 4.0], [1.0, 0.0]])
    np.testing.assert_allclose(out, expected, strict=True)
    np.testing.assert_array_equal(table, before, strict=True)
    assert not np.shares_memory(out, table)


def test_no_days() -> None:
    assert clean_readings(np.zeros((0, 3))).shape == (0, 2)


def test_rejects_1d() -> None:
    with pytest.raises(ValueError):
        clean_readings(np.zeros(3))
```
>
> **Why the order matters:** `.copy()` comes before the mask assignment. Without it, `out` is a view and writing zeros would overwrite the caller's negative readings.
>
> `allclose` is used for the computed float. `array_equal` is right for the unchanged-input check, because nothing should have changed at all.

> [!question] 2. Shape diagnosis  
> The red-channel test reports `(shapes (4, 3), (2, 4) mismatch)`, with actual listed first. The input has shape `(2, 4, 3)`. What did the code most likely write, and what is the fix?

> [!check]- Answer & Why  
> It wrote `rgb[0]`, which drops the **row** axis and leaves `(columns, channels) = (4, 3)`. The fix is `rgb[:, :, 0]`, which drops the channel axis and leaves `(2, 4)`. Matching the surviving numbers against `(2, 4, 3)` tells you which axis was removed.

> [!question] 3. Review a claim  
> A teammate says: "The parameter is `NDArray[np.float64]` and mypy passes, so delete the `ndim` check." What do you reply, and which test protects your answer?

> [!check]- Answer & Why  
> Keep the check. The hint describes dtype and leaves the number of dimensions open, and mypy does not run the program. A `pytest.raises(ValueError)` test with a wrong-dimension input fails if someone removes the check and the function then raises a different error or returns silently.

### Retention Anchors

**Decision triggers**

| You need | Reach for |
| --- | --- |
| A rectangle | two slices, `start : start + size` |
| Reversed order | `::-1` on that axis |
| One channel | integer in the third position |
| Replace by condition | copy or zeros, then mask assignment |
| Compare integer or bool arrays | `np.testing.assert_array_equal(..., strict=True)` |
| Compare computed floats | `np.testing.assert_allclose` |

**Invariants**

- Predict the output shape before running.
- Check `ndim` at the boundary; `NDArray[...]` describes dtype only.
- A slice is a view. If the contract says "new array", call `.copy()`.

**Error traps**

- `assert a == b` on arrays.
- Trusting a slice to fail when it runs off the edge.
- Writing to a view before copying.
- Expected arrays without an explicit dtype under `strict=True`.

**Rebuild from memory tomorrow:** stub, test, red, check, index, copy, green, type-check. Write all five grid functions from a blank file without looking.
