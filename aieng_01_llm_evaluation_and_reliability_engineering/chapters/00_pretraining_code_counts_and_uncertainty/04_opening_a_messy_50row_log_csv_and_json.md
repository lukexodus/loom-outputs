## Opening a messy 50-row log: CSV and JSON

### Advance Organizer

**Goal.** You will load a 50-row log of model replies with code you write yourself, and predict which rows will break a naive parser. A **parser** is code that turns plain text into values your program can use.

**When this applies.** Use this procedure whenever saved model inputs and outputs arrive as a file, before you count, score or compare anything. A row loaded wrongly makes every later check wrong.

**Refresher (ch00.it03).** A function takes inputs and returns a value, and `assert` stops the program when something you claim is true turns out to be false.

**Link back (ch00.it01).** There you held one raw model reply in a variable. Now 50 replies arrive from a file, and each one is still just text.

**Two file formats**

| Format | What it is | Small example |
| --- | --- | --- |
| **CSV** (comma-separated values) | A table as text. Usually one row per line, with commas between **fields** (cells). | `7,hello,820` |
| **JSON** | Text that describes nested data, much like Python dictionaries and lists. | `{"category": "billing"}` |

A field that contains a comma, a quotation mark or a line break is wrapped in quotation marks. A quotation mark inside such a field is written twice (`""`). So the JSON above is stored in a CSV cell as:

```text
"{""category"": ""billing""}"
```

**Python pieces used here**

| Code | Meaning |
| --- | --- |
| `import csv` | Load a toolbox that ships with Python |
| `open(...)` | Open a file; `encoding="utf-8"` says how its characters are stored |
| `with ... as file:` | Open the file, and close it automatically after the indented block |
| `text.split(",")` | Cut the text at every comma, giving a list |
| `text.strip()`, `text.lower()` | Remove spaces at both ends; make lowercase |
| `int(text)` | Turn text into a whole number, or raise an error |
| `len(x)` | How many items `x` has |
| `None` | A value meaning "there is nothing here" |
| `continue` | Skip to the next turn of the loop |
| `return a, b` | Hand back two values; `x, y = f()` receives them |

### Entry Prediction

> [!question] Entry Prediction  
> A naive parser reads the file line by line and runs `line.split(",")`. Each row should give 5 pieces: `id, question, reply, latency_ms, flagged`. (`latency_ms` is how long the reply took, in milliseconds.)
>
> 
>
```text
1,Where is my parcel?,"{""category"": ""shipping""}",820,false
4,"Hi, my refund is late","{""category"": ""billing""}",1005,false
12,"My order is wrong.
Please help.","{""category"": ""shipping""}",990,false
14,Why the extra fee?,billing,410,false
```
>
> For each of these rows, predict the number of pieces and whether the pieces are **correct**.

> [!check]- Answer & Why
>
| Row | Pieces | Correct? | Why |
| --- | --- | --- | --- |
| 1 | 5 | **No** | The third piece still has the outer quotes and the doubled quotes. The count looks right, so nothing warns you. |
| 4 | 6 | No | The comma after `Hi` is part of the question, but `split` cuts there anyway. |
| 12 | 2, then 4 | No | One row covers two lines, because the question contains a line break. |
| 14 | 5 | Yes | No field needed quotation marks. Note that the reply is still not the JSON you wanted. |
>
> `split` knows nothing about quotation marks. **A right piece count does not mean right values.**

### Conceptual Why + Worked Example

#### Why load in layers

Each row has text nested inside text: a file holds CSV, a CSV cell holds JSON, and JSON holds the value you care about. Open one layer at a time, and record which layer failed.

```mermaid
flowchart TD
    A["File: raw text"] --> B["CSV reader: split into rows and fields"]
    B --> C{"Exactly 5 fields?"}
    C -- No --> P["Problem list: row id and reason"]
    C -- Yes --> D["Convert latency and flag from text"]
    C -- Yes --> E["Parse reply as JSON"]
    D -- "value or None" --> R["Clean record"]
    E -- "category or None" --> R
    D -- "failure reason" --> P
    E -- "failure reason" --> P
```

#### Step 0: Save the log

Make a new folder. Paste this into a file named `log.csv`. It is a made-up log from a support bot that was told to reply with JSON such as `{"category": "billing"}`. Allowed categories are `billing`, `shipping`, `account` and `other`.

