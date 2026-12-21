## ARIES Analysis

### Advance Organizer

**Goal.** After a crash, take the end of the log and rebuild two tables: which transactions were unfinished, and which pages might be out of date on disk.

**Prerequisite refresher.** A fuzzy checkpoint saves copies of the active transaction table and dirty page table into the log while normal work continues.

**When this applies.** The database has restarted after a crash. ARIES, a well-known recovery design, begins with this step before it repairs anything.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| **Durable log** | The part of the log that reached stable storage before the crash. Records still in memory are gone. |
| **Log tail** | The stretch of durable log from the last completed checkpoint onward. |
| **Master record** | A small fixed spot on disk that stores where the last completed checkpoint begins. |
| **END record** | A log record saying that all work for a transaction, commit or rollback, is finished. |
| **Analysis pass** (new) | One forward read of the log tail that rebuilds both tables. It changes no data page. |
| **Winner** (new) | A transaction whose COMMIT record is in the durable log. |
| **Loser** (new) | A transaction with no durable COMMIT and no END. Its changes must be reversed. |
| **recLSN**, recovery LSN (new) | For a dirty page, the LSN of the *earliest* change that might be missing from its disk copy. |

> [!question] Entry Prediction  
> The database crashes. The durable log shows that T8 changed page P1 and committed. P1 was never written to disk. T9 changed page P2, and P2 *was* written to disk. No COMMIT for T9 is in the durable log.
>
> 1. Which transaction counts as committed?
> 2. Must recovery read the log from the first record ever written?

> [!check]- Answer & Why
>
> 1. **Only T8.** Commit is decided by the durable COMMIT record. Under **no-force**, a committed page may still be missing from disk. Under **steal**, an uncommitted page may already be on disk. So the location of a page says nothing about commit.
> 2. **No.** A checkpoint saved a summary of what was unfinished and what was dirty. Analysis starts from that summary. Some *older* records may still be needed later, and the summary says how far back to go.

### Conceptual Why + Worked Example

#### Why analysis is needed

The two tables lived in memory, so the crash erased them. Your earlier study of steal and no-force showed two obligations:

- **No-force** means a winner's change may be missing from disk. This creates a redo obligation.
- **Steal** means a loser's change may be on disk. This creates an undo obligation.

Analysis finds *where* those obligations might lie. The checkpoint gives an old picture, and the log tail brings it up to date.

#### The procedure, with reasons

| Step | Action | Why |
| --- | --- | --- |
| 1 | Use the master record to find the last completed checkpoint. | Its saved tables summarize earlier history. |
| 2 | Load both tables from its END_CHECKPOINT record. | This is the starting picture. |
| 3 | Read forward from its BEGIN_CHECKPOINT record to the end of the durable log. | Changes made *while* the checkpoint ran may be absent from the saved tables. |
| 4 | For any transaction record except END: add the transaction if absent, and set its **last LSN**. | Last LSN is its newest known record. |
| 5 | COMMIT sets status to *committed*. ABORT sets it to *rolling back*. END removes the transaction. | ABORT only announces a rollback. END says it finished. |
| 6 | For an UPDATE: add its page to the dirty page table **only if absent**, with recLSN = this LSN. | The earliest possibly missing change must not be overwritten by a later one. |
| 7 | At the end, name the losers and take the smallest recLSN. | These are the results handed to the rest of recovery. |

The smallest recLSN is called the **redo start point**:

$$
\text{redo start point} = \min(\text{recLSN in the rebuilt dirty page table})
$$

```mermaid
flowchart TD
    S["Master record: find last completed checkpoint"] --> L["Load both saved tables"]
    L --> N["Read next durable record, starting at BEGIN_CHECKPOINT"]
    N --> Q{"Record type?"}
    Q -->|UPDATE| U["Set transaction's last LSN<br/>Add page only if absent"]
    Q -->|COMMIT or ABORT| C["Set status and last LSN"]
    Q -->|END| E["Remove transaction"]
    Q -->|Checkpoint record| K["No change"]
    U --> M{"More durable records?"}
    C --> M
    E --> M
    K --> M
    M -->|Yes| N
    M -->|No| R["Name losers and smallest recLSN"]
```

#### Worked example

The master record points to LSN 40.

| LSN | Record |
| --- | --- |
| 10 | T1 UPDATE P1 |
| 20 | T2 UPDATE P2 |
| 30 | T3 UPDATE P3 |
| 40 | BEGIN_CHECKPOINT |
| 50 | T1 UPDATE P4 |
| 60 | END_CHECKPOINT (saved tables below) |
| 70 | T1 COMMIT |
| 80 | T2 UPDATE P1 |
| 90 | T4 UPDATE P5 |
| 100 | T1 END |
| 110 | T4 COMMIT |
| 120 | T2 UPDATE P3 |
| *130* | *T2 COMMIT, still in memory at the crash* |

