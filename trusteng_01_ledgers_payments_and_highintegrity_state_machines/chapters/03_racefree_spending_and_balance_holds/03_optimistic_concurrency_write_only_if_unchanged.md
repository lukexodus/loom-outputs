## Optimistic Concurrency: Write Only If Unchanged

### Advance Organizer

**Goal.** Spend money safely when your program has to **read** a row, **decide** something in application code, and then **write** the result.

**What you already have.**

- **One statement that checks and spends.** An `UPDATE` whose `WHERE` clause tests for enough funds does the check and the spend together, and "rows affected" tells you whether it happened.
- **Row locks.** `SELECT ... FOR UPDATE` makes other writers and other locking readers of that row wait until your transaction ends.

**When this procedure applies.** The decision is awkward to fit into one `UPDATE`, and you don't want to lock the row while you are deciding.

**Assumptions for this unit.** The database is PostgreSQL at READ COMMITTED. The caller is already authenticated and allowed to spend from the wallet. All amounts are whole numbers of cents, never floating-point values.

> [!question] Entry Prediction  
> Wallet 42 holds `10000` cents. Two requests arrive together, each spending `7000`. Both run this code:
>
> 
>
```sql
BEGIN;
SELECT funds_minor FROM wallets WHERE id = 42;      -- program reads 10000
-- program: 10000 >= 7000, so new_funds = 3000
UPDATE wallets SET funds_minor = 3000 WHERE id = 42;
-- record journal entry: debit wallet 7000, credit seller payable 7000
COMMIT;
```
>
> The table also has `CHECK (funds_minor >= 0)`. How many spends succeed, what does the row say afterwards, and what does the journal say?

> [!check]- Answer & Why  
> **Both succeed.**
>
| Step | Request A | Request B | Committed `funds_minor` |
| --- | --- | --- | --- |
| 1 | reads 10000 |  | 10000 |
| 2 |  | reads 10000 | 10000 |
| 3 | writes 3000, commits |  | 3000 |
| 4 |  | writes 3000, commits | 3000 |
>
> The row says `3000`. The journal says `14000` was spent from a wallet that held `10000`, so the balance derived from the journal is `-4000`.
>
> This is a **lost update**: B overwrote A's result using a number B had read before A changed it. The `CHECK` constraint does not help, because `3000` is a perfectly legal value. The value is wrong only because it is **stale** (based on old information).

### Conceptual Why + Worked Example

#### The idea

B's write should have carried a condition: *"apply this only if the row is still the one I read."*

To make that testable, add a **version column**: a whole number on the row that goes up by one every time anyone changes the row.

A **compare-and-swap write** is an `UPDATE` that compares the version you saw with the version stored now, and swaps in your new values only if they match:

```sql
UPDATE wallets
SET    funds_minor = :new_funds,
       version     = version + 1
WHERE  id = :id
  AND  version = :seen_version;
```

- **1 row affected:** nobody changed the row since you read it. Your write applied.
- **0 rows affected:** your information is out of date (or the row no longer exists). Nothing was written.

This approach is called **optimistic concurrency**. You proceed as if nobody will interfere, and you check that assumption at the moment of writing.

#### Where the lock is, and is not

The plain `SELECT` takes **no row lock**. Other requests can read the same row and even change it while your program is thinking. The version column is ordinary data, not a lock.

The `UPDATE` does lock the row it changes, as every `UPDATE` does, and holds that lock until commit. If a second `UPDATE` arrives in that window, it waits. After the first commits, PostgreSQL rechecks the second statement's `WHERE` against the **new** row. The version no longer matches, so it affects 0 rows.

|  | `SELECT ... FOR UPDATE` | Version check |
| --- | --- | --- |
| Row lock begins | at the read | at the write |
| A competing spender | waits, then reads fresh values | reads and decides, then may be rejected |
| Cost of a collision | waiting | redoing the work |

#### Worked example: promo credit first, then cash

A wallet row holds two amounts. Purchases use promo credit first and cash second. Your program computes the split, and the journal lines depend on it. In this platform's chart of accounts, promo and cash are separate liability accounts (amounts the platform owes the user).

