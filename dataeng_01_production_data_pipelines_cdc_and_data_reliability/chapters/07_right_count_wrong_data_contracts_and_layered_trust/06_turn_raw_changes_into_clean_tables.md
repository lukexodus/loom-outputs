## Turn Raw Changes into Clean Tables

### Advance Organizer

**The incident.** A shop's pipeline captures every change to its `products` table. A network retry delivers one change twice. An analyst "cleans" the data with `DISTINCT`, and a report values a 2-unit order at $170 instead of $80. The next week, finance asks what product 7 cost on 15 November, and the cleaned table cannot say.

**Goal.** From one raw change table, build two clean tables with SQL:

| Table | Question it answers | Rows per key |
| --- | --- | --- |
| **Current state** | What is true now? | One per live key |
| **Versioned history** | What was true at time T? | One per version |

**When this applies.** Use it when you have a raw change table (one row per captured insert, update or delete) and consumers need usable tables.

**Refreshers**

- **Layers:** the raw change table is bronze (kept as received), and the two tables you build here are silver (cleaned).
- **Idempotent apply:** processing the same change again must not alter the result.
- **Fan-out:** if a join key matches three rows on one side, each row on the other side is repeated three times.

### The Data

Each raw row carries these columns:

- `raw_id`: a unique number given to each row as it **arrives**.
- `commit_lsn`: the log position of the source transaction's commit. It gives commit order. Real log positions look different; plain integers keep this readable.
- `tx_seq`: the order of the change **inside** its transaction.
- `commit_ts`: the UTC time of the commit.

| raw_id | commit_lsn | tx_seq | commit_ts | op | product_id | price |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 1 | 2026-10-01 09:00 | insert | 7 | 40 |
| 2 | 100 | 2 | 2026-10-01 09:00 | insert | 8 | 15 |
| 3 | 200 | 1 | 2026-11-10 12:00 | update | 7 | 45 |
| 4 | 300 | 1 | 2026-12-05 08:00 | update | 7 | 0 |
| 5 | 300 | 2 | 2026-12-05 08:00 | update | 7 | 40 |
| 6 | 400 | 1 | 2026-12-20 17:00 | delete | 8 | NULL |
| 7 | 200 | 1 | 2026-11-10 12:00 | update | 7 | 45 |

Row 7 is a second delivery of row 3. Rows 4 and 5 come from one transaction that set the price to 0 and then to 40 before committing.

> [!question] Entry Prediction  
> `DISTINCT` tells SQL to drop result rows that are identical in every selected column. The analyst runs:
>
> 
>
```sql
SELECT DISTINCT product_id, price
FROM raw_product_changes
WHERE op <> 'delete';
```
>
> (`<>` means "not equal".) How many rows come back? What happens when a 2-unit order line for product 7 is joined to them and `quantity * price` is summed?

> [!check]- Answer & Why  
> **Four rows:** (7, 40), (7, 45), (7, 0) and (8, 15).
>
> The join matches three rows for product 7, so the sum is $2\times40 + 2\times45 + 2\times0 = 170$ instead of $80$.
>
> - `DISTINCT` compares values. It does not know which version is **newest**.
> - It merged the original price 40 with the later return to 40, although these are two different versions.
> - Product 8 was deleted, yet it survives as a ghost row.
>
> `SELECT DISTINCT *` is no better here: every `raw_id` differs, so all seven rows remain.

### Conceptual Why + Worked Example

#### Why picking the last event works

When you replayed changes in order, each later change to a key replaced the earlier state. If every insert and update carries the **complete row**, the final state of a key is simply its last event. You do not need a loop. You need SQL that finds "the last one" for each key.

#### Latest-per-key with ROW_NUMBER

`ROW_NUMBER()` is a **window function**: it calculates a value for each row by looking at a group of related rows, without collapsing them as `GROUP BY` would. It is unrelated to time windows such as daily buckets.

- `PARTITION BY product_id` forms one group per product. This is not a log partition.
- `ORDER BY ...` sorts the rows inside each group. `DESC` means largest first.
- `ROW_NUMBER()` labels the sorted rows 1, 2, 3 and so on.

