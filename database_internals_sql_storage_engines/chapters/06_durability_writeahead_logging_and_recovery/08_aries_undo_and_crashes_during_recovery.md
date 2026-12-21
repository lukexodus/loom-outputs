## ARIES Undo and Crashes During Recovery

### Advance Organizer

**Goal.** Roll back unfinished transactions after a crash, log each reversal, and show that a second crash in the middle causes no reversal to be missed or wrongly repeated.

**Refresher (ARIES Redo).** Redo *repeats history*: it reapplies every logged change missing from a page, including changes by transactions that never committed.

**When this applies.** It applies after analysis and redo, whenever there is at least one **loser** (a transaction with no durable commit record that is not yet fully rolled back).

This connects to **Steal, No-Force**:

| Policy | What can be on disk after a crash | Obligation |
| --- | --- | --- |
| No-force | A committed change is missing | Redo |
| **Steal** | An uncommitted change is present | **Undo** (this unit) |

**Terms you need first**

| Term | Plain meaning |
| --- | --- |
| **prevLSN** | In each log record, a pointer to the *same transaction's* previous record |
| **lastLSN** | The LSN of a transaction's newest log record, kept in the active transaction table |
| **Backward undo** | Reversing losers' changes from newest to oldest |
| **CLR** (compensation log record) | A log record that says "I reversed an earlier change, and this is how" |
| **undoNextLSN** (undo-next pointer) | In a CLR, the next record of this transaction that still needs examining |
| **END record** | A log record saying this transaction needs no more work |

`A := 100` means "set A to 100".

> [!question] Entry Prediction  
> Unfinished transaction T1 made three changes. Recovery reversed two of them and logged both reversals. Then the power failed again. T1 still has no commit record.
>
> What goes wrong with each of these rules?
>
> 1. "Reversals are changes by an unfinished transaction, so undo them too."
> 2. "Ignore the reversals and reverse all three original changes again." Suppose one change was "add 30 to C", starting from 300, and it was already reversed by "subtract 30".

> [!check]- Answer & Why
>
> 1. Undoing a reversal puts the loser's change **back**, so it must then be reversed yet again. Each crash can leave a longer pile of records to process. Repeated crashes make recovery keep growing.
> 2. Redo repeats history, so it restores the logged "subtract 30" and C is 300. Subtracting 30 again gives **270**, which is wrong.
>
> Recovery therefore needs to record *which work is already reversed*. The undo-next pointer does this.

### Conceptual Why + Worked Example

#### Three reasons the procedure works

1. **Redo comes first.** After redo, every logged change is on its page (in memory or on disk). Undo can reverse a loser's change without asking whether it is there.
2. **Undo goes newest first.** Suppose A went 100 → 70 → 50. Reversing newest first gives 70, then 100. Reversing oldest first gives 100, then 70, which is wrong.
3. **Each reversal is logged.** A CLR is redone like any other change, but it is **never undone**. It stores the restored value and needs no before image for a later rollback.

#### The procedure

```text
ToUndo = lastLSN of every loser
while ToUndo is not empty:
    r = remove the LARGEST LSN in ToUndo
    if r is an update:
        append a CLR (restored value, undoNext = r.prevLSN)
        apply it to the page; set pageLSN = the CLR's LSN
        next = r.prevLSN
    else if r is a CLR:
        next = r.undoNext          # do NOT undo the CLR
    else:                          # e.g. an "abort requested" record
        next = r.prevLSN
    if next is none: append END for that transaction
    else: add next to ToUndo
```

Choosing the largest LSN gives one backward sweep through the log, even with several losers.

#### Worked example: the first crash

Page P1 holds items A and B. Page P2 holds item C. Initially A = 100, B = 200, C = 300.

| LSN | Txn | Record | prevLSN |
| --- | --- | --- | --- |
| 10 | T1 | P1: A 100 → 70 | none |
| 20 | T2 | P1: B 200 → 250 | none |
| 30 | T1 | P2: C 300 → 330 | 10 |
| 40 | T2 | commit | 20 |
| 50 | T1 | P1: A 70 → 50 | 30 |

**Crash 1.** The log is durable through 50. On disk, P1 has A = 70, B = 250, pageLSN 20. P2 has C = 300, pageLSN 0.

**Analysis result.** T2 is a winner. T1 is a loser with lastLSN 50. The dirty page table has P1 (recLSN 10) and P2 (recLSN 30).

**Redo** starts at 10. It skips 10 and 20 because P1's pageLSN is already 20. It applies 30 and 50. The pages now show A = 50, B = 250, C = 330.

**Undo:**

