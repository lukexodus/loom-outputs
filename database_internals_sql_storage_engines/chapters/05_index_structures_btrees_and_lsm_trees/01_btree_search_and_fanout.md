## B+Tree Search and Fan-Out

### Advance Organizer

**Goal.** You will trace how a database finds one row, or a run of rows, by key. You will also estimate how many pages that takes when there are millions of keys.

**What you need (one-line refreshers):**

- **Slotted page:** a page keeps an array of slots that point to its tuples, so a row can be named by its **record id** `(page, slot)`.
- **Counting pages:** a main measure of a query's work is how many fixed-size pages it touches, either already in shared buffers (hit) or brought in (read).
- **Binary search:** in a sorted list, checking the middle item lets you discard half of what remains.
- **Trees:** you start at the **root** and follow edges to **child** nodes until you reach a **leaf**, which has no children.

**When this applies.** Your query searches on a column that has a B+tree index, using equality (`id = 55`, a **point lookup**) or an interval (`id` from 21 to 47, a **range lookup**).

**Three new ideas:**

1. An **index entry** pairs a key with a record id.
2. **Separator keys** guide the search, and **linked leaves** let it continue sideways.
3. **Fan-out** (children per page) determines **height** (levels in the tree).

> [!question] Entry Prediction  
> A table has 10 million rows in no particular order. A classmate says: "A B-tree is a binary tree. Finding one `id` takes about 24 steps, and each step reads a page."
>
> Before reading on, predict how many pages are really needed to fetch that one row. Is it about 4, about 24, or about 170,000?

> [!check]- Answer & Why  
> **About 4:** typically 3 index pages and 1 table page.
>
> The classmate's mistake is "binary". One index page holds hundreds of sorted keys, so one page read narrows the search to one part out of hundreds, not one half. About 170,000 is roughly what reading the whole table would cost.

### Conceptual Why + Worked Example

#### Step 1: An index entry is a key plus an address

Picture a heap file (the table, in no particular order) holding accounts. An **index** on `id` is a *separate* structure containing one small entry per row:

| Index entry (sorted by key) | Meaning |
| --- | --- |
| `4 → (7,2)` | the row with id 4 is in heap page 7, slot 2 |
| `9 → (2,5)` | the row with id 9 is in heap page 2, slot 5 |
| `13 → (5,1)` | the row with id 13 is in heap page 5, slot 1 |

The keys are in order, but the addresses jump around. The heap itself was **not** re-sorted.

**Misconception to drop: "An index is a sorted copy of the whole table."** The entry has no name, balance or other column. It holds the key and where to find the rest.

#### Step 2: Add signposts when one page is not enough

Millions of entries cannot fit in one page, so they are spread across many **leaf pages**, in key order. To avoid checking the leaves one by one, pages above them act as signposts.

A **separator key** is a boundary value. In this unit the rule is:

- keys **below** the separator are to its left
- keys **equal to or above** it are to its right

A page above the leaves is an **internal page**. It holds separators and child page numbers, but no record ids. Each leaf also stores a link to the next leaf in key order. This arrangement is a **B+tree**.

Real pages hold hundreds of entries. These toy pages hold at most 3, so the whole tree fits in a picture.

```mermaid
flowchart TD
    R["Root<br/>47"]
    I1["Internal I1<br/>17, 31"]
    I2["Internal I2<br/>66, 81"]
    R -->|"below 47"| I1
    R -->|"47 and up"| I2

    L1["L1<br/>4 → (7,2)<br/>9 → (2,5)<br/>13 → (5,1)"]
    L2["L2<br/>17 → (3,4)<br/>21 → (7,1)<br/>25 → (1,3)"]
    L3["L3<br/>31 → (6,2)<br/>38 → (2,1)<br/>42 → (4,4)"]
    L4["L4<br/>47 → (1,1)<br/>55 → (5,3)<br/>60 → (3,1)"]
    L5["L5<br/>66 → (2,2)<br/>70 → (6,4)<br/>74 → (1,4)"]
    L6["L6<br/>81 → (4,2)<br/>88 → (7,3)<br/>95 → (5,2)"]

    I1 -->|"below 17"| L1
    I1 -->|"17 to below 31"| L2
    I1 -->|"31 and up"| L3
    I2 -->|"below 66"| L4
    I2 -->|"66 to below 81"| L5
    I2 -->|"81 and up"| L6

    L1 -.->|next| L2
    L2 -.->|next| L3
    L3 -.->|next| L4
    L4 -.->|next| L5
    L5 -.->|next| L6
```

