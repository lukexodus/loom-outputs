## Workload Profiles: Length Distributions, Spikes, and Concurrency

### Advance Organizer

**Goal.** Starting from a day of request logs, you will compute:

1. how long prompts and outputs are,
2. how fast requests arrive, minute by minute,
3. how many requests are in flight at the busiest moment.

You will then state which of these numbers a **capacity plan** (the decision about how much serving hardware to run) must use.

**What you already know.**

- **Little's Law:** average requests in flight $L$ = arrival rate $\lambda$ × average time in system $W$.
- **Nearest-rank percentile:** sort $N$ values, then take the value at position $\lceil p/100 \times N \rceil$. The brackets $\lceil\ \rceil$ mean "round up".

**When to use this procedure.** Use it before sizing anything, and again whenever traffic or product behavior changes.

> [!question] Entry Prediction  
> A team's log shows 86,400 requests in one day. Each spends 8 seconds in the system on average. The team computes the average number in flight and doubles it for safety, so their servers can run 16 requests at once. Any extra requests wait.
>
> The busiest minute of the day had 360 arrivals.
>
> **(a)** What happens during that minute?
>
> **(b)** A sample of 20 prompts from this service averages about 3,172 tokens. How many of the 20 would you expect to be near 3,000 tokens?

> [!check]- Answer & Why  
> **(a)** The daily average is $86{,}400 / 86{,}400\text{ s} = 1$ request/s, so $L = 1 \times 8 = 8$, doubled to 16.
>
> In the busy minute, the arrival rate is $360/60 = 6$ requests/s. With 16 running and each taking about 8 s, the servers finish at most $16/8 = 2$ requests/s. The waiting line grows by 4 every second, reaching about 240 after one minute. **Doubling an average does not cover a 6× spike.**
>
> **(b)** In the sample used below, **none** are. The prompts are either under 1,000 or over 6,000 tokens. An average can land where no real request exists.

---

### Conceptual Why + Worked Example

A **workload** is the stream of requests your service receives. One number cannot describe it, because it varies in three separate ways.

```mermaid
flowchart TD
    L["Gateway log: one record per request"] --> A["Token counts"]
    L --> B["Arrival timestamps"]
    L --> C["Arrival and end timestamps"]
    A --> A2["Length distributions: how big is each request?"]
    B --> B2["Arrival rate over time: how fast does work arrive?"]
    C --> C2["Concurrency over time: how much is held at once?"]
    A2 --> P["Capacity plan: uses tails and peaks"]
    B2 --> P
    C2 --> P
```

#### Step 0: Read the raw records

The **gateway** is the front door that every request passes through, and it writes one log line per request. Here are three lines. Times are seconds since midnight, all from the same clock.

```json
{"id":"r01","class":"chat","arrive_s":36000.4,"first_token_s":36000.9,"end_s":36004.08,"prompt_tokens":420,"output_tokens":160,"status":200}
{"id":"r02","class":"agent","arrive_s":36001.2,"first_token_s":36002.6,"end_s":36026.58,"prompt_tokens":12000,"output_tokens":1200,"status":200}
{"id":"r03","class":"chat","arrive_s":36001.9,"end_s":36001.9,"prompt_tokens":380,"status":429}
```

The third request was refused (status 429). It still counts as demand, because someone asked.

#### Step 1: Build the two length distributions

A **length distribution** is the full spread of token counts across requests: how many are short, how many are long, and how long the longest ones are. Keep **prompt length** and **output length** separate.

*Why separate?* The prompt arrives with the request. The output is produced by the one-token-at-a-time loop, one pass per token, so output length largely controls how long a request stays.

Here is a 20-request sample, small enough to check by hand. Each column is **sorted on its own**, so one row is not one request.

