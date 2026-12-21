---
deck: Learning::database_internals_sql_storage_engines
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / B+Tree Search] A B+tree has height 3 and you look up one unique key that exists. About how many page accesses does it take, and where do they come from?
A: About 4: three index pages (root, internal, leaf) plus one heap page.
Extra: The leaf holds only the key and the record id, so the row itself still needs a heap visit.

---

Q: [Ch5 / B+Tree Search] An index has 200 entries per leaf and a fan-out of 100. How many keys can a height-3 tree hold at most?
A: 200 × 100² = 2,000,000 entries.
Extra: Capacity is entries per leaf × fan-out^(height − 1), since only the levels above the leaves multiply.

---

Q: [Ch5 / B+Tree Search] Why does a range query on a B+tree descend only once, then walk the leaf level?
A: Leaves are in key order and linked, so the matching keys form one contiguous run starting at the lower bound.
Extra: Stop at the first key past the upper bound. Internal pages are not revisited.

---

Q: [Ch5 / B+Tree Search] Why is "the tree is only 3 levels, so the query is cheap" wrong for a query that returns 50,000 rows?
A: Height fixes the descent cost only. Returning many rows costs many leaf pages and many heap fetches.
Extra: Cost = descent + leaves walked + heap visits, and the last two scale with rows returned.

---

Q: [Ch5 / B+Tree Search] Contrast: what does a B+tree index hold versus a "sorted copy of the table"?
A: It holds keys and record locations in the leaves, and separator keys above them that only guide the search. It holds no full rows.
Extra: That is why a lookup still needs a heap visit unless the index covers the query.

---

Q: [Ch5 / B+Tree Insertion] When a leaf overflows and splits, does the separator key get copied or moved up to the parent, and why?
A: Copied: the right half's first key goes up and also stays in the new leaf.
Extra: Every key and its record id must remain in a leaf. A moved key would lose its entry.

---

Q: [Ch5 / B+Tree Insertion] When an internal node overflows and splits, does the middle key get copied or moved up, and why?
A: Moved: it goes to the parent and is removed from both halves.
Extra: Internal keys are only guides. Keeping a copy would leave a separator with no matching child, which breaks k separators ↔ k+1 children.

---

Q: [Ch5 / B+Tree Insertion] An internal node holds 5 separators. How many children does it have, and what split rule keeps that true after an overflow?
A: 6 children. Moving the middle key up makes each half again have one more child than it has separators.
Extra: Copying instead would leave a separator without a child.

---

Q: [Ch5 / B+Tree Insertion] Under what single condition does a B+tree grow taller, and why does that keep all leaves at the same depth?
A: Only when the root splits and a new root is created above it.
Extra: Every other split adds a sibling at the same level, so all root-to-leaf paths lengthen together.

---

Q: [Ch5 / B+Tree Insertion] A leaf split correctly copies the separator up but forgets to update the next-leaf links. What breaks?
A: Range scans and ordered reads: following the links no longer visits all keys in sorted order.
Extra: Point lookups still work because they descend through separators, not through leaf links.

---

Q: [Ch5 / B+Tree Deletion] A non-root leaf underflows. When do you borrow and when do you merge?
A: Borrow if a sibling has more than the minimum. Merge if the sibling is at the minimum.
Extra: Borrowing moves a key between leaves and only changes the parent's separator. Merging removes a separator, so the parent must then be checked.

---

Q: [Ch5 / B+Tree Deletion] Why is a merge of an underflowing leaf with a minimum-size sibling always guaranteed to fit in one page?
A: Combined size is (m − 1) + m ≤ 2m, which is within one page's capacity.
Extra: The underflowing leaf has one entry fewer than the minimum, and the sibling has exactly the minimum.

---

Q: [Ch5 / Deletion and Bloat] Contrast textbook B+tree deletion with PostgreSQL's btree on when a page is given up.
A: Textbook: rebalance whenever a non-root page falls below half full. PostgreSQL: release a page only when it is completely empty.
Extra: Freed pages are reused inside the index, and the file normally does not shrink.

---

Q: [Ch5 / Deletion and Bloat] You delete 40% of rows spread evenly versus a contiguous 40% key range. How does the index differ afterward?
A: Evenly spread leaves low density but about the same page count. A contiguous range empties whole pages that can be reclaimed for reuse.
Extra: A page with a few keys left is still a full block to read.

---

Q: [Ch5 / Deletion and Bloat] Why is "fill factor 70" not the same as index bloat?
A: Fill factor is deliberate slack chosen up front to absorb inserts. Bloat is unplanned wasted space from deletes and updates.
Extra: Same symptom (low page density), different cause and different remedy.

---

Q: [Ch5 / Composite Indexes] Why can an index on (a, b) serve `WHERE a = 5 ORDER BY b` without a sort step?
A: Keys sort by a first, and b only breaks ties, so within the fixed a = 5 block the b values are already in order.
Extra: Fixing the full prefix gives one unbroken block, so `LIMIT` can also stop early.

