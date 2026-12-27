## Queue at the Account: Row Locks and Lock Order

### Advance Organizer

**Goal.** By the end, you can predict who waits, predict what each database session sees, and remove a deadlock from a two-account transfer.

**Prerequisite refresher.** In *One Statement That Checks and Spends*, you put the funds check inside the `UPDATE` itself and used the rows-affected count as the decision.

**When this procedure applies.** Use it when your program must **read values, decide in code, then write**, and those values must not change in between. A transfer is an example: check that both accounts exist, that their currencies match and that the sender has enough, then write a journal entry, postings and balances.

**Words used here.**

- A **session** is one connection to the database, such as one terminal window.
- A **lock** is a claim the database records, which makes certain other requests wait.
- To **abort** a transaction is to cancel it, so that it is rolled back.

**Fixed assumptions.** The database is PostgreSQL at READ COMMITTED. Code is Python with the `psycopg` 3 library. Money is whole US cents, never floating point. The caller is already logged in and allowed to move this money.

**Lab setup.** Use a scratch database. `balance_minor` is the materialized balance, written as a positive number on the account's normal side. Postings keep the signed convention: debit positive, credit negative.

```sql
CREATE TABLE accounts (
  id            bigint PRIMARY KEY,
  owner         text    NOT NULL,
  currency      char(3) NOT NULL,
  balance_minor bigint  NOT NULL CHECK (balance_minor >= 0)
);
CREATE TABLE journal_entries (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  reference text NOT NULL UNIQUE
);
CREATE TABLE postings (
  entry_id     bigint NOT NULL REFERENCES journal_entries(id),
  account_id   bigint NOT NULL REFERENCES accounts(id),
  amount_minor bigint NOT NULL CHECK (amount_minor <> 0)
);

INSERT INTO accounts VALUES
  (1, 'Ana wallet',           'USD', 50000),
  (2, 'Ben wallet',           'USD', 20000),
  (3, 'Platform fee revenue', 'USD', 0),
  (7, 'Seller payable',       'USD', 0),
  (9, 'Provider receivable',  'USD', 70000);

INSERT INTO journal_entries (reference) VALUES ('opening-deposits');
INSERT INTO postings
SELECT e.id, v.account_id, v.amount
FROM journal_entries e,
     (VALUES (9, 70000), (1, -50000), (2, -20000)) AS v(account_id, amount)
WHERE e.reference = 'opening-deposits';
```

The commit-time balance check and append-only privileges are left out to keep the lab short. A real ledger keeps both.

---

> [!question] Entry Prediction  
> Ana has $500.00. Two requests to send Ben $400.00 arrive together, with **different** references. Each request runs this in its own transaction:
>
> 1. `SELECT balance_minor` for Ana.
> 2. If it is at least 40000, insert a journal entry with two postings that sum to zero.
> 3. Set Ana's balance to `value_read - 40000`, a number computed in Python.
> 4. Add 40000 to Ben's balance.
>
> Both run step 1 before either commits. What are the final balances? Does the zero-sum rule catch the problem?

> [!check]- Answer & Why  
> Both requests read 50000, so both pass the check.
>
> - Ana's balance ends at **$100.00**. The second request waits briefly to update her row, then writes its stale result, 10000, over the first one. This is a lost update.
> - Ben's balance ends at **$1,000.00**, because each request added $400.00 to whatever was there.
> - The zero-sum rule **does not catch it**. Each entry balances on its own.
>
> The journal says Ana sent $800.00 out of $500.00, so her balance derived from postings is **minus $300.00**, while the column says $100.00. A recomputation check would detect this afterwards. We want to prevent it.
>
> The non-negative constraint did not help either, because the value written (10000) was not negative.

A balanced journal proves that each entry's two sides match. It does not prove that the sender was allowed to spend. A balance column that is read, then overwritten from code, is not safe for money.

---

### Conceptual Why + Worked Example

#### Part 1: The row lock

The gap is between reading and writing. Close it by claiming the row **at the moment you read it**:

```sql
SELECT balance_minor FROM accounts WHERE id = 1 FOR UPDATE;
```

This is a **row lock**. It belongs to your transaction and lasts until `COMMIT` or `ROLLBACK`, not just until the `SELECT` finishes.