The saved tables in record 60 are:

- **Transactions** (status, last LSN): T1 (in progress, 10), T2 (in progress, 20), T3 (in progress, 30).
- **Dirty pages** (recLSN): P1 = 10, P2 = 20.

P3 is not listed because it was written to disk before the checkpoint, *even though T3 had not committed*.

**The trace**

| LSN | Transaction table | Dirty page table | Reason |
| --- | --- | --- | --- |
| load | T1, T2, T3 as saved | P1=10, P2=20 | Starting picture |
| 40 | no change | no change | Marker only |
| 50 | T1 last=50 | add P4=50 | P4 was not listed |
| 60 | no change | no change | Already loaded |
| 70 | T1 committed, last=70 | no change | Durable COMMIT |
| 80 | T2 last=80 | P1 **stays 10** | An older change may still be missing |
| 90 | add T4, in progress, last=90 | add P5=90 | First sight of T4 |
| 100 | remove T1 | no change | T1 is finished; its pages may still be dirty |
| 110 | T4 committed, last=110 | no change | Durable COMMIT |
| 120 | T2 last=120 | add P3=120 | P3 became dirty again |

Record 130 is never read, because it does not exist after the crash.

**Result**

| Transaction table | Dirty page table |
| --- | --- |
| T2: in progress, 120 → **loser** | P1 = 10 |
| T3: in progress, 30 → **loser** | P2 = 20 |
| T4: committed, 110 → **winner** | P3 = 120 |
|  | P4 = 50 |
|  | P5 = 90 |

- **Winners seen:** T1 and T4. T4 only still needs its END record.
- **Losers:** T2 and T3.
- **Redo start point:** LSN 10.

```mermaid
flowchart LR
    A["LSN 10<br/>redo start point"] --> B["LSN 40<br/>analysis starts"]
    B --> C["LSN 120<br/>last durable record"]
    C -.-> D["LSN 130<br/>T2 COMMIT lost"]
```

Notice three things. The redo start point is *earlier* than the checkpoint. T3 is a loser although it wrote nothing after the checkpoint. P3 reached disk with T3's change, and that did not commit T3.

### Faded Example

The master record points to LSN 200.

| LSN | Record |
| --- | --- |
| 200 | BEGIN_CHECKPOINT |
| 210 | END_CHECKPOINT: transactions T5 (in progress, 180), T6 (in progress, 150); dirty pages P7 = 140, P8 = 180 |
| 220 | T5 UPDATE P9 |
| 230 | T7 UPDATE P7 |
| 240 | T5 COMMIT |
| 250 | T7 UPDATE P10 |
| 260 | T5 END |
| 270 | T7 ABORT |
| *280* | *T6 COMMIT, still in memory at the crash* |

> [!question] Fill the blanks
>
| LSN | Transaction table | Dirty page table |
| --- | --- | --- |
| 220 | T5 last=220 | add P9=220 |
| 230 | add T7, in progress, last=230 | P7 stays 140 |
| 240 | ______ | ______ |
| 250 | ______ | ______ |
| 260 | ______ | ______ |
| 270 | ______ | ______ |
>
> Then name the winners, the losers, and the redo start point.

> [!check]- Answer & Why
>
| LSN | Transaction table | Dirty page table | Why |
| --- | --- | --- | --- |
| 240 | T5 committed, last=240 | no change | The COMMIT is durable. |
| 250 | T7 last=250 | add P10=250 | P10 was not listed. |
| 260 | remove T5 | no change | END finishes the transaction, not the writing of its pages. |
| 270 | T7 rolling back, last=270 | no change | There is no END, so rollback is unfinished. |
>
> **Winner:** T5. **Losers:** T6 and T7. T6's COMMIT was lost, and T7 never finished rolling back.
>
> **Dirty pages:** P7=140, P8=180, P9=220, P10=250.
>
> **Redo start point:** 140, which comes before the checkpoint.

### Boundary Conditions & Failure Modes

