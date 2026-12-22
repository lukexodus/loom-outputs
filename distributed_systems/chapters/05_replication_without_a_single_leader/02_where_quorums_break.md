## Where Quorums Break

### Advance Organizer

You have already met the quorum rule. This unit shows where it stops protecting you.

**Refreshers**

- **Slow or dead (ch01.it02):** a timeout tells you only that no reply arrived in time, not whether the other side did the work.
- **Linearizability (ch04.it02):** the system acts like one copy, so once a read returns a new value, no read that starts later may return an older one.
- **Quorum reads and writes (ch05.it01):** a write goes to all $N$ replicas and succeeds after $W$ acknowledgements ("acks"), a read takes the highest version from $R$ replies, and $W + R > N$ forces the two groups to overlap.

**The problem.** The overlap argument assumes that the new value really reached $W$ of the right replicas. This unit breaks that assumption in two ways:

| Break | What goes wrong |
| --- | --- |
| The write reaches only some replicas | Readers can flip between new and old |
| The write is stored on stand-in machines | A successful write can be invisible |

Two terms used throughout:

- A **coordinator** is the node that sends a client's request to the replicas and counts the replies.
- The **home replicas** of a key are the $N$ nodes normally responsible for storing it.

> [!question] Entry Prediction  
> Replicas A, B, C hold `x = "old"` at version 1, with $W = 2$ and $R = 2$. A writer sends version 2, `"new"`. Only A receives it, and the writer gets an error.
>
> Reader 1 asks A and B. After Reader 1 has finished, Reader 2 asks B and C. What does each return?

> [!check]- Answer & Why  
> Reader 1 returns `"new"`, because A's version 2 beats B's version 1. Reader 2 returns `"old"`, because B and C never saw version 2.
>
> The later read went backward in time, even though $2 + 2 > 3$. The error did not remove the value from A.

### Intuition to Formalism (Concreteness Fading)

#### Worked Example 1: the write that half happened

| Step | Event | A | B | C | What the client sees |
| --- | --- | --- | --- | --- | --- |
| 0 | Start | v1 old | v1 old | v1 old |  |
| 1 | Writer sends v2. Messages to B and C are lost | **v2 new** | v1 old | v1 old |  |
| 2 | Writer times out with 1 ack of the 2 needed | **v2 new** | v1 old | v1 old | "write failed" |
| 3 | Reader 1 asks A, B and picks the highest version | **v2 new** | v1 old | v1 old | `"new"` |
| 4 | Reader 2 starts later and asks B, C | **v2 new** | v1 old | v1 old | `"old"` |

**Why each step happens**

1. A stores v2 durably on its own. No step waits for B and C before A saves it.
2. The writer lacks a second ack, so it cannot claim success. It also has no reliable way to undo A's copy.
3. Reader 1 follows the rule correctly: highest version wins.
4. Reader 2 also follows the rule correctly. Its quorum simply does not include A.

```mermaid
sequenceDiagram
    participant W as Writer
    participant A
    participant B
    participant C
    participant R1 as Reader 1
    participant R2 as Reader 2
    W->>A: store v2 new
    W-xB: store v2 (lost)
    W-xC: store v2 (lost)
    Note over W: timeout, reports failure
    R1->>A: read
    A-->>R1: v2 new
    R1->>B: read
    B-->>R1: v1 old
    Note over R1: returns new and finishes
    R2->>B: read
    B-->>R2: v1 old
    R2->>C: read
    C-->>R2: v1 old
    Note over R2: returns old
```

Two names for what you just saw:

- A **partially failed write** is a write that gets fewer than $W$ acks back, while one or more replicas may still have stored it.
- A **new-then-old read inversion** happens when one read returns a newer value, and a read that *starts after it finishes* returns an older one.

#### Worked Example 2: write back before returning

Add one rule for readers: **before returning a value, make sure enough home replicas hold it.** The reader sends that version back to replicas and waits for acks. A replica accepts it only if it is newer than what it already has.

