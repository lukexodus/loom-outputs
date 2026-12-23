## Context Managers and Guaranteed Cleanup

### Advance Organizer

**Goal.** By the end, you can write a resource manager in two ways, from a blank file, and predict what runs when the code using it raises an exception.

**Plain-word vocabulary**

- A **resource** is anything you take and must give back: an open file, a network connection, or a setting you changed temporarily.
- **Cleanup** is the giving back: close, disconnect, restore, delete the half-finished output.
- A **context manager** is an object that knows how to set something up and how to clean it up. Python's `with` statement drives it.
- A **process** is one running program, such as the one started by `python file.py`.

**Refreshers**

- **Generators:** `yield` pauses a function's frame, and the frame can be resumed later from that line.
- **Decorators:** `@name` above a function passes that function to `name` and rebinds it to the result.
- **Exceptions:** `finally` runs whether the `try` block succeeds or raises.

**When to use this.** Use it when you write "do X, work, then undo X", and the undo must happen even if the work fails.

In the Log Summarizer you read a file inside a `with` block. This unit shows what that block was doing for you.

### Entry Prediction

> [!question] What does this print?  
> `@contextmanager` turns a generator function into something `with` can use.
>
> 
>
```python
from collections.abc import Generator
from contextlib import contextmanager


@contextmanager
def session() -> Generator[None, None, None]:
    print("open")
    yield
    print("close")


try:
    with session():
        print("work")
        raise ValueError("boom")
except ValueError:
    print("caught")
```
>
> Write down your lines before opening the answer.

> [!check]- Answer & Why
>
> 
>
```text
open
work
caught
```
>
> **`close` never prints.** When the body raises, Python re-raises that exception *inside the generator, at the `yield` line*. Nothing there handles it, so it leaves the function immediately, and the line after `yield` is skipped.
>
> The decorator does not add a `finally` for you. You must write it.

### Conceptual Why + Worked Example

#### Step 0: the problem

```python
def write_total_unsafe(path: str, raw: list[str]) -> None:
    out = open(path, "w", encoding="utf-8")
    total = sum(int(s) for s in raw)   # int("x") raises here
    out.write(f"{total}\n")
    out.close()                        # skipped if anything above raised
```

You can repair this with `try/finally`:

```python
out = open(path, "w", encoding="utf-8")
try:
    out.write(f"{sum(int(s) for s in raw)}\n")
finally:
    out.close()
```

This works, but every caller has to remember it. A context manager writes the cleanup **once**, next to the setup, and every `with` gets it:

```python
with open(path, "w", encoding="utf-8") as out:
    out.write(f"{sum(int(s) for s in raw)}\n")
```

#### The protocol: `__enter__` and `__exit__`

Just as `len(x)` calls `x.__len__()`, the `with` statement calls two special methods.

- `__enter__` runs first. Its return value is what `as name` binds.
- `__exit__` runs when the body is left. It receives three values describing the exception, or three `None`s if there was none.

```mermaid
flowchart TD
    A["Call __enter__"] -->|"it raises"| X["__exit__ is NOT called<br/>exception travels outward"]
    A -->|"it returns"| B["Bind the as-name, run the body"]
    B -->|"end, return, break, continue"| C["__exit__(None, None, None)"]
    B -->|"raises"| D["__exit__(type, exception, traceback)"]
    C --> E["Carry on as planned"]
    D -->|"returns False or None"| F["Same exception keeps travelling"]
    D -->|"returns True"| G["Exception is swallowed<br/>continue after the with block"]
```

"Swallowed" means the exception disappears and no caller ever learns of it.

#### Worked example: both forms in one module

Save this as `cleanup.py`. Each resource only records events in a list, so you can see the exact order.

```python
"""Two ways to write a context manager."""

from collections.abc import Generator
from contextlib import contextmanager
from types import TracebackType
from typing import Self

class Tracked:
    """Class form: record when a named resource opens and closes."""

    def __init__(self, name: str, log: list[str]) -> None:
        self.name = name
        self.log = log                       # store only; acquire nothing yet

    def __enter__(self) -> Self:             # Self = "this object's own type"
        self.log.append(f"open {self.name}")
        return self                          # becomes the as-name

    def __exit__(
        self,
        exc_type: type[BaseException] | None,   # e.g. the class ValueError
        exc: BaseException | None,              # the exception object
        tb: TracebackType | None,               # where it happened
    ) -> None:                                  # None means: never swallow
        outcome = "ok" if exc_type is None else exc_type.__name__
        self.log.append(f"close {self.name} ({outcome})")

@contextmanager
def tracked(name: str, log: list[str]) -> Generator[str, None, None]:
    """Generator form of the same idea."""
    log.append(f"open {name}")       # plays the role of __enter__
    try:
        yield name                   # value for as-name; body runs during this pause
    finally:
        log.append(f"close {name}")  # plays the role of __exit__

def demo(log: list[str]) -> None:
    with Tracked("db", log), tracked("file", log):
        log.append("body")
        raise ValueError("bad row")

if __name__ == "__main__":
    events: list[str] = []
    try:
        demo(events)
    except ValueError as err:
        events.append(f"caught {err}")
    print("\n".join(events))
```

