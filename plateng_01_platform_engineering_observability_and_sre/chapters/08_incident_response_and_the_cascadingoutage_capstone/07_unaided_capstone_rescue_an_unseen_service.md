## Unaided Capstone: Rescue an Unseen Service

### Advance Organizer

**Where this sits.** This is the last unit of PlatEng 01. Earlier units told you which kind of problem you faced. Here you get an unfamiliar service and must work that out yourself.

**Prerequisite refreshers**

- **Cascading outage (ch08.it06):** you traced a failure as it spread between services, then completed parts of a diagnosis yourself.
- **Alerting (ch05.it10):** you replaced noisy alerts with alerts based on how fast the error budget is being spent.
- **Tracing (ch04.it08):** you repaired a broken trace and used it to account for where a request's time went.

**Problem solved.** You join a team at a bad moment. Users see errors, alerts fire constantly, releases are risky, and nobody has a written procedure for this failure. You need a method that works on a system you have never seen.

**Scope.** This unit covers reliability operations. Access control and container breakout belong to SecEng 04, and attacker timelines belong to SecEng 05.

> [!question] Entry Prediction  
> You are paged for a service you have never seen. Its slow-end latency (p99) has risen from 200 ms to 3,000 ms and 8% of requests fail. CPU on every machine is 30%, down from 35%. There is no written procedure.
>
> Which statement do you commit to?
>
> - **A.** The machines are not busy, so the fault is outside the service.
> - **B.** Some other limited resource probably has work waiting for it, and I can find it from telemetry.
> - **C.** I cannot diagnose this without the monitoring vendor's procedure for this product.

> [!check]- Answer & Why  
> **B.** Requests can spend seconds waiting while using almost no CPU: for a database connection, a lock, a queue position or a slow dependency. A trace shows where the time goes, and saturation metrics show what is waiting.
>
> A treats CPU as the only resource. C assumes knowledge lives in the product manual. The manual helps you change a product's settings, but arrivals, waiting, limits and dependencies behave the same way under any vendor.

### Concrete-to-Abstract Model

#### Start from questions that any request service must answer

On an unknown system, ask these in order:

| Question | Where to look |
| --- | --- |
| What are users failing to get? | Success ratio and latency at the entry point |
| What path does a request take? | Trace span tree |
| What changed? | Deploy and configuration markers |
| What has work waiting? | Utilization, saturation and errors per resource |
| What multiplies the load? | Attempts, cache misses and calls per request |
| What would keep this going if the change were undone? | The sustaining loop |

#### Join the answers into one plan

An **integrated reliability plan** is a single design in which instrumentation, the service level objective (SLO), alerts, rollout checks, incident diagnosis and follow-up actions use the **same definitions**. If a "good request" means one thing to the alert and another to the rollout check, a release can pass the check and still page you.

```mermaid
flowchart LR
    I["Instrument: events, metrics, traces"] --> S["One indicator: good events / valid events"]
    S --> A["Burn-rate alerts and budget policy"]
    S --> R["Rollout gate: promote or roll back"]
    A --> D["Evidence-defended diagnosis"]
    I --> D
    D --> M["Mitigate, then verify with the same indicator"]
    M --> N["Verifiable action items"]
    N --> I
```

#### Defend the diagnosis, don't just state it

An **evidence-defended diagnosis** is a causal claim that another person can check and could prove wrong. Write it in this shape:

```text
Symptom:    what users see                        [evidence lines]
Trigger:    what started it                       [evidence lines]
Amplifier:  what multiplies or sustains it        [evidence lines]
Mechanism:  cause -> effect -> effect
Rejected:   rival idea; it predicts X; we see Y   [evidence lines]
Test:       action A should move metric M to value V
```

**Invariant:** one definition of "good" runs through the whole plan, and every causal claim has a cited line and a way it could fail.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: SeatHop bus booking

