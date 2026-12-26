## Trace 4: The Bad Canary

### Advance Organizer

In the domain map, this trace covers **failures that arrive with a change you made yourself**. The problem it solves is how to notice that a new version is hurting people while the service as a whole still looks fine.

Two refreshers:

- **Expand/contract (ch00.it05):** you add the new database shape, fill it with data, and remove the old shape last, so old and new code can run side by side.
- **One checkout request (ch01.it01):** a single request passes through several services and steps, and each one is a place where it can fail.

This trace is a reliability fault, not a security incident. Nobody is attacking anything, and the team shipped a mistake.

Three terms carry this unit:

- **Deployment as a change event.** A *deployment* puts a different version of the code into service. Treat it as a dated fact: what changed, where, and at what time.
- **Canary instance.** One instance (sometimes a few) that runs the new version first, on real requests, while the rest stay on the old version.
- **Aggregate hiding a failing subset.** An *aggregate* is one number computed over everything. It can look acceptable while one part of what it covers is failing badly.

The canary is named after the birds miners carried to warn of bad air. The comparison holds because a small, exposed member meets the danger first. It breaks because a bird collapses where everyone can see it, while a canary instance can fail requests and still look normal until you count its failures separately.

> [!question] Entry Prediction  
> A checkout service has 20 instances. A **load balancer** (the component that hands each incoming request to one instance) splits requests evenly among them.
>
> At 14:00, version v2.8 is deployed to 1 instance. The other 19 stay on v2.7. At 14:10 the screen shows:
>
> - Target: 99% of requests succeed
> - Actual, all instances, last 5 minutes: **99.21%**
> - Readiness checks: **20 of 20 passing**
>
> Would you put v2.8 on the other 19? Commit to *yes*, *no*, or *cannot tell*. Then estimate the highest failure percentage v2.8 could have while the screen shows these numbers.

> [!check]- Answer & Why  
> **Cannot tell.** The service-wide failure ratio is $0.79\%$, and the canary handles only $5\%$ of requests. Even if every failure came from the canary, its failure ratio would be $0.79 / 0.05 = 15.8\%$. So v2.8 could be failing anywhere from none of its requests to about one in six, and the screen would read the same.
>
> Readiness does not settle it either. It tells you the instance answers its readiness check, not that it handles checkouts correctly.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the log lines

A **log line** is one line of text a program writes to record something that happened. Here each instance writes one per request. The columns are time, instance, version, request, payment type, status code, and duration.

A **status code** is the number in a response that says how it went: `200` means success, and `500` means the server failed.

```text
14:05:01  checkout-07  v2.7  POST /checkout  card       200  182 ms
14:05:01  checkout-20  v2.8  POST /checkout  card       200  176 ms
14:05:02  checkout-20  v2.8  POST /checkout  gift-card  500   41 ms
14:05:02  checkout-03  v2.7  POST /checkout  gift-card  200  190 ms
14:05:03  checkout-11  v2.7  POST /checkout  card       200  171 ms
14:05:04  checkout-20  v2.8  POST /checkout  gift-card  500   39 ms
```

Six lines can raise a suspicion, but they cannot give you a rate. For that you count every line in the same stretch of time, keeping **one tally per version**.

#### Representational: two tallies and one total

From 14:05 to 14:10 the service handled 20,000 requests.

```mermaid
flowchart LR
    R["20,000 requests in 5 minutes"] --> LB["Load balancer"]
    LB -->|"19,000"| OLD["19 instances on v2.7<br/>38 failed = 0.20%"]
    LB -->|"1,000"| NEW["1 canary instance on v2.8<br/>120 failed = 12%"]
    OLD --> ALL["All instances together<br/>158 failed of 20,000 = 0.79%"]
    NEW --> ALL
    ALL --> Q["Alert set at 1% stays quiet"]
```

