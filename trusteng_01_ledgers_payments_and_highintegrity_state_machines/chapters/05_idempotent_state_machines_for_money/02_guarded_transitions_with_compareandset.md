## Guarded Transitions with Compare-and-Set

### Advance Organizer

**Goal.** By the end of this unit, when two workers apply the same event to the same payment, you can predict which one wins and give the correct response to the other.

**Refreshers.**

- **Optimistic concurrency (ch03.it03):** you write only if the row is unchanged, usually by putting a version number in the `WHERE` clause and checking how many rows changed.
- **Explicit states (ch05.it01):** one `status` column with named states and a list of legal moves replaces scattered true/false flags.

**When this procedure applies.** Use it when one row has a status, and more than one actor can try to move it. Typical actors are a webhook handler, a redelivery of the same webhook, a recovery sweeper, and a person clicking a button.

The running example is payment 81, for ₱1,500.00, stored as `amount_minor = 150000` with `currency = 'PHP'`. It moves through these states:

```mermaid
stateDiagram-v2
    [*] --> created
    created --> authorized: authorization_succeeded
    created --> failed: authorization_declined
    authorized --> captured: capture_succeeded
    authorized --> voided: void_succeeded
    captured --> [*]
    voided --> [*]
    failed --> [*]
```

*Authorize* means the provider reserves the customer's money. *Capture* means it actually takes it. *Void* cancels the reservation. In this simplified machine, `captured`, `voided` and `failed` are terminal states.

This unit changes **only the status**. Moving money along with it is the subject of the next unit.

> [!question] Entry Prediction  
> A webhook handler runs this code for `authorization_succeeded`:
>
> 
>
```python
status = read_status(81)          # returns 'created'
if status == "created":
    write_log_to_remote_server()  # slow: takes 5 seconds
    set_status(81, "authorized")  # UPDATE ... SET status WHERE id = 81
```
>
> During those 5 seconds, other workers apply the authorization and then the capture, so the row now says `captured`. What does the row say after this handler finishes, and why does that matter?

> [!check]- Answer & Why  
> It says **`authorized`**. The payment has moved backward, although the money was already taken.
>
> The `if` tested a value that was 5 seconds old, and the write never looked at the current value. This is a lost update. Any job that captures `authorized` payments may now try to capture this one again. Whether the provider refuses depends on the provider and on your idempotency key, but your own record is wrong either way.
>
> The delay only makes the gap easy to see. A gap of one millisecond has the same flaw.

### Conceptual Why + Worked Example

#### Why read, check, then write fails

The tempting design is: read the state, check it in your code, then write the new state. The check happens at one moment and the write at a later one. This is the check-then-act gap.

Wrapping the three steps in a transaction does not close the gap under READ COMMITTED. A plain `SELECT` locks nothing, so another session can change the row between your read and your write.

The fix is to put the check **inside the write**:

```sql
UPDATE payments
SET    status = 'captured'
WHERE  id = 81
  AND  status = 'authorized';   -- the guard
```

This is a **guarded state update**: an `UPDATE` that changes the status only if the row is still in the state you expect to move from. The general name for the technique is *compare-and-set*: compare the current value, and set the new one in the same step.

You have seen this shape twice. In *One Statement That Checks and Spends*, the guard was `balance >= amount`. In *Optimistic Concurrency*, it was `version = 7`. Here it is `status = 'authorized'`. In all three, the rows-affected count tells you whether you won.

#### The transition table

A **transition table** lists, for each event, the state it moves from and the state it moves to. Keeping it as data means every handler follows the same rules.

This table has one extra column, explained just below.

| Event | From | To | Already happened if status is |
| --- | --- | --- | --- |
| `authorization_succeeded` | `created` | `authorized` | `authorized`, `captured`, `voided` |
| `authorization_declined` | `created` | `failed` | `failed` |
| `capture_succeeded` | `authorized` | `captured` | `captured` |
| `void_succeeded` | `authorized` | `voided` | `voided` |

#### Zero rows is a question, not an answer

A common belief is that zero rows updated always means an error. It does not. It means only that **your statement changed nothing**. You then read the row to find out why.

**Already-applied versus illegal** is the distinction you need:

- **Already applied:** the row shows that this move has happened. Report success and do nothing more.
- **Illegal (not allowed):** the move cannot be made from the current state. Do not change the row, and do not report success.

Why does the first row of the table list three states? A late duplicate of `authorization_succeeded` may find the payment already `captured`. The only route to `captured` goes through `authorized`, so the authorization did happen. Calling this an error would be wrong.

#### Worked example: two workers, one capture

Payment 81 is `authorized`. A webhook handler (A) and the recovery sweeper (B), which has just queried the provider, both apply `capture_succeeded` at the same moment.

