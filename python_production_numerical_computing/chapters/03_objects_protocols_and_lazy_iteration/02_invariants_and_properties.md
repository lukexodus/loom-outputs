## Invariants and Properties

### Advance Organizer

**Where you are:** Chapter 3, Objects, Protocols, and Lazy Iteration, unit 2.

**What you already have:**

- **Classes and instances (ch03.it01):** `__init__` stores data on `self`, and `obj.m(x)` means `Class.m(obj, x)`.
- **Exceptions as contracts (ch02.it03):** a function raises an exception when a caller breaks its rules.
- **Decorators (ch02.it04):** `@name` above a `def` passes that function to `name` and rebinds the function's name to the result.

**The problem:** a class that only *stores* data accepts nonsense such as a negative balance. The program keeps running, and the damage shows up later, far from its cause.

**You will learn three ideas:**

1. A **class invariant** is a sentence about an object's data that must stay true.
2. **`@property`** is a method that callers read as if it were a plain attribute.
3. **Guarding state changes** means checking every change before making it.

**Public interface** means the names *without* a leading underscore, which callers are meant to use.

> [!question] Entry Prediction  
> `@property` is new. You know the `@` syntax, so guess what this particular decorator does. Write down what lines A, C, and D do.
>
> 
>
```python
class Account:
    def __init__(self, opening: int) -> None:
        self._balance = opening

    @property
    def balance(self) -> int:
        return self._balance

a = Account(100)
print(a.balance)      # line A
a._balance = -50      # line B
print(a.balance)      # line C
a.balance = 500       # line D
```

> [!check]- Answer & Why
>
> - **A prints `100`.** There are no `()`, yet the method runs. `@property` turns attribute reading into a method call.
> - **C prints `-50`.** Line B succeeds because the underscore does not block anything.
> - **D raises `AttributeError`.** The property has no *setter* (a method that handles assignment), so assigning to `balance` is refused. On Python 3.12 the message is `property 'balance' of 'Account' object has no setter`.
>
> The property closes one route to the data. The underscore only *asks* callers to stay away from the other.

---

### Concrete-to-Abstract Model

#### A grounded failure

```python
class Account:
    def __init__(self, opening: int) -> None:
        self.balance = opening

account = Account(100)
account.balance = account.balance - 150
print(account.balance)   # -50, and no error
```

| Step | `account.balance` | Is "balance is never negative" true? |
| --- | --- | --- |
| after `Account(100)` | 100 | yes |
| after subtracting 150 | -50 | **no**, and nothing noticed |

The rule existed only in the programmer's head. The fix is to write it in the class and make every public route check it.

#### The structure

```mermaid
flowchart TD
    A["Caller requests a change through a public method"] --> B{"Would the new state obey the rule?"}
    B -- "yes" --> C["Change the stored data"]
    B -- "no" --> D["Raise an exception, data untouched"]
    C --> E["Rule is still true"]
    D --> E
    F["Caller writes to an underscore name directly"] -. "skips the check" .-> G["Rule may now be false"]
```

#### The general idea

A **class invariant** is a statement that is true:

- after `__init__` finishes, **and**
- after every public operation finishes, **including one that raised**.

It may be briefly false *in the middle* of a method. It must be true again before the method hands control back.

To protect it, find every **door**, meaning each way the data can be created or changed:

| Door | Guard |
| --- | --- |
| Construction | Check in `__init__` |
| A method that changes data | Check, *then* change |
| Assignment `obj.name = value` | A property setter, or no setter at all |
| Handing out stored data | Return a value the caller cannot use to change yours |

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: an account, built from a blank file

This follows the signature-first, test-first workflow from ch02.it07.

**Step 1. Write the invariant.** "Balance is never negative." This sentence tells you what to check.

**Step 2. List the doors.** Opening, depositing, withdrawing, and reading. There is deliberately **no** door for assigning a balance, because money should move only through a deposit or withdrawal.

**Step 3. Write the tests, including the illegal cases.** Type this as `test_account.py`:

```python
import pytest

from account import Account

def test_legal_changes() -> None:
    account = Account(100)
    account.deposit(50)
    account.withdraw(150)
    assert account.balance == 0

def test_negative_opening_rejected() -> None:
    with pytest.raises(ValueError):
        Account(-1)

@pytest.mark.parametrize("amount", [0, -5])
def test_bad_deposit_changes_nothing(amount: int) -> None:
    account = Account(100)
    with pytest.raises(ValueError):
        account.deposit(amount)
    assert account.balance == 100

@pytest.mark.parametrize("amount", [101, 0, -5])
def test_bad_withdraw_changes_nothing(amount: int) -> None:
    account = Account(100)
    with pytest.raises(ValueError):
        account.withdraw(amount)
    assert account.balance == 100

def test_balance_cannot_be_assigned() -> None:
    account = Account(100)
    with pytest.raises(AttributeError):
        account.balance = 500  # type: ignore[misc]
    assert account.balance == 100
```

