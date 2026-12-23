## Chapter 2 Synthesis: Typed, Tested, Packaged Functions

The chapter in one sentence: **say what a function promises, enforce it, prove it on chosen cases, and make it importable from anywhere in its environment.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SPEC["Spec: inputs, outputs, errors"] --> SIG["Signature: defaults, *, *args, **kwargs"]
    SIG --> HINT["Type hints: allowed kinds of value"]
    HINT --> MYPY["mypy: checks types without running your code"]
    SPEC --> EXC["Runtime checks: raise at the boundary"]
    HINT -->|"cannot express ranges or shapes"| EXC

    SIG --> CLOS["Closure: function keeps outer names"]
    CLOS --> DECO["Decorator: f = deco(f)"]
    DECO -->|"forwards arguments with *args, **kwargs"| SIG

    EXC --> MOD["Module: a file with its own namespace"]
    DECO -->|"runs when def runs, including on import"| MOD
    MOD --> PKG["Package plus pyproject.toml"]
    PKG -->|"pip install -e ."| IMPORT["Tests and scripts can import it"]

    SPEC -->|"expected values come from here"| TEST["pytest: arrange, act, assert"]
    IMPORT --> TEST
    EXC -->|"pytest.raises"| TEST
    TEST --> EDGE["Edge cases, parametrize, fixtures"]

    MYPY --> GATES["Gates: pytest, mypy, ruff"]
    EDGE --> GATES
    GATES -->|"ask which spec rule has no test"| SPEC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Default value **B:** `| None` in a hint | The caller may leave the argument out | `None` is an acceptable value | `x: str | None` with no default still requires an argument |
| **A:** `None` default **B:** `[]` default | You need a fresh list on each call | Almost never, because one list is shared | Data leaks from one call into the next |
| **A:** `*args` **B:** A `list` parameter | Callers pass separate items | Callers already hold a collection | `f(my_list)` with `*args` receives one item, the list itself |
| **A:** Type hint **B:** Runtime `if` + `raise` | Describing the kind of value | Rejecting a bad value while the program runs | A negative size fits `int` and gets through |
| **A:** `raise` **B:** `assert` | Rejecting bad input from a caller | Checking your own assumptions, or stating results in tests | Input checks vanish when asserts are switched off |
| **A:** Decoration time **B:** Call time | Code in the decorator's own body runs | Code in the wrapper's body runs | You expect output on each call but see it once |
| **A:** Import a file **B:** Launch a file | You want its names, and guarded code stays off | You want guarded code to run | Demo code runs during imports |
| **A:** Editable install **B:** Editing `sys.path` | Making your project importable | Avoid it for your own project | Imports work in one script or folder and fail in another |
| **A:** `parametrize` **B:** Fixture | The same test runs on different values | Different tests need the same setup | Copied tests, or unrelated cases packed into one setup |
| **A:** `mypy` **B:** `pytest` | Finding type mismatches | Checking behavior on chosen cases | A wrong formula with correct types passes `mypy` |

### Interleaved Practice Set

Write your answer before opening each key.

> [!question] Problem 1: The test that passes alone
>
> 
>
```python
def add_score(score: float, scores: list[float] = []) -> list[float]:
    scores.append(score)
    return scores

def test_first_score() -> None:
    assert add_score(90.0) == [90.0]

def test_second_score() -> None:
    assert add_score(75.0) == [75.0]
```
>
> 1. What happens when both tests run in file order?
> 2. What happens when only the second test runs?
> 3. Will `mypy` catch the problem?
> 4. Fix the function.

> [!check]- Answer & Why
>
> 1. The first test passes. The second **fails**, because the function returns `[90.0, 75.0]`.
> 2. It **passes**, because nothing has been added to the shared list yet.
> 3. No. `[]` is a valid `list[float]`. The problem is *when* the list is created, not what type it is.
> 4. Create the list inside the body:
>
> 
>
```python
def add_score(score: float, scores: list[float] | None = None) -> list[float]:
    if scores is None:
        scores = []
    scores.append(score)
    return scores
```
>
> Use `is None`, not `if not scores`. A caller may pass their own empty list and expect it to be filled.

