## Chapter 0 Synthesis: Pre-Training: Operational Prerequisites from Worked Cases

[Unverified] This applies to the whole sheet: it is built from your retention anchors, its scenarios and numbers are invented for practice, and I have not checked it against outside sources.

### Cross-Unit Mental Model Map

Check that you can define these words before reading the map:

- **p95, p99:** the latency (time taken) that 95% or 99% of requests are at or below.
- **Target $T$, error budget:** $T$ is the share of requests that must be good. The budget is the number of bad ones you can afford.
- **Burn rate:** how fast you are using the budget. A rate of 1 uses it exactly over the window.
- **Backpressure:** a full queue blocks or refuses the producer.
- **Readiness, liveness:** readiness failure stops traffic, and liveness failure restarts.
- **Rolling deploy:** instances are replaced a few at a time.
- **Backfill:** filling in the new column for existing rows.

```mermaid
flowchart TD
    A["Arrivals exceed service rate"] --> D["Queue depth grows"]
    D --> W["Waiting grows"]
    D --> FULL["Bounded queue fills"]
    FULL --> BP["Backpressure: block or refuse"]
    W --> TAIL["Slow tail: high percentiles rise"]
    TAIL -. "if slow counts as bad" .-> BAD["Bad requests"]
    BP -. "if refusal counts as bad" .-> BAD

    DEP["Rolling deploy: old and new code together"] --> Q{"Do both versions work with the data now?"}
    Q -- "No" --> FAIL["Requests fail"]
    Q -- "Yes" --> OK["Requests keep working"]
    FAIL --> BAD

    BAD --> BR["Burn rate = bad ratio / (1 - T)"]
    BR --> BUD["Error budget is spent"]

    STUCK["Stuck worker: heartbeat ages"] -.-> W
    STUCK --> RF["Readiness fails: stop traffic"]
    STUCK --> LF["Liveness fails: restart"]
    FULL -. "if readiness checks the queue" .-> RF
    RF --> DRAIN["Queue on that instance can drain"]
    RF -.-> SHIFT["Other instances get more load"]
```

[Inference] Dashed arrows are conditional links. The links joining one unit to another are my synthesis.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if confused |
| --- | --- | --- | --- |
| Mean vs. percentile | What is the total time spread over all requests? | How slow is it at a given point in the sorted list? | A few slow requests distort the mean or hide behind it |
| p50 vs. p99 | What is the middle request like? | What is the slow tail like? | A good p50 is read as "nobody is suffering" |
| Bad ratio vs. burn rate | What share failed? | How fast is that against the allowance? | 1% sounds small, but is 10× burn at $T = 99.9\%$ |
| Burn rate vs. budget left | How fast are we spending? | How much remains? | A brief spike is read as a missed target |
| Capacity $K$ vs. service rate $S$ | How much can wait? | How much gets finished per tick? | A bigger queue is mistaken for a faster consumer |
| Readiness vs. liveness | Should this instance get traffic? | Would restarting it help? | Restarts during a fault they cannot repair |
| Code rollback vs. data change | Which code is running? | What do the table and rows look like? | Old code meets data it cannot use |
| Expand vs. contract | What can we add safely? | What is no longer used and can be removed? | Removing something a running version still needs |

### Interleaved Practice Set

Write your answer before opening each one. A "tick" is one step of time in the queue model.

> [!question] 1. "p95 is fine"  
> A request is good if it succeeds within 500 ms, and $T = 99\%$. In one hour, 194 requests take 100 ms and 6 take 2,000 ms. All succeed.
>
> A colleague says, "p95 is 100 ms, so we're fine." Find the mean, p95, p99 and burn rate. If 50% of a 30-day budget remains and this continues with steady traffic, how long does it last?

> [!check]- Answer & Why
>
> - **Mean:** $(194 \times 100 + 6 \times 2000) / 200 = 157$ ms.
> - **p95:** rank 190. Only 10 requests sit above this rank, and $6 \le 10$, so p95 is **100 ms**.
> - **p99:** rank 198. Only 2 sit above it, and $6 > 2$, so p99 is **2,000 ms**.
> - **Burn rate:** $(6/200) / 0.01 = 3$.
> - **Time left:** $0.5 \times 30 / 3 = 5$ days.
>
> **Why:** p95 is correct but does not reach a slow group this small. The budget is being spent three times too fast. With only 200 requests, p99 rests on very few values.

> [!question] 2. The full queue  
> One instance has $A = 10$ arrivals per tick, $S = 7$ and $K = 60$, and starts empty. Readiness fails when the queue is full. Assume traffic stops immediately.
>
> 1. When does it fill, and how long does the request at position 60 wait?
> 2. How long does it take to drain?
> 3. Should liveness also fail on a full queue?
> 4. Suppose there are three such instances, each receiving 10 per tick, and one is removed. What happens to the other two?

> [!check]- Answer & Why
>
> 1. Depth grows by 3 per tick, so it fills after **20 ticks**. The wait is $\lceil 60/7 \rceil = 9$ ticks.
> 2. With no arrivals, $\lceil 60/7 \rceil = 9$ ticks.
> 3. **No.** The consumer is still working, only too slowly for the load. [Inference] A restart adds no capacity, and would lose queued work if the queue lives only in that instance's memory.
> 4. The 30 arrivals now split two ways, giving **15 each**. Each queue grows by 8 per tick instead of 3.
>
> **Why:** Readiness lets one instance drain, but it does not remove the demand. If all instances fill, all can be removed at once.

