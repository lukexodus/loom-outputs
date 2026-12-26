## Version Guards and Tombstones

### Advance Organizer

**The incident.** Finance reports $100 of revenue for order 7. The source says that order was first corrected to $80 and then deleted. No job failed. The sink has one row per order, so the uniqueness check passed too.

**Goal.** You will write an upsert that rejects out-of-date data, and predict the sink's final state for *any* arrival order of a create, update and delete.

**What you already have**

- **Upsert sink (ch02.it05):** `INSERT ... ON CONFLICT` keeps one row per business key, inserting it if new and overwriting it if present.
- **Deleted at the source (ch01.it05):** a row removed at the source can survive in the warehouse as a ghost row.
- **Idempotency (ch02.it03):** applying the same operation twice leaves the same result as applying it once.

Idempotency handles the **same** message arriving twice. It does not handle an **older** message arriving after a newer one.

**When to use this procedure.** Use it when one key can change more than once, and its messages can arrive twice, late or in the wrong order. Retries and parallel workers can both cause this.

> [!question] Entry Prediction  
> A pipeline applies creates and updates with a plain upsert, and applies deletes with `DELETE`. Predict the sink row for each arrival order.
>
> 1. Update (amount 80), then a delayed create (amount 100).
> 2. Create (100), then delete, then a retry of the create.

> [!check]- Answer & Why
>
> 1. The sink shows **100**, but the truth is 80. A plain upsert overwrites with whatever arrives, and arrival order says nothing about which change is newer.
> 2. The sink shows a **live row with 100**. `DELETE` removed the row and every trace that a delete happened, so the retried create looks brand new.
>
> Each sink has exactly one row for order 7, so a uniqueness check cannot see either error.

### Conceptual Why + Worked Example

#### The retry that goes back in time

```mermaid
sequenceDiagram
    participant S as Source
    participant P as Pipeline
    participant K as Sink
    S->>P: create, amount 100
    P-xK: send create, request times out
    S->>P: update, amount 80
    P->>K: update applied, sink shows 80
    P->>K: retry of create arrives last
    Note over K: Plain upsert now shows 100
```

**The last message to arrive is not necessarily the newest one.** The sink needs evidence of age that travels *inside* the message.

#### Idea 1: Per-key version

A **per-key version** is a number the source attaches to each row, which gets larger with every change to that key. Order 7 has versions 1, 2, 3. Order 8 has its own separate sequence. Compare versions only between messages for the same key.

The source sets it in the same statement as the change:

```sql
-- create
INSERT INTO orders (order_id, amount, version, is_deleted)
VALUES (7, 100, 1, FALSE);

-- update
UPDATE orders SET amount = 80, version = version + 1
WHERE order_id = 7;

-- delete, done as a soft delete so the pipeline can see it
UPDATE orders SET is_deleted = TRUE, version = version + 1
WHERE order_id = 7;
```

**Why this works:** two transactions changing the same row take turns because of the row lock. The second one increments the value left by the first, so the numbers follow the order in which the changes were applied.

The increment happens only at the source. The pipeline **copies** the resulting number by assignment and never increments it.

#### Idea 2: Conditional upsert

A **conditional upsert** is an upsert that overwrites the existing row only if a condition holds. Here the condition is that the incoming version is strictly higher.

In the SQL below, `excluded` is the database's name for the row you *tried* to insert. The table name refers to the row *already stored*.

```sql
WHERE excluded.version > orders_sink.version
```

| Incoming compared with stored | Meaning | Result |
| --- | --- | --- |
| No stored row | First sighting of this key | Insert |
| Higher | Newer change | Overwrite |
| Equal | Duplicate delivery | No change |
| Lower | Stale (out-of-date) message | No change |

Delivery is still at-least-once, so messages can still arrive twice. The sink simply makes the extra copies harmless.

#### Idea 3: Tombstone

A **tombstone** is a row kept in the sink to record that a key was deleted. It holds the key, the delete's version and a flag `is_deleted`.

