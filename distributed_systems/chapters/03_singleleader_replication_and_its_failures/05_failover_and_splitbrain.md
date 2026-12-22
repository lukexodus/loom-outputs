## Failover and Split-Brain

### Advance Organizer

**Where you are.** In single-leader replication, one node (the **leader**) accepts all writes and sends them, in order, to **followers** that keep copies. This unit asks what happens when the leader stops answering.

**Three refreshers:**

- **Majorities overlap (ch00.it10):** any two groups that each contain more than half of the nodes share at least one node.
- **Slow or dead? (ch01.it02):** a timeout tells you that you heard nothing in time, not *why* you heard nothing.
- **What does OK promise? (ch03.it02):** an **asynchronous** OK means the leader saved the write but followers may not have it, while a **synchronous** OK waits for follower confirmation.

**The problem.** A system with no working leader cannot accept writes, so we replace the leader. This replacement is called **failover**. It restores progress (a *liveness* goal), but done carelessly it breaks promises already made to clients (a *safety* violation). This is the split-brain disaster from *Three Disasters in Slow Motion*, now examined step by step.

> [!question] Entry Prediction  
> Node N1 is the leader and uses asynchronous OKs. It freezes for 30 seconds. After 10 seconds of silence, the most up-to-date follower, N2, is made leader. Then N1 resumes.
>
> Write down your answers before continuing:
>
> 1. What does N1 believe its role is?
> 2. If a client now sends N1 a write, what reply can the client get?
> 3. Are all writes that N1 said OK to before freezing now safe?

> [!check]- Answer & Why
>
> 1. **N1 believes it is still the leader.** Its belief is stored in its own memory, and nothing has changed that memory yet.
> 2. **It can get OK.** An asynchronous leader needs no one else's permission to reply.
> 3. **Not necessarily.** "Most up-to-date follower" means the best of the *followers*. It can still be behind the old leader.

---

### Concrete-to-Abstract Model

#### A grounded case: booking seats

Three nodes store seat bookings. Each keeps a **log**, a numbered list of writes in order. A small separate program, the **controller**, watches the leader's **heartbeats** (regular "I'm alive" messages). We assume the controller itself does not fail.

Just before the trouble:

| Node | Position 1 | Position 2 | Position 3 |
| --- | --- | --- | --- |
| N1 (leader) | 1A = Cruz | 2B = Dee | 7C = Ana |
| N2 | 1A = Cruz | 2B = Dee |  |
| N3 | 1A = Cruz |  |  |

Ana has already received OK for seat 7C. Then N1 freezes. Why it froze does not matter here.

**Leader promotion** means turning a follower into the leader. It takes three steps:

1. **Suspect** the leader, because its heartbeats timed out.
2. **Choose** a follower, usually the one with the longest log.
3. **Redirect** followers and clients to the new leader.

Notice that no step requires the old leader to hear or agree to anything.

#### The same case as a space-time diagram

Time runs downward. A crossed arrow is a lost message.

```mermaid
sequenceDiagram
    participant A as Ana
    participant N1 as N1 (old leader)
    participant N2 as N2
    participant N3 as N3
    participant B as Ben
    participant E as Eve
    N1->>N2: pos1 1A=Cruz
    N1->>N3: pos1 1A=Cruz
    N1->>N2: pos2 2B=Dee
    N1--xN3: pos2 2B=Dee
    A->>N1: book 7C
    N1-->>A: OK (saved on N1 only)
    Note over N1: freezes
    Note over N2,N3: heartbeat timeout, N2 is promoted
    B->>N2: book 7C
    N2->>N3: pos2 2B=Dee, pos3 7C=Ben
    N2-->>B: OK
    Note over N1: resumes, still thinks it leads
    E->>N1: book 9D
    N1-->>E: OK
```

Now two nodes are acting as leader and accepting writes. That is **split-brain**.

#### Divergent histories

Two logs have **divergent histories** when they hold *different entries at the same position*.

```mermaid
flowchart LR
    P1["pos 1: 1A=Cruz"] --> P2["pos 2: 2B=Dee"]
    P2 --> X3["pos 3: 7C=Ana (N1 only)"]
    X3 --> X4["pos 4: 9D=Eve (N1 only)"]
    P2 --> Y3["pos 3: 7C=Ben (N2 and N3)"]
```

Being **behind** is different from being **divergent**. A log that is only behind is missing entries at the end, and copying them over fixes it. A divergent log has forked, so repairing it means removing or setting aside entries, some of which a client may have been told were OK.

This trace produces three kinds of damage:

- **Conflicting writes:** Ana and Ben were both told that seat 7C is theirs.
- **Lost writes:** if N2's history is kept, Ana's and Eve's acknowledged bookings disappear.
- **Stale reads:** reading 7C from N1 shows Ana, although Ben's newer booking was acknowledged elsewhere.

#### The epoch number

