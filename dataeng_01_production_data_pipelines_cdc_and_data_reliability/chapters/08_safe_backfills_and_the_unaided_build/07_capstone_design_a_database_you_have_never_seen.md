## Capstone Design: A Database You Have Never Seen

### Advance Organizer

**Where you are.** Chapter 8 of 9, unit 70 of 72. You already own the parts. This unit is about **choosing among them when nobody tells you which to use**.

**Three refreshers.**

- **Backfill while changes keep arriving:** reread history in chunks, mark the log before and after each chunk, and let a live change beat an older chunk read.
- **Serving ML and AI consumers:** features must use only what was known at the prediction time, and updates and deletes must reach the retrieval index.
- **Expand, migrate, contract:** add the new shape, move every reader and writer, then remove the old shape.

**Problem solved.** You receive a working OLTP database that you did not design. Dashboards, ML features and a support bot will depend on your copy of it.

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Source profiling** | Measuring how each source table actually behaves before designing for it |
| **Per-table capture choice** | Picking the copying method separately for each table, from that evidence |
| **Design decision record** | A short written entry giving the evidence, the choice, the rejected option, and what would make you reconsider |

The running case is a constructed grocery delivery company on PostgreSQL with six tables.

> [!question] Entry Prediction  
> Log-based CDC is available. A teammate says: "Publish all six tables and use one upsert template. Done." Predict two concrete things that can go wrong, including at least one that harms the **source** application.

> [!check]- Answer & Why
>
> - **The source can start rejecting writes.** If a published table has no primary key or other replica identity, PostgreSQL refuses `UPDATE` and `DELETE` on it, because it cannot say in the log which row changed.
> - **Late events can corrupt daily totals.** An upsert template says nothing about when a day is finished or how to correct it.
> - **A source cleanup job can erase your history.** Copying every delete blindly treats "removed from the app" as "never happened".
>
> The template handles how rows move. It does not decide identity, time or meaning, and those differ by table.

### Concrete-to-Abstract Model

#### Four failures you inherit

**Incident A: the export that froze checkout.**

```sql
BEGIN;
SELECT * FROM orders WHERE updated_at > %(cursor)s FOR UPDATE;
-- the script now uploads 40,000 rows, which takes 90 seconds
COMMIT;
```

`FOR UPDATE` locks every returned row until `COMMIT`. Checkout's updates to those orders waited. In PostgreSQL a plain `SELECT` would not have blocked them, although a long full scan still costs the source memory, disk and processor time.

**Incident B: revenue doubled for one batch.** The loader appended 200 orders worth 16,000,000 cents. The warehouse committed, but the acknowledgement was lost. The loader retried, and the dashboard counted 32,000,000 cents.

**Incident C: two wrong days.** Drivers' phones went offline before midnight. Forty delivery scans from Monday arrived on Tuesday. The job grouped by processing time, so Monday was 40 short and Tuesday 40 high.

**Incident D: prices became zero.** The app team renamed `unit_price_cents` to `price_each_cents`. The loader ran `row.get("unit_price_cents", 0)`. Nothing raised an error.

| Incident | Broken invariant | Design obligation |
| --- | --- | --- |
| A | Copying must not stall the application | Short, lock-free reads, or read the log |
| B | Replaying input must not change the result | Stable keys and an idempotent sink |
| C | A total belongs to business time | Watermark, lateness policy, restatement |
| D | Missing data must never silently become a value | Strict decoding and a compatibility gate |

#### Step 1: source profiling

The **catalog** is the set of tables in which the database describes itself. Start there, then measure behavior.

```sql
-- How do rows change? Counters run since statistics were last reset.
SELECT relname, n_live_tup, n_tup_ins, n_tup_upd, n_tup_del
FROM pg_stat_user_tables
ORDER BY relname;

-- Which ordinary tables have no primary key?
SELECT c.relname
FROM pg_class AS c
JOIN pg_namespace AS n ON n.oid = c.relnamespace
LEFT JOIN pg_index AS i ON i.indrelid = c.oid AND i.indisprimary
WHERE c.relkind = 'r' AND n.nspname = 'public' AND i.indexrelid IS NULL;

-- Is updated_at always filled? COUNT(column) skips NULLs.
SELECT COUNT(*) - COUNT(updated_at) AS missing_stamp FROM products;

-- How late do delivery scans arrive?
SELECT EXTRACT(EPOCH FROM (recorded_at - device_time)) AS delay_seconds
FROM delivery_events
WHERE recorded_at >= %(from)s AND recorded_at < %(to)s
ORDER BY delay_seconds;
```

