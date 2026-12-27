## Build the Relay: Claim, Publish, Mark

### Advance Organizer

**Goal.** Write a program that moves messages from your outbox table to a message queue. You should be able to run several copies of it, kill any of them at any instant, and lose no message.

**What you already have (one sentence each):**

- **ch06.it01, Transactional Outbox:** the business change and a row describing the message are saved in the same commit, so neither can exist without the other.
- **ch03.it02, row locks:** `SELECT ... FOR UPDATE` locks the selected rows until your transaction ends, and others wanting those rows wait in line.
- **ch04.it07, retry discipline:** wait longer after each failure (backoff), randomise the wait (jitter), and hand the case to a human after too many tries (escalation).

**Words used here:**

- **Relay:** the separate program that reads the outbox and sends what it finds.
- **Polling relay:** a relay that finds work by asking the database again and again on a timer.
- **Queue:** the system that receives messages and holds them for other programs.
- **Publish:** send a message to the queue.
- **Acknowledgement (ack):** the queue's reply saying it has stored your message.

**Use this procedure when** a committed database change must cause something outside that database, such as granting a licence, sending a payout request or notifying a warehouse.

**Stated defaults:** PostgreSQL 14 or newer, Python 3 with `psycopg` version 3, and an already-authenticated connection to the queue (that boundary is held fixed).

> [!question] Entry Prediction  
> A shop commits order 4711 (paid, 5000 minor units, `EUR`) together with an outbox row saying "grant the licence".
>
> 1. The relay publishes the message, the queue acks, and the relay is killed **before** it records "sent". A new copy starts. How many copies of the message reach the queue?
> 2. Now swap the steps: the relay records "sent" first and is killed **before** publishing. How many copies reach the queue?

> [!check]- Answer & Why
>
> 1. **Two.** The database has no record of the first publish, so the new relay sends it again.
> 2. **Zero.** The row says "sent", so no relay will ever select it again. The buyer paid and gets no licence, and nothing raises an error.
>
> Neither order gives exactly one copy in every case. You are choosing which way to be wrong.

### Conceptual Why

#### Two systems, no shared commit

The relay does three things:

1. **Claim:** pick an unsent row so other copies leave it alone.
2. **Publish:** send it to the queue and wait for the ack.
3. **Mark:** record `sent_at` in the database and commit.

Publishing changes the queue. Marking changes the database. No single commit covers both, so this is a **dual write** with a **crash window** between the two writes.

The outbox did not remove that window. It moved it to a place where you can choose the safe direction.

| Order | Crash in the gap leaves | Result | Can anyone notice? |
| --- | --- | --- | --- |
| Mark, then publish | Row says sent, queue has nothing | **Message lost** | The outbox looks healthy |
| Publish, then mark | Queue has it, row says unsent | **Message sent again** | The receiver sees the same message ID twice |

So publish first. The promise you get is **at-least-once delivery**: every committed message reaches the queue one or more times, provided some relay keeps running and the queue eventually accepts it.

It is not "exactly once" (one arrival, never zero, never two). Marking after publishing is what *creates* the possible second arrival.

#### Claiming: skip the busy rows

Run two relays without any claim and both read row 1, then both send it, even with no crash at all. That is a check-then-act gap.

Plain `FOR UPDATE` closes the gap, but relay B then **waits** for relay A's row, so your second copy adds almost nothing.

`FOR UPDATE SKIP LOCKED` says: lock the rows I select, and **pass over any row someone else has locked** instead of waiting.

```mermaid
sequenceDiagram
    participant A as Relay A
    participant DB as Outbox table
    participant B as Relay B
    participant Q as Queue
    A->>DB: BEGIN, claim oldest unsent unlocked row
    DB-->>A: row 1, now locked by A
    B->>DB: BEGIN, claim oldest unsent unlocked row
    DB-->>B: row 2, row 1 was skipped
    B->>Q: publish message 2
    Q-->>B: ack
    A->>Q: publish message 1
    Q-->>A: ack
    A->>DB: mark row 1, COMMIT
    B->>DB: mark row 2, COMMIT
```

Notice that message 2 reached the queue before message 1. Parallel relays do not preserve order.

Compare this with ch03.it02. For an account balance you **want** contenders to queue, because each must see the previous result. For handing out independent jobs you want them to take different rows.

### Worked Example

#### The table

