## Be the Idempotent Server

### Advance Organizer

In the last unit you were the **caller**. You created one key per business intent, saved it before calling, and sent the same key on every retry. Now you are the **server** receiving those calls. A key protects nothing unless the server uses it correctly.

**Goal.** Build an endpoint (the server code that handles one kind of request) with three behaviours:

1. Copies of a request, even simultaneous ones, cause **one** money movement.
2. Every copy gets the **same answer**.
3. A key reused for a **different** request is rejected.

**What you already have**

- **One statement that checks and spends:** `UPDATE ... WHERE available >= amount`, then read the rows-affected count to learn whether it happened.
- **Outbound idempotency keys:** a retry carries the same key as the original.
- **Atomicity:** everything inside one transaction commits together or not at all.

**When to use this procedure.** Use it for any request that moves value or grants something, and that a caller might send twice: purchases, refunds, credit grants, seat assignments.

**Setup for this unit.** The examples use Python, the `psycopg` 3 library and PostgreSQL at its default READ COMMITTED level. Your service already knows which client is calling (`client_id`). Amounts are integer cents.

### The failure we are preventing

A buyer taps "Pay $25.00". The app sends the request with a header (a labelled extra field sent with a request) reading `Idempotency-Key: K-77`. The network stalls, the app retries, and both copies reach your server a few milliseconds apart.

> [!question] Entry Prediction  
> The buyer's wallet holds $100.00. Two copies of this handler (the function that processes a request) run at once with the same key. `idempotency_keys` has **no** uniqueness constraint, and each journal entry gets a fresh random reference.
>
> 
>
```text
BEGIN
SELECT * FROM idempotency_keys WHERE idem_key = 'K-77'
if no row:
    UPDATE wallets SET available_minor = available_minor - 2500
        WHERE account_id = 'buyer' AND available_minor >= 2500
    if 1 row was updated: post the journal entry
    INSERT INTO idempotency_keys (idem_key) VALUES ('K-77')
COMMIT
```
>
> What is the final balance? Would adding a primary key on `idem_key` fix everything?

> [!check]- Answer & Why  
> **The balance is $50.00 and there are two journal entries.** Both `SELECT`s run before either transaction commits, so both see no row. The second wallet update waits for the first, rechecks the balance, finds $75.00 is enough, and spends again. The conditional update answers "can the wallet afford this?", not "have we already done this?".
>
> **A primary key saves the money but not the answer.** The second `INSERT` now fails with a uniqueness error, and the rollback undoes its debit. The retrying app gets a server error for a payment that succeeded.
>
> With only $30.00 in the wallet it is worse in another way: the second copy finds $5.00 left and may report "declined" for a purchase that went through.
>
> **The `SELECT` protected nothing.** It is a check-then-act gap, the same shape as the lost update from "Two Sessions at Once". `SELECT ... FOR UPDATE` does not help, because there is no existing row to lock.

### Conceptual Why + Worked Example

#### Idea 1: claim the key by unique insert

Do not ask whether the key exists. **Try to take it.**

**Claim a key by unique insert** means that the *first* write of your transaction inserts the key into a table that allows it only once.

```sql
INSERT INTO idempotency_keys (client_id, idem_key, fingerprint)
VALUES (%s, %s, %s)
ON CONFLICT (client_id, idem_key) DO NOTHING
```

`ON CONFLICT ... DO NOTHING` means "if this key is taken, insert nothing and raise no error". The rows-affected count is your decision:

- **1 row:** you own this request. Do the work.
- **0 rows:** another request already committed this key. Do no work.

If the other request holds the key but has **not yet committed**, PostgreSQL makes your insert wait. If the other commits, you get 0 rows. If it rolls back, your insert succeeds and you do the work.

```mermaid
sequenceDiagram
    participant A as Request A
    participant DB as Database
    participant B as Request B with same key
    A->>DB: BEGIN and claim K-77
    DB-->>A: 1 row, A owns the key
    B->>DB: BEGIN and claim K-77
    Note over B,DB: B waits because A has not committed
    A->>DB: debit wallet, post entry, save answer
    A->>DB: COMMIT
    DB-->>B: 0 rows, key already taken
    B->>DB: read fingerprint and saved answer
    DB-->>B: fingerprint matches, return saved answer
```

This is the move from "One Statement That Checks and Spends": the check and the write are one statement, so no gap exists between them.

#### Idea 2: fingerprint the request

Suppose a client bug reuses `K-77` for a $40.00 payment to a different seller. Your options are:

| Server behaviour | Result |
| --- | --- |
| Replay the $25.00 answer | The app believes the new payment succeeded. The second seller is never paid. |
| Process it as new | The key no longer means "one intent". A retry with an accidentally altered field pays twice. |
| **Reject it** | The bug is visible and no money moves. |

To detect the change, store a **request fingerprint**. A *hash function* turns any text into a short, fixed-length string. The same text always gives the same string, and with a strong function such as SHA-256, different texts giving the same string is practically impossible.

Before hashing, write the request in one fixed layout (field order and spacing), so that harmless formatting differences do not change the result.

```python
import hashlib, json

def fingerprint(operation, fields):
    text = json.dumps({"op": operation, **fields},
                      sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(text.encode("utf-8")).hexdigest()
```

Include **every field that changes what the server does**. Exclude fields that legitimately differ between retries, such as the time the copy was sent.

#### Idea 3: save the answer and replay it

**Stored response replay** means saving the status code (the number summarising the outcome, such as 201 for "created") and the response body. A duplicate receives that saved copy.

Do not recompute the answer. The balance or other data may have changed since the first request, so a recomputed answer can contradict the original.

The claim, the money movement and the saved answer go in **one transaction**:

| Crash happens | What the database holds | What the retry does |
| --- | --- | --- |
| Before commit | Nothing: no claim, no debit, no entry | Claims the key and does the work once |
| After commit, before the reply is sent | Claim, entry and saved answer | Replays the answer |

If you committed the claim first in its own transaction, a crash could leave a key that is taken but has no work and no answer.

#### Full worked example: a marketplace purchase

A buyer pays $25.00. The platform keeps a 10% fee, rounded down to a whole cent, and the seller gets the rest.

| Account | Type | Line in cents (debit +, credit −) |
| --- | --- | --- |
| Buyer wallet | Liability | +2500 |
| Seller payable | Liability | −2250 |
| Platform fee revenue | Revenue | −250 |
| **Sum** |  | **0** |

```sql
CREATE TABLE idempotency_keys (
  client_id   text NOT NULL,
  idem_key    text NOT NULL,
  fingerprint text NOT NULL,
  status_code integer,   -- empty only while the transaction is open
  response    text,      -- text keeps the saved body exactly as written
  PRIMARY KEY (client_id, idem_key)
);
```

`post_entry` is your single posting function from earlier. It writes one balanced journal entry under a unique business reference. `wallets.available_minor` is a materialized balance (a stored running total) updated in the same transaction. The journal remains the record.

```python
CLAIM = """INSERT INTO idempotency_keys (client_id, idem_key, fingerprint)
           VALUES (%s, %s, %s)
           ON CONFLICT (client_id, idem_key) DO NOTHING"""
READ  = """SELECT fingerprint, status_code, response FROM idempotency_keys
           WHERE client_id = %s AND idem_key = %s"""
SAVE  = """UPDATE idempotency_keys SET status_code = %s, response = %s
           WHERE client_id = %s AND idem_key = %s"""
MISMATCH = '{"error":"key reused with a different request"}'

def purchase(conn, client_id, key, body):      # conn has autocommit=True
    amount = body["amount_minor"]
    # Reject floats such as 2500.0 before anything happens.
    if type(amount) is not int or amount <= 0:
        return 400, '{"error":"amount_minor must be a positive integer"}'

    names = ("order_id", "buyer", "seller", "amount_minor", "currency")
    fp = fingerprint("POST /purchases", {n: body[n] for n in names})

    with conn.transaction():   # commits on exit, rolls back on an exception
        cur = conn.cursor()

        # 1. CLAIM first, so no effect can happen without owning the key.
        cur.execute(CLAIM, (client_id, key, fp))
        if cur.rowcount == 0:
            cur.execute(READ, (client_id, key))
            saved_fp, status, response = cur.fetchone()
            # 2. COMPARE before replaying, so a changed request gets no old answer.
            if saved_fp != fp:
                return 422, MISMATCH
            return status, response            # 3. REPLAY

        # 4. EFFECT: check and spend in one statement.
        cur.execute("""UPDATE wallets
                       SET available_minor = available_minor - %s
                       WHERE account_id = %s AND currency = %s
                         AND available_minor >= %s""",
                    (amount, body["buyer"], body["currency"], amount))
        if cur.rowcount == 0:
            # A refusal is an answer too, so it gets saved.
            status, response = 402, '{"result":"declined"}'
        else:
            fee = amount * 10 // 100           # round down
            seller_share = amount - fee        # no cent can vanish
            cur_code = body["currency"]
            post_entry(cur, f"purchase:{client_id}:{body['order_id']}", [
                (body["buyer"],  cur_code,  amount),
                (body["seller"], cur_code, -seller_share),
                ("fee_revenue",  cur_code, -fee),
            ])
            status = 201
            response = json.dumps({"result": "paid",
                                   "order_id": body["order_id"]})

        # 5. SAVE the answer in the same transaction as the effect.
        cur.execute(SAVE, (status, response, client_id, key))

    return status, response
```

