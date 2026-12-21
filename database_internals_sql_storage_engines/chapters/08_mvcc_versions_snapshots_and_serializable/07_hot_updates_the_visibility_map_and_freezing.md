## HOT Updates, the Visibility Map and Freezing

### Advance Organizer

**Where you are:** this is the last unit on MVCC (multi-version concurrency control), where an update writes a *new version* of a row and leaves the old one in place.

**Refreshers:**

- **Dead tuples and vacuum:** a dead tuple is an old row version that no transaction can still need, and `VACUUM` makes its space reusable.
- **Covering, partial and expression indexes:** an index can carry extra columns (`INCLUDE`), cover only rows matching a `WHERE` condition, or store a computed value such as `lower(email)`.

**Problems solved here:**

| Question | Mechanism |
| --- | --- |
| Must every update write to every index? | Heap-only tuple (HOT) update |
| Can a query answer from an index without reading the table? | Visibility map |
| What happens when the transaction id counter goes all the way round? | Freezing |

Words used throughout: the **heap** is the table's own storage, made of 8 KiB **pages**. A **slot** (line pointer) is a numbered entry in a page that says where a row version sits. So `(0,79)` means page 0, slot 79.

Outputs below come from PostgreSQL 16. Where PostgreSQL 19 differs in a way that matters, the text says so.

> [!question] Entry Prediction  
> A table `riders(id, city, phone, battery)` has two indexes: the primary key on `id`, and an index on `city` that also carries `phone` (`INCLUDE (phone)`). The table was just vacuumed, and its pages have plenty of free space.
>
> You run `UPDATE riders SET battery = 50 WHERE id = 4;`, then a query that reads only `city` and `phone` through the second index, returning 100 rows.
>
> 1. How many **new index entries** did the update write?
> 2. Will the query need to visit the **table** at all?

> [!check]- Answer & Why
>
> 1. **None.** No indexed value changed and the page had room, so this is a HOT update.
> 2. **Yes.** The update changed page 0, so PostgreSQL can no longer assume every row version on that page is visible to everyone. In the run below, 8 of the 100 index entries point into page 0, and each one needs a table visit.
>
> If you answered "no visit, because the index was not touched", you joined two separate things. **Writing** the index and **trusting** the table page are independent.

### Concrete-to-Abstract Model

#### Part 1: one update, traced

Run this in a disposable database as a superuser (the inspection extension requires it).

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
DROP TABLE IF EXISTS riders;
CREATE TABLE riders (
  id int PRIMARY KEY, city text NOT NULL,
  phone text NOT NULL, battery int NOT NULL
) WITH (fillfactor = 50);   -- inserts fill each page only about half
CREATE INDEX riders_city_idx ON riders (city) INCLUDE (phone);
INSERT INTO riders
SELECT g, 'city' || (g % 10), '0917-' || g, 100
FROM generate_series(1, 1000) g;
VACUUM riders;

UPDATE riders SET battery = 99 WHERE id = 1;

SELECT lp AS slot, t_ctid
FROM heap_page_items(get_raw_page('riders', 0))
WHERE lp IN (1, 79);
```

```text
 slot | t_ctid
------+--------
    1 | (0,79)     <- old version: "my successor is at page 0, slot 79"
   79 | (0,79)     <- newest version: points to itself
```

Page 0 held rows 1 to 78 in slots 1 to 78. The new version of row 1 took slot 79 **on the same page**. `t_ctid` is the field in a row version's header that points to the next version.

```mermaid
flowchart LR
  PK["Primary key entry: id = 1"] --> S1
  CI["City index entry: city1"] --> S1
  subgraph P0["Heap page 0"]
    S1["Slot 1: old version, battery 100"] -->|t_ctid| S79["Slot 79: new version, battery 99"]
  end
