## Three Disasters in Slow Motion

### Advance Organizer

**Domain position:** Chapter 1, first unit. Earlier work covered unreliable messages, interleaved steps, and state machines. This unit puts **the same data on two computers** and watches what can go wrong.

**Problem solved:** "The system became inconsistent" is too vague to debug or defend. You need to point at one event on a timeline and say *which* disaster happened there, and why.

**Refreshers**

- **Unreliable messages (ch00.it03):** a message can be delayed, lost, duplicated, or reordered, and a timeout only says that no reply arrived in time.
- **Lost update (ch00.it06):** two actors read the same old value, each computes a new one, and the later write erases the earlier effect.
- **Deterministic state machine (ch00.it07):** copies that start in the same state and apply the same commands in the same order end in the same state.

**Working vocabulary:** a *node* is one computer running one process. A *client* sends it requests. A *link* is the network path between two parties.

---

> [!question] Entry Prediction  
> A booking server holds `seats = 5`. To protect it, you add a second server with a full copy. Later the cable **between the two servers** is cut. Both stay powered on, and clients can still reach both.
>
> Which can now happen?
>
> 1. Nothing bad, because the second server is only an extra copy.
> 2. At least one server must have crashed.
> 3. A customer is shown an out-of-date seat count.
> 4. Two bookings are accepted, but the count drops by only one.
>
> Write down your choices and one reason before continuing.

> [!check]- Answer & Why  
> **3 and 4 can happen**, depending on the rules the servers follow. 1 is wrong because two copies can disagree, which one copy cannot do with itself. 2 is wrong because a cut cable changes what messages arrive, not whether a process is running.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete setup

Two nodes, `R1` and `R2`, each hold `seats = 5`. Each is a **replica**: a node keeping its own copy of the same data, updated by messages from the others. The copies are separate variables in separate memories. Changing one does not change the other.

Two clients, Ana and Ben. The design has four rules:

1. Only a replica with `writer = yes` accepts bookings. At the start, that is `R1` alone.
2. The writer applies a booking, sends the new value to the other replica, and replies `ok` **without waiting** for that message to arrive.
3. Either replica answers reads from its own copy.
4. If `R2` sends `R1` a message and no reply arrives before the timeout, `R2` sets `writer = yes`.

Each rule sounds reasonable. Now the link between `R1` and `R2` drops every message in both directions. This is a **network partition**: the network is split so that some running nodes cannot exchange messages with each other.

#### Stage 2: The space-time diagram

Time flows downward. A line ending in `x` is a lost message. A self-arrow is a local step.

```mermaid
sequenceDiagram
    autonumber
    participant A as Ana
    participant R1 as Replica R1
    participant R2 as Replica R2
    participant B as Ben
    Note over R1,R2: Link R1 to R2 is CUT
    A->>R1: book 1 seat
    R1->>R1: seats 5 to 4
    R1-xR2: copy seats=4 (lost)
    R1->>A: ok
    B->>R2: read seats
    R2->>B: 5
    Note over B,R2: STALE READ
    R2-xR1: are you there? (lost)
    R2->>R2: timeout, writer = yes
    Note over R1,R2: SPLIT-BRAIN begins
    B->>R2: book 1 seat
    R2->>R2: seats 5 to 4
    R2-xR1: copy seats=4 (lost)
    R2->>B: ok
    Note over R1,R2: Link HEALS
    R1->>R2: copy seats=4
    R2->>R2: 4 equals 4, keep 4
    Note over R1,R2: LOST UPDATE
```

#### Worked Example: judging every event

"Confirmed" counts bookings whose client has received `ok`. The starred rows are the disasters.

| # | Event | R1 seats / writer | R2 seats / writer | Confirmed | Verdict and causal reason |
| --- | --- | --- | --- | --- | --- |
| 1 | Ana requests a booking | 5 / yes | 5 / no | 0 | Fine. Nothing has changed. |
| 2 | R1 applies it | 4 / yes | 5 / no | 0 | Copies differ, but no client has been promised anything. |
| 3 | Copy to R2 is lost | 4 / yes | 5 / no | 0 | R2 now has no route to learn of the change while the cut lasts. |
| 4 | Ana receives `ok` | 4 / yes | 5 / no | 1 | The write is now **complete**: the system has promised it. |
| 5 | Ben asks R2 to read | 4 / yes | 5 / no | 1 | The read starts *after* the promise. |
| **6★** | R2 replies `5` | 4 / yes | 5 / no | 1 | **Stale read.** The reply omits a completed write. |
| 7 | R2's message to R1 is lost | 4 / yes | 5 / no | 1 | No new wrong answer. |
| **8★** | R2 sets `writer = yes` | 4 / yes | 5 / yes | 1 | **Split-brain.** Two replicas now act as the only writer. |
| 9 | Ben requests a booking | 4 / yes | 5 / yes | 1 | R2 is allowed to accept it by its own rules. |
| 10 | R2 applies it | 4 / yes | 4 / yes | 1 | Computed from a copy missing Ana's booking. This *sets up* the loss. |
| 11 | Copy to R1 is lost | 4 / yes | 4 / yes | 1 | Neither side knows of the other's booking. |
| 12 | Ben receives `ok` | 4 / yes | 4 / yes | 2 | Two promises made. The correct count is $5 - 2 = 3$. |
| 13 | Link heals, R1 sends `4` | 4 / yes | 4 / yes | 2 | A value arrives, with no information about how it was reached. |
| **14★** | R2 keeps `4` | 4 / yes | 4 / yes | 2 | **Lost update.** The single merged count reflects only one of two bookings. |