```mermaid
sequenceDiagram
    participant A as Worker A (webhook)
    participant DB as Payment 81 row
    participant B as Worker B (sweeper)
    A->>DB: guarded UPDATE to captured
    DB-->>A: 1 row (row is now locked)
    B->>DB: guarded UPDATE to captured
    Note over DB,B: B waits for A to finish
    A->>DB: COMMIT
    DB-->>B: guard rechecked, 0 rows
    B->>DB: SELECT status
    DB-->>B: captured
    Note over B: already applied
```

The code below uses Python with the `psycopg` library (version 3) and PostgreSQL.

```python
# event: (from_state, to_state, states that show it already happened)
TRANSITIONS = {
    "authorization_succeeded": ("created", "authorized",
                                {"authorized", "captured", "voided"}),
    "authorization_declined":  ("created", "failed", {"failed"}),
    "capture_succeeded":       ("authorized", "captured", {"captured"}),
    "void_succeeded":          ("authorized", "voided", {"voided"}),
}

def apply_event(conn, payment_id, event):   # conn has autocommit=True
    source, target, done_states = TRANSITIONS[event]       # 1

    with conn.transaction():
        cur = conn.execute(                                # 2
            "UPDATE payments SET status = %s "
            "WHERE id = %s AND status = %s",
            (target, payment_id, source),
        )
        won = cur.rowcount == 1                            # 3

    if won:
        return "applied"                                   # 4

    row = conn.execute(                                    # 5
        "SELECT status FROM payments WHERE id = %s",
        (payment_id,),
    ).fetchone()

    if row is None:
        return "unknown_payment"
    if row[0] in done_states:                              # 6
        return "already_applied"
    return "not_allowed"
```

**Why each step is there:**

1. The rules come from the table, so no handler invents its own.
2. The check and the write are one statement. In PostgreSQL, a second writer of the same row waits for the first, then tests its `WHERE` clause again against the committed result.
3. The rows-affected count is the decision. No earlier read is trusted.
4. `applied` is returned only after the transaction block has ended, which means the change is committed.
5. The read happens only *after* losing. It explains the result and authorizes no write.
6. The test is "has this move happened?", which is wider than "is the status equal to the target?".

#### The response for each result

| Result | Webhook response | Reason |
| --- | --- | --- |
| `applied` | `200 OK` | The change is saved. |
| `already_applied` | `200 OK` | The sender's goal is met. An error would cause pointless redelivery. |
| `not_allowed` | `409 Conflict` | The request clashes with the current state. Log it. |
| `unknown_payment` | `404 Not Found` | There is no such row. |

So in the race above, A gets `applied` and B gets `already_applied`. **One state change, two successful outcomes, no error.**

To check this, use a barrier so both workers start together. Reset the row to `authorized` and repeat the test many times, because a barrier does not guarantee that the two statements overlap.

```python
import threading, psycopg

barrier = threading.Barrier(2)
results = []

def worker():
    with psycopg.connect(DSN, autocommit=True) as conn:
        barrier.wait()
        results.append(apply_event(conn, 81, "capture_succeeded"))

threads = [threading.Thread(target=worker) for _ in range(2)]
for t in threads: t.start()
for t in threads: t.join()

assert sorted(results) == ["already_applied", "applied"]
```

### Faded Example

An event ticket has these rules:

- A seat starts as `reserved`.
- `payment_confirmed` moves it from `reserved` to `paid`.
- `hold_timed_out` moves it from `reserved` to `released`.
- `gate_scanned` moves it from `paid` to `used`.

> [!question] Fill in the blanks
>
> 
>
```python
TRANSITIONS = {
    "payment_confirmed": ("reserved", "paid",     {____(1)____}),
    "hold_timed_out":    ("reserved", "released", {"released"}),
    "gate_scanned":      ("paid",     "used",     {"used"}),
}
```
>
> 
>
```sql
-- guarded update for payment_confirmed on ticket 12
UPDATE tickets SET status = 'paid'
WHERE id = 12 AND ____(2)____;
```
>
> **(3)** `payment_confirmed` and `hold_timed_out` run at the same instant, and the payment commits first. What result does the timeout job get?
>
> **(4)** Is that result a fault in the timeout job?

> [!check]- Answer & Why  
> **(1)** `"paid", "used"`. A ticket can reach `used` only through `paid`, so a late duplicate confirmation on a used ticket has already been applied.
>
> **(2)** `status = 'reserved'`. The guard names the **from** state. Guarding on `'paid'` would ask whether the move was already finished.
>
> **(3)** `not_allowed`. Its update changes 0 rows, and `paid` is not in its done set `{"released"}`.
>
> **(4)** No. The timer lost a fair race, and the correct action is to leave the seat alone. The result describes the row; **what to do about it depends on who asked**. A timer can ignore this result. A `payment_confirmed` that finds the seat `released` is serious, because a customer paid for a seat they no longer hold. Log it for someone to handle.

