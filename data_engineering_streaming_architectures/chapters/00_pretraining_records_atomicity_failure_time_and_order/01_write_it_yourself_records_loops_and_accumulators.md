## Write It Yourself: Records, Loops, and Accumulators

### Advance Organizer

**Goal:** starting from a blank file, write a short program that adds up order amounts for each customer. You will also predict, on paper, what it remembers after each order.

**What you need already** (one-line refreshers):

- **Reading short Python:** code runs top to bottom, and indented lines belong to the line above that ends in `:`.
- **Running terminal commands:** you type a command, press Enter, and read what is printed back.

**When to use this procedure:** you have many items and want one running result for each label, such as a total per customer or per product.

**Picture it on paper first.** You have a stack of receipts and a blank notepad. For each receipt, you find the customer's name on the notepad (writing it with a 0 if it is new), then add the receipt's amount to it. The rest of this unit turns that habit into code.

> [!question] Entry Prediction  
> `totals["ana"]` means "the number filed under the label `ana` in `totals`". What does this program print?
>
> 
>
```python
orders = [
    {"customer": "ana", "amount": 30},
    {"customer": "ben", "amount": 20},
    {"customer": "ana", "amount": 50},
]

totals = {}
for order in orders:
    totals[order["customer"]] = order["amount"]

print(totals)
```
>
> Write your guess down before opening the answer.

> [!check]- Answer & Why  
> It prints `{'ana': 50, 'ben': 20}`. Ana spent 80, but her first order of 30 has vanished.
>
> `=` means **"put this value here, replacing whatever was there."** It never adds by itself. The label `totals` suggests adding, but Python does not act on names. No error appears, so the wrong number looks just as trustworthy as a right one.

### Conceptual Why + Worked Example

#### Idea 1: A record is a dictionary

A **record** is the set of facts about one thing, here one order. In Python you can hold it in a **dictionary**: a collection of labels, each pointing to a value.

```python
order = {"customer": "ana", "amount": 30}
```

| Term | Meaning | In this example |
| --- | --- | --- |
| **key** | the label you look something up by | `"customer"`, `"amount"` |
| **value** | what is stored under that label | `"ana"`, `30` |
| **field** | one labelled piece of a record (a key with its value) | the amount field |

`order["amount"]` gives back `30`. Quotes mark text, so `"ana"` is text and `30` is a number.

Many records go in a **list**, written with `[ ]`, which keeps items in order.

You will use dictionaries in two different roles:

- `order` describes **one order**. Its keys are field names.
- `totals` is your **notepad**. Its keys are customer names.

#### Idea 2: An accumulator loop

A **loop** (`for order in orders:`) runs the indented lines once for each record. An **accumulator** is something created *before* the loop that each pass updates, so it carries results forward. Here the accumulator is `totals`.

```mermaid
flowchart TD
    A["Start: totals = {}"] --> B{"Another record left?"}
    B -- yes --> C["Read name and amount from the record"]
    C --> D{"Is name already in totals?"}
    D -- no --> E["Create the entry: totals[name] = 0"]
    D -- yes --> F["totals[name] = totals[name] + amount"]
    E --> F
    F --> B
    B -- no --> G["Finished: hand back totals"]
```

The key line is `totals[name] = totals[name] + amount`. Python works out the **right side first** (old total plus new amount), then stores that result on the left. This is how the old total survives.

#### Idea 3: A function turns input into output

A **function** is a named set of steps. You give it an input and it hands back an output.

- `def total_per_customer(orders):` names the function and its input.
- `return totals` hands the result back to whoever asked.
- `total_per_customer(orders)` **calls** the function, which means "run it now with this input".

#### The complete worked example

Save this as `totals.py`:

```python
def total_per_customer(orders):          # input: a list of records
    totals = {}                          # empty notepad, made ONCE, before the loop
    for order in orders:                 # visit every record, one at a time
        name = order["customer"]         # whose total changes?
        amount = order["amount"]         # by how much?
        if name not in totals:           # first time seeing this customer?
            totals[name] = 0             # give them a starting point to add to
        totals[name] = totals[name] + amount   # old total + new amount
    return totals                        # AFTER the loop: all records are counted

orders = [
    {"customer": "ana", "amount": 30},
    {"customer": "ben", "amount": 20},
    {"customer": "ana", "amount": 50},
]

print(total_per_customer(orders))
```

Run it with `python3 totals.py` (on Windows, `python totals.py`). It prints:

```plaintext
{'ana': 80, 'ben': 20}
```

