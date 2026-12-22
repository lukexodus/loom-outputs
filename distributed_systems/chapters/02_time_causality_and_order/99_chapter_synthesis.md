## Chapter 2 Synthesis: Time, Causality, and Order

[Inference] This label covers the whole sheet. I built it from your unit anchors and standard distributed-systems rules, invented the scenarios and numbers, and deduced the answers. I have not verified it against an outside source.

### Cross-Unit Mental Model Map

The chapter builds in this order. We need **physical clocks** first, to see why timestamps fail. We then need **influence** (happens-before) before the two logical clocks, which are counters that track it.

```mermaid
flowchart TD
    D["Drift: clock rate error"] --> S["Skew: clocks disagree"]
    N["Unequal network delays"] --> E["NTP estimate has some error"]
    E --> S
    C["NTP correction"] -->|limits but does not remove| S
    C -->|if it steps| J["Wall clock jumps"]
    J --> W["Wrong durations, early or late suspicion"]
    W -->|fix| M["Monotonic clock for local durations"]
    S --> R["Timestamp order can reverse true order"]
    R --> L["Last-write-wins silently loses writes"]
    K["Only one value is kept"] --> L
    R --> H["Order by influence: happens-before"]
    H --> LC["Lamport clock: a before b gives L(a) < L(b)"]
    LC -->|add process ID| T["One consistent total order"]
    LC -->|cannot detect concurrency| V["Vector clock"]
    V --> CC["Concurrent versions detected"]
    CC --> A["Keep both, then apply an application rule"]
```

A **total order** means every pair of events has an agreed "which goes first". A **replica** is a machine holding a copy of the data.

### Side-by-Side Discrimination Table

| A vs B | Use or say A when | Use or say B when | Failure if you swap them |
| --- | --- | --- | --- |
| Monotonic vs wall clock | Measuring elapsed time on one machine | Recording a calendar moment | A clock step gives a wrong duration |
| Skew vs drift | Describing how far clocks disagree | Describing a rate error that changes the disagreement | You correct a reading once and assume it stays correct |
| Timestamp order vs happens-before | Displaying approximate real time | Asking whether one event could have influenced another | An effect is treated as older than its cause |
| Concurrent vs simultaneous | No causal chain in either direction | Same physical instant | You think events seconds apart cannot be concurrent |
| Lamport vs vector clock | You need effects numbered after causes | You also need to detect concurrency | A smaller number is mistaken for "caused" |
| Total order vs complete knowledge | Sorting events you already have | Knowing no earlier event is still on its way | You act before all events have arrived |
| Agreement vs no data loss | Replicas hold the same value | Every acknowledged change is still represented | All replicas agree on a result that dropped a write |
| Detecting vs resolving a conflict | Finding two concurrent versions | Deciding what the final value should be | Versions pile up, or one is discarded blindly |

### Interleaved Practice Set

Try each one before opening the answer. For each verdict, say *why* in your own words.

> [!question] 1. The vanishing colour  
> Server B asks an accurate time server for the time. B sends at 500 (B's clock). The server receives at 530 and replies at 532 (server's clock). B receives at 522 (B's clock). All values are in milliseconds (ms).
>
> Later, server A's clock is 40 ms ahead of true time and B's is 10 ms behind. At true time 1000, `x = red` is written through A. At true time 1030, `x = blue` is written through B. The store uses last-write-wins (LWW).
>
> a) What does B's exchange say about its clock?  
> b) Which value survives?  
> c) You only know each clock is within 40 ms of true time. Can the two stamps prove which write came first?  
> d) The blue writer had read red before writing. How would Lamport clocks change the result?

> [!check]- Answer & Why  
> **a)** The estimated correction is $((530-500)+(532-522))/2 = 20$ ms. The round-trip network time is $(522-500)-(532-530) = 20$ ms, so the error is at most 10 ms. B should add between 10 and 30 ms, meaning it is behind.
>
> **b)** Red is stamped 1040 and blue 1020, so **red survives**. The skew is 50 ms and the real gap is 30 ms. Since skew exceeds the gap, the newer write is lost.
>
> **c)** No. With each clock possibly off by 40 ms, two stamps must differ by **more than 80 ms** to prove the order. These differ by 20 ms.
>
> **d)** Red happens-before blue. If the reader carries red's Lamport stamp to B, B takes the maximum and adds 1, so blue gets a larger stamp and wins. If the stamp is not carried along that path, this guarantee is lost.

> [!question] 2. Three processes, two messages  
> All counters start at zero. Vector positions are `[P, Q, R]`. Every send and receive counts as an event.
>
> - P does local event `p1`, then `p2`: sends message m1 to Q.
> - R does three local events: `r1`, `r2`, `r3`.
> - Q does `q1`: receives m1. Then `q2`: sends message m2 to R.
> - R does `r4`: receives m2.
>
> Give each event a Lamport stamp and a vector. Then classify (`p1`, `r3`), (`p2`, `r4`) and (`q1`, `r3`).

