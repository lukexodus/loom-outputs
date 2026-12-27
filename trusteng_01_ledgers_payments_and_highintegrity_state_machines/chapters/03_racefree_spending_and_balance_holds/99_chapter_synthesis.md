## Chapter 3 Synthesis: Race-Free Spending and Balance Holds

The idea that ties this chapter together is that **a decision about money is only safe if the facts behind it cannot change unnoticed before you commit.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Read a value, decide, then write"] --> B["Another transaction can change the facts in between"]
    B --> C{"What does the rule depend on?"}

    C -->|"Only the row being updated"| D["Guarded UPDATE"]
    C -->|"Code must decide from a contested row"| E["SELECT FOR UPDATE"]
    C -->|"Conflicts are rare, or data crosses requests"| F["Version check"]
    C -->|"A total or count over many rows"| G["Shared row, or SERIALIZABLE"]

    E -->|"Several accounts"| H["One fixed lock order"]
    G -->|"Several shared rows"| H
    G -->|"SERIALIZABLE chosen"| I["On 40001 or 40P01, rerun the whole transaction"]
    H -->|"If a deadlock still occurs"| I

    D --> J["Check the result: did this transaction win?"]
    E --> J
    F --> J
    G --> J

    J --> K["Hold: reduce available without moving value"]
    K --> L["Capture, release and expiry compete"]
    L --> M["Conditional status change picks one winner"]

    J --> N["Commit balances, records and journal together"]
    M --> N
    N --> O["Call outside providers only after commit"]
    N --> P["Harness: force the overlap, then check invariants"]

    Q["Same request arrives again"] --> R["Unique business reference"]
    R --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | What goes wrong if confused |
| --- | --- | --- | --- |
| **A:** Guarded `UPDATE` **B:** `FOR UPDATE` | The rule fits the `WHERE` of one row | Code must read, then decide | A plain read followed by a write can use stale facts |
| **A:** Version check **B:** `FOR UPDATE` | Collisions are rare, or a person or request sits between read and write | A row is busy and the work fits in one short transaction | Ignoring 0 rows loses work; holding a lock while a person thinks blocks others |
| **A:** Lost update **B:** Write skew | Writers overwrite the **same** row using stale values | Writers change **different** rows that together break a limit | Locking existing detail rows does not stop new inserts |
| **A:** Shared row **B:** `SERIALIZABLE` | Every contender can be made to use one existing row | The rule spans rows or absences with no convenient shared row | A path that skips the shared row, or lacks retry, breaks the design |
| **A:** 0 rows affected **B:** `40001` / `40P01` | The condition did not match: do not continue as if it had | The transaction failed: roll back and rerun all of it | 0 rows raises no error; retrying one statement keeps a stale decision |
| **A:** Posted **B:** Available | Reporting what the journal says | Deciding what can still be spent | Spending against posted can consume held money |
| **A:** Capture **B:** Release or expiry | Paying up to the held amount | Closing the hold without paying | Without a status guard, one hold can be finished twice |
| **A:** Concurrency guard **B:** Unique business reference | Stopping competing requests from breaking a limit | Recognizing the same request sent twice | A duplicate that fits within the limit can succeed twice |

### Interleaved Practice Set

Predict the outcome before opening each answer. Amounts are in centavos, and transactions use `READ COMMITTED` unless stated otherwise.

> [!question] 1. The spend that looked guarded  
> A wallet has `posted_minor = 100000` and `held_minor = 70000`. Two different direct purchases of 25,000 each run this at the same time:
>
> 
>
```sql
UPDATE wallets
SET posted_minor = posted_minor - 25000
WHERE id = 7 AND posted_minor >= 25000;
```
>
> Each request posts its journal entry only if 1 row changes. What happens? Would `CHECK (posted_minor >= 0)` help?

> [!check]- Answer & Why  
> **Both succeed.** Posted becomes 50,000 while held stays 70,000, so available is **-20,000**.
>
> The statement is safe against a lost update, but it tests the wrong rule. The `CHECK` does not help because posted is still positive.
>
> 
>
```sql
UPDATE wallets
SET posted_minor = posted_minor - 25000
WHERE id = 7 AND posted_minor - held_minor >= 25000;
```
>
> Now exactly one succeeds: posted is 75,000, held is 70,000 and available is 5,000.

> [!question] 2. Two paths, opposite directions
>
> - **Capture** locks the wallet with `FOR UPDATE`, then updates the hold.
> - **Expiry** updates the hold, then updates the wallet.
>
> Both use conditional updates on the hold. A capture begins just before the deadline, and the expiry job begins just after it. What can still go wrong, and how do you fix it?

> [!check]- Answer & Why  
> **They can deadlock.** Capture holds the wallet and waits for the hold, while expiry holds the hold and waits for the wallet.
>
> PostgreSQL aborts one of them with `40P01`, and that transaction is rolled back in full.
>
> **Fix:** make every path take the rows in the same order, for example hold first, then wallet. Keep rerunning the whole transaction on `40P01`.
>
> - If expiry is rerun after capture won, it changes 0 hold rows and moves nothing.
> - If capture is rerun after the deadline, its new `now()` is too late, so it is refused.
>
> A correct status condition picks a winner, but it does not by itself prevent deadlocks.