Here `device_time` is business time (the scan happened) and `recorded_at` is when the server stored it.

**A profile is an observation, not a promise.** Zero deletes so far does not mean no code can delete. A filled `updated_at` column does not show that every update changes it. Read the writing code and confirm with the producer (the team that owns the table).

| Table | Rows | Key | What the profile and producer show | Consumers |
| --- | --- | --- | --- | --- |
| `orders` | 3.2 M | `order_id` | Status changes often; one code path forgets `updated_at` | Revenue, delivery-time features |
| `order_items` | 9.8 M | `(order_id, line_no)` | Updates and hard deletes; no `updated_at` | Revenue, basket features |
| `products` | 4,000 | `product_id` | About 50 changes a day; deactivated, never deleted | Dashboards, support bot |
| `customers` | 900,000 | `customer_id` | Faded practice below | Dashboards, features, support bot |
| `delivery_events` | 400,000 per 30 days | `event_id` | Insert-only; arrives late and out of order | On-time delivery reporting |
| `promo_redemptions` | 150,000 | **none** | Rows updated when a discount is reversed | Finance |

**Lateness numbers.** The 99th percentile (p99) is the delay that 99% of events do not exceed. In a sorted list of $n$ delays, take position $\lceil p \times n \rceil$, where $\lceil\ \rceil$ means round up.

For $n = 400{,}000$:

- p99 is at position 396,000, here **11 minutes**.
- p99.9 is at position 399,600, here **3 hours 10 minutes**.
- The maximum seen is **26 hours**.

This sample holds only events that have arrived. A scan still sitting on a phone is invisible to it.

#### Step 2: per-table capture choice

Ask these questions for one table at a time.

```mermaid
flowchart TD
    A["Profile one table"] --> B{"Need every intermediate change?"}
    B -- Yes --> C["Log-based CDC"]
    B -- No --> D{"Cheap to reread all of it, often enough?"}
    D -- Yes --> E["Full refresh with atomic publish"]
    D -- No --> F{"Hard deletes possible?"}
    F -- Yes --> C
    F -- No --> G{"updated_at indexed and set by every writer?"}
    G -- No --> C
    G -- Yes --> H{"Polling with overlap meets freshness?"}
    H -- Yes --> I["Polling cursor"]
    H -- No --> C
```

**Before choosing CDC, check row identity.** For `promo_redemptions`, ask the producer to add a primary key first. Alternatives are `REPLICA IDENTITY USING INDEX` on a suitable unique index (all columns `NOT NULL`, not partial, not deferrable) or `REPLICA IDENTITY FULL`, which logs the whole old row. `FULL` costs more log space and still cannot tell two identical rows apart.

#### Step 3: the whole design

The **ingester** is your program that reads the replication slot. The **transformer** turns raw changes into current tables. The bronze, silver and gold layering is often called a **medallion architecture**.

```mermaid
flowchart LR
    DB["Source tables"] --> W["Write-ahead log"]
    W --> S["Replication slot"]
    S --> I["Ingester"]
    I -->|"1. commit"| B["Bronze: raw changes"]
    I -.->|"2. then confirm"| S
    B --> X["Transformer"]
    X -->|"data and cursor in one transaction"| V["Silver: current state"]
    DB -->|"products: full refresh"| V
    V --> C{"Contract checks"}
    C -->|"pass"| G["Gold: consumer tables"]
    C -->|"fail"| Q["Quarantine or halt"]
```

Recovery depends on two inequalities. Here "durable in bronze" means the highest position with no missing transaction before it.

$$
\text{slot confirmed position} \le \text{position durable in bronze}
$$

$$
\text{silver cursor} \le \text{position durable in bronze}
$$

Lagging behind causes a replay, which idempotence absorbs. Confirming ahead loses data, because the source may discard log you never stored. A slot can also move back after a source server crash, so replay is normal.

If the slot is lost, or invalidated by a log retention limit, **you cannot resume**. Take a new snapshot and mark as deleted every silver key that is absent from it. Use a heartbeat event so that a quiet source is not mistaken for a stopped pipeline.

**Mixing methods has a cost.** `products` refreshes daily while `order_items` streams. A new product can be ordered before your copy knows it. The referential check should hold such rows as *pending* for one refresh cycle, then fail them.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: `products` gets a full refresh