The wallet row is a **materialized balance**: a stored copy kept for fast decisions. The append-only journal remains the record, so the row and the journal entry must change in the same transaction.

Starting row: `promo_minor = 2000`, `cash_minor = 8000`, `version = 7`.

```python
MAX_ATTEMPTS = 3

def spend(conn, wallet_id, amount, order_ref, seller_id):
    # amount is a positive whole number of cents
    for attempt in range(MAX_ATTEMPTS):
        with conn.transaction():  # new transaction, commits on normal exit
            row = conn.execute(                                  # 1. READ
                "SELECT promo_minor, cash_minor, version "
                "FROM wallets WHERE id = %s",
                (wallet_id,)).fetchone()
            if row is None:
                return "no_such_wallet"
            promo, cash, seen = row

            if promo + cash < amount:                            # 2. DECIDE
                return "insufficient_funds"
            from_promo = min(promo, amount)
            from_cash = amount - from_promo

            result = conn.execute(                   # 3. WRITE IF UNCHANGED
                "UPDATE wallets SET promo_minor = %s, cash_minor = %s, "
                "version = version + 1 "
                "WHERE id = %s AND version = %s",
                (promo - from_promo, cash - from_cash, wallet_id, seen))

            if result.rowcount == 1:
                post_spend_entry(conn, order_ref, wallet_id, seller_id,
                                 from_promo, from_cash)  # skips zero lines
                return "ok"
        sleep_briefly(attempt)          # 4. short random pause, then RE-READ
    return "busy_try_again"             # nothing was written
```

| Step | Why it is there |
| --- | --- |
| Read values **and** version in one `SELECT` | The version must describe exactly the values you are deciding from. |
| Decide inside the loop | A new balance can change the answer. |
| `version = %s` in `WHERE` | The comparison and the write happen in one statement, leaving no gap between them. |
| Post the entry only after `rowcount == 1` | A rejected attempt must leave no journal entry. |
| Same transaction for row and entry | If posting fails, the wallet change is rolled back too. |
| Limited attempts | The request cannot loop forever. |

#### Trace two purchases

Request A spends `7000`. Request B spends `3000`.

```mermaid
sequenceDiagram
    participant A as Request A (spend 7000)
    participant DB as Wallet row 42
    participant B as Request B (spend 3000)
    A->>DB: SELECT
    DB-->>A: promo 2000, cash 8000, version 7
    B->>DB: SELECT
    DB-->>B: promo 2000, cash 8000, version 7
    A->>DB: UPDATE where version is 7
    DB-->>A: 1 row, now version 8, locked until commit
    B->>DB: UPDATE where version is 7
    Note over DB,B: B waits for A to finish
    A->>DB: post journal entry and COMMIT
    DB-->>B: 0 rows, stored version is 8
    Note over B: end transaction, pause
    B->>DB: SELECT again
    DB-->>B: promo 0, cash 3000, version 8
    B->>DB: UPDATE where version is 8
    DB-->>B: 1 row, now version 9
    B->>DB: post journal entry and COMMIT
```

Look at how B's **decision changed**:

| B's attempt | Saw (promo, cash) | From promo | From cash | Result |
| --- | --- | --- | --- | --- |
| 1 | 2000, 8000 | 2000 | 1000 | rejected |
| 2 | 0, 3000 | 0 | 3000 | applied |

The final row is `0, 0, version 9`. The journal shows `10000` spent, which matches.

#### Why you cannot resend the old write

**Re-read and retry** means repeating the whole cycle: read, decide, compute, write.

- Resending B's first statement unchanged still says `version = 7`, so it can never succeed.
- Fetching only the new version and resending B's old amounts is worse. It would succeed, set cash to `7000` when the true result is `0`, and record `2000` of promo credit that A had already used.

The version number is evidence about **particular values**. When the evidence expires, so does everything you computed from those values.

### Faded Example

A rewards program lets members redeem points. Gold members pay 80% of the listed cost, rounded **down** to a whole point. Fill in blanks A to E.

