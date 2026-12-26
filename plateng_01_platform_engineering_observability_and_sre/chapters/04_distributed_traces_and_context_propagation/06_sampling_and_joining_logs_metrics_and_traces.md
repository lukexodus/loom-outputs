## Sampling and Joining Logs, Metrics and Traces

**Refreshers**

- **Spans and the Collector (ch04.it04):** A trace is a tree of spans (timed operations) sharing one trace ID, and the Collector is a separate program that receives spans, processes them and forwards them to storage.
- **Histograms (ch03.it02):** A latency histogram counts requests into "took at most X seconds" buckets, and you can add bucket counts across instances but you cannot average percentiles.
- **Log sampling (ch02.it05):** Keep every error, sample successes, and never record secrets.

### Advance Organizer

Your three kinds of telemetry answer different questions:

| Signal | Question it answers | What it lacks |
| --- | --- | --- |
| Metrics | *Is* something wrong, and how often? | Detail about any one request |
| Traces | *Where* in the call chain did one request spend time or fail? | Often the reason |
| Logs | *Why* did that step behave that way? | The shape of the whole request |

Two problems remain. First, storing every trace costs money and can overload the telemetry pipeline, so you use **sampling**: keep some records and discard the rest. Second, the three signals are stored separately, so you need a key that leads from one to another.

This unit answers two questions. **Will the failing request still be there?** **How do I get from a graph to its explanation?**

> [!question] Entry Prediction  
> A checkout service handles 10,000 requests, and 20 of them fail. Each service keeps a random 1% of traces, decided when the request starts.
>
> 1. A customer reports one specific failed request. What is the chance its trace was kept?
> 2. What is the chance that **at least one** of the 20 failures was kept?
>
> Write down both numbers before reading on.

> [!check]- Answer & Why
>
> 1. **1%.** The keep-or-drop choice was made before anyone knew the request would fail, so failing requests get no special treatment.
> 2. **About 18%.** Each failure is missed with probability 0.99. All 20 are missed with probability $0.99^{20} \approx 0.82$, which leaves about 0.18 for keeping at least one. So in roughly 4 cases out of 5 you have **no failed trace at all**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the trace that is not there

A customer's checkout failed. You find the error in the logs:

```json
{"service":"checkout","level":"ERROR","event":"payment_timeout",
 "trace_id":"a3ce929d0e0e47364bf92f3577b34da6","duration_ms":3050}
```

You paste the `trace_id` into the trace store and get **no result**. Nothing is broken. The sampler dropped that trace, while the log rule ("keep every error") kept the log line. The two signals made **separate decisions**.

#### Representational: two places to decide

**Head sampling** decides at the start of a request, at the first service. The answer travels to later services in the sampled flag of the `traceparent` header, so they all keep or all drop.

**Tail sampling** decides near the end. The Collector holds a trace's spans in memory, waits, reads them, and then applies rules such as "keep it if any span has status ERROR".

```mermaid
flowchart LR
    R[Request arrives] --> M[Counters and histograms<br/>count every request]
    R --> H{Head gate<br/>at first service}
    H -- "drop, flag = 0" --> X1[Spans never exported]
    H -- "keep, flag = 1" --> S[Services export spans]
    S --> T{Tail gate in Collector<br/>waits, then reads spans}
    T -- "a rule matches" --> ST[(Trace store)]
    T -- "no rule matches" --> X2[Discarded]
```

|  | Head sampling | Tail sampling |
| --- | --- | --- |
| When it decides | Before the work happens | After waiting for spans |
| What it can see | Almost nothing about the outcome | Status, duration, attributes |
| Cost | Very cheap | Memory and a stateful service to operate |
| Typical loss | The rare failure | Traces it could not hold or wait for |

#### Abstract: the survival rule

A span can be stored only if it was **emitted**, passed the **head gate**, and passed the **tail gate**. For an emitted trace:

$$
P(\text{stored}) = P(\text{head keeps}) \times P(\text{tail keeps, given head kept})
$$

If there is no head sampling, the first factor is 1. If a tail rule matches, the second factor is 1. A tail gate can never recover what the head gate dropped.

For $k$ failing requests, with head keep fraction $p$ and independent random choices:

$$
P(\text{at least one kept}) = 1 - (1-p)^k
$$

| Failing requests $k$ | Chance a 1% head sample has at least one |
| --- | --- |
| 1 | 1% |
| 10 | about 10% |
| 100 | about 63% |
| 500 | about 99% |

