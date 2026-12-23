## Exceptions as Contracts

### Advance Organizer

**Where you are.** Type hints say what *kind* of object a function takes and returns. This unit covers what hints cannot say: which *values* are acceptable, and what happens when one is not.

**What you already have.** A static checker reads `line: str` and catches a caller who passes a number. From tracebacks and `assert`, you know how to read a failure from the bottom up.

**The problem.** `""`, `"/home fast"` and `"/home -5"` are all valid `str` values, but none is a valid record of "this page took this many milliseconds". In a log summarizer, one bad line can crash the run or silently corrupt a total.

**Three ideas, in plain words:**

- An **exception** is an object that signals "I cannot finish this normally".
- A **contract** is a function's promise: what it accepts, what it returns, and how it refuses.
- The **boundary** is the place where data from outside your program (files, typed input, network text) first enters your code.

Array libraries have not been introduced yet, so the shape-debugging practice here uses plain lists.

> [!question] Entry Prediction  
> Write down the exact lines this prints, in order. The second argument contains the letter `O`, not a zero.
>
> 
>
```python
def read_ms(text: str) -> int:
    try:
        value = int(text)
    except ValueError:
        print("B")
        return -1
    else:
        print("C")
        return value
    finally:
        print("D")

print(read_ms("40"))
print(read_ms("4O"))
```

> [!check]- Answer & Why  
> The output is `C`, `D`, `40`, then `B`, `D`, `-1`.
>
> `finally` runs on **both** calls. It runs after the function has decided what to return, but before the caller receives it, so `D` appears before the number.
>
> This code also has a design flaw: `-1` is a made-up answer. A caller can add it to a total without noticing. The rest of the unit replaces it with an honest refusal.

### Concrete-to-Abstract Model

#### 1. A parser with no contract

A **parser** is a function that turns text into structured values. Here is a trusting one:

```python
def parse_latency_naive(line: str) -> tuple[str, int]:
    parts = line.split()
    return parts[0], int(parts[1])
```

| Input | What happens | Problem |
| --- | --- | --- |
| `"/home 120"` | returns `("/home", 120)` | none |
| `"/home"` | `IndexError: list index out of range` | message does not mention the input |
| `"/home fast"` | `ValueError` from `int` | message does not say which field |
| `"/home -5"` | returns `("/home", -5)` | **silently wrong** |
| `"/home 120 99"` | returns `("/home", 120)` | **silently drops data** |

A type checker accepts this function. All five inputs are strings.

#### 2. `raise`: refuse out loud

You can create and signal an exception yourself:

```python
raise ValueError("ms must be >= 0, got -5")
```

- `raise` stops the current function at that line. Nothing is returned.
- `ValueError` is a **built-in** exception type, meaning Python provides it without any import.
- The string is the message that appears on the last line of the traceback.

Pick the type that describes the failure:

| Type | Meaning | Example |
| --- | --- | --- |
| `TypeError` | wrong kind of object | `len(5)` |
| `ValueError` | right kind, unacceptable value | `int("fast")` |
| `KeyError` | key is not in the mapping | `{}["a"]` |
| `FileNotFoundError` | file to be opened is not there | `open("nope.txt")` |

#### 3. The same parser with a contract

**Contract:** given `"PATH MS"`, where `MS` is a whole number of at least 0, return `(path, ms)`. Otherwise raise `ValueError` saying what was wrong.

```python
def parse_latency(line: str) -> tuple[str, int]:
    parts = line.split()
    if len(parts) != 2:
        raise ValueError(f"expected 'PATH MS', got {line!r}")
    path, ms_text = parts
    try:
        ms = int(ms_text)
    except ValueError as err:
        raise ValueError(f"ms must be a whole number, got {ms_text!r}") from err
    if ms < 0:
        raise ValueError(f"ms must be >= 0, got {ms}")
    return path, ms
```

New pieces of syntax:

- `{line!r}` inside an f-string shows the value with quotes, so an empty string appears as `''`.
- `except ValueError as err` catches that type and binds the exception object to the name `err`.
- `raise ... from err` raises your clearer error and keeps the original attached as its cause.

The checks run in order: **shape** (two fields), then **type** (converts to `int`), then **range** (not negative). Each check relies on the one before it.

If nothing catches the error for `"/home fast"`, the traceback has two blocks (abridged):

