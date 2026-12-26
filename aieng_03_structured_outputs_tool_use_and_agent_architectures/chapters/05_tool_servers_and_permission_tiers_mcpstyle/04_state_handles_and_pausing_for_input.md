## State Handles and Pausing for Input

### Advance Organizer

**Where you are.** You have a tool server: a separate program that runs actions when asked. This unit covers what happens when one job takes **more than one request**.

**What you need from earlier units:**

- **Preview, Approve, Commit:** propose with no effect, get approval bound to the exact arguments, then write.
- **Two error channels:** a broken request gets a protocol error, while a tool that ran and failed returns a result marked `isError`.

**The problem.** Under the 2026-07-28 revision of the Model Context Protocol (MCP), the server keeps no *session*, meaning no memory tied to a connection from one request to the next. Yet a refund still needs a draft that survives between calls, and a "yes" from the user before money moves.

**Two terms first:**

- A **handle** is an ID string the server creates to name something it stores, such as `drf_x7Qp…` for one refund draft.
- A **verified caller** is the identity the server has confirmed from the login credential on a request. The model does not write it.

> [!question] Entry Prediction  
> A server with no session receives `issue_refund`. It needs the user's approval first. Which design works, and how do the other two fail?
>
> - **A.** Keep the request open, remember it in server memory, and wait for a second message carrying the answer.
> - **B.** Return an error saying "confirmation required". The model then calls again with `"confirm": true`.
> - **C.** Finish the request with a reply saying "I need input". The client asks the user, then calls the same tool again with the answer attached.

> [!check]- Answer & Why  
> **C.** The first request ends, and the second one carries everything needed to continue.
>
> **A** depends on the same server process still being there and remembering. A restart, or a second server copy receiving the answer, breaks it.
>
> **B** lets the model write its own approval. Nothing in that path requires a user to see anything.

---

### Concrete-to-Abstract Model

#### A failing trace: the server that remembers

This server stores "the current draft" in a variable in its own memory.

| Step | Call | Server memory afterwards | Reply |
| --- | --- | --- | --- |
| 1 | `create_refund_draft("A-100", 2500)` | current = A-100 | ok |
| 2 | `create_refund_draft("B-200", 9000)` | current = **B-200** | ok |
| 3 | `issue_refund()`, meant for A-100 | B-200 refunded | **ok** |

Step 3 moves 9000 cents on the wrong order and raises no error. The first divergence is at step 2, where one slot was overwritten. If step 3 had reached a different server copy, you would have seen "no current draft" instead.

#### Primitive 1: pass the handle as an argument

The fix is to make the reference visible:

```json
{"name": "create_refund_draft",
 "description": "Stores a refund draft and returns draft_id. Moves no money. Drafts expire after 1 hour.",
 "inputSchema": {"type": "object", "additionalProperties": false,
   "properties": {"order_id": {"type": "string"}, "amount_cents": {"type": "integer"}},
   "required": ["order_id", "amount_cents"]}}
```

The reply contains `draft_id`, and `issue_refund` requires it as an argument. Step 3 now has to say *which* draft it means.

