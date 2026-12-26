## Unaided: Find the Saturated Resource

### Advance Organizer

This unit closes Chapter 3. RED (Rate, Errors, Duration) tells you **users are hurting**. USE (Utilization, Saturation, Errors) helps you find **which resource** is responsible.

**Refresher (ch03.it08):** you applied RED to a queue worker's jobs and USE to the resources those jobs depend on.

The problem now is harder. You get an unfamiliar service, a failing latency target and a calm CPU graph. You must decide what to measure, query it, name the saturated resource and defend your answer.

This unit adds two ideas:

- **Saturation localization:** finding the specific limited resource where the waiting, refusal or killing starts.
- **Metric-backed claim:** a diagnosis that names that resource, cites readings, shows the arithmetic and says what would prove it wrong.

> [!question] Entry Prediction  
> A seat-booking service has slowed from 90 ms to 3 s at p99.
>
| Reading | Before | Now |
| --- | --- | --- |
| CPU | 50% | 25% |
| Busy worker slots | 6 of 50 | 50 of 50 |
| Database connections in use | 5 of 10 | 10 of 10 |
>
> A **worker slot** handles one request at a time. Which resource would you investigate as the limit: CPU, worker slots or database connections? Write down one further reading that could change your mind.

> [!check]- Answer & Why  
> **Database connections** are the best candidate. Two resources are full, so "100%" cannot separate them. You need to know what the busy workers are *doing*. If they are waiting for a connection, the full worker slots are a consequence of the full connection set.
>
> A reading of zero callers waiting for a connection would count against this answer.

### Concrete-to-Abstract Model

#### Concrete: the booking request

Each request takes a worker slot and does 10 ms of computing on a 2-core machine. It then borrows a connection from a **connection pool**, a fixed set of reusable open links to the database. It holds that connection while its query runs.

Requests that find no free worker wait in a bounded queue of 100. When that queue is full, new requests are rejected. Arrivals stay at 100 per second, and assume clients do not retry.

To see the pool, instrument both **waiting for it** and **holding it**:

```python
def run_query(request):
    pool_waiting.add(1)                  # gauge: callers in line now
    t0 = now()
    try:
        conn = pool.borrow(timeout=2.0)
    except PoolTimeout:
        pool_errors_total.inc()          # counter: gave up waiting
        raise
    finally:
        pool_waiting.add(-1)             # runs on success and failure
        pool_wait_seconds.observe(now() - t0)   # histogram

    pool_in_use.add(1)
    t1 = now()
    try:
        return conn.query(request)
    finally:
        pool_hold_seconds.observe(now() - t1)
        pool_in_use.add(-1)
        conn.release()
```

The `finally` blocks matter. Without them, a failed query could leave `pool_in_use` stuck high and invent a saturation that does not exist.

#### Representational: where the line forms

```mermaid
flowchart LR
    A["Arrivals<br/>100 per second"] --> Q["Request queue<br/>100 of 100 waiting<br/>SYMPTOM"]
    Q --> W["Worker slots<br/>50 of 50 busy<br/>SYMPTOM"]
    W --> L["Pool line<br/>about 40 waiting"]
    L --> C["DB connections<br/>10 of 10 in use<br/>SATURATED"]
    C --> D["Database query<br/>now 200 ms, was 50 ms<br/>not yet inspected"]
    W -.-> U["CPU 25%<br/>no evidence of a line"]
```

About 40 of the 50 busy workers are only waiting for a connection. The 10 connection holders are waiting on their queries, not on another pool inside this service.

#### The arithmetic that closes the case

A pool can finish at most this much work:

$$
\text{capacity} = \frac{\text{number of slots}}{\text{hold time per request}}
$$

- **Before:** $10 / 0.05 = 200$ requests per second, above the 100 arriving.
- **Now:** $10 / 0.2 = 50$ requests per second, half of what arrives.

So 50 requests per second succeed and 50 are rejected. CPU work is $50 \times 0.01 = 0.5$ seconds of computing each second, or 25% of two cores. **CPU fell because the service was completing less work.**

Little's law checks the latency. Use the rate of requests that get through, not those rejected at the door. The system holds 100 queued plus 50 in workers:

$$
\text{time in system} = \frac{150}{50 \text{ per second}} = 3 \text{ s}
$$

