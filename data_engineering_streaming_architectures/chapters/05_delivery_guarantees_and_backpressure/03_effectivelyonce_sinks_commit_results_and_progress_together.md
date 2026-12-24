## Effectively-Once Sinks: Commit Results and Progress Together

### Advance Organizer

**Goal.** Build a consumer whose Postgres totals stay exactly right even when it crashes and reads the same message again.

**What you already have:**

- **At-least-once** delivery never intentionally drops a message, but it may hand you the same one again.
- An **idempotent** operation leaves the same result whether you run it once or many times.
- **Upsert by key** that *replaces* a value is idempotent, but an upsert that *adds* to a value is not.
- **Atomicity**, supported by the write-ahead log (WAL), means that after a crash, all of a transaction's changes survive or none of them do.

**Two terms used throughout:**

- A **sink** is the destination where a pipeline writes its results. Here it is Postgres.
- An **offset** is a message's position number in one topic partition. A saved offset holds the **next** position to read, so after finishing offset 1 you save 2.

**When this procedure applies:** your results live in a database with transactions, and you can save your reading progress in that same database.

---

> [!question] Entry Prediction  
> One partition holds three deposits:
>
| Offset | Event ID | Account | Amount |
| --- | --- | --- | --- |
| 0 | e1 | ana | 50 |
| 1 | e2 | ana | 20 |
| 2 | e3 | ben | 30 |
>
> A consumer handles each message in two steps: (1) add the amount in Postgres and `COMMIT`, then (2) commit the offset to Kafka.
>
> It crashes between steps 1 and 2 while handling offset 1, then restarts. What is ana's final total? What if you swap the two steps?

> [!check]- Answer & Why  
> **Database first: ana = 90, but the correct value is 70.** Postgres kept the +20, but Kafka still says "next is 1". The consumer reads offset 1 again and adds 20 again.
>
> **Offset first: ana = 50.** Kafka says "next is 2", but Postgres never got the +20. The restart skips it.
>
> Swapping the order only changes which error you get: a duplicate or a loss.

### Conceptual Why + Worked Example

#### Why the naive version fails

The consumer must remember two facts:

1. **The result:** ana's total.
2. **The progress:** which messages that total already includes.

If these facts are committed separately, a crash can leave one updated and the other stale.

> [!warning] Misconception: "Commit the database, then commit the Kafka offset, and that is one atomic step"  
> These are two requests to two independent systems. The Postgres transaction cannot undo or include the Kafka commit. Writing the two lines next to each other in code does not join them.

The fix is **offsets stored in the sink transaction**: save the progress as a row in Postgres, and change it in the same transaction as the total. One `COMMIT` then decides both facts.

(svg_diagram: two commits compared with one commit)

```mermaid
flowchart TB
    subgraph A["Two commits: a crash can land between them"]
        direction LR
        a1["Postgres COMMIT<br/>total + 20"] --> gap(("crash<br/>here")) --> a2["Kafka offset commit<br/>next = 2"]
    end
    subgraph B["One commit: results and progress move together"]
        direction LR
        b0["BEGIN"] --> b1["progress: next = 2"] --> b2["total + 20"] --> b3["COMMIT<br/>both or neither"]
    end
```

#### Worked Example A: the consumer, step by step

**Step 1. Create a table for results and a table for progress.**

```sql
CREATE TABLE account_total (
  account_id text PRIMARY KEY,
  total      bigint NOT NULL
);

CREATE TABLE consumer_progress (
  consumer_group text,
  topic          text,
  partition_no   int,
  next_offset    bigint NOT NULL,
  PRIMARY KEY (consumer_group, topic, partition_no)
);
```

There is one progress row per group, topic and partition, because each partition has its own offsets.

**Step 2. Write the consumer.** This uses the `psycopg` (version 3) and `confluent-kafka` Python libraries. Read it for the order of actions; you do not need to memorize the syntax.

Some new syntax first:

- `poll` asks Kafka for the next message.
- `on_assign` is a function the Kafka library calls when this consumer is given partitions.
- `ON CONFLICT` says what to do if the key already exists, and `EXCLUDED` means the row you tried to insert.
- `rowcount` is the number of rows a statement changed.

