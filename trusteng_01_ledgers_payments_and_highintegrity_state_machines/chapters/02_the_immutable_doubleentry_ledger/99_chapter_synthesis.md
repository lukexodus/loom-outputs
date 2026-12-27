## Chapter 2 Synthesis: The Immutable Double-Entry Ledger

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Overwritten balance loses history"] --> B["Append-only journal of movements"]
    B --> C["Chart of accounts: whose value is it?"]
    C --> D["Journal entry: zero sum per currency"]
    D --> E["Multi-party sale: each life event is an entry"]
    E --> F["Exact splits in whole minor units"]
    D --> G["Currency conversion: two balanced halves and a captured rate"]
    F --> H["Schema: foreign keys, integer money, unique business reference"]
    G --> H
    H --> I["Database guards: group check at commit, limited privileges, one posting function"]
    I --> J["Correction: linked reversal plus replacement"]
    B --> K["Derived balance: sum the postings"]
    K --> L["Cached balance: updated in the same commit"]
    I --> L
    L --> M["Recomputation check: journal beats cache"]
    D -.-> N["Still not guaranteed: correct accounts, complete events, real money, no double-spend"]
    M -.-> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| Derived balance vs. cached balance | You need the authoritative figure or a check | You need a fast read | A drifted cache is treated as truth |
| Asset vs. liability | The platform holds value or is owed it | The platform owes money or service | Customer wallets are counted as your own |
| Provider receivable vs. bank | The charge is confirmed but no deposit is seen | The deposit is seen | You pay out cash you do not have yet |
| Row ID vs. business reference | You need to point at one stored row | You need to recognize the same real event | A redelivery gets a new ID and posts twice |
| Line constraint vs. deferred trigger | The rule concerns one row | The rule concerns all lines of an entry | Valid lines form an unbalanced entry |
| Privileges vs. posting function | You are limiting who may change data | You are fixing the shape of a write | A writer bypasses the rules |
| Split remainder vs. rounding residual | Parties must share one total exactly | Separately rounded parts and totals differ | Units vanish, or real errors get hidden |
| Reversal vs. refund | The record was wrong | A new business event returns value | History says a mistake was a sale and a return, or the reverse |
| Effective time vs. recorded time | You ask when it counts | You ask when the ledger wrote it | Old reports cannot be explained |
| Trial balance vs. recomputation check | You ask whether each currency nets to zero | You ask whether each cache matches its postings | A balanced but wrong cache or account goes unnoticed |

### Interleaved Practice Set

**Sign convention for this sheet:** positive is a debit, negative is a credit. All amounts are whole minor units (centavos or cents).

Write your answer before opening each callout.

> [!question] Problem 1: A sale that does not divide evenly  
> A buyer pays ₱999.99. The platform is an agent and takes a 12.5% commission, rounded half up on the whole sale. Sellers A and B share the rest 2:1, and leftover centavos go to the largest remainder.
>
> Later the provider reports a ₱25.00 fee, which the platform bears.
>
> 1. From a blank file, write `split_sale(total)` in Python using integers only.
> 2. Write the charge entry and the fee entry.
> 3. How much should the bank deposit be?
> 4. The charge notification arrives a second time. What must stop a second entry?

> [!check]- Answer & Why
>
> 
>
```python
def split_sale(total: int) -> tuple[int, int, int]:
    fee = (total * 1250 + 5000) // 10000   # half up, non-negative input
    rest = total - fee
    a, rem_a = divmod(rest * 2, 3)
    b, rem_b = divmod(rest, 3)
    if rest - a - b:                       # two shares: at most 1 left
        if rem_a >= rem_b:
            a += 1
        else:
            b += 1
    assert fee + a + b == total
    return fee, a, b

print(split_sale(99999))  # (12500, 58333, 29166)
```
>
| Entry | Account | Amount |
| --- | --- | --- |
| Charge | Provider receivable | +99999 |
| Charge | Seller A payable | -58333 |
| Charge | Seller B payable | -29166 |
| Charge | Commission revenue | -12500 |
| Fee | Provider fee expense | +2500 |
| Fee | Provider receivable | -2500 |
>
> The expected deposit is 97499, or ₱974.99. Posting that deposit brings this sale's receivable to zero.
>
> A **unique business reference** for the charge, the same on every code path, refuses the duplicate. The zero-sum rule cannot, because a second copy balances too.

