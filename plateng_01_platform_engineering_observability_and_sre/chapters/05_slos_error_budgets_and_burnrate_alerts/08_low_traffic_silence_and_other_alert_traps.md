## Low Traffic, Silence and Other Alert Traps

### Advance Organizer

You can now build burn-rate alerts. This unit covers where their arithmetic misleads you:

- **Too few requests:** one unlucky request looks like a disaster.
- **No requests:** a disaster looks like nothing at all.

**Refresher (ch05.it06):** a multiwindow, multi-burn-rate alert fires only when burn rate is above a threshold in both a long window (real budget has been spent) and a short window (it is still happening).

This unit uses these settings for a 30-day SLO (service level objective, the success target over a period).

| Tier | Long window | Short window | Burn-rate threshold | Response |
| --- | --- | --- | --- | --- |
| Fast | 1 hour | 5 minutes | 14.4× | **Page** (interrupt a person now) |
| Medium | 6 hours | 30 minutes | 6× | Page |
| Slow | 3 days | 6 hours | 1× | **Ticket** (handle in working hours) |

> [!question] Entry Prediction  
> Both services below have a 99.9% success target. Commit to yes or no for each.
>
> 1. A service receives 10 requests an hour. At 03:07 **one** request fails. Does the fast-tier alert page someone?
> 2. A busy service stops receiving requests because of a routing mistake. Users cannot use it for 30 minutes. Does its error-ratio alert page someone?

> [!check]- Answer & Why
>
> 1. **Yes.** One failure in 10 is a 10% error ratio. The budget fraction is 0.1%, so burn rate is 10% / 0.1% = 100×, far above 14.4×.
> 2. **No.** With no requests reaching the service, it records no failures. The alert has nothing to divide.
>
> The first alert is loud about very little. The second is quiet about a great deal.

### Intuition to Formalism (Concreteness Fading)

#### Concrete trace A: the 03:00 page

`invoice-export` serves about 10 requests an hour.

```text
03:01:41  request_id=r-4410  outcome=success  duration_ms=420
03:07:41  request_id=r-4411  outcome=error    duration_ms=5000  error=timeout
03:08:00  PAGE      burn(1h)=100x  burn(5m)=1000x  threshold=14.4x
03:13:00  RESOLVED  (nobody did anything)
```

The 5-minute window held one request, and it failed: 100% errors, or 1000×. When that request aged out of the window, the page cleared itself.

This is **small-count noise**: when a window holds few events, each single event moves the ratio in a huge step. With 10 requests, the error ratio can be 0% or 10%, with nothing in between.

The arithmetic is not wrong. This service gets about 7,200 requests in 30 days, so its error budget is 7.2 failures. One failure really does spend about 14% of it. What one failure *cannot* tell you is whether anything is still broken.

#### Concrete trace B: the silent outage

`checkout-api` normally serves 50 requests per second. At 14:02 a routing change sends its traffic to an address where nothing is listening.

| Time | Requests/s at the service (5 min) | 5-min error ratio | 1-hour error ratio | Alert |
| --- | --- | --- | --- | --- |
| 14:00 | 50 | 0.04% | 0.04% | quiet |
| 14:02 | *routing change deployed* |  |  |  |
| 14:10 | 0 | **no value** (0 ÷ 0) | 0.04% (old traffic) | quiet |
| 14:30 | 0 | **no value** | 0.04% (old traffic) | quiet |

Users see errors, but those errors happen at the router, before the service. The service's health endpoint still answers the platform's probes, which call it directly. So liveness and readiness both pass. A customer complaint is what finally reveals the outage.

This is **missing-data blindness**: an alert built from events cannot react when the events stop arriving. In many alerting systems, a condition with no value simply does not fire. Some dashboards even draw it as 0% errors. Check how yours behaves.

#### Representation: what a ratio alert should ask

```mermaid
flowchart TD
    A["Look at the window"] --> B{"Any events at all?"}
    B -- "No" --> C{"Was traffic expected now?"}
    C -- "Yes" --> D["Alert on the silence itself"]
    C -- "No" --> E["Quiet is normal"]
    B -- "Yes" --> F{"Burn over threshold in both windows?"}
    F -- "No" --> G["No alert from this tier"]
    F -- "Yes" --> H{"Enough events to act on?"}
    H -- "No" --> I["Do not page; leave to the ticket tier"]
    H -- "Yes" --> J["Page or ticket as the tier says"]
```

#### Abstract rule

Let $N$ be the number of events in a window, $T$ the success target, and $B$ the burn-rate threshold. **A single failure crosses the threshold on its own when:**

$$
\frac{1}{N} > B \times (1-T) \quad\Longleftrightarrow\quad N < \frac{1}{B \times (1-T)}
$$

For the fast tier ($B = 14.4$):

