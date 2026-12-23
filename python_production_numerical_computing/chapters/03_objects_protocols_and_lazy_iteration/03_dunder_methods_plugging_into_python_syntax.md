## Dunder Methods: Plugging into Python Syntax

### Advance Organizer

In earlier work you wrote classes and called their methods by name, such as `obj.m(x)`. Built-in objects can do more. A list answers `len(items)`, `items[0]`, `3 in items` and `a == b`. This unit shows how **your** classes can answer the same syntax.

```mermaid
flowchart LR
    A["Classes and self"] --> B["Invariants and @property"]
    B --> C["THIS UNIT: Python syntax calls your methods"]
    D["Sets and hashing"] --> C
    E["Aliasing and copies"] --> C
    C --> F["Next: Dataclasses and Value Objects"]
```

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| **Syntax** | The way code is written, such as `len(x)` or `x[0]` |
| **Dunder** | "Double underscore": a name like `__len__` |
| **Special method** | A dunder method that Python calls for you when certain syntax runs |
| **Identity** | *Which* object this is (tested with `is`) |
| **Equality** | Whether two objects count as the same value (tested with `==`) |
| **Hash** | An integer computed from an object, used by sets and dicts to decide where to look |

**Refreshers**

- `p.move(3)` means `Point.move(p, 3)`: the object arrives as `self`.
- A set uses an item's hash to find a place to look, then confirms the match by comparing.

This unit assumes Python 3.10 or newer and uses no third-party libraries except the testing tools you already know. Its grid exercise rehearses `(row, column)` indexing in plain Python.

---

### Entry Prediction

> [!question] Commit before reading on  
> Write down all four printed lines.
>
> 
>
```python
class Point:
    def __init__(self, x: int, y: int) -> None:
        self.x = x
        self.y = y

a = Point(1, 2)
b = Point(1, 2)
c = a
print(a == b)
print(a is b)
print(a == c)
print(len({a, b, c}))
```

> [!check]- Answer & Why  
> `False`, `False`, `True`, `2`.
>
> `a` and `b` hold the same numbers but are two separate objects. A class that says nothing about equality compares **identity**, so `==` behaves like `is`. `c = a` creates no new object; it binds a second name to the first one. The set therefore holds two objects.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete failure

```python
class Playlist:
    def __init__(self, titles: list[str]) -> None:
        self._titles = list(titles)

pl = Playlist(["Intro", "Anchor"])
len(pl)   # TypeError: object of type 'Playlist' has no len()
pl[0]     # if run on its own: TypeError: 'Playlist' object is not subscriptable
```

"Not subscriptable" means "does not support square brackets". The data is inside the object, but Python has no instructions for what *length* or *position 0* should mean for a `Playlist`. You supply those instructions with methods that have reserved names.

#### Step 2: Worked example, a runnable module

Save this as `playlist.py` and run `python playlist.py`.

```python
"""playlist.py: a container that answers repr, len, [] and in."""

class Playlist:
    def __init__(self, titles: list[str]) -> None:
        self._titles = list(titles)

    def __repr__(self) -> str:
        return f"Playlist({self._titles!r})"

    def __len__(self) -> int:
        return len(self._titles)

    def __getitem__(self, index: int) -> str:
        return self._titles[index]

    def __contains__(self, title: object) -> bool:
        if not isinstance(title, str):
            return False
        wanted = title.lower()
        for existing in self._titles:
            if existing.lower() == wanted:
                return True
        return False

if __name__ == "__main__":
    source = ["Intro", "Anchor"]
    pl = Playlist(source)
    source.append("Sneaky")
    print(pl)              # Playlist(['Intro', 'Anchor'])
    print(len(pl))         # 2
    print(pl[0])           # Intro
    print(pl[-1])          # Anchor
    print("anchor" in pl)  # True
    print("Sneaky" in pl)  # False
```

**Why each line is there**

1. `list(titles)` makes a shallow copy. Without it, `source.append` would change the playlist through an alias.
2. `__repr__` returns a string that describes the object to a programmer. The `!r` inside the f-string asks for the list's own `repr`, which keeps the quotes around each title.
3. `__len__` answers `len(pl)`. It must return an integer that is 0 or more.
4. `__getitem__` receives whatever is written between the brackets. Passing it to the list gives you negative positions and `IndexError` without extra code.
5. `__contains__` answers `in`. **You** define what membership means; here it ignores letter case (`.lower()` returns a lowercase copy of a string).
6. `isinstance(title, str)` asks "is `title` a string?". Someone may write `5 in pl`, and integers have no `.lower()`.

