## Happens-Before

### Advance Organizer

You have seen two facts. Messages can be delayed, lost, duplicated, or reordered. And last-write-wins (keep the write with the largest wall-clock timestamp) can silently discard an acknowledged write when clocks disagree.

That leaves a problem: **if clocks cannot tell us which event came first, what can?**

This unit answers using only things that cannot be skewed: the order of steps inside one process, and the messages between processes.

| You already know | This unit adds | Why a protocol designer needs it |
| --- | --- | --- |
| Clocks can be wrong | An ordering that uses no clocks | To say which write could have known about which |
| Messages can misbehave | **Causal chain**, **happens-before**, **concurrent** | To spot conflicts that must not be silently discarded |

One word first. An **event** is a single thing that happens at one process: a local step (such as writing a value), sending a message, or receiving a message. Sending and receiving the same message are two different events.

---

Figure 1 is a space-time diagram. Each horizontal line is one process, each dot is an event, and each slanted arrow is a message. Further right means later in real time.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" width="100%" role="img" aria-label="Figure 1: space-time diagram of processes P, Q, R (svg_diagram)">  
<title>Figure 1: three processes and two messages (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.5"><line x1="50" y1="50" x2="640" y2="50" /><line x1="50" y1="130" x2="640" y2="130" /><line x1="50" y1="210" x2="640" y2="210" /></g>  
<g stroke="currentColor" stroke-width="2" marker-end="url(#hb-arrow)"><line x1="180" y1="50" x2="314" y2="126" /><line x1="400" y1="130" x2="513" y2="205" /></g>  
<g fill="currentColor"><circle cx="90" cy="50" r="6" /><circle cx="180" cy="50" r="6" /><circle cx="560" cy="50" r="6" /><circle cx="130" cy="130" r="6" /><circle cx="320" cy="130" r="6" /><circle cx="400" cy="130" r="6" /><circle cx="250" cy="210" r="6" /><circle cx="520" cy="210" r="6" /></g>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle"><text x="30" y="55">P</text><text x="30" y="135">Q</text><text x="30" y="215">R</text><text x="90" y="34">p1</text><text x="180" y="34">p2</text><text x="560" y="34">p3</text><text x="130" y="153">q1</text><text x="320" y="153">q2</text><text x="388" y="153">q3</text><text x="250" y="233">r1</text><text x="520" y="233">r2</text><text x="262" y="83">m1</text><text x="472" y="164">m2</text><text x="340" y="260">real time → (Figure 1, svg_diagram)</text></g>  
</svg>

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. Which of p1, r1, and p3 *could possibly* have influenced what R knew at r2?
> 2. p3 happens long after q1. Could q1 have influenced p3?

> [!check]- Answer & Why
>
> 1. **p1 and r1 could have. p3 could not.** Information from p1 can travel along P to p2, ride m1 to Q, then ride m2 to R. r1 is an earlier step of R itself. Nothing leaves P after p3, and p3 is even later in real time than r2.
> 2. **No.** No message goes from Q to P at all. Being later does not give P any way to learn what Q did.
>
> If you judged by left-to-right position, keep that instinct in view. This unit replaces it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete failure

A shop's price is stored on two replicas, P and Q. Q's wall clock runs 300 ms slow. Last-write-wins is in use.

| Event | Real time (hidden from nodes) | What happens | Timestamp from the node's own clock |
| --- | --- | --- | --- |
| a | 10:00:00.000 | P accepts `price = 100` | **10:00:00.000** |
| b | 10:00:00.010 | P sends `price = 100` to Q |  |
| c | 10:00:00.050 | Q receives and stores 100 |  |
| d | 10:00:00.100 | A shopkeeper at Q sees 100 and corrects it to `price = 80` | **09:59:59.800** |

Last-write-wins compares the two stamps, keeps 100, and throws away 80. The correction was acknowledged, and it was made *after seeing* the value that beat it.

The timestamps say d came before a. The message path says otherwise:

- a came before b, because both are steps of P in that order.
- b came before c, because a message must be sent before it is received.
- c came before d, because both are steps of Q in that order.

So a came before d, and we proved it without reading any clock.

#### Step 2: The same idea as a picture of arrows

Here is Figure 1 redrawn so that only the two kinds of link remain: "next step in the same process" and "message sent, then received."

```mermaid
flowchart LR
  p1 -->|same process| p2
  p2 -->|same process| p3
  q1 -->|same process| q2
  q2 -->|same process| q3
  r1 -->|same process| r2
  p2 -->|message m1| q2
  q3 -->|message m2| r2
```

A **causal chain** is a path you can walk by following these arrows forward. For example, p1 → p2 → q2 → q3 → r2 is a causal chain from p1 to r2.

#### Step 3: The abstract rule

**Happens-before**, written $a \rightarrow b$ and introduced by Leslie Lamport in 1978, holds in exactly these cases:

1. **Local order:** $a$ and $b$ are in the same process, and $a$ comes first.
2. **Message:** $a$ is the sending of a message, and $b$ is the receipt of that same message.
3. **Chaining:** $a \rightarrow x$ and $x \rightarrow b$ for some event $x$.

Nothing else counts. In other words, $a \rightarrow b$ exactly when a causal chain leads from $a$ to $b$.

Two different events are **concurrent**, written $a \parallel b$, when neither $a \rightarrow b$ nor $b \rightarrow a$.

So any two different events fall into exactly one of three classes: $a \rightarrow b$, $b \rightarrow a$, or $a \parallel b$. The first two cannot both be true, because every link moves forward in real time, so a chain can never loop back.

---

#### Worked example: classifying pairs in Figure 1

**The method:** start at one event and walk forward only, either rightward on its own line or down a message arrow from sender to receiver. Then try from the other event.

| Pair | Walk from first | Walk from second | Verdict | Why this step matters |
| --- | --- | --- | --- | --- |
| p1, r2 | p1 → p2 → q2 → q3 → r2. Found. | Not needed | $p1 \rightarrow r2$ | No direct message from P to R exists. A relay through Q is enough. |
| p1, q1 | Reaches p2, p3, q2, q3, r2. No q1. | Reaches q2, q3, r2. No p1. | $p1 \parallel q1$ | m1 arrives at q2, which is *after* q1. It cannot carry anything back to q1. |
| p3, q1 | Reaches nothing | Reaches q2, q3, r2. No p3. | $p3 \parallel q1$ | These are far apart in real time and still concurrent. |

#### Faded example

A new trace. No clocks are given because none are needed.

| Process | Events, in local order |
| --- | --- |
| X | x1: send m1 to Y; then x2: send m2 to Z |
| Z | z1: receive m2; then z2: send m3 to Y; then z3: write a log line |
| Y | y1: write a log line; then y2: receive m3; then y3: receive m1 |

Notice the reordering: m1 was sent before m2 and m3, yet it reaches Y last.

**Pair (x1, y2), fully worked:** x1 → x2 (local) → z1 (message m2) → z2 (local) → y2 (message m3). So $x1 \rightarrow y2$. This holds even though m1, the message sent at x1, has not arrived yet.

> [!question] Faded step: finish the pair (x1, y1)  
> Walking forward from x1 reaches x2, z1, z2, z3, y2, y3. Does that include y1? ___. Walking forward from y1 reaches ___. Verdict: ___.

> [!check]- Answer & Why  
> It does **not** include y1. From y1 you reach only y2 and y3. Verdict: $x1 \parallel y1$.
>
> y1 is Y's first step, and Y had received nothing before it, so nothing from any other process could have reached it.

> [!question] Your turn: classify (z3, y3)

> [!check]- Answer & Why  
> $z3 \parallel y3$. z3 is the last step of Z and sends nothing, so no chain leaves it. y3 is the last step of Y and also sends nothing. Both have common ancestors (x1 reaches both), but sharing a past does not order two events. You need a chain from one *to the other*.

---

### First-Principles Mechanism & Misconceptions

#### Why these rules and no others

The processes share no memory. Information can therefore move in only two ways: it stays inside a process and is available to that process's later steps, or it travels in a message. A causal chain is a record of such a route. With no chain from $a$ to $b$, the process performing $b$ could not have known anything about $a$.

Concurrency goes further: **the system cannot tell which of the two came first.** In Figure 1, slide p3 left to just after p2, and slide q1 right to just before q2. Now p3 precedes q1 in real time. Yet every process performs the same steps in the same order and receives the same messages. These are indistinguishable executions.

This argument assumes processes have no trustworthy shared clock. A clock with a guaranteed error limit could sometimes reveal real-time order, but that would be extra information outside happens-before.

#### Misconception 1: "Concurrent means at the same instant"

> [!question] Predict  
> A network partition lasts from Monday to Wednesday, and no message or relay crosses it. One side writes on Monday at 09:00. The other side writes on Tuesday at 17:00. Assume perfect clocks. Are the writes ordered or concurrent?

> [!check]- Answer & Why  
> **Refute:** they are concurrent, although 32 hours apart. The Tuesday writer had no way to learn of the Monday write.
>
> **Repair:** read "concurrent" as *neither could have known about the other*. It describes missing paths, not matching times. Events at the very same instant on different processes are concurrent, but most concurrent events need not be simultaneous.

#### Misconception 2: "An earlier timestamp means it could have influenced the later event"

> [!question] Predict  
> R logs event x at 10:00:01. P logs event y at 10:00:09. Both clocks are perfectly accurate, and no causal chain connects x and y. Could x have influenced y?

> [!check]- Answer & Why  
> **Refute:** no. Eight seconds passed, but nothing carried information from R to P.
>
> **Repair:** there is a one-way rule. If $a \rightarrow b$, then $a$ really did occur earlier in real time. The reverse does not follow: earlier in real time does **not** give $a \rightarrow b$. With skewed wall clocks, even the first direction can look broken, as in the price trace, where the cause carried the larger stamp.

#### Boundary conditions

| Situation | What the model says | Where to be careful |
| --- | --- | --- |
| $a \rightarrow b$ | $a$ *could have* influenced $b$ | It does not prove that $a$ *did* cause $b$. |
| Message lost | No receive event, so no link | The sender cannot assume the receiver learned anything. |
| Message duplicated | Each receipt is linked from the one send | A late copy still carries old information. |
| Communication outside the diagram (a phone call, a shared external store) | Invisible | A real influence is missed unless you add those events and links. |
| Partition with one node that still reaches both sides | Chains can pass through that node | "Partitioned" does not automatically mean every cross pair is concurrent. |
| One process running several threads at once | Rule 1 assumes one sequence of steps | Draw each thread as its own line, with links where they communicate. |

#### A safety property you can now state

> If write $w_1 \rightarrow w_2$ on the same key, conflict resolution never keeps $w_1$ in place of $w_2$.

The price trace is a finite counterexample: last-write-wins with skewed clocks violates this property. For concurrent writes, happens-before picks no winner. Silently dropping either one discards a write its competitor never saw, so a design must justify that choice explicitly.

---

### Contrasting Cases

| Case | Trace | Verdict | Deciding feature |
| --- | --- | --- | --- |
| Direct message | P writes, sends to Q; Q receives, then writes | P's write → Q's write | The chain has one message. |
| Relay | P writes, tells Q; Q then tells R; R then writes | P's write → R's write | P and R never talk directly. |
| Message arrives too late | P writes, sends to Q; Q writes, *then* receives | Concurrent | The information arrived after Q's write. |
| **Non-example** of a link | P writes, sends to Q; the message is lost; Q writes | Concurrent | Sending alone informs nobody. |

One more contrast catches many people. In Figure 1, $p1 \parallel r1$ and $r1 \parallel p2$, yet $p1 \rightarrow p2$. Happens-before chains together; **concurrency does not**. "Concurrent" is not a kind of "equal time."

---

### Exit Check (Unassisted Production)

Answer each one without scrolling up, then open the key.

> [!question] 1. Mechanism recall  
> State the three rules of happens-before and the definition of concurrent. Then explain why a chain guarantees real-time order.

> [!check]- Answer & Why  
> Local order in one process; send before receive of the same message; chaining. Two different events are concurrent when neither happens-before the other.
>
> Each local step and each message moves forward in real time, so any sequence of them does too. The converse fails because time passes without carrying information between processes.

> [!question] 2. Discrimination  
> A: a1 writes; a2 sends m1 to B (**lost**); a3 sends m2 to C.  
> B: b1 writes; b2 receives m3 from C.  
> C: c1 sends m3 to B; **then** c2 receives m2.
>
> Classify (a1, c2), (a1, b2), (a2, b1), and (c1, b2).

> [!check]- Answer & Why
>
> - $a1 \rightarrow c2$: a1 → a2 → a3 → c2.
> - $a1 \parallel b2$: the trap. A talks to C and C talks to B, but C sent m3 *before* hearing from A. A relay must receive first and send afterward.
> - $a2 \parallel b1$: m1 was lost, so it creates no link.
> - $c1 \rightarrow b2$: c1 sends the message that b2 receives.

> [!question] 3. Novel transfer: answer the hostile reviewer  
> A reviewer says: "Server A logged a settings change at 09:00:00. Server B logged a crash at 09:00:02. The change happened first, so it caused the crash." Give your critique and name the evidence you would collect.

> [!check]- Answer & Why  
> The argument has two gaps. First, the timestamps come from different clocks, so even the real-time order is unproven. Second, even with perfect clocks, earlier does not mean connected.
>
> Collect send and receive records, with a message ID on each, and look for a causal chain from the change to the crash. Include indirect routes, such as a shared settings store.
>
> If a chain exists, the change *could* have caused the crash, and you still need to show the mechanism. If you can establish that no route of any kind existed, the change did not cause it.

> [!question] 4. Spiral link: unreliable messages and timeouts  
> A client sends a request (event s). The server receives it (r), charges a card (e), and sends a reply that is delayed. The client's timeout fires (t) before the reply arrives. Classify (s, e) and (e, t). What does this force on a safe retry?

> [!check]- Answer & Why  
> $s \rightarrow e$: s → r by the message, then r → e locally.
>
> $e \parallel t$: no chain runs from the server to the client before t, and none runs from t to e. The client cannot know whether the charge happened before the timeout, will happen after it, or will never happen (had the request been lost).
>
> A retry must therefore be safe if the charge already ran or runs later. Use an idempotent operation, or a request ID that the server records durably and checks for duplicates.

---

### Retention Anchors

**Primitives**

- **Causal chain:** a forward path made of local steps and send-to-receive links.
- **Happens-before ($a \rightarrow b$):** a causal chain leads from $a$ to $b$.
- **Concurrent ($a \parallel b$):** no chain in either direction.

**Causal edges**

- Chain from $a$ to $b$ → $a$ could have influenced $b$, and $a$ was earlier in real time.
- No chain → no influence within the modelled system.
- Skewed clocks + last-write-wins → an effect can lose to its own cause.

**Refuted**

- ~~Concurrent means simultaneous.~~ It means neither could have known of the other.
- ~~Earlier timestamp means influence.~~ Influence needs a path.

**One-line test:** *Can I trace a forward path from one event to the other?*