| Who | Requests | Failed | Failure ratio | Burn rate (99% target) |
| --- | --- | --- | --- | --- |
| v2.7 | 19,000 | 38 | 0.20% | 0.2 |
| v2.8 (canary) | 1,000 | 120 | **12%** | **12** |
| Everything | 20,000 | 158 | 0.79% | 0.79 |

The canary fails 60 times as often as the old version. The total stays under 1% because 19,000 mostly successful requests dilute 120 failures.

#### Abstract: the invariant

Let $f$ be the share of requests the new version handles, $e_{\text{new}}$ its failure ratio, and $e_{\text{old}}$ the old version's failure ratio. The service-wide ratio $E$ is a **weighted average**, meaning each version counts in proportion to its traffic:

$$
E = f \cdot e_{\text{new}} + (1-f) \cdot e_{\text{old}}
$$

Here that is $0.05 \times 12\% + 0.95 \times 0.2\% = 0.79\%$.

**The rule:** judge a new version by *its own* failures divided by *its own* requests, and compare that with the old version *over the same minutes*. When $f$ is small, $E$ is mostly a statement about the old version.

### First-Principles Mechanism & Misconceptions

#### How much can the total hide?

Suppose an alert fires when $E$ goes above a limit $L$. Set $E = L$ and rearrange to find the worst canary that stays unnoticed:

$$
e_{\text{new, max}} = \frac{L - (1-f)\cdot e_{\text{old}}}{f}
$$

With $L = 1\%$ and $e_{\text{old}} = 0.2\%$:

| Canary share $f$ | Canary can fail this much without an alert |
| --- | --- |
| 1% | 80.2% |
| 5% | 16.2% |
| 25% | 3.4% |
| 50% | 1.8% |

This is the trade-off at the heart of canaries. A smaller share exposes fewer users to a bad version, and it also makes that version easier to hide inside the total. The answer is to keep the canary small **and** read its numbers separately.

#### Why the deployment time matters

"v2.8 went to checkout-20 at 14:00" tells you which instance to split out and which minutes to compare. Timing makes the deployment a suspect, but it does not convict it, because other things can also happen at 14:00. The side-by-side comparison of versions in the same minutes carries much more weight, since both versions face the same traffic and the same surrounding services. Also check that the canary is not different in some other way, such as running on a different kind of machine.

#### Why these requests fail

The log lines show *which* requests fail, not *why*. Reading the v2.8 change shows the reason. It reads gift-card balances from a new database column. The expand step added that column, but the backfill had not finished, so older gift cards have an empty value there. The code cannot handle the empty value and returns `500`. In the expand/contract order, reads should move to the new column only after the backfill is complete.

#### Misconception 1: "The overall error rate is healthy, so the new version is healthy"

> [!question] Predict  
> The team sees 99.21% success and deploys v2.8 to all 20 instances. Customers and traffic stay the same. What happens to the service-wide failure ratio, and how long would a full 30-day error budget last?

> [!check]- Answer & Why  
> **Refute:** the failure ratio climbs from 0.79% to about **12%**, because $f$ is now 1 and $E = e_{\text{new}}$. The burn rate is $12\% / 1\% = 12$, so a full 30-day budget would be gone in $30 / 12 = 2.5$ days.
>
> **Repair:** a healthy total during a canary says the *combined traffic* is within the limit. To learn about v2.8, compute v2.8's ratio on its own.

#### Misconception 2: "It passed readiness, so the release is good"

A typical readiness check asks whether the process has started and can reach its database. A failed check means "stop sending traffic here."

> [!question] Predict  
> checkout-20 passes this check every time. Would you expect the check to start failing while gift-card payments return `500`?

> [!check]- Answer & Why  
> **Refute:** no. The check never makes a gift-card payment. The process is running and the database is reachable, so it passes truthfully. Nothing crashes either, so a liveness check has no reason to cause a restart.
>
> **Repair:** readiness answers "should this instance receive traffic at all?" Whether the release is good is answered by how real requests turn out on that version. A deeper check might cover gift cards, but only if someone thought of that case in advance.