```

**Why no index write is needed:** both index entries still carry correct values, and both still lead to page 0, slot 1. A reader arrives there, follows the link, and applies the usual visibility test to pick its version.

The new version has no index entry of its own. It is a **heap-only tuple**, and this kind of update is a **heap-only tuple (HOT) update**.

There is a second benefit. Once nobody needs the old version, ordinary page access (even a `SELECT`) can remove its data without waiting for `VACUUM`. This is called **pruning**. Slot 1 stays behind as a **redirect** to slot 79, so the index entries remain valid.

#### The HOT rule

A HOT update needs **both**:

1. **No change** to the value of any column used by a non-summarizing index.
2. **Room on the same page** for the new version.

"Used by an index" is wider than the key list:

| How the index uses the column | Does changing it block HOT? |
| --- | --- |
| Key column | Yes |
| `INCLUDE` column | Yes |
| Input to an expression, such as `lower(email)` | Yes |
| Column in a partial index's `WHERE` | Yes |
| Only used by a **summarizing** index | No |

A **summarizing index** stores a summary for a range of pages (for example, the smallest and largest value) instead of one entry per row. The only one built into PostgreSQL is called **BRIN**. A HOT update may still have to update that summary.

Three updates, checked with this counter query (`n_tup_hot_upd` counts HOT updates):

```sql
SELECT n_tup_upd, n_tup_hot_upd
FROM pg_stat_xact_user_tables WHERE relname = 'riders';
```

Run each update inside `BEGIN; ... COMMIT;`, query before the `COMMIT`, and watch how much each counter grows.

| Update (each on a page with room) | HOT? | Why |
| --- | --- | --- |
| `SET battery = 99 WHERE id = 1` (done above) | Yes | `battery` is in no index |
| `SET phone = 'new' WHERE id = 2` | **No** | `phone` is an `INCLUDE` column |
| `SET city = city WHERE id = 3` | Yes | named in `SET`, but the value did not change |

A non-HOT update adds an entry for the new version to **each index that covers the row**, including indexes whose columns did not change. (A partial index covers only rows matching its `WHERE`.)

#### Part 2: the visibility map

Index entries carry no `xmin` or `xmax`. An index alone cannot tell whether your snapshot may see a row.

The **visibility map** is a small side file with two bits for each heap page:

- **all-visible:** every row version on this page is visible to all current and future transactions, until the page is modified again.
- **all-frozen:** every row version on this page is also frozen (Part 3).

An index-only scan checks the all-visible bit before deciding whether to visit the page.

```mermaid
flowchart TD
  E["Matching index entry, pointing to page N"] --> Q{"Is page N marked all-visible?"}
  Q -->|yes| R["Return values from the index"]
  Q -->|no| H["Visit heap page N and run the visibility test"]
  W["Insert, update or delete on page N, HOT included"] -->|clears the bit| Q
  V["VACUUM, once everything is visible to all"] -->|sets the bit| Q
```

Continue the experiment. The `SET` lines steer PostgreSQL toward the index for this tiny demo table.

```sql
VACUUM riders;
SET enable_seqscan = off;
SET enable_bitmapscan = off;

EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT city, phone FROM riders WHERE city = 'city4';

