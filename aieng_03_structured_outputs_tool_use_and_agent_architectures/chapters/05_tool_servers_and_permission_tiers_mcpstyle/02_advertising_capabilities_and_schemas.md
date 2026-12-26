## Advertising Capabilities and Schemas

### Advance Organizer

**Goal.** Starting from a blank file, write the two replies that let a client learn what your tool server offers: the **discovery reply** and the **tool-list reply**.

**Prerequisite refreshers**

- **JSON Schema** is a set of rules, written in JSON, that says which shapes of data are acceptable (`type`, `properties`, `required`, `additionalProperties`).
- **Host, client, server:** the host is your agent application, the client is the part of it that speaks the protocol, and the server is a separate program that runs actions on request.

**When this applies.** You are building or debugging a tool server that follows the **MCP** (Model Context Protocol) **revision** dated 2026-07-28. A revision is one dated edition of the protocol's rulebook. The examples use **stdio**: messages travel over a program's standard input and output.

**Four new ideas**

| Idea | Plain meaning |
| --- | --- |
| Stateless requests | Every request brings everything the server needs to understand it |
| `server/discover` | "Which protocol versions and features do you support?" |
| `tools/list` entries | "Which tools do you have, and what shapes do they take?" |
| Cache lifetime | "How long may you reuse this answer before asking again?" |

> [!question] Entry Prediction  
> This server was written the older way. It expects an opening **handshake**, a first exchange where both sides agree on settings before doing anything else.
>
> 
>
```python
memory = {}

def handle(msg):
    if msg["method"] == "initialize":
        memory["version"] = msg["params"]["protocolVersion"]
        return hello_reply(msg)
    if "version" not in memory:
        return error_reply(msg, "not initialized")
    if msg["method"] == "tools/list":
        return tool_list_reply(msg)
```
>
> A 2026-07-28 client sends `tools/list` as its very first message, with the version written inside that message. What happens? Would it be a good fix to remember the version from whichever request arrives first?

> [!check]- Answer & Why  
> The server replies `not initialized`. The client has no `initialize` step to send, so every retry gets the same answer. This is the familiar pattern where an unchanged request repeats the mistake.
>
> The **first divergence** is the line that requires something remembered from an earlier message. The error at `tools/list` is only the symptom.
>
> Remembering the first request's version is not a fix. A restarted server loses it, a second copy of the server never had it, and a later unrelated request on the same pipe may declare something different. Read the version from **the message in your hand**, every time.

### Conceptual Why + Worked Example

#### 1. Why every request repeats itself

A **session** is memory a server keeps about one connected client. The 2026-07-28 revision has none at the protocol level. It removed the opening handshake, and each request now carries its protocol version and the client's capabilities. **Capabilities** are the optional protocol features a side says it supports. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

This information sits in `_meta`, a dictionary inside `params` that holds facts *about* the message, as opposed to the task itself.

| Key inside `params._meta` | Must be sent? | Purpose |
| --- | --- | --- |
| `io.modelcontextprotocol/protocolVersion` | Yes | Which rulebook this message follows |
| `io.modelcontextprotocol/clientCapabilities` | Yes (may be `{}`) | What the client can handle for this request |
| `io.modelcontextprotocol/clientInfo` | Recommended | Client name and version, for logs |

The long prefix is a namespace: it keeps these official keys from colliding with keys other people invent. A request missing a required field is malformed, and the server must reject it with error code `-32602`. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/index.md)

The benefit is that any copy of your server can answer any request, including one that restarted a second ago.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Tool server
    C->>S: server/discover (version and capabilities inside)
    S-->>C: supported versions, server capabilities, cache hints
    C->>S: tools/list (version and capabilities inside again)
    S-->>C: tool entries, cache hints
    Note over S: Nothing about the client is stored between these two
```

#### 2. What discovery answers

A server must implement `server/discover`, but a client is allowed to skip it and send another request straight away. So `tools/list` must work even if discovery was never called. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/discover.md)

Here is the request for our running example, a shop's support agent talking to its order server.

```json
{"jsonrpc": "2.0", "id": 1, "method": "server/discover",
 "params": {"_meta": {
   "io.modelcontextprotocol/protocolVersion": "2026-07-28",
   "io.modelcontextprotocol/clientCapabilities": {},
   "io.modelcontextprotocol/clientInfo": {"name": "support-agent", "version": "0.1.0"}}}}
