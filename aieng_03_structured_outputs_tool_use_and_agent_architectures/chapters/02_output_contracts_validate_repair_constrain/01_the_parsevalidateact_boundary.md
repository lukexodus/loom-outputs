## The Parse–Validate–Act Boundary

### Advance Organizer

**Goal.** Write one gateway function such that no unvalidated model value can reach a tool.

**Prerequisites.**

- **ch00.it06, Validating by Hand, Then in Code:** a recursive function walks a value alongside its schema (the description of the allowed structure) and reports the path to an offending value.
- **ch01.it03, Malformed and Misleading Tool JSON:** find the first step where a run diverged, which is often earlier than the step where the symptom appeared.

**When this applies.** Use it whenever model-written text influences what code does: which tool runs, what goes into a database, which address is called, which file is opened.

**Three terms used throughout.**

| Term | Meaning |
| --- | --- |
| **Trust boundary** | The line in your program between text the model wrote and code that acts on it. Nothing crosses unchecked. |
| **Parse, then validate, then act** | Turn text into a value, confirm the value is an allowed call, and only then run anything. |
| **Typed result** | A return value with one of two fixed shapes: an accepted object, or a structured error saying what failed and where. |

> [!question] Entry Prediction  
> This harness runs a support agent's tool calls. `refunds` stands in for a database table.
>
> 
>
```python
import json
refunds = []

def issue_refund(order_id, amount_cents):
    refunds.append({"order_id": order_id, "amount_cents": amount_cents})  # write 1
    dollars = amount_cents / 100
    print(f"payment API: refund {dollars:.2f} on {order_id}")             # write 2 (stand-in)

def naive_dispatch(raw):
    call = json.loads(raw)
    if call["tool"] == "issue_refund":
        issue_refund(**call["args"])   # ** passes each key as a named argument

naive_dispatch('{"tool": "issue_refund", "args": {"order_id": "A-1042", "amount_cents": "15000"}}')
```
>
> What is in `refunds` afterwards, and was the payment sent?

> [!check]- Answer & Why  
> `refunds` holds one row. **No payment was sent.**
>
| Order | Event | State of the world |
| --- | --- | --- |
| 1 | Model writes `"amount_cents": "15000"` (text, not a number) | Unchanged |
| 2 | `json.loads` succeeds, because the text is valid JSON | Unchanged |
| 3 | Row appended to `refunds` | **Database says refunded** |
| 4 | `"15000" / 100` raises `TypeError` | **No money moved** |
>
> The first divergence is event 1. The symptom appears at event 4, after a write has already persisted. If the run is restarted and the model then sends a correct call, a second row appears: a retried write.

### Conceptual Why + Worked Example

#### Parsing answers only one question

Parsing asks, "Is this text JSON?" It does not ask, "Is this a call I allow?" Each input below is accepted by Python's `json.loads`.

| `args` sent to `issue_refund` | What the naive harness does |
| --- | --- |
| `{"order_id": "A-1042", "amount_cents": true}` | Python treats `True` as 1: pays 0.01 and raises no error |
| `{"order_id": null, "amount_cents": 500}` | Records and sends a refund tied to no order |
| `{"order_id": "A-1042", "amount_cents": 500, "amount_cents": 50000}` | Silently keeps the last value, 50000 |
| `{"order_id": "A-1042", "amount_cents": NaN}` | Accepts `NaN`, which standard JSON does not allow |

A system prompt saying "reply with valid JSON" shifts next-token shares but guarantees nothing. As an illustration, if each call is correct with chance 0.98 and calls fail independently, the chance of at least one bad call in 20 is $1 - 0.98^{20} \approx 0.33$.

Asking the model to double-check its own call does not create a boundary either. The verdict is more model text, on the untrusted side of the line.

#### Why the order is fixed

- **Parse first**, because checks on keys and types need a value, not a string.
- **Validate everything before acting**, because a later check cannot undo an earlier write.
- **Act in one place only**, because a second route to a tool is a route around the checks.

```mermaid
flowchart LR
    M["Model text<br/>(untrusted)"] --> P
    subgraph G["Checks: no side effects"]
        P{"Parse"} -->|ok| V{"Validate"}
    end
    P -->|fail| E["Error: nothing changed"]
    V -->|fail| E
    V -->|ok| A{"Act"}
    A -->|returns| R["Accepted: tool output"]
    A -->|raises| U["Error: outcome unknown"]
```

