## Blank-File Gate: Small Programs from Memory

### Advance Organizer

**Goal.** Start with an empty `.py` file and no reference, and produce three working programs that use functions, branches, and loops.

**Refreshers:**

- **Functions (ch00.it05):** a function takes inputs, works with local names, and hands a result back with `return`.
- **Tracebacks and `assert` (ch00.it06):** `assert condition` does nothing when the condition is true and stops with `AssertionError` when it is false.
- **Mean and spread (ch00.it10):** the mean is sum divided by count, and the standard deviation here is the square root of the average squared deviation (dividing by the count).

**Words used in this unit:**

| Word | Plain meaning |
| --- | --- |
| Spec (specification) | A written description of what a program must do |
| Blank file | An empty file, with no starter code, notes, or examples open |
| Header | The `def name(inputs):` line of a function |
| Stub | A function with a header and a deliberately fake answer, such as `return 0` |
| Boundary value | An input right at the edge where the behavior changes |

**When to use this procedure:** you have a spec, and you can work out the right answer by hand for at least a few inputs.

Everything here is plain Python. Grids appear only as arithmetic on positions.

> [!question] Entry Prediction  
> This file is saved as `predict.py` and run with `python predict.py`. What appears on screen?
>
> 
>
```python
def double(x):
    print(x * 2)

assert double(4) == 8
print("check passed")
```

> [!check]- Answer & Why  
> First `8` appears, then a traceback ending in `AssertionError`. `check passed` never appears.
>
> `print` shows `8` to **you**, but the function has no `return`, so it hands `None` back to the **program**. The assert compares `None == 8`, which is false. Seeing the right number on screen does not mean the function returned it.

---

### Conceptual Why + Worked Example

#### Why a fixed order helps

A blank file asks you to decide everything at once: names, inputs, loop, branches, syntax. A fixed order lets you make one kind of decision at a time.

```mermaid
flowchart TD
    A["Read the spec: what goes in, what comes out"] --> B["Work one case by hand"]
    B --> C["Write headers and stubs"]
    C --> D["Write assert examples"]
    D --> E["Run and expect a failure"]
    E --> F["Write the real bodies"]
    F --> G["Run the file"]
    G --> H{"What happened?"}
    H -->|"Traceback"| I["Read from the bottom, fix one thing"]
    I --> G
    H -->|"All pass"| J["Add a case you have not tried"]
    J --> G
```

#### The spec

> Given a whole number `n` (0 or more), find the **sum** and the **mean** of the whole numbers from 1 to `n` that are divisible by 3 or by 5. If there are none, the mean is 0.0.

#### Step 1: Work one case by hand (`n = 10`)

| k | divisible by 3 or 5? | total | count |
| --- | --- | --- | --- |
| start |  | 0 | 0 |
| 1 | no | 0 | 0 |
| 2 | no | 0 | 0 |
| 3 | yes | 3 | 1 |
| 4 | no | 3 | 1 |
| 5 | yes | 8 | 2 |
| 6 | yes | 14 | 3 |
| 7 | no | 14 | 3 |
| 8 | no | 14 | 3 |
| 9 | yes | 23 | 4 |
| 10 | yes | 33 | 5 |

The sum is 33 and the mean is $33 / 5 = 6.6$. The table already shows what the code needs: a loop over `k`, a yes/no test, and two accumulators.

#### Step 2: Turn the spec into headers

For each thing the spec asks for, decide three items: **a name** (what it answers), **parameters** (what it must be told), and **the return value** (what it hands back).

| Phrase in the spec | Header | Returns |
| --- | --- | --- |
| "divisible by 3 or by 5" | `def is_selected(k):` | `True` or `False` |
| "the **sum** of" | `def sum_selected(n):` | a whole number |
| "the **mean**" | `def mean_selected(n):` | a decimal (float) |

The yes/no test gets its own function because both the sum and the mean need it. One rule written in one place can only be wrong in one place.

#### Step 3: Write stubs and examples, then run

Save this as `selected.py`:

```python
def is_selected(k):
    return False

def sum_selected(n):
    return 0

def mean_selected(n):
    return 0.0

assert is_selected(3)          # divisible by 3 only
assert is_selected(5)          # divisible by 5 only
assert is_selected(15)         # divisible by both
assert not is_selected(7)      # divisible by neither
assert sum_selected(10) == 33  # from the hand table
assert sum_selected(2) == 0    # nothing selected
assert abs(mean_selected(10) - 6.6) < 1e-9
assert mean_selected(0) == 0.0  # smallest allowed n
print("all checks passed")
```

