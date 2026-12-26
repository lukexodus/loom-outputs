## RED: Rate, Errors and Duration

### Advance Organizer

In Chapter 1 you saw that one checkout click crosses several services, and any of them can fail or stall. In the previous unit you stored request durations in **histograms** (counts of requests per time range), which you can add across instances but whose percentiles you must never average.

This unit answers the first question of an incident: **users say it is slow or broken, so which service should you look at first?**

The **RED method** asks the same three questions about every service:

| Letter | Signal | Question |
| --- | --- | --- |
| **R** | Request rate | How many requests per second is this service receiving? |
| **E** | Errors, as an **error ratio** | What fraction of them fail? |
| **D** | **Duration, split by success and failure** | How long do the successful ones take, and how long do the failed ones take? |

Some terms used throughout:

- A **dashboard** is a page of graphs, and a **panel** is one graph on it.
- A **hop** is one service calling the next.
- **Upstream** means toward the user (the caller). **Downstream** means away from the user (the one being called).

RED describes **requests**, which is what users experience. The next unit turns to the resources that serve those requests.

> [!question] Entry Prediction  
> A Payment service has one latency panel covering all requests together. At 14:05 its p50 (the middle value) drops from 205 ms to 5 ms. The request rate does not change.
>
> A teammate says, "Payment just got 40 times faster." Write down what you think happened and one number you would check.

> [!check]- Answer & Why  
> A likely explanation is that **more than half of the requests started failing almost immediately**. Refusing a request is much quicker than doing the work. Once most requests are 5 ms refusals, the middle value of the sorted list is a refusal.
>
> Check the error ratio, then the duration of successful requests alone. A real speed-up is also possible, but this panel cannot tell the two apart.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, raw requests

Here is everything a Payment instance finished during one second:

| Request | Outcome | Duration |
| --- | --- | --- |
| 1 | success | 180 ms |
| 2 | success | 200 ms |
| 3 | **failure** | 2000 ms |
| 4 | success | 190 ms |
| 5 | success | 240 ms |

You can read all three signals by hand:

- **Rate:** 5 requests in 1 second is 5 requests per second.
- **Error ratio:** 1 failure out of 5 is 20%.
- **Duration:** successes took 180 to 240 ms. The failure took 2000 ms, which looks like something gave up after a time limit.

#### Step 2: Representational, counters and histograms

A real service cannot keep a hand-written list, so it updates a counter and a histogram as each request ends. Each carries a metric label, `outcome`, with the value `success` or `failure`.

```text
function handle_with_red(request):
    start = now()
    outcome = "failure"            # assume failure until shown otherwise
    try:
        response = handle(request)
        if not is_server_failure(response):
            outcome = "success"
        return response
    finally:                       # runs even if handle() threw an exception
        requests_total[outcome] += 1
        duration_histogram[outcome].record(now() - start)
```

**What counts as a failure?** Count the cases where the service did not do its job: an exception, a timeout, or a server error response (in web terms, a status code such as 500 or 503). A correct "your card was declined" is a successful request, because the service worked and the answer was no.

#### Worked Example 1: from readings to RED

Payment's counters and histograms are read at 14:00 and again at 14:01. The numbers below are the **increases** between the two readings.

| Duration at most | 0.01 s | 0.1 s | 0.25 s | 0.5 s | 1 s | any |
| --- | --- | --- | --- | --- | --- | --- |
| Successes (cumulative) | 0 | 540 | 4320 | 5130 | 5346 | 5400 |
| Failures (cumulative) | 600 | 600 | 600 | 600 | 600 | 600 |

**1. Rate.** Count every request, because failures are still demand on the service.

$$
\frac{5400 + 600}{60 \text{ s}} = 100 \text{ requests per second}
$$

**2. Error ratio.** Divide failures by all requests in the same time window.

$$
\frac{600}{6000} = 10\%
$$

A ratio stays comparable when traffic changes. Ten failures per second is severe at 20 requests per second and minor at 20,000. With a 99.9% success target, the burn rate is $0.10 / 0.001 = 100$, so the error budget is being spent 100 times faster than allowed.

