## Dual Writes, Outbox, and Change Data Capture

### Advance Organizer

**Where you are.** The previous unit made the *receiving* end safe: a sink can commit its result and its progress together. This unit fixes the *sending* end: how a change in your application's database reliably gets into Kafka at all.

**What you bring:**

- **Effectively-once sinks:** a consumer commits its result and its offset (or a processed event ID) in one transaction, so a redelivered event has no second effect.
- **Atomicity and the write-ahead log (WAL):** Postgres records changes in an append-only log before updating its table files, so after a crash a transaction is wholly there or wholly absent.
- **State is a fold over the log:** applying changes in order rebuilds the current state.
- **Data contracts:** producers and consumers agree on which fields an event has and how those fields may change.

**The problem.** An online shop saves an order in Postgres and must tell the shipping service through Kafka. Most days it works. Some day an order is saved, the customer is charged, and nothing ever ships. No error is waiting to explain why.

### Concrete-to-Abstract Model

#### A grounded case

```python
def place_order(order):
    db.execute("INSERT INTO orders (id, customer, total) VALUES (%s, %s, %s)", order)
    db.commit()                                 # write 1: Postgres

    for attempt in range(5):                    # "make it safe" with retries
        try:
            kafka.publish("order-events", order)  # write 2: Kafka
            return "ok"
        except TimeoutError:
            pass
    raise RuntimeError("could not publish")
```

> [!question] Entry Prediction  
> The machine loses power just after `db.commit()` returns and before `kafka.publish` runs. The service restarts a minute later. What happens to the event for this order?
>
> - A. The retry loop resumes and publishes it.
> - B. Postgres rolls the order back, because the function did not finish.
> - C. The order stays saved and the event is never published.

> [!check]- Answer & Why  
> **C.** The retry loop, its counter, and the `order` variable lived only in the process's memory, which is gone. Postgres cannot roll back, because the transaction already committed. Nothing durable says "this order still needs to be published", so no restarted process knows there is work to finish.

#### The crash window

```mermaid
sequenceDiagram
    participant S as Order service
    participant P as Postgres
    participant K as Kafka
    S->>P: INSERT order A17, then COMMIT
    P-->>S: committed
    Note over S: CRASH WINDOW - the plan to publish exists only in memory
    S--xK: publish OrderPlaced never happens
```

This is the **dual-write problem**: one logical change must be recorded in two systems that do not share a transaction. A failure between the two writes leaves them disagreeing.

Swapping the order only swaps the damage:

| Order of writes | Crash between them | Result |
| --- | --- | --- |
| Postgres, then Kafka | Order saved, no event | **Lost event:** nothing ships |
| Kafka, then Postgres | Event sent, no order | **Phantom event:** ships an order that does not exist |

#### It can break with no crash at all

Two requests change the delivery address of order A17 at nearly the same moment:

| Step | Request A: "Pier 4" | Request B: "Elm St" | Postgres holds | Topic holds, in order |
| --- | --- | --- | --- | --- |
| 1 | commit |  | Pier 4 | nothing |
| 2 |  | commit | Elm St | nothing |
| 3 |  | publish | Elm St | Elm St |
| 4 | publish |  | Elm St | Elm St, Pier 4 |

A consumer applying the topic in order ends at **Pier 4**. The database says **Elm St**. Every call succeeded, and the two systems now disagree until something else changes that order.

#### The repair: one write, then derive

If two writes cannot be made atomic, make only **one** write that matters, and derive the other from it.

A **transactional outbox** is an ordinary table in the same database. The service inserts the business row *and* a row describing the event in **one transaction**. A separate process, the **relay**, reads outbox rows and publishes them to Kafka.

**Change data capture (CDC) from the WAL** means reading the database's own log and turning each committed row change into an event. Postgres already writes that log for crash recovery. A CDC program can follow it the way a consumer follows a topic, remembering its position.

```mermaid
flowchart LR
    S["Order service"] -->|"one transaction"| T
    subgraph DB["Postgres"]
        T["orders row + outbox row"] -->|"recorded in"| W["WAL: the change log"]
    end
    T -->|"option 1: polling relay reads unsent rows"| R["Relay"]
    W -->|"option 2: CDC reads committed changes"| R
    R -->|"publish, may repeat"| K["Kafka: order-events"]
    K --> C["Shipping consumer"]
    C -->|"one transaction"| D["processed ID + shipment"]
```

