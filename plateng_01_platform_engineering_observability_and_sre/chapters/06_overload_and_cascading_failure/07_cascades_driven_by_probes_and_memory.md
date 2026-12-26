## Cascades Driven by Probes and Memory

### Advance Organizer

You have seen retries make a service fail by **adding load**. This unit covers the other side of the fraction: the load stays the same, but the **capacity to carry it shrinks**.

$$
\text{load on each instance} = \frac{\text{total arriving load}}{\text{instances still serving}}
$$

A retry storm grows the top number. A probe restart or a memory kill shrinks the bottom one. Either way, each instance gets more work.

Three refreshers:

- **Probe contracts:** a liveness failure restarts an instance, while a readiness failure only stops new traffic to it.
- **The memory-pressure loop:** every unfinished request holds memory, and a process that exceeds its memory limit is killed and restarted, possibly over and over.
- **Load shedding:** rejecting excess work lets a busy instance keep finishing useful work instead of building an ever-longer backlog.

> [!question] Entry Prediction  
> Five identical instances can each finish 100 requests per second (req/s), and 420 req/s are arriving. One instance's machine fails. A liveness probe restarts any instance that does not answer within 1 second, three times in a row. A restart takes 60 seconds.
>
> About 55 seconds after the failure, how many of the other four are serving: four, three, or none? Write down your answer and one reason.

> [!check]- Answer & Why  
> **None**, under the assumptions traced below. Four instances can finish 400 req/s, but 420 are arriving. All four fall behind together, their probe answers get slow, and the platform restarts them.

### Intuition to Formalism (Concreteness Fading)

#### Worked trace 1: probes shrink the pool

**Assumptions:**

- Traffic is split evenly among serving instances.
- Clients do not retry.
- The health endpoint waits in the same queue as real requests.
- The probe runs every 10 s, with a 1 s timeout and a failure threshold of 3.
- A restarting instance receives no traffic.

**Step 1: find each survivor's share.** Instance A is lost. B, C, D and E now get $420/4 = 105$ req/s each.

**Step 2: compare the share with capacity.** Each finishes only 100 req/s, so 5 requests per second pile up on each one. This waiting pile is the **backlog**.

**Step 3: find when the probe starts failing.** A probe arriving behind 100 waiting requests waits $100/100 = 1$ s. At 5 extra requests per second, the backlog reaches 100 after 20 s.

**Step 4: apply the threshold.** Three failed probes take another 20 to 30 s. Probe clocks are not aligned, so the restarts happen a few seconds apart.

| Time | Event | Serving | Load on each (req/s) | Backlog growth on each (req/s) |
| --- | --- | --- | --- | --- |
| 0 s | A's machine fails | B C D E | 105 | 5 |
| 20 s | Probes begin timing out | B C D E | 105 | 5 |
| 42 s | B restarted | C D E | 140 | 40 |
| 45 s | C restarted | D E | 210 | 110 |
| 47 s | D restarted | E | 420 | 320 |
| 49 s | E restarted | none | all requests fail | none |

**Step 5: follow the returns.** B is back at about 102 s, followed by C, D and E. Even with all four back, each gets 105 req/s, so they fall behind again. While A is missing, the restarts repeat.

This is a **shrinking-capacity spiral**: losing capacity overloads the survivors, and the overload removes more capacity.

#### Worked trace 2: in-flight work grows until OOM

**In-flight work** means requests that have arrived but not finished. Little's law gives its size: arrival rate × time in system. Each in-flight request holds memory, so **slower requests mean more memory, even at the same request rate**.

**Setup:**

- Three instances each receive 100 req/s, with a memory limit of 1,000 MB.
- Each in-flight request holds 2 MB.
- B and C use 400 MB before any requests. A uses 560 MB because it holds a larger local cache.
- A downstream service slows, so time in system rises from 0.2 s to 2.5 s.
- For simplicity, the few fast requests already in progress are ignored.