Two annotation notes:

- `BaseException` is the root of all exception types. It includes `KeyboardInterrupt` (Ctrl+C), which is not a subclass of `Exception`.
- In `Generator[str, None, None]`, the first slot is the type you `yield`. The other two (values sent in, final return value) are `None` here.

Run `python cleanup.py`:

```text
open db
open file
body
close file
close db (ValueError)
caught bad row
```

#### Why that order: cleanup on failure

`with a, b:` means the same as `with a:` containing `with b:`. Cleanup runs in **reverse order of setup**, because a later resource may depend on an earlier one.

| Step | What happens | Open afterwards |
| --- | --- | --- |
| 1 | `Tracked.__enter__` | db |
| 2 | `tracked` runs up to `yield` | db, file |
| 3 | body raises `ValueError` | db, file |
| 4 | `file` resumes at `yield`; its `finally` runs | db |
| 5 | `db.__exit__(ValueError, ...)` | nothing |
| 6 | `except` in the caller handles it | nothing |

Cleanup happens **before** the caller's `except` runs.

#### Second worked example: clean up differently on failure

A crash halfway through writing a report should not leave a partial report behind. Save this as `report.py`. A `Path` is the standard library's object for a file location (`tmp_path` is one), and `.unlink()` deletes the file.

```python
from collections.abc import Generator
from contextlib import contextmanager
from pathlib import Path
from typing import TextIO                 # the type of an open text file

@contextmanager
def discard_on_error(path: Path) -> Generator[TextIO, None, None]:
    out = path.open("w", encoding="utf-8")  # if this fails, nothing to undo
    try:
        with out:                           # the file closes itself
            yield out
    except BaseException:
        path.unlink()                       # delete only after closing
        raise                               # cleanup must not hide the failure

def write_levels(path: Path, lines: list[str]) -> None:
    with discard_on_error(path) as out:
        for line in lines:
            parts = line.split()
            if not parts:
                raise ValueError("blank log line")
            out.write(parts[0] + "\n")
```

And `test_report.py`:

```python
from pathlib import Path

import pytest

from report import write_levels

def test_success_keeps_the_report(tmp_path: Path) -> None:
    target = tmp_path / "levels.txt"
    write_levels(target, ["INFO start", "ERROR disk full"])
    assert target.read_text(encoding="utf-8") == "INFO\nERROR\n"

def test_failure_leaves_no_partial_report(tmp_path: Path) -> None:
    target = tmp_path / "levels.txt"
    with pytest.raises(ValueError, match="blank log line"):
        write_levels(target, ["INFO start", ""])
    assert not target.exists()
```

**Limit of this design:** opening with `"w"` erases any older report at that path, and a failure then deletes the file. If the old report matters, write to a different temporary path and replace the original only after success.

#### Misconception: "`with` is only for files"

`with` works with *any* object that follows the protocol. Here the thing to "clean up" is a running stopwatch:

```python
import time
from collections.abc import Generator
from contextlib import contextmanager

@contextmanager
def timed(label: str, seconds: dict[str, float]) -> Generator[None, None, None]:
    start = time.perf_counter()
    try:
        yield
    finally:
        seconds[label] = time.perf_counter() - start
```

`with timed("parse", results):` records the duration even when the timed code fails.

### Faded Example

> [!question] Temporarily override a setting  
> Change one dictionary entry for the length of a block, then put things back exactly as they were. "Exactly" includes removing a key that did not exist before. Fill in blanks 1 to 5.
>
> 
>
```python
from collections.abc import Generator
from contextlib import contextmanager
from types import TracebackType


@contextmanager
def override(
    settings: dict[str, str], key: str, value: str
) -> Generator[None, None, None]:
    existed = key in settings
    old = settings.get(key, "")
    settings[key] = value
    ____:                        # 1
        ____                     # 2
    ____:                        # 3
        if existed:
            settings[key] = old
        else:
            ____                 # 4


class Override:
    def __init__(self, settings: dict[str, str], key: str, value: str) -> None:
        self.settings = settings
        self.key = key
        self.value = value

    def __enter__(self) -> None:
        self.existed = self.key in self.settings
        self.old = self.settings.get(self.key, "")
        self.settings[self.key] = self.value

    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc: BaseException | None,
        tb: TracebackType | None,
    ) -> None:
        ____                     # 5 (several lines)
```