| Examine | Action | Why | State afterwards |
| --- | --- | --- | --- |
| 50 | Write **CLR 60**: A := 70, undoNext 30 | 50 is T1's newest change | A = 70, P1 pageLSN 60 |
| 30 | Write **CLR 70**: C := 300, undoNext 10 | 50's reversal is logged, so move back | C = 300, P2 pageLSN 70 |
| 10 | Write **CLR 80**: A := 100, undoNext none | T1's oldest change | A = 100, P1 pageLSN 80 |
| none | Write **END 90** for T1 | Nothing left | A = 100, B = 250, C = 300 |

> [!warning] Misconception: "Undo restores the whole page to how it looked before the transaction"  
> Before T1 began, P1 had A = 100 and **B = 200**. Restoring that page image would erase committed T2's B = 250. Undo reverses **only the loser's individual changes**. Full-page images serve a different purpose: repairing torn pages.

#### The pointer picture

```mermaid
flowchart RL
    U50["50: A 70 to 50"] -->|prevLSN| U30["30: C 300 to 330"]
    U30 -->|prevLSN| U10["10: A 100 to 70"]
    C60["CLR 60: reverses 50"] -.->|undoNext| U30
    C70["CLR 70: reverses 30"] -.->|undoNext| U10
    C80["CLR 80: reverses 10"] -.->|undoNext| N["none"]
```

Each CLR also has an ordinary prevLSN (60 → 50, 70 → 60, 80 → 70). The diagram shows only its undo-next pointer, which jumps **past** the change just reversed.

#### Now crash midway

Replay the undo above, but the power fails **after CLR 70 is durable and before CLR 80 is written**.

On disk, P1 was written after CLR 60 (A = 70, B = 250, pageLSN 60). P2 was never written (C = 300, pageLSN 0).

**Restart 2, analysis:** T1 is still a loser, now with lastLSN **70**.

**Restart 2, redo:**

| LSN | Page LSN test | Result |
| --- | --- | --- |
| 10, 20 | P1's 60 is not smaller | Skip |
| 30 | P2's 0 < 30 | C = 330, pageLSN 30 |
| 50, 60 | P1's 60 is not smaller | Skip |
| 70 (CLR) | P2's 30 < 70 | **C = 300**, pageLSN 70 |

C becomes 330 and then 300 again. That is repeating history: the change happened, then its reversal happened.

**Restart 2, undo:**

| Examine | Action | Why |
| --- | --- | --- |
| 70 | It is a CLR, so jump to undoNext = 10 | 30 and everything newer by T1 is already reversed |
| 10 | Write CLR 80: A := 100, undoNext none | This is the only change left |
| none | Write END 90 | T1 is finished |

The final state is A = 100, B = 250, C = 300, the same as without the second crash. There is exactly one CLR for each of T1's three updates.

> [!question] Check the edge  
> What if CLR 70 had been written to the log in memory but was **not** durable when the power failed?

> [!check]- Answer & Why  
> Analysis would find lastLSN 60, whose undoNext is 30. Recovery reverses 30 again and writes a new CLR.
>
> This is safe. The write-ahead rule forbids a page with pageLSN 70 from reaching disk before log record 70 is durable. If the CLR was lost, its effect was lost too.

### Faded Example

Initially X = 5, Y = 40, Z = 1.

| LSN | Txn | Record | prevLSN |
| --- | --- | --- | --- |
| 100 | T3 | X 5 → 8 | none |
| 110 | T4 | Y 40 → 45 | none |
| 120 | T3 | Z 1 → 2 | 100 |
| 130 | T4 | Y 45 → 60 | 110 |

**Crash 1.** Both are losers. Recovery completes these two steps:

| New LSN | Txn | CLR | undoNext |
| --- | --- | --- | --- |
| 140 | T4 | Y := 45 (reverses 130) | 110 |
| 150 | T3 | Z := 1 (reverses 120) | 100 |

**Crash 2** happens after 150 is durable.

> [!question] Fill the blanks
>
> 1. After analysis, lastLSN is T3 = ___ and T4 = ___.
> 2. ToUndo starts as {___, ___}.
> 3. Examine ___ first. Write a CLR? ___ . Add ___ to ToUndo.
> 4. Examine ___ next. Write a CLR? ___ . Add ___ to ToUndo.
> 5. Write every remaining new log record, starting at LSN 160.
> 6. Give the final X, Y and Z.

> [!check]- Answer & Why
>
> 1. T3 = 150 and T4 = 140, because CLRs are records of their transaction.
> 2. {150, 140}.
> 3. Examine 150. No CLR, because it is already a CLR. Add its undoNext, 100.
> 4. Examine 140, which is now larger than 100. No CLR. Add 110.
> 5. The records are:
>    - 160: T4 CLR, Y := 40, undoNext none
>    - 170: T4 END
>    - 180: T3 CLR, X := 5, undoNext none
>    - 190: T3 END
> 6. X = 5, Y = 40, Z = 1.
>
> The sweep handles 110 before 100 because it follows LSN order, not transaction order.

