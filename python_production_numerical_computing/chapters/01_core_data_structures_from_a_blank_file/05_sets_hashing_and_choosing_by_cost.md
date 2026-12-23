## Sets, Hashing, and Choosing by Cost

### Advance Organizer

A **container** is a value that holds other values. You already know three: lists, tuples and dictionaries. This unit adds the **set** and answers one question: *given a task, which container should hold the data?*

| Question your program asks | Container to consider |
| --- | --- |
| What came 1st, 2nd, 3rd? Repeats matter. | list |
| What are the fixed parts of this one record? | tuple |
| What value belongs to this key? | dict |
| **Have I seen this? What are the distinct items?** | **set (new)** |

Two refreshers:

- **Dictionaries:** a dict maps each key to a value, and `key in d` asks whether a key exists.
- **Counting steps:** count basic operations as the input size $n$ grows. With linear growth, doubling $n$ doubles the work. With quadratic growth, doubling $n$ roughly quadruples it.

By the end you should be able to choose a container, write the code from a blank file, and defend the choice with a step count and a timing.

> [!question] Entry Prediction  
> Write your answers down before reading on.
>
> 
>
```python
s = set()      # an empty set
s.add(5)       # put a value in
s.add(10)
s.add(3)
s.add(5)
print(len(s))
print(s)
```
>
> 1. What number is printed first?
> 2. In what order will the values appear?
> 3. A list and a set each hold the numbers 0 to 999,999. You ask whether `-5` is in each. About how many values does Python check in each one?

> [!check]- Answer & Why
>
> 1. `3`. A set keeps only one copy of equal values, so the second `add(5)` changes nothing.
> 2. In standard Python you will see `{10, 3, 5}`. That is neither the order you added them (5, 10, 3) nor sorted order (3, 5, 10). The next section shows where it comes from.
> 3. The list checks all 1,000,000 values. The set typically checks about one place. The reason is called **hashing**.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a coat check with 8 hooks

Imagine a coat check. In a **pile**, finding a coat means checking coats one at a time. With **numbered hooks**, you can use a rule: *ticket number `% 8` gives the hook*. For ticket 10, `10 % 8` is `2`, so you walk straight to hook 2.

A list is like the pile when you search it by value. A set is like the hooks.

#### Representational: the slot table

A set keeps a table of numbered **slots** (places that can each hold one value). To choose a slot, Python first calls `hash(value)`, which turns a value into an integer. For small non-negative integers, standard Python's hash is the number itself, so `hash(10)` is `10`.

Start with 8 slots and add 5, 10, 3:

| Value | `hash(value) % 8` | Goes to |
| --- | --- | --- |
| 5 | 5 | slot 5 |
| 10 | 2 | slot 2 |
| 3 | 3 | slot 3 |

| Slot | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Holds |  |  | 10 | 3 |  | 5 |  |  |

Printing walks the slots from left to right, which gives `{10, 3, 5}`.

Now add 13. `13 % 8` is `5`, but slot 5 already holds 5. This is a **collision**: two different values want the same slot. In our simplified model, you try the next slot (wrapping from 7 back to 0), so 13 goes to slot 6.

| Slot | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Holds |  |  | 10 | 3 |  | 5 | 13 |  |

Real Python picks the next slot with a more scrambled rule, but the idea and the cost lesson are the same.

```mermaid
flowchart TD
    A["Question: is x in the set?"] --> B["Compute hash of x"]
    B --> C["Start slot = hash % number of slots"]
    C --> D{"Is this slot empty?"}
    D -- "yes" --> E["Answer False"]
    D -- "no" --> F{"Does the stored value equal x?"}
    F -- "yes" --> G["Answer True"]
    F -- "no" --> H["Move to another slot"]
    H --> D
```

> [!question] Trace it yourself  
> Using the table that includes 13, how many slots are examined for `10 in s`, `4 in s`, `13 in s` and `21 in s`? What does each return?

