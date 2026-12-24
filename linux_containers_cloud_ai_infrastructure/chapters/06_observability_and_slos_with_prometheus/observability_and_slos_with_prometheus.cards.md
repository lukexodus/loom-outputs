---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Metric types] You want to track how many requests are being handled right now. Counter or gauge, and why?
A: Gauge, because the value goes down when requests finish.
Extra: A counter only rises while the process runs, and returns to zero on restart.

---

Q: [Ch06 / Labels] Why is `user_id` a bad metric label?
A: Each new user creates a new series, so the series count grows without a practical limit.
Extra: Storage and memory costs follow the number of unique label sets.

---

Q: [Ch06 / Labeled counters] Your app has had no errors, and the error counter with a `status` label shows no 500 line. Is instrumentation necessarily broken?
A: No. That label combination may not exist until its first event.
Extra: Initializing known label values at startup exposes them as 0.

---

Q: [Ch06 / Scrape targets] Why is scraping three app replicas through one load-balanced address wrong?
A: Successive scrapes can read different processes, mixing their counters into one series.
Extra: A move to a lower value looks like a counter reset and can inflate `rate()`.

---

Q: [Ch06 / Counter slope] What is the difference between a counter's height and its slope?
A: Height is the accumulated total. Slope is how fast events are happening.
Extra: Use `rate()` to read the slope per second.

---

Q: [Ch06 / Aggregation order] Why take each counter's rate before summing across replicas?
A: Resets must be detected in each original series.
Extra: After summing, one replica's restart can look like a reset of the whole total.

---

Q: [Ch06 / Error ratio] Dividing the rate of `status="500"` series directly by the rate of all request series returns 100%. Why?
A: Vector matching pairs each 500 series with itself, since their labels are identical.
Extra: Sum both sides by the same labels before dividing.

---

Q: [Ch06 / Combining ratios] Route A fails 1 of 10 requests and route B fails 0 of 990. What is the overall error ratio?
A: 0.1% (1 of 1,000).
Extra: Averaging 10% and 0% gives 5%, because it ignores how much traffic each route carries.

---

Q: [Ch06 / Empty results] Scrapes run every 30 s. Why does `rate(x_total[15s])` return nothing?
A: The window holds at most one sample, and `rate()` needs at least two.
Extra: An empty result means the query could not produce a value, not that the rate is zero.

---

Q: [Ch06 / Percentile rank] Using the sort-and-rank method, which of 200 sorted latencies is the p99?
A: The 198th smallest.
Extra: Compute 99/100 × 200 and round up if the result is not a whole number.

---

Q: [Ch06 / Histogram interpolation] Cumulative buckets are `le=0.1`: 60, `le=0.5`: 90, `le=1`: 100, `le=+Inf`: 100. Estimate the p75 in seconds.
A: 0.3 s.
Extra: Rank 75 is halfway through the 30 requests in the 0.1 to 0.5 bucket, assuming they are spread evenly.

---

Q: [Ch06 / Fleet percentiles] Why is averaging three Pods' p99 values not the fleet p99?
A: Percentiles do not add; bucket counts do.
Extra: Rate the buckets, sum by `le`, then apply `histogram_quantile()`.

---

Q: [Ch06 / Top bucket] `histogram_quantile()` returns exactly the largest finite bucket edge. What should you suspect?
A: The quantile falls in the `+Inf` bucket, so real latency may be much higher.
Extra: The histogram cannot say how far beyond that edge the slow requests are.

---

Q: [Ch06 / Bucket design] Your latency target is 300 ms, but the nearest bucket edges are 250 ms and 500 ms. What must change to measure it exactly?
A: Add a bucket boundary at 300 ms.
Extra: Counts are known at edges; anything between them is estimated, and old data cannot be re-bucketed.

---

Q: [Ch06 / Cluster sources] cAdvisor vs kube-state-metrics: which reports the replica count recorded for a Deployment?
A: kube-state-metrics.
Extra: It reports object state; cAdvisor reports what containers consume.

---

Q: [Ch06 / Resource limits] How does exhausting a CPU quota differ from exceeding a memory limit when reclaim fails?
A: CPU: the container is paused until more quota is available. Memory: a process is killed with SIGKILL.
Extra: Look for throttled periods in the first case and `OOMKilled` status in the second.

---

Q: [Ch06 / Service discovery] Why can an `up == 0` alert miss a Pod that no discovery rule matches?
A: The Pod never became a target, so it has no `up` series at all.
Extra: No series is different from a series with value 0.

---

