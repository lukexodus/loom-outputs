## Balance Holds: Reserve, Capture, Release

### Advance Organizer

**Where you are:** Chapter 3 is about race-free spending. You can already stop two requests from spending the same money *right now*. This unit covers money that is promised now but paid later, such as an order waiting for a seller, courier or payment provider to confirm.

**What you build on:**

- **Correct by Adding, Never by Editing:** posted money history is never changed, and mistakes are fixed with new entries.
- **Write Skew in Money:** two transactions can each insert a different row and together break a limit that each one checked.

**The problem:** you cannot pay the seller yet, but you must stop the buyer from spending that money elsewhere. Keeping a database transaction open for minutes or days is not a workable answer. Neither is **two-phase commit** (every system votes "ready" before any of them commits), because payment providers' web APIs generally don't let you enroll them in your database transaction.

> [!question] Entry Prediction  
> Ana's wallet has $50.00. She starts a $40.00 order that is not yet confirmed.
>
> 1. Should the ledger now say Ana has $50.00 or $10.00?
> 2. Under READ COMMITTED, two tabs each add up her active reservations, see enough money, and insert a new $40.00 reservation. How many succeed?

> [!check]- Answer & Why
>
> 1. **$50.00.** Nobody has been paid, so no value has moved. She can only *spend* $10.00, so you need a second number.
> 2. **Both.** Each reads before the other's new row is committed. Inserting different rows causes no conflict, so $80.00 gets reserved against $50.00.

### Concrete-to-Abstract Model

#### The failure: two checkouts, one balance

All amounts from here on are in **cents**, stored as integers (never floating-point). Ana has 5000.

| Step | Tab 1 | Tab 2 |
| --- | --- | --- |
| 1 | reads spendable: 5000 |  |
| 2 |  | reads spendable: 5000 |
| 3 | inserts reservation 4000, commits |  |
| 4 |  | inserts reservation 4000, commits |

Ana has now promised 8000 out of 5000. Locking the existing reservation rows would not help, because the competing row does not exist yet. Both tabs must be forced through **one shared row**: the wallet.

#### Two numbers, one wallet

Picture a wallet with one pocket clipped shut and tagged for an order. The notes are still inside, but you cannot spend them.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![An open wallet with all its banknotes inside. One pocket is clipped shut and tagged for an order, while the other pocket is open. The whole wallet is labeled posted, the open pocket available, and the clipped pocket held.](Attachments/ch03_it06_v1.jpg)
*A hold restricts spending without taking the money out of the wallet.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

- **Posted balance:** what the journal says, meaning the whole wallet.
- **Held:** the total of reservations still in force, meaning the clipped pocket.
- **Available balance:** what can be spent now, meaning the open pocket.

$$
\text{available} = \text{posted} - \sum \text{active hold amounts}
$$

The picture has one limit: a real hold does not pick out particular notes. It is only an amount to subtract.

#### The hold record and its life

A **hold record** is a row saying "this much of this wallet is reserved for this purpose." It can end in two ways:

- **Capture:** turn some or all of the reservation into a real payment, recorded as a journal entry.
- **Release:** cancel the reservation without paying anyone.

The arrows below show the **record's status**, not money traveling.

```mermaid
stateDiagram-v2
    [*] --> active: place hold, no journal entry
    active --> captured: capture, post the captured amount
    active --> released: release, no journal entry
    captured --> [*]
    released --> [*]
```

This unit assumes that **one capture closes the hold**, even if it takes only part of the amount. Let $h$ be the held amount and $c$ the captured amount, with $0 < c \le h$.

| Event | posted | held | available | Journal entry? |
| --- | --- | --- | --- | --- |
| Place hold | same | $+h$ | $-h$ | No |
| Capture | $-c$ | $-h$ | $+(h-c)$ | Yes, for $c$ |
| Release | same | $-h$ | $+h$ | No |

The capture row follows from the equation:

$$
(\text{posted} - c) - (\text{held} - h) = \text{available} + (h - c)
$$

Since $h - c$ is never negative, **a valid capture never lowers available**. The money was checked when the hold was placed.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Ana buys from Ben

Ana has 10000 posted. She orders a 4000 print from Ben (order A17), and the platform keeps a 10% fee. Ana's wallet and Ben's payable are both platform liabilities. The journal uses debit positive, credit negative.

| Moment | posted | held | available | New journal lines | Hold A17 |
| --- | --- | --- | --- | --- | --- |
| Start | 10000 | 0 | 10000 | none | none |
| Order placed | 10000 | 4000 | 6000 | none | active |
| **Path 1:** Ben confirms, full capture | 6000 | 0 | 6000 | Ana wallet +4000, Ben payable −3600, fee revenue −400 | captured |
| **Path 2:** Ben cancels, release | 10000 | 0 | 10000 | none | released |

