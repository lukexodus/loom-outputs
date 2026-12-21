## Checkpoints

### Advance Organizer

**Where you are:** Chapter 6, Durability. The **write-ahead rule** (ch06.it03) says that the log record describing a change must be safely on disk before the changed data page is written there.

**The problem:** the log keeps growing. After a crash, a server with no other information would have to consider the log from its very first record.

**The solution:** a **checkpoint** is a periodic note written into the log that limits how far back recovery must look. This unit teaches you to work out that limit.

Terms you will need:

| Term | Plain meaning |
| --- | --- |
| **LSN** (log sequence number) | A record's position in the log. A bigger number means later. |
| **Durable** | Survives a crash. Memory contents do not. |
| **Dirty page** | A page changed in the buffer pool (ch04.it04) whose new version has not yet been durably written to the data file. |
| **Open transaction** | One that has begun but has not finished. |

The examples use LSNs 10, 20, 30 for readability, and none of them contains an aborted transaction.

---

> [!question] Entry Prediction
>
> 
>
```text
LSN 10  T1 BEGIN
LSN 20  T1 changes page P7
LSN 30  T1 COMMIT
LSN 40  CHECKPOINT   (P7 is still changed only in memory)
        -- crash --
```
>
> Can records 10 to 30 be thrown away because a checkpoint came after them? Decide, and give a reason.

> [!check]- Answer & Why  
> **No.** T1 committed, so its change must survive. P7 in the data file is still the old version, and the memory copy vanished in the crash. Record 20 is what lets recovery rebuild the change. Writing the word "checkpoint" into a log does not move any page to disk.

---

### Intuition to Formalism

#### The obvious design, and its cost

The simplest checkpoint is: pause all changes, write every dirty page to disk, record a checkpoint, then resume.

Suppose 20,000 pages of 8 KiB are dirty:

$$
20{,}000 \times 8\text{ KiB} = 160{,}000\text{ KiB} = 156.25\text{ MiB}
$$

At an assumed 100 MiB/s, changes stall for about 1.6 seconds, at every checkpoint. We would prefer to **write down what is unfinished** instead of finishing it all first.

#### Three new ideas

A **fuzzy checkpoint** records the state of unfinished work while transactions keep running. It does not require dirty pages to be flushed first. It saves two lists:

- The **dirty page table (DPT)** has one row per dirty page: the page, and the LSN of the **oldest change not yet on disk** for that page.
- The **active transaction table (ATT)** has one row per open transaction. Here each row holds the transaction and its **first LSN**.

