## Blank-File Build: Log Summarizer

### Advance Organizer

**Goal.** Starting from an empty file, a written description of the task and a few lines of sample data, you will write a script that reads a log, adds things up and prints a report.

**Prerequisite refreshers**

- **Comprehensions:** `{k: v * 2 for k, v in d.items()}` builds a new dictionary in one expression, where `.items()` hands out the key-value pairs.
- **Tracebacks and `assert`:** read a traceback from the bottom up, and use `assert` to state what must be true so that Python stops if it isn't.

You also reuse the count-by-key pattern `d[k] = d.get(k, 0) + 1`, and the blank-file habit of writing from memory and then running.

**Words used in this unit**

| Word | Meaning here | Example |
| --- | --- | --- |
| spec | the written description of what the script must do | "count the lines per level" |
| log | a text file where a program writes one event per line | `app.log` |
| parse | turn raw text into values you can compute with | `"120"` becomes `120` |
| record | the parsed values from one line | `("INFO", "auth", 120)` |
| aggregate | combine many records into totals | 4 INFO lines |
| newline, `\n` | the invisible character that ends a line | `"hello\n"` |

**When this procedure applies:** the data is a text file, each line stands on its own, and the report needs only running totals.

---

### Entry Prediction

> [!question] Predict before running  
> A file `tiny.log` holds these two lines, and each line ends with a newline:
>
> 
>
```text
INFO auth 120
ERROR auth 900
```
>
> What does this script print? What exactly is in `item` the first time round the loop?
>
> 
>
```python
count = 0
with open("tiny.log") as log_file:
    for item in log_file:
        count = count + 1
print(count)
```

> [!check]- Answer & Why  
> It prints `2`. The first `item` is the whole first line, `'INFO auth 120\n'`, including the newline.
>
> A common guess is that the loop visits one **character** at a time, giving 29. That is what happens when you loop over a **string**: `for ch in "INFO"` gives `I`, `N`, `F`, `O`. A file object is not a string. Looping over it hands out one **line** at a time.
>
> Test it yourself: inside the loop, add `print(repr(item))`. `repr` shows a string with its hidden characters visible.

---

### Conceptual Why + Worked Example

#### New idea 1: read line by line inside a `with` block

```python
with open("tiny.log") as log_file:
    for line in log_file:
        print(repr(line))
```

| Part | What it does | Why you want it |
| --- | --- | --- |
| `open("tiny.log")` | gives a **file object**, which represents the open file and remembers how far you have read | you need something to read from |
| `with ... as log_file:` | names that object for the indented block, then **closes** the file when the block ends | the file is closed even if an error stops the block |
| `for line in log_file:` | hands out the next line on each pass | only a small part of the file has to be in memory |

The name `"tiny.log"` is a relative path, so Python looks for it in your **working directory**.

A file object is used up as you read it, much like a lazy generator expression. A second `for` loop over the same `log_file` gets nothing. To read again, open the file again.

#### New idea 2: break the spec into functions

Do not try to write the whole script at once. Follow **one piece of data** and note each time its shape changes:

| Function | Gets | Gives back or does | How to check it |
| --- | --- | --- | --- |
| `parse_line` | `"ERROR auth 900\n"` | `("ERROR", "auth", 900)` | `assert` on one line |
| `add_record` | one record and the dictionaries | updates the totals | print the dictionaries |
| `summarize_file` | a path | the filled dictionaries | compare with a hand count |
| `mean_by_service` | totals and counts | `{service: mean}` | arithmetic by hand |
| `rank` | a dictionary | sorted list of pairs | `assert` with a tie |
| `print_report` | the results | prints text | compare with the spec |

Each function has one job, so when something is wrong you know where to look.

(Data flow from file to report)

```mermaid
flowchart LR
    F["app.log on disk"] -->|one line of text| P[parse_line]
    P -->|record| A[add_record]
    A -->|updates| D["level_counts, ms_totals, ms_counts"]
    D -->|after last line| M[mean_by_service]
    D -->|level_counts| R["print_report, which uses rank"]
    M -->|means| R
```

#### The spec

Each non-blank line of `app.log` is `LEVEL service milliseconds`, separated by spaces. Blank lines are ignored. Print:

1. the number of records,
2. each level with its count, largest count first,
3. each service with its mean time in whole milliseconds (rounded down), slowest first.

Ties are broken by name, A to Z.

Make a folder, save this as `app.log` inside it (the fifth line is empty), and run everything from that folder.

