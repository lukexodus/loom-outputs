## Idempotent Writes: Replace a Slice or Upsert by Key

### Advance Organizer

**Goal.** You will write a database load that can run once or five times on the same input and leave the same table contents. You will also trace what happens when it crashes and runs again.

**What you need from earlier units**

- **Batch job as a function of a data interval (ch03.it01):** a run is told which time range to process, and it reads a fixed input for that range.
- **Tables, keys, and row changes (ch00.it02):** a primary or unique key forbids two rows with the same key value, and `INSERT`, `UPDATE`, and `DELETE` change rows.
- **Atomicity and the write-ahead log (ch00.it06):** a transaction's changes all take effect or none do, even across a crash.

**When this applies.** Use it whenever a job writes results into a table and might be run again, whether because of a retry, a crash, or a correction.

In **Idempotence: Making Repeats Harmless** (ch01.it03), you saw that an operation is idempotent when repeating it changes nothing further. Here, let $S$ be the table's contents and $f$ be one run with a fixed input. We want:

$$
f(f(S)) = f(S)
$$

### Set Up the Running Example

A shop records orders. A job totals each store's sales for one day. All days here are UTC days, and the database is PostgreSQL.

```sql
-- The fixed input. The job only reads this table.
CREATE TABLE source_orders (
  order_id   text PRIMARY KEY,
  store      text NOT NULL,
  ordered_at timestamptz NOT NULL,     -- a UTC instant
  amount     numeric(10,2) NOT NULL    -- exact decimal number
);
INSERT INTO source_orders VALUES
  ('A1', 'north', '2026-03-01 09:00+00', 100),
  ('A2', 'north', '2026-03-01 14:00+00',  50),
  ('A3', 'south', '2026-03-01 20:00+00',  70);

-- An output table with NO key, to show what goes wrong.
CREATE TABLE daily_sales_nokey (
  sale_day date, store text, total numeric(10,2)
);
```

The correct answer for March 1 is **north 150** and **south 70**.

> [!question] Entry Prediction  
> The job runs the code below. The database commits, but the network drops before the job receives the acknowledgement. The job retries the whole script. What rows are in the table?
>
> 
>
```sql
BEGIN;
INSERT INTO daily_sales_nokey
SELECT DATE '2026-03-01', store, SUM(amount)
  FROM source_orders
 WHERE ordered_at >= '2026-03-01 00:00+00'
   AND ordered_at <  '2026-03-02 00:00+00'
 GROUP BY store;
COMMIT;
```

> [!check]- Answer & Why  
> There are **four rows**: north 150 twice and south 70 twice. A report that sums them shows north 300 and south 140.
>
> The first transaction was already committed. A lost acknowledgement does not undo it. The retry is a new transaction, and it also succeeds.

This is a **blind append**: a write that adds rows without regard to what an earlier run already wrote.

> **Misconception 1: "My `INSERT` is inside a transaction, so it is safe to retry."**  
> A transaction protects **one attempt** from being half-done. It does not remember that a previous attempt already succeeded.

### Conceptual Why + Worked Example

A rerun is safe when the write says what the table **should contain**, rather than what to **add** to it. There are two common ways to do that.

#### Method 1: Transactional delete-and-insert

The **slice** is the set of output rows that one run is responsible for. Here it is every row with `sale_day = 2026-03-01`. **Transactional delete-and-insert** removes the whole slice and writes it again, inside one transaction.

```sql
CREATE TABLE daily_sales (
  sale_day date,
  store    text,
  total    numeric(10,2) NOT NULL,
  PRIMARY KEY (sale_day, store)      -- one row per day per store
);
```

Save the following as `load_day.sql`:

```sql
BEGIN;                                   -- 1. Group both changes.

DELETE FROM daily_sales                  -- 2. Clear this run's slice only.
 WHERE sale_day = DATE '2026-03-01';

INSERT INTO daily_sales (sale_day, store, total)
SELECT DATE '2026-03-01', store, SUM(amount)   -- 3. Rebuild it from input.
  FROM source_orders
 WHERE ordered_at >= '2026-03-01 00:00+00'     -- start is included
   AND ordered_at <  '2026-03-02 00:00+00'     -- end is excluded
 GROUP BY store;

COMMIT;                                  -- 4. Keep both changes together.
```

| Line | Why it is there |
| --- | --- |
| `BEGIN` ... `COMMIT` | A crash cannot leave the day deleted but not rebuilt. |
| `DELETE ... WHERE` | Removes whatever an earlier run left. Other days are untouched. |
| Half-open time range | An order exactly at midnight belongs to one day, never two. |
| Fixed dates | A rerun tomorrow still processes March 1. |

