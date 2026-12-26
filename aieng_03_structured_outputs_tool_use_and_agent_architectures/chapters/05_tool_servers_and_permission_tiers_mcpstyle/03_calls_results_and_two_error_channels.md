## Calls, Results, and Two Error Channels

### Advance Organizer

**Goal.** You will write the code in a tool server that runs when a `tools/call` request arrives. For every way the call can go wrong, you will send the failure down the correct path.

**What you already have**

- **Errors as data:** a failure comes back as a structured value the caller can read and act on, not as a crash.
- **Advertising capabilities:** through `tools/list`, the client has learned each tool's `name`, `description`, `inputSchema` and `outputSchema`.

**Terms used here**

- A **handler** is the function that runs when a particular kind of message arrives.
- The **envelope** is the outer part of the request: the request `id`, the method, the tool name and the arguments object.
- A **channel** is one of the two places in a reply where a failure can be reported.

**When this applies.** Use this procedure whenever your code exposes an action to a model through a tool server, especially when the action touches a database or an outside API.

---

> [!question] Entry Prediction  
> A server reports every failure in the same way. Your harness shows the model only the words "Tool call failed." The step budget is 10.
>
> 
>
```text
step 1  model  → schedule_delivery {"order_id":"A17","date":"next Friday"}
step 1  server → error -32603 "tool failed"
step 2  model  → ?
```
>
> What is the model likely to do next, how does the run probably end, and what would you fix?

> [!check]- Answer & Why  
> The model has no clue that the date format was the problem. It is likely to send the same call again (a blind retry), or to change something unrelated such as the order ID. The run can loop until it reaches the budget-exhausted terminal state.
>
> The first divergence is the model's argument at step 1. The exhausted budget at step 10 is only the later symptom. The fix in your code is the server's reply, which withheld what the model needed to repair its call.

---

### Conceptual Why + Worked Example

#### The two channels

A reply to `tools/call` can report failure in two places.

|  | **Protocol error** | **Tool execution error** |
| --- | --- | --- |
| Shape on the wire | top-level `error` with a numeric `code` | a normal `result` with `isError: true` |
| Meaning | the request could not be served as a request | the call reached the tool, but the tool did not deliver |
| Who can usually fix it | your code or a developer | the model, or a person |

In the 2026-07-28 MCP specification, protocol errors cover an unknown tool, a request that does not fit the request schema, and server errors. Tool execution errors cover API failures, invalid input such as a wrongly formatted date, and business logic errors. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

The reason for the split is **who reads the message**. A client should give tool execution errors to the model so it can correct itself. It may also pass on protocol errors, but recovery from those is less likely. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

So "every failure is an error, so use the error field" is wrong. A bad date is something the model can repair, and it needs to be told how.

#### Envelope versus arguments

One case trips up many people. A missing or wrongly typed **argument** looks like a malformed request, but it belongs in the result channel. The specification says invalid tool arguments are reported as tool execution errors with `isError` set to true. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/schema)

- Broken envelope (for example, `arguments` is a list instead of an object): protocol error.
- Sound envelope, but the arguments break the tool's `inputSchema`: tool execution error.

#### Why this matters over many steps

Take illustrative numbers. A workflow has 6 independent steps, and each succeeds on the first try 80% of the time. Without usable feedback, end-to-end success is $0.8^6 \approx 0.26$.

Now suppose a clear error message lets one retry rescue 9 in 10 of the failures. Each step succeeds $0.8 + 0.2 \times 0.9 = 0.98$ of the time, and $0.98^6 \approx 0.89$.

The error message is external evidence, produced by a check in code. That is why it can help where asking the model to "double-check" with no new information is unreliable.

#### The handler as four gates

This is the Parse–Validate–Act boundary again, now inside the tool server, with one extra check on the way out.

