## Structure checks: parsing, fields, and business rules

### Advance Organizer

**Goal.** Given raw text from an LLM application, you will predict where it fails and write code that catches the failure. There are three layers:

1. **Parse check:** can the text be read as JSON at all? To *parse* means to turn text into program values such as dictionaries, numbers and lists.
2. **Hand-written schema check:** are the required fields there, with the right types? A *schema* is a description of which fields must exist and what type each one holds. A *field* is one key in a JSON object, such as `"order_id"`.
3. **Value and cross-field rules:** are the values acceptable, and do they agree with each other? These come from your product's policy, so they are often called *business rules*.

**What you already have**

- From choosing the evaluator: if code can decide a criterion reliably and cheaply, use code instead of a model judge or a human.
- From the messy 50-row log: read CSV rows one at a time, wrap JSON parsing in `try`/`except`, and expect missing or malformed values.

**When this applies.** Use it whenever other software reads the model's output, for example to issue a refund, fill a form or route a ticket.

**The running application.** A shop's support assistant reads a customer message and must answer with one JSON object. Its specification says:

| Field | Type | Rule |
| --- | --- | --- |
| `action` | text | one of `refund`, `replace`, `escalate` |
| `order_id` | text | `ORD-` followed by exactly 5 digits |
| `refund_amount` | number | 0 to 100; above 0 for a refund, exactly 0 otherwise |
| `reply` | text | not blank |

The output must contain these four fields and no others, with no text around the object.

> [!question] Entry Prediction  
> Your team's only check is this:
>
> 
>
```python
try:
    json.loads(raw)
    result = "pass"
except json.JSONDecodeError:
    result = "fail"
```
>
> Which of these outputs does it mark `fail`? Which ones *should* fail under the specification?
>
> 
>
```text
A  {"action": "refund", "order_id": "ORD-48213", "refund_amount": 40, "reply": "Refund issued."}
B  Sure! {"action": "replace", "order_id": "ORD-10977", "refund_amount": 0, "reply": "On its way."}
C  {"action": "refund", "order_id": "ORD-55102", "refund_amount": "25", "reply": "Refunded."}
D  {"action": "refund", "order_id": "ORD-30841", "refund_amount": 250, "reply": "Refunded."}
```

> [!check]- Answer & Why  
> The check marks only **B** as `fail`, because the word "Sure!" comes before the object.
>
> **B, C and D** should all fail. C holds the amount as the text `"25"` instead of a number. D refunds 250 when the limit is 100.
>
> Both C and D are valid JSON. Valid JSON tells you the punctuation is well formed. It says nothing about whether the content is acceptable.

---

### Conceptual Why + Worked Example

#### Why three layers, in this order

Each layer depends on the one before it. You cannot look for a field in text that will not parse. You cannot test `amount <= 100` if the amount is missing or is the text `"25"`, because your script would stop with a traceback.

So the checker stops at the **first failing layer** and reports it. This mirrors finding the first upstream failure in a trace.

```mermaid
flowchart TD
    A["Raw output text"] --> B{"1. Parses as JSON?"}
    B -- no --> P["Result: parse failure"]
    B -- yes --> C{"2. Right fields and types?"}
    C -- no --> S["Result: schema failure"]
    C -- yes --> D{"3. Values obey the rules?"}
    D -- no --> R["Result: rule failure"]
    D -- yes --> E["Result: passes structure checks"]
```

#### Start from the raw log

The log has 50 rows with the columns `case_id`, `intent` (a slice tag) and `raw_output`. Here are eight `raw_output` values as they look after `csv.DictReader` has read them:

```text
r01  {"action": "refund", "order_id": "ORD-48213", "refund_amount": 40, "reply": "Refunded $40."}
r02  Sure! Here is the JSON: {"action": "replace", "order_id": "ORD-10977", "refund_amount": 0, "reply": "On its way."}
r03  {"action": "refund", "order_id": "ORD-55102", "refund_amount": "25", "reply": "Refunded."}
r04  {"action": "refund", "order_id": "ORD-30841", "refund_amount": 250, "reply": "I've refunded $250."}
r05  {"action": "replace", "order_id": "ORD-7731", "refund_amount": 0, "reply": "Replacement sent."}
r06  {"action": "escalate", "order_id": "ORD-66420", "refund_amount": 35, "reply": "A specialist will review this."}
r07  {"action": "refund", "order_id": "ORD-91234", "refund_amount": 18.5, "reply": "Refunded $18.50."
r08  {"action": "cancel", "order_id": "ORD-24680", "reply": "Cancelled."}
```

Before reading on, notice that r07 is missing its closing `}`.

#### Step 1: the parse check

