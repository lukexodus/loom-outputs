## Choosing an Access Path

### Advance Organizer

**Where you are.** You can trace a B+tree search, design an index, and read page counts from EXPLAIN. This unit asks the next question: **when an index exists, should the database use it?**

**Three refreshers:**

- **B+Tree search (ch05.it01):** a few steps down from the root reach a leaf, and linked leaves let you walk entries in key order.
- **Covering, partial and expression indexes (ch05.it05):** if the index holds every value a query needs, the query may avoid the table (the *heap*), but a column missing from the index normally forces a heap visit.
- **First EXPLAIN (ch04.it05):** `shared hit` counts page requests found in PostgreSQL's memory, and `read` counts pages it had to request from outside that memory.

**Problem solved.** An **access path** is the route a query takes to get rows out of a table. You will learn to predict which of three routes PostgreSQL picks, and why.

> [!question] Entry Prediction  
> A table has 1,000,000 rows on 17,242 pages, about 58 rows per page. A query matches **1% of the rows**, scattered randomly through the table.
>
> 1. About what share of the *pages* holds at least one matching row: 1%, 10%, or over 40%?
> 2. Will PostgreSQL follow the index one row at a time, or do something else?
>
> Write both answers down before continuing.

> [!check]- Answer & Why  
> **Over 40%** (about 44%). Each page has 58 chances to contain a match, so a small share of rows spreads across a large share of pages.
>
> PostgreSQL does something else: in the run below it chose a **bitmap heap scan**, which first collects the matching locations and then visits each needed page once.

---

### Concrete-to-Abstract Model

#### Step 1: a table small enough to trace

The heap has 6 pages with 4 rows each. The query is:

```sql
SELECT note FROM toy WHERE code < 50;
```

An index on `code` finds five matching entries. In key order, each points to a record id (page, slot):

| Index order | code | record id |
| --- | --- | --- |
| 1st | 11 | (5, 2) |
| 2nd | 17 | (2, 3) |
| 3rd | 23 | (5, 1) |
| 4th | 31 | (3, 4) |
| 5th | 46 | (2, 1) |

**Route A, follow the index.** Fetch heap pages in the order the entries arrive: `5 → 2 → 5 → 3 → 2`. That is five page requests for only three different pages, jumping back and forth.

**Route B, collect first.** Read all five entries, then group them by page: page 2 has slots {1, 3}, page 3 has {4}, page 5 has {1, 2}. Visit `2 → 3 → 5`. Each page is visited once, in ascending order.

**Route C, ignore the index.** Read `1 → 2 → 3 → 4 → 5 → 6` and test all 24 rows.

#### Step 2: the three routes as a picture

```mermaid
flowchart TD
    Q["Query: WHERE code < 50"] --> A1["Index Scan: take one index entry"]
    A1 --> A2["Fetch its heap page now"]
    A2 -->|"next entry, maybe an earlier page"| A1
    Q --> B1["Bitmap Index Scan: collect ALL matching locations"]
    B1 --> B2["Mark them in a map ordered by page"]
    B2 --> B3["Bitmap Heap Scan: visit marked pages once, ascending"]
    Q --> C1["Seq Scan: read every page in order"]
    C1 --> C2["Test every row against the predicate"]
```

#### Step 3: name the three ideas

**Selectivity** is the fraction of a table's rows that satisfy the predicate. Here it is $5/24$, about 21%. This unit says **matching fraction**, because "highly selective" confusingly means a *small* fraction.

A **random heap fetch** is a trip to whichever heap page an index entry names, in no helpful order. Recall from ch00.it04 that scattered trips to storage usually cost more than reading neighbouring blocks in sequence.

A **bitmap heap scan** is Route B. The "bitmap" is a compact in-memory checklist of which pages, and which slots on them, matched. It appears in a plan as two steps: `Bitmap Index Scan` builds the checklist and `Bitmap Heap Scan` uses it.

Route B has two costs of its own. It must build the checklist before returning the first row, and it returns rows in page order, so the index's key order is lost.

#### Step 4: scale it up with pencil arithmetic

Suppose matches are scattered randomly and the matching fraction is 1%.

