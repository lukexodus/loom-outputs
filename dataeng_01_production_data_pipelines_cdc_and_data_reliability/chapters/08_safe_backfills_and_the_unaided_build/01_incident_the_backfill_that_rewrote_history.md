## Incident: The Backfill That Rewrote History

An analyst is asked to fix one small bug in the sales figures for 1 December 2026: the daily job forgot to subtract discounts. The code change is one line. The analyst then runs the job again for that date, and the damage goes well beyond discounts.

### Advance Organizer

**Where you are.** You can capture changes from a source database, apply them safely, and check data before publishing it. This chapter asks what happens when you go back and **process the past again**.

**What you already have:**

- **Idempotent daily aggregator:** it recalculates a day's totals and overwrites that day, so repeating the same write does not add the totals twice.
- **Gates, quarantine and circuit breakers:** checks run before publishing, bad rows are set aside, and serious failures stop the pipeline.
- **The retry that inflated revenue:** repeating a plain append stores the same sale again.
- **Version guards and tombstones:** a destination can reject an older change, and remember that a key was deleted.

**The problem this unit solves.** A rerun produces numbers that differ from the original. You need to say *why* each one differs.

> [!question] Entry Prediction
>
> - On 1 December there were two orders: order 101 (amount 100.00, discount 10.00) and order 102 (amount 50.00, no discount).
> - On 2 December, a **job** (a program run on a schedule) added one report row per order with `INSERT`. Each row holds the customer's region, the customer's age in days (today minus signup date), the first promo code applied, and the amount.
> - Since then, the customer on order 101 has moved from North to East. Order 102 has two promo codes recorded at exactly the same time.
> - On 27 December, you fix the discount line and run the job again for 1 December. The report table has no unique constraint.
>
> Write down (a) the total revenue the report will now show for 1 December, and (b) which columns other than `amount` could differ from the first run.

> [!check]- Answer & Why  
> **(a) 290.00**, although the correct corrected total is 140.00. `INSERT` adds new rows and leaves the old ones: $100 + 50 + 90 + 50 = 290$.
>
> **(b) All three: region, age and promo code.** The job asks for the customer's region *now*, reads *today's* date, and picks between two tied promo rows with no rule for which wins. Fixing one line changed only one calculation, but rerunning recalculated every column.

### Concrete-to-Abstract Model

#### Concrete: the job that was rerun

A **backfill** is a run of a pipeline over a past period, to fill in missing output or to replace output already there. Common reasons are a bug fix, a new column, or an outage that left a hole.

```sql
-- daily_sales.sql   (:day is a parameter: the date being reported)
INSERT INTO sales_report
      (sale_date, order_id, region, customer_age_days, promo_code, amount)
SELECT o.order_date,
       o.order_id,
       c.region,
       CURRENT_DATE - c.signup_date,     -- whole days
       p.promo_code,
       o.amount                          -- the fix: o.amount - o.discount
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
LEFT JOIN (
    SELECT order_id, promo_code,
           ROW_NUMBER() OVER (PARTITION BY order_id
                              ORDER BY applied_at) AS rn
    FROM promo_events
) p ON p.order_id = o.order_id AND p.rn = 1
WHERE o.order_date = :day;
```

The table after the 27 December run:

| Written on | order_id | region | customer_age_days | promo_code | amount |
| --- | --- | --- | --- | --- | --- |
| 2 Dec | 101 | North | 31 | WELCOME | 100.00 |
| 2 Dec | 102 | South | 200 | FLASH | 50.00 |
| 27 Dec | 101 | East | 56 | WELCOME | 90.00 |
| 27 Dec | 102 | South | 225 | BUNDLE | 50.00 |

(The "Written on" column is added here to help you read the table.)

#### Representational: what the job really reads and writes

The job is told one thing, the date. It reads several others.

```mermaid
flowchart LR
    D["Requested day: 1 Dec"] --> J["Job code"]
    O["Orders for that day"] --> J
    C["Customers table as it is now"] --> J
    K["Clock at run time"] --> J
    P["Promo rows, tied in time"] --> J
    J -->|"write"| R["Stored report"]
    L["Live pipeline"] -->|"write at the same time"| R
```

Reading the arrows gives two separate questions:

1. **Read side:** will the job compute the same values as before?
2. **Write side:** what will writing those values do to what is already stored?

#### Abstract: the rule a safe backfill must satisfy

> **Every difference between the old and new output is explained and wanted, no record is stored twice, and no record is moved back to an older state.**

#### Read side: sources of nondeterminism

A computation is **deterministic** if it gives the same result every time you run it. A **source of nondeterminism** is anything that lets the same code, asked for the same date, give a different result.

| Source | What it looks like in code | What goes wrong in a backfill |
| --- | --- | --- |
| **Clock read** | `CURRENT_DATE`, `NOW()`, `date.today()` | The answer describes the day you *ran* the job |
| **Current lookup** | A join to a table that gets updated, such as `customers` | Today's facts are attached to old events |
| **Ordering tie** | `ORDER BY applied_at` where two rows share that value | Either row may be picked, and SQL promises neither |