```mermaid
flowchart TD
    R["tools/call request"] --> G1{"Gate 1: envelope sound<br/>and tool name known?"}
    G1 -- no --> P1["Protocol error -32602"]
    G1 -- yes --> G2{"Gate 2: arguments fit<br/>inputSchema?"}
    G2 -- no --> T["Result with isError true"]
    G2 -- yes --> G3{"Gate 3: check meaning,<br/>then use database and API"}
    G3 -- expected failure --> T
    G3 -- unexpected exception --> P2["Protocol error -32603"]
    G3 -- value returned --> G4{"Gate 4: value fits<br/>outputSchema?"}
    G4 -- no --> P2
    G4 -- yes --> OK["Result with content and<br/>structuredContent"]
```

#### `structuredContent` and `outputSchema`

A successful result carries `content`, a list of blocks that can hold text. It can also carry `structuredContent`, the same answer as a JSON value your code can read directly.

- If a tool declares an `outputSchema`, the server must return structured results that conform to it, and clients should validate them. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- A tool returning structured data should also put the serialized JSON in a text block, for backwards compatibility. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

The name invites a mix-up. `structuredContent` has nothing to do with LLM structured outputs, meaning schema-constrained model generation. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

|  | LLM structured outputs | `structuredContent` |
| --- | --- | --- |
| Who produces it | the model | your server code |
| Typical use | arguments going **into** a tool | data coming **out** of a tool |
| How shape is enforced | token mask during generation | ordinary validation after the value is built |
| A shape failure points to | truncation, refusal or an unsupported constraint | a bug or unexpected upstream data |

Even if the model's arguments were generated under strict mode, keep Gate 2. Your server cannot assume every caller used it, and rules such as "the date is in the future" are left for code to check.

#### Worked example: `schedule_delivery`

The tool reads an order, books a courier through an outside API, and records the booking. The request on the wire looks like this:

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call",
 "params": {
   "name": "schedule_delivery",
   "arguments": {"order_id": "A17", "date": "next Friday"},
   "_meta": {
     "io.modelcontextprotocol/protocolVersion": "2026-07-28",
     "io.modelcontextprotocol/clientInfo": {"name": "my-harness", "version": "0.1"},
     "io.modelcontextprotocol/clientCapabilities": {}}}}
```

The code below assumes an outer dispatcher has already parsed the JSON, checked the method name and checked `_meta`. The dictionaries `db["orders"]` and `db["bookings"]` stand in for database tables.

```python
import datetime, json, sys, traceback

TODAY = datetime.date(2026, 12, 26)   # fixed, so a replayed trace behaves the same

class ToolFailure(Exception):
    """An expected failure. Its message is written for the model."""

def check(value, schema, path="$"):
    """Return None if value fits schema, else a message naming the path."""
    kinds = {"object": dict, "string": str}
    if not isinstance(value, kinds[schema["type"]]):
        return f"{path}: expected {schema['type']}"
    if "enum" in schema and value not in schema["enum"]:
        return f"{path}: must be one of {schema['enum']}"
    if schema["type"] == "object":
        props = schema.get("properties", {})
        for key in schema.get("required", []):
            if key not in value:
                return f"{path}.{key}: required but missing"
        for key, item in value.items():
            if key in props:
                problem = check(item, props[key], f"{path}.{key}")
                if problem:
                    return problem
            elif schema.get("additionalProperties") is False:
                return f"{path}.{key}: not an allowed property"
    return None

