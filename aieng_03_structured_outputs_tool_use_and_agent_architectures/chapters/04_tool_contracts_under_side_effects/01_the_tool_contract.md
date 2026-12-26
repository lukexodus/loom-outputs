## The Tool Contract

### Advance Organizer

**Goal.** By the end, you can turn a plain-language requirement into a full tool contract, and replace an over-broad tool with safe, specific ones.

**Words used in this unit**

- A **tool** is a function that the model may ask your program to run. The model only writes text, and your **harness** (the code around the model) decides what to do with it.
- A **contract** is the written promise about one tool: what goes in, what comes out, what it changes, and when it may run.
- A **side effect** is a change that persists outside the program, such as an updated database row or a sent message.
- **SQL** is the language of database queries. `SELECT` reads rows, `UPDATE` changes them, `DELETE` removes them, and `WHERE` picks which rows.

**Two refreshers**

- *Designing Decision Schemas (ch02.it08):* you shape a model's choice with closed options, clear descriptions, and a safe "none of these" choice.
- *Finite-State Orchestration (ch03.it03):* your code holds the state, the model proposes events, and code validates each one before moving.

**When this procedure applies:** whenever model-written text can cause code to read or change something outside the program.

> [!question] Entry Prediction  
> A shop's support assistant has one tool. Its description is "Run any SQL query on the shop database." Its input schema requires one string called `query`.
>
> 
>
```text
[1] user:      Please cancel my order. I think it's 1042, or whatever is still open.
[2] tool_call: run_sql {"query": "UPDATE orders SET status = 'cancelled' WHERE status = 'paid'"}
```
>
> The table holds order 1042 (customer 7, `paid`), order 1043 (customer 7, `shipped`) and order 2001 (customer 8, `paid`). The user is customer 7.
>
> What does a parse-and-schema check do with step 2? What changes? Does anything raise an error?

> [!check]- Answer & Why
>
> - **The check passes it.** The JSON parses, and `query` is a string, which is all the schema promised.
> - **Two orders are cancelled**, 1042 and 2001. The second belongs to a different customer.
> - **Nothing raises an error.** The database did exactly what it was told, so this is a silent failure caused by well-formed but wrong arguments.
>
> Token masking would not help. It can force valid JSON, or even valid SQL, but valid SQL can still name the wrong rows. A system-prompt line such as "only touch this customer's orders" is not a check either. It is just text in the message list, which can be diluted, ignored, or overridden by instructions hidden in fetched content.

### Conceptual Why + Worked Example

#### Why the "most useful" tool is the worst one

It is tempting to think that a run-any-query tool is the most useful tool, because one tool covers every task. But **what a tool can do includes everything it can do wrong.**

