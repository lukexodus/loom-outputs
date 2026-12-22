## CAP and PACELC, Stated Precisely

### Advance Organizer

You have a ladder of consistency models: linearizability, sequential, causal and eventual consistency. This unit asks what the top rung **costs** when data lives on more than one machine.

Three refreshers:

- **Linearizability** (ch04.it02): each operation appears to happen at one instant between its call and its response, so a read that starts after a write has finished must see that write or a later one.
- **System model** (ch01.it04): a statement of what the network, clocks and machines are allowed to do to your protocol.
- **Impossibility by contradiction** (ch00.it09): to show no design can do something, assume one does, then show that this breaks one of its own promises.

You will add three ideas:

1. CAP's precise meaning of **availability**.
2. The **forced choice** during a partition.
3. The trade between **latency** and consistency when there is no partition. *Latency* is the time from a client sending a request to receiving the answer.

The running example is one **register** (a single named value you can read and write) called `x`, initially `0`, with a replica at each of two sites, East and West.

> [!question] Entry Prediction
>
> 1. The link between East and West is cut. Can a clever enough protocol have both sites answer every request and stay linearizable?
> 2. The link is healthy, but a message takes 40 ms to cross it. Can both sites answer reads and writes in 2 ms and stay linearizable?
>
> Write yes or no, plus one sentence of reasoning, for each.

> [!check]- Answer & Why  
> **No to both**, for nearly the same reason. In each case a site must answer *before it can have heard* what the other site did. In case 1 the news is lost. In case 2 it is still travelling. If you said yes to question 2 because "nothing is broken", watch for the second trace below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the link is cut

```mermaid
sequenceDiagram
    participant A as Client A
    participant E as East
    participant W as West
    participant B as Client B
    Note over E,W: Partition: every East-West message is lost
    A->>E: write x = 1
    E--xW: copy of x = 1 (lost)
    E-->>A: OK
    Note over A,B: The write has now completed
    B->>W: read x
    W-->>B: 0 (stale)
```

East answered alone, then West answered alone. Client B's read started after Client A's write finished, yet returned the old value. That is not linearizable.

Could a smarter West avoid this? The worked argument says no.

#### Worked example: the two-sided partition argument

**Claim to destroy:** "My protocol answers every request at both sites, and stays linearizable, even when the link is cut."

| Step | Move | Why this move |
| --- | --- | --- |
| 1 | Cut the link from the start. | The claim says "even when cut", so the adversary may do this. |
| 2 | Run **execution α**: A writes `x = 1` at East. East eventually answers OK. | **East's side.** The claim forces East to answer. |
| 3 | After that OK, B reads `x` at West. West eventually answers. | **West's side.** The claim forces West to answer. |
| 4 | Run **execution β**: the same, except A never writes. B reads at West. | This builds a world West cannot tell apart from α. |
| 5 | Compare what West received in α and β: B's read, and nothing from East. | These are **indistinguishable executions**, so West, following the same rules on the same inputs, gives the same answer. |
| 6 | In β the only correct answer is `0`. So West answers `0` in α too. | β pins down West's behaviour. |
| 7 | In α, `0` was returned by a read that began after `write 1` completed. | This violates the real-time order rule. The claim is false. |

Both sides are needed. East's duty to answer lets the write **finish**. West's duty to answer makes it **speak without knowing**. Remove either duty and the contradiction disappears.

#### Abstract: the CAP theorem

Gilbert and Lynch proved this in 2002, formalising a conjecture by Eric Brewer.

| Letter | Precise meaning in the theorem |
| --- | --- |
| **C** | The register is **linearizable**. |
| **A** | **Every request received by a non-crashed node eventually gets a real response** to that operation. |
| **P** | The network may **lose any number of messages** between nodes, and the guarantees must be judged in those runs too. |

**Theorem:** in an asynchronous network with at least two nodes, no read-write register can guarantee both C and A in all executions when messages may be lost.

Read the A row closely:

- **Every** non-crashed node must answer, including one that is cut off from all the others.
- "Try again later" is not a real response to a read or write. If it counted, a server that always refused would be "available".
- There is **no deadline**. A reply after an hour counts. A reply that never comes does not.

