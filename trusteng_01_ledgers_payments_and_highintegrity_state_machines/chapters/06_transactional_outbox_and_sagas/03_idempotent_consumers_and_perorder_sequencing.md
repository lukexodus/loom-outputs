## Idempotent Consumers and Per-Order Sequencing

### Advance Organizer

**Goal.** Write a message handler that stays correct when a message arrives twice, and that notices when one order's messages arrive with a gap or out of order.

**Three words used throughout:**

- A **consumer** is your program that reads messages from a queue and acts on them.
- The **broker** is the queue server that holds messages and hands them to consumers.
- To **acknowledge** (or **ack**) a message is to tell the broker "I am done, do not send this again."

**What you already have.**

- *ch04.it05 (webhook inbox):* you recorded each provider event by its ID and committed the effect together with the "processed" mark.
- *ch06.it02 (relay):* your relay claims outbox rows, publishes them and marks them, so a crash between publishing and marking makes it publish again.

**When this procedure applies.** Use it whenever a consumer changes money or entitlements (what a customer is allowed to access) because of a message.

Code here is Python with PostgreSQL (psycopg 3). The connection is in autocommit mode, so each `with conn.transaction():` block is exactly one transaction.

> [!question] Entry Prediction  
> A marketplace publishes two events for order 77. Amounts are integers in centavos (10000 = ₱100.00).
>
| Number | Event | Effect on what the platform owes the seller |
| --- | --- | --- |
| 1 | `payment_captured`, amount 10000, platform fee 1000 | goes up by 9000 |
| 2 | `refund_succeeded`, amount 4000, fee returned 400 | goes down by 3600 |
>
> The consumer posts a balanced journal entry for each message, using a fresh entry reference every time. It has one "defensive" rule: *if a refund arrives for an order with no payment posted, log it and ack it.*
>
> The messages arrive as: **2, 1, 1**. What does the platform now think it owes the seller? Would the trial balance catch the problem?

> [!check]- Answer & Why  
> It thinks it owes **18000**. The correct figure is 9000 − 3600 = **5400**.
>
> - Message 2 arrived first, so the defensive rule acked it. The broker deleted it, and the refund is **lost**.
> - Message 1 was posted twice, so the payment is **duplicated**.
>
> The trial balance **passes**. Each entry is balanced by itself, so two copies of a balanced entry still sum to zero. Zero-sum proves that each entry is internally consistent. It does not prove that the right entries exist, each exactly once.
>
> A unique business reference on the entry would have blocked the second payment, but it would not have saved the refund.

### Conceptual Why + Worked Example

#### How the failures happen

Suppose two copies of your relay run at once. Both claim rows with `SKIP LOCKED`, which means "ignore rows someone else has locked."

```mermaid
sequenceDiagram
    participant O as Outbox table
    participant A as Relay A
    participant B as Relay B
    participant Q as Broker
    participant C as Consumer
    A->>O: claim number 1 (payment)
    B->>O: claim number 2 (refund), number 1 is locked so skip it
    A-xQ: publish number 1 fails
    B->>Q: publish number 2
    Q->>C: deliver number 2 first
    A->>Q: publish number 1 on retry
    Q->>C: deliver number 1
    Note over Q,C: consumer commits, then crashes before ack
    Q->>C: deliver number 1 again
```

No component here is broken. Each one is retrying or sharing work, as designed.

#### Misconception: "Messages arrive in the order the outbox rows were created"

Creation order can be lost at several points:

- Two relays publish at different speeds, as above.
- A failed publish is retried after later rows have already gone out.
- An automatic row ID is handed out when the row is inserted, not when the transaction commits. Row 101 can become visible before row 100.
- Several consumer workers can finish messages in a different order from the one in which they received them.

#### Misconception: "The broker's guarantees make consumer checks unnecessary"

The broker knows only whether it received your ack. It cannot tell "the consumer never did the work" from "the consumer committed the work and then died." To avoid losing the message, it must send it again.

Some queue products advertise duplicate removal or "exactly-once" behaviour. Check the scope of any such claim. It typically covers repeats within the product itself or within a limited time window, not a row committed in your own database.