1. One row does **not** match with chance 0.99.
2. A page of 58 rows has no match only if all 58 miss: 0.99 multiplied by itself 58 times, about 0.56.
3. So a page has at least one match with chance $1 - 0.56 = 0.44$.
4. Pages needed: $0.44 \times 17{,}242 \approx 7{,}600$.

The same steps for other fractions:

| Matching fraction | Matching rows (heap fetches for Route A, at most) | Different pages with a match (Route B) | Pages for Route C |
| --- | --- | --- | --- |
| 0.001% | 10 | about 10 | 17,242 |
| 0.1% | 1,000 | about 970 | 17,242 |
| 1% | 10,000 | about 7,600 | 17,242 |
| 5% | 50,000 | about 16,400 | 17,242 |
| 30% | 300,000 | about 17,242 | 17,242 |

**Invariant.** As the matching fraction grows:

- Route A's heap fetches keep growing with the number of **rows**.
- Route B's page visits stop growing at the number of **pages**.
- Route C reads every page no matter how many rows match.

So expect **Index Scan → Bitmap Heap Scan → Seq Scan**.

#### Step 5: why page counts are not the whole story

The **planner** is the part of PostgreSQL that picks the route. It gives each candidate a **cost**, an estimated price in abstract units (not milliseconds), and picks the cheapest.

By default, a page read in sequence is priced at 1, a randomly fetched page at 4, and examining rows adds small charges. For a bitmap scan, the price per page slides from near 4 toward 1 as the marked pages get denser.

You can reproduce the Seq Scan price by hand. Each row costs 0.01 to handle and 0.0025 to test:

$$
17{,}242 \times 1 + 1{,}000{,}000 \times (0.01 + 0.0025) = 29{,}742
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: build the table and test the prediction

Use your disposable, resettable database. Save this as `setup.sql` and run `psql -d yourdb -f setup.sql`, replacing `yourdb` with its name.

```sql
DROP TABLE IF EXISTS events;
SELECT setseed(0.42);              -- makes the "random" data repeatable
CREATE TABLE events (id int, code int, pad char(100));
INSERT INTO events
SELECT g,                          -- 1, 2, 3 ... stored in that order
       floor(random() * 1000000)::int,  -- scattered whole numbers
       'x'                         -- filler that makes rows wider
FROM generate_series(1, 1000000) AS g;  -- produces 1,000,000 numbers
CREATE INDEX events_code_idx ON events (code);
CREATE INDEX events_id_idx ON events (id);
VACUUM ANALYZE events;  -- tidies up and refreshes the planner's row estimates
```

Because `code` is random from 0 to 999,999, `code < N` matches about `N` rows. Save the next block as `paths.sql` and run it the same way.

```sql
SET max_parallel_workers_per_gather = 0;  -- one process, simpler plans
SET jit = off;                            -- no on-the-fly compiling
EXPLAIN (ANALYZE, BUFFERS) SELECT count(pad) FROM events WHERE code < 3;
EXPLAIN (ANALYZE, BUFFERS) SELECT count(pad) FROM events WHERE code < 10000;
EXPLAIN (ANALYZE, BUFFERS) SELECT count(pad) FROM events WHERE code < 800000;
```

`count(pad)` is deliberate: `pad` is not in the index, so matching rows must be fetched from the heap.

#### Read the three plans

These are trimmed results from PostgreSQL 16 with default settings. Your timings will differ, and other versions print some lines differently.

```text
-- code < 3
Index Scan using events_code_idx  (cost=0.42..16.48 rows=3) (actual rows=3)
  Buffers: shared hit=6

-- code < 10000
Bitmap Heap Scan on events  (cost=177.98..15722.32 rows=10007) (actual rows=9937)
  Heap Blocks: exact=7548
  ->  Bitmap Index Scan on events_code_idx  (actual rows=9937)

-- code < 800000
Seq Scan on events  (cost=0.00..29742.00 rows=799078) (actual rows=798932)
  Filter: (code < 800000)
  Rows Removed by Filter: 201068
```

Annotated, one step at a time:

1. **3 rows → Index Scan.** A few direct fetches are cheap, and building a checklist would be extra work.
2. **9,937 rows → Bitmap Heap Scan.** `Heap Blocks: exact=7548` is the number of heap pages visited. The pencil estimate was about 7,600.
3. **`exact`** means the checklist kept individual slots. If it outgrows its memory limit (`work_mem`), some pages are remembered only as whole pages (`lossy`) and every row on them is re-tested. That re-test is what a `Recheck Cond` line is for.
4. **798,932 rows → Seq Scan.** Nearly every page is needed, so reading straight through is cheapest. The cost matches your hand calculation of 29,742.

#### Force each route and compare

The planner shows only its winner. To see a loser, switch off the other routes **for your session, as an experiment**:

| To observe | Run first |
| --- | --- |
| Index Scan | `SET enable_seqscan = off; SET enable_bitmapscan = off;` |
| Bitmap Heap Scan | `SET enable_seqscan = off; SET enable_indexscan = off;` |
| Seq Scan | `SET enable_indexscan = off; SET enable_bitmapscan = off;` |

Run `RESET ALL;` between experiments, then repeat the first two `SET` lines of `paths.sql`.

Results from one test machine (times are averages of five runs; page requests include index pages):

| Matching rows | Index Scan | Bitmap Heap Scan | Seq Scan | Planner chose |
| --- | --- | --- | --- | --- |
| 9 | 12 pages, 0.02 ms | 12 pages, 0.03 ms | 17,242 pages, 45 ms | Bitmap |
| 947 | 952 pages, 0.7 ms | 925 pages, 1.4 ms | 17,242 pages, 52 ms | Bitmap |
| 9,937 | 9,963 pages, 7 ms | 7,574 pages, 15 ms | 17,242 pages, 51 ms | Bitmap |
| 49,818 | 49,940 pages, 36 ms | 16,469 pages, 39 ms | 17,242 pages, 56 ms | Bitmap |
| 299,786 | 300,494 pages, 239 ms | 17,963 pages, 97 ms | 17,242 pages, **70 ms** | Bitmap |
| 798,932 | 800,803 pages, 793 ms | 19,159 pages, 164 ms | 17,242 pages, **110 ms** | Seq |

Notice that the planner was **not always fastest**. At about 10,000 rows the plain Index Scan measured faster, and at about 300,000 the Seq Scan did. Cost is an estimate made before running, and it can price page fetches too high or too low for your machine.

#### Faded example: your turn

A table has 20,000 pages with 50 rows each. A query matches 2% of rows, randomly scattered. You are told that 0.98 multiplied by itself 50 times is about 0.36.

> [!question] Fill in the missing steps
>
> - Step 1 (done): total rows $= 20{,}000 \times 50 = 1{,}000{,}000$.
> - Step 2 (done): matching rows $= 2\% \times 1{,}000{,}000 = 20{,}000$.
> - Step 3: share of pages with at least one match = ____
> - Step 4: pages a bitmap heap scan visits = ____
> - Step 5: if the 20,000 matches were instead packed side by side, pages needed = ____

> [!check]- Answer & Why
>
> - **Step 3:** $1 - 0.36 = 0.64$. We count the pages with *no* match, then take the rest.
> - **Step 4:** $0.64 \times 20{,}000 = 12{,}800$ pages (about 12,700 without rounding 0.36). That is far fewer than 20,000 separate fetches, but still most of the table.
> - **Step 5:** $20{,}000 / 50 = 400$ pages. The matching fraction is unchanged, yet physical placement cuts the pages by about 32 times.

#### Misconception repair

**"Using an index is always faster."** It is not. At about 800,000 matching rows, the forced Index Scan made about 800,000 page requests and took 793 ms. The Seq Scan made 17,242 and took 110 ms. The index path kept returning to pages it had already visited.

**"A Seq Scan proves something is broken."** It does not. It is a sensible choice when most rows match, or when the table is so small that a detour through an index saves nothing.

A Seq Scan *deserves investigation* when it returns very few rows and discards a huge number (`Rows Removed by Filter`). Then ask whether a suitable index exists and whether the predicate can use it.

The `enable_...` switches are for diagnosis. Leaving one off to hide a plan you dislike affects other queries in that session too.

#### Boundary: what moves the crossover points

