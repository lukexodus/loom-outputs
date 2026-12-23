## Dictionaries: Lookup, Counting, Grouping

### Advance Organizer

**Goal.** From a blank file, write code that looks things up by name, counts how often each thing appears, and collects related items together. You will also predict when Python stops with a `KeyError`.

**Prerequisite refresher.** A tuple such as `("Ana", 80)` is a fixed record, and `name, score = record` unpacks it into two names.

**Use this procedure when a task says:**

| The task says | What you build |
| --- | --- |
| "Find the price **of** this fruit" | A lookup from fruit to price |
| "**How many** of each word?" | A count per word |
| "Which scores belong to **each** student?" | A list of scores per student |

A **dictionary** (Python type `dict`) stores pairs. In each pair, the **key** is what you search by, and the **value** is what you get back.

> [!question] Entry Prediction  
> Write down every line this program prints, and where it goes wrong. Guessing is fine.
>
> 
>
```python
stock = {"mango": 5, "apple": 2}
print(stock["mango"])
for item in stock:
    print(item)
print(stock["kiwi"])
print("done")
```

> [!check]- Answer & Why
>
> 
>
```text
5
mango
apple
```
>
> Then a traceback ending in `KeyError: 'kiwi'`. `done` is never printed.
>
> - `stock["mango"]` uses a key to fetch its value.
> - A `for` loop over a dictionary visits the **keys**, so you see names rather than `5` and `2`.
> - `"kiwi"` is not a key. Python does not guess `0`. It raises a `KeyError`, and the program stops there.

### Conceptual Why + Worked Example

#### Step 1: Look up by name instead of position

With a list, you fetch an item by its position: `prices[1]`. You usually know the fruit's name, not its position. A dictionary lets the name itself do the fetching.

```mermaid
flowchart LR
    subgraph D["The dict named prices"]
        k1["key: mango"] --> v1["value: 35"]
        k2["key: apple"] --> v2["value: 20"]
    end
```

You write it with curly braces, using `key: value` pairs separated by commas. `{}` is an empty dictionary.

```python
prices = {"mango": 35, "apple": 20}

print(prices["mango"])     # 35  (read the value stored under "mango")
prices["banana"] = 8       # new key, so a pair is added at the end
prices["apple"] = 22       # existing key, so its value is replaced
print(len(prices))         # 3   (len counts the pairs)
print(prices)              # {'mango': 35, 'apple': 22, 'banana': 8}
```

Each key appears **once**. That is why writing to `"apple"` again replaces `20` instead of creating a second apple.

#### Step 2: Handle a key that might be missing

Reading a missing key with `[]` raises `KeyError`. You have two tools for avoiding that.

```python
prices = {"mango": 35, "apple": 22}

print("mango" in prices)       # True
print("kiwi" in prices)        # False
print(35 in prices)            # False: in searches keys, never values

print(prices.get("kiwi"))      # None  (Python's "nothing here" value)
print(prices.get("kiwi", 0))   # 0     (the fallback you supplied)
print(prices.get("mango", 0))  # 35    (key exists, so fallback is ignored)
print(prices)                  # {'mango': 35, 'apple': 22}
```

The last line shows that `get` only reads. It never adds `"kiwi"`.

| You write | Key is present | Key is missing |
| --- | --- | --- |
| `d[k]` | gives the value | **`KeyError`** |
| `d[k] = v` | replaces the value | adds the pair |
| `k in d` | `True` | `False` |
| `d.get(k)` | gives the value | `None` |
| `d.get(k, fallback)` | gives the value | the fallback |

**Which to choose:** use `d[k]` when a missing key would mean your program has a bug, because you want it to stop loudly. Use `get` when a missing key is normal and has a sensible stand-in.

#### Step 3: Loop over a dictionary

```python
prices = {"mango": 35, "apple": 22}

for fruit in prices:                  # keys
    print(fruit)

for price in prices.values():         # values
    print(price)

for fruit, price in prices.items():   # (key, value) tuples, unpacked
    print(f"{fruit}: {price}")
```

> [!question] Misconception check: "looping over a dict gives its values"  
> What happens here?
>
> 
>
```python
prices = {"mango": 35, "apple": 22}
total = 0
for price in prices:
    total = total + price
```

> [!check]- Answer & Why  
> It raises `TypeError: unsupported operand type(s) for +: 'int' and 'str'`. The name `price` is misleading: on the first pass it holds `"mango"`, because looping over a dictionary gives keys. Naming a variable does not change what the loop hands you.
>
> Fix it with `for price in prices.values():`.
>
> A worse case: if the keys were numbers, as in `{101: 35, 102: 22}`, the original loop would raise no error and report `203` instead of `57`.

