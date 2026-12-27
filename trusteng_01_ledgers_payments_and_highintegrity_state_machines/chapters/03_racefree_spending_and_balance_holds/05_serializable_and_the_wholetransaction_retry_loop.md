## SERIALIZABLE and the Whole-Transaction Retry Loop

### Advance Organizer

**Goal.** You will write a small **wrapper** (a function that runs another function for you). When the database aborts a transaction because of a conflict, the wrapper re-runs *all* of its reads, decisions and writes. Nothing inside it calls the payment provider.

**Refreshers.**

- **ch03.it03:** a version column lets a write succeed only if the row is unchanged since you read it.
- **ch03.it04:** two transactions can each insert or change *different* rows and together break a shared limit (write skew), and forcing them through one shared row prevents it.

**When this applies.** A decision depends on what you *read* (a sum, a count, the absence of a row), and another transaction could change that answer before you commit.

You have already met write skew and isolation levels (ch00.it07), and queuing at an account with row locks in a fixed order (ch03.it02). Here the database itself detects the conflict, and your code's job is to respond correctly.

The examples use PostgreSQL, Python with the `psycopg` library (version 3), and amounts in integer centavos (`100000` means PHP 1,000.00).

> [!question] Entry Prediction  
> A seller may request at most PHP 1,000.00 of payouts per day. Requests A (PHP 700.00) and B (PHP 600.00) run at the same time in `SERIALIZABLE` transactions. Both read "used today = 0", both insert a payout, and A commits first.
>
> 1. What happens to B?
> 2. A developer handles B's problem by opening a new transaction and running only B's `INSERT` again. What is the day's total?

> [!check]- Answer & Why
>
> 1. PostgreSQL aborts B with an error, and none of B's writes are kept. B's approval was based on a total that A has since changed.
> 2. **PHP 1,300.00.** The new transaction repeats the write but not the read or the `if` that justified it. The old decision, "600 fits because 0 is used", is now false.

### Conceptual Why + Worked Example

#### Idea 1: As-if-one-at-a-time execution

`SERIALIZABLE` is the strictest isolation level. Its promise concerns the **result**: whatever the committed serializable transactions did together must match what *some* one-after-another order of them would have produced.

For the two payouts, there are only two such orders:

| Order | A (700.00) | B (600.00) | Day's total |
| --- | --- | --- | --- |
| A, then B | approved | refused | 700.00 |
| B, then A | refused | approved | 600.00 |
| *Both approved* | approved | approved | *1,300.00: matches neither order, so it is not allowed* |

This does **not** mean PostgreSQL runs them one at a time. They run concurrently, each on its own snapshot. PostgreSQL records what each one read and watches for later writes that would have changed those reads. These records do not make anyone wait.

#### Idea 2: Serialization failure

