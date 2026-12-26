## Latency Histograms and Why Percentiles Cannot Be Averaged

### Advance Organizer

**Goal.** By the end you can estimate a service's p99 latency from a few counts, combine those counts across instances, and show with numbers why averaging p99 values is wrong.

**What you already need:**

- **Percentile** (from the slow-tail worked cases): a percentile is the value at a position in a sorted list, so p99 marks the point that 99% of values do not exceed.
- **Counter** (from the previous unit): a counter is a number that only goes up while a process runs, and subtracting two readings tells you what happened between them.

This lesson uses one exact rule for "position". Sort $n$ durations from fastest to slowest. The p99 is the value at position $\lceil 0.99 \times n \rceil$, where $\lceil\ \rceil$ means "round up to a whole number". That position is called the **rank**.

**When the procedure applies.** You have several instances of a service and want one latency percentile for all of them together. All instances together are called the **fleet**.

All data in this unit is made up for teaching.

> [!question] Entry Prediction  
> Instance A served 990 requests, each taking 100 ms. Instance B served 10 requests, each taking 2000 ms.
>
> A's p99 is 100 ms and B's p99 is 2000 ms. What is the p99 of all 1000 requests? Write down a number before opening the answer.

> [!check]- Answer & Why  
> **100 ms.** The sorted list holds 990 values of 100, followed by 10 values of 2000. The rank is $\lceil 0.99 \times 1000 \rceil = 990$, and position 990 is still 100 ms.
>
> Averaging the two p99 values gives $(100 + 2000)/2 = 1050$ ms. No request took anywhere near 1050 ms. The average treats 10 requests as equal in importance to 990.

---

### Conceptual Why + Worked Example

#### Step 0: Why averaging cannot be repaired

You might think that weighting each p99 by its request count would fix the problem. Here are two situations to test that idea. In both, each instance serves 100 requests.

| Situation | Instance A durations | Instance B durations | A p99 | B p99 | **Fleet p99** |
| --- | --- | --- | --- | --- | --- |
| 1 | 98 at 10 ms, 2 at 100 ms | 98 at 10 ms, 2 at 2000 ms | 100 | 2000 | **100** |
| 2 | 100 at 100 ms | 100 at 2000 ms | 100 | 2000 | **2000** |

The fleet rank is 198 out of 200. The two situations have identical p99 values and identical request counts, yet the fleet answers differ.

So **no formula** that uses only those p99 values and counts can be right in both. The information about the other requests has been thrown away. We need to keep something that can still be combined, and counts can.

#### Step 1: Sort requests into buckets

Keeping every duration takes more space as traffic grows. Instead, choose a few boundaries and count how many requests land between them.

A **histogram bucket** is a duration range with its own counter. A **histogram** is the whole set of buckets.

Picture a post office that tallies parcels by weight range: one tick mark per parcel, in the column for its range. Where the picture can mislead you: real parcels could be weighed again later, but a histogram keeps only the tick. The exact duration is gone.

```python
BOUNDS = [50, 100, 200, 400, 800, 1600]   # upper edge of each bucket, in ms

def record(counts, duration_ms):          # counts has 7 slots, all starting at 0
    for i, upper in enumerate(BOUNDS):    # i is the slot number, upper is its edge
        if duration_ms <= upper:          # first bucket that is big enough
            counts[i] += 1
            return
    counts[-1] += 1                       # last slot: slower than 1600 ms
```

Why the last slot exists: without it, the very slowest requests would vanish from the count.

> [!question] Checkpoint 1  
> Starting from seven zeros, record the durations 30, 100, 101, 900 and 2500. What is `counts`?

> [!check]- Answer & Why  
> `[1, 1, 1, 0, 0, 1, 1]`.
>
> The value 100 goes in the "over 50, up to 100" bucket because the upper edge is included (`<=`). The value 101 moves to the next one. The value 2500 is above every bound, so it goes in the last slot.

#### Step 2: Estimate a percentile from the counts

Here is instance A after 1000 requests.

| Bucket (ms) | Count in bucket | Running total |
| --- | --- | --- |
| 0 to 50 | 500 | 500 |
| over 50 to 100 | 400 | 900 |
| over 100 to 200 | 80 | 980 |
| **over 200 to 400** | **20** | **1000** |

The **running total** (also called the **cumulative count**) is the number of requests at or below a bucket's upper edge.

