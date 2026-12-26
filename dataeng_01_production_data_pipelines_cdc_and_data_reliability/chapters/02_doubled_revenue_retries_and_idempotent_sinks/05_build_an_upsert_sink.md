## Build an Upsert Sink

### Advance Organizer

**The incident.** A shop's loader (the script that writes records into a table) receives a batch, meaning a group of records handled together. It holds three paid orders worth $125. The loader appends them and commits, but its "done" message is lost. The scheduler cannot tell success from failure, so it sends the batch again. The revenue dashboard now says $250, although no customer bought anything twice.

You cannot fix this by insisting that each batch arrives exactly once. A sender that hears nothing back must either resend (risking a duplicate) or give up (risking a loss). If you choose at-least-once delivery, the **sink** (the destination table) has to absorb the repeats.

**Goal.** Write a loader that can run any number of times on the same batch and leave the same table.

**Refreshers**

- **Deterministic identity:** an identity is derived from what a row or event *is*, so a resend carries the same identity.
- **Transactions:** `COMMIT` keeps all of a transaction's changes, and `ROLLBACK` keeps none.

**When this procedure applies:** each target row has a stable key, and each incoming record gives the row's full new values, such as "O-101 is paid, 4000 cents", rather than "add 4000".

> [!question] Entry Prediction  
> A colleague proposes: "Before inserting an order, `SELECT` it. Insert only if nothing comes back."
>
> The scheduler starts a retry while the first attempt is **still running**. Both copies handle order O-101 at about the same moment. How many O-101 rows can the table end up with, and why?

> [!check]- Answer & Why  
> **Two.** Both copies can run their `SELECT` before either has inserted. Both see "not there", and both insert.
>
> The check and the write are two separate steps, and another program can act in the gap. The check works when runs happen one after another, which is why it often passes testing.

### Conceptual Why + Worked Example

#### Why "check, then insert" fails

Two programs working on the same data at overlapping times are running **concurrently**.

```mermaid
sequenceDiagram
    participant A as Loader A (first attempt)
    participant DB as orders table (no key rule)
    participant B as Loader B (retry)
    A->>DB: SELECT O-101
    DB-->>A: no rows
    B->>DB: SELECT O-101
    DB-->>B: no rows
    A->>DB: INSERT O-101 and COMMIT
    B->>DB: INSERT O-101 and COMMIT
    Note over DB: Two rows for O-101
```

Wrapping both steps in a transaction does not by itself close the gap. Atomicity promises all-or-nothing. It does not promise that nobody else acts between your two statements.

#### Two new ideas

A **unique constraint** is a rule stored in the database: no two rows may hold the same value in the named column or combination of columns. The database enforces it on every write, from every program. A primary key, which you met with tables and keys, already includes this rule.

An **upsert** ("update or insert") is a single statement that says: insert this row, but if it collides with an existing key, update that row instead. SQLite and PostgreSQL write it as `INSERT ... ON CONFLICT`.

The two work as a pair. The constraint **detects** the collision, and the `ON CONFLICT` clause says **what to do** about it.

#### From one order to the rule

| Incoming record | Table already has O-101? | Plain `INSERT`, no constraint | Upsert with constraint |
| --- | --- | --- | --- |
| O-101, paid, 4000 | No | Adds a row | Adds a row |
| Same record again | Yes | Adds a second row | Sets the same values again |
| Same record a third time | Yes | Adds a third row | Sets the same values again |

In general terms, for a table $T$ and a batch $B$:

$$
\text{load}(\text{load}(T, B), B) = \text{load}(T, B)
$$

#### Worked example: the complete loader

This uses SQLite, which comes with Python (upsert needs SQLite 3.24 or newer). Money is stored as whole cents to avoid rounding errors. Save it as `load_orders.py`.

```python
import sqlite3

conn = sqlite3.connect("shop.db")

# Step 1: make the database enforce "one row per order".
# CREATE TABLE makes a new table and declares its columns.
with conn:
    conn.execute("""
        CREATE TABLE IF NOT EXISTS orders (
            order_id     TEXT    NOT NULL PRIMARY KEY,  -- unique business key
            status       TEXT    NOT NULL,
            amount_cents INTEGER NOT NULL
        )
    """)

# Step 2: one statement that inserts or updates.
UPSERT = """
    INSERT INTO orders (order_id, status, amount_cents)
    VALUES (?, ?, ?)
    ON CONFLICT (order_id) DO UPDATE SET
        status       = excluded.status,
        amount_cents = excluded.amount_cents
"""

def load(conn, batch):
    # Step 3: keep one record per key. The later one wins.
    latest = {}
    for record in batch:
        latest[record["order_id"]] = record

    # Step 4: one transaction, so all rows are saved or none are.
    with conn:
        for record in latest.values():
            conn.execute(UPSERT, (record["order_id"],
                                  record["status"],
                                  record["amount_cents"]))

batch = [
    {"order_id": "O-101", "status": "paid",    "amount_cents": 4000},
    {"order_id": "O-102", "status": "pending", "amount_cents": 2500},
    {"order_id": "O-103", "status": "paid",    "amount_cents": 6000},
    {"order_id": "O-102", "status": "paid",    "amount_cents": 2500},
]

# Step 5: prove it by running the same batch three times.
for run in (1, 2, 3):
    load(conn, batch)
    total = conn.execute(
        "SELECT SUM(amount_cents) FROM orders WHERE status = 'paid'"
    ).fetchone()[0]
    print(run, total)

conn.close()
```

