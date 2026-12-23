## Function Signatures in Full

### Advance Organizer

**Goal.** Given examples of how a function will be called, write its first line from a blank file, and predict which calls fail before you run them.

**Words used in this unit**

| Term | Meaning | Example |
| --- | --- | --- |
| **Call site** | A place in code where a function is called | `greet("Ana")` |
| **Signature** | The function's name and parameter list | `greet(name, greeting)` |
| **Parameter** | A name listed in the `def` line | `name` |
| **Argument** | A value supplied at a call site | `"Ana"` |
| **Bind** | Attach a parameter name to a value | `name` → `"Ana"` |

**Refreshers**

- From your Log Summarizer build: you split a spec into functions, then counted items by key in a dictionary.
- From Mutability and Aliasing: two names can refer to one list, so a change made through one name shows through the other.
- From Functions: each call gets its own local names, but those names may still refer to objects that exist outside the call.

**When to use this procedure.** Use it whenever a function needs optional settings, named settings, or a varying number of inputs.

The shape exercises here use lists of lists, because NumPy arrays have not been introduced yet. Error messages are from CPython (the standard Python program) 3.10 or later, and wording may differ slightly between versions.

> [!question] Entry Prediction  
> Write down the two printed lines before opening the answer.
>
> 
>
```python
def add_tag(tag, tags=[]):
    tags.append(tag)
    return tags

first = add_tag("red")
second = add_tag("blue")
print(first)
print(second)
```
>
> Here `tags=[]` means "use this list if the caller gives no `tags`."

> [!check]- Answer & Why  
> Both lines print `['red', 'blue']`.
>
> The `[]` is built **once**, when Python runs the `def` statement. Every call that omits `tags` reuses that one list. So `first` and `second` are two names for the same object.
>
> If you predicted `['red']` and `['blue']`, you assumed each call gets a fresh list. The experiment later in this unit shows why it does not.

---

### Conceptual Why + Worked Example

#### Step 1: Two ways to supply an argument

```python
def greet(name, greeting):
    return f"{greeting}, {name}"

assert greet("Ana", "Hi") == "Hi, Ana"                  # by position
assert greet(greeting="Hi", name="Ana") == "Hi, Ana"    # by name
assert greet("Ana", greeting="Hi") == "Hi, Ana"         # mixed
```

A **positional argument** is matched by its place in the line. A **keyword argument** is written `name=value` and is matched by its name.

**Keyword arguments can be written in any order.** The second call reverses the definition order and still works, because the name tells Python where each value goes.

One ordering rule does exist: plain positional values must come **before** keyword values. `greet(name="Ana", "Hi")` is a `SyntaxError`, meaning Python rejects the file's grammar and runs none of it.

#### Step 2: Default values

A **default value** is used when the caller leaves that argument out.

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}"

assert greet("Ana") == "Hello, Ana"
assert greet("Ana", "Hi") == "Hi, Ana"
```

`name` has no default, so it is **required**. `greeting` is **optional**. Among positional parameters, required ones come first. Otherwise Python could not tell which parameter a single value was meant for.

#### Step 3: Keyword-only arguments

Look at the call `log_line("disk full", "ERROR", True)`. A reader cannot tell what `True` means. A **keyword-only** parameter forces the caller to write its name. You create one by placing it after a lone `*`.

```python
def log_line(message, level="INFO", *, shout=False):
    if shout:
        message = message.upper()   # new string in capital letters
    return f"[{level}] {message}"
```

The `*` is not a parameter and receives no value. It marks the point after which names are compulsory.

#### Step 4: How Python binds a call

Trace `log_line("disk full", shout=True)`:

| Stage | `message` | `level` | `shout` |
| --- | --- | --- | --- |
| Fill by position | `"disk full"` | empty | empty |
| Fill by name | `"disk full"` | empty | `True` |
| Fill from defaults | `"disk full"` | `"INFO"` | `True` |

The body runs only when every parameter has exactly one value. This is why bad calls raise `TypeError`: some parameter would get zero values or two, or some value has nowhere to go.

```mermaid
flowchart TD
  A["Read the call"] --> S{"Plain value written after name=value?"}
  S -- yes --> SE["SyntaxError: nothing in the file runs"]
  S -- no --> B["1. Fill positional parameters left to right"]
  B --> C{"Positional values left over?"}
  C -- "yes, and no *args" --> E["TypeError"]
  C -- "yes, and *args exists" --> D["Collect extras in args"]
  C -- no --> F["2. Match each keyword by name"]
  D --> F
  F --> G{"Parameter already filled?"}
  G -- yes --> E
  G -- no --> H{"Unknown name and no **kwargs?"}
  H -- yes --> E
  H -- "no (unknown names go to kwargs)" --> I["3. Fill empty parameters from defaults"]
  I --> J{"Any parameter still empty?"}
  J -- yes --> E
  J -- no --> K["Body runs"]
