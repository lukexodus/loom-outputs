## Why a Tool Protocol: Host, Client, Server

### Advance Organizer

In the bare tool loop (ch01.it01), the model proposes and your code acts. So far, "your code" has been one program that holds the conversation, calls the model, and also holds the database password. Here is one way that goes wrong.

**Failing trace: the password in the observation**

| Step | What happens |
| --- | --- |
| 1 | The model proposes `lookup_order(1042)`. |
| 2 | Your function fails: `cannot connect to postgres://app:S3cret@db.internal/orders` |
| 3 | The harness appends the error text as the observation, so the model can react to it. |
| 4 | The password is now in the message list. It goes to the model provider on each later call, lands in your execution trace, and could be repeated to a user. |

A **credential** is a password or key that proves a program is allowed to use a system. This trace leaked one through an ordinary error path.

There is a second, practical problem. If 3 applications each need 4 backend systems, hand-wiring them means $3 \times 4 = 12$ custom connections. With one shared set of message rules, you build 3 connectors and 4 tool programs, for $3 + 4 = 7$ pieces.

A **protocol** is that shared set of rules: what messages look like and who sends them. This unit uses the **Model Context Protocol (MCP)**, an open protocol for connecting AI applications to tools. You will follow one tool call from the model to a database and back.

> [!question] Entry Prediction  
> A support assistant needs to look up order 1042. A separate "tool server" program runs the database query.
>
> 1. Which part sends the request to the tool server: the model, or a program around it?
> 2. Which part needs the database password?
> 3. After the server replies, who decides what happens next?

> [!check]- Answer & Why
>
> 1. **A program around the model.** The model only writes text. Code has to read that text and send a message.
> 2. **Only the tool server.** It is the one connecting to the database. Nothing else needs the password.
> 3. **The program running the loop.** The tool server answers the request and then waits.

---

### Intuition to Formalism (Concreteness Fading)

#### Three roles, one model behind them

A **process** is a running program with its own private memory. One process cannot read another's variables just by naming them. To share something, a process has to send it. The line between the two is the **process boundary**.

| Part | What it is, concretely | Talks to the model? | Holds the database password? |
| --- | --- | --- | --- |
| **Host** | Your application: the loop, the message list, the checks, the budgets | **Yes** | No |
| **Client** | A connector inside the host that sends messages to one server | No | No |
| **Server** | A separate program that runs the action | No | **Yes** |
| *(Model)* | *Not a protocol role. It reads the message list and writes text.* |  | No |

In MCP, one host can create several clients, and each client communicates with exactly one server. The full conversation history stays with the host. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

The host also has its own credential: the key for calling the model. "The server holds the credentials" means the credentials for the **systems behind the tools**.

#### The picture

```mermaid
sequenceDiagram
    participant M as Model
    box Host process
    participant H as Host loop
    participant C as Client
    end
    box Server process with DB password
    participant S as Tool server
    end
    participant D as Database
    H->>M: message list
    M-->>H: text proposing lookup_order 1042
    H->>C: checked name and arguments
    C->>S: request, id 7
    S->>D: query using password
    D-->>S: order row
    S-->>C: result, id 7
    C-->>H: matched result
    H->>M: message list plus observation
```

No arrow joins the model to the server. No arrow carries the password out of the server process.

#### How the two processes talk

Every program has text channels called **standard input** (`stdin`, what it reads) and **standard output** (`stdout`, what it writes). In MCP's local setup, called **stdio**, the client starts the server as a subprocess (a program launched by another program). The server reads messages from `stdin` and writes messages to `stdout`, one per line. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)

The messages follow **JSON-RPC**, a small standard for asking another program to do something using JSON. ("RPC" means *remote procedure call*.) You need three message kinds:

| Kind | Direction | Key fields | Meaning |
| --- | --- | --- | --- |
| **Request** | client → server | `id`, `method`, `params` | "Please do this." |
| **Result** | server → client | same `id`, `result` | "Here is the answer." |
| **Error** | server → client | `id`, `error` with `code` and `message` | "I could not carry out your request." |

