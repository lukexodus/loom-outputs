## Composition, Inheritance, and Domain Errors

**Two refreshers.** A *dataclass* generates `__init__`, `__repr__` and `__eq__` from annotated fields, and `frozen=True` blocks reassigning them. An *exception type* is part of a function's contract: it tells the caller which failure happened, so the caller can decide whether to handle it.

### Advance Organizer

You can already build one class. This unit is about how classes **relate** to each other.

| Relationship | Plain meaning | Problem it solves |
| --- | --- | --- |
| **Composition** ("has-a") | An object stores another object and uses it | Build big things from small parts |
| **Inheritance** ("is-a") | A class starts from another class and adds or changes behavior | Make a more specific version of something |
| **Custom exception hierarchy** | A family tree of your own error types | Let callers catch one failure or a whole group |

The running example is a **grid**: numbers arranged in rows and columns, stored in one flat list. NumPy has not been introduced yet, so you will practice shape debugging in plain Python.

```mermaid
classDiagram
    direction LR
    Grid *-- Shape : has-a
    Grid <|-- LabeledGrid : is-a
    Exception <|-- GridError : is-a
    GridError <|-- ShapeError : is-a
    GridError <|-- CellError : is-a
```

Read the filled diamond as "holds one of these." The hollow triangle points at the **parent** (the class being started from). The class on the other end is the **child**, also called a **subclass**.

> [!question] Entry Prediction  
> Write down all three output lines before reading on.
>
> 
>
```python
class Grid:
    def label(self) -> str:
        return "grid"

    def describe(self) -> str:
        return f"I am a {self.label()}"

class NamedGrid(Grid):          # NamedGrid starts from Grid
    def label(self) -> str:
        return "named grid"

class GridError(Exception):
    pass

class ShapeError(GridError):
    pass

def attempt(error: Exception) -> str:
    try:
        raise error
    except ShapeError:
        return "shape"
    except GridError:
        return "grid"

print(NamedGrid().describe())
print(attempt(ShapeError()))
print(attempt(GridError()))
```

> [!check]- Answer & Why
>
> 
>
```text
I am a named grid
shape
grid
```
>
> - `describe` is written in `Grid`, but `self` is a `NamedGrid`, so `self.label()` searches `NamedGrid` first.
> - A `ShapeError` matches the first clause.
> - A plain `GridError` is **not** a `ShapeError`, so it skips the first clause and matches the second.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete scenario

Two temperature sensors (rows) each record three readings (columns). The shape is `(2, 3)`.

|  | col 0 | col 1 | col 2 |
| --- | --- | --- | --- |
| **row 0** | 20 (position 0) | 21 (position 1) | 23 (position 2) |
| **row 1** | 19 (position 3) | 18 (position 4) | 22 (position 5) |

Position is `row * n_cols + col`.

#### Worked Example 1: composition

A grid **has a** shape and **has a** list of values. Save this as `grid.py`:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Shape:
    rows: int
    cols: int

    def size(self) -> int:
        return self.rows * self.cols

class Grid:
    def __init__(self, shape: Shape, values: list[float]) -> None:
        if len(values) != shape.size():
            raise ValueError("values do not fit shape")
        self.shape = shape            # Grid HAS-A Shape
        self._values = list(values)   # Grid HAS-A list (its own copy)

    def get(self, row: int, col: int) -> float:
        if not (0 <= row < self.shape.rows and 0 <= col < self.shape.cols):
            raise ValueError("cell outside grid")
        return self._values[row * self.shape.cols + col]

    def total(self) -> float:
        return sum(self._values)

    def kind(self) -> str:
        return "Grid"

    def describe(self) -> str:
        return f"{self.kind()} {self.shape.rows}x{self.shape.cols}, total {self.total()}"

if __name__ == "__main__":
    grid = Grid(Shape(2, 3), [20.0, 21.0, 23.0, 19.0, 18.0, 22.0])
    print(grid.get(1, 0))
    print(grid.describe())