**3. Success duration.** p50 is position $0.50 \times 5400 = 2700$, which falls in the 0.1 to 0.25 s bucket. p99 is position $0.99 \times 5400 = 5346$, which falls in the 0.5 to 1 s bucket.

**4. Failure duration.** All 600 failures finished within 0.01 s. They are being rejected almost at once, which points away from "something timed out".

**Why split?** If you add the two rows together, p50 (position 3000) and p99 (position 5940) stay in the same buckets as before. The combined duration panel would hide the fact that one request in ten is failing in a completely different way.

#### Step 3: Abstract rule

For each service, over one time window from $t_1$ to $t_2$:

$$
\text{request rate} = \frac{\Delta \text{successes} + \Delta \text{failures}}{t_2 - t_1}
$$

$$
\text{error ratio} = \frac{\Delta \text{failures}}{\Delta \text{successes} + \Delta \text{failures}}
$$

$$
\text{duration} = \text{percentiles of successes, and separately of failures}
$$

Here $\Delta$ means "the increase during the window".

#### Worked Example 2: reading a chain

In this chain, each service normally calls the next one once per request.

```mermaid
flowchart LR
    U([User]) --> G["Gateway<br/>ok p99 450 to 1900 ms<br/>errors 2%"]
    G --> C["Checkout<br/>ok p99 400 to 1850 ms<br/>errors 2%"]
    C --> P["Payment<br/>ok p99 300 to 1750 ms<br/>errors 2%<br/>SUSPECT"]
    P --> L["Ledger<br/>ok p99 100 to 105 ms<br/>errors 0.1%"]
```

| Service | Rate (req/s) | Error ratio | Success p99: before → now | Failure p99 now |
| --- | --- | --- | --- | --- |
| Gateway | 100 | 2% | 450 → 1900 ms | 2100 ms |
| Checkout | 100 | 2% | 400 → 1850 ms | 2050 ms |
| Payment | 100 | 2% | 300 → 1750 ms | 2000 ms |
| Ledger | 100 | 0.1% | 100 → 105 ms | too few to judge |

1. **Start at the user.** The Gateway is slower and failing more, so the complaint is real.
2. **Walk downstream.** Checkout rose by a similar amount, and so did Payment. Keep going while the next hop shows the rise.
3. **Stop where the rise stops.** Ledger is essentially unchanged. Payment is the deepest slow hop.
4. **Compare rates.** All are 100, so there is no sign of extra calls such as retries.
5. **State a hypothesis.** "The slowness starts in Payment." The Gateway and Checkout panels show the **symptom**.
6. **Name what would disprove it.** Filter Payment's wide events by duration. If the slow ones spend their time waiting on calls to Ledger, while Ledger reports being fast, look at the path between the two.

RED metrics tell you **where to look**. Events tell you **what happened** to particular requests.

### First-Principles Mechanism & Misconceptions

#### Why slowness travels upstream

A caller's clock keeps running while it waits for an answer. If Payment takes 1.5 s longer, Checkout's request also takes longer, and so does the Gateway's. This is why several panels turn bad together, and why the loudest one (usually nearest the user) is often not the source.

Do not subtract one hop's p99 from another's and call the difference that hop's own time. The two p99 values may come from different requests.

#### Why rate belongs in the picture

In a chain with one normal call per request, compare neighbouring rates:

$$
\text{calls per request} = \frac{\text{downstream request rate}}{\text{upstream request rate}}
$$

- **About 1:** normal.
- **Above 1:** something is sending extra calls. Client retries are a prime suspect, and retries amplify load.
- **Below 1:** some requests end before reaching the downstream service.

This comparison is only valid if the downstream service has no other callers, or if you count only calls from this one.

#### Misconception: "Errors are fast, so falling latency is good news"