So A is a **liveness** property and C is a **safety** property.

**Why not simply wait for the link to heal?** A node cannot know that it will. A design that waits does answer in runs where the link heals, but in the run where the link stays cut it waits forever, and that one run breaks A. Waiting is choosing C.

#### Concrete again: nothing is broken, only slow

Now heal the link. A message takes 40 ms from East to West, and 1 ms between a client and its own site. Each site answers from its own copy.

| Time (ms) | Event |
| --- | --- |
| 0 | A sends `write x = 1` to East |
| 1 | East applies it, replies OK, and sends a copy to West |
| 2 | A receives OK. **The write is complete** |
| 5 | B sends `read x` to West |
| 6 | West replies `0` |
| 7 | B receives `0`. **Stale read** |
| 41 | East's copy reaches West, too late for B |

No message was lost. The partition argument still works with "lost" replaced by "still in flight".

This gives a rule. Let $d$ be the one-way delay between the sites, and count only time spent at the replicas. For a write at East followed by a read at West to be safe:

$$
t_{\text{East write}} + t_{\text{West read}} \ge d
$$

If the sum were smaller than $d$, a read starting just as the write finished would end before any news of that write could arrive. Here $d = 40$ ms. The waiting can sit on the write, on the read, or be split, but it cannot vanish. Meeting the inequality is **necessary, not sufficient**: the protocol must still use that time correctly.

#### Abstract: PACELC

Daniel Abadi's **PACELC** (article published 2012) puts both situations in one sentence:

> **If** there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse, choose **L**atency or **C**onsistency.

CAP's half is the theorem above. The "else" half names the price you pay every healthy day.

```mermaid
flowchart TD
    Q["Replica must handle a request; its peer may have news it has not heard"] --> D{"Answer now anyway?"}
    D -->|Yes| S["Low latency, but the answer may break linearizability"]
    D -->|No, wait| W{"Does the peer's message arrive?"}
    W -->|"Yes: healthy network"| L["Price paid: latency"]
    W -->|"No: partition persists"| U["Price paid: availability"]
```

---

### First-Principles Mechanism & Misconceptions

#### The causal core

Information moves between machines only in messages. A replica that answers before a message arrives has made its answer **independent of that message**. If the correct answer depends on it, the replica can be wrong. A timeout does not help you find out which case you are in, because it cannot distinguish a cut link from a slow one. It only decides **when you stop waiting**.

#### Boundary conditions: when the theorem applies

| If you change this assumption | What happens |
| --- | --- |
| Ask for eventual consistency instead of linearizability | The theorem no longer forbids answering everywhere. |
| Ask for causal consistency | It can be kept while replicas keep answering, provided each client stays with one replica. |
| Require answers only from the majority side | The theorem permits this. It is useful, but it is not CAP's A. |
| Guarantee no loss and a known maximum delay | A replica can wait a bounded time and then answer, giving both C and A. |
| Use one server with no replicas | It can be linearizable, and every request that *reaches it* is answered. Users cut off from it get nothing, so CAP's A says little about user experience. |

#### Misconception 1: "CAP means pick any two of three"

> [!question] Predict  
> A vendor says, "We picked C and A and gave up P." The link between their two replicas drops. What does their system do?

> [!check]- Answer & Why  
> **Refute:** the label cannot tell you. The link drops whether or not the vendor "picked" it. The software then either answers alone (risking C) or does not answer (losing A).
>
> **Repair:** C and A are **promises your design makes**. P is **something the adversary does**. The correct statement is: *when a partition happens, you cannot keep both promises.* When there is no partition, CAP forbids nothing, and you may have both C and A, at a latency price.

#### Misconception 2: "We can opt out of partitions"

> [!question] Predict  
> "Both replicas are in one rack with two redundant switches, so partitions cannot happen. We are CA." What is wrong?

> [!check]- Answer & Why  
> **Refute:** redundancy lowers the probability, not to zero. A bad firewall rule can block both paths, and one change pushed to both switches is a correlated failure. A long process pause also leaves a healthy peer unable to tell whether the node is cut off.
>
> **Repair:** say "partitions are rare here, and when one happens we do *this*." Brewer's 2017 account of Google's Spanner takes this form: technically CP, described as "effectively CA" because its network makes partitions very rare. Rare is an engineering claim you can measure. Impossible is a claim about your system model that you would have to defend.

