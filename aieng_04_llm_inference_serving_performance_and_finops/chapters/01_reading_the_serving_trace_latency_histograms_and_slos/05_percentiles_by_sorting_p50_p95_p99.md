## Percentiles by Sorting: p50, p95, p99

### Advance Organizer

**Goal.** Turn a pile of per-request latencies into three readable numbers, first from raw values and then from histogram counts gathered from several server replicas.

**Prerequisite refresher (ch01.it04).** A latency histogram counts how many requests fell into each time range (**bucket**), which makes a long tail or two hidden groups visible.

**Use this procedure when** someone asks "how slow is it for most users, and how slow is it for the unlucky ones?" It works for any per-request time, such as TTFT, TPOT or E2E.

**Words you will need:**

- A **percentile**, written p50 or p99, is a value that marks a position in a list sorted from fastest to slowest.
- The **median** is another name for p50, the middle of that list.
- The **fleet** means all your replicas taken together.

> [!question] Entry Prediction  
> A server handled 100 requests. Of these, 99 showed their first token after 200 ms, and 1 took 10,000 ms. What is the p99 TTFT? Write down a number before opening the answer.

> [!check]- Answer & Why  
> **200 ms.** Line the 100 values up from smallest to largest. The 99th in line is still 200 ms, and 99 of 100 requests are at or below it.
>
> If you answered 9,900 ms, you took 99% *of the largest value*. A percentile is **99% of the way through the count of requests**, not 99% of the way up the time scale.
>
> Notice also that p99 says nothing about how bad the slowest 1% is. The 10-second request is invisible to it.

### Conceptual Why + Worked Example

#### Part A: Sort, then pick a position

Start with something concrete. A gateway log holds one record per request:

```json
{"request_id": "r08", "replica": "A", "ttft_ms": 4000}
```

Here are 20 TTFT values in milliseconds, in the order the requests arrived:

`230, 210, 1800, 250, 190, 300, 220, 4000, 180, 270, 205, 350, 240, 900, 260, 200, 320, 225, 400, 280`

In this order you can't read much. Sorted, each value gets a **rank**: 1st fastest, 2nd fastest, and so on.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 650 185" role="img" width="100%">  
<title>Twenty TTFT values sorted by rank, with p50, p95 and p99 marked (svg_diagram)</title>  
<line x1="25" y1="150" x2="628" y2="150" stroke="currentColor" stroke-width="1" />  
<g fill="`#8a8f98`">  
<rect x="30" y="145.5" width="22" height="4.5" /><rect x="60" y="145.2" width="22" height="4.8" /><rect x="90" y="145" width="22" height="5" /><rect x="120" y="144.9" width="22" height="5.1" /><rect x="150" y="144.7" width="22" height="5.3" /><rect x="180" y="144.5" width="22" height="5.5" /><rect x="210" y="144.4" width="22" height="5.6" /><rect x="240" y="144.2" width="22" height="5.8" /><rect x="270" y="144" width="22" height="6" /><rect x="330" y="143.5" width="22" height="6.5" /><rect x="360" y="143.2" width="22" height="6.8" /><rect x="390" y="143" width="22" height="7" /><rect x="420" y="142.5" width="22" height="7.5" /><rect x="450" y="142" width="22" height="8" /><rect x="480" y="141.2" width="22" height="8.8" /><rect x="510" y="140" width="22" height="10" /><rect x="540" y="127.5" width="22" height="22.5" />  
</g>  
<rect x="300" y="143.8" width="22" height="6.2" fill="`#2563eb`" />  
<rect x="570" y="105" width="22" height="45" fill="`#d97706`" />  
<rect x="600" y="50" width="22" height="100" fill="`#dc2626`" />  
<g fill="currentColor" font-size="11" text-anchor="middle">  
<text x="41" y="164">1</text><text x="71" y="164">2</text><text x="101" y="164">3</text><text x="131" y="164">4</text><text x="161" y="164">5</text><text x="191" y="164">6</text><text x="221" y="164">7</text><text x="251" y="164">8</text><text x="281" y="164">9</text><text x="311" y="164">10</text><text x="341" y="164">11</text><text x="371" y="164">12</text><text x="401" y="164">13</text><text x="431" y="164">14</text><text x="461" y="164">15</text><text x="491" y="164">16</text><text x="521" y="164">17</text><text x="551" y="164">18</text><text x="581" y="164">19</text><text x="611" y="164">20</text>  
<text x="311" y="132">p50 = 250 ms</text>  
<text x="325" y="180">rank (position in the sorted list)</text>  
</g>  
<g fill="currentColor" font-size="11" text-anchor="end">  
<text x="592" y="97">p95 = 1800 ms</text>  
<text x="622" y="42">p99 = 4000 ms</text>  
</g>  
</svg>

