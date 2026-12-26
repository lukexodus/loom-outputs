## Shadow Build, Validate, Swap

### Advance Organizer

**The incident.** An order service released a new version of its records (schema version 2). The registry's compatibility check passed, because the only visible change was a new optional field. But the release also began sending money in **centavos** (hundredths of a peso) instead of pesos, under the same field name and type.

Your pipeline kept running, every row arrived, and a ₱150.00 order now shows as ₱15,000.00. This is the failure from *Incident: Every Row Arrived, Every Price Was Wrong*: a shape check cannot see a change of meaning.

**Goal.** Repair a wrong table without destroying the evidence, prove the repair is right, and keep a way back.

**Refreshers**

- **Backfill Across Schema Versions:** decode each old record according to the version that wrote it.
- **Resumable Backfill Under Duplicate Delivery:** deduplicate by event identity and order by source position, so reruns give the same result.
- **Gates, Quarantine and Circuit Breakers:** a check must be able to stop publication, not only report a problem.

**When this procedure applies:** a published table holds wrong values, you still have the raw records to rebuild it, and you can pause the job that writes to it.

**Stated assumption:** that writer stays paused from the start of the build until the swap finishes. Readers keep reading. Changes that keep arriving *into the table* during a build are the subject of the next unit.

> [!question] Entry Prediction  
> The table `silver.orders` has five rows. Orders 103 and 104 (dated December 2) are 15000.00 and 8000.00, but should be 150.00 and 80.00. Order 105, also December 2, is correctly 120.00, because it came from a server still running version 1. Money is stored with two decimal places.
>
> An engineer runs this repair. The connection drops before the confirmation arrives, so they run it again.
>
> 
>
```sql
UPDATE silver.orders
SET amount_php = amount_php / 100
WHERE sale_date >= DATE '2026-12-02';
```
>
> If the first run had in fact committed, what do orders 103, 104 and 105 hold now? Would a row count reveal it?

> [!check]- Answer & Why  
> Order 103 holds **1.50**, order 104 holds **0.80**, and order 105 holds **0.01** (0.012 rounded to two places). The row count is still 5, so it reveals nothing.
>
> There are three separate failures:
>
> - **Not replay-safe.** Dividing is like incrementing: each run changes the result again.
> - **Wrong selection.** A date does not tell you which version wrote a record, so order 105 was damaged.
> - **No way back.** After `COMMIT`, the old values are gone and `ROLLBACK` cannot help.
>
> Fixing in place feels safe because it touches few rows. It is risky because it overwrites the only copy you could compare against.

### Conceptual Why + Worked Example

#### Three ideas

1. A **shadow table** is a second table with the same shape as the live one. You build the corrected data there while readers continue to use the live table.
2. An **old-versus-new difference report** compares the two tables key by key and labels every difference as explained or unexplained.
3. **Atomic cutover and rollback** means exchanging the table names in one transaction, so readers get the old table or the new one, never a half-built one. The old table is kept, so the names can be exchanged back.

This extends *Build the Full-Copy Pipeline by Hand*: you still build aside and publish atomically, but now you compare before publishing and keep what you replaced.

<!-- tapestry-visual:start id=ch08.it05.v1 -->
![A working bridge with traffic stands next to a new bridge under load test, with a junction that can direct vehicles onto either bridge.](Attachments/ch08_it05_v1.jpg)
*Build beside, test, switch, and keep the old route.*
<!-- tapestry-visual:end id=ch08.it05.v1 -->

**How the picture maps.** The old bridge is the live table, the new bridge is the shadow table, the load test is the difference report, and the junction is the cutover.

**Where it breaks.** A load test tries a few heavy loads, while the report examines every key. More importantly, after you switch a table, new changes are written only to the new one. The old table starts going out of date at once, which a standing bridge does not.

#### The data

`bronze.order_events` is the immutable raw layer. An **offset** is a record's place in the stream, and **lsn** is its position in the source database's log. In `op`, `c` means create, `u` update and `d` delete.

| offset | event_id | order_id | lsn | schema_version | op | sale_date | amount_raw |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | e1 | 101 | 10 | 1 | c | Dec 1 | 250 |
| 1 | e2 | 102 | 20 | 1 | c | Dec 1 | 400 |
| 2 | e3 | 103 | 30 | 2 | c | Dec 2 | 15000 |
| 3 | e3 | 103 | 30 | 2 | c | Dec 2 | 15000 |
| 4 | e4 | 104 | 40 | 2 | c | Dec 2 | 8000 |
| 5 | e5 | 105 | 50 | 1 | c | Dec 2 | 120 |

