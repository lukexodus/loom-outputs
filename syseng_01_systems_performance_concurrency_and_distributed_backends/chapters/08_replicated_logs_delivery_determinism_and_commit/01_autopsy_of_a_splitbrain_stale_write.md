## Autopsy of a Split-Brain Stale Write

### Advance Organizer

In ch07.it09 you built a key-value store that survives a crash: it appends a record to its write-ahead log, makes it durable with `fdatasync`, and only then replies OK. That store has one weakness. While its machine is down, nobody can use it.

The obvious repair is to keep copies on several machines and switch to another when one stops answering. This unit dissects how that repair can tell two customers they both got the same thing. The rest of chapter 8 builds a replicated log that prevents it.

**Terms you need first**

| Term | Plain meaning |
| --- | --- |
| **Replica** | One of several machines that each keep a copy of the data |
| **Primary** | The replica that currently accepts client writes |
| **Heartbeat** | A small "I am still here" message sent on a timer |
| **Timeout** | How long you wait in silence before acting |
| **Failover** | Another replica taking over as primary |
| **Acknowledgment (OK)** | The reply that promises a client "your write is done" |

Two refreshers. CAP says that during a network split, a system cannot both answer every request and keep one consistent view of the data. From ch01.it01, an autopsy separates the **symptom** (what you saw) from the **root cause** (the mechanism that produced it).

### The Incident

A seat-booking service runs on five replicas, A to E. A is primary. All five hold log records 1 to 7, and seat 12A is free.

The naive design follows three rules:

1. Every node sends every other node a heartbeat each second.
2. The primary replies OK once its own disk and every node on its **alive list** hold the record. A node silent for 3 s is removed from that list.
3. A non-primary node that hears nothing from the primary for 5 s declares it crashed and takes over.

Just after the heartbeats at $t = 1$ s, the network breaks. A and B can still talk to each other, and so can C, D and E. No message crosses between the two groups.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Five healthy nodes split into a group of two (A, B) and a group of three (C, D, E) by a severed link. A and C each believe they are primary and each serve separate clients.](Attachments/ch08_it01_v1.jpg)
*Every machine is running. Only the path between the two groups is broken.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

Notice in the picture that **nothing has crashed**. This is a **partial failure**: one part of the system (here, some links) has failed while the rest keeps working. This particular kind, where the machines split into groups that can talk inside but not across, is a **network partition**.

> [!question] Entry Prediction  
> Three OKs are sent after the break:
>
> - **$t = 4$ s:** A tells a client "seat 12A is Ana's."
> - **$t = 7$ s:** C (which took over at $t = 6$ s) tells a client "seat 12A is Ben's."
> - **$t = 8$ s:** A tells a client "seat 14C is Cy's."
>
> A **single consistent history** means one numbered list of writes that agrees with every OK any node has given. Which OK is the *first* to make such a list impossible? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **The OK at $t = 7$ s.**
>
> At $t = 4$ s the situation is risky, but one list still explains every promise: records 1 to 7, then "12A is Ana's" as record 8. The C side simply has not seen record 8 yet.
>
> At $t = 7$ s, C promises a *different* record 8. No single list can hold both at position 8 while agreeing with both nodes.
>
> If you chose $t = 4$ s, you picked the moment the danger was set up. If you chose $t = 8$ s, you picked further damage to a history that had already split.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Watch the messages

A crossed arrowhead marks a message that never arrives.

```mermaid
sequenceDiagram
    participant X as A-side clients
    participant A as Node A
    participant B as Node B
    participant C as Node C
    participant DE as Nodes D and E
    participant Y as C-side client
    Note over A,DE: Just after 1 s the link between the two groups breaks
    X->>A: Book 12A for Ana
    A->>B: Copy of record 8
    B-->>A: Stored
    A-xC: Copy of record 8
    A-xDE: Copy of record 8
    Note over A: 4 s, removes C, D, E from alive list
    A-->>X: OK, 12A is Ana's
    Note over C: 6 s, no heartbeat from A, takes over
    Y->>C: Book 12A for Ben
    C->>DE: Copy of record 8
    DE-->>C: Stored
    C-->>Y: OK, 12A is Ben's
    X->>A: Book 14C for Cy
    A->>B: Copy of record 9
    B-->>A: Stored
    A-->>X: OK, 14C is Cy's
```

#### Step 2: Compress it into a table

The record's number is its log sequence number. Each side hands out the next number from its own log.

| Time | Event | Log on A and B | Log on C, D, E | One history? |
| --- | --- | --- | --- | --- |
| 1 s | Link breaks | 1–7 | 1–7 | Yes |
| 4 s | A replies OK to Ana | 1–7, **8 = Ana** | 1–7 | Yes |
| 6 s | C takes over | 1–7, 8 = Ana | 1–7 | Yes |
| 7 s | C replies OK to Ben | 1–7, 8 = Ana | 1–7, **8 = Ben** | **No** |
| 8 s | A replies OK to Cy | 1–7, 8 = Ana, 9 = Cy | 1–7, 8 = Ben | No |

