## Circuit Breakers, Bulkheads and Graceful Degradation

### Advance Organizer

You are in **Overload and Cascading Failure**. The last unit's refresher in one sentence: backpressure, load shedding and bounded queues limit how much work a service *accepts*, so that excess is refused early instead of waiting without end.

This unit looks in the other direction, at the calls your service **makes**. The problem is that one dependency stops answering, and features that never use it start failing too. You will meet three tools:

| Tool | Plain meaning |
| --- | --- |
| **Bulkhead isolation** | Give each dependency its own limited share of a resource. |
| **Circuit breaker** | Stop sending calls that are very likely to fail. |
| **Fallback response** | Decide in advance what the user gets instead. |

Using them so that the important features keep working, with reduced quality elsewhere, is called **graceful degradation**. This unit treats a stalled dependency as a reliability fault. Suspected attacks belong to the security courses.

**One term first.** A **connection pool** is a fixed number of reusable connections that a service uses to call other services. Call each one a **slot**. A call borrows a slot, holds it until an answer or a timeout arrives, then returns it. If every slot is busy, the next call waits or is refused.

> [!question] Entry Prediction  
> A shop's web service has **one pool of 100 slots** shared by all its outgoing calls:
>
> - **Checkout** calls the Payment service.
> - The **product page** calls the Catalog service and also the Recommendations service ("you may also like").
>
> Recommendations stops answering. Which user features still work: checkout, the product page, the recommendations section? Commit to an answer and a reason.

> [!check]- Answer & Why  
> With typical traffic, **none of them**, including checkout, which never calls Recommendations. Stalled calls hold slots until they time out. New ones arrive fast enough to take every slot, so Payment and Catalog calls have nothing to borrow. The features are linked by the pool, not by their logic. The numbers follow.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete failure trace

All numbers are illustrative and describe one service instance. Every user request has a 3 s deadline, and counts as *good* only if answered within 1 s.

From Little's law, busy slots = arrival rate × time each call holds a slot.

| Dependency | Calls per second | Healthy hold time | Slots busy |
| --- | --- | --- | --- |
| Catalog | 200 | 0.05 s | 10 |
| Payment | 20 | 0.5 s | 10 |
| Recommendations | 100 | 0.1 s | 10 |
| **Total** |  |  | **30 of 100** |

Now Recommendations stalls. Its call timeout is 2 s, so each call holds a slot for 2 s. It now wants $100 \times 2 = 200$ slots. The pool has 100.

| Time after stall | Slots held by Recommendations calls | What a checkout call experiences |
| --- | --- | --- |
| 0 s | about 10 | normal, 0.5 s |
| 0.4 s | about 50 | still normal |
| 0.7 s | about 80, so the pool is full | starts waiting for a slot |
| 1.5 s | nearly 100 | waits, and misses the 1 s target |
| a few seconds on | nearly 100, with a growing line | misses the 3 s deadline |

The pool fills **before the first stalled call has even timed out**.

#### Step 2: The picture

A ship's hull shows the idea of a bulkhead, which is the name for a watertight wall inside a ship.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![Left: a ship hull with no internal walls, completely flooded from one leak. Right: the same hull split into Recommendations, Catalog and Payment compartments, with only the Recommendations compartment flooded.](Attachments/ch06_it06_v1.jpg)
*One open hull floods completely; walls keep the same leak in one compartment.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

The mapping: the hull is all your slots, each compartment is one dependency's pool, the leak is the stall, and the water is held slots. In the open hull, **One shared pool** lets the **Recommendations stall** fill everything. With a **Bulkhead wall**, only the **Recommendations pool** fills.

The analogy breaks in three places. A software wall is only a counter with a maximum. Separate pools still share the machine's CPU and memory, so they isolate only the thing you divided. And held slots free themselves when calls time out, while a flooded compartment does not drain.

#### Step 3: Which features survive?

Split the 100 slots into Catalog 40, Payment 30 and Recommendations 30. A call that finds its pool full is refused immediately.

Recommendations still wants 200 slots but can hold only 30. Those 30 turn over every 2 s, so $30 / 2 = 15$ calls per second get a slot and wait 2 s. The other 85 per second are refused at once.

A **fallback response** is what your code returns when a call is refused or fails. Here: render the product page without the recommendations section.

