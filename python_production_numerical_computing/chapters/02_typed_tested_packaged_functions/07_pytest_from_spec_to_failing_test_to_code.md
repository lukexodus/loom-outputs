## pytest: From Spec to Failing Test to Code

### Advance Organizer

**Goal.** Starting from a written **spec** (a description of what a function must do), you will write tests, watch them fail, read why, and then write code that makes them pass.

**What you already have:**

- **Exceptions as contracts (ch02.it03):** a function raises a specific built-in exception, such as `ValueError`, to say "you broke my rules."
- **A package with `pyproject.toml` (ch02.it06):** your code lives under `src/`, and `python -m pip install -e .` makes it importable.

In ch00.it06 you used `assert` to state what you expected and read tracebacks from the bottom up. This unit keeps both habits and adds a tool that runs many such checks for you.

**When to use this procedure:** whenever you can say what a function should return, or which error it should raise, for a particular input.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| Test discovery and plain `assert` | pytest finds your test functions by their names and reports each failed `assert` |
| Arrange-act-assert | set up the inputs, call the function once, check the outcome |
| `pytest.raises` | a check that passes only if a certain error happens |

**Setup.** Use this layout:

```text
gradebook/
├── pyproject.toml
├── src/
│   └── gradebook/
│       ├── __init__.py      (empty file)
│       └── scores.py
└── tests/
    └── test_scores.py
```

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "gradebook"
version = "0.1.0"
```

With your virtual environment active, from inside `gradebook/`:

```bash
python -m pip install pytest
python -m pip install -e .
python -m pytest -v
```

The last command runs the tests. `-v` (verbose) prints one line per test. Until you write a test, it reports that nothing was collected.

---

> [!question] Entry Prediction  
> This function is clearly wrong: it always returns `0.0`. The file is named `test_entry.py`. What will `python -m pytest -v test_entry.py` report?
>
> 
>
```python
def average(scores: list[int]) -> float:
    return 0.0


def test_average() -> None:
    average([80, 90]) == 85.0


def check_average() -> None:
    assert average([80, 90]) == 85.0
```

> [!check]- Answer & Why  
> It reports **1 passed**.
>
> - `test_average` has no `assert`. Python computes `0.0 == 85.0`, gets `False`, and throws the value away. No error is raised, so pytest counts a pass.
> - `check_average` has a correct `assert`, but its name does not start with `test`, so pytest never runs it.
>
> A green result can mean "nothing was checked." This is why you need to see a test fail before you trust it.

---

### Conceptual Why + Worked Example

#### How pytest finds and judges tests

By default, pytest **collects** (finds and lists to run) tests like this:

1. It looks for files named `test_*.py` or `*_test.py`.
2. Inside them, it takes functions whose names start with `test`. Write `test_` and then describe the behavior.
3. It calls each one. If the function finishes without an exception, it **passes**. If any exception escapes, including `AssertionError`, it **fails**.

You never call the test functions yourself. In a test file, pytest also rewrites each `assert` behind the scenes so that a failure shows the values on both sides. That is why a plain `assert` is enough.

#### The procedure

```mermaid
flowchart TD
    A["Read the spec and list each promise"] --> B["Write one test per promise"]
    B --> C["Run against a stub or unfinished code"]
    C --> D{"Has each test failed<br/>for the expected reason?"}
    D -- "No" --> E["Fix the test, or break the code<br/>on purpose"]
    E --> C
    D -- "Yes" --> F["Write or fix the code"]
    F --> G{"All tests pass?"}
    G -- "No: read the E lines" --> F
    G -- "Yes" --> H["Conclusion: the tried cases work"]
```

A **stub** is a placeholder function with the right header and a deliberately useless body.

#### Step 1: Read the spec and list its promises

> `curve(scores, bonus)` returns a **new** list with each score raised by `bonus`, capped at 100. It does not change `scores`. It raises `ValueError` if `bonus` is negative.

That is three promises: the right values, an untouched input, and a rejected bad bonus.

#### Step 2: Write the tests

Each test follows **arrange-act-assert**:

- **Arrange:** create the inputs.
- **Act:** call the function being tested.
- **Assert:** check what happened.

This shape keeps each test about one behavior, so a failure's name tells you which promise broke.

```python
# tests/test_scores.py
import pytest

