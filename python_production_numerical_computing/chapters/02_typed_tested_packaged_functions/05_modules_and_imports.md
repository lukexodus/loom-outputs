## Modules and Imports

### Advance Organizer

**Where this fits:** typed signatures → validation and exceptions → decorators → **splitting code across files** → an installable package (next unit).

**The problem it solves:** you wrote a useful function in one script and want it in a second script. Copying it gives you two versions that drift apart. You want one definition, used from many files, without the first script's printing or demo code firing by surprise.

**Refreshers**

- **ch02.it01:** a function signature states parameter names, types, defaults and which arguments must be passed by keyword.
- **ch00.it07:** `import` makes a library usable in your file, and `python -m pip install` puts third-party libraries into the active virtual environment.

**Setup:** create a folder named `modules_lab`, save the files there, and run commands from inside it. The examples assume Python 3.10 or newer. A folder called `__pycache__` may appear after an import. It holds Python's saved translation of your files, and you can ignore it.

> [!question] Entry Prediction  
> Write down the exact output of `python main.py`, in order, before reading on.
>
> 
>
```python
# greet.py
print("A: greet.py starts")

def hello(name: str) -> str:
    return f"Hello, {name}"

print("B: greet.py ends")
```
>
> 
>
```python
# main.py
print("C: before import")
import greet
import greet
print("D: after imports")
print(greet.hello("Ana"))
```

> [!check]- Answer & Why
>
> 
>
```text
C: before import
A: greet.py starts
B: greet.py ends
D: after imports
Hello, Ana
```
>
> The first `import greet` pauses `main.py`, runs `greet.py` from top to bottom, then returns. The second finds `greet` already loaded and runs nothing. `hello` prints nothing while the file loads, because `def` only creates the function.

### Intuition to Formalism (Concreteness Fading)

Three terms you need first:

- A **module** is what Python creates when it loads a `.py` file. The file `stats.py` becomes the module `stats`.
- A **namespace** is a private table that maps names to objects, much like a dictionary. Each module has its own.
- `__name__` is a name Python creates in every module. The two underscores on each side are read "dunder" (double underscore).

#### Worked Example: split one script into two modules

**Starting point.** One file does everything:

```python
# report_all.py
def mean(values: list[float]) -> float:
    if not values:
        raise ValueError("mean() needs at least one value")
    return sum(values) / len(values)

scores = [70.0, 80.0, 90.0]
print(f"mean = {mean(scores)}")
```

If another file imports `report_all` to get `mean`, the last two lines run too, and `mean = 80.0` appears uninvited.

**Step 1: move the reusable part into its own file.** *Why:* other files can then load the function without loading this particular report.

**Step 2: put the "do something" lines inside `main()`.** *Why:* defining a function does not run it, so loading the file stays quiet.

**Step 3: call `main()` only under a guard.** *Why:* the file can then check itself when you launch it, and stay silent when another file imports it.

```python
# stats.py
def mean(values: list[float]) -> float:
    if not values:
        raise ValueError("mean() needs at least one value")
    return sum(values) / len(values)

def main() -> None:
    assert mean([2.0, 4.0]) == 3.0
    print("stats self-check passed")

if __name__ == "__main__":
    main()
```

```python
# report.py
import stats

def main() -> None:
    scores = [70.0, 80.0, 90.0]
    print(f"mean = {stats.mean(scores)}")

if __name__ == "__main__":
    main()
```

| Command | Output | Reason |
| --- | --- | --- |
| `python stats.py` | `stats self-check passed` | `stats.py` is the launched file, so its guard is true |
| `python report.py` | `mean = 80.0` | `stats.py` is only imported, so its guard is false |

#### Trace of `python report.py`

| Order | File running (`__name__`) | Line | Effect |
| --- | --- | --- | --- |
| 1 | `report.py` (`"__main__"`) | `import stats` | `stats` not loaded yet, so `report.py` pauses |
| 2 | `stats.py` (`"stats"`) | `def mean` | creates `mean` in `stats` |
| 3 | `stats.py` | `def main` | creates `main` in `stats` |
| 4 | `stats.py` | guard | `"stats" == "__main__"` is `False`, so skip |
| 5 | `report.py` | import finishes | creates the name `stats` in `report.py` |
| 6 | `report.py` | `def main` | creates a *different* `main` |
| 7 | `report.py` | guard | `True`, so call `main()` |
| 8 | `report.py` | `stats.mean(scores)` | prints `mean = 80.0` |

