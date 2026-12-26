## Change Events and Misleading Correlations

### Advance Organizer

In **A Search Method from Symptom to Cause** (ch08.it02), you started at a failing service level objective (SLO), narrowed by service, version and resource, then tried to disprove your hypothesis. In **Metastable Failure** (ch06.it08), you saw that a feedback loop can keep a system broken after whatever started it has gone.

This unit joins the two. During an outage you will almost always find some recent **change event**: a timestamped alteration to the system or its conditions, such as a deploy, configuration edit, feature flag flip, scheduled job or instance replacement. You need to decide what each one has to do with the failure.

You will learn three things:

- **Change correlation:** a change and a symptom appear close together in time or place. This is a lead to test.
- **Cause versus downstream effect:** telling what produces the failure apart from what merely suffers it.
- **Trigger and sustaining loop in telemetry:** telling what started the failure apart from what is keeping it alive.

Everything here is a reliability fault. Permissions and container breakout belong to SecEng 04, and attacker timelines to SecEng 05.

> [!question] Entry Prediction  
> A ticket shop's checkout calls an inventory service, which queries a database.
>
> - 13:58: the nightly database backup (a scheduled copy of the data) starts.
> - 14:00: checkout version v41 is promoted from 10% to 50% of traffic. v40 serves the rest.
> - 14:01: almost every checkout fails.
>
> Which change do you suspect, and what **one reading** would you look at first?

> [!check]- Answer & Why  
> Suspecting v41 is reasonable, because new code often breaks things and it is the latest change. A strong first reading is **success ratio split by version** over the same minutes. If v41 is the problem, requests it handles should fare worse than requests v40 handles. "Errors started after the promotion" cannot tell you that, because it compares two different moments, and other things also differ between them.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the telemetry

Three facts about the system:

- Inventory has a **connection pool** of 5: five open database connections, each running one query at a time. By Little's law, its capacity is $5 / \text{query time}$.
- Requests waiting for a free connection sit in a queue of at most 500. Extra requests are rejected at once.
- Checkout gives up on a call after 1 second and makes up to 3 attempts in total, immediately, with no backoff.

| Time | Change event | Query time | Inventory capacity | User checkouts/s | Attempts at inventory/s | Checkout success |
| --- | --- | --- | --- | --- | --- | --- |
| 13:55 | none | 20 ms | 250/s | 100 | 100 | 99.9% |
| 13:58 | backup starts | 30 ms | 167/s | 100 | 100 | 99.9% |
| 14:00 | v41 to 50% | 40 ms | 125/s | 100 | 100 | 99.8% |
| 14:01 | none | 85 ms | 59/s | 100 | 300 | ≈0% |
| 14:04 | backup ends | 20 ms | 250/s | 100 | 300 | ≈0% |
| 14:06 | v41 rolled back | 20 ms | 250/s | 100 | 300 | ≈0% |

One trace from 14:05 shows an inventory span waiting **2,000 ms** for a connection, then querying for **20 ms**. Checkout had given up at **1,000 ms**.

#### Worked example: from suspects to mechanism

**Step 1. Anchor on the symptom.** Checkout success fell from 99.8% to about 0% between 14:00 and 14:01. *Why first:* every suspect has to explain this.

**Step 2. Check what moved first.** Query time was already climbing at 13:58, two minutes before the promotion. *Why:* the table's "latest change" is v41, but the system was already drifting before it.

**Step 3. Test v41 by exposure.** Compare requests that got the change with requests that did not, at the same time.

| Reading | v40 | v41 |
| --- | --- | --- |
| Success, 13:55 (v41 at 10%) | 99.9% | 99.9% |
| Success, 14:01 (v41 at 50%) | ≈0% | ≈0% |
| Attempts per checkout, 14:01 | 3.0 | 3.0 |

*Why the last row matters:* both versions share one inventory queue. A new version that sent extra calls could damage both versions equally. Before the failure and during it, v41 sends the same load as v40. That is strong evidence against v41.

