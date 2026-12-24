## Percentiles by Sorting and Counting

### Advance Organizer

**Goal.** Given a list of delays, find p50, p95 and p99 by hand, and state what share of records would miss a chosen time limit.

**Prerequisites**

- **Loops and accumulators (ch00.it01):** a loop visits each record in turn, and an accumulator is a variable that keeps a running count or total.
- **Basic arithmetic:** you can multiply, divide and find a share such as 3 out of 20 = 15%.
- **Time as data (ch00.it11):** a UTC instant marks one exact moment, and two machines' clocks can disagree (clock skew).

**When to use this.** Use it when you have many measurements of the same kind and need to know both what usually happens and how bad the slow cases get.

Here, the **delay** of a record is the time from its creation to its arrival:

$$
\text{delay} = \text{arrival instant} - \text{creation instant}
$$

A record created at 10:00:00 UTC that arrives at 10:00:04 UTC has a delay of 4 seconds.

> [!question] Entry Prediction  
> These are 20 delays in seconds, in the order the records arrived (made-up data):
>
> `4, 2, 3, 95, 2, 5, 3, 4, 2, 6, 3, 4, 30, 2, 5, 3, 4, 8, 3, 12`
>
> Their average is exactly 10 seconds. Before reading on, guess what share of records took **longer than 10 seconds**, and what delay a typical record had.

> [!check]- Answer & Why  
> Only 3 of the 20 records (12, 30 and 95 seconds) took longer than 10 seconds, which is **15%**. A typical record took about **4 seconds**.
>
> If you guessed "about half are above average", the trap is that a few very large values pull the average upward. Here 85% of records are *below* it.

### Conceptual Why + Worked Example

#### Step 1: Sort the delays

A **sorted sample** is your set of measurements (the sample) arranged from smallest to largest.

**Why sort?** Questions such as "how slow is the slowest 5%?" are about position in line. After sorting, every value has a position, called its **rank**, counting from 1.

| Ranks | 1–4 | 5–9 | 10–13 | 14–15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Delay (s) | 2 | 3 | 4 | 5 | 6 | 8 | 12 | 30 | 95 |

Keep repeated values. Four records with a 2-second delay occupy four ranks, because each one really happened.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Sorted sample of 20 delays with p50, p95 and p99 marked (svg_diagram)</title>  
<text x="40" y="18" font-size="13" fill="currentColor">Sorted sample of 20 delays, in seconds (svg_diagram)</text>  
<g fill="currentColor" opacity="0.45">  
<rect x="40" y="216" width="22" height="4" /><rect x="69" y="216" width="22" height="4" /><rect x="98" y="216" width="22" height="4" /><rect x="127" y="216" width="22" height="4" />  
<rect x="156" y="214" width="22" height="6" /><rect x="185" y="214" width="22" height="6" /><rect x="214" y="214" width="22" height="6" /><rect x="243" y="214" width="22" height="6" /><rect x="272" y="214" width="22" height="6" />  
<rect x="330" y="212" width="22" height="8" /><rect x="359" y="212" width="22" height="8" /><rect x="388" y="212" width="22" height="8" />  
<rect x="417" y="210" width="22" height="10" /><rect x="446" y="210" width="22" height="10" /><rect x="475" y="208" width="22" height="12" /><rect x="504" y="204" width="22" height="16" /><rect x="533" y="196" width="22" height="24" />  
</g>  
<g fill="`#d97706`">  
<rect x="301" y="212" width="22" height="8" /><rect x="562" y="160" width="22" height="60" /><rect x="591" y="30" width="22" height="190" />  
</g>  
<line x1="36" y1="200" x2="555" y2="200" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="40" y="193" font-size="12" fill="currentColor">average = 10 s</text>  
<line x1="312" y1="172" x2="312" y2="208" stroke="`#d97706`" />  
<text x="312" y="166" font-size="12" text-anchor="middle" fill="currentColor">p50: rank 10 = 4 s</text>  
<text x="582" y="152" font-size="12" text-anchor="end" fill="currentColor">p95: rank 19 = 30 s</text>  
<text x="585" y="42" font-size="12" text-anchor="end" fill="currentColor">p99: rank 20 = 95 s</text>  
<line x1="36" y1="220" x2="620" y2="220" stroke="currentColor" />  
<g font-size="11" text-anchor="middle" fill="currentColor">  
<text x="51" y="235">2</text><text x="80" y="235">2</text><text x="109" y="235">2</text><text x="138" y="235">2</text><text x="167" y="235">3</text><text x="196" y="235">3</text><text x="225" y="235">3</text><text x="254" y="235">3</text><text x="283" y="235">3</text><text x="312" y="235">4</text><text x="341" y="235">4</text><text x="370" y="235">4</text><text x="399" y="235">4</text><text x="428" y="235">5</text><text x="457" y="235">5</text><text x="486" y="235">6</text><text x="515" y="235">8</text><text x="544" y="235">12</text><text x="573" y="235">30</text><text x="602" y="235">95</text>  
</g>  
<text x="326" y="258" font-size="12" text-anchor="middle" fill="currentColor">rank 1 (fastest) → rank 20 (slowest)</text>  
</svg>

