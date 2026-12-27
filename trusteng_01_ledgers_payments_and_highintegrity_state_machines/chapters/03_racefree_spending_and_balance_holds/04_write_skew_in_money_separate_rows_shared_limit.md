## Write Skew in Money: Separate Rows, Shared Limit

### Advance Organizer

You are in the part of the course about spending money safely while many requests run at once. Two ideas come first:

- **Write skew (ch00.it07):** two transactions read the same facts, write *different* rows, and together break a rule that each one checked correctly.
- **Row lock (ch03.it02):** `SELECT ... FOR UPDATE` makes any other transaction that wants to lock or change *that same row* wait until you commit or roll back.

A row lock easily protects a rule about one row, such as "this balance never goes below zero". This unit handles a rule about **many rows**: "all the money promised out of this wallet must not exceed its balance."

Assumptions used throughout:

- The database is PostgreSQL, at its default `READ COMMITTED` level unless stated otherwise.
- Money is stored as integer minor units (100.00 USD is `10000`). Floating-point numbers only approximate many decimals, so they are never safe for deciding whether an amount fits a limit.
- The caller is already signed in and allowed to use this wallet.

> [!question] Entry Prediction  
> A wallet holds 100.00. A *promise* is a row saying "this much is set aside for a payout that has not happened yet". Each request runs this:
>
> 
>
```text
BEGIN
  total = SUM of this wallet's promises
  if total + amount <= balance:
      INSERT a new promise
COMMIT
```
>
> Two requests for 80.00 each arrive at the same moment. What is the largest total that can end up promised? Would `REPEATABLE READ` change that? Write down your answer before reading on.

> [!check]- Answer & Why  
> **160.00, under both levels.** Each request can compute the total before the other's new row is committed. Both see 0, and both decide that 80.00 fits. They then insert two different rows, so the database finds no row that both tried to change. `REPEATABLE READ` keeps each transaction's view stable, but a stable view that lacks the other promise is still the wrong basis for the decision.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one envelope, two slips

Picture an envelope holding 100.00. Ana and Ben each glance at it and see no promise slips. Each writes a slip for 80.00 on their own pad. Neither edits the other's slip, and neither marks the envelope. Both slips look reasonable alone. Together they promise 160.00 from 100.00.

<!-- tapestry-visual:start id=ch03.it04.v1 -->
![An envelope holding 100.00 sits between two people. Each looks at it and writes a separate slip for 80.00 without touching the envelope or the other slip.](Attachments/ch03_it04_v1.jpg)
*Two separate slips, one shared limit: each writer only looked at the envelope.*
<!-- tapestry-visual:end id=ch03.it04.v1 -->

**How the picture maps:** the envelope is the wallet's balance, each slip is a new row, and a glance is a plain `SELECT`. **Where it breaks:** real people at one table would probably see each other's slips. A transaction cannot see another's uncommitted row. Also, the envelope is real money, while the database holds only records about money.

#### Representational: the same failure as tables and steps

```sql
CREATE TABLE account_balances (
  account_id    bigint NOT NULL,
  currency      text   NOT NULL,
  balance_minor bigint NOT NULL CHECK (balance_minor >= 0),
  PRIMARY KEY (account_id, currency)
);

CREATE TABLE promises (
  promise_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  -- auto-numbered
  account_id   bigint NOT NULL,
  currency     text   NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0),
  FOREIGN KEY (account_id, currency)
    REFERENCES account_balances (account_id, currency)
);

INSERT INTO account_balances VALUES (7, 'USD', 10000);
```

The wallet is a platform liability (money the platform owes the user). `balance_minor` is its materialized balance, shown here as a positive amount owed. A promise moves no money yet, so it writes no journal entry.

