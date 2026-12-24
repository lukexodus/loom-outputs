## Chapter 6 Synthesis: Observability and SLOs with Prometheus

This chapter is one loop: **record** what the service does, **collect** it, **summarize** it, **judge** it against a promise to users, then **act** and check that the action worked.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Service records counters, gauges and histograms<br/>with bounded labels"] --> D["Prometheus scrapes<br/>and stores time series"]
    B["Exporters, cAdvisor,<br/>kube-state-metrics"] --> D
    C["Service discovery<br/>chooses targets"] --> D
    D --> E["PromQL: rate each series,<br/>then sum"]
    E --> F["Traffic and error ratio"]
    E --> G["Latency quantiles and<br/>share within a bucket edge"]
    D --> H["Saturation: usage, limits,<br/>waiting work"]
    F --> I["SLI: good / valid"]
    G --> I
    I --> J["SLO and error budget"]
    J --> K["Burn rate over a long<br/>AND a short window"]
    K --> L["Alert rule fires,<br/>Alertmanager routes it"]
    L --> M["Incident: measure impact,<br/>make one safe change"]
    H --> M
    N["Traces show where,<br/>logs show what happened"] --> M
    M --> O["Recovery checked against<br/>what users experience"]
    O -.->|"verify"| I
    M -.->|"follow-ups improve telemetry"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Counter** vs **gauge** | The value only rises while the process runs (requests served) | The value can rise and fall (requests in progress) | `rate()` on a gauge reads every fall as a restart |
| **Metric label** vs **log field** | You can list the possible values (route template, status) | The values are open-ended (user ID, request ID) | Open-ended labels create a huge number of series |
| **Quantile** vs **share within a threshold** | You ask "how slow is the slow tail?" | You ask "what fraction was fast enough?" (the usual latency SLI) | An estimated p99 gets treated as an exact measurement |
| **cAdvisor** vs **kube-state-metrics** | You need what a container *consumes* | You need what Kubernetes *records* (restarts, limits, last termination reason) | You query a source that cannot see the fact |
| **Zero** vs **empty result** | A series exists and its value is 0 | No series matched, or there was not enough data | Missing telemetry looks like good health |
| **Metrics** vs **traces** vs **logs** | Metrics: *is something wrong, and how much?* | Traces: *where* in one request? Logs: *what happened* in one event? | You search logs to get a rate, or expect a metric to explain one request |
| **SLI** vs **SLO** | You state what was measured (99.93% good) | You state the target (at least 99.9% over 30 days) | A measurement is reported without any way to judge it |
| **Error ratio** vs **burn rate** | You ask what fraction is failing | You ask how fast that uses the budget | 1% errors is mild for a 99% SLO and severe for a 99.99% SLO |
| **Long window** vs **short window** | You check that enough budget has been spent to matter | You check that it is still happening | Long only: slow to clear. Short only: noisy pages |
| **Alert rule** vs **Alertmanager** | You decide *whether* something is wrong | You decide *who* hears about it | You change routing to fix a bad threshold |
| **Mitigation** vs **explanation** | Users are being harmed now | Harm has stopped and you want to prevent a repeat | Users wait while you investigate |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: Two Pods, one number  
> A service has two Pods. Over a 5-minute (300 s) window you see these counter readings. Pod B restarted partway through.
>
| Pod | All requests | 5xx requests |
| --- | --- | --- |
| A (start, end) | 12,000 → 14,700 | 40 → 67 |
| B (every sample) | 5,000 → 5,150 → 30 → 300 | 100 → 145 → 9 → 45 |
>
> Ignore Prometheus's extrapolation at window edges.
>
> 1. What are the service's request rate and error ratio?
> 2. A teammate averages the two Pods' error ratios. What do they get, and why is it misleading?
> 3. Write the PromQL for the correct ratio, using `http_requests_total` with a `status` label.

