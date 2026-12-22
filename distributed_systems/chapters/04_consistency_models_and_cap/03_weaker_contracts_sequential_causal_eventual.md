## Weaker Contracts: Sequential, Causal, Eventual

### Advance Organizer

Linearizability made many replicas behave like one copy. Many systems promise less than that. This unit names three weaker promises precisely, so that "it's consistent enough" becomes a claim you can test.

**Refreshers**

- **Safety and liveness:** a safety property is broken at some finite moment, while a liveness property can only be broken by a run that never delivers the good thing.
- **Reads that go back in time:** lagging replicas can break read-your-writes, monotonic reads and consistent-prefix reads.
- **Linearizability:** all operations fit into one line that obeys real time, and each read returns the latest write before it in that line.

**Words used here**

| Term | Plain meaning |
| --- | --- |
| **History** | A record of which client did which read or write, and what each read returned |
| **Consistency model** (contract) | A rule saying which histories a system is allowed to produce |
| **Stronger** model | Allows fewer histories |
| **Program order** | The order in which *one* client performed its own operations |

**Notation:** `W(x,1)` means "write 1 into variable x". `R(x)→1` means "read x and get 1". Every variable starts at 0 (or empty), and each write to a variable uses a different value, so you can tell which write a read saw.

---

> [!question] Entry Prediction  
> Ana writes `x = 1`. At the same moment, Dan writes `x = 2`. Neither has seen the other's write. Then:
>
> - Carl reads x and gets 1, and later gets 2.
> - Dina reads x and gets 2, and later gets 1.
>
> Commit to one answer:  
> (a) The system is broken under any reasonable contract.  
> (b) This is acceptable for a system that respects cause and effect.  
> (c) This is acceptable only for a system that promises almost nothing.

> [!check]- Answer & Why  
> **(b).** Neither write caused the other, so respecting cause and effect does not say which comes first. Carl and Dina may see them in opposite orders. A stronger contract, one that requires a single shared order, would forbid this. If you chose (a), you were probably assuming there must be one true order. That assumption is exactly what separates two of the models below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a class group chat

The chat is stored on three replicas. Ana, Ben and Carl each use a different one.

1. Ana posts the question `q`: "Is the exam moved?"
2. Ben reads it and posts the reply `r`: "Yes."
3. Carl's screen shows "Yes." but **no question**.

Carl's screen is wrong in a specific way: it shows an effect without its cause.

#### Representational: the cause graph

```mermaid
flowchart LR
  A["Ana: W(q, asked)"] -->|reads-from| B["Ben: R(q) returns asked"]
  B -->|program order| C["Ben: W(r, yes)"]
  C -->|reads-from| D["Carl: R(r) returns yes"]
  D -->|program order| E["Carl: R(q) returns empty: violation"]
```

This is **happens-before** again. Before, the links were "same process" and "send then receive". Here they are:

- **Program order:** same client, earlier then later.
- **Reads-from:** a write, then a read that returned its value. Reading a value works like receiving a message from its writer.
- **Chains:** if a comes before b and b before c, then a comes before c.

Call this **causal order**. Two writes with no path between them in either direction are **concurrent**.

#### Abstract: the contracts

Each contract asks you to arrange operations into a line. A line is **legal** if every read returns the most recent write to that variable earlier in the line (or the starting value if there is none).

| Model | What must exist | What the line(s) must respect |
| --- | --- | --- |
| Linearizable (recap) | **One** legal line for everyone | Program order **and** real time |
| **Sequential consistency** | **One** legal line for everyone | Program order only |
| **Causal consistency** | **One legal line per client**, holding all writes plus that client's own reads | Causal order |
| **Eventual consistency** | No line required | If writes stop and replicas keep exchanging messages, all reads eventually return the same value |

In one sentence each:

- **Sequential:** everyone agrees on one story, but the story may run behind the clock.
- **Causal:** everyone sees causes before effects, but may disagree about unrelated writes.
- **Eventual:** replicas agree in the end, with no promise about the meantime.

The causal definition used here is called *causal memory* (Ahamad and colleagues, 1995). Sequential consistency is due to Lamport (1979).

---

#### Worked Example: find the strongest model

This is the Entry Prediction history.

| Client | time 1 | time 2 | time 3 |
| --- | --- | --- | --- |
| Ana | `W(x,1)` |  |  |
| Dan | `W(x,2)` |  |  |
| Carl |  | `R(x)→1` | `R(x)→2` |
| Dina |  | `R(x)→2` | `R(x)→1` |