| Step | Event | A | B | C | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | After the failed write | v2 new | v1 old | v1 old |  |
| 2 | Reader 1 asks A, B and sees v2 and v1 | v2 new | v1 old | v1 old | Not returned yet |
| 3 | Reader 1 writes v2 back to B, which acks | v2 new | **v2 new** | v1 old | v2 is on 2 replicas |
| 4 | Reader 1 returns | v2 new | v2 new | v1 old | `"new"` |
| 5 | Reader 2 asks B, C | v2 new | v2 new | v1 old | `"new"` |

With v2 on two of three replicas, **every** group of two contains at least one of them. The reader has finished the writer's unfinished job.

#### Worked Example 3: the stand-in replica

Some systems prefer to keep accepting writes when home replicas are unreachable.

- A **sloppy quorum** lets a node outside the home set stand in, and counts its ack toward $W$.
- **Hinted handoff** is the follow-up: the stand-in stores the value with a note ("this belongs to B") and forwards it to B once B is reachable.

Now a network partition separates {A, D} from {B, C}. D is not a home replica for `x`.

| Step | Event | A | B | C | D (stand-in) | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Writer's side sends v2. A stores it | v2 | v1 | v1 |  | 1 ack |
| 2 | D stands in for B | v2 | v1 | v1 | v2, hint: B | 2 acks, **success** |
| 3 | A reader on the other side asks B, C | v2 | v1 | v1 | v2, hint: B | `"old"` |
| 4 | Partition heals and D hands off to B | v2 | v2 | v1 | hint dropped | Home overlap restored |

```mermaid
flowchart LR
    subgraph S1[Writer side]
        W[Writer] --> A[A home, v2]
        W --> D[D stand-in, v2 hint for B]
    end
    subgraph S2[Reader side]
        R[Reader] --> B[B home, v1]
        R --> C[C home, v1]
    end
    S1 -. partition .- S2
```

The write set {A, D} and the read set {B, C} share **no node**. Writing back cannot help, because the reader never sees v2 and so has nothing to write back.

#### The abstract rule

> **Return rule:** before any client is told about version $v$ (by write success or by a read result), at least $N - R + 1$ **home** replicas durably hold version $v$ or newer.

Why that number: only $N - (N - R + 1) = R - 1$ home replicas can lack $v$. A read needs $R$ replies, so at least one reply must have $v$ or newer.

### First-Principles Mechanism & Misconceptions

The formula $W + R > N$ is a counting fact about two groups drawn from **one** set. It protects a read only if all three premises hold.

| Premise | Meaning | What breaks it |
| --- | --- | --- |
| Same set | Writes and reads count the same $N$ home replicas | Sloppy quorum |
| Value is in place | The version is on enough replicas before anyone is told about it | Write still in flight, or partially failed |
| No going backward | A replica never loses or replaces a version with an older one | Ack before `fsync`, disk loss, unconditional overwrite |

Write-back repairs only the second premise.

#### Misconception 1: "A failed write is rolled back everywhere"

> [!question] Predict  
> A writer receives "write failed". Can you guarantee that no future read returns that value?

> [!check]- Answer & Why  
> No. **Refute:** in Worked Example 1, A keeps v2 and Reader 1 returns it. Quorum writes as described have no undo step. Even if the writer tried to send one, that message could be lost too.
>
> **Repair:** read "failed" as **"outcome unknown"**. The value may be on zero, some, or all replicas. It can be on all of them if every store succeeded and only the acks were lost.

#### Misconception 2: "A sloppy quorum overlaps just like a strict one"

> [!question] Predict  
> $N = 3$, $W = 2$, $R = 2$, with sloppy writes. A write reports success. Must the next read see it?

> [!check]- Answer & Why  
> No. **Refute:** Worked Example 3 writes to {A, D} and reads from {B, C}. The nodes now come from a set larger than 3, so $2 + 2 > 3$ no longer forces them to meet.
>
> **Repair:** a stand-in ack means "the value is saved somewhere and should be delivered later". It does **not** count toward the return rule, which needs home replicas.

#### Boundaries of the write-back fix

This technique is the core of a known protocol for replicated registers, ABD (Attiya, Bar-Noy, Dolev). It works under these conditions:

- **Versions are ordered and never reused.** With one writer, keep a durable counter. With several writers, each must first query a quorum, choose a higher version, and break ties by writer ID. Versions taken from skewed wall clocks can order a later write as older.
- **Quorums are strict.** Write-back acks must come from home replicas.
- **Replicas are durable.** They `fsync` before acking.

