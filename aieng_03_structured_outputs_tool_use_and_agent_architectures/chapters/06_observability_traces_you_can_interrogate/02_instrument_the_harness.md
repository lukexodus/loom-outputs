## Instrument the Harness

### Advance Organizer

A support agent refunds an order. The next morning the bank statement shows **two** refunds, but the agent's log shows **one** `issue_refund` call. The log left out the attempt that explains the problem.

**Goal.** Write, without help, an **instrumentation layer** (code whose only job is to record what a program does). It must record rejected, failed, and crashed calls as faithfully as successful ones.

**What you bring:**

- **Detecting No Progress:** an action fingerprint (a hash of the tool name and consistently ordered arguments) lets a loop notice that it is repeating itself.
- **Calls, Results, and Two Error Channels:** a tool call can fail as a JSON-RPC protocol error or as a result marked `isError`.
- **From Print Statements to Spans:** a span has a start, an end, a status, a trace ID, and a parent span ID.

**When to use this.** Use it whenever code calls a model or a tool, whether the caller is a fixed workflow, a model-driven loop, or parallel branches. The record attaches to the **call**, not to the shape of the system.

**Four new ideas:** a wrapper around every call, a required set of attributes, an append-only log, and trace context passed to the tool server.

---

### Entry Prediction

This harness logs each tool call. An outer loop catches any exception and hands it back to the model as an observation.

```python
def run_step(name, raw_args):
    args = json.loads(raw_args)
    check(name, args)              # raises if the arguments are wrong
    result = send(name, args)      # calls the tool; may time out
    log.append({"tool": name, "outcome": "ok"})
    return result
```

| Attempt | What really happens |
| --- | --- |
| 1 | `amount` arrives as text, `"45.00"`, and `check` raises |
| 2 | The model sends the same thing, and `check` raises again |
| 3 | `amount` is fixed, the payment is made, **the reply is lost**, and `send` times out |
| 4 | The loop retries, the payment is made again, and the reply arrives |

> [!question] Predict before opening  
> How many lines are in the log, and how many refunds were paid?

> [!check]- Answer & Why  
> **One log line, two refunds.**
>
> `log.append` sits after every line that can raise. An exception jumps past it, so attempts 1, 2, and 3 leave nothing behind.
>
> The missing attempts are the important ones. Attempts 1 and 2 show a loop that was stuck. Attempt 3 is the first refund.
>
> "Only successful calls need to be recorded" fails for this reason. **A call that did not report success is not the same as a call that did nothing.**

---

### Conceptual Why + Worked Example

#### The core idea: put a wrapper around every call

A **wrapper** is a function that runs another piece of work and does something before and after it. Every model call and every tool call goes through one.

Two placement rules make it faithful:

1. **Open the span before the first thing that can refuse or fail.** If the wrapper surrounds only `send`, a call rejected by `check` never reaches it.
2. **Close the span on every path out.** Python's `finally` block does this. It runs whether the code above it returned or raised an exception.

```mermaid
flowchart TD
    A["Call requested"] --> B["Open span, outcome preset to crashed"]
    B --> C["Append START record"]
    C --> D{"Checks: parse, shape, permission"}
    D -- "refused" --> R["rejected"]
    D -- "passed" --> E["Run the call"]
    E -- "success" --> O["ok"]
    E -- "reports failure" --> F["failed"]
    E -- "no reply in time" --> U["unknown"]
    E -- "any other exception" --> X["stays crashed"]
    R --> Z["finally: append END record"]
    O --> Z
    F --> Z
    U --> Z
    X --> Z
    C -. "process is killed" .-> N["START with no END"]
```

The dotted path matters. If the process is killed or the power fails, even `finally` does not run. That is why a record is written **before** the work starts. It follows the same "write the intent first" habit as a durable action journal.

#### Step 1: an append-only log, one record per line

**Append-only** means you add to the end of the file and never rewrite earlier lines. Each line is one complete JSON object, a layout often called **JSON Lines**. A crash can then damage at most the line being written.