| Rank | Prompt | Output | Rank | Prompt | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | 180 | 40 | 11 | 680 | 180 |
| 2 | 220 | 55 | 12 | 750 | 210 |
| 3 | 260 | 60 | 13 | 820 | 240 |
| 4 | 300 | 70 | 14 | 900 | 280 |
| 5 | 340 | 80 | 15 | 6,200 | 320 |
| 6 | 380 | 90 | 16 | 7,000 | 400 |
| 7 | 420 | 100 | 17 | 7,800 | 500 |
| 8 | 460 | 120 | 18 | 8,600 | 700 |
| 9 | 520 | 140 | 19 | 12,000 | 1,200 |
| 10 | 600 | 160 | 20 | 15,000 | 2,000 |

With $N = 20$: p50 is rank 10, p95 is rank 19, and p99 is rank $\lceil 19.8 \rceil = 20$.

|  | Mean | p50 | p95 | p99 |
| --- | --- | --- | --- | --- |
| Prompt tokens | 3,172 | 600 | 12,000 | 15,000 |
| Output tokens | 347 | 160 | 1,200 | 2,000 |

Now count the prompts into histogram buckets, as you did for latency:

| Prompt tokens | Requests |
| --- | --- |
| 0–999 | ██████████████ 14 |
| 1,000–4,999 | 0 |
| 5,000–9,999 | ████ 4 |
| 10,000 and up | ██ 2 |

There are **two humps**, which means two hidden populations (here, chat users and multi-step agents). The mean of 3,172 falls in the empty bucket.

The 6 long requests are only 30% of the sample, but they carry $56{,}600 / 63{,}430 \approx 89\%$ of all prompt tokens.

Output length matters for time as well. Suppose TTFT is 0.5 s and TPOT is 0.02 s:

$$
E2E_{p50\ output} = 0.5 + 159 \times 0.02 = 3.68\text{ s}
$$

$$
E2E_{p95\ output} = 0.5 + 1199 \times 0.02 = 24.48\text{ s}
$$

**One "typical length" cannot describe this workload.**

#### Step 2: Compute arrival rate over time

**Arrival rate over time** means the arrival rate calculated separately for each time slice, here each minute.

*Why?* Servers must handle requests when they arrive. Idle capacity at 3 a.m. cannot be saved for 10 a.m.

The method is to take the minute number $\lfloor \text{arrive\_s} / 60 \rfloor$ (where $\lfloor\ \rfloor$ means "round down"), count the records in each minute, and divide each count by 60.

| Time slice | Requests | Rate (requests/s) |
| --- | --- | --- |
| 03:00 minute | 6 | 0.1 |
| 09:00 minute | 90 | 1.5 |
| **10:00 minute (peak)** | **360** | **6.0** |
| 14:00 minute | 150 | 2.5 |
| Whole day (1,440 minutes) | 86,400 | 1.0 average |

The **peak-to-average ratio** is $6.0 / 1.0 = 6$.

Suppose the 10:00 rate lasts 10 minutes and the servers finish at most 2 requests/s. The backlog after 600 s is:

$$
(6 - 2) \times 600 = 2{,}400 \text{ requests}
$$

The last one in line waits about $2{,}400 / 2 = 1{,}200$ s, which is **20 minutes**. The daily average gave no warning of this.

#### Step 3: Compute concurrency over time

**Concurrency over time** is the number of requests in flight at each moment. "In flight" includes both running and waiting requests.

To compute it:

1. Turn each request into two events: $+1$ at arrival and $-1$ at end.
2. Sort the events by time. **At a tie, apply $-1$ first**, so a finishing request is not counted alongside its replacement.
3. Keep a running total. Its largest value is the peak.