The state reached at 7 s is called **divergent acknowledged writes**: each side holds a write it promised to a client, and the other side does not have it. The common name for two nodes both acting as primary is **split-brain**.

#### Step 3: State the rule

A list $H_1$ is a **prefix** of $H_2$, written $H_1 \preceq H_2$, when $H_2$ begins with all of $H_1$ in the same order. For example, `[1, 2]` is a prefix of `[1, 2, 3]`, but `[1, 3]` is not.

Let $H_1$ and $H_2$ be the two sides' logs, each cut off after its last acknowledged record. A single consistent history survives only while

$$
H_1 \preceq H_2 \quad \text{or} \quad H_2 \preceq H_1
$$

**The first breaking acknowledgment is the first OK after which neither statement is true.**

#### Worked Example: the full autopsy

**Symptom:** Ana and Ben both hold a confirmation for seat 12A.

| Step | What you do | Why |
| --- | --- | --- |
| 1. List rival causes | Data race on one node; write lost in a crash; split-brain | All three can produce "the booking system disagrees with a customer" |
| 2. Test the data race | The two OKs came from different machines, each with its own log | Threads on separate machines share no memory, so no mutex or interleaving explains this |
| 3. Test the lost write | Both records are present and durable on their nodes | Nothing disappeared, so missing `fsync` is not the cause |
| 4. Confirm split-brain | Record 8 differs between A and C, and their heartbeats stop in both directions at the same time | This is the failure signature: two acknowledged writes in one position |
| 5. Find the first break | Walk the OKs in time order and apply the prefix test after each | The first failure is where prevention had to act |

The result of step 5 is the OK to Ben at 7 s.

One limit on step 5: clocks on different machines can disagree, so their timestamps alone may order two close OKs wrongly. In a test harness that runs all five nodes on one machine, you record the true order. The fact that the logs diverged needs no clock at all.

### First-Principles Mechanism & Misconceptions

#### The bug in code

```c
/* non-primary node, on every timer tick */
if (now - last_primary_heartbeat > FAILOVER_MS)
    is_primary = true;                 /* silent is treated as dead */

/* primary, on every timer tick */
for (int p = 0; p < NPEERS; p++)
    if (now - last_heard[p] > DROP_MS)
        alive[p] = false;              /* same mistake, other direction */

if (held_by_self_and_all_alive(lsn))
    reply_ok(client_fd);
```

Both sides make the **same** inference. C concludes that A is dead, and A concludes that C, D and E are dead. The alive list shrinks until each side only needs agreement from itself and its neighbours.

#### Misconception 1: "A node that stops answering has crashed"

**Predict.** C has heard nothing from A for 5 s. What does C now know about A?

**Refute.** Each of these produces exactly the same silence at C:

| What is really happening | Can A still serve clients? |
| --- | --- |
| A's process crashed | No |
| The link between A and C is cut | Yes |
| Messages are badly delayed | Yes |
| Only the A-to-C direction is broken | Yes |
| A is stalled (lock convoy, very slow `fdatasync`) | Not now, but it can resume |

**Repair.** Replace "A crashed" with "A is **unreachable** from here, for this long." *Crashed* is a fact about A. *Unreachable* is a fact about the path and the observer's patience. A shorter timeout does not turn one into the other. A safe design must stay correct even if the silent node is alive and serving.

#### Misconception 2: "A cut-off primary knows it has been replaced"

**Predict.** At $t = 10$ s, what can A observe that tells it C has taken over?

**Refute.** Nothing. A sees B answering and C, D, E silent. That is identical to the world where C, D and E all crashed. The news of the takeover would have to cross the very link that is broken. So A's `is_primary` stays `true`, and its write for Cy is a **stale write**: one accepted by a primary that has already been replaced.

**Repair.** Never rely on the old primary being told to stop. It must be unable to send an OK unless enough other nodes support that particular write.

#### The first fix, and its limit

Require a **majority** before any OK: 3 of the 5 nodes must hold the record on disk. The alive list no longer shrinks the requirement.

- The A side has 2 nodes, so it can never reach 3. Ana gets no OK.
- The C side has 3 nodes, so it can OK Ben's booking.
- Any two majorities of five share at least one node, since $3 + 3 > 5$.

This closes our trace. It is **not** a complete safe failover:

- A new primary might itself be missing an acknowledged record that another member of the majority holds. It must recover that record before serving.
- If links are partly restored or a stalled primary wakes, nodes that accepted the new primary must refuse the old one.

Building those two protections is the work of later units.

#### Faded Example

Same design and partition, but Ana never books. The C-side client gets "12A is Ben's" at 7 s. A's client then gets "14C is Cy's" at 8 s.

> [!question] Fill the gaps
>
| Time | A-side log | C-side log | Is one a prefix of the other? |
| --- | --- | --- | --- |
| 6 s | 1–7 | 1–7 | Yes |
| 7 s | ? | ? | ? |
| 8 s | ? | ? | ? |
>
> Name the first breaking OK.

