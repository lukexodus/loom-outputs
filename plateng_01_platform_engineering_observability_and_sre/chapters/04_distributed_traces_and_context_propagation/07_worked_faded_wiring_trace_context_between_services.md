## Worked → Faded: Wiring Trace Context Between Services

### Advance Organizer

**Goal.** Make one order produce **one connected tree of spans** as it crosses an HTTP call and a queue, and write an automated test that proves it.

**What you already have:**

- **Reading a waterfall (ch04.it02):** the critical path is the chain of spans that sets the total duration, and a gap is time that no child span explains.
- **Queues, threads and async work (ch04.it05):** context does not automatically survive a handoff, so it must travel with the message or task.
- **Sampling and joining signals (ch04.it06):** the trace ID joins logs, metrics and traces, and sampling decides which traces are kept.

**When this procedure applies:** whenever work crosses a boundary that your tracing library does not already handle, such as a custom protocol, a queue, or a table used as a job list.

**Terms used below:**

| Term | Plain meaning |
| --- | --- |
| **Context** | An in-memory object that records which span is "current" in this running code |
| **Carrier** | The thing that physically crosses the boundary and can hold text, such as a dictionary of HTTP headers |
| **Inject** | Write the current trace ID and span ID *into* a carrier |
| **Extract** | Read them *out of* a carrier into a context |
| **Child span** | A span that records another span's ID as its parent |
| **Propagation test** | A test that runs a request across the boundaries and checks the resulting tree |

The code uses Python and **OpenTelemetry**, an open, vendor-neutral tracing library. The "network" and "queue" are stand-ins inside one program, so everything runs from your terminal.

> [!question] Entry Prediction  
> `checkout` calls `payment` over HTTP. Both services create spans and send them to the same place for storage. Nobody wrote or installed any code that passes trace information between them. For one order, how many traces exist, and what appears under checkout's "call payment" span?

> [!check]- Answer & Why  
> **Two traces, and nothing appears under the call span.** When `payment` starts a span and knows of no parent, it creates a **new trace ID**. Storing both sets of spans in the same place does not connect them. The connection exists only if `payment`'s span carries checkout's trace ID and records checkout's span ID as its parent.

### Conceptual Why + Worked Example

#### The failure, concretely

An order takes 2.4 seconds. You open its trace:

```text
trace 4bf9…
checkout.request        |████████████████████|  2400 ms
  checkout.call_payment | ███████████████████|  2300 ms   ← nothing underneath

trace 9c1e…   (a separate trace that you would not know to open)
payment.charge          |███████████████████|   2250 ms   ← no parent
  payment.select_card   | ██████████████████|   2200 ms
```

Both services emitted spans, yet the checkout trace shows only an unaccounted gap. **Emitting spans and connecting spans are two separate jobs.**

#### What must cross the wire

`payment` needs two facts from `checkout`: *which trace is this* and *which span is calling me*. The W3C `traceparent` header carries both:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
       version  trace ID                         parent span ID   flags
```

The lowest bit of the flags field is the sampled flag. You may see `03` as well as `01`; both mean sampled.

#### The hop as a picture

```mermaid
sequenceDiagram
    participant C as checkout
    participant P as payment
    Note over C: 1. Open client span
    Note over C: 2. inject into headers
    C->>P: request + traceparent header
    Note over P: 3. extract from headers
    Note over P: 4. Open server span using that context
    P-->>C: response
```

The rule in abstract form:

- **Sender:** open the span, inject, then send.
- **Receiver:** extract, then open the span **with the extracted context**.

The order on the sending side matters. `inject` writes whichever span is current *at that moment*. It must be the client span, so that the receiver's span hangs under the call that caused it.

#### Worked code: the HTTP hop

Install with `pip install opentelemetry-sdk pytest`.

**`tracing.py`** (setup):

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter

exporter = InMemorySpanExporter()   # keeps finished spans in a list, for tests
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("shop")
```

In production, each service has its own setup and exports to a collector.

**`shop.py`**:

```python
import contextvars
from opentelemetry.propagate import extract, inject
from opentelemetry.trace import SpanKind
from tracing import tracer

def send_http(handler, headers, body):
    """Stand-in for the network: only headers and body cross."""
    wire_headers = dict(headers)
    # Run the receiver with NO current span, as a separate process would.
    return contextvars.Context().run(handler, wire_headers, body)

def checkout(order):                                        # sender
    with tracer.start_as_current_span("checkout.request", kind=SpanKind.SERVER):
        with tracer.start_as_current_span(                  # (1) child span
                "checkout.call_payment", kind=SpanKind.CLIENT) as span:
            span.set_attribute("http.request.method", "POST")
            headers = {}                                    # the carrier
            inject(headers)                                 # (2) write traceparent
            status = send_http(payment_charge, headers, order)
            span.set_attribute("http.response.status_code", status)
            return status

def payment_charge(headers, order):                         # receiver
    ctx = extract(headers)                                  # (3) read traceparent
    with tracer.start_as_current_span(                      # (4) continue the trace
            "payment.charge", context=ctx, kind=SpanKind.SERVER):
        with tracer.start_as_current_span("payment.select_card"):  # (5) local child
            pass
        return 200
```

| Step | Why it is needed |
| --- | --- |
| (1) | A span opened inside another becomes its child automatically, because both are in the same running code. |
| (2) | The other process cannot see your memory, so the IDs must be written as text. |
| (3) | This turns the text back into a context object. It does **not** create a span. |
| (4) | `context=ctx` says "take the parent from here". Without it, the extracted value is never used. |
| (5) | No inject or extract is needed, since nothing left the process. |

#### Worked test: proving the tree

Checking "one trace ID" is not enough, because spans can share a trace and still hang from the wrong parent. The test checks **every parent link**.

**`test_trace.py`**:

```python
from shop import checkout
from tracing import exporter

def assert_tree(expected):
    """expected maps span name -> parent's name (None means root)."""
    spans = exporter.get_finished_spans()
    by_name = {s.name: s for s in spans}
    assert sorted(s.name for s in spans) == sorted(expected)   # none missing or extra
    assert len({s.context.trace_id for s in spans}) == 1       # one trace
    for name, parent_name in expected.items():
        parent = by_name[name].parent
        if parent_name is None:
            assert parent is None, name
        else:
            assert parent is not None, name
            assert parent.span_id == by_name[parent_name].context.span_id, name

def test_http_hop_is_connected():
    exporter.clear()
    checkout({"order_id": "A1"})
    assert_tree({
        "checkout.request": None,
        "checkout.call_payment": "checkout.request",
        "payment.charge": "checkout.call_payment",
        "payment.select_card": "payment.charge",
    })
```

Run `python -m pytest -q`; it should pass. Then **test the test**: delete the `inject(headers)` line and run again. It should fail with two trace IDs. Restore the line.

**Why `contextvars.Context().run(...)` matters.** Python's `contextvars` module holds the "current span". Calling the receiver directly would let it see the sender's current span through shared memory. A receiver that never read the headers would then appear connected, and the test would pass while production stayed broken. Running it in an empty context removes that shortcut.

### Faded Example

`payment` now does two more things: it records the charge in a `ledger` service over HTTP, and it puts a message on a queue so a worker can email a receipt. The sending side of the ledger call is given:

```python
from collections import deque
receipts = deque()                     # stand-in for a message queue

def payment_charge(headers, order):
    ctx = extract(headers)
    with tracer.start_as_current_span("payment.charge", context=ctx, kind=SpanKind.SERVER):
        with tracer.start_as_current_span("payment.select_card"):
            pass
        with tracer.start_as_current_span("payment.call_ledger", kind=SpanKind.CLIENT):
            headers_out = {}
            inject(headers_out)
            send_http(ledger_record, headers_out, order)
        publish_receipt(order)
        return 200
```

#### Step 1: HTTP receiving side

> [!question] Faded step 1  
> Fill both blanks.
>
> 
>
```python
def ledger_record(headers, entry):
    ctx = ______________________
    with tracer.start_as_current_span("ledger.record", ______________________,
                                      kind=SpanKind.SERVER):
        return 200
```

> [!check]- Answer & Why
>
> 
>
```python
def ledger_record(headers, entry):
    ctx = extract(headers)
    with tracer.start_as_current_span("ledger.record", context=ctx,
                                      kind=SpanKind.SERVER):
        return 200
```
>
> `extract` recovers the caller's IDs, and `context=ctx` uses them. The parent is `payment.call_ledger`, because that span was current when `payment` called `inject`.

