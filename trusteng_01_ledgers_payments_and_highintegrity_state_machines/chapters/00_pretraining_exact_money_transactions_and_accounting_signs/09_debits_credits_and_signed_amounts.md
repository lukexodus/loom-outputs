## Debits, Credits and Signed Amounts

### Advance Organizer

**Goal.** Take any money event and record it as whole numbers that **sum to zero**, with each sign derived from the balance equation instead of guessed.

**Refresher (ch00.it08).** What we hold (**assets**) equals what we owe others (**liabilities**) plus what is left for the owners (**equity**), where **revenue** (what we earn) raises the owners' share and **expenses** (what we use up) lower it:

$$
\text{Assets} = \text{Liabilities} + \text{Equity} + \text{Revenue} - \text{Expenses}
$$

**When to use this.** Use it whenever your code must record that value changed: a customer adds money, you earn a fee, you pay a bill.

**Two words used throughout.**

- An **account** is a named total you track, such as "Cash at bank" or "Owed to customers".
- An **entry** is the record of one event. It is made of two or more **lines**, and each line changes one account.

All amounts below are USD stored as integer cents, so `5000` means 50.00 USD.

> [!question] Entry Prediction  
> Your books show Cash at bank of 200.00, and 200.00 owed to customers. A customer adds 50.00 to their in-app wallet, and your bank statement shows **"CREDIT 50.00"**.
>
> A script copies that word into your books: **credit** Cash 50.00, and **debit** Owed to customers 50.00. It then checks that total debits equal total credits.
>
> For now, take on trust that in your books a credit *lowers* an asset and a debit *lowers* a liability.
>
> Does the check fail? What do the two balances show, and what should they show?

> [!check]- Answer & Why  
> The check **passes**: 50.00 of debit equals 50.00 of credit.
>
| Account | Script shows | Truth |
| --- | --- | --- |
| Cash at bank | 150.00 | 250.00 |
| Owed to customers | 150.00 | 250.00 |
>
> Each balance is wrong by 100.00, **twice** the amount, because it moved 50.00 the wrong way instead of 50.00 the right way. Comparing the two sides cannot tell you whether they are swapped. You have to get the direction right when you write the entry.

### Conceptual Why + Worked Example

#### Debit and credit are two sides

Picture each account as a page with two columns. **Debit** is the name of the left column and **credit** is the name of the right column. Neither word means "money in", "money out", "good" or "bad".

To see which column raises which account, move Expenses to the other side of the equation so that nothing is subtracted:

$$
\text{Assets} + \text{Expenses} = \text{Liabilities} + \text{Equity} + \text{Revenue}
$$

Every event must keep this true. The two groups sit on opposite sides of the equals sign, so they increase in opposite columns. By long-standing convention, left-group accounts increase with a debit and right-group accounts increase with a credit.

The column that increases an account is its **normal balance side**. It is where you expect that account's total to sit.

#### One signed number replaces two columns

Code does not need two columns. Write $\Delta$ for "change in", using $A$ for assets, $X$ for expenses, $L$ for liabilities, $E$ for equity and $R$ for revenue:

$$
\Delta A + \Delta X = \Delta L + \Delta E + \Delta R
$$

Subtract the right side from both sides:

$$
\Delta A + \Delta X - \Delta L - \Delta E - \Delta R = 0
$$

This gives the **signed convention: debit is positive, credit is negative**. An increase in $A$ or $X$ is stored as is. An increase in $L$, $E$ or $R$ is stored with its sign flipped. The lines of any correct entry therefore add to zero.

```mermaid
flowchart TD
  A["Balance equation with nothing subtracted"]
  A --> L["Left group: Assets, Expenses"]
  A --> R["Right group: Liabilities, Equity, Revenue"]
  L --> LD["Increase = debit, stored as +"]
  R --> RC["Increase = credit, stored as -"]
  LD --> Z["Lines of each entry sum to 0"]
  RC --> Z
```

| Account type | Increase | Decrease | Normal balance side |
| --- | --- | --- | --- |
| Asset | debit, `+` | credit, `-` | debit |
| Expense | debit, `+` | credit, `-` | debit |
| Liability | credit, `-` | debit, `+` | credit |
| Equity | credit, `-` | debit, `+` | credit |
| Revenue | credit, `-` | debit, `+` | credit |

#### The procedure

1. Name the accounts the event changes.
2. Give each one its type.
3. Say whether each goes **up** or **down**, in ordinary words.
4. Read the sign from the table.
5. Check that the lines sum to zero, then check that the story they tell is true.

#### Worked example: four events, starting from empty books

