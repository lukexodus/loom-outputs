## One Statement That Checks and Spends

### Advance Organizer

**Goal.** Rewrite "read the balance, check it in code, then write it" as **one guarded `UPDATE`**, and predict what a second concurrent session does with it.

**What you bring**

- **Double-spend (ch01.it03):** under READ COMMITTED, two sessions both read the same funds, both pass the check and both spend.
- **Lost update (ch00.it06):** one session's write silently overwrites another's because both calculated from the same old read.
- **Verified cache (ch02.it10):** a stored balance is a fast copy of what the postings say. It is updated in the same transaction and checked against them.

**When this procedure applies.** A spend is allowed or refused based on **a value held in one row**, and the spend changes that same row.

**New terms**

| Term | Plain meaning |
| --- | --- |
| Atomic conditional update | One `UPDATE` whose `WHERE` clause holds the business check (the **guard**), so checking and changing happen in one statement |
| Rows-affected as the decision result | The number of rows the `UPDATE` changed *is* the answer: 1 means spent, 0 means not spent |
| Non-negative balance constraint | A database `CHECK` rule that rejects any write leaving the balance below zero |

**Setup.** This unit uses PostgreSQL at its default level, READ COMMITTED. Amounts are whole numbers of minor units (cents), never floating-point.

A user wallet is money the platform owes the user, which makes it a liability. With "debit positive, credit negative", a funded wallet therefore has a *negative* posting sum. The cached column stores the amount owed as a positive number:

$$
\text{balance\_minor} = -\sum \text{wallet posting amounts}
$$

---

> [!question] Entry Prediction  
> A wallet holds 10000 cents. The table also has `CHECK (balance_minor >= 0)`. Two checkouts for 8000 cents run this code at the same time, and both finish the `SELECT` before either writes.
>
> 
>
```python
with conn.transaction():
    cur.execute("SELECT balance_minor FROM wallet_balances WHERE account_id = %s",
                (wallet_id,))
    balance = cur.fetchone()[0]
    if balance >= price:
        cur.execute("UPDATE wallet_balances SET balance_minor = %s WHERE account_id = %s",
                    (balance - price, wallet_id))
        record_sale()
```
>
> How many sales are recorded, what is the final balance, and does the `CHECK` stop anything?

> [!check]- Answer & Why  
> **Two sales, final balance 2000, and the `CHECK` stays silent.**
>
> Both sessions read 10000 and both calculate `10000 - 8000 = 2000` in application code. The second session may have to wait for the first to commit, but it then writes the number it *already calculated*. Writing 2000 over 2000 breaks no rule, so 16000 cents of goods have been sold against 10000 cents.
>
> The database was never told that 2000 meant "8000 less than whatever is there now".

---

### Conceptual Why + Worked Example

#### Why the old code fails, and what to change

The code above has a **check-then-act gap**: the decision is made on a value that can be out of date by the time the write happens. To close it, give the database both the check and the arithmetic:

```sql
UPDATE wallet_balances
   SET balance_minor = balance_minor - 8000   -- arithmetic on the row's current value
 WHERE account_id = 1
   AND balance_minor >= 8000;                 -- the guard
```

Each half has its own job. The **guard** decides whether spending is allowed. The **relative `SET`** ("current value minus 8000") makes sure no other session's spend is overwritten.

#### See it with two terminals

Create a scratch table:

```sql
CREATE TABLE demo_wallet (
    id            int PRIMARY KEY,
    balance_minor bigint NOT NULL CHECK (balance_minor >= 0)
);
INSERT INTO demo_wallet VALUES (1, 10000);
```

Open two `psql` sessions and type these in order:

| Step | Terminal A | Terminal B | What you see, and why |
| --- | --- | --- | --- |
| 1 | `BEGIN;` | `BEGIN;` | Two open transactions |
| 2 | `UPDATE demo_wallet SET balance_minor = balance_minor - 8000 WHERE id = 1 AND balance_minor >= 8000;` |  | `UPDATE 1`. A has made a new value, 2000, but has not committed it |
| 3 |  | *(same statement)* | **B hangs.** It wants to change a row that has an unfinished change from A |
| 4 | `COMMIT;` |  | B wakes and prints `UPDATE 0` |
| 5 |  | `COMMIT;` | Final balance: 2000 |

