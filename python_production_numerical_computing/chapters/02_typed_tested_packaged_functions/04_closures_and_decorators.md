## Closures and Decorators

### Advance Organizer

**Where this fits.** You can write typed functions, and you can pass a function around as a value. This unit covers functions that **build or replace other functions**.

**The problem it solves.** Suppose you want to time ten functions. Pasting the same clock code into all ten bodies means ten places to make mistakes. A decorator lets you write the timing code once and attach it with one line.

**Refreshers.**

- *Function signatures:* `*args` and `**kwargs` collect any positional and keyword arguments, so they can be passed on to another function.
- *Iteration and sorting:* a function name without parentheses is a value, as in `sorted(words, key=len)`, where `len` is handed over but not called by you.

You will learn three ideas in order:

```mermaid
flowchart LR
    A["Closure: inner function remembers outer names"] --> B["Wrapper: inner function calls a captured function"]
    B --> C["@ syntax: replace a name with its wrapper"]
```

> [!question] Entry Prediction  
> Write down the order in which `A`, `B`, `C`, `D` print. (Type annotations are partly left off to keep the focus.)
>
> 
>
```python
def announce(func):
    print("A")

    def wrapper():
        print("B")
        func()

    return wrapper


@announce
def greet() -> None:
    print("C")


print("D")
greet()
```

> [!check]- Answer & Why  
> The order is **A, D, B, C**.
>
> `A` prints as soon as Python finishes reading `def greet`, because `@announce` calls `announce(greet)` right then. `wrapper` is only *created* at that moment, so `B` waits. Then `D` prints. Finally `greet()` runs `wrapper`, which prints `B` and calls the original function, which prints `C`.
>
> If you predicted `D, A, B, C`, the second half of this unit targets exactly that model.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A function that remembers (closure)

You need two price calculators: one adds a fee of 5, the other a fee of 50.

```python
import collections.abc

def make_adder(fee: float) -> collections.abc.Callable[[float], float]:
    def add_fee(price: float) -> float:
        return price + fee

    return add_fee

add_small = make_adder(5.0)
add_big = make_adder(50.0)
print(add_small(100.0))  # 105.0
print(add_big(100.0))    # 150.0
```

Two new terms:

- The **enclosing function** is the outer one (`make_adder`) that surrounds another `def`.
- `collections.abc.Callable[[float], float]` is the annotation for "something you can call with one `float` that returns a `float`". It comes from the standard library.

| Step | Line run | What happens |
| --- | --- | --- |
| 1 | `add_small = make_adder(5.0)` | A call frame holds `fee = 5.0`. A new `add_fee` is created, linked to that `fee`, and returned. |
| 2 | `add_big = make_adder(50.0)` | A second call makes a separate `fee = 50.0` and a second `add_fee`. |
| 3 | `add_small(100.0)` | `price` is local. `fee` is found through the link: `100.0 + 5.0`. |
| 4 | `add_big(100.0)` | The other link is used: `100.0 + 50.0`. |

```mermaid
flowchart LR
    A["name add_small"] --> F1["first add_fee function"]
    F1 -. "reads fee from" .-> C1["storage box: fee = 5.0"]
    B["name add_big"] --> F2["second add_fee function"]
    F2 -. "reads fee from" .-> C2["storage box: fee = 50.0"]
```

**The rule.** A **closure** is a function together with live links to the enclosing names it uses. Python calls each storage box a **cell**.

#### Step 2: A function that wraps a function

Now capture a *function* instead of a number. You want every call to `double` to be logged, without editing its body.

```python
import collections.abc

def with_log(
    func: collections.abc.Callable[[int], int],
) -> collections.abc.Callable[[int], int]:
    def wrapper(x: int) -> int:
        print("calling with", x)   # before
        result = func(x)           # the original work
        print("got", result)       # after
        return result

    return wrapper

def double(x: int) -> int:
    return 2 * x

double = with_log(double)  # rebind the name
print(double(4))
```

