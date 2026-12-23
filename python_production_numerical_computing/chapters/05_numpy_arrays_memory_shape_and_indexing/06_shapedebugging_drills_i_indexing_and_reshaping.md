## Shape-Debugging Drills I: Indexing and Reshaping

### Advance Organizer

**Goal.** You will take broken NumPy code, write down the shape at every line, find the first line that goes wrong, fix it for a stated reason, and add a check that guards it.

**What you already have:**

- **Masks and integer arrays (ch05.it04):** a True/False array or a list of positions selects items from an array.
- **Reshape, transpose, join (ch05.it05):** `reshape` regroups values, `.T` swaps the axes of a 2-D array, `concatenate` extends an axis, and `stack` adds one.
- **Tracebacks and `assert` (ch00.it06):** read the error from the bottom up, form a hypothesis (a testable guess), and use `assert` to state what must be true.

**When to use this procedure:** an array line raises an `IndexError` or `ValueError`, or the code runs but the numbers look wrong.

**Words used here:**

| Word | Plain meaning | Example |
| --- | --- | --- |
| Spec | The written description of what the code must produce | "one reading per day" |
| Shape | The length of each axis (direction) of an array | `(4, 3)`: 4 rows, 3 columns |
| `ndim` | How many axes there are | `(4, 3)` has `ndim` 2 |
| Scalar | A single value, with no axes | shape `()` |
| First divergence | The earliest line where the shape or meaning differs from the spec | usually the real bug |
| Guard | A check that stops the program when an expectation is false | `assert x.shape == (4,)` |

> [!question] Entry Prediction  
> The data is 4 days of readings from 3 sensors (A, B, C), stored day by day. The code should print sensor C's reading on the last day.
>
> 
>
```python
import numpy as np                 # line 1

flat = np.arange(12)               # line 3
table = flat.reshape(3, 4)         # line 4
sensor_c = table[:, 2]             # line 5
last_day = sensor_c[3]             # line 6
print(last_day)                    # line 7
```
>
> Before running it: which line raises an error, and which line is *wrong*?

> [!check]- Answer & Why  
> Line 6 raises `IndexError`, but line 4 is wrong. The spec says 4 days (rows) by 3 sensors (columns), so the shape must be `(4, 3)`.
>
> Line 4 raises nothing because $3 \times 4 = 12$, the same count as $4 \times 3$. NumPy checks the number of items. It knows nothing about days or sensors.

### Conceptual Why + Worked Example

#### Why you can predict shapes without running

Indexing and reshaping follow fixed rules. Start with one concrete grid:

```python
a = np.arange(12).reshape(4, 3)
# [[ 0  1  2]
#  [ 3  4  5]
#  [ 6  7  8]
#  [ 9 10 11]]
```

| Operation | What happens to the shape | On `a` |
| --- | --- | --- |
| Integer index `a[2]` | That axis disappears | `(3,)` |
| Slice `a[2:3]` | That axis stays, even at length 1 | `(1, 3)` |
| Integer list `a[[3, 0]]` | Axis length becomes the list length | `(2, 3)` |
| Row mask `a[a[:, 0] > 2]` | Row count becomes the number of `True`s | `(3, 3)` |
| Full mask `a[a > 8]` | Result is 1-D | `(3,)` |
| `a.T` | Axis order reverses | `(3, 4)` |
| `a.reshape(2, -1)` | Lengths must multiply to 12; `-1` is inferred | `(2, 6)` |

> [!question] Quick drill: predict all four shapes  
> Using the same `a`:
>
> 1. `a[:, 0]`
> 2. `a[1:, :2]`
> 3. `a.T[1]`
> 4. `a.reshape(-1)`

> [!check]- Answer & Why
>
> 1. `(4,)`: `:` keeps all 4 rows, and the integer `0` removes the column axis.
> 2. `(3, 2)`: both are slices, so both axes stay. Rows 1, 2, 3 and columns 0, 1 survive.
> 3. `(4,)`: `a.T` is `(3, 4)`, then the integer `1` removes the first axis.
> 4. `(12,)`: one axis, so `-1` must stand for all 12 items.

#### Reading shape and index errors

An error message gives you numbers. Translate each one into a fact about your array. (Wording can differ slightly between NumPy versions.)