> [!check]- Answer & Why
>
> 1. `try`
> 2. `yield`
> 3. `finally`
> 4. `settings.pop(key, None)`
> 5. 
>
   ```python
   if self.existed:
       self.settings[self.key] = self.old
   else:
       self.settings.pop(self.key, None)
   ```
>
> **Why `try/finally` around `yield`:** restoring must happen after both success and failure.
>
> **Why `pop(key, None)` and not `del`:** the body might already have removed the key. `del` would then raise `KeyError` during cleanup.
>
> **Why record `existed`:** an empty string can be a real value, so `old == ""` cannot tell you whether the key was there.
>
> **Why the class saves state in `__enter__`:** the value to restore is the one present when the block starts, which may differ from the value present when the object was built.

### Boundary Conditions & Failure Modes

#### 1. `__enter__` fails partway

If `__enter__` raises, **its own `__exit__` does not run**. Suppose `__enter__` opens file A, then fails to open file B. A must be released inside `__enter__`, with its own `try`. Managers that were *already entered* earlier are still cleaned up.

#### 2. A lazy pipeline outlives the `with`

```python
def read_lines(path: Path) -> Iterator[str]:          # broken
    with path.open(encoding="utf-8") as f:
        return (line.strip() for line in f)           # nothing has been read yet
```

`return` leaves the block, so the file closes. Consuming the result raises `ValueError: I/O operation on closed file`.

```python
def read_lines(path: Path) -> Iterator[str]:          # works
    with path.open(encoding="utf-8") as f:
        for line in f:
            yield line.strip()                        # pauses inside the with
```

The trade-off: the file now stays open until the generator is exhausted, closed, or discarded by Python. If a consumer stops early and keeps the generator, the file stays open.

(`Iterator` comes from `collections.abc`.)

#### 3. Cleanup itself goes wrong

| Mistake | Result |
| --- | --- |
| `__exit__` or `finally` raises | The new exception replaces the original in flight. The original appears above it in the traceback, under "During handling of the above exception, another exception occurred". |
| `__exit__` returns `True` by accident | The failure vanishes silently. |
| `except Exception: pass` around `yield` | Same: the failure vanishes. |
| `return` inside `finally` | Discards the exception. Python 3.14 and later warn about this. |
| A generator manager yields zero times or twice | `RuntimeError`. It must yield exactly once. |
| Reusing one `@contextmanager` object in a second `with` | Raises an error. Call the function again to get a fresh one. |

#### 4. When cleanup does not run at all

| How execution stops | Cleanup runs? |
| --- | --- |
| Exception, `return`, `break`, `continue` | Yes |
| Ctrl+C (raises `KeyboardInterrupt`) | Normally yes. An interrupt landing exactly between setup and `try` can slip through. |
| `sys.exit()` (raises `SystemExit`) | Yes |
| `os._exit()` | **No** |
| Forced kill (`kill -9`, Task Manager "End task"), power loss | **No** |
| `SIGTERM`, a "please stop" message from the operating system, with Python's default handling | **No** |
| The body loops forever | Never reached |

So "guaranteed" means *guaranteed while Python keeps control of the process*. A partial report can still survive a power cut.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above first. Type everything from memory.

> [!question] 1. Blank-file build: `grid_guard.py`  
> A grid is a `list[list[int]]`. Write **both** `restore_on_failure(grid)` (generator form) and `RestoreOnFailure(grid)` (class form).
>
> Requirements:
>
> - The as-name is the grid itself.
> - On success, changes stay.
> - On any exception, the grid's shape and values return to their starting state, and the exception still reaches the caller.
> - Other names bound to the same outer list must see the restored data.
>
> Then write `test_grid_guard.py`, using `pytest.mark.parametrize` to run the same success and failure tests against both forms. Run `pytest`, your type checker, and `ruff check`.