Take eight requests, written as (arrive, end) in seconds: A (0, 4), B (1, 3), C (2, 14), D (5, 8), E (6, 16), F (7, 9), G (10, 12), H (11, 13).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" width="100%" role="img" aria-label="Eight request intervals on a timeline, with the running count of requests in flight below, peaking at 4">  
<title>Requests in flight over time (svg_diagram)</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="60" y="20" font-size="14" font-weight="bold">Request intervals and in-flight count (svg_diagram)</text>  
<text x="40" y="51">A</text><text x="40" y="73">B</text><text x="40" y="95">C</text><text x="40" y="117">D</text><text x="40" y="139">E</text><text x="40" y="161">F</text><text x="40" y="183">G</text><text x="40" y="205">H</text>  
<g fill="`#4a90d9`">  
<rect x="60" y="40" width="144" height="14" /><rect x="96" y="62" width="72" height="14" /><rect x="132" y="84" width="432" height="14" /><rect x="240" y="106" width="108" height="14" /><rect x="276" y="128" width="360" height="14" /><rect x="312" y="150" width="72" height="14" /><rect x="420" y="172" width="72" height="14" /><rect x="456" y="194" width="72" height="14" />  
</g>  
<text x="60" y="232" font-weight="bold">Requests in flight</text>  
<line x1="60" y1="340" x2="640" y2="340" stroke="currentColor" />  
<text x="44" y="344">0</text><text x="44" y="322">1</text><text x="44" y="300">2</text><text x="44" y="278">3</text><text x="44" y="256">4</text>  
<path d="M60,340 V318 H96 V296 H132 V274 H168 V296 H204 V318 H240 V296 H276 V274 H312 V252 H348 V274 H384 V296 H420 V274 H456 V252 H492 V274 H528 V296 H564 V318 H636 V340" fill="none" stroke="`#e07b39`" stroke-width="3" />  
<line x1="60" y1="289" x2="640" y2="289" stroke="currentColor" stroke-dasharray="5 4" opacity="0.6" />  
<text x="636" y="283" text-anchor="end">average 2.31</text>  
<text x="330" y="244" text-anchor="middle">peak 4</text><text x="474" y="244" text-anchor="middle">peak 4</text>  
<g text-anchor="middle">  
<text x="60" y="358">0</text><text x="132" y="358">2</text><text x="204" y="358">4</text><text x="276" y="358">6</text><text x="348" y="358">8</text><text x="420" y="358">10</text><text x="492" y="358">12</text><text x="564" y="358">14</text><text x="636" y="358">16</text>  
<text x="348" y="378">time (seconds)</text>  
</g>  
</g>  
</svg>

The peak is **4**. Little's Law checks the **average**. The eight durations total 37 s, so over the 16 s window:

$$
L = \lambda \times W = \frac{8}{16} \times \frac{37}{8} = 2.31
$$

The law is correct, but it answers "how many on average?", not "how many at the worst moment?".

For the 10:00 minute of the full day, with mean time in system still 8 s, the estimate is $L \approx 6 \times 8 = 48$, compared with 8 from the daily average. Individual instants can run higher than 48.

#### Step 4: Choose the numbers for the plan

| Question | Tempting number | Plan with | Why |
| --- | --- | --- | --- |
| Can the largest requests fit and meet targets? | Mean length | p95 or p99 length, per workflow class | Long requests are the ones that strain limits |
| Can we keep up with arrivals? | Daily average rate | Peak-minute rate | Backlog forms during peaks |
| How many must we hold at once? | Daily average in flight | Measured peak in flight | Every one of them needs room at that moment |
| How many tokens will we pay for? | p95 length | **Mean** length × request count | Totals come from means |

So averages still have a job. If the sample is representative, the day uses about $86{,}400 \times 3{,}172 \approx 274$ million prompt tokens. That is useful for a cost budget and useless for surviving 10:00.

#### The same procedure in code

This version assumes every record completed successfully.

```python
import json
from math import ceil

def nearest_rank(values, p):              # p is a number such as 95
    ordered = sorted(values)
    return ordered[ceil(p * len(ordered) / 100) - 1]

prompts, outputs, per_minute, events = [], [], {}, []
for line in open("gateway.jsonl"):
    r = json.loads(line)
    prompts.append(r["prompt_tokens"])
    outputs.append(r["output_tokens"])
    minute = int(r["arrive_s"] // 60)
    per_minute[minute] = per_minute.get(minute, 0) + 1
    events.append((r["arrive_s"], +1))
    events.append((r["end_s"], -1))

in_flight = peak = 0
for time, change in sorted(events):       # at a tie, -1 sorts before +1
    in_flight += change
    peak = max(peak, in_flight)

print(nearest_rank(prompts, 95), nearest_rank(outputs, 95))
print(max(per_minute.values()), peak)
```

