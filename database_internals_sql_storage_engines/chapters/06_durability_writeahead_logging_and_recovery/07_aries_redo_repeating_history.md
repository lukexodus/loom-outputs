## ARIES Redo: Repeating History

### Advance Organizer

**Goal.** After this unit you can take a log, a dirty page table and the pages on disk, then say for every log record whether recovery reapplies it, and why.

**Refresher (ARIES Analysis).** Analysis reads the log forward from the last checkpoint and rebuilds the **dirty page table** (pages that may have changes missing from disk, each with its **recLSN**, the earliest change that might be missing) and the **active transaction table** (at the crash, the unfinished transactions, or **losers**).

**When this procedure applies.** You run it after a crash, right after Analysis. The system uses *steal* and *no-force*, so the disk can be wrong in two ways:

- *No-force:* a committed change may be **missing** from disk.
- *Steal:* an uncommitted change may be **present** on disk.

**Spiral link (the write-ahead rule).** A log record must be durable before the page holding its change is written to disk. So every change you find on a disk page is also described in the log.

**Two terms to keep in view.** An **LSN** (log sequence number) is a log record's position, and a larger LSN means a later record. A **page LSN** is stored on the page and names the last logged change that the page contains.

> [!question] Entry Prediction  
> A page on disk shows `stock = 50`, with page LSN 20. The durable log holds:
>
> - LSN 20: T2 does `stock +10`
> - LSN 70: T2 does `stock +3`
>
> T2 never committed. What is `stock` immediately after the redo pass: 40, 50, 53 or 63?

> [!check]- Answer & Why  
> **53.** The LSN 20 change is already on the page, so it is not applied again. The LSN 70 change is missing, so it is applied, even though T2 never committed.
>
> - **63** applies LSN 20 twice.
> - **50** skips T2 because it is uncommitted.
> - **40** removes T2 entirely. Recovery must reach that eventually, but redo is not the step that does it.

### Conceptual Why + Worked Example

#### Three ideas

**1. Repeating history.** Redo walks the log forward and restores every missing change, from winners *and* losers. The aim is to put pages back into the state they were in at the crash, as recorded by the durable log. Removing the losers' changes is a later job (next unit).

**2. The page LSN test.** For an update record with LSN $L$ on page $P$:

$$
\text{reapply only if } pageLSN(P) < L
$$

After reapplying, set the page LSN to $L$. If the page LSN is already $L$ or larger, skip the record.

**3. The redo start point.** Begin at the **smallest recLSN** in the dirty page table. No page can be missing a change older than that. If the table is empty, there is nothing to redo.

#### Why losers cannot be skipped

A page LSN is one number that makes a promise: *every logged change to this page up to here is included.*

Suppose loser T7 inserted a tuple into slot 3 at LSN 100, and winner T8 inserted into slot 4 at LSN 110. Neither change reached disk. If you redo only T8, you stamp the page with 110. The page now claims to include LSN 100, but slot 3 was never filled. The page layout is not the one the log describes, and the Undo phase would later try to remove a tuple that isn't there.

#### Worked example: the situation

In these examples, each update is a small operation such as `+10`, so applying it twice visibly gives a wrong number. All records shown reached the durable log, and no transaction was rolling back before the crash.

| LSN | Txn | Log record |
| --- | --- | --- |
| 20 | T2 | P2 `+10` |
| 25 | T1 | P4 `+7` |
| 28 | T1 | P1 `+5` |
| 30 | T1 | commit |
| 40 | T2 | P3 `−2` |
| 50 | — | checkpoint: dirty pages {P2: 20, P3: 40}, active {T2} |
| 60 | T3 | P1 `+1` |
| 70 | T2 | P2 `+3` |
| 80 | T3 | commit |
| 90 | T2 | P3 `−4` |

The checkpoint is drawn as a single record to keep the trace short.

| Page | Value before these records | Value on disk at crash | Page LSN on disk |
| --- | --- | --- | --- |
| P1 | 100 | 105 | 28 |
| P2 | 40 | 53 | 70 |
| P3 | 20 | 18 | 40 |
| P4 | 200 | 207 | 25 |

#### Step 1: Take the output of Analysis

- Dirty page table: {P1: 60, P2: 20, P3: 40}
- Losers: {T2}
- Redo start: $\min(60, 20, 40) = 20$

