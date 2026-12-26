## Request IDs: Stitching One Request Together

### Advance Organizer

**Goal:** write service code that accepts or creates a request ID, attaches it to every event and passes it to the next service.

**Prerequisite refresher:**

- From *One Checkout Request, Many Places to Fail*: one click on "Pay" can travel through a chain of services, and any link can be slow or fail.
- From *From Printed Sentences to Structured Events*: an event is a key-value record with stable field names, so you can filter and group by field.

**When this applies:** whenever handling one request produces events in more than one place (several functions, services or workers) and you need to know which events belong together.

> [!question] Entry Prediction  
> Two customers click "Pay" at almost the same moment. You merge the events from two services by time (`ts`):
>
| ts | service | event | order_id |
| --- | --- | --- | --- |
| 09:15:00.100 | checkout | checkout_started | A-17 |
| 09:15:00.101 | checkout | checkout_started | B-42 |
| 09:15:00.104 | payment | charge_received | *(not logged)* |
| 09:15:00.105 | payment | charge_received | *(not logged)* |
| 09:15:02.102 | checkout | payment_timed_out | A-17 |
| 09:15:02.103 | checkout | payment_timed_out | B-42 |
| 09:15:02.350 | payment | charge_completed | *(not logged)* |
>
> Both customers were told payment failed, but one card was charged. **Whose?** Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **You cannot tell from this evidence.**
>
> The tempting reasoning is "A started first, so A reached payment first, so A finished first." Nothing guarantees either step. The network can deliver B's message before A's, and payment can finish requests in any order.
>
> Each machine also stamps events with its **own clock**, and two clocks can disagree by several milliseconds or more. That is larger than the gaps separating these lines.
>
> Timestamps say roughly *when* something happened. They do not say *which request caused it*. Perfect clocks would not fix this, because two requests are running during the same interval.
>
> Logging `order_id` in payment would help here. It would still not separate two attempts for the same order, and not every downstream service knows about orders.

### Conceptual Why + Worked Example

The missing information is **membership**: which request each event belongs to. It has to be recorded while the request runs, because it cannot be reliably reconstructed afterward.

| Idea | Plain meaning | Job |
| --- | --- | --- |
| **Request ID** | A unique label for one incoming request | Put the same value on every event that request causes |
| **Forwarding in headers** | *Headers* are small name-value pairs that travel with a request, separate from its main content (the *body*) | Carry the label to the next service |
| **Request-scoped context** | A holding place whose value is visible only to the code handling the current request | Let any function read the ID without passing it as an argument everywhere |

The header name `X-Request-ID` is a widely used convention, not a formal standard. Your services must agree on one name.

```mermaid
sequenceDiagram
    participant U as Customer
    participant C as Checkout
    participant P as Payment
    U->>C: Pay (no ID yet)
    Note over C: Create ID r-8e1 and store it
    Note over C: Log events with r-8e1
    C->>P: Charge, header X-Request-ID = r-8e1
    Note over P: Accept r-8e1 and store it
    Note over P: Log events with r-8e1
    P-->>C: Response
    C-->>U: Result
```

#### Why not an ordinary global variable?

A service often handles several requests at once. A *global variable* is one slot shared by all of them:

1. Request A stores `current_id = "r-A"`.
2. A pauses, waiting for payment.
3. Request B stores `current_id = "r-B"`.
4. A resumes and logs its next event with `"r-B"`.

The log now states something false, and no error is raised. Request-scoped context gives A and B separate slots. In Python, the standard tool for this is `ContextVar`.

#### Worked example: the checkout service

`request` and `http_post` stand in for whatever your web framework and HTTP library provide.

```python
import json
import time
import uuid
from contextvars import ContextVar

SERVICE = "checkout"
request_id_var = ContextVar("request_id", default=None)

def log(event, **fields):          # **fields gathers extra named values into a map
    record = {
        "ts": time.time(),
        "service": SERVICE,
        "event": event,
        "request_id": request_id_var.get(),             # (3) attach
    }
    record.update(fields)          # add the extra values to the record
    print(json.dumps(record))      # write the event as one line of JSON

def handle_checkout(request):
    incoming = request.headers.get("X-Request-ID")      # (1) accept...
    request_id = incoming or str(uuid.uuid4())          # (1) ...or create
    token = request_id_var.set(request_id)              # (2) store
    try:
        order_id = request.body["order_id"]
        log("checkout_started", order_id=order_id)
        charge(order_id)
        log("checkout_completed", order_id=order_id)
    finally:
        request_id_var.reset(token)                     # (5) clean up

def charge(order_id):
    log("payment_call_started", order_id=order_id)
    headers = {"X-Request-ID": request_id_var.get()}    # (4) forward
    http_post(PAYMENT_URL, body={"order_id": order_id},
              headers=headers, timeout=2.0)
    log("payment_call_returned", order_id=order_id)
```

