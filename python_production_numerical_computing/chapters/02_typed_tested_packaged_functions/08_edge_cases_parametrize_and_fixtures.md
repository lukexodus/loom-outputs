## Edge Cases, Parametrize, and Fixtures

### Advance Organizer

**Goal.** Given a **spec** (a written description of what code must do), you will list the inputs most likely to break the code, test them without repeating yourself, and give tests temporary files that stay out of your project folder.

**Refreshers**

- **pytest** finds functions named `test_*` in files named `test_*.py`, runs them, and reports any failing `assert`.
- A **decorator** (`@something` above a `def`) hands your function to another function, which can add behaviour or register it.

**New terms**

| Term | Plain meaning |
| --- | --- |
| **Edge case** | An input at a boundary of the spec, such as nothing, exactly one, or something not allowed |
| **Parametrize** | Run one test function once for each row of a table of inputs |
| **Fixture** | A function that prepares something a test needs; pytest calls it for you |
| **`tmp_path`** | A built-in fixture that gives a test its own new, empty folder |

**Use this procedure when** a function's behaviour depends on *how many* items it gets, *whether* they are valid, or *what is in a file*.

> [!question] Entry Prediction  
> All three checks below pass. Name a realistic input that still makes the function crash.
>
> 
>
```python
def error_rate(counts: dict[str, int]) -> float:
    return counts["ERROR"] / sum(counts.values())


assert error_rate({"ERROR": 1, "INFO": 3}) == 0.25
assert error_rate({"ERROR": 2, "INFO": 2}) == 0.5
assert error_rate({"ERROR": 0, "INFO": 9}) == 0.0
```

> [!check]- Answer & Why  
> An empty log: `{"ERROR": 0, "INFO": 0}`. The total is 0, so the division raises `ZeroDivisionError`.
>
> All three checks exercise the same situation, "the total is positive". **Many typical inputs do not cover the edge cases.** A hundred more like these would still never divide by zero.

---

### Conceptual Why + Worked Example

#### Step 1: Read the spec

This extends the kind of log summarizer you built in the blank-file unit.

1. `count_levels(path)` reads a log file. Each non-blank line starts with `INFO`, `WARN`, or `ERROR`.
2. It returns a count for all three levels.
3. Any other first word raises `ValueError`.
4. `error_rate(counts)` returns the fraction of entries that are `ERROR`, or `0.0` if there are no entries.

#### Step 2: Derive a case table

Ask two questions about the input. **How many?** (none, one, many) **Is it allowed?** (valid, invalid) Then add a row for each special word in the spec, here "non-blank".

| Case | File content | Expected | Bug it can catch |
| --- | --- | --- | --- |
| empty | `""` | all zeros | Assumes at least one line |
| one | `"ERROR disk full\n"` | `ERROR` is 1 | Skips the first or only line |
| many | INFO, WARN, INFO | 2, 1, 0 | Overwrites a count instead of adding |
| blank lines | `"\nINFO a\n \n"` | `INFO` is 1 | Crashes on `words[0]` |
| invalid | `"DEBUG x\n"` | `ValueError` | Silently accepts bad data |

Each row is there for a **different reason**. A second "many" row with other numbers would add little.

#### Step 3: Write the module

Save as `logstats.py`:

```python
from pathlib import Path

def count_levels(path: Path) -> dict[str, int]:
    counts = {"INFO": 0, "WARN": 0, "ERROR": 0}  # all keys exist, even for an empty file
    with open(path) as handle:
        for line in handle:
            words = line.split()
            if words:  # a blank line gives [], which counts as False
                level = words[0]
                if level not in counts:
                    raise ValueError(f"unknown level: {level}")
                counts[level] += 1
    return counts

def error_rate(counts: dict[str, int]) -> float:
    total = sum(counts.values())
    if total == 0:  # the edge case from the prediction
        return 0.0
    return counts["ERROR"] / total
```

#### Step 4: Give each test its own file

A **`Path`** is an object that holds the location of a file or folder. Three operations are enough here:

| Code | Meaning |
| --- | --- |
| `folder / "app.log"` | Build the path of `app.log` inside `folder` (here `/` joins, it does not divide) |
| `path.write_text("abc\n")` | Create the file and write that text into it |
| `open(path)` | Open it for reading, as usual |

