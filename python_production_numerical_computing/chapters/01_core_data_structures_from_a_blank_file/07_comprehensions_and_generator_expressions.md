## Comprehensions and Generator Expressions

### Advance Organizer

**Goal.** From a blank file, you will:

- turn an accumulator loop into a one-line form, and turn it back into a loop
- predict what a generator still has left after you have used it

**Refreshers.**

- **Sets and cost (ch01.it05):** a set keeps one copy of each value, and hashing lets `x in s` stay fast as the set grows.
- **Pythonic iteration (ch01.it06):** `enumerate`, `zip` and `sorted` with `key=` let you work with items directly instead of managing index numbers by hand.

**Words used here.**

| Word | Plain meaning |
| --- | --- |
| iterable | anything a `for` loop can walk over, such as a list, string, range, dict or set |
| expression | code that produces a value, such as `p + 10` |
| clause | one part of a longer line, such as `for p in prices` |
| comprehension | one expression that builds a list, set or dict from an iterable |
| lazy | does the work only when someone asks for the result |
| exhausted | has no items left to give |
| side effect | something code does besides producing a value, such as printing or appending |

**When this applies.** Use it when you build new results from existing items and each item can be handled with one simple rule.

**Scope choice.** The shape practice here uses nested lists (lists inside a list). NumPy arrays and broadcasting are not introduced in this unit.

> [!question] Entry Prediction  
> The round brackets are the new part. What do the two `print` lines show?
>
> 
>
```python
prices = [5, 12, 8]
big = (p for p in prices if p > 6)
print(sum(big))
print(sum(big))
```
>
> `sum` adds up all the items it is given.

> [!check]- Answer & Why  
> It prints `20`, then `0`.
>
> `big` is a **generator**: it hands out each item once. The first `sum` takes `12` and `8`. The second `sum` receives nothing, and the sum of nothing is `0`. No error warns you.
>
> With square brackets, `big` would be a stored list, and both lines would print `20`.

### Conceptual Why + Worked Example

#### Step 1: Start with the loop you already know

```python
prices = [120, 45, 300, 80]
with_fee = []
for p in prices:
    if p >= 80:
        with_fee.append(p + 10)
print(with_fee)  # [130, 310, 90]
```

Trace it as a state table:

| `p` | `p >= 80` | `with_fee` afterwards |
| --- | --- | --- |
| 120 | True | `[130]` |
| 45 | False | `[130]` |
| 300 | True | `[130, 310]` |
| 80 | True | `[130, 310, 90]` |

The loop has three meaningful parts: **where items come from**, **which items to keep**, and **what to store**. A comprehension writes those three parts in one line and handles the empty list and `append` for you.

