## Chart of Accounts: Whose Value Is It?

### Advance Organizer

SpinCard runs its own laundromats. Customers load money into an app **wallet** (a prepaid balance) and spend it on washes.

The founder sees USD 130 in the company bank account and takes all of it as profit. The next morning customers still have USD 29 in their wallets, expecting washes that SpinCard can no longer afford to run. No code crashed. The books never said **whose** money was in the bank.

You already know how to keep an append-only history. This unit decides which named buckets that history uses.

- **Debit and credit (refresher):** they are the two sides of an account, not "bad" and "good", and in the signed convention a debit is positive and a credit is negative.
- **Derived balance (refresher):** a balance is calculated from the append-only history instead of being overwritten in place.

**Scope for this unit:** the caller is already logged in and authorised, everything is in USD, amounts are stored as integer cents, and card money reaches the bank instantly. Real payment providers add delays, and later units deal with them.

> [!question] Entry Prediction  
> Ana loads USD 20 into her SpinCard wallet by card, and SpinCard's bank account rises by 20.
>
> 1. Is SpinCard now USD 20 richer?
> 2. In SpinCard's books, is Ana's wallet something SpinCard **has**, something it **owes**, or something it **earned**?

> [!check]- Answer & Why
>
> 1. **No.** SpinCard holds 20 more, and it also owes Ana 20 more in washes.
> 2. **Something it owes.** Ana has handed over money and received nothing yet. SpinCard earns it only when it delivers a wash.
>
> If you answered "has", you were probably picturing the cash. The cash and Ana's claim on SpinCard are two different things, and each needs its own place in the books.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete events

A **stake** is one party's interest in the value: what SpinCard holds, what Ana is owed, what the owners put in. An **account** is a named bucket that collects the changes to one stake.

| # | What happens | Buckets that change (USD) |
| --- | --- | --- |
| 1 | Owners put in 100 to start | Bank cash +100, Owners' capital +100 |
| 2 | Ana loads 20 | Bank cash +20, Ana's wallet +20 |
| 3 | Ben loads 10 | Bank cash +10, Ben's wallet +10 |
| 4 | Ana runs a wash costing 6 | Ana's wallet −6, Wash revenue +6 |
| 5 | SpinCard gives Ben a 5 welcome bonus | Ben's wallet +5, Promo expense +5 |

Here "+" means the bucket grows, whichever side that turns out to be.

Look at event 4. No cash moves. SpinCard owes Ana less because it has delivered a wash, so the amount now counts as earned.

Look at event 5. No cash moves either, yet SpinCard now owes Ben more. Giving away that promise uses up part of the owners' stake, so it is an expense.

#### Step 2: The picture

After events 1 to 4, one pan holds **What we hold: cash**. The other holds **Owed: Ana's wallet**, **Owed: Ben's wallet**, **Owners' stake** and **Earned: wash revenue**. The beam is level: 130 = 14 + 10 + 100 + 6.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![A level two-pan balance. The left pan carries the platform's cash. The right pan carries containers for Ana's wallet, Ben's wallet, the owners' stake and wash revenue.](Attachments/ch02_it02_v1.jpg)
*One pile of cash on the left; on the right, the separate reasons it is there.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

The scale has a limit as a model. A level beam shows only that the two sides are **equal**, not that either side is **true**. You will see this matter below.

#### Step 3: The abstract rule

A **chart of accounts** is the complete list of accounts your ledger is allowed to use, each with exactly one **type**. **Account type assignment** means choosing that type according to what the stake is from **the platform's** point of view.

The five types obey the balance equation:

$$
\text{Assets} = \text{Liabilities} + \text{Equity} + \text{Revenue} - \text{Expenses}
$$

Add Expenses to both sides so that nothing is subtracted:

$$
\text{Assets} + \text{Expenses} = \text{Liabilities} + \text{Equity} + \text{Revenue}
$$

This explains the sides. Types on the **left** of the equation increase with a **debit**. Types on the **right** increase with a **credit**.