When a test function has a parameter named `tmp_path`, pytest passes in a `Path` to a new, empty folder. One concrete test looks like this:

```python
def test_one_error(tmp_path: Path) -> None:
    log = tmp_path / "app.log"             # a location inside the private folder
    log.write_text("ERROR disk full\n")    # arrange
    counts = count_levels(log)             # act
    assert counts == {"INFO": 0, "WARN": 0, "ERROR": 1}  # assert
```

**Why this helps:** the test creates exactly the input it needs, depends on no file you made by hand, and cannot overwrite your real `app.log`.

#### Step 5: Turn the table into `parametrize`

Writing four copies of that test would change only two things: the text and the expected result. Make those two things parameters, and list the rows in a decorator.

```python
@pytest.mark.parametrize(
    "text, expected",        # parameter names, separated by commas, in one string
    [                        # one tuple per run, values in the same order
        ("", {"INFO": 0, "WARN": 0, "ERROR": 0}),
        ("ERROR disk full\n", {"INFO": 0, "WARN": 0, "ERROR": 1}),
    ],
    ids=["empty", "one"],    # a readable label for each run
)
```

pytest runs the function once per tuple. Each run is reported separately, so one failing row does not hide the others, and the label tells you which row failed.

#### Step 6: Name a shared setup with a fixture

Two tests below need the same three-line log. Mark a setup function with `@pytest.fixture`. A test asks for it by **using the function's name as a parameter name**. You never call it yourself.

Save the complete test file as `test_logstats.py`:

```python
from pathlib import Path

import pytest

from logstats import count_levels, error_rate

@pytest.mark.parametrize(
    "text, expected",
    [
        ("", {"INFO": 0, "WARN": 0, "ERROR": 0}),
        ("ERROR disk full\n", {"INFO": 0, "WARN": 0, "ERROR": 1}),
        ("INFO a\nWARN b\nINFO c\n", {"INFO": 2, "WARN": 1, "ERROR": 0}),
        ("\nINFO a\n   \n", {"INFO": 1, "WARN": 0, "ERROR": 0}),
    ],
    ids=["empty", "one", "many", "blank-lines"],
)
def test_count_levels(tmp_path: Path, text: str, expected: dict[str, int]) -> None:
    log = tmp_path / "app.log"
    log.write_text(text)
    assert count_levels(log) == expected

def test_unknown_level_is_rejected(tmp_path: Path) -> None:
    log = tmp_path / "app.log"
    log.write_text("DEBUG x\n")
    # match= also requires this text to appear in the error message
    with pytest.raises(ValueError, match="unknown level"):
        count_levels(log)

@pytest.fixture
def mixed_log(tmp_path: Path) -> Path:  # a fixture can use another fixture
    log = tmp_path / "mixed.log"
    log.write_text("INFO start\nERROR disk\nINFO stop\n")
    return log

def test_count_from_mixed_log(mixed_log: Path) -> None:
    assert count_levels(mixed_log)["ERROR"] == 1

def test_rate_from_mixed_log(mixed_log: Path) -> None:
    # approx means "equal within a tiny tolerance"
    assert error_rate(count_levels(mixed_log)) == pytest.approx(1 / 3)

def test_rate_with_no_entries() -> None:
    assert error_rate({"INFO": 0, "WARN": 0, "ERROR": 0}) == 0.0
```

#### Step 7: Run it

In the folder holding both files, run `python -m pytest -v` (`-v` prints one line per test):

```text
test_logstats.py::test_count_levels[empty] PASSED
test_logstats.py::test_count_levels[one] PASSED
test_logstats.py::test_count_levels[many] PASSED
test_logstats.py::test_count_levels[blank-lines] PASSED
test_logstats.py::test_unknown_level_is_rejected PASSED
test_logstats.py::test_count_from_mixed_log PASSED
test_logstats.py::test_rate_from_mixed_log PASSED
test_logstats.py::test_rate_with_no_entries PASSED
```

Four functions became eight tests or fewer lines of repetition: there are five test functions and eight reported runs, because one function ran four times.

#### Is a fixture value shared?

