## A Search Method from Symptom to Cause

### Advance Organizer

**Goal.** Start from a failing service level objective (SLO, the reliability target users are owed) and narrow to a cause you can test. At every step, say **what you have ruled out**.

**What you bring (one line each):**

- **Running an incident:** one person commands, and reducing user harm comes before explaining it fully.
- **Golden signals dashboard:** latency, traffic, errors and saturation, read from overview to detail.
- **Joining signals:** a trace ID links a sampled request's trace to its logs and to example points on metrics.

**Two checklists used below:**

| Name | Applies to | Asks |
| --- | --- | --- |
| **RED** | a service | **R**ate of requests, **E**rror ratio, **D**uration |
| **USE** | a resource (CPU, memory, disk, a pool) | **U**tilization (how busy), **S**aturation (work waiting), **E**rrors |

**When to use this method.** Use it when users are being hurt, you have telemetry (recorded metrics, traces and logs), and nobody yet knows why. It searches for reliability faults. Security incidents belong to SecEng 04 and 05.

> [!question] Entry Prediction  
> Checkout is burning its error budget 18 times faster than sustainable. A separate alert says "database CPU 71%". The services wrote about 1,080,000 log lines in the last hour.
>
> A teammate starts reading the logs from the top, at 10 lines per second. What goes wrong, and where would you start instead?

> [!check]- Answer & Why  
> Reading one hour of lines takes $1{,}080{,}000 / 10 = 108{,}000$ seconds, which is **30 hours**. At burn rate 18, even an untouched 30-day budget lasts only $720 / 18 = 40$ hours. New lines also keep arriving.
>
> Start from the **symptom**: which user action is bad, how bad, and since when. The database CPU alert may be real, but nothing yet connects it to checkout users.

### Conceptual Why + Worked Example

A running system has thousands of things that *could* be wrong. Looking for "something odd" rarely ends, because a large system always has something odd in it. The faster approach is to **remove large groups of suspects** with cheap questions, then spend the expensive, detailed reading on what remains.

#### The incident

A shop's request path is:

`gateway → checkout → inventory, pricing, payment (one after another)`, and `payment → database`.

The SLO says 99.5% of checkout requests over 30 days must succeed **and** finish within 800 ms.

#### Step 0. State the SLO symptom

In the last hour there were 36,000 valid requests. Of these, 3,240 were bad (failed or slower than 800 ms).

$$
\text{burn rate} = \frac{3{,}240 / 36{,}000}{1 - 0.995} = \frac{0.09}{0.005} = 18
$$

**Symptom sentence:** "9% of checkouts have been failing or slow for the last hour, burning budget at 18×."

This is the first new idea, **the SLO symptom as the entry point**. It describes harm to users, so every later finding must explain it.

- **Rules out:** starting from alerts that have no shown link to checkout, such as the database CPU alert. That alert is set aside, not dismissed.
- **Still open:** every service, version and resource on the checkout path.

#### Step 1. RED for each service: *which service?*

The second new idea is **narrowing by service, version and resource**. Begin with the service. "Normal" means the same hour last week.

| Service | Rate (req/s) | Error ratio | p99 duration | Normal p99 |
| --- | --- | --- | --- | --- |
| gateway | 10 | 5.4% | 2,060 ms | 450 ms |
| checkout | 10 | 5.4% | 2,040 ms | 420 ms |
| inventory | 10 | 0.1% | 40 ms | 40 ms |
| pricing | 10 | 0.1% | 35 ms | 35 ms |
| **payment** | 10 | 5.4% | **2,000 ms** | 260 ms |

Why read all rows together? Gateway and checkout are slow too, but they *wait* for payment. Payment is the deepest service in this table that looks bad.

- **Rules out:** inventory and pricing (normal values). A traffic surge (10 req/s is the usual rate). A retry storm into payment (it receives one call per checkout, not two or three).
- **Still open:** payment itself, or something payment uses.

#### Step 2. Split by version: *which code?*

Payment is partway through a rolling replacement: 7 instances run v7 and 3 run v8, each taking an equal share of traffic. Both versions run during the same hour, so they face the same conditions.

| Payment version | Requests | Bad | Bad ratio |
| --- | --- | --- | --- |
| v7 | 25,200 | 54 | 0.2% |
| **v8** | 10,800 | 3,186 | **29.5%** |

The overall 9% was an average hiding a failing subset.

- **Rules out:** a problem hitting all of payment equally, including a generally slow database (v7 uses the same one and is healthy).
- **Still open:** something specific to v8 or its instances.