#### Step 2: Move each part into place

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 280" role="img" aria-label="Loop parts moving into comprehension positions (svg_diagram)" font-family="monospace" font-size="14">  
<title>Loop parts moving into comprehension positions (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="280" fill="`#ffffff`" />  
<text x="12" y="22" fill="#111">Loop to comprehension (svg_diagram)</text>  
<rect x="30" y="40" width="190" height="34" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
<text x="40" y="62" fill="#111">1 for p in prices:</text>  
<rect x="70" y="88" width="190" height="34" fill="`#ffedd5`" stroke="`#c2410c`" />  
<text x="80" y="110" fill="#111">2 if p &gt;= 80:</text>  
<rect x="110" y="136" width="250" height="34" fill="`#dcfce7`" stroke="`#15803d`" />  
<text x="120" y="158" fill="#111">3 with_fee.append(p + 10)</text>  
<path d="M175,170 L175,222" fill="none" stroke="#333" marker-end="url(#ah1)" />  
<path d="M220,57 Q400,60 370,222" fill="none" stroke="#333" marker-end="url(#ah1)" />  
<path d="M260,105 Q490,110 480,222" fill="none" stroke="#333" marker-end="url(#ah1)" />  
<text x="12" y="249" fill="#111">with_fee = [</text>  
<rect x="130" y="225" width="90" height="38" fill="`#dcfce7`" stroke="`#15803d`" />  
<text x="140" y="249" fill="#111">3 p + 10</text>  
<rect x="232" y="225" width="174" height="38" fill="`#dbeafe`" stroke="`#1d4ed8`" />  
<text x="242" y="249" fill="#111">1 for p in prices</text>  
<rect x="418" y="225" width="130" height="38" fill="`#ffedd5`" stroke="`#c2410c`" />  
<text x="428" y="249" fill="#111">2 if p &gt;= 80</text>  
<text x="556" y="249" fill="#111">]</text>  
</svg>

```python
with_fee = [p + 10 for p in prices if p >= 80]
```

**Read it in the order it runs:** the `for` (1), then the **filter clause** `if` (2), then the expression at the front (3). The general pattern is:

```text
[ EXPRESSION   for NAME in ITERABLE   if CONDITION ]
  what to store      where from          what to keep (optional)
```

#### Step 3: Choose the brackets

| You want | Write | Result |
| --- | --- | --- |
| every result, in order | `[x for x in items]` | list |
| distinct results | `{x for x in items}` | set |
| key and value pairs | `{k: v for k, v in pairs}` | dict |
| results one at a time, once | `(x for x in items)` | generator |

The `:` is what separates a dict comprehension from a set comprehension. If a dict comprehension produces the same key twice, the later value replaces the earlier one.

#### Step 4: A complete script

Save this as `orders.py` and run `python orders.py`.

```python
orders = [
    ("Ana", "rice", 120),
    ("Ben", "soap", 45),
    ("Ana", "fan", 300),
    ("Cho", "rice", 80),
]

# List: one result per order, so order and repeats survive.
amounts = [amount for name, item, amount in orders]
assert amounts == [120, 45, 300, 80]

# Filter: the test uses amount, but we store item.
large_items = [item for name, item, amount in orders if amount >= 100]
assert large_items == ["rice", "fan"]

# Set: a repeat customer should appear once.
customers = {name for name, item, amount in orders}
assert customers == {"Ana", "Ben", "Cho"}

# Dict: zip pairs each item with its price.
items = ["rice", "soap", "fan"]
costs = [60, 45, 300]
price_of = {item: cost for item, cost in zip(items, costs)}
assert price_of == {"rice": 60, "soap": 45, "fan": 300}

# Set as a filter: hash lookup avoids scanning a list of names.
vip = {"Ana", "Cho"}
vip_amounts = [amount for name, item, amount in orders if name in vip]
assert vip_amounts == [120, 300, 80]

# Generator: sum needs each number once, so no list is stored.
vip_total = sum(amount for name, item, amount in orders if name in vip)
assert vip_total == 500

print("all checks passed")
```

In `sum(...)`, the function's own parentheses also serve as the generator's parentheses, because the generator is the only argument.

**Converting back.** The `vip_total` line is the accumulator loop you traced in ch00:

```python
vip_total = 0
for name, item, amount in orders:
    if name in vip:
        vip_total = vip_total + amount
```

#### Step 5: One item at a time

A tempting wrong idea is that a comprehension tests all items first and then transforms all of them. The temporary `print` lines below show the real order.

```python
def is_big(p):
    print("test", p)
    return p > 6

def double(p):
    print("double", p)
    return p * 2

result = [double(p) for p in [5, 12, 8] if is_big(p)]
print(result)
```

```text
test 5
test 12
double 12
test 8
double 8
[24, 16]
```

Each item finishes its whole trip before the next one starts, just as in a loop. A list comprehension runs all those trips immediately and stores the results.

#### Step 6: A generator pauses between trips

`next(g)` asks generator `g` for one more item. Add this below the two functions above:

```python
g = (double(p) for p in [5, 12, 8] if is_big(p))
print("created")
print(next(g))
print("between")
print(next(g))
```

```text
created
test 5
test 12
double 12
24
between
test 8
double 8
16
```

Creating `g` tested and doubled nothing. Each `next` ran only far enough to produce one result.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 230" role="img" aria-label="Generator position only moves forward (svg_diagram)" font-family="monospace" font-size="14">  
<title>Generator position only moves forward (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="230" fill="`#ffffff`" />  
<text x="12" y="22" fill="#111">The red position only moves right (svg_diagram)</text>  
<g fill="#111">  
<text x="12" y="60">created</text>  
<text x="12" y="105">1st next</text>  
<text x="12" y="150">2nd next</text>  
<text x="12" y="195">3rd next</text>  
<text x="430" y="60">gives nothing yet</text>  
<text x="430" y="105">gives 24</text>  
<text x="430" y="150">gives 16</text>  
<text x="430" y="195">StopIteration</text>  
</g>  
<g fill="`#ffffff`" stroke="#333">  
<rect x="230" y="40" width="50" height="30" /><rect x="290" y="40" width="50" height="30" /><rect x="350" y="40" width="50" height="30" />  
<rect x="350" y="85" width="50" height="30" />  
</g>  
<g fill="`#d1d5db`" stroke="#333">  
<rect x="230" y="85" width="50" height="30" /><rect x="290" y="85" width="50" height="30" />  
<rect x="230" y="130" width="50" height="30" /><rect x="290" y="130" width="50" height="30" /><rect x="350" y="130" width="50" height="30" />  
<rect x="230" y="175" width="50" height="30" /><rect x="290" y="175" width="50" height="30" /><rect x="350" y="175" width="50" height="30" />  
</g>  
<g fill="#111" text-anchor="middle">  
<text x="255" y="60">5</text><text x="315" y="60">12</text><text x="375" y="60">8</text>  
<text x="255" y="105">5</text><text x="315" y="105">12</text><text x="375" y="105">8</text>  
<text x="255" y="150">5</text><text x="315" y="150">12</text><text x="375" y="150">8</text>  
<text x="255" y="195">5</text><text x="315" y="195">12</text><text x="375" y="195">8</text>  
</g>  
<g stroke="`#dc2626`" stroke-width="4">  
<line x1="224" y1="36" x2="224" y2="74" />  
<line x1="345" y1="81" x2="345" y2="119" />  
<line x1="408" y1="126" x2="408" y2="164" />  
<line x1="408" y1="171" x2="408" y2="209" />  
</g>  
</svg>

A third `next(g)` ends in a traceback whose last line is `StopIteration`, Python's signal for "no more items". A `for` loop and `sum` handle that signal for you.

#### Step 7: A grid from a comprehension inside a comprehension

The expression slot can itself be a comprehension. The **outer** `for` makes rows, and the **inner** one makes the columns of one row.

```python
cells = [[(row, col) for col in range(2)] for row in range(3)]
assert cells == [
    [(0, 0), (0, 1)],
    [(1, 0), (1, 1)],
    [(2, 0), (2, 1)],
]
assert len(cells) == 3       # rows
assert len(cells[0]) == 2    # columns in the first row
```

The shape is `(3, 2)`. For each one value of `row`, the inner comprehension runs through every `col`.

### Faded Example

Fill every blank, then run the file. `w.lower()` returns a new, lowercase copy of the string `w`.

> [!question] Faded Step A: build four results
>
> 
>
```python
words = ["Tea", "rice", "tea", "Soap", "RICE", "egg"]

lowered = [______ for w in words]
assert lowered == ["tea", "rice", "tea", "soap", "rice", "egg"]

unique = ______
assert unique == {"tea", "rice", "soap", "egg"}

length_of = {______ for w in unique}
assert length_of == {"tea": 3, "rice": 4, "soap": 4, "egg": 3}

# Total characters in words longer than 3 letters, repeats included.
long_chars = sum(______ for w in lowered ______)
assert long_chars == 12
```

> [!check]- Answer & Why
>
> 
>
```python
lowered = [w.lower() for w in words]
unique = {w for w in lowered}
length_of = {w: len(w) for w in unique}
long_chars = sum(len(w) for w in lowered if len(w) > 3)
```
>
> - `lowered` needs a list because order and repeats matter.
> - `unique` uses braces with no `:`, so it is a set. `set(lowered)` also works and is shorter when you are not changing the items.
> - `length_of` uses `key: value`, so it is a dict.
> - `long_chars` reads from `lowered`, which keeps both copies of `"rice"`: $4 + 4 + 4 = 12$.

> [!question] Faded Step B: fill the grid  
> Each cell must hold its row-major position, `row * n_cols + col`.
>
> 
>
```python
n_rows = 2
n_cols = 3
grid = [[______ for col in ______] for row in ______]
assert grid == [[0, 1, 2], [3, 4, 5]]
```

> [!check]- Answer & Why
>
> 
>
```python
grid = [[row * n_cols + col for col in range(n_cols)] for row in range(n_rows)]
```
>
> The outer loop runs `n_rows` times, so there are 2 rows. The inner loop runs `n_cols` times, so each row has 3 cells. Multiplying by `n_cols` skips over all the earlier rows.

> [!question] Shape Debugging  
> Someone swapped the two loops. State the shape and contents before running it.
>
> 
>
```python
wrong = [[row * 3 + col for row in range(2)] for col in range(3)]
```

> [!check]- Answer & Why  
> The shape is `(3, 2)` and the value is `[[0, 3], [1, 4], [2, 5]]`.
>
> The outer loop is now over `col`, so it creates 3 inner lists. Each inner list walks over 2 values of `row`. The arithmetic for each cell is still correct, but the cells are grouped by column. To debug shape, check `len(wrong)` first, then `len(wrong[0])`.

### Boundary Conditions & Failure Modes

#### Keep a plain loop for side effects and linked steps

`[print(n) for n in names]` does print, but it also builds a useless list of `None` values. Write a `for` loop when the purpose is to **do** something.

Use a loop when each step depends on the previous one:

```python
balance = 0
history = []
for change in [100, -30, 50]:
    balance = balance + change
    history.append(balance)
assert history == [100, 70, 120]
```

Also use a loop when the line needs several conditions and calculations that you cannot read in one pass.

#### A generator is not a list

Even a membership test uses up items:

```python
g = (n for n in [3, 5, 7, 9])
print(5 in g)    # True: took 3 and 5
print(list(g))   # [7, 9]: only what was left
print(list(g))   # []
```

| Attempt on a generator | What happens |
| --- | --- |
| `len(g)` | `TypeError`, because it has no stored length |
| `g[0]` | `TypeError`, because it cannot be indexed |
| `if g:` | counts as true, even when exhausted |
| loop over it again | runs zero times after it is exhausted |

If you need the items twice, build a list.

#### Delayed work sees later changes

```python
limit = 10
nums = [5, 15, 25]
g = (n for n in nums if n > limit)
limit = 20
print(list(g))   # [25]
```

The filter looks up `limit` when items are requested, which is after the rebinding. The source after the first `in` is picked up when the generator is created, but its items are read later.

#### Filtering differs from choosing

- A **filter** goes after the `for` and decides whether an item is included.
- A **conditional expression**, `A if test else B`, goes before the `for` and chooses which value to store.

```python
prices = [5, 12, 8]
kept = [p for p in prices if p > 6]
labels = ["big" if p > 6 else "small" for p in prices]
assert kept == [12, 8]
assert labels == ["small", "big", "big"]
```

#### Three more traps

**The loop name stays inside.** After `squares = [n * n for n in range(3)]`, a later `print(n)` raises `NameError` if nothing else defined `n`.

**One line can hide slow work.** `{w: words.count(w) for w in words}` is correct, but `words.count(w)` scans the whole list to count one word. Doing that for every word grows quadratically. Use your count-by-key loop instead, which makes one pass.

**Repeating a list can alias rows.** `[0] * 3` makes `[0, 0, 0]`. Repeating that *row* with `* 2` repeats the same object, while a comprehension makes a new row each time.

```python
shared = [[0] * 3] * 2
shared[0][0] = 9
assert shared == [[9, 0, 0], [9, 0, 0]]

separate = [[0] * 3 for row in range(2)]
separate[0][0] = 9
assert separate == [[9, 0, 0], [0, 0, 0]]
```

### Exit Check (Unassisted Problem & Transfer)

Close the examples above and work from memory.

> [!question] Unassisted Problem: write `readings.py`  
> Start with a blank file and this data. The value `-999.0` means the sensor failed.
>
> 
>
```python
readings = [("A", 21.5), ("B", -999.0), ("A", 22.0),
            ("C", 19.0), ("B", 23.0), ("C", -999.0)]
```
>
> Create these, with at least one `assert` for each:
>
> 1. `valid`: the readings that did not fail, still as tuples.
> 2. `sensors`: the distinct sensor names in `valid`.
> 3. `fahrenheit`: each valid temperature converted with $F = C \times 9 / 5 + 32$.
> 4. `latest`: a dict from each sensor to its last valid temperature.
> 5. `mean_c`: the mean valid temperature, using a generator.
> 6. The same mean again using a plain accumulator loop.

> [!check]- Answer & Why
>
> 
>
```python
readings = [("A", 21.5), ("B", -999.0), ("A", 22.0),
            ("C", 19.0), ("B", 23.0), ("C", -999.0)]

valid = [(name, c) for name, c in readings if c != -999.0]
assert len(valid) == 4

sensors = {name for name, c in valid}
assert sensors == {"A", "B", "C"}

fahrenheit = [c * 9 / 5 + 32 for name, c in valid]
assert len(fahrenheit) == 4
assert abs(fahrenheit[0] - 70.7) < 1e-9

latest = {name: c for name, c in valid}
assert latest == {"A": 22.0, "B": 23.0, "C": 19.0}

mean_c = sum(c for name, c in valid) / len(valid)
assert abs(mean_c - 21.375) < 1e-9

total = 0.0
for name, c in valid:
    total = total + c
assert abs(total / len(valid) - mean_c) < 1e-9

print("all checks passed")
```
>
> - `valid` is a list because later steps read it several times.
> - `latest` works because a later value for the same key replaces the earlier one.
> - The mean divides by `len(valid)`. Dividing by `len(readings)` would count failed readings.
> - Float results are compared with a tolerance.

> [!question] Transfer A: repair a crash  
> Why does this fail, and what is the smallest fix?
>
> 
>
```python
scores = [80, 60, 90]
passing = (s for s in scores if s >= 75)
total = sum(passing)
count = sum(1 for s in passing)
mean = total / count
```

> [!check]- Answer & Why  
> The last line raises `ZeroDivisionError`. The first `sum` exhausts `passing`, so `total` is `170` but `count` is `0`.
>
> Change the second line to use square brackets, so the items are stored:
>
> 
>
```python
passing = [s for s in scores if s >= 75]
mean = sum(passing) / len(passing)   # 85.0
```
>
> This version still needs at least one passing score.

> [!question] Transfer B: a source that changes  
> `n.upper()` returns an uppercase copy. Predict all three outputs.
>
> 
>
```python
names = ["kim", "lee", "ana"]
caps = (n.upper() for n in names)
names.append("bo")
print("ANA" in caps)
print(list(caps))
names.append("cy")
print(list(caps))
```

> [!check]- Answer & Why  
> The outputs are `True`, `['BO']` and `[]`.
>
> `"bo"` was appended before the generator read that far, so it will be visited. The membership test takes `KIM`, `LEE` and `ANA`. The first `list` takes `BO` and exhausts the generator. Appending `"cy"` afterwards does not restart it.

> [!question] Blank-Page Recall  
> Write one example each of a filtered list, a set, a dict and a generator comprehension, using `nums = [1, 2, 2, 3]`.

> [!check]- Answer & Why
>
> 
>
```python
odds = [n for n in nums if n % 2 == 1]      # [1, 3]
squares = {n * n for n in nums}             # {1, 4, 9}
square_of = {n: n * n for n in nums}        # {1: 1, 2: 4, 3: 9}
lazy = (n * n for n in nums)                # nothing computed yet
```
>
> Square brackets give a list. Braces give a set, or a dict when there is a `key: value` pair. Parentheses give a generator, not a tuple.

### Retention Anchors

**Decision triggers**

- "Make a new collection from these items" points to a comprehension.
- "Feed these values once into `sum`" points to a generator expression.
- "I need length, indexing or a second pass" points to a list.
- "Print, update something else, or carry a running value" points to a plain loop.

**Invariants**

- The expression is written first, but the `for` and filter run before it for each item.
- A list comprehension does its work immediately; a generator does it on request.
- A generator only moves forward.
- In a nested grid comprehension, the outer loop makes rows and the inner loop makes columns.

**Error traps**

- An empty result on the second use often means the generator is exhausted.
- `if` after `for` filters; `A if test else B` before `for` chooses.
- `(x for x in items)` is not a tuple.
- A wrong grid shape often means the two `for` clauses are in the wrong places.
