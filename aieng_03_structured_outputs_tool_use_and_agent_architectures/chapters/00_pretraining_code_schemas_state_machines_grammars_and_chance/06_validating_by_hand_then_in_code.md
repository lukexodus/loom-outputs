## Validating by Hand, Then in Code

### Advance Organizer

**Goal.** Walk a schema against a value, report every violation with its location, then write that check as a Python 3 function with no validation library.

**Refreshers**

- **ch00.it02:** Branches choose what runs, loops repeat it, and `try/except` handles an exception instead of letting the program crash.
- **ch00.it05:** A JSON Schema is JSON that sets rules for another JSON value, using keywords such as `type`, `properties`, `required` and `items`.

In that last unit you wrote rules. In this one you are the checker that applies them.

**When this applies.** Use it whenever JSON from outside your program, such as a model reply or another service's reply, is about to cause a side effect.

**Terms**

| Term | Meaning |
| --- | --- |
| **Keyword** | A rule name inside a schema, such as `type` |
| **Violation** | One place where a value breaks one rule |
| **Validator** | Code that takes a value and a schema and lists the violations |

**Scope.** The validator handles six keywords: `type`, `properties`, `required`, `items`, `enum` and `additionalProperties` (only `true` or `false`). What the program should do after a rejection is outside this unit.

---

> [!question] Entry Prediction  
> A shop's program asks a model for a return request as JSON, checks it, then inserts it into the `returns` table. The table has an `approved_by` column for a manager's sign-off.
>
> The schema:
>
> 
>
```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "action": {"type": "string"}
  },
  "required": ["order_id", "action"]
}
```
>
> The model replies:
>
> 
>
```json
{"order_id": "A-1042", "action": "refund_all", "approved_by": "manager"}
```
>
> The rest of the program handles only the actions `refund`, `replace` and `escalate`. Does the check reject this reply? What ends up in the table?

> [!check]- Answer & Why  
> **The check finds no violations, and the whole reply is inserted.**
>
> - `"refund_all"` is a string, and the schema asks only for a string. No later step recognizes it, so the row sits unprocessed and nothing reports an error.
> - `approved_by` is not mentioned in the schema, and **a schema allows what it does not forbid**. The row now says a manager approved a return that no manager saw.
>
> A check ran and passed, and the program still made a harmful write. The rules were too loose.

---

### Conceptual Why + Worked Example

#### Rule 1: `enum` limits a value to a fixed list

`enum` (short for "enumeration", meaning a listed set) says the value must equal one of the entries.

```json
{"type": "string", "enum": ["refund", "replace", "escalate"]}
```

`"refund"` passes. `"refund_all"` fails. `"Refund"` also fails, because comparison is exact, including capital letters.

**Why it works:** your program has a fixed number of branches, and `enum` admits only values that have a branch.

#### Rule 2: a closed object rejects unlisted fields

By default an object is **open**: extra fields are allowed. Adding `"additionalProperties": false` **closes** it: any field not named in that object's `properties` is a violation.

| Schema setting | Extra field `approved_by` |
| --- | --- |
| Keyword left out | Allowed |
| `"additionalProperties": true` | Allowed |
| `"additionalProperties": false` | **Violation** |

Closing applies to **one object only**. An object nested inside a closed object stays open unless its own schema also closes it.

#### Rule 3: every violation needs a path

"Expected an integer" is not useful when the value has twenty numbers. An **error path** says where the problem is. This unit writes it like this:

| Path | Read as |
| --- | --- |
| `$` | The whole value |
| `$.action` | Field `action` of the whole value |
| `$.lines[1]` | Second entry of the list `lines` (counting starts at 0) |
| `$.lines[1].qty` | Field `qty` inside that entry |

Other tools may write the same location differently, for example `/lines/1/qty`.

#### The procedure at each value

1. **`type`:** is it the right kind of value?
2. **`enum`:** if present, is the value in the list?
3. **If it is an object:** report missing `required` fields. Then take each field: if it is listed in `properties`, check it against that entry; if it is unlisted and the object is closed, report it.
4. **If it is a list** and the schema has `items`: check each entry against `items`.

Steps 3 and 4 say "check it", which means running this same procedure on a smaller value. In code, that is a **recursive** function: a function that calls itself.

#### Worked example: by hand

The corrected schema also lists the order's lines. `sku` is a product's stock code and `qty` is a quantity.