```

The diagram mentions `*args` and `**kwargs`, which Step 6 explains.

> [!question] Predict: which calls to `log_line` fail?  
> For each call, write the result, or the error type and the reason.
>
> 1. `log_line()`
> 2. `log_line("x", "WARN", True)`
> 3. `log_line(level="WARN", message="x")`
> 4. `log_line("x", message="y")`
> 5. `log_line("x", Shout=True)`
> 6. `log_line(message="x", "WARN")`

> [!check]- Answer & Why
>
> 1. `TypeError: log_line() missing 1 required positional argument: 'message'`. Nothing fills `message`.
> 2. `TypeError: log_line() takes from 1 to 2 positional arguments but 3 were given`. The `*` stops position-filling before `shout`.
> 3. Returns `"[WARN] x"`. Keyword order is free.
> 4. `TypeError: log_line() got multiple values for argument 'message'`. Position filled it, then the name tried again.
> 5. `TypeError: log_line() got an unexpected keyword argument 'Shout'`. Names are case-sensitive.
> 6. `SyntaxError: positional argument follows keyword argument`. This is caught before the program starts.

#### Step 5: Defaults are evaluated once

**Evaluate** means "work out the value of an expression." Running `def` creates a function object, evaluates each default, and stores the results on that object. You can inspect them through `__defaults__`, a tuple holding the stored positional defaults.

```python
def add_tag(tag, tags=[]):
    tags.append(tag)
    return tags

print(add_tag.__defaults__)   # ([],)
first = add_tag("red")
print(add_tag.__defaults__)   # (['red'],)
second = add_tag("blue")
print(add_tag.__defaults__)   # (['red', 'blue'],)
print(first is second)        # True: one object, two names
```

```mermaid
flowchart LR
  F["function object add_tag"] -- "stored default for tags" --> L["ONE list: ['red', 'blue']"]
  A["name first"] --> L
  B["name second"] --> L
```

**The fix.** Store a harmless placeholder, then build the list inside the body, which runs on every call. `None` is Python's built-in value for "nothing here." The test `tags is None` asks whether `tags` refers to that exact object.

```python
def add_tag(tag, tags=None):
    if tags is None:          # caller supplied no list
        tags = []             # fresh list for this call
    tags.append(tag)
    return tags

assert add_tag("red") == ["red"]
assert add_tag("blue") == ["blue"]
```

#### Step 6: `*args` and `**kwargs`

Sometimes you cannot list every input in advance.

- `*values` collects **extra positional** arguments into a tuple.
- `**labels` collects **extra keyword** arguments into a dictionary.

The stars do the work. The names `args` and `kwargs` are only a custom.

**Worked derivation.** Start from the call sites, written as expectations:

```python
assert tally() == {"total": 0, "count": 0}
assert tally(3, 4) == {"total": 7, "count": 2}
assert tally(3, 4, scale=10) == {"total": 70, "count": 2}
assert tally(3, unit="ms") == {"total": 3, "count": 1, "unit": "ms"}
```

| Observation at the call sites | Decision | Why |
| --- | --- | --- |
| Zero, one, or two plain numbers | `*values` | The count varies |
| `scale` is named and often omitted | `scale=1` after `*values` | Multiplying by 1 changes nothing |
| `unit` is an extra label | `**labels` | Callers may invent label names |

```python
def tally(*values, scale=1, **labels):   # scale is keyword-only
    total = 0                            # correct answer for no values
    for v in values:                     # values is a tuple
        total = total + v * scale
    result = {"total": total, "count": len(values)}
    for key, value in labels.items():    # labels is a dictionary
        result[key] = value              # copy each label across
    return result
```

Any parameter after `*values` is automatically keyword-only, because `*values` takes all remaining positional values.

Stars also work **at the call site**, where they do the reverse and spread a collection out:

```python
numbers = [3, 4]
options = {"scale": 10, "unit": "ms"}
assert tally(*numbers, **options) == {"total": 70, "count": 2, "unit": "ms"}
```

#### The procedure, generalized

1. Write every call site with its expected result.
2. Plain values in fixed places become positional parameters.
3. A varying number of plain values becomes `*args`.
4. A sometimes-omitted input gets a default.
5. Settings that should be named go after `*args`, or after a lone `*`.
6. Open-ended names become `**kwargs`.
7. A list, dictionary, or set default becomes `None`.
8. Run the asserts, then try calls that should fail.

The order in the `def` line is:

`required, defaulted, *args or *, keyword_only, **kwargs`

Call sites can permit more than one signature. When they do, choose the stricter one, especially for `True`/`False` settings.

---

### Faded Example

Fill each blank on paper, then type and run your version.

> [!question] Part A: Derive a grid builder
>
> 
>
```python
def make_grid(________):
    return [[____ for c in range(____)] for r in range(____)]

