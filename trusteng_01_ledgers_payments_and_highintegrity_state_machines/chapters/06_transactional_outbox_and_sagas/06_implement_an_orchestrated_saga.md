## Implement an Orchestrated Saga

### Advance Organizer

**Goal.** Build the part of a system that drives a multi-step purchase from start to finish, and that picks up correctly if the program dies between any two steps.

**What you already have**

- **Guarded transition:** you change a state with `UPDATE ... WHERE state = <expected>`, and the number of rows affected tells you whether you won.
- **Idempotent consumer:** an inbox table lets a message arrive twice and take effect once.
- **Saga:** a chain of local commits, where earlier steps are undone by compensating actions, up to a point of no return.

**When this procedure applies.** Use it when one business action spans several systems that cannot commit together, such as your database, a seat service and a payment provider. Two-phase commit is not an option here, because a typical payment API gives you no "prepare and wait for my decision" step. If every write lives in one database, use one transaction instead.

**Three new ideas**

- **Orchestration versus choreography:** either one component tells each service what to do next (that component is the **orchestrator**), or each service reacts to the others' events on its own.
- **Persisted saga state:** the workflow's current position is a row in a database.
- **Resume after crash:** a restarted program reads that row and carries on.

#### The running scenario

A buyer pays USD 50.00 (`5000` minor units) for a course with limited seats. The platform keeps a 10% fee (`500`), and the instructor is owed the rest (`4500`). The steps are: reserve a seat, charge the buyer, grant access.

A first attempt often looks like this:

```python
def buy_course(order):
    reserve_seat(order)
    try:
        charge_card(order)        # external payment provider
        grant_access(order)       # entitlement service
        post_sale(order)          # ledger entry
    except Refused:
        undo_what_was_done(order)
```

> [!question] Entry Prediction  
> The server loses power just after `charge_card` succeeds and before `grant_access` runs. It restarts a minute later. What happens to the buyer's money, the seat and the course access?

> [!check]- Answer & Why  
> The buyer is charged, the seat stays reserved, and access is never granted. The `except` block does not run, because a dead process runs no code.
>
> **Why:** the knowledge "I have charged and still need to grant" existed only in the running program, as *which line it was on*. The restart begins with empty memory. Running `buy_course` again from the top might reserve a second seat or charge a second time.
>
> A second problem: many providers report the final result later, by webhook. That webhook may reach a different process, which has no paused function waiting for it.

**Refute this now:** "The orchestrator can track progress in memory." A variable, a dictionary or a paused function all vanish with the process. Progress that must survive a crash has to be committed.

---

### Conceptual Why + Worked Example

#### First choice: who knows what comes next?

| Question | Orchestration | Choreography |
| --- | --- | --- |
| Who decides the next step? | One orchestrator | Each service, reacting to events |
| "Where is order 42?" | Read one row | Piece it together from several services |
| Who notices that nothing happened? | The orchestrator checks overdue rows | Nobody, unless you build a watcher |
| Where are the undo rules? | One transition table | Spread across services |
| Main cost | A central component to run | The overall flow is hard to see |

**Refute this too:** "Choreography removes the need to know where a workflow stands." It removes the central decision maker, not the need. A buyer can still be charged with no access because one event never produced a reaction. To detect that, something must record what has happened for that order and what is overdue.

We choose **orchestration**, since this flow moves money and has an undo path.

#### Step 1: Draw the orchestrator as a state machine

Name one state for each thing you are **waiting for**, plus the terminal states.

```mermaid
stateDiagram-v2
    [*] --> RESERVING: start
    RESERVING --> CHARGING: seat_reserved
    RESERVING --> CANCELLED: seat_refused
    CHARGING --> GRANTING: charge_succeeded
    CHARGING --> RELEASING: charge_declined
    GRANTING --> COMPLETED: access_granted
    GRANTING --> REFUNDING: access_refused
    REFUNDING --> RELEASING: refund_succeeded
    RELEASING --> CANCELLED: seat_released
    COMPLETED --> [*]
    CANCELLED --> [*]
```

Each arrow needs **evidence**: a definite answer from the service that did the work. A timeout is not an arrow, because the outcome is unknown.

The **point of no return** is `access_granted`. Before it, a refusal sends the saga backwards. After it, the saga is complete.