#### Step 3: Worked point lookup, `id = 55`

| Action | Why |
| --- | --- |
| Read the root. 55 ≥ 47, so go to I2. | Every key under I1 is below 47, so that whole side can be skipped. |
| Read I2. 55 < 66, so go to L4. | The first child of I2 covers keys below 66. |
| Read L4. Binary search finds `55 → (5,3)`. | Entries within a page are kept in key order. |
| Read heap page 5 and follow slot 3. | The index gave only the address. The row's columns are in the heap. |

**Total: 3 index pages + 1 heap page = 4 pages.**

This connects to the slotted page. An index page is also a slotted page, and its slot array is kept in key order so binary search works. A heap tuple can move *within* its page while keeping the same slot number, so its index entry stays valid.

#### Step 4: Worked range lookup, `21 ≤ id ≤ 47`

| Action | Why |
| --- | --- |
| Descend: root → I1 → L2. | Search for the **lower** end, 21, to find the starting place. |
| In L2, take 21 and 25. | Start at the first key that is at least 21. |
| Follow the link to L3. Take 31, 38, 42. | The next keys are in the next leaf, so there is no need to go back to the root. |
| Follow the link to L4. Take 47. | 47 is included. |
| See 55 and stop. | Keys are sorted, so nothing later can be 47 or less. |

The index work is **5 pages**: root, I1, L2, L3 and L4.

The six matching record ids are on heap pages 7, 1, 6, 2, 4 and 1. That is **6 heap visits to 5 different pages**. The second visit to page 1 will probably find it already in shared buffers.

The index finds *locations*. Fetching the rows is extra work.

#### Step 5: Fan-out, from bytes to a number

**Fan-out** is the number of children an internal page has. It is large because entries are small.

Take PostgreSQL with an 8 KiB page and a `bigint` (8-byte) key:

- **Space for entries:** $8192 - 24 - 16 = 8152$ bytes. The 24 bytes are the page header, and the 16 are B-tree bookkeeping at the end of the page, including the sibling links.
- **Cost per entry:** 8 bytes of entry header (which holds the address) + 8 bytes of key + 4 bytes of slot = 20 bytes.
- **Entries in a full page:** $8152 / 20 = 407.6$, so about 407.

Internal entries are about the same size, with a child page number in place of a record id. Real pages usually have some spare room, so we will estimate with **300**.

#### Step 6: Worked height estimate for 10 million keys

**Height** here means the number of pages on the path from root to leaf, counting both.

Let each leaf hold 300 entries and each internal page have 300 children. Each added level multiplies the capacity by 300:

| Height | Keys the tree can reach | At least 10,000,000? |
| --- | --- | --- |
| 1 (a single leaf) | $300$ | No |
| 2 | $300 \times 300 = 90{,}000$ | No |
| 3 | $90{,}000 \times 300 = 27{,}000{,}000$ | **Yes** |

So the height is **3**, and a point lookup reads $3 + 1 = 4$ pages.

**Check from the bottom up,** always rounding up because part of a page still needs a page:

- Leaves: $10{,}000{,}000 / 300$ rounds up to $33{,}334$.
- Level above: $33{,}334 / 300$ rounds up to $112$.
- Root: $112$ children fit in $1$ page.

The top two levels total 113 pages, or 904 KiB. They are used by many searches, so they are likely to stay in shared buffers.

**Misconception to drop: "A B-tree is a binary tree."** A balanced binary tree with one key per node needs 24 levels for 10 million keys, because $2^{23}$ is too small and $2^{24} = 16{,}777{,}216$. The B in B-tree does not mean "binary".

Binary search still happens *inside* each page, taking at most 9 comparisons for 300 keys. Those comparisons happen in memory and are cheap next to fetching a page from storage.

