## Worked Cases: Latency Percentiles and the Slow Tail

### Advance Organizer

**Goal.** Given a raw list of how long requests took, you will compute the mean, p50, p95 and p99, and predict which of them a few very slow requests will move.

**Three words first:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Request** | A message asking a program to do something | Your phone asks, "show my orders" |
| **Response** | The answer sent back | The list of orders arrives |
| **Latency** | The time from sending the request to getting the response | 42 ms |

A **millisecond (ms)** is one thousandth of a second, so 2,000 ms is 2 seconds. A **service** is a program that keeps running and answers requests.

**What you already know and will use:**

- **Percentages:** 95% of 20 is $0.95 \times 20 = 19$.
- **Program logic:** a function takes a list, works on it and returns a result.
- **Terminal:** you can save a file and run it with `python3 filename.py`.

**When this applies.** Use it whenever many requests each have a duration and someone asks, "How slow is it for users?"

### The case

Users complain that the orders page sometimes hangs. Here is part of the raw record:

```text
request   action           latency
   1      show my orders     42 ms
   2      show my orders     51 ms
   3      show my orders     38 ms
   4      show my orders     47 ms
   5      show my orders   2100 ms
  ...
```

Across 20 requests, 18 took between 38 and 57 ms. The other two took 1,900 ms and 2,100 ms.

> [!question] Entry Prediction  
> A summary screen reports only the **mean** (the average: total time divided by number of requests).
>
> 1. Guess the mean: about 50 ms, about 250 ms, or about 2,000 ms?
> 2. Did any request actually take about that long?
> 3. What did a typical request experience?

> [!check]- Answer & Why
>
> 1. The mean is **242 ms**.
> 2. **No.** Every request took either under 60 ms or over 1,800 ms.
> 3. About **47 ms**.
>
> The mean adds up all the time and shares it equally. The two slow requests contribute 4,000 of the 4,840 ms total, so they drag the result upward. The result describes neither the fast group nor the slow group.

### Conceptual Why + Worked Example

#### Position instead of size

To describe what requests experienced, line them up from fastest to slowest and read the value at a chosen **position**.

A **percentile** is such a value. **p95** is the latency at the position where at least 95% of requests are that fast or faster. **p50** is the halfway point, and **p99** is near the slow end. That slow end of the sorted list is called the **tail**.

This unit uses the **nearest-rank** rule. A **rank** is a position counted from 1, and $N$ is the number of requests:

$$
\text{rank} = \frac{p}{100} \times N, \text{ rounded up to a whole number}
$$

We round **up** because the rule says "at least". For p99 of 20 requests, $0.99 \times 20 = 19.8$. Stopping at rank 19 covers only 95%, so we need rank 20.

```mermaid
flowchart TD
    A["Raw latencies in arrival order"] --> B["Add all values, divide by N"]
    B --> C["Mean: depends on how BIG every value is"]
    A --> D["Sort from fastest to slowest"]
    D --> E["Rank = p percent of N, rounded up"]
    E --> F["Percentile: the value at that POSITION"]
```

#### Worked example by hand

**Step 1: Sort.** Position has no meaning until the list is in order.

| Rank | 1 to 9 | **10** | 11 to 16 | 17 | 18 | **19** | **20** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Latency (ms) | 38 to 46, one each | **47** | 48 to 53, one each | 55 | 57 | **1900** | **2100** |

**Step 2: Compute the mean.** The 18 fast requests total 840 ms. Adding the two slow ones gives 4,840 ms.

$$
\text{mean} = \frac{4840}{20} = 242 \text{ ms}
$$

**Step 3: Find each rank, then read the value.**

| Statistic | Rank calculation | Rank | Value |
| --- | --- | --- | --- |
| p50 | $0.50 \times 20 = 10$ | 10 | **47 ms** |
| p95 | $0.95 \times 20 = 19$ | 19 | **1900 ms** |
| p99 | $0.99 \times 20 = 19.8$, round up | 20 | **2100 ms** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 160" role="img" aria-label="(svg_diagram) Latency number line: 18 requests cluster near 47 ms, two sit near 2000 ms, and the mean of 242 ms falls in an empty gap" width="100%">  
<title>(svg_diagram) The mean falls where no request is</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="320" y="16" text-anchor="middle" font-weight="bold">(svg_diagram) The mean falls where no request is</text>  
<line x1="40" y1="110" x2="600" y2="110" stroke="currentColor" stroke-width="1.5" />  
<rect x="49.7" y="48" width="4.8" height="62" />  
<text x="30" y="40">18 requests (p50 = 47)</text>  
<line x1="101.6" y1="58" x2="101.6" y2="110" stroke="currentColor" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="108" y="68">mean = 242: no request here</text>  
<circle cx="523.6" cy="104" r="5" />  
<circle cx="574.5" cy="104" r="5" />  
<text x="538" y="74" text-anchor="end">p95 = 1900</text>  
<text x="574.5" y="90" text-anchor="middle">p99 = 2100</text>  
<text x="40" y="128" text-anchor="middle">0</text>  
<text x="167.3" y="128" text-anchor="middle">500</text>  
<text x="294.5" y="128" text-anchor="middle">1000</text>  
<text x="421.8" y="128" text-anchor="middle">1500</text>  
<text x="549.1" y="128" text-anchor="middle">2000</text>  
<text x="320" y="150" text-anchor="middle">latency (ms)</text>  
</g>  
</svg>

