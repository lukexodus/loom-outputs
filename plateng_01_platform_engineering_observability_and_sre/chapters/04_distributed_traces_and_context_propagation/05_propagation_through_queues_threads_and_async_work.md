## Propagation Through Queues, Threads and Async Work

### Advance Organizer

**Goal.** You will predict where a trace breaks when work is handed off for later, and write the code that keeps it connected.

**Prerequisite refreshers**

- **OpenTelemetry semantics (ch04.it04):** each operation is a span with a name, kind, status and attributes, and an exporter sends spans toward a collector.
- **Buffering and backpressure (ch00.it03):** a producer puts messages on a queue and a consumer takes them; if arrivals outpace service, a bounded queue fills and the producer must wait.

**When this applies:** whenever one piece of code parks work and a different path of execution picks it up.

| New word | Plain meaning |
| --- | --- |
| **Thread** | One independent line of execution inside a program |
| **Thread pool** | A fixed set of threads reused for many tasks |
| **Async task** | A unit of work that can pause while waiting, letting other work run (`asyncio` in Python) |
| **Message metadata** | Key-value labels that travel beside the message body, often called *headers* |
| **Current context** | The request-scoped record of "which trace and span am I inside right now?" |
| **Orphan span** | A span that belongs to a request but starts its own new trace, with no parent |
| **Auto-instrumentation** | Add-on libraries that wrap known libraries to record spans or carry context without edits to your code |

In *Trace 5: The Missing Span*, you met missing work inside a trace. Here is one way it happens: the span was recorded, but filed under a different trace.

---

> [!question] Entry Prediction  
> Customers say order receipts arrive minutes late. You open the trace for one `POST /orders` request: it took 40 ms and every span succeeded. Here is the code, with tracing fully configured.
>
> 
>
```python
jobs = queue.Queue(maxsize=100)

def handle_order(order_id):                      # runs on a request thread
    with tracer.start_as_current_span("POST /orders"):
        with tracer.start_as_current_span("send receipts"):
            jobs.put({"order_id": order_id})

def worker():                                    # one thread, started at boot
    while True:
        message = jobs.get()
        with tracer.start_as_current_span("process receipts"):
            send_email(message["order_id"])

threading.Thread(target=worker, daemon=True).start()
```
>
> Where does the `process receipts` span appear? Does anything report an error?

> [!check]- Answer & Why  
> It appears in a **separate trace** with a new trace ID and no parent. Nothing reports an error, so this is a silent failure.
>
> 
>
```text
Trace 4bf92f…   (the one you opened)
POST /orders              40 ms
└─ send receipts           2 ms

Trace a17c03…   (unrelated, as far as the tool knows)
process receipts         900 ms   no parent
```
>
> **Why:** the current context belongs to the request thread. The queue carries only the dictionary you put in it. The worker thread has no record of any request, so the tracer starts a fresh trace.

---

### Conceptual Why + Worked Example

#### Why the trace breaks

In a direct function call, the called code runs on the same execution path, so it can see the current context. A queue cuts that path. The producer carries on, while the consumer runs elsewhere, possibly later or on another machine.

This is **context loss at an async boundary**. An *async boundary* is any point where work stops being a direct continuation and gets picked up separately.

Only the message crosses the boundary, so the context has to ride **inside the message**. That is **context carried in message metadata**, and it takes three moves:

1. **Inject:** while the producer span is current, write its context into the metadata.
2. **Carry:** the queue stores and delivers the metadata along with the body.
3. **Extract:** the consumer reads it and starts its span with that context as parent.

The OpenTelemetry messaging conventions say the same thing: the producer creates this context and it should be propagated to consumers. [opentelemetry](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans)

```mermaid
sequenceDiagram
    participant P as Request thread
    participant Q as Queue
    participant C as Worker thread
    Note over P: current span is send receipts
    P->>P: inject context into message metadata
    P->>Q: put body and metadata
    Note over Q: message waits here
    C->>Q: get
    Q-->>C: body and metadata
    C->>C: extract context from metadata
    Note over C: start process receipts with that parent
```

#### Worked example: the fixed code

