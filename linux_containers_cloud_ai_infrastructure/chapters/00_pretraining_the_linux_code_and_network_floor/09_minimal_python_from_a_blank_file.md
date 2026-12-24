## Minimal Python from a Blank File

### Advance Organizer

**Goal.** Starting from an empty file, write a program that turns a list of text records into clean data, survives bad input, and whose variable values you can predict before you run it.

**What you already have**

- **Shell Scripts from a Blank File (ch00.it05):** you wrote scripts with variables, conditionals, loops, and strict mode so that failures do not pass silently.
- **Audit-level code reading:** you can follow code line by line. Here you produce it.

**When this procedure applies.** Use it when a job needs structured data (several fields per record), calculations, or careful rejection of bad records. For simply chaining existing commands, a shell script is still the shorter tool.

**Running a file.** Python is a programming language, and `python3` is the program that reads your file and carries it out, top to bottom: `python3 report.py`.

| Idea | Bash | Python |
| --- | --- | --- |
| Store a value under a name | `count=3` (no spaces) | `count = 3` |
| Use it | `"$count"` | `count` |
| Open and close a block | `then … fi`, `do … done` | a line ending in `:`, then lines shifted right |
| Failure | nonzero exit status; script continues unless strict mode stops it | an *exception*; program stops unless you handle it |

A **block** is a group of lines controlled by the line above it. In Python, the block is the lines that start with 4 extra spaces, and it ends when those spaces go away. Getting this wrong either raises `IndentationError` or silently changes which lines repeat.

> [!question] Entry Prediction  
> `int("42")` turns the text `"42"` into the whole number 42. `.append(x)` adds `x` to the end of a list (an ordered collection of values).
>
> 
>
```python
today = [40, 55]
yesterday = today
today.append(90)
print(yesterday)
print(int("n/a"))
print("done")
```
>
> Write down every line of output, whether `done` appears, and the exit status.

> [!check]- Answer & Why  
> Output is `[40, 55, 90]`, followed by an error report ending in `ValueError`. `done` never appears, and the exit status is 1.
>
> - `yesterday = today` did **not** copy the list. Both names refer to one list, so a change made through either name is visible through both.
> - `"n/a"` is not a number, so `int` raises an exception. Nothing handled it, so the program stopped at that line.
>
> If you predicted `[40, 55]`, the next section targets exactly that model.

---

### Conceptual Why + Worked Example

#### Step A: Lists, dictionaries, and loops

A **list** holds values in order, and you pick one by position, counting from 0. A **dictionary** holds values under labels called **keys**, and you pick one by key. One record is naturally a dictionary; many records are a list.

```python
hosts = ["web-1", "db-1"]               # list
disk = {"host": "web-1", "pct": 42}     # dictionary

print(hosts[0])       # web-1
print(len(hosts))     # 2  (len = how many items)
print(disk["pct"])    # 42

total = 0
for n in [5, 7, 8]:   # run the block once per item
    total = total + n
print(total)          # 20
```

Trace a loop with one row per pass:

| Pass | `n` | `total` after the pass |
| --- | --- | --- |
| 1 | 5 | 5 |
| 2 | 7 | 12 |
| 3 | 8 | 20 |

Asking for something that is not there is an error: `hosts[2]` raises `IndexError`, and `disk["mount"]` raises `KeyError`.

#### Step B: A name is a label, not a box

This refutes the misconception **"assigning a list to a second name makes a copy."**

```python
a = [1, 2]
b = a           # second label on the SAME list
c = list(a)     # builds a NEW list with the same items
a.append(3)

print(a)        # [1, 2, 3]
print(b)        # [1, 2, 3]
print(c)        # [1, 2]
```

```mermaid
flowchart LR
    a(["name a"]) --> L1["one list: 1, 2, 3"]
    b(["name b"]) --> L1
    c(["name c"]) --> L2["another list: 1, 2"]
```

There are two different operations to keep apart:

| Operation | Example | Effect on other names |
| --- | --- | --- |
| **Change** the object | `a.append(3)`, `a[0] = 9`, `d["pct"] = 5` | Every name on that object sees it |
| **Re-point** the name | `a = [9]` | None; only `a` moves |

Numbers and text cannot be changed in place. After `m = 5`, `n = m`, `m = m + 1`, the name `n` still refers to 5, because `+` produced a new number and re-pointed `m`.

#### Step C: Functions and return values

