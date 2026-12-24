## Percentiles and Histograms

### Advance Organizer

**Where you are:** Chapter 6, Observability and SLOs with Prometheus. You can already turn counters into rates and add series together. This unit answers a new question: **how slow is the service for the people who get the slow responses?**

**Refreshers**

- **PromQL rates and aggregation:** `rate()` turns an ever-growing counter into its per-second increase over a time window, and `sum by (x)` adds series together while keeping the label `x`.
- **Rearranging an equation:** you isolate an unknown by doing the same operation to both sides.
- **Latency and throughput:** latency is the time one request takes, while throughput is how many requests finish per unit of time. 1 second (s) is 1000 milliseconds (ms).

**The problem:** a busy service produces thousands of latencies per minute. You need a few numbers that describe them honestly, without storing every value.

| New idea | Plain meaning |
| --- | --- |
| Percentile | A value that a chosen share of requests finished within |
| Histogram buckets | Counters of how many requests finished within each of several fixed limits |
| Quantile estimation | Working out an approximate percentile from those counts |

A **quantile** is a percentile written as a fraction: the 0.95 quantile is the 95th percentile, written **p95**.

> [!question] Entry Prediction  
> A service has two **replicas** (identical copies). **p99** is the time that 99% of requests finished within.
>
> - Replica A served 900 requests, and its p99 is 20 ms.
> - Replica B served 100 requests, and its p99 is 800 ms.
>
> Every request on A took 20 ms, and every request on B took 800 ms. What is the p99 of all 1000 requests together: 98 ms, 410 ms, or 800 ms? Commit to one and say why.

> [!check]- Answer & Why  
> **800 ms.** Line up all 1000 times from fastest to slowest: 900 copies of 20, then 100 copies of 800. To cover 99% you must reach position 990, which is among the 800s.
>
> 410 is the plain average of the two p99 values. 98 is the average weighted by traffic. Neither works, because a percentile is a **position in a sorted list**, and averaging two positions does not rebuild the list.

---

### Concrete-to-Abstract Model

#### Concrete: 20 requests

Here are 20 latencies in ms, already sorted:

| Positions | Latencies (ms) |
| --- | --- |
| 1 to 4 | 12, 18, 22, 24 |
| 5 to 12 | 28, 31, 34, 36, 39, 42, 45, 48 |
| 13 to 17 | 55, 62, 70, 85, 95 |
| 18 to 20 | 120, 510, 520 |

The **mean** (ordinary average) is the total divided by the count: $1896 / 20 = 94.8$ ms.

To find a percentile, this unit uses the **nearest-rank** rule:

1. Sort the values from smallest to largest.
2. Compute the position $p/100 \times N$, where $N$ is the number of values.
3. If the position is not a whole number, round it **up**.
4. Read the value at that position.

For p50: position $0.50 \times 20 = 10$, so p50 is **42 ms**. Half of the requests took 42 ms or less.

For p95: position $0.95 \times 20 = 19$, so p95 is **510 ms**. 95% of the requests took 510 ms or less.

Some tools use slightly different rules. For example, the school "median" of these 20 values averages positions 10 and 11, giving 43.5 ms. With thousands of values the difference is usually small.

#### Representational: from a list to buckets

Keeping every latency is expensive. A **histogram** keeps only counts. You choose limits in advance, called **bucket edges**, and each bucket counts the requests that took **at most** that long.

| Edge `le` ("less than or equal") | Cumulative count | New in this band |
| --- | --- | --- |
| 25 ms | 4 | 4 |
| 50 ms | 12 | 8 |
| 100 ms | 17 | 5 |
| 250 ms | 18 | 1 |
| 500 ms | 18 | 0 |
| 1000 ms | 20 | 2 |
| +Inf (no limit) | 20 | 0 |

**Cumulative** means each row includes all the rows above it. The individual latencies are now gone. You know that two requests landed between 500 and 1000 ms, but not where.

Your service publishes these on the page Prometheus scrapes. Prometheus convention is to use seconds:

