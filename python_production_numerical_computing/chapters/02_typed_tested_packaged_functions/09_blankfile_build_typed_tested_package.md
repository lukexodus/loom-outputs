## Blank-File Build: Typed, Tested Package

### Advance Organizer

**Goal.** Start with an empty folder and a one-page **spec** (a written statement of what the code must do). Finish with an installable package that passes three checks, with no starter code.

**Use this procedure when** you can state the inputs, outputs and error cases before you write the code.

**You already have:** `src` layout, `pyproject.toml`, editable install, annotations, exceptions and pytest. From ch02.it08: *edge cases are inputs at the limits (empty, one, many, invalid), `parametrize` runs one test on many inputs, and the `tmp_path` fixture gives a test a fresh folder.*

**Two new ideas:**

1. **Signature-first, test-first workflow.** A **signature** is a function's header line: name, parameters and types, return type. You write signatures first, then tests, then bodies.
2. **Quality gate.** A **gate** is a check that must pass before you call the work done. You will use three:

| Gate | Question it answers | Runs your code? |
| --- | --- | --- |
| pytest | Do the chosen inputs give the expected results? | Yes |
| mypy (type checker) | Do the kinds of values agree with the annotations? | No |
| ruff (**linter**) | Are there suspicious or untidy patterns in the source, such as an unused import? | No |

The commands and results here were run with Python 3.12.3, pytest 9.2.0, mypy 2.5.0 and ruff 0.17.8. Pyright is another type checker, but this unit was run only with mypy.

> [!question] Entry Prediction  
> This function should return the mean time for each log level. `groups` maps each level to its list of times.
>
> 
>
```python
return {level: (len(v), sum(v) / len(groups)) for level, v in groups.items()}
```
>
> Which of the three gates will catch the mistake?

> [!check]- Answer & Why  
> Only pytest, and only with suitable inputs. The divisor should be `len(v)`, but `len(groups)` is also an `int`, so the types agree and mypy passes. Nothing looks suspicious to ruff, so it passes too.
>
> A test with **one level and one line** also passes, because `len(v)` and `len(groups)` are both 1. A test needs inputs where the right and wrong formulas give different numbers.

---

### Conceptual Why + Worked Example

#### The idea on one line of spec

Take the rule "the mean of the lines `INFO 10` and `INFO 20`". Before writing any code, you can work out the answer by hand: count 2, mean 15.0. That hand-computed value is your test.

If you write the code first and copy its output into the test, a bug gets copied too. With the bug above, this file would give `30.0`, and a test expecting `30.0` would pass.

So the order matters. Types and tests are part of building the code, not decoration added at the end.

```mermaid
flowchart TD
    A[Read the spec] --> B[Make layout and pyproject.toml]
    B --> C[Write signatures with stub bodies]
    C --> D[Write tests from the spec]
    D --> E[Run pytest and expect failures]
    E --> F[Implement one function]
    F --> G{All three gates pass?}
    G -- No --> F
    G -- Yes --> H{Any spec rule without a test?}
    H -- Yes --> D
    H -- No --> I[Done]
```

#### The spec: `logsum`

This revisits your log summarizer from ch01.it08, packaged as in ch02.it06. The full spec is restated here.

- Each line is `LEVEL milliseconds`, for example `ERROR 120`.
- A line with the wrong number of fields, a non-integer time or a negative time raises `ValueError`.
- The summary maps each level to `(count, mean milliseconds)`.
- Blank lines are skipped, and no lines gives `{}`.
- It must work on a list of strings and on a file.

#### Step 1: Layout and configuration

```text
logsum_project/
├── pyproject.toml
├── src/
│   └── logsum/
│       ├── __init__.py      (empty)
│       └── core.py
└── tests/
    └── test_core.py
```

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "logsum"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []

[tool.mypy]
strict = true              # also complain about missing annotations
files = ["src", "tests"]   # what to check

[tool.ruff.lint]
select = ["E", "F", "I", "B"]
```

The four ruff letters choose rule families: `E` style errors (including long lines), `F` slips such as unused imports, `I` import order, and `B` patterns that are likely bugs.

In the project folder:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install pytest mypy ruff
```