```sql
CREATE TABLE outbox (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  message_id  uuid        NOT NULL UNIQUE,  -- stable name the receiver sees
  topic       text        NOT NULL,         -- what kind of message
  payload     jsonb       NOT NULL,         -- the message body, as JSON
  created_at  timestamptz NOT NULL DEFAULT now(),
  sent_at     timestamptz                   -- NULL means "still owed"
);

-- An index is a lookup structure that avoids scanning the whole table.
-- This one holds only unsent rows, so it stays small.
CREATE INDEX outbox_owed ON outbox (id) WHERE sent_at IS NULL;

-- 100 test messages. Money is an integer in minor units plus a currency code.
INSERT INTO outbox (message_id, topic, payload)
SELECT gen_random_uuid(), 'order.paid',
       jsonb_build_object('order_id', g, 'amount_minor', 5000, 'currency', 'EUR')
FROM generate_series(1, 100) AS g;
```

`message_id` is created once, when the business event is recorded. Every resend carries the same value, which is what lets a receiver recognise a repeat. A fresh ID per send would disguise duplicates as new events.

#### The relay (`relay.py`)

```python
import json, os, time
import psycopg

CLAIM = """
SELECT id, message_id, topic, payload
FROM outbox
WHERE sent_at IS NULL          -- only messages still owed
ORDER BY id                    -- roughly oldest first
LIMIT 1                        -- one row per transaction
FOR UPDATE SKIP LOCKED         -- lock it; pass over rows others hold
"""

def publish(topic, message_id, payload):
    # Stand-in for the queue: one line in a file per delivered message.
    line = json.dumps({"id": message_id, "topic": topic, "payload": payload})
    with open("delivered.log", "a") as log:
        log.write(line + "\n")
        log.flush()
        os.fsync(log.fileno())   # force to disk: this is our "ack"

def relay_once(conn):
    with conn.transaction():                        # BEGIN
        row = conn.execute(CLAIM).fetchone()        # 1. claim
        if row is None:
            return False                            # nothing to do
        row_id, message_id, topic, payload = row
        publish(topic, str(message_id), payload)    # 2. publish
        # DUPLICATE WINDOW: the queue has it, the database does not know yet
        conn.execute(                               # 3. mark
            "UPDATE outbox SET sent_at = clock_timestamp() WHERE id = %s",
            (row_id,))
    # leaving the block ran COMMIT: the window is now closed
    return True

def main():
    url = os.environ["DATABASE_URL"]
    with psycopg.connect(url, autocommit=True) as conn:
        while True:
            if not relay_once(conn):
                time.sleep(0.5)                     # the polling interval

if __name__ == "__main__":
    main()
```

#### Why each choice holds

- **Claim, publish and mark share one transaction.** If the relay process dies, the database rolls back, the lock is released and the row is claimable again. No cleanup code is needed.
- **`publish` returns only after the message is safe.** If it fails it raises an error, the transaction rolls back and the mark never happens.
- **`LIMIT 1`.** With ten rows per transaction, a failure on row 3 would also roll back the marks for rows 1 and 2, which were already sent.
- **`autocommit=True` plus `conn.transaction()`.** Each block is then exactly one real transaction with a visible start and end.

#### Kill it anywhere

| Relay dies | Row afterwards | Copies from this try | Total after a later successful try |
| --- | --- | --- | --- |
| Before the claim | unsent | 0 | 1 |
| After claim, before publish | unsent | 0 | 1 |
| During publish, before the ack | unsent | 0 or 1 (**unknown outcome**) | 1 or 2 |
| After the ack, before `UPDATE` | unsent | 1 | **2** |
| After `UPDATE`, before commit | unsent (rolled back) | 1 | **2** |
| After commit | sent | 1 | 1 |

The total is never 0. Repeated crashes can push it above 2.

#### Run it

```bash
pip install "psycopg[binary]"
python relay.py     # terminal 1
python relay.py     # terminal 2
# stop both with Ctrl-C once the log stops growing, then:
python -c "import json; a=[json.loads(l)['id'] for l in open('delivered.log')]; print(len(a), len(set(a)))"
```

With no crashes, expect `100 100`. If you kill a relay mid-run, the second number must still be 100, while the first may be higher.

### Faded Example: a message that keeps failing

The worked relay has a hole. If row 1 always fails to publish, the relay crashes, restarts, picks row 1 again, and never gets past it.

