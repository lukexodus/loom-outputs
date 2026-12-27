## State Change and Money Move Together

### Advance Organizer

**Goal.** Write a capture operation in which the payment's state change and its journal entry are saved together, and running it again adds nothing. *Capture* means actually taking money that was earlier only authorized (approved and set aside) on a customer's card.

**Refreshers.**

- **Make the Database Refuse Bad History (ch02.it08):** database rules reject unbalanced or altered journal entries, even when application code has a bug.
- **Guarded Transitions with Compare-and-Set (ch05.it02):** change a state with an `UPDATE` whose `WHERE` names the expected old state, then read the rows-affected count to learn whether you made the change.

**When this procedure applies:** whenever changing a record's state *means* that value moved or an entitlement (a right to use something) was granted.

**Held fixed:** the caller is already authenticated, and any webhook signature has already been verified. SQL is PostgreSQL. Code is Python with psycopg 3, a library for talking to PostgreSQL.

**A concrete failure.** Ada pays $99.99. Your server marks payment 42 `captured` and leaves the ledger entry for a background job. The server crashes before the job is queued.

| What you ask | What the system says |
| --- | --- |
| Was Ada's payment captured? | Yes |
| Does the provider owe us $99.99? | No record |
| Do we owe the seller anything? | No record |
| Does the trial balance sum to zero? | Yes |

The last row is the trap. A balance check can reject a lopsided entry, but it cannot notice an entry that was never written.

> [!question] Entry Prediction  
> This handler runs for a "payment captured" webhook. The process dies at the marked line. The provider then delivers the webhook again. What happens to the ledger?
>
> 
>
```python
with conn.transaction():          # transaction 1
    n = conn.execute(
        "UPDATE payments SET state = 'captured' "
        "WHERE id = %s AND state = 'authorized'", (pid,)).rowcount
if n == 0:
    return "already_applied"
# <-- process dies here
post_capture_entry(conn, pid)     # transaction 2
```

> [!check]- Answer & Why  
> **The entry is never posted.** Transaction 1 committed, so the state is `captured`. On redelivery the guard matches 0 rows, and the handler reports `already_applied` and stops.
>
> The guard that protects you from duplicates now locks in the loss. The one retry that could have repaired the books is turned away.
>
> Removing the `if` is no fix: every redelivery would then try to post again.

### Conceptual Why + Worked Example

#### Why the split fails

A **crash window** is the gap between two commits, where a failure leaves one done and the other not. Reordering the steps only changes which half survives.

| Design | Crash between steps leaves | Result |
| --- | --- | --- |
| State first, entry later | `captured`, no entry | Money missing from books |
| Entry first, state later | Entry, still `authorized` | Books say captured, workflow disagrees |
| Both in one transaction | Both or neither | A retry is safe |

Three rules close the problem.

1. **Atomic transition with posting.** The guarded state change and the journal entry go in one database transaction.
2. **Posting keyed to its transition.** The entry's unique business reference names the state change that caused it, such as `capture:42`.
3. **Idempotent effect.** Running the operation again leaves the stored data exactly as one run would.

Rule 3 is often misread as "the second call must fail." Idempotence describes the **effect**, not an error. A replay of a completed capture should answer "yes, this is done." If you answer a redelivered webhook with an error status, a provider will typically keep redelivering it.

```mermaid
flowchart TD
    P["Payment provider"] -->|"verified webhook"| I["Inbox row, stored first"]
    I --> S
    subgraph T["One database transaction"]
        S["Payment 42: authorized to captured"]
        E["Entry capture:42 with its lines"]
        M["Inbox row marked processed"]
        S --> E --> M
    end
    T -.->|"after commit, not protected by it"| X["Email or message to another system"]
```

#### Worked example: the data

These extend the ledger schema you built in ch02.it07. The `accounts` table, the append-only privileges and the commit-time balance check are already installed.

```sql
CREATE TABLE payments (
  id           bigint PRIMARY KEY,
  seller_id    bigint NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0),
  currency     char(3) NOT NULL,
  state        text NOT NULL
               CHECK (state IN ('authorized','captured','voided'))
);

CREATE TABLE entries (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  business_ref text NOT NULL UNIQUE,        -- names the transition
  effective_at timestamptz NOT NULL,
  recorded_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE postings (
  entry_id     bigint NOT NULL REFERENCES entries(id),
  account      text NOT NULL REFERENCES accounts(code),
  amount_minor bigint NOT NULL CHECK (amount_minor <> 0),
  currency     char(3) NOT NULL
);
```

In this unit a payment is captured once, in full.

#### Worked example: the code

The connection is opened with `autocommit=True`, so each outermost `with conn.transaction():` block is exactly one `BEGIN ... COMMIT`. An error inside it rolls everything back.