```python
import hashlib, json, os, re, secrets, time

def fingerprint(name, args):
    # sort_keys gives the same text whatever order the keys arrived in
    text = json.dumps([name, args], sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(text.encode()).hexdigest()[:12]

def append(path, record):
    with open(path, "a", encoding="utf-8") as f:   # "a" = add at the end; closes itself
        f.write(json.dumps(record) + "\n")         # one record, one line
        f.flush()                                  # hand it to the operating system
        os.fsync(f.fileno())                       # ask the system to put it on disk
```

*Why force it to disk?* Without the last two lines, a record can still be waiting in memory when the machine dies.

#### Step 2: the required attributes

Every record carries **the same keys**. A value that does not apply, or is not known, is `null` (`None` in Python). Never write `0` for "unknown".

| Attribute | Model call | Tool call |
| --- | --- | --- |
| `model` | which model | `null` |
| `tool` | `null` | which tool |
| `args_fp` | fingerprint of model and message list | fingerprint of tool and arguments |
| `tokens_in`, `tokens_out` | from the reply, if one arrived | `null` |
| `outcome` | one of the values below | one of the values below |

| `outcome` | Meaning | Could the effect have happened? |
| --- | --- | --- |
| `ok` | Ran and reported success | Yes |
| `rejected` | A check refused it before it ran | No |
| `failed` | The other side reported failure | Trust only as far as the tool's contract |
| `unknown` | No answer in time | Maybe |
| `crashed` | An unexpected error occurred | Maybe |
| *(no END record)* | The process died, or the END could not be written | Maybe |

#### Step 3: the wrapper

Some Python you need first:

- `class Rejected(Exception): pass` creates a new named kind of exception.
- `work` is a function passed in as an input, which the wrapper then runs.
- `raise` on its own passes the same exception onward.
- `{**span, "event": "start"}` is a copy of `span` with that key added.

```python
class Rejected(Exception): pass      # we refused it; nothing ran
class ToolFailed(Exception): pass    # the tool reported failure

def traced(path, trace_id, parent_id, kind, attrs, work):
    span = {"trace_id": trace_id, "span_id": secrets.token_hex(8),
            "parent_id": parent_id, "kind": kind,
            "model": None, "tool": None, "args_fp": None,
            "tokens_in": None, "tokens_out": None,
            "outcome": "crashed", "error": None}      # pessimistic default
    span.update(attrs)
    append(path, {**span, "event": "start", "time": time.time(), "outcome": None})
    try:
        result = work(span)
        span["outcome"] = "ok"                        # earned, never assumed
        return result
    except Rejected as e:
        span["outcome"], span["error"] = "rejected", str(e)
        raise
    except ToolFailed as e:
        span["outcome"], span["error"] = "failed", str(e)
        raise
    except TimeoutError as e:
        span["outcome"], span["error"] = "unknown", str(e)
        raise
    except BaseException as e:                        # everything else, even Ctrl+C
        span["error"] = type(e).__name__
        raise
    finally:
        append(path, {**span, "event": "end", "time": time.time()})
```

The reasons behind it:

- **Preset `crashed`.** A path you forgot about then reads as trouble, not as success.
- **Always `raise` again.** The wrapper observes. It does not decide how to recover.
- **START is outside `try`.** If the log cannot be written, the call never happens. This fails closed.
- **The `except` branches.** This is the branching and error handling from your early Python work, with each branch naming one outcome.

#### Step 4: wrap both kinds of call

`send_model` and `send` stand for your own functions that reach the model and the tool server. The reply field names for the model are simplified, and real providers differ.