#### Tool 1: the consumer inbox (handles repeats)

A **consumer inbox** is a table in the consumer's own database that holds one row for each event it has applied. The rule is that the inbox row and the effect commit **in the same transaction**.

This gives **effectively-once processing**: a message may be *delivered* many times, but its *effect* is recorded once.

The order of commit and ack matters:

| What happens | Database | Broker | Result |
| --- | --- | --- | --- |
| Crash before commit | rolled back | no ack, so it resends | applied on the resend |
| Crash after commit, before ack | committed | no ack, so it resends | inbox shows it was done, so just ack |
| **Wrong order:** ack, then crash before commit | rolled back | message deleted | **effect lost** |

So always **commit first, then ack**.

In ch04.it05 you stored the webhook in one commit and applied it in another. Here the broker keeps the message until you ack it, so recording and applying can share one commit.

#### Tool 2: the per-order sequence number (handles order and gaps)

An inbox answers "have I seen this event?" It cannot answer "is there an earlier event I have *not* seen?"

A **per-entity sequence number** is a counter kept separately for each thing that events are about (here, each order). Order 77's events are numbered 1, 2, 3, with no holes.

The **producer** (the service that records the change) assigns it in the same transaction as the outbox row:

```python
with conn.transaction():
    # Updating the order row locks it until commit, so a second change to the
    # same order waits. RETURNING hands back the new counter value.
    seq = conn.execute(
        "UPDATE orders SET issued_seq = issued_seq + 1 "
        "WHERE id = %s RETURNING issued_seq",
        (order_id,)).fetchone()[0]
    conn.execute(
        "INSERT INTO outbox (event_id, order_id, order_seq, event_type, payload) "
        "VALUES (%s, %s, %s, %s, %s)",
        (event_id, order_id, seq, event_type, payload))
```

Why this works:

- The row lock makes numbers for one order follow commit order.
- A rollback also undoes the counter increase, so no number is skipped.
- `event_id` is fixed when the row is written, so every republish carries the same ID.

A global automatic ID cannot do this job. It has holes and mixes all orders together, so a jump from 100 to 103 tells you nothing about order 77.

#### The decision rule

The consumer remembers `applied_seq`, the last number it applied for each order.

```mermaid
flowchart TD
    M["Message arrives"] --> L["Lock this order's progress row and read applied_seq"]
    L --> Q1{"seq ≤ applied_seq ?"}
    Q1 -- yes --> Q2{"Inbox has this event_id at this seq ?"}
    Q2 -- yes --> D["Repeat: change nothing, ack"]
    Q2 -- no --> X["Contradiction: escalate"]
    Q1 -- no --> Q3{"seq > applied_seq + 1 ?"}
    Q3 -- yes --> G["Gap: change nothing, retry later"]
    Q3 -- no --> P["Next in line: record, apply, advance, commit, ack"]
```

#### Worked example: the seller-earnings consumer

The tables:

```sql
CREATE TABLE consumer_inbox (
  event_id  text    PRIMARY KEY,
  order_id  bigint  NOT NULL,
  order_seq integer NOT NULL CHECK (order_seq >= 1),
  UNIQUE (order_id, order_seq)
);
CREATE TABLE order_progress (
  order_id    bigint  PRIMARY KEY,
  applied_seq integer NOT NULL CHECK (applied_seq >= 0)
);
```

Turning an event into ledger lines (debit positive, credit negative):

```python
def lines_for(msg):
    amount, fee = msg["amount"], msg["fee"]   # integers; the producer computed fee
    if msg["event_type"] == "payment_captured":
        return [("provider_receivable",   amount),
                ("seller_payable",       -(amount - fee)),
                ("platform_fee_revenue", -fee)]
    if msg["event_type"] == "refund_succeeded":
        return [("seller_payable",        amount - fee),
                ("platform_fee_revenue",  fee),
                ("provider_receivable",  -amount)]
    raise ValueError("unknown event type")    # rolls back; never silently ack
```

The handler:

```python
def handle(conn, msg):
    order_id, seq, event_id = msg["order_id"], msg["order_seq"], msg["event_id"]

    with conn.transaction():
        # 1. Ensure a row exists to lock, even for a brand-new order.
        conn.execute(
            "INSERT INTO order_progress (order_id, applied_seq) VALUES (%s, 0) "
            "ON CONFLICT (order_id) DO NOTHING",
            (order_id,))
        # 2. Lock it. Another worker on this order waits here, so the
        #    check below cannot go stale before we act on it.
        applied = conn.execute(
            "SELECT applied_seq FROM order_progress "
            "WHERE order_id = %s FOR UPDATE",
            (order_id,)).fetchone()[0]

        # 3. Nothing new: confirm it really is the same event.
        if seq <= applied:
            row = conn.execute(
                "SELECT event_id FROM consumer_inbox "
                "WHERE order_id = %s AND order_seq = %s",
                (order_id, seq)).fetchone()
            if row is not None and row[0] == event_id:
                return "ACK"
            return "ESCALATE"      # two different events claim one number

        # 4. Jumped ahead: an earlier event has not been applied.
        if seq > applied + 1:
            return "RETRY"

        # 5. Exactly the next one. All three writes commit together.
        conn.execute(
            "INSERT INTO consumer_inbox (event_id, order_id, order_seq) "
            "VALUES (%s, %s, %s)",
            (event_id, order_id, seq))
        post_entry(conn,                      # your single posting function
                   reference=f"order-{order_id}-seq-{seq}",
                   currency=msg["currency"],
                   lines=lines_for(msg))
        conn.execute(
            "UPDATE order_progress SET applied_seq = %s WHERE order_id = %s",
            (seq, order_id))
    return "ACK"
```

Talking to the broker happens **after** the transaction has ended. The `broker` methods below stand in for your queue library's calls.

```python
def on_message(broker, conn, msg):
    outcome = handle(conn, msg)        # has committed by the time it returns
    if outcome == "ACK":
        broker.ack(msg)
    elif outcome == "RETRY":
        broker.retry_later(msg)        # with a delay (backoff and jitter)
    else:
        broker.move_to_escalation(msg)
```

Trace the entry prediction's deliveries through it, including the later resend of number 2:

| Delivery | `applied_seq` before | Branch | Ledger | `applied_seq` after |
| --- | --- | --- | --- | --- |
| 2 | 0 | gap | unchanged | 0 |
| 1 | 0 | next | payment posted | 1 |
| 1 | 1 | repeat | unchanged | 1 |
| 2 (resent) | 1 | next | refund posted | 2 |

The platform owes the seller exactly 5400.

### Faded Example

A course-access service consumes two events per order: `access_granted` (number 1) and `access_revoked` (number 2). Revoking runs after a refund.

```python
def handle_access(conn, msg):
    order_id, seq, event_id = msg["order_id"], msg["order_seq"], msg["event_id"]
    with conn.transaction():
        conn.execute(
            "INSERT INTO order_progress (order_id, applied_seq) VALUES (%s, 0) "
            "ON CONFLICT (order_id) DO NOTHING", (order_id,))
        # BLANK 1: read applied_seq so that a second worker must wait
        applied = conn.execute(____, (order_id,)).fetchone()[0]

        if ____:                       # BLANK 2: nothing new
            row = conn.execute(
                "SELECT event_id FROM consumer_inbox "
                "WHERE order_id = %s AND order_seq = %s",
                (order_id, seq)).fetchone()
            return "ACK" if row and row[0] == event_id else "ESCALATE"
        if ____:                       # BLANK 3: something is missing
            return ____                # BLANK 4

        # BLANK 5: write all the remaining statements. Table:
        # entitlement(order_id bigint PRIMARY KEY, active boolean NOT NULL)
    return "ACK"
```

> [!question] Fill the five blanks  
> Write them out before opening the answer. Then explain what goes wrong if a consumer with **no** sequence check receives "revoked" before "granted", where revoke is a plain `UPDATE`.