Output:

```text
calling with 4
got 8
8
```

A **wrapper** is a new function that calls the original one and adds behavior before or after it. The last assignment rebinds the name `double` to the wrapper. The original is not lost, because the wrapper captured it as `func`.

```mermaid
flowchart LR
    N["name double"] -. "before rebinding" .-> O["original function"]
    N -- "after rebinding" --> W["wrapper function"]
    W -- "captured as func" --> O
```

A type checker may complain about rebinding a function name by hand. The next form is the usual way to write it.

#### Step 3: The `@` shorthand (decorator)

A **decorator** is a function that receives a function and returns what the name should refer to from then on.

| You write | Python does the equivalent of |
| --- | --- |
| `@with_log` `def double(x: int) -> int:` | `def double(x: int) -> int:` `double = with_log(double)` (after the body) |

**The invariant.** `@deco` above `def f` means `f = deco(f)`, run immediately after `f` is created. Whenever a decorator confuses you, write out that line.

---

### Worked Example: a timing decorator from scratch

Build it in this order.

| Step | What you write | Why |
| --- | --- | --- |
| 1 | `def timed(func):` | The decorator must receive the original. |
| 2 | `def wrapper(*args, **kwargs):` inside it | One wrapper then fits any signature. |
| 3 | Read the clock, call `func(*args, **kwargs)`, read it again | The timed work sits between the two readings. |
| 4 | `return result` | Without it, every decorated call returns `None`. |
| 5 | `return wrapper` with **no parentheses** | You hand back the function itself, not the result of calling it. |
| 6 | `@functools.wraps(func)` above `wrapper` | Keeps the original name and description. |

Two terms for step 6. A **docstring** is a string placed first in a function body to describe it. A function stores its docstring in `__doc__` and its name in `__name__`, both read with a dot.

Save this as `timing_demo.py` and run `python timing_demo.py`:

```python
import collections.abc
import functools
import time

def timed(
    func: collections.abc.Callable[..., float],
) -> collections.abc.Callable[..., float]:
    """Print how long each successful call to func takes."""

    @functools.wraps(func)
    def wrapper(*args: object, **kwargs: object) -> float:
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.6f} s")
        return result

    return wrapper

@timed
def mean(values: list[float]) -> float:
    """Return the sum divided by the count."""
    if not values:
        raise ValueError("values must not be empty")
    return sum(values) / len(values)

print(mean([2.0, 4.0, 9.0]))
print(mean.__name__)
assert mean([1.0, 3.0]) == 2.0
```

Output (your times will differ):

```text
mean took 0.000001 s
5.0
mean
mean took 0.000001 s
```

**Reading the annotations.** In `Callable[..., float]`, the `...` means "any arguments". `object` means "any kind of value". `:.6f` shows six digits after the decimal point.

**Limits of this version.**

- The checker no longer verifies the *arguments* passed to `mean`, because `...` accepts anything. A more precise annotation exists but is not needed yet.
- `mypy` accepts `func.__name__` here. `pyright` may flag it, because not everything callable has a name.
- One timing of a very fast call is noisy. Do not compare two algorithms from a single run.

`@functools.wraps(func)` is itself a decorator. The call `functools.wraps(func)` *returns* a decorator, so it expands to `wrapper = functools.wraps(func)(wrapper)`.

### Faded Example: log the shape

You will often debug numerical code by checking shapes. NumPy has not been introduced yet, so this exercise uses a grid stored as a list of rows, with shape `(rows, columns)`.