**Act now if you safely can.** If v8 is still inside its rollback safety window, the incident commander can order rollback here. The search continues on telemetry already recorded. You do not need the full explanation to reduce harm.

#### Step 3. Compare traces: *where does the time go?*

Open one slow v8 trace next to one healthy v7 trace. A comparison shows what is *different*, not merely what is large.

```plaintext
SLOW (v8)                                   start      duration
checkout.handle                             0 ms       1,740 ms
├─ inventory.reserve                        2 ms          38 ms
├─ pricing.quote                           41 ms          33 ms
└─ payment.charge                          75 ms       1,662 ms
   ├─ validate_input                  (+)   0 ms           5 ms
   └─ db.query                        (+)1645 ms          12 ms

HEALTHY (v7), payment part only
payment.charge                                            22 ms
   ├─ validate_input                  (+)   0 ms           5 ms
   └─ db.query                        (+)   6 ms          12 ms
(+) = time after payment.charge started
```

The v8 request has a 1,640 ms **unaccounted gap** before its database query begins.

- **Rules out:** slow query execution (12 ms in both), and time spent in inventory or pricing.
- **Still open:** what v8 was waiting for in the gap. A gap tells you *where* to look, not *why*.

#### Step 4. Ask the logs a specific question

Do not read the logs. **Query** them: `service = payment`, last hour, grouped by `version`. Payment writes one canonical request event per request, such as:

```json
{"service":"payment","version":"v8","instance":"pay-8c","trace_id":"4bf92f",
 "db_pool_wait_ms":1640,"db_query_ms":12,"duration_ms":1662,"outcome":"ok"}
```

A **connection pool** is a small, fixed set of open database connections. A request borrows one, uses it and returns it. If all are borrowed, the next request waits.

The query shows that 3,150 of the 3,186 bad v8 requests waited more than 750 ms for a connection. They are spread across all three v8 instances and across many customers. The typical v7 wait is 0 ms.

- **Rules out:** one bad machine, or one unusual customer.
- **Still open:** why v8's pool is so often empty.

This is the lesson of *Why Logging Everything Backfires* in action. Stable, well-chosen fields let one query replace a million lines.

#### Step 5. USE on each resource: *what is waiting?*

| Resource (per instance) | v7 | v8 |
| --- | --- | --- |
| CPU utilization | 34% | 22% |
| Memory, out-of-memory kills | 55%, none | 56%, none |
| Pool size | 10 | 10 |
| Pool connections in use | 0 or 1 | **10** |
| Requests waiting for the pool | 0 | **6** |

Notice that v8's CPU is **lower** although it is far slower. A waiting request uses almost no CPU, so CPU utilization does not predict tail latency (the slowest requests).

- **Rules out:** CPU and memory shortage, and a smaller pool configured in v8.
- **Still open:** why 10 connections are not enough for v8 at the same traffic.

#### Step 6. State a hypothesis, then try to break it

The third new idea is **hypothesis and disproof**. Write a mechanism, then write what you would see **if it were wrong**, *before* you look.

> **Hypothesis:** v8 keeps each connection borrowed long after its query finishes, so the pool fills and later requests wait.
>
> **Disproof:** if v8 returns connections within milliseconds, as v7 does, this is false.

Payment records how long each connection was held, at the moment it is returned. The average is **13 ms on v7** and **12 s on v8**. The hypothesis could have failed here, and it survived.

Little's law checks the size of the effect. Each v8 instance gets 1 request per second:

$$
\text{connections needed} = 1\ \text{req/s} \times 12\ \text{s} = 12 > 10\ \text{available}
$$

The next action is to read what v8 does with a connection after the query. Telemetry has reduced "somewhere in the shop" to one code path.

In *Name the Failure Mechanism from Raw Lines*, someone had already chosen the lines for you. Steps 0 to 5 are how you choose them.

#### The method in one picture

```mermaid
flowchart TD
    S["0. SLO symptom<br/>which users, how bad, since when"] --> R["1. RED by service<br/>clears services that look normal"]
    R --> V["2. Split by version<br/>clears the shared, healthy parts"]
    V --> T["3. Compare bad and good traces<br/>clears steps taking normal time"]
    T --> E["4. Query request events<br/>clears unaffected hosts and users"]
    E --> U["5. USE by resource<br/>clears resources with spare capacity"]
    U --> H["6. Hypothesis and its disproof"]
    H --> Q{"Disproving evidence<br/>found?"}
    Q -- "Yes: discard it" --> R
    Q -- "No" --> A["Act, and keep testing"]
    V -. "Safe rollback available" .-> M["Mitigate while searching"]
```

