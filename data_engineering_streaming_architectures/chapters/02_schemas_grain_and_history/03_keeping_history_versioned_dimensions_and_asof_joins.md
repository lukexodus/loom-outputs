## Keeping History: Versioned Dimensions and As-Of Joins

### Advance Organizer

**Goal.** You will record a customer's address change without destroying the old address, and join each order to the address that was valid when the order was placed.

**Refreshers.**

- **Facts and dimensions:** a fact table records events (orders), and a dimension table describes the things involved (customers).
- **Atomicity:** a group of changes takes effect completely or not at all, and the write-ahead log helps the database keep that promise through a crash.
- **Time:** a UTC instant names one moment everywhere, while local dates depend on a time zone and machine clocks can disagree.
- **Join fan-out:** if one row matches two rows in a join, it appears twice in the result.

**Use this procedure when** a report must describe things *as they were when the event happened*, such as sales by the customer's city at order time.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Versioned dimension row** | One row for each period in which a customer's details stayed the same |
| **Half-open validity interval** | A time period that includes its start and excludes its end |
| **As-of join** | A join that picks the version valid at the event's time |

> [!question] Entry Prediction  
> Aiko (customer 42) lived in Osaka, then moved to Nagoya on 10 March 2026. The application ran `UPDATE` on her single customer row, so it now says `Nagoya`.
>
| order_id | ordered_at (UTC) | amount |
| --- | --- | --- |
| 101 | 2026-02-14 09:00 | 30 |
| 102 | 2026-03-09 23:59 | 20 |
| 103 | 2026-03-10 00:00 | 50 |
| 104 | 2026-04-02 11:00 | 40 |
>
> You join orders to customers and total the amount by city. What does the report show? What should it show? Can a better query fix it?

> [!check]- Answer & Why  
> It shows **Nagoya 140**. Taking the move as effective at 00:00 UTC on 10 March, it should show **Osaka 50, Nagoya 90**.
>
> No query against these two tables can reliably fix it. `UPDATE` replaced `Osaka`, so the customer table no longer holds that fact. The fix has to happen **when the change is written**, by keeping both versions.

### Conceptual Why + Worked Example

#### Step 1: Store one row per version

Instead of overwriting the city, end the old row and add a new one.

| customer_id | city | valid_from | valid_to |
| --- | --- | --- | --- |
| 42 | Osaka | 2026-01-05 00:00 | 2026-03-10 00:00 |
| 42 | Nagoya | 2026-03-10 00:00 | NULL |

Here `NULL` in `valid_to` is our convention for "no end recorded yet". We call that the **open** version.

The grain changes from "one row per customer" to "one row per customer per period of unchanged details". So `customer_id` alone is no longer unique, and the key becomes the pair `(customer_id, valid_from)`.

```sql
CREATE TABLE customer_dim (
  customer_id INT         NOT NULL,
  city        TEXT        NOT NULL,
  valid_from  TIMESTAMPTZ NOT NULL,   -- TIMESTAMPTZ holds a UTC instant
  valid_to    TIMESTAMPTZ,            -- NULL = open version
  PRIMARY KEY (customer_id, valid_from),
  CHECK (valid_to > valid_from)       -- reject backwards or empty periods
);

-- Allow at most one open version per customer
CREATE UNIQUE INDEX one_open_version
  ON customer_dim (customer_id) WHERE valid_to IS NULL;

INSERT INTO customer_dim
VALUES (42, 'Osaka', '2026-01-05 00:00+00', NULL);
```

A `CHECK` is a rule the database tests on every write. It lets the open row through, because comparing with `NULL` gives "unknown" and a `CHECK` rejects only "false".

#### Step 2: Decide who owns the boundary instant

The Osaka row ends at the exact instant the Nagoya row starts. A version with start $f$ and end $e$ covers time $t$ when:

$$
f \le t < e
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" style="max-width:100%;height:auto" fill="currentColor" font-family="sans-serif" font-size="13">  
 <title>Half-open validity intervals and order times for customer 42 (svg_diagram)</title>  
 <line x1="60" y1="60" x2="374" y2="60" stroke="currentColor" stroke-width="3" />  
 <circle cx="60" cy="60" r="6" />  
 <circle cx="380" cy="60" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="200" y="45" text-anchor="middle">Osaka version</text>  
 <line x1="380" y1="110" x2="640" y2="110" stroke="currentColor" stroke-width="3" />  
 <circle cx="380" cy="110" r="6" />  
 <polygon points="640,104 656,110 640,116" />  
 <text x="510" y="95" text-anchor="middle">Nagoya version (open)</text>  
 <line x1="380" y1="30" x2="380" y2="180" stroke="currentColor" stroke-dasharray="4 4" />  
 <text x="380" y="20" text-anchor="middle">10 Mar 00:00</text>  
 <line x1="60" y1="170" x2="656" y2="170" stroke="currentColor" />  
 <circle cx="200" cy="170" r="4" />  
 <circle cx="340" cy="170" r="4" />  
 <circle cx="380" cy="170" r="4" />  
 <circle cx="540" cy="170" r="4" />  
 <text x="200" y="192" text-anchor="middle">order 101</text>  
 <text x="345" y="192" text-anchor="end">order 102</text>  
 <text x="375" y="212" text-anchor="start">order 103</text>  
 <text x="540" y="192" text-anchor="middle">order 104</text>  
 <text x="60" y="222" font-size="11">Filled dot: included. Hollow dot: excluded. Not to scale.</text>  
</svg>

Because the old end equals the new start, the periods touch without overlapping. Every instant from 5 January onward belongs to exactly one version.

#### Step 3: Apply the change

The direct approach uses two statements in one transaction:

```sql
BEGIN;
UPDATE customer_dim SET valid_to = '2026-03-10 00:00+00'
 WHERE customer_id = 42 AND valid_to IS NULL;      -- end the old version
INSERT INTO customer_dim
VALUES (42, 'Nagoya', '2026-03-10 00:00+00', NULL); -- start the new one
COMMIT;
```

The transaction matters. Without it, a crash between the statements could leave Aiko with no open version, and her later orders would match nothing.

**The remaining problem:** if a retry delivers this change again, the `UPDATE` tries to give the Nagoya row an empty period. The `CHECK` rejects it and the transaction fails. A replay-safe (idempotent) write should do nothing instead:

```sql
WITH closed AS (
  UPDATE customer_dim
     SET valid_to = '2026-03-10 00:00+00'
   WHERE customer_id = 42
     AND valid_to IS NULL                    -- only the open version
     AND city <> 'Nagoya'                    -- only if the city differs
     AND valid_from < '2026-03-10 00:00+00'  -- only if the change is newer
  RETURNING customer_id
)
INSERT INTO customer_dim (customer_id, city, valid_from, valid_to)
SELECT customer_id, 'Nagoya', TIMESTAMPTZ '2026-03-10 00:00+00', NULL
  FROM closed;
```

`RETURNING` hands back the rows the `UPDATE` changed, and `WITH closed AS (...)` names that result. The `INSERT` adds one new version for each returned row.

- **First delivery:** one row is closed, so one row is inserted.
- **Second delivery:** the open city is already `Nagoya`, so nothing is closed and nothing is inserted.
- **Atomicity:** this is a single PostgreSQL statement, so both changes succeed or neither does.

#### Step 4: Join each order as of its own time

```sql
SELECT d.city, SUM(o.amount) AS revenue
FROM orders AS o
JOIN customer_dim AS d
  ON  d.customer_id = o.customer_id        -- same customer
  AND o.ordered_at >= d.valid_from         -- version had started
  AND (o.ordered_at < d.valid_to           -- and had not ended
       OR d.valid_to IS NULL)              -- or is still open
GROUP BY d.city;
```

The `IS NULL` branch is required because `ordered_at < NULL` is unknown, which would drop every match to the open version. The parentheses keep the `OR` limited to the end-time test.

Trace each order against both versions:

| order | Osaka: 5 Jan up to 10 Mar | Nagoya: 10 Mar onward | result |
| --- | --- | --- | --- |
| 101 (14 Feb) | match | not started | Osaka |
| 102 (9 Mar 23:59) | match | not started | Osaka |
| 103 (10 Mar 00:00) | end excluded | start included | Nagoya |
| 104 (2 Apr) | ended | match | Nagoya |

Result: **Osaka 50, Nagoya 90**.

#### Two tempting mistakes

**Misconception 1: "Joining to the current row gives a correct historical report."** Adding only `d.valid_to IS NULL` to a customer-ID join gives Nagoya 140. The grand total is still right, so checking the total will not reveal that 50 is in the wrong city.