def schedule_delivery(args, db, courier):
    # Meaning checks come before any effect.
    try:
        day = datetime.date.fromisoformat(args["date"])
    except ValueError:
        raise ToolFailure(f"date {args['date']!r} is not a calendar date. "
                          f"Send YYYY-MM-DD. Today is {TODAY}.")
    if day <= TODAY:
        raise ToolFailure(f"date {day} is not after today ({TODAY}). "
                          "Choose a later date.")
    order_id, date = args["order_id"], str(day)
    if order_id not in db["orders"]:
        raise ToolFailure(f"order {order_id!r} does not exist. "
                          "Look up the real order_id; do not guess one.")

    held = db["bookings"].get(order_id)
    if held and held["date"] != date:
        raise ToolFailure(f"order {order_id} already has a booking (or an "
                          f"unconfirmed attempt) on {held['date']}. This tool "
                          "cannot move it. Hand off to a person.")
    result = {"order_id": order_id, "date": date}
    if held and held["booking_id"]:
        return {**result, "booking_id": held["booking_id"],
                "status": "already_booked"}

    db["bookings"][order_id] = {"date": date, "booking_id": None}  # intent first
    key = f"delivery:{order_id}:{date}"      # same intent, same key
    try:
        booking_id = courier.book(key, order_id, date)
    except ConnectionRefusedError:           # request never left
        if held is None:                     # remove only what THIS call wrote
            del db["bookings"][order_id]
        raise ToolFailure("courier refused the connection; this attempt booked "
                          "nothing. You may retry this same call once.")
    except (TimeoutError, ConnectionResetError):   # may or may not have booked
        try:
            booking_id = courier.find(key)   # read before writing again
        except (TimeoutError, ConnectionError):
            booking_id = None
        if booking_id is None:
            raise ToolFailure(f"outcome UNKNOWN for order {order_id} on {date}. "
                              "Repeating this exact call is safe. "
                              "Do not try another date.")
    db["bookings"][order_id]["booking_id"] = booking_id
    return {**result, "booking_id": booking_id, "status": "booked"}

TEXT = {"type": "string"}
TOOLS = {
    "schedule_delivery": {
        "run": schedule_delivery,
        "inputSchema": {
            "type": "object",
            "properties": {"order_id": TEXT, "date": TEXT},
            "required": ["order_id", "date"],
            "additionalProperties": False,
        },
        "outputSchema": {
            "type": "object",
            "properties": {
                "order_id": TEXT, "date": TEXT, "booking_id": TEXT,
                "status": {"type": "string",
                           "enum": ["booked", "already_booked"]},
            },
            "required": ["order_id", "date", "booking_id", "status"],
            "additionalProperties": False,
        },
    },
}

def protocol_error(rid, code, message):
    return {"jsonrpc": "2.0", "id": rid,
            "error": {"code": code, "message": message}}

def tool_reply(rid, text, is_error, data=None):
    result = {"resultType": "complete",
              "content": [{"type": "text", "text": text}],
              "isError": is_error}
    if data is not None:
        result["structuredContent"] = data
    return {"jsonrpc": "2.0", "id": rid, "result": result}

def handle_tools_call(request, db, courier):
    rid = request["id"]

    # Gate 1: the envelope. Is this a call that can be dispatched at all?
    params = request.get("params")
    if not isinstance(params, dict) or not isinstance(params.get("name"), str):
        return protocol_error(rid, -32602, "params.name must be a string")
    name, args = params["name"], params.get("arguments", {})
    if not isinstance(args, dict):
        return protocol_error(rid, -32602, "params.arguments must be an object")
    if name not in TOOLS:
        return protocol_error(rid, -32602, f"Unknown tool: {name}")
    tool = TOOLS[name]

    # Gate 2: the arguments, against inputSchema. The model wrote these.
    problem = check(args, tool["inputSchema"])
    if problem:
        return tool_reply(rid, f"Invalid arguments: {problem}", True)

    # Gate 3: run. Expected failures and bugs take different channels.
    try:
        data = tool["run"](args, db, courier)
        problem = check(data, tool["outputSchema"])    # Gate 4: outbound
        if problem:
            raise RuntimeError(f"output broke outputSchema: {problem}")
    except ToolFailure as failure:
        return tool_reply(rid, str(failure), True)
    except Exception:
        traceback.print_exc(file=sys.stderr)   # stdout carries protocol only
        return protocol_error(rid, -32603,
                              "Internal error; an action may have happened")
    return tool_reply(rid, json.dumps(data), False, data)