| Last line of the traceback | What it tells you |
| --- | --- |
| `IndexError: index 3 is out of bounds for axis 0 with size 3` | You asked for position 3. Axis 0 has only positions 0, 1, 2. |
| `IndexError: too many indices for array: array is 1-dimensional, but 2 were indexed` | You think there are 2 axes. There is 1. |
| `ValueError: cannot reshape array of size 12 into shape (5,3)` | You have 12 items but asked for $5 \times 3 = 15$. |
| `ValueError: all the input array dimensions except for the concatenation axis must match exactly, ...` | The pieces being joined differ in length on an axis that is not being extended. The rest of the message names that axis and both sizes. |

The traceback names the line where the problem was **noticed**. The line where it was **made** may be earlier, so you trace upward through the shapes.

#### The procedure

```mermaid
flowchart TD
    A["1. Beside each line, write the shape the SPEC wants"] --> B["2. Predict the shape the CODE makes"]
    B --> C{"3. Is there a line where they differ?"}
    C -->|Yes| D["4. Take the first one and print .shape to confirm"]
    D --> E["5. Fix that line for a stated reason"]
    E --> F["6. Add an assert written from the spec"]
    F --> G["7. Check a known value"]
    C -->|No| G
    G -->|Value is wrong| H["Re-read what each axis means"]
    H --> A
```

#### Worked example: the entry code

The traceback says:

```text
  File ".../drill.py", line 6, in <module>
    last_day = sensor_c[3]
IndexError: index 3 is out of bounds for axis 0 with size 3
```

**Steps 1–3: make the trace table.** Fill "Spec wants" first, without looking at what the code does. Otherwise the code will talk you into its own mistake.

| Line | Code | Spec wants | Code makes | Why the code makes it |
| --- | --- | --- | --- | --- |
| 3 | `np.arange(12)` | `(12,)` | `(12,)` | 12 values, one axis |
| 4 | `flat.reshape(3, 4)` | `(4, 3)` | **`(3, 4)`** | **First divergence** |
| 5 | `table[:, 2]` | `(4,)` | `(3,)` | Keeps 3 rows, drops columns |
| 6 | `sensor_c[3]` | `()` | error | Position 3 does not exist |

**Step 4: confirm.** Hypothesis: "line 4 swapped days and sensors." Add `print(table.shape)` after line 4. It prints `(3, 4)`, so the hypothesis holds.

**Step 5: fix, with a reason.** Rows are days and columns are sensors, and the values are stored day by day. Each row therefore holds 3 values, so write `flat.reshape(4, 3)`.

#### Why "try `.T` until it runs" is not a fix

A tempting patch is to leave line 4 alone and flip the table:

```python
table = flat.reshape(3, 4).T       # shape (4, 3), no error
sensor_c = table[:, 2]             # [ 8  9 10 11]  WRONG
last_day = sensor_c[3]             # 11
```

The shape is right, nothing crashes, and it even prints `11`, which is the correct last-day value by coincidence. The column is still wrong:

| Method | Table rows | `table[:, 2]` |
| --- | --- | --- |
| `reshape(4, 3)` (correct) | `[0 1 2]`, `[3 4 5]`, `[6 7 8]`, `[9 10 11]` | `[2 5 8 11]` |
| `reshape(3, 4).T` (wrong) | `[0 4 8]`, `[1 5 9]`, `[2 6 10]`, `[3 7 11]` | `[8 9 10 11]` |

`reshape` regroups the values in their existing row-by-row order. `.T` turns rows into columns. They answer different questions, even when the output shapes match.

**The belief "no shape error means the axes are right" is false.**

#### Steps 6–7: guard it at the function boundaries

A **function boundary** is where data enters a function and where the result leaves it. Check both. Save this as `drill_sensor.py`:

```python
import numpy as np

def sensor_c_readings(flat: np.ndarray) -> np.ndarray:
    """flat: 4 days x 3 sensors, day by day. Return sensor C, shape (4,)."""
    # Entry: the caller could pass bad input, so raise an exception.
    if flat.shape != (12,):
        raise ValueError(f"flat must have shape (12,), got {flat.shape}")

    table = flat.reshape(4, 3)     # (days, sensors)
    assert table.shape == (4, 3), f"table: got {table.shape}"
    sensor_c = table[:, 2]         # every day, third sensor

    # Exit: this checks our own work, so assert.
    assert sensor_c.shape == (4,), f"sensor_c: got {sensor_c.shape}"
    return sensor_c

if __name__ == "__main__":
    column = sensor_c_readings(np.arange(12))
    assert column[0] == 2, f"day 0 should be 2, got {column[0]}"
    print(column)
```