```

Running `python grid.py` prints:

```text
19.0
Grid 2x3, total 123.0
```

Why it is built this way:

- `Shape` owns the facts about dimensions. `Grid` asks it (`shape.size()`) instead of repeating the multiplication.
- `list(values)` makes a copy, so a caller who later changes their list cannot break the grid through aliasing.
- The underscore in `_values` is a naming convention meaning "internal, please do not touch from outside."
- We assume `rows` and `cols` are never negative. This unit does not check that.

Trace of `grid.get(1, 0)`:

| Step | Expression | Value |
| --- | --- | --- |
| 1 | `0 <= 1 < 2 and 0 <= 0 < 3` | `True`, so no error |
| 2 | `1 * self.shape.cols + 0` | `3` |
| 3 | `self._values[3]` | `19.0` |

#### Worked Example 2: inheritance and `super()`

Now we want a grid with a name. It should do everything a grid does. Save this as `labeled.py`, next to `grid.py`:

```python
from grid import Grid, Shape

class LabeledGrid(Grid):                  # LabeledGrid IS-A Grid
    def __init__(self, shape: Shape, values: list[float], name: str) -> None:
        super().__init__(shape, values)   # run Grid's setup on THIS object
        self.name = name

    def kind(self) -> str:                # override: replaces Grid.kind
        return f"LabeledGrid '{self.name}'"

if __name__ == "__main__":
    plain = Grid(Shape(1, 2), [1.0, 2.0])
    roof = LabeledGrid(Shape(2, 2), [1.0, 2.0, 3.0, 4.0], "roof")
    grids: list[Grid] = [plain, roof]     # a LabeledGrid is allowed here
    for grid in grids:
        print(grid.describe())
    print([cls.__name__ for cls in LabeledGrid.__mro__])
```

Output:

```text
Grid 1x2, total 3.0
LabeledGrid 'roof' 2x2, total 10.0
['LabeledGrid', 'Grid', 'object']
```

Two new terms:

- To **override** a method is to define, in the child, a method with the same name as one in the parent.
- `__mro__` (*method resolution order*) is the list of classes Python searches, in order. Every class ends at Python's built-in root class, `object`.

`super().__init__(...)` means "continue the search *above* my class, and run that `__init__` on the same `self`." It does not create a second object.

```mermaid
flowchart LR
    R["object named roof"] -->|"start at its class"| L["LabeledGrid: __init__, kind"]
    L -->|"name not found"| G["Grid: __init__, get, total, kind, describe"]
    G -->|"name not found"| O["object"]
    O -->|"name not found"| E["AttributeError"]
```

Trace of `roof.describe()`:

| Call | Search `LabeledGrid` | Search `Grid` | What runs |
| --- | --- | --- | --- |
| `roof.describe()` | not there | found | `Grid.describe` |
| `self.kind()` | **found** | not searched | `LabeledGrid.kind` |
| `self.total()` | not there | found | `Grid.total` |

> [!question] Faded Example A  
> Fill the three blanks, then predict the output.
>
> 
>
```python
from grid import Grid, Shape

class DatedGrid(______):
    def __init__(self, shape: Shape, values: list[float], day: str) -> None:
        ______
        self.day = day

    def describe(self) -> str:
        return f"{______} on {self.day}"

print(DatedGrid(Shape(1, 2), [1.0, 2.0], "Mon").describe())
```

> [!check]- Answer & Why  
> The blanks are `Grid`, `super().__init__(shape, values)` and `super().describe()`.
>
> Output: `Grid 1x2, total 3.0 on Mon`
>
> `super().describe()` reuses the parent's text and then adds to it. `DatedGrid` does not override `kind`, so the search finds `Grid.kind`. Writing `self.describe()` in that blank would call the same method again and again until Python raises `RecursionError`.

#### Worked Example 3: a family of domain errors

A **domain error** is an error named after something that can go wrong in *your problem*: a bad shape or a missing cell. `ValueError` cannot tell a caller which of those happened.

Exception classes use the same inheritance you just learned. Save this as `errors.py`:

```python
class GridError(Exception):
    """Base class: any failure the grid code raises on purpose."""