The important moment is step 4. B's statement began while the committed value was still 10000. PostgreSQL does **not** act on that old value. After A commits, it takes the newest version of the row, **tests the `WHERE` clause again** (is 2000 at least 8000?) and finds no match.

If A had rolled back at step 4, B would have continued with 10000 and printed `UPDATE 1`.

```mermaid
sequenceDiagram
    participant A as Session A
    participant R as Wallet row
    participant B as Session B
    A->>R: guarded UPDATE for 8000
    R-->>A: 1 row, new value 2000, uncommitted
    B->>R: guarded UPDATE for 8000
    Note over R,B: B finds an unfinished change and waits
    A->>R: COMMIT
    Note over R,B: B tests the guard again on 2000 and it fails
    R-->>B: 0 rows affected
```

So READ COMMITTED does **not** make double-spending unavoidable. A plain `SELECT` followed by a decision in code is exposed. An `UPDATE` that carries its own guard is re-tested against the latest committed row.

> [!question] Check: is half enough?  
> A colleague keeps the guard but calculates the new value in Python: `SET balance_minor = %s WHERE account_id = %s AND balance_minor >= %s`. Their test with two 8000-cent spends passes. Find amounts that break it, starting from 10000.

> [!check]- Answer & Why  
> Spend **3000** in A and **4000** in B. A writes 7000. B calculated `10000 - 4000 = 6000`. B's guard is tested again (`7000 >= 4000` is true), so B writes 6000.
>
> Both spends succeed, but the balance should be 3000. A's spend has vanished: a lost update. The test with 8000 passed only because the second guard happened to fail.

The four possible shapes, starting from 10000:

|  | `SET` uses a number calculated in code | `SET` uses `balance_minor - amount` |
| --- | --- | --- |
| **No guard** | Two 8000 spends both succeed, balance 2000 | Balance would be -6000 (a `CHECK` turns this into an error) |
| **Guard in `WHERE`** | 3000 and 4000 both succeed, balance 6000 (wrong) | **Correct** |

An `UPDATE` is therefore not automatically race-free. What it reads *inside the statement* matters.

#### The complete spend, as ledger code

The cached balance never replaces the journal. A mutable balance column on its own is unsafe for money, because it keeps no history and nothing can show that it is wrong. The guard, the balance change and the postings must commit together.

```sql
CREATE TABLE wallet_balances (
    account_id    bigint PRIMARY KEY REFERENCES accounts (id),
    currency      text   NOT NULL,
    balance_minor bigint NOT NULL,
    CONSTRAINT wallet_not_negative CHECK (balance_minor >= 0)
);
```

The scenario is a marketplace purchase: the buyer pays `price`, the seller is owed `price - fee`, and the platform earns `fee`.

```python
import psycopg

class Declined(Exception):
    pass

# conn = psycopg.connect(dsn, autocommit=True)
# so each conn.transaction() block is a real BEGIN ... COMMIT

def spend(conn, reference, wallet_id, seller_id, fee_id, currency, price, fee):
    # A negative price would pass the guard and ADD money.
    if not 0 < fee < price:
        raise ValueError("invalid amounts")
    try:
        with conn.transaction(), conn.cursor() as cur:
            # 1. Claim the business reference first.
            cur.execute(
                "INSERT INTO journal_entries (reference) VALUES (%s) RETURNING id",
                (reference,))
            entry_id = cur.fetchone()[0]

            # 2. Check and spend in one statement.
            cur.execute(
                """UPDATE wallet_balances
                      SET balance_minor = balance_minor - %s
                    WHERE account_id = %s
                      AND currency = %s
                      AND balance_minor >= %s""",
                (price, wallet_id, currency, price))

            # 3. The row count is the decision.
            if cur.rowcount != 1:
                raise Declined()          # rolls back step 1 too

            # 4. Record where the value went. These lines sum to zero.
            cur.executemany(
                """INSERT INTO postings (entry_id, account_id, currency, amount_minor)
                   VALUES (%s, %s, %s, %s)""",
                [(entry_id, wallet_id, currency, price),
                 (entry_id, seller_id, currency, -(price - fee)),
                 (entry_id, fee_id,    currency, -fee)])
        return "spent"                    # reached only after COMMIT succeeds
    except Declined:
        return "declined"
    except psycopg.errors.UniqueViolation:
        return "already_processed"
```