A `gateway` calls a `booking` service, which queries a seat database. Booking has 4 instances. Each has a **connection pool**, a fixed set of reusable database connections that a request must borrow before it can query.

The SLO: over 30 days, 99.9% of requests succeed within 1,000 ms.

```text
E1  14:00  config change: booking pool size 10 -> 1 per instance (all 4)
E2  user requests at gateway 200/s (unchanged); attempts reaching booking 200 -> 590/s
E3  gateway bad-request ratio 0.0004 -> 0.99
E4  booking CPU 35% -> 30%; pool in use 1/1; waiting 0 -> 75 per instance (cap 75, extra rejected)
E5  trace: booking span 3.04 s = 3.00 s gap + 0.04 s database query (query was 0.04 s before)
E6  gateway -> booking: 800 ms timeout, 2 immediate retries
```

**Step 1: Size the harm.** Burn rate is the bad ratio divided by the allowed ratio:

$$
\text{burn} = \frac{0.99}{1 - 0.999} = 990
$$

A 30-day window has 720 hours, so the whole budget lasts $720 / 990 \approx 0.73$ hours, about 44 minutes. *Why first:* this tells you to mitigate before you can explain everything.

**Step 2: Check that the alert would catch it.** To page when 2% of the budget is spent within 1 hour:

$$
\text{threshold} = \frac{0.02 \times 720}{1} = 14.4
$$

At this SLO that is a bad ratio of $14.4 \times 0.001 = 1.44\%$. With a clean previous hour, a 99% bad ratio pushes the 1-hour average past 1.44% in about 52 seconds. *Why:* the alert reacts to what users feel, without knowing anything about pools.

**Step 3: Account for the time.** E5 shows 3 of the 3.04 seconds pass before the query starts. E4 shows requests waiting for a connection. *Why:* the gap is the clue, and the saturation metric names what fills it.

**Step 4: Do the capacity arithmetic.** One connection held for 0.04 s can serve 25 queries per second. Four instances give 100/s against a demand of 200/s. *Why:* this turns "the pool looks full" into a mechanism that must produce a growing queue.

**Step 5: Find the multiplier.** $590 / 200 = 2.95$ attempts per user request (E2, E6).

```mermaid
flowchart LR
    T["Trigger: pool 10 to 1"] --> Q["Requests wait about 3 s for a connection"]
    Q --> O["Gateway gives up at 800 ms"]
    O --> R["Retries: 200/s becomes 590/s"]
    R --> Q
    O --> S["Symptom: 99% bad requests"]
```

**Step 6: Try to prove yourself wrong.**

| Rival idea | It predicts | Observed | Verdict |
| --- | --- | --- | --- |
| Database is slow | Longer query span | Still 0.04 s (E5) | Rejected |
| CPU overload | High or rising CPU | 35% to 30% (E4) | Rejected |
| Traffic surge | More user requests | Flat at 200/s (E2) | Rejected |

**Step 7: Choose the action and predict its effect.** Restoring the pool to 10 gives $4 \times 10 / 0.04 = 1{,}000$ queries/s, well above even the amplified 590/s. So rollback alone should work. Verify that attempts return to 200/s, waiting returns to 0 and the bad ratio falls below the alert threshold. *Why check capacity first:* rollback does not always exceed the amplified load.

#### Faded step: you finish the rollout gate

The team wants pool changes released as a **canary** (one instance on the new setting) and judged automatically. A normal instance takes 25% of traffic.

> [!question] Faded Practice  
> **(a)** Would a canary receiving 5% of traffic expose the change to pool size 1? Would 25%?
>
> **(b)** Fill the four blanks. The verdicts are `PROMOTE`, `WAIT`, `ROLLBACK` (the new version is at fault) and `HALT` (stop, send traffic back to the old version and call a human). `bad` counts failed **or** slower than 1,000 ms, the same definition as the SLO.
>
> 
>
```python
LIMIT = 6 * (1 - 0.999)   # bad ratio at burn rate 6 (a design choice)

def judge(canary, baseline):
    if canary is None or baseline is None:
        return ____                                  # blank 1
    if min(canary["total"], baseline["total"]) < 1000:
        return ____                                  # blank 2
    c = canary["bad"] / canary["total"]
    b = baseline["bad"] / baseline["total"]
    if c >= LIMIT and ____:                          # blank 3
        return "ROLLBACK"
    if c >= LIMIT or b >= LIMIT:
        return ____                                  # blank 4
    return "PROMOTE"
```