It exists so that the guard has something to compare against. **Physically removing the row is unsafe under replay**, because a missing row has no version and accepts any old message.

A delete is therefore written with the **same conditional upsert** as any other change. This also works when the delete arrives before the create.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Absent
    Absent --> Live : live message
    Absent --> Tombstone : delete message
    Live --> Live : higher version, live
    Live --> Tombstone : higher version, delete
    Tombstone --> Tombstone : higher version, delete
    Tombstone --> Live : higher version, live
    note right of Tombstone : Equal or lower version changes nothing
```

#### Complete worked example

Save this as `guard.py` and run `python guard.py`. It needs only Python, whose built-in SQLite must be version 3.24 or newer.

```python
import sqlite3
from itertools import permutations  # produces every ordering of a list

SCHEMA = """
CREATE TABLE orders_sink (
    order_id   INTEGER PRIMARY KEY,  -- one row per business key
    amount     INTEGER,              -- nullable: a tombstone has no amount
    version    INTEGER NOT NULL,     -- the guard cannot work without it
    is_deleted INTEGER NOT NULL      -- 1 = tombstone, 0 = live
);
-- A view is a saved query that you read like a table.
CREATE VIEW orders_live AS
    SELECT order_id, amount FROM orders_sink WHERE is_deleted = 0;
"""

UPSERT = """
INSERT INTO orders_sink (order_id, amount, version, is_deleted)
VALUES (:order_id, :amount, :version, :is_deleted)
ON CONFLICT (order_id) DO UPDATE SET
    amount     = excluded.amount,      -- assign the whole new state
    version    = excluded.version,     -- remember how new it is
    is_deleted = excluded.is_deleted
WHERE excluded.version > orders_sink.version   -- the guard
"""

create = {"order_id": 7, "amount": 100,  "version": 1, "is_deleted": 0}
update = {"order_id": 7, "amount": 80,   "version": 2, "is_deleted": 0}
delete = {"order_id": 7, "amount": None, "version": 3, "is_deleted": 1}

def apply_messages(messages):
    conn = sqlite3.connect(":memory:")  # fresh temporary database
    conn.executescript(SCHEMA)
    for message in messages:
        conn.execute(UPSERT, message)   # deletes use the same statement
    conn.commit()
    row = conn.execute(
        "SELECT amount, version, is_deleted FROM orders_sink WHERE order_id = 7"
    ).fetchone()
    conn.close()
    return row

for order in permutations([create, update, delete]):
    arrivals = list(order) + list(order)  # then redeliver everything
    result = apply_messages(arrivals)
    # assert stops the script with an error if the condition is false
    assert result == (None, 3, 1), (order, result)

print("All 6 arrival orders, with duplicates, give the same result.")
```

Consumers read `orders_live`, never `orders_sink` directly. Otherwise they must remember to filter out tombstones every time.

#### Trace one difficult order by hand

| Arrival | Incoming | Guard | Stored afterwards |
| --- | --- | --- | --- |
| 1 | v3 delete | No row, so insert | Tombstone, v3 |
| 2 | v1 create, 100 | 1 > 3 is false | Tombstone, v3 |
| 3 | v2 update, 80 | 2 > 3 is false | Tombstone, v3 |
| 4 | v3 delete again | 3 > 3 is false | Tombstone, v3 |

**Why every order agrees.** The stored version can only go up. The highest-version message is accepted when it first arrives, and nothing delivered before or after can beat it. So for each key:

$$
\text{final sink state} = \text{state carried by the highest version delivered}
$$

#### The same guard with MERGE

Some databases use `MERGE` instead. Here `incoming` holds at most one row per key.

```sql
MERGE INTO orders_sink AS t
USING incoming AS s ON t.order_id = s.order_id
WHEN MATCHED AND s.version > t.version THEN
    UPDATE SET amount = s.amount, version = s.version,
               is_deleted = s.is_deleted
WHEN NOT MATCHED THEN
    INSERT (order_id, amount, version, is_deleted)
    VALUES (s.order_id, s.amount, s.version, s.is_deleted);