#### Step 2: Signatures with stub bodies

A **stub** is a function with its real signature and a placeholder body. Put this in `core.py`:

```python
"""Summarize log lines shaped like 'LEVEL milliseconds'."""

from pathlib import Path

def parse_line(line: str) -> tuple[str, int]:
    """Turn 'ERROR 120' into ('ERROR', 120)."""
    raise NotImplementedError

def summarize(lines: list[str]) -> dict[str, tuple[int, float]]:
    """Map each level to (count, mean milliseconds). Skip blank lines."""
    raise NotImplementedError

def summarize_file(path: Path) -> dict[str, tuple[int, float]]:
    """Summarize the lines of one log file."""
    raise NotImplementedError
```

**Why:** you decide how the pieces connect before getting absorbed in details. `summarize_file` can reuse `summarize`, which can reuse `parse_line`.

Now install your package and type-check it:

```bash
python -m pip install -e .
python -m mypy
```

```text
Success: no issues found in 3 source files
```

> [!question] Checkpoint  
> mypy says `Success`, yet no function does anything. What exactly has been checked?

> [!check]- Answer & Why  
> Only that the annotations and the code are consistent with each other. A body that always raises never returns a wrong kind of value. The check says nothing about whether the behavior exists.

#### Step 3: Tests from the spec

Put this in `tests/test_core.py`. Every expected value comes from the spec and hand arithmetic.

```python
from pathlib import Path

import pytest

from logsum.core import parse_line, summarize, summarize_file

def test_parse_line_valid() -> None:  # tests return nothing, so -> None
    assert parse_line("ERROR 120\n") == ("ERROR", 120)

@pytest.mark.parametrize("bad", ["", "ERROR", "ERROR 1 2", "ERROR fast", "ERROR -5"])
def test_parse_line_rejects_invalid(bad: str) -> None:
    with pytest.raises(ValueError):
        parse_line(bad)

@pytest.mark.parametrize(
    ("lines", "expected"),
    [
        ([], {}),  # empty
        (["INFO 10"], {"INFO": (1, 10.0)}),  # one
        (
            ["INFO 10", "", "ERROR 90", "INFO 30"],  # many, plus a blank
            {"INFO": (2, 20.0), "ERROR": (1, 90.0)},
        ),
    ],
)
def test_summarize(lines: list[str], expected: dict[str, tuple[int, float]]) -> None:
    assert summarize(lines) == expected

def test_summarize_file(tmp_path: Path) -> None:
    log = tmp_path / "app.log"
    log.write_text("INFO 10\nINFO 20\n", encoding="utf-8")
    assert summarize_file(log) == {"INFO": (2, 15.0)}
```

#### Step 4: See the tests fail

```bash
python -m pytest
```

The run ends with `10 failed`, each with `NotImplementedError`.

**Why:** this shows that pytest finds your tests, your package imports, and the tests can fail. A test that passes against a stub deserves suspicion.

#### Step 5: Implement, one function at a time

Replace the stubs, running pytest after each function.

```python
"""Summarize log lines shaped like 'LEVEL milliseconds'."""

from pathlib import Path

def parse_line(line: str) -> tuple[str, int]:
    """Turn 'ERROR 120' into ('ERROR', 120)."""
    parts = line.split()  # also removes the trailing newline
    if len(parts) != 2:  # check the shape before unpacking
        raise ValueError(f"expected 2 fields, got {len(parts)}: '{line}'")
    level, ms_text = parts
    ms = int(ms_text)  # int("fast") raises ValueError by itself
    if ms < 0:
        raise ValueError(f"milliseconds must be >= 0, got {ms}")
    return level, ms

def summarize(lines: list[str]) -> dict[str, tuple[int, float]]:
    """Map each level to (count, mean milliseconds). Skip blank lines."""
    groups: dict[str, list[int]] = {}  # annotate: {} alone says nothing
    for line in lines:
        if line.strip():  # an empty string counts as False
            level, ms = parse_line(line)
            if level not in groups:
                groups[level] = []
            groups[level].append(ms)
    # each list exists only after receiving a value, so len(v) is never 0
    return {level: (len(v), sum(v) / len(v)) for level, v in groups.items()}

def summarize_file(path: Path) -> dict[str, tuple[int, float]]:
    """Summarize the lines of one log file."""
    with open(path, encoding="utf-8") as handle:
        return summarize(handle.readlines())  # reuse, do not repeat the logic
```

