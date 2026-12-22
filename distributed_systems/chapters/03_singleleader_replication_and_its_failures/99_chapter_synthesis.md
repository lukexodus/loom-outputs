## Chapter 3 Synthesis: Single-Leader Replication and Its Failures

One idea runs through this chapter: **a node knows only what has reached it.** A follower may not have the latest write, an old leader may not know it was replaced, and a paused client may not know its lease expired. For each design, ask *who is comparing which number, and what do they do if it is too old?*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L["One leader fixes one order of writes"] --> LOG["Numbered log: follower accepts only position + 1"]
    LOG --> PREFIX["While the leader never changes, each follower holds a prefix"]
    LOG --> ACK{"What is durable before OK?"}
    ACK -->|"leader only"| WINDOW["Data-loss window"]
    ACK -->|"majority"| MAJ["Protected copies, but more waiting"]

    PREFIX --> LAG["Followers can lag"]
    LAG --> RYW["Own write missing: require applied position >= w"]
    LAG --> MONO["View moves backward: require applied position >= highest seen"]
    LAG --> CAUSE["Effect without cause: use one snapshot or track dependencies"]

    TIMEOUT["Timeout: leader suspected, maybe wrongly"] --> PROMOTE["Promote a follower"]
    WINDOW --> LOST["A confirmed write can be lost"]
    PROMOTE --> LOST
    PROMOTE --> TWO["Two nodes may act as leader"]
    TWO --> EPOCH["Epochs: receivers reject older numbers"]
    MAJ --> SURVIVE["With majority promises, durable epochs and the right log: acknowledged writes survive the first failover"]
    PROMOTE --> SURVIVE

    TWO --> PAUSE["Same problem for a paused lease holder"]
    EPOCH --> FENCE["Resource checks a fencing token"]
    PAUSE --> FENCE

    LOST -.->|"a log position can be reused"| RYW