Event `e3` appears twice because delivery is at-least-once. The log and the stream do not give you an exactly-once result by themselves; your writing step must absorb the repeat.

The live table has columns `order_id` (primary key), `sale_date`, `amount_php` and `source_lsn`, all required.

#### The procedure

```mermaid
flowchart TD
    A["1. Pause writer; record position and offset"] --> B["2. Build shadow from raw records"]
    B --> C["3. Difference report"]
    C --> D{"4. Gate: all checks pass?"}
    D -->|No| E["Keep live table; fix the build"]
    E --> B
    D -->|Yes| F["5. Swap names in one transaction"]
    F --> G["Start corrected writer"]
    G --> H{"Serious fault found?"}
    H -->|Yes| I["6. Pause, swap back, rewind offset, run old writer"]
    H -->|No| J["Retire old table after agreed window"]
```

**Step 1: Pause and pin.** Stop the writer. Record the last source position applied to the live table (**50**) and its committed offset, meaning the next one to read (**6**).

*Why:* the build must cover exactly what the live table covers. A lower limit would leave changes out of the shadow that the writer will never read again. A higher limit would add differences unrelated to the defect.

**Step 2: Build the shadow.**

```sql
DROP TABLE IF EXISTS silver.orders_shadow;   -- a rerun starts clean
CREATE TABLE silver.orders_shadow (LIKE silver.orders INCLUDING ALL);
  -- copies columns, required-ness, primary key and indexes

INSERT INTO silver.orders_shadow (order_id, sale_date, amount_php, source_lsn)
SELECT order_id, sale_date,
       CASE schema_version                 -- decode by writer version
         WHEN 1 THEN amount_raw
         WHEN 2 THEN amount_raw / 100.0
       END,   -- unknown version gives NULL, so the insert fails loudly
       lsn    -- kept so the position guard still works after the swap
FROM (
  SELECT *, ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY lsn DESC, event_id DESC) AS rn   -- newest first
  FROM bronze.order_events
  WHERE lsn <= 50                          -- pinned input
) AS ranked
WHERE rn = 1 AND op <> 'd';                -- one row per order, no deleted ones
```

**Step 3: Report the differences.** Write the expected change *from your understanding of the defect*, before reading any results: **only orders whose latest record is version 2 change, the new amount is the old amount divided by 100, and nothing else changes.**

A **full outer join** keeps unmatched rows from both tables, so missing and extra keys show up. `COALESCE` takes the first value that is not empty (`NULL`). `IS NOT DISTINCT FROM` means "equal", and also treats two empty values as equal.

```sql
CREATE SCHEMA IF NOT EXISTS ops;
DROP TABLE IF EXISTS ops.diff_report;
CREATE TABLE ops.diff_report AS
WITH ranked AS (
  SELECT order_id, schema_version, op,
         ROW_NUMBER() OVER (PARTITION BY order_id
                            ORDER BY lsn DESC, event_id DESC) AS rn
  FROM bronze.order_events
  WHERE lsn <= 50
),
expected AS (
  SELECT order_id FROM ranked
  WHERE rn = 1 AND schema_version = 2 AND op <> 'd'
)
SELECT COALESCE(o.order_id, n.order_id) AS order_id,
       o.amount_php AS old_amount,
       n.amount_php AS new_amount,
       CASE
         WHEN e.order_id IS NULL
          AND (o.sale_date, o.amount_php, o.source_lsn)
              IS NOT DISTINCT FROM (n.sale_date, n.amount_php, n.source_lsn)
           THEN 'ok_unchanged'
         WHEN e.order_id IS NOT NULL
          AND n.amount_php = ROUND(o.amount_php / 100, 2)
          AND (o.sale_date, o.source_lsn)
              IS NOT DISTINCT FROM (n.sale_date, n.source_lsn)
           THEN 'ok_explained'
         ELSE 'UNEXPLAINED'
       END AS verdict
FROM silver.orders AS o
FULL OUTER JOIN silver.orders_shadow AS n ON o.order_id = n.order_id
LEFT JOIN expected AS e ON e.order_id = COALESCE(o.order_id, n.order_id);
```

An order that *should* have changed but did not is also `UNEXPLAINED`. Without that rule, a build that fixed nothing would show no differences and look perfect.