#### Worked example, part 1: strict parsing and validation

```python
import json
import math

def reject_constant(text):              # called for NaN, Infinity, -Infinity
    raise ValueError(f"{text} is not allowed")

def unique_keys(pairs):                 # called with each object's key/value pairs
    obj = {}
    for key, value in pairs:
        if key in obj:                  # two values for one key is ambiguous: refuse
            raise ValueError(f"duplicate key: {key}")
        obj[key] = value
    return obj

def parse_strict(raw):
    return json.loads(raw, parse_constant=reject_constant,
                      object_pairs_hook=unique_keys)

TYPES = {"object": dict, "array": list, "string": str,
         "integer": int, "number": (int, float), "boolean": bool}

def validate(value, schema, path="$"):
    """Return None if value fits schema, else (path, message)."""
    kind = schema["type"]
    if not isinstance(value, TYPES[kind]):
        return path, f"expected {kind}"
    if isinstance(value, bool) and kind != "boolean":   # True also counts as an int
        return path, f"expected {kind}"
    if isinstance(value, float) and not math.isfinite(value):  # 1e400 parses as infinity
        return path, "number must be finite"
    if "enum" in schema and value not in schema["enum"]:
        return path, "not an allowed value"
    if kind == "object":                # every object is treated as closed
        for key in schema.get("required", []):
            if key not in value:
                return f"{path}.{key}", "missing"
        for key, item in value.items():
            if key not in schema["properties"]:
                return f"{path}.{key}", "unexpected key"
            error = validate(item, schema["properties"][key], f"{path}.{key}")
            if error:
                return error
    if kind == "array":
        for i, item in enumerate(value):
            error = validate(item, schema["items"], f"{path}[{i}]")
            if error:
                return error
    return None
```

This validator rejects `40.0` as an integer. That is deliberately stricter than the JSON Schema standard.

#### Worked example, part 2: the gateway

```python
refunds = []

def get_order(order_id):
    return {"order_id": order_id, "total_cents": 15000}

def issue_refund(order_id, amount_cents):
    refunds.append({"order_id": order_id, "amount_cents": amount_cents})
    print(f"payment API: refund {amount_cents / 100:.2f} on {order_id}")
    return {"refunded_cents": amount_cents}

def closed(properties):                 # object schema: all keys required, no extras
    return {"type": "object", "properties": properties,
            "required": list(properties), "additionalProperties": False}

TEXT = {"type": "string"}
WHOLE = {"type": "integer"}

# A dictionary can store a function, to be called later.
TOOLS = {
    "get_order":    {"run": get_order,
                     "args": closed({"order_id": TEXT})},
    "issue_refund": {"run": issue_refund,
                     "args": closed({"order_id": TEXT, "amount_cents": WHOLE})},
}

def fail(stage, path, message):
    return {"ok": False, "stage": stage, "path": path, "message": message}

def check(raw, allowed):
    """Parse and validate. Changes nothing."""
    # 1. PARSE: every way the parser can fail becomes a result, not a crash.
    try:
        call = parse_strict(raw)
    except (ValueError, TypeError, RecursionError) as e:  # bad text, not text, too deep
        return fail("parse", "$", str(e))

    # 2. VALIDATE: the outer object first. It may be a list or a number.
    if not isinstance(call, dict) or sorted(call) != ["args", "tool"]:
        return fail("validate", "$", "expected exactly the keys tool and args")

    name = call["tool"]
    # Test the type first: looking up a list in a dictionary raises TypeError.
    if not isinstance(name, str) or name not in TOOLS:
        return fail("validate", "$.tool", "unknown tool")
    # Permission comes from OUR code (allowed), never from the model's text.
    if name not in allowed:
        return fail("validate", "$.tool", "not permitted in this run")

    error = validate(call["args"], TOOLS[name]["args"], "$.args")
    if error:
        return fail("validate", error[0], error[1])
    return {"ok": True, "tool": name, "args": call["args"]}

def gateway(raw, allowed):
    """The only place in the program that runs a tool."""
    result = check(raw, allowed)
    if not result["ok"]:
        return result
    # 3. ACT: only the validated values are used from here on.
    try:
        output = TOOLS[result["tool"]]["run"](**result["args"])
    except Exception as e:              # the tool may have written before failing
        return fail("act", "$", f"{type(e).__name__}: {e}")
    return {"ok": True, "tool": result["tool"], "output": output}
```

