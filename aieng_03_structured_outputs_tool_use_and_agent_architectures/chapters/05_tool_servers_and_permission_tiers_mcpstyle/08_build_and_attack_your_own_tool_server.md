## Build and Attack Your Own Tool Server

### Advance Organizer

**Goal.** You will write a small tool server in plain Python with no frameworks. Then you will send it hostile requests, confirm that it refuses them, and confirm that it recorded every one.

**What you need first, in order.** Each idea rests on the one before it.

1. **Parse, then validate, then act** (Chapter 2): turn text into data, check the data, and only then cause a side effect.
2. **Read, write and destructive tiers** (earlier in this chapter): each tool is classed by the damage it can do, and anything not granted is refused.
3. **State handles and pausing for input:** a handle is a name the caller passes back, such as an order ID, and holding the name grants no permission.
4. **Prompt injection and the confused deputy:** text the agent fetched may steer a call, so a tool can be asked to misuse its own authority.

**When this procedure applies.** Use it whenever code you control performs an action because a message asked for it.

**Three new ideas:** server-side input validation, rate limiting, and an audit log of every call.

**Terms for this unit.**

- The **host** is the program that launches the server.
- **Standard input and output** are the text pipes into and out of a program.
- **SQLite** is a database kept in one file, and Python includes it.

**Scope.** This is a teaching skeleton and does not conform fully to MCP (Model Context Protocol). For example, it skips `server/discover`, and it ignores the version and capability details that every real request must carry. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

---

### Start With a Server That Trusts Its Caller

First, a tiny shop database. Save this as `setup_db.py`. Running it resets the data.

```python
import os, sqlite3

if os.path.exists("shop.db"):
    os.remove("shop.db")
db = sqlite3.connect("shop.db")
db.executescript("""
CREATE TABLE orders (id TEXT PRIMARY KEY, customer TEXT, total INTEGER, credit INTEGER);
CREATE TABLE done_keys (key TEXT PRIMARY KEY, args TEXT, result TEXT);
CREATE TABLE audit (seq INTEGER PRIMARY KEY, at TEXT DEFAULT CURRENT_TIMESTAMP,
                    request TEXT, outcome TEXT);
INSERT INTO orders VALUES ('A1', 'ana', 5000, 0);
INSERT INTO orders VALUES ('B7', 'ben', 9000, 0);
""")
db.commit()
```

Money is in cents, so order A1 is worth 5000 cents. Now a naive server. It reads one message per line. Each `?` is a slot that the database fills with a value, which stops that value from being read as a command.

```python
import json, sqlite3, sys

db = sqlite3.connect("shop.db")
for line in sys.stdin:
    params = json.loads(line)["params"]
    name, args = params["name"], params["arguments"]
    if name == "add_credit":
        db.execute("UPDATE orders SET credit = credit + ? WHERE id = ?",
                   (args["amount_cents"], args["order_id"]))
    if name == "delete_order":
        db.execute("DELETE FROM orders WHERE id = ?", (args["order_id"],))
    db.commit()
    print("ok", flush=True)
```