#### Deterministic tie-break

A **deterministic tie-break** means the `ORDER BY` names enough columns that no two rows in a group compare as equal. If two rows tie, the database may put either one first, and the answer can change from run to run.

| ORDER BY (newest first) | Price picked for product 7 | Verdict |
| --- | --- | --- |
| `raw_id` | 45 | Wrong: a late retry looks newest |
| `commit_lsn` | 0 or 40 | Unreliable: rows 4 and 5 tie |
| `commit_lsn, tx_seq` | 40 | Correct value, but retry copies can still tie |
| `commit_lsn, tx_seq, raw_id` | 40 | Correct and repeatable |

The order of these columns matters. Source position decides which change is newer. `raw_id` only chooses between copies of the same change. All of the first three choices can return exactly one row for product 7, so a **row-count check passes even when the price is wrong**.

#### Worked Example A: the current-state table

`WITH name AS (...)` gives a temporary name to a query result so the next step can read it. `CREATE TABLE ... AS` saves a query result as a new table.

```sql
CREATE TABLE product_current AS
WITH ranked AS (
  SELECT product_id, price, op, commit_lsn,
         ROW_NUMBER() OVER (
           PARTITION BY product_id                -- one contest per key
           ORDER BY commit_lsn DESC,              -- newest transaction
                    tx_seq DESC,                  -- last change inside it
                    raw_id DESC                   -- separates retry copies
         ) AS rn
  FROM raw_product_changes                        -- keep deletes here
)
SELECT product_id, price, commit_lsn
FROM ranked
WHERE rn = 1                                      -- the last event per key
  AND op <> 'delete';                             -- THEN drop deleted keys
```

The labels before the final filter:

| product_id | raw_id | position | op | rn |
| --- | --- | --- | --- | --- |
| 7 | 5 | (300, 2) | update | **1** |
| 7 | 4 | (300, 1) | update | 2 |
| 7 | 7 | (200, 1) | update | 3 |
| 7 | 3 | (200, 1) | update | 4 |
| 7 | 1 | (100, 1) | insert | 5 |
| 8 | 6 | (400, 1) | delete | **1** |
| 8 | 2 | (100, 2) | insert | 2 |

**Result:** one row, `(7, 40, 300)`.

**Why the delete filter comes last:** the delete event is a tombstone, proof that the key is gone. If you remove it before ranking, product 8's old insert becomes `rn = 1` and the product comes back to life.

#### History table with validity intervals

The current table holds only 40 for product 7. The 45 that applied on 15 November is gone from it. A **history table** keeps each version with a **validity interval** `[valid_from, valid_to)`:

- `valid_from` is when the version was committed, and it is included.
- `valid_to` is when the **next** change to that key was committed, and it is excluded.
- `valid_to IS NULL` means the version is still in force.

This is the same half-open rule you used for daily buckets: an instant on a boundary belongs to exactly one side.

`LEAD(commit_ts)` is another window function. It reads `commit_ts` from the **next** row in the group, or returns NULL if there is none.

#### Worked Example B: the history table

```sql
CREATE TABLE product_history AS
WITH copies AS (
  SELECT *, ROW_NUMBER() OVER (
           PARTITION BY product_id, commit_lsn, tx_seq   -- one group per event
           ORDER BY raw_id) AS copy_no
  FROM raw_product_changes
),
timeline AS (
  SELECT product_id, price, op, commit_lsn, tx_seq,
         commit_ts AS valid_from,
         LEAD(commit_ts) OVER (
           PARTITION BY product_id
           ORDER BY commit_lsn, tx_seq) AS valid_to      -- oldest first
  FROM copies
  WHERE copy_no = 1                  -- remove retry copies before LEAD
)
SELECT product_id, price, valid_from, valid_to, commit_lsn, tx_seq
FROM timeline
WHERE op <> 'delete';                -- delete closes a version, is not one
```

| Step | Why it is there |
| --- | --- |
| Group by event identity | A copy would otherwise appear as an extra version and inflate change counts |
| `LEAD` while deletes are present | The delete supplies the end time of the last live version |
| Filter deletes afterwards | A deleted key then has no row covering later times |

