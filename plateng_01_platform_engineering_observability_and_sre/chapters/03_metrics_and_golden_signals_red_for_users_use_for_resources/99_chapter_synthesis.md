## Chapter 3 Synthesis: Metrics and Golden Signals: RED for Users, USE for Resources

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["User request"] --> RED["RED: rate, errors, duration"]
    U --> RES["Needs limited resources"]
    RES --> USE["USE: utilization, saturation, errors"]

    RED --> C["Counters: rates and error ratios"]
    RED --> H["Histograms: merge counts, then estimate percentiles"]
    USE --> G["Gauges: amounts right now"]
    USE --> WH["Wait histograms and failure counters"]

    A["Arrivals exceed capacity"] --> Q["Waiting line grows"]
    HT["Longer hold time"] --> CAP["Lower capacity"]
    CAP --> A
    Q --> D["Tail latency and timeouts rise"]
    D --> R["Retries"]
    R --> A

    C --> L["Labels split by bounded values"]
    H --> L
    L --> DB["Dashboard: overview, then detail, plus deploy markers"]
    G --> DB
    WH --> DB
    DB --> HY["Hypothesis"]
    HY --> EV["Test with events, comparison or rollback"]
    D --> RED
    Q --> USE
```

**The chapter in one line:** RED tells you whether requests are being hurt, USE helps you find what they are waiting for, and events and tests tell you why.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Counter** vs **Gauge** | You're counting occurrences (requests, errors) | You're reading a current amount (queue depth, busy connections) | A gauge misses spikes; a raw counter value is mistaken for a rate |
| **RED** vs **USE** | Someone is waiting for work to finish | Work needs a limited thing | Healthy CPU hides users who are failing |
| **Utilization** vs **Saturation** | You ask how much is in use | You ask how much work is waiting | 100% busy is treated as trouble, or a long line goes unseen |
| **Merged histogram** vs **per-instance histogram** | You want the fleet's percentile | You ask whether one instance or version is slow | A small slow group disappears |
| **Percentile** vs **share within a bound** | You ask how slow the tail is | You ask what fraction met the target | An interpolated estimate is treated as a measurement |
| **Success duration** vs **failure duration** | You ask how long useful answers take | You ask how failures happen (rejection or timeout) | Fast errors look like an improvement |
| **Metric label** vs **event field** | The values form a small, bounded set (route, status class) | The values identify individuals (user ID, request ID) | Series count explodes |
| **Queue depth** vs **oldest-message age** | You ask how many are waiting | You ask how late the work is | A short but stuck queue looks fine |

### Interleaved Practice Set

> [!question] Problem 1: The percentile meeting  
> Two instances report these running totals for the same window and buckets.
>
| Instance | ≤100 ms | ≤400 ms | ≤800 ms | All |
| --- | --- | --- | --- | --- |
| A | 800 | 890 | 900 | 900 |
| B | 10 | 40 | 100 | 100 |
>
> A teammate computes each p95, weights them by traffic, and reports the result as the fleet p95. What is wrong? Find the fleet p95 and the share of requests finished within 400 ms.

> [!check]- Answer & Why  
> **Merge the counts first:** ≤100: 810, ≤400: 930, ≤800: 1000.
>
> - The p95 rank is 950, which falls in the 400 to 800 ms bucket.
> - Interpolating: $400 + 400 \times \frac{950-930}{1000-930} \approx 514$ ms. Report it as "about 514 ms, in the 400 to 800 ms bucket".
> - The share within 400 ms is $930/1000 = 93\%$.
>
> The teammate's method gives about 283 ms for A and 767 ms for B. Weighted, that is about **331 ms**, which even lands in the wrong bucket. Traffic weighting does not repair averaged percentiles.
>
> **Also check B separately.** Only 40% of its requests finish within 400 ms, compared with about 99% on A.

> [!question] Problem 2: The reset  
> A service is scraped every 60 seconds.
>
| Reading | `requests_total` | `errors_total` | Process start time | Memory in use |
| --- | --- | --- | --- | --- |
| 10:00 | 48,000 | 240 | 08:15 | 70% |
| 10:01 | 49,200 | 300 | 08:15 | 96% |
| 10:02 | 900 | 45 | 10:01:20 | 22% |
>
> What were the request rate and error ratio for each interval? A colleague says, "Memory is 22%, so memory is not the problem."

> [!check]- Answer & Why  
> **10:00 to 10:01:** the rate is $1200/60 = 20$ requests per second, and the error ratio is $60/1200 = 5\%$.
>
> **10:01 to 10:02:** the process restarted.
>
> - At least 900 requests and 45 errors occurred, so the rate is **at least** 15 per second.
> - Among requests counted since the restart, the error ratio is $45/900 = 5\%$. This is not the ratio for the whole interval, because what happened between 10:01 and the restart is missing.
>
> **Memory:** the 22% belongs to the new process. The earlier 96% and the restart make a memory kill a reasonable suspicion, but not a proof. Check the termination reason in events or an outside restart counter.

> [!question] Problem 3: The quiet CPU  
> A service has 20 database connections. Each request holds one for 50 ms, and 200 requests arrive per second. A downstream query slows, so hold time becomes 125 ms. CPU use falls while p99 rises.
>
> 1. Explain both changes with numbers.
> 2. How big is the line after 10 seconds, ignoring timeouts and retries?
> 3. Would 40 connections fix it?

> [!check]- Answer & Why  
> **1.** Capacity was $20/0.050 = 400$ requests per second. With 200 arriving, about $200 \times 0.050 = 10$ connections were in use.
>
> Capacity is now $20/0.125 = 160$ per second, below the arrival rate. The pool saturates and a line forms, so p99 rises. Only 160 requests per second get through instead of 200, so there is less computing and CPU falls.
>
> **2.** The line grows by $200 - 160 = 40$ per second, giving about **400 waiting**. A request joining then waits roughly $400/160 = 2.5$ s.
>
> **3.** On paper, $40/0.125 = 320$ per second, which exceeds 200. This assumes hold time stays at 125 ms. If the database is itself the limit, more concurrent queries may make each one slower. Check the database's own U, S and E before claiming a fix.

> [!question] Problem 4: The mild overview  
> After a 14:00 deploy marker, the total error ratio rises from 0.2% to about 1.2%, and overall latency looks slightly **better**. Split by version, the new version takes 5% of requests with 20% errors, and the old one takes 95% with 0.2% errors. What do you conclude, and what do you do next?

> [!check]- Answer & Why  
> **The total:** $0.05 \times 20\% + 0.95 \times 0.2\% = 1.19\%$. The new version supplies about 84% of all errors despite taking only 5% of traffic.
>
> **Latency:** fast failures could pull the combined figure down. Separate success duration from failure duration before calling anything faster.
>
> **Next step:** the hypothesis is that the new version causes the errors. Roll it back or shift its traffic away, since users are being hurt, and check that the errors fall. Then read events for the failing requests to find the mechanism. `version` is a sensible label because only a few values are live at once.

### Novel Transfer Challenge

> [!question] The clinic reminder sender  
> A worker sends appointment reminders through an SMS provider.
>
> - Reminders arrive at 8 per second.
> - The provider allows **10 send calls per second**, including retries.
> - The provider begins failing 30% of calls. The worker keeps retrying each reminder until it succeeds.
> - Worker CPU is 4%. The team proposes adding more workers.
>
> Assume the workers themselves are not a limit, and the call limit stays fully used while there is a backlog.
>
> 1. Does the backlog grow? How fast?
> 2. After 30 minutes, roughly how late is the work?
> 3. If the provider then fully recovers, how long does it take to clear the backlog?
> 4. What would you measure, and which labels would you use?

> [!check]- Answer & Why  
> **1. Yes.** Successful sends are $10 \times 0.7 = 7$ per second, while 8 arrive. The backlog grows by **1 per second**. Put another way, each reminder needs about $1/0.7 \approx 1.43$ calls on average, so demand is about 11.4 calls per second against a limit of 10.
>
> **2.** After 1,800 seconds, about **1,800 reminders** are waiting. At 7 completions per second, a new one waits about $1800/7 \approx 257$ s, or a little over 4 minutes. This assumes roughly first-in, first-out order. Measure oldest-message age, because retry ordering could make some reminders much later.
>
> **3.** After recovery there are 10 calls per second and 8 new arrivals, leaving 2 per second for the backlog: $1800/2 = 900$ s, or **15 minutes**. Recovery of the provider is not the same as recovery for patients.
>
> **4. What to measure**
>
> - **RED:** reminders received, send attempts by outcome, and success and failure duration. Also record time from arrival to successful send.
> - **Queue:** depth, oldest-message age and wait time.
> - **USE on the call limit:** calls used out of 10 per second, work waiting for permission to call, and rejected calls.
> - **Labels:** `outcome`, a short list of `failure_reason` values, and `attempt` grouped as `first` or `retry`. Phone numbers, patient IDs and reminder IDs belong in protected events, not labels.
>
> **More workers will not help,** because they share the same call limit. Better options are to back off between retries, cap the attempts and set failed reminders aside visibly, send the most urgent reminders first, or negotiate a higher limit. Backoff spreads out retries, but it cannot create capacity: while 30% of calls still fail, demand stays above the limit if every reminder must eventually succeed.
