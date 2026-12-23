## Shipping: Command Line, Wheel, Clean Install

### Advance Organizer

**Goal.** You will turn a package into a command that runs on a machine that has never seen your project folder.

**Refresher.** In the Blank-File Build you made a typed, tested package with a `src/` layout and a `pyproject.toml`, and installed it with `pip install -e .` inside a virtual environment.

**Use this procedure when** someone else, a server, or a scheduled job needs to run your code without your source folder.

| Term | Plain meaning |
| --- | --- |
| Command-line argument | A word you type after a program's name, such as `readings.csv` |
| Parser | Code that turns those words into named, typed values |
| Exit status | A number a program hands back when it ends: `0` means success |
| Console script | A terminal command that the installer creates to call one of your functions |
| Wheel (`.whl`) | A single file holding your package, ready to install |
| Build | The step that produces the wheel from your project |
| Clean environment | A new virtual environment containing nothing you added earlier |

```mermaid
flowchart LR
  A["Project folder<br/>src/ + pyproject.toml"] -->|python -m build| B["Wheel file in dist/"]
  B -->|pip install copies code| C["Fresh environment<br/>site-packages/zflag"]
  B -->|lists requirements| D["pip downloads numpy"]
  D --> C
  B -->|lists entry point| E["Command: zflag"]
  E --> F["zflag.cli.main()"]
  C --> F
  F --> G["Exit status 0, 1, or 2"]
```

`site-packages` is the folder inside an environment where installed packages live.

### Entry Prediction

> [!question] What fails, and when?  
> Your project is installed with `pip install -e .`, and all tests pass. The code imports NumPy, which you once installed by hand. `pyproject.toml` says `dependencies = []`.
>
> You build a wheel and install it in a clean environment. Does the **build**, the **install**, or the **run** fail?

> [!check]- Answer & Why  
> The **run** fails with `ModuleNotFoundError: No module named 'numpy'`.
>
> The build packages your files without running your program. The install fetches only what the wheel *lists* as required, and the list is empty. Your tests passed because your development environment happened to contain NumPy.
>
> This refutes a common belief: **"it works in my project folder, so an installed copy works."** Your folder and environment can quietly supply things the wheel does not.

### Conceptual Why + Worked Example

**The tool.** `zflag` reads a table of numbers and counts, for each column, the values far from that column's mean. "Far" means the **z-score**, $(x - \text{mean}) / \text{std}$, is larger than a limit in absolute value.

```
zflag/
  pyproject.toml
  src/zflag/__init__.py     (empty file)
  src/zflag/core.py         (math only)
  src/zflag/cli.py          (terminal only)
  tests/test_cli.py
```

**Why two files?** `core.py` works on arrays and knows nothing about terminals. `cli.py` (command-line interface) translates between typed words and function calls. You can test or reuse each separately.

#### Step 1: Compute by hand, then write the kernel

Save this as `readings.csv` later. It has 5 rows and 2 columns, deliberately **not square**.

```
temp,pressure
20,100
21,101
19,99
20,100
30,100
```

| Column | mean | std | Largest |z| values | Count above 1.5 |
| --- | --- | --- | --- | --- |
| temp | 22 | 4.050 | 1.975 (the 30) | 1 |
| pressure | 100 | 0.632 | 1.581 (101 and 99) | 2 |

So a limit of 1.5 must print `1 2`. You now have an answer to check the code against.

`src/zflag/core.py`:

```python
import numpy as np
from numpy.typing import NDArray

def count_flags(data: NDArray[np.float64], limit: float) -> NDArray[np.int64]:
    """Per column, count values more than `limit` standard deviations from the mean."""
    if data.ndim != 2 or data.shape[0] == 0:
        raise ValueError("need a 2-D table with at least one data row")
    if np.isnan(data).any():            # NaN would silently never be flagged
        raise ValueError("table contains NaN")
    if np.any(data.max(axis=0) == data.min(axis=0)):   # avoids dividing by zero
        raise ValueError("a column has no spread")
    mean = data.mean(axis=0)            # (n_cols,)
    std = data.std(axis=0)              # (n_cols,)
    z = (data - mean) / std             # (n_rows, n_cols)
    return (np.abs(z) > limit).sum(axis=0)   # (n_cols,)
```

