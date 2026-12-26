## Worked → Faded: A Full Cascading Outage

### Advance Organizer

**Goal.** Take a multi-service outage from the first alert to a proven recovery. A **cascading outage** is one where a failure in one part overloads the next, which then fails too.

**Use this procedure when** user-facing requests are failing, several components look unhealthy at once, and you cannot yet tell cause from effect.

**What you already have:**

- **Handoff (ch08.it04):** reliability faults stay with you, while signs of a security incident are handed to the security owners.
- **Postmortems (ch08.it05):** an incident should end in verifiable changes to the system.
- **Saturation cascades (ch06.it10):** work waiting on a full resource can spread failure to callers.
- **Safe deployment (ch07.it09):** changes should be introduced gradually, compared with a baseline, and be reversible.

**Three new tools in this unit:** a *cross-signal evidence chain*, a *cascade map*, and *recovery verification*.

#### The system (a constructed scenario)

A user's checkout travels `web → checkout → inventory → database`.

| Part | Normal behaviour |
| --- | --- |
| User traffic | 200 checkouts per second |
| `inventory` | 6 instances, each with a 512 MB memory limit |
| Worker slots | Each instance works on at most 40 requests at once; the rest wait in an unlimited queue in memory |
| Database connection pool | Each instance has 3 reusable connections; a request borrows one to run a query |
| Cache | Held in each instance's own memory, so a restart empties it. Entries expire after 300 s; 90% of requests are **hits** (answered from cache) |
| Database query | 200 ms |
| `checkout → inventory` | 500 ms timeout, up to 3 attempts, no pause between them |
| `web → checkout` | 1 s timeout, up to 3 attempts, no pause between them |
| Service level objective (SLO) | 99.9% of checkouts succeed over 30 days |

One connection finishes $1 / 0.2 = 5$ queries per second, so 18 connections finish at most 90. Normal demand is only the 10% of requests that miss the cache: $200 \times 0.10 = 20$ queries per second.

> [!question] Entry Prediction  
> At 14:00 a configuration change cuts cache expiry from 300 s to 5 s. Errors soar. At 14:10 the team rolls the change back successfully. What will the error ratio be at 14:14, and why?

> [!check]- Answer & Why  
> It stays near its peak (97% in this scenario). The change started the failure, but by 14:10 retries and repeated restarts are keeping it going. This is the metastable failure from ch06.it08: a **stable bad state** that survives removal of its trigger. If you predicted a quick recovery, you assumed that whatever started a failure is also what sustains it.

---

### Conceptual Why + Worked Example

Each step below answers one question and narrows the next. The queries use a generic notation, not any product's syntax:

- `events | where … | group by … | count` reads left to right: take request events, filter, bucket, summarise.
- `rate(name{label="x"})` is the per-second increase of a counter, filtered by a label.

#### Step 1: Start from what users feel

*Why:* many internal graphs look alarming during a cascade. The SLO symptom tells you which failure matters.

```text
events
| where service="web" and route="/checkout" and time in 13:55..14:06
| group by minute
| count, error_ratio
```

The error ratio is 0.04% at 13:59 and 98% from 14:02. The burn rate is $0.98 / 0.001 = 980$. At that rate, a full 30-day error budget lasts about $43{,}200 / 980 \approx 44$ minutes. The page fired at 14:03, and an incident commander was named at 14:04.

#### Step 2: Narrow by dependency and by change

*Why:* a call chain fails upward, so the service reporting errors is often not the one causing them.

```text
events
| where service="checkout" and outcome="error" and time in 14:02..14:06
| group by dependency, error_type
| count
```

99% of errors are `inventory` timeouts. Deploy markers show one change near the onset: `inventory` moved from configuration `cfg-41` to `cfg-42` at 14:00, on all six instances at once.

#### Step 3: Open one failing request

*Why:* totals say *where*; a trace shows *how the time was spent*. The trace ID comes from one of the failed events.

```text
span                              start→end (ms)   result
web POST /checkout                   0 → 1000      timeout
  checkout POST /reserve             5 → 1515      error
    call inventory, attempt 1       10 →  510      timeout
      inventory GET /stock          12 → 4112      ok, nobody listening
        (no child span)             12 → 3912      3,900 ms gap
        db.query                  3912 → 4112      200 ms
    call inventory, attempt 2      510 → 1010      timeout
    call inventory, attempt 3     1010 → 1510      timeout
```

Read three things from it:

1. The query still takes 200 ms, so "the database got slower per query" is disproved.
2. Almost all the time is an unaccounted gap before the query.
3. `inventory` keeps working long after its caller left. `checkout` also starts attempt 3 after `web` has given up. Both are **wasted work**.

#### Step 4: Fill the gap with event fields

*Why:* a gap means something happened that no span measured. The wide events record two waits: `queue_wait_ms` (for a worker slot) and `db_wait_ms` (for a connection).

