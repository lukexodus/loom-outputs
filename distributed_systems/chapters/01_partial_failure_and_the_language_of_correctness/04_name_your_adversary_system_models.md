## Name Your Adversary: System Models

**Refresher (ch01.it02):** when a timeout fires, you know only that no reply arrived in time, not whether the other node is dead, slow, or unreachable.

### Advance Organizer

"Our system survives one failure" sounds like a fact, but it is unfinished. You need two more answers:

1. **How late can things be?** This is the **timing model**.
2. **How badly can a part misbehave, and how many parts at once?** This is the **fault model**.

Together they form the **system model**: the list of things allowed to happen. A **node** here means one computer or process taking part in the system.

Picture an opponent, the **adversary**, who may do anything on that list, at the worst moment, and nothing off it. A design is only as good as its behavior against that opponent.

This unit sits between "I can't tell slow from dead" and every protocol later in the course. Each of those protocols comes with a system model attached.

> [!question] Entry Prediction  
> Three nodes, A, B and C, each run this code:
>
> 
>
```python
voted_for = load_from_disk()       # None if it never voted

def on_vote_request(value):
    global voted_for
    if voted_for is None:
        voted_for = value
        save_and_fsync(voted_for)  # on disk BEFORE replying
    return "yes" if voted_for == value else "no"
```
>
> A **proposer** is a process asking the nodes to accept a value. A value is **chosen** once 2 *different* nodes say yes to it. The designer claims: "Two different values are never both chosen, even with one faulty node."
>
> Which of these behaviors by node B can break the claim?
>
> 1. B crashes and stays down.
> 2. B crashes and restarts, running the code above.
> 3. B crashes and restarts, but its code kept `voted_for` only in memory.
> 4. B stays up but answers "yes" to every request.
>
> Write down your choices and one reason before opening.

> [!check]- Answer & Why  
> **3 and 4 can break it. 1 and 2 cannot.**
>
> In cases 1 and 2, B never says yes to two different values. It is either silent or consistent. Silence can stop a decision from being reached, but it cannot create a second one.
>
> In cases 3 and 4, B ends up saying yes to both values. All four cases involve "one faulty node", so counting faulty nodes is not enough. You must also say *what kind* of fault.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One voting rule against harsher opponents

**Why the rule works when nodes are well behaved.** Suppose both red and blue were chosen. Each needed 2 of 3 nodes, so the two groups share at least one node. That shared node said yes to both. The code never does that, which is a contradiction.

The argument leans on two assumptions about the shared node:

- it **follows the code**, and
- it **remembers** its vote.

It never mentions how fast messages travel. Attack those two assumptions.

**Worked attack 1: the node forgets** (vote kept only in memory).

| Step | Event | A's vote | B's vote | C's vote |
| --- | --- | --- | --- | --- |
| 1 | Proposer 1 asks A and B for red. Its message to C is lost. | red | red | none |
| 2 | Two yeses, so **red is chosen** | red | red | none |
| 3 | B crashes and restarts. Its memory is empty. | red | **none** | none |
| 4 | Proposer 2 asks B and C for blue | red | blue | blue |
| 5 | Two yeses, so **blue is chosen** | red | blue | blue |

Step 3 causes the damage. The shared node is still there, but its knowledge is not. As in *What a Crash Erases* (ch00.it02), memory vanishes and only data safely flushed to disk with `fsync` survives.

**Worked attack 2: the node lies.** Nobody crashes and no message is lost.

```mermaid
sequenceDiagram
    participant P1 as Proposer 1 (red)
    participant A as A (honest)
    participant B as B (lying)
    participant C as C (honest)
    participant P2 as Proposer 2 (blue)
    P1->>A: vote red?
    A-->>P1: yes
    P2->>C: vote blue?
    C-->>P2: yes
    P1->>B: vote red?
    B-->>P1: yes
    P2->>B: vote blue?
    B-->>P2: yes, contradicting itself
    Note over P1: 2 yeses, red is chosen
    Note over P2: 2 yeses, blue is chosen
```

A and C did everything right. Each proposer also saw a perfectly normal result. The contradiction exists only when you compare what B told each side.

#### Step 2: Concrete. A second claim that depends on time

A **primary** node serves writes. A **backup** takes over if the primary goes quiet.

- The primary sends a heartbeat every 100 ms.
- The designer assumes a message takes at most 50 ms.
- The backup takes over after 200 ms without a heartbeat.
- Claim: "There is never more than one primary."