#### Step 4: Count by key

**Why it works.** In the accumulator loops you traced earlier, one variable such as `total` remembered the progress. To count words, you need one running total **per word**, and you don't know the words in advance. A dictionary holds them all and creates each one when its word first appears.

Here is a complete **module** (a `.py` file of code). Save it as `tally.py` and run `python tally.py`.

```python
# tally.py
def count_words(text):
    counts = {}                    # nothing has been seen yet
    for word in text.split():      # for can walk a list: one word per pass
        if word in counts:         # seen before, so an old count exists
            counts[word] = counts[word] + 1
        else:                      # first sighting: there is nothing to add to
            counts[word] = 1
    return counts                  # outside the loop, after ALL words

assert count_words("tea rice tea egg tea") == {"tea": 3, "rice": 1, "egg": 1}
assert count_words("") == {}       # no words gives an empty dict
print(count_words("tea rice tea egg tea"))
```

Output: `{'tea': 3, 'rice': 1, 'egg': 1}`

| Pass | `word` | Already a key? | `counts` after the pass |
| --- | --- | --- | --- |
| 1 | `"tea"` | no | `{'tea': 1}` |
| 2 | `"rice"` | no | `{'tea': 1, 'rice': 1}` |
| 3 | `"tea"` | yes | `{'tea': 2, 'rice': 1}` |
| 4 | `"egg"` | no | `{'tea': 2, 'rice': 1, 'egg': 1}` |
| 5 | `"tea"` | yes | `{'tea': 3, 'rice': 1, 'egg': 1}` |

The four `if`/`else` lines can be written as one line:

```python
counts[word] = counts.get(word, 0) + 1
```

Python works out the right side first: take the old count, or `0` if there is none, then add `1`. Then it stores the result under `word`.

#### Step 5: Group by key

Grouping uses the same skeleton. The difference is that each value is a **list that collects items**, rather than a number.

```mermaid
flowchart TD
    A["Take the next item"] --> B["Work out its key"]
    B --> C{"Is the key in the dict?"}
    C -- "No" --> D["Start it: 0 to count, empty list to group"]
    C -- "Yes" --> E["Use the stored value"]
    D --> F["Update: add 1, or append"]
    E --> F
    F --> G{"More items?"}
    G -- "Yes" --> A
    G -- "No" --> H["Return the dict"]
```

```python
# grouping.py
def group_scores(records):
    groups = {}
    for name, score in records:      # unpack each (name, score) tuple
        if name not in groups:       # first record for this name
            groups[name] = []        # a new list belonging to this name only
        groups[name].append(score)   # runs for EVERY record, first one included
    return groups

def mean_per_group(groups):
    means = {}
    for name, scores in groups.items():
        total = 0                    # reset for each student
        for score in scores:
            total = total + score
        means[name] = total / len(scores)
    return means

records = [("Ana", 80), ("Ben", 70), ("Ana", 90), ("Ben", 75)]
groups = group_scores(records)
assert groups == {"Ana": [80, 90], "Ben": [70, 75]}
assert mean_per_group(groups) == {"Ana": 85.0, "Ben": 72.5}
print(groups)
```

Output: `{'Ana': [80, 90], 'Ben': [70, 75]}`

`groups[name]` **is** a list, so `.append` changes that list in place. Do not write `groups[name] = groups[name].append(score)`: `append` returns `None`, which would overwrite your list.

The `==` checks on means are safe here because `85.0` and `72.5` are stored exactly. In general, compare decimal results with a tolerance.

### Faded Example

> [!question] Fill the five blanks  
> Type this into `orders.py`, replace each `____`, and run it.
>
> 
>
```python
def items_by_customer(orders):
    result = ____                      # (1)
    for customer, item in orders:
        if ____:                       # (2)
            result[customer] = ____    # (3)
        ____                           # (4)
    return result


def order_counts(orders):
    counts = {}
    for customer, item in orders:
        counts[customer] = ____        # (5)
    return counts


orders = [("lee", "pen"), ("kim", "ink"), ("lee", "pad"), ("lee", "pen")]
assert items_by_customer(orders) == {"lee": ["pen", "pad", "pen"], "kim": ["ink"]}
assert order_counts(orders) == {"lee": 3, "kim": 1}
print("all checks passed")
```

> [!check]- Answer & Why
>
> 1. `{}` because no customer has been seen yet.
> 2. `customer not in result` because setup happens only on the first sighting.
> 3. `[]` because the value will collect items.
> 4. `result[customer].append(item)`, indented level with the `if`, **not inside it**. Inside, only each customer's first item would be kept.
> 5. `counts.get(customer, 0) + 1` because the fallback `0` covers the first order.
>
> `"pen"` appears twice for Lee. A list keeps every item you append, repeats included.

