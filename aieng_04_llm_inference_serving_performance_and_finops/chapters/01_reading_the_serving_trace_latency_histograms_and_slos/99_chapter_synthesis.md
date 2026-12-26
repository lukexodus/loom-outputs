## Chapter 1 Synthesis: Reading the Serving Trace: Latency, Histograms, and SLOs

The chapter follows one chain: **timestamp one request → turn timestamps into metrics → look at many requests → set a target → explain misses using the workload and server signals.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Workload: arrival rate, spikes,<br/>length distributions"]
    C["Concurrency: work held at once"]
    Q["Queue wait"]
    P["Prefill time"]
    D["Decode gaps: TPOT"]
    N["Output token count: N"]
    T["TTFT: arrival to first token"]
    E["E2E = TTFT + (N - 1) x TPOT"]
    R["Trace parser: group by request id,<br/>one clock, keep unknowns"]
    H["Histograms and percentiles"]
    S["SLO: metric, percentile,<br/>threshold, window, class"]
    A["Attainment and goodput"]
    M["Server and GPU metrics:<br/>gauges and counters"]

    W --> C
    W -->|long prompts| P
    W -->|long replies| N
    C -->|beyond capacity| Q
    Q --> T
    P --> T
    T --> E
    D --> E
    N --> E

    R -.measures.-> T
    R -.measures.-> D
    R -.measures.-> E
    T -.summarized by.-> H
    D -.summarized by.-> H
    E -.summarized by.-> H
    S -.judges.-> A
    R -.supplies counts.-> A
    M -.helps explain.-> Q
    M -.helps explain.-> D
