## Chapter 1 Synthesis: Partial Failure and the Language of Correctness

The chapter in one line: **you often cannot see what happened, so state what you assume, what must never happen, and what must eventually happen.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    PF["Partial failure: part breaks, the rest cannot see what"]
    DL["Messages delayed or lost"]
    SM["System model: timing, faults, how many"]
    IND["Indistinguishable executions"]
    TO["Timeout: a suspicion"]
    RT["Retry"]
    TK["Unilateral takeover"]
    DD["Stable request ID saved atomically with the effect"]
    DUP["Double effect"]
    ST["Stale read"]
    SB["Split-brain"]
    LU["Lost update"]
    SAF["Safety: nothing bad ever happens"]
    LIV["Liveness: something good eventually happens"]
    TG["Two Generals: certain agreement is unreachable"]
    WK["Weaken the guarantee and name assumptions"]

    PF --> IND
    DL --> IND
    DL -->|"lagging replica is read"| ST
    IND --> TO
    SM -->|"decides what silence proves"| TO
    TO -->|"try again"| RT
    TO -->|"act alone"| TK
    RT -->|"unprotected"| DUP
    RT -->|"protected by"| DD
    TK -->|"old writer still active"| SB
    SB -->|"merge keeps one value"| LU
    ST -->|"breaks a freshness promise"| SAF
    DUP -->|"violates"| SAF
    LU -->|"violates"| SAF
    DD -->|"preserves"| SAF
    DD -->|"plus resending and recovery"| LIV
    SM -->|"supplies assumptions for"| LIV
    DL -->|"no guaranteed delivery"| TG
    TG --> WK
    WK --> SAF
    WK --> LIV