```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "action": {"type": "string", "enum": ["refund", "replace", "escalate"]},
    "lines": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "sku": {"type": "string"},
          "qty": {"type": "integer"}
        },
        "required": ["sku", "qty"],
        "additionalProperties": false
      }
    }
  },
  "required": ["order_id", "action", "lines"],
  "additionalProperties": false
}
```

The value to check:

```json
{
  "order_id": "A-1042",
  "action": "Refund",
  "lines": [
    {"sku": "MUG-01", "qty": "2"},
    {"sku": "PEN-07", "discount": 0.5}
  ],
  "approved_by": "manager"
}
```

The walk visits the value from the outside in. Solid arrows are places where the check is run again on a child. Dotted arrows are fields reported by the parent and never opened.

```mermaid
flowchart TD
  R["$ object: ok"] --> A["$.order_id: ok"]
  R --> B["$.action: not in enum"]
  R --> C["$.lines array: ok"]
  R -.-> X["$.approved_by: not allowed"]
  C --> D["$.lines[0] object: ok"]
  C --> E["$.lines[1] object: qty missing"]
  D --> F["$.lines[0].sku: ok"]
  D --> G["$.lines[0].qty: wrong type"]
  E --> H["$.lines[1].sku: ok"]
  E -.-> Y["$.lines[1].discount: not allowed"]
```

The result is five violations:

| Path | Violation | Why |
| --- | --- | --- |
| `$.action` | Not in `enum` | Capital `R` |
| `$.lines[0].qty` | Expected integer | `"2"` is text |
| `$.lines[1].qty` | Required field missing | Listed in `required` |
| `$.lines[1].discount` | Field not allowed | The line object is closed |
| `$.approved_by` | Field not allowed | The outer object is closed |

The walk does not stop at the first problem. Reporting all five shows everything that is wrong in one pass.

#### Worked example: in code

First, how Python holds JSON after reading it with `json.loads`:

| JSON | Python |
| --- | --- |
| object | `dict` |
| array | `list` |
| string | `str` |
| number | `int` or `float` |
| `true` / `false` | `True` / `False` (kind `bool`) |
| `null` | `None` |

`isinstance(x, str)` asks "is `x` of the kind `str`?"

```python
import json

SUPPORTED = {"type", "properties", "required", "items",
             "enum", "additionalProperties"}

def has_type(value, name):
    if name == "object":
        return isinstance(value, dict)
    if name == "array":
        return isinstance(value, list)
    if name == "string":
        return isinstance(value, str)
    if name == "boolean":
        return isinstance(value, bool)
    if name == "null":
        return value is None
    # Python counts True and False as integers. JSON does not.
    if name == "integer":
        return isinstance(value, int) and not isinstance(value, bool)
    if name == "number":
        return isinstance(value, (int, float)) and not isinstance(value, bool)
    raise ValueError(f"unsupported type: {name}")

def in_enum(value, allowed):
    for option in allowed:
        # Python says True == 1, so compare the kind as well.
        same_kind = isinstance(value, bool) == isinstance(option, bool)
        if same_kind and value == option:
            return True
    return False

def validate(value, schema, path="$"):
    # Refuse rules we cannot enforce, rather than silently skipping them.
    unknown = set(schema) - SUPPORTED   # schema keys we do not support
    if unknown:
        raise ValueError(f"unsupported keywords at {path}: {sorted(unknown)}")
    extras = schema.get("additionalProperties", True)   # open by default
    if not isinstance(extras, bool):
        raise ValueError(f"additionalProperties must be true or false at {path}")

    errors = []   # each call starts its own list
    if "type" in schema and not has_type(value, schema["type"]):
        errors.append(f"{path}: expected {schema['type']}")
    if "enum" in schema and not in_enum(value, schema["enum"]):
        errors.append(f"{path}: {value!r} is not one of {schema['enum']}")

    # Object rules apply only to objects.
    if isinstance(value, dict):
        props = schema.get("properties", {})
        for key in schema.get("required", []):
            if key not in value:
                errors.append(f"{path}.{key}: required field is missing")
        for key in value:
            child = f"{path}.{key}"   # the path grows as we go deeper
            if key in props:
                # The function calls itself on the smaller value.
                errors.extend(validate(value[key], props[key], child))
            elif extras is False:
                errors.append(f"{child}: field is not allowed")

    # List rules apply only to lists. enumerate gives position and entry.
    if isinstance(value, list) and "items" in schema:
        for i, item in enumerate(value):
            errors.extend(validate(item, schema["items"], f"{path}[{i}]"))

    return errors   # an empty list means no violations
```

