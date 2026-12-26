## Anatomy of a Change Event

### Advance Organizer

A **capture tool** (the program that reads the database's log and sends changes onward) hands your code one message per changed row. This short consumer (the code that receives those messages) looks reasonable:

```python
def apply(event):
    row = event["after"]
    row["changed_at"] = now()   # current time on the consumer's machine
    upsert("orders_copy", row)
```

It breaks in two ways:

- **A customer's order is deleted.** `event["after"]` is empty, so the code crashes. A hasty fix that falls back to the old values writes the deleted order *back* into the copy.
- **The consumer is down around midnight.** Changes made before midnight are stamped with the next day, and daily reports move money between days.

Both bugs come from misreading the message. This unit builds on three ideas you have:

| You already know | Refresher | What it becomes here |
| --- | --- | --- |
| Logical decoding | It turns log records into row changes for committed transactions. | The exact shape of one row change |
| Two clocks | Event time is when something happened, and processing time is when your code handled it. | Several timestamps to tell apart |
| Schemas | A missing field and a field holding `null` (no value) can mean different things. | How to read old and new values |

To replay a change, you must answer: **what happened, to which key, in which transaction, in what order, and when?**

> [!question] Entry Prediction  
> The `orders` table has primary key `order_id` and the default replica identity. Order 501 is deleted. What do you expect the message to contain for the row's **new** values and its **old** values?

> [!check]- Answer & Why  
> **New values: none.** After a delete there is no row, so there is nothing new to describe.
>
> **Old values: only `order_id`.** The default replica identity records just enough of the old row to say *which* row was affected, which is the primary key. The old `status` and `total` are not sent.

### Chunked Structure & Dual Coding

#### Chunk 1: The envelope

A **change event** is one message describing one change to one row. Its outer wrapper is often called the **envelope**. Here is a simplified teaching version, written as JSON:

```json
{
  "op": "u",
  "before": null,
  "after": {"order_id": 501, "status": "paid", "total": 1200,
            "paid_at": "2026-03-01T23:50:00Z"},
  "source": {"table": "orders", "txid": 7421, "tx_order": 1,
             "commit_lsn": 9040, "commit_ts": "2026-03-02T00:10:00Z"},
  "captured_at": "2026-03-02T00:10:01Z"
}
```

| Part | Question it answers |
| --- | --- |
| `op` | What kind of change was it? |
| `before`, `after` | What were the row's old and new values? |
| `source` | Where, in which transaction, in what order, and when? |
| `captured_at` | When did the capture tool process it? |

#### Chunk 2: Operation type and row images

The **operation type** (`op`) is a short code naming the change. An **image** is a copy of a row's values at one moment. The **before image** shows the row before the change, and the **after image** shows it afterwards.

| `op` | `before`, default replica identity | `before`, replica identity `FULL` | `after` |
| --- | --- | --- | --- |
| `c` (insert) | `null` | `null` | New row |
| `u` (update, key unchanged) | `null` | Whole old row | New row |
| `d` (delete) | Key column(s) only | Whole old row | `null` |

```mermaid
flowchart TD
    E["Change event"] --> O{"What is op?"}
    O -->|c| C["Insert: take key and values from after"]
    O -->|u| U["Update: take key and new values from after"]
    O -->|d| D["Delete: take key from before"]
    O -->|anything else| X["Stop and raise an error"]
```

Two cautions apply:

- **Unknown codes.** Tools define more codes than these three. Code that guesses at an unfamiliar one can corrupt data silently.
- **Large values.** PostgreSQL may not resend a very large value that an update left untouched. The tool then marks it with a placeholder or leaves it out. Do not write that placeholder into your copy as if it were data.

#### Chunk 3: Source position and transaction metadata

**Metadata** means data *about* the change, as opposed to the row's own values. The **source position** says where the change sits in the database's history. **Transaction metadata** says which transaction made it.

| Purpose | Field | Meaning |
| --- | --- | --- |
| Where | `table` | Which table changed |
| Grouping | `txid` | Transaction ID: events sharing it were committed together |
| Order | `commit_lsn`, `tx_order` | Log position of the commit, then the change's place (1, 2, 3…) among that transaction's captured changes |
| Time | `commit_ts` | When the source database committed the transaction |

Sort by the pair `(commit_lsn, tx_order)`: compare `commit_lsn` first, and use `tx_order` to break ties.

A `txid` is a label, **not** an order. It is assigned when a transaction first writes, which can be long before it commits.

```mermaid
sequenceDiagram
    participant A as Txn 7420
    participant B as Txn 7421
    participant L as Database log
    participant C as Consumer
    A->>L: Update order 502
    B->>L: Update order 501
    B->>L: COMMIT at 9040
    L-->>C: Order 501 event from txn 7421
    A->>L: COMMIT at 9100
    L-->>C: Order 502 event from txn 7420
```

Transaction 7420 wrote first but committed second, so its event comes second. A rolled-back transaction would produce no events at all.

**Real tools use different names.** In Debezium, a widely used capture tool, `commit_ts` corresponds to `source.ts_ms`. Its `source.lsn` is the position of the individual change, **not** of the commit, and its transaction ordering fields are optional. Read your tool's documentation before sorting on any field. Real PostgreSQL positions print like `0/16B3748`, so compare them as log positions, never as plain text.

#### Chunk 4: Which time is which?

| Time | Where you find it | What it tells you |
| --- | --- | --- |
| Event time | A business column, such as `paid_at` | When it happened in the world |
| Commit time | `source.commit_ts` | When the database made it permanent |
| Capture time | `captured_at` | When the capture tool processed it |
| Arrival time | Your consumer's clock | When your code received it |

The last one is **not in the change's history at all**. Run the consumer an hour later and the arrival time moves by an hour, while the change itself stays the same.

Commit time answers "when?", but use the source position to answer "in what order?". Server clocks can be adjusted, so timestamps are a weaker guide to order.

#### Worked Example 1: Reading the update

Use the event from Chunk 1. Your consumer receives it at `00:45` after an outage.

| Step | Read | Conclusion | Why |
| --- | --- | --- | --- |
| 1. What happened? | `op = "u"` | An update | The code states it directly. |
| 2. Which row? | `table`, `after.order_id` | `orders`, key 501 | An update has a new image containing the key. |
| 3. What changed? | `after`, `before = null` | Status is **now** `paid` | With no old image, this event alone cannot say what the status was. |
| 4. Which transaction and order? | `source` | Txn 7421, position `(9040, 1)` | These came from the database, so redelivery does not change them. |
| 5. When? | `paid_at`, `commit_ts` | Paid 1 March `23:50`, committed 2 March `00:10` | The shop recorded the payment 20 minutes after it happened. Arrival at `00:45` describes only your pipeline. |

For a daily revenue report using UTC days, this payment belongs to **1 March**.

#### Worked Example 2: Reading a delete

```json
{"op": "d", "before": {"order_id": 501}, "after": null,
 "source": {"table": "orders", "txid": 7433, "tx_order": 1,
            "commit_lsn": 9500, "commit_ts": "2026-03-03T08:00:00Z"},
 "captured_at": "2026-03-03T08:00:02Z"}
```

1. `op = "d"` means the row was removed.
2. `after` is `null` because no new version exists. **A delete event does not carry a new version of the row.**
3. The key must therefore come from `before`: order 501.
4. Position `(9500, 1)` is later than `(9040, 1)`, so the delete followed the payment update.
5. The database committed the delete on 3 March at `08:00`, whenever you happen to receive it.

The same reading steps as code (a *tuple*, written in parentheses, is a fixed-length list):

```python
def read_change(event):
    op = event["op"]
    if op in ("c", "u"):
        image = event["after"]
    elif op == "d":
        image = event["before"]
    else:
        raise ValueError(f"unknown op: {op!r}")
    src = event["source"]
    return {
        "op": op,
        "key": (src["table"], image["order_id"]),
        "txid": src["txid"],
        "position": (src["commit_lsn"], src["tx_order"]),
        "source_time": src["commit_ts"],
    }
```

This version handles only the `orders` table. Other tables need their own key columns.

#### Faded Example: Your turn

> [!question] Complete the reading  
> Your consumer receives these summaries in order:
>
| Delivery | `op` | Key column shown in | `txid` | `(commit_lsn, tx_order)` | Arrival |
| --- | --- | --- | --- | --- | --- |
| X | `c` | `after`: 610 | 7502 | `(9800, 1)` | `12:00:02` |
| Y | `d` | `before`: 588 | 7502 | `(9800, 2)` | `12:00:03` |
| Z | `c` | `after`: 610 | 7502 | `(9800, 1)` | `14:00:00` |
>
> X is read for you: order 610 was inserted, as change 1 of transaction 7502.
>
> 1. Read Y.
> 2. How are X and Y related?
> 3. Is Z a second insert? What tells you?

> [!check]- Answer & Why
>
> 1. **Order 588 was deleted.** The key comes from `before` because a delete has no after image.
> 2. **Same transaction, X first.** They share `txid` and `commit_lsn`, and `tx_order` places X before Y.
> 3. **No, Z is a duplicate delivery of X.** Its source position is identical. The later arrival time does not make it a new change.
>
> The **business key** (order 610) says which row. The **event identity** `(9800, 1)`, within this one database's stream, says which change. Identity lets a sink (the destination) *recognise* a repeat, but the sink must still be written to handle it idempotently. A capture tool does not by itself give you an exactly-once result.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Hard delete vs. soft delete | `op = "d"`: the source row is gone and `after` is `null`. | `op = "u"`: the row remains, with a column such as `deleted_at` now set. |
| Value not sent vs. real `NULL` | A key-only before image says nothing about `status`. | A full image with `"status": null` says the status had no value. |
| `txid` vs. `commit_lsn` | Says which changes belong together. | Says where the transaction committed in the log. |
| Business key vs. event identity | Order 501 appears in many events. | `(9040, 1)` names one change to it. |

**Watch the second pair.** Some tools keep every column in `before` and fill the unsent ones with `null`, a default or a placeholder. The shape of the message then cannot tell you what is real. You need to know the table's replica identity setting.

**Compare with polling.** A query on `updated_at` returns rows that still exist, so a hard-deleted row never appears in its results. A delete event reports the removal explicitly.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Reconstruct the change
>
> 
>
```json
{"op": "d", "before": {"order_id": 777}, "after": null,
 "source": {"table": "orders", "txid": 8100, "tx_order": 3,
            "commit_lsn": 12000, "commit_ts": "2026-04-10T06:15:00Z"},
 "captured_at": "2026-04-10T06:15:01Z"}
```
>
> It arrives at `07:00`. State what happened, to which key, in which transaction, at what source time, and what the order's status was.

> [!check]- Answer & Why
>
> - **What and which:** `orders` row 777 was deleted. The key is in `before`.
> - **Transaction:** 8100. This was its third captured change, so two captured changes came before it.
> - **Source time:** 10 April, `06:15` UTC, the commit time. The `07:00` arrival only shows delay on the receiving side.
> - **Status:** unknown from this event. The before image holds only the key.

> [!question] 2. Which committed first?  
> Event P has `txid = 801` and `commit_lsn = 500`. Event Q has `txid = 800` and `commit_lsn = 620`.

> [!check]- Answer & Why  
> **P committed first**, because 500 comes before 620 in the log. Q's smaller `txid` shows it received its ID earlier, which says nothing about when it committed.

> [!question] 3. Which day?  
> `paid_at` is 5 March `23:58`, `commit_ts` is 6 March `00:03`, and the event arrives 6 March `09:00` (all UTC). Which day gets the revenue? When did the database change?

> [!check]- Answer & Why  
> **Revenue belongs to 5 March**, the event time of the payment. **The database changed on 6 March at `00:03`**, the commit time. The arrival is 8 hours 57 minutes after the commit, which is useful for measuring pipeline delay and nothing about when the customer paid.

> [!question] 4. Will the test catch it?  
> The table uses replica identity `FULL`. A consumer mistakenly writes `before` instead of `after` for every update. A test finds 10,000 rows in the source and 10,000 in the copy. Is the copy correct?

> [!check]- Answer & Why  
> **Not established, and updated rows are likely wrong.** An update changes values without changing the number of rows, so the counts can match while the copy holds old statuses and totals. A row count checks how many rows exist, not what they say. You need to compare values by key.

> [!question] 5. Write it  
> Write `old_status(event)` for events of type `c`, `u` and `d`. It must separate "there was no previous row", "the old status is unknown" and "here is the old status". Assume your capture tool **omits** unsent columns.

> [!check]- Answer & Why
>
> 
>
```python
def old_status(event):
    op = event["op"]
    if op == "c":
        return ("no previous row", None)
    if op not in ("u", "d"):
        raise ValueError(f"unknown op: {op!r}")
    before = event["before"]
    if before is None or "status" not in before:
        return ("unknown", None)
    return ("known", before["status"])
```
>
> Returning a plain `None` for every case would merge three different facts. A known old status may itself be `None`, which is why the label matters. If your tool fills unsent columns instead of omitting them, this key check is not enough, and you must rely on the replica identity setting.

### Retention Anchors

- **Read in order:** `op` → correct image → key → transaction → position → time.
- **Insert and update:** key from `after`. **Delete:** key from `before`.
- **Delete:** `after` is `null`. There is no new row version.
- **Before image:** how much you get depends on replica identity.
- **Not sent ≠ `NULL`.**
- **`txid` groups; source position orders.**
- **Event time ≠ commit time ≠ arrival time.**
- **Same source position again = same change again.**