#### Step 7: Run it yourself

Use your disposable database. `generate_series` produces the numbers 1 to 1,000,000 as rows, and `repeat` makes a 100-character filler string.

```sql
DROP TABLE IF EXISTS account;
CREATE TABLE account (id bigint, note text);

INSERT INTO account
SELECT g, repeat('x', 100)
FROM generate_series(1, 1000000) AS g;

-- A primary key makes PostgreSQL build a B-tree index
ALTER TABLE account ADD PRIMARY KEY (id);
ANALYZE account;

SELECT pg_size_pretty(pg_relation_size('account'))      AS table_size,
       pg_size_pretty(pg_relation_size('account_pkey')) AS index_size;

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM account WHERE id = 500000;

-- BETWEEN includes both ends
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM account WHERE id BETWEEN 500000 AND 500999;
```

What to look for, assuming default 8 KiB pages (details can vary by version and setup):

- **Sizes:** the table is about 135 MB and the index about 21 MB. The index is much smaller than a copy of the table would be.
- **Point lookup:** an `Index Scan` node (a search through the index, then the heap) with `shared hit` plus `read` equal to about 4.
- **Range lookup:** about two dozen buffers for 1,000 rows, most of them heap pages. We inserted rows in `id` order, so neighboring ids share heap pages. The index itself does not guarantee that.

PostgreSQL calls this index type `btree`. Its record ids are in the leaves, as in the B+tree described here.

### Faded Example

#### Part A: Trace `38 ≤ id ≤ 70` on the toy tree

> [!question] Fill the blanks
>
> 1. **Root:** search for the lower end, 38. Since 38 < 47, go to I1. *(done for you)*
> 2. **I1:** go to leaf ______.
> 3. **Leaves visited, in order:** ______.
> 4. **Matching keys:** ______. You stop when you see ______.
> 5. **Index pages read:** ______.
> 6. **Heap visits:** ______, to ______ different pages.

> [!check]- Answer & Why  
> 2. **L3**, because 38 ≥ 31.  
> 3. **L3 → L4 → L5**, following the leaf links.  
> 4. **38, 42, 47, 55, 60, 66, 70.** You stop at **74**, the first key above 70.  
> 5. **5 pages:** root, I1, L3, L4, L5. I2 is never read, because the leaf links carry you across.  
> 6. **7 visits to 6 different pages.** The heap pages in key order are 2, 4, 1, 5, 3, 2, 6, so page 2 appears twice.

#### Part B: A wider key

> [!question] Fill the blanks  
> A table has 50 million rows. The key is 32 bytes, the entry header is 8 bytes and the slot is 4 bytes.
>
> 1. **Bytes per entry:** $32 + 8 + 4 = 44$. *(done for you)*
> 2. **Entries in a full page:** $8152 / 44$, rounded down = ______.
> 3. Allow spare room and estimate with **150**. Capacity at heights 1, 2, 3, 4: 150, ______, ______, ______.
> 4. **Height:** ______.
> 5. **Pages for a point lookup:** ______.

> [!check]- Answer & Why  
> 2. **185.** Round down because a partial entry cannot be stored.  
> 3. **22,500**, then **3,375,000**, then **506,250,000**.  
> 4. **4**, since height 3 cannot reach 50 million and height 4 can.  
> 5. **5:** four index pages and one heap page.
>
> Wider keys mean fewer entries per page. That lowers fan-out and can add a level.

### Boundary Conditions & Failure Modes

| Situation | What changes | Why |
| --- | --- | --- |
| Key is absent | You still descend to the one leaf where it would be, then return no row. | Sorted order shows where it *would* have been. No heap visit is needed. |
| Many rows share a key | A "point" lookup acts like a short range and may cross several leaves. | There is one record id to find for each matching row. |
| Range returns many rows | Height is only the starting cost. | Each further leaf and the needed heap pages add work. |
| Search is on another column, such as `note` | The `id` index cannot guide you to matches. | Its separators say nothing about `note`. |
| Table fits in one page | Reading the table directly can touch fewer pages. | An index path needs an index page *and* a heap page. |

