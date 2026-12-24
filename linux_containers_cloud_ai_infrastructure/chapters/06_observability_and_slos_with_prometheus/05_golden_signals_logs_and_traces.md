## Golden Signals, Logs, and Traces

### Advance Organizer

You can already make a service expose numbers and have Prometheus collect them. This unit answers the next two questions: **which numbers matter**, and **what to look at when numbers alone cannot explain a problem**.

| Already covered | One-sentence refresher |
| --- | --- |
| Instrumenting your service | Your code counts and times its own work, and Prometheus pulls those numbers. |
| Percentiles and histograms | A p99 latency of 2 s means 99% of requests took 2 s or less. |
| Diagnosing a broken workload | You narrowed a fault using object status, events, and container logs. |

**Telemetry** means data that a running system reports about itself. This unit uses three types: metrics (which you know), structured logs, and distributed traces.

**Running example.** An online shop has a `checkout` service. To complete an order, it calls an `inventory` service, which uses a database, and then a `payment` service.

> [!question] Entry Prediction  
> It is 02:00. The only thing you know is that the `checkout` containers are using 95% of their CPU limit.
>
> 1. Are users suffering: yes, no, or cannot tell?
> 2. Later, some checkouts take 2 seconds longer than normal. What record would show you **where** those 2 seconds went?
>
> Write down your answers before reading on.

> [!check]- Answer & Why
>
> 1. **Cannot tell.** CPU use describes how busy a resource is. It does not say how long users waited or whether their requests failed.
> 2. **A record of one slow request with a time for each step.** A CPU graph mixes all requests together, and separate log lines do not automatically show which lines belong to the same request. This record is called a *trace*.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A coffee stall

You own a coffee stall and can watch only four things:

| At the stall | Signal name | For `checkout` |
| --- | --- | --- |
| How long a customer waits for a drink | **Latency** | Time to answer a request |
| How many customers order each minute | **Traffic** | Requests per second |
| How many orders come out wrong or not at all | **Errors** | Fraction of requests that fail |
| How full the espresso machine is, and how long the queue for it is | **Saturation** | How full the scarcest resource is, and how much work is waiting for it |

These are the four **golden signals**. The first three describe what customers get. Saturation describes the thing that is running out.

A barista who is busy all morning, with no queue and fast drinks, is not a problem.

#### Step 2: Worked example, computing the four signals

You have two readings of the request counter for `checkout`, taken 300 seconds apart.

| Counter | 14:00 | 14:05 |
| --- | --- | --- |
| All requests | 120,000 | 150,000 |
| Requests with a 5xx status (server-side failure) | 60 | 210 |

**Traffic.** A counter only goes up, so use its increase divided by the time.

$$
\text{traffic}=\frac{150000-120000}{300}=100\text{ requests/s}
$$

**Errors.** Compute failures per second, then divide by all requests per second. A ratio stays meaningful when traffic changes.

$$
\text{error ratio}=\frac{(210-60)/300}{100}=\frac{0.5}{100}=0.5\%
$$

**Latency.** A counter cannot give this. You read the histogram and estimate the p99. Suppose it is 2.4 s, when it is usually 0.3 s.

**Saturation.** `inventory` keeps a **connection pool**: a fixed set of already-open database connections that requests borrow and then return. Suppose 20 of 20 are in use and 35 requests are waiting for one.

The same four in PromQL (`=~"5.."` means "status matches 5 followed by any two characters"):

```promql
# Latency (p99)
histogram_quantile(0.99, sum by (le) (
  rate(http_request_duration_seconds_bucket{service="checkout"}[5m])))

# Traffic
sum(rate(http_requests_total{service="checkout"}[5m]))

# Errors (ratio)
sum(rate(http_requests_total{service="checkout",status=~"5.."}[5m]))
  / sum(rate(http_requests_total{service="checkout"}[5m]))

# Saturation (a gauge that your own code must expose)
db_pool_requests_waiting{service="inventory"}
```

