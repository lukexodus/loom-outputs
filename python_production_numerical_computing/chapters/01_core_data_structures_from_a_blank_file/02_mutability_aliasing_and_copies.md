## Mutability, Aliasing, and Copies

### Advance Organizer

You are in **Core Data Structures from a Blank File**. This unit answers one question: *when I change data through one name, which other names see the change?*

Two refreshers:

- **Lists, methods, and slices:** a list is an ordered collection, methods such as `append` and `sort` change it in place, and a slice such as `a[0:2]` builds a new list.
- **Names point to objects:** `=` attaches a name to an object (a value living in memory).

This matters when a function quietly changes its caller's data, or when changing one grid cell changes a whole column. "Grid" here means a list of row lists, with shape (rows, columns). The same question returns later with numerical arrays.

> [!question] Entry Prediction  
> Write down both printed lines before reading on.
>
> 
>
```python
a = [1, 2]
b = a
b.append(3)

n = 5
m = n
m = m + 1

print(a)
print(n)
```

> [!check]- Answer & Why  
> It prints `[1, 2, 3]`, then `5`.
>
> `b = a` gives the same list a second name, so appending through `b` is visible through `a`. In the number case, `m + 1` produces a different number object and moves only the name `m` to it. `n` still points to `5`.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a shared board and a photocopy

Two teammates looking at **one whiteboard** see each other's edits. A **photocopy** is a second sheet, so writing on it leaves the board alone.

Save this as `board.py` and run `python board.py`:

```python
a = [1, 2]
b = a          # second name, same list
c = a.copy()   # new list with the same contents

print(a == c)  # True
print(a is c)  # False
print(a is b)  # True

b.append(3)
print(a)       # [1, 2, 3]
print(c)       # [1, 2]
```

- `==` asks: **do these have equal values?**
- `is` asks: **are these the very same object?**

#### Representational: the object diagram

An **object diagram** draws names, objects, and arrows from each name to its object. Here is the state after `b.append(3)`:

```mermaid
flowchart LR
  a(["name a"]) --> L1["list object 1<br/>1, 2, 3"]
  b(["name b"]) --> L1
  c(["name c"]) --> L2["list object 2<br/>1, 2"]
```

Two or more references to the same object are called **aliasing**. `a` and `b` are **aliases**. A **reference** is one of those arrows.

#### Two different actions

| Action | Example | What moves or changes | Do aliases see it? |
| --- | --- | --- | --- |
| **Mutate** | `b.append(3)` or `b[0] = 9` | The list object's contents | Yes |
| **Rebind** | `b = [7]` | Only the name `b` gets a new arrow | No |

#### Mutable and immutable objects

A **mutable** object can have its contents changed after it is created. An **immutable** object cannot.

| Type | Example | Mutable? |
| --- | --- | --- |
| `list` | `[1, 2]` | Yes |
| `int` | `5` | No |
| `float` | `2.5` | No |
| `bool` | `True` | No |
| `str` (text) | `"hi"` | No |

Sharing an immutable object is harmless, because nobody can change it. You can only point a name somewhere else.

#### The abstract rules

1. `name2 = name1` never copies. It adds an arrow.
2. Mutating an object is visible through every path of arrows that reaches it.
3. Rebinding changes one arrow and leaves the old object as it was.

#### Worked example: three ways to "have another grid"

A list does not physically contain its inner lists. Each position, or **slot**, holds a reference. So a copy has a **depth**:

- A **shallow copy** makes a new outer list whose slots point to the *same* inner objects.
- A **deep copy** makes a new outer list and also new copies of the mutable objects inside, at every level.

```python
import copy

grid = [[1, 2], [3, 4]]
alias = grid
shallow = grid.copy()
deep = copy.deepcopy(grid)
```

```mermaid
flowchart LR
  grid(["grid"]) --> A["outer list A"]
  alias(["alias"]) --> A
  shallow(["shallow"]) --> B["outer list B"]
  deep(["deep"]) --> C["outer list C"]
  A -->|slot 0| R0["row: 1, 2"]
  A -->|slot 1| R1["row: 3, 4"]
  B -->|slot 0| R0
  B -->|slot 1| R1
  C -->|slot 0| R2["new row: 1, 2"]
  C -->|slot 1| R3["new row: 3, 4"]
```