```python
def call_model(path, trace_id, parent_id, model, messages, send_model):
    attrs = {"model": model, "args_fp": fingerprint(model, messages)}
    def work(span):
        reply = send_model(model, messages)
        span["tokens_in"] = reply["tokens_in"]        # record BEFORE judging the reply
        span["tokens_out"] = reply["tokens_out"]
        if reply["stop_reason"] == "max_tokens":
            raise Rejected("truncated reply")
        return reply["text"]
    return traced(path, trace_id, parent_id, "model", attrs, work)

def call_tool(path, trace_id, parent_id, name, raw_args, checks, send):
    attrs = {"tool": name, "args_fp": fingerprint(name, raw_args)}   # works on broken text
    def work(span):
        try:
            args = json.loads(raw_args)
        except json.JSONDecodeError:
            raise Rejected("not valid JSON")
        span["args_fp"] = fingerprint(name, args)     # improve it once parsed
        if name not in checks:                        # checks: tool name -> check function
            raise Rejected("tool not allowed")
        problem = checks[name](args)                  # returns None or a message
        if problem:
            raise Rejected(problem)
        traceparent = f"00-{span['trace_id']}-{span['span_id']}-01"   # Step 5
        reply = send({"name": name, "arguments": args,
                      "_meta": {"traceparent": traceparent}})
        if "error" in reply:                          # protocol error channel
            raise ToolFailed("protocol error: " + reply["error"]["message"])
        result = reply["result"]
        if result.get("isError"):                     # tool execution error channel
            message = result["content"][0]["text"]
            if message.startswith("UNKNOWN"):         # our own convention, not MCP's
                raise TimeoutError(message)
            raise ToolFailed(message)
        return result
    return traced(path, trace_id, parent_id, "tool", attrs, work)
```

Rejected and truncated model replies still cost tokens. Recording the counts first keeps that spending visible.

#### Step 5: pass trace context to the tool server

The tool server is a separate program, so it cannot see your variables. **Trace context** is the small label you send with the request so that its spans join your trace. It holds the trace ID and the ID of the calling span.

