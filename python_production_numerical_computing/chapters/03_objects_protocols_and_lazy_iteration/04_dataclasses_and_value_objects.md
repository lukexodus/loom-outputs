## Dataclasses and Value Objects

### Advance Organizer

**Goal.** From a blank file, turn loose tuples and dicts into named, typed records, and predict how they print, compare and hash.

**Three terms first**

- A **record** is a small bundle of related values, such as one temperature reading.
- A **field** is one named slot in that record, such as `celsius`.
- A **value object** is a record judged by its contents. Two separate objects with the same contents count as equal, and you do not change one after creating it.

**Refreshers**

- **Dunder methods** (ch03.it03): Python calls `__init__`, `__repr__`, `__eq__` and `__hash__` when you create, print, compare or hash an object.
- **Type hints** (ch02.it02): `x: int` is a note that a static checker such as mypy reads before the program runs.
- **Decorators** (ch02.it04): `@something` above a definition passes that definition to `something` and binds the name to the result.

**When this applies:** your class mainly holds data. **When it may not:** every change must pass a guard, where a regular class with `@property` is often clearer.

**Setup assumptions.** Use Python 3.10 or newer in a virtual environment, then run `python -m pip install pytest mypy ruff`. The runnable examples were checked on Python 3.12.3, and error wording can differ in other versions. NumPy has not been introduced yet, so the shape-debugging exercise uses a flat grid instead of array broadcasting.

> [!question] Entry Prediction  
> What do the three `print` lines show? What would line 2 show for a hand-written class that had only `__init__`?
>
> 
>
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

print(Point(1, 2))
print(Point(1, 2) == Point(1, 2))
print(Point("one", None))
```

> [!check]- Answer & Why
>
> 
>
```text
Point(x=1, y=2)
True
Point(x='one', y=None)
```
>
> `@dataclass` wrote a readable `__repr__` and a field-by-field `__eq__`. Line 3 succeeds because nothing checks the hints while the program runs.
>
> With only `__init__`, line 2 would be `False`: the default `==` asks whether both sides are the same object.

---

### Conceptual Why + Worked Example

#### Step 1: See what loose records cost

```python
reading = ("S1", "2026-12-01", 29.5)
swapped = ("2026-12-01", "S1", 29.5)    # accepted silently
as_dict = {"station_id": "S1", "celcius": 29.5}  # typo accepted
```

`reading[2]` does not say what it holds. A tuple is still fine for a tiny, local pair that you unpack at once. A record that travels between functions deserves names.

#### Step 2: Declare the record (new concept 1: `@dataclass`)

```python
from dataclasses import dataclass

@dataclass
class Reading:
    station_id: str   # annotated name = field
    day: str          # order here = argument order
    celsius: float
```

The decorator finds fields by looking for class variables that have a type annotation. From them it writes methods you would otherwise type by hand. This simplified sketch shows the behaviour: [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

```python
class Reading:
    def __init__(self, station_id: str, day: str, celsius: float) -> None:
        self.station_id = station_id
        self.day = day
        self.celsius = celsius

    def __repr__(self) -> str:   # !r means "insert the repr of this value"
        return (f"Reading(station_id={self.station_id!r}, "
                f"day={self.day!r}, celsius={self.celsius!r})")

    def __eq__(self, other: object) -> bool:
        if type(other) is not type(self):
            return False
        return (self.station_id == other.station_id
                and self.day == other.day
                and self.celsius == other.celsius)
```

The generated `__init__` is an ordinary signature (ch02.it01), so positional arguments, keyword arguments and defaults all work. Fields without defaults must come first.

```mermaid
flowchart LR
    A["Class body: annotated names in order"] --> B["@dataclass reads the field names"]
    B --> C["__init__: one parameter per field"]
    B --> D["__repr__: name=value per field"]
    B --> E["__eq__: compare field by field"]
```

> [!question] Quick check  
> With the class above, what is `Reading("S1", "d", 1.0) == ("S1", "d", 1.0)`?

> [!check]- Answer & Why  
> `False`. The generated equality requires both sides to be of the identical type. Matching contents in a tuple are not enough. [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

#### Step 3: Give each object its own list (new concept 2: `default_factory`)

A plain default is evaluated once, when the definition runs. A list written there would be shared by every object. A **factory** is a function called with no arguments to build a fresh value.

```python
from dataclasses import dataclass, field

@dataclass
class Station:
    station_id: str
    temps: list[float] = field(default_factory=list)  # list, not list()