```python
import json
import psycopg
from confluent_kafka import Consumer

db = psycopg.connect("dbname=shop", autocommit=True)   # [1]

consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "balances",
    "enable.auto.commit": False,                       # [2]
    "auto.offset.reset": "earliest",                   # [3]
})

def on_assign(consumer, partitions):
    for p in partitions:
        key = (p.topic, p.partition)
        with db.transaction():
            db.execute("""INSERT INTO consumer_progress
                          VALUES ('balances', %s, %s, 0)
                          ON CONFLICT DO NOTHING""", key)
            row = db.execute("""SELECT next_offset FROM consumer_progress
                          WHERE consumer_group = 'balances'
                            AND topic = %s AND partition_no = %s""", key).fetchone()
        p.offset = row[0]                              # [4]
    consumer.assign(partitions)

consumer.subscribe(["payments"], on_assign=on_assign)

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        raise RuntimeError(msg.error())
    event = json.loads(msg.value())

    with db.transaction():                             # [5] BEGIN
        cur = db.execute("""UPDATE consumer_progress SET next_offset = %s
                 WHERE consumer_group = 'balances'
                   AND topic = %s AND partition_no = %s
                   AND next_offset <= %s""",           # [6]
                 (msg.offset() + 1, msg.topic(), msg.partition(), msg.offset()))
        if cur.rowcount == 1:                          # [7]
            db.execute("""INSERT INTO account_total VALUES (%s, %s)
                     ON CONFLICT (account_id) DO UPDATE
                     SET total = account_total.total + EXCLUDED.total""",
                     (event["account"], event["amount"]))
    # leaving the "with" block normally = COMMIT       # [8]
```

| Mark | Why this step is there |
| --- | --- |
| [1] | With `autocommit=True`, each `db.transaction()` block here is a real `BEGIN` ... `COMMIT`. |
| [2] | Kafka must not advance its own saved position behind your back. |
| [3] | If the requested offset is not available in Kafka, start at the oldest retained message. The default jumps to the newest. |
| [4] | On start or rebalance, **Postgres**, not Kafka, says where to read from. |
| [5] | Everything inside the block succeeds or fails together. |
| [6] | This is a compare-and-swap: advance only if this message is not already counted. `<=` rather than `=` allows for gaps in offsets, such as those left by compaction. |
| [7] | Adding is not idempotent, so add only when the guard in [6] succeeded. |
| [8] | The single moment at which both the total and the progress become permanent. |

#### Step 3. Trace every crash point

Before offset 1, Postgres holds `ana = 50, next = 1`.

| Crash point while handling offset 1 | Postgres after recovery | Restart reads | Final ana |
| --- | --- | --- | --- |
| A. Before `BEGIN` | 50, next 1 | 1 | **70** |
| B. After the progress update, before the total | 50, next 1 (rolled back) | 1 | **70** |
| C. After both updates, before `COMMIT` | 50, next 1 (rolled back) | 1 | **70** |
| D. After `COMMIT` succeeds, before Python hears back | 70, next 2 | 2 | **70** |

Case D is a timeout-ambiguity situation: the consumer does not know whether the commit worked. It does not need to guess, because on restart it asks the database.

At every committed moment, one rule holds. If $n$ is the saved `next_offset`, then for each account $a$:

$$
\text{total}(a) = \text{sum of the amounts for } a \text{ at all offsets below } n
$$

This is the **effectively-once effect**: a message may be read and processed more than once, but the committed result is as if it had been applied once.

(svg_diagram: redelivery after a crash)

```mermaid
sequenceDiagram
    participant K as Kafka partition 0
    participant C as Consumer
    participant P as Postgres
    K->>C: offset 1 (ana +20)
    C->>P: BEGIN, set next = 2, add 20
    Note over C: crash before COMMIT
    Note over P: rollback leaves ana 50, next 1
    C->>P: after restart, what is next?
    P-->>C: 1
    K->>C: offset 1 again
    C->>P: BEGIN, set next = 2, add 20, COMMIT
    Note over P: ana 70, next 2
```

> [!warning] Misconception: "Exactly-once means each message crosses the network only once"  
> In the diagram, offset 1 is sent **twice**. The guarantee is about the effect stored in the sink, not about network traffic. Many tools say "exactly-once" for this, so always ask: *exactly once in which stored result?*

#### Step 4. Run the crash yourself

This version needs only Python. SQLite, a small database included with Python, stands in for Postgres, and a list stands in for the partition. Save it as `sink.py`.

```python
import os, sqlite3, sys

LOG = [("ana", 50), ("ana", 20), ("ben", 30)]   # list position = offset

db = sqlite3.connect("sink.db", isolation_level=None)  # we write BEGIN/COMMIT
db.execute("CREATE TABLE IF NOT EXISTS total (account TEXT PRIMARY KEY, amount INTEGER)")
db.execute("CREATE TABLE IF NOT EXISTS progress (id INTEGER PRIMARY KEY, next_offset INTEGER)")
db.execute("INSERT OR IGNORE INTO progress VALUES (1, 0)")

crash = sys.argv[1] if len(sys.argv) > 1 else ""

def die_if(point, offset):
    if crash == point and offset == 1:
        print("CRASH", point, flush=True)
        os._exit(1)                             # kill the process, no cleanup

start = db.execute("SELECT next_offset FROM progress").fetchone()[0]
print("start at offset", start)

for offset in range(start, len(LOG)):
    account, amount = LOG[offset]
    db.execute("BEGIN")
    db.execute("UPDATE progress SET next_offset = ?", (offset + 1,))
    die_if("middle", offset)
    db.execute("INSERT INTO total VALUES (?, ?) ON CONFLICT(account) "
               "DO UPDATE SET amount = amount + excluded.amount", (account, amount))
    die_if("before_commit", offset)
    db.execute("COMMIT")
    die_if("after_commit", offset)

print(db.execute("SELECT account, amount FROM total ORDER BY account").fetchall())
```