```text
INFO auth 120
INFO search 340
ERROR auth 900
WARN search 610

INFO auth 95
ERROR payments 1500
INFO search 280
ERROR auth 700
```

Required output:

```text
records: 8
INFO 4
ERROR 3
WARN 1
mean ms, slowest first:
payments 1500
auth 453
search 410
```

#### Step 1: the smallest script that runs

Create `summarize.py`:

```python
with open("app.log") as log_file:
    for line in log_file:
        print(repr(line))
```

The output starts with `'INFO auth 120\n'`, and the empty line shows up as `'\n'`.

**Why start here:** it proves the file is found and shows you what a line really looks like before you write code that depends on it.

#### Step 2: parse one line

Add this function at the top, with a check below it:

```python
def parse_line(line):
    parts = line.split()           # ["ERROR", "auth", "900"]
    level = parts[0]
    service = parts[1]
    ms = int(parts[2])             # int turns the text "900" into the number 900
    return (level, service, ms)

assert parse_line("ERROR auth 900\n") == ("ERROR", "auth", 900)
```

**Why `split()` with nothing inside:** it splits on any run of spaces or newlines, so the trailing `\n` disappears.

Now change the loop to `print(parse_line(line))` and run. Four records print, then:

```text
    level = parts[0]
IndexError: list index out of range
```

Read it from the bottom: there was no item `0`, so `parts` was empty. That happens on the blank line. Note that this line is `"\n"`, not `""`, so the test `line != ""` would not catch it. Strip first:

```python
        if line.strip() != "":
            print(parse_line(line))
```

This crash is a normal part of building. Working code is grown in small runs and repairs, not typed top to bottom in its final form.

#### Step 3: aggregate

The report needs three running totals:

- `level_counts`: how many records per level
- `ms_totals`: sum of milliseconds per service
- `ms_counts`: how many records per service

A mean is a sum divided by a count, so you keep both and divide at the end.

Trace the first records by hand:

| Line read | `level_counts` | `ms_totals` | `ms_counts` |
| --- | --- | --- | --- |
| `INFO auth 120` | INFO 1 | auth 120 | auth 1 |
| `INFO search 340` | INFO 2 | auth 120, search 340 | auth 1, search 1 |
| `ERROR auth 900` | INFO 2, ERROR 1 | auth 1020, search 340 | auth 2, search 1 |
| `WARN search 610` | INFO 2, ERROR 1, WARN 1 | auth 1020, search 950 | auth 2, search 2 |
| blank | unchanged | unchanged | unchanged |

```python
def add_record(record, level_counts, ms_totals, ms_counts):
    level, service, ms = record
    level_counts[level] = level_counts.get(level, 0) + 1
    ms_totals[service] = ms_totals.get(service, 0) + ms
    ms_counts[service] = ms_counts.get(service, 0) + 1
```

`add_record` returns nothing. It changes the dictionaries in place, and the caller sees the changes because both names point to the same objects (aliasing).

**Why not keep every record in a list?** The list would grow with the file. These dictionaries grow only with the number of *different* levels and services.

#### Step 4: rank and report

Two new pieces of syntax appear inside familiar tools:

- In `rank`, the sort key is `(-pair[1], pair[0])`. The minus sign makes larger numbers sort first, while names still sort A to Z.
- `level_counts.values()` hands out just the counts, and `sum` adds them.

#### The complete script

```python
def parse_line(line):
    parts = line.split()
    level = parts[0]
    service = parts[1]
    ms = int(parts[2])
    return (level, service, ms)

def add_record(record, level_counts, ms_totals, ms_counts):
    level, service, ms = record
    level_counts[level] = level_counts.get(level, 0) + 1
    ms_totals[service] = ms_totals.get(service, 0) + ms
    ms_counts[service] = ms_counts.get(service, 0) + 1

def summarize_file(path):
    level_counts = {}                      # created once, before the loop
    ms_totals = {}
    ms_counts = {}
    with open(path) as log_file:
        for line in log_file:              # one line per pass
            if line.strip() != "":         # a blank line is "\n"
                add_record(parse_line(line), level_counts, ms_totals, ms_counts)
    return (level_counts, ms_totals, ms_counts)   # after the whole loop

def mean_by_service(ms_totals, ms_counts):
    return {name: ms_totals[name] // ms_counts[name] for name in ms_totals}

def rank(table):
    return sorted(table.items(), key=lambda pair: (-pair[1], pair[0]))

def print_report(level_counts, means):
    total = sum(level_counts.values())
    print(f"records: {total}")
    for level, count in rank(level_counts):
        print(f"{level} {count}")
    print("mean ms, slowest first:")
    for service, mean in rank(means):
        print(f"{service} {mean}")

assert parse_line("ERROR auth 900\n") == ("ERROR", "auth", 900)
assert rank({"b": 2, "a": 2, "c": 5}) == [("c", 5), ("a", 2), ("b", 2)]

level_counts, ms_totals, ms_counts = summarize_file("app.log")
print_report(level_counts, mean_by_service(ms_totals, ms_counts))
```