*Left-to-right position is the rank. Bar height is the latency. A percentile chooses a position, then reads the height there.*

The **nearest-rank percentile** is the smallest value in your data such that *at least* p% of requests are at or below it. With $n$ requests, its rank is:

$$
k = \left\lceil \frac{p \times n}{100} \right\rceil
$$

The brackets $\lceil\ \rceil$ mean "round up to the next whole number."

| Step | Action | p50 | p95 | p99 | Why this step |
| --- | --- | --- | --- | --- | --- |
| 1 | Count values | $n=20$ | $n=20$ | $n=20$ | Ranks depend on how many there are |
| 2 | Sort ascending | see figure | see figure | see figure | Position now means "how many were faster" |
| 3 | Compute $p \times n / 100$ | 10 | 19 | 19.8 | This is how many requests must be covered |
| 4 | Round up to get $k$ | 10 | 19 | 20 | Rank 19 covers only 95%, short of 99% |
| 5 | Read the $k$-th value | **250 ms** | **1800 ms** | **4000 ms** | It is a latency some request really had |

**p95** and **p99** are called **tail percentiles** because they describe the slow end, the long tail you saw in the histogram. p95 = 1800 ms says at least 19 of every 20 requests in this sample saw a first token within 1.8 s.

Compare this with the average, which is 551.5 ms. Seventeen of the 20 requests were faster than that, and it gives no hint that one user waited 4 s.

The same procedure in code:

```python
import math

def percentile(values, p):                  # p from 1 to 100
    ordered = sorted(values)                # smallest first
    k = math.ceil(p * len(ordered) / 100)   # rank, counted from 1
    return ordered[k - 1]                   # Python counts from 0
```

#### Part B: The same pick, from bucket counts

Monitoring systems often keep only bucket counts, not every value. You can still find the rank: add counts from the fastest bucket upward (a **running total**) until it reaches $k$. Here are the same 20 requests, where each bucket includes its upper edge:

| Bucket (ms) | Count | Running total | Which percentile lands here |
| --- | --- | --- | --- |
| ≤ 250 | 10 | 10 | p50 ($k=10$) |
| 250–500 | 7 | 17 |  |
| 500–1000 | 1 | 18 |  |
| 1000–2000 | 1 | 19 | p95 ($k=19$) |
| 2000–4000 | 1 | 20 | p99 ($k=20$) |

Each answer is the bucket that contains the value you got by sorting. What you lose is precision: buckets tell you p95 is between 1000 and 2000 ms, not that it is 1800. Reporting the upper edge ("p95 ≤ 2000 ms") is the cautious choice.

#### Part C: The fleet percentile, by merging buckets

Two replicas sit behind one address. **Merging histogram buckets** means adding their counts bucket by bucket, then running Part B on the sum.

| Bucket (ms) | Replica A | Replica B | A + B | Running total |
| --- | --- | --- | --- | --- |
| ≤ 250 | 600 | 0 | 600 | 600 |
| 250–500 | 372 | 0 | 372 | 972 |
| 500–1000 | 23 | 0 | 23 | **995** |
| 1000–2000 | 0 | 0 | 0 | 995 |
| 2000–4000 | 0 | 0 | 0 | 995 |
| 4000–8000 | 0 | 5 | 5 | 1000 |
| **Requests** | 995 | 5 | 1000 |  |