```text
http_request_duration_seconds_bucket{le="0.025"} 4
http_request_duration_seconds_bucket{le="0.05"}  12
http_request_duration_seconds_bucket{le="0.1"}   17
http_request_duration_seconds_bucket{le="0.25"}  18
http_request_duration_seconds_bucket{le="0.5"}   18
http_request_duration_seconds_bucket{le="1"}     20
http_request_duration_seconds_bucket{le="+Inf"}  20
http_request_duration_seconds_sum   1.896
http_request_duration_seconds_count 20
```

Each line is its own time series, and each one is a counter. So there are two kinds of accumulation: **across edges** (larger edges include smaller ones) and **over time** (counts keep growing until the process restarts).

```mermaid
flowchart TD
    R["One request finishes in 42 ms"] --> B["Replica adds 1 to every bucket whose edge is 42 ms or more"]
    R --> S["Replica adds 1 to count and 0.042 to sum"]
    B --> P["Prometheus scrapes each replica"]
    S --> P
    P --> Q["rate: recent growth of each bucket"]
    Q --> A["sum by le: merge replicas edge by edge"]
    A --> H["histogram_quantile: find the bucket, then estimate inside it"]
    H --> E["An estimate, not a measured request"]
```

#### Abstract: estimating a quantile

The buckets tell you **which band** holds the percentile. To pick a number inside the band, Prometheus assumes the requests there are **spread evenly**. This is called **linear interpolation**: going part of the way from one edge to the other.

1. Compute the rank: $\text{rank} = q \times N$, where $q$ is the quantile (0.95 for p95). There is no rounding here.
2. Find the first bucket whose cumulative count is at least the rank.
3. Note its lower edge $L$, its upper edge $U$, the count $C$ below it, and the count $n$ inside it.
4. Go the matching fraction of the way across:

$$
\text{estimate} = L + (U - L) \times \frac{\text{rank} - C}{n}
$$

For the first bucket, $L = 0$ (latencies cannot be negative).

**Invariant:** with exact counts and a finite bucket, the estimate and the true nearest-rank percentile lie **in the same bucket**. The error is therefore smaller than that bucket's width.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: p50 and p95 from the buckets

**p50**

| Step | Work | Why |
| --- | --- | --- |
| Rank | $0.50 \times 20 = 10$ | We want the point halfway through the requests |
| Bucket | `le=50` (cumulative 12) | `le=25` holds only 4, so the 10th is not there |
| Parts | $L=25$, $U=50$, $C=4$, $n=8$ | 4 requests come before this band and 8 are in it |
| Estimate | $25 + 25 \times 6/8 = 43.75$ ms | We need the 6th of the 8, so go 6/8 across |

The true value is 42 ms. **This is a good estimate**: the band is narrow (25 ms) and its values really are spread fairly evenly.

**p95**

| Step | Work | Why |
| --- | --- | --- |
| Rank | $0.95 \times 20 = 19$ | 19 of 20 requests must be covered |
| Bucket | `le=1000` (cumulative 20) | `le=500` holds only 18 |
| Parts | $L=500$, $U=1000$, $C=18$, $n=2$ | Only 2 requests are in this wide band |
| Estimate | $500 + 500 \times 1/2 = 750$ ms | We need the 1st of the 2, so go halfway across |

The true value is 510 ms. **This is a poor estimate**, about 47% too high. The band is 500 ms wide, and both requests sit near its lower edge.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Assumed even spread versus actual values in the 500 to 1000 ms bucket (svg_diagram)</title>  
<text x="60" y="20">Assumed: the 2 requests are spread evenly (svg_diagram)</text>  
<line x1="60" y1="55" x2="560" y2="55" stroke="currentColor" stroke-width="2" />  
<circle cx="310" cy="55" r="7" />  
<circle cx="560" cy="55" r="7" />  
<text x="310" y="80" text-anchor="middle">estimate: 750</text>  
<text x="60" y="80" text-anchor="middle">500</text>  
<text x="560" y="80" text-anchor="middle">1000</text>  
<text x="60" y="125">Actual: both sit just above 500</text>  
<line x1="60" y1="155" x2="560" y2="155" stroke="currentColor" stroke-width="2" />  
<circle cx="70" cy="155" r="5" />  
<circle cx="82" cy="155" r="5" />  
<text x="60" y="182">true p95: 510 (the other is 520)</text>  
<text x="560" y="182" text-anchor="middle">1000</text>  
<line x1="60" y1="46" x2="60" y2="64" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="146" x2="60" y2="164" stroke="currentColor" stroke-width="2" />  
<line x1="560" y1="146" x2="560" y2="164" stroke="currentColor" stroke-width="2" />  
</svg>