Run `python summarize.py` (or `python3`, depending on your setup). The output matches the spec. For `auth`: $(120 + 900 + 95 + 700) // 4 = 1815 // 4 = 453$.

**Reading order is not writing order.** You wrote the loop first, then the parser, then the guard. The finished file puts definitions first because Python must have run a `def` before any line can call that function.

---

### Faded Example

New spec: each non-blank line of `access.log` is `user status bytes`. Print the total bytes per user, largest first, ties by name.

```text
mina 200 512
raj 404 128
mina 200 2048

lee 500 64
raj 200 1024
```

> [!question] Fill the six blanks
>
> 
>
```python
def parse_line(line):
    parts = line.split()
    return (parts[0], ___(parts[___]))          # blank 1 (two gaps)

def total_bytes(path):
    totals = {}
    ___ open(path) ___ log_file:                # blank 2 (two gaps)
        for line in ___:                        # blank 3
            if ___ != "":                       # blank 4
                user, size = parse_line(line)
                totals[user] = ___              # blank 5
    return ___                                  # blank 6

def rank(table):
    return sorted(table.items(), key=lambda pair: (-pair[1], pair[0]))

for user, size in rank(total_bytes("access.log")):
    print(f"{user} {size}")
```
>
> Expected output:
>
> 
>
```text
mina 2560
raj 1152
lee 64
```

> [!check]- Answer & Why
>
| Blank | Fill | Why |
| --- | --- | --- |
| 1 | `int`, `2` | bytes are the third field, at index 2; without `int` you would be adding text to a number |
| 2 | `with`, `as` | opens the file, names it and closes it afterwards |
| 3 | `log_file` | loop over the file object to get lines; `path` is a string, so looping over it gives characters |
| 4 | `line.strip()` | a blank line becomes `""` only after stripping |
| 5 | `totals.get(user, 0) + size` | starts at 0 for a new user, then adds this line's bytes |
| 6 | `totals` | returned after the loop, so it covers every line |
>
> If `return totals` is indented inside the loop, the function stops at the first line and you get only `mina 512`.

---

### Boundary Conditions & Failure Modes

#### When reading the whole file fails

| Code | What is in memory at once |
| --- | --- |
| `for line in log_file:` | about one line, plus a small read-ahead chunk |
| `text = log_file.read()` | the entire file as one string |
| `lines = log_file.readlines()` | the entire file as a list of strings |

For a 10 GB log on a machine with 8 GB of memory, the last two cannot fit. You may get a `MemoryError`, the machine may slow to a crawl, or the operating system may stop your script.

Reading line by line does **not** guarantee small memory use. It still fails if:

- you append every line or record to a list,
- almost every line creates a new dictionary key (for example, a unique request ID),
- the file is one enormous line with no newlines.

#### Other failures

| Situation | What happens |
| --- | --- |
| Script run from a different folder | `FileNotFoundError` for `app.log` |
| A header line `level service ms` | `ValueError`, because `int("ms")` is not a number |
| A line with only two fields | `IndexError` |
| A line with an extra fourth field | **no error**; the extra field is silently ignored |
| `info` and `INFO` both present | **no error**; they are counted as different levels |
| Looping over `log_file` after the `with` block | `ValueError: I/O operation on closed file.` |
| Empty file | prints `records: 0` and the heading; no division happens because there are no services |

This script assumes every non-blank line is well formed and the text is plain ASCII (unaccented English characters). Errors that stop the script are visible. The silent cases are more dangerous, so compare your output with a hand count on a small sample.

---

### Exit Check (Unassisted Problem & Transfer)

Close this page's code. Start from an empty file.