```python
def redeem(conn, member_id, base_cost, redemption_ref):
    for attempt in range(3):
        with conn.transaction():
            points, tier, seen = conn.execute(   # member assumed to exist
                "SELECT points, tier, __A__ FROM loyalty WHERE member_id = %s",
                (member_id,)).fetchone()

            cost = base_cost * 80 // 100 if tier == "gold" else base_cost
            if __B__:
                return "not_enough_points"

            result = conn.execute(
                "UPDATE loyalty SET points = %s, __C__ "
                "WHERE member_id = %s AND __D__",
                (points - cost, member_id, seen))

            if result.rowcount == 1:
                post_redeem_entry(conn, redemption_ref, member_id, cost)
                return "ok"
        __E__
    return "busy_try_again"
```

> [!question] Fill the blanks, then predict
>
> 1. What goes in A, B, C, D and E?
> 2. An administrator downgrades this member from gold after your `SELECT` but before your `UPDATE`. What happens?

> [!check]- Answer & Why
>
> - **A:** `version`. It must be read together with the values it describes.
> - **B:** `points < cost`. Compare against the cost actually charged, not `base_cost`.
> - **C:** `version = version + 1`. Without this, others holding the old version would still be accepted.
> - **D:** `version = %s`. This is the comparison that rejects stale writes.
> - **E:** `sleep_briefly(attempt)`. The loop then starts a new transaction that reads everything again. Nothing from the rejected attempt is reused.
>
> **Question 2:** it depends on the administrator's write. If it increases `version`, your `UPDATE` affects 0 rows, and the next attempt charges the non-gold cost. If it does not, your `UPDATE` succeeds and applies a discount the member no longer has. The points did not change, but an input to your decision did.

### Boundary Conditions & Failure Modes

#### The check can be defeated

- **One writer forgets the version.** Suppose a deposit runs `SET cash_minor = cash_minor + 500` and leaves `version` alone. A spender holding the old version passes the check and overwrites the deposit. **Every** write to the row must increase the version. Route writes through a single function, or use a database trigger (code the database runs automatically on each update) to increase it.
- **Comparing the balance instead of a version.** A balance can go from 100 to 80 and back to 100. `WHERE funds_minor = 100` then passes even though things happened in between. It also misses changes to other columns, such as `tier`. A version only moves forward.
- **Decisions that read other rows.** A version check guards only the row named in its `WHERE`. If your decision also depended on other rows, those can change unnoticed, which opens the door to write skew. The next unit takes this up.
- **A different isolation level or database.** The "0 rows" behaviour traced above assumes PostgreSQL at READ COMMITTED. Stricter levels or other databases can behave differently, so test before reusing the loop.
- **Two rows in one transaction.** Each `UPDATE` must affect 1 row, otherwise roll back all of them. These updates still take row locks, so keep a consistent lock order to avoid deadlock.

#### How often conflicts happen changes the choice

When collisions are rare, almost every request succeeds on its first try. You pay for a redo only occasionally.

When many requests target one row, most of the work gets thrown away. Consider a simplified model: $N$ requests read together, one wins each round, and all the others read again together. The total number of attempts is

$$
N + (N-1) + \dots + 1 = \frac{N(N+1)}{2}
$$

| Simultaneous requests | Attempts with version check | Attempts with a row lock (one each, in a queue) |
| --- | --- | --- |
| 2 | 3 | 2 |
| 10 | 55 | 10 |
| 50 | 1275 | 50 |

Real arrivals are less perfectly synchronized, and random pauses help, but the direction holds. With a limit of 3 attempts, many requests in a crowd will also give up. No money is lost, but customers are turned away.