> [!check]- Answer & Why  
> **Blank 1**
>
> 
>
```python
"SELECT applied_seq FROM order_progress WHERE order_id = %s FOR UPDATE"
```
>
> Without `FOR UPDATE`, two workers can both read the same value and both act on it (check-then-act gap).
>
> **Blank 2:** `seq <= applied`
>
> **Blank 3:** `seq > applied + 1`
>
> **Blank 4:** `"RETRY"`. An ack here would delete a message you have not applied.
>
> **Blank 5**
>
> 
>
```python
        conn.execute(
            "INSERT INTO consumer_inbox (event_id, order_id, order_seq) "
            "VALUES (%s, %s, %s)", (event_id, order_id, seq))
        if msg["event_type"] == "access_granted":
            conn.execute(
                "INSERT INTO entitlement (order_id, active) VALUES (%s, true)",
                (order_id,))
        elif msg["event_type"] == "access_revoked":
            conn.execute(
                "UPDATE entitlement SET active = false WHERE order_id = %s",
                (order_id,))
        else:
            raise ValueError("unknown event type")
        conn.execute(
            "UPDATE order_progress SET applied_seq = %s WHERE order_id = %s",
            (seq, order_id))
```
>
> **Without sequencing:** the revoke updates zero rows and is acked. The grant then arrives and switches access on. The customer has both the refund and the course, and no error was raised.

### Boundary Conditions & Failure Modes

#### Effects outside your database

A rollback cannot unsend an email or a payout request. Effectively-once covers only what commits in the consumer's transaction.

For an external call, commit an **intent** (a row saying "this call must happen") with the inbox row. A separate sender then makes the call using one idempotency key for that business intent.

#### Gaps that never fill

A gap can persist because a message was lost or keeps failing. Limit the retries, then send it to the escalation queue.

A sequence number also **cannot reveal a missing last message**. If number 2 never arrives and there is no number 3, nothing looks wrong. You still need the recovery sweeper from ch04.it06: compare `applied_seq` with the producer's authoritative `issued_seq`, and have missing events resent.

#### Other ways it breaks

| Mistake or limit | Consequence | Response |
| --- | --- | --- |
| Consumer receives only some event types | skipped numbers look like permanent gaps | deliver every numbered event; irrelevant ones only record and advance |
| New `event_id` on each republish | a resend looks like a contradiction | fix the ID in the outbox row |
| Retried message stays at the head of the queue | the missing earlier message may be stuck behind it | retry with a delay that lets others through |
| Old inbox rows deleted too early | a late resend finds no row and escalates | keep rows as long as a resend or replay is possible |
| Two different consumers share one progress table | one makes the other think work is done | give each consumer its own inbox and progress |
| Rule spans many orders, such as a seller's balance limit | per-order numbering does not protect it | add the appropriate balance check or lock |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: produce it yourself  
> The `orders` table has `id`, `status`, `currency`, `total`, `refunded` and `issued_seq`.
>
> **(a)** Write `record_refund(conn, order_id, amount, fee)`. In one transaction it must reject refunds on unpaid orders or beyond the order total, assign the next number and write the outbox row. Assume the webhook inbox calls it once per confirmed refund.
>
> **(b)** Order 77 has: number 1, payment 10000 (fee 1000); number 2, refund 4000 (fee 400); number 3, refund 2000 (fee 200). Deliveries are **1, 3, 2, 2, 3**. Give each outcome and the three final account balances.
>
> **(c)** Write a test that delivers numbers 1 and 2, each twice, in every possible order, and checks correctness after every step.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```python
import json, uuid

def record_refund(conn, order_id, amount, fee):
    if amount <= 0 or not 0 <= fee <= amount:
        raise ValueError("bad amounts")
    with conn.transaction():
        row = conn.execute(
            "UPDATE orders SET refunded = refunded + %s, "
            "       issued_seq = issued_seq + 1 "
            "WHERE id = %s AND status = 'paid' AND refunded + %s <= total "
            "RETURNING issued_seq, currency",
            (amount, order_id, amount)).fetchone()
        if row is None:
            raise ValueError("refund not allowed")
        seq, currency = row
        conn.execute(
            "INSERT INTO outbox "
            "(event_id, order_id, order_seq, event_type, payload) "
            "VALUES (%s, %s, %s, 'refund_succeeded', %s)",
            (uuid.uuid4().hex, order_id, seq,
             json.dumps({"amount": amount, "fee": fee, "currency": currency})))
```
>
> The limit check sits inside the write, so two concurrent refunds cannot both pass on an old total. The state change, number and message commit or vanish together.
>
> **(b)**
>
| Delivery | Outcome | `applied_seq` |
| --- | --- | --- |
| 1 | applied, ack | 1 |
| 3 | gap, retry | 1 |
| 2 | applied, ack | 2 |
| 2 | repeat, ack | 2 |
| 3 | applied, ack | 3 |
>
> Signed balances: `provider_receivable` = +4000, `seller_payable` = −3600, `platform_fee_revenue` = −400. They sum to zero.
>
> **(c)** `e1` and `e2` are the two message dictionaries. The four lower-case helpers are short queries you write against a test database.
>
> 
>
```python
from itertools import permutations

def test_all_orders(conn):
    for ordering in permutations([e1, e2, e1, e2]):
        reset_tables(conn)
        queue = list(ordering)
        for _ in range(50):                   # guard against endless retry
            if not queue:
                break
            msg = queue.pop(0)
            outcome = handle(conn, msg)
            if outcome == "RETRY":
                queue.append(msg)
            else:
                assert outcome == "ACK"
            assert inbox_count(conn, 77) == applied_seq(conn, 77)
        assert not queue
        assert balance(conn, "seller_payable") == -5400
        assert balance(conn, "provider_receivable") == 6000
        assert balance(conn, "platform_fee_revenue") == -600
```
>
> Checking only "every entry sums to zero" would miss duplicates. Checking exact balances catches both loss and duplication.

