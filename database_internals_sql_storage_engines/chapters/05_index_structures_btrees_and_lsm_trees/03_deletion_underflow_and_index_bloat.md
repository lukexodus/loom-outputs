## Deletion, Underflow and Index Bloat

### Advance Organizer

**Goal.** Delete keys from a B+Tree using the textbook "stay at least half full" rules, then see how PostgreSQL deliberately breaks those rules, and what that does to index size.

**Prerequisite refresher (ch05.it02).** When a leaf has no room for a new key, it splits in two and the parent gains a separator key. Deletion is the mirror-image problem: what should the tree do when a leaf has too *few* keys?

**Use this procedure when** you must predict how an index looks after many deletes, or explain why an index stays large after rows are removed.

**New terms (each defined where it first appears):** underflow, borrow or merge, fill factor and bloat.

**Toy rules used in this unit.** Every leaf holds at most **4 keys**. The **minimum** is **2 keys** (half of 4). Keys smaller than a separator go left of it, and keys greater than or equal to it go right. The root is exempt from the minimum.

---

> [!question] Entry Prediction  
> An index has 1,000 leaf pages (8 KiB each). You delete 80% of the table's rows, spread evenly, so every leaf page loses about 80% of its keys but none becomes completely empty. Before reading on, predict two things:
>
> 1. How many leaf pages does the index have afterwards?
> 2. What rule would a textbook add to avoid this situation?

> [!check]- Answer & Why
>
> 1. Still about **1,000 pages**, so about 8,000 KiB (roughly 7.8 MiB). A page that has lost most of its keys is still a block in the file. In ch04.it02 a heap page kept its 8 KiB after tuples were deleted, because freeing a slot frees space *inside* the page, not the page. An index leaf is a slotted page and behaves the same way.
> 2. A **minimum fill rule**: no non-root page may stay below half full. If one does, fix it by moving keys in from a neighbour or by combining two pages into one. That is the procedure below.

---

### Conceptual Why + Worked Example

#### Why a minimum? (underflow)

In ch05.it02 an **overflow** (too many keys for the page) triggered a split. **Underflow** is the opposite: a non-root leaf holds *fewer than the minimum* number of keys after a delete.

Why enforce a minimum at all? If every non-root page is at least half full, the index can never be more than about twice as large as its live keys require. Fan-out (children per node) also stays at least half the maximum, so the tree stays short.

#### The two repairs: borrow or merge

When a leaf underflows, look at an adjacent sibling (a leaf under the same parent):

- **Borrow** if the sibling has *more than* the minimum. It can give up one key and still be legal. The parent's separator is updated.
- **Merge** if the sibling is *exactly* at the minimum. It cannot lend, so combine the two leaves into one and remove one separator from the parent.

A merge always fits. The sibling holds the minimum $m$, the underflowed leaf holds $m-1$, and the total is $2m-1$. That is less than the capacity $2m$. Here: $2 + 1 = 3 \le 4$.

```mermaid
flowchart TD
  A["Remove key from a leaf"] --> B{"Leaf still has at least 2 keys?"}
  B -- "yes" --> C["Done. Nothing else changes"]
  B -- "no: underflow" --> D{"A sibling has more than 2 keys?"}
  D -- "yes" --> E["BORROW one key from it; fix the parent separator"]
  D -- "no" --> F["MERGE the two leaves; remove one separator from the parent"]
  F --> G{"Parent now below its minimum?"}
  G -- "yes" --> H["Apply the same rule to the parent"]
  G -- "no" --> I["Done"]
```

#### Worked example (full trace)

**Start.** Root `[20 | 40]`. Leaves: **L1** `[5,10,15]`, **L2** `[20,25,30,35]`, **L3** `[40,45,50]`.

| Step | Action | Leaf after delete | Check (min 2) | Result and reason |
| --- | --- | --- | --- | --- |
| 1 | delete 25 | L2 `[20,30,35]` | 3 ≥ 2 | Fine. No other node is touched. |
| 2 | delete 30 | L2 `[20,35]` | 2 ≥ 2 | Still legal, but L2 now has no spare key. |
| 3 | delete 35 | L2 `[20]` | 1 < 2 | **Underflow.** L1 has 3 and L3 has 3, so both could lend. |
| 3a | borrow from L3 | L2 `[20,40]`, L3 `[45,50]` | 2 and 2 | Take L3's *smallest* key (40) because it is next in key order, so L2's range stays contiguous. L3 now starts at 45, so the separator between L2 and L3 changes **40 → 45**. Root `[20 | 45]`. |
| 4 | delete 50 | L3 `[45]` | 1 < 2 | **Underflow.** L2 has exactly 2, so lending would drop it to 1. |
| 4a | merge L3 into L2 | L2 `[20,40,45]` | 3 ≤ 4 | Remove separator 45 and L3's pointer from the root, and update the leaf link. Root `[20]` with children L1, L2. |

