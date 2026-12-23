## Reshape, Transpose, and Joining Axes

### Advance Organizer

**Where you are:** Chapter 5, NumPy arrays. You can already index arrays, slice them and tell whether two arrays share memory.

**Prerequisite in one sentence:** an array is one block of memory (the *buffer*) plus a *shape* and *strides* (how many bytes to jump for one step along each axis), and a *view* is a second array that reads the same buffer.

**The problem this solves:** a logging device usually hands you one long one-dimensional ("flat") run of numbers. Your analysis wants a three-axis array, `(days, sensors, readings)`, so that `cube[1, 2]` means "day 1, sensor 2, all its readings". You will learn to:

1. recut an array into a new shape (**reshape**),
2. reorder its axes (**transpose**),
3. join arrays (**concatenate** and **stack**).

> [!question] Entry Prediction  
> Here is a grid with 3 rows and 4 columns:
>
> 
>
```python
a = np.array([[0, 1, 2, 3],
              [4, 5, 6, 7],
              [8, 9, 10, 11]])
```
>
> 1. Write the rows of `a.reshape(4, 3)` (a request for 4 rows of 3).
> 2. Write the rows of `a.T` (the *transpose* of `a`).
> 3. Does either one move numbers around in memory?

> [!check]- Answer & Why
>
> 1. `a.reshape(4, 3)` is `[[0,1,2], [3,4,5], [6,7,8], [9,10,11]]`. The numbers stay in the same sequence and the row breaks move.
> 2. `a.T` is `[[0,4,8], [1,5,9], [2,6,10], [3,7,11]]`. Each old column becomes a row.
> 3. Neither does here. Both are views of the same buffer. They differ only in how they *read* it.
>
> Both results have shape `(4, 3)`, so the shape alone cannot tell you which one you got.

---

### Concrete-to-Abstract Model

#### 1. Reshape: one tape, new row breaks

Picture the 12 numbers as a tape. **Reading order** is the order you get by walking an array with the *last index changing fastest*. For a grid, that is left to right, then the next row down (the row-major order you met with grids on paper).

```text
tape:           0 1 2 3 4 5 6 7 8 9 10 11

reshape(3, 4):  [0 1 2 3] [4 5 6 7] [8 9 10 11]
reshape(4, 3):  [0 1 2] [3 4 5] [6 7 8] [9 10 11]
reshape(2, 6):  [0 1 2 3 4 5] [6 7 8 9 10 11]
```

Reshape reads the source in reading order and fills the new shape in reading order. The element count must match: 12 numbers fit `(2, 6)` but not `(5, 3)`, which raises a `ValueError`.

**Letting NumPy compute one length.** Write `-1` for one axis, and NumPy divides the element count by the product of the other lengths.

| Call on 24 values | NumPy computes | Result shape |
| --- | --- | --- |
| `log.reshape(-1, 3, 4)` | 24 ÷ (3 × 4) = 2 | `(2, 3, 4)` |
| `log.reshape(2, -1, 4)` | 24 ÷ (2 × 4) = 3 | `(2, 3, 4)` |
| `log.reshape(-1)` | 24 | `(24,)`, flat again |
| `log.reshape(-1, 5)` | 24 ÷ 5 is not whole | `ValueError` |

You may use only one `-1`, because with two unknowns there is no single answer.

#### 2. Three axes: where does each element land?

For a grid you used `position = row * n_cols + col`. With shape `(2, 3, 4)`, the same idea gains one level. Each day holds 3 × 4 = 12 values and each sensor holds 4:

$$
\text{position} = d \times 12 + s \times 4 + r
$$

To go backwards from a position, use `//` and `%`:

| position | `d = pos // 12` | `s = (pos % 12) // 4` | `r = pos % 4` | lands at |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | `[0, 0, 0]` |
| 5 | 0 | 1 | 1 | `[0, 1, 1]` |
| 17 | 1 | 1 | 1 | `[1, 1, 1]` |
| 23 | 1 | 2 | 3 | `[1, 2, 3]` |

This works only if the log was **written** in that order: day changes slowest, then sensor, then reading. Reshape cannot check this. It checks the count and nothing about what the numbers mean.

#### 3. Transpose: reorder the axes, leave the numbers

`a.T` turns rows into columns, so `a.T[j, i]` is the same element as `a[i, j]`. NumPy does this by swapping the shape and the strides:

|  | shape | strides (8-byte integers) | meaning |
| --- | --- | --- | --- |
| `a` | `(3, 4)` | `(32, 8)` | down one row: jump 32 bytes |
| `a.T` | `(4, 3)` | `(8, 32)` | down one row: jump 8 bytes |

With three or more axes, you name the **old axis numbers in their new order**. `b = a.transpose(0, 2, 1)` means "keep axis 0 first, then old axis 2, then old axis 1". So `b[x, y, z]` is `a[x, z, y]`.

Two boundaries:

- On a 3-axis array, `.T` reverses *all* axes: `(2, 3, 4)` becomes `(4, 3, 2)`. To swap only the last two, use `transpose(0, 2, 1)`.
- On a flat array, `.T` changes nothing, since there is only one axis to order.

#### 4. Joining: concatenate or stack?

Take two days, each a `(3 sensors, 4 readings)` grid:

```text
day0 = [[ 0  1  2  3]        day1 = [[12 13 14 15]
        [ 4  5  6  7]                [16 17 18 19]
        [ 8  9 10 11]]               [20 21 22 23]]
```

- `np.concatenate` glues along an **existing** axis. That axis gets longer.
- `np.stack` creates a **new** axis. Each input becomes one entry along it.

| Call | Result shape | What you get |
| --- | --- | --- |
| `np.stack([day0, day1], axis=0)` | `(2, 3, 4)` | a new "day" axis, placed first |
| `np.concatenate([day0, day1], axis=1)` | `(3, 8)` | row 0 is `0 1 2 3 12 13 14 15` |
| `np.concatenate([day0, day1], axis=0)` | `(6, 4)` | 6 rows, so days and sensors are mixed in one axis |

For `concatenate`, `axis` says which axis grows. For `stack`, it says where the new axis goes.

`stack` needs identical shapes. `concatenate` needs the same number of axes and equal lengths on every axis *except* the one being joined. Both return a new array, so the data is copied.

#### The invariant

> **Reshape keeps the reading order and changes the grouping. Transpose keeps each element's set of indices and changes their order, which changes the reading order.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a tick-by-tick sensor log

**Situation:** 3 sensors, 4 readings per day, 2 days. At each *tick* (one moment of measurement) the logger reads all 3 sensors. The tape therefore looks like this:

| position | 0 | 1 | 2 | 3 | 4 | 5 | … |
| --- | --- | --- | --- | --- | --- | --- | --- |
| tick | 0 | 0 | 0 | 1 | 1 | 1 | … |
| sensor | 0 | 1 | 2 | 0 | 1 | 2 | … |

Written order is `(day, tick, sensor)`. Wanted order is `(days, sensors, readings)`.

```mermaid
flowchart LR
    A["flat log (24,)<br/>written as day, tick, sensor"] -->|"reshape(-1, 4, 3)<br/>group, same order"| B["as_logged (2, 4, 3)<br/>days, ticks, sensors"]
    B -->|"transpose(0, 2, 1)<br/>swap last two axes"| C["cube (2, 3, 4)<br/>days, sensors, readings"]
```

| Step | Why |
| --- | --- |
| 1. `reshape(-1, n_readings, n_sensors)` | The new shape must copy the order in which the data was **written**, slowest-changing first. |
| 2. `-1` for days | The log may hold any number of complete days. |
| 3. `transpose(0, 2, 1)` | Days stay first. Sensors (old axis 2) move ahead of readings (old axis 1). |

`sensor_log.py`:

```python
import numpy as np

def cube_from_ticks(log: np.ndarray, n_sensors: int, n_readings: int) -> np.ndarray:
    """Turn a tick-by-tick flat log into (days, sensors, readings)."""
    as_logged = log.reshape(-1, n_readings, n_sensors)
    return as_logged.transpose(0, 2, 1)

def main() -> None:
    log = np.arange(24, dtype=np.int64)  # each value equals its position
    cube = cube_from_ticks(log, n_sensors=3, n_readings=4)
    print(cube.shape)
    print(cube[0])
    print(np.shares_memory(log, cube))

if __name__ == "__main__":
    main()
```

Output of `python sensor_log.py`:

```text
(2, 3, 4)
[[ 0  3  6  9]
 [ 1  4  7 10]
 [ 2  5  8 11]]
True
```

**Trace one element.** Value 14 sits at day `14 // 12 = 1`, which leaves 2 positions into that day: tick 0, sensor 2. So it is `as_logged[1, 0, 2]`, and after the swap it is `cube[1, 2, 0]`.

