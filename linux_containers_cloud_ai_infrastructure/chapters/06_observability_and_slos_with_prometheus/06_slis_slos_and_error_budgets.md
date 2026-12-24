## SLIs, SLOs, and Error Budgets

### Advance Organizer

**Where you are.** You can already collect request counters and latency histograms with Prometheus. This unit answers the next question: **"Are those numbers good enough?"**

**Prerequisite refreshers**

- **Percentiles and histograms (ch06.it03):** p99 latency is the time that 99% of requests finish within, and a histogram stores cumulative counts of requests at or below fixed boundaries called buckets.
- **Percentages:** 0.1% of 2,000,000 is $0.001 \times 2{,}000{,}000 = 2{,}000$.

**The problem solved.** "The checkout should be reliable" cannot be checked. After this unit you can turn it into a measurement, a target, and a count of how many failures are still acceptable.

**Plain-language terms used below**

| Term | Meaning |
| --- | --- |
| **User journey** | One thing a person is trying to get done, such as "place my order" |
| **Event** | One countable attempt, here usually one HTTP request |
| **Window** | The stretch of time you judge, such as 30 days |
| **Rolling window** | A window that always means "the most recent N days" |
| **Downtime** | Time during which the service is not working for users |

> [!question] Entry Prediction  
> A checkout service promises that 99.9% of requests succeed over 30 days. Traffic is steady.
>
> 1. If it fails **completely**, roughly how long can the outage last before the promise is broken: 43 seconds, 43 minutes, or 7 hours?
> 2. Would changing the target to 100% make this a better-run service? Write down one reason.

> [!check]- Answer & Why
>
> 1. **About 43 minutes.** The promise permits 0.1% failure, and 0.1% of the 43,200 minutes in 30 days is 43.2 minutes.
> 2. **Usually not.** A 100% target permits zero failures. One failed request breaks it, so every deploy or configuration change risks breaking the promise. Misconception Repair below develops this.

### Concrete-to-Abstract Model

#### 1. Grounded case: eight requests

The journey is **"a shopper places an order"**, served by `POST /checkout`. Here are eight entries from a request log.

| # | Request | Status | Time | Did the shopper's attempt work? |
| --- | --- | --- | --- | --- |
| 1 | `POST /checkout` | 200 | 120 ms | Yes |
| 2 | `POST /checkout` | 200 | 95 ms | Yes |
| 3 | `POST /checkout` | 503 | 30 ms | No, server failure |
| 4 | `GET /healthz` | 200 | 2 ms | **Not counted:** a machine health check |
| 5 | `POST /checkout` | 400 | 15 ms | **Not counted:** malformed input, correctly rejected |
| 6 | `POST /checkout` | 200 | 2,400 ms | Yes, but slowly |
| 7 | `POST /checkout` | 500 | 80 ms | No, server failure |
| 8 | `POST /checkout` | 200 | 140 ms | Yes |

Work through it in two passes.

1. **Which events are valid?** A *valid* event is one that should count toward judging the service. Remove rows 4 and 5, leaving **6 valid events**.
2. **Which valid events are good?** For "did it succeed?", rows 1, 2, 6 and 8 are good, giving **4 good events**.

$$
\frac{4 \text{ good}}{6 \text{ valid}} = 66.7\%
$$

That percentage is a **service level indicator (SLI)**: a measurement of how well users are being served, usually written as good events divided by valid events.

Row 6 counts as a success here even though it was slow. Speed needs its **own SLI**, which you will build in the faded practice.

Excluding row 5 is a **policy choice** that you must write down. If a bug made the server reject correct input with a 400, this definition would hide it.

#### 2. Add a target, then a budget

A **service level objective (SLO)** is the target for an SLI over a window, for example "at least 99.9% of valid checkout requests succeed over a rolling 30 days."

If 99.9% must be good, then 0.1% may be bad. That allowance is the **error budget**.

```mermaid
flowchart TD
    J["User journey: place an order"] --> E["All recorded requests"]
    E -->|"apply validity rule"| V["Valid events"]
    E -->|"health checks, malformed input"| X["Excluded"]
    V -->|"apply success rule"| G["Good events"]
    V --> B["Bad events"]
    G --> I["SLI = good / valid"]
    V --> I
    T["SLO: target and window"] --> A["Allowed bad = (1 - target) x valid"]
    V --> A
    A --> R["Budget remaining = allowed bad - actual bad"]
    B --> R
    I --> C{"SLI at or above target?"}
    T --> C
```

#### 3. The invariant

For one window:

$$
\text{SLI} = \frac{\text{good}}{\text{valid}}
$$

$$
\text{allowed bad} = (1 - \text{SLO target}) \times \text{valid}
$$

$$
\text{budget remaining} = \text{allowed bad} - \text{actual bad}
$$

**The SLO is met exactly when actual bad events do not exceed allowed bad events.**

#### 4. The same budget as time

If you judge **minutes** instead of requests, the budget is $(1 - \text{target}) \times \text{window length}$. A 30-day window has $30 \times 24 \times 60 = 43{,}200$ minutes.

