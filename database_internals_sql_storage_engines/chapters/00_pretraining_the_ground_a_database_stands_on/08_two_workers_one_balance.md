## Two Workers, One Balance

### Advance Organizer

A database server usually has many clients connected at once, such as several `psql` sessions. Sooner or later, two of them change the same piece of data at about the same moment. This unit gives you a way to find out, on paper, whether that can produce a wrong result.

Later chapters build on this when they study how a database keeps simultaneous work correct. Here there is only one shared number and two workers. A **worker** means any independently running program that carries out its own steps, such as one client's request.

**Refresher:** reading pseudocode means following the statements in order and tracking what value each name holds.

> [!question] Entry Prediction  
> A shared balance holds 100. At about the same time:
>
> - Worker A runs `balance = balance + 50`
> - Worker B runs `balance = balance - 30`
>
> Write down **every** final value you think is possible.

> [!check]- Answer & Why  
> **120, 150, or 70.**
>
> 120 is what you get when one worker finishes before the other starts. 150 and 70 happen when both workers look at the balance before either one changes it, so one change gets overwritten. This assumes nothing is protecting the balance. The rest of the unit shows exactly how this happens.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: open up the line

The line `balance = balance + 50` does at least two separate things to the shared number:

```text
x = read balance          # Read: copy the shared number into a private note, x
write balance = x + 50    # Write: replace the shared number
```

The note `x` is **private**: the other worker cannot see or change it. Here is one possible run.

| Time | Worker A | Worker B | Shared balance | Why it matters |
| --- | --- | --- | --- | --- |
| 1 | reads, so `x = 100` |  | 100 | A now holds a copy |
| 2 |  | reads, so `y = 100` | 100 | B holds a copy too |
| 3 | writes 100 + 50 |  | 150 | A's deposit is in |
| 4 |  | writes 100 − 30 | **70** | B calculated from the old 100 |

At time 4, B's note is **stale**: it no longer matches the shared number. B's write replaces 150 with 70, and the deposit of 50 has no effect. This is called a **lost update**.

#### Representational: list every order

Call the four steps Ra and Wa (A reads, A writes), and Rb and Wb (B reads, B writes).

A worker cannot write before it has read, so Ra always comes before Wa, and Rb before Wb. With four time slots, A can occupy slots 1-2, 1-3, 1-4, 2-3, 2-4 or 3-4, and B takes the rest. That gives exactly **6** possible orders.

| # | Order | Final balance | Verdict |
| --- | --- | --- | --- |
| 1 | Ra Wa Rb Wb | 120 | correct |
| 2 | Rb Wb Ra Wa | 120 | correct |
| 3 | Ra Rb Wa Wb | 70 | A's update lost |
| 4 | Ra Rb Wb Wa | 150 | B's update lost |
| 5 | Rb Ra Wa Wb | 70 | A's update lost |
| 6 | Rb Ra Wb Wa | 150 | B's update lost |

The same six orders drawn as a tree, where each path from the top to a leaf is one possible run:

```mermaid
---
title: Every order of two read-then-write workers
---
flowchart TD
  S["balance = 100"]
  S --> A1["A reads"]
  S --> B1["B reads"]
  A1 --> A2["A writes"]
  A2 --> A3["B reads, B writes<br/>120 correct"]
  A1 --> A4["B reads"]
  A4 --> A5["A writes, B writes<br/>70 lost"]
  A4 --> A6["B writes, A writes<br/>150 lost"]
  B1 --> B2["B writes"]
  B2 --> B3["A reads, A writes<br/>120 correct"]
  B1 --> B4["A reads"]
  B4 --> B5["B writes, A writes<br/>150 lost"]
  B4 --> B6["A writes, B writes<br/>70 lost"]
```

#### Abstract: names and a rule

- An **interleaving** is one merged order of the workers' steps that keeps each worker's own steps in their original order. The table lists all six.
- A **race condition** exists when whether the result is correct depends on which interleaving happens.

**Rule for this pattern** (two workers, each reading once and then adding or subtracting a nonzero amount): an update is lost exactly when **both reads happen before either write**.

#### Faded Example