Test from strongest to weakest, and stop at the first pass.

**Step 1: Linearizable?** Linearizability demands everything sequential consistency demands, plus real time. So if Step 2 fails, this fails too.

**Step 2: Sequential?** We need one line.

- Carl sees 1 and then 2. *Why this matters:* in a single line, `W(x,1)` must then come before `W(x,2)`.
- Dina sees 2 and then 1. So `W(x,2)` must come before `W(x,1)`.
- One line cannot have both. **Fails.**

**Step 3: Causal?** First find causal links between the writes. Ana and Dan read nothing before writing, so the writes are concurrent. *Why this matters:* each client's line may now order them either way.

- Carl's line: `W(x,1)`, `R→1`, `W(x,2)`, `R→2`. Legal.
- Dina's line: `W(x,2)`, `R→2`, `W(x,1)`, `R→1`. Legal.
- Ana and Dan have no reads, so any order of the two writes works for them. **Passes.**

**Verdict: the strongest model satisfied is causal.**

#### Faded Example: you finish it

| Client | time 1 | time 2 | time 3 | time 4 |
| --- | --- | --- | --- | --- |
| Ana | `W(x,1)` done | `W(x,2)` done |  |  |
| Ben |  |  | `R(x)→1` | `R(x)→2` |

> [!question] Complete steps 2 and 3  
> **Step 1 (done for you): Linearizable?** No. `W(x,2)` finished before Ben's first read began, so that read had to return 2.  
> **Step 2: Sequential?** Write the single line, or show why none exists.  
> **Step 3:** What is the strongest model satisfied?

> [!check]- Answer & Why  
> **Step 2:** `W(x,1)`, `R→1`, `W(x,2)`, `R→2`. Ana's order (1 before 2) and Ben's order (first read before second) are both kept, and every read is legal. We may place `R→1` before `W(x,2)` because sequential consistency ignores real time *between different clients*.  
> **Step 3:** **Sequential.** Ben is behind, but he is behind on the same story everyone else follows.

---

### First-Principles Mechanism & Misconceptions

Each contract follows from what a replica is made to **wait for** or **agree on**.

#### Sequential: share one log

A leader puts every write into one replication log. Followers apply it in order. A client:

- reads from one follower and stays there, so it never moves backwards, and
- after writing, waits until that follower has applied the write before reading.

Every client now sees a growing prefix of **one** order, with its own writes included. A follower may lag, which is why this is not linearizable. Drop either client rule and program order can break. Losing acknowledged writes during a leader promotion can break it too.

#### Causal: wait for the causes

Each replica keeps a vector timestamp. In this use, entry *i* counts **the writes from replica *i* applied here**. Only writes add to the counts.

A write arriving from replica *i* with stamp $V$ is applied at a replica with vector $L$ only when:

$$
V[i] = L[i] + 1 \quad \text{and} \quad V[j] \le L[j] \text{ for every other } j
$$

In words: this is the next write from that sender, **and** I already have everything the sender had seen. Otherwise, hold it. A duplicate, where $V[i] \le L[i]$, is discarded.

The vectors below are in the order [P, Q, S].

```mermaid
sequenceDiagram
  participant P as Replica P (Ana)
  participant Q as Replica Q (Ben)
  participant S as Replica S (Carl)
  P->>Q: question, stamp [1,0,0]
  Note over Q: apply, now [1,0,0]
  Note over Q: Ben replies, now [1,1,0]
  Q->>S: reply, stamp [1,1,0]
  Note over S: has [0,0,0], needs P's write: HOLD
  P->>S: question, stamp [1,0,0] (arrives late)
  Note over S: apply question, then held reply: [1,1,0]
```

Carl can no longer see the reply without the question, provided he keeps reading from S.

#### Eventual: deliver everything, then agree

Two ingredients are needed:

1. **Delivery:** every write is resent until every replica has it.
2. **Convergence:** replicas holding the same set of writes end in the same state.

Delivery alone is not enough. If replicas simply keep whichever write arrived last, P can end on `x = 2` and Q on `x = 1` **forever**. One fix is last-write-wins using a logical counter with a tie-break, which every replica evaluates the same way. You already know its price: an acknowledged write can be silently discarded.

---

#### Misconception 1: "Eventual consistency means fresh reads after a short delay"

> [!question] Predict  
> A store is eventually consistent, and its replication lag is usually 50 ms. You write, wait 5 seconds, and read from another replica. Does the contract guarantee the new value?