> [!question] Fill blanks 1 to 4, then predict the printed output
>
> 
>
```python
import collections.abc
import functools


def log_shape(
    func: collections.abc.Callable[..., list[list[int]]],
) -> collections.abc.Callable[..., list[list[int]]]:
    ______  # 1: keep name and docstring
    def wrapper(grid: list[list[int]]) -> list[list[int]]:
        print(f"in:  ({len(grid)}, {len(grid[0])})")
        result = ______  # 2
        print(f"out: ({len(result)}, {len(result[0])})")
        ______  # 3

    return ______  # 4


@log_shape
def transpose(grid: list[list[int]]) -> list[list[int]]:
    """Turn columns into rows."""
    return [[row[c] for row in grid] for c in range(len(grid[0]))]


transpose([[1, 2, 3], [4, 5, 6]])
```

> [!check]- Answer & Why
>
> 1. `@functools.wraps(func)`, so that `transpose.__name__` stays `"transpose"`.
> 2. `func(grid)`, the captured original. Calling `transpose(grid)` here would call the wrapper again and never stop.
> 3. `return result`, or the caller receives `None`.
> 4. `wrapper`, without parentheses.
>
> Output:
>
> 
>
```text
in:  (2, 3)
out: (3, 2)
```
>
> Transposing swaps the two numbers in the shape. This logger assumes at least one row: `grid[0]` on an empty list raises `IndexError`.

---

### First-Principles Mechanism & Misconceptions

#### Why the captured name survives

Normally, a function's local names disappear when the call returns. Python notices that `add_fee` uses `fee` from outside itself, so it keeps `fee` in a cell. The returned function still refers to that cell, so the cell stays alive.

You can look inside it. Type the `make_adder` code into a REPL, then run:

```python
add_small.__closure__[0].cell_contents  # 5.0
```

#### Misconception 1: "Decorator code runs only when I call the function"

> [!question] Predict  
> What does this file print? Note that `unused` is never called.
>
> 
>
```python
def noisy(func):
    print("decorating", func.__name__)
    return func


@noisy
def unused() -> None:
    print("running")
```

> [!check]- Answer & Why  
> It prints `decorating unused`.
>
> **Refuted:** the decorator ran with zero calls to `unused`. `def` is a statement that *runs*, and `@noisy` is a call that happens right after it.
>
> **Repair:** keep two moments separate.
>
| Moment | What runs |
| --- | --- |
| Definition time (once) | The decorator's own body |
| Call time (every call) | The wrapper's body, and the original if the wrapper calls it |

#### Misconception 2: "A closure saves a copy of the value"

> [!question] Predict
>
> 
>
```python
import collections.abc


def make_checkers() -> list[collections.abc.Callable[[int], bool]]:
    checkers: list[collections.abc.Callable[[int], bool]] = []
    for limit in [10, 20, 30]:
        def is_over(x: int) -> bool:
            return x > limit

        checkers.append(is_over)
    return checkers


first, second, third = make_checkers()
print(first(15), second(15), third(15))
```

> [!check]- Answer & Why  
> It prints `False False False`.
>
> **Refuted:** saved copies would give `True False False`. All three functions share *one* cell for `limit`. They read it when **called**, and by then the loop has left it at `30`.
>
> **Repair:** give each function its own cell by making each one in its own call.
>
> 
>
```python
def make_is_over(limit: int) -> collections.abc.Callable[[int], bool]:
    def is_over(x: int) -> bool:
        return x > limit

    return is_over
```
>
> Then build the list with `[make_is_over(n) for n in [10, 20, 30]]`.

#### Boundary: reading is automatic, rebinding is not

To assign a new object to a captured name, declare it `nonlocal`, meaning "this name belongs to the enclosing function".

```python
import collections.abc

def make_counter() -> collections.abc.Callable[[], int]:
    count = 0

    def tick() -> int:
        nonlocal count
        count += 1
        return count

    return tick

tick = make_counter()
assert tick() == 1
assert tick() == 2
```

Delete the `nonlocal` line and the first call raises `UnboundLocalError`. An assignment anywhere in a function makes that name local, so `count += 1` tries to read a local that has no value yet. Changing a captured list with `.append(...)` needs no `nonlocal`, because the name is not rebound.