#### Faded step 1: from a list

> [!question] Your turn  
> Latencies in ms: 5, 7, 8, 9, 11, 13, 14, 18, 22, 35, 60, 410.
>
> The p50 position is $0.50 \times 12 = 6$. Find p50, then find p95 yourself. Compare both with the mean, which is 51 ms.

> [!check]- Answer & Why
>
> - **p50 = 13 ms**, the 6th value.
> - **p95 = 410 ms.** The position is $0.95 \times 12 = 11.4$, which rounds **up** to 12. Position 11 would cover only $11/12 \approx 91.7\%$, short of 95%.
>
> The mean of 51 ms is slower than 10 of the 12 requests, yet far faster than the worst one.

#### Faded step 2: from buckets

| `le` (ms) | 100 | 200 | 400 | 800 | +Inf |
| --- | --- | --- | --- | --- | --- |
| Cumulative count | 40 | 120 | 180 | 200 | 200 |

> [!question] Your turn
>
> 1. For p50, the rank is 100 and it falls in the `le=200` bucket. Finish the estimate.
> 2. Estimate p95 with all four steps, and state the range the true p95 must lie in.
> 3. Run the formula backwards: estimate what share of requests finished within 300 ms. Rearrange it to solve for the rank, using 300 as the estimate.

> [!check]- Answer & Why
>
> 1. $100 + 100 \times (100-40)/80 = 175$ ms.
> 2. Rank $= 190$, in `le=800`. So $400 + 400 \times (190-180)/20 = 600$ ms. The true p95 is above 400 ms and at most 800 ms, because that is where the 190th request was counted.
> 3. Rearranged: $\text{rank} = C + n \times (x - L)/(U - L)$. With $x = 300$: $120 + 60 \times 100/200 = 150$, so about $150/200 = 75\%$. This is also an estimate. Shares are exact only **at** bucket edges: exactly 90% finished within 400 ms.

#### Misconception 1: "The average tells me what an unlucky user experiences"

**It does not.** In the 20-request example the mean was 94.8 ms. 16 requests were faster than that, and the unlucky ones waited 510 and 520 ms, more than five times the mean.

Now change only the slowest request from 520 to 5000 ms:

| Measure | Before | After |
| --- | --- | --- |
| Mean | 94.8 ms | 318.8 ms |
| p50 | 42 ms | 42 ms |
| p95 | 510 ms | 510 ms |

The mean moves a lot but matches neither the typical request nor the worst one. p50 describes the middle. p95 marks where the slowest 5% begins.

**Boundary:** p95 says nothing about **how bad** things get beyond it. Here it misses the 5000 ms request entirely, so look at a higher percentile such as p99 as well. Percentiles also count **requests, not users**: one user who sends many requests has more chances to hit a slow one.

#### Misconception 2: "I can average each replica's p99 to get the fleet p99"

**You cannot.** The **fleet** means all replicas together. In the entry prediction, averaging gave 410 ms, but no request took anywhere near 410 ms.

Counts, unlike percentiles, **can be added**. Merge the buckets first, then estimate:

| `le` (ms) | 25 | 50 | 100 | 250 | 500 | 1000 |
| --- | --- | --- | --- | --- | --- | --- |
| Replica A | 900 | 900 | 900 | 900 | 900 | 900 |
| Replica B | 0 | 0 | 0 | 0 | 0 | 100 |
| Fleet | 900 | 900 | 900 | 900 | 900 | 1000 |

Fleet p99 has rank 990: $500 + 500 \times 90/100 = 950$ ms. The truth is 800 ms. The method is right, and the remaining error comes from the wide 500 to 1000 ms bucket.

In PromQL, read this from the inside out:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

1. `rate(...[5m])` takes each bucket's recent growth and handles counter resets after restarts.
2. `sum by (le)` adds replicas together, edge by edge. **Keep `le`**, or the edges are lost and no quantile can be computed.
3. `histogram_quantile` estimates the p99 in seconds. It uses only the proportions between buckets, so per-second rates work as well as raw counts.

