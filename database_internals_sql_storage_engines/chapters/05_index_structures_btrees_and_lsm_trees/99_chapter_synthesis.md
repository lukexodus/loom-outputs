## Chapter 5 Synthesis: Index Structures: B+Trees and LSM Trees

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Data lives in pages: reading and writing them costs I/O"]
    A --> B["B+Tree: change sorted pages in place"]
    A --> L["LSM: log and memtable, never edit a data file"]

    subgraph BT["B+Tree side"]
        C["High fan-out gives a short tree"]
        D["Descend for a key, walk linked leaves for a range"]
        E["Inserts split pages, deletes underflow or empty them"]
        F["Slack and bloat: more space, more pages"]
        G["Key order decides which block is walked"]
        H["INCLUDE, partial and expression indexes cut work"]
        I["Planner picks Index, Bitmap or Seq Scan"]
        C --> D --> G --> H --> I
        E --> F
    end

    subgraph LS["LSM side"]
        M["Flushes create immutable SSTables"]
        N["One key in several places: newest wins"]
        O["Bloom filters and sparse indexes limit point reads"]
        P["Compaction: tiered or leveled"]
        M --> N --> O
        M --> P
        P -->|"fewer runs, less old data"| N
    end

    B --> C
    B --> E
    L --> M
    Q["Amplification: write, read, space"]
    B -->|"small change, whole page written"| Q
    F --> Q
    I --> Q
    O --> Q
    P -->|"rewrites bytes"| Q
    Q --> R["Choose by workload, then measure"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First one | Second one | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| Leaf split vs internal split | Leaf: **copy** the separator up | Internal: **move** the middle key up | A lost entry, or a separator with no matching child |
| Borrow vs merge | Sibling is above the minimum: borrow and update the separator | Sibling is at the minimum: merge and remove a separator | An underfull sibling, or a parent you forgot to check |
| Fill factor vs bloat | Deliberate room for future changes | Unplanned wasted space | "Fixing" slack that was there on purpose |
| Key column vs `INCLUDE` column | Key: orders and narrows the search | Included: only carries a value | Expecting an included column to narrow a range |
| Partial vs expression index | Partial: stores only **some rows** | Expression: sorts by a **computed value** | An index the query cannot use |
| Index Scan vs Bitmap Heap Scan vs Seq Scan | Index: few or tightly packed matches | Bitmap: many scattered matches. Seq: nearly all pages needed | Assuming "uses an index" means "fast" |
| Index Only Scan vs zero heap visits | The plan *may* skip the heap | Skipping requires all-visible heap pages | Promising a page count the visibility map cannot deliver |
| Flush vs compaction | Flush: memtable becomes a new SSTable | Compaction: SSTables are merged into new ones | Believing a flush removes old versions in older files |
| Bloom filter vs sparse index | Filter: "can I skip this file?" | Sparse index: "which block do I read?" | Expecting either one to prove the key exists |
| Point read vs range read (LSM) | Point: stop at the newest entry found | Range: merge every overlapping source | Using Bloom filters to skip files in a range scan |
| Tiered vs leveled | Tiered: usually less rewriting, more runs | Leveled: usually fewer runs, more rewriting | Tuning for writes and being surprised by reads or space |

### Interleaved Practice Set

> [!question] Problem 1: The newest ten orders  
> `orders` has 2,000,000 rows. A B+Tree on `(customer_id, created_at)` holds 200 entries per leaf, with fan-out 200. Assume full pages.
>
> 
>
```sql
SELECT created_at, total FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC LIMIT 10;
```
>
> 1. How tall is the tree?
> 2. If the 10 entries sit on one leaf, how many index and heap page accesses might this take?
> 3. What could `INCLUDE (total)` change?
> 4. Why would `(created_at, customer_id)` be a worse choice for this query?

> [!check]- Answer & Why
>
> 1. **Height 3.** Height 2 holds $200 \times 200 = 40{,}000$ entries. Height 3 holds $8{,}000{,}000$.
> 2. **At most about 13:** 3 index pages, then up to 10 heap fetches. Fixing `customer_id` leaves one block already sorted by `created_at`, so the engine reads it backwards and stops after 10. There is no sort step.
> 3. All needed values are now in the index, so an Index Only Scan is possible. With all 10 heap pages marked all-visible, the cost is about **3 page accesses** (not counting visibility map reads). Otherwise, heap checks remain.
> 4. Customer 42's entries would be scattered through time order. The engine would walk past other customers' entries until it found 10 matches, possibly a very long walk.

> [!question] Problem 2: Where is the truth?  
> An LSM store holds the following, with `⌫` meaning tombstone. There are no live snapshots.
>
| Source (newest first) | Contents |
| --- | --- |
| memtable | `b=2`, `d=⌫` |
| S3 | `c=⌫`, `e=50` |
| S2 | `a=10`, `d=4` |
| S1 (oldest) | `a=1`, `c=3`, `e=5` |
>
> 1. What do `get(a)`, `get(c)` and `get(d)` return?
> 2. What does a range read from `a` to `e` return?
> 3. A compaction merges **only S2 and S3**. What must the output contain?
> 4. The delete of `d` was acknowledged before its log record was synced. Power fails. What could `get(d)` return after recovery?

> [!check]- Answer & Why
>
> 1. `a` is **10** (found in S2, so S1 is never consulted). `c` is **not found** (tombstone in S3). `d` is **not found** (tombstone in the memtable, so no file is read).
> 2. **`a=10`, `b=2`, `e=50`.** Every source is merged, the newest entry wins, and tombstones hide `c` and `d`.
> 3. **`a=10`, `c=⌫`, `d=4`, `e=50`.** The `c` tombstone must stay because S1, outside the merge, still holds `c=3`. `d=4` stays in this output because the memtable is not an input. The newer tombstone still hides it.
> 4. **It could return 4.** An unsynced log record is not guaranteed to survive a power cut. If it is lost, the delete is lost and the older value shows again.

> [!question] Problem 3: One insert, one delete  
> A B+Tree leaf holds at most 4 keys, and a non-root leaf needs at least 2. On a split, the left leaf keeps the first 2 keys. The root is `[40]`, with leaves `[10,20,25,30]` and `[40,50]`.
>
> 1. Insert 27, then delete 10. Draw the result using textbook rules.
> 2. A page is 8,000 bytes and the inserted entry is 100 bytes. The split writes two leaves and the parent. What is the write amplification for that insert, counting these pages only?
> 3. Would PostgreSQL necessarily borrow after the delete?

> [!check]- Answer & Why
>
> 1. The insert splits the left leaf into `[10,20]` and `[25,27,30]`, and **copies** 25 up, giving root `[25,40]`. Deleting 10 leaves `[20]`, which underflows. The right sibling has a spare key, so borrow 25. The result is root **`[27,40]`** with leaves **`[20,25] → [27,30] → [40,50]`**. Height is unchanged.
> 2. $3 \times 8{,}000 / 100 = \mathbf{240}$. Without a split it would be $8{,}000 / 100 = 80$. If 10 such changes shared one page write, it would fall to 8.
> 3. **No.** PostgreSQL does not merge or borrow just because a page is below half full. It releases a page only when the page is completely empty.

> [!question] Problem 4: One table, three plans  
> `jobs` has 1,000,000 rows on 10,000 heap pages (100 rows per page). `pending` rows are 0.5% of the table and `failed` rows are 5%. `status` has a plain B-tree index.
>
> 1. If matches are scattered randomly, about what share of pages holds at least one `pending` row? One `failed` row?
> 2. Which access path would you expect to be attractive for each?
> 3. How would your answer for `pending` change if those rows were packed together?
> 4. Design an index for `WHERE status = 'pending' ORDER BY created_at LIMIT 20`.

> [!check]- Answer & Why
>
> 1. `pending`: $1 - 0.995^{100} \approx$ **39%**, about 3,900 pages. `failed`: $1 - 0.95^{100} \approx$ **99%**.
> 2. `pending`: a **Bitmap Heap Scan** is a likely choice, because it visits each needed page once, in page order. `failed`: a **Seq Scan** is likely, because nearly every page is needed anyway. Confirm with `EXPLAIN ANALYZE`.
> 3. The 5,000 rows could fit on about **50 pages**, so a plain Index Scan becomes much more competitive.
> 4. `CREATE INDEX ON jobs (created_at) WHERE status = 'pending';` It stores only the rows wanted, already in the output order, so the scan can stop after 20. It cannot serve a query for `failed` rows.

### Novel Transfer Challenge

> [!question] The parcel locker network  
> A company runs thousands of parcel lockers. Its system must:
>
> - record 20,000 door and sensor events per second
> - show the latest 50 events for one locker on a dashboard
> - delete events older than 90 days
> - check whether a one-time pickup code was already used (usually it was not)
>
> A teammate says: "Writes are heavy, so use an LSM tree. It's simply faster."
>
> Evaluate the claim. Propose a key design for events, explain how the reads and deletes behave, name the durability rule for pickup codes, and say what would change your choice.

> [!check]- Answer & Why  
> **The claim is too broad.** Heavy writes make an LSM tree a strong candidate, but "faster" depends on the operation, cache, compaction policy and hardware.
>
> **Event key:** `(locker_id, event_time)`, with something like a sequence number added if two events can share a time. One locker's events then sit together *within each sorted source*.
>
> **Latest 50:** this is a range read. Merge the memtable and overlapping SSTables from the newest end of that locker's range, and stop after 50 live results. Plain Bloom filters do not help here. More runs mean more places to read.
>
> **Pickup code lookup:** this is a point lookup that usually misses. Bloom filters skip most files, but each false alarm still costs a block read, and more runs mean more checks.
>
> **Deletion:** old events become tombstones. Space can *rise* first, and it is reclaimed only when compaction can safely drop both the data and the tombstones.
>
> **Compaction:** tiered usually lowers rewriting. Leveled usually helps the dashboard and space use. Test both against a realistic mix of writes, reads and deletes.
>
> **Durability:** say "code accepted" only after the log record marking it used is synced. Otherwise a power cut could make the code usable again. Also, "check then mark used" must be **atomic**, or two requests could both accept it. Neither tree structure provides that by being sorted.
>
> **What could flip the choice:** a B+Tree becomes attractive if measurements show it keeps up with the write rate and dashboard or range-read latency matters most. It could also serve pickup codes while an LSM tree holds events. That split adds a second system to operate, so it needs a measured reason.
