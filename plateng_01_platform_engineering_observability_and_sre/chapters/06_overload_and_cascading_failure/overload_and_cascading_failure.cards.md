---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch06]
status: draft
---

# [Inference] This whole deck is generated from your chapter anchors. Scenarios and numbers are illustrative, and nothing was checked against outside sources.


Q: [Ch06 / Timeouts] Service A gives up waiting on service B. Why can B still be under load from that request?
A: A giving up does not necessarily stop B, so B may keep working and holding resources.
Extra: Work stops only if something, such as an enforced deadline or cancellation, makes it stop.

---

Q: [Ch06 / Deadline propagation] A request has a 1,000 ms budget. A has spent 300 ms before calling B. What limit should B receive?
A: At most 700 ms, the time remaining, and B must enforce it.
Extra: Giving B a fresh 1,000 ms would let its work outlive the caller's interest in the result.

---

Q: [Ch06 / Deadline diagnosis] In a trace, a child span runs well past the end of its parent. What should you check first?
A: Whether the deadline was missing or ignored downstream.
Extra: This is a lead to check, because intentionally asynchronous work can also outlast its parent.

---

Q: [Ch06 / Timeouts on writes] A payment write times out. What may you conclude about whether it happened?
A: Nothing yet. The outcome is unknown.
Extra: A timeout says only that no answer arrived in time.

---

Q: [Ch06 / Retry amplification] A gateway makes up to 2 attempts, the service behind it 3, and its database client 4. What is the worst-case number of database calls for one request?
A: 24 (2 × 3 × 4).
Extra: Attempts multiply because each attempt at one layer can use every attempt below it.

---

Q: [Ch06 / Retry decision] An error is retryable, repeating is harmless and an attempt remains, but the deadline has expired. Do you retry?
A: No.
Extra: All four conditions must hold, and a result that arrives too late is wasted work.

---

Q: [Ch06 / Idempotency] Why must the server record an idempotency key atomically with the effect?
A: So there is no gap where the effect happens without the key being recorded, or the reverse.
Extra: A retry landing in such a gap could repeat the action or skip one that never happened.

---

Q: [Ch06 / Backoff vs jitter] 1,000 clients fail together and all use the same exponential backoff. What problem remains?
A: They still retry together. Backoff moves the burst, and jitter is needed to spread it.
Extra: Clients with a shared failure time and identical waits stay synchronized.

---

Q: [Ch06 / Jitter] 1,000 retries are spread uniformly over 10 s. About how many land in each 100 ms slice?
A: About 10.
Extra: The expected burst is N × b / w, so a jitter window that is too narrow leaves a large spike.

---

Q: [Ch06 / Retry budget] First attempts are 200/s, all calls fail, the attempt limit is 3 and the retry budget is 10%. About what total load results?
A: About 220/s, compared with 600/s without the budget.
Extra: The budget limits total extra traffic, while the attempt limit only limits each request.

---

Q: [Ch06 / Load testing] Why can a load tester that waits for each reply before sending the next miss overload?
A: It slows down when the service slows, so the offered load drops.
Extra: Send at scheduled rates and count latency from when each request was due.

---

Q: [Ch06 / Capacity vs K] A service completes at most 98 requests/s but meets its latency target only up to 80/s. Which number do you plan with?
A: 80/s, which is K.
Extra: Latency bends sharply before the hard limit, so maximum capacity is not usable capacity.

---

Q: [Ch06 / Headroom] You have 5 instances, K = 80 requests/s each and a peak offered load of 350/s. Can you lose one?
A: No. (5 − 1) × 80 − 350 = −30 requests/s.
Extra: Each instance looks acceptable at 70/s until its share has to be redistributed.

---

Q: [Ch06 / Load shedding] Why can rejecting some requests increase goodput during overload?
A: Capacity is kept for requests that can still finish in time.
Extra: Rejection has to be early and cheap, or refusing work consumes much of the capacity it should save.

---

Q: [Ch06 / Depth limit vs age limit] The service rate suddenly drops. Why is a queue depth limit alone not enough?
A: The same depth now means a longer wait. An age limit still discards work that has waited too long.
Extra: A depth limit bounds the wait predictably only at a known service rate.

---