> [!question] Transfer: a payout with an external call  
> A payout service consumes, per payout: number 1 `payout_approved`, number 2 `payout_cancelled`. Money is sent through an external bank API.
>
> Design the handling. What commits with the inbox row? Who calls the API, and with what key? What happens if "cancelled" arrives first, or arrives after sending has started?

> [!check]- Answer & Why  
> **On `payout_approved`:** in one transaction, record the inbox row, insert a payout row with status `pending`, and advance the number. Commit, then ack. Do not call the bank inside the handler's transaction.
>
> **Sender:** move the row from `pending` to `sending` with a guarded update and commit. Then call the bank using the **payout ID** as the idempotency key. On a timeout the outcome is unknown, so keep it in flight and query the bank before deciding.
>
> **Cancel arrives first:** it is number 2 while `applied_seq` is 0, so retry later. Acking it would let the approval send money for a cancelled payout.
>
> **Cancel after sending started:**
>
> 
>
```sql
UPDATE payouts SET status = 'cancelled'
WHERE payout_id = %s AND status = 'pending';
```
>
> If it changes one row, cancel won. If it changes zero rows, the sender won, and you must not mark the payout cancelled. In the same transaction, record the inbox row, write an escalation record and advance the number. The conflict stays visible, and later events are not blocked.
>
> **Why both safeguards:** the sequence number orders the two *messages*. The guarded update decides the race between the cancel handler and the *sender*, which sequencing alone does not cover.

### Retention Anchors

**Decision triggers**

- "A message changes money or access" → inbox row and effect in one transaction.
- "Events about one thing must apply in order" → producer-assigned per-entity number.
- "The effect leaves the database" → committed intent plus idempotency key.

**The rule to memorise**

| Incoming number | Action |
| --- | --- |
| at or below `applied_seq`, same event | ack, change nothing |
| at or below `applied_seq`, different event | escalate |
| exactly `applied_seq + 1` | record, apply, advance, commit, ack |
| above `applied_seq + 1` | retry later |

**Invariants**

- Each applied event has exactly one inbox row and one effect.
- For each order, inbox numbers run from 1 to `applied_seq` with no holes.

**Error traps**

- Acking before committing.
- Trusting delivery order or broker guarantees.
- Treating a gap as junk and discarding it.
- Believing a passing zero-sum check means nothing was duplicated or lost.
- Forgetting that a missing final event creates no visible gap.