```mermaid
flowchart TD
    S["Pick ONE stake"] --> Q1{"Do we hold it, or is it owed to us?"}
    Q1 -- yes --> A["ASSET: debit increases"]
    Q1 -- no --> Q2{"Do we owe money or service to someone for it?"}
    Q2 -- yes --> L["LIABILITY: credit increases"]
    Q2 -- no --> Q3{"Is it the owners' own contribution?"}
    Q3 -- yes --> E["EQUITY: credit increases"]
    Q3 -- no --> Q4{"Did we earn it, or use it up?"}
    Q4 -- earned --> R["REVENUE: credit increases"]
    Q4 -- used up --> X["EXPENSE: debit increases"]
```

#### Worked example: SpinCard's chart

| Account | Reasoning | Type | Increases on |
| --- | --- | --- | --- |
| Bank cash | SpinCard holds it | Asset | Debit |
| Ana's wallet | SpinCard owes Ana washes | Liability | Credit |
| Ben's wallet | SpinCard owes Ben washes | Liability | Credit |
| Owners' capital | The owners contributed it | Equity | Credit |
| Wash revenue | Earned by delivering washes | Revenue | Credit |
| Promo expense | Given away to win customers | Expense | Debit |

The third idea to name is **user wallet as platform liability**: a customer's prepaid balance is an obligation of the platform, with one liability account for each customer.

Now check both sides after every event. Liabilities is the total of the two wallets.

| After event | Assets | Liabilities | Equity | Revenue | Expenses | Right side of first equation |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 0 | 100 | 0 | 0 | 100 |
| 2 | 120 | 20 | 100 | 0 | 0 | 120 |
| 3 | 130 | 30 | 100 | 0 | 0 | 130 |
| 4 | 130 | 24 | 100 | 6 | 0 | 130 |
| 5 | 130 | 29 | 100 | 6 | 5 | 130 |

The founder's mistake is now visible. The owners' residual share is 100 + 6 − 5 = **101**, not 130. The other 29 backs promises to customers.

The same chart as code, with each balance written as a positive number on its account's own increasing side:

```python
INCREASES_ON = {"asset": "debit", "expense": "debit",
                "liability": "credit", "equity": "credit", "revenue": "credit"}

# Account code -> type. The type is fixed when the account is opened.
CHART = {
    "bank_cash:USD": "asset",
    "wallet:ana:USD": "liability",
    "wallet:ben:USD": "liability",
    "owner_capital:USD": "equity",
    "wash_revenue:USD": "revenue",
    "promo_expense:USD": "expense",
}

def both_sides(balances):            # one currency only, integer cents
    debit_types = credit_types = 0
    for code, cents in balances.items():
        kind = CHART[code]           # unknown account -> KeyError, on purpose
        if INCREASES_ON[kind] == "debit":
            debit_types += cents
        else:
            credit_types += cents
    return debit_types, credit_types

print(both_sides({
    "bank_cash:USD": 13000, "wallet:ana:USD": 1400, "wallet:ben:USD": 1500,
    "owner_capital:USD": 10000, "wash_revenue:USD": 600,
    "promo_expense:USD": 500,
}))                                  # (13500, 13500)
```

#### Faded example: your turn

> [!question] Fill the blanks  
> Two more events happen after event 5:
>
> - **6.** Ben pays a USD 4 refundable locker deposit.
> - **7.** SpinCard pays a USD 8 electricity bill from the bank.
>
| New account | Type | Increases on | What happens to bank cash? |
| --- | --- | --- | --- |
| Ben's locker deposit | ___ | ___ | ___ |
| Electricity expense | ___ | ___ | ___ |
>
> Then recompute both sides of the rearranged equation.

> [!check]- Answer & Why
>
| New account | Type | Increases on | Bank cash |
| --- | --- | --- | --- |
| Ben's locker deposit | Liability | Credit | +4 (debit) |
| Electricity expense | Expense | Debit | −8 (credit) |
>
> The deposit is a liability because SpinCard must give it back. Holding the cash does not make it SpinCard's. Electricity has been used up, so it is an expense.
>
> Bank cash is 130 + 4 − 8 = 126. The left side is 126 + 5 + 8 = **139**. The right side is liabilities (29 + 4 = 33) + 100 + 6 = **139**.