**Why it can work:** even if one heartbeat arrives instantly and the next takes the full 50 ms, the gap between arrivals is at most $100 + 50 = 150$ ms. That assumes the primary sends on schedule and no heartbeat is lost. So 200 ms of silence means the primary has stopped.

**Attack: the primary freezes.** Programs can pause, for example while the language runtime stops everything to clean up memory.

| Time (ms) | Primary | Backup |
| --- | --- | --- |
| 0 | Sends heartbeat |  |
| 20 |  | Receives it |
| 50 | **Freezes** | Waiting |
| 220 | Still frozen | 200 ms of silence, **becomes primary** |
| 450 | **Wakes, still believes it is primary**, accepts a write | Also accepting writes |

This is **split-brain**: two nodes both acting as primary. The primary did not crash or lie. It was only late.

#### Step 3: Representational. Two separate dials

**Dial 1: timing.** Let $\Delta$ (delta) stand for the longest time one message can take.

| Timing model | What the protocol may assume | What silence tells you |
| --- | --- | --- |
| **Synchronous** | There are known limits on message delay and on how long a node takes to act. They always hold. | With crash faults only and no lost messages, waiting long enough proves a crash. |
| **Partially synchronous** (the version used here) | Known limits hold only after some unknown moment, called **GST** (global stabilization time). Before it, delays can be anything. | A suspicion may be wrong. After GST, waiting long enough is reliable again. |
| **Asynchronous** | No limit on delay or on node speed. | Silence never proves a crash. |

Another standard version of partial synchrony says the limits always hold, but nobody knows their values.

**Dial 2: faults.**

| Fault type | What the faulty part may do |
| --- | --- |
| **Crash-stop** | Follows the code, then halts and never returns. |
| **Crash-recovery** | Halts and may return. Memory is lost, and durably stored data remains. |
| **Omission** | Fails to send or receive some messages, but otherwise follows the code. |
| **Partition** | The network splits nodes into groups that cannot reach each other. It may later heal. |
| **Byzantine** | Anything: lie, send different answers to different peers, corrupt data, pretend to have saved something. |

```mermaid
flowchart BT
    CS["Crash-stop: halts for good"] -->|is a special case of| CR["Crash-recovery: halts, may return"]
    CS -->|is a special case of| OM["Omission: some messages go missing"]
    PT["Partition: all messages between groups go missing"] -->|is a special case of| OM
    CR -->|is a special case of| BZ["Byzantine: may do anything"]
    OM -->|is a special case of| BZ
```

The dials are independent. "Asynchronous with crash-stop faults" and "synchronous with Byzantine faults" are both valid models.

#### Step 4: Abstract. The rule

A complete claim has this shape:

> Under **[timing model]**, with at most **f** of **n** nodes suffering **[fault type]**, and a network that may **[lose, duplicate, reorder, partition]**, the system guarantees **[promise]**.

Model $H$ is **harsher** than model $M$ if it allows everything $M$ allows, and more:

$$
\text{runs allowed by } M \subseteq \text{runs allowed by } H
$$

A **run** is one complete story of what happened, like the traces above. So:

- A promise that holds in every run of $H$ also holds under $M$.
- A promise proved only under $M$ says nothing yet about $H$. To show it fails there, produce **one** run that $H$ allows and that breaks the promise.

---

### First-Principles Mechanism & Misconceptions

#### Why a time limit turns silence into information

You send a request. Under synchrony, the slowest possible reply takes: request travel ($\Delta$), plus handling (at most $s$), plus reply travel ($\Delta$).

$$
\text{timeout} = 2\Delta + s
$$

With $\Delta = 50$ ms and $s = 10$ ms, the limit is $110$ ms. A reply slower than that is impossible, so longer silence means something failed. Without a limit, a dead node and a delayed reply look identical to you. These are the *indistinguishable runs* you met earlier.

> [!question] Faded Example: finish the reasoning  
> Given $\Delta = 30$ ms and $s = 5$ ms:
>
> 1. How long must you wait?
> 2. "After that wait, the node has **crashed for good**." Name the assumptions this needs.

> [!check]- Answer & Why
>
> 1. $2(30) + 5 = 65$ ms, so declare failure only after *more than* 65 ms.
> 2. You need all three: the **time limits hold** (synchrony), messages **are not lost** (no omission or partition), and faulty nodes **do not return** (crash-stop).
>
> Drop any one and the conclusion fails. The reply may be merely late, it may have been lost, or the node may restart.

