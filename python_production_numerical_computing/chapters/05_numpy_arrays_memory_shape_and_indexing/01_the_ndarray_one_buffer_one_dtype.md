## The ndarray: One Buffer, One dtype

### Advance Organizer

You are starting the numerical part of the course. You already write functions, classes and tests in plain Python. From here on you also work with large blocks of numbers, and the basic container for them is NumPy's **ndarray** ("n-dimensional array", or just "array").

```plaintext
Python core → objects and protocols → async → [NumPy arrays: YOU ARE HERE] → tables (Polars/Pandas)
```

This unit answers one question: **what is an array, physically, in memory?** The answer lets you predict its size in bytes and what happens when a value does not fit.

Three refreshers:

- **Bytes:** memory is a row of numbered byte slots, and a fixed number of bytes can only hold a limited range of values.
- **Grids:** in row-major order, position = `row * n_cols + col`.
- **Lists:** a list is an ordered, mutable collection that supports indexing and methods such as `append`.

**Setup.** NumPy is a third-party package. In your activated virtual environment, run `python -m pip install numpy`. This unit assumes NumPy 2 or newer.

---

> [!question] Entry Prediction  
> An array called `readings` holds the numbers 21, 22, 23 with the type `int16`, meaning each number gets 16 **bits** (8 bits make 1 byte).
>
> 1. How many bytes do the three numbers occupy?
> 2. You run `readings[0] = 3.7`. What does the array hold now, and is it still an integer array?
>
> Write both answers down before reading on.

> [!check]- Answer & Why
>
> 1. **6 bytes.** Each number takes 16 ÷ 8 = 2 bytes, and there are 3 of them.
> 2. It holds **3, 22, 23** and is **still `int16`**. The slot has a fixed type, so the incoming value is converted to fit the slot. The `.7` is thrown away with no warning.
>
> If you guessed 3.7 or 4, you were applying list behavior or rounding. The rest of the unit shows why neither happens.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Run it

A weather station records three whole-number temperatures. Save this as `first_array.py` and run `python first_array.py`.

```python
import numpy as np

readings = np.fromiter([21, 22, 23], dtype=np.int16)

print(readings)           # [21 22 23]
print(readings.dtype)     # int16
print(readings.itemsize)  # 2
print(readings.shape)     # (3,)
print(readings.ndim)      # 1
print(readings.size)      # 3
print(readings.nbytes)    # 6
```

`np.fromiter` takes any iterable and a type, and builds a one-dimensional array. This unit builds arrays with only two calls, `np.fromiter` and `np.full`, because with both you can state the type yourself. The everyday ways of building arrays come in the next unit.

| Attribute | Plain meaning |
| --- | --- |
| `dtype` | "data type": the single type shared by **every** element |
| `itemsize` | bytes used by **one** element |
| `shape` | a tuple giving the length along each direction |
| `ndim` | number of directions (also called **axes**), equal to `len(shape)` |
| `size` | total number of elements |
| `nbytes` | bytes of element data, equal to `size * itemsize` |

`(3,)` is a tuple with one item. The comma is what makes it a tuple, since `(3)` is just the number 3.

#### Step 2: Representational. See the memory

A **buffer** is one block of byte slots. **Contiguous** means the elements sit side by side with no gaps. **Homogeneous** means they are all the same type.

A list is organized differently. It stores **references** (addresses saying where something lives), and each value is a separate object elsewhere in memory.

```mermaid
flowchart TB
  subgraph LIST["Python list holding 21, 22, 23"]
    L["list: ref, ref, ref"]
    L --> O1["separate int object: 21"]
    L --> O2["separate int object: 22"]
    L --> O3["separate int object: 23"]
  end
  subgraph ARR["NumPy ndarray"]
    H["description: dtype int16, shape (3,)"] --> B["ONE buffer: bytes 0-1 hold 21, bytes 2-3 hold 22, bytes 4-5 hold 23"]
  end
```

Now a grid: 2 days with 3 readings each, so shape `(2, 3)`. Memory is still a single line of bytes, so the rows are laid end to end. This is row-major order, NumPy's default for new arrays.

| (row, col) | (0,0) | (0,1) | (0,2) | (1,0) | (1,1) | (1,2) |
| --- | --- | --- | --- | --- | --- | --- |
| position | 0 | 1 | 2 | 3 | 4 | 5 |
| bytes (`int16`) | 0–1 | 2–3 | 4–5 | 6–7 | 8–9 | 10–11 |

Element (1,1) is at position $1 \times 3 + 1 = 4$, so it starts at byte $4 \times 2 = 8$.

You can create this grid, filled with zeros, by giving `np.full` a shape, a fill value and a type:

```python
import numpy as np

grid = np.full((2, 3), 0, dtype=np.int16)
print(grid)
# [[0 0 0]
#  [0 0 0]]
print(grid.shape, grid.ndim, grid.size, grid.nbytes)  # (2, 3) 2 6 12
```

#### Step 3: Abstract. The invariant

> **An ndarray is one buffer of equal-sized elements, all read with one dtype, plus a shape that says how to interpret the line of elements as a grid.**

$$
\text{size} = \text{product of the numbers in shape} \qquad \text{nbytes} = \text{size} \times \text{itemsize}
$$

| dtype | bytes each | what it holds |
| --- | --- | --- |
| `np.int8` | 1 | whole numbers, −128 to 127 |
| `np.uint8` | 1 | whole numbers, 0 to 255 ("u" means unsigned: no negatives) |
| `np.int16` | 2 | whole numbers, −32,768 to 32,767 |
| `np.int32` | 4 | whole numbers, about ±2.1 billion |
| `np.int64` | 8 | whole numbers, about ±9.2 quintillion |
| `np.float32` | 4 | decimals, about 7 reliable digits |
| `np.float64` | 8 | decimals, about 15 reliable digits |

---

### First-Principles Mechanism & Misconceptions

#### Why must there be only one dtype?

Because it lets NumPy **calculate** where an element is:

$$
\text{byte offset of position } k = k \times \text{itemsize}
$$

This works only if every element has the same width. If element 0 took 2 bytes and element 1 took 40, multiplying would land in the wrong place. One dtype also tells NumPy how to interpret the bytes it finds there, so the type does not have to be stored beside every value.

That affects memory use. In the usual 64-bit Python (CPython), a float in a list costs an 8-byte reference plus a 24-byte float object. In a `float64` array it costs 8 bytes. For a million distinct floats, that is about 32 million bytes against 8 million.

`nbytes` counts only the element data. The array's small description (dtype, shape and so on) takes a little extra memory.

#### Misconception 1: "An array is a faster list that keeps mixed types"

> [!question] Predict  
> What does this print?
>
> 
>
```python
mixed = np.fromiter([1, 2.7, 3], dtype=np.int64)
print(mixed)
mixed[0] = "hello"
```

> [!check]- Answer & Why  
> **Refute:** it prints `[1 2 3]`, then the last line raises `ValueError`. The 2.7 lost its fraction, and `"hello"` cannot be turned into an integer.
>
> **Repair:** an array does not keep each value's own type. Every value is converted to the dtype or rejected. When items are truly different kinds of thing, use a list, a tuple or a dataclass.
>
> **Boundary:** NumPy also has an `object` dtype, which stores references and so can mix types. It gives up the compact numeric layout, and the rules in this unit do not describe it.

#### Misconception 2: "Assigning 3.7 turns an int array into a float array"

> [!question] Predict
>
> 
>
```python
counts = np.fromiter([10, 20, 30], dtype=np.int64)
counts[0] = 3.7
counts[1] = -3.7
print(counts, counts.dtype)
```

> [!check]- Answer & Why  
> **Refute:** it prints `[ 3 -3 30] int64`.
>
> **Why:** assignment writes into an existing 8-byte integer slot. It cannot change the type of the buffer, so NumPy converts the value. The conversion **truncates toward zero** (chops off the fraction), so −3.7 becomes −3, not −4.
>
> **Repair:** choose the dtype when you create the array. If fractions are possible, create it as `np.float64`.
>
> A list behaves differently: `items[0] = 3.7` swaps in a reference to a float object, so the list now holds a float.

#### The boundary: integers can wrap silently

**Wrapping** means going past the top of the range and reappearing at the bottom, like a car's odometer rolling over.

The one new operation below is `+` between two arrays of the same shape, which adds matching slots. The full rules of array arithmetic come later.

```python
levels = np.fromiter([100, 50], dtype=np.int8)
doubled = levels + levels
print(doubled, doubled.dtype)  # [-56 100] int8
```

200 does not fit in `int8`. With 256 possible patterns in one byte, the stored result is $200 - 256 = -56$. **No error and no warning.** The fix is to choose a wide enough dtype for the *results*, here `np.int16`, not only for the inputs.

Different ways of not fitting behave differently:

| What you do | What happens |
| --- | --- |
| Put a decimal such as 3.7 into an integer slot | Truncated, silently |
| Assign a plain Python integer that is out of range, such as `levels[0] = 200` | `OverflowError` |
| Integer **array** arithmetic goes out of range | Wraps, silently |
| Put a decimal into a `float32` slot | Rounded to the nearest `float32`, silently |

---

### Contrasting Cases