MCP reserves the `_meta` key `traceparent` for this, using the W3C Trace Context format, a web standard: version, 32-character trace ID, 16-character parent span ID, and a flag, joined by hyphens. A real MCP request also carries the protocol version and client capabilities in `_meta`, omitted here. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/basic)[modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

```mermaid
sequenceDiagram
    participant H as Harness
    participant HL as harness.jsonl
    participant S as Tool server
    participant SL as server.jsonl
    H->>HL: START span H (trace T)
    H->>S: tools/call, traceparent carries T and H
    S->>SL: START span S (trace T, parent H)
    S->>S: permission check, then refund
    S->>SL: END span S: ok
    S--xH: reply is lost
    H->>HL: END span H: unknown
```

The server applies the same wrapper to its own log:

```python
# [0-9a-f]{32} means: exactly 32 characters, each a digit or a letter a to f
PATTERN = r"00-([0-9a-f]{32})-([0-9a-f]{16})-[0-9a-f]{2}"

def read_context(meta):
    match = re.fullmatch(PATTERN, str(meta.get("traceparent", "")))
    if match and match[1] != "0" * 32 and match[2] != "0" * 16:   # all zeros is invalid
        return match[1], match[2]
    return secrets.token_hex(16), None               # bad or missing: start a new trace

def error_reply(text):
    return {"result": {"isError": True,
                       "content": [{"type": "text", "text": text}]}}

def handle_tools_call(path, params, tier_of, granted, run):
    trace_id, parent_id = read_context(params.get("_meta", {}))
    name, args = params["name"], params.get("arguments", {})
    attrs = {"tool": name, "args_fp": fingerprint(name, args)}
    def work(span):
        if name not in tier_of or tier_of[name] not in granted:   # deny by default
            raise Rejected("permission denied")                  # INSIDE the span
        result = run(name, args)
        if result.get("isError"):
            raise ToolFailed(result["content"][0]["text"])
        return result
    try:
        return {"result": traced(path, trace_id, parent_id, "server", attrs, work)}
    except (Rejected, ToolFailed) as e:
        return error_reply(str(e))
    except TimeoutError:
        return error_reply("UNKNOWN: read the order before retrying")
```

The incoming label is **untrusted input**. It names a trace and grants no permission. Permission is still checked against `granted`.

A permission refusal is `rejected` in the server log and `failed` in the harness log. Both are accurate from where each program stands.

#### Step 6: run the incident again and read the log

This script replays the four attempts. The retry after a timeout is **deliberately wrong**, so that we can see whether the trace exposes it.

```python
refunds, sends = [], []

def run(name, args):                      # stands in for the payment API
    refunds.append(args["amount"])
    return {"content": [{"type": "text", "text": "refunded"}]}

def send(params):
    reply = handle_tools_call("server.jsonl", params,
                              {"issue_refund": "write"}, ["write"], run)
    sends.append(1)
    if len(sends) == 1:
        raise TimeoutError("no reply in time")    # lost AFTER the write
    return reply

def check_refund(args):
    if not isinstance(args.get("amount"), (int, float)):   # is it a number?
        return "amount must be a number"

trace_id = secrets.token_hex(16)
bad  = '{"order_id": "A17", "amount": "45.00"}'
good = '{"order_id": "A17", "amount": 45}'
for raw in [bad, bad, good, good]:        # scripted stand-in for the model's output
    try:
        call_tool("harness.jsonl", trace_id, None, "issue_refund",
                  raw, {"issue_refund": check_refund}, send)
    except (Rejected, ToolFailed, TimeoutError) as error:
        print("observation:", error)
```

The reader joins the START and END lines that share a span ID:

```python
def report(path):
    spans = {}
    with open(path, encoding="utf-8") as f:
        for line in f:
            try:
                record = json.loads(line)
            except json.JSONDecodeError:
                print("unreadable line skipped")   # a half-written line
                continue                           # go on to the next line
            # make an entry for this span if new, then merge the record into it
            spans.setdefault(record["span_id"], {}).update(record)
    for s in spans.values():
        print(s["kind"], s["tool"] or s["model"], s["args_fp"],
              s["outcome"] or "NO END RECORD", s["error"] or "")
```

Calling `report` on each file prints:

```text
harness.jsonl
tool issue_refund 5609fee6f59c rejected amount must be a number
tool issue_refund 5609fee6f59c rejected amount must be a number
tool issue_refund 341dfadadd1e unknown no reply in time
tool issue_refund 341dfadadd1e ok

server.jsonl
server issue_refund 341dfadadd1e ok
server issue_refund 341dfadadd1e ok
```

You can now read the whole story:

- **Lines 1 and 2:** same fingerprint, both rejected. Your no-progress detector has something to count.
- **Line 3:** `unknown`. A write may have happened.
- **Line 4:** the same fingerprint again. This is a retried write.
- **Server log:** two `ok` spans. The first one's `parent_id` points to the `unknown` span, so the lost call **did** pay. `refunds` holds `[45, 45]`.

The log did not prevent the duplicate. Prevention needs an idempotency key, or reading the order before retrying. The log made the duplicate **findable**, using evidence from outside the model's own account of events.

---

### Faded Example

A new tool updates an order's status in your database. `db_update` returns the number of rows changed. It raises **no error** when no row matches. Fill in (A) to (D), then answer (E).

```python
def update_status(path, trace_id, parent_id, args, granted, db_update):
    attrs = {"tool": "update_status", "args_fp": ________}        # (A)
    def work(span):
        if ________:                                              # (B) deny by default
            raise Rejected("permission denied")
        rows = db_update(args["order_id"], args["status"])
        if ________:                                              # (C)
            ________                                              # (D)
        return {"rows": rows}
    return traced(path, trace_id, parent_id, "tool", attrs, work)
```

> [!question] Your turn  
> Fill (A) to (D). **(E):** `args` has no `"status"` key. What appears in the log?

> [!check]- Answer & Why
>
> - **(A)** `fingerprint("update_status", args)`. It is set before `work` runs, so even a refused call can be matched to its repeats.
> - **(B)** `"write" not in granted`. The check is **inside** `work`, so a refusal gets a span.
> - **(C)** `rows == 0`
> - **(D)** `raise ToolFailed("no row matched")`. Without this, a silent failure is recorded as `ok`.
> - **(E)** A START record, then an END record with outcome `crashed` and error `KeyError`. No branch names `KeyError`, so the preset outcome survives and `BaseException` adds the error's name. The exception still travels up to the caller.

---

### Boundary Conditions & Failure Modes

| Where it breaks | What you see | What to do |
| --- | --- | --- |
| One span wraps a whole retry loop | A single `ok` hides the earlier timeout | **One span per attempt.** Retry outside the wrapper. |
| A "quick" direct call skips the wrapper, such as a history summary or a verification query | An effect or token cost with no record | Allow `send` and `send_model` only through the wrappers. |
| The END record cannot be written (full disk) | The span looks like a process death, and the logging error reaches the caller | Treat "no END" as **maybe happened**. |
| A crash leaves half a line | The reader skips it, but the next append glues onto it and is lost too | Start a new file for each run. |
| Several programs write one file | Lines can get mixed together | Give each process its own file and join by `trace_id`. |
| A tool server on standard input and output prints its log | Log text corrupts the JSON-RPC message stream | Write the log to a file, never to standard output. |
| Arguments are well-formed but wrong | The outcome is `ok` | A trace shows what ran, not whether it was right. Keep your business-rule checks. |

These records hold a fingerprint of the arguments, which shows **sameness** but not content. The next unit takes up what else belongs on each line.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above before you start.

> [!question] Problem 1: write it  
> A tool `send_email` needs the `write` permission. Its API function `api(to, body)` returns `{"sent": True}`, or `{"sent": False, "reason": "..."}`, or raises `TimeoutError`.
>
> Write `traced` from memory, then the `send_email` wrapper. State what the log holds when: (a) permission is missing, (b) the API refuses, (c) it times out, (d) the process is killed during the call.

> [!check]- Answer & Why  
> Your `traced` must have all of these: a preset `crashed` outcome, a START record before the work, `ok` set only after a normal return, a re-raise in every `except`, and an END record in `finally`.
>
> 
>
```python
def send_email(path, trace_id, parent_id, args, granted, api):
    attrs = {"tool": "send_email", "args_fp": fingerprint("send_email", args)}
    def work(span):
        if "write" not in granted:
            raise Rejected("permission denied")
        answer = api(args["to"], args["body"])
        if not answer["sent"]:
            raise ToolFailed(answer["reason"])
        return answer
    return traced(path, trace_id, parent_id, "tool", attrs, work)
```
>
| Case | Records | Why |
| --- | --- | --- |
| (a) | START, END `rejected` | The check is inside the span |
| (b) | START, END `failed` | A returned `False` must be turned into a failure |
| (c) | START, END `unknown` | The email may have gone out |
| (d) | START only | `finally` cannot run in a killed process |

> [!question] Problem 2: transfer  
> A fixed nightly workflow, with no model-driven loop, leaves this log. Lines are shortened.
>
> 
>
```text
start a1 model
end   a1 model  ok       tokens_in=900 tokens_out=60
start b2 tool charge_card fp=7f3a
end   b2 tool charge_card fp=7f3a  unknown  timeout
start c3 model
end   c3 model  rejected  truncated reply  tokens_in=950 tokens_out=200
start d4 tool charge_card fp=7f3a
(file ends)
```
>
> What do you know about each charge attempt? What should happen before another one? What would a success-only log have shown?

> [!check]- Answer & Why
>
> - **`b2`:** the card may or may not have been charged. A timeout does not mean failure.
> - **`d4`:** an identical request began and has no END. The likeliest reading is that the process died during the call, though a failed END write looks the same. The charge may or may not have happened.
> - **Before retrying:** read the payment provider's records to reconcile. There may be zero, one, or two charges. If you cannot tell, fail closed and escalate to a person.
> - **Success-only log:** just `a1`. It would show **no charge attempt at all**, and it would hide the tokens spent on `c3`.
>
> The workflow being fixed in code changed nothing here. Any topology that makes calls needs the same records.

---

### Retention Anchors

**Decision triggers**

- Writing any call to a model or tool: send it through the wrapper.
- Adding a new check: place it **inside** the span.
- Retrying: open a new span for each attempt.
- Calling another process: send `traceparent`.

**Invariants**

1. START is written before the work, and END is written in `finally`.
2. The outcome begins as `crashed`, and `ok` must be earned.
3. Every record has the same keys, and unknown is `null`, not `0`.
4. The log is only added to, one record per line.

**Error traps**

- "It didn't succeed, so nothing happened." A lost reply can follow a real write.
- "The wrapper around `send` is enough." Rejected calls never get there.
- "The tool returned without raising, so it worked." Check for `False`, zero rows, and `isError`.
- "The model can tell me what went wrong." Read the records instead.
