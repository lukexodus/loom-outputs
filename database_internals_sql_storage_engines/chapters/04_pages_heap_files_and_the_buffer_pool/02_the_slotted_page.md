## The Slotted Page

### Advance Organizer

**Goal.** By the end you can trace inserts, deletes, and compaction on an 8 KiB page. You will also be able to explain why a **record id**, written `(page, slot)`, keeps pointing at the same row even when that row's bytes move.

**Where it comes from.**

- *Previous unit (ch04.it01):* a row is stored as a short run of bytes, made of a tuple header, a null bitmap, and the fields, padded to an aligned size.
- *Chapter 0, ch00.it04:* storage hands data over in whole fixed-size blocks, never single bytes. A page is one such block, 8192 bytes here.

**New problem.** A page must hold many rows of different sizes, and rows come and go. We need two things:

- a layout that makes room for new rows without rewriting the whole page;
- a stable way to name a row even when its bytes move.

**When this procedure applies.** Use it any time you must predict what a page looks like after a sequence of inserts and deletes.

**Three terms you will learn:**

- **Slot directory** (also called line pointers): a small table at the front of the page. Each entry is a *slot* holding the location of one tuple.
- **Free space**: the unused gap in the middle of the page, between the slot directory and the tuples.
- **Record id**: the pair `(page number, slot number)`.

> [!question] Entry Prediction  
> Suppose a page stores three rows packed back to back, starting at the page's first free byte. Another part of the system remembers "row 3 is at byte 4192 of page 7". Row 2 is deleted, and the page slides row 3 over to close the gap.
>
> 1. What goes wrong for the part of the system that remembered byte 4192?
> 2. What could be remembered instead, so that sliding rows around is safe?
>
> > [!check]- Answer & Why
> >
> > 1. Byte 4192 now holds part of a different row, or leftover garbage. The remembered address was a promise about *where the bytes are*, and sliding broke that promise silently.
> > 2. Remember a slot number, and keep the real byte offset in one small table on the page. Sliding a row then means updating one table entry, and everyone holding `(7, 3)` still finds the row by asking the table. This extra step is called an indirection. The rest of the unit builds that table.

### Conceptual Why + Worked Example

**The layout.** Two edges grow toward each other. The slot directory grows forward from the front of the page, and the tuples grow backward from the end.

| Piece | What it holds |
| --- | --- |
| Page header | Fixed bookkeeping, including two markers: **lower** (the first byte after the slot directory) and **upper** (the first byte of the tuple area) |
| Slot directory | One 4-byte entry per slot: the tuple's byte offset, its length, and a status (in use or empty) |
| Free space | The bytes from *lower* up to *upper*, so $\text{free} = \text{upper} - \text{lower}$ |
| Tuple area | Row bytes, placed from the end of the page downward |

Our model uses PostgreSQL's sizes: a 24-byte header and 4-byte slots. Slot numbers start at 1. Every tuple length is already a multiple of 8, because alignment padding from ch04.it01 rounds lengths up. [Source: PostgreSQL documentation, "Database Page Layout". I have not re-checked it live for this unit, so confirm against your server's version.]

**Why it works.** The slot directory gives every row a fixed "mailbox address" that never changes. Tuples can move, as long as their slot entry is updated. Only the page itself needs to know the real offsets.

**The operations, as rules.**

1. **Insert:** you need `length ≤ free` when a new slot is added, and the slot costs 4 more bytes. Place the tuple at $\text{upper} - \text{length}$. Fill in the slot, update both markers, and return `(page, slot)`.
2. **Delete:** mark the slot empty. Move nothing and change neither marker.
3. **Compaction:** if the free gap is too small but the total reclaimable space is enough, slide the live tuples toward the end of the page, closing the holes. Rewrite only their slot offsets.

**Worked example.** This is page 7, starting empty. The row sizes (2000 bytes each, then 3000) are large only so the arithmetic stays short; real rows are usually much smaller.

| Step | Action | Slot entries (offset, length) | lower | upper | Free gap |
| --- | --- | --- | --- | --- | --- |
| 0 | Empty page | none | 24 | 8192 | 8168 |
| 1 | Insert A (2000) → `(7,1)` | 1: (6192, 2000) | 28 | 6192 | 6164 |
| 2 | Insert B (2000) → `(7,2)` | 2: (4192, 2000) | 32 | 4192 | 4160 |
| 3 | Insert C (2000) → `(7,3)` | 3: (2192, 2000) | 36 | 2192 | 2156 |
| 4 | Delete B | 2: *empty* | 36 | 2192 | 2156 |