A reply carries `result` **or** `error`, never both.

#### Worked example: one call, end to end

The messages below are **trimmed for teaching**. Real MCP messages (revision 2026-07-28) carry extra bookkeeping fields that are left out here.

**Hop 1. The model writes a proposal.** It uses whatever tool-call format the host's model interface defines:

```json
{"tool": "lookup_order", "arguments": {"order_id": 1042}}
```

*Why:* this is only text. Nothing has run.

**Hop 2. The host parses, validates, and decides.** It checks the shape, applies its rules and budgets, and picks the client connected to the order server.

*Why:* this is the trust boundary between model text and code.

**Hop 3. The client writes one request line** into the server's `stdin`:

```json
{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"lookup_order","arguments":{"order_id":1042}}}
```

*Why:* your code builds this wrapper. The model chose the tool name and arguments. It did not choose `id` or `method`. Here `tools/call` is MCP's method name for "run a tool."

**Hop 4. The server queries the database** with its own password.

*Why:* the password was never in the request, because the server already has it.

**Hop 5. The server writes one result line** to `stdout`:

```json
{"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"Order 1042: shipped 2026-12-22"}]}}
```

*Why:* this line is what crosses back. The server chooses what goes into it.

**Hop 6. The client matches `id` 7** to the waiting request and hands the result to the host.

**Hop 7. The host appends an observation** to the message list and decides whether to call the model again.

**And an error reply?** Suppose a typo in the client code sends `"method":"tool/call"` with `id` 8. The server replies:

```json
{"jsonrpc":"2.0","id":8,"error":{"code":-32601,"message":"Method not found"}}
```

The model did not cause this, so asking the model to try again fixes nothing. Fix the client.

#### The transport in code

This shows only the message channel. `load_secret` and `answer` are placeholders you would write.

```python
# order_server.py  (the server process)
import json, sys

DB_PASSWORD = load_secret()          # loaded by the server itself

for line in sys.stdin:               # one message per line
    try:
        request = json.loads(line)
    except json.JSONDecodeError:
        reply = {"jsonrpc": "2.0", "id": None,
                 "error": {"code": -32700, "message": "Parse error"}}
    else:                            # runs only if parsing worked
        reply = answer(request)      # does the work, returns a dictionary
    sys.stdout.write(json.dumps(reply) + "\n")
    sys.stdout.flush()               # send now instead of buffering
```

```python
# inside the host: the client's side
import json, subprocess

server = subprocess.Popen(["python", "order_server.py"],
                          stdin=subprocess.PIPE, stdout=subprocess.PIPE,
                          text=True)

def send(request):
    server.stdin.write(json.dumps(request) + "\n")
    server.stdin.flush()
    reply = json.loads(server.stdout.readline())   # no timeout yet
    if reply["id"] != request["id"]:
        raise RuntimeError("reply does not match request")
    return reply
```

This sketch can wait forever on `readline`. A real client needs the per-call timeout you already know.

#### The abstract rule

Strip away orders and databases, and four statements remain:

1. The model exchanges text **only with the host**.
2. The client sends requests; the server answers them.
3. Backend credentials live in the **server process**.
4. Each request gets a reply with a matching `id`, or its outcome is **unknown**.

Let $k$ be a secret held by the server and $M$ the message list. In this design, $k$ stays out of $M$ **only if** no reply contains $k$ **and** nothing else in the host can read where $k$ is stored.

---

### First-Principles Mechanism & Misconceptions

#### Why the boundary helps

In a single script, the model does not automatically see your variables either. It sees only the message list. The risk is that host code holds the secret, so any host bug that dumps a configuration, an error, or a log can carry it into that list.

A separate server changes what the host **has**. The host cannot leak a value it never received. The reply line becomes the one narrow route you need to inspect.