### Boundary Conditions & Failure Modes

#### When the winner is not who you expect

| Situation | What happens | What to do |
| --- | --- | --- |
| A updates, then **rolls back** | B stops waiting, its guard still matches, and B gets 1 row | Nothing. Arriving first does not win; committing does. |
| Isolation is REPEATABLE READ or SERIALIZABLE | B can get a serialization error instead of 0 rows | Retry the whole transaction with your retry wrapper. |
| An admin script updates status with no guard | It can overwrite any state | Send every status change through one function. |

The waiting and rechecking described here is PostgreSQL behavior. Check the documentation before assuming the same of another database.

#### When "not allowed" means "not yet"

Webhooks can arrive out of order. If `capture_succeeded` arrives while the payment is still `created`, it is not allowed *now*, but it may be allowed in a moment. Do not discard it. A non-success response normally leads the provider to send it again (confirm your provider's retry rules). If you use a durable inbox, leave the event unprocessed for a later retry.

A `capture_succeeded` for a `failed` payment is different. Waiting will not fix it, so it needs investigation.

#### What the guard cannot do

- **It cannot compare requests.** A second capture request for a different amount also finds `captured`. Use an idempotency key and request fingerprint to catch this.
- **It protects one row.** A limit spread over several rows needs the controls from the concurrency chapter.
- **It does not cover outside actions.** Suppose the winner commits, then crashes before sending a receipt. The redelivery gets `already_applied`, and the receipt is never sent. This crash window needs a further technique.
- **It does not handle loops.** If a status can return to an earlier value, matching the status does not prove that nothing changed. The transfer problem below explores this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: refund approvals  
> A refund starts as `requested`. Staff can `approve` it (to `approved`) or `reject` it (to `rejected`). A `payout_confirmed` event moves it from `approved` to `paid_out`.
>
> 1. Write the transition table, including the "already happened" states.
> 2. One staff member clicks approve while another clicks reject. Approve commits first. What result does each get?
> 3. Two copies of `payout_confirmed` run together on an `approved` refund. The first updates the row and then rolls back. What happens to the second?
> 4. A duplicate `approve` arrives after the refund is `paid_out`. What result and why?

> [!check]- Answer & Why  
> **1.**
>
| Event | From | To | Already happened if status is |
| --- | --- | --- | --- |
| `approve` | `requested` | `approved` | `approved`, `paid_out` |
| `reject` | `requested` | `rejected` | `rejected` |
| `payout_confirmed` | `approved` | `paid_out` | `paid_out` |
>
> **2.** Approve gets `applied`. Reject gets `not_allowed`, because `approved` is not `rejected`. Show the second person that the refund was already approved. Reporting success would mislead them.
>
> **3.** It waits, then updates 1 row and gets `applied`, provided it commits. The rolled-back change never took effect.
>
> **4.** `already_applied`. The only route to `paid_out` goes through `approved`, so the approval happened.

> [!question] Transfer: a subscription that loops  
> A subscription moves between `active` and `paused` with `pause` and `resume` events. A user sends `pause`. It succeeds, but the response is lost. The user later resumes. Then the app retries the old `pause` request.
>
> 1. What does a guard on `status = 'active'` do?
> 2. Does adding a version number help?
> 3. How should the retry be answered?

> [!check]- Answer & Why  
> **1.** It matches, so the old request pauses the subscription again and undoes the user's resume. The status is `active` once more, but it is not the same `active` the request was made against.
>
> **2.** Yes, if the request carries the version the user originally saw and the retry keeps that same value: `WHERE id = ? AND status = 'active' AND version = ?`. Every successful move increases the version, so the old request changes 0 rows. If the server reads a fresh version while handling the retry, the protection is lost.
>
> **3.** The version guard stops the damage but cannot tell you whether *this* request was the one that succeeded. Store an idempotency key with its response, and replay that response for the retry. In a looping machine, the current status alone cannot prove "already applied".

### Retention Anchors

**Decision trigger.** Whenever you write "if status is X, set status to Y", turn it into one statement: `SET status = Y WHERE id = ? AND status = X`.

**Procedure.**

1. Look up the event in the transition table.
2. Run the guarded update.
3. If 1 row changed, commit and report `applied`.
4. If 0 rows changed, read the row and classify: missing, already applied, or not allowed.

**Invariant.** For a forward-only machine, concurrent copies of one event produce at most one state change. If one commits on a legal row, the others find it already applied.

**Error traps.**

- Trusting a status you read before the write.
- Treating every 0-row result as a failure.
- Testing only `status == target` when later states also show that the move happened.
- Assuming a status guard is enough when the machine has loops.
