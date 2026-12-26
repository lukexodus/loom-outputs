## Incident: Deleted at the Source, Alive in the Warehouse

### Advance Organizer

**Where you are.** You have built two naive pipelines. The full copy (ch01.it02) rereads the whole table every run. Incremental polling (ch01.it04) remembers a **cursor**, the `(updated_at, id)` of the last row it read, and asks the source only for rows after it.

**What this unit solves.** Polling is much gentler on the source, but it can leave the copy wrong while every run reports success.

**The incident.** An online shop copies its `orders` table into a **warehouse**, a database used for analysis and here our sink. A support agent deletes a mistaken $1,000 order. Days later, the revenue dashboard still counts it. Nothing crashed and nothing logged an error.

Two words for this unit:

- A **poll** is one run of the polling query.
- A **version** (or **state**) is the set of values a row holds during one stretch of time. Every update ends one version and starts another.

The poller runs this query with its saved cursor:

```sql
SELECT id, status, total, updated_at
FROM orders
WHERE updated_at > :cursor_time
   OR (updated_at = :cursor_time AND id > :cursor_id)
ORDER BY updated_at, id
LIMIT 500;
```

For each returned row, the pipeline updates the warehouse row with that `id`, or inserts it if there is none.

**Assume the best case throughout.** Every insert and update stamps a later `updated_at` and is committed at once. The poller never crashes, and each poll reads the source at a single instant. The problems below happen anyway.

---

> [!question] Entry Prediction  
> The warehouse starts empty. Polls run at **10:00**, **10:10** and **10:20**.
>
| Time | What happens at the source |
| --- | --- |
| 09:55 | Insert order 101, $40, `placed` |
| 09:58 | Insert order 102, $1,000, `placed` |
| 10:03 | Update order 101 to `paid` |
| 10:05 | Update order 101 to `shipped` |
| 10:07 | **Delete** order 102 |
| 10:08 | Insert order 103, $25, `placed` |
| 10:09 | **Delete** order 103 |
>
> Write down (1) every row in the warehouse after 10:20, (2) `SUM(total)` in both databases, and (3) anything the warehouse never saw.

> [!check]- Answer & Why
>
> 1. The warehouse holds order 101 as `shipped` and order 102 as `placed`.
> 2. The source sum is **$40**. The warehouse sum is **$1,040**.
> 3. It never saw order 101 as `paid`, and never saw order 103 at all.
>
> **Why:** a poll can only return rows that exist when it reads. Order 102 was copied before it was deleted, and nothing later told the warehouse to remove it. The `paid` version and order 103 both appeared and disappeared between two polls.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: walk through the three polls

**Poll at 10:00.** The cursor is empty, so assume the first poll reads everything. It returns orders 101 and 102. The warehouse inserts both, and the cursor becomes `(09:58, 102)`.

**Poll at 10:10.** The query asks for rows after `(09:58, 102)`.

- Order 101 has `updated_at = 10:05`, so it is returned as `shipped`. The `paid` values were overwritten at 10:05, so there is nothing left to read.
- Order 102 is no longer in the table, so it cannot match any `WHERE` condition.
- Order 103 is also gone, for the same reason.

The warehouse updates order 101 and does **nothing** to order 102. The cursor becomes `(10:05, 101)`.

**Poll at 10:20.** No rows come back. The poller correctly concludes that there is nothing to apply, and the wrong total stays.

#### Two kinds of delete, and what is left behind

A **hard delete** physically removes the row, as in `DELETE FROM orders WHERE id = 102;`. Afterwards, ordinary queries have no row to return.

A **ghost row** is a row that still exists in the copy although its source row no longer exists.

In the picture below, compare the **source shelf** with the **warehouse shelf**. **Order 101** sits on both. Where order 102 was, the source has a **bare gap, no note**, while the warehouse keeps the **ghost of order 102**.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Two shelves side by side. The source shelf has order 101 and an empty slot. The warehouse shelf has order 101 and a translucent order 102 in the matching slot.](Attachments/ch01_it05_v1.jpg)
*The source shows only a gap; the warehouse still holds order 102.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