from gradebook.scores import curve

def test_curve_adds_bonus_and_caps_at_100() -> None:
    # Arrange
    scores = [70, 95]
    # Act
    result = curve(scores, 10)
    # Assert
    assert result == [80, 100]      # 95 + 10 tests the cap

def test_curve_leaves_input_unchanged() -> None:
    scores = [70, 95]               # arrange
    curve(scores, 10)               # act
    assert scores == [70, 95]       # assert on the INPUT

def test_curve_rejects_negative_bonus() -> None:
    with pytest.raises(ValueError):  # assert: this block must raise
        curve([70, 95], -1)          # act
```

`pytest.raises` uses a `with` block, the same indented form you used for files. It has three possible outcomes:

| What the code in the block does | Test result |
| --- | --- |
| Raises `ValueError` | passes |
| Raises nothing | fails: `DID NOT RAISE` |
| Raises a different type, such as `TypeError` | fails, showing that error's traceback |

#### Step 3: Run against a stub

```python
# src/gradebook/scores.py
def curve(scores: list[int], bonus: int) -> list[int]:
    return []
```

The result is **2 failed, 1 passed**. The input-unchanged test passed, because a function that does nothing also changes nothing. We have not yet seen that test catch anything.

#### Step 4: A first attempt, and reading the diff

```python
def curve(scores: list[int], bonus: int) -> list[int]:
    if bonus < 0:
        raise ValueError(f"bonus must be >= 0, got {bonus}")
    for i, score in enumerate(scores):
        scores[i] = score + bonus        # flaw: overwrites the input
    return scores                        # flaw: no cap
```

Trimmed output (wording varies a little between pytest versions):

```text
    def test_curve_adds_bonus_and_caps_at_100() -> None:
        ...
>       assert result == [80, 100]
E       assert [80, 105] == [80, 100]
E         At index 1 diff: 105 != 100

tests/test_scores.py:12: AssertionError
```

A **diff** is a report of where two values differ. Read it in this order:

| Part | What it tells you |
| --- | --- |
| Test name above the block | which promise broke |
| `>` line | which statement failed |
| First `E` line | the two actual values, in the order you wrote them |
| Later `E` lines | the first position where they differ |
| `file:line` at the bottom | where to look |

Here the left side is your result and the right side is your expectation, only because you wrote the `assert` in that order. Index 1 holds 105, so **the cap is missing**.

The second failure is `assert [80, 105] == [70, 95]`: the input was changed. That is aliasing and mutation, and the input test has now proved it can catch it.

#### Step 5: Fix the code

`min(a, b)` is a built-in that returns the smaller of two values, so `min(x, 100)` caps `x`.

```python
def curve(scores: list[int], bonus: int) -> list[int]:
    if bonus < 0:
        raise ValueError(f"bonus must be >= 0, got {bonus}")
    return [min(score + bonus, 100) for score in scores]   # new list, capped
```

All 3 pass. Look at the history:

| Test | Stub | First attempt | Final |
| --- | --- | --- | --- |
| adds and caps | **fail** | **fail** | pass |
| input unchanged | pass | **fail** | pass |
| rejects negative | **fail** | pass | pass |

Every test has failed at least once, for the reason it was written to detect.

---

### Faded Example

This one is about **shape**. Recall that a grid's shape is (rows, columns).

> `row_means(grid)` returns one mean per **row**. It raises `ValueError` if any row is empty.

NumPy arrays come later in the course, so the grid here is a list of lists. The habit of predicting the output's size before running is the same.

> [!question] Part A: Predict the diff  
> Someone wrote this version. `zip(*grid)` regroups the values by column.
>
> 
>
```python
def row_means(grid: list[list[int]]) -> list[float]:
    return [sum(col) / len(col) for col in zip(*grid)]