| Another session does this to the locked row | Does it wait? | What happens |
| --- | --- | --- |
| Plain `SELECT` | **No** | Returns the last committed value at once |
| `SELECT ... FOR UPDATE` | **Yes** | After release, returns the latest committed value |
| `UPDATE` or `DELETE` | **Yes** | After release, acts on the latest committed row |

Requests for *other* rows are not held up by this lock.

```mermaid
sequenceDiagram
    participant A as Session A
    participant DB as Ana's row
    participant B as Session B
    participant R as Plain reader
    A->>DB: SELECT FOR UPDATE
    DB-->>A: 500.00 and lock granted
    B->>DB: SELECT FOR UPDATE
    Note over DB,B: B waits
    A->>DB: UPDATE balance to 100.00
    R->>DB: SELECT
    DB-->>R: 500.00 immediately
    A->>DB: COMMIT
    DB-->>B: 100.00 and lock granted
    Note over B: 100.00 is too little, so refuse
```

**A row lock does not block ordinary reads.** The reader above gets $500.00 even after A has changed the row, because A has not committed. READ COMMITTED shows only committed data.

Picture a service window. One person at a time may handle an account's folder, others who want to change it line up, and anyone may read the last posted figure on a board nearby.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![One person holds an account folder at a window while two others wait in line. A separate reader looks at a board showing the last committed value without waiting.](Attachments/ch03_it02_v1.jpg)
*Writers line up for the folder; readers check the last posted figure.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

The **lock holder** is a transaction, the folder is the **locked row**, and the line is the **waiting writers**. The analogy breaks in two places. Nobody maintains a separate board, since the database itself keeps the earlier committed version readable. Also, do not rely on waiters being served in strict arrival order.

#### Part 2: A safe transfer

This transfer is between two wallets. Both are platform liabilities, so the sender gets a debit (positive) and the receiver a credit (negative). Assume `conn` was opened with `autocommit=True`, so the `with` block is the whole transaction. In a real system, this body is your single posting function.

```python
def transfer(conn, reference, from_id, to_id, amount_minor):
    if from_id == to_id or amount_minor <= 0:
        raise ValueError("invalid transfer")

    with conn.transaction():          # locks last until this block ends
        cur = conn.cursor()
        rows = {}
        # Lowest ID first, whichever way the money goes (Part 4 explains).
        for account_id in sorted((from_id, to_id)):
            cur.execute(
                "SELECT currency, balance_minor FROM accounts "
                "WHERE id = %s FOR UPDATE",       # wait here if taken
                (account_id,))
            row = cur.fetchone()
            if row is None:                       # nothing was locked
                raise LookupError("no such account")
            rows[account_id] = row

        # Decide only on values that are now locked.
        currency, balance = rows[from_id]
        if rows[to_id][0] != currency:
            raise ValueError("currency mismatch")
        if balance < amount_minor:
            raise ValueError("insufficient funds")

        # Record the event: one entry, two postings, sum zero.
        cur.execute(
            "INSERT INTO journal_entries (reference) VALUES (%s) RETURNING id",
            (reference,))
        entry_id = cur.fetchone()[0]
        cur.executemany(
            "INSERT INTO postings (entry_id, account_id, amount_minor) "
            "VALUES (%s, %s, %s)",
            [(entry_id, from_id, amount_minor),
             (entry_id, to_id, -amount_minor)])

        # Maintain balances in the same transaction.
        cur.execute(
            "UPDATE accounts SET balance_minor = balance_minor - %s "
            "WHERE id = %s", (amount_minor, from_id))
        cur.execute(
            "UPDATE accounts SET balance_minor = balance_minor + %s "
            "WHERE id = %s", (amount_minor, to_id))
```

**Replay the two $400.00 requests.** The first locks rows 1 and 2. The second asks for row 1 and waits. The first commits. The second now receives **10000**, not the old 50000, and refuses. One entry is written, and the column agrees with the journal.

#### Part 3: Deadlock

Now Ana sends Ben $100.00 while Ben sends Ana $50.00. An `UPDATE` also locks the row it changes until the transaction ends. Reload the lab data, open two terminals and type in this order. These steps skip postings to isolate the locking, so reload again afterwards.