class ShapeError(GridError):
    def __init__(self, rows: int, cols: int, got: int) -> None:
        super().__init__(f"shape ({rows}, {cols}) needs {rows * cols} values, got {got}")
        self.got = got

class CellError(GridError):
    def __init__(self, row: int, col: int, rows: int, cols: int) -> None:
        super().__init__(f"cell ({row}, {col}) is outside shape ({rows}, {cols})")
        self.row = row
        self.col = col
```

`super().__init__(message)` hands the message to `Exception`, so printing the error shows that sentence. The extra attributes let code read the facts without picking apart the text.

In `grid.py`, add one import and replace the two `raise` lines:

```python
from errors import CellError, ShapeError

# inside __init__:
            raise ShapeError(shape.rows, shape.cols, len(values))
# inside get:
            raise CellError(row, col, self.shape.rows, self.shape.cols)
```

Then save this as `main.py`:

```python
from errors import GridError, ShapeError
from grid import Grid, Shape

def read_cell(values: list[float], row: int, col: int) -> str:
    try:
        grid = Grid(Shape(2, 3), values)
        value = grid.get(row, col)
    except ShapeError as error:           # specific first
        return f"fix the data: only {error.got} values"
    except GridError as error:            # general last
        return f"other grid problem: {error}"
    else:
        return f"value {value}"

if __name__ == "__main__":
    print(read_cell([1.0] * 5, 0, 0))
    print(read_cell([1.0] * 6, 2, 0))
    print(read_cell([1.0] * 6, 1, 2))
```

```text
fix the data: only 5 values
other grid problem: cell (2, 0) is outside shape (2, 3)
value 1.0
```

Which clause catches which error:

| Raised ↓ / clause → | `except ShapeError` | `except CellError` | `except GridError` |
| --- | --- | --- | --- |
| `ShapeError` | catches | no | catches |
| `CellError` | no | catches | catches |
| `GridError` | no | no | catches |

> [!question] Faded Example B  
> Fill the blanks so that existing `except GridError` handlers also catch this new error. Then say whether `except ShapeError` catches it.
>
> 
>
```python
class NegativeValueError(______):
    def __init__(self, value: float) -> None:
        ______(f"negative value: {value}")
        self.value = value
```

> [!check]- Answer & Why  
> The blanks are `GridError` and `super().__init__`.
>
> `except ShapeError` does **not** catch it. The two classes are siblings: they share a parent, but neither is above the other. Its search order is `NegativeValueError → GridError → Exception → BaseException → object`, and `ShapeError` is not on that path.

#### The abstract rules

1. **Has-a:** store the part in an attribute and call its methods.
2. **Method lookup:** `obj.method()` searches the class of `obj` first, then its parents. This holds even when the call is written inside a parent method as `self.method()`.
3. **Catching:** `except X` matches an error whose class is `X` or a descendant of `X`. Clauses are checked from top to bottom, and only the first match runs.
4. **Stand-in rule:** inherit only when the child can be used wherever the parent is expected, keeping every promise the parent makes.

---

### First-Principles Mechanism & Misconceptions

#### Why the rules work

A child class does not receive a pasted copy of the parent's code. It keeps a link to the parent, and Python follows that link when a name is not found. `except` uses the same family links to decide what matches.

This also explains a common crash. An override of `__init__` **replaces** the parent's `__init__`. If `LabeledGrid` omits `super().__init__(...)`, then `shape` and `_values` are never created and the size check never runs. `roof.describe()` then fails with:

```text
AttributeError: 'LabeledGrid' object has no attribute 'shape'
```

#### Misconception 1: "Inheritance is the default way to reuse code"

> [!question] Predict  
> `History` is meant to be an append-only record: nothing may ever be removed. What prints?
>
> 
>
```python
class History(list[float]):
    def record(self, value: float) -> None:
        self.append(value)