> [!check]- Answer & Why
>
| Test | Slots examined | Result |
| --- | --- | --- |
| `10 in s` | slot 2 (match): 1 slot | `True` |
| `4 in s` | slot 4 (empty): 1 slot | `False` |
| `13 in s` | slot 5 (holds 5), slot 6 (match): 2 slots | `True` |
| `21 in s` | slot 5, slot 6, slot 7 (empty): 3 slots | `False` |
>
> An empty slot proves absence: if 21 had been added, it would have been placed no later than that first empty slot.

#### Abstract: the rule

1. Equal values have equal hashes, so they start at the same slot.
2. Adding a value follows that path and finds any equal value already there. **This is why sets hold no duplicates.**
3. Looking up a value follows the same path, so it never needs to visit unrelated values.

A dict uses the same idea for its keys, which is why `key in d` is also fast.

---

### First-Principles Mechanism & Misconceptions

#### Why lookup cost stays flat

Python gives the table more slots before it gets too full, and moves the values to their new positions. With plenty of empty slots, collision chains stay short. So a set lookup takes **about the same number of steps on average** whether the set holds 10 values or 10 million. This is called **constant** cost.

"On average" is a real limit. If many values collide, a lookup can degrade toward checking all of them. With ordinary data this is rare.

#### Why a list cannot go into a set

A value that can be used this way is called **hashable**. Lists are mutable (they can change). If a stored list changed, its hash would need to change too, and it would be sitting in the wrong slot. Python prevents this:

```python
s = set()
s.add((2, 3))   # works: a tuple of integers cannot change
s.add([2, 3])   # TypeError: ... unhashable type: 'list'
```

A tuple is hashable only if everything inside it is hashable. `(1, [2])` is not.

#### The set operations you need

```python
mon = {"ana", "ben", "cy"}
tue = {"ben", "dee"}

mon | tue          # union: in either one -> ana, ben, cy, dee
mon & tue          # intersection: in both -> ben
mon - tue          # difference: in mon, not in tue -> ana, cy
"ana" in mon       # True
"ana" not in tue   # True
mon.add("eve")     # changes mon
mon.discard("zed") # removes if present; no error if absent
mon.remove("ana")  # removes; raises KeyError if absent
set([4, 4, 9])     # builds a set from a list -> two values: 4 and 9
```

Syntax traps to memorise:

- `set()` is an empty set. `{}` is an empty **dict**.
- `{"cat"}` holds one word. `set("cat")` holds the letters `c`, `a`, `t`.
- Sets have no positions, so `s[0]` is an error.

#### Misconception 1: "Sets remember insertion order"

> [!question] Predict  
> Save this as `order_check.py` and run it three times. Will the output be identical each time?
>
> 
>
```python
names = set()
names.add("maya")
names.add("liam")
names.add("noor")
names.add("ivan")
print(names)
print(hash("maya"))
```

> [!check]- Answer & Why  
> **Refute:** by default, the hash number changes from run to run, and the printed order of the names can change with it. Some runs may happen to match.
>
> **Why:** standard Python mixes a fresh random number into string hashing each time it starts, as a security measure. Different hashes mean different slots, and printing follows the slots.
>
> **Repair:** a set answers *whether* a value is present, never *when* it arrived. If order matters, store it in a list. A dict does keep the order in which keys were inserted, but a set makes no such promise.

#### Misconception 2: "`in` costs the same for a list and a set"

The syntax is identical, but the work is not. A list compares values one by one from the front. A set uses the hash to jump to a slot.

> [!question] Predict  
> In the module below, how many times faster will the set be: about 2 times, about 100 times, or thousands of times or more?
>
> 
>
```python
# lookup_cost.py
import time

n = 1000000
data_list = []
data_set = set()
for i in range(n):
    data_list.append(i)
    data_set.add(i)

target = -5          # absent: the worst case for the list

start = time.perf_counter()
for k in range(100):
    found = target in data_list
list_seconds = time.perf_counter() - start

start = time.perf_counter()
for k in range(100):
    found = target in data_set
set_seconds = time.perf_counter() - start

assert (target in data_list) == (target in data_set)
print("list:", list_seconds)
print("set: ", set_seconds)
```