| Situation | Reasonable first choice |
| --- | --- |
| The whole decision fits in one `UPDATE` | Atomic conditional update |
| Decision needs program code, collisions rare | Version check |
| Decision needs program code, collisions frequent | `SELECT ... FOR UPDATE` |
| A person thinks between the read and the write | Version check |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Find the money bug  
> A seller is owed `9000`. This code records a `6000` payout against that amount.
>
> 
>
```python
owed, seen = read_owed_and_version(conn, seller_id)
if owed < amount:
    return "insufficient"
new_owed = owed - amount

for attempt in range(5):
    with conn.transaction():
        result = conn.execute(
            "UPDATE seller_balances SET owed_minor = %s, version = version + 1 "
            "WHERE seller_id = %s AND version = %s",
            (new_owed, seller_id, seen))
        if result.rowcount == 1:
            post_payout_entry(conn, payout_ref, seller_id, amount)
            return "ok"
        seen = read_version(conn, seller_id)
return "busy_try_again"
```
>
> After the first read, a `5000` refund is recorded against this seller and increases the version. What ends up in the row and in the journal? How do you fix the code?

> [!check]- Answer & Why  
> The refund leaves the row at `4000`. Attempt 1 affects 0 rows. The code then refreshes **only the version**, and attempt 2 writes the old `new_owed = 3000`, which succeeds.
>
> - The row says the seller is still owed `3000`.
> - The journal says $9000 - 5000 - 6000 = -2000$.
>
> The payout should have been refused, because `6000` exceeds `4000`.
>
> **Fix:** move the read, the sufficiency check and the calculation of `new_owed` **inside** the loop, with each attempt in its own transaction. Read `owed_minor` and `version` in one `SELECT`, and delete the version-only refresh.

> [!question] Problem 2: A new setting  
> Two operators open the same seller's settings screen. It shows a fee of 300 basis points (hundredths of a percent, so 3%) and weekly payouts. One lowers the fee to 250. A minute later the other, whose screen still shows 300, changes payouts to daily. Saving submits **all** fields.
>
> Design the save operation. What should happen on a conflict, and why not lock the row when the screen opens?

> [!check]- Answer & Why  
> Send `version` to the browser with the settings and require it back on save:
>
> 
>
```sql
UPDATE seller_terms
SET fee_bps = :fee, payout_schedule = :schedule, version = version + 1
WHERE seller_id = :id AND version = :version_shown_on_screen;
```
>
> The first save succeeds. The second affects 0 rows, so the fee cannot silently return to 300.
>
> **Do not retry automatically.** The decision was made by a person looking at old values. Show the current settings and let that person apply the change again. Re-read and retry means that whoever made the decision makes it again.
>
> **Do not substitute the latest version on the server** when the save arrives. That would pair old form values with a new version, the same bug as Problem 1.
>
> A row lock lasts only as long as its transaction. Holding a transaction open while someone reads a screen would block other writers for minutes, or indefinitely if the tab is abandoned.

> [!question] Problem 3: A crowded row  
> One row stores the platform's total fee revenue, and every purchase adds to it. Twenty purchases arrive together. Each uses a version check with at most 3 attempts. Using the simplified model, how many succeed? What would you use instead?

> [!check]- Answer & Why  
> One wins each round, so only **3 succeed** and 17 give up, after $20 + 19 + 18 = 57$ attempts.
>
> Adding a fee requires no decision based on the old total. Let the database do the addition:
>
> 
>
```sql
UPDATE platform_totals
SET fee_revenue_minor = fee_revenue_minor + :fee,
    version = version + 1
WHERE id = 1;
```
>
> Run it in the same transaction as the journal entry. The updates still queue on the row, but none is rejected for being stale. Keep the version increase if any other code uses a version check on this row.

### Retention Anchors

**Decision triggers**

- "I read a value, my code computes from it, then I write it back" means the write needs protection.
- One statement can do it: use one statement. Rare collisions: check the version. Frequent collisions: lock.
- A person or a separate request sits between read and write: carry the version with the data.

**Invariants**

- Every change to a versioned row increases its version.
- The version you compare was read together with the values you used.
- A rejected attempt leaves no journal entry.
- The stored balance and its journal entry commit together.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Optimistic locking locks the row when I read it." | The read takes no row lock. The write is checked, and locks the row only from the `UPDATE` until commit. |
| "On conflict, send the write again." | Re-read, re-decide, recompute, then write. |
| Ignoring rows affected | 0 rows means **not done**. |
| "A `CHECK` on the balance will catch it." | A stale value can be non-negative and still wrong. |
