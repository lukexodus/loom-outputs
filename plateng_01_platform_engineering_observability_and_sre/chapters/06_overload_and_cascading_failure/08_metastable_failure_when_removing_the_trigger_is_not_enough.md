## Metastable Failure: When Removing the Trigger Is Not Enough

### Advance Organizer

You have seen how retries multiply load, how backoff, jitter and retry budgets limit them (ch06.it03, which controls when and how often callers try again), and how probes and memory limits can spread a failure (ch06.it07, where losing instances pushes more work onto the survivors).

This unit answers the question those traces leave open: **the original fault is fixed, so why is the service still down?** It prepares you for ch06.it09, where you defuse a retry storm from telemetry.

Two words are used carefully throughout:

- A **request** is one thing a user wants done.
- An **attempt** is one try at it. One request can cost several attempts.

### Entry Prediction

> [!question] Commit before reading on  
> A service can complete **1,000 attempts per second**. Users send **600 new requests per second**. Each caller waits 1 second, and on timeout tries again, up to 3 attempts in total. The service works through its queue oldest first and does not know when a caller has given up.
>
> For 10 seconds a slow database cuts capacity to 200 per second. Then the database fully recovers. **One minute later, roughly how many requests per second succeed?**
>
> - (A) About 600, back to normal
> - (B) About 1,000 while it catches up, then 600
> - (C) About 0

> [!check]- Answer & Why  
> **(C), about 0.** The database is healthy and the service is working at full speed, but it is working on attempts whose callers gave up long ago. The trace below shows how.

### Intuition to Formalism (Concreteness Fading)

#### The concrete trace

| Time | Capacity /s | Attempts arriving /s | Queue at end | Wait in queue | Successes /s |
| --- | --- | --- | --- | --- | --- |
| Before 0 s | 1,000 | 600 | about 0 | about 0 s | 600 |
| 0 to 1 s | 200 | 600 | 400 | rising past 1 s | falling |
| 1 to 2 s | 200 | 1,200 (first retries) | 1,400 | several seconds | about 0 |
| 2 to 10 s | 200 | 1,800 (all retries) | 14,200 | over 1 minute | about 0 |
| **10 s: database fixed** | **1,000** | **1,800** | 14,200 | 14 s | about 0 |
| 60 s | 1,000 | 1,800 | 54,200 | 54 s | about 0 |

Read the last two rows. Capacity is back, yet the queue still grows by $1{,}800 - 1{,}000 = 800$ every second. Every attempt waits far longer than 1 second, so every caller gives up and retries, which keeps arrivals at 1,800.

If the queue has no limit, it eventually exhausts memory and the process is killed. The restart empties the queue, but callers keep sending 1,800 per second. The queue grows by 800 per second, and the wait passes 1 second again once 1,000 attempts are queued: **the restart buys 1.25 seconds.**

#### The picture of the loop

```mermaid
flowchart LR
    T["Trigger: database slow for 10 s"] -->|"pushes once"| Q["Queue wait exceeds 1 s"]
    Q --> O["Callers time out"]
    O --> R["Each request becomes 3 attempts"]
    R --> L["1,800 attempts/s into 1,000/s capacity"]
    L --> Q
```

The arrow from the trigger points **into** the loop, and no arrow inside the loop points back to it. Once the circle is turning, the trigger is no longer part of it.

- The **trigger** is the event that pushes the system out of healthy behaviour.
- The **sustaining loop** is the feedback that keeps it unhealthy after the trigger has ended.

A sustaining loop is an amplifier (the label you have used before) that is strong enough to hold the failure **on its own**.

#### Two places the system can rest

A **stable bad state** is a failing condition that keeps reproducing itself. "Stable" describes the behaviour (successes stay near zero), not the numbers (the queue is still climbing). The healthy condition is also stable: a 1-second database hiccup leaves about 400 attempts queued, which clear before anyone times out, so no retries start.

Picture two hollows. The **healthy hollow** is shallow and the **stuck hollow** is deeper. A **trigger knock** sends the ball over the **ridge**. When the knock stops, the ball does not climb back. It needs a **lift**.

