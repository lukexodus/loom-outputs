## Chapter 9 Synthesis: Design, Attack, and Defend

The chapter is one loop: **promise** something precise, **build** it, **check** that it fits the budgets, **attack** it, then **defend or repair** it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    B["Product brief with vague words"] --> O["Operations and bad traces"]
    O --> F["Fault budget: which faults, how many"]
    F --> G["Claims: safety and liveness"]
    G --> P{"Possible under these faults?"}
    P -- "No" --> W["Weaken the promise or narrow the faults"]
    W --> G
    P -- "Yes" --> A["Architecture and decision records"]
    A --> N["Latency and availability budgets"]
    N -- "Budget missed" --> A
    N -- "Budget met" --> X["Attack each claim"]
    M["Unclean failures: gray, asymmetric, retry storm"] --> X
    X --> V{"Verdict"}
    V -- "OPEN: not settled yet" --> X
    V -- "BROKEN: replayable trace" --> R["Concede and repair, state the price"]
    V -- "ARGUED: rules block every attempt" --> D["Defend: claim, mechanism, assumption"]
    R -- "New design, so recheck" --> A
    D --> E["Evidence: fault injection and rule removal"]
    E -- "Check fails" --> R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **Safety** vs **liveness** | Something must never happen, and a finite trace can show the violation | Something must eventually happen, under stated conditions | A system that refuses everything looks "correct" |
| **ARGUED** vs **OPEN** | You can name the rules that block every attempt | You only failed to find a breaking trace | Untested gaps get reported as guarantees |
| **Data plane** vs **control plane** | You are serving a request | You are deciding who serves it and how | Stale ownership information lets two groups accept writes |
| **Request ID** vs **backoff, jitter and retry limit** | A repeat must not cause a second effect | Repeats must not overload the system | Deduplication is correct, but the service still drowns |
| **Gray failure** vs **asymmetric partition** | Health signals pass while real work fails | Messages get through in one direction only | You fix the network when the disk is slow, or the reverse |
| **Commit latency** vs **availability** | You need the $Q$-th finish time | You need to know whether $Q$ replicas survive each failure | A fast design turns out to lose its majority with one domain |
| **Component guarantee** vs **boundary guarantee** | The answer comes straight from the component that enforces the rule | Information has left it (cache, index, screen) | A strong database is assumed to make every page fresh |
| **Argument** vs **demonstration** | You are explaining why the rule should work | You ran faults, checked invariants and removed the rule | Nobody knows whether the mechanism actually matters |

### Interleaved Practice Set

> [!question] Problem 1: The fast commit  
> A booking service has 5 replicas and $Q = 3$. The promise is: "A confirmed booking survives the destruction of any one zone." The client budget is 40 ms.
>
> Zone A holds the leader and 2 followers, zone B holds 1, and zone C holds 1. Durable-copy finish times are 2, 3, 3, 9 and 14 ms. The client round trip is 20 ms.
>
> 1. Does it meet the latency budget? Does it keep the promise?
> 2. You move one follower from A to B (placement 2-2-1). Finish times are now 2, 3 (zone A), 9, 9 (zone B) and 14 ms (zone C). Check again, including the loss of each zone. If A is lost, the new leader in B sees finish times of 2, 3 and 15 ms, and the client round trip becomes 30 ms.

> [!check]- Answer & Why  
> **1. Fast but broken.** The third finish time is 3 ms, so the client sees 23 ms. All three copies can be in zone A. The bad trace is: commit in A, confirm to the client, destroy A before B or C receives the entry. The booking is gone. A also holds more than $N - Q = 2$ replicas, so losing it leaves no majority.
>
> **2. Durability is repaired, but the degraded latency budget fails.**
>
| Case | Third finish time | Client sees | Within 40 ms? |
| --- | --- | --- | --- |
| Healthy | 9 ms | 29 ms | Yes |
| Zone C lost | 9 ms | 29 ms | Yes |
| Zone B lost | 14 ms | 34 ms | Yes |
| Zone A lost | 15 ms | 45 ms | **No** |
>
> Every committed entry now has a copy outside any single zone, provided leader election only picks a replica with an up-to-date log. Either change the placement or network, or state that the 40 ms budget does not apply after losing zone A.
>
> **Why it matters:** the fault budget must say "zone destroyed". Crash-recovery with durable storage alone does not cover lost disks.

> [!question] Problem 2: The healthy-looking leader  
> The leader's disk slows for 30 s. Heartbeats still succeed. Capacity drops from 1000 to 300 attempts/s. New requests arrive at $\lambda = 400$/s. Each timed-out request is tried $a = 3$ times in total, and every attempt carries the same request ID.
>
> Assume the worst case: every request uses all its attempts, and every queued attempt still consumes capacity.
>
> 1. Why is there no election?
> 2. Does the backlog drain after the disk recovers?
> 3. What changes with $a = 2$?
> 4. Do the request IDs help?

> [!check]- Answer & Why  
> **1.** This is a gray failure. The heartbeat path does not exercise the slow disk, so followers see a healthy leader.
>
> **2. No.** Offered load is $\lambda a = 1200$/s, above the recovered capacity of 1000/s. The backlog keeps growing by 200/s although the trigger is gone. If the promise is "every request is eventually answered", this pattern can repeat indefinitely, so liveness is broken.
>
> **3.** Offered load is 800/s. The backlog grows by $(800 - 300) \times 30 = 15{,}000$ attempts during the slowdown. It then drains at $1000 - 800 = 200$/s, which takes 75 s.
>
> **4.** They prevent double effects. They do not reduce load.
>
> **Repair:** add a retry limit, backoff with jitter, and a health check that performs a real durable write. **Price:** some requests fail sooner, and a sensitive health check can cause needless elections. Audit the new election rule too.