Both files define `main`, and they do not collide, because each lives in its own namespace.

```mermaid
flowchart LR
    subgraph R["module __main__ (report.py)"]
        rn["__name__ is '__main__'"]
        rs["stats"]
        rm["main"]
    end
    subgraph S["module stats (stats.py)"]
        sn["__name__ is 'stats'"]
        me["mean"]
        sm["main"]
    end
    rs -->|"refers to"| S
```

The dot in `stats.mean` means "look up `mean` in the namespace of `stats`."

#### The general rules

1. Each loaded file is a module with its own namespace.
2. An import does up to three things: **find** the module, **run** it (first time only), **bind** a name in your file.
3. `__name__` is `"__main__"` in the file you launched, and the module's own name in a file you imported.

#### Import forms

| Statement | Name(s) created in your file | How you call |
| --- | --- | --- |
| `import stats` | `stats` | `stats.mean(x)` |
| `import stats as st` | `st` | `st.mean(x)` |
| `from stats import mean` | `mean` | `mean(x)` |
| `from stats import mean as average` | `average` | `average(x)` |
| `from stats import mean, main` | `mean`, `main` | `mean(x)` |
| `from stats import *` | every name not starting with `_` (by default) | `mean(x)` |

Every form runs the **whole** file on first load. `from stats import mean` limits which name you receive, not how much code runs. Avoid `*`: it hides where names came from and can silently replace names you already have.

#### Faded Example

> [!question] Fill the four blanks
>
> 
>
```python
# convert.py
def c_to_f(celsius: float) -> float:
    return celsius * 9 / 5 + 32

def main() -> None:
    assert c_to_f(100.0) == 212.0
    print("convert self-check passed")

if ______ == ______:
    main()
```
>
> 
>
```python
# log_report.py
from ______ import ______

readings = [0.0, 100.0]
print([c_to_f(c) for c in readings])
```
>
> Then predict the output of `python log_report.py`.

> [!check]- Answer & Why  
> The guard is `if __name__ == "__main__":`. The import is `from convert import c_to_f`.
>
> Output: `[32.0, 212.0]`. The self-check message is absent because `__name__` inside `convert.py` is `"convert"`. The call has no `convert.` prefix because `from ... import` created the name `c_to_f` directly.

> [!question] Change the form  
> Rewrite `log_report.py` to use `import convert as cv`. Which two lines change?

> [!check]- Answer & Why
>
> 
>
```python
import convert as cv

readings = [0.0, 100.0]
print([cv.c_to_f(c) for c in readings])
```
>
> The import line and the call change. This form creates only the name `cv`, so a bare `c_to_f(c)` would raise `NameError`.

### First-Principles Mechanism & Misconceptions

#### Why importing has to run code

`def` is a statement that *executes*: it builds a function object and binds a name to it. Until the file has run, there is no `mean` to hand over. The same applies to constants, and to decorators, which run when the `def` beneath them executes, and therefore during import.

```mermaid
flowchart TD
    A["import stats"] --> B{"Is 'stats' in sys.modules?"}
    B -->|yes| F["Bind the name in the importing file"]
    B -->|no| C["Search for the module"]
    C -->|not found| X["ModuleNotFoundError"]
    C -->|found| D["Create empty module and record it in sys.modules"]
    D --> E["Run the file top to bottom inside that module"]
    E --> F
```

`sys.modules` is a dictionary from module names to the modules already loaded. Note that the module is recorded **before** its code runs.

#### Misconception 1: "Importing a module runs none of its code"

> [!question] Predict
>
> 
>
```python
# broken.py
print("loading broken.py")
limit = 10 / 0
```
>
> 
>
```python
# use_broken.py
import broken
print("still here")
```
>
> What does `python use_broken.py` show?

> [!check]- Answer & Why  
> **Refute:** it prints `loading broken.py`, then a traceback ending in `ZeroDivisionError: division by zero`. `still here` never appears.
>
> Reading from the bottom up, the failing line is in `broken.py`, and it was reached from the `import` line in `use_broken.py`.
>
> **Repair:** import means "run this file and give me access to its names." Keep a module's top level to imports, definitions and simple constants. Put actions in `main()`.

#### Misconception 2: "Each import statement re-executes the module"