```csv
id,question,reply,latency_ms,flagged
1,Where is my parcel?,"{""category"": ""shipping""}",820,false
2,I was charged twice,"{""category"": ""billing""}",910,false
3,Cannot log in,"{""category"": ""account""}",760,false
4,"Hi, my refund is late","{""category"": ""billing""}",1005,false
5,Do you sell gift cards?,"{""category"": ""other""}",640,false
6,Change my address,"{""category"": ""account""}",700,false
7,Box arrived crushed,"{""category"": ""shipping""}",,false
8,Invoice has wrong name,"{""category"": ""billing""}",880,false
9,Card declined,"{""category"": ""billing"", ""urgent"": true}",930,false
10,Reset my password,"{""category"": ""account""}",690,false
11,Are you open on Sunday?,,30000,true
12,"My order is wrong.
Please help.","{""category"": ""shipping""}",990,false
13,Delete my data,"{""category"": ""account""}",720,false
14,Why the extra fee?,billing,410,false
15,Where is my receipt?,"{""category"": ""billing""}",N/A,false
16,Tracking number not working,"{""category"": ""shipping""}",850,false
17,"One item missing, one broken","{""category"": ""shipping""}",1100,true
18,Update my email,"Sure! {""category"": ""account""}",1300,false
19,Refund to a new card,"{""category"": ""billing""}",940,TRUE
20,Do you ship abroad?,"{""category"": ""shipping""}",670,false
21,Package sent to old address,{'category': 'shipping'},780,false
22,Two accounts by mistake,"{""category"": ""account""}",1.2s,false
23,What is your phone number?,"{""category"": ""other""}",610,false
24,Coupon did not apply,"{""category"": ""billing""}",800
25,Locked out again,"{""category"": ""account"",}",750,false
26,Late delivery,"{""category"": ""shipping""}",870,false
27,You charged me after I cancelled,"{""category"": ""billing""}",960,yes
28,Wrong size sent,"{""category"": ""shipping"", ""urgent"": false}",890,false
29,Are you hiring?,"{""category"": ""other""}",580,false
30,Two-factor code never arrives,"{""category"": ""account""}",,false
31,I want my money back,"{""category"": ""bill",2000,false
32,Where do I return this?,"{""category"": ""shipping""}",730,false
33,"Price changed at checkout, why?","{""category"": ""billing""}",920,false
34,Someone used my account,"{""category"": ""account"", ""urgent"": True}",990,true
35,Hello, is anyone there?,"{""category"": ""other""}",520,false
36,Huge bill this month,"{""category"": ""billing""}","1,204",false
37,Can I pick up in store?,"{""category"": ""shipping""}",660,false
38,Change my username,"{""category"": ""account""}",710,
39,VAT on my invoice,"""billing""",790,false
40,Thanks for the help,"{""category"": ""other""}",500,false
41,Driver left it in the rain,"{
  ""category"": ""shipping""
}",1010,false
42,Payment pending for days,"{""label"": ""billing""}",830,false
43,Merge my two profiles,"{""category"": ""account""}",770,false
44,Parcel says delivered,"{""category"": ""shipping""}",-1,false
45,Student discount?,"{""category"": ""other""}",600,false
46,Double debit on my bank,"[""billing""]",860,false
47,asdfgh,"{""category"": null}",450,false
48,Cancel my subscription,"{""category"": ""account""}",null,false
49,Is the blue one in stock?,"{""category"": ""other""}",620,false
50,Receipt for my taxes,"{""category"": ""billing""}",840,false
```

> [!question] Predict before you run  
> Which row ids will give a piece count other than 5 under `split(",")`? Write your list down. Reading only rows 1 to 3 will not tell you.

Now save this as `naive.py` and run `python3 naive.py` (on some computers, `python naive.py`). `splitlines()` cuts the file's text into a list of lines, and `lines[1:]` means every line except the first, which holds the column names.

```python
file = open("log.csv", encoding="utf-8")
lines = file.read().splitlines()
file.close()

print("lines in file:", len(lines))
for line in lines[1:]:
    parts = line.split(",")
    if len(parts) != 5:
        print(len(parts), "pieces |", line)
```

