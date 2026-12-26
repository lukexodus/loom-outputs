## Effectively-Once Is an End-to-End Property

### Advance Organizer

**The incident.** A shop's finance dashboard shows $105 of revenue for Saturday. The shop's own order database says $65. No code raised an error. One $40 payment was delivered twice and added twice.

This chapter has given you tools against repeats: idempotent writes, deterministic event IDs, unique constraints, conditional upserts and atomic commits. This unit puts them together and asks one question of a whole pipeline: **if anything happens twice, anywhere, does any result change?**

Two refreshers:

- **The sender can never be sure:** when no reply arrives, the sender cannot tell whether the request or the reply was lost, so it must risk either losing the message or repeating it.
- **Commit data and progress together:** save the output and the record of how far you have read in one transaction, so that a crash cannot separate them.

Three terms used below:

- A **messaging system** is a program that holds messages and hands them to other programs.
- A **worker** is the program that receives a message and does something with it.
- **Redelivery** means the messaging system hands over the same message again because it never heard that the work was done.

> [!question] Entry Prediction  
> A team switches on the "exactly-once" setting in their messaging system. Their worker receives a $40 payment, runs `cents = cents + 4000` in a separate PostgreSQL database, commits, and then **crashes before telling the messaging system it finished**. Revenue started at 0. What is it after the worker restarts? Write down a number and a reason.

> [!check]- Answer & Why  
> **8000 cents ($80)** is the result to expect. The messaging system never heard "done", so it hands the payment over again. The database has no memory that this payment was already added, so it adds it again. The setting controls what happens inside the messaging system. It does not undo or recognize a commit made in your database.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow one payment

Payment 501 ($40) travels from the shop's database to everything that uses it. At each numbered hop, something can happen twice.

```mermaid
flowchart LR
    A["Order database"] -->|"1. extract script sends"| B["Messaging system"]
    B -->|"2. delivers"| C["Worker"]
    C -->|"3. writes"| D[("Analytics database")]
    D -->|"4. rebuild job"| E["Dashboard and ML features"]
    C -->|"5. requests receipt"| F["Email service"]
    C -->|"6. adds order text"| G["Search index for AI assistant"]
```

#### Representational: audit every hop

| Hop | What can repeat | Damage if nothing stops it | What absorbs it |
| --- | --- | --- | --- |
| 1 | The script retries, or its overlap window re-reads a row | Two messages for one payment | A **deterministic event ID** (`payment-501-captured`) on both copies, so later steps can recognize them |
| 2 | Redelivery | The worker runs twice | Nothing here. Hops 3, 5 and 6 must cope |
| 3 | The same write is attempted again | Revenue added twice | A record of applied IDs, committed with the addition |
| 4 | The rebuild job is rerun | Appended summary rows | Full refresh with atomic publish, which *replaces* the output |
| 5 | The email request is sent again | Customer gets two receipts | The email service must recognize the ID |
| 6 | The text is added again | The assistant retrieves duplicates | Upsert by document ID |

Hop 2 shows the central idea. You do not have to stop every repeat from **happening**. You have to stop every repeat from **mattering**.

#### Concept 1: the deduplication ledger

Some writes are already idempotent. "Set order 1001 to paid" can use an upsert. But "add 4000 to Saturday's total" is an increment, so repeating it changes the answer.

A **deduplication ledger** is a table listing the IDs of events that have already been applied. It has a unique constraint on the ID. The worker records the ID and applies the change **in the same transaction**.

**Worked example.** Save this as `ledger.py` and run `python ledger.py` in a terminal. It uses SQLite, a small database that comes with Python.

```python
import sqlite3

db = sqlite3.connect("shop.db")
db.executescript("""
CREATE TABLE IF NOT EXISTS processed_events (event_id TEXT PRIMARY KEY);
CREATE TABLE IF NOT EXISTS daily_revenue (day TEXT PRIMARY KEY,
                                          cents INTEGER NOT NULL);
""")

def apply_payment(event):
    with db:  # one transaction: COMMIT on success, ROLLBACK on exception
        cur = db.execute(
            "INSERT INTO processed_events (event_id) VALUES (?) "
            "ON CONFLICT (event_id) DO NOTHING",
            (event["event_id"],),
        )
        if cur.rowcount == 0:      # the ID was already there
            return "duplicate"
        db.execute(
            "INSERT INTO daily_revenue (day, cents) VALUES (?, ?) "
            "ON CONFLICT (day) DO UPDATE SET cents = cents + excluded.cents",
            (event["day"], event["cents"]),
        )
    return "applied"

a = {"event_id": "payment-501-captured", "day": "2026-12-26", "cents": 4000}
b = {"event_id": "payment-502-captured", "day": "2026-12-26", "cents": 2500}

for event in (a, b, a):            # payment A is delivered twice
    print(apply_payment(event))

print(db.execute("SELECT day, cents FROM daily_revenue").fetchall())
```

The first run prints `applied`, `applied`, `duplicate`, then `[('2026-12-26', 6500)]`. Run it again and all three print `duplicate`, while the total stays at 6500.