| Event | Account (type) | Up or down | Signed cents | Why this line |
| --- | --- | --- | --- | --- |
| 1. Owner puts in 1,000.00 | Cash at bank (asset) | up | `+100000` | We hold more |
|  | Owner's equity (equity) | up | `-100000` | The owner's share grew; nothing was earned |
| 2. Customer adds 50.00 to wallet | Cash at bank (asset) | up | `+5000` | We hold more |
|  | Owed to customers (liability) | up | `-5000` | It is still the customer's money |
| 3. Customer spends 20.00 on our service, delivered now | Owed to customers (liability) | down | `+2000` | We owe them less |
|  | Service revenue (revenue) | up | `-2000` | We have now earned it |
| 4. Bank takes a 0.30 fee | Bank fees (expense) | up | `+30` | A cost was used up |
|  | Cash at bank (asset) | down | `-30` | We hold less |

Event 2 breaks the idea that "debit means money out": money **came in**, and Cash was **debited**. Event 3 has a debit with no cash movement at all.

#### Reading balances back

Add each account's lines to get its **raw total**. For a right-group account, flip the sign to show it to a person.

| Account | Raw total | Shown as |
| --- | --- | --- |
| Cash at bank | `+104970` | 1,049.70 |
| Bank fees | `+30` | 0.30 |
| Owner's equity | `-100000` | 1,000.00 |
| Owed to customers | `-3000` | 30.00 |
| Service revenue | `-2000` | 20.00 |
| **Sum of raw totals** | **`0`** |  |

A raw revenue total of `-2000` is not a loss. It is 20.00 earned, sitting on its normal (credit) side.

#### The same procedure in code

```python
# Lookup table: the sign stored when an account of this type goes UP
SIGN_OF_INCREASE = {"asset": 1, "expense": 1,
                    "liability": -1, "equity": -1, "revenue": -1}

def signed(account_type, change):
    """change > 0 means the account goes up; change < 0 means it goes down."""
    return SIGN_OF_INCREASE[account_type] * change

def check_entry(lines):
    """lines: list of (account, currency, amount in minor units)."""
    totals = {}
    for account, currency, amount in lines:
        if type(amount) is not int or amount == 0:
            raise ValueError("amount must be a non-zero integer")
        totals[currency] = totals.get(currency, 0) + amount
    if len(lines) < 2 or any(t != 0 for t in totals.values()):
        raise ValueError("entry must sum to zero in every currency")

top_up = [("cash_at_bank", "USD", signed("asset", 5000)),
          ("owed_to_customers", "USD", signed("liability", 5000))]
check_entry(top_up)   # passes: +5000 and -5000
```

Integers matter here. With binary fractions, `0.1 + 0.2 - 0.3` is not exactly `0`, so a correct entry could fail the check. A decimal or floating-point *look* is for display only; floating-point types should never hold or calculate currency.

To store entries, use one table row per line: `entry_id`, `account`, `currency`, `amount`. Run `check_entry`, then insert all the lines of an entry in **one transaction**, so that either every line is saved or none is. Balances come from the lines:

```sql
SELECT account, currency, SUM(amount) AS raw_total
FROM entry_line
GROUP BY account, currency;
```

### Faded Example

Continue from the books above. The first event is complete. Fill in every `___`.

| Event | Account (type) | Up or down | Signed cents |
| --- | --- | --- | --- |
| A. Pay 12.00 hosting from the bank | Hosting cost (expense) | up | `+1200` |
|  | Cash at bank (asset) | down | `-1200` |
| B. Customer withdraws 10.00 of wallet money | Owed to customers (liability) | down | `___` |
|  | Cash at bank (asset) | ___ | `___` |
| C. A 40.00 support bill arrives, not yet paid | Support cost (___) | ___ | `___` |
|  | Owed to supplier (___) | ___ | `___` |

> [!question] Complete the faded steps  
> After filling the table, state the new raw totals of Cash at bank and Owed to customers.

> [!check]- Answer & Why
>
| Event | Account (type) | Up or down | Signed cents |
| --- | --- | --- | --- |
| B | Owed to customers (liability) | down | `+1000` |
|  | Cash at bank (asset) | down | `-1000` |
| C | Support cost (expense) | up | `+4000` |
|  | Owed to supplier (liability) | up | `-4000` |
>
> Cash at bank is $104970 - 1200 - 1000 = 102770$. Owed to customers is $-3000 + 1000 = -2000$, which means we still owe 20.00.
>
> **Why B:** returning the customer's own money is not an expense. We hold less and owe less.
>
> **Why C:** the cost exists as soon as we have used the support, even though no cash has moved. Paying later would be a separate entry: debit Owed to supplier, credit Cash.

### Boundary Conditions & Failure Modes

#### A zero sum does not prove an entry is right

| Mistake | Sums to zero? |
| --- | --- |
| One line missing, or two amounts differ | No, so it is caught |
| Both signs swapped | Yes |
| Wrong account chosen | Yes |
| Same wrong amount on both lines | Yes |
| Whole entry forgotten, or recorded twice | Yes |

Step 5 has two halves for this reason. The sum checks the arithmetic shape, not the truth.

#### Your bank's "credit" is from the bank's point of view