*Why step 4 changes nothing else:* the 2000 bytes at offsets 4192–6191 are now a **hole**. They are free, but not contiguous with the gap.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 250" role="img" aria-labelledby="t1">  
 <title id="t1">Page 7 after deleting B: slots point to tuples, a hole sits between C and A (svg_diagram)</title>  
 <rect x="0" y="0" width="700" height="250" fill="`#ffffff`" />  
 <rect x="10" y="100" width="50" height="50" fill="`#d9d9d9`" stroke="#222" />  
 <text x="35" y="130" font-size="12" text-anchor="middle" fill="#222">header</text>  
 <rect x="60" y="100" width="23" height="50" fill="`#cfe2ff`" stroke="#222" />  
 <rect x="83" y="100" width="23" height="50" fill="`#e9ecef`" stroke="#222" stroke-dasharray="3,2" />  
 <rect x="106" y="100" width="24" height="50" fill="`#cfe2ff`" stroke="#222" />  
 <text x="71" y="130" font-size="12" text-anchor="middle" fill="#222">1</text>  
 <text x="94" y="130" font-size="12" text-anchor="middle" fill="#222">2</text>  
 <text x="118" y="130" font-size="12" text-anchor="middle" fill="#222">3</text>  
 <rect x="130" y="100" width="170" height="50" fill="`#ffffff`" stroke="#222" stroke-dasharray="5,3" />  
 <text x="215" y="122" font-size="12" text-anchor="middle" fill="#222">free gap</text>  
 <text x="215" y="138" font-size="12" text-anchor="middle" fill="#222">2156 B</text>  
 <rect x="300" y="100" width="130" height="50" fill="`#b7e4c7`" stroke="#222" />  
 <text x="365" y="130" font-size="13" text-anchor="middle" fill="#222">C (7,3)</text>  
 <rect x="430" y="100" width="130" height="50" fill="`#f8d7da`" stroke="#222" stroke-dasharray="5,3" />  
 <text x="495" y="122" font-size="12" text-anchor="middle" fill="#222">hole (was B)</text>  
 <text x="495" y="138" font-size="12" text-anchor="middle" fill="#222">2000 B</text>  
 <rect x="560" y="100" width="130" height="50" fill="`#b7e4c7`" stroke="#222" />  
 <text x="625" y="130" font-size="13" text-anchor="middle" fill="#222">A (7,1)</text>  
 <path d="M71 100 C71 15, 625 15, 625 99" fill="none" stroke="#222" stroke-width="1.5" marker-end="url(#ah)" />  
 <path d="M118 100 C118 55, 365 55, 365 99" fill="none" stroke="#222" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="94" y="92" font-size="11" text-anchor="middle" fill="#222">empty</text>  
 <line x1="130" y1="150" x2="130" y2="185" stroke="#222" />  
 <text x="130" y="200" font-size="12" text-anchor="middle" fill="#222">lower = 36</text>  
 <line x1="300" y1="150" x2="300" y2="185" stroke="#222" />  
 <text x="300" y="200" font-size="12" text-anchor="middle" fill="#222">upper = 2192</text>  
 <text x="10" y="236" font-size="11" fill="#222">byte 0</text>  
 <text x="690" y="236" font-size="11" text-anchor="end" fill="#222">byte 8192 (not to scale)</text>  
</svg>

**Compaction, then the next insert.** Insert D, 3000 bytes, into the page above.

1. **Check the contiguous gap.** D reuses empty slot 2, so no new slot is needed. The gap is 2156, and $3000 > 2156$, so D does not fit yet.
2. **Check the total reclaimable space.** That is the gap plus the hole: $2156 + 2000 = 4156 \ge 3000$. It fits if we compact.
3. **Slide live tuples to the end.** A is already flush against the end, so it stays at 6192. C moves from 2192 to 4192. Only slot 3 is rewritten, to `(4192, 2000)`. Now upper = 4192 and the gap is $4192 - 36 = 4156$.
4. **Place D.** Its offset is $4192 - 3000 = 1192$. Slot 2 becomes `(1192, 3000)`, and upper = 1192.
5. **Verify.** The header plus 3 slots take 36 bytes, and the tuples take $2000 + 3000 + 2000 = 7000$. The free gap is $8192 - 7036 = 1156$, which matches upper − lower = $1192 - 36$.

**Notice:** C's byte offset changed from 2192 to 4192, but its record id `(7,3)` did not. That refutes the first misconception, that the slot number is the row's byte offset.

### Faded Example

Start from the final page above: slot 1 = A (6192, 2000), slot 2 = D (1192, 3000), slot 3 = C (4192, 2000), lower = 36, upper = 1192.

**Task:** Delete A, then insert E (2000 bytes). Fill in each blank.

