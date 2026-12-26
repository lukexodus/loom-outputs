## Resumable Backfill Under Duplicate Delivery

### Advance Organizer

**The incident.** A shop's `daily_revenue` table holds wrong totals for 1 and 2 November. An engineer writes a **backfill** (a job that recomputes past output) to repair it. The job dies halfway. The engineer restarts it from roughly where it stopped, and finance now sees 1 November **twice**.

**Goal.** Write a backfill that you can kill at any line, start again, and run twice, with identical resulting rows and totals.

**You need two earlier ideas:**

- **Deterministic reprocessing:** the same pinned input, code and reference data always produce the same output.
- **Effectively-once is end to end:** delivery may repeat, so the final result is correct only if the path into the final table tolerates repeats.

**Use this procedure when** all of these hold:

- The raw history (bronze) is complete for the dates you are repairing.
- The output can be cut into slices that can each be rebuilt on their own, such as one slice per day.
- The live pipeline is no longer writing those slices.

This unit joins two things you have already built: *commit data and progress together* and the *idempotent daily aggregator*.

### The data

The raw change table was filled by change data capture (CDC) with at-least-once delivery.

- `ingest_seq` is the order in which rows **arrived** in this table.
- `pos` is the position of the change in the source log. In this unit it is unique per source change, so two rows with the same `pos` are two deliveries of one change.

| ingest_seq | pos | order | op | order_day | schema version | payload |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | A | c (insert) | 11-01 | 1 | `total_cents: 5000` |
| 2 | 101 | B | c | 11-01 | 1 | `total_cents: 3000` |
| 3 | 101 | B | c | 11-01 | 1 | `total_cents: 3000` |
| 4 | 102 | A | u (update) | 11-01 | 2 | `amount_cents: 4500` |
| 5 | 103 | C | c | 11-02 | 2 | `amount_cents: 2000` |
| 6 | 104 | D | c | 11-02 | 2 | `amount_cents: 7000` |
| 7 | 105 | D | d (delete) | NULL | 2 | `{}` |
| 8 | 102 | A | u | 11-01 | 2 | `amount_cents: 4500` |

Schema version 2 renamed `total_cents` to `amount_cents`. Rows 3 and 8 are repeat deliveries. The delete in row 7 carries only the order's key, so its `order_day` is empty.

> [!question] Entry Prediction  
> The first repair job runs this once per day and commits after each day. Its target table has no primary key and starts empty.
>
> 
>
```sql
INSERT INTO daily_revenue
SELECT order_day, COUNT(*),
       SUM(COALESCE(json_extract(payload, '$.amount_cents'),
                    json_extract(payload, '$.total_cents')))
FROM raw_order_changes
WHERE order_day = :day
GROUP BY order_day;
```
>
> (`json_extract` reads one field from JSON text. `COALESCE` returns its first non-NULL argument.)
>
> The job commits 11-01, then crashes. You restart it from 11-01 "to be safe". What does a dashboard running `SUM(revenue_cents)` show for 11-01, and what is the true figure?

> [!check]- Answer & Why  
> The dashboard shows **40000**. The true figure is **7500**.
>
> Two separate bugs multiply:
>
> 1. **No deduplication.** One run sums rows 1, 2, 3, 4 and 8: $5000+3000+3000+4500+4500 = 20000$. It counts repeat deliveries, and it also adds order A's old amount to its new one.
> 2. **Append on replay.** The restart inserts a second 20000 row, so the dashboard adds both.
>
> Fixing only one bug still leaves a wrong number.

### Conceptual Why + Worked Example

#### Why "resume from about where it failed" cannot work

An append adds to whatever is already there. To resume it correctly, you must know *exactly* what was written, and a crashed process cannot tell you. A guess that is too early duplicates a day. A guess that is too late skips one.

$$
\text{append: } \text{target}[d] \leftarrow \text{target}[d] + \text{result}
$$

$$
\text{overwrite: } \text{target}[d] \leftarrow f(\text{pinned rows},\ \text{code},\ d)
$$