<!-- tapestry-visual:start id=ch06.it08.v1 -->
![A ball rests in a deep right-hand hollow after being knocked over a ridge from a shallower left-hand hollow; an upward sling labelled shed load shows the lift needed to return it.](Attachments/ch06_it08_v1.jpg)
*The knock is over, but the ball stays in the deeper hollow until something lifts it back across the ridge.*
<!-- tapestry-visual:end id=ch06.it08.v1 -->

| In the picture | In the service |
| --- | --- |
| Healthy hollow | Short queue, 600 attempts/s |
| Trigger knock | 10-second database slowdown |
| Ridge | Enough backlog that fresh requests wait over 1 s (here roughly 1,000 queued) |
| Stuck hollow | Retry loop, 1,800 attempts/s |
| Lift | An intervention such as shedding load |

**Where the picture breaks:** a real landscape keeps its shape, but this one changes with load. At low load the stuck hollow disappears, and above capacity the healthy one does. A ball in a hollow is also at rest, while a stuck service is working flat out. Depth here is not a measured quantity.

#### The abstract rule

Let $A$ be new requests per second, $k$ the maximum attempts per request, and $C$ capacity in attempts per second. When every attempt fails, arrivals are $A \times k$. A stuck state can sustain itself when that exceeds $C$:

$$
A \times k > C \quad\Longrightarrow\quad A > \frac{C}{k}
$$

Here $C/k = 1{,}000/3 \approx 333$ requests per second. That gives three bands:

| Load $A$ | What happens after the trigger ends |
| --- | --- |
| Below 333 /s | Recovers on its own: even full retries fit within capacity |
| **333 to 1,000 /s** | **Healthy or stuck, depending on what happened earlier** |
| Above 1,000 /s | Overloaded with or without retries: ordinary overload |

The middle band is the dangerous one. The system can look perfectly healthy there for months while being one knock away from a stuck state.

### First-Principles Mechanism & Misconceptions

#### Why it holds itself in place

The loop manufactures its own cause. Late answers create retries, retries lengthen the queue, and the long queue makes answers late. Capacity is spent on **dead work** (attempts nobody is waiting for), so a fully busy service delivers no goodput.

The rule above assumes three things:

1. Callers retry after a timeout.
2. The service still spends capacity on attempts whose callers have left.
3. New requests keep arriving at about the same rate.

Change any of these and you change the outcome. For example, if traffic falls overnight below 333 per second, the outage can appear to "fix itself".

#### Misconception: fixing the trigger ends the outage

> [!question] Predict  
> Your team rolls back the change that slowed the database. The database graph is normal within seconds. A colleague says, "Root cause fixed, we just need to wait." What one question decides whether waiting will work?

> [!check]- Answer & Why  
> **"Is the backlog shrinking?"**, or equivalently, "Are attempts still arriving faster than we can complete them?"
>
> **Refute:** in the trace, the database was healthy from second 10 and successes stayed at zero. The rollback removed what *started* the loop, not what *keeps it running*.
>
> **Repair:** treat "trigger removed" and "service recovered" as two separate claims, each needing its own evidence line. A database latency graph supports the first. Only the success ratio and queue supports the second.

#### Breaking the loop

**Breaking the loop** means changing something so that the healthy state is the only one the system can settle into. You must get arriving attempts below capacity, or stop capacity being spent on dead work, for long enough that waits fall below the timeout.

"Some improvement" is not enough. It must cross the line.

#### Worked example: will this change break it?

Use four steps on the checkout trace.

1. **Confirm the trigger is gone.** Database query time is normal from second 10. If it were not, you would still have an ordinary fault.
2. **Compute the full-retry load.** $600 \times 3 = 1{,}800$.
3. **Compare with capacity.** $1{,}800 > 1{,}000$, so the loop can hold itself. The growing queue shows that it is doing so.
4. **Test each proposed change** by recomputing arrivals. This assumes a rejected attempt costs almost nothing.