#### Step 2: Queue sending side

A queue has no HTTP headers, but a message can carry its own dictionary of **metadata** (data about the message, kept apart from its contents). That dictionary is the carrier.

> [!question] Faded step 2  
> Fill both blanks. Which span must be current when you inject?
>
> 
>
```python
def publish_receipt(order):
    with tracer.start_as_current_span("payment.publish_receipt",
                                      kind=______________):
        message = {"headers": {}, "body": order}
        ______________________
        receipts.append(message)
```

> [!check]- Answer & Why
>
> 
>
```python
def publish_receipt(order):
    with tracer.start_as_current_span("payment.publish_receipt",
                                      kind=SpanKind.PRODUCER):
        message = {"headers": {}, "body": order}
        inject(message["headers"])
        receipts.append(message)
```
>
> The **producer** span must be current, so the worker's span hangs under the act of publishing. Inject **before** appending: in a real system, a sent message can no longer be changed.

#### Step 3: Queue receiving side

> [!question] Faded step 3  
> Write the two missing lines. The worker runs later, in another process.
>
> 
>
```python
def receipt_worker():
    message = receipts.popleft()
    ______________________
    ______________________
        pass  # send the email
```

> [!check]- Answer & Why
>
> 
>
```python
def receipt_worker():
    message = receipts.popleft()
    ctx = extract(message["headers"])
    with tracer.start_as_current_span("worker.send_receipt", context=ctx,
                                      kind=SpanKind.CONSUMER):
        pass  # send the email
```
>
> The carrier changed from HTTP headers to message metadata, but the move is identical. The producer span has already ended by now, and that is fine: a child only needs its parent's **ID**, not a parent that is still running.

#### Step 4: The propagation test

> [!question] Faded step 4  
> Complete the test (it needs `import contextvars`, plus `receipt_worker` and `receipts` imported from `shop`). How should the worker be run, and what is each missing parent?
>
> 
>
```python
def test_order_is_one_connected_tree():
    exporter.clear()
    receipts.clear()
    checkout({"order_id": "A1"})
    ______________________          # run the worker
    assert_tree({
        "checkout.request": None,
        "checkout.call_payment": "checkout.request",
        "payment.charge": "checkout.call_payment",
        "payment.select_card": "payment.charge",
        "payment.call_ledger": "payment.charge",
        "ledger.record": ______,
        "payment.publish_receipt": ______,
        "worker.send_receipt": ______,
    })
```

> [!check]- Answer & Why  
> Run the worker with `contextvars.Context().run(receipt_worker)`. The missing parents are `"payment.call_ledger"`, `"payment.charge"` and `"payment.publish_receipt"`.
>
> 
>
```text
checkout.request
└── checkout.call_payment
    └── payment.charge
        ├── payment.select_card
        ├── payment.call_ledger
        │   └── ledger.record
        └── payment.publish_receipt
            └── worker.send_receipt
```
>
> There are eight spans, one root and one trace. The empty context makes the test behave like a separate worker process.

### Boundary Conditions & Failure Modes

| What goes wrong | What you get | Fix |
| --- | --- | --- |
| `inject` runs before the client span opens | Same trace, but the server span is a **sibling** of the client span | Open the span, then inject |
| Receiver extracts but omits `context=ctx` | The extracted parent is ignored | Pass the context to the span |
| Headers copied into a plain dictionary as `Traceparent` | `extract` finds nothing, because the lookup is case-sensitive | Use lower-case keys or the framework's case-insensitive header object |
| Carrier is not dictionary-like (for example, a list of byte pairs) | `inject` or `extract` cannot use it directly | Convert it, or supply custom read and write functions (OpenTelemetry calls them a *getter* and *setter*) |
| Work is handed to a thread pool | The new thread may have no current span | Capture the context and pass it with the task (ch04.it05) |
| A library already injects and extracts for you | Manual code may add duplicate spans | Check what it already records before adding your own |

**Batches need a different shape.** If a worker handles 20 messages in one operation, that span cannot have 20 parents. Use span links instead:

```python
from opentelemetry import trace
from opentelemetry.trace import Link

links = [Link(trace.get_current_span(extract(m["headers"])).get_span_context())
         for m in batch]
with tracer.start_as_current_span("worker.send_batch", links=links,
                                  kind=SpanKind.CONSUMER):
    ...
```