(ARIES, a well-known recovery design, stores each transaction's *latest* LSN and follows back-links to older records. We store the first LSN so you can read the answer directly.)

Because work continues during the checkpoint, it has two log records:

- `CKPT-BEGIN` marks the moment it started.
- `CKPT-END` carries the two tables.

#### Worked example

Different transactions may change different rows on the same page. Lines starting with `--` are disk events, not log records.

```text
LSN 10   T0 BEGIN
LSN 20   T0 changes P4
LSN 30   T0 COMMIT
         -- P4 written to disk
LSN 40   T1 BEGIN
LSN 50   T2 BEGIN
LSN 60   T2 changes P2
LSN 70   T1 changes P1
LSN 80   T2 COMMIT
         -- P1 written to disk
LSN 90   T3 BEGIN
LSN 100  T3 changes P3
LSN 110  T3 changes P1
LSN 120  CKPT-BEGIN
LSN 130  T1 changes P3
LSN 140  CKPT-END  (DPT and ATT)
LSN 150  T1 COMMIT
         -- crash
```

**Step 1: Build the DPT as of LSN 120.** Ask of each page: what is the oldest change the disk might lack?

| Page | Dirty since | Why |
| --- | --- | --- |
| P1 | 110 | The disk write after LSN 80 covered change 70. The page became dirty again at 110. |
| P2 | 60 | Never written, even though T2 committed. |
| P3 | 100 | Never written. The later change at 130 does not replace the *oldest* one. |

P4 is absent because it is clean.

**Step 2: Build the ATT.**

| Transaction | First LSN |
| --- | --- |
| T1 | 40 |
| T3 | 90 |

T0 and T2 are absent because they had committed.

**Step 3: Which records must be kept when the checkpoint completes?** At that moment (LSN 140), T1 and T3 are both open.

- Recovery reads everything from `CKPT-BEGIN` onward, at **120**, because the tables say nothing reliable about later activity.
- Committed or uncommitted changes may be missing from disk as far back as **60**, from the DPT.
- An open transaction may need to be undone as far back as **40**, from the ATT.

The smallest is 40. Records 10 to 30 are no longer needed for crash recovery. Records from 40 onward are kept.

**Step 4: After the crash, how far back must recovery look?** The log now shows that T1 committed at 150, so T1 needs no undo. Only T3 is unfinished, and it starts at 90.

The three numbers are 120, 60 and 90. Recovery must look back to **60**, a record of a transaction that committed *before* the checkpoint.

**Figure: what the checkpoint at LSN 120 points back to**

```mermaid
flowchart LR
    Z["10 to 30<br/>T0 done and on disk"] --> A["40<br/>T1 begins"]
    A --> B["60<br/>T2 changes P2"]
    B --> U["90<br/>T3 begins"]
    U --> C["120<br/>CKPT-BEGIN"]
    C --> E["150<br/>T1 commits"]
    E --> X["Crash"]
    C -. "ATT: oldest open transaction" .-> A
    C -. "DPT: oldest unwritten change" .-> B
```

#### The general rule

Let:

- $C$ = LSN of `CKPT-BEGIN` in the last **complete** checkpoint
- $D$ = smallest LSN in its DPT
- $A$ = smallest first LSN in its ATT
- $U$ = smallest first LSN among transactions still unfinished **at the crash**

$$
\text{keep from (when the checkpoint completes)} = \min(C, D, A)
$$

$$
\text{look back to (after a crash)} = \min(C, D, U)
$$

If a table or group is empty, leave its term out.

#### Faded example

> [!question] Complete the missing steps
>
> 
>
```text
LSN 100  T5 BEGIN
LSN 110  T5 changes P8
LSN 120  T6 BEGIN
LSN 130  T6 changes P9
LSN 140  T6 COMMIT
         -- P8 written to disk
LSN 150  T7 BEGIN
LSN 160  T7 changes P8
LSN 170  CKPT-BEGIN
LSN 180  CKPT-END
LSN 190  T7 COMMIT
         -- crash
```
>
> Given: the DPT row for P9 is 130, and $C = 170$.
>
> 1. What is the DPT row for P8?
> 2. What is in the ATT?
> 3. How far back must recovery look?

> [!check]- Answer & Why
>
> 1. **P8: 160.** Change 110 reached disk, so the oldest change the disk lacks is 160.
> 2. **T5: 100, and T7: 150.** T6 had committed.
> 3. $D = 130$. T7 committed, so only T5 is unfinished and $U = 100$. The answer is $\min(170, 130, 100) = $ **100**.
>
> P8 was written while T5 was still open, so the data file may hold an uncommitted change. Recovery needs record 110 to remove it, even though the DPT no longer points that far back for P8.

---

### First-Principles Mechanism & Misconceptions

#### Why three numbers?

Each one protects against a different gap in knowledge:

| Number | Gap it covers | Promise at risk |
| --- | --- | --- |
| $C$ | What happened after the tables started being collected? | Both |
| $D$ | Which older changes might be missing from disk? | Durability |
| $A$ or $U$ | Which older changes might need to be taken back? | Atomicity |

A page may leave the DPT only after its write is **durable**. A write sitting in the operating system's page cache is not enough until `fsync` succeeds.

If the crash happens before `CKPT-END`, that checkpoint is incomplete. Recovery uses the previous complete one, which it finds through a pointer kept at a fixed place on disk. The pointer is updated only after a checkpoint completes.

#### Misconception 1: "A checkpoint makes all earlier log records disposable"

> [!question] Predict  
> In the worked example, suppose someone deletes every record below LSN 120 right after `CKPT-END`. The server then crashes *before* T1 commits. What goes wrong?

> [!check]- Answer & Why  
> **Refute:** two promises can break.
>
> - Record 60 is gone. T2 committed, but P2 on disk may still be old, so committed data is lost.
> - Record 70 is gone. P1 on disk holds T1's change, but T1 never committed, so recovery lacks the information to remove it.
>
> **Repair:** the checkpoint record is a *guide to* older records. The safe cutoff is $\min(C, D, A)$, which here is 40.

#### Misconception 2: "A checkpoint halts all transactions until every page is flushed"

> [!question] Predict  
> Which line in the worked log disproves this for a fuzzy checkpoint?

> [!check]- Answer & Why  
> **Refute:** `LSN 130 T1 changes P3` falls between `CKPT-BEGIN` and `CKPT-END`. P2 and P3 are also still listed as dirty.
>
> **Repair:** a fuzzy checkpoint copies two lists. It may pause access to those internal lists very briefly, but it does not wait for transactions or page writes.
>
> At an assumed 16 bytes per DPT row, 20,000 rows take 320,000 bytes (312.5 KiB). Flushing the pages themselves would write 512 times as much.

#### Boundaries of the model

- **A fuzzy checkpoint does not by itself move $D$ forward.** A dirty page that is never written keeps holding $D$ back. The buffer pool therefore also needs to write dirty pages in the background.
- **A long-open transaction holds $A$ back** in an engine that uses the log to undo, so log space cannot be freed.
- **PostgreSQL works differently.** It does not save a DPT in its checkpoint record. It notes the log position where the checkpoint starts, gradually writes the pages that were dirty then while work continues, and writes the checkpoint record at the end. Crash recovery reads from that starting position, so again it needs records *older than the checkpoint record*. PostgreSQL also handles unfinished transactions differently, so do not apply the $A$ term to its log retention.
- **Real servers may keep more log** for purposes other than crash recovery, such as archiving or feeding copies on other servers.

---

### Contrasting Cases

All four have a complete checkpoint with $C = 500$. "Keep" is judged when the checkpoint completes. "Look back" is judged after a later crash.

| Case | DPT | ATT | Later event | Keep from | Look back to |
| --- | --- | --- | --- | --- | --- |
| Quiet server | empty | empty | none | 500 | 500 |
| Old unwritten page | P2: 210 | empty | none | 210 | 210 |
| Long transaction, never commits | empty | T9: 90 | none | 90 | 90 |
| Long transaction, commits | empty | T9: 90 | T9 commits at 520 | 90 | 500 |

The last two rows have identical checkpoints. Their recovery needs differ because of what the log says **after** the checkpoint.

**Non-example: a stop-and-flush checkpoint.** It pauses changes and writes every dirty page, so it is not fuzzy. It removes the $D$ concern at that moment. If T9 is still open with first LSN 90, its records are still required.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, give two different reasons why recovery may need a record older than the checkpoint.

> [!check]- Answer & Why
>
> 1. A change logged earlier may not be on disk yet. The DPT exposes this.
> 2. A transaction that began earlier may be unfinished, so its changes may need undoing. The ATT exposes this.
>
> The first concerns where page contents are. The second concerns whether a transaction committed. Solving one does not solve the other.

> [!question] 2. Discrimination  
> A colleague says, "After a checkpoint completes, delete everything before its `CKPT-BEGIN`." Under what condition is this safe for crash recovery in our model?

> [!check]- Answer & Why  
> Only when $\min(C, D, A) = C$: every DPT entry and every ATT first LSN is at or after $C$, or the tables are empty. Otherwise something older is still required. The rule is not safe as a general policy.

> [!question] 3. Novel transfer
>
> 
>
```text
LSN 200  T1 BEGIN
LSN 210  T1 changes P1
LSN 220  T1 COMMIT
LSN 230  T2 BEGIN
LSN 240  T2 changes P2
LSN 250  CKPT-BEGIN
LSN 260  CKPT-END   DPT {P1: 210, P2: 240}   ATT {T2: 230}
LSN 270  T3 BEGIN
LSN 280  T3 changes P3
LSN 290  T2 COMMIT
         -- P1 written to disk
LSN 300  T4 BEGIN
LSN 310  T4 changes P1
LSN 320  CKPT-BEGIN
LSN 330  T3 changes P2
         -- crash
```
>
> How far back must recovery look? Show $C$, $D$ and $U$.

> [!check]- Answer & Why
>
> - The checkpoint begun at 320 has no `CKPT-END`, so use the one begun at 250: $C = 250$.
> - $D = 210$.
> - T1 and T2 committed. T3 (270) and T4 (300) are unfinished, so $U = 270$.
>
> The answer is $\min(250, 210, 270) = $ **210**.
>
> Change 210 did reach disk later, but the checkpoint's copy of the DPT cannot show that. Looking slightly too far back costs time, while stopping too soon can lose data.

> [!question] 4. Diagnosis  
> In an engine that follows this unit's model, checkpoints complete regularly but the oldest required LSN stays at 90. Which two things would you inspect?

> [!check]- Answer & Why
>
> - **The ATT:** is there an open transaction whose first LSN is 90?
> - **The DPT:** is there a page that has been dirty since LSN 90?
>
> Either one alone pins the boundary. Running more checkpoints neither finishes the transaction nor necessarily writes the page.

> [!question] 5. Spiral link: the buffer pool  
> After a checkpoint, the clock-sweep picks a dirty page P to evict. What must happen before the page is written, and what changes in the dirty page tables?

> [!check]- Answer & Why  
> First, the log must be durable up to the latest change on P (the write-ahead rule). Then P can be written. Once that write is durable, P leaves the **live** DPT in memory.
>
> The copy already stored in the checkpoint record is not edited, because the log only grows by appending. Recovery may therefore look further back than strictly necessary, which is safe.

---

### Retention Anchors

**Primitives**

- **Fuzzy checkpoint:** records unfinished state while work continues.
- **DPT:** which pages may be behind on disk, and since which LSN.
- **ATT:** which transactions are open, and here, since which LSN.

**Causal edges**

- Page not yet written → $D$ stays old → older records are needed.
- Transaction still open → $A$ stays old → older records are kept.
- Page durably written or transaction finished → a later checkpoint can have a newer boundary.
- Checkpoint incomplete → use the previous complete one.

**Refuted**

- ✗ "Everything before a checkpoint is disposable." Take the minimum first.
- ✗ "A checkpoint stops the world and flushes everything." A fuzzy one does neither.

**Next:** how recovery brings these two tables up to date by reading the log after a crash.