Shape trace for our file:

| Expression | Shape | Why |
| --- | --- | --- |
| `data` | `(5, 2)` | 5 rows, 2 columns |
| `mean`, `std` | `(2,)` | `axis=0` collapses the rows |
| `data - mean` | `(5, 2)` | Trailing sizes match: 2 and 2 |
| `np.abs(z) > limit` | `(5, 2)` | One True/False per value |
| `.sum(axis=0)` | `(2,)` | Counts the Trues in each column |

#### Step 2: Read the command line with `argparse`

When you type `zflag readings.csv --limit 1.5`, Python receives the words as a list of strings. `argparse`, a standard-library module, converts that list into named values.

| Kind of argument | Declaration | You type | You read |
| --- | --- | --- | --- |
| Required, identified by position | `"csv_path"` | `readings.csv` | `args.csv_path` |
| Optional, takes a value | `"--limit", type=float` | `--limit 1.5` | `args.limit` |
| On/off switch | `"--verbose", action="store_true"` | `--verbose` | `args.verbose` (True/False) |
| Restricted to a list | `"--mode", choices=["a", "b"]` | `--mode b` | `args.mode` |

Dashes inside a name become underscores: `--min-rows` is read as `args.min_rows`. The last two table rows are examples that `zflag` does not use yet.

`src/zflag/cli.py`:

```python
import argparse
import sys
from pathlib import Path

import numpy as np

from zflag.core import count_flags

def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="zflag", description="Count unusual values per column.")
    parser.add_argument("csv_path", type=Path, help="numeric CSV with one header row")
    parser.add_argument("--limit", type=float, default=2.0, help="z-score limit (default: 2.0)")
    return parser

def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)     # None means "use the typed words"
    try:
        data = np.loadtxt(args.csv_path, delimiter=",", skiprows=1, ndmin=2)
        counts = count_flags(data, args.limit)
    except (OSError, ValueError) as error:
        print(f"zflag: error: {error}", file=sys.stderr)
        return 1
    print(*counts.tolist())
    return 0

if __name__ == "__main__":
    raise SystemExit(main())      # end the program with main's number as exit status
```

Why each choice matters:

- **`argv` is a parameter** so a test can pass a list of words without opening a terminal.
- **`np.loadtxt`** reads a text table of numbers into an array. `ndmin=2` keeps a one-row file 2-D, so it has shape `(1, 2)` and not `(2,)`.
- **`sys.stderr`** is a separate output channel for errors, so error text does not get mixed into saved results.
- **`return 1`** lets scripts detect failure. `argparse` itself exits with `2` when the typed words are wrong.

#### Step 3: Name the command

`pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "zflag"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["numpy>=1.26,<3"]

[project.scripts]
zflag = "zflag.cli:main"
```

The last line is the **console-script entry point**. Read it as: *create a command named `zflag`; when run, import `zflag.cli`, call `main`, and use its return value as the exit status*. The `[build-system]` table names the tool that does the building (here, `setuptools`).

#### Step 4: Test in the development environment

`tests/test_cli.py`:

```python
from pathlib import Path

import pytest

from zflag.cli import main

TABLE = "temp,pressure\n20,100\n21,101\n19,99\n20,100\n30,100\n"

def test_prints_one_count_per_column(tmp_path: Path, capsys: pytest.CaptureFixture[str]) -> None:
    path = tmp_path / "readings.csv"
    path.write_text(TABLE)
    assert main([str(path), "--limit", "1.5"]) == 0
    assert capsys.readouterr().out == "1 2\n"

def test_missing_file_returns_1(tmp_path: Path) -> None:
    assert main([str(tmp_path / "nope.csv")]) == 1
```

`capsys` is a built-in pytest fixture that captures what your code prints. With your development environment active, inside the project folder:

```bash
python -m pip install -e . pytest mypy ruff build
pytest
mypy src tests
ruff check .
```

#### Step 5: Build the wheel

```bash
python -m build
python -m zipfile -l dist/zflag-0.1.0-py3-none-any.whl
```