Notice that the original value `31` was already describing the run day (2 December), not the order day. The rerun only made that visible.

The current lookup is the same mistake you avoided in **point-in-time feature joins**: attaching information from after the event to the event.

#### Write side: appends and stale overwrites

An **append** is the failure you saw with the retried load. The rerun adds rows beside the old ones. If the backfill is retried, it adds them again.

A **stale overwrite of live data** happens when a backfill writes a value it read earlier over a newer value that the live pipeline stored in the meantime. Suppose the report also has `status` and `version` columns, kept current by change data capture (CDC).

```mermaid
sequenceDiagram
    participant S as Source database
    participant B as Backfill
    participant L as Live pipeline
    participant R as Report row 101
    B->>S: 10.00 read order 101
    S-->>B: paid, version 7
    S->>L: 10.20 refund commits, version 8
    L->>R: write refunded, version 8
    Note over B: still working through many days
    B->>R: 10.40 write paid, version 7
    Note over R: shows paid, but the source says refunded
```

This error does not repair itself. The live pipeline already processed the refund and moved past it, so it will not send it again unless something else changes that order.

Your **version guard** applies here. It needs a unique constraint on `order_id`, and every writer must store the version.

```sql
INSERT INTO sales_report (order_id, status, amount, version)
VALUES (101, 'paid', 90.00, 7)
ON CONFLICT (order_id) DO UPDATE
SET status  = EXCLUDED.status,
    amount  = EXCLUDED.amount,
    version = EXCLUDED.version
WHERE sales_report.version <= EXCLUDED.version;
```

(`EXCLUDED` means the row you tried to insert.) The stored version 8 is not `<= 7`, so the old value is rejected.

The `<=` is deliberate. A backfill often needs to replace a row of the *same* version with a corrected calculation, and a strict `<` would block the fix.

The guard has limits:

- A row rejected by the guard keeps the live pipeline's calculation, so the live pipeline must already run the fixed code.
- If a delete removed the row completely, there is no version to compare against, and the upsert brings the row back. A **tombstone** that keeps the version prevents this.
- A change in `customers` does not raise the order's version. The guard does nothing about current lookups.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: attribute every difference

Finance had saved an export of the 1 December report on 2 December. That gives us something to compare against.

**Step 1. Count rows per key.** *Why first:* duplicates distort every total, and you cannot compare values until you know which rows pair up.

```sql
SELECT order_id, COUNT(*)
FROM sales_report
WHERE sale_date = '2026-12-01'
GROUP BY order_id;
```

Both orders return 2. **Cause: append.**

**Step 2. Pair old and new rows by `order_id`, then compare column by column.** *Why:* a total can hide changes that cancel out or that are not numbers at all.

**Step 3. For each difference, find evidence for one cause.** *Why:* "the data changed" is not a diagnosis. Each cause needs a different repair.

| Difference | Evidence to check | Attribution |
| --- | --- | --- |
| 101 amount: 100.00 to 90.00 | The discount is 10.00 | **Intended fix** |
| 101 region: North to East | `customers` was updated on 15 December | **Current lookup** |
| 101 age: 31 to 56 | The code uses `CURRENT_DATE`, and the runs were 25 days apart | **Clock read** |
| 102 age: 200 to 225 | Same code, same 25 days | **Clock read** |
| 102 promo: FLASH to BUNDLE | Two rows share one `applied_at` | **Ordering tie** |

To find ties, group by the columns you sort within. `HAVING` filters groups, much as `WHERE` filters rows.

```sql
SELECT order_id, applied_at, COUNT(*)
FROM promo_events
GROUP BY order_id, applied_at
HAVING COUNT(*) > 1;
```

**Step 4. Decide.** Only one difference was wanted. Neither FLASH nor BUNDLE is provably first, but switching between them still changes a filed report.

The team restores the day from the export and changes order 101's amount to 90.00, all in one transaction. That rescue worked only because someone happened to save a copy.

One more bucket matters: a difference can come from **input that really is new**, such as a 1 December order that arrived late, after the first run. That may be a legitimate correction. Show the evidence for it too.

#### Faded practice: your turn

> [!question] Complete the attribution  
> A shipment report for 5 December was first built on 6 December and backfilled on 27 December. Each shipment still has exactly one row. The code includes:
>
> - `CURRENT_DATE > s.due_date AS is_overdue`
> - the first carrier scan, chosen with `ORDER BY scanned_at`
> - a join to `warehouses` for the manager's name
>
> The shipment is due on 8 December. The backfill read the status at 09.00, the parcel was marked delivered at 09.10, and the backfill wrote at 09.30.
>
| Column | Before backfill | After backfill | Cause |
| --- | --- | --- | --- |
| manager | Ana | Ben | **Current lookup:** the warehouse changed manager on 12 December |
| is_overdue | false | true | ? |
| carrier | RedVan | BlueBike | ? |
| status | delivered (version 4) | in_transit (version 3) | ? |
>
> Fill in each `?`, name the evidence, and say which of the three a version guard would have stopped.

