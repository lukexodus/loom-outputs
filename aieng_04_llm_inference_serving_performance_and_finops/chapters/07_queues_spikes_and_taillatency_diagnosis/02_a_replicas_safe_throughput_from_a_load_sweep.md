## A Replica's Safe Throughput from a Load Sweep

### Advance Organizer

**Goal.** Given one model server replica (one running copy of the model on its hardware) and a workload, find the highest request rate it can take while still meeting every service-level objective (SLO).

**Prerequisite refreshers**

- **SLOs:** an SLO turns a user expectation into a percentile, a threshold and a window, such as "p95 TTFT ≤ 800 ms over the measurement window".
- **Continuous batching:** the server admits and retires requests at each generation step, and long prompt prefills can stall the decoding of other requests.
- **Queues near capacity:** when arrivals are uneven and the server is nearly always busy, there is little idle time to clear bursts, so waiting times climb steeply.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Load sweep** | A series of test runs at increasing, fixed request rates, with everything else held the same |
| **Throughput–latency knee** | The region where a little more throughput starts costing a lot more latency |
| **Maximum SLO-compliant rate per replica** | The highest tested rate at which every SLO is met, with all lower tested rates also passing |

Two more words used below:

- **Offered rate** is how many requests per second you *send*.
- **Goodput** is how many requests per second come back having met the per-request targets.

**When to use this procedure.** Use it when you need a capacity figure for a specific model, configuration, hardware and workload. The figure does not transfer automatically to any other combination.

> [!question] Entry Prediction  
> A benchmark says a replica reaches a peak of 3,760 output tokens per second. Your requests average 400 output tokens, so a teammate concludes: "Capacity is 3,760 ÷ 400 = 9.4 requests per second." Your SLO is p95 TTFT ≤ 800 ms.
>
> What happens to TTFT if you send about 9.4 requests per second continuously?

> [!check]- Answer & Why  
> TTFT becomes far larger than 800 ms and can keep growing. At the peak, the server has no spare time. Requests arrive unevenly, so each burst leaves a queue that there is no idle period to drain. TTFT includes queue wait, so users feel that queue directly.
>
> The arithmetic for 9.4 is correct as a *completion* rate. It says nothing about how long each request waited.

### Conceptual Why + Worked Example

#### Why the curve bends

As you offer more requests per second, more sequences share each decode step. One read of the model weights then produces more tokens, so total tokens per second rises. This is the batched decode effect.

The sharing is not free. Each step carries more arithmetic and more KV-cache reads, and new prefills compete with decoding, so TPOT creeps up. Near capacity, a second effect dominates: requests wait before they even start, and TTFT climbs steeply.

```mermaid
flowchart TD
    A[Offered rate rises] --> B[More sequences per decode step]
    B --> C[Weight reads shared, total tokens per second rises]
    B --> D[Each step takes longer, TPOT creeps up]
    A --> E[Rate approaches what the server can finish]
    E --> F[Little idle time to absorb bursts]
    F --> G[Waiting queue grows]
    G --> H[TTFT climbs steeply]
```

A sweep measures all of these together. A hardware spec sheet cannot. Even for a single request, decode speed is usually limited by how fast weight bytes are read from memory rather than by peak FLOP/s.

#### Step 1: Freeze the test conditions

All numbers in this unit are invented for teaching. They are not benchmarks of real hardware.

| Item | Value for this example |
| --- | --- |
| Replica | One, with a fixed model, precision, engine settings and a limit of 150 running sequences |
| Workload | Production-like length distributions; mean 2,000 prompt and 400 output tokens |
| SLO 1 | p95 TTFT ≤ 800 ms |
| SLO 2 | p95 TPOT ≤ 50 ms |
| SLO 3 | Attainment ≥ 95%: share of all sent requests that have TTFT ≤ 800 ms **and** TPOT ≤ 50 ms |

#### Step 2: Run the sweep correctly