### First-Principles Mechanism & Misconceptions

#### Why a wallet is a liability

A liability is an obligation to pay money **or deliver something**. When Ana loads 20, SpinCard takes on that obligation. This holds even if the credit cannot be withdrawn as cash, because SpinCard still owes washes.

#### Misconception 1: "A customer's wallet balance is the platform's asset"

**Predict:** type Ana's wallet as an asset, then record her USD 20 top-up. What do the books say?

**Refute:** there are two ways to try it, and both fail.

| Attempt | Bank cash | Ana's "asset" wallet | Result |
| --- | --- | --- | --- |
| Both grow | +20 | +20 | Assets rise by 40 with nothing on the other side, so the equation breaks |
| Force it to balance | +20 | −20 | Total assets are unchanged, so the books say SpinCard gained nothing to hold, although 20 arrived |

**Repair:** bank cash is SpinCard's asset (+20), and Ana's wallet is SpinCard's liability (+20). The confusion comes from switching viewpoints: in **Ana's** personal books the wallet is her asset. A chart of accounts is always written from one owner's point of view, here the platform's.

#### Misconception 2: "One account per user is all a ledger needs"

**Predict:** keep only Ana's and Ben's accounts. Can you explain the USD 130 in the bank?

**Refute:** the wallets total 29. The remaining 101 could be capital, earnings or stolen money, and this design cannot tell you which. When Ana pays for a wash, the 6 leaves her account and arrives nowhere. There is also no cash account to compare with the bank's statement.

**Repair:** the platform needs its own accounts (cash, capital, revenue, expense). One user may also need **several** accounts, one for each stake that follows different rules:

- `wallet:ben:USD` for money he can spend on washes.
- `locker_deposit:ben:USD` for money that must be returned and should not be spendable on washes.
- `wallet:ben:EUR` if he also holds euros, because cents of different currencies are never added together.

#### What a chart of accounts does not protect you from

Correct types give you a vocabulary for detecting failures. They do not prevent them.

| Failure | What happens | Does the equation still hold? | What exposes or remains |
| --- | --- | --- | --- |
| Double-spend under READ COMMITTED | Ana has 14; two sessions both see it and each records a 14 wash | **Yes** | Her wallet ends 14 on the debit side: report the violation |
| Same top-up webhook delivered twice | Cash and Ana's wallet each rise twice | **Yes** | Ledger cash says 150, the bank says 130 |
| Crash after commit, before telling the washer | Books show a paid wash; no machine starts | **Yes** | The chart cannot see it; this is the dual-write problem |
| Currency conversion with rounding | Independently rounded amounts can drift | Check each currency separately | Separate accounts per currency; handling the leftover comes later |

Comparing your records with an outside party's records is called **reconciliation**. Later units automate it, including against the settlement files that providers send to list what they actually paid.

#### Boundary conditions

- **A wallet on the debit side** means the customer owes you, or something is broken. Do not hide it by flipping the account's type.
- **Account type is fixed.** Editing it later silently changes what all the old history means.
- **Expired or never-used credit** does not automatically become revenue. That depends on law and accounting policy.
- **Some custodial arrangements**, where you hold money strictly on another's behalf, may be accounted for differently. Ask an accountant; do not decide it in code.

#### Earlier traps that still apply

| Tempting claim | Why it fails |
| --- | --- |
| "A mutable `balance` column is safe" | It destroys history and invites lost updates |
| "Floating-point is fine for money" | Binary fractions only approximate many decimal amounts; use integer minor units or exact decimals |
| "One two-phase commit can cover us and the card provider" | Two-phase commit means all participants promise to commit, then commit together. External payment APIs generally do not let your database enrol them in that protocol |

### Contrasting Cases

The word "deposit" alone does not determine a type. Direction does.