Why each step is there:

1. **`with db:`** makes the ledger row and the revenue change succeed or fail together.
2. **Insert the ID first** and let the unique constraint decide. A separate "look, then insert" lets two workers both see "not there".
3. **`rowcount == 0`** means this event already took effect, so the worker skips the addition. It can still safely reply "done".
4. **The addition** runs only for a new ID, which makes a non-idempotent write safe to retry.

#### The crash that used to double revenue

```mermaid
sequenceDiagram
    participant M as Messaging system
    participant W as Worker
    participant D as Database
    M->>W: payment 501, attempt 1
    W->>D: record ID and add 4000, then COMMIT
    Note over W: Crash before replying
    M->>W: payment 501, attempt 2
    W->>D: try to record the same ID
    D-->>W: 0 rows inserted
    W-->>M: done, nothing added
```

If the crash happens *before* the commit, both changes roll back, and attempt 2 applies them normally. Either side of the commit gives the same total.

#### Abstract: the rule

**Effectively-once processing** means that events may be delivered and processed more than once, but the results are the same as if each had taken effect exactly once.

$$
\text{results with repeats} = \text{results with each event applied once}
$$

You build it from two parts:

$$
\text{at-least-once delivery} + \text{every effect absorbs repeats}
$$

The first part prevents loss. The second prevents double-counting. "Every" is what makes this **end-to-end**: one unprotected effect breaks the promise for that result, however good the other hops are.

---

### First-Principles Mechanism & Misconceptions

#### Why the protection belongs at the effect

A repeat can be created at any point *before* an effect. A filter near the start of the path cannot catch a redelivery created after it. The check that does catch it sits where the change is made, and commits with that change.

Repeats are also not only accidents. You create them on purpose when you use an overlap window, move a cursor backward to recover lost data, or backfill (reprocess past data). Effectively-once behavior is what makes those recovery actions safe.

#### Misconception 1: "Exactly-once delivery just happens"

> [!question] Predict  
> Your network is reliable 99.99% of the time, and your script sends each event once, then retries only on a timeout. Can you skip the idempotent sink?

> [!check]- Answer & Why  
> **Refute:** No. A timeout does not say whether the sink committed. If it did commit and only the reply was lost, your retry is a duplicate. A reliable network makes this rarer, not impossible, and millions of events give rare cases many chances.
>
> **Repair:** Assume each event can arrive more than once, and make the sink absorb it.

#### Misconception 2: "The messaging system's exactly-once setting covers my database"

> [!question] Predict  
> Which of these can such a setting roll back: a message stored in the messaging system, a PostgreSQL row, a sent email?

> [!check]- Answer & Why  
> **Refute:** At most the first. Apache Kafka, a popular messaging system, is one example. Its exactly-once features can protect messages and reading progress **stored in Kafka**. Your PostgreSQL commit and your email are outside that transaction.
>
> **Repair:** Ask of any "exactly-once" claim: *exactly-once for which reads and writes?* Protect everything outside that boundary yourself.

#### Concept 2: the non-idempotent side effect

A **side effect** is a change a step makes to the world beyond computing a value. A **non-idempotent side effect** is one where doing it twice differs from doing it once: sending an email, charging a card, appending a line to a file.

A database ledger cannot fully protect an outside action, because `ROLLBACK` cannot unsend an email.

| Order of steps | Crash between them causes |
| --- | --- |
| Send, then record "sent" | A second email on retry (at-least-once) |
| Record "sent", then send | No email at all (at-most-once) |

Your options, best first:

1. **Make the action idempotent.** Overwrite `report-2026-12-26.csv` instead of appending to a file. Upsert a search document by ID.
2. **Have the receiver deduplicate.** Send an **idempotency key**, which is your deterministic event ID attached to the request. This works only if the receiver documents that it remembers keys, and only for as long as it remembers them.
3. **Choose your failure.** If neither is possible, you cannot promise effectively-once for that action. Decide whether a missed action or a repeated one is less harmful, and write that down.

#### Boundary conditions that break a good design

- **The ID changes.** A new producer version sends `501-captured` instead of `payment-501-captured`. The field is still a required string, so a type-based compatibility check passes. The ledger sees a new event. **The meaning and format of an ID are part of the schema promise.**
- **The ledger forgets.** If you delete ledger rows after 7 days, a 30-day replay can add old payments again. Keep IDs at least as long as a repeat can arrive.
- **A backfill meant to correct.** If your code computed revenue wrongly, replaying through the ledger skips every known ID, so nothing gets fixed. Instead, recompute the affected days from deduplicated source events and atomically replace them. The same inputs and code then give the same output on every run.
- **An event never arrives.** A ledger handles extras, not absences. Polling `updated_at` still misses hard-deleted rows and leaves ghost rows.
- **The source records it twice.** If the shop app creates two payment rows for one purchase, the pipeline sees two valid events. That must be prevented at the source.

---

### Contrasting Cases