Run it with `psql` (the Postgres terminal client). `ON_ERROR_STOP=1` makes it stop at the first error and report failure:

```bash
psql -v ON_ERROR_STOP=1 -d yourdb -f load_day.sql
```

#### Trace the rerun

| Run | `DELETE` reports | `INSERT` reports | Table afterward |
| --- | --- | --- | --- |
| First | `DELETE 0` | `INSERT 0 2` | north 150, south 70 |
| Second | `DELETE 2` | `INSERT 0 2` | north 150, south 70 |

The commands do different amounts of work, but the final contents match. (In `INSERT 0 2`, the last number is the row count.)

#### Trace a crash

```mermaid
flowchart TD
    S["Start a run for 2026-03-01"] --> B["BEGIN"]
    B --> D["DELETE the old rows for the day"]
    D --> I["INSERT the recomputed rows"]
    I --> C{"Did COMMIT reach the log on disk?"}
    C -->|"No: crash or error"| O["Old rows remain"]
    C -->|"Yes"| N["New rows are stored"]
    O -->|"Rerun"| S
    N -->|"Acknowledgement lost, so rerun"| S
    N -->|"Acknowledgement arrives"| E["Done"]
```

| Crash point | After database recovery | After rerun |
| --- | --- | --- |
| After `DELETE`, before `INSERT` | Previous rows (delete not committed) | Correct |
| After `INSERT`, before `COMMIT` | Previous rows | Correct |
| After `COMMIT`, before the job hears back | New rows | Same new rows |

The job never has to work out whether the earlier attempt committed. It runs the same script either way.

#### Method 2: Upsert on a business key

A **business key** is an identifier that comes from the data's source and stays the same every time you load that record. Here it is `order_id`.

An **upsert** inserts a row if its key is new and updates the existing row if the key is already there. In Postgres this is `INSERT ... ON CONFLICT`. The conflict column must have a primary key or unique constraint.

```sql
CREATE TABLE sales_orders (
  order_id   text PRIMARY KEY,
  store      text NOT NULL,
  ordered_at timestamptz NOT NULL,
  amount     numeric(10,2) NOT NULL
);

INSERT INTO sales_orders (order_id, store, ordered_at, amount)
SELECT order_id, store, ordered_at, amount
  FROM source_orders
 WHERE ordered_at >= '2026-03-01 00:00+00'
   AND ordered_at <  '2026-03-02 00:00+00'
ON CONFLICT (order_id) DO UPDATE           -- key already exists?
   SET store      = EXCLUDED.store,        -- then REPLACE its values
       ordered_at = EXCLUDED.ordered_at,
       amount     = EXCLUDED.amount;
```

`EXCLUDED` is Postgres's name for the incoming row that could not be inserted. This single statement is atomic on its own.

| Run | What happens | Table afterward |
| --- | --- | --- |
| First | 3 new keys, 3 inserts | A1 100, A2 50, A3 70 |
| Second | 3 existing keys, 3 updates to the same values | A1 100, A2 50, A3 70 |

Both runs report `INSERT 0 3`, because the count includes inserted and updated rows.

If a record can never change (a logged event, for example), `ON CONFLICT (order_id) DO NOTHING` also works: it skips keys already stored. It will ignore corrections.

> **Misconception 2: "It uses `ON CONFLICT`, so it is idempotent."**  
> Look at what the update **does**. Suppose `daily_sales` is loaded like this:
>
> 
>
```sql
ON CONFLICT (sale_day, store) DO UPDATE
   SET total = daily_sales.total + EXCLUDED.total;   -- WRONG for reruns
```
>
> A second run gives north 300 and south 140. There are still only two rows, so the table looks clean while the numbers are wrong.

**Replacing** (`= EXCLUDED.total`) is repeatable. **Accumulating** (`old + new`) is not.

#### Which method?

| Situation | Choose | Reason |
| --- | --- | --- |
| The input is the **complete** content of a slice, such as daily totals | Delete-and-insert | Rows that should disappear do disappear. |
| The input holds **only some records**, such as today's changed customers | Upsert | Deleting the slice would destroy unchanged rows. |
| Records arrive one at a time and may be redelivered | Upsert | The key recognizes a repeat. |

### Faded Example

A library job counts check-ins per branch for April 10. Another loads member records.