1. **Fleet:** $k = \lceil 0.99 \times 1000 \rceil = 990$. The running total first reaches 990 in **500–1000 ms**.
2. **Replica A alone:** $k = \lceil 985.05 \rceil = 986$, which is in 500–1000 ms.
3. **Replica B alone:** $k = \lceil 4.95 \rceil = 5$, which is in 4000–8000 ms.
4. **Averaging the two p99s** (upper edges): $(1000 + 8000) / 2 = 4500$ ms.

The true fleet p99 is at most 1000 ms, so the average is at least 4.5 times too high. It gave B's 5 requests the same say as A's 995.

**Weighting by traffic does not repair the method.** Suppose A served 100 requests, all at 200 ms. B served 100 requests: 90 at 200 ms and 10 at 3000 ms. The p99s are 200 and 3000, and their average is 1600 ms, weighted or not, because traffic is equal. But the combined list has 190 values of 200 and 10 of 3000. Rank 198 is **3000 ms**.

The reason is that a percentile is a position in a line. To find a position in the combined line, you need to know how many requests from *every* replica stand ahead of it. A single p99 per replica has thrown those counts away.

```mermaid
flowchart TD
    A["Replica A bucket counts"] --> S["Add counts bucket by bucket"]
    B["Replica B bucket counts"] --> S
    S --> R["Running total until rank k"]
    R --> F["Fleet p99 bucket (correct)"]
    A --> PA["A's p99 only"]
    B --> PB["B's p99 only"]
    PA --> X["Average of p99s (counts lost, unreliable)"]
    PB --> X
```

**Keep both views.** The merged p99 (500–1000 ms) describes the fleet's users as a group. It also hides that *every* request on B was slow, because B is only 0.5% of traffic. Merge to measure the fleet, and split by replica to find the sick one.

### Faded Example

This time the address has three replicas, and replica C receives most of the traffic.

> [!question] Fill the blanks
>
| TTFT bucket (ms) | A | B | C | A + B + C | Running total |
| --- | --- | --- | --- | --- | --- |
| ≤ 500 | 80 | 90 | 400 | 570 | 570 |
| 500–1000 | 20 | 10 | 200 | 230 | 800 |
| 1000–2000 | 0 | 0 | 100 | ___ | ___ |
| 2000–4000 | 0 | 0 | 60 | ___ | ___ |
| 4000–8000 | 0 | 0 | 40 | ___ | ___ |
>
> Per-replica p99 (upper edge): A = 1000 ms, B = 1000 ms, C = ___
>
> 1. Fleet rank for p99: $k$ = ___
> 2. Fleet p99 bucket: ___
> 3. Average of the three p99s: ___
> 4. Is the average too high or too low, and why?

> [!check]- Answer & Why  
> Merged counts are 100, 60 and 40. Running totals are 900, 960 and 1000.
>
> **C's p99:** C has 800 requests, so $k = 792$. Its own running totals are 400, 600, 700, 760, 800, which puts p99 in 4000–8000 ms (upper edge **8000 ms**).
>
> 1. $k = \lceil 0.99 \times 1000 \rceil = 990$.
> 2. 960 is below 990 and 1000 reaches it, so the bucket is **4000–8000 ms**.
> 3. $(1000 + 1000 + 8000)/3 \approx 3333$ ms.
> 4. **Too low.** The true value is above 4000 ms. C served 80% of requests but got only one third of the vote.
>
> In Part C the average was too high, and here it is too low. You cannot correct it with a fixed safety margin.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Fewer than 100 values | Nearest-rank p99 is simply the maximum (for p95, this happens below 20 values) | Report $n$ beside every percentile; collect more before trusting the tail |
| $p$ = 0, or an empty list | The code above returns the maximum for $p=0$ and fails on an empty list | Check inputs; use `min()` for the fastest value |
| Another tool gives a different number | Many tools estimate *between* neighboring values or inside a bucket (NumPy does the former by default) | Compare numbers computed the same way |
| Rank falls in an open top bucket, such as "> 8000" | You only know a lower limit | Say "over 8000 ms" and add higher buckets |
| Replicas use different bucket edges | Counts cannot be added correctly | Give every replica identical edges |
| Adding p99 TTFT to p99 of the remaining time | The two slowest parts may belong to different requests | Compute E2E per request, then take its percentile |

#### Failed requests can make percentiles look better