Run `python selected.py`. It **should** fail at `assert is_selected(3)`. This shows that your checks are running and are able to catch a wrong answer.

- **Expected values come from your hand work**, never from what your code printed. Otherwise the code is grading itself.
- **The asserts sit below the functions** because Python runs a file from top to bottom. A call placed above its `def` raises `NameError`.
- **The mean uses a tolerance** (`abs` gives the size of the difference, ignoring its sign) because floats are approximations.

#### Step 4: Write the real bodies

Replace the three stubs, keeping the asserts underneath:

```python
def is_selected(k):
    return k % 3 == 0 or k % 5 == 0      # remainder 0 means "divides evenly"

def sum_selected(n):
    total = 0                            # set up BEFORE the loop, or it resets
    for k in range(1, n + 1):            # stop value is excluded, so use n + 1
        if is_selected(k):
            total = total + k
    return total                         # AFTER the loop, so every k is seen

def mean_selected(n):
    count = 0
    for k in range(1, n + 1):
        if is_selected(k):
            count = count + 1
    if count == 0:                       # guard: dividing by 0 is an error
        return 0.0
    return sum_selected(n) / count
```

Run the file again. It prints `all checks passed`.

#### Misconception: "I can read it, so I can write it"

When you read, the page supplies the colons, the indentation, and the order of lines. When you write, **you** must supply them. Reading tests recognition; a blank file tests recall.

Test this now. Close the code above, open a new file `again.py`, and rebuild all three functions and their checks. Compare only after you have run it.

> [!question] Slip Diagnosis  
> For each slip in the program above, predict: does any assert run, and what goes wrong?
>
> 1. The colon is missing after `def sum_selected(n)`.
> 2. You write `range(1, n)`.
> 3. `return total` is indented so that it sits inside the `for` block, level with the `if`.

> [!check]- Answer & Why
>
> 1. **No assert runs.** Python reads the whole file for grammar first, so it reports `SyntaxError` before executing any line.
> 2. Asserts run, and `assert sum_selected(10) == 33` fails: the function gives 23 because `k = 10` is never visited. The grammar is fine; the meaning is wrong.
> 3. The function returns during the first pass (`k = 1`), giving 0. The same assert fails. Indentation decides **when** a line runs.

---

### Faded Example

**Spec:** start from a whole number `n` (1 or more). If it is even, halve it. If it is odd, triple it and add 1. Return how many moves it takes to reach 1.

> [!question] Fill the Eight Blanks  
> First trace `n = 6` on paper. Then type the whole program into `steps.py` from the outline, filling each `____`.
>
> 
>
```python
def steps_to_one(____):                 # blank 1
    steps = 0
    while ____:                         # blank 2
        if ____:                        # blank 3
            n = ____                    # blank 4
        else:
            n = 3 * n + 1
        steps = ____                    # blank 5
    ____                                # blank 6


assert steps_to_one(1) == ____          # blank 7
assert steps_to_one(2) == 1
assert steps_to_one(6) == ____          # blank 8
print("all checks passed")
```

> [!check]- Answer & Why  
> Trace of 6: `6 → 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1`, which is 8 moves.
>
| Blank | Answer | Why |
| --- | --- | --- |
| 1 | `n` | The starting number is the only thing the function must be told |
| 2 | `n != 1` | Keep going while the goal is **not** reached |
| 3 | `n % 2 == 0` | Even means remainder 0 when divided by 2 |
| 4 | `n // 2` | `//` keeps a whole number |
| 5 | `steps + 1` | Count one move per pass |
| 6 | `return steps` | It goes after the loop, level with `while` |
| 7 | `0` | Already at 1, so the loop body never runs |
| 8 | `8` | From the hand trace |
>
> A `for` loop does not fit here because you do not know the number of passes in advance.
>
> If you wrote `n / 2`, these asserts **still pass**. But `/` turns `n` into a float, and floats cannot hold every very large whole number, so big inputs can give wrong results.

---

### Boundary Conditions & Failure Modes

#### Passing your examples is not proof

A tempting belief is "all my asserts pass, so the program is correct." An assert checks **one input**. It says nothing about the inputs you never wrote down.