history = History()
history.record(20.0)
history.record(21.0)
history.clear()
print(len(history))
```

> [!check]- Answer & Why (Refute and Repair)  
> It prints `0`. The record was erased.
>
> **Refute:** inheriting from `list` reuses `append`, but it also hands callers `clear`, `pop`, `remove` and item assignment. You cannot take only the methods you like.
>
> **Repair:** hold a list and expose only what you promise.
>
> 
>
```python
class History:
    def __init__(self) -> None:
        self._items: list[float] = []

    def record(self, value: float) -> None:
        self._items.append(value)

    def __len__(self) -> int:
        return len(self._items)
```
>
> Now `history.clear()` raises `AttributeError`. A history is not a list that anyone may edit, so it should *have* a list.

#### Misconception 2: "`except ChildError` also catches the parent error"

> [!question] Predict  
> What happens here? Does `next line` print?
>
> 
>
```python
from errors import GridError, ShapeError

try:
    raise GridError("grid is locked")
except ShapeError:
    print("handled")
print("next line")
```

> [!check]- Answer & Why (Refute and Repair)  
> Neither line prints. The program stops with a traceback ending in `errors.GridError: grid is locked`.
>
> **Refute:** matching goes one way. Every `ShapeError` is a `GridError`, but a `GridError` is not necessarily a `ShapeError`.
>
> **Repair:** write `except GridError` if you can really handle every grid failure. Otherwise, let it propagate.
>
> **Related trap:** if `except GridError` comes *above* `except ShapeError`, the second clause can never run. Python gives no warning.

#### Shape debugging: two silent bugs

> [!question] Find both wrong answers  
> Use the values `[20, 21, 23, 19, 18, 22]`, meant to have shape `(2, 3)`.
>
> 1. You delete the bounds check in `get` and call `get(0, 3)` on a `(2, 3)` grid. What happens?
> 2. You build the grid with `Shape(3, 2)` by mistake and call `get(1, 0)`. What happens?

> [!check]- Answer & Why
>
> 1. Position is `0 * 3 + 3 = 3`, so it returns `19`, which belongs to row 1. There is no `IndexError`, because position 3 exists in the flat list. **Check the row and column separately, not only the final position.**
> 2. Position is `1 * 2 + 0 = 2`, so it returns `23` instead of `19`. No `ShapeError` is raised, because `3 * 2` and `2 * 3` both need six values. **A size check cannot detect swapped dimensions.** A test asserting one known cell, such as `get(1, 0) == 19`, can.

#### Where these models stop applying

- This unit uses **one parent per class**. Python allows several, and then `super()` follows the `__mro__`, which may not lead to the parent you expect.
- Composition has a cost: you write a small method for each operation you want to expose.
- Create a new error class when a caller might **handle that failure differently** or needs to tell it apart. Otherwise a built-in exception is enough.
- Base your errors on `Exception`, not `BaseException`. The latter is also above `KeyboardInterrupt`, which is how Ctrl+C stops a program.

---

### Contrasting Cases

**Example 1, has-a.** A report uses a grid, but it is not a grid. Save this as `report.py`:

```python
from grid import Grid, Shape

class Report:
    def __init__(self, title: str, grid: Grid) -> None:
        self.title = title
        self.grid = grid

    def headline(self) -> str:
        return f"{self.title}: total {self.grid.total()}"

if __name__ == "__main__":
    print(Report("Monday", Grid(Shape(1, 2), [1.0, 2.0])).headline())
```

It prints `Monday: total 3.0`. A `LabeledGrid` can also be passed in, because it is a `Grid`.

**Example 2, is-a.** `LabeledGrid` adds a name and changes its description text. Reading cells and totaling behave exactly as before.

**Non-example, looks like is-a but fails.** "A square table is a table" sounds right in English:

```python
class Table:
    def __init__(self, rows: list[list[float]]) -> None:
        self.rows = rows

    def add_row(self, row: list[float]) -> None:
        self.rows.append(row)