**Misconception 2: "Inclusive start and end times cannot double-match."** `BETWEEN` includes both ends:

| End-time rule | What goes wrong |
| --- | --- |
| `ordered_at BETWEEN valid_from AND valid_to`, open end handled | Order 103 matches both rows. The total becomes 190 instead of 140. |
| Same, but Osaka ends at `23:59:59` | An order at `23:59:59.5` matches neither row, and an inner join silently drops it. |
| Half-open: `>= valid_from` and `< valid_to` | Adjacent versions have no overlap and no gap. |

### Faded Example

> [!question] Fill in the five blanks  
> Ben (customer 7) has an open version with city `Kobe`, starting 2 February 2026. He moves to `Sendai` at `2026-06-01 00:00+00`.
>
> 
>
```sql
WITH closed AS (
  UPDATE customer_dim
     SET valid_to = '2026-06-01 00:00+00'
   WHERE customer_id = 7
     AND valid_to ___(1)___
     AND city ___(2)___
     AND valid_from < '2026-06-01 00:00+00'
  RETURNING customer_id
)
INSERT INTO customer_dim (customer_id, city, valid_from, valid_to)
SELECT customer_id, 'Sendai', TIMESTAMPTZ '2026-06-01 00:00+00', NULL
  FROM ___(3)___;

SELECT o.order_id, d.city
FROM orders AS o
JOIN customer_dim AS d
  ON  d.customer_id = o.customer_id
  AND o.ordered_at ___(4)___ d.valid_from
  AND (o.ordered_at ___(5)___ d.valid_to OR d.valid_to IS NULL);
```
>
> Which city does an order at exactly `2026-06-01 00:00+00` receive?

> [!check]- Answer & Why
>
> 1. `IS NULL`: only the open version should be closed. `= NULL` would never be true.
> 2. `<> 'Sendai'`: a redelivered change finds the city already set and does nothing.
> 3. `closed`: insert only if the old version was actually closed.
> 4. `>=`: the start is included.
> 5. `<`: the end is excluded.
>
> The boundary order receives **Sendai**. It is outside Kobe's period because the end is excluded, and inside Sendai's because the start is included.

### Boundary Conditions & Failure Modes

#### History must be captured when it changes

A current row cannot tell you what it used to say. Recovery is possible only if **another source** kept the old value and its change time, such as a retained change log or a backup.

Do not count on the database's write-ahead log, which exists for recovery and is normally recycled. A compacted changelog may also discard older values for a key.

If you detect changes by comparing daily copies of a table, you miss any value that appeared and disappeared between copies. You also learn when you *noticed* a change, which may differ from when it happened.

#### Check what the change time means

Suppose "moved on 10 March" means midnight in Japan (UTC+9). The correct boundary is then `2026-03-09 15:00+00`. Order 102, at 23:59 UTC on 9 March, was placed at 08:59 on 10 March in Japan, so it belongs to Nagoya.

Use the time the change took effect, not the time your pipeline processed it. Near a boundary, clock skew between the systems that stamp orders and changes can also put an order in the wrong version.

#### Where the simple write breaks

| Situation | What happens | What to do |
| --- | --- | --- |
| New customer | The guarded statement inserts nothing | `INSERT` the first version separately |
| Older change arrives late | It changes 0 rows | Flag it and split the affected period |
| Two writers change one customer together | The later writer can change 0 rows and lose its change | Apply each customer's changes one at a time, in effective-time order |
| Several tracked columns | Testing only `city` misses other changes | Test every tracked column; use `IS DISTINCT FROM` for nullable ones, so `NULL` is compared as a value |

Zero changed rows can mean a harmless repeat or a change that still needs handling. Your pipeline should tell these apart.

#### When not to use an as-of join

- **You want today's details.** To mail past buyers at their current address, join to the open version.
- **The event already stores the value.** If each order recorded its shipping city when placed, use that for "where was it shipped?"
- **The old value was simply wrong.** A spelling correction may not deserve a new period. Decide whether readers need the corrected value or a record of the error.

#### Detect broken joins

This query lists orders that do not match exactly one version:

```sql
SELECT o.order_id, COUNT(d.customer_id) AS matches
FROM orders AS o
LEFT JOIN customer_dim AS d
  ON  d.customer_id = o.customer_id
  AND o.ordered_at >= d.valid_from
  AND (o.ordered_at < d.valid_to OR d.valid_to IS NULL)
GROUP BY o.order_id
HAVING COUNT(d.customer_id) <> 1;
```

