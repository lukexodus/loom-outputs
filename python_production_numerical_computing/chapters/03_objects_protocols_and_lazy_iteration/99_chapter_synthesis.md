## Chapter 3 Synthesis: Objects, Protocols, and Lazy Iteration

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    C["Class defines a type"] --> I["Instance holds its own state"]
    I --> INV["Methods and properties protect invariants"]
    INV --> ERR["A broken rule raises a domain error"]
    ERR --> CM["Context manager cleans up as the error passes"]

    C --> D["Dunder methods connect objects to Python syntax"]
    D --> DC["Dataclass writes init, repr and eq for you"]
    DC --> KEY["Frozen record with hashable fields can be a key"]

    I --> COMP["Composition: one object holds another"]
    COMP --> P["Protocol describes the shape a part needs"]
    P --> SWAP["Real parts and fakes can be swapped"]

    D --> IT["iter and next drive iteration"]
    IT --> GEN["Generator does work only on demand"]

    KEY --> PIPE["Pluggable record pipeline"]
    SWAP --> PIPE
    GEN --> PIPE
    CM --> PIPE
```

### Side-by-Side Discrimination Table

| A vs B | Use A when... | Use B when... | How it goes wrong |
| --- | --- | --- | --- |
| Instance attribute vs class attribute | Each object needs its own data | All objects truly share one value | A class-body list leaks data between objects |
| Function vs class | There is nothing to remember | There are settings, memory or an invariant | A class with no state adds ceremony |
| Plain attribute vs property | Any value is acceptable | A rule or read-only restriction applies | `self.x = ...` inside the `x` setter recurses |
| `==` vs `is` | You ask about equal value | You ask about the same object, as in `is None` | Without `__eq__`, `==` compares identity |
| Regular dataclass vs frozen dataclass | Fields should change | The object is a fact or a key | Frozen does not freeze a list inside |
| Inheritance vs composition | The child can stand in for the parent | One object only uses another | A child breaks a promise the parent made |
| Protocol vs base class | You only require matching members | You want to share code or an error family | Expecting a Protocol to check values at run time |
| List vs generator | You need reuse, `len` or indexing | One pass over items on demand is enough | A second pass over a generator is empty |
| `@contextmanager` vs context manager class | Setup and teardown are short | The manager has state or other methods | `yield` without `try/finally` can skip cleanup |

### Interleaved Practice Set

Write your prediction before opening each answer.

> [!question] Problem 1: The locked record  
> What does each commented line do?
>
> 
>
```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Tagged:
    name: str
    tags: list[str]


a = Tagged("x", [])
b = Tagged("x", [])
print(a == b)         # 1
print(a is b)         # 2
a.tags.append("new")  # 3
print(a == b)         # 4
seen = {a}            # 5
```

> [!check]- Answer & Why
>
> 1. `True`: same type and equal fields.
> 2. `False`: they are two separate objects.
> 3. It works. Frozen stops you rebinding `a.tags`, but the list itself can still change.
> 4. `False`: the contents now differ.
> 5. `TypeError: unhashable type: 'list'`. The generated hash uses the fields, and a list cannot be hashed.
>
> **Fix:** declare `tags: tuple[str, ...]` and pass in tuples. The record then cannot change underneath a set or dictionary.

> [!question] Problem 2: The vanishing scores  
> The file `s.txt` has three lines: `10`, `20`, `30`.
>
> 
>
```python
from collections.abc import Iterator


def read_scores(path: str) -> Iterator[int]:
    with open(path) as f:
        return (int(line) for line in f)


scores = read_scores("s.txt")
print(sum(scores))
```
>
> (a) What happens? (b) Repair it so it stays lazy. (c) After the repair, what do two `print(sum(scores))` calls in a row show?

> [!check]- Answer & Why  
> **(a)** `sum` raises `ValueError: I/O operation on closed file`. Returning leaves the `with` block, which closes the file before any line is read.
>
> **(b)** Make the function itself a generator, so it pauses *inside* the block:
>
> 
>
```python
def read_scores(path: str) -> Iterator[int]:
    with open(path) as f:
        for line in f:
            yield int(line)
```
>
> **(c)** `60`, then `0`. The generator is single-pass. Call `read_scores` again for a fresh one.
>
> Note that the repaired version does not open the file until the first item is requested.

> [!question] Problem 3: Two filters, one surprise  
> What do the two `print` calls show?
>
> 
>
```python
from collections.abc import Iterable, Iterator
from typing import Protocol


class Rule(Protocol):
    def accepts(self, value: int) -> bool: ...


class NoRepeats:
    seen: set[int] = set()

    def accepts(self, value: int) -> bool:
        if value in self.seen:
            return False
        self.seen.add(value)
        return True


def run(rule: Rule, values: Iterable[int]) -> Iterator[int]:
    return (v for v in values if rule.accepts(v))