```text
events
| where service="inventory" and time in 14:02..14:06
| group by config_version, cache_hit
| count, p50(queue_wait_ms), p50(db_wait_ms), p50(duration_ms)
```

Run the same query over 13:55–13:59 for a baseline.

| Config | Cache | Share of requests | Queue wait | Connection wait | Duration |
| --- | --- | --- | --- | --- | --- |
| `cfg-41` (baseline) | hit | 90% | 0 ms | 0 ms | 5 ms |
| `cfg-41` (baseline) | miss | 10% | 0 ms | 0 ms | 200 ms |
| `cfg-42` | hit | 30% | 2,000 ms | 0 ms | 2,005 ms |
| `cfg-42` | miss | 70% | 2,000 ms | 1,900 ms | 4,100 ms |

Even cache hits are slow. Misses hold worker slots while waiting for connections, so *every* new request queues behind them.

Demand is now $200 \times 0.70 = 140$ queries per second against a limit of 90, before counting any retries.

#### Step 5: Confirm the resource and the multiplier

*Why:* traces and events suggested a full connection pool. Metrics can check that across all instances.

- Connections in use: 3 of 3 on each running instance.
- CPU: 30%, down from 35%. Requests are waiting, not computing, so **CPU does not predict this tail latency**.
- Memory: rising until out-of-memory (OOM) kills. Restarts are climbing, and about 3 of 6 instances are ready on average.

Now measure amplification from the **caller's** counter, which survives when `inventory` instances die:

```text
rate(client_requests_total{service="checkout", dependency="inventory"})
/ rate(requests_total{service="web", route="/checkout"})

= 1,620 / 200 = 8.1
```

Three attempts at each of two layers allows $3 \times 3 = 9$. The system is close to that ceiling.

#### Step 6: Write the cross-signal evidence chain

A **cross-signal evidence chain** is a series of causal claims in which each link names its signal, what joins it to the previous link, and what would disprove it. No single signal carries the whole story.

| Claim | Signal | Joined by | Would be disproved if |
| --- | --- | --- | --- |
| Users are failing | `web` events | Time window | Errors were within SLO |
| Because `inventory` calls time out | `checkout` events | Time window, request ID | Errors named another dependency |
| Because requests wait in `inventory` | Trace, `inventory` events | Trace ID | Time were spent computing or querying |
| Because connections are all busy | Pool metrics | Instance, time | Connections were free |
| Because cache misses rose | `inventory` events | `config_version` | Hit ratio were unchanged |
| Starting with `cfg-42` | Deploy marker | Time | Errors began before 14:00 |

#### Step 7: Draw the cascade map

A **cascade map** is a diagram of which failure causes which. It marks the **trigger**, the **symptom** and any **loop** that feeds itself. The evidence chain justifies its arrows. This is the draft at 14:09.

```mermaid
flowchart TD
    T["TRIGGER: cfg-42 cuts cache expiry"] --> M["Cache misses rise"]
    M --> P["Database connections all busy"]
    P --> W["Requests queue for worker slots"]
    W --> TO["Callers time out"]
    TO --> S["SYMPTOM: checkouts fail"]
    TO --> R["Callers retry, 8.1x load"]
    R -->|"loop A"| W
    W --> O["Memory fills, instances OOM"]
```

#### Step 8: Apply the first mitigation and record it

**Action:** roll `inventory` back to `cfg-41`.

*Why this first:* the change matches both the timing and the mechanism, it is one declarative edit, and it changes no data or message format, so reversing it is safe. You do not need a complete explanation to take a safe step.

*Boundary check:* the change is a known, attributable deployment, with no sign of unauthorised access. This remains a reliability incident.

| Time | Live incident log |
| --- | --- |
| 14:03 | Page: checkout burn rate |
| 14:04 | Commander named |
| 14:09 | Hypothesis: `cfg-42` cache expiry saturates connections; retries amplify |
| 14:10 | Rollback to `cfg-41` started. Expect misses, queueing and errors to fall |

Writing down the **expected effect** matters. It lets the next observation prove you wrong.

---

### Faded Example

It is 14:14. The rollback reports success, but checkouts still fail. You finish the incident.

**Available fields on `inventory` events:** `time`, `instance`, `config_version`, `cache_hit`, `uptime_s` (seconds since that instance started), `queue_wait_ms`, `outcome`. **Metrics:** the two request counters from Step 5, `ready_instances`, `restarts_total`.

> [!question] Faded Step 1: Did the rollback take effect, and what is the load now?  
> Write one event query and one metric expression.