The second line never reads the old target. Running it once or five times leaves the same value. It is *assignment*, not *increment*.

#### The three new ideas

**Chunked partition overwrite.** A *partition* here means a slice of an output table, such as all rows for one day. (This is a different use from a partition of a topic.) Split the repair range into slices, called *chunks*. For each chunk, delete the whole slice and insert a freshly computed one, in one transaction.

**Deduplicate before aggregating.** Reduce the raw rows to one row per thing you intend to count, and only then apply `COUNT` or `SUM`. For order revenue, that means the **latest version of each order**. This removes repeat deliveries and superseded versions together.

**Backfill checkpoint.** A durable record saying "run R has finished chunk d". It is written in the **same transaction** as that chunk's data.

#### Why raw duplicates are still there

The live pipeline may have handled rows 3 and 8 correctly the first time. That did not remove them from bronze, which is immutable. Your backfill reads bronze again, so it meets every duplicate again. **Deduplication is part of each computation, not a one-time cleanup.**

The transport here did not deliver exactly once. The result can still be effectively once, but only because the write into the final table is idempotent.

```mermaid
flowchart TD
    S["Open run: load or create pin, range, code version"] --> N{"Another day in range?"}
    N -- "no" --> Z["Finished"]
    N -- "yes" --> C{"Day already checkpointed?"}
    C -- "yes, skip" --> N
    C -- "no" --> R["Read pinned rows, deduplicate, aggregate"]
    subgraph TX["One transaction"]
        D["Delete the day's rows"] --> I["Insert recomputed rows"]
        I --> K["Insert checkpoint row"]
    end
    R --> D
    K --> M["COMMIT"]
    M --> N
    K -. "killed before COMMIT" .-> X["All three undone, day is redone on restart"]
```

#### Worked example: `backfill.py`

This uses SQLite, a small database stored in one file that ships with Python. It assumes one backfill process at a time and order days defined in UTC. Read the numbered comments, then the reasoning below the code.