A handle is not a special protocol type. On the wire it is an ordinary string in a tool result and later in a tool argument; the pattern is design guidance rather than a protocol feature. Two consequences follow: [modelcontextprotocol](https://modelcontextprotocol.io/seps/2567-sessionless-mcp)

- The model carries the handle in its message list. If you trim or summarize old messages, keep live handles.
- State the lifetime in the tool description, and return a clear "expired" error so the model can create a new draft.

#### Primitive 2: a handle names, it does not permit

`draft_id` answers "which draft?". It does not answer "may you act on it?". Handles get copied into logs and into prompts for other workers, so a server with logins should check the handle together with the caller's identity on every call. In practice this is your ownership check: [modelcontextprotocol](https://modelcontextprotocol.io/seps/2567-sessionless-mcp)

```sql
SELECT ... FROM drafts WHERE draft_id = ? AND owner = ?   -- owner = verified caller
```

If a server has **no** logins, the handle is all it can check, so whoever holds it can use it. Such a handle needs at least 128 bits of secure randomness and a limited lifetime. [modelcontextprotocol](https://modelcontextprotocol.io/seps/2567-sessionless-mcp)

#### Primitive 3: `input_required`, then a retried call

When the server needs something from the user, it returns a normal JSON-RPC **result** of a special type. This is neither a protocol error nor `isError`.

```json
{"jsonrpc": "2.0", "id": 2, "result": {
  "resultType": "input_required",
  "inputRequests": {"confirm": {"method": "elicitation/create", "params": {
      "mode": "form",
      "message": "Refund 2500 cents on order A-100?",
      "requestedSchema": {"type": "object",
        "properties": {"approve": {"type": "boolean"}}, "required": ["approve"]}}}},
  "requestState": "eyJhbW91bnRf….9f2c…"}}
```

- `inputRequests` holds the questions, each under a key. *Elicitation* is MCP's word for asking the user for input.
- `requestState` is the server's note to itself, held by the client until the retry.

The client asks the user and sends **the same call again**, with two additions:

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {
  "name": "issue_refund",
  "arguments": {"draft_id": "drf_x7Qp…"},
  "inputResponses": {"confirm": {"action": "accept", "content": {"approve": true}}},
  "requestState": "eyJhbW91bnRf….9f2c…"}}
```

The retry needs a different request `id`, and the client must echo `requestState` exactly without reading or changing it. The `action` can also be `decline` or `cancel`. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)

Examples here omit the `_meta` block that carries the protocol version and client capabilities on every real request. A server must not ask for a kind of input the client has not declared it supports. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)

The model made one tool call and got one observation. The client and user handled the pause.

**Invariant:** *every request must be decidable from what it carries plus what is in durable storage.* Never from what one server process happens to remember.

#### Why the echoed state needs a seal

`requestState` leaves the server and comes back through a program the server does not control. It crosses a trust boundary, just as model-written arguments do.

The server therefore attaches an **HMAC**: a fingerprint computed from the text *and a secret key*. Change one character and the fingerprint no longer matches, and without the key nobody can compute a new one that does.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![A courier holds a see-through sealed bag with a readable note, while a clerk at a counter checks whether the seal is intact.](Attachments/ch05_it04_v1.png)
*Signed requestState is like a clear evidence bag: visible to the carrier, and alteration shows.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

In the analogy, the courier is the client, the note is your state, and the seal is the HMAC. It breaks in two places. Anyone can look at a real seal, but only a holder of the key can check an HMAC. And a sealed bag is hard to duplicate, while a string copies perfectly. So the seal does **not** stop someone sending old state again (*replay*), and it does **not** hide contents, so put no secrets inside.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the whole round trip, no framework

The five blocks below form one runnable file. The business rule here is **one refund per order**. The `caller` value stands in for the verified login.

**Step 1: storage and result shapes.** Drafts and refunds live in the database, so they do not depend on one process's memory. (The in-memory database just keeps the simulation short.)

```python
import base64, hashlib, hmac, json, secrets, sqlite3, time

KEY = secrets.token_bytes(32)  # server-only; real server copies load one shared key
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (order_id TEXT PRIMARY KEY, owner TEXT, paid_cents INTEGER);
CREATE TABLE drafts (draft_id TEXT PRIMARY KEY, owner TEXT, order_id TEXT,
                     amount_cents INTEGER, expires REAL);
CREATE TABLE refunds (order_id TEXT PRIMARY KEY, draft_id TEXT, amount_cents INTEGER);
INSERT INTO orders VALUES ('A-100','ana',2500), ('B-200','ana',9000);
""")

def done(data):
    return {"resultType": "complete", "structuredContent": data,
            "content": [{"type": "text", "text": json.dumps(data)}]}

def tool_error(text):
    return {"resultType": "complete", "isError": True,
            "content": [{"type": "text", "text": text}]}
```

**Step 2: seal and unseal.** `compare_digest` compares fingerprints without leaking, through timing, how much of a guess was right. Base64 only rewrites bytes as plain characters; it hides nothing.

```python
def seal(claims):
    body = json.dumps(claims, sort_keys=True).encode()
    tag = hmac.new(KEY, body, hashlib.sha256).hexdigest()
    return base64.urlsafe_b64encode(body).decode() + "." + tag

def unseal(state):
    try:
        encoded, tag = state.split(".")
        body = base64.urlsafe_b64decode(encoded)
    except (AttributeError, ValueError):
        return None
    good = hmac.new(KEY, body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(tag.encode(), good.encode()):
        return None
    return json.loads(body)
```

**Step 3: create the handle, and build the question.** The draft is the preview: it is stored, but moves no money.

```python
def create_refund_draft(caller, params):
    args = params["arguments"]  # assume already checked against inputSchema
    order = db.execute("SELECT paid_cents FROM orders WHERE order_id=? AND owner=?",
                       (args["order_id"], caller)).fetchone()
    if order is None:
        return tool_error("order not found")
    if not 0 < args["amount_cents"] <= order[0]:
        return tool_error(f"amount_cents must be from 1 to {order[0]}")
    draft_id = "drf_" + secrets.token_urlsafe(16)  # the handle
    with db:
        db.execute("INSERT INTO drafts VALUES (?,?,?,?,?)",
                   (draft_id, caller, args["order_id"], args["amount_cents"],
                    time.time() + 3600))
    return done({"draft_id": draft_id})

def ask(shown):
    question = f"Refund {shown['amount_cents']} cents on order {shown['order_id']}?"
    return {
        "resultType": "input_required",
        "inputRequests": {"confirm": {"method": "elicitation/create", "params": {
            "mode": "form", "message": question,
            "requestedSchema": {"type": "object",
                                "properties": {"approve": {"type": "boolean"}},
                                "required": ["approve"]}}}},
        "requestState": seal({**shown, "expires": time.time() + 300}),
    }
```

**Step 4: the two-round tool.** The order of the checks is the lesson.

```python
def issue_refund(caller, params):
    draft_id = params["arguments"]["draft_id"]

    # 1. May THIS caller use THIS handle?
    row = db.execute("SELECT order_id, amount_cents, expires FROM drafts "
                     "WHERE draft_id=? AND owner=?", (draft_id, caller)).fetchone()
    if row is None:
        return tool_error("draft not found; call create_refund_draft")
    order_id, amount, draft_expires = row

    # 2. Already written? Repeat the answer, not the effect.
    prior = db.execute("SELECT draft_id FROM refunds WHERE order_id=?",
                       (order_id,)).fetchone()
    if prior:
        if prior[0] == draft_id:
            return done({"status": "issued", "order_id": order_id})
        return tool_error(f"order {order_id} already has a refund")
    if draft_expires < time.time():
        return tool_error("draft expired; call create_refund_draft")

    # 3. No answer yet: ask, and write nothing.
    shown = {"caller": caller, "tool": "issue_refund", "draft_id": draft_id,
             "order_id": order_id, "amount_cents": amount}
    state = params.get("requestState")
    answer = params.get("inputResponses", {}).get("confirm")
    if state is None or answer is None:
        return ask(shown)

    # 4. Check the echoed state before believing any of it.
    claims = unseal(state)
    if claims is None:
        return {"code": -32602, "message": "requestState failed verification"}
    if claims.pop("expires") < time.time():
        return ask(shown)
    if claims != shown:
        return {"code": -32602, "message": "requestState is for a different request"}

    # 5. Commit only on an explicit yes.
    if answer.get("action") != "accept" or answer.get("content", {}).get("approve") is not True:
        return done({"status": "not_issued", "order_id": order_id})
    try:
        with db:
            db.execute("INSERT INTO refunds VALUES (?,?,?)", (order_id, draft_id, amount))
    except sqlite3.IntegrityError:  # another worker inserted first
        return tool_error(f"order {order_id} already has a refund; call again to check")
    return done({"status": "issued", "order_id": order_id})
```

Why each check is there:

1. **Ownership** comes first, so a stranger learns nothing, not even whether the draft exists.
2. **Already written** covers the lost reply after a successful write.
3. **Asking before writing** matters because a client is under no obligation to ever retry. An abandoned question should leave nothing half done. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
4. **The state check** follows the specification's advice to bind state to the caller, a short expiry, and the originating request. Comparing with `shown` also binds approval to the amount the user saw. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
5. **The unique key** enforces one refund even if two workers race. Sealed state alone does not guarantee single use. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)

**Step 5: dispatcher, bounded client loop, and a test run.**

```python
TOOLS = {"create_refund_draft": create_refund_draft, "issue_refund": issue_refund}

def serve(request, caller):  # caller comes from the login, never from arguments
    out = TOOLS[request["params"]["name"]](caller, request["params"])
    kind = "error" if "code" in out else "result"
    return {"jsonrpc": "2.0", "id": request["id"], kind: out}

def send(request_id, caller, name, arguments, **extra):
    return serve({"jsonrpc": "2.0", "id": request_id, "method": "tools/call",
                  "params": {"name": name, "arguments": arguments, **extra}}, caller)

def call_with_input(caller, name, arguments, ask_user, max_rounds=3):
    extra = {}
    for request_id in range(1, max_rounds + 1):  # new id every round
        reply = send(request_id, caller, name, arguments, **extra)
        result = reply.get("result", {})
        if result.get("resultType") != "input_required":
            return reply
        extra = {"inputResponses": {
            key: ask_user(req["params"]["message"])
            for key, req in result.get("inputRequests", {}).items()}}
        if "requestState" in result:
            extra["requestState"] = result["requestState"]  # echo unchanged
    return {"status": "needs_human"}

yes = {"action": "accept", "content": {"approve": True}}
made = send(1, "ana", "create_refund_draft", {"order_id": "A-100", "amount_cents": 2500})
draft = made["result"]["structuredContent"]["draft_id"]
first = send(2, "ana", "issue_refund", {"draft_id": draft})
retry = {"inputResponses": {"confirm": yes},
         "requestState": first["result"]["requestState"]}
print(first["result"]["resultType"])
print(send(3, "ana", "issue_refund", {"draft_id": draft}, **retry)["result"]["structuredContent"])
print(send(4, "ana", "issue_refund", {"draft_id": draft}, **retry)["result"]["structuredContent"])  # reply was "lost"
print(db.execute("SELECT COUNT(*) FROM refunds").fetchone()[0])
```

Output:

```plaintext
input_required
{'status': 'issued', 'order_id': 'A-100'}
{'status': 'issued', 'order_id': 'A-100'}
1
```

The round cap gives the loop a stopping condition. A server may ask again and again, so the client needs its own limit and a needs-human exit.

#### Faded practice: cancel a hotel booking

> [!question] Fill the three blanks  
> `cancel_booking(booking_id)` costs the guest a fee. Round one (`id` 7) returned `input_required`, with one question under the key `"ok_fee"` and `requestState` equal to `"S9.ab12"`. The user accepted.

```plaintext
{"jsonrpc": "2.0", "id": ____(1),
 "method": "tools/call",
 "params": {"name": "cancel_booking",
            ____(2),
            "inputResponses": {"ok_fee": {"action": "accept", "content": {"approve": true}}},
            "requestState": "S9.ab12"}}
```

> Server order: ownership check → already cancelled? → ____(3) → commit.

> [!check]- Answer & Why
>
> 1. **Any id not already in use by this client's pending requests, and different from 7**, such as `8`. The retry is an independent request.
> 2. **`"arguments": {"booking_id": "..."}`** with the original value. The server has no memory of request 7, so the retry must say what it is about.
> 3. **Verify the state:** seal, then expiry, then match against the current caller, booking and fee. If the fee changed since the question, the old yes does not cover the new fee.

#### Misconception 1: "Holding a valid handle proves the caller may use it"

**Failing trace.** Ana's `draft_id` appears in a shared log. Ben's agent calls `issue_refund` with it. A server that looks up only `WHERE draft_id=?` finds a real draft and carries on.

**Repair.** A valid handle proves only that the string matches a stored thing. In the worked server, Ben gets `draft not found`, because the lookup also requires `owner = 'ben'`. Randomness makes handles hard to *guess*, but does nothing once one is *copied*.

#### Misconception 2: "Echoed state is what the server wrote"

**Failing trace.** State is plain base64 JSON. A faulty or hostile client decodes it, changes `2500` to `250000`, and re-encodes it. The client rule says not to, but a rule for honest clients does not restrain a dishonest one.

**Repair.** A server must treat `requestState` as attacker-controlled, protect its integrity when it affects permissions or business logic, and reject state that fails the check. The worked server answers that edit with error `-32602`. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)

**A limit to remember:** the seal covers `requestState`, **not** `inputResponses`. The server cannot prove that a person clicked "approve". It relies on the client to ask honestly.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a server copy that never saw request 2 safely finish request 3? Name what supplies each piece of information.

> [!check]- Answer & Why  
> The request supplies the tool name, the handle, the answer and the sealed state. The login supplies the caller. Shared storage supplies the draft and any earlier refund. The shared key lets any copy verify the seal. Nothing depends on one process's memory, so it does not matter which copy receives the retry. "Safely" also needs the ownership check, the state check and the unique key.

> [!question] 2. Simulate the worked server  
> Ana has received `input_required` for draft D1 (order A-100) and has a second draft D2 (order B-200). No refunds exist yet, and nothing has expired. Predict each reply **independently**, starting from that point.
>
> - (a) Ben sends D1 with Ana's state and a yes.
> - (b) Ana sends D2 with D1's state and a yes.
> - (c) Ana sends D1 with its state and `{"action": "decline"}`.
> - (d) Ana sends D1 with a yes but drops `requestState`.

> [!check]- Answer & Why
>
> - **(a)** Tool error, `draft not found`. Ownership fails before the state is even read.
> - **(b)** Protocol error, `requestState is for a different request`. The seal is genuine and Ana owns D2, but her approval was for D1.
> - **(c)** Complete result, `not_issued`. A refusal is a normal outcome, not an error, and nothing is written.
> - **(d)** `input_required` again. Without state the server has no evidence of what was shown, so it re-asks and writes nothing.

> [!question] 3. Review a new design  
> A deployment server works like this. `deploy(plan_id)` first marks the release "in progress" in the database. It then returns `input_required` with `requestState = base64({"plan_id": "plan_7", "user": "ana", "env": "staging"})`. On retry it decodes the state, takes `user` and `env` from it, and deploys. Find the flaws and fix them.

> [!check]- Answer & Why
>
> 1. **Write before the question.** If no retry arrives, the release is stuck "in progress". Ask first and write afterwards. If something must be reserved first, give it an expiry or a compensating action.
> 2. **Unsealed state.** A client can change `env` to `production`. Add an HMAC, an expiry, and a match against the current request.
> 3. **Identity taken from state.** Take the user from the verified login on *each* request, and check that this user may use `plan_7`.
> 4. **No duplicate protection.** A resent retry can deploy twice. Record the outcome under a stable key with a unique constraint.
>
> The readable ID `plan_7` is weaker than a random one, but with a working ownership check, guessing it grants nothing. Randomizing it would not fix flaws 1 to 4.

---

### Retention Anchors

**Core primitives**

- **Handle:** a server-made ID, passed as an ordinary argument.
- **Ownership check:** verified caller plus handle, each time.
- **Round trip:** `input_required` → user answers → same call, new `id`, plus `inputResponses` and the unchanged `requestState`.

**Causal edges**

- No session → each request must carry or look up all it needs.
- State passes through the client → it can be edited → seal it.
- A seal can be copied → bind it to caller, request and expiry, and enforce single use in storage.
- A retry may never come → write nothing before asking.

**Boundary conditions**

- With no logins, a handle *is* the permission: make it random and short-lived.
- Sealed is not secret, and it says nothing about who produced the answer.
- With several rounds, do not expect earlier answers to be resent. Carry what you still need inside `requestState`.
- If the commit calls an outside payment service, a local unique key is not enough. Use a journal, a stable idempotency key, and reconcile unknown outcomes before retrying.