#### The same procedure as a program

```python
def summarize(durations):
    ordered = sorted(durations)        # sorted copy; the original is untouched
    n = len(ordered)
    mean = sum(ordered) / n            # total time shared equally

    def percentile(p):                 # p is a whole number from 1 to 100
        rank = (p * n + 99) // 100     # p percent of n, rounded UP
        return ordered[rank - 1]       # ranks start at 1, list indexes at 0

    return {"mean": mean, "p50": percentile(50),
            "p95": percentile(95), "p99": percentile(99)}

today = [42, 51, 38, 47, 2100, 44, 40, 55, 49, 43,
         46, 39, 53, 41, 1900, 48, 45, 50, 52, 57]
print(summarize(today))
# {'mean': 242.0, 'p50': 47, 'p95': 1900, 'p99': 2100}
```

The `//` operator divides and throws away the remainder. Adding 99 before dividing by 100 makes any remainder count as one more whole step, which rounds up.

#### Which numbers moved?

Compare with a normal day, where the two slow requests had instead taken 54 and 56 ms:

| Statistic | Normal day | Slow day | What happened |
| --- | --- | --- | --- |
| Mean | 47.5 | 242 | Moved a lot |
| p50 | 47 | 47 | Did not move |
| p95 | 56 | 1900 | Jumped into the slow group |
| p99 | 57 | 2100 | Jumped into the slow group |

**The prediction rule.** Suppose $k$ requests become slower than all the others. A percentile lands among those slow ones only when $k$ is **greater than** $N - \text{rank}$, the number of positions above it.

| Statistic ($N = 20$) | Positions above its rank | Slow requests needed to take it over |
| --- | --- | --- |
| p50 | 10 | 11 |
| p95 | 1 | 2 |
| p99 | 0 | 1 |

The mean has no such threshold. Even one slower request raises it.

#### Is p99 too rare to matter?

> [!question] Predict before opening  
> Loading one screen of an app takes 40 requests. Each has a 1% chance of landing in the slowest 1%, independently of the others. About what share of screen loads include at least one of those slow requests: 1%, 10% or 33%?

> [!check]- Answer & Why  
> About **33%**.
>
> One request avoids the slow group with chance 0.99. When events are independent (one does not affect another), you multiply their chances. All 40 avoid it with chance $0.99^{40} \approx 0.67$. So $1 - 0.67 = 0.33$.
>
> A user meets many requests, so a slowness that is rare **per request** can be common **per user**. With 100 requests, the share is about 63%. Real slow requests are often not independent, so the exact share will differ.

Volume matters too. At 1,000,000 requests a day, the slowest 1% is about 10,000 requests.

### Faded Example

A different action recorded 40 requests. After sorting:

- Ranks 1 to 30 are all **50 ms**.
- Ranks 31 to 39 are all **80 ms**.
- Rank 40 is **4000 ms**.

> [!question] Fill in the missing steps  
> **A. Mean.** Total time = $30 \times 50 + 9 \times 80 + 4000 =$ ______, so mean = ______.
>
> **B. Ranks and values.**
>
| Statistic | Rank | Value |
| --- | --- | --- |
| p50 | ______ | ______ |
| p95 | ______ | ______ |
| p99 | ______ | ______ |
>
> **C. Code.** Complete the two blanks. Here `[50] * 30` means a list holding 50 thirty times, and `+` joins lists.
>
> 
>
```python
def percentile(durations, p):
    ordered = sorted(durations)
    n = len(ordered)
    rank = ______              # blank 1
    return ______              # blank 2

data = [50] * 30 + [80] * 9 + [4000]
```
>
> **D. Predict.** If the 4000 had been 80, which of the four statistics would differ?

> [!check]- Answer & Why  
> **A.** Total = 6,220 ms. Mean = $6220 / 40 = 155.5$ ms.
>
> **B.**
>
| Statistic | Rank | Value | Why |
| --- | --- | --- | --- |
| p50 | 20 | 50 ms | $0.50 \times 40 = 20$ |
| p95 | 38 | 80 ms | $0.95 \times 40 = 38$ |
| p99 | 40 | 4000 ms | $0.99 \times 40 = 39.6$, rounded up |
>
> **C.** Blank 1 is `(p * n + 99) // 100`. Blank 2 is `ordered[rank - 1]`, because the first item in a list has index 0.
>
> **D.** The mean would be 57.5 instead of 155.5, and p99 would be 80 instead of 4000. p50 and p95 stay the same. There is one slow request and two positions above p95's rank, so it cannot reach that far down the list.
>
> Note that p95 looks healthy here even though one user waited 4 seconds.

