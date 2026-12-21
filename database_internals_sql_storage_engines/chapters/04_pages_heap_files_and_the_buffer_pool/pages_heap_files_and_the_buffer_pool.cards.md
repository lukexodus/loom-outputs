---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch04]
status: draft
---

Q: [Pages / Row bytes, PostgreSQL 64-bit] A row is `(a boolean, b bigint, c int)` with no NULLs. How many padding bytes come before `b`?
A: 7
Extra: `a` ends at data offset 1, and `b` must start on a multiple of 8.

---

Q: [Pages / Row bytes, PostgreSQL 64-bit] A NULL-free row is reordered from `(boolean, bigint, int)` to `(bigint, int, boolean)`. What happens to its size after rounding up to 8, excluding the slot?
A: It falls from 48 to 40 bytes.
Extra: Before rounding it falls from 44 to 37, because placing wide types first removes the internal padding.

---

Q: [Pages / NULL bitmap, PostgreSQL 64-bit] Why can a row with a NULL have a 24-byte header in an 8-column table but a 32-byte header in a 9-column table?
A: The ninth column needs a second bitmap byte, which pushes the header past 24 bytes and into the next 8-byte boundary.
Extra: $H = \text{roundup}_8(23 + \lceil n/8 \rceil)$ applies only when the row contains a NULL.

---

Q: [Pages / NULLs and padding] In `(a bigint, b boolean, c bigint)`, how many row bytes are saved when only `b` is NULL instead of present?
A: 8 bytes
Extra: This removes 1 data byte and the 7 padding bytes before `c`; the bitmap fits in the 24-byte header.

---

Q: [Pages / Short values, PostgreSQL] How many bytes, including any alignment padding, does the short `text` value `'cat'` take when stored inline?
A: 4 bytes
Extra: It has a 1-byte length header and no alignment; this short form covers up to 126 data bytes.

---

Q: [Pages / Engine boundary] Why should PostgreSQL row-byte calculations not be applied to SQLite?
A: SQLite uses a different record format, with variable-width integers and no alignment padding.
Extra: Row layout is an engine design choice, not something SQL specifies.

---

Q: [Slotted page / Free space, PostgreSQL] A page has a 104-byte gap between `lower` and `upper`. Can it take a 104-byte row when there is no reusable slot?
A: No, it needs 108 bytes.
Extra: A new slot costs 4 bytes in addition to the row.

---

Q: [Slotted page / Compaction] A new row and its slot need 124 bytes, the gap is 64 bytes, and dead-row holes that can be reclaimed total 200 bytes. What should happen?
A: Compact the page, then insert the row.
Extra: Compaction merges the holes into the gap, so room that was fragmented becomes usable.

---

Q: [Slotted page / Record ids] Why can compaction move a tuple without changing its `(page, slot)` record id?
A: The id names the slot, and only the offset stored in that slot is rewritten.
Extra: This indirection lets references survive movement within a page.

---

Q: [Slotted page / Slot vs address] What is the difference between a slot number and a byte offset?
A: A slot number selects an entry in the slot array, while the byte offset stored there says where the tuple currently is.
Extra: "Slot 3" does not imply any fixed byte position for the row.

---

Q: [Slotted page / Slot reuse] Why is a saved record id unsafe as a long-term name for a row?
A: The row can get a new location, and its old slot can later be reused by a different row.
Extra: In PostgreSQL, an `UPDATE` or `VACUUM FULL` changes a row's `ctid`, so use a key for lasting identity.

---

Q: [Slotted page / Delete] Why does deleting one row not immediately shrink a PostgreSQL table file?
A: The delete only marks the old row as deleted; its bytes and page remain in the file.
Extra: PostgreSQL stamps the tuple header first, and pruning or `VACUUM` later reclaims the space and updates the slot.

---

Q: [Heap files / Ordering] Does a primary key keep rows in a PostgreSQL heap sorted by that key?
A: No, heap rows have no required order.
Extra: A key identifies rows; use `ORDER BY` when result order matters.

---

Q: [Heap files / Engine boundary] How does InnoDB's row placement differ from the PostgreSQL heap?
A: InnoDB keeps rows in the primary key's B+tree, while PostgreSQL keeps them in an unordered heap.
Extra: Claims about where an inserted row goes must name the storage engine.

---

Q: [Heap files / Searching] Why must a heap search by an unindexed column examine every page to find all matches?
A: Neither the row order nor a lookup structure says which pages can be skipped.
Extra: A search that needs only one match may stop early.

---

