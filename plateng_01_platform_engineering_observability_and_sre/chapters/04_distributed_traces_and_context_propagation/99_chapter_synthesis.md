## Chapter 4 Synthesis: Distributed Traces and Context Propagation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["A request causes work"] --> SPAN["Each operation is recorded as a timed span"]
    SPAN --> HOP{"Where does the next piece of work run?"}

    HOP -- "Same execution path" --> CHILD["Open a child span"]
    HOP -- "HTTP, queue or another thread" --> PROP["Inject, carry, extract, then use the context"]

    CHILD --> TREE["Span tree: shared trace ID plus parent IDs"]
    PROP -- "One input, one unit of work" --> TREE
    PROP -- "Many inputs, one unit of work" --> LINK["Span links between traces"]
    PROP -- "Context lost or unused" --> SPLIT["Split trace"]
    PROP -- "Wrong or stale context" --> WRONG["Wrong parent or wrong trace"]

    TREE --> EXPORT["Spans end and the SDK exports them"]
    LINK --> EXPORT
    EXPORT --> COL["Collector: receivers, processors, exporters"]
    EXPORT -. "No SDK or span never ended" .-> MISS["Missing spans"]
    COL -. "Export queue overflows" .-> MISS

    COL --> SAMPLE{"Is the trace kept? Head decided at start, tail decides after waiting"}
    SAMPLE -- "No" --> NONE["No trace to open"]
    SAMPLE -- "Yes" --> STORE["Backend stores the trace"]

    METRIC["Metrics: how often and how slow"] -- "Exemplar trace ID" --> STORE
    STORE --> WATER["Waterfall: where the time went"]
    WATER -- "Trace ID" --> LOGS["Logs: why it happened"]
    LOGS --> FIX["Change something, then check many requests"]
```

The chain to remember: **context builds the tree, the pipeline and sampling decide whether you see it, and the waterfall and logs help you explain it.** A fault early in the chain limits what you can conclude later.

### Side-by-Side Discrimination Table

| Confusable pair | Use or read A when | Use or read B when | Failure if confused |
| --- | --- | --- | --- |
| **Trace ID** vs **span ID** | A: you need to group all work for one request | B: you need to name one operation, such as a parent | Copying the incoming header onward gives one trace with the wrong parent |
| **Extract** vs **inject** | A: work is arriving | B: work is leaving | A missing extract starts a new trace here. A missing inject splits the trace downstream |
| **Parent–child** vs **span link** | A: one operation directly causes this one | B: one operation relates to many inputs, often from different traces | A batch gets assigned to one request and the others seem unprocessed |
| **Split trace** vs **wrong parent** vs **orphan** | Split: a second trace ID appears | Wrong parent: same trace, wrong shape. Orphan: the named parent span is absent | You debug header transport when the fault is which span was current, or whether a span was exported |
| **Duration** vs **self time** vs **critical path** | Duration: how long one span took. Self time: the part no child covers | Critical path: which segments set the finish time | You speed up a long span that the request never waited on |
| **Gap** vs **network delay** | A gap: time that no span explains | Network delay: a cause you have evidence for | You blame the network for a pool wait or retry pause |
| **Head** vs **tail sampling** | Head: you need low cost and can accept losing rare failures | Tail: you need to keep traces based on errors or latency | Head sampling loses the failure. Tail sampling runs short of memory |
| **Span kind** vs **status** | Kind: the span's role (client, server, producer, consumer) | Status: whether that role's operation had an error | A server 4xx gets marked `Error` when it should stay `Unset` |
| **Metrics** vs **traces** vs **logs** | Metrics: how often, how bad | Traces: where. Logs: why | Error ratios get computed from a biased set of stored traces |

### Interleaved Practice Set

> [!question] 1. The slow checkout  
> A `POST /checkout` SERVER span runs from 0 to 500 ms. Its direct children are all CLIENT spans:
>
| Call | Start | End |
| --- | --- | --- |
| inventory | 20 ms | 180 ms |
| pricing | 20 ms | 300 ms |
| payment | 360 ms | 480 ms |
>
> Payment starts only after both inventory and pricing finish. The payment SERVER span runs from 370 to 470 ms and returns HTTP 402.
>
> 1. What is the root span's self time?
> 2. What is saved by making inventory 100 ms faster? By making pricing 150 ms faster, if other durations and pauses stay the same?
> 3. What status should each payment span have?
> 4. Does the 20 ms CLIENT minus SERVER difference prove network delay?

> [!check]- Answer & Why  
> **1. Self time is 100 ms.** Merge the children first: 20–300 (280 ms) plus 360–480 (120 ms) covers 400 ms. Then 500 − 400 = 100 ms.
>
| Critical path row | Time | Evidence |
| --- | --- | --- |
| Before the calls, 0–20 | 20 ms | Root self time, unexplained |
| Pricing, 20–300 | 280 ms | Pricing CLIENT span, the later of the parallel calls |
| Between calls, 300–360 | 60 ms | Root self time, unexplained |
| Payment, 360–480 | 120 ms | Payment CLIENT span |
| After payment, 480–500 | 20 ms | Root self time, unexplained |
| **Total** | **500 ms** | Matches the root duration |
>
> **2. Inventory saves 0 ms**, because it is not on the critical path. **Pricing saves 120 ms, not 150 ms.** Pricing would end at 150 ms, but inventory still ends at 180 ms. Inventory now sets the finish of the parallel step, so it moves from 300 to 180 ms.
>
> **3.** The CLIENT span should be `Error`. The SERVER span stays `Unset`, because a 4xx is not by itself a server-side error.
>
> **4. No.** The server span leaves 10 ms uncovered on each side. That could include network travel, connection waiting or other uninstrumented work. Clock differences between hosts can also distort the split.

> [!question] 2. The missing email  
> `POST /orders` succeeds in 80 ms. The customer gets no email, and the worker's spans are in a different trace. There is no queue auto-instrumentation, and `publish` serializes the headers immediately.
>
> 
>
```python
# producer
with tracer.start_as_current_span("publish order", kind=SpanKind.PRODUCER):
    headers = {}
    queue.publish(body, headers=headers)
    inject(headers)

