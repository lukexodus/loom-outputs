## Protocols: Typing by Shape

### Advance Organizer

You can already write classes, share behaviour by inheritance, and check type hints with mypy or pyright. This unit solves a problem those tools leave open: **a function needs "anything that can do X", and the classes that can do X are not related to each other.**

The most common case is testing. Your real code sends a message, and your test must not send anything.

| Term | Plain meaning |
| --- | --- |
| **Runtime** | While Python is executing your code |
| **Static** | Before execution, by a tool that only reads your code |
| **Signature** | A method's parameter names, parameter types and return type |
| **Interface** | The methods a caller relies on |
| **Fake** | A small working stand-in used in tests in place of the real object |

The "shape" in this unit means which methods an object has and what their signatures are. You will also debug grid shapes `(rows, columns)`, using plain lists because array libraries have not been introduced yet.

> [!question] Entry Prediction  
> These two classes share no parent.
>
> 
>
```python
class ConsoleSender:
    def send(self, to, text):
        print(to, text)

class Silent:
    pass

def remind(sender, balances):
    for name, owed in balances.items():
        if owed > 0:
            sender.send(name, "Please pay")
```
>
> What happens with `remind(Silent(), {"Ben": 0})`? What happens with `remind(Silent(), {"Ana": 50})`?

> [!check]- Answer & Why  
> The first call finishes with no error. `owed > 0` is false, so Python never looks for `send`.
>
> The second raises `AttributeError: 'Silent' object has no attribute 'send'`. Python looks for `send` only when the line `sender.send(...)` runs. A mistake can therefore hide until a particular input reaches that line.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete behaviour (duck typing)

A second class, unrelated to the first, records messages instead of printing them:

```python
class RecordingSender:
    def __init__(self):
        self.sent = []

    def send(self, to, text):
        self.sent.append((to, text))
```

Trace `remind(fake, {"Ana": 50, "Ben": 0})`, where `fake = RecordingSender()`:

| name | owed | `owed > 0` | What Python does | `fake.sent` afterwards |
| --- | --- | --- | --- | --- |
| Ana | 50 | True | finds `send` on `fake`, calls it | `[("Ana", "Please pay")]` |
| Ben | 0 | False | nothing | unchanged |

`remind` never asks which class `sender` is. It only tries to use `send`. This is **duck typing**: an object is usable if it has the behaviour the code asks for ("if it quacks like a duck").

#### Step 2: Which type hint?

You want the checker to catch the `Silent` mistake before the program runs. What should you write after `sender:`?

| Hint | Accepts the recording fake? | Allows `sender.send(...)`? |
| --- | --- | --- |
| `ConsoleSender` | No, it is a different class | Yes |
| `object` | Yes | No, `object` has no `send` |
| a **Protocol** describing `send` | Yes | Yes |

`typing.Protocol` lets you write down a shape as a type.

#### Step 3: Worked example

Save this as `reminders.py`:

```python
from typing import Protocol

class Sender(Protocol):
    def send(self, to: str, text: str) -> None: ...

class ConsoleSender:
    def send(self, to: str, text: str) -> None:
        print(f"To {to}: {text}")

class RecordingSender:
    def __init__(self) -> None:
        self.sent: list[tuple[str, str]] = []

    def send(self, to: str, text: str) -> None:
        self.sent.append((to, text))

def remind(sender: Sender, balances: dict[str, int]) -> int:
    count = 0
    for name, owed in balances.items():
        if owed > 0:
            sender.send(name, f"You owe {owed}")
            count += 1
    return count

if __name__ == "__main__":
    remind(ConsoleSender(), {"Ana": 50, "Ben": 0})
```

Why each part is there:

1. `class Sender(Protocol)` says "this class describes a shape".
2. The `...` is a real Python value used here as a placeholder body. The method states a signature and does no work.
3. `ConsoleSender` and `RecordingSender` do **not** name `Sender` anywhere.
4. `remind` is annotated with `Sender`, so the checker lets it use only what `Sender` lists.
5. The last line passes a `ConsoleSender` where a `Sender` is expected, so the checker compares the two there.

Save this beside it as `test_reminders.py`:

```python
from reminders import RecordingSender, remind

def test_only_debtors_are_reminded() -> None:
    fake = RecordingSender()

    count = remind(fake, {"Ana": 50, "Ben": 0})

    assert count == 1
    assert fake.sent == [("Ana", "You owe 50")]
```

Run all three:

```text
python reminders.py                              -> To Ana: You owe 50
python -m mypy reminders.py test_reminders.py    -> Success: no issues found in 2 source files
python -m pytest test_reminders.py               -> 1 passed
```

The fake lets the test inspect exactly what would have been sent, without reading printed output.