Q: [Heap files / Free space map] Why must an insert still check the actual page suggested by the free space map?
A: The map holds rounded, approximate information about free room.
Extra: It is a hint for finding candidate pages, not an exact account of their bytes.

---

Q: [Oversized values / TOAST] Why must PostgreSQL compress or move some very wide values?
A: A heap row cannot span multiple pages.
Extra: TOAST can compress a value or split it into chunks in a side table and leave a pointer in the row.

---

Q: [Oversized values / Deferred fetch] A table stores large article bodies out of line. Why can `SELECT id` do less TOAST work than `SELECT id, body` when the client receives the rows?
A: `SELECT id` never needs to fetch the body chunks.
Extra: Both queries may still read the same number of main heap pages.

---

Q: [Buffer pool / Page vs frame] What is the difference between a page and a buffer frame?
A: A page is a block of data, and a frame is a memory slot that holds one page.
Extra: A frame can hold different pages over time.

---

Q: [Buffer pool / Pin vs dirty] What different restrictions do "pinned" and "dirty" place on reusing a frame?
A: A pinned frame cannot be reused yet, while a dirty frame can be reused only after its page is written out.
Extra: Pinned means in use; dirty means changed since the last write.

---

Q: [Buffer pool / Clock-sweep] The hand meets A (pinned, count 0), then B (unpinned, count 2), then C (unpinned, count 0). Which frame is the victim?
A: C
Extra: A is skipped because it is pinned, and B survives with its count lowered to 1.

---

Q: [Buffer pool / Eviction] Why does repeated use make a page less likely to be evicted by clock-sweep?
A: It raises the frame's use count, so the hand must pass more times before the count reaches zero.
Extra: The count is capped, so past popularity cannot protect a page indefinitely.

---

Q: [Buffer pool / Deferred writes] Why can delaying a dirty page write reduce I/O?
A: Several changes to the page can be covered by one later page write.
Extra: This saves data-page writes; it does not by itself describe how commits are made durable.

---

Q: [Buffer pool / Durability boundary] An `UPDATE` has finished. Can you conclude that its changed data page is on the drive?
A: No, the page may still be dirty in the buffer pool.
Extra: Even `write()` can leave data in the OS cache until it is synced.

---

Q: [Buffer pool / Cache layers] Does a PostgreSQL buffer miss prove that the drive was read?
A: No, the operating system cache may supply the page.
Extra: `read` in `BUFFERS` means the page was not found in PostgreSQL's buffers.

---

Q: [Buffer pool / Scan ring] Why does PostgreSQL use a small ring of buffers for a large sequential scan?
A: It limits how many other useful pages the scan pushes out of the buffer pool.
Extra: A large one-pass read should not be treated like a frequently reused working set.

---

Q: [Counting pages / Rows per page] A row is 44 bytes including its header. How many such rows fit in an empty PostgreSQL heap page?
A: 157
Extra: Round 44 up to 48, add a 4-byte slot, then take $\lfloor 8168/52 \rfloor$.

---

Q: [Counting pages / Table size] A freshly loaded table has 10,000 rows at 157 rows per page. How many heap pages should you estimate?
A: 64
Extra: Round up because a partly filled last page is still a whole page.

---

Q: [EXPLAIN / Page invariant] A complete, non-parallel Seq Scan of a 124-page table reports `shared hit=100` and fetches no out-of-line values. What should `read` be?
A: 24
Extra: Under these conditions, hit + read equals the number of heap pages.

---

Q: [EXPLAIN / Cache effects] On a rerun, a Seq Scan changes from mostly `read` to mostly `hit`. What changed?
A: More pages were already cached, not the number of pages the scan accessed.
Extra: This assumes the table and the plan stayed the same.

---

Q: [EXPLAIN / Filtering] What does a large `Rows Removed by Filter` relative to returned rows indicate?
A: The node examined many rows and kept few of them.
Extra: A `WHERE` condition alone does not let a heap scan skip pages.

---

Q: [EXPLAIN / Column selection] Why might changing `SELECT *` to `SELECT id` leave a Seq Scan's heap page count unchanged?
A: The scan still visits the same heap pages to read the rows.
Extra: Selecting fewer columns can avoid TOAST fetches, but it does not narrow the stored heap rows.

---

Q: [EXPLAIN / LIMIT] Why might `ORDER BY unindexed_column LIMIT 1` still scan the whole table?
A: The database must examine every row before it knows which one sorts first.
Extra: `LIMIT` saves page accesses only when the plan can stop early.

---

Q: [EXPLAIN / Plan tree] Why should you not add a parent node's buffer count to its child's count?
A: The parent's count already includes the child's buffer use.
Extra: Adding them counts the same page accesses twice.