#### Step 2: Decide what money moves on which arrow

Debits are positive and credits negative. `buyer_held_funds` is a liability: money we have taken but not yet earned or passed on.

| On this event | `provider_receivable` | `buyer_held_funds` | `seller_payable` | `platform_fee_revenue` |
| --- | --- | --- | --- | --- |
| `charge_succeeded` | +5000 | −5000 |  |  |
| `access_granted` |  | +5000 | −4500 | −500 |
| `refund_succeeded` | −5000 | +5000 |  |  |

Every row sums to zero. No entry is ever edited, so a refund is a new entry. There is no hand-edited balance column as the source of truth, and there are no floating-point amounts.

#### Step 3: Persist the saga

Assumptions: PostgreSQL, Python with `psycopg` 3 (connection opened with `autocommit=True` and `row_factory=dict_row`), and the saga and ledger in the same database. The caller is already authenticated, and webhook signatures are already verified.

```sql
CREATE TABLE purchase_saga (
    order_id      text PRIMARY KEY,           -- one saga per purchase intent
    buyer_id      text    NOT NULL,
    seller_id     text    NOT NULL,
    currency      text    NOT NULL,
    amount_minor  bigint  NOT NULL CHECK (amount_minor > 0),
    fee_minor     bigint  NOT NULL CHECK (fee_minor > 0 AND fee_minor < amount_minor),
    state         text    NOT NULL CHECK (state IN ('RESERVING','CHARGING',
                  'GRANTING','REFUNDING','RELEASING','COMPLETED','CANCELLED')),
    attempts      integer NOT NULL DEFAULT 0,
    next_check_at timestamptz NOT NULL DEFAULT now() + interval '30 seconds'
);

CREATE TABLE saga_history (                   -- append-only audit of accepted events
    order_id    text NOT NULL REFERENCES purchase_saga,
    event       text NOT NULL,
    recorded_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (order_id, event)
);

CREATE TABLE inbox  (event_id text PRIMARY KEY);

CREATE TABLE outbox (
    id       bigserial PRIMARY KEY,
    order_id text NOT NULL REFERENCES purchase_saga,
    command  text NOT NULL,                   -- "please do this step"
    idem_key text NOT NULL,                   -- same on every resend
    sent_at  timestamptz
);

CREATE TABLE escalation (                     -- queue a person reviews
    order_id text NOT NULL,
    detail   text NOT NULL,
    PRIMARY KEY (order_id, detail)
);
```

**Why store `fee_minor`?** A resumed saga must reuse the original decision. If the fee rate changes while an order is in flight, recalculating would give a different split.

#### Step 4: Start the saga

```python
def send(conn, order_id, command):
    conn.execute(
        "INSERT INTO outbox (order_id, command, idem_key) VALUES (%s, %s, %s)",
        (order_id, command, f"{order_id}:{command}"))

def start(conn, order_id, buyer_id, seller_id, currency, amount_minor):
    fee_minor = (amount_minor + 5) // 10      # 10%, round half up, decided once
    with conn.transaction():
        cur = conn.execute(
            """INSERT INTO purchase_saga (order_id, buyer_id, seller_id,
                   currency, amount_minor, fee_minor, state)
               VALUES (%s, %s, %s, %s, %s, %s, 'RESERVING')
               ON CONFLICT (order_id) DO NOTHING""",
            (order_id, buyer_id, seller_id, currency, amount_minor, fee_minor))
        if cur.rowcount == 1:                 # a retried request starts nothing new
            send(conn, order_id, "reserve_seat")
```

**Why one transaction?** The row says "I am waiting for a seat" and the outbox says "ask for a seat". Committing only one would leave either a saga that waits forever or a request nobody is tracking. (In production, also compare a request fingerprint, so a reused `order_id` with a different amount is rejected.)

The separate relay process reads unsent outbox rows, adds the amount and currency from the saga row, and delivers them.

#### Step 5: Advance on each event

`post_entry(conn, reference, currency, lines)` is your single posting function, and it enforces a unique business reference.