```mermaid
flowchart LR
    F["remind(sender: Sender)"] -->|relies only on| P["Sender protocol: send(to, text)"]
    C["ConsoleSender (real)"] -.->|shape matches| P
    R["RecordingSender (fake)"] -.->|shape matches| P
```

#### Step 4: The abstract rule

A class satisfies a Protocol when, **for every member the Protocol lists**:

1. the class has a member with that name,
2. it accepts every call the Protocol allows, and
3. what it returns fits the return type the Protocol promises.

Extra methods and attributes are fine. No parent class is required. Matching by shape is called **structural** typing. Matching by family tree is called **nominal** typing.

#### Faded example

> [!question] Fill the three blanks  
> `convert` needs anything that can give an exchange rate. `FixedRate` is the test fake.
>
> 
>
```python
from typing import Protocol

class RateSource(______):                     # blank 1
    def rate(self, currency: str) -> float: ...

class TableRates:
    def __init__(self, table: dict[str, float]) -> None:
        self.table = table

    def rate(self, currency: str) -> float:
        return self.table[currency]

class FixedRate:
    def __init__(self, value: float) -> None:
        self.value = value
        self.asked: list[str] = []

    ______________________________            # blank 2: the method header
        self.asked.append(currency)
        return self.value

def convert(source: ______, amount: float, currency: str) -> float:  # blank 3
    return amount * source.rate(currency)

fake = FixedRate(2.0)
assert convert(fake, 10.0, "USD") == 20.0
assert fake.asked == ["USD"]
```

> [!check]- Answer & Why
>
> 1. `Protocol`: this marks `RateSource` as a shape description.
> 2. `def rate(self, currency: str) -> float:` must match the name, parameter and return type that `convert` relies on.
> 3. `RateSource`: naming `TableRates` here would make the checker reject the fake.

### First-Principles Mechanism & Misconceptions

#### Two readers of one file

|  | Type checker | Python |
| --- | --- | --- |
| When | Before running | While running |
| Reads hints to judge your code? | Yes | No |
| Compares a class with a Protocol | Where an object is used **as** that Protocol | Not during ordinary calls |

The middle column has two consequences:

- A class with a wrong method produces no Protocol error if it is never passed or assigned where the Protocol is expected.
- By default, mypy skips the body of a function with no annotations at all. Write `-> None` on your tests, or mypy will not check how they use your fake.

#### Misconception 1: "A class must inherit from the Protocol"

> [!question] Predict  
> A teammate says mypy will reject `RecordingSender` until you write `class RecordingSender(Sender):`. Are they right?

> [!check]- Answer & Why  
> **Refute:** no. You ran the checker on the version without a parent and got `Success`. It compares members and signatures at the call `remind(fake, ...)`.
>
> **Repair:** "Inheritance declares a family relationship. A Protocol describes a required shape." Listing `Sender` as a parent is allowed, but it is not needed. This also means your class can satisfy a Protocol written later by someone else.

#### Misconception 2: "A Protocol enforces signatures while the program runs"

> [!question] Predict  
> Add these to `reminders.py` and run each call with `python`, without a checker. What happens?
>
> 
>
```python
class IntTo:
    def send(self, to: int, text: str) -> None:
        print(to, text)

class NoText:
    def send(self, to: str) -> None:
        print(to)

remind(IntTo(), {"Ana": 50})    # call A
remind(NoText(), {"Ana": 50})   # call B
```

> [!check]- Answer & Why  
> **A** prints `Ana You owe 50` with no error, even though `"Ana"` is not an `int`. Python does not enforce the hint.
>
> **B** raises `TypeError: NoText.send() takes 2 positional arguments but 3 were given`. This is the ordinary error for a bad call, raised at the moment of the call. The Protocol played no part.
>
> **Repair:** "The checker enforces the Protocol. Python just attempts the call." A checker rejects both A and B.

#### Boundary: `runtime_checkable`

`isinstance(obj, SomeClass)` is a built-in that answers True or False: is `obj` an instance of that class? On a Protocol it raises `TypeError`, unless you add the `@runtime_checkable` decorator:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Sender(Protocol):
    def send(self, to: str, text: str) -> None: ...
