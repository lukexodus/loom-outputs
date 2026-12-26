---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Request Lifecycle] A request arrives at 10.0 s, starts at 14.0 s, emits its first token at 14.5 s and finishes at 16.5 s. Which interval should you attack first?

A: The 4.0 s queue wait.

Extra: A faster model can shorten prefill and decode, but the largest delay here happens before either begins.

---

Q: [Ch01 / Request Lifecycle] Why can the prompt be processed together while output tokens must come out step by step?

A: The whole prompt is already known, but each output token depends on the one before it.

Extra: This is why prefill and decode stress the hardware differently. "Step by step" applies within one reply, and many requests can still share a decode step.

---

Q: [Ch01 / TTFT Boundary] In this chapter's definition, what is the difference between TTFT and prefill time?

A: TTFT starts at arrival, so it includes queue wait. Prefill starts only when prompt processing begins.

Extra: A high TTFT alone does not tell you whether the server was busy or the prompt was expensive. Also check where each timestamp was taken.

---

Q: [Ch01 / TPOT Calculation] A reply has 101 output tokens, with the first at 0.6 s and the last at 2.6 s. What is TPOT?

A: 2.0 s ÷ 100 = 20 ms.

Extra: Divide by N − 1 because 101 tokens have only 100 gaps between them.

---

Q: [Ch01 / Latency Budget] The E2E deadline is 5 s, TTFT is 1.2 s and the reply has 151 tokens. What is the largest acceptable TPOT in whole milliseconds?

A: 25 ms.

Extra: (5 − 1.2) ÷ 150 = 25.33 ms. Round down, because rounding up could miss the deadline.

---

Q: [Ch01 / TPOT Blind Spot] A request has a good average TPOT, but the user saw the reply freeze halfway. How can both be true?

A: Many short gaps dilute one long stall in the average.

Extra: To detect stalls, inspect the individual gaps between tokens or the largest gap.

---

Q: [Ch01 / Trace Parser] Both timestamps come from different machines and their difference is positive. Why is that not enough to trust it?

A: A clock offset can produce a believable but wrong positive duration.

Extra: Subtract timestamps written by one clock, unless you have a known bound on the offset that is small enough for your purpose.

---

Q: [Ch01 / Trace Parser] A request timed out before its first token. What should the parser report for TTFT: zero, nothing at all, or something else?

A: Keep its row, give it a timeout status and set TTFT to `None`.

Extra: Zero would look like an instant reply, and dropping the row would erase a user who waited.

---

Q: [Ch01 / Censored Waits] A client gave up after 30 s with no first token, timed from arrival on one clock. What do you know about its TTFT?

A: A first token would have taken at least 30 s. The exact value is unknown.

Extra: Keep the "at least" label. Treating 30 s as an observed TTFT turns a lower bound into a measurement.

---

Q: [Ch01 / Histograms] A TTFT histogram shows two separate humps. What is the next diagnostic move?

A: Split the requests by a field, such as replica, prompt length or workflow class, and see whether the humps separate.

Extra: Two humps suggest mixed populations. A successful split is a lead on the cause, not proof of it.

---

Q: [Ch01 / Histograms] Why can a bar in a wide bucket look like a peak even when values are not especially concentrated there?

A: A wider bucket covers more of the range, so it can collect more values.

Extra: Compare bar heights directly only for equal-width buckets.

---

Q: [Ch01 / Histograms] Most requests wait briefly, but a few wait extremely long. Why does the mean misdescribe the typical user?

A: The few large values pull the mean upward, away from where most requests sit.

Extra: Use p50 for the typical request and a high percentile for the tail.

---

Q: [Ch01 / Nearest-Rank Percentile] With 30 sorted values, which position is p95 under nearest rank?

A: The 29th.

Extra: k = ⌈95 × 30 / 100⌉ = ⌈28.5⌉ = 29. Always round the rank up.

---

Q: [Ch01 / Small Samples] A report quotes p95 latency from 12 requests. What value is it really showing under nearest rank?

A: The worst of the 12.

Extra: ⌈0.95 × 12⌉ = 12, so always state n next to a high percentile.

---

Q: [Ch01 / Survivor Bias] Timeouts are removed before computing p99 latency. Why can the result mislead?

A: The removed requests belong to the slow tail, so the reported p99 can look better than users experienced.

Extra: Count them under a stated rule, for example as known misses when the timeout exceeds the threshold.

---

Q: [Ch01 / Fleet Percentiles] You have each replica's p99 and request count. Why can't a traffic-weighted average give the fleet p99?