Now make two changes:

```python
grid[0][0] = 99       # Change 1: mutate an inner row
grid.append([5, 6])   # Change 2: mutate the outer list
```

| Name | Start | After change 1 | After change 2 |
| --- | --- | --- | --- |
| `grid` | `[[1,2],[3,4]]` | `[[99,2],[3,4]]` | `[[99,2],[3,4],[5,6]]` |
| `alias` | `[[1,2],[3,4]]` | `[[99,2],[3,4]]` | `[[99,2],[3,4],[5,6]]` |
| `shallow` | `[[1,2],[3,4]]` | `[[99,2],[3,4]]` | `[[99,2],[3,4]]` |
| `deep` | `[[1,2],[3,4]]` | `[[1,2],[3,4]]` | `[[1,2],[3,4]]` |

**Why, step by step:**

1. Change 1 mutates the first row. `grid`, `alias`, and `shallow` all have a path to that row. `deep` has its own row.
2. Change 2 adds a slot to outer list A. Only `grid` and `alias` point to A.

There are three common ways to write a shallow copy of a list: `a.copy()`, `a[:]`, and `list(a)`. For a deep copy, use `copy.deepcopy(a)`. Do not name your own variable `copy`, or it will hide the module.

#### Worked example: copy as deep as the job needs

This is a runnable module, `copies.py`. The labels such as `list[int]` are **type hints**: they document the expected types, but Python does not enforce them while running.

```python
def with_bonus(scores: list[int], bonus: int) -> list[int]:
    result = scores.copy()
    for i in range(len(result)):
        result[i] = result[i] + bonus
    return result

def with_cell(grid: list[list[int]], row: int, col: int, value: int) -> list[list[int]]:
    result = []
    for r in range(len(grid)):
        result.append(grid[r].copy())
    result[row][col] = value
    return result

scores = [70, 80]
assert with_bonus(scores, 5) == [75, 85]
assert scores == [70, 80]

seats = [[0, 0], [0, 0]]
new_seats = with_cell(seats, 1, 0, 7)
assert new_seats == [[0, 0], [7, 0]]
assert seats == [[0, 0], [0, 0]]
assert new_seats[0] is not seats[0]   # "is not": different objects
print("all checks passed")
```

**Why these depths:**

- `with_bonus` needs one shallow copy. The items are immutable integers, and replacing a slot affects only `result`.
- `with_cell` needs a new outer list **and** new rows. The loop builds both. Integers need no copying.
- The asserts check the returned value *and* that the input survived. Checking only the first would miss an aliasing bug.

#### Faded example: you complete it

> [!question] Fill the four blanks
>
> 
>
```python
def with_item(shelves: list[list[str]], shelf: int, item: str) -> list[list[str]]:
    result = []
    for r in range(len(shelves)):
        result.append(______)     # blank 1
    result[shelf].______(item)    # blank 2
    return ______                 # blank 3


shelves = [["tape"], ["glue"]]
out = with_item(shelves, 0, "pen")
assert out == [["tape", "pen"], ["glue"]]
assert shelves == ______          # blank 4
```

> [!check]- Answer & Why
>
> 1. `shelves[r].copy()` gives the result its own row.
> 2. `append` mutates that new row.
> 3. `result` is the new outer list.
> 4. `[["tape"], ["glue"]]`, because the input must be unchanged.
>
> Starting with `result = shelves.copy()` and then appending to `result[shelf]` would change the caller's row, since a shallow copy shares it.

---

### First-Principles Mechanism & Misconceptions

#### Why Python behaves this way

Assignment only attaches a name to an existing object. It takes the same small step whether the list has 2 items or 2 million. Copying takes work for every slot copied, so Python does it only when your code asks for it.

#### Misconception 1: "`b = a` makes an independent copy"

> [!question] Predict
>
> 
>
```python
original = [3, 1, 2]
working = original
working.sort()
print(original)
```