1. After deleting A, slot 1 is ____ and the gap is still ____ bytes.
2. Is $2000 \le$ gap? ____. Total reclaimable = gap + ____ = ____. Is compaction possible and enough? ____.
3. Compaction slides tuples toward byte 8192, starting from the end. The live tuples sit at (D: 1192–4191, C: 4192–6191). C moves to offset ____, then D moves to offset ____.
4. New upper = ____, and the gap is ____.
5. E goes in slot ____ at offset ____. After the insert, upper = ____ and the gap = ____.
6. Which slots were rewritten *only* because of compaction, and did any record id change?

> [!check]- Answer & Why
>
> 1. Slot 1 is **empty**, and the gap is still **1156** (deleting moves no markers).
> 2. $2000 \le 1156$ is **no**. Reclaimable = $1156 + 2000 = 3156$, and $3156 \ge 2000$, so compaction is possible and enough.
> 3. C goes flush to the page end: it moves to **6192** (it occupies 6192–8191). D sits directly below it: $6192 - 3000 =$ **3192**.
> 4. Upper = **3192**, and the gap is $3192 - 36 =$ **3156**.
> 5. E reuses the empty slot **1**, at offset $3192 - 2000 =$ **1192**. Upper = **1192**, and the gap = $1192 - 36 =$ **1156**. As a check, $36 + (3000 + 2000 + 2000) = 7036$ and $8192 - 7036 = 1156$.
> 6. Slots **2 and 3** were rewritten (D: 1192→3192, C: 4192→6192). **No record id changed** for D or C. Slot 1 now names E, so `(7,1)` means a *different* row than before. The Boundary section returns to that.
>
> *Why:* compaction touches tuple bytes and slot offsets, never slot numbers. That is the whole reason record ids survive it.

### Boundary Conditions & Failure Modes

**1. A reused slot can make an old id name a new row.** In step 5 above, `(7,1)` first meant A and later meant E. Anyone who still holds the old `(7,1)` would silently read the wrong row. Real systems prevent this by reusing a slot only after nothing can still be holding the old id. In PostgreSQL, a DELETE alone does *not* free the slot, and my understanding is that VACUUM does that later. [Unverified here: confirm for your version.]

**2. PostgreSQL's `ctid` is a record id, not a permanent row identity.** `ctid` is `(block number, slot number)`, with blocks counted from 0 and slots from 1. The PostgreSQL docs state that it can change when a row is updated or when `VACUUM FULL` rewrites the table. Use a real key (a primary key) to identify a row across time, and use `ctid` only to name where a tuple is *right now*. [Source: PostgreSQL documentation, "System Columns".]

**3. Deleting does not shrink the file.** A table's file is a whole number of 8 KiB pages. In the trace, the page stayed 8192 bytes through every delete, and freed bytes were reused *inside* the page. That refutes the second misconception, that deleting a row immediately shrinks the file. In PostgreSQL, the file typically shrinks only if empty pages sit at its very end after a cleanup pass. [Unverified here: check your version's VACUUM documentation.]

**4. Compaction can still fail.** If a row is bigger than the total reclaimable space, it does not fit on this page at all. Where it goes instead is the next unit's question. A row larger than a whole page also cannot use this scheme as it stands.

**5. Compaction is not free.** It copies bytes and rewrites slot entries, so it is done only when an insert would otherwise fail, not after every delete.

**Run it (psql, disposable database, superuser needed for the extension).** Write down your predictions before you run each query. The numbers below are expected behavior, not verified output on your server. Treat any mismatch as data to explain.

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
DROP TABLE IF EXISTS slot_demo;
CREATE TABLE slot_demo (id int, pad text);
INSERT INTO slot_demo SELECT g, repeat('x', 500) FROM generate_series(1,3) g;

-- Query Q: look inside page 0
SELECT lp, lp_off, lp_len, lp_flags, t_ctid
FROM heap_page_items(get_raw_page('slot_demo', 0));

DELETE FROM slot_demo WHERE id = 2;
-- re-run Q   (1)

VACUUM slot_demo;
-- re-run Q   (2)