This links back to status codes and timeouts (ch00.it08). Take 100 requests: 97 got a first token within 1 s, and 3 hit a 30 s timeout before any token.

- **Drop the 3:** $n=97$ and $k=97$, so p99 is 1 s or less.
- **Keep them as "at least 30 s":** $n=100$ and $k=99$. Ranks 98–100 are the timeouts, so p99 is **at least 30 s**.

Keep timed-out requests in the list with their known minimum wait. A quick rejection (429 or 503) is different: it never produced a token, so report it as a separate failure percentage next to the latency percentiles.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: raw values  
> Twelve TTFT values in ms: `340, 290, 2100, 310, 280, 330, 5200, 300, 360, 320, 295, 610`.
>
> Find p50, p95 and p99. What should you warn the reader about?

> [!check]- Answer & Why  
> Sorted: 280, 290, 295, 300, 310, 320, 330, 340, 360, 610, 2100, 5200.
>
> - p50: $k = 6$, giving **320 ms**.
> - p95: $k = \lceil 11.4 \rceil = 12$, giving **5200 ms**.
> - p99: $k = \lceil 11.88 \rceil = 12$, giving **5200 ms**.
>
> **Warning:** with only 12 values, p95 and p99 are both just the single slowest request. One different request could change them completely.

> [!question] Problem 2: a fleet, with a different metric  
> TPOT counts per request, from three replicas:
>
| TPOT bucket (ms) | A | B | C |
| --- | --- | --- | --- |
| ≤ 20 | 400 | 240 | 40 |
| 20–40 | 90 | 50 | 40 |
| 40–80 | 10 | 10 | 60 |
| 80–160 | 0 | 0 | 40 |
| > 160 | 0 | 0 | 20 |
>
> Find the fleet p95 and p99 buckets. A teammate reports "fleet p99 is about 107 ms," from $(80 + 80 + 160)/3$. Evaluate that claim and name the replica to investigate.

> [!check]- Answer & Why  
> Merged counts are 680, 180, 80, 40, 20. Running totals are 680, 860, 940, 980, 1000.
>
> - **p95:** $k = 950$, in **80–160 ms**.
> - **p99:** $k = 990$, in the **> 160 ms** bucket.
>
> The 107 ms claim is wrong: the fleet p99 is above 160 ms. The teammate averaged percentiles, and also treated C's open bucket as if it stopped at 160.
>
> **Investigate C.** A and B each have p99 in 40–80 ms. C ($k = 198$ of 200) has its p99 above 160 ms. This locates the problem but does not yet explain its cause.

> [!question] Transfer: did the change help?  
> Before a gateway change, 1000 requests were all answered, with p99 TTFT of 6 s. After it, 1000 requests arrived, 950 were answered with p99 TTFT of 0.8 s, and 50 got a 503. A report says "tail latency improved 7.5 times." What do you say?

> [!check]- Answer & Why  
> The two percentiles describe different groups. The "after" number covers only the requests that were answered, while **5% of requests got nothing** ($50/1000$).
>
> Answered users may well be waiting less, since $6 / 0.8 = 7.5$ is correct for them. But the rejected users might be the ones who would have been slow. Report both numbers together: "p99 of answered requests went from 6 s to 0.8 s, and rejections went from 0% to 5%." Whether that trade is acceptable is a product decision that the percentile alone cannot make.

### Retention Anchors

**Decision triggers**

- "How slow for a typical user?" Use p50.
- "How slow for the unlucky ones?" Use p95 or p99, with $n$ stated.
- "What is the number for the whole fleet?" Add bucket counts first, then take the percentile.
- "Which replica is causing it?" Split by replica.

**Invariants**

- A percentile is chosen by **position in the sorted count**, not by a fraction of the maximum.
- Nearest rank is **sort, compute** $k = \lceil p \times n / 100 \rceil$, **read the $k$-th value**.
- With identical bucket edges, summed counts give the same bucket as pooling all the raw values.

**Error traps**

- Averaging p99s, with or without traffic weights.
- Forgetting to round the rank **up**.
- Silently dropping timeouts.
- Reading a healthy fleet p99 as proof that every replica is healthy.
