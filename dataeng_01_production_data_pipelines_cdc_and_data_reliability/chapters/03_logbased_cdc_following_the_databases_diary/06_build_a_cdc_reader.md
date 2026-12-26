## Build a CDC Reader

### Advance Organizer

**The incident.** A shop's revenue dashboard is three orders short. The pipeline logs show that its reader crashed at 02:14. Orders 501, 502 and 503 exist in the shop database but not in the warehouse, and restarting the reader does not bring them back. The reader had told the database "got them" before it saved them.

**Goal.** You will write a program that receives changes from the database log, saves each one unaltered, and only then tells the database it may move on.

**Use this procedure when** you need every insert, update and delete from a transactional database, including hard deletes, which polling `updated_at` does not see.

**Refreshers**

- **Change event** (ch03.it04): one message describing one row change, including the operation, the row values and a source position.
- **Replication slot** (ch03.it05): the server's bookmark for one consumer. The server keeps the log needed beyond the *confirmed position*.
- **Data and progress** (ch02.it07): never record progress for data that might not be saved.
- **Python and databases** (ch00.it07): pass values as query parameters, separately from the SQL text.

**Tools assumed here:** PostgreSQL as the source and the sink, the `wal2json` plugin (turns log entries into readable JSON text) and the Python library `psycopg2`.

> [!question] Entry Prediction  
> Two readers process order 501, and each crashes between its two steps.
>
| Reader | Step 1 | 💥 | Step 2 |
| --- | --- | --- | --- |
| A | tell the server "501 received" | crash | save 501 |
| B | save 501 | crash | tell the server "501 received" |
>
> After restart, what does each warehouse contain? Are the two orderings equally safe?

> [!check]- Answer & Why  
> **A can lose order 501 for good.** If the message reached the server, the server believes 501 is handled. It will not send it again, and it is free to discard that part of the log.
>
> **B receives 501 again**, because the server never heard that it was handled. A plain `INSERT` would now create a second copy and inflate revenue. A unique key makes the second copy harmless.
>
> The orderings are not equally safe. B's problem (a duplicate) can be repaired by the sink. A's problem (a missing change) cannot be repaired from the stream.

---

### Conceptual Why + Worked Example

#### Idea 1: the replication stream consumption loop

A **replication stream** is an open connection over which the server pushes decoded changes to you, one message after another. A **consumption loop** is the program that repeats four steps for as long as it runs:

1. **Receive** the next message.
2. **Store** it in the sink.
3. **Commit**, so it survives a crash.
4. **Acknowledge**: report to the server, "I have safely stored up to this position."

#### Idea 2: persist, then acknowledge

To **persist** means to save somewhere that survives a crash. An acknowledgement gives the server permission to forget, so it must come after persisting.

```mermaid
sequenceDiagram
    participant S as Source database and slot
    participant R as Reader
    participant T as Raw table in the sink
    S->>R: change for order 501
    R->>T: INSERT, skip if already there
    R->>T: COMMIT
    T-->>R: commit succeeded
    R->>S: confirm position of 501
    Note over S: Only now may the server move its bookmark
```

In ch02.it07 you committed data and progress **in one transaction**. Here the data lives in the sink and the slot's bookmark lives on the source server, so one ordinary transaction cannot cover both. You order them instead: **data first, progress second**.

The invariant (the rule that must always hold) is:

> **Everything the server has been told it may forget is already stored in the sink.**

This ordering does not give exactly-once delivery. You get at-least-once delivery, so the sink must be idempotent. PostgreSQL's documentation says a slot's position is saved only at periodic checkpoints, so after a crash, recent changes may be sent again. Avoiding harm from repeats is the client's responsibility. At-least-once delivery plus an idempotent sink gives **effectively-once** results. [postgresql](https://postgresql.org/docs/16/logicaldecoding-explanation.html)[postgresql](https://postgresql.org/docs/10/logicaldecoding-explanation.html)

#### Idea 3: the raw change table

A **raw change table** is an append-only table holding each event exactly as it arrived. The reader adds rows and never updates or deletes them.