#### Why each step is there

| Step | Rationale |
| --- | --- |
| (1) Accept or create | If a caller already labeled this request, keeping the label preserves the chain. If not, you are the first link and must create it. `uuid4()` produces a long random value, so two requests getting the same one is practically impossible. |
| (2) Store | `charge` can read the ID although nobody passed it in. |
| (3) Attach inside `log` | One place does it, so no individual log call can forget. |
| (4) Forward | Context lives inside one running program. It does **not** cross the network, so you must copy the ID into the outgoing request. |
| (5) Clean up | `finally` runs even if the code above it fails. `reset` restores the previous value, so this ID cannot leak into later work. |

The payment service has the same shape:

```python
SERVICE = "payment"

def handle_charge(request):
    request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
    token = request_id_var.set(request_id)
    try:
        log("charge_received")
        charge_card(request.body["order_id"])
        log("charge_completed")
    finally:
        request_id_var.reset(token)
```

(`log` and `request_id_var` are defined as in checkout.)

#### Replay the incident

Suppose the same collision happens with this code running, and checkout's timeout handling (not shown) also uses `log`. Checkout gave B-42 the ID `r-8e1`. Filtering on `request_id = "r-8e1"` gives:

| ts | service | event |
| --- | --- | --- |
| 09:15:00.101 | checkout | checkout_started (B-42) |
| 09:15:00.102 | checkout | payment_call_started |
| 09:15:00.104 | payment | charge_received |
| 09:15:02.103 | checkout | payment_timed_out |
| 09:15:02.350 | payment | charge_completed |

**B-42 was charged** after checkout had given up. The "first in, first out" guess would have pointed to the wrong customer.

### Faded Example

Payment now calls a fraud-check service before charging. The ID must survive this second hop.

> [!question] Fill blanks (1), (2) and (3)
>
> 
>
```python
SERVICE = "payment"

def handle_charge(request):
    incoming = request.headers.get("X-Request-ID")
    request_id = ________________________            # (1)
    token = request_id_var.set(request_id)
    try:
        log("charge_received")
        headers = ________________________           # (2)
        http_post(FRAUD_URL, body=request.body,
                  headers=headers, timeout=0.5)
        log("fraud_check_returned")
        charge_card(request.body["order_id"])
        log("charge_completed")
    finally:
        ________________________                     # (3)
```

> [!check]- Answer & Why  
> **(1)** `incoming or str(uuid.uuid4())`  
> Reuse checkout's label if it arrived. Writing only `str(uuid.uuid4())` would start a new label here and cut the chain in two. Writing only `incoming` would leave direct callers with no ID.
>
> **(2)** `{"X-Request-ID": request_id_var.get()}`  
> The fraud service cannot see payment's memory. Use the same header name so that it recognizes the ID. Forward the current `request_id`, not `incoming`, which is empty when payment created the ID itself.
>
> **(3)** `request_id_var.reset(token)`  
> This removes the ID when the request ends, on both success and failure.

### Boundary Conditions & Failure Modes

A request ID works only while **every hop keeps carrying it**.

| Where it breaks | What you observe | What to do |
| --- | --- | --- |
| One service calls downstream without the header | The downstream service creates a new ID, so its events drop out of your filter | Forward on every outgoing call |
| Services use different header names | Same split, although both "use request IDs" | Agree on one name |
| Code reads headers from a plain dictionary | `x-request-id` is missed. HTTP header names ignore letter case, but dictionary keys do not | Use the framework's case-insensitive header lookup |
| Work moves to another thread or a thread pool | Events may show an empty ID, because context does not always follow | Pass the ID along with the work and set it there |
| Work goes through a queue | There are no HTTP headers to carry it | Put the ID in the message |
| A scheduled job has no incoming request | No ID exists | Create one when each job starts |
| A service you do not control ignores the header | Nothing from inside it matches | Log before and after your call to it |

In *Trace 5: The Missing Span*, part of a request's time was unexplained. A request ID helps you narrow such a gap, but an empty filter result does **not** prove that a service did nothing. It may have logged nothing, or logged under another ID.