---

### Contrasting Cases

**Case 1: a decorator with no wrapper.** It records the name and returns the original unchanged.

```python
import collections.abc

names: list[str] = []

def register(
    func: collections.abc.Callable[[], None],
) -> collections.abc.Callable[[], None]:
    names.append(func.__name__)
    return func

@register
def load() -> None:
    print("loading")

assert names == ["load"]
```

**Case 2: a broken decorator.** It forgets to return anything.

```python
def broken(func):
    def wrapper():
        func()
    # missing: return wrapper

@broken
def save() -> None:
    print("saved")

save()  # TypeError: 'NoneType' object is not callable
```

`save = broken(save)` bound `save` to `None`.

**Side by side:**

| Code | Decorator? | What the name refers to afterward | What you observe |
| --- | --- | --- | --- |
| `@timed` | Yes, wrapping | The wrapper | Extra behavior on every call |
| `@register` | Yes, not wrapping | The original | One action at definition time |
| `@broken` | Intended, but faulty | `None` | `TypeError` on call |
| `sorted(words, key=len)` | **No** | `len` is unchanged | A function is passed, and no name is replaced |

**The `wraps` boundary**, using `mean` from the worked example:

| Inside `timed` | `mean.__name__` | `mean.__doc__` |
| --- | --- | --- |
| Without `@functools.wraps(func)` | `'wrapper'` | `None` |
| With it | `'mean'` | `'Return the sum divided by the count.'` |

Without `wraps`, the calculation still works, but the function misreports its identity to anyone debugging it.

---

### Exit Check (Unassisted Production)

Close the sections above. Write your answer before opening each key. For the coding tasks, start from a blank file, run it with `python`, then check it with `mypy`.

> [!question] 1. Mechanism recall  
> Rewrite this without `@`. Then say when each of these runs: the body of `timed`, the body of `wrapper`, the body of `area`.
>
> 
>
```python
@timed
def area(w: float, h: float) -> float:
    return w * h
```

> [!check]- Answer & Why
>
> 
>
```python
def area(w: float, h: float) -> float:
    return w * h


area = timed(area)
```
>
> - `timed` runs once, at definition time, because the assignment calls it.
> - `wrapper` runs on every `area(...)` call, because the name now refers to it.
> - The original `area` body runs only when `wrapper` reaches `func(*args, **kwargs)`.

> [!question] 2. Discrimination: debug from the shapes  
> `log_shape` is applied to the function below. Calling it on `[[1, 2, 3], [4, 5, 6]]` prints `in: (2, 3)` and `out: (2, 3)`, but you wanted a transpose. Find the bug and fix it. Would a `(2, 2)` test input have exposed it through the shape log?
>
> 
>
```python
@log_shape
def flip(grid: list[list[int]]) -> list[list[int]]:
    return [[row[c] for c in range(len(grid[0]))] for row in grid]
```

> [!check]- Answer & Why  
> The two loops are in the wrong places. The **outer** comprehension decides the number of output rows. Here it loops over the input rows, so it builds 2 rows and copies the grid.
>
> 
>
```python
return [[row[c] for row in grid] for c in range(len(grid[0]))]
```
>
> A `(2, 2)` input would **not** expose it, since both shapes would read `(2, 2)`. Test shape logic with non-square inputs.

> [!question] 3. Production: timing that survives errors  
> Write `timing_safe.py` from scratch. Its `timed` decorator must:
>
> - work with positional and keyword arguments,
> - preserve name and docstring,
> - print the time **even if the function raises**,
> - let the exception still reach the caller.
>
> Apply it to `safe_divide(a: float, b: float) -> float` and check all four requirements.