```

The dotted line is the link that is easiest to miss. A position such as "entry 200" identifies one write only while there is one history. After a failover, a different write may sit at entry 200.

### Side-by-Side Discrimination Table

| Confusable pair | First concept | Second concept | Failure if you mix them up |
| --- | --- | --- | --- |
| **Stored vs applied** | *Stored:* the entry is durably in the log. Matters for surviving crashes. | *Applied:* the entry has changed the state. Matters for reads. | A replica "has" your write but does not show it. |
| **Synchronous vs asynchronous OK** | *Synchronous:* wait for follower reports. Use when losing a confirmed write is costly. | *Asynchronous:* reply without waiting. Use when speed matters and some loss is acceptable. | You promise safety that the copies do not provide. |
| **Lag vs divergence** | *Lag:* the follower is missing later entries. Catching up fixes it. | *Divergence:* different entries at the same position. Catching up alone cannot fix it. | A position check passes on the wrong history. |
| **Read-your-writes vs monotonic reads** | *Read-your-writes:* floor is $w$, what **I wrote**. | *Monotonic:* floor is the highest position **I have seen**. | My comment stays visible, but someone else's disappears. |
| **Monotonic vs consistent-prefix** | *Monotonic:* my later view is not older than my earlier one. | *Consistent-prefix:* no effect appears without its cause. | A page shows an answer with no question. |
| **Suspected vs dead** | *Suspected:* no reply before the timeout. | *Dead:* actually stopped, which a timeout cannot prove. | The old leader keeps acting after promotion. |
| **Lease vs fencing token** | *Lease:* decides who should go next. | *Token:* lets the resource refuse outdated requests. | A frozen holder wakes up and overwrites newer work. |

**Four numbers or labels that are easy to blur**

| Item | Question it answers | Who checks it |
| --- | --- | --- |
| Log position | How far has this copy got? | Follower, read router |
| Request ID | Have I already done this request? | The node handling the retry |
| Epoch | Is this from an outdated leadership period? | Any receiver of leader messages |
| Fencing token | Is this from an outdated grant? | The protected resource |

### Interleaved Practice Set

> [!question] Problem 1: The copy that was not enough  
> A cluster has leader L and followers F1 and F2. L says OK once it and **at least one** follower have stored an entry. Entries 1–12 are all confirmed. Alice wrote entry 11.
>
| Node | Stored through | Applied through |
| --- | --- | --- |
| L | 12 | 12 |
| F1 | 12 | 10 |
| F2 | 9 | 9 |
>
> 1. F2 receives entry 12 next. What does it do?
> 2. Which followers can serve Alice's read of her own write?
> 3. L dies and F2 is promoted immediately. What is lost?
> 4. How should the failover have been done?

> [!check]- Answer & Why
>
> 1. **It does not accept it.** F2 needs entry 10 first, because it accepts only `position + 1`.
> 2. **Neither, yet.** F1 has stored entry 11 but applied only through 10. F2 has neither stored nor applied it. F1 can serve her after applying entry 11.
> 3. **Entries 10, 11 and 12**, all of which were confirmed, including Alice's.
> 4. Collect promises for a higher epoch from a majority. With L gone, that means **both F1 and F2**. Choose the right log, which in this first failover is the longest one, F1's. F1 must apply entries 11 and 12 before serving reads that depend on them.
>
> **Why:** saving to a majority protects a write only if failover also consults a majority. The two groups overlap, and the overlapping node must be able to pass the write on.

> [!question] Problem 2: The forum page  
> Ben's comment is at position $w = 40$. He has already seen data up to position 45. The replicas have applied: A = 38, B = 42, C = 47.
>
> 1. Which replicas satisfy read-your-writes? Which also satisfy monotonic reads?
> 2. A question is at position 39 and its answer at 44. The page loads questions from A and answers from C. What goes wrong?
> 3. Ben switches to his phone, which has no record of 40 or 45. What can happen?

> [!check]- Answer & Why
>
> 1. Read-your-writes allows **B and C**. Adding monotonic reads requires applied position $\ge \max(40, 45) = 45$, so only **C** qualifies. If C is unavailable, wait or use a sufficiently current leader.
> 2. **An answer appears without its question**, which breaks consistent-prefix reads. A has not applied position 39, while C has applied 44. Each replica applied its log in order, but the page mixed two points in that log. Read both from one snapshot that meets Ben's floor of 45.
> 3. The router has no floor to enforce, so **A may be chosen** and Ben's comment disappears. The positions must travel with his account or session across devices.

> [!question] Problem 3: The ticket that may or may not exist  
> A client sends "hold one ticket for 10 minutes" with request ID `q-9`. Leader L logs it and copies it to follower F1, then crashes before replying. F1 is correctly promoted. The client times out and retries `q-9`.
>
> 1. What should the new leader do?
> 2. When should the hold expire?
> 3. What changes if L crashed **before** copying the entry?

> [!check]- Answer & Why
>
> 1. **Recognize `q-9`, avoid a second hold, and return the original result.** This works only if the request ID and result can be rebuilt from replicated data, not just L's memory.
> 2. At **the time L chose and wrote into the log**. Recalculating "now + 10 minutes" would let copies disagree.
> 3. F1 has no record, so it performs the request as new. If L returns, it holds an unconfirmed entry that may conflict with F1's entry at the same position. A check of the position number alone would not notice. L's divergent entry must be detected and replaced.
>
> **Why:** a timeout means the outcome is **unknown**, not failed. The request ID makes retrying safe in both cases.

> [!question] Problem 4: The leader that woke up  
> Stock is 10 in an outside storage service. Old leader L1 (epoch 4) reads it, then freezes. L2 is promoted with epoch 5 and reads the stock to sell one item. Before L2 writes, L1 wakes and writes 9 for its own sale. The service has so far admitted only epoch 4.
>
> 1. If the service checks epochs on **writes only**, what happens?
> 2. What if it checks **reads and writes**?

> [!check]- Answer & Why
>
> 1. L1's write is **accepted**, because the service has not yet seen epoch 5. L2 then writes 9 based on its earlier read of 10, and that is accepted too. **Two sales, but stock fell by one.**
> 2. L2's read records epoch 5, so L1's later write is **rejected**. L1's sale has not happened and must not be confirmed. The current leader must read again and redo it if it is still wanted.
>
> **Why:** a higher epoch protects only after the resource has received and remembered it. Each check must be one atomic step with its read or write.

### Novel Transfer Challenge

> [!question] The parcel locker  
> A parcel locker company stores door assignments in a database with leader L and followers F1 and F2, using **asynchronous** acknowledgement.
>
> - To assign a door, the leader issues a courier a 60-second lease with a number that goes up by one.
> - The door opens for any number **not lower** than the highest it has seen. It keeps that highest number only in memory.
> - The courier app reads from any replica that has applied through the courier's last write position.
>
> All nodes have entries through 199, and the last number issued was 56. L gives Ana number 57 (entry 200), says OK, and crashes before copying it. F1 is promoted and gives Ben the same door, also writing entry 200.
>
> 1. What number does Ben get, and what does the door do when Ana and Ben arrive?
> 2. Ana's app requires applied position 200. What might it show her?
> 3. The door loses power and restarts. What new risk appears?
> 4. Redesign the system.

> [!check]- Answer & Why
>
> 1. Ben also gets **57**, because F1 last saw 56. The door **opens for both**, since 57 is not lower than 57. "Tokens only increase across every grant" has been broken by the database that issues them, so the door's check cannot save you.
> 2. It may show **Ben's assignment**. The replica has applied position 200, so the check passes, but it is a different entry 200. Ana's confirmed write is gone.
> 3. The door forgets the highest number and may **admit an old token**.
> 4. Redesign:
>    - **Grants:** say OK only after a majority (2 of 3) has durably stored the grant.
>    - **Failover:** require majority promises, durable higher epochs and the right log. The acknowledged 57 then survives the first failover, and Ben gets 58.
>    - **Door:** store the highest number durably, and make checking and recording it one atomic step before opening.
>    - **App:** identify a write by its position **and the epoch in which it was written**, and check that the replica has applied that exact entry.
>
> **What still remains:** even after these fixes, Ana's 57 works until the door admits 58. A request from Ben carrying 58, even a status check the door records, closes that opening. An expired lease alone does not.
>
> **Limit:** "longest log wins" was justified only for a first failover. Repeated failovers need a stronger rule for choosing the log.