> [!check]- Answer & Why
>
> 
>
> ```text
> events
| where service="inventory" and time in 14:12..14:14
| group by instance, config_version
| count
>
> rate(client_requests_total{service="checkout", dependency="inventory"})
> / rate(requests_total{service="web", route="/checkout"})
> ```
>
> Every event shows `cfg-41`, and amplification is still about $1{,}600 / 200 = 8$.
>
> *Why both:* "rollback succeeded" is a statement about the deployment tool. The first query checks what is actually running. The second shows that removing the trigger did not remove the load. Events only come from finished requests, so also check that all six instance names have appeared at some point.

> [!question] Faded Step 2: What else is sustaining the failure?  
> Restarts keep climbing, and the overall hit ratio is 8%. Write a query that links the low hit ratio to restarts. Add the missing loop to the cascade map. Then decide: would stopping retries **alone** be enough?

> [!check]- Answer & Why
>
> 
>
> ```text
> events
| where service="inventory" and time in 14:11..14:14
| group by instance, bucket(uptime_s, 10)
| count, hit_ratio, p50(queue_wait_ms)
>
> rate(restarts_total{service="inventory"}) by (instance)
> ```
>
> Instances restart roughly every 20 s and have very low hit ratios for their short lives.
>
> **Loop B:** queue grows → OOM kill → restart with empty cache → more misses → connections busy → queue grows. Fewer ready instances push the same direction.
>
> **Retries off alone is not enough.** With an empty cache, every request needs a query, so six instances can serve only 90 per second. Three instances can serve 45. Real demand is 200. Even at 8% hits with six instances, capacity is $90 / 0.92 \approx 98$. Both loops must be broken.

> [!question] Faded Step 3: Choose the remaining mitigation  
> List the actions in order. Pick an admission limit (the maximum requests per second that `inventory` accepts) that is safe with an **empty** cache. What user error ratio do you expect while it applies?

> [!check]- Answer & Why
>
> 1. **Admission limit of 80 per second** across `inventory` (about 13 per instance), applied before requests enter the queue. Reject the excess quickly with a final, non-retryable error. Also bound the queue and drop requests older than the caller's 500 ms timeout.
> 2. **Set retries to zero** (one attempt) at both `web` and `checkout`.
> 3. Observe before changing anything else.
>
> *Why 80:* it is below the empty-cache capacity of 90, so queues can drain even if nothing is cached. That capacity assumes all six instances are running; watch them return.
>
> *Why both actions:* the limit protects memory whatever callers do. Removing retries stops the timeouts and rejections from multiplying. Applying retries-off first is also defensible, but judge the result only when both are in place.
>
> **Expected user error ratio:** $1 - 80/200 = 60\%$. You are deliberately rejecting requests so that the accepted ones succeed. That is higher **goodput** (useful completed work).

> [!question] Faded Step 4: Is it over?  
> Snapshot at 14:22: errors are down from 98% to 60%, amplification is 1.0, 6 of 6 instances are ready, there have been no restarts for 3 minutes, and the hit ratio is 35%. A colleague says, "Errors dropped. Close the incident." Respond, then write the recovery check.

> [!check]- Answer & Why  
> **Not over.** A 60% error ratio is a burn rate of 600, and the emergency limit is still rejecting most users. Removing the limit now would give a capacity of only $90 / (1 - 0.35) \approx 138$ per second against 200 arriving. The queue would grow and the loops could restart.
>
> **Restore in steps.** At hit ratio $h$, connection capacity is $90 / (1 - h)$ requests per second.
>
| Raise limit to | Minimum needed $h$ | Chosen gate, with margin |
| --- | --- | --- |
| 130 per second | 0.31 | $h \ge 0.50$ (capacity 180) |
| Above normal traffic | 0.55 | $h \ge 0.80$ (capacity 450) |
>
> At each step, abort to the previous limit if connection waits or errors among *accepted* requests rise.
>
> Then restore retries at **one** layer only, with exponential backoff, jitter and a retry budget of 10% of traffic.
>
> **Recovery check.** All of these must hold together for 15 minutes:
>
| Condition | Pass value | What it rules out |
| --- | --- | --- |
| Traffic is normal, emergency limit lifted | About 200 per second | "Healthy" only because load is low or rejected |
| User error ratio | At most 0.1% | Still spending budget faster than the SLO allows |
| Amplification | At most 1.1 | A live retry loop |
| Connection and queue waits | Near baseline | Hidden backlog |
| Ready instances, restarts | 6 of 6, zero | Shrunken capacity |
| Hit ratio | At least 85% | A still-cold cache |
| Telemetry | All 6 instances reporting | Silence mistaken for health |
>
> *Why 15 minutes:* it covers three 300 s expiry periods. Entries loaded together during refill can expire together and cause a stampede.

**Recovery verification** is this written test: fixed pass conditions, measured over a sustained period, under normal conditions. The **first drop in errors only shows that a mitigation had an effect**. It does not show that the system can stand without it.

A cleared page is not enough either. A burn-rate threshold of 14.4 corresponds to a 1.44% error ratio, which is far above the 0.1% this SLO allows.