The nodes need a way to tell an old leader's messages from a new leader's. An **epoch number** is a counter that goes up by one for each new leadership period. (Raft, a protocol for keeping replicated logs in agreement, calls it a *term*.) It is a logical counter, so no clock is involved.

```python
def on_promote_request(node, new_epoch):
    if new_epoch <= node["epoch"]:
        return ("REFUSE", node["epoch"])
    node["epoch"] = new_epoch          # fsync this before answering
    return ("PROMISE", len(node["log"]))

def on_replicate(node, msg_epoch, entry):
    if msg_epoch < node["epoch"]:
        return ("REJECT", node["epoch"])
    node["epoch"] = msg_epoch          # fsync this and the entry
    node["log"].append(entry)          # sketch: assumes entry is next in order
    return ("OK", node["epoch"])
```

A new leader needs a PROMISE from a majority (its own counts). Each node promises a given number at most once. Two majorities share a node, so **two nodes cannot both win the same epoch**.

The order inside `on_promote_request` matters. A node first stops accepting older epochs, *then* reports its log length. An old-epoch write therefore cannot slip in after the report.

#### The invariants

| Statement | Do epochs give this? |
| --- | --- |
| At most one leader is chosen **per epoch** | Yes, with majority promises stored durably |
| A node never accepts a message older than its recorded epoch | Yes |
| At most one node **believes** it is leader at any moment | **No** |
| No two different writes are acknowledged at one log position | **Not by epochs alone** |

The last row is the safety property we actually want. The next example shows what is missing.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the same failover, with epochs, asynchronous OKs

In the table, `e1` means epoch 1, and each name stands for that person's booking.

| Step | Event | N1 | N2 | N3 |
| --- | --- | --- | --- | --- |
| 0 | Before the freeze | e1: Cruz, Dee, Ana | e1: Cruz, Dee | e1: Cruz |
| 1 | N2 and N3 promise epoch 2 | unchanged (frozen) | **e2**: Cruz, Dee | **e2**: Cruz |
| 2 | N2 leads and books Ben | unchanged | e2: Cruz, Dee, Ben | e2: Cruz, Dee, Ben |
| 3 | N1 resumes and books Eve, replies OK | e1: Cruz, Dee, Ana, Eve | unchanged | unchanged |
| 4 | N1 sends its entries, tagged e1 | receives REJECT(2) | rejects | rejects |
| 5 | N1 steps down and copies N2 | **e2**: Cruz, Dee, Ben | unchanged | unchanged |

Why each step goes this way:

1. **Step 1:** N2 and N3 are 2 of 3 nodes, a majority. N2 reports the longer log (2 entries against 1), so it is chosen.
2. **Step 2:** N2 first gives N3 the missing Dee entry, then replicates Ben. N3 was only behind, so copying is enough.
3. **Step 3:** N1 still has `epoch = 1` and has heard nothing newer. Its asynchronous rule lets it say OK immediately.
4. **Step 4:** the check `1 < 2` rejects the messages. Ana's and Eve's entries cannot land on N2 or N3.
5. **Step 5:** the rejection carries the number 2. **This is how N1 finds out** it was replaced. Its Ana and Eve entries are removed from the log (a careful system saves them for a human to review).

**Result:** the epoch check kept the new history clean, but **Ana and Eve were both told OK and both lost their bookings**. The rejection reached N1 after it had already replied to Eve.

#### What an epoch number does and does not prevent

| It does prevent | It does not prevent |
| --- | --- |
| A node that knows epoch 2 accepting epoch 1 entries | The old leader believing it still leads |
| Two winners for the same epoch (with majority promises) | The old leader accepting requests and replying on its own |
| An old leader changing the logs of those updated nodes | Loss of writes that existed only on the old leader |
|  | Stale reads served by the old leader |
|  | Acceptance by a node that has not heard of epoch 2 |

#### Faded practice: change the OK rule

Now the leader replies OK only after **it and at least one follower** have saved the write, which is 2 of 3 nodes. All logs start with just `1A = Cruz`. A **network partition** (a break that stops messages between groups of nodes) separates N1 from N2 and N3. Clients can still reach both sides. N2 is promoted with epoch 2, using promises from N2 and N3.

> [!question] Complete steps B, C, and D  
> **A (done for you).** Ben asks N2 for 7C. N2 saves it and sends it to N3 with epoch 2. N3 replies OK. Two nodes have it, so **Ben gets OK**.
>
> **B.** Eve asks N1 for 9D. What happens to N1's log, and what reply does Eve get?
>
> **C.** Before the partition heals, Gus asks N1 who holds 7C. What does he see?
>
> **D.** The partition heals and N1 sends Eve's entry to N3, tagged epoch 1. What happens?

> [!check]- Answer & Why  
> **B.** N1 appends Eve's entry to its own log, but its messages cannot reach a follower. With only 1 of 3 copies, it **must not reply OK**. Eve times out. From her side, the outcome is unknown.
>
> **C.** He sees **7C as free**, although Ben already received OK. This is a stale read. Requiring 2 copies protects writes, but Gus's read asked only N1.
>
> **D.** N3 replies **REJECT(2)**. N1 records epoch 2, steps down, removes the unacknowledged Eve entry, and copies Ben's. No promise is broken, because Eve was never told OK. She can retry at N2, using the same request ID so that a retry cannot book twice.