```

`MERGE` behaviour with simultaneous writers differs between databases, so check yours before running several writers.

### Faded Example

A product sink is keyed by `sku`, a product code. Fill the blanks.

```python
def to_row(message):
    deleted = message["is_deleted"]
    return {
        "sku": message["sku"],
        "price": None if deleted else message["price"],
        "version": ______,                 # Step A
        "is_deleted": 1 if deleted else 0,
    }

UPSERT = """
INSERT INTO products_sink (sku, price, version, is_deleted)
VALUES (:sku, :price, :version, :is_deleted)
ON CONFLICT (sku) DO UPDATE SET
    price   = excluded.price,
    version = excluded.version,
    ______  = ______                       -- Step B
WHERE ______                               -- Step C
"""
```

> [!question] Fill Steps A to D  
> Complete Steps A, B and C. For **Step D**, the sink starts empty and these arrive in order for product `A1`:
>
> 1. v5, delete
> 2. v4, price 20
> 3. v6, restored with price 25
> 4. v5, delete (duplicate)
>
> Write the stored row after each arrival.

> [!check]- Answer & Why  
> **A:** `message["version"]`. Copy the source's number. Do not invent one, and do not supply a fallback value. A missing version should raise an error.
>
> **B:** `is_deleted = excluded.is_deleted`. Without this, a delete would raise the version but leave the row marked live.
>
> **C:** `excluded.version > products_sink.version`.
>
> **D:**
>
| Arrival | Stored (price, version, deleted) | Why |
| --- | --- | --- |
| 1 | (NULL, 5, 1) | The delete creates a tombstone |
| 2 | (NULL, 5, 1) | 4 is stale |
| 3 | (25, 6, 0) | A higher version may restore a deleted key |
| 4 | (25, 6, 0) | 5 is stale |
>
> A tombstone does not ban a key forever. It only blocks changes that are not newer than the delete.

### Boundary Conditions & Failure Modes

The guard's promise holds only under the conditions below.

| Condition it needs | How it breaks | Remedy |
| --- | --- | --- |
| Each message carries the **full row state** | v3 carries only `amount`, v2 only `status`. If v3 arrives first, v2 is rejected and its status is lost | Send complete rows |
| One version means **one state** | Two different states share a version, so whichever arrives first wins | Increment on every change |
| **Every writer** uses the guard | A repair script or backfill uses a plain upsert and restores old data | Route all writes through one guarded statement |
| Compare and write happen **together** | Code reads the version, decides in Python, then updates. Another worker writes in between | Keep the condition inside the upsert |
| Tombstones **remain** | They are purged (permanently removed), then an old backfill resurrects the rows | Keep them as long as any older data could be replayed |
| Versions **never restart** for a key | A key is hard-deleted and reused, so new version 1 loses to the old tombstone | Do not reuse keys, or keep versions rising across reuse |

#### Why `updated_at` is a risky version

In PostgreSQL, `now()` gives the time the **transaction started**.

1. Transaction A starts at 10:00:00.
2. Transaction B starts at 10:00:05, sets the amount to 80 and commits.
3. A then sets the amount to 90 and commits.

The source now holds 90, stamped 10:00:00. The sink already has 80 stamped 10:00:05, so it **rejects the correct value**. Timestamps can also tie.

#### Silent schema drift

A producer renames `version` to `row_version`. Code written as `message.get("version", 0)` now supplies 0 for every message. Existing rows reject all updates because 0 is not higher. The job stays green while the data goes stale.

Use `message["version"]`, which raises an error, and keep the column `NOT NULL`.

#### Deletes you never receive

A tombstone can be written only if a delete message exists. Polling on `updated_at` finds no row after a hard delete, so it sends nothing. This procedure assumes soft deletes or an explicit delete message from the source.

#### Batches in PostgreSQL

One `INSERT ... ON CONFLICT DO UPDATE` statement raises an error if it would affect the same key twice. Before sending a multi-row batch, keep only the highest version of each key.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: two subscriptions  
> The sink is `subs_sink(sub_id PRIMARY KEY, plan, version, is_deleted)` and starts empty. Messages arrive in this order:
>
| Arrival | sub_id | version | content |
| --- | --- | --- | --- |
| 1 | 1 | 2 | plan pro |
| 2 | 2 | 1 | plan basic |
| 3 | 1 | 3 | delete |
| 4 | 1 | 3 | delete |
| 5 | 1 | 1 | plan basic |
| 6 | 2 | 3 | plan pro |
| 7 | 2 | 2 | delete |
>
> 1. Write the guarded upsert.
> 2. Give the final sink rows.
> 3. Give the final result for a plain upsert that uses physical `DELETE`.
> 4. Would comparing row counts with the source catch the errors in part 3?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```sql
INSERT INTO subs_sink (sub_id, plan, version, is_deleted)
VALUES (:sub_id, :plan, :version, :is_deleted)
ON CONFLICT (sub_id) DO UPDATE SET
    plan = excluded.plan,
    version = excluded.version,
    is_deleted = excluded.is_deleted