The shelves map directly onto the two tables, and each box is a row. The picture breaks down in two places. A real ghost row is **not** faded: it looks exactly like a valid row. Also, the poller never scans the source shelf for gaps. It only asks for boxes with a newer time stamp.

#### Representational: the same history as a message flow

```mermaid
sequenceDiagram
    participant S as Source orders
    participant P as Poller
    participant W as Warehouse copy
    Note over S: 101 placed, 102 placed
    P->>S: 10:00 rows after cursor?
    S-->>P: 101 placed, 102 placed
    P->>W: insert 101 and 102
    Note over S: 101 paid, then shipped<br/>102 deleted<br/>103 inserted, then deleted
    P->>S: 10:10 rows after cursor?
    S-->>P: 101 shipped
    P->>W: update 101
    Note over W: 102 remains as a ghost
    P->>S: 10:20 rows after cursor?
    S-->>P: no rows
```

#### Representational: version lifetimes

Each version is alive during a half-open interval `[start, end)`. It starts when it is written and ends when it is replaced or deleted.

| Order | Version | Alive during | Poll inside? | What the warehouse learns |
| --- | --- | --- | --- | --- |
| 101 | `placed` | [09:55, 10:03) | 10:00 | Seen, later replaced |
| 101 | `paid` | [10:03, 10:05) | none | **Never seen** |
| 101 | `shipped` | [10:05, still alive) | 10:10, 10:20 | Seen |
| 102 | `placed` | [09:58, 10:07) | 10:00 | Seen, **kept after deletion** |
| 103 | `placed` | [10:08, 10:09) | none | **Never seen** |

**Collapsed intermediate states** are versions that the copy never observes because several changes happen between two polls and only the surviving result is visible. Order 101 appears to jump straight from `placed` to `shipped`.

#### Abstract: the prediction rule

In words, for each primary key:

1. Find the **latest poll** at which the row existed.
2. The copy holds the version that was alive at that moment.
3. If no poll ever found the row, the copy does not have it.
4. A later hard delete changes nothing in the copy.

In symbols, for the row with key $k$:

$$
p^* = \text{latest poll time at which row } k \text{ existed}
$$

$$
\text{copy}[k] = \text{source}[k] \text{ as it was at } p^*
$$

---

> [!question] Faded Example  
> A `products` table is polled at **12:00**, **13:00** and **14:00**.
>
| Time | Source event |
| --- | --- |
| 11:30 | Insert product 7, price $10 |
| 12:15 | Update product 7 to $8 |
| 12:45 | Update product 7 back to $10 |
| 12:50 | Insert product 8, price $5 |
| 13:10 | Update product 8 to $6 |
| 13:20 | Delete product 8 |
>
> Complete the last two lines.
>
| Poll | Rows returned | Cursor afterwards | Warehouse afterwards |
| --- | --- | --- | --- |
| 12:00 | 7 at $10 | (11:30, 7) | 7 = $10 |
| 13:00 | ? | ? | ? |
| 14:00 | ? | ? | ? |
>
> Then name every price the warehouse never saw.

> [!check]- Answer & Why
>
| Poll | Rows returned | Cursor afterwards | Warehouse afterwards |
| --- | --- | --- | --- |
| 13:00 | 7 at $10, 8 at $5 | (12:50, 8) | 7 = $10, 8 = $5 |
| 14:00 | none | (12:50, 8) | 7 = $10, 8 = $5 |
>
> The warehouse never saw **$8** for product 7 or **$6** for product 8.
>
> **Why:** product 7 is returned at 13:00 because its `updated_at` advanced, even though its price matches the old one. The copy cannot tell that a sale happened. Product 8 is a ghost holding the last **polled** price, $5, which is not the last source price, $6.

---

### First-Principles Mechanism & Misconceptions

#### Why this happens

The polling query asks, "Which rows **that exist now** are newer than my cursor?" It reads current rows, not the actions that produced them.

That is why an empty result is ambiguous. It can mean that nothing happened, or that rows were deleted. The poller receives the same answer in both cases, so no code running on that answer can separate them.

#### Misconception 1: "Polling `updated_at` captures deletes safely"

