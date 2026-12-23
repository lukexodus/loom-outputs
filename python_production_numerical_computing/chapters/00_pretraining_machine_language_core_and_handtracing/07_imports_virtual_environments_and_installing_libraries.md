## Imports, Virtual Environments, and Installing Libraries

### Advance Organizer

**Goal.** From a blank folder, you will create a fresh environment, install the testing tool `pytest` into it, and prove which Python and which packages your code is using.

**What you already have**

- **ch00.it01:** you run a saved file with `python file.py` from a terminal, and relative paths start from your working directory.
- **ch00.it06:** you read a traceback from the bottom up, starting with the exception type and message.

**When this procedure applies:** whenever you start a new project, need code that does not come with Python, or see `ModuleNotFoundError`.

**Words to learn first**

| Term | Plain meaning |
| --- | --- |
| Interpreter | The program that reads and runs your Python code |
| Module | A unit of ready-made Python names (such as functions) that you can load, often one `.py` file |
| Standard library | Modules that come with Python |
| Third-party module | A module that someone publishes separately, which you must install |
| Package (when installing) | A downloadable bundle that provides one or more modules |
| `pip` | The tool that installs packages, by default from the Python Package Index (PyPI), a public online collection |
| `site-packages` | The folder where an environment keeps installed third-party packages |

Two places accept typing, and they are not interchangeable. The **terminal** takes commands such as `python file.py`. The **REPL** shows `>>>` and takes Python code. Type `exit()` to leave the REPL.

The commands below say `python`. If your terminal cannot find it, use `python3` (macOS/Linux) or `py` (Windows).

---

> [!question] Entry Prediction  
> Your computer has two separate environments, A and B. In A, you install `pytest` successfully. You then switch to B and run a file containing `import pytest`, where `pytest` was never installed in B.
>
> What happens? (1) It works. (2) It fails. (3) Python downloads `pytest` automatically. Commit to one and say why.

> [!check]- Answer & Why  
> **(2) It fails** with `ModuleNotFoundError: No module named 'pytest'`.
>
> An installation puts files into **one environment's** `site-packages` folder. B searches its own folder, not A's. `import` only loads what is already available. It never downloads anything.

---

### Conceptual Why + Worked Example

#### Part 1: What `import` does

Open the REPL and type these lines one at a time.

```text
>>> gcd(12, 18)
NameError: name 'gcd' is not defined
>>> import math
>>> type(math)
<class 'module'>
>>> math.gcd(12, 18)
6
>>> gcd(12, 18)
NameError: name 'gcd' is not defined
>>> from math import gcd
>>> gcd(12, 18)
6
```

(`gcd` is the greatest common divisor: the largest whole number that divides both inputs. Error output is shortened to its last line.)

`import` is **name binding**, like `=`. It loads a module object and binds a name to it. The dot in `math.gcd` means "look up the name `gcd` inside `math`".

| Line you run | Name bound for you | How you then call it |
| --- | --- | --- |
| `import math` | `math` | `math.gcd(12, 18)` |
| `from math import gcd` | `gcd` | `gcd(12, 18)` |
| `import math as m` | `m` | `m.gcd(12, 18)` |

Because these are ordinary names, you can rebind them by accident:

```text
>>> import math
>>> math = 5
>>> math.gcd(12, 18)
AttributeError: 'int' object has no attribute 'gcd'
```

The name `math` now refers to an integer, which has no `gcd` inside it. An `AttributeError` means "I found the object, but it does not have that name".

#### Part 2: Where Python looks

`import` searches places in order and stops at the first match. This is a simplified view:

```mermaid
flowchart TD
    I["import some_name"] --> K["1. Modules built into the interpreter"]
    K -->|not there| S["2. Folder of the script you ran<br/>(in the REPL: current folder)"]
    S -->|not there| L["3. Standard library"]
    L -->|not there| P["4. This environment's site-packages"]
    P -->|not there| E["ModuleNotFoundError"]
```

Step 4 depends on **which interpreter is running**. That is the reason environments matter.

A **virtual environment** is a folder that has its own `python` command and its own `site-packages`. It borrows the standard library from the Python that created it, called the **base** Python.

```mermaid
flowchart TD
    B["Base Python<br/>interpreter and standard library"]
    A["Project A: .venv<br/>own site-packages: pytest"]
    C["Project B: .venv<br/>own site-packages: no pytest"]
    A -->|built on| B
    C -->|built on| B
```

One environment per project means that installing or upgrading something for one project leaves the others alone.

#### Part 3: The full procedure

**Step 1. Make a project folder and enter it.** The environment will be created inside your working directory.

```text
mkdir unit7
cd unit7
```

**Step 2. Create the environment.**

```text
python -m venv .venv
```

`-m venv` means "run the module named `venv` as a program". `.venv` is the folder it creates. The leading dot is a naming habit that often hides the folder in file viewers.

**Step 3. Activate it.** Run the line for your system.

| System | Command |
| --- | --- |
| macOS / Linux | `source .venv/bin/activate` |
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |

Your prompt usually gains `(.venv)`. Activation changes which program the word `python` finds **in this terminal window**. It does not change your code or other windows.