Fix it with backoff, jitter and escalation from ch04.it07. Here "parked" means set aside for a human.

```sql
ALTER TABLE outbox
  ADD COLUMN attempts        int         NOT NULL DEFAULT 0,
  ADD COLUMN next_attempt_at timestamptz NOT NULL DEFAULT now(),
  ADD COLUMN parked_at       timestamptz,     -- set = waiting for a human
  ADD COLUMN last_error      text;
```

> [!question] Fill blanks (1) to (4)  
> Assume `publish` now raises `PublishError` when the queue refuses or times out.
>
> 
>
```python
import random
MAX_ATTEMPTS = 8

CLAIM = """
SELECT id, message_id, topic, payload, attempts
FROM outbox
WHERE sent_at IS NULL
  AND ___(1)___
  AND next_attempt_at <= now()
ORDER BY next_attempt_at, id
LIMIT 1
FOR UPDATE ___(2)___
"""

def relay_once(conn):
    with conn.transaction():
        row = conn.execute(CLAIM).fetchone()
        if row is None:
            return False
        row_id, message_id, topic, payload, attempts = row
        try:
            publish(topic, str(message_id), payload)
        except PublishError as err:
            attempts += 1
            delay = random.uniform(0, min(60, 2 ** attempts))
            conn.execute(
                """UPDATE outbox
                   SET attempts = %s, last_error = %s,
                       next_attempt_at = clock_timestamp()
                                         + make_interval(secs => %s),
                       parked_at = CASE WHEN %s THEN clock_timestamp() END
                   WHERE id = %s""",
                (attempts, str(err), delay, ___(3)___, row_id))
        else:
            conn.execute(___(4)___, (row_id,))
    return True
```

> [!check]- Answer & Why
>
> 1. `parked_at IS NULL`. Without it, parked rows keep being retried and escalation means nothing.
> 2. `SKIP LOCKED`. Without it, the copies wait on one another.
> 3. `attempts >= MAX_ATTEMPTS`. The row is parked after the eighth failure. It stays in the table, unsent and visible.
> 4. `"UPDATE outbox SET sent_at = clock_timestamp() WHERE id = %s"`. It runs only on the success path, after the ack.
>
> **Why catch the error inside the transaction?** The failure record must be committed. If the error escaped the block, the rollback would erase the new `attempts` count.
>
> **Why `clock_timestamp()`?** In PostgreSQL, `now()` is the time the transaction *started*. After a slow publish, `now() + delay` could already be in the past.

The promise is now: each message is delivered at least once, **or** it remains unsent where you can see it. Parked is not delivered, so alert on it:

```sql
SELECT count(*) FILTER (WHERE parked_at IS NOT NULL) AS parked,
       min(created_at)                               AS oldest_unsent
FROM outbox
WHERE sent_at IS NULL;
```

### Boundary Conditions & Failure Modes

#### 1. "Remember the last ID sent" loses messages

It is tempting to skip `sent_at` and query `WHERE id > last_sent_id`. IDs are assigned at **insert** time, but rows become visible at **commit** time.

| Step | Event |
| --- | --- |
| 1 | Transaction X inserts id 7 and has not committed |
| 2 | Transaction Y inserts id 8 and commits |
| 3 | Relay sends 8 and remembers "8" |
| 4 | X commits id 7 |
| 5 | Relay asks for `id > 8`, so 7 is **never sent** |

Selecting on `sent_at IS NULL` finds row 7 on the next poll.

#### 2. A publish call that does not wait for the ack

Some client libraries return as soon as the message is buffered in your own process. Marking then is "mark before publish" in disguise. Wait for the queue's confirmation.

#### 3. Slow publishing

The design above keeps a transaction and a database connection open during a network call. Give every publish a timeout.

PostgreSQL's `idle_in_transaction_session_timeout` setting disconnects sessions that sit inside a transaction doing nothing. If it fires during a publish, the lock is freed while your relay is still sending, so another copy may send too.

For slow destinations, an alternative is a **claim stamp with expiry**, the same idea as hold expiry:

1. In a short transaction, pick a row with `SKIP LOCKED`, set `claimed_until` to 60 seconds ahead, and commit.
2. Publish with no transaction open.
3. Mark the row in a second transaction.

The claim query must also accept rows whose `claimed_until` has passed. A relay that is slow but alive can outlast its claim, which is another source of duplicates.