| Step | Terminal A | Terminal B |
| --- | --- | --- |
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `UPDATE accounts SET balance_minor = balance_minor - 10000 WHERE id = 1;` |  |
| 3 |  | `UPDATE accounts SET balance_minor = balance_minor - 5000 WHERE id = 2;` |
| 4 | `UPDATE accounts SET balance_minor = balance_minor + 10000 WHERE id = 2;` (waits) |  |
| 5 |  | `UPDATE accounts SET balance_minor = balance_minor + 5000 WHERE id = 1;` |

After step 5, each waits for a row the other holds:

```mermaid
flowchart LR
    A["Transaction A"] -->|waits for| R2[("Row 2")]
    R2 -->|locked by| B["Transaction B"]
    B -->|waits for| R1[("Row 1")]
    R1 -->|locked by| A
```

This circle of waiting is a **deadlock**. Neither can move on its own. PostgreSQL detects it, by default after about a second of waiting, and aborts one transaction with `ERROR: deadlock detected`. Do not count on which one.

**A deadlock does not leave data half-written.** Suppose B is aborted:

- B's subtraction from Ben in step 3 is rolled back with the rest of B.
- B's locks are released, so A's step 4 completes.
- After A commits, Ana has $400.00 and Ben has $300.00. Only A's transfer happened.
- If B types `COMMIT`, PostgreSQL answers `ROLLBACK`.

The damage is that B's request **did not happen**. Your program must report a failure, never success.

#### Part 4: Consistent lock ordering

**Consistent lock ordering** means every transaction claims rows in the same agreed order. Here: ascending account ID.

| Step | Ana to Ben (needs 1 and 2) | Ben to Ana (needs 2 and 1) |
| --- | --- | --- |
| 1 | Locks row 1 |  |
| 2 |  | Asks for row 1 and waits, holding neither row |
| 3 | Locks row 2, writes, commits |  |
| 4 |  | Locks row 1, then row 2, and proceeds |

**Why this works.** If everyone locks in ascending order, a waiting transaction holds only IDs *lower* than the one it wants. Follow the chain from one waiter to the transaction it waits for: the wanted ID gets higher at each link. The chain can never loop back to a lower one, so no circle can form.

The order governs **locking** only. Money still moves from `from_id` to `to_id`.

---

### Faded Example

A buyer pays $129.99. The platform keeps a 10% fee, rounded down, and the seller gets the remainder. Buyer is account 1, fee revenue is 3, seller payable is 7. Fill blanks ① to ⑤.

```python
buyer_id, fee_id, seller_id = 1, 3, 7
price = 12999
fee = price * 10 // 100        # declared rounding: down
seller_net = price - fee       # remainder, so nothing is lost

with conn.transaction():
    cur = conn.cursor()
    balances = {}
    for account_id in ____:                                # ①
        cur.execute(
            "SELECT balance_minor FROM accounts "
            "WHERE id = %s ____", (account_id,))           # ②
        balances[account_id] = cur.fetchone()[0]

    if ____:                                               # ③
        raise ValueError("insufficient funds")

    cur.execute(
        "INSERT INTO journal_entries (reference) VALUES (%s) RETURNING id",
        ("order-1001-payment",))
    entry_id = cur.fetchone()[0]
    cur.executemany(
        "INSERT INTO postings (entry_id, account_id, amount_minor) "
        "VALUES (%s, %s, %s)",
        [(entry_id, buyer_id,  price),
         (entry_id, fee_id,    ____),                      # ④
         (entry_id, seller_id, ____)])                     # ⑤

    for account_id, change in ((buyer_id, -price),
                               (fee_id, fee),
                               (seller_id, seller_net)):
        cur.execute(
            "UPDATE accounts SET balance_minor = balance_minor + %s "
            "WHERE id = %s", (change, account_id))
```

> [!question] Fill the five blanks  
> Then state the order in which the three rows are locked.

> [!check]- Answer & Why
>
> 1. `sorted((buyer_id, fee_id, seller_id))` locks **1, then 3, then 7**. Sorting keeps the order correct even if the IDs passed in change.
> 2. `FOR UPDATE` makes competing writers wait until this payment ends.
> 3. `balances[buyer_id] < price` decides on the locked value.
> 4. `-fee` is a credit, which increases revenue.
> 5. `-seller_net` is a credit, which increases what the platform owes the seller.
>
> The postings are 12999, −1299 and −11700, which sum to zero.
>
> The signs in the last loop differ from the posting signs because the column stores each balance as positive on its normal side.

