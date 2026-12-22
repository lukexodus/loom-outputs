## Linearizability: Acting Like One Copy

### Advance Organizer

**Where you are.** You are in Chapter 4, on consistency models. A *consistency model* is a promise about which results clients are allowed to see. This unit covers a very strong and widely used one for single objects.

**What you need from before:**

- **Lost update (ch00.it06):** two clients read the same old value, both write, and one change vanishes.
- **Proof by contradiction (ch00.it09):** assume the bad case can be arranged, then show that the assumption breaks its own rules.
- **Histories (ch04.it01):** a history records what clients saw: when each operation was *invoked* (sent), when its *response* arrived, and what it returned.

**The problem.** You keep copies of data on several machines. A reviewer asks, "Does it behave as if there were only one copy?" You need a test with a yes or no answer.

**Three new terms**, each built below: *single-copy illusion*, *linearization point*, and *real-time order constraint*.

Throughout, a **register** is one named value that supports `read` and `write`.

### Entry Prediction

An airport stores a flight's gate number in a replicated register `x`. It starts at **4**. Times are in milliseconds (ms), measured on one observer's clock.

| Client | Operation | Invoked | Response | Result |
| --- | --- | --- | --- | --- |
| Alice | write `x = 7` | 10 | 50 | ok |
| Bob | read `x` | 20 | 30 | **4** |
| Carol | read `x` | 40 | 45 | **7** |
| Dan | read `x` | 60 | 70 | **7** |

> [!question] Commit before reading on  
> Bob got the old gate and Carol got the new one, both while Alice's write was still in progress. Could a system with **one single copy** of `x` have produced this? Write yes or no, and one sentence why.

> [!check]- Answer & Why  
> **Yes.** A single copy changes from 4 to 7 at some instant during Alice's 10–50 window. The client does not know which instant. If it happened at 35 ms, Bob (finished by 30) saw 4, while Carol and Dan (started at 40 or later) saw 7.
>
> If you said no, you probably assumed a write takes effect when it is *sent* or when it is *confirmed*. It can take effect anywhere in between.

### Concrete-to-Abstract Model

#### Step 1: Put a dot inside each bar