```sql
-- Run in the SINK database
CREATE TABLE raw_changes (
    arrival_no   bigint GENERATED ALWAYS AS IDENTITY,  -- order of insertion here
    event_id     text PRIMARY KEY,                     -- rejects repeats
    slot_name    text NOT NULL,
    source_lsn   pg_lsn NOT NULL,                      -- position in the source log
    payload      text NOT NULL,                        -- the original message
    received_at  timestamptz NOT NULL DEFAULT now()    -- processing time
);
```

#### Why not clean the data on the way in?

It is tempting to keep only the fields you need. Suppose a reader saves just `id` and `total`. Later the shop adds a `currency` column, and an order for 2500 yen arrives.

| Check | Result |
| --- | --- |
| Reader raises an error? | No, it ignores the unknown field |
| Source and sink row counts match? | Yes |
| Revenue correct? | **No**, 2500 yen is summed as 2500 dollars |

A row-count check counts rows. It cannot tell whether their *meaning* survived. Because the reader already acknowledged these events, the stream will not supply the missing currency later. Reading today's source rows cannot recover past values that have since been updated or deleted.

With originals kept, you fix the cleaning code and rebuild the cleaned tables from `raw_changes`. The same input and the same code give the same result.

The column is `text` on purpose. PostgreSQL's `jsonb` type reorders keys and discards formatting, so it does not preserve the original message. Storing text also means the reader never parses the event, so a new source column cannot crash it.

#### Worked example: the complete reader

**Source setup, done once.** Set `wal_level = logical` and restart the server. Give the reader's account replication permission. Then create the slot:

```sql
SELECT pg_create_logical_replication_slot('shop_raw_slot', 'wal2json');
```

**The reader.** [Unverified] I checked this listing against documentation and have not run it, so try it on a throwaway database first.

```python
import hashlib
import select

import psycopg2
import psycopg2.extras

SLOT = "shop_raw_slot"

INSERT_RAW = """
    INSERT INTO raw_changes (event_id, slot_name, source_lsn, payload)
    VALUES (%s, %s, %s, %s)
    ON CONFLICT (event_id) DO NOTHING
"""

def lsn_text(lsn):
    # The library gives a whole number; PostgreSQL writes positions as X/Y
    return f"{lsn >> 32:X}/{lsn & 0xFFFFFFFF:X}"

def make_event_id(lsn, payload):
    key = f"{SLOT}|{lsn}|{payload}"
    return hashlib.sha256(key.encode("utf-8")).hexdigest()

def store(sink, msg):
    lsn = lsn_text(msg.data_start)          # this change's log position
    event_id = make_event_id(lsn, msg.payload)
    with sink:                              # COMMIT on success, ROLLBACK on error
        with sink.cursor() as cur:
            cur.execute(INSERT_RAW, (event_id, SLOT, lsn, msg.payload))

def run():
    source = psycopg2.connect(
        "dbname=shop user=cdc_reader",
        connection_factory=psycopg2.extras.LogicalReplicationConnection,
    )
    sink = psycopg2.connect("dbname=warehouse user=loader")
    stream = source.cursor()
    stream.start_replication(
        slot_name=SLOT,
        decode=True,                        # give payload as str, not bytes
        status_interval=10,                 # report to server every 10 s
        options={
            "format-version": "2",          # one JSON object per row change
            "include-transaction": "false", # row changes only
            "add-tables": "public.orders",  # captured table set
        },
    )
    while True:
        msg = stream.read_message()         # None if nothing is waiting
        if msg is None:
            select.select([stream], [], [], 1.0)  # wait for data, at most 1 s
            continue
        store(sink, msg)                                # 1. persist
        stream.send_feedback(flush_lsn=msg.data_start)  # 2. acknowledge

if __name__ == "__main__":
    run()
```

#### Why each decision

| Line | Reason |
| --- | --- |
| `ON CONFLICT ... DO NOTHING` | A repeated event changes nothing |
| `event_id` built from slot, position and payload | A repeat produces the same ID. A random ID would not |
| `with sink:` finishes before `send_feedback` | The commit happens before the acknowledgement |
| No `try/except` around `store` | A failure must stop the loop, so nothing later gets acknowledged |
| `select` | Waits without spinning the processor |

