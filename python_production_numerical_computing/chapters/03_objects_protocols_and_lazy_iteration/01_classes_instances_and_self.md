## Classes, Instances, and self

### Advance Organizer

**Where this fits.** This unit opens the study of objects. So far you have *used* objects, such as lists and dictionaries. Now you will define your own kind.

**The problem it solves.** Some data must be remembered between function calls, such as a running total. This remembered data is called **state**. A **class** lets you keep state together with the functions that update it.

**Refreshers.**

- **Blank-File Build (ch02.it09):** code is finished when its tests, type checker and ruff all pass.
- **Mutability and Aliasing (ch01.it02):** two names can refer to one mutable object, so a change made through one name is visible through the other.

This unit assumes Python 3.11 or newer and uses only plain Python.

### Entry Prediction

> [!question] Commit to an answer before reading on  
> `class Tally:` defines a new type, and `Tally()` builds one object of that type. What does this program print?
>
> 
>
```python
class Tally:
    def __init__(self) -> None:
        self.n = 0

    def tick(self) -> None:
        self.n += 1

a = Tally()
b = Tally()
c = a
a.tick()
c.tick()
b.tick()
print(a.n, b.n, c.n)
```
>
> A) `3 3 3` B) `2 1 2` C) `1 1 1`

> [!check]- Answer & Why  
> **B) `2 1 2`.** `Tally()` runs twice, so there are two objects. `c = a` builds nothing new; it binds a second name to the first object. That object is ticked twice (through `a` and `c`), and the other once.
>
> If you chose A, you pictured one count shared by the whole class. If you chose C, you pictured `c` as a separate copy.

---

### Intuition to Formalism

#### Step 1: Concrete problem

You track the average temperature of two rooms. With tools you already know, each room is a dictionary:

```python
def add(stats: dict[str, float], x: float) -> None:
    stats["count"] += 1
    stats["total"] += x

kitchen = {"count": 0.0, "total": 0.0}
porch = {"count": 0.0, "total": 0.0}
add(kitchen, 20.0)
```

This works. However, every place that creates a room must spell the keys correctly, and nothing in the code says that `add` belongs with these dictionaries.

#### Step 2: Worked example with a class

Save this as `running_mean.py` and run `python running_mean.py`.

```python
class RunningMean:
    def __init__(self) -> None:
        self.count: int = 0
        self.total: float = 0.0

    def add(self, x: float) -> None:
        self.count += 1
        self.total += x

    def mean(self) -> float | None:
        if self.count == 0:
            return None
        return self.total / self.count

if __name__ == "__main__":
    kitchen = RunningMean()
    porch = RunningMean()
    assert kitchen.mean() is None
    kitchen.add(20.0)
    porch.add(30.0)
    kitchen.add(22.0)
    assert kitchen.mean() == 21.0
    assert porch.mean() == 30.0
    print("ok")
```

Why each part is there:

| Code | What it does | Why |
| --- | --- | --- |
| `class RunningMean:` | Creates a new type | So you can build many objects of the same kind |
| `def __init__(self)` | Sets up each new object ("init" means initialise) | So every object starts with its data in place |
| `self.count = 0` | Stores a name **on this object** | So the value survives after the call ends |
| `def add(self, x)` | A **method**: a function defined inside a class | So the update lives next to the data |
| `-> None` on `__init__` | Annotates the return | mypy skips the body of a completely unannotated function by default |

A name stored on an object and reached with a dot is an **attribute**. `count` and `total` are **instance attributes**. An **instance** is one object built from a class.

A plain `count = 0` inside `__init__` would be a local variable, and it would vanish when the call returned.

#### Step 3: Picture the memory

```mermaid
flowchart LR
    k["name kitchen"] --> o1["instance 1<br/>count = 2<br/>total = 42.0"]
    p["name porch"] --> o2["instance 2<br/>count = 1<br/>total = 30.0"]
    o1 -->|"type"| C["class RunningMean<br/>__init__, add, mean"]
    o2 -->|"type"| C
```

The data lives in each instance. The functions live once, in the class.

#### Step 4: Rewrite the method call