> [!question] Problem 3: The careful worker  
> A worker gets a 10 s lease to update a shared report. It checks that the lease is valid, then writes to storage. The claim is: "An old lease holder never overwrites a newer holder's report."
>
> Give a breaking trace, a repair, and a defense in claim, mechanism and assumption form.

> [!check]- Answer & Why  
> **Trace (BROKEN, safety):**
>
> 1. At 9 s, worker 1 checks its lease, which is valid.
> 2. Worker 1 pauses for 15 s.
> 3. The lease expires, and worker 2 gets a new one at 11 s.
> 4. Worker 2 writes at 13 s.
> 5. Worker 1 wakes at 24 s and writes over it.
>
> A longer lease or a second check does not close the gap, because the pause can happen after any check.
>
> **Repair:** each lease carries an increasing **fencing token**. A new holder registers its token with storage before reading. Storage rejects any token lower than the highest it has seen.
>
> - **Claim:** once a newer token is registered, no write with an older token is applied, even if a worker pauses or its messages are delayed.
> - **Mechanism:** storage compares tokens and applies the write as one atomic step.
> - **Assumption:** every write goes through this check, tokens never go backwards, and storage keeps the highest token durably.
>
> **Evidence:** inject the pause, then remove the token check. The invariant should hold with the check and fail without it.
>
> **Price and limit:** storage must support the conditional write. Equal tokens are accepted, so fencing does not remove duplicate writes from the same holder.

> [!question] Problem 4: "But the database is linearizable"  
> Bookings go to a linearizable database. The "My Bookings" page reads an asynchronous index. The designer says users always see their own confirmed booking. Attack this, repair it, and then attack the repair.

> [!check]- Answer & Why  
> **Attack:** a booking commits at log position 812 and is confirmed. The user opens the page while the index has applied only up to 810. The booking is missing, so the user books again. A new request ID would let a second booking through.
>
> The database's guarantee does not cross the boundary into the index.
>
> **Repair:** return position 812 to the client. A read is answered by the index only after it has applied at least 812. Otherwise it waits briefly or reads from the database.
>
> **Attack the repair:**
>
> - If the index lags badly, many reads fall back and may overload the database. Limit the fallback and recheck the load budget.
> - A second device does not carry the token. The claim covers only clients that do.
> - If neither source can answer, show an error, not a stale list. This gives up liveness to keep safety.

### Novel Transfer Challenge

> [!question] The parcel locker that loses its internet  
> A company runs parcel locker banks. Each bank has a local controller and connects to a cloud service. The brief says:
>
> - "Never give one compartment to two parcels."
> - "Couriers and recipients can use lockers even when the internet is down."
> - "Cancelling a pickup code takes effect immediately."
>
> Links can fail in either or both directions for hours. Messages can be delayed or duplicated. Controllers can crash and recover with their storage intact. Doors can jam.
>
> Turn the brief into guarantees, find any impossibility, outline the design, run three attacks, and defend one claim.

> [!check]- Answer & Why  
> **Impossibility first.** An offline locker cannot learn of a new cancellation. It cannot both open for previously valid codes and honor every cancellation immediately. Keep offline pickup and weaken cancellation: it takes effect when the locker durably confirms it. Until then, the app shows "cancellation pending". For high-value parcels, the alternative is to require a live cloud check and give up offline pickup.
>
| Operation | Safety | Liveness and its conditions |
| --- | --- | --- |
| Drop off | No compartment is assigned to two parcels | Completes if the controller and a door work and space is free |
| Collect | A door opens only for a code the locker still accepts | Completes if the controller and door work |
| Cancel | After "cancelled" is shown, the code never opens the door | Eventually confirmed or refused, if the link heals and the controller runs |
| Notify | A notice refers to a recorded drop-off | Eventually sent, if the link heals |
>
> **Design:**
>
> - The **locker controller** is the only writer of compartment state (data plane).
> - The **cloud** manages configuration and sends requests such as cancel (control plane).
> - The controller stores an assignment durably **before** opening a door.
> - A compartment becomes free only after sensors report it empty and closed. This assumes the sensors are correct.
> - The cloud's screen shows "as of last report", which is its honest boundary guarantee.
> - **Rejected:** letting both cloud and locker assign compartments. During a partition, both could choose the same one.
>
> **Attacks:**
>
| Attack | What happens | Response |
| --- | --- | --- |
| The locker receives a cancel, but its reply is lost | The cloud sees a timeout and resends | Same request ID; show "pending" until confirmed |
| Crash after recording, before the door opens | The compartment is marked assigned but may be empty | Hold it until the courier or a sensor resolves it. Safe, but capacity is lost for a while |
| The door jams while heartbeats succeed | The locker looks healthy but cannot deliver | Check door sensors, report the compartment faulty, and alert a technician |
>
> A courier may also put a parcel in the wrong open door. A single-writer rule does not stop physical mistakes. Detect it with sensors and allow only one assigned door open at a time, or state it as outside the guarantee.
>
> **Defense:**
>
> - **Claim:** one compartment is never assigned to two active parcels, under network faults and controller crashes.
> - **Mechanism:** one controller performs "check empty, then assign" as a single durable transaction.
> - **Assumption:** there is one active controller per bank, its storage survives crashes, and its sensors report correctly.
> - **Evidence:** crash it at every step, run concurrent drop-offs and check the invariant. Then remove the transaction and confirm that a double assignment appears.