The first command writes two files into `dist/`: the wheel, and a `.tar.gz` source archive (which you can ignore here). It needs internet access to fetch the build tool. A warning about a missing README is harmless.

The second command looks inside, because a wheel is a zip file. You will see `zflag/__init__.py`, `zflag/cli.py`, `zflag/core.py`, and a `zflag-0.1.0.dist-info/` folder. That folder records the requirements (`METADATA`) and the command (`entry_points.txt`). Your tests and `pyproject.toml` are not in the wheel.

The filename reads as follows:

| `zflag` | `0.1.0` | `py3` | `none` | `any` |
| --- | --- | --- | --- | --- |
| name | version | Python 3 | no special compiled interface needed | any operating system and processor |

#### Step 6: Install in a clean environment and run

Leave the project folder entirely.

```bash
deactivate
cd ..
mkdir zflag-trial
cd zflag-trial
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install ../zflag/dist/zflag-0.1.0-py3-none-any.whl
```

Save `readings.csv` in `zflag-trial`, then run:

```bash
zflag readings.csv --limit 1.5     # prints: 1 2
zflag readings.csv                 # prints: 0 0   (default limit 2.0)
zflag nope.csv                     # zflag: error: nope.csv not found.
echo $?                            # 1   (PowerShell: $LASTEXITCODE)
zflag readings.csv --limit abc     # usage message; exit status 2
zflag --help                       # help text generated by argparse
python -c "import zflag; print(zflag.__file__)"
```

The last line is your **proof**. The printed path must contain `.venv` and `site-packages`, not your project's `src/`.

*The Linux outputs in this unit were checked with Python 3.12. The PowerShell variants were not run.*

### Faded Example

**New requirement.** Add `--by row`, which compares each value with the others in its own row. Use this file, `repeats.csv`, with 4 rows of 3 repeated measurements:

```
r1,r2,r3
10,10,13
7,9,8
20,26,20
1,2,3
```

> [!question] Shape debugging first  
> `data` has shape `(4, 3)`. What happens at `data - data.mean(axis=1)`? What would be more dangerous about a 3×3 table?

> [!check]- Answer & Why  
> `data.mean(axis=1)` has shape `(4,)`. Comparing from the right, 3 and 4 differ and neither is 1:
>
> `ValueError: operands could not be broadcast together with shapes (4,3) (4,)`
>
> With a 3×3 table the shapes `(3, 3)` and `(3,)` are compatible. It would run without error, subtracting row means **across columns**. That wrong answer is silent, which is why you test with non-square data.

Now fill blanks ① to ⑥. First, predict the output of `zflag repeats.csv --limit 1.3 --by row` by hand.

```python
# core.py
def count_flags(data: NDArray[np.float64], limit: float, axis: int = 0) -> NDArray[np.int64]:
    # ... same shape and NaN checks ...
    if np.any(data.max(axis=axis) == data.min(axis=axis)):
        raise ValueError("a group has no spread")
    mean = data.mean(axis=①, ②)
    std = data.std(axis=①, ②)
    z = (data - mean) / std
    return (np.abs(z) > limit).sum(axis=③)

# cli.py, inside build_parser
parser.add_argument("--by", ④=["col", "row"], default="col", help="compare within")

# cli.py, inside main
counts = count_flags(data, args.limit, axis=0 if args.by == "col" else ⑤)
```

```toml
# pyproject.toml
version = "⑥"
```

> [!check]- Answer & Why
>
> 1. `axis`: the caller chooses which dimension collapses.
> 2. `keepdims=True`: row means become `(4, 1)`, which stretches across the 3 columns. For columns they become `(1, 3)`, which also works.
> 3. `axis`: count along the same direction you compared.
> 4. `choices`: `argparse` rejects any other word with exit status 2.
> 5. `1`
> 6. `0.2.0`: a changed program needs a new version number. If you reinstall a wheel with an already installed version, pip skips it and you keep running the old code.
>
> **Expected output: `1 0 1 0`** (one count per row). The largest |z| is 1.414 in rows 1 and 3, and 1.225 in rows 2 and 4.
>
> Rebuild in the development environment, then upgrade in the trial environment:
>
> 
>
```bash
# in zflag/
python -m build
# in zflag-trial/, with its .venv active
python -m pip install ../zflag/dist/zflag-0.2.0-py3-none-any.whl
```