**Why row counts are not enough.** All of these builds have five rows:

| Build | Rows | Total (₱) | Unexplained orders |
| --- | --- | --- | --- |
| Live (broken) | 5 | 23,770.00 | not applicable |
| Divide by schema version | 5 | 1,000.00 | none |
| Divide by date | 5 | 881.20 | 105 |
| Divide everything | 5 | 237.70 | 101, 102, 105 |

**Step 4 and 5: Gate, then swap.** The report compares two builds, so it cannot detect an error both share. Add a check from outside the pipeline. Here, the cashier system's report for these orders, as of position 50, totals ₱1,000.00.

```python
from decimal import Decimal
import psycopg   # a database driver, not a pipeline tool

def gate(cur, reference_total):
    cur.execute("SELECT COUNT(*) FROM ops.diff_report "
                "WHERE verdict = 'UNEXPLAINED'")
    unexplained = cur.fetchone()[0]
    cur.execute("SELECT COALESCE(SUM(amount_php), 0) "
                "FROM silver.orders_shadow")
    total = cur.fetchone()[0]
    if unexplained > 0 or total != reference_total:
        raise ValueError(f"no swap: unexplained={unexplained}, total={total}")

def cutover(dsn, reference_total=Decimal("1000.00")):
    # leaving this block normally commits; an exception rolls everything back
    with psycopg.connect(dsn) as conn, conn.cursor() as cur:
        gate(cur, reference_total)
        cur.execute("SET LOCAL lock_timeout = '2s'")   # give up, don't queue
        cur.execute("ALTER TABLE silver.orders RENAME TO orders_old")
        cur.execute("ALTER TABLE silver.orders_shadow RENAME TO orders")
```

*Why one transaction:* between the two renames no table is called `silver.orders`, and no other session ever sees that gap. If the connection drops, check which tables exist. Running `cutover` again after a success fails loudly, because `orders_shadow` is gone; it cannot swap twice.

Then **deploy the corrected writer before restarting it**. It resumes from offset 6. Restarting the old code would put centavo values into the repaired table.

**Step 6: Roll back if needed.** First pause the writer, then run:

```sql
BEGIN;
SET LOCAL lock_timeout = '2s';
ALTER TABLE silver.orders RENAME TO orders_rejected;
ALTER TABLE silver.orders_old RENAME TO orders;
COMMIT;
```

Next, restore the old writer code, reset its offset to **6**, and start it.

*Why the rewind:* changes applied after the swap exist only in the rejected table. The old table stopped at position 50, so it needs those changes replayed. The position guard makes this safe. The *name switch* is one step, but returning to current data also takes the replay. The old defect returns too, so roll back only when the new table is worse.

### Faded Example

A different defect: the old writer ignored delete events, leaving a **ghost row**. All records are version 1, and the writer is paused at position 80.

| event_id | order_id | lsn | op | amount |
| --- | --- | --- | --- | --- |
| f1 | 201 | 61 | c | 300 |
| f2 | 202 | 62 | c | 500 |
| f3 | 203 | 63 | c | 200 |
| f4 | 202 | 80 | d | (none) |

The live table holds orders 201, 202 and 203, totalling ₱1,000.00.

> [!question] Fill the five blanks
>
> 
>
```sql
SELECT order_id, sale_date, amount_raw, lsn
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY order_id
                ORDER BY ____(1)____) AS rn
      FROM bronze.order_events
      WHERE lsn <= ____(2)____) AS ranked
WHERE rn = 1 AND ____(3)____;
```
>
> (4) An order is *explained* if its latest record is a delete and it appears in ____ but not in ____.
>
> (5) The shadow's total should be ____.
>
> Also answer: why must blank (3) be applied *after* ranking?