```python
def post_hold(conn, s):
    post_entry(conn, f"{s['order_id']}:hold", s["currency"], [
        ("provider_receivable",  s["amount_minor"]),
        ("buyer_held_funds",    -s["amount_minor"])])

def post_split(conn, s):
    seller = s["amount_minor"] - s["fee_minor"]      # the parts must add up
    post_entry(conn, f"{s['order_id']}:split", s["currency"], [
        ("buyer_held_funds",                  s["amount_minor"]),
        (f"seller_payable:{s['seller_id']}", -seller),
        ("platform_fee_revenue",             -s["fee_minor"])])

def post_refund(conn, s):
    post_entry(conn, f"{s['order_id']}:refund", s["currency"], [
        ("buyer_held_funds",     s["amount_minor"]),
        ("provider_receivable", -s["amount_minor"])])

# (state, event): (next state, posting, next command)
TRANSITIONS = {
  ("RESERVING", "seat_reserved"):    ("CHARGING",  None,        "charge"),
  ("RESERVING", "seat_refused"):     ("CANCELLED", None,        None),
  ("CHARGING",  "charge_succeeded"): ("GRANTING",  post_hold,   "grant_access"),
  ("CHARGING",  "charge_declined"):  ("RELEASING", None,        "release_seat"),
  ("GRANTING",  "access_granted"):   ("COMPLETED", post_split,  None),
  ("GRANTING",  "access_refused"):   ("REFUNDING", None,        "refund"),
  ("REFUNDING", "refund_succeeded"): ("RELEASING", post_refund, "release_seat"),
  ("RELEASING", "seat_released"):    ("CANCELLED", None,        None),
}
```

The table is data. The handler below is the same for every row.

```python
class LostRace(Exception):
    pass

def escalate(conn, order_id, detail):
    conn.execute("INSERT INTO escalation VALUES (%s, %s) ON CONFLICT DO NOTHING",
                 (order_id, detail))

def handle(conn, event_id, order_id, event):
    with conn.transaction():
        # 1. Has this exact message been processed?
        cur = conn.execute(
            "INSERT INTO inbox VALUES (%s) ON CONFLICT DO NOTHING", (event_id,))
        if cur.rowcount == 0:
            return

        # 2. Read the position from the database, never from memory.
        s = conn.execute("SELECT * FROM purchase_saga WHERE order_id = %s",
                         (order_id,)).fetchone()
        move = TRANSITIONS.get((s["state"], event))

        # 3. No legal move: an old repeat, or a contradiction?
        if move is None:
            seen = conn.execute(
                "SELECT 1 FROM saga_history WHERE order_id = %s AND event = %s",
                (order_id, event)).fetchone()
            if seen is None:
                escalate(conn, order_id, f"{event} while {s['state']}")
            return
        next_state, posting, command = move

        # 4. Guarded transition.
        cur = conn.execute(
            """UPDATE purchase_saga
               SET state = %s, attempts = 0,
                   next_check_at = now() + interval '30 seconds'
               WHERE order_id = %s AND state = %s""",
            (next_state, order_id, s["state"]))
        if cur.rowcount == 0:
            raise LostRace()      # rolls everything back; message is redelivered

        # 5. History, money and next command commit together with the state.
        conn.execute("INSERT INTO saga_history (order_id, event) VALUES (%s, %s)",
                     (order_id, event))
        if posting:
            posting(conn, s)
        if command:
            send(conn, order_id, command)
```

**Why the guard in step 4?** Under READ COMMITTED, two workers can both read `CHARGING`. The second `UPDATE` waits for the first to commit, rechecks `state`, and changes no rows. A state check alone is enough here because this machine never returns to an earlier state.

#### Step 6: Resume

There is no special "recovery mode". A **sweeper** (a job that runs every few seconds) finds unfinished, overdue sagas and asks again for the step each one is waiting on.

```python
import random

COMMAND_FOR_STATE = {
    "RESERVING": "reserve_seat", "CHARGING": "charge", "GRANTING": "grant_access",
    "REFUNDING": "refund",       "RELEASING": "release_seat",
}

def sweep(conn):
    with conn.transaction():
        due = conn.execute(
            """SELECT order_id, state, attempts FROM purchase_saga
               WHERE state NOT IN ('COMPLETED', 'CANCELLED')
                 AND next_check_at <= now()
               LIMIT 100 FOR UPDATE SKIP LOCKED""").fetchall()
        for s in due:
            if s["attempts"] >= 10:
                escalate(conn, s["order_id"], f"no answer in {s['state']}")
            # exponential backoff with random jitter, capped at one hour
            delay = random.uniform(1, min(3600, 30 * 2 ** min(s["attempts"], 10)))
            send(conn, s["order_id"], COMMAND_FOR_STATE[s["state"]])
            conn.execute(
                """UPDATE purchase_saga SET attempts = attempts + 1,
                       next_check_at = now() + make_interval(secs => %s)
                   WHERE order_id = %s""", (delay, s["order_id"]))
```

