---
deck: Learning::plateng_01_platform_engineering_observability_and_sre
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Percentiles: Mean] 95 requests take 100 ms and 5 take 3,000 ms. The mean is 245 ms. Why is it wrong to call this the typical experience?

A: No request took anywhere near 245 ms. A few slow requests pulled the mean away from the typical 100 ms (p50).

Extra: The mean spreads the tail's delay across everyone, including users who never experienced it.

---

Q: [Ch00 / Percentiles: Tail Position] Of 100 requests, 95 take 100 ms and exactly 5 take 3,000 ms. What is p95 by nearest rank?

A: 100 ms. Rank 95 is still the last fast request.

Extra: A percentile reaches the slow group only if $k > N - \text{rank}$; here 5 is not greater than 5.

---

Q: [Ch00 / Percentiles: Rank vs Index] In a sorted, zero-indexed list of 40 latencies, which index holds p95?

A: Index 37.

Extra: The rank is $\lceil 0.95 \times 40 \rceil = 38$, and ranks start at 1 while indexes start at 0.

---

Q: [Ch00 / Percentiles: Small Samples] Why is a p99 computed from 50 requests a weak tail estimate?

A: Its nearest rank is 50, so it is simply the maximum.

Extra: With fewer than 100 samples, one outlier sets the nearest-rank p99.

---

Q: [Ch00 / Percentiles: User Exposure] A user session makes 50 requests. Why can latency beyond p99 still matter to many sessions?

A: About 40% of sessions would hit at least one request in the slowest 1%.

Extra: $1 - 0.99^{50} \approx 0.395$, assuming requests are independent.

---

Q: [Ch00 / Percentiles: Aggregation] Server A reports p99 = 200 ms and server B reports p99 = 2 s. Why is 1.1 s not the fleet's p99?

A: A percentile is a position in one sorted distribution, so it must be recomputed from the combined data.

Extra: The average ignores each server's request count and the shape of its distribution.

---

Q: [Ch00 / Error Budgets: Burn Rate] The target is 99.9% and 0.5% of requests are failing. What is the burn rate?

A: 5.

Extra: Compare the 0.5% bad ratio with the allowed 0.1%, not with 100%.

---

Q: [Ch00 / Error Budgets: Denominator] Why is burn rate calculated by dividing the bad ratio by $1-T$ rather than by $T$?

A: $1-T$ is the bad fraction the target allows, so the result says how fast that allowance is being spent.

Extra: A burn rate of 1 means spending exactly at the allowed rate.

---

Q: [Ch00 / Error Budgets: Time Left] A 30-day window has 40% of its budget left and a burn rate of 6. With steady traffic, how long until it is exhausted?

A: 2 days.

Extra: $0.4 \times 30 / 6 = 2$; using the full budget would ignore what has already been spent.

---

Q: [Ch00 / Error Budgets: One Bad Hour] A service burns at 14.4 for one hour in a 30-day window. Does that alone mean the target was missed?

A: No. With steady traffic, that hour spends only 2% of the budget.

Extra: $14.4 \times 1 / 720 = 0.02$; the outcome also depends on what else was spent in the window.

---

Q: [Ch00 / Error Budgets: Unusual Traffic] The window budget is 10,000 bad requests. During a quiet period, 100 of 1,000 requests fail at a 99.9% target. How much budget did this spend?

A: 1%.

Extra: The burn rate is 100, but low traffic limits the damage, so count the bad requests.

---

Q: [Ch00 / Error Budgets: Window] A 30-day budget is used up on day 3. Why does day 4 not start with a fresh budget?

A: The budget belongs to the whole 30-day window, not to each day.

Extra: In a rolling window, spend returns only as old bad requests age out of it.

---

Q: [Ch00 / Queues: Time to Full] An empty queue has capacity 100, arrivals of 12 per tick and service of 10 per tick. When does it fill?

A: After 50 ticks.

Extra: Depth grows by $A - S = 2$ per tick, not by the full arrival rate.

---

Q: [Ch00 / Queues: Drain Time] A backlog holds 60 items, with $S = 10$ and $A = 4$ per tick. How long until it drains?

A: 10 ticks.