```text
ValueError: invalid literal for int() with base 10: 'fast'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  ...
ValueError: ms must be a whole number, got 'fast'
```

Read from the bottom as before. Your message is the last line, and the original cause sits above it.

**`raise` or `assert`?** Use `raise` to reject bad data from outside. Use `assert` to check your own expectations about your code. Running `python -O file.py` (the "optimize" switch) removes every `assert`, so it cannot guard a boundary.

#### 4. The path through `try`

A `try` statement has up to four blocks:

| Block | Runs when |
| --- | --- |
| `try` | always entered first |
| `except SomeType` | a matching exception was raised in `try` |
| `else` | `try` reached its end with no exception |
| `finally` | on the way out, whatever happened |

```mermaid
flowchart TD
    A["run the try block"] --> B{"exception raised?"}
    B -- "no" --> C["run else"]
    B -- "yes" --> D{"an except clause matches?"}
    D -- "yes" --> E["run that except block"]
    D -- "no" --> F["exception stays pending"]
    C --> G["run finally"]
    E --> G
    F --> G
    G --> H{"exception pending?"}
    H -- "no" --> I["continue after the try statement"]
    H -- "yes" --> J["pass it to the caller"]
```

Details the diagram leaves out:

- The rest of the `try` block is **skipped** at the line that raises. Execution never jumps back.
- With several `except` clauses, only the first matching one runs.
- A `return`, `break` or `continue` inside `try` skips `else`. `finally` still runs.
- If `except` or `else` raises, `finally` runs and then that exception goes to the caller.

An exception that leaves a function travels to the caller, then to the caller's caller, through the call frames. This is called **propagation**. If no frame catches it, the program stops and prints a traceback.

#### 5. The invariant

```mermaid
flowchart LR
    O["outside data"] -->|"untrusted str"| P["parse_latency checks it"]
    P -->|"valid str and int"| C["core code adds and sorts"]
    P -.->|"ValueError"| H["caller decides: skip, report or stop"]
```

> **Invariant:** a function either returns a result that satisfies its contract, or raises. It never returns a made-up result.

Because bad data is stopped at the boundary, the core code does not need to re-check it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: skip bad lines, but keep the evidence

Save this as `latency.py`, placing `parse_latency` from above at the top. Run it with `python latency.py`.

```python
def total_ms(lines: list[str]) -> tuple[dict[str, int], list[str]]:
    totals: dict[str, int] = {}
    rejected: list[str] = []
    for number, line in enumerate(lines, start=1):
        try:
            path, ms = parse_latency(line)
        except ValueError as err:
            rejected.append(f"line {number}: {err}")
        else:
            totals[path] = totals.get(path, 0) + ms
    return totals, rejected

sample = ["/home 120", "/cart fast", "/home 30", "/cart -1", ""]
totals, rejected = total_ms(sample)
assert totals == {"/home": 150}
assert len(rejected) == 3
assert rejected[0] == "line 2: ms must be a whole number, got 'fast'"

try:
    parse_latency("/home -5")
except ValueError as err:
    assert "-5" in str(err)
else:
    raise AssertionError("a negative ms was accepted")

print("all checks passed")
```

**Why each decision was made:**

1. **The `try` holds one call.** Only parsing is expected to fail. A bug in the adding line should not be caught.
2. **It catches only `ValueError`.** That is the refusal named in the contract.
3. **It catches here, inside the loop.** This is the first place that knows the policy: skip the line and carry on.
4. **The addition is in `else`.** It runs only when `path` and `ms` were actually produced.
5. **The message is kept.** A skipped line with no record is lost data.
6. **The last check uses `else`.** If no error is raised, the check itself must fail.

Trace of line 2:

| Step | What happens | `rejected` length |
| --- | --- | --- |
| call `parse_latency("/cart fast")` | two fields, shape passes | 0 |
| `int("fast")` | raises, inner `except` matches | 0 |
| inner `raise ... from err` | leaves `parse_latency` | 0 |
| loop's `except` | matches, records the message | 1 |
| `else` | skipped | 1 |
| next iteration | line 3 is processed | 1 |

#### Faded step: parse a grid shape