---

Q: [Ch5 / Composite Indexes] Why does an index on (age, country) serve `country = 'PH' AND age BETWEEN 20 AND 30` worse than (country, age)?
A: With age first, the range spans many age values, and country is only checked entry by entry. With country first, the equality fixes one block and the range narrows within it.
Extra: Rule of thumb: equality columns first, then one range or sort column.

---

Q: [Ch5 / Composite Indexes] Given index (a, b, c) and `WHERE a = 1 AND b > 10 AND c = 3`, what role does c play in the basic rule?
A: It only filters entries after the b range has narrowed the scan. It cannot narrow the scan itself.
Extra: After a range or a missing column, later columns are no longer sorted within the scanned stretch.

---

Q: [Ch5 / Composite Indexes] Why does a PostgreSQL 18+ skip scan not make leading-column order irrelevant?
A: It helps mainly when the skipped column has few distinct values, since it jumps once per distinct value. With many distinct values it degrades toward a full walk.
Extra: Query-driven ordering with the leading column still beats relying on skipping.

---

Q: [Ch5 / Composite Indexes] A query filters a range on column r and sorts by column s (r ≠ s). Which index order wins?
A: Neither wins on all data: (r, s) narrows the scan but needs a sort, while (s, r) avoids the sort but scans in s order and filters r.
Extra: Decide by selectivity and `LIMIT`, then measure.

---

Q: [Ch5 / Composite Indexes] A plan shows `Index Cond: (a = 1 AND b > 10)`. Why does that alone not tell you how much was read?
A: It lists the conditions applied to the index but not how many index entries or heap pages were visited.
Extra: Use `EXPLAIN (ANALYZE, BUFFERS)` to see actual reads.

---

Q: [Ch5 / Covering Indexes] What does `INCLUDE (col)` add to a B-tree index, and what does it not do?
A: It stores col in the leaf entries so the query can read it without the heap. It does not make col part of the sort key or the search.
Extra: Use it for output-only columns so the key stays small.

---

Q: [Ch5 / Covering Indexes] Why can an Index Only Scan still touch heap pages?
A: A heap page not flagged all-visible must be checked for row visibility, even if the index holds every needed value.
Extra: Vacuum keeps the visibility map current, so a recently modified table may show many heap fetches.

---

Q: [Ch5 / Partial Indexes] Index: `... WHERE status = 'pending'`. Why can't the planner use it for `status IN ('pending','failed')`?
A: It cannot prove every candidate row is inside the index, because 'failed' rows were never stored.
Extra: A partial index is usable only when the query implies the index predicate.

---

Q: [Ch5 / Partial Indexes] Why can a unique index with `WHERE deleted_at IS NULL` enforce "one active email per user" while allowing old duplicates?
A: Uniqueness is checked only among the stored entries, which are the non-deleted rows.
Extra: Same idea for an expression index: uniqueness applies to the computed value.

---

Q: [Ch5 / Expression Indexes] A plain index on `email` exists. Why does `WHERE lower(email) = 'a@b.com'` not use it effectively?
A: The index is sorted by email, not by lower(email), so the computed value has no search range in it.
Extra: Create the index on `lower(email)`, and the query must use the same expression.

---

Q: [Ch5 / Expression Indexes] Why does `WHERE name LIKE '%son'` give a B-tree no search range?
A: A leading wildcard means matching values are scattered across the sorted order, with no common prefix to seek to.
Extra: A prefix pattern like `'son%'` does map to one range, given suitable collation or operator class.

---

Q: [Ch5 / Choosing an Access Path] Why does a plain Index Scan get worse as the matching fraction rises?
A: Each matching entry triggers a random heap fetch to whatever page it names, so fetches grow and revisit pages when matches are scattered.
Extra: Past some point, fetching pages repeatedly costs more than reading each page once.

---

Q: [Ch5 / Choosing an Access Path] What does a Bitmap Heap Scan do that makes it win in the middle range of selectivity?
A: It collects all matching locations first, then visits each marked page once, in page order.
Extra: This avoids the repeat and out-of-order fetches of a plain Index Scan.

---

Q: [Ch5 / Choosing an Access Path] When does a Seq Scan beat an index path, and why?
A: When nearly all pages must be read anyway: a sequential pass reads everything once without index overhead.
Extra: The Index → Bitmap → Seq ladder is a trend, not fixed percentages.

---

Q: [Ch5 / Choosing an Access Path] Contrast: the same 5% matching fraction with matches packed together versus scattered. Which favors Index Scan?
A: Packed. Matches sharing few pages mean few heap fetches, so Index Scan stays competitive much longer.
Extra: Scattered matches touch many distinct pages, pushing the plan toward bitmap or seq.

---

Q: [Ch5 / Choosing an Access Path] The planner chose a Seq Scan although a usable index exists. Is that a bug?
A: Not necessarily. A usable index is an option, and the planner's cost model predicted the scan would be cheaper.
Extra: Verify with `EXPLAIN ANALYZE` on your data. The predicted cost may be wrong.