> [!check]- Answer & Why
>
> 
>
```python
import collections.abc
import functools
import time


def timed(
    func: collections.abc.Callable[..., float],
) -> collections.abc.Callable[..., float]:
    @functools.wraps(func)
    def wrapper(*args: object, **kwargs: object) -> float:
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{func.__name__} took {elapsed:.6f} s")

    return wrapper


@timed
def safe_divide(a: float, b: float) -> float:
    """Divide a by b."""
    return a / b


assert safe_divide(6.0, b=3.0) == 2.0
assert safe_divide.__name__ == "safe_divide"
assert safe_divide.__doc__ == "Divide a by b."

try:
    safe_divide(1.0, 0.0)
except ZeroDivisionError:
    print("error still reached the caller")
else:
    raise AssertionError("expected ZeroDivisionError")
```
>
> `finally` runs whether the call returns or raises. There is no `except` inside the wrapper, so the error is not swallowed.

> [!question] 4. Novel transfer: guard the shape  
> Write `shape_guard.py` from scratch. A decorator `require_rectangular` must raise `ValueError`, *before* calling the original, if a grid has no rows or has rows of different lengths. Apply it to `column_sums(grid: list[list[int]]) -> list[int]`. Include `assert` checks for valid input and `try` checks for both invalid cases.

> [!check]- Answer & Why
>
> 
>
```python
import collections.abc
import functools


def require_rectangular(
    func: collections.abc.Callable[[list[list[int]]], list[int]],
) -> collections.abc.Callable[[list[list[int]]], list[int]]:
    @functools.wraps(func)
    def wrapper(grid: list[list[int]]) -> list[int]:
        if not grid:
            raise ValueError("grid has no rows")
        widths = {len(row) for row in grid}
        if len(widths) != 1:
            raise ValueError(f"row lengths differ: {sorted(widths)}")
        return func(grid)

    return wrapper


@require_rectangular
def column_sums(grid: list[list[int]]) -> list[int]:
    """Return one sum per column."""
    return [sum(row[c] for row in grid) for c in range(len(grid[0]))]


assert column_sums([[1, 2], [3, 4]]) == [4, 6]
assert column_sums([[5, 6, 7]]) == [5, 6, 7]

bad_grids: list[list[list[int]]] = [[], [[1, 2], [3]]]
for bad in bad_grids:
    try:
        column_sums(bad)
    except ValueError as error:
        print("rejected:", error)
    else:
        raise AssertionError(f"accepted {bad}")
```
>
> The set of row lengths has exactly one member only when every row has the same width. Validating in the wrapper keeps `column_sums` focused on arithmetic, and the same guard can protect other grid functions with this signature.

> [!question] 5. Spiral link: local names  
> You learned that local names belong to a call frame. After `add_small = make_adder(5.0)` returns, why can `add_small` still use `fee`, while `print(fee)` at the top level raises `NameError`?

> [!check]- Answer & Why  
> `fee` is kept in a cell that the returned function refers to, so it outlives the call that created it. Surviving is not the same as being visible: the name `fee` was never created at the top level. Only code inside the closure has the link.

---

### Retention Anchors

**Primitives**

- **Closure:** a function plus live links to the enclosing names it uses.
- **Wrapper:** a function that calls a captured function and adds behavior.
- **Decorator:** `@deco` over `def f` means `f = deco(f)`.

**Causal edges**

- Inner function uses an outer name → the name is kept in a cell → it survives the outer call.
- `def` runs → the decorator runs immediately → the name is rebound.
- Name rebound to a wrapper → name and docstring are hidden → `functools.wraps` restores them.
- Assignment to a name inside a function → the name is local → use `nonlocal` to rebind a captured one.

**Refuted misconceptions**

- ~~Decorator code waits for the first call.~~ The decorator runs at definition time, and the wrapper body runs at call time.
- ~~A closure stores a snapshot.~~ It reads the cell's current value when called.

**Write-from-memory skeleton:** outer takes `func` → `@functools.wraps(func)` → inner takes `*args, **kwargs` → call and return the result → return the inner function.