Paths 1 and 2 are alternatives that both start from "Order placed."

- **Order placed:** held rises, so a second purchase can use at most 6000.
- **Full capture:** posted and held both fall by 4000, so available stays at 6000. The journal lines sum to zero.
- **Release:** only the restriction goes away, so there is nothing to post or reverse.

#### Schema

```sql
CREATE TABLE wallets (
  wallet_id    text PRIMARY KEY,          -- one user, one currency
  currency     text NOT NULL,
  posted_minor bigint NOT NULL,           -- cache of the journal
  held_minor   bigint NOT NULL DEFAULT 0, -- cache of active holds
  CHECK (held_minor >= 0),
  CHECK (posted_minor - held_minor >= 0)
);

CREATE TABLE holds (
  hold_id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  wallet_id        text   NOT NULL REFERENCES wallets,
  business_ref     text   NOT NULL UNIQUE,
  amount_minor     bigint NOT NULL CHECK (amount_minor > 0),
  status           text   NOT NULL
                   CHECK (status IN ('active','captured','released')),
  captured_minor   bigint
                   CHECK (captured_minor > 0 AND captured_minor <= amount_minor),
  capture_entry_id bigint REFERENCES journal_entries,
  resolved_at      timestamptz,
  CHECK ((status = 'captured') = (captured_minor IS NOT NULL))
);
```

`posted_minor` is shown as a positive amount owed to the user, so it equals **minus** the signed sum of that wallet's posting lines.

#### Placing a hold

```python
def place_hold(db, wallet_id, amount, ref):
    with db.transaction():   # commit on success, roll back on any error
        changed = db.execute(
            "UPDATE wallets SET held_minor = held_minor + %s "
            "WHERE wallet_id = %s AND posted_minor - held_minor >= %s",
            (amount, wallet_id, amount)).rowcount
        if changed != 1:
            raise InsufficientFunds()
        db.execute(
            "INSERT INTO holds (wallet_id, business_ref, amount_minor, status) "
            "VALUES (%s, %s, %s, 'active')",
            (wallet_id, ref, amount))
```

**Why this stops the race:** the second `UPDATE` waits for the first transaction's row lock. In PostgreSQL under READ COMMITTED, it then rechecks the condition against the newly committed row, finds too little available, and changes zero rows. If the insert fails (say, a repeated `business_ref`), the increase to `held_minor` rolls back with it.

#### Capturing and releasing

```python
def lock_and_read(db, wallet_id, hold_id):
    # Every capture and release on this wallet queues here.
    db.execute("SELECT 1 FROM wallets WHERE wallet_id = %s FOR UPDATE",
               (wallet_id,))
    # Read the hold only AFTER the lock, so the status is current.
    return db.execute(
        "SELECT amount_minor, status, business_ref FROM holds "
        "WHERE hold_id = %s AND wallet_id = %s",
        (hold_id, wallet_id)).fetchone()

def unreserve(db, wallet_id, amount):
    db.execute("UPDATE wallets SET held_minor = held_minor - %s "
               "WHERE wallet_id = %s", (amount, wallet_id))

def capture(db, wallet_id, hold_id, seller_account, c):
    with db.transaction():
        h, status, ref = lock_and_read(db, wallet_id, hold_id)
        if status != "active" or not 0 < c <= h:
            raise CaptureRefused()
        unreserve(db, wallet_id, h)        # the WHOLE hold, before posting
        fee = c // 10                      # rounds down; seller gets the rest
        lines = [(wallet_id, c),
                 (seller_account, -(c - fee)),
                 ("platform_fee_revenue", -fee)]
        entry_id = post_entry(db, "capture:" + ref, "USD",
                              [line for line in lines if line[1] != 0])
        db.execute(
            "UPDATE holds SET status = 'captured', captured_minor = %s, "
            "capture_entry_id = %s, resolved_at = now() WHERE hold_id = %s",
            (c, entry_id, hold_id))

def release(db, wallet_id, hold_id):
    with db.transaction():
        h, status, _ = lock_and_read(db, wallet_id, hold_id)
        if status != "active":
            raise ReleaseRefused()
        unreserve(db, wallet_id, h)
        db.execute("UPDATE holds SET status = 'released', resolved_at = now() "
                   "WHERE hold_id = %s", (hold_id,))
```

`post_entry` is your single posting function, which also updates `posted_minor` in the same transaction.

**Why unreserve first?** PostgreSQL tests a `CHECK` constraint immediately, not at commit. If all of Ana's money were held and you reduced `posted_minor` first, `posted - held` would briefly go negative and the capture would fail.

**A repeated confirmation:** if the same webhook arrives twice and calls `capture` again, the second call sees `captured` and posts nothing.