The start is **before** the checkpoint at LSN 50. A fuzzy checkpoint does not force dirty pages to disk, so older changes can still be missing.

#### Step 2: Run each record through the filters

```mermaid
flowchart TD
    A["Next log record, starting at redo start point"] --> B{"Page update?"}
    B -- No --> S["Skip"]
    B -- Yes --> C{"Page in dirty page table?"}
    C -- No --> S
    C -- Yes --> D{"Record LSN at least recLSN?"}
    D -- No --> S
    D -- Yes --> E["Read the page"]
    E --> F{"Page LSN smaller than record LSN?"}
    F -- No --> S
    F -- Yes --> G["Reapply change and set page LSN to record LSN"]
```

The first two page filters use only the in-memory table, so they can rule out a record **without reading its page**. That saves a random read. The final test needs the page itself, because Analysis cannot tell which pages were written after their changes.

#### Step 3: The trace

| LSN | Check that decides | Action and reason |
| --- | --- | --- |
| 20 | page LSN 70 ≥ 20 | **Skip.** P2 already has it. |
| 25 | P4 not in table | **Skip, no read.** P4 was written before the checkpoint. |
| 28 | 28 < recLSN 60 | **Skip, no read.** P1 was written with this change. |
| 30 | not an update | Skip. |
| 40 | page LSN 40 ≥ 40 | **Skip.** Equal means already included. |
| 50 | not an update | Skip. |
| 60 | page LSN 28 < 60 | **Apply:** P1 105 → 106, page LSN 60. |
| 70 | page LSN 70 ≥ 70 | **Skip.** |
| 80 | not an update | Skip. |
| 90 | page LSN 40 < 90 | **Apply:** P3 18 → 14, page LSN 90. T2 is a loser, and it is still applied. |

**Result:** P1 = 106, P2 = 53, P3 = 14, P4 = 207. These are exactly the values at the instant of the crash.

#### The two tempting shortcuts, tested

| Page | Correct redo | Apply everything from LSN 20 | Skip loser T2 |
| --- | --- | --- | --- |
| P1 | 106 | 111 | 106 |
| P2 | 53 | **66** | 53 |
| P3 | 14 | **12** | **18** |
| P4 | 207 | **214** | 207 |

**Misconception: "Reapplying every record blindly is always safe."** Writing `stock = 53` twice does no harm. Running `add 3` or `insert this tuple` twice does. The page LSN test is what stops the second application.

**Misconception: "Redo replays only committed transactions."** Look at the last column. P2 still holds all of T2's changes, because they were already on disk. P3 holds half of them (`−2` but not `−4`). Skipping T2 gives neither the crash state nor a committed-only state.

### Faded Example

| LSN | Txn | Log record |
| --- | --- | --- |
| 250 | T5 | A `+4` |
| 270 | T6 | B `+2` |
| 300 | — | checkpoint: dirty pages {A: 250}, active {T5, T6} |
| 310 | T6 | B `+5` |
| 320 | T6 | commit |
| 330 | T5 | A `+6` |

On disk: A = 14 (page LSN 250), B = 32 (page LSN 270). Analysis gives dirty pages {A: 250, B: 310} and loser {T5}.

> [!question] Fill in the blanks
>
> 1. Redo start point = ____
>
| LSN | Check that decides | Action |
| --- | --- | --- |
| 250 | page LSN 250 ≥ 250 | Skip |
| 270 | ____ | ____ |
| 310 | ____ | ____ |
| 330 | ____ | ____ |
>
> 2. Final A = ____ (page LSN ____), final B = ____ (page LSN ____)

> [!check]- Answer & Why  
> Redo start = **250**, the smallest recLSN.
>
| LSN | Check that decides | Action |
| --- | --- | --- |
| 270 | 270 < B's recLSN 310 | Skip without reading B. The change reached disk before the checkpoint. |
| 310 | page LSN 270 < 310 | Apply: B 32 → 37, page LSN 310. |
| 330 | page LSN 250 < 330 | Apply: A 14 → 20, page LSN 330. T5 is a loser, but history is repeated. |
>
> Final **A = 20 (page LSN 330)** and **B = 37 (page LSN 310)**.

### Boundary Conditions & Failure Modes

**Torn page.** The test trusts that the page LSN describes the whole page. Suppose only part of an 8 KiB page write reaches disk: the header shows the new LSN, while other bytes are still old. The test would wrongly skip. A **full-page image** in the log fixes this: recovery overwrites the whole page from the image without consulting the damaged page's LSN, then applies later records as usual.