> [!question] Fill in shape, ndim and nbytes for each
>
|  | Code |
| --- | --- |
| A | `np.fromiter([1, 2, 3], dtype=np.int8)` |
| B | `np.fromiter([1, 2, 3], dtype=np.float64)` |
| C | `np.full((6,), 0, dtype=np.int16)` |
| D | `np.full((2, 3), 0, dtype=np.int16)` |
| E | `np.full((1, 6), 0, dtype=np.int16)` |
| F | `np.full((2, 3, 4), 0, dtype=np.float32)` |
| G (non-example) | `[1, 2.5, "three"]` |

> [!check]- Answer & Why
>
|  | shape | ndim | nbytes | What the contrast shows |
| --- | --- | --- | --- | --- |
| A | `(3,)` | 1 | 3 | baseline |
| B | `(3,)` | 1 | 24 | same values and shape as A, 8 times the bytes |
| C | `(6,)` | 1 | 12 | a single line of 6 |
| D | `(2, 3)` | 2 | 12 | same bytes as C, arranged as 2 rows |
| E | `(1, 6)` | 2 | 12 | **one row** is still a 2-D grid, so it is not the same shape as C |
| F | `(2, 3, 4)` | 3 | 96 | two grids of 3 × 4: 24 elements × 4 bytes |
| G | none | none | none | a list has no `shape` or `dtype`, and each item is its own object |

---

### Worked Example → Faded Example

#### Worked: a typed, tested module from a blank file

**Spec:** store one week of hourly temperatures, with decimals, at 4 bytes per reading. Also predict the byte count without asking NumPy.

```python
# weather.py
import numpy as np

def predict_nbytes(shape: tuple[int, ...], itemsize: int) -> int:
    count = 1
    for length in shape:
        count *= length
    return count * itemsize

def blank_week(n_days: int, n_hours: int) -> np.ndarray:
    return np.full((n_days, n_hours), 0.0, dtype=np.float32)

if __name__ == "__main__":
    week = blank_week(7, 24)
    print(week.shape, week.ndim, week.dtype)  # (7, 24) 2 float32
    print(week.itemsize, week.nbytes)         # 4 672
    assert week.nbytes == predict_nbytes(week.shape, week.itemsize)
```

| Decision | Why |
| --- | --- |
| `float32` | The spec needs decimals in 4 bytes |
| `(n_days, n_hours)` | Rows first: one row per day |
| `tuple[int, ...]` | A tuple of any number of integers, so it works for any `ndim` |
| `count = 1` | Starting a product at 0 would always give 0 |
| `__main__` guard | Importing the module in a test does not run the demo |

Put the test in the same folder and run `python -m pytest`.

```python
# test_weather.py
import numpy as np

from weather import blank_week, predict_nbytes

def test_blank_week_layout() -> None:
    week = blank_week(2, 3)
    assert week.shape == (2, 3)
    assert week.ndim == 2
    assert week.dtype == np.float32
    assert week.nbytes == 24

def test_zero_days_has_no_element_data() -> None:
    week = blank_week(0, 3)
    assert week.shape == (0, 3)
    assert week.nbytes == 0

def test_predict_nbytes() -> None:
    assert predict_nbytes((7, 24), 4) == 672
```

#### Faded: you supply the decisions

> [!question] Complete the blanks  
> A gray screen image is `height` rows by `width` columns. Each pixel is a whole-number brightness from 0 to 255, stored in 1 byte. Start every pixel white (255).
>
> 
>
```python
import numpy as np


def blank_screen(height: int, width: int) -> np.ndarray:
    return np.full(______, ______, dtype=______)
```
>
> Then predict `blank_screen(480, 640).nbytes`.

> [!check]- Answer & Why
>
> 
>
```python
return np.full((height, width), 255, dtype=np.uint8)
```
>
> `nbytes` is 480 × 640 × 1 = **307,200**.
>
> The shape is a tuple with rows first. `uint8` covers 0 to 255 in one byte. `int8` also uses one byte but stops at 127, so it cannot represent white.

---

### Exit Check (Unassisted Production)

Close the material above. Answer on paper or in a blank file before opening any key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why one dtype lets NumPy find element `k` by arithmetic. Then give the starting byte of element (2, 1) in a `float64` array of shape `(4, 5)`.

> [!check]- Answer & Why  
> All elements have the same width, so element `k` starts at `k * itemsize` bytes from the start of the buffer. The dtype also says how to read those bytes.
>
> Position is 2 × 5 + 1 = 11. The starting byte is 11 × 8 = **88**. If you got 72, you used the number of rows (4) where the number of columns (5) belongs.

> [!question] 2. Discrimination  
> Which uses more element data: shape `(3, 4)` as `float64`, or shape `(2, 3, 4)` as `float32`? And would a test checking only `nbytes` notice if `(3, 4)` were accidentally written as `(4, 3)`?