Each rejection test asserts **two** things: the call raised, and the data did not move. The `# type: ignore[misc]` comment silences the type checker on a line that breaks the rule on purpose.

**Step 4. Write the class** as `account.py` in the same folder:

```python
class Account:
    """Invariant: balance is never negative."""

    def __init__(self, opening: int) -> None:
        if opening < 0:                       # door 1: construction
            raise ValueError(f"opening balance must be >= 0, got {opening}")
        self._balance = opening

    @property
    def balance(self) -> int:                 # read door, no setter
        return self._balance

    def deposit(self, amount: int) -> None:
        if amount <= 0:                       # a negative deposit is a hidden withdrawal
            raise ValueError(f"deposit must be positive, got {amount}")
        self._balance += amount

    def withdraw(self, amount: int) -> None:
        if amount <= 0:                       # a negative withdrawal is a hidden deposit
            raise ValueError(f"withdrawal must be positive, got {amount}")
        if amount > self._balance:            # would break the invariant
            raise ValueError(f"cannot withdraw {amount} from {self._balance}")
        self._balance -= amount               # change only after every check
```

**Step 5. Run it** with your virtual environment active: `python -m pytest -q`. You should see 8 passed.

**Why check before changing?** Compare this wrong version:

```python
    def withdraw(self, amount: int) -> None:
        self._balance -= amount               # changes first
        if self._balance < 0:
            raise ValueError("insufficient")  # too late
```

| `withdraw(101)` from 100 | Wrong order | Check first |
| --- | --- | --- |
| Stored value when the exception is raised | -1 | 100 |
| Value after the caller catches it | **-1** | 100 |

Raising an exception does **not** undo earlier assignments.

#### Worked example: when assignment *should* be allowed

A thermostat target is something callers set directly. Give the property a setter:

```python
class Thermostat:
    """Invariant: target is from 16 to 30."""

    def __init__(self, target: int) -> None:
        self.target = target          # runs the setter, so one check covers both doors

    @property
    def target(self) -> int:
        return self._target

    @target.setter
    def target(self, value: int) -> None:
        if value < 16 or value > 30:
            raise ValueError(f"target must be 16 to 30, got {value}")
        self._target = value          # the underscore name holds the data
```

- `@target.setter` attaches a second function to the `target` property. Both functions must be named `target`.
- `room.target = 40` now calls the setter, which raises.
- **Trap:** writing `self.target = value` *inside* the setter calls the setter again, forever, until Python raises `RecursionError`.

#### Faded step: a grid with a shape

NumPy arrays come later, so shape practice here uses a flat list and the row-major rule `position = row * n_cols + col`. A 3 × 4 grid has these positions:

|  | col 0 | col 1 | col 2 | col 3 |
| --- | --- | --- | --- | --- |
| **row 0** | 0 | 1 | 2 | 3 |
| **row 1** | 4 | 5 | 6 | 7 |
| **row 2** | 8 | 9 | 10 | 11 |

> [!question] Shape-debugging prediction  
> Suppose a `put(row, col, value)` method does **no** checking and just runs `cells[row * 4 + col] = value`. Which cell changes, or what error appears, for each call?
>
> 1. `put(0, 4, 9)`
> 2. `put(1, -1, 9)`
> 3. `put(-1, 0, 9)`
> 4. `put(3, 0, 9)`

> [!check]- Answer & Why
>
> 1. Position 4, so **cell (1, 0)** changes. Column 4 spilled into the next row.
> 2. Position 3, so **cell (0, 3)** changes.
> 3. Position -4. A negative list index counts from the end, giving position 8, **cell (2, 0)**.
> 4. Position 12 is past the end, so `IndexError`.
>
> Only call 4 fails loudly. The other three silently corrupt data, so check `row` and `col` separately. Checking the final position is not enough.