| Target | One failure crosses 14.4× if the 1-hour window holds |
| --- | --- |
| 99% | fewer than 7 requests |
| 99.9% | fewer than 70 requests |
| 99.99% | fewer than 695 requests |

A stricter target makes this trap wider. At 99.99%, even a service with several hundred requests an hour can be paged by one failure.

Two invariants to keep:

1. **A ratio is only as trustworthy as the count underneath it.**
2. **A ratio with nothing underneath it says nothing, which is different from saying "healthy."**

### First-Principles Mechanism & Misconceptions

#### Why the short window does not save you

The short window exists to confirm that a problem is *still happening*. It does not confirm that the problem is *big*. It holds fewer events than the long window, so a single recent failure produces an even larger ratio there. Both conditions pass together.

At very low traffic the short window has a second problem: it is often empty. At one request every 6 minutes, a 5-minute window sometimes contains nothing. During a real outage the alert can then switch on and off repeatedly.

#### The repair for small counts: a minimum event count

A **minimum event count** is an extra condition: do not act on the ratio until the window holds at least a chosen number of events. You can count two different things, and the choice matters.

| Floor on | Condition added | Effect at 10 requests/hour |
| --- | --- | --- |
| **All** events | at least 70 requests in 1 hour | Never satisfied. A 100% outage can never page through this tier. |
| **Failed** events | at least 3 failures in 1 hour | One stray failure is ignored. A total outage still pages. |

#### Worked example: repair `invoice-export`

**Goal:** one isolated failure must not wake anyone, but a total outage must.

1. **Measure the problem.** A 1-hour window holds about 10 requests, well under 70. So one failure crosses the fast threshold. *Why first:* this shows whether you need a floor at all.
2. **Reject a floor on all events.** Traffic never reaches 70 an hour. *Why:* that would trade noise for total blindness.
3. **Require at least 3 failures in the long window, on both paging tiers.** *Why:* one or two stray failures no longer page. In a total outage, the third failure arrives after roughly 12 to 18 minutes, assuming evenly spaced requests.
4. **Lengthen the fast tier's short window from 5 to 30 minutes.** *Why:* it now holds about 5 requests, so it does not keep emptying during an outage.
5. **Keep the ticket tier without a floor.** One failure among 720 requests in 3 days is a burn rate of about 1.4×, so it opens a ticket. *Why:* the failure is still seen, at a calmer urgency.
6. **State the cost.** Two failures, about 28% of the monthly budget, can occur without any page. *Why:* a floor buys quiet by giving up some early detection, and the owner should accept that knowingly.

**One more boundary:** a count floor counts events, not separate problems. One user whose client retries twice can produce all 3 failures. Filtering the request events by user ID shows whether you are looking at one user or many.

> [!question] Faded example: your turn  
> `report-renderer` has a 99.5% target and about 8 requests an hour.
>
> 1. One request fails. What is the 1-hour burn rate, and does it cross 14.4×?
> 2. Below how many requests per window can one failure cross 14.4×?
> 3. Would you put a floor on all events or on failed events? Why?
> 4. With a floor of 3 failures, what share of the 30-day budget can be spent without reaching the floor?

> [!check]- Answer & Why
>
> 1. Ratio = 1/8 = 12.5%. Burn = 12.5% / 0.5% = **25×**, so yes.
> 2. $1/(14.4 \times 0.005) \approx 13.9$, so **fewer than 14** requests.
> 3. **Failed events.** A floor of 14 total requests would never be met at 8 an hour, so the tier could never fire.
> 4. Requests in 30 days = 8 × 720 = 5,760. Budget = 0.5% × 5,760 = 28.8 failures. Two unpaged failures are **about 7%** of budget. The same floor is much cheaper here than for `invoice-export`, because this budget holds more failures.

#### Misconception: "No errors reported means the service is healthy"

**Predict.**

> [!question] Predict  
> A service's process is killed for using too much memory, restarts, and is killed again, over and over. It never stays up long enough to finish a request. What does its own error counter show?

> [!check]- Answer & Why  
> Possibly **no errors at all**. Recording an error takes a running process that reaches the line of code that records it. An out-of-memory kill stops the process before that happens. You may see no readings, or counters that keep restarting from zero.

**Refute.** "No errors reported" only means that no error report arrived. That is true of a healthy service, and also of an unreachable, dead or stuck one.

**Repair.** Treat health as something that needs *positive evidence*: expected traffic arriving and succeeding. Distinguish **zero** (a reading arrived and said 0) from **no data** (no reading arrived).