This single-consumer demo leaves out the guard from mark [6].

```bash
rm -f sink.db
python3 sink.py before_commit    # start at offset 0, then CRASH before_commit
python3 sink.py                  # start at offset 1, then [('ana', 70), ('ben', 30)]
```

Repeat with `middle` and `after_commit`, removing `sink.db` each time. The totals should match; after `after_commit`, the restart begins at offset 2.

#### Worked Example B: the same event at two offsets

Suppose the producing application sends event `e2` again, outside the scope of Kafka's producer sequence numbers. The log now holds `e2` at offset 1 **and** offset 2.

The saved offset cannot catch this, because offset 2 is a new position. Ana would get 90.

A **processed-ID table** records which *events* have been applied:

```sql
CREATE TABLE processed_event (
  consumer_group text,
  event_id       text,
  PRIMARY KEY (consumer_group, event_id)
);
```

Inside the same transaction as the total, insert the ID first. Apply the amount only if the insert added a row.

| Offset | Event | Rows added by ID insert | Action | ana |
| --- | --- | --- | --- | --- |
| 0 | e1 | 1 | add 50 | 50 |
| 1 | e2 | 1 | add 20 | 70 |
| 2 | e2 | 0 (ID exists) | skip | **70** |

With this design you may keep progress in Kafka, provided you commit it **after** the database commit. A crash between the two causes a redelivery, and the ID table absorbs it.

| Question | Offset stored in sink | Processed-ID table |
| --- | --- | --- |
| What it remembers | One number per partition | One row per event |
| Same record read again | Caught | Caught |
| Same event written twice to the log | **Missed** | Caught, if both copies have the same ID |
| Storage | Stays small | Grows with events |

### Faded Example

A warehouse consumer changes stock levels. The mug stock starts at **10**.

| Offset | Event ID | Change in mugs |
| --- | --- | --- |
| 0 | s-7 | -2 |
| 1 | s-8 | -1 |
| 2 | s-7 (sent again) | -2 |

> [!question] Fill the four code blanks and the trace
>
> 
>
```python
with db.__(1)__():
    cur = db.execute(
        "INSERT INTO processed_event VALUES ('stock', %s) ON CONFLICT DO NOTHING",
        (__(2)__,))
    if cur.rowcount == __(3)__:
        db.execute("UPDATE stock SET units = units + %s WHERE sku = %s",
                   (event["qty"], event["sku"]))
__(4)__   # tell Kafka this message is done
```
>
> (`sku` is the product code.)
>
> The consumer crashes at offset 1, after the database commit but before line (4).
>
> - Stock in Postgres right after the crash: ____
> - Offset where the restart begins: ____
> - What happens to offsets 1 and 2: ____
> - Final stock: ____

> [!check]- Answer & Why
>
> 1. `transaction`: the ID and the stock change must commit together.
> 2. `event["event_id"]`: the ID must come from the message and stay the same on every copy. `msg.offset()` would miss the copy at offset 2.
> 3. `1`: one inserted row means this event is new.
> 4. `consumer.commit(message=msg, asynchronous=False)`, **outside and after** the block. It saves this message's offset + 1 and waits for Kafka's reply.
>
> **Trace:** stock is **7** after the crash. Kafka still says **1**, saved after offset 0. Offset 1 is redelivered, its ID insert adds 0 rows, and it is skipped. Offset 2 is skipped for the same reason. Final stock is **7**.
>
> If (4) came *before* the database commit, a crash between them could lose a stock change.

### Boundary Conditions & Failure Modes

**1. Outside side effects cannot join the transaction.** Suppose the consumer also sends a receipt email. `ROLLBACK` cannot unsend it.

| Order | Crash between the two | Result |
| --- | --- | --- |
| Send, then `COMMIT` | Message is redelivered | Email may be sent twice |
| `COMMIT`, then send | Progress says the message is done | Email may never be sent |

