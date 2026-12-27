## The Capture That Races the Expiry

### Advance Organizer

**Goal.** By the end of this unit, you can write capture, release and expiry so that **exactly one** of them succeeds for any hold, however their timing overlaps.

**What you already have**

- **Balance holds:** a hold record reserves part of a wallet, then is captured (charged) or released (freed).
- **SERIALIZABLE with retry:** the database may reject a transaction that conflicts with another, and you rerun the whole transaction.
- **Atomic conditional update** (ch03.it01): one `UPDATE` checks a condition and changes the row, and the rows-affected count tells you whether it happened.

**What's new**

- **Hold expiry:** each hold has a deadline, after which it can no longer be captured and its money should become available again.
- **Single-winner status change:** many operations may try to finish a hold, but only one can.
- **Expiry condition inside the write:** the deadline is tested by the same statement that changes the hold.

**When this procedure applies.** Use it whenever something is *pending*, has a *deadline*, and can be finished in *more than one way*. Examples include card-style holds, seat reservations, limited offers and invitations.

### The Setup

A **job** is a program that runs on a schedule, with no user asking for it. Here, an expiry job wakes up, finds overdue holds and frees their money. A **race** happens when the result depends on which of two operations gets somewhere first.

```sql
CREATE TABLE wallets (
  wallet_id bigint PRIMARY KEY,
  currency  text   NOT NULL,
  posted    bigint NOT NULL,   -- minor units, kept in step with the journal
  held      bigint NOT NULL,   -- total of this wallet's active holds
  CHECK (held >= 0),
  CHECK (posted - held >= 0)   -- available balance is never negative
);

CREATE TABLE holds (
  hold_id    bigint PRIMARY KEY,
  wallet_id  bigint NOT NULL REFERENCES wallets,
  amount     bigint NOT NULL CHECK (amount > 0),
  status     text   NOT NULL
             CHECK (status IN ('active','captured','released','expired')),
  expires_at timestamptz NOT NULL   -- an exact instant in time
);
```

`posted` is what the platform owes the user, written as a positive number. It and `held` are stored copies for fast checking. They are not safe just because they are columns. They stay trustworthy only if every change to them commits together with the event that caused it, and if you can recompute them from the journal and the holds.

Our starting data, in US cents:

| Item | Value |
| --- | --- |
| `posted` | 10000 |
| Hold A (`hold_id` 101), expires at 12:00:00 | 3000 |
| Hold B (`hold_id` 102), expires later | 4000 |
| `held` | 7000 |
| Available (`posted - held`) | 3000 |

### The Naive Version

This code looks careful. It checks both the status and the deadline before charging.

```python
def capture_broken(conn, hold_id):
    wallet_id, amount, status, expires_at = conn.execute(
        "SELECT wallet_id, amount, status, expires_at "
        "FROM holds WHERE hold_id = %s", (hold_id,)).fetchone()

    if status == "active" and expires_at > utc_now():      # CHECK
        with conn.transaction():                           # ...then ACT
            conn.execute("UPDATE holds SET status = 'captured' "
                         "WHERE hold_id = %s", (hold_id,))
            conn.execute("UPDATE wallets SET posted = posted - %s, "
                         "held = held - %s WHERE wallet_id = %s",
                         (amount, amount, wallet_id))
```

> [!question] Entry Prediction  
> Capture reads hold A at 11:59:59.990 and passes the check. It then stalls for 20 milliseconds. At 12:00:00.005 the expiry job marks A `expired`, lowers `held` by 3000 and commits. Capture then resumes.
>
> What are the final `posted` and `held`? Does any `CHECK` constraint stop this?

> [!check]- Answer & Why  
> `posted` = **7000** and `held` = **1000**. No constraint fires.
>
| Step | `posted` | `held` | Hold A |
| --- | --- | --- | --- |
| Start | 10000 | 7000 | active |
| Expiry job commits | 10000 | 4000 | expired |
| Capture resumes and commits | 7000 | 1000 | captured |
>
> **Why it is wrong:** hold A's 3000 was subtracted from `held` twice. Hold B is still active for 4000, but `held` says only 1000. The wallet shows 6000 available when the right figure after this charge is 3000.
>
> **Why nothing complains:** 1000 is not negative, and 7000 − 1000 is not negative. The error is silent. You would find it only with an invariant query that compares `held` with the active holds:
>
> 
>
```sql
SELECT SUM(amount) FROM holds
 WHERE wallet_id = 1 AND status = 'active';   -- 4000, but held says 1000
```

