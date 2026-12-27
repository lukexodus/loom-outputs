## The Transactional Outbox

### Advance Organizer

You can already record money correctly, change a status safely and absorb a repeated webhook. One gap remains: **telling the rest of the system what happened**.

| You have | The open problem | This unit |
| --- | --- | --- |
| Ledger entry and status change commit together | Another service must be told, for example to issue a ticket | Record the message *inside* that commit |

Two refreshers:

- **Saved but Never Announced (Crime Scene 4):** the database kept a change, but the message about it never left.
- **State Change and Money Move Together:** the status update and its ledger posting go in one transaction, so both happen or neither does.

A **message queue** is a separate service that holds messages until another program takes them. To **publish** is to hand a message to that queue. The queue is not part of your database, so your database's `COMMIT` and `ROLLBACK` have no power over it.

> [!question] Entry Prediction  
> A payment provider's webhook says order 1042 is paid. Your handler:
>
> 1. marks the order `paid`, posts the ledger entry and commits;
> 2. publishes `OrderPaid`, so the ticket service issues a ticket.
>
> The server loses power between steps 1 and 2. The provider got no reply, so it sends the webhook again. **Does the customer get a ticket?**

> [!check]- Answer & Why  
> **No, not from this code.** The second webhook finds the order already `paid`. The guarded update changes 0 rows, the handler correctly says "already applied", and it stops before publishing.
>
> The protection that prevents a double posting also prevents the handler from ever reaching step 2 again. The money is recorded and the ticket is missing, with no error anywhere.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two orderings, two failures

Swapping the two steps does not help.

| Order of steps | Crash between them leaves | Harm |
| --- | --- | --- |
| Commit, then publish | Order paid, no message | Customer paid and gets nothing |
| Publish, then commit | Message sent, order not paid | Ticket issued with no recorded payment |

This is the **dual write** problem: two separate systems are written, and a crash can land between the writes.

The way out is to stop writing to two systems during the request. Write **only to the database**, including a note that says "this message still needs to be sent".

#### Picture it

A clerk writes in the ledger and drops a sealed letter into the out-tray on the same desk, in one motion. A courier comes later, collects from the tray and delivers. The courier may sometimes deliver a second copy.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A clerk at one desk writes in a ledger and places a letter in an out-tray; a courier outside the desk's boundary carries the letter away, possibly with a second copy.](Attachments/ch06_it01_v1.jpg)
*The ledger line and the letter are saved together; the courier works outside that boundary.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

**What maps to what:** the desk is one database transaction, the out-tray is a table, and the courier is a separate program.

**Where the picture breaks:** a real clerk could be interrupted between writing and dropping the letter. A transaction cannot be left half-committed. Also, a real courier empties the tray, while our program leaves the row in place and marks it as sent.

#### Representational: the three new pieces

1. **Outbox table:** an ordinary table in your own database. Each row is one message you owe.
2. **Message recorded in the same commit:** the row is inserted by the *same transaction* that changes the state.
3. **Separate relay process:** a different running program that reads unsent rows, publishes them, and marks them sent.

```sql
CREATE TABLE outbox (
  message_id   text PRIMARY KEY,       -- business reference, e.g. 'order-paid:1042'
  message_type text NOT NULL,          -- e.g. 'OrderPaid'
  payload      jsonb NOT NULL,         -- jsonb: a column that stores JSON
  created_at   timestamptz NOT NULL DEFAULT now(),
  sent_at      timestamptz             -- empty (NULL) means "still owed"
);
```

```mermaid
sequenceDiagram
    participant H as Webhook handler
    participant D as Database
    participant R as Relay process
    participant Q as Message queue
    rect rgba(128, 128, 128, 0.15)
        Note over H,D: ONE transaction
        H->>D: BEGIN
        H->>D: Guarded update, order becomes paid
        H->>D: Post ledger entry
        H->>D: Insert outbox row, sent_at empty
        H->>D: COMMIT
    end
    Note over R,Q: Later, in a different program
    R->>D: Find rows with sent_at empty
    D-->>R: order-paid:1042
    R->>Q: Publish order-paid:1042
    Q-->>R: Accepted
    R->>D: Set sent_at
```

#### Worked example: a ₱500.00 sale

The platform keeps ₱25.00 and owes the seller ₱475.00. Amounts are integer centavos, with debits positive and credits negative.

| Account | Posting (PHP centavos) |
| --- | --- |
| Provider receivable | +50000 |
| Seller payable | −47500 |
| Platform fee revenue | −2500 |
| **Sum** | **0** |

```python
def confirm_payment(conn, event_id, order_id):
    with conn.transaction():   # COMMIT on normal exit, ROLLBACK on an exception
        changed = conn.execute(
            "UPDATE orders SET status = 'paid' "
            "WHERE order_id = %s AND status = 'awaiting_payment'",
            (order_id,),
        ).rowcount

        if changed != 1:
            handle_not_applied(conn, order_id, event_id)  # already applied, or escalate
            return                                        # no posting, no message

        post_sale_entry(conn, order_id)        # the three lines above
        mark_event_processed(conn, event_id)   # inbox row for this webhook

        conn.execute(
            "INSERT INTO outbox (message_id, message_type, payload) "
            "VALUES (%s, %s, %s)",
            (f"order-paid:{order_id}", "OrderPaid", Json({"order_id": order_id})),
        )
```