> [!question] Fill the four blanks  
> `"3x4"` must become `(3, 4)`. Sizes below 1 are invalid.
>
> 
>
```python
def parse_shape(text: str) -> tuple[int, int]:
    parts = text.split("x")
    if len(parts) != 2:
        ________(f"expected 'ROWSxCOLS', got {text!r}")      # blank 1
    try:
        n_rows, n_cols = int(parts[0]), int(parts[1])
    except ________ as err:                                  # blank 2
        raise ValueError(f"sizes must be whole numbers, got {text!r}") ____ err   # blank 3
    if ________________:                                     # blank 4
        raise ValueError(f"sizes must be at least 1, got {text!r}")
    return n_rows, n_cols
```

> [!check]- Answer & Why
>
> 1. `raise ValueError`, because the text is a `str` but its value is unacceptable.
> 2. `ValueError`, which is what `int` raises for text such as `"a"`.
> 3. `from`, which keeps the original cause in the traceback.
> 4. `n_rows < 1 or n_cols < 1`. Either bad size is enough to reject, so use `or`.
>
> Note that `int` is lenient: it accepts `" 3 "`, `"+3"` and `"1_000"`. If your contract forbids these, you must check for them yourself.

#### Shape debugging: the silent wrong cell

Twelve values are stored row by row as a grid of shape $(3, 4)$. The position of a cell is $\text{row} \times n_{cols} + \text{col}$.

```python
values = list(range(10, 22))   # 10, 11, ..., 21
n_cols = 4
```

> [!question] Predict, then repair
>
> 1. What does `values[row * n_cols + col]` give for `(0, 5)`, `(-1, 0)` and `(3, 0)`? None of these cells exists.
> 2. Write `get_cell(values, n_rows, n_cols, row, col)` with type hints so that all three raise `ValueError`. Also reject a list whose length does not fit the shape.

> [!check]- Answer & Why  
> `(0, 5)` gives position 5 and returns `15`, which belongs to cell `(1, 1)`. `(-1, 0)` gives position -4 and returns `18`, because negative indexes count from the end. Only `(3, 0)` fails, with `IndexError`.
>
> 
>
```python
def get_cell(
    values: list[int], n_rows: int, n_cols: int, row: int, col: int
) -> int:
    if len(values) != n_rows * n_cols:
        raise ValueError(
            f"shape ({n_rows}, {n_cols}) does not fit {len(values)} values"
        )
    if row < 0 or row >= n_rows or col < 0 or col >= n_cols:
        raise ValueError(
            f"cell ({row}, {col}) is outside shape ({n_rows}, {n_cols})"
        )
    return values[row * n_cols + col]
```
>
> Check `row` and `col` **separately**. Checking only the final position would still accept `(0, 5)`. `IndexError` would also be a reasonable type; `ValueError` is used here to give one uniform refusal.

#### Misconception 1: "`except Exception: pass` makes code robust"

`except Exception` matches almost every ordinary error, including your own bugs. `pass` means "do nothing". Put this under `parse_latency` and run it:

```python
totals: dict[str, int] = {}
for line in ["/home 120", "/home 30"]:
    try:
        path, ms = parse_latency(line)
        totals[path] = totals.get(path, 0) + mss   # typo: mss
    except Exception:
        pass
print(totals)
```

It prints `{}`. Both lines are valid, yet all the data vanished and no error appeared. The typo raises `NameError` on every iteration, and the handler hides it.

Remove the `try` and `except`, and the traceback names `mss` at once. A static checker would also report the undefined name before you run anything.

**Rule:** catch an exception only if, at that point, you can do something correct about it:

- **Translate** it into a clearer error, as `parse_latency` does.
- **Recover** by a stated policy, as `total_ms` does.
- Otherwise, **let it propagate**.

**Boundary of the rule:** a broad handler at the outermost level of a program can be reasonable if it records the failure and then re-raises it. A bare `raise` inside an `except` block re-raises the same exception.

#### Misconception 2: "`finally` runs only after an error"

```python
def demo(text: str) -> None:
    try:
        result = 100 // int(text)
    except ValueError:
        print("except")
    else:
        print("else", result)
    finally:
        print("finally")
```

| Call | Output | Why |
| --- | --- | --- |
| `demo("5")` | `else 20`, `finally` | success |
| `demo("five")` | `except`, `finally` | handled error |
| `demo("0")` | `finally`, then a `ZeroDivisionError` traceback | unhandled error |

`finally` is for cleanup that must happen on every exit. It does not handle or cancel an exception. For files, keep using `with`, which closes the file for you.