> [!question] Complete the trace  
> The balance starts at 10. A adds 5 and B adds 2, so the correct result is 17. Fill in the blanks.
>
| Order | A's note | B's note | Final | Lost? |
| --- | --- | --- | --- | --- |
| Ra Wa Rb Wb | 10 | 15 | 17 | none |
| Ra Rb Wa Wb | 10 | ___ | ___ | ___ |
| Rb Ra Wb Wa | ___ | 10 | ___ | ___ |

> [!check]- Answer & Why
>
| Order | A's note | B's note | Final | Lost? |
| --- | --- | --- | --- | --- |
| Ra Rb Wa Wb | 10 | **10** | **12** | **A's +5** |
| Rb Ra Wb Wa | **10** | 10 | **15** | **B's +2** |
>
> In both rows, each worker read before anyone wrote, so both notes say 10. The **last writer** determines the final value, and its note knows nothing about the other worker's change.

### First-Principles Mechanism & Misconceptions

#### Why it happens

The cause is a **gap between reading and writing**. A worker decides what to write using what it saw earlier. If another worker changes the shared number inside that gap, the decision rests on old information. Nothing crashes and no error message appears.

#### Closing the gap: mutual exclusion

**Mutual exclusion** is a guarantee that while one worker is inside a protected stretch of steps, no other worker can be inside a protected stretch for the same data.

A common tool for this is a **lock**: a marker that only one worker can hold at a time. Anyone else who asks for it must wait until it is released.

```text
acquire(balance_lock)     # wait here if someone else holds it
x = read balance
write balance = x + 50
release(balance_lock)     # let the next worker in
```

Worker B runs the same code, subtracting 30 and using the **same** lock.

| Time | Worker A | Worker B | Shared balance |
| --- | --- | --- | --- |
| 1 | acquires lock |  | 100 |
| 2 | reads 100 | asks for lock, **waits** | 100 |
| 3 | writes 150 | waiting | 150 |
| 4 | releases lock | waiting | 150 |
| 5 |  | acquires lock, reads 150 | 150 |
| 6 |  | writes 120, releases lock | **120** |

Of the six interleavings, only orders 1 and 2 can still happen. The lock works by **removing bad orders**, not by making either worker faster or more careful. The price is that one worker sometimes has to wait.

#### Misconception 1: "One line of code is one indivisible step"

> [!question] Predict  
> Each worker's code is a single line: `balance += 50` and `balance -= 30`. With only two lines, are there only two possible orders, A then B or B then A?

> [!check]- Answer & Why  
> **Refute:** no. A short way of writing something says nothing about how many steps carry it out. `balance += 50` still has to get the old value, add to it and store the result, and another worker can act between those steps.
>
> **Repair:** count the separate touches of shared data, not the lines. Treat an operation as **indivisible** (nothing can happen partway through it) only when the system running it documents that guarantee.

#### Misconception 2: "A bug that rarely appears is practically harmless"

> [!question] Predict  
> Assume, for illustration, that 1 in 10,000 pairs of requests loses an update. Each test run makes one such pair, and runs are independent. Would 100 test runs probably catch it? What happens over 1,000,000 pairs in a day?

> [!check]- Answer & Why  
> **Refute:** 100 runs have only about a 1 in 100 chance of showing the bug even once. Yet 1,000,000 pairs at 1 in 10,000 gives about **100 lost updates per day**.
>
> **Repair:** judge a race by whether a bad interleaving **can** happen and what it damages. A passing test shows that *there exists* a run with a correct result. Safety is a claim that *for every* interleaving the result is correct.

Note also that "4 of 6 orders are bad" does **not** mean 67% of real runs fail. Real timing does not pick the six orders equally often. The count tells you what is possible, not how frequent it is.

#### Boundary conditions

- **A race needs shared data and at least one change to it.** Workers that only read, or that use completely separate data, cannot disturb each other this way.
- **The model is simplified.** It assumes each single read and write is indivisible and immediately visible to the other worker. Where that is not true, there can be bad outcomes beyond these six orders.
- **A lock only restrains workers that use it.** It must be the same lock, held from the read through the write.
- **A lock does not choose who goes first.** Start at 100, with A adding 50 and B doubling. A then B gives 300, while B then A gives 250. Both are one-at-a-time results. If only one is acceptable, you need a further rule about order.
- **Hand enumeration stays small only briefly.** Two workers with 2 steps each have 6 interleavings, with 3 steps each have 20, and with 10 steps each have 184,756. For larger cases you need a rule that covers all of them, such as mutual exclusion.