> [!check]- Answer & Why (Refute and Repair)  
> It prints `[1, 2, 3]`.
>
> **Refute:** `working is original` is `True`. There is only one list, and `sort` mutated it.
>
> **Repair:** write `working = original.copy()`. Then sorting `working` leaves `original` as `[3, 1, 2]`.

#### Misconception 2: "`[[0] * 3] * 3` makes three independent rows"

> [!question] Predict
>
> 
>
```python
grid = [[0] * 3] * 3
grid[0][0] = 7
print(grid)
```

> [!check]- Answer & Why (Refute and Repair)  
> It prints `[[7, 0, 0], [7, 0, 0], [7, 0, 0]]`.
>
> **Refute:** `grid[0] is grid[1]` is `True`. The inner `[0] * 3` builds one row. The outer `* 3` repeats the *reference* to that row three times.
>
> **Repair:** build a new row on every pass.
>
> 
>
```python
grid = []
for r in range(3):
    grid.append([0] * 3)
```
>
> Now `grid[0][0] = 7` gives `[[7, 0, 0], [0, 0, 0], [0, 0, 0]]`. The inner `[0] * 3` is safe because integers are immutable.

#### Boundary conditions

| Situation | What holds |
| --- | --- |
| Flat list of immutable items | A shallow copy is enough for independence |
| List containing lists | A shallow copy still shares the inner lists |
| `b += [3]` where `b` is a list | Mutates the list, so aliases see it |
| `b = b + [3]` | Builds a new list and rebinds `b` |
| `m += 1` where `m` is an integer | Rebinds `m`, since integers are immutable |
| Checking with `==` | Cannot tell you whether two names share an object |

One more boundary: `deepcopy` keeps track of what it has already copied, so **sharing inside the original stays sharing inside the copy**.

> [!question] Does a deep copy repair a bad grid?
>
> 
>
```python
import copy

bad = [[0] * 2] * 2
fixed = copy.deepcopy(bad)
fixed[0][0] = 1
print(fixed)
```

> [!check]- Answer & Why  
> It prints `[[1, 0], [1, 0]]`.
>
> `fixed` is independent of `bad`, but its two slots still share one (new) row. Fix the construction of the grid instead.

---

### Contrasting Cases

|  | Case A: flat list | Case B: nested, shallow | Case C: nested, deep |
| --- | --- | --- | --- |
| Setup | `a = [1, 2]` | `a = [[1], [2]]` | `a = [[1], [2]]` |
| Copy | `b = a.copy()` | `b = a.copy()` | `b = copy.deepcopy(a)` |
| Change | `b[0] = 9` | `b[0].append(9)` | `b[0].append(9)` |
| `a` afterwards | `[1, 2]` | `[[1, 9], [2]]` | `[[1], [2]]` |
| Reason | Replaced a slot in the new list | Mutated a shared row | Mutated a private row |

**Non-example (looks like aliasing trouble, but is safe):**

```python
a = [1, 2]
b = a           # aliases for now
b = b + [3]     # new list; b is rebound
print(a)        # [1, 2]
```

The names did share an object, but nobody mutated it.

**To choose a depth, ask what you will mutate:**

| Your plan | Copy needed |
| --- | --- |
| Only read the data | None |
| Reorder or replace outer slots | Shallow |
| Change cells in a list of rows | Copy the outer list and the affected rows |
| Return a fully independent grid | Copy every row |
| Change data at deep or unknown nesting | `copy.deepcopy` |

---

### Exit Check (Unassisted Production)

Close the material above. Answer each item before opening its key.

> [!question] 1. Mechanism recall  
> In your own words, what does `b = a` do? What is new after `b = a.copy()`, and what is still shared?

> [!check]- Answer & Why  
> `b = a` points a second name at the same object. `a.copy()` creates a new outer list with new slots. Those slots refer to the same items as before. This matters when an item is mutable.

> [!question] 2. Discrimination: who sees what?  
> Draw the object diagram, then predict all three lines.
>
> 
>
```python
import copy

base = [[1, 2], [3, 4]]
alias = base
shallow = base.copy()
deep = copy.deepcopy(base)

base[0].append(9)
base[1] = [0]
base.append([5])

print(alias)
print(shallow)
print(deep)
```

