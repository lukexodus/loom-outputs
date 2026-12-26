---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch03]
status: draft
---

Q: [Ch3 · Counters and Rates] Why can a counter capture a burst of requests that falls entirely between two readings, when a gauge may miss it?
A: The counter accumulates each event, while the gauge holds only the current amount.
Extra: The counter keeps the burst's contribution to the total but loses its timing inside the interval.

---

Q: [Ch3 · Counters and Rates] A request counter reads 12,000, then 12,900 thirty seconds later with no restart. What is the request rate?
A: 30 requests per second.
Extra: $(12{,}900 - 12{,}000) / 30$ is the interval average, so the peak may have been higher.

---

Q: [Ch3 · Counter Resets] A counter reads 5,000, then 1,200 sixty seconds later, after a process restart. What can you claim about the average rate over that minute?
A: It was at least 20 requests per second.
Extra: The 1,200 is only a lower bound on the increase, because events after the first reading and before the restart are lost.

---

Q: [Ch3 · Counter Resets] Why does a higher second counter reading not prove that the process stayed alive between readings?
A: A new process can restart at zero and count past the old value before the next reading.
Extra: Check the process start time, or other counters, for evidence of a reset.

---

Q: [Ch3 · Histograms] You need one p99 for six service instances with identical histogram buckets. What is the order of operations?
A: Add the matching bucket counts across instances, then estimate p99 once.
Extra: Counts can be added, but percentiles cannot be averaged.

---

Q: [Ch3 · Histograms] Why does weighting each instance's p99 by its traffic still fail to give the fleet p99?
A: A percentile is a position in a distribution, and the combined position depends on how all the latencies are spread, which each p99 alone does not tell you.
Extra: Traffic weighting fixes the influence of sample size, not the missing distribution.

---

Q: [Ch3 · Histograms] When should you estimate an instance's percentile separately instead of merging it into the fleet?
A: When the question is whether that instance (or version) is slow.
Extra: A healthy fleet percentile can hide a small unhealthy instance.

---

Q: [Ch3 · Histograms] Of 10,000 requests, the cumulative count at the 400 ms bound is 9,400. What share finished within a 400 ms target?
A: 94%.
Extra: Reading at an actual bucket bound needs no assumption about positions inside a bucket.

---

Q: [Ch3 · Histograms] Linear interpolation gives p95 = 500 ms inside a 400 to 800 ms bucket. How should you report it?
A: "About 500 ms, in the 400 to 800 ms bucket."
Extra: The bucket comes from the counts, while the position inside it is an assumption.

---

Q: [Ch3 · Histograms] The p99 rank falls in the overflow slot above the largest finite bound of 2 s. What can you report?
A: Only that p99 is above 2 s.
Extra: There is no upper bound to interpolate toward, so any exact figure would be invented.

---

Q: [Ch3 · Cardinality] A metric has 5 routes, 4 status classes and 3 instances, with every combination occurring. How many series result from adding a label with 2 versions, if every new combination also occurs?
A: 120 series.
Extra: Label value counts multiply: $5 \times 4 \times 3 \times 2$.

---

Q: [Ch3 · Cardinality] You need to find which users hit a spike in errors. Where should the user ID live?
A: In the event, not in a metric label.
Extra: Shared fields such as route and time lead from the metric's "how many" to the events' "which ones".

---

Q: [Ch3 · RED] Why keep the duration of failed requests separate from the duration of successful ones?
A: Fast rejections can make combined latency look better while users are being harmed, and slow timeouts can distort it the other way.
Extra: Speed helps the user only when the request succeeds.

---

Q: [Ch3 · RED] Service A receives 100 requests/s and normally calls B once per request. B now receives 240 requests/s. What should you suspect first?
A: Retries from A are amplifying load on B.
Extra: Check attempt counts or events, since a change in how many calls each request makes would also raise the ratio.

---

Q: [Ch3 · RED] Why can a caller count a timeout while the callee records the same request as a success?
A: The caller stops waiting at its limit, but the callee may finish the work afterward.
Extra: A timeout does not tell you that the operation did not happen, which matters before retrying it.

---

Q: [Ch3 · RED] Durations rose at the gateway, the order service and the inventory service it calls, in that chain. Where do you investigate next?
A: At inventory, the deepest hop whose duration rose.
Extra: It is a suspicion to test against rates and events, because upstream durations include downstream waiting.

---

Q: [Ch3 · USE] What distinguishes saturation from utilization?
A: Utilization is how much of a resource is in use, while saturation is work waiting for it.
Extra: A resource can be fully busy without anything waiting.

