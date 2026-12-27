## Journal Entries Whose Postings Sum to Zero

### Advance Organizer

**Where you are:** Chapter 2 of 9 (The Immutable Double-Entry Ledger), unit 19 of 72.

**What you bring:**

- **Signed amounts (ch00.it09):** a debit is stored as a positive number and a credit as a negative number.
- **Chart of accounts (ch02.it02):** every account has a type and says whose value it records.

**The problem solved here:** a log that records only one side of an event often cannot tell you that it is wrong. This unit gives every event a shape that a program can test.

**Running case:** a wallet app. Amounts are whole numbers of minor units, so ₱500.00 is stored as `50000`.

> [!question] Entry Prediction  
> An app writes one row per event, showing how Ana's balance changed.
>
| Event | Account | Change (centavos) |
| --- | --- | --- |
| Ana deposits ₱500 | Ana | +50000 |
| Ana buys a ₱120 item | Ana | −12000 |
| Ana withdraws ₱300 | Ana | −30000 |
>
> A bug writes the purchase as `−1200` instead of `−12000`. Using **only these rows**, can you write a check that catches it? Decide yes or no, and name what your check would compare against.

> [!check]- Answer & Why  
> **No.** The correct total is 8000 and the buggy total is 18800, but both are possible wallet balances. The log states each fact once, so nothing can disagree with it.
>
> A check needs an expected value. If each event records **both sides** of what changed, the expected value is known in advance: the sides must cancel to **0**. This catches a typo on one side. It does not catch the same typo on both sides.

### Concrete-to-Abstract Model

#### Concrete: one deposit, two changes

Ana deposits ₱500.00. Assume the bank already shows that the money has arrived. Two things are now true:

1. The platform's bank account holds ₱500 more. That is an **asset** going up.
2. The platform owes Ana ₱500 more. That is a **liability** going up.

This is one event with two changes. Recording only the second says that you owe Ana money without saying what you received for it.

#### Representation: lines grouped into an entry

| Line | Account (type) | Side | Signed amount | Currency |
| --- | --- | --- | --- | --- |
| 1 | Cash at bank (asset) | debit | +50000 | PHP |
| 2 | Wallet: Ana (liability) | credit | −50000 | PHP |
|  |  | **Sum** | **0** | PHP |

- A **posting line** is one signed amount, in one currency, against one account. Each row above is a posting line.
- A **journal entry** is the complete set of posting lines for one business event. The lines are appended to the journal together (all or none) and are never edited afterwards.

The sign comes from the account's type:

| Account type | Goes **up** with | Stored sign when it goes up |
| --- | --- | --- |
| Asset (Cash at bank) | debit | + |
| Liability (Wallet) | credit | − |
| Revenue (Sales) | credit | − |

So when you owe Ana money, her wallet lines add to a **negative** number. The app flips the sign for display. Her balance is still derived from the lines, not stored separately.

```mermaid
flowchart TD
    E["Business event: Ana deposits ₱500.00"] --> J["One journal entry"]
    J --> L1["Posting line: Cash at bank<br/>+50000 PHP (debit)"]
    J --> L2["Posting line: Wallet Ana<br/>−50000 PHP (credit)"]
    L1 --> S{"Does each currency<br/>sum to zero?"}
    L2 --> S
    S -- yes --> A["Append all lines together"]
    S -- no --> R["Reject the whole entry"]
```

#### Abstract: the invariant

**Zero-sum per currency invariant:** within every journal entry, the signed amounts of each currency add to exactly zero.

$$
\text{For every entry } E \text{ and currency } c:\quad \sum_{\ell \in E,\ \text{currency}(\ell) = c} \text{amount}(\ell) = 0
$$

In words: take one entry, sort its lines by currency, and add each pile. Every pile must give 0.

If every entry obeys this, the whole journal also sums to zero in each currency. That is the accounting equation in signed form. The reverse is **not** true: one entry that is off by +100 and another that is off by −100 leave the grand total at zero. So you test **each entry**.

#### Make the invariant executable

In ch01.it07 you turned failures into checks. Here is this rule as a check that runs before anything is written:

```python
def check_entry(lines):              # lines: (account, amount, currency)
    if len(lines) < 2:               # an empty list would also "sum to zero"
        return ["fewer than two lines"]
    problems, totals = [], {}
    for account, amount, currency in lines:
        if type(amount) is not int:  # rejects floating-point amounts
            problems.append(f"{account}: amount is not a whole number")
            continue
        totals[currency] = totals.get(currency, 0) + amount
    for currency, total in totals.items():
        if total != 0:
            problems.append(f"{currency} is off by {total}")
    return problems                  # an empty list means it passed
```