> [!question] Predict
>
> 
>
```python
# tick.py
print("tick.py running")
```
>
> 
>
```python
# many.py
import tick
import tick

def again() -> None:
    import tick

again()
```
>
> How many lines does `python many.py` print?

> [!check]- Answer & Why  
> **Refute:** one line. All three imports run, but only the first finds `tick` missing from `sys.modules`. The others just bind the name.
>
> **Repair:** an import *statement* executes every time it is reached. The module's *file* executes only on first load. Every importer therefore shares one module object, so a list changed through one importer is changed for all of them (aliasing).

**Where "only once" stops applying:**

- It means once per run of Python. A new `python many.py` starts with no memory of the last run.
- An open REPL session keeps the old module after you edit the file. Restart the REPL to load your changes.
- The launched file is recorded as `__main__`, not under its filename. Importing it by filename loads a second copy.
- If a file raises during its first import, Python discards the half-built module, and a later import tries again.

#### Boundary: your filename can shadow a library

**Shadowing** means your file is found first, hiding the library with the same name. For a module not already loaded, Python searches in this order by default:

| Priority | Place | Example |
| --- | --- | --- |
| 1 | Built into the interpreter itself | `sys` |
| 2 | The folder containing the launched script | your `random.py` |
| 3 | The standard library | the real `random` |
| 4 | Installed libraries of the active environment | `numpy` |

Rows 2 to 4 are folders listed, in search order, in `sys.path`. Row 2 is the **script's** folder, which may differ from the working directory where you typed the command. In a REPL, the current directory is searched instead.

Try this in a **separate** folder named `shadow_lab`:

```python
# random.py
def pick() -> int:
    return 4
```

```python
# dice.py
import random
print(random.randint(1, 6))
```

`python dice.py` fails with an `AttributeError` saying module `random` has no attribute `randint`. Newer Python versions may add a hint about renaming your file.

**Diagnose** with `print(random.__file__)`, which shows the path of the file that was loaded. **Fix** by renaming your file. A local `sys.py` would not shadow `sys`, because built-ins win. Whether some other modules, such as `math`, are built in can vary between installations.

### Contrasting Cases

#### Case A: two import forms after a rebinding

```python
# settings.py
limit = 10
```

```python
# check_settings.py
import settings
from settings import limit

settings.limit = 99
print(settings.limit)   # 99
print(limit)            # 10
```

`settings.limit` looks in the module's namespace each time. `from settings import limit` created a separate name in your file, bound to the object `10`. Rebinding one name does not rebind the other.

#### Case B: the same file, two roles

|  | `python stats.py` | `import stats` |
| --- | --- | --- |
| `__name__` in `stats.py` | `"__main__"` | `"stats"` |
| Top-level code runs | yes | yes, on first load |
| Guarded block runs | yes | no |

The guard does not stop the file from running. It skips only the indented block beneath it.

#### Non-examples: broken guards

| Code | What happens | Why |
| --- | --- | --- |
| `if __name__ == "main":` | Nothing runs, with no error | The value is `"__main__"`, underscores included |
| `if __name__ == __main__:` | `NameError` | Without quotes, `__main__` is read as a variable name |
| `main()` with no guard | Runs on import too | Nothing distinguishes the two roles |

### Exit Check (Unassisted Production)

Close the sections above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> What does Python do on the first `import stats` in a run? What differs on the second?

> [!check]- Answer & Why  
> First: check `sys.modules`, find the file, create a module and record it, run the file inside it, bind the name. Second: the check succeeds, so it only binds the name. This explains why top-level output appears once.

> [!question] 2. Discrimination  
> Give the output of `python app.py`, then of `python tools.py`.
>
> 
>
```python
# tools.py
print("T1", __name__)

def double(x: int) -> int:
    return x * 2

if __name__ == "__main__":
    print("T2", double(4))
```
>
> 
>
```python
# app.py
from tools import double
import tools

print("A1", __name__)
print("A2", double(5), tools.double(6))
```

> [!check]- Answer & Why  
> `python app.py`:
>
> 
>
```text
T1 tools
A1 __main__
A2 10 12
```
>
> `python tools.py`:
>
> 
>
```text
T1 __main__
T2 8
```
>
> `T1` is unguarded, so it runs in both roles, once. `T2` runs only when `tools.py` is launched.