> [!check]- Answer & Why
>
> 1. `lsn DESC, event_id DESC`: the newest change wins, with a fixed tie-break.
> 2. `80`: the position the live table was meant to reflect.
> 3. `op <> 'd'`.
> 4. It appears in the **old** table but not in the **new** one. Every other order must be identical.
> 5. **₱500.00** (300 + 200).
>
> **Why after ranking:** if you remove delete records first, `f4` disappears before the ranking, `f2` becomes the "newest" record for order 202, and the ghost row returns.
>
> Here the correct shadow has **2 rows against the old table's 3**. Demanding equal counts would reject the right repair.
>
> Polling the source on `updated_at` would not have found this delete: a hard-deleted row no longer exists to be selected.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Writer keeps changing the live table during the build | The shadow is already out of date at the swap | Do not use this procedure as written; see the next unit |
| A **view** (a saved query) reads the table | In PostgreSQL it stays attached to the renamed old table | Redefine the view in the swap transaction, and test through it |
| Other tables have foreign keys pointing at it | The keys also follow the old table | Plan their replacement; a rename alone is not enough |
| Readers have specific access permissions | The shadow does not inherit them | Grant the same permissions before the swap |
| A long query is using the table | The rename waits, and later queries line up behind it | Keep `lock_timeout`; retry later |
| Saved offset is no longer retained in the stream | The old table cannot be brought up to date from there | Keep the records for the whole rollback window |
| Daily totals, ML features or search indexes were made from bad values | Swapping one table does not correct copies | Rebuild each affected output too |
| Very large table | Reading every difference by hand is impossible | Count all rows by verdict, then inspect samples of each group |
| No raw records or old versions were kept | There is nothing trustworthy to rebuild from | Stop; recover the inputs before attempting a rebuild |

Two full copies also need enough storage for both.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pipeline assigned `sale_date` using the UTC calendar date. The business needs the Manila date (UTC+8). A shadow table was built with the fix:
>
| order | sold_at (UTC) | old date, amount | new date, amount |
| --- | --- | --- | --- |
| A | Dec 4, 15:30 | Dec 4, 100 | Dec 4, 100 |
| B | Dec 4, 17:00 | Dec 4, 200 | Dec 5, 200 |
| C | Dec 4, 16:00 | Dec 4, 300 | Dec 4, 300 |
| D | Dec 5, 02:00 | Dec 5, 400 | Dec 5, 40 |
>
> State the expected-change rule, give each order a verdict, and decide whether to swap.

> [!check]- Answer & Why  
> **Rule:** only orders sold at or after 16:00 UTC (and before midnight UTC) move forward one date. Amounts never change.
>
| order | verdict | reason |
| --- | --- | --- |
| A | ok_unchanged | 23:30 on Dec 4 in Manila |
| B | ok_explained | 01:00 on Dec 5 in Manila |
| C | **UNEXPLAINED** | 16:00 UTC is exactly 00:00 on Dec 5 in Manila, so it should have moved |
| D | **UNEXPLAINED** | The amount changed, which the fix should never do |
>
> **Do not swap.** C suggests a boundary mistake, such as using "after 16:00" where "at or after" is needed; a day is the half-open interval [start, end). D is a second defect. Both tables have four rows and would pass a count check.

> [!question] Transfer: a search index  
> A help chatbot retrieves passages from a search index. The text-cleaning code removed all numbers, so "wait 30 seconds" became "wait seconds". The index is updated by a writer reading a stream of article changes, and the application finds the index through one configurable name. How would you repair it?

> [!check]- Answer & Why
>
> 1. Pause the writer, and record its offset and the article versions the live index reflects.
> 2. Build a **second index** with the corrected code from exactly those versions.
> 3. Compare by article and passage ID. Expect text changes only where the source article contains numbers, every such passage to regain them, and no missing or extra articles. Recompute **embeddings** (the numeric form of text used for search) for changed passages.
> 4. Test known questions, such as one whose answer is "30 seconds".
> 5. Point the configurable name at the new index in one atomic change, and start the corrected writer.
> 6. To roll back, pause, point the name back, restore the old code, and replay from the recorded offset.
>
> **Why:** the pattern does not depend on tables. It needs an isolated copy, a complete explanation of the differences, a single switch point and a retained way back. An equal passage count would say nothing about the missing numbers.

### Retention Anchors

**Decision triggers**

- "Published values are wrong" → rebuild beside, don't edit in place.
- "Counts match" → you have checked quantity only; now compare keys and values.
- "Something looks off after the swap" → pause the writer before touching names or offsets.

**Invariants**

- The shadow is built from pinned input that matches what the live table reflects.
- Every difference is explained, **and** every expected difference happened.
- At least one check comes from outside the two tables being compared.
- The names change in one transaction.
- Rollback needs the old table, the old code and a replayable offset.

**Error traps**

- `UPDATE ... SET x = x / 100`: rerunning it changes the answer again.
- Choosing records by date when the schema version is what matters.
- Removing delete records before picking the latest one.
- Assuming a compatible schema means an unchanged meaning.
- Restarting the old writer on the new table.
- Dropping the old table as soon as the swap commits.