Running the failing input from the Entry Prediction:

```python
raw = '{"tool": "issue_refund", "args": {"order_id": "A-1042", "amount_cents": "15000"}}'
print(gateway(raw, {"get_order", "issue_refund"}))
print(refunds)
```

```plaintext
{'ok': False, 'stage': 'validate', 'path': '$.args.amount_cents', 'message': 'expected integer'}
[]
```

The stage name carries information. A `parse` or `validate` failure means **no tool ran**. An `act` failure means a write **may have happened**, so repeating the call blindly risks doing it twice.

### Faded Example

A helpdesk agent has one write tool. Fill blanks **A** to **E**, reusing `parse_strict`, `validate`, `closed`, `TEXT` and `fail`.

```python
tickets = {"T-7": {"status": "open", "tags": []}}

def set_status(ticket_id, status, tags):
    tickets[ticket_id] = {"status": status, "tags": tags}
    return {"saved": ticket_id}

STATUS_ARGS = closed({
    "ticket_id": TEXT,
    "status": {"type": "string", "enum": ["open", "waiting", "closed"]},
    "tags": {"type": "array", "items": TEXT},
})

def ticket_gateway(raw):
    try:
        call = parse_strict(raw)
    except ____A____ as e:
        return fail("parse", "$", str(e))
    if ____B____:
        return fail("validate", "$", "wrong outer object")
    if ____C____:
        return fail("validate", "$.tool", "unknown tool")
    error = ____D____
    if error:
        return fail("validate", error[0], error[1])
    ____E____        # act, and always return a result
```

> [!question] Fill the blanks, then predict  
> After filling A to E, give the `stage` and `path` for this input:  
> `{"tool": "set_status", "args": {"ticket_id": "T-7", "status": "done", "tags": ["vip", 3]}}`

> [!check]- Answer & Why  
> **A:** `(ValueError, TypeError, RecursionError)`. Catching only the JSON decoding error would miss a non-text reply such as `None`.
>
> **B:** `not isinstance(call, dict) or sorted(call) != ["args", "tool"]`. The type test must come first, so that later key access is safe.
>
> **C:** `call["tool"] != "set_status"`. A plain comparison is safe for any type, so no separate type test is needed.
>
> **D:** `validate(call["args"], STATUS_ARGS, "$.args")`.
>
> **E:**
>
> 
>
```python
try:
    output = set_status(**call["args"])
except Exception as e:
    return fail("act", "$", str(e))
return {"ok": True, "tool": "set_status", "output": output}
```
>
> **Prediction:** stage `validate`, path `$.args.status`. The walk follows the key order in the input and stops at the first error, so the bad tag at `$.args.tags[1]` is not reported yet. The ticket is unchanged.

### Boundary Conditions & Failure Modes

The gateway guarantees that a value matches what you declared. It does not guarantee that the action is correct.

| Situation | Gateway behavior | Remaining exposure |
| --- | --- | --- |
| `amount_cents: -50000`, or another customer's order ID | Accepts | Well-formed but wrong arguments |
| Instructions hidden in fetched content lead to a permitted, valid call | Accepts | `allowed` limits which tools run, not why |
| The same valid call arrives twice | Accepts both | Duplicate write |
| Tool raises between write 1 and write 2 | Returns stage `act` | Half-finished state |
| Validated string contains database query syntax | Accepts, since it is a string | Pass values as query parameters (placeholders the database library fills); never glue them into query text |
| Schema uses a keyword `validate` does not implement, such as `minimum` | Ignores it | Silent failure: refuse unknown keywords at startup |
| Another line of code calls `issue_refund` directly with model values | Never runs | The boundary is bypassed |
| A tool server receives calls from several programs | Protects only its own caller | The server needs its own checks |

**Do not convert values to make them pass.** `int(True)` gives 1 and `int(12.9)` gives 12, so conversion turns a detectable error into a guessed action. Reject instead.

