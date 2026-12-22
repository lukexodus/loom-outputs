## Raft Terms: Watching Leadership Change

### Advance Organizer

**Where you are:** Chapter 6, Consensus I · Unit 42 of 67.

**What you already have:**

- **Lamport clocks:** each node keeps a counter, and messages carry it so that a receiver can catch up to a larger value.
- **Failover and split-brain:** replacing a silent leader is risky, because the old one may be alive and still acting as leader.
- **Consensus:** nodes must agree on a decision despite failures, without ever deciding two conflicting things.

**The problem this unit solves:** A network cut separates a leader from most of its group, and the majority picks a new leader. The old one has heard nothing. When they reconnect, how do the nodes tell which leader is out of date, without trusting wall clocks?

**Raft** is a consensus protocol: a set of rules that lets a group of nodes agree despite crashes and lost messages. Its answer is a number called the **term**.

### Entry Prediction

> [!question] Entry Prediction  
> Five nodes, A to E. A is the leader. A network partition leaves A and B able to talk only to each other, and C, D and E only to each other. C then becomes leader of the group of three.
>
> While the cut is still in place, what does A believe about itself? Write down your answer and the reason.

> [!check]- Answer & Why  
> **A still believes it is the leader.** A node changes its mind only when something happens to it, such as receiving a message or having a timer run out. The news about C cannot cross the cut, so nothing tells A to stop.

### Concrete-to-Abstract Model

#### The grounded case

Think of each term as a numbered "leadership era." A is leading era 1. It regularly sends a **heartbeat**, a short message meaning "I am the leader and I am still here." Every message carries the sender's term number.

After the cut, C stops hearing heartbeats. Its timer runs out, so it starts era 2 and asks to lead it. D and E can hear C. With C, they make 3 of 5, which is a majority.

```mermaid
flowchart LR
    subgraph S1["Side 1 has 2 of 5 nodes"]
        A["A is leader, term 1"] -->|heartbeat| B["B is follower, term 1"]
    end
    subgraph S2["Side 2 has 3 of 5 nodes"]
        C["C is leader, term 2"] -->|heartbeat| D["D is follower, term 2"]
        C -->|heartbeat| E["E is follower, term 2"]
    end
```

#### Three roles

At any moment, each node is in exactly one role:

| Role | What it does |
| --- | --- |
| **Follower** | Listens. Restarts its timer when it hears from a current leader. |
| **Candidate** | Is trying to become leader for a new term. |
| **Leader** | Sends heartbeats to the others. |

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: timer runs out, term + 1
    Candidate --> Candidate: timer runs out again, term + 1
    Candidate --> Leader: majority backs it
    Candidate --> Follower: higher term seen, or same-term leader heard
    Leader --> Follower: higher term seen
```

In this unit, "majority backs it" is a result that is handed to you. **How** a node decides whether to back a candidate is the subject of the next unit, Winning an Election. Take one promise from those rules as given: **at most one node can win any particular term.**

#### The rules for terms

When a node receives a message, it compares the message's term with its own.

| Message term is | What the receiver does |
| --- | --- |
| **Higher** | Adopts that term and becomes (or stays) a follower. This is **stepping down**. |
| **Equal** | Handles it normally. A candidate that hears from a leader of this term becomes a follower. |
| **Lower** | Refuses it as out of date. The refusal carries the receiver's higher term. A stale reply is simply ignored. |

The same rules as short code:

```python
def on_message(node, msg):
    if msg.term > node.term:
        node.term = msg.term
        node.role = "follower"
    if msg.term < node.term:
        return refuse(node.term)      # stale replies are just dropped
    if msg.kind == "heartbeat" and node.role == "candidate":
        node.role = "follower"
    return handle(msg)

def on_timer_expired(node):
    if node.role != "leader":
        node.role = "candidate"
        node.term += 1