```

### Side-by-Side Discrimination Table

| Confusable pair | First applies when… | Second applies when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Stale read** vs **lost update** | A reply omits an already confirmed write | A confirmed write is discarded, for example by a merge | You refresh the reader while the data is gone for good |
| **Crash** vs **partition** | A node has stopped running | Running nodes cannot exchange some messages | You treat an unreachable writer as stopped and get split-brain |
| **Suspicion** vs **proof of crash** | Silence exceeds $T$, with no reliable limit | Time limits are reliable, faults are crash-stop, and nothing is lost | You take over from a node that is still working |
| **Add-style** vs **set-style** operation | Repeating it adds another effect: deduplicate | It writes a value: also block late, older copies | A retry charges twice, or an old value overwrites a new one |
| **Crash-stop** vs **crash-recovery** | A crashed node never returns | It returns, possibly having lost memory | A restarted node forgets its vote or its seen IDs |
| **Omission** vs **Byzantine** | Expected messages go missing | A node may lie or contradict itself | A crash-tolerant majority rule is trusted against lies |
| **Synchronous** vs **asynchronous** | Time limits always hold | There are no time limits | A safety argument rests on a limit nobody promised |
| **Safety** vs **liveness** | A finite run can already break it | Only an endless run can break it | A system that does nothing is accepted as correct |
| **Deadline** vs **eventually** | "Within 2 seconds" (safety) | "At some point" (liveness) | You promise a time that your assumptions cannot support |
| **Eventual action** vs **certain agreement** | Both act once the link recovers | Each must know the other will act, despite unlimited loss | You keep adding acknowledgments to chase certainty |

Partial synchrony sits between the two timing extremes: limits hold after an unknown point, or exist but are unknown.

### Interleaved Practice Set

> [!question] Problem 1: The missing $20  
> Mia has $100. A asks B to take $20, using request ID `r7`. B does this: (1) saves the new balance to disk, (2) saves `r7` to disk, (3) replies. B crashes between steps 1 and 2, then restarts. A times out and retries with `r7`.
>
> What is Mia's final balance? What could A have known? Which kind of property broke, and how do you fix it?

> [!check]- Answer & Why  
> **Balance: $60.** The first attempt saved $80. After restarting, B finds no `r7`, so it subtracts again.
>
> **A could not know what happened.** A crash before step 1, a crash after step 1, and a lost reply after step 2 all look like silence to A.
>
> **A safety property broke:** "one payment intention takes money at most once." The bad event happens at a definite moment, and later steps cannot make it never have happened. A refund repairs the balance, not the history.
>
> **Fix:** save the new balance and `r7` in **one atomic write**, then reply. On a retry, return the saved result.
>
> Saving to disk was not enough. The two facts had to survive *together*.

> [!question] Problem 2: The careful backup  
> Primary P sends a heartbeat every 1 s. Backup Q takes over after 5 s of silence. The designer states: "Messages arrive within 2 s, processes never stall, and faults are crash-stop. So there is never split-brain."
>
> Is the argument valid? Now let P pause for 20 s. Write the trace. Does raising the timeout to 60 s solve it?

> [!check]- Answer & Why  
> **Under the stated model, it is valid.** Heartbeats from a working P arrive at most $1 + 2 = 3$ s apart, so 5 s of silence proves a crash.
>
> **The pause breaks the model:**
>
> 1. $t = 10$: P pauses.
> 2. By $t = 17$: Q has heard nothing for 5 s and takes over.
> 3. $t = 20$: Q confirms `x = 2`.
> 4. $t = 30$: P resumes. Before learning about Q, it handles a waiting request and confirms `x = 3`.
>
> P and Q have both acted as writer. The property "at most one writer at a time" is violated, and a merge that keeps one value would also lose an update.
>
> **60 s only moves the problem.** It survives this pause, but a longer pause can still occur if no limit is guaranteed. It also delays real failover.

> [!question] Problem 3: Refuse everything  
> During a partition, two replicas refuse all writes and report an error. A colleague says, "No conflicts are possible, so the design is correct."
>
> Classify these promises and say whether the design keeps them:
>
> 1. No two replicas confirm conflicting writes during the cut.
> 2. Every write the client keeps retrying is eventually confirmed.
> 3. Every write is confirmed within 2 s.

> [!check]- Answer & Why
>
> 1. **Safety, and kept.** Neither side confirms any write during the cut.
> 2. **Liveness, and conditional.** If the cut lasts forever, this run breaks it: the client sends, is refused, and repeats that loop endlessly (a lasso). To promise it, assume at least that the partition eventually heals for long enough, that the replicas are running, and that the normal write path then completes retried requests.
> 3. **Safety, because it has a deadline, and broken** by any write that cannot be confirmed within 2 s because of the cut.
>
> An error reply is a response, but it is not the good thing promised in item 2. "No conflicts" covers only one of the things the design must get right. The retries also need stable request IDs, since a confirmation can be lost.

> [!question] Problem 4: Two requirements, one lossy link  
> An order service talks to a warehouse over a link that may lose any message.
>
> - **R1:** Both commit to an order or neither does, each knows this is safe when it commits, and they do commit when messages get through.
> - **R2:** Once an order is saved as paid, the warehouse eventually ships one parcel, never two.
>
> Which can you build? What catches you in R2?

> [!check]- Answer & Why  
> **R1 is the Two Generals goal, so no protocol achieves it** under unlimited possible loss. Whoever sends the last message cannot tell whether it arrived. More acknowledgments only move that doubt. "Never commit" would keep agreement but fails the last requirement.
>
> **R2's messaging part is achievable** if you assume the link and both services eventually recover: record the order durably, resend it with the order ID until acknowledged, and deduplicate at the warehouse.
>
> **The catch is that shipping is a physical effect, outside any atomic database write.**
>
> - Ship, then record: a crash in between can ship twice.
> - Record "shipped", then ship: a crash in between can ship nothing.
>
> To keep R2, the step that physically releases the parcel must itself reject repeats, or the warehouse must be able to check reliably whether the parcel already left. Without that, weaken the promise and say which error you accept.

### Novel Transfer Challenge

> [!question] The greenhouse that feeds itself  
> A cloud controller tells an on-site valve to "add 50 mL of fertilizer" at 08:00 each day, over a radio link.
>
> - If no reply arrives in 10 s, the cloud resends with a **new** ID.
> - The valve keeps seen IDs **in memory**.
> - If a backup controller beside the valve hears no cloud heartbeat for 30 s, it takes over and runs the schedule.
>
> The vendor says: "Radio delay is usually 1 s. Each dose is given exactly once, and the two controllers always agree on who is in charge."
>
> (a) State one safety and one liveness property. (b) Find three different ways the design fails. (c) Redesign it, and say what you still cannot promise.

> [!check]- Answer & Why  
> **(a) Properties**
>
> - **Safety:** no scheduled dose is applied more than once.
> - **Liveness:** every scheduled dose is eventually applied, assuming the equipment recovers and some working controller can reach the valve.
>
> Real plants may need a deadline too. "Dosed by 09:00" would be a safety property, and it needs stronger assumptions.
>
> **(b) Failures**
>
> 1. **Lost reply:** the valve doses, the reply vanishes, and the resend has a new ID. Result: 100 mL.
> 2. **Valve restart:** it doses, restarts, forgets the ID, and accepts another copy. Result: 100 mL.
> 3. **False suspicion:** the radio is cut while the cloud keeps running. The backup doses, then a delayed cloud command arrives under a different ID. Result: 100 mL.
>
> "Usually 1 s" is an observation, not a time limit. A sensible model here has no reliable delay limit, allows message loss and partitions, and allows crash-recovery.
>
> **(c) Redesign**
>
> - Name the **intention**: both controllers use the same ID, such as `tank1/2026-12-22/08:00`.
> - Let the valve be the single place that checks and records IDs, on durable storage. Two active controllers then cannot cause two doses for one slot.
> - Handle the physical gap. Saving the ID and moving fertilizer cannot be one atomic write. If overdosing is worse than skipping, record first, then dose. After a crash, flag an uncertain dose for inspection or check it with a reliable flow measurement.
>
> **What you still cannot promise**
>
> - **Agreement on who is in charge at every moment**, if the backup must take over during a cut. The cloud may be running and unable to hear about the takeover.
> - **Every dose delivered exactly once through every crash**, when recording first and unable to check what flowed. You have chosen "at most once" and may miss a dose.
>
> Shared IDs also do not settle **different instructions**. If the cloud says 30 mL and the backup says 50 mL for the same slot, the first to arrive wins. That needs a rule about which recipe is current.