> [!question] Problem 2: Predict the output
>
> 
>
```python
def log_call(func):
    print("wrapping", func.__name__)
    def wrapper(*args, **kwargs):
        try:
            result = func(*args, **kwargs)
        except ValueError as err:
            print("rejected:", err)
            raise
        else:
            print("ok")
            return result
        finally:
            print("done")
    return wrapper

@log_call
def mean(values: list[float]) -> float:
    if not values:
        raise ValueError("values must not be empty")
    return sum(values) / len(values)

print("start")
try:
    mean([])
except ValueError:
    print("caller handled")
print(mean.__name__)
```
>
> Then say what changes if you delete the bare `raise`.

> [!check]- Answer & Why
>
> 
>
```text
wrapping mean
start
rejected: values must not be empty
done
caller handled
wrapper
```
>
> - `wrapping mean` comes first because the decorator runs when `def` runs.
> - `done` comes before `caller handled` because `finally` runs before the exception leaves the wrapper.
> - The name is `wrapper` because `@functools.wraps(func)` is missing.
>
> **Without `raise`:** the wrapper swallows the error and returns `None`. `caller handled` is never printed. The function promised `-> float`, but Python does not enforce that promise.

> [!question] Problem 3: "No module named gridtools"  
> Your project has `src/gridtools/__init__.py` and `src/gridtools/stats.py`:
>
> 
>
```python
def total(values: list[float]) -> float:
    return sum(values)

print("demo:", total([1.0, 2.0]))
```
>
> A test fails with `ModuleNotFoundError: No module named 'gridtools'`. A classmate suggests `sys.path.append("src")`.
>
> 1. What should you do instead?
> 2. After that fix, what does `python -c "import gridtools.stats"` print?
> 3. How do you keep the demo but stop it running on import?

> [!check]- Answer & Why
>
> 1. Check which environment is active. Then, from the folder holding `pyproject.toml`, run `python -m pip install -e .`. Patching `sys.path` hides the real problem, and the relative path `"src"` depends on which folder you run from.
> 2. It prints `demo: 3.0`, because a first import runs the whole top level of the file.
> 3. Guard it:
>
> 
>
```python
if __name__ == "__main__":
    print("demo:", total([1.0, 2.0]))
```
>
> `python -m gridtools.stats` still shows the demo. A plain import does not. To confirm which copy you imported, print `gridtools.__file__`.

> [!question] Problem 4: Find the hole  
> This function should raise `ValueError` for an invalid shape or a cell outside the grid.
>
> 
>
```python
def get_cell(
    flat: list[float], *, n_rows: int, n_cols: int, row: int, col: int
) -> float:
    if n_rows <= 0 or n_cols <= 0 or n_rows * n_cols != len(flat):
        raise ValueError("invalid shape")
    position = row * n_cols + col
    if not 0 <= position < len(flat):
        raise ValueError("cell out of range")
    return flat[position]
```
>
> Use the grid `[10.0, 11.0, 12.0, 13.0, 14.0, 15.0]` with 2 rows and 3 columns.
>
> 1. Which of these `(row, col)` cases correctly raise: `(2, 0)`, `(0, 3)`, `(-1, 0)`, `(1, -1)`?
> 2. Write one parametrized test for all four, then fix the function.
> 3. Why is `*` useful in this signature?

> [!check]- Answer & Why
>
> 1. Only two raise:
>
| Case | Position | Result |
| --- | --- | --- |
| `(2, 0)` | 6 | Raises |
| `(0, 3)` | 3 | Silently returns `13.0` |
| `(-1, 0)` | -3 | Raises |
| `(1, -1)` | 2 | Silently returns `12.0` |
>
> 2. The test:
>
> 
>
```python
import pytest

@pytest.mark.parametrize("row, col", [(2, 0), (0, 3), (-1, 0), (1, -1)])
def test_rejects_outside_cell(row: int, col: int) -> None:
    flat = [10.0, 11.0, 12.0, 13.0, 14.0, 15.0]
    with pytest.raises(ValueError):
        get_cell(flat, n_rows=2, n_cols=3, row=row, col=col)
```
>
> Replace the position check with a check on **each coordinate**, placed before calculating the position:
>
> 
>
```python
if not 0 <= row < n_rows or not 0 <= col < n_cols:
    raise ValueError("cell out of range")
```
>
> 3. There are four integers that are easy to swap. `*` forces the caller to name them. All four have the same type, so `mypy` could not detect a swap.