Merging this way requires every replica to use the **same edges**. For a separate result per route, assuming the metric has a `route` label, use `sum by (le, route)`.

#### When bucket edges make the estimate poor

| Situation | What goes wrong | Remedy |
| --- | --- | --- |
| The percentile falls in a wide bucket | Large possible error | Add edges in that region |
| Values clump near one edge | The even-spread assumption fails | Use narrower buckets around the clump |
| The percentile falls in `+Inf` | Prometheus returns the largest finite edge, hiding how slow it really is | Add higher edges |
| A limit you care about is not an edge | The share within that limit is only estimated | Make that limit an edge |

More edges are not free, since each adds a time series for every label combination. Place them densely where your decisions depend on precision.

This unit covers Prometheus **classic** histograms. Prometheus also has a "native" histogram type that sizes buckets differently, so the hand method above should not be applied to it unchanged.

---

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Choose better edges  
> Latencies in ms: 90, 95, 105, 110, 115, 120, 130, 140, 160, 180. The bucket edges are 100, 500, 1000, and +Inf.
>
> a. Compute the true p50 and p95.  
> b. Estimate both from the buckets.  
> c. Explain the errors, choose better edges, and estimate p50 again.

> [!check]- Answer & Why  
> **a.** p50 is at position 5: **115 ms**. p95 is at position 9.5, rounded up to 10: **180 ms**.
>
> **b.** The cumulative counts are 2, 10, 10, 10.
>
> - p50: rank 5, so $100 + 400 \times 3/8 = 250$ ms.
> - p95: rank 9.5, so $100 + 400 \times 7.5/8 = 475$ ms.
>
> **c.** Eight values sit between 100 and 180 ms, but the bucket stretches to 500. The estimate spreads them across the whole band, which pushes it far too high.
>
> One good choice is edges 100, 125, 150, 200, giving cumulative counts 2, 6, 8, 10. p50 becomes $100 + 25 \times 3/4 = 118.75$ ms, close to 115. Your edges may differ. The test is whether they are narrow where the data is.

> [!question] 2. Merge a fleet
>
| `le` (s) | 0.1 | 0.5 | 2.5 | +Inf |
| --- | --- | --- | --- | --- |
| Replica A | 60 | 90 | 100 | 100 |
| Replica B | 10 | 30 | 95 | 100 |
>
> a. Estimate the fleet p50 and p95.  
> b. A colleague averages the two replicas' p95 estimates. Explain why that is wrong.  
> c. Later, 3% of requests take more than 2.5 s. What will the p99 query report, and what can you conclude?

> [!check]- Answer & Why  
> **a.** The merged counts are 70, 120, 195, 200.
>
> - p50: rank 100, so $0.1 + 0.4 \times 30/50 = 0.34$ s.
> - p95: rank 190, so $0.5 + 2.0 \times 70/75 \approx 2.37$ s. The true value could be anywhere above 0.5 s and at most 2.5 s, so treat this as rough.
>
> **b.** The replica estimates are 1.5 s and 2.5 s, averaging 2.0 s, which differs from the merged 2.37 s. A percentile depends on the whole distribution (how many requests fall where). Two percentile values have thrown that information away, while bucket counts keep enough of it to be added.
>
> **c.** It reports **2.5 s**. Only 97% finished within 2.5 s, so the 99th percentile lies in `+Inf`. You can conclude that p99 is **above** 2.5 s, but not by how much. It might be 2.6 s or 60 s. Add higher edges.

---

### Retention Anchors

**Core primitives**

- **Percentile:** sort, compute $p/100 \times N$, round up, read the value.
- **Histogram bucket:** a counter of requests taking at most `le`.
- **Quantile estimate:** find the bucket by rank, then interpolate inside it.

**Causal edges**

- Keeping counts instead of values saves storage, which loses each value's position inside its bucket.
- Losing position forces the even-spread assumption, so wide or lopsided buckets give poor estimates.
- Counts add and percentiles do not, so the order is **rate, then sum by `le`, then quantile**.

**Boundary conditions**

- An estimate in a finite bucket is off by less than the bucket's width (with exact counts).
- A result equal to the largest finite edge may be hiding much slower requests.
- The share within a bucket edge comes straight from the counts. Between edges it is a guess.
- With few requests, a high percentile is set by one or two of them and can jump around.