> [!check]- Answer & Why  
> **(a)** At 5% the canary gets 10 requests/s but can serve 25/s, so it passes and the fault appears only at full rollout. At 25% it gets 50/s against 25/s, so requests queue and fail. A canary must carry at least a normal instance's load to expose a capacity fault. Use shares of 25%, then 50%, then 100% for this change.
>
> **(b)**
>
> 1. `"HALT"`: missing data is not evidence of health.
> 2. `"WAIT"`: a few events make ratios jump by chance. The caller must also cap how long it waits.
> 3. `c > 2 * b`: compare with a baseline running **at the same time**, so the canary is blamed only when it is clearly worse.
> 4. `"HALT"`: if both versions are bad, something shared is wrong, and promoting would add a second variable.

#### Misconception repair

| Tempting belief | Why it fails | Use instead |
| --- | --- | --- |
| "An unfamiliar system needs a vendor playbook." | SeatHop was diagnosed from a path, a change, capacity arithmetic and rejected rivals. A playbook stores answers to failures someone already saw. | Ask the six questions. Read vendor documents for how to operate a specific setting. |
| "99.99% is always the better target." | It allows about 4.3 minutes of full outage per 30 days, against 43 at 99.9%. Meeting it costs much more, and users may not notice the difference. | Choose from what users notice and what the dependencies can support. |
| "CPU utilization predicts tail latency." | SeatHop's request time grew from about 0.04 s to 3.04 s while CPU fell. | Measure latency directly. Look for waiting on **each** limited resource. |
| "Log everything and debugging gets easier." | At 3,000 requests/s, 20 lines of 1 KB each make 60 MB/s. That costs money, delays the pipeline and buries the signal. | Emit one wide event per request, with the fields your questions need: about 3 MB/s here. |

### Exit Check (Production & Transfer)

#### The unseen service: Platter

Platter serves food menus with current prices. You have not seen it before.

```mermaid
flowchart LR
    U["Users: 1,000/s"] --> G["gateway"]
    G --> C["catalog-api"]
    C <--> K[("cache: entries expire after 300 s")]
    C -->|"on a miss: 500 ms timeout, 2 immediate retries"| P["pricing, 3 instances"]
    P --> DB[("pricing database")]
    C --> QU[["queue"]]
    QU --> X["indexer: updates search only"]
```

**Facts from the team**

- A cache entry is written only when a pricing call succeeds within the timeout.
- Each pricing instance has 5 database connections and no limit on waiting requests.
- Each pricing instance has a 2 GB memory limit, uses 500 MB at rest and holds 0.5 MB per unfinished request.
- A product manager asks for a 99.99% target. A useful response takes at most 800 ms.

**Current practice**

- Alerts: CPU above 70%, memory above 60%, any error log line, median latency above 200 ms, disk above 80%.
- Releases: 10% canary, someone glances at the error graph for 30 minutes, then 100%.
- Telemetry: 20 free-text log lines per request. Indexer work shows up as separate, unconnected traces.

**Telemetry from last night**