This is the **check-then-act gap** from the double-spend you reproduced under READ COMMITTED (ch01.it03). There, two spends trusted the same old balance. Here, capture trusts an old status and an old clock reading.

```mermaid
sequenceDiagram
    participant C as Capture request
    participant DB as Database
    participant J as Expiry job
    C->>DB: Read hold A at 11:59:59.990
    DB-->>C: active, not yet expired
    Note over C: stalls, its answer is now getting old
    J->>DB: Expire hold A and free 3000, COMMIT
    C->>DB: Set captured with no condition
    C->>DB: Charge 3000 and free 3000 again, COMMIT
    Note over DB: held is now too low by 3000
```

**"But the job and a capture will never run at the same moment."** They do not need to run at the same instant. The job only has to run *somewhere between* capture's read and capture's write. A slow network, a busy server or a wait for a lock can all stretch that gap. People also tend to act close to deadlines. Running the job less often makes the collision rarer, but it remains possible.

### Conceptual Why + Worked Example

#### The idea

A hold starts as `active` and can leave that state only once. The other three statuses are **terminal**, meaning there is no way out of them.

```mermaid
stateDiagram-v2
    [*] --> active : reserve
    active --> captured : capture, before deadline
    active --> released : release
    active --> expired : expiry job, deadline reached
    captured --> [*]
    released --> [*]
    expired --> [*]
```

Each arrow leaving `active` becomes **one conditional update** whose `WHERE` says `status = 'active'`. This is your check-and-spend statement from ch03.it01, applied to a status instead of a balance.

Why does this give one winner?

1. The first `UPDATE` to reach the row locks it until its transaction ends.
2. A second `UPDATE` on that row must wait.
3. If the first commits, PostgreSQL under READ COMMITTED re-checks the second's `WHERE` against the **new** row.
4. The status is no longer `active`, so the second changes **0 rows**.

If the first rolls back instead, the hold is still `active` and the second can proceed.

#### Step 1: Give every hold a deadline

```sql
BEGIN;
UPDATE wallets SET held = held + 3000
 WHERE wallet_id = 1 AND posted - held >= 3000;   -- 0 rows? ROLLBACK
INSERT INTO holds (hold_id, wallet_id, amount, status, expires_at)
VALUES (101, 1, 3000, 'active', now() + interval '15 minutes');
COMMIT;
```

*Why:* the database sets the deadline with its own clock. Later comparisons use that same clock, so differences between application servers do not matter.

#### Step 2: Capture, with the deadline inside the write

The code below assumes `conn.autocommit = True`, so each `conn.transaction()` block starts a fresh transaction. `RETURNING` hands back columns from the row the statement changed.

```python
def capture(conn, hold_id):
    with conn.transaction():
        row = conn.execute("""
            UPDATE holds SET status = 'captured'
             WHERE hold_id = %s
               AND status = 'active'       -- nobody else has finished it
               AND expires_at > now()      -- and it is not overdue
         RETURNING wallet_id, amount
        """, (hold_id,)).fetchone()

        if row is None:                    # 0 rows: we did not win
            return False                   # so touch no money

        wallet_id, amount = row
        conn.execute("""
            UPDATE wallets SET posted = posted - %s, held = held - %s
             WHERE wallet_id = %s
        """, (amount, amount, wallet_id))
        post_capture_entry(conn, hold_id, wallet_id, amount)
    return True
```

*Why each part is there:*

- **Status condition:** picks a single winner.
- **Time condition:** enforces the deadline even if the job is late or has crashed.
- **`row is None` check:** losing is a normal result, not an exception. Code that ignores it moves money anyway.
- **One transaction:** status, balances and journal entry all commit, or none of them do.

Here `post_capture_entry` calls your single posting function with the unique business reference `capture:101`:

| Account | Signed amount (debit +) |
| --- | --- |
| User wallet (liability) | +3000 |
| Seller payable | −3000 |
| **Sum** | **0** |

#### Step 3: Make the expiry job compete by the same rule

