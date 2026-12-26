---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Forward Pass] Why does generating one token in a dense model require reading essentially all of its weights?
A: Every layer does matrix–vector arithmetic using its whole weight matrices.
Extra: The embedding lookup is the small exception. An "easy" word takes the same work as a hard one.

---

Q: [Ch2 / Forward Pass] An 8B model moves from BF16 to an 8-bit format. What happens to bytes read and FLOPs per new token?
A: Bytes halve from about 16 GB to about 8 GB, while FLOPs stay at about 16 GFLOP.
Extra: Precision changes the size of each weight, not the number of operations in the model.

---

Q: [Ch2 / Forward Pass] A 70B dense model is stored at 1 byte per weight. About how many bytes are read per new token?
A: About 70 GB.
Extra: Bytes ≈ N × b, and this traffic recurs for every output token.

---

Q: [Ch2 / Prefill] Why can the whole prompt be processed in one shared pass?
A: All prompt tokens are known up front, so their token rows can use the same weights together.
Extra: Output tokens cannot do this within one request, because later inputs do not exist yet.

---

Q: [Ch2 / Prefill] Why can prefill be compute-bound when the same weights make single-stream decode memory-bound?
A: Prefill spreads one weight read over many prompt tokens, raising FLOPs per byte.
Extra: Intensity is about 2P/b FLOP/byte, so it grows with prompt length P.

---

Q: [Ch2 / Prefill Boundary] A GPU has 500 TFLOP/s and 2,000 GB/s. For a 100-token prompt on a BF16 model, is prefill limited by compute or the weight read?
A: The weight read.
Extra: P* = (peak FLOP/s ÷ bandwidth) × b/2 = 250 tokens, and this prompt is below it.

---

Q: [Ch2 / Prefill Estimate] Estimate prefill time for a 4,000-token prompt on an 8B model using 500 TFLOP/s.
A: About 128 ms (4,000 × 16 GFLOP ÷ 500 TFLOP/s).
Extra: This is an optimistic estimate for size and scaling. Use traces for actual durations.

---

Q: [Ch2 / Decode] A model has 16 GB of weights and the GPU has 1,000 GB/s of bandwidth. What is the best-case single-stream decode rate?
A: About 62.5 tokens/s (16 ms per token).
Extra: This ceiling is bandwidth ÷ weight bytes. It is not a promised speed.

---

Q: [Ch2 / Decode Boundary] For memory-bound single-stream decode, which lowers the per-token floor: doubling TFLOP/s or doubling memory bandwidth?
A: Doubling bandwidth, which halves the floor.
Extra: TFLOP/s does not appear in weight bytes ÷ bandwidth.

---

Q: [Ch2 / Decode Telemetry] A GPU reports 97% utilization during single-stream decode. Why is this not evidence that its arithmetic units are near peak?
A: Utilization shows the GPU was busy, not what fraction of peak FLOP/s it achieved.
Extra: In the chapter's example, a busy GPU achieved only 0.4% of peak.

---

Q: [Ch2 / Hardware] On a 500 TFLOP/s, 2,000 GB/s GPU, an 8B BF16 request has 500 prompt tokens and 500 output tokens. Which phase dominates?
A: Decode, at about 4 s versus about 16 ms for prefill.
Extra: Equal token counts do not mean equal time, so prioritize bandwidth here.

---

Q: [Ch2 / Hardware] On a 500 TFLOP/s, 2,000 GB/s GPU, an 8B BF16 request has 30,000 prompt tokens and 5 output tokens. Which hardware resource should you examine first?
A: Dense TFLOP/s, because prefill takes about 960 ms and decode only tens of milliseconds.
Extra: Use the dense figure, not the "with sparsity" figure, and confirm by computing both phases.

---

Q: [Ch2 / Hardware] What must a candidate GPU pass before you compare its prefill and decode speeds?
A: A capacity check: the model and its serving state must fit in memory.
Extra: A fast card that cannot hold the workload is not a viable option.

---

Q: [Ch2 / Hardware FinOps] Card B delivers 1.5× the tokens/s of card A at 2× the hourly price. Both meet the SLOs at equal utilization. Which is cheaper per token?
A: Card A.
Extra: Card B's cost per token is 2 ÷ 1.5 ≈ 1.33 times card A's.

---

Q: [Ch2 / Batched Decode] Why does a larger decode batch raise throughput in the memory-bound regime?
A: One weight read is shared across more output tokens.
Extra: Bytes per token are W/B + p, so only the weight term W is amortized, not private reads p.

