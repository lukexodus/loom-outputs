## Logical Decoding: From Log Records to Row Changes

### Advance Organizer

**The incident.** A shop's revenue job used to poll `orders` by `updated_at`. Deleted orders stayed in the warehouse as ghost rows, so the team switched to reading the database's log. Deletes now arrived, but the job subtracted each deleted order's `amount` and revenue never went down. The delete changes did not contain `amount`.

**Refresher (ch03.it01):** the write-ahead log (WAL) is the database's ordered record of changes, written to durable storage so that committed work can be recovered after a crash.

**The problem this unit solves.** The log is written for the database's own recovery, but your pipeline needs statements such as "order 101 now has status `shipped`". This unit teaches you to predict what comes out:

- which tables produce anything,
- how many row changes appear,
- which old column values come with them.

The examples use PostgreSQL. Other databases offer similar mechanisms with different settings and behavior.

### Entry Prediction

> [!question] Commit to an answer first  
> `orders` has primary key `order_id` and two rows for customer 7: order 101 (`paid`, 40.00) and order 102 (`paid`, 25.00). The table is captured with default settings. This transaction commits:
>
> 
>
```sql
BEGIN;
UPDATE orders SET status = 'cancelled' WHERE customer_id = 7;
DELETE FROM orders WHERE order_id = 102;
COMMIT;
```
>
> 1. How many row changes come out?
> 2. Does the old status `paid` appear anywhere?
> 3. Does the delete tell you the amount was 25.00?

> [!check]- Answer & Why
>
> 1. **Three**: two updates and one delete. Output is per affected row, not per statement.
> 2. **No.** By default, an update that leaves the primary key alone carries no old values.
> 3. **No.** The delete identifies the row by `order_id = 102` only. The default logs just enough old data to say *which* row was affected.

### Intuition to Formalism (Concreteness Fading)

#### Three ideas, one at a time

**1. Logical decoding.** WAL records are low-level: roughly, "at this place in this storage file, make this change". **Logical decoding** translates those records back into row changes, using the table definitions to recover table names, column names and values.

The log must be written with enough detail for this. The standard PostgreSQL setup is the server setting `wal_level = logical`.

**2. Captured table set (publication).** A **publication** is a named list of tables whose changes a reader asks for. It can also be limited to some of `INSERT`, `UPDATE` and `DELETE`.

```sql
CREATE PUBLICATION analytics_pub FOR TABLE orders;
```

This filtering applies to PostgreSQL's built-in decoding output format, `pgoutput`. Some other formats ignore publications and have their own filters.

**3. Replica identity.** A per-table setting that decides **which old column values are written into the log** so that an updated or deleted row can be identified. The default is the primary key (ch00.it01: the column or columns that uniquely identify a row).

#### The picture

```mermaid
flowchart LR
    W["INSERT, UPDATE, DELETE"] --> L["Write-ahead log<br/>low-level records"]
    R["Replica identity"] -. "decides old values logged" .-> L
    L --> D["Logical decoding<br/>rebuilds committed row changes"]
    T["Table definitions"] --> D
    D --> P{"Table and statement kind<br/>in publication?"}
    P -- "no" --> N["Nothing sent"]
    P -- "yes" --> C["Row change sent to reader"]
```

Notice where the arrows attach. Replica identity acts **when the change is written**. The publication filters **when the log is read**.

#### Worked example

```sql
CREATE TABLE orders (
    order_id    integer PRIMARY KEY,
    customer_id integer NOT NULL,
    status      text    NOT NULL,
    amount      numeric(10,2) NOT NULL
);
CREATE TABLE login_audit (audit_id integer PRIMARY KEY, customer_id integer);
CREATE PUBLICATION analytics_pub FOR TABLE orders;
```

`orders` already holds 201 (customer 9, `paid`, 40.00) and 202 (customer 9, `paid`, 25.00).