**Physical row order.** `id` was inserted in order, so matching ids sit together. For 10,000 rows:

| Predicate | Placement | Route | Page requests |
| --- | --- | --- | --- |
| `id <= 10000` | packed | Index Scan | 203 |
| `code < 10000` | scattered | Bitmap Heap Scan | about 7,574 |

On this setup, `id` kept an Index Scan even at 60% of the table and switched to Seq Scan by 70%. `code` had already switched to Seq Scan at 50%.

**Cost settings.** `random_page_cost` is the price of a random page. After `SET random_page_cost = 1.1;`, this test kept the Index Scan for 100 rows (previously Bitmap) and still used Bitmap at 500,000 rows (previously Seq).

**Caching.** A page already in memory is much cheaper to fetch than one that must come from storage. Timings can change between a first and second run while the chosen plan stays the same.

**Other factors.** Row width, table size, out-of-date row estimates, `ORDER BY` and `LIMIT` can all change the winner. Do not memorise a percentage such as "indexes stop helping at 10%".

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> Why can a query matching only 1% of rows need over 40% of a table's pages? How does that change the best route?

> [!check]- Answer & Why  
> Each page holds many rows (58 here), so it has many chances to contain at least one match. Scattered matches therefore spread across many pages.
>
> A plain Index Scan may jump between those pages and request the same page repeatedly. A bitmap heap scan groups matches by page and visits each needed page once, in order. As nearly all pages become necessary, the checklist stops saving enough to justify itself and a Seq Scan wins.

> [!question] 2. Transfer to a new table  
> `readings` has 500,000 pages with 40 rows each. Rows are appended in time order, and readings from all sensors arrive mixed together. Both `recorded_at` and `sensor_id` are indexed.
>
> Query A selects a time range matching 2% of rows. Query B selects a group of sensors, also matching 2%. Both need a column that is in neither index.
>
> Estimate the heap pages each needs and predict the likely route. (0.98 multiplied by itself 40 times is about 0.45.)

> [!check]- Answer & Why  
> **Query A:** matches are packed by time, so about $2\% \times 500{,}000 = 10{,}000$ pages. An **Index Scan** is likely, because successive entries mostly point to the same or the next page.
>
> **Query B:** matches are scattered. The share of pages is $1 - 0.45 = 0.55$, about 275,000 pages. A **bitmap heap scan** is likely, because it avoids repeat visits while skipping about 45% of the table.
>
> These are predictions to test with `EXPLAIN (ANALYZE, BUFFERS)`, since cost settings and row estimates can move the choice. The key point is that equal matching fractions can require very different work.

> [!question] 3. Diagnose two plans  
> Each query runs on a 1,000,000-row table and shows a Seq Scan.
>
> - **P:** `actual rows=8`, `Rows Removed by Filter: 999992`
> - **Q:** `actual rows=850000`, `Rows Removed by Filter: 150000`
>
> Which would you investigate, and what would you check?

> [!check]- Answer & Why  
> **Investigate P.** It examined a million rows to keep 8. Check for an index on the filtered column, whether column order or an expression prevents its use, and whether the planner's row estimate is far from 8. Then measure again after any change. A query that runs rarely may still not justify the upkeep of a new index.
>
> **Q is expected.** It keeps 85% of the table, so reading straight through is very likely the efficient route.

---

### Retention Anchors

**Core primitives**

- **Matching fraction (selectivity):** matching rows ÷ all rows.
- **Random heap fetch:** a trip to whatever page the next index entry names.
- **Bitmap heap scan:** collect locations, then visit each marked page once in page order.

**Causal edges**

- More matching rows → more heap fetches for a plain Index Scan.
- Scattered matches → more distinct pages touched.
- Many matches per needed page → bitmap grouping avoids repeat visits.
- Nearly all pages needed → Seq Scan becomes attractive.
- Matches packed together → Index Scan stays competitive much longer.

**Boundary conditions**

- The ladder Index → Bitmap → Seq is a trend, with no fixed percentages.
- The page-share arithmetic assumes randomly scattered matches.
- The planner's cost is a prediction. `EXPLAIN ANALYZE` shows what happened on your machine for that run.