| Choice | Why |
| --- | --- |
| Send requests on a timetable, without waiting for replies (called **open-loop**) | A tester that waits for replies slows down when the server slows down, which hides the queue |
| Use uneven, random gaps between sends | Real traffic is bursty, and bursts create queues |
| Use realistic prompts and repeated prefixes in realistic proportion | Replaying one prompt would produce an unrealistically high cache hit rate |
| At each rate, discard the first minute, then measure requests sent in the next 5 minutes | The first minute is warm-up, while the batch is still filling |
| Drain the queue between rates | Leftover requests would contaminate the next run |

Start coarse: 2, 4, 6, 8, 10 and 12 requests per second.

#### Step 3: Score each request

Here are four gateway log records from a run at 7 requests per second, picked to show each outcome. Times are in seconds from one clock.

```json
{"req":"a","sent":10.000,"first_token":10.420,"last_token":23.986,"output_tokens":400,"status":200}
{"req":"b","sent":11.200,"first_token":12.320,"last_token":26.285,"output_tokens":400,"status":200}
{"req":"c","sent":11.900,"first_token":12.310,"last_token":34.654,"output_tokens":400,"status":200}
{"req":"d","sent":12.400,"status":503}
```

For request `a`:

$$
\text{TTFT} = 10.420 - 10.000 = 0.420\ \text{s}
$$

$$
\text{TPOT} = \frac{23.986 - 10.420}{400 - 1} = 0.034\ \text{s}
$$

| Request | TTFT | TPOT | Result | Reason |
| --- | --- | --- | --- | --- |
| a | 420 ms | 34 ms | Good | Both targets met |
| b | 1,120 ms | 35 ms | Miss | Slow start |
| c | 410 ms | 56 ms | Miss | Slow streaming |
| d | none | none | Miss | Failed |

Request `d` has no latency values, so it drops out of the latency percentiles. It **must still count** against attainment. Otherwise a server that rejects its hardest requests would look faster.

#### Step 4: Build one row per rate

Rates 7 and 7.5 were added after the coarse run (Step 6 explains why). Goodput here is offered rate × attainment.

| Offered req/s | Completed req/s | Output tok/s | p95 TTFT (ms) | p95 TPOT (ms) | Attainment | Goodput req/s | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 2.0 | 800 | 310 | 22 | 99.8% | 2.00 | Pass |
| 4 | 4.0 | 1,600 | 380 | 27 | 99.5% | 3.98 | Pass |
| 6 | 6.0 | 2,400 | 520 | 36 | 98.4% | 5.90 | Pass |
| **7** | **7.0** | **2,800** | **740** | **41** | **96.1%** | **6.73** | **Pass** |
| 7.5 | 7.5 | 3,000 | 980 | 44 | 92.7% | 6.95 | Fail: TTFT, attainment |
| 8 | 8.0 | 3,200 | 1,450 | 47 | 86.0% | 6.88 | Fail: TTFT, attainment |
| 10 | 9.3 | 3,720 | 26,000 | 57 | 0% | 0 | Fail: all |
| 12 | 9.4 | 3,760 | 95,000 | 58 | 0% | 0 | Fail: all |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="p95 TTFT against offered rate (svg_diagram). TTFT rises slowly up to 6 requests per second, crosses the 800 ms SLO between 7 and 7.5, then rises steeply." width="100%">  
<title>p95 TTFT against offered rate (svg_diagram)</title>  
<rect x="475" y="30" width="67.5" height="270" fill="currentColor" opacity="0.08" />  
<line x1="70" y1="300" x2="610" y2="300" stroke="currentColor" />  
<line x1="70" y1="30" x2="70" y2="300" stroke="currentColor" />  
<line x1="70" y1="165" x2="610" y2="165" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="80" y="157" fill="currentColor" font-size="13">TTFT SLO: 800 ms</text>  
<polyline points="137.5,247.7 272.5,235.9 407.5,212.3 475,175.1 508.8,134.6 542.5,55.3" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="542.5" y1="55.3" x2="548" y2="32" stroke="currentColor" stroke-width="2.5" stroke-dasharray="4 3" />  
<circle cx="137.5" cy="247.7" r="5" fill="currentColor" />  
<circle cx="272.5" cy="235.9" r="5" fill="currentColor" />  
<circle cx="407.5" cy="212.3" r="5" fill="currentColor" />  
<circle cx="475" cy="175.1" r="6" fill="currentColor" />  
<circle cx="508.8" cy="134.6" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="542.5" cy="55.3" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="482" y="195" fill="currentColor" font-size="13">7: highest pass</text>  
<text x="535" y="24" text-anchor="end" fill="currentColor" font-size="13">10 req/s: 26,000 ms (off chart)</text>  
<text x="509" y="292" text-anchor="middle" fill="currentColor" font-size="13">knee</text>  
<g fill="currentColor" font-size="12" text-anchor="middle"><text x="137.5" y="318">2</text><text x="272.5" y="318">4</text><text x="407.5" y="318">6</text><text x="475" y="318">7</text><text x="542.5" y="318">8</text><text x="340" y="345">Offered rate (requests per second)</text></g>  
<g fill="currentColor" font-size="12" text-anchor="end"><text x="62" y="236">400</text><text x="62" y="169">800</text><text x="62" y="101">1200</text><text x="62" y="34">1600</text></g>  
<text x="18" y="165" transform="rotate(-90 18 165)" text-anchor="middle" fill="currentColor" font-size="12">p95 TTFT (ms)</text>  
</svg>