> [!question] Shape debugging: what type is each value?  
> Here the "shape" of a dictionary means the kind of thing on each side, such as text → number or text → list. Both programs below are meant to produce text → list of temperatures. For each one, say what happens and fix it.
>
> 
>
```python
readings = [("Cebu", 31), ("Davao", 29), ("Cebu", 33)]

# Program A
a = {}
for city, temp in readings:
    if city not in a:
        a[city] = temp
    a[city].append(temp)

# Program B (run it separately from A)
b = {}
for city, temp in readings:
    if city not in b:
        b[city] = [temp]
    b[city].append(temp)
```

> [!check]- Answer & Why  
> **A** stops on the first pass with `AttributeError: 'int' object has no attribute 'append'`. The line `a[city] = temp` made the shape text → number, and numbers cannot be appended to.
>
> **B** raises no error but gives `{'Cebu': [31, 31, 33], 'Davao': [29, 29]}`. The first temperature is stored during setup and then appended again.
>
> **One fix for both:** set up an empty list, then let the single `append` line add every item.
>
> 
>
```python
if city not in b:
    b[city] = []
b[city].append(temp)
```
>
> B is the more dangerous bug because only a check on the result, such as an `assert`, reveals it.

### Boundary Conditions & Failure Modes

#### Keys must be hashable

**Hashable** is Python's term for a value that is eligible to be a key. The next unit explains the machinery behind it.

| Value | Can be a key? |
| --- | --- |
| Text, whole numbers, decimals, `True`/`False` | Yes |
| A tuple containing only the above | Yes |
| A list | **No** |
| A dictionary | **No** |
| A tuple that contains a list | **No** |

```python
seat = {}
seat[(0, 2)] = "Ana"   # works: the key is a (row, column) tuple
seat[[0, 2]] = "Ben"   # TypeError: the key is a list
```

**Misconception refuted: "a list can be a key."** The error message contains `unhashable type: 'list'`, though the full wording differs between Python versions. A list can change in place, and a lookup label that changes after filing could not be found reliably. Use a tuple instead.

This limit applies only to **keys**. Values can be anything, including lists and other dictionaries.

#### Order is insertion order, not sorted order

A loop visits keys in the order they were **first added**.

```python
d = {}
d["pear"] = 1
d["apple"] = 2
d["pear"] = 3      # replaces the value; pear keeps its first place
print(d)           # {'pear': 3, 'apple': 2}

print({"a": 1, "b": 2} == {"b": 2, "a": 1})   # True
```

Because `==` ignores order, an `assert` comparing two dictionaries does **not** test their order.

#### Keys must match exactly

- `"Tea"`, `"tea"`, and `"tea "` are three different keys. Clean text before counting it, for example with `strip`.
- `"7"` (text) and `7` (number) are different keys.
- Decimal keys are fragile: `(0.1 + 0.2) in {0.3: "x"}` is `False`, because the computed number is very slightly different from `0.3`.

#### Two silent grouping traps

**Trap 1: appending to a fallback list.**

```python
groups = {}
groups.get("Ana", []).append(80)
print(groups)   # {}
```

`get` handed you a temporary list and never stored it, so the `80` is lost.

**Trap 2: one list shared by every key.**

```python
bucket = []
groups = {}
for name, score in [("Ana", 80), ("Ben", 70)]:
    if name not in groups:
        groups[name] = bucket    # the same list object every time
    groups[name].append(score)
print(groups)   # {'Ana': [80, 70], 'Ben': [80, 70]}
```

This is aliasing: two keys refer to one list. Writing `[]` inside the `if` creates a new list each time.

#### Do not add keys while looping over the same dictionary

Adding a new key to `d` inside `for k in d:` leads to `RuntimeError: dictionary changed size during iteration`. Put new pairs in a second dictionary.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Use a blank file and no copying.

> [!question] Part A: Predict the `KeyError`  
> What does each labelled line do?
>
> 
>
```python
d = {"a": 1}
d["b"] = 2               # line 1
print(d.get("c"))        # line 2
print(2 in d)            # line 3
d["a"] = d["a"] + 1      # line 4
d["c"] = d["c"] + 1      # line 5
```

> [!check]- Answer & Why
>
> 1. Adds `"b"`. Assigning to a new key never raises `KeyError`.
> 2. Prints `None`, because `get` tolerates a missing key.
> 3. Prints `False`. `2` is a value, and `in` searches keys.
> 4. Works. `"a"` exists, so its value becomes `2`.
> 5. Raises `KeyError: 'c'`. The **right side** reads `d["c"]` before anything has been stored there.