```

`list` hands over the function, so the generated `__init__` can call it later, each time a default is needed. [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

| Step | Code | `a.temps` | `b.temps` |
| --- | --- | --- | --- |
| 1 | `a = Station("S1")` | `[]` (new list #1) | not yet bound |
| 2 | `b = Station("S2")` | `[]` | `[]` (new list #2) |
| 3 | `a.temps.append(29.5)` | `[29.5]` | `[]` |

If you write `temps: list[float] = []`, the class definition itself raises `ValueError` and tells you to use `default_factory`. This protection is partial: it rejects defaults that are unhashable, as a stand-in for "mutable". [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

#### Step 4: Lock the value object (new concept 3: `frozen=True`)

```python
@dataclass(frozen=True)
class Reading:
    station_id: str
    day: str
    celsius: float
```

Now `reading.celsius = 0.0` raises `FrozenInstanceError`. Python cannot make objects truly immutable; this setting emulates it by blocking assignment and deletion of attributes. [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

It also affects hashing:

| Declaration | `==` compares fields | Usable in a set or as a dict key |
| --- | --- | --- |
| `@dataclass` | yes | no |
| `@dataclass(frozen=True)` | yes | yes, if every field value is hashable |

**Why:** hash-based lookup files a key by its hash. If a key's contents changed afterwards, the lookup would search in the wrong place. So a mutable dataclass with generated equality is marked unhashable. [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

#### Step 5: The complete runnable module

The hints do not reject bad input, so validation goes in a **boundary function**, the place where raw text enters your program.

Save as `readings.py`:

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)          # a fact that happened: do not edit
class Reading:
    station_id: str
    day: str
    celsius: float

@dataclass                       # a collection that grows: mutable
class Station:
    station_id: str
    temps: list[float] = field(default_factory=list)

def parse_reading(line: str) -> Reading:
    parts = line.split(",")
    if len(parts) != 3:          # check before unpacking
        raise ValueError(f"expected 3 fields, got {len(parts)}")
    station_id, day, raw = [part.strip() for part in parts]
    if not station_id:
        raise ValueError("station_id is empty")
    return Reading(station_id, day, float(raw))  # float("abc") raises ValueError

def mean_temp(station: Station) -> float:
    if not station.temps:        # avoid dividing by zero
        raise ValueError("station has no readings")
    return sum(station.temps) / len(station.temps)

if __name__ == "__main__":
    reading = parse_reading("S1, 2026-12-01, 29.5")
    station = Station("S1")
    station.temps.append(reading.celsius)
    print(reading)
    print(station)
    print(mean_temp(station))
```

`python readings.py` prints:

```text
Reading(station_id='S1', day='2026-12-01', celsius=29.5)
Station(station_id='S1', temps=[29.5])
29.5
```

#### Step 6: Prove the behaviour

Save as `test_readings.py` in the same folder:

```python
from dataclasses import FrozenInstanceError

import pytest

from readings import Reading, Station, mean_temp, parse_reading

def test_parse_gives_equal_record() -> None:
    got = parse_reading("S1, 2026-12-01, 29.5")
    assert got == Reading("S1", "2026-12-01", 29.5)

def test_parse_rejects_missing_field() -> None:
    with pytest.raises(ValueError):
        parse_reading("S1,29.5")

def test_reading_cannot_be_reassigned() -> None:
    reading = Reading("S1", "2026-12-01", 29.5)
    with pytest.raises(FrozenInstanceError):
        reading.celsius = 0.0  # type: ignore[misc]

def test_stations_do_not_share_lists() -> None:
    a = Station("S1")
    b = Station("S2")
    a.temps.append(29.5)
    assert b.temps == []

def test_mean_of_empty_station_is_an_error() -> None:
    with pytest.raises(ValueError):
        mean_temp(Station("S1"))
```

mypy also objects to assigning a frozen field. The `# type: ignore[misc]` comment silences it on the one line that does so on purpose.

```bash
python -m pytest
mypy readings.py test_readings.py
ruff check .
```

---

### Faded Example

Fill blanks 1 to 5, then predict 6 and 7 before running. Money is stored as whole centavos to avoid floating-point error.

> [!question] Complete `wallet.py`
>
> 
>
```python
from dataclasses import ___1___, ___2___

@dataclass(___3___)              # Money must be usable in a set
class Money:
    centavos: int
    currency: str = "PHP"

@dataclass
class Wallet:
    owner: str
    entries: list[int] = ___4___  # fresh list per wallet

def total(wallet: Wallet) -> Money:
    return ___5___

a = Money(500)
b = Money(centavos=500, currency="PHP")
w = Wallet("Ben")
w.entries.append(200)
w.entries.append(300)
assert total(w) == a
print(a)            # ___6___
print(len({a, b}))  # ___7___
```

