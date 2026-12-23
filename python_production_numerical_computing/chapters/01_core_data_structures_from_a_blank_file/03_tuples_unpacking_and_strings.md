## Tuples, Unpacking, and Strings

### Advance Organizer

**Where you are:** Chapter 1, Core Data Structures from a Blank File (unit 15 of 72).

**Prerequisite refresher:** a *mutable* object, such as a list, can change in place, an *immutable* one cannot, and two names can refer to the same object (*aliasing*).

**Problem solved:** data often arrives as raw text such as `"Ana,91"`. You cannot do arithmetic on the `91` inside it until you cut the text apart, clean it, convert it and keep the pieces together.

| Term | Plain meaning |
| --- | --- |
| **String** (`str`) | A piece of text, written in quotes |
| **Parse** | Turn raw text into usable values |
| **Record** | A few values that describe one thing, such as one student's name and score |
| **Separator** | The character that marks where to cut, such as `,` |
| **Whitespace** | Spaces, tabs and line breaks |
| `\n` | How a line break is written inside a string |
| `int("91")`, `float("8.25")` | Make a whole number or a decimal number from text |
| `len(x)` | The number of items in `x` |

In this unit, the input lines are typed into a list inside the script.

> [!question] Entry Prediction  
> What does this print? Commit to an answer and a reason.
>
> 
>
```python
line = "  Ana,91  "
line.strip()
pieces = line.split(",")
print(pieces)
```
>
> **A.** `['Ana', '91']` **B.** `[' Ana', '91 ']` **C.** `['Ana', 91]`

> [!check]- Answer & Why  
> **B.** `strip()` built a cleaned *new* string, but no name was bound to it, so it was lost. `line` still has its outer spaces.
>
> **C** is wrong because `split` only cuts text. Every piece is still a string.

### Concrete-to-Abstract Model

#### One line, traced

Start with `line = " Ben , 78 "`.

| Step | Code | Result | Type |
| --- | --- | --- | --- |
| 1 | `line.split(",")` | `[' Ben ', ' 78 ']` | list of 2 strings |
| 2 | `raw_name, raw_score = pieces` | two names bound | each a `str` |
| 3 | `raw_name.strip()` | `'Ben'` | `str` |
| 4 | `int(raw_score.strip())` | `78` | `int` |
| 5 | `name, score` (the two results) | `('Ben', 78)` | `tuple` |

#### The three new ideas

**1. `split` and `strip`** are string methods.

- `text.split(",")` cuts at every comma and returns a new list. The commas are dropped.
- `text.strip()` returns a string without the whitespace at the two **ends**. Inner spaces stay.

**2. A tuple** is an ordered group with a fixed number of slots. The **comma** creates it, and parentheses usually make it easier to read.

```python
record = ("Ben", 78)
print(record[0])    # Ben
print(record[1])    # 78
```

You cannot replace, add or remove a slot. That suits a record: slot 0 is always the name, slot 1 is always the score.

**3. Unpacking** binds several names at once, matching them by position.

```python
name, score = record    # name is "Ben", score is 78
```

#### The data path

```mermaid
flowchart LR
    A["One string<br/>'  Ben , 78 '"] -->|"split at comma"| B["List of 2 strings<br/>'  Ben ' and ' 78 '"]
    B -->|"unpack"| C["raw_name<br/>'  Ben '"]
    B -->|"unpack"| D["raw_score<br/>' 78 '"]
    C -->|"strip"| E["name<br/>'Ben'"]
    D -->|"strip, then int"| F["score<br/>78"]
    E --> G["Tuple<br/>('Ben', 78)"]
    F --> G
```

#### Printing with f-strings

An **f-string** is a string with an `f` before the opening quote. Python evaluates whatever is inside `{}` and places the result in the text. After a `:` you can say how to lay it out.

| Code | Meaning | Result (`|` marks the edges) |
| --- | --- | --- |
| `f"{'Ben':<6}"` | left-align, at least 6 wide | `|Ben |` |
| `f"{78:>5}"` | right-align, at least 5 wide | `| 78|` |
| `f"{84.6666:.1f}"` | 1 digit after the point | `|84.7|` |
| `f"{37.5:>9.2f}"` | right-align, 9 wide, 2 digits | `| 37.50|` |

#### The rules that always hold

1. A string never changes. A string method **returns** a result, so bind that result to a name if you want it.
2. For plain unpacking, the number of names equals the number of items.
3. For a non-empty separator that you pass to `split`:

$$
\text{pieces} = \text{separators found} + 1
$$

4. A tuple's slots keep referring to the same objects. Whether an object can change depends on **its own** type.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a score report

Save this as `report.py`, then run `python report.py` from the folder that holds it.

