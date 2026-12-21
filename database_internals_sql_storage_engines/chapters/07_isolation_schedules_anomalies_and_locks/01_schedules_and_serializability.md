## Schedules and Serializability

### Advance Organizer

**Where this fits.** This unit opens the chapter on **isolation**, which is about what transactions that overlap in time are allowed to see and do to each other.

Two ideas you already have:

- **Transactions** (ch06.it01): a committed transaction takes full effect and is kept, and an aborted one leaves no effect.
- **Two Workers, One Balance** (ch00.it08): when two workers' steps interleave, the result can be wrong even though each worker's code is right.

**The problem.** Running transactions one after another is easy to reason about, but slow. While one transaction waits for a disk read or an `fsync`, another could be working. So databases overlap them, and we need a precise test for whether a particular overlap did any harm.

> [!question] Entry Prediction  
> A balance is 100. Transaction **T1** deposits 100. Transaction **T2** adds 10% interest.
>
> 1. T1 goes first: it reads an unrelated settings value.
> 2. T2 reads the balance (100), writes 110, and commits.
> 3. T1 reads the balance (110), writes 210, and commits.
>
> T1 started first. Is 210 an acceptable result, or must the database produce 220? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **210 is acceptable.** It is exactly what you get by running all of T2 and then all of T1. T1's early read of an unrelated value does not oblige the database to treat T1 as "first". The rest of this unit makes that argument precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scenario

Two accounts start at `A = 100` and `B = 100`. Two programs run against them:

| Transaction | What its code does |
| --- | --- |
| T1 (bonus) | add 100 to A, then add 100 to B |
| T2 (interest) | add 10% to A, then add 10% to B |

We write each step in a short notation:

- `r1(A)` means T1 **reads** item A. An **item** is one named value, such as one row's balance.
- `w1(A)` means T1 **writes** item A.
- `c1` means T1 **commits**.

#### Step 2: Run them with no overlap

A **serial execution** runs one transaction completely, through its commit, before the next one begins. With two transactions there are two serial orders.

| Serial order | T1 reads (A, B) | T2 reads (A, B) | Final (A, B) |
| --- | --- | --- | --- |
| T1 then T2 | 100, 100 | 200, 200 | 220, 220 |
| T2 then T1 | 110, 110 | 100, 100 | 210, 210 |

The two answers differ, and **both are correct**. Each is what happens when the two programs run without disturbing each other.

#### Step 3: Now let them overlap (worked example)

A **schedule** (also called a **history**) is the single ordered list of the steps that several transactions actually performed. Each transaction's own steps stay in the order its code issued them. Steps from different transactions may be mixed.

Here is schedule **H1**. This paper model keeps one current value per item, and a read returns the latest value written before it.

```mermaid
sequenceDiagram
    participant T1 as T1 bonus
    participant DB as Database
    participant T2 as T2 interest
    T1->>DB: r1(A) gets 100
    T1->>DB: w1(A) stores 200
    T2->>DB: r2(A) gets 200
    T2->>DB: w2(A) stores 220
    T1->>DB: r1(B) gets 100
    T1->>DB: w1(B) stores 200
    T1->>DB: c1
    T2->>DB: r2(B) gets 200
    T2->>DB: w2(B) stores 220
    T2->>DB: c2
```

To judge H1, work in three moves.

1. **Record what each transaction saw.** T1 read (100, 100) and T2 read (200, 200). We check this because a read may be shown to a user or used in a decision.
2. **Record what was left behind.** The final state is (220, 220). We check this because every later transaction starts from it.
3. **Look for a serial order with the same record.** The row "T1 then T2" matches on all reads and on the final state.

So H1 **behaved as if** T1 ran entirely before T2, even though their steps were mixed. That is a **serializable outcome**.

#### Step 4: Your turn (faded example)

> [!question] Judge schedule H2  
> `r1(A) w1(A) r2(A) w2(A) r2(B) w2(B) c2 r1(B) w1(B) c1`
>
> Start from `A = 100`, `B = 100`, with the same two programs. Fill in the blanks.
>
> - T1 reads A = ___ and B = ___
> - T2 reads A = ___ and B = ___
> - Final state: A = ___ , B = ___
> - Matching serial order, if any: ___
> - Verdict: ___

> [!check]- Answer & Why
>
> - T1 reads A = 100 and B = **110**, because T2 had already added interest to B.
> - T2 reads A = **200** and B = 100.
> - Final state: A = **220**, B = **210**.
> - No serial order matches.
> - **Not serializable.**
>
> On A, T1 went before T2. On B, T2 went before T1. A serial execution has one order for the **whole** transaction, so it can never be "T1 first here, T2 first there".

#### Step 5: The abstract rule

A schedule $S$ is **serializable** when at least one serial order $O$ of the same committed transactions, run from the same starting state, matches it:

$$
S \text{ is serializable} \iff \exists\, O : \text{reads}(O) = \text{reads}(S) \ \text{and} \ \text{final}(O) = \text{final}(S)
$$

Here $\iff$ means "exactly when", and $\exists$ means "there exists".

```mermaid
flowchart TD
    A["Record every value read and the final state"] --> B["Pick a serial order not yet tried"]
    B --> C["Run it on paper from the same start"]
    C --> D{"Reads and final state all match?"}
    D -->|yes| E["Verdict: serializable"]
    D -->|no| F{"Any serial order left?"}
    F -->|yes| B
    F -->|no| G["Verdict: not serializable"]
```

One match is enough to say yes. To say no, you must rule out **every** order. For $n$ transactions there are $n!$ orders ("n factorial", the product $n \times (n-1) \times \dots \times 1$): 2 orders for two transactions, 6 for three, 24 for four.

---

### First-Principles Mechanism & Misconceptions

#### Why serial orders are the yardstick

A programmer writes a transaction assuming the data will hold still while it runs. Suppose the data obeys a rule, such as "a transfer never changes the total money". Such a rule is called an **invariant**.

1. Each transaction, run alone, keeps the invariant true.
2. In a serial execution, the second transaction starts from the valid state the first one left.
3. So any serial order, of any length, ends in a valid state.
4. A serializable schedule has the same reads and final state as one of those orders, so it inherits that guarantee.

The argument depends on step 1. **Serializability cannot repair a transaction that is wrong when run alone.**

#### Where the model applies, and where it stops

| Condition | What it means for you |
| --- | --- |
| All transactions commit | We compare committed work only. Effects of aborts need extra care, which this test alone does not supply. |
| Same start, same programs | A match found by comparing numbers holds for **those** starting values. Other values can expose a difference. |
| Values actually returned | A real system may return an older row version. Judge the value the read returned, not the value you expected from its position in the list. |
| No wall-clock promise | The matching serial order may disagree with the order in which things happened in real time. |

A general guarantee must hold for every starting state, not just one lucky set of numbers.

#### Misconception 1: "Serializable means one at a time"

> [!question] Predict  
> A monitoring tool shows that T1 and T2 were both active at the same moment, with their steps mixed. Can the schedule still be serializable?

> [!check]- Answer & Why  
> **Yes.** H1 is the counterexample: its steps are mixed, yet its reads and final state equal "T1 then T2".
>
> **Repair:** *serial* describes how the steps **ran**. *Serializable* describes what the run **produced**. Every serial schedule is serializable, but not every serializable schedule is serial.

#### Misconception 2: "Only the start order is correct"

> [!question] Predict  
> T1 issued its first step before T2 did. A schedule matches "T2 then T1" but not "T1 then T2". Is it serializable?

> [!check]- Answer & Why  
> **Yes.** The definition asks for *some* serial order and never consults start times. The entry prediction was exactly this case.
>
> **Repair:** the matching order is something you **find** from the reads and final state. It is not fixed in advance by who started, or who committed, first.

---

### Contrasting Cases

#### Case A: Right final state, wrong reads (non-example)

`A = 100`, `B = 100`. **T3** transfers 50 from A to B. **T4** is an audit that reads both and reports the total.

`r4(A) r3(A) w3(A) r3(B) w3(B) c3 r4(B) c4`

> [!question] Is this serializable?  
> Work out what T4 reports before you decide.

> [!check]- Answer & Why  
> **No.** T4 reads A = 100 (before the transfer) and B = 150 (after it), so it reports 250 when only 200 exists.
>
| Order | T4 reads (A, B) | Final (A, B) |
| --- | --- | --- |
| T3 then T4 | 50, 150 | 50, 150 |
| T4 then T3 | 100, 100 | 50, 150 |
| Actual schedule | 100, 150 | 50, 150 |
>
> The final state matches both orders, but the reads match neither. **Checking only the stored data would miss this error.**

#### Case B: Serializable, but out of step with the clock

| Real time | What happens |
| --- | --- |
| 12:00 | T5 reads A = 100, writes 200, and commits |
| 12:05 | T6 **begins**, and the system answers from an out-of-date copy: A = 100 |
| 12:05 | T6 commits |

> [!question] Is this serializable?  
> T5 had finished five minutes before T6 began.

> [!check]- Answer & Why  
> **Yes.** The order "T6 then T5" gives the same read (100) and the same final state (200).
>
> Plain serializability does not require the serial order to respect real time. The stronger guarantee that also requires it is called **strict serializability**: if one transaction commits before another begins, it must come first in the serial order. This schedule fails that stronger test.

The practical consequence: "I waited for the commit before sending my next request" does not, under plain serializability alone, ensure the next request sees that commit.

#### The cases side by side