A bank statement is an extract from **the bank's** books. Your deposit is money the bank owes you, which is **its liability**. When that rises, the bank credits it. The same money is **your asset**, so in your books you debit it.

```mermaid
flowchart LR
  E["You deposit 50.00"]
  E --> U["YOUR books: your asset rises, DEBIT"]
  E --> B["BANK's books: its liability rises, CREDIT"]
  B --> S["Your statement prints CREDIT"]
```

#### Other limits

- **Currencies never net against each other.** `+100 USD` and `-100 JPY` add to zero as bare numbers and mean nothing. Check each currency code separately.
- **Normal side is an expectation, not a law.** A debit total on Owed to customers would mean customers owe *you*. That may be a real situation or a bug, so investigate it.
- **Some accounts are deliberately reversed.** Accountants call an account that exists to reduce another a *contra account*; its normal side is opposite to that of the account it reduces.
- **Other systems may choose credit as positive.** Confirm a system's convention with a known event before importing its numbers.
- **A row-level check constraint cannot enforce the zero sum.** It examines one row, while the rule spans several. Your writing code must enforce it, or you need a different database mechanism.

#### Why not just keep a `balance` column?

If code reads a balance, adds to it in the program and writes it back, two interleaved sessions can cause a **lost update**. Writing `SET balance = balance + 5000` avoids that particular problem, but the column still cannot say *why* it holds its value, or be rebuilt if it is wrong. Keep the lines as the record. A stored total may speed up reading, but it must agree with them.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A coworking space starts with empty books.
>
> 1. The owner puts in 300.00.
> 2. A member prepays 90.00 for three day passes.
> 3. The member uses one pass.
> 4. A 50.00 rent bill arrives, not yet paid.
> 5. The bank pays 0.25 interest, and the statement says "CREDIT 0.25".
>
> Write the signed lines for each event. Then give each account's raw total and verify the balance equation.

> [!check]- Answer & Why
>
| Event | Lines in cents | Why |
| --- | --- | --- |
| 1 | Cash `+30000`, Owner's equity `-30000` | Owner money is not revenue |
| 2 | Cash `+9000`, Passes owed `-9000` | We owe three days of access, so this is not yet earned |
| 3 | Passes owed `+3000`, Pass revenue `-3000` | One third has been delivered |
| 4 | Rent cost `+5000`, Owed to landlord `-5000` | Cost incurred, cash unchanged |
| 5 | Cash `+25`, Interest revenue `-25` | Our cash rose, so we debit it despite the statement's wording |
>
> Raw totals: Cash `+39025`, Rent cost `+5000`, Owner's equity `-30000`, Passes owed `-6000`, Pass revenue `-3000`, Owed to landlord `-5000`, Interest revenue `-25`. They sum to `0`.
>
> Balance equation: $39025 = (6000 + 5000) + 30000 + (3000 + 25) - 5000$.
>
> The passes show that the same method covers an **entitlement** (a right to receive something later). Here it is recorded at its money value as something we owe.

> [!question] Transfer: import a statement  
> Write `our_amount(label, cents)`. It takes a statement line (`"CREDIT"` or `"DEBIT"`, with positive cents) and returns the signed amount for the matching account **in your books**.
>
> Then decide: does the same function work for a company **credit card** statement, where the account in your books is a liability?

> [!check]- Answer & Why
>
> 
>
```python
def our_amount(label, cents):
    if type(cents) is not int or cents <= 0:
        raise ValueError("cents must be a positive integer")
    if label == "CREDIT":
        return cents      # bank's credit is our debit
    if label == "DEBIT":
        return -cents     # bank's debit is our credit
    raise ValueError("unknown label")
```
>
> It also works for the card. The mirror swaps sides whatever the account type.
>
| Card event | Statement says | Your liability | Function returns |
| --- | --- | --- | --- |
| You buy something | DEBIT | rises (credit) | negative |
| You pay the card | CREDIT | falls (debit) | positive |
>
> The function returns only **one line**. You still have to choose the other account: an incoming 50.00 could be a customer's wallet money, revenue or owner money, and the word "CREDIT" cannot tell you which. This also assumes the labels are written from the bank's point of view, so test any export format with a transaction you already understand.

### Retention Anchors

**Decision triggers**

- About to write a sign? First say "this account, of this type, goes up or down".
- Reading someone else's "credit"? Ask **whose books** it comes from.
- Showing a liability, equity or revenue balance? Flip the raw sign.

**Rules that always hold in this convention**

- Debit is `+`, credit is `-`.
- Assets and expenses increase with `+`; liabilities, equity and revenue increase with `-`.
- Every entry sums to zero **within each currency**, in integer minor units.

**Error traps**

- "Debit means money out." A debit to Cash is money coming in.
- "The statement says credit, so I credit Cash." The statement mirrors your books.
- "It sums to zero, so it is correct." A fully reversed entry also sums to zero.
- A balance off by exactly twice an amount is a clue to look for a reversed line or entry.
