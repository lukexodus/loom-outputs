## Counting Pages: Your First EXPLAIN

### Advance Organizer

**Goal.** Before running a query, predict how many pages it will touch. Then ask PostgreSQL and check.

**What you already have:**

- **Workbench (ch00.it01):** you type SQL in `psql` (the client), and a disposable server runs it.
- **Heap files (ch04.it03):** a table is an unordered file of fixed-size pages, and very large values can be stored outside it (TOAST).
- **Buffer pool (ch04.it04):** PostgreSQL works on pages held in memory frames, and loads a page into a frame if it is not there.
- **Logical query order (ch01.it08):** `FROM`, then `WHERE`, `SELECT`, `ORDER BY`, `LIMIT`.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| **Pages per table** | How many 8 KiB (8192-byte) pages the table's main file occupies |
| **Seq Scan plan node** | The step that reads a table page by page, from the start |
| **Shared buffers hit / read** | Whether a requested page was already in PostgreSQL's buffer pool (*hit*) or had to be brought in (*read*) |

A **query plan** is the tree of steps PostgreSQL uses to run your query. Each step is a **node**. `EXPLAIN` shows the plan. Adding `ANALYZE` actually runs the query and reports what happened.

**When to use this procedure:** when you want to know how much data a query had to touch, as opposed to how much it returned.

> [!question] Entry Prediction  
> A table has 10,000 rows and **no index** (no separate lookup structure). Exactly 100 rows have `sensor_id = 7`. Rank these by pages touched:
>
> - A: `SELECT * FROM readings;`
> - B: `SELECT id FROM readings;`
> - C: `SELECT * FROM readings WHERE sensor_id = 7;`
>
> Write your ranking down before reading on.

> [!check]- Answer & Why  
> **All three tie.** Rows live inside pages, and PostgreSQL must load a page before it can look at any row or column in it. With no index, it cannot know which pages hold sensor 7, so it has to open all of them. The worked example shows this.

### Conceptual Why

```mermaid
flowchart LR
    D["Heap file (through the OS)"] -->|"read: page not in pool"| B["Shared buffers (8 KiB frames)"]
    B -->|"hit or freshly loaded page"| S["Seq Scan: visit every row in the page"]
    S --> F["WHERE: keep or discard row"]
    F --> P["SELECT: keep wanted columns"]
    P --> L["LIMIT: enough rows? stop asking"]
```

Follow the arrows. Whole **pages** enter on the left. `WHERE` and `SELECT` act later, on rows already in memory, so they shrink the *result* without shrinking the *input*.

`LIMIT` is different. Rows are passed along as they are found, so once `LIMIT` has enough, the scan can stop requesting pages.

### Worked Example, Step 1: Predict the Table's Size

Here is the table:

```sql
DROP TABLE IF EXISTS readings;
CREATE TABLE readings (
    id        integer,
    sensor_id integer,
    note      char(60)   -- always padded to 60 characters
);
```

We deliberately declare no `PRIMARY KEY`, because PostgreSQL would build an index for it.

| Quantity | Bytes | Why |
| --- | --- | --- |
| Column data | $4 + 4 + 61 = 69$ | Two integers, then 60 one-byte characters plus a 1-byte length |
| Add tuple header | $24 + 69 = 93$ | 23-byte header, padded to 24 |
| Stored tuple | $96$ | Rounded up to a multiple of 8 (alignment) |
| Add slot (line pointer) | $96 + 4 = 100$ | Each row needs one slot |
| Usable space per page | $8192 - 24 = 8168$ | The page has its own 24-byte header |

**Rows per page:** $8168 / 100 = 81.68$. Round **down** to 81, since a row is not split across pages.

**Pages:** $10000 / 81 = 123.46$. Round **up** to **124**, since the last, partly filled page still exists.

### Step 2: Load and Confirm

```sql
INSERT INTO readings
SELECT g, g % 100, 'ok'
FROM generate_series(1, 10000) AS g;

VACUUM ANALYZE readings;
SET max_parallel_workers_per_gather = 0;

SELECT pg_relation_size('readings')        AS bytes,
       pg_relation_size('readings') / 8192 AS pages;
```

```text
  bytes  | pages
---------+-------
 1015808 |   124
```

Why each line is there:

- `generate_series` produces the numbers 1 to 10,000, and `g % 100` is the remainder after dividing by 100.
- `VACUUM ANALYZE` does housekeeping now, so it does not add writes to your first measurement. It also refreshes PostgreSQL's statistics about the table.
- The `SET` line stops PostgreSQL from splitting a scan among helper processes, which keeps the output simple.
- `pg_relation_size` gives the size of the table's main file in bytes. Dividing by the page size gives pages.

The prediction matches: **124 pages**, or 992 KiB.

