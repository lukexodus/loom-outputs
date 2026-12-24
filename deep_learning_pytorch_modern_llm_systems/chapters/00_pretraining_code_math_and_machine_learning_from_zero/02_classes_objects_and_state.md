## Classes, Objects, and State

### Advance Organizer

**Goal.** By the end, you can write, from a blank file, an object that stores its own numbers and can be called like a function. You can also predict which values survive from one call to the next.

**What you already have (from ch00.it01).** You can write a function that takes arguments, returns a value, and is checked with `assert` lines.

**When this procedure applies.** Use it when something must be **remembered between calls**, such as a setting chosen once, a running total, or a count. If nothing needs remembering, a plain function is enough.

**Why it matters later.** In machine learning, a model keeps stored numbers and uses them each time it receives an input. PyTorch, the library used later in this course, builds its models from objects like the ones you will write here.

> [!question] Entry Prediction  
> Write down what each program prints before opening the answer.
>
> A **list** is an ordered collection such as `[1, 2]`, and `.append(3)` adds `3` to its end.
>
> 
>
```python
# Program A
def count_press():
    total = 0
    total = total + 1
    return total

print(count_press())
print(count_press())
```
>
> 
>
```python
# Program B
a = [1, 2]
b = a
b.append(3)
print(a)
```

> [!check]- Answer & Why  
> **Program A prints `1`, then `1`.** `total` is created inside the function, so every call starts a fresh one. It is discarded when the call ends.
>
> **Program B prints `[1, 2, 3]`.** `b = a` does not copy the list. It gives the same list a second name, so a change made through `b` is visible through `a`.
>
> Program A shows that ordinary function variables forget. Program B shows that two names can share one remembered thing.

### Conceptual Why + Worked Example

#### Four words first

| Word | Plain meaning |
| --- | --- |
| **object** | One thing in the computer's memory that can hold values and have actions |
| **class** | The written description used to build objects of one kind |
| **instance** | One particular object built from a class |
| **state** | The values an object is holding right now |

Think of a class as a blank form and each instance as one filled-in copy. All copies have the same fields, but each has its own entries.

#### The worked example

We want a "multiply by my stored number" machine that also counts how often it was used. In machine learning, a stored multiplying number like this is called a **weight**.

```python
class Scaler:                          # describes a kind of object
    def __init__(self, weight):        # runs once, when an object is built
        self.weight = weight           # keep the setting on this object
        self.calls = 0                 # start this object's own counter

    def __call__(self, x):             # runs each time the object is called
        self.calls = self.calls + 1    # change the stored counter
        result = self.weight * x       # temporary value for this call only
        return result

double = Scaler(2)                     # build one instance
triple = Scaler(3)                     # build a second, separate instance

assert double(5) == 10
assert triple(5) == 15
assert double(7) == 14
assert double.calls == 2
assert triple.calls == 1
assert double.weight == 2
print("all checks passed")
```

#### Why each piece is there

A function written inside a class is called a **method**. A value stored on an object, written `object.name`, is called an **attribute**.

- **`__init__`** fills in a new object. When you write `Scaler(2)`, Python makes an empty object and runs `__init__` on it.
- **`self`** means "the particular object being worked on". One copy of the method code serves every instance, so the code needs a way to say *whose* weight to use.
- **`__call__`** makes an object usable with parentheses. `double(5)` runs this method.
- **Double underscores** mark special names that Python itself looks for. Spell them exactly.

#### Who passes `self`?

Python does. These two lines do the same work:

```python
double(5)                   # what you write
Scaler.__call__(double, 5)  # what Python does for you
```

The object before the parentheses becomes `self`, and your `5` becomes `x`.

**Misconception to drop: "the caller must pass `self`."** If you write `double(double, 5)`, the method receives three values: the automatic `double`, your `double`, and `5`. It has room for two, so Python raises `TypeError: Scaler.__call__() takes 2 positional arguments but 3 were given`.

#### Trace: what survives?

| Line run | `double.calls` | `triple.calls` | Returned |
| --- | --- | --- | --- |
| `double = Scaler(2)` | 0 | not built yet | nothing to check |
| `triple = Scaler(3)` | 0 | 0 | nothing to check |
| `double(5)` | 1 | 0 | 10 |
| `triple(5)` | 1 | 1 | 15 |
| `double(7)` | 2 | 1 | 14 |