> [!question] 3. Production from two blank files  
> Write `grid.py` and `use_grid.py` with full type annotations.
>
> `grid.py` needs:
>
> - `shape(grid)` returning `(rows, columns)` for a list of lists of integers. It raises `ValueError` for no rows or unequal row lengths.
> - `flat_index(row, col, *, n_cols)` returning the row-major position $\text{row} \times n_{cols} + \text{col}$. It raises `IndexError` for a negative row or a column outside the valid range.
> - A guarded self-check using `assert` that prints `grid self-check passed`.
>
> `use_grid.py` imports `grid`, uses `[[10, 11, 12], [20, 21, 22]]`, and prints its shape, then the flat position of row 1, column 2. It must not print the self-check message.

> [!check]- Answer & Why
>
> 
>
```python
# grid.py
def shape(grid: list[list[int]]) -> tuple[int, int]:
    if not grid:
        raise ValueError("grid has no rows")
    n_cols = len(grid[0])
    for row in grid:
        if len(row) != n_cols:
            raise ValueError("rows have different lengths")
    return len(grid), n_cols


def flat_index(row: int, col: int, *, n_cols: int) -> int:
    if row < 0 or col < 0 or col >= n_cols:
        raise IndexError("row or col out of range")
    return row * n_cols + col


def main() -> None:
    assert shape([[1, 2, 3], [4, 5, 6]]) == (2, 3)
    assert flat_index(1, 2, n_cols=3) == 5
    print("grid self-check passed")


if __name__ == "__main__":
    main()
```
>
> 
>
```python
# use_grid.py
import grid


def main() -> None:
    table = [[10, 11, 12], [20, 21, 22]]
    n_rows, n_cols = grid.shape(table)
    print((n_rows, n_cols))
    print(grid.flat_index(1, 2, n_cols=n_cols))


if __name__ == "__main__":
    main()
```
>
> `python use_grid.py` prints `(2, 3)` then `5`. Run both files to confirm. The guard keeps the self-check out of the second run, and `*` forces callers to name `n_cols`.

> [!question] 4. Shape debugging  
> This should print the value at row 1, column 1. Predict what it prints, find the bug and explain why no error appears.
>
> 
>
```python
from grid import flat_index, shape

table = [[10, 11, 12], [20, 21, 22]]
flat = [10, 11, 12, 20, 21, 22]
n_rows, n_cols = shape(table)
print(flat[flat_index(1, 1, n_cols=n_rows)])
```

> [!check]- Answer & Why  
> It prints `20`, not `21`. The shape is `(2, 3)`, but the call passes the row count, 2, as `n_cols`. The position becomes $1 \times 2 + 1 = 3$ instead of $1 \times 3 + 1 = 4$.
>
> Column 1 is valid for either width, and index 3 exists, so nothing fails. Fix it with `n_cols=n_cols`. A keyword argument makes the intent visible, but cannot check that you supplied the right value.

> [!question] 5. Novel transfer  
> A file is itself named `random.py`. What happens on `python random.py`?
>
> 
>
```python
print("start", __name__)
import random
print(random.randint(1, 6))
```

> [!check]- Answer & Why  
> It prints `start __main__`, then `start random`, then raises `AttributeError` (wording varies by version).
>
> The launched file is recorded as `__main__`, so `random` is not yet in `sys.modules`. The search finds this same file in the script's folder and runs it again. Inside that second run, `import random` gets the half-loaded module, which has no `randint`. Rename the file.

> [!question] 6. Spiral link (ch00.it07)  
> Your virtual environment is active and NumPy is installed with `python -m pip`. A file named `numpy.py` sits beside your script. What does `import numpy` load, and how would you confirm it?

> [!check]- Answer & Why  
> It loads your `numpy.py`, because the script's folder is searched before installed libraries. Installing correctly does not protect against shadowing. Confirm with `print(numpy.__file__)`, then rename your file.

### Retention Anchors

**Primitives**

- Module: a loaded file with its own namespace.
- Import: find, run on first load, bind a name.
- Guard: `if __name__ == "__main__":`

**Causal edges**

- `def` must execute to create a function → importing must run the file.
- Loaded modules are stored in `sys.modules` → later imports reuse them.
- The launched file is named `__main__` → its guard is true, and imported files' guards are false.
- The script's folder is searched before the standard library → `random.py` shadows `random`.

**Refuted**

- ~~Import runs no code.~~ It runs the whole top level on first load.
- ~~Every import re-runs the file.~~ Later imports reuse the same module object.