Placing the send call inside the `with` block does not help. If the email service accepts an **idempotency key** (your stable event ID, which it uses to ignore repeats), retries become safe within that service's deduplication scope. Your database transaction alone cannot promise this.

**2. Same database is not enough; it must be the same transaction.** Two `COMMIT`s leave a crash point between them, even when both go to Postgres.

**3. Do not skip past a failed transaction.** If you catch an error for offset 1 and continue to offset 2, the guard accepts 2 and saves `next = 3`. Offset 1 is silently lost. Let the process stop, as the code above does, or move the reader back to offset 1 before continuing.

**4. An old consumer may still be running after a rebalance.** Old and new consumers can both hold offset 1. Postgres makes the second update of the progress row wait for the first transaction to end. If the first commits, the second rechecks `next_offset <= 1`, finds `next = 2`, and changes 0 rows. This is why the guard is inside the `UPDATE`.

**5. Deleting old IDs limits the guarantee.** If you keep IDs for 7 days, a copy arriving on day 8 is applied again. Choose a period longer than the oldest duplicate or replay you expect.

**6. The input must still exist.** If the consumer is down so long that retention removes unread messages, no sink design can recover them from that topic. With `earliest`, the consumer may move forward without stopping, so check for this gap.

**7. Changing an existing consumer needs a correct starting row.** If the totals already include offsets below 5,000, set `next_offset = 5000` before starting. A starting value of 0 would count retained messages again.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: debug a loyalty-points consumer  
> Postgres holds `balance = 100` and `next_offset = 4`. Offset 4 adds 10 points.
>
> 
>
```python
with db.transaction():
    add_points(db, event)          # balance = balance + amount
with db.transaction():
    save_progress(db, msg)         # next_offset = msg.offset() + 1
```
>
> On restart, the consumer reads from the saved `next_offset`.
>
> 1. Name the harmful crash point and give the final balance.
> 2. Write the corrected steps, including the condition in the progress `UPDATE`.
> 3. Make your own crash table for the corrected version: at least three crash points, each with the saved state, restart offset and final balance.

> [!check]- Answer & Why  
> **1.** A crash after the first commit and before the second leaves `balance = 110, next = 4`. Offset 4 is applied again, giving **120** instead of 110.
>
> **2.** Use one transaction:
>
> - `BEGIN`
> - `UPDATE consumer_progress SET next_offset = 5 WHERE ... AND next_offset <= 4`
> - If one row changed, add 10 to the balance.
> - `COMMIT`
>
> The `WHERE ...` must select this group, topic and partition.
>
> **3.**
>
| Crash point | Saved state | Restart | Final |
| --- | --- | --- | --- |
| After progress update, before points | 100, next 4 | 4 | 110 |
| After points, before `COMMIT` | 100, next 4 | 4 | 110 |
| After `COMMIT` | 110, next 5 | 5 | 110 |
>
> No row shows `110, next 4`, because the two values can no longer be committed separately.

> [!question] Transfer: a file loader with no Kafka  
> A nightly job reads a sales file, appends its rows to a Postgres table, commits, and then moves the file to a `done/` folder. A crash before the move makes the next run load the file again.
>
> 1. Redesign the job so each file's rows are loaded effectively once. State what you assume about the files.
> 2. The job also posts a chat message saying "file loaded". Does your design guarantee exactly one post?

> [!check]- Answer & Why  
> **1.** Create a `processed_file` table with a primary key on a stable file ID. In **one** transaction, insert the ID and, only if that added a row, append the file's rows. After the commit, move the file.
>
> If the move fails, the next run sees the ID, skips the load and retries the move. The folder is now housekeeping; the database is the authority on what was loaded.
>
> Assumption: a file with a given ID never changes (an immutable input slice). A corrected file needs a deliberate replacement rule, such as transactional delete-and-insert. Skipping it by ID would ignore the correction.
>
> **2.** **No.** The post is an outside side effect. Posting after the commit can miss it if the job crashes first. Retrying until the post is recorded as sent can post twice if the crash falls between sending and recording. Exactness would need help from the chat service, such as deduplication by an idempotency key.

### Retention Anchors

**Decision triggers**

- If input can be redelivered and your write **adds or appends**, you need a memory of what was applied.
- If duplicates are only rereads of the same log record, a **saved offset** is enough.
- If the same event can appear at different offsets, use a **processed-ID table** with a stable event ID.

**Invariant**

- The result and the record of what it includes must commit in **one transaction**.

**Error traps**

- "Database commit, then Kafka commit" is two steps.
- Effectively-once describes the stored effect, not the number of deliveries.
- On restart, read progress from the place where you committed it with the results.
- Emails, chat posts and other outside actions are not undone by `ROLLBACK`.

**Next:** the same consume-and-write problem when the output goes to Kafka instead of Postgres.