### Boundary Conditions & Failure Modes

#### What the wheel does not do

| Situation | What happens | What to do |
| --- | --- | --- |
| Target machine has no Python | Nothing can run: a wheel carries your code, **not the interpreter** | Install a Python that satisfies `requires-python` |
| Target machine is offline | pip cannot download NumPy, which is not inside your wheel | Make the required wheels available in advance |
| Code opens `"config.csv"` by relative path | It looks in the **working directory**, not your project | Take the path as an argument |
| `zflag: command not found` | Wrong environment active, or `[project.scripts]` missing or not reinstalled | Activate, check, rebuild, reinstall |
| Package contains compiled C code | The wheel is specific to an operating system, processor, and usually Python version | Build one per target |

#### Ranges for libraries, exact versions for applications

A **library** is installed alongside other people's packages. An **application** is a particular setup you deploy and want to reproduce.

> [!question] Is pinning safer?  
> Library `alpha` requires `numpy==2.1.0`. Library `beta` requires `numpy==2.2.0`. A user wants both in one environment. What happens?

> [!check]- Answer & Why  
> pip reports `ResolutionImpossible` and installs neither. One environment holds only one version of a package.
>
> This refutes **"a reusable library should pin every dependency exactly."** Declare the range your code supports, such as `numpy>=1.26,<3`, so pip can find a version that suits everyone. A range is a promise, so test near its ends when you can.

To **lock** an application means to record the exact versions that worked. In the clean environment where you verified `zflag`:

```bash
python -m pip freeze --exclude zflag > requirements.lock.txt
```

On the deployment machine, in a new environment:

```bash
python -m pip install -r requirements.lock.txt
python -m pip install --no-deps zflag-0.2.0-py3-none-any.whl
python -m pip check
```

`--no-deps` stops the wheel install from choosing versions itself, and `pip check` confirms the requirements are satisfied. The range stays in `pyproject.toml`; the exact versions stay in the lock file.

This is a basic lock. It records versions, not file fingerprints, and a different operating system or Python version may need a different set.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Start from an empty folder.

> [!question] Problem 1: build and ship `nearest`  
> Make a command `nearest points.csv [--show-distance]`. The CSV has a header, then `n` points with `d` numeric coordinates. For each point, print the index of the closest **other** point. With the switch, print a second line of distances to 2 decimals.
>
> Input:
>
> 
>
```
x,y
0,0
3,4
0,1
10,10
```
>
> Output with `--show-distance`:
>
> 
>
```
2 2 0 1
1.00 4.24 1.00 9.22
```
>
> **Pass criteria**
>
> - No Python loop in the distance calculation.
> - Write every intermediate shape **before** running.
> - Fewer than 2 points, NaN, or a missing file gives a message on stderr and exit status 1.
> - pytest, mypy, and ruff pass.
> - The built wheel runs in a clean environment, from outside the project.
>
> Hints allowed: `argmin` is the smallest-value counterpart of `argmax`, and `np.inf` is larger than every finite number.
>
> Also answer: about how much memory do the intermediate arrays need for `n = 10_000`, `d = 2`?

