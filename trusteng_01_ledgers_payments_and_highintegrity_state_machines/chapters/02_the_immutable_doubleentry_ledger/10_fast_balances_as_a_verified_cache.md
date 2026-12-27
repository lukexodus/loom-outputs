## Fast Balances as a Verified Cache

### Advance Organizer

**Where you are.** Your ledger now keeps an append-only journal, and the database refuses unbalanced or edited history. An account's balance is *derived*: you add up its posting lines.

**What you already use.** From *Turn Each Crime into an Executable Invariant Check*: a rule about money should be a query that returns the rows breaking it. From *Make the Database Refuse Bad History*: constraints, a commit-time balance check and append-only privileges protect the journal.

**The problem.** A platform's fee account may hold two million posting lines. `SUM` must read all of them every time someone asks for the balance, and the work keeps growing.

**The fix.** Keep a **cache**, which is a stored copy of something you could compute again. The danger is that a copy can disagree with its source. This unit gives you three tools:

| Term | Plain meaning |
| --- | --- |
| **Materialized balance** | The running total, saved as a row |
| **Same-transaction maintenance** | The total changes in the same commit as the posting lines |
| **Trial balance and recomputation check** | Queries that catch a total that has **drifted** (no longer matches the journal) |

> [!question] Entry Prediction  
> A purchase's three posting lines are saved correctly, but the stored balances are never updated for any of them. You then add up **all** stored balances in PHP. A correct ledger totals zero. Will this total reveal the problem? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** The skipped changes are `+10000`, `-9000` and `-1000`, which total zero. Leaving out a whole balanced entry leaves the grand total at zero, although three individual balances are now wrong. Only an account-by-account comparison with the journal finds it.

### Concrete-to-Abstract Model

#### The grounded case

Ana has a ₱500.00 wallet. Her money is something the platform **owes** her, so her wallet is a liability. With *debit positive, credit negative*, it is stored as `-50000` centavos.

This unit assumes these names: `entries(entry_id, reference UNIQUE)` and `postings(entry_id, account_id, currency, amount_minor)`. The new table is:

```sql
CREATE TABLE account_balances (
  account_id    bigint NOT NULL REFERENCES accounts(account_id),
  currency      text   NOT NULL,
  balance_minor bigint NOT NULL,      -- exact integer, never floating point
  PRIMARY KEY (account_id, currency)  -- one total per account per currency
);
```