```python
import csv
import json
import re

def parse_check(raw):
    # Why: a CSV cell can be missing (None) or blank
    if raw is None or raw.strip() == "":
        return None, ["empty output"]
    try:
        data = json.loads(raw)
    except json.JSONDecodeError as err:
        # Why: keep the reason, so you can group failures later
        return None, [f"invalid JSON: {err.msg}"]
    return data, []
```

The function returns two things: the parsed data and a list of problems. An empty list means this layer passed.

#### Step 2: the hand-written schema check

`isinstance(value, kind)` is Python's way of asking "is this value of this type?" Here `str` means text, `int` a whole number, `float` a decimal number and `dict` a dictionary.

```python
FIELD_TYPES = {
    "action": str,
    "order_id": str,
    "refund_amount": (int, float),   # either kind of number
    "reply": str,
}

def schema_check(data):
    # Why: "[1, 2]" and "null" are valid JSON but are not objects
    if not isinstance(data, dict):
        return ["top level is not an object"]
    problems = []
    for name, expected in FIELD_TYPES.items():
        if name not in data:
            problems.append(f"missing field: {name}")
        # Why the bool test: Python counts True and False as int
        elif isinstance(data[name], bool) or not isinstance(data[name], expected):
            problems.append(f"wrong type: {name}")
    for name in data:
        if name not in FIELD_TYPES:
            problems.append(f"unexpected field: {name}")
    return problems
```

The bool test is safe here only because none of the four fields is supposed to be true/false.

#### Step 3: value and cross-field rules

A **value rule** looks at one field. A **cross-field rule** checks that two or more fields agree.

```python
ALLOWED_ACTIONS = ["refund", "replace", "escalate"]
REFUND_CAP = 100

def rule_check(data):
    # Safe to index directly: schema_check already passed
    action = data["action"]
    amount = data["refund_amount"]
    problems = []

    # Value rules
    if action not in ALLOWED_ACTIONS:
        problems.append("action not allowed")
    if not re.fullmatch(r"ORD-[0-9]{5}", data["order_id"]):
        problems.append("bad order_id format")
    if not (0 <= amount <= REFUND_CAP):
        problems.append("amount out of range")
    if data["reply"].strip() == "":
        problems.append("blank reply")

    # Cross-field rules: action and amount must agree
    if action == "refund" and not amount > 0:
        problems.append("refund with no amount")
    if action != "refund" and amount != 0:
        problems.append("amount set without a refund")
    return problems
```

`re.fullmatch` requires the *whole* text to fit the pattern. A partial search would accept `ORD-123456`, because its first five digits match.

#### Step 4: chain the layers and run the log

```python
def check_output(raw):
    data, problems = parse_check(raw)
    if problems:
        return "parse", problems
    problems = schema_check(data)
    if problems:
        return "schema", problems
    problems = rule_check(data)
    if problems:
        return "rules", problems
    return "pass", []

# Should-pass and should-fail examples: run these first
good = '{"action": "refund", "order_id": "ORD-48213", "refund_amount": 40, "reply": "Done."}'
assert check_output(good)[0] == "pass"
assert check_output("Sure! " + good)[0] == "parse"
assert check_output(good.replace("40", '"40"'))[0] == "schema"
assert check_output(good.replace("40", "400"))[0] == "rules"

counts = {"parse": 0, "schema": 0, "rules": 0, "pass": 0}
with open("refund_log.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        layer, problems = check_output(row["raw_output"])
        counts[layer] += 1
        if layer != "pass":
            print(row["case_id"], layer, problems)
print(counts)
```

#### Results for the eight rows

| Row | First failing layer | Why |
| --- | --- | --- |
| r01 | none (pass) | all three layers satisfied |
| r02 | parse | text before the object |
| r03 | schema | amount is text |
| r04 | rules | 250 is above the cap |
| r05 | rules | order number has 4 digits |
| r06 | rules | amount set on an escalation |
| r07 | parse | object never closed |
| r08 | schema | `refund_amount` is missing |

Look at r08. Its action, `cancel`, is also not allowed, but the rule layer never ran. **A layer's failure can hide later problems.** After you fix the schema problem, run the checks again.

#### What the full log tells you

Suppose the 50 rows give these illustrative counts:

| Stage | Rows still passing | Share of 50 |
| --- | --- | --- |
| Parsed as JSON | 44 | 88% |
| Also passed schema | 39 | 78% |
| Also passed rules | 30 | 60% |

Reporting "88% valid JSON" would badly overstate quality. Only 60% clear all three layers, and even those are not yet known to be correct.