A count of 0 signals a missing version, and a count above 1 signals overlapping versions. The unique index allows only one open row, but it does **not** prevent two closed periods from overlapping.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: product prices  
> `price_dim(product_id, price, valid_from, valid_to)` has one open row: product 5 costs 8 from `2026-01-01 00:00+00`. The price becomes 10 at `2026-07-01 00:00+00`.
>
| line_id | product_id | sold_at (UTC) | qty |
| --- | --- | --- | --- |
| L1 | 5 | 2026-06-30 18:00 | 2 |
| L2 | 5 | 2026-07-01 00:00 | 1 |
| L3 | 5 | 2026-08-15 12:00 | 3 |
>
> The table is named `order_lines`. Without looking back:
>
> 1. Write a replay-safe statement for the price change.
> 2. Write a query for total revenue at the price valid at sale time.
> 3. Give the correct total, the current-price total, and the total using inclusive ends.

> [!check]- Answer & Why
>
> 
>
```sql
WITH closed AS (
  UPDATE price_dim
     SET valid_to = '2026-07-01 00:00+00'
   WHERE product_id = 5
     AND valid_to IS NULL
     AND price <> 10
     AND valid_from < '2026-07-01 00:00+00'
  RETURNING product_id
)
INSERT INTO price_dim (product_id, price, valid_from, valid_to)
SELECT product_id, 10, TIMESTAMPTZ '2026-07-01 00:00+00', NULL
  FROM closed;

SELECT SUM(l.qty * p.price) AS revenue
FROM order_lines AS l
JOIN price_dim AS p
  ON  p.product_id = l.product_id
  AND l.sold_at >= p.valid_from
  AND (l.sold_at < p.valid_to OR p.valid_to IS NULL);
```
>
> - **Correct: 56**, from $2 \times 8 + 1 \times 10 + 3 \times 10$.
> - **Current price: 60**, because L1 is wrongly repriced from 8 to 10.
> - **Inclusive ends, with the open end handled: 64**, because L2 matches both prices and gains an extra $1 \times 8$.
>
> The guarded write does nothing on redelivery because the open price is already 10.

> [!question] Transfer: a late discovery about Aiko  
> Start with the Osaka and Nagoya versions from the worked example. You now learn that Aiko actually moved from Osaka to **Kyoto** at `2026-02-01 00:00+00`, before moving to Nagoya.
>
> 1. Why can't the guarded "new change" statement apply this?
> 2. Write the repair.
> 3. What is the new revenue by city?

> [!check]- Answer & Why
>
> 1. It works only on the open Nagoya row, which started on 10 March. A 1 February change is older, so the statement changes nothing. The period to repair is the closed Osaka one.
> 2. Split the Osaka period in one transaction:
>
> 
>
```sql
BEGIN;
UPDATE customer_dim
   SET valid_to = '2026-02-01 00:00+00'
 WHERE customer_id = 42
   AND valid_from = '2026-01-05 00:00+00';

INSERT INTO customer_dim
VALUES (42, 'Kyoto',
        '2026-02-01 00:00+00',
        '2026-03-10 00:00+00');  -- Osaka's former end
COMMIT;
```
>
> 3. **Kyoto 50** (orders 101 and 102) and **Nagoya 90**. Osaka has no orders in its shortened period, so it does not appear.
>
> A second run fails on the duplicate key `(42, 1 February)` and rolls back. The data stays safe, but this repair does not silently skip repeats as the guarded statement does.
>
> An earlier report would now differ from a new one. These rows record what we currently believe was true at each time, not what we believed when the old report ran.

### Retention Anchors

**Decision triggers**

- "What was it **when this happened**?" Use an as-of join on the event time.
- "What is it **now**?" Join to the open version.
- "We might ask about the old value later." Capture versions before it is overwritten.

**Invariants** (rules that should stay true)

- A version includes `valid_from` and excludes `valid_to`.
- Versions of one customer never overlap.
- For continuous history, each old end equals the next start.
- Each order in the covered history matches exactly one version.

**Error traps**

- Using the current row for historical reports.
- Using `BETWEEN` for touching periods.
- Forgetting `OR valid_to IS NULL`.
- Closing and opening versions in separate transactions.
- Trusting a correct grand total while the city totals are wrong.
- Ignoring a change that affected 0 rows without knowing why.