#### Step 3: The representation

| You write | Python runs | With `pl` |
| --- | --- | --- |
| `repr(x)` | `type(x).__repr__(x)` | `Playlist.__repr__(pl)` |
| `len(x)` | `type(x).__len__(x)` | `Playlist.__len__(pl)` |
| `x[key]` | `type(x).__getitem__(x, key)` | `Playlist.__getitem__(pl, 0)` |
| `item in x` | `type(x).__contains__(x, item)` | `Playlist.__contains__(pl, "anchor")` |

Look at the last row. You write the item first, but the **container** becomes `self`.

`print(x)` and `f"{x}"` ask for a reader-friendly string through another special method, `__str__`. If you do not write `__str__`, Python uses your `__repr__`. That is why `print(pl)` worked.

#### Step 4: The abstract rule

> **Syntax applied to an object calls a specially named method found on that object's class.** If the class has no suitable method, Python uses a default behavior or raises `TypeError`.

```mermaid
flowchart TD
    A["Expression, e.g. len(x)"] --> B["Find the class of x"]
    B --> C{"Does the class provide the method?"}
    C -->|yes| D["Run it with x as self"]
    C -->|no| E{"Is there a default or fallback?"}
    E -->|yes| F["Use it, e.g. identity for =="]
    E -->|no| G["Raise TypeError"]
```

#### Step 5: Faded example with shape debugging

A grid of shape `(2, 3)` stored as one flat list:

|  | col 0 | col 1 | col 2 |
| --- | --- | --- | --- |
| **row 0** | 10 (position 0) | 11 (position 1) | 12 (position 2) |
| **row 1** | 20 (position 3) | 21 (position 4) | 22 (position 5) |

When you write `g[1, 2]`, the comma builds a tuple, so `__getitem__` receives **one** argument: `key = (1, 2)`.

Worked trace: `g[1, 2]` → `key = (1, 2)` → `row = 1, col = 2` → position $1 \times 3 + 2 = 5$ → value `22`.

> [!question] Fill the four blanks  
> Here `len(g)` should mean the number of **rows**.
>
> 
>
```python
class Grid:
    def __init__(self, n_rows: int, n_cols: int, values: list[int]) -> None:
        if len(values) != n_rows * n_cols:
            raise ValueError("values must fill the grid exactly")
        self.n_rows = n_rows
        self.n_cols = n_cols
        self._values = list(values)

    def __len__(self) -> int:
        return ____                                  # (1)

    def __getitem__(self, key: tuple[int, int]) -> int:
        row, col = key
        if not (0 <= row < ____ and 0 <= col < ____):  # (2) (3)
            shape = (self.n_rows, self.n_cols)
            raise IndexError(f"{key} is outside shape {shape}")
        return self._values[____]                    # (4)
```
>
> Then predict: without the `if` guard, what would `g[0, 3]` return for the grid in the table?

> [!check]- Answer & Why  
> (1) `self.n_rows` (2) `self.n_rows` (3) `self.n_cols` (4) `row * self.n_cols + col`
>
> Each earlier row occupies `n_cols` slots, so you skip `row * n_cols` slots and then move `col` further.
>
> Without the guard, `g[0, 3]` computes $0 \times 3 + 3 = 3$ and returns `20`, a value from **row 1**. No error appears, because position 3 is valid in the flat list. The flat list knows nothing about the grid's shape, so your method must enforce it.

---

### First-Principles Mechanism & Misconceptions

#### Why dunder methods exist

`len`, `[]`, `in` and `==` are fixed forms in the language. Python cannot guess what they mean for your data, so it agrees on method names in advance. You write the method; Python decides when to call it. In normal code, write `len(pl)` and leave `pl.__len__()` to Python.

The lookup goes to the **class**. Attaching a `__len__` attribute to one individual object does not change what `len` does for it.

#### Misconception 1: "`==` compares contents automatically for any class"

**Predict.** Two playlists from Step 2 are built from `["Intro"]`. Are they `==`?

**Refute.** `Playlist(["Intro"]) == Playlist(["Intro"])` is `False`. `Playlist` has no `__eq__`, so Python compares identity. Lists and dicts compare contents only because their classes define that behavior.

**Repair.** Define `__eq__` and state which data counts.

#### Misconception 2: "`is` and `==` are interchangeable"

**Predict.** What do the last three lines print?