---

Q: [Ch3 · USE] A thread pool reads 50 of 50 busy, with no waiting work and no rejections. Is this enough to call it a problem?
A: No. It shows full utilization at that reading, with no evidence of harm yet.
Extra: Check wait time and failure counters, since occasional gauge readings can miss bursts.

---

Q: [Ch3 · USE] A process is killed for running out of memory. Why can its current memory gauge look healthy?
A: The replacement process starts with fresh memory use.
Extra: Stored history and an outside restart or kill counter preserve the evidence.

---

Q: [Ch3 · Tail Latency] A pool has 20 connections and each is held for 50 ms. What throughput can it sustain?
A: 400 requests per second.
Extra: $\lambda = L/W = 20 / 0.05$, assuming one connection per request and hold time unchanged by concurrency.

---

Q: [Ch3 · Tail Latency] A 20-connection pool's hold time rises to 200 ms while 150 requests/s arrive. What happens to the waiting line?
A: It grows by about 50 requests per second.
Extra: Capacity is now $20 / 0.2 = 100$/s, and the growth lasts until timeouts, rejection or reduced arrivals intervene.

---

Q: [Ch3 · Tail Latency] Why can CPU utilization fall while p99 latency rises?
A: Requests are stuck waiting for another resource, so fewer complete and the CPU has less to compute.
Extra: CPU utilization describes computing, not time spent waiting for a connection or a downstream reply.

---

Q: [Ch3 · Tail Latency] What tradeoff do you make by putting a bound on a waiting line?
A: Waits become shorter, but excess requests are visibly rejected.
Extra: A bound limits delay; it does not add service capacity.

---

Q: [Ch3 · Golden Signals] Which golden signal asks a question that RED does not directly answer?
A: Saturation.
Extra: RED describes request behavior, while saturation looks for work waiting on limited resources.

---

Q: [Ch3 · Dashboards] A new version serves 5% of requests and fails 40% of them, with no other failures. What overall error ratio appears?
A: 2%.
Extra: $0.05 \times 0.40 = 0.02$, so break down by version to expose a failing minority.

---

Q: [Ch3 · Dashboards] Why can a flat overview coexist with real user harm?
A: The failure may be one that the chosen signals do not see, such as a successful response with wrong content.
Extra: "No alarm" means no harm visible to these measurements.

---

Q: [Ch3 · Dashboards] Errors rise just after a deploy marker. What turns this from a hypothesis into stronger evidence about the cause?
A: A comparison between versions, or a rollback that tests whether the symptom follows the change.
Extra: Timing alone can be coincidence.

---

Q: [Ch3 · Queue Worker] A queue has only one message, but that message has waited 10 minutes. Which reading exposes the lateness?
A: Oldest-message age.
Extra: Depth is a count and says nothing by itself about time.

---

Q: [Ch3 · Queue Worker] Why must a busy-worker gauge be decremented on failure and timeout paths as well as success?
A: Otherwise finished jobs stay counted as busy and the gauge drifts upward.
Extra: A leak in instrumentation can look exactly like resource saturation.

---

Q: [Ch3 · Queue Worker] The collector cannot read queue depth. Why should it not report 0?
A: Zero claims the queue is empty, when the truth is that its depth is unknown.
Extra: Expose the missing measurement so that a broken collector does not look healthy.

---

Q: [Ch3 · Saturation Localization] Workers are all occupied waiting for database connections, and the upstream job queue is growing. Where does the evidence point first?
A: To the connection pool, where the downstream waiting begins.
Extra: The full job queue is a consequence, and adding workers may only lengthen the line for connections.

---

Q: [Ch3 · Saturation Localization] Why does a full connection pool not by itself prove that the database is saturated?
A: Connections can all be occupied because of the pool's own limit or long hold times with other causes, such as lock waits or slow application code.
Extra: Claim saturation of the database only with telemetry about its resources.

---

Q: [Ch3 · Saturation Localization] Cache hit ratio drops from 90% to 80% at constant traffic, with one dependency call per miss. What happens to dependency load?
A: It doubles.
Extra: The miss ratio rose from 10% to 20%, which can saturate a previously adequate limit.

---

Q: [Ch3 · Saturation Localization] What is the difference between the saturated resource and the trigger of an incident?
A: The saturated resource is where work piles up, while the trigger is the change that made it do so.
Extra: A full pool may be caused by a deploy, a slower dependency or a traffic increase.