```python
FEE_BPS = 290   # basis points (hundredths of a percent): 290 = 2.90%

def post_entry(conn, ref, effective_at, currency, lines):
    """The single posting function. Never commits on its own."""
    entry_id = conn.execute(
        "INSERT INTO entries (business_ref, effective_at) "
        "VALUES (%s, %s) RETURNING id",
        (ref, effective_at)).fetchone()[0]
    for account, signed in lines:          # debit +, credit -
        if signed != 0:                    # a tiny fee can round to 0
            conn.execute(
                "INSERT INTO postings "
                "(entry_id, account, amount_minor, currency) "
                "VALUES (%s, %s, %s, %s)",
                (entry_id, account, signed, currency))

def capture(conn, payment_id, effective_at):
    with conn.transaction():                                  # Step 1
        row = conn.execute(                                   # Step 2
            "UPDATE payments SET state = 'captured' "
            "WHERE id = %s AND state = 'authorized' "
            "RETURNING amount_minor, currency, seller_id",
            (payment_id,)).fetchone()

        if row is None:                                       # Step 3
            current = conn.execute(
                "SELECT state FROM payments WHERE id = %s",
                (payment_id,)).fetchone()
            if current is None:
                return "unknown_payment"
            if current[0] == "captured":
                return "already_applied"
            return "illegal"

        amount, currency, seller_id = row                     # Step 4
        fee = (amount * FEE_BPS + 5000) // 10000   # round half up
        seller = amount - fee

        post_entry(conn, f"capture:{payment_id}",             # Step 5
                   effective_at, currency, [
                       ("provider_receivable",        amount),
                       (f"seller_payable:{seller_id}", -seller),
                       ("platform_fee_revenue",       -fee),
                   ])
    return "applied"                                          # Step 6
```

#### Why each step is there

| Step | Causal reason |
| --- | --- |
| 1 | One commit covers state and money, so there is no crash window between them. |
| 2 | The guard lets only one caller make the transition. `RETURNING` hands back values from the row just changed. |
| 3 | Zero rows has several meanings. Read the state to separate "already done" from "not allowed". |
| 4 | Integers only. The seller gets `amount - fee`, so the parts always add to the whole. |
| 5 | The reference depends only on the transition, so the database refuses a second capture entry. |
| 6 | When called on its own, "applied" is returned only after the commit succeeds. |

For payment 42 with `amount_minor = 9999`, the fee is 290 and the seller share is 9709:

| Account | Signed amount (USD minor units) |
| --- | --- |
| `provider_receivable` | +9999 |
| `seller_payable:7` | −9709 |
| `platform_fee_revenue` | −290 |
| **Sum** | **0** |

#### Why key on the transition?

The same capture can reach you from several messengers: a webhook, the immediate API response, or your recovery sweeper after it queries the provider.

| Candidate reference | Same for every messenger? |
| --- | --- |
| Provider event ID | No. Other routes have none, or a different one. |
| Fresh random ID or timestamp | No. It changes on every attempt. |
| `capture:{payment_id}` | **Yes** |

The inbox from ch04.it05 still deduplicates by event ID. That protects the **message**. The transition key protects the **money move**.

#### Two callers at once

```mermaid
sequenceDiagram
    participant A as Webhook worker
    participant DB as PostgreSQL
    participant B as Recovery sweeper
    A->>DB: BEGIN and guarded UPDATE
    DB-->>A: 1 row, now locked
    B->>DB: BEGIN and guarded UPDATE
    Note over DB,B: B waits for the row lock
    A->>DB: INSERT entry and lines
    A->>DB: COMMIT
    DB-->>B: WHERE rechecked, 0 rows
    B->>DB: SELECT state
    DB-->>B: captured
    Note over B: returns already_applied
```

Under READ COMMITTED, B's waiting `UPDATE` rechecks its condition against the row A committed. That is why the check belongs inside the write and not in an earlier `SELECT`.

#### Connecting the inbox

The inbox mark is a third write that belongs in the same commit.

```python
def apply_event(conn, event_id):   # event type: payment captured
    with conn.transaction():
        row = conn.execute(
            "SELECT payment_id, occurred_at FROM webhook_inbox "
            "WHERE provider_event_id = %s AND processed_at IS NULL "
            "FOR UPDATE", (event_id,)).fetchone()
        if row is None:
            return "nothing_to_do"
        result = capture(conn, row[0], row[1])
        if result in ("applied", "already_applied"):
            conn.execute(
                "UPDATE webhook_inbox SET processed_at = now() "
                "WHERE provider_event_id = %s", (event_id,))
        return result
```