If it passes, insert **all** the lines in one transaction. A crash then leaves the whole entry or none of it.

To audit entries already written, imagine the lines readable as one practice table, `practice_lines`. `HAVING` keeps only the groups whose sum meets a condition:

```sql
SELECT entry_id, currency, SUM(amount_minor) AS off_by
FROM practice_lines
GROUP BY entry_id, currency
HAVING SUM(amount_minor) <> 0;
```

Each returned row is a violation report: which entry, which currency, and by how much.

Floating-point amounts would break the test itself. In binary floating point, `0.1 + 0.2 - 0.3` gives `5.551115123125783e-17`, not zero. Allowing "close enough" hides the problem and can let real differences through. Use exact whole numbers.

### Worked → Faded Practice + Misconception Repair

#### Worked example: deposit, purchase, withdrawal

Ask four questions for every event:

1. What happened?
2. Which accounts changed, and whose value does each record?
3. Did each go up or down? Its type then gives the sign.
4. Does each currency sum to zero?

**Entry 1, deposit ₱500.** Cash goes up (asset, `+50000`). What you owe Ana goes up (liability, `−50000`). Sum: 0.

**Entry 2, Ana buys a ₱120 sticker pack that the platform itself sells.**

| Account | What changed, and why | Amount (PHP) |
| --- | --- | --- |
| Wallet: Ana | You owe her less, so the liability goes down (debit) | +12000 |
| Sales revenue | You earned it, so revenue goes up (credit) | −12000 |
| **Sum** |  | **0** |

There is no bank line, because no money entered or left the bank. Ana's claim on you turned into your revenue.

**Entry 3, Ana withdraws ₱300.** Assume the bank has confirmed the transfer.

| Account | What changed, and why | Amount (PHP) |
| --- | --- | --- |
| Wallet: Ana | You owe her less (debit) | +30000 |
| Cash at bank | Money left, so the asset goes down (credit) | −30000 |
| **Sum** |  | **0** |

**Derive the balances** by adding each account's lines:

| Account | Lines | Balance | Meaning |
| --- | --- | --- | --- |
| Cash at bank | +50000, −30000 | +20000 | The bank holds ₱200 |
| Wallet: Ana | −50000, +12000, +30000 | −8000 | You owe Ana ₱80 |
| Sales revenue | −12000 | −12000 | You earned ₱120 |
| **Total** |  | **0** | ₱200 = ₱80 + ₱120 |

#### Faded example: your turn

> [!question] Complete Ben's entries  
> Ben uses Japanese yen, which has currency exponent 0, so ¥3,000 is stored as `3000`.
>
> **Entry 1, deposits ¥3,000 (given):** Cash at bank (JPY) `+3000`; Wallet: Ben `−3000`.
>
> **Entry 2, buys a ¥800 item sold by the platform:** Wallet: Ben `____`; Sales revenue (JPY) `____`.
>
> **Entry 3, withdraws ¥1,500:** write both accounts and both amounts.
>
> Then state what the platform owes Ben.

> [!check]- Answer & Why  
> **Entry 2:** Wallet: Ben `+800`, Sales revenue `−800`. The liability falls (debit) and revenue rises (credit).
>
> **Entry 3:** Wallet: Ben `+1500`, Cash at bank `−1500`. Both the debt to Ben and your bank money fall.
>
> **Balance:** the wallet lines are −3000 + 800 + 1500 = **−700**, so you owe Ben **¥700**. Cross-check: cash of ¥1,500 = ¥700 owed + ¥800 revenue.
>
> If you stored ¥800 as `80000`, you applied the peso's exponent to yen. The entry would still balance if both lines had that error, so balancing does not prove the scale is right.

#### Repair 1: "One business event is one row on one account"

A row saying `Ana −30000` does not say where the value went. A mutable `balance` column is worse:

```sql
UPDATE wallet SET balance = balance - 30000 WHERE user_id = 7;
```

This destructive update overwrites the old value, records no second side and keeps no reason.

**Correct model:** one business event is **one journal entry with two or more posting lines**. A single purchase could need three:

| Account | Amount (PHP) |
| --- | --- |
| Wallet: Ana | +20000 |
| Sticker sales revenue | −12000 |
| Poster sales revenue | −8000 |

Committing these lines one at a time repeats the mistake, because a crash between commits leaves part of an event.

#### Repair 2: "Amounts in different currencies can offset one another"

