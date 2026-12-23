## Pythonic Iteration and Sorting

### Advance Organizer

**Goal.** From a blank file, you will walk through lists without managing index numbers, pair up related lists, and sort two-field records in the order you want.

**Prerequisite refreshers**

- **Tuples and unpacking (ch01.it03):** `name, score = ("Mia", 88)` splits a two-item tuple into two names, by position.
- **Functions (ch00.it05):** a function receives values through its parameters and hands a result back with `return`.

**Words used here**

| Word | Meaning |
| --- | --- |
| iterate | visit the items one at a time |
| record | a small group of values about one thing, such as `("Mia", 88)` |
| key | the value Python compares when deciding the order |

**Use this procedure when** you need to visit items, number them, match up lists that line up by position, or put records in order.

**Setup.** One part, `zip(..., strict=True)`, needs Python 3.10 or newer. This unit uses plain lists only. The array "shape" habit starts here as a habit of checking list lengths.

> [!question] Entry Prediction  
> There are three names but only two scores. What does this print? Does it crash?
>
> 
>
```python
names = ["Mia", "Ben", "Ana"]
scores = [88, 95]

for name, score in zip(names, scores):
    print(name, score)
print("done")
```

> [!check]- Answer & Why
>
> 
>
```
Mia 88
Ben 95
done
```
>
> There is **no error**. `zip` pairs items by position and stops as soon as the shortest list runs out. `"Ana"` is silently left out. Step 3 shows how to make this mistake visible.

### Conceptual Why + Worked Example

#### Step 1: Ask for items, not positions

You may think that visiting a list requires `range(len(names))`:

```python
names = ["Mia", "Ben", "Ana"]

for i in range(len(names)):
    print(names[i])
```

Here `i` is only a middle step. You make a number, then use the number to fetch the thing you wanted. A `for` loop can give you the thing directly:

```python
for name in names:
    print(name)
```

Both print the same three lines. The second has no index to get wrong.

#### Step 2: Use `enumerate` when you also need the position

`enumerate(names)` hands out pairs of `(position, item)`, and the loop unpacks each pair.

```python
for position, name in enumerate(names):
    print(position, name)
```

| Loop pass | Pair handed out | `position` | `name` |
| --- | --- | --- | --- |
| 1 | `(0, "Mia")` | `0` | `"Mia"` |
| 2 | `(1, "Ben")` | `1` | `"Ben"` |
| 3 | `(2, "Ana")` | `2` | `"Ana"` |

Counting starts at 0. To show people numbering from 1, print `position + 1`.

#### Step 3: Use `zip` to walk lists side by side

```python
names = ["Mia", "Ben", "Ana"]
scores = [88, 95, 95]

for name, score in zip(names, scores):
    print(name, score)
```

| Position | From `names` | From `scores` | Pair |
| --- | --- | --- | --- |
| 0 | `"Mia"` | `88` | `("Mia", 88)` |
| 1 | `"Ben"` | `95` | `("Ben", 95)` |
| 2 | `"Ana"` | `95` | `("Ana", 95)` |

You may also think that `zip` complains when lengths differ. **By default it does not.** You have to ask, by typing `strict=True` inside the call:

```python
for name, score in zip(["Mia", "Ben", "Ana"], [88, 95], strict=True):
    print(name, score)
```

```
Mia 88
Ben 95
Traceback (most recent call last):
  ...
ValueError: zip() argument 2 is shorter than argument 1
```

Read the bottom line first: the second list ran out early. Notice that two lines printed **before** the error. `strict=True` detects the mismatch when the loop reaches it, not before the loop starts.

**Rule:** if the lists are supposed to be the same length, write `strict=True`.

#### Step 4: A function is a value you can hand over

`sorted(items)` returns a **new** list in ascending (smallest first) order. To order by something else, give it a function in the `key=` slot.

```python
words = ["banana", "fig", "pear"]

print(sorted(words))           # ['banana', 'fig', 'pear']   alphabetical
print(sorted(words, key=len))  # ['fig', 'pear', 'banana']   by length
```

Write `len`, not `len(...)`:

- `len("fig")` **runs** the function now and produces `3`.
- `len` **is** the function. You hand it to `sorted`, and `sorted` runs it on each word.

When no ready-made function does what you need, you can write one with `def`, or write a `lambda`. A **lambda** is a short function with no name, limited to one expression.

```python
# Named version
def last_letter(word):
    return word[-1]

sorted(words, key=last_letter)

# Lambda version: same behavior
sorted(words, key=lambda word: word[-1])
```

| Piece of `lambda word: word[-1]` | Job |
| --- | --- |
| `lambda` | "here is a small function" |
| `word` | its parameter |
| `:` | separates the input from the result |
| `word[-1]` | the result, returned without writing `return` |

#### Step 5: Return a tuple to sort by two fields

Suppose the rule is **highest score first, and tied names A to Z**.

Python compares tuples from left to right. It looks at the second position only when the first positions are equal.

