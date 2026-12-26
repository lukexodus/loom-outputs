## OpenTelemetry Semantics: Spans, Attributes and the Collector

### Advance Organizer

**Where you are.** You can read a span tree, and you know how a trace crosses the network. **Refresher:** in context propagation, the caller *injects* its trace ID and span ID into the `traceparent` header, and the callee *extracts* them so that its span joins the same trace.

**The problem.** Suppose one team records the response code as `status`, another as `code` and a third as `http_status`. A query for server errors now silently misses two services. Changing tracing vendors would also mean rewriting every handler.

**OpenTelemetry** (often shortened to **OTel**) addresses this. It is a shared, vendor-neutral standard for *producing and moving* telemetry, meaning the data your software reports about itself.

| Term | Plain meaning |
| --- | --- |
| Instrument | Add code that records what the program does |
| Vendor-neutral | Not tied to one company's product |
| API | The functions your code calls to describe work |
| SDK | The library behind those functions that collects and sends the data |
| Backend | The system that stores telemetry and lets you query and graph it |
| OTLP | OpenTelemetry Protocol, the standard format for sending telemetry |

In chapter 2 you wrote one **canonical event** per request. A server span is a close relative: one record per request, plus a standard envelope (trace ID, span ID, parent, start, end) and standard field names.

---

> [!question] Entry Prediction  
> Your handler creates a span using only the OpenTelemetry **API** package. You never set up the SDK. A Collector (a separate telemetry-forwarding program) is running correctly on the same machine. You send one request.
>
> 1. What reaches the Collector: the span, a partial span, or nothing?
> 2. With the SDK now set up, the handler returns **404 Not Found**. Should the server span be marked as an error?
>
> Write down both answers and your reason for each.

> [!check]- Answer & Why
>
> 1. **Nothing, and no error is raised.** The API alone creates non-recording spans: placeholders that accept your calls and discard them. A running Collector cannot pull data out of your process. Something inside the process must send it.
> 2. **No.** By convention, a server that correctly answers "that does not exist" has not failed. The status code is still recorded as a field, so you can count 404s.

---

### Concrete-to-Abstract Model

#### Concrete: the failures that vanish

`orders-api` is timing out. This handler was instrumented by hand:

```python
span = tracer.start_span("GET /orders/{order_id}")
order = load_order(order_id)   # raises TimeoutError
span.end()                     # never reached
```

You search the traces and find only successful, fast requests. A span is sent only **after it ends**. When the exception skips `span.end()`, that span is never exported. The requests you most need are the ones missing.

#### Concept 1: tracer and span lifecycle

A **tracer** is the object that creates spans. You give it a name that identifies the piece of code doing the instrumenting, such as `orders-api.handlers`.

A span then moves through a fixed life: **start → record details → end → wait in a queue → export**.

In Python, `with tracer.start_as_current_span(...) as span:` handles the ending for you. A `with` block runs its cleanup however you leave it: normal completion, `return` or exception. It also marks this span as the one currently in progress.

```mermaid
flowchart LR
  subgraph APP["Your service process"]
    H["Handler calls API"] --> S["Span started<br/>(SDK records it)"]
    S -->|"end()"| Q["Bounded in-memory queue<br/>(batch span processor)"]
    S -.->|"never ended"| X1["Never exported"]
    Q --> E["OTLP exporter"]
    Q -.->|"queue full or process killed"| X2["Lost"]
  end
  subgraph COL["Collector process"]
    R["Receiver"] --> P["Processors"] --> CE["Exporters"]
  end
  E -->|"OTLP"| R
  CE --> B["Backend: stores, queries, graphs"]
  CE --> D["Debug output in terminal"]
```

**Invariant:** a span reaches a backend only if it was **recorded** by an SDK, **ended**, **survived** every queue, and was **routed** there by a pipeline.

#### Concept 2: semantic-convention attributes

An **attribute** is a key-value field on a span. **Semantic conventions** are OpenTelemetry's published dictionary of what to call common fields and what values they hold. For an HTTP server span, the main ones are:

| Attribute | Example | Include it |
| --- | --- | --- |
| `http.request.method` | `GET` | Always |
| `url.path` | `/orders/A17` | Always |
| `url.scheme` | `http` | Always |
| `http.route` | `/orders/{order_id}` | When the route template is known |
| `http.response.status_code` | `503` | When a response was sent |
| `error.type` | `TimeoutError` or `500` | When the request failed |

Three rules make these useful:

- **The span name stays low-cardinality.** Use method plus route, `GET /orders/{order_id}`, so that all order lookups group together.
- **Specific values go in attributes.** `url.path` and your own `app.order.id` may be high-cardinality. A span is an individual event, not a metric label that creates a new time series.
- **Your own fields get a prefix** such as `app.`, so they do not collide with standard names. Sensitive-field exclusion still applies.

A **resource attribute** describes the process that produced the telemetry. The important one is `service.name`. You set it once, and it is attached to every span.

#### Concept 3: span kind and status

**Kind** says what role the span plays at a boundary.

| Kind | Use it for |
| --- | --- |
| `SERVER` | Handling an incoming request |
| `CLIENT` | Making an outgoing request and waiting for the answer |
| `INTERNAL` | Work inside the process (the default) |
| `PRODUCER`, `CONSUMER` | Sending and receiving through queues (next unit) |

**Status** is `Unset`, `Error` or `Ok`. `Unset` means "no error reported", so routine successes stay `Unset`. `Ok` is for a developer's deliberate declaration of success.

The stable HTTP conventions leave 1xx to 3xx responses unset unless something else went wrong. A 4xx stays unset on a server span but should be an error on a client span, and a 5xx should be an error. [opentelemetry](https://www.opentelemetry.io/docs/specs/semconv/http/http-spans/)

| Response | `SERVER` span | `CLIENT` span |
| --- | --- | --- |
| 200 | Unset | Unset |
| 404 or 429 | Unset | Error |
| 500 or 503 | Error | Error |

The asymmetry follows from whose operation failed. The server rejected a request on purpose and did its job. The caller did not get what it asked for.

#### Concept 4: exporter and Collector

An **exporter** is the component that sends telemetry somewhere else. In your service, a **batch span processor** holds ended spans in a queue and hands groups of them to the exporter in the background. The request does not wait for delivery.

The **Collector** is a separate program with a three-stage **pipeline**: **receivers** take data in, **processors** change or protect it, and **exporters** send it on. Changing backends then means changing Collector configuration, while handler code stays the same.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: instrument one endpoint

The code and configuration here were run with OpenTelemetry Python 1.46.2 and Collector 0.167.0.

```plaintext
pip install opentelemetry-api opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
```

**Part A: the handler (API only)**

```python
from opentelemetry import trace
from opentelemetry.trace import SpanKind, StatusCode

tracer = trace.get_tracer("orders-api.handlers")            # 1
ORDERS = {"A17": {"total": 40}}

def load_order(order_id):
    if order_id == "SLOW":
        raise TimeoutError("database did not answer")
    if order_id == "BUG":
        raise KeyError("oops")
    return ORDERS.get(order_id)

def get_order(order_id):
    with tracer.start_as_current_span(                      # 2
        "GET /orders/{order_id}",
        kind=SpanKind.SERVER,
        attributes={                                        # 3
            "http.request.method": "GET",
            "http.route": "/orders/{order_id}",
            "url.path": f"/orders/{order_id}",
            "url.scheme": "http",
        },
    ) as span:
        span.set_attribute("app.order.id", order_id)
        order = None
        try:
            order = load_order(order_id)
            code = 200 if order else 404
        except TimeoutError:
            code = 503
            span.set_attribute("error.type", "TimeoutError")  # 4
        span.set_attribute("http.response.status_code", code)
        if code >= 500:
            span.set_status(StatusCode.ERROR)               # 5
        return code, order                                  # 6
```

| Step | What it does | Why |
| --- | --- | --- |
| 1 | Gets a named tracer | You can tell which code produced a span |
| 2 | Uses `with`, a route-based name and `SERVER` | The span always ends and groups correctly |
| 3 | Sets the standard fields known at the start | They are present even if later code fails |
| 4 | Records the failure class | You can group failures by cause |
| 5 | Marks only 5xx as `Error` | A 404 is not a server failure |
| 6 | Returns inside the block | Leaving the block ends the span |

This plain function does not extract an incoming `traceparent`, so each span starts a new trace. In a real service, the web framework's instrumentation does the extraction.

**Part B: SDK setup (put it after the imports, run once at startup)**

```python
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

provider = TracerProvider(
    resource=Resource.create({"service.name": "orders-api"}))
provider.add_span_processor(BatchSpanProcessor(
    OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")))
trace.set_tracer_provider(provider)

for order_id in ["A17", "ZZZ", "SLOW", "BUG"]:
    try:
        print(order_id, get_order(order_id))
    except KeyError as error:
        print(order_id, "raised", error)
```

Port 4318 is the usual port for OTLP over HTTP. Port 4317 is the usual port for OTLP over gRPC, another way of carrying the same data.

**Part C: the Collector**, saved as `collector.yaml`. YAML is a settings format in which indentation shows what belongs to what.

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: localhost:4318
processors:
  memory_limiter:          # refuse data before memory runs out
    check_interval: 1s
    limit_mib: 400
exporters:
  debug:                   # print to the terminal
    verbosity: detailed
  otlp_grpc:               # forward to the backend
    endpoint: tracestore.internal:4317
    sending_queue:
      batch:
        enabled: true
service:
  pipelines:
    traces:                # only what is listed here is used
      receivers: [otlp]
      processors: [memory_limiter]
      exporters: [debug, otlp_grpc]
```

`tracestore.internal` is a made-up backend address. Without a real one, the debug output still appears and the other exporter logs retries. Start the Collector with `otelcol --config=collector.yaml`, then run the Python file.

Older guides differ. The exporters once named `otlp` and `otlphttp` were renamed to `otlp_grpc` and `otlp_http`. The separate `batch` processor is deprecated, with removal planned for v0.177.0 (May 2027), and batching is now supported inside exporters. [maple](https://maple.dev/guides/opentelemetry-collector/)[opentelemetry](https://opentelemetry.io/blog/2026/collector-batching-migration/)

#### Predict what leaves, then check

> [!question] Predict before opening  
> For `A17`, `ZZZ`, `SLOW` and `BUG`, give each span's status and `http.response.status_code`. Look closely at `BUG`: its `KeyError` is not caught inside the handler.

> [!check]- Answer & Why
>
| Request | Status | Status code field | `error.type` | Why |
| --- | --- | --- | --- | --- |
| `A17` | Unset | 200 | absent | Routine success |
| `ZZZ` | Unset | 404 | absent | 4xx on a server span |
| `SLOW` | Error | 503 | `TimeoutError` | Caught and classified by your code |
| `BUG` | Error | **absent** | **absent** | The exception skipped steps 4 and 5 |
>
> For `BUG`, the Python `with` block still ends the span, sets `Error` and records the exception on it. It cannot guess your HTTP fields. A query for `status_code >= 500` would miss this request, so a real handler should catch unexpected errors, record `500` and `error.type`, and then respond.

An excerpt of the debug output for `SLOW`:

```plaintext
Resource attributes:
     -> service.name: Str(orders-api)
InstrumentationScope orders-api.handlers
    Name           : GET /orders/{order_id}
    Kind           : Server
    Status code    : Error
Attributes:
     -> url.path: Str(/orders/SLOW)
     -> error.type: Str(TimeoutError)
     -> http.response.status_code: Int(503)
```

#### Where telemetry can be lost

By default the batch span processor's queue holds 2048 spans. If the Collector stops responding and your service finishes 200 spans per second, the queue fills in roughly

$$
\frac{2048\ \text{spans}}{200\ \text{spans/s}} \approx 10\ \text{s}
$$

After that, spans are dropped. This is deliberate: a bounded queue loses telemetry instead of growing until the service is OOM-killed. A process that *is* killed also loses whatever was still waiting. An empty trace search therefore does not prove that no requests happened.

#### Faded practice 1: a second endpoint

> [!question] Fill the five blanks  
> `POST /orders` returns 201 on success, 409 if the cart was already ordered, and 503 if the payment service times out.
>
> 
>
```python
def create_order(cart_id):
    with tracer.start_as_current_span(
        "________",                          # (a) span name
        kind=________,                       # (b)
        attributes={"http.request.method": "POST",
                    "________": "/orders",   # (c) attribute key
                    "url.path": "/orders",
                    "url.scheme": "http"},
    ) as span:
        span.set_attribute("app.cart.id", cart_id)
        code = place_order(cart_id)          # returns 201, 409 or 503
        span.set_attribute("http.response.status_code", code)
        if ________:                         # (d)
            span.set_status(StatusCode.ERROR)
            span.set_attribute("error.type", ________)  # (e)
        return code
```

> [!check]- Answer & Why
>
> - **(a)** `POST /orders`: method plus route, with no cart ID.
> - **(b)** `SpanKind.SERVER`: this process is handling an incoming request.
> - **(c)** `http.route`: the standard key for the route template.
> - **(d)** `code >= 500`: 503 is a server failure. A 409 is a correct rejection and stays `Unset`.
> - **(e)** `str(code)`: with no exception class available here, the status code as text is a suitable, low-cardinality error type.

#### Faded practice 2: trace the route

> [!question] Predict where the spans go  
> You change only one line of `collector.yaml`, to `exporters: [debug]`. The `otlp_grpc` block remains defined above. Where do spans go, and will the configuration check reject the file?

> [!check]- Answer & Why  
> Spans are printed in the terminal and **never sent to the backend**. Defining a component only describes it. Listing it in a pipeline puts it to use. The file still passes `otelcol validate`, because an unused definition is legal. Fix it with `exporters: [debug, otlp_grpc]`.

#### Misconception repair: "OpenTelemetry stores and graphs my telemetry"

It does not. OpenTelemetry **creates, names and transports** telemetry. Storage, querying and graphing belong to a backend that you choose and run, or pay someone to run.

| Piece | Holds data? | Can you search last Tuesday? |
| --- | --- | --- |
| API | No | No |
| SDK | Briefly, in a queue | No |
| Collector | Briefly, in queues and retries | No |
| `debug` exporter | Prints it | No query system |
| Backend | Yes, for its retention period | **Yes** |

The Collector looks like a database because data flows into it and can wait there during an outage. That waiting area is for delivery. In this setup it lives in memory, is limited in size and stops retrying eventually. Installing OpenTelemetry without a backend gives you a delivery route with no archive at the end.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> A teammate says: "`quote-api` uses OpenTelemetry and our Collector is healthy, so its traces must be in the backend." Name four separate conditions that could make this false, in the order a span meets them.

> [!check]- Answer & Why
>
> 1. **No SDK configured:** the API calls record nothing.
> 2. **Span never ended:** it is never handed to the exporter.
> 3. **Lost before delivery:** the queue overflowed, the process was killed, or the exporter points at the wrong address.
> 4. **Not routed onward:** the backend exporter is missing from the Collector pipeline, or keeps failing.
>
> A healthy Collector process shows only that the middle of the route is running. Check each handover.

> [!question] 2. Transfer: the retry storm that "isn't there"  
> `quote-api` is overloaded and rejects many requests with **429 Too Many Requests**. Clients retry immediately, which adds more load. An engineer filters `quote-api`'s server spans by `status = Error`, finds none and reports that the service is healthy. What went wrong, and what should they query?

> [!check]- Answer & Why  
> Server spans leave 429 as `Unset`, so the filter excluded the evidence by design. Query server spans where `http.response.status_code = 429`, grouped by `http.route` over time, and compare with request rate. The callers' `CLIENT` spans would show `Error` for the same responses.
>
> Span status is one classification, not a complete verdict on service health or on which requests should count against an error budget.

> [!question] 3. Novel application: a misleading percentile  
> `GET /quotes/{id}` uses `start_span` and calls `end()` manually. In 1,000 requests, 900 are cache hits taking about 5 ms, and the handler returns early without calling `end()`. The other 100 take about 400 ms and end normally. What p50 will you compute from the spans, what is the true p50, and what is the fix?

> [!check]- Answer & Why  
> Only **100 spans** are exported, all slow ones, so the span-based p50 is about **400 ms**. The true p50 is about **5 ms**, because 900 of the 1,000 sorted durations are 5 ms.
>
> Use `with tracer.start_as_current_span(...)`, so that every exit path ends the span. Missing telemetry is not randomly missing: here the code path decides which requests you see. Compare span counts with a request counter to detect this.

---

### Retention Anchors

**Core primitives**

- A **tracer** creates spans. A span must **end** to be exported.
- **Attributes** use shared names. `service.name` identifies the producing service.
- **Kind** is the span's role. **Status** records whether that role's operation reported an error.
- A **Collector** pipeline is receivers → processors → exporters.

**Causal edges**

- API without SDK → nothing recorded.
- Early exit without `end()` → missing spans → biased percentiles.
- Collector unreachable → queue fills → spans dropped.
- Exporter not listed in a pipeline → exporter never used.

**Boundary conditions**

- Server 4xx stays `Unset`. Client 4xx should be `Error`.
- Span names stay low-cardinality. Attributes can carry specific IDs.
- OpenTelemetry produces and moves telemetry. A backend stores and graphs it.

**Coming next:** headers carry context across HTTP calls. What carries it through a queue or into another thread?