The boundary alone does not repair the opening trace. A server that copies the raw database error into its reply leaks the same password. The server must write its own error message, such as "Order database unavailable; retry later."

#### Misconception 1: "The protocol is an agent framework that runs the loop"

An **agent framework** is a library that runs the model loop for you.

> [!question] Predict  
> You connect a tool server. The model calls `lookup_order`, and the server replies "not found." Does the server prompt the model to try another order number?

> [!check]- Answer & Why  
> **No.** The server writes its reply and goes back to reading `stdin`. It has no message list and, in this design, no connection to the model. In the current MCP revision, the server does not write requests of its own to the client over this channel. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)

**Refute:** the protocol standardizes messages between client and server. It does not choose the next step.

**Repair:** the host still owns the loop, the step budget, repeated-action detection, terminal states, and the trace. Connecting a server adds none of these.

This also means the protocol does not force a model-driven loop. A code-defined workflow can send the same requests. If the steps are known in advance, keep them in code. Using a tool protocol is no reason to switch to an open-ended loop. Likewise, three tool servers do not mean three agents: one host with one state machine can use all three.

#### Misconception 2: "The model talks to the tool server directly"

> [!question] Predict  
> The model's reply contains a perfectly formed JSON-RPC request line. Your host has no code that forwards it. What does the server receive?

> [!check]- Answer & Why  
> **Nothing.** Model output is text returned to the host. It reaches `stdin` of the server only if code writes it there.

**Refute:** model text has no channel to the server.

**Repair:** every call passes through host code, so that is where you can parse, validate, refuse, count, and record it. Some model providers run the host or client part on their own machines, which can look like direct contact. The role still exists; someone else's code is playing it.

#### Boundary conditions

**A stray `print` breaks the channel.** A server must not write anything to `stdout` that is not a valid protocol message. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)

| Trace step | Event |
| --- | --- |
| 1 | Server runs `print("connected to database")`. |
| 2 | Client reads that line as the reply. |
| 3 | `json.loads` fails, a parse failure in the **client**. |

The symptom is in the client, but the first divergence is the server's `print`. Send logs to `stderr`, a second output channel reserved for this, and keep secrets out of logs there too. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)

**A process boundary is not a locked vault.** With stdio, both processes often run on one machine under one user account. If the host also offers a file-reading tool that can open the server's secret file, the model can ask for it. Also, if you type the password into the host's settings and have the host pass it to the server at launch, the host holds it too.

**Secret is not the same as permitted.** The model never needs to see the password to request an action that uses it. The missing permission check from ch01.it06 is still missing until you write it.

**No reply is not a failure report.** If the server crashes after a write, the client gets silence. Treat the outcome as unknown and read before writing again. The JSON-RPC `id` only matches replies to requests. It is **not** an idempotency key.

#### Faded example: you finish the trace

The model proposes `add_order_note(1042, "Customer called")`. The server inserts the note, then crashes before replying.

> [!question] Fill the blanks
>
> 1. The proposal goes from the model to the ______.
> 2. The request is written by the ______ into the server's ______.
> 3. The database password is in the ______ process.
> 4. The outcome, from the host's view, is ______.
> 5. Before any retry, the host should ______.

> [!check]- Answer & Why
>
> 1. **Host.** It is the only part that exchanges text with the model.
> 2. **Client; `stdin`.**
> 3. **Server.** It performs the insert.
> 4. **Unknown.** No reply arrived, yet the write happened.
> 5. **Reconcile by reading** whether the note exists. A blind retry could add it twice. An idempotency key derived from the intent would let the server recognize a repeat, even if the new request has a new JSON-RPC `id`.

---

### Contrasting Cases