Event 14 is the trap. Both replicas agree, and both are wrong.

#### Runnable experiment

Each message is compressed to an assignment that happens only if `link_up` is true. Save as `three_disasters.py` and run `python three_disasters.py`.

```python
link_up = True
r1 = {"seats": 5, "writer": True}
r2 = {"seats": 5, "writer": False}
confirmed = 0

def book(replica, other):
    global confirmed
    if not replica["writer"]:
        return "refused"
    replica["seats"] -= 1
    if link_up:
        other["seats"] = replica["seats"]
    confirmed += 1
    return "ok"

link_up = False                      # the partition
print("Ana books at R1:", book(r1, r2))
print("Ben reads at R2:", r2["seats"])
if not link_up:                      # R2 asked R1, timeout fired
    r2["writer"] = True
print("writers:", r1["writer"], r2["writer"])
print("Ben books at R2:", book(r2, r1))
link_up = True                       # heal
r2["seats"] = r1["seats"]            # copy R1's value over R2's
print("after heal:", r1["seats"], r2["seats"], "confirmed:", confirmed)
print("correct count:", 5 - confirmed)
```

> [!question] Predict the output, then change one thing
>
> 1. Write the six output lines before running.
> 2. Delete the line `link_up = False`. Write the six lines again.

> [!check]- Answer & Why  
> **Original:**
>
> 
>
```
Ana books at R1: ok
Ben reads at R2: 5
writers: True True
Ben books at R2: ok
after heal: 4 4 confirmed: 2
correct count: 3
```
>
> **Without the cut:**
>
> 
>
```
Ana books at R1: ok
Ben reads at R2: 4
writers: True False
Ben books at R2: refused
after heal: 4 4 confirmed: 1
correct count: 4
```
>
> The copy reaches R2, so the read is current. R2 never takes over, so only one replica accepts bookings. This script cannot show delay: its copy is instant whenever the link is up.

#### Stage 3: The abstract rules

$A \subseteq B$ means "every item in $A$ is also in $B$". $\not\subseteq$ means at least one item is missing.

**Stale read.** For a read $r$:

$$
\text{confirmed before } r \text{ began} \not\subseteq \text{reflected in } r\text{'s reply}
$$

**Split-brain.** In a design meant to have one writer at a time:

$$
\text{number of replicas acting as writer} \geq 2
$$

**Lost update.** After a step that produces the surviving value:

$$
\text{confirmed writes it should include} \not\subseteq \text{writes it reflects}
$$

| Disaster | What you inspect | Question to ask at each event |
| --- | --- | --- |
| Stale read | A read reply, plus what was promised before the read began | Does this answer omit a completed write? |
| Split-brain | The replicas' roles at one moment | Are two now acting as the only writer? |
| Lost update | A step that overwrites or merges values | Did a confirmed write's effect just disappear? |

The invariant a correct version of this design must keep: **at most one replica confirms writes at a time, every read reflects all writes confirmed before it began, and no confirmed write's effect is discarded.**

---

#### Faded Example: a shared wallet

Same four rules. Both replicas start with `balance = 100`. A withdrawal is accepted if the replica's own balance covers it.

| # | Event | R1 | R2 | Verdict |
| --- | --- | --- | --- | --- |
| f1 | Link between R1 and R2 is cut | 100 | 100 | Partition begins (given). |
| f2 | R2 times out on R1, sets `writer = yes` | 100 | 100 | Split-brain begins (given). |
| f3 | Ben withdraws 80 at R2 and receives `ok` | 100 | 20 | One confirmed write (given). |
| f4 | Ana reads at R1, gets `100` | 100 | 20 | **You decide.** |
| f5 | Ana withdraws 80 at R1 and receives `ok` | 20 | 20 | **You decide.** |
| f6 | Link heals, both see `20`, keep `20` | 20 | 20 | **You decide.** |

> [!question] Faded step 1: f4  
> Name the disaster at f4, if any. R1 was the original writer. Does that matter?

> [!check]- Answer & Why  
> **Stale read.** Ben's withdrawal was confirmed at f3, before Ana's read began, and the reply omits it. Being the original writer gives R1 no knowledge of writes accepted elsewhere. Staleness depends on what the reply is missing, not on which replica sent it.

> [!question] Faded step 2: f5 and f6  
> Which event loses the update? What should the balance arithmetic give, and what does that reveal?

> [!check]- Answer & Why  
> **f6 loses the update.** At f5 the two withdrawals still exist separately, one on each replica. At f6 they collapse into a single balance reflecting only one. The arithmetic is $100 - 80 - 80 = -60$: the system approved 160 from a wallet holding 100. Replaying both withdrawals during the merge would recover the record, but it could not take back the second approval.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. Replicas have separate memories, so one learns of another's change **only through a message**.
2. A partition stops those messages.
3. A replica that keeps answering during the partition therefore answers **from possibly incomplete information**.
4. If it only reads, the risk is a stale answer. If it also writes on its own authority, the copies' histories can fork.
5. A merge that keeps one value, without accounting for both histories, erases work.

The partition does not by itself cause any disaster. The **rule that lets a replica act anyway** completes the chain.

#### Misconception 1: "Adding a second copy automatically makes a system safer"

> [!question] Predict  
> Suppose each node is down with probability 0.01, independently. The chance that both are down is $0.01 \times 0.01 = 0.0001$. Does this show the two-replica system gives correct answers more often?

> [!check]- Answer & Why  
> **No.** The number describes how often *no node is running*. It says nothing about whether a running node's answer is right. In the worked trace both nodes were running the whole time and produced a stale read, split-brain, and a lost update.

**Refute:** one server with atomic bookings could not have returned `5` after confirming Ana's booking. Adding the second replica and its rules created that possibility.

**Repair:** a second copy can protect against specific failures, such as one disk dying after the data has reached the other disk. It also adds a new way to be wrong: the copies can disagree. Whether the system is better overall depends on the rules for confirming, reading, and taking over. Copies sharing one power strip are also a correlated failure domain, so even the multiplication above would not apply.

#### Misconception 2: "A network partition means a node has crashed"

> [!question] Predict  
> From event 3 to event 12 in the trace, how many of the two replica processes were stopped?

> [!check]- Answer & Why  
> **Zero.** R2 answered Ben's read and accepted his booking. A crashed process can do neither.

|  | Crashed process | Partitioned node |
| --- | --- | --- |
| Running? | No | Yes |
| In-memory state | Lost | Kept |
| Can answer clients it can reach? | No | Yes |
| Can change its own copy? | No | Yes |
| What is broken | The node's process | Communication between nodes |

**Repair:** a partition is a fact about **links**, not about a node's health. The partitioned node is the more dangerous case here because it can still make promises. What a node should conclude when it hears nothing is the subject of the next unit.

#### Boundary conditions

- **Cut model:** this unit assumes total loss in both directions between replicas, with clients unaffected. Real networks can also lose traffic one way or between only some pairs.
- **Stale reads need no partition.** A merely delayed copy message is enough.
- **Stale is relative to a promise.** A read overlapping a write that is not yet confirmed is not stale by this unit's definition. Some applications, such as an approximate view counter, tolerate stale reads on purpose.
- **Split-brain assumes a one-writer design.** Designs that intentionally accept writes on every replica need an explicit merge rule. Usage of the term varies.
- **Timeline order is the observer's.** The diagram shows an all-seeing view that neither replica has during the cut.

#### What a defence costs

| Rule change | Prevents | Price during a partition |
| --- | --- | --- |
| R2 never takes over by itself | This split-brain | If R1 really is dead, no bookings are accepted until someone intervenes. |
| R1 sends `ok` only after R2 confirms it stored the value | Stale reads at R2, provided R2 also never takes over | R1 cannot complete any booking. |
| Only R1 answers reads | Stale reads from R2, provided R2 also never takes over | Clients who cannot reach R1 cannot read. |

---

### Contrasting Cases

| Case | Partition? | Stale read? | Split-brain? | Lost update? |
| --- | --- | --- | --- | --- |
| **A.** Worked trace: cut, R2 reads and takes over | Yes | Yes | Yes | Yes, at the merge |
| **B.** No loss, copy arrives 10 s late, Ben reads R2 after Ana's `ok` but before it arrives | No | **Yes** | No | No |
| **C.** Cut, R2 refuses all reads and writes (**non-example**) | Yes | No | No | No |
| **D.** One server, two clients interleave read then write | No | No | No | **Yes** |
| **E.** R2's process crashes, R1 serves everyone (**non-example**) | No | No | No | No |

- **A vs C:** same broken link, different rules, different outcome. C pays by refusing service at R2.
- **A vs B:** a stale read does not reveal whether a message was lost or only late.
- **A vs D:** lost updates are not unique to replication. Replication adds a new route to them.
- **C vs E:** clients see R2 give no useful answer in both, but in C it is running and in E it is not.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain in your own words how a partition can lead to a lost update. Include the rule that must be present, and explain why two equal replica values do not prove correctness.

> [!check]- Answer & Why  
> Replicas learn of each other's writes only through messages. A partition blocks them. If a rule lets both sides accept writes, each computes from a history missing the other's write. A merge that keeps one value then erases an effect. Equal values can come from **different histories**: each replica subtracted one seat once, giving `4` and `4`, while two subtractions require `3`.

> [!question] 2. Discrimination: find the first stale read  
> Both replicas start with `title = "A"`. The link between them is cut.
>
> - q1: Ana asks R1 to set `title = "B"`
> - q2: R1 applies it, and its copy message is lost
> - q3: Ben asks R2 to read
> - q4: R2 replies `"A"`
> - q5: Ana receives `ok`
> - q6: Ben asks R2 to read
> - q7: R2 replies `"A"`

> [!check]- Answer & Why  
> **q7.** The read that started at q6 began after the write was confirmed at q5, so its reply omits a completed write. q4 returns the same text but is **not** stale: its read began before any `ok`, so nothing had been promised. There is no split-brain, because R2 never acted as writer.

> [!question] 3. Novel transfer: a door lock  
> A head office and a warehouse each hold a replica of the list of valid staff badges. The link between them is cut. An administrator revokes a lost badge at head office and sees "done". An hour later, someone uses that badge and the warehouse door opens.
>
> Name the disaster and the exact event. Then give one rule change and its price.

> [!check]- Answer & Why  
> **Stale read**, at the event where the warehouse replica replies "valid" to the door. The door is the client, and the revocation was confirmed before the door asked. It is not split-brain: the warehouse changed nothing.
>
> **One defence:** the warehouse asks head office on every badge check and keeps the door shut if the timeout fires. Price: valid staff are locked out during a cut.  
> **Another:** head office reports "done" only after the warehouse confirms. Price: a badge cannot be reported revoked during a cut, so a guard or another manual step is needed.

> [!question] 4. Hostile reviewer: three replicas  
> A colleague proposes R1, R2, and R3, with a write confirmed only after 2 of the 3 have stored it. A cut separates `{R1}` from `{R2, R3}`. They claim: "No disaster from this unit can occur." Attack or defend.

> [!check]- Answer & Why  
> **The claim is too strong.** R1 can reach only itself, one of three, so it cannot confirm writes. R2 and R3 form a majority and can. Two separate groups cannot both contain 2 of 3 members, so this cut cannot produce two sides confirming writes.
>
> R1 can still return a **stale read** if it answers from its own copy after the other side confirms a write. Also, overlapping majorities are not a complete design: the shared member needs a rule for whose write to accept, and a merge or takeover rule must not discard confirmed values.

> [!question] 5. Spiral link: compare-and-set (ch00.it06, ch00.it07)  
> A reviewer says: "We fixed lost updates with atomic compare-and-set. Each replica runs `CAS(seats, 5, 4)`, so the partition is harmless." During the cut, what does each call return? What do the two logs look like?

> [!check]- Answer & Why  
> **Both calls succeed**, because each replica's own copy still reads `5` when its call runs (if R1's copy message is lost). Atomicity prevents interleaving **on one copy**. It does not compare against a copy in another memory.
>
> R1's log holds Ana's booking and R2's log holds Ben's. Determinism promises equal state from the same ordered log. It does not promise that equal state implies the same log, and here `4 = 4` hides two different histories.

---

### Retention Anchors

**Primitives**

- **Replica:** a node with its own copy of the same data, updated by messages.
- **Network partition:** running nodes split so that some cannot exchange messages.
- **Stale read:** a reply that omits a write confirmed before the read began.
- **Split-brain:** two replicas acting as the only writer at the same time.

**Causal edges**

- Copy delayed or lost, plus a read from the lagging replica → stale read.
- Partition, plus a unilateral takeover rule → split-brain.
- Forked writes, plus a merge that keeps one value → lost update.
- Refusing to act during a cut → avoids some wrong answers, at the price of service.

**Refuted misconceptions**

- ~~A second copy is automatically safer.~~ It adds disagreement as a failure, and the rules decide the outcome.
- ~~A partition means a crash.~~ Both sides can be running, answering, and changing data.

**Timeline habit:** at each event ask, in order: *What has been promised? Who is acting as writer? Did a promised effect just disappear?*