**Result (5 rows):**

| product_id | price | valid_from | valid_to |
| --- | --- | --- | --- |
| 7 | 40 | 10-01 09:00 | 11-10 12:00 |
| 7 | 45 | 11-10 12:00 | 12-05 08:00 |
| 7 | 0 | 12-05 08:00 | 12-05 08:00 |
| 7 | 40 | 12-05 08:00 | NULL |
| 8 | 15 | 10-01 09:00 | 12-20 17:00 |

The price-0 row has an **empty interval**: it starts and ends at the same instant. That is right, because other transactions never saw the uncommitted 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 200" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Validity intervals for products 7 and 8 (svg_diagram)</title>  
<text x="10" y="18" font-weight="bold">Version timeline (svg_diagram)</text>  
<text x="10" y="75">product 7</text>  
<text x="10" y="135">product 8</text>  
<g stroke="currentColor" stroke-width="3">  
<line x1="100" y1="70" x2="332" y2="70" />  
<line x1="337" y1="70" x2="481" y2="70" />  
<line x1="486" y1="70" x2="648" y2="70" />  
<line x1="100" y1="130" x2="570" y2="130" />  
</g>  
<path d="M648 64 L660 70 L648 76 Z" />  
<circle cx="100" cy="70" r="5" />  
<circle cx="337" cy="70" r="5" />  
<circle cx="486" cy="70" r="5" />  
<circle cx="100" cy="130" r="5" />  
<circle cx="575" cy="130" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="210" y="60">40</text>  
<text x="405" y="60">45</text>  
<text x="555" y="60">40 (open)</text>  
<text x="300" y="120">15</text>  
<text x="585" y="135">deleted</text>  
<text x="452" y="94">0 lasted no time</text>  
<line x1="367" y1="35" x2="367" y2="160" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="325" y="30">as of 15 Nov</text>  
<text x="80" y="180">1 Oct</text>  
<text x="315" y="180">10 Nov</text>  
<text x="465" y="180">5 Dec</text>  
<text x="553" y="180">20 Dec</text>  
</svg>

To ask about a past instant, select the versions whose interval contains it:

```sql
SELECT product_id, price
FROM product_history
WHERE valid_from <= '2026-11-15 00:00:00+00'
  AND (valid_to > '2026-11-15 00:00:00+00' OR valid_to IS NULL);
```

This returns `(7, 45)` and `(8, 15)`. The current table would report 40 for product 7 and nothing for product 8.

#### The whole procedure

```mermaid
flowchart TD
    R["Raw change table (bronze)<br/>includes retries and deletes"]
    R --> A["Rank per key, newest first<br/>position, then raw_id"]
    A --> B["Keep rank 1"]
    B --> C["Drop keys whose last event is delete"]
    C --> CUR["Current state (silver)"]
    R --> D["Keep one copy per event"]
    D --> E["LEAD per key, oldest first<br/>next change sets valid_to"]
    E --> F["Drop delete rows"]
    F --> H["Versioned history (silver)"]
```

Both tables are calculated from the raw rows alone. Another copy of an existing event therefore leaves the business results unchanged. The duplicate delivery still happened; the transformation made its **effect** count once.

To refresh an existing table, run `BEGIN; DELETE FROM product_current; INSERT INTO product_current <the same query>; COMMIT;`. Here `<the same query>` stands for the `WITH ... SELECT` above. Readers then see the old result or the new one, never a half-built table.

### Faded Example

A customer is deleted and later re-created with the same ID.

| raw_id | commit_lsn | tx_seq | commit_ts | op | customer_id | plan |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 10 | 1 | 2026-09-01 | insert | 1 | free |
| 2 | 20 | 1 | 2026-10-15 | update | 1 | pro |
| 3 | 30 | 1 | 2026-11-20 | delete | 1 | NULL |
| 4 | 20 | 1 | 2026-10-15 | update | 1 | pro |
| 5 | 40 | 1 | 2026-12-10 | insert | 1 | free |