No request can finish during the first 2.5 s, so each instance gains $100 \times 2 = 200$ MB per second.

| Time | A | B and C (each) | Why |
| --- | --- | --- | --- |
| 0 s | 560 MB | 400 MB | Downstream slows |
| 2.2 s | 1,000 MB, **OOM-killed** | 840 MB | A started with less spare memory |
| 2.5 s | gone | 930 MB | Since 2.2 s, B and C receive 150 req/s each |
| 3.2 s | gone | 1,000 MB, **OOM-killed** | 150 arrive and only 100 finish each second |

After 2.5 s, the requests finishing are those accepted 2.5 s earlier, at the old rate of 100 per second. In-flight work therefore still climbs by 50 requests (100 MB) per second.

**The counterfactual matters.** If A had also started at 400 MB, all three would have levelled off at 900 MB: slow, but alive. A's death is what pushes B and C over.

The restarts do not rescue the pool. The first instance back could face all 300 req/s alone, gaining 600 MB per second, and reach its limit in about 1 s.

CPU may stay low throughout, because a request waiting on another service holds memory while doing almost no computing.

#### Worked trace 3: one probe question ejects everyone

Four `orders-api` instances serve two kinds of request:

- 60% are catalog browsing, answered from a local cache.
- 40% are checkout, which needs the database.

Each instance's readiness probe **also runs a database query**, with a 1 s timeout. The database slows to 5 s per query. All four probes ask the same question of the same database, so all four fail within about one probe period of each other.

Assume checkout calls are isolated in their own limited pool (a bulkhead), and time out without blocking browsing.

| Readiness probe checks | Instances ready | Browsing | Checkout | Overall success |
| --- | --- | --- | --- | --- |
| The database | 0 of 4 | fails | fails | 0% |
| Only the instance's own ability to serve | 4 of 4 | succeeds | fails | 60% |

This is a **dependency-checking probe ejecting every instance**. The probe turned a partial failure into a total one. It is not a gradual spiral: nobody has to inherit a peer's load for the pool to empty.

With a **liveness** probe it is worse. All four restart, lose their local caches, and may stampede the database while refilling them.

#### From traces to a rule

```mermaid
flowchart TD
    A["Instance removed<br/>by probe or OOM kill"] --> B["Same total load,<br/>fewer instances"]
    B --> C["Each survivor's share rises"]
    C --> D{"Share more than a<br/>survivor can carry?"}
    D -- "No" --> E["Pool absorbs the loss"]
    D -- "Yes" --> F["Backlog or in-flight<br/>memory grows"]
    F --> G["Survivor fails its probe<br/>or exceeds its limit"]
    G --> A
```

Let $\lambda$ be total arrivals per second and $n$ the number of serving instances. Each instance's share is $\lambda / n$.

**Probe spiral.** If each instance can finish $c$ requests per second, survivors fall behind when:

$$
\frac{\lambda}{n} > c
$$

**Memory spiral.** Let $M_0$ be memory used before any requests, $m$ memory per request, $W$ time in system, and $L$ the limit. An instance is killed when:

$$
M_0 + m \times \frac{\lambda}{n} \times W > L
$$

Rearranged, the pool needs at least this many instances:

$$
n_{\min} = \frac{m \, \lambda \, W}{L - M_0} \quad \text{(round up)}
$$

In trace 2, using B and C: $(2 \times 300 \times 2.5)/600 = 2.5$, so three instances are needed. Two are not enough.

#### Faded example: your turn