```

#### Why it is built this way

| Decision | Reason |
| --- | --- |
| `ToolFailure` is its own class | It separates "I expected this and can explain it" from "my code broke". |
| Meaning checks come first | A rejected call leaves nothing to undo. |
| Intent is recorded before the API call | An unconfirmed attempt on one date blocks a second booking on another. |
| Timeout leads to `find` | The outcome is unknown, so read before writing again. |
| Exception details go to `stderr` | The developer gets the detail; the caller gets a short message. |

#### The same handler, replayed

| Call | What happens | Reply channel |
| --- | --- | --- |
| `book_delivery` | no such tool | `error` -32602 |
| A17, no date | fails `inputSchema` | `isError: true`, names `$.date` |
| A17, "next Friday" | fails meaning check | `isError: true`, gives format and today's date |
| A17, 2027-01-01 | books | `structuredContent`, `booked` |
| same call again | record found | `structuredContent`, `already_booked` |
| B20, courier books, reply lost | `find` recovers the ID | `structuredContent`, `booked` |
| C30, courier refuses connection | nothing booked | `isError: true` |
| C30, courier returns a number as the ID | output fails schema | `error` -32603 |

#### The harness side

The client must read **both** channels.

```python
def route(reply, output_schema):
    """Who deals with this reply: the model, or your code?"""
    if "error" in reply:                          # protocol error
        return "code", reply["error"]["message"]
    result = reply["result"]
    text = result["content"][0]["text"]
    if result.get("isError"):                     # tool execution error
        return "model", "TOOL ERROR: " + text     # append as observation
    data = result.get("structuredContent")
    problem = check(data, output_schema)          # verify, do not assume
    if problem:
        return "code", f"server broke its outputSchema: {problem}"
    return "model", json.dumps(data)
```

For an unknown-tool error, your code can fetch `tools/list` again, since a cached list may be stale. If that does not resolve it, end in a failure or needs-human state.

---

### Faded Example

Add a **read** tool, `get_tracking`. It takes a `booking_id`, asks the courier API for the state, and returns `booking_id` and `state`. The allowed states are `scheduled`, `out_for_delivery` and `delivered`.

```python
def get_tracking(args, db, courier):
    booking_id = args["booking_id"]
    known = {b["booking_id"] for b in db["bookings"].values()}
    if booking_id not in known:
        ________                      # (A)
    try:
        state = courier.status(booking_id)
    except (TimeoutError, ConnectionError):
        ________                      # (B)
    if state not in ("scheduled", "out_for_delivery", "delivered"):
        ________                      # (C) courier sent "lost"
    return ________                   # (D)
```

> [!question] Fill (A) to (D)  
> Also answer: which lines of `handle_tools_call` must change to support this tool?

> [!check]- Answer & Why
>
> 
>
```python
# (A)
raise ToolFailure(f"no booking {booking_id!r}. Use a booking_id "
                  "returned by schedule_delivery.")
# (B)
raise ToolFailure("courier unreachable. This was a read and changed "
                  "nothing. Retry once, then report status unavailable.")
# (C)
raise ToolFailure(f"courier sent unrecognized state {state!r}. "
                  "Do not guess a status; hand off to a person.")