This sketch assumes no transaction is already open on `conn`, and that the helper functions use `conn` without committing on their own.

Why each step is there:

1. **One transaction block** makes every write inside it share one fate.
2. **Guarded update first** decides whether this call is the one that pays the order.
3. **Stop unless 1 row changed**, because no change means there is nothing new to announce.
4. **Posting and inbox mark** record the money and the fact that the event was handled.
5. **Outbox insert, not publish:** the handler only writes down what is owed.
6. **A business reference as `message_id`** lets the database refuse a second `order-paid:1042` row.

#### Faded example: your turn

> [!question] Complete the refund  
> Refund 77 returns the full ₱500.00, including the fee. The provider has confirmed it. Fill in **A** and **B**, then say what happens if the `UPDATE` changes 0 rows.
>
> 
>
```sql
BEGIN;
UPDATE refunds SET status = 'succeeded'
 WHERE refund_id = 77 AND status = 'pending';   -- changed 1 row
-- post new entry: seller payable +47500, fee revenue +2500,
--                 provider receivable -50000
-- A: ______
-- B: ______
```

> [!check]- Answer & Why
>
> 
>
```sql
INSERT INTO outbox (message_id, message_type, payload)
VALUES ('refund-succeeded:77', 'RefundSucceeded', '{"refund_id": 77}');  -- A
COMMIT;                                                                  -- B
```
>
> The insert must come **before** `COMMIT` so that it shares the fate of the status change and the entry. The ID names the refund, not the order, because one order can have several partial refunds.
>
> If the `UPDATE` changes 0 rows, post nothing and insert nothing. Roll back, then work out whether the refund was already applied or the event contradicts the current state.

#### Abstract: the invariant

> **Every committed state change that owes a message has an outbox row committed by the same transaction. If the change did not commit, the row does not exist.**

You can write this as a violation report. `LEFT JOIN` keeps every order and leaves the message columns empty where no matching row exists. In this example, `paid` is the order's final status.

```sql
SELECT o.order_id
FROM orders o
LEFT JOIN outbox m ON m.message_id = 'order-paid:' || o.order_id
WHERE o.status = 'paid' AND m.message_id IS NULL;   -- must return no rows
```

The shared transaction **prevents** the violation. The query **detects** code that bypassed it.

### First-Principles Mechanism & Misconceptions

#### Why it works

Atomicity is a promise the database makes about **its own writes**. It cannot make that promise about a queue reached over a network. The outbox turns "change my data *and* notify another system" into "write two rows", which one commit can cover.

The sending still has to happen, but it is now driven by saved data. A restarted relay needs nothing from the memory of the handler that crashed.

#### Every crash point

| # | Crash happens | State change | Outbox row | What happens next |
| --- | --- | --- | --- | --- |
| 1 | Before `BEGIN` | No | No | Event is still unhandled, so it is processed again |
| 2 | After the update, before the insert | No | No | Database rolls back; process again |
| 3 | After the insert, before `COMMIT` | No | No | Database rolls back; process again |
| 4 | During `COMMIT` | Both or neither | Both or neither | Caller may not know which; the guarded update settles it on retry |
| 5 | After `COMMIT`, before publish | Yes | Yes, unsent | Relay finds the row |
| 6 | After the queue accepts, before `sent_at` is set | Yes | Yes, unsent | Relay publishes **again** |
| 7 | After `sent_at` is set | Yes | Yes, sent | Nothing left to do |

No line reads "change yes, row no". That missing line is the whole point.

"Process again" relies on tools you already have: provider redelivery, or your recovery sweeper picking up the unprocessed inbox event.

#### Limits of the guarantee

- **Duplicates are possible** (line 6). Whoever acts on the message must make a repeat harmless. The ticket service could put a uniqueness constraint on `order-paid:1042`.
- **Delay is possible.** If the relay or queue is down, rows wait. Alert on the age of the oldest unsent row.
- **The outbox must share the database** with the state. A table in a second database is a dual write again.
- **"Recorded" is not "delivered".** The row ensures the obligation is not forgotten; a working relay is still needed to carry it out.

#### Misconception 1: "The outbox sends the message during the transaction"

> [!question] Predict  
> The message queue is completely down when the webhook arrives. Does `confirm_payment` fail?

> [!check]- Answer & Why  
> **Refute:** No. The function never contacts the queue. It commits the order, the entry and a row with `sent_at` empty.
>
> **Repair:** The transaction *records* the message. The relay *sends* it, afterwards, in another process. A network call inside the transaction could not be undone by `ROLLBACK`, and it would hold row locks while waiting. It would also break your rule that a retried transaction must have no external side effects.