```python
print((-95, "Ana") < (-95, "Ben"))  # True: first parts tie, "Ana" comes before "Ben"
print((-95, "Ben") < (-88, "Mia"))  # True: -95 is smaller, names are never checked
```

The minus sign turns "biggest score first" into "smallest number first", while names stay A to Z.

```mermaid
flowchart LR
    A["Input records<br/>('Mia', 88)<br/>('Ben', 95)<br/>('Ana', 95)<br/>('Leo', 70)"]
    B["Temporary keys<br/>(-88, 'Mia')<br/>(-95, 'Ben')<br/>(-95, 'Ana')<br/>(-70, 'Leo')"]
    C["New list of original records<br/>('Ana', 95)<br/>('Ben', 95)<br/>('Mia', 88)<br/>('Leo', 70)"]
    A -->|"key function runs once per record"| B
    B -->|"keys are compared and records follow their keys"| C
```

The keys decide the order only. The result still holds the original records, with positive scores.

#### Complete worked example

Save this as `ranking.py` and run `python ranking.py`.

```python
names = ["Mia", "Ben", "Ana", "Leo"]
scores = [88, 95, 95, 70]

# Join the two lists first, so each name stays attached to its score.
records = []
for name, score in zip(names, scores, strict=True):  # lengths must match
    records.append((name, score))

def ranking_key(record):
    name, score = record      # unpack by position
    return (-score, name)     # score high to low, then name A to Z

# Pass the function itself: no parentheses after ranking_key.
ranked = sorted(records, key=ranking_key)

# enumerate gives (position, record). The inner parentheses unpack the record.
for position, (name, score) in enumerate(ranked):
    print(f"{position + 1}. {name}: {score}")

assert ranked == [("Ana", 95), ("Ben", 95), ("Mia", 88), ("Leo", 70)]
assert records[0] == ("Mia", 88)  # sorted() left the input alone
```

```
1. Ana: 95
2. Ben: 95
3. Mia: 88
4. Leo: 70
```

The compact form of the same sort is worth memorizing:

```python
ranked = sorted(records, key=lambda record: (-record[1], record[0]))
```

**Link back to lists and slices (ch01.it01).** `ranked[:2]` takes the top two. `sorted(records)` builds a new list, while `records.sort()` reorders the existing list and returns `None`.

### Faded Example

Order stock by **aisle A to Z**, then by **count high to low** within an aisle. Fill in each `______`.

```python
items = ["tape", "apple", "rope", "bread"]
aisles = ["tools", "food", "tools", "food"]
counts = [4, 10, 9, 12]

records = []
for item, aisle, count in ______(items, aisles, counts, ______):
    records.append((item, aisle, count))

ordered = sorted(records, key=______ record: (______, ______))

for position, (item, aisle, count) in ______(ordered):
    print(position + 1, item, aisle, count)

assert ordered == [
    ("bread", "food", 12),
    ("apple", "food", 10),
    ("rope", "tools", 9),
    ("tape", "tools", 4),
]
```

> [!question] Fill the six blanks  
> Before running the file, say which field goes first in the key, and why.

> [!check]- Answer & Why  
> In order: `zip`, `strict=True`, `lambda`, `record[1]`, `-record[2]`, `enumerate`.
>
> - `zip` accepts three lists as well as two, and gives a three-item tuple each time.
> - `strict=True` applies because all three lists describe the same four products.
> - `record[1]` (aisle) goes first because it is the main grouping. The second part matters only inside the same aisle.
> - Only the count gets a minus sign, because only the count runs high to low.
> - `enumerate` supplies the position alongside each record.
>
> If you wrote `(-record[2], record[1])`, the count would become the main order and the aisles would be mixed together.

### Boundary Conditions & Failure Modes

| What you see | Cause | Fix |
| --- | --- | --- |
| Items disappear with no error | `zip` stopped at the shortest list | `strict=True` |
| `TypeError: ranking_key() missing 1 required positional argument` | you wrote `key=ranking_key()` | `key=ranking_key` |
| `SyntaxError: positional argument follows keyword argument` | `key=lambda r: -r[1], r[0]` | parenthesize the tuple: `(-r[1], r[0])` |
| `TypeError: bad operand type for unary -: 'str'` | you put a minus sign on text | negate numbers only |
| Your variable is `None` | `result = items.sort()` | `result = sorted(items)` |
| `['10', '2', '9']` | numbers stored as text sort character by character | `sorted(values, key=int)` |
| `'Zed'` comes before `'amy'` | uppercase letters sort before lowercase | `key=lambda w: w.lower()` (compares lowercase copies) |

**Changing list items.** Assigning a new value to the loop variable only rebinds that name. To replace items, you need the position:

```python
prices = [10, 20]

for price in prices:
    price = price * 2                # prices is still [10, 20]

for position, price in enumerate(prices):
    prices[position] = price * 2     # prices is now [20, 40]
```

**Equal keys.** If two records have exactly the same key, `sorted` keeps them in their original order. This is called a **stable** sort.

