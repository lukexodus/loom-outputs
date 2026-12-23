## A Package with pyproject.toml

### Advance Organizer

**Goal.** Start from an empty folder, build a small package, install it, and import it from any folder while its environment is active.

**Prerequisite refresher (ch02.it05).** A module is a `.py` file with its own namespace, and `import` lets one file use the names defined in another.

**When to use this.** Use it when code must be imported from more than one place, or shared with another person. A one-off script doesn't need it.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| Package | A folder of modules that you import by the folder's name |
| `__init__.py` | A file, often empty, that marks a folder as a regular package |
| `sys.path` | The list of folders Python searches, in order, when you `import` |
| `site-packages` | The folder inside an environment where pip installs things |
| Dependency | Another library your code needs in order to run |

**Setup assumed.** Python 3.10 or newer, an internet connection for pip, and a macOS or Linux terminal. On Windows, create the environment with `py -m venv .venv`, activate it with `.venv\Scripts\Activate.ps1`, and make folders and empty files in your editor.

---

> [!question] Entry Prediction  
> These files exist, and nothing has been installed:
>
> 
>
```text
gridkit/              <- your terminal is here
└── src/
    └── gridkit/
        ├── __init__.py
        └── shapes.py     <- defines shape()
```
>
> You run the line below (`-c` means "run the code in these quotes"):
>
> 
>
```bash
python3 -c "from gridkit.shapes import shape"
```
>
> The file is on your disk. Does the import work?

> [!check]- Answer & Why  
> No. It fails with `ModuleNotFoundError: No module named 'gridkit'`.
>
> Python does not search your whole disk. It looks only inside the folders listed in `sys.path`. Your starting folder is on that list, but it holds `src/`, with no `gridkit/` directly inside it. Python does not look inside `src/` unless `src/` is also on the list.

### Conceptual Why + Worked Example

#### See the search list

```bash
python3 -c "import sys; print(sys.path)"
```

You will see your starting folder (shown as `''`), some folders belonging to Python itself, and a `site-packages` folder. When you run `python3 some/script.py`, the first entry is the script's folder instead of your starting folder.

Installing your project puts it on this search route.

```mermaid
flowchart TD
    A["import gridkit"] --> B["Starting folder: no gridkit/ directly inside"]
    B --> C["Python's own folders: not there"]
    C --> D["site-packages of the environment in use"]
    D -->|"nothing installed"| E["ModuleNotFoundError"]
    D -->|"editable install left a pointer"| F["your project's src/ folder"]
    F --> G["finds gridkit/__init__.py"]
```

Two ideas to drop now:

- **"A file is importable because it is on my disk."** It must be reachable through `sys.path`.
- **"I should add my folder to `sys.path` in the code."** That writes one computer's folder layout into your program. Installing records the location in the environment, and your code stays unchanged.

#### Step 1: make the folders and the environment

```bash
mkdir -p gridkit/src/gridkit
cd gridkit
python3 -m venv .venv
source .venv/bin/activate
touch src/gridkit/__init__.py
```

`touch` creates an empty file. The two folders named `gridkit` have different jobs:

| Path | Job |
| --- | --- |
| `gridkit/` | **Project root**: holds the settings and the source |
| `gridkit/src/gridkit/` | **The package**: the thing you `import` |

This arrangement is called the **src layout**. *Why the extra `src/`?* If the package sat directly in the project root, running Python from the root would import it even with nothing installed. A broken setup would look fine on your machine and fail elsewhere. With `src/` in the way, the import works from the root only after installing.

#### Step 2: write the module

Save this as `src/gridkit/shapes.py`:

```python
from tabulate import tabulate  # third-party: draws a text table

def shape(grid: list[list[int]]) -> tuple[int, int]:
    """Return (rows, columns). Reject empty or ragged grids."""
    if not grid:
        raise ValueError("grid has no rows")
    n_cols = len(grid[0])            # row 0 sets the expected width
    for i, row in enumerate(grid):
        if len(row) != n_cols:       # ragged: check at the boundary
            raise ValueError(f"row {i} has {len(row)} columns, expected {n_cols}")
    return len(grid), n_cols

def flatten(grid: list[list[int]]) -> list[int]:
    shape(grid)                      # reuse the validation
    return [value for row in grid for value in row]  # row-major order

def main() -> None:
    demo = [[1, 2, 3], [4, 5, 6]]
    n_rows, n_cols = shape(demo)
    assert (n_rows, n_cols) == (2, 3)
    assert flatten(demo)[1 * n_cols + 2] == 6   # row 1, column 2
    print(shape(demo))
    print(tabulate(demo))

if __name__ == "__main__":           # runs when executed, not when imported
    main()
```

#### Step 3: describe the project

Save this as `pyproject.toml` in the **project root**. TOML is a plain-text settings format made of `[section]` headings and `key = value` lines.

```toml
[build-system]
requires = ["setuptools>=64"]
build-backend = "setuptools.build_meta"

[project]
name = "gridkit"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["tabulate"]
```