This assumes the SDK and exporter are already set up. `send_email` stands for your existing function, and error handling is left out to keep the handoff visible.

```python
import queue, threading
from opentelemetry import trace, propagate
from opentelemetry.trace import SpanKind

tracer = trace.get_tracer("orders")
jobs = queue.Queue(maxsize=100)                      # bounded

def handle_order(order_id):
    with tracer.start_as_current_span("POST /orders", kind=SpanKind.SERVER):
        with tracer.start_as_current_span("send receipts", kind=SpanKind.PRODUCER):
            message = {"body": {"order_id": order_id}, "metadata": {}}
            propagate.inject(message["metadata"])            # (1)
            jobs.put(message)                                # (2)

def worker():
    while True:
        message = jobs.get()
        parent = propagate.extract(message["metadata"])      # (3)
        with tracer.start_as_current_span(
                "process receipts",
                context=parent,                              # (4)
                kind=SpanKind.CONSUMER):
            send_email(message["body"]["order_id"])
        jobs.task_done()

threading.Thread(target=worker, daemon=True).start()
```

| Step | What it does | Why it is there | If you omit it |
| --- | --- | --- | --- |
| (1) | Writes `traceparent` into the metadata | Inside the producer span, so that span becomes the parent | The consumer has nothing to read |
| (2) | Sends body and metadata together | The two must not be separated | Context stays behind |
| (3) | Turns the metadata back into a context | The worker has no other source for it | The trace ID is unknown |
| (4) | Uses that context as parent | Extracting alone changes nothing | Orphan span, even though the header arrived |

After step (1), the metadata looks like this (version, trace ID, parent span ID, flags):

```text
{"traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"}
```

#### What you now see

```text
Trace 4bf92f…
POST /orders             SERVER      starts 0 ms, lasts 40 ms
└─ send receipts         PRODUCER    2 ms
   └─ process receipts   CONSUMER    starts 4 min later, lasts 900 ms
```

A consumer span that starts long after its parent ended is valid. The gap is mostly **time waiting in the queue**, so check queue depth and oldest-message age. (Across two machines, clock differences make the gap approximate.)

This also connects to backpressure. If the queue is full, `jobs.put` waits *inside* the producer span. A **long producer span** points to a full queue, while a **long gap before the consumer** points to a backlog.

The conventions are still marked as in development, and they use span links (introduced below) by default to connect producers and consumers. For single messages they also allow the parent relationship used here, which keeps one request in one tree. [opentelemetry](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans)

---

#### Predicting orphans

Ask one question: **at the moment the work is picked up, where would the code get the trace ID from?**

The Python rows below describe CPython 3.12 with OpenTelemetry Python 1.46. Other languages and versions behave differently (newer Python releases add an option for threads to inherit context).

| Handoff | Without extra help | What carries the context |
| --- | --- | --- |
| Direct function call | Kept | Nothing needed |
| `asyncio.create_task`, `asyncio.to_thread` | Kept | Python copies it |
| New `threading.Thread`, `pool.submit`, `loop.run_in_executor` | **Lost** | Threading instrumentation, or passing it yourself |
| Long-lived worker reading an in-process queue | **Lost** | Metadata on each item |
| Message broker (a separate queue server) | **Lost** | Instrumentation of the client library on both sides, or your own inject and extract |
| Database table or hand-built list used as a queue | **Lost** | A metadata field you add |

#### "Auto-instrumentation propagates context everywhere" is false

Auto-instrumentation covers only the specific operations it wraps. Python's threading instrumentation propagates context for new threads and thread-pool work. It copies the context **when the thread starts or the task is submitted**, not each time something goes into a queue. [opentelemetry-python-contrib.readthedocs.io](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/threading/threading.html)

For the order service, that gives two bad outcomes:

- **Worker started at boot:** there was no request to copy, so every job is still an orphan.
- **Worker started lazily during request A:** every later job, for B, C and all the rest, is filed under **A's trace**. This is worse than an orphan, because it looks connected and is wrong.

---

#### Batched work: span links

Now the worker takes three messages and makes **one** bulk email call. That one operation serves three requests, but a span can have only one parent.