> [!question] 3. The one-step rename  
> A team renames a column in one step, then starts a rolling deploy. One of four instances runs new code and three run old code. Traffic is split evenly and every request reads that column. The health handler always returns `200`.
>
> In 5 minutes, 1,200 requests arrive. $T = 99.9\%$, and the 30-day budget is 3,000 bad requests.
>
> Find the burn rate and budget spent. Would rolling back the code help? What should the plan have been?

> [!check]- Answer & Why
>
> - **Bad requests:** the three old instances fail, so $3/4 \times 1200 = 900$.
> - **Burn rate:** $0.75 / 0.001 = 750$.
> - **Budget spent:** $900 / 3000 = 30\%$ in this period.
> - **Health checks:** an unconditional `200` leaves the broken instances in service.
> - **Rollback:** it makes things worse. All four would run old code against the renamed column, so every request would fail.
> - [Inference] **Immediate repair:** finishing the rollout is one option, provided the new code is otherwise sound.
>
> **Safe plan:**
>
> 1. Add the new column.
> 2. Deploy code that writes both and reads the old one.
> 3. Once no old writers remain, backfill and compare the columns.
> 4. Deploy code that reads the new one and still writes both.
> 5. Deploy code that stops using the old one.
> 6. Drop the old column.

> [!question] 4. Green health, bad numbers  
> Instance A serves 900 requests with a p99 of 200 ms. Instance B has a stuck worker, and all 100 of its requests time out at 5,000 ms. B's health handler always returns `200`.
>
> A colleague says, "Overall p99 is the average, 2,600 ms, and B is healthy." Correct both claims.

> [!check]- Answer & Why
>
> - **Percentiles cannot be averaged.** In the combined 1,000 requests, p99 has rank 990, with 10 above it. B contributes 100 slow ones, and at most 9 of A's exceed 200 ms. So the combined p99 is **5,000 ms**.
> - **p95** is also 5,000 ms, since $100 > 50$. **p50** is still at most 200 ms.
> - **`200` shows only that the endpoint can answer.** It says nothing about the worker.
> - **Better contract:** check the worker's heartbeat. When it is too old, return `503`, so readiness removes B and liveness restarts it.

### Novel Transfer Challenge

> [!question] The parcel-locker night  
> A service handles "open my locker" requests with one queue: $A = 5$ per second, $S = 8$ and $K = 100$. One tick is one second. A request is good if it succeeds within 10 seconds, and $T = 99\%$.
>
> All old writers are gone and code writes both columns but reads the old one. A backfill then runs for 100 seconds and cuts $S$ to 3. The queue starts empty.
>
> Monitoring for that hour shows 18,000 requests: 100 refused and 350 accepted but slower than 10 seconds. Assume steady traffic of 5 per second for 30 days.
>
> 1. When does the queue fill, and when do new arrivals first face waits over 10 seconds?
> 2. Is the figure of 100 refusals consistent with the model? How long does draining take afterwards?
> 3. What are the hour's burn rate and share of the 30-day budget?
> 4. Among accepted requests, does p95 or p99 reveal the slow group?
> 5. What would $K = 1000$ change?
> 6. A colleague says, "Backfill is done, so drop the old column." Is that safe?

> [!check]- Answer & Why
>
> 1. Depth grows by 2 per second, so it fills at **50 s**. Position 31 waits $\lceil 31/3 \rceil = 11$ s, so trouble starts once depth passes 30, at about **15 s**.
> 2. **Yes.** The queue is full for 50 s with 2 refusals per second, giving 100. Once $S = 8$ again, it drains at $8 - 5 = 3$ per second, taking **34 s**.
> 3. The bad ratio is $450/18000 = 2.5\%$, so the burn rate is **2.5**. The 30-day total is 12,960,000 requests and the budget is 129,600. The hour used about **0.35%** of it.
> 4. There are 17,900 accepted requests. p95 has 895 above its rank, and $350 < 895$, so it looks fine. p99 has 179 above it, and $350 > 179$, so **p99 reveals the problem**. Refused requests are not in these latencies, so count them separately.
> 5. Depth would reach 200 with **no refusals**, but later requests would wait behind much more work. Draining would take $\lceil 200/3 \rceil = 67$ s.
> 6. **No.** Running code still reads and writes the old column. Compare the columns, deploy code that reads the new one, then deploy code that stops using the old one. Only then drop it.
>
> [Inference] For next time, try smaller backfill batches with pauses, and watch queue depth while it runs. The aim is to keep $S$ above $A$.

**Checkpoint before Chapter 1:** without looking, explain why each of these can be true, using a new example of your own:

- p95 looks fine while the budget burns too fast.
- A bigger queue gives fewer refusals but no more speed.
- Rolling back code does not restore the data.

If one is hard to explain, revisit that unit first. Then continue to ch01.it01, *One Checkout Request, Many Places to Fail*.