class SquareTable(Table):
    def add_row(self, row: list[float]) -> None:
        raise ValueError("adding one row would break the square")

def add_blank_row(table: Table) -> None:
    table.add_row([0.0] * len(table.rows[0]))
```

`add_blank_row` is correct for every `Table` and crashes for a `SquareTable`. A type checker accepts this code, because the method signatures match. It does not verify the behavior you promised.

| Case | Keeps all the other class's promises? | Design |
| --- | --- | --- |
| `Report` and `Grid` | Not a kind of grid at all | Compose |
| `LabeledGrid` and `Grid` | Yes | Inherit |
| `SquareTable` and `Table` | No, `add_row` fails | Do not inherit; hold a `Table` or write a separate class |

The stand-in test is about using an **already built** object. A child's `__init__` may ask for more arguments, as `LabeledGrid` does.

---

### Exit Check (Unassisted Production)

Close the material above before you answer.

> [!question] 1. Mechanism recall  
> In your own words: what does `super().__init__(...)` do, which object does it act on, and what goes wrong if a child's `__init__` leaves it out?

> [!check]- Answer & Why  
> It runs the next `__init__` up the search order (here, the parent's) on the **same** `self`. Without it, the parent's attributes are never created and its validation never runs. The failure often appears later, as an `AttributeError` far from the real mistake.

> [!question] 2. Discrimination  
> Choose compose or inherit for each, with a one-line reason.
>
> - a. A `Playlist` stores songs and must never contain duplicates. Should it build on `list`?
> - b. `FetchTimeoutError` and `FetchError`
> - c. `Invoice` and `Money`
> - d. `LockedCart` and `Cart`, where `Cart` promises that `add_item` works

> [!check]- Answer & Why
>
> - a. **Compose.** `list.append` allows duplicates, so the child would expose a way to break its own rule.
> - b. **Inherit.** A timeout is a fetch failure, and handlers for all fetch failures should catch it.
> - c. **Compose.** An invoice has an amount; it is not an amount of money.
> - d. **Do not inherit.** A locked cart cannot stand in where code expects to add items.

> [!question] 3. Trace  
> Name the `check` method that runs in each call, then give the printed line.
>
> 
>
```python
class SensorError(Exception):
    pass

class OfflineError(SensorError):
    pass

class Sensor:
    def read(self) -> str:
        self.check()
        return "ok"

    def check(self) -> None:
        raise SensorError("unverified")

class RemoteSensor(Sensor):
    def check(self) -> None:
        raise OfflineError("no signal")

def first(sensor: Sensor) -> str:
    try:
        return sensor.read()
    except OfflineError:
        return "A"
    except SensorError:
        return "B"

def second(sensor: Sensor) -> str:
    try:
        return sensor.read()
    except SensorError:
        return "B"
    except OfflineError:
        return "A"

print(first(Sensor()), first(RemoteSensor()), second(RemoteSensor()))
```

> [!check]- Answer & Why  
> Output: `B A B`
>
> 1. `Sensor.check` raises `SensorError`. It skips the `OfflineError` clause and matches `SensorError`.
> 2. `read` is inherited, but `self.check()` finds `RemoteSensor.check`. `OfflineError` matches the first clause.
> 3. The same `OfflineError` is raised, but the parent clause comes first and takes it.

> [!question] 4. Novel transfer: write it from a blank file  
> Write `seating.py` with full type annotations.
>
> - `BookingError`, with two children: `SeatOutOfRangeError` and `SeatTakenError`. Each error takes `(row, col)` and stores both.
> - `Hall(rows, cols)` holds a set of booked `(row, col)` pairs. `book(row, col)` raises the right error or records the seat. `free_count()` returns the number of unbooked seats.
> - `LoggedHall` is a `Hall` with a list `log` of **successful** bookings. Reuse the parent's `book`.
>
> Save these tests as `test_seating.py`:
>
> 
>
```python
import pytest

