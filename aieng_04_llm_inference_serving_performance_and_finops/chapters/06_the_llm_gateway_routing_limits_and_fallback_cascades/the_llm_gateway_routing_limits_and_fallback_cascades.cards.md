---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Gateway] Why does an LLM gateway need to read the response stream rather than only forward bytes?
A: To timestamp the first content token, which separates TTFT from TPOT.
Extra: Two requests can have the same average tokens/s while TTFT is 3,100 ms in one and 300 ms in the other.

---

Q: [Ch06 / Gateway Usage Log] A backend returns no usage data for a request. How should that request count toward spend?
A: As unknown, so the reported total is only a lower bound.
Extra: Recording zero would turn missing evidence into false savings.

---

Q: [Ch06 / Gateway Attribution] An agent workflow makes many model calls. What lets you calculate the cost of one whole workflow run?
A: A shared `workflow_id` on every call.
Extra: The caller's key identifies tenant and app, but not which calls belong to the same run.

---

Q: [Ch06 / Rate Limits] Why is a requests-per-minute limit alone weak when request sizes vary widely?
A: Each request counts once, however many model tokens it consumes, so also limit tokens.
Extra: In "token bucket", a token is a unit of allowance, which may stand for a request, a model token or money.

---

Q: [Ch06 / Rate Limits] A bucket refills at 60 requests per minute and has capacity 10. Starting full, what is the most it can admit over 30 seconds?
A: 40 requests (10 + 1/s × 30 s).
Extra: "60 RPM" sets the refill rate. Capacity sets the burst.

---

Q: [Ch06 / Rate Limits] The request bucket needs 1.2 s to have enough, and the model-token bucket needs 3.5 s. What whole-second `Retry-After` should be returned?
A: 4 s: take the longer wait and round up.
Extra: Admission needs every bucket, and other callers may still use the refill first, so this is no guaranteed slot.

---

Q: [Ch06 / Rate Limits] Four gateway replicas each keep their own copy of a tenant's bucket. What happens to the intended tenant-wide bound?
A: In the worst case the tenant can get up to four times the intended amount.
Extra: The bound of capacity + rate × T holds for one shared bucket.

---

Q: [Ch06 / Rate Limits] Why can a tenant stay within its request start rate and still exhaust KV memory?
A: A start-rate limit does not cap how many requests are in flight at once.
Extra: Long-running requests accumulate while new ones keep being admitted.

---

Q: [Ch06 / Timeouts] A response starts quickly and then freezes halfway. Which timeout is meant to catch it?
A: The inter-token idle timeout.
Extra: Set it from largest-gap percentiles. TPOT is an average and can hide a long stall.

---

Q: [Ch06 / Timeouts] For an overall deadline, TTFT is budgeted at 2 s, TPOT at 40 ms and `max_tokens` is 501. What is the deadline before margin?
A: 22 s (2 s + 500 × 0.04 s).
Extra: The first token is covered by TTFT, so only `max_tokens` − 1 intervals are added.

---

Q: [Ch06 / Cancellation] A client timeout fires. Why is that not evidence that serving cost stopped?
A: It shows only that the client stopped waiting. The server may still be decoding.
Extra: A missed cancel holds KV cache from live requests, so confirm with server telemetry.

---

Q: [Ch06 / Retries] Before retrying a failed call, which two conditions must both hold?
A: A later identical send can succeed, and someone is still waiting for the result.
Extra: Retrying a malformed request or an abandoned one adds load with no benefit.

---

Q: [Ch06 / Retries] The SDK and the gateway are each set to 2 retries. In an outage, how many backend attempts can one user call cause?
A: 9 (3 × 3).
Extra: Attempts per layer are retries + 1, and layers multiply, so prefer one retry owner.

---

Q: [Ch06 / Retries] What does jitter solve that exponential backoff alone does not?
A: It spreads out clients that would otherwise retry at the same moments.
Extra: Backoff sets when, jitter sets how bunched, and a retry budget sets how many.

---

Q: [Ch06 / Retries] Arrivals stay at 20 requests/s, but retries raise average time in system from 2 s to 6 s. What happens to requests in flight?
A: The average rises from 40 to 120.
Extra: Little's law, L = λW, applies to stable long-run averages.