```

Solid arrows show what **causes** the wait. Dotted arrows show how you **observe or judge** it.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** TTFT vs **B:** TPOT | The complaint is "nothing is happening" | The complaint is "the reply crawls" | Speeding up decode when requests are stuck in the queue |
| **A:** Queue wait vs **B:** prefill | Time passed before work started | Work started, but no first token yet | Both raise TTFT, but they need different fixes |
| **A:** Average vs **B:** percentile | You need totals, such as token volume | You need to know what users experience | Many fast requests hide a slow tail |
| **A:** Histogram vs **B:** percentile | You want the shape, such as two humps | You want one position to test against a target | A single p95 cannot show that two populations are mixed |
| **A:** Aggregate tokens/sec vs **B:** goodput | You ask how many tokens the system writes | You ask how many requests met every target, per second | High output looks healthy while users miss targets |
| **A:** Gauge vs **B:** counter | You want the level now (waiting, running) | You want a rate (subtract, divide by time) | Reading a lifetime total as current load |
| **A:** Single-metric attainment vs **B:** joint attainment | You diagnose one target | You ask whether the request met all targets | Two good separate scores hide a lower combined score |
| **A:** Average concurrency ($L = \lambda W$) vs **B:** peak (event sweep) | You describe a whole window | You size for the busiest moment | Capacity fits the average and fails at the peak |
| **A:** Adding bucket counts vs **B:** averaging percentiles | Always, for a fleet percentile (same bucket edges) | Never, for a fleet percentile | The result describes no real position in the fleet |
| **A:** GPU utilization vs **B:** capacity headroom | You check whether kernels were running | You need load tests, queue and latency trends | "100%" is read as "the chip is full" |

### Interleaved Practice Set

> [!question] 1. Three requests, one complaint  
> All times are in seconds, from **one server clock**. The window is 0–10 s.
>
| Request | Arrived | Started | First token | Ended | Output tokens |
| --- | --- | --- | --- | --- | --- |
| A | 0.0 | 0.1 | 0.5 | 2.5 (finished) | 101 |
| B | 1.0 | 2.5 | 2.9 | 4.9 (finished) | 101 |
| C | 2.0 | 4.9 | none | 7.0 (timed out) | 0 |
>
> The targets are TTFT ≤ 1 s and TPOT ≤ 30 ms. Timeouts count as misses.
>
> Find B's main delay, C's TTFT entry, TTFT attainment, joint attainment and goodput.

> [!check]- Answer & Why
>
> - **A:** TTFT = 0.5 s. TPOT = (2.5 − 0.5) ÷ 100 = 20 ms. It passes both targets.
> - **B:** TTFT = 1.9 s, made of 1.5 s queue wait and 0.4 s prefill. TPOT = 20 ms. **Queue wait** is the main delay, so faster decoding would not fix the TTFT miss.
> - **C:** TTFT is unknown, **at least 5.0 s**. Its queue wait was 2.9 s, then it spent 2.1 s started with no token. Check its prompt length and what happened after the start.
> - **TTFT attainment:** 1 ÷ 3 = **33.3%**. Dropping C would wrongly report 50%.
> - **Joint attainment:** 1 ÷ 3 = **33.3%**.
> - **Goodput:** 1 good request ÷ 10 s = **0.1 requests/s**.

> [!question] 2. The healthy fleet  
> The SLO is p95 TTFT ≤ 1 s. Both replicas use the same buckets.
>
| TTFT bucket (s) | Replica A | Replica B |
| --- | --- | --- |
| 0 to 0.5 | 165 | 3 |
| above 0.5 to 1 | 14 | 9 |
| above 1 to 2 | 1 | 3 |
| above 2 to 4 | 0 | 5 |
>
> Does the fleet pass? Is every user group fine? A teammate suggests averaging the two replicas' p95 values. What do you say?

> [!check]- Answer & Why
>
> - **Fleet:** the summed counts are 168, 23, 4, 5, for 200 in total. The rank is ⌈0.95 × 200⌉ = 190. Cumulative counts are 168, then 191, so p95 is in the 0.5–1 s bucket. **The fleet passes.** Attainment is 191 ÷ 200 = 95.5%.
> - **Replica A:** 179 ÷ 180 = 99.4% within 1 s.
> - **Replica B:** the rank is ⌈0.95 × 20⌉ = 19, which falls in the 2–4 s bucket. Only 12 ÷ 20 = **60%** are within 1 s.
> - **Averaging p95s** is invalid, with or without weights. Add counts for the fleet, and split by replica to find the problem.
>
> B serves only 10% of the traffic, so A's many fast requests hide it. With just 20 requests, also collect more data before judging the exact size of B's tail.

> [!question] 3. Flat output, rising line  
> A server is scraped every 60 seconds.
>
| Time (s) | Output-token counter | Waiting | Running |
| --- | --- | --- | --- |
| 0 | 12,000 | 0 | 8 |
| 60 | 48,000 | 14 | 8 |
| 120 | 84,000 | 31 | 8 |
| 180 | 6,000 | 3 | 8 |
>
> **(a)** What was the throughput in each interval, and what do the first two minutes suggest?
>
> **(b)** A teammate says "running is always 8, so the peak is known." Separately, three requests are in the system during seconds 0–4, 2–6 and 4–8. Find the average and peak number in the system over 0–8 s.

> [!check]- Answer & Why  
> **(a)**
>
> - 0–60 s and 60–120 s: 36,000 ÷ 60 = **600 tokens/s** each.
> - Throughput is flat while waiting grows from 0 to 31. Work is arriving faster than the server is clearing it, so TTFT is likely climbing. Confirm with request timings.
> - 120–180 s: the counter fell, which suggests a **reset**. Do not report a negative rate. If it restarted at zero, at least 6,000 tokens were written, so the rate was **at least 100 tokens/s**. Check restart logs, including what happened to the waiting requests.
>
> **(b)**
>
> - Average: λ = 3 ÷ 8 per second and W = 4 s, so L = λW = **1.5**.
> - Peak: **2**. At t = 4, process the −1 before the +1.
> - Sampled gauges can miss spikes between scrapes. "Running" also excludes the waiting requests.

> [!question] 4. The five-call agent  
> An agent makes 5 model calls, one after another. The whole run must finish within 12 s. Assume no tool or hand-off time. Each call has TTFT = 0.8 s and returns 121 tokens.
>
> **(a)** With the time split evenly, what is the largest whole-millisecond TPOT?
>
> **(b)** Each call meets its own 2.4 s target 95% of the time, independently. Does the run meet 12 s exactly 95% of the time?

> [!check]- Answer & Why  
> **(a)** Each call gets 12 ÷ 5 = 2.4 s. TPOT ≤ (2.4 − 0.8) ÷ 120 = 13.33 ms, so round down to **13 ms**.
>
> **(b)** You cannot conclude that. The chance that all five calls meet 2.4 s is 0.95⁵ ≈ **77.4%**. This is also not the run's attainment, because a fast call can make up for a slow one. Measure the **end-to-end time of whole runs** and set the SLO on that.

### Novel Transfer Challenge

> [!question] The talking kiosk  
> A transit terminal has a voice kiosk. It starts speaking once it has **16 tokens**. Users should hear speech within **1.5 s** of the server receiving their request. Ignore speech-generation and network time.
>
> At 08:55 you see this:
>
> - Average tokens/sec matches yesterday's.
> - The TTFT histogram has two humps, near 0.4 s and 2.4 s. Yesterday it had only the first.
> - TPOT is about 40 ms for requests in both humps.
> - A transcript-summarizing batch job started on the same server at 08:50.
> - p95 TTFT is 2.6 s and p95 TPOT is 40 ms.
> - A teammate computed "sound started (kiosk clock) − request arrived (server clock)" and got 0.7 s for a slow request.
>
> **(a)** Estimate time to first speech for each hump.  
> **(b)** Can faster decoding alone rescue the slow hump?  
> **(c)** Is p95 time to first speech equal to 2.6 + 15 × 0.040?  
> **(d)** What do you make of the 0.7 s?  
> **(e)** Write an SLO, then say what you would investigate.

> [!check]- Answer & Why  
> **(a)** The 16th token arrives 15 gaps after the first, so the time is TTFT + 15 × TPOT, assuming even gaps.
>
> - Fast hump: 0.4 + 0.6 = **1.0 s**, which passes.
> - Slow hump: 2.4 + 0.6 = **3.0 s**, which misses.
>
> **(b)** No. TTFT alone is already 2.4 s, more than the 1.5 s limit. At 40 ms TPOT, TTFT must be at most 0.9 s.
>
> **(c)** Not necessarily. The two p95 values may come from different requests. Compute TTFT + 15 gaps **for each request**, preferably from the 16th token's actual timestamp, then take the percentile.
>
> **(d)** Reject it. Two different clocks were subtracted, and it also conflicts with a slow request's TTFT of about 2.4 s. A believable positive number can still be wrong.
>
> **(e)** One possible SLO: *for interactive kiosk requests, p95 time from server arrival to the 16th token is ≤ 1.5 s over each 15-minute window. Errors, timeouts and cancellations count as misses.* Decide separately how to handle replies shorter than 16 tokens, for example by timing the last token.
>
> Investigate in this order:
>
> 1. Split the slow requests into **queue wait and prefill**.
> 2. Group them by **workflow class, replica and prompt length**.
> 3. Compare the waiting and running gauges before and after 08:50.
> 4. If the evidence points to the batch job, defer or isolate it and see whether the second hump disappears.
>
> The timing makes the batch job a **lead, not proof**. Unchanged tokens/sec does not clear it, because the mix and order of work can change while total output stays the same.

**Chapter habit:** before trusting any latency number, ask: *which request, which events, which clock, which group, and who is missing?*