| Proposed change | Arrivals /s | Verdict and reason |
| --- | --- | --- |
| Restart all instances | 1,800 | Stuck. It clears the queue once but leaves what refills it |
| Allow 2 attempts, not 3 | $600 \times 2 = 1{,}200$ | Stuck. Better, still above 1,000 |
| Reject 10% of new requests, including their retries | $540 \times 3 = 1{,}620$ | Stuck. The graphs would barely change |
| Retry budget of 10% of traffic | $600 + 60 = 660$ | **Breaks it.** The queue drains by 340 per second |
| Admit only 300 new requests per second | $300 \times 3 = 900$ | **Breaks it**, slowly. Half of users are refused meanwhile |
| Discard any attempt queued over 0.5 s, as a standing rule | 1,800 at first, then falling | **Breaks it.** Served attempts are fresh, so they succeed and retries stop |

Breaking the loop is not instant. With the 10% budget, 54,200 queued attempts draining at 340 per second take about 160 seconds, unless stale ones are also discarded. A falling queue tells you the change is working before the success ratio does.

A temporary restriction such as rejecting traffic can be lifted once the backlog and extra retries are gone. Lift it while they remain and the system can fall back.

#### Faded example

A payment lookup service completes 500 attempts per second. It receives 200 new requests per second, and callers make up to 4 attempts. A 15-second network delay has ended, but the queue is still growing.

> [!question] Fill in the blanks
>
> 1. Full-retry load = ____
> 2. Can the loop sustain itself? ____
> 3. Does cutting to 3 attempts break it? To 2? ____
> 4. Keeping 4 attempts, what share of new requests must be rejected? More than ____

> [!check]- Answer & Why
>
> 1. $200 \times 4 = 800$ attempts per second.
> 2. **Yes**, because $800 > 500$.
> 3. Three attempts give 600, still above 500, so **no**. Two give 400, so **yes**: the backlog drains by 100 per second, which may be slow.
> 4. Admitted load must be below $500/4 = 125$. Rejecting 75 of 200 is the boundary, so **more than 37.5%**. Rejecting 30% leaves $140 \times 4 = 560$, and the service stays stuck.

### Contrasting Cases

The loop does not have to be made of retries.

| Case | Trigger (now over) | Sustaining loop | Recovers alone? | What breaks it |
| --- | --- | --- | --- | --- |
| A. Retry loop | Slow database | Timeouts → retries → longer waits | No | Cut retries or load below the line, or stop doing dead work |
| B. Empty cache | Cache restarted | Database swamped → answers late → cache never refills | No | Admit few enough requests for answers to arrive in time |
| C. Memory crashes | Traffic spike | Too few instances → overload → out-of-memory kill | No | Cut load until enough instances are up together |
| **Non-example: light load** | Slow database, but only 250 requests/s | $250 \times 3 = 750 < 1{,}000$ | **Yes**, in under 20 s | Nothing needed, though intervention can speed it up |
| **Non-example: trigger still present** | Database is still slow | Retries may add to it | Not yet known | Fix or work around the fault first, then recheck |

#### Case B: the empty cache, with no retries at all

A service takes 10,000 requests per second. The cache answers 90%, so the database sees 1,000 and can handle 2,000. The cache is emptied. Now all 10,000 reach the database, waits exceed the timeout, and the service only stores answers that arrive in time. So nothing gets stored, and the next request misses too. Admitting 1,500 per second (and dropping the stale database queue) lets answers return, the cache fills, and the limit can then be lifted.

#### Case C: the crash loop

Four instances each survive up to 300 requests per second. Normal load is 800, or 200 each. A spike doubles it and all four are killed for running out of memory. The spike ends, but instances restart at different moments:

| Healthy instances | Load on each | Result |
| --- | --- | --- |
| 1 | 800 | Killed |
| 2 | 400 | Killed |
| 3 | about 267 | Survives |
| 4 | 200 | Normal |

If instances never manage to have three up together, the service stays down at a load it handled easily an hour earlier. Restarting them again changes nothing. Holding admitted load under 300 lets them come back one at a time.

Researchers call this family **metastable failures** (Bronson and colleagues, 2021): a trigger tips the system into a bad state that its own behaviour then maintains.

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Explain to a teammate why the checkout service stays at zero successes after the database recovers. Name the trigger, each link in the loop, and the arithmetic condition.