```sql
BEGIN;
UPDATE orders SET status = 'shipped' WHERE customer_id = 9;
INSERT INTO login_audit VALUES (1, 9);
INSERT INTO orders VALUES (203, 9, 'paid', 15.00);
COMMIT;

BEGIN;
DELETE FROM orders WHERE order_id = 201;
ROLLBACK;
```

Output, in a simplified teaching notation:

```text
UPDATE orders  new: order_id=201, customer_id=9, status='shipped', amount=40.00
UPDATE orders  new: order_id=202, customer_id=9, status='shipped', amount=25.00
INSERT orders  new: order_id=203, customer_id=9, status='paid',    amount=15.00
```

| Step | What you see | Why |
| --- | --- | --- |
| `UPDATE` matches 2 rows | 2 update changes | Each row was changed individually |
| `amount` appears, though untouched | Full new row | An update writes a new version of the row (large values are an exception, shown later) |
| `status='paid'` is absent | No old values | Identity is the primary key, and the key did not change |
| `login_audit` insert | Nothing | That table is not in the publication |
| Rolled-back `DELETE` | Nothing | With default reader settings, only committed transactions are sent |

Now change one setting and delete the same row:

```sql
ALTER TABLE orders REPLICA IDENTITY FULL;
DELETE FROM orders WHERE order_id = 201;
```

```text
DELETE orders  old: order_id=201, customer_id=9, status='shipped', amount=40.00
```

`FULL` makes every column part of the row's identity, so the whole old row is logged.

#### Faded example: you finish it

> [!question] Fill in lines 2 and 3  
> `products(sku PRIMARY KEY, name, price, stock)` is published and uses the default identity. It holds `('A1','Mug',5.00,3)` and `('B2','Pen',1.00,9)`. Each statement commits by itself.
>
| Statement | New row | Old values |
| --- | --- | --- |
| 1. `UPDATE products SET price = price * 2 WHERE sku = 'A1';` | `A1, Mug, 10.00, 3` | none |
| 2. `UPDATE products SET sku = 'B9' WHERE sku = 'B2';` | ? | ? |
| 3. `DELETE FROM products WHERE sku = 'A1';` | ? | ? |

> [!check]- Answer & Why
>
| Statement | New row | Old values |
| --- | --- | --- |
| 2 | `B9, Pen, 1.00, 9` | `sku='B2'` |
| 3 | none | `sku='A1'` |
>
> Line 2 changes the identity column, so the new key alone could not tell a reader which row had changed. The old key is therefore logged. Line 3 has no new row, and only the key is needed to identify what vanished. Line 1 also shows that the output holds the computed `10.00`, not the expression `price * 2`.

#### The abstract rule

| Replica identity | `UPDATE`, identity columns unchanged | `UPDATE`, identity columns changed | `DELETE` |
| --- | --- | --- | --- |
| `DEFAULT` (primary key) | New row only | New row + old key | Old key |
| `USING INDEX` (a chosen unique index) | New row only | New row + old index columns | Old index columns |
| `FULL` | New row + whole old row | New row + whole old row | Whole old row |
| `NOTHING` | Statement fails | Statement fails | Statement fails |

An index chosen for `USING INDEX` must be unique, cover every row (not partial), be non-deferrable, and use only `NOT NULL` columns.

The failures apply when the publication includes that kind of statement. `DEFAULT` on a table with no primary key fails the same way. The error is raised on the source database, while inserts still go through. Adding a table to a publication can therefore break the application's writes. [postgresql](https://www.postgresql.org/docs/current/logical-replication-publication.html)

**Invariant:** a committed row change in a published table yields one decoded change. Its old values are limited to what the replica identity caused to be logged at that moment.

### First-Principles Mechanism & Misconceptions

#### Misconception 1: "The log stores the SQL statements that ran"

**Predict.** What comes out for this statement if it matches 500 rows?

```sql
UPDATE orders SET status = 'expired' WHERE status = 'pending';
```

> [!question] One statement, or something else?

> [!check]- Answer & Why  
> **500 update changes**, each with concrete column values. No `WHERE` clause is sent.