#### Step 6: Run all three gates

```bash
python -m pytest          # 10 passed
python -m mypy            # Success: no issues found in 3 source files
python -m ruff check .    # All checks passed!
```

If ruff reports `E501 Line too long`, run `python -m ruff format .`, which rewrites the layout of your files. Then run the gates again.

#### What each gate catches

These are deliberate breakages of the finished code, one at a time:

| Breakage | pytest | mypy | ruff |
| --- | --- | --- | --- |
| Divide by `len(groups)` | **2 fail**, 8 pass | passes | passes |
| `return level, ms_text` | — | **`Incompatible return value type`** | — |
| Add an unused `import os` | — | — | **`F401`** |

A dash means that gate was not the point of the demonstration. The first row is why "it type-checks, so it is correct" is false.

---

### Faded Example

Add this rule to `logsum`:

> `slow_levels` takes a summary and a limit in milliseconds. It returns the levels whose mean is **strictly above** the limit, slowest first, with ties in alphabetical order.

> [!question] Fill in the blanks  
> Work in this order: signature, tests, body.
>
> **A. Stub, in `core.py`**
>
> 
>
```python
def slow_levels(summary: ____, limit_ms: ____) -> ____:
    """Levels with mean strictly above limit_ms, slowest first, ties by name."""
    raise NotImplementedError
```
>
> **B. Tests, in a new file `tests/test_slow.py`**
>
> 
>
```python
from logsum.core import slow_levels


def test_slow_levels_order_and_boundary() -> None:
    summary = {"B": (1, 50.0), "A": (1, 50.0), "C": (1, 90.0), "D": (1, 40.0)}
    assert slow_levels(summary, 40.0) == ____


def test_slow_levels_empty() -> None:
    assert slow_levels({}, 0.0) == ____
```
>
> **C. Body**
>
> 
>
```python
    names = [level for level, (_, mean) in summary.items() if ____]
    return sorted(names, key=lambda level: ____)
```
>
> (`_` is an ordinary name, used by habit for a value you will ignore.)

> [!check]- Answer & Why
>
> 
>
```python
def slow_levels(summary: dict[str, tuple[int, float]], limit_ms: float) -> list[str]:
    """Levels with mean strictly above limit_ms, slowest first, ties by name."""
    names = [level for level, (_, mean) in summary.items() if mean > limit_ms]
    return sorted(names, key=lambda level: (-summary[level][1], level))
```
>
> Expected values: `["C", "A", "B"]` and `[]`.
>
> - `D` sits exactly on the limit, so it catches `>=` written in place of `>`.
> - `B` is listed before `A` in the input, so keeping input order among ties would fail.
> - The key `-mean` puts larger means first, while the second item `level` still sorts A to Z.
>
> With these added, the run shows `12 passed`, and mypy now checks 4 source files.

---

### Boundary Conditions & Failure Modes

**Green gates are limited evidence.** pytest checks only the inputs you chose. mypy checks kinds of values, not meaning. ruff checks only the rules you selected. A wrong reading of the spec can pass all three, because your code and tests share that reading.

**Annotations are not enforced while the program runs.** `parse_line(5)` is not stopped at the signature. It fails inside the function with `AttributeError: 'int' object has no attribute 'split'`. Data from files or users still needs checks in your code.

**Without strict mode, mypy can skip a lot.** Here `len(5)` is an error, yet plain mypy reports success because the function has no annotations:

```python
def f(x):
    return len(5)
```

With `--strict`, it reports both the missing annotation and the bad argument.