It prints `12500` on all three runs. Running the whole script again still prints `12500`.

#### Why each step is there

| Step | Reason | What breaks without it |
| --- | --- | --- |
| 1. Unique key | The database can recognize a repeat, even from a concurrent program | Nothing to collide with |
| 2. One upsert statement | No gap between "check" and "write" in your code | The race above |
| 3. Collapse the batch | States which record wins | Winner is left implicit; PostgreSQL rejects one multi-row upsert that hits a row twice |
| 4. One transaction | A failure leaves no half-loaded batch | Dashboard can read part of a batch |
| 5. Run it repeatedly | Tests the actual promise | A passing first run proves nothing about retries |

In `SET`, the name `excluded` means **the row you tried to insert**, which was kept out because of the conflict. So `amount_cents = excluded.amount_cents` is an **assignment**, safe to replay. Writing `orders.amount_cents + excluded.amount_cents` would be an **increment**, and every retry would add money again.

Step 3 assumes the batch lists records in the order the source produced them. If it does not, "later in the list" does not mean "newer".

#### The other spelling: `MERGE`

PostgreSQL (version 15 and newer) also offers `MERGE`, which matches incoming rows to table rows and states what to do in each case. SQLite has no `MERGE`. In PostgreSQL's Python drivers the placeholder is `%s` instead of `?`.

```sql
MERGE INTO orders AS t
USING (VALUES (%s::text, %s::text, %s::integer))
      AS s (order_id, status, amount_cents)
ON t.order_id = s.order_id
WHEN MATCHED THEN
    UPDATE SET status = s.status, amount_cents = s.amount_cents
WHEN NOT MATCHED THEN
    INSERT (order_id, status, amount_cents)
    VALUES (s.order_id, s.status, s.amount_cents);
```

Keep the unique constraint. `MERGE` runs without one, and concurrent runs can then insert duplicates. With one, a concurrent insert of the same key can make your `MERGE` fail with a uniqueness error, so you must retry. PostgreSQL's `INSERT ... ON CONFLICT DO UPDATE` instead guarantees an insert or an update, barring unrelated errors. It is the simpler choice for this job.

### Faded Example

A job recalculates each store's **total** revenue per day and may be rerun. There must be one row per store per day. Neither column is unique alone, so the rule covers the two together (a **composite** unique constraint).

> [!question] Fill in blanks A, B and C, then answer D
>
> 
>
```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS daily_revenue (
        sale_date     TEXT    NOT NULL,
        store_id      TEXT    NOT NULL,
        revenue_cents INTEGER NOT NULL,
        ______A______
    )
""")

UPSERT = """
    INSERT INTO daily_revenue (sale_date, store_id, revenue_cents)
    VALUES (?, ?, ?)
    ON CONFLICT (______B______) DO UPDATE SET
        revenue_cents = ______C______
"""
```
>
> **D.** A teammate writes `UNIQUE (sale_date)` and, separately, `UNIQUE (store_id)`. What goes wrong?

> [!check]- Answer & Why
>
> - **A:** `UNIQUE (sale_date, store_id)`. The pair identifies a row. These are the business keys of a daily total.
> - **B:** `sale_date, store_id`. The conflict target must match a unique rule that really exists.
> - **C:** `excluded.revenue_cents`. The job sends the full total, so replacing is correct. Adding would inflate revenue on every rerun.
> - **D:** Two separate rules allow only **one row per date** across all stores, and **one row per store** across all dates. A second store's sales for the same day would be rejected, because `ON CONFLICT (sale_date, store_id)` matches neither rule.

### Boundary Conditions & Failure Modes

#### The upsert is there but the protection is not

| Mistake | What happens |
| --- | --- |
| `ON CONFLICT (order_id)` with no matching unique rule | SQLite and PostgreSQL raise an error |
| `ON CONFLICT DO NOTHING` (no column named) on a table with no unique rule | **Silently inserts duplicates** |
| Key generated freshly on each run (random ID) | Nothing ever collides, so every retry adds rows |
| Key column allows `NULL` | By default, `NULL`s do not count as equal, so duplicates get in |
| `loaded_at = <current time>` in the `SET` list | Business values match, but the table changes on every rerun |