A: A percentile is a position in the combined distribution, and per-replica p99s do not preserve that distribution.

Extra: Pool the raw values, or add counts from histograms with identical bucket edges to find the p99 bucket.

---

Q: [Ch01 / Replica Diagnosis] Fleet p99 is healthy. Why can one replica still be giving users a bad experience?

A: Its slow requests can be too small a share of fleet traffic to move the fleet p99.

Extra: Split by replica to find local failures that totals hide.

---

Q: [Ch01 / Throughput vs Wait] A server writes 100 tokens/s and gets two 500-token requests together. What changes for the second user if it interleaves them instead of serving one at a time?

A: Its first token arrives almost immediately instead of after about 5 s, while total throughput stays the same.

Extra: This ignores prefill and overhead. The trade-off is that the first request now finishes later.

---

Q: [Ch01 / Overload] Requests keep arriving faster than the server can finish their work. Why can throughput look flat while TTFT keeps climbing?

A: The server is already at its output limit, so the extra work piles up in the queue.

Extra: Throughput reports the rate of completed work, not the size of the backlog or how long it has waited.

---

Q: [Ch01 / Gauge vs Counter] A token counter reads 12,000 and then 15,000 sixty seconds later. What is the average token rate?

A: 50 tokens/s.

Extra: Subtract the readings, then divide by elapsed time. A falling counter usually signals a reset, so don't report a negative rate.

---

Q: [Ch01 / GPU Utilization] A dashboard shows 100% GPU utilization. Why doesn't this prove the GPU has no spare capacity?

A: It can mean only that some kernel was always running, not that all compute units or memory were fully used.

Extra: Judge capacity from load tests together with latency and queue behavior.

---

Q: [Ch01 / Waiting vs Running] A request has moved from "waiting" to "running". Can you conclude that the user has seen output?

A: No. It has started, but it may still be in prefill.

Extra: The user sees output only after a first token is produced and delivered.

---

Q: [Ch01 / Sampling Blind Spot] A queue gauge reads zero at two samples 30 s apart, yet users report long waits in between. How is that possible?

A: A queue can fill and drain entirely between samples.

Extra: Check per-request queue waits, which record what each request experienced.

---

Q: [Ch01 / SLO Definition] "Interactive-chat p95 TTFT ≤ 1 s" still cannot be tested unambiguously. Which core part of the SLO is missing?

A: The time window.

Extra: A long window can dilute a short outage. Also state how errors, timeouts and cancellations are counted.

---

Q: [Ch01 / Joint Attainment] TTFT is met by 95% of requests and TPOT by 96%, over the same requests. What range can the share meeting both take?

A: 91% to 95%.

Extra: It is 91% if the misses never overlap and 95% if they overlap as much as possible.

---

Q: [Ch01 / Goodput] In 60 s, a server completes 600 requests, but only 480 meet every target. What is goodput?

A: 8 requests/s.

Extra: Throughput is 10 requests/s. Goodput excludes work that missed any target.

---

Q: [Ch01 / Workflow Classes] Why can an agent run feel slow even when every model call meets its per-call latency target?

A: Sequential calls add their durations.

Extra: Set a target for the whole run as well as for each call. Tool execution time adds to it too.

---

Q: [Ch01 / Workload Capacity] Why is provisioning for twice the daily average request rate not automatically safe?

A: The peak may exceed twice the average.

Extra: Ask for the peak-minute rate, and check length tails too, since request count alone does not measure work.

---

Q: [Ch01 / Arrival Rate vs Concurrency] Arrival rate stays flat, but in-flight requests rise. What can explain it?

A: Requests are staying longer, because they became longer or serving became slower.

Extra: Arrival rate is how fast work comes in. Concurrency is how much is held at once.

---

Q: [Ch01 / Little's Law] A stable service receives 4 requests/s and each stays 6 s on average. How many are in flight on average?

A: 24.

Extra: L = λ × W gives an average, not the peak. Use an event sweep to find the peak.

---

Q: [Ch01 / Event Sweep] One request ends at the exact timestamp another starts. Why process the −1 before the +1?

A: Otherwise the sweep counts a false overlap and can inflate the peak.

Extra: This treats each request as active from its start up to, but not including, its end.

---

Q: [Ch01 / Length Percentiles] Why can't you add p99 input length to p99 output length to get p99 total length?

A: The two p99 values may come from different requests.

Extra: Compute each request's total first, then take the percentile of those totals.