#### Misconception 2: "A retry loop around publish is just as safe"

> [!question] Predict  
> After `COMMIT`, the handler retries `publish` up to 10 times with exponential backoff and jitter. The process is killed during the wait before attempt 3. Who performs attempt 3?

> [!check]- Answer & Why  
> **Refute:** Nobody. The loop counter and the message existed only in that process's memory, which is gone. No saved record says a message is owed.
>
> **Repair:** A retry loop handles a failed call **that your process survives to see**. An outbox also handles your process not surviving. The relay should still retry with backoff, but its to-do list lives in the database.

### Contrasting Cases

| Case | What the code does | Worst crash leaves | Verdict |
| --- | --- | --- | --- |
| **Paid sale** | Status, ledger entry, outbox row, one commit | A row waiting to be sent | ✅ Outbox |
| **Free library pass** (no money) | Grant access, insert `AccessGranted` row, one commit | A row waiting to be sent | ✅ Outbox |
| **Commit, then publish** | Saves, then calls the queue | A change nobody hears about | ❌ Lost message |
| **Publish, then commit** | Calls the queue inside the open transaction | An announcement of a change that rolled back | ❌ False message |
| **Two commits** | Commits the change, then inserts the outbox row in a second transaction | A change with no row | ❌ Table exists, guarantee does not |

The library pass shows that an outbox does not need a ledger. The last case shows that a table named `outbox` is not enough: **the shared commit is what protects you**.

"Publish, then commit" can fail even without a crash. A fast receiver may read your database before the commit and, under READ COMMITTED, still see the order as unpaid.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> For each crash, say what the database holds and what the queue has received: (a) after the outbox insert, before `COMMIT`; (b) after `COMMIT`, before the relay runs; (c) after the queue accepts, before `sent_at` is saved.

> [!check]- Answer & Why
>
> - **(a)** No change and no row; the queue has nothing. The uncommitted writes are rolled back together.
> - **(b)** Change and unsent row; the queue has nothing yet. The relay can send from the saved row.
> - **(c)** Change and unsent row; the queue has **one copy** and will receive another. The relay cannot tell from the row that it already succeeded.

> [!question] 2. Discrimination  
> Which is a correct outbox? `n` is the number of rows the guarded update changed.
>
> - **A:** `BEGIN` → update → insert outbox row → `COMMIT`
> - **B:** `BEGIN` → update → if `n = 1`, insert outbox row → `COMMIT`
> - **C:** `BEGIN` → update → if `n = 1`, insert outbox row, publish, set `sent_at` → `COMMIT`

> [!check]- Answer & Why  
> **B.**
>
> - **A** ignores `n`. For a cancelled order the update changes nothing, yet "order paid" is committed and later sent.
> - **C** publishes before the commit. If the commit fails, the queue holds a message about a change that never happened, and the row that recorded it is rolled back.

> [!question] 3. Novel transfer  
> A seller asks to withdraw ₱475.00. You must reserve the balance and ask an external payout provider to send it. Design the transaction. Then say what the relay does if the provider call times out. Here the relay calls the provider instead of publishing to a queue.

> [!check]- Answer & Why  
> **One transaction:**
>
> 1. Atomically reduce the available balance only if it is at least 47500, and create the hold record.
> 2. Insert the payout record as `requested`, with its idempotency key.
> 3. Insert an outbox row for that payout, carrying the same key.
> 4. Commit. Make no provider call inside.
>
> If step 1 changes 0 rows, stop: no payout and no message.
>
> **On timeout:** the outcome is unknown. Keep the hold and leave `sent_at` empty. Query the provider using the key or reference before deciding whether to send again, and reuse the **same key** if you do. Release the hold only on a definitive failure. Post the payout to the ledger only on evidence that it succeeded.
>
> The outbox guarantees the request is not forgotten. It does not tell you whether the money moved.

> [!question] 4. Spiral link: Saved but Never Announced  
> Which single change closes that crime scene, and which two problems remain possible afterwards?

> [!check]- Answer & Why  
> **The change:** replace "publish after commit" with "insert an outbox row before commit", and let a separate relay publish it. The announcement is now saved with the fact it announces.
>
> **Still possible:** late delivery, when the relay or queue is down, and duplicate delivery, when the relay crashes before marking the row. Neither silently erases the obligation.

### Retention Anchors

**Primitives**

- **Outbox table:** messages you owe, stored in your own database.
- **Same commit:** the change and its message share one fate.
- **Relay process:** a separate program that sends what the table says is owed.

**Causal edges**

- One commit → both exist or neither does.
- Saved row → a restarted relay can still send.
- Crash between send and mark → duplicate → the receiver must be idempotent.

**Refuted**

- ~~The transaction sends the message.~~ It only records it.
- ~~A retry loop is as safe.~~ The loop dies with its process.
- ~~Having an outbox table is enough.~~ The row must be in the same commit.

**Next:** *Build the Relay: Claim, Publish, Mark* turns the third piece into working code.