**Broken write-ahead rule.** If storage falsely reports that an `fsync` succeeded, a page might reach disk with page LSN 95 while the durable log ends at 90. No record describes the change at 95, so redo can neither rebuild nor account for it. The procedure assumes the write-ahead rule held.

**Wrong dirty page table.** An extra page, or a recLSN that is too low, costs extra work, and the page LSN test keeps the result correct. A missing page, or a recLSN that is too high, silently loses changes.

**Redo is not the end.** After redo, pages can still contain uncommitted data. That is intended. Recovery continues with Undo.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem
>
| LSN | Txn | Log record |
| --- | --- | --- |
| 410 | T1 | X `+3` |
| 430 | T2 | Y `+8` |
| 450 | T1 | Z `+1` |
| 470 | T1 | commit |
| 500 | — | checkpoint: dirty pages {Y: 430}, active {T2} |
| 520 | T3 | X `+2` |
| 540 | T2 | Z `+5` |
| 560 | T3 | Y `−1` |
| 580 | T3 | commit |
| 600 | T2 | X `+4` |
>
> On disk at the crash: X = 15 (page LSN 520), Y = 20 (page LSN 300), Z = 31 (page LSN 450).
>
> Without looking back, find:
>
> 1. The dirty page table, the losers and the redo start point.
> 2. The decision for every update record from the start point, with the check that decides it.
> 3. The final value and page LSN of X, Y and Z.

> [!check]- Answer & Why  
> **1.** Dirty pages {X: 520, Y: 430, Z: 540}. Loser {T2}. Redo start 430.
>
> **2.**
>
| LSN | Decision and reason |
| --- | --- |
| 430 | Apply (300 < 430): Y 20 → 28. |
| 450 | Skip without reading (450 < Z's recLSN 540). |
| 520 | Skip (X's page LSN 520 ≥ 520). |
| 540 | Apply (450 < 540): Z 31 → 36. |
| 560 | Apply (Y's page LSN is now 430 < 560): Y 28 → 27. |
| 600 | Apply (520 < 600): X 15 → 19. |
>
> LSN 410 comes before the start point, so it is never examined.
>
> **3.** X = 19 (LSN 600), Y = 27 (LSN 560), Z = 36 (LSN 540).
>
> The key step is at LSN 560: the test uses the page LSN as it is **now**, after redo updated it at 430.

> [!question] Transfer  
> **(a)** During the redo above, records 430, 540 and 560 have been applied. Only page Z has been written back to disk. Power fails again before LSN 600 is applied. Redo adds no new log records. What happens to records 430, 540, 560 and 600 on the second restart?
>
> **(b)** A teammate says: "The dirty page table already filters records, so we can delete the page LSN test." Using the original crash, give one record that proves this wrong.

> [!check]- Answer & Why  
> **(a)** Disk now holds X = 15 (520), Y = 20 (300), Z = 36 (540). The log and checkpoint are unchanged, so Analysis gives the same table and start point.
>
> - 430: apply again, because Y's earlier redo existed only in memory.
> - 540: skip, because Z reached disk with page LSN 540.
> - 560: apply, after 430 has been redone.
> - 600: apply.
>
> The final values are the same: X = 19, Y = 27, Z = 36. Interrupting redo is safe because each page records how far it got.
>
> **(b)** LSN 520 on X passes both table checks (X is listed, and 520 ≥ 520), yet the change is already on disk. Without the page LSN test, X becomes 17 and then 21 instead of 19. The table says a change **might** be missing. The page LSN says whether it **is**.

### Retention Anchors

**Decision triggers**

- "Where does redo start?" Take the **smallest recLSN**, not the checkpoint's LSN.
- "Can I skip without reading the page?" Yes, if the page is not in the table or the record LSN is below its recLSN.
- "Must I apply it?" Yes, if it passes those checks and page LSN < record LSN.

**Invariants**

- A page LSN of $L$ means all logged changes to that page through $L$ are present.
- Every applied record moves the page LSN up to that record's LSN.
- Winners and losers are treated alike during redo.

**Error traps**

- Skipping losers.
- Applying when page LSN **equals** the record LSN.
- Testing against the old page LSN after redo has already advanced it.
- Treating the end of redo as the end of recovery.