A small head sample is likely to give you **an example** of a frequent failure. It is unlikely to give you a **rare** failure or a **particular** one.

#### Joining the signals

- **Trace ID in logs:** every log event written while handling a request carries a `trace_id` field (and ideally `span_id`). This does the job of the request ID, using the same key your traces use.
- **Metric exemplar:** an **exemplar** is one sample measurement, with its trace ID, attached to a metric, commonly to a histogram bucket. It says "here is one request that was counted here".

An exemplar is **not a metric label**. A label would create a new time series for every trace ID. An exemplar rides beside the count without creating a series.

```mermaid
flowchart LR
    B[Histogram bucket<br/>how many were slow] -- "exemplar holds trace_id" --> T[One trace<br/>where the time went]
    T -- "filter logs by that trace_id" --> L[Log events<br/>why it went there]
```

#### Worked example: from a bucket to a cause

**Setup.** Services export all spans. The Collector keeps a trace if it has an error, **or** lasts over 2 s, **or** falls in a random 5% of the rest. Logs keep every WARN and ERROR, and 10% of routine INFO events.

**Step 1: read the histogram.** This is one 5-minute window for `/checkout`, simplified from the Prometheus text format. Counts are cumulative.

```text
le="0.5"    9700
le="1"      9880
le="2.5"    9930
le="+Inf"  10000   # {trace_id="4bf92f3577b34da6a3ce929d0e0e4736"} 3.21
```

*Why this step:* metrics counted every request, so they give the true size of the problem. $10000 - 9930 = 70$ requests took over 2.5 s. The p99 position (the 9,900th request) falls between 1 and 2.5 s, so p99 alone understates how bad the worst 70 are.

**Step 2: follow the exemplar from the slow bucket.** Its value is 3.21 s.

*Why this step:* it turns "70 slow requests" into one you can inspect. Check survival first: 3.21 s is over the 2 s rule, so the trace should be stored.

**Step 3: read the trace** (times in ms).

```text
span                          service    start   end    status
POST /checkout                checkout       0   3210   ERROR
├─ charge, attempt 1          checkout      10   1010   ERROR (timeout)
│  └─ handle charge           payment       15   1640   OK
│     └─ db query             payment     1580   1620   OK
├─ charge, attempt 2          checkout    1110   2110   ERROR (timeout)
└─ charge, attempt 3          checkout    2200   3200   ERROR (timeout)
   (payment spans under attempts 2 and 3 look like attempt 1; omitted)
```

*Why this step:* the tree shows three attempts, one after another. In attempt 1, `handle charge` runs for 1,625 ms, but its query takes only 40 ms. Most of the time is unexplained self time **before** the query. Checkout had already given up at 1,000 ms and retried while payment was still working.

**Step 4: filter logs by that trace ID.**

```json
{"service":"payment","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736",
 "level":"WARN","event":"db_pool_wait","wait_ms":1560,
 "pool_in_use":20,"pool_max":20}
```

*Why this step:* the log explains the gap. The request waited for a free database connection, because all 20 were busy. That is saturation, and the retries add load to it.

**Step 5: test the explanation.** An exemplar is **one** request. The hypothesis is "slow checkouts are waiting for connections, and retries amplify the wait". It would be disconfirmed if the pool had free connections during the window, or if other slow requests had no `db_pool_wait`. Check both before acting.

#### Faded example: your turn

The setup is the same. At 09:00 a popular cache entry expires on a `/search` service. In one window, the cumulative count is 7,000 at `le="1"` and 9,990 at `le="2.5"`.

**Step 1 (done for you):** $9990 - 7000 = 2990$ requests took between 1 and 2.5 s. An exemplar in that bucket shows a **successful** request taking 1.8 s.

> [!question] Faded steps 2 to 4  
> 2. You search the trace store for the exemplar's trace ID and find nothing. Why can an exemplar point to a missing trace?  
> 3. What chance did that trace have of being stored? About how many of the 2,990 requests would you expect to have stored traces, if they were all successful and under 2 s?  
> 4. How do you continue the investigation?