Notice that one page disappeared (L3) and one separator disappeared from the root. The merge changed the *shape* of the tree. A borrow changes only a separator value.

---

### What "Bloat" Means (fill factor and bloat)

Two terms for the space side of this story:

- **Leaf density** is live keys divided by capacity, as a percentage. L2 at step 2 is $2/4 = 50\%$.
- **Fill factor** is the density a builder *aims for* when packing pages, leaving slack for future inserts. PostgreSQL's default for B-tree indexes is **90**. Slack means an insert into a nearly full page does not immediately cause a split. Higher fill factor gives a smaller index but more splits later. Lower fill factor gives a larger index but fewer splits.
- **Bloat** is space the index occupies that holds little or no live data.

**Arithmetic.** An index has 2,000 leaf pages at 90% density, which is 1,800 pages' worth of keys. Delete 75% of keys evenly:

$$
0.90 \times 0.25 = 0.225 \;\Rightarrow\; 22.5\% \text{ density}
$$

The index is still $2000 \times 8\text{ KiB} = 16{,}000$ KiB $\approx 15.6$ MiB. Only $2000 \times 0.225 = 450$ pages' worth is live data, so about **1,550 pages are bloat**. A scan of the whole index still reads all 2,000 pages.

---

### The PostgreSQL Boundary

PostgreSQL's B-tree does **not** enforce the half-full rule. It does not borrow, and it does not merge half-empty pages. It releases a page only once it is **completely empty**.

| Question | Textbook B+Tree | PostgreSQL B-tree |
| --- | --- | --- |
| Minimum fill enforced? | Yes, at least half | No |
| Page with 1 key left | Borrow or merge | Stays as is |
| When is a page given up? | When merged away | When it is empty |
| Entry removed at `DELETE` time? | Yes | Usually not. The row is only marked dead, and a later cleanup pass (VACUUM) removes the entry. |

The last row is why the first misconception fails twice over. Even once an entry is removed, its page remains. The cleanup mechanism belongs to the transactions chapter, so treat it as a given here.

**Freed pages stay in the file.** An emptied page goes on a free list inside the index and is reused by later splits. The file itself does not normally shrink. Rebuilding the index (the `REINDEX` command) writes a fresh, densely packed copy.

**Why PostgreSQL accepts this.** [Inference] Merging means locking several pages and the parent at once, which complicates concurrent access. Research on B-tree utilization suggests that freeing only empty pages wastes little space in workloads that keep inserting. Other engines choose differently. MySQL's InnoDB merges a page into a neighbour when it falls below a configurable threshold (default 50%). "Always merge at half" is therefore not a universal production rule.

#### Runnable experiment (disposable database, in `psql`)

`generate_series(1, 1000000)` produces the numbers 1 to 1,000,000 as rows.

```sql
CREATE TABLE t (id int PRIMARY KEY, pad text);
INSERT INTO t SELECT g, 'x' FROM generate_series(1, 1000000) g;
SELECT pg_size_pretty(pg_relation_size('t_pkey'));   -- size A

DELETE FROM t WHERE id % 10 <> 0;                    -- remove 90%, spread evenly
VACUUM t;
SELECT pg_size_pretty(pg_relation_size('t_pkey'));   -- size B

REINDEX INDEX t_pkey;
SELECT pg_size_pretty(pg_relation_size('t_pkey'));   -- size C
```

**Prediction:** B is about equal to A (every leaf still holds some keys), and C is roughly a tenth of A. Then repeat with a fresh table, replacing the delete with `DELETE FROM t WHERE id <= 900000;`. Now whole leaves empty out. B is still about A, but pages are free for reuse, so inserting new, larger ids should not grow the file much. [Inference: exact sizes vary by version.]

---

### Faded Example

**Tree.** Root `[28 | 60]` is not yet true, so start from root `[30 | 60]`. Leaves: **L1** `[10,20,25,28]`, **L2** `[30,40]`, **L3** `[60,70]`. Capacity 4, minimum 2.

**Part 1.** Delete 40.

- L2 becomes `[30]`: 1 < 2, so ______.
- Which sibling can lend? L1 has ___ keys, L3 has ___ keys. Answer: ______.
- Move key ___ so that L2 = `[__ , __]` and L1 = `[ ... ]`.
- New root: `[__ | 60]`.

**Part 2.** Now delete 70 from the result of Part 1.

- L3 becomes `[__]`. Can its left sibling lend? ______.
- Operation: ______. Merged leaf: `[ ... ]`. Fits? ______.
- New root: `[ ... ]`.

> [!question] Fill in the blanks, then check  
> Complete both parts before opening the key.