```python
def expire_one(conn, hold_id):
    with conn.transaction():
        row = conn.execute("""
            UPDATE holds SET status = 'expired'
             WHERE hold_id = %s
               AND status = 'active'
               AND expires_at <= now()
         RETURNING wallet_id, amount
        """, (hold_id,)).fetchone()

        if row is None:
            return False

        wallet_id, amount = row
        conn.execute("UPDATE wallets SET held = held - %s "
                     "WHERE wallet_id = %s", (amount, wallet_id))
    return True

def expire_due(conn):
    due = conn.execute(
        "SELECT hold_id FROM holds "
        "WHERE status = 'active' AND expires_at <= now()").fetchall()
    for (hold_id,) in due:
        expire_one(conn, hold_id)
```

*Why:* the `SELECT` only produces a list of **candidates**. It may be out of date by the time the loop reaches a hold, and that is safe because `expire_one` decides again inside its write. Two copies of the job can even run together, and only one will free each hold.

No journal entry is posted, because no money changed owners. A reservation simply ended.

#### Run the race again

Suppose capture's transaction starts at 11:59:59.990 and the job's starts at 12:00:00.005.

```mermaid
sequenceDiagram
    participant C as Capture request
    participant DB as Hold A row
    participant J as Expiry job
    C->>DB: Set captured if active and before deadline
    DB-->>C: 1 row, row is now locked
    J->>DB: Set expired if active and past deadline
    Note over J,DB: job waits for the lock
    C->>DB: Charge wallet, post entry, COMMIT
    DB-->>J: Re-check finds status captured, 0 rows
    Note over J: job moves no money
```

If the job reaches the row first, the roles swap: it changes 1 row and capture changes 0.

| Who writes first | Capture | Expiry | `posted` | `held` |
| --- | --- | --- | --- | --- |
| Capture | wins | 0 rows | 7000 | 4000 |
| Expiry | 0 rows | wins | 10000 | 4000 |

Both outcomes are correct. The design does not promise *who* wins near the deadline. It promises that there is **one** winner and that the money matches it.

### Faded Example

A user cancels a purchase, so the hold must be released.

> [!question] Fill the three blanks
>
> 
>
```python
def release(conn, hold_id):
    with conn.transaction():
        row = conn.execute("""
            UPDATE holds SET status = 'released'
             WHERE hold_id = %s
               AND ______________          -- (1)
         RETURNING wallet_id, amount
        """, (hold_id,)).fetchone()
        if ______________:                 # (2)
            return False
        wallet_id, amount = row
        conn.execute("""
            UPDATE wallets SET ______________   -- (3)
             WHERE wallet_id = %s
        """, (amount, wallet_id))
    return True
```
>
> Also explain whether release needs `expires_at > now()`.

> [!check]- Answer & Why
>
> 1. `status = 'active'`. Without it, a release could overwrite `captured` and free money that was already charged.
> 2. `row is None`. A loser must not touch the wallet.
> 3. `held = held - %s`. Only the reservation ends. `posted` stays the same because nothing was charged.
>
> **The time condition:** this unit's choice is to leave it out. Releasing an overdue hold frees the same money that expiry would, so the only difference is the recorded status. Capture needs the condition because the deadline *forbids* charging. If your business rules need overdue holds to be recorded as `expired`, add the condition.

### Boundary Conditions & Failure Modes

**`now()` is the transaction's start time.** In PostgreSQL it does not advance while a transaction runs or waits. So our rule is precisely this: *a capture is on time if its transaction began before the deadline.* Keep that transaction short and make the status change its first statement. A transaction opened minutes earlier could otherwise capture using an old time.

**A late or dead job.** Capture still refuses overdue holds. However, their amounts stay in `held`, so users see less available money than they should. This errs on the safe side, but you should watch for it:

```sql
SELECT hold_id, expires_at FROM holds
 WHERE status = 'active' AND expires_at < now() - interval '5 minutes';
```

**Stricter isolation levels.** Under REPEATABLE READ or SERIALIZABLE, the loser may get a serialization failure where you expected 0 rows. Your retry wrapper reruns the whole transaction, and the new attempt sees the finished status.

**Lock order.** Capture, release and expiry all lock the hold first and the wallet second. Keep that order to avoid deadlocks among them. Expiring one hold per transaction also keeps locks brief.

**One forgotten writer.** An admin script that runs `UPDATE holds SET status = ...` without `status = 'active'` breaks the guarantee. Every path that changes status must follow the rule.

**What 0 rows does not tell you.** The hold may be missing, captured, released or overdue. You may read it afterward to choose an accurate message. Do not use that read to force another write.