> [!check]- Answer & Why  
> The trigger was the 10-second slowdown, which built a backlog. The loop is: waits exceed the timeout → callers retry → arrivals reach 1,800 against a capacity of 1,000 → the queue grows → waits stay above the timeout. The service spends its capacity on abandoned attempts. It can persist because $A \times k > C$. A good answer keeps the trigger **outside** the loop.

> [!question] 2. Discrimination  
> Classify each as *recovering*, *ordinary overload* or *stuck in a stable bad state*.
>
> - (a) A slowdown ended. The queue fell from 10,000 to 6,000 in the last minute. Successes are still low.
> - (b) A sales event is sending 1,500 new requests per second to a service with capacity 1,000.
> - (c) A bad canary deploy was rolled back 10 minutes ago. All instances run the old version, the queue is still growing, and callers are retrying. New requests are at their usual level, below capacity.

> [!check]- Answer & Why
>
> - (a) **Recovering.** A falling backlog means completions exceed arrivals. Low successes can lag behind.
> - (b) **Ordinary overload.** New requests alone exceed capacity, and the cause is still present.
> - (c) **Stuck.** The trigger (the deploy) is gone, new load alone would fit, yet the system's own retries keep arrivals too high.

> [!question] 3. Refute a proposed fix  
> "Add exponential backoff with jitter, keeping 3 attempts. That will end the checkout outage." New users keep arriving at 600 per second. Do you agree?

> [!check]- Answer & Why  
> **No.** Backoff and jitter change *when* retries arrive, not *how many* each failing request produces. With a steady stream of new requests and every attempt failing, the long-run rate is still $600 \times 3 = 1{,}800$. They smooth synchronized bursts and may give a brief dip while the delays begin. To break this loop you need fewer attempts, less admitted load, less dead work or more capacity. (With a small fixed set of callers that each wait before sending anything new, longer backoff *would* lower the rate.)

> [!question] 4. Novel transfer  
> A job queue hands work to workers that complete 100 jobs per second. New jobs arrive at 60 per second. If a job is not confirmed done within 30 seconds, the queue adds another copy, up to 5 copies in total. Workers process every copy in full. A 2-minute slowdown has ended, but the backlog keeps growing. Why, and what change would break the loop without refusing new jobs?

> [!check]- Answer & Why  
> **Why:** with every job waiting over 30 seconds, copies arrive at up to $60 \times 5 = 300$ per second against a capacity of 100. The extra copies make the wait longer, which creates more copies.
>
> **Fix:** make duplicates nearly free. Record each completed job's ID, and have workers skip any copy already recorded (this is what makes the job idempotent). Capacity then goes to the 60 unique jobs per second, leaving room to drain. Unlike the checkout case, a late completion here still counts, so only the *duplicates* are dead work.

> [!question] 5. Spiral link (ch01.it02 and ch06.it02)  
> The retry storm in Trace 1 can now be examined as a possible stuck state. Suppose two layers each make up to 3 attempts, the bottom service completes 1,000 attempts per second, and users send 150 requests per second. Can a stuck state persist? What if only one layer retries?

> [!check]- Answer & Why  
> Layers multiply: $k = 3 \times 3 = 9$, so the bottom service can receive $150 \times 9 = 1{,}350 > 1{,}000$. **Yes.** It is exposed above only about 111 requests per second, although normal load is just 15% of capacity. With one retrying layer, $150 \times 3 = 450 < 1{,}000$, so the storm cannot sustain itself. Removing a retry layer shrinks or removes the stuck state before any incident happens.

### Retention Anchors

**Primitives**

- **Trigger:** what pushes the system out of healthy.
- **Sustaining loop:** what keeps it out after the trigger ends.
- **Stable bad state:** failure that reproduces itself.
- **Breaking the loop:** a change large enough to leave only the healthy state.

**Causal edges**

- Long waits → timeouts → retries → more arrivals → longer waits.
- Dead work → busy service with no goodput.
- $A \times k > C$ → a retry loop can hold itself.
- Falling backlog → recovering; growing backlog after the trigger has gone → suspect a loop.

**Refuted**

- "Fix the trigger and the outage ends." The loop can run without it.
- "A restart clears it." It empties the queue, not the source that refills it.
- "Any reduction in load helps enough." It must cross the threshold.
- "Backoff alone ends a retry loop." With steady new arrivals, the attempt count decides.