**Step 4. Prove which interpreter is running.** A prompt label is a hint, so ask Python itself. Save this as `whereami.py` inside `unit7`:

```python
import sys  # standard library: information about the running Python

print("interpreter:", sys.executable)   # the program running this file
print("environment:", sys.prefix)       # the folder it is using
print("base Python:", sys.base_prefix)  # what it was built on
print("in a virtual environment:", sys.prefix != sys.base_prefix)
```

```text
python whereami.py
```

Example output (your folders will differ):

```text
interpreter: /home/ana/unit7/.venv/bin/python
environment: /home/ana/unit7/.venv
base Python: /usr
in a virtual environment: True
```

The last line works because a virtual environment's folder differs from its base Python's folder.

**Step 5. See the failure before the fix.** Save this as `import_check.py`:

```python
import pytest

print("pytest loaded from:", pytest.__file__)
```

`__file__` holds the path of the file a module was loaded from. Run `python import_check.py`. In a fresh environment, the last line is:

```text
ModuleNotFoundError: No module named 'pytest'
```

**Step 6. Install.** This needs an internet connection.

```text
python -m pip install pytest
```

Read it as "using **this** `python`, run its `pip`, and install `pytest`". A bare `pip` command might belong to a different interpreter. `python -m pip` ties the installation to the interpreter you just checked.

`pip` also installs **dependencies**, which are other packages that `pytest` needs in order to work.

**Step 7. Show what is installed, and where.**

```text
python -m pip list
python -m pip show pytest
python import_check.py
```

- `list` shows every package visible to this environment. Expect `pip`, `pytest`, and its dependencies.
- `show` gives one package's details. Its `Location:` line should be inside `unit7/.venv`.
- `import_check.py` should now print a path that is also inside `.venv`.

**Step 8. Use the tool.** Save this as `test_gcd.py`:

```python
from math import gcd

def test_gcd_of_12_and_18():
    assert gcd(12, 18) == 6
```

```text
python -m pytest test_gcd.py
```

The report should say `1 passed`. `pytest` found the function whose name starts with `test_`, called it, and watched your `assert`.

**Step 9. Leave the environment** with `deactivate`. The `.venv` folder and its packages stay on disk for next time.

---

### Faded Example

#### A. Fill in the imports

```python
______ math
from math ______ gcd

print(______.isqrt(49))   # whole-number square root
print(______(84, 36))
```

> [!question] Fill the four blanks and predict both printed lines.

> [!check]- Answer & Why
>
> 
>
```python
import math
from math import gcd

print(math.isqrt(49))   # 7
print(gcd(84, 36))      # 12
```
>
> `import math` binds only `math`, so `isqrt` needs the `math.` prefix. `from math import gcd` binds `gcd` itself, so it is called without a prefix.

#### B. Prove that environments are separate

Stay in `unit7`. You will build a second environment beside the first. Windows users: replace the activation line using the table in Step 3.

```text
python -m ______ .venv_b
______ .venv_b/bin/activate
python whereami.py                 # environment ends in: ______
python import_check.py             # last line: ______
python ______ ______ install pytest
python import_check.py             # path contains: ______
deactivate
```

> [!question] Fill every blank before you run anything. Then run it and compare.

> [!check]- Answer & Why
>
> 
>
```text
python -m venv .venv_b
source .venv_b/bin/activate
python whereami.py          # environment ends in: .venv_b
python import_check.py      # ModuleNotFoundError: No module named 'pytest'
python -m pip install pytest
python import_check.py      # path contains: .venv_b
deactivate
```
>
> `.venv_b` starts without `pytest`, even though `.venv` beside it has it. Sharing a parent folder or a base Python does not share installed packages. The import succeeds only after a second installation.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "`pip install` makes a package available to every Python on the machine"

**False.** It installs for one interpreter's environment. Faded Example B is your evidence. When unsure, run `whereami.py` and `python -m pip show <name>` with the **same** `python`.

You can also skip activation and name an interpreter by its relative path:

```text
.venv/bin/python whereami.py              (macOS / Linux)
.venv\Scripts\python.exe whereami.py      (Windows)
```

#### Misconception 2: "A virtual environment is a virtual machine"

**False.** A virtual machine imitates a whole computer with its own operating system. A virtual environment only separates Python packages.

Test it. Using your file editor, save any file named `outside.txt` in the folder that **contains** `unit7`. Then save this as `peek.py` inside `unit7`:

```python
import os  # standard library: talk to the operating system

print(os.path.exists("../outside.txt"))  # .. means the parent folder
```

Running `.venv/bin/python peek.py` (or the Windows path above) from `unit7` prints `True`. Code in the environment can see files far outside `.venv`.

| A virtual environment separates | It does **not** separate |
| --- | --- |
| Installed third-party packages | Your files |
| The `python` and `pip` commands used when activated | Your network access |
|  | Your user permissions and operating system |

So it is **not a safety box** for untrusted code. Installing a package can also run other people's code, so check the spelling of a name before you install it.

#### A file of yours can hide a module