| Account | Amount | Currency |
| --- | --- | --- |
| Cash at bank (PHP) | +5000 | PHP |
| Wallet: Ana (JPY) | −5000 | JPY |

A single total gives 0. Yet the entry says that you received ₱50.00 and now owe ¥5,000. The stored digits match, but the values do not. `check_entry` rejects it:

```text
['PHP is off by 5000', 'JPY is off by -5000']
```

Converting inside the check does not rescue it, because the verdict would then depend on which exchange rate and rounding you picked. Recording a real conversion correctly is a later topic. The rule here is that **currencies never cancel each other**.

The same check exposes independent-rounding drift. Suppose ₱1.00 leaves a wallet (`+100`) and three revenue lines are each rounded to `−33`. The entry is off by `+1`. The check finds the unrecorded centavo, but it does not decide which line should receive it.

#### What a balanced entry does not prove

Ana has ₱80. Two requests to spend ₱80 run at READ COMMITTED:

| Step | Request A | Request B |
| --- | --- | --- |
| 1 | Reads ₱80 available |  |
| 2 |  | Reads ₱80 available |
| 3 | Appends a balanced ₱80 purchase, commits |  |
| 4 |  | Trusts its old read, appends another, commits |

Ana's wallet lines now add to −8000 + 8000 + 8000 = **+8000**. She has spent ₱80 she never had, although **every entry sums to zero**. This is a double-spend through a check-then-act gap. Preventing it needs concurrency control, for example SERIALIZABLE isolation with a retry for the rejected transaction.

| Failure | Can zero-sum detect it? | What is also needed |
| --- | --- | --- |
| Same webhook appends a deposit twice | No, both entries balance | A way to recognize a repeat |
| Provider charges, then your program crashes before appending | No, there is no entry to test | Comparison with the provider's list of what moved (its *settlement file*) |
| Ben's wallet used instead of Ana's | No | Comparison with the source event |
| Two spends at once | No | Prevention at write time |

Your database transaction also cannot include the provider's system. A *two-phase commit*, where all participants first promise and then commit together, would need the provider to take part. Do not expect an external payment API to offer that.

### Exit Check (Production & Transfer)

> [!question] A tutoring platform in US dollars (exponent 2)
>
> 1. Write the journal entries: Carla deposits $40.00, buys a recorded lesson sold by the platform for $12.50, then withdraws $20.00. Give her balance.
> 2. A retried request appends the withdrawal entry a second time. Does the `HAVING` query report it? What do the balances become?
> 3. Explain **why** two-sided entries expose a missing side when a one-row log does not, and why one grand total is too weak a test.

> [!check]- Answer & Why  
> **1. Entries (USD cents)**
>
| Event | Debit (+) | Credit (−) |
| --- | --- | --- |
| Deposit | Cash at bank +4000 | Wallet: Carla −4000 |
| Purchase | Wallet: Carla +1250 | Sales revenue −1250 |
| Withdrawal | Wallet: Carla +2000 | Cash at bank −2000 |
>
> Carla's lines add to −750, so you owe her **$7.50**. Cash is +2000 and revenue is −1250, and the three balances total 0.
>
> **2. It reports nothing**, because the duplicate balances. Cash becomes 0 and Carla's wallet becomes +1250, meaning the journal says *she* is $12.50 overdrawn. Revenue stays −1250.
>
> If only one transfer really left the bank, the bank still holds $20.00 while the journal says $0.00. Comparing the two exposes the error. If money was really sent twice, journal and bank agree, and the failure had to be prevented before sending.
>
> **3.** A two-sided entry states a relationship that must hold: the lines in each currency cancel. Removing or changing one side breaks that relationship. A one-row log states no relationship, so any number is acceptable. A grand total lets opposite errors in different entries hide each other, and a total that mixes currencies adds unlike units.

### Retention Anchors

**Core primitives**

- **Posting line:** account, signed amount, currency.
- **Journal entry:** all the lines for one business event, appended together.
- **Zero-sum per currency:** in each entry, each currency adds to exactly 0.

**Causal edges**

- Recording both sides → creates a known expected value → a one-sided error becomes detectable.
- Appending all lines in one transaction → no half-recorded event after a crash.
- Testing each entry → opposite errors cannot hide in a grand total.
- Grouping by currency → unlike units cannot cancel.

**Boundary conditions**

- Balanced means **internally consistent**, not correct.
- It does not stop duplicates, missing events, wrong accounts or double-spends.
- It says nothing about whether your records match the real money.

**Next:** follow a sale involving several parties through its whole life.
