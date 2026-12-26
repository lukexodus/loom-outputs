## Loops and Log Files: Reading JSON Lines

### Advance Organizer

**Goal.** Write, from scratch, a Python script that reads a request log and totals prompt tokens and output tokens for each customer.

**Refresher (ch00.it03).** A Python function takes parameters, computes with variables and expressions, and hands back a result with `return`.

**When this procedure applies.** Use it when a file holds one record per line and you need totals by group: tokens per customer, requests per status code, tokens per model.

| Term | Meaning here |
| --- | --- |
| Script | A text file of Python instructions that runs top to bottom |
| Gateway | The service at the one address in front of the model servers; it receives requests and writes the log |
| Log | A file where a program appends a note about each thing that happened |
| Record | The note about one request |
| Field | One named value inside a record, such as `"status": 200` |
| JSON | A text format for writing named values: `{"name": value, ...}` |
| JSON Lines | A file with one complete JSON record on each line, usually named `.jsonl` |

This is the log used below, saved as `requests.jsonl`:

```json
{"request_id": "r1", "customer": "acme", "status": 200, "prompt_tokens": 1200, "output_tokens": 300}
{"request_id": "r2", "customer": "globex", "status": 200, "prompt_tokens": 450, "output_tokens": 80}
{"request_id": "r3", "customer": "acme", "status": 429}
{"request_id": "r4", "customer": "acme", "status": 200, "prompt_tokens": 800, "output_tokens": 150}
{"request_id": "r5", "status": 200, "prompt_tokens": 60, "output_tokens": 20}
{"request_id": "r6", "customer": "globex", "status": 503}
```

The lines do not all have the same fields. Requests r3 and r6 were rejected and carry no token counts. Request r5 names no customer.

> [!question] Entry Prediction  
> This script opens the log, turns each line into a dictionary, and adds up `prompt_tokens`. What appears on the screen?
>
> 
>
```python
import json

total = 0
with open("requests.jsonl", encoding="utf-8") as log:
    for line in log:
        record = json.loads(line)
        total = total + record["prompt_tokens"]
print(total)
```

> [!check]- Answer & Why  
> No total appears. The script stops with `KeyError: 'prompt_tokens'` on the third line.
>
> Square brackets demand that the key exists. Record r3 has no such key, so Python raises an error and runs nothing further. At that moment `total` held 1650, but `print` was never reached.
>
> The faulty assumption is that **every line of a real log contains every field**. A script has to say what to do when one is absent.

### Conceptual Why + Worked Example

The job has four moves: repeat an action over many items, take the file one line at a time, turn each line of text into a dictionary, and add each count to the right customer's running total.

#### Move 1: Loop over a list

A **list** is an ordered collection written in square brackets. A **loop** runs the same instructions once for each item in it.

```python
prompt_counts = [1200, 450, 800]
total = 0                      # start before the loop, so it is set only once
for count in prompt_counts:    # count takes each value in turn
    total = total + count      # indented: repeated for every item
print(total)                   # not indented: runs once, after the loop
```

| Pass | `count` | `total` after the pass |
| --- | --- | --- |
| 1 | 1200 | 1200 |
| 2 | 450 | 1650 |
| 3 | 800 | 2450 |

**Why it works.** `total` survives from one pass to the next, so each pass builds on the previous one. Indentation (4 spaces) tells Python which lines belong to the loop.

#### Move 2: Read a file line by line

```python
with open("requests.jsonl", encoding="utf-8") as log:  # closes the file when the block ends
    for line in log:           # a file can be looped over; each item is one line
        line = line.strip()    # remove the newline and outer spaces
        if line == "":         # "if" runs its indented block only when the test is true
            continue           # skip to the next line
        print(line)
```

`==` asks whether two values are equal, while a single `=` stores a value. `encoding="utf-8"` states how the file's bytes map to characters.

**Why line by line.** A log of 10,000,000 lines at 200 bytes each is

$$
10{,}000{,}000 \times 200 \text{ bytes} = 2 \text{ GB}
$$

The loop holds only a small working chunk of the file in memory at a time, not all 2 GB.

#### Move 3: Parse a JSON record into a dictionary