A **function** is a named block you can run many times. The names in its parentheses (**parameters**) receive the values you pass in. `return` ends the function and hands one value back to the caller.

```python
def percent(used, total):
    result = used * 100 // total   # // divides and drops the fraction
    return result

p = percent(45, 60)                # p is 75
```

$$
\left\lfloor \frac{45 \times 100}{60} \right\rfloor = 75
$$

The brackets $\lfloor\ \rfloor$ mean "round down to a whole number."

**Misconception: "printing a value returns it."** `print` only shows text. A function with no `return` hands back `None`, Python's value for "nothing".

```python
def show(used, total):
    print(used * 100 // total)

x = show(45, 60)    # screen shows 75
print(x)            # None
```

Return values from functions so that other code can use them. Print at the edge of the program.

Passing a list into a function does not copy it either:

```python
def mark(items):
    items.append("seen")

mine = []
mark(mine)
print(mine)         # ['seen']
```

#### Step D: Exceptions

An **exception** is Python's signal that an operation cannot continue. It abandons the current line, then leaves each function in turn until it reaches a matching `except`. If none matches, the program prints a **traceback** (the chain of lines that led to the failure) to file descriptor 2 and exits with status 1.

```python
try:
    print(100 // 0)
    print("A")
except ZeroDivisionError:
    print("B")
print("C")
```

The output is `B` then `C`. `A` is skipped because the rest of the `try` block is abandoned. `C` runs because the exception was handled.

| Exception | Typical cause |
| --- | --- |
| `ValueError` | Right kind of input, unusable content: `int("n/a")` |
| `ZeroDivisionError` | Dividing by 0 |
| `KeyError` | Missing dictionary key |
| `IndexError` | List position that does not exist |

You can signal your own failure with `raise ValueError("reason")`.

#### Step E: The blank-file procedure

1. **Write sample input and expected output by hand**, including bad lines. *Why:* this defines "correct" before any code exists.
2. **Write a function for one record** that returns a dictionary or raises. *Why:* one record is easy to trace and test.
3. **Loop over the records, with `try` inside the loop.** *Why:* one bad record must cost only that record.
4. **Keep good and bad results separate.** *Why:* rejected input must remain visible.
5. **Report, then set the exit status.** *Why:* a shell script calling yours decides success from that status, as in ch00.it05.
6. **Predict, then run.** *Why:* a mismatch locates the gap in your model.

#### Complete worked program: `report.py`

Each record is `host,used,total` for a disk.

```python
import sys                      # load the module (ready-made toolbox) for system features

LINES = [                       # sample input; capitals mean "I do not plan to change this"
    "web-1,45,60",
    "db-1,n/a,100",
    "cache-1,9,10",
    "tmp-1,3,0",
    "log-1,7",
]

def parse_record(line):         # ONE record in, one dictionary out
    parts = line.split(",")     # "a,b,c" becomes ["a", "b", "c"]
    if len(parts) != 3:         # != means "not equal"
        raise ValueError("expected 3 fields")   # check before using parts[2]
    used = int(parts[1])        # may raise ValueError by itself
    total = int(parts[2])
    if total <= 0:              # reject before dividing
        raise ValueError("total must be positive")
    return {"host": parts[0], "pct": used * 100 // total}

def transform(lines):
    good = []                   # new empty lists on every call
    bad = []
    for line in lines:
        try:                    # protects exactly one record
            good.append(parse_record(line))     # append is skipped if parsing raises
        except ValueError as err:               # err is the exception itself
            bad.append({"line": line, "reason": str(err)})   # str() gives its message
    return {"good": good, "bad": bad}

result = transform(LINES)       # execution of the work starts here

for record in result["good"]:
    # f"..." is text where {name} is replaced by that value
    print(f"{record['host']} {record['pct']}%")

for item in result["bad"]:
    print(f"BAD {item['line']}: {item['reason']}", file=sys.stderr)  # descriptor 2

if len(result["bad"]) > 0:
    sys.exit(1)                 # tell the caller that something was rejected
```

Lines inside `def` do not run when Python first reads them. They run when the function is **called**, here by `transform(LINES)`.

```mermaid
flowchart TD
    A["transform: enter try for one line"] --> B["call parse_record"]
    B -->|"all checks pass"| C["return a dictionary"]
    C --> D["append to good"]
    B -->|"int or raise signals ValueError"| E["leave parse_record at once"]
    E --> F["except block: append to bad"]
    D --> G["next line"]
    F --> G
```