**Matching lengths do not prove matching data.** `zip` trusts positions. If you sort `names` alone and then zip it with `scores`, people receive the wrong scores and `strict=True` cannot tell. **Zip first, then sort the records.**

> [!question] Length-debugging exercise  
> What does each loop do? Which value is the problem?
>
> 
>
```python
sensors = ["s1", "s2", "s3"]
readings = [20, 21, 19, 22]

print(len(sensors), len(readings))

for sensor, reading in zip(sensors, readings):
    print(sensor, reading)

for sensor, reading in zip(sensors, readings, strict=True):
    print(sensor, reading)
```

> [!check]- Answer & Why  
> The first `print` shows `3 4`, which already reveals the mismatch.
>
> The first loop prints three pairs and silently drops `22`.
>
> The second prints the same three pairs, then raises `ValueError: zip() argument 2 is longer than argument 1`.
>
> The code cannot tell you which value is wrong. A sensor name may be missing, or there may be an extra reading anywhere in the list. If the extra one is at the start or middle, the printed pairs are misaligned too. Check the data source instead of trimming the last value.

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Start each task in a blank `.py` file.

> [!question] Unassisted problem: `leaderboard.py`
>
> 
>
```python
players = ["Kai", "Noa", "Eli", "Zia", "Uma"]
wins = [7, 9, 7, 9, 3]
```
>
> 1. Build a list of `(player, wins)` records, and make a length mismatch fail loudly.
> 2. Make a new list ordered by wins high to low, then player A to Z.
> 3. Print the top three, numbered from 1.
> 4. Write `assert` statements proving the full order and that the original records did not change.

> [!check]- Answer & Why
>
> 
>
```python
players = ["Kai", "Noa", "Eli", "Zia", "Uma"]
wins = [7, 9, 7, 9, 3]

records = []
for player, win_count in zip(players, wins, strict=True):
    records.append((player, win_count))

ranked = sorted(records, key=lambda record: (-record[1], record[0]))

for position, (player, win_count) in enumerate(ranked[:3]):
    print(position + 1, player, win_count)

assert ranked == [("Noa", 9), ("Zia", 9), ("Eli", 7), ("Kai", 7), ("Uma", 3)]
assert records == [("Kai", 7), ("Noa", 9), ("Eli", 7), ("Zia", 9), ("Uma", 3)]
```
>
> - `strict=True` turns a silent data loss into a visible error.
> - `-record[1]` reverses the numeric order, and `record[0]` settles ties alphabetically.
> - `sorted` preserves `records`, so the second assert passes.
> - The slice `ranked[:3]` limits the printout without removing anything from `ranked`.

> [!question] Transfer: neighboring values
>
> 
>
```python
readings = [12, 15, 11, 18, 21]
```
>
> Each **change** is the later reading minus the one just before it. Build `(step_number, change)` records, with steps numbered from 1. Order them by change high to low, then step number low to high. Do not use `range`. Should this `zip` use `strict=True`?
>
> Hint: compare `readings` with `readings[1:]`.

> [!check]- Answer & Why
>
> 
>
```python
readings = [12, 15, 11, 18, 21]

changes = []
for position, (earlier, later) in enumerate(zip(readings, readings[1:])):
    changes.append((position + 1, later - earlier))

ordered = sorted(changes, key=lambda record: (-record[1], record[0]))

assert ordered == [(3, 7), (1, 3), (4, 3), (2, -4)]
```
>
> `readings[1:]` is the same list shifted by one:
>
| `earlier` | `later` | change |
| --- | --- | --- |
| 12 | 15 | 3 |
| 15 | 11 | -4 |
| 11 | 18 | 7 |
| 18 | 21 | 3 |
>
> **Do not use `strict=True` here.** The two inputs have lengths 5 and 4 on purpose, because the last reading has no later neighbor. Stopping at the shorter input is the behavior you want, and `strict=True` would raise a `ValueError`.

### Retention Anchors

**Decision triggers**

| When you need | Write |
| --- | --- |
| each item | `for item in items:` |
| item and position | `for position, item in enumerate(items):` |
| matching items from equal-length lists | `for a, b in zip(first, second, strict=True):` |
| neighboring pairs | `for a, b in zip(items, items[1:]):` |
| a new ordered list | `sorted(items, key=some_function)` |
| number high to low, then text A to Z | `sorted(records, key=lambda r: (-r[1], r[0]))` |

**Invariants (things that stay true)**

- `sorted` returns a new list and leaves the input's order unchanged.
- The key decides order, while the output contains the original items.
- Tuple keys are compared left to right.

**Error traps**

- Plain `zip` drops extra items without warning.
- `key=f` hands over a function, while `key=f()` tries to run it too early.
- Sorting one of two matching lists by itself breaks the pairing.

**Recall drill.** Tomorrow, from a blank file, invent four `(name, number)` records with one tie. Sort them by number high to low and name A to Z, then prove the result with an `assert`.