A line read from a file is only text. **Parsing** means converting that text into a structure the program can look things up in. `json.loads` ("load from string") returns a dictionary.

```python
import json   # makes Python's built-in JSON tools available

line = '{"customer": "acme", "status": 429}'
record = json.loads(line)

print(record["customer"])            # acme
print(record.get("prompt_tokens"))   # None
print(record.get("prompt_tokens", 0))  # 0
```

`None` is Python's value for "nothing here".

| Lookup | Key present | Key absent | Use when |
| --- | --- | --- | --- |
| `record["x"]` | the value | `KeyError`, script stops | absence means something is broken |
| `record.get("x")` | the value | `None` | you want to detect absence |
| `record.get("x", 0)` | the value | `0` | absence has a safe stand-in |

#### Move 4: Keep a running total per customer

Use a dictionary as a lookup table from customer name to total. The first time a customer appears there is no entry, so read it with a starting value of 0:

```python
totals[customer] = totals.get(customer, 0) + count
```

#### The complete script

```mermaid
flowchart TD
    A["Open the log"] --> B{"Another line?"}
    B -- "no" --> Z["Return the totals"]
    B -- "yes" --> C["Strip outer whitespace"]
    C --> D{"Line empty?"}
    D -- "yes" --> B
    D -- "no" --> E["Parse text into a dictionary"]
    E --> F["Look up customer and counts, allowing for absence"]
    F --> G["Add to that customer's totals"]
    G --> B
```

```python
import json

def total_tokens(path):
    prompt_totals = {}          # customer -> prompt tokens
    output_totals = {}          # customer -> output tokens
    lines_missing_tokens = 0    # evidence of what was filled in with 0

    with open(path, encoding="utf-8") as log:
        for line in log:
            line = line.strip()
            if line == "":
                continue        # an empty string is not valid JSON
            record = json.loads(line)

            # "a or b" gives b when a is None, so unnamed traffic stays visible
            customer = record.get("customer") or "unknown"
            prompt = record.get("prompt_tokens")
            output = record.get("output_tokens")

            # "is None" tests for absence; "or" means either test may be true
            if prompt is None or output is None:
                lines_missing_tokens = lines_missing_tokens + 1

            # prompt and output stay separate: they are different quantities
            prompt_totals[customer] = prompt_totals.get(customer, 0) + (prompt or 0)
            output_totals[customer] = output_totals.get(customer, 0) + (output or 0)

    return prompt_totals, output_totals, lines_missing_tokens

# the three returned values are stored in three names, in order
prompts, outputs, missing = total_tokens("requests.jsonl")

for customer in prompts:        # looping over a dictionary visits its keys
    print(customer, prompts[customer], outputs[customer])
print("lines missing a token count:", missing)
```

Save it as `totals.py` in the same folder as the log, then run `python totals.py` (on some systems, `python3 totals.py`).

```text
acme 2000 450
globex 450 80
unknown 60 20
lines missing a token count: 2
```

#### Trace and reconcile

Each cell shows prompt / output totals after that line.

| Line | What is unusual | acme | globex | unknown | Missing |
| --- | --- | --- | --- | --- | --- |
| r1 | nothing | 1200 / 300 |  |  | 0 |
| r2 | nothing | 1200 / 300 | 450 / 80 |  | 0 |
| r3 | no counts (429) | 1200 / 300 | 450 / 80 |  | 1 |
| r4 | nothing | 2000 / 450 | 450 / 80 |  | 1 |
| r5 | no customer | 2000 / 450 | 450 / 80 | 60 / 20 | 1 |
| r6 | no counts (503) | 2000 / 450 | 450 / 80 | 60 / 20 | 2 |

Check by hand: the customer prompt totals give $2000 + 450 + 60 = 2510$, and the log lines give $1200 + 450 + 800 + 60 = 2510$. Matching sums show that no logged count was dropped or counted twice by the script.

Filling in 0 is a decision, not a fact about the world. It is reasonable here on the assumption that rejected requests never reached a model. The missing-count line keeps that decision visible.

### Faded Example

Fill the five blanks. This script totals prompt **plus** output tokens per customer from `gateway.jsonl`, whose third line is empty:

```json
{"customer": "initech", "status": 200, "prompt_tokens": 2000, "output_tokens": 100}
{"customer": "umbrella", "status": 429}

{"customer": "initech", "status": 200, "prompt_tokens": 500, "output_tokens": 400}
{"customer": "umbrella", "status": 200, "prompt_tokens": 90, "output_tokens": 10}
```

> [!question] Faded Steps
>
> 
>
```python
import json

totals = {}

with open("gateway.jsonl", encoding="utf-8") as log:
    for line in ___(1)___:
        line = line.strip()
        if line == "":
            ___(2)___
        record = ___(3)___
        customer = record.get("customer") or "unknown"
        tokens = (record.get("prompt_tokens") or 0) + ___(4)___
        totals[customer] = ___(5)___ + tokens

print(totals)
```
>
> Then predict the printed output.

> [!check]- Answer & Why
>
> 1. `log`: looping over the open file yields one line per pass.
> 2. `continue`: parsing an empty string raises an error, so skip it.
> 3. `json.loads(line)`: the text must become a dictionary before `.get` works.
> 4. `(record.get("output_tokens") or 0)`: a rejected line has no count, and `None` cannot be added to a number.
> 5. `totals.get(customer, 0)`: a customer's first line has no existing entry.
>
> Output: `{'initech': 3000, 'umbrella': 100}`
>
> initech is $(2000 + 100) + (500 + 400) = 3000$. umbrella is $0 + (90 + 10) = 100$.

### Boundary Conditions & Failure Modes

| Situation in the log | What happens | Response |
| --- | --- | --- |
| Field absent | `record["x"]` raises `KeyError` | Use `.get` and decide on a stand-in |
| Field present as `null` | `.get("x", 0)` returns `None`, not 0; adding it raises `TypeError` | Use `record.get("x") or 0` |
| Count stored as text, `"300"` | Adding it raises `TypeError` | Convert with `int(...)` |
| Field has another name, such as `input_tokens` | No error; totals are silently too low | Count missing values and inspect a few raw lines |
| Status 200 but no count | Real usage is probably unrecorded | Count separately from rejections; treat the total as a minimum |
| One record spread over several lines | Parsing line by line fails | The file is not JSON Lines |
| Whole file passed to `json.loads` | `JSONDecodeError: Extra data` | Parse one line at a time |
| Same record written twice | It is counted twice | Check whether `request_id` values repeat |

**Half-written lines.** A program that stops while writing can leave a line such as `{"customer": "ac`. `json.loads` then raises `JSONDecodeError`. To keep going, attempt the parse and handle that one error:

```python
# set bad_lines = 0 before the loop
try:                              # attempt this
    record = json.loads(line)
except json.JSONDecodeError:      # runs only if the parse failed
    bad_lines = bad_lines + 1
    continue
```

Always report `bad_lines`. Skipping without counting hides lost data.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back at the scripts above.

> [!question] Exit Problem: write it from scratch  
> Save this as `exit.jsonl`:
>
> 
>
```json
{"customer": "hooli", "status": 200, "prompt_tokens": 3000, "output_tokens": 200}
{"customer": "piedpiper", "status": 200, "prompt_tokens": 150, "output_tokens": 600}
{"customer": "hooli", "status": 503}

{"status": 200, "prompt_tokens": 40, "output_tokens": 5}
{"customer": "piedpiper", "status": 200, "prompt_tokens": 250, "output_tokens": null}
{"customer": "hooli", "status": 200, "prompt_tokens": 1000, "output_tokens": 300}
```
>
> Write a function that returns prompt totals and output totals per customer, plus the number of **status 200** lines lacking either count. Label unnamed traffic `unknown`. Predict the results before running it.