`test_sensor_log.py` (`.tolist()` turns an array into nested Python lists, which `==` can compare as one True or False):

```python
import numpy as np
import pytest

from sensor_log import cube_from_ticks

def test_each_row_is_one_sensor() -> None:
    cube = cube_from_ticks(np.arange(24), n_sensors=3, n_readings=4)
    assert cube.shape == (2, 3, 4)
    assert cube[1, 2].tolist() == [14, 17, 20, 23]

def test_missing_value_is_rejected() -> None:
    with pytest.raises(ValueError):
        cube_from_ticks(np.arange(23), n_sensors=3, n_readings=4)
```

#### Faded step: your turn to fill the blanks

> [!question] A differently ordered export  
> A second logger writes **one sensor at a time**: all of sensor 0 (day 0, then day 1), then all of sensor 1, then sensor 2. There are still 4 readings per day. Complete the function, then say what `out[1, 2]` is for `log = np.arange(24)`.
>
> 
>
```python
def cube_from_sensor_blocks(log: np.ndarray) -> np.ndarray:
    as_logged = log.reshape(___, ___, ___)
    return as_logged.transpose(___, ___, ___)
```

> [!check]- Answer & Why
>
> 
>
```python
as_logged = log.reshape(3, -1, 4)     # sensors, days, readings
return as_logged.transpose(1, 0, 2)   # days, sensors, readings
```
>
> `out[1, 2]` is `[20, 21, 22, 23]`.
>
> **Why:** the written order is `(sensor, day, reading)`, so the reshape must say exactly that. The transpose then takes old axis 1 (days), old axis 0 (sensors) and old axis 2 (readings). `out[1, 2]` is `as_logged[2, 1]`: sensor 2, day 1, which starts at position 2 × 8 + 1 × 4 = 20.

#### Misconception 1: "`a.reshape(4, 3)` is the same as `a.T`"

They share a shape and hold different arrangements. Using the grid from the prediction:

```python
assert a.reshape(4, 3)[0].tolist() == [0, 1, 2]  # next three on the tape
assert a.T[0].tolist() == [0, 4, 8]              # old column 0
```

Use **reshape** to change how a run of values is grouped. Use **transpose** to change which axis comes first.

> [!question] Shape-debugging: right shape, wrong data  
> A colleague processes the **tick-by-tick** log with `cube = log.reshape(2, 3, 4)`. It runs without any error. With `log = np.arange(24)`, what is `cube[0, 0]`, what should it be, and why did nothing fail?

> [!check]- Answer & Why  
> It is `[0, 1, 2, 3]`. Those values are sensors 0, 1, 2 and then 0 again, mixed into one supposed "sensor" row. It should be `[0, 3, 6, 9]`.
>
> Nothing failed because 2 × 3 × 4 = 24, and the count is all that reshape checks. The fix is `log.reshape(2, 4, 3).transpose(0, 2, 1)`. To catch this kind of bug, test actual values at known positions as well as the shape.

#### Misconception 2: "Transpose rewrites the data in memory"

```python
a = np.arange(12, dtype=np.int64).reshape(3, 4)
t = a.T
print(a.strides, t.strides)        # (32, 8) (8, 32)
print(np.shares_memory(a, t))      # True
t[1, 0] = 99
print(a[0, 1])                     # 99: same memory slot

flat = t.reshape(-1)
print(np.shares_memory(a, flat))   # False: this one copied
```

Transpose itself only builds a new description of the same buffer. The last two lines show a boundary for **reshape**: it returns a view when it can and a copy when it must.

The reading order of `t` is `0, 99, 8, 2, 5, 9, …`, which jumps around the buffer unevenly. No single stride can describe that walk as a flat array, so NumPy writes a new buffer. Do not assume that writing into a reshaped array changes the original; check with `np.shares_memory`.

Note also that reshape follows the reading order of the array **you call it on** (`t` here), which may differ from the order in the buffer.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words: why does `a.T` share memory with `a`, while `a.T.reshape(-1)` does not?

> [!check]- Answer & Why  
> `a.T` can be described by the same buffer with the shape and strides swapped, so nothing needs to move. Flattening `a.T` asks for the values `0, 4, 8, 1, …` as one evenly stepped run. In the buffer, the steps between them are +4, +4, −7 positions. One stride cannot express uneven steps, so the values must be copied into a new buffer.