A **span link** is a pointer from one span to another span's context without making it the parent. It says "this work is related to that span." The batch span gets one link per message.

```mermaid
flowchart LR
    subgraph T1["Trace 1"]
      A["send receipts, order 1"]
    end
    subgraph T2["Trace 2"]
      B["send receipts, order 2"]
    end
    subgraph T3["Trace 3"]
      C["send receipts, order 3"]
    end
    subgraph T4["Trace 4"]
      D["process receipts batch"]
    end
    D -. link .-> A
    D -. link .-> B
    D -. link .-> C
```

The producer code does not change. Only the consumer does:

```python
from opentelemetry.context import Context
from opentelemetry.trace import Link

def take_batch(q, size):                    # assumes a single worker
    batch = [q.get()]                       # wait for at least one
    while len(batch) < size and not q.empty():
        batch.append(q.get())
    return batch

def batch_worker():
    while True:
        batch = take_batch(jobs, 3)
        links = []
        for message in batch:
            ctx = propagate.extract(message["metadata"])
            span_context = trace.get_current_span(ctx).get_span_context()
            if span_context.is_valid:       # skip messages with no context
                links.append(Link(span_context))
        with tracer.start_as_current_span(
                "process receipts batch",
                context=Context(),          # empty: start a clean trace
                links=links,
                kind=SpanKind.CONSUMER) as span:
            span.set_attribute("messaging.batch.message_count", len(batch))
            send_bulk_email([m["body"]["order_id"] for m in batch])
        for _ in batch:
            jobs.task_done()
```

The link is stored on the batch span and points back to each producer. How easily you can navigate from a request's trace forward to the batch depends on your trace viewer.

---

### Faded Example

A thumbnail service uses a database table named `jobs` as its queue. A separate process *polls* it, meaning it checks repeatedly for new rows. `db.insert` and `db.claim_next` are made-up helpers. `json.dumps` turns a map into text, and `json.loads` reverses that.

Because old and new code will run together, the schema is expanded first with a column that may be empty:

```sql
ALTER TABLE jobs ADD COLUMN trace_metadata TEXT;
```

> [!question] Fill in blanks 1 to 5
>
> 
>
```python
def request_thumbnail(photo_id):                 # web service
    with tracer.start_as_current_span("send thumbnails", kind=SpanKind.PRODUCER):
        metadata = {}
        ____1____
        db.insert("jobs", photo_id=photo_id, trace_metadata=____2____)

def poll_once():                                 # worker process
    row = db.claim_next("jobs")
    if row is None:
        return
    metadata = ____3____          # rows written by old code hold nothing
    parent = ____4____
    with tracer.start_as_current_span("process thumbnails", ____5____,
                                      kind=SpanKind.CONSUMER):
        make_thumbnail(row.photo_id)
```

> [!check]- Answer & Why
>
> 1. `propagate.inject(metadata)`. It sits inside the producer span, so that span's ID is what gets written.
> 2. `json.dumps(metadata)`. A text column cannot hold a map directly. The row is now your message, and this column is its metadata.
> 3. `json.loads(row.trace_metadata or "{}")`. Old rows have an empty column, and without the fallback `json.loads` would crash on them.
> 4. `propagate.extract(metadata)`. With no `traceparent`, this yields an empty context, so the span starts a new trace. That is acceptable for old rows.
> 5. `context=parent`. Without it, the extracted value is never used.
>
> **Why auto-instrumentation is not enough:** database instrumentation can record the insert and the query as spans, but it does not know that your row is a message or which column should carry context.

---

### Boundary Conditions & Failure Modes

| What goes wrong | Cause | What to do |
| --- | --- | --- |
| Metadata is empty | No current span at inject time, or the SDK is not configured | Inject inside a span; configure tracing at startup |
| Consumer attaches to the request span, not the send span | Injected before the producer span started | Move inject inside the producer span |
| Trace breaks after a forwarding step | The forwarder copied only the body | A pure forwarder copies metadata unchanged |
| A middle worker is missing from the chain | It passed the old metadata along | Extract, start its own span, then inject fresh metadata |
| Many jobs pile into one trace | A long-lived worker inherited a request's context | Extract per item, or start from `Context()` when there is none |
| Batch has fewer links than messages | OpenTelemetry's default limit is 128 links per span | Cap batch size at 128, or raise `OTEL_SPAN_LINK_COUNT_LIMIT` |