> [!check]- Answer & Why  
> They are **equal**: 12 × 8 = 96 and 24 × 4 = 96.
>
> The `nbytes` test would **not** notice the swap, because 3 × 4 and 4 × 3 give the same count. Assert on `shape` to check the arrangement.

> [!question] 3. Shape debugging  
> The author wanted 3 rows and 4 columns of zeros. State what this prints, name the mistake and fix it.
>
> 
>
```python
grid = np.full(3, 4, dtype=np.int16)
print(grid, grid.shape, grid.ndim, grid.nbytes)
```

> [!check]- Answer & Why  
> It prints `[4 4 4] (3,) 1 6`.
>
> `np.full` reads the first argument as the shape and the second as the fill value. So this asked for 3 elements, each equal to 4. The shape must be **one tuple**:
>
> 
>
```python
grid = np.full((3, 4), 0, dtype=np.int16)  # shape (3, 4), ndim 2, 24 bytes
```

> [!question] 4. Novel transfer: write it from a blank file  
> Create `health.py` and `test_health.py`.
>
> - `empty_log(n_patients, n_hours)` returns a zero-filled grid of heart rates, one row per patient. Rates are whole numbers from 0 to 250. Use as few bytes as possible.
> - `step_samples(values)` takes a `list[int]` of step counts, each from 0 to 20,000, and returns a one-dimensional array using the smallest **signed** integer dtype that fits.
> - Annotate both functions. Test the shape, dtype and byte count, including an empty list.
>
> Then run pytest, your type checker and ruff.

> [!check]- Answer & Why
>
> 
>
```python
# health.py
import numpy as np


def empty_log(n_patients: int, n_hours: int) -> np.ndarray:
    return np.full((n_patients, n_hours), 0, dtype=np.uint8)


def step_samples(values: list[int]) -> np.ndarray:
    return np.fromiter(values, dtype=np.int16)
```
>
> 
>
```python
# test_health.py
import numpy as np

from health import empty_log, step_samples


def test_empty_log_layout() -> None:
    log = empty_log(3, 24)
    assert log.shape == (3, 24)
    assert log.dtype == np.uint8
    assert log.nbytes == 72


def test_step_samples_layout() -> None:
    steps = step_samples([0, 500, 20_000])
    assert steps.shape == (3,)
    assert steps.dtype == np.int16
    assert steps.nbytes == 6


def test_step_samples_empty() -> None:
    steps = step_samples([])
    assert steps.shape == (0,)
    assert steps.nbytes == 0
```
>
> `uint8` reaches 255, enough for 250. `int8` stops at 127. For steps, `int16` reaches 32,767.
>
> **Watch the boundary:** adding two arrays of step counts of 20,000 each would exceed 32,767 and wrap silently. If you plan to add them, store them as `int32`.

> [!question] 5. Spiral link: approximation
>
> 
>
```python
x = np.fromiter([0.1], dtype=np.float32)
print(float(x[0]))  # 0.10000000149011612
```
>
> Why is this not exactly 0.1? Which check passes: `abs(float(x[0]) - 0.1) < 1e-6` or `< 1e-12`?

> [!check]- Answer & Why  
> 0.1 has no exact binary floating-point form. `float32` has fewer bits than a regular Python float, so its nearest value is farther from 0.1.
>
> The error is about 0.0000000015 (1.5e-9). The `1e-6` check passes and the `1e-12` check fails. Choose a tolerance that suits the dtype's precision.

> [!question] 6. Spiral link: lists  
> `items.append(4)` works on a list. What happens with `readings.append(4)` on an array, and which fact about layout explains the design?

> [!check]- Answer & Why  
> It raises `AttributeError`, because arrays have no `append` method.
>
> An array's buffer has a fixed number of slots set at creation. A list is designed to grow by adding references. A common pattern is to collect an unknown number of values in a list, then build one array when you have them all.

**Exit gate:** move on when you can do question 4 from a blank file and get questions 1 and 3 right without looking back.

---

### Retention Anchors

**Primitives**

- **Buffer:** one block of equal-width elements, side by side.
- **dtype / itemsize:** how to read each element, and how many bytes it takes.
- **shape / ndim:** the length of each axis, and how many axes there are.

**Causal edges**

- One width → element location is calculated by multiplication.
- One dtype → written values are converted or rejected.
- Shape and dtype → `nbytes` = (product of shape) × `itemsize`.
- Fixed width → integer array arithmetic can wrap without warning.

**Refuted**

- ✗ "Arrays keep mixed types like lists." → A numeric array has exactly one dtype.
- ✗ "Writing 3.7 upgrades an int array." → It stores 3, and the dtype stays the same.
- ✗ "NumPy will warn me about integer overflow." → Not in array arithmetic.