| Schedule | Steps mixed? | Serializable? | Deciding fact |
| --- | --- | --- | --- |
| Serial order | No | Yes | It is its own match |
| H1 | Yes | Yes | Matches T1 then T2 |
| H2 | Yes | No | A and B imply opposite orders |
| Case A | Yes | No | Audit reads match no order |
| Case B | No | Yes, not strictly | Match reverses real-time order |

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Without looking back, define *schedule*, *serial execution*, and *serializable*. Then say what it takes to prove a "yes" and what it takes to prove a "no".

> [!check]- Answer & Why
>
> - **Schedule:** the ordered list of steps the transactions performed, with each transaction's own order preserved.
> - **Serial execution:** each transaction finishes before the next begins.
> - **Serializable:** reads and final state match at least one serial order of the same transactions from the same start.
> - **Yes** needs one matching order. **No** needs every one of the $n!$ orders to fail, because the definition is a there-exists statement.

> [!question] 2. Discrimination  
> In X and Z, T1 adds 100 and T2 adds 10% interest. Classify each as serial, serializable but not serial, or not serializable.
>
> - **X:** `r2(A) w2(A) c2 r1(A) w1(A) c1`, with `A = 100`
> - **Y:** `r7(A) r8(B) w7(A) w8(B) c7 c8`, where T7 changes only A and T8 changes only B
> - **Z:** `r1(A) r2(A) w2(A) w1(A) c2 c1`, with `A = 100`
>
> Then repeat Z with `A = 0`. What does the change teach you?

> [!check]- Answer & Why
>
> - **X is serial.** All of T2 finishes before T1 starts. It is therefore also serializable.
> - **Y is serializable but not serial.** The steps are mixed, but neither transaction reads or changes the other's item, so both serial orders give the same reads and final state.
> - **Z with 100 is not serializable.** Both read 100, T2 writes 110, then T1 writes 200. The serial results are 220 and 210.
> - **Z with 0 passes.** Both read 0, T2 writes 0, then T1 writes 100. "T2 then T1" also reads 0 both times and ends at 100.
>
> Interest on zero changes nothing, which hides the problem. **A pass for one starting state does not show the interleaving is safe for all of them.**

> [!question] 3. Novel transfer  
> `X = 2`, `Y = 0`. T1 adds 3 to X. T2 multiplies X by 4. T3 copies X into Y.
>
> `r1(X) w1(X) c1 r3(X) r2(X) w2(X) c2 w3(Y) c3`
>
> Is it serializable? If so, give the serial order. Use the values read to rule out orders instead of simulating all six.

> [!check]- Answer & Why  
> **Yes: T1, then T3, then T2.**
>
> - The values are: T1 reads 2 and writes 5, T3 reads 5, T2 reads 5 and writes 20, T3 writes Y = 5. The final state is X = 20, Y = 5.
> - T2 and T3 both read 5, which exists only after T1. So T1 comes before both.
> - T3 read 5 rather than 20, so T3 comes before T2.
> - Running T1, T3, T2 reproduces every read and the final state.
>
> The commit order was T1, T2, T3. The matching serial order differs from it, and that is allowed by the definition.

> [!question] 4. Spiral link: Two Workers, One Balance  
> The balance is 100. Worker 1 withdraws 30 and Worker 2 withdraws 50, each as a transaction: `r1(A) r2(A) w1(A) w2(A) c1 c2`.
>
> (a) Use this unit's test to explain what went wrong.  
> (b) Both transactions committed fully. Why did all-or-nothing not help?  
> (c) If mutual exclusion surrounded each whole transaction, what kind of execution would result, and what is the cost?

> [!check]- Answer & Why  
> **(a)** Both read 100. Worker 1 writes 70, then Worker 2 writes 50. Either serial order ends at 20, and in either one the second worker would not read 100. The schedule is **not serializable**.
>
> **(b)** All-or-nothing governs whether **one** transaction's changes all take effect. It says nothing about which values another transaction may read in between.
>
> **(c)** The result is a **serial execution**, which is always serializable. The cost is that nothing overlaps: one worker waits even while the other is only waiting on the disk. Serializability is the more permissive goal, allowing overlap whenever the outcome still matches a serial order.

---

### Retention Anchors

**Primitives**

- **Schedule (history):** the mixed, ordered list of steps that actually ran.
- **Serial execution:** one whole transaction after another.
- **Serializable:** same reads **and** same final state as *some* serial order.

**Causal edges**

- Each transaction is correct alone → every serial order is correct → a schedule that matches one is correct too.
- Overlap → less idle waiting, but also the risk of an outcome that no serial order could produce.
- A matching final state with mismatched reads → **not** serializable.

**Refuted misconceptions**

- ~~Serializable means physically one at a time.~~ It constrains the outcome, not the timing of steps.
- ~~The start order is the only correct order.~~ Any serial order may be the match.

**Boundaries**

- A numeric check speaks only for the starting values you tested.
- Respecting real-time order is the extra promise of **strict** serializability.

**Next:** listing all $n!$ orders gets expensive quickly. The next unit gives a way to decide many schedules by looking at which steps must stay in which order.