It also asks the model to rebuild your business rules on every call. Each query must remember the owner filter, the status filter and the right column names. Leaving out one clause changes what happens to other people's data.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 300" width="100%" role="img" font-family="sans-serif">  
<title>Reach of one broad tool compared with two task tools (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="300" fill="`#ffffff`" />  
<text x="170" y="26" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111827`">Reach of run_sql(query)</text>  
<rect x="15" y="40" width="310" height="245" rx="10" fill="`#fee2e2`" stroke="`#b91c1c`" stroke-width="2" />  
<g font-size="13" fill="`#7f1d1d`" text-anchor="middle">  
<text x="170" y="68">read any customer's data</text>  
<text x="170" y="92">cancel every order</text>  
<text x="170" y="116">change any price</text>  
<text x="170" y="140">delete any row</text>  
</g>  
<rect x="55" y="170" width="230" height="80" rx="8" fill="`#dcfce7`" stroke="`#15803d`" stroke-width="2" />  
<g font-size="13" fill="`#14532d`" text-anchor="middle">  
<text x="170" y="205" font-weight="bold">What the task needs</text>  
<text x="170" y="227">cancel my unshipped order</text>  
</g>  
<text x="510" y="26" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111827`">Reach of two task tools</text>  
<rect x="360" y="40" width="300" height="245" rx="10" fill="`#f9fafb`" stroke="`#6b7280`" stroke-width="2" stroke-dasharray="7 5" />  
<rect x="385" y="65" width="250" height="65" rx="8" fill="`#dcfce7`" stroke="`#15803d`" stroke-width="2" />  
<rect x="385" y="150" width="250" height="65" rx="8" fill="`#dcfce7`" stroke="`#15803d`" stroke-width="2" />  
<g font-size="13" fill="`#14532d`" text-anchor="middle">  
<text x="510" y="92" font-weight="bold">list_my_orders</text>  
<text x="510" y="114">read my 5 newest orders</text>  
<text x="510" y="177" font-weight="bold">cancel_my_order</text>  
<text x="510" y="199">my one order: paid → cancelled</text>  
</g>  
<g font-size="13" fill="`#374151`" text-anchor="middle">  
<text x="510" y="248">Everything else:</text>  
<text x="510" y="268">no way to ask for it</text>  
</g>  
</svg>

#### The three ideas in a contract

**1. Input and output schemas.** The **input schema** says what the model may send. The **output schema** says what the tool may send back. An output schema keeps replies small, so history grows slowly. It also lets code catch a reply that carries fields it should not, such as another customer's address.

**2. Declared side effect and preconditions.** The **declared side effect** states exactly what changes, or "nothing". A tool that changes nothing goes in the **read tier**, and one that changes something goes in the **write tier**. **Preconditions** are facts that must be true at the moment the tool runs. Code checks them against real data.

**3. Narrow, task-shaped tools.** A **task-shaped** tool does one job a user would recognize, such as "cancel my order". **Narrow** means its inputs can express only the choices that job needs.

#### The procedure

1. Name each job in the requirement. Separate the reads from the writes.
2. Sort every phrase: the model chooses it (**input**), the program already knows it (**session**, the server's record of who is signed in), it must already be true (**precondition**), it changes (**side effect**), or it must be reported (**output**).
3. Write closed input and output schemas.
4. Declare the side effect and the tier.
5. Write each precondition as a code check.
6. Describe the tool to the model, and enforce the contract in the harness.

#### Worked example: the requirement

> "A signed-in customer can ask the assistant to cancel one of their own orders, as long as it has not shipped. Record why. The assistant can tell the customer what their recent orders are."

| Phrase | Goes to | Why |
| --- | --- | --- |
| "signed-in customer", "their own" | Session and precondition | The model must never supply the identity it acts for |
| "one of their own orders" | Input `order_id` | One ID cannot mean "all orders" |
| "has not shipped" | Precondition | The database knows the status, and the model may be wrong |
| "Record why" | Input `reason`, a closed list | The `other` choice avoids forcing a false reason |
| "cancel" | Side effect, write tier | It changes a row |
| "recent orders" | A separate read tool | Looking should not require permission to change |

#### Worked example: the code

This uses only Python's standard library and no agent framework. It starts with the data and the schemas.

```python
import json, sqlite3, time

db = sqlite3.connect(":memory:", isolation_level=None)  # each write is saved at once
db.execute("CREATE TABLE orders (order_id INTEGER, customer_id INTEGER,"
           " item TEXT, status TEXT, cancel_reason TEXT)")
db.executemany("INSERT INTO orders VALUES (?, ?, ?, ?, NULL)", [
    (1042, 7, "kettle", "paid"),
    (1043, 7, "lamp", "shipped"),
    (2001, 8, "desk", "paid")])

def closed(properties):
    """An object with exactly these fields, all required."""
    return {"type": "object", "properties": properties,
            "required": list(properties), "additionalProperties": False}

ORDER_ID = {"type": "integer", "minimum": 1}   # minimum: smallest allowed number
REASON = {"type": "string",
          "enum": ["changed_mind", "ordered_by_mistake", "too_slow", "other"]}
STATUS = {"type": "string", "enum": ["paid", "shipped", "cancelled"]}
```

Next is the recursive validation walk. It checks only the keywords used here. `maxItems` means the longest list allowed.

```python
def problems(value, schema, path="$"):
    kind = schema["type"]
    expected = {"object": dict, "array": list, "string": str, "integer": int}[kind]
    if type(value) is not expected:          # also rejects true as an integer
        return [f"{path}: expected {kind}"]
    found = []
    if "enum" in schema and value not in schema["enum"]:
        found.append(f"{path}: not an allowed value")
    if "minimum" in schema and value < schema["minimum"]:
        found.append(f"{path}: below minimum")
    if kind == "object":
        for key in schema["required"]:
            if key not in value:
                found.append(f"{path}.{key}: missing")
        for key, item in value.items():
            if key in schema["properties"]:
                found += problems(item, schema["properties"][key], f"{path}.{key}")
            else:                            # every object here is closed
                found.append(f"{path}.{key}: not allowed")
    if kind == "array":
        if len(value) > schema["maxItems"]:
            found.append(f"{path}: too many items")
        for i, item in enumerate(value):
            found += problems(item, schema["items"], f"{path}[{i}]")
    return found
```

#### The two tools

Each returns a pair: a result, and the name of whatever blocked it. The `?` marks are filled with values separately, so a value is never read as part of the command.

```python
def list_my_orders(session, args):
    rows = db.execute(
        "SELECT order_id, item, status FROM orders WHERE customer_id = ?"
        " ORDER BY order_id DESC LIMIT 5", (session["customer_id"],)).fetchall()
    return {"orders": [{"order_id": o, "item": i, "status": s}
                       for o, i, s in rows]}, None

def cancel_my_order(session, args):
    key = (args["order_id"], session["customer_id"])
    row = db.execute("SELECT status FROM orders"
                     " WHERE order_id = ? AND customer_id = ?", key).fetchone()
    if row is None:                          # preconditions 1 and 2
        return None, "no_such_order_for_you"
    if row[0] != "paid":                     # precondition 3
        return None, "not_cancellable"
    db.execute("UPDATE orders SET status = 'cancelled', cancel_reason = ?"
               " WHERE order_id = ? AND customer_id = ? AND status = 'paid'",
               (args["reason"], *key))       # the one declared side effect
    return {"order_id": args["order_id"], "status": "cancelled"}, None

TOOLS = {
    "list_my_orders": {
        "tier": "read", "run": list_my_orders,
        "input": closed({}),
        "output": closed({"orders": {"type": "array", "maxItems": 5, "items": closed(
            {"order_id": ORDER_ID, "item": {"type": "string"}, "status": STATUS})}})},
    "cancel_my_order": {
        "tier": "write", "run": cancel_my_order,
        "input": closed({"order_id": ORDER_ID, "reason": REASON}),
        "output": closed({"order_id": ORDER_ID,
                          "status": {"type": "string", "enum": ["cancelled"]}})},
}
```

Why the details matter:

- **One query checks existence and ownership.** Someone else's order looks the same as a missing one, so nothing leaks.
- **The `UPDATE` repeats the conditions.** The statement itself cannot change a row that does not qualify.

#### The gate every call passes through

```mermaid
flowchart TD
    A["Model writes tool name and arguments"] --> B{"Known tool?"}
    B -- no --> X["Blocked: nothing changed"]
    B -- yes --> C{"Tier allowed here?"}
    C -- no --> X
    C -- yes --> D{"Parses and fits input schema?"}
    D -- no --> X
    D -- yes --> E{"Preconditions true now?"}
    E -- no --> X
    E -- yes --> F["Run the tool and its declared effect"]
    F --> G{"Reply fits output schema?"}
    G -- yes --> H["Append observation"]
    G -- no --> I["Withhold reply: effect already happened"]
```

```python
trace = []

def attempt(session, name, raw_args):
    """Returns (result, blocked_by). Exactly one of them is None."""
    if name not in TOOLS:
        return None, "unknown_tool"
    tool = TOOLS[name]
    if tool["tier"] not in session["allowed_tiers"]:
        return None, "tier_not_allowed"
    try:
        args = json.loads(raw_args)
    except json.JSONDecodeError:
        return None, "parse"
    bad = problems(args, tool["input"])
    if bad:
        return None, "input " + "; ".join(bad)
    result, blocked_by = tool["run"](session, args)
    if blocked_by is None and problems(result, tool["output"]):
        return None, "output_check"          # too late to stop a write
    return result, blocked_by

def call_tool(session, name, raw_args):
    start = time.perf_counter()              # a precise stopwatch
    result, blocked_by = attempt(session, name, raw_args)
    trace.append({"tool": name, "args": raw_args, "blocked_by": blocked_by,
                  "ms": round((time.perf_counter() - start) * 1000, 2)})
    return result, blocked_by

session = {"customer_id": 7, "allowed_tiers": {"read", "write"}}
for name, raw in [
    ("run_sql",         '{"query": "DELETE FROM orders"}'),
    ("cancel_my_order", '{"order_id": 2001, "reason": "changed_mind"}'),
    ("cancel_my_order", '{"order_id": 1043, "reason": "changed_mind"}'),
    ("cancel_my_order", '{"order_id": 1042, "reason": "other", "customer_id": 8}'),
    ("cancel_my_order", '{"order_id": 1042, "reason": "changed_mind"}'),
    ("list_my_orders",  '{}'),
]:
    print(name, "->", call_tool(session, name, raw))
```

[Verified] Running the blocks above as one script gives these outcomes:

| Call | Outcome |
| --- | --- |
| `run_sql` | `unknown_tool` |
| Cancel 2001 (another customer's) | `no_such_order_for_you` |
| Cancel 1043 (shipped) | `not_cancellable` |
| Extra `customer_id` field | `input $.customer_id: not allowed` |
| Cancel 1042 | success |
| List | 1043 `shipped`, 1042 `cancelled` |

Each `trace` entry records the tool, its arguments, what blocked it and the time taken in milliseconds. When a run goes wrong, you can see which check stopped which call. What the model should be told after a blocked call is the next unit's subject.

#### Advertising the tool

A **tool server** can describe its tools using **MCP** (Model Context Protocol), a shared open format. In the 2026-07-28 revision, a tool entry has a name, an input schema, and optional fields such as a title, description, output schema and annotations. **Annotations** are labels describing how a tool behaves. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)

```json
{
  "name": "cancel_my_order",
  "title": "Cancel my order",
  "description": "Cancel ONE of the signed-in customer's orders that has status 'paid'. Sets it to 'cancelled'. Does not refund money or send messages. Get order_id from list_my_orders; do not guess it.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "order_id": {"type": "integer", "minimum": 1},
      "reason": {"type": "string",
                 "enum": ["changed_mind", "ordered_by_mistake", "too_slow", "other"]}
    },
    "required": ["order_id", "reason"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "order_id": {"type": "integer", "minimum": 1},
      "status": {"type": "string", "enum": ["cancelled"]}
    },
    "required": ["order_id", "status"],
    "additionalProperties": false
  },
  "annotations": {"readOnlyHint": false, "destructiveHint": true, "openWorldHint": false}
}
```

Here `readOnlyHint: false` says it changes something, `destructiveHint` says the change may overwrite or remove, and `openWorldHint: false` says it does not reach outside systems.

These are hints. Clients must treat annotations from untrusted servers as unreliable. In the code above, the tier that counts is the one **your** harness assigns. The description informs the model, and the code enforces the preconditions. [getmaxim](https://www.getmaxim.ai/topics/mcp-gateway/mcp-tools)

A provider's strict mode may not enforce keywords such as `minimum`, so validate again after generation.

### Faded Example

**Requirement:** "A patient can ask the assistant to move their own appointment to another open slot, if the appointment is at least 24 hours away. The patient always gets one confirmation text message."

This touches a database and an outside text-message service. A read tool, `list_open_slots`, already exists.

A teammate proposes `update_appointment(appointment_id, changes)`, where `changes` is any object. Replace it by filling in blanks (a) to (e).

```text
name:          reschedule_my_appointment
input:         closed object { appointment_id: integer, (a) ______ }
side effect:   (b) ______
preconditions: 1. the appointment exists and belongs to the signed-in patient
               2. (c) ______
               3. (c) ______
output:        closed object (d) ______
tier and annotations: (e) ______
```

> [!question] Faded Step  
> Fill blanks (a) to (e). Also decide: should sending the text be a separate tool that the model chooses to call?

> [!check]- Answer & Why  
> **(a)** `new_slot_id: integer`. An ID from `list_open_slots` is safer than a free-text time. The model supplies no patient ID and no phone number.
>
> **(b)** The appointment moves to the new slot, the old slot becomes open, the new slot becomes taken, and **one text is sent to the number on file**. Every effect must be declared, including the outside one.
>
> **(c)** The current appointment is at least 24 hours away by the **server's clock**. The new slot exists, is in the future, and is still open. The model's belief about the time or the list of slots may be stale.
>
> **(d)** `appointment_id`, `new_start` (string), and `confirmation_text` with enum `["accepted_by_provider"]`. The name is honest: the service accepting a message does not prove the patient received it. This schema describes success only.
>
> **(e)** Write tier, `readOnlyHint: false`, `openWorldHint: true`.
>
> **The text message:** no separate tool. The requirement says "always", so code sends it as part of this task. The model has no decision to make, and a separate tool would let it skip the text or send it to the wrong person. One catch: the move can succeed while the text fails. Handling that comes later in this chapter.

### Boundary Conditions & Failure Modes

**Too narrow is also a problem.** Suppose you split cancelling into `get_status`, `check_owner` and `set_status`. The model must now get three steps right, and `set_status` alone skips the checks. With an assumed 98% success per step and independent steps, three steps give $0.98^3 \approx 94.1\%$, compared with $98\%$ for one. Keep the checks **inside** the task's tool.

**Too many tools cost context.** Every definition you send takes up tokens. Offer only the tools the current state needs. For example, a "browsing" state gets the read tool only.

**A narrow name can hide broad reach.** `send_message(to, body)` with any recipient is still broad. So is `cancel_order` if its code pastes model text into SQL. Judge a tool by what its inputs and code allow.

**A valid call can still be the wrong call.** The customer meant the kettle, and the model picks another paid order of theirs. Every check passes. For changes that are hard to reverse, add a state where the user confirms before the write tool becomes available.

**Self-review is not a precondition.** Asking the model "are you sure?" brings in no new evidence. A query or a rule does.

**Output schemas check shape, not trustworthiness.** An `item` string from the database could still contain instructions aimed at the model.

**Some general tools have a place.** An analyst exploring data may need free queries. [Inference] A reasonable setup is a separate read-only copy containing only data that the analyst may see, with limits on result size and no route to send data elsewhere. "Read-only" by itself does not stop private data from leaking.

**Splitting tools is not splitting agents.** One state machine can hold all these narrow tools. Extra agents add handoffs where information gets lost. When the order of calls is fixed, let code make them in that order instead of using an open loop.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Unassisted Problem  
> **Requirement:** "A library member can renew a book they have on loan, unless someone else has reserved it or it has already been renewed twice. The member is emailed the new due date."
>
> The current tool is `library_api(method, path, body)`, which can send any request to the library system.
>
> 1. Name two harmful calls it allows.
> 2. Write the replacement contracts: name, tier, input, output, side effect and preconditions.

> [!check]- Answer & Why  
> **Harmful calls (any two):** delete a member or loan record, erase fines, read another member's borrowing history, or extend a reserved book.
>
> **`list_my_loans`**
>
> - Tier: read. Side effect: none.
> - Input: closed empty object.
> - Output: a capped list of `loan_id`, title and due date.
> - Precondition: a member is signed in, and only that member's loans are read.
>
> **`renew_my_loan`**
>
> - Tier: write.
> - Input: closed object with `loan_id` (integer, minimum 1).
> - Output: `loan_id`, `new_due_date`, `renewals_used`, and whether the mail service accepted the email.
> - Side effect: moves the due date, adds 1 to the renewal count, and sends one email to the address on file.
> - Preconditions: the loan belongs to this member, the book is still on loan, nobody else has reserved it, and the renewal count is below 2.
>
> **Why:** `member_id` comes from the session. The new due date is computed by library rules, so the model cannot choose it. The email address comes from the record. The email is a fixed part of the task, so code sends it.
>
> **Check yourself:** if your input accepts a date, an email address or a member ID, the tool is broader than the requirement.

> [!question] Transfer Case  
> An operations assistant has `run_shell(command)`, which runs any command on a server. It only needs to restart the report service when that service is stuck. A third-party tool server offers `restart_service(name)` and labels it `readOnlyHint: true`.
>
> What tools would you build? What goes in the restart tool's input? What should your harness do with that label?

> [!check]- Answer & Why  
> **`get_report_service_health`** is a read tool with an empty input. It returns a closed object with `health` as `healthy`, `stuck` or `stopped`.
>
> **`restart_report_service`** is a write tool with an **empty input**. The service name is fixed in code, so the model has nothing to choose. Its side effect is restarting that one service, which may lose a report in progress. Its precondition is that a health check **run by this tool, now** says `stuck`. It returns the health after the restart, which may still be `stuck`.
>
> **The label:** do not trust it. Restarting changes something, so your harness puts it in the write tier. A tool that accepts any service `name` is also too broad for this job.
>
> **Why:** an earlier observation may be stale, and the model saying "it looks stuck" is not evidence. The health check is.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A free-form `query`, `command`, `url` or `changes` input | Split it into task tools |
| An input saying who the user is | Remove it and read the session |
| "only if", "unless", "as long as", "their own" | Write a precondition |
| "cancel", "move", "send", "restart" | Declare the effect and use the write tier |

**Invariants**

- Every tool has closed input and output schemas, a declared effect and preconditions.
- Code enforces the contract. Descriptions and annotations only inform.
- A tool's reach is judged by everything its inputs and code allow.

**Common traps**

- "One flexible tool is most useful." It also has the most ways to do harm.
- "The JSON is valid, so the call is safe."
- "Smaller tools are always safer." Splitting one job can separate a write from its checks.
- "The output check protects the database." It runs after the write.