**Where the estimate is rough.** It assumes similar key sizes, one entry per row and a typical number of entries per page. Actual occupancy varies, and PostgreSQL can store repeated keys more compactly. Treat the result as an estimate and measure the real index.

**Where the toy rule is simplified.** "Below goes left, equal or above goes right" assumes each key appears once. With duplicates, equal keys can sit on both sides of a boundary, so an engine needs a tie-breaking rule. PostgreSQL uses the record id as the tie-breaker, and its exact boundary convention differs from our toy one.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem 1: Trace  
> A tree has a root with separators **30** and **60**, and three linked leaves:
>
> - **A:** `5→(3,1)`, `12→(1,2)`, `22→(3,4)`
> - **B:** `30→(2,1)`, `41→(1,1)`, `53→(3,2)`
> - **C:** `60→(2,3)`, `72→(1,4)`, `90→(2,2)`
>
> For each search, give the index pages read and the heap work:
>
> 1. `id = 60`
> 2. `12 ≤ id ≤ 41`
> 3. `id = 45`

> [!check]- Answer & Why
>
> 1. **Root → C.** A key equal to a separator goes right. The entry is `(2,3)`, so the cost is 2 index pages + 1 heap page.
> 2. **Root → A → B.** Take 12 and 22, follow the link, take 30 and 41, and stop at 53. That is 3 index pages. The heap pages in key order are 1, 3, 2, 1: **4 visits to 3 different pages**.
> 3. **Root → B.** 45 is between 41 and 53 and is not present. That is 2 index pages and **no heap visit**.

> [!question] Problem 2: Estimate  
> A table has **200 million** rows. Assume 200 entries per leaf, fan-out 200 and 8 KiB pages.
>
> 1. What is the height?
> 2. How many pages does a point lookup touch?
> 3. About how much memory would hold every index level *except* the leaves?

> [!check]- Answer & Why
>
> 1. **4.** Capacity goes 200, 40,000, 8,000,000, 1,600,000,000.
> 2. **5:** four index pages and one heap page.
> 3. Count upward: 1,000,000 leaves, then 5,000 pages, 25 pages and 1 root. The non-leaf levels total $5{,}026 \times 8 = 40{,}208$ KiB, **about 39 MiB**.
>
> A very large number of rows still gives a short tree, and the upper levels are small compared with the leaf level.

> [!question] Transfer: Judge a claim  
> A report runs `SELECT *` for a range of ids matching **200,000 rows**. The index has height 3, about 300 entries per leaf, and the heap holds 58 rows per page.
>
> A teammate says: "Height is 3, so this query reads only about 4 pages." Correct the claim with a minimum page estimate.

> [!check]- Answer & Why  
> The "4 pages" figure is for finding **one** row. Here:
>
> - **Upper index pages:** 2.
> - **Leaf pages:** $200{,}000 / 300$, rounded up, is at least **667**.
> - **Heap pages:** $200{,}000 / 58$, rounded up, is at least **3,449**, and only if the matching rows are packed together.
>
> The minimum is about **4,118 pages**. If the rows are spread through the heap, the query can need many more, with up to one heap visit per row. Height describes the descent to the start of the range, not the cost of collecting everything in it.

### Retention Anchors

**Decision triggers**

- **One key:** descend, search the leaf, visit the heap.
- **A range:** descend to the lower end, walk the linked leaves, stop past the upper end.
- **A height question:** multiply by the fan-out until the capacity reaches the key count.

**Invariants**

- Leaf entries are in key order. The heap need not be.
- Record ids are in the leaves, and separators only guide the search.
- Unique-key point lookup, when the row exists: about **height + 1** page accesses.
- Capacity estimate: $\text{entries per leaf} \times \text{fan-out}^{\,\text{height}-1}$.

**Error traps**

- "B-tree means two children." A page can have hundreds.
- "An index is a sorted copy of the table." It holds keys and locations.
- "A short tree means a cheap query." Returning many rows still costs many pages.
- "Fetching the row is free once the index finds it." Count the heap visit.

**Next:** so far the tree has stood still. The next unit shows how it takes in new keys while staying ordered and searchable.
