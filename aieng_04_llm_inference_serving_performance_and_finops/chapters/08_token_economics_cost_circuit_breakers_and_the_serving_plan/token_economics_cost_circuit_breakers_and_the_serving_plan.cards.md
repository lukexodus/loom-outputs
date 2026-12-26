---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Cost per Token] A vendor quotes a cost per million tokens measured at peak throughput. Why might it understate your production cost?
A: Peak load may violate your latency SLO, and you may not have enough traffic to keep even the SLO-compliant capacity full.
Extra: A usable quote states the load, SLO, and which tokens were counted.

---

Q: [Ch08 / Cost per Token] You run 3 replicas, each with 2 GPUs at $2.00 per GPU-hour, and serve 24M tokens in one hour. What is the cost per million tokens?
A: $0.50 (3 × 2 × $2.00 = $12, and $12 ÷ 24M tokens).
Extra: The bill and token count must cover the same GPUs and the same hour.

---

Q: [Ch08 / Cost per Token] Floor cost is $0.30 per million tokens and utilization of safe capacity is 40%. What is the realized cost for the same GPUs and request mix?
A: $0.75 per million tokens ($0.30 ÷ 0.40).
Extra: Idle capacity is still billed, so served tokens carry its cost.

---

Q: [Ch08 / Cost per Token] How does a GPU utilization gauge differ from the share of safe capacity in use?
A: The gauge reports device activity; safe-capacity share compares served load with the maximum load that still meets the SLO.
Extra: A GPU can look busy while having room for more SLO-compliant traffic.

---

Q: [Ch08 / Phase Cost] Why does an output token usually consume more GPU time than an input token?
A: Prefill shares each weight read across many prompt tokens, while decode shares it only across the batch's single new tokens and also reads each request's KV cache.
Extra: This is a usual result, not a law; measure the ratio at your operating point.

---

Q: [Ch08 / Phase Cost] A 4-GPU replica spends 8 s in decode producing 4,000 output tokens. How many GPU-seconds does each output token cost, before idle time is allocated?
A: 0.008 GPU-seconds (4 × 8 ÷ 4,000).
Extra: A smaller batch or longer context tends to raise this value.

---

Q: [Ch08 / Phase Cost] An API charges five times more for output than input. What does this tell you about your self-hosted GPU cost ratio?
A: Nothing reliable; you must measure prefill and decode cost on your own setup.
Extra: A provider's price is a commercial figure, not a measurement of your hardware.

---

Q: [Ch08 / Self-Host Break-Even] You calculate V* = F/p at 10B tokens per month, but the fleet priced into F safely serves only 6B at your traffic shape. Is 10B a valid break-even?
A: No. Resize the fleet for that volume, recompute F, and check the crossing again.
Extra: API cost follows total tokens, while fleet cost rises in steps with peak load.

---

Q: [Ch08 / Self-Host Break-Even] Another replica costs $6,000 per month, but the overflow it would absorb costs $2,500 on the API. Does scaling out improve cost?
A: No. It adds $3,500 per month compared with keeping that overflow on the API.
Extra: This assumes the API meets the quota and quality needs; a new fleet step is not automatically cheaper at higher volume.

---

Q: [Ch08 / Self-Host Break-Even] Your API comparison prices all input at the undiscounted rate, although much of it is cached at a discount. Which choice does this error favor?
A: Self-hosting, because the API bill is overstated.
Extra: Price fresh and cached input separately, using the stated hit rate.

---

Q: [Ch08 / Workflow Attribution] Ten tasks cost $12 in total, including retries and failed tasks, and eight succeed. What is the cost per successful task?
A: $1.50 ($12 ÷ 8).
Extra: Failures stay in the numerator; only successes enter the denominator.

---

Q: [Ch08 / Workflow Attribution] Why de-duplicate cost records on `call_id` rather than `task_id`?
A: One task can contain several billable attempts, and `task_id` de-duplication would erase real calls.
Extra: `call_id` identifies an attempt; `task_id` groups retries, fallbacks, and escalations.

---

Q: [Ch08 / Workflow Attribution] A call returns status 200, but its task is not resolved. How should it count in cost per successful task?
A: Include its cost, but do not count the task as a success.
Extra: HTTP success says the request completed, not that the user's task did.

---

Q: [Ch08 / Workflow Attribution] Why can attributed self-hosted call costs fail to add up to the GPU bill?
A: The bill covers every switched-on GPU-hour, while per-call rates may not allocate all idle or spare time.
Extra: Exact reconciliation requires a stated rule for distributing the unallocated cost.

---

Q: [Ch08 / Reserve-and-Settle] A budget has $3 left, and five replicas concurrently check it before each sends a call costing up to $1. Why can the budget be exceeded even though every check is correct?
A: All five can see the same $3 before any spend is recorded, admitting up to $5 of calls.
Extra: An atomic shared reservation makes each admission reduce what the next one can use.