This matches the observed latency.

#### Abstract: the localization rule

1. Start from the failing user signal.
2. List each limited resource on the request path: slots, connections, locks, memory, CPU, disk.
3. For each, look for **waiting, refusal or killing**. High utilization alone is not enough.
4. If several show waiting, ask what each resource's holders are doing. If they wait for another limited resource that also has a line, move there.
5. If none shows a problem but request time is unexplained, your list is incomplete. Instrument the gap.

Then write the claim in four lines:

| Part | Booking example |
| --- | --- |
| **Resource** | The 10-connection database pool |
| **Readings** | 10 of 10 in use, about 40 waiting, p99 wait about 0.8 s, hold time up from 50 ms to 200 ms |
| **Arithmetic** | Capacity is 50 per second against 100 arriving |
| **Wrong if** | Restoring the 50 ms hold time leaves the pool line or latency high |

The claim stops where the evidence stops. It does **not** yet say why queries slowed or whether the database itself is saturated. Those need database-side readings.

### Worked → Faded Practice + Misconception Repair

#### Worked example: nothing looks full

A thumbnail service has 4 cores, 32 worker slots and a request queue of 48. After deploy `v42`, p99 latency rises from 60 ms to 2 s. Arrivals are unchanged at 80 per second, but only 40 per second succeed.

**Step 1: read the dashboard.** CPU fell from 40% to 20%. Memory is flat. There is no database. All workers are busy and the queue is full.

*Why this is not enough:* workers and queue tell you requests are stuck, not what they are stuck on.

**Step 2: open a slow request's wide event.**

```text
request_id=r-8812 build=v42 outcome=ok duration_ms=2000 queue_wait_ms=1200 cpu_ms=20
```

This leaves $2000 - 1200 - 20 = 780$ ms unaccounted for.

*Why this matters:* a worker is waiting on something that has no graph.

**Step 3: inspect the code in the gap.** After computing, each request writes its log lines to disk while holding a **lock**, a gate that admits one holder at a time. `v42` also turned on debug logging.

**Step 4: instrument it** with the same pattern as the pool: `log_waiting`, `log_wait_seconds` and `log_hold_seconds`.

**Step 5: query it.** About 30 workers are waiting for the lock. p99 wait is 0.75 s. Each holder keeps it for 25 ms, compared with 2 ms on the old version.

**Step 6: claim it.**

- **Resource:** the single log-writing lock and the disk write behind it.
- **Readings:** about 30 waiting, 0.75 s wait, 25 ms hold.
- **Arithmetic:** $1 / 0.025 = 40$ per second, matching the success rate and below 80 arriving.
- **Wrong if:** turning debug logging off on a canary instance restores the 2 ms hold but not its latency.

*Why the canary:* it tests the explanation on a small part of the service. Here, adding more logs caused the slowdown. More telemetry is useful only when it answers a question at an acceptable cost.

#### Faded step: the calm memory graph

An export service has a 1,000 MB memory limit and uses 200 MB when idle. Each export in progress holds another 100 MB. Exports arrive at 2 per second.

A new version adds a remote lookup, raising each export's duration from 2 s to 6 s. The lookup itself shows no queue or change in speed.

| Reading | Before | Now |
| --- | --- | --- |
| CPU | 30% | 22% |
| Memory, read once a minute | 600 MB | 500 MB |
| Out-of-memory kills per minute | 0 | 4 |
| Successful exports per second | 2 | 0 |

> [!question] Complete the diagnosis
>
> 1. How many exports would need to be in progress at once now, and how much memory would that take?
> 2. Why can the memory graph look calm?
> 3. Write the four-line metric-backed claim.

> [!check]- Answer & Why  
> **1.** $2 \times 6 = 12$ exports, needing $200 + 12 \times 100 = 1400$ MB. Only $(1000 - 200) / 100 = 8$ fit.
>
> **2.** A once-a-minute reading can miss the peak. A reading taken shortly after a restart is low. The kill counter still records each failure.
>
> The ninth export arrives about 4.5 s after restarted traffic begins. The first could not finish until about 6.5 s. The process therefore dies before completing any export.
>
> **3.**
>
> - **Resource:** process memory.
> - **Readings:** kills rose from 0 to 4 per minute and successes fell to zero.
> - **Arithmetic:** sustaining the load needs 1400 MB against a 1,000 MB limit.
> - **Wrong if:** kill records show memory was well below the limit, or limiting the service to 8 exports at once does not stop the kills.
>
> **Why:** the added lookup is the trigger because it makes memory be held longer. Memory is the resource that runs out. A limit of 8 would protect the process, but capacity would be only $8 / 6 \approx 1.33$ exports per second. The other requests would still need to wait or be rejected.