INSERT INTO slot_demo VALUES (4, repeat('y', 500));
-- re-run Q   (3)
SELECT ctid, id FROM slot_demo;
SELECT pg_relation_size('slot_demo');
```

> [!question]  
> Before running: at checkpoint (1) after the DELETE, what do you expect for slot 2's `lp_off` and `lp_flags`? At (2), after VACUUM, what do you expect for slot 3's `lp_off` and `ctid`? At (3), which slot does id 4 get? What does `pg_relation_size` return at the end?
>
> > [!check]- Answer & Why
> >
> > - **(1)** Slot 2 should still look in use (`lp_flags` 1) with its old offset. Deleting only marks the row as deleted and moves nothing, which matches rule 2. This is the PostgreSQL-specific part of boundary 1.
> > - **(2)** Slot 3's `lp_off` should be *larger* than before, because compaction slid it toward the page end. Its `ctid` should still be `(0,3)`. Slot 2 should show an unused status (`lp_flags` 0, `lp_len` 0).
> > - **(3)** id 4 should land in slot **2**, reusing the unused slot, so `(0,2)` now names a different row than before, as in boundary 1.
> > - **Size:** `pg_relation_size` should stay **8192**, one page. That confirms boundary 3.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** An empty 8 KiB page has a 24-byte header and 4-byte slots. All lengths are already multiples of 8. Perform these steps, writing the slot entries (offset, length), lower, upper, and free gap after each:
>
> 1. Insert P (1000), then Q (1600), then R (2000).
> 2. Delete Q.
> 3. Insert S (4400), reusing the empty slot.
>
> Then answer: (a) Does S fit before compaction? (b) After step 3, what is the final gap, and does R's record id change? (c) A teammate says "R is at byte 5192 forever, so I'll store 5192 as its address." Explain what is wrong with that.
>
> > [!check]- Answer & Why  
> > **Step 1:**
> >
> > - P: slot 1 = (7192, 1000), lower 28, upper 7192.
> > - Q: slot 2 = (5592, 1600), lower 32, upper 5592.
> > - R: slot 3 = (3592, 2000), lower 36, upper 3592.
> > - The free gap is $3592 - 36 = 3556$.
> >
> > **Step 2:** Slot 2 is empty and nothing else changes. The gap is still 3556, and the hole is 1600 bytes at 5592–7191.
> >
> > **Step 3:**
> >
> > - (a) $4400 > 3556$, so S **does not fit** before compaction. Reclaimable space is $3556 + 1600 = 5156 \ge 4400$, so compaction is enough.
> > - Compact: P stays at 7192. R moves to $7192 - 2000 = 5192$, so slot 3 becomes (5192, 2000) and upper = 5192. The gap is then $5192 - 36 = 5156$.
> > - Place S at $5192 - 4400 = 792$, so slot 2 = (792, 4400), upper = 792.
> >
> > (b) The final gap is $792 - 36 = 756$. Check: $36 + (1000 + 2000 + 4400) = 7436$ and $8192 - 7436 = 756$. R's record id **does not change**: it is still `(page, 3)`.
> >
> > (c) 5192 is R's offset only *after* compaction. Before it was 3592, and any later compaction can move it again. The stable name is the record id, because the slot absorbs every move.

> [!question]  
> **Transfer.** Redo step 3 with S = 5200 (a multiple of 8) instead of 4400. Then say whether the answer changes if the table's file had been 100 MiB beforehand.
>
> > [!check]- Answer & Why  
> > Reclaimable space is 5156, and $5200 > 5156$, so S **does not fit** on this page even after compaction. The page is left as it was after step 2, with the hole and with R still at 3592, because compaction was only worth doing if the insert would then succeed. Where S goes instead is the next unit's question.
> >
> > The file size does not matter: a page is a fixed 8192 bytes whatever the file holds, and neither the deletes nor the failed insert shrinks the file. That is misconception 2 again.

### Retention Anchors

**Decision triggers**

- "Will this insert fit?" → compare the row length (plus 4 if a new slot is needed) with $\text{upper} - \text{lower}$.
- "Gap too small, but there's a hole?" → check gap + holes; if that total is enough, compact.
- "Need to name a row?" → use `(page, slot)`, never a byte offset.

**Invariants**

- $\text{free} = \text{upper} - \text{lower}$, and lower never exceeds upper.
- Slot numbers never change when tuples move; only slot offsets are rewritten.
- Tuples move only *within* their page, and a page is always exactly 8192 bytes.
- Delete marks a slot; it does not move bytes or shrink anything.

**Common error traps**

- Treating a slot number as an address ("slot 3 = byte 4192").
- Believing a delete returns space to the operating system.
- Forgetting the 4 bytes for a new slot when checking fit.
- Assuming an old record id still means the same row after its slot was reused.
- Treating `ctid` as a permanent row id.

**Confidence note.** The slot-and-compaction model is the general slotted-page design. The sizes (24-byte header, 4-byte slots) and the `ctid`, VACUUM, and file-shrinking behaviors are PostgreSQL details I recalled from its documentation without re-checking it live. They are marked where used, so confirm them in the docs for your server version.

**Next:** ch04.it03 asks what happens when a row does not fit on this page.