> [!check]- Answer & Why
>
| Event | Lamport | Vector |
| --- | --- | --- |
| p1 | 1 | [1,0,0] |
| p2 | 2 | [2,0,0] |
| r1 | 1 | [0,0,1] |
| r2 | 2 | [0,0,2] |
| r3 | 3 | [0,0,3] |
| q1 | 3 | [2,1,0] |
| q2 | 4 | [2,2,0] |
| r4 | 5 | [2,2,4] |
>
> - `p1 ∥ r3`: each vector is larger in some position. $L(p1) < L(r3)$ does **not** mean `p1` caused `r3`.
> - `p2 → r4`: every position of [2,0,0] is at most that of [2,2,4], and the vectors differ.
> - `q1 ∥ r3`: their Lamport stamps are equal. Causally ordered events cannot have equal stamps, so equal stamps on different events imply concurrency. Unequal stamps alone tell you much less.

> [!question] 3. The impatient monitor  
> A monitor suspects a worker if 5 seconds pass without a heartbeat (a regular "I'm alive" message). It records the last heartbeat at 12:00:10 on its wall clock. Its clock is then stepped forward 8 seconds. One real second after the heartbeat, it checks.
>
> a) What happens, and what is the fix?  
> b) The worker puts its monotonic reading in each heartbeat. Can the monitor subtract that from its own monotonic reading to get the message delay?  
> c) The monitor logs "suspected" at 12:00:19. The worker logs "sent heartbeat" at 12:00:19.5. Did the suspicion come first?

> [!check]- Answer & Why  
> **a)** The clock reads 12:00:19, so the monitor computes 9 seconds and **suspects the worker too early**. Measure the timeout with the monitor's monotonic clock.
>
> **b)** No. The two readings come from clocks with unrelated starting points. The monitor can compare two of the worker's readings with each other, because they come from the same clock.
>
> **c)** You cannot tell from these stamps. They come from different machines and no error bound is given. The monitor's clock was also stepped. A causal chain between the two events, or suitable error bounds, would be needed.

> [!question] 4. The shopping cart  
> A cart has copies on replicas X and Y. Vector positions are `[X, Y]`.
>
> - `v1 = {milk}`, tag [1,0]
> - `v2 = {milk, bread}`, tag [2,0], written by someone who had read v1
> - `v3 = {milk, eggs}`, tag [1,1], written through Y by someone who had read v1 only
>
> a) Which versions should be kept?  
> b) Y had already received v2 when the v3 write arrived. What goes wrong if v3 is tagged [2,1], covering everything Y has seen?  
> c) What would LWW do with perfect clocks?

> [!check]- Answer & Why  
> **a)** v1 is older than both v2 and v3, so it can go. v2 and v3 are concurrent, so **keep both**. If the application's rule is "combine all items", the result is {milk, bread, eggs}. That rule can bring back deleted items, so deletions need their own handling.
>
> **b)** [2,0] would compare as older than [2,1]. The system would discard v2 and **lose the bread**, although the v3 writer never saw it. The tag must describe what the *value* is based on, plus the new write. It should not describe everything the replica knows.
>
> **c)** It would keep only the later of v2 and v3. One added item would be lost, because correct timestamps do not merge changes.

### Novel Transfer Challenge

> [!question] The greenhouse  
> Two controllers, North and South, run a greenhouse over an unreliable radio link. Each can change the shared watering schedule while disconnected.
>
> Requirements:
>
> 1. A valve closes after 10 minutes of watering.
> 2. No schedule change disappears silently.
> 3. The history screen never lists an effect above its cause.
> 4. An investigator can ask whether South's change could have been based on North's.
>
> A colleague says: "Turn on NTP, use LWW for the schedule, and sort history by Lamport stamp. That shows what really happened first."
>
> **Part A:** Find the flaws and choose a tool for each requirement.  
> **Part B:** North's change has vector [3,1] and Lamport stamp 4. South's has vector [2,4] and Lamport stamp 6. Vector positions are `[North, South]`. Did South knowingly override North?

> [!check]- Answer & Why  
> **Part A: the flaws**
>
> - NTP leaves some error, so wall clocks still disagree.
> - LWW can drop concurrent changes even with perfect clocks.
> - Lamport order respects causality, but it is not the real-time order of concurrent events.
>
> **The design**
>
> 1. **Monotonic clock** on the controller that runs the valve. Also close the valve on restart, because the earlier elapsed time may be lost.
> 2. **Vector tags** on schedule versions. Keep concurrent versions, then ask a person or apply an agreed rule. Save counters so a crash cannot cause their reuse.
> 3. **Lamport stamp plus controller ID.** Every path of influence must carry the stamp. A phone call between operators would be invisible to it. Late-arriving events may also need to be inserted higher up the list.
> 4. **Vector comparison.** It can show whether North's change is in the history behind South's. It cannot prove that a person actually read or understood it.
>
> **Part B:** No. North is larger in the first position (3 > 2) and South in the second (4 > 1), so the changes are **concurrent**. South's version does not include North's change. The larger Lamport stamp only places it later in the chosen sorting order.

**Final checkpoint:** without looking back, explain why these are three separate questions: *How long did it take? Could this have influenced that? What should the final value be?* If one is hard to answer, revisit physical clocks, happens-before, or conflict resolution respectively.