> [!check]- Answer & Why  
> 2. The application recorded the exemplar while handling the request. The Collector decided **later**, and no rule matched: no error, and 1.8 s is not over 2 s. The metric keeps a pointer to something that was discarded. This is a known problem when traces are sampled in the Collector.  
> 3. **5%**, the random share. $0.05 \times 2990 \approx 150$ traces.  
> 4. Search the trace store for other traces from that window lasting 1 to 2.5 s; about 150 should exist. Then filter logs by their trace IDs. For any one successful request, routine INFO events had only a 10% chance of being kept, though WARN events were all kept. If this band matters, lower the tail latency rule to 1 s and accept the extra storage. [github](https://github.com/open-telemetry/opentelemetry-specification/issues/2922)

### First-Principles Mechanism & Misconceptions

#### Why the two methods behave differently

Head sampling is cheap because it decides before there is anything to store or analyze. The same fact is its limit: the outcome does not exist yet. So head sampling alone cannot ensure that every trace with an error is kept. [opentelemetry](https://opentelemetry.io/pl/docs/concepts/sampling/)

The shared sampled flag matters. If three services each flipped their own independent 1% coin, a complete three-service trace would survive with probability $0.01^3$, one in a million.

Tail sampling can see outcomes because it **waits**, and waiting costs memory. This is Little's law again:

$$
\text{traces held} = \text{new traces per second} \times \text{seconds held}
$$

The Collector's processor, as wrapped by Grafana Alloy, defaults to a 30 s wait and 50,000 traces in memory. At 2,000 new traces per second, you need $2000 \times 30 = 60{,}000$ slots. The buffer is a bounded queue, so old traces are pushed out before their wait ends. In addition, all spans of a trace must reach the same Collector instance, or each instance judges only a fragment. [otelcol.processor.tail sampling +2](https://grafana.com/docs/agent/latest/flow/reference/components/otelcol.processor.tail_sampling/)

#### Boundary conditions

| Situation | What happens | Consequence |
| --- | --- | --- |
| Process is OOM-killed mid-request | A span is exported after it ends, so unfinished spans are never sent and buffered ones are lost | The trace has a hole that no sampling rule can fill |
| Silent failure (fast, status OK, wrong result) | Error and latency rules do not match | Only the random share keeps it |
| Log and trace samplers decide separately | A log has a trace ID with no trace, or a trace has few logs | A shared key does not guarantee both records exist |
| Old exemplars | Prometheus needs its exemplar storage feature enabled and holds them in a fixed-size circular buffer | Exemplars from an old incident may be overwritten |
| Exemplars limited to sampled spans | A trace-based exemplar filter attaches trace IDs within sampled spans; defaults vary by language | With head sampling, a dropped request is counted but gets no exemplar [prometheus](https://prometheus.io/docs/prometheus/3.17/feature_flags/)[opentelemetry](https://opentelemetry.io/ro/docs/languages/dotnet/metrics/exemplars/index.md) |

#### Two traps during an incident

**"Keep all errors" grows when you can least afford it.** Suppose the tail keeps all errors plus 1% of the rest.

|  | Requests/s | Error ratio | Traces kept/s |
| --- | --- | --- | --- |
| Normal | 1,000 | 0.1% | about 11 |
| Retry storm | 3,000 | 50% | about 1,515 |

That is roughly 140 times more, which can back up the telemetry pipeline. Put a ceiling on the number of error traces kept per second. Many copies of the same failure add little information.

**Kept traces are a biased sample.** In the normal row, about 1 of 11 kept traces is an error, or 9%. The true ratio is 0.1%. Take rates and ratios from metrics that counted every request before sampling.

#### Misconception: "A 1% head sample will contain the failing request you need"

> [!question] Predict  
> A teammate says, "We will raise head sampling from 1% to 10%, and then the customer's failed request will be there." Is that right?

> [!check]- Answer & Why  
> **No.** The chance for one particular request is now 10%, so it is missing 9 times in 10, and you store about ten times as many traces.
>
> **Refute:** the error is in *when* the decision is made, not only in the percentage. A head sampler chooses without knowing which request will matter.
>
> **Repair:** if failures must be kept, export the spans and decide at the tail using status and duration, within memory limits and a volume ceiling. Keep error logs with trace IDs as a separate record. Keeping 100% of everything also works for survival, but costs storage and pipeline capacity, so it is a budget choice rather than an automatic improvement.

### Contrasting Cases

#### Same requests, three policies

The tail rules here are: keep errors, keep traces over 1 s, and keep 1% of the rest.

| Request | Head 1% only | Tail rules only | Head 10%, then tail rules |
| --- | --- | --- | --- |
| A: timeout error at 1.0 s | 1% | 100% | 10% |
| B: success after 4 s | 1% | 100% | 10% |
| C: 80 ms, status OK, empty cart by mistake | 1% | 1% | 0.1% |
| D: callee OOM-killed, caller records error | 1% | 100%, callee span missing | 10%, callee span missing |

A and B show what tail sampling is for. C shows that a tail rule is only as good as the signal it reads. D shows that "trace kept" does not mean "trace complete".

#### Joins and non-joins

| Technique | Verdict | Reason |
| --- | --- | --- |
| Exemplar on a latency bucket | **Join** | Names one exact trace without adding a series |
| `trace_id` field on log events | **Join** | Exact match, and high cardinality is fine in events |
| `trace_id` as a metric label | **Non-example** | At 1,000 requests/s, up to 3.6 million new series per hour |
| "Find logs from about the same time" | **Non-example** | At 200 requests/s, a 2 s window holds about 400 candidates |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why head sampling cannot follow the rule "keep all errors", and what tail sampling pays in order to follow it.

> [!check]- Answer & Why  
> Head sampling decides at the start, before any error exists. Tail sampling can read the outcome because it holds spans in memory and waits. It pays in memory (arrival rate × time held), in operating a stateful service that must receive all of a trace's spans, and in losses when it overflows or decides too early.

> [!question] 2. Discrimination  
> Services keep 20% at the head. The Collector then keeps every error trace and every trace over 2 s, and nothing else. What is the chance of storing each?
>
> - (a) An error returned after 150 ms
> - (b) A success taking 1.9 s
> - (c) A success taking 5 s

> [!check]- Answer & Why
>
> - (a) **20%.** The tail would keep it, but only if the head let it through.
> - (b) **0%.** It matches no tail rule, whatever the head chose.
> - (c) **20%.** It matches the latency rule, but the head gate still applies.

> [!question] 3. Novel transfer  
> A report builder takes jobs from a queue. Each job's spans share one trace. New traces arrive at 200 per second, a job finishes about 45 s after submission, and failures happen in the final upload step. The tail sampler waits 10 s, keeps error traces only, and can hold 50,000 traces. Failed reports have no traces. Why, what would you change, and what could break your fix later?

> [!check]- Answer & Why  
> The wait starts when the first span arrives, and the Collector judges at 10 s. The failing upload span does not exist until about 45 s, so the trace looks healthy and is rejected.
>
> Raise the wait above the job's duration, for example to 60 s. That holds about $200 \times 60 = 12{,}000$ traces, within 50,000.
>
> The fix breaks if the queue backs up. Time waiting in the queue counts toward the job's finish time, so a long backlog pushes the failure past 60 s again. Watch the age of the oldest message.

> [!question] 4. Spiral link: histograms and log sampling  
> (a) Instances A and B each served 1,000 requests with p99 = 0.2 s. Instance C served 100 requests with p99 = 6 s. A teammate averages these to about 2.1 s and wants "the exemplar for the p99". What do you do instead?
>
> (b) You then find a stored trace of a slow **successful** request, but it has almost no logs. Why, and what log rule would help?

> [!check]- Answer & Why  
> (a) Do not average percentiles, because the result ignores traffic volume and the shape of each distribution. Add the three instances' bucket counts, find the bucket containing the p99 position, and open an exemplar from it. Also check the slower buckets and C on its own. An exemplar is an example from a bucket, not "the p99 request".
>
> (b) The log rule sampled successes without looking at duration, independently of the tail sampler. Write the canonical request event when the request ends, and keep it whenever there is an error **or** the duration passes the same threshold the trace rule uses. This helps the two records overlap, though detailed events written earlier in the request follow their own sampling rule. The exclusion of secrets and sensitive fields still applies.

### Retention Anchors

**Primitives**

- **Head sampling:** decides at the start; cheap and blind to the outcome.
- **Tail sampling:** decides after waiting; sees the outcome and costs memory.
- **Trace ID in logs:** the exact key from a trace to its events.
- **Exemplar:** one trace ID attached to a metric measurement, not a label.

**Causal edges**

- Decision made before the outcome → rare failures usually lost.
- Longer tail wait × more traffic → more traces held → possible overflow.
- Bucket → exemplar → trace (**where**) → logs (**why**) → check against more requests.
- Each arrow can break if the target record was never emitted, was sampled out, or has expired.

**Refuted**

- "A 1% head sample will contain my failing request." For one particular request, the chance is 1%.
- "A kept trace is a complete trace." Crashes leave holes.
- "An exemplar always opens." Its trace may have been discarded.
- "Error share among stored traces equals the real error ratio." Sampling biases it.

**Next:** ch04.it07 applies this to wiring trace context between services.