> [!check]- Answer & Why  
> **Part 1.** L2 = `[30]` is an **underflow**. L1 has 4 keys and L3 has 2, so only **L1** can lend. Take L1's *largest* key, 28 (the neighbour in key order). L2 = `[28,30]`, L1 = `[10,20,25]`. L2 now starts at 28, so the separator between L1 and L2 becomes 28. Root `[28 | 60]`.
>
> **Part 2.** L3 = `[60]`. Its left sibling L2 = `[28,30]` is exactly at the minimum, so it cannot lend. **Merge**: `[28,30,60]`, and 3 ≤ 4 fits. Remove separator 60 and L3's pointer. Root `[28]`, children L1 `[10,20,25]` and the merged leaf.
>
> Why borrow from L1 rather than L3? L3 was at the minimum, and lending would have just moved the underflow there.

---

### Boundary Conditions & Failure Modes

- **The root is exempt.** A root with one key is legal. If a merge removes the root's *last* separator, the single remaining child becomes the new root and the tree gets **one level shorter**.
- **Merges can cascade.** Removing a separator can push the *parent* below its own minimum. Then the same borrow-or-merge rule repeats one level up (see the diagram).
- **Separators may go stale.** Deleting the smallest key of a leaf does not force a separator update. A separator only needs to route searches correctly, not equal an existing key.
- **The textbook guarantee does not hold in PostgreSQL.** Do not reason "every page is at least half full" about its indexes. Evenly spread deletes can leave every page nearly empty.
- **Deleting rows does not shrink files.** In PostgreSQL, neither pages freed in the index nor space freed in the table is returned to the filesystem by ordinary cleanup.
- **A low fill factor is not bloat.** Slack left on purpose is fill factor. Bloat is slack nobody chose.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem (textbook rules)  
> Capacity 4, minimum 2. Root `[40]`, **L1** `[10,20,30]`, **L2** `[40,50]`. Delete **50**, then delete **30** from the *resulting* tree. Show every node after each delete and name the operation used.

> [!check]- Answer & Why  
> **Delete 50:** L2 = `[40]` is an underflow. L1 has 3 keys (> 2), so **borrow** its largest key, 30. L2 = `[30,40]`, L1 = `[10,20]`, and the separator becomes 30, so root `[30]`.
>
> **Delete 30:** L2 = `[40]` is an underflow. L1 `[10,20]` is at the minimum and cannot lend, so **merge**: `[10,20,40]`, which fits (3 ≤ 4). Remove separator 30. The root now has no keys and one child, so the merged leaf **becomes the root** and the tree's height drops by one.
>
> The sibling's key count decides borrow versus merge. Removing the last root separator makes the tree shorter.

> [!question] Novel case (PostgreSQL)  
> A table has 10,000,000 rows with sequential ids and a B-tree index on `id`, built at the default fill factor. Two jobs run separately on copies of it, each followed by cleanup:
>
> - **Job A** deletes the oldest half (ids 1 to 5,000,000).
> - **Job B** deletes every even id.
>
> For each, predict the leaf density of surviving pages, whether pages are released, and whether the file shrinks. Which job would the textbook algorithm have helped most, and what fixes the remaining bloat?

> [!check]- Answer & Why  
> **Job A.** The deleted keys are contiguous, so the leftmost half of the leaves become completely empty. PostgreSQL releases empty pages, so about half the index's pages are freed for reuse. The surviving leaves stay at about 90% density. The file does **not** normally shrink on disk, but later inserts reuse the freed pages, so this bloat is mostly harmless.
>
> **Job B.** Every leaf loses about half its keys, so density drops to about 45%, but **no** page is empty. PostgreSQL releases nothing, and the index keeps roughly its original size for half the live keys.
>
> The textbook merge rule would have helped **Job B**, combining neighbours that fell below half. PostgreSQL leaves that bloat in place. Rebuilding with `REINDEX` restores density. Job A needs no repair unless the file size itself matters.
>
> If you chose "shrinks immediately" for either job, that is the first misconception. If you chose "merged because below half", that is the second.

---

### Retention Anchors

**Decision triggers**

- A non-root leaf drops below the minimum: **underflow**, so repair it.
- Sibling has more than the minimum: **borrow** (update the separator). Sibling is at the minimum: **merge** (remove a separator, and check the parent).
- Delete spread evenly: expect low density with the same page count. Delete a contiguous range: expect whole pages to empty out.

**Invariants**

- Textbook: every non-root page holds at least half its capacity.
- PostgreSQL: a page is released only when completely empty. Freed pages are reused inside the index and the file normally does not shrink.
- A merge fits because $(m-1) + m \le 2m$.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Deleting rows shrinks the index" | A page with fewer keys is still a whole block, and PostgreSQL usually removes entries only at a later cleanup. |
| "All real engines merge below half full" | PostgreSQL does not. InnoDB merges only below a configurable threshold. |
| "Borrow means copying a key from the parent" | Here, a key moves between *leaves* and the parent only changes a separator. |
| "Bloat equals low fill factor" | Fill factor is deliberate slack. Bloat is unplanned waste. |