Resending is safe only if every **participant** (a service that performs one step) is idempotent. On a repeated key it must not redo the work, but it **must report the stored result again**. Silently dropping the duplicate would leave the saga waiting forever.

For the payment provider, a small adapter queries before it acts, since providers often keep idempotency keys for only a limited time. The `provider` object here is an imaginary client.

```python
def on_charge_command(cmd):
    charge = provider.find_charge(reference=cmd.idem_key)
    if charge is None:
        charge = provider.create_charge(
            amount_minor=cmd.amount_minor, currency=cmd.currency,
            reference=cmd.idem_key, idempotency_key=cmd.idem_key)
    if charge.status in ("succeeded", "declined"):
        report(event_id=f"{cmd.idem_key}:{charge.status}",
               order_id=cmd.order_id, event=f"charge_{charge.status}")
    # still pending, or the call timed out: a webhook or a later sweep settles it
```

`report` delivers the event reliably to `handle`, through the adapter's own outbox.

#### See one resume happen

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant A as Payment adapter
    participant P as Provider
    Note over O: committed CHARGING and outbox row
    O->>A: charge, key ord-42 charge (via relay)
    A->>P: create charge with key
    P-->>A: succeeded
    Note over A: dies before reporting
    Note over O: sweeper finds CHARGING overdue
    O->>A: charge again, same key
    A->>P: look up by reference
    P-->>A: already succeeded
    A-->>O: charge_succeeded
    Note over O: commit GRANTING, posting, next command