### Boundary Conditions & Failure Modes

**1. Small lists make p99 the maximum.** With fewer than 100 requests, the p99 rank equals $N$. One unusual request then sets p99. Report $N$ next to every percentile.

**2. Percentiles cannot be averaged.**

| Time period | Requests | p95 |
| --- | --- | --- |
| Minute A | 100, all 50 ms | 50 ms |
| Minute B | 10, all 1000 ms | 1000 ms |
| Average of the two p95 values |  | 525 ms (**wrong**) |
| p95 of all 110 requests together |  | 1000 ms (rank 105) |

The average ignores how many requests each minute had and where they fall in the combined order. Combine the raw latencies first, then compute.

**3. "Unmoved" means "did not jump to the slow group".** If previously fast requests become the slow ones, p50 or p95 can shift slightly among the normal values, because the remaining requests change positions.

**4. Tools may disagree a little.** Some tools estimate a value **between** two neighboring ranks (called interpolation). For our 20 requests, a common median rule gives 47.5 instead of 47. Check which rule a tool uses before comparing its numbers with yours.

**5. One number hides the shape.** If half the requests take 50 ms and half take 2,000 ms, nearest-rank p50 reports 50 ms. Read several percentiles together, plus the maximum.

**6. Missing data.** The function above fails on an empty list, since it divides by zero. Also, a request that has not finished has no latency in the list, so the results can look better than what users are living through.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without looking back, write a function that returns the mean, p50, p95 and p99. Then apply it, by hand and by running it, to these 25 latencies in ms:
>
> 
>
```python
[120, 95, 110, 105, 3000, 100, 130, 90, 115, 125, 98, 102, 108,
 112, 118, 122, 128, 92, 96, 104, 106, 114, 116, 124, 126]
```
>
> Then predict: the 90 ms request is changed to 2500 ms. What happens to each of the four statistics?

> [!check]- Answer & Why
>
> 
>
```python
def summarize(durations):
    ordered = sorted(durations)
    n = len(ordered)
    def percentile(p):
        return ordered[(p * n + 99) // 100 - 1]
    return {"mean": sum(ordered) / n, "p50": percentile(50),
            "p95": percentile(95), "p99": percentile(99)}
```
>
| Statistic | Rank | Before | After | Why it behaves this way |
| --- | --- | --- | --- | --- |
| Mean | none | 226.24 | 322.64 | Total rises from 5,656 to 8,066 ms |
| p50 | 13 | 112 | 114 | A fast value left the lower half, so positions shift by one |
| p95 | 24 | 130 | 2500 | Two slow requests exceed the one position above rank 24 |
| p99 | 25 | 3000 | 3000 | The maximum is still the same request |
>
> Before the change, 24 of 25 requests were faster than the mean. Note the ranks: 12.5 rounds up to 13, 23.75 to 24, and 24.75 to 25.

> [!question] Transfer: choose between two services  
> Over 100 requests each:
>
> - **Service A:** every request takes 200 ms.
> - **Service B:** 98 requests take 50 ms and 2 take 5000 ms.
>
> A colleague says, "B has the lower mean, so it is better for users." Compute the mean, p50, p95 and p99 for both. Then judge the claim for a screen that needs 50 requests, assuming each B request independently has a 2% chance of being slow.

> [!check]- Answer & Why
>
| Statistic | A | B |
| --- | --- | --- |
| Mean | 200 | 149 |
| p50 | 200 | 50 |
| p95 | 200 | 50 |
| p99 | 200 | 5000 |
>
> The claim does not follow. B is faster for most individual requests, but its slow tail is 25 times A's latency. For a 50-request screen, the chance of meeting at least one 5-second request is $1 - 0.98^{50} \approx 64\%$.
>
> If the screen waits for all its requests, most B screen loads would take at least 5 seconds. A would be the better choice there. For an action that uses one request, B might be preferable. The decision depends on how users experience the requests, which the mean cannot tell you.

### Retention Anchors

**Decision triggers**

- Someone quotes an average latency → ask for p50, p95, p99 and $N$.
- You need the typical request → look at p50.
- You suspect some users are suffering → look at p95, p99 and the maximum.
- Someone calls p99 rare → ask how many requests one user makes.

**Invariants**

- Sort first. Then rank = $p\%$ of $N$, rounded up.
- A percentile jumps to the slow group only if $k > N - \text{rank}$.
- p50 ≤ p95 ≤ p99 ≤ maximum, always.

**Error traps**

- Reading the mean as what a typical user experienced.
- Averaging percentiles from different time periods or groups.
- Forgetting that list index = rank − 1.
- Trusting p99 computed from only a few requests.