| Kind of silence | What you see | What can catch it |
| --- | --- | --- |
| Requests never reach the service | Request rate falls to zero | Alert on zero traffic when traffic is expected; test requests from outside |
| Process dead or crash-looping | Readings missing or restarting | Alert on missing readings and on restarts |
| Requests hang and never finish | No completion events | In-flight work gauge; timeouts seen by the caller |
| Telemetry delivery broken | No data, though users are fine | Alert on missing data; compare with the caller's view |
| Nobody is using it right now | Zero requests | Nothing to fix |

A **scheduled test request** (a script that calls the service on a timer) gives a quiet service something to measure. Keep its results separate from user results. If 60 passing test calls are mixed with 10 failing user calls, the ratio reads about 14% while every real user is failing. A test call also checks only the path it exercises.

### Contrasting Cases

All cases use a 99.9% target.

| Case | Evidence in the last hour | Naive reading | Better reading |
| --- | --- | --- | --- |
| **A. Stray failure** | 1 failed of 10 | 100× burn, page | Too little evidence to page; ticket |
| **B. Real low-traffic outage** | 10 failed of 10 | 1000× burn, page | Page: failures are repeated and continuing |
| **C. Busy service, one failure** | 1 failed of 180,000 | About 0.006× | No action; the count already protects you |
| **D. Silent outage** | Weekday afternoon, traffic drops from 50/s to 0 | No errors, healthy | Page on unexpected silence |
| **Non-example** | Office-hours tool, 0 requests at 03:00 Sunday | Silence, so page | Normal: no traffic was expected |

A and B differ in how much evidence there is. D and the non-example look identical in the data; only your **expectation of traffic** separates them.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why requiring both a long and a short window does not stop a single failure from paging a low-traffic service.

> [!check]- Answer & Why  
> Both windows compute a ratio from whatever events they hold. The short window holds fewer, so one recent failure gives an equal or higher ratio there. The short window tests whether the failure is recent, not whether there is enough evidence.

> [!question] 2. Discrimination  
> Name the trap in each, or say there is none.  
> (a) A payment service shows 0 errors and 0 requests at noon on a busy day.  
> (b) A search service shows 0 errors at 200 requests per second, and results are returned.  
> (c) An admin tool shows a 25% error ratio from 4 requests.

> [!check]- Answer & Why  
> (a) **Missing-data blindness.** Zero errors is meaningless when expected traffic is absent.  
> (b) **No trap of either kind.** There is plenty of positive evidence of success. It could still hide a failing subset, which is a different problem.  
> (c) **Small-count noise.** It is 1 failure, and the ratio can only move in 25-point steps.

> [!question] 3. Novel transfer: a queue  
> A producer adds jobs to a queue, and a consumer processes them. The only alert is on the consumer's job error ratio. The consumer enters an out-of-memory crash loop. Will the alert fire? What would you add?

> [!check]- Answer & Why  
> **Do not expect it to.** Jobs that never finish are never counted as failures. Add alerts on **oldest-message age** and queue depth, which grow precisely because work is not being done, and on restarts or missing consumer readings. Age is especially useful at low traffic: a single stuck job keeps getting older even if depth stays at 1.

> [!question] 4. Novel transfer: a stricter target  
> A team raises its target from 99.9% to 99.99%. The 1-hour window holds 500 requests. One fails. What changes?

> [!check]- Answer & Why  
> Ratio = 0.2%. At 99.9% the burn rate is 2×, below the fast threshold. At 99.99% it is **20×**, so one failure can now page. The service did not get worse; the allowed failure fraction became ten times smaller. A stricter target has an operating cost.

> [!question] 5. Spiral link: ch01.it06, Trace 5: The Missing Span  
> A trace shows a caller's span that timed out, but no span from the service it called. Why is that absence not proof that the request never arrived? Give two explanations and how you would tell them apart.

> [!check]- Answer & Why  
> A span is normally sent after it **ends**, so a process killed or stuck mid-request may never send one. Other explanations include a request that never arrived, lost trace context, sampling, or a broken telemetry path.
>
> To separate "killed" from "never arrived", check the callee for restarts or out-of-memory kills at that time, and check network or router records for delivery. As with silent alerts, a gap is a question that needs independent evidence.

### Retention Anchors

**Primitives**

- **Small-count noise:** with few events, one event swings the ratio enormously.
- **Missing-data blindness:** no events means no ratio, so the alert stays quiet.
- **Minimum event count:** an evidence floor before acting on a ratio.

**Causal edges**

- Fewer events → bigger step per failure → one failure can cross the threshold.
- Stricter target → smaller allowed fraction → more services exposed to that effect.
- Floor on all events set above real traffic → tier can never fire.
- Events stop → ratio has no value → burn alert cannot detect the outage.

**Refuted**

- ~~"No errors reported means the service is healthy."~~ Health needs positive evidence.
- ~~"The short window filters out one-off failures."~~ It only checks that they are recent.

**Next:** you will work from a user journey through to working alerts, first with full guidance and then with less.