> [!question] Shape Debugging  
> This function should give the row-major position in a grid. It prints `all checks passed`.
>
> 
>
```python
def position(row, col, n_rows, n_cols):
    return row * n_rows + col


assert position(0, 0, 3, 3) == 0
assert position(1, 2, 3, 3) == 5
assert position(2, 2, 3, 3) == 8
print("all checks passed")
```
>
> Here is a grid of shape (2, 4):
>
|  | col 0 | col 1 | col 2 | col 3 |
| --- | --- | --- | --- | --- |
| **row 0** | 0 | 1 | 2 | 3 |
| **row 1** | 4 | 5 | 6 | 7 |
>
> 1. What do all three examples have in common?
> 2. What does the function give for row 1, col 0 of the (2, 4) grid, and what should it give?
> 3. Write the fix and one assert that would have caught the bug.

> [!check]- Answer & Why
>
> 1. They all use a **square** grid, where `n_rows` equals `n_cols`, so using the wrong one changes nothing.
> 2. It gives `1 * 2 + 0 = 2`. The correct position is 4.
> 3. Use `return row * n_cols + col`, and add `assert position(1, 0, 2, 4) == 4`.
>
> Each full row you skip holds `n_cols` items. **Test grids with unequal sides**, so that swapped dimensions cannot hide.

#### Where else it breaks

| Situation | What happens | What to do |
| --- | --- | --- |
| Input outside the spec: `steps_to_one(0)` | 0 halves to 0 forever, so the loop never ends (press Ctrl+C to stop it) | State the allowed inputs; you can add `assert n >= 1` as the first line of the function |
| Column outside the grid: `col = 4` when `n_cols = 4` | The formula returns a number belonging to the next row, with no error | Check `0 <= col and col < n_cols` |
| Comparing floats with `==` | A correct calculation may fail the check | Compare with a tolerance |
| Running with `python -O file.py` | Python skips every `assert` | Run your checks without `-O` |
| No answer can be known in advance, such as a measured running time | There is no exact value to assert | Assert what must be true, such as the time being 0 or more |

Even many passing cases are not proof. For `steps_to_one`, computers have checked a huge range of starting numbers, yet no one has proved that **every** starting number reaches 1.

#### Choosing cases on purpose

Before you say "done", include:

1. At least one case for **each branch**.
2. **Both sides** of each boundary value.
3. The **smallest** allowed input (zero, empty loop, single item).
4. An **uneven** case (unequal grid sides, odd and even).

---

### Exit Check (Unassisted Problem & Transfer)

**Gate rules.** Close this unit. Use a new blank file for each program, with no notes, copying, or AI help. You may run your code and read your own tracebacks. For each program, write headers, then at least three asserts of your own, then bodies. Read the three specs, close the unit, and reopen it only to check. Copying a spec onto paper is allowed.

You pass when all three programs also pass the checks in the answer keys.

> [!question] Program 1: `parcel.py`  
> A courier charges by weight in whole grams:
>
> - up to and including 500 g costs 50
> - above that, up to and including 2000 g, costs 90
> - anything heavier costs 150
> - a weight of 0 or less is invalid, and the answer is -1
>
> Write `parcel_fee` for one parcel. Then write `total_fee`: given a count of parcels and a step in grams (positive), the parcels weigh 1 × step, 2 × step, up to count × step. Return the total fee. Keep parameters in the order the spec mentions them.

> [!check]- Answer & Why
>
> 
>
```python
def parcel_fee(grams):
    if grams <= 0:
        return -1
    elif grams <= 500:
        return 50
    elif grams <= 2000:
        return 90
    else:
        return 150


def total_fee(count, step):
    total = 0
    for i in range(1, count + 1):
        total = total + parcel_fee(i * step)
    return total


assert parcel_fee(0) == -1
assert parcel_fee(1) == 50
assert parcel_fee(500) == 50
assert parcel_fee(501) == 90
assert parcel_fee(2000) == 90
assert parcel_fee(2001) == 150
assert total_fee(0, 500) == 0
assert total_fee(3, 500) == 230
assert total_fee(5, 500) == 470
print("all checks passed")
```
>
> **Why:** branches are tried from the top, so reaching `grams <= 500` already means `grams > 0`. The words "up to and including" require `<=`. `total_fee` calls `parcel_fee`, so the price rules live in one place.

> [!question] Program 2: `reach.py`  
> Write `steps_to_reach`. You add 1, then 2, then 3, and so on. Given a target (a whole number, 0 or more), return how many numbers you must add before the total is **at least** the target.