```

#### Check every crash window

| Process dies... | What the database holds | How work continues |
| --- | --- | --- |
| Inside `start`, before commit | Nothing | The client retries the request |
| After commit, before the relay sends | Saga and unsent command | The relay sends it |
| After sending, before setting `sent_at` | Command looks unsent | Sent again; the key absorbs it |
| After the provider charged, before the report | `CHARGING` | Webhook or sweeper, then lookup |
| Inside `handle`, before commit | Old state, no inbox mark | Event is redelivered |
| Inside `handle`, after commit, before acknowledging | New state, inbox mark | Redelivery is ignored |

---

### Faded Example

A premium course adds a **coaching slot** from a booking service, after the charge and before access. Booking can be refused. Commands are `book_slot` and `cancel_slot`, and the events are `slot_booked`, `slot_refused` and `slot_cancelled`. Access remains the point of no return.

> [!question] Fill the blanks
>
> 
>
```text
("CHARGING",  "charge_succeeded") -> ("BOOKING", post_hold, "book_slot")
("BOOKING",   "slot_booked")      -> (____, ____, ____)
("BOOKING",   "slot_refused")     -> (____, ____, ____)
("GRANTING",  "access_refused")   -> (____, ____, ____)
("UNBOOKING", "slot_cancelled")   -> (____, ____, ____)
```
>
> Also: what must be added for the sweeper and the schema?

> [!check]- Answer & Why
>
> 
>
```text
("BOOKING",   "slot_booked")      -> ("GRANTING",  None, "grant_access")
("BOOKING",   "slot_refused")     -> ("REFUNDING", None, "refund")
("GRANTING",  "access_refused")   -> ("UNBOOKING", None, "cancel_slot")
("UNBOOKING", "slot_cancelled")   -> ("REFUNDING", None, "refund")
```
>
> Add `"BOOKING": "book_slot"` and `"UNBOOKING": "cancel_slot"` to `COMMAND_FOR_STATE`, and both states to the `CHECK` constraint.
>
> **Why:** a refused booking created nothing, so there is nothing to cancel. A refused grant comes *after* a successful booking, so undo the booking, then the charge, then the seat (reverse order). No posting happens on these rows because no money moves until the refund is confirmed. `handle` and `sweep` need no changes.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Treating a timeout as a refusal | You release the seat or refund while the step actually succeeded | Stay in the current state and query; move only on definite evidence |
| Participant has no idempotency key and no lookup | A resend may repeat the effect | Do not resend automatically; escalate |
| New code renames or removes a state | In-flight rows have no legal move | Keep old states handled until no saga is in them |
| Contradicting result, even after a terminal state | Records and reality disagree | Escalate; never overwrite history |
| State and outbox committed separately | A crash between them loses the next step | One transaction |

**Scope limit.** This unit assumes every compensation (`refund`, `release_seat`) eventually succeeds. The next unit examines what to do when one does not.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: wallet withdrawal  
> A user withdraws USD 20.00 (`2000`) from their wallet to a bank account. The steps are: hold the funds in your ledger, get approval from an external screening service, then send the money through an external payout provider, from funds you keep there (`payout_provider_funds`, an asset).
>
> Design: (a) the states, (b) the transition table with postings and commands, (c) what stops two simultaneous withdrawals from spending the same money, (d) what happens if the payout adapter dies right after the provider accepts the payout.

> [!check]- Answer & Why  
> **(a)** `SCREENING`, `PAYING`, `COMPLETED`, `CANCELLED`. The hold needs no waiting state, because it is local and commits together with saga creation.
>
> **(b)**
>
| State and event | Next | Posting | Command |
| --- | --- | --- | --- |
| start | `SCREENING` | wallet +2000, `payouts_pending` −2000 | `screen` |
| `SCREENING`, `approved` | `PAYING` | none | `send_payout` |
| `SCREENING`, `rejected` | `CANCELLED` | `payouts_pending` +2000, wallet −2000 | none |
| `PAYING`, `payout_succeeded` | `COMPLETED` | `payouts_pending` +2000, `payout_provider_funds` −2000 | none |
| `PAYING`, `payout_rejected` | `CANCELLED` | `payouts_pending` +2000, wallet −2000 | none |
>
> A successful payout is the point of no return.
>
> **(c)** In the `start` transaction, run an atomic conditional update on the materialized available balance: subtract `2000` only `WHERE available_minor >= 2000`, and continue only if one row changed. Reading the balance and then writing it in separate steps allows a double-spend. The stored balance is maintained in the same transaction as the journal entry and can be recomputed from it. If a retried request finds the saga already exists, it must not subtract again.
>
> **(d)** The saga stays in `PAYING`. A webhook arrives, or the sweeper resends with the same key and the adapter looks the payout up first. Do **not** release the hold on a timeout: the bank transfer may be on its way, and releasing would let the user spend the money twice.

> [!question] Transfer: the "no coordinator" proposal  
> A colleague suggests choreography: the seat service publishes `SeatReserved`, the payment service reacts by charging and publishes `ChargeSucceeded`, and the entitlement service reacts by granting. "Each service has an outbox and inbox, so we never need to track workflow position." One order has been charged for two days with no access. What is missing?

> [!check]- Answer & Why  
> Nothing records that the order **should** have reached access by a certain time. Outboxes and inboxes help deliver messages and absorb duplicates. They do not notice that an expected next event never happened, for example because no service subscribed correctly, or the entitlement service refused without anyone handling the refusal.
>
> Fix: either use an orchestrator, or add a tracker that consumes all the events, persists a state and deadline per order, and acts on overdue ones. The second option puts workflow position back in one place, which shows that choreography never removed the need for it. Choreography can still be a reasonable choice for short flows, provided someone owns this detection.

---

### Retention Anchors

**Decision triggers**

- Several systems, one business action, no shared commit: use a saga.
- Money or an undo path is involved: prefer orchestration.
- Waiting on anything outside your transaction: give that wait its own state.

**Invariants**

- The saga's position lives in the database.
- State change, history, ledger posting and next command commit together.
- Each step keeps one idempotency key across all resends.
- Every non-terminal state has someone who will look at it again.
- Ledger entries balance to zero per currency, using integer minor units.

**Error traps**

- "The `try/except` will undo it." A dead process runs nothing.
- "No reply means it failed." It means you do not know.
- "Duplicate command, so ignore it." Report the stored result again.
- "No orchestrator, so no state." Someone still has to know where each order stands.

**One-sentence model:** an orchestrator is a state machine whose position is committed, so restarting it means reading the row and asking again, safely, for whatever it is still waiting on.