**Why this order?**

- **Reference before guard.** Suppose a purchase of 8000 succeeds and its request is then sent again. If the guard ran first, it would see 2000 and answer "declined" for a purchase that actually happened. Claiming the unique reference first gives the right answer, "already processed".
- **Rows-affected, with no second read.** A count of 0 can mean too little money, a wrong currency or a missing row. You may run a `SELECT` afterwards to word an error message, but never to overrule the refusal.
- **Constraint as well as guard.** The guard produces an orderly refusal. The `CHECK` is a backstop for some *other* code path that forgets the guard: that write fails with an error and rolls back.

---

### Faded Example

A seller asks to withdraw `amount` from what the platform owes them. The provider will pay it out of money it holds for the platform. Assume seller balances may never be negative here, and `seller_balances.balance_minor` stores the amount owed as a positive number.

> [!question] Fill in blanks A to F
>
> 
>
```python
with conn.transaction(), conn.cursor() as cur:
    cur.execute("INSERT INTO journal_entries (reference) VALUES (%s) RETURNING id",
                (payout_reference,))
    entry_id = cur.fetchone()[0]
    cur.execute(
        """UPDATE seller_balances
              SET balance_minor = ____A____
            WHERE account_id = %s AND currency = %s
              AND ____B____""",
        (____C____))
    if ____D____:
        raise Declined()
    # E: give the signed amount for each posting
    #    seller payable:               ____
    #    provider receivable account:  ____
# F: where does the call to the provider's payout API go?
```

> [!check]- Answer & Why
>
> - **A:** `balance_minor - %s`. The database subtracts from the current value, so no other withdrawal is overwritten.
> - **B:** `balance_minor >= %s`. The permission check sits on the row being changed.
> - **C:** `amount, seller_id, currency, amount`. The amount appears twice: once to subtract and once to test.
> - **D:** `cur.rowcount != 1`.
> - **E:** seller payable `+amount` (a debit reduces what you owe). Provider receivable `-amount` (a credit reduces an asset). The sum is zero.
> - **F:** **after** the block has committed. A rollback cannot take back money the provider has already sent. Calling after commit still leaves a **crash window** (committed, but never sent), which this statement does not solve. The committed entry is your evidence that a payout is owed.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The rule depends on several rows, such as a combined limit or a `SUM` of postings | Sessions may change or add different rows, so no re-test catches them (**write skew**) | This procedure alone is not enough |
| The guard reads other rows through a subquery | The re-test refreshes the target row, but other data can still be old | Guard on columns of the row you update |
| The same request arrives twice and funds cover both | The guard allows both, because it only prevents overspending | Unique business reference |
| REPEATABLE READ or SERIALIZABLE isolation | The waiting statement ends in an error instead of re-testing | The behaviour described here is for READ COMMITTED |
| A real event forces a balance below zero, such as a provider clawing back a disputed payment | The `CHECK` rejects a record of money that has already moved | Apply the constraint only where negative is truly impossible. Otherwise model the debt explicitly |
| A provider call is placed inside the transaction | Other spends on that wallet wait, and rollback cannot undo the external charge | Keep external calls outside |

On the last row: an all-or-nothing commit spanning your database and a payment provider (a "two-phase commit") would need the provider to prepare a charge and then wait for your database's verdict. A typical payment API gives you no way to join your transaction like that, so do not design around it.

**The guard also trusts the cache.** If a bug has inflated `balance_minor`, the guard will approve spending money that the postings do not support. Keep running the recomputation check:

```sql
SELECT w.account_id, w.balance_minor AS cached,
       -COALESCE(SUM(p.amount_minor), 0) AS from_postings
  FROM wallet_balances w
  LEFT JOIN postings p          -- keeps wallets that have no postings yet
    ON p.account_id = w.account_id AND p.currency = w.currency
 GROUP BY w.account_id, w.balance_minor
HAVING w.balance_minor <> -COALESCE(SUM(p.amount_minor), 0);
```

Any returned row is a violation to investigate.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: prepaid credits  
> A team has 500 export credits in `team_credits(team_id, credits)`.
>
> 1. Write the constraint and the statement that consumes `n` credits, and state how your code decides the outcome.
> 2. Jobs A (300), B (150) and C (100) overlap. Their updates reach the row in that order, and each commits when its turn finishes. Which succeed?
> 3. What changes if A rolls back instead?

> [!check]- Answer & Why
>
> 
>
```sql
ALTER TABLE team_credits ADD CONSTRAINT credits_not_negative CHECK (credits >= 0);

UPDATE team_credits
   SET credits = credits - :n
 WHERE team_id = :team AND credits >= :n;
```
>
> Require `n > 0`. One affected row means consumed. Zero means refused.
>
> **A commits:** A leaves 200. B tests `200 >= 150`, succeeds and leaves 50. C tests `50 >= 100` and gets **0 rows**.
>
> **A rolls back:** B starts from 500 and leaves 350. C then succeeds and leaves 250.
>
> Who wins depends on arrival order and on whether earlier transactions commit. In every order, the committed spends never exceed 500.

> [!question] Problem 2 (transfer): the last discounted seat  
> A course offers 100 discounted places, tracked in `campaigns(id, claimed, max_claims)`. A place is granted when the provider's "payment succeeded" webhook arrives. Webhooks can be delivered twice.
>
> 1. Design the transaction that grants a place.
> 2. With one place left, what happens to two *different* paid orders?
> 3. What happens to two deliveries of the *same* webhook?

> [!check]- Answer & Why  
> **Design.** Add `CHECK (claimed <= max_claims)`. In one transaction:
>
> 1. Insert a grant row with a **unique order reference**.
> 2. Run the guarded update:
>
>    
>
   ```sql
   UPDATE campaigns
      SET claimed = claimed + 1
    WHERE id = :campaign AND claimed < max_claims;
   ```
> 3. If 0 rows were affected, roll back.
>
> The shape is the same as spending. Only the direction changed: you count up towards a ceiling instead of down towards zero.
>
> **Different orders:** the first gets 1 row. The second waits, tests again after the first commits and gets 0 rows. That customer has **already paid**, so "declined" cannot be the end of it. Their payment must still be recorded, and then resolved, for example by a refund recorded as a new event.
>
> **Same webhook twice:** the second insert hits the unique reference. If the first delivery is still in progress, the second waits for it first. Once the first has committed, the second reports "already processed" and you answer the provider with success. The counter rises only once.
>
> The guard protects the **limit**. The unique reference protects against **repetition**. You need both.

---

### Retention Anchors

**Decision triggers**

- You see `SELECT` a balance, then `if`, then `UPDATE`: fold the check into the `WHERE` clause.
- You see `SET column = <number calculated in code>` on a contested value: change it to a relative expression.
- The rule cannot be tested on the one row you are updating: stop, because this technique does not cover it.

**Invariants**

- The guard and the arithmetic live in the same statement.
- Exactly 1 affected row permits the postings. Anything else means no spend.
- The balance change and its postings commit together or not at all.
- The cached balance equals what the postings say.

**Error traps**

| Tempting belief | Correction |
| --- | --- |
| "It's an `UPDATE`, so it's safe" | Writing a previously calculated value can still lose a spend |
| "READ COMMITTED cannot stop double-spends" | A guarded `UPDATE` is re-tested after the competing commit |
| "The `CHECK` constraint is enough" | It cannot detect a lost update that leaves a positive number |
| "0 rows is nothing to worry about" | It raises no error, so your code must test the count |
| "The guard stops duplicates" | Only a unique business reference identifies a repeat |

**One sentence to keep:** let the statement that spends be the statement that checks, and believe its row count.
