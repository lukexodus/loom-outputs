## Writing Python Functions from a Blank File

### Advance Organizer

**Goal.** Starting from an empty file, write a function that scores how wrong a set of guesses is, prove it on examples you worked out by hand, and trace every variable while it runs.

**Prerequisite refreshers**

- **Reading simple Python code:** `x = 3` stores 3 under the name `x`, and lines run from top to bottom unless something such as a loop changes the order.
- **Running a script or notebook cell:** you run a saved file (for example, `python sse.py` in a terminal) or one notebook cell, and any printed text appears below or beside it.

**When this procedure applies.** Use it when you need **one result built from every item in a list**, such as a total, a count, or a largest value.

**Words used in this unit**

| Term | Meaning | Example |
| --- | --- | --- |
| list | Items kept in order | `[5, 2, 9]` |
| index | An item's position, **counting from 0** | in `a = [5, 2, 9]`, `a[0]` is `5` |
| `len(a)` | How many items `a` holds | `3` |
| `range(3)` | The positions `0, 1, 2`, in order | used to drive a loop |
| function | A named block of lines that Python stores and runs only when asked | starts with `def` |
| call | Asking a function to run | `total_of([2, 5, 1])` |
| `None` | Python's word for "no value here" |  |

This unit adds three ideas: **arguments and return values**, **loops with an accumulator**, and **self-tests using `assert`**.

> [!question] Entry Prediction  
> Write down **every line** this prints before opening the answer.
>
> 
>
```python
def total_of(numbers):
    total = 0
    for n in numbers:
        total = total + n
    print(total)

result = total_of([2, 5, 1])
print(result)
```

> [!check]- Answer & Why
>
> 
>
```text
8
None
```
>
> Inside the function, `total` goes 0 → 2 → 7 → 8, and `print(total)` **shows** 8 on the screen. The function never **hands anything back**, so `result` receives `None`.
>
> If you predicted `8` twice, you treated `print` and `return` as the same job. The next section separates them.

---

### Conceptual Why + Worked Example

#### Start with the numbers, not the code

A program made three guesses (**predictions**). The true values (**targets**) are known. The **error** at one position is prediction minus target. The **squared error** is the error multiplied by itself.

| Position | Prediction | Target | Error | Squared error |
| --- | --- | --- | --- | --- |
| 0 | 5 | 3 | 2 | 4 |
| 1 | 2 | 4 | -2 | 4 |
| 2 | 9 | 9 | 0 | 0 |
| **Total** |  |  | **0** | **8** |

**Why square?** The plain errors add to 0, which looks perfect even though two guesses were wrong. A negative number times itself is positive, so squared errors cannot cancel each other. The total, **8**, is the **sum of squared errors**.

#### Arguments go in, a return value comes back

```python
def difference(first, second):
    return first - second

a = difference(10, 3)   # a holds 7
b = difference(3, 10)   # b holds -7
```

- `first` and `second` are **parameters**: empty name slots written on the `def` line.
- `10` and `3` are **arguments**: the actual values supplied in a call.
- Python fills the slots **by position**, so swapping the arguments can change the result.
- `return` ends the function immediately and hands one value back to the line that called it.

|  | `print(x)` | `return x` |
| --- | --- | --- |
| Who receives `x`? | A person reading the screen | The code that called the function |
| Can it be stored or checked? | No | Yes |
| Does the function stop? | No | Yes, at once |

```mermaid
flowchart TD
    A["Calling line: result = sum_squared_errors([5, 2, 9], [3, 4, 9])"] -->|"arguments fill parameters by position"| B["predictions = [5, 2, 9] and targets = [3, 4, 9]"]
    B --> C["total = 0"]
    C --> D{"Another position left?"}
    D -->|"yes"| E["find error, square it, add it to total"]
    E --> D
    D -->|"no"| F["return total"]
    F -->|"8 travels back"| G["result holds 8"]
    E -.->|"a print here only shows text"| S["Screen"]
```

#### Loops with an accumulator

A **loop** repeats indented lines. An **accumulator** is a variable created **before** the loop and updated **during** it, so it carries the progress from one pass to the next.

The line `total = total + squared` means: take the old total, add `squared`, and store the answer back under `total`. It is an instruction to update, not an equation to solve.

#### The blank-file procedure

| Step | Action | Why it works |
| --- | --- | --- |
| 1 | Work one small example by hand | You cannot check code without knowing the right answer |
| 2 | Write the `def` line | Names what must be supplied |
| 3 | Create the accumulator | Its start must be correct when there are zero items (a total of nothing is 0) |
| 4 | Write the loop for **one** position | The loop repeats that work for the others |
| 5 | `return` **after** the loop | All positions must be processed first |
| 6 | Write `assert` lines and run | Python checks your hand answers for you |

An **assert** is a line that states something that should be true. If it is true, nothing happens. If it is false, the program stops with `AssertionError`.