|  | Example A: Ben's locker deposit | Example B: deposit SpinCard pays its landlord | Non-example: "washes run today" |
| --- | --- | --- | --- |
| What is it? | Money we must return | Money we should get back | A count of activity |
| Whose claim? | Ben's claim on us | Our claim on the landlord | Nobody's |
| Type | Liability | Asset | Not an account |
| Increases on | Credit | Debit | Not applicable |

The counter is useful on a dashboard, but it represents no value held, owed, contributed, earned or used up. It does not belong in the chart.

A second contrast: Ben's **bonus** credit and his **paid** credit are both liabilities. If they follow different rules, such as only paid credit being withdrawable, give them separate accounts. The type is the same, but the stake differs.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Starting from the balance equation, explain why a customer wallet increases with a credit.

> [!check]- Answer & Why  
> The wallet is something the platform owes, so it is a liability. In Assets + Expenses = Liabilities + Equity + Revenue, liabilities sit on the right. Right-side types increase with a credit, while assets such as the matching cash increase with a debit.

> [!question] 2. Discrimination  
> Which of these are liabilities of the platform?  
> (a) Unused prepaid credit  
> (b) A security deposit the platform paid to its landlord  
> (c) Unspent bonus credit the platform gave a customer  
> (d) The price of a wash already delivered and paid from a wallet

> [!check]- Answer & Why  
> **(a) and (c).** In both, the platform still owes something. A bonus creates an obligation even though no cash came in.  
> (b) is an asset, because the money is owed **to** the platform.  
> (d) is revenue, because the obligation was fulfilled.

> [!question] 3. Novel transfer  
> A co-working company has these events, in USD:
>
> - Founders put in 500.
> - Member Kai prepays 80 of room credit.
> - Kai pays a 30 refundable key deposit.
> - The company pays its landlord a 200 refundable security deposit.
> - Kai uses 25 of room time.
>
> Write the chart of accounts with types and increasing sides. Then give the final balances and check the equation.

> [!check]- Answer & Why
>
| Account | Type | Increases on | Final balance |
| --- | --- | --- | --- |
| Bank cash | Asset | Debit | 410 |
| Landlord deposit | Asset | Debit | 200 |
| Kai's room credit | Liability | Credit | 55 |
| Kai's key deposit | Liability | Credit | 30 |
| Founders' capital | Equity | Credit | 500 |
| Room revenue | Revenue | Credit | 25 |
>
> Assets are 410 + 200 = **610**. There are no expenses. Liabilities (85) + equity (500) + revenue (25) = **610**.
>
> Paying the landlord deposit is not an expense: the company exchanged one asset (cash) for another (a claim on the landlord). Kai needs two accounts because credit and key deposit follow different rules.

> [!question] 4. Spiral link  
> (a) Using debit positive and credit negative, what does Kai's room-credit account sum to in cents, and what should his screen show?  
> (b) The 80 top-up webhook arrives twice and both are recorded. Will the balance equation catch it?

> [!check]- Answer & Why  
> (a) The prepayment is −8000 and the usage is +2500, so the sum is **−5500**. His screen shows **55.00**, with the sign flipped because a liability normally has a credit balance. A negative stored number here does not mean Kai is in debt.
>
> (b) **No.** Cash and Kai's credit both rise by another 80, so both sides stay equal. Comparing ledger cash with the bank's record reveals the extra 80. Stopping the duplicate in the first place needs a separate safeguard.

### Retention Anchors

**Primitives**

- **Chart of accounts:** the allowed list of accounts, each with one fixed type.
- **Account type assignment:** classify each stake from the platform's point of view.
- **User wallet:** a platform liability, one account per customer and currency.

**Causal edges**

- Platform holds it, or is owed it → asset → debit increases.
- Platform owes money or service → liability → credit increases.
- Delivering the service → liability falls → revenue rises.
- Equation side → increasing side.

**Refuted**

- "Wallet money is our asset." The **cash** is an asset; the **wallet** is what we owe.
- "One account per user is enough." The platform needs its own accounts, and a user can hold several stakes.
- "Balanced means correct." Double-spends and duplicates can balance perfectly.

**Next:** how to record each event so that all the accounts it affects change together.
