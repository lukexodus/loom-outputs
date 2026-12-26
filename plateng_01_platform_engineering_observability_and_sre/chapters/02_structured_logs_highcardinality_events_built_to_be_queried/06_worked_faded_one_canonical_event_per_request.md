## Worked → Faded: One Canonical Event per Request

**Refresher, ch02.it02:** a request ID is one identifier that every service copies forward in its request headers, so lines about the same request can be joined.

**Refresher, ch02.it05:** a level says how serious an event is; you keep every error, may keep only a sample of successes, and never record sensitive fields.

### Advance Organizer

**Goal:** wrap a request handler so that each request produces exactly one complete event, whether it succeeds, fails or times out.

**When it applies:** any unit of work with a clear beginning and end, such as a web request or one queue message.

**Language:** the examples use Python 3, chosen for readability. The pattern carries to any language with an equivalent of `try`/`finally`.

| Term | Plain meaning |
| --- | --- |
| Handler | The function that does the work for one request |
| Wrapper | A function that runs another function and does things before and after it |
| Emit | Write the event out |
| Exception | An object Python *raises* when something goes wrong; normal execution stops and jumps out |
| `try` / `except` | Run some code; if it raises a matching exception, run this instead |
| `finally` | A block that runs after `try` whether the code returned or raised |
| Downstream service | A service that your service calls |

> [!question] Entry Prediction
>
> 
>
```python
def handle_checkout(request):
    log({"msg": "checkout started", "request_id": request["id"]})
    total = price_cart(request)
    charge_card(total)        # raises TimeoutError if payment is silent
    log({"msg": "checkout done", "request_id": request["id"]})
    return {"status": 200}
```
>
> The payment service slows down. Of 100 requests, 20 time out. Which lines appear? From those lines, can you say why the 20 failed and how long they waited?

> [!check]- Answer & Why  
> You get 100 "started" lines and 80 "done" lines. The exception jumps out of the function at `charge_card`, so the second `log` never runs for the 20 failures.
>
> You cannot say why they failed or how long they waited. A missing "done" line could mean a timeout, a bug, a crash, or a request that is still running. **The start line was written before any of the facts you need existed.**

### Conceptual Why + Worked Example

#### Why the event is written at the end

| Fact | Known on arrival? | Known at the end? |
| --- | --- | --- |
| Request ID, route, user, build | Yes | Yes |
| How long it took | No | Yes |
| Whether it worked | No | Yes |
| Which error occurred | No | Yes |
| Whether sampling may drop it | No | Yes |

A **canonical request event** is the one official record a service writes for one request. It is a wide event: identifiers, context and result all sit in the same record.

The rule is **one per request, per service**. If a request passes through three services, you get three canonical events that share one request ID.

#### Why "exactly one" matters

Suppose 1,000 requests arrive, 990 succeed and 10 fail. The true success ratio is $990/1000 = 99.0\%$.

| Instrumentation bug | Events counted | Success ratio shown |
| --- | --- | --- |
| Failures emit nothing | 990 | $990/990 = 100\%$ |
| Failures emit twice | 1,010 | $990/1010 \approx 98.0\%$ |
| Exactly one each | 1,000 | $990/1000 = 99.0\%$ |

Against a 99.5% target, the first bug reports a pass when the service is actually failing the target.

#### The two result fields

- **Duration** (`duration_ms`) is the elapsed time. Measure it with `time.perf_counter()`, a clock meant for timing intervals that does not jump when the computer's date and time are corrected. Keep a separate normal timestamp to place the event on a timeline.
- **Outcome** (`outcome`) is one of a small, fixed set of words: `success`, `client_error` (the caller sent something that cannot be served), `error`, `timeout` or `unknown`.

#### Capturing failures: the shape

Each path only **fills in fields**. A single `finally` block **emits**.

```mermaid
flowchart TD
    A["Request arrives"] --> B["Create event with outcome = unknown, start clock"]
    B --> C["try: run handler"]
    C -->|returns a response| D["Set outcome from status"]
    C -->|raises TimeoutError| E["outcome = timeout, record error"]
    C -->|raises another Exception| F["outcome = error, record error"]
    C -->|stopped by something not caught| G["outcome stays unknown"]
    D --> H["finally: set duration, emit one event"]
    E --> H
    F --> H
    G --> H
```

#### Complete worked example

Save as `checkout.py` and run `python3 checkout.py`.