> [!question] Problem 2: Three different balances  
> A customer topped up ₱500.00 once. The provider shows one charge, `ch_91`. You find:
>
| Reference | Receivable line | Wallet line |
| --- | --- | --- |
| `topup:ch_91` | +50000 | -50000 |
| `webhook:evt_7` (same charge) | +50000 | -50000 |
>
> The cached wallet total is -150000.
>
> 1. What does the platform really owe, what does the journal say, and what does the app show?
> 2. Does the trial balance over all postings pass?
> 3. Write the SQL that finds every cache mismatch. Tables: `postings(account_id, currency, amount)` and `balances(account_id, currency, total)`.
> 4. In what order do you repair this?

> [!check]- Answer & Why
>
> 1. The platform owes ₱500.00. The journal says ₱1,000.00. The app shows ₱1,500.00.
> 2. Yes. The duplicate entry balances, so the trial balance cannot see it.
> 3. The query:
>
> 
>
```sql
SELECT account_id, currency,
       COALESCE(p.total, 0) AS from_postings,
       COALESCE(b.total, 0) AS cached
FROM (
    SELECT account_id, currency, SUM(amount) AS total
    FROM postings
    GROUP BY account_id, currency
) AS p
FULL OUTER JOIN balances AS b USING (account_id, currency)
WHERE COALESCE(p.total, 0) <> COALESCE(b.total, 0);
```
>
> 4. Repair in this order:
>    - Fix both causes: give both code paths one reference per charge, and route cache updates through the posting function in the same commit.
>    - Append a linked reversal of `webhook:evt_7`. Do not delete it.
>    - Rebuild the cache from the journal, then rerun the check.
>    - Check whether any of the extra balance was spent.
>
> **Why:** the journal outranks the cache, but the provider's record shows that the journal is wrong too. Cache agreement and real-world agreement are separate checks.

> [!question] Problem 3: Will the database refuse it?  
> Assume the chapter's finished schema and guards. For each case, say **accepted** or **rejected**, and name what decides it.
>
> - **A.** One entry has +10000 PHP and -10000 USD.
> - **B.** One entry has a single line of -5000.
> - **C.** An existing business reference is inserted again.
> - **D.** A ₱100.00 wallet receives two concurrent ₱80.00 withdrawals with different references. Neither path locks or conditionally checks the balance.
> - **E.** The application role runs `UPDATE postings`.
> - **F.** A balanced top-up credits the wrong customer.
> - **G.** A migration role inserts the literals `100.5` and `-100.5` into the `bigint` amount column, on two valid lines of one entry.

> [!check]- Answer & Why
>
| Case | Result | Deciding mechanism |
| --- | --- | --- |
| A | Rejected at `COMMIT` | Each currency must sum to zero separately |
| B | Rejected at `COMMIT` | An entry needs at least two postings and a zero sum |
| C | Rejected | Unique constraint on the business reference |
| D | Both accepted | Both are valid, distinct entries; the wallet is overdrawn by ₱60.00 |
| E | Rejected | The role lacks the privilege |
| F | Accepted | The database cannot infer which customer you meant |
| G | Accepted | The values are rounded to 101 and -101, which still sum to zero |
>
> **Why:** the guards enforce stated structural rules. D needs concurrency control, F needs a correction and better validation, and G needs amounts rejected as fractions **before** they reach the column.

> [!question] Problem 4: The wrong rate, found the next day  
> A customer converted $12.34 to pesos. The entry used 58.35 PHP per USD, rounded half up. The agreed rate was 58.53. Today's rate is 59.00. Both currencies have two decimal places.
>
> 1. Write the original entry's four lines.
> 2. Write the correction. Which rate do you use?
> 3. Which time fields let you show both "what we reported yesterday" and "what should have been true"?