`CREATE TABLE IF NOT EXISTS` also does **not** add a constraint to a table that already exists. For an existing table, first look for duplicates. `HAVING` filters the groups that `GROUP BY` produces.

```sql
SELECT order_id, COUNT(*) AS copies
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

Decide which copy is correct, remove the others, then add the rule:

```sql
CREATE UNIQUE INDEX orders_one_row_per_id ON orders (order_id);
```

#### What an upsert cannot do

**An older batch arrives after a newer one.** Monday's batch says O-101 is `paid`. Tuesday's says `refunded`. Someone then reruns Monday's batch as a backfill (reprocessing old data to repair history). The upsert obediently sets O-101 back to `paid`.

The **row count does not change**, so a row-count check passes while the data is wrong. Rerunning *the same batch* is safe. Replaying *an older batch over newer data* is a different problem, which the next unit addresses.

**A row is deleted at the source.** The batch no longer mentions it, and an upsert only touches rows it is given. The sink keeps a ghost row. Polling `updated_at` does not reveal a hard delete either, because no row is left to poll.

**The source renames a field.** Suppose `amount_cents` becomes `total_cents`. The code `record.get("amount_cents", 0)` would overwrite real amounts with zero, again with an unchanged row count. The worked example uses `record["amount_cents"]`, which raises an error inside the transaction and rolls the batch back. Stopping loudly is better than saving wrong values.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Problem: warehouse stock  
> Each record gives the current count of a product (`sku`, a product code) in one warehouse. Records are listed in source order.
>
> 
>
```python
batch = [("W1", "A", 10), ("W2", "A", 5), ("W1", "A", 7)]
# (warehouse_id, sku, on_hand)
```
>
> Write the table definition and a `load(conn, batch)` function. Then state the table's contents after three runs.

> [!check]- Answer & Why
>
> 
>
```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS stock (
        warehouse_id TEXT    NOT NULL,
        sku          TEXT    NOT NULL,
        on_hand      INTEGER NOT NULL,
        PRIMARY KEY (warehouse_id, sku)
    )
""")

UPSERT = """
    INSERT INTO stock (warehouse_id, sku, on_hand)
    VALUES (?, ?, ?)
    ON CONFLICT (warehouse_id, sku) DO UPDATE SET
        on_hand = excluded.on_hand
"""

def load(conn, batch):
    latest = {}
    for warehouse_id, sku, on_hand in batch:
        latest[(warehouse_id, sku)] = (warehouse_id, sku, on_hand)
    with conn:
        for row in latest.values():
            conn.execute(UPSERT, row)
```
>
> After one run or three: `(W1, A, 7)` and `(W2, A, 5)`.
>
> **Why:** the key is the warehouse and product together. The count is a current value, so you assign it. W1's later record (7) replaces 10. Adding the values would give 17 after one run and grow with each retry.

> [!question] Transfer: the chatbot that repeats itself  
> A pipeline splits help articles into numbered pieces and stores them for a chatbot to search. The table has `PRIMARY KEY (chunk_id)`, and the loader uses `ON CONFLICT (chunk_id) DO UPDATE`. The code creates `chunk_id` as a new random value on every run.
>
> After three runs, each piece appears three times.
>
> 1. Why did the upsert not help?
> 2. What should the key be?
> 3. An article later shrinks from 5 pieces to 3. After your fix, what is still wrong?

> [!check]- Answer & Why
>
> 1. A conflict happens only when the **same key** arrives again. A random ID is new each time, so every record looks new.
> 2. Use an identity that survives reruns, such as `(article_id, chunk_number)`, or a deterministic ID computed from those two. Do not include the run time. Hashing the text alone is also wrong here: edited text would get a new ID and leave the old piece behind.
> 3. Pieces 4 and 5 remain as ghost rows, so the chatbot can still quote removed text. An upsert never removes rows missing from the batch.

### Retention Anchors

**Decision triggers**

- "This job might be retried" → you need a stable key, a unique constraint and an upsert.
- "I will check whether it exists first" → replace the two steps with one constrained upsert.
- "The new value is the full current value" → assign it. Never add it.

**Invariants**

- There is at most one row per business key, **enforced by the database**.
- Running the same batch again changes nothing.

**Error traps**

- An upsert has protection only when a unique rule matches the identity you care about.
- A unique rule on a random ID guards the wrong thing.
- An unchanged row count does not show that the values are right.
- Safe to repeat does not mean safe to replay out of order.

Sources: [PostgreSQL `INSERT`](https://www.postgresql.org/docs/19/sql-insert.html), [PostgreSQL transaction isolation](https://www.postgresql.org/docs/19/transaction-iso.html), [SQLite UPSERT](https://sqlite.org/lang_upsert.html)
