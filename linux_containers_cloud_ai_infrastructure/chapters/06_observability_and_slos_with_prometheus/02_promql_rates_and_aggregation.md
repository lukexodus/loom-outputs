## PromQL: Rates and Aggregation

### Advance Organizer

**Goal.** By the end you can compute a request rate by hand from raw numbers, then write an error-ratio query grouped by route from a blank page.

**Refreshers**

- *Instrumenting your service:* your code keeps running totals, and Prometheus reads ("scrapes") them at regular intervals.
- *Rates and throughput:* a rate is an amount divided by the time it took, such as requests per second (req/s).

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| **PromQL** | Prometheus's query language |
| **Sample** | One reading: a timestamp and a value |
| **Series** | The samples for one metric name plus one exact set of labels |
| **Counter** | A running total that only rises, and restarts at 0 when the process restarts |
| **Scrape interval** | Time between readings (15 s in the worked example) |
| **`instance`** | A label Prometheus adds to say which copy of your service it read |

**Use this procedure when** you have a counter and want to know how fast something is happening, or what fraction of it is failing.

> [!question] Entry Prediction  
> One copy of your service exposes `http_requests_total`. Four scrapes, 15 s apart, read:
>
> `2000 → 2042 → 42 → 84`
>
> A colleague graphs this metric and labels the panel "requests per second".
>
> 1. What does the height of the line actually mean?
> 2. Roughly how many requests per second is the service handling?
> 3. Did traffic collapse at the third reading?

> [!check]- Answer & Why
>
> 1. The height is the **total requests since the process last started**. It is not a speed. A quiet service that has run for a month can sit far higher than a busy one that started a minute ago.
> 2. About **2.8 req/s**: 42 new requests every 15 s.
> 3. No. A counter cannot count down, so a drop means the process **restarted** and began again at 0.
>
> A raw counter is like a car's odometer. You get speed from how much it *changes* per unit of time.

---

### Conceptual Why + Worked Example

#### The raw data

Two copies of a service, `a` and `b`, both serve the route `/predict`. Each combination of labels is its own series. You query at time **t = 60 s**.

| Series (`instance`, `status`) | t=0 | t=15 | t=30 | t=45 | t=60 |
| --- | --- | --- | --- | --- | --- |
| S1: a, 200 | 973 | 1000 | 1027 | 1054 | 1081 |
| S2: a, 500 | 37 | 40 | 43 | 46 | 49 |
| S3: b, 200 | 1958 | 2000 | 2042 | **42** | 84 |
| S4: b, 500 | 57 | 60 | 63 | **3** | 6 |

Instance `b` restarted between t=30 and t=45.

#### Step 1: Select a window (range selectors)

A **selector** names the series you want. There are two kinds:

| You write | You get, per series |
| --- | --- |
| `http_requests_total{route="/predict"}` | **One** value: the latest (an *instant vector*) |
| `http_requests_total{route="/predict"}[1m]` | **A list** of samples from the last minute (a *range vector*) |

*Why you need the list:* one reading cannot show change. You need at least two.