assert make_grid(2, 3) == [[0, 0, 0], [0, 0, 0]]
assert make_grid(2, 3, fill=7) == [[7, 7, 7], [7, 7, 7]]
# Requirement: make_grid(2, 3, 7) must raise TypeError
```

> [!check]- Answer & Why
>
> 
>
```python
def make_grid(n_rows, n_cols, *, fill=0):
    return [[fill for c in range(n_cols)] for r in range(n_rows)]
```
>
> The inner comprehension builds one row of length `n_cols`. The outer one repeats it `n_rows` times, giving shape `(n_rows, n_cols)`. The `*` rejects `7` as a third positional value.

> [!question] Part B: Collect rows safely
>
> 
>
```python
def add_row(*cells, table=____):
    if table ________:
        table = ____
    table.append([cell for cell in cells])
    return table

t = add_row(1, 2, 3)
u = add_row(4, 5)
assert t == [[1, 2, 3]]
assert u == [[4, 5]]
t = add_row(4, 5, 6, table=t)
assert t == [[1, 2, 3], [4, 5, 6]]
```

> [!check]- Answer & Why  
> The blanks are `None`, `is None`, and `[]`.
>
> A `[]` default would make `t` and `u` the same list, so the first assert after creating `u` would fail. `table` must be passed by name, because `*cells` absorbs every positional value.

> [!question] Part C: Shape debugging  
> Using `make_grid` from Part A, the programmer wants **2 rows and 4 columns**:
>
> 
>
```python
grid = make_grid(4, 2)
grid[1][3] = 9
```
>
> 1. What shape is `grid`?
> 2. Which line fails, and with what error?
> 3. Change the signature so that unnamed sizes are rejected at the call.

> [!check]- Answer & Why
>
> 1. Shape `(4, 2)`: four rows of two columns.
> 2. The second line: `IndexError: list assignment index out of range`. Row 1 has only column indexes 0 and 1.
> 3. `def make_grid(*, n_rows, n_cols, fill=0):`
>
> Now `make_grid(4, 2)` raises a `TypeError` at the line containing the mistake. The correct call is `make_grid(n_rows=2, n_cols=4)`.
>
> Note the cost: Part A's positional calls stop working too. Changing a signature can break existing call sites. Naming also cannot stop someone typing the wrong number, though it makes the error easier to see.

---

### Boundary Conditions & Failure Modes

#### Defaults remember the value at `def` time

```python
step = 10

def bump(x, by=step):
    return x + by

step = 99
assert bump(1) == 11    # not 100
```

Rebinding `step` does not alter the object already stored as the default. A new default appears only if the `def` statement runs again.

Unchangeable defaults such as numbers, strings, `True`, `False`, and `None` are safe to share. The danger is a default that a call **mutates** (changes in place).

#### Test for `None`, not for emptiness

Writing `if not tags:` is wrong here, because an empty list also counts as false. A caller's own empty list would be silently replaced, and it would stay empty. Use `if tags is None:`.

The `None` placeholder stops working if `None` is itself a meaningful input that must be told apart from omission. That case needs a different design.

#### `**kwargs` can hide typing mistakes

```python
assert tally(3, 4, scael=10) == {"total": 7, "count": 2, "scael": 10}
```

The misspelled `scale` raises no error. It becomes a label, and the total is wrong. Add `**kwargs` only when unknown names are truly wanted.

#### Where the failure happens

| Code | Outcome | Reason |
| --- | --- | --- |
| `def f(a=1, b):` | `SyntaxError` | Required positional parameter after a defaulted one |
| `def f(*, a=1, b):` | Valid | Keyword-only values are matched by name |
| `tally([3, 4])` | `TypeError` inside the body | The whole list is one value, so `0 + [3, 4]` fails |
| `tally(*[3, 4])` | Works | The list is spread into two values |

A matching signature does not guarantee suitable values. Binding can succeed and the body can still fail.

---

### Exit Check (Unassisted Problem & Transfer)

Close or scroll past the material above. Do not copy from it.

> [!question] A: Write from a blank file  
> Create `signature_exit.py`. Write `count_levels` so that these checks pass. The **level** is the first word of a line. You may assume every line has at least one word.
>
> 
>
```python
assert count_levels() == {}
assert count_levels("ERROR a", "INFO b", "ERROR c") == {"ERROR": 2, "INFO": 1}
assert count_levels("error a", "ERROR b") == {"error": 1, "ERROR": 1}
assert count_levels("error a", "ERROR b", ignore_case=True) == {"ERROR": 2}
assert count_levels("INFO a", "ERROR b", skip="INFO") == {"ERROR": 1}
saved = ["INFO a", "INFO b"]
assert count_levels(*saved) == {"INFO": 2}
print("all checks passed")
```
>
> Run it with `python signature_exit.py`. Then predict the outcome of each call:
>
> 1. `count_levels(lines=saved)`
> 2. `count_levels("INFO a", True)`

> [!check]- Answer & Why
>
> 
>
```python
def count_levels(*lines, ignore_case=False, skip=None):
    counts = {}
    for line in lines:
        level = line.split()[0]
        if ignore_case:
            level = level.upper()
        if level != skip:
            counts[level] = counts.get(level, 0) + 1
    return counts