UPDATE riders SET battery = 50 WHERE id = 4;
-- run the EXPLAIN again, then:
VACUUM riders;
-- and run the EXPLAIN a third time
```

`Heap Fetches` counts the index entries that forced a table visit. Trimmed to the lines that matter:

| Moment | Plan node | Heap Fetches |
| --- | --- | --- |
| After `VACUUM` | Index Only Scan | 0 |
| After the HOT update of row 4 | Index Only Scan | 8 |
| After `VACUUM` again | Index Only Scan | 0 |

**Why 8?** Page 0 holds ids 1 to 78. The ids in `city4` on that page are 4, 14, 24, 34, 44, 54, 64 and 74. One update to one row cleared the bit for the **whole page**, so all 8 entries must check the heap.

A cleared bit means "not known", not "something is invisible". Queries stay correct and only do extra reading.

**Version note:** in PostgreSQL 16, `VACUUM` is the routine way these bits get set (`COPY ... FREEZE` can also set them while loading). PostgreSQL 19 additionally lets ordinary table reads set the all-visible bit when they prune or inspect a page. This is opportunistic, so do not count on it for any particular page.

#### Part 3: freezing

Each transaction that changes data gets a **transaction id** (XID). The XID stored in a row header is a **32-bit** number: $2^{32} \approx 4.29$ billion values, after which the counter wraps to the start.

So "older" cannot mean "smaller". PostgreSQL treats the ids as a **circle**: half of it counts as the past, and half as the future.

Here is a toy version with only 16 ids. To judge a row, count the steps clockwise $d$ from its `xmin` to the current id:

- $d$ from 1 to 7: the row's creator is in the **past**.
- $d$ from 9 to 15: it appears to be in the **future**.
- $d = 8$: the edge between them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 350" width="100%" style="max-width:460px" role="img" aria-label="Circle of 16 transaction ids with current id 12; a row with xmin 3 is 9 steps behind and falls in the apparent future" fill="none" stroke="currentColor" font-family="sans-serif" font-size="12">  
<title>Transaction id circle (svg_diagram)</title>  
<circle cx="200" cy="170" r="120" stroke-opacity="0.3" />  
<g fill="currentColor" fill-opacity="0.25">  
<circle cx="310.9" cy="215.9" r="16" /><circle cx="284.9" cy="254.9" r="16" /><circle cx="245.9" cy="280.9" r="16" /><circle cx="200" cy="290" r="16" /><circle cx="154.1" cy="280.9" r="16" /><circle cx="115.1" cy="254.9" r="16" /><circle cx="89.1" cy="215.9" r="16" />  
</g>  
<g stroke-dasharray="4 3">  
<circle cx="89.1" cy="124.1" r="16" /><circle cx="115.1" cy="85.1" r="16" /><circle cx="154.1" cy="59.1" r="16" /><circle cx="200" cy="50" r="16" /><circle cx="245.9" cy="59.1" r="16" /><circle cx="284.9" cy="85.1" r="16" /><circle cx="310.9" cy="124.1" r="16" />  
</g>  
<circle cx="310.9" cy="124.1" r="21" stroke-width="2" />  
<circle cx="80" cy="170" r="17" stroke-width="4" />  
<circle cx="320" cy="170" r="16" stroke-dasharray="1 3" />  
<g fill="currentColor" stroke="none" text-anchor="middle">  
<text x="200" y="54">0</text><text x="245.9" y="63">1</text><text x="284.9" y="89">2</text><text x="310.9" y="128">3</text><text x="320" y="174">4</text><text x="310.9" y="220">5</text><text x="284.9" y="259">6</text><text x="245.9" y="285">7</text><text x="200" y="294">8</text><text x="154.1" y="285">9</text><text x="115.1" y="259">10</text><text x="89.1" y="220">11</text><text x="80" y="174">12</text><text x="89.1" y="128">13</text><text x="115.1" y="89">14</text><text x="154.1" y="63">15</text>  
<text x="375" y="115">row xmin = 3</text><text x="33" y="174">now</text>  
<text x="200" y="150">3 to 12 clockwise</text><text x="200" y="168">d = 9</text><text x="200" y="186">looks like the future</text>  
<text x="210" y="335">shaded = past · dashed = future · dotted = edge</text>  
</g>  
</svg>

A row committed long ago at id 3 would suddenly look "not created yet" and **vanish from queries**, although its bytes are still on disk. This failure is called **wraparound**.

**Freezing** prevents it. `VACUUM` sets a flag in the header of a sufficiently old row version that means "the creator committed, and everyone can see this; do not compare ids". The `xmin` number itself is preserved.

```sql
SELECT xmin FROM riders WHERE id = 7;   -- note the number
VACUUM (FREEZE) riders;                 -- freeze now, without waiting for age
SELECT xmin, age(xmin) FROM riders WHERE id = 7;
```

`xmin` is the same before and after. `age(xmin)` reports how many ids behind the current one it is, but a frozen row no longer depends on that distance.

#### The abstract rule

> **Invariant:** every row version must be frozen (or removed as dead) before its XID falls half the circle, about $2^{31} \approx 2.1$ billion ids, behind the current one.

PostgreSQL defends this in stages:

| Condition | Response |
| --- | --- |
| A table's oldest unfrozen XIDs exceed `autovacuum_freeze_max_age` (default 200 million) | Forced autovacuum, even if autovacuum is switched off |
| 100 million ids of safety left (PostgreSQL 19; 16 waits until 40 million) | Warnings |
| Fewer than 3 million left | New XIDs are refused: reads continue, data changes fail |

The two visibility map bits divide the work. A routine vacuum can skip all-visible pages. A vacuum that is catching up on freezing must still visit pages that are all-visible but **not** all-frozen. It can skip all-frozen ones.

### Worked → Faded Practice + Misconception Repair

#### The three-step procedure

For any update, ask:

1. **Columns:** did the value of a column used by a non-summarizing index change?
2. **Room:** does the new version fit on the same page?
3. **Map:** the page was modified, so its all-visible bit is cleared, whatever steps 1 and 2 said.

#### Worked example: Misconception 1

> **Claim:** "Updating an unindexed column never touches any index."

```sql
DROP TABLE IF EXISTS packed;
CREATE TABLE packed (id int PRIMARY KEY, battery int NOT NULL);
INSERT INTO packed SELECT g, 100 FROM generate_series(1, 1000) g;
VACUUM packed;                               -- 5 pages, first four full
UPDATE packed SET battery = 99 WHERE id = 1;
SELECT ctid FROM packed WHERE id = 1;        -- (4,97)
```

| Step | Reasoning | Result |
| --- | --- | --- |
| Columns | `battery` is in no index | HOT still possible |
| Room | Page 0 is full (default fillfactor 100), so the version moved to page 4 | **Not HOT** |
| Indexes | The primary key needs an entry leading to `(4,97)` | **Index written** |
| Map | Heap pages were modified | Bits cleared |

**The claim is false.** An unindexed column is only half the condition. A BRIN index is a second exception, since even a HOT update may need to update its summary.

Now run `UPDATE packed SET battery = 98 WHERE id = 1;`. This one **is** HOT, because the row now lives on page 4, which has room. HOT is decided **per update**, not once per table.

Lowering **fillfactor** (the percentage of each page that inserts are allowed to fill) leaves room for new versions. The price is more pages for the same rows. It raises the chance of HOT but does not guarantee it.

#### Faded practice A: HOT or not?

```sql
CREATE TABLE parcels (
  id int PRIMARY KEY, status text NOT NULL,
  due date NOT NULL, seen_at timestamptz NOT NULL
) WITH (fillfactor = 50);
CREATE INDEX parcels_open_due ON parcels (due) WHERE status = 'open';
CREATE INDEX parcels_seen_brin ON parcels USING brin (seen_at);
```

Assume every page has room.

> [!question] Fill in the blanks
>
| Update | Changed column used how? | HOT? | Index work |
| --- | --- | --- | --- |
| (a) `SET seen_at = now()` | BRIN only | ____ | ____ |
| (b) `SET status = 'returned'` on a row that was `'closed'` | ____ | ____ | ____ |

> [!check]- Answer & Why  
> **(a)** HOT. BRIN is summarizing, so it does not block HOT. The BRIN summary may need updating, but the primary key gets no new entry.
>
> **(b)** `status` appears in a partial index's `WHERE`, so this is **not HOT**, even though the row is outside that index both before and after. The rule asks whether a referenced column changed, not whether this row's membership changed. New entries go into the primary key index, and BRIN is maintained as needed. `parcels_open_due` gets none, because the row is not `'open'`.

#### Faded practice B: who is holding the map back?

Session A runs `BEGIN ISOLATION LEVEL REPEATABLE READ; SELECT count(*) FROM riders;` and stays open. Session B then updates row 4 and runs `VACUUM riders;`.

> [!question] Predict  
> Will page 0 be marked all-visible after B's `VACUUM`? What changes after A commits and `VACUUM` runs again?

> [!check]- Answer & Why  
> **No, then yes.** A's snapshot was taken before B's update, so the new version is not visible to *all* transactions, and the old one cannot be removed. This is the removal horizon again. In a test run, 12 of 13 pages were all-visible while A was open, and 13 of 13 after A committed and `VACUUM` ran again.
>
> So one forgotten open transaction can cause dead tuples **and** extra heap fetches. An old enough one also holds back freezing.

#### Misconception 2

> **Claim:** "Transaction ids can never run out."

The counter does wrap and reuse numbers, but reuse is safe only if old rows have been frozen. The safe distance is what can run out.

At 1,000 data-changing transactions per second:

$$
\frac{2^{31}}{1000} \approx 2{,}147{,}484 \text{ seconds} \approx 24.9 \text{ days}
$$

A busy system left unable to freeze can reach the limit in under a month, and PostgreSQL then stops accepting changes to protect the data.

### Exit Check (Production & Transfer)

Answer from memory before opening each key.

> [!question] 1. Explain the causal chain  
> `users(id, email, last_login)` has a primary key and an index on `email`. `last_login` is updated constantly, and most updates are HOT. A developer adds an index on `last_login` for a report. Explain what changes for later updates, and which indexes are affected.

> [!check]- Answer & Why  
> `last_login` is now used by a non-summarizing index, so an update that changes it can no longer be HOT, however much room the page has. Each such update adds an entry to **all three** indexes, including `email` and the primary key, whose values did not change. This means more index writes, more WAL and more dead index entries to vacuum, so more risk of bloat.
>
> The all-visible bit was already being cleared by the HOT updates. The new damage is the index write work, not the clearing of the bit.

> [!question] 2. Transfer to a new case  
> An `events` table only ever receives `INSERT`s. A colleague says: "No updates or deletes means no dead tuples, so it never needs `VACUUM`." Evaluate this.

> [!check]- Answer & Why  
> Having few or no dead tuples removes only **one** reason to vacuum (rolled-back inserts would still leave some). Two remain:
>
> - **Visibility map:** newly inserted pages need the all-visible bit before index-only scans can skip the heap. PostgreSQL 19 reads can set some of these bits, but not as a guarantee.
> - **Freezing:** inserted rows carry ordinary XIDs that age. They must be frozen before they fall half the circle behind.

> [!question] 3. Compute and interpret  
> A server runs 500 data-changing transactions per second. A table is completely frozen now, then receives new rows. About how long until those rows reach the 200 million age that forces an autovacuum? Is data lost at that moment?

> [!check]- Answer & Why  
> $200{,}000{,}000 / 500 = 400{,}000$ seconds, about **4.6 days**.
>
> No data is lost. This is an early safety trigger, far below the roughly 2.1 billion limit (about 49.7 days at this rate). The gap is the time available for vacuum to finish. Treat it as routine maintenance, and investigate anything that stops it from completing.

### Retention Anchors

**Core primitives**

- **HOT update:** the new version stays on the same page and gets no new entry in non-summarizing indexes.
- **Visibility map:** two bits per heap page, all-visible and all-frozen.
- **Freezing:** flags an old row version as visible without comparing XIDs.

**Causal edges**

- Indexed values unchanged **and** same-page room → HOT → fewer index writes.
- Any change to a page → all-visible bit cleared → index-only scans visit the heap.
- Vacuum → bit set again, once all versions on the page are visible to everyone.
- Old snapshot → cleanup, map bits and freezing can all be held back.
- No freezing → XIDs age toward half the circle → writes are eventually refused.

**Boundary conditions**

- "Unindexed column" does not mean HOT: the page may be full.
- `INCLUDE`, expression and partial-predicate columns count as indexed.
- BRIN does not block HOT, but may still be written.
- HOT does **not** preserve the all-visible bit.
- "Index Only Scan" does not mean zero table reads: check `Heap Fetches`.

**Next:** ch09.it01 looks at how PostgreSQL arranges plan nodes such as Index Only Scan into a tree and pulls rows through it.

Sources: PostgreSQL documentation on [heap-only tuples](https://www.postgresql.org/docs/19/storage-hot.html), [routine vacuuming](https://www.postgresql.org/docs/19/routine-vacuuming.html) and [index-only scans](https://www.postgresql.org/docs/19/indexes-index-only-scans.html); [PostgreSQL 19 release announcement](https://www.postgresql.org/about/news/postgresql-19-released-3449/).