#### Complete worked example (`sse.py`)

```python
def sum_squared_errors(predictions, targets):   # step 2: two things must be supplied
    total = 0                                   # step 3: nothing added yet
    for i in range(len(predictions)):           # step 4: i is 0, then 1, then 2
        error = predictions[i] - targets[i]     # same position in both lists
        squared = error * error                 # stops signs from cancelling
        total = total + squared                 # carry progress forward
    return total                                # step 5: lined up with "for", so after the loop

# step 6: expected values come from hand work, not from running the function
assert sum_squared_errors([5, 2, 9], [3, 4, 9]) == 8   # the table above
assert sum_squared_errors([3, 4], [3, 4]) == 0         # perfect guesses
assert sum_squared_errors([], []) == 0                 # no guesses at all
print("all asserts passed")
```

`=` stores a value. `==` asks whether two values are equal. Indentation (4 spaces per level) tells Python which lines belong to the function and which to the loop.

#### Full variable trace

| Moment | `i` | `predictions[i]` | `targets[i]` | `error` | `squared` | `total` |
| --- | --- | --- | --- | --- | --- | --- |
| Before loop | none | none | none | none | none | 0 |
| End of pass 1 | 0 | 5 | 3 | 2 | 4 | 4 |
| End of pass 2 | 1 | 2 | 4 | -2 | 4 | 8 |
| End of pass 3 | 2 | 9 | 9 | 0 | 0 | 8 |
| `return total` |  |  |  |  |  | hands back 8 |

**The rule that stays true:** after each pass, `total` equals the sum of squared errors for all positions visited so far. To see this yourself, temporarily add `print(i, error, squared, total)` as the last line inside the loop.

> [!warning] Misconception: "If I can follow a function, I can write it"  
> Following means checking lines someone else chose. Writing means choosing the starting value, loop, update and return yourself. Agreeing with every row of the trace does not show you can do that. The test is an empty file with the example closed.

---

### Faded Example

Write `count_misses`, which returns **how many positions** have a prediction different from its target. The symbol `!=` means "is not equal to", and an `if` line runs its indented line only when its condition is true.

> [!question] Fill all seven blanks
>
> 
>
```python
def count_misses(predictions, targets):
    misses = ____                             # blank 1
    for i in range(____):                     # blank 2
        if predictions[i] ____ targets[i]:    # blank 3
            misses = ____                     # blank 4
    ____ misses                               # blank 5

assert count_misses([1, 0, 1], [1, 1, 1]) == 1
assert count_misses([7, 2, 5], [7, 3, 6]) == ____   # blank 6
assert count_misses([], []) == ____                 # blank 7
```
>
> Then trace `misses` after each pass for the call used with blank 6.

> [!check]- Answer & Why
>
> 1. `0`: before looking at anything, no misses have been seen.
> 2. `len(predictions)`: this visits every position. Writing `3` would work only for lists of that length.
> 3. `!=`: a miss is a difference.
> 4. `misses + 1`: counting adds 1 per miss, not the size of the error.
> 5. `return`: the asserts need the value handed back.
> 6. `2`: positions 1 and 2 differ.
> 7. `0`: the loop runs zero times, so the starting value is returned.
>
> Trace: start 0; position 0 matches → 0; position 1 differs → 1; position 2 differs → 2.

---

### Boundary Conditions & Failure Modes

#### Passing asserts covers only the cases tested

> [!question] Which bug survives?  
> Suppose your only tests are:
>
> 
>
```python
assert sum_squared_errors([1], [0]) == 1
assert sum_squared_errors([3, 4], [3, 4]) == 0
```
>
> Would they catch a function that forgot to square, using `total = total + error`?

> [!check]- Answer & Why  
> **No.** The only errors tested are 1 and 0, and each of these equals itself when squared. Both asserts pass on broken code.
>
> Adding `assert sum_squared_errors([5, 2, 9], [3, 4, 9]) == 8` catches it, because the broken version returns 0.

Good tests use values that make likely bugs give **different** answers.

| Bug | Can hide when | Exposed by |
| --- | --- | --- |
| No squaring | Every error is 0 or 1 | An error such as 3 or -2 |
| `return` indented inside the loop | Each list has one item | Two or more nonzero errors |
| `total = squared` (overwrites) | Each list has one item | A nonzero error before the last position |
| `total = 0` inside the loop (resets) | Each list has one item | A nonzero error before the last position |

**Check your checker:** plant one of these bugs on purpose, run the file, confirm an assert fails, then undo the bug.

#### Lists of different lengths

> [!question] Predict both calls
>
> 
>
```python
sum_squared_errors([1, 2, 3], [1, 2])
sum_squared_errors([1, 2], [1, 2, 100])
```

> [!check]- Answer & Why  
> The first stops with `IndexError: list index out of range`, because `targets[2]` does not exist.
>
> The second **returns 0 with no warning**. The loop length comes from `predictions`, so `100` is never read. This silent case is the more dangerous one.