# worker
ctx = extract(msg.headers)
with tracer.start_as_current_span("process order", kind=SpanKind.CONSUMER):
    send_email(msg.body)
```
>
> Find every propagation fault. Would fixing only one of them join the trace? What does the successful 80 ms request tell you about the email?

> [!check]- Answer & Why  
> There are two faults.
>
> 1. **Inject happens after publish.** The message leaves with no trace context. Call `inject(headers)` before `publish`, while the producer span is current.
> 2. **The extracted context is never used.** Pass it in: `start_as_current_span("process order", context=ctx, kind=SpanKind.CONSUMER)`.
>
> **Fixing only one is not enough.** With only the first fix, the header arrives but the worker ignores it. With only the second, the worker uses a context that holds nothing from the producer.
>
> **The 80 ms success says nothing about email delivery.** It shows that the HTTP request succeeded. The worker's outcome needs its own spans and logs. Joining the trace restores visibility, but it does not by itself make the email send.

> [!question] 3. Keeping the evidence  
> In one hour a service handles 200,000 requests, and 400 fail. You compare two policies:
>
> - **A:** head sampling at 5%.
> - **B:** tail sampling that keeps every failed trace and 5% of successful ones, with a 10-second wait.
>
> 1. For one particular failed request, what is the chance its trace is kept under each?
> 2. Under B, what share of stored traces are failures? Is that the service's error ratio?
> 3. About how many traces are waiting for a decision at once? What if the wait becomes 30 seconds?
> 4. A trace was dropped. Can its trace ID still help?

> [!check]- Answer & Why  
> **1.** Under A, 5%. Under B, 100%, provided the failure is visible to the sampler before it decides and the spans arrive without being dropped.
>
> **2.** B stores 400 failures plus 5% of 199,600 successes, which is 9,980. The share is 400 ÷ 10,380, or **about 3.9%**. The real error ratio is 400 ÷ 200,000, or **0.2%**. The stored set was deliberately tilted toward failures, so take error ratios from metrics that count every request.
>
> **3.** The average arrival rate is about 55.6 traces per second. A 10-second wait holds **about 560 traces**, and a 30-second wait holds **about 1,670**. Traffic peaks need more room than these averages.
>
> **4. Yes, if the logs were kept.** Searching logs by trace ID can still find the request's events. Sampling a trace away does not have to remove its logs.

> [!question] 4. The quiet dependency  
> Service A calls service B, and B calls service C. A and B each make **up to 3 attempts** per call. B runs its call to C through a Python `ThreadPoolExecutor`, with no threading instrumentation:
>
> 
>
```python
future = pool.submit(call_c, order)
```
>
> `call_c` creates a CLIENT span and injects its context. Every attempt at every layer fails.
>
> 1. How many calls reach C?
> 2. What will A's trace show about C?
> 3. How do you fix the trace, and is that enough?

> [!check]- Answer & Why  
> **1. Nine.** B receives 3 attempts and makes 3 calls to C for each one.
>
> **2. Nothing.** The pool thread does not receive the caller's context, so each C CLIENT span starts a new trace. A's trace shows A's three attempts and B's three SERVER spans. The nine calls to C sit in nine other traces. B's time spent waiting appears as unexplained self time.
>
> **3.** Capture the context at submit time, attach it in the worker, and detach it afterward:
>
> 
>
```python
def with_context(ctx, fn, *args):
    token = context.attach(ctx)
    try:
        return fn(*args)
    finally:
        context.detach(token)