> [!check]- Answer & Why
>
> 
>
```python
import json

def total_tokens(path):
    prompts = {}
    outputs = {}
    gaps = 0
    with open(path, encoding="utf-8") as log:
        for line in log:
            line = line.strip()
            if line == "":
                continue
            record = json.loads(line)
            customer = record.get("customer") or "unknown"
            prompt = record.get("prompt_tokens")
            output = record.get("output_tokens")
            if record.get("status") == 200:
                if prompt is None or output is None:
                    gaps = gaps + 1
            prompts[customer] = prompts.get(customer, 0) + (prompt or 0)
            outputs[customer] = outputs.get(customer, 0) + (output or 0)
    return prompts, outputs, gaps

print(total_tokens("exit.jsonl"))
```
>
| Customer | Prompt | Output |
| --- | --- | --- |
| hooli | 4000 | 500 |
| piedpiper | 400 | 600 |
| unknown | 40 | 5 |
>
> `gaps` is 1: the piedpiper line with `null`. The 503 line lacks counts too, but it was rejected, so it is not counted as a gap. Both column sums match the raw lines: 4440 prompt and 1105 output.

> [!question] Transfer: a different gateway  
> A second gateway writes this:
>
> 
>
```json
{"tenant": "north", "status": 200, "usage": {"input_tokens": 500000, "output_tokens": 100000}}
{"tenant": "south", "status": 200, "usage": {"input_tokens": 2000000, "output_tokens": 50000}}
{"tenant": "north", "status": 429}
{"tenant": "north", "status": 200, "usage": {"input_tokens": 1500000, "output_tokens": 150000}}
{"tenant": "south", "status": 200, "usage": null}
```
>
> 1. What does your exit function report if run on this file unchanged?
> 2. Adapt it. Then compute each tenant's cost at illustrative prices of $2 per million input tokens and $8 per million output tokens.

> [!check]- Answer & Why  
> **1.** It does not crash. It returns `({'unknown': 0}, {'unknown': 0}, 4)`. None of the expected names exist at the top level, so every `.get` returns `None`. The gap count of 4, equal to every status 200 line, is the warning that the script does not match the log.
>
> **2.** `usage` is a dictionary inside the record. `record.get("usage") or {}` supplies an empty dictionary `{}` when `usage` is absent or `null`, so the next `.get` still works.
>
> 
>
```python
import json

inputs = {}
outputs = {}
gaps = 0
with open("second.jsonl", encoding="utf-8") as log:
    for line in log:
        line = line.strip()
        if line == "":
            continue
        record = json.loads(line)
        tenant = record.get("tenant") or "unknown"
        usage = record.get("usage") or {}
        tokens_in = usage.get("input_tokens")
        tokens_out = usage.get("output_tokens")
        if record.get("status") == 200:
            if tokens_in is None or tokens_out is None:
                gaps = gaps + 1
        inputs[tenant] = inputs.get(tenant, 0) + (tokens_in or 0)
        outputs[tenant] = outputs.get(tenant, 0) + (tokens_out or 0)

for tenant in inputs:
    cost = inputs[tenant] / 1_000_000 * 2 + outputs[tenant] / 1_000_000 * 8
    print(tenant, inputs[tenant], outputs[tenant], round(cost, 2))
print("gaps:", gaps)
```
>
| Tenant | Input | Output | Cost |
| --- | --- | --- | --- |
| north | 2,000,000 | 250,000 | $2 \times 2 + 0.25 \times 8 =$ $6.00 |
| south | 2,000,000 | 50,000 | $2 \times 2 + 0.05 \times 8 =$ $4.40 |
>
> `gaps` is 1, from south's `null` usage, so south's $4.40 is a minimum. Input totals are equal, yet costs differ because output is priced separately. This is why the two counts are never merged before pricing.

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| One JSON record per line | Loop over the file and call `json.loads` on each line |
| "Totals per X" | Dictionary keyed by X, updated with `.get(key, 0) + value` |
| A field that may be absent or `null` | `record.get("field") or 0`, and count the gap |
| An unfamiliar log | Read several raw lines, including failed requests, before writing code |

**Invariants**

- Totals are created before the loop, updated inside it, and reported after it.
- Group totals add up to the total of the raw lines.
- Every filled-in or skipped value is counted and reported.

**Error traps**

- Assuming every line has every field.
- Trusting a script because it did not crash: a wrong field name produces confident zeros.
- Expecting `.get("x", 0)` to protect against `null`.
- Creating a total inside the loop, which resets it on every line.