> [!question] Fill blanks A to E, then predict the output
>
> 
>
```sql
WITH copies AS (
  SELECT *, ROW_NUMBER() OVER (
           PARTITION BY ___A___
           ORDER BY raw_id) AS copy_no
  FROM raw_customer_changes
),
timeline AS (
  SELECT customer_id, plan, op,
         commit_ts AS valid_from,
         ___B___(commit_ts) OVER (
           PARTITION BY customer_id
           ORDER BY ___C___) AS valid_to
  FROM copies
  WHERE ___D___
)
SELECT customer_id, plan, valid_from, valid_to
FROM timeline
WHERE ___E___;
```
>
> What rows result? What plan did customer 1 have on 1 December?

> [!check]- Answer & Why
>
> - **A:** `customer_id, commit_lsn, tx_seq`. These identify one event, so its copies share a group.
> - **B:** `LEAD`. The end of a version is the start of the next change.
> - **C:** `commit_lsn, tx_seq`. This is source order, oldest first.
> - **D:** `copy_no = 1`. It keeps one copy of each event.
> - **E:** `op <> 'delete'`. It runs after `LEAD`, so the delete has already closed the `pro` version.
>
| plan | valid_from | valid_to |
| --- | --- | --- |
| free | 09-01 | 10-15 |
| pro | 10-15 | 11-20 |
| free | 12-10 | NULL |
>
> **On 1 December there is no row.** The customer did not exist between 20 November and 10 December. A gap in history is meaningful, so do not stretch `pro` to fill it.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| An update carries only some columns (some change-capture setups omit large unchanged values) | The last event is not the complete row | Configure complete images, or merge missing columns in order before ranking |
| The raw table holds only part of a transaction | Product 7 could show price 0 | Build only up to the last completely loaded transaction |
| `commit_lsn` is NULL | PostgreSQL sorts NULL first under `DESC`, so that row can win | Require both position columns to be non-null |
| History begins with an initial snapshot | Snapshot time looks like the time the value first became true | Document that earlier history is unknown |
| A price has its own business "effective date" | `commit_ts` says when the database changed, not when the price applied | Decide which time the consumer is asking about |
| The source log is replaced, for example by a restore | Old and new positions may not be comparable | Establish a new ordering marker before combining them |
| Old raw rows are purged | A rebuild loses versions, or whole keys | Retain the raw rows that rebuilds need |
| A change never reached the raw table | Both outputs look tidy but are wrong | Reconcile with the source; these queries cannot invent the event |

#### Checks to run

Copies of one event should agree. `HAVING` filters groups after `GROUP BY`. This violation query should return no rows:

```sql
SELECT product_id, commit_lsn, tx_seq
FROM raw_product_changes
GROUP BY product_id, commit_lsn, tx_seq
HAVING COUNT(DISTINCT price) > 1
    OR COUNT(DISTINCT op) > 1;
```

It has a blind spot: `COUNT(DISTINCT ...)` ignores NULL, so a NULL copy beside a priced copy passes unless `op` also differs.

Also check these invariants:

- No history row has `valid_to < valid_from`. A source clock that stepped backwards could cause this.
- Each live key has exactly one open history row.
- The open history rows have the same keys and prices as `product_current`.

Passing these shows that the two tables are consistent with each other. It does not show that they match the source.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build both tables  
> A seat is identified by **two** columns, `(flight_id, seat_no)`.
>
| raw_id | commit_lsn | tx_seq | commit_ts | op | flight_id | seat_no | passenger |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 500 | 1 | 12-01 10:00 | insert | F1 | 12A | Ana |
| 2 | 600 | 1 | 12-03 10:00 | update | F1 | 12A | Ben |
| 3 | 700 | 1 | 12-08 10:00 | insert | F1 | 12B | Cara |
| 4 | 800 | 1 | 12-09 10:00 | delete | F1 | 12B | NULL |
| 5 | 600 | 1 | 12-03 10:00 | update | F1 | 12A | Ben |
| 6 | 900 | 1 | 12-15 10:00 | update | F1 | 12A | Dev |
| 7 | 900 | 2 | 12-15 10:00 | update | F1 | 12A | Ana |
>
> The table is `raw_seat_changes`. Without looking back, write both queries. Give the current rows and history rows. Who held 12A at exactly 12-03 10:00?