Run `python drill_sensor.py`. It prints `[ 2 5 8 11]`.

The shape asserts alone would accept the `.T` patch. The value check `column[0] == 2` rejects it, because that version gives 8.

### Faded Example

This code should return students 1 and 3 as a 2-row table. It fails on its last line with `too many indices for array: array is 1-dimensional, but 2 were indexed`.

```python
import numpy as np

def two_rows(flat: np.ndarray) -> np.ndarray:
    """flat: 5 students x 4 quizzes, stored student by student.
    Return students 1 and 3 as a (2, 4) table."""
    table = flat.reshape(5, 4)
    first = table[1]
    second = table[3]
    out = np.concatenate([first, second], axis=0)
    return out

report = two_rows(np.arange(20))
print(report[1, 0])
```

> [!question] Fill the missing steps  
> **(a)** Complete the last column.
>
| Line | Spec wants | Code makes |
| --- | --- | --- |
| `table` | `(5, 4)` | ___ |
| `first` | `(1, 4)` | ___ |
| `second` | `(1, 4)` | ___ |
| `out` | `(2, 4)` | ___ |
>
> **(b)** Which line is the first divergence, and which indexing rule explains it?
>
> **(c)** Keep the `concatenate` line. Rewrite the two lines above it:  
> `first = ___` and `second = ___`
>
> **(d)** Write the exit guard: `assert ___, ___`
>
> **(e)** Write one value check: `assert report[1, 0] == ___`

> [!check]- Answer & Why  
> **(a)** `(5, 4)`, `(4,)`, `(4,)`, `(8,)`.
>
> **(b)** `first = table[1]`. An integer index removes the axis. Joining two 1-D arrays along axis 0 makes one longer 1-D array, not two rows.
>
> **(c)** `first = table[1:2]` and `second = table[3:4]`. A slice keeps the row axis, so each piece is `(1, 4)` and they join into `(2, 4)`.
>
> **(d)** `assert out.shape == (2, 4), f"out: got {out.shape}"`
>
> **(e)** `12`. Row 3 of `np.arange(20).reshape(5, 4)` starts at $3 \times 4 + 0 = 12$.
>
> If you may change the join line too, `np.stack([first, second])` on the original 1-D pieces, or simply `table[[1, 3]]`, also gives `(2, 4)`. Each works for a reason you can state from the rules.

### Boundary Conditions & Failure Modes

#### A correct shape can carry the wrong meaning

```python
a = np.arange(9).reshape(3, 3)   # rows are days, columns are sensors
a[0]       # [0 1 2]  shape (3,)  one day, all sensors
a[:, 0]    # [0 3 6]  shape (3,)  one sensor, all days
```

No shape assert can tell these apart. Write down what each axis means, then check a value you worked out by hand. Prefer one away from the first and last corners, where wrong layouts often happen to agree.

#### Slices past the end raise nothing

With the `(4, 3)` array `a = np.arange(12).reshape(4, 3)`:

| Expression | Result |
| --- | --- |
| `a[10]` | `IndexError` |
| `a[2:10]` | shape `(2, 3)`, silently shorter |
| `a[10:]` | shape `(0, 3)`, silently empty |

An exit assert catches the last two.

#### Two index lists pair up

```python
a[[0, 1], [1, 2]]        # picks (0,1) and (1,2): [1 5], shape (2,)
a[[0, 1]][:, [1, 2]]     # rows first, then columns: shape (2, 2)
```

If you wanted a block and got a 1-D result, this is why.

#### Mask results depend on the data

For `a[a[:, 0] > limit]`, the shape is `(k, 3)`, where `k` is the number of matching rows. You may not know `k` in advance. Assert what you do know:

```python
assert out.ndim == 2 and out.shape[1] == 3, f"got {out.shape}"
```

#### Guards that do not guard

| Written | Problem | Correct form |
| --- | --- | --- |
| `assert (x.shape == (4,), "bad")` | A non-empty tuple counts as true, so it always passes | `assert x.shape == (4,), "bad"` |
| `assert x.shape == (12)` | `(12)` is the integer 12, so it always fails | `(12,)` |
| `assert` used to reject caller input | `python -O` skips every `assert` | `if ...: raise ValueError(...)` |

Also, never copy an expected shape from what the code printed. That locks the bug in. Take it from the spec.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start. Write your trace on paper, then code from a blank file.