| Line | Why it is there |
| --- | --- |
| `[build-system]` | pip needs a helper tool to turn your folder into something installable |
| `requires` | Which helper to download: `setuptools`, version 64 or newer |
| `build-backend` | The part of that helper pip should call |
| `name`, `version` | How the environment records your project |
| `requires-python` | Refuses installation on a Python that is too old |
| `dependencies` | Libraries pip installs along with your project |

These descriptive facts about the project are called its **metadata**.

#### Step 4: install in editable mode

```bash
python -m pip install -e .
```

- `.` means "the project in the current folder", so run this where `pyproject.toml` is.
- `-e` means **editable**: the environment points at your source files and does not keep a frozen copy of them.

The output ends with a line beginning `Successfully installed gridkit-0.1.0`. You may also see a new `src/gridkit.egg-info/` folder. It is pip's bookkeeping, so leave it alone.

#### Step 5: prove it from somewhere else

```bash
cd ..
python -m gridkit.shapes
python -c "import gridkit; print(gridkit.__file__)"
```

`-m` means "find this module by its import name and run it". Output (your folder path will differ):

```text
(2, 3)
-  -  -
1  2  3
4  5  6
-  -  -
/home/you/gridkit/src/gridkit/__init__.py
```

You left the project folder and the import still works. The last line shows why: the environment leads Python back to your `src/` files.

> [!question] Shape-debugging check  
> A colleague reads row 1, column 2 of `[[1, 2, 3], [4, 5, 6]]` with `flatten(grid)[1 * n_rows + 2]`. What value comes back, and is there an error? Then: what does `shape([[1, 2], [3]])` do?

> [!check]- Answer & Why  
> The index is $1 \times 2 + 2 = 4$, so the value is `5`, not `6`. **There is no error**, because index 4 exists. A row-major position skips whole rows, and each row is `n_cols` long: $1 \times 3 + 2 = 5$, which holds `6`.
>
> `shape([[1, 2], [3]])` raises `ValueError: row 1 has 1 columns, expected 2`. The check turns a bad grid into a clear message before any indexing happens.

### Faded Example

Build `statkit`, which reports the mean and the population standard deviation:

$$
\sigma = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_i-\bar{x})^2}
$$

Run `deactivate` (this turns the old environment off), stay outside `gridkit/`, and fill in blanks ① to ⑤.

```bash
mkdir -p statkit/____          # ① where the package folder goes
cd statkit
python3 -m venv .venv
source .venv/bin/activate
touch ____                     # ① the marker file, with its path
```

`pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=64"]
build-backend = "____"         # ②

[project]
____                           # ② name, version, Python floor, dependencies
```

`spread.py`, inside the package:

```python
import math

def mean(values: list[float]) -> float:
    if not values:
        raise ValueError("values is empty")
    return sum(values) / len(values)

def std(values: list[float]) -> float:
    m = mean(values)
    return ____                # ③

if __name__ == "__main__":
    data = [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]
    assert mean(data) == 5.0
    assert math.isclose(std(data), 2.0)
    print(mean(data), std(data))
```

```bash
____                           # ④ install, from the project root
cd ..
____                           # ⑤ run the module by import name
```

> [!check]- Answer & Why  
> ① `mkdir -p statkit/src/statkit` and `touch src/statkit/__init__.py`. The outer folder is the project, and the inner one is what you import.
>
> ② The missing lines are:
>
> 
>
```toml
build-backend = "setuptools.build_meta"

[project]
name = "statkit"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []
```
>
> `math` ships with Python, so it is not listed. Only libraries that pip has to fetch belong in `dependencies`.
>
> ③ `math.sqrt(mean([(v - m) ** 2 for v in values]))`. The standard deviation is the square root of the mean squared deviation.
>
> ④ `python -m pip install -e .`, where `.` is the folder holding `pyproject.toml`.
>
> ⑤ `python -m statkit.spread` prints `5.0 2.0`. You give an import name with dots, not a file path ending in `.py`.

### Boundary Conditions & Failure Modes

#### When is a reinstall needed?

| You change | What to do |
| --- | --- |
| Code in an existing `.py` file | Nothing. The next run uses it |
| Add a new `.py` file inside the package | Nothing, in the default editable mode |
| Code while a REPL session is already open | Restart the REPL. It keeps the module it already imported |
| `dependencies` | Reinstall |
| Commands in `[project.scripts]` | Reinstall |
| Name, version, or other metadata | Reinstall |
| Switch to another environment | Install there too |