#### Worked example: from alert-free screen to decision

The file `checkout.log` holds every line from all instances for 14:05 to 14:10, in the format shown above. This program builds the tallies:

```python
total = {}
failed = {}

for line in open("checkout.log"):
    parts = line.split()
    version = parts[2]
    status = int(parts[6])
    total[version] = total.get(version, 0) + 1
    if status >= 500:
        failed[version] = failed.get(version, 0) + 1

for version in total:
    bad = failed.get(version, 0)
    print(version, bad, "of", total[version], f"{100 * bad / total[version]:.2f}%")
```

```text
v2.7 38 of 19000 0.20%
v2.8 120 of 1000 12.00%
```

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Write down the change: 14:00, v2.8, checkout-20 | It tells you what to compare and from when |
| 2 | Choose 14:05 to 14:10 for both versions | Same minutes means same conditions; starting a little late skips startup effects |
| 3 | Count requests and failures per version | A ratio needs its own top and bottom numbers |
| 4 | Compare: 12% against 0.2% | The old version shows what "normal" looks like right now |
| 5 | Check the total: $(120 + 38) / 20000 = 0.79\%$ | The screen was accurate; it answered a different question |
| 6 | Stop the rollout and **roll back** (return checkout-20 to v2.7) | This ends the harm before you finish explaining it |
| 7 | Tally the canary by payment type: gift-card 120 of 120 failed, card 0 of 880 | This narrows down where in the code to look |

Rolling back is safe here because the contract step has not run, so the old column that v2.7 reads still exists. A rollback is also a change event, so record its time and confirm that the failures stop.

#### Faded example: you finish it

A search service has 50 instances with an even split. One canary runs v5.2 and the rest run v5.1. The target is 99.5% success. These are 10 minutes of totals after the deployment.

| Who | Requests | Failed | Failure ratio | Burn rate |
| --- | --- | --- | --- | --- |
| v5.1 | 98,000 | 196 | 0.2% | 0.4 |
| v5.2 (canary) | 2,000 | 180 | ? | ? |
| Everything | ? | ? | ? | ? |

> [!question] Complete the diagnosis
>
> 1. Fill in the blanks.
> 2. Would an alert at a 0.5% service-wide failure ratio fire?
> 3. What is the highest canary failure ratio that alert could miss?
> 4. What do you do, and how long would a full 30-day budget last if v5.2 went everywhere?

> [!check]- Answer & Why
>
> 1. Canary: $180 / 2000 = 9\%$, burn rate $9 / 0.5 = 18$. Everything: $376 / 100000 = 0.376\%$, burn rate $0.752$.
> 2. **No.** $0.376\%$ is below $0.5\%$, because the canary is only $2\%$ of traffic.
> 3. $(0.5\% - 0.98 \times 0.2\%) / 0.02 = 15.2\%$. The observed 9% fits comfortably under that.
> 4. Stop and roll back. At a burn rate of 18, the budget lasts $30 / 18 \approx 1.7$ days, or 40 hours.

### Contrasting Cases

In each case a canary takes 5% of requests.

| Case | Service-wide view | Split by version | Reading |
| --- | --- | --- | --- |
| **A: hidden errors** | 0.79% failures, under the 1% limit | Old 0.2%, new 12% | The new version is bad. Roll back. |
| **B: hidden slowness** | p95 latency barely moves | Old p95 220 ms, new p95 1,400 ms; all `200` | Also a bad canary. Success counts alone miss it. |
| **C: non-example** | 4.2% failures, alert firing | Old 4.2%, new 4.3% | No failing subset by version. Look at what both share, such as a slow payment provider. |
| **D: too little data** | Normal | New: 1 failure in 12 requests | 8.3% looks alarming, but it is one event. Collect more before judging. |