The picture shows a **long tail**: most values are small and close together, while a few stretch far above them.

#### Step 2: Turn a percentage into a rank

The **95th percentile**, written **p95**, is the smallest value in the sample such that at least 95% of values are at or below it. p50 (also called the median) and p99 work the same way.

Finding a **percentile by rank** takes one calculation. For percentile $p$ and $n$ values:

$$
k = \left\lceil \frac{p}{100} \times n \right\rceil
$$

The brackets $\lceil\ \rceil$ mean "round up to the next whole number". A whole number stays as it is. The answer is the value at rank $k$.

| Percentile | Calculation | Rank $k$ | Value | Why this rank |
| --- | --- | --- | --- | --- |
| p50 | 0.50 × 20 = 10 | 10 | **4 s** | 10 of 20 records are 50% |
| p95 | 0.95 × 20 = 19 | 19 | **30 s** | 19 of 20 records are 95% |
| p99 | 0.99 × 20 = 19.8 | 20 | **95 s** | 19 records reach only 95%, so round up |

This is called the **nearest-rank** rule. Some tools use other rules, covered under Boundary Conditions.

#### Step 3: Count the share that misses a cutoff

A **cutoff** is the longest delay you will accept. A record **misses** it when its delay is strictly greater than the cutoff, so arriving exactly on the limit counts as on time.

$$
\text{share missed} = \frac{\text{number of delays greater than the cutoff}}{n}
$$

For a 10-second cutoff: 12, 30 and 95 miss it, so 3 / 20 = **15%**.

The same procedure in Python, for reading:

```python
delays = [4, 2, 3, 95, 2, 5, 3, 4, 2, 6, 3, 4, 30, 2, 5, 3, 4, 8, 3, 12]
ordered = sorted(delays)

def percentile(ordered, p):          # p is a whole number from 1 to 100
    n = len(ordered)
    k = (p * n + 99) // 100          # p% of n, rounded up
    return ordered[k - 1]            # Python positions start at 0

missed = 0                           # accumulator
for d in delays:
    if d > 10:
        missed += 1

print(percentile(ordered, 50), percentile(ordered, 95), percentile(ordered, 99))  # 4 30 95
print(missed / len(delays))                                                       # 0.15
```

`//` divides and drops the remainder. Adding 99 first makes the result round up.

**Ties matter.** p50 is 4 seconds, yet only 7 of 20 records (35%) are slower than 4 seconds, because several records share that value. The guarantee is "**at most** 50% are above p50", not "exactly 50%".

#### Misconception 1: "The average shows how late a bad case is"

Compare two pipelines with a 10-second cutoff:

|  | Pipeline A: all 20 delays are 10 s | Pipeline B: the worked example |
| --- | --- | --- |
| Average | 10 s | 10 s |
| p95 | 10 s | 30 s |
| Slowest | 10 s | 95 s |
| Share missing cutoff | 0% | 15% |

The averages match, but the experience differs. An average spreads the total delay evenly across records, which hides how it was actually distributed.

It can also move a lot because of one record. If the 95 became 955, the average would jump from 10 to 53 seconds, while p50 and p95 would stay at 4 and 30.

#### Misconception 2: "The 99th percentile is the maximum"

It was in the example above, but only because the sample was small. Now take 200 delays, already grouped by value:

| Delay (s) | 2 | 3 | 5 | 8 | 20 | 45 | 60 | 300 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Records | 90 | 60 | 30 | 10 | 6 | 2 | 1 | 1 |
| Last rank in group | 90 | 150 | 180 | 190 | 196 | 198 | 199 | 200 |

The bottom row is a running total (an accumulator again). To find a rank, take the first group whose last rank reaches it.

- p50: rank 100, so **3 s**
- p95: rank 190, so **8 s**
- p99: rank 198, so **45 s**
- Maximum: **300 s**

p99 leaves up to 1% of records above it. Those records (here 60 and 300 seconds) can be far worse than p99.

### Faded Example

Sixteen delays in seconds, with a cutoff of 10 seconds:

`7, 5, 9, 5, 48, 6, 7, 5, 21, 6, 8, 5, 6, 130, 7, 6`

> [!question] Fill in the blanks  
> **Step 1, sort** (the start is done for you because sorting keeps repeats):  
> `5, 5, 5, 5, 6, 6, __, __, __, __, __, __, __, __, __, __`
>
> **Step 2, p50** (worked): 0.50 × 16 = 8, so rank 8, so p50 = `____`
>
> **Step 3, p95:** 0.95 × 16 = `____`, so rank `____`, so p95 = `____`
>
> **Step 4, p99:** rank `____`, so p99 = `____`
>
> **Step 5, share missing 10 s:** `____` out of 16 = `____`%

> [!check]- Answer & Why  
> **Sorted:** `5, 5, 5, 5, 6, 6, 6, 6, 7, 7, 7, 8, 9, 21, 48, 130`
>
> **p50 = 6 s.** It is the value at rank 8.
>
> **p95:** 0.95 × 16 = 15.2, which rounds **up** to rank 16, so p95 = **130 s**. Rank 15 would cover only 15/16 = 93.75%, which is short of 95%.
>
> **p99:** 0.99 × 16 = 15.84, so rank 16 and p99 = **130 s**. With so few records, p95 and p99 both land on the maximum.
>
> **Share missed:** 21, 48 and 130 are above 10, so 3/16 = **18.75%**.

### Boundary Conditions & Failure Modes

**1. The past predicts the future only while the system keeps behaving the same way.** A percentile describes the records you measured. Using it as a forecast is an [Inference]. A traffic surge, a slower machine, a code change or a growing backlog can make it wrong.

**2. Sorting erases time order.** These two sequences have identical percentiles:

| Arrival order of delays (s) | What it suggests |
| --- | --- |
| 2, 4, 6, 8, 10, 12 | Delay is climbing, as it would with a growing backlog |
| 8, 2, 12, 4, 10, 6 | Delay varies with no clear direction |

Look at the delays in time order before you summarize them.

**3. Small samples cannot show a rare case well.** With fewer than 20 values, nearest-rank p95 is always the maximum. With fewer than 100, p99 is always the maximum. Even with 200 values, only two sit above the p99 rank.

**4. Missing records flatter the numbers.** Suppose 20 records were sent, 18 arrived (1 of them late), and 2 are still missing after the cutoff has passed. The share missed is 3/20 = 15%, not 1/18 ≈ 5.6%. A missing arrival time is unknown (NULL), and silently dropping it removes the worst cases.