> [!question] Complete the table  
> Four instances share 400 req/s. Time in system is 1.5 s, each in-flight request holds 4 MB, each instance starts at 500 MB, and the limit is 1,200 MB. Fill in the blanks, then find $n_{\min}$.
>
| Instances | req/s each | In flight each | Memory each | Survives? |
| --- | --- | --- | --- | --- |
| 4 | 100 | 150 | 1,100 MB | yes |
| 3 | ? | ? | ? | ? |
| 2 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Instances | req/s each | In flight each | Memory each | Survives? |
| --- | --- | --- | --- | --- |
| 3 | about 133 | 200 | 1,300 MB | no |
| 2 | 200 | 300 | 1,700 MB | no |
>
> $n_{\min} = (4 \times 400 \times 1.5)/700 \approx 3.4$, which rounds up to **4**. The pool has no spare instance. It looks fine with four, but losing any one puts the other three over the limit.

### First-Principles Mechanism & Misconceptions

**Why it happens.** Demand belongs to the callers, not to the instance serving them. Removing an instance removes its capacity, but its share of future requests moves to the others. Its unfinished requests usually fail too, and retries of those add still more load.

Both removal signals can be caused by load itself. A slow probe answer and high memory may mean "this instance is broken", or only "this instance has too much work". The second condition tends to affect the whole pool.

**Boundary conditions.** Check these before predicting a spiral:

- **Spare capacity (headroom):** if survivors can carry the extra share, the loss is absorbed.
- **Bounded in-flight work:** if an instance rejects work beyond a safe limit, memory stops growing with the backlog. The limit must fit the instance with the least spare memory.
- **A separate probe path:** a health endpoint that skips the request queue may keep passing during overload. This avoids some ejections but adds no capacity.
- **Load balancer behavior:** some balancers "fail open", sending traffic to unhealthy instances when too many are marked unhealthy. Check yours before predicting an empty pool.
- **Readiness versus liveness:** a readiness ejection keeps the process alive, so it can work through its backlog and return. It still moves new traffic to peers while it is out.

#### Misconception: "Removing unhealthy instances always helps the rest"

> [!question] Predict  
> Go back to trace 1 at 49 seconds. Suppose the liveness probe had restarted nobody. Would users be better or worse off at that moment?

> [!check]- Refute and Repair  
> **Better off.** B through E would be completing up to 400 req/s in total. Waits would be about 2.5 s ($49 \times 5 = 245$ queued requests, at 100 per second). With restarts, they complete nothing.
>
> Keeping them is not a complete answer, because the backlog still grows until callers time out. Shedding the extra 20 req/s would keep the queue short.
>
> **Repaired rule:** removal is clearly helpful when both answers are yes.
>
> 1. Is this instance unhealthy **on its own**, rather than because of load or a dependency that everyone shares?
> 2. Can the others **carry its share**?
>
> If the first answer is no, removal may destroy useful capacity. If the second is no, removal can start a spiral unless excess work is rejected.

### Contrasting Cases

| Case | What removes instances | Pattern over time | What telemetry shows | Does removal help? |
| --- | --- | --- | --- | --- |
| **Probe spiral** | Probe timeouts caused by backlog | One after another | Survivors' request rate and queue wait step upward | No |
| **Memory spiral** | OOM kills | One after another, possibly seconds apart | In-flight count and memory climb; restart reason is out-of-memory | It is not a chosen action; each kill harms the rest |
| **Dependency probe** | Every probe fails on the same dependency | Nearly all at once | Probe errors name one dependency; per-instance load was not rising first | No |
| **Non-example: one bad instance** | Probe detects its corrupt local setting | One removal, then stops | Errors come from one instance only | Yes, if peers have headroom |
| **Non-example: enough headroom** | One machine fails at 380 req/s in trace 1's pool | One loss, then stops | Survivors rise to 95 req/s each | The loss is absorbed, with little margin |

The last row will be slower than usual, because latency rises sharply near capacity. A 1 s probe timeout could still be crossed during a burst. The simple $\lambda/n > c$ rule marks certain backlog growth, not a guarantee of safety below it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why one removal can make the next more likely. State what stays constant, what changes, and how the damage differs between a probe spiral and a memory spiral.