Inside an outer block, psycopg turns the inner `conn.transaction()` into a **savepoint**, a bookmark within the same transaction. Nothing from `capture` is committed until the outer block ends. Events that come back `illegal` or `unknown_payment` stay unprocessed, so they remain visible for retry and eventual escalation.

#### Prove it

A *barrier* makes both threads wait until each is ready, then releases them together.

```python
from threading import Barrier, Thread
import psycopg

def race(dsn, payment_id, when):
    barrier, results = Barrier(2), []
    def worker():
        with psycopg.connect(dsn, autocommit=True) as conn:
            barrier.wait()
            results.append(capture(conn, payment_id, when))
    threads = [Thread(target=worker) for _ in range(2)]
    for t in threads: t.start()
    for t in threads: t.join()
    assert sorted(results) == ["already_applied", "applied"]
```

The barrier does not force an exact overlap, so run the test many times, each on a fresh `authorized` payment.

Then check the invariant. If $n_p$ is the number of entries referenced `capture:p`:

$$
n_p = \begin{cases} 1 & \text{if payment } p \text{ is captured} \\ 0 & \text{otherwise} \end{cases}
$$

This query lists violations. `LEFT JOIN` keeps every payment, even one with no matching entry, and `HAVING` filters the grouped results.

```sql
SELECT p.id, p.state, COUNT(e.id) AS entry_count
FROM payments p
LEFT JOIN entries e ON e.business_ref = 'capture:' || p.id
GROUP BY p.id, p.state
HAVING (p.state = 'captured') <> (COUNT(e.id) = 1);
```

A healthy database returns no rows.

### Faded Example

A customer pays from a wallet. Money was held earlier, and now the hold is captured. The wallet balance is money **you owe the user**, so it is a liability.

```sql
CREATE TABLE holds (
  id bigint PRIMARY KEY, user_id bigint, seller_id bigint,
  amount_minor bigint, currency char(3),
  status text,            -- 'held', 'captured', 'released'
  expires_at timestamptz
);
```

> [!question] Fill in blanks A to E
>
> 
>
```python
def capture_hold(conn, hold_id, effective_at):
    with conn.transaction():
        row = conn.execute(
            "UPDATE holds SET status = 'captured' "
            "WHERE ____A____ "
            "RETURNING user_id, seller_id, amount_minor, currency",
            (hold_id,)).fetchone()
        if row is None:
            ____B____
        user_id, seller_id, amount, currency = row
        post_entry(conn, ____C____, effective_at, currency, [
            (f"user_wallet:{user_id}",      ____D____),
            (f"seller_payable:{seller_id}", ____E____),
        ])
    return "applied"
```

> [!check]- Answer & Why  
> **A:** `id = %s AND status = 'held' AND expires_at > now()`  
> Both conditions sit inside the write, so an expired or released hold cannot be captured.
>
> **B:**
>
> 
>
```python
current = conn.execute(
    "SELECT status FROM holds WHERE id = %s", (hold_id,)).fetchone()
if current and current[0] == "captured":
    return "already_applied"
return "refused"
```
>
> A replay that arrives after the expiry time still gets `already_applied`, because the work was done. An expired hold still marked `held` is refused.
>
> **C:** `f"hold-capture:{hold_id}"`. It names this hold's one capture.
>
> **D:** `amount`. A debit (+) reduces the liability to the user.
>
> **E:** `-amount`. A credit (−) increases what you owe the seller.

> [!question] Predict the split version  
> The wallet has a posted balance of 5000 and one active hold of 2000. Someone marks the hold `captured` now and posts the entry a minute later. What available balance can another request see during that minute?

> [!check]- Answer & Why  
> **5000, although it should be 3000.** The hold no longer counts, but the ledger has not yet reduced the wallet. The user can spend the same 2000 twice.
>
> With one commit, the view goes from $5000 - 2000 = 3000$ straight to $3000 - 0 = 3000$. No intermediate view exists for another request to read.

### Boundary Conditions & Failure Modes

**The provider is outside your transaction.** A rollback cannot undo a card charge. Two-phase commit (every participant first promises it can commit, then all commit) would require the provider to join that protocol, and ordinary payment APIs do not offer it. Here, `capture` records an outcome the provider has already confirmed. Do not put the provider call inside the block.

**Messages to other systems are outside too.** Publish before the commit, and you may announce a capture that rolls back. Publish after it, and a crash may lose the message. This is the dual write problem, and this unit's technique does not solve it. A later chapter does.

**The procedure also breaks in these ways:**