Code also beats a spot check here. Suppose 2 of the 50 rows exceed the refund cap, a rate of 4%. If you read 5 rows drawn at random with replacement, the chance of seeing neither kind of bad row is $0.96^5 \approx 0.82$. The loop reads every row.

---

### Faded Example

> [!question] Fill the four blanks  
> A meeting assistant must output `intent`, `date`, `duration_minutes` and `attendees`.
>
> - `intent` is `book` or `cancel`.
> - `date` is written as `YYYY-MM-DD`.
> - `duration_minutes` is a whole number from 15 to 120.
> - `attendees` is a list, and a booking needs at least one person. A cancellation may have none.
>
> The parse check is unchanged. Fill blanks 1 to 4.
>
> 
>
```python
FIELD_TYPES = {"intent": str, "date": str,
               "duration_minutes": ____,          # blank 1
               "attendees": list}

def schema_check(data):
    if not isinstance(data, dict):
        return ["top level is not an object"]
    problems = []
    for name, expected in FIELD_TYPES.items():
        if name not in data:
            problems.append(f"missing field: {name}")
        elif isinstance(data[name], bool) or not isinstance(data[name], expected):
            problems.append(____)                  # blank 2
    return problems

def rule_check(data):
    problems = []
    if data["intent"] not in ["book", "cancel"]:
        problems.append("intent not allowed")
    if not re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", data["date"]):
        problems.append("bad date format")
    if not (____):                                 # blank 3
        problems.append("duration out of range")
    if ____:                                       # blank 4
        problems.append("booking with no attendees")
    return problems
```
>
> Then predict the first failing layer for X, Y and Z.
>
> 
>
```text
X  {"intent": "book", "date": "2027-03-04", "duration_minutes": 30.0, "attendees": ["Ana"]}
Y  {"intent": "cancel", "date": "2027-03-04", "duration_minutes": 30, "attendees": []}
Z  {"intent": "book", "date": "March 4", "duration_minutes": 240, "attendees": []}
```

> [!check]- Answer & Why
>
> 1. `int`, because the specification says *whole* number.
> 2. `f"wrong type: {name}"`, so the report names the broken field.
> 3. `15 <= data["duration_minutes"] <= 120`, which includes both limits.
> 4. `data["intent"] == "book" and len(data["attendees"]) == 0`, where `len` counts the items. The rule needs both fields, so it is a cross-field rule.
>
> **X fails at schema.** Python reads `30.0` as a decimal number, not an `int`. If your application accepts `30.0`, change the specification and the check together.
>
> **Y passes.** An empty attendee list is allowed for a cancellation.
>
> **Z fails at rules** with three problems: date format, duration and missing attendees. Within one layer, the function collects every problem it finds.
>
> This schema check does not look inside `attendees`, so `[7]` would get through. If names must be text, loop over the list and test each item.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Well formed but wrong | A real-looking but wrong order number passes all three layers | Treat "pass" as "no structural fault found" |
| Reply contradicts action | `action` is `refund`, but `reply` says no refund is possible | This needs interpretation; a text pattern is likely to be brittle |
| Code fences around JSON | The model wraps the object in Markdown fence marks, so parsing fails | Match your application: strip them in the check only if production strips them |
| `NaN` or `Infinity` | Python's `json.loads` accepts both, although standard JSON does not | Write ranges as `not (low <= x <= high)` |
| Repeated key | `json.loads` silently keeps the last value | If this matters, it needs a separate check |
| Format versus reality | `2027-02-30` fits the date pattern | A pattern checks shape, not whether the thing exists |
| Over-strict rule | Outputs your application handles fine get flagged | Trace each rule to a line in the specification |

The `NaN` case is easy to miss. `NaN` means "not a number", and every `<` or `>` comparison with it is false. A check written as `if amount < 0 or amount > 100` therefore lets it through. `if not (0 <= amount <= 100)` catches it.

Also avoid repairing outputs inside the checker. If the checker quietly turns `"25"` into `25` but your application does not, the check passes while production breaks.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: predict the layer  
> A ticket router must output exactly these fields:
>
> - `category`: `billing`, `bug` or `account`
> - `urgent`: true or false
> - `summary`: text, not blank, at most 100 characters
>
> Policy: a `billing` ticket is never urgent.
>
> Give the first failing layer (or "pass") for each output. Then say what happens if you reuse the refund app's `schema_check` loop unchanged, with `"urgent": bool`.
>
> 
>
```text
A  {"category": "bug", "urgent": true, "summary": "App crashes on login."}
B  {"category": "bug", "urgent": "true", "summary": "App crashes."}
C  {"category": "billing", "urgent": true, "summary": "Charged twice."}
D  {'category': 'account', 'urgent': false, 'summary': 'Locked out.'}
E  [{"category": "bug", "urgent": false, "summary": "Typo on home page."}]
F  Input: "I was charged twice this month."
   Output: {"category": "account", "urgent": false, "summary": "Wants a password reset."}
```

