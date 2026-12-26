---
deck: Learning::aieng_04_llm_inference_serving_performance_and_finops
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Queues Below Capacity] Why can a queue form when average arrival rate is below capacity?
A: Arrivals and request sizes are uneven, so work comes in clumps faster than the server can clear it at that moment.
Extra: Idle time cannot be saved up to absorb a later burst.

---

Q: [Ch07 / Queue Rule] Service takes 3 s and requests arrive at t = 0, 1 and 2 s on one server. How long does the third wait?
A: 4 s. It arrives at t = 2 and starts at t = 6.
Extra: Each start is `max(arrival, server_free_at)`, so delay carries forward to later arrivals.

---

Q: [Ch07 / Utilization] In the simple queue model, $S = 2$ s and $\rho = 0.8$. What is the mean queue wait?
A: $W = 2 \times 0.8/0.2 = 8$ s.
Extra: This is waiting time only, under the model's assumptions, and excludes the 2 s of service.

---

Q: [Ch07 / Near Saturation] Why can a 5% traffic rise at 90% utilization nearly double the mean wait?
A: $\rho$ moves from 0.90 to 0.945, so $\rho/(1-\rho)$ jumps from 9 to about 17.
Extra: Wait depends sharply on the remaining spare capacity, $1-\rho$, which fell by almost half.

---

Q: [Ch07 / Utilization Trade-off] A chat service and an overnight batch job use the same hardware. Why might only the batch job be run much fuller?
A: Higher utilization buys throughput with waiting time, which the batch job can tolerate better than a person watching the screen.
Extra: The safe utilization level comes from the workflow's latency target, not from the hardware alone.

---

Q: [Ch07 / Load Sweep] A sweep passes at 4 and 6 req/s, fails at 8, then passes at 10. What rate do you report as safe?
A: 6 req/s, the highest passing rate below the first failure.
Extra: A pass above a failure is not dependable capacity and calls for investigation.

---

Q: [Ch07 / Attainment] Why must rejected requests stay in the SLO attainment denominator?
A: Otherwise a server could improve its score by refusing the users it cannot serve well.
Extra: The same rule applies to failed and cancelled requests.

---

Q: [Ch07 / Goodput vs Attainment] A higher offered rate gives more goodput but a lower attainment share. Why is that not enough to accept it?
A: More requests succeed per second, but a larger fraction of users miss the SLO.
Extra: For example, 80% of 14 req/s beats 96% of 10 req/s on goodput while failing far more users.

---

Q: [Ch07 / Joint Attainment] p95 TTFT and p95 TPOT both pass. Why can joint attainment still be below 95%?
A: Different requests may miss each limit, so their misses add up.
Extra: With no overlap, 5% TTFT misses and 5% TPOT misses leave only 90% meeting both.

---

Q: [Ch07 / Sweep Diagnosis] Offered load rises, completions stop rising, but latency stays flat. What should you suspect?
A: An upstream limit that is rejecting requests.
Extra: Latency describes only the admitted work, so it can look healthy while demand is turned away.

---

Q: [Ch07 / Sizing] $\lambda_{peak} = 20$ req/s, time in system 8 s, $C_{mem} = 64$, $r_{max} = 3$ req/s. Which constraint sets the replica count before spares?
A: The SLO rate: $N_{SLO} = 7$, while $N_{mem} = 3$.
Extra: Extra memory would not reduce the count because memory is not the binding limit.

---

Q: [Ch07 / Sizing Symbols] How does $W$ in the replica memory formula differ from $W$ in the simple queue formula?
A: In sizing it is a request's whole time in the system. In the queue formula it is only the wait.
Extra: Little's Law counts every request in flight, including those being served.

---

Q: [Ch07 / Failure Headroom] You need 7 replicas, each machine hosts 2, and you must survive one machine failure. How many machines do you provision?
A: 5 machines, since $7 + 2 = 9$ replicas rounds up to whole machines.
Extra: The failure unit is the machine, so one failure removes two replicas.

---

Q: [Ch07 / Spike Backlog] Arrivals are 15 req/s, capacity is 10 req/s, and new capacity takes 120 s. How large is the backlog when it arrives?
A: $(15 - 10) \times 120 = 600$ requests.
Extra: This smooth-flow estimate assumes nothing is shed and ignores burstiness.