> [!check]- Answer & Why  
> **Refute:** expect thousands of times or more. [Inference] On a typical laptop the list loop takes roughly a few tenths of a second to a few seconds, and the set loop takes millionths of a second. These are estimates, so run it and record your own numbers. Very small times may print like `4e-06`, which means 0.000004.
>
> **Why:** the list performs about $100 \times 1{,}000{,}000$ comparisons. The set performs about 100 short lookups.
>
> **Repair:** judge the cost of `in` by the type of container on its right.

#### Boundary: when a list is fine

Building a set from $n$ items costs about $n$ steps. For $q$ lookups, in the worst case:

- Scanning a list costs about $q \times n$.
- Building a set and then searching it costs about $n + q$.

| $n$ items | $q$ lookups | List steps | Set steps | Sensible choice |
| --- | --- | --- | --- | --- |
| 1,000 | 1 | 1,000 | 1,001 | list: building a set gains nothing |
| 3 | 2 | 6 | 5 | list: the difference is too small to matter |
| 1,000 | 1,000 | 1,000,000 | 2,000 | set |

Step counts are a model, not a stopwatch. One "set step" includes hashing, so it can cost more than one list comparison.

A set also uses **exact** equality. `0.1 + 0.2 in {0.3}` is `False` because of floating-point approximation. Do not use a set for "close enough" matching.

---

### Contrasting Cases

| Task | Choose | Deciding feature | What goes wrong otherwise |
| --- | --- | --- | --- |
| Songs played, in order, with replays | list | order and repeats | a set loses both |
| Which students attended at least once | set | distinctness | a list collects repeats |
| How many times each student attended | dict | a count per name | a set cannot count |
| One map point: latitude and longitude | tuple | fixed two-part record | a list allows accidental change |

**Non-example: a set where repeats carry meaning.**

```python
scores = [90, 90, 60]
print(sum(scores) / len(scores))    # 80.0, correct mean

distinct = set(scores)
print(sum(distinct) / len(distinct))  # 75.0, wrong: one 90 vanished
```

The code runs without any error, so only your reasoning about the task catches it.

```mermaid
flowchart TD
    A["What must the program do with the data?"] --> B{"Look up a value by key?"}
    B -- "yes" --> C["dict"]
    B -- "no" --> D{"Fixed record with a few parts?"}
    D -- "yes" --> E["tuple"]
    D -- "no" --> F{"Need order, repeats, or positions?"}
    F -- "yes" --> G["list"]
    F -- "no" --> H{"Many membership tests or distinct items?"}
    H -- "yes" --> I["set"]
    H -- "no" --> G
```

One program may need two containers, as the next example shows.

---

### Worked Example, Then Faded Practice

#### Worked: unique badges in first-seen order

**Spec:** given badge IDs in scan order, return a new list containing each ID once, in the order first seen. There may be 100,000 scans.

**Step 1: choose, with reasons.**

- The output needs order, so `result` is a **list**.
- The repeated question "seen before?" calls for a **set** named `seen`.

**Step 2: trace `[7, 3, 7, 9, 3]`.**

| badge | already in `seen`? | `seen` contains | `result` |
| --- | --- | --- | --- |
| 7 | no | 7 | `[7]` |
| 3 | no | 7, 3 | `[7, 3]` |
| 7 | yes | 7, 3 | `[7, 3]` |
| 9 | no | 7, 3, 9 | `[7, 3, 9]` |
| 3 | yes | 7, 3, 9 | `[7, 3, 9]` |

**Step 3: write the module, with a list-only version to compare.**

```python
# unique_badges.py
import time

def unique_in_order(badges):
    seen = set()
    result = []
    for badge in badges:
        if badge not in seen:
            seen.add(badge)
            result.append(badge)
    return result

def unique_in_order_slow(badges):
    result = []
    for badge in badges:
        if badge not in result:      # scans a growing list
            result.append(badge)
    return result

assert unique_in_order([7, 3, 7, 9, 3]) == [7, 3, 9]
assert unique_in_order([]) == []
assert unique_in_order([4, 4, 4]) == [4]

badges = []
for i in range(10000):
    badges.append(i)

start = time.perf_counter()
fast = unique_in_order(badges)
fast_seconds = time.perf_counter() - start

start = time.perf_counter()
slow = unique_in_order_slow(badges)
slow_seconds = time.perf_counter() - start

assert fast == slow
print("set version: ", fast_seconds)
print("list version:", slow_seconds)
```