It also has a price. A read may need a second round trip, and if it cannot confirm enough copies, it must **not return** the value. That trades latency and sometimes liveness for safety. A reader can skip write-back when its replies already show the newest version on $N - R + 1$ home replicas.

#### Run it yourself

This script models replicas as a dictionary. It omits networking and acks, so it illustrates the logic and is not a real implementation. `combinations(HOME, R)` lists every possible group of $R$ replicas.

```python
from itertools import combinations

HOME, R = ["A", "B", "C"], 2

def fresh():
    return {n: (1, "old") for n in HOME + ["D"]}

def read(store, contacted, write_back=False):
    newest = max(store[n] for n in contacted)   # highest version wins
    if write_back:
        for n in contacted:
            store[n] = newest
    return newest[1]

s = fresh(); s["A"] = (2, "new")                # write reached only A
print("plain:", read(s, ["A", "B"]), read(s, ["B", "C"]))

s = fresh(); s["A"] = (2, "new")
first = read(s, ["A", "B"], write_back=True)
print("write-back:", first, [read(s, q) for q in combinations(HOME, R)])

s = fresh(); s["A"] = s["D"] = (2, "new")       # D stands in for B
print("sloppy:", read(s, ["B", "C"], write_back=True))
```

**Output** (expected)

```
plain: new old
write-back: new ['new', 'new', 'new']
sloppy: old
```

#### Faded Example

$N = 5$ (home A to E), $W = 3$, $R = 3$. A write of v7 over v6 reaches only A and B, and the writer times out.

**Step 1 (done for you):** 2 acks is fewer than $W = 3$, so this is a partially failed write. A and B may keep v7.

> [!question] Step 2  
> Without write-back, Reader 1 asks A, C, D. Later, Reader 2 asks C, D, E. What does each return?

> [!check]- Answer & Why  
> Reader 1 returns v7 because A has it. Reader 2 returns v6 because none of C, D, E has v7. This is a new-then-old inversion.

> [!question] Step 3  
> With write-back, how many home replicas must hold v7 before Reader 1 returns? How many more acks does it need?

> [!check]- Answer & Why  
> $N - R + 1 = 3$. The replies show only A holding v7 among those asked. Reader 1 writes back to C and D and needs them, together with A, to make at least 3 confirmed holders. One new ack is enough for safety, for example from C. It does not know that B has v7, so it cannot count B without hearing from it.

> [!question] Step 4  
> Show that no later 3-replica read can now miss v7.

> [!check]- Answer & Why  
> Suppose v7 is on A and C (at least). B also has it from the original write, so A, B, C hold it. Only D and E might lack it. A read needs 3 replies, so at least one comes from A, B, or C.
>
> Note that the reader can rely only on copies it has confirmed. If B's copy were unknown, confirming A, C, and D would also give 3 holders.

### Contrasting Cases

| Case | Did the write succeed? | Possible anomaly | Does write-back fix it? |
| --- | --- | --- | --- |
| **In-flight write:** A has v2, messages to B and C are only delayed | Not yet | Inversion, with no failure at all | Yes |
| **Partially failed write:** messages to B and C are lost | No, outcome unknown | Inversion that can repeat for as long as copies stay uneven | Yes, once a reader sees v2 |
| **Sloppy write:** stored on A and D | Yes | Stale read after success | **No** |

**Non-examples: things that look similar but are not the problem**

- **Overlapping reads.** Reader 1 returns new and Reader 2 returns old, but Reader 2 started *before* Reader 1 finished. Linearizability allows this, since Reader 2 may take effect first.
- **A completed strict write, then a read.** v2 is on at least 2 of 3 durable home replicas, so every 2-replica read sees it.
- **Hinted handoff without a sloppy quorum.** A system can keep hints only for later delivery and still require $W$ home acks. Apache Cassandra does not count hints toward consistency levels such as `QUORUM`. Hinted handoff and sloppy quorum are separate choices.

### Exit Check (Unassisted Production)

Answer each before opening its key.

> [!question] 1. Mechanism recall  
> Explain why $W + R > N$ does not prevent a new-then-old inversion after a partially failed write. State what write-back guarantees.