---

### Contrasting Cases

All numbers use a 2 ms round trip between a client and its own site, and an 80 ms round trip between East and West.

#### Worked example: auditing Design L

**Design L:** East is the permanent leader. All reads and writes go to East. East applies a write and replies only after West has durably logged it. West never answers from its own copy.

1. **Healthy writes.** An East client pays $2 + 80 = 82$ ms, because East waits for West. A West client pays $2 + 80 + 80 = 162$ ms: one crossing pair to forward the request, another for East's copy and West's acknowledgement.
2. **Healthy reads.** An East client pays 2 ms. A West client pays $2 + 80 = 82$ ms.
3. **Why it is linearizable.** Only East decides what reads return, so there is effectively one copy.
4. **Partition, East side.** Reads still work. Writes block, because West's acknowledgement never arrives.
5. **Partition, West side.** Nothing works, because West cannot reach East.
6. **Verdict.** During a partition it gives up availability. Otherwise it gives up latency. This is **PC/EC**.

Notice the form of the audit: **which operation, at which site, pays what**, first healthy and then partitioned.

#### Side by side

|  | **Design L** (above) | **Design F:** each site reads and writes locally, copies in background | **Design M:** three sites, majority |
| --- | --- | --- | --- |
| Healthy latency | 2 to 162 ms | 2 ms for everything | 32 ms for East clients, 112 ms for West clients |
| Healthy consistency | Linearizable | Stale reads possible | Linearizable |
| West cut off | West gets no answers; East can only read | Both sites answer everything | East and Central work; West gets no answers |
| PACELC | PC/EC | PA/EL | PC/EC |

**Design F** stays available, but its copies drift apart. If it reconciles them by last-write-wins, an acknowledged write can be silently lost.

**Design M** has an East leader and a Central site 30 ms round trip from East. A write waits until two of the three replicas have it, and the leader checks with a majority before answering a read. Assume leader changes are handled correctly. M keeps working through many single-link failures, so operators may call it "highly available". It is still **not CAP-available**: the isolated site does not answer.

#### Non-example: neither C nor A

**Design S:** East is the only leader. It acknowledges writes immediately and copies them to West in the background. West serves reads from its own copy and forwards writes to East.

| Situation | What happens | Verdict |
| --- | --- | --- |
| Healthy | A West read can lag behind a completed write | Not linearizable |
| Partitioned | West reads are stale | Not C |
| Partitioned | West writes get no successful answer | Not A |

"It has replicas, so it must be CP or AP" is false. CAP says you cannot guarantee both. It does **not** say you automatically get one.

#### Faded example: you finish the audit

**Design G:** East is the only writer and acknowledges writes immediately. West forwards reads to East. If East has not replied within 300 ms, West answers from its own copy. West writes are forwarded to East.

> [!question] Fill the blanks
>
> 1. Healthy: a West read takes ___ ms and is linearizable because ___.
> 2. Healthy: an East write takes ___ ms.
> 3. Partitioned: a West read takes about ___ ms and may be ___.
> 4. Partitioned: a West write ___.
> 5. So during a partition G gives up ___, and otherwise it pays ___.

> [!check]- Answer & Why
>
> 1. **82 ms**, because East, the single deciding copy, answers it.
> 2. **2 ms**. East need not wait, since no healthy read is answered from West's copy. The waiting moved onto West reads.
> 3. **About 302 ms**, and it may be **stale**, because East can keep completing writes West never hears about.
> 4. **Gets no successful answer.**
> 5. It gives up **consistency for West reads** and **availability for West writes**. Otherwise West pays **latency** on reads and writes.
>
> One PACELC label hides this split. Also note that a merely slow link (over 300 ms) triggers the stale fallback with no partition at all. Separately, a write acknowledged only by East can be lost if East's storage is destroyed. That is a durability problem, which CAP does not describe.

---

### Exit Check (Unassisted Production)

Close the material above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Reconstruct the two-sided partition argument: the three promises or assumptions, the two executions, and the contradiction. Then explain why "wait until the link heals" does not escape.