---

Q: [Ch07 / Backlog Drain] A 600-request backlog remains, arrivals stay at 15 req/s, and capacity rises to 20 req/s. How long does draining take?
A: $600 / (20 - 15) = 120$ s.
Extra: Only capacity above current arrivals drains the line.

---

Q: [Ch07 / Admission Control] The server completes 10 req/s and users can accept 3 s of queue wait. Roughly where should you cap the queue?
A: About 30 requests.
Extra: Derive the cap from acceptable wait, then allow margin for variable request sizes.

---

Q: [Ch07 / Load Shedding] Why can refusing some requests increase goodput during overload?
A: Capacity goes to requests that can still meet their target instead of being spread over a line that will miss it.
Extra: Holding work is useful only while its deadline can still be met.

---

Q: [Ch07 / Autoscaling] Why can a capped queue stop the autoscaler from adding enough capacity?
A: Queue depth stops at the cap even as excess demand keeps arriving and being rejected.
Extra: The scaling signal needs to see offered load or rejections.

---

Q: [Ch07 / Cold Starts] Why does a much faster cold start still not replace warm headroom?
A: There is still an exposed interval between the spike and the new replica serving.
Extra: Faster starts shorten that interval but do not make it zero.

---

Q: [Ch07 / Tail Slicing] Why can't a failing global p99 tell you which requests are slow?
A: It is a single value with no model, replica or prompt-length labels.
Extra: Split the underlying requests by those dimensions, and report $n$ with every slice.

---

Q: [Ch07 / Phase Attribution] Why can't you add each phase's p99 to explain the end-to-end p99?
A: Each phase's p99 may come from different requests.
Extra: Compare phases on the same tail requests against a healthy baseline.

---

Q: [Ch07 / Missing First Token] Why must requests that never produced a first token stay in a TTFT investigation?
A: Dropping them removes some of the worst user outcomes and biases the tail to look healthier.
Extra: A missing TTFT value is a failure to account for, not a fast request.

---

Q: [Ch07 / Where vs Why] You find that long-prompt requests on one replica spend their extra time in prefill. What is still unknown?
A: Why prefill is slow there.
Extra: A slice and phase locate the problem, while a hypothesis test establishes its cause.

---

Q: [Ch07 / Prefill Interference vs Preemption] All active streams pause together versus one stream freezes alone. What do you check in each case?
A: Together: shared work such as a long prefill. Alone: that request's preemption.
Extra: The pattern is a lead to verify, not proof of the cause.

---

Q: [Ch07 / Cache Miss vs Queueing] TTFT rises. What early signal points to a prefix-cache miss instead of plain queueing?
A: Prefix hit rate falls and prefill lengthens.
Extra: Queue wait may rise later because the extra prefill consumes capacity.

---

Q: [Ch07 / Preemption] Why can longer outputs trigger preemption even when the arrival rate is unchanged?
A: Requests stay longer and hold more KV tokens, so cache occupancy rises.
Extra: Evicted work returns later and can also create queueing.

---

Q: [Ch07 / Average TPOT] A 200-token stream has mostly 30 ms gaps and one 3 s freeze. Why is its average TPOT misleading?
A: The average is only about 45 ms, which hides a very visible stall.
Extra: Inspect the gaps between tokens or their tail to see freezes.

---

Q: [Ch07 / KV Cache Full] The KV cache is full. What comparison separates "bigger requests" from "more requests"?
A: Tokens per request versus arrival rate, each against a healthy baseline.
Extra: Both causes fill the cache, so occupancy alone cannot choose between them, and both may occur at once.

---

Q: [Ch07 / Retry Loops] The traffic spike has ended but latency stays bad. Why should you inspect retries?
A: Timeouts can create retries that add load, which causes more timeouts.
Extra: A self-feeding loop can outlast its original trigger.

---

Q: [Ch07 / Discriminating Evidence] A metric rose with latency and fits your hypothesis. Why might it still prove nothing about the cause?
A: A competing cause may predict the same rise.
Extra: Look for an observation on which the hypotheses disagree.

---

Q: [Ch07 / Verifying a Fix] Why write the predictions and pass condition before seeing post-fix results?
A: It stops you from redefining success to fit whatever happened.
Extra: A quieter dashboard may reflect lower traffic or uncounted rejections, not a working fix.