The names `x` and `result` exist only during one call. `self.weight` and `self.calls` stay with the object for as long as the object exists.

```mermaid
flowchart TD
    K["class Scaler<br/>shared method code: __init__, __call__"]
    K -->|"Scaler(2)"| D["instance double<br/>weight = 2<br/>calls = 2"]
    K -->|"Scaler(3)"| T["instance triple<br/>weight = 3<br/>calls = 1"]
```

The class holds the shared instructions. Each instance holds its own state.

#### `b = a` gives a second name, not a copy

```python
a = Scaler(2)
b = a              # second name for the SAME object
c = Scaler(2)      # NEW object that starts with equal values

a(5)
b(5)

assert a.calls == 2
assert b.calls == 2
assert c.calls == 0
assert a is b      # "is" asks: the very same object?
assert a is not c
```

```mermaid
flowchart LR
    a(["name a"]) --> one["first object<br/>weight = 2<br/>calls = 2"]
    b(["name b"]) --> one
    c(["name c"]) --> two["second object<br/>weight = 2<br/>calls = 0"]
```

Count the **building steps**, not the names. `Scaler(...)` appears twice, so there are two objects.

One distinction helps with prediction. `b.calls = 99` changes the shared object, so `a.calls` is also 99. `b = Scaler(9)` only moves the name `b` to a new object and leaves `a` alone.

#### Interface versus implementation

The **interface** is what users of an object can rely on. The **implementation** is how the inside does the job.

For `Scaler`, the interface is: build it with a weight, call it with a number, get weight times number back, and read `.calls`. Here is a different implementation that multiplies by repeated adding:

```python
class LoopScaler:
    def __init__(self, weight):
        self.weight = weight
        self.calls = 0

    def __call__(self, x):
        self.calls = self.calls + 1
        result = 0
        for _ in range(self.weight):   # repeat "weight" times
            result = result + x
        return result

for kind in [Scaler, LoopScaler]:      # run the same test on both classes
    machine = kind(4)
    assert machine(6) == 24
    assert machine.calls == 1
```

For weights that are zero or positive whole numbers, a user cannot tell these apart by their results or counts. With weight `-2`, `Scaler` returns `-12` for an input of `6`, but `LoopScaler` returns `0` because its loop runs no times.

So an interface promise must state **which inputs it covers**. A passing test shows agreement only on the cases tested.

### Faded Example

The worked example stored a setting and a counter. Now the stored value feeds into the answer.

> [!question] Fill the four blanks  
> `RunningTotal` starts at a chosen number. Each call adds `amount` to the stored total and returns the new total. Replace every `____`.
>
> 
>
```python
class RunningTotal:
    def __init__(self, start):
        ____                        # Blank 1: remember start as "total"

    def __call__(____, amount):     # Blank 2
        ____                        # Blank 3: grow the stored total
        return ____                 # Blank 4

bank = RunningTotal(100)
assert bank(20) == 120
assert bank(20) == 140
other = RunningTotal(0)
assert other(5) == 5
assert bank.total == 140
```
>
> Also explain why `bank(20)` gives two different answers.

> [!check]- Answer & Why
>
> 
>
```python
class RunningTotal:
    def __init__(self, start):
        self.total = start

    def __call__(self, amount):
        self.total = self.total + amount
        return self.total
```
>
> 1. `self.total = start` stores the value on the object. Writing `total = start` would create a temporary name that disappears when `__init__` ends.
> 2. `self` must be the first parameter so the method can receive the object.
> 3. The right side reads the old total and adds to it. The left side stores the new total back on the object.
> 4. `self.total` is the remembered value.
>
> The two calls have the same argument but start from different state: 100 the first time and 120 the second.

### Boundary Conditions & Failure Modes

#### Identical calls can give different results

"Same input, same output" holds for `Scaler`'s returned value as long as its weight is unchanged. It does not hold for `RunningTotal`, whose answer depends on earlier calls.

This affects testing. Each `assert bank(20) == ...` line **performs a call**, so reordering or repeating lines changes later results. In a notebook, running a cell of calls again keeps adding to the same object. Build a fresh object when a test needs a known starting state.

#### Storing a list does not copy it

```python
class Basket:
    def __init__(self, items):
        self.items = items          # keeps the caller's own list

fruit = ["apple"]
basket = Basket(fruit)
fruit.append("pear")
assert basket.items == ["apple", "pear"]
```