```python
import json
import time
from datetime import datetime, timezone

BUILD = "2026.12.3"

def emit(event):
    # default=str turns an unusual value into text instead of crashing
    print(json.dumps(event, default=str), flush=True)

def outcome_for(status):
    if status >= 500:
        return "error"
    if status >= 400:
        return "client_error"
    return "success"

def level_for(outcome):
    if outcome == "success":
        return "info"
    if outcome == "client_error":
        return "warn"
    return "error"

def record_error(event, exc):
    event["error_type"] = type(exc).__name__
    event["error_message"] = str(exc)[:200]

def with_canonical_event(handler, request):
    event = {                                            # step 1
        "event": "request",
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "service": "checkout",
        "build": BUILD,
        "route": request["route"],
        "request_id": request["id"],
        "user_id": request["user_id"],
        "outcome": "unknown",                            # step 2
        "status": None,
        "error_type": None,
        "error_message": None,
    }
    start = time.perf_counter()                          # step 3
    try:
        response = handler(request, event)               # step 4
        event["status"] = response["status"]
        event["outcome"] = outcome_for(response["status"])
        return response
    except TimeoutError as exc:                          # step 5
        event["outcome"] = "timeout"
        event["status"] = 504
        record_error(event, exc)
        return {"status": 504}
    except Exception as exc:                             # step 6
        event["outcome"] = "error"
        event["status"] = 500
        record_error(event, exc)
        return {"status": 500}
    finally:                                             # step 7
        elapsed = time.perf_counter() - start
        event["duration_ms"] = round(elapsed * 1000, 1)
        event["level"] = level_for(event["outcome"])
        emit(event)

def charge_card(total, request_id):
    # Stand-in for a network call. A real one forwards request_id in a header.
    if total == 666:
        time.sleep(2.0)
        raise TimeoutError("payment gave no answer in 2s")
    if total == 13:
        raise ValueError("payment reply was unreadable")
    time.sleep(0.05)

def handle_checkout(request, event):
    event["cart_items"] = len(request["cart"])
    total = sum(request["cart"])
    if total <= 0:
        return {"status": 400}
    event["step"] = "charge_card"
    call_start = time.perf_counter()
    try:
        charge_card(total, request["id"])
    finally:                                             # step 8
        elapsed = time.perf_counter() - call_start
        event["payment_ms"] = round(elapsed * 1000, 1)
    event["step"] = "done"
    return {"status": 200}

cases = {"r-1": [1200, 350], "r-2": [666], "r-3": [13], "r-4": []}
for request_id, cart in cases.items():
    request = {"id": request_id, "user_id": "u-42",
               "route": "POST /checkout", "cart": cart}
    with_canonical_event(handle_checkout, request)
```

#### Why each step is there

| Step | What it does | What breaks without it |
| --- | --- | --- |
| 1 | Creates a fresh dictionary (key-value map) for this request | Fields leak between requests |
| 2 | Assumes nothing: `unknown`, not `success` | An uncaught interruption is reported as a success |
| 3 | Starts the clock before the work | Duration misses part of the work |
| 4 | Passes `event` to the handler so it can add context | Business details end up in separate lines |
| 5 | Names timeouts, before the broader `except` | Timeouts blend into general errors |
| 6 | Records other failures and returns the status actually sent | No reason for the failure is kept |
| 7 | The only `emit` | Some paths emit zero or two events |
| 8 | Times the downstream call even when it raises | The slowest calls have no `payment_ms` |

The wrapper here is the outermost layer, so it turns exceptions into responses. If a framework does that for you, re-raise with `raise` and make sure the recorded status matches what the framework sends.

Exception messages can carry user data. Cutting them to 200 characters limits size but **does not remove** sensitive content.

#### What you should see

Four requests give four lines. These are trimmed to the interesting fields, and timings will vary slightly.

```json
{"request_id":"r-1","outcome":"success","status":200,"payment_ms":50.2,"duration_ms":50.3}
{"request_id":"r-2","outcome":"timeout","status":504,"error_type":"TimeoutError","step":"charge_card","payment_ms":2000.3,"duration_ms":2000.4}
{"request_id":"r-3","outcome":"error","status":500,"error_type":"ValueError","step":"charge_card","payment_ms":0.0,"duration_ms":0.1}
{"request_id":"r-4","outcome":"client_error","status":400,"duration_ms":0.0}
```

Line `r-2` answers on its own what the start-only log could not: the request timed out, during `charge_card`, and nearly all of its 2 seconds went into that call.

### Faded Example

An `inventory` service reserves stock. Its handler is written; the wrapper is not.