> [!check]- Answer & Why  
> $1234 \times 58.35 = 72003.9$, so the original posted 72004 centavos.
>
| Account | Original | Reversal | Replacement |
| --- | --- | --- | --- |
| Customer USD wallet | +1234 | -1234 | +1234 |
| FX position USD | -1234 | +1234 | -1234 |
| FX position PHP | +72004 | -72004 | +72226 |
| Customer PHP wallet | -72004 | +72004 | -72226 |
>
> The replacement uses the **agreed** 58.53, not today's rate: $1234 \times 58.53 = 72226.02$, giving 72226. The customer gains ₱2.22.
>
> Reversal and replacement commit together, link to the original, and have their own references. The original reference stays, so a redelivery is still refused.
>
> Filtering by **recorded time** reproduces what the ledger knew yesterday, subject to the commit-delay boundary. Filtering by **effective time** shows the corrected view. If the period is closed, your stated accounting policy may require an effective date in an open period.

### Novel Transfer Challenge

> [!question] The rice cooperative  
> A cooperative stores grain for farmers. Balances are in grams of **palay** (unmilled rice) or grams of **milled rice**.
>
> - Ana delivers 1,000,001 g of palay under scale ticket `T-881`. The cooperative keeps 8% as a service fee in palay, rounded half up.
> - Ana then swaps her remaining palay claim for milled rice from the cooperative's existing stock. The agreed ratio is 0.65 g rice per 1 g palay, rounded down.
> - The scale terminal times out and resends `T-881`.
> - A month later, the physical rice stock is 1,200 g short of the ledger.
>
> Do the following:
>
> 1. Name each account and its role (asset, liability, revenue or conversion position).
> 2. Write the delivery entry and the swap entry.
> 3. From a blank file, write `check_entry(lines)`, where each line is `(account, amount, unit)`.
> 4. Handle the resend.
> 5. Handle the shortage. Does it go in the rounding-residual account? Does Ana's balance change?

> [!check]- Answer & Why  
> **Accounts**
>
| Account | Role | Unit |
| --- | --- | --- |
| Palay stock | Asset | Palay |
| Rice stock | Asset | Rice |
| Ana palay claim | Liability | Palay |
| Ana rice claim | Liability | Rice |
| Service fee revenue | Revenue | Palay |
| Palay position, rice position | Conversion position | One per unit |
>
> **Delivery:** the fee is 80,000 g, leaving Ana 920,001 g.
>
| Account | Amount |
| --- | --- |
| Palay stock | +1000001 |
| Ana palay claim | -920001 |
| Service fee revenue | -80000 |
>
> **Swap:** $920001 \times 0.65 = 598000.65$, rounded down to 598,000 g.
>
| Account | Unit | Amount |
| --- | --- | --- |
| Ana palay claim | Palay | +920001 |
| Palay position | Palay | -920001 |
| Rice position | Rice | +598000 |
| Ana rice claim | Rice | -598000 |
>
> Store the ratio, its direction and the rounding mode on this entry.
>
> **Check**
>
> 
>
```python
from collections import defaultdict

def check_entry(lines):
    if len(lines) < 2:
        raise ValueError("an entry needs at least two lines")
    totals = defaultdict(int)
    for account, amount, unit in lines:
        if type(amount) is not int:
            raise TypeError("amounts must be whole integers")
        totals[unit] += amount
    if any(totals.values()):
        raise ValueError(f"unbalanced: {dict(totals)}")
```
>
> **Resend:** make `scale:T-881` the unique business reference. The second attempt must add no lines and change no cached totals.
>
> **Shortage:** it is **not** a rounding residual. It is a mismatch with physical reality, so investigate and recount first. If spoilage is established and the cooperative bears it under its rules, append an entry: spoilage loss +1200, rice stock -1200.
>
> Ana's claim stays at 598,000 g, because losing stock does not by itself reduce what the cooperative owes her.
>
> **Why this transfers:** grams of palay and grams of rice behave like two currencies. The same ledger rules apply even though no money moved. If two counters let Ana withdraw at once, these rules alone still would not stop her from overdrawing.