#### Faded practice: partial capture

> [!question] Your turn  
> Ana has posted 10000 and two active holds: B22 for 4000 and C03 for 1000. Ben can ship only part of B22, so you capture 2500 with a 10% fee.
>
> Fill in: available before; then posted, held and available after; the journal lines; and B22's `status`, `amount_minor` and `captured_minor`.

> [!check]- Answer & Why
>
> - **Before:** available = 10000 − 5000 = **5000**.
> - **After:** posted **7500**, held **1000** (only C03), available **6500**.
> - **Lines:** Ana wallet **+2500**, Ben payable **−2250**, fee revenue **−250**. They sum to zero.
> - **B22:** status **captured**, `amount_minor` **4000**, `captured_minor` **2500**.
>
> **Why:** posted falls by what was *paid* (2500), while held falls by the *whole reservation* (4000). The unused 1500 becomes spendable without any posting. `amount_minor` stays unchanged because it records what was originally reserved.

#### Misconception repair

**"Placing a hold moves the money."** It does not in this design. After holding A17, the journal has no new line, Ben is owed nothing more, and the trial balance is unchanged. Only Ana's *permission to spend* has narrowed. (Another valid design posts to a separate "Ana, held" account. That money is still owed to Ana, not yet paid to Ben.)

**"Releasing a hold means deleting its record."** Release changes the status and keeps the row. Deleting it would cause three problems:

- You could no longer explain why a purchase was declined while the hold was active.
- A late confirmation would find nothing instead of finding `released`.
- The unique `business_ref` would be free again, so the same order could be reserved a second time.

Updating a hold's status does not break *Correct by Adding*. The status is workflow state, while the money history stays in the append-only journal. A wrong capture is corrected with a reversing entry, never by setting the hold back to `active`.

**"The `balance` column is the truth."** `posted_minor` and `held_minor` are fast caches. Money records are only trustworthy if you can recompute both and get the same answer:

```sql
-- Any row returned is a violation to investigate.
SELECT w.wallet_id
FROM wallets w
WHERE w.held_minor <> COALESCE((
        SELECT SUM(h.amount_minor) FROM holds h
        WHERE h.wallet_id = w.wallet_id AND h.status = 'active'), 0)
   OR w.posted_minor <> COALESCE((
        SELECT -SUM(p.amount_minor) FROM postings p
        WHERE p.account_id = w.wallet_id), 0);
```

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A developer adds a withdrawal that checks only `posted_minor >= amount`. Ana has posted 5000 with 4000 held, and withdraws 3000. What goes wrong, and what is the correct condition?

> [!check]- Answer & Why  
> The check passes (5000 ≥ 3000), but only 1000 is available. The withdrawal tries to spend 2000 that is already reserved. With the `CHECK` constraint, the database rejects the update and the transaction fails. Without it, posted drops to 2000 while 4000 is still held, so the later capture cannot be covered.
>
> The correct condition, inside the atomic update, is `posted_minor - held_minor >= amount`. **Every** way of spending must respect holds, not only the code that creates them.

> [!question] 2. Transfer: compute credits  
> A team has 500 prepaid credits. Job J1 holds 120 and job J2 holds 200.
>
> 1. J2 finishes, having used 130.
> 2. J1 is then cancelled.
>
> Give posted, held and available after each step, say what gets posted, and say when a new job needing 260 credits could first start.

> [!check]- Answer & Why
>
| Moment | posted | held | available | Posted to journal | Can 260 start? |
| --- | --- | --- | --- | --- | --- |
| Both holds active | 500 | 320 | 180 | none | No |
| J2 captured at 130 | 370 | 120 | 250 | team wallet +130, compute revenue −130 | No |
| J1 released | 370 | 0 | 370 | none | **Yes** |
>
> **Why:** capturing J2 consumes 130 and frees the other 70. Releasing J1 consumes nothing and frees all 120. The structure matches the marketplace case, with credits as the unit and different parties.

### Retention Anchors

**Core primitives**

- **Posted:** what the journal says.
- **Available:** posted minus active holds.
- **Hold record:** a lasting row that reserves an amount for one business purpose.
- **Capture:** pay up to the held amount and close the hold.
- **Release:** close the hold without paying.

**Causal edges**

- Place hold → held rises → available falls. No value moves.
- Capture → posted falls by $c$, held falls by $h$ → available rises by $h - c$.
- Release → held falls by $h$ → available rises by $h$.
- All contenders update or lock the wallet row → they cannot both reserve the same money.

**Boundary conditions**

- A capture larger than the hold is refused.
- Only an `active` hold can be captured or released.
- Every spending path checks *available*, not posted.
- Hold records are never deleted.
- The hold change, cached balances and any journal entry commit together or not at all.