| Feature | One shared pool | Separate pools only | Pools + fallback |
| --- | --- | --- | --- |
| Checkout | Fails | **Survives** | **Survives** |
| Product page | Fails | Fails, because a recommendations error becomes a page error | **Degraded:** 85% fast without recommendations, 15% take 2 s |
| Recommendations section | Fails | Fails | Replaced by the fallback |

The last 15% still wait 2 s for something that will not arrive. That is the job of the circuit breaker.

#### Step 4: The circuit breaker

A **circuit breaker** is a small piece of code in the *caller* that watches call results and can refuse calls before they are sent. The name comes from electrical wiring: a **closed** circuit lets current flow, and an **open** one stops it. So "closed" is the healthy state.

| State | What happens to a new call | How it leaves this state |
| --- | --- | --- |
| **Closed** | Sent normally, and the result is recorded | Too many recent failures → Open |
| **Open** | Refused at once; nothing is sent and no slot is used | A set wait ends → Half-open |
| **Half-open** | A few trial calls are sent and the rest are refused | Trials succeed → Closed; a trial fails → Open |

```mermaid
stateDiagram-v2
    state "Half-open" as HalfOpen
    [*] --> Closed
    Closed --> Open : 10 of last 20 calls failed
    Open --> HalfOpen : 30 s wait ends
    HalfOpen --> Closed : all trial calls succeed
    HalfOpen --> Open : any trial call fails
```

The thresholds in the diagram are example settings. Applied to our trace:

| Time | Event | Breaker |
| --- | --- | --- |
| 0 s | Recommendations stalls | Closed |
| about 2.1 s | 10 of the last 20 completed calls have timed out | Open |
| about 32 s | 5 trial calls sent; they time out about 2 s later | Half-open, then Open |
| 50 s | The owning team repairs Recommendations | Open (the caller does not know yet) |
| about 64 s | 5 trial calls succeed | Half-open, then Closed |

Two facts follow. The breaker **cannot act until failures have been observed**, here about 2 s. It also notices recovery only at its next trial.

#### Step 5: The abstract rule

For each dependency $i$, with arrival rate $\lambda_i$ and hold time $W_i$, the slots wanted are:

$$
L_i = \lambda_i W_i
$$

- **Shared pool of size $N$:** every caller is at risk once $\sum L_i > N$, where $\sum$ means "add up over all dependencies".
- **Separate pools of size $N_i$:** dependency $i$ fills its own pool once $L_i > N_i$, and the others keep their slots.
- **During a complete stall:** $W_i$ becomes the call timeout.

> **Survival rule.** A feature survives a stall only if (1) it does not wait on any limited resource that the stalled calls can use up, **and** (2) it does not require the stalled answer, or has an acceptable substitute for it.

Bulkheads address condition (1). Fallbacks address condition (2). Breakers cut the time and slots wasted on calls likely to fail.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: a travel site

A service has one pool of 50 slots. The search page needs Flights and also shows star ratings from Reviews. Booking calls Payment. Reviews stalls with a 3 s timeout.

| Step | Calculation or decision | Why this step |
| --- | --- | --- |
| 1. Healthy demand | Flights $40 \times 0.5 = 20$; Reviews $60 \times 0.1 = 6$; Payment $5 \times 1 = 5$; total 31 | Establishes that 50 slots are enough on a normal day |
| 2. Stalled demand | Reviews $60 \times 3 = 180$ | Hold time has become the timeout |
| 3. Shared pool | $20 + 180 + 5 = 205 > 50$, so all three wait | One line serves every dependency |
| 4. Split the pool | Flights 30, Reviews 10, Payment 10 | Each healthy demand (20, 6, 5) fits with room to spare |
| 5. Stall with split pools | Reviews is full; $10/3 \approx 3.3$ calls per second get in, about 57 are refused | The damage stops at the Reviews limit |
| 6. Fallback | Show flights without ratings | Ratings are helpful but not needed to choose and book |
| 7. Add a breaker | Opens shortly after 3 s; then only trial calls use slots | Ends the pointless 3 s waits |

The cost of step 4 is that an idle Payment slot can no longer be borrowed by a busy Flights call. You give up some sharing to get containment.

#### Faded example: food delivery

One pool of 80 slots. The menu page needs Menu and also shows a delivery-time estimate. Ordering calls Payment. The Estimate service stalls with a 1.5 s timeout.

| Dependency | Calls per second | Healthy hold time |
| --- | --- | --- |
| Menu | 100 | 0.2 s |
| Payment | 10 | 0.8 s |
| Estimate | 50 | 0.2 s |