**Install before testing.** Running pytest on this project before `pip install -e .` gave `ModuleNotFoundError: No module named 'logsum'`.

**Unclear specs stall test-first work.** If you cannot say what an empty file should produce, decide it and write it into the spec. If you do not yet know what the data looks like, explore in the REPL first, then start at signatures.

**Float results.** The values above happen to be exact. For results such as `0.1 + 0.2`, compare with a tolerance, as you learned earlier, instead of `==`.

---

### Exit Check (Unassisted Problem & Transfer)

#### Problem 1: Build from a blank folder

> [!question] Build `gridstats`  
> Close the worked example. Create the whole project: layout, `pyproject.toml`, `core.py` and tests.
>
> A grid is stored as one flat row-major list plus `shape = (n_rows, n_cols)`.
>
| Function | Returns | Raises `ValueError` when |
| --- | --- | --- |
| `check_shape(flat, shape)` | nothing | a dimension is below 1, or the shape does not fit `len(flat)` |
| `row_means(flat, shape)` | one mean per row | the shape is invalid |
| `col_means(flat, shape)` | one mean per column | the shape is invalid |
| `load_grid(path)` | `(flat, shape)` | the file has no rows, rows differ in length, or a value is not a number |
>
> A grid file has one row per line, with values separated by spaces. Blank lines are skipped. Values are stored as `float`.
>
> **Pass condition:** all three gates pass, and every row of the table has a test.
>
> NumPy arrives later. Here you practice the shape reasoning on plain lists.

> [!check]- Answer & Why  
> **Layout:** the same as `logsum_project`, with the package folder `src/gridstats/`. In `pyproject.toml`, change `name` to `"gridstats"`.
>
> **`core.py`**
>
> 
>
```python
"""Statistics for a grid stored as one flat row-major list."""

from pathlib import Path


def check_shape(flat: list[float], shape: tuple[int, int]) -> None:
    """Raise ValueError unless shape is positive and matches len(flat)."""
    n_rows, n_cols = shape
    if n_rows < 1 or n_cols < 1:
        raise ValueError(f"shape must be positive, got {shape}")
    if n_rows * n_cols != len(flat):
        raise ValueError(f"shape {shape} does not fit {len(flat)} values")


def row_means(flat: list[float], shape: tuple[int, int]) -> list[float]:
    """One mean per row."""
    check_shape(flat, shape)
    n_rows, n_cols = shape
    return [
        sum(flat[row * n_cols + col] for col in range(n_cols)) / n_cols
        for row in range(n_rows)
    ]


def col_means(flat: list[float], shape: tuple[int, int]) -> list[float]:
    """One mean per column."""
    check_shape(flat, shape)
    n_rows, n_cols = shape
    return [
        sum(flat[row * n_cols + col] for row in range(n_rows)) / n_rows
        for col in range(n_cols)
    ]


def load_grid(path: Path) -> tuple[list[float], tuple[int, int]]:
    """Read one row per non-blank line, numbers separated by spaces."""
    with open(path, encoding="utf-8") as handle:
        rows = [line.split() for line in handle if line.strip()]
    if not rows:
        raise ValueError("file has no rows")
    n_cols = len(rows[0])
    if any(len(row) != n_cols for row in rows):  # True if at least one differs
        raise ValueError("rows have different lengths")
    flat = [float(text) for row in rows for text in row]
    return flat, (len(rows), n_cols)
```
>
> **`tests/test_core.py`**
>
> 
>
```python
from pathlib import Path

import pytest

from gridstats.core import check_shape, col_means, load_grid, row_means

FLAT = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]


def test_row_means_non_square() -> None:
    assert row_means(FLAT, (2, 3)) == [2.0, 5.0]


@pytest.mark.parametrize(
    ("shape", "expected"),
    [((2, 3), [2.5, 3.5, 4.5]), ((3, 2), [3.0, 4.0]), ((1, 6), FLAT)],
)
def test_col_means(shape: tuple[int, int], expected: list[float]) -> None:
    assert col_means(FLAT, shape) == expected


@pytest.mark.parametrize("shape", [(0, 6), (-2, -3), (4, 2)])
def test_check_shape_rejects(shape: tuple[int, int]) -> None:
    with pytest.raises(ValueError):
        check_shape(FLAT, shape)


def test_load_grid(tmp_path: Path) -> None:
    path = tmp_path / "grid.txt"
    path.write_text("1 2 3\n\n4 5 6\n", encoding="utf-8")
    assert load_grid(path) == (FLAT, (2, 3))


@pytest.mark.parametrize("text", ["", "1 2\n3\n", "1 x\n"])
def test_load_grid_rejects(tmp_path: Path, text: str) -> None:
    path = tmp_path / "grid.txt"
    path.write_text(text, encoding="utf-8")
    with pytest.raises(ValueError):
        load_grid(path)
```
>
> **Result:** `11 passed`, mypy succeeds on 3 source files, and ruff passes.
>
> **Why these cases:** `(-2, -3)` multiplies to 6, so a length check alone would accept it. The non-square shapes catch mixed-up rows and columns.