> [!check]- Answer & Why  
> **Shape ledger** (`n = 4`, `d = 2`)
>
| Expression | Shape |
| --- | --- |
| `points` | `(4, 2)` |
| `points[:, np.newaxis, :]` | `(4, 1, 2)` |
| `points[np.newaxis, :, :]` | `(1, 4, 2)` |
| `diff` | `(4, 4, 2)` |
| `squared` | `(4, 4)` |
| `index`, `distance` | `(4,)` |
>
> `src/nearest/core.py` (`np.intp` is NumPy's integer type for indices):
>
> 
>
```python
import numpy as np
from numpy.typing import NDArray


def nearest_neighbors(
    points: NDArray[np.float64],
) -> tuple[NDArray[np.intp], NDArray[np.float64]]:
    if points.ndim != 2 or points.shape[0] < 2:
        raise ValueError("need at least two points")
    if np.isnan(points).any():
        raise ValueError("table contains NaN")
    diff = points[:, np.newaxis, :] - points[np.newaxis, :, :]
    squared = (diff**2).sum(axis=2)
    rows = np.arange(points.shape[0])
    squared[rows, rows] = np.inf      # a point must not choose itself
    index = squared.argmin(axis=1)
    return index, np.sqrt(squared[rows, index])
```
>
> `src/nearest/cli.py`:
>
> 
>
```python
import argparse
import sys
from pathlib import Path

import numpy as np

from nearest.core import nearest_neighbors


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="nearest", description="Find nearest neighbors.")
    parser.add_argument("csv_path", type=Path, help="numeric CSV with one header row")
    parser.add_argument("--show-distance", action="store_true", help="also print distances")
    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    try:
        points = np.loadtxt(args.csv_path, delimiter=",", skiprows=1, ndmin=2)
        index, distance = nearest_neighbors(points)
    except (OSError, ValueError) as error:
        print(f"nearest: error: {error}", file=sys.stderr)
        return 1
    print(*index.tolist())
    if args.show_distance:
        print(*[f"{d:.2f}" for d in distance.tolist()])
    return 0
```
>
> `src/nearest/__init__.py` is empty. `pyproject.toml` matches `zflag`'s, with `name = "nearest"`, `version = "0.1.0"`, and `nearest = "nearest.cli:main"`.
>
> `tests/test_cli.py`:
>
> 
>
```python
from pathlib import Path

import pytest

from nearest.cli import main


def test_prints_neighbors(tmp_path: Path, capsys: pytest.CaptureFixture[str]) -> None:
    path = tmp_path / "points.csv"
    path.write_text("x,y\n0,0\n3,4\n0,1\n10,10\n")
    assert main([str(path), "--show-distance"]) == 0
    assert capsys.readouterr().out == "2 2 0 1\n1.00 4.24 1.00 9.22\n"
```
>
> Add a missing-file test and a one-point test. Then repeat Steps 4 to 6 using the new names.
>
> **Memory:** `diff` holds $10^4 \times 10^4 \times 2$ floats of 8 bytes, about 1.6 GB. `diff**2` needs another 1.6 GB and `squared` 0.8 GB, so roughly 4 GB at peak. The all-pairs pattern is correct but grows quadratically with `n`.

> [!question] Problem 2: transfer  
> A teammate's report tool opens `Path("thresholds.csv")`, a file in their project root. Their `pyproject.toml` pins `numpy==2.5.5`. The tool works from the project folder. After installing the wheel elsewhere it raises `FileNotFoundError`. Another team also cannot install it next to their own package.
>
> Explain both failures and propose fixes.

> [!check]- Answer & Why  
> **Missing file:** the relative path is resolved from the working directory. It worked only because they ran the tool from the folder containing the file, which the wheel also does not include. Add a `--thresholds` argument so the user supplies the path. If a default makes sense, define the default values in code.
>
> **Install conflict:** the exact pin clashes with the other package's NumPy requirement. Put a tested range in `pyproject.toml`. For the teammate's own deployment, keep exact versions in a separate lock file.
>
> **Verify the fix:** bump the version, rebuild, install in a clean environment, and run from an unrelated folder.

### Retention Anchors

**Decision triggers**

- "Someone else must run this" → entry point, wheel, clean install.
- "I changed the code" → new version, rebuild, reinstall.
- "Others install this alongside their packages" → version ranges.
- "I must reproduce this exact setup" → lock file.

**Invariants**

- `main(argv) -> int`: words come in, an exit status goes out.
- Every third-party import needs a matching entry in `dependencies`.
- A wheel holds your code and its requirement list, not Python and not the dependencies.
- Proof of shipping is a run from a clean environment, outside the project.

**Error traps**

- `ModuleNotFoundError` only after install → undeclared dependency.
- Old behavior after rebuilding → same version number, so pip skipped it.
- `FileNotFoundError` only after install → relative-path assumption.
- Broadcast `ValueError` after reducing along `axis=1` → check for `keepdims=True`.

**Blank-file recall:** from memory, write the four lines that create an `ArgumentParser` and parse one path and one float, then the two lines of `[project.scripts]`.