How does one shared `add` know which room to update? Python passes the object in as the first argument.

| You write | Python effectively does | Inside the call, `self` is |
| --- | --- | --- |
| `kitchen.add(20.0)` | `RunningMean.add(kitchen, 20.0)` | instance 1 |
| `porch.add(30.0)` | `RunningMean.add(porch, 30.0)` | instance 2 |
| `kitchen.mean()` | `RunningMean.mean(kitchen)` | instance 1 |

You can run the middle column yourself; it is valid Python.

State trace for the script:

| After this line | kitchen.count | kitchen.total | porch.count | porch.total |
| --- | --- | --- | --- | --- |
| both constructed | 0 | 0.0 | 0 | 0.0 |
| `kitchen.add(20.0)` | 1 | 20.0 | 0 | 0.0 |
| `porch.add(30.0)` | 1 | 20.0 | 1 | 30.0 |
| `kitchen.add(22.0)` | 2 | 42.0 | 1 | 30.0 |

#### Step 5: The abstract rules

1. `obj = Cls(args)` creates a new empty object, runs `Cls.__init__(obj, args)`, then binds the name `obj` to that object.
2. `obj.m(x)` means `Cls.m(obj, x)`, where `Cls` is the type of `obj` and `m` is a method defined in it.
3. `self` is the ordinary parameter name, by convention, for the object the method was called on.

---

### First-Principles Mechanism & Misconceptions

#### How a dotted name is found

To **read** `obj.name`, Python looks on the instance first, then on its class. To **assign** `obj.name = value` in the plain classes used here, Python stores the name on the instance.

So `kitchen.count` is found on the instance, while `kitchen.add` is not there and is found on the class.

#### Misconception 1: "`self` refers to the class"

**Predict.** What will this print?

> [!question] Is `self` the class?
>
> 
>
```python
class Probe:
    def check(self) -> None:
        print(self is Probe, type(self) is Probe)

Probe().check()
```

> [!check]- Answer & Why  
> **`False True`.** `self` is not the class. It is one instance, whose *type* is the class.

**Refute.** If `self` were the class, `kitchen.add(20.0)` and `porch.add(30.0)` would update the same total. The trace shows they do not.

**Repair.** Read `self.total` as "the total belonging to the object left of the dot".

#### Misconception 2: "A list in the class body is separate for each instance"

> [!question] Predict the output
>
> 
>
```python
class Log:
    entries: list[float] = []   # in the class body

    def add(self, x: float) -> None:
        self.entries.append(x)

a = Log()
b = Log()
a.add(1.0)
b.add(2.0)
print(a.entries, b.entries, a.entries is b.entries)
```

> [!check]- Answer & Why  
> **`[1.0, 2.0] [1.0, 2.0] True`.** The class body runs once, when the class is defined, so only one list is ever created. Neither instance has its own `entries`, so both reads find the list on the class. `append` then mutates that single list. This is aliasing again.

```mermaid
flowchart LR
    a["name a"] --> i1["instance 1<br/>no own entries"]
    b["name b"] --> i2["instance 2<br/>no own entries"]
    i1 -->|"lookup continues"| C["class Log"]
    i2 -->|"lookup continues"| C
    C -->|"entries"| L["one list: 1.0, 2.0"]
```

**Repair.** Create the list inside `__init__`, which runs once per instance:

```python
class Log:
    def __init__(self) -> None:
        self.entries: list[float] = []
```

A number in the class body (`count = 0`) can hide this problem. `self.count += 1` reads the class value, then **assigns** a new value on the instance. Assignment rebinds; `append` mutates.

#### Failures to recognise

| Mistake | What you see when it runs |
| --- | --- |
| `def tick():` without `self` | `TypeError: Tally.tick() takes 0 positional arguments but 1 was given` |
| `count += 1` without `self.` in a method | `UnboundLocalError`: Python treats `count` as a local with no value yet |
| `count = 0` without `self.` in `__init__` | Later, `AttributeError: ... object has no attribute 'count'` |
| An attribute named `self.mean` beside a method `mean` | `TypeError: 'float' object is not callable` when `self.mean` holds a float, because the instance is searched first |