> [!question] Unassisted problem  
> This function runs without any error.
>
> 
>
```python
import numpy as np


def evening_readings(flat: np.ndarray) -> np.ndarray:
    """flat: 6 days x 4 readings (the 4th is evening), day by day.
    Return the evening readings of the last 2 days, shape (2,)."""
    table = flat.reshape(-1, 6)
    last_days = table[-2:]
    evening = last_days[:, -1]
    return evening
```
>
> 1. For input `np.arange(24)`, trace every shape: spec wants versus code makes.
> 2. Name the first divergence. Explain why a final shape check misses it.
> 3. From a blank file, write `drill_evening.py` with the fixed function, a `ValueError` for bad input, shape asserts, and a `__main__` block that checks the values and the bad-input case.

> [!check]- Answer & Why
>
| Line | Spec wants | Code makes |
| --- | --- | --- |
| `table` | `(6, 4)` | `(4, 6)` |
| `last_days` | `(2, 4)` | `(2, 6)` |
| `evening` | `(2,)` | `(2,)` |
>
> The first divergence is the `reshape` line. `-1` infers the number of rows from the number you fixed, and 6 was placed in the column slot. The final shape is still `(2,)` because taking 2 rows and then 1 column gives 2 items whatever the row length is. The wrong values are `[17 23]`; the right ones are `[19 23]`.
>
> 
>
```python
import numpy as np


def evening_readings(flat: np.ndarray) -> np.ndarray:
    """flat: 6 days x 4 readings, day by day. Return shape (2,)."""
    if flat.shape != (24,):
        raise ValueError(f"flat must have shape (24,), got {flat.shape}")

    table = flat.reshape(-1, 4)    # (days, readings)
    assert table.shape == (6, 4), f"table: got {table.shape}"
    last_days = table[-2:]
    evening = last_days[:, -1]
    assert evening.shape == (2,), f"evening: got {evening.shape}"
    return evening


if __name__ == "__main__":
    result = evening_readings(np.arange(24))
    assert result[0] == 19 and result[1] == 23, f"got {result}"

    try:
        evening_readings(np.arange(20))
    except ValueError as err:
        print("rejected:", err)
    else:
        raise AssertionError("expected ValueError")

    print("all checks passed")
```
>
> The assert on `table` is the one that stops the original bug at its source.

> [!question] Transfer: three axes  
> The data is now 2 weeks × 3 days × 4 readings. You want the last reading of each day in the **second** week.
>
> 
>
```python
cube = np.arange(24).reshape(2, 3, 4)   # (weeks, days, readings)
week = cube[:, 1]
evening = week[:, -1]
print(evening[2])
```
>
> 1. Predict each shape and the exact kind of failure.
> 2. Fix it and add one guard.
> 3. A teammate adds `assert evening.shape == (2,)` to the broken code, and it passes. What did they do wrong?

> [!check]- Answer & Why
>
> 1. `cube` is `(2, 3, 4)`. `cube[:, 1]` keeps both weeks and picks day 1, giving `(2, 4)`. `week[:, -1]` gives `(2,)`. Then `evening[2]` raises `IndexError: index 2 is out of bounds for axis 0 with size 2`.
> 2. The integer was on the wrong axis. Weeks are axis 0:
>
>    
>
   ```python
   week = cube[1]              # (3, 4): second week
   assert week.shape == (3, 4), f"week: got {week.shape}"
   evening = week[:, -1]       # [15 19 23], shape (3,)
   ```
> 3. They took the expected shape from the code's behavior. The spec says 3 days, so the expected shape is `(3,)`. An assert copied from buggy output approves the bug.

### Retention Anchors

**Decision triggers**

- `IndexError` or `ValueError` on an array line: read the numbers in the message, then trace shapes upward.
- "1-dimensional, but 2 were indexed": look for an earlier integer index or an unexpected 1-D join.
- Code runs but values look wrong: check what each axis means and test a hand-computed value.

**Invariants (always true)**

- An integer index removes an axis. A slice keeps it.
- `reshape` never changes the number of items.
- `.T` and `reshape` are not interchangeable.
- A shape check tests lengths only, never meaning.

**The routine:** Want → Makes → First divergence → Confirm → Fix with a reason → Guard → Check a value.

**Common traps**

| Trap | Replace with |
| --- | --- |
| Fixing the line in the traceback first | Find the first divergence |
| Trying `.T` and `reshape` until it runs | State what each axis means, then choose |
| "No error, so it is correct" | Verify a known value |