---

### Faded Example

A code assistant logs ten requests over two minutes. All succeed.

| id | arrive (s) | end (s) | output tokens |
| --- | --- | --- | --- |
| q1 | 5 | 11 | 90 |
| q2 | 42 | 58 | 600 |
| q3 | 61 | 66 | 70 |
| q4 | 63 | 75 | 400 |
| q5 | 64 | 69 | 80 |
| q6 | 66 | 70 | 50 |
| q7 | 68 | 92 | 1,100 |
| q8 | 71 | 77 | 120 |
| q9 | 95 | 99 | 60 |
| q10 | 110 | 118 | 200 |

> [!question] Fill the missing steps  
> **Step 1 (done for you).** Sorted outputs: 50, 60, 70, 80, 90, 120, 200, 400, 600, 1100.
>
> **Step 2.** p50 = rank ___ = ___. p90 = rank ___ = ___.
>
> **Step 3.** Arrivals in minute 0 = ___. In minute 1 = ___. Peak rate = ___ per second.
>
> **Step 4.** The sweep starts at second 61: (61, +1) → 1, (63, +1) → 2, (64, +1) → 3. Continue through second 77. The peak is ___.
>
> **Step 5.** The minute-1 durations total 68 s. Average in flight during minute 1 = ___.

> [!check]- Answer & Why  
> **Step 2.** p50 is rank 5 = **90**. p90 is rank 9 = **600**. The mean is 277, about 3× the median, because a few long outputs pull it upward.
>
> **Step 3.** Minute 0 has **2** and minute 1 has **8**. The peak rate is $8/60 \approx$ **0.13/s**. The two-minute average of 5 per minute would understate it.
>
> **Step 4.** (66, −1) → 2, (66, +1) → 3, (68, +1) → 4, (69, −1) → 3, (70, −1) → 2, (71, +1) → 3, (75, −1) → 2, (77, −1) → 1. The peak is **4**. At second 66, q3 leaves before q6 enters. Reversing that order invents a momentary extra request.
>
> **Step 5.** $\lambda = 8/60$ and $W = 68/8 = 8.5$ s, so $L \approx$ **1.13**. The peak of 4 is about 3.5× this average.

---

### Boundary Conditions & Failure Modes

**The window size changes the "peak".** Take an hour with 10 minutes at 6 requests/s and 50 minutes at 1 request/s. Its hourly rate is $(10 \times 6 + 50 \times 1)/60 \approx 1.83$/s, which hides the spike. Very short slices, such as one second, jump around randomly. One minute is a reasonable start when requests last seconds. Always report the directly counted in-flight peak beside it.

**Little's Law needs a roughly steady window.** If the backlog is growing, or a burst is shorter than a typical request, count events directly. Also use the **mean** $W$ in the law. Plugging in p95 time does not give "p95 concurrency".

**Logs can mislead.**

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Rejected (429 or 503) | No output length or real time in system | Count as arrivals, leave out of in-flight, report separately |
| Cancelled or timed out | Dropping them hides real load | Count in flight until the server actually stops working on them |
| Still running when the log was exported | The end time is missing | Count them as in flight up to the export time |
| Client retries | One user need appears as several arrivals | Track a request ID so retries can be identified |
| Bucketing by log-write time | Spikes shift later and smear out | Bucket by arrival time |
| Requests that began before your window | The count starts falsely low | Include earlier records that overlap the window |

**Percentiles and peaks do not add.**

- p95 prompt plus p95 output is not the p95 of total tokens, since the two may come from different requests.
- Two replicas' peaks may occur at different moments. Add their counts at the **same** timestamp, then take the maximum.