| Design | Host, client, server? | Where the backend secret sits | Who picks the next step | Verdict |
| --- | --- | --- | --- | --- |
| **A.** One script calls `lookup_order()` directly | No | Same process as the loop | Your loop or workflow | Valid. Often enough for one small application. |
| **B.** Model-driven loop with a stdio order server | Yes | Server | Model proposes, host decides | Protocol example. |
| **C.** Code-defined workflow with the same server | Yes | Server | Code | Also a protocol example. |
| **D.** Imported module named `tool_server.py` | **No** | Same process as the loop | Your code | **Non-example.** A filename creates no process boundary. |
| **E.** Password in the system prompt, passed as a tool argument | Broken design | **In the message list** | Varies | **Non-example.** The model has the secret, wherever the server runs. |

A protocol has costs: an extra process, message conversion, crashes to handle, and a channel that noise can corrupt. It earns them when several applications share tools or when the host should not hold backend credentials. Otherwise, Design A is simpler.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, trace a tool call from the model's text to the observation. Name the three JSON-RPC message kinds, then state which side talks to the model and which holds the backend credential.

> [!check]- Answer & Why  
> Model text → host parses and validates → client writes a **request** to server `stdin` → server acts using its credential → server writes a **result** or **error** to `stdout` → client matches the `id` → host appends an observation.
>
> The **host** talks to the model. The **server** holds the backend credential. These are separate so that the part feeding the model never needs the secret.

> [!question] 2. Discrimination  
> A teammate says: "We moved the payment key into a tool server, so the agent can no longer make a wrong payment." What is right and what is wrong?

> [!check]- Answer & Why  
> **Right:** the host and model no longer need to hold the key, provided the server never writes it into a reply and nothing else in the host can read it.
>
> **Wrong:** the model can still propose a payment that the host forwards and the server runs with that key. Secrecy controls who **knows** the key. It does not control which actions are **allowed** or correct.

> [!question] 3. Novel transfer  
> A warehouse process must read stock levels from a database, then place an order through a supplier's web service if stock is low. The threshold is fixed. A language model writes only the note attached to the order. Sketch the design: topology, roles, credential locations, and what happens if the order request gets no reply.

> [!check]- Answer & Why
>
> - **Topology:** a code-defined workflow. Read, compare, draft note, validate, order. The fixed rule leaves nothing for an open-ended loop to decide.
> - **Host:** runs the workflow and is the only part that calls the model.
> - **Servers:** a stock server holding the database password and a supplier server holding the supplier key, each with its own client in the host. One combined server is also defensible; two keep the credentials in separate processes.
> - **No reply:** the outcome is unknown. Check with the supplier whether the order exists before sending again. Carry an idempotency key derived from this restock intent, if the supplier or your server stores and honors it.
>
> A common mistake is letting the model compare stock with the threshold. That adds a chance of error to a step that code does exactly.

> [!question] 4. Spiral link  
> In the bare tool loop, "your code acts." Which parts of that code now live in the host, and which in the server? Where would the unpermissioned call from ch01.it06 slip through if you only moved the function into a server?

> [!check]- Answer & Why  
> **Host:** message list, model call, parsing, validation, the loop and its limits, and appending observations. **Server:** the code that touches the backend system.
>
> The unpermissioned call passes straight through: the host forwards it and the server runs it, because moving a function adds no check. A process boundary gives you a **place** to separate responsibilities. It does not write the permission rule.

---

### Retention Anchors

**Primitives**

- **Host:** owns the model conversation and the loop.
- **Client:** the host's connector to one server.
- **Server:** a separate process that acts and holds backend credentials.
- **Messages:** request, then result or error, matched by `id`, one per line over `stdin` and `stdout`.

**Causal edges**

- Model writes text → **host** decides → client sends → server acts.
- Server never writes the secret into a reply, and nothing else can read it → the secret stays out of the message list.
- Extra text on `stdout` → parse failure in the client.
- No reply after a write → unknown outcome → read before retrying.

**Refuted**

- ~~The protocol runs the agent loop.~~ The host runs it.
- ~~The model talks to the server.~~ Host code carries each call.
- ~~A hidden credential means a safe action.~~ Permission is a separate check.
