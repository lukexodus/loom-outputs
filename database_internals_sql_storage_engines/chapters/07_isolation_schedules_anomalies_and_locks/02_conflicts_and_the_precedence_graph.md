## Conflicts and the Precedence Graph

### Advance Organizer

**Goal.** Take a finished schedule (a recorded interleaving of several transactions' reads and writes). Decide mechanically whether it is *conflict-serializable*, meaning you can turn it into a serial run by swapping only harmless neighbors. If it is, name an equivalent serial order. The procedure has three moves:

1. Find every *conflicting pair* of operations.
2. Draw one arrow per pair, which builds the *precedence graph*.
3. Run the *cycle test* on that graph.

**Refreshers.**

- From ch07.it01: a schedule interleaves the operations of several transactions while each transaction keeps its own order. It is serializable when its outcome equals that of some serial execution, one transaction fully and then the next.
- From ch00.it07: a directed graph is nodes joined by one-way arrows, and a cycle is a chain of arrows that returns to where it started.

**Default assumption.** Every transaction in every schedule here commits. Aborts come in later units.

**Notation.** $R_1(x)$ means transaction T1 reads item $x$, and $W_2(y)$ means T2 writes item $y$. An *item* is whatever the database tracks individually, here one row. A schedule reads left to right in time.

**When it applies.** You hold a complete history and ask whether it could have been replaced by a one-at-a-time run. It is pointless for one transaction or for an already serial schedule.

### Entry Prediction

Table `acct` holds two rows, `x` with balance 1000 and `y` with balance 500. Two transactions run:

```sql
-- T1: move 100 from x to y
UPDATE acct SET bal = bal - 100 WHERE id = 'x';      -- statement a
UPDATE acct SET bal = bal + 100 WHERE id = 'y';      -- statement b

-- T2: add 10% interest to both rows
UPDATE acct SET bal = bal + bal / 10 WHERE id = 'x'; -- statement c
UPDATE acct SET bal = bal + bal / 10 WHERE id = 'y'; -- statement d
```

Each `UPDATE` reads its row and then writes it, so statement a is $R_1(x)\,W_1(x)$. The server happens to execute the statements in the order **a, c, d, b**.

> [!question] Entry Prediction  
> (1) Compute the final balances of `x` and `y` for the order a, c, d, b.  
> (2) Compute the final balances for the two serial runs: T1 then T2 (a, b, c, d), and T2 then T1 (c, d, a, b).  
> (3) Does the interleaved result match either serial result? Guess what, in the order of events, makes it differ.

> [!check]- Answer & Why  
> **(1)** Statement a makes `x` = 900. Statement c adds 90, so `x` = 990. Statement d makes `y` = 500 + 50 = 550. Statement b makes `y` = 550 + 100 = 650. The result is **(990, 650)**.
>
> **(2)** T1 then T2 gives `x` = 900 → 990 and `y` = 600 → 660, so **(990, 660)**. T2 then T1 gives `x` = 1100 → 1000 and `y` = 550 → 650, so **(1000, 650)**.
>
> **(3)** No match. On row `x`, T1 acted before T2, so T1 saw a pre-interest world. On row `y`, T2 acted before T1, so T1 saw a post-interest world. No one-at-a-time order puts T1 first on `x` and second on `y`. This contradictory pair of orderings is what the rest of the unit detects without any arithmetic.

### Conceptual Why + Worked Example

#### Why only some pairs matter

Look at two *adjacent* operations from different transactions and ask whether swapping them changes anything.

| Adjacent pair | Same item? | Swap changes something? | Why |
| --- | --- | --- | --- |
| $R_1(x)$, $W_2(y)$ | no | no | Each operation touches its own row and sees the same data either way. |
| $R_1(x)$, $R_2(x)$ | yes | no | Neither changes `x`, so both see the same value in either order. |
| $R_1(x)$, $W_2(x)$ | yes | **yes** | Swapped, T1 reads the new value instead of the old one. |
| $W_1(x)$, $R_2(x)$ | yes | **yes** | Swapped, T2 reads the old value instead of T1's. |
| $W_1(x)$, $W_2(x)$ | yes | **yes** | The row's final value changes. |

**Conflicting operation pair:** two operations *conflict* when (a) they belong to different transactions, (b) they touch the same item, and (c) at least one is a write. Operations of the same transaction never form a pair, because their order is already fixed.

> [!warning] Misconception 1: "Two reads of the same row conflict."  
> They do not. Reads change nothing, so swapping them changes nothing (table row 2). Counting them invents arrows. Take two read-only transactions and the schedule $R_1(x)\,R_2(x)\,R_2(y)\,R_1(y)$. Counting reads would give T1→T2 (on `x`) and T2→T1 (on `y`), a cycle. Yet read-only transactions can interleave any way they like with no effect.

#### The precedence graph

**Precedence graph:** one node per transaction. Draw an arrow $T_i \to T_j$ when some operation of $T_i$ comes earlier in the schedule than a conflicting operation of $T_j$. The arrow reads "$T_i$ must come before $T_j$ in any serial run that behaves like this schedule", because swapping that pair would change an outcome.

**Procedure.**

1. Number the operations by time.
2. For each item, list its operations in time order.
3. Within each item, take every different-transaction pair with at least one write. The earlier operation's transaction points to the later one's.
4. Draw the nodes and arrows (one arrow per pair of transactions is enough).
5. Apply the cycle test.

**Cycle test:** if the graph has **no cycle**, the schedule is conflict-serializable. Any order of the transactions in which every arrow points forward (graph people call it a topological order) is an equivalent serial run. If the graph **has a cycle**, the schedule is not conflict-serializable.

#### Worked Example: schedule C (interleaved, acyclic)

Use T1 and T2 from the entry prediction, with operation lists T1 = $R(x)\,W(x)\,R(y)\,W(y)$ and T2 = the same. Schedule C:

| time | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | R(x) | W(x) |  | R(y) |  | W(y) |  |  |
| T2 |  |  | R(x) |  | W(x) |  | R(y) | W(y) |

**Step 1: split by item, in time order.**

- `x`: $R_1$@1, $W_1$@2, $R_2$@3, $W_2$@5
- `y`: $R_1$@4, $W_1$@6, $R_2$@7, $W_2$@8

*Why:* operations on different items can never conflict, so each item can be checked alone.

**Step 2: find the conflicting pairs on `x`.**

- $R_1$@1 and $W_2$@5 give T1→T2 (read-write).
- $W_1$@2 and $R_2$@3 give T1→T2 (write-read).
- $W_1$@2 and $W_2$@5 give T1→T2 (write-write).
- $R_1$@1 and $R_2$@3 are both reads, so they are skipped (Misconception 1).

**Step 3: the same on `y`.** $R_1$@4 and $W_2$@8, $W_1$@6 and $R_2$@7, and $W_1$@6 and $W_2$@8 all give T1→T2.

**Step 4: draw the graph.**

```mermaid
graph LR
    T1((T1)) -->|"x, y"| T2((T2))
```

**Step 5: cycle test.** There is one arrow and no way back, so there is no cycle. The equivalent serial order is T1, then T2.

**Check by swapping.** Each swap below is a neighbor pair from different transactions on different items, so none changes any outcome.

1. Swap $R_2(x)$@3 with $R_1(y)$@4.
2. Swap $W_2(x)$ with $W_1(y)$.
3. Swap $R_2(x)$ with $W_1(y)$.

The schedule becomes $R_1(x)\,W_1(x)\,R_1(y)\,W_1(y)\,R_2(x)\,W_2(x)\,R_2(y)\,W_2(y)$, which is serial. The acyclic graph guarantees such a sequence exists: some transaction has no incoming arrow, so nothing forces any of its operations to wait. Its operations can be bubbled to the front using only harmless swaps. Remove it and repeat.

#### Worked Example: schedule B (the cycle)

Schedule B is the entry-prediction order a, c, d, b: $R_1(x)\,W_1(x)\,R_2(x)\,W_2(x)\,R_2(y)\,W_2(y)\,R_1(y)\,W_1(y)$.

- `x` in time order is $R_1$, $W_1$, $R_2$, $W_2$. Every T1 operation precedes T2's, so the pairs give **T1→T2**.
- `y` in time order is $R_2$, $W_2$, $R_1$, $W_1$. For example $W_2(y)$@6 comes before $R_1(y)$@7, so the pairs give **T2→T1**.

```mermaid
graph LR
    T1((T1)) -->|"x"| T2((T2))
    T2 -->|"y"| T1
```

The loop T1→T2→T1 is a cycle. `x` demands "T1 first" and `y` demands "T2 first", so no serial order can satisfy both. This is why B's result (990, 650) matched neither serial run.

### Faded Example

Schedule F has three transactions:

| time | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| T1 |  | R(x) |  | W(x) |  |  |
| T2 |  |  |  |  | R(x) | W(y) |
| T3 | R(y) |  | W(y) |  |  |  |

**Step 1 (given).** `x` in time order is $R_1$@2, $W_1$@4, $R_2$@5. `y` in time order is $R_3$@1, $W_3$@3, $W_2$@6.

**Step 2 (given, item `x`).** $R_1$@2 and $R_2$@5 are both reads, so they are skipped. $W_1$@4 and $R_2$@5 give T1→T2.

**Step 3 (yours).** List every conflicting pair on `y` and the arrow each gives.

**Step 4 (yours).** Write the full arrow set and say whether it contains a cycle.

**Step 5 (yours).** List every serial order in which all arrows point forward.

> [!question] Faded Example  
> Complete steps 3 to 5 for schedule F. Then explain why step 5 may have more than one answer.

> [!check]- Answer & Why  
> **Step 3.** $R_3(y)$@1 and $W_2(y)$@6 give T3→T2. $W_3(y)$@3 and $W_2(y)$@6 give T3→T2. $R_3(y)$ and $W_3(y)$ belong to the same transaction, so they are not a pair.
>
> **Step 4.** The arrows are T1→T2 and T3→T2. T2 has no outgoing arrow, and a cycle would have to leave T2, so there is no cycle.
>
> 
>
```mermaid
graph LR
    T1((T1)) -->|"x"| T2((T2))
    T3((T3)) -->|"y"| T2
```
>
> **Step 5.** The valid orders are T1, T3, T2 and T3, T1, T2. T1 and T3 touch different items, so no arrow relates them and either may go first. The cycle test tells you whether an equivalent serial order exists. When there is one, it is often not unique.

### Boundary Conditions & Failure Modes

> [!warning] Misconception 2: "Transactions that never write the same row cannot form a cycle."  
> False. T1 reads `x` and writes `y`. T2 reads `y` and writes `x`. Take the schedule $R_1(x)\,R_2(y)\,W_1(y)\,W_2(x)$. Here $R_1(x)$ comes before $W_2(x)$, so T1→T2. Also $R_2(y)$ comes before $W_1(y)$, so T2→T1. The write sets $\{y\}$ and $\{x\}$ are disjoint, yet there is a cycle. Arrows come from read-write and write-read pairs too, and a cycle is just contradictory ordering demands. Shared write targets are not needed.

| Boundary | What breaks | What to do |
| --- | --- | --- |
| **Sufficient, not necessary** | A cycle proves the schedule is not *conflict*-serializable. It does not prove the outcome is wrong. | Treat "cycle" as "this test cannot vouch for it", not as "definitely corrupt". |
| **Incomplete history** | The graph reflects only the operations you wrote down. A later operation can add an arrow. | Run the test on the whole history. A running system cannot know the future, so later units add mechanisms that stop cycles from forming. |
| **Aborted transactions** | They are outside this model. | Assume all commit here. |
| **Item granularity** | Calling a whole table one item makes many more pairs conflict, so more cycles appear. Calling single rows items gives fewer. | State the item size before testing. A query that scans "all rows matching a condition" involves items that may not exist yet, which a later unit handles. |

**The sufficient-not-necessary example.** A *blind write* is a write made without reading first. Take $R_1(x)\,W_2(x)\,W_1(x)\,W_3(x)$ with T2 and T3 doing only blind writes.

- The arrows include T1→T2 (from $R_1(x)$ and $W_2(x)$) and T2→T1 (from $W_2(x)$ and $W_1(x)$), so there is a cycle.
- Yet T2's value is overwritten before anyone reads it. T1 still reads the original value, and T3's write is last. The outcome equals serial order T1, T2, T3.
- Such schedules are called *view-serializable*, a wider class than conflict-serializable. Testing for it is believed to be much more expensive, and the cheap conflict test is the one real systems build on. [Inference: the cost claim reflects the standard result that view-serializability testing is NP-complete.]

### Exit Check (Unassisted Problem & Transfer)

Schedule E, read left to right:

$W_1(x)\;R_2(x)\;R_2(z)\;W_2(y)\;R_3(y)\;W_3(z)\;R_1(z)$

> [!question] Exit Check  
> **(a)** Number the operations. List every conflicting pair with its arrow, and name one same-item pair you skipped and why.  
> **(b)** Draw the precedence graph. Is E conflict-serializable? If yes, give an order. If no, name the cycle.  
> **(c)** A colleague says: "T1, T2 and T3 each write a different item (`x`, `y`, `z`), so none of them can be in a cycle." Answer using your result.  
> **Transfer.** Move $R_1(z)$ to sit immediately after $W_1(x)$, which is still legal for T1's own order. Redo (a) and (b), and state what one moved operation did to the cycle.

> [!check]- Answer & Why  
> **(a)** Positions are 1 $W_1(x)$, 2 $R_2(x)$, 3 $R_2(z)$, 4 $W_2(y)$, 5 $R_3(y)$, 6 $W_3(z)$, 7 $R_1(z)$.
>
> - On `x`, $W_1$@1 and $R_2$@2 give T1→T2.
> - On `y`, $W_2$@4 and $R_3$@5 give T2→T3.
> - On `z`, $R_2$@3 and $W_3$@6 give T2→T3, and $W_3$@6 and $R_1$@7 give T3→T1.
> - Skipped: $R_2(z)$@3 and $R_1(z)$@7. Both are reads, so they do not conflict.
>
> **(b)** The arrows are T1→T2, T2→T3 and T3→T1. This is a cycle of length three, T1→T2→T3→T1, so E is **not** conflict-serializable. Cycles need not be pairs, so follow arrows beyond one step.
>
> **(c)** The colleague is wrong. The write sets $\{x\}$, $\{y\}$, $\{z\}$ are disjoint, yet the cycle exists. Each arrow comes from a write that another transaction reads, or from a read that another transaction later overwrites, which is Misconception 2 again.
>
> **Transfer.** Schedule E′ is $W_1(x)\,R_1(z)\,R_2(x)\,R_2(z)\,W_2(y)\,R_3(y)\,W_3(z)$.
>
> - On `x`, T1→T2.
> - On `y`, T2→T3.
> - On `z`, $R_1$@2 and $W_3$@7 give T1→T3, and $R_2$@4 and $W_3$@7 give T2→T3.
> - The arrows are T1→T2, T2→T3 and T1→T3. There is no cycle, and the only forward-pointing order is T1, T2, T3.
>
> Moving one read flipped T3→T1 into T1→T3 and dissolved the loop. A cycle is a set of ordering demands that contradict each other, and reversing one demand can resolve it. Later units study mechanisms that prevent such contradictions from arising.

### Retention Anchors

**Decision triggers**

- Asked "is this schedule serializable?" with a full history: split by item, list pairs, draw arrows, hunt for a cycle.
- You see two reads on the same item: skip them.
- You see two operations from one transaction: skip them.
- You find a cycle: write "not conflict-serializable", not "wrong outcome".

**Invariants**

- $T_i \to T_j$ means $T_i$'s operation came first *and* the two conflict.
- The graph is acyclic exactly when the schedule is conflict-serializable.
- Every forward-pointing order is an equivalent serial run, and there may be several.
- The verdict is relative to the chosen item size.

**Common error traps**

| Trap | Why it fails | Fix |
| --- | --- | --- |
| Drawing arrows for read-read pairs | Reads cannot change each other's results | Require at least one write |
| Checking only write-write overlaps | Read-write and write-read pairs create arrows too | Check all three conflict shapes |
| Reversing an arrow | The order of the pair is fixed by time | Earlier operation's transaction points to the later one's |
| Looking only for two-node loops | Cycles can be longer, as in schedule E | Follow arrows until you return or run out |
| Calling every cycle a corrupted outcome | The test is sufficient, not necessary (blind-write example) | Say "not conflict-serializable" |

**Spiral link.** The cycle hunt is the same path-following from ch00.it07, with transactions as nodes. The next unit takes individual recurring shapes of bad interleavings and shows what each does to a user-visible result.