*Filled points pass all SLOs. Hollow points fail at least one.*

#### Step 5: Find the knee

Compare how much TTFT you pay for each extra request per second.

| Interval | Added p95 TTFT per extra req/s |
| --- | --- |
| 2 → 4 | 35 ms |
| 4 → 6 | 70 ms |
| 6 → 7 | 220 ms |
| 7 → 8 | 710 ms |
| 8 → 10 | 12,275 ms |

The curve turns sharply around 7 to 8 requests per second. That region is the knee. The knee describes the **shape** of the curve, while your answer depends on where the **SLO thresholds** cut it.

TPOT behaves differently. It levels off near 57 to 58 ms because the replica runs at most 150 sequences at once. Extra requests wait outside that running set, so the overload shows up in TTFT.

| Offered req/s | Running requests (mean) | Waiting at end of run |
| --- | --- | --- |
| 2 | 16 | 0 |
| 4 | 38 | 0 |
| 6 | 69 | 0 |
| 7 | 89 | 1 |
| 8 | 117 | 8 |
| 10 | 150 (limit) | about 250 |
| 12 | 150 (limit) | about 940 |

At 10 and 12 requests per second the queue never stops growing. A longer run would report an even worse TTFT, so those figures are not steady values.

#### Step 6: Refine, then choose

The coarse run passed at 6 and failed at 8. Testing 7 and 7.5 narrows the boundary: 7 passes and 7.5 fails.

**Answer: 7 requests per second per replica**, or 2,800 output tokens per second, at a test resolution of 0.5 requests per second.

That is about 74% of the 3,760 tokens per second peak. Two tempting shortcuts give the wrong answer:

- **Peak throughput** (rate 12) has zero goodput. The server is very busy producing responses that all start too late.
- **Peak goodput** (rate 7.5, 6.95 req/s) still breaks two SLOs. More good responses per second does not mean the promised *share* of users was served well.

#### Why averages would have misled you

Here are the TTFT histograms on either side of the boundary.

| TTFT bucket | Count at 7 req/s | Count at 8 req/s |
| --- | --- | --- |
| ≤ 200 ms | 420 | 300 |
| 200–400 ms | 920 | 780 |
| 400–600 ms | 500 | 610 |
| 600–800 ms | 197 | 422 |
| 800–1,600 ms | 55 | 192 |
| > 1,600 ms | 8 | 96 |
| **Total** | **2,100** | **2,400** |

