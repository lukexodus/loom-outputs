## Python from Zero: Values, Collections and Loops

### Advance Organizer

**The broken pipeline.** A shop took 1,250 in sales, but the daily report says 1,500. A network hiccup caused one order worth 250 to be sent a second time, and the program that added up the sales counted it twice. No error message appeared.

To find a bug like this, you need to read a program the way the computer does: **one line at a time, keeping track of what is stored**. A *program* is a text file of instructions, and *Python* is the language those instructions are written in here.

**Goal:** trace a short program and write a loop that totals amounts per day.

**Prerequisites:**

- You can create, edit and save a text file.
- You can do arithmetic with whole numbers and decimals.

**When this procedure applies:** you have many records, and you want one running result per group, such as sales per day or orders per customer.

You can trace everything here on paper. Running files comes in the next unit.

> [!question] Entry Prediction  
> Python reads these lines from top to bottom. `=` means "store this value under this name". Square brackets `[ ]` make a list, and `.append(300)` adds 300 to the end of a list.
>
> 
>
```python
amount = 200
total = amount
amount = 300

monday = [200, 300]
report = monday
report.append(300)
```
>
> At the end, what is `total`? What is in `monday`?

> [!check]- Answer & Why  
> `total` is **200**. It received the value that `amount` had *at that moment*. Changing `amount` later does not reach back to `total`.
>
> `monday` is **[200, 300, 300]**. `report = monday` did not make a second list. It gave the same list a second name, so adding through `report` also changes what you see through `monday`. Monday's sales now add up to 800 instead of 500.

---

### Conceptual Why + Worked Example

#### Values, types and variables

A **value** is a piece of data. Its **type** says what kind of data it is, which decides what you can do with it.

