## Latency Histograms: Seeing the Shape of Waiting

### Advance Organizer

**Where you are.** You are learning to read a *serving trace*, the recorded history of requests sent to a language model service.

**Refresher.** In the previous unit you wrote a parser that turns trace records into per-request values such as queue wait and time to first token (TTFT).

**The problem now.** A list of thousands of values is too long to read, and a single average throws away most of what is in it. A **histogram** is a short table of counts that keeps the *shape* of the values. That shape gives you your first clue about *why* some requests are slow.

**By the end you can:**

- Sort queue-wait and TTFT values into buckets, by hand and in code.
- Recognize a long tail and two humps.
- Test whether different kinds of requests are mixed together.

> [!question] Entry Prediction  
> A report says: "20 requests, average TTFT 1.2 seconds." You sort those 20 TTFTs into half-second ranges. What do you expect in the range from 1.0 to 1.5 seconds?
>
> - **A.** Most of the requests, with fewer on each side.
> - **B.** About as many as in every other range.
> - **C.** Few or none.
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> The average alone cannot tell you, because very different sets of values can share one average. In the trace below the answer is **C**: the range that contains the average holds **zero** requests. If you chose A, you pictured values clustering evenly around the average. This unit shows why latency often does not behave that way.

---

### Concrete-to-Abstract Model

#### The concrete case: 20 requests

A **gateway** is the program that receives every request first and passes it to a model server. Ours writes one record per request, reading all times from its own clock, in milliseconds (ms):

```json
{"id":"r01","prompt_tokens":310,"t_arrival_ms":0,"t_start_ms":20,"t_first_ms":230}
{"id":"r03","prompt_tokens":6200,"t_arrival_ms":900,"t_start_ms":940,"t_first_ms":3040}
{"id":"r19","prompt_tokens":240,"t_arrival_ms":9100,"t_start_ms":13400,"t_first_ms":13580}
```

From the anatomy of one request:

- **Queue wait** = `t_start_ms − t_arrival_ms`
- **TTFT** = `t_first_ms − t_arrival_ms`

So TTFT contains the queue wait, followed by the prefill interval (from the start of work to the first token).