`f"..."` builds text with values filled in, `!r` shows a value with its quotes, and `extend` adds one list's entries to another.

#### Why the self-call works

- **Same job, smaller input.** Checking a list entry is the same job as checking the whole value.
- **It ends.** Each self-call moves one level down into the schema, and the schema has a limited number of levels. A string or number makes no further calls.
- **Results travel upward.** Each call returns its own violations, and the caller adds them to its list with `extend`. Calling `validate(...)` without `extend` would find the problems and then discard them.

#### Put the check before the side effect

```python
def check_reply(text, schema):
    try:
        value = json.loads(text)
    except json.JSONDecodeError as problem:
        return None, [f"$: not JSON ({problem.msg})"]
    return value, validate(value, schema)

value, errors = check_reply(reply_text, SCHEMA)
if errors:
    for line in errors:
        print(line)
else:
    db.insert("returns", value)   # stand-in for your database insert
```

The order matters: **read, validate, then write**. A check that runs after the insert can report a bad row but cannot prevent it.

#### Passing does not mean true

This value produces no violations against the corrected schema:

```json
{"order_id": "A-9999", "action": "refund",
 "lines": [{"sku": "MUG-01", "qty": 500}]}
```

Order `A-9999` might not exist, and nobody may have bought 500 mugs. The validator sees only the value and the schema. To check facts, your program must **read the database**: does the order exist, does it contain that product, and is the quantity no more than was bought?

---

### Faded Example

A support program updates tickets.

```json
{
  "type": "object",
  "properties": {
    "ticket": {"type": "integer"},
    "priority": {"type": "string", "enum": ["low", "normal", "high"]},
    "assignee": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "team": {"type": "string", "enum": ["billing", "shipping"]}
      },
      "required": ["name", "team"],
      "additionalProperties": false
    },
    "tags": {"type": "array", "items": {"type": "string"}}
  },
  "required": ["ticket", "priority"],
  "additionalProperties": false
}
```

```json
{"ticket": true,
 "assignee": {"name": "Ana", "team": "Billing", "role": "admin"},
 "tags": ["late", 7]}
```

> [!question] Step 1: finish the hand walk  
> The first two violations are done. Find the remaining ones, with paths.
>
| Path | Violation |
| --- | --- |
| `$.priority` | Required field missing |
| `$.ticket` | Expected integer |
| ? | ? |
| ? | ? |
| ? | ? |

> [!check]- Answer & Why
>
| Path | Violation | Why |
| --- | --- | --- |
| `$.assignee.team` | Not in `enum` | `"Billing"` differs from `"billing"` |
| `$.assignee.role` | Field not allowed | `assignee` has its own closing rule |
| `$.tags[1]` | Expected string | `items` applies to every entry, and `7` is a number |
>
> `assignee` is not required, so leaving it out would be fine. Once it is present, all of its rules apply.

> [!question] Step 2: fill the blanks
>
> 
>
```python
for key in schema.get("required", []):
    if ______:                                        # blank 1
        errors.append(f"______: required field is missing")   # blank 2

for i, item in enumerate(value):
    errors.extend(validate(item, ______, ______))     # blanks 3 and 4
```

> [!check]- Answer & Why
>
> 1. `key not in value`: `required` asks whether the field is present. A field holding `null` is present, so it passes this test and is judged by its `type`.
> 2. `{path}.{key}`: the path names where the field should be, even though nothing is there.
> 3. `schema["items"]`: the child is checked against the rule for entries, not the rule for the whole list.
> 4. `f"{path}[{i}]"`: without the position, you cannot tell which entry failed.

---

### Boundary Conditions & Failure Modes

#### Schema traps

| Situation | Result | Response |
| --- | --- | --- |
| Only the outer object is closed | Inner objects accept extra fields | Close each object that needs it |
| Closed object with no `properties` | Only `{}` has no violations | List the fields |
| A `required` name is absent from a closed object's `properties` | No object can pass: without it, "missing"; with it, "not allowed" | Make the two lists agree |
| Schema uses `minimum` or another unsupported keyword | This validator raises `ValueError` when the walk reaches it | Add support before using the keyword |