> [!check]- Answer & Why  
> 1 and 2: `dataclass, field`. Both are names imported from the standard library module.
>
> 3: `frozen=True`. With the default equality, this makes `Money` hashable.
>
> 4: `field(default_factory=list)`. Each construction calls `list()` again.
>
> 5: `Money(sum(wallet.entries))`. The currency takes its default.
>
> 6: `Money(centavos=500, currency='PHP')`. The repr lists every field in declaration order.
>
> 7: `1`. `a` and `b` are different objects with equal fields and equal hashes, so the set keeps one.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "`@dataclass` checks field types"

It does not. Apart from two special cases not used here, the decorator never examines the type in the annotation. [docs.python.org](https://docs.python.org/pa/3/library/dataclasses.html)

```python
from readings import Reading

r = Reading(7, "2026-12-01", "hot")
print(r)   # Reading(station_id=7, day='2026-12-01', celsius='hot')
```

Running this succeeds. Running `mypy` on it reports two incompatible argument types. The checker helps with code it can read, but it cannot inspect text that arrives from a file while the program runs.

So keep two defences: hints for your code, and checks such as `parse_reading` for outside data. A direct `Reading(...)` call still skips those checks.

#### Misconception 2: "`frozen=True` freezes the list inside"

Frozen stops you from **rebinding a field**. It does not change the object that the field refers to. That is what **shallow** means here.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Playlist:
    title: str
    songs: list[str]

p = Playlist("mix", ["a"])
p.songs.append("b")   # works
print(p)              # Playlist(title='mix', songs=['a', 'b'])
# p.songs = []        # FrozenInstanceError
# hash(p)             # TypeError: unhashable type: 'list'
```

```mermaid
flowchart LR
    P["name p"] --> O["Playlist object"]
    O -->|"title: rebinding blocked"| T["str 'mix'"]
    O -->|"songs: rebinding blocked"| L["list object: still mutable"]
    L --> A["'a'"]
    L --> B["'b', appended later"]
```

> [!question] Predict the repair  
> You change the hint to `songs: tuple[str, ...]` (a tuple holding any number of strings). Then you call `Playlist("mix", my_list)`. Is a tuple now stored?

> [!check]- Answer & Why  
> No. The very same list is stored, because hints convert nothing. It is also an alias of `my_list`, so changes through `my_list` show up in the record. Convert at the call: `Playlist("mix", tuple(my_list))`. A tuple of strings cannot be changed, and it can be hashed.

#### Other traps

| You write | What happens | Repair |
| --- | --- | --- |
| `unit = "C"` with no hint | Not a field: missing from `__init__`, repr and equality | `unit: str = "C"` |
| `a: int = 0` then `b: int` | `TypeError` when the class is defined | Put required fields first |
| `default_factory=list()` | `TypeError: 'list' object is not callable` on construction | `default_factory=list` |
| `hash(Station("S1"))` | `TypeError: unhashable type` | Use a frozen key, such as the `station_id` string |

**Floats are compared exactly.** For a frozen record with one field `kg: float`, `Weight(0.1 + 0.2) == Weight(0.3)` is `False`. Compare the fields with a tolerance when that matters.

#### Choosing a container

| Situation | Reach for |
| --- | --- |
| Short local pair, unpacked at once | tuple |
| Keys known only while running | dict |
| Fixed, named fields | dataclass |
| Fixed, named fields used as a key | frozen dataclass with hashable values |

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before starting.

#### Part A: Blank-file module

> [!question] Build `gradebook.py` and `test_gradebook.py`
>
> 1. `Score`: a frozen record with `student` (text) and `points` (whole number).
> 2. `Section`: a mutable record with `name` and a list of points that starts empty.
> 3. `parse_score(line)`: turns `"Ana, 42"` into a `Score`. Raise `ValueError` for a wrong field count, an empty name, non-integer points or negative points.
> 4. `add_score(section, score)`: appends the points.
> 5. `mean_points(section)`: raise `ValueError` if there are no points.
> 6. A main guard that adds `"Ana, 42"` and `"Ben, 37"` to section `"A"`, then prints the section and the mean.
>
> Write the function headers first, then the tests, then the bodies. Pass pytest, mypy and ruff.

> [!check]- Answer & Why
>
> 
>
```python
# gradebook.py
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Score:
    student: str
    points: int


@dataclass
class Section:
    name: str
    points: list[int] = field(default_factory=list)


def parse_score(line: str) -> Score:
    parts = line.split(",")
    if len(parts) != 2:
        raise ValueError(f"expected 2 fields, got {len(parts)}")
    student, raw = [part.strip() for part in parts]
    if not student:
        raise ValueError("student is empty")
    points = int(raw)
    if points < 0:
        raise ValueError("points cannot be negative")
    return Score(student, points)


def add_score(section: Section, score: Score) -> None:
    section.points.append(score.points)


def mean_points(section: Section) -> float:
    if not section.points:
        raise ValueError("section has no scores")
    return sum(section.points) / len(section.points)


if __name__ == "__main__":
    section = Section("A")
    add_score(section, parse_score("Ana, 42"))
    add_score(section, parse_score("Ben, 37"))
    print(section)
    print(mean_points(section))
```
>
> 
>
```python
# test_gradebook.py
from dataclasses import FrozenInstanceError

import pytest

from gradebook import Score, Section, add_score, mean_points, parse_score


def test_parse_score() -> None:
    assert parse_score(" Ana , 42 ") == Score("Ana", 42)


@pytest.mark.parametrize("line", ["", "Ana", ",42", "Ana,-1", "Ana,abc", "a,1,2"])
def test_parse_score_rejects(line: str) -> None:
    with pytest.raises(ValueError):
        parse_score(line)


def test_score_is_frozen() -> None:
    score = Score("Ana", 42)
    with pytest.raises(FrozenInstanceError):
        score.points = 50  # type: ignore[misc]


def test_sections_do_not_share_points() -> None:
    a = Section("A")
    b = Section("B")
    add_score(a, Score("Ana", 42))
    assert b.points == []


def test_mean_points() -> None:
    assert mean_points(Section("A", [40, 43])) == 41.5
    with pytest.raises(ValueError):
        mean_points(Section("A"))
```
>
> The module prints `Section(name='A', points=[42, 37])` and `39.5`.
>
> **Why this design:** a score is a fact, so it is frozen. A section grows, so it is not. Validation sits in `parse_score` because the hints check nothing while the program runs.

#### Part B: Transfer, debug the shape

> [!question] A 2×3 grid returns wrong cells
>
> 
>
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Grid:
    n_rows: int
    n_cols: int
    cells: tuple[int, ...]   # stored row by row

def at(grid: Grid, row: int, col: int) -> int:
    return grid.cells[row * grid.n_rows + col]

g = Grid(2, 3, (10, 11, 12, 20, 21, 22))
```
>
> 1. Predict `at(g, 0, 1)`, `at(g, 1, 0)` and `at(g, 1, 2)`.
> 2. Why would tests on a square grid miss the bug?
> 3. After fixing the formula, what does `at(g, 0, 3)` return?
> 4. Does `Grid(2, 4, g.cells)` raise an error?
> 5. Write `make_grid(n_rows, n_cols, values)` taking a list, and a safe `at`.

> [!check]- Answer & Why
>
> 1. `11`, `12`, `21`. The intended values are `11`, `20`, `22`. Row 0 hides the bug because the row term is zero.
> 2. In a square grid `n_rows == n_cols`, so both formulas give the same position.
> 3. `20`. Position `0 * 3 + 3` is the start of row 1. A valid flat position can still be an invalid (row, column) pair.
> 4. No. Nothing relates the shape fields to the number of cells unless you write that check.
>
> 
>
```python
def make_grid(n_rows: int, n_cols: int, values: list[int]) -> Grid:
    if n_rows < 0 or n_cols < 0:
        raise ValueError("shape cannot be negative")
    if len(values) != n_rows * n_cols:
        raise ValueError(f"shape ({n_rows}, {n_cols}) does not fit {len(values)} cells")
    return Grid(n_rows, n_cols, tuple(values))

def at(grid: Grid, row: int, col: int) -> int:
    if row < 0 or row >= grid.n_rows or col < 0 or col >= grid.n_cols:
        raise IndexError(f"({row}, {col}) is outside the grid")
    return grid.cells[row * grid.n_cols + col]
```
>
> `tuple(values)` means later appends to the caller's list cannot change the grid.

#### Part C: Predict without running

> [!question] Using your `gradebook` classes
>
> 1. `Score("Ana", 42) == ("Ana", 42)`
> 2. `len({Score("Ana", 42), Score("Ana", 42)})`
> 3. `hash(Section("A"))`

> [!check]- Answer & Why
>
> 1. `False`: the types differ.
> 2. `1`: equal frozen records have equal hashes.
> 3. `TypeError`: `Section` is mutable with generated equality, so it is unhashable.

---

### Retention Anchors

**Blank-file recall.** Type this from memory today, tomorrow and in three days:

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class Key:
    name: str

@dataclass
class Bag:
    owner: str
    items: list[str] = field(default_factory=list)
```

**Decision triggers**

- "I keep writing `record[2]`" → dataclass.
- "This is a fact or a key" → `frozen=True`.
- "Each object needs its own list, dict or set" → `default_factory`.
- "This data came from outside" → validate, then construct.

**Invariants**

- Annotated names become fields, in the order written.
- Equality needs the identical type and equal fields.
- Annotations are not checked while the program runs.
- Frozen is shallow: bindings are locked, contents may not be.

**Error traps:** a missing hint, `list()` instead of `list`, a mutable object inside a frozen record, and assuming a constructed record is a valid one.
