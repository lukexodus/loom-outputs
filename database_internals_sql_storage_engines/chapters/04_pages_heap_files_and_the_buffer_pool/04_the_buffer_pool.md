## The Buffer Pool

### Advance Organizer

You know how a **heap file** stores rows in **pages** on a drive. The processor cannot edit a row while it sits on the drive. The page must first be copied into memory (RAM).

Copying is slow compared with using memory, and memory is limited. So the database needs rules for three questions:

1. Which pages should stay in memory?
2. Which page should leave when space runs out?
3. When must a changed page be written back?

The part of the database that answers these is the **buffer pool**. The next unit uses it when you start counting the pages a query touches.

**Two things we need first:**

- **Slotted page:** a fixed-size block in which a slot directory locates each row, so a record id (page, slot) finds it.
- **`write()` and `fsync`:** `write()` hands bytes to the operating system's (OS) **page cache** in volatile memory, and a successful `fsync` is the barrier that makes them durable (able to survive a crash).

We need the second one because "the database wrote the page" and "the page survives a power cut" are different events.

> [!question] Entry Prediction  
> An `UPDATE` changes one row and commits successfully. The power fails one millisecond later.
>
> 1. Must the table's data file on the drive already contain the new row?
> 2. If the database looks for a page in its own memory and does not find it, must the drive be read?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. The changed page may exist only in the database's memory. PostgreSQL protects the commit with a separate change log, so the log must be flushed at commit, but not every changed data file.
> 2. The OS has its own page cache and may already hold a copy of that page.  
>    [postgresql](https://www.postgresql.org/docs/8.2/wal-intro.html)  
>    The rest of the unit builds the model behind these answers.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Picture a desk with room for **three folders**, next to a large filing cabinet.

- To read or edit a folder, it must be on the desk.
- While your hand is on a folder, nobody may remove it.
- If you pencil in a change, the cabinet copy is now out of date.
- When the desk is full, one folder must leave. A changed folder must be copied back before its spot is reused.

| Desk picture | Database term | Meaning |
| --- | --- | --- |
| One spot on the desk | **buffer frame** | A memory slot that holds exactly one page |
| All the spots | **buffer pool** | The database's fixed set of frames |
| Hand on a folder | **pin** | "In use: do not reuse this frame" |
| Pencil change not yet filed | **dirty page** | The frame differs from the copy last written out |
| Removing a folder | **eviction** | Reusing a frame for another page. The removed page is the **victim** |

A request is a **hit** if the page is already in a frame and a **miss** if it is not.

A **pin count** records how many users currently hold the page. Finishing with the page **releases** one pin. In PostgreSQL, a page must be pinned before anything is done with it, and an unpinned frame can be reused at any moment. [github](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)

A pin is not a lock. It stops the frame from being reused. Separate locks control who may read or change the contents.

#### Step 2: The layers

```mermaid
flowchart TD
    A["Buffer pool frames<br/>(database memory)"] -->|"write() a dirty page"| B["OS page cache<br/>(OS memory)"]
    B -->|"fsync or later OS writeback"| C["Drive"]
    C -->|"physical read"| B
    B -->|"read() on a buffer miss"| A
```

By default, PostgreSQL reads through the OS cache, so pages move from the OS cache into the database's pool. A miss means "not in **my** frames". It says nothing certain about the drive. [github](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)

#### Step 3: Choosing a victim with clock-sweep

Each frame also has a **use count**: a small number showing how much the page has been used recently. A **clock hand** points at one frame and moves in a circle. This method is called **clock-sweep**.

These are the rules of our **toy pool**, a simplified model of PostgreSQL:

1. **Hit:** add 1 to the pin count and 1 to the use count (maximum 5).
2. **Miss with an empty frame:** fill the lowest-numbered empty frame. The hand stays put.
3. **Miss with a full pool:** inspect the frame at the hand, then advance the hand.
   - Pinned: skip it and change nothing.
   - Unpinned, use count above 0: subtract 1 and skip it.
   - Unpinned, use count 0: it is the victim.
4. **Dirty victim:** `write()` it out before reusing the frame.
5. **Load:** the new page starts clean, with pin count 1 and use count 1.
6. **Release:** subtract 1 from the pin count. The use count and dirty mark stay.

In PostgreSQL, pinning raises the use count up to a small limit, and that limit is 5. The sweep lowers the count only on unpinned frames. [postgres/src/backend/storage/buffer/README at master · postgres/postgres · GitHub +2](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)

If every frame is pinned, there is no legal victim, and the request fails with an error.

#### Step 4: Worked Example

**Notation:** `P2 p0 u1 D` means page 2, pin count 0, use count 1, dirty. The frames are F0, F1 and F2. All traces in this unit are worked by hand from the rules above, not measured on a server.

The pool starts empty with the hand at F0.

| # | Action | F0 | F1 | F2 | Hand | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | get P1, release | `P1 p0 u1` | empty | empty | F0 | Miss, empty frame |
| 2 | get P2, change, release | `P1 p0 u1` | `P2 p0 u1 D` | empty | F0 | The change marks it dirty |
| 3 | get P3, **keep pinned** | `P1 p0 u1` | `P2 p0 u1 D` | `P3 p1 u1` | F0 | Still in use |
| 4 | get P1, release | `P1 p0 u2` | `P2 p0 u1 D` | `P3 p1 u1` | F0 | Hit, so no load |

**Step 5: get P4, then release.** It is a miss and the pool is full, so the hand sweeps.

| Visit | Frame found | Decision | Hand moves to |
| --- | --- | --- | --- |
| a | F0: `P1 p0 u2` | Lower use to 1 | F1 |
| b | F1: `P2 p0 u1 D` | Lower use to 0 | F2 |
| c | F2: `P3 p1 u1` | Pinned, skip | F0 |
| d | F0: `P1 p0 u1` | Lower use to 0 | F1 |
| e | F1: `P2 p0 u0 D` | **Victim** | F2 |

P2 is dirty, so it is written with `write()` first. Then P4 is loaded into F1.

Result: F0 `P1 p0 u0`, F1 `P4 p0 u1`, F2 `P3 p1 u1`, hand at F2.

P1 survived because its extra use bought it an extra pass of the hand.

**Step 6: release P3.** F2 becomes `P3 p0 u1`.

**Step 7: get P2, then release.**

- F2: lower P3's use count to 0 and move to F0.
- F0: P1 has use count 0, so it is the victim. Move to F1.
- P1 is clean, so nothing is written. Load P2 into F0.

Result: F0 `P2 p0 u1`, F1 `P4 p0 u1`, F2 `P3 p0 u0`, hand at F1.

Look closely at step 7. It is a buffer miss, yet P2 was handed to the OS at step 5. If the OS still holds that copy, **no physical drive read happens**.

> [!question] Checkpoint  
> In visit c, why was P3 skipped, and why did its use count not drop?

> [!check]- Answer & Why  
> P3 had pin count 1. Someone was still using those bytes, so replacing them would be unsafe. The sweep lowers use counts only on unpinned frames. The pin answers "may I take this now?", while the use count answers "has this been useful lately?"

#### Step 5: Faded Example

The first two visits are done. You finish the trace.

Start: F0 `P1 p0 u1 D`, F1 `P2 p1 u1`, F2 `P3 p0 u2`, hand at F0.

Request A: get P4, then release it.

- Visit 1, F0: lower use to 0, hand moves to F1.
- Visit 2, F1: pinned, skip, hand moves to F2.

Request B: get P5, then release it.

> [!question] Complete the trace  
> Give the victim of each request, every `write()`, the final three frames and the final hand position.

> [!check]- Answer & Why  
> **Request A**
>
> - F2: `u2` becomes `u1`, hand to F0.
> - F0: `u0` and unpinned, so **P1 is the victim**. Hand to F1.
> - P1 is dirty, so `write()` it, then load P4. After release, F0 is `P4 p0 u1`.
>
> **Request B**
>
> - F1: pinned, skip.
> - F2: `u1` becomes `u0`.
> - F0: `u1` becomes `u0`.
> - F1: pinned, skip.
> - F2: **P3 is the victim**. It is clean, so there is no write.
>
> **Final:** F0 `P4 p0 u0`, F1 `P2 p1 u1`, F2 `P5 p0 u1`, hand at F0. There is one `write()` in total.
>
> P3 started with the highest use count and still left. Counts decide eviction only over successive passes, and each pass wears them down.

#### Step 6: The abstract rules

- **Safety:** a pinned frame is never a victim.
- **No silent loss:** a dirty victim is written before its frame is reused.
- **Recency approximation:** each use raises a page's protection, and each passing sweep lowers it.

---

### First-Principles Mechanism & Misconceptions

**Why delay writing?** Suppose one page is changed 100 times while it stays in memory. Writing after every change would send the page out 100 times. Marking it dirty lets a single later write carry all 100 changes. This is **deferred write**.

**Why not track the exact least recently used page?** That requires reordering a shared list on each access, which many server processes would compete to update. A counter per frame and a moving hand are cheaper and only approximate the same goal.

#### Misconception 1: "A changed page reaches the drive when the statement finishes"

**Predict:** in the worked example, after step 2 finishes, where is the new version of P2?

**Refute:** only in frame F1. It stays there through steps 3 and 4. It leaves at step 5 because another page needed the frame.

**Repair:** finishing a statement, writing a page and making it durable are separate events.

| Event | What it guarantees about the data page |
| --- | --- |
| Statement changes the row | The frame is new and dirty |
| Commit succeeds | The change is protected by the flushed log. The data page may still be dirty |
| Page is `write()`-n | The OS has it. A power cut can still lose that copy |
| `fsync` succeeds | The written page is durable |

A dirty page can be written before eviction too. PostgreSQL has a helper process, the background writer, that writes out pages likely to be reused soon. [github](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)

Eviction can also write a page before its transaction commits. Real PostgreSQL requires the matching log records to be flushed before the data page goes out. The toy omits this, and the recovery chapter explains it.

#### Misconception 2: "Every buffer miss is a physical drive read"

**Predict:** the database reports a miss for P2 at step 7. Did the drive do any work to read it?

**Refute:** not necessarily. P2 may still be in the OS page cache.

**Repair:** there are three places to find a page.

| Where the page is found | Buffer pool result | Drive read? |
| --- | --- | --- |
| A frame | hit | No |
| OS page cache only | miss | No |
| Neither | miss | Yes |

#### Boundary: large sequential scans use a small ring

A **sequential scan** reads a heap file's pages one after another. A large one could push every useful page out of the pool.

Start with F0 `P1 p0 u1`, F1 `P2 p0 u1`, F2 empty, hand at F0. Now scan pages Q1, Q2, Q3, releasing each one.

| After | Normal clock-sweep | Toy ring restricted to F2 |
| --- | --- | --- |
| Q1 | P1, P2, Q1 | P1, P2, Q1 |
| Q2 | Q2, P2, Q1 | P1, P2, Q2 |
| Q3 | Q2, Q3, Q1 | P1, P2, Q3 |

The **ring** is a small group of frames that the scan reuses. P1 and P2 survive.

In PostgreSQL:

- The README describes a 256 KB ring for sequential scans. With 8 KB pages, that is 32 frames. Treat the number as version-dependent, since a proposed README correction says the actual ring can be smaller. [github](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)[mail-archive](https://mail-archive.com/pgsql-hackers@lists.postgresql.org/msg245303.html)
- An older mailing-list explanation puts "large" at more than a quarter of the pool. [postgrespro](https://postgrespro.com/list/thread-id/1552660)
- A scan that changes every page gets little protection, and the ring effectively behaves like the normal strategy. [github](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)

**Other limits of the model:** other database engines may choose victims differently. PostgreSQL's policy can also change: a patch proposing to replace the 0 to 5 use count was posted in 2026. This unit follows the README's use-count design, so check the source for your version. [postgresql](https://www.postgresql.org/message-id/attachment/199637/v4-0002-Replace-the-usage_count-clock-sweep-with-a-coolin.patch)

---

### Contrasting Cases

Each case asks what happens when the hand reaches a frame, or when a page is wanted.

| Case | State | Outcome | Deciding feature |
| --- | --- | --- | --- |
| A. Clean and cold | `P1 p0 u0` | Reuse at once, no write | Nothing would be lost |
| B. Dirty and cold | `P2 p0 u0 D` | `write()`, then reuse | Memory holds newer bytes |
| C. Dirty but warm | `P2 p0 u3 D` | Lower to `u2`, move on | Dirtiness alone forces no write now |
| D. Pinned | `P3 p1 u1` | Skip | It is in use |
| **Non-example** | P2 only in the OS page cache | Not a buffer hit | That copy is not in a database frame: it has no pin or use count, and it must be read into the pool |

---

### Exit Check (Unassisted Production)

Answer all four without looking back. Move on when you can give the reason as well as the result.

> [!question] 1. Mechanism recall  
> Explain what a pin count, a dirty mark and a use count each control.

> [!check]- Answer & Why
>
> - **Pin count:** whether the frame may be reused at all right now.
> - **Dirty mark:** whether the page must be written before the frame is reused.
> - **Use count:** how many sweep visits the unpinned page can survive before it becomes a victim.
>
> They are independent questions. A page can be dirty and unpinned, or clean and pinned. If these blur together, revisit the Contrasting Cases.

> [!question] 2. Discrimination  
> Classify each as true or false, and say why.
>
> - (a) A hit can happen on a dirty page.
> - (b) Releasing a page writes it out.
> - (c) A miss on a full pool always causes a write.

> [!check]- Answer & Why
>
> - (a) **True.** The frame holds the newest version, so it is the right one to use.
> - (b) **False.** Releasing only lowers the pin count. The dirty mark remains.
> - (c) **False.** A write is forced only if the chosen victim is dirty.

> [!question] 3. Novel transfer  
> Start: F0 `P7 p0 u0 D`, F1 `P8 p1 u1`, F2 `P9 p0 u1`, hand at F1.  
> First get P9 and release it. Then get P6 and keep it pinned.  
> Give the victim, the writes, the final frames and the hand position.

> [!check]- Answer & Why
>
> 1. **P9** is a hit. After release it is `p0 u2`. A hit does not move the hand.
> 2. **P6** is a miss:
>    - F1 is pinned, so skip it.
>    - F2 drops from `u2` to `u1`.
>    - F0 is unpinned with `u0`, so **P7 is the victim**.
> 3. P7 is dirty, so `write()` it before loading P6.
>
> **Final:** F0 `P6 p1 u1`, F1 `P8 p1 u1`, F2 `P9 p0 u1`, hand at F1.
>
> P7 was the only dirty page and was also the coldest. It left because of its use count, not because it was dirty.

> [!question] 4. Spiral link: `write()`, the page cache and `fsync`  
> A dirty victim is evicted with a successful `write()`. Then the power fails before any `fsync` or OS writeback. Is that new page image guaranteed to be on the drive? Is a later buffer miss before the power failure guaranteed to read the drive?

> [!check]- Answer & Why  
> **No to both.**
>
> - `write()` only placed the bytes in the OS page cache, which is volatile. The new image can be lost. A committed change must then be recovered from durable log information.
> - Before the failure, a miss could be served from that same OS cache without a drive read.
>
> If this was hard, revisit the layers diagram, because this answer depends on keeping the three storage places separate.

---

### Retention Anchors

**Primitives**

- **Frame:** a memory slot holding one page.
- **Pin:** in use, so the frame cannot be reused.
- **Dirty:** changed since it was last written out.
- **Clock-sweep:** skip pinned frames, wear down use counts, take the first unpinned frame at zero.

**Causal edges**

- A miss with a full pool forces the choice of a victim.
- A dirty victim forces a `write()` before reuse.
- Repeated use raises protection from eviction.
- Deferring writes lets several changes share one page write.
- A large sequential scan uses a ring to protect other pages.

**Refuted**

- "Statement finished, so the data page is on the drive." Finishing does not write or sync the page by itself.
- "Buffer miss, so the drive was read." The OS cache may supply the page.