> [!check]- Answer & Why  
> Overlap helps only when the value is already on enough replicas. A partially failed or in-flight write may leave it on fewer than $N - R + 1$, so some read quorums include a holder and others do not.
>
> Write-back guarantees that before a read returns $v$, at least $N - R + 1$ home replicas hold $v$ or newer. Every later read quorum therefore sees $v$ or newer.

> [!question] 2. Discrimination  
> Which of these violates linearizability, and which is an inversion?
>
> - **H1:** a write is in flight. Two overlapping reads return new and old.
> - **H2:** a write is in flight. A read returns new and finishes. A later read returns old.
> - **H3:** a write reports success. A later read returns old, and no other reads occur.

> [!check]- Answer & Why
>
> - **H1:** allowed. Overlapping reads can be ordered as old first, then new.
> - **H2:** a violation, and a new-then-old inversion. The first read proves that the write had taken effect.
> - **H3:** a violation (a stale read), but not an inversion, because there is no earlier read returning new. With strict, durable quorums and correct versions this cannot happen, so check for a sloppy quorum, lost storage, or bad version ordering.

> [!question] 3. Novel transfer: the hostile reviewer  
> A design uses $N = 5$ (home A to E), $W = R = 3$, spares F and G, sloppy quorums, and write-back on reads. Its author says: "$3 + 3 > 5$ and we write back, so it is linearizable."
>
> Break this claim with a trace. Then propose a fix and say what it costs.

> [!check]- Answer & Why  
> **Trace:** partition {A, B, F, G} from {C, D, E}. A write on the first side gets acks from A, B, and F, where F stands in for a home node. It reports success. A read on the second side asks C, D, E, sees only old values, and returns old. Write-back has nothing new to copy.
>
> **Fix:** count only home acks toward $W$, including for write-back. In this partition the write gets 2 home acks and reports failure, while the {C, D, E} side can still read and write.
>
> **Cost:** clients that can reach only {A, B} lose successful writes and quorum reads until the partition heals.
>
> **Subtlety:** A and B may keep the failed value. Old reads remain legal while no operation has revealed it. Once the partition heals, a write-back read that sees it must secure it on 3 home replicas before returning it.

> [!question] 4. Boundary condition  
> $N = 3$, $W = R = 2$, strict quorums. A write of v2 `"blue"` reaches only A and fails. The writer then reuses version 2 to write `"green"`, which succeeds on B and C. Does write-back save you?

> [!check]- Answer & Why  
> No. Two different values now carry version 2. A read of {A, B} cannot tell which is newer, and replicas that accept only higher versions will not replace either one. One read can return `"green"` and a later one `"blue"`, depending on tie handling.
>
> The fix is never to reuse a version: the next write must be v3 or higher, tracked durably.

> [!question] 5. Spiral link (ch01.it02, ch04.it02)  
> Your write times out. What may you conclude? Can you retry, and why may linearizability let the original write appear later?

> [!check]- Answer & Why  
> You may conclude only that you did not collect $W$ acks in time. With a single writer, retrying the **same version and same value** is safe, because storing it twice changes nothing: the operation is idempotent.
>
> A write with no successful response has no known end time. It may take effect at any point after it was invoked, or never. But once any read returns it, later reads must not go back.

### Retention Anchors

**Primitives**

- **Partially failed write:** fewer than $W$ acks, outcome unknown, copies may remain.
- **New-then-old inversion:** a later, non-overlapping read returns an older value.
- **Sloppy quorum:** stand-in nodes count toward $W$.
- **Hinted handoff:** a stand-in later delivers the value to its home replica.

**Causal edges**

- Uneven copies → different read quorums see different values → inversion.
- Write-back before returning → value on $N - R + 1$ home replicas → later reads cannot miss it.
- Stand-in acks → read and write sets may be disjoint → a successful write can be missed, and write-back cannot recover what it never sees.

**Refuted misconceptions**

- "Failed means rolled back." It means **unknown**.
- "$W + R > N$ is enough." It needs one replica set, a value already in place, and replicas that never go backward.
- "Sloppy equals strict." A sloppy quorum gives up guaranteed overlap to accept more writes.

**Next Steps:** ch05.it03, Healing Divergent Replicas. Write-back fixes copies only when a read touches them, so consider what happens to a key that is rarely read.