```

And the reply:

```json
{"jsonrpc": "2.0", "id": 1,
 "result": {
   "resultType": "complete",
   "supportedVersions": ["2026-07-28"],
   "capabilities": {"tools": {}},
   "ttlMs": 3600000,
   "cacheScope": "public",
   "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "shop-server", "version": "1.0.0"}}}}
```

| Line | Why it is there |
| --- | --- |
| `"id": 1` | Copies the request's id so the client can match reply to request |
| `"resultType": "complete"` | Every result must say what kind it is. `complete` means this is the finished answer |
| `supportedVersions` | A list, so the client can pick one you both speak |
| `"capabilities": {"tools": {}}` | "I offer tools." A server with tools must declare this. The empty dictionary means no extra options |
| `ttlMs`, `cacheScope` | Cache hints, explained in step 4 |
| `serverInfo` | Recommended, for display and logs. It is self-reported and unverified, so never base security decisions on it [modelcontextprotocol.io/…/index.md +2](https://modelcontextprotocol.io/specification/2026-07-28/basic/index.md) |

#### 3. What each tool entry says

`tools/list` returns an array called `tools`. Each entry is the contract for one tool.

| Field | Required? | Who uses it |
| --- | --- | --- |
| `name` | Yes | Code, to pick the right function. Letters, digits, `_`, `-`, `.`, unique within the server |
| `description` | Yes in this unit's practice | The model, to decide **whether** and **when** to use the tool. State the side effect and preconditions |
| `inputSchema` | Yes | The shape of the arguments. It must be a real schema object, never `null` |
| `outputSchema` | Optional | The shape of the data a successful call gives back. Declaring it is a promise you must keep [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools.md) |

Here is the full `tools/list` reply. The request looks like the discovery request, with `"id": 2` and `"method": "tools/list"`.

```json
{"jsonrpc": "2.0", "id": 2,
 "result": {
   "resultType": "complete",
   "tools": [
     {"name": "create_refund",
      "description": "Creates one refund for an existing order. WRITES: money leaves the shop. Look up the order with get_order first. Retries of the same refund must reuse the same idempotency_key.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "order_id": {"type": "string"},
          "amount_cents": {"type": "integer", "minimum": 1},
          "reason": {"type": "string", "enum": ["damaged", "late", "other"]},
          "idempotency_key": {"type": "string"}
        },
        "required": ["order_id", "amount_cents", "reason", "idempotency_key"],
        "additionalProperties": false},
      "outputSchema": {
        "type": "object",
        "properties": {
          "refund_id": {"type": "string"},
          "status": {"type": "string", "enum": ["created", "already_created"]}
        },
        "required": ["refund_id", "status"],
        "additionalProperties": false}},
     {"name": "get_order",
      "description": "Reads one order by its ID. Changes nothing. Returns the amount paid in cents and whether it was already refunded.",
      "inputSchema": {
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
        "additionalProperties": false},
      "outputSchema": {
        "type": "object",
        "properties": {
          "order_id": {"type": "string"},
          "paid_cents": {"type": "integer"},
          "refunded": {"type": "boolean"}
        },
        "required": ["order_id", "paid_cents", "refunded"],
        "additionalProperties": false}}
   ],
   "ttlMs": 300000,
   "cacheScope": "public",
   "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "shop-server", "version": "1.0.0"}}}}
```

**Design reasons**

- `amount_cents` is an integer so that `"$12.50"` or `12.5` cannot pass validation.
- `reason` is an `enum`, a closed choice that code can branch on safely.
- `idempotency_key` should be filled in by your host code from the refund intent. A model inventing a fresh key on each retry would defeat it.
- The tools are listed in a fixed (alphabetical) order. The specification asks for a stable order so that caching works well. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools.md)

#### 4. How long the answer stays good

A **cache** is a saved copy you reuse instead of asking again. Two fields control it.

- `ttlMs` ("time to live, in milliseconds") says how long the copy counts as fresh. `300000` is 300 seconds, or 5 minutes.
- `cacheScope` says who may reuse the copy. `"public"` means anyone, because it holds nothing user-specific. `"private"` means reuse only under the same authorization, such as the same access token (the credential sent with a request). [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching.md)

The freshness rule is `now < t_received + ttlMs`. For our tool list received at 14:00:00: [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching.md)

| Time the client needs the list | Action |
| --- | --- |
| 14:04:59 | Fresh, so use the saved copy |
| 14:05:00 | Stale, so send `tools/list` again |

Both fields are required on complete discovery and tool-list results. A `ttlMs` of `0` means "treat this as stale at once". The number is a hint: your tools could change before it runs out. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching.md)

#### 5. The server code

Save the `tools` array from the reply above into `tools.json`. No framework is needed.

```python
import json, sys

SUPPORTED = ["2026-07-28"]
VERSION = "io.modelcontextprotocol/protocolVersion"
CAPS = "io.modelcontextprotocol/clientCapabilities"
SERVER_META = {"io.modelcontextprotocol/serverInfo":
               {"name": "shop-server", "version": "1.0.0"}}
TOOLS = json.load(open("tools.json"))   # our own fixed data, not client memory

def error(msg, code, text, data):
    return {"jsonrpc": "2.0", "id": msg["id"],
            "error": {"code": code, "message": text, "data": data}}

def result(msg, ttl_ms, fields):
    body = {"resultType": "complete", "ttlMs": ttl_ms,
            "cacheScope": "public", "_meta": SERVER_META}
    body.update(fields)
    return {"jsonrpc": "2.0", "id": msg["id"], "result": body}

def handle(msg):
    meta = msg.get("params", {}).get("_meta", {})     # this message only
    if VERSION not in meta or CAPS not in meta:
        return error(msg, -32602, "Missing required _meta field",
                     {"supported": SUPPORTED})
    if meta[VERSION] not in SUPPORTED:
        return error(msg, -32022, "Unsupported protocol version",
                     {"supported": SUPPORTED, "requested": meta[VERSION]})
    if msg["method"] == "server/discover":
        return result(msg, 3600000, {"supportedVersions": SUPPORTED,
                                     "capabilities": {"tools": {}}})
    if msg["method"] == "tools/list":
        return result(msg, 300000, {"tools": TOOLS})
    return error(msg, -32601, "Method not found", {})

for line in sys.stdin:                    # one message per line
    msg = json.loads(line)
    if "id" in msg:                       # no id = one-way notice, never answered
        print(json.dumps(handle(msg)), flush=True)
```

`handle` never writes to anything that outlives the call. That is what makes it stateless. The JSON above is spread over several lines for reading; over stdio each message goes on one line. Send your own log messages to standard error, because standard output carries the protocol.

#### 6. Advertising a schema does not enforce it

Here is a trace from an agent whose server advertised exactly the schema above.

```text
step 1  client → server : tools/list              → schema received
step 2  host   → model  : messages + tool entries
step 3  model  → host   : {"tool": "create_refund", "arguments":
                           {"order_id": "A-1042", "amount": "$12.50",
                            "reason": "Item was damaged"}}
```

The call breaks the schema in four ways: an unknown field `amount`, a missing `amount_cents`, a missing `idempotency_key`, and a `reason` outside the `enum`. Nothing stopped it, because a tool list is **data sent to the client**. It is not a lock on the model.

```mermaid
flowchart TD
    A["Server advertises inputSchema"] --> B["Client hands it to the host"]
    B --> C{"Host compiles it into a token mask?"}
    C -->|No| D["Model is only asked to follow it"]
    C -->|Yes| E["Model is held to the supported keywords"]
    D --> F["Code parses and validates the arguments"]
    E --> F
    F -->|Rejected| G["Structured error, no action"]
    F -->|Accepted| H["Existence and business checks, then act"]
```

Even with a token mask, two gaps remain. A provider's strict mode may support only some keywords, so a rule like `minimum` may need checking afterwards. And a well-shaped `order_id` may name an order that does not exist. The rule stays **parse, then validate, then act**.

### Faded Example

A warehouse server has two tools. `get_stock` reads the quantity for an SKU (a product code). `reserve_stock` sets units aside, which changes the database. **Each signed-in caller sees a different tool list.** The tool list may be reused for 2 minutes.

Fill in blanks ① to ⑧. The `//` notes and blanks are teaching marks, not valid JSON.

```jsonc
// Reply to server/discover, request id "a7"
{"jsonrpc": "2.0", "id": ①,
 "result": {
   "resultType": ②,
   "supportedVersions": ["2026-07-28"],
   "capabilities": ③,
   "ttlMs": 3600000, "cacheScope": "public"}}

// Reply to tools/list, request id "a8"
{"jsonrpc": "2.0", "id": "a8",
 "result": {
   "resultType": "complete",
   "tools": [
     {"name": "get_stock",
      "description": "Reads the free quantity for one SKU. Changes nothing.",
      "inputSchema": {"type": "object",
        "properties": {"sku": {"type": "string"}},
        "required": ④, "additionalProperties": ⑤}},
     {"name": "reserve_stock",
      "description": ⑥,
      "inputSchema": {"type": "object",
        "properties": {"sku": {"type": "string"},
                       "quantity": {"type": "integer", "minimum": 1},
                       "idempotency_key": {"type": "string"}},
        "required": ["sku", "quantity", "idempotency_key"],
        "additionalProperties": false}}
   ],
   "ttlMs": ⑦,
   "cacheScope": ⑧}}
```

> [!question] Fill ① to ⑧  
> For ⑥, write a description a model could act on safely. Say why you chose ⑧.

> [!check]- Answer & Why
>
| Blank | Answer | Why |
| --- | --- | --- |
| ① | `"a7"` | The reply copies the request id, keeping it a string |
| ② | `"complete"` | This is a finished answer |
| ③ | `{"tools": {}}` | Declares that tools are offered |
| ④ | `["sku"]` | Without `required`, `{}` would be accepted |
| ⑤ | `false` | A closed object rejects invented fields |
| ⑥ | For example: "Reserves units of one SKU. WRITES to inventory. Check get_stock first. Reuse the same idempotency_key on retries." | Names the side effect, the precondition, and the retry rule |
| ⑦ | `120000` | 2 × 60 × 1000 milliseconds |
| ⑧ | `"private"` | The list depends on the caller, so it must not be served to someone else |
>
> The discovery reply stays `public` because it holds nothing caller-specific here. The two replies can have different cache hints.
>
> Both tools omit `outputSchema`. That is legal because it is optional, although declaring it tells the consumer what result shape to expect.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Client declares a version you do not support | Error `-32022`, listing the versions you do support | Client picks a shared version and retries |
| Older client sends `initialize` to a new-style-only server | The handshake fails | Name your supported versions in the error |
| Server follows revision 2025-11-25 or earlier | It expects the handshake | This unit's procedure does not apply to it. A client supporting both can probe with `server/discover` and fall back |
| Tools change while a saved list is still fresh | The client acts on an old contract | Choose a shorter `ttlMs`. A client may also re-fetch early after unexpected errors |
| Caller-specific list marked `public` | One caller can be shown another's list | Use `private`. Cache scope is not a permission check |
| List changes because of an earlier request on the same pipe | Breaks the rules | The list must not depend on the connection or earlier requests, though it may depend on the request's authorization |
| Very long tool list | It can be split into pages using `nextCursor` | Give every page the same `cacheScope` [modelcontextprotocol.io/…/versioning.md +2](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning.md) |

A server can also offer to notify clients when its tool list changes. Our server does not, so it relies on `ttlMs` alone.

**"Stateless" does not mean "no memory anywhere."** Your refund server still keeps its database and its stored key-to-result records. What it must not keep is *protocol* context that a later request silently depends on.

The code above is also deliberately small. A line that is not valid JSON would crash it, so a real server catches that parse failure and returns a JSON-RPC parse error (`-32700`).

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write both replies from a blank file  
> A library server has two tools.
>
> - `search_books` takes a title fragment and returns matching book IDs. It changes nothing.
> - `place_hold` takes a book ID, a member ID and an idempotency key. It writes a hold record and returns a hold ID.
>
> Every caller sees the same list. Discovery may be reused for 1 day and the tool list for 10 minutes. The request ids are `10` (discovery) and `11` (tool list). Include input and output schemas. Assume no handshake and no session.

> [!check]- Answer & Why
>
> 
>
```json
{"jsonrpc": "2.0", "id": 10,
 "result": {"resultType": "complete",
   "supportedVersions": ["2026-07-28"],
   "capabilities": {"tools": {}},
   "ttlMs": 86400000, "cacheScope": "public",
   "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "library-server", "version": "1.0.0"}}}}
```
>
> 
>
```json
{"jsonrpc": "2.0", "id": 11,
 "result": {"resultType": "complete",
   "tools": [
     {"name": "place_hold",
      "description": "Places a hold on one book for one member. WRITES a hold record. Find the book ID with search_books first. Reuse the same idempotency_key on retries.",
      "inputSchema": {"type": "object",
        "properties": {"book_id": {"type": "string"}, "member_id": {"type": "string"},
                       "idempotency_key": {"type": "string"}},
        "required": ["book_id", "member_id", "idempotency_key"],
        "additionalProperties": false},
      "outputSchema": {"type": "object",
        "properties": {"hold_id": {"type": "string"}},
        "required": ["hold_id"], "additionalProperties": false}},
     {"name": "search_books",
      "description": "Finds books whose title contains the given text. Changes nothing.",
      "inputSchema": {"type": "object",
        "properties": {"title_fragment": {"type": "string"}},
        "required": ["title_fragment"], "additionalProperties": false},
      "outputSchema": {"type": "object",
        "properties": {"book_ids": {"type": "array", "items": {"type": "string"}}},
        "required": ["book_ids"], "additionalProperties": false}}
   ],
   "ttlMs": 600000, "cacheScope": "public",
   "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "library-server", "version": "1.0.0"}}}}
```
>
> **Check yourself:**
>
> - Each reply copies its id and has `resultType`, `ttlMs` and `cacheScope`.
> - The times are in milliseconds: 1 day is 86,400,000 and 10 minutes is 600,000.
> - Capabilities appear in discovery, and tool entries appear in the tool list.
> - Each schema is closed and lists its required fields.
> - The writing tool says that it writes.
>
> Your wording and field names may differ.

> [!question] Transfer: diagnose a deployment  
> A team runs 3 identical server copies. Each request goes to one copy at random.
>
> 1. Each copy records the client version when it receives `server/discover`, and rejects `tools/list` if it has no record. The client calls discovery once.
> 2. The tool list differs per employee and is sent with `"cacheScope": "public"` and `"ttlMs": 3600000`.
> 3. The team removed argument checks because "the schema is advertised."
>
> Starting with all copies empty, what share of first `tools/list` requests fail? Fix all three faults.

> [!check]- Answer & Why  
> **Share that fails: 2/3.** Discovery left a record on one copy. The next request reaches that copy with chance 1/3 and one of the other two with chance 2/3. It works sometimes, which makes the bug look like a flaky network.
>
> 1. **Remove the record.** Read and check `_meta` on every request. Sending all traffic to one copy only hides the dependency, and a restart exposes it again.
> 2. **Use `"private"`.** A shared cache could otherwise serve one employee's list to another. Also consider a shorter `ttlMs`, since a removed tool could keep appearing for up to an hour.
> 3. **Restore parse, validate, act.** Advertising tells the consumer the contract. It does not make the model, or any other sender, obey it.

### Retention Anchors

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| You are about to store something from one request for the next | Stop, and read it from the current request |
| You are writing a discovery reply | Include result type, versions, capabilities, lifetime, scope |
| You are writing a tool entry | Include name, description, input schema, and output schema where you can keep the promise |
| The list depends on who is asking | Mark it `private` |
| Model arguments arrive | Validate them, whatever was advertised |

**Invariants**

- Every request states its own version and client capabilities.
- `server/discover` exists on the server, and calling it is optional for the client.
- `ttlMs` is in milliseconds and is a freshness hint, not a guarantee.

**Common error traps**

- Expecting `initialize` under the 2026-07-28 revision.
- Assuming the same pipe means the same conversation.
- Treating an advertised schema as an enforced one.
- Writing `300` when you mean 5 minutes. The correct value is `300000`.