```yaml
table: products
evidence: {rows: 4000, changes_per_day: 50, hard_deletes: false, freshness_needed: "24h"}
capture: full_refresh
key: product_id
ordering: whole snapshots, published one at a time
late_data: not applicable (current state only)
contract: [product_id unique, price_cents > 0, name not null]
backfill: rerun the refresh; past values are recoverable only from saved snapshots
rejected: CDC, because it adds snapshot handoff and apply logic with no consumer benefit
revisit_if: consumers need price history at each change, or freshness under 1h
owner: catalog team
```

Load into a staging table and check it. Reject an empty or sharply smaller extract. Then publish atomically:

```sql
BEGIN;
DELETE FROM silver_products;
INSERT INTO silver_products SELECT * FROM staging_products;
COMMIT;
```

Compare the old and new versions to re-embed changed descriptions and to remove deactivated products from the retrieval index. (An embedding is the list of numbers that the index searches.)

#### Worked example 2: `order_items` gets CDC

```yaml
table: order_items
evidence: {rows: 9800000, hard_deletes: true, updated_at: absent}
capture: log_cdc
key: [order_id, line_no]
ordering: [commit_lsn, change_no]
late_data: apply in commit order; restate affected revenue days
contract: [qty > 0, unit_price_cents >= 100, order total equals item sum]
backfill: replay pinned bronze range into a shadow table
rejected: polling (no timestamp, misses deletes); full refresh (too large)
revisit_if: key or price meaning changes
owner: checkout team
```

The rules assume, and the producer must confirm, that nothing costs less than 100 cents and that orders carry no fees or order-level discounts.

**Step 1, ordering.** `commit_lsn` orders source transactions. `change_no`, the place of a change inside its transaction, orders changes that share a commit.

**Step 2, persist and then acknowledge.**

```python
def ingest(conn, stream, changes, commit_lsn, end_lsn):
    # conn is in autocommit mode, so this block really commits on exit
    with conn.transaction():
        for change_no, change in enumerate(changes, start=1):
            append_raw(conn, commit_lsn, change_no, change)
    stream.confirm(end_lsn)   # stands for your library's acknowledgement call
```

`append_raw` ends with `ON CONFLICT (commit_lsn, change_no) DO NOTHING`. A redelivered transaction therefore adds nothing.

**Step 3, apply only newer positions.**

```sql
INSERT INTO silver_order_items
  (order_id, line_no, product_id, qty, unit_price_cents,
   is_deleted, commit_lsn, change_no)
VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
ON CONFLICT (order_id, line_no) DO UPDATE SET
  product_id = EXCLUDED.product_id,
  qty = EXCLUDED.qty,
  unit_price_cents = EXCLUDED.unit_price_cents,
  is_deleted = EXCLUDED.is_deleted,
  commit_lsn = EXCLUDED.commit_lsn,
  change_no = EXCLUDED.change_no
WHERE (EXCLUDED.commit_lsn, EXCLUDED.change_no)
    > (silver_order_items.commit_lsn, silver_order_items.change_no);
```

A delete stores a **tombstone**: `is_deleted = true` with its position. Keep non-key silver columns nullable, since a delete record may carry only the key. An older replayed insert then loses the position comparison and cannot bring the row back. A change to the key itself is applied as a delete of the old key plus an insert of the new one.

**Step 4, commit data and cursor together, one whole source transaction at a time.**

```python
def transform_one(conn):
    with conn.transaction():
        changes = next_source_transaction(conn)   # next commit_lsn after the cursor
        if not changes:
            return False
        for change in changes:
            mark_dirty_days(conn, change)   # old AND new days, so run before apply
            apply_guarded(conn, change)
        save_cursor(conn, changes[0]["commit_lsn"])
    return True
```

The function names inside are your own helpers. Recompute each dirty revenue day by deleting its gold row and inserting it again in one transaction. Sum `qty * unit_price_cents` from items. Summing `orders.total_cents` after joining items would fan out.

**Step 5, initial load.** Create the slot first, then snapshot at the slot's consistent point $P$. Stamp snapshot rows `(P, 0)`, so every later live change wins.

**Step 6, check the crash points.**