> [!question] Predict  
> Ten requests **before**, in ms: 180, 190, 195, 200, 205, 210, 220, 240, 300, 400.
>
> Ten requests **during** an incident: six failures at 5 ms each, and four successes at 210, 260, 900 and 1400 ms.
>
> Find the all-request p50 before and during. Then find the success-only p50 during. (For p50, take the value at position $0.5 \times n$ in the sorted list.)

> [!check]- Answer & Why
>
| View | Sorted list | p50 |
| --- | --- | --- |
| Before | 180, 190, 195, 200, **205**, ... | 205 ms |
| During, all requests | 5, 5, 5, 5, **5**, 5, 210, 260, 900, 1400 | 5 ms |
| During, successes only | 210, **260**, 900, 1400 | 260 ms |
>
> **Refute:** the combined p50 improved about 40-fold, yet 60% of users got an error and the others waited longer.
>
> **Repair:** latency is only good news when it is the latency of **work that got done**. Read the error ratio beside success duration, and keep failure duration separate.

The split also protects you in the other direction. Failures that hit a 3-second timeout can push the all-request p99 to 3 seconds while every successful request is as fast as usual.

Failure duration is still useful as a clue:

- **Very short** suggests an early rejection, such as a refused connection or a failed input check.
- **Close to a configured time limit** suggests waiting until something gave up.

#### Boundary conditions: what RED can miss

- **Requests that never finish.** The code above counts a request when it ends. A hung request is not counted, so every downstream call needs a timeout.
- **Killed processes.** If a process is killed for exceeding its memory limit, its unfinished requests are never recorded. The caller's panel may show errors that the callee's panel does not.
- **Caller and callee disagree.** A caller may time out and record a failure, while the callee finishes later and records a slow success.
- **Silent failures.** A wrong answer returned as a success looks healthy.
- **Few failures.** A percentile built from a handful of requests jumps around and deserves little trust.

### Contrasting Cases

All three cases describe one service whose normal success p99 is 300 ms.

|  | A: fast failures | B: slow failures | C: slow successes |
| --- | --- | --- | --- |
| Error ratio | 60% | 5% | unchanged |
| Success p99 | 300 ms | 300 ms | 2500 ms |
| Failure p99 | 4 ms | 3000 ms | too few to judge |
| All-request view | p50 **falls** | p99 jumps to about 3000 ms | p99 rises |
| Reasonable first suspicion | early rejection | a time limit being hit | slower work here or downstream |

A and B are both "errors", but they call for different searches. B and C can show similar all-request p99 values, but in C users eventually get their result.

**Non-example:** a panel showing that a process is using 700 MB of memory. It may help explain a problem, but it describes the process, not the requests. It is not a RED signal.

#### Faded Example: a chain with a twist

Catalog calls Price with a 500 ms timeout and makes up to 3 attempts in total. The other hops do not retry. Price has no other callers.

| Service | Rate (req/s) | Error ratio | Success p99: before → now | Failure p99 now |
| --- | --- | --- | --- | --- |
| Gateway | 200 | 8.2% | 500 → 1300 ms | 1650 ms |
| Search | 200 | 8.1% | 450 → 1250 ms | 1600 ms |
| Catalog | 200 | 8% | 200 → 1150 ms | 1520 ms |
| Price | 320 | 0.2% | 80 → 1200 ms | too few to judge |

**Step 1 (done for you).** The Gateway is slower and failing more. Search shows nearly the same pattern, so keep walking downstream.

> [!question] Step 2  
> Which is the deepest hop whose duration rose?

> [!check]- Answer & Why  
> **Price.** Its success p99 rose from 80 to 1200 ms. It is the end of this chain, and the hops above it wait for it.

> [!question] Step 3  
> How many calls does Price receive per Catalog request? What does this add to your hypothesis?

> [!check]- Answer & Why  
> $320 / 200 = 1.6$ calls per request. Catalog is retrying, which gives Price 60% more requests than before.
>
> Label the retries as an **amplifier**. They may be feeding the slowness in a loop: slow responses cause timeouts, timeouts cause retries, and retries add load. The **trigger** that first made Price slow is not visible in this table.