> [!question] Predict before reading on  
> The first test changes the list. Does the second test pass?
>
> 
>
```python
import pytest


@pytest.fixture
def basket() -> list[str]:
    print("building a new basket")
    return ["apple"]


def test_add_pear(basket: list[str]) -> None:
    basket.append("pear")
    assert basket == ["apple", "pear"]


def test_starts_with_apple_only(basket: list[str]) -> None:
    assert basket == ["apple"]
```

> [!check]- Answer & Why  
> **Yes, both pass.** With `python -m pytest -s` (`-s` shows printed text), "building a new basket" appears **twice**. By default pytest calls the fixture again for every test that asks for it, so each test gets a new list.

Sharing happens only if you request it. `scope="module"` means "build once per test file, then hand the same object to every test in that file".

```mermaid
flowchart TB
    subgraph D["Default scope: one fixture call per test"]
        A1["test_add_pear asks for basket"] --> L1["new list A"] --> M1["appends pear to A"]
        A2["test_starts_with_apple_only asks for basket"] --> L2["new list B"] --> M2["sees apple only"]
    end
    subgraph S["scope = module: one fixture call per file"]
        B1["first test"] --> L3["list C"]
        B2["second test"] --> L3
        L3 --> M3["a change by one test is visible to the other"]
    end
```

With `@pytest.fixture(scope="module")`, the second test would receive `["apple", "pear"]` and fail. This is **aliasing**: two names bound to one mutable object.

---

### Faded Example

**Spec.** `mean_temperature(path)` reads one number per line and skips blank lines. It returns the mean, or `None` if there are no numbers. A line that is not a number raises `ValueError`.

Save as `temps.py` (complete):

```python
from pathlib import Path

def mean_temperature(path: Path) -> float | None:
    values: list[float] = []
    with open(path) as handle:
        for line in handle:
            if line.strip():
                values.append(float(line))  # float raises ValueError for "warm"
    if not values:
        return None
    return sum(values) / len(values)
```

> [!question] Fill blanks (A) to (E)  
> Write out the whole of `test_temps.py` and run it.
>
> 
>
```python
from pathlib import Path

import pytest

from temps import mean_temperature


@pytest.mark.parametrize(
    ____,                                   # (A) parameter names
    [
        ("", None),
        ("30.5\n", 30.5),
        ("0.1\n0.2\n", 0.15),
        ("\n\n", ____),                     # (B) expected value
    ],
    ids=["empty", "one", "many", "only-blank"],
)
def test_mean(tmp_path: Path, text: str, expected: float | None) -> None:
    path = ____                             # (C) a file in the private folder
    path.write_text(text)
    assert mean_temperature(path) == ____   # (D) safe float comparison


@pytest.fixture
def bad_file(tmp_path: Path) -> Path:
    path = tmp_path / "bad.txt"
    path.write_text("31\nwarm\n")
    return path


def test_non_number_is_rejected(bad_file: Path) -> None:
    with ____:                              # (E) expected error
        mean_temperature(bad_file)
```

> [!check]- Answer & Why
>
> - **(A)** `"text, expected"`. The names must match the function's parameters. `tmp_path` is not listed because it is a fixture, not a table column.
> - **(B)** `None`. The file has lines but **no numbers**, which the spec treats like an empty file. "Zero lines" and "zero usable items" are different inputs.
> - **(C)** `tmp_path / "temps.txt"`. Any file name works, because the folder is private to this run.
> - **(D)** `pytest.approx(expected)`. `(0.1 + 0.2) / 2` is `0.15000000000000002`, so plain `== 0.15` is `False`. This is the same floating-point approximation that makes `0.1 + 0.2 == 0.3` false. `approx(None)` still matches only `None` here.
> - **(E)** `pytest.raises(ValueError)`. The test passes only if the block raises that exception type.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Comparing computed floats with `==` | Correct code fails over a tiny rounding difference | Use `pytest.approx` |
| Comparing tiny values near zero with `approx` | The default allowance is very small (`1e-12` at zero) | Set one, such as `pytest.approx(0.0, abs=1e-9)`, if your problem permits it |
| Fixture with a wider scope returns a mutable object | Results depend on which tests ran earlier | Keep the default scope |
| Module-level list or dict changed by the code | Fresh fixtures do **not** reset it | Pass the state in as an argument |
| Code writes to a fixed name such as `"report.txt"` | The file lands in your working directory, despite `tmp_path` | Make the output path a parameter and pass one under `tmp_path` |
| Mutable value inside a `parametrize` table | pytest passes the object itself, not a copy | Do not mutate it, or copy it first |