**Concurrency depends on your servers too.** Arrivals and lengths mostly describe demand. Time in system also depends on how fast you serve, so slower servers show more requests in flight for the same demand.

**One day is one sample.** Check several days, including known busy ones.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A document-summary service logs these successful requests.
>
| id | arrive (s) | end (s) | prompt | output |
| --- | --- | --- | --- | --- |
| s1 | 0 | 10 | 800 | 100 |
| s2 | 2 | 5 | 500 | 40 |
| s3 | 4 | 30 | 9,000 | 900 |
| s4 | 5 | 9 | 600 | 60 |
| s5 | 8 | 20 | 7,500 | 300 |
| s6 | 9 | 12 | 400 | 30 |
| s7 | 30 | 34 | 700 | 70 |
| s8 | 65 | 70 | 900 | 80 |
>
> Find (1) p50 and p90 of prompt and output length, (2) the peak-minute arrival count, (3) the peak requests in flight, and (4) which numbers a capacity plan should use, and why.

> [!check]- Answer & Why  
> **(1)** Sorted prompts: 400, 500, 600, 700, 800, 900, 7500, 9000. Sorted outputs: 30, 40, 60, 70, 80, 100, 300, 900. p50 is rank 4: **700** prompt and **70** output. p90 is rank $\lceil 7.2 \rceil = 8$: **9,000** and **900**.
>
> **(2)** Minute 0 holds s1–s7, so the peak is **7 per minute**. The two-minute average is only 4.
>
> **(3)** The running count is: second 0 → 1, 2 → 2, 4 → 3, 5 → 2 then 3, 8 → 4, 9 → 3 then 4, 10 → 3, 12 → 2, 20 → 1, 30 → 0 then 1, 34 → 0, 65 → 1, 70 → 0. The peak is **4**. If you got 5, you added s6 before removing s4 at second 9.
>
> **(4)** Use the tail lengths (9,000 and 900), the peak rate (7 per minute) and the peak in flight (4). Capacity has to cover the large and simultaneous cases. The mean prompt length of 2,550 matches no request. With only 8 records, p90 is simply the maximum, so a real plan needs far more data.

> [!question] Transfer: same traffic, more pile-up  
> Both Monday and Tuesday have a peak of 300 arrivals per minute. Output length distributions are unchanged.
>
| Peak minute | Monday | Tuesday |
| --- | --- | --- |
| Mean time in system | 6 s | 15 s |
| Typical TPOT | 0.02 s | 0.05 s |
>
> Estimate requests in flight for both days. Did demand grow? Where would you look?

> [!check]- Answer & Why  
> $\lambda = 300/60 = 5$/s. Monday: $L = 5 \times 6 = 30$. Tuesday: $L = 5 \times 15 = 75$.
>
> Demand did **not** grow in arrivals or output length. Each request stayed longer, and TPOT rising 2.5× accounts for most of it. Look on the serving side: changes to hardware, configuration or replica count, and how many requests each replica was running. Also compare prompt lengths, which the question does not report and which could affect TTFT.
>
> A rising in-flight count alone cannot tell you whether users sent more work or the servers got slower.

---

### Retention Anchors

**Decision triggers**

- Someone quotes a daily average rate: ask for the peak minute.
- Someone quotes a "typical length": ask for p50, p95, p99 and the histogram.
- In-flight count rises: check arrivals, lengths and serving speed separately.

**Invariants**

- Tails and peaks size capacity. Means size token totals.
- $L = \lambda \times W$ gives an average over a window. The event sweep gives the peak.
- Arrival rate is how fast work comes in. Concurrency is how much is held at once.

**Error traps**

- Treating twice the average as automatic safety.
- Processing $+1$ before $-1$ at the same timestamp.
- Adding percentiles or peaks that happened in different requests or at different moments.
- Forgetting rejected, cancelled and unfinished requests.

**Connection forward.** You can now describe *what* arrives. Next, you will examine what the model does for each token, and why handling the prompt and producing the output stress hardware differently.