**Two limits:** `finally` cannot run if the process is forcibly killed. Also, never put `return` inside `finally`, because it discards a pending exception. Python 3.14 and later warn about this.

### Exit Check (Production & Transfer)

Close the sections above before you start.

> [!question] Check 1: Trace and explain  
> Write the output in order. Then explain in one sentence why `B` is missing from the second call.
>
> 
>
```python
def double(text: str) -> int:
    try:
        n = int(text)
    finally:
        print("inner done")
    return n * 2

def report(text: str) -> None:
    try:
        print("A")
        value = double(text)
        print("B")
    except ValueError:
        print("C")
    else:
        print("D", value)
    finally:
        print("E")

report("7")
report("x")
```

> [!check]- Answer & Why  
> First call: `A`, `inner done`, `B`, `D 14`, `E`.
>
> Second call: `A`, `inner done`, `C`, `E`.
>
> `B` is missing because the exception leaves `double` and abandons the rest of `report`'s `try` block at the line that called it. A `try` with only `finally` cleans up but does not catch.

> [!question] Check 2: Blank-file build  
> Create `grid.py`. From memory, write `parse_grid` with type hints:
>
> - `"1,2,3;4,5,6"` becomes `[[1, 2, 3], [4, 5, 6]]`. Semicolons separate rows and commas separate values.
> - Raise `ValueError` for a non-integer or empty cell, and for rows of different lengths.
> - Every message names the row, counting from 1. A length mismatch also gives the expected and actual column counts.
> - Add `assert` checks for one good grid and four bad ones. A bad grid that is accepted must fail the check.
>
> Run it with `python grid.py`, then run your static checker on it.

> [!check]- Answer & Why
>
> 
>
```python
def parse_grid(text: str) -> list[list[int]]:
    grid: list[list[int]] = []
    for row_number, row_text in enumerate(text.split(";"), start=1):
        row: list[int] = []
        for cell in row_text.split(","):
            try:
                value = int(cell)
            except ValueError as err:
                raise ValueError(
                    f"row {row_number}: {cell!r} is not an integer"
                ) from err
            row.append(value)
        if len(grid) > 0 and len(row) != len(grid[0]):
            raise ValueError(
                f"row {row_number}: expected {len(grid[0])} columns, got {len(row)}"
            )
        grid.append(row)
    return grid


good = parse_grid("1,2,3;4,5,6")
assert good == [[1, 2, 3], [4, 5, 6]]
assert (len(good), len(good[0])) == (2, 3)

for bad in ["1,2,3;4,5", "1,a", "", "1,2;"]:
    try:
        parse_grid(bad)
    except ValueError as err:
        assert "row" in str(err)
    else:
        raise AssertionError(f"accepted bad grid {bad!r}")

print("all checks passed")
```
>
> - The first row sets the expected width, so each later row is compared with `grid[0]`.
> - Empty text needs no special case: splitting it gives `[""]`, and `int("")` raises `ValueError`.
> - The parser does not skip bad rows. Dropping a row would change the grid's shape without telling the caller.

> [!question] Check 3: Where should the handler go?  
> A helper `read_lines(path: str) -> list[str]` opens a file. The path was typed by a user. Should the helper catch `FileNotFoundError` and return `[]`?

> [!check]- Answer & Why  
> No. An empty list would make "the file is missing" look the same as "the file is empty", which breaks the invariant.
>
> Let the exception propagate. The code that asked the user for the path can catch `FileNotFoundError`, show the path, and mention that relative paths start from the working directory. That code can act on the failure; the helper cannot.

### Retention Anchors

**Core syntax.** Rewrite this skeleton from memory tomorrow:

```text
try:
    <the one risky step>
except ValueError as err:
    raise ValueError("clear message") from err
else:
    <only on success>
finally:
    <on every exit>
```

**Causal edges:**

- `raise` → the function stops → the exception climbs the callers until a matching `except`.
- No exception → `else` → `finally`.
- Matching exception → `except` → `finally`.
- Unmatched exception → `finally` → caller.
- Validate at the boundary → core code can rely on its values.

**Boundary conditions:**

- Type hints describe kinds of objects; runtime checks enforce acceptable values.
- Catch only what you can translate or recover from at that point.
- `assert` checks your own assumptions and can be switched off; it does not validate input.
- A valid list position does not prove a valid `(row, column)`. Check each coordinate.