Q: [Ch06 / Sampled gauges] Memory spikes for 3 s between two scrapes taken 15 s apart. Why might the graph show nothing?
A: A gauge records only its value at each scrape.
Extra: Events counted by a counter still appear at the next scrape, provided the process has not restarted.

---

Q: [Ch06 / Golden signals] Latency suddenly drops during an outage. How can that be bad news?
A: Requests may be failing quickly instead of doing their work.
Extra: Read latency together with errors, ideally separating successful and failed requests.

---

Q: [Ch06 / Saturation] CPU is at 95%, but latency and errors are normal. What else should you check for saturation?
A: Whether work is waiting, such as a growing queue or CPU throttling.
Extra: High usage alone does not show that users are suffering.

---

Q: [Ch06 / Signal choice] A request crosses five services and takes 2 s too long. Which signal best shows where the time went?
A: A trace.
Extra: Its spans show each step's duration; logs from the slow span can then explain what happened.

---

Q: [Ch06 / Trace propagation] Spans for services A and B join, but downstream service C starts a separate trace. What is a likely cause?
A: B did not pass the trace context to C.
Extra: Also check that C reads the incoming header in the format B sends.

---

Q: [Ch06 / SLI vs SLO] What distinguishes an SLI from an SLO?
A: An SLI is the measurement; an SLO is its target over a window.
Extra: "99.95% of valid requests succeeded" is a reading; "at least 99.9% over 30 days" is a target.

---

Q: [Ch06 / Error budget] A 99.9% SLO covers 2,000,000 valid requests. How many may be bad?
A: 2,000.
Extra: Budget = (1 − target) × valid events.

---

Q: [Ch06 / Measurement point] Why can an application-side success SLI look better than users' experience?
A: It misses requests that fail before reaching the application.
Extra: Measuring nearer the user, such as at the load balancer, catches more of these failures.

---

Q: [Ch06 / Burn rate] The SLO is 99.9% and the current error ratio is 0.5%. What is the burn rate?
A: 5.
Extra: 0.005 / 0.001 = 5, meaning the budget is being spent five times as fast as the SLO allows.

---

Q: [Ch06 / Time to exhaustion] Half of a 30-day budget remains and the burn rate is 10. How long until it is gone?
A: 1.5 days.
Extra: 0.5 × 30 / 10, assuming traffic and burn rate stay steady.

---

Q: [Ch06 / Burn-rate windows] In a two-window alert, what does the short window add to the long one?
A: It checks that the problem is still happening.
Extra: The long window shows that enough budget was spent to matter; the short one helps the alert clear after recovery.

---

Q: [Ch06 / Impossible threshold] Why can a 14.4 burn-rate alert never fire for a 90% SLO?
A: It requires an error ratio of 144%.
Extra: The threshold is burn rate × (1 − SLO), and an error ratio cannot exceed 100%.

---

Q: [Ch06 / Low traffic] A 99.9% service gets 10 requests in a window and one fails. Why treat the burn rate of 100 with care?
A: A single request caused it, so the ratio is very unstable.
Extra: The failure is real, but the small sample says little about how widespread the problem is.

---

Q: [Ch06 / Alert routing] Alert rule vs Alertmanager routing: which decides who is notified?
A: Alertmanager routing.
Extra: The alert rule decides whether the condition warrants an alert.

---

Q: [Ch06 / Mitigation] Errors began right after a deployment, but the root cause is unknown. Must you find it before rolling back?
A: No. First check that undoing that exact change is safe, then mitigate.
Extra: Stopping harm and explaining it are separate jobs.

---

Q: [Ch06 / Rollback limits] A Deployment rollback leaves an in-place ConfigMap edit unchanged. Why?
A: The Deployment rollback restores its Pod template, not the contents of referenced ConfigMaps.
Extra: Data and cloud-resource changes also need their own recovery steps.

---

Q: [Ch06 / Evidence] You plan to delete a failing Pod. What should you do first if it will not prolong serious harm?
A: Save the quick evidence, such as logs, events and Pod state.
Extra: Deleting the Pod can remove information needed to explain the failure.

---

Q: [Ch06 / Controlled changes] Why make one mitigation change at a time and predict its result?
A: So you can tell whether that change did what you expected.
Extra: Simultaneous changes blur cause and can hide one change making things worse.

---

Q: [Ch06 / Recovery] All Pods are Ready. Why is that not enough to declare recovery?
A: A readiness probe tests only what it was written to test.
Extra: Confirm that user-facing success and latency have recovered, then check for leftover damage.
