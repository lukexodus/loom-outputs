## Idempotence: Making Repeats Harmless

### Advance Organizer

**Where you are.** You know that state is a fold over the log: start with an initial value, then apply each log entry in order, like an accumulator loop.

**What you need from earlier units:**

- A **primary key** stops a table from holding two rows with the same key value.
- A **timeout** tells you that no reply arrived. It does not tell you whether the work happened.
- Retrying after a timeout can therefore do the same work twice.

**The problem.** Retrying is necessary, because the first attempt may never have arrived. But if it did arrive, the retry can corrupt your data. This unit shows how to make retrying safe.

An **event** here means a record saying that something should be applied or has happened, such as "deposit 50 into account A". Its contents are often called the **payload**.

---

> [!question] Entry Prediction  
> Account A holds 100. A program sends `{"account": "A", "amount": 50}`, gets no reply, and sends it again. Both copies arrive.
>
> 1. What is the balance if the receiver adds every message it gets?
> 2. Could the receiver safely use the rule "ignore a message identical to an earlier one"?

> [!check]- Answer & Why
>
> 1. **200**, although the person deposited only 50. Each arrival ran the addition.
> 2. **No.** A person can make two real deposits of 50 into account A. Those messages look identical to a retry, so the rule would throw away real money. The contents alone do not say whether this is *the same action again* or *a new action that looks alike*.

---

### Concrete-to-Abstract Model

#### Case: two ways to say "make it 150"

Start with a balance of 100 and run each instruction twice.

| Instruction | Start | After 1st run | After 2nd run | Safe to repeat? |
| --- | --- | --- | --- | --- |
| Set balance to 150 | 100 | 150 | 150 | Yes |
| Add 50 to balance | 100 | 150 | 200 | No |

An operation is **idempotent** if applying it twice in a row leaves the same state as applying it once. Treat the operation as a function $f$ from the old state to the new state. Then for every state $s$:

$$
f(f(s)) = f(s)
$$

"Set to 150" passes because its result ignores the old balance. "Add 50" fails because it builds on the old balance, which already includes the first run.

#### Sorting common database operations

| Operation | Idempotent? | Why |
| --- | --- | --- |
| `SET balance = 150` | Yes | Same final value each time |
| `SET balance = balance + 50` | No | Each run adds again |
| `DELETE` the row with key 7 | Yes | The row is gone after one run and stays gone |
| `INSERT` into a table with no unique key | No | Each run adds another row |
| Append an entry to a log | No | Each run adds another entry at a new offset |

Idempotence is about the **state left behind**, not the message you get back. The first `DELETE` reports one row removed and the second reports zero, yet the table is the same.

#### Why not turn everything into "set"?

Suppose two senders both read a balance of 100. One wants to deposit 50 and sends "set to 150". The other wants to deposit 80 and sends "set to 180". Whichever arrives last overwrites the other. You have traded a duplicate for a **lost update**.

So we often need to keep "add 50" and make repeats of it detectable.

#### Give each action a name

A **stable event ID** is a label given to an action **once, when it is first created**, and reused unchanged on every retry and replay.

```python
# uuid4() makes a long random label that is practically never repeated
event = {"event_id": str(uuid4()), "account": "A", "amount": 50}  # made ONCE

for attempt in range(3):
    try:                      # attempt the send
        send(event)           # same dictionary, same ID, every attempt
        break                 # reply received: stop
    except TimeoutError:      # no reply: outcome unknown
        pass                  # go round again
```

| Where the ID is made | Does a retry carry the same ID? |
| --- | --- |
| By the sender, before the first attempt | Yes |
| By the sender, inside the retry loop | No, each attempt looks new |
| By the receiver, when a message arrives | No, each arrival looks new |

If the sender might crash and restart, it must save the ID before the first send, or be able to recreate exactly the same ID from something permanent, such as an order's payment number.

**Deduplication** means remembering which IDs have been applied and skipping any event whose ID is already remembered.

#### The structure

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver program
    participant D as Postgres
    S->>R: add 50, ID dep-7f3a
    R->>D: one transaction, record ID and add 50
    D-->>R: committed, balance 150
    R--xS: reply lost
    Note over S: Timeout, outcome unknown
    S->>R: retry with the same ID dep-7f3a
    R->>D: one transaction, record ID and add 50
    D-->>R: ID already recorded, balance stays 150
    R-->>S: success