> [!check]- Answer & Why  
> **1.** Find each series' increase first. A drop means a restart, so the value after the drop counts as new work from zero.
>
> - A requests: $2{,}700$. A errors: $27$.
> - B requests: $150 + 30 + 270 = 450$. B errors: $45 + 9 + 36 = 90$.
>
> Request rate: $3{,}150 / 300 = 10.5$ requests/s.  
> Error ratio: $117 / 3{,}150 \approx 3.7\%$.
>
> **2.** A is at $1\%$ and B at $20\%$, so the average is $10.5\%$. It gives B the same weight as A, although B served far fewer requests.
>
> **3.**
>
> 
>
```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```
>
> Rate each series, sum each side, then divide. Adding raw counters first would hide B's restart inside the total.

> [!question] Problem 2: When does the page arrive, and when does it stop?  
> Your SLO is 99.9% success over 30 days. The page fires when the burn rate is above 14.4 over **both** 1 hour and 5 minutes. Traffic is steady and there were no earlier errors. At 10:00 the error ratio jumps to 5% and stays there. At 10:30 a rollback stops the errors completely.
>
> 1. What is the burn rate during the failure?
> 2. About when does the alert fire, and how much of the budget is gone by then?
> 3. About when does it clear?
>
> Ignore scrape and evaluation delays, and assume the rule has no `for` delay.

> [!check]- Answer & Why  
> **1.** $B = 0.05 / 0.001 = 50$.
>
> **2.** The error-ratio threshold is $14.4 \times 0.001 = 1.44\%$.
>
> - The 5-minute window crosses it after $5 \times 1.44 / 5 \approx 1.4$ minutes.
> - The 1-hour window crosses it after $60 \times 1.44 / 5 \approx 17.3$ minutes.
>
> Both must be true, so it fires at about **10:17**. Budget spent: $50 \times 17.28 / 43{,}200 = 2\%$.
>
> **3.** The 5-minute window drops below 1.44% once it holds less than 1.44 minutes of failure. That is about 3.6 minutes after the errors stop, so **about 10:34**.
>
> At that moment the 1-hour ratio is still 2.5%, above the threshold. The short window is what lets the alert clear.

> [!question] Problem 3: What can this histogram tell you?  
> Over one window, the increases in a latency histogram are:
>
| `le` (seconds) | 0.1 | 0.25 | 0.5 | 1 | +Inf |
| --- | --- | --- | --- | --- | --- |
| Requests | 600 | 900 | 950 | 980 | 1,000 |
>
> 1. Estimate p80.
> 2. A dashboard shows p99 = 1 s. What do you actually know?
> 3. Your manager wants the SLI "share of requests within 300 ms". Can you compute it?

> [!check]- Answer & Why  
> **1.** The rank is 800, which falls in the 0.1 to 0.25 bucket.
>
> $$
> 0.1 + 0.15 \times \frac{800 - 600}{900 - 600} = 0.2 \text{ s}
> $$
>
> This assumes requests are spread evenly inside the bucket.
>
> **2.** The rank is 990, but only 980 requests took at most 1 s. So p99 is **above** 1 s. The query returns the largest finite edge because it has nothing better. It could be 1.1 s or 40 s. Traces of slow requests can show you where the time goes.
>
> **3.** Not exactly. You only know it lies between 90% (within 250 ms) and 95% (within 500 ms). Either add a bucket at 0.3 and collect new data, or agree to define the SLI at 250 or 500 ms.

> [!question] Problem 4: Faster, but worse  
> Four minutes after a rollout, p99 latency falls from 400 ms to 40 ms. Traffic is unchanged and errors reach 30%. Every Pod that is currently being scraped shows `up = 1`. The new Pods have rising restart counts and a last termination reason of `OOMKilled`. The rollout changed the image and lowered the memory limit.
>
> 1. Why can latency fall during an incident?
> 2. Why does `up = 1` not contradict the restarts?
> 3. What do you do, in order?