> [!check]- Answer & Why
>
| Time | A-side log | C-side log | Prefix? |
| --- | --- | --- | --- |
| 7 s | 1–7 | 1–7, 8 = Ben | Yes, the A side is a prefix |
| 8 s | 1–7, 8 = Cy | 1–7, 8 = Ben | No |
>
> **The OK to Cy at 8 s** breaks history. Here the stale write itself is the first break. The seats differ, but both records claim position 8, and A's state does not include Ben's booking. You cannot memorise "the new primary's first OK is the break." You have to run the prefix test.

### Contrasting Cases

| Case | What happens | Divergent acknowledged writes? | Why |
| --- | --- | --- | --- |
| **A truly crashes**, then C takes over | A sends nothing further | No | Every earlier OK waited for all live nodes, so C has those records |
| **Partition, naive rules** | A and C both send OKs | Yes | Two groups each decide the other is dead |
| **Partition, majority rule** | Only the C side sends OKs | No | Two nodes cannot make a majority of five |
| **Non-example: race on one node** | Two threads both see 12A free and log records 8 and 9 | No | One history exists and it is wrong for the application: a check-then-write race |

The first row explains why naive failover ships: the test "kill the primary and watch another take over" passes. The test that exposes it keeps **both** processes running and cuts the path between them.

The third row has a price. A-side clients cannot complete bookings during the partition. That is the CAP trade-off made concrete: availability on the small side is given up to protect one history.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why C cannot tell that A is alive, and why A cannot tell that it has been replaced.

> [!check]- Answer & Why  
> C's only evidence about A is the messages it receives. A crash, a cut link and a long stall all produce the same absence. A faces the mirror image: the silence of C, D and E looks like their crash, and any notice of replacement cannot cross the broken link. Neither node is malfunctioning in its reasoning about messages. The error is treating silence as proof of death.

> [!question] 2. Discrimination  
> Which of these has divergent acknowledged writes?
>
> - (i) One node's log holds two bookings for 12A, at records 8 and 9, both acknowledged.
> - (ii) A's record 8 and C's record 8 differ, and both were acknowledged.
> - (iii) A's record 8 and C's record 8 differ, and only C's was acknowledged.

> [!check]- Answer & Why  
> **Only (ii).** In (i) there is one history, so look for a race or a missing check on that node. In (iii) the disks disagree, but every *promise* fits one list, the one containing C's record. A's record can be discarded without breaking an OK. Different bytes on disk are not enough; the test concerns acknowledged records.

> [!question] 3. Novel transfer  
> An inventory service has three replicas: P (primary), Q and R. **No link is ever cut.** P stalls for 8 s in a lock convoy. Q takes over at 5 s and at 6 s replies OK to "item 40 sold to X", stored on Q and R. At 8 s P wakes, runs its timer check first, finds Q and R silent for more than 3 s, removes them, and replies OK to a waiting request: "item 40 sold to Y".
>
> Which OK breaks history? Would requiring 2 of 3 be enough?

> [!check]- Answer & Why  
> **P's OK at 8 s.** Q's OK at 6 s left P's log as a prefix of Q's. P then acknowledges a different record in the same position.
>
> Requiring 2 of 3 stops P from replying alone. It is still **not enough by itself**, because the links are healthy: if R stores any copy that arrives, P plus R makes 2 and the history still splits. R must also refuse copies from the replaced primary.
>
> A stall caused this with no network fault. A performance bug became a correctness bug because the failover rule read "slow" as "dead".

> [!question] 4. Spiral link (ch01.it01 and ch07.it09)  
> Every replica passes your crash-recovery acceptance test. Why did that not prevent the double booking, and what evidence in an autopsy would point you past the storage layer?

> [!check]- Answer & Why  
> Your recovery test checks that **one node** keeps what it acknowledged across a crash. It says nothing about whether two nodes acknowledged compatible things. In the incident, both conflicting records were durable, so recovery would faithfully restore the disagreement.
>
> The evidence that moves you past storage: both records survive on disk (no lost write), they share a log sequence number but differ in content, and each side shows the other's heartbeats stopping. The symptom is a double booking. The root cause is a failover rule that lets two sides acknowledge independently.

### Retention Anchors

**Primitives**

- **Partial failure:** some parts fail while others keep working.
- **Partition:** machines split into groups that cannot reach each other.
- **Unreachable:** no answer *from where I am, within my timeout*.
- **Divergent acknowledged writes:** each side promised something the other lacks.

**Causal edges**

- Link cut → heartbeats stop → each side suspects the other is dead.
- Silence treated as death → two primaries → two records in one position.
- Both acknowledged → no repair can keep every promise about the same seat.
- Majority before OK → the smaller side cannot promise → this trace stays single.

**Refuted**

- ✗ "No answer means crashed." ✓ It means unreachable, cause unknown.
- ✗ "The old primary knows it was replaced." ✓ The news may never reach it.
- ✗ "Durable on every node means consistent." ✓ Two conflicting records can both be durable.

**One test to carry forward:** after each OK, is one side's acknowledged log still a prefix of the other's?