Open two terminals running `psql` (PostgreSQL's command-line client) and type these steps in order:

| Step | Session A | Session B |
| --- | --- | --- |
| 1 | `BEGIN;` |  |
| 2 |  | `BEGIN;` |
| 3 | sum promises → **0** |  |
| 4 |  | sum promises → **0** |
| 5 | insert 8000 |  |
| 6 |  | insert 8000 |
| 7 | `COMMIT;` |  |
| 8 |  | `COMMIT;` |

The sum query is:

```sql
SELECT COALESCE(SUM(amount_minor), 0)   -- COALESCE turns "no rows" into 0
FROM promises WHERE account_id = 7 AND currency = 'USD';
```

Afterwards the sum is `16000` against a balance of `10000`. No statement failed.

#### Abstract: name the rule

A **multi-row limit invariant** is a rule saying that a total or count over a *set* of rows must stay within a limit. Here, for account $a$ and currency $c$:

$$
\sum_{p \,\in\, \text{promises}(a,c)} \text{amount}(p) \;\le\; \text{balance}(a,c)
$$

To spot one, ask: **can two writers each pass the check, write different rows, and break the rule together?** If yes, checking more carefully inside each transaction will not help. The writers need a place where they must meet.

---

### First-Principles Mechanism & Misconceptions

#### Why nothing collided

The database makes writers wait when they lock or change the same row. It does not read your `if` statement and learn that two inserts are related.

| Object | What A does | What B does | Collision? |
| --- | --- | --- | --- |
| Balance row | reads | reads | No, plain reads do not block |
| A's promise row | creates | cannot see it yet | No |
| B's promise row | cannot see it yet | creates | No |
| The rule "total ≤ balance" | assumes it holds | assumes it holds | Nothing stores or guards it |

#### Misconception 1: "Lock the existing promise rows, so no new one can be added"

> [!question] Predict  
> One promise of 10.00 already exists. A and B each run `SELECT amount_minor FROM promises WHERE account_id = 7 AND currency = 'USD' FOR UPDATE`, add up the returned rows in code, and insert 80.00 if it fits. What is the final total?

> [!check]- Answer & Why  
> **170.00.**
>
| Step | A | B |
| --- | --- | --- |
| 1 | locks and gets the 10.00 row |  |
| 2 |  | same query, **waits** on that row |
| 3 | 10 + 80 fits, inserts, commits |  |
| 4 |  | wakes and gets **only the 10.00 row** |
| 5 |  | 10 + 80 fits, inserts, commits |
>
> B did wait, but the query it was waiting inside had started before A's new row existed. Waking up does not add that row to its result.

**Refute.** This is the **insert that existing-row locks miss**. `FOR UPDATE` locks rows the query finds. In PostgreSQL it does not lock a row that does not exist yet, so it does not stop an insert. For a wallet's *first* promise the query finds nothing, so there is nothing to lock and nobody waits.

Some other databases behave differently. MySQL's InnoDB engine, for example, can lock gaps between index entries at `REPEATABLE READ` and block some inserts. That depends on the engine, index and isolation level, so do not let a money rule rest on it by accident.

**Repair.** Lock a row that **always exists** and that every competing request must use.

#### Misconception 2: "`REPEATABLE READ` protects a limit computed with `SUM`"

> [!question] Predict  
> Repeat the eight-step run, starting both sessions with `BEGIN ISOLATION LEVEL REPEATABLE READ;`. Which statement fails?

> [!check]- Answer & Why  
> **None fails, and the total is 160.00.** Each transaction reads from its own snapshot (a fixed view of committed data). The two transactions create separate rows and change no common row, so PostgreSQL has no update conflict to report. This is write skew.

**Refute.** A repeatable answer is not necessarily a current one. **Repair:** give the two transactions a common row, and use that row correctly for your isolation level, as shown next.

#### The repair: force contenders through one shared row

A **contender** is any transaction that could affect whether the rule holds. **Forcing contenders through one shared row** means that every one of them must lock or update the same existing row before deciding. The balance row for `(account, currency)` is the natural choice.

**Worked Example: lock, then look**

```python
# conn: a psycopg 3 connection opened with autocommit=True,
# using the default READ COMMITTED level
def promise_payout(conn, account_id, currency, amount_minor):
    key = (account_id, currency)
    with conn.transaction():                       # BEGIN ... COMMIT
        row = conn.execute(                        # step 1
            "SELECT balance_minor FROM account_balances "
            "WHERE account_id = %s AND currency = %s FOR UPDATE",
            key).fetchone()
        if row is None:
            return False                           # no shared row, so refuse

        (promised,) = conn.execute(                # step 2
            "SELECT COALESCE(SUM(amount_minor), 0) FROM promises "
            "WHERE account_id = %s AND currency = %s",
            key).fetchone()

        if promised + amount_minor > row[0]:       # step 3
            return False

        conn.execute(                              # step 4
            "INSERT INTO promises (account_id, currency, amount_minor) "
            "VALUES (%s, %s, %s)",
            (*key, amount_minor))
        return True
```

| Step | What it does | Why it is needed |
| --- | --- | --- |
| 1 | Locks the balance row first | The second request must wait *before* it reads the total |
| 2 | Sums in a **new statement** | Under `READ COMMITTED`, a new statement gets a fresh snapshot, so it sees what the previous lock holder committed |
| 3 | Decides while still locked | Other requests following this protocol cannot add a promise between the check and the insert |
| 4 | Inserts, then commits | Commit publishes the row and frees the lock together |

```mermaid
sequenceDiagram
    participant A as Request A
    participant R as Shared balance row
    participant P as Promise rows
    participant B as Request B
    A->>R: lock with FOR UPDATE
    B->>R: ask for the same lock and wait
    A->>P: read total, which is 0
    A->>P: insert 80
    A->>R: commit and free the lock
    R-->>B: lock granted
    B->>P: new statement reads total, which is 80
    Note over P,B: 80 more would make 160, so refuse
```

Requests for the same wallet now take turns. Requests for different wallets lock different rows and do not wait for each other because of this lock.

#### A second form: update the shared row

You can also keep a running total *on* the shared row and use an atomic conditional update:

```sql
-- One-time setup. If promises already exist, fill promised_minor
-- from their SUM, with writers stopped, before using it.
ALTER TABLE account_balances
  ADD COLUMN promised_minor bigint NOT NULL DEFAULT 0,
  ADD CONSTRAINT promised_within_balance
      CHECK (promised_minor BETWEEN 0 AND balance_minor);

BEGIN;
UPDATE account_balances
   SET promised_minor = promised_minor + 8000
 WHERE account_id = 7 AND currency = 'USD'
   AND balance_minor - promised_minor >= 8000;
-- Application code: if rows affected = 0, ROLLBACK and refuse.
INSERT INTO promises (account_id, currency, amount_minor)
VALUES (7, 'USD', 8000);
COMMIT;
```

Under `READ COMMITTED`, B's `UPDATE` waits for A, then rechecks the `WHERE` condition against the new version of the row. It changes 0 rows. The many-row rule has become a one-row decision.

#### Boundary conditions

**1. The lock-then-sum form depends on `READ COMMITTED`.** At `REPEATABLE READ`, B's snapshot is taken when its first query starts, before B finishes waiting. If A only *locked* the balance row without changing it, B gets the lock without error, sums from the old snapshot and overspends. In the update form, A changes the row, so PostgreSQL stops B with an error and B must roll back.

**2. Every writer must use the shared row.** A fee or withdrawal that lowers the balance is also a contender. It must lock the same row and account for existing promises. One code path that skips the protocol can break the rule.

**3. Some events are facts, not requests.** If a payment provider has already taken money back, you must record it, even if that leaves the wallet over-promised. The `CHECK` above would reject that record. In such a system, limit the constraint to `promised_minor >= 0`, keep the condition in the `UPDATE`, and report the shortfall.

**4. A stored column is not proof.** A freely overwritten balance column is not a safe record of money. The journal remains the record. `balance_minor` and `promised_minor` are cached values that must change in the same transaction as their source rows, including when a promise stops counting. Recompute them regularly. This query reports broken limits:

```sql
SELECT b.account_id, b.currency, b.balance_minor,
       SUM(p.amount_minor) AS total_promised
FROM account_balances b
JOIN promises p USING (account_id, currency)
GROUP BY b.account_id, b.currency, b.balance_minor
HAVING SUM(p.amount_minor) > b.balance_minor;  -- filters the grouped totals
```

It *detects* a violation after the fact. It does not prevent one.

**5. A limit is not duplicate protection.** If one 40.00 request is delivered twice, both copies fit within 100.00. Stopping that needs a rule about identity, such as a unique business reference.

**6. The lock stops at your database.** It cannot lock anything inside a payment provider. External payment APIs generally do not let your database and their systems commit as one joint transaction (often called *two-phase commit*). Do not call the provider while holding the wallet lock, because other requests would wait on the network. Safe outside calls need their own design.

---

### Faded Example: partial refunds

An order was paid 60.00. Several partial refunds are allowed, but their total must not exceed 60.00. The tables are `orders(order_id, paid_minor)` and `refunds(order_id, amount_minor)`.

> [!question] Fill the three blanks (`READ COMMITTED`)
>
> 
>
```text
BEGIN
  paid     = SELECT paid_minor FROM orders WHERE order_id = X  __(1)__
  refunded = __(2)__
  if __(3)__:
      INSERT INTO refunds ...
COMMIT
```

> [!check]- Answer & Why
>
> 1. `FOR UPDATE`. The order row exists before any refund does, so it can be locked even for the first refund.
> 2. A **separate** statement: `SELECT COALESCE(SUM(amount_minor), 0) FROM refunds WHERE order_id = X`. It runs after the lock is granted, so it sees refunds committed by the previous holder.
> 3. `refunded + amount <= paid`. The new amount must be included, and exactly reaching the limit is allowed.
>
> The order row is the shared row. Locking the wallet instead would work only if every refund for this order were certain to lock that same wallet row.

---

### Contrasting Cases

#### Same shape, different business

| Case | Multi-row rule | Shared row |
| --- | --- | --- |
| Wallet payouts | `SUM(promises) ≤ balance` | balance row per account and currency |
| Partial refunds | `SUM(refunds) ≤ amount paid` | order row |
| Team plan with 5 seats | `COUNT(seat rows) ≤ 5` | team row |

The seat case involves no money, but two admins can still each see 4 seats used and each add a fifth person.

#### Non-examples: no extra protocol needed

| Rule | Enough on its own | Why |
| --- | --- | --- |
| One balance never goes below zero | atomic conditional update on that row | Contenders already write the same row |
| Each promise is at most 500.00 | `CHECK` on the row | The rule needs no other row |
| At most one refund per order | uniqueness constraint on `order_id` | The database compares the competing inserts itself |

#### Looks fixed, but is not

```sql
INSERT INTO promises (account_id, currency, amount_minor)
SELECT 7, 'USD', 8000
WHERE 8000 + (SELECT COALESCE(SUM(amount_minor), 0) FROM promises
              WHERE account_id = 7 AND currency = 'USD')
      <= (SELECT balance_minor FROM account_balances
          WHERE account_id = 7 AND currency = 'USD');
```

This is one statement, yet two concurrent copies can both calculate a total of 0 and both insert. All-or-nothing execution does not make contenders take turns. An atomic conditional **update** works because both contenders write the row that holds the condition. This insert writes a new row that the other contender never checks.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why could two correct-looking checks both succeed, and what does the shared row change?

> [!check]- Answer & Why  
> Each check read a total that lacked the other's uncommitted insert, and the inserts created different rows, so nothing made either transaction wait. A shared row gives them a point of collision. The second contender must wait there and then decide using state that includes the first one's result. The timing matters: the lock or update must come before the decision.

> [!question] 2. Discrimination  
> Which of these is a multi-row limit invariant?  
> (a) A gift card's stored balance never goes below zero.  
> (b) The total value of all gift cards issued by one merchant stays within the merchant's cap.  
> (c) Each order reference creates at most one gift card.

> [!check]- Answer & Why  
> **(b).** Two issues can create different card rows and exceed the cap together, so every issue must lock or update one merchant row. (a) concerns one row, which a conditional update protects. (c) spans rows but is an identity rule, not a total or count limit, and a uniqueness constraint enforces it directly.

> [!question] 3. Novel transfer  
> A marketplace runs sponsor-funded voucher campaigns. Redemption requests arrive from buyers and from a partner's webhooks. Each campaign has a budget, and each buyer also has a lifetime redemption cap **across all campaigns**. Design the protection. Does it also handle a webhook delivered twice?

> [!check]- Answer & Why  
> There are two multi-row limits:
>
> - redemptions per campaign ≤ campaign budget
> - redemptions per buyer across campaigns ≤ buyer cap
>
> Use two shared rows that already exist: a buyer-cap row and a campaign row. In one `READ COMMITTED` transaction, lock the **buyer row, then the campaign row**, in that order on every path. Then sum each set of redemptions in new statements, check both limits including the new amount, and insert.
>
> The campaign lock alone misses one buyer redeeming from two campaigns. The buyer lock alone misses two buyers draining one campaign. A consistent order prevents these two locks from forming a deadlock cycle.
>
> It does **not** handle duplicate delivery. Two copies may both fit within both limits. Store the partner's redemption reference under a uniqueness constraint as well.

> [!question] 4. Spiral link: version column  
> A teammate uses `READ COMMITTED` and this order: (1) sum promises, (2) read the balance row's `version`, (3) insert the promise, (4) increment `version` only if it still equals the value read, rolling back otherwise. Is it safe?

> [!check]- Answer & Why  
> **No.** B can sum 0. A then completes and commits, changing the version from 5 to 6. B now reads version 6, inserts, and its compare-and-swap succeeds. B's version is current but its total is stale.
>
> Read the version (and balance) **before** summing. Then any competing commit after that read makes the compare-and-swap fail. After rollback, re-read everything and decide again. Every other writer that affects the limit must also increment the version.

---

### Retention Anchors

**Primitives**

- **Multi-row limit invariant:** a total or count over many rows stays within a limit.
- **Insert that existing-row locks miss:** locking found rows does not, in PostgreSQL, lock out new ones.
- **Shared row:** an existing row that every contender must lock or update before the decision stands.

**Causal edges**

- Separate inserts → no row collision → both decisions can commit.
- Lock shared row → then sum in a new `READ COMMITTED` statement → the decision includes the previous winner.
- Conditional update of a running total → the many-row limit is decided on one row.
- Two shared rows → one fixed lock order.

**Refuted**

- "Locking the existing rows blocks new ones."
- "`REPEATABLE READ` protects a `SUM` limit."
- "A single SQL statement is automatically race-free."
- "A limit check also removes duplicates."