> [!check]- Answer & Why  
> **1.** Failures can be much quicker than real work. If fast errors are mixed into the latency histogram, they pull p99 down. Look at errors alongside latency, and consider measuring successful and failed requests separately.
>
> **2.** `up = 1` says only that the latest scrape worked. A container can answer a scrape, be killed, restart and answer the next one.
>
> **3.**
>
> - Acknowledge the page, start a timeline and record the user impact.
> - Save quick evidence: `kubectl describe pod` and `kubectl logs <pod> --previous`.
> - Check that undoing this rollout is safe (for example, no data format has changed).
> - Predict the result: "after rollback, OOM kills stop and the error ratio returns to normal".
> - Roll back. This restores the Pod template, including the image and memory limit, but not ConfigMap contents or data.
> - Judge recovery by the user-facing SLI, then check for leftover damage and assign follow-ups.
>
> The evidence supports rollback even though you do not yet know whether the new image uses more memory or the new limit was simply too low.

### Novel Transfer Challenge

> [!question] The dashboard is green and nobody has their report  
> A service turns uploaded documents into summary reports. The API accepts an upload, puts a job on a queue and immediately replies "accepted". Separate workers process the queue in arrival order.
>
> The dashboard shows API success at 100%, API p99 at 20 ms, `up = 1` everywhere and low worker CPU. Users say their reports never arrive.
>
> Jobs arrive at 5 per second. Since a change 30 minutes ago, workers finish only 3 per second. The queue was empty before that.
>
> 1. Why is the dashboard misleading?
> 2. How large is the backlog, and about how long will a job arriving now wait?
> 3. Define an SLI and SLO for the user's journey, and name the metrics you would add.
> 4. For your SLO, how fast is the budget burning once jobs miss the deadline?
> 5. How would you respond?

> [!check]- Answer & Why  
> **1. Wrong measurement point.** The API measures only *accepting* the job. The user wants a *finished report*. Low CPU does not prove there is spare capacity: workers may be waiting on a slow dependency, a lock or a rate limit.
>
> **2.** The backlog grows by $5 - 3 = 2$ jobs/s, so after 1,800 s it holds **3,600 jobs**. A new job waits about $3{,}600 / 3 = 1{,}200$ s, or **20 minutes**, if the rates stay the same. Reports are late, and will keep getting later.
>
> **3.** One reasonable choice:
>
> - **SLI:** of accepted jobs whose 2-minute deadline has passed, the share that finished successfully within 2 minutes.
> - **SLO:** at least 99% over 30 days.
> - **Metrics:** counters for jobs reaching their deadline and jobs that met it; a gauge for queue depth; a gauge for the age of the oldest waiting job; a histogram of time from acceptance to completion.
> - **Labels:** job type and outcome are suitable. Job ID and user ID belong in logs and traces. Pass the trace ID along with the queued job, or the trace breaks at the queue.
>
> The trap is measuring only **completed** jobs. A stuck job would never enter the count. If all workers stopped, a completion histogram would receive nothing, and an alert built on it could stay silent.
>
> **4.** Once every job misses the deadline, the error ratio is $100\%$ and $B = 1 / 0.01 = 100$. A full 30-day budget would last $720 / 100 = 7.2$ hours. With these rates, waits pass 2 minutes about 3 minutes after the slowdown starts, although the alert's windows will take longer to cross the threshold.
>
> **5.** Page on missed deadlines and tell users about the delay. Save evidence, then check whether the change from 30 minutes ago can be safely undone. Use worker traces and logs to find where the time goes.
>
> Adding workers helps only if workers are the limit. If a shared dependency is the limit, more workers may make it worse. Predict the result: if capacity rises to 8 jobs/s, the backlog shrinks by 3 jobs/s and clears in about **20 minutes**. Recovery means new jobs meet the deadline again *and* the delayed jobs are accounted for.