Going from 7 to 8, average output throughput improves by about 14%. Over the same step, the share of requests waiting more than 800 ms goes from 3% (63 of 2,100) to 12% (288 of 2,400). Tokens per second does not capture what a user waits for before the first token.

#### Sanity check with concurrency and KV memory

Use Little's Law at the chosen rate. The mean end-to-end time here is about 12.7 s:

$$
L = \lambda \times W = 7 \times 12.7 \approx 89\ \text{requests in flight}
$$

This matches the running count. Now check that they fit in KV-cache memory. The hypothetical model has 32 layers, 8 key/value heads, head dimension 128 and 2 bytes per element:

$$
\text{bytes per token} = 2 \times 32 \times 8 \times 128 \times 2 = 131{,}072
$$

With a planning length of 2,400 tokens per sequence:

$$
89 \times 2{,}400 \times 131{,}072 \approx 28.0\ \text{GB}
$$

The 150-sequence limit corresponds to about 47.2 GB of cache. At 7 requests per second, the typical running load fits within it.

### Faded Example

A second service generates longer answers, averaging 800 output tokens. Its SLOs are p95 TTFT ≤ 1,500 ms, p95 TPOT ≤ 40 ms and attainment ≥ 95%.

| Offered req/s | Completed req/s | Output tok/s | p95 TTFT (ms) | p95 TPOT (ms) | Attainment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 1.0 | 800 | 420 | 24 | 99.6% |
| 2.0 | 2.0 | 1,600 | 510 | 31 | 98.9% |
| 2.5 | 2.5 | 2,000 | 640 | 38 | 96.8% |
| 3.0 | 3.0 | 2,400 | 880 | 46 | 81.0% |
| 3.5 | 3.5 | 2,800 | 1,900 | 55 | 38.0% |
| 4.0 | 3.7 | 2,960 | 28,000 | 57 | 0% |

Rates 1.0 and 2.0 pass all three SLOs.

> [!question] Fill the missing steps
>
> 1. Give the verdict for 2.5 and for 3.0, naming any failed SLO.
> 2. Compute goodput at 2.5 and at 3.0.
> 3. State the maximum SLO-compliant rate and its output tokens per second.
> 4. What share of peak output throughput is that?
> 5. Which rate would you test next to narrow the answer?

> [!check]- Answer & Why
>
> 1. **2.5 passes** (640 ≤ 1,500, 38 ≤ 40, 96.8% ≥ 95%). **3.0 fails** TPOT (46 > 40) and attainment (81% < 95%), even though TTFT passes. Every SLO must be checked.
> 2. $2.5 \times 0.968 = 2.42$ and $3.0 \times 0.81 = 2.43$ requests per second.
> 3. **2.5 req/s**, or 2,000 output tokens per second. Goodput is slightly higher at 3.0, but 19% of requests miss there.
> 4. $2{,}000 \div 2{,}960 \approx 68\%$.
> 5. **2.75 req/s**, halfway between the last pass and the first fail.
>
> Here TPOT breaks before TTFT. Watching only TTFT would have accepted 3.0.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Prompt or output lengths shift | The measured rate belongs to a different mix | Sweep again with the new distributions |
| Tester waits for each reply before sending more | The offered rate falls as the server slows | Send on a timetable and record the actual send rate |
| Run is very short | At 10 req/s in the worked example, only about 7 requests pile up in 10 seconds, under 1 s of extra wait | Run long enough to see whether the queue keeps growing |
| Attainment is close to the target | Run-to-run noise can flip the verdict | Repeat runs near the boundary |
| A lower rate fails but a higher one passes | Noise or a test fault | Investigate and rerun before reporting the higher rate |
| Even the lowest rate fails | Queueing from load is probably not the only problem | Check prompt length, `max_tokens`, model and hardware against the SLO |
| Every rate passes | You have not found the limit | Extend the sweep upward |
| SLO thresholds change | The old attainment column no longer applies | Recompute it from the per-request records |
| Model precision, KV precision, chunked prefill, running limit or hardware changes | The curve can move | Sweep again |