**What this tells you:** users are waiting far longer than usual, traffic and failures can be measured, and work is queuing for database connections. It does **not** yet prove that the queue causes the slow checkouts.

#### Step 3: Structured logs, "what happened here?"

A metric says *how many*. A log records *one event*. Compare two records of the same event:

```text
Free text:   inventory was slow getting a db connection for order 8812 (200ms)
```

```json
{"level": "warn", "service": "inventory", "message": "slow wait for database connection", "order_id": 8812, "waited_ms": 200, "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"}
```

A **structured log** writes each event as named fields, commonly one JSON object per line. A program can then ask "show every record where `waited_ms` is over 100" without guessing how a sentence was worded. `level` states how serious the event is (`info`, `warn`, `error`).

Your service still writes to standard output, as before. Only the shape of each line changes.

Two cautions:

- **Never log passwords, access keys, or card numbers.** Logs are copied and read widely, for the same reason you keep secrets out of image layers.
- **Do not turn `order_id` into a metric label.** Each new label value creates a new time series, so millions of orders would create millions of series. Put unique identifiers in logs and traces.

#### Step 4: Distributed traces, "where did the time go?"

A **distributed trace** is the record of one request's path through several services.

- Each timed operation is a **span**: a name, a start time, a duration, its own span ID, and the ID of its parent span.
- All spans from one request share one **trace ID**.

Here is one slow checkout. Indentation in the labels shows which span is inside which.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 730 240" role="img" aria-label="Trace waterfall for one slow checkout (svg_diagram)">  
<rect x="0" y="0" width="730" height="240" fill="`#ffffff`" />  
<text x="10" y="20" font-family="sans-serif" font-size="13" font-weight="bold" fill="`#111111`">One slow checkout, 2400 ms (svg_diagram)</text>  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="10" y="55">checkout: POST /checkout 2400</text>  
<text x="22" y="85">inventory: reserve stock 2200</text>  
<text x="34" y="115">wait for DB connection 2000</text>  
<text x="34" y="145">database query 180</text>  
<text x="22" y="175">payment: charge card 150</text>  
</g>  
<rect x="220" y="43" width="480" height="16" fill="`#64748b`" />  
<rect x="224" y="73" width="440" height="16" fill="`#2563eb`" />  
<rect x="226" y="103" width="400" height="16" fill="`#dc2626`" />  
<rect x="626" y="133" width="36" height="16" fill="`#2563eb`" />  
<rect x="666" y="163" width="30" height="16" fill="`#059669`" />  
<line x1="220" y1="195" x2="700" y2="195" stroke="`#111111`" />  
<g font-family="sans-serif" font-size="11" fill="`#111111`" text-anchor="middle">  
<text x="220" y="212">0 ms</text>  
<text x="340" y="212">600</text>  
<text x="460" y="212">1200</text>  
<text x="580" y="212">1800</text>  
<text x="700" y="212">2400</text>  
</g>  
</svg>

**Read it in this order, and here is why:**

1. Start at the top span. It is what the user experienced: 2400 ms.
2. Follow the longest child. `reserve stock` took 2200 ms, so payment (150 ms) cannot be the main cause.
3. Go one level deeper. The wait for a connection took 2000 ms, while the query itself took 180 ms.
4. Check the parent's own time, meaning time not covered by any child. For `reserve stock` it is $2200-2000-180=20$ ms.

So this request was slow because it **waited for a connection**, not because the query ran slowly. That agrees with the 35 waiting requests in Step 2.

This subtraction works when child spans run one after another. If children run at the same time, their bars overlap and adding their durations counts some time twice.

#### Step 5: Run it yourself

The spans join up because each caller passes its trace ID and span ID to the service it calls. This is **context propagation**. Over HTTP it commonly travels in a header named `traceparent`, defined by the W3C Trace Context standard:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version - trace ID (32 hex) - caller's span ID (16 hex) - flags
```

("Hex" digits are 0 to 9 and a to f.)

Save this as `trace_demo.py` in your lab VM and run `python3 trace_demo.py`. It imitates the services as functions in one program, with a dictionary standing in for HTTP headers.

```python
import json, time, uuid