# (D)
{"booking_id": booking_id, "state": state}
```
>
> **(A)** The model can fix this by using a real ID. **(B)** Unlike the booking case, no write is in doubt, so a bounded retry is harmless. **(C)** Unexpected data from outside is a failure you can anticipate and explain. Gate 4 remains as the backstop for your own bugs.
>
> **No lines of the handler change.** You add an entry to `TOOLS` with `run`, `inputSchema` and `outputSchema`, and advertise the same definition in `tools/list`.

---

### Boundary Conditions & Failure Modes

#### The effect happened, then something broke

In the last replay row, the courier may have booked, yet the output check failed. That is why the -32603 message says an action may have happened. For a write, the harness should treat this as **unknown**, not as failure. Here the bad ID is now stored, so repeats fail the same way until a person repairs it.

#### The right channel with a useless message

`isError: true` with the text "Error" recreates the blind retry. Say what was wrong, what to do next, and whether repeating is safe.

#### A client that reads only one channel

A harness that checks only for `error` will treat `isError: true` as success. That is a silent failure.

#### Correct channel, endless retries

The server's "retry once" is only a request written in text. Your harness still needs the attempt cap, step budget and repeated-action detection.

#### Valid shape, wrong facts

`outputSchema` would accept a well-formed booking ID that belongs to a different order. Check facts against records.

#### Versions and libraries differ

- The 2025-06-18 schema typed `structuredContent` as an optional JSON object. In 2026-07-28 it can be any JSON value, including arrays and strings. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2025-06-18/schema)[modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- Not every server follows the unknown-tool rule. At least one documents returning an unknown tool as a result with `isError: true`. Do not build a client that depends on every server being strict. [docs](https://docs.rs/crate/oxml-mcp/latest)

#### Two choices this unit makes for you

- Error replies here omit `structuredContent`. This avoids sending error data that conflicts with a success-shaped `outputSchema`.
- The dictionary store is not safe when two workers race. A real server would use a unique constraint and a database transaction.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> You serve `transfer_stock(sku, from_bin, to_bin, quantity)`. It updates a database and then notifies a warehouse API. That API does **not** accept an idempotency key. For each incident, give the channel, a short message and the retry advice.
>
> 1. The caller asks for `move_stock`, which you never listed.
> 2. `quantity` is the string `"five"`.
> 3. `quantity` is 500, but the source bin holds 40.
> 4. The warehouse request is sent, then times out, and no lookup can confirm it.
> 5. A typo in your code raises `KeyError` before any write.
> 6. `params.arguments` is a list.

> [!check]- Answer & Why
>
| # | Channel | Message and retry advice | Why |
| --- | --- | --- | --- |
| 1 | `error` -32602 | "Unknown tool: move_stock" | No tool was reached. |
| 2 | `isError: true` | "`$.quantity`: expected integer. Send a number such as 5." | A bad argument the model can fix. |
| 3 | `isError: true` | "Bin holds 40. Request 40 or fewer, or ask a person." | A business rule. Do not silently reduce the quantity. |
| 4 | `isError: true` | "Outcome UNKNOWN. Do not repeat. Hand off to a person." | Without a key or a lookup, repeating could duplicate the notice. Fail closed. |
| 5 | `error` -32603 | "Internal error" | Your bug; new arguments will not repair it. |
| 6 | `error` -32602 | "arguments must be an object" | The envelope is broken. |
>
> Incident 4 differs from the worked example. There, the courier honored an idempotency key, so repeating was safe. The advice in an error message must match what the downstream system actually guarantees.

> [!question] Transfer: a server that calls another server  
> Your tool `quote_reorder` calls `lookup_supplier` on a second tool server. What do you return to **your** caller in each case?
>
> - (a) Downstream says `isError: true`, "code must be 6 digits". The code came from your caller's `supplier_code` argument.
> - (b) Downstream returns protocol error -32602, unknown tool.
> - (c) Downstream reports success but omits `price`, which your result requires.

> [!check]- Answer & Why  
> These are design judgments obtained by applying the channel rule. The answer depends on **your caller's** position, not on which channel the downstream server used.
>
> - **(a)** `isError: true`, naming your argument: "`supplier_code` must be 6 digits." Your caller can fix it.
> - **(b)** Refresh the downstream tool list once. If the tool is still unknown, return -32603. Your server is misconfigured, and no change of arguments will help your caller.
> - **(c)** `isError: true`: "Supplier data has no price; do not estimate one." This is unexpected outside data, like the courier's "lost" state. Gate 4 should not be the first place you notice it.
>
> In every case, build a fresh reply with your caller's request `id`. Do not forward the downstream envelope.

---

### Retention Anchors

**Decision triggers, asked in order**

1. Is the envelope broken, or the tool name unknown? Use a protocol error (-32602).
2. Did my own server break? Use a protocol error (-32603).
3. Was the tool reached but unable to deliver? Use `isError: true` with an actionable message.
4. Did it succeed? Return `content` plus `structuredContent` that fits `outputSchema`.

**Invariants**

- Arguments that break `inputSchema` go in the result channel.
- Check meaning before causing any effect.
- A write with an unknown outcome is never reported as "nothing happened".
- The client reads both channels.

**Error traps**

- "All failures are protocol errors." The model loses the information it needs to repair the call.
- "`structuredContent` is LLM structured output." Your code produces it, and your code validates it.
- "`isError` means it is safe to retry." Only the specific failure and its idempotency guarantee can tell you that.