```python
import json
import os
import sqlite3
from datetime import date, timedelta

CODE_VERSION = "revenue-v2"

SCHEMA = """
CREATE TABLE IF NOT EXISTS raw_order_changes (
    ingest_seq     INTEGER PRIMARY KEY,
    pos            INTEGER NOT NULL,
    order_id       TEXT    NOT NULL,
    op             TEXT    NOT NULL,
    order_day      TEXT,
    schema_version INTEGER NOT NULL,
    payload        TEXT    NOT NULL
);
CREATE TABLE IF NOT EXISTS daily_revenue (
    order_day     TEXT PRIMARY KEY,
    order_count   INTEGER NOT NULL,
    revenue_cents INTEGER NOT NULL
);
CREATE TABLE IF NOT EXISTS backfill_run (
    run_id       TEXT PRIMARY KEY,
    start_day    TEXT NOT NULL,
    end_day      TEXT NOT NULL,   -- exclusive
    pin_seq      INTEGER NOT NULL,
    code_version TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS backfill_checkpoint (
    run_id    TEXT NOT NULL,
    order_day TEXT NOT NULL,
    PRIMARY KEY (run_id, order_day)
);
"""

SAMPLE = [
    (1, 100, "A", "c", "2026-11-01", 1, '{"total_cents": 5000}'),
    (2, 101, "B", "c", "2026-11-01", 1, '{"total_cents": 3000}'),
    (3, 101, "B", "c", "2026-11-01", 1, '{"total_cents": 3000}'),
    (4, 102, "A", "u", "2026-11-01", 2, '{"amount_cents": 4500}'),
    (5, 103, "C", "c", "2026-11-02", 2, '{"amount_cents": 2000}'),
    (6, 104, "D", "c", "2026-11-02", 2, '{"amount_cents": 7000}'),
    (7, 105, "D", "d", None,         2, '{}'),
    (8, 102, "A", "u", "2026-11-01", 2, '{"amount_cents": 4500}'),
]

# (1) Latest version of every order that ever appeared under this day.
LATEST_SQL = """
WITH keys AS (
    SELECT DISTINCT order_id FROM raw_order_changes
    WHERE order_day = :day AND ingest_seq <= :pin
),
ranked AS (
    SELECT r.op, r.order_day, r.schema_version, r.payload,
           ROW_NUMBER() OVER (
               PARTITION BY r.order_id
               ORDER BY r.pos DESC, r.ingest_seq
           ) AS rn
    FROM raw_order_changes AS r
    JOIN keys AS k ON k.order_id = r.order_id
    WHERE r.ingest_seq <= :pin
)
SELECT op, order_day, schema_version, payload FROM ranked WHERE rn = 1
"""

def amount_cents(version, body):
    # (2) Strict decoding: a missing field is an error, never 0.
    if version == 1:
        return body["total_cents"]
    if version == 2:
        return body["amount_cents"]
    raise ValueError(f"unknown schema version {version}")

def crash_point(day, name):
    # Fault injection: die instantly, with no cleanup.
    if os.environ.get("CRASH") == f"{day}:{name}":
        print(f"killed at {day}:{name}", flush=True)
        os._exit(1)

def open_run(conn, run_id, start_day, end_day):
    # (3) Create the pin once. Every resume reads it back.
    query = ("SELECT start_day, end_day, pin_seq, code_version "
             "FROM backfill_run WHERE run_id = ?")
    row = conn.execute(query, (run_id,)).fetchone()
    if row is None:
        with conn:
            conn.execute(
                "INSERT INTO backfill_run "
                "SELECT ?, ?, ?, COALESCE(MAX(ingest_seq), 0), ? "
                "FROM raw_order_changes",
                (run_id, start_day, end_day, CODE_VERSION))
        row = conn.execute(query, (run_id,)).fetchone()
    if (row[0], row[1], row[3]) != (start_day, end_day, CODE_VERSION):
        raise RuntimeError("range or code changed: use a new run_id")
    return row[2]

def already_done(conn, run_id, day):
    return conn.execute(
        "SELECT 1 FROM backfill_checkpoint WHERE run_id = ? AND order_day = ?",
        (run_id, day)).fetchone() is not None

def backfill_day(conn, run_id, day, pin):
    if already_done(conn, run_id, day):
        print(day, "already done, skipped")
        return

    count, revenue = 0, 0
    rows = conn.execute(LATEST_SQL, {"day": day, "pin": pin})
    for op, order_day, version, payload in rows:
        if op == "d" or order_day != day:   # (4) filter AFTER picking latest
            continue
        count += 1
        revenue += amount_cents(version, json.loads(payload))

    with conn:  # (5) one transaction: commit on success, roll back on exception
        conn.execute("DELETE FROM daily_revenue WHERE order_day = ?", (day,))
        crash_point(day, "after_delete")
        conn.execute("INSERT INTO daily_revenue VALUES (?, ?, ?)",
                     (day, count, revenue))
        crash_point(day, "after_insert")
        conn.execute("INSERT INTO backfill_checkpoint VALUES (?, ?)",
                     (run_id, day))
    crash_point(day, "after_commit")
    print(day, "written:", count, "orders,", revenue, "cents")

def main():
    conn = sqlite3.connect("backfill.db")
    conn.executescript(SCHEMA)
    with conn:  # setup: sample history, plus the wrong totals to be repaired
        conn.executemany(
            "INSERT OR IGNORE INTO raw_order_changes VALUES (?,?,?,?,?,?,?)",
            SAMPLE)
        conn.executemany(
            "INSERT OR IGNORE INTO daily_revenue VALUES (?,?,?)",
            [("2026-11-01", 5, 20000), ("2026-11-02", 2, 9000)])

    run_id = "fix-revenue-001"
    day, end = date(2026, 11, 1), date(2026, 11, 3)   # [start, end)
    pin = open_run(conn, run_id, day.isoformat(), end.isoformat())
    while day < end:
        backfill_day(conn, run_id, day.isoformat(), pin)
        day += timedelta(days=1)
    for row in conn.execute("SELECT * FROM daily_revenue ORDER BY order_day"):
        print(row)

main()
```

#### Why each numbered step is there