```
>
> A test does `assert row_means([[1, 2, 3], [5, 6, 7]]) == [2.0, 6.0]`. What is on the left side of the failure, and how many items does it have?

> [!check]- Answer & Why
>
> 
>
```text
E       assert [3.0, 4.0, 5.0] == [2.0, 6.0]
E         At index 0 diff: 3.0 != 2.0
E         Left contains one more item: 5.0
```
>
> The input has shape (2, 3). One mean per row gives **2** values. Getting **3** means the code averaged the columns. When lengths differ, check which direction you looped before checking any arithmetic.
>
> On a square grid both versions return the same number of items, so the length would give no clue.

> [!question] Part B: Fill the seven blanks  
> Type the whole thing into files, replacing each `______`.
>
> 
>
```python
def test_row_means_gives_one_value_per_row() -> None:
    grid = [[1, 2, 3], [5, 6, 7]]      # shape (2, 3)
    result = ______                    # 1: act
    assert ______                      # 2: check the size
    assert ______                      # 3: check the values


def test_row_means_rejects_empty_row() -> None:
    ______:                            # 4
        row_means([[1, 2], []])
```
>
> 
>
```python
def row_means(grid: list[list[int]]) -> list[float]:
    for row in grid:
        if ______:                     # 5
            ______                     # 6
    return [______ for row in grid]    # 7
```

> [!check]- Answer & Why
>
> 1. `row_means(grid)`
> 2. `len(result) == 2`, because there are 2 rows. A size check fails with a clear message about shape.
> 3. `result == [2.0, 6.0]`. These divisions are exact, so `==` is safe here.
> 4. `with pytest.raises(ValueError)`
> 5. `len(row) == 0`
> 6. `raise ValueError("row must not be empty")`
> 7. `sum(row) / len(row)`
>
> Without blanks 5 and 6, the empty row would cause `ZeroDivisionError`. That is a different type from the one the spec promises, so the `pytest.raises(ValueError)` test would still fail.
>
> Remember `import pytest` at the top of the test file, and import `row_means` from the module where you saved it.

---

### Boundary Conditions & Failure Modes

#### Passing tests cover only what was tried

This function is nonsense, yet it passes all three `curve` tests:

```python
def curve(scores: list[int], bonus: int) -> list[int]:
    if bonus < 0:
        raise ValueError("bonus must be >= 0")
    return [80, 100]        # ignores both inputs