---

### Boundary Conditions & Failure Modes

| Situation | Why the worked sequence breaks | What to do |
| --- | --- | --- |
| No recent change | There is nothing to roll back | Start with a brake on the loop: retry limit or load shedding |
| Rollback is unsafe (new data or message format is already written) | Old code may be unable to read it | Contain load first; then fix forward (release a corrected version) |
| Instances die before reporting | Events and spans for killed requests are missing | Use caller-side counters and events |
| Traces are sampled | The one you need may be absent | Rely on events and metrics for proportions; use traces for mechanism |
| Someone enables verbose logging | Extra volume adds load and delays telemetry | Add a specific field to answer a specific question |
| Rejections are expensive or retried | Shedding adds work instead of removing it | Reject early and cheaply, and mark the error final |

**Why did no automated rollback gate (ch07.it04) stop this?** The configuration went to all instances at once. There was no canary and no concurrent baseline, and the change never passed through a gate.

Postmortem action: route configuration changes through the same canary steps as code. It is verifiable: a test change to `inventory` configuration must reach one instance first and halt on a failed gate or missing telemetry.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: seat booking  
> `booking` calls `seat-map`, which has 4 instances. Each has 10 database connections, and a query takes 100 ms. Version `v7` runs 1 query per request. Normal traffic is 250 requests per second.
>
> Version `v8`, which runs 2 queries per request, was deployed and then rolled back. All instances now run `v7`, but failures continue. `booking` makes up to 4 attempts and `seat-map` receives 1,000 per second. Only 2 instances are ready. Their readiness probe runs a database query with a 1 s timeout, and it fails while waiting for a connection. CPU is 25%.
>
> Identify the trigger and the sustaining loops. Order your mitigations. State your recovery check.

> [!check]- Answer & Why  
> **Capacity.** Each connection finishes 10 queries per second, so each instance finishes 100.
>
> - `v8` with 4 instances: $400 / 2 = 200$ requests per second, below 250. This is why the deployment triggered failure.
> - `v7` with 4 instances: 400. With 2 ready instances: 200.
>
> **Loops.**
>
> - Retries: overload → timeouts → 4 times the load → more overload.
> - Probe: busy connections → readiness fails → fewer instances receive traffic → the rest get busier.
>
> **Mitigation.**
>
> 1. Cut retries to one attempt: 1,000 falls to 250. This is still above the 200 that two instances can serve.
> 2. Limit admission to about 160 per second, below the two-instance capacity, so waits fall.
> 3. Change the readiness probe so it does not depend on getting a database connection. Confirm 4 of 4 ready.
> 4. Raise the limit in steps, then restore retries with backoff, jitter and a budget.
>
> **Recovery check, sustained for 10 minutes or more:** about 250 requests per second with no emergency limit; errors within the SLO; amplification at most 1.1; connection waits at baseline; 4 of 4 continuously ready; every instance reporting.
>
> *Why CPU misleads:* the limiting resource is connections, and waiting uses almost no CPU.

> [!question] Transfer: the errors are gone  
> A login service puts one-time passcode messages on a queue, and workers send them. After an outage, the login API's error ratio is back to 0.01%. The queue holds 90,000 messages. New messages arrive at 100 per second, workers send 120 per second, and each passcode expires 5 minutes after creation. Messages are sent oldest first. Has the service recovered?

> [!check]- Answer & Why  
> **No.** The API only measures whether a message was accepted, not whether the user received a usable code.
>
> The backlog shrinks by $120 - 100 = 20$ per second, so draining takes $90{,}000 / 20 = 4{,}500$ s, or 75 minutes. A new message waits behind about $90{,}000 / 120 = 750$ s of work, which is 12.5 minutes. It expires before it is sent.
>
> **Mitigation:** discard expired messages without sending them. Users can request a new code, so this loses nothing usable. Never apply the same rule to work that must not be lost, such as payments.
>
> **Recovery check:** oldest-message age is well within the 5-minute validity and stable, queue depth is near baseline, the share of codes delivered before expiry meets its target, and arrivals are at normal volume.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Many components failing | Start from the user-facing SLO symptom |
| A trace gap | Look for an unmeasured wait |
| A change matching onset and mechanism | Roll it back if that is safe |
| Trigger removed, failure continues | Find the loop and brake it |
| Errors first drop | Run recovery verification |

**Invariants**

- Every causal arrow needs a signal and a way to be disproved.
- The thing that starts a failure may differ from the thing that sustains it.
- Recovery is judged at normal traffic with temporary protections removed.

**Common traps**

- Reading low CPU as spare capacity.
- Trusting "rollback succeeded" without checking the running version.
- Counting only finished requests while instances are being killed.
- Declaring success while users are still being rejected.
- Treating a quiet dashboard as healthy when telemetry may be missing.