> [!question] Part B: Write `clinic.py` from a blank file  
> Input is a list of text lines in the form `name,ward`, possibly with extra spaces:
>
> 
>
```python
["Ana, ICU", "Ben,ER", " Cy , ICU ", "Dee,ER", "Eli,ICU"]
```
>
> Write three functions:
>
> - `names_by_ward(lines)` returns each ward with its list of names, in input order.
> - `count_by_ward(lines)` returns each ward with its number of patients.
> - `patients_in(counts, ward)` returns that ward's count, or `0` for a ward not listed.
>
> Add your own `assert` checks, including an empty input and a missing ward. Run the file.

> [!check]- Answer & Why
>
> 
>
```python
# clinic.py
def names_by_ward(lines):
    result = {}
    for line in lines:
        name, ward = line.split(",")
        name = name.strip()
        ward = ward.strip()          # otherwise " ICU" and "ICU" differ
        if ward not in result:
            result[ward] = []
        result[ward].append(name)
    return result


def count_by_ward(lines):
    counts = {}
    for line in lines:
        name, ward = line.split(",")
        ward = ward.strip()
        counts[ward] = counts.get(ward, 0) + 1
    return counts


def patients_in(counts, ward):
    return counts.get(ward, 0)       # a missing ward is normal here


lines = ["Ana, ICU", "Ben,ER", " Cy , ICU ", "Dee,ER", "Eli,ICU"]
assert names_by_ward(lines) == {"ICU": ["Ana", "Cy", "Eli"], "ER": ["Ben", "Dee"]}
assert count_by_ward(lines) == {"ICU": 3, "ER": 2}
assert patients_in(count_by_ward(lines), "X-ray") == 0
assert names_by_ward([]) == {}
assert count_by_ward([]) == {}
print("all checks passed")
```
>
> The **ward** is the key because the questions are asked per ward. The name is what gets collected.

> [!question] Part C (transfer): Count visits to grid cells  
> A grid has `n_cols` columns. You receive a list of row-major positions (`position = row * n_cols + col`). Write `visits_per_cell(positions, n_cols)` in `seats.py`. It returns how many times each `(row, column)` cell appears.
>
> For `positions = [0, 5, 5, 7]` and `n_cols = 4`, work out the expected result by hand first. Then say what `result[(2, 0)]` does.

> [!check]- Answer & Why
>
> 
>
```python
# seats.py
def visits_per_cell(positions, n_cols):
    counts = {}
    for position in positions:
        row = position // n_cols
        col = position % n_cols
        cell = (row, col)            # a tuple is allowed as a key
        counts[cell] = counts.get(cell, 0) + 1
    return counts


result = visits_per_cell([0, 5, 5, 7], 4)
assert result == {(0, 0): 1, (1, 1): 2, (1, 3): 1}
assert result.get((2, 0), 0) == 0
print("all checks passed")
```
>
> `result[(2, 0)]` raises `KeyError: (2, 0)`. The dictionary holds only cells that were visited, not every cell in the grid.
>
> This is the same counting loop as for words. Only the step "work out the key" changed. A list `[row, col]` would fail as a key.

**You pass this unit** when Parts B and C run without errors, written without looking back. If not, redo the Step 4 and Step 5 traces on paper and try again with a new blank file.

### Retention Anchors

**Decision triggers**

- "Per ward", "for each name", or "by city" tells you the key: ward, name, or city.
- "How many" means each value starts at `0`.
- "Which ones" means each value starts as `[]`.

**Two skeletons to write from memory**

```python
# count
counts = {}
for item in items:
    counts[item] = counts.get(item, 0) + 1

# group
groups = {}
for key, item in pairs:
    if key not in groups:
        groups[key] = []
    groups[key].append(item)
```

**Invariants** (statements that stay true, useful as checks)

- The counts add up to the number of items processed.
- The lengths of all the group lists add up to the number of records processed.

**Error traps**

| What you see | Likely cause |
| --- | --- |
| `KeyError: 'x'` | Read `d["x"]` before storing it |
| `unhashable type: 'list'` | Used a list as a key |
| `TypeError` mentioning `NoneType` and `int` | Counted with `get(k)` and no fallback `0` |
| `'int' object has no attribute 'append'` | Grouping started with a number, not `[]` |
| Grouped dictionary is empty | Appended to `get(k, [])` without storing it |
| Every group has the same items | All keys share one list |
| Only the first item was processed | `return` is indented inside the loop |

**Tomorrow:** open an empty file and write both skeletons again, each with one `assert`.