> [!question] 3. The database looks fine  
> A seller's daily payout limit is 100,000, and 60,000 is already recorded. Two requests for 30,000 arrive together. Each runs this body under `SERIALIZABLE`, with whole-transaction retry:
>
> 1. Sum today's payouts.
> 2. If the new total fits, call the payment provider.
> 3. Insert the payout row.
>
> The final database total is 90,000. Is the system correct?

> [!check]- Answer & Why  
> **No.** Both requests can call the provider before one transaction fails with `40001`. On its rerun, that request sees 90,000 and refuses, but the provider has already received its instruction. The provider may send 60,000 while the database records only 30,000 of it.
>
> **Fix:**
>
> 1. Inside the transaction, check the limit and insert a `pending` payout with a unique business reference.
> 2. Commit successfully.
> 3. Only then call the provider, passing a stable reference so a repeated call can be recognized (this relies on the provider supporting it).
>
> Pending payouts must count toward the limit. A test should also check the calls received by a fake provider, not only the database total.

> [!question] 4. Balanced, yet wrong  
> A wallet has 20,000. Two different credits, 5,000 and 8,000, both read the balance and version before either writes. Each then:
>
> 1. Calculates the new balance in code.
> 2. Updates with `WHERE version = :seen`, increasing the version.
> 3. Inserts a balanced journal entry.
> 4. Commits.
>
> The code never checks the row count. What will your test find?

> [!check]- Answer & Why  
> One update changes 1 row and the other changes **0 rows**, but both journal entries commit.
>
> - The journal says 33,000.
> - The cached balance says 25,000 or 28,000, depending on who won.
> - Each entry still sums to zero, so that check alone misses the bug.
>
> **Simplest fix:** no decision in code is needed here, so use a relative update in the same transaction as the journal entry:
>
> 
>
```sql
UPDATE wallets
SET posted_minor = posted_minor + :amount,
    version = version + 1
WHERE id = :wallet_id;
```
>
> Require 1 affected row. Both credits then produce 33,000.
>
> If you keep the version check, a 0-row result must roll back, then re-read, re-decide, recompute and write.

### Novel Transfer Challenge

> [!question] The matching-donation campaign  
> A sponsor funds a pool that matches donations. Your system has these rules:
>
> - Starting a checkout reserves matching money for 10 minutes.
> - The pool must never reserve more than it has.
> - Each donor can receive at most 50,000 in matching per day.
> - A payment provider reports success later. Its message may arrive twice or after the reservation expires.
> - Failed and expired checkouts give the reserved amount back.
>
> Design the reservation, the success handling and the expiry. Then name two concurrency tests with exact predictions.

> [!check]- Answer & Why  
> The pool is a wallet, a reservation is a hold, and the daily cap is a limit over many donations.
>
> **Records**
>
> - `pool`: `posted_minor`, `held_minor`
> - `donor_days`: one row per donor and day (unique), with `used_minor` covering active and captured matches
> - `match_holds`: amount, day, status, expiry and a unique `donation_ref`
>
> **Reserve, in one transaction**
>
> 
>
```sql
BEGIN;

INSERT INTO donor_days (donor_id, match_day, used_minor)
VALUES (:donor, :day, 0)
ON CONFLICT (donor_id, match_day) DO NOTHING;

UPDATE donor_days
SET used_minor = used_minor + :amount
WHERE donor_id = :donor AND match_day = :day
  AND used_minor + :amount <= 50000;      -- require 1 row

UPDATE pool
SET held_minor = held_minor + :amount
WHERE id = :pool_id
  AND posted_minor - held_minor >= :amount;  -- require 1 row

INSERT INTO match_holds
  (donation_ref, donor_id, match_day, amount_minor, status, expires_at)
VALUES
  (:ref, :donor, :day, :amount, 'active', now() + interval '10 minutes');

COMMIT;
```
>
> Roll back if either update changes 0 rows. A repeated `donation_ref` makes the insert fail, which also undoes both updates; return the existing reservation's result. Call the provider only after commit.
>
> **On provider success** (after verifying the message is genuine):
>
> 
>
```sql
UPDATE match_holds
SET status = 'captured'
WHERE donation_ref = :ref
  AND status = 'active'
  AND expires_at > now()
RETURNING amount_minor;
```
>
> Only if 1 row returns, reduce both pool `posted_minor` and `held_minor` by that amount and post the journal entry, all in the same transaction.
>
> If 0 rows return, find out why:
>
> - **Already captured:** a duplicate message, so move nothing more.
> - **Expired or released:** move no match automatically. The donation itself may still have succeeded and must be recorded. Whether to attempt a new match is a business decision.
>
> **Release and expiry:** change `active` to `released` or `expired` with a conditional update. The expiry path also requires `expires_at <= now()`. Only the winner subtracts the amount from both `donor_days.used_minor` and `pool.held_minor`.
>
> **Lock order:** existing hold first, then donor-day, then pool. A path skips any row it does not need.
>
> **Tests**
>
| Setup, released together | Prediction |
| --- | --- |
| Pool has 30,000 available; two donors each request 20,000 | Exactly 1 succeeds; 10,000 remains available |
| Donor has used 30,000; two requests for 20,000; pool has plenty | Exactly 1 succeeds; used is 50,000 |
>
> Also race capture against expiry at the deadline: at most one may leave `active`. After every trial, check that pool held equals the active holds, posted equals the journal, and each donor-day total equals its active plus captured holds.

**One sentence to keep:** find what the decision depends on, protect it until commit, act only if you won, and then try to break it.