```python
def parse_line(line):
    pieces = line.split(",")
    raw_name, raw_score = pieces
    name = raw_name.strip()
    score = int(raw_score.strip())
    return name, score

assert parse_line("Ana,91") == ("Ana", 91)
assert parse_line("  Ben , 78 \n") == ("Ben", 78)

lines = ["Ana,91", "  Ben , 78 ", "Caro,85\n"]

records = []
for i in range(len(lines)):
    records.append(parse_line(lines[i]))

total = 0
print(f"{'Name':<6}|{'Score':>5}")
for i in range(len(records)):
    name, score = records[i]
    print(f"{name:<6}|{score:>5}")
    total = total + score

mean = total / len(records)
print(f"Mean: {mean:.1f}")
```

Output:

```text
Name  |Score
Ana   |   91
Ben   |   78
Caro  |   85
Mean: 84.7
```

#### Why each step is there

| Code | Reason |
| --- | --- |
| `def parse_line(line)` | The rule for one line is written once and can be tested alone |
| `raw_name, raw_score = pieces` | Gives the pieces meaningful names, and fails loudly unless there are exactly 2 |
| `.strip()` | Removes stray spaces and line breaks |
| `int(...)` | Text cannot be added to a running total |
| `return name, score` | The comma builds a tuple, so two values travel back as one object |
| The two `assert` lines | Check a clean case and a messy case before the report runs. Tuples are equal when their slots are equal |
| `name, score = records[i]` | Reads better than `records[i][0]` and `records[i][1]` |

`int` already ignores surrounding whitespace, so the `strip` before it is optional. The one for the name is required.

#### Faded step: fill the four blanks

> [!question] Complete `stock.py`, then predict its output
>
> 
>
```python
def parse_item(line):
    name_text, count_text = line.split(____)
    name = ____.strip()
    count = int(____)
    return ____

assert parse_item(" bolt : 40 ") == ("bolt", 40)
lines = [" bolt : 40 ", "nut:125"]
for i in range(len(lines)):
    name, count = parse_item(lines[i])
    print(f"{name:<5}{count:>4}")
```

> [!check]- Answer & Why  
> The blanks, in order:
>
> 1. `":"`, because the separator in this data is a colon.
> 2. `name_text`, the raw piece that holds the name.
> 3. `count_text.strip()`, so that `int` receives the count text.
> 4. `name, count`, where the comma builds the tuple that the `assert` expects.
>
> Output:
>
> 
>
```text
bolt   40
nut   125
```
>
> The name fills 5 characters and the count fills 4, so the right edges line up.

#### Misconception 1: "String methods change the string"

```python
line = "  Ana  "
line.strip()            # result is thrown away
print(f"[{line}]")      # [  Ana  ]

line = line.strip()     # rebind the name to the NEW string
print(f"[{line}]")      # [Ana]
```

The second version does not edit the old string. It moves the name `line` to a different object. Compare `items.append(x)`, which does change the list in place.

#### Misconception 2: "Everything inside a tuple is frozen"

> [!question] Predict the output
>
> 
>
```python
scores = [91, 85]
record = ("Ana", scores)
scores.append(60)
print(record)
```

> [!check]- Answer & Why  
> It prints `('Ana', [91, 85, 60])`. Slot 1 refers to the **same list** that `scores` names. This is aliasing. The tuple fixes *which* list is in the slot, not what the list contains.

```mermaid
flowchart LR
    R["name: record"] --> T["Tuple with 2 fixed slots"]
    T -->|"slot 0"| N["str 'Ana'<br/>cannot change"]
    T -->|"slot 1"| L["list 91, 85, 60<br/>can change"]
    S["name: scores"] --> L
```

```python
record[1].append(70)    # allowed: changes the list
record[1] = [0]         # TypeError: tries to replace a slot
```

If the record needs its own list, build it with `("Ana", scores.copy())`. Later changes to `scores` then leave the record alone, although the copied list can still be changed through `record[1]`.

#### Debugging: count the pieces

Just as you would check the size of a grid, check **how many pieces** you have before unpacking.

> [!question] How many pieces does each call produce?  
> Then say which ones can be unpacked into `name, score`.
>
> 1. `"Dia,70".split(",")`
> 2. `"Dia,70,".split(",")`
> 3. `"Lee, Jr.,88".split(",")`
> 4. `"".split(",")`

> [!check]- Answer & Why
>
| Input | Pieces | Unpacks into 2 names? |
| --- | --- | --- |
| 1 | `['Dia', '70']` | Yes |
| 2 | `['Dia', '70', '']` | No: the final comma adds an empty piece |
| 3 | `['Lee', ' Jr.', '88']` | No: the comma inside the name also cuts |
| 4 | `['']` | No: zero separators still gives 1 piece |

#### Where the model breaks