| id | prompt tokens | queue wait (ms) | TTFT (ms) | id | prompt tokens | queue wait (ms) | TTFT (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| r01 | 310 | 20 | 230 | r11 | 5900 | 70 | 2120 |
| r02 | 280 | 50 | 240 | r12 | 340 | 650 | 880 |
| r03 | 6200 | 40 | 2140 | r13 | 300 | 40 | 240 |
| r04 | 450 | 30 | 330 | r14 | 6800 | 180 | 2420 |
| r05 | 390 | 80 | 350 | r15 | 420 | 90 | 370 |
| r06 | 220 | 10 | 180 | r16 | 290 | 1400 | 1600 |
| r07 | 7100 | 120 | 2420 | r17 | 6400 | 30 | 2190 |
| r08 | 330 | 60 | 280 | r18 | 360 | 110 | 350 |
| r09 | 510 | 150 | 460 | r19 | 240 | 4300 | 4480 |
| r10 | 260 | 20 | 200 | r20 | 6600 | 300 | 2500 |

#### Worked example: bucket TTFT by hand

A **bucket** is a range of values. Its **count** is how many values fall inside it. The boundaries of a bucket are its **edges**, and the distance between them is its **width**.

**Step 1: Choose a width.** Use 500 ms. *Why:* it is narrow enough to separate a 200 ms wait from a 2,000 ms wait, and wide enough that the table stays short.

**Step 2: Fix the edge rule.** A bucket includes its lower edge and excludes its upper edge. *Why:* every value must land in exactly one bucket. So r20, at exactly 2500 ms, goes in 2500–2999, not 2000–2499.

**Step 3: Add a catch-all last bucket**, "3000 and above." *Why:* you do not know in advance how large the slowest value will be.

**Step 4: Count.**

| TTFT bucket (ms) | requests in it | count |
| --- | --- | --- |
| 0–499 | r01, r02, r04, r05, r06, r08, r09, r10, r13, r15, r18 | **11** |
| 500–999 | r12 | 1 |
| 1000–1499 | none | 0 |
| 1500–1999 | r16 | 1 |
| 2000–2499 | r03, r07, r11, r14, r17 | **5** |
| 2500–2999 | r20 | 1 |
| 3000+ | r19 | 1 |

**Step 5: Check the total.** $11+1+0+1+5+1+1 = 20$. *Why:* a mismatch means a value was skipped or counted twice.

**Step 6: Compare with the average.** The 20 TTFTs add to 23,980 ms, so the average is $23980 / 20 = 1199$ ms. That falls in the empty bucket.

#### The structure

```mermaid
flowchart TD
    A["Trace records, one per request"] --> B{"Has the timestamps this metric needs?"}
    B -- "No" --> C["Count separately as unmeasured"]
    B -- "Yes" --> D["Subtract timestamps to get the value"]
    D --> E["Place the value in exactly one bucket"]
    E --> F["Read the shape of the counts"]
    F --> G["Split by one request field and bucket again"]
    G --> H{"Do the groups land in different places?"}
    H -- "Yes" --> I["That field is a lead on the cause"]
    H -- "No" --> J["Try another field"]
```

For equal-width buckets numbered from 0, a value $v$ with width $w$ belongs to bucket number

$$
i = \lfloor v / w \rfloor
$$

The brackets $\lfloor\ \rfloor$ mean "round down to a whole number." For r16, $\lfloor 1600/500 \rfloor = 3$, which is the fourth bucket (1500–1999).

**Invariant:** bucket counts add up to the number of measured values. Measured plus unmeasured adds up to the number of records.

---

### Worked → Faded Practice + Misconception Repair

#### Worked: the same steps in code

Save the records in a file named `trace.jsonl`, one JSON record per line.

```python
import json

def histogram(values_ms, width_ms=500, n_buckets=7):
    counts = [0] * n_buckets
    for v in values_ms:
        i = v // width_ms               # divide, then round down
        i = min(i, n_buckets - 1)       # last bucket catches the rest
        counts[i] += 1
    return counts

def show(counts, width_ms=500):
    for i in range(len(counts)):
        low = i * width_ms
        if i == len(counts) - 1:
            label = f"{low}+"
        else:
            label = f"{low}-{low + width_ms - 1}"
        print(f"{label:>10} | {'#' * counts[i]} {counts[i]}")

queue_waits, ttfts = [], []
never_started, no_first_token = 0, 0

with open("trace.jsonl") as f:
    for line in f:
        r = json.loads(line)
        if r.get("t_start_ms") is None:
            never_started += 1
        else:
            queue_waits.append(r["t_start_ms"] - r["t_arrival_ms"])
        if r.get("t_first_ms") is None:
            no_first_token += 1
        else:
            ttfts.append(r["t_first_ms"] - r["t_arrival_ms"])

show(histogram(ttfts))
print("never started:", never_started, "| no first token:", no_first_token)
```

For the 20 records this prints:

```text
     0-499 | ########### 11
   500-999 | # 1
 1000-1499 |  0
 1500-1999 | # 1
 2000-2499 | ##### 5
 2500-2999 | # 1
     3000+ | # 1
never started: 0 | no first token: 0
```

Using whole milliseconds keeps values that sit on an edge from being shifted by decimal rounding in the computer.

#### Faded: now bucket the queue waits

> [!question] Your turn  
> Using the queue-wait columns and the same seven buckets:
>
> 1. Fill in the seven counts.
> 2. The queue waits add to 7,750 ms. Find the average.
> 3. Count how many requests waited *less* than the average.
> 4. Describe the shape in one sentence.

> [!check]- Answer & Why
>
> 1. **Counts:** 17, 1, 1, 0, 0, 0, 1. The three outside the first bucket are r12 (650), r16 (1400) and r19 (4300).
> 2. **Average:** $7750/20 = 387.5$ ms.
> 3. **17 of 20** waited less than the average.
> 4. **Shape:** one tall cluster near zero and a few values stretching far to the right.
>
> **Why the average sits there:** three large waits pull it upward. Most requests never experienced anything close to 388 ms.

#### Name the shape: the long tail

A **long tail** is a thin spread of values reaching far above where most values sit. Queue wait here has one. The tail holds few requests, but each of those users really did wait.

#### Name the shape: two humps

A **hump** is a cluster of tall bars with lower bars beside it. TTFT here has two: one at 0–499 ms and one at 2000–2499 ms.

Two humps suggest that two **hidden populations**, meaning two groups that behave differently, have been poured into one table. To test this, split by a field and bucket each group separately. Here we split on prompt length:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="TTFT histogram split by prompt length (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>TTFT histogram split by prompt length (svg_diagram)</title>  
 <text x="20" y="18" fill="currentColor" font-weight="bold">TTFT by prompt length (svg_diagram)</text>  
 <rect x="390" y="30" width="14" height="14" fill="`#3b82f6`" />  
 <text x="410" y="42" fill="currentColor">short prompts (under 1,000)</text>  
 <rect x="390" y="52" width="14" height="14" fill="`#f59e0b`" />  
 <text x="410" y="64" fill="currentColor">long prompts (over 5,000)</text>  
 <line x1="50" y1="250" x2="620" y2="250" stroke="currentColor" />  
 <rect x="55" y="52" width="76" height="198" fill="`#3b82f6`" />  
 <rect x="135" y="232" width="76" height="18" fill="`#3b82f6`" />  
 <rect x="295" y="232" width="76" height="18" fill="`#3b82f6`" />  
 <rect x="375" y="160" width="76" height="90" fill="`#f59e0b`" />  
 <rect x="455" y="232" width="76" height="18" fill="`#f59e0b`" />  
 <rect x="535" y="232" width="76" height="18" fill="`#3b82f6`" />  
 <g fill="currentColor" text-anchor="middle">  
 <text x="93" y="46">11</text>  
 <text x="173" y="226">1</text>  
 <text x="273" y="244">0</text>  
 <text x="333" y="226">1</text>  
 <text x="413" y="154">5</text>  
 <text x="493" y="226">1</text>  
 <text x="573" y="226">1</text>  
 <text x="93" y="268">0–0.5</text>  
 <text x="173" y="268">0.5–1</text>  
 <text x="253" y="268">1–1.5</text>  
 <text x="333" y="268">1.5–2</text>  
 <text x="413" y="268">2–2.5</text>  
 <text x="493" y="268">2.5–3</text>  
 <text x="573" y="268">3+</text>  
 <text x="335" y="290">TTFT bucket (seconds); bar height = number of requests</text>  
 <text x="247" y="104">average 1.2 s</text>  
 </g>  
 <line x1="247" y1="112" x2="247" y2="250" stroke="currentColor" stroke-dasharray="5 4" />  
</svg>

The last bar ("3+") is a catch-all, so it covers a wider range than the others.

Every request in the second hump has a long prompt. Now subtract queue wait from TTFT to see where the time went:

| Slow feature | Which requests | Queue wait | Time after work started | Lead |
| --- | --- | --- | --- | --- |
| Second hump | long prompts | 30–300 ms | 2,050–2,300 ms | long prefill interval |
| Far values (r16, r19) | short prompts | 1,400 and 4,300 ms | about 200 ms | waiting in line |

Both look "slow" in a TTFT list, but they are slow for different reasons and would need different fixes.

#### Misconception repair: "Latencies spread evenly around the average"

The picture behind this belief is a symmetrical pile: the average in the middle, most values close to it, and equal numbers on each side. This trace breaks that picture in three ways:

1. **The average can describe nobody.** TTFT averages 1,199 ms, yet no request fell between 1,000 and 1,499 ms.
2. **Most values can sit on one side.** 17 of 20 queue waits were below the average.
3. **One request can move the average a lot.** Without r19, average queue wait drops from 388 ms to $3450/19 \approx 182$ ms, less than half.

**Why this happens with waiting:** a wait cannot go below zero, but it has no matching natural upper limit. A request that arrives behind a lot of unfinished work can wait many times longer than usual.

**Limit of the clue:** a shape tells you where to look, not what the cause is. A long tail can occur even among similar requests that arrive at unlucky moments. Two humps can come from two kinds of requests or two conditions, such as one slow replica. Split the data before you conclude anything.

#### Width changes what you can see

> [!question] Predict  
> You re-run `histogram` on the TTFTs with a width of 5,000 ms. What happens to the two humps?

> [!check]- Answer & Why  
> All 20 values are below 5,000 ms, so they land in one bucket and both humps vanish. The data did not change; the buckets became too wide to separate the groups. Very narrow buckets cause the opposite problem: many counts of 0 or 1, with no clear outline. Try two or three widths before you trust a shape.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says, "Average TTFT is 1.2 s, so a typical user waits about 1.2 s." Using this trace, explain why that is wrong and what you would report instead.

> [!check]- Answer & Why  
> The average is the total waiting divided by the number of requests. It is not guaranteed to match any request's experience. Here, 11 of 20 requests got a first token in under 0.5 s, 5 more took 2 to 2.5 s, and none took 1 to 1.5 s.
>
> Report the bucket counts, split by prompt length, and point out the far values caused by queue wait. **Why:** this shows how many users had each experience and gives a lead on each cause.

> [!question] 2. Transfer to a new metric  
> A different service shows two humps in **end-to-end time (E2E)**, near 2.3 s and 16.3 s. TTFT has one hump near 300 ms. TPOT is about 40 ms for every request. Which field would you split by? Support your answer with a calculation.

> [!check]- Answer & Why  
> Split by **output token count**. Recall that E2E = TTFT + (output tokens − 1) × TPOT. TTFT and TPOT are about the same for everyone, so the output count is the term left to vary.
>
> - 50 output tokens: $300 + 49 \times 40 = 2260$ ms
> - 400 output tokens: $300 + 399 \times 40 = 16260$ ms
>
> **Why this matters:** the slower hump may be perfectly healthy requests that simply produce longer answers. Confirm it by checking the real output counts in each hump.

> [!question] 3. Find what is missing  
> A trace has 100 records, and the gateway's timeout is 10 s. The TTFT histogram counts add to 88. Its tail thins out and stops just below 10 s. A teammate concludes, "No user ever waited more than 10 s, and 88% of the waiting picture is good enough." What do you check?

> [!check]- Answer & Why  
> Examine the **12 records with no first token**. Some may have hit the 10 s timeout. Those users waited at least 10 s, but they have no TTFT value, so the histogram leaves them out. The tail may look short only because the slowest requests were cut off.
>
> Do not assume all 12 timed out. Check status codes and cancellation records: a request rejected at once with 429 or 503 is a different problem from one that waited 10 s. Report the unmeasured counts, by reason, next to the histogram.

---

### Retention Anchors

**Core primitives**

- **Bucket and count:** a range of values, and how many values fall in it.
- **Long tail:** a few values stretching far above where most sit.
- **Two humps:** a sign that two hidden populations may be mixed.

**Causal edges**

- Large queue wait → larger TTFT, because TTFT contains the queue wait.
- A few very large values → the average is pulled upward, away from most requests.
- Different groups in one table → a shape that no single average describes.
- Split by a field and the humps separate → a lead on the cause.

**Boundary conditions**

- Each value goes in exactly one bucket, so state the edge rule.
- Compare bar heights only between buckets of equal width.
- Bucket width can hide or blur a shape.
- Requests with no value must be counted and reported separately.
- A shape is evidence to investigate, not proof of a cause.

**Next:** you will sort the raw values to read off exact positions within them.