1. **Find the rank:** $\lceil 0.99 \times 1000 \rceil = 990$. *Why:* we are looking for the 990th fastest request.
2. **Walk the running totals** until one reaches 990. *Why:* 980 requests finished by 200 ms, so number 990 is slower than that. All 1000 finished by 400 ms. It is therefore over 200 and at most 400.
3. **Place it inside the bucket.** It is request number $990 - 980 = 10$ of the 20 in that bucket.
4. **Assume those 20 are evenly spread.** Then number 10 of 20 sits halfway: $200 + \frac{10}{20} \times 200 = 300$ ms.

Step 4 is called **interpolation**: choosing a point between two known edges. In general:

$$
\text{estimate} = L + \frac{r - C}{c} \times (U - L)
$$

Here $L$ and $U$ are the bucket's lower and upper edges, $r$ is the rank, $C$ is the running total *before* this bucket, and $c$ is the count *inside* it.

The range "200 to 400" follows from the counts. The number "300" depends on the even-spread assumption. **A histogram percentile is an estimate.** The picture below shows three sets of 20 durations that produce the same bucket count.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" width="100%" role="img" aria-label="Three different spreads of 20 requests inside the 200 to 400 ms bucket">  
<title>(svg_diagram) Same bucket count, different true values</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="16">(svg_diagram) Same count of 20, different 10th request</text>  
<text x="10" y="53">Assumed: even</text>  
<text x="10" y="103">Possible: all fast</text>  
<text x="10" y="153">Possible: all slow</text>  
<text x="200" y="190" text-anchor="middle">200 ms</text>  
<text x="600" y="190" text-anchor="middle">400 ms</text>  
<text x="400" y="78" text-anchor="middle">10th = 300 ms</text>  
<text x="250" y="128">10th = 211 ms</text>  
<text x="550" y="128" text-anchor="end">10th = 389 ms</text>  
</g>  
<path d="M200 30V172M600 30V172" stroke="currentColor" stroke-width="1" fill="none" />  
<path d="M220 40v18M240 40v18M260 40v18M280 40v18M300 40v18M320 40v18M340 40v18M360 40v18M380 40v18M400 40v18M420 40v18M440 40v18M460 40v18M480 40v18M500 40v18M520 40v18M540 40v18M560 40v18M580 40v18M600 40v18" stroke="currentColor" stroke-width="2" fill="none" />  
<path d="M204 90v18M206 90v18M208 90v18M210 90v18M212 90v18M214 90v18M216 90v18M218 90v18M220 90v18M222 90v18M224 90v18M226 90v18M228 90v18M230 90v18M232 90v18M234 90v18M236 90v18M238 90v18M240 90v18M242 90v18" stroke="currentColor" stroke-width="1" fill="none" />  
<path d="M560 140v18M562 140v18M564 140v18M566 140v18M568 140v18M570 140v18M572 140v18M574 140v18M576 140v18M578 140v18M580 140v18M582 140v18M584 140v18M586 140v18M588 140v18M590 140v18M592 140v18M594 140v18M596 140v18M598 140v18" stroke="currentColor" stroke-width="1" fill="none" />  
<g fill="`#d9534f`">  
<circle cx="400" cy="49" r="6" />  
<circle cx="222" cy="99" r="6" />  
<circle cx="578" cy="149" r="6" />  
</g>  
</svg>

> [!question] Checkpoint 2  
> Using A's table, estimate the p50 (the rank is $\lceil 0.50 \times n \rceil$).

> [!check]- Answer & Why  
> **50 ms.** The rank is 500. The first bucket's running total is already 500, so $L = 0$, $C = 0$, $c = 500$, and the estimate is $0 + \frac{500}{500} \times 50 = 50$.
>
> The rank is the last request in that bucket, so the estimate lands on its upper edge.

#### Step 3: Merge instances by adding counts

**Merging counts across instances** means adding the histograms bucket by bucket. *Why it works:* "requests that took over 200 and up to 400 ms in the fleet" is exactly A's number plus B's number. This requires **identical bounds** on every instance.

```mermaid
flowchart TD
    A["Instance A bucket counts"] --> M["Add counts bucket by bucket"]
    B["Instance B bucket counts"] --> M
    M --> R["Find rank and walk running total"]
    R --> E["Fleet p99 estimate and its bucket"]
    A -.-> PA["A p99"]
    B -.-> PB["B p99"]
    PA -.-> X["Averaging these is a dead end"]
    PB -.-> X
```

Instance B is slower and handles less traffic.

| Bucket upper edge (ms) | 50 | 100 | 200 | 400 | 800 | 1600 | over 1600 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 500 | 400 | 80 | 20 | 0 | 0 | 0 | 1000 |
| B | 0 | 0 | 0 | 10 | 80 | 10 | 0 | 100 |
| **Fleet** | 500 | 400 | 80 | 30 | 80 | 10 | 0 | 1100 |
| Fleet running total | 500 | 900 | 980 | 1010 | 1090 | 1100 | 1100 |  |