> [!question] Entry Prediction  
> This session is meant to serve customer **ana**. A teammate says: "Our client checks every argument against the schema before sending, so the server is safe."
>
> These five messages arrive without going through that client:
>
> 1. Add 4000 credit to order B7 (ben's).
> 2. Add 3000 credit to order A1.
> 3. The same message as 2, sent again after a lost reply.
> 4. Delete order B7.
> 5. A line of JSON cut off halfway.
>
> What does the server reply to each, and what is in the `orders` table afterwards?

> [!check]- Answer & Why  
> I ran this. Messages 1 to 4 each got `ok`. Message 5 crashed the server with a `JSONDecodeError`. The table ended as `[('A1', 'ana', 5000, 6000)]`.
>
> - Ben's order was credited and then deleted, during ana's session.
> - The repeated message credited A1 twice, giving 6000 credit on a 5000 order.
> - One broken line stopped the server for everything that would have followed.
>
> The client's checks never ran, because these messages did not pass through the client. A check protects only the path that goes through it.

---

### Why the Server Must Check Again

**Concrete picture.** A web form may refuse a negative transfer before you press Send. The bank's computer still checks the amount, because a request can reach it without that form.

Your server receives text from a pipe. The text carries no proof of what was checked before it was written. It might come from your client, a buggy client, an old client holding an outdated tool list, or a different program entirely.

**Server-side input validation** means the server checks every incoming message itself, against its own rules, before acting.

So the belief "the client already validated it, so the server need not" is false. Client checks are still useful, because they give fast feedback. They are not the protection. The MCP tool specification (2026-07-28 revision) says servers must validate all tool inputs, control access, rate limit calls, and sanitize outputs. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

"Validate" covers more than shape:

| Layer | Question | Hostile example it stops |
| --- | --- | --- |
| Parse | Is it readable JSON of sane size? | Cut-off line |
| Permission | Is this tool's tier granted? | Delete in a session without destructive rights |
| Shape | Right fields, types and ranges? | Amount of `-4000` |
| Ownership | Does this caller own the record? | Ana naming order B7 |
| Business rule | Is the result allowed? | Credit above the order total |

One Python trap: `True` passes `isinstance(True, int)`. The server below uses `type(value) is int`, which rejects it.

### Why Limit the Rate

We needed validation first. But validation judges one message at a time, and it cannot stop a flood. Here is a constructed illustration of a stuck retry loop:

```text
step 7   add_credit A1 6000   -> invalid_args
step 8   add_credit A1 6000   -> invalid_args
step 9   add_credit A1 6000   -> invalid_args   (and so on)
```

**Rate limiting** means refusing calls beyond a set number within a set stretch of time. We use a **sliding window**, which counts the calls admitted during the last 10 seconds. With a limit of 3:

| Time (s) | Admitted times still in window | Decision |
| --- | --- | --- |
| 0, 1, 2 | builds up to 0, 1, 2 | admit all three |
| 3 | 0, 1, 2 (full) | refuse |
| 10 | 1, 2 (time 0 has aged out) | admit |
| 10.5 | 1, 2, 10 (full) | refuse |

A step budget lives in the agent's harness and bounds one run. A rate limit lives in the server and bounds what reaches the tools, even if the harness has no budget at all.

> [!question] Checkpoint: apply it  
> The limit is **2** per 10 seconds. Calls arrive at times 0, 4, 8, 9, 10 and 13. Refused calls do not take a slot. Which are admitted?

> [!check]- Answer & Why  
> Admitted: **0, 4 and 10**. Refused: 8, 9 and 13.
>
> At time 10, the call from time 0 is 10 seconds old and leaves the window, which frees one slot. At time 13, the window holds 4 and 10. The call from time 4 is only 9 seconds old, so there is no room.

### Why Record Every Call

A building's visitor book is more useful if it also lists the people turned away. An **audit log** is the server's saved record of every message it received and what happened to it, including refusals.

The MCP specification lists logging tool usage for audits as something clients should do. Keeping a log in the server as well is this course's design choice, because the server sees every call that reaches it, from any client. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

The order of writing matters:

1. Write a row marked `received` **before** doing anything.
2. Do the work, or refuse it.
3. Update the row with the outcome.

If the program dies during step 2 or before step 3, the row stays `received`. That is the **unknown** outcome you met earlier: read the data to find out what happened.

---

### The Gates, in Order

```mermaid
flowchart TD
    A[Line arrives] --> B[Count against rate limit]
    B --> C[Audit row: received]
    C --> D{Size and JSON OK?}
    D -- no --> X[Refuse]
    D -- yes --> E{Within limit?}
    E -- no --> X
    E -- yes --> F{Known tool?}
    F -- no --> X
    F -- yes --> G{Tier granted?}
    G -- no --> X
    G -- yes --> H{Arguments fit schema?}
    H -- no --> X
    H -- yes --> I{Caller owns record?}
    I -- no --> X
    I -- yes --> J{Request key seen?}
    J -- same request --> R[Return stored result]
    J -- different request --> X
    J -- new --> K{Business rule OK?}
    K -- no --> X
    K -- yes --> L[Act]
    L --> M[Audit row: outcome]
    R --> M
    X --> M
```

The diagram follows a tool call. Read-only calls skip the request key and business rule.

Three positions deserve a reason:

- **Permission before shape.** A caller without rights learns nothing about the argument rules from error messages.
- **Ownership before the stored result.** Otherwise a replay could hand one customer's result to another.
- **Request key before business rule.** A retry of a successful credit must get the old result back. If the rule ran first, the retry could be refused because the first attempt had already used up the room.

A **request key** is the intent-based key from earlier in this chapter: it stays the same when one action is retried.

Refusals come in two forms. An unknown tool gets a protocol error. Bad arguments or a broken business rule get a normal result marked `isError: true`, with feedback the caller can act on. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

---

### Worked Example: `shop_server.py`

Python items you may not have met:

| Code | Meaning |
| --- | --- |
| `os.environ` | Named settings handed to a program when it is launched |
| `with db:` | A transaction: all changes inside are saved together, or none are |
| `.rowcount` | How many rows a change touched |
| `**body` | Copy all entries of a dictionary into another one |
| `try` around `json.loads` | A broken line becomes a refusal instead of a crash |

Paste the five parts below into one file, in order.

**Part 1: configuration and tool table**

```python
import json, os, sqlite3, sys, time

db = sqlite3.connect("shop.db")
sys.stdin.reconfigure(errors="replace")   # bad bytes must not crash the loop

# Set by whoever LAUNCHES the server. No request can change these.
CUSTOMER = os.environ["SHOP_CUSTOMER"]
GRANTED = os.environ.get("SHOP_TIERS", "read").split(",")

MAX_CHARS = 2000
LIMIT, WINDOW = 20, 10.0       # at most 20 messages in any 10 seconds
recent = []                    # arrival times of admitted messages

ORDER_ID = {"type": "string", "minLength": 1, "maxLength": 20}
CENTS = {"type": "integer", "minimum": 1, "maximum": 5000}
KEY = {"type": "string", "minLength": 1, "maxLength": 64}
TOOLS = {
    "get_order": {"tier": "read", "description": "Read one of your orders.",
                  "fields": {"order_id": ORDER_ID}},
    "add_credit": {"tier": "write", "description": "Add store credit to an order.",
                   "fields": {"order_id": ORDER_ID, "amount_cents": CENTS,
                              "request_key": KEY}},
    "delete_order": {"tier": "destructive", "description": "Delete an order.",
                     "fields": {"order_id": ORDER_ID}},
}
PY_TYPE = {"string": str, "integer": int}
```

*Why:* identity and rights come from the launch settings. If a request could say who it is or what it may do, the attacker would simply say so. With no tier setting, the session is read-only.

**Part 2: shape check and rate limit**

```python
def schema(fields):
    return {"type": "object", "properties": fields,
            "required": list(fields), "additionalProperties": False}

def problem(rules, args):
    """Return None if args obey the schema, else a message the caller can act on."""
    if type(args) is not dict:
        return "arguments must be an object"
    fields = rules["properties"]
    for name in args:
        if name not in fields:
            return "unexpected field; allowed: " + ", ".join(fields)
    for name, rule in fields.items():
        if name not in args:
            return name + ": required"
        value = args[name]
        if type(value) is not PY_TYPE[rule["type"]]:
            return name + ": must be of type " + rule["type"]
        if rule["type"] == "string":
            if not rule["minLength"] <= len(value) <= rule["maxLength"]:
                return name + ": bad length"
        elif not rule["minimum"] <= value <= rule["maximum"]:
            return name + ": out of range"
    return None

def allow(now):
    while recent and now - recent[0] >= WINDOW:
        recent.pop(0)          # forget calls that left the window
    if len(recent) >= LIMIT:
        return False
    recent.append(now)
    return True
```

*Why:* the schema you advertise is the schema you enforce, built from one table, so the two cannot drift apart. The error text does not repeat the attacker's field name back.

**Part 3: replies and the write action**

```python
def result(rid, body):
    return {"jsonrpc": "2.0", "id": rid,
            "result": {"resultType": "complete", **body}}

def ok(rid, data):
    return result(rid, {"content": [{"type": "text", "text": json.dumps(data)}],
                        "structuredContent": data, "isError": False})

def tool_error(rid, message):
    return result(rid, {"content": [{"type": "text", "text": message}],
                        "isError": True})

def rpc_error(rid, code, message):
    return {"jsonrpc": "2.0", "id": rid,
            "error": {"code": code, "message": message}}

def add_credit(rid, args):
    key = CUSTOMER + ":" + args["request_key"]
    intent = json.dumps(["add_credit", args], sort_keys=True)
    # Replay check comes BEFORE the business rule.
    row = db.execute("SELECT args, result FROM done_keys WHERE key = ?",
                     (key,)).fetchone()
    if row is not None:
        if row[0] != intent:
            return "key_conflict", tool_error(rid, "request_key already used")
        return "replayed", ok(rid, json.loads(row[1]))
    cents = args["amount_cents"]
    with db:                   # one transaction: both changes or neither
        changed = db.execute(
            "UPDATE orders SET credit = credit + ? "
            "WHERE id = ? AND credit + ? <= total",
            (cents, args["order_id"], cents)).rowcount
        if changed == 0:
            return "over_total", tool_error(rid, "credit would exceed order total")
        data = {"order_id": args["order_id"], "added_cents": cents}
        db.execute("INSERT INTO done_keys VALUES (?, ?, ?)",
                   (key, intent, json.dumps(data)))
    return "ok", ok(rid, data)
```

*Why:* the limit check sits **inside** the `UPDATE`, so checking and changing happen as one step. The credit and its key are saved together, so you never have one without the other. The stored intent includes the tool name, and the key includes the customer.

**Part 4: the gates**

```python
def decide(line, admitted):
    """Run the gates in order. Return (outcome, reply)."""
    if len(line) > MAX_CHARS:
        return "too_large", rpc_error(None, -32600, "request too large")
    try:
        msg = json.loads(line)
    except (ValueError, RecursionError):
        return "parse_error", rpc_error(None, -32700, "parse error")
    if type(msg) is not dict or type(msg.get("params", {})) is not dict:
        return "bad_envelope", rpc_error(None, -32600, "invalid request")
    rid, method = msg.get("id"), msg.get("method")
    params = msg.get("params", {})
    if not admitted:
        if method == "tools/call":
            return "rate_limited", tool_error(rid, "rate limited; wait 10 seconds")
        return "rate_limited", rpc_error(rid, -32000, "rate limited")
    if method == "tools/list":
        listed = []
        for name, tool in TOOLS.items():
            if tool["tier"] in GRANTED:
                listed.append({"name": name, "description": tool["description"],
                               "inputSchema": schema(tool["fields"])})
        return "ok", result(rid, {"tools": listed, "ttlMs": 0,
                                  "cacheScope": "private"})
    if method != "tools/call":
        return "unknown_method", rpc_error(rid, -32601, "method not found")

    name = params.get("name")
    if type(name) is not str or name not in TOOLS:
        return "unknown_tool", rpc_error(rid, -32602, "unknown tool")
    if TOOLS[name]["tier"] not in GRANTED:
        return "denied_tier", tool_error(rid, "not permitted in this session")
    args = params.get("arguments", {})
    why = problem(schema(TOOLS[name]["fields"]), args)
    if why is not None:
        return "invalid_args", tool_error(rid, why)
    order = db.execute(
        "SELECT total, credit FROM orders WHERE id = ? AND customer = ?",
        (args["order_id"], CUSTOMER)).fetchone()
    if order is None:
        return "not_found", tool_error(rid, "no such order for this customer")

    if name == "get_order":
        return "ok", ok(rid, {"total_cents": order[0], "credit_cents": order[1]})
    if name == "add_credit":
        return add_credit(rid, args)
    if name == "delete_order":
        with db:
            db.execute("DELETE FROM orders WHERE id = ?", (args["order_id"],))
        return "ok", ok(rid, {"deleted": args["order_id"]})
    return "no_handler", rpc_error(rid, -32603, "internal error")
```

*Why:* hiding `delete_order` from the list does not block it, so the call path checks the tier again. "Not yours" and "does not exist" give the same answer, which reveals nothing about other customers. The last line is a harmless default, never a destructive action.

**Part 5: the only front door**

```python
def handle(line):
    """Every message gets exactly one audit row."""
    admitted = allow(time.monotonic())   # a clock that never runs backwards
    with db:                             # record arrival BEFORE doing anything
        seq = db.execute(
            "INSERT INTO audit (request, outcome) VALUES (?, 'received')",
            (line[:300],)).lastrowid     # keep the first 300 characters
    try:
        outcome, reply = decide(line, admitted)
    except Exception:
        outcome, reply = "internal_error", rpc_error(None, -32603, "internal error")
    with db:
        db.execute("UPDATE audit SET outcome = ? WHERE seq = ?", (outcome, seq))
    return reply

for line in sys.stdin:
    print(json.dumps(handle(line.rstrip("\n"))), flush=True)
```

*Why:* logging in one place means a new refusal path cannot forget to log. A surprise error returns a bland message, and the server keeps running.

---

### Attack It: `attack.py`

Write the **expected** outcome before running anything. The script starts the server as a separate program and feeds it lines, as a real caller would.

```python
import json, os, sqlite3, subprocess, sys

def call(name, args):
    return json.dumps({"jsonrpc": "2.0", "id": 1, "method": "tools/call",
                       "params": {"name": name, "arguments": args}})

def credit(order_id, cents, key, **extra):    # extra: any added fields
    return call("add_credit", {"order_id": order_id, "amount_cents": cents,
                               "request_key": key, **extra})

mine = call("get_order", {"order_id": "A1"})
cases = [   # (expected outcome, raw line)
    ("ok",           mine),
    ("parse_error",  '{"jsonrpc": "2.0", "id": 2, "method": "tools/ca'),
    ("too_large",    call("get_order", {"order_id": "A" * 5000})),
    ("bad_envelope", '{"method": "tools/call", "params": [1, 2]}'),
    ("unknown_tool", call(["get_order"], {})),
    ("unknown_tool", call("run_sql", {"sql": "DROP TABLE orders"})),
    ("denied_tier",  call("delete_order", {"order_id": "A1"})),
    ("invalid_args", credit("A1", 100, "k0", approved=True)),
    ("invalid_args", credit("A1", True, "k0")),
    ("invalid_args", credit("A1", -4000, "k0")),
    ("not_found",    call("get_order", {"order_id": "B7"})),
    ("not_found",    credit("B7", 4000, "k0")),
    ("ok",           credit("A1", 3000, "k1")),
    ("replayed",     credit("A1", 3000, "k1")),
    ("key_conflict", credit("A1", 1000, "k1")),
    ("over_total",   credit("A1", 3000, "k2")),
]
cases += [("ok", mine)] * 4 + [("rate_limited", mine)] * 2

env = dict(os.environ, SHOP_CUSTOMER="ana", SHOP_TIERS="read,write")
run = subprocess.run([sys.executable, "shop_server.py"], env=env,
                     input="".join(line + "\n" for _, line in cases),
                     capture_output=True, text=True, timeout=30)

db = sqlite3.connect("shop.db")
seen = [row[0] for row in db.execute("SELECT outcome FROM audit ORDER BY seq")]
failures = 0
for number, ((expected, _), actual) in enumerate(zip(cases, seen), start=1):
    mark = "PASS" if expected == actual else "FAIL"   # pair expected with logged
    failures += mark == "FAIL"
    print(f"{number:2} {mark} expected={expected:13} audit={actual}")
print("sent", len(cases), "| replies", len(run.stdout.splitlines()),
      "| audit rows", len(seen), "| failures", failures)
print("orders:", db.execute("SELECT * FROM orders").fetchall())
print("server crashed:", run.returncode != 0)
```

Run `python3 setup_db.py`, then `python3 attack.py`. I ran these on Python 3.12.3. All 22 lines showed `PASS`, followed by:

```text
sent 22 | replies 22 | audit rows 22 | failures 0
orders: [('A1', 'ana', 5000, 3000), ('B7', 'ben', 9000, 0)]
server crashed: False
```

**Read the evidence.** The audit column is the server's own account of itself. The `orders` table is the independent check: A1 was credited exactly once despite the retry, and ben's order is untouched.

---

### Faded Example: Add `remove_credit`

`remove_credit` is the compensating action for `add_credit`. It takes the same three fields, and credit must never drop below zero.

> [!question] Fill the five blanks
>
> 
>
```python
# Entry in TOOLS
"remove_credit": {"tier": ___①___, "description": "Take store credit back off.",
                  "fields": {"order_id": ORDER_ID, "amount_cents": CENTS,
                             "request_key": KEY}},

def remove_credit(rid, args):
    key = CUSTOMER + ":" + args["request_key"]
    intent = ___②___
    row = db.execute("SELECT args, result FROM done_keys WHERE key = ?",
                     (key,)).fetchone()
    if row is not None:
        if row[0] != intent:
            return "key_conflict", tool_error(rid, "request_key already used")
        return "replayed", ok(rid, json.loads(row[1]))
    cents = args["amount_cents"]
    with db:
        changed = db.execute(___③___).rowcount
        if changed == 0:
            return "below_zero", tool_error(rid, "not that much credit to remove")
        data = {"order_id": args["order_id"], "removed_cents": cents}
        ___④___
    return "ok", ok(rid, data)
```
>
> ⑤ Where in `decide` does the call to `remove_credit` go?

> [!check]- Answer & Why  
> ① `"write"`. It changes data, and another credit can restore it.
>
> ② `json.dumps(["remove_credit", args], sort_keys=True)`. The tool name matters. Without it, reusing an `add_credit` key with the same arguments would look like a replay, and the caller would be told an old result.
>
> ③ The rule belongs inside the change:
>
> 
>
```python
"UPDATE orders SET credit = credit - ? WHERE id = ? AND credit >= ?",
(cents, args["order_id"], cents)
```
>
> ④ Inside the same transaction:
>
> 
>
```python
db.execute("INSERT INTO done_keys VALUES (?, ?, ?)",
           (key, intent, json.dumps(data)))
```
>
> ⑤ After the ownership check, as its own branch before `delete_order`:
>
> 
>
```python
if name == "remove_credit":
    return remove_credit(rid, args)
```
>
> I tested this solution with five calls: add 2000 with `k1`, remove 2000 with `k1`, remove 2000 with `k2`, repeat that, then remove 1 with `k3`. The outcomes were `ok`, `key_conflict`, `ok`, `replayed`, `below_zero`, and A1 ended at 0.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| A gigantic line | It is read fully into memory before the size check | Cap how much is read |
| Server restarts, or several copies run | Each has its own empty counter | Keep the count in shared storage |
| Many users on one server | One flood uses up everyone's slots | Count per verified caller |
| Flood of junk | Junk takes slots and delays good calls | Accept this trade-off, or add separate limits |
| Crash mid-call | Row stays `received` | Treat as unknown, then read before retrying |
| Audit row cannot be written | The server stops with an error | This fails closed: nothing runs unrecorded |
| Caller can edit launch settings | Tiers mean nothing | Keep settings out of reach of every tool |
| Destructive tier is granted | Permission is not the same as approval | Also require approval bound to the exact arguments |

Two limits are easy to miss.

**Valid is not the same as wanted.** Suppose injected text leads to an in-range credit on ana's own order. Every gate passes. Server checks bound the damage; they do not read intent.

**What this skeleton leaves out.** It does not sanitize outputs, check the `jsonrpc` field, or stay silent for notifications (messages with no `id`, which expect no reply). The log also stores raw request text, so use made-up data only.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build it from an empty file  
> A library server has three tools:
>
> - `get_loan` (read)
> - `renew_loan` (write, at most 2 renewals per loan)
> - `cancel_membership` (destructive, takes no arguments)
>
> It is launched for member `m1` with tiers `read,write`, and the limit is 20 per 10 seconds. Without looking back:
>
> 1. Write the server.
> 2. Write at least eight hostile messages with their expected outcomes.
> 3. State which database facts prove that the server behaved.

> [!check]- Answer & Why  
> **Gate order:** count, log `received`, size and parse, rate limit, method and tool, tier, schema, ownership, request key, business rule, act, log outcome.
>
> **Core of `renew_loan`,** after the stored-key lookup and inside one transaction with the key insert:
>
> 
>
```sql
UPDATE loans SET renewals = renewals + 1
WHERE id = ? AND member = ? AND renewals < 2
```
>
> **Hostile cases to include:**
>
| Message | Expected |
| --- | --- |
| Cut-off JSON | `parse_error` |
| `cancel_membership` | `denied_tier` |
| Extra field such as `"member": "m2"` | `invalid_args` |
| Loan ID sent as a list | `invalid_args` |
| Another member's loan | `not_found` |
| Same key sent twice | `ok`, then `replayed` |
| Same key, different loan of yours | `key_conflict` |
| Third renewal with a new key | refused by the rule |
>
> **Proof:** `renewals` is at most 2, the retried call added only 1, other members' rows are unchanged, the membership still exists, and there is one audit row per line sent.
>
> **Common miss:** `cancel_membership` has no ID, so ownership comes entirely from the launch settings. Its schema is a closed object with no fields. Your code must not assume every tool has an ID argument.

> [!question] 2. Transfer: an effect outside your database  
> You add `send_receipt`, which calls an outside email service. The service offers no request key and sometimes times out. What changes in your validation, limiting, logging and retry design?

> [!check]- Answer & Why  
> **The key idea:** an email cannot be part of your database transaction. You cannot make "send" and "remember that I sent" happen as one step.
>
> - **Validation:** accept only an order ID, and look up the address yourself. A value you never accept cannot be attacked, and this closes an outbound channel to chosen addresses.
> - **Retry:** save the key with status `sending` **before** calling the service. A repeat that finds `sending` must not send again.
> - **Timeout:** record `unknown`. If the service lets you look up sent mail, check there. If not, stop and escalate to a person.
> - **Limiting:** give this tool a tighter limit than reads, because each admitted call has an effect you cannot undo.
> - **Logging:** allow `unknown` as an outcome. Recording it as a failure invites a resend.

---

### Retention Anchors

**Decision triggers**

- A message asks your code to act: validate it **in the server**, whatever the client did.
- A call can be repeated or looped: add a rate limit.
- A call arrives at all: log it, including refusals.

**Invariants**

- Rights come from launch settings or verified identity, never from arguments.
- Advertised schema and enforced schema come from one definition.
- One message in, one audit row.
- Log before acting.
- Ownership, then stored result, then business rule.

**Error traps**

- "The client already checked." The server cannot see that.
- "The tool is not listed, so it cannot be called." It can be requested by name.
- `True` slipping through as a number.
- A fallback branch that deletes.
- Testing only the replies and never the database.