> [!check]- Answer & Why  
> The wrong counts come from rows **4, 9, 12, 17, 24, 25, 28, 33, 34, 35, 36, 41**.
>
| Cause | Rows |
| --- | --- |
| Comma inside a quoted question | 4, 17, 33 |
| Comma inside quoted JSON or a quoted number | 9, 25, 28, 34, 36 |
| Line break inside a quoted field | 12, 41 |
| The file itself is faulty (missing field, or a comma that should have been quoted) | 24, 35 |
>
> The file has **54 lines** for a header plus 50 rows, because rows 12 and 41 spill onto extra lines.
>
> The quiet damage is worse. 38 lines give 5 pieces, but only rows 11, 14 and 21 have every value correct. The others keep stray quotation marks.

#### Step 1: Read CSV rows properly

`csv.reader` understands quotation marks, doubled quotes and line breaks inside fields. It hands you one row at a time as a list of fields.

It does **not** convert types. Every field arrives as text, even `820` and `false`. This matters:

| You might expect | What Python does |
| --- | --- |
| `"820" + "910"` adds to 1730 | Joins the text: `"820910"` |
| `bool("false")` is false | `True`, because any non-empty text counts as true |

#### Step 2: Convert values, and separate missing from malformed

- **Missing** means no value was given: empty, `N/A`, `null`.
- **Malformed** means something is there but cannot be read: `1.2s`, `1,204`, `yes`.
- **Impossible** means it reads fine but cannot be true: a latency of `-1`.

`try:` runs a risky line. If that line raises the error named after `except`, Python runs the `except` block instead of stopping with a traceback.

Create `load.py`. Paste the next three code blocks into it, in order.

```python
import csv
import json

ALLOWED = ["billing", "shipping", "account", "other"]

def read_latency(text):
    # Check "missing" first, so it is not reported as "malformed"
    if text.strip() in ["", "N/A", "null"]:
        return None, "latency missing"
    try:
        number = int(text)          # fails on "1.2s" and "1,204"
    except ValueError:
        return None, "latency malformed"
    if number < 0:                  # int() accepts -1, so check the range
        return None, "latency impossible"
    return number, None             # None as the problem means "fine"

def read_flag(text):
    # Compare the words yourself; never use bool(text)
    cleaned = text.strip().lower()
    if cleaned == "":
        return None, "flag missing"
    if cleaned == "true":
        return True, None
    if cleaned == "false":
        return False, None
    return None, "flag malformed"
```

Missing values become `None`, **not** `0` or `False`. A `0` would claim an instant reply, and `False` would claim someone checked the row and did not flag it.

#### Step 3: Parse the reply as JSON

`json.loads(text)` turns JSON text into Python values. `{...}` becomes a dictionary, `[...]` a list, `true` becomes `True`, and `null` becomes `None`. Bad text raises `json.JSONDecodeError`.

Parsing successfully is only the first check. `"billing"` and `["billing"]` are valid JSON, but neither is a dictionary with a category.

```python
def read_category(text):
    if text.strip() == "":
        return None, "reply missing"
    try:
        data = json.loads(text)
    except json.JSONDecodeError:    # catch only the error you expect
        return None, "reply not JSON"
    if type(data) != dict:          # dict is Python's name for dictionary
        return None, "reply not a JSON object"
    # .get returns None, without crashing, if the key is absent
    if data.get("category") not in ALLOWED:
        return None, "category missing or unknown"
    return data["category"], None
```

A JSON **object** is the `{...}` form.

#### Step 4: Loop, keep everything, write results

```python
records = []
problems = []

# newline="" lets the csv module handle line breaks itself
with open("log.csv", encoding="utf-8", newline="") as file:
    reader = csv.reader(file)
    header = next(reader)           # take the first row: column names
    for row in reader:
        if len(row) == 0:           # a completely blank line
            problems.append(["unknown", "blank line"])
            continue
        row_id = row[0]
        if len(row) != len(header): # fields may be shifted: do not guess
            problems.append([row_id, "wrong field count: " + str(len(row))])
            continue
        category, category_problem = read_category(row[2])
        latency, latency_problem = read_latency(row[3])
        flagged, flag_problem = read_flag(row[4])
        records.append({
            "id": row_id,
            "question": row[1],
            "raw_reply": row[2],    # keep the original as evidence
            "category": category,
            "latency_ms": latency,
            "flagged": flagged,
        })
        for problem in [category_problem, latency_problem, flag_problem]:
            if problem is not None:
                problems.append([row_id, problem])

# "w" means write a new file, replacing any old one
with open("clean.json", "w", encoding="utf-8") as file:
    json.dump(records, file, indent=2)

with open("problems.csv", "w", encoding="utf-8", newline="") as file:
    writer = csv.writer(file)       # adds quotation marks when needed
    writer.writerow(["id", "problem"])
    writer.writerows(problems)

print("records:", len(records))
print("problem entries:", len(problems))
for row_id, problem in problems:
    print(row_id, problem)
```