```python
a = [1, 2]
b = [1, 2]
c = a
print(a == b, a is b)
c.append(3)
print(a == b, a is c)
print(a)
```

**Refute.** They print `True False`, then `False True`, then `[1, 2, 3]`. `==` asks about value and can change when an object is mutated. `is` asks whether two names point to one object. Changing through `c` changes `a`, because they are aliases.

**Repair.** Use `==` to compare values. Use `is` for identity questions, above all `x is None`. An `is` test on small numbers or short strings may seem to work because Python sometimes reuses those objects; do not rely on it.

#### Equality and hashing: a worked example

Save as `point.py` and run it.

```python
"""point.py: value equality that works with ==, sets and dict keys."""

class Point:
    def __init__(self, x: int, y: int) -> None:
        self._x = x
        self._y = y

    @property
    def x(self) -> int:
        return self._x

    @property
    def y(self) -> int:
        return self._y

    def __repr__(self) -> str:
        return f"Point({self.x}, {self.y})"

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self) -> int:
        return hash((self.x, self.y))

if __name__ == "__main__":
    a = Point(1, 2)
    b = Point(1, 2)
    print(a == b, a is b)   # True False
    print(a == (1, 2))      # False
    print(len({a, b}))      # 1
    print({a: "home"}[b])   # home
    print([a, b])           # [Point(1, 2), Point(1, 2)]
```

**Why it is written this way**

- `other: object` is the honest annotation, since anything can appear on the right of `==`.
- `NotImplemented` is a special value meaning "I do not know how to compare these". Python then gives the other object a chance. If neither side knows, it falls back to identity, giving `False` here. It is not the same thing as the exception `NotImplementedError`.
- `__hash__` uses **exactly the data** that `__eq__` compares. A tuple of that data already has a suitable hash.
- The read-only properties stop ordinary code from changing `x` or `y` after creation.
- `!=` needs no extra method: by default it reverses the result of `__eq__`.

#### Boundary: `__eq__` without `__hash__`

Delete the `__hash__` method and `a == b` still works, but `{a}` raises a `TypeError` mentioning `unhashable type: 'Point'`. The same happens when `a` is used as a dict key.

The cause is a rule sets depend on:

$$
a == b \implies \text{hash}(a) = \text{hash}(b)
$$

The default hash is based on identity. Once you make two distinct objects equal, that default would break the rule, so Python removes it from your class.

```mermaid
flowchart TD
    A["b in points_set"] --> B["Compute hash of b"]
    B --> C["Go to the slot chosen by that hash"]
    C --> D{"Stored item with the same hash?"}
    D -->|no| E["False"]
    D -->|yes| F{"Same object, or == is True?"}
    F -->|yes| G["True"]
    F -->|no| H["Keep probing other slots"]
    H --> D
```

The reverse rule does **not** hold: unequal objects may share a hash. That is called a **collision**, and `==` sorts it out.

#### Boundary: hashed data must not change

> [!question] Predict the three lines  
> In this version `x` is a plain attribute that can be reassigned.
>
> 
>
```python
class Spot:
    def __init__(self, x: int) -> None:
        self.x = x

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Spot):
            return NotImplemented
        return self.x == other.x

    def __hash__(self) -> int:
        return hash(self.x)

p = Spot(1)
seen = {p}
p.x = 99
print(p in seen)
print(Spot(1) in seen)
print(len(seen))
```

> [!check]- Answer & Why  
> `False`, `False`, `1`.
>
> The set filed `p` under the hash of `1` and does not refile it. Looking up `p` now uses the hash of `99`, which does not match. Looking up `Spot(1)` reaches the right hash, but `p == Spot(1)` is now false. The object is still in the set and cannot be found by value.
>
> **Rule:** define `__hash__` only when the data behind `__eq__` stays fixed. For a class meant to change, leave it unhashable.

#### Faded example: case-insensitive tags

> [!question] Fill the three blanks  
> `Tag("AI")` and `Tag("ai")` must be equal and must occupy one place in a set.
>
> 
>
```python
class Tag:
    def __init__(self, name: str) -> None:
        self._name = name

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Tag):
            return ______                        # (1)
        return self._name.lower() == ______      # (2)

    def __hash__(self) -> int:
        return hash(______)                      # (3)
```

> [!check]- Answer & Why  
> (1) `NotImplemented` (2) `other._name.lower()` (3) `self._name.lower()`
>
> Writing `hash(self._name)` is the tempting error. `"AI"` and `"ai"` are different strings and will almost certainly hash differently, so two "equal" tags would both stay in a set. Hash the same normalized value that you compare.