Draw each operation as a bar from invocation to response. Then place **one dot** on each bar, marking the instant the operation "really happens." That dot is its **linearization point**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 265" role="img" aria-label="Space-time diagram of linearization points (svg_diagram)" style="width:100%;max-width:660px;font-family:sans-serif;font-size:13px">  
<title>Linearization points for the gate history (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="3" fill="none">  
<path d="M170 50H450M170 42V58M450 42V58" />  
<path d="M240 95H310M240 87V103M310 87V103" />  
<path d="M380 140H415M380 132V148M415 132V148" />  
<path d="M520 185H590M520 177V193M590 177V193" />  
</g>  
<path d="M345 25V220" stroke="`#d9480f`" stroke-width="1.5" stroke-dasharray="5 4" fill="none" />  
<g fill="`#d9480f`">  
<circle cx="345" cy="50" r="7" />  
<circle cx="275" cy="95" r="7" />  
<circle cx="398" cy="140" r="7" />  
<circle cx="555" cy="185" r="7" />  
</g>  
<g fill="currentColor">  
<text x="10" y="54">Alice: write 7</text>  
<text x="10" y="99">Bob: read → 4</text>  
<text x="10" y="144">Carol: read → 7</text>  
<text x="10" y="189">Dan: read → 7</text>  
<text x="355" y="22">copy flips 4 → 7 (35 ms)</text>  
<text x="163" y="240">10</text>  
<text x="233" y="240">20</text>  
<text x="303" y="240">30</text>  
<text x="373" y="240">40</text>  
<text x="443" y="240">50</text>  
<text x="513" y="240">60</text>  
<text x="583" y="240">70</text>  
<text x="610" y="240">ms</text>  
</g>  
<path d="M140 220H630" stroke="currentColor" stroke-width="1" fill="none" />  
</svg>

Read the dots from left to right: Bob reads 4, Alice writes 7, Carol reads 7, Dan reads 7. That is exactly how one copy would behave.

#### Step 2: The two rules

1. **Real-time order constraint.** Each completed operation's point lies between its invocation and its response: $t_{inv} \le p \le t_{res}$. So if operation A **finishes before** B **starts**, A's point must come first. If two operations **overlap**, either may come first.
2. **Register rule.** Reading the points left to right, every read returns the most recently written value, or the initial value if nothing was written yet.

A history is **linearizable** if *at least one* placement of points satisfies both rules. It is not linearizable if *every* placement fails.

The **single-copy illusion** is the promise behind these rules: clients cannot catch the system doing anything that one copy, handling one operation at an instant, could not do.

A **system** is linearizable only if *every history it can produce* is linearizable. One bad history is a counterexample.

#### Step 3: The decision procedure

```mermaid
flowchart TD
    A[History of operations] --> B[List forced orders: A finished before B started]
    B --> C[Pick an order for the overlapping ones]
    C --> D{Does every read return the latest write?}
    D -->|Yes| E[Linearizable: show the points]
    D -->|No| F{Any allowed order untried?}
    F -->|Yes| C
    F -->|No| G[Not linearizable: that is the proof]
```

#### Step 4: Run it

This script does the procedure by brute force. Save it as `lin.py` and run `python3 lin.py`.

```python
from itertools import permutations   # every possible line-up of a list

def legal(order, initial):
    value = initial
    for i, (name, start, end, kind, v) in enumerate(order):
        # rule 1: nothing placed later may have ENDED before this one STARTED
        if any(later[2] < start for later in order[i + 1:]):
            return False
        if kind == "write":
            value = v
        elif v != value:             # rule 2: a read returns the current value
            return False
    return True

def check(history, initial):
    for order in permutations(history):
        if legal(order, initial):
            return [op[0] for op in order]
    return None                      # every line-up failed

gate  = [("alice_w7", 10, 50, "write", 7), ("bob_r", 20, 30, "read", 4),
         ("carol_r", 40, 45, "read", 7),   ("dan_r", 60, 70, "read", 7)]
stale = [("alice_w7", 10, 50, "write", 7), ("bob_r", 60, 70, "read", 4)]

print(check(gate, 4))    # ['bob_r', 'alice_w7', 'carol_r', 'dan_r']
print(check(stale, 4))   # None
```

The `stale` history fails because Alice finished at 50 and Bob started at 60. Bob must come after her, so he cannot see 4. This is the stale read from ch01.it01, now with a precise test.

### Worked → Faded Practice + Misconception Repair

#### Worked example: proving no placement exists

Initially `x = 4`.

| Operation | Window (ms) | Result |
| --- | --- | --- |
| W7: write 7 | 0–40 | ok |
| W9: write 9 | 10–30 | ok |
| R1: read | 50–60 | **7** |
| R2: read | 70–80 | **9** |

**Step 1: list the forced orders.** Both writes finish before R1 starts, and R1 finishes before R2 starts. So the order is: {W7, W9}, then R1, then R2.  
*Why first:* forced orders shrink the search. Only the two writes are free.

**Step 2: use R1.** R1 returns 7, so the second write must be W7. The order is W9, W7, R1.  
*Why:* a register holds only the latest write.

**Step 3: check R2.** No write remains to place between R1 and R2, so `x` is still 7. R2 returned 9.  
*Why this matters:* reading does not change a register, so something else would have to.

**Step 4: close the other branch.** The order W7, W9 would explain R2, but then R1 would have returned 9.

**Conclusion:** both possible write orders contradict a read. The history is **not linearizable**. ∎

Overlap gave the system freedom to choose an order for the writes. It did not give it freedom to choose differently for each reader.

#### Faded example: you finish it

Initially `x = 0`.

| Operation | Window (ms) | Result |
| --- | --- | --- |
| W1: write 1 | 0–20 | ok |
| W2: write 2 | 30–90 | ok |
| Carol: read | 40–50 | 1 |
| Dan: read | 60–70 | 2 |

Step 1 (done): W1 finishes before everything else starts, and Carol finishes before Dan starts.  
Step 2 (done): W2 overlaps both reads, so its point is free relative to them.

> [!question] Your turn  
> **Step 3:** Where may W2's point go? Give a time range, or prove that none exists.  
> **Step 4:** Add Eve, who reads at 100–110 and gets **1**. Is the history still linearizable?

> [!check]- Answer & Why  
> **Step 3:** W2's point goes *after Carol's point and before Dan's point*. For example, Carol at 45, W2 at 55, Dan at 65. Carol saw 1, so W2 had not happened yet. Dan saw 2, so it had.
>
> **Step 4:** **Not linearizable.** Eve starts after Dan finishes, so she comes after Dan, and therefore after W2. W1 ended at 20, so it cannot be moved after W2. No write can restore the value 1.

#### Misconception 1: "Linearizable and serializable mean the same thing"

*Serializable* means whole transactions (groups of operations) give the same outcome as running them one at a time in **some** order.

|  | Linearizable | Serializable |
| --- | --- | --- |
| Unit judged | one operation on one object | a whole transaction, possibly many objects |
| Must respect real time? | **yes** | no |
| Groups several steps together? | no | **yes** |

**Serializable but not linearizable.** Alice commits `x = 7`. *Afterwards*, Bob's read-only transaction returns 4. The serial order "Bob, then Alice" explains it, so it is serializable. Real time forbids that order, so it is not linearizable.

**Linearizable but not serializable.** This is the lost update. A counter starts at 0, and transactions T1 and T2 each mean to add 1:

| Time | T1 | T2 |
| --- | --- | --- |
| 1 | read → 0 |  |
| 2 |  | read → 0 |
| 3 | write 1 |  |
| 4 |  | write 1 |

Every read and write is legal for one copy, so the operation history is linearizable. But running T1 and T2 one at a time, in either order, would give 2.

**Repair:** linearizable reads and writes do not make read-then-write safe. You need one indivisible operation, such as compare-and-set, or serializable transactions. A database that promises both properties is called *strictly serializable*.

#### Misconception 2: "All replicas must hold identical data at every instant"

The rules above never mention replicas. They judge only **what clients see**. Consider one leader and two followers, where only the leader answers clients.

```mermaid
sequenceDiagram
    participant A as Alice
    participant L as Leader
    participant F1 as Follower 1 (synchronous)
    participant F2 as Follower 2 (lagging)
    participant B as Bob
    A->>L: write x=7
    L->>F1: append x=7
    F1-->>L: stored durably
    Note over L: linearization point: reads now see 7
    L-->>A: ok
    B->>L: read x
    L-->>B: 7
    Note over F2: still holds x=4
    L->>F2: append x=7 (arrives later)
```

F2 differs from the others, yet no client can observe the difference. The history is linearizable.

This design depends on three conditions:

- Only the current leader answers reads.
- The leader does not show 7 to any reader until F1 has stored it.
- If the leader fails, only F1, which has the write, may be promoted.

Remove one and the illusion can break.

#### Boundary conditions

- **Unanswered operations.** If a write timed out, its point may fall *any time after invocation*, even much later, or the write may never happen. A client timeout does not cancel anything.
- **Safety only.** Linearizability is a safety property. Once completed responses are illegal, nothing later repairs them. It is not a liveness promise: a system that never answers breaks no rule here.
- **One object at a time.** It does not make changes to two objects happen together.
- **Clocks.** "Finished before" means true time. Timestamps from different machines can be skewed, so a test should record events on one monotonic clock.
- **Cost of checking.** The script tries every line-up, so it is practical only for small histories. Also, a passing run shows that *that history* was fine, not that the system always is.

### Exit Check (Production & Transfer)

Work these without looking back.

> [!question] 1. Produce a verdict and explain it  
> Initially `x = 0`. A writes 1 (0–100). B writes 2 (10–30). C reads (40–50) → 2. D reads (60–70) → 1. E reads (110–120) → 2.  
> Place the points, or prove that no placement exists. Then say what changes if E is removed.

> [!check]- Answer & Why  
> **Not linearizable.** B finishes before C starts. C reads 2 and D, later, reads 1, so A's write of 1 must take effect between C and D. That is allowed, because A's window is 0–100. From then on the value is 1: both writes are used up. E starts after D and reads 2, a contradiction. A cannot go anywhere else, because D needs the 1 to appear after C saw 2.
>
> **Without E it is linearizable:** B at 20, C at 45, A at 55, D at 65. A long-running write can take effect late in its window.

> [!question] 2. Defend against a hostile reviewer  
> Leader L1 is cut off from its followers but can still reach some clients. L2 is promoted with a newer epoch. A client writes `x = 7` through L2 and gets "ok" at 200 ms. At 300 ms another client reads from L1 and gets 4.  
> The designer says, "Followers reject L1's old fencing token, so we are linearizable." Is that right? If not, propose a fix and state what it assumes.

> [!check]- Answer & Why  
> **Wrong.** The write finished at 200 and the read started at 300, so the read must follow the write, yet it returned 4. Fencing protects a resource only when a request **reaches and is checked by** that resource. L1 answered the read from its own memory, so nothing checked it. This is split-brain showing up as a stale read.
>
> **Fix A:** after each read arrives, L1 confirms with a majority that none of them has accepted a newer epoch. This assumes L2 needed a majority to accept its epoch before writing. Any two majorities share a node, so that node exposes L1 as outdated. The cost is a round trip per read, and L1 cannot answer while cut off.
>
> **Fix B:** a time-bounded lease, so that L2 cannot act until L1's lease has expired. This assumes bounded clock drift. If L1's clock runs too slowly, or it relies on a lease check made before a long process pause, it can still serve old data.

> [!question] 3. New situation: the timeout  
> Initially `x = 4`. Alice sends `write 7` and times out. Later Bob reads 4. After Bob finishes, Carol reads 7. A teammate files a bug: "A failed write came back from the dead." Is linearizability violated?

> [!check]- Answer & Why  
> **No.** A timeout is not a failure response. It means Alice does not know the outcome. Her write is still unanswered, so its point may fall between Bob's read and Carol's read. The message may simply have been delayed.
>
> The real bug would be application code that treats "timed out" as "did not happen." If that matters, the client needs a way to resolve the uncertainty, such as retrying with the same request ID so the write is applied at most once.

### Retention Anchors

**Core primitives**

- **Single-copy illusion:** clients see nothing that one copy could not produce.
- **Linearization point:** the one instant, inside an operation's window, when it takes effect.
- **Real-time order constraint:** finished before the other started means ordered first.

**Causal edges**

- Overlap → freedom to choose the order.
- Completed before → no freedom.
- One chosen order → every reader must agree with it.
- One legal placement → the history passes. No legal placement → counterexample.

**Boundaries**

- Judges client-visible histories, not the internal equality of replicas.
- Covers single operations, not multi-step transactions.
- Promises safety, not that anyone gets an answer.

**The question to ask of any design:** "Can a read that *starts after* a write's *response* still be answered by someone who has not heard of that write?"

**Next:** ch04.it03 looks at weaker contracts, which relax some of these rules.