| Situation | What happens |
| --- | --- |
| Too many pieces | `ValueError: too many values to unpack (expected 2)`. Some Python versions also report how many arrived |
| Too few pieces | `ValueError: not enough values to unpack (expected 2, got 1)` |
| `int("ninety")` or `int("91.5")` | `ValueError`: the text is not a whole number |
| `name, score = "91"` | No error: a string unpacks into characters, giving `'9'` and `'1'` |
| `(5)` compared with `(5,)` | `(5)` is just the integer 5. `(5,)` is a one-slot tuple |
| Value longer than its f-string width | It is printed in full, and the columns shift |

A plain `split(",")` is only safe when the separator never appears inside a value.

### Exit Check (Production & Transfer)

Close this page's examples before you start.

> [!question] 1. Explain the cause
>
> 
>
```python
name = " Ana "
name.strip()
record = (name, [91])
record[1].append(85)
assert record == ("Ana", [91, 85])
```
>
> The `assert` fails. Which line is the cause, and why? Also explain why the `append` line raises no error. Then fix the code.

> [!check]- Answer & Why  
> The cause is `name.strip()`. It returns a new string that is never bound, so slot 0 receives `" Ana "`. Fix it with `name = name.strip()`, **before** the tuple is built. Rebinding `name` afterwards would not change the slot.
>
> The `append` changes the list that slot 1 refers to. No slot is replaced, so the tuple allows it.

> [!question] 2. Write `orders.py` from a blank file  
> Input:
>
> 
>
```python
lines = [" apple ; 3 ; 12.50 ", "bread;2;45.00", "", "  egg ; 12 ; 8.25\n"]
```
>
> Requirements:
>
> - `parse_order(line)` returns a tuple `(item, quantity, price)` with types `str`, `int`, `float`.
> - Write at least two `assert` checks for it.
> - Skip lines that are empty after stripping.
> - For each order, print the item (left, width 8), the quantity (right, width 3) and quantity × price (right, width 9, 2 decimals).
> - Finish with `TOTAL` and the sum, with 2 decimals.
>
> Expected output:
>
> 
>
```text
apple     3    37.50
bread     2    90.00
egg      12    99.00
TOTAL 226.50
```

> [!check]- Answer & Why
>
> 
>
```python
def parse_order(line):
    item_text, qty_text, price_text = line.split(";")
    item = item_text.strip()
    qty = int(qty_text.strip())
    price = float(price_text.strip())
    return item, qty, price

assert parse_order("apple;3;12.50") == ("apple", 3, 12.5)
assert parse_order("  egg ; 12 ; 8.25 \n") == ("egg", 12, 8.25)

lines = [" apple ; 3 ; 12.50 ", "bread;2;45.00", "", "  egg ; 12 ; 8.25\n"]

total = 0.0
for i in range(len(lines)):
    clean = lines[i].strip()
    if clean != "":
        item, qty, price = parse_order(clean)
        cost = qty * price
        total = total + cost
        print(f"{item:<8}{qty:>3}{cost:>9.2f}")

print(f"TOTAL {total:.2f}")
assert abs(total - 226.5) < 1e-9
```
>
> - **Three names** are needed because each valid line has two separators, so three pieces.
> - **The blank-line test comes before parsing.** `""` would give one piece and raise `ValueError`.
> - **`float` for price**, because `int("12.50")` fails.
> - **The last check uses a tolerance**, because decimal numbers are stored approximately.

> [!question] 3. Transfer to a new format  
> A log line is `"2026-12-23|ERROR|disk full"`. Write code from memory that produces the tuple `("2026-12-23", "ERROR", "disk full")`, then unpack it and print `ERROR: disk full`. What breaks if a message itself contains `|`?

> [!check]- Answer & Why
>
> 
>
```python
line = "2026-12-23|ERROR|disk full"
date, level, message = line.split("|")
record = (date, level, message)
date, level, message = record
print(f"{level}: {message}")
```
>
> `split` gives a list, so you build the tuple from the three names. A `|` inside the message creates a fourth piece, and unpacking into three names raises `ValueError`.

**Pass mark:** `orders.py` runs with no errors and matches the output, written without looking. If it does not, reread the traceback from the bottom up, repair it, then rewrite the whole file from blank later.

### Retention Anchors

**Core primitives**

| You want to | Write |
| --- | --- |
| Cut text at a separator | `text.split(",")` |
| Trim both ends | `text.strip()` |
| Build a record | `record = (name, score)` |
| Take it apart | `name, score = record` |
| Format output | `f"{name:<6}{score:>5}"` |

**Causal edges**

- Strings cannot change → string methods return results → keep the result.
- `split` returns strings → convert with `int` or `float` before arithmetic.
- Separator count sets piece count → piece count must match the number of names.
- Tuple slots hold references → a list in a slot can still change.

**Boundary conditions**

- A separator inside a value breaks a plain `split`.
- An empty line still produces one piece.
- A fixed tuple is not a deeply frozen one.