#### Other boundaries

- **Empty means false.** A class with `__len__` (and no `__bool__`, the true/false special method) is treated as false in `if obj:` when its length is 0. To test for a missing object, write `if obj is None:`.
- **`in` has a fallback.** `Grid` has no `__contains__`, yet Python still tries `22 in g` by calling `g[0]`, `g[1]` and so on. `Grid` expects a tuple, so unpacking `0` into `row, col` raises `TypeError`. Define `__contains__` when you want `in` to work predictably.
- **Reading is not writing.** `__getitem__` enables `x[k]`. It does not enable `x[k] = value`, which needs a different method.

---

### Contrasting Cases

| What the class defines | Two objects with equal data: `a == b` | `{a, b}` | Suits |
| --- | --- | --- | --- |
| Neither `__eq__` nor `__hash__` | `False` | 2 items | Objects where each one is distinct, such as two open sessions |
| `__eq__` only | `True` | `TypeError` | Changeable containers compared by content |
| `__eq__` and matching `__hash__` | `True` | 1 item | Unchanging values such as coordinates |

**Non-example: a normal name is not connected to syntax**

```python
class Wrong:
    def length(self) -> int:
        return 3

    def equals(self, other: "Wrong") -> bool:
        return True

Wrong().length()      # 3
Wrong() == Wrong()    # False: == never calls equals
len(Wrong())          # TypeError: len never calls length
```

**Same brackets, different keys**

| Object | Expression | `key` received |
| --- | --- | --- |
| `Playlist` | `pl[1]` | the integer `1` |
| `Grid` | `g[1, 2]` | the tuple `(1, 2)` |
| a dict | `d["apple"]` | the string `"apple"` |

The brackets only deliver a key. The class decides what it means.

---

### Exit Check (Unassisted Production)

Close the material above and answer before opening any key.

#### 1. Mechanism recall

> [!question] Name the call  
> For an object `x` whose class defines `__repr__` but no `__str__`, which special method does each use?  
> `len(x)`, `x == y`, `x[2, 0]`, `"a" in x`, `print(x)`, `{x}`

> [!check]- Answer & Why
>
> - `len(x)` uses `__len__`.
> - `x == y` uses `__eq__` with `x` as `self`. If that returns `NotImplemented`, Python tries `y`'s side.
> - `x[2, 0]` uses `__getitem__` with the single key `(2, 0)`.
> - `"a" in x` uses `__contains__` with `x` as `self`.
> - `print(x)` asks for `__str__`, whose default uses your `__repr__`.
> - `{x}` uses `__hash__` to place the item. `__eq__` is needed only when a different object with the same hash must be compared.

#### 2. Discrimination

> [!question] Which line fails?
>
> 
>
```python
class Card:
    def __init__(self, rank: int) -> None:
        self.rank = rank

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Card):
            return NotImplemented
        return self.rank == other.rank

a, b = Card(7), Card(7)
print(a == b)
print(a != b)
print(a is b)
print(b in [a])
print({a, b})
```

> [!check]- Answer & Why  
> `True`, `False`, `False`, `True`, then `TypeError`.
>
> A list searches by checking items one by one with identity or `==`, so it needs no hash. A set needs a hash first, and defining `__eq__` alone removed it.

#### 3. Shape debugging

> [!question] Find the silent bug  
> `g = Grid(3, 4, list(range(12)))`. A colleague's `__getitem__` returns `self._values[row * self.n_rows + col]`.  
> (a) What does their `g[2, 1]` return, and what should it return?  
> (b) Why might a test that only checks row 0 pass?  
> (c) Write one `assert` that catches the bug.

> [!check]- Answer & Why  
> (a) It returns $2 \times 3 + 1 = 7$. The correct value is $2 \times 4 + 1 = 9$.
>
> (b) In row 0 the faulty term is $0 \times 3 = 0$, which hides the mistake.
>
> (c) `assert g[2, 1] == 9`. Test a later row in a **non-square** grid. In a square grid `n_rows == n_cols`, so the bug is invisible.

#### 4. Novel transfer: write a module from a blank file

> [!question] Build `basket.py` and `test_basket.py`  
> `Basket(items: list[str])` must satisfy:
>
> - `add(item)` adds one copy of an item.
> - `len(b)` is the total number of items, counting duplicates.
> - `b["pear"]` is that item's count, or `0` if absent.
> - `"pear" in b` reports whether it is present.
> - Two baskets are equal when their counts match, in any order.
> - `repr(b)` looks like `Basket(['apple', 'apple', 'pear'])`, with items sorted.
> - Baskets can change, so decide whether they should be hashable.
>
> Include type annotations and tests for the empty, many and invalid cases. Then run `python -m pytest`, `mypy basket.py` and `ruff check .`.