```text
C1  18:30  deploy catalog-api build 88, canary 10%
C2  18:58  deploy indexer build 41, 100%
C3  19:00  catalog-api build 88 promoted 10% -> 100%
C4  19:06  catalog-api rolled back to build 87 by hand

M1  time   user/s  cache_hit  pricing_attempts/s  gateway_bad_ratio
    18:20  1000    0.95         50                0.0005
    18:40  1000    0.855       145                0.0005
    19:02  1000    0.00       2990                0.99
    19:08  1000    0.00       2990                0.99
M2  pricing ready instances: 3 at 18:40; between 0 and 1 from 19:02
M3  pricing CPU 25% -> 40%; connections in use 5/5; waiting 0 -> thousands
M4  pricing restarts climbing, reason: out of memory

T1  18:20  gateway 70 ms > catalog-api 65 ms > pricing 55 ms > db.query 50 ms
T2  19:08  gateway 1.5 s > catalog-api 1.5 s > 3 pricing attempts, 500 ms each, all timed out
           one pricing server span: 2.6 s = 2.55 s gap + db.query 50 ms

L1  19:01  build=88 cache_key=item:417:session:7f3a hit=false
L2  19:01  build=88 cache_key=item:417:session:c21b hit=false
L3  19:08  pricing p2 memory=1990MB unfinished_requests=2980
```

> [!question] Production: rescue Platter unaided  
> Write all four deliverables before opening the answer.
>
> 1. **Instrumentation:** the event fields, the metrics for requests and resources, and code or steps that repair both trace problems.
> 2. **SLO and alerts:** a justified target, the error budget, burn-rate alerts replacing the five current ones, and a budget policy with a named owner.
> 3. **Rollout:** automated logic that would have stopped build 88 at 10%.
> 4. **Diagnosis:** fill the evidence template, explain why the 19:06 rollback did not restore service, and give an ordered mitigation with a recovery check.