**Step 4. Separate the trigger.** The backup slowed queries, and capacity (59/s) fell below demand (100/s). The queue filled and calls timed out. This path is visible step by step, so the backup is our **trigger hypothesis**.

**Step 5. Find what persists.** At 14:04 query time is back to 20 ms, yet success stays at about 0%. Something else now holds the failure:

- 100 checkouts × 3 attempts = 300 attempts/s, above the capacity of 250/s, so the queue stays full.
- A full queue means a wait of $500 / 250 = 2$ s, longer than the 1 s timeout.
- So inventory works on requests whose callers have left, every checkout fails, and every failure is retried.

**Step 6. Act on the loop, with a way to be wrong.** Limit checkout to 1 attempt. *Prediction:* arrivals fall to 100/s, the queue drains at $250 - 100 = 150$ per second, empties in about 3 s, and success returns. *Disconfirming observation:* attempts fall to 100/s but the queue wait stays above 1 s.

#### Representational: the causal picture

Solid arrows mean "produces". The dotted line means "happened near, with no demonstrated path".

```mermaid
flowchart TD
    B["Trigger: backup slows queries<br/>(ends 14:04)"] --> Q["Inventory queue full"]
    Q --> W["Wait exceeds 1 s timeout"]
    W --> T["Checkout calls time out"]
    T --> R["Retries: 3 attempts per checkout"]
    R --> Q
    T --> E["Effect: checkout error alert"]
    E --> M["Effect: order-email sender goes idle"]
    V["v41 promoted at 14:00"] -. "close in time only" .- T
```

The idle email sender may raise its own "no messages processed" alert. It is loud, recent and a **dead end**: fixing it changes nothing above it.

#### Abstract: the invariant rule

Ask four questions of every suspect.

1. **Order:** did it move before the symptom?
2. **Exposure:** do the parts that received it differ from the parts that did not?
3. **Path:** can you name each step from it to the symptom, and see those steps in telemetry?
4. **Persistence:** once it returns to normal, does the symptom stay?

| Verdict | Telemetry signature |
| --- | --- |
| Coincidence | Close in time, but no exposure difference and no path |
| Active cause | Has a path, and the symptom stops when it is removed |
| Trigger | Starts the path, but the symptom stays after it is gone |
| Sustaining loop | Signals that feed each other and stay abnormal after the trigger recovers |
| Downstream effect | Moves *because of* the failure and does not feed back into it |

"Downstream" here means later in the chain of **causes**. In a call chain, such effects often travel toward the callers.

### First-Principles Mechanism & Misconceptions

#### Why time alone cannot decide

A busy production system changes often, so nearly any failure has some change shortly before it. Closeness in time is therefore expected even for innocent changes. Exposure comparisons and causal paths add information that a timestamp lacks.

#### Why a loop outlives its trigger

The system has two stable states at the **same** user traffic. When healthy, attempts are 100/s against a capacity of 250/s. When looping, attempts are 300/s against the same 250/s.

In this model, with $\lambda$ user requests per second, $a$ attempts per request, capacity $C$, queue limit $Q$ and timeout $T$, the bad state holds itself when both of these are true:

$$
a\lambda > C \quad \text{(the queue stays full)}
$$

$$
Q / C > T \quad \text{(a full queue makes callers give up)}
$$

The backup appears in neither line once it has ended. It only pushed the system from one state into the other.

#### Misconception: "Whatever changed most recently must be the cause"

> [!question] Predict  
> At 14:06 the team rolls back v41, the most recent change. What is checkout success at 14:07? What would that result tell you about v41?

> [!check]- Answer & Why  
> **Refute:** success stays at about 0%. The loop's two conditions still hold, and neither depends on v41.
>
> The rollback result *alone* would not clear v41, because a trigger can also be removed without ending a loop. What clears it is the combination: no difference between versions, no extra load from v41, and query time climbing before the promotion.
>
> **Repair:** a recent change is a **suspect with a timestamp**. Test its exposure and path before you give it a verdict.