> [!check]- Answer & Why
>
> 
>
```python
"""basket.py: a shopping basket that counts items."""


class Basket:
    def __init__(self, items: list[str]) -> None:
        self._counts: dict[str, int] = {}
        for item in items:
            self.add(item)

    def add(self, item: str) -> None:
        self._counts[item] = self._counts.get(item, 0) + 1

    def __len__(self) -> int:
        return sum(self._counts.values())

    def __getitem__(self, item: str) -> int:
        return self._counts.get(item, 0)

    def __contains__(self, item: object) -> bool:
        return item in self._counts

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Basket):
            return NotImplemented
        return self._counts == other._counts

    def __repr__(self) -> str:
        items: list[str] = []
        for item in sorted(self._counts):
            for _ in range(self._counts[item]):
                items.append(item)
        return f"Basket({items!r})"
```
>
> 
>
```python
"""test_basket.py"""

import pytest

from basket import Basket


def test_empty_basket() -> None:
    empty = Basket([])
    assert len(empty) == 0
    assert not empty
    assert empty["apple"] == 0
    assert "apple" not in empty


def test_counts_duplicates() -> None:
    basket = Basket(["apple", "pear", "apple"])
    assert len(basket) == 3
    assert basket["apple"] == 2


def test_equality_ignores_order() -> None:
    assert Basket(["a", "b", "a"]) == Basket(["a", "a", "b"])
    assert Basket(["a"]) != Basket(["a", "a"])
    assert Basket(["a"]) != ["a"]


def test_repr_is_sorted() -> None:
    basket = Basket(["pear", "apple", "apple"])
    assert repr(basket) == "Basket(['apple', 'apple', 'pear'])"


def test_is_unhashable() -> None:
    with pytest.raises(TypeError):
        hash(Basket([]))
```
>
> **Why:** storing counts in a dict makes lookup fast and makes equality ignore order, because dict `==` compares key-value pairs. The class defines no `__hash__` on purpose: `add` changes the data that equality depends on.

#### 5. Spiral link: aliasing

> [!question] Predict the line
>
> 
>
```python
a = Basket(["apple"])
b = a
c = Basket(["apple"])
b.add("pear")
print(len(a), a == b, a == c, a is c)
```

> [!check]- Answer & Why  
> `2 True False False`.
>
> `a` and `b` name one object, so adding through `b` is visible through `a`. `c` is separate: it started equal to `a` and stopped being equal when `a`'s object changed.

#### 6. Spiral link: hashing and cost

> [!question] Correct but slow?  
> A class has a correct `__eq__`, unchanging data and `def __hash__(self) -> int: return 0`. You add 1,000 unequal objects to a set. Are the results still correct? What happens to the cost?

> [!check]- Answer & Why  
> The results are correct, because equal objects do share a hash. The cost is poor: every object collides, so each new one must be compared with those already stored. That is at least
>
> $$
> 0 + 1 + \dots + 999 = \frac{1000 \times 999}{2} = 499{,}500
> $$
>
> comparisons. Building the set grows quadratically, while a well-spread hash gives roughly linear growth. `__eq__` protects correctness; a good `__hash__` protects speed.

---

### Retention Anchors

**Primitives**

| Syntax | Method | Without it |
| --- | --- | --- |
| `repr(x)` | `__repr__` | Class name and memory address |
| `len(x)` | `__len__` | `TypeError` |
| `x[k]` | `__getitem__` | `TypeError` |
| `v in x` | `__contains__` | Fallback, or `TypeError` |
| `x == y` | `__eq__` | Identity comparison |
| set item, dict key | `__hash__` with `__eq__` | Identity-based hash |

**Causal edges**

- Syntax → method on the class → your definition of the behavior.
- Custom `__eq__` → default hash removed → unhashable until you add `__hash__`.
- Equal objects → must have equal hashes.
- Hashed data changes → lookup by hash fails.
- Comma inside brackets → one tuple key → your method must check the shape.

**Refuted misconceptions**

- ~~`==` compares contents for any class.~~ Without `__eq__`, it compares identity.
- ~~`is` and `==` are interchangeable.~~ `is` asks "same object?"; `==` asks "equal value?".