WHERE excluded.version > subs_sink.version;
```
>
> **2.** Subscription 1 is a tombstone at v3. Subscription 2 is live on `pro` at v3. Arrivals 4, 5 and 7 change nothing. Versions are compared within each key only.
>
> **3.** Subscription 1 is **live on basic**, resurrected by arrival 5. Subscription 2 is **missing**, removed by the stale delete at arrival 7.
>
> **4.** No. The source has one live subscription and the broken sink has one row. The counts match while the identity of that row is wrong. Key-set reconciliation would catch this case. A stale amount or plan under the correct key also needs a comparison of values.

> [!question] Transfer: a backfill after a schema change  
> You add a nullable `currency` column to `orders_sink`. A backfill (a rerun over historical data) rereads every source order and sends it through your upsert with `version > stored version`. The job succeeds, yet `currency` is still NULL for most rows.
>
> Why? Design a safe fix that keeps late and duplicate messages harmless.

> [!check]- Answer & Why  
> **Cause.** Unchanged orders still have the same source version. The guard treats the backfill rows as duplicates and rejects them. The source data did not change, but your pipeline's **transformation** did.
>
> **Unsafe shortcuts**
>
> - Removing the guard lets old backfill rows overwrite newer live data.
> - Using the backfill's run time as `version` makes old data look newest.
> - Changing `>` to `>=` lets an old-code duplicate and a new-code row overwrite each other, depending on arrival order.
>
> **One safe fix.** Add `transform_version INTEGER NOT NULL DEFAULT 1`, which records which version of your code produced the row. New code writes 2. Include `currency` and `transform_version` in the `INSERT` and `SET` lists, then compare the pair:
>
> 
>
```sql
WHERE (excluded.version, excluded.transform_version)
    > (orders_sink.version, orders_sink.transform_version)
```
>
> The source version is compared first. The transform version breaks ties only. Upgrade all live writers before starting the backfill, or an old writer could change a row while leaving its `currency` out of date.
>
> **Another safe route** is to rebuild into a new table and publish it atomically. The new table must keep tombstones and include changes that arrived during the rebuild.

### Retention Anchors

**Decision triggers**

- "Could an older message arrive after a newer one?" If yes, guard by per-key version.
- "Is this a delete?" Upsert a tombstone.
- "Am I reprocessing unchanged data with new code?" The source version alone will reject it.

**Invariant.** For each key, the sink holds the state of the highest version it has received. This assumes full-row messages, trustworthy versions, retained tombstones and no unguarded writers.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "It arrived last, so it is newest." | Arrival order is not change order |
| "My upsert is idempotent, so replay is safe." | An old message can still overwrite a new one |
| "The row was deleted, so remove it." | Keep a tombstone so old messages have something to lose against |
| "Counts match, so the data is right." | Counts check neither which keys are present nor their values |