**(1) Latest per order, across all days.** `WITH ... AS` gives a temporary name to a query's result. `keys` finds the orders that concern this day. `ranked` then looks at *all* their versions. If you filtered raw rows by day first, row 7 (the delete, with a NULL day) would vanish, and deleted order D would stay in revenue as a ghost.

**(2) Strict decoding.** Suppose you wrote `body.get("amount_cents", 0)` instead. Order B is version 1, so it silently becomes 0. For 11-01 you would get **2 orders and 4500 cents**. The row count is correct and the money is wrong, so a row-count check passes corrupted data. A total computed independently from the source at the same position would catch it.

**(3) A stored pin.** The pin uses `ingest_seq`, not `pos`. A delayed message can arrive *later* with a *lower* `pos`. Pinning on arrival order fixes the exact set of rows that every attempt reads.

**(4) Filter after ranking.** Keep an order only if its latest version is not a delete and still belongs to this day.

**(5) One transaction.** Delete, insert and checkpoint become visible together or not at all. Readers see the old day or the new day, never an empty one.

#### Kill it, resume it, run it again

These commands use a macOS or Linux shell. `CRASH=...` sets an environment variable, a named setting that the program can read. In PowerShell, set `$env:CRASH`, run, then `Remove-Item Env:CRASH`.

```text
$ CRASH=2026-11-02:after_delete python backfill.py
2026-11-01 written: 2 orders, 7500 cents
killed at 2026-11-02:after_delete

$ python backfill.py
2026-11-01 already done, skipped
2026-11-02 written: 1 orders, 2000 cents
('2026-11-01', 2, 7500)
('2026-11-02', 1, 2000)

$ python backfill.py
2026-11-01 already done, skipped
2026-11-02 already done, skipped
('2026-11-01', 2, 7500)
('2026-11-02', 1, 2000)
```

| Killed at | Day's data after restart | Checkpoint | Resume does |
| --- | --- | --- | --- |
| before the transaction | old | absent | computes it |
| `after_delete` | old (rolled back) | absent | computes it |
| `after_insert` | old (rolled back) | absent | computes it |
| `after_commit` | new | present | skips it |

The two protections do different jobs. **Overwrite** makes doing a chunk twice harmless. The **atomic checkpoint** prevents skipping a chunk that was never written.

The third run only proves that skipping works. To prove that *recomputing* is harmless, delete this run's checkpoint rows and run again. All days are recomputed, and the final rows must be identical.

### Faded Example

A new target holds payments per day **and method**. Each payment is a permanent fact that never gets a new version. Every copy of it has the same `event_id`.

| ingest_seq | event_id | paid_day | method | amount_cents |
| --- | --- | --- | --- | --- |
| 1 | p1 | 11-05 | card | 500 |
| 2 | p2 | 11-05 | card | 500 |
| 3 | p1 | 11-05 | card | 500 |
| 4 | p3 | 11-05 | cash | 800 |

> [!question] Fill in (A) to (D)
>
> 
>
```python
def backfill_day(conn, run_id, day, pin):
    if already_done(conn, run_id, day):
        return
    with conn:
        conn.execute("______(A)______", (day,))
        conn.execute("""
            INSERT INTO daily_payments
                (paid_day, method, payment_count, total_cents)
            SELECT paid_day, method, COUNT(*), SUM(amount_cents)
            FROM (
                SELECT ______(B)______
                FROM raw_payments
                WHERE paid_day = :day AND ingest_seq <= ___(C)___
            )
            GROUP BY paid_day, method
        """, {"day": day, "pin": pin})
        ______(D)______
```
>
> Also predict the `card` row if (B) were `DISTINCT paid_day, method, amount_cents`. Then predict it if (B) also selected `ingest_seq`.