#### Boundary: when not to use a class

Use a class when data must persist between calls and several functions work on that data. With no state to keep, a function is simpler.

---

### Contrasting Cases

| Case | State kept | Best form | Reason |
| --- | --- | --- | --- |
| `RunningMean` | count and total, changing | class | Each call builds on earlier calls |
| `Grid` (below) | shape and values, set once | class is useful | Several operations need the same shape |
| Celsius to Fahrenheit | none | function | The input fully determines the output |

**Non-example.** This class adds ceremony and remembers nothing:

```python
class Converter:
    def to_f(self, c: float) -> float:
        return c * 9 / 5 + 32
```

Write `def to_f(c: float) -> float:` instead.

#### Worked case: the same values, two shapes

```python
class Grid:
    def __init__(self, n_rows: int, n_cols: int, values: list[float]) -> None:
        self.n_rows = n_rows
        self.n_cols = n_cols
        self.values = values.copy()  # own list, not an alias

    def get(self, row: int, col: int) -> float:
        return self.values[row * self.n_cols + col]

data = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]
wide = Grid(2, 3, data)   # rows: [1, 2, 3] [4, 5, 6]
tall = Grid(3, 2, data)   # rows: [1, 2] [3, 4] [5, 6]
assert wide.get(1, 0) == 4.0
assert tall.get(1, 0) == 3.0
```

`get(1, 0)` reads position $1 \times 3 + 0 = 3$ in `wide`, but $1 \times 2 + 0 = 2$ in `tall`. Each instance supplies its own `self.n_cols`.

#### Shape-debugging exercise

> [!question] Find the silent bug  
> This method is added to `Grid`:
>
> 
>
```python
    def row_mean(self, row: int) -> float:
        total = 0.0
        for col in range(self.n_rows):
            total += self.get(row, col)
        return total / self.n_rows
```
>
> What do `wide.row_mean(0)` and `tall.row_mean(0)` return? What should they return? What happens with `tall.row_mean(2)`?

> [!check]- Answer & Why
>
| Call | Positions read | Returns | Correct |
| --- | --- | --- | --- |
| `wide.row_mean(0)` | 0, 1 | 1.5 | 2.0 |
| `tall.row_mean(0)` | 0, 1, 2 | 2.0 | 1.5 |
| `tall.row_mean(2)` | 4, 5, then 6 | `IndexError` | 5.5 |
>
> A row has one entry per **column**, so both uses of `self.n_rows` must be `self.n_cols`. Too few columns skips data. Too many silently reads into the next row, and only the last row raises an error. A square grid would hide the bug completely, so test with non-square shapes.

---

### Faded Example

> [!question] Fill the blanks  
> `Extremes` remembers the smallest and largest numbers seen. Complete it, then run it.
>
> 
>
```python
class Extremes:
    def __init__(self) -> None:
        ______: float | None = None
        ______: float | None = None

    def add(______, x: float) -> None:
        if ______ is None or x < ______:
            self.low = x
        if ______ is None or x > ______:
            self.high = x

    def spread(______) -> float | None:
        if self.low is None or self.high is None:
            return None
        return ______

e = Extremes()
assert e.spread() is None
e.add(5.0)
assert e.spread() == 0.0
e.add(2.0)
e.add(9.0)
assert e.spread() == 7.0
```
>
> Also explain why `add` uses two `if` statements instead of `if`/`elif`.

> [!check]- Answer & Why  
> In order: `self.low`, `self.high`; `self`; `self.low`, `self.low`; `self.high`, `self.high`; `self`; `self.high - self.low`.
>
> The first value is both the smallest and the largest. With `elif`, the first `add` would set only `low`, leaving `high` as `None`, and `assert e.spread() == 0.0` would fail.

---

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Given `w = RunningMean()`, rewrite `w.add(5.0)` in explicit form. Then list what happens when `RunningMean()` runs.

> [!check]- Answer & Why  
> Explicit form: `RunningMean.add(w, 5.0)`. The object left of the dot becomes the first argument.
>
> Construction: a new empty object is created, `__init__` receives it as `self` and stores `count` and `total` on it, and the object is returned to be bound to a name. `__init__` itself returns `None`; its job is setup.