```python
def handle_reserve(request, event):
    event["step"] = "warehouse_reserve"
    if request["sku"] == "SLOW":
        time.sleep(1.0)
        raise TimeoutError("warehouse gave no answer in 1s")
    if request["sku"] == "BAD":
        stock = {}
        return stock["count"]      # raises KeyError
    if request["sku"] == "SOLD":
        return {"status": 409}
    return {"status": 200}
```

> [!question] Faded step: write parts A to E  
> A `sku` is a product code. Reuse `emit`, `outcome_for`, `level_for`, `record_error` and the imports from `checkout.py`.
>
> 
>
```python
def with_canonical_event(handler, request):
    event = {
        "event": "request",
        "service": "inventory",
        "build": BUILD,
        "request_id": request["id"],
        "route": request["route"],
        "sku": request["sku"],
        # A: fields that need a safe value before any work runs
    }
    # B: start timing
    try:
        ...  # C: run the handler, record the result, return
    # D: failure branches
    # E: the one place that emits

for sku in ["A1", "SOLD", "SLOW", "BAD"]:
    print("--- case", sku)
    with_canonical_event(handle_reserve,
        {"id": "r-" + sku, "route": "POST /reserve", "sku": sku})
```
>
> **Pass condition:** exactly one JSON line under each header. Before running it, write down the `outcome` and `status` you expect for all four.

> [!check]- Answer & Why
>
> 
>
```python
def with_canonical_event(handler, request):
    event = {
        "event": "request",
        "service": "inventory",
        "build": BUILD,
        "request_id": request["id"],
        "route": request["route"],
        "sku": request["sku"],
        "timestamp": datetime.now(timezone.utc).isoformat(),   # A
        "outcome": "unknown",
        "status": None,
        "error_type": None,
        "error_message": None,
    }
    start = time.perf_counter()                                # B
    try:
        response = handler(request, event)                     # C
        event["status"] = response["status"]
        event["outcome"] = outcome_for(response["status"])
        return response
    except TimeoutError as exc:                                # D
        event["outcome"] = "timeout"
        event["status"] = 504
        record_error(event, exc)
        return {"status": 504}
    except Exception as exc:
        event["outcome"] = "error"
        event["status"] = 500
        record_error(event, exc)
        return {"status": 500}
    finally:                                                   # E
        event["duration_ms"] = round((time.perf_counter() - start) * 1000, 1)
        event["level"] = level_for(event["outcome"])
        emit(event)
```
>
| Case | `outcome` | `status` |
| --- | --- | --- |
| A1 | success | 200 |
| SOLD | client_error | 409 |
| SLOW | timeout | 504 |
| BAD | error | 500 |
>
> **Why `SOLD` needs no `except`:** the handler returned normally. The failure is in the status, so the success path must read it rather than assume success.
>
> **Why `TimeoutError` comes first:** it is a kind of `Exception`, and Python uses the first branch that matches.
>
> **Why no `emit` inside `except`:** `finally` also runs after those branches, so you would get two events for one failure.

### Boundary Conditions & Failure Modes

#### The process dies before `finally`

A new build leaks memory on the canary instance:

```plaintext
12:00:01 {"event":"request_started","request_id":"r-900","build":"2026.12.4"}
12:00:02 system: out of memory, process killed
12:00:03 system: service restarted
         (no "request" event for r-900)
```

An out-of-memory kill gives your code no chance to run `finally`. A termination signal that Python has not been told to handle does the same.

If this matters, add a small `request_started` marker like the one above, under a **different event name** so it is never counted as a result. A marker with no matching `request` event is either still running or was cut off. Check the restart records to tell which.

So logging at the start has a use, but it cannot replace the event written at the end.

#### Other ways the pattern breaks

| Condition | What you see | Response |
| --- | --- | --- |
| A downstream call has no timeout and hangs | No event while it hangs | Give every outbound call a timeout |
| A library's timeout is not a `TimeoutError` (the `requests` library's `Timeout` is one example) | Timeouts labelled `error` | Catch the library's timeout type by name |
| The caller gave up at 2 s; you finished at 3.4 s | `success`, although the user saw a failure and may retry | Compare `duration_ms` with the caller's time limit |
| The handler returns, then work continues in the background or a response keeps streaming | Duration too short, later failures missing | Emit when the work actually ends |
| `emit` itself raises inside `finally` | Event lost and the original exception displaced | Keep fields to simple values |
| `return` written inside `finally` | Exceptions silently discarded | Never return from `finally` |
| One `event` dictionary shared by all requests | Mixed-up users and IDs | Create it inside the wrapper |
| Successes are sampled | Raw counts make the success ratio too low | Record the sampling rate and scale the success count back up |