**Do experts find causes by scrolling through all the logs?** No. The method reads logs in step 4, after earlier steps have said which service, which version and which question. Raw lines still matter, but only a small, chosen set of them.

### Faded Example

Fill in blanks ① to ④ before opening the key.

**Setting:** `gateway → search → index`. The SLO says 99.9% of search requests succeed over 30 days. Search has six instances, three on v3 and three on v4.

**Step 0.** In the last hour, 1,440 of 72,000 requests failed. Burn rate is **①**.

**Step 1.** RED:

| Measured where | Rate (req/s) | Error ratio |
| --- | --- | --- |
| gateway, for its users | 20 | 2.0% |
| gateway, for its calls to search | 20 | 2.0% |
| search, by its own counters | 19.6 | 0.1% |
| index | 19.6 | 0.1% (normal) |

*Rules out (done for you):* index, and a traffic surge. *Note:* the caller and search disagree about search.

**Step 2.** Failed calls: 715 went to v3 instances and 725 to v4 instances. This rules out **②**.

**Step 3.** A failed trace shows the gateway's call span ending after 3 ms with "connection refused". There is **no span from search at all**.

**Step 4.** Failed gateway events, grouped by search instance, appear on all six, in bursts about 30 s long.

**Step 5.** USE:

| Search resource | Observation |
| --- | --- |
| CPU | 40% |
| Memory | each instance climbs to its limit in about 25 min, then drops sharply |
| Out-of-memory kills | 14 in the hour, 7 on each version |

The resource to suspect is **③**.

**Step 6.** Your hypothesis, plus one observation that would disprove it: **④**.

> [!check]- Answer & Why  
> **① 20.** The failed ratio is $1{,}440 / 72{,}000 = 2\%$, and the allowed ratio is $0.1\%$.
>
> **② A difference between v3 and v4.** Both fail about equally. It does *not* clear the code: both versions may share the same defect. Rolling back v4 to v3 would be unlikely to help.
>
> **③ Memory.** It reaches the limit, and the kills follow.
>
> **④ Hypothesis:** search processes grow to their memory limit and are killed. Traffic sent to a dead instance fails until the readiness probe removes it.
>
> **Disproof:** if failures occurred when no instance had just been killed, or on instances other than the killed one, this would be false.
>
> **Size check:** the probe runs every 10 s and needs 3 failures, so about 30 s of traffic hits a dead instance. Each instance gets $20 / 6 \approx 3.33$ req/s. So $14 \times 30 \times 3.33 \approx 1{,}400$ failures, close to the 1,440 observed.
>
> **Why search looked healthy:** a dead process cannot count the requests it never received, or send spans it never finished. Always compare with the **caller's** view.
>
> **Still unknown:** why memory grows. More memory or more instances may buy time, but neither explains the growth.

### Boundary Conditions & Failure Modes

A "ruled out" is only as good as the signal behind it. Reopen a suspect when one of these applies.

| Situation | How the method misleads | What to do |
| --- | --- | --- |
| Server-side metrics only | A dead or unreachable service looks healthy | Check the caller's metrics too |
| An average or service total looks normal | One version, instance or route may be failing | Split before clearing it |
| Head sampling kept few traces | "No bad trace" looks like "no problem" | Use events and metrics, and do not clear anything from absence |
| Context lost at a queue | The trace appears to end early | Join by message or request ID, then fix propagation |
| Very few requests | One failure swings ratios and percentiles | Read counts next to ratios |
| Only one version running | There is no healthy version to compare | Record "version not testable", not "version cleared" |
| Needed field not recorded | The gap cannot be explained | Say so, then add the measurement |

A surviving hypothesis is **not proven**. It is the best current explanation, and one new observation can still remove it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: slow fare quotes  
> Path: `gateway → quote → maps, tariff (one after another)`. SLO: 99% of quotes succeed within 500 ms over 30 days. Last hour: 18,000 requests, 1,800 bad. An alert says "tariff host CPU 92%".
>
| Service | Rate (req/s) | Error ratio | p99 | Normal p99 |
| --- | --- | --- | --- | --- |
| gateway | 5 | 3% | 1,040 ms | 200 ms |
| quote | 5 | 3% | 1,030 ms | 180 ms |
| maps | 5 | 2.9% | 1,000 ms | 90 ms |
| tariff | 5 | 0.1% | 40 ms | 40 ms |
>
> All maps instances run v9. Instances `maps-a` and `maps-b` have a p99 of 90 ms. `maps-c` has a p99 of 1,000 ms and receives all the bad requests.
>
> A slow trace: `quote.handle` 655 ms, containing `maps.route` on maps-c (620 ms, of which `load_road_data` from local disk is 600 ms) and `tariff.calc` (28 ms).
>
| Resource | maps-a | maps-c |
| --- | --- | --- |
| CPU | 35% | 18% |
| Disk busy | 20% | 99% |
| Disk reads waiting | 0 | 14 |
| Disk read errors, last hour | 0 | 40 |
>
> Work from symptom to hypothesis. State what each step rules out, give one disproof and choose a first mitigation.