future = pool.submit(with_context, context.get_current(), call_c, order)
```
>
> Detaching stops a reused thread from keeping an old request's context.
>
> **The trace fix does not reduce the load.** It only makes the multiplication visible. Retrying at one layer, with a limit and backoff, addresses the load itself.

### Novel Transfer Challenge

> [!question] The parcel locker texts  
> When a courier scans a parcel into a locker, an API publishes a message and replies in 90 ms. A long-running worker collects up to 50 messages and sends their text messages in **one** call to an SMS provider.
>
> Each message carries a valid `traceparent`. However:
>
> - At startup, the worker extracted context from the first message and left it attached. One trace now holds hours of worker spans.
> - Other scan traces stop at the publish span.
> - In the evening, customers wait about 40 seconds for a text.
> - Tail sampling keeps errors and 2% of other traces, deciding after 10 seconds.
>
> Answer these:
>
> 1. Explain the first two symptoms.
> 2. What trace structure should the worker create?
> 3. How would you measure the time from scan to SMS?
> 4. After your fix, a failed batch trace is kept, but a linked scan trace will not open. Why? Would a 60-second sampling wait solve it?

> [!check]- Answer & Why  
> **1. The worker reuses one stale context.** Every batch span inherits the first scan's trace ID. The other messages' headers are never used, so nothing connects their traces to the processing.
>
> **2. One new trace per batch, linked to each message's producer span.** A batch has many causes, so choosing one as the parent would misrepresent the rest.
>
> 
>
```python
links = []
for msg in batch:
    ctx = extract(msg.headers)
    sc = trace.get_current_span(ctx).get_span_context()
    if sc.is_valid:
        links.append(Link(sc))

with tracer.start_as_current_span(
    "send sms batch",
    context=Context(),  # empty context: start a new root
    kind=SpanKind.CONSUMER,
    links=links,
):
    send_batch(batch)  # creates a child CLIENT span
```
>
> Remove the startup attach as well.
>
> **3. Measure across the queue explicitly.** The 90 ms request span ends long before the text is sent. Put an enqueue timestamp in each message, and record the elapsed time when the provider accepts the send. A histogram of that value shows how common the delay is, and exemplars can lead to sampled batch traces. This measures time until the provider accepts, not until the phone receives. Timestamps from different hosts also depend on reasonably synchronized clocks.
>
> The 40 seconds is not yet explained. It could be queue wait, batch formation, worker backlog or a slow provider. Separate these with timestamps or spans before choosing a fix.
>
> **4. The scan trace was judged on its own.** It succeeded quickly, so it had only the 2% chance of being kept. The batch is a **different trace**, and its failure does not change the decision for the linked ones. **Waiting 60 seconds would not help** under this per-trace policy, and it would hold more traces in memory.
>
> Practical options are to log each message ID and originating trace ID with the batch outcome, or to keep a higher share of scan traces. Logs preserve the path to the evidence even when a linked trace is gone.