**The invariant.** The outbox makes this true at every instant, crash or no crash:

$$
\text{business change committed} \iff \text{intent to publish committed}
$$

The relay then turns each intent into **one or more** published copies, provided that it keeps being restarted, Kafka eventually becomes reachable, and the intent is not deleted before it is published.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: repair `place_order`

**Step 1. Find the two writes.** `db.commit()` and `kafka.publish()` go to different systems. *Why this step:* any code with this shape has a crash window, however short.

**Step 2. Move the second write inside the first system.**

```sql
CREATE TABLE outbox (
  position     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  -- auto-numbered
  event_id     text NOT NULL UNIQUE,
  order_id     text NOT NULL,
  payload      jsonb NOT NULL,          -- the event body
  published_at timestamptz              -- NULL means not yet confirmed as sent
);

BEGIN;
INSERT INTO orders (id, customer, total) VALUES ('A17', 'mira', 40);
INSERT INTO outbox (event_id, order_id, payload)
VALUES ('e1', 'A17', '{"type": "OrderPlaced", "order_id": "A17", "total": 40}');
COMMIT;
```

*Why:* atomicity now covers both facts. The `event_id` is chosen **once, here**, and stored, so every later copy carries the same ID.

**Step 3. Publish first, mark second.**

```python
def relay_once():
    rows = db.query("""SELECT position, event_id, order_id, payload FROM outbox
                       WHERE published_at IS NULL ORDER BY position LIMIT 100""")
    for row in rows:
        # returns only after Kafka acknowledges, raises an error on failure
        kafka.publish("order-events", key=row["order_id"],
                      value=row["payload"], event_id=row["event_id"])
        db.execute("UPDATE outbox SET published_at = now() WHERE position = %s",
                   [row["position"]])
        db.commit()
```

*Why this order:* marking first would recreate the lost event. Publishing first risks only a repeat.

*Why `key=order_id`:* all events for one order go to one partition, which keeps their order. This also assumes **one** relay sending one row at a time and stopping at the first failure. For updates, change the `orders` row *before* inserting the outbox row. The row lock then makes two updates to the same order get outbox positions in commit order, which repairs the address race.

**Step 4. Make the consumer harmless to repeats.**

```python
with db.transaction():
    is_new = db.execute("""INSERT INTO processed_ids (event_id) VALUES (%s)
                           ON CONFLICT DO NOTHING""", [event_id]).rowcount == 1
    if is_new:
        db.execute("INSERT INTO shipments (order_id) VALUES (%s)", [order_id])
```

**Step 5. Re-run the crash-point matrix.**

| Relay or service dies... | Outbox row | In Kafka | On restart | Outcome |
| --- | --- | --- | --- | --- |
| before the order commits | absent | nothing | nothing to send | consistent: no order, no event |
| after commit, before publish | unmarked | nothing | publishes | delivered |
| after Kafka stores it, before the mark commits | unmarked | one copy | publishes again | **duplicate**, skipped by consumer |
| after the mark commits | marked | one copy | skips | done |

The outbox did not remove failure. It turned an **unrecoverable loss** into a **recoverable duplicate**.

#### Run it yourself