```

The receiver answers the duplicate with **success**. The requested work is done, and an error could make the sender keep retrying.

**Invariant** (a statement that must always stay true):

> An event's effect is in the saved state **if and only if** its ID is in the saved memory of applied IDs.

A **transaction** (a group of changes that all commit or all roll back) keeps this true: the ID and the effect are saved together.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: fold a log that contains a repeat

The balance starts at 100. In Python, a `set` is a collection that holds each value once and can check whether a value is in it. `continue` skips to the next entry.

```python
balance = 100
seen = set()
for event in log:
    if event["event_id"] in seen:
        continue                        # already applied: skip
    balance = balance + event["amount"]
    seen.add(event["event_id"])
```

| Offset | Event ID | Amount | Already seen? | Balance after | Reason |
| --- | --- | --- | --- | --- | --- |
| 0 | e1 | +50 | No | 150 | First deposit |
| 1 | e2 | +50 | No | 200 | Same payload, **different action** |
| 2 | e1 | +50 | Yes | 200 | Retry of the first deposit |
| 3 | e3 | -30 | No | 170 | A withdrawal |

Offsets 0, 1, and 2 carry the same account and amount. Only the ID shows that offset 1 is real and offset 2 is a repeat.

This version keeps `balance` and `seen` in memory. A crash loses both together, so replaying the whole log from a balance of 100 rebuilds them correctly. Once the balance is saved on disk, the IDs must be saved with it.

#### Worked example 2: the same rule in Postgres

```sql
CREATE TABLE accounts (
    account_id text PRIMARY KEY,
    balance    integer NOT NULL
);
CREATE TABLE applied_events (
    event_id text PRIMARY KEY        -- the memory of applied IDs
);
INSERT INTO accounts VALUES ('A', 100);
```

Apply one deposit:

```sql
BEGIN;
WITH new_event AS (
    INSERT INTO applied_events (event_id)
    VALUES ('dep-7f3a')
    ON CONFLICT (event_id) DO NOTHING
    RETURNING event_id
)
UPDATE accounts
SET balance = balance + 50
WHERE account_id = 'A'
  AND EXISTS (SELECT 1 FROM new_event);
COMMIT;
```

| Piece | What it does | Why it is there |
| --- | --- | --- |
| `WITH new_event AS (...)` | Gives the inner statement's returned rows a temporary name | Lets the update see whether the ID was new |
| `ON CONFLICT ... DO NOTHING` | If the ID exists, inserts nothing and raises no error | A repeat is expected, not a failure |
| `RETURNING event_id` | Hands back only a row that was actually inserted | One row means new, no rows means repeat |
| `EXISTS (...)` | True only if `new_event` has a row | Applies the deposit only for a new ID |
| `BEGIN ... COMMIT` | Marks the transaction | ID and balance are saved together |

(A single Postgres statement like this is already atomic. `BEGIN` and `COMMIT` make the boundary visible.)

**Run it yourself twice.** The first run reports `UPDATE 1` and the second `UPDATE 0`. The balance is 150 both times.

The primary key also covers copies arriving **at the same moment**. With Postgres's default settings, the second insert waits for the first transaction. If the first commits, the second does nothing. If it rolls back, the second proceeds. A separate "look for the ID, then insert it" in your program would leave a gap where both copies see "not found".

This sketch assumes account A exists. If it did not, the ID would be saved with no deposit, so production code should treat a new ID that updates no account as an error and roll back.

> [!question] Check: rebuilding from the log  
> Someone resets all balances to their starting values and replays the whole log to rebuild them. They leave `applied_events` untouched. What happens?

> [!check]- Answer & Why  
> Every logged event that was applied before is skipped, so its balance stays at the starting value. The memory says "already done" about effects that the reset erased, which breaks the invariant. Reset the balances **and** the applied IDs together before replaying.

#### Faded example: loyalty points

Mia starts with 10 points. The log holds these entries in order, each worth +5: `r1, r2, r1, r3, r2`.

> [!question] Complete the two blanks and predict the result
>
> 
>
```sql
WITH new_event AS (
    INSERT INTO applied_events (event_id)
    VALUES (:id)          -- :id stands for the current entry's ID
    ON CONFLICT (event_id) DO ________
    RETURNING event_id
)
UPDATE members
SET points = points + 5
WHERE name = 'mia'
  AND ________ (SELECT 1 FROM new_event);