Extra: New work keeps arriving, so the net drain rate is $S - A = 6$, not 10.

---

Q: [Ch00 / Queues: Capacity Trade-off] When arrivals keep exceeding service, what cost comes with the later refusals gained from a larger queue?

A: Longer possible waits for accepted work.

Extra: At $S = 10$, position 100 waits 10 ticks, while position 500 waits 50.

---

Q: [Ch00 / Queues: Slow Consumer] Why can't a bigger queue fix a consumer that is persistently slower than its producer?

A: It adds storage but no processing rate, so the shortfall keeps accumulating.

Extra: A buffer can absorb a temporary burst if there is later spare capacity to drain it.

---

Q: [Ch00 / Queues: Backpressure] How does a full bounded queue make a slow consumer's limit felt by the producer?

A: It blocks or refuses the producer's new work.

Extra: This is backpressure; an unbounded queue would keep accepting work and hide the limit for longer.

---

Q: [Ch00 / Queues: Hidden Backlog] After adding blocking, queue depth stays low. Why might the system still have a growing backlog?

A: Work may be piling up upstream of the blocked producer.

Extra: This happens when the producer cannot slow or refuse its own input.

---

Q: [Ch00 / Probes: Full Queue] A worker is making progress, but its queue is full. Should readiness or liveness fail?

A: Readiness, to stop new traffic while the queue drains.

Extra: A restart adds no capacity and can lose work held only in memory.

---

Q: [Ch00 / Probes: Dependency in Liveness] Why should a shared database outage not make every instance fail liveness?

A: Restarting the instances cannot repair the database.

Extra: It adds restarts across the fleet on top of the original outage.

---

Q: [Ch00 / Probes: Dependency in Readiness] A database check is moved from liveness to readiness. What fleet-wide risk remains?

A: A database outage can remove every instance from traffic at once.

Extra: This avoids restarts, but instances that could serve some requests without the database are removed too.

---

Q: [Ch00 / Probes: Shallow Check] A health handler always returns `200`, while the instance's worker is stuck. Why can the probe still pass?

A: It only shows that the health endpoint can answer, not that the worker is progressing.

Extra: A worker heartbeat whose age is checked can expose the stall.

---

Q: [Ch00 / Probes: Threshold Trade-off] What do you give up by raising a probe's failure threshold to ignore brief blips?

A: Slower action on real faults.

Extra: More consecutive failures must occur before traffic removal or restart.

---

Q: [Ch00 / Migrations: Rolling Deploy] Why is renaming a column in one step unsafe during a rolling deploy?

A: Old and new code run together, and they expect different column names.

Extra: Expand/contract keeps a schema that every running version can use.

---

Q: [Ch00 / Migrations: Read Switch] Why must dual writing be in place everywhere before code starts reading the new column?

A: Otherwise some writes reach only the old column, and new readers miss them.

Extra: Older rows also need a completed backfill before reads move.

---

Q: [Ch00 / Migrations: Backfill Order] Why must old-only writers be gone before the final backfill?

A: They can change the old column after a row is copied, leaving the new column stale.

Extra: The backfill repairs past data; dual writing must keep later changes in sync.

---

Q: [Ch00 / Migrations: Verification] Every row has a non-NULL value in the new column. Why is that not enough to verify the migration?

A: A value can be present but outdated, so compare it with the old column.

Extra: This comparison is meaningful while both columns are still being maintained.

---

Q: [Ch00 / Migrations: Rollback] Why might rolling back application code fail to undo a bad migration step?

A: The schema and data changes remain.

Extra: Before each step, ask which earlier code version can work with the data as it is now.

---

Q: [Ch00 / Migrations: Contract Boundary] New code has stopped writing the old column, but the column still exists. Why can rollback to an old-column reader be unsafe?

A: Rows written since then can have missing or stale old values.

Extra: A column's presence preserves the schema shape, not the correctness of its data.

---

Q: [Ch00 / Migrations: Tightening a Rule] Running code sometimes leaves a column NULL, and you need to make it NOT NULL. What must change before enforcing the constraint?

A: Every running writer must supply a value.

Extra: Then backfill existing NULLs; adding the rule first would reject writes from older code.