> [!question] 2. Discrimination  
> Part A: what does each `print` show?
>
> 
>
```python
class P:
    items: list[str] = []
    def put(self, s: str) -> None:
        self.items.append(s)

class Q:
    items: list[str] = []
    def put(self, s: str) -> None:
        self.items = self.items + [s]

p1, p2 = P(), P()
p1.put("x")
print(p2.items)

q1, q2 = Q(), Q()
q1.put("x")
print(q2.items)
```
>
> Part B: why does `RunningMean.add(20.0)` fail?

> [!check]- Answer & Why  
> **A:** `['x']`, then `[]`. `P.put` mutates the one list on the class. `Q.put` builds a new list with `+` and assigns it to `q1`, leaving the class list untouched. `Q` behaves here, but creating the list in `__init__` states the intent clearly and stays safe if someone later adds an `append`.
>
> **B:** it raises `TypeError` for a missing argument `x`. No object is left of a dot, so nothing is filled in automatically: `20.0` lands in `self`, and `x` receives nothing.

> [!question] 3. Novel transfer: build from a blank file  
> Write `sliding.py` and `test_sliding.py`.
>
> - `SlidingMean(size)` keeps only the most recent `size` readings. Assume `size` is at least 1.
> - `add(x)` records a reading.
> - `mean()` returns the mean of the kept readings, or `None` if there are none.
> - Annotate everything.
> - Test the empty case, the dropping of old readings, and that two instances are independent.
>
> Pass `python -m pytest`, `python -m mypy sliding.py test_sliding.py` and `ruff check .`.

> [!check]- Answer & Why  
> `sliding.py`:
>
> 
>
```python
class SlidingMean:
    def __init__(self, size: int) -> None:
        self.size = size
        self.recent: list[float] = []

    def add(self, x: float) -> None:
        self.recent.append(x)
        self.recent = self.recent[-self.size:]

    def mean(self) -> float | None:
        if len(self.recent) == 0:
            return None
        return sum(self.recent) / len(self.recent)
```
>
> `test_sliding.py`:
>
> 
>
```python
from sliding import SlidingMean


def test_empty() -> None:
    assert SlidingMean(3).mean() is None


def test_drops_oldest() -> None:
    window = SlidingMean(3)
    for x in [1.0, 2.0, 3.0, 4.0]:
        window.add(x)
    assert window.recent == [2.0, 3.0, 4.0]
    assert window.mean() == 3.0


def test_independent() -> None:
    a = SlidingMean(2)
    b = SlidingMean(2)
    a.add(10.0)
    assert b.recent == []
```
>
> The list is created in `__init__`, so each window owns one. The slice keeps the last `size` items and returns a new list, which is then assigned back to the attribute. An exact `==` is safe for these small whole-number values; use a tolerance check for general floating-point results.

> [!question] 4. Spiral link: names and objects  
> What does this print, using `RunningMean` from earlier?
>
> 
>
```python
def record(tracker: RunningMean) -> None:
    tracker.add(8.0)

a = RunningMean()
b = a
c = RunningMean()
a.add(4.0)
record(b)
print(a.mean(), b.count, c.count, a is b, a is c)
```

> [!check]- Answer & Why  
> **`6.0 2 0 True False`.** `a`, `b` and the parameter `tracker` all refer to one instance, so it receives 4.0 and 8.0. Passing an object to a function does not copy it. `c` came from a separate construction, so it has its own state.

---

### Retention Anchors

**Primitives**

- Class: defines a type. Instance: one object of that type.
- Instance attribute: data stored on one object as `self.name`.
- Method: a function in a class that receives the object first.

**Causal edges**

- `Cls()` → new object → `__init__` sets up its attributes.
- `obj.m(x)` → `Cls.m(obj, x)` → `self` is `obj`.
- List created in `__init__` → one per instance.
- List created in the class body → one shared by all instances.
- No state to remember → write a function.

**Refuted**

- "`self` is the class." It is the instance the method was called on.
- "Class-body lists are per instance." The class body runs once.