#### Misconception 1: "Asynchronous just means the network is slow"

> [!question] Predict  
> Network X: every message takes 6 to 8 hours, never longer.  
> Network Y: messages usually take 1 ms, but there is no maximum.  
> Which one is asynchronous? On which can silence prove that a node crashed (assume crash-stop, no loss, and instant handling)?

> [!check]- Answer & Why  
> **Refute:** X is painfully slow and **synchronous**. After more than 16 hours without a reply, the node has crashed. Y is usually fast and **asynchronous**. After any wait you pick, the reply may still be on its way.
>
> **Repair:** asynchrony is about the **absence of a limit you may rely on**, not about average speed. Raising the timeout can make false suspicions rarer, but cannot rule them out. Asynchronous also does not mean "messages never arrive".

#### Misconception 2: "If it survives crashes, it survives bad nodes"

> [!question] Predict  
> Five nodes use the vote-once rule, and 3 yeses choose a value. This survives 2 crash-stop nodes. Does it survive **1** Byzantine node?

> [!check]- Answer & Why  
> **Refute:** no. Let red use {A, B, C} and blue use {C, D, E}. The only shared node is C. If C says yes to both, both values are chosen.
>
> **Repair:** crash tolerance needs the two groups to share a node. Byzantine tolerance needs them to share an **honest** node. Surviving 2 silent nodes says nothing about surviving 1 contradictory one.

#### Boundary conditions: where each model applies and breaks

- **Synchronous** can be reasonable on tightly controlled, dedicated hardware. `[Inference]` On shared networks and machines, pauses and congestion make any fixed limit risky.
- **Partial synchrony** is a common choice for **consensus protocols** (rules that get a group to agree). Raft and Paxos, which you will meet later, assume crash and message faults, not Byzantine ones. Their agreement does not depend on timing, but reaching a decision does.
- **Byzantine** does not require an attacker. A software bug or a flipped bit in memory can produce wrong answers too.
- **Partial defenses help with some faults only.** A **checksum** (a short fingerprint of data) can detect damaged bytes, so you can discard them and treat them as missing. A **digital signature** (a stamp only one node can produce) stops others forging its messages. Neither stops that node from signing both "red" and "blue".
- **Every $f$ is a budget.** If all nodes run the same software, one bug may make all of them faulty together. That is a shared failure domain, and the promise no longer applies.

---

### Contrasting Cases

| What happened | Classification | Deciding feature |
| --- | --- | --- |
| A node's process is killed and never restarted | Crash-stop | Halts permanently |
| Power is cut, and the node reboots and reloads its log | Crash-recovery | Returns with only durable data |
| A faulty network card drops some outgoing replies | Omission | Messages go missing, but the code is obeyed |
| A switch failure separates {A, B} from {C} | Partition | Loss follows a dividing line between groups |
| A flipped bit makes a node report a balance of 9000, not 1000 | Byzantine | Wrong content, with no malice needed |
| **Non-example:** a node answers "no" because it already voted | Not a fault | It is doing exactly what the code says |

> [!question] Faded Example: complete the attack  
> **Design:** a client sends `x = 5` to A, B and C. Each stores it in a dictionary **in memory** and replies OK. After all three OKs, the client reports success. A later read asks **any one** node. No other writes occur.
>
> **Claim:** after success, a read that gets an answer returns 5, even with one faulty node.
>
> - Step 1 (done): under crash-stop, a dead node never answers, and every living node holds 5.
> - Step 2 (done): the harsher ability to try is crash-recovery.
> - Step 3 (yours): write the breaking trace.
> - Step 4 (yours): repair it, then say whether your repair survives a Byzantine node.

> [!check]- Answer & Why  
> **Trace:** all three reply OK. The client reports success. B crashes and restarts with an empty dictionary. A read goes to B, which returns "no value". This is a **stale read**: the answer reflects an older state.
>
> **Repair:** `fsync` the value before replying OK, and reload it before serving reads.
>
> **Against Byzantine:** the repair fails, because B can report 7 whatever is on its disk. Ask all three and accept a value that at least 2 report. Both honest nodes hold 5, so they supply two matching answers, and one liar cannot supply two. This relies on the write having reached all three, which also means a single silent node blocks new writes.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any key.

> [!question] 1. Mechanism recall  
> Why can no timeout, however long, prove a crash in an asynchronous system?

> [!check]- Answer & Why  
> For any wait $T$ you choose, the model allows a run where the node is alive and its reply takes longer than $T$. Up to time $T$, you observe exactly what you would if the node had crashed. A decision based on identical observations cannot be right in both runs.