> [!check]- Answer & Why  
> **(A)** `DELETE FROM daily_payments WHERE paid_day = ?`  
> This removes the whole day, including every method. An upsert would update methods that still exist but would leave behind a method that should have disappeared.
>
> **(B)** `DISTINCT event_id, paid_day, method, amount_cents`  
> `event_id` separates two real payments that look alike. Leaving out `ingest_seq` lets the two copies of p1 become identical.
>
> **(C)** `:pin`  
> Every attempt must read the same rows.
>
> **(D)** `conn.execute("INSERT INTO backfill_checkpoint VALUES (?, ?)", (run_id, day))`  
> It must be inside the `with` block so that data and progress commit together.
>
> **Correct result:** card has 2 payments totalling 1000. Cash has 1 totalling 800.
>
> - Without `event_id`, card shows **1 payment, 500**. A real payment was erased.
> - With `ingest_seq`, card shows **3 payments, 1500**. Nothing was deduplicated.
>
> **Why filtering by day first is safe here:** a payment's `paid_day` never changes. It was unsafe for orders because a later version could be a delete with no day.

`DISTINCT` assumes that copies of one event agree. Check that assumption before trusting it. (`HAVING` filters groups the way `WHERE` filters rows.) This query should return nothing:

```sql
SELECT event_id
FROM (SELECT DISTINCT event_id, paid_day, method, amount_cents
      FROM raw_payments)
GROUP BY event_id
HAVING COUNT(*) > 1;
```

### Boundary Conditions & Failure Modes

#### When the input cannot be trusted

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Old raw rows were removed by retention | Overwrite replaces good history with partial totals or zeros | Confirm the history is complete before running |
| Raw rows came from polling `updated_at` | Hard-deleted rows leave nothing to poll, so ghost revenue remains | No backfill can recover uncaptured deletes. Capture from the log, or reconcile keys with the source |
| A new schema version appears | `ValueError` halts the run | Add a decoder, change `CODE_VERSION`, start a new `run_id` over the full range |
| Exchange rates are read as "today's rate" | Each attempt can differ | Use as-of reference data and pin it |

A schema registry's compatibility check gates what producers may publish. It does not prove that *your backfill code* decodes every historical version. List them with `SELECT DISTINCT schema_version` and test each one.

#### When the chunking or the writers are wrong

- **The chunk column differs from the output column.** Chunking by arrival day while the output is by order day splits one output slice across chunks, and each overwrite erases the other's part.
- **An order can move between days.** Both the old and new day must be inside the repair range, or one of them stays stale.
- **The live pipeline still writes the slice.** Your pinned result can overwrite newer data. For now, repair only days that the live pipeline has finished with.
- **Chunks depend on each other.** Running totals need earlier days to be correct first. Process them in order, or compute each chunk from raw rows covering its whole window.
- **A chunk is too large.** It becomes a long-running transaction that blocks other writers.
- **The pin is taken on a server database.** An auto-number assigned before commit can become visible *after* a higher one. A `MAX` pin may then admit a low-numbered row later. Pin closed batches, or ensure a single process appends to raw.

#### Two traps with progress records

**Do not reuse the live pipeline's deduplication ledger.** It already lists every old event as "seen". A backfill that consults it may skip everything and overwrite days with zero.

**Do not confuse the backfill checkpoint with CDC progress.** Repairing history must not move these:

| Record | Answers | Moved by |
| --- | --- | --- |
| Slot's confirmed position | What may the source database discard? | the capture process |
| Committed consumer offset | Where does live consumption restart? | the live consumer |
| Backfill checkpoint | Which repair chunks are finished? | this run only |

If the history has a CDC gap, first recover it by replaying from the retained log, or by re-snapshotting if the log is gone. A new snapshot shows current state, so it cannot recreate lost intermediate versions. Backfill the output only after the input is repaired.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: review and repair  
> A colleague's job must repair the `daily_revenue` rows for 1 to 30 November. Every day already has a (wrong) row. Here is the outline:
>
> 
>
```text
day = day after MAX(order_day) in daily_revenue
while day < end:
    pin = MAX(pos) in raw_order_changes
    rows = SELECT DISTINCT payload FROM raw_order_changes
           WHERE order_day = day AND pos <= pin
    total = sum(body.get("amount_cents", 0) for each row)
    transaction 1: INSERT (day, number of rows, total) INTO daily_revenue
    transaction 2: INSERT checkpoint for day
```
>
> 1. List every defect and its consequence.
> 2. On the sample data, what would the `rows` query and the sum give for 11-01?
> 3. Without looking above, write a corrected loop from memory. Then run it with a crash at each crash point and compare with your hand-computed totals.