**Step 4: justify by counting.** When every badge is different, the slow version checks $0 + 1 + 2 + \dots + (n-1) = n(n-1)/2$ values, which is **quadratic**. The set version does about $n$ lookups, which is **linear**. For $n = 100{,}000$, that is 4,999,950,000 comparisons against about 100,000 lookups.

**Step 5: run it** and check that your timings point the same way as your counts.

#### Faded 1: first repeat

> [!question] Fill the three blanks  
> Return the first badge that shows up a second time. Return `-1` if none does (all real IDs are positive).
>
> 
>
```python
def first_repeat(badges):
    seen = ______
    for badge in badges:
        if ______:
            return badge
        ______
    return -1


assert first_repeat([7, 3, 9, 3, 7]) == 3
assert first_repeat([1, 2]) == -1
assert first_repeat([]) == -1
```

> [!check]- Answer & Why  
> The blanks are `set()`, `badge in seen` and `seen.add(badge)`.
>
> - `set()` and not `{}`: `{}` makes a dict, and `.add` would fail with an `AttributeError`.
> - Check **before** adding. If you add first, every badge appears to be a repeat.
> - `return` leaves the function immediately, so no later badges are examined.
> - The answer for the first test is 3 because the second 3 arrives before the second 7.

#### Faded 2: shape debugging

A grid has shape `(3, 4)`: 3 rows and 4 columns. A robot records the cells it visits as `(row, column)` tuples. (This unit practises shapes with plain tuples, without array libraries.)

> [!question] Find the bug  
> Predict the printed output, then repair the code and add one `assert` that would have caught the problem.
>
> 
>
```python
n_rows = 3
n_cols = 4
path = [(0, 0), (0, 1), (0, 1), (2, 3)]

visited = set()
for cell in path:
    visited.add(cell)

unvisited = 0
for row in range(n_cols):
    for col in range(n_rows):
        if (row, col) not in visited:
            unvisited = unvisited + 1

print(len(visited), unvisited)
```

> [!check]- Answer & Why  
> It prints `3 10`. The two ranges are swapped, so the loops check a `(4, 3)` grid. They include a row 3 that does not exist and never reach column 3, so visited cell `(2, 3)` is missed.
>
> The repair:
>
> 
>
```python
for row in range(n_rows):
    for col in range(n_cols):
```
>
> Keep the loop body as it was. The output becomes `3 9`. Add:
>
> 
>
```python
assert len(visited) + unvisited == n_rows * n_cols
```
>
> The buggy result gives $3 + 10 = 13$, but the grid has 12 cells. Both grid shapes contain 12 cells, so counting the loop passes alone would not reveal the swap. This assert assumes every visited cell lies inside the grid.

---

### Exit Check (Unassisted Production)

Close the sections above. Use a blank page or a blank file.

> [!question] 1. Mechanism recall  
> In your own words: how does `x in s` avoid checking every value? Why can a tuple of integers go into a set when a list cannot?

> [!check]- Answer & Why  
> Python computes `hash(x)`, turns it into a starting slot, and follows the collision path until it finds an equal value or an empty slot. Unrelated slots are skipped, so the average cost does not grow with the set's size.
>
> A tuple of integers cannot change, so its hash stays valid. A list can change, which could leave it stored in a slot that no longer matches its contents. Python therefore refuses to hash lists.

> [!question] 2. Discrimination  
> Pick a container for each and name the deciding feature.
>
> - (a) Test 50,000 incoming usernames against 200,000 taken ones.
> - (b) Store daily temperatures to plot them in order.
> - (c) Find the price of a product from its code.
> - (d) Check whether a typed letter is one of `"y"`, `"n"`, `"q"`.