| Design | What repeats | Result | Effectively-once? |
| --- | --- | --- | --- |
| **A.** Upsert each order by `order_id`, only if the version is newer | An old "paid" after "refunded" | Stays refunded | **Yes**, with no ledger needed |
| **B.** Increment revenue, ledger in the same transaction | The same payment | Total unchanged | **Yes** |
| **C.** Increment with no ledger, "exactly-once" messaging switched on | Redelivery after database commit | Total too high | **No** |
| **D.** Commit ledger row, then separately commit the increment | Crash between commits | Retry is skipped, payment lost | **No** |
| **E.** Plain upsert of status, no version check | An old "paid" after "refunded" | Goes back to paid | **No** |

**A versus E** is subtle. "Set status to paid" is idempotent when repeated immediately. After a newer change, replaying it undoes that change. Replay safety must hold for the **sequence**, so A adds a version guard:

```sql
INSERT INTO orders (order_id, status, version) VALUES (?, ?, ?)
ON CONFLICT (order_id) DO UPDATE
SET status = excluded.status, version = excluded.version
WHERE excluded.version > orders.version;
```

**Why a row count misses C.** With the duplicate, `daily_revenue` still has one row for Saturday. Only the value is wrong: $105 instead of $65. A check comparing the sink's total with the source's `SUM` would detect it. Detection still does not prevent it.

#### Faded example: now you finish the audit

A refund event, `refund-77-issued`, has four effects. The first is done for you.

| Effect | Protection |
| --- | --- |
| Subtract the amount from daily revenue | Ledger row and subtraction in one transaction, because subtraction is an increment by a negative number |
| Set the order status to refunded | ? |
| Ask an email service, which accepts idempotency keys, to notify the customer | ? |
| Append a line to `refunds.csv` | ? |

> [!question] Fill in the three blanks  
> For each, name the protection and say why it works.

> [!check]- Answer & Why
>
> - **Status:** a conditional upsert with a per-order version. It stops older events from overwriting newer state.
> - **Email:** send `refund-77-issued` as the idempotency key. The service, not your database, is where the second send can be recognized.
> - **CSV file:** stop appending. Regenerate the whole file from the deduplicated refunds table and replace it in one step. A ledger row cannot commit atomically with a file append.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the ledger insert and the business change need one transaction. What goes wrong in each order if they are committed separately?

> [!check]- Answer & Why  
> **Ledger first:** a crash leaves the ID recorded but the change missing. The retry is skipped, so data is lost. **Change first:** a crash leaves the change applied but the ID unrecorded. The retry applies it again. One transaction removes the in-between state.

> [!question] 2. Discrimination  
> Which of these are effectively-once?
>
> - (a) "Set stock to 12" events, applied only when their version is newer.
> - (b) Check the ledger, send an SMS through a service with no idempotency keys, then record the ID.
> - (c) Ledger and `stock = stock - 1` in one transaction, but the sender creates a new random ID on every attempt.

> [!check]- Answer & Why  
> **Only (a).** It assigns a value and rejects stale versions. In (b), a crash after sending and before recording sends a second SMS. In (c), the transaction is sound, but a retry looks like a new event, so stock drops twice.

> [!question] 3. Novel transfer  
> A gym app's check-in events (i) increment a monthly visit count used as an ML feature and (ii) trigger a "free class earned" SMS. The SMS service has no idempotency keys. The ledger keeps 7 days. An engineer replays the last 30 days. What can break, and how would you redesign it?

> [!check]- Answer & Why  
> **Count:** check-ins whose IDs were pruned are counted again, inflating the feature. Either keep IDs longer than the replay can reach, or store check-ins uniquely by ID, recompute the counts from them, and atomically replace the results.
>
> **SMS:** old messages may be sent again. Turn off notifications during the replay, and keep a permanent record with a unique constraint on member and reward. That still leaves a crash window during a live send. Recording first risks a missed SMS. Sending first risks a repeated one. State which you accept, because this effect cannot be promised effectively-once.

> [!question] 4. Spiral link  
> Your worker asks the email service to send a receipt and times out. What does the worker know, and what makes a retry safe?

> [!check]- Answer & Why  
> It does **not** know whether the email was sent. The request may have been lost, the reply may have been lost, or the service may still be working. A retry is safe only if repeating the request has no extra effect, for example because the service deduplicates on the same deterministic key.

---

### Retention Anchors

**Primitives**

- **Effectively-once:** repeats may happen, but results match applying each event once.
- **Deduplication ledger:** unique event IDs, committed together with the change they guard.
- **Non-idempotent side effect:** an action whose repetition changes the outcome.

**Causal edges**

- Lost reply → sender cannot know → retry → possible duplicate.
- Stable ID + unique ledger + one transaction → duplicate increment is skipped.
- Outside action → database rollback cannot undo it → the receiver must deduplicate, or you choose between missing and repeating.
- One unprotected effect → the end-to-end promise fails there.

**Refuted**

- "Exactly-once delivery happens by itself." Sinks must absorb repeats.
- "The messaging setting protects everything." It stops at the boundary of what that system controls.
- "Row counts match, so the data is right." A double increment adds no row.

**The audit question:** *For each arrow out of this step, what happens if it fires twice, late, or again next month?*