**What "no residue" means.** `tmp_path` folders are not erased the moment a test ends. They live in the system's temporary area, and pytest by default keeps those from the last three runs so you can inspect them. What stays clean is *your project*. pytest and Python may still create their own cache folders there (`.pytest_cache`, `__pycache__`).

**Order dependence, demonstrated.** Put the module-scope `basket` in `test_shared.py`, with `test_add_pear` above `test_sees_pear` (which asserts `basket == ["apple", "pear"]`):

| Command | Result |
| --- | --- |
| `python -m pytest test_shared.py` | Both pass |
| `python -m pytest test_shared.py::test_sees_pear` | **Fails**: no earlier test added the pear |

The `::` syntax runs one named test. A test that passes only after another test is broken, even while the full run is green.

**Limit of the method.** A case table covers the boundaries you thought of. Passing tests do not prove the code correct.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Work from blank files.

> [!question] 1. Build `grid.py` and `test_grid.py`  
> **Spec.** `column_means(path)` reads a text file of numbers. Each non-blank line is one row, with values separated by commas. It returns one mean per column. A file with no rows returns `[]`. Rows of different lengths ("ragged") raise `ValueError` with `ragged` in the message. A non-number raises `ValueError`.
>
> **Required:**
>
> - A case table first, giving each case's shape as (rows, columns)
> - `parametrize` with `ids`
> - At least one fixture of your own
> - `tmp_path` for every file, and `pytest.approx` for means

> [!check]- Answer & Why
>
| Case | Shape | Expected | Why it is there |
| --- | --- | --- | --- |
| no rows | 0 rows | `[]` | No first row exists to measure |
| single value | (1, 1) | `[5.0]` | Smallest real grid |
| one row | (1, 3) | `[1.0, 2.0, 3.0]` | Exposes mixing up rows and columns |
| tall | (3, 2) | `[2.0, 20.0]` | Non-square, with different column values |
| rounding | (2, 1) | `[0.15]` | Needs a tolerance |
| ragged | unequal | `ValueError` | Test a short row and a long row |
| non-number | (1, 2) | `ValueError` | Invalid content |
>
> `grid.py`:
>
> 
>
```python
from pathlib import Path


def column_means(path: Path) -> list[float]:
    rows: list[list[float]] = []
    with open(path) as handle:
        for line in handle:
            if line.strip():
                row = [float(cell) for cell in line.split(",")]
                if rows and len(row) != len(rows[0]):
                    raise ValueError(f"ragged row: {len(row)} columns, not {len(rows[0])}")
                rows.append(row)
    if not rows:
        return []
    n_cols = len(rows[0])
    return [sum(row[c] for row in rows) / len(rows) for c in range(n_cols)]
```
>
> `test_grid.py`:
>
> 
>
```python
from pathlib import Path

import pytest

from grid import column_means


@pytest.mark.parametrize(
    "text, expected",
    [
        ("", []),
        ("5\n", [5.0]),
        ("1,2,3\n", [1.0, 2.0, 3.0]),
        ("1,10\n2,20\n3,30\n", [2.0, 20.0]),
        ("0.1\n0.2\n", [0.15]),
    ],
    ids=["no-rows", "1x1", "1x3", "3x2", "rounding"],
)
def test_means(tmp_path: Path, text: str, expected: list[float]) -> None:
    path = tmp_path / "grid.csv"
    path.write_text(text)
    assert column_means(path) == pytest.approx(expected)


@pytest.mark.parametrize(
    "text, message",
    [
        ("1,2\n3\n", "ragged"),
        ("1\n2,3\n", "ragged"),
        ("1,x\n", "could not convert"),
    ],
    ids=["short-row", "long-row", "not-a-number"],
)
def test_invalid(tmp_path: Path, text: str, message: str) -> None:
    path = tmp_path / "grid.csv"
    path.write_text(text)
    with pytest.raises(ValueError, match=message):
        column_means(path)


@pytest.fixture
def two_by_three(tmp_path: Path) -> Path:
    path = tmp_path / "grid.csv"
    path.write_text("1,2,3\n3,4,5\n")
    return path


def test_one_mean_per_column(two_by_three: Path) -> None:
    assert len(column_means(two_by_three)) == 3
```
>
> Valid and invalid inputs get **separate** test functions because they check different things: a returned value versus a raised error.