> [!question] Faded step 1: shared pool  
> Compute healthy demand and stalled demand. Does the shared pool saturate? Note that you must check the *total*.

> [!check]- Answer & Why  
> Healthy: $20 + 8 + 10 = 38$ of 80. Stalled: Estimate wants $50 \times 1.5 = 75$, so the total is $20 + 8 + 75 = 103 > 80$. It saturates. Estimate alone (75) would fit, but it does not have the pool to itself.

> [!question] Faded step 2: split pools  
> With Menu 40, Payment 20 and Estimate 20, how many Estimate calls per second get a slot, how many are refused, and what happens to Menu and Payment?

> [!check]- Answer & Why  
> $20 / 1.5 \approx 13$ per second get a slot and about 37 are refused. Menu (20 of 40) and Payment (8 of 20) are unchanged, because Estimate calls cannot borrow their slots.

> [!question] Faded step 3: the timeout alternative  
> Keeping one shared pool, what is the largest Estimate timeout $W$ for which total demand stays within 80?

> [!check]- Answer & Why  
> $20 + 8 + 50W \le 80$ gives $W \le 1.04$ s. A shorter timeout reduces held slots, but this value leaves no spare room, and it stops working if traffic grows. A separate pool keeps its limit whatever the traffic does.

#### Misconception: "A circuit breaker repairs the failing dependency"

> [!question] Predict  
> The Recommendations breaker has been open for 10 minutes. The product page error ratio is back to normal. Is Recommendations healthy?

> [!check]- Refute & Repair  
> **Refute:** nothing here says so. Suppose Recommendations is in a crash-restart loop because it keeps exceeding its memory limit. The page looks fine because it no longer depends on the answers. Every trial fails, so the breaker cycles Open → Half-open → Open.
>
> **Repair:** a breaker changes only *what the caller sends*. It protects the caller's slots and users' time, and it lightens the load on the dependency, which may help an overloaded one recover. It does not fix a bug, add memory or undo a bad change. Someone or something still has to do that.

A fallback can therefore turn an outage into a **silent failure**. Record it in each request's event:

```plaintext
route=/product dep=recs breaker=open call_sent=false outcome=rejected fallback=hide_section duration_ms=38
```

- Count the share of requests served by fallback, and alert on it at a severity that matches its user impact.
- State in the SLO specification whether a degraded page counts as a good event.
- In traces, record a refused call as a short span or an attribute such as your own `breaker.state`. Otherwise the absent Recommendations span can look like broken context propagation.

#### Misconception: "CPU is low, so latency must be fine"

A call waiting for a slot or an answer uses very little CPU. In our trace, CPU could be 10% while checkout misses its deadline. Apply **USE** to the pool itself:

| USE signal | For a connection pool |
| --- | --- |
| Utilization | Slots in use ÷ pool size |
| Saturation | Calls waiting for a slot |
| Errors | Slot-wait timeouts and calls refused because the pool is full |

Export these **per pool**, using the dependency name as a bounded metric label.

#### Boundary conditions

- **What counts as a failure:** timeouts, connection errors and server faults should count. A correct "card declined" or "item not found" should not, since the dependency is working.
- **Low traffic:** require a minimum number of calls, so one failure out of one does not open the breaker.
- **Retries:** extra attempts raise arrival rate and therefore slot demand. Keep them within a retry budget, and do not immediately retry a call that an open breaker refused.
- **Many instances:** each usually has its own breaker. Add jitter to the open wait so that trials do not all arrive together.
- **Recovery:** closing the breaker can send full traffic to a dependency with a cold cache. If it fails again, the breaker reopens; admission limits or a gradual return reduce that shock.

---

### Contrasting Cases

| Case | What is done when the dependency fails | Verdict and reason |
| --- | --- | --- |
| **Recommendations** stall | Hide the section | Good degradation: the user can still buy |
| **Exchange-rate** service stall, price browsing | Show the last saved rate, labelled with its time | Good if a slightly old (*stale*) value is acceptable and its age is limited |
| **Payment** stall | Say the payment is not confirmed; do not mark the order paid | Good: an honest failure is the safe fallback |
| **Non-example:** Payment stall | Assume "approved" and ship the order | Not degradation. It invents an answer with real consequences |
| **Non-example:** one breaker for all dependencies | Recommendations failures open it | Checkout is now refused too; the breaker spreads the failure |
| **Non-example:** fallback calls a backup service through the same full pool | The fallback also waits | It needs the very resource that is exhausted |