| Crash | State left behind | Restart behavior |
| --- | --- | --- |
| Before bronze commit | Nothing stored or confirmed | Source redelivers |
| After bronze commit, before confirm | Stored, unconfirmed | Redelivered; unique key absorbs it |
| During silver transaction | Rows and cursor both rolled back | Same transaction runs again |
| After silver commit | Rows and cursor both advanced | Continues with the next |

Delivery here is **at-least-once**. The result is **effectively-once** only because both sinks are idempotent. Test it by crashing at each point, resuming, and comparing silver with the source at one position.

#### Worked example 3: checks that have blind spots

Run this on silver before publishing revenue:

```sql
-- Returns orders whose total disagrees with their items.
SELECT o.order_id, o.total_cents
FROM silver_orders AS o
LEFT JOIN silver_order_items AS i
  ON i.order_id = o.order_id AND i.is_deleted = false
WHERE o.is_deleted = false
GROUP BY o.order_id, o.total_cents
-- HAVING filters groups. IS DISTINCT FROM also treats NULL as comparable.
HAVING o.total_cents IS DISTINCT FROM COALESCE(SUM(i.qty * i.unit_price_cents), 0);
```

(`COALESCE(x, 0)` uses 0 when an order has no items.)

Compare checks against three faults. "Source comparisons" are taken at the same source position.

| Fault | Row count vs source | Key-set vs source | Price sum vs source | Total equals items | Price rule and recent median |
| --- | --- | --- | --- | --- | --- |
| Item batch appended twice | Catches | **Misses** | Catches | Catches | **Misses** |
| Renamed price loaded as 0 | **Misses** | **Misses** | Catches | Catches | Catches |
| App writes pesos into all cents fields | **Misses** | **Misses** | **Misses** | **Misses** | Catches |

In the third case the source itself is wrong, so a faithful copy matches it perfectly. Only knowledge of meaning helps: a price range, or comparison with recent days. On failure, stop revenue publication (the circuit breaker), keep the previous gold result marked as stale, and notify the producer.

#### Worked example 4: `delivery_events` and late data

Use CDC, since the slot already exists. Polling an insert-only table could also work, with an overlap for late commits.

1. **Identity.** The phone creates `event_id` once and reuses it on every retry. Insert with `ON CONFLICT (event_id) DO NOTHING`.
2. **Current status.** Choose the latest event per order by `device_time`, breaking ties by `event_id`. Arrival order is irrelevant.
3. **First publication.** Use daily half-open windows in the business's declared time zone. Publish a day as provisional when the watermark, with a **15-minute** delay bound, passes its end. The p99 is 11 minutes, so under 1% of events should be later than the bound.
4. **Restatement.** For events up to **48 hours** late, mark the day dirty and recompute it. This covers the 26-hour maximum seen.
5. **Beyond 48 hours.** Send to a late-event side output for a deliberate backfill. Never drop silently.

```sql
BEGIN;
DELETE FROM gold_daily_delivered WHERE day = %(day)s;
INSERT INTO gold_daily_delivered (day, delivered_orders)
SELECT %(day)s, COUNT(DISTINCT order_id)
FROM silver_delivery_events
WHERE event_type = 'delivered'
  AND device_time >= %(day_start)s AND device_time < %(day_end)s;
COMMIT;
```

A phone with a fast clock can push the watermark ahead. Quarantine events whose `device_time` is implausibly later than `recorded_at`.

#### Worked example 5: schema change, then deterministic backfill

The app team's proposed rename must pass a gate **before deployment**. Schema changes are not row events, so the log will not warn you in time.

```python
def can_read(reader, writer):
    """Simplified check: names, aliases, defaults, exact types."""
    for name, spec in reader.items():
        names = [name] + spec.get("aliases", [])
        found = [n for n in names if n in writer]
        if not found:
            if "default" not in spec:
                return False
        elif writer[found[0]]["type"] != spec["type"]:
            return False
    return True

old = {"unit_price_cents": {"type": "long"}}
new = {"price_each_cents": {"type": "long", "aliases": ["unit_price_cents"]}}
print(can_read(new, old))  # True: backward compatible
print(can_read(old, new))  # False: not forward compatible
```

A **schema registry** (the store of schema versions that runs this gate) requiring full transitive compatibility rejects the rename, comparing against every earlier version. So use expand, migrate, contract. Three record versions result: `1` old name only, `2` both names, `3` new name only. Dropping the old name still breaks old readers, so it waits until they are retired and the deprecation window ends.

Old bronze records stay unchanged. **Upcast** them as you read:

```python
def upcast(record):
    data = dict(record["payload"])          # copy; bronze is immutable
    if record["op"] == "delete":
        return data                         # key columns are enough
    version = record["schema_version"]
    if version in (1, 2):
        old_price = data.pop("unit_price_cents")   # absent field fails loudly
        if data.get("price_each_cents") is None:
            data["price_each_cents"] = old_price
        data.setdefault("discount_cents", None)    # unknown, not zero
    elif version != 3:
        raise ValueError(f"unknown schema version {version}")
    return data
```

**The backfill plan** for a revenue bug:

| Step | Action | Why |
| --- | --- | --- |
| Pin | Record the bronze end position, code commit and reference-data version | Same inputs give same output |
| Decode | Upcast by schema version | History has several shapes |
| Deduplicate | Keep the latest record per key | Delivery was at-least-once |
| Build | Write day chunks to a shadow table and checkpoint each | A retry overwrites one chunk |
| Compare | Produce an old-versus-new difference report | Expected changes only |
| Catch up | Apply changes after the pinned position | Do not publish stale days |
| Cut over | Pause the gold writer, finish catch-up, swap tables atomically | Readers see old or new |
| Retain | Keep the old table | Fast rollback |

```sql
-- "upcast_items" holds bronze order_items records after upcasting.
WITH ranked AS (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY order_id, line_no
    ORDER BY commit_lsn DESC, change_no DESC) AS rn
  FROM upcast_items
  WHERE commit_lsn <= %(pinned_end)s
)
SELECT * FROM ranked
WHERE rn = 1 AND op <> 'delete';
```

Filter deletes **after** ranking. Filtering them first would make the row's previous version look latest. Run the build twice and compare results. If bronze no longer holds the needed history, the current source table cannot reconstruct old states.

#### Faded practice: `customers`

New evidence: `n_tup_del` is 0, but statistics were reset three days ago. `updated_at` is indexed. A support tool has an "erase account" button that hard-deletes the row. Daily freshness is enough.

> [!question] Faded step 1: write the decision record  
> Without looking above, write `capture`, `key`, `ordering`, delete handling, one contract check, and `rejected` with a reason.

> [!check]- Answer & Why
>
> 
>
```yaml
table: customers
capture: log_cdc
key: customer_id
ordering: [commit_lsn, change_no]
delete_handling: tombstone, then remove from features and retrieval index
contract: [customer_id unique, region in the approved list]
rejected: polling, because an erased row never appears in its results
```
>
> - **Three quiet days are not evidence against deletes.** The erase button proves they can happen.
> - **Full refresh is defensible** if rereading 900,000 rows daily is measured to be cheap for the source. It reflects deletes by absence. Record that measurement if you choose it.
> - **Minimize personal data.** A publication column list (PostgreSQL 15 and later) can keep unneeded fields out of bronze. It must include the replica identity columns. Personal fields that do enter bronze need a written erasure exception to immutability.

> [!question] Faded step 2: write the delete from memory  
> Write SQL that applies one customer delete to `silver_customers(customer_id, region, is_deleted, commit_lsn, change_no)`. It must be safe to run twice and safe if it arrives before an older insert is replayed.

> [!check]- Answer & Why
>
> 
>
```sql
INSERT INTO silver_customers
  (customer_id, region, is_deleted, commit_lsn, change_no)
VALUES (%s, NULL, true, %s, %s)
ON CONFLICT (customer_id) DO UPDATE SET
  region = NULL,
  is_deleted = true,
  commit_lsn = EXCLUDED.commit_lsn,
  change_no = EXCLUDED.change_no
WHERE (EXCLUDED.commit_lsn, EXCLUDED.change_no)
    > (silver_customers.commit_lsn, silver_customers.change_no);
```
>
> - A plain `DELETE` removes the stored position, so an older replayed insert could recreate the customer.
> - The `INSERT` branch records the tombstone even if the row was never seen.
> - The second run is not newer, so it changes nothing.

#### Misconception repair

| Tempting claim | Counterexample | Replacement rule |
| --- | --- | --- |
| "One pattern fits every table." | `products` needs a snapshot; delivery events need a lateness policy | Decide from each table's evidence |
| "CDC exists, so polling is never acceptable." | A vendor grants only `SELECT` on a large archive with enforced no-delete rules | Polling is valid when its blind spots cannot hurt |
| "Polling `updated_at` catches deletes." | A deleted row has no timestamp left to select | Use CDC, reconciliation or full refresh; soft delete works if enforced |
| "Exactly-once delivery means the sink can be simple." | Commit succeeds and the acknowledgement is lost | Assume replay; make the sink idempotent |
| "Matching row counts mean correct data." | All prices are 100 times too small | Check meaning as well as quantity |