| Mistake or condition | What goes wrong | Correct handling |
| --- | --- | --- |
| `post_entry` commits itself or uses another connection | The crash window returns | Use the caller's transaction |
| Ledger lives in a separate database | One local commit cannot cover both | This recipe does not apply as written |
| `UniqueViolation` on the entry reference | State and ledger disagree, for example after a manual state reset | Let it roll back and investigate |
| REPEATABLE READ or SERIALIZABLE isolation | The loser may get a serialization failure | Retry the whole transaction |
| Replay carries a different amount | It is not the same request | Compare and refuse; never report success |
| One record may legitimately move money several times | A per-payment key is too coarse | Name each intended move in the key |

**A balance column is not the ledger.** `UPDATE wallets SET balance = balance - 2000` run twice subtracts twice and leaves no history explaining why. A materialized (stored, derived) balance is acceptable only when the append-only journal remains the record and both change in the same transaction, on the winning path.

**No floating point for money.** Binary fractions cannot represent many decimal amounts exactly. Keep integer minor units with a currency code. If a capture converts currencies, do the conversion once on the winning path, store the rate on the entry, assign any rounding residual explicitly, and balance each currency separately.

**Internal agreement is not external truth.** The violation query shows that your state and ledger agree with each other. It cannot show that the provider agrees. That requires reconciliation, meaning comparison against the provider's settlement records, which is separate work.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Table `payouts(id, seller_id, amount_minor, currency, state)` has states `requested`, `sent` and `rejected`. A payout leaves money the provider was holding for you and pays down what you owe the seller.
>
> Write `mark_sent(conn, payout_id, effective_at)`. It is called by a webhook worker and a recovery sweeper, possibly at once. State the lines, the business reference, every return value, and what two concurrent calls produce.

> [!check]- Answer & Why
>
> 
>
```python
def mark_sent(conn, payout_id, effective_at):
    with conn.transaction():
        row = conn.execute(
            "UPDATE payouts SET state = 'sent' "
            "WHERE id = %s AND state = 'requested' "
            "RETURNING seller_id, amount_minor, currency",
            (payout_id,)).fetchone()
        if row is None:
            cur = conn.execute(
                "SELECT state FROM payouts WHERE id = %s",
                (payout_id,)).fetchone()
            if cur is None:
                return "unknown_payout"
            return "already_applied" if cur[0] == "sent" else "illegal"
        seller_id, amount, currency = row
        post_entry(conn, f"payout-sent:{payout_id}", effective_at, currency, [
            (f"seller_payable:{seller_id}", amount),
            ("provider_receivable",        -amount),
        ])
    return "applied"
```
>
> - **Lines:** debit seller payable (you owe less) and credit provider receivable (the provider holds less for you).
> - **Concurrency:** one call returns `applied`, the other `already_applied`. There is one entry.
> - **Why it holds:** the guard picks one winner, the commit binds state to money, and the unique reference backs up the guard.

> [!question] Transfer: a software licence store  
> When payment succeeds, an order goes from `pending` to `paid`. The sale must be posted, one licence granted, and a confirmation email sent. A colleague proposes: "Mark the order paid and commit. A nightly job creates any missing entries and licences. Duplicate webhooks get HTTP 409 (conflict), because idempotent means rejecting repeats."
>
> Find the flaws and redesign it.

> [!check]- Answer & Why  
> **Flaw 1: posting and granting are deferred.** Until the job runs, a paid customer has no licence and the books omit the sale. A crash or job failure extends that gap. A scheduled check is useful for *detecting* violations, not as the normal way to create the money record.
>
> **Flaw 2: rejecting repeats.** A duplicate of a completed operation should get a success response such as 200 and change nothing. A 409 invites further redelivery and misreports a completed order.
>
> **Redesign, in one transaction:**
>
> 1. Guarded update from `pending` to `paid`.
> 2. On the winning path, post the entry with reference `sale:{order_id}`.
> 3. On the same path, insert the licence, with a uniqueness constraint on `order_id` (assuming one licence per order).
> 4. Mark the inbox row processed, for both `applied` and `already_applied`.
>
> A licence is a database row, so it can share the commit even though it is not money.
>
> **The email cannot.** It leaves the database. Sending it after commit on the winning path avoids announcing a rolled-back sale, but a crash can still lose it. State that gap honestly; the transaction does not close it.

### Retention Anchors

**Decision triggers**

- "This state means value moved" → change the state and post in one transaction.
- "This can arrive again" → key the posting to the transition, and answer a completed replay with success.
- "This step leaves the database" → the transaction does not protect it.

**Invariants**

- Captured means exactly one capture entry. Not captured means none.
- Entry lines sum to zero in each currency.
- One call and many replays leave the same stored data.

**Error traps**

- "The job will post it later." The retry may be turned away by your own guard.
- "The trial balance is zero, so nothing is missing."
- "Idempotent means the second call errors."
- "The event ID is unique, so it is a good ledger key." It identifies a message, not a money move.