> [!question] 2. Discrimination  
> Name the fault or timing behavior in each:  
> (a) A node replies correctly, but 40 seconds late, in an asynchronous system.  
> (b) A node tells one peer "I am at version 8" and another "I am at version 3" at the same moment.  
> (c) A node receives requests, but all its replies are dropped.

> [!check]- Answer & Why  
> (a) **Not a fault.** The model sets no limit, so this is allowed timing. Under synchrony with a shorter limit, it would violate the model.
>
> (b) **Byzantine.** It gives contradictory information. Delayed honest messages could make two peers *hear* different versions at different times, but one node cannot honestly *send* both at once.
>
> (c) **Omission** (of its sends). It may still be updating its own state, so "no reply" does not mean "did nothing".

> [!question] 3. Novel transfer: produce the attack  
> A coordinator sends a value to replicas A, B and C.
>
> 
>
```python
count = 0

def on_stored_reply(replica_id):
    global count
    count += 1
    if count == 2:
        tell_client("committed")
```
>
> Claim: "Committed means at least 2 different replicas have stored the value."  
> State a model under which the claim holds. Give a trace under a harsher one. Fix the code and state what the fix still does not cover.

> [!check]- Answer & Why  
> **Holds:** when each replica's reply is delivered at most once and replicas are honest.
>
> **Harsher:** the network may also duplicate messages (ch00.it03).
>
> **Trace:** the sends to A and C are lost. B stores the value and replies. The reply is delivered twice. `count` reaches 2, and the client hears "committed" while only B holds the value.
>
> **Fix:** keep a set of replica IDs, add `replica_id` to it, and commit when its size first reaches 2. Repeats then change nothing, which makes the handling idempotent.
>
> **Not covered:** a Byzantine replica can reply "stored" without storing anything.

> [!question] 4. Novel transfer: size the group  
> Four nodes, 1 may be Byzantine, and a value needs 3 yeses. Honest nodes vote once and remember it. Can two values be chosen? Then explain why waiting for all 3 of 3 nodes is not an equally good design.

> [!check]- Answer & Why  
> Two groups of 3 out of 4 share at least $3 + 3 - 4 = 2$ nodes. At most 1 is Byzantine, so at least one shared node is honest. It will not vote for both, so **two values cannot both be chosen**.
>
> With 3 nodes and 3 required, two values also cannot both be chosen, but one silent faulty node blocks every decision.
>
> In general, to proceed with $f$ nodes silent, you can wait for only $q = n - f$. To share an honest node, you need $2q - n \ge f + 1$. Substituting gives $n \ge 3f + 1$. This counting explains the group size, but it is not a complete Byzantine protocol.

> [!question] 5. Spiral link: disks and messages  
> (a) The vote-once code calls `write` but skips `fsync`. Does a process crash break it? Does power loss?  
> (b) A sender retries until acknowledged, and the receiver uses durable request IDs. Which problem does this hide, and what can it not hide?

> [!check]- Answer & Why  
> (a) After `write` has returned, a **process** crash normally leaves the data with the operating system, which is still running, so the vote survives. **Power loss** can erase it before it reaches disk, and the node can then vote again. "Survives crash-recovery" must say which kind of crash.
>
> (b) It hides **occasional message loss** and repeated delivery, at the price of extra delay. Under synchrony, you need a limit on consecutive losses, or the total delay has no limit. It cannot get through a partition that never heals, and it does not make a lying receiver honest.

---

### Retention Anchors

**Primitives**

- **System model** = timing model + fault model + how many may be faulty.
- **Timing:** synchronous (limits always hold), partially synchronous (limits hold after an unknown point, or exist but are unknown), asynchronous (no limits).
- **Faults:** crash-stop, crash-recovery, omission, partition, Byzantine.

**Cause → effect links**

- A reliable time limit, plus crash-stop and no loss → silence proves a crash.
- A takeover rule depends on that limit → a long pause can cause split-brain.
- A crashed node forgets its vote → two groups can choose different values.
- A lying node is the only overlap → a majority rule fails.

**Refuted misconceptions**

- ✗ "Asynchronous means slow." ✓ It means there is no limit to rely on.
- ✗ "Crash-tolerant means fault-tolerant." ✓ The promise covers only the faults named in its model.

**The reviewer's move:** for each step of a design's argument, ask what it assumes. Then give the adversary the power to violate that assumption, and write the trace.