> [!check]- Answer & Why  
> `grid_guard.py`:
>
> 
>
```python
from collections.abc import Generator
from contextlib import contextmanager
from types import TracebackType

Grid = list[list[int]]


def copy_grid(grid: Grid) -> Grid:
    return [row.copy() for row in grid]


@contextmanager
def restore_on_failure(grid: Grid) -> Generator[Grid, None, None]:
    snapshot = copy_grid(grid)
    try:
        yield grid
    except BaseException:
        grid[:] = snapshot
        raise


class RestoreOnFailure:
    def __init__(self, grid: Grid) -> None:
        self.grid = grid

    def __enter__(self) -> Grid:
        self.snapshot = copy_grid(self.grid)
        return self.grid

    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc: BaseException | None,
        tb: TracebackType | None,
    ) -> None:
        if exc_type is not None:
            self.grid[:] = self.snapshot
```
>
> `test_grid_guard.py` (`AbstractContextManager[Grid]` is the type for "usable with `with`, and the as-value is a `Grid`"):
>
> 
>
```python
from collections.abc import Callable
from contextlib import AbstractContextManager

import pytest

from grid_guard import Grid, RestoreOnFailure, restore_on_failure

Factory = Callable[[Grid], AbstractContextManager[Grid]]


@pytest.mark.parametrize("guard", [restore_on_failure, RestoreOnFailure])
def test_success_keeps_changes(guard: Factory) -> None:
    grid = [[1, 2, 3], [4, 5, 6]]
    with guard(grid) as g:
        g[1][2] = 60
    assert grid == [[1, 2, 3], [4, 5, 60]]


@pytest.mark.parametrize("guard", [restore_on_failure, RestoreOnFailure])
def test_failure_restores_values_and_shape(guard: Factory) -> None:
    grid = [[1, 2, 3], [4, 5, 6]]
    alias = grid
    with pytest.raises(KeyError), guard(grid) as g:
        g[0].append(99)
        g.append([0, 0, 0])
        raise KeyError("x")
    assert alias == [[1, 2, 3], [4, 5, 6]]
```
>
> **Why `grid[:] = snapshot`:** it replaces the contents of the existing outer list. Writing `grid = snapshot` would only rebind a local name, and the caller would see no change.
>
> **Why copy each row:** the next question shows what happens otherwise.
>
> **Note:** inner rows are replaced by copies on restore, so a name bound directly to an old row (`first = grid[0]`) still sees the modified row. To preserve row identity too, save the original row objects and restore each one's contents in place.

> [!question] 2. Shape debugging  
> Someone wrote `snapshot = grid[:]` in place of `copy_grid(grid)`. The starting grid has shape (2, 3). The body does this, then raises:
>
> 
>
```python
g[0].append(99)
g.append([0, 0, 0])
```
>
> After restoring, how many rows are there, and how long is each? Which of the two mutations was undone, and why?

> [!check]- Answer & Why  
> The grid is `[[1, 2, 3, 99], [4, 5, 6]]`: 2 rows, of lengths **4 and 3**. It is no longer a rectangle.
>
> `grid[:]` is a shallow copy. It makes a new outer list that holds the **same row objects**.
>
> - Appending a row changed only the outer list, so restoring undid it.
> - Appending `99` changed a shared row object, so the snapshot "changed" with it.
>
> A row count check alone would pass here. Check every row: `all(len(row) == 3 for row in grid)`.

> [!question] 3. Transfer: a failure during setup  
> `Broken.__enter__` raises `OSError("no connection")`. What is in `log` at the end?
>
> 
>
```python
log: list[str] = []
try:
    with Tracked("a", log), tracked("b", log), Broken():
        log.append("body")
except OSError as err:
    log.append(f"caught {err}")
```

> [!check]- Answer & Why
>
> 
>
```python
["open a", "open b", "close b", "close a (OSError)", "caught no connection"]
```
>
> - `"body"` is absent because setup never finished.
> - `Broken.__exit__` does not run because its `__enter__` did not succeed.
> - `b` and `a` were already entered, so both are cleaned up, newest first.
> - `b` records no outcome because its generator form only logs the name.

### Retention Anchors

**Skeletons to type from memory**

```python
@contextmanager
def manage() -> Generator[Thing, None, None]:
    thing = acquire()
    try:
        yield thing
    finally:
        release(thing)
```

```python
def __enter__(self) -> Self: ...

def __exit__(
    self,
    exc_type: type[BaseException] | None,
    exc: BaseException | None,
    tb: TracebackType | None,
) -> None: ...
```

**Decision triggers**

- "I must undo this afterwards" → context manager.
- A short setup and teardown pair → `@contextmanager`.
- The manager holds state or needs other methods → class.
- Different action on failure → `except BaseException:` with cleanup, then `raise`.

**Invariants**

- A successful `__enter__` is matched by `__exit__`, as long as Python keeps control and the body eventually ends.
- Cleanup runs in reverse order of setup.
- Exceptions keep travelling unless you deliberately swallow them.

**Error traps**

- `yield` without `try/finally`
- Expecting `__exit__` after a failed `__enter__`
- Returning a lazy iterator out of a `with` block
- Taking a shallow snapshot of nested data
- Assuming cleanup survives a forced kill