**Trace (cover the last three columns and predict them first):**

| Line | What happens | `len(good)` | `len(bad)` |
| --- | --- | --- | --- |
| `web-1,45,60` | returns `pct` 75 | 1 | 0 |
| `db-1,n/a,100` | `int("n/a")` raises | 1 | 1 |
| `cache-1,9,10` | returns `pct` 90 | 2 | 1 |
| `tmp-1,3,0` | our `raise`: total | 2 | 2 |
| `log-1,7` | our `raise`: field count | 2 | 3 |

**Result**

```text
web-1 75%
cache-1 90%
BAD db-1,n/a,100: invalid literal for int() with base 10: 'n/a'
BAD tmp-1,3,0: total must be positive
BAD log-1,7: expected 3 fields
```

`echo $?` then shows `1`.

#### Variation: read records from a pipe or file

`sys.stdin` is file descriptor 0, and looping over it gives one line at a time. Each line keeps its trailing newline, so remove it with `.strip()`, which trims whitespace from both ends.

```python
for line in sys.stdin:
    line = line.strip()
    print(f"got [{line}]")
```

This works with both `python3 x.py < disks.txt` and `cat disks.txt | python3 x.py`.

---

### Faded Example

Each record is `service,http_status`. Return the names with status 400 or higher, and keep unreadable lines. Fill blanks 1–5, write step 6, and predict the printed line before opening the key.

> [!question] Fill the blanks
>
> 
>
```python
import sys

LINES = ["api,200", "auth,503", "search,ok", "billing"]

def parse_check(line):
    parts = line.split(",")
    if len(parts) != 2:
        __1__ ValueError("expected 2 fields")
    code = __2__(parts[1])
    __3__ {"name": parts[0], "code": code}

def failing_names(lines):
    failing = []
    bad = []
    for line in lines:
        try:
            check = parse_check(line)
            if check["code"] >= 400:
                failing.__4__(check["name"])
        __5__ ValueError:
            bad.append(line)
    return {"failing": failing, "bad": bad}

result = failing_names(LINES)
print(result)
# 6: exit with status 1 if anything is failing OR unreadable
```

> [!check]- Answer & Why
>
> 1. `raise`: signals a failure that `int` would not detect. Without the check, `billing` would cause `IndexError` at `parts[1]`, which `except ValueError` does not catch.
> 2. `int`: the status arrives as text and must be a number before `>= 400` can compare it.
> 3. `return`: hands the dictionary to the caller. With `print` here, `check` would be `None`.
> 4. `append`: adds the name to the existing list.
> 5. `except`: handles the failure inside the loop, so later lines still run.
> 6. 
>
   ```python
   if len(result["failing"]) > 0 or len(result["bad"]) > 0:
       sys.exit(1)
   ```
>
>    `or` is true when either side is true.
>
> Printed line: `{'failing': ['auth'], 'bad': ['search,ok', 'billing']}`. Exit status: 1.

---

### Boundary Conditions & Failure Modes

**1. `try` in the wrong place.** If `try` wraps the whole `for` loop, the first bad record jumps out of the loop and every later record is lost.

**2. Catching too much.** `except Exception:` catches nearly every error, including your own mistakes. If you type `prats[1]` instead of `parts[1]`, every record is reported as "bad input" and the real bug is hidden. Catch the exceptions you expect, such as `ValueError`.

**3. Exceptions do not undo earlier changes.** If a function appends to a list and then raises, the appended item stays. Do all checks first, then change data.

**4. `list(a)` is only a shallow copy.** It makes a new outer list, but the items inside are still shared.

```python
a = [{"pct": 40}]
c = list(a)
c[0]["pct"] = 99
print(a[0]["pct"])   # 99
```

To protect the originals, build new dictionaries for the output.

**5. Removing from a list while looping over it skips items.**

```python
nums = [1, 2, 2, 3]
for n in nums:
    if n == 2:       # == compares; = assigns
        nums.remove(n)
print(nums)          # [1, 2, 3]
```

After the first removal, the second `2` slides into an already visited position. Build a new list of the items you want to keep instead.

**6. Parsing is not validating.** `int("-5")` succeeds, so `web-1,-5,60` produces `-9` percent. You must write the rule that rejects it.

**7. Where this recipe stops working**