---

Q: [Ch06 / Load Balancing] Why can two replicas with equal request counts be unequally loaded?
A: Their requests can carry very different amounts of remaining work.
Extra: Counting works well mainly when request sizes are similar.

---

Q: [Ch06 / Load Balancing] Replica A has 2,000 pending prefill tokens and no cached prefix. Replica B has 9,000 pending and the prefix. The request needs 6,000 uncached tokens on A or 500 on B. Which has the shorter predicted prefill wait at equal prefill rates?
A: A: 8,000 tokens to get through, against 9,500 on B.
Extra: A cache hit helps only if the work it saves outweighs the extra queue.

---

Q: [Ch06 / Load Balancing] Preemptions rise on one replica although pending prefill tokens look balanced. What should you inspect?
A: KV bytes held on each replica.
Extra: A prefill-work ledger does not also balance KV memory.

---

Q: [Ch06 / Load Balancing] An outstanding-work ledger releases its charge only on successful completion. What goes wrong?
A: Errors and cancellations leave phantom work, so the replica looks busier than it is.
Extra: Charge at dispatch and release on every terminal path.

---

Q: [Ch06 / Model Routing] How does escalation differ from routing by rule?
A: A rule picks the tier before generation. Escalation moves to a larger tier after a check fails.
Extra: Without a reliable check there is no sound escalation signal, so choose the tier from evaluation results.

---

Q: [Ch06 / Cascade Cost] Small model costs 1, check costs 0.2, large model costs 10, and 30% of requests escalate. What is the blended cost per request?
A: 4.2 (1 + 0.2 + 0.3 × 10).
Extra: Break-even is an escalation rate of 88%, which says nothing about quality or latency.

---

Q: [Ch06 / Cascade Latency] Why can checking the small model's complete output hurt TTFT even when the check passes?
A: Tokens are held back until generation and the check have finished.
Extra: A failed check adds a second generation in sequence.

---

Q: [Ch06 / Model Routing] A known request property strongly predicts that the small model will fail the check. What should the router do?
A: Send those requests directly to the larger tier.
Extra: This avoids paying for and waiting on an attempt that is likely to be rejected.

---

Q: [Ch06 / Fallback] A backup model has the same name as the primary. Why might it still be ineligible for a request?
A: Its context limit, features or precision may differ.
Extra: Each link must pass fit, feature and per-task quality checks.

---

Q: [Ch06 / Fallback] A stream fails after half the answer has reached the caller. How may the gateway respond?
A: Mark the answer incomplete or restart it visibly.
Extra: What the caller has received decides whether a silent fallback is still safe.

---

Q: [Ch06 / Fallback] No model link is eligible and no valid saved reply exists. Why return an error instead of a plausible default?
A: A fake answer hides the failure and is harder to detect.
Extra: Graceful degradation must still be honest about what was not done.

---

Q: [Ch06 / Fallback Metrics] The primary fails after 4 s and the backup produces its first token 1 s after that. What TTFT should be reported for the user?
A: About 5 s, measured from the user's arrival.
Extra: Timing only the successful link hides the delay caused by earlier attempts.

---

Q: [Ch06 / Circuit Breaker] Why are bounded retries not enough when a backend keeps failing?
A: Every new request still pays for trying the broken backend.
Extra: An open breaker sends requests to the fallback chain at once.

---

Q: [Ch06 / Circuit Breaker] A breaker needs at least 20 results and a 50% failure rate to trip. The first 3 calls all fail. What is its state?
A: Closed, because there are not yet enough results.
Extra: The minimum sample stops a few failures from removing a backend.

---

Q: [Ch06 / Circuit Breaker] Why should a burst of user cancellations or 400 errors not open the breaker?
A: They do not by themselves show that the backend is unhealthy.
Extra: Count only failures that carry evidence about backend health.

---

Q: [Ch06 / Circuit Breaker] A backend recovers one second after its breaker opens. Why does normal traffic not return immediately?
A: The breaker must wait out the cooldown and then pass half-open probes.
Extra: Open never goes straight to closed.