first = run(NoRepeats(), [1, 2, 2])
second = run(NoRepeats(), [2, 3])
print(list(second))
print(list(first))
```

> [!check]- Answer & Why  
> It prints `[2, 3]`, then `[1]`.
>
> - **Shared state:** `seen` is created once in the class body, so both rule objects use the same set.
> - **Laziness:** no rule runs when `run` is called. `second` is consumed first, so it records `2` before `first` ever sees it.
> - **Protocol:** `NoRepeats` has the right shape, so it type-checks. The shape says nothing about this bug.
>
> **Fix:** create the set per instance.
>
> 
>
```python
def __init__(self) -> None:
    self.seen: set[int] = set()
```
>
> The output then becomes `[2, 3]` and `[1, 2]`.

> [!question] Problem 4: Half an order  
> What is printed?
>
> 
>
```python
from collections.abc import Generator
from contextlib import contextmanager


class StockError(Exception): ...


class OutOfStock(StockError): ...


class Shelf:
    def __init__(self) -> None:
        self._counts = {"pen": 2, "pad": 0}

    def count(self, item: str) -> int:
        return self._counts[item]

    def take(self, item: str) -> None:
        if self._counts[item] == 0:
            raise OutOfStock(item)
        self._counts[item] -= 1

    @contextmanager
    def transaction(self) -> Generator[None, None, None]:
        before = dict(self._counts)
        try:
            yield
        except BaseException:
            self._counts = before
            raise


shelf = Shelf()
try:
    with shelf.transaction():
        shelf.take("pen")
        shelf.take("pad")
except StockError:
    print("stock problem")
except OutOfStock:
    print("out of stock")
print(shelf.count("pen"))
```

> [!check]- Answer & Why  
> It prints `stock problem`, then `2`.
>
> - `take("pen")` succeeds, then `take("pad")` raises before changing anything.
> - The transaction restores the old counts and re-raises, so the pen is returned.
> - The parent clause `StockError` catches the child error. The `OutOfStock` clause can never run, so put it first.
>
> Each `take` protects one item. The transaction protects the **whole order**. A shallow copy is enough here because the values are integers.

### Novel Transfer Challenge

> [!question] The greenhouse watering robot  
> A robot waters dry spots in a greenhouse. Moisture is a percentage from 0 to 100. Sensors sometimes send nonsense, and the pump sometimes fails.
>
> 
>
```python
from collections.abc import Iterable, Iterator
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class Reading:
    row: int
    col: int
    moisture: float


class Valve(Protocol):
    def open(self, row: int, col: int) -> None: ...
    def spray(self) -> None: ...  # may raise
    def close(self) -> None: ...


def dry_spots(readings: Iterable[Reading], limit: float) -> Iterator[Reading]:
    for r in readings:
        if r.moisture < limit:
            yield r


def water(valve: Valve, readings: Iterable[Reading], limit: float) -> int:
    dry = dry_spots(readings, limit)
    for r in dry:
        valve.open(r.row, r.col)
        valve.spray()
        valve.close()
    return sum(1 for _ in dry)  # number of spots watered
```
>
> 1. What does `water` return after successfully watering two spots?
> 2. What happens to the valve if `spray` fails?
> 3. What happens to a reading whose moisture is `float("nan")` ("not a number")?
> 4. Repair all three problems, then describe how to test the failure case without hardware.

> [!check]- Answer & Why
>
> 1. It returns `0`. The `for` loop has already used up the generator.
> 2. It stays open, because the error skips `valve.close()`.
> 3. It is silently skipped, because `nan < limit` is `False`. A type hint of `float` does not reject it.
> 4. Count inside the loop, wrap the valve in a context manager, and check input where it enters.
>
> Add these definitions and replace `water`:
>
> 
>
```python
from collections.abc import Generator
from contextlib import contextmanager


class GardenError(Exception): ...


class BadReading(GardenError): ...


class PumpError(GardenError): ...


def make_reading(row: int, col: int, moisture: float) -> Reading:
    if not 0 <= moisture <= 100:  # also rejects nan
        raise BadReading(f"moisture at {row},{col}: {moisture}")
    return Reading(row, col, moisture)


@contextmanager
def opened(valve: Valve, r: Reading) -> Generator[None, None, None]:
    valve.open(r.row, r.col)
    try:
        yield
    finally:
        valve.close()


def water(valve: Valve, readings: Iterable[Reading], limit: float) -> int:
    watered = 0
    for r in dry_spots(readings, limit):
        with opened(valve, r):
            valve.spray()
        watered += 1
    return watered
```
>
> **Test with a fake.** It needs no parent class, only the matching methods.
>
> 
>
```python
class BrokenPumpValve:
    def __init__(self) -> None:
        self.calls: list[str] = []

    def open(self, row: int, col: int) -> None:
        self.calls.append("open")

    def spray(self) -> None:
        raise PumpError("pump failed")

    def close(self) -> None:
        self.calls.append("close")


valve = BrokenPumpValve()
try:
    water(valve, [make_reading(0, 1, 5.0)], limit=30.0)
except PumpError:
    pass
else:
    raise AssertionError("expected PumpError")
assert valve.calls == ["open", "close"]
```
>
> **Why this design works:** the protocol lets you swap in the fake, the context manager guarantees the close while Python keeps control, and the error still reaches the caller. A forced kill or power cut needs a hardware safeguard.