#### 4. Crashes that never count

The `attempts` counter only records errors your code catches. A message that kills the process rolls the count back every time, so it is never parked. Watch `oldest_unsent` as well as `parked`.

#### 5. A queue outage is not a bad message

With these settings, the seven waits add up to at most 182 seconds (2+4+8+16+32+60+60). A longer outage can park many healthy messages. In production, pause the whole relay when the queue itself is unreachable, and keep parking for failures specific to one message.

#### 6. Where `SKIP LOCKED` must not go

It deliberately returns an **incomplete picture**. Use it to hand out work. Never use it to add up holds, check a limit or read a balance, because the locked rows would silently drop out of the answer.

#### 7. Isolation level

Run this relay at READ COMMITTED, PostgreSQL's default. Stricter levels can raise serialization failures when copies touch recently changed rows.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write it from a blank file  
> A ledger transaction has already reserved the seller's funds and inserted a row into `payout_outbox(id, message_id, amount_minor, currency, destination, sent_at)`.
>
> An external provider offers `send_payout(key, amount_minor, currency, destination)`, which returns only once the provider accepts and raises otherwise.
>
> Write `CLAIM` and `relay_once` so that two copies can run and crashes lose nothing. Comment where the duplicate window opens and closes. State what you pass as `key`, and why. (Retry columns are not required.)

> [!check]- Answer & Why
>
> 
>
```python
CLAIM = """
SELECT id, message_id, amount_minor, currency, destination
FROM payout_outbox
WHERE sent_at IS NULL
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED
"""

def relay_once(conn):
    with conn.transaction():
        row = conn.execute(CLAIM).fetchone()
        if row is None:
            return False
        row_id, message_id, amount_minor, currency, destination = row
        # duplicate window OPENS: money may move from here on
        send_payout(str(message_id), amount_minor, currency, destination)
        conn.execute(
            "UPDATE payout_outbox SET sent_at = clock_timestamp() WHERE id = %s",
            (row_id,))
    # duplicate window CLOSES at COMMIT
    return True
```
>
> **Key:** `message_id`, because it is stored with the intent and is identical on every attempt. That is one key per business intent. A key generated inside `relay_once` would differ after a crash, and the provider could pay twice.
>
> **Check yourself:** the send comes before the mark; `SKIP LOCKED` is present; a raised error skips the mark; the amount stays an integer with its currency.

> [!question] Transfer: the three-day-old message  
> The provider remembers idempotency keys for **24 hours**. A payout was accepted, the relay crashed before marking, and the relay stayed down for three days. What happens when it restarts? Change the procedure so it is safe.

> [!check]- Answer & Why  
> The row is still unsent, so the relay sends it again. The provider has forgotten the key and may treat the request as new: **the seller is paid twice**. Your relay code is unchanged and still "correct"; the protection at the other end expired.
>
> **Fix:** if `created_at` is older than a safe limit (say 23 hours), query before deciding. Ask the provider whether a payout with your reference exists.
>
> - It exists: mark the row sent.
> - The provider can definitively say it does not: send it.
> - You cannot tell: park it for a human and keep the funds reserved.
>
> This assumes the provider lets you attach your reference and search by it. Without that, park every old row.
>
> **Why `created_at`?** It is committed with the intent, so a crash cannot erase it, and it is never later than the first send. A "first attempted at" value written inside the relay's transaction would be rolled back by the crash.

### Retention Anchors

**Decision triggers**

- "Commit here, then tell another system" → outbox row plus relay.
- "Several copies pull independent jobs" → `FOR UPDATE SKIP LOCKED`.
- "Contenders must see each other's result" (balances, limits) → plain `FOR UPDATE` or another control from Chapter 3, never `SKIP LOCKED`.
- "Resending something old" → check how long the receiver can still recognise it.

**Invariants**

- `sent_at` is set only after an ack.
- Every committed message is sent, or is visibly unsent.
- One business event keeps one `message_id` forever.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "Publish then mark gives exactly once" | A crash between them sends again |
| "Mark first is safer because it avoids duplicates" | It can silently deliver nothing |
| "A lock means only one send" | A lock stops overlapping claims, not a resend after a crash |
| "Track the highest ID sent" | Late commits get skipped forever |

**Next:** ch06.it03 takes the receiving side: what a consumer must do with a repeat, and how to keep each order's messages in sequence.