Q: [Ch06 / Queue sizing] Capacity is 100 requests/s and the queue-age limit is 0.5 s. About how large should the queue bound be?
A: About 50 requests.
Extra: The age limit plus work time must still be less than the caller's timeout.

---

Q: [Ch06 / Pool saturation] A dependency gets 40 calls/s. Latency goes from 50 ms to a stall that hits a 2 s timeout. How many slots are wanted before and during?
A: About 2 before and 80 during.
Extra: Slots wanted equals rate × hold time, so a pool can fill with no rise in traffic.

---

Q: [Ch06 / Bulkhead vs breaker] What does a bulkhead control that a circuit breaker does not?
A: How much of a resource one dependency can occupy at once.
Extra: A breaker decides whether to send a call at all, based on observed failures.

---

Q: [Ch06 / Half-open] What is the purpose of a circuit breaker's Half-open state?
A: [Inference] To let limited trial calls test whether the dependency can be used again.
Extra: [Inference] Restoring full traffic at once could overload a dependency that is still recovering.

---

Q: [Ch06 / Graceful degradation] Bulkheads contain a stalled dependency, but a page requires its answer and has no fallback. What happens to that page?
A: It still fails.
Extra: Containment protects other features, while a fallback is what keeps this one working.

---

Q: [Ch06 / Probe cascade] 900 requests/s are split across 10 instances, each able to sustain 110/s. Probes remove 3. What happens to the survivors?
A: Each share rises from 90/s to about 129/s, above what it can sustain, so more may fail.
Extra: Removal helps only if the fault is local and the peers can carry the load.

---

Q: [Ch06 / Dependency-checking probe] Why is it risky for every instance's health probe to check the same database?
A: One database fault can make every instance fail its probe and empty the pool.
Extra: Removing instances does not repair a shared dependency.

---

Q: [Ch06 / Memory growth] Traffic stays at 100 requests/s, time in system rises from 0.1 s to 5 s, and each request holds 4 MB. What happens to in-flight memory?
A: It rises from about 40 MB to about 2 GB.
Extra: In-flight count is rate × time, so memory can run out with flat traffic and low CPU.

---

Q: [Ch06 / Metastability] The trigger is gone, but the backlog keeps growing. What should you suspect?
A: A sustaining loop that is holding the system in a bad state.
Extra: The trigger starts the failure, and the loop can keep it going without the trigger.

---

Q: [Ch06 / Retry loop threshold] New requests arrive at 60/s, capacity is 100/s and failing requests get 3 attempts. Can a retry loop sustain itself?
A: Yes. Failing traffic can reach 180/s, which exceeds capacity.
Extra: [Inference] This reads A × k > C as new arrival rate × attempts per request > capacity.

---

Q: [Ch06 / Breaking the loop] With 60 new requests/s and capacity 100/s, is cutting attempts from 3 to 2 enough to break the retry loop?
A: No. Failing traffic can still reach 120/s.
Extra: The change must cross the threshold, and here 1 attempt gives 60/s, subject to any remaining backlog.

---

Q: [Ch06 / Amplification from telemetry] Why can error-biased trace samples give a misleading value of A = attempts / original requests?
A: They over-represent failed requests, which are the ones likely to have more attempts.
Extra: [Inference] A is then likely overstated, so count attempts and originals over the same unbiased window.

---

Q: [Ch06 / Verifying a fix] A load test passes after your retry storm fix. What else must be true before it counts as evidence?
A: The same test must have failed without the fix.
Extra: Users who politely wait may never create the storm, so the test would pass either way.

---

Q: [Ch06 / Cascade diagnosis] The alert fires on service A, which calls B. Does that mean the origin is downstream of A?
A: No. A can be the origin, so let spans and onset times decide.
Extra: [Inference] Clock differences and sampling make very small onset gaps unreliable.

---

Q: [Ch06 / Flow vs stock] You limit new arrivals, but latency stays high because of a large existing queue. What must you do next?
A: Clear the stock, meaning the work already queued.
Extra: Cutting flow stops the pile from being fed but does not by itself remove it at once.

---

Q: [Ch06 / Matching the brake to the loop] Memory is growing because slow requests stay in flight, with no retries. Will a retry budget stop it?
A: [Inference] No. Limit in-flight work or shorten how long requests are held.
Extra: A brake has to act on the loop that is actually running.