`send_feedback` records the position, and the library sends feedback automatically while you keep calling `read_message()`, at the interval you set. A recently stored change may therefore still be unconfirmed when you crash, which is another source of repeats. [docs.pgedge.com](https://docs.pgedge.com/psycopg2/v2-9-10/extras)

A delete message carries the row's key and no new values:

```json
{"action":"D","schema":"public","table":"orders",
 "identity":[{"name":"id","type":"integer","value":502}]}
```

The reader stores it like any other event.

#### Crash-point analysis with real positions

Orders 501, 502 and 503 are inserted by three separate transactions. Their row changes sit at positions `0/100`, `0/140` and `0/180`. The reader stores and confirms 501, commits 502, and crashes **before** confirming 502.

| Moment | Raw table holds | Server's confirmed position |
| --- | --- | --- |
| At the crash | 501, 502 | at most `0/100` |
| Server resends | may include 501, 502, 503 |  |
| After recovery | 501, 502, 503, once each | reaches `0/180` |

Why might 501 come back although it was confirmed? A transaction's commit is logged *after* its row changes. Confirming `0/100` covers the row change but not yet that transaction's commit, so the server can resend it. The unique key makes this cost nothing but a little work.

---

### Faded Example

You are building a reader for the `customers` table with its own slot, `crm_raw_slot`. Fill in blanks **A** to **D**.

```python
SLOT = "crm_raw_slot"

INSERT_RAW = """
    INSERT INTO raw_changes (event_id, slot_name, source_lsn, payload)
    VALUES (%s, %s, %s, %s)
    ON CONFLICT ______A______
"""

def make_event_id(lsn, payload):
    key = ______B______
    return hashlib.sha256(key.encode("utf-8")).hexdigest()

# options={..., "add-tables": "______C______"}

# inside the loop, once msg is not None:
______D______   # two lines, in order
```

> [!question] Fill the blanks  
> For each blank, also say what breaks if you get it wrong.

> [!check]- Answer & Why  
> **A:** `(event_id) DO NOTHING`. Without it, the first repeat raises a unique-key error. The reader stops, restarts, receives the same repeat and stops again. `DO UPDATE` would overwrite an original in a table that is meant to be append-only.
>
> **B:** `f"{SLOT}|{lsn}|{payload}"`. Including the time of receipt or a random number would give each repeat a new ID, and duplicates would get in.
>
> **C:** `public.customers`. If you omit the option, `wal2json` sends changes from all tables, so unrelated data lands in this feed.
>
> **D:**
>
> 
>
```python
store(sink, msg)
stream.send_feedback(flush_lsn=msg.data_start)
```
>
> Reversed, a crash or failed insert after the server hears the acknowledgement can lose the change permanently.

---

### Boundary Conditions & Failure Modes

#### When "stored" is not really stored

The procedure depends on `COMMIT` meaning "safe on disk". If the sink runs with `synchronous_commit = off`, or `raw_changes` is created as an `UNLOGGED` table, a sink crash can lose rows you already acknowledged.

#### Catch-and-continue

An acknowledgement is **cumulative**: it means "everything up to here". If change 502 fails, you skip it, and you then confirm 503, you may have told the server to forget 502 as well. Stop on failure. A supervisor (a tool that restarts crashed programs) can start the reader again.

#### Other traps

| Situation | What goes wrong | Response |
| --- | --- | --- |
| A bulk load writes several rows in one log record | Several messages can share a position, so an ID made from position alone drops rows | Include the payload in the ID; a primary key keeps the rows distinct |
| You change plugin options between runs | The same change may produce different text and therefore a new ID | Treat options as fixed; expect possible duplicates if you change them |
| `raw_changes` is in the source database and captured | Each insert creates a new change, in an endless loop | Exclude it from the captured table set |
| The reader is down for days | The slot holds back the log and the source disk fills | Alert on slot lag (how far the confirmed position trails the log) |
| The table's rows existed before the slot | The stream does not contain them | This reader covers changes only |

#### Batching: the library can acknowledge for you

Committing once per change is the simplest safe design, but it is slow under heavy load. Collecting many messages before committing is faster and needs extra care.

`psycopg2` can advance the confirmed position by itself when the server sends a **keepalive** (a small "still there?" message). Its source does so when your last confirmed position is not below that of the last message received. [github](https://github.com/psycopg/psycopg2/blob/master/psycopg/pqpath.c)

[Inference] Positions of row changes do not always rise from one delivered transaction to the next, because delivery follows commit order. So a message still waiting in your batch can sit *below* a position you already confirmed, and the library could then move past it. A guard is to store and commit the batch **before reading again** whenever a new message's position is not above your last confirmed one.

#### Where schema checks belong

A new, renamed or dropped column passes into `raw_changes` untouched. The code that reads raw events and builds cleaned tables should check the shape and fail loudly. Capture keeps running while you repair that code.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: review a teammate's reader
>
> 
>
```python
while True:
    msg = stream.read_message()
    if msg is None:
        continue
    try:
        event = json.loads(msg.payload)
        row = {c["name"]: c["value"] for c in event["columns"]}
        cur.execute("INSERT INTO orders_clean (id, total) VALUES (%s, %s)",
                    (row["id"], row["total"]))
        stream.send_feedback(flush_lsn=msg.data_start)
        sink.commit()
    except Exception as e:
        print(e)
```
>
> `orders_clean` has no unique key.
>
> 1. Find the defects and state the business effect of each.
> 2. In your corrected reader, one transaction produces changes X, Y and Z. It crashes after committing Y but before confirming Y. X was already confirmed. How many rows for this transaction are in `raw_changes` after recovery?

> [!check]- Answer & Why  
> **1. Defects**
>
| Defect | Effect |
| --- | --- |
| Acknowledges before commit | A crash between them can lose orders, so revenue is too low |
| A delete has no `columns` field, and the error is swallowed | A later acknowledgement passes the delete, leaving a deleted order in revenue |
| No raw original | Lost fields cannot be rebuilt |
| No unique key or conflict rule | Repeats inflate revenue |
| `continue` without waiting | The loop spins and wastes processor time |
>
> A further hazard: after a failed SQL statement, the sink transaction stays unusable until it is rolled back, and this code never rolls back. Every later insert then fails.
>
> The fix is the worked loop: wait with `select`, call `store` (original text, stable ID, commit), then `send_feedback`, and let errors stop the program. Deletes belong in the later cleaning step.
>
> **2. Three rows.** X's position was confirmed, but the transaction's commit was not covered, so the server resends the transaction. X and Y are skipped by their IDs, and Z is inserted.

> [!question] Problem 2: transfer to a new sink  
> Your sink is now a folder of files. For speed, each file holds up to 500 changes. Design the order of steps so that a power cut cannot lose an acknowledged change. How do you deal with repeats, given that a file cannot enforce a unique key?

> [!check]- Answer & Why
>
> 1. Write the batch to a temporary file, one record per line, each carrying `event_id`, position and original payload.
> 2. Force the bytes to disk (`flush()`, then `os.fsync()`). Writing alone may leave them only in memory.
> 3. Rename the temporary file to its final name. This is an atomic publish, so readers see the whole file or none of it.
> 4. Force the folder's listing to disk too (on Linux, `fsync` the folder), so the new name survives.
> 5. **Only then** acknowledge the last position in the file.
>
> **Repeats:** after a crash, batches may be cut differently, so the same event can appear in two files. Whatever reads the files must remove duplicates by `event_id`. Matching file names would not be enough.
>
> **Batching with `psycopg2`:** also apply the guard above. Publish and acknowledge before reading again if a new message's position is not above the last confirmed one.
>
> The sink changed, but the invariant did not: **durable first, acknowledge second.**

---

### Retention Anchors

**Decision triggers**

- Writing `send_feedback`? Ask: "Is everything this covers already durable?"
- Designing the ingest table? Keep the original message, append only.
- Choosing an event ID? Ask: "Will a repeat produce the same value?"

**Invariants**

- Persist → commit → acknowledge.
- An acknowledgement is permission for the server to forget.
- At-least-once delivery + idempotent sink = effectively-once result.

**Error traps**

- "Received" is not "stored".
- Skipping a failed change and confirming a later one can erase it.
- Matching row counts do not prove matching meaning.
- Cleaning before storing throws away your ability to rebuild.

**Next:** your raw table records *what happened*. The next unit turns those events into current table state, transactionally and idempotently.