For payments, a refused call and a timed-out call differ. An open breaker sent nothing, so no charge came from that attempt. A timeout leaves the outcome **unknown**, so a retry needs idempotency.

Compare two failure shapes too. A dependency that returns errors in 5 ms holds $100 \times 0.005 = 0.5$ slots on average. A silent one with a 2 s timeout wants 200. **Slow failure threatens a pool far more than fast failure.** Both still need a fallback if the feature must go on.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a stall in dependency A can break a feature that only calls dependency B. Then name the three breaker states and what each does with a new call.

> [!check]- Answer & Why  
> Calls to A hold shared slots until they time out, so slots wanted (rate × hold time) exceed the pool size. Calls to B then wait for a slot. **Closed** sends and records, **Open** refuses at once, and **Half-open** sends only a few trial calls to test recovery.

> [!question] 2. Discrimination  
> A service has a breaker on every dependency but one shared pool. Each time a dependency stalls, unrelated features fail for the first few seconds, then recover. What is missing, and why are the breakers not enough?

> [!check]- Answer & Why  
> Bulkheads are missing. A breaker needs completed failures before it opens, and with a stall the first ones appear only after a timeout. The shared pool can fill sooner. A separate pool limit applies from the first call, before any evidence exists.

> [!question] 3. Novel transfer: music app  
> One pool of 200 slots. Play calls Tracks (300 calls/s, 0.1 s), Search calls Index (50 calls/s, 0.4 s), and the player screen calls Lyrics (150 calls/s, 0.1 s). Lyrics stalls with a 5 s timeout. The player screen waits for Lyrics before showing the Play button, and shows an error if Lyrics fails.
>
> Which features survive (a) as described, and (b) with pools of Tracks 80, Index 60, Lyrics 60? What else must change?

> [!check]- Answer & Why  
> Healthy demand is $30 + 20 + 15 = 65$. Stalled Lyrics wants $150 \times 5 = 750$.
>
> (a) The shared pool saturates, so Play, Search and Lyrics all fail.
>
> (b) Search survives. Tracks calls have free slots, **but Play still breaks for users**, because the screen requires Lyrics. About $60/5 = 12$ calls per second wait 5 s and about 138 are refused into an error screen.
>
> The player must show Play without waiting for Lyrics and use a fallback such as "Lyrics unavailable". A shorter timeout and a breaker reduce wasted waiting. Isolation alone does not make a required call optional.

> [!question] 4. Spiral link: read the pools with USE  
> During an incident, host CPU is 14% and checkout p99 is 3 s.
>
| Pool | In use | Waiting | Errors |
| --- | --- | --- | --- |
| Catalog | 10 of 40 | 0 | none |
| Payment | 30 of 30 | 45 | slot-wait timeouts rising |
| Recommendations | 0 of 30 | 0 | 100/s refused by open breaker |
>
> Which resource is saturated, what is affected, and what can you say about Recommendations and CPU?

> [!check]- Answer & Why  
> The **Payment pool** is saturated: full, with calls waiting and errors. This points to checkout, so next inspect Payment call durations and traces to see why slots are held or whether arrivals rose. The table alone does not establish the cause.
>
> Catalog shows no sign of pool trouble. Zero slots in use for Recommendations means calls are not being sent, **not** that it has recovered. Low CPU does not contradict a 3 s p99, because the waiting is for slots and answers.

---

### Retention Anchors

**Primitives**

- **Bulkhead:** a separate limit on a resource for each dependency.
- **Circuit breaker:** Closed, Open, Half-open. It decides whether to send a call.
- **Fallback:** the planned substitute when a call is refused or fails.

**Causal edges**

- Stall → hold time rises to the timeout → slots wanted = rate × time rises → pool fills.
- Shared pool full → unrelated features wait.
- Separate pools → damage stops at that dependency's limit.
- Observed failures → breaker opens → no calls sent → caller stops wasting slots and time.
- Fallback → the feature can continue without that answer.

**Refuted**

- "A breaker repairs the dependency." It changes only the caller's behavior.
- "Low CPU means low tail latency." Requests can be waiting on a full pool.
- "Bulkheads alone keep every page working." A required answer with no fallback still fails the feature.

**Next:** cascades driven by health probes and memory.