#### Why the 2-of-3 rule helps

Consider this first failover. The nodes that saved an acknowledged write and the nodes that promised epoch 2 are both majorities, so some node belongs to both. There are only two possible orders at that node:

- **It saved the write before promising.** The write is in the log it reports. All epoch 1 logs are copies of the start of N1's log, so the longest reported log contains the write.
- **It promised before the write arrived.** It rejects the write, so it cannot count toward OK.

So every acknowledged write reaches the new leader. The protection comes from **epochs, majority promises, majority saves, and choosing the right log together**.

#### Misconception repair

> **"The old leader knows it has been replaced."**

It knows only what has arrived in its own memory. A replacement notice can be delayed or lost, and a frozen node cannot process it. In the worked example, N1 accepted Eve's booking *after* N2 had already taken over. Design as if the old leader will keep acting until a message tells it otherwise.

> **"Promoting the most up-to-date follower prevents split-brain."**

Choosing well decides **which writes the new leader starts with**. It does nothing to **stop the old leader**. N2 was the best follower, yet it lacked Ana's write, and N1 still accepted Eve's. These are two separate problems.

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Causal explanation  
> Explain why an epoch number can stop an old leader from changing a follower's log, yet cannot stop that old leader from telling a client OK.

> [!check]- Answer & Why  
> The check runs **at the receiver**, when a message arrives. A follower that has recorded epoch 2 compares and rejects epoch 1. The old leader's reply to a client passes through no such follower if the OK rule is asynchronous. The old leader consults only its own memory, which still says epoch 1. If the OK rule instead requires a majority to save the write, the reply now depends on receivers that check epochs.

> [!question] 2. Hostile review of a new design  
> A print-job service has five nodes, N1 to N5, with N1 leading. A job gets OK once **the leader and one follower** have saved it. Promotion needs promises from **three** nodes, and the longest log among those three wins. Epochs are stored durably. The designer says, "Epochs make this safe."
>
> Produce a trace that proves the designer wrong, then propose a fix.

> [!check]- Answer & Why  
> **Trace:**
>
> 1. A partition splits {N1, N2} from {N3, N4, N5}.
> 2. N3, N4, and N5 promise epoch 2, and N3 is promoted.
> 3. N1 accepts job X. N2 has never heard of epoch 2, so it saves X. The client gets **OK**.
> 4. N3 accepts job Y at the same log position. N4 saves it. Another client gets **OK**.
>
> Two different jobs are acknowledged at one position, which violates safety. Every node followed the epoch rule. The problem is that {N1, N2} and {N3, N4, N5} **share no node**, so no one saw both leaders.
>
> **Fix:** require **three** copies before OK. Every such group then overlaps every promotion group of three. N1 and N2 alone can no longer acknowledge anything. The price is that writes wait for one more follower.

> [!question] 3. Transfer: a restart  
> Three nodes use epochs and require 2 copies before OK. To save disk writes, a developer keeps the **epoch in memory only**. Logs are still durable. N3 has just promised epoch 2 to N2. What can go wrong if N3 now crashes and restarts, before receiving anything from N2?

> [!check]- Answer & Why  
> N3 forgets its promise and comes back with an older epoch. If N1, still unaware of epoch 2, can now reach N3, then N3 **accepts N1's epoch 1 write**. N1 counts two copies and replies OK. N2 was chosen before that write existed and does not have it, so the acknowledged write can be discarded.
>
> The majority-overlap argument assumes the shared node **remembers** its promise. That is why the epoch must be fsynced before the node answers.

---

### Retention Anchors

**Core primitives**

- **Leader promotion:** suspect, choose, redirect. The old leader need not take part.
- **Divergent histories:** different entries at the same log position. This is more than lag.
- **Epoch number:** a counter for leadership periods. Receivers reject numbers older than the highest they have recorded.

**Causal edges**

- Timeout → suspicion, possibly false → promotion → possibly two nodes acting as leader.
- OK given before followers have the write → a failover can lose that write.
- Longer timeout → fewer false suspicions, but a longer wait without a leader.
- Majority promises + majority saves + durable epochs + the right log → acknowledged writes survive the first failover.

**Boundary conditions**

- An epoch protects only where it is **received, remembered, and compared**.
- Epochs alone do not prevent stale reads or make an old leader aware of its replacement.
- This model assumes nodes may stall, crash, or lose messages, but do not lie. A lying node could claim any epoch.
- "Longest log wins" was justified only for a **first** failover. After repeated failovers, a long log of never-acknowledged old entries can mislead, so length alone is not a sufficient rule.

**Next:** an old leader can still act on stale belief. The following unit addresses how to limit what it can do.