> [!check]- Answer & Why
>
> 
>
```python
def steps_to_reach(target):
    total = 0
    k = 0
    while total < target:
        k = k + 1
        total = total + k
    return k


assert steps_to_reach(0) == 0
assert steps_to_reach(1) == 1
assert steps_to_reach(10) == 4
assert steps_to_reach(11) == 5
print("all checks passed")
```
>
> **Why:** the number of passes is unknown, so use `while`. The loop continues while the target is **not yet** reached, so the condition is `total < target`. Writing `<=` would add one extra number when the total hits the target exactly. Targets 10 and 11 check both sides of that edge.

> [!question] Program 3: `spread.py`  
> For the whole numbers from `first` through `last`, both included (`first` is not larger than `last`), write `mean_between` and `spread_between`. Spread means standard deviation, dividing by the count.

> [!check]- Answer & Why
>
> 
>
```python
import math


def mean_between(first, last):
    total = 0
    count = 0
    for k in range(first, last + 1):
        total = total + k
        count = count + 1
    return total / count


def spread_between(first, last):
    mean = mean_between(first, last)
    squared_total = 0
    count = 0
    for k in range(first, last + 1):
        deviation = k - mean
        squared_total = squared_total + deviation * deviation
        count = count + 1
    return math.sqrt(squared_total / count)


assert abs(mean_between(1, 5) - 3.0) < 1e-9
assert abs(mean_between(-2, 2) - 0.0) < 1e-9
assert abs(spread_between(7, 7) - 0.0) < 1e-9
assert abs(spread_between(1, 2) - 0.5) < 1e-9
assert abs(spread_between(1, 5) - math.sqrt(2)) < 1e-9
assert abs(spread_between(11, 15) - math.sqrt(2)) < 1e-9
print("all checks passed")
```
>
> **Why:** the mean must be known before any deviation can be measured, so there are two passes. The mean is computed **once, before** the loop; computing it inside the loop would repeat the whole first pass for every number and make the work grow quadratically. The last check works because shifting every value by 10 does not change how spread out they are.

> [!question] Transfer: Run the Grid Formula Backwards  
> In `unflatten.py`, write `row_of` and `col_of`: given a row-major position and the number of columns, return the row and the column. Then:
>
> 1. Write a loop that checks **every** position of a grid of shape (3, 5) by converting to row and column and back again.
> 2. Decide whether that loop alone proves your functions are row-major.

> [!check]- Answer & Why
>
> 
>
```python
def position(row, col, n_cols):
    return row * n_cols + col


def row_of(pos, n_cols):
    return pos // n_cols


def col_of(pos, n_cols):
    return pos % n_cols


assert row_of(7, 5) == 1    # hand-computed anchors
assert col_of(7, 5) == 2
assert row_of(5, 5) == 1
assert col_of(5, 5) == 0

n_rows = 3
n_cols = 5
for pos in range(n_rows * n_cols):
    row = row_of(pos, n_cols)
    col = col_of(pos, n_cols)
    assert 0 <= row and row < n_rows
    assert 0 <= col and col < n_cols
    assert position(row, col, n_cols) == pos
print("all checks passed")
```
>
> **Why `//` and `%`:** `pos // n_cols` counts the full rows before the position, and `pos % n_cols` is what is left over within the current row.
>
> **The loop alone is not enough.** A matching set of column-by-column functions (`row = pos % n_rows`, `col = pos // n_rows`, `position = col * n_rows + row`) stays in range and converts back perfectly. A round trip shows only that your functions agree **with each other**. The hand-computed anchors show they agree with the spec.

**If you did not pass:** write down the exact slip in one line, study only that part, and retry tomorrow from a blank file. Retyping right after reading the key mostly tests what you just saw.

---

### Retention Anchors

**Decision triggers**

| When you notice | Reach for |
| --- | --- |
| "Given..." in a spec | A parameter |
| "Find..." or "return..." | A `return` value |
| A known range or count | `for` with `range` |
| "Until..." or "how many steps before..." | `while` |
| "If..., otherwise..." | `if` / `elif` / `else` |
| A rule needed in two places | Its own function |

**Invariants (keep these true every time)**

- Expected values come from the spec and hand work.
- An accumulator is set before its loop and returned after it.
- Every `while` loop moves toward stopping for every allowed input.
- Passing checks means "no failure found in these cases."

**Error traps**

- `print` where `return` is needed.
- Missing colon, or `=` where `==` is needed.
- Forgetting that `range` excludes its stop value.
- `return` indented inside the loop.
- Testing only square grids, or only middle values.

**Retrieval task for two days from now:** from a blank file, write `steps_to_reach` and `spread_between` again, choosing your own checks.