> [!check]- Answer & Why (Refute and Repair)  
> **No.** **Refute:** partition that replica for one hour. It returns the old value for the whole hour. After the partition heals, it receives the write and converges. Eventual consistency was never broken.  
> **Why:** it is a liveness property. No read at any particular finite moment can violate it, because agreement could still come later.  
> **Repair:** "usually 50 ms" is a measurement of normal behaviour. A guaranteed time limit is a separate, stronger promise, which must state a number and the timing assumptions behind it. Note also that the simple definition is conditional on writes stopping, so under nonstop writing it promises very little.

#### Misconception 2: "Causal consistency orders concurrent writes the same way everywhere"

> [!question] Predict  
> Ana writes `x = 1` at P, stamped [1,0,0]. Dan writes `x = 2` at Q, stamped [0,1,0]. Each replica then receives the other's write and applies writes in the order the causal rule allows. What do P and Q end up showing?

> [!check]- Answer & Why (Refute and Repair)  
> **P shows 2 and Q shows 1.** **Refute:** at P, the stamp [0,1,0] passes the rule against [1,0,0], so 2 is applied after 1. At Q, [1,0,0] passes against [0,1,0], so 1 is applied after 2. Nothing is held, because neither stamp is element-wise $\le$ the other: the writes are concurrent.  
> **Why:** causal consistency only orders what has a cause link. These writes have none.  
> **Repair:** if you also need replicas to agree, add a convergence rule. The combination is often called **causal+** (Lloyd and colleagues, 2011). Plain causal consistency does not include it.

---

#### Boundary conditions: when the reasoning breaks

- **Judge all variables together.** Two variables can each pass sequential consistency alone while the combined history fails.
- **Clients that switch replicas** can lose the guarantee if the new replica is behind what they have already seen.
- **Hidden causes are invisible.** If Ana tells Ben the news by phone, the system records no causal link between her write and his.
- **Delivery must eventually happen.** A partition that never heals, or a dropped message that is never resent, prevents convergence.
- **None of these makes read-then-write atomic.** Two clients can still read 5 and both write 6, which is a lost update.

---

### Contrasting Cases

Compare these one at a time.

**H1, someone else reads old data.** Ana finishes `W(x,1)`. *Then Ben* does `R(x)→0`.  
The line `R→0`, `W(x,1)` is legal and keeps program order. **Sequential, not linearizable.**

**H1′, the non-example (one change).** Ana finishes `W(x,1)`. *Then Ana* does `R(x)→0`.  
Program order now forces her write before her read. **Not causal, so not sequential either.** This is a broken read-your-writes.

**H2, opposite orders.** The Worked Example. **Causal, not sequential.**

**H3, reply without question.** The group chat. The cause graph forces `W(q)` before Carl's `R(q)`, so returning empty is illegal. **Not causal.** It is still allowed by eventual consistency if Carl sees the question later.

**H4, permanent disagreement.** H2, but Carl reads 2 forever and Dina reads 1 forever. **Causal, not eventual.**

| History | Linearizable | Sequential | Causal | Eventual |
| --- | --- | --- | --- | --- |
| H1 | ✗ | ✓ | ✓ | not ruled out |
| H1′ | ✗ | ✗ | ✗ | not ruled out |
| H2 | ✗ | ✗ | ✓ | not ruled out |
| H3 | ✗ | ✗ | ✗ | not ruled out |
| H4 (never ends) | ✗ | ✗ | ✓ | ✗ |

"Not ruled out" appears because a finite history can never violate a liveness property.

#### The map

An arrow means "a system satisfying the top also satisfies the bottom".

```mermaid
flowchart TD
  L["Linearizable"] --> S["Sequential"]
  S --> K["Causal plus convergence"]
  K --> C["Causal"]
  K --> E["Eventual"]
```

**Causal and eventual sit side by side.** H3 is allowed by eventual but not causal. H4 is allowed by causal but not eventual. Do not draw them as one straight ladder.

The arrow from sequential assumes the usual reading for endless runs: every write takes a finite position in the single line, so it cannot be postponed forever.

---

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Why does the causal rule **hold** Ben's reply at replica S, but hold **nothing** for Ana's and Dan's concurrent writes in Misconception 2?

> [!check]- Answer & Why  
> The reply's stamp [1,1,0] says its sender had already seen one write from P, which S lacked. Applying it would show an effect before its cause. The stamps [1,0,0] and [0,1,0] each require nothing from the other writer, so neither has a missing cause.

> [!question] 2. Discrimination  
> Find the strongest model: Ana does `W(x,1)`. Ben does `R(x)→1`, then `W(x,2)`. Carl does `R(x)→2`, then `R(x)→1`.