| SLO target | Allowed bad fraction | Full outage allowed in 30 days |
| --- | --- | --- |
| 99% | 1% | 432 min (7 h 12 min) |
| 99.9% | 0.1% | 43.2 min (43 min 12 s) |
| 99.99% | 0.01% | 4.32 min (about 4 min 19 s) |
| 100% | 0% | 0 |

Each extra "nine" makes the budget **ten times smaller**.

**Boundary condition:** converting a request-based budget into minutes assumes **steady traffic**. A ten-minute outage at your busiest hour spends far more requests than ten minutes in the middle of the night.

### Worked → Faded Practice + Misconception Repair

#### Worked Example: a month of checkout

**Given:** a rolling 30-day window, a 99.9% success SLO, and 4,320,000 valid requests at a steady 100 per minute. Two incidents occurred:

- **A:** every request failed for 10 minutes.
- **B:** 20% of requests failed for 60 minutes.

**Step 1: Compute the whole budget first.** This gives the incidents something to be compared against.

$$
0.001 \times 4{,}320{,}000 = 4{,}320 \text{ bad requests}
$$

**Step 2: Count what each incident spent.** Count affected requests, because a partial failure spends less per minute than a total one.

- A: $100 \times 10 = 1{,}000$
- B: $100 \times 60 \times 0.20 = 1{,}200$

**Step 3: Compare spending with the budget.** Assume there were no other failures.

$$
\text{used} = \frac{2{,}200}{4{,}320} \approx 50.9\%, \qquad \text{remaining} = 4{,}320 - 2{,}200 = 2{,}120
$$

**Step 4: Check the SLI against the target.**

$$
\text{SLI} = \frac{4{,}320{,}000 - 2{,}200}{4{,}320{,}000} \approx 99.949\% \ge 99.9\% \quad \text{(met)}
$$

**Step 5: Turn it into a decision.** About 49% of the budget remains, equal to 21.2 minutes of total outage at this traffic. A team might agree in advance: *while budget remains, continue releasing changes; when it is used up, put reliability fixes first.* The budget is useful because it changes what people do.

Notice that B did more damage than A, although only one request in five failed.

#### From formula to Prometheus

Assume a counter `http_requests_total` with `route` and `code` labels.

```promql
sum(rate(http_requests_total{route="/checkout", code!~"4..|5.."}[30d]))
/
sum(rate(http_requests_total{route="/checkout", code!~"4.."}[30d]))
```

- The bottom counts **valid** events: checkout requests, excluding 4xx.
- The top counts **good** events: it also excludes 5xx.
- `rate` gives per-second averages over the same 30 days, so the seconds cancel and leave good divided by valid.
- `sum` adds all pods **before** dividing, so busy pods carry their proper weight.

**Where this query breaks**

- **Short retention:** Prometheus keeps 15 days of data by default. A `[30d]` query then silently uses only what is stored, so configure longer retention.
- **Requests that never arrive:** if pods are down or unreachable, the application cannot count those failures. Measuring at the Gateway or load balancer sees more of the user's experience.
- **No traffic:** with no valid events there is no meaningful ratio.
- **Rejected real users:** this query excludes every 4xx, including 429 ("too many requests"). If your service turns away legitimate shoppers that way, count those as bad.

#### Faded Example: the latency SLI

**SLO:** 99% of **successful** checkout requests finish within 300 ms over 30 days.

Only successes are timed because a fast failure, such as row 3 at 30 ms, would otherwise make the service look quicker.

> [!question] Complete the blanks
>
> 
>
```promql
sum(rate(http_request_duration_seconds_bucket{route="/checkout", code=~"2..", ______}[30d]))
/
sum(rate(http_request_duration_seconds_count{route="/checkout", code=~"2.."}[30d]))
```
>
> Over the window there were 4,000,000 successful requests, and 3,950,000 took at most 300 ms.
>
> 1. What goes in the blank?
> 2. What is the SLI?
> 3. How many slow requests were allowed, and what percentage of the budget was used?
> 4. Is p99 above or below 300 ms?

> [!check]- Answer & Why
>
> 1. `le="0.3"`. The bucket counts requests taking **at most** 0.3 seconds, which are the good events.
> 2. $3{,}950{,}000 / 4{,}000{,}000 = 98.75\%$. The SLO is **missed**.
> 3. Allowed: $0.01 \times 4{,}000{,}000 = 40{,}000$. Actual: 50,000. Used: **125%**, so the remaining budget is $-10{,}000$.
> 4. **Above 300 ms.** Only 98.75% finished within 300 ms, so you must go past 300 ms to include 99% of requests.
>
> **Boundary condition:** this works cleanly because 0.3 is a bucket boundary. If the histogram has no such bucket, the selector returns no data. Choose bucket boundaries that include your SLO threshold.

#### Misconception Repair 1: "The right target is 100%"

**Why it tempts:** every failure hurts somebody, so allowing any failure sounds careless.

**Why it fails:**