For the acceptable polling case, use short, plain reads with keyset pages:

```sql
SELECT id, total_cents, updated_at FROM archive_invoices
WHERE (updated_at, id) > (%(page_time)s, %(page_id)s)
ORDER BY updated_at, id
LIMIT 1000;
```

Start each run at the saved cursor **minus an overlap window**, then upsert by `id` and version. The overlap must exceed the longest delay between stamping and commit. If nothing bounds that delay, add periodic key-and-value reconciliation.

### Exit Check (Production & Transfer)

> [!question] Exit 1: causal explanation  
> A teammate says: "Our slot gives exactly-once delivery, and row counts match, so revenue is correct." Explain the failure in each half by cause and effect.

> [!check]- Answer & Why  
> **Delivery.** Your program commits to the sink and confirms to the source in two separate steps. A crash between them leaves data stored but unconfirmed, so it arrives again. A slot may also replay after a source crash. Only an idempotent sink makes the repeated arrival harmless.
>
> **Correctness.** A row count measures how many rows exist. It does not read their values, so wrong units, zeroed prices and stale updates all preserve it. Even source-to-sink sums pass when the source wrote the wrong value. Domain rules, cross-table rules and recent baselines test other properties, and each still has blind spots.

> [!question] Exit 2: a new database  
> A parking garage has:
>
> - `spaces`: 800 rows, rarely changed.
> - `tickets`: millions of rows; created at entry, updated at payment, hard-deleted when voided. Fraud analysts need every void.
> - `gate_scans`: insert-only with a device-made `scan_id`; gates buffer for hours when offline. A nightly job deletes scans older than 30 days. You must keep two years.
>
> Choose capture, key and ordering for each. State the delete and late-data rules. Then plan a backfill after `tickets.fee` changed from cents to whole pesos under the same column name.

> [!check]- Answer & Why
>
| Table | Capture | Key and ordering | Delete and late rule |
| --- | --- | --- | --- |
| `spaces` | Full refresh | `space_id`; whole snapshots | Absence removes from current state |
| `tickets` | CDC | `ticket_id`; `(commit_lsn, change_no)` | Keep the void in history; tombstone current state |
| `gate_scans` | CDC | `scan_id`; business order by scan time, then `scan_id` | **Do not remove history** for retention deletes; restate late days |
>
> - **`tickets` needs CDC** because a refresh or poll misses a ticket created and voided between reads. Confirm that the key is never reused.
> - **The retention delete is not a correction.** Agree in the contract that cleanup deletes leave warehouse history. Get a way to distinguish them from true corrections, rather than guessing from age.
> - **Late data:** measure arrival delays first, then set the delay bound, allowed lateness and side output. "Hours" is too vague to be a threshold.
> - **Fee change:** this is semantic drift. A name and type check passes it. Halt fee publication, and find the exact source position of the change with the producer. Version records on each side of that boundary, convert explicitly to cents, and reject records whose unit cannot be established. Do not guess from the size of the number.
> - **Backfill:** pin range, code and unit mapping; deduplicate; build a shadow table; compare; catch up; cut over; keep the old table. Ask the producer to publish the new unit as a new field such as `fee_pesos`, so the change is visible to the gate.

### Retention Anchors

**Core primitives**

- Profile first, then choose per table.
- Every table needs an identity, an order, a delete rule, a time rule, a contract, a backfill path and an owner.
- Write the choice, the rejected option and the trigger to revisit it.

**Causal edges**

- No replica identity → published updates and deletes fail at the source.
- Confirm before durable storage → possible permanent loss.
- At-least-once delivery + idempotent sink → effectively-once result.
- Lost slot → new snapshot and ghost-row removal.
- Mixed capture methods → tables at different source positions → referential checks need a pending rule.
- Unpinned backfill inputs → results that cannot be reproduced.

**Boundary conditions**

- Polling is acceptable only when missed deletes, missed intermediate states and late commits are ruled out or repaired.
- A watermark says when to publish. It does not promise that no later event exists.
- Compatibility checks test shape, not meaning.
- A backfill can recover only the history you retained.