- `split(",")` breaks when a field itself contains a comma, such as `"Santos, Ana",1000`. Use Python's `csv` module for that format.
- Lists keep every record in memory. For huge inputs, resident memory grows and the kernel OOM killer may end the process. Handle and print each record as it arrives instead.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write `users.py` from a blank file  
> Do not look back at the examples. Create the input:
>
> 
>
```bash
printf 'root,0\nana,1000\nguest,abc\ntoor,0\nsvc,-1\n' > users.txt
```
>
> Requirements:
>
> - Read `name,uid` records from standard input.
> - A function handles one record and returns a dictionary.
> - Reject a wrong field count, a non-number UID, and a negative UID. Write `BAD <line>: <reason>` to standard error.
> - For each good record print `ROOT <name>` if the UID is 0, otherwise `user <name>`.
> - Exit 1 if any record was rejected, otherwise 0.
>
> Before running, write down the expected standard output, standard error, exit status, and the number of good records after the third line. Then run:
>
> 
>
```bash
python3 users.py < users.txt > ok.txt 2> bad.txt; echo $?
```

> [!check]- Answer & Why
>
> 
>
```python
import sys

def parse_user(line):
    parts = line.split(",")
    if len(parts) != 2:
        raise ValueError("expected 2 fields")
    uid = int(parts[1])
    if uid < 0:
        raise ValueError("uid must not be negative")
    return {"name": parts[0], "uid": uid}

good = []
bad_count = 0
for line in sys.stdin:
    line = line.strip()
    try:
        good.append(parse_user(line))
    except ValueError as err:
        bad_count = bad_count + 1
        print(f"BAD {line}: {err}", file=sys.stderr)

for user in good:
    if user["uid"] == 0:
        print(f"ROOT {user['name']}")
    else:
        print(f"user {user['name']}")

if bad_count > 0:
    sys.exit(1)
```
>
> `ok.txt`:
>
> 
>
```text
ROOT root
user ana
ROOT toor
```
>
> `bad.txt`:
>
> 
>
```text
BAD guest,abc: invalid literal for int() with base 10: 'abc'
BAD svc,-1: uid must not be negative
```
>
> Exit status is 1. After the third line `len(good)` is 2, because `guest,abc` raised before `append` could run.
>
> **Why `toor` is `ROOT`:** the kernel identifies root by UID 0, not by the name. **Why `strip` comes first:** without it, each rejected line would carry a newline into your message.
>
> **Pass condition:** both files and the status match, the `try` is inside the loop, and you did not use a catch-all `except`.

> [!question] Problem 2 (transfer): a "what-if" plan  
> `list.remove(x)` deletes the first item equal to `x` and raises `ValueError` if there is none. This function should *plan* the removal of a server without touching the live list.
>
> 
>
```python
def drain(servers, name):
    planned = servers
    planned.remove(name)
    return planned

live = ["web-1", "web-2", "web-3"]
plan = drain(live, "web-2")
print(live)
print(plan)
drain(live, "web-9")
print("done")
```
>
> Predict the output and exit status. Then repair `drain` so that `live` is never changed and an unknown name returns an unchanged plan.

> [!check]- Answer & Why  
> Both prints show `['web-1', 'web-3']`. Then `drain(live, "web-9")` raises an unhandled `ValueError`, `done` is not printed, and the exit status is 1.
>
> `servers`, `planned`, `live`, and `plan` are four names on **one** list. A function call and a `return` do not copy it.
>
> 
>
```python
def drain(servers, name):
    planned = list(servers)   # new list, so live is safe
    if name in planned:       # "in" asks whether the item is present
        planned.remove(name)
    return planned
```
>
> A shallow copy is enough here because the items are text, which cannot be changed in place.

---

### Retention Anchors

**Decision triggers**

| When you need… | Reach for… |
| --- | --- |
| Items in order | list |
| Named fields of one record | dictionary |
| The same work on every item | `for` loop |
| A reusable step with a result | function with `return` |
| To reject unusable input | `raise ValueError(...)` |
| To survive one bad record | `try`/`except` inside the loop |

**Invariants**

- `b = a` never copies. It adds a name to the same object.
- A function without `return` gives back `None`.
- An unhandled exception stops the program with a nonzero exit status.
- When a line raises, the rest of that `try` block does not run.

**Error traps**

- `=` assigns, `==` compares.
- Positions start at 0.
- A missing `:` or wrong leading spaces break or change a block.
- A catch-all `except` disguises your bugs as bad input.
- A changed list is changed for everyone holding it.

**Blank-file recall:** sample → one-record function → loop with `try` → good and bad → report and exit status → predict, then run.