In a throwaway folder, save `calendar.py`:

```python
note = "dentist on Friday"
```

Beside it, save `check_year.py`:

```python
import calendar

print(calendar.isleap(2028))
```

Running `python check_year.py` raises `AttributeError: module 'calendar' has no attribute 'isleap'` (newer Python versions may add a hint). Your script's folder is searched before the standard library, so **your** file won.

The fix is to rename your file, for example to `my_calendar.py`. Avoid naming files after modules you import, such as `math.py`, `calendar.py`, or `pytest.py`.

#### When the procedure breaks

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| `ModuleNotFoundError` after installing | Installed into a different environment | Compare `sys.executable` with the `Location:` from `pip show` |
| `SyntaxError` on `python -m pip ...` | Typed at `>>>` | `exit()`, then type it in the terminal |
| PowerShell says running scripts is disabled | Its safety setting blocks activation | Call `.venv\Scripts\python.exe` directly, or ask whoever manages the computer about the setting |
| Creating `.venv` fails mentioning `ensurepip` (Debian/Ubuntu) | The system is missing environment support | Install the system package the message names, then recreate `.venv` |
| `externally-managed-environment` | You are installing into a Python managed by your system | Create and use a virtual environment |
| Environment stops working after you move or rename folders | It stores full paths | Delete `.venv`, create it again, reinstall |

One more boundary: the install name and the import name can differ. For example, you install `scikit-learn` but write `import sklearn`. Check the library's documentation.

---

### Exit Check (Unassisted Problem & Transfer)

Close this unit and your earlier files. Use only your memory and the error messages you get.

> [!question] Unassisted build
>
> 1. Create a new folder `exit_check` **outside** `unit7`, with a fresh environment.
> 2. From a blank file, write `report.py` that prints:
>    - the interpreter path
>    - whether it is in a virtual environment (`True` or `False`)
>    - the greatest common divisor of 84 and 36, with an `assert` checking it
>    - whether 2028 is a leap year, using the `calendar` module
>    - the file from which `pytest` was loaded
> 3. Run it **before** installing anything. Predict what appears.
> 4. Make it work, then show the installed packages.
>
> **Pass:** all five values print, `True` appears for the environment, and both displayed paths are inside `exit_check/.venv`.

> [!check]- Answer & Why
>
> 
>
```text
mkdir exit_check
cd exit_check
python -m venv .venv
source .venv/bin/activate          (use your Windows line if needed)
python report.py                   (fails)
python -m pip install pytest
python report.py                   (works)
python -m pip list
```
>
> If you are still inside `unit7`, run `cd ..` before `mkdir`.
>
> 
>
```python
import calendar
import sys
from math import gcd

import pytest

print("interpreter:", sys.executable)
print("in a virtual environment:", sys.prefix != sys.base_prefix)
assert gcd(84, 36) == 12
print("gcd:", gcd(84, 36))
print("2028 is a leap year:", calendar.isleap(2028))
print("pytest loaded from:", pytest.__file__)
```
>
> **Before installing:** if `import pytest` is near the top, **nothing** prints. The script stops at that line with `ModuleNotFoundError`, so later lines never run. If you imported it lower down, the lines above it print first.
>
> **Why the other imports need no install:** `calendar`, `sys`, and `math` belong to the standard library.
>
> **Results:** the gcd is `12` and the leap-year line shows `True`.

> [!question] Transfer 1: the wandering terminal  
> You activate Project A's environment. Then you `cd` into Project B, which has its own `.venv`, and run `python -m pip install pytest`. Which environment receives `pytest`? How would you correct course?

> [!check]- Answer & Why  
> **Project A's.** Activation belongs to the terminal window and does not follow your working directory. Changing folders does not switch environments.
>
> Run `deactivate`, activate B's `.venv`, confirm with `sys.executable`, and install again.

> [!question] Transfer 2: judge the advice  
> A classmate says: "This script from a stranger might delete files. Run it inside a virtual environment and your files will be safe." Is this right?

> [!check]- Answer & Why  
> **No.** The environment separates installed packages only. The script runs with your user permissions and can reach whatever files you can, as `peek.py` showed for reading. Do not run code you do not trust on the strength of a `.venv`.

---

### Retention Anchors

**The routine:** create → activate → verify → install → verify.

```text
python -m venv .venv
(activate)
python -m pip install <name>
python -m pip show <name>
```

**Decision triggers**

- New project: make a new `.venv`.
- `ModuleNotFoundError`: ask "**which interpreter** is running, and is the package installed **there**?"
- A standard module is missing a name it should have: look for a file of yours with the same name.

**Invariants**

- `import` loads and binds a name. It never installs.
- Installed packages belong to one environment.
- Activation affects one terminal window, not a folder.
- A virtual environment is not a virtual machine.

**Error traps**

- Trusting the `(.venv)` label without checking `sys.executable`.
- Typing terminal commands at `>>>`.
- Using a bare `pip` when you mean "the `pip` of this `python`".

**Up next (ch00.it08):** how values are stored as bytes, and why `0.1 + 0.2` does not give exactly `0.3`.