```

Adding a test with `curve([10, 20], 5) == [15, 25]` exposes this impostor. Another could still satisfy every listed case and fail on the next one. Tests can show that a bug **exists**. A finite set of passing tests cannot show that **no** bug exists.

#### Other ways the procedure breaks

| Failure | Why it happens | Remedy |
| --- | --- | --- |
| `assert 0.1 + 0.2 == 0.3` fails | floating-point values are approximations | `assert abs(result - 0.3) < 1e-9` |
| `pytest.raises(Exception)` passes unexpectedly | almost any mistake counts, including a misspelled name | name the exact type |
| Lines after the raising call never run | the exception leaves the `with` block at once | keep only the call inside the block |
| Right type, wrong reason | another check raised the same type | add `match="bonus"` to require that text in the message |
| `ModuleNotFoundError` while collecting | the package is not installed in this environment | activate it, then `python -m pip install -e .` |
| Expected value copied from your function's output | the test now agrees with any bug | work out expected values from the spec by hand |

`match` treats characters such as `.`, `(` and `[` specially, so use plain words with it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit 1: From a blank file  
> Close this unit's examples. In a new module and a new test file, write tests first and then code.
>
> > `restock(stock, item, amount)` takes a `dict[str, int]`, a `str` and an `int`. It returns a **new** dictionary in which the count for `item` is raised by `amount`. A missing item starts at 0. The original dictionary is not changed. It raises `ValueError` if `amount` is 0 or less.
>
> Requirements:
>
> 1. Write four tests, one for each behavior: existing item, missing item, unchanged input, bad amount.
> 2. Run them against a stub that returns `{}`.
> 3. For any test that passed against the stub, break your code on purpose until it fails.
> 4. Make all four pass.

> [!check]- Answer & Why
>
> 
>
```python
# tests/test_stock.py
import pytest

from gradebook.stock import restock


def test_restock_adds_to_existing_item() -> None:
    stock = {"pen": 3}
    result = restock(stock, "pen", 2)
    assert result == {"pen": 5}


def test_restock_starts_missing_item_at_zero() -> None:
    result = restock({"pen": 3}, "ink", 4)
    assert result == {"pen": 3, "ink": 4}


def test_restock_leaves_input_unchanged() -> None:
    stock = {"pen": 3}
    restock(stock, "pen", 2)
    assert stock == {"pen": 3}


def test_restock_rejects_zero_amount() -> None:
    with pytest.raises(ValueError):
        restock({"pen": 3}, "pen", 0)
```
>
> 
>
```python
# src/gradebook/stock.py
def restock(stock: dict[str, int], item: str, amount: int) -> dict[str, int]:
    if amount <= 0:
        raise ValueError(f"amount must be > 0, got {amount}")
    updated = dict(stock)                            # copy
    updated[item] = updated.get(item, 0) + amount    # missing starts at 0
    return updated
```
>
> **Why:** the unchanged-input test passes against the stub. Replacing `updated = dict(stock)` with `updated = stock` makes it fail, which shows it can detect aliasing. A shallow copy is enough because the values are integers, which are immutable. Testing with 0 checks the exact boundary in "0 or less".

> [!question] Exit 2: Transfer, green tests with a bug report  
> The spec: `column(grid, col)` returns the values in column `col`, top to bottom. It raises `IndexError` unless `0 <= col < number of columns`. The grid has at least one row, and all rows are the same length.
>
> A colleague's tests both pass, but users report wrong results.
>
> 
>
```python
import pytest


def column(grid: list[list[int]], col: int) -> list[int]:
    return grid[col]


def test_column() -> None:
    grid = [[1, 2], [2, 4]]
    assert column(grid, 1) == [2, 4]


def test_column_rejects_bad_index() -> None:
    with pytest.raises(Exception):
        colum([[1, 2]], 5)
```
>
> Explain why each test is green. Rewrite both so they **fail** on this code, predict each failure, and then fix the function.

> [!check]- Answer & Why  
> **Test 1** uses a grid that reads the same across and down: row 1 and column 1 are both `[2, 4]`.
>
> **Test 2** misspells `column` as `colum`. That raises `NameError`, which counts as an `Exception`. The real function was never called.
>
> 
>
```python
def test_column_reads_down_not_across() -> None:
    grid = [[1, 2, 3], [4, 5, 6]]              # shape (2, 3)
    assert column(grid, 1) == [2, 5]


def test_column_rejects_index_past_last_column() -> None:
    grid = [[1, 2], [3, 4], [5, 6]]            # shape (3, 2)
    with pytest.raises(IndexError):
        column(grid, 2)
```
>
> Predicted failures on the old code:
>
> - `[4, 5, 6] == [2, 5]`: a row came back, with length 3 instead of 2.
> - `DID NOT RAISE IndexError`: there is no column 2, but there is a row 2.
>
> The shape (3, 2) matters. With a one-row grid, `grid[2]` would raise `IndexError` by accident and the broken code would pass.
>
> 
>
```python
def column(grid: list[list[int]], col: int) -> list[int]:
    n_cols = len(grid[0])
    if col < 0 or col >= n_cols:
        raise IndexError(f"col {col} is outside 0..{n_cols - 1}")
    return [row[col] for row in grid]
```
>
> The `col < 0` check is needed because Python accepts `row[-1]` and returns the last item without any error.

---

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| can state an input and its expected output | write an arrange-act-assert test |
| read "raises X if..." in a spec | use `with pytest.raises(X):` |
| read "does not change the input" | assert on the input after the call |
| see a new test pass at once | break the code and confirm the test fails |
| see a length difference in a diff | check shape and loop direction first |

**Type this from memory**

```python
import pytest

def test_behavior() -> None:
    data = ...                  # arrange
    result = func(data)         # act
    assert result == ...        # assert

def test_rejects_bad_input() -> None:
    with pytest.raises(ValueError):
        func(...)
```

**Invariants**

- Test file names match `test_*.py` or `*_test.py`, and test function names start with `test`.
- No exception means pass, even if nothing was checked.
- Green means the tried cases work, and nothing more.

**Common traps:** a comparison without `assert`, a test name pytest does not collect, an exception type that is too broad, and test data where the right and wrong answers look the same.
