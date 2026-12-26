## Functions, Errors and Running a Script

### Advance Organizer

**The broken incident.** A script records the day's payments. One record has a misspelled label, so the script stops partway. Someone fixes the record and runs the step again. It finishes cleanly, but the books now show 1,800 pesos when customers paid only 1,000.

**Goal.** Write a function in a blank file, run it, and say exactly what had already happened when an error stopped it.

**Refresher (ch00.it05).** Python keeps values in variables, groups them in lists and dictionaries, and uses loops and conditionals to repeat or choose steps.

**When this applies.** Use it whenever you give a set of steps a name so you can reuse it, and whenever a script stops before reaching its end.

Two terms come up throughout. A **script** is a text file of Python instructions. A **terminal** is a program where you type commands to your computer. This unit assumes Python 3 is already installed.

### Entry Prediction

> [!question] What is in `ledger` at the end?  
> `def` creates a named block of steps. `try` and `except` mean "attempt this, and if this kind of error happens, do that instead." A `KeyError` means a dictionary was asked for a key it does not have.
>
> 
>
```python
ledger = []

def record(payments):
    for payment in payments:
        ledger.append(payment["amount"])
        print("recorded", payment["id"])

payments = [
    {"id": 1, "amount": 500},
    {"id": 2, "amount": 300},
    {"id": 3, "amont": 200},
]

try:
    record(payments)
except KeyError:
    print("problem found, fixing and retrying")
    payments[2] = {"id": 3, "amount": 200}
    record(payments)

print(ledger)
```

> [!check]- Answer & Why  
> The last line prints `[500, 300, 500, 300, 200]`, which totals 1,800 pesos instead of 1,000.
>
> The first attempt added 500 and 300, then failed on the third record. The error did **not** remove those two entries. The retry started again from the first record and added them a second time.

### Conceptual Why + Worked Example

#### Step 1: A function takes inputs and hands back a result

Start with a concrete task: take a bill amount, add a fee, and hand back the total.

```python
def add_fee(amount, fee):      # names the steps and their inputs
    total = amount + fee       # does the work
    return total               # hands the result back to the caller

bill = add_fee(500, 20)        # runs the steps with 500 and 20
print(bill)                    # shows 520
```

| Term | Meaning | In this example |
| --- | --- | --- |
| Function | A named block of steps | `add_fee` |
| Parameter | A name waiting for an input | `amount`, `fee` |
| Argument | The actual input you pass | `500`, `20` |
| Call | Running the function | `add_fee(500, 20)` |
| Return value | What the call hands back | `520` |

Three rules let you predict what a function does:

1. `def` only **creates** the function. The indented steps run when you **call** it.
2. `return` ends the call immediately and hands back a value. `print` only shows text on screen. A function that reaches its end without `return` hands back `None`, Python's "no value."
3. When you pass in a list or dictionary, the function works on **that same object**, not a copy.

Rule 3 matters when something fails:

```python
def add_entry(book, amount):
    book.append(amount)        # changes the caller's list

daily = []
add_entry(daily, 500)
print(daily)                   # shows [500]
```

#### Step 2: Run a script from a terminal

1. In a plain text editor, create a file named `receipts.py` and **save** it.
2. Open a terminal (PowerShell or Terminal on Windows, Terminal on macOS or Linux).
3. Move to the file's folder with `cd`, which means "change directory" (directory is another word for folder). For example: `cd Documents/practice`
4. Run `python receipts.py`. On your computer the command may be `python3` (common on macOS and Linux) or `py` (Windows).

Python handles your file in two phases, and this decides what can have happened:

| Phase | What Python does | If something is wrong here |
| --- | --- | --- |
| Reading | Checks the whole file's punctuation and indentation | `SyntaxError`, and **no line runs** |
| Running | Carries out statements from top to bottom | Earlier statements **have already happened** |

#### Step 3: Stop midway and trace it

An **exception** is Python's signal that it cannot complete an operation. Put this in `receipts.py`. The third payment has no amount.

```python
receipts = []                                  # outlives each function call

def issue_receipts(payments):
    total = 0                                  # exists only during this call
    for payment in payments:
        amount = payment["amount"]             # risky step comes first
        receipts.append(payment["id"])         # change only after it succeeds
        total = total + amount
        print("receipt for", payment["id"])
    return total

payments = [
    {"id": 101, "amount": 500},
    {"id": 102, "amount": 300},
    {"id": 103},
    {"id": 104, "amount": 200},
]

print("start")
day_total = issue_receipts(payments)
print("day total", day_total)
```