The ID also has limits:

- **It does not order events across machines.** It tells you they belong together, while their clocks can still disagree.
- **It does not number retries.** A forwarded ID repeats on every attempt, so record the attempt number separately.
- **It does not identify or authorize the caller.** It is a reliability label. Hardening against hostile input is a separate security topic.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: instrument the inventory service  
> Write `handle_reserve(request)`. Reuse `log` and `request_id_var`, with `SERVICE = "inventory"`.
>
> Requirements:
>
> - Accept or create the request ID.
> - Log `reserve_received` and `reserve_finished`, each with `order_id`.
> - Call `WAREHOUSE_URL` up to 3 times. `http_post` returns `True` on success and `False` on a timeout or error response. Stop after a success.
> - Log every attempt with its number.

> [!check]- Answer & Why
>
> 
>
```python
SERVICE = "inventory"

def handle_reserve(request):
    incoming = request.headers.get("X-Request-ID")
    request_id = incoming or str(uuid.uuid4())
    token = request_id_var.set(request_id)
    try:
        order_id = request.body["order_id"]
        log("reserve_received", order_id=order_id)
        for attempt in [1, 2, 3]:
            log("warehouse_attempt", order_id=order_id, attempt=attempt)
            ok = http_post(WAREHOUSE_URL, body={"order_id": order_id},
                           headers={"X-Request-ID": request_id_var.get()},
                           timeout=1.0)
            if ok:
                break
        log("reserve_finished", order_id=order_id)
    finally:
        request_id_var.reset(token)
```
>
> - The ID is set **once**, outside the loop. Three attempts serve one request, so they share one label.
> - Each attempt forwards it. A new ID per attempt would make one request look like three unrelated ones.
> - The `attempt` field separates what the shared ID cannot.
> - `reserve_finished` means handling ended, not that the reservation succeeded.
>
> Your timeout value and event names for attempts may differ.

> [!question] 2. Read the evidence  
> Filtering one request ID shows one `reserve_received` in inventory and three `reserve_request_received` events in the warehouse. What happened, and why does it matter during an overload?

> [!check]- Answer & Why  
> One incoming request produced three warehouse requests, consistent with inventory retrying. Confirm it with the three `warehouse_attempt` events numbered 1 to 3.
>
> This is **load amplification**: a struggling warehouse can receive up to three times as many calls just when it is least able to serve them. If a caller of inventory also retries, the multiplication can grow further. The shared ID makes the repetition visible; it does not prevent it.

> [!question] 3. Transfer: the ID meets a queue  
> After checkout succeeds, it puts `{"order_id": ...}` on a queue. An email worker takes messages one at a time and logs `email_started` and `email_sent`.
>
> Change the producer and write the worker's handler. During rollout, some messages from the old checkout code will have no ID. What goes wrong if the worker never resets its context?

> [!check]- Answer & Why  
> Producer, inside checkout's request handling:
>
> 
>
```python
queue.put({"order_id": order_id,
           "request_id": request_id_var.get()})
```
>
> Consumer:
>
> 
>
```python
SERVICE = "email-worker"

def handle_message(message):
    request_id = message.get("request_id") or str(uuid.uuid4())
    token = request_id_var.set(request_id)
    try:
        log("email_started", order_id=message["order_id"])
        send_email(message["order_id"])
        log("email_sent", order_id=message["order_id"])
    finally:
        request_id_var.reset(token)
```
>
> The message field does the job of the header. `message.get` tolerates old messages that lack it, which matters while old and new code run together.
>
> Without a reset, the previous ID stays in the worker's context. This handler overwrites it for each message, but any event logged **between messages**, or by another handler that does not set an ID, would be attributed to the previous customer's request. A wrong label misleads more than a missing one.

### Retention Anchors

**Decision triggers**

- A request enters your service: **accept the ID, or create one**.
- You call another service: **forward it**.
- You put work on a queue or another thread: **carry it explicitly**.
- The work ends: **reset the context**.

**Invariants**

- One incoming request keeps one ID across all hops and retries.
- Every event caused by that request carries the ID.
- Concurrent requests never share a context slot.

**Common error traps**

- "The timestamps are close, so these lines match." Closeness in time is not membership.
- Creating a fresh ID in a downstream service that already received one.
- Storing the ID in a global variable.
- Adding it to logs but not to outgoing calls.
- Treating "no matching events" as proof that nothing happened.