This is the memory-pressure loop from Chapter 1. Here, saturation appears as killing and restarting, not as a visible line.

#### Misconception repair: "The busiest graph marks the bottleneck"

A busy graph is a **lead**, not a verdict.

| Case | What looked notable | What limited the work |
| --- | --- | --- |
| Booking | Full worker slots and request queue | Database connection pool |
| Thumbnails | Full workers, no explanation | Unmeasured log lock |
| Exports | Calm CPU and memory readings | Memory limit |

CPU utilization measures time spent computing. A request waiting for a connection, lock or reply consumes almost none. This is why CPU utilization does not predict tail latency.

The reverse also holds: CPU *can* be the bottleneck. A long average can hide short bursts where work waits for a core, so check CPU waiting before ruling it out.

### Exit Check (Production & Transfer)

Close the examples above. Do Part A before reading Part B.

#### Part A: instrument an unseen service

A parcel-quote service runs on 2 cores with 40 worker slots and a request queue of 24. Each request:

1. Checks a cache for a shipping price.
2. On a miss, calls an outside carrier. At most **8 carrier calls** can be in progress at once.
3. Writes an audit record to disk.
4. Returns the quote.

> [!question] Write the instrumentation and queries  
> Using pseudocode, record what you need to distinguish worker slots, the carrier-call limit, the disk and CPU. Include request outcomes and cache results. State which values belong in metrics and which belong in the wide event. Then list your queries.

> [!check]- Answer & Why  
> The core is the carrier-call limit:
>
> 
>
```python
price = cache.get(key_for(request))
result = "hit" if price is not None else "miss"
cache_lookups_total.inc(result=result)
event["cache_result"] = result

if price is None:
    outbound_waiting.add(1)
    t0 = now()
    try:
        outbound.acquire()            # waits for one of 8 slots
    finally:
        outbound_waiting.add(-1)
        waited = now() - t0
        outbound_wait_seconds.observe(waited)
        event["carrier_wait_s"] = waited

    outbound_in_use.add(1)
    t1 = now()
    try:
        price = carrier.fetch(request)
        cache.put(key_for(request), price)
    except CarrierError:
        outbound_errors_total.inc()
        raise
    finally:
        held = now() - t1
        outbound_hold_seconds.observe(held)
        event["carrier_hold_s"] = held
        outbound_in_use.add(-1)
        outbound.release()
```
>
> Also record:
>
> - **Requests:** a counter and duration histogram labelled by outcome.
> - **Workers:** busy slots, queue depth, queue wait and rejections.
> - **Disk:** utilization, writes waiting, write wait, write duration and errors.
> - **CPU:** utilization and work waiting for a core.
> - **Wide event:** request ID, build, outcome, total duration, queue wait, CPU time, cache result, carrier times and audit-write time.
>
> Queries, in neutral notation:
>
> 
>
```text
rate(requests_total) grouped by outcome
p99(request_seconds) grouped by outcome
value(workers_busy), value(request_queue_depth)
value(outbound_in_use), value(outbound_waiting)
p99(outbound_wait_seconds), p99(outbound_hold_seconds)
rate(cache_lookups_total{result="hit"}) / rate(cache_lookups_total)
value(disk_busy), value(disk_writes_waiting), p99(disk_wait_seconds)
value(cpu_busy), value(cpu_waiting)
```
>
> **Why:** a request ID in a metric label would create a new time series per request. It belongs in the event. Outcome and hit/miss have few possible values, so they are safe labels.

#### Part B: diagnose and defend

Deploy `v18` and a background file-compression job both started just before the slowdown.