---

### Boundary Conditions & Failure Modes

**Every deciding path must lock.** A path that uses a plain `SELECT` walks straight past your lock and can decide on an old value.

**Order covers every path.** Payments, refunds, reversing entries and batch jobs must all use the same order. One path that locks "sender first" can bring deadlocks back.

**Order the whole set.** If one transaction does several transfers, collect all the account IDs, sort them, and lock them all before the first write. Sorting each pair separately is not enough.

**Lock before inserting postings.** In PostgreSQL, inserting a posting places a lighter lock on the account row it references, to protect that reference. It conflicts with `FOR UPDATE`. Two transactions that insert first and lock second can deadlock on a single account.

**A long wait is not a deadlock.** If someone leaves a transaction open in a terminal, others can wait indefinitely because there is no circle to detect. A setting such as `SET lock_timeout = '5s';` ends the wait with an error.

**Do not call a payment provider while holding the lock.** Every other writer of that account would wait as long as the network call takes. A row lock also protects nothing inside the provider's system.

**A condition is re-tested after waiting.** If a locking query says `WHERE ... AND balance_minor >= 40000` and the balance dropped while it waited, it returns no row.

**Do not carry these predictions elsewhere unchecked.** Other isolation levels and other databases can behave differently.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Who waits, and what do they see?  
> Account 6 holds $900.00. Session A runs `BEGIN`, locks row 6 with `FOR UPDATE`, and updates its balance to $200.00 without committing. Then:
>
> - Session B runs a plain `SELECT` on row 6.
> - Session C runs `SELECT ... FOR UPDATE` on row 6.
> - Session D runs `SELECT ... FOR UPDATE` on row 4, which nobody else holds.
>
> For B, C and D, say whether each waits and what it sees. How does your answer change if A rolls back instead of committing?

> [!check]- Answer & Why
>
| Session | Waits? | If A commits | If A rolls back |
| --- | --- | --- | --- |
| B | No | Already got $900.00 | Already got $900.00 |
| C | Yes | $200.00 | $900.00 |
| D | No | Row 4's committed value | Same |
>
> B reads the last committed version. C must wait for A to end, then gets whatever is committed at that point. D wants a different row. If B ran its `SELECT` again *after* A committed, it would see $200.00.

> [!question] Problem 2: Meal credits (new setting)  
> A school system moves meal credits between student accounts.
>
> - A **gift** moves credits from one student to another and locks the two accounts in ascending ID order.
> - A **nightly job** runs two moves in one transaction: account 9 to 12, then account 2 to 5. It sorts the IDs within each move.
>
> A gift from account 9 to account 2 runs at the same time. Can they deadlock? Show the interleaving and give the fix.

> [!check]- Answer & Why  
> **Yes.**
>
> 1. The job locks 9 and 12 for its first move.
> 2. The gift locks 2, the lower of its two IDs.
> 3. The gift asks for 9 and waits for the job.
> 4. The job asks for 2 for its second move and waits for the gift.
>
> Each move was sorted, but the transaction as a whole locked 9 **before** 2.
>
> **Fix:** before any write, the job locks all its accounts in one ascending pass: 2, 5, 9, 12. It then checks and writes both moves. In the same interleaving, whichever transaction gets row 2 first makes the other wait there, before it holds row 9.
>
> Meal credits are not cash, but they are still value that can be spent twice, so the same rules apply.

---

### Retention Anchors

**Decision triggers**

- "I read it, decide in code, then write" means lock with `FOR UPDATE` while reading.
- "This transaction touches two or more accounts" means sort all IDs, then lock.

**Invariants**

- A row lock lasts until commit or rollback.
- Every writer's decision uses a value read under the lock.
- Every path locks accounts in the same order.
- Postings sum to zero **and** the balance column matches the journal.

**Common error traps**

| Trap | Truth |
| --- | --- |
| "A locked row cannot be read" | Plain reads return the last committed value |
| "A deadlock half-writes data" | The aborted transaction is rolled back in full |
| "Balanced entries prevent overspending" | A double-spend can consist of two balanced entries |
| "Each pair is sorted, so we are safe" | The whole transaction's lock order matters |