#### Problem 2: Transfer, all green and still wrong

> [!question] Debug the shape  
> A colleague changes one line in `col_means`:
>
> 
>
```python
sum(flat[row * n_rows + col] for row in range(n_rows)) / n_rows
```
>
> Their only column test is `col_means([1.0, 2.0, 3.0, 4.0], (2, 2)) == [2.0, 3.0]`.
>
> 1. What do mypy and ruff report?
> 2. Does their test pass?
> 3. Trace shape `(2, 3)` with values 1 to 6.
> 4. What happens with shape `(3, 2)`?
> 5. Which test should be added?

> [!check]- Answer & Why
>
> 1. **Both pass.** `n_rows` and `n_cols` are both `int`, and the line has no suspicious pattern.
> 2. **Yes.** In a square grid, `n_rows == n_cols`, so the two formulas are identical.
> 3. The grid and the positions read:
>
|  | col 0 | col 1 | col 2 |
| --- | --- | --- | --- |
| **row 0** (value at position) | 1 (at 0) | 2 (at 1) | 3 (at 2) |
| **row 1** (value at position) | 4 (at 3) | 5 (at 4) | 6 (at 5) |
| Position the bug reads for row 1 | **2** | **3** | **4** |
>
> The result is `[2.0, 3.0, 4.0]` instead of `[2.5, 3.5, 4.5]`, with **no error**.
>
> 4. At row 2, column 0, the position is `2 * 3 + 0 = 6`. Valid positions are 0 to 5, so it raises `IndexError`.
> 5. Add a non-square case with a hand-computed result, such as `(2, 3)` giving `[2.5, 3.5, 4.5]`.
>
> **Why:** one wrong formula can hide, give wrong numbers or crash, depending on the shape. To skip a whole row you must move by the length of a row, which is `n_cols`.

**Ready to move on when** you built Problem 1 without looking and can explain why Problem 2 passed its test. If syntax stopped you, note the exact line, wait a day, and rebuild from an empty folder.

---

### Retention Anchors

**Build order:** spec → layout → stubs → tests → see failures → implement → three gates.

```bash
python -m pip install -e .
python -m pytest
python -m mypy
python -m ruff check .
```

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| You are about to write a body first | Write the signature and one hand-computed example |
| You are copying program output into `assert` | Stop and work the value out from the spec |
| A function takes a shape | Test a non-square grid and an invalid shape |
| All gates pass | Ask which spec rule has no test |

**Invariants** (statements that should stay true)

- Expected values come from the spec, not from the code under test.
- A row-major position is `row * n_cols + col`.
- A valid shape has positive dimensions and `n_rows * n_cols == len(flat)`.

**Error traps**

- "It type-checks, so it is correct." Types cannot tell `len(v)` from `len(groups)`.
- "I will add tests afterwards." Later tests can easily repeat what the code does rather than what the spec says.
- "One example is enough." One line, one group or a square grid can hide a wrong formula.