**Why the `if` is needed:** without it, the first pass asks for `totals["ana"]` before that entry exists, and Python stops with `KeyError: 'ana'`. You may also see `totals[name] += amount`, which is shorthand for the same addition.

#### Hand trace: what the notepad holds after each record

| Record | `name`, `amount` | Already in `totals`? | `totals` after this pass | Check: sum of totals |
| --- | --- | --- | --- | --- |
| start | none | none | `{}` | 0 |
| 1 | ana, 30 | no | `{"ana": 30}` | 30 |
| 2 | ben, 20 | no | `{"ana": 30, "ben": 20}` | 50 |
| 3 | ana, 50 | yes | `{"ana": 80, "ben": 20}` | 100 |

The last column is a test you can always apply: **the totals must add up to all the amounts seen so far.** The program in the Entry Prediction ends at 70 instead of 100, so it fails.

> [!question] Quick prediction: move one line  
> Suppose `return totals` is indented so that it sits *inside* the loop, level with `name = ...`. What gets printed?

> [!check]- Answer & Why  
> `{'ana': 30}`. `return` ends the function **immediately**. Inside the loop, it runs during the first pass, so records 2 and 3 are never visited. Indentation decides *when* a line runs.

#### Reading it is not yet writing it

You may have followed every line above. That shows you can **recognize** the steps when they are in front of you. Writing asks you to **produce** them with nothing to look at, which is a separate skill that needs its own practice. The next two sections remove the support in stages.

### Faded Example

#### Stage A: two missing lines

> [!question] Fill blanks (1) and (2), then trace
>
> 
>
```python
def total_per_customer(orders):
    totals = {}
    for order in orders:
        name = order["customer"]
        amount = order["amount"]
        if name not in totals:
            ________        # (1)
        ________            # (2)
    return totals
```
>
> Now write `totals` after each of these records:
>
> 1. cho, 15
> 2. ana, 40
> 3. cho, 5
> 4. cho, 10

> [!check]- Answer & Why  
> (1) `totals[name] = 0` creates the entry so there is something to add to.
>
> (2) `totals[name] = totals[name] + amount` adds to the old total. Line (2) sits level with the `if`, **not** inside it, because every record must be added, including a customer's first.
>
| After record | `totals` | Sum check |
| --- | --- | --- |
| 1 | `{"cho": 15}` | 15 |
| 2 | `{"cho": 15, "ana": 40}` | 55 |
| 3 | `{"cho": 20, "ana": 40}` | 60 |
| 4 | `{"cho": 30, "ana": 40}` | 70 |

#### Stage B: only the plan is left

> [!question] Write the code under each comment  
> Scroll so the worked example is off your screen.
>
> 
>
```python
def total_per_customer(orders):
    # 1. make an empty notepad
    # 2. visit each record
        # 3. pull out the name and the amount
        # 4. if the name is new, start it at zero
        # 5. add the amount to that name's total
    # 6. hand back the notepad
```

> [!check]- Answer & Why
>
> 
>
```python
def total_per_customer(orders):
    totals = {}
    for order in orders:
        name = order["customer"]
        amount = order["amount"]
        if name not in totals:
            totals[name] = 0
        totals[name] = totals[name] + amount
    return totals
```
>
> Check the **positions** as carefully as the words. `totals = {}` is before the loop, so it is not wiped on each pass. Steps 3 to 5 are inside the loop, so they happen for every record. `return` is after the loop, so it happens once, at the end.

### Boundary Conditions & Failure Modes

#### Where the method stops working

Your dictionary lives in **memory**, the computer's temporary working space. It belongs to one **process**, meaning one running program.

- The list `orders` grows with every **order**.
- The dictionary `totals` grows with every **new customer**.

The method works only while what you hold fits in the memory available to that one process. If it does not fit, the program may slow down badly or be stopped. When the program ends, `totals` is gone unless you saved it somewhere.

#### Where it breaks sooner

"Loud" means Python stops with an error. "Silent" means it finishes and may give a wrong answer.

| Situation | What happens | Loud or silent? | What to do |
| --- | --- | --- | --- |
| A record has no `amount` field | `KeyError: 'amount'` | Loud | Fix or check the input |
| Amount is text, `"20"` instead of `20` | `TypeError`, because a number and text cannot be added | Loud | Convert or reject it first |
| `"Ana"` and `"ana"` mean the same person | Two separate totals | **Silent** | Make spelling consistent first |
| One order appears twice by mistake | It is counted twice | **Silent** | The function cannot tell a repeat from a real second order |
| Amounts have decimals | `0.1 + 0.2` gives `0.30000000000000004` | **Silent** | For money, store whole cents (`1050` for 10.50) |
| The list is empty | Returns `{}` | Correct behavior | Nothing |