### Boundary Conditions & Failure Modes

| Situation | What happens |
| --- | --- |
| Commit record is durable but END is missing | The transaction is a **winner**. Do not undo it. |
| Commit record was not durable at the crash | The transaction is a loser, even if commit had been requested. |
| Another transaction overwrites an unfinished transaction's value | Restoring the old value could erase the newer write. This method assumes the database prevents such overwrites. |
| A B-tree split moved the loser's key to another page | Undo must find the key where it is *now*. The CLR names the page actually changed. ARIES index methods leave a completed split in place. |
| No-steal policy | Uncommitted changes never reach disk, so there is nothing on disk to reverse. |
| The needed log records are lost or damaged | This procedure cannot reconstruct the rollback. |

> [!warning] Misconception: "A crash during recovery means we must undo the undo"  
> A durable CLR is **redone** if its page lacks it, then used as a signpost. It is never reversed. "Never repeat an undo" refers to logged reversals: redoing a CLR reapplies the *same* reversal and creates no new one.

ARIES (Mohan and colleagues, 1992) is one recovery design. Do not assume every database uses this undo procedure.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Initially M = 10, N = 20, K = 30.
>
| LSN | Txn | Record | prevLSN |
| --- | --- | --- | --- |
| 200 | T5 | M 10 → 11 | none |
| 210 | T6 | N 20 → 25 | none |
| 220 | T5 | K 30 → 33 | 200 |
| 230 | T6 | commit | 210 |
| 240 | T5 | M 11 → 12 | 220 |
>
> The system crashes. During recovery it crashes again, just after the **first** CLR becomes durable.
>
> Write every CLR across both restarts with its undoNext. State what the second undo pass examines, in order, and give the final values.

> [!check]- Answer & Why  
> **Restart 1** writes CLR 250: M := 11, undoNext 220.
>
> **Restart 2** redoes history, giving M = 11, N = 25, K = 33. T5's lastLSN is 250. Undo then proceeds:
>
| Examine | Action |
| --- | --- |
| 250 | CLR, so jump to 220 |
| 220 | Write CLR 260: K := 30, undoNext 200 |
| 200 | Write CLR 270: M := 10, undoNext none, then END 280 |
>
> **Final:** M = 10, N = 25, K = 30. N keeps 25 because T6 committed. The three T5 updates have exactly three CLRs.

> [!question] Transfer: the crash interrupts an ordinary ROLLBACK  
> No crash has happened yet. A user runs `ROLLBACK`, which also writes CLRs. Then the power fails.
>
| LSN | T7 record | prevLSN |
| --- | --- | --- |
| 300 | Q 1 → 2 | none |
| 310 | R 7 → 9 | 300 |
| 320 | Q 2 → 3 | 310 |
| 330 | abort requested | 320 |
| 340 | CLR: Q := 2, undoNext 310 | 330 |
| 350 | CLR: R := 7, undoNext 300 | 340 |
>
> All six records are durable. The page holding Q and R is on disk with pageLSN 320. What do redo and undo do?

> [!check]- Answer & Why  
> The disk page has Q = 3 and R = 9.
>
> **Redo** applies CLR 340 (Q = 2) and CLR 350 (R = 7). Records 300 to 320 are already on the page.
>
> **Undo:** T7 is a loser because its rollback never finished. Examine 350, which is a CLR, and jump to 300. Write CLR 360: Q := 1, undoNext none, then END 370.
>
> **Final:** Q = 1 and R = 7.
>
> Restart does not begin the rollback over. It continues where the interrupted `ROLLBACK` stopped, because the CLRs recorded its progress.

### Retention Anchors

**Decision triggers**

- You see a loser's **update**: write a CLR, apply it, then follow prevLSN.
- You see a **CLR** during undo: write nothing for it and follow undoNext.
- You have **several losers**: always take the largest pending LSN.
- undoNext or prevLSN is **none**: write END.

**Invariants**

- Redo comes before undo.
- A CLR's undoNext equals the prevLSN of the record it reverses.
- CLRs are redone when needed and never undone.
- The write-ahead rule applies to CLRs too.

**Error traps**

- Restoring a whole old page instead of the individual change.
- Skipping CLRs during redo.
- Starting again from the loser's newest *update* instead of its lastLSN.
- Treating a transaction with a durable commit record as a loser because END is missing.

**One sentence to keep:** *A CLR is a bookmark that redo can replay and undo can only jump from.*