This is a **materialized balance**. It is an ordinary table that your code maintains. (PostgreSQL's `MATERIALIZED VIEW` is a different feature, which changes only when you refresh it.)

#### The structure

```mermaid
flowchart TD
    E["Business event"] --> F["Single posting function"]
    subgraph T["ONE database transaction"]
        J[("Journal: entries and postings<br/>append-only source of truth")]
        C[("account_balances<br/>stored copy for speed")]
    end
    F -->|"1. append lines"| J
    F -->|"2. add their amounts"| C
    J --> K{"Recomputation check"}
    C --> K
    K -->|"equal"| OK["No violation"]
    K -->|"different"| R["Report, find the cause,<br/>rebuild the copy from the journal"]
```

#### The invariant

For each account $a$ and currency $c$, in **every committed state** of the database:

$$
\text{cached}_{a,c} = \sum \text{amount of all postings for } (a, c)
$$

**Same-transaction maintenance** is what makes "every committed state" true. Commit saves the lines and the new totals together. Rollback or a crash before commit saves neither.

#### Why the journal wins any disagreement

|  | Journal | Cached balance |
| --- | --- | --- |
| Says why the value changed | Yes, entry and reference | No, only a number |
| Protected from edits | Yes, append-only | No, it must be updated |
| Can be rebuilt from the other | No | **Yes** |

So when they differ, you repair the cache. You never add or alter journal lines just to make them agree with it.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: post a sale and maintain the totals

Ana pays Ben ₱100.00. The platform keeps a ₱10.00 fee.

```sql
BEGIN;  -- READ COMMITTED, the PostgreSQL default

-- Step 1: record the event once
INSERT INTO entries (entry_id, reference) VALUES (901, 'order-7781:purchase');

-- Step 2: append balanced lines
INSERT INTO postings (entry_id, account_id, currency, amount_minor) VALUES
  (901, 11, 'PHP', 10000),   -- Ana's wallet (debit)
  (901, 22, 'PHP', -9000),   -- Ben's seller payable (credit)
  (901, 30, 'PHP', -1000);   -- platform fee revenue (credit)

-- Step 3: apply exactly these lines to the totals
INSERT INTO account_balances (account_id, currency, balance_minor)
SELECT account_id, currency, SUM(amount_minor)
FROM postings
WHERE entry_id = 901
GROUP BY account_id, currency
ORDER BY account_id, currency   -- same order every time; Chapter 3 explains why
ON CONFLICT (account_id, currency)
DO UPDATE SET balance_minor =
  account_balances.balance_minor + EXCLUDED.balance_minor;

COMMIT;
```

`ON CONFLICT ... DO UPDATE` is called an **upsert**: insert the row, or update it if that key already exists. `EXCLUDED` names the row you tried to insert, which here carries the change.

| Choice | Causal reason |
| --- | --- |
| `WHERE entry_id = 901` | Applies only the new lines, without rereading history |
| `GROUP BY` | One entry may hit an account twice, and one upsert cannot update the same row twice |
| `balance + change` | The database calculates from the row's current value. A second writer waits for the first to finish, then adds to its result |
| Never "read, calculate in code, write" | Two sessions can read the same old total, causing a lost update |

| Account | Before | Change | After |
| --- | --- | --- | --- |
| Ana's wallet (11) | -50000 | +10000 | -40000 |
| Ben's payable (22) | -20000 | -9000 | -29000 |
| Fee revenue (30) | -3000 | -1000 | -4000 |
| Provider receivable (40) | 73000 | 0 | 73000 |
| **Total** | **0** | **0** | **0** |

To show Ana her balance, flip the sign: `-(-40000)` is 40000 centavos, or ₱400.00.

**Duplicate delivery.** If the same purchase arrives again, Step 1 violates the unique `reference`. The transaction fails and rolls back, so neither the journal nor the totals change. This relies on every delivery of one event producing the same reference.

#### Faded step 1: the refund

> [!question] Complete the refund  
> The sale is fully refunded as a new, reversing entry `902`. (a) Write the three posting amounts for accounts 11, 22 and 30. (b) Fill in the blank: `DO UPDATE SET balance_minor = ________`. (c) Give the three new totals.

> [!check]- Answer & Why  
> (a) `-10000`, `+9000`, `+1000`.
>
> (b) `account_balances.balance_minor + EXCLUDED.balance_minor`
>
> (c) `-50000`, `-20000`, `-3000`.
>
> The statement still **adds**, even for a refund, because the sign is already in each posting. Writing only `EXCLUDED.balance_minor` would replace the whole total with the latest change. The sale stays in the journal, and the refund explains why the totals returned.

#### Worked example 2: verify the copy

A **trial balance** lists account balances and checks that debits equal credits. With signed amounts, each currency must total zero. `HAVING` works like `WHERE`, but filters groups.

```sql
-- Trial balance on the cache: returns only broken currencies
SELECT currency, SUM(balance_minor) AS difference
FROM account_balances
GROUP BY currency
HAVING SUM(balance_minor) <> 0;
```

The **recomputation check** compares each account. `UNION ALL` stacks two result sets, keeping every row.

```sql
SELECT account_id, currency,
       SUM(cached) AS cached, SUM(recomputed) AS recomputed
FROM (
  SELECT account_id, currency, balance_minor AS cached, 0 AS recomputed
  FROM account_balances
  UNION ALL
  SELECT account_id, currency, 0, amount_minor
  FROM postings
) AS both_sides
GROUP BY account_id, currency
HAVING SUM(cached) <> SUM(recomputed);
```

Stacking also catches an account that has postings but no cached row.

| Fault, starting from the state after the sale | Trial balance | Recomputation |
| --- | --- | --- |
| Someone manually subtracts 5000 from Ana's cached row | Finds a difference of -5000 | Finds account 11 |
| A script inserts a balanced entry but skips the totals | **Passes** | Finds every affected account whose net change is not zero |

Run the recomputation as **one statement**. At READ COMMITTED, that one statement sees one snapshot, so both sides describe the same committed state.

#### Faded step 2: repair

> [!question] Finish the rebuild  
> The check found drift. Complete the missing query. Why must balance writers wait while it runs?
>
> 
>
```sql
BEGIN;
LOCK TABLE account_balances IN EXCLUSIVE MODE;  -- readers continue, writers wait
DELETE FROM account_balances;
INSERT INTO account_balances (account_id, currency, balance_minor)
________________________________________;
COMMIT;
```

> [!check]- Answer & Why
>
> 
>
```sql
SELECT account_id, currency, SUM(amount_minor)
FROM postings
GROUP BY account_id, currency
```
>
> Without the pause, a sale could commit while you are rebuilding, and your older sum could overwrite or miss its change. The lock makes the rebuild wait for unfinished balance writes, and holds new ones until it commits.
>
> Save the drift report **before** rebuilding and find the faulty writer. A rebuild repairs the number, not the bug. The same query can also fill the cache for the first time.

#### Misconception repair 1

> ❌ "We have a ledger, so any stored balance is forbidden."

A stored balance is allowed when it is **derived, maintained with the postings and verified**. What is unsafe is a mutable `balance` column treated as the only truth: once it is wrong, it cannot say what happened.

#### Misconception repair 2

> ❌ "A background job can update the balance later without risk."

Suppose a job remembers the last `posting_id` it processed. IDs are assigned at insert time, **not** at commit time.

| Time | Event |
| --- | --- |
| 1 | Session A inserts posting 100 but has not committed |
| 2 | Session B inserts posting 101 and commits |
| 3 | The job applies 101 and saves "processed through 101" |
| 4 | Session A commits posting 100 |
| 5 | The job looks only above 101, so **100 is skipped permanently** |

The job has other hazards. If it saves the new total and its bookmark in separate commits, a crash between them can apply a change twice. Even a correct delayed job leaves the balance **stale** (behind the journal) for a while, so spending decisions can use an old number.

A delayed total can serve a report clearly labelled "as of" a time. It does not satisfy this unit's invariant.

#### Boundary: what a passing check does not prove

- It proves the cache matches the journal at that snapshot. It cannot tell whether the journal has the wrong amount, a missing sale or one sale recorded under two references.
- It cannot confirm that the payment provider holds the real money. That needs reconciliation with outside records.
- A correct cache does **not** make "read the balance, then spend" safe. The check-then-act gap remains, and Chapter 3 addresses it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the false alarm  
> A programmer's checker first queries all cached balances, then runs a second query to sum postings. It sometimes reports drift that disappears on the next run. No code changes the cache incorrectly. Explain why.

> [!check]- Answer & Why  
> At READ COMMITTED, each statement can see a newer snapshot. A posting transaction may commit between the two queries. The first result then has the old total, while the second includes the new lines. Same-transaction writes keep each snapshot consistent, but the checker compared **two different snapshots**. Use the single-statement check.

> [!question] 2. Transfer: gym class credits  
> A gym records class credits in your ledger, using `CLASS` as the unit. Booking entry `77` moves one credit from member account 501 to redeemed account 900. A developer proposes: "Commit the entry, publish a message, and let a consumer update the balances."
>
> Without looking above:
>
> 1. Name two ways this design can fail.
> 2. Write the posting lines and replacement transaction. The booking reference is `booking-42`.
> 3. A later check shows account 501 with cached `-7` and recomputed `-5`. What should the member have, and what do you do?

> [!check]- Answer & Why  
> **1.** This is a dual write: the process can crash after commit and before publishing, losing the update. A message can also be delivered twice, applying it twice. The balance is stale even while delivery is working.
>
> **2.**
>
> 
>
```sql
BEGIN;
INSERT INTO entries (entry_id, reference) VALUES (77, 'booking-42');
INSERT INTO postings (entry_id, account_id, currency, amount_minor) VALUES
  (77, 501, 'CLASS',  1),
  (77, 900, 'CLASS', -1);
INSERT INTO account_balances (account_id, currency, balance_minor)
SELECT account_id, currency, SUM(amount_minor)
FROM postings
WHERE entry_id = 77
GROUP BY account_id, currency
ORDER BY account_id, currency
ON CONFLICT (account_id, currency)
DO UPDATE SET balance_minor =
  account_balances.balance_minor + EXCLUDED.balance_minor;
COMMIT;
```
>
> The member's account is a liability, so using a credit is a debit (`+1`). One commit removes the gap, and the unique reference stops a repeated booking from changing anything.
>
> **3.** The member has **5** credits, because the signed journal total is `-5`. Save the violation report, find the writer that bypassed or misused the posting function, and rebuild the cache with balance writes paused. Do not invent a journal entry to justify 7.

### Retention Anchors

**Core primitives**

- Journal: the source of truth, holding what happened and why.
- Materialized balance: a disposable stored total per account and currency.
- Same-transaction maintenance: lines and totals commit or roll back together.
- Trial balance: each currency nets to zero.
- Recomputation check: each cached total equals its posting sum.

**Causal edges**

- Separate commits → a gap → stale, lost or repeated updates.
- One commit → no visible state with lines but without their totals.
- Unique reference in that commit → a repeated event changes neither.
- Balanced omission → the trial balance can pass while accounts are wrong.
- Disagreement → journal wins → report, fix the cause, rebuild the cache.

**Boundary conditions**

- Atomic maintenance holds only for writers that follow the posting function, so keep running the check.
- Cache equals journal does not mean journal equals real money.
- An accurate balance does not yet prevent a double-spend.