> [!check]- Answer & Why  
> Assume a register that is linearizable and answers every request at every non-crashed node, on a network that may lose messages. Cut East from West. In α, write `1` at East, which must answer. Then read at West, which must answer. In β, omit the write. West receives the same inputs in both, so it returns the same value. That value must be `0` in β, so it is `0` in α, after `write 1` completed. Contradiction.
>
> Waiting fails because the link may never heal, and then the waiting request is never answered. The key points are that **both** sides are obliged to answer and that West **cannot distinguish** α from β.

> [!question] 2. Discrimination  
> Which are CAP-available, and which are linearizable?
>
> (a) A three-node majority system whose isolated node replies "try again later".  
> (b) Two replicas that each always answer from local state and copy in the background.  
> (c) A two-node system where every request waits, however long, for the peer before doing anything. Assume it is linearizable.

> [!check]- Answer & Why  
> (a) **Not available.** An error is not a real response to the operation. It can be linearizable if the majority side is built correctly.  
> (b) **Available, not linearizable.** The delayed-copy trace applies even on a healthy link.  
> (c) **Not available.** It is linearizable by assumption, but a permanent partition leaves requests unanswered forever. No error message is needed to lose A.

> [!question] 3. Novel transfer: be the hostile reviewer  
> A ticket seller has two regions with a 60 ms one-way delay between them. The proposal: "Both regions always accept bookings, confirm in under 20 ms, and never sell a seat twice." Booking is a compare-and-set from `free` to `sold`. Break the proposal, then offer a design you can defend, stating what it gives up.

> [!check]- Answer & Why  
> **Healthy link:** two customers book the same seat at the same moment, one per region. Each region confirms within 20 ms, before the other's message (60 ms) can arrive. Both say yes, so the seat is sold twice.
>
> **Partition:** the news never arrives, so if both regions must answer every booking, the same double sale occurs.
>
> **One defensible design:** a single leader region decides all bookings. The other region forwards to it, pays at least the 120 ms round trip, and cannot confirm bookings during a partition. Seat-map browsing is served locally, fast and always answered, but possibly stale. The booking itself rechecks at the leader, so a stale map causes a rejected attempt, not a double sale. This design gives up the 20 ms target for remote bookings and their availability during partitions, and gives up linearizability for browsing.
>
> If you wrote only "it violates CAP", that is incomplete: the 20 ms claim fails **without any partition**.

> [!question] 4. Spiral link  
> (a) How does this argument resemble the one in *Two Generals: A Goal No Protocol Reaches*, and how does it differ?  
> (b) Which choice during a partition can produce the split-brain of *Three Disasters in Slow Motion*?

> [!check]- Answer & Why  
> (a) **Alike:** both use a lossy link and a party that cannot tell two executions apart, and both are escaped only by changing the assumptions or weakening the goal. **Different:** Two Generals turns on never knowing whether the last message arrived, so no finite exchange gives both sides certainty. CAP cuts all cross-site messages and shows that a required reply must then be uninformed.
>
> (b) Letting **both sides accept writes, or both act as leader**, without hearing from each other. Their histories diverge. Refusing on at least one side prevents it, at the cost of availability there.

---

### Retention Anchors

**Primitives**

- **CAP availability:** every request to every non-crashed node eventually gets a real response.
- **CAP consistency:** linearizability, not any weaker model.
- **Partition:** a behaviour of the adversary, not a feature you select.

**Causal edges**

- Must answer on both sides + no messages between them → stale answer possible → not linearizable.
- Keep linearizability during a partition → some request goes unanswered.
- Healthy but delayed link → answering before news arrives risks staleness → linearizability costs latency.
- Timeout expires and the replica answers alone → it has traded consistency for an answer.

**Refuted**

- ~~Pick any two of three.~~ The forced choice between C and A arises during partitions.
- ~~We can opt out of partitions.~~ You can make them rare and decide what happens when they occur.
- ~~Every replicated system is CP or AP.~~ It can be neither.

**Reviewer's question:** *for each operation at each site, what happens when the peer's message is late, and what happens when it never comes?*

**Next:** Quorum Reads and Writes in Replication Without a Single Leader.