When PostgreSQL finds that committing everything might produce a result no one-at-a-time order could, it aborts one transaction. That is a **serialization failure**. It carries the SQLSTATE (PostgreSQL's five-character error code) `40001`.

Here is a reproducible interleaving you can type into two terminals. Create the table first:

```sql
CREATE TABLE payouts (
  business_ref text   PRIMARY KEY,          -- one row per payout request
  seller_id    bigint NOT NULL,
  payout_day   date   NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0)
);
CREATE INDEX ON payouts (seller_id, payout_day);
```

| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN ISOLATION LEVEL SERIALIZABLE;` |  |
| 2 |  | `BEGIN ISOLATION LEVEL SERIALIZABLE;` |
| 3 | `SELECT SUM(amount_minor) FROM payouts WHERE seller_id=42 AND payout_day='2026-12-27';` → empty, so 0 |  |
| 4 |  | same `SELECT` → 0 |
| 5 | `INSERT INTO payouts VALUES ('req-A',42,'2026-12-27',70000);` |  |
| 6 |  | `INSERT INTO payouts VALUES ('req-B',42,'2026-12-27',60000);` |
| 7 | `COMMIT;` → succeeds |  |
| 8 |  | `COMMIT;` → **ERROR: could not serialize access** (`40001`) |

In general the error can appear at any statement, not only at `COMMIT`. Repeat the steps with `READ COMMITTED` and both commits succeed, leaving 130000.

Note why a row lock struggles here: at steps 3 and 4 there is no payout row to lock.

#### Why the retry must cover the whole transaction

The abort says more than "this write failed". It says **what you read can no longer support what you decided**.

| Tempting shortcut | What actually happens |
| --- | --- |
| Retry only the failed statement, same transaction | PostgreSQL rejects further statements until you roll back. |
| Send `COMMIT` again | After a failed `COMMIT` the transaction is already gone. The second `COMMIT` only raises a warning, so code may report success although **nothing was saved**. |
| Re-run only the writes, new transaction | The stale decision is applied: a double-spend. |
| Roll back to a savepoint (a bookmark inside a transaction) | You stay in the same transaction with the same snapshot, so the stale view remains. |
| **Roll back, begin again, re-read, re-decide, re-write** | Correct. |

```mermaid
sequenceDiagram
    participant A as Request A
    participant DB as PostgreSQL
    participant B as Request B
    A->>DB: BEGIN and read used today
    DB-->>A: 0
    B->>DB: BEGIN and read used today
    DB-->>B: 0
    A->>DB: insert 70000 and COMMIT
    DB-->>A: committed
    B->>DB: insert 60000 and COMMIT
    DB-->>B: error 40001, nothing kept
    Note over B: throw away the old answer
    B->>DB: BEGIN and read used today again
    DB-->>B: 70000
    Note over B: 70000 + 60000 is over 100000
    B->>DB: COMMIT with no new payout
```

#### Idea 3: A retry wrapper free of external side effects

An **external side effect** is any change that `ROLLBACK` cannot undo: a call to a payment provider, an email or text message, a published queue message, a file write, or a change to a variable that outlives the attempt.

The wrapper may run your function several times. Database writes from failed attempts vanish. A payment sent from a failed attempt does **not**: the money has left, and the next attempt may send it again.

```mermaid
flowchart TD
    S[Begin SERIALIZABLE] --> R[Read, decide, write]
    R --> C{COMMIT succeeds?}
    C -->|yes| D[Return the result]
    D --> P[Outside the loop: call provider if approved]
    C -->|40001 or 40P01| X[Roll back]
    R -->|40001 or 40P01| X
    X --> L{Attempts left?}
    L -->|yes| W[Wait briefly]
    W --> S
    L -->|no| F[Report failure]
```

`40P01` is the code for a deadlock abort. It gets the same treatment, because the whole transaction was lost.

#### Worked example: the complete wrapper

```python
import random, time
from psycopg import errors, IsolationLevel
from psycopg.pq import TransactionStatus

RETRYABLE = (errors.SerializationFailure,   # 40001
             errors.DeadlockDetected)       # 40P01
MAX_ATTEMPTS = 5

def run_serializable(conn, body):
    # (1) Refuse to run inside someone else's transaction
    if not conn.autocommit or conn.info.transaction_status != TransactionStatus.IDLE:
        raise RuntimeError("need an idle autocommit connection")
    conn.isolation_level = IsolationLevel.SERIALIZABLE          # (2)

    for attempt in range(1, MAX_ATTEMPTS + 1):                  # (3)
        try:
            with conn.transaction():                            # (4) BEGIN
                result = body(conn)                             # (5)
            return result                                       # (6) COMMIT succeeded
        except RETRYABLE:                                       # (7)
            if attempt == MAX_ATTEMPTS:
                raise
            time.sleep(random.uniform(0, 0.01 * 2 ** attempt))  # (8)
```

Why each marked line is there:

1. If a transaction were already open, `conn.transaction()` would create only a savepoint. A retry would then keep the old snapshot.
2. Every attempt starts at the strict level.
3. The number of attempts is limited, so a busy system cannot loop forever.
4. Leaving the `with` block normally commits. Leaving it through an error rolls back.
5. `body` contains **all** reads, decisions and writes.
6. `return` sits after the block, so a result escapes only if `COMMIT` worked.
7. Only conflict aborts are retried. Other errors propagate to the caller.
8. The wait grows with each attempt (**backoff**) and is randomized (**jitter**), so two rivals are less likely to collide again.

Now the payout. `post_entry` is your single posting function: it inserts one balanced journal entry using the current transaction and does not commit by itself.

```python
DAILY_LIMIT = 100_000   # centavos

def approve_payout(conn, seller_id, ref, amount, day):
    if amount <= 0:
        raise ValueError("amount must be positive")
    payable = f"seller_payable:{seller_id}"   # liability: owed to the seller
    owed = f"payouts_owed:{seller_id}"        # liability: approved, to be sent

    def body(tx):
        # Read 1: was this request already recorded (e.g. a repeated webhook)?
        if tx.execute("SELECT 1 FROM payouts WHERE business_ref = %s",
                      (ref,)).fetchone():
            return "already_recorded"

        # Read 2: what the seller is owed. Credits are negative, so flip the sign.
        balance = -tx.execute(
            "SELECT COALESCE(SUM(amount_minor), 0)::bigint FROM postings "
            "WHERE account_id = %s AND currency = 'PHP'",
            (payable,)).fetchone()[0]

        # Read 3: how much of today's limit is used
        used = tx.execute(
            "SELECT COALESCE(SUM(amount_minor), 0)::bigint FROM payouts "
            "WHERE seller_id = %s AND payout_day = %s",
            (seller_id, day)).fetchone()[0]

        # Decide, using only values read in THIS attempt
        if amount > balance:
            return "insufficient_balance"
        if used + amount > DAILY_LIMIT:
            return "over_limit"

        # Write: all of it commits, or none of it does
        tx.execute("INSERT INTO payouts VALUES (%s, %s, %s, %s)",
                   (ref, seller_id, day, amount))
        post_entry(tx, ref, day, [(payable, "PHP",  amount),   # debit
                                  (owed,    "PHP", -amount)])  # credit
        return "approved"

    return run_serializable(conn, body)
```

And the caller:

```python
status = approve_payout(conn, 42, "req-B", 60_000, day)
if status == "approved":                        # COMMIT has already succeeded
    provider.send_payout("req-B", 60_000, "PHP")
```

**Trace of B, assuming the seller is owed enough.** Attempt 1 reads `used = 0`, writes, and hits `40001`. Attempt 2 reads `used = 70000`, computes `130000 > 100000`, writes nothing and returns `"over_limit"`. The provider is never called for B.

**Why not one transaction spanning the database and the provider?** That would need two-phase commit (2PC), where every participant first promises it can commit and then all commit together. An external payment API generally offers no way to join your transaction, and your `ROLLBACK` cannot unsend its money.

A crash window remains between the commit and `send_payout`: the payout is recorded but might never be sent. This wrapper does not close that gap.

### Faded Example

An order was paid PHP 500.00. Total refunds must never exceed that. Two support agents may click "refund" at once. Fill in the five blanks. Fees are ignored, and `refunds` has a unique `business_ref`.

```python
def refund(conn, order_id, seller_id, ref, amount, day):
    def body(tx):
        if tx.execute("SELECT 1 FROM refunds WHERE business_ref = %s",
                      (ref,)).fetchone():
            return "already_recorded"
        paid = tx.execute("SELECT paid_minor FROM orders WHERE id = %s",
                          (order_id,)).fetchone()[0]
        done = tx.execute(________(1)________, (order_id,)).fetchone()[0]
        if ________(2)________:
            return "exceeds_paid"
        tx.execute("INSERT INTO refunds (business_ref, order_id, amount_minor) "
                   "VALUES (%s, %s, %s)", (ref, order_id, amount))
        post_entry(tx, ref, day,
                   [(f"seller_payable:{seller_id}", "PHP", amount),
                    (f"refunds_owed:{order_id}",    "PHP", ________(3)________)])
        return "approved"

    status = ________(4)________
    if status == "approved":
        ________(5)________
    return status
```

> [!question] Fill blanks 1 to 5  
> For blank 1, also say why the query belongs inside `body` rather than above it.

> [!check]- Answer & Why
>
> 1. `"SELECT COALESCE(SUM(amount_minor), 0)::bigint FROM refunds WHERE order_id = %s"`. Inside `body`, each attempt reads it afresh. Outside, a retry would reuse the stale total, and PostgreSQL would not have recorded the read as part of this transaction.
> 2. `done + amount > paid`. Equality is allowed, because refunding exactly the full amount is legal.
> 3. `-amount`. The two lines must sum to zero per currency.
> 4. `run_serializable(conn, body)`.
> 5. `provider.send_refund(ref, amount, "PHP")`. It sits after the wrapper returns, so it runs only for a committed refund and never once per attempt.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Another writer uses `READ COMMITTED` | The as-if-one-at-a-time promise covers only serializable transactions. | Run every writer that affects the limit through the wrapper, including admin scripts. |
| A value is read before the wrapper | Retries reuse it. | Pass in requests (ids, amounts asked), never database-derived facts such as balances. |
| A message is published inside `body` | An aborted attempt still announces an event that never happened. | Keep it out of `body`. |
| Values are used before commit | What an attempt read may be invalidated by a later abort. | Act only on the wrapper's returned result. |
| Constraint violation (`23505`, `23514`) | Usually a real rule violation, which repeating will not fix. | Do not retry blindly. Let it surface. |
| Connection drops during `COMMIT` | You cannot tell from the error whether it committed. | The wrapper re-raises. A unique business reference blocks a second copy if the request is run again. |
| Many requests hit the same data | More aborts, and all attempts may be used up. | Report failure, never success. Keep transactions short. |
| Queries scan whole tables | Tracking becomes coarse, causing extra aborts. | Index the columns you filter on. |

Two limits are worth separating:

- **False alarms are possible.** PostgreSQL may abort a transaction that would in fact have been harmless. Your retry handles it the same way.
- **Isolation is not record-keeping.** `SERIALIZABLE` does not make an overwritable `balance` column a safe record of money. An update still destroys the history, so keep the append-only journal as the source of truth.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Repair this code  
> A company's staff share a monthly allowance of PHP 5,000.00. The connection is in autocommit mode with `isolation_level` set to `SERIALIZABLE`. Find four defects, explain the harm of each, and describe the fix.
>
> 
>
```python
def claim(conn, company_id, ref, amount, month):
    used = conn.execute(SUM_SQL, (company_id, month)).fetchone()[0]   # A
    if used + amount > 500_000:
        return "over_limit"
    while True:                                                       # B
        try:
            with conn.transaction():
                conn.execute(INSERT_SQL, (ref, company_id, month, amount))
                sms.send(company_id, "Claim approved")                # C
            return "approved"
        except Exception:                                             # D
            continue
```

> [!check]- Answer & Why
>
> - **A: the read is outside the transaction.** In autocommit mode it runs on its own. Claims of 300000 and 250000 can both see `used = 0` and both be inserted, for 550000. Retrying never repeats the check. Move the read and the `if` into `body`.
> - **B: unlimited retries.** A persistent problem hangs the request. Limit the attempts and add backoff with jitter.
> - **C: a side effect inside the transaction.** A failed attempt still sends "approved", and retries send it again. Send it after the wrapper returns `"approved"`.
> - **D: every error is retried.** A duplicate `ref` fails identically forever, and programming errors are hidden. Catch only `SerializationFailure` and `DeadlockDetected`, and check for an existing `ref` inside `body`.
>
> The fixed version defines `body(tx)` containing the reference check, the sum, the limit test and the insert, calls `run_serializable(conn, body)`, then sends the message.

> [!question] Problem 2: Transfer to software licences  
> An organisation owns 5 licence seats. `assign_seat` counts the assignment rows and inserts one if the count is below 5, using your wrapper. An external licensing service must be told about each new assignment. A nightly import script also inserts assignments at the default `READ COMMITTED` level.
>
> 1. Two admins assign the last seat at once. Trace what happens.
> 2. Where does the licensing call go?
> 3. Is the 5-seat limit guaranteed? If not, what must change?

> [!check]- Answer & Why
>
> 1. Both count 4 and try to insert. One commits. The other receives `40001`, reruns, counts 5 and returns a refusal. It may instead start late enough to count 5 on its first attempt, which is equally correct.
> 2. After the wrapper returns `"approved"`. An aborted attempt must not activate a seat that the database never recorded.
> 3. **No.** The script is outside the serializable guarantee and can insert based on an old count. It must use the same serializable wrapper and limit check. A uniqueness constraint on (organisation, user) would stop duplicate assignments, but it would not stop a sixth user.

### Retention Anchors

**Decision triggers**

- "I read a sum, count or absence, then write based on it": the read, the decision and the write belong in one `body`.
- Error `40001` or `40P01`: roll back and run the whole `body` again.
- About to call a provider, send or publish: check that you are **outside** the loop and after a successful commit.

**Invariants**

- For each seller and day: $\sum \text{payout amounts} \le 100{,}000$ centavos.
- For each entry and currency: $\sum \text{posting amounts} = 0$.
- A result leaves the wrapper only after `COMMIT` succeeds.

You can check the first one with a violation report (`HAVING` filters grouped results):

```sql
SELECT seller_id, payout_day, SUM(amount_minor)
FROM payouts
GROUP BY seller_id, payout_day
HAVING SUM(amount_minor) > 100000;
```

**Error traps**

- "Serializable means they take turns and never fail." They run concurrently, and failure is how the guarantee is enforced.
- "Retry the `COMMIT`." There is no transaction left to commit.
- "Retry the statement that failed." The decision behind it is stale.
- "The wrapper protects the provider call." It protects database work only.