> [!question] Predict  
> A developer says, "A delete is a change, so I will stamp it." In one transaction, the application sets `updated_at` to now on order 102, then deletes order 102, then commits. Does the next poll return the order?

> [!check]- Answer & Why  
> **No.** Atomicity makes both statements take effect together at `COMMIT`. After that, the row is gone, along with the new time stamp that was stored in it. A time stamp can only be read from a row that exists.
>
> Splitting the work into two transactions does not help. A poll would have to land in the gap between them, and it would see only a freshly updated row with nothing saying that it is about to be deleted.

**Repair: use a soft delete.** A **soft delete** keeps the row and marks it as deleted:

```sql
UPDATE orders
SET deleted_at = :now, updated_at = :now
WHERE id = 102;
```

Here `deleted_at` is a new nullable column, where NULL means "not deleted". To the database this is an ordinary update, so the next poll returns the row. The pipeline must copy `deleted_at`, and consumers must exclude marked rows:

```sql
SELECT SUM(total) FROM orders WHERE deleted_at IS NULL;
```

#### Where soft delete stops working

| Condition that must hold | How it breaks |
| --- | --- |
| Every removal marks the row | A cleanup script, or a support agent typing `DELETE`, creates a ghost. So does a foreign key configured to delete child rows automatically. |
| The same change advances `updated_at` | The row is marked, but the poller never picks it up. |
| The marked row survives until a poll reads it | A purge job hard-deletes it first. |
| Every consumer filters on `deleted_at` | The deleted order is copied correctly and still counted. |

Soft delete also has costs. The team that owns the source must change its schema and its code, the application's own queries must hide marked rows, and the table keeps them. Marking is **not erasing**, so it does not by itself satisfy a request to remove someone's personal data.

It also does not recover intermediate states. It only makes the deletion itself visible.

#### Misconception 2: "Polling more often lets us see every state"

> [!question] Predict  
> The team changes the interval from 10 minutes to 1 second. An automated process holds an order in `paid` for only 0.2 seconds before moving it to `shipped`. Will the warehouse now see `paid`?

> [!check]- Answer & Why  
> **Not reliably.** The warehouse sees `paid` only if a poll falls inside that 0.2-second interval. Polls are 1 second apart, so if the timing is random relative to the polls, the chance is about 1 in 5.
>
> The source now answers 600 times as many polling queries (86,400 a day instead of 144), and short versions can still be missed.

Faster polling makes the copy fresher and catches more short-lived versions. It never guarantees all of them, because a version can be shorter than any interval you choose.

For hard deletes it does nothing: no poll after the deletion can return the row. It can even **create more ghosts**. With polls every 30 seconds, order 103, which lived from 10:08 to 10:09, would have been copied and then left behind.

Capturing every change requires a record written as each change happens, rather than repeated looks at the current rows. You will build on such a record later in the course.

---

### Contrasting Cases

#### One history, three designs

This is the warehouse after 10:20, using the history from the Entry Prediction. In design C, each delete is replaced by a soft delete.

|  | A: Full refresh | B: Polling, hard delete | C: Polling, soft delete |
| --- | --- | --- | --- |
| Order 101 | `shipped` | `shipped` | `shipped` |
| Order 102 | absent | **ghost** | present, marked deleted |
| Order 103 | absent | absent, never seen | present, marked deleted |
| Correct revenue query gives | $40 | $1,040 (wrong) | $40 |
| Saw 101 as `paid`? | No | No | No |
| Main cost | Rereads the whole table | Wrong after deletes | Source must cooperate |

- **A** removes ghosts because atomic publish replaces the whole copy with what exists at the source. It pays with a full scan and a longer read on the source (ch01.it02).
- **B** reads only newer rows (ch01.it04), so it never learns about removals.
- **C** learns that order 103 existed and was deleted, although it never saw it as an active order.

#### Is it a ghost?

Ask two questions: **does the source row still exist**, and **will the next poll fix the difference?**