> [!check]- Answer & Why  
> Other designs can pass. Judge yours by the **Pass if** line under each part.
>
> **1. Instrumentation**
>
> - **One wide event per request per service:** `trace_id`, `span_id`, `request_id`, `service`, `build`, `route`, `outcome`, `duration_ms`, `item_id`, `cache_hit`, `attempt`, `db_wait_ms`, `error_type`.
> - **Exclude session identifiers.** L1 and L2 currently record them.
> - **Sampling:** keep every error event and a sample of successes. Keep error and slow traces by deciding after the trace finishes (tail sampling). During an outage almost everything is an error, so size the pipeline for that.
> - **Request metrics, per service and build:** rate, error ratio, duration histograms split by success and failure, cache hit ratio and pricing calls per request.
> - **Resource metrics:** connections (in use, waiting, errors), memory (used against limit, unfinished requests, out-of-memory kills), CPU, and queue depth with oldest-message age.
> - **Labels:** service, build, route and outcome are bounded. Item and request IDs stay in events and traces.
>
> Repair the queue break by carrying the W3C `traceparent` header in the message. This uses OpenTelemetry, an open, vendor-neutral standard for emitting telemetry.
>
> 
>
```python
from opentelemetry import trace
from opentelemetry.propagate import inject, extract
from opentelemetry.trace import SpanKind

tracer = trace.get_tracer("platter")

def publish(queue, item_id):                     # in catalog-api
    with tracer.start_as_current_span("catalog.publish", kind=SpanKind.PRODUCER):
        headers = {}
        inject(headers)                          # writes traceparent
        queue.put({"headers": headers, "item_id": item_id})

def handle(message):                             # in indexer
    parent = extract(message["headers"])
    with tracer.start_as_current_span(
            "indexer.process", context=parent, kind=SpanKind.CONSUMER):
        reindex(message["item_id"])
```
>
> Repair the unexplained gap with a span around `pool.acquire()`. Then test propagation: publish one message and assert that both spans share a trace ID and that the consumer's parent is the producer span. For batched messages, use span links.
>
> **Pass if** you could answer "which build misses the cache?" and "what is this request waiting for?" from your fields.
>
> **2. SLO and alerts**
>
> Start at **99.9% of valid requests succeeding within 800 ms over 30 days**. If the gateway and catalog-api were each only 99.9% and failed independently, the two in series would give about 99.8%. A 99.99% promise is unsupported without evidence that every required hop can meet it. Revisit the target with measured data.
>
> At 1,000 requests/s there are 2.592 billion requests in 30 days, so the budget is about 2.59 million bad requests.
>
| Action | Budget share | Long and short window | Burn threshold | Bad ratio |
| --- | --- | --- | --- | --- |
| Page | 2% | 1 h and 5 min | 14.4 | 1.44% |
| Page | 5% | 6 h and 30 min | 6 | 0.6% |
| Ticket | 10% | 3 days and 6 h | 1 | 0.1% |
>
> Both windows must exceed the threshold: the long one confirms real spend, and the short one confirms it is still happening. Require a minimum event count, and alert separately when telemetry disappears.
>
> Stop paging on CPU, memory, single error lines and median latency. Keep disk and repeated restarts as tickets. The CPU alert never fired during this outage.
>
> **Policy (owner: catalog team lead):**
>
> - Below 50% of budget spent, release normally.
> - From 50% to 100%, use longer canary windows and prioritize reliability work.
> - At 100%, release only reliability fixes. A named engineering manager approves any exception in writing.
>
> **Pass if** each page reflects user harm and your thresholds follow from the target.
>
> **3. Rollout**
>
> Build 88 passed because its extra load was 145 calls/s, below pricing's 300/s capacity. Errors stayed flat. The gate must also watch **load placed on dependencies**.
>
> 
>
```python
LIMIT = 6 * (1 - 0.999)

def verdict(c, b):
    if c is None or b is None:
        return "HALT"
    if min(c["requests"], b["requests"]) < 1000:
        return "WAIT"
    c_bad = c["bad"] / c["requests"]
    b_bad = b["bad"] / b["requests"]
    c_dep = c["pricing_calls"] / c["requests"]
    b_dep = b["pricing_calls"] / b["requests"]
    if (c_bad >= LIMIT and c_bad > 2 * b_bad) or c_dep > 1.5 * b_dep:
        return "ROLLBACK"
    if c_bad >= LIMIT or b_bad >= LIMIT:
        return "HALT"
    return "PROMOTE"

def rollout(set_share, read_window, shares=(10, 25, 50), max_reads=10):
    for share in shares:
        set_share(share)
        result = "WAIT"
        for _ in range(max_reads):
            result = verdict(*read_window())   # waits for fresh counts
            if result != "WAIT":
                break
        if result != "PROMOTE":
            set_share(0)                       # automated rollback
            return result, share
    set_share(100)   # no baseline left: burn alerts watch; keep old build ready
    return "DONE", 100
```
>
> At 10%, build 88 makes about 1.0 pricing calls per request against the baseline's 0.05, so it is rolled back in the first full window.
>
> **Pass if** your gate compares concurrent versions, handles missing and scarce data, rolls back without a person, and catches the dependency load.
>
> **4. Diagnosis**
>
> - **Symptom:** 99% of requests are bad (M1).
> - **Trigger:** build 88 reaching 100% at 19:00 (C3). Its cache key contains a session ID, so new sessions never reuse entries (L1, L2). The warning was visible at 18:40 as a hit ratio of 0.855 (M1).
> - **Amplifiers:** cache misses raise pricing demand 20 times (50 to 1,000/s). Retries triple it to about 3,000/s. Together that is about 60 times normal.
> - **Bottleneck:** 5 connections at 50 ms give 100 queries/s per instance, 300/s in total (T1, M3).
> - **Memory loop:** 1.5 GB of headroom holds about 3,000 unfinished requests. Then the instance is killed, and the others take more load (M2, M4, L3).
> - **Cache loop:** empty cache, then overload, then results arriving after the caller gave up, then no cache writes, so the cache stays empty.
>
| Rival idea | Why it is rejected |
| --- | --- |
| Database became slow | Query time is still 50 ms (T2) |
| CPU ran out | CPU is 40% (M3) |
| Indexer release caused it (C2) | It only updates search, and the hit ratio had already fallen at 18:40 |
| Users surged | User rate stayed at 1,000/s (M1) |
>
> **Why rollback failed:** entries written before 19:00 had expired by 19:05. Build 87 returned at 19:06 to an empty cache, so about 1,000 misses/s still hit a 300/s service. The system was in a **stable bad state**: removing the trigger did not stop the loop.
>
> **Mitigation order**
>
> 1. Keep build 87. In catalog-api, turn off retries and admit at most 150 pricing calls/s in total. Two instances can carry that if one is lost.
> 2. Give rejected requests a fallback such as "price confirmed at checkout". Record it as `degraded`. The SLO should define in advance whether that counts as good.
> 3. Limit each pricing instance to 40 waiting requests (about 0.4 s of waiting), then let instances restart.
> 4. As the cache hit ratio climbs, raise the admission limit in steps and observe each one.
> 5. Restore retries only with backoff, jitter and a retry budget.
>
> **Recovery check:** 3 of 3 instances stay ready, restarts stop, hit ratio returns near 0.95, attempts return near 50/s, degraded responses end and the short-window bad ratio stays below threshold. The long window will remain high for a while because it still contains the outage.
>
> At 990 times burn, 20 minutes of this spends about 46% of the month's budget.
>
> **Verifiable actions**
>
> - A cold-cache load test at 1,000/s keeps all pricing instances alive.
> - Replaying build 88 through the gate returns `ROLLBACK`.
> - Replaying last night's data pages within 2 minutes.
> - The queue propagation test runs on every build.
>
> Write these in a blameless account: the release process allowed a cache fault through. Nothing here indicates an intruder. If evidence did, preserve it and hand off under the SecEng boundary.
>
> **Pass if** your claim cites lines, rejects rivals and explains why both rollback and restarting are insufficient without a brake.