The fleet rank is $\lceil 0.99 \times 1100 \rceil = 1089$. The first running total to reach it is 1090, in the "over 400 to 800" bucket:

$$
400 + \frac{1089 - 1010}{80} \times 400 = 795 \text{ ms}
$$

#### Step 4: The same thing in code

This uses `BOUNDS` from Step 1.

```python
import math

def estimate_percentile(counts, percent):      # percent: above 0, at most 100
    total = sum(counts)
    if total == 0:
        return None, None, None                # no requests, no percentile
    rank = math.ceil(total * percent / 100)
    before = 0                                 # requests in all faster buckets
    lower = 0
    for upper, in_bucket in zip(BOUNDS, counts):   # zip pairs each edge with its count
        if before + in_bucket >= rank:         # the rank is inside this bucket
            fraction = (rank - before) / in_bucket
            return lower + fraction * (upper - lower), lower, upper
        before += in_bucket
        lower = upper
    return None, lower, None                   # last slot: only "more than lower"

def merge(a, b):                               # both must use the same BOUNDS
    return [x + y for x, y in zip(a, b)]       # new list of pairwise sums

a = [500, 400, 80, 20, 0, 0, 0]
b = [0, 0, 0, 10, 80, 10, 0]

for name, counts in [("A", a), ("B", b), ("fleet", merge(a, b))]:
    est, low, high = estimate_percentile(counts, 99)
    print(name, "p99 about", round(est, 1), "ms, bucket", low, "to", high)

pa = estimate_percentile(a, 99)[0]
pb = estimate_percentile(b, 99)[0]
print("average of p99s:", round((pa + pb) / 2, 1))
print("weighted average:", round((pa * 1000 + pb * 100) / 1100, 1))
```

Expected output:

```text
A p99 about 300.0 ms, bucket 200 to 400
B p99 about 1520.0 ms, bucket 800 to 1600
fleet p99 about 795.0 ms, bucket 400 to 800
average of p99s: 910.0
weighted average: 410.9
```

Read the last three lines together. The merged estimate is 795 ms. The plain average is too high at 910, and the weighted average is far too low at 410.9. Both averages even fall outside, or on the wrong side of, what the counts allow: the fleet p99 must be over 400 and at most 800 ms, and 910 and 410.9 are respectively above that range and barely inside its bottom edge.

---

### Faded Example

Now instances C and D each serve **500** requests.

| Bucket upper edge (ms) | 50 | 100 | 200 | 400 | 800 | 1600 | over 1600 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C | 300 | 150 | 40 | 8 | 2 | 0 | 0 |
| D | 100 | 200 | 150 | 30 | 18 | 2 | 0 |
| Fleet | 400 | 350 | 190 | ? | ? | ? | 0 |
| Running total | 400 | 750 | 940 | ? | ? | ? | ? |

> [!question] Fill the gaps
>
> 1. Complete the fleet counts and running totals.
> 2. Rank = ?
> 3. Which bucket holds it?
> 4. Fleet p99 estimate = $L + \frac{r - C}{c} \times (U - L)$ = ?
> 5. C's p99 is 325 ms and D's is about 733.3 ms. Both served 500 requests. Does averaging work now?
> 6. Complete this function, which merges any number of instances:
>
> 
>
```python
def merge_all(instances):              # a non-empty list of count lists
    fleet = [0] * len(instances[0])    # one zero per bucket
    for counts in instances:
        for i in range(len(counts)):
            ______________________
    return ________
```

> [!check]- Answer & Why
>
> 1. Fleet counts are 38, 20 and 2. Running totals are 978, 998, 1000 and 1000. Each count is C plus D because both count the same range.
> 2. $\lceil 0.99 \times 1000 \rceil = 990$.
> 3. "Over 400 to 800", because 978 is below 990 and 998 reaches it.
> 4. $400 + \frac{990 - 978}{20} \times 400 = 640$ ms.
> 5. **No.** The average is about 529.2 ms, while the merged estimate is 640 ms. Equal traffic does not rescue averaging, because the p99 depends on how all the slow requests in both instances interleave.
> 6. `fleet[i] += counts[i]` and `return fleet`. The `return` sits outside both loops, so every instance is added before the result is handed back.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Instances use different bounds | Slot-by-slot addition mixes different ranges | Combine neighbouring buckets until only shared edges remain. Edges 100, 200, 400 and 100, 250, 400 share 100 and 400. |
| Rank lands in the last slot | There is no upper edge to interpolate towards | Report "more than 1600 ms" |
| Buckets are very wide | The true value could be anywhere in a large range | Add bounds near the durations you make decisions about |
| Fewer than 100 requests | The p99 rank equals $n$, so p99 is the single slowest request | State the request count next to the percentile |
| Code records only successful returns | Timed-out or crashed requests are missing | Record the duration on failure paths too |
| Averaging per-minute p99 values into an hourly one | Same error as averaging instances | Add the bucket counts for all the minutes, then estimate |