| You write | Type (Python's name) | Meaning | `+` does |
| --- | --- | --- | --- |
| `500` | `int` | whole number | adds |
| `2.5` | `float` | decimal number | adds |
| `"500"` | `str` (string) | text, because of the quotes | joins end to end |
| `True`, `False` | `bool` | yes or no | rarely what you want |

So `500 + 250` gives `750`, but `"500" + "250"` gives `"500250"`.

A **variable** is a name attached to a value. In `total = total + 250`, Python first works out the right side using the *current* value, then attaches the name `total` to the result. It is an action done once, not an equation that stays true.

```python
price = 100
quantity = 3
cost = price * quantity   # cost is 300  (* means multiply)
quantity = 5              # cost is STILL 300
cost = price * quantity   # now cost is 500, because we asked again
```

Text after `#` is a **comment**: a note for people, which Python ignores.

#### Lists and dictionaries

A **list** holds values in order. You pick one by its position, counting from **0**. If `amounts = [500, 400, 250]`, then `amounts[0]` is `500` and `amounts[2]` is `250`.

A **dictionary**, written with braces `{ }`, holds pairs. Each **key** (a label) points to a **value**. You look things up by label instead of position.

```python
order = {"order_id": 101, "day": "2026-03-01", "amount": 500}
# order["amount"] is 500
```

This maps onto what you know about tables. One dictionary can hold one **row**, with column names as keys. A list of dictionaries can then hold a whole **table**.

Keys in a dictionary are unique, a bit like a primary key. The difference matters: a database rejects a second row with the same primary key, while a dictionary **silently replaces** the old value.

#### Two names, one list

Assigning a list to another name does not copy it. To get a separate list, ask for one with `.copy()`.

```python
monday = [200, 300]
report = monday            # same list, second name
snapshot = monday.copy()   # a new list with the same items
report.append(300)
```

```mermaid
flowchart LR
    A["name: monday"] --> L1["list 1: 200, 300, 300"]
    B["name: report"] --> L1
    C["name: snapshot"] --> L2["list 2: 200, 300"]
```

Dictionaries behave the same way: a second name is not a second dictionary.

#### Loops and conditionals

A **loop** repeats instructions. `for row in rows:` means "take each item of `rows` in turn, call it `row`, and run the indented lines". Each trip is called a **pass**.

A **conditional** runs instructions only when a test is true. `if amount > 0:` is followed by indented lines. The tests you will use:

| Test | Meaning |
| --- | --- |
| `==` / `!=` | equal / not equal |
| `>` `<` `>=` `<=` | size comparisons |
| `in` / `not in` | is present / is absent |

Note that `=` stores a value, while `==` asks a question.

**Indentation** (the spaces at the start of a line) is part of the program. It shows which lines belong to the loop or the `if`.

#### Worked example: total per day

By hand, you would keep a tally sheet. For each order, you find the line for its day, start a new line if there is none, and add the amount. The program does exactly that.

```python
rows = [
    {"order_id": 101, "day": "2026-03-01", "amount": 500},
    {"order_id": 102, "day": "2026-03-02", "amount": 400},
    {"order_id": 103, "day": "2026-03-01", "amount": 250},
    {"order_id": 104, "day": "2026-03-02", "amount": 100},
]

totals = {}                  # the empty tally sheet, made ONCE

for row in rows:             # visit every order
    day = row["day"]         # which tally line?
    amount = row["amount"]   # how much to add?
    if day not in totals:    # no line for this day yet?
        totals[day] = 0      # start one at zero
    totals[day] = totals[day] + amount   # add, for EVERY row
```

**Why each step is there:**

1. `totals = {}` sits before the loop so the tally survives from one pass to the next.
2. The `if` is needed because you cannot add to a total that does not exist.
3. The addition is indented under `for` but not under `if`, so it runs for new and existing days alike.

**Trace it:**

| Pass | `day` | `amount` | New day? | `totals` after the pass |
| --- | --- | --- | --- | --- |
| start |  |  |  | `{}` |
| 1 | 03-01 | 500 | yes | 03-01: 500 |
| 2 | 03-02 | 400 | yes | 03-01: 500, 03-02: 400 |
| 3 | 03-01 | 250 | no | 03-01: **750**, 03-02: 400 |
| 4 | 03-02 | 100 | no | 03-01: 750, 03-02: **500** |

(Days are shortened in the table; the real keys are the full text, such as `"2026-03-01"`.)

**Check:** 750 + 500 = 1,250, which equals 500 + 400 + 250 + 100.

#### The general shape

```mermaid
flowchart TD
    A["Make an empty dictionary, once"] --> B{"Another row?"}
    B -- "yes" --> C["Read the group and the amount"]
    C --> D{"Group already a key?"}
    D -- "no" --> E["Start that key at 0"]
    D -- "yes" --> F["Add the amount to that key"]
    E --> F
    F --> B
    B -- "no" --> G["Result is complete"]
```

You have met this result before. In SQL you asked for it like this:

```sql
SELECT day, SUM(amount) FROM orders GROUP BY day;
```

SQL states **what** you want. Your loop spells out **how** to build it. You can picture each dictionary key as one `GROUP BY` group, although a database may use a different method internally.

---

### Faded Example

Now total only the **paid** orders per day.

> [!question] Fill the four blanks, then give the final `totals`
>
> 
>
```python
rows = [
    {"order_id": 201, "day": "2026-03-03", "amount": 300, "status": "paid"},
    {"order_id": 202, "day": "2026-03-03", "amount": 150, "status": "cancelled"},
    {"order_id": 203, "day": "2026-03-04", "amount": 500, "status": "paid"},
    {"order_id": 204, "day": "2026-03-03", "amount": 200, "status": "paid"},
]

totals = ____                        # (1)
for row in rows:
    if row["status"] ____ "paid":    # (2)
        day = row["day"]
        if day ____ totals:          # (3)
            totals[day] = 0
        totals[day] = ____           # (4)
```

> [!check]- Answer & Why
>
> 1. `{}`: an empty dictionary, created before the loop so it is not wiped on each pass.
> 2. `==`: this is a question. A single `=` here is not allowed, and Python refuses to run the file.
> 3. `not in`: start at zero only the first time. With `in`, the first paid row would skip the setup and Python would stop with a `KeyError` (no such key).
> 4. `totals[day] + row["amount"]`: the old total plus this row.
>
> Final: `{"2026-03-03": 500, "2026-03-04": 500}`. Order 202 fails the outer test, so none of the indented lines run for it. This is the loop version of `WHERE status = 'paid'`.

---

### Boundary Conditions & Failure Modes

A program can finish without any error and still be wrong.

#### The tally is reset inside the loop

```python
for row in rows:
    totals = {}      # WRONG: a fresh sheet on every pass
```

With the rest of the worked example unchanged, only the last order survives: `{"2026-03-02": 100}`.

#### Numbers arrive as text

Suppose the system sending the data starts sending `"500"` instead of `500`. In the worked example, `0 + "500"` stops the program with a `TypeError` (the types do not fit). That is noisy but safe.

This variant looks equivalent. Here `else:` means "otherwise".

```python
if day not in totals:
    totals[day] = row["amount"]
else:
    totals[day] = totals[day] + row["amount"]
```

If every amount is text, `"500"` and `"250"` become `"500250"`, with **no error**. Starting from `0` protects you here.

#### One day, two spellings

`"2026-03-01"` and `"2026-3-1"` are different text, so they become two different keys. The day's sales are split across two lines.

#### Decimal money

`0.1 + 0.2` gives `0.30000000000000004`, because most decimals are stored only approximately. A common remedy is to store money as whole cents.

#### A copy that is only one level deep

```python
backup = rows.copy()
backup[0]["amount"] = 0   # rows[0]["amount"] is now 0 too
```

`.copy()` made a new list, but both lists still hold the **same row dictionaries**.

#### Counting rows is not checking values

If order 103 arrived as `2500` instead of `250`, there would still be four rows. A row count tells you how many records arrived, not whether their contents are right.

#### The same order arrives twice

The worked loop has no memory of which orders it has counted. If order 103 is in the list twice, March 1 shows 1,000 instead of 750. You will fix this below.

---

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening either key.

> [!question] Problem 1: build it from a blank page
>
> 
>
```python
payments = [
    {"paid_on": "2026-04-10", "value": 70},
    {"paid_on": "2026-04-11", "value": 40},
    {"paid_on": "2026-04-10", "value": -20},
    {"paid_on": "2026-04-11", "value": 60},
]
```
>
> Write a loop that builds `totals`: the sum per date of values **greater than 0**. Trace it and state the result.

> [!check]- Answer & Why
>
> 
>
```python
totals = {}
for payment in payments:
    if payment["value"] > 0:
        day = payment["paid_on"]
        if day not in totals:
            totals[day] = 0
        totals[day] = totals[day] + payment["value"]
```
>
> Result: `{"2026-04-10": 70, "2026-04-11": 100}`.
>
> The `-20` row is skipped because it fails the test. The key names changed (`paid_on`, `value`), but the shape is the same: empty result, visit each record, create the key if new, add.

> [!question] Problem 2 (new situation): a repeated delivery
>
> 
>
```python
rows = [
    {"order_id": 301, "day": "2026-05-01", "amount": 800},
    {"order_id": 302, "day": "2026-05-01", "amount": 200},
    {"order_id": 301, "day": "2026-05-01", "amount": 800},
    {"order_id": 303, "day": "2026-05-02", "amount": 350},
]
```
>
> Order 301 was sent twice.
>
> 1. What would the plain per-day loop report for May 1?
> 2. Change the loop so each `order_id` counts once. Hint: a list can remember what you have already handled.
> 3. Name one situation where your fix is not enough.

> [!check]- Answer & Why
>
> 1. **1,800**, although the true figure is 1,000.
> 2. 
>
   ```python
   totals = {}
   seen_ids = []                             # made once, before the loop
   for row in rows:
       if row["order_id"] not in seen_ids:   # not handled yet?
           seen_ids.append(row["order_id"])  # remember it
           day = row["day"]
           if day not in totals:
               totals[day] = 0
           totals[day] = totals[day] + row["amount"]
   ```
>
>    Result: `{"2026-05-01": 1000, "2026-05-02": 350}`. The test uses `order_id` because it identifies the order. Testing the amount would wrongly drop two different orders that cost the same.
> 3. Any one of these:
>    - `seen_ids` exists only while the program runs, so a later, separate run does not remember it.
>    - If the second copy carries a *corrected* amount, this loop keeps the old one.
>    - With very many orders, searching a growing list becomes slow.

---

### Retention Anchors

**Decision trigger:** "one result per group" means an empty dictionary, then a loop, then the group as the key.

**Invariant:** after each pass, `totals` is correct for exactly the rows handled so far. If a line of your trace breaks this, the bug is in that pass.

| Trap | What to remember |
| --- | --- |
| `b = a` on a list | One list, two names. Use `.copy()` for a new outer list. |
| Expecting a value to update itself | It changes only when a line assigns it again. |
| `=` versus `==` | Store versus ask. |
| `totals = {}` inside the loop | It erases your work on every pass. |
| `"500"` versus `500` | Text joins; numbers add. |
| "It ran, so it is right" | Check totals against values you worked out yourself. |

**Next unit:** you will package steps like this into reusable pieces, deal with errors, and run your program from a file.