| Situation | What holds | Why |
| --- | --- | --- |
| COMMIT appended but not flushed | The transaction is a loser. | Memory does not survive the crash. |
| Asynchronous commit | A client may have been told "committed" about a transaction that is now a loser. | Success was reported before the flush. |
| Last record only half written | Ignore it. A checksum (a number computed from the record's bytes) exposes the damage. | A partial COMMIT is not a commit. |
| Crash during a checkpoint | Use the previous completed checkpoint. | The master record is updated only after a checkpoint completes. |
| Page written to disk after the checkpoint | It may stay in the rebuilt dirty page table. | The table means "might be stale", so an extra entry is safe. |
| A page stays dirty for a long time | The redo start point can lie far before the checkpoint. | Its old recLSN is carried forward in each checkpoint. |
| Rebuilt dirty page table is empty | No redo start point exists. Losers may still exist. | The two tables answer different questions. |
| Crash again during analysis | Run analysis again. | The tables were only in memory, and no data page changed. |

The procedure assumes that the durable log and the checkpoint are readable. It describes ARIES, so do not assume that every database runs this pass in the same form.

**Two misconceptions to drop**

- **"Recovery starts at the first log record ever written."** Analysis starts at the last completed checkpoint. The redo start point may be earlier than that, but it is set by the smallest recLSN, not by the age of the database.
- **"Its pages are on disk, so it committed."** Only a durable COMMIT record establishes commit. The write-ahead rule puts the log record and its before image on disk first, so an uncommitted page change can be reversed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: rebuild both tables  
> The master record points to LSN 500.
>
| LSN | Record |
| --- | --- |
| 500 | BEGIN_CHECKPOINT |
| 510 | T11 UPDATE P21 |
| 520 | END_CHECKPOINT: transactions T10 (committed, 480), T11 (in progress, 470), T12 (in progress, 430); dirty pages P20 = 430, P21 = 470 |
| 530 | T10 END |
| 540 | T13 UPDATE P22 |
| 550 | T11 COMMIT |
| 560 | T14 UPDATE P20 |
| 570 | T13 COMMIT |
| 580 | T13 END |
| 590 | T12 UPDATE P23 |
| *600* | *T14 COMMIT, still in memory at the crash* |
>
> Give both final tables, all winners visible to analysis, the losers, and the redo start point.

> [!check]- Answer & Why
>
| Final transaction table | Final dirty page table |
| --- | --- |
| T11: committed, 550 | P20 = 430 |
| T12: in progress, 590 | P21 = 470 |
| T14: in progress, 560 | P22 = 540 |
|  | P23 = 590 |
>
> - **Winners:** T10, T11, T13. T10 and T13 left the table at their END records.
> - **Losers:** T12 and T14. T14's COMMIT never became durable.
> - **Redo start point:** 430.
>
> P20 keeps 430 despite the update at 560, and P21 keeps 470 despite the update at 510. In both cases an earlier change may still be missing from disk.

> [!question] Transfer: an unfinished checkpoint and an angry user  
> The master record points to LSN 100. This is the whole durable log from there:
>
| LSN | Record |
| --- | --- |
| 100 | BEGIN_CHECKPOINT |
| 110 | END_CHECKPOINT: no active transactions; dirty page P1 = 60 |
| 300 | BEGIN_CHECKPOINT |
| 310 | T20 UPDATE P2 |
>
> The database uses asynchronous commit. A user was told that T20 committed, but its COMMIT record (LSN 320) was still in memory. An administrator finds T20's change on the disk copy of P2 and says, "It's on disk, so it committed."
>
> Where does analysis start? What are the two tables? Is the administrator right?

> [!check]- Answer & Why
>
> - **Start at LSN 100.** The checkpoint at 300 has no END_CHECKPOINT, so it never completed.
> - **Transaction table:** T20 (in progress, 310).
> - **Dirty page table:** P1 = 60, P2 = 310. P2 is listed because analysis reads only the log here and treats it as possibly stale.
> - **Redo start point:** 60.
> - **The administrator is wrong.** T20 is a loser. P2 could legally reach disk once record 310 was durable, with or without a COMMIT. The user was told of success because asynchronous commit does not wait for the flush, and that is the risk it accepts.
>
> P1 also shows that an empty transaction table in a checkpoint does not mean that every page was clean.

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| A change to a page not yet listed | Add it with this LSN as recLSN. |
| A change to a listed page | Leave its recLSN alone. |
| COMMIT | Mark a winner. |
| ABORT without END | Keep it as a loser. |
| END | Remove the transaction, but **not** its pages. |

**Invariants**

- Only the durable log counts.
- The transaction table answers "*who* is unfinished?"
- The dirty page table answers "*which pages* might be stale?"
- recLSN is the earliest possibly missing change, not the latest change.

**Error traps**

- Starting the redo start point at the checkpoint instead of the smallest recLSN.
- Forgetting a loser that wrote nothing after the checkpoint.
- Removing a page because its transaction committed.
- Treating a page on disk as proof of commit.