To reject both cases, make this the first line inside the function:

```python
    assert len(predictions) == len(targets), "lists must be the same length"
```

Python can be run with a setting (`python -O`) that skips all asserts. Use them for self-tests and learning checks, not as the only protection in software other people rely on.

#### Other traps

- **Parentheses around an assert and its message:** `assert (x == 8, "wrong")` always passes, because Python sees one non-empty pair of items, which counts as true. Write `assert x == 8, "wrong"`.
- **Stale notebook definitions:** editing a function does nothing until you run its cell again. For a clean check, restart the kernel (the Python process behind the notebook) and run all cells.
- **A limit of this measure:** `target - prediction` gives the same squared result as `prediction - target`. No assert on the total can tell them apart.
- **Decimals:** keep your tests to whole numbers for now. Exact `==` checks on decimal results can surprise you, and a later unit handles them.

---

### Exit Check (Unassisted Problem & Transfer)

Close everything above. Use an empty file.

> [!question] 1. Write it from blank  
> Write `sum_squared_errors(predictions, targets)` and at least four asserts using your own numbers. Include one that catches missing squaring and one that catches an early `return`. Run the file. Then plant each of those two bugs and confirm that a test fails.

> [!check]- Answer & Why
>
> 
>
```python
def sum_squared_errors(predictions, targets):
    assert len(predictions) == len(targets), "lists must be the same length"
    total = 0
    for i in range(len(predictions)):
        error = predictions[i] - targets[i]
        total = total + error * error
    return total

assert sum_squared_errors([6, 1, 3], [2, 4, 3]) == 25
assert sum_squared_errors([10], [7]) == 9
assert sum_squared_errors([2, 2], [2, 2]) == 0
assert sum_squared_errors([], []) == 0
```
>
> The first test does the heavy lifting: errors 4, -3, 0 give 25. Without squaring the result is 1, and with an early `return` it is 16.
>
> Your names and layout may differ. **Pass criteria:** written without looking, returns rather than prints, all asserts pass, and both planted bugs make a test fail.

> [!question] 2. Trace it  
> For predictions `[1, 7, 4]` and targets `[4, 5, 4]`, give `i`, `error` and `total` after each pass, and the returned value.

> [!check]- Answer & Why
>
| Pass | `i` | `error` | `total` |
| --- | --- | --- | --- |
| 1 | 0 | -3 | 9 |
| 2 | 1 | 2 | 13 |
| 3 | 2 | 0 | 13 |
>
> It returns **13**. The last pass leaves `total` unchanged because a correct guess adds nothing.

> [!question] 3. Debug it  
> A classmate's function computes `total` correctly but ends with `print(total)`. The screen shows `8`, yet `assert sum_squared_errors([5, 2, 9], [3, 4, 9]) == 8` fails. Why?

> [!check]- Answer & Why  
> With no `return`, the call hands back `None`, and `None == 8` is false. The `8` on screen went to the reader, not to the assert. Replace the final line with `return total`.

> [!question] 4. Transfer: a new kind of accumulator  
> Write `largest_squared_error(predictions, targets)`, returning the biggest squared error, or 0 for empty lists. Add asserts. Then explain: would starting at 0 also work for finding the largest **plain** error?

> [!check]- Answer & Why
>
> 
>
```python
def largest_squared_error(predictions, targets):
    assert len(predictions) == len(targets), "lists must be the same length"
    largest = 0
    for i in range(len(predictions)):
        error = predictions[i] - targets[i]
        squared = error * error
        if squared > largest:
            largest = squared
    return largest

assert largest_squared_error([1, 10, 2], [1, 4, 1]) == 36
assert largest_squared_error([0, 5], [3, 5]) == 9
assert largest_squared_error([], []) == 0
```
>
> The accumulator now remembers the **best so far** instead of a running total. The first test puts the largest value in the middle, so returning only the first or last value fails.
>
> Starting at 0 is safe here because squared errors are never negative. It is **not** safe for plain errors: if they were -3 and -1, the function would return 0, which is not among them.

---

### Retention Anchors

**Decision triggers**

- One result from a whole list → accumulator and loop.
- Other code needs the result → `return`.
- A person needs to watch values → `print`.
- A claim about behavior → `assert` with a hand-computed answer.

**Invariants**

- The accumulator starts **before** the loop.
- After each pass, it describes all positions visited so far.
- The final `return` sits **after** the loop.
- Passing asserts means those cases passed, not that every case will.

**Error traps**

| Symptom | First thing to check |
| --- | --- |
| Result is `None` | Missing `return` |
| Only the first item counted | `return` indented inside the loop |
| Only the last item counted | Accumulator reset or overwritten inside the loop |
| `IndexError` | List lengths |
| Edits have no effect in a notebook | Function cell not run again |

**Rebuild from memory:** hand example → `def` → starting value → loop over one position → `return` → asserts.
