## Expectations as Executable Queries

### Advance Organizer

At 9:00 the revenue dashboard shows a number. No job failed and no error was logged. The number is still wrong, because some rows underneath it are broken.

In the last chapter's incident, every row arrived but every price was wrong. A successful load shows that data moved, not that it is right.

**Goal.** You will turn statements about correct data into queries that return the exact rows breaking them: missing values, duplicates, out-of-range values, disallowed values, and references to records that do not exist.

**What you build on:**

- **Filtering and grouping:** `WHERE` keeps rows, and `GROUP BY` with `COUNT` summarizes them.
- **Joins:** a left join keeps every left-hand row, even without a match. A one-to-many match can multiply rows.
- **Pipeline invariants:** an invariant is a statement that must stay true however the pipeline runs, retries or crashes.

**When to use this procedure:** after data lands in a **sink** (the destination table your pipeline writes), and before you trust what dashboards or ML features read from it.

An **expectation** is one plain sentence about what must be true, such as "every order item has a price".

> [!question] Entry Prediction  
> Your pipeline copies a shop database into a sink. At the source, `item_id` is a primary key, `unit_price_cents` cannot be empty, `quantity` must be positive, and every item must point to a real order. The source holds items 9001 to 9006.
>
> The sink's `orders` table holds orders 501, 502 and 503. Its `order_items` table holds:
>
| item_id | order_id | quantity | unit_price_cents | source_lsn |
| --- | --- | --- | --- | --- |
| 9001 | 501 | 2 | 1250 | 40 |
| 9002 | 501 | 1 | 400 | 41 |
| 9002 | 501 | 1 | 400 | 41 |
| 9003 | 502 | -1 | 800 | 44 |
| 9004 | 502 | 1 | NULL | 45 |
| 9005 | 777 | 3 | 500 | 52 |
>
> (`source_lsn` is the change's position in the source log. `NULL` means no value.)
>
> What does `SELECT SUM(quantity * unit_price_cents) FROM order_items` do? Would comparing source and sink row counts raise an alarm?

> [!check]- Answer & Why  
> The query returns **4000** ($40.00) with no error: $2500 + 400 + 400 - 800 + 1500 = 4000$.
>
> The duplicate is counted twice, the negative quantity subtracts money, and the `NULL` price vanishes because `SUM` skips `NULL`.
>
> The row counts are 6 and 6, so no alarm. Item 9006 is missing and item 9002 appears twice, and the two errors cancel in the count.

### Conceptual Why + Worked Example

#### Why source constraints do not protect the sink

A **constraint** is a rule the database itself enforces by rejecting a bad write. It guards only the table it is declared on.

A tempting belief is "the source already enforces these rules, so the sink must be fine." The sink is a different table, filled by different code.

| Sink defect | One way it can happen despite a correct source |
| --- | --- |
| `NULL` price | The producer renamed the price field. Both old and new fields had defaults, so the compatibility check passed and the reader filled `NULL`. |
| Quantity `-1` | A correction meant to retract an old amount from a total was stored as an item. |
| Item 9002 twice | A load succeeded, its acknowledgement was lost, and the retry appended the row again. |
| Item pointing to order 777 | Items were applied before their orders, or an order change was lost. |

Sinks often enforce less than sources. Several cloud warehouses, including BigQuery and Snowflake's standard tables, let you declare primary and foreign keys without enforcing them.

The source may also never have had the rule. In our shop, nothing at the source limits which text `status` can hold.

#### The core idea: a violation query

A **violation query** is a `SELECT` that returns the rows breaking one expectation. Zero rows means the expectation holds for the data the query examined. Each returned row is evidence.

Build one in three moves:

1. State the expectation: "every item has a price of zero or more."
2. Negate it: "the price is missing **or** below zero."
3. Select the record's key and the offending value.

```mermaid
flowchart LR
    S[("Source: constraints enforced here")] --> P["Pipeline: capture, decode, transform, load"]
    P --> K[("Sink: rules may not be enforced")]
    K --> Q{"Violation queries"}
    Q -->|"zero rows"| G["Rule holds for rows checked"]
    Q -->|"one or more rows"| E["Offending keys and values"]
    E --> D["Trace the cause"]
    D --> F["Fix the cause, repair rows, rerun"]
    F --> K
```

#### Steps 1 to 3: column domain rules

A **column domain rule** says which values a column may hold. You can judge it by looking at one row at a time.

One SQL behavior matters here. Comparing `NULL` with anything gives neither true nor false, but *unknown*. `WHERE` keeps only rows where the condition is true. So `quantity < 1` silently skips a missing quantity, and you must ask for it with `IS NULL`.

**Step 1, presence and lower bound.**

```sql
SELECT item_id, unit_price_cents
FROM order_items
WHERE unit_price_cents IS NULL      -- missing: comparisons cannot find this
   OR unit_price_cents < 0;         -- impossible: a negative price
```

This returns item 9004.

**Step 2, range.** Assume the shop owner says one line may hold 1 to 100 units.

```sql
SELECT item_id, quantity
FROM order_items
WHERE quantity IS NULL
   OR quantity < 1                  -- 1 itself is allowed
   OR quantity > 100;               -- 100 itself is allowed
```

This returns item 9003. The limits come from the business meaning. If you copied them from whatever the table holds today, `-1` would become "normal".

**Step 3, allowed values.** `NOT IN` is true when a value matches nothing in a list. Suppose order 503 has the status `'PAID'`.

```sql
SELECT order_id, status
FROM orders
WHERE status IS NULL
   OR status NOT IN ('pending', 'paid', 'shipped', 'cancelled');
```

This returns order 503. In this example the comparison is case-sensitive, so a report filtering on `status = 'paid'` would skip that order.

#### Step 4: duplicates

Uniqueness cannot be judged one row at a time, because you must compare rows. Group by the key and keep the groups with more than one member.

`HAVING` filters **groups** after counting, whereas `WHERE` filters rows before grouping.

```sql
SELECT item_id,
       COUNT(*)        AS copies,
       MIN(source_lsn) AS first_lsn,   -- smallest position in the group
       MAX(source_lsn) AS last_lsn     -- largest position in the group
FROM order_items
GROUP BY item_id
HAVING COUNT(*) > 1;
```

The result is `(9002, 2, 41, 41)`. The extra columns are there for diagnosis:

- **Same key, same position** suggests one change delivered twice. Confirm it against your change records.
- **Same key, different positions** suggests two changes (say, an insert and a later update) were both appended instead of applied to one row.

A key rule has two parts, **present and unique**, so also check `item_id IS NULL`.

This query detects duplicates but does not prevent them. At-least-once delivery can send a change again. To get effectively-once results, the sink must be idempotent, for example by using an upsert on a unique key.

#### Step 5: referential checks

A **referential check** verifies that each reference points to an existing record. The referring row is the *child* (an item), and the record it names is the *parent* (an order). A child with no parent is an **orphan**.

```sql
SELECT c.item_id, c.order_id
FROM order_items AS c
LEFT JOIN orders AS p
       ON p.order_id = c.order_id
WHERE c.order_id IS NOT NULL   -- missing references get their own rule
  AND p.order_id IS NULL;      -- no parent matched
```

The left join keeps every item. Where no order matches, the order's columns are filled with `NULL`, so `p.order_id IS NULL` isolates the orphans. This returns `(9005, 777)`.

The join fan-out trap does not inflate this result: an unmatched child appears exactly once.

Avoid writing this as `order_id NOT IN (SELECT order_id FROM orders)`. If that list contains even one `NULL`, the condition is never true. The query returns zero rows and looks like a pass.

#### Step 6: run them together and keep the rows

This script runs as written, using Python's built-in SQLite database.

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.executescript("""
CREATE TABLE orders (order_id INTEGER, status TEXT);
CREATE TABLE order_items (item_id INTEGER, order_id INTEGER,
  quantity INTEGER, unit_price_cents INTEGER, source_lsn INTEGER);
INSERT INTO orders VALUES (501,'paid'), (502,'shipped'), (503,'PAID');
INSERT INTO order_items VALUES
  (9001,501,2,1250,40), (9002,501,1,400,41), (9002,501,1,400,41),
  (9003,502,-1,800,44), (9004,502,1,NULL,45), (9005,777,3,500,52);
""")

CHECKS = {
    "price_domain": """SELECT item_id, unit_price_cents FROM order_items
        WHERE unit_price_cents IS NULL OR unit_price_cents < 0""",
    "quantity_domain": """SELECT item_id, quantity FROM order_items
        WHERE quantity IS NULL OR quantity < 1 OR quantity > 100""",
    "status_domain": """SELECT order_id, status FROM orders
        WHERE status IS NULL
           OR status NOT IN ('pending','paid','shipped','cancelled')""",
    "item_duplicate": """SELECT item_id, COUNT(*) FROM order_items
        GROUP BY item_id HAVING COUNT(*) > 1""",
    "item_keys_missing": """SELECT item_id, order_id FROM order_items
        WHERE item_id IS NULL OR order_id IS NULL""",
    "item_orphan": """SELECT c.item_id, c.order_id FROM order_items AS c
        LEFT JOIN orders AS p ON p.order_id = c.order_id
        WHERE c.order_id IS NOT NULL AND p.order_id IS NULL""",
}

for rule, sql in CHECKS.items():
    rows = conn.execute(sql).fetchall()
    print(rule, len(rows), rows)
```

```text
price_domain 1 [(9004, None)]
quantity_domain 1 [(9003, -1)]
status_domain 1 [(503, 'PAID')]
item_duplicate 1 [(9002, 2)]
item_keys_missing 0 []
item_orphan 1 [(9005, 777)]
```

The same key pair (present and unique) should also be checked on `orders.order_id`.

#### Why a pass or fail result is not enough

`FAIL` tells you that something is wrong. The rows tell you what to do next.

| Question during an incident | `FAIL` | Offending rows |
| --- | --- | --- |
| One record or a million? | Unknown | Count them |
| Which consumers are affected? | Unknown | Trace the keys and columns |
| When did it start? | Unknown | Inspect source positions or load times |
| What needs repair? | Unknown | These exact keys |
| Did the repair work? | Only overall | These keys no longer appear |

For large results, report the total count plus a sample of rows, and keep the query so anyone can fetch the rest.

### Faded Example

Payments land in the same sink, where orders 501, 502 and 503 exist.

| payment_id | order_id | amount_cents | method |
| --- | --- | --- | --- |
| 71 | 501 | 2900 | card |
| 72 | 502 | 0 | cash |
| 73 | 503 | 1500 | NULL |
| 74 | NULL | 800 | card |
| 75 | 888 | 600 | Card |
| 75 | 888 | 600 | Card |

The expectations are:

- `payment_id` is unique.
- `amount_cents` is present and above zero.
- `method` is present and is `card`, `cash` or `transfer`.
- `order_id` is present and names an existing order.

> [!question] Fill the blanks and predict each result
>
> 
>
```sql
-- A. Duplicates
SELECT payment_id, COUNT(*) FROM payments
______ payment_id
______ COUNT(*) > 1;

-- B. Method domain
SELECT payment_id, method FROM payments
WHERE method ______
   OR method ______ ('card', 'cash', 'transfer');

-- C. Orphans
SELECT c.payment_id, c.order_id FROM payments AS c
LEFT JOIN orders AS p ON ______
WHERE c.order_id ______
  AND p.order_id ______;
```
>
> Then write the two rules not covered above: the amount rule and the missing-reference rule.

> [!check]- Answer & Why  
> **A:** `GROUP BY`, then `HAVING`. It returns one row, `(75, 2)`. `HAVING` is needed because the count exists only after grouping.
>
> **B:** `IS NULL`, then `NOT IN`. It returns three rows: payment 73 once and payment 75 twice. A row check reports every bad row, including both copies. `'Card'` does not match `'card'` here.
>
> **C:** `p.order_id = c.order_id`, then `IS NOT NULL`, then `IS NULL`. It returns payment 75 twice. Payment 74 is left out because it names no order at all.
>
> **Amount**, which returns payment 72:
>
> 
>
```sql
SELECT payment_id, amount_cents FROM payments
WHERE amount_cents IS NULL OR amount_cents <= 0;
```
>
> **Missing reference**, which returns payment 74:
>
> 
>
```sql
SELECT payment_id FROM payments WHERE order_id IS NULL;
```
>
> Keeping "missing" separate from "orphaned" matters because they usually lead you to different causes.

### Boundary Conditions & Failure Modes

#### The rule must match what one row stands for

A table's **grain** is what one of its rows represents. In a current-state table, one row is one item, so `item_id` must be unique. In a raw change table, one row is one change, so the same item rightly appears many times. There, test uniqueness of the change's identity instead, such as its event ID.

#### A moving sink can show temporary orphans

If parents and children are applied separately, a child may arrive first. Check again after the allowed lag. An orphan that outlasts your freshness objective needs investigation. Applying each source transaction as a whole prevents a parent and child committed together from appearing apart.

#### Zero rows does not mean correct data

| Failure | Why these checks stay quiet |
| --- | --- |
| Item 9006 never arrived | A query over sink rows cannot return a row that is absent. |
| A hard delete was missed by polling `updated_at` | The leftover ghost row still looks valid. |
| A price of 1250 cents is stored as 12 | 12 is present and in range. |

The last case is semantic corruption: valid shape, wrong meaning. Row counts and schema compatibility checks do not inspect whether that value is right. Catching these failures requires other evidence, usually a comparison with the source.

#### Limiting the scan can hide a duplicate

Checking large tables is expensive. Run these queries on the sink, so that long scans do not compete with the source's writes.

If you check only newly loaded rows, domain rules still work for those rows. A duplicate check does not, because the other copy may be older. Take the keys in the new load, then count **all** sink rows for those keys.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: room bookings  
> The sink table `rooms` holds `room_id` 1 and 2. The table `bookings` holds:
>
| booking_id | room_id | guests | state |
| --- | --- | --- | --- |
| 10 | 1 | 2 | confirmed |
| 11 | 2 | NULL | held |
| 12 | 3 | 4 | confirmed |
| 13 | NULL | 9 | canceled |
| 14 | 1 | 1 | NULL |
| 14 | 1 | 1 | NULL |
>
> Expectations: `booking_id` is present and unique. `guests` is present and from 1 to 6. `state` is present and is `held`, `confirmed` or `cancelled`. `room_id` is present and names a real room.
>
> Write the violation queries without looking above, and list what each returns.

> [!check]- Answer & Why
>
> 
>
```sql
SELECT booking_id FROM bookings WHERE booking_id IS NULL;      -- none

SELECT booking_id, COUNT(*) FROM bookings
GROUP BY booking_id HAVING COUNT(*) > 1;                       -- (14, 2)

SELECT booking_id, guests FROM bookings
WHERE guests IS NULL OR guests < 1 OR guests > 6;              -- 11, 13

SELECT booking_id, state FROM bookings
WHERE state IS NULL
   OR state NOT IN ('held', 'confirmed', 'cancelled');         -- 13, 14, 14

SELECT booking_id FROM bookings WHERE room_id IS NULL;         -- 13

SELECT b.booking_id, b.room_id FROM bookings AS b
LEFT JOIN rooms AS r ON r.room_id = b.room_id
WHERE b.room_id IS NOT NULL AND r.room_id IS NULL;             -- (12, 3)
```
>
> Booking 13 breaks three rules, partly because `canceled` has one "l". Three hits on one record are three findings, not three bad records. Without the `IS NULL` branches, you would miss bookings 11 and 14.

> [!question] Transfer: features for a model  
> An ML model reads `daily_features(user_id, day, spend_cents)`, which should hold one row per user per day. A `users` table in the same sink is copied by polling `updated_at`.
>
> 1. Write the duplicate check.
> 2. All checks, including the orphan check, return zero rows. Yet a user hard-deleted at the source last week still has feature rows. Why did everything pass, and what would expose the problem?

> [!check]- Answer & Why  
> **1.** The key is the *pair* of columns:
>
> 
>
```sql
SELECT user_id, day, COUNT(*) FROM daily_features
GROUP BY user_id, day
HAVING COUNT(*) > 1;
```
>
> Grouping by `user_id` alone would flag every user with more than one day of history.
>
> **2.** Polling asks for rows that changed, but a deleted row is no longer there to be returned. The sink keeps a ghost user. The feature rows therefore have a matching parent, and the sink is consistent with itself while disagreeing with the source.
>
> Comparing the source and sink key sets (key-set reconciliation) would expose the ghost. Log-based change data capture can prevent this failure, because it records the delete, provided the table is captured and the sink applies the delete. The derived feature rows must then be handled too.

### Retention Anchors

**Decision triggers**

| You want to say | Write |
| --- | --- |
| "This must exist" | `column IS NULL` |
| "This must be within limits" | Missing, or below, or above |
| "This must be one of these" | Missing, or `NOT IN` the list |
| "This must appear once" | `GROUP BY` the key, `HAVING COUNT(*) > 1` |
| "This must point to something real" | Left join, then keep the unmatched rows |

**Invariants**

- A violation query returns evidence. Zero rows means only that this rule held for the rows examined.
- Each check belongs to a specific table and grain.
- Source constraints protect source writes. The sink needs its own checks.

**Error traps**

- Forgetting that comparisons skip `NULL`.
- Using `NOT IN` against a list that may contain `NULL`.
- Reporting `FAIL` without keys and values.
- Treating a duplicate check as a replacement for an idempotent sink.
- Treating all-green checks or matching row counts as proof of correctness.

Next come reconciliation and business rules, which target some of the failures that looked valid here.