### Contrasting Cases

| Case | What the workers do | Race? | Reason |
| --- | --- | --- | --- |
| Visit counter | Both read 7, both write 7 + 1 | **Yes** | Can end at 8 instead of 9 |
| Last seat | Each reads `seats = 1`; if above 0, writes `seats - 1` and issues a ticket | **Yes** | Both can issue a ticket. `seats` ends at 0, which looks normal, but 2 tickets exist for 1 seat |
| Separate balances | A changes balance 1, B changes balance 2 | No | Many interleavings, same result in all |
| Two reports | Both only read the balance | No | Nothing changes |

The "last seat" case shows that checking the final number is not enough. You must check everything the workers **did** based on what they read.

Three attempted fixes for the balance:

| Lock placement | Safe? | Reason |
| --- | --- | --- |
| Around the write only | **No** | Both can still read 100 before either writes |
| Around the read, released, then taken again for the write | **No** | The gap between read and write is still open |
| Around read and write together, same lock for both workers | **Yes** | No one can act inside the gap |

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why the order Ra Rb Wb Wa turns a starting balance of 100 into 150 when A adds 50 and B subtracts 30.

> [!check]- Answer & Why  
> Both workers copy 100 into private notes. B writes 70. A then writes 100 + 50 = 150, using its note from before B's change. B's update is lost. The essential cause is that A's write depended on a value that had become stale, not merely that A wrote last.

> [!question] 2. Discrimination  
> Two workers each add 1 to a counter. Which designs still have a race?
>
> - (a) No lock.
> - (b) One shared lock around both read and write.
> - (c) Worker A uses lock L1 and worker B uses lock L2, each around read and write.
> - (d) One shared lock, taken and released once around the read and again around the write.

> [!check]- Answer & Why  
> **(a), (c) and (d).** In (a) nothing restricts the order. In (c) holding L1 does not stop anyone from getting L2, so the workers never wait for each other. In (d) the other worker can read or write between the two protected stretches. Only (b) covers the whole gap with something both workers respect.

> [!question] 3. Novel transfer  
> A game stores a high score of 50. A scored 90 and B scored 70. Each worker runs:
>
> 
>
```text
h = read high
if mine > h:
    write high = mine
```
>
> List all interleavings and mark those that leave the wrong high score.

> [!check]- Answer & Why  
> The correct result is 90.
>
| Order | Final | Verdict |
| --- | --- | --- |
| Ra Wa Rb (B writes nothing) | 90 | correct |
| Rb Wb Ra Wa | 90 | correct |
| Ra Rb Wa Wb | 70 | **lost** |
| Ra Rb Wb Wa | 90 | correct |
| Rb Ra Wa Wb | 70 | **lost** |
| Rb Ra Wb Wa | 90 | correct |
>
> Only 2 are bad. Both reads coming first makes trouble **possible**, but here the result is wrong only if the lower score is written last. The earlier rule was for adding and subtracting, so for a new kind of operation you must trace the orders again.

> [!question] 4. Spiral link: locks and `fsync`  
> A worker holds the correct lock, reads a balance from a file, writes the new value, and releases the lock. It never calls `fsync`. Then the power fails. Is the new balance guaranteed to be on storage?

> [!check]- Answer & Why  
> **No.** The new value may exist only in the volatile page cache, which loses its contents at power failure. The lock controls **which workers can act when**. `fsync` is a **durability barrier**, which concerns what survives. Solving one problem does not solve the other.

### Retention Anchors

**Primitives**

- **Interleaving:** a merged order of steps that preserves each worker's own order.
- **Race condition:** correctness depends on which interleaving occurs.
- **Mutual exclusion:** only one worker at a time inside the protected stretch for the same data.

**Causal edges**

- Read, then a gap, then a write → the value read can become stale.
- Writing from a stale value → another worker's update can be lost.
- Same lock held across the whole gap → those bad orders cannot happen.

**Refuted**

- ~~One line is one step.~~ Count the touches of shared data.
- ~~Rare means harmless.~~ Rare events accumulate at high volume.
- ~~Passing tests show there is no race.~~ Tests sample some orders, while safety is about all of them.

**Next:** Chapter 1 begins with how a database describes the shape of the data it stores.