**5. Clock skew distorts delays.** If the creating and receiving machines disagree by 3 seconds, every delay between them is off by 3 seconds. A negative delay is a warning sign of this.

**6. Do not average percentiles.** Say hour 1 has 100 delays of 2 s (p95 = 2 s). Hour 2 has 90 delays of 2 s and 10 of 60 s (p95 = 60 s). The average of the two p95 values is 31 s. The true p95 of all 200 records is **2 s**, at rank 190. Combine the raw values first, then sort.

**7. Tools use different rules.** [Unverified: recalled from documentation, not run here]

| Tool call | Behavior | p95 of the worked example |
| --- | --- | --- |
| PostgreSQL `percentile_disc(0.95)` | Picks a real value, as nearest-rank does | 30 s |
| PostgreSQL `percentile_cont(0.95)` | Blends the two neighboring values | 33.25 s |
| NumPy `percentile`, default | Blends the two neighboring values | 33.25 s |
| NumPy `percentile` with `method="inverted_cdf"` | Picks a real value, as nearest-rank does | 30 s |

State which rule you used when you report a percentile.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: solve without looking back  
> Twenty-five delays in seconds:
>
> `2, 1, 3, 1, 16, 2, 4, 1, 240, 2, 3, 1, 5, 2, 11, 1, 2, 3, 40, 2, 1, 7, 2, 4, 3`
>
> 1. Find p50, p95 and p99.
> 2. What share misses a 10-second cutoff?
> 3. The average is 14.36 s. A colleague says, "A typical record takes about 14 seconds, and p99 is by definition the slowest record." Correct both claims.

> [!check]- Answer & Why  
> **Sorted:** `1,1,1,1,1,1, 2,2,2,2,2,2,2, 3,3,3,3, 4,4, 5, 7, 11, 16, 40, 240`
>
> 1. p50: 12.5 rounds up to rank 13, so **2 s**. p95: 23.75 rounds up to rank 24, so **40 s**. p99: 24.75 rounds up to rank 25, so **240 s**.
> 2. 11, 16, 40 and 240 are above 10, so 4/25 = **16%**.
> 3. A typical record takes about **2 s**. The single 240 s record pulls the average up. p99 equals the slowest record here only because there are fewer than 100 values. In a larger sample, records can sit above p99.

> [!question] Transfer: choosing a timeout  
> Last week, the p95 response time of a service was 800 ms (milliseconds, thousandths of a second). You set the caller's timeout to 800 ms, and the caller retries after a timeout. Today you expect 8,000 first attempts.
>
> 1. If the service behaves as it did last week, how many first attempts should time out?
> 2. Does a timeout prove that the service did not do the work?
> 3. Today 30% are timing out. What does that tell you?

> [!check]- Answer & Why
>
> 1. At most about 5% were slower than p95, so expect **about 400 or fewer** of 8,000. This is a forecast [Inference], not a guarantee.
> 2. **No.** This is timeout ambiguity: the work may have finished, or may finish later. Retrying can then create a retry-induced duplicate.
> 3. The system is no longer behaving as it did when you measured it, so last week's p95 no longer describes it. The retries also add to the arrival rate, which can grow a backlog and slow responses further. Investigate the current delays in time order before picking a new timeout.

### Retention Anchors

**Decision triggers**

| You want to know | Use |
| --- | --- |
| What usually happens | p50 |
| How slow the slow cases get | p95 or p99, plus the maximum |
| Whether a time promise is kept | Share of records above the cutoff |

**Invariants**

- **Sort, multiply, round up, pick.**
- At least $p$% of the sample is at or below the p$p$ value, so at most $(100 - p)$% is above it.
- A percentile is a statement about one particular sample.

**Error traps**

- Reading the average as the typical case or the bad case.
- Treating p99 as the maximum.
- Rounding the rank down or to the nearest number.
- Removing repeated values before ranking.
- Dropping records that never arrived.
- Averaging percentiles from separate groups.
- Forecasting from old data after the system has changed.