```

Even then, it checks only that the listed names **exist**:

| `isinstance(x, Sender)` where `x`... | Result |
| --- | --- |
| has `send(self, to: str)`, which is missing a parameter | `True` |
| has a class attribute `send = 5`, which is not even callable | `True` |
| has nothing called `send` | `False` |

So `True` does **not** mean the call will work.

### Contrasting Cases

#### Verdicts against `Sender`

These results were checked with mypy 2.5.0 and pyright.

| The class defines | mypy | pyright | Reason |
| --- | --- | --- | --- |
| `send(self, to: str, text: str) -> None` | accept | accept | Exact match |
| the same plus `urgent: bool = False` | accept | accept | A two-argument call still works |
| `send(self, to: str) -> None` | reject | reject | Cannot take `text` |
| `deliver(self, to: str, text: str) -> None` | reject | reject | No member named `send` |
| `send(self, to: int, text: str) -> None` | reject | reject | Cannot take a `str` for `to` |
| `send(self, to: str, text: str) -> bool` | reject | reject | Protocol promises `None` |
| `send(self, recipient: str, body: str) -> None` | **accept** | **reject** | A call using `to=` would fail |

Copy the parameter names exactly. The last row shows that checkers can differ.

#### Shape debugging: two layouts and two bugs

`total` works on any grid that reports its shape and returns a cell. Save this as `grids.py`:

```python
from typing import Protocol

class Grid(Protocol):
    def shape(self) -> tuple[int, int]: ...
    def get(self, row: int, col: int) -> float: ...

class NestedGrid:
    def __init__(self, rows: list[list[float]]) -> None:
        self.rows = rows

    def shape(self) -> tuple[int, int]:
        return (len(self.rows), len(self.rows[0]))

    def get(self, row: int, col: int) -> float:
        return self.rows[row][col]