#### Boundary conditions

- **Recency is still a useful lead.** Rolling back a suspect change early is often a sensible mitigation when it is cheap and inside the rollback safety window. The error is to stop investigating because you rolled something back.
- **Equal harm does not always mean innocence.** A change that loads a shared queue or database can hurt versions that never received it.
- **Some changes reach everything at once.** Then there is no unexposed group, and you rely on order and path.
- **Coarse timestamps hide order.** With one reading per minute, two events in the same minute cannot be ranked. Look at traces and event timestamps.
- **A busy component is not automatically faulty.** The database stays fully used after 14:04 because it is doing abandoned work. Adding capacity above 300/s could still break the loop, but that would not make the database the trigger.

#### Faded example: your turn

A search service handles 500 searches/s. A cache normally answers 90% of them (its **hit ratio**), so the database sees 50 queries/s against a capacity of 150/s. A result enters the cache only if the database answers within the 1 s timeout. The database queue holds 600, and it still runs queries whose callers have left.

| Time | Event or reading |
| --- | --- |
| 09:00 | Feature flag turns on "sort by rating" for 5% of users |
| 09:00 to 09:02 | Flag-on and flag-off groups both at 99.9% success, with equal queries per search |
| 09:02 | Routine host replacement restarts the cache, which comes back empty |
| 09:03 | Cache process healthy, hit ratio 0%, 500 database queries/s, success ≈0% |
| 09:05 | Flag turned off, with no improvement |

> [!question] Complete steps 3 to 5
>
> 1. **Symptom (done):** search success fell to about 0% after 09:02.
> 2. **Flag (done):** no exposure difference and no added load, so it is a coincidence.
> 3. **Trigger:** what is it, and what has already returned to normal?
> 4. **Loop:** name the cycle and check both conditions with numbers.
> 5. **Brake:** choose an action, predict its effect, and state what would prove you wrong.

> [!check]- Answer & Why  
> **3.** The cache restart emptied the cache. The cache *process* is healthy again, but its *contents* have not returned.
>
> **4.** Empty cache → 500 queries/s → long queue → timeouts → nothing gets cached → cache stays empty. Demand of 500/s exceeds 150/s, and a full queue waits $600 / 150 = 4$ s, longer than 1 s. There are no retries in this story: a loop needs feedback, and retries are only one form of it.
>
> **5.** Use admission control: let about 100 queries/s reach the database and give the rest a fallback response. The queue drains at about 50/s, so waits drop below 1 s after roughly 9 s. Answers then fill the cache, the hit ratio climbs, and the limit can be raised. **Disproof:** queries finish within 1 s but the hit ratio stays at 0%, which would mean something else is stopping cache writes.

### Contrasting Cases

| Case | Exposed vs unexposed | After undoing the change | Attempts per request afterwards | Verdict and next move |
| --- | --- | --- | --- | --- |
| **A.** Canary v12 has 6% errors while v11 has 0.1% | Clear difference | Errors return to 0.1% | 1.0 | Active cause: keep it rolled back and fix the code |
| **B.** v41 promotion in the worked example | No difference | No improvement | 3.0 (the loop) | Coincidence: act on the loop |
| **C.** A timeout setting is cut to 10 ms everywhere, then restored after 2 minutes | No unexposed group | No improvement | Still 3.0, queue full | The change was the trigger: act on the loop |
| **D. Non-example:** a release writes malformed records and is rolled back | Only new code wrote bad records | Reads of those records still fail | 1.0, queue empty | Leftover damage, not a loop: repair the data |

Compare **B with C**: rollback fails in both, yet v41 was innocent and the timeout change started the outage.

Compare **C with D**: the symptom persists in both, but only C has signals that feed each other. Persistence alone does not show a loop.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In the ticket shop, why does success stay at about 0% after the backup ends? Would limiting checkout to **2** attempts break the loop?