> [!check]- Answer & Why  
> **1. Defects**
>
| Defect | Consequence |
| --- | --- |
| Start is guessed from the newest target day | All days already have rows, so the job repairs **nothing** and reports success |
| Pin is recomputed for each day and attempt | Different attempts can read different inputs |
| Pin uses `pos` | A delayed low-`pos` row can slip inside the pinned range |
| `DISTINCT payload` | Merges different orders with equal amounts, and keeps old versions of one order |
| Deletes are filtered out or counted as rows | With `order_day = day`, a delete with no day is missed, so deleted orders survive |
| `.get(..., 0)` | Version 1 amounts silently become 0 |
| Append, not overwrite | Old and new rows coexist, or a primary key rejects the insert |
| Two transactions | A crash between them leaves data with no checkpoint, so resume appends again |
>
> **2.** There are three distinct payloads: 5000 (version 1), 3000 (version 1) and 4500 (version 2). The sum is $0 + 0 + 4500 = 4500$ with 3 rows. The truth is 2 orders and 7500.
>
> **3.** Your loop should: load or create a stored pin, range and code version; walk the calendar range from its start; skip checkpointed days; take the latest version per order under the pin; drop deletes and moved orders; decode strictly; then delete, insert and checkpoint in one transaction.

> [!question] Transfer: when the target is a different system  
> You must rebuild a retrieval index (searchable embeddings of document pieces) after fixing how documents are split. Raw history holds document inserts, updates and deletes, with duplicates. The new splitting produces a **different number of pieces** per document. The index is a separate service, so it cannot share a transaction with your checkpoint table.
>
> What is your chunk, what does "overwrite" mean, and in what order do you write the index and the checkpoint?

> [!check]- Answer & Why  
> **Chunk:** a fixed list of document IDs for this run, derived from the pinned raw rows and split the same way on every attempt.
>
> **Deduplicate:** take the latest version of each document under the pin, *before* splitting or embedding.
>
> **Overwrite:** for each document, delete *all* its index entries, then insert the new pieces under deterministic IDs built from document ID, version and piece number. For a deleted document, only delete. Upsert alone would leave extra old pieces searchable when the new split produces fewer. Keep the embedding model and splitting code pinned. If the embedding service is not exactly repeatable, save each computed vector and reuse it on retry, or "identical rows" cannot be promised.
>
> **Order:** write the index, confirm success, *then* mark the checkpoint. A crash between the two causes a redo, which is harmless because the write is idempotent. Marking first could skip a chunk permanently.
>
> **What you lose:** without a shared transaction, a reader may briefly see a document with no pieces between delete and insert. Resumability still holds, but atomic visibility does not.

### Retention Anchors

**Decision triggers**

- "Restart from about where it failed" means stop: use stored checkpoints and chunk overwrite.
- Raw history plus `SUM` or `COUNT` means ask first: *one row per what?*
- Entities that change need **latest per business key**. Permanent facts need **one per event ID**.

**Invariants**

- One run has one pin, one range and one code version.
- A chunk's output is assigned from its inputs and never added to its old value.
- Where one transaction is possible, data and checkpoint commit together. Where it is not, write idempotently, then mark.
- Running again yields the same rows and totals.

**Common error traps**

| Trap | Reality |
| --- | --- |
| "Duplicates were handled the first time" | Bronze still holds them |
| "Delivery is effectively once, so appending is fine" | The final write must itself tolerate replay |
| "Row counts match" | Amounts can still be wrong |
| "`updated_at` polling gave us the history" | It does not show hard deletes |
| "Upsert is the same as overwrite" | Upsert alone leaves rows that should disappear |
| "The checkpoint makes it idempotent" | The overwrite makes redoing safe; the checkpoint records what can be skipped |