Three boundaries follow from these:

- **Similar ratios do not fully clear a deployment.** Versions share things such as the database, so a new version can harm the old one too.
- **No requests means no evidence.** A canary that received nothing has not shown that it is healthy.
- **Version is only one way to form a subset.** A total can also hide one payment type or one instance that is failing.

Case B also warns about failures that are fast. In the log excerpt, the `500` responses took about 40 ms against about 180 ms for successes, so a failing version can even appear quicker.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how one version can fail 12% of its requests while the service-wide ratio stays under 1% and every readiness check passes.

> [!check]- Answer & Why  
> The service-wide ratio is a weighted average. A version handling 5% of requests contributes only 5% of its failure ratio to the total ($0.6$ of the $0.79$ percentage points). Readiness checks only what it was written to check, here that the process is up and the database reachable, so it never exercises the failing request.

> [!question] 2. Discrimination  
> A new version takes 10% of traffic. Which reading shows a failing subset hidden inside an acceptable total, with a limit of 1%?
>
> - **X:** total 3%, old 3%, new 3.1%
> - **Y:** total 0.6%, old 0.1%, new 5.1%
> - **Z:** total 0.6%, old 0.6%, new 0.6%

> [!check]- Answer & Why  
> **Y.** The total is under the limit, yet the new version fails 51 times as often as the old one. X is a visible problem affecting both versions alike. Z has the same total as Y but no difference between versions, which is why the total alone cannot separate them.

> [!question] 3. Novel transfer  
> Eight workers take image-resizing jobs from one queue. One worker gets the new version. An alert fires above 5% failed jobs. Over 10 minutes:
>
> - Seven old workers: 7,000 jobs, 14 failed
> - One new worker: 2,000 jobs, 360 failed
>
> A teammate says: "We're under 5%, and it's one worker in eight, so it only does 12.5% of the work." What is wrong?

> [!check]- Answer & Why  
> The total is $374 / 9000 \approx 4.2\%$, under the alert, but the new worker fails $360 / 2000 = 18\%$ against $0.2\%$ for the others.
>
> The share claim is wrong too. The new worker did $2000 / 9000 \approx 22\%$ of the jobs. With a queue, each worker takes the next job when it is free, so no load balancer enforces an even split. A likely explanation is that failing jobs end early, which frees the worker to take more. **Measure $f$ from the counts rather than assuming it from the number of instances.**

> [!question] 4. Spiral link: budgets and schema changes  
> In the checkout trace, a teammate had scheduled the contract step (dropping the old gift-card column) for 14:15. It is now 14:10. Should it run? Also state the canary's burn rate and the service-wide burn rate.

> [!check]- Answer & Why  
> **Do not run it.** The 19 instances on v2.7 still read the old column, so dropping it would break their gift-card payments and remove your safe rollback path. Contract comes only after no running code, including any version you might roll back to, needs the old shape.
>
> Canary burn rate: $12\% / 1\% = 12$. Service-wide: $0.79\% / 1\% = 0.79$. The second number looks sustainable only because the bad version has so little traffic.

### Retention Anchors

**Primitives**

- **Deployment as a change event:** what changed, where, and when.
- **Canary instance:** the new version on a small share of real requests.
- **Hidden failing subset:** $E = f \cdot e_{\text{new}} + (1-f) \cdot e_{\text{old}}$.

**Causal edges**

- Small $f$ → canary failures barely move $E$ → an alert on $E$ can stay quiet.
- Readiness check skips a code path → the instance stays in traffic while that path fails.
- Per-version counts over the same minutes → the difference becomes visible → stop and roll back.
- Contract step run too early → old code loses what it reads → rollback is no longer safe.

**Refuted**

- ~~A healthy overall error rate proves the new version is healthy.~~ It describes the mixture, mostly the old version.
- ~~Passing readiness means the release is good.~~ It means the instance passed that one check.