The decimal surprise happens because Python's ordinary decimal numbers are stored as close approximations.

### Exit Check (Unassisted Problem & Transfer)

Use a **new blank file**, with no copying and no scrolling up. If you peek, finish reading, take a break, and try again from blank.

> [!question] Unassisted problem
>
> 1. Write `total_per_customer(orders)`. Each record has the fields `customer` and `amount`.
> 2. **Before running it**, write `totals` on paper after each of these records: (dee, 12), (eli, 7), (dee, 8), (fay, 5), (eli, 3), (dee, 10).
> 3. Run it and compare the printed result with your last line.

> [!check]- Answer & Why
>
> 
>
```python
def total_per_customer(orders):
    totals = {}
    for order in orders:
        name = order["customer"]
        amount = order["amount"]
        if name not in totals:
            totals[name] = 0
        totals[name] = totals[name] + amount
    return totals

orders = [
    {"customer": "dee", "amount": 12},
    {"customer": "eli", "amount": 7},
    {"customer": "dee", "amount": 8},
    {"customer": "fay", "amount": 5},
    {"customer": "eli", "amount": 3},
    {"customer": "dee", "amount": 10},
]

print(total_per_customer(orders))
```
>
| After record | `totals` | Sum check |
| --- | --- | --- |
| 1 | `{"dee": 12}` | 12 |
| 2 | `{"dee": 12, "eli": 7}` | 19 |
| 3 | `{"dee": 20, "eli": 7}` | 27 |
| 4 | `{"dee": 20, "eli": 7, "fay": 5}` | 32 |
| 5 | `{"dee": 20, "eli": 10, "fay": 5}` | 35 |
| 6 | `{"dee": 30, "eli": 10, "fay": 5}` | 45 |
>
> You pass if your code gives the last line **and** your paper trace matches every row. If only the final row matches, practise tracing again, since tracing is how you find the pass where a bug first appears.

> [!question] Transfer: a new kind of accumulator  
> Write `highest_per_sensor(readings)`, which returns the **highest** temperature for each sensor. Trace it on these records:
>
> 1. freezer, -18
> 2. porch, 24
> 3. freezer, -15
> 4. freezer, -20
> 5. porch, 21
>
> Each record has the fields `sensor` and `temp`. Think carefully about what a sensor's starting value should be.

> [!check]- Answer & Why
>
> 
>
```python
def highest_per_sensor(readings):
    highest = {}
    for reading in readings:
        sensor = reading["sensor"]
        temp = reading["temp"]
        if sensor not in highest:
            highest[sensor] = temp      # start from the first real reading
        if temp > highest[sensor]:
            highest[sensor] = temp      # replace only when the new one is higher
    return highest
```
>
| After record | `highest` |
| --- | --- |
| 1 | `{"freezer": -18}` |
| 2 | `{"freezer": -18, "porch": 24}` |
| 3 | `{"freezer": -15, "porch": 24}` |
| 4 | `{"freezer": -15, "porch": 24}` |
| 5 | `{"freezer": -15, "porch": 24}` |
>
> - **Why not start at 0?** Every freezer reading is below 0, so none would beat it. You would report 0, a temperature that was never measured.
> - **Why is replacing correct here?** You want to keep one winning value, not a sum. The replacement happens only under a condition.
> - **What stayed the same?** Empty dictionary, loop, read the fields, handle the first sighting, update, return. Only the **starting value and update rule** changed.
> - The sum check does not apply here. Instead, each result must be an actual reading from that sensor, with no reading higher than it.

### Retention Anchors

**Decision trigger:** "I need one running result **for each** label" means: use a dictionary as an accumulator.

**The shape to rebuild from memory:**

1. Make an empty dictionary **before** the loop.
2. For each record, read the label and the value.
3. If the label is new, give it a sensible start.
4. Update using the old result and the new value.
5. Return **after** the loop.

**Invariant** (something that stays true after every pass), for totals: the sum of the dictionary's values equals the sum of the amounts processed so far.

| Error trap | Symptom | Cause |
| --- | --- | --- |
| `totals[name] = amount` | Only each customer's last amount | Overwrites instead of adding |
| `totals = {}` inside the loop | Only the final record survives | Notepad wiped on every pass |
| `return` inside the loop | Only the first record counted | Function ends too early |
| No first-time check | `KeyError` | Reading an entry that does not exist yet |

**Spaced practice:** tomorrow, and again in a few days, rewrite the function from a blank file and trace three records you make up.