---

Q: [Ch5 / LSM Writes] On a put or delete, what does an LSM engine do, and what does it leave alone?
A: It appends the record to the log and applies it to the memtable. Existing SSTable files are untouched.
Extra: SSTables are written once and never edited, which is what makes writes sequential.

---

Q: [Ch5 / LSM Writes] Why must a delete store a tombstone rather than remove the key from the memtable?
A: Older SSTables may still hold the key, and without a tombstone newer-to-older lookup would find and return that old value.
Extra: A tombstone is flushed like any entry. Dropping it during a flush would also bring old values back.

---

Q: [Ch5 / LSM Writes] A put returns "OK", then the process crashes, then separately another run has a power cut. What decides whether the write survives each?
A: Whether the log record was synced to stable storage before the "OK". A process crash keeps the OS page cache, while a power cut does not.
Extra: "OK" alone is not proof of durability, and unsynced data is only not guaranteed, not certainly lost.

---

Q: [Ch5 / LSM Writes] Why must the old log be deleted only after the new SSTable is written and synced?
A: At every instant a safe copy of each acknowledged write must exist, in either the log or a synced SSTable.
Extra: Deleting the log first leaves a window where a crash loses data held only in the memtable.

---

Q: [Ch5 / LSM Reads] What is the point-read order in an LSM tree, and what makes you stop?
A: Memtable first, then files newest to oldest. Stop at the first value or tombstone found.
Extra: Age decides the answer, not which files happen to contain the key.

---

Q: [Ch5 / LSM Reads] A Bloom filter says "maybe" for a key in a file. What do you do, and what can a "maybe" turn out to be?
A: Look in that file via the sparse index and one block. It can be a false positive, in which case the key is absent.
Extra: A "no" is never wrong, so it lets you skip the file entirely.

---

Q: [Ch5 / LSM Reads] Why don't Bloom filters speed up range reads?
A: They answer membership for one exact key, not "any key in an interval", so every overlapping source must be opened.
Extra: Range reads merge the sorted sources, newest wins, and a tombstone hides older versions.

---

Q: [Ch5 / LSM Reads] A file's blocks begin at keys 10, 40, 70 and you look up key 40. Which block do you read, and what is the general rule?
A: The block beginning at 40. The rule is the block with the largest first key ≤ the target.
Extra: Using "<" would pick the block starting at 10, which cannot hold 40.

---

Q: [Ch5 / Compaction] When merging sorted inputs, why must you advance every cursor that matches the smallest key, not only the winning one?
A: Otherwise the older version stays at the head of its cursor and appears in the output next, resurrecting an overwritten value.
Extra: Output keeps only the newest version, subject to snapshots.

---

Q: [Ch5 / Compaction] When is it safe to drop a tombstone during compaction?
A: Only when no older file outside the merge holds the key and no live snapshot can still read a version it hides.
Extra: In a partial merge, dropping it early lets an older value reappear.

---

Q: [Ch5 / Compaction] Contrast tiered and leveled compaction by what each trades.
A: Tiered rewrites less data but leaves more runs to read. Leveled rewrites more but leaves fewer places to look.
Extra: Compaction policy shifts cost between write and read amplification.

---

Q: [Ch5 / Compaction] How do you count the cost of a missing-key lookup under leveled compaction?
A: By the number of runs to check: one candidate file per level, plus every overlapping L0 file.
Extra: Within a leveled run, at most one file can contain a given key.

---

Q: [Ch5 / Compaction] A long-running snapshot is closed. Why is disk space not freed immediately?
A: Old versions are only discarded when a later compaction rewrites the files that hold them.
Extra: Closing the snapshot makes those versions droppable, not dropped.

---

Q: [Ch5 / Amplification] Why does a B+tree have high write amplification for a small update on a large page?
A: It must rewrite the whole page (plus any log) to change a few bytes, so bytes written ÷ bytes changed is large.
Extra: Batching more changes into one page write lowers the ratio.

---

Q: [Ch5 / Amplification] More frequent compaction in an LSM tree moves which of WA, RA and SA, and in which direction?
A: Write amplification rises, while fewer runs lower read amplification and removing old versions lowers space amplification.
Extra: The knob buys read and space at the price of rewriting.

---

Q: [Ch5 / Amplification] Why is "LSM writes are sequential, so it writes less data" a flawed argument?
A: Sequential describes access order, not volume. Compaction can rewrite each byte many times, so measure bytes written per byte changed.
Extra: Order and volume are separate measurements.

---

Q: [Ch5 / Amplification] Workload: heavy small-write ingest, mostly recent-key point reads, strict disk-space limit. State the routine to choose between B+tree and LSM.
A: List the writes, reads and space needs, eliminate what breaks a hard limit, defend a survivor (likely leveled or hybrid LSM here), and name what would flip it, such as read-heavy range scans.
Extra: "LSM is faster" is not an answer until you say faster at what, under which cache and compaction policy.
