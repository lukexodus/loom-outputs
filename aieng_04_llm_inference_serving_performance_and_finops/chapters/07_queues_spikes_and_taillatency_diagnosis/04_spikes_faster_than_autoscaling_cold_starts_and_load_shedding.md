## Spikes Faster Than Autoscaling: Cold Starts and Load Shedding

### Advance Organizer

In the previous units you sized a fleet for a known peak. This unit covers the period when a spike has arrived and the extra capacity has not.

Three refreshers:

- **Rate limits:** a token bucket holds an allowance that refills at a steady rate, and a request that finds it empty is refused with a retry-after time.
- **Fallback cascades:** an ordered list of backups, ending in a degraded-mode response, keeps a service useful when the first choice fails.
- **Spike sizing:** replicas = peak arrival rate ÷ maximum SLO-compliant rate per replica, rounded up, plus headroom. That calculation assumes the replicas are already running.

**The problem solved here:** how much waiting work piles up while a new replica starts, and which requests should wait, get a simpler answer, or be turned away.

> [!question] Entry Prediction  
> Two replicas can finish at most 10 requests per second together. Traffic jumps from 6 to 22 requests per second and stays there. Three more replicas are requested and become ready 120 seconds after the jump, raising the maximum to 25 per second.
>
> Commit to two numbers. How many requests are waiting when the new replicas become ready? How long after that until the waiting line is gone?

> [!check]- Answer & Why  
> **1,440 waiting.** The line grows by 22 − 10 = 12 requests every second, for 120 seconds.
>
> **480 more seconds (8 minutes).** The new maximum of 25 exceeds arrivals by only 3 per second, and 1,440 ÷ 3 = 480. Adding capacity stops the line growing, but only the *spare* capacity above current arrivals shrinks it.

### Concrete-to-Abstract Model

#### The service

All numbers below are assumed for teaching. In real work, measure your own.

The model has about 8 billion weights stored in 16 bits (2 bytes) each, with 32 layers, 8 key/value heads, and a head dimension of 128.

- **Weights:** $8 \times 10^9 \times 2 = 16$ GB.
- **KV cache per token:** $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes, or 128 KiB.
- **KV cache per request:** planning for 2,000 tokens (1,500 prompt + 500 output) gives 250 MiB.
- **Running limit:** a 16 GiB KV pool holds $16{,}384 \div 250 \approx 65$ requests per replica.

Each request spends about 13 seconds running (500 output tokens × 25 ms, plus the first token). Little's Law, rearranged, gives the completion rate of a full replica:

$$
\mu = \frac{L}{W} = \frac{65}{13} = 5 \text{ requests per second}
$$

So 5 per second is the flat-out maximum. A load sweep shows that only **4 per second** meets the latency SLO.

#### The telemetry

An **autoscaler** is a program that watches a measurement, such as the number of waiting requests, and changes the number of replicas. Here is what the gateway and servers record during the spike.

| Seconds since spike | Arrivals/s | Ready replicas | Starting | Running per replica | Waiting (total) | Queue wait for a new arrival |
| --- | --- | --- | --- | --- | --- | --- |
| −30 | 6 | 2 | 0 | 39 | 0 | about 0 s |
| 30 | 22 | 2 | 3 | 65 | 360 | 36 s |
| 60 | 22 | 2 | 3 | 65 | 720 | 65 s |
| 90 | 22 | 2 | 3 | 65 | 1,080 | 61 s |
| 120 | 22 | 5 | 0 | 65 | 1,440 | 58 s |
| 360 | 22 | 5 | 0 | 65 | 720 | 29 s |
| 600 | 22 | 5 | 0 | below 65 | 0 | about 0 s |

The arithmetic ignores the few seconds needed to fill the free running slots at the start.

#### Why 120 seconds?

A **cold start** is the delay between the moment more capacity is needed and the moment a new replica serves its first request.

```mermaid
flowchart LR
    A["Spike begins<br/>t = 0"] --> B["Autoscaler notices<br/>30 s"]
    B --> C["Fetch and start software<br/>30 s"]
    C --> D["Download 16 GB weights<br/>40 s"]
    D --> E["Load weights into GPU<br/>8 s"]
    E --> F["Warm up<br/>12 s"]
    F --> G["Replica serves<br/>t = 120 s"]
```

