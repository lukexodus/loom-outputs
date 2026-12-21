## Shared, Exclusive and Two-Phase Locking

### Advance Organizer

**Goal.** You will step a schedule through a **lock table** (a record of who holds which lock), marking each grant, wait and release, and say whether the result is safe.

**Prerequisite refreshers.**

- **Conflicts and the precedence graph:** two operations conflict if they come from different transactions, touch the same data and at least one writes; draw an arrow from the transaction that went first, and a cycle means no serial order gives the same conflicts.
- **Dirty reads and lost updates:** a dirty read sees another transaction's uncommitted write, and a lost update happens when one write overwrites another that it never took into account.

**When this applies.** Use this procedure when several transactions read and write the same **items**. In this unit an item is one existing row or value, and all the numbers are invented for teaching.

**Notation.**

| Symbol | Meaning |
| --- | --- |
| `r1(A)`, `w1(A)` | transaction T1 reads or writes item A |
| `c1`, `a1` | T1 commits or aborts |
| `S1(A)`, `X1(A)` | T1 gets a shared or exclusive lock on A |
| `un1(A)` | T1 releases (unlocks) its lock on A |

A **lock** is a permission that a transaction must hold before it touches an item. We need locks first, and only then a rule for *when to release them*.

> [!question] Entry Prediction  
> A = 100 and B = 100 are two account balances. T1 moves 30 from A to B. T2 reads both and reports the total.
>
> Each transaction locks an account just before using it and releases it immediately afterwards. Nobody can touch an account while someone else is changing it.
>
> Can T2 report a total other than 200? Decide, and say why, before reading on.

> [!check]- Answer & Why  
> Yes. T2 can report **170**. T2 can read A after T1 has subtracted 30, then read B before T1 has added 30. Each single access is protected, but the *pair* of changes is not. Worked Example 1 traces this.

### Conceptual Why + Worked Example

#### Step 1: Two kinds of lock

Picture a whiteboard. Many people can read it at once. Someone rewriting it needs everyone else to stay away until they finish.

- A **shared lock (S)** is permission to read. Several transactions can hold S on the same item.
- An **exclusive lock (X)** is permission to write (and read). While one transaction holds X, no other transaction holds any lock on that item.

The **compatibility matrix** turns this into a lookup. It compares your request with a lock held by **another** transaction on the **same item**.

| You request ↓ / Another holds → | nothing | S | X |
| --- | --- | --- | --- |
| **S** | grant | grant | wait |
| **X** | grant | wait | wait |

A transaction holding S may later ask for X on the same item. This is called an **upgrade**, and it is granted only if no *other* transaction holds a lock there. Your own S does not stand in your way.

**How to step through a schedule:**

1. Before a read, request S (an X you already hold also covers it). Before a write, request X.
2. Check the matrix against every other holder of that item.
3. If all are compatible, grant. Otherwise the transaction waits.
4. A waiting transaction performs **none** of its later steps.
5. After a release, check again whether a waiting request can now be granted.

> [!question] Checkpoint 1  
> T1 and T2 both hold S on A. T1 requests X on A. T3 holds X on B. Does T3's lock matter, and what happens to T1?

> [!check]- Answer & Why  
> T1 waits, because T2 holds S on A and X is incompatible with another transaction's S. T3's lock is irrelevant: it is on a different item.

#### Step 2: Worked Example 1, releasing early

We need to see locks fail first, because that shows what the release rule must fix.

Start with A = 100 and B = 100.

| # | Action | Value seen or written | Why it is allowed |
| --- | --- | --- | --- |
| 1 | `X1(A)`, `r1(A)`, `w1(A)` | 100 → 70 | nobody holds A |
| 2 | `un1(A)` |  | T1 has finished with A |
| 3 | `S2(A)`, `r2(A)`, `un2(A)` | reads 70 | A is free |
| 4 | `S2(B)`, `r2(B)`, `un2(B)` | reads 100 | B is free |
| 5 | `X1(B)`, `r1(B)`, `w1(B)`, `un1(B)` | 100 → 130 | B is free again |
| 6 | `c1`, `c2` | T2 total = **170** |  |

Every grant obeyed the matrix, yet the answer is wrong. Now apply the precedence graph:

```mermaid
graph LR
    T1 -->|"A: w1 before r2"| T2
    T2 -->|"B: r2 before w1"| T1
```

The graph has a cycle, so this schedule matches neither "T1 then T2" nor "T2 then T1".

**Misconception refuted: "Releasing a lock as soon as the row has been used is safe."** Finishing with one row does not mean the transaction is finished. Step 2 exposed a half-completed transfer.

#### Step 3: Two-phase locking

**Two-phase locking (2PL)** adds one rule: **after a transaction releases any lock, it never acquires another one.** An upgrade counts as acquiring.