If the object needs its own list, write `self.items = list(items)`. This builds a new outer list. It does not separately copy any lists nested inside it.

#### Common errors

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `AttributeError: ... no attribute 'weight'` | Wrote `weight = weight` in `__init__` | `self.weight = weight` |
| `NameError: name 'weight' is not defined` | Read `weight` in a method without `self.` | `self.weight` |
| `TypeError: ... object is not callable` | No `__call__` method, or its name is misspelled | Define `__call__` |
| All instances share one list | Wrote `items = []` directly under the `class` line | Write `self.items = []` inside `__init__` |
| An edit to the class seems ignored in a notebook | The object was built from the old class | Run the class cell, then rebuild the object |

### Exit Check (Unassisted Problem & Transfer)

Close the examples above and use a blank file.

> [!question] Problem 1: Build from scratch  
> Write a class `Budget`.
>
> - `Budget(limit)` sets a spending limit, with nothing spent yet.
> - Calling it with a `cost` of zero or more returns `True` and records the cost if total spending would stay at or below the limit.
> - Otherwise it returns `False` and records nothing.
> - The amount spent so far is readable as `.spent`.
>
> Your class must pass:
>
> 
>
```python
food = Budget(50)
travel = Budget(50)
assert food(30) == True
assert food(30) == False
assert food.spent == 30
assert food(20) == True
assert food.spent == 50
assert travel.spent == 0
```

> [!check]- Answer & Why
>
> 
>
```python
class Budget:
    def __init__(self, limit):
        self.limit = limit
        self.spent = 0

    def __call__(self, cost):
        if self.spent + cost > self.limit:
            return False
        self.spent = self.spent + cost
        return True
```
>
> - `limit` and `spent` must persist, so both live on `self`.
> - The check happens **before** the change, so a refused cost leaves no trace.
> - `>` rather than `>=` allows spending exactly up to the limit.
> - `food(30)` answers differently the second time because `spent` changed. `travel` is unaffected because it is a separate instance.

> [!question] Problem 2: Transfer to shared state  
> `len(...)` gives the number of items in a list. Predict all four printed values **without running the code**.
>
> 
>
```python
class Recorder:
    def __init__(self, log):
        self.log = log

    def __call__(self, message):
        self.log.append(message)
        return len(self.log)

shared = []
first = Recorder(shared)
second = Recorder(shared)
third = first

print(first("a"))
print(second("b"))
print(third("c"))
print(len(shared))
```
>
> Then predict the four values if `self.log = log` becomes `self.log = list(log)`.

> [!check]- Answer & Why  
> **Original: `1`, `2`, `3`, `3`.** There are two `Recorder` objects, because `third` is another name for `first`. Both objects hold the **same list**, so every message lands in it. Separate instances do not guarantee separate state.
>
> **With `list(log)`: `1`, `1`, `2`, `0`.** Each `Recorder` now gets its own new list. `third` still names the same object as `first`, so its message goes into the first object's list. Nothing is added to `shared`.

> [!question] Problem 3: Transfer to a replacement  
> A colleague rewrites `Budget` to store `self.remaining` instead of `self.spent`. Every call returns the same `True` or `False` as before. Can it replace the original with no other changes?

> [!check]- Answer & Why  
> **No.** The specification promised that `.spent` is readable, so `.spent` is part of the interface. Code such as `food.spent` would now raise `AttributeError`.
>
> The colleague may store `remaining` inside, but must still keep `.spent` correct, for example by updating both values on each accepted cost. The implementation may change as long as the promised behavior does not.

### Retention Anchors

**Decision triggers**

- "This must be remembered for next time" means store it as `self.name`.
- "I need several independent ones" means build several instances.
- "I want to write `thing(x)`" means define `__call__`.
- "I am replacing the inside" means rerun the same interface tests.

**Blank-file recipe**

1. List what must be remembered.
2. Store those values on `self` in `__init__`.
3. Put the work done on each call in `__call__`, with `self` first.
4. Test with `assert`, including two instances and repeated calls.

**Invariants** (rules that stay true)

- `b = a` never copies a list or an object. It adds a name.
- You do not pass `self` when calling `thing(x)`. Python passes it.
- A method's ordinary local names end with the call. Attributes stay with their object.

**Error trap.** Before predicting a result, ask two questions: **Which object is this?** and **What is it holding right now?**