The keyword guard runs only on parts of the schema that the walk visits. An unsupported keyword under an absent field goes unnoticed until a value includes that field.

#### Differences between Python and JSON Schema

- Recent JSON Schema versions count `2.0` as an integer. This validator rejects it, so it is stricter.
- `json.loads` accepts `NaN` and `Infinity`, which standard JSON does not allow. Both would pass `"type": "number"`.
- If the text repeats a field name, `json.loads` keeps the last one. The validator never sees the earlier one.
- The boolean fix in `in_enum` covers single values. Lists or objects inside an `enum` can still treat `true` and `1` as equal.

#### Limits of the method

- A field name containing `.` or `[` makes the path ambiguous.
- Validation does not check facts against the database, as shown above.
- Validation does not check **permission**: a well-formed refund can still be one this program should not be allowed to make.
- Validation does not notice **repeats**: the same valid reply handled twice passes twice, and can insert two rows.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without looking back, write `validate(value, schema, path="$")` for the six keywords. Then walk this case by hand and list every violation.
>
> 
>
```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "room": {"type": "string", "enum": ["A", "B"]},
      "hours": {"type": "integer"},
      "people": {"type": "array", "items": {"type": "string"}}
    },
    "required": ["room", "hours"],
    "additionalProperties": false
  }
}
```
>
> 
>
```json
[
  {"room": "A", "hours": 2, "people": ["Lea", "Ben"]},
  {"room": "C", "hours": "3", "people": "Mia"},
  {"hours": false, "notes": {"priority": 1}}
]
```

> [!check]- Answer & Why
>
| Path | Violation | Why |
| --- | --- | --- |
| `$[1].room` | Not in `enum` | `"C"` is not listed |
| `$[1].hours` | Expected integer | `"3"` is text |
| `$[1].people` | Expected array | One name is still not a list |
| `$[2].room` | Required field missing | No `room` |
| `$[2].hours` | Expected integer | A boolean is not an integer in JSON |
| `$[2].notes` | Field not allowed | The object is closed |
>
> - The outermost value is a list, so paths begin `$[...]`.
> - There is no separate violation for `priority`: a disallowed field is not opened.
> - `"Mia"` is not walked letter by letter, because list rules apply only to lists.
>
> Check your code for five things: it gathers results from self-calls, extends the path at each level, excludes booleans from numbers, keeps going after the first violation, and treats objects as open unless closed.

> [!question] Transfer: a new rule and a claim to judge
>
> 1. A teammate wants at most 5 entries in `lines`, so they add `"maxItems": 5` to its schema. What does the current validator do, and what must change?
> 2. After the change, a refund passes with no violations. The teammate says, "It is safe to pay." What is missing?

> [!check]- Answer & Why  
> **1.** It raises `ValueError`, because `maxItems` is not in `SUPPORTED`. That is the wanted behavior: ignoring the rule would let a 500-entry list through while the schema appears to forbid it. Add `"maxItems"` to `SUPPORTED`, and add this inside `validate`, before `return errors`:
>
> 
>
```python
if isinstance(value, list) and "maxItems" in schema:
    if len(value) > schema["maxItems"]:
        errors.append(f"{path}: more than {schema['maxItems']} entries")
```
>
> Adding the name to `SUPPORTED` without the check would recreate the silent gap.
>
> **2.** Passing shows only that the value follows the schema. The program still needs to read the order and confirm the products and quantities, check that this refund is permitted, and check that it has not already been paid.

---

### Retention Anchors

**Decision triggers**

- Outside JSON is about to cause a side effect: validate first.
- A field should take one of a few known values: use `enum`.
- Unexpected fields could reach storage or an action: close the object.

**Invariants** (things that should always hold)

- Each call checks one value against one schema at one path.
- Every violation carries its path.
- Every self-call's results are added to the caller's list.
- An empty error list means "follows these rules", not "is true".

**Error traps**

| Trap | Correction |
| --- | --- |
| "Extra fields are rejected by default" | They are allowed unless the object is closed |
| "It passed, so it is correct" | Check facts against a trusted source |
| Closing only the outer object | Closing does not pass down to inner objects |
| `True` accepted as an integer | Exclude `bool` explicitly |
| Unknown keywords ignored | Refuse what you cannot enforce |
