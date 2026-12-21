## Chapter 4 Synthesis: Pages, Heap Files and the Buffer Pool

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Column types, order, NULLs"] --> B["Row size in bytes"]
    T["Oversized value"] --> U["TOAST: compress or move out of line"]
    U --> B
    U -->|"moved value is needed"| V["Extra page accesses"]

    B --> C["Rows per 8 KB page"]
    C --> D["Pages in the heap file"]

    E["Slotted page: slot points to tuple"] --> F["Tuples can move, record id stays"]
    F --> G["Holes can be compacted and reused"]
    G --> H["Free space map records approximate room"]
    H --> I["New row goes wherever it fits"]
    I --> J["Heap has no guaranteed order"]

    D --> K["Full Seq Scan visits every page"]
    J -->|"no lookup structure"| K
    K --> L["Page requested from buffer pool"]
    V --> L

    L -->|"found"| M["hit"]
    L -->|"not found"| N["read: from OS cache or drive"]
    N -->|"pool full"| O["Clock-sweep picks a victim"]
    O -->|"victim is dirty"| P["write before reuse"]
    Q["Insert, update, delete, compaction"] --> R["Page marked dirty"]
    R --> P
```

The chain to remember is **bytes per row → rows per page → pages → buffer accesses**.

### Side-by-Side Discrimination Table

| Confusable pair | First idea | Second idea | Failure if you mix them up |
| --- | --- | --- | --- |
| NULL vs. empty string | NULL: 0 data bytes, tracked in the bitmap | `''` as `text`: a real value taking 1 byte | Wrong row size |
| Padding vs. slot | Padding: inside the row, for alignment | Slot: 4 bytes in the page's slot array | Too many rows per page predicted |
| Slot number vs. byte offset | Slot number: stable name within a page | Offset: current position, can change | Thinking compaction breaks record ids |
| Gap vs. reclaimable space | Gap: `upper − lower`, usable now | Gap plus holes: usable after compaction | Rejecting a row that could fit |
| Compaction vs. file shrinking | Compaction: moves tuples within one page | Shrinking: removes pages from the file | Expecting `DELETE` to free disk space |
| Free space map vs. index | Map: "which page may have room?" | Index: "where are the matching rows?" | Expecting the map to speed up a `WHERE` |
| Compression vs. out-of-line storage | Compressed: fewer bytes, may stay in the row | Out of line: chunks elsewhere, pointer in the row | Assuming every large value costs extra pages |
| Pin vs. use count | Pin: in use now, cannot be evicted | Use count: recent popularity, wears down | Picking the wrong victim frame |
| `write()` vs. durable | `write()`: page handed to the OS | Durable: safely on the drive | Assuming a finished statement synced its data pages |
| `hit` vs. `read` | `hit`: found in the buffer pool | `read`: brought into the pool | Treating every `read` as a drive access |
| `WHERE` vs. `LIMIT` | `WHERE`: discards rows after examining them | `LIMIT`: may stop the scan early | Expecting a selective filter to skip pages |
| Heap order vs. `ORDER BY` | Heap: rows sit wherever they fit | `ORDER BY`: guarantees result order | Results that change order unexpectedly |

### Interleaved Practice Set

Assume PostgreSQL on a typical 64-bit build. Try each problem before opening the answer.

> [!question] Problem 1: The reordered table  
> `events(flag boolean, user_id bigint, kind smallint, created timestamptz)` holds 1,000,000 rows with no NULLs, freshly loaded.
>
> 1. How many heap pages does it need?
> 2. How many pages if the order is `user_id, created, kind, flag`?
> 3. In the original table, does `SELECT user_id FROM events` read fewer pages than `SELECT *`?

> [!check]- Answer & Why  
> **Original order**
>
> - Header 24, `flag` ends at 25, 7 bytes of padding, `user_id` ends at 40.
> - `kind` ends at 42, 6 bytes of padding, `created` ends at 56.
> - With the slot: 56 + 4 = 60 bytes. 8168 ÷ 60 gives **136** rows per page.
> - 1,000,000 ÷ 136, rounded up, is **7,353 pages**.
>
> **New order**
>
> - 24 + 8 + 8 + 2 + 1 = 43, rounded up to 48. With the slot: 52.
> - 8168 ÷ 52 gives **157** rows per page.
> - 1,000,000 ÷ 157, rounded up, is **6,370 pages**.
>
> The new order saves 983 pages, about 13%.
>
> **Selecting one column:** no saving. A Seq Scan must fetch each whole heap page to get at any column in it.

> [!question] Problem 2: The crowded page  
> A page has 100 slots, `lower = 424` and `upper = 480`. It has two reclaimable 80-byte holes, and their slots (7 and 40) are free for reuse. The page is already in the buffer pool. You insert a 128-byte row (already rounded).
>
> 1. Does it fit, and what must happen?
> 2. What are `lower` and `upper` afterwards?
> 3. Does the record id `(page, 12)` still work?
> 4. When the statement finishes, is the changed page definitely on the drive?

> [!check]- Answer & Why
>
> 1. The gap is 480 − 424 = 56 bytes, which is too small. Gap plus holes is 56 + 160 = **216 bytes**, so the page is compacted and the row fits.
> 2. Compaction raises `upper` to 640. The new row lowers it to **512**. `lower` stays **424** because a free slot is reused, so no new 4-byte slot is needed. The remaining gap is 88 bytes.
> 3. **Yes.** The tuple may have moved, but slot 12 keeps its number and its offset is updated.
> 4. **No.** The frame is now dirty. Finishing the statement does not by itself write or sync the data page.

> [!question] Problem 3: The heavy column  
> `articles(id bigint, title text, body text)` has 10,000 rows. Each title is 40 bytes of text. Each body is stored out of line, leaving an 18-byte pointer that needs no padding. There are no NULLs.
>
> 1. How many heap pages are there?
> 2. For `SELECT id, title FROM articles`, what is `hit + read`?
> 3. How does that change for `SELECT id, title FROM articles WHERE body LIKE '%replica%'`?

> [!check]- Answer & Why
>
> 1. Row: 24 + 8 + 41 + 18 = 91, rounded up to 96. With the slot: 100. That gives 81 rows per page and **124 pages**.
> 2. **124**, for a complete, non-parallel Seq Scan. A rerun may turn `read` into `hit`, but the total stays the same.
> 3. It becomes **more than 124**. To test the filter, the database must fetch each body from the side table, which costs extra page accesses. The heap itself is still 124 pages, even if very few rows match.
>
> **A related trap:** merely selecting `body` under `EXPLAIN ANALYZE` may not show those extra accesses, because the output values are not fully prepared for sending. PostgreSQL 17 added a `SERIALIZE` option for this. Check the documentation for your version.

> [!question] Problem 4: A promising page  
> An insert needs 100 bytes (a 96-byte row plus a new slot). The free space map suggests page E, which is not in the pool. The pool has four frames, all full, and the clock hand is at F0.
>
| Frame | Page | Pin | Use count | Dirty |
| --- | --- | --- | --- | --- |
| F0 | A | 0 | 2 | no |
| F1 | B | 1 | 0 | yes |
| F2 | C | 0 | 1 | yes |
| F3 | D | 0 | 1 | no |
>
> 1. Which page is evicted, and what must happen first?
> 2. Page E arrives with `lower = 200`, `upper = 288` and no holes. Does the row go there?

> [!check]- Answer & Why
>
> 1. The sweep runs like this:
>    - F0 drops from 2 to 1.
>    - F1 is pinned, so it is skipped.
>    - F2 drops from 1 to 0, and F3 does the same.
>    - F0 drops from 1 to 0, and F1 is skipped again.
>    - F2 is unpinned at zero, so **page C is evicted**.
>
>    C is dirty, so it must be written out with `write()` before the frame is reused.
> 2. **No.** The gap is 88 bytes and the row needs 100. The free space map is only an approximate hint, so the database checks the real page and then looks elsewhere or adds a new page.

### Novel Transfer Challenge

> [!question] The cleanup that made a query worse  
> A cold-storage company logs temperature readings in time order. The table has 800,000 rows, 81 per page, and has never had updates or deletes.
>
> This query was quick, because sensor 7 produces about 1 in every 100 readings, spread evenly:
>
> 
>
```sql
SELECT * FROM readings WHERE sensor_id = 7 LIMIT 50;
```
>
> Someone deletes the oldest 720,000 rows, and `VACUUM` runs. Assume the Seq Scan starts at the first page and no other rows arrive.
>
> 1. How big is the heap now?
> 2. Roughly how many pages did the query access before, and how many now?
> 3. Will `Rows Removed by Filter` reveal the deleted rows?
> 4. What happens to the file as new readings arrive?

> [!check]- Answer & Why
>
> 1. It was 800,000 ÷ 81, rounded up, which is **9,877 pages**. It is **still 9,877 pages**. The emptied pages are at the start of the file, and the live rows at the end prevent `VACUUM` from cutting the file shorter.
> 2. **Before:** 50 matches need about 5,000 rows, or about **62 pages**. **Now:** the scan first passes 8,888 completely empty pages, then needs about 62 more, for roughly **8,950 pages**. `LIMIT` can only stop once it has found enough rows.
> 3. **No.** That figure counts rows that were examined and failed the filter. Deleted rows are not among them, so the clearest clue is the buffer count, which is very large for so few rows.
> 4. The free space map can direct new rows into the emptied early pages, so the file may not grow for a long time. New readings could then sit physically before older ones. Use `ORDER BY` if you need time order.
>
> **Possible fix:** `VACUUM FULL` rewrites the table compactly, but it blocks reads and writes while it runs. An index on `sensor_id`, the subject of the next chapter, can also help the query avoid the empty pages.