class FlatGrid:
    def __init__(self, values: list[float], n_cols: int) -> None:
        self.values = values
        self.n_cols = n_cols

    def shape(self) -> tuple[int, int]:
        return (len(self.values) // self.n_cols, self.n_cols)

    def get(self, row: int, col: int) -> float:
        return self.values[row * self.n_cols + col]

def total(grid: Grid) -> float:
    n_rows, n_cols = grid.shape()
    result = 0.0
    for row in range(n_rows):
        for col in range(n_cols):
            result += grid.get(row, col)
    return result
```

`NestedGrid` and `FlatGrid` store data differently, yet both satisfy `Grid`. These examples assume non-empty, rectangular data.

> [!question] Find the bugs  
> Add these two classes and predict: (1) which one the checker rejects, and (2) what each `print` does.
>
> 
>
```python
class ListShapeGrid:                      # non-example
    def shape(self) -> list[int]:
        return [2, 3]

    def get(self, row: int, col: int) -> float:
        return 1.0

class SwappedGrid(NestedGrid):
    def shape(self) -> tuple[int, int]:
        return (len(self.rows[0]), len(self.rows))

print(total(ListShapeGrid()))
print(total(SwappedGrid([[1.0, 2.0], [3.0, 4.0]])))
print(total(SwappedGrid([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])))
```

> [!check]- Answer & Why  
> The checker rejects only `ListShapeGrid`, because `list[int]` is not `tuple[int, int]`. Running with plain Python still prints `6.0`, since a two-item list can be unpacked.
>
> The square `SwappedGrid` prints `10.0`, which is correct by luck: swapping 2 and 2 changes nothing.
>
> The 2×3 one raises `IndexError`. Its shape claims `(3, 2)`, so the loop eventually asks for row 2, and only rows 0 and 1 exist.
>
> **Boundary:** a checker compares types, not meaning. `(cols, rows)` and `(rows, cols)` are both `tuple[int, int]`. Test shapes with a non-square grid: `assert grid.shape() == (2, 3)`.

### Exit Check (Unassisted Production)

Close the examples above before you start.

> [!question] 1. Mechanism recall  
> In your own words: what decides whether a class satisfies a Protocol, who checks it, and when?

> [!check]- Answer & Why  
> The members and their signatures decide it, not the parent classes. A static checker compares them, before the program runs, at places where the object is used as the Protocol type. Ordinary Python calls do no such comparison.

> [!question] 2. Discrimination  
> For each class, predict three things: the mypy verdict on `welcome(X())`, the result of `isinstance(X(), Greeter)`, and what happens when that one call runs under `python`.
>
> 
>
```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Greeter(Protocol):
    def greet(self, name: str) -> str: ...

class A:
    def greet(self, name: str) -> str:
        return "Hi " + name

class B:
    def greet(self) -> str:
        return "Hi"

class C:
    def greet(self, name: str) -> int:
        return len(name)

class D:
    def hello(self, name: str) -> str:
        return "Hello " + name

def welcome(g: Greeter) -> None:
    print(g.greet("Ana"))
```

> [!check]- Answer & Why
>
| Class | mypy | `isinstance` | Running it | Why |
| --- | --- | --- | --- | --- |
| A | accept | True | prints `Hi Ana` | Full match |
| B | reject | True | `TypeError` | The name exists, but it cannot take the argument |
| C | reject | True | prints `3` | Wrong return type, which Python does not check |
| D | reject | False | `AttributeError` | No `greet` at all |
>
> C is the dangerous one: the program carries on with a wrong kind of value.

> [!question] 3. Novel transfer: write it from a blank file  
> Create `stock.py` and `test_stock.py`.
>
> - A Protocol `StockSource` with `quantity(item)`, returning an `int`.
> - `FileStock(path)`, which reads lines such as `rice,2` from a text file. A missing item counts as 0.
> - `FakeStock(counts)`, backed by a dictionary, with the same missing-item rule.
> - `to_reorder(source, items, minimum)`, returning the items whose quantity is **below** `minimum`, in input order.
> - A `__main__` block that runs the function once.
> - Parametrized tests using the fake (empty, below, exactly at the minimum, missing), plus one `tmp_path` test for `FileStock`.
>
> Helpful fact: `path.write_text("...")` writes a string into the file at `path`, and `str(path)` turns that path into a string.
>
> Run `python stock.py`, `python -m mypy stock.py test_stock.py` and `python -m pytest test_stock.py`.

> [!check]- Answer & Why  
> `stock.py`:
>
> 
>
```python
from typing import Protocol


class StockSource(Protocol):
    def quantity(self, item: str) -> int: ...


class FileStock:
    def __init__(self, path: str) -> None:
        self.path = path

    def quantity(self, item: str) -> int:
        with open(self.path) as file:
            for line in file:
                name, count = line.strip().split(",")
                if name == item:
                    return int(count)
        return 0


class FakeStock:
    def __init__(self, counts: dict[str, int]) -> None:
        self.counts = counts

    def quantity(self, item: str) -> int:
        return self.counts.get(item, 0)


def to_reorder(source: StockSource, items: list[str], minimum: int) -> list[str]:
    return [item for item in items if source.quantity(item) < minimum]


if __name__ == "__main__":
    fake = FakeStock({"rice": 2, "eggs": 30})
    print(to_reorder(fake, ["rice", "eggs"], 5))
```
>
> `test_stock.py`:
>
> 
>
```python
from pathlib import Path

import pytest

from stock import FakeStock, FileStock, to_reorder


@pytest.mark.parametrize(
    "counts, items, expected",
    [
        ({}, [], []),
        ({"rice": 2}, ["rice"], ["rice"]),
        ({"rice": 5}, ["rice"], []),
        ({"eggs": 30}, ["rice", "eggs"], ["rice"]),
    ],
)
def test_to_reorder(
    counts: dict[str, int], items: list[str], expected: list[str]
) -> None:
    assert to_reorder(FakeStock(counts), items, 5) == expected


def test_file_stock(tmp_path: Path) -> None:
    path = tmp_path / "stock.txt"
    path.write_text("rice,2\neggs,30\n")
    source = FileStock(str(path))

    assert to_reorder(source, ["rice", "eggs", "milk"], 5) == ["rice", "milk"]
```
>
> Expected: `['rice']`, no mypy issues, and 5 tests passed.
>
> **Why the last test calls `to_reorder`:** that call makes the checker compare `FileStock` with `StockSource`. Calling only `source.quantity(...)` would test behaviour but not that match.

> [!question] 4. Break it, then diagnose  
> Rename `FakeStock.quantity` to `qty`. Before running anything, predict what mypy says and how many tests fail.

> [!check]- Answer & Why  
> mypy rejects each place where a `FakeStock` is passed to `to_reorder`. pytest shows **3 failed, 2 passed**. The empty-list case passes because `quantity` is never looked up, and the `FileStock` test does not use the fake. The checker finds the mismatch even on the path that the empty test misses.

> [!question] 5. Spiral link: errors versus sources  
> In the previous unit, your custom errors had to inherit from `Exception`. Why does `FakeStock` need no parent, while a custom error does?

> [!check]- Answer & Why  
> `raise` and `except` work at runtime using the family tree (nominal). A class outside the exception tree cannot be raised, and `except SomeError` catches that class and its subclasses. `StockSource` is matched by shape (structural), for the checker. Use inheritance when you need an is-a relationship or inherited code. Use a Protocol when you only need certain behaviour.

### Retention Anchors

**Primitives**

- **Duck typing:** Python uses whatever object has the requested member, at the moment of the request.
- **Protocol:** a type that describes a required shape.
- **Fake:** a simple stand-in that gives fixed answers or records calls.

**Causal edges**

- Function relies only on a Protocol → unrelated real and fake classes can both be passed to it.
- Object used as a Protocol type → the checker compares members and signatures there.
- Python ignores the hints → a mismatch fails only if the code hits it, and may give wrong results silently.

**Refuted misconceptions**

- ~~A class must inherit from the Protocol.~~ A matching shape is enough.
- ~~The Protocol guards calls at runtime.~~ `runtime_checkable` checks only that names exist.
- ~~A passing type check proves the shape is right in every sense.~~ Swapped rows and columns still type-check.