#### Prove it with simultaneous requests

Reading the code is not enough. Start ten copies together, using a barrier that holds each one until all are ready.

```python
import psycopg
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier

barrier = Barrier(10)

def attempt(_):
    with psycopg.connect(DSN, autocommit=True) as conn:  # DSN: your database
        barrier.wait()
        return purchase(conn, "app1", "K-77", BODY)      # BODY: the $25 order

with ThreadPoolExecutor(10) as pool:   # ten workers running at once
    results = list(pool.map(attempt, range(10)))

assert len(set(results)) == 1          # one consistent answer
```

Then check the data: exactly **one** entry carries this order's reference, its lines sum to zero, and a wallet that started at 10000 now holds 7500.

The whole server rule fits in one table:

| Claim result | Fingerprint | Action |
| --- | --- | --- |
| 1 row | (you just stored it) | Do the work, save the answer, commit |
| 0 rows | Same | Replay the saved answer |
| 0 rows | Different | Reject with 422 |

The code 422 is this unit's choice for "I understood this but will not process it". Whatever you choose, document it for callers.

### Faded Example

Now build a **full refund**. The request body is:

```json
{"order_id": "order-501", "reason": "damaged item", "sent_at": "10:42:07"}
```

`reason` is written onto the journal entry. `sent_at` is when this particular copy was sent. The provided `do_full_refund(cur, client_id, body)` posts the reversing entry under the reference `refund:{client_id}:{order_id}`, restores the wallet, and returns `(status, response)`.

> [!question] Fill blanks 1 to 6
>
> 
>
```python
def refund(conn, client_id, key, body):
    fp = fingerprint("POST /refunds", ___1___)
    with conn.transaction():
        cur = conn.cursor()
        cur.execute(___2___, (client_id, key, fp))
        if ___3___:
            cur.execute(READ, (client_id, key))
            saved_fp, status, response = cur.fetchone()
            if ___4___:
                return 422, MISMATCH
            return ___5___
        status, response = do_full_refund(cur, client_id, body)
        ___6___
    return status, response
```

> [!check]- Answer & Why
>
> 1. `{"order_id": body["order_id"], "reason": body["reason"]}`. Both change what gets recorded. Including `sent_at` would make each honest retry look like a different request and be rejected.
> 2. `CLAIM`. The key must be taken before any money moves.
> 3. `cur.rowcount == 0`. Zero rows means the key was already committed by someone else.
> 4. `saved_fp != fp`. Compare before replaying, or a different refund would receive this one's answer.
> 5. `status, response`. Return what was saved. Do not call `do_full_refund` again.
> 6. `cur.execute(SAVE, (status, response, client_id, key))`, **inside** the transaction, so the answer and the refund commit together.
>
> The unique refund reference is a second guard. If a buggy client sends a *new* key for the same order, the key table cannot recognise it, but the duplicate posting fails and the transaction rolls back. A finished service would turn that error into a clear "already refunded" response.

### Boundary Conditions & Failure Modes

#### An external call breaks the single transaction

Rolling back your database **cannot undo a charge at a payment provider**. If your handler claims a key, calls the provider and then crashes, the claim disappears but the charge remains. That is an orphaned charge.

Two-phase commit (all systems first promise they can commit, then all commit together) is not a practical fix here: payment APIs do not let your database transaction enlist them in such a protocol.

Instead, apply the last unit's rule: **commit your intent, with its provider key, before calling**. Your server then has committed requests that have no final answer yet, and needs a rule for finishing them. The one-transaction pattern above does not provide that rule. Use it as written only when the whole effect lives in your database.

#### Other ways it breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| REPEATABLE READ or SERIALIZABLE isolation | A waiting duplicate can get a serialization failure instead of 0 rows | Rerun the whole transaction with your retry wrapper |
| Client makes a new key for each retry | Every retry looks new | Require one key per intent, and keep unique business references |
| Old keys are deleted | A very late retry looks new | Keep keys longer than any caller can retry |
| Key is unique across all clients | Two clients can collide, and one may affect or read the other's request | Make `(client_id, idem_key)` the key |
| A deployment changes how fingerprints are built | Honest retries are rejected | Version the method and compare old keys using their old method |
| The first request is very slow | Duplicates wait and tie up database connections | Keep the transaction short and set a lock wait limit (`lock_timeout`) |
| An unexpected error occurs | Saving it would make a temporary fault permanent | Let the transaction roll back, so the retry can try again |