The terminal shows this (file path shortened; your version may add `^` markers):

```text
start
receipt for 101
receipt for 102
Traceback (most recent call last):
  File "receipts.py", line 20, in <module>
    day_total = issue_receipts(payments)
  File "receipts.py", line 6, in issue_receipts
    amount = payment["amount"]
KeyError: 'amount'
```

A **traceback** is the error report. Read it from the bottom: **what** went wrong (`KeyError: 'amount'`), then **where** (line 6), then **who called that** (line 20; `<module>` means the script's top level).

| Payment | Line 6 | `receipts` afterwards | `total` afterwards |
| --- | --- | --- | --- |
| 101 | succeeds | `[101]` | 500 |
| 102 | succeeds | `[101, 102]` | 800 |
| 103 | **raises `KeyError`** | `[101, 102]` | 800, then discarded |
| 104 | never reached | unchanged | none |

The function never returned, so `day_total` was never created. But the two receipt lines were printed, and `receipts` had already changed.

This differs from ROLLBACK. An exception in ordinary Python **does not undo earlier work**. The list lasts only while the script runs, but real effects such as a saved record or a sent message would remain.

#### Step 4: Catch an error you can name

Replace the last three lines of the script with:

```python
print("start")
try:
    day_total = issue_receipts(payments)
    print("day total", day_total)              # skipped if the call fails
except KeyError as error:                      # handles only this kind
    print("stopped: missing key", error)
    print("already issued:", receipts)         # report the half-done state
print("end")
```

Output:

```text
start
receipt for 101
receipt for 102
stopped: missing key 'amount'
already issued: [101, 102]
end
```

Catching the error did not repair record 103 or resume the loop. It chose what happens **next**.

```mermaid
flowchart TD
    A["Run the next statement in try"] --> B{"Exception raised?"}
    B -- "No, more statements" --> A
    B -- "No, block finished" --> E["Continue after try/except"]
    B -- "Yes" --> C{"Does except name this kind?"}
    C -- "Yes" --> D["Skip rest of try, run except block.<br/>Earlier changes remain"]
    D --> E
    C -- "No" --> F["Pass error up to the caller.<br/>If nobody catches it, script stops.<br/>Earlier changes remain"]
```

If you can report a problem but cannot fix it, write `raise` on its own line at the end of the `except` block. It passes the same error onward, so the script still stops visibly.

#### The tempting shortcut: catch everything

```python
payments = [{"amount": 500}, {"amount": "300"}, {"amount": 200}]
total = 0
for payment in payments:
    try:
        total = total + payment["amount"]
    except Exception:          # catches almost any error
        pass                   # "do nothing"
print("done, total", total)
```

This prints `done, total 700`. The true total is 1,000. The `"300"` is text, adding it failed, and the script hid the failure. Code that keeps going is not automatically reliable.

**Catch a specific error only when you have a specific action for it, and leave a visible record.**

### Faded Example

> [!question] Fill the three blanks  
> Skipping a bad record can be acceptable if you **record what you skipped**. Complete this script so that it totals the valid amounts and lists the ids of records with no amount.
>
> 
>
```python
def total_payments(payments):
    total = 0
    rejected = []
    for payment in payments:
        try:
            total = total + payment["amount"]
        except ________:
            rejected.append(________)
    ________ {"total": total, "rejected": rejected}

rows = [
    {"id": 1, "amount": 250},
    {"id": 2},
    {"id": 3, "amount": 150},
]
print(total_payments(rows))
```
>
> Then predict: what happens if record 3 holds `"150"` as text?

> [!check]- Answer & Why  
> The blanks are `KeyError`, `payment["id"]` and `return`. The output is `{'total': 400, 'rejected': [2]}`.
>
> - `KeyError` names the one problem you planned for.
> - Saving the id means the skipped record can be found and fixed.
> - `return` sits outside the loop, so it runs after every record is processed. Inside the loop, it would end the call too early.
>
> With `"150"`, a `TypeError` is raised. Your `except` does not name it, so the script stops. That is useful: you have not decided what text amounts should mean.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Missing colon or bracket | Nothing in the script runs | Fix the syntax and rerun |
| Function defined but never called | Its steps never run | Add the call |
| Call placed above its `def` | `NameError` at that line; earlier lines have run | Define first, then call |
| Amount is 30 but should be 300 | No exception at all | Add an explicit check; `try` cannot detect a plausible wrong value |
| File edited but not saved | The old saved version runs | Save, then run |
| `python receipts.py` typed at the `>>>` prompt | `SyntaxError`, because you are already inside Python | Type `exit()`, then run it in the terminal |
| You press Ctrl+C while it runs | The script is interrupted; earlier effects remain | Check what was completed before rerunning |

> [!question] Order inside the loop  
> In `receipts.py`, suppose you swap the `amount = ...` line with the `receipts.append(...)` line. What does `receipts` hold after the failure?

> [!check]- Answer & Why  
> It holds `[101, 102, 103]`. Payment 103 gets a receipt entry, but no amount is added and no receipt line is printed. One item is now half-processed. Where possible, do the steps that can fail **before** the steps that change things.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Write it from a blank file  
> Create `stock.py` without copying the examples.
>
> - Start with `stock = {"pen": 10, "pad": 5}`.
> - Sales, in order: 2 of `"pen"`, 1 of `"ink"`, 3 of `"pad"`. Store them as a list of dictionaries with keys `item` and `qty`.
> - Write `apply_sales(stock, sales)`. It subtracts each quantity from stock and returns the number of sales applied.
> - Call it inside `try`. On `KeyError`, print the unknown item. After the `try`/`except`, print `stock`.
>
> Predict the output, then run it.

> [!check]- Answer & Why
>
> 
>
```python
def apply_sales(stock, sales):
    applied = 0
    for sale in sales:
        item = sale["item"]
        stock[item] = stock[item] - sale["qty"]
        applied = applied + 1
    return applied

stock = {"pen": 10, "pad": 5}
sales = [
    {"item": "pen", "qty": 2},
    {"item": "ink", "qty": 1},
    {"item": "pad", "qty": 3},
]

try:
    count = apply_sales(stock, sales)
    print("applied", count)
except KeyError as error:
    print("unknown item", error)
print(stock)
```
>
> Output:
>
> 
>
```text
unknown item 'ink'
{'pen': 8, 'pad': 5}
```
>
> The pen sale had already changed the dictionary. Reading `stock["ink"]` failed before anything was stored for ink. The pad sale was never reached, and no count was returned.

> [!question] 2. Transfer: the helpful retry  
> A colleague adds these two lines at the end of your `except` block:
>
> 
>
```python
    stock["ink"] = 4
    apply_sales(stock, sales)
```
>
> What is the final stock? What should it be, given 4 units of ink before any sales? How would you prevent the difference?

> [!check]- Answer & Why  
> The script prints `{'pen': 6, 'pad': 2, 'ink': 3}`. It should be `{'pen': 8, 'pad': 2, 'ink': 3}`. The pen sale was applied twice.
>
> For this failure, check every item **before changing anything**:
>
> 
>
```python
def apply_sales(stock, sales):
    for sale in sales:
        if sale["item"] not in stock:
            print("unknown item", sale["item"])
            return 0
    for sale in sales:
        stock[sale["item"]] = stock[sale["item"]] - sale["qty"]
    return len(sales)          # len gives the number of entries
```
>
> After adding ink to stock, a retry is safe here because the rejected attempt changed nothing. This guard is limited: a record with no `qty` could still stop the second loop midway. Running a successful call twice would also subtract twice.

### Retention Anchors

**Decision triggers**

- You will reuse a set of steps: write a function, and `return` what the caller needs.
- A script stopped: read the traceback from the bottom, then list what had already changed.
- You want to write `except`: name the error and state what you will do about it.
- You want to retry: ask what happens to the items that already succeeded.

**Invariants**

- A syntax error means nothing in your script ran.
- An exception skips the steps after it. It does not undo the steps before it.
- Catching an exception chooses what happens next. It does not repair the data.

**Error traps**

- "It caught everything, so it is reliable." It may be silently dropping records.
- "It crashed, so nothing happened." Part of the work may already be done.
- "The rerun finished without errors, so the result is right." It may contain duplicates.

**Next:** ch00.it07, Python Meets the Database.