> [!check]- Answer & Why
>
> 1. **Symptom:** 10% of quotes are bad. Allowed is 1%, so burn rate is 10.
> 2. **Service:** maps. This clears tariff despite its CPU alert, because its duration and errors are normal. It also clears a traffic surge, if 5 req/s is the usual rate (the table does not show normal rate, so check it).
> 3. **Version and instance:** all run v9, so version alone cannot be tested by comparison. Splitting by instance isolates maps-c. That clears a fault hitting all maps instances equally.
> 4. **Trace:** the time is in `load_road_data`. This clears tariff and most other work inside maps.
> 5. **Resource:** maps-c's disk is busy, has work waiting and reports errors. CPU is not short.
> 6. **Hypothesis:** maps-c's disk is faulty or overloaded, so reads queue and requests run into their deadline.
>
> **Disproof:** remove maps-c from traffic. If quotes stay slow, or slowness moves to requests on healthy disks, the hypothesis is wrong or incomplete.
>
> **Mitigation:** that same removal, after checking headroom. maps-a and maps-b would each take 1.5 times their traffic. If usage grows in proportion, CPU reaches about 53% and disk about 30%, which leaves room. This is an estimate, so watch their waiting work and p99.

> [!question] Transfer: late receipt emails  
> Checkout puts a message on a queue, and four consumer instances send receipt emails, one message at a time each. SLO: 99% of receipts are sent within 60 s.
>
> Ten minutes into the problem:
>
> - Arrival rate is 10 messages/s, as usual.
> - Processing errors are zero.
> - Processing duration is 1.0 s (normal 0.2 s).
> - Two instances run v2 and two run v3, and all four are equally slow.
> - CPU is 6%.
> - A trace shows a 6-minute gap between publishing and processing. Within processing, the call to the email provider takes 0.98 s.
>
> How does the method adapt? What is ruled out, what is your hypothesis, and what would disprove it?

> [!check]- Answer & Why  
> **Symptom:** receipts are *late*, not failing. An error graph alone would look healthy.
>
> **Adapted RED:** read processing rate, failures and duration for the consumer, plus **queue depth** and **oldest-message age**. The trace must carry context in the message metadata to show the waiting time.
>
> **Ruled out:** an arrival surge (10/s is usual), a v2/v3 difference (all equally slow) and CPU shortage (6%).
>
> **Resource:** the four consumer slots, all of which should be busy. Confirm this with a busy-slot measurement.
>
> **Hypothesis:** the provider call became slower, so consumers cannot keep up. Capacity is $4 / 1.0 = 4$ messages/s against 10 arriving. The backlog grows by 6/s, or about 3,600 messages in 10 minutes.
>
> **Disproof:** if the provider call still took its usual short time while total processing took 1.0 s, the slowness would be elsewhere.
>
> **Mitigation to consider:** by Little's law, keeping up needs $10 \times 1.0 = 10$ slots, and draining the backlog needs more than 10. Add consumers only while watching the provider. If each call gets slower or is refused, the provider cannot take the extra load.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A burning SLO | Write the symptom sentence before opening any detailed view |
| Several services look bad | Follow the call chain and compare self time with child time |
| More than one version running | Split by version in the same time window |
| A long trace gap | Query events and resources for what was being waited on |
| High latency with low CPU | Look for waiting: pools, queues, disks, downstream calls |
| A safe mitigation appears | Offer it to the commander without waiting for the full explanation |

**Invariants**

- The path is **symptom → service → version → resource → testable mechanism**. Traces and events connect those narrowings.
- Each step ends with two statements: **ruled out** and **still open**.
- A hypothesis needs an observation that could prove it wrong.

**Common error traps**

- Scrolling logs with no question.
- Treating the loudest alert as the symptom.
- Clearing a service from its own metrics when its callers disagree.
- Reading "no evidence recorded" as "did not happen".
- Looking only for evidence that agrees with your first idea.