---

Q: [Ch2 / Batched Decode] A batch of 32 requests has a 20 ms decode step. What output rate does one user see?
A: About 50 tokens/s.
Extra: The server produces 1,600 tokens/s in total, but each user gets one token per step.

---

Q: [Ch2 / Batched Decode Boundary] Once decode is compute-bound, what happens as batch size B keeps growing?
A: Throughput stays capped while TPOT grows in proportion to B.
Extra: The cap is F/f (FLOP/s ÷ FLOPs per token). Reaching it requires f/p to exceed the machine's FLOP/byte balance.

---

Q: [Ch2 / Continuous Batching] With continuous batching, why need a new request not wait for the whole current batch to finish?
A: Batch membership is re-decided at every step.
Extra: Admission still depends on available capacity.

---

Q: [Ch2 / Interference] Why can one user's long prompt delay tokens for other users who are already decoding?
A: Its prefill work lengthens the shared step, and everyone in the step waits for all of it.
Extra: The effect appears as a longer inter-token gap for the other streams.

---

Q: [Ch2 / Chunked Prefill] What is the latency trade-off of using a smaller prefill chunk?
A: Other streams get shorter gaps, but the long request gets its first token later.
Extra: The chunk size caps prompt tokens processed per step.

---

Q: [Ch2 / Chunked Prefill Boundary] Why can a very small chunk size stretch a long prefill sharply?
A: Weights are re-read for little prompt work each step, leaving compute idle.
Extra: Sharing steps with decodes can share that weight traffic, so measure at a realistic mix.

---

Q: [Ch2 / Interference and Hardware] You add compute but not memory bandwidth to a mixed prefill–decode service. Which shrinks: the prefill stall or the memory-limited decode gap?
A: The prefill stall.
Extra: The decode gap's floor is still set by the weight read.

---

Q: [Ch2 / Telemetry] Why can a healthy p99 inter-token gap coexist with noticeable stalls?
A: Stalls that make up less than 1% of all gaps can sit entirely above the p99.
Extra: Check maximum or per-request worst gaps. An empty queue does not rule out interference either.

---

Q: [Ch2 / Telemetry] A slow request has TTFT of 3.0 s: 2.6 s queue, 0.3 s prefill, 0.1 s first-token step. What should you investigate first?
A: The queue: capacity, routing, and retries.
Extra: High TTFT alone does not show that prefill is slow.

---

Q: [Ch2 / Telemetry] Prefill dominates tail TTFT, but prefill speed is normal. What is the likely explanation?
A: The tail requests have long prompts.
Extra: If speed were abnormally low, check interference and the chunk setting.

---

Q: [Ch2 / Telemetry] Why can't you add p95 queue, p95 prefill, and p95 first-step time to get p95 TTFT?
A: The slow values for each piece may belong to different requests.
Extra: The pieces add exactly within one request, using timestamps from the same clock.

---

Q: [Ch2 / Telemetry Boundary] Why should requests that never produced a first token be counted separately instead of dropped?
A: Dropping them hides failures and can make latency look healthier than users experienced.
Extra: A missing TTFT is still an outcome of the request.

---

Q: [Ch2 / Latency Budget] TTFT must be at most 1.0 s. Queue is 0.20 s, the first-token step is 0.05 s, and prefill runs at 5,000 tokens/s. What is the prompt cap?
A: 3,750 tokens.
Extra: (1.0 − 0.20 − 0.05) s × 5,000 tokens/s.

---

Q: [Ch2 / Latency Budget] E2E must be at most 10 s, TTFT is 1.0 s, and TPOT is 20 ms. How many tokens fit after the first one?
A: 450 tokens.
Extra: (10 − 1.0) s ÷ 0.020 s/token. The total output is 451, including the first token.

---

Q: [Ch2 / Latency Budget] When sizing an output cap, why use the TTFT of the longest allowed prompt?
A: That prompt leaves the least time for decoding within the E2E limit.
Extra: A shorter TTFT gives a cap that long-prompt requests can exceed.

---

Q: [Ch2 / Latency Budget Contrast] For a pessimistic prediction, which end of the distribution do you use for a duration such as TPOT, and for a rate such as prefill speed?
A: A high percentile for duration and a low percentile for rate.
Extra: Both represent the slow end, measured at realistic load.

---

Q: [Ch2 / Latency Budget Boundary] Why is `max_tokens` not a prediction of output length?
A: It is only a ceiling, and generation may stop earlier.
Extra: Use output-length scenarios, then check how many answers the cap would cut off.