**Refute.** Recovery must rebuild the *same data*. Re-running SQL could give different results: `now()` returns another time, and a `WHERE` clause may match other rows if the starting data differs.

**Repair.** The log records effects on stored data. Decoding expresses those effects as row changes. It follows that:

- A statement matching zero rows yields no row changes.
- Setting a column to the value it already holds still yields a change for each matched row.
- A cascading foreign-key delete yields changes for the child rows too, if their table is published.

#### Misconception 2: "Update and delete changes carry the full previous row"

**Predict.** The revenue job runs this against a default-identity table:

```python
revenue -= change["old"].get("amount", 0)
```

> [!question] What happens on a delete?

> [!check]- Answer & Why  
> It subtracts **0**. No error is raised. A mirror table can have exactly the right row count while the revenue total is wrong, so a row-count check cannot catch this.

**Refute.** Under `DEFAULT`, only the key is logged for a delete. Depending on the reading tool, an old column that was not sent can look absent, `NULL`, or even like an empty string. One tested tool showed an empty string for a required text column. [olake](https://olake.io/docs/runbooks/postgres/replica-identity-toast-columns/)

**Repair.** Choose one of two designs:

- Set `FULL` on the table, and accept a larger log.
- Keep the default, and have the consumer store each order's current `amount` by `order_id`, so it can look up what it is removing.

In both designs, make the sink idempotent. A restarted reader can receive a change again. Deleting key 201 twice is harmless, but subtracting 40.00 twice is not. Decoding alone does not give exactly-once results.

#### Boundary: large values can be missing from the new row

PostgreSQL stores some very large values apart from the rest of the row (a mechanism called **TOAST**). If an update leaves such a value untouched, `pgoutput` marks it as unchanged and does not resend it. [olake](https://olake.io/docs/runbooks/postgres/replica-identity-toast-columns/)

Your sink must read that marker as "keep what you have", never as `NULL` or as literal text. Under `FULL`, the value is available in the old row, although the new row can still carry the unchanged marker. [olake](https://olake.io/docs/runbooks/postgres/replica-identity-toast-columns/)

#### Boundary: what you cannot get from row changes

| Situation | Result | Pipeline response |
| --- | --- | --- |
| Identity switched to `FULL` today | Earlier changes do not gain old values | Repair from stored state or run a backfill |
| Table added to the publication late | Its existing rows do not arrive as changes | Backfill them in small indexed batches using keyed upserts |
| `ALTER TABLE ... ADD COLUMN ... DEFAULT` | No schema statement and no per-row updates are sent; later row changes include the column | Give the reader's field a default, then backfill if history needs the value |
| `TRUNCATE` | No per-row deletes; a publication that includes truncation sends a table-level message | Handle it explicitly or raise an error |

Changing replica identity also needs a brief exclusive lock on the table. If a long transaction holds the table, the change waits and later reads can queue behind it. Set `lock_timeout` (for example `SET lock_timeout = '2s';`) and retry. [olake](https://olake.io/docs/runbooks/postgres/replica-identity-toast-columns/)

#### Make the configuration a contract

Check the setup before the pipeline runs, so that a missing table or wrong identity fails loudly:

```python
def check_capture_contract(cur, publication, required):
    """required maps (schema, table) to 'd' default, 'i' index or 'f' full."""
    cur.execute(
        "SELECT schemaname, tablename FROM pg_publication_tables WHERE pubname = %s",
        (publication,),
    )
    published = set(cur.fetchall())
    problems = []
    for (schema, table), wanted in required.items():
        if (schema, table) not in published:
            problems.append(f"{schema}.{table}: not published")
        cur.execute(
            "SELECT c.relreplident FROM pg_class c "
            "JOIN pg_namespace n ON n.oid = c.relnamespace "
            "WHERE n.nspname = %s AND c.relname = %s",
            (schema, table),
        )
        row = cur.fetchone()
        actual = row[0] if row else None
        if actual != wanted:
            problems.append(f"{schema}.{table}: identity {actual}, need {wanted}")
    if problems:
        raise RuntimeError("; ".join(problems))
```

This checks membership and identity only. It does not check which statement kinds are published, whether a primary key exists, or whether values are correct.

### Contrasting Cases

| Consumer or method | What it needs | What default decoding gives | Verdict |
| --- | --- | --- | --- |
| **A.** Mirror table keyed by `order_id` | New row, or key to delete | Exactly that | Default works, with unchanged large values preserved |
| **B.** Running total that subtracts deleted amounts | Old `amount` | Key only | Needs `FULL` or its own stored copy |
| **C.** Search index over a large `description`; only `price` is updated | Keep the old text | An "unchanged" marker | Writing `NULL` here destroys good data |
| **Non-example:** polling `updated_at` | Not log reading | Current rows that match the query | Hard deletes and intermediate states are missed |

Cases A and B read identical changes. The configuration is adequate or inadequate **relative to what the consumer computes**.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can't a reader ask the decoder for the old `amount` of a row deleted last week under default identity?

> [!check]- Answer & Why  
> Replica identity decides what goes into the log **at write time**. Only the key was logged for that delete. Decoding translates what the log contains; it does not reconstruct values that were not recorded for it.

> [!question] 2. Discrimination  
> A row in `invoices` is deleted. Its primary key is `invoice_id`, and it has a unique, `NOT NULL` column `invoice_no`. Which old values arrive in each setup?
>
> - (a) Default, published
> - (b) `USING INDEX` on the `invoice_no` index, published
> - (c) `FULL`, published
> - (d) `FULL`, not published

> [!check]- Answer & Why  
> (a) `invoice_id` only. (b) `invoice_no` only, because the chosen index *replaces* the primary key as the identity. (c) Every column. (d) Nothing, because `FULL` controls what is logged, while the publication controls what this reader receives.
>
> In (b), a sink keyed by `invoice_id` can no longer find the row by that key.

> [!question] 3. Novel transfer  
> `addresses(address_id PRIMARY KEY, customer_id REFERENCES customers ON DELETE CASCADE, city)` is published with default identity. `customers` is not published. Customer 7 has addresses 31 and 32. You run `DELETE FROM customers WHERE customer_id = 7;` and it commits. What arrives? Can a city-by-city count be decreased from these changes alone?

> [!check]- Answer & Why  
> Two delete changes on `addresses`, with old `address_id=31` and `address_id=32`. Nothing arrives for `customers`. The cascade really deleted the child rows, so they are captured even though your statement named another table.
>
> The changes contain no `city`, so the count cannot be adjusted from them alone. Look up the city in a stored copy keyed by `address_id`, or set `FULL` before such deletes happen.

> [!question] 4. Spiral link  
> A published table `clicks` has no primary key. Inserts have worked for months. The first `UPDATE` fails. Explain it using ch00.it01 and this unit, and give a repair.

> [!check]- Answer & Why  
> Without a primary key, the default gives no identity for saying which row changed. Inserts need none, because the new row is the whole message. Add a sound primary key, or choose a qualifying unique index. `FULL` is a fallback that logs every old value. It does not make two identical rows distinguishable, so a downstream sink still lacks a unique key.

### Retention Anchors

**Primitives**

- **Logical decoding:** log records become row changes.
- **Publication:** which tables and statement kinds the reader receives.
- **Replica identity:** which old values get logged.

**Causal edges**

- Affected rows, not statements, determine the number of changes.
- Replica identity at write time determines the old values available later.
- What the consumer computes determines which identity, or which stored copy, it needs.
- Published updates or deletes with no identity cause the source statement to fail.

**Refuted**

- ~~The log stores the SQL.~~ Decoding yields row changes with concrete values.
- ~~Updates and deletes carry the whole previous row.~~ By default, deletes carry the key, and updates carry old values only when the key changes.
- ~~Matching row counts prove the data is right.~~ A missing old value can corrupt a total while every row is present.

**Next Steps:** ch03.it04, Anatomy of a Change Event, examines what each decoded change carries in full.