> [!check]- Answer & Why
>
> 
>
```text
[[1, 2, 9], [0], [5]]
[[1, 2, 9], [3, 4]]
[[1, 2], [3, 4]]
```
>
> - `alias` is the same outer list as `base`, so it sees everything.
> - `shallow` shares the first row, so it sees the `9`. Assigning `base[1]` changed a slot only in the original outer list, so `shallow` keeps `[3, 4]`. It does not get the appended row.
> - `deep` shares none of these lists.

> [!question] 3. Shape debugging  
> This should return a grid of shape (rows, columns).
>
> 
>
```python
def make_grid(rows: int, cols: int) -> list[list[int]]:
    row = []
    grid = []
    for r in range(rows):
        for c in range(cols):
            row.append(0)
        grid.append(row)
    return grid
```
>
> For `make_grid(2, 3)`, predict the number of rows, the length of each row, and whether the rows are the same object. Then fix it and write asserts that would catch both bugs.

> [!check]- Answer & Why  
> There are 2 rows, each of length **6**, and both are the **same object**. The single `row` keeps growing and gets appended twice.
>
> Move the row creation inside the outer loop:
>
> 
>
```python
def make_grid(rows: int, cols: int) -> list[list[int]]:
    grid = []
    for r in range(rows):
        row = []
        for c in range(cols):
            row.append(0)
        grid.append(row)
    return grid


g = make_grid(2, 3)
assert len(g) == 2
assert len(g[0]) == 3       # catches the wrong shape
assert len(g[1]) == 3
assert g[0] is not g[1]     # catches the shared row
```

> [!question] 4. Novel transfer: blank file  
> Create `curve.py`. Write `add_curve(gradebook, points)` with type hints. It returns a new list of rows with `points` added to every integer score.
>
> - The input must not change.
> - Rows may have different lengths (so there may be no single column count).
> - Do not use `deepcopy`.
> - Include asserts for the values, the unchanged input, row independence, and an empty gradebook.
>
> Run it with `python curve.py`.

> [!check]- Answer & Why
>
> 
>
```python
def add_curve(gradebook: list[list[int]], points: int) -> list[list[int]]:
    result = []
    for r in range(len(gradebook)):
        new_row = gradebook[r].copy()
        for c in range(len(new_row)):
            new_row[c] = new_row[c] + points
        result.append(new_row)
    return result


book = [[70, 80], [90]]
curved = add_curve(book, 5)
assert curved == [[75, 85], [95]]
assert book == [[70, 80], [90]]
assert curved[0] is not book[0]
assert curved[1] is not book[1]
assert add_curve([], 5) == []
print("all checks passed")
```
>
> Each row gets one shallow copy, which is enough because scores are immutable. `gradebook.copy()` alone would share the rows, so changing `new_row[c]` through them would alter the input. Using `len(new_row)` handles rows of different lengths.

> [!question] 5. Spiral link: names inside functions  
> A parameter is a local name. `-> None` means the function returns no useful value. What prints?
>
> 
>
```python
def reset(items: list[int]) -> None:
    items.append(0)
    items = []
    items.append(1)


nums = [5]
reset(nums)
print(nums)
```

> [!check]- Answer & Why  
> It prints `[5, 0]`.
>
> On entry, `items` and `nums` are aliases, so the first `append` is visible outside. `items = []` rebinds only the local name. The `1` goes into the new list, which `nums` never points to.

---

### Retention Anchors

**Primitives**

- **Object:** has a type and a value.
- **Reference:** an arrow from a name or slot to an object.
- **Alias:** another route to the same object.
- **Shallow copy:** new outer list, same inner objects.
- **Deep copy:** new mutable objects at every level, preserving sharing patterns within the structure.

**Causal edges**

- Assignment → new arrow, no copy.
- Mutating a shared object → every alias sees it.
- Rebinding → only that name or slot changes its target.
- Immutable items → sharing them cannot cause mutation surprises.
- Nested mutable data → decide which levels need copying.

**Refuted misconceptions**

- ~~`b = a` is a copy.~~ It is the same object.
- ~~`[[0] * 3] * 3` has three rows of its own.~~ It has one row referenced three times.
- ~~`.copy()` copies everything.~~ It copies one level.