- The budget becomes zero, so any risky change can break the objective.
- Users reach you through phones, Wi-Fi and networks that fail on their own. Beyond some point they cannot notice your extra reliability.
- Each further step usually costs more: more redundancy, testing and engineering time.
- Your dependencies fail. If every request needs two components that each succeed 99.9% of the time, and their failures are independent with no fallback, the combined success is $0.999 \times 0.999 \approx 99.8\%$.

Choose a target from **what users need and what you can afford to deliver**. Some systems need very strict targets, but those are still explicit targets with a stated cost.

#### Misconception Repair 2: "An SLO and an SLA are the same"

A **service level agreement (SLA)** is an agreement with customers that states consequences, such as a refund or credit, if a promised level is missed.

|  | SLI | SLO | SLA |
| --- | --- | --- | --- |
| What it is | Measurement | Target | Agreement with consequences |
| Example | 99.8% succeeded | At least 99.9% | Below 99.5%, customers get credit |
| If missed | Nothing to miss | Team changes priorities | Agreed consequence applies |

A month at 99.8% **misses the SLO but does not breach this SLA**. The SLO is commonly stricter, so the team can act before customers are owed anything.

### Exit Check (Production & Transfer)

Answer all three on paper before opening any key.

> [!question] 1. Causal explanation  
> A 99.9% SLO over 30 days allows about 43 minutes of total failure. Explain why it also allows 1% of requests to fail for about 72 hours. What assumption does your answer need?

> [!check]- Answer & Why  
> The budget counts **bad events**, not incidents. Spending speed depends on the fraction failing. At 1% failure, each minute spends 1% of a fully failed minute:
>
> $$
> 72 \times 60 \times 0.01 = 43.2 \text{ full-failure minutes}
> $$
>
> This assumes **steady traffic** and no other failures in the window. With changing traffic, count the failed requests directly.

> [!question] 2. Novel application: photo uploads  
> Over a rolling 28 days, the load balancer records 505,000 upload requests:
>
> - 5,000 were correctly rejected as the wrong file type.
> - 1,800 reached the application and returned 5xx.
> - 900 timed out at the load balancer and never reached the application.
> - All the others succeeded.
>
> The SLO is 99.5%. The SLA is 99.0%.
>
> a. Using the load balancer's view, find the SLI and the percentage of budget used.  
> b. What would the application's own counter conclude?  
> c. Is the SLA breached, using the load balancer's view?

> [!check]- Answer & Why  
> **a.** Valid: $505{,}000 - 5{,}000 = 500{,}000$. Bad: $1{,}800 + 900 = 2{,}700$.  
> SLI: $497{,}300 / 500{,}000 = 99.46\%$. Allowed bad: $0.005 \times 500{,}000 = 2{,}500$. Used: **108%**, so the SLO is missed.
>
> **b.** It never saw the 900 timeouts. Valid: 499,100. Bad: 1,800. SLI: about **99.64%**, which appears to meet the SLO. The arithmetic is right, but the measurement point misses real user failures.
>
> **c.** **No.** 99.46% is above 99.0%. This assumes the SLA defines valid and bad events the same way, which a real agreement must state.

> [!question] 3. Unassisted production: login  
> For the journey "a returning user logs in", write:
>
> - one availability SLI, saying what is valid and what is good;
> - an SLO with a target and a window;
> - the allowed bad events, assuming 200,000 valid attempts in that window;
> - where you would measure it.
>
> The service returns 401 for a wrong password.

> [!check]- Answer & Why  
> **One defensible answer:**
>
> - **SLI:** valid events are login requests with correctly formed input. Good events are those where the service gives a correct answer in time: a success for correct credentials, or 401 for a wrong password. 5xx responses and timeouts are bad.
> - **SLO:** at least 99.9% good over a rolling 30 days.
> - **Budget:** $0.001 \times 200{,}000 = 200$ bad attempts.
> - **Measurement:** at the Gateway or load balancer, so unreachable pods are included.
>
> **Why:** a 401 for a wrong password means the system worked. Excluding wrong-password attempts from valid events is also defensible if stated. A bug that rejects **correct** passwords with 401 would slip past a status-code-only SLI, so you would need an additional check, such as a test account that logs in regularly.
>
> Your target may differ. It passes if you can justify it from user need, and your budget equals $(1 - \text{target}) \times 200{,}000$.

### Retention Anchors

**Core primitives**

- **SLI:** what you measured, commonly good / valid.
- **SLO:** the target for that SLI over a window.
- **Error budget:** the allowed bad amount, $(1 - \text{target}) \times \text{valid}$.

**Causal edges**

- User journey → validity and success rules → SLI
- Stricter target → smaller budget → less room for failures and risky changes
- More requests failing per minute → budget used up sooner
- Measuring too deep inside the system → missed failures → an SLI that looks better than users' experience

**Boundary conditions**

- Time conversions of request budgets need steady traffic.
- A latency threshold must match a histogram bucket boundary.
- The query window needs enough stored data.
- An SLI is only as truthful as its validity rule and measurement point.

**Next Steps**

ch06.it07 builds on this budget: how quickly is it being used, and when should a person be interrupted?