#### Percentiles for a time window

If bucket counters run from process start, subtract two readings, bucket by bucket.

| Bucket upper edge (ms) | 50 | 100 | 200 | 400 |
| --- | --- | --- | --- | --- |
| Reading at 10:05 | 1600 | 700 | 130 | 25 |
| Reading at 10:00 | 1000 | 400 | 50 | 5 |
| **Requests in the window** | 600 | 300 | 80 | 20 |

Estimate the percentile from the last row. If a process restarted between the readings, its counters began again from zero, so that subtraction is not valid.

Note the two kinds of adding here. Counters build up **over time**. Running totals add up **across buckets**.

#### One exact number you can get

If a bound equals your target threshold, the share of requests within it needs no estimate. For the A and B fleet, $1010 / 1100 \approx 91.8\%$ finished within 400 ms. You can compare that success ratio directly against a target.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem  
> Bounds are 100, 200, 400 and 800 ms, plus an "over 800" slot.
>
> - E: `[900, 60, 20, 20, 0]`
> - F: `[50, 20, 10, 10, 10]`
>
> 1. Find the p99 for E, for F and for the fleet.
> 2. A teammate wants to average E's and F's p99 values. Give two reasons to refuse.
> 3. The target is that 99% of requests finish within 400 ms. What are the fleet's success ratio and burn rate for this data?

> [!check]- Answer & Why  
> **1.**
>
> - **E:** 1000 requests, rank 990. Running totals are 900, 960, 980, 1000. The estimate is $400 + \frac{10}{20} \times 400 = 600$ ms.
> - **F:** 100 requests, rank 99. Only 90 requests are at or below 800 ms, so the p99 is **more than 800 ms**. No single estimate is justified.
> - **Fleet:** counts are `[950, 80, 30, 30, 10]`, 1100 requests, rank 1089. Running totals are 950, 1030, 1060, 1090, 1100. The estimate is $400 + \frac{29}{30} \times 400 \approx 786.7$ ms.
>
> **2.** First, averaging percentiles does not give the percentile of the combined requests. Second, F's value is only "more than 800", so there is not even a number to average.
>
> **3.** $1060 / 1100 \approx 96.36\%$ finished within 400 ms, so about 3.64% were too slow. The target allows 1%. The burn rate is about $3.64 / 1 \approx 3.6$. This is exact apart from rounding, because 400 is a bucket edge.

> [!question] Transfer: the canary  
> A new version runs on one canary instance. Bounds are 100, 200, 400, 800 and 1600 ms.
>
> - Old-version instances combined: 9900 requests, all in the first bucket.
> - Canary: 100 requests, all in "over 800 to 1600".
>
> The fleet p99 has not risen above 100 ms, so someone says the canary is safe. Is the merge wrong? What would you check?

> [!check]- Answer & Why  
> **The merge is correct, but the conclusion is wrong.** There are 10,000 requests and the rank is 9900. The first bucket already holds 9900, so the fleet p99 estimate is 100 ms.
>
> The canary alone has rank 99 in the 800 to 1600 bucket, for an estimate of $800 + \frac{99}{100} \times 800 = 1592$ ms. Every canary request took over 800 ms.
>
> This is an aggregate hiding a failing subset. Keep each instance's counts, estimate the canary **separately**, and compare it with the old version. Merge to answer "what did all users experience?" Keep groups separate to answer "is this particular group healthy?"

---

### Retention Anchors

**Decision triggers**

- "One percentile across instances or time windows" means: add the counts first, then estimate.
- "Is one instance or version slow?" means: estimate it separately.
- "What share finished within the target?" means: read the running total at that bound.

**Invariants**

- Counts from identical buckets can be added. Percentiles cannot be averaged.
- The counts tell you which bucket holds the percentile. The position inside that bucket is an assumption.
- Merge first, estimate last.

**Common error traps**

- Believing that weighting by traffic makes averaged percentiles correct.
- Reporting an interpolated value such as 795 ms as a measured duration. Say "about 795 ms, in the 400 to 800 ms bucket".
- Inventing a number when the rank is in the last slot.
- Treating a healthy fleet percentile as proof that every instance is healthy.