**Reply wrapped in prose or code fences.** `parse_strict` rejects it. If you choose to strip a wrapper, do so in the parse stage and still run full validation.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build it from a blank file  
> A warehouse agent has two tools:
>
> - `check_stock(sku)`, a read.
> - `create_purchase_order(supplier_id, lines, urgent)`, a write. `lines` is an array of objects, each with a string `sku` and an integer `quantity`. `urgent` is a boolean. All fields are required and no extras are allowed.
>
> Write the gateway without looking above. Then give `stage` and `path` for each input. All tools are allowed except in input 4.
>
> 1. `Here is the call: {"tool": "check_stock", "args": {"sku": "B-9"}}`
> 2. `{"tool": ["check_stock"], "args": {"sku": "B-9"}}`
> 3. `{"tool": "create_purchase_order", "args": {"supplier_id": "S-2", "lines": [{"sku": "B-9", "quantity": 4}, {"sku": "C-1", "quantity": "two"}], "urgent": false}}`
> 4. A fully valid purchase order, with `allowed = {"check_stock"}`
> 5. `{"tool": "check_stock", "args": {"sku": "B-9"}, "note": "safe"}`

> [!check]- Answer & Why  
> `parse_strict`, `validate`, `check` and `gateway` keep the same structure. Only the tool table changes:
>
> 
>
```python
LINE = closed({"sku": TEXT, "quantity": WHOLE})
TOOLS = {
    "check_stock": {"run": check_stock, "args": closed({"sku": TEXT})},
    "create_purchase_order": {
        "run": create_purchase_order,
        "args": closed({"supplier_id": TEXT,
                        "lines": {"type": "array", "items": LINE},
                        "urgent": {"type": "boolean"}})},
}
```
>
| Input | Stage | Path | Why |
| --- | --- | --- | --- |
| 1 | parse | `$` | Prose before the object is not JSON |
| 2 | validate | `$.tool` | A list is not a tool name; the type test prevents a crash |
| 3 | validate | `$.args.lines[1].quantity` | The recursive walk reaches the second line |
| 4 | validate | `$.tool` | Valid shape, but not permitted |
| 5 | validate | `$` | The outer object is closed too |
>
> **Grade your code:** tools are called at exactly one place; nothing before that place changes state; every route returns a result; booleans fail the integer check.

> [!question] Problem 2: transfer to a batch  
> The model now replies `{"refunds": [ {...}, {...}, {...} ]}`. A teammate loops over the list: validate item, refund it, move to the next. Item 2 has a text amount.
>
> What state results? How should the code be restructured, and what can the restructuring still not prevent?

> [!check]- Answer & Why  
> Item 1 is refunded, item 2 is rejected, and the batch is left partly done. The boundary applies to the **whole model reply**: validate all items before acting on any.
>
> 
>
```python
ITEM = closed({"order_id": TEXT, "amount_cents": WHOLE})
BATCH = closed({"refunds": {"type": "array", "items": ITEM}})

def refund_batch(raw, allowed):
    try:
        batch = parse_strict(raw)
    except (ValueError, TypeError, RecursionError) as e:
        return fail("parse", "$", str(e))
    if "issue_refund" not in allowed:
        return fail("validate", "$", "refunds not permitted")
    error = validate(batch, BATCH)
    if error:
        return fail("validate", error[0], error[1])
    for i, item in enumerate(batch["refunds"]):
        try:
            issue_refund(**item)
        except Exception as e:
            result = fail("act", f"$.refunds[{i}]", str(e))
            result["completed"] = i      # items before this one finished
            return result
    return {"ok": True, "output": len(batch["refunds"])}
```
>
> Validating first prevents partial batches caused by **bad values**. It cannot prevent a partial batch caused by a **failure while acting**, such as a timeout on item 2. The result therefore records how many items completed, and item 2's own outcome stays unknown.

### Retention Anchors

**Decision trigger.** Model text is about to affect what code does: send it through the gateway.

**Invariants.**

1. One place in the program runs tools.
2. Parse and validate change nothing.
3. Tools receive only values from an accepted object.
4. Every route returns success or a `stage`, `path` and `message`.
5. Failure at `parse` or `validate` means no tool ran. Failure at `act` means the outcome is unknown.

**Error traps.**

| Trap | Correction |
| --- | --- |
| "It parsed, so it is safe" | Parsing checks syntax only |
| `true` passing as an integer | Exclude booleans explicitly |
| `NaN`, `1e400`, duplicate keys | Parse strictly and require finite numbers |
| Looking up an unchecked tool name | Confirm it is a string first |
| Converting a bad value | Reject it |
| Validating and acting item by item | Validate the whole reply first |
| "Valid means correct" | A matching value can still be the wrong one |