**Two cases that look odd but are fine**

- **Redelivery or retry:** one producer span can have several consumer spans. Each is a real attempt, and seeing them helps you spot retry amplification.
- **Old messages during a rollout:** messages without metadata produce new traces until the old ones drain.

**A judgment call:** if work runs hours after the request, a parent relationship creates a very long-lived trace. A link from a new trace may be easier to read. [Inference]

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Threading instrumentation is enabled. For **A**, **B** and **C**, say whether the resulting span joins the `POST /checkout` trace. Explain each, then fix what is broken. `write_audit`, `render_invoice` and `send_sms` each record their own span.
>
> 
>
```python
ThreadingInstrumentor().instrument()
outbox = queue.Queue()

def sms_worker():
    while True:
        item = outbox.get()
        send_sms(item["order_id"])

threading.Thread(target=sms_worker, daemon=True).start()      # at boot

async def checkout(order_id):
    with tracer.start_as_current_span("POST /checkout"):
        asyncio.create_task(write_audit(order_id))                         # A
        loop = asyncio.get_running_loop()
        await loop.run_in_executor(None, render_invoice, order_id)         # B
        outbox.put({"order_id": order_id})                                 # C
```

> [!check]- Answer & Why
>
> - **A joins.** A new async task gets a copy of the current context at creation.
> - **B joins.** The default executor is a thread pool, and the instrumentation copies context at submit time. Without the instrumentation, B would be an orphan.
> - **C is an orphan.** The worker started at boot with no request context, and `put` is not a thread start or a pool submit. The item itself carries nothing.
>
> Fix for C, producer side (replaces the `put` line):
>
> 
>
```python
with tracer.start_as_current_span("send sms", kind=SpanKind.PRODUCER):
    metadata = {}
    propagate.inject(metadata)
    outbox.put({"order_id": order_id, "metadata": metadata})
```
>
> Consumer side (inside the loop):
>
> 
>
```python
item = outbox.get()
parent = propagate.extract(item["metadata"])
with tracer.start_as_current_span("process sms", context=parent,
                                  kind=SpanKind.CONSUMER):
    send_sms(item["order_id"])
```
>
> The span inside `send_sms` now has `process sms` as its parent, because that span is current in the worker.

> [!question] Transfer: a new situation  
> A web request saves an "export request" record. A *relay* copies records to another system, currently copying only the business fields. There, a program written in a **different language** collects 200 records every hour and writes one combined file.
>
> 1. What must each record carry, and when is it written?
> 2. What must the relay change?
> 3. What trace structure should the hourly program create?
> 4. What would silently go wrong with 200 records, using default settings?

> [!check]- Answer & Why
>
> 1. A `traceparent` value in a metadata field, injected while the request's producer span is current. It is a W3C standard, so the other language can read it.
> 2. It must copy the metadata field unchanged along with the business fields. Otherwise the context is lost in the middle, however correct both ends are.
> 3. One batch span in its own trace, with a link to each record's context. A single parent would wrongly assign the whole file to one request.
> 4. The default limit is 128 links, so 72 records would have no link and no error would be raised in your code. Use batches of 128 or fewer, or raise the limit.

---

### Retention Anchors

**Decision triggers**

- You see `put`, `publish`, `insert a job` or `submit`: ask where the pickup side gets the trace ID.
- One message leads to one unit of work: a parent relationship is a reasonable choice.
- Many messages lead to one unit of work: use span links.

**Invariants**

- Context follows the execution path. Across a queue, it travels only if the message carries it.
- Inject while the producer span is current. Extract, **then use** the result.
- Every hop must preserve or replace the metadata.

**Common error traps**

- Assuming auto-instrumentation covers your own queue.
- Extracting the context but not passing it to the new span.
- Trusting a trace because it looks connected, when a worker has inherited an old request's context.
- Reading a short, successful request trace as proof that all of the request's work succeeded.