### Step 3: Watch the Scan

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT * FROM readings;
```

```text
 Seq Scan on readings (actual rows=10000.00 loops=1)
   Buffers: shared hit=124
 Planning Time: ...
 Execution Time: ...
```

Read it line by line:

- `Seq Scan on readings` is the only node.
- `actual rows` is how many rows the node passed upward, and `loops` is how many times it ran.
- `Buffers: shared hit=124` means 124 page requests, all found in the pool. They were still there from loading the table.
- `COSTS OFF, TIMING OFF` hides numbers we are not studying yet. You may also see a `Planning:` buffer section. That counts work done to choose the plan, so ignore it here.

Since PostgreSQL 18, `ANALYZE` includes buffer information by default. Writing `BUFFERS` also works on older versions, which print `rows=10000` without decimals. [postgresql](https://www.postgresql.org/docs/current/sql-explain.html?from=gptstore.ai)

**Now force a `read`.** Restart your throwaway server, reconnect, and run the same `EXPLAIN` twice:

| Run | Buffers line | Why |
| --- | --- | --- |
| First after restart | `shared read=124` | The pool started empty |
| Second | `shared hit=124` | The first run left the pages in the pool |

`read` means "not in shared buffers". It does **not** prove the storage device was touched, because the operating system's page cache may have supplied the page. As in ch00.it04, the trip to where the data is sets the price, and a hit is the shortest trip.

### Step 4: Test the Two Tempting Shortcuts

**Misconception 1: "Selecting one column reads fewer pages."**

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT id FROM readings;
```

```text
 Seq Scan on readings (actual rows=10000.00 loops=1)
   Buffers: shared hit=124
```

It is still 124. A heap page stores whole tuples, so `id` arrives together with `sensor_id` and `note`.

**Misconception 2: "A selective `WHERE` reads fewer pages."**

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT * FROM readings WHERE sensor_id = 7;
```

```text
 Seq Scan on readings (actual rows=100.00 loops=1)
   Filter: (sensor_id = 7)
   Rows Removed by Filter: 9900
   Buffers: shared hit=124
```

The result is 100 times smaller, but the work in pages is the same. `Rows Removed by Filter` shows rows that were examined and then thrown away.

### Step 5: See LIMIT Stop Early

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT * FROM readings LIMIT 100;
```

```text
 Limit (actual rows=100.00 loops=1)
   Buffers: shared hit=2
   ->  Seq Scan on readings (actual rows=100.00 loops=1)
         Buffers: shared hit=2
```

Page 1 supplies 81 rows and page 2 supplies the other 19, so the scan stops after **2 pages**.

The indented node is the child. The parent's buffer count **includes** the child's, so the total is 2, not 4.

### Faded Example

```sql
CREATE TABLE events (
    id      integer,
    user_id integer,
    kind    integer,
    detail  char(100)
);
INSERT INTO events
SELECT g, g % 50, g % 4, 'x'
FROM generate_series(1, 20000) AS g;
VACUUM ANALYZE events;
```

> [!question] Fill the blanks before running anything
>
> 1. Column data: $4 + 4 + 4 + 101 = 113$ bytes.
> 2. With header: $24 + 113 = 137$. Stored tuple: ____
> 3. With slot: ____
> 4. Rows per page: ____
> 5. Pages for 20,000 rows: ____
> 6. Buffers total for `SELECT id FROM events WHERE user_id = 3;`: ____
> 7. Buffers total for `SELECT * FROM events LIMIT 60;`: ____

> [!check]- Answer & Why  
> 2. **144**, because 137 is rounded up to the next multiple of 8.  
> 3. **148**, the tuple plus its 4-byte slot.  
> 4. **55**, from $8168 / 148 = 55.19$, rounded down.  
> 5. **364**, from $20000 / 55 = 363.6$, rounded up.  
> 6. **364.** Neither choosing one column nor filtering lets the scan skip a page.  
> 7. **2.** The first page gives 55 rows, and the remaining 5 come from the second.
>
> Confirm with `pg_relation_size('events') / 8192`, then with `EXPLAIN (ANALYZE, BUFFERS)`.

### Boundary Conditions and Failure Modes

**When can LIMIT stop early?**

| Query shape | Pages touched | Why |
| --- | --- | --- |
| `LIMIT n`, plain scan | Only up to the page giving the *n*th row | Any row will do |
| `WHERE ... LIMIT n` | Up to the page holding the *n*th **match** | Depends on where the matches are |
| Fewer than *n* matches exist | All | The scan cannot know no more are coming |
| `ORDER BY` an unindexed column, then `LIMIT` | All | Any unread page might hold the winner |
| `count(*)` or `sum(...)` over the table | All | Every qualifying row contributes |

Without `ORDER BY`, `LIMIT` does not promise *which* rows you get. A heap has no guaranteed order, and on large tables a scan may even start partway through.