In Prometheus 3.x the window is open on the left and closed on the right. A sample exactly on the old edge is left out, and one exactly on the new edge is kept. At t=60, `[1m]` therefore holds t=15, 30, 45 and 60, but **not** t=0. (Version 2.x included both edges.) [prometheus](https://prometheus.io/docs/prometheus/3.4/querying/basics/)[sources.debian.org](https://sources.debian.org/src/prometheus/2.53.3%2Bds1-2/docs/querying/basics.md)

#### Step 2: Turn each series into a rate

Work on S3, the difficult one. Its window holds `2000, 2042, 42, 84`.

| From → to | Increase | Why |
| --- | --- | --- |
| 2000 → 2042 | 42 | Ordinary subtraction |
| 2042 → 42 | **42** | A drop means a restart from 0, so all 42 are new |
| 42 → 84 | 42 | Ordinary subtraction |

Total increase is 126. The first and last samples are 45 s apart (t=15 to t=60):

$$
\text{rate} = \frac{126}{45} = 2.8 \text{ req/s}
$$

PromQL does this with `rate()`:

```promql
rate(http_requests_total{route="/predict"}[1m])
```

It returns one per-second value **for each series**, and it adjusts for counter resets automatically. [prometheus](https://prometheus.io/docs/prometheus/1.8/querying/functions)

| Series | Increase over 45 s | Rate (req/s) |
| --- | --- | --- |
| S1: a, 200 | 81 | 1.8 |
| S2: a, 500 | 9 | 0.2 |
| S3: b, 200 | 126 | 2.8 |
| S4: b, 500 | 9 | 0.2 |

**One refinement.** Real `rate()` also extrapolates to the edges of the window, meaning it estimates the bit between the outer samples and the window boundaries. With evenly spaced samples that fill the window, and counters well above zero, as here, it gives the same answer as your hand method. With gaps or a brand-new series, expect small differences. [singlestore](https://www.singlestore.com/forum/t/converting-promql-rate-function-into-s2-sql/6153)

#### Step 3: Combine series (aggregation by label)

You care about the route, not about which copy or status code served it. `sum by (route)` adds together all series that share a `route` value, and **removes every other label**:

```promql
sum by (route) (rate(http_requests_total[1m]))
```

For `/predict`: $1.8 + 0.2 + 2.8 + 0.2 = 5.0$ req/s.

(`sum without (instance, status)` is the mirror image: you name the labels to remove, and the rest stay.)

#### Why the order is rate first, then sum

Suppose you add the raw counters first and then look for the increase:

|  | t=15 | t=30 | t=45 | t=60 |
| --- | --- | --- | --- | --- |
| S1+S2+S3+S4 | 3100 | 3175 | 1145 | 1220 |

The drop from 3175 to 1145 looks like a restart **of everything**, so all 1145 is treated as new requests:

$$
\frac{75 + 1145 + 75}{45} \approx 28.8 \text{ req/s}
$$

The true figure is 5.0. Instance `a` never restarted, yet its old total was counted again as new traffic. Summing hides *which* series reset, so always rate first, then sum. [prometheus](https://prometheus.io/docs/practices/the_zen)

PromQL rejects `rate(sum(x)[1m])` as a syntax error. There are ways to get the same thing past the parser, and they produce this wrong result.

#### Step 4: Build the error ratio

An **error ratio** is failed requests per second divided by all requests per second.

To keep only failures, filter with `status=~"5.."`. The `=~` means "matches this text pattern", and each `.` stands for any one character. So it matches 500, 502, 503 and so on.

```promql
  sum by (route) (rate(http_requests_total{status=~"5.."}[1m]))   # failures per second
/
  sum by (route) (rate(http_requests_total[1m]))                  # all requests per second
```

```mermaid
flowchart TD
  S["Raw counters<br/>labels: route, status, instance"]
  S --> F["Keep status 5.."]
  F --> R1["rate over 1m, per series"]
  R1 --> G1["sum by route<br/>failures per second"]
  S --> R2["rate over 1m, per series"]
  R2 --> G2["sum by route<br/>all requests per second"]
  G1 --> D["Divide matching routes"]
  G2 --> D
  D --> O["Error ratio per route"]
```

For `/predict`: $(0.2 + 0.2) / 5.0 = 0.08$, which is **8%**.

*Why both sides need `sum by (route)`:* division pairs up series whose labels are **identical**. After summing, both sides carry only `route`, so `/predict` divides by `/predict`. Without the sums, the 500 series on top would pair with the very same 500 series underneath, and every ratio would read 100%.

If a second route `/embed` had 0.05 failures per second out of 1.0 total, the same query would return a second line, at 5%, with no change to the query.

**On a graph,** Prometheus re-runs the expression at evenly spaced times. Each point is its own "last one minute" calculation. [prometheus](https://prometheus.io/docs/prometheus/3.4/querying/basics/)

---

### Faded Example

Route `/search`, scrape interval 15 s, query at t=60 with `[1m]`.

| Series (`instance`, `status`) | t=0 | t=15 | t=30 | t=45 | t=60 |
| --- | --- | --- | --- | --- | --- |
| a, 200 | 455 | 500 | 545 | 590 | 635 |
| a, 500 | 14 | 20 | 26 | 32 | 38 |
| b, 200 | 810 | 900 | 990 | 90 | 180 |
| b, 500 | 21 | 30 | 39 | 9 | 18 |

The first series is done for you: the window holds t=15 to t=60, the increase is $635 - 500 = 135$, and the rate is $135/45 = 3.0$ req/s.

> [!question] Fill the gaps
>
> 1. Rate of `a, 500` = ____
> 2. Increase of `b, 200` = ____ + ____ + ____, so its rate = ____
> 3. Rate of `b, 500` = ____
> 4. Error ratio for `/search` = ____ / ____ = ____
> 5. Complete the query:
>
> 
>
```promql
  sum ____ (route) (____(http_requests_total{status=~"____"}[1m]))
/
  ____
```

> [!check]- Answer & Why
>
> 1. $(38 - 20)/45 = 0.4$ req/s. No drop, so plain subtraction works.
> 2. $90 + 90 + 90 = 270$, so $270/45 = 6.0$ req/s. The middle step, 990 → 90, is a restart, and the new value **90** is the increase. Plain "last minus first" would give $180 - 900 = -720$, which is impossible for a count.
> 3. $(9 + 9 + 9)/45 = 0.6$ req/s. This counter reset at the same moment, because the whole process restarted.
> 4. $(0.4 + 0.6)/(3.0 + 0.4 + 6.0 + 0.6) = 1.0/10.0 = 10\%$. The bottom includes failures too, because they are also requests.
>
> 
>
```promql
  sum by (route) (rate(http_requests_total{status=~"5.."}[1m]))
/
  sum by (route) (rate(http_requests_total[1m]))
```
>
> The bottom has **no status filter**. It does need the same `by (route)` so that the two sides pair up.

---

### Boundary Conditions & Failure Modes

#### Choosing the window

| Window | Effect |
| --- | --- |
| Holds fewer than 2 samples | **No result** for that series: there is no change to measure |
| Short | Reacts quickly, but the line is jumpy and a missed scrape hurts |
| Long | Smoother, but a short burst of errors is diluted and lingers on the graph |

A common rule of thumb is a window of at least **4 × the scrape interval**, which leaves room for a failed scrape.

#### Where the answer misleads you

| Situation | What happens | What to do |
| --- | --- | --- |
| Requests arrive after the last scrape, then the process crashes | They are never recorded, so the rate is slightly low | Accept this: it is an estimate |
| After a restart, the counter passes its old value before the next scrape | No drop is visible, so the reset goes unnoticed and you undercount | Scrape often enough |
| A route has **never** produced a 5xx series | It **disappears** from the ratio instead of showing 0% | Have the app create the error counter at 0 when it starts |
| A route has no traffic in the window | $0/0$ gives `NaN` ("not a number") | Read it as "no traffic", not as "healthy" |
| `rate()` on a gauge (a value that moves both ways, such as memory in use) | Every ordinary fall is mistaken for a restart | Use `rate()` only on counters |
| You need exact counts, for example for billing | Extrapolation and lost increments make the figures approximate | Use the system that records each transaction |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> A model service exposes `inference_requests_total` with labels `route`, `code` (the HTTP status) and `pod`. The scrape interval is **10 s**. You query route `/chat` at t=40 with a **40 s** window.
>
| Series (`pod`, `code`) | t=0 | t=10 | t=20 | t=30 | t=40 |
| --- | --- | --- | --- | --- | --- |
| x, 200 | 300 | 320 | 350 | 10 | 30 |
| x, 503 | 5 | 6 | 9 | 0 | 6 |
| y, 200 | 706 | 720 | 734 | 748 | 762 |
| y, 503 | 39 | 42 | 45 | 48 | 51 |
>
> 1. Compute the rate of each series by hand.
> 2. Compute the error ratio for `/chat`.
> 3. From a blank line, write the PromQL that gives the error ratio for **every** route.
> 4. What would a `[10s]` window return here?

> [!check]- Answer & Why  
> **1.** The window holds t=10 to t=40, so the samples span 30 s. t=0 sits on the left edge and is excluded.
>
| Series | Step increases | Rate |
| --- | --- | --- |
| x, 200 | 30 + 10 + 20 = 60 | 2.0 req/s |
| x, 503 | 3 + 0 + 6 = 9 | 0.3 req/s |
| y, 200 | 14 + 14 + 14 = 42 | 1.4 req/s |
| y, 503 | 3 + 3 + 3 = 9 | 0.3 req/s |
>
> Pod `x` restarted between t=20 and t=30. The new readings (10 and 0) are the increases for that step.
>
> **2.** $(0.3 + 0.3)/(2.0 + 0.3 + 1.4 + 0.3) = 0.6/4.0 = 15\%$.
>
> **3.**
>
> 
>
```promql
  sum by (route) (rate(inference_requests_total{code=~"5.."}[40s]))
/
  sum by (route) (rate(inference_requests_total[40s]))
```
>
> Check four things: the label here is `code`, not `status`; `rate` sits **inside** `sum`; both sides group by `route`; only the top is filtered.
>
> **4.** Nothing. Each window would hold only one sample, and one sample shows no change.

> [!question] Transfer 1: a counter that is not counting requests  
> `worker_busy_seconds_total` adds up the seconds a single-threaded worker has spent doing work. Over 60 s it rises from 500 to 545. What does `rate()` of it mean, and what is its value?

> [!check]- Answer & Why  
> $45 \text{ s of work} / 60 \text{ s of time} = 0.75$. The units cancel, so this is a **fraction of time spent busy**: the worker was busy 75% of that minute. `rate()` always means "counter units per second", so read the counter's unit first.

> [!question] Transfer 2: the dashboard that looks alarming  
> Route `/a` gets 1 req/s with 50% errors. Route `/b` gets 99 req/s with 1% errors. A teammate reports an overall error ratio of 25.5% by averaging the two. Is that right? What query gives the overall figure?

> [!check]- Answer & Why  
> No. Failures are $0.5 + 0.99 = 1.49$ per second out of 100, so the overall ratio is **1.49%**. Averaging percentages gives a route with 1 request the same weight as a route with 99. Add the failures and the totals separately, then divide:
>
> 
>
```promql
  sum(rate(http_requests_total{status=~"5.."}[1m]))
/
  sum(rate(http_requests_total[1m]))
```
>
> `sum` with no `by` removes all labels and returns one number. That overall figure is useful, but it can hide that `/a` is badly broken, so keep the per-route view too.

---

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| See a metric ending in `_total` | Treat it as a counter and apply `rate()` before reading it |
| Want one line per route | `sum by (route) (...)` |
| Want a failure fraction | Summed failure rate ÷ summed total rate, grouped the same way on both sides |
| Get an empty result | Check that the window holds at least 2 samples and that the label filters match |

**Invariants**

- The height of a counter is a total. Its **slope** is the speed.
- The order is **select a window → rate each series → sum → divide**.
- A drop in a counter means a restart, not negative work.

**Error traps**

- Graphing a raw counter and calling it "requests per second".
- Adding counters before taking the rate.
- Dividing without summing first, which gives a false 100%.
- Averaging ratios instead of dividing totals.
- Reading a route that is missing from the ratio as a route with 0% errors.