def log(service, level, message, trace_id, **fields):
    record = {"time": time.strftime("%H:%M:%S"), "service": service,
              "level": level, "message": message, "trace_id": trace_id, **fields}
    print(json.dumps(record))

def span(service, name, incoming, work):
    if "traceparent" in incoming:          # continue the caller's trace
        _, trace_id, parent_id, _ = incoming["traceparent"].split("-")
    else:                                  # no caller: start a new trace
        trace_id, parent_id = uuid.uuid4().hex, None
    span_id = uuid.uuid4().hex[:16]
    outgoing = {"traceparent": f"00-{trace_id}-{span_id}-01"}
    start = time.perf_counter()
    work(outgoing, trace_id)
    ms = round((time.perf_counter() - start) * 1000)
    log(service, "info", "span finished", trace_id,
        span=name, span_id=span_id, parent_id=parent_id, duration_ms=ms)

def wait_for_connection(headers, trace_id):
    time.sleep(0.20)                       # pretend the pool is full
    log("inventory", "warn", "slow wait for database connection", trace_id, waited_ms=200)

def reserve_stock(headers, trace_id):
    span("inventory", "wait for db connection", headers, wait_for_connection)

def charge_card(headers, trace_id):
    time.sleep(0.05)

def checkout(headers, trace_id):
    span("inventory", "reserve stock", headers, reserve_stock)
    span("payment", "charge card", headers, charge_card)

span("checkout", "POST /checkout", {}, checkout)
```

Sample output, with IDs shortened and some fields removed. Your IDs and exact durations will differ.

```text
inventory  warn  slow wait for database connection  trace=9456  waited_ms=200
inventory  span  wait for db connection   id=8a73  parent=43d4  201 ms
inventory  span  reserve stock            id=43d4  parent=28eb  201 ms
payment    span  charge card              id=4757  parent=28eb   50 ms
checkout   span  POST /checkout           id=28eb  parent=null  251 ms
```

Children print first because a span is written when it **finishes**. The `parent` values, not the print order, rebuild the tree.

In real services, a library such as OpenTelemetry creates spans and passes the header, and a trace storage tool such as Jaeger or Grafana Tempo draws the chart.

> [!question] Faded Example: complete the reasoning  
> In `checkout`, change the payment line so that it passes `{}` (no headers):
>
> `span("payment", "charge card", {}, charge_card)`
>
> Predict for the `charge card` span: (a) its `trace_id`, (b) its `parent_id`, (c) what the trace chart for this checkout shows. Then run it.

> [!check]- Answer & Why  
> (a) A **new** trace ID. (b) `null`. (c) The checkout trace has **no payment span**, and payment appears as a separate one-span trace.
>
> **Why:** the payment code learns which request it belongs to only from what it receives. With no `traceparent`, it starts over. The missing 50 ms then looks like checkout's own time. A gap in a trace can mean missing instrumentation, not slow code.

#### Step 6: The general rule

```mermaid
flowchart TD
    Q[Question during an incident] --> A{What do you need to know?}
    A -->|How much, how often, since when| M[Metrics: golden signals]
    A -->|Which step of a request was slow or failed| T[Distributed traces]
    A -->|What exactly happened at that step| L[Structured logs]
    M -->|Narrow by time and service| T
    T -->|Search by trace ID| L