This gives each transaction a **growing phase** (acquire only) followed by a **shrinking phase** (release only). In Worked Example 1, T1 broke the rule at step 5 by locking B after releasing A.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" role="img" aria-label="Number of locks held over time under three release rules (svg_diagram)">  
<title>Locks held over time (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle">  
<text x="110" y="24">Early release</text>  
<text x="330" y="24">Basic 2PL</text>  
<text x="550" y="24">Strict 2PL</text>  
<text x="110" y="175">up, down, up again</text>  
<text x="330" y="175">up, then only down</text>  
<text x="550" y="175">X kept until commit</text>  
<text x="330" y="195">height = locks held, left to right = time, dashed line = commit</text>  
</g>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<polyline points="20,150 40,150 40,110 75,110 75,150 120,150 120,110 155,110 155,150 200,150" />  
<polyline points="240,150 260,150 260,110 295,110 295,70 340,70 340,110 370,110 370,150 420,150" />  
<polyline points="460,150 480,150 480,110 515,110 515,70 555,70 555,110 605,110 605,150 640,150" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4">  
<line x1="180" y1="45" x2="180" y2="155" />  
<line x1="400" y1="45" x2="400" y2="155" />  
<line x1="605" y1="45" x2="605" y2="155" />  
</g>  
</svg>

In the strict panel, the early downward step is a shared lock and the final one is an exclusive lock.

#### Step 4: Why two phases prevent cycles

Call the moment a transaction gets its **last** lock its **lock point**.

Suppose the precedence graph has an arrow T1 → T2 because of item Q:

1. T1 touched Q first, and the two operations conflict, so their locks are incompatible.
2. Therefore T1 had to release Q before T2 could lock it.
3. T1's release came after T1's lock point (two-phase rule).
4. T2's lock on Q came at or before T2's lock point.

So T1's lock point is **earlier** than T2's. Every arrow points from an earlier lock point to a later one. A cycle would require T1's lock point to be earlier than itself, which is impossible. No cycle means the schedule is equivalent to a serial one.

> [!question] Checkpoint 2  
> Is `S1(A) X1(B) un1(A) S1(C)` two-phase? Explain using the phases.

> [!check]- Answer & Why  
> No. `un1(A)` starts the shrinking phase, so `S1(C)` is a forbidden new acquisition. It does not matter that C is a different item: the rule covers the whole transaction.

#### Step 5: Strict two-phase locking

We need one more rule because 2PL alone says nothing about **commit**.

Here T1 uses only A, so releasing it early still counts as two-phase:

`X1(A) w1(A)=70 un1(A) S2(A) r2(A)=70 c2 a1`

T2 committed after reading 70, then T1 aborted. That is a dirty read of a value that was undone.

**Strict 2PL** is two-phase locking **plus: every exclusive lock is held until its transaction commits or aborts.** On abort, the writes are undone before the X locks are released. Others therefore cannot read or overwrite uncommitted data.

Shared locks may be released before commit, but only once the transaction will request no more locks. Holding **all** locks to the end is usually called **rigorous 2PL**. Some books use "strict" for that version, so check the definition.

#### Step 6: Worked Example 2, the transfer under strict 2PL

The requests arrive in the same order as in Worked Example 1. A = 100, B = 100.

| # | Action | A locks | B locks | Why |
| --- | --- | --- | --- | --- |
| 1 | `S1(A)`, reads 100 | T1:S | free | no other holder |
| 2 | `X1(A)`, writes 70 | T1:X | free | upgrade: T1 is the only holder |
| 3 | `S2(A)` **waits** | T1:X | free | S conflicts with another's X |
| 4 | `S1(B)`, reads 100 | T1:X | T1:S | T2 is waiting, T1 continues |
| 5 | `X1(B)`, writes 130 | T1:X | T1:X | upgrade allowed |
| 6 | `c1`, release both | free | free | X locks may go now |
| 7 | `S2(A)`, reads 70 | T2:S | free | the wait ends |
| 8 | `S2(B)`, reads 130 | T2:S | T2:S | B is free |
| 9 | `c2`, release both | free | free |  |

T2 reports 70 + 130 = **200**, the same as running T1 and then T2.

### Faded Example

A counter C starts at 10. T1 adds 1 and T2 adds 5. Without locks, both can read 10, and the later write erases the earlier one. Now use strict 2PL. Requests arrive in this order: `r1(C) r2(C) w1(C) w2(C) c1 c2`.

> [!question] Fill in (a) to (e)
>
| # | Request | Locks held on C before | Decision |
| --- | --- | --- | --- |
| 1 | `S1(C)`, T1 reads 10 | none | grant |
| 2 | `S2(C)`, T2 reads ___ | T1:S | **(a)** |
| 3 | `X1(C)` | T1:S, T2:S | **(b)** |
| 4 | `X2(C)` | T1:S, T2:S | **(c)** |
>
> **(d)** Can either transaction now reach its commit? Why?
>
> **(e)** Has an update been lost?
>
> **Extension:** suppose each transaction requests X *before* its read. What is the final value of C?

> [!check]- Answer & Why  
> **(a)** Grant, and T2 reads 10. S is compatible with S.
>
> **(b)** T1 waits, because T2 holds S.
>
> **(c)** T2 waits, because T1 holds S.
>
> **(d)** No. Each needs the other to release, neither can release before finishing, and neither can finish while waiting. This permanent mutual waiting is a **deadlock**.
>
> **(e)** No. Neither write happened and C is still 10. The update was not lost, but the transactions made no progress.
>
> **Extension:** T1 gets X, so T2 waits at its very first request. T1 writes 11 and commits. T2 then reads 11 and writes 16. The final value is **16**. This removes the deadlock in *this* case, not in all cases.

**Misconception refuted: "Two-phase locking prevents deadlocks."** Both transactions above obeyed strict 2PL and still deadlocked. 2PL guarantees a serializable order for what commits, not that every transaction will get to commit.

### Boundary Conditions & Failure Modes

#### Phantoms: you cannot lock a row that is not there

Event 7 has two ticket rows, k1 and k2.

| # | T1 | T2 | Lock result |
| --- | --- | --- | --- |
| 1 | counts event 7 tickets: **2** |  | S on k1 and k2 |
| 2 |  | inserts k3 for event 7, commits | X on new row k3 is granted |
| 3 | counts again: **3** |  | S on k3 is granted |

T1 kept every lock it took, and T2 followed the rules too. The insert still changed the answer to T1's question. This is a **phantom**.

The earlier proof assumed that every conflict passes through a lock on a shared item. At step 1 there was no k3 to lock. **Locking only existing rows does not stop phantoms.**

#### Where each rule breaks

| Rule in use | What can still go wrong |
| --- | --- |
| S and X locks, released after each use | non-serializable results |
| Basic 2PL | dirty reads, deadlocks |
| Strict 2PL on existing rows | phantoms, deadlocks |

This unit is a textbook locking model, not a description of every database. In particular, a plain `SELECT` in PostgreSQL does not take shared row locks. PostgreSQL's own locks are the next unit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace it  
> A = 5 and B = 5. T1 moves 3 from B to A. Use strict 2PL, with shared locks also kept until commit. T1 requests X directly for its writes.
>
> Requests arrive in this order: `w1(A) r2(A) r3(B) w1(B) c3 c1 c2`
>
> Give the order in which steps actually execute, every wait, the values T2 and T3 read, and an equivalent serial order.

> [!check]- Answer & Why
>
> 1. `X1(A)` granted, T1 writes A = 8.
> 2. `S2(A)` waits on T1's X.
> 3. `S3(B)` granted, T3 reads **5**.
> 4. `X1(B)` waits on T3's S.
> 5. `c3` releases B, so `X1(B)` is granted and T1 writes B = 2.
> 6. `c1` releases A and B.
> 7. `S2(A)` is granted, T2 reads **8**, then `c2`.
>
> Executed order: `w1(A) r3(B) c3 w1(B) c1 r2(A) c2`.
>
> Serial order: **T3, T1, T2**. The arrows are T3 → T1 (B was read before it was written) and T1 → T2 (A was written before it was read), with no cycle. `c1` had to be postponed because a waiting transaction cannot run later steps.

> [!question] Problem 2: classify  
> For each, say whether it is two-phase, and whether it is strict 2PL.
>
> - (i) `S1(A) X1(B) un1(A) c1 un1(B)`
> - (ii) `S1(A) un1(A) X1(B) c1 un1(B)`
> - (iii) `X1(A) S1(B) un1(A) un1(B) c1`

> [!check]- Answer & Why
>
> - (i) Two-phase and strict. The S lock is released after the last acquisition, and X is held past commit. It is not rigorous, since S was released early.
> - (ii) Not two-phase, so not strict 2PL either. `X1(B)` comes after a release.
> - (iii) Two-phase but not strict. The X lock on A is released before commit.

> [!question] Problem 3: transfer to a new case  
> Room 5 must have at most one booking, and it has none. T1 and T2 each check for a booking and, finding none, insert one. Both use strict 2PL on rows. Can the room end up double-booked? Explain in terms of what gets locked.

> [!check]- Answer & Why  
> Yes. Both checks find zero rows, so there is nothing to lock. Each transaction then takes X on its **own, different** new row, and both requests are granted. Both commit, leaving two bookings.
>
> In either serial order, the second transaction would see one booking and would not insert. So the result is not serializable, even though both followed strict 2PL. The problem is a conflict over the *absence* of a row, which locks on existing rows cannot capture.

### Retention Anchors

**Decision triggers**

- Read → need S or X. Write → need X.
- New request → check **other** holders of the **same** item.
- Release seen → any later acquisition by that transaction breaks 2PL.
- X released → check that commit or abort came first (strictness).
- Mutual waiting → deadlock.
- Question about "all rows matching a condition" → suspect phantoms.

**Invariants**

- S is compatible only with S. X is compatible with no other transaction's lock.
- 2PL: acquire, then release, never back again. This orders transactions by lock point.
- Strict 2PL: X locks last until the transaction ends.

**Common traps**

- "I am done with this row, so I can release it."
- "2PL means no deadlocks."
- "Every access was locked, so the schedule is serializable."
- "Strict 2PL stops every anomaly."