> [!question] Step 4  
> Price reports 0.2% errors, but Catalog reports 8%. Is one of them wrong? And why are Catalog's failures about 1500 ms long?

> [!check]- Answer & Why  
> Neither is wrong. They measure from different sides. Catalog stops waiting at 500 ms, but Price may keep working and record a success at 1200 ms, for an answer nobody is waiting for.
>
> A Catalog request fails after three timed-out attempts, and $3 \times 500 = 1500$ ms. **Check both sides of a hop.**

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a service's all-request p50 fall while its users are worse off? Why does the error ratio divide by total requests?

> [!check]- Answer & Why  
> Fast failures enter the same sorted list as successes. If there are enough of them, the middle position lands on a failure.
>
> Dividing by total requests turns a count into a share of demand, so it stays comparable across traffic levels and can be checked against a success target.

> [!question] 2. Discrimination  
> Two services each show an all-request p99 of 3000 ms, up from 300 ms. What would you look at to tell "successful work is slow" apart from "some requests are timing out"?

> [!check]- Answer & Why  
> Look at success p99, failure p99 and error ratio.
>
> If success p99 is about 3000 ms, completed work is slow. If success p99 is still about 300 ms, while the error ratio is up and failures take about 3000 ms, then timeouts are filling the slow end. Both can happen at once, and only the split shows each part.

> [!question] 3. Novel transfer  
> An image upload passes through **Upload API → Thumbnailer → Image Store**, with one normal call per hop. Normally every rate is 50 req/s, error ratios are 0.1%, and success p99 values are 600, 500 and 100 ms.
>
| Service | Rate (req/s) | Error ratio | Success p99 | Failure p99 |
| --- | --- | --- | --- | --- |
| Upload API | 50 | 30% | 2600 ms | 8 ms |
| Thumbnailer | 35 | 0.1% | 2500 ms | too few |
| Image Store | 35 | 0.1% | 2400 ms | too few |
>
> Where does the slowness come from? Where do the errors come from?

> [!check]- Answer & Why  
> **Slowness:** suspect Image Store. It is the deepest hop whose duration rose, and the two above it inherit the wait.
>
> **Errors:** suspect the Upload API itself. Its failures take only 8 ms, and Thumbnailer receives $35 / 50 = 70\%$ as many requests. The missing 30% matches the error ratio, so those requests appear to be rejected before the next call.
>
> These may be **two separate problems**. Trace errors and slowness through the chain independently. Events for the failed requests and for the slow Image Store requests would test each hypothesis.

> [!question] 4. Spiral link: Chapter 1, Trace 5  
> Checkout's success p99 rose from 400 to 1800 ms. Payment, the only service it calls, is unchanged at 300 ms. Their rates match. What do you conclude, and how does this connect to the unaccounted gap in Trace 5?

> [!check]- Answer & Why  
> The extra time is not showing up in Payment's handling of requests. It could be in Checkout's own work, or in the path between Checkout and Payment, before Payment starts its clock or after it stops.
>
> RED cannot choose between these. As in Trace 5, **time that no record explains is not zero time**. Compare timed records for the same request ID: when Checkout started and finished the call, and when Payment started and finished handling it. A missing record is a gap to investigate, not proof of where the fault lies.

### Retention Anchors

**Primitives**

- **Request rate:** all requests received per second.
- **Error ratio:** failures divided by all requests, in the same window.
- **Duration split:** success percentiles and failure percentiles, kept apart.

**Causal edges**

- Downstream slows → callers wait → upstream durations rise.
- Caller retries → downstream rate exceeds upstream rate → load is amplified.
- Early rejection → downstream rate may fall, and failure duration is short.
- Timeout → failure duration sits near the limit, and the callee may still record success.

**Reading order:** start at the user → walk downstream → stop at the deepest hop that rose → compare rates → state what would disprove your suspicion → check events.

**Refuted:** "Fast errors lower latency, so they are good news." Speed only helps the user when the request succeeds.