> [!question] Fill the three blanks  
> Type this as `grid.py`. In `tuple[int, ...]`, the `...` means "any number of ints". The invariant also requires `reshape` to keep every cell.
>
> 
>
```python
class Grid:
    """Invariant: both sizes >= 1 and len(cells) == n_rows * n_cols."""

    def __init__(self, n_rows: int, n_cols: int) -> None:
        if n_rows < 1 or n_cols < 1:
            raise ValueError("both sizes must be at least 1")
        self._n_rows = n_rows
        self._n_cols = n_cols
        self._cells = [0] * (n_rows * n_cols)

    @property
    def shape(self) -> tuple[int, int]:
        return (self._n_rows, self._n_cols)

    @property
    def cells(self) -> tuple[int, ...]:
        return tuple(self._cells)

    def put(self, row: int, col: int, value: int) -> None:
        if ...:  # BLANK 1: which (row, col) pairs are illegal?
            raise IndexError(f"({row}, {col}) is outside shape {self.shape}")
        self._cells[row * self._n_cols + col] = value

    def reshape(self, n_rows: int, n_cols: int) -> None:
        if ...:  # BLANK 2: which new shapes are illegal?
            raise ValueError(f"cannot reshape {self.shape} to ({n_rows}, {n_cols})")
        ...      # BLANK 3: make the change
```
>
> Then write one test showing that a rejected reshape leaves `shape` unchanged.

> [!check]- Answer & Why
>
> 
>
```python
# BLANK 1
if row < 0 or row >= self._n_rows or col < 0 or col >= self._n_cols:

# BLANK 2
if n_rows < 1 or n_cols < 1 or n_rows * n_cols != len(self._cells):

# BLANK 3
self._n_rows = n_rows
self._n_cols = n_cols
```
>
> Test, saved as `test_grid.py`:
>
> 
>
```python
import pytest

from grid import Grid


@pytest.mark.parametrize("n_rows, n_cols", [(5, 2), (-3, -4), (0, 12)])
def test_bad_reshape_changes_nothing(n_rows: int, n_cols: int) -> None:
    grid = Grid(3, 4)
    with pytest.raises(ValueError):
        grid.reshape(n_rows, n_cols)
    assert grid.shape == (3, 4)
```
>
> **Why the size checks matter:** `(-3) * (-4)` is 12, so the product test alone would accept a negative shape.
>
> **Why there is no `n_rows` setter:** changing one size alone would break the invariant. Values that must agree are changed together in one method.

#### Misconception 1: "A leading underscore makes an attribute inaccessible"

**False.** Line B of your entry prediction wrote to `_balance` without any error. The Python tutorial states that instance variables that cannot be accessed except from inside an object don't exist in Python. It describes the underscore as a convention marking a name as a non-public part of the API ([Python tutorial, Private Variables](https://docs.python.org/3/tutorial/classes.html)). [docs.python.org](https://docs.python.org/3/tutorial/classes.html)

So an underscore is a sign that says "do not touch", not a lock.

#### Misconception 2: "Every attribute needs a getter and a setter"

**False.** A *getter* reads a value and a *setter* assigns one. If there is no rule, a plain attribute is correct:

```python
class Resident:
    def __init__(self, nickname: str) -> None:
        self.nickname = nickname      # no rule, so no property
```