> [!question] Unassisted: sensor readings  
> Each non-blank line of `readings.log` is `sensor,value,status`, separated by **commas**. `status` is `ok` or `fault`.
>
> Print the number of fault lines. Then, for each sensor, print its highest `ok` value and its number of `ok` readings, highest value first, ties by name. Fault values must not affect these.
>
> 
>
```text
s1,21,ok
s2,35,ok
s1,99,fault
s3,28,ok

s2,31,ok
s1,35,ok
s3,-50,fault
s3,19,ok
```
>
> Required output:
>
> 
>
```text
faults: 2
s1 max=35 n=2
s2 max=35 n=2
s3 max=28 n=2
```
>
> Requirements: at least three functions, at least two `assert` checks, and line-by-line reading. First write the shape table (what each function gets and gives back), then build in small runs.

> [!check]- Answer & Why
>
> 
>
```python
def parse_reading(line):
    sensor, value, status = line.strip().split(",")
    return (sensor, int(value), status)

def add_reading(reading, best, ok_counts):
    sensor, value, status = reading
    if sensor not in best or value > best[sensor]:
        best[sensor] = value
    ok_counts[sensor] = ok_counts.get(sensor, 0) + 1

def summarize_readings(path):
    best = {}
    ok_counts = {}
    faults = 0
    with open(path) as log_file:
        for line in log_file:
            if line.strip() != "":
                reading = parse_reading(line)
                if reading[2] == "ok":
                    add_reading(reading, best, ok_counts)
                else:
                    faults = faults + 1
    return (best, ok_counts, faults)

def rank(table):
    return sorted(table.items(), key=lambda pair: (-pair[1], pair[0]))

assert parse_reading("s1,99,fault\n") == ("s1", 99, "fault")
assert rank({"s2": 35, "s3": 28, "s1": 35}) == [("s1", 35), ("s2", 35), ("s3", 28)]

best, ok_counts, faults = summarize_readings("readings.log")
print(f"faults: {faults}")
for sensor, value in rank(best):
    print(f"{sensor} max={value} n={ok_counts[sensor]}")
```
>
> **Why `strip()` before `split(",")`:** splitting on commas keeps the newline, so the status would be `"ok\n"`, which does not equal `"ok"`. Good readings would be counted as faults with no error message.
>
> **Why `not in` comes first:** with `or`, if the left side is true Python skips the right side, so `best[sensor]` is never looked up for a new sensor.
>
> **Why not start each maximum at 0:** a sensor whose readings are all negative would wrongly report 0.

> [!question] Transfer: the 40 GB log  
> A teammate must summarize a 40 GB log on a laptop with 16 GB of memory. Their script begins:
>
> 
>
```python
with open("big.log") as log_file:
    lines = log_file.readlines()
for line in lines:
```
>
> 1. It uses `with` and a `for` loop. Why does it still fail? Rewrite these lines.
> 2. After your fix, which of these additions keep memory small as the file grows?
>    - A. the largest single time per service
>    - B. a list of all ERROR lines, printed at the end
>    - C. a count per request ID, where every request has a different ID
>    - D. the middle value (median) of all times, found by sorting them

> [!check]- Answer & Why
>
> 1. `readlines()` loads the whole file into a list **before** the loop starts. `with` controls closing the file, not how much you read.
>
> 
>
```python
with open("big.log") as log_file:
    for line in log_file:
```
>
> The loop body goes inside the `with` block, because the file must still be open while you read it.
>
> 2. Ask what the script must **remember** after each line.
>    - **A stays small:** one number per service.
>    - **B grows** with the number of errors. Printing each error line as you meet it would keep memory small.
>    - **C grows:** one dictionary key per request.
>    - **D grows:** sorting needs all the times held together.

---

### Retention Anchors

**Decision triggers**

| When you see | Reach for |
| --- | --- |
| a text file with one item per line | `with open(path) as f:` then `for line in f:` |
| "count / total per something" | a dictionary with `.get(key, 0)` |
| "mean per something" | keep a total and a count, divide at the end |
| "largest first, ties by name" | `key=lambda pair: (-pair[1], pair[0])` |
| a blank file and a long spec | follow one line of data and give each shape change a function |

**Invariants**

- A file loop gives **lines**; a string loop gives **characters**.
- Create totals **before** the loop, update them **inside**, report **after**.
- Memory stays small only if what you **keep** stays small.

**Error traps**

- A blank line is `"\n"`, not `""`.
- Fields from `split` are text until you convert them.
- `split(",")` keeps the newline; strip first.
- A script that runs can still be wrong, so check it against a hand count.

**Blank-file routine:** read and show the lines, parse one, aggregate, then report. Run after each step.