| Situation | Diagnosis |
| --- | --- |
| Source has no order 102; copy still has it | **Ghost row.** Further polling will not remove it. |
| Source says `shipped`; copy says `placed`; next poll has not run | **Not a ghost.** The copy is stale (behind), and the next poll fixes it. |
| Source and copy both say `cancelled` | **Not a ghost.** The row exists and was copied correctly. |
| Copy matches the source now, but missed `paid` | **Collapsed state.** The current value is right, but the history is lost. |

#### The same failure outside revenue

- **Embedding retrieval:** a help article with wrong refund advice is hard-deleted. If the search index is fed from a polled copy, it can keep returning that article.
- **ML feature:** "number of email changes today" cannot be computed reliably from polled rows, because two changes between polls look like one.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain why `WHERE updated_at > :cursor_time` can never return a hard-deleted row.

> [!check]- Answer & Why  
> `WHERE` filters rows that exist in the table. A hard-deleted row is not there to be tested, and its `updated_at` went with it. The empty result looks the same as "nothing changed".

> [!question] 2. Discrimination  
> Classify each case as correct, stale, ghost or collapsed state.
>
> - **A.** Source and copy both show order 210 as `refunded`.
> - **B.** Order 211 is gone from the source; the copy shows it as `paid`.
> - **C.** Order 212 became `shipped` at 14:02; the copy shows `paid`; the last poll was at 14:00.
> - **D.** Account 213 was `active`, then `suspended` for one minute, then `active`, all between two polls. The copy shows `active`.

> [!check]- Answer & Why
>
> - **A: correct.** A refund changes the row's values but does not remove the row.
> - **B: ghost.** No later poll can return order 211.
> - **C: stale.** The next poll will read the newer version.
> - **D: collapsed state.** Source and copy agree, but the copy can never tell that the suspension happened.

> [!question] 3. Novel transfer  
> A gym polls its `bookings` table every 60 minutes, at the start of each hour. Cancellations are hard deletes. Booking 55 is made at 08:05 and cancelled at 08:20.
>
> 1. What does the copy contain after the 09:00 poll?
> 2. The team polls every 5 minutes instead. What changes?
> 3. They switch to soft delete, but a purge job removes marked rows every few minutes. Is the problem solved?

> [!check]- Answer & Why
>
> 1. **No booking 55.** It existed during [08:05, 08:20), and no poll fell inside that interval. The copy cannot learn that it was ever booked.
> 2. Polls at 08:05 through 08:15 can see it (a poll at exactly 08:05 counts, since the start is included). It is copied, then deleted, and stays as a **ghost**. Faster polling made the current copy worse.
> 3. **Not safely.** If a purge runs before the next poll reads the mark, the row disappears unseen and the ghost remains. The purge must remove only rows that the pipeline is confirmed to have copied since they were marked.

> [!question] 4. Spiral link  
> The source team refuses to add soft deletes. A teammate suggests returning to the full copy from ch01.it02. What does this fix, what does it leave broken, and what does it cost?

> [!check]- Answer & Why
>
> - **Fixes:** each successful refresh with atomic publish drops rows that no longer exist at the source, so ghosts last only until the next refresh.
> - **Leaves broken:** changes between refreshes still collapse. Longer gaps between refreshes hide more of them.
> - **Costs:** every run scans the whole table and keeps a long read open on the OLTP source, which grows more expensive as the table grows. That was the reason to move to polling (ch01.it04).

---

### Retention Anchors

**Primitives**

- **Hard delete:** the row is removed.
- **Soft delete:** the row stays and is marked, with `updated_at` advanced.
- **Ghost row:** present in the copy, gone from the source.
- **Collapsed intermediate states:** versions that no poll observed.

**Causal edges**

- Polling reads current rows → a removed row returns nothing → the copy keeps what it last saw.
- A version begins and ends between polls → no poll observes it → the copy cannot reconstruct it.
- Soft delete turns a removal into an update → polling can see it, provided the mark survives until read.

**Refuted misconceptions**

- ✗ "Polling `updated_at` captures deletes." ✓ It captures a delete only when the source represents it as a surviving, updated row.
- ✗ "Poll faster and you see everything." ✓ Faster polling narrows the gaps but never closes them, and does nothing to reveal hard deletes.

**One question to carry forward:** *At which polls did this row exist, and what did it look like at the last one?*