The setuptools documentation requires a fresh editable install after changes to dependencies, entry points or project metadata. New modules appear without one by default, though strict mode, an optional setting, does not expose them. [setuptools.pypa.io](https://setuptools.pypa.io/en/latest/userguide/development_mode.html)

An **entry point** here means a terminal command that pip creates for you. Add this to gridkit's `pyproject.toml`:

```toml
[project.scripts]
gridkit-demo = "gridkit.shapes:main"
```

It reads as "the command `gridkit-demo` calls `main` in `gridkit.shapes`". Typing `gridkit-demo` gives "command not found" until you run `python -m pip install -e .` again with gridkit's environment active.

#### Traps that look confusing

| Symptom | Cause | Fix |
| --- | --- | --- |
| `No module named 'gridkit'` | Not installed in the environment in use | Activate the right one, or install |
| `'gridkit' is not a package` | A file of yours named `gridkit.py` is found first | Rename that file |
| `import gridkit` works, but `gridkit.shapes` is missing | Not installed, and you are in the folder *containing* the project root | Install. `gridkit.__file__` prints `None` in this state |

The third row happens because Python can treat a plain folder without `__init__.py` as a loose kind of package. So a successful `import` alone proves little. Check `gridkit.__file__`.

The name pip uses and the name you import can also differ. For example, you install `scikit-learn` but import `sklearn`.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build from a blank folder  
> Without looking above, create a project called `colkit` with its own environment.
>
> - `colkit.means` provides `column_means(grid: list[list[float]]) -> list[float]`.
> - It raises `ValueError` for an empty grid, an empty first row, or a ragged grid.
> - `python -m colkit.means` runs your own `assert` checks and prints a result.
> - It has no dependencies, uses an editable install, and works from outside the project.
>
> **Before running:** for a grid of shape `(2, 3)`, how many numbers should come back?

> [!check]- Answer & Why  
> Three numbers come back, one per column.
>
> Start outside any project, with no environment active:
>
> 
>
```bash
mkdir -p colkit/src/colkit
cd colkit
python3 -m venv .venv
source .venv/bin/activate
touch src/colkit/__init__.py
```
>
> `pyproject.toml`:
>
> 
>
```toml
[build-system]
requires = ["setuptools>=64"]
build-backend = "setuptools.build_meta"

[project]
name = "colkit"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = []
```
>
> `src/colkit/means.py`:
>
> 
>
```python
def column_means(grid: list[list[float]]) -> list[float]:
    if not grid or not grid[0]:
        raise ValueError("grid is empty")
    n_cols = len(grid[0])
    for i, row in enumerate(grid):
        if len(row) != n_cols:
            raise ValueError(f"row {i} has {len(row)} columns, expected {n_cols}")
    return [sum(row[c] for row in grid) / len(grid) for c in range(n_cols)]


if __name__ == "__main__":
    demo = [[1.0, 2.0, 3.0], [3.0, 6.0, 9.0]]
    assert column_means(demo) == [2.0, 4.0, 6.0]
    print(column_means(demo))
```
>
> 
>
```bash
python -m pip install -e .
cd ..
python -m colkit.means      # [2.0, 4.0, 6.0]
```
>
> *Why it works:* the outer loop (`for c in range(n_cols)`) picks a column, and the inner one walks down the rows. So you divide by the number of **rows**. The empty checks come first because `grid[0]` fails on an empty list.

> [!question] Problem 2: transfer to a teammate's problems  
> Explain the cause and the fix for each.
>
> - **A.** `colkit` works in one terminal. A newly opened terminal says `No module named 'colkit'`.
> - **B.** They add `"tabulate"` to `dependencies`, import it in `means.py`, and run at once. The error is `No module named 'tabulate'`.
> - **C.** To fix A, they put `sys.path.append("/home/ana/colkit/src")` at the top of a script.
> - **D.** They call `column_means([[1, 2], [3, 4], [5, 6]])`, expect three results, and get two.

> [!check]- Answer & Why
>
> - **A.** The new terminal is most likely not using colkit's environment, so it searches a different `site-packages`. Run `source .venv/bin/activate` from the project root.
> - **B.** Editing `pyproject.toml` only changes a description. pip reads it when you install, so run `python -m pip install -e .` again.
> - **C.** It hides the real problem. The path exists only on Ana's computer, only scripts that run that line benefit, and no dependencies get installed. Remove it, activate the environment, and install if needed.
> - **D.** The grid has shape `(3, 2)`, so there are two column means: `[3.0, 4.0]`. Three results would be row means. The code is right, and the expectation had the axes swapped.

### Retention Anchors

**Decision triggers**

- "I need to import this from elsewhere" → package, `pyproject.toml`, `pip install -e .`
- "I changed `pyproject.toml`" → reinstall.
- "`ModuleNotFoundError`" → check which environment is active, then whether the project is installed in it.

**Invariants**

```text
project/
├── pyproject.toml
└── src/
    └── package_name/
        ├── __init__.py
        └── module.py
```

- Python imports only what it can reach through its search list.
- An install belongs to one environment.
- Editable means your source edits are used on the next run.

**Error traps**

- Running `pip install -e .` from a folder without `pyproject.toml`.
- Naming your own file the same as a package.
- Patching `sys.path` instead of installing.
- Trusting a successful `import` without checking where it came from.

**Spiral links.** `.` and `cd ..` are the relative paths from ch00.it01. The environment and `python -m pip` are from ch00.it07, and now your own code is one of the things installed.