| Stage | What happens | How to shorten it |
| --- | --- | --- |
| Notice | The measurement must stay high long enough to be trusted | Shorter window, at the risk of reacting to noise |
| Start software | The **container image** (the packaged server program and its libraries) is fetched and started | Keep the image already on the machine |
| Download | 16 GB ÷ 0.4 GB/s = 40 s | Keep the weights on local disk |
| Load | 16 GB ÷ 2 GB/s = 8 s | Fewer weight bytes or a faster path |
| Warm up | Practice requests complete one-time setup | Prepare reusable setup in advance |

This assumes a free GPU is already waiting. Obtaining a new machine adds another stage.

Footprint arithmetic reappears here: load time is bytes ÷ rate. Using 8-bit weights would halve the download and load stages, saving 24 seconds, but it leaves the other 72 seconds untouched and must still pass your quality gate.

#### The invariant

The **backlog** $B$ is the number of requests that have arrived but not started. With arrival rate $\lambda$, completion capacity $\mu$, and cold-start delay $D$:

$$
B = (\lambda - \mu_{\text{old}}) \times D
$$

$$
\text{drain time} = \frac{B}{\mu_{\text{new}} - \lambda}
$$

These apply when the spike lasts at least $D$ and $\lambda$ is above $\mu_{\text{old}}$. They treat requests as a smooth flow. If $\mu_{\text{new}}$ does not exceed $\lambda$, the line never drains during the spike.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 300" width="100%" role="img" aria-label="Waiting requests over time (svg_diagram)">  
<title>Waiting requests over time: queue everything versus load shedding (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="300" fill="`#ffffff`" />  
<line x1="70" y1="240" x2="630" y2="240" stroke="`#333333`" />  
<line x1="70" y1="240" x2="70" y2="30" stroke="`#333333`" />  
<polyline points="70,240 178,40 610,240" fill="none" stroke="`#b03a2e`" stroke-width="3" />  
<line x1="70" y1="237" x2="610" y2="237" stroke="`#1e7f4f`" stroke-width="3" />  
<line x1="178" y1="40" x2="178" y2="240" stroke="`#555555`" stroke-dasharray="5 4" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="62" y="44" text-anchor="end">1,440</text>  
<text x="62" y="244" text-anchor="end">0</text>  
<text x="70" y="258" text-anchor="middle">0 s</text>  
<text x="178" y="258" text-anchor="middle">120 s</text>  
<text x="610" y="258" text-anchor="middle">600 s</text>  
<text x="190" y="36">3 new replicas ready</text>  
<text x="190" y="72" fill="`#b03a2e`">Rose by 12 per second</text>  
<text x="390" y="124" fill="`#b03a2e`">Drains by only 3 per second</text>  
<text x="240" y="228" fill="`#1e7f4f`">With load shedding: 8 or fewer waiting</text>  
<text x="350" y="285" text-anchor="middle">Seconds since spike began</text>  
<text x="18" y="140" text-anchor="middle" transform="rotate(-90 18 140)">Waiting requests</text>  
</g>  
</svg>

#### Admission control and load shedding

The green line needs a decision made at the door.

- **Admission control** means deciding, when a request arrives, whether it may join the line.
- **Load shedding** means deliberately refusing or dropping some work so the rest can meet its target.

How long should the line be allowed to get? Choose the longest acceptable queue wait, then apply Little's Law to a full line, where requests enter as fast as they leave:

$$
\text{queue cap} = \text{admitted rate} \times \text{longest acceptable wait}
$$

For two replicas admitting 8 per second, with at most 1 second of waiting, the cap is $8 \times 1 = 8$ requests.

A refusal should be fast and useful: return 503 (service overloaded) with a retry-after time. Keep 429 for a caller who has exceeded their own limit.

#### Priority classes

A **priority class** is a label the gateway attaches to each request, based on its workflow. It settles who is served first, who is cut first, and what being cut means.

| Priority | Class | Why | When capacity is short |
| --- | --- | --- | --- |
| 1 | Next step of a running agent task | Failing it can waste the earlier steps | Serve first |
| 2 | Interactive chat | A person is waiting | Degrade if the backup passed its quality gate, otherwise reject |
| 3 | Batch | Deadline is hours away | Hold in a separate queue |

This ordering is a product decision, not a law of serving.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a policy for the 22-per-second spike

The spike contains 4 agent steps, 14 chat requests, and 4 batch requests per second. A smaller model is already loaded on separate hardware, with room for 5 requests per second. It passed the quality gate for chat, but not for agent steps.

**Step 1: Set the primary budget.** Admit $2 \times 4 = 8$ per second. *Why:* use the SLO-compliant rate, not the flat-out 10, because admitted requests must still meet the SLO.

**Step 2: Hold batch.** Send its 4 per second to a separate queue. *Why:* waiting does no harm while its 4-hour deadline is safe.

**Step 3: Serve agent steps.** Give them 4 of the 8 primary places per second. *Why:* they rank first and have no approved backup.

**Step 4: Place chat.** It gets the other 4 primary places and all 5 backup places. *Why:* the backup is warm (already loaded) and approved for chat.

**Step 5: Shed the rest.** $14 - 4 - 5 = 5$ chat requests per second are rejected. *Why:* no acceptable place can serve them in time.

**Step 6: Recompute when replicas become ready.** At 120 seconds, five replicas can serve $5 \times 4 = 20$ per second within the SLO. Agent plus chat is 18, so rejection and degrading stop. Total rejected: $5 \times 120 = 600$.

**Step 7: Check the deferred work.** Only $20 - 18 = 2$ places remain for batch, which arrives at 4 per second. Its line reaches 480 at 120 seconds and grows by 2 per second afterward. If the spike ends at 600 seconds, the line is $480 + 2 \times 480 = 1{,}440$. Even back on two replicas, with 6 per second of normal traffic (including 1 batch), the 2 spare places clear it in 720 seconds. That is well within the deadline.

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Batch?"}
    B -->|Yes| C["Hold in batch queue<br/>Run on spare capacity"]
    B -->|No| D{"Primary budget and queue place free?<br/>Agent steps claim first"}
    D -->|Yes| E["Admit to primary"]
    D -->|No| F{"Backup approved for this class<br/>and has room?"}
    F -->|Yes| G["Degrade to backup model"]
    F -->|No| H["Reject: 503 with retry-after"]
```

Two details keep this policy working:

- **Tell the autoscaler about all demand.** A capped queue hides the spike if the autoscaler watches only waiting requests. Include rejected, degraded, and deferred arrivals.
- **Control retries.** Spread them out with backoff and jitter, within a retry budget. Otherwise rejected requests return together.

Counting requests works here because sizes are assumed similar. With mixed lengths, budget by tokens.

#### Faded practice

> [!question] Complete the policy  
> Weights and software are now cached, so $D = 30 + 5 + 8 + 12 = 55$ seconds. The mix is 6 agent steps, 10 chat, and 6 batch per second. The backup has room for 3 chat requests per second. The primary budget is still 8, rising to 20 when the new replicas are ready.
>
> Already done: queueing everything would build $(22 - 10) \times 55 = 660$ waiting requests. Agent steps take 6 primary places.
>
> You finish: (a) Where does chat go? (b) How many requests are rejected? (c) After 55 seconds, does the batch line shrink?

> [!check]- Answer & Why  
> **(a)** 2 per second to primary, 3 to the backup, and 5 rejected. Only $8 - 6 = 2$ primary places remain after the higher class.
>
> **(b)** $5 \times 55 = 275$. Rejection lasts only until the new capacity is ready.
>
> **(c)** No. Agent plus chat is 16, leaving $20 - 16 = 4$ places, while batch arrives at 6 per second. The line was $6 \times 55 = 330$ and keeps growing by 2 per second. This is acceptable only while its deadline remains achievable. A lowest class that never gets served is said to be **starved**, so monitor the age of its oldest request.

#### Misconception repair 1: "Autoscaling absorbs sudden spikes"

Autoscaling reacts, so some time passes before it helps. During that time, excess arrivals pile up. Caching the image and weights cut the backlog from 1,440 to 660, but did not remove it.

Only capacity that is already warm can take the first seconds of a spike. A spike shorter than $D$ can end before any new replica is ready.

#### Misconception repair 2: "Queueing every request is kinder than rejecting some"

Here are the queue waits for the 2,640 requests arriving in the first 120 seconds when everything is queued first come, first served.

```text
Queue wait   Requests
0–2 s        ▊ 37
2–10 s       ███ 147
10–30 s      ███████ 367
30–60 s      ████████████████████ 990
over 60 s    ██████████████████████ 1,100
```

About 93% wait more than 10 seconds. If clients give up at 10 seconds, those users get no answer.

- If the server is **not told** they left, it spends capacity writing answers nobody reads.
- If cancellation **does** reach the server, requests are still being shed, but only after users have waited 10 seconds.
- If clients retry, arrivals rise further.

The worked policy instead serves 1,560 of 2,160 interactive requests (72%) with at most about 1 second of queueing. It tells the other 600 promptly. Some of the served requests use the smaller model, so this result depends on its quality gate.

Queueing *is* appropriate for work that can tolerate the wait, such as the batch class.

### Exit Check (Production & Transfer)

> [!question] A spike on a coding assistant  
> Three replicas are running. Each can finish 6 requests per second flat out and 5 within the SLO. The model has 70 billion weights at 2 bytes each.
>
> A new replica needs: 20 s to notice, 90 s to obtain a machine, 40 s to start software, a weight download at 1 GB/s, a GPU load at 4 GB/s, and 15 s to warm up. Two new replicas are requested.
>
> For 240 seconds, arrivals are 30 per second: 12 code autocomplete (useless if late, no approved backup), 12 chat (an approved warm backup has room for 6 per second), and 6 batch (due in 8 hours). Afterward, non-batch arrivals fall to 10 per second and batch arrivals stop.
>
> 1. What is $D$, and what happens to the backlog if everything is queued?
> 2. Design the overload policy, including the queue cap for a 0.2 s maximum wait.
> 3. Explain why autoscaling could not protect this spike, and what could.

> [!check]- Answer & Why  
> **1. Cold start and backlog.** Weights are $70 \times 10^9 \times 2 = 140$ GB. So $D = 20 + 90 + 40 + 140 + 35 + 15 = 340$ seconds, longer than the spike.
>
> The backlog peaks at $(30 - 18) \times 240 = 2{,}880$. From 240 to 340 seconds, the old replicas drain 8 per second, leaving $2{,}880 - 800 = 2{,}080$. With five replicas, the drain rate is $30 - 10 = 20$ per second, so it takes 104 more seconds and clears at 444 seconds.
>
> **2. Policy.** The primary budget is $3 \times 5 = 15$ per second.
>
> - Autocomplete gets 12 primary places first, since lateness makes it worthless and it has no backup.
> - Chat gets 3 primary places and 6 backup places. The other 3 per second are rejected, 720 in total.
> - Batch is held, reaching $6 \times 240 = 1{,}440$ requests. With $15 - 10 = 5$ spare places afterward, it clears in 288 seconds.
> - The queue cap is $15 \times 0.2 = 3$ requests.
>
> **3. Cause.** New replicas arrive 100 seconds after the spike ends, so they can help only with leftover work. Admission control protects the requests that are accepted. Serving all 30 per second on the primary within the SLO would need $30 \div 5 = 6$ warm replicas, which is three extra that may sit idle much of the time. A predictable spike could instead be handled by starting replicas more than 340 seconds beforehand.

### Retention Anchors

**Core primitives**

- **Cold start:** the sum of every stage from noticing demand to serving.
- **Admission control:** the decision at the door.
- **Load shedding:** refusing some work to protect the rest.
- **Priority class:** who goes first, who is cut first, and how.

**Causal edges**

- Arrivals above capacity, multiplied by delay, create backlog.
- Only spare capacity above current arrivals drains it.
- A longer line means a longer wait, so cap the line from the wait you can accept.
- Rejection can protect goodput (requests served within target).
- A capped queue can hide demand from the autoscaler.

**Boundary conditions**

- The backlog formulas are smooth-flow estimates. Uneven arrivals can form queues even below capacity.
- A backup helps only if it is warm, has room, and passed the quality gate.
- Holding work is safe only while its deadline can still be met.
- Faster cold starts shrink the exposed period; they do not replace warm headroom.