Here the test should check the links, since "one connected parent tree" is no longer the intended design.

**What a passing test does not prove.** It covers your code and your stand-in transport. It cannot show that a real proxy or message broker preserves headers, or that sampling keeps the trace. Under tail sampling, a message consumed long afterwards may arrive after the keep-or-drop decision was made.

**Scope note.** Whether to trust a `traceparent` sent by an outside caller is a security hardening question, which belongs to SecEng 04.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: a table used as a queue  
> `orders-api` and `label-printer` are separate processes. They share a table `jobs(id, order_id)`:
>
> 
>
```python
def create_label_job(order_id):
    db.execute("insert into jobs(order_id) values (?)", (order_id,))

def print_label(row):
    printer.print(row["order_id"])
```
>
> Add trace propagation. Rows may already be waiting when you deploy, and old and new code will run side by side. Give the schema change, both functions, the expected tree, and the behavior for an old row.

> [!check]- Answer & Why  
> First **expand** the schema with a column that may be empty:
>
> 
>
```sql
alter table jobs add column trace_headers text;
```
>
> 
>
```python
import json

def create_label_job(order_id):
    with tracer.start_as_current_span("orders.enqueue_label", kind=SpanKind.PRODUCER):
        headers = {}
        inject(headers)
        db.execute("insert into jobs(order_id, trace_headers) values (?, ?)",
                   (order_id, json.dumps(headers)))

def print_label(row):
    ctx = extract(json.loads(row["trace_headers"] or "{}"))
    with tracer.start_as_current_span("printer.print_label", context=ctx,
                                      kind=SpanKind.CONSUMER):
        printer.print(row["order_id"])
```
>
> - **New row:** `{"orders.enqueue_label": None, "printer.print_label": "orders.enqueue_label"}`.
> - **Old row:** `{"printer.print_label": None}`. It starts its own trace and still prints.
>
> **Why:** the table row is the only thing that crosses, so the carrier must be stored in it. The column allows empty values so that old writers keep working. Missing trace data should reduce visibility, never stop the job. Test both rows.

> [!question] Problem 2: transfer to retries  
> A teammate's test checks only that there is one trace ID, and it passes. All three attempts reach `payment`, but the first two time out at the caller.
>
> 
>
```python
with tracer.start_as_current_span("checkout.call_payment"):
    headers = {}
    inject(headers)
    for attempt in range(3):
        with tracer.start_as_current_span("checkout.attempt", kind=SpanKind.CLIENT):
            try:
                return send_http(payment_charge, headers, order)
            except TimeoutError:
                pass
```
>
> What shape is the tree, why does it matter, how do you fix it, and what assertion would catch it?

> [!check]- Answer & Why  
> **Shape:** all three `payment.charge` spans are children of `checkout.call_payment`, beside the attempt spans rather than under them. `inject` ran while the outer span was current.
>
> **Why it matters:** you cannot tell which attempt caused which server work. That is exactly what you need when client retries multiply load.
>
> **Fix:** build fresh headers inside each attempt:
>
> 
>
```python
with tracer.start_as_current_span("checkout.attempt", kind=SpanKind.CLIENT):
    headers = {}
    inject(headers)
    ...
```
>
> **Assertion:** names repeat here, so the name-keyed `assert_tree` cannot be used. Compare IDs instead:
>
> 
>
```python
spans = exporter.get_finished_spans()
attempts = [s.context.span_id for s in spans if s.name == "checkout.attempt"]
parents = [s.parent.span_id for s in spans if s.name == "payment.charge"]
assert len(parents) == 3
assert sorted(parents) == sorted(attempts)
```

### Retention Anchors

**Decision triggers**

- Work leaves this process: inject on one side, extract on the other.
- Work stays in the same running code: just open a child span.
- Work is handed to a thread or task: confirm the context goes with it.
- Many inputs feed one operation: use span links.

**Invariants**

- **Open → inject → send.**
- **Receive → extract → open with `context=`.**
- In a single-parent flow: one trace ID, one root, and every other span's parent is the span that caused it.

**Error traps**

- "Both services emit spans, so they are connected." They are connected only if context crosses the boundary **and is used**.
- "The trace ID matches, so the tree is right." Check the parent links too.
- "The test passed in one process." Make sure the receiver could not borrow the sender's context.