> [!check]- Answer & Why  
> **Not causal; only eventual remains possible.** Ben read 1 before writing 2, so `W(x,1)` causally precedes `W(x,2)`. Carl's line must put 1 before 2, so after reading 2 he cannot read 1 again. This looks like H2, but **one reads-from link** removes the concurrency and changes the verdict.

> [!question] 3. Build your own separating histories  
> Using a variable called `door`, with values `open` and `shut` and starting value `unknown`, write:  
> (a) a history that is sequential but not linearizable;  
> (b) a history that is causal but not sequential;  
> (c) a finite history that eventual consistency allows but causal consistency forbids.

> [!check]- Answer & Why  
> Many answers work. One set:  
> (a) A finishes `W(door,open)`. Later B reads `unknown`. Only real time is violated.  
> (b) A writes `open` while B writes `shut`. C reads `open` then `shut`. D reads `shut` then `open`. No single line satisfies both C and D, but the writes are concurrent.  
> (c) A writes `open`, then reads `unknown`. Program order is a causal link, and convergence can still happen later.
>
> **Grade yourself:** did you (1) give the line that makes the weaker model pass, and (2) name the exact order rule that makes the stronger one fail? A history without both is not yet a proof.

> [!question] 4. Novel transfer: two schedulers  
> Each scheduler raises its own flag, then checks the other's. It runs the nightly billing job only if the other flag reads 0.
>
> - A: `W(a,1)`, then `R(b)→0`, so A runs the job.
> - B: `W(b,1)`, then `R(a)→0`, so B runs the job.
>
> Customers are billed twice. Can this happen under sequential consistency? Under causal?

> [!check]- Answer & Why  
> **Sequential: no.** One of the two writes comes first in the single line; say `W(a,1)`. Program order puts B's `W(b,1)` before B's `R(a)`, so that read comes after `W(a,1)` and must return 1. The case where `W(b,1)` is first is symmetric.  
> **Causal: yes.** A's line is `W(a,1)`, `R(b)→0`, `W(b,1)`. B's line is `W(b,1)`, `R(a)→0`, `W(a,1)`. The writes are concurrent, so both lines are legal.  
> **Lesson:** this is split-brain from a weak contract, even with no crash. Also, `a` alone and `b` alone each look sequential; only the combined history fails.

> [!question] 5. Hostile reviewer  
> A design document says: "Balances are eventually consistent. Lag is about 20 ms, so the fraud check will always see the latest withdrawal." Give your objection, a failing trace, and the property the design needs.

> [!check]- Answer & Why  
> **Objection:** eventual consistency gives no time limit, and a typical lag is not a guarantee.  
> **Trace:** the fraud checker's replica is cut off. A withdrawal of $500 completes elsewhere. The checker reads the old balance and approves a second withdrawal.  
> **Needed:** the check and the deduction must be one atomic step against an up-to-date copy, for example a compare-and-set on a linearizable register. A fresh read alone still permits two checkers to approve at the same time.

> [!question] 6. Spiral link  
> In H3, (i) which guarantee from *Reads That Go Back in Time* is broken, and (ii) which happens-before-style chain proves it?

> [!check]- Answer & Why  
> (i) **Consistent-prefix reads:** Carl sees a later write without an earlier one it depended on.  
> (ii) Ana's write → (reads-from) Ben's read → (program order) Ben's reply → (reads-from) Carl's first read → (program order) Carl's second read. So Ana's write comes before Carl's second read, which therefore cannot return empty.  
> Causal consistency covers this for **causally linked** writes. It does not impose one shared order on unrelated ones.

---

### Retention Anchors

**Primitives**

- **Sequential:** one legal line, keeps each client's order, ignores real time.
- **Causal:** a legal line per client, keeps cause order, lets concurrent writes differ.
- **Eventual:** replicas agree in the end; no time limit.

**Causal edges**

- Shared log plus sticky, caught-up reads → sequential.
- Waiting for missing causes → causal.
- Delivery to all plus a same-result rule → eventual (convergence).
- Drop real time from linearizable → sequential. Drop the single shared line → causal.

**Refuted**

- ~~Eventual means fresh after a short delay.~~ It states no bound.
- ~~Causal orders concurrent writes identically.~~ Only causally linked writes are ordered.
- ~~Causal implies eventual.~~ Plain causal can disagree forever.

**Classification routine:** try one line with real time, then one line without it, then one line per client. Treat convergence as a separate question about the endless run.