```

#### The invariant

**A node's term never goes down.** Only two lines change `node.term`. One copies a larger number, and the other adds 1. If every step keeps or raises the term, then any sequence of steps does too.

#### Connecting to what you know

| Earlier idea | Similarity | Difference |
| --- | --- | --- |
| Lamport clock | Receiver catches up to a larger number. | A term rises by 1 only when a node starts an election. Receiving copies the number, with no extra +1. |
| Epoch number and fencing token | An old number is refused. | Here the Raft nodes themselves do the checking. |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: cut, election, heal

Notation: **L** = leader, **F** = follower, **Cand** = candidate. The digit is the term, so `L1` means "leader in term 1." Bold marks a change. Routine replies that change nothing are left out. No node crashes in this unit.

**Phase 1: the cut and the election**

| Step | Event | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Start | L1 | F1 | F1 | F1 | F1 |
| 1 | Cut: {A,B} and {C,D,E} | L1 | F1 | F1 | F1 | F1 |
| 2 | A's heartbeat reaches B | L1 | F1 | F1 | F1 | F1 |
| 3 | C's timer runs out | L1 | F1 | **Cand2** | F1 | F1 |
| 4 | C's request for backing reaches D | L1 | F1 | Cand2 | **F2** | F1 |
| 5 | C's request for backing reaches E | L1 | F1 | Cand2 | F2 | **F2** |
| 6 | D's backing reaches C | L1 | F1 | Cand2 | F2 | F2 |
| 7 | E's backing reaches C | L1 | F1 | **L2** | F2 | F2 |

Why each change happens:

- **Step 1:** A cut is not a message, so no node learns anything from it.
- **Step 3:** C has heard no heartbeat for too long. It suspects the leader has failed, raises its term and becomes a candidate.
- **Steps 4 and 5:** Term 2 is higher than 1, so D and E adopt it.
- **Steps 6 and 7:** After step 6, C has only itself and D, which is 2 of 5. After step 7 it has 3 of 5, so it leads.

**Phase 2: two nodes believe they lead**

| Step | Event | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | C's heartbeat reaches D | L1 | F1 | L2 | F2 | F2 |
| 9 | C's heartbeat reaches E | L1 | F1 | L2 | F2 | F2 |
| 10 | A's heartbeat reaches B | L1 | F1 | L2 | F2 | F2 |

B accepts A's heartbeat because the terms match. A and C are both leaders, in **different terms**. A can reach only 2 of 5 nodes, so it cannot gather a majority for anything.

**Phase 3: the heal**

| Step | Event | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 11 | Network heals | L1 | F1 | L2 | F2 | F2 |
| 12 | A's heartbeat (term 1) reaches C | L1 | F1 | L2 | F2 | F2 |
| 13 | C's refusal (term 2) reaches A | **F2** | F1 | L2 | F2 | F2 |
| 14 | C's heartbeat reaches A | F2 | F1 | L2 | F2 | F2 |
| 15 | C's heartbeat reaches B | F2 | **F2** | L2 | F2 | F2 |

- **Step 11:** Healing only makes delivery possible again. A is still `L1`.
- **Step 12:** C sees a lower term and refuses the heartbeat.
- **Step 13:** A sees a higher term and steps down.
- **Step 15:** B catches up as soon as a term-2 message reaches it.

#### Faded step: same heal, different delivery order

> [!question] Complete rows 2 to 4  
> Start from the state after step 10. The network heals, but messages arrive in the order below.
>
| Step | Event | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | C's heartbeat reaches B | L1 | **F2** | L2 | F2 | F2 |
| 2 | A's heartbeat (term 1) reaches B | ? | ? | ? | ? | ? |
| 3 | B's reply reaches A | ? | ? | ? | ? | ? |
| 4 | C's heartbeat reaches A | ? | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Step | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| 2 | L1 | F2 | L2 | F2 | F2 |
| 3 | **F2** | F2 | L2 | F2 | F2 |
| 4 | F2 | F2 | L2 | F2 | F2 |
>
> - **Step 2:** B now has term 2, so it refuses A's term-1 heartbeat. A has not received anything yet, so it is unchanged.
> - **Step 3:** The refusal carries term 2. A steps down, even though B is only a follower. **Any** message with a higher term is enough.
> - **Step 4:** The terms match, and A is already a follower.

#### Misconception repair 1: "Only one node can believe it is leader at any moment"

**False.** Steps 7 to 12 show A and C both holding the leader role. Raft promises at most one leader **per term**, not at most one node that believes it leads at each instant of real time.

This has a practical consequence. A client still connected to A could ask it for data and receive an out-of-date answer, a **stale read**. Term numbers alone do not prevent that, because A has not yet seen the higher one.

#### Misconception repair 2: "A term is a fixed length of time"

**False.** A term is a label that counts upward, with no set duration.

| Situation | What happens to the term |
| --- | --- |
| A healthy leader runs for a month with no election | It stays the same all month. |
| Several elections fail one after another | It can rise several times in a short while. |

Timers decide **when a node tries for a new term**. The term number itself measures no time, so comparing two terms requires no synchronized clocks.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without looking back, explain in two or three sentences how A and C could both be leaders, and what made A stop. Your answer should use the word "term" and should not rely on wall-clock time.

> [!check]- Answer & Why  
> A was elected in term 1 and received nothing from a higher term while cut off, so it kept its role. C was able to win term 2 with a majority on the other side. A stopped only when a message carrying term 2 actually reached it, because that triggers the step-down rule.
>
> If your answer says "A stopped when the network healed," tighten it. Healing changes no node's state; a delivered message does.

> [!question] 2. New situation: one isolated node  
> D leads in term 3, and A, B, C and E follow in term 3. A cut isolates **E alone**. E's timer runs out three times while D keeps leading the other side. Then the network heals, and exactly two messages are delivered:
>
> 1. D's heartbeat reaches E.
> 2. E's reply reaches D.
>
> Give every node's role and term. Is there a leader that all nodes can accept? Did D do anything wrong to lose its role?

> [!check]- Answer & Why
>
| Moment | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Just before the heal | F3 | F3 | F3 | L3 | Cand6 |
| After message 1 | F3 | F3 | F3 | L3 | Cand6 |
| After message 2 | F3 | F3 | F3 | **F6** | Cand6 |
>
> - **E's term:** three timeouts add 1 each, giving 6. Alone, E has 1 of 5, so it can never become leader during the cut.
> - **Message 1:** term 3 is lower than 6, so E refuses it and stays a candidate.
> - **Message 2:** term 6 is higher than 3, so D steps down.
> - **Leader:** there is none at this moment. Stepping down does **not** make E the leader. Any leader with a term below 6 will step down once it hears term 6, so lasting leadership needs term 6 or higher.
> - **D's fault:** none. It was healthy and had a majority. The rule looks only at the number, so a returning isolated node can disrupt a working leader.

### Retention Anchors

**Core primitives**

- **Term:** a number that labels a leadership era and never decreases on a node.
- **Roles:** follower listens, candidate tries to win, leader sends heartbeats.
- **Step down:** on seeing a higher term, adopt it and become a follower.

**Causal edges**

- Silence from the leader → timer runs out → term + 1 → candidate.
- Majority backing → candidate becomes leader.
- Higher term delivered → follower at that term.
- Lower term delivered → refused or ignored; a refusal informs the stale sender.

**Boundary conditions**

- Two leaders can exist at once, but only in different terms.
- A stale leader stays unaware for as long as no higher term reaches it.
- If no connected group has 3 of 5 nodes (for example, a 2 + 2 + 1 split), no new leader can be elected. Terms may keep rising.
- These rules assume nodes follow the protocol. A lying (**Byzantine**) node could announce a huge term and force others to step down.
- This unit traces basic Raft. Some implementations add a pre-check, called **PreVote**, so that an isolated node does not keep raising its term as E did.