> [!question] Transfer: change one observation  
> Suppose Platter fails in a similar way, but there is no release or configuration change, and `db.query` now takes 900 ms instead of 50 ms. Which parts of your diagnosis survive? Is an admission limit of 150/s still safe?

> [!check]- Answer & Why  
> Pricing capacity is now $3 \times 5 / 0.9 \approx 17$ queries/s. That is below even the healthy demand of 50/s, so a warm cache would not prevent overload. A limit of 150/s is **not** safe: admit fewer than about 17/s and keep the waiting list very short, since one query alone already exceeds the 500 ms timeout. In practice, **no** admitted call can succeed within that timeout, so shedding only protects the instances. Restoring database speed, or deliberately lengthening the timeout after checking the 800 ms budget (900 ms does not fit), is necessary. Meanwhile, serve the fallback.
>
> Retries, abandoned work and memory growth can remain as amplifiers. The cache-key trigger does not carry over. Investigate the database next: other callers, locks, data growth and resource saturation, and check whether query time rose before or after request load did. "No deploy" does not mean nothing changed.
>
> The method survives. The conclusion and the safe numbers must be derived again.

### Retention Anchors

**Core primitives**

- **Integrated reliability plan:** one definition of good events links instrumentation, alerts, rollout, diagnosis, verification and actions.
- **Evidence-defended diagnosis:** symptom, trigger, amplifier and mechanism, with cited lines, rejected rivals and a testable prediction.
- **Three views:** metrics show how much and how often, traces show where time goes, and events show which requests and why.

**Causal edges**

- Demand above capacity → waiting → timeouts → retries → more demand.
- Unfinished work → memory growth → instance killed → less capacity.
- Failed fills → empty cache → more dependency calls → more failed fills.
- Burn rate = bad ratio ÷ (1 − target).

**Boundary conditions**

- Rollback works only if capacity afterwards exceeds the load that still remains.
- A canary exposes only what its load and measurements can reveal.
- Low CPU rules out little beyond CPU exhaustion.
- A playbook can speed up a familiar step. On an unfamiliar failure, the evidence decides.