If a rule appears later, you can turn `nickname` into a property. Callers still write `person.nickname`, because reading invokes the getter and assigning invokes the setter ([Python docs, `property`](https://docs.python.org/3/library/functions.html#property)). You do not need to add `get_nickname()` methods in advance. [docs.python.org](https://docs.python.org/3/builtins/functions.html)

| Situation | Use |
| --- | --- |
| Any value is acceptable | Plain attribute |
| Callers assign it, but there is a rule | Property with setter |
| Callers read it, but must not assign it | Property without setter |
| It changes through a named action | Read-only property plus methods |

#### Boundary conditions: where the guarantee stops

- **Underscore writes** skip every guard.
- **Type hints are not enforced while the program runs.** `Account(100).deposit(2.5)` leaves a balance of `102.5`. A type checker can flag it, but `Account` as written does not reject it.
- **A tuple copy is shallow.** It protects a list of ints or strings. If the items were themselves mutable, callers could still change them.

---

### Exit Check (Production & Transfer)

Answer from memory, without scrolling up.

> [!question] 1. Explain the cause  
> A class limits `_names` to 2 entries inside its `add` method. It also has this property, with no setter:
>
> 
>
```python
@property
def names(self) -> list[str]:
    return self._names
```
>
> How can a caller still end up with 3 names? Give the fix and explain why it works.

> [!check]- Answer & Why  
> `obj.names.append("Cy")` breaks the limit. Having no setter blocks only `obj.names = ...`. The getter returns the *same list object* the class stores (aliasing), and `append` mutates it without going through `add`.
>
> Fix: `return tuple(self._names)` and annotate it `tuple[str, ...]`. The caller receives a separate, immutable snapshot with no `append`.

> [!question] 2. Produce it from a blank file  
> Write `roster.py` and `test_roster.py`.
>
> - `Roster(capacity)` starts empty. Capacity is always at least 1.
> - `add(name)` strips surrounding spaces. It rejects blank names, duplicates, and additions to a full roster.
> - `remove(name)` strips too, and rejects a name that is not listed.
> - `capacity` can be read and assigned, but never set below 1 or below the current number of names.
> - `names` lets callers read, but not change, the stored names.
>
> Write the invariant first. Test that each illegal operation raises **and changes nothing**. Then run `python -m pytest -q`.

> [!check]- Answer & Why  
> `roster.py`:
>
> 
>
```python
class Roster:
    """Invariant: capacity >= 1, len(names) <= capacity, names unique and non-blank."""

    def __init__(self, capacity: int) -> None:
        self._names: list[str] = []  # must exist before the setter runs
        self.capacity = capacity

    @property
    def capacity(self) -> int:
        return self._capacity

    @capacity.setter
    def capacity(self, value: int) -> None:
        if value < 1:
            raise ValueError(f"capacity must be at least 1, got {value}")
        if value < len(self._names):
            raise ValueError(f"{len(self._names)} names will not fit in {value}")
        self._capacity = value

    @property
    def names(self) -> tuple[str, ...]:
        return tuple(self._names)

    def add(self, name: str) -> None:
        cleaned = name.strip()
        if cleaned == "":
            raise ValueError("name must not be blank")
        if cleaned in self._names:
            raise ValueError(f"already listed: {cleaned}")
        if len(self._names) >= self.capacity:
            raise ValueError("roster is full")
        self._names.append(cleaned)

    def remove(self, name: str) -> None:
        cleaned = name.strip()
        if cleaned not in self._names:
            raise ValueError(f"not listed: {cleaned}")
        self._names.remove(cleaned)
```
>
> `test_roster.py`:
>
> 
>
```python
import pytest

from roster import Roster


def make_full() -> Roster:
    roster = Roster(2)
    roster.add("Ana")
    roster.add("Ben")
    return roster


@pytest.mark.parametrize("capacity", [0, -1])
def test_bad_initial_capacity(capacity: int) -> None:
    with pytest.raises(ValueError):
        Roster(capacity)


@pytest.mark.parametrize("name", ["", "   ", " Ana ", "Cy"])
def test_bad_add_changes_nothing(name: str) -> None:
    roster = make_full()  # "Cy" fails because the roster is full
    with pytest.raises(ValueError):
        roster.add(name)
    assert roster.names == ("Ana", "Ben")


def test_duplicate_rejected_when_not_full() -> None:
    roster = Roster(3)
    roster.add("Ana")
    with pytest.raises(ValueError):
        roster.add(" Ana ")
    assert roster.names == ("Ana",)


def test_remove_missing_name() -> None:
    roster = make_full()
    with pytest.raises(ValueError):
        roster.remove("Cy")
    assert roster.names == ("Ana", "Ben")


@pytest.mark.parametrize("capacity", [1, 0])
def test_bad_capacity_changes_nothing(capacity: int) -> None:
    roster = make_full()
    with pytest.raises(ValueError):
        roster.capacity = capacity
    assert roster.capacity == 2


def test_legal_shrink_after_remove() -> None:
    roster = make_full()
    roster.remove("Ana")
    roster.capacity = 1
    assert roster.names == ("Ben",)
```
>
> **Why it works:** `capacity` needs a setter because callers assign it, and its rule depends on `_names`. That is why `_names` is created first. `names` has no setter and returns a copy. Every method finishes all checks before it mutates anything.
>
> A full roster can hide a missing duplicate check, since `" Ana "` would be rejected anyway. The separate not-full test catches that.

---

### Retention Anchors

**Core primitives**

- **Invariant:** true after construction and after every public operation, including failed ones.
- **Read-only property:** `@property` above `def x(self)`.
- **Setter:** `@x.setter` above a second `def x(self, value)`, storing into `self._x`.

**Causal edges**

- Change before check → the exception leaves bad data behind.
- Return the stored mutable list → callers bypass your methods.
- `self.x = ...` inside the `x` setter → `RecursionError`.
- Assign through the setter in `__init__` → one rule guards both doors.

**Boundary conditions**

- The guarantee covers the public interface only. An underscore is a convention, not access control.
- Type hints do not validate values at run time.
- Add a property when there is a rule or restriction, not by habit.

**Verification note:** the complete `Account`, `Grid`, `Thermostat`, and `Roster` code passed `mypy --strict` and `ruff check` on Python 3.12.3. The account, grid, and roster tests passed, including a few grid cases beyond those printed here.