| Line | Reading | Before | Now |
| --- | --- | --- | --- |
| M1 | All finished requests per second, including rejections | 40 | 40 |
| M2 | Successful requests per second | 40 | 16 |
| M3 | p99 latency of successes | 0.55 s | 4.0 s |
| M4 | CPU busy; no work waiting for a core | 40% | 16% |
| M5 | Disk busy | 30% | 92% |
| M6 | Audit writes waiting; p99 wait | 0; 3 ms | 0; 3 ms |
| M7 | Workers busy | 3 of 40 | 40 of 40 |
| M8 | Request queue | 0 of 24 | 24 of 24 |
| M9 | Cache hit ratio (share of lookups answered) | 90% | 0% |
| M10 | Carrier calls in progress | 2 of 8 | 8 of 8 |
| M11 | Callers waiting for a carrier slot | 0 | about 32 |
| M12 | p99 carrier call duration | 500 ms | 500 ms |

> [!question] Name it and defend it
>
> 1. Name the saturated resource, the likely trigger and the symptoms. Cite line numbers.
> 2. Account for the 4 s latency.
> 3. Explain why neither the CPU graph nor the disk graph overturns your claim.
> 4. State an observation that would disprove it.
> 5. Predict what happens if workers are doubled to 80 while load stays the same and the queue stays full.

> [!check]- Answer & Why  
> **1. Diagnosis**
>
> - **Saturated resource:** the 8 carrier-call slots (M10, M11).
> - **Likely trigger:** `v18` broke cache reuse (M9 and timing). For example, its cache key might now include something unique to each request. The readings do not prove that specific code fault, so inspect the change.
> - **Symptoms:** full workers, full queue and high latency (M7, M8, M3).
>
> Carrier calls take no longer than before (M12). The service is making far more of them: previously $40 \times 10\% = 4$ per second, now 40 per second wanting to call.
>
> **2. Arithmetic**
>
> Capacity is $8 / 0.5 = 16$ calls per second, matching M2.
>
> - Request queue: $24 / 16 = 1.5$ s.
> - Carrier-slot line: $32 / 16 = 2.0$ s.
> - Carrier call: 0.5 s.
>
> The total is 4.0 s, ignoring the small CPU and audit times. Little's law agrees: $(40 + 24) / 16 = 4$ s.
>
> **3. The other graphs**
>
> - CPU computes for 20 ms per request: $16 \times 0.02 = 0.32$ seconds each second, or 16% of two cores (M4). Waiting for a carrier slot uses no meaningful CPU.
> - The disk is busy, plausibly from compression, but audit writes are not waiting longer (M6). It deserves watching, but it does not explain this slowdown.
>
> **4. Disconfirming observation**
>
> Restore the old cache behavior on one canary instance and let its cache fill. If its hit ratio recovers but callers still queue for carrier slots and latency stays high, the claim is wrong or incomplete.
>
> **5. Doubling workers**
>
> Capacity remains 16 per second. More requests simply wait inside the service: $(80 + 24) / 16 = 6.5$ s. **Latency gets worse.**
>
> Raising the call limit to 20 would only match the 40 arrivals per second, leaving no spare capacity. It could also overload the carrier. Restoring cache reuse addresses the trigger.

**You have met the target if** you measured waiting and holding separately, chose the carrier slots, reproduced 16 per second, and explained both misleading graphs.

### Retention Anchors

**Core primitives**

- **Saturation localization:** follow the waiting, refusal or killing to the limited resource where it starts.
- **Metric-backed claim:** resource, readings, arithmetic and a way to be wrong.
- For each pool-like resource, measure slots, in use, waiting, wait time, hold time and errors.

**Causal edges**

- Longer hold time → lower capacity → line grows when arrivals exceed capacity.
- Downstream line → upstream workers stay occupied → upstream queue fills.
- Fewer completions → less computing → CPU can fall while latency rises.
- Lower cache hit ratio → more dependency calls → a previously adequate limit saturates.

**Boundary conditions**

- "Slots divided by hold time" assumes hold time stays the same as concurrency changes.
- A gauge read occasionally can miss brief peaks. Wait histograms and failure counters retain evidence between readings.
- An unmeasured resource has not been ruled out.
- A saturated resource is not necessarily the trigger.
- Your claim reaches only as far as your telemetry. A full connection pool alone does not prove the database is saturated.