**External payment providers.** This unit protects records inside your database. A provider's API cannot simply join your database commit, so calling it from inside `capture` would leave a crash window between the two systems. Winning the status change does not solve that problem.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Review this code  
> Find every flaw. For each one, describe a sequence of events that damages the data.
>
> 
>
```python
# capture
hold = read_hold(conn, hold_id)
if hold.status == "active" and hold.expires_at > datetime.now(timezone.utc):
    with conn.transaction():
        conn.execute("UPDATE holds SET status='captured' "
                     "WHERE hold_id=%s AND status='active'", (hold_id,))
        move_money(conn, hold)

# expiry job
due = conn.execute("SELECT hold_id, wallet_id, amount FROM holds "
    "WHERE status='active' AND expires_at <= now()").fetchall()
for hold_id, wallet_id, amount in due:
    with conn.transaction():
        conn.execute("UPDATE holds SET status='expired' "
                     "WHERE hold_id=%s", (hold_id,))
        conn.execute("UPDATE wallets SET held = held - %s "
                     "WHERE wallet_id=%s", (amount, wallet_id))
```

> [!check]- Answer & Why
>
> 1. **Capture ignores rows affected.** The job expires the hold after the read. Capture's update changes 0 rows, yet `move_money` still runs. The status condition is useless if nobody reads the result.
> 2. **The deadline is checked outside the write.** The request passes the `if`, stalls past the deadline while the job has not run, then captures an overdue hold.
> 3. **The application server's clock decides.** A server running two minutes slow accepts captures two minutes late.
> 4. **The job's update has no status condition.** A capture commits after the job's `SELECT`. The job overwrites `captured` with `expired` and subtracts the amount from `held` again.
> 5. **The job's update has no time condition.** It trusts the earlier list. If anything moved the deadline later in the meantime, the hold is expired too early.
> 6. **The job ignores rows affected.** Adding conditions is not enough. Its wallet update must run only if it changed 1 row.
>
> **Fix:** use `capture` and `expire_one` from the worked example.

> [!question] Problem 2: Transfer to a new case  
> A workspace sends an invitation that reserves one seat for 7 days. The invitee can **accept**, an admin can **revoke**, the invitation can **expire**, and an admin can **extend** the deadline. The status starts as `pending`.
>
> Write the `SET` and `WHERE` clauses for all four operations. Then explain what happens if the job has listed an invitation as overdue, but an extension commits before the job writes.

> [!check]- Answer & Why
>
| Operation | `SET` | `WHERE` (plus the invite ID) |
| --- | --- | --- |
| Accept | `status='accepted'` | `status='pending' AND expires_at > now()` |
| Revoke | `status='revoked'` | `status='pending'` |
| Expire | `status='expired'` | `status='pending' AND expires_at <= now()` |
| Extend | `expires_at = now() + interval '7 days'` | `status='pending' AND expires_at > now()` |
>
> Only the operation that changes 1 row may adjust seats or create a membership, and it does so in the same transaction.
>
> **The extension race:** the extension began before the old deadline, and the job began after it. When the job writes, its `WHERE` is checked against the new row. The status is still `pending`, but `expires_at` is now in the future, so the job changes **0 rows**. A status condition alone would have expired a freshly extended invitation.
>
> **Why extend is not a fifth status:** it leaves the invitation `pending`. It still changes something the other operations depend on, so it needs its own conditions.

### Retention Anchors

**Decision triggers**

- You see a deadline plus more than one way to finish something: put a conditional update on **every** way out.
- You see `SELECT`, then `if`, then `UPDATE`: move the condition into the `UPDATE`.
- You see a scheduled job changing state: treat it as one more competing user.

**Invariants**

- A hold leaves `active` at most once.
- Only the transaction that changed 1 row moves money.
- `held` equals the total of the wallet's active holds.
- No capture transaction that began at or after `expires_at` succeeds.

**Error traps**

| Tempting belief | Reality |
| --- | --- |
| "I checked the time just before capturing." | The answer can be out of date by the time you write. |
| "The job and capture will never collide." | Any overlap between a read and its write is enough. |
| "The status condition protects me." | Only if you act on rows affected. |
| "The job will enforce the deadline." | The job cleans up. The capture's `WHERE` enforces. |

**One sentence to keep:** *check status and time in the same statement that changes the hold, then move money only if you won.*