This uses SQLite as the database and a Python list as the topic. Save it as `outbox.py` and run `python outbox.py`.

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (id TEXT PRIMARY KEY);
CREATE TABLE outbox (event_id TEXT PRIMARY KEY, sent INTEGER DEFAULT 0);
""")
topic = []                                   # stands in for Kafka

with db:                                     # one transaction
    db.execute("INSERT INTO orders VALUES ('A17')")
    db.execute("INSERT INTO outbox (event_id) VALUES ('e1')")

def relay(crash_before_mark=False):
    for (event_id,) in db.execute("SELECT event_id FROM outbox WHERE sent = 0").fetchall():
        topic.append(event_id)               # publish, assume acknowledged
        if crash_before_mark:
            raise RuntimeError("relay died")
        with db:
            db.execute("UPDATE outbox SET sent = 1 WHERE event_id = ?", (event_id,))

try:
    relay(crash_before_mark=True)
except RuntimeError as error:
    print(error)
relay()                                      # the restarted relay
print(topic)
print(set(topic))                            # distinct events a deduplicating consumer acts on
```

Expected output:

```text
relay died
['e1', 'e1']
{'e1'}
```

The in-memory `set` only illustrates deduplication. A real consumer needs the processed-ID table from Step 4, because a set disappears in a crash.

#### Faded example 1: cancel an order

> [!question] Fill the three blanks
>
> 
>
```text
BEGIN
  UPDATE orders SET status = 'cancelled' WHERE id = 'A17'
  ____(1)____
COMMIT

relay:   ____(2)____   then   ____(3)____
```
>
> Also decide: should the relay generate the `event_id` when it publishes?

> [!check]- Answer & Why
>
> 1. `INSERT INTO outbox (event_id, order_id, payload) VALUES (...)`. It must be inside the same transaction, or you have two separate commits and a crash window again. It comes after the `UPDATE` so the row lock orders competing changes.
> 2. Publish and wait for Kafka's acknowledgement.
> 3. Mark the row published and commit. Reversing 2 and 3 can lose the event.
>
> **No**, the relay must not generate the ID. A republish would get a new ID, and the consumer would treat the duplicate as a new event. Create the ID in the business transaction and store it.

#### Three ways to feed Kafka

| Design | What gets published | Good fit | Cost |
| --- | --- | --- | --- |
| Polling relay on an outbox | Events you designed | Simple to build and inspect | Repeated queries on the database |
| CDC reading an outbox table | Events you designed | Avoids polling, follows commit order | A CDC system to operate |
| CDC on business tables | Raw row inserts, updates, deletes | Copying tables, or code you cannot change | Consumers depend on your column names |

With Postgres, CDC uses **logical decoding** (turning WAL records into row-level changes, enabled by `wal_level = logical`). A **replication slot** is the reader's bookmark kept inside Postgres. Debezium is a widely used open-source connector (a ready-made program linking a system to Kafka) that does this.

A CDC stream of full rows, keyed by primary key, is a **changelog** of the table. Log compaction keeps the latest value per key, and a delete can be followed by a **tombstone** so that the key is eventually removed. Do not compact a topic of distinct business actions if consumers need every one: compaction would discard earlier actions for the same order.

#### Misconception repair 1: "Retries make write-then-publish safe"

Retries help with a temporary Kafka error *while the process is alive*. They fail in these cases:

- **The process dies.** The retry loop dies with it.
- **The client retries the whole request.** If the client supplied ID `A17`, the insert now hits the primary key and may return before publishing. If the server creates IDs, you may get a second order.
- **Two requests interleave.** The address race has no error to retry.

A Kafka transaction does not close the gap either: it covers Kafka writes and offsets, **not your Postgres commit**.

#### Misconception repair 2: "CDC delivers each change exactly once"

A CDC connector publishes changes and saves its log position *afterwards*. Those are two steps, so there is a crash window between them.

> [!question] Faded example 2: trace a connector restart  
> The connector's saved position is 200. It publishes change 201 (A17 becomes `paid`) and change 202 (A17 becomes `cancelled`). It crashes before saving a new position, then restarts.
>
> 1. What does the topic partition contain?
> 2. A consumer blindly appends one ledger row per message. How many rows?
> 3. A status screen simply overwrites with each message. What can a user see?
> 4. What should the consumers use to recognize repeats?

> [!check]- Answer & Why
>
> 1. `201, 202, 201, 202`. The connector resumes after its last *saved* position, not its last *published* change.
> 2. Four rows, two of them wrong. Blind append is not idempotent.
> 3. After showing `cancelled`, the screen can show `paid` again until the second copy of 202 arrives. Repeats can temporarily move state backwards.
> 4. The change's log position (Postgres calls it the **LSN**, log sequence number), which is the same when the same WAL change is read again. With an outbox, use the stored `event_id`.

Some setups can commit a connector's records and its saved position in one Kafka transaction (Kafka Connect supports this for compatible source connectors). That is a configured guarantee for one hop, for consumers that read only committed data. It says nothing about what your consumer does with its own database. Unless you have verified the whole path, design for duplicates. Likewise, the idempotent producer's sequence numbers do not recognize an application-level resend by a restarted relay.

### Exit Check (Production & Transfer)

Answer all three before opening any key.

> [!question] Exit 1: explain the cause  
> A teammate proposes: "Commit to Postgres, publish with five retries, and turn on the idempotent producer. That is exactly-once." Name two failures that survive, and say why each survives.

> [!check]- Answer & Why  
> Any two of these:
>
> - **Crash after commit, before publish:** the event is lost, because no durable record says it is still owed.
> - **Concurrent requests:** commit order and publish order can differ, so consumers end with a different value from the database.
> - **Request retried after a crash:** it can create a second order, or hit the existing key and skip publishing.
>
> The idempotent producer only suppresses repeats of sends it is itself retrying. It cannot send a message that the program never asked it to send, and it cannot make a Postgres commit atomic with a Kafka write.

> [!question] Exit 2: design for a new system  
> A library's old application updates a `books` table in Postgres, and you **cannot change its code**. A search service with its own database must mirror each book's availability, including deletions. Messages may repeat.
>
> Choose how changes get into Kafka, choose the Kafka key, and write the rule the search service uses to apply a message. Test your rule on this delivery for book 9: position 50 (unavailable), 61 (available), 70 (deleted), then 61 again.

> [!check]- Answer & Why  
> **Capture:** CDC on the `books` table. An application-written outbox needs a code change. Reading the WAL does not.
>
> **Key:** `book_id`, so all changes to one book share a partition and stay ordered.
>
> **Apply rule:** store the last applied log position with each book, and apply a message only if its position is greater.
>
> 
>
```sql
INSERT INTO search_books (book_id, available, deleted, source_pos)
VALUES (%s, %s, %s, %s)
ON CONFLICT (book_id) DO UPDATE
SET available = EXCLUDED.available,
    deleted = EXCLUDED.deleted,
    source_pos = EXCLUDED.source_pos
WHERE EXCLUDED.source_pos > search_books.source_pos;
```
>
> **Trace:** 50 inserts, 61 updates, 70 sets `deleted = true`, and the repeated 61 is rejected because 61 < 70.
>
> **Why keep the deleted row:** if you physically remove it, the stored position goes too. The repeated 61 then finds no conflict and brings the book back. Position comparison assumes one continuous source log. Moving or rebuilding the source database needs a planned resynchronization.
>
> A new CDC reader also needs an initial **snapshot** (a copy of the current rows), because old WAL is removed over time.

> [!question] Exit 3: predict the production failure  
> The CDC connector is stopped on Friday evening. The application keeps writing all weekend. Its replication slot still exists. What happens inside Postgres, and what is the trade-off if you cap it?

> [!check]- Answer & Why  
> The slot tells Postgres that the reader still needs WAL from its saved position, so Postgres **keeps that WAL**. Disk use grows with every write and can fill the disk, stopping the database that the connector was only observing.
>
> A cap (`max_slot_wal_keep_size`) protects the disk, but once the slot needs WAL that has been removed, it becomes unusable. You then have to create a new slot and resynchronize, usually with a fresh snapshot. Monitor retained WAL, and remove slots that are permanently abandoned.

### Retention Anchors

**Core primitives**

- **Dual-write problem:** two systems, no shared transaction, so they can disagree.
- **Transactional outbox:** business row and event row commit together, and a relay publishes later.
- **CDC from the WAL:** committed row changes are read from the database's log.

**Causal edges**

- Intent held only in memory → crash → lost event.
- Intent committed with the data → restart can find it → eventual publish.
- Publish, then save progress → crash in between → duplicate.
- Stable event ID or log position → consumer recognizes the repeat → one effect.

**Boundary conditions**

- An outbox or CDC relay is **at-least-once** unless a stronger guarantee is configured and verified. Consumers still need deduplication or idempotent writes.
- Downstream systems are updated *after* the commit, so for a while they can show older data.
- Ordering holds within a partition, not across partitions. Parallel relays need extra care to keep each key in order.
- Do not poll with "position greater than the last one I saw". A transaction holding position 7 can commit after position 8, and that relay would skip 7 forever. Filtering on unpublished rows avoids this.
- Delete outbox rows only after they are safely handed off (for CDC, the insert is already in the WAL). Keep processed IDs for as long as a repeat can still arrive.