> [!check]- Answer & Why  
> **Current state**
>
> 
>
```sql
WITH ranked AS (
  SELECT *, ROW_NUMBER() OVER (
           PARTITION BY flight_id, seat_no
           ORDER BY commit_lsn DESC, tx_seq DESC, raw_id DESC) AS rn
  FROM raw_seat_changes
)
SELECT flight_id, seat_no, passenger
FROM ranked
WHERE rn = 1 AND op <> 'delete';
```
>
> **History**
>
> 
>
```sql
WITH copies AS (
  SELECT *, ROW_NUMBER() OVER (
           PARTITION BY flight_id, seat_no, commit_lsn, tx_seq
           ORDER BY raw_id) AS copy_no
  FROM raw_seat_changes
),
timeline AS (
  SELECT flight_id, seat_no, passenger, op,
         commit_ts AS valid_from,
         LEAD(commit_ts) OVER (
           PARTITION BY flight_id, seat_no
           ORDER BY commit_lsn, tx_seq) AS valid_to
  FROM copies
  WHERE copy_no = 1
)
SELECT flight_id, seat_no, passenger, valid_from, valid_to
FROM timeline
WHERE op <> 'delete';
```
>
> **Current:** only `(F1, 12A, Ana)`.
>
> **History:**
>
| seat | passenger | valid_from | valid_to |
| --- | --- | --- | --- |
| 12A | Ana | 12-01 10:00 | 12-03 10:00 |
| 12A | Ben | 12-03 10:00 | 12-15 10:00 |
| 12A | Dev | 12-15 10:00 | 12-15 10:00 |
| 12A | Ana | 12-15 10:00 | NULL |
| 12B | Cara | 12-08 10:00 | 12-09 10:00 |
>
> **Ben** held 12A at 12-03 10:00. Ben's start is included and Ana's end is excluded. Ana appears twice because these are two separate periods, which `DISTINCT` on seat and passenger would merge. Partitioning by `seat_no` alone would mix up the same seat number on different flights.

> [!question] Problem 2: transfer  
> A warehouse team keeps only a current-state table `stock_location(sku, warehouse, updated_at)`. (`sku` is a product's stock code.) Asked "where was each item on 15 November?", a teammate filters `WHERE updated_at <= '2026-11-15 23:59:59+00'`.
>
> Which items come out right, which go missing, and what should the team change?

> [!check]- Answer & Why
>
> - **Right:** an item still in the table and unchanged since before the cutoff. Its current location is also its location then, assuming `updated_at` is maintained reliably.
> - **Missing:** an item changed after the cutoff. It had a location on 15 November, but the filter rejects its one current row, and the old location is no longer there.
> - **Missing:** an item deleted after the cutoff. No row remains to filter.
>
> A current table has no earlier versions, so no `WHERE` clause can recover them. The team should retain raw change events and build a history table. If those events were never captured, look for another trustworthy record, such as retained log data or old copies of the table. Old copies show only the moments when they were taken. Starting capture today cannot recreate November.
>
> Polling `updated_at` to feed the history would also miss hard deletes and intermediate states. Log-based change capture records them as events.

### Retention Anchors

**Decision triggers**

| Consumer asks | Use |
| --- | --- |
| "What is it now?" | Latest-per-key: newest first, keep rank 1, then drop deletes |
| "What was it at time T?" | History: `valid_from <= T` and (`T < valid_to` or `valid_to IS NULL`) |
| "Remove the replays" | Group by **event identity**, keep one copy |

**Invariants**

- Source position decides what is newer. Arrival order does not.
- The `ORDER BY` leaves no unexplained ties.
- Delete events take part in ranking and in `LEAD`, and are filtered out afterwards.
- A live key has one current row and one open history row.
- The same set of events gives the same business results, however often each arrived.

**Error traps**

- `DISTINCT` compares selected values. It does not pick a winner.
- Repeatable is not the same as correct: ordering by `raw_id` first gives a stable wrong answer.
- One row per key can still be the wrong row.
- A current-state table cannot reconstruct last month.