> [!question] 2. Build from a blank file  
> Close the examples above. A greenhouse logger produces two flat logs, `morning` and `afternoon`, each written tick by tick as `(day, tick, sensor)`. Create `sessions.py` and `test_sessions.py` with:
>
> - `full_days(morning, afternoon, n_sensors, n_readings)`, returning `(days, sensors, readings)` with the afternoon readings following the morning readings. `n_readings` is the count **per session**.
> - `by_session(...)`, with the same inputs, returning `(days, sessions, sensors, readings)`.
> - Type annotations on every function, and no Python loops.
>
> Use `morning = np.arange(12)`, `afternoon = np.arange(100, 112)`, 3 sensors and 2 readings. Your tests must show that:
>
> - `full_days(...)[0]` is `[[0,3,100,103], [1,4,101,104], [2,5,102,105]]`
> - `by_session(...)[1, 1, 2]` equals a value you work out by hand first
> - logs with unequal day counts raise `ValueError`
>
> Then run `python -m pytest`, `mypy .` and `ruff check .`.

> [!check]- Answer & Why  
> `sessions.py`:
>
> 
>
```python
import numpy as np


def to_cube(log: np.ndarray, n_sensors: int, n_readings: int) -> np.ndarray:
    return log.reshape(-1, n_readings, n_sensors).transpose(0, 2, 1)


def full_days(
    morning: np.ndarray, afternoon: np.ndarray, n_sensors: int, n_readings: int
) -> np.ndarray:
    am = to_cube(morning, n_sensors, n_readings)
    pm = to_cube(afternoon, n_sensors, n_readings)
    return np.concatenate([am, pm], axis=2)


def by_session(
    morning: np.ndarray, afternoon: np.ndarray, n_sensors: int, n_readings: int
) -> np.ndarray:
    am = to_cube(morning, n_sensors, n_readings)
    pm = to_cube(afternoon, n_sensors, n_readings)
    return np.stack([am, pm], axis=1)
```
>
> `test_sessions.py`:
>
> 
>
```python
import numpy as np
import pytest

from sessions import by_session, full_days


def test_full_days() -> None:
    out = full_days(np.arange(12), np.arange(100, 112), 3, 2)
    assert out.shape == (2, 3, 4)
    assert out[0].tolist() == [[0, 3, 100, 103], [1, 4, 101, 104], [2, 5, 102, 105]]


def test_by_session() -> None:
    out = by_session(np.arange(12), np.arange(100, 112), 3, 2)
    assert out.shape == (2, 2, 3, 2)
    assert out[1, 1, 2].tolist() == [108, 111]


def test_unequal_day_counts_are_rejected() -> None:
    with pytest.raises(ValueError):
        full_days(np.arange(12), np.arange(6), 3, 2)
    with pytest.raises(ValueError):
        by_session(np.arange(12), np.arange(6), 3, 2)
```
>
> **Why `concatenate(axis=2)`:** morning and afternoon readings belong to the *same* readings axis, so that axis grows from 2 to 4.
>
> **Why `stack(axis=1)`:** "session" is a new category that neither input has as an axis, and it must sit right after days.
>
> **Why `[108, 111]`:** day 1 of the afternoon log starts at value 106. Sensor 2 is 2 positions into each tick of 3 values, so it reads 108 and then 111.
>
> **Why unequal days fail:** the days axis is not the one being joined, so its lengths must match.

---

### Retention Anchors

**Core primitives**

| Tool | What it does | Copies? |
| --- | --- | --- |
| `x.reshape(...)` | regroups, keeping reading order | only when it must |
| `-1` | "compute this one length for me" | — |
| `x.T` | reverses all axes | no, view |
| `x.transpose(0, 2, 1)` | puts old axes in the order listed | no, view |
| `np.concatenate(..., axis=k)` | lengthens existing axis `k` | yes |
| `np.stack(..., axis=k)` | inserts a new axis at position `k` | yes |

**Causal edges**

- Order the data was written → shape you pass to `reshape` → order you want → `transpose`.
- Transpose swaps strides → same buffer → writes show through.
- Uneven walk through the buffer → `reshape` has to copy.

**Boundary conditions**

- Reshape requires a matching element count. A matching count does **not** prove the meaning is right.
- Only one `-1` is allowed, and the division must come out whole.
- For 3 or more axes, `.T` is rarely the swap you meant.
- `stack` needs identical shapes. `concatenate` needs matching lengths on all axes except the joined one.

*The module outputs, tests, type check and lint for the two modules were run with NumPy 2.5.3.*