from seating import BookingError, Hall, LoggedHall, SeatOutOfRangeError, SeatTakenError


def book_corner(hall: Hall) -> None:
    hall.book(0, 0)


@pytest.mark.parametrize("row, col", [(-1, 0), (2, 0), (0, 3)])
def test_outside_hall(row: int, col: int) -> None:
    with pytest.raises(SeatOutOfRangeError):
        Hall(2, 3).book(row, col)


def test_double_booking() -> None:
    hall = Hall(2, 3)
    hall.book(1, 2)
    with pytest.raises(SeatTakenError):
        hall.book(1, 2)
    assert hall.free_count() == 5


def test_logged_hall_stands_in() -> None:
    hall = LoggedHall(2, 3)
    book_corner(hall)
    with pytest.raises(BookingError):
        book_corner(hall)
    assert hall.log == [(0, 0)]
    assert hall.free_count() == 5
```
>
> Run `python -m pytest test_seating.py`, then your type checker and `ruff check .`. All should pass.

> [!check]- Answer & Why
>
> 
>
```python
class BookingError(Exception):
    """Base class for every intentional booking failure."""

    def __init__(self, row: int, col: int) -> None:
        super().__init__(f"cannot book seat ({row}, {col})")
        self.row = row
        self.col = col


class SeatOutOfRangeError(BookingError):
    """The seat does not exist."""


class SeatTakenError(BookingError):
    """The seat is already booked."""


class Hall:
    def __init__(self, rows: int, cols: int) -> None:
        self.rows = rows
        self.cols = cols
        self._taken: set[tuple[int, int]] = set()

    def book(self, row: int, col: int) -> None:
        if not (0 <= row < self.rows and 0 <= col < self.cols):
            raise SeatOutOfRangeError(row, col)
        if (row, col) in self._taken:
            raise SeatTakenError(row, col)
        self._taken.add((row, col))

    def free_count(self) -> int:
        return self.rows * self.cols - len(self._taken)


class LoggedHall(Hall):
    def __init__(self, rows: int, cols: int) -> None:
        super().__init__(rows, cols)
        self.log: list[tuple[int, int]] = []

    def book(self, row: int, col: int) -> None:
        super().book(row, col)         # may raise
        self.log.append((row, col))    # reached only on success
```
>
> - The two child errors inherit `__init__` from `BookingError`, so they need no code beyond a docstring.
> - The order inside `LoggedHall.book` matters. Appending first would log failed attempts.
> - `LoggedHall` passes the stand-in test: it accepts the same calls, raises the same errors and only adds a record.

> [!question] 5. Spiral link: exceptions as contracts  
> Another file calls `Grid(...)` inside `except ValueError`. You change `Grid` to raise `ShapeError` as defined in this unit. What happens on bad data, and what does this teach about exception types?

> [!check]- Answer & Why  
> The handler no longer catches the error, because `ValueError` is not above `ShapeError` in its search order. The program stops with a traceback unless something else handles it.
>
> The exception type is part of the function's contract. Changing it can break callers even though the parameters and return type stay the same. Update the callers and the `pytest.raises` tests together with the change.

---

### Retention Anchors

**Primitives**

- Has-a: `self.part = part`
- Is-a: `class Child(Parent):`
- Parent setup: `super().__init__(...)`
- Error family: `class AppError(Exception)`, then `class SpecificError(AppError)`

**Causal edges**

- Object's class → where method lookup starts, including for `self.method()` inside parent code.
- Child overrides `__init__` without `super()` → parent state and checks are missing.
- Parent `except` clause → catches child errors, never the reverse.
- Parent clause placed first → child clause is unreachable.
- Child breaks a parent promise → code written for the parent fails, so compose instead.
- Flat-list indexing without row and column checks → wrong cell with no error.

**Refuted misconceptions**

- ~~Inheritance is the default way to reuse code.~~ Use it only when the child passes the stand-in test.
- ~~`except ChildError` also catches the parent.~~ Matching goes only from a clause to its class and descendants.