`str(number)` turns a number into text so it can be joined to other text. `json.dump` writes to a file; its relative `json.dumps` returns the JSON as text instead.

**Expected result:** `records: 48` and `problem entries: 22`.

| Problem | Row ids |
| --- | --- |
| Wrong field count | 24, 35 |
| Reply missing | 11 |
| Reply not JSON | 14, 18, 21, 25, 31, 34 |
| Reply not a JSON object | 39, 46 |
| Category missing or unknown | 42, 47 |
| Latency missing | 7, 15, 30, 48 |
| Latency malformed | 22, 36 |
| Latency impossible | 44 |
| Flag missing | 38 |
| Flag malformed | 27 |

48 records plus 2 rejected rows equals 50, so no row vanished. Row 21 is fine as CSV but broken as JSON, because JSON requires double quotes. Row 41 is the reverse case: it breaks the naive parser, yet its reply is perfectly good JSON.

### Faded Example

Some replies carry an `urgent` key. Fill in the four blanks so that every `assert` succeeds. The first two checks should be accepted; the rest should be rejected with a reason.

> [!question] Complete `read_urgent`
>
> 
>
```python
import json

def read_urgent(reply_text):
    try:
        data = ________(reply_text)              # blank 1
    except ________:                             # blank 2
        return None, "reply not JSON"
    if type(data) != dict:
        return None, "reply not a JSON object"
    if "urgent" not in data:
        return ________                          # blank 3
    if ________:                                 # blank 4
        return None, "urgent malformed"
    return data["urgent"], None

assert read_urgent('{"urgent": true}') == (True, None)
assert read_urgent('{"urgent": false}') == (False, None)
assert read_urgent('{"urgent": "false"}') == (None, "urgent malformed")
assert read_urgent('{"urgent": True}') == (None, "reply not JSON")
assert read_urgent('{"category": "billing"}') == (None, "urgent missing")
assert read_urgent('["urgent"]') == (None, "reply not a JSON object")
```

> [!check]- Answer & Why
>
> 1. `json.loads`: it parses text that you already hold in a variable.
> 2. `json.JSONDecodeError`: naming the exact error keeps unrelated bugs visible.
> 3. `None, "urgent missing"`: an absent key is different from `false`.
> 4. `type(data["urgent"]) != bool`: `bool` is Python's name for the true/false type. The text `"false"` is not a true/false value, and accepting it invites the `bool("false")` mistake.
>
> `True` with a capital T is Python spelling. JSON only accepts `true`.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| A quoted field is never closed | `csv.reader` can swallow all following lines into one field **without any error** | Compare the number of rows loaded with the number you expect |
| File uses `;` or tabs | Rows come out as one long field | `csv.reader(file, delimiter=";")`, or `"\t"` for tabs |
| Spreadsheet program adds a hidden mark at the start | The first column name does not equal `"id"` | Open with `encoding="utf-8-sig"` |
| File is not UTF-8 | `UnicodeDecodeError` | Find out the real encoding; do not silently drop characters |
| Very long reply (over 131,072 characters by default) | `csv.Error` | Raise the limit with `csv.field_size_limit` |
| JSON repeats a key | The last value silently wins | Do not assume a successful parse means a sensible reply |
| Reply contains `NaN` ("not a number") | Python accepts it, although standard JSON does not | Check the type and range of numbers |
| `int(" 7 ")` or `int("1_000")` | Both are accepted | Add a stricter check if the log should never contain these |

**Should you repair bad replies?** You could strip the `Sure!` from row 18 and parse the rest. Do not do this silently. If the real application would reject that reply, then repairing it in your loader hides a real failure. Keep the raw text, and record any repair as its own step.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Save this as `tickets.csv`:
>
> 
>
```text
ticket_id,reply,tokens
T1,"{""priority"": 2}",41
T2,"{""priority"": ""2""}",38
T3,"{""priority"": 1, ""note"": ""call back""}",
T4,priority 3,52
T5,"{""priority"": true}",4O
T6,"{""priority"": 3}",47,retry
```
>
> A valid reply is a JSON object whose `priority` is the whole number 1, 2 or 3. `tokens` is a count, zero or more, measuring how much text the model handled.
>
> 1. Predict which rows give 3 pieces under `split(",")`, and which of those are actually correct.
> 2. Without copying from above, write a loader that prints each ticket's values or reasons for failure. Python's name for the whole-number type is `int`.