```
>
> The number of lines varies, so use `*lines`. Both settings are optional and named, so they follow it. `skip=None` means no level is skipped, since a string is never equal to `None`.
>
> 1. `TypeError: count_levels() got an unexpected keyword argument 'lines'`. A `*lines` parameter cannot be filled by name.
> 2. Binding succeeds, because `*lines` accepts any value. The body then raises `AttributeError`, meaning the object lacks the requested method: `True` has no `split`.

> [!question] B: Shape debugging
>
> 
>
```python
def shape(*rows):
    if len(rows) == 0:
        return (0, 0)
    return (len(rows), len(rows[0]))

grid = [[1, 2, 3], [4, 5, 6]]
print(shape(*grid))
print(shape(grid))
```
>
> Predict both outputs, and state what `rows` contains in each call.

> [!check]- Answer & Why
>
> - `shape(*grid)` gives `(2, 3)`. `rows` is `([1, 2, 3], [4, 5, 6])`.
> - `shape(grid)` gives `(1, 2)`. `rows` is `(grid,)`, a tuple with one item. That item has length 2.
>
> The second call raises no error and returns a plausible but wrong shape. When a shape has an unexpected leading `1`, check for a missing `*`.

> [!question] C: Transfer to a new situation  
> Two school terms should have separate rosters (class lists).
>
> 
>
```python
def enroll(course, student, rosters={}):
    if course not in rosters:
        rosters[course] = []
    rosters[course].append(student)
    return rosters

fall = enroll("math", "Ana")
spring = enroll("math", "Ben")
```
>
> 1. What is `fall` after both calls?
> 2. Rewrite the function so that separate calls are independent, while a caller can still add to an existing roster.
> 3. Write two asserts that would catch the bug.

> [!check]- Answer & Why
>
> 1. `{"math": ["Ana", "Ben"]}`. `fall` and `spring` are the same stored dictionary.
> 2. 
>
   ```python
   def enroll(course, student, rosters=None):
       if rosters is None:
           rosters = {}
       if course not in rosters:
           rosters[course] = []
       rosters[course].append(student)
       return rosters
   ```
> 3. 
>
   ```python
   fall = enroll("math", "Ana")
   spring = enroll("math", "Ben")
   assert fall == {"math": ["Ana"]}
   assert spring == {"math": ["Ben"]}
   ```
>
> A dictionary is changeable, so it has the same hazard as a list. Adding to an existing roster still works through `enroll("math", "Cy", rosters=fall)`.

**You pass** when your script prints `all checks passed` and your predictions for A, B, and C match, with correct reasons. If one misses, revisit the matching step and rewrite that function from a blank file.

---

### Retention Anchors

**Decision triggers**

| When you see... | Reach for... |
| --- | --- |
| "Usually the same value" | A default |
| A bare `True` or two easily swapped numbers | Keyword-only, using `*` |
| "Any number of items" | `*args` |
| "Any extra named labels" | `**kwargs` |
| "Start with an empty list or dictionary" | `None`, then create it in the body |

**Invariants** (rules that always hold)

- A call that runs the body gives every parameter exactly one bound value.
- Positional arguments come before keyword arguments, and keyword arguments may be in any order.
- Defaults are evaluated when `def` runs, not when the function is called.

**Error traps**

- `def f(items=[])` shares one list across calls.
- `if not items:` confuses an empty list with a missing one.
- `**kwargs` accepts misspelled names silently.
- `f(my_list)` passes one value, while `f(*my_list)` passes its items.

**Next:** Type Hints and a Static Checker adds written descriptions of what kind of value each parameter expects.