> [!question] Fill the blanks
>
> 
>
```sql
________;
DELETE FROM daily_visits
 WHERE ______________________;
INSERT INTO daily_visits (visit_day, branch, visits)
SELECT DATE '2026-04-10', branch, COUNT(*)
  FROM source_checkins
 WHERE checked_in_at >= '2026-04-10 00:00+00'
   AND checked_in_at ___ '____________'
 GROUP BY branch;
________;
```
>
> 
>
```sql
INSERT INTO members (member_no, status)
SELECT member_no, status FROM source_members
ON CONFLICT (__________) DO UPDATE
   SET status = ______________;
```
>
> Before opening the answer, say what a second run of each block does.

> [!check]- Answer & Why
>
> 
>
```sql
BEGIN;
DELETE FROM daily_visits
 WHERE visit_day = DATE '2026-04-10';
INSERT INTO daily_visits (visit_day, branch, visits)
SELECT DATE '2026-04-10', branch, COUNT(*)
  FROM source_checkins
 WHERE checked_in_at >= '2026-04-10 00:00+00'
   AND checked_in_at <  '2026-04-11 00:00+00'
 GROUP BY branch;
COMMIT;
```
>
> 
>
```sql
INSERT INTO members (member_no, status)
SELECT member_no, status FROM source_members
ON CONFLICT (member_no) DO UPDATE
   SET status = EXCLUDED.status;
```
>
> - The first block removes April 10 and rebuilds the same counts. The `DELETE` must cover exactly the day that the `INSERT` writes.
> - The second block finds each `member_no` and sets the same status again. It assumes `member_no` is a primary or unique key.

### Boundary Conditions & Failure Modes

#### 1. Upsert does not remove vanished rows

The source sends a corrected copy of March 1: A1 is now 90, and A3 has been removed because it never happened.

| Method | Result of rerun | Correct? |
| --- | --- | --- |
| Delete-and-insert into `daily_sales` | north 140, no south row | Yes |
| Upsert into `sales_orders` | A1 90, A2 50, **A3 70 remains** | No |

An upsert only visits keys **present in the input**. To handle removals, replace the whole slice, or have the source send an explicit deletion marker (a tombstone) that your job turns into a `DELETE`.

#### 2. Two runs of the same day can collide

This is the problem of **concurrent writers** (ch00.it07). Under Postgres's default setting, called *Read Committed*, each statement sees data committed before that statement started. Now overlap two copies of `load_day.sql`:

| Step | Run A | Run B |
| --- | --- | --- |
| 1 | Deletes the 2 old rows |  |
| 2 |  | Its `DELETE` finds those rows and waits for A |
| 3 | Inserts 2 rows and commits |  |
| 4 |  | Wakes, finds the old rows gone, deletes **0**. It cannot see A's new rows in this statement |
| 5 |  | Inserts 2 rows for the same day and stores |

At step 5, `daily_sales` rejects B with a duplicate-key error. A table with no key would silently store duplicates.

One fix is to make same-day runs take turns. A **lock** is a claim that makes others wait. An **advisory lock** is a lock on a number you choose. Add this right after `BEGIN`:

```sql
SELECT pg_advisory_xact_lock(1001, 20260301);  -- job number, day
```

Run B now waits **before** its `DELETE`, so that statement sees A's committed rows and replaces them. The lock is released at commit or rollback. It works only if every writer of this slice requests the same numbers.

#### 3. An older upsert can overwrite a newer one

If two runs hold different copies of the input, the last write to each row wins, even if it is stale. When the source provides an increasing version number, update only for a newer one:

```sql
INSERT INTO products (sku, price, source_version)
VALUES ('P1', 12.00, 7)
ON CONFLICT (sku) DO UPDATE
   SET price = EXCLUDED.price,
       source_version = EXCLUDED.source_version
 WHERE products.source_version < EXCLUDED.source_version;
```

This is a form of **compare-and-swap**: write only if the stored state passes a check.

#### 4. Other ways the guarantee breaks

| Failure | What happens | Repair |
| --- | --- | --- |
| Conflict key is an auto-generated number | Each rerun gets new numbers, so nothing conflicts | Use the business key |
| A unique key column is `NULL` | By default, two `NULL`s do not conflict | Declare key columns `NOT NULL` |
| One upsert statement contains the same key twice | Postgres raises an error | Deduplicate the input by a stated rule |
| `INSERT` writes days that `DELETE` did not clear (for example, local days versus UTC days) | Duplicates or key errors | Define both with the same day boundaries |
| A column stores `now()` or a random value | Reruns change contents | Derive values from the input or run parameters |
| `BEGIN` is omitted | Each statement commits separately, so a crash can leave the day empty | Keep both in one transaction |

A key alone turns a repeated plain `INSERT` into an error. That prevents duplicates, but the rerun fails and cannot apply corrections.