```

| Telemetry | Unit of record | Best question | Weak at |
| --- | --- | --- | --- |
| Metrics | A number over time | Is it bad, how bad, since when? | Explaining one request |
| Traces | One request's spans | Where in the path? | Trends, unless many traces are summarized |
| Logs | One event | What happened, with what details? | Totals and timing across services without extra processing |

**Invariant rule:** first measure what users experience (latency, traffic, errors) and what is running out (saturation). Then use traces to find the place and logs to find the detail.

This is a usual order, not a law. If a container is crashing at startup, go straight to its previous logs, as you did when diagnosing broken workloads.

---

### First-Principles Mechanism & Misconceptions

#### Why three types?

Each one keeps different information and throws the rest away.

- A **metric** adds many events into a few numbers. Storage stays small as traffic grows, provided the number of label combinations stays bounded. The identity of each request is lost.
- A **log** keeps details of an event. Storage grows with the number of events.
- A **trace** keeps the parent-child links between operations. Because storing every trace can be costly, systems often keep only a sample (a chosen fraction).

#### Misconception 1: "High CPU means users are suffering"

**Predict:** a service runs at 95% of its CPU limit. Should you wake someone?

**Refute:** if p99 latency and errors are normal and no work is piling up, users are getting what they need. The reverse also happens: in Step 2, checkout could be taking 2.4 s with CPU at 30%, because requests are *waiting*, and waiting uses almost no CPU.

**Repair:** CPU use is a clue about a resource. Check latency and errors for harm, then check whether work is waiting. For containers, **throttling** (the kernel pausing a process that used up its `cpu.max` quota) is a more direct sign of CPU shortage than average use.

High CPU **does** matter when latency rises with it, throttling appears, or a queue grows.

#### Misconception 2: "More dashboards mean better observability"

**Observability** here means being able to work out what a system is doing from its telemetry.

**Predict:** Team A has 40 screens of graphs. Team B has one screen with four signals per service, plus traces and logs that share a trace ID. A new failure appears. Who finds it sooner?

**Refute:** graphs only redisplay data that someone already collected. If no span or log field records the wait for a connection, 40 screens cannot reveal it, and unrelated graphs that wiggle at the same time can mislead you. `[Inference]` Team B is likely to be faster, though this depends on the failure and on the people.

**Repair:** for every graph, name the question it answers. If you cannot, remove it from the incident screen. Add telemetry when a real question has no answer.

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| Nightly backup or other batch job | Nobody waits on each request. Watch whether it finished, how long it took, and how old the last good result is. |
| Failures that return quickly | Measure latency of successes and failures separately, or fast errors make latency look better. |
| Status 200 with wrong content | The status-code error ratio misses it. Your code must check the result and count it. |
| 4xx statuses | These usually mean a bad request from the caller. Track them separately, but a sudden rise after your own release can be your bug. |
| Very little traffic | One failure out of 2 requests reads as 50%. Look at the counts too. |
| Sampled traces | The exact request a user complains about may not have been kept. |

---

### Contrasting Cases

Assume normal values are p99 = 0.3 s, 100 requests/s, and 0.1% errors.

| Case | Latency (p99) | Traffic | Errors | Saturation | Reading | Look next at |
| --- | --- | --- | --- | --- | --- | --- |
| **A. Full pool** | 2.4 s | 100/s | 0.5% | 35 waiting for a connection | Users wait in a queue | Traces, then logs for who holds connections |
| **B. Wrong database password after a release** | 0.02 s | 100/s | 40% | Low | **Faster but broken**: failures return early | Error logs, filtered by `level` |
| **C. Requests not arriving** | No data | 0/s | No data | Low | A quiet service is not a healthy one | The path into it: DNS, Service, Gateway, the callers |
| **Non-example: thumbnail batch job at 95% CPU** | Each job finishes on time | Steady | 0% | Queue not growing | Busy, **not** an incident | Nothing urgent |

Case B shows why you read the signals together. Latency alone would look like an improvement.

---

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Name the four golden signals. Then explain how spans produced by three separate services end up in one tree.

> [!check]- Answer & Why  
> **Latency, traffic, errors, saturation.**
>
> The first service creates a trace ID and a span ID. On each call it passes the trace ID and its own span ID, for example in `traceparent`. The receiver keeps the trace ID, records the received span ID as its **parent**, and creates a new span ID. A trace tool groups spans by trace ID and links them by parent ID.
>
> If one service fails to pass the header on, the tree breaks there.

> [!question] 2. Discrimination  
> Pick metrics, traces, or logs as the first place to look.
>
> - (a) Has the error ratio been rising since the 14:00 release?
> - (b) Which of five services adds the delay to slow requests?
> - (c) What message did the database return when order 8812 failed?
> - (d) Is the number of requests waiting for a worker growing?

> [!check]- Answer & Why
>
> - (a) **Metrics.** It is a trend across many requests.
> - (b) **Traces.** They time each step of the same request.
> - (c) **Logs.** It is the detail of one event.
> - (d) **Metrics**, using a gauge. It is a saturation value that changes over time.

> [!question] 3. Novel transfer  
> A `search` service is reported slow. Over the last 10 minutes (600 s):
>
| Data | Value |
| --- | --- |
| Request counter | 48,000 → 66,000 |
| 5xx counter | 90 → 450 |
| p99 latency | 1.2 s (usually 0.2 s) |
| Average CPU | 40% of limit |
| Increase in CPU scheduling periods | 3,000 |
| Increase in **throttled** periods | 1,800 |
>
> One slow trace: `search` 1200 ms, with children `index lookup` 40 ms and then `rank results` 1100 ms.
>
> Compute traffic, error ratio, throttled fraction, and the `search` span's own time. State your leading explanation and what would test it.

> [!check]- Answer & Why
>
> - Traffic: $(66000-48000)/600=30$ requests/s
> - Errors: $(450-90)/(66000-48000)=360/18000=2\%$
> - Throttled fraction: $1800/3000=60\%$
> - Own time: $1200-40-1100=60$ ms
>
> **Leading explanation:** `rank results` is where the time goes, and CPU throttling is a likely reason. The 40% average hides short bursts that use up the quota within one period, after which the process is paused until the next.
>
> **This is not yet proof.** The trace shows *where*, and the throttling count shows a shortage in the same window. To test it, raise or remove the CPU limit in a test copy under similar load and see whether ranking time and throttling both fall. Also read `search` logs for those trace IDs: the logs may show another cause, such as an unusually large result set. The logs should also be checked for the cause of the 2% errors, which slowness alone does not explain.

> [!question] 4. Spiral link: diagnosing and instrumenting  
> All `inventory` pods are `Running` and `Ready`, with no restarts and no warning events. Checkouts are still slow because of connection waits.
>
> Why did your Kubernetes checks miss this? What would you add to the service: name one item each for a gauge, a histogram, and a log.

> [!check]- Answer & Why  
> Object status, events, and probes report whether containers run and pass the checks you configured. A readiness probe that succeeds does not show how long real requests wait.
>
> Add, for example:
>
> - **Gauge:** requests currently waiting for a connection. It goes up and down.
> - **Histogram:** time spent waiting for a connection, so you can estimate its percentiles.
> - **Structured log:** a `warn` record when a wait exceeds a chosen limit, with `waited_ms` and `trace_id`.
>
> **Why all three:** the gauge shows the queue, the histogram shows how bad the waits are, and the log ties one wait to one request.

---

### Retention Anchors

**Primitives**

- **Latency:** how long requests take.
- **Traffic:** how much is being asked.
- **Errors:** how many fail, as a ratio and a count.
- **Saturation:** how full the limiting resource is, and what is waiting.
- **Structured log:** one event as named fields.
- **Trace:** one request's spans, joined by a trace ID and parent IDs.

**Causal edges**

- Full resource → work queues → latency rises → timeouts may turn into errors.
- Fast failures → latency can *fall* while users are worse off.
- Header passed on → spans join. Header dropped → trace breaks.
- Metrics say *that* something is wrong, traces say *where*, and logs say *what happened*.

**Refuted**

- "High CPU means users suffer." Check user-facing signals and waiting work.
- "More dashboards mean better observability." What matters is whether your telemetry can answer the question.