```
>
> 1. Fill both blanks.
> 2. What are Mia's final points?
> 3. If you removed the last condition entirely, what would happen?

> [!check]- Answer & Why
>
> 1. `NOTHING` and `EXISTS`.
> 2. **25.** There are three distinct IDs (`r1`, `r2`, `r3`), so $10 + 3 \times 5 = 25$.
> 3. Mia would get **35**. The ID table would still hold each ID once, but the update would run its addition for all five entries. Remembering IDs protects nothing unless the effect **depends on** whether the ID was new.

#### Misconception repair

**"Idempotent means the code runs only once."**  
The code can run any number of times. Your second Postgres run really executed, and it reported `UPDATE 0`. `SET balance = 150` even writes the value again. What idempotence promises is that the extra runs do not change the resulting state further.

**"Identical payloads are duplicates, so event IDs are unnecessary."**  
Offsets 0 and 1 in the worked trace were identical payloads for two real deposits. The reverse can also happen: a retry may differ in some detail, such as a "sent at" time, while still being the same action. Sameness of **action** is what matters, and the stable ID records it.

#### Where the protection stops

**1. The memory must last long enough.** Suppose you delete IDs older than 7 days to save space. A repeat arriving on day 8 finds no record and is applied again. Keep IDs longer than the latest time any retry or replay could deliver that event.

**2. It does not put updates in order.** A customer changes city to Cebu (event `c1`), then to Davao (event `c2`). `c1` is delayed and arrives last.

| Arrival | ID new? | Stored city |
| --- | --- | --- |
| `c2`: set city to Davao | Yes | Davao |
| `c1`: set city to Cebu | Yes | **Cebu (wrong)** |

Both operations are idempotent and neither is a duplicate. Rejecting the older change needs a separate ordering rule, for example a version check like the one in compare-and-swap.

**3. It covers only what commits together.** Postgres can save an ID and a balance atomically. It cannot include sending an email in that transaction. A crash between sending the email and saving the ID can still send it twice.

---

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Explain the cause  
> A colleague saves the event ID in its own transaction, commits, and then updates the balance in a second transaction. What goes wrong if the program crashes between them and the event is retried? Would reversing the order fix it?

> [!check]- Answer & Why  
> **ID first:** the ID is remembered but the balance never changed. The retry is skipped, so the deposit is **lost**.
>
> **Balance first:** the balance changed but the ID was not saved. The retry looks new, so the deposit is applied **twice**.
>
> Reordering only swaps one failure for the other. The ID and effect must commit in **one transaction**, so a crash leaves both or neither.

> [!question] 2. Sort and repair  
> A shop pipeline may retry any of these. Which are idempotent? Propose a fix for each unsafe one.
>
> - A. Set the pen stock to 40.
> - B. Subtract 1 from the pen stock.
> - C. Insert a row into `sales_history`, which has no unique key.
> - D. Delete cart number 9.
> - E. Set `last_checked = now()`, where `now()` reads the database's current time.

> [!check]- Answer & Why  
> **A and D are idempotent.** Their final state does not build on the previous run.
>
> **B is unsafe** because each run subtracts again. Record a stable event ID and subtract only if it is new, in one transaction.
>
> **C is unsafe** because each run adds a row. Add an `event_id` column with a unique constraint and insert with `ON CONFLICT DO NOTHING`. The history row then serves as its own memory.
>
> **E is unsafe** because a later retry reads a later time. Record the check time once, carry it inside the event, and set that value.
>
> These fixes stop repeats. A delayed older "set to 40" could still overwrite a newer value, because ordering is a separate problem.

> [!question] 3. Debug a design  
> A teammate proposes using each entry's **log offset** as its event ID. Does this stop double application when (a) your program replays part of the same log onto saved state, and (b) a sender times out and appends the same deposit a second time?

> [!check]- Answer & Why  
> **(a) Yes**, as long as it is the same log and the applied offsets are still remembered. A replayed entry has the same offset as before.
>
> **(b) No.** The retried append creates a second entry with a **new offset**, so it looks like a new action. The sender must put its own stable ID inside the entry, created before the first append.
>
> An offset names a *position in the log*. A stable event ID names an *action*.

---

### Retention Anchors

**Core primitives**

- **Idempotent operation:** applying it twice leaves the same state as once, $f(f(s)) = f(s)$.
- **Stable event ID:** created once per action and reused on every retry and replay.
- **Deduplication:** remember applied IDs and skip repeats.

**Causal edges**

- Lost reply → retry → the same action may arrive twice.
- "Add" builds on old state → a repeat adds again.
- Stable ID + remembered IDs → the repeat is recognized.
- ID and effect in one transaction → a crash cannot separate them.

**Boundary conditions**

- Protection lasts only while the IDs are remembered.
- Deduplication does not fix out-of-order updates.
- Effects outside the transaction can still repeat.
- When rebuilding state from the start, reset the state and its ID memory together.

**Next:** Kafka as a Durable Log (One Partition).