The third row links to retry storms: your events can all say `success` while callers time out and send the same work again, adding load to a service that is already slow.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: write it from a blank file  
> An `image` service has this code:
>
> 
>
```python
class StoreTimeout(Exception):
    pass

def upload(request):
    if request["name"] == "slow":
        time.sleep(1.0)
        raise StoreTimeout("store gave no answer in 1s")
    if request["name"] == "full":
        raise OSError("store has no space")

def handle_resize(request, event):
    if request["size"] == 0:
        return {"status": 422}
    upload(request)
    return {"status": 200}
```
>
> Write the wrapper without looking back. Requirements:
>
> 1. Exactly one event for every request.
> 2. Include request ID, user ID, build, outcome, status, duration and error type.
> 3. A store timeout is reported as `timeout`.
> 4. The event shows the upload time, including when the upload fails.
>
> Test four requests: a normal one, `size` 0, name `slow` and name `full`.

> [!check]- Answer & Why  
> Change the handler so the upload is timed:
>
> 
>
```python
def handle_resize(request, event):
    event["image_bytes"] = request["size"]
    if request["size"] == 0:
        return {"status": 422}
    event["step"] = "upload"
    call_start = time.perf_counter()
    try:
        upload(request)
    finally:
        event["upload_ms"] = round((time.perf_counter() - call_start) * 1000, 1)
    return {"status": 200}
```
>
> Then the wrapper:
>
> 
>
```python
def with_canonical_event(handler, request):
    event = {
        "event": "request",
        "service": "image",
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "build": BUILD,
        "request_id": request["id"],
        "user_id": request["user_id"],
        "outcome": "unknown",
        "status": None,
        "error_type": None,
    }
    start = time.perf_counter()
    try:
        response = handler(request, event)
        event["status"] = response["status"]
        event["outcome"] = outcome_for(response["status"])
        return response
    except (StoreTimeout, TimeoutError) as exc:
        event.update(outcome="timeout", status=504,
                     error_type=type(exc).__name__)
        return {"status": 504}
    except Exception as exc:
        event.update(outcome="error", status=500,
                     error_type=type(exc).__name__)
        return {"status": 500}
    finally:
        event["duration_ms"] = round((time.perf_counter() - start) * 1000, 1)
        event["level"] = level_for(event["outcome"])
        emit(event)
```
>
> Expected results: `success`/200, `client_error`/422, `timeout`/504, `error`/500.
>
> **The trap:** `StoreTimeout` inherits from `Exception`, not `TimeoutError`. Catching only `TimeoutError` still emits one event, but labels it `error`. A correct count does not prove correct content.

> [!question] Transfer: a queue consumer that looks healthy  
> A consumer takes email messages from a queue. It uses the canonical wrapper around this handler. When the handler reports success, the message is removed from the queue.
>
> 
>
```python
def handle_email(message, event):
    try:
        send_email(message)
    except Exception:
        print("send failed")
    return {"status": 200}
```
>
> The mail provider fails for 30 of 200 messages. (a) What success ratio do the canonical events show, and what is the true one? (b) What happens to the 30 messages? (c) How do you fix it, and what counts as one "request" if a message can be tried again?

> [!check]- Answer & Why  
> **(a)** The events show $200/200 = 100\%$. The truth is $170/200 = 85\%$. The inner `except` hides the exception, so the wrapper sees a normal return. This is a silent failure.
>
> **(b)** All 30 are removed from the queue as though they were sent. Without another copy or a repair step, those emails are lost.
>
> **(c)** Remove the inner `try`/`except` so the exception reaches the wrapper. If the handler must catch it to clean up, it should re-raise with `raise`. The consumer must also leave failed messages available to retry.
>
> Emit **one event per processing attempt**, with `message_id` and `attempt` fields. One message tried three times gives three events sharing a `message_id`. This keeps each failure visible and lets you group attempts to see whether the message eventually succeeded.
>
> State which ratio you mean: success per attempt and success per message can differ.

### Retention Anchors

**Decision triggers**

- A unit of work has a start and an end: wrap it and emit at the end.
- You are about to add another log line inside a handler: ask whether it should be a field on the canonical event.
- A new downstream call: give it a timeout, time it in `finally`, forward the request ID.

**Invariants**

- One request, one service, one canonical event.
- `outcome` starts as `unknown` and becomes `success` only on evidence.
- `except` records; the wrapper's `finally` emits.

**Error traps**

- "A start line is enough": it has no duration, outcome or error.
- "An exception handler means the failure is recorded": a handler that swallows it can report success.
- "`finally` always runs": not when the process is killed, and not yet while a call hangs.
- "The server says success, so the user got a response": the user may already have given up.