> [!question] 2. Shape debugging  
> This should return one total per **row**. Its only tests are `[[7]] → [7]` and `[[1, 2], [3, 4]] → [3, 7]`, and both pass.
>
> 
>
```python
def row_totals(grid: list[list[int]]) -> list[int]:
    n_rows = len(grid)
    n_cols = len(grid[0])
    return [sum(grid[r][c] for c in range(n_cols)) for r in range(n_cols)]
```
>
> Predict the result for shapes (3, 2), (2, 3), and `[]`. Then fix the function.

> [!check]- Answer & Why  
> The outer loop uses `range(n_cols)` but must use `range(n_rows)`.
>
| Input | Result of the buggy code |
| --- | --- |
| `[[1, 2], [3, 4], [5, 6]]`, shape (3, 2) | `[3, 7]`: the third row is **silently lost** |
| `[[1, 2, 3], [4, 5, 6]]`, shape (2, 3) | `IndexError`: asks for row 2, which does not exist |
| `[]` | `IndexError` at `grid[0]` |
>
> Square grids hide the bug because `n_rows == n_cols`. **Always include a non-square case.**
>
> 
>
```python
def row_totals(grid: list[list[int]]) -> list[int]:
    return [sum(row) for row in grid]
```
>
> This version never needs `grid[0]`, so `[]` correctly gives `[]`.

> [!question] 3. Transfer: a new kind of leftover  
> `alerts.py`:
>
> 
>
```python
_seen: list[str] = []


def first_time(code: str) -> bool:
    if code in _seen:
        return False
    _seen.append(code)
    return True
```
>
> `test_alerts.py`:
>
> 
>
```python
from alerts import first_time


def test_new_code_is_first_time() -> None:
    assert first_time("E42")


def test_repeat_is_not_first_time() -> None:
    first_time("E42")
    assert not first_time("E42")
```
>
> Both pass in file order. What happens if the repeat test runs first? Redesign the code and tests so order cannot matter.

> [!check]- Answer & Why  
> `test_new_code_is_first_time` **fails**. The repeat test leaves `"E42"` in `_seen`, which lives as long as the imported module does. No file and no fixture is involved, so `tmp_path` cannot help.
>
> Pass the state in, and let a default-scope fixture create a new one per test.
>
> `alerts.py`:
>
> 
>
```python
def first_time(code: str, seen: set[str]) -> bool:
    if code in seen:
        return False
    seen.add(code)
    return True
```
>
> `test_alerts.py`:
>
> 
>
```python
import pytest

from alerts import first_time


@pytest.fixture
def seen() -> set[str]:
    return set()


def test_new_code_is_first_time(seen: set[str]) -> None:
    assert first_time("E42", seen)


def test_repeat_is_not_first_time(seen: set[str]) -> None:
    first_time("E42", seen)
    assert not first_time("E42", seen)
```
>
> Giving each test a different code would hide the symptom but keep the shared state.

---

### Retention Anchors

**Decision triggers**

| When you notice... | Do this |
| --- | --- |
| A collection or file as input | Test empty, one, many, invalid |
| Two dimensions | Add a non-square shape |
| Copied tests differing only in values | `parametrize` |
| Repeated setup | A fixture |
| Files read or written | `tmp_path` |
| Computed floats | `pytest.approx` |

**Invariants** (things that should always hold)

- Each row of a case table has its own reason to exist.
- Each test passes alone and in any order.
- A default fixture runs once **per test that asks for it**.

**Error traps**

- "I tried lots of normal inputs." Count the *kinds* of input, not the inputs.
- "The full run is green." It can still depend on order.
- "I used `tmp_path`, so nothing leaks." Module-level state and hard-coded paths still can.

---

*Build note: the examples and answer keys were run with Python 3.13.18 and pytest 9.1.1. A command meant to empty a temporary folder before testing was blocked by a safety check and never run, so a fresh folder was used instead. Nothing was deleted.*