### Novel Transfer Challenge

> [!question] The greenhouse log  
> A greenhouse saves sensor readings in a text file, one time step per line, with values separated by commas:
>
> 
>
```text
1,10,100
2,20,400
```
>
> Build `load_column_means`, which returns the mean of each column.
>
> **Spec**
>
> - The caller gives the file path and must name `n_cols`.
> - `n_cols` must be positive.
> - An empty file, a line with the wrong number of values, or a non-number raises `ValueError`.
> - A missing file raises the usual `FileNotFoundError`.
>
> **Your tasks**
>
> 1. Write the signature.
> 2. Work out the expected result for the sample by hand.
> 3. List your test cases.
> 4. Implement the function.
> 5. Describe how you would package and check it.
>
> **Twist:** a teammate writes a decorator that sets `calls = 0` in the outer function and does `calls += 1` in the wrapper, with no other declaration. What happens?

> [!check]- Answer & Why  
> **Signature and hand calculation**
>
> `def load_column_means(path: Path, *, n_cols: int) -> list[float]:`
>
> The columns are (1, 2), (10, 20) and (100, 400), so the means are `[1.5, 15.0, 250.0]`.
>
> **Implementation** (`src/greenhouse/readings.py`)
>
> 
>
```python
from pathlib import Path

def load_column_means(path: Path, *, n_cols: int) -> list[float]:
    if n_cols <= 0:
        raise ValueError("n_cols must be positive")
    lines = path.read_text(encoding="utf-8").splitlines()
    if not lines:
        raise ValueError("file has no rows")

    totals = [0.0] * n_cols
    for line_number, line in enumerate(lines, start=1):
        parts = line.split(",")
        if len(parts) != n_cols:
            raise ValueError(f"line {line_number}: expected {n_cols} values")
        try:
            numbers = [float(part) for part in parts]
        except ValueError as err:
            raise ValueError(f"line {line_number}: not a number") from err
        for col, number in enumerate(numbers):
            totals[col] += number

    return [total / len(lines) for total in totals]
```
>
> **Tests** (`tests/test_readings.py`)
>
> 
>
```python
from pathlib import Path

import pytest

from greenhouse.readings import load_column_means

def test_column_means(tmp_path: Path) -> None:
    path = tmp_path / "log.csv"
    path.write_text("1,10,100\n2,20,400\n", encoding="utf-8")
    result = load_column_means(path, n_cols=3)
    assert result == pytest.approx([1.5, 15.0, 250.0])

@pytest.mark.parametrize("text", ["", "1,2\n", "1,2,3,4\n", "1,x,3\n"])
def test_rejects_bad_file(tmp_path: Path, text: str) -> None:
    path = tmp_path / "log.csv"
    path.write_text(text, encoding="utf-8")
    with pytest.raises(ValueError):
        load_column_means(path, n_cols=3)
```
>
> Also test `n_cols=0`, a single-line file, and a missing file with `pytest.raises(FileNotFoundError)`.
>
> **Package and check:** add `src/greenhouse/__init__.py` and `pyproject.toml`, then run:
>
> 
>
```bash
python -m pip install -e .
python -m pytest
python -m mypy
python -m ruff check .
```
>
> **Why these choices**
>
> - The sample is not square, so mixing up rows and columns shows up.
> - `tmp_path` keeps test files isolated.
> - The `try` covers only the number conversion, which is the one step being translated.
> - **A gap in the spec:** `float` accepts `"nan"` and `"inf"`. Ask whether those count as valid readings.
>
> **Twist:** the first call raises `UnboundLocalError`. Assigning to `calls` makes it local to the wrapper. Add `nonlocal calls` before the update.