> [!check]- Answer & Why
>
> - (a) **Set:** many membership tests against a large collection. A list could need $50{,}000 \times 200{,}000 = 10{,}000{,}000{,}000$ comparisons.
> - (b) **List:** order matters, and equal temperatures must all survive.
> - (c) **Dict:** you need the value attached to a key, not just presence.
> - (d) **List, tuple or set are all fine:** three items make the speed difference unimportant. Choose what reads clearly.

> [!question] 3. Novel transfer: write from a blank file  
> Create `allowed_orders.py` containing:
>
> - A function `allowed_orders(orders, blocked)`. Both inputs are lists of integer customer IDs. It returns the orders whose ID is not blocked, keeping their order **and repeats**. It must not change either input.
> - At least three `assert` checks, including an empty case.
> - A timing with 10,000 orders and 5,000 blocked IDs, comparing your version with a list-only version.
> - A comment giving the worst-case step count of both versions.
>
> Run it with `python allowed_orders.py`.

> [!check]- Answer & Why
>
> 
>
```python
# allowed_orders.py
# Worst case: list version about orders * blocked = 50,000,000 comparisons.
# Set version about blocked + orders = 15,000 steps.
import time


def allowed_orders(orders, blocked):
    blocked_set = set(blocked)      # build once, outside the loop
    result = []
    for customer in orders:
        if customer not in blocked_set:
            result.append(customer)
    return result


def allowed_orders_slow(orders, blocked):
    result = []
    for customer in orders:
        if customer not in blocked:
            result.append(customer)
    return result


assert allowed_orders([1, 2, 1, 3], [2]) == [1, 1, 3]
assert allowed_orders([], [2]) == []
assert allowed_orders([5, 5], []) == [5, 5]
assert allowed_orders([4], [4]) == []

orders = []
for i in range(10000):
    orders.append(i)

blocked = []
for i in range(5000):
    blocked.append(-i - 1)          # negative: no order matches

start = time.perf_counter()
fast = allowed_orders(orders, blocked)
fast_seconds = time.perf_counter() - start

start = time.perf_counter()
slow = allowed_orders_slow(orders, blocked)
slow_seconds = time.perf_counter() - start

assert fast == slow
print("set version: ", fast_seconds)
print("list version:", slow_seconds)
```
>
> **Why this design:** only `blocked` becomes a set, because it is what you search. The result stays a list to keep order and repeats. Turning `orders` into a set would break both. Writing `set(blocked)` inside the loop would rebuild it 10,000 times and lose the benefit.

> [!question] 4. Spiral link: counting growth  
> Two lists each hold $n$ different IDs, with none in common. You count shared IDs by looping over the first list and testing `item in second`.
>
> - (a) How many comparisons are needed, and what happens when $n$ doubles?
> - (b) What changes if `second` is first converted to a set?

> [!check]- Answer & Why
>
> - (a) Each of the $n$ items scans all $n$ values, giving $n^2$ comparisons. Doubling $n$ gives $(2n)^2 = 4n^2$, four times the work. The nested loop is hidden inside `in`.
> - (b) Building the set costs about $n$, and the $n$ lookups cost about $n$ more, for about $2n$ in total. Doubling $n$ roughly doubles the work.

**Passing bar:** all four answered without looking back, and the module in question 3 runs with every assert passing. If syntax stopped you, rewrite that module from a blank file tomorrow.

---

### Retention Anchors

**Primitives**

- `set()` is empty; `{}` is a dict.
- `add`, `discard`, `remove`, `in`, `|`, `&`, `-`.
- A set holds distinct, hashable values and has no positions.
- List `in` is linear. Set and dict-key `in` are constant on average.

**Causal edges**

- Hash → starting slot → direct lookup → cost stays flat as the set grows.
- Equal values → same search path → duplicates detected.
- Mutable list → hash could not stay valid → not allowed in a set.
- Many lookups → a one-time set build pays for itself.

**Refuted misconceptions**

- ~~Sets remember insertion order.~~ Display order follows internal slots and must not be relied on.
- ~~`in` costs the same everywhere.~~ The container type decides the cost.

**One-line chooser:** order → list; fixed record → tuple; key to value → dict; "have I seen it?" → set.