> [!check]- Answer & Why
>
> - **is_overdue: clock read.** On 6 December the date was not past 8 December, and on 27 December it was. The shipment's own history did not need to change for the answer to flip.
> - **carrier: ordering tie (to confirm).** Check for two scans with the same `scanned_at`. If they exist, nothing decides which comes first. If they do not, look for a new or corrected scan instead.
> - **status: stale overwrite.** The backfill held version 3 while the live pipeline stored version 4.
>
> A version guard stops **only the status** error. The other two are computed from things the shipment's version does not track.

#### Misconception repair

**"A backfill is just the normal job run on old dates."** The code may be the same, but the situation is not.

|  | Normal daily run | Backfill weeks later |
| --- | --- | --- |
| Output for that date | Usually empty | Already filed and in use |
| Clock and lookup tables | Close to the event | Moved on |
| Live writes to the same records | Possible | Still happening, while the backfill holds older reads |
| Input records | Today's shape | May have an older shape, causing a loud failure or a silent null |
| Stored raw deliveries | Few repeats so far | Every repeat kept since then, which a plain reread counts again |

**"The same code always produces the same output."** Run this. The function is identical both times.

```python
from datetime import date

def applied_at(promo):
    return promo["applied_at"]

def build_row(signup, promos, today):
    first = sorted(promos, key=applied_at)[0]
    return (today - signup).days, first["code"]

flash = {"code": "FLASH", "applied_at": "10:00:00"}
bundle = {"code": "BUNDLE", "applied_at": "10:00:00"}
signup = date(2026, 5, 16)

print(build_row(signup, [flash, bundle], date(2026, 12, 2)))   # (200, 'FLASH')
print(build_row(signup, [bundle, flash], date(2026, 12, 27)))  # (225, 'BUNDLE')
```

Python keeps tied items in the order it received them, so the winner depends on input order. A database makes no promise about tied rows. Getting the same winner in a test does not prove you will get it next time.

**"The row count and total look right, so the backfill passed."** Suppose you had replaced the old rows instead of appending. You would see two rows and a total of 140.00, both correct, while region, age and promo code had silently changed. Counts and totals cannot see that. This is a **check blind spot**.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate says: "Our backfill overwrites whole days, so it is idempotent, so it is safe." Explain what overwriting does protect against, and give two ways the backfill can still corrupt data.

> [!check]- Answer & Why  
> Overwriting stops rows or totals from **piling up** when the same result is written again.
>
> It does not make the second calculation equal the first. A clock read, current lookup or ordering tie can produce different values, and the overwrite stores them faithfully.
>
> It also does not check freshness. If the backfill read a day before a live refund and wrote afterwards, replacing the whole day erases the refund. A safe *write method* does not make the *values* right or current.

> [!question] 2. Apply it somewhere new  
> A shop rebuilds its product search index (the stored entries a retrieval system searches). The backfill reads all products at 09.00. At 09.15 a recalled product is deleted, and the live pipeline removes its entry. At 09.30 the backfill writes its results with an upsert keyed on `product_id`. Each entry also gets `is_new`, calculated as "listed within the last 30 days from today".
>
> What goes wrong, what kind of cause is each problem, and what stops the first one?

> [!check]- Answer & Why  
> **The recalled product returns: a stale overwrite.** The backfill writes what was true at 09.00. An upsert inserts when the key is absent, so it recreates the entry. Customers can now find a recalled item.
>
> To stop it, the delete must leave a **tombstone with a newer version**, and the backfill write must be guarded against that version. An upsert without a remembered delete is not enough.
>
> **`is_new` may flip: a clock read.** Products that were new at the original indexing may no longer be new on the rerun day. Whether that is wanted depends on what `is_new` is meant to describe. Decide that on purpose, not by accident.

### Retention Anchors

**Core primitives**

- **Backfill:** processing a past period again to fill or replace output.
- **Sources of nondeterminism:** clock reads, current lookups and ordering ties.
- **Stale overwrite of live data:** an older read written over a newer value.

**Causal edges**

- Clock read → the answer follows the run day.
- Updated lookup table → today's facts attach to old events.
- Tie in the sort → the chosen row can change.
- Plain append → a rerun stores records twice.
- Read, then live change, then backfill write → the newer value is lost.

**Boundary conditions**

- Overwriting prevents pile-up. It does not guarantee the same values or fresh values.
- A version guard rejects older versions of that record. It cannot detect a changed lookup, clock or tie.
- A deleted record needs a remembered version, or a backfill can bring it back.
- Not every difference is a fault: it may be the intended fix or genuinely new input. Each needs evidence.

**The habit to keep:** compare the rerun with the original, then give every difference a named cause. The next unit, on deterministic reprocessing, turns these causes into design changes.