**When does the simple count mislead?**

- **Variable-length values or NULLs:** row sizes differ, so the hand calculation is only an estimate. Trust the measured size.
- **TOAST:** large values live in a separate file, which `pg_relation_size('name')` does not include. Fetching them costs extra pages. Also, plain `EXPLAIN ANALYZE` does not convert output values for sending to the client, so it can miss the cost of fetching them that a real `SELECT *` would pay. [man.archlinux.org](https://man.archlinux.org/man/extra/postgresql/EXPLAIN.7.en)
- **After `DELETE`:** removing rows does not by itself shrink the file. A Seq Scan still visits pages that are now partly or wholly empty.
- **Large tables:** for a table bigger than a quarter of shared buffers, a Seq Scan reuses a small set of frames, so that one scan does not flush out the pool. A second run can still show many `read`s.
- **Parallel scans:** without the `SET` line, larger tables may show `Gather` and `Parallel Seq Scan`. Read the top node's buffer total.
- **Other plan types:** buffer numbers count page *requests*. A plan that revisits a page counts it again.

### Exit Check

> [!question] Unassisted problem
>
> 
>
```sql
CREATE TABLE logs (id bigint, code integer, msg char(40));
INSERT INTO logs
SELECT g, g % 1000, 'm'
FROM generate_series(1, 50000) AS g;
VACUUM ANALYZE logs;
```
>
> A `bigint` takes 8 bytes. There are no indexes, and parallel scans are off. Predict the table's pages, then the buffer total for each:
>
> - (a) `SELECT id FROM logs WHERE code = 5;`
> - (b) `SELECT * FROM logs LIMIT 200;`
> - (c) `SELECT * FROM logs ORDER BY code LIMIT 1;`
> - (d) `SELECT * FROM logs WHERE code = 5 LIMIT 2;`

> [!check]- Answer & Why  
> **Size:** data is $8 + 4 + 41 = 53$. With the header it is 77, stored as 80, and 84 with the slot. Rows per page: $\lfloor 8168/84 \rfloor = 97$. Pages: $\lceil 50000/97 \rceil = 516$.
>
> - (a) **516.** The filter runs after each page is loaded.
> - (b) **3.** Two pages hold only 194 rows, so a third is needed.
> - (c) **516.** The smallest `code` cannot be known until every row has been seen.
> - (d) **11.** The matches are `id` 5, 1005, and so on. The second match, row 1005, is on page $\lceil 1005/97 \rceil = 11$. This relies on the rows sitting in insertion order, which is true for this freshly loaded small table.

> [!question] Transfer: diagnose a new case  
> With parallel scans off, a teammate shows you this. `pg_relation_size('orders')` is 409,600,000 bytes, and `orders` has no indexes.
>
> 
>
```text
 Seq Scan on orders (actual rows=10.00 loops=1)
   Filter: (status = 'failed'::text)
   Rows Removed by Filter: 999990
   Buffers: shared hit=40 read=49960
```
>
> They say: "It returns only 10 rows, so it hardly reads anything. Adding `LIMIT 10` will guarantee that." What do you tell them?

> [!check]- Answer & Why  
> **The table** has $409{,}600{,}000 / 8192 = 50{,}000$ pages. The plan shows $40 + 49{,}960 = 50{,}000$ requests, so the query touched **every page**. It examined 1,000,000 rows to return 10.
>
> **`LIMIT 10` guarantees nothing about savings.** The scan can stop only when it reaches the tenth match. If all the matches are near the start, it reads very little. If even one of the ten is on the last page, it reads all 50,000. With `LIMIT 11`, it would certainly read everything, because an eleventh match does not exist.

### Retention Anchors

**Procedure**

1. Row size: header plus data, rounded up to 8, plus 4 for the slot.
2. Rows per page: 8168 divided by row size, rounded **down**.
3. Pages: rows divided by rows per page, rounded **up**.
4. Confirm with `pg_relation_size`, then `EXPLAIN (ANALYZE, BUFFERS)`.

**Invariant.** For a single, complete, non-parallel Seq Scan with no out-of-line values fetched: **hit + read = pages in the table**.

**Decision triggers**

- Large `Rows Removed by Filter` means much was examined and little was kept.
- A total far below the table's size under `Limit` means the scan stopped early.
- `read` turning into `hit` on a rerun means caching changed, not the amount of work in pages.

**Traps**

- Fewer columns does not mean fewer heap pages.
- `WHERE` alone does not skip pages.
- `LIMIT` helps only if the scan can stop before seeing everything.
- Parent and child buffer counts are not added together.

**Next:** you saw a query read 124 pages to find 100 rows. The next chapter introduces the B+tree, a structure that lets the database avoid looking everywhere.