> [!check]- Answer & Why  
> Total arrivals stay roughly constant (more with retries), while the number of serving instances falls, so each share $\lambda/n$ rises.
>
> In a probe spiral, a share above capacity builds a backlog, the probe answer slows past its timeout, and the instance is restarted. In a memory spiral, a higher share or longer time in system raises in-flight work, and memory crosses the limit.
>
> A complete answer links the removal back to a **larger share for the survivors**. "The system gets stressed" does not explain the cause.

> [!question] 2. Discrimination  
> Name the pattern in each case and cite the deciding clue.
>
> - **X:** Six instances turn not-ready within 8 s. Request rate per instance had been flat. Probe events read `error="inventory-db timeout"`.
> - **Y:** Instances restart one by one with `reason=OOMKilled`. Survivors' `in_flight` rises, while CPU stays near 25%.
> - **Z:** One of six instances restarts. The others move from 60% to 72% of capacity, and nothing else happens.

> [!check]- Answer & Why
>
> - **X: dependency-checking probe.** Everyone failed together on one named dependency, with no earlier rise in load.
> - **Y: memory spiral.** Kills are sequential and survivors hold more work. Low CPU does not rule out overload, because waiting requests consume memory.
> - **Z: no spiral.** The share rose by the expected factor ($60\% \times 6/5 = 72\%$) and stayed within capacity.

> [!question] 3. Novel transfer  
> A chat service has 8 gateway instances holding 80,000 long-lived connections. Each instance starts at 2,000 MB, each connection holds 0.5 MB, and the limit is 8,000 MB. Disconnected users reconnect at once and are spread evenly.
>
> 1. What happens after one instance dies?
> 2. What happens if a second dies before the first returns?
> 3. What connection cap per instance would prevent these kills, and what would it cost with six instances?

> [!check]- Answer & Why
>
> 1. Seven instances hold about 11,429 connections each, using about 7,714 MB. They **survive**.
> 2. Six would need about 13,333 each, using about 8,667 MB. They are **killed** as reconnections push them past the limit. Each death leaves even more users for the rest.
> 3. The cap is $(8{,}000 - 2{,}000)/0.5 = 12{,}000$. Six instances then hold 72,000 connections and refuse 8,000. Those users are affected, but the other 72,000 stay connected.
>
> Refused users should retry with backoff and jitter, so that they do not all return at the same moment. "It survived losing one" says nothing certain about losing two.

> [!question] 4. Spiral link: probe contracts and the OOM loop  
> A teammate proposes: "Add a database query to the liveness probe, so instances that cannot serve orders get restarted." Write your review. Then say what a shared pool adds to the single-instance OOM loop you traced earlier.

> [!check]- Answer & Why  
> **Review:** liveness should ask whether restarting this process would fix a fault in it. A restart does not repair a slow database. All instances would fail together, restart, lose local state, and add recovery load. Keep shared-dependency checks out of liveness. Also avoid making readiness fail on a dependency that only some requests need. Report that failure through request errors, metrics and alerts instead.
>
> **Pool effect:** a single instance in an OOM loop repeatedly loses its own work. In a pool, each death also **moves traffic to peers**, so one instance's memory problem can become every instance's.

### Retention Anchors

**Primitives**

- **Share:** $\lambda/n$. Recalculate it after every removal.
- **Shrinking-capacity spiral:** removal raises survivors' load enough to cause more removal.
- **In-flight growth to OOM:** longer time in system means more requests holding memory.
- **Dependency-checking probe:** one shared fault can eject every instance.

**Causal edges**

- Fewer instances → larger share → backlog → slow probe → restart → fewer instances
- Larger share or slower requests → more in flight → more memory → OOM kill → larger share
- Shared dependency fails → every dependent probe fails → empty pool

**Refuted**

- ✗ "Removing unhealthy instances always helps." Ask whether the fault is local **and** whether peers can carry the load.
- ✗ "Stable request rate means stable memory." Time in system also matters.
- ✗ "Low CPU means no overload." Waiting work can fill memory with the CPU mostly idle.