A later comparison against the provider's records can *detect* a duplicate. The claim *prevents* one inside your system.

### Exit Check (Unassisted Problem & Transfer)

Attempt both before opening the answers.

> [!question] Unassisted problem: software licence seats  
> A company's admin app calls `POST /seat-assignments` with `pool_id` and `employee_id`. The table `pools` has `seats_left`, and `assignments` allows each employee once per pool.
>
> **Part A.** Write the handler.
>
> **Part B.** The pool starts with **1** seat. Give each response and the final `seats_left`.
>
> 1. Key K1, assign Ana.
> 2. Key K1, assign Ana, arriving while request 1 is still running.
> 3. Key K1, assign Ben.
> 4. Key K2, assign Ben.
> 5. The company buys 5 seats. Then: key K2, assign Ben.
> 6. Key K3, assign Ben.

> [!check]- Answer & Why  
> **Part A**
>
> 
>
```python
def assign_seat(conn, client_id, key, body):
    fp = fingerprint("POST /seat-assignments",
                     {"pool_id": body["pool_id"],
                      "employee_id": body["employee_id"]})
    with conn.transaction():
        cur = conn.cursor()
        cur.execute(CLAIM, (client_id, key, fp))
        if cur.rowcount == 0:
            cur.execute(READ, (client_id, key))
            saved_fp, status, response = cur.fetchone()
            if saved_fp != fp:
                return 422, MISMATCH
            return status, response
        cur.execute("""UPDATE pools SET seats_left = seats_left - 1
                       WHERE pool_id = %s AND seats_left >= 1""",
                    (body["pool_id"],))
        if cur.rowcount == 0:
            status, response = 409, '{"result":"no_seats"}'
        else:
            cur.execute("""INSERT INTO assignments (pool_id, employee_id)
                           VALUES (%s, %s)""",
                        (body["pool_id"], body["employee_id"]))
            status, response = 201, '{"result":"assigned"}'
        cur.execute(SAVE, (status, response, client_id, key))
    return status, response
```
>
> **Part B**
>
| Request | Response | Seats left | Why |
| --- | --- | --- | --- |
| 1 | 201 assigned | 0 | It owns K1 and takes the seat |
| 2 | 201 assigned (replay) | 0 | It waits, gets 0 rows, and the fingerprint matches |
| 3 | 422 mismatch | 0 | K1 belongs to Ana's request |
| 4 | 409 no seats | 0 | A new intent, refused, and the refusal is saved |
| 5 | 409 no seats (replay) | 5 | Same key, same answer, even though seats now exist |
| 6 | 201 assigned | 4 | A new key states a new intent |
>
> Request 5 is the one to study. A key stands for one attempt with one recorded outcome. Trying again after a refusal is a new decision, so it needs a new key.

> [!question] Transfer: "We can generate the keys ourselves"  
> A café's tipping service proposes: "Clients should not have to send keys. The server will use the hash of the request body as the key." A customer tips the same barista $1.00 on Monday and again on Friday, with identical bodies. What happens, and what is the correct design?

> [!check]- Answer & Why  
> **Friday's tip is silently dropped.** Its hash equals Monday's, so the server replays Monday's success. The customer is told the tip was paid, but no money moved.
>
> A key and a fingerprint answer different questions:
>
> - **Key:** *which intent is this?* Only the caller knows whether a request is a retry or a second tip.
> - **Fingerprint:** *is the content still what that intent said?*
>
> Require the client to create a key for each intended tip, save it, and reuse it only for retries. Keep the hash as the fingerprint. Adding the date to the server-made key does not fix it: two real tips on one day still merge, and a retry just after midnight pays twice.

### Retention Anchors

**Decision triggers**

- "Could this value-moving request arrive twice?" Require a key.
- "I am about to `SELECT` and then `INSERT` if missing." Replace both with a unique insert and read the rows-affected count.
- "This handler calls another company's system." One database transaction is no longer enough.

**Invariants**

- One `(client_id, key)` has at most one committed effect.
- The claim, the effect and the saved answer commit together.
- Same key and same fingerprint give the same answer.
- Same key and a different fingerprint move nothing.

**Order to remember:** claim → compare → replay, or claim → act → save.

**Error traps**

- A conditional update prevents overspending, not paying twice.
- Uniqueness prevents the second copy. A prior lookup does not.
- A fingerprint is for checking content, not for inventing keys.
- Overwriting a balance alone loses the history. Post to the journal and treat stored balances as copies of it.
- Money is never a floating-point number, including inside the request you hash.