### Exit Check (Unassisted Problem & Transfer)

Write your answers before opening any key.

> [!question] Problem 1: Write both loads  
> **(a)** Table `source_sales(sale_id, item, sold_at, qty)` holds sales. Table `item_daily(sale_day, item, qty_sold)` has primary key `(sale_day, item)`. Write a rerunnable load for UTC day 2026-03-05.
>
> **(b)** Table `source_products(sku, name, price)` holds the current product list. Table `products` has the same columns with `sku` as primary key. Write an upsert. Then say what happens to a product that was removed from the source.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```sql
BEGIN;
DELETE FROM item_daily WHERE sale_day = DATE '2026-03-05';
INSERT INTO item_daily (sale_day, item, qty_sold)
SELECT DATE '2026-03-05', item, SUM(qty)
  FROM source_sales
 WHERE sold_at >= '2026-03-05 00:00+00'
   AND sold_at <  '2026-03-06 00:00+00'
 GROUP BY item;
COMMIT;
```
>
> The transaction prevents a half-replaced day, and replacing the slice prevents accumulation across runs.
>
> **(b)**
>
> 
>
```sql
INSERT INTO products (sku, name, price)
SELECT sku, name, price FROM source_products
ON CONFLICT (sku) DO UPDATE
   SET name = EXCLUDED.name,
       price = EXCLUDED.price;
```
>
> A removed product **stays** in `products`, because its key never appears in the input.

> [!question] Problem 2: Trace a crash  
> `item_daily` holds `pen 4` for March 5. Corrected input should produce `pen 7` and `pad 2`. Give the rows after recovery and after a successful rerun for each case:
>
> 1. The script uses a transaction and crashes between `DELETE` and `INSERT`.
> 2. The script has no `BEGIN`/`COMMIT` and crashes at the same point.
> 3. The script uses a transaction, commits, and loses the acknowledgement.

> [!check]- Answer & Why
>
| Case | After recovery | After rerun | Why |
| --- | --- | --- | --- |
| 1 | pen 4 | pen 7, pad 2 | The uncommitted delete has no effect. |
| 2 | no rows for March 5 | pen 7, pad 2 | The delete committed by itself. |
| 3 | pen 7, pad 2 | pen 7, pad 2 | The rerun replaces the slice with identical rows. |
>
> Case 2 ends correctly only **if someone reruns it**. Until then, the day's data is gone.

> [!question] Problem 3: Transfer to a message consumer  
> A consumer reads payment messages `(event_id, account, amount)` from a Kafka topic. For each one it runs `UPDATE balances SET balance = balance + amount` for that account, commits in Postgres, and then commits its consumer offset. It crashes between those two commits.
>
> What goes wrong for a payment of 25 on a balance of 0? Redesign the write.

> [!check]- Answer & Why  
> The offset was not committed, so the restarted consumer reads the message again. The balance goes from 25 to **50**.
>
> Store each payment once under its stable event ID. For example, for event `p-9`:
>
> 
>
```sql
CREATE TABLE payments (
  event_id text PRIMARY KEY,
  account  text NOT NULL,
  amount   numeric(10,2) NOT NULL
);

INSERT INTO payments (event_id, account, amount)
VALUES ('p-9', 'acct-1', 25)
ON CONFLICT (event_id) DO NOTHING;
```
>
> Then derive balances from the stored payments:
>
> 
>
```sql
SELECT account, SUM(amount) AS balance
  FROM payments
 GROUP BY account;
```
>
> The first delivery inserts the row. The redelivery finds `p-9` and does nothing, so the balance stays 25. This relies on the producer keeping the same `event_id` for the same payment.
>
> Delete-and-insert would be a poor fit, because one message is not the complete content of any slice.

### Retention Anchors

**Decision triggers**

- "I have the **complete** slice" → delete-and-insert in one transaction.
- "I have **some keyed records**" → upsert on the business key.
- "A record can **disappear**" → replace the slice or process a deletion marker.
- "Two runs can **overlap**" → make them take turns, or check versions before updating.

**Invariants**

- Same input, run once or many times, gives the same table contents.
- Every row the `INSERT` writes lies inside the slice the `DELETE` clears.
- An upsert's conflict key is stable across reruns.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "It is in a transaction." | That protects one attempt, not repeated attempts. |
| "It uses `ON CONFLICT`." | Adding to the old value still double-counts. |
| "No duplicate rows, so it is correct." | Values can be doubled and removed rows can linger. |
| "The job timed out, so nothing was written." | The commit may have succeeded. Make the rerun safe. |