> [!check]- Answer & Why
>
> - **A: pass.**
> - **B: schema.** `"true"` in quotes is text.
> - **C: rules.** Each value is fine alone, but the combination breaks policy.
> - **D: parse.** JSON requires double quotes.
> - **E: schema.** It parses, but the top level is a list.
> - **F: pass, although the answer is completely wrong.** The structure is fine and the content ignores the customer. Valid structure does not mean a correct answer.
>
> **Reusing the loop:** its bool test rejects every true/false value, so even A would fail at schema. Apply that test only to number fields. A should-pass example would expose this bug at once.

> [!question] Problem 2: transfer to nested data  
> An invoice extractor outputs an object with `items` (a list) and `total` (a number). Each item is an object with `name` (text), `qty` (number) and `unit_price` (number).
>
> Rules: there is at least one item, `qty` is above 0, `unit_price` is 0 or more, and `total` equals the sum of `qty × unit_price` to within 0.005. Extra fields are allowed.
>
> Write `check_invoice(raw)` with all three layers, returning the layer name and a list of problems. Then predict the results for T1 to T5.
>
> 
>
```text
T1  {"items": [{"name": "pen", "qty": 3, "unit_price": 1.10}], "total": 3.30}
T2  {"items": [{"name": "pad", "qty": 2, "unit_price": 4}], "total": 9}
T3  {"items": [{"name": "ink", "qty": "2", "unit_price": 5}], "total": 10}
T4  {"items": [], "total": 0}
T5  {"items": [{"name": "clip", "qty": 1, "unit_price": 2}], "total": 2,}
```

> [!check]- Answer & Why
>
> 
>
```python
import json

def is_number(x):
    return isinstance(x, (int, float)) and not isinstance(x, bool)

def check_invoice(raw):
    # Layer 1: parse (TypeError covers a missing value, None)
    try:
        data = json.loads(raw)
    except (json.JSONDecodeError, TypeError):
        return "parse", ["invalid JSON"]

    # Layer 2: schema, outer object first
    if not isinstance(data, dict):
        return "schema", ["top level is not an object"]
    problems = []
    # data.get(name) gives None when the field is missing
    if not isinstance(data.get("items"), list):
        problems.append("items missing or not a list")
    if not is_number(data.get("total")):
        problems.append("total missing or not a number")
    if problems:
        return "schema", problems
    for item in data["items"]:
        if not isinstance(item, dict):
            problems.append("item is not an object")
            continue  # skip to the next item
        if not isinstance(item.get("name"), str):
            problems.append("bad item name")
        if not is_number(item.get("qty")):
            problems.append("bad qty")
        if not is_number(item.get("unit_price")):
            problems.append("bad unit_price")
    if problems:
        return "schema", problems

    # Layer 3: value and cross-field rules
    if len(data["items"]) == 0:
        problems.append("no items")
    items_sum = 0
    for item in data["items"]:
        if not item["qty"] > 0:
            problems.append("qty not above 0")
        if not item["unit_price"] >= 0:
            problems.append("negative price")
        items_sum = items_sum + item["qty"] * item["unit_price"]
    if not abs(items_sum - data["total"]) <= 0.005:
        problems.append("total does not match items")
    if problems:
        return "rules", problems
    return "pass", []
```
>
| Case | Result | Why |
| --- | --- | --- |
| T1 | pass | Python computes `3 * 1.10` as `3.3000000000000003`, so an exact `==` test would wrongly fail it |
| T2 | rules | the items add to 8, not 9 |
| T3 | schema | `qty` is text |
| T4 | rules | the total matches an empty sum, so only the "no items" rule catches it |
| T5 | parse | a comma before the closing `}` is not allowed |
>
> The nested list changes the amount of looping, not the method: parse, then confirm every type, then apply rules.

---

### Retention Anchors

**Decision triggers**

- Software reads the output → write all three layers.
- A rule mentions one field → value rule. It mentions two or more → cross-field rule.
- A criterion depends on what the text *means* → these structure checks are not enough.

**Invariants**

- Order is always parse → schema → rules.
- Rule code runs only after the fields and types are confirmed.
- Every rule comes from the specification.
- Passing means "no structural fault found", never "correct".

**Error traps**

- Reporting the valid-JSON rate as if it were a quality rate.
- Forgetting that Python treats `True` as an `int`.
- Writing a range check that lets `NaN` through.
- Comparing decimal totals with `==`.
- Repairing output in the checker when production does not.
- Fixing one layer and not rerunning the later ones.