> [!check]- Answer & Why  
> **Naive split:** T1, T2, T4 and T5 give 3 pieces, but only T4 is correct, since the others keep stray quotes. T3 and T6 give 4.
>
> 
>
```python
import csv
import json

def read_priority(text):
    if text.strip() == "":
        return None, "reply missing"
    try:
        data = json.loads(text)
    except json.JSONDecodeError:
        return None, "reply not JSON"
    if type(data) != dict:
        return None, "reply not a JSON object"
    if "priority" not in data:
        return None, "priority missing"
    value = data["priority"]
    if type(value) != int or value not in [1, 2, 3]:
        return None, "priority malformed"
    return value, None

def read_tokens(text):
    if text.strip() == "":
        return None, "tokens missing"
    try:
        number = int(text)
    except ValueError:
        return None, "tokens malformed"
    if number < 0:
        return None, "tokens impossible"
    return number, None

with open("tickets.csv", encoding="utf-8", newline="") as file:
    reader = csv.reader(file)
    header = next(reader)
    for row in reader:
        if len(row) != len(header):
            print(row[0], "wrong field count:", len(row))
            continue
        print(row[0], read_priority(row[1]), read_tokens(row[2]))
```
>
| Ticket | Result | Why |
| --- | --- | --- |
| T1 | 2, 41 | Clean |
| T2 | priority malformed | `"2"` is text, not a number |
| T3 | 1, tokens missing | The extra `note` key is harmless here |
| T4 | reply not JSON; tokens 52 | Plain words |
| T5 | priority malformed; tokens malformed | `true` is not a number, and `4O` contains the letter O |
| T6 | wrong field count: 4 | An extra field |

> [!question] Transfer: a different file shape  
> Some logs are **JSON Lines**: no commas-and-columns table, just one JSON object on each line. Save this as `run.jsonl`. Line 5 is empty.
>
> 
>
```text
{"id": 1, "reply": "Your parcel ships Monday."}
{"id": 2, "reply": "Sure.\nAnything else?"}
{"id": 3, "reply": "Refund iss
{"id": 4, "reply": null}

{"id": 6}
```
>
> Write a loader that keeps objects with a non-empty text `reply` and reports every other line **by line number**. Predict the result first. Python's name for the text type is `str`, and `for line in file:` reads one line at a time.

> [!check]- Answer & Why
>
> 
>
```python
import json

good = []
problems = []
line_number = 0
with open("run.jsonl", encoding="utf-8") as file:
    for line in file:
        line_number = line_number + 1
        if line.strip() == "":
            problems.append([line_number, "blank line"])
            continue
        try:
            data = json.loads(line)
        except json.JSONDecodeError:
            problems.append([line_number, "not JSON"])
            continue
        if type(data) != dict:
            problems.append([line_number, "not an object"])
        elif "reply" not in data:
            problems.append([line_number, "reply missing"])
        elif type(data["reply"]) != str or data["reply"].strip() == "":
            problems.append([line_number, "reply empty or not text"])
        else:
            good.append(data)

print(len(good), problems)
```
>
> `elif` means "otherwise, if". Lines 1 and 2 are kept. Line 3 is not JSON (cut off), line 4 has an empty reply (`null`), line 5 is blank, and line 6 lacks `reply`.
>
> Line 2 is safe because `\n` is stored as two ordinary characters, a backslash and an `n`, not as a real line break. The `try` sits **inside** the loop, so one bad line does not stop the rest.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A `.csv` file | Use the `csv` module, never `split(",")` |
| JSON inside a cell | Read the CSV layer first, then `json.loads` |
| A number or true/false read from CSV | Convert it explicitly; it is text |
| A value that might be bad | Return `None` with a reason |

**Invariants (things that must always be true)**

- Every input row ends up either in the records or rejected with a reason.
- The original reply text is kept unchanged.
- Missing is never silently turned into `0` or `False`.

**Common error traps**

- A correct field count can hide wrong values.
- Valid JSON can still have the wrong shape, key or type.
- `bool("false")` is `True`.
- A bare `except:` hides your own bugs along with bad data.
- Looking at the first few rows tells you little about row 41.
