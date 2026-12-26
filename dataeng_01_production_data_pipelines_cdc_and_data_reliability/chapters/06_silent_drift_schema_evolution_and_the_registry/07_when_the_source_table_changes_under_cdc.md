## When the Source Table Changes Under CDC

### Advance Organizer

**Where you are:** Chapter 6, unit 54. In *The Rename Nobody Heard*, a column changed name and the pipeline did not notice. This unit explains what the change stream can and cannot tell you about such changes.

**What you bring:**

- **Logical decoding** (ch03.it03) turns database log records into row change events.
- **Your tiny schema registry** (ch06.it06) stores versions of a record shape and refuses incompatible ones.

**Problem solved:** developers change table structure while your pipeline is running. You need to predict what arrives downstream and stop unsafe changes early.

**Two terms first.** **DDL** (data definition language) means commands that change a table's *structure*, such as `ALTER TABLE`. A **migration** is a script of such changes that a developer runs against a database.

This unit assumes PostgreSQL 11 or later with `pgoutput`, its standard logical decoding format.

> [!question] Entry Prediction  
> `orders` has 10,000 rows and is captured by CDC. A developer runs this, then nobody writes to the table for an hour:
>
> 
>
```sql
ALTER TABLE orders ADD COLUMN currency text DEFAULT 'USD';
```
>
> How many messages about `orders` does the stream deliver during that hour?  
> (A) 10,000 update events (B) one "column added" event (C) nothing

> [!check]- Answer & Why  
> **(C) Nothing.** No row was written, so there is no row change to decode. PostgreSQL also does not send the `ALTER TABLE` command itself. Yet a `SELECT` on the source now shows `USD` in all 10,000 rows.

### Concrete-to-Abstract Model

#### The incident

The `orders` table and its analytics copy match:

| order_id | amount |
| --- | --- |
| 101 | 500.00 |
| 102 | 250.75 |
| 103 | 1200.00 |

On Friday a developer adds `currency` with the default `'USD'`. Checkout then inserts order 104 for 300.00. The pipeline adds the new column to the copy automatically, and nothing reports an error.

On Monday, the same revenue-by-currency query gives two answers:

| Database | `USD` total | Blank (`NULL`) total | Row count |
| --- | --- | --- | --- |
| Source | 2250.75 | none | 4 |
| Copy | 300.00 | 1950.75 | 4 |

The row counts match, but 1950.75 is missing from the `USD` total.

#### Why it happened

PostgreSQL keeps two different things:

- **Rows**, whose changes go into the write-ahead log and become CDC events.
- **Table definitions**, held in the **catalog** (the database's own records describing its tables).

For a fixed default like `'USD'`, PostgreSQL stores the value once in the table's metadata and uses it for all existing rows, without rewriting the table. Old rows *read* as `USD`, but none of them was updated. [postgresql](https://www.postgresql.org/message-id/017A6342-5001-4F43-9C3B-FD4C2CC866BE%40thebuild.com)

PostgreSQL's documentation states that schema and DDL commands are not replicated. Debezium, a widely used CDC tool, likewise documents that its PostgreSQL connector cannot report DDL change events to consumers. [postgresql](https://www.postgresql.org/docs/18/logical-replication-restrictions.html)[docs.redhat.com](https://docs.redhat.com/de/documentation/red_hat_integration/2020-q2/html/debezium_user_guide/debezium-connector-for-postgresql)

#### What does arrive

PostgreSQL calls a table a *relation*. Before sending row changes, `pgoutput` sends a **Relation message**: a description listing the table name, column names, column types and key columns. It sends one before the first change for a table, and sends a new one if the definition has changed since the last one. It travels with a later row change, not with the `ALTER TABLE`. [postgresql](https://www.postgresql.org/docs/18/protocol-logical-replication.html)

```mermaid
sequenceDiagram
    participant A as Developer and app
    participant DB as Source database
    participant S as CDC stream
    participant P as Analytics copy
    A->>DB: ALTER TABLE adds currency
    Note over DB,S: Definition changes, no rows written, nothing sent
    A->>DB: INSERT order 104
    DB->>S: New table description
    DB->>S: Insert event for order 104
    S->>P: Apply order 104
    Note over P: Orders 101 to 103 still have no currency
```

> **Invariant: a structure change is not a row change.** The stream reports rows that were written. It does not go back to older rows because their table's definition changed.

#### Predicting each kind of `ALTER TABLE`

In every case below, the `ALTER TABLE` itself sends nothing.

| Change | What you see at a later write | Risk |
| --- | --- | --- |
| Add column, no default | Description has one more column | Low: old rows are `NULL` on both sides |
| Add column with default | Description has one more column | Old rows differ between source and copy |
| Drop column | Column is absent | Copy keeps stale values |
| Rename column | Old name gone, new name present | Looks like a drop plus an add |
| Change column type | Type differs | Source may convert old values with no events |
| Allow `NULL` (`DROP NOT NULL`) | Description looks **the same** | First clue is an actual `NULL` |
| Rename table | New table name | Routing by name breaks |
| Drop the primary key used as replica identity | Inserts still arrive | Source rejects updates and deletes on a table that publishes them |

The last row is severe: a schema change can block the application's own writes, not only the pipeline.

Some changes **rewrite** the table, meaning PostgreSQL builds a new physical copy of it. A type change often does this, as does a default that must be calculated separately per row, such as `gen_random_uuid()`. Even then, `pgoutput` does not send the rewritten rows as updates.

### Worked → Faded Practice + Misconception Repair

#### Tool 1: table-metadata change detection

**Table-metadata change detection** means comparing the description that arrives with the one your pipeline last accepted.

```python
def detect(known, incoming):
    """Each argument is a dictionary: {column_name: type_name}."""
    shared = set(known) & set(incoming)
    return {
        "added":   sorted(set(incoming) - set(known)),
        "removed": sorted(set(known) - set(incoming)),
        "retyped": sorted(c for c in shared if known[c] != incoming[c]),
    }

def handle(change, incoming_columns, sink):
    table = change["table"]
    if change["position"] <= sink.position(table):
        return "skipped"                     # replayed, already applied
    diff = detect(sink.known_columns(table), incoming_columns)
    if any(diff.values()):
        raise ValueError(f"{table} changed at {change['position']}: {diff}")
    sink.apply(change)                       # row and position commit together
    return "applied"
```

Two design choices matter:

- **The position check comes first.** After a crash, the stream may replay older events with the older description. Comparing those would raise a false "column removed" alarm.
- **It stops loudly.** The default here is to stop on *any* difference. While stopped, the replication slot holds back log files, so someone must act before disk space runs short. If you apply whole source transactions, roll back the unfinished one.

#### Worked example: handle Friday's change correctly

The pipeline has applied everything up to position 400.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | `ALTER TABLE` commits at position 500 | No event, so the detector cannot react yet |
| 2 | Order 104 arrives at position 510 | Its description includes `currency` |
| 3 | `handle` raises `added: ['currency']` | Position 510 is new and the columns differ |
| 4 | You add `currency` to the copy and to the saved column list, in one transaction | The two must not disagree after a crash |
| 5 | Restart; order 104 is applied | Nothing was acknowledged past the last applied change |
| 6 | Orders 101 to 103 are still blank | Detection does not repair old rows |

For step 6, make the old rows travel through the stream by writing them again. This is a **backfill** (filling in older data after the fact).

```sql
BEGIN;
UPDATE orders SET currency = currency
WHERE order_id BETWEEN 101 AND 103;
COMMIT;
```

The value looks unchanged, but PostgreSQL still records a real update, so each row produces an event. On a large table, use small indexed batches with one short transaction each.

**Why go through the source?** These updates are ordered in the log with live changes. Position-guarded apply therefore handles duplicates, and an old value cannot overwrite a newer one. Reading the source with `SELECT` and writing straight into the copy gives no such ordering.

**Check before running it:** these updates may fire triggers, change `updated_at`, or cause other consumers to act, for example by sending an email.

After the three updates arrive, the copy shows `USD` 2250.75 across 4 rows. It has converged.

#### Faded example: your turn

Starting from the repaired state, someone runs:

```sql
ALTER TABLE orders ALTER COLUMN amount TYPE integer;
```

PostgreSQL rounds 250.75 to 251. Later, order 105 is inserted.

> [!question] Fill the blanks
>
> 1. Events sent by the `ALTER TABLE` itself: ____
> 2. What `detect` reports when order 105 arrives: ____
> 3. Total for orders 101 to 104: source ____, copy ____
> 4. Can rewriting the rows restore the lost 0.75 at the source? ____

> [!check]- Answer & Why
>
> 1. **None.** The table is rewritten, but the rewrite is not sent as row changes.
> 2. **`retyped: ['amount']`.** The column names match and the type differs.
> 3. **Source 2251, copy 2250.75.** The source converted its stored value; the copy was never told.
> 4. **No.** Touching the row would send 251 and make both sides match, but the original cents are gone from the source. Detection is too late to prevent this.

#### Tool 2: the pre-deploy migration gate

A **pre-deploy migration gate** is an automated check that must pass *before* a migration runs on the production database. Your registry may reject a new event shape, but if that happens after the `ALTER TABLE`, the source has already changed.

```mermaid
flowchart TD
    M["Planned migration"] --> G{"Gate: allowed and compatible?"}
    G -- "No" --> B["Block and explain"]
    G -- "Yes" --> R["Run on source"]
    H["Hand-typed ALTER bypasses gate"] --> R
    R --> W["Next row write"]
    W --> D{"Detector: columns match?"}
    D -- "Yes" --> OK["Apply"]
    D -- "No" --> S["Stop, review, resume"]
```

The gate uses an **allow-list**: anything not named as acceptable is blocked.

```python
def gate(step, proposed_schema, registry):
    """step: one planned change. proposed_schema: event shape after it."""
    if step["op"] not in ("add_column", "set_default"):
        return "BLOCK: not on the allow-list"
    if step["op"] == "add_column" and step.get("default") is not None:
        return "BLOCK: old rows change with no row events"
    if not registry.would_accept("orders", proposed_schema):
        return "BLOCK: incompatible with registered versions"
    return "ALLOW"
```

`would_accept` is a **dry run**: your registry's compatibility check without saving a version. Use the compatibility direction your consumers need.

Both halves are necessary. An optional field with a default can pass the registry while old rows still go wrong. `set_default` on an existing column is allowed because it affects only values for later writes.

For Friday's incident, a safe route is three separate steps: add the column **without** a default, then set the default for new rows, then fill old rows with batched updates. The first two pass the gate if the schema is compatible. The updates produce events.

Keep the detector even with a gate, since a person can type `ALTER TABLE` directly into production.

#### Misconception repair

**"CDC carries schema changes downstream safely on its own."** It carries an updated *description* alongside later rows. That description does not say whether a missing name was dropped or renamed, fill old rows, or show a change in whether `NULL` is allowed. A copy that adds columns automatically can stay error-free and still be wrong, as in the incident.

**"Adding a column with a default emits an update for every existing row."** A query showing the default in every row does not mean every row was written. For a fixed default, the value comes from table metadata. For a per-row calculated default, the table is rewritten, but `pgoutput` still sends no row updates.

**Limits of these rules:**

- If your publication lists specific columns, a new column is not sent until you add it to that list.
- Other databases behave differently. MySQL's binary log, for example, does record DDL statements.

### Exit Check (Production & Transfer)

> [!question] 1. Review a migration for an ML feature pipeline  
> The `customers` table feeds model features. A developer proposes:
>
> 1. Add `risk_tier text DEFAULT 'low'`
> 2. Allow `NULL` in `phone`
> 3. Rename `signup_date` to `joined_at`
>
> For each, say what the detector can notice and what the gate decides. Then explain why matching row counts would not clear change 1.

> [!check]- Answer & Why
>
> 1. **Detector:** an added column, at the next write. It cannot tell that old rows are unfilled. **Gate:** block, because of the default. A feature counting low-risk customers would include only rows written since the change.
> 2. **Detector:** nothing, because the description does not carry nullability. **Gate:** block (`drop_not_null` is not allowed). Feature code expecting a phone value could fail or mishandle the first `NULL`.
> 3. **Detector:** `signup_date` removed and `joined_at` added. It cannot prove this is a rename. **Gate:** block.
>
> **Row counts:** change 1 leaves the number of rows the same and alters what each row contains. A count does not compare values.

> [!question] 2. Explain the replay  
> Your pipeline accepted `currency`, then crashed. On restart the stream resends some events from before the `ALTER TABLE`, described without `currency`. Why does `handle` not report a removed column? What must be stored for this to work?

> [!check]- Answer & Why  
> Those events have positions at or below the last applied position, so `handle` skips them **before** comparing columns. This depends on the copy storing the applied position in the same transaction as the row. The accepted column list must also be stored durably, updated together with the copy's structure. A list held only in program memory would be lost in the crash.

### Retention Anchors

**Core primitives**

- **DDL is not a row event:** changing a definition sends no CDC event by itself.
- **Metadata detection:** compare the arriving table description with the last accepted one.
- **Migration gate:** check the planned operation and the resulting event shape before the source changes.

**Causal edges**

- No row write → no row event → the copy's old rows stay as they were.
- `ALTER TABLE` → later row write → new description → detector can react.
- Backfill through source updates → ordered events → safe handling of replays.

**Boundary conditions**

- The detector cannot see a change until a relevant row arrives.
- It cannot see nullability or default changes in the description.
- Stopping protects the copy but builds up log retention.
- A converted value may be unrecoverable.

**Next:** the gate says *no* to a rename. The next unit shows how to ship a breaking change without breaking the pipeline.