> [!check]- Answer & Why  
> Three attempts make 300 arrivals/s against 250/s of capacity, so the queue stays full. Its 2 s wait exceeds the 1 s timeout, so every attempt fails and is retried.
>
> Two attempts make at most 200/s, below capacity. The queue shrinks by at least 50/s. Once it holds fewer than 250 requests, waits drop below 1 s, calls succeed and retries fade. So yes, although more slowly than with 1 attempt, and with less spare capacity.

> [!question] 2. Discrimination  
> Classify each.
>
> - (i) A dashboard service's memory alert fires during an outage. It reads error logs, which have grown enormously. Nothing calls it.
> - (ii) A new version's instances time out on 20% of requests, while old instances running beside them time out on 0.1%.
> - (iii) A flag was flipped 3 minutes before errors. Users with and without it fail equally, and it changes no calls or queries.

> [!check]- Answer & Why
>
> - (i) **Downstream effect.** The failure produces the extra logs, and nothing flows back to the request path. It may still need attention, but fixing it will not end the outage.
> - (ii) **Likely active cause.** There is a concurrent exposure difference. Confirm the path in traces, and roll back.
> - (iii) **Coincidence**, on this evidence. There is neither an exposure difference nor a path, despite the close timing.

> [!question] 3. Novel transfer  
> A service has 4 instances, each able to serve 150 requests/s, under 400 requests/s of traffic. A host replacement removes three at once. The survivor's in-flight requests pile up until it is killed for running out of memory. Each restarted instance takes 30 s to become ready, then meets the same fate. A logging library was upgraded three hours earlier.
>
> Name the trigger and the loop, choose a brake, and say how you would judge the upgrade.

> [!check]- Answer & Why  
> **Trigger:** losing three instances at once. The host replacement itself finishes.
>
> **Loop:** too few ready instances → each gets more than 150/s → in-flight requests grow → out-of-memory kill → still too few ready instances. Telemetry would show rising in-flight counts and memory just before each kill, and restarts that keep ready instances low.
>
> **Brake:** shed traffic to below what the ready instances can serve (under 150/s when only one is ready), let all four become ready, then raise the limit. Restarting more often does not remove the excess load.
>
> **Upgrade:** compare memory per in-flight request before and after it, at similar load. If unchanged, it has no demonstrated part. If it rose a lot, it lowered the number of requests an instance can hold and belongs in your explanation, even though it did not trigger the failure.

> [!question] 4. Spiral link: rebuild the timeline  
> Using the labels from **Rebuilding a Fault Timeline** (ch01.it07), label each line **symptom**, **trigger**, **amplifier** or **none**: (a) backup slows queries, (b) v41 promoted, (c) checkout retries each failure twice more, (d) checkout success ≈0%. Which label carries the **sustaining loop** idea from ch06.it08?

> [!check]- Answer & Why  
> (a) trigger, (b) none, (c) amplifier, (d) symptom.
>
> The **amplifier** carries the loop: retries turn failures into more load, which causes more failures. An amplifier only sustains an outage when the feedback is strong enough, here when demand stays above capacity and waits stay above the timeout. A timeline may include v41 as an event, but the label "none" records that no path to the symptom was shown.

### Retention Anchors

**Primitives**

- **Change correlation:** closeness that earns a test.
- **Cause or effect:** a cause has a path to the symptom; a dead-end effect has a path only from it.
- **Trigger or loop:** the trigger can recover while the loop stays abnormal.

**Causal edges**

- Trigger → overload → timeouts → retries → more overload.
- Failed database answers → empty cache → more database queries → more failures.
- Order, exposure, path, persistence → verdict.

**Refuted**

- "The latest change must be the cause." It is a suspect.
- "Rollback did nothing, so the change was innocent." It may have been the trigger.
- "The symptom persists, so there is a loop." Leftover damage also persists.