---

Q: [Ch08 / Reserve-and-Settle] What bound must a reservation place on a call for spent + reserved ≤ limit to remain true after settlement?
A: The hold must be at least as large as the call's final settled cost.
Extra: Admission must also be atomic across every replica sharing the budget.

---

Q: [Ch08 / Reserve-and-Settle] A sent call times out without returning usage. What should happen to its reservation?
A: Keep it held, or charge it conservatively, until the actual cost is reconciled.
Extra: Unknown usage is not zero; the provider may still bill the call.

---

Q: [Ch08 / Budget Scope] Every agent run stays under its own cap, but thousands of runs can exhaust the daily budget. Which additional control is needed?
A: A shared per-window budget.
Extra: A per-run cap bounds one task, not the number of tasks.

---

Q: [Ch08 / Runaway Agents] An agent resends a history that grows by a fixed amount each step. Why does doubling a long run's steps roughly quadruple total input tokens?
A: There are about twice as many calls, and their average history is about twice as long.
Extra: If history is trimmed to a fixed size, cost per step levels off.

---

Q: [Ch08 / Runaway Agents] Prefix caching sharply lowers an agent's cost. Why does it still need step and spend caps?
A: Caching makes repeated tokens cheaper but does not stop the loop.
Extra: A lower cost curve is not a bound.

---

Q: [Ch08 / Loop Detection] An agent makes identical polling calls, but each result shows new progress. Should the fingerprint detector count them as one repeated loop?
A: No. The result belongs in the fingerprint, and it is changing.
Extra: Step and spend caps still bound polling that runs too long.

---

Q: [Ch08 / Capacity Memory] A model has 32 layers, 32 query heads, 8 KV heads, head dimension 128, and a 2-byte cache type. How many KV bytes does one token use?
A: 131,072 bytes, or 128 KiB (2 × 32 × 8 × 128 × 2).
Extra: Use KV heads; using the 32 query heads would overestimate the cache fourfold.

---

Q: [Ch08 / Capacity Memory] A GPU has 80 GB of VRAM, 16 GB of weights, and 8 GB of overhead. Each sequence needs a 1.05 GB KV cache. How many full sequences fit?
A: 53 sequences ((80 − 16 − 8) ÷ 1.05, rounded down).
Extra: This memory limit holds only for the tested lengths and settings.

---

Q: [Ch08 / Capacity Concurrency] Peak arrivals are 12 requests/s and mean time in system is 5 s. How many requests are in flight on average in steady state?
A: 60 requests (L = λW).
Extra: Use mean time for Little's Law, not the p95 latency target.

---

Q: [Ch08 / Capacity Latency] A model reads 16 GB of weights for each decode step on a GPU with 2 TB/s memory bandwidth. What is the single-stream TPOT floor?
A: 8 ms (16 GB ÷ 2,000 GB/s).
Extra: Measured TPOT can be higher; more FLOP/s does not remove this bandwidth floor.

---

Q: [Ch08 / Capacity Latency] TTFT misses its target while average tokens per second looks healthy. What two time components should you separate first?
A: Queue wait and prefill time.
Extra: Average throughput cannot show the TTFT distribution.

---

Q: [Ch08 / Fleet Sizing] Peak load is 23 requests/s, one replica meets the SLO at 5 requests/s, memory requires 4 replicas, and you need 1 spare. How many replicas do you provision?
A: 6 replicas (max(ceil(23 ÷ 5), 4) + 1).
Extra: Take the larger of the rate and memory needs before adding the spare.

---

Q: [Ch08 / Quantization Gate] A quantized model raises average quality but fails one task slice. Does it pass?
A: No. Acceptance is checked for each task slice using paired results.
Extra: Gains elsewhere can hide a broken task in one average score.

---

Q: [Ch08 / Capstone Cache] Why can a lower prefix-cache hit rate increase the required fleet size even when request rate is unchanged?
A: More prompt tokens need prefill, which can lower the SLO-compliant request rate per replica.
Extra: Fleet cost changes when the lower rate crosses a replica step.

---

Q: [Ch08 / Capstone Memory] Request rate is unchanged, but answers become much longer. Why can preemptions begin?
A: Requests stay in the system longer, raising concurrency and filling the KV cache.
Extra: Each active sequence also holds more cached tokens as its output grows.

---

Q: [Ch08 / Capstone Fallback] A backup API passes the quality check and has budget, but its quota cannot carry your failover traffic. Is it a valid fallback for that load?
A: No. It cannot carry the traffic the plan assigns to it.
Extra: A valid fallback needs sufficient quota, quality, and budget together.

---

Q: [Ch08 / Capstone Completion] A serving plan gives a replica count and a list of assumptions. What must it add about failure boundaries before it is complete?
A: Which input, at what value, makes the plan fail.
Extra: Each assumption also needs a named check, and failures need rehearsal.