Quantization needs one more check. A 4-bit model may shift the knee to a higher rate, but a sweep measures speed only. Quality loss can differ sharply between tasks, so evaluate each task slice on identical inputs before adopting the new rate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Mean output is 300 tokens. SLOs: p95 TTFT ≤ 1,000 ms, p95 TPOT ≤ 45 ms, attainment ≥ 95%.
>
| Offered req/s | Completed req/s | p95 TTFT (ms) | p95 TPOT (ms) | Attainment |
| --- | --- | --- | --- | --- |
| 3 | 3.0 | 450 | 28 | 99.2% |
| 4 | 4.0 | 560 | 33 | 98.1% |
| 5 | 5.0 | 720 | 39 | 97.0% |
| 6 | 6.0 | 940 | 44 | 93.1% |
| 7 | 7.0 | 2,600 | 52 | 61.0% |
| 8 | 7.4 | 31,000 | 53 | 0% |
>
> Find the maximum SLO-compliant rate, its output tokens per second, and the peak output tokens per second. Explain any row that looks like it should pass but does not.

> [!check]- Answer & Why  
> **The maximum is 5 req/s**, which is $5 \times 300 = 1{,}500$ output tokens per second. Peak is $7.4 \times 300 = 2{,}220$.
>
> Rate 6 is the trap. Both p95 values pass, but attainment is 93.1%. The requests that miss TTFT are not necessarily the ones that miss TPOT, so the two sets of misses can add up to more than 5%.
>
> Rate 6 also has higher goodput than rate 5 (about 5.59 against 4.85 req/s), which does not make it compliant.

> [!question] Transfer: a sweep through a gateway  
> A multi-step agent service is swept **through the LLM gateway**. SLOs: p95 TTFT ≤ 1,000 ms, p95 TPOT ≤ 45 ms, attainment ≥ 95%. The gateway has a limit of 360 requests per minute for this route.
>
| Offered req/s | Completed req/s | p95 TTFT (ms) | p95 TPOT (ms) | Attainment | Status 429 |
| --- | --- | --- | --- | --- | --- |
| 4 | 4.0 | 500 | 30 | 99.0% | 0% |
| 6 | 5.9 | 610 | 37 | 97.5% | about 1% |
| 8 | 6.0 | 620 | 37 | 73.5% | 25% |
>
> A teammate says: "p95 latency is fine at 8, so the replica handles 8 req/s." Is that right? What has this sweep actually measured?

> [!check]- Answer & Why  
> **No.** Attainment at 8 is 73.5%. The latency percentiles describe only the requests that were let through.
>
> The limit of 360 per minute is 6 per second. Completions stop rising there and latency stops changing, which shows that the **gateway limit** is holding load away from the replica.
>
> The supported statement is: "Through this path, 6 req/s is the highest passing rate." The replica's own maximum is still unknown. It was shown to handle 6, but it was never given more. Test the replica directly, or raise the limit for the test, and run the sweep again. The tester should also not retry 429 responses unnoticed, because retries would change the offered rate.

### Retention Anchors

**Decision triggers**

- Someone quotes peak tokens per second as capacity: ask for p95 TTFT, p95 TPOT and attainment at that rate.
- A capacity number arrives without its workload, SLOs and configuration: treat it as incomplete.
- Latency stays flat while completions stop rising: look for a limit upstream that is rejecting requests.

**Invariants**

- A rate passes only if **every** SLO passes.
- Failed, cancelled and rejected requests stay in the attainment denominator.
- The answer is the highest passing rate below the first failure.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Planning at peak throughput | Plan from the highest SLO-compliant rate |
| Maximizing goodput | Check the attainment share as well |
| Checking p95 values only | Check joint attainment too |
| Reading average tokens per second as user experience | Read the TTFT distribution |
| Reusing last month's number | Sweep again after workload or configuration changes |
