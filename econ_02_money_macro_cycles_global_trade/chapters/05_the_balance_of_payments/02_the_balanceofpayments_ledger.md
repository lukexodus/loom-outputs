## The Balance-of-Payments Ledger

### Advance Organizer

In the last unit, Australia ran long deficits without a crisis, while pre-2010 Greece ran large ones and then lost its lenders. To compare cases like these, you need to know what was recorded, and what paid for it.

**Goal:** book any cross-border transaction into a ledger and show why the entries offset.

**You already have:** the idea from *Two Sides of Every Claim* that one party's financial asset is another party's liability.

**Use this procedure when** something of value passes between a **resident** and a **non-resident**. A resident is a person or business whose main economic base is in the country, whatever their passport.

The **balance of payments** is the record of all such transactions over a period, so it measures flows. It has two main accounts:

| Account | What it records | Everyday question |
| --- | --- | --- |
| **Current account** | Goods, services, income, and gifts | What did we sell, buy, earn, pay, or give? |
| **Financial account** | Changes in assets held abroad and in liabilities to foreigners | Who now owns or owes what? |

The current account has four parts:

- **Goods:** physical items, such as bananas or machines.
- **Services:** work sold across borders, such as call-center support.
- **Primary income:** pay for work or for the use of money, such as wages, interest, and **dividends** (profits paid to owners).
- **Secondary income:** transfers with nothing given in return, such as **remittances** (money sent home by people living abroad).

The first two together make the trade balance you already know.

> [!question] Entry Prediction  
> A foreign company pays 100 million pesos to buy a local factory. A news report says, "The country just earned 100 million from abroad, the same as exporting 100 million of bananas." What is wrong with this, if anything?

> [!check]- Answer & Why  
> The money did arrive, but it was not earned in the way export money is. The country gave up **ownership** of a factory, and future profits from it now belong to a foreigner. This goes in the financial account. A banana sale goes in the current account and leaves no one with a continuing claim on the country.

### Conceptual Why + Worked Example

#### Why the entries offset

Every transaction has two sides of equal value. Something is delivered, and something is given for it. **Double-entry balance of payments** means writing down both.

One sign rule covers every entry, from the home country's point of view:

- **Plus (credit):** residents **gave** something: goods, services, an asset, or an IOU.
- **Minus (debit):** residents **got** something: goods, services, an asset, or relief from a debt.

So an exporter who is paid books a **minus** for the money. That looks odd at first. The reason is that a bank deposit abroad is an asset, and the exporter has just acquired one.

#### The procedure

```mermaid
flowchart TD
    T["Resident deals with non-resident"] --> S["Split into two legs of equal value"]
    S --> Q{"What is each leg?"}
    Q -->|"Goods, services, income, gift"| CA["Current account"]
    Q -->|"Deposit, loan, bond, share, ownership"| FA["Financial account"]
    CA --> G["Resident gave: plus. Resident got: minus"]
    FA --> G
    G --> Z["The two legs sum to zero"]
```

#### Worked example: one year in an invented economy

All amounts are in millions of pesos. To keep things simple, every payment moves through residents' bank deposits abroad.

| # | Transaction | Current account | Financial account | Why |
| --- | --- | --- | --- | --- |
| 1 | Export bananas | +80 | −80 | Gave goods, got a deposit |
| 2 | Import machinery | −150 | +150 | Got goods, gave up a deposit |
| 3 | Sell call-center services | +30 | −30 | Gave a service, got a deposit |
| 4 | A nurse who has lived abroad for years sends money to family | +40 | −40 | Got a deposit and gave nothing, so the transfer line is the matching entry |
| 5 | Foreigner buys a local factory | none | +100 and −100 | Gave ownership, got a deposit |
| 6 | Pay interest to foreign lenders | −10 | +10 | Got the use of their money, gave up a deposit |

#### Add each column

$$
\text{Current account} = 80 - 150 + 30 + 40 - 10 = -10
$$

$$
\text{Financial account} = -80 + 150 - 30 - 40 + 100 - 100 + 10 = +10
$$

$$
\text{Current account} + \text{Financial account} = 0
$$

(This unit sets aside a small third account and measurement errors. Both appear under Boundary Conditions.)

#### Read the result

**The trade balance is not the current account.** Trade is $80 + 30 - 150 = -40$. Remittances add 40 and interest subtracts 10, leaving only $-10$. The Philippines shows a similar pattern: money from Filipinos living abroad offsets a large part of a wide goods trade gap.

**The factory sale did not shrink the current account deficit.** Both of its legs are in the financial account. Counting it as export earnings would turn a deficit of 10 into a false surplus of 90.

**What covered the deficit?** Foreigners' ownership in the country rose by 100. Residents' deposits abroad rose by 90. Foreigners' claims therefore grew by 10 more than residents' claims did, which matches the deficit.

**A trade deficit is not money thrown away.** The country received machinery for its payment. Whether that is wise depends on what the machinery earns and how the gap is financed.

### Faded Example

Same rules, new year, amounts in millions of pesos. Fill in each **?**.

> [!question] Complete the ledger
>
| # | Transaction | Current account | Financial account |
| --- | --- | --- | --- |
| A | Export garments, 60 | +60 | −60 |
| B | Import oil, 90 | ? | ? |
| C | Government sells 50 of **bonds** (tradable IOUs) to foreigners | none | +50 and ? |
| D | Pay dividends of 5 to foreign owners | ? | ? |
| E | Workers living abroad send home 25 | ? | ? |
>
> Then find the trade balance, the current account, and the financial account.

> [!check]- Answer & Why
>
| # | Current account | Financial account | Why |
| --- | --- | --- | --- |
| B | −90 | +90 | Got oil, gave up a deposit |
| C | none | +50 and **−50** | Gave an IOU, got a deposit |
| D | −5 | +5 | Paid for the use of foreign owners' funds |
| E | +25 | −25 | Transfer entry matches the deposit received |
>
> Trade balance: $60 - 90 = -30$.
>
> Current account: $60 - 90 - 5 + 25 = -10$.
>
> Financial account: $-60 + 90 + 50 - 50 + 5 - 25 = +10$.
>
> They sum to zero. The bond sale raised cash but did not improve the current account, because borrowing is not earning.

### Boundary Conditions & Failure Modes

#### "It balances" does not mean "it is safe"

The ledger records what **did** happen. It does not promise that lenders will keep lending on the same terms.

Greece's current account deficit was roughly 15% of GDP in 2008. In 2010, private lenders would no longer finance the government on affordable terms. Emergency loans came from European governments and the International Monetary Fund (IMF), an institution that lends to countries in payment trouble. The deficit still had to shrink sharply. Much of that happened through lower spending and imports, during a deep recession with unemployment above 25%.

The ledger balanced before, during, and after. The crisis was in **how** it was made to balance.

#### Where the simple procedure needs care

| Situation | What happens |
| --- | --- |
| Food is donated from abroad | Goods got (−) and a transfer (+). Both legs are in the current account, so "one leg in each account" is not a rule. |
| A local bank lends to a local business | No entry, because both parties are residents. |
| A local bank lends to a foreign business | The bank gains a loan (−) and owes a new deposit (+). The lending creates the deposit, so no earlier saver's money had to be handed over. |
| Published totals do not sum to zero | Data come from different sources and miss things. The gap is reported as **net errors and omissions**. |
| Debt forgiveness and some one-off transfers | These go in a small **capital account**, which this unit otherwise sets to zero. |

#### Check the sign convention of any published table

IMF-standard statistics, including those of the Bangko Sentral ng Pilipinas, sign the financial account differently. They report assets acquired **minus** liabilities taken on. A net inflow of funds therefore appears as a **negative** number, and, apart from the small items above, the financial account **equals** the current account instead of offsetting it. The economics is identical.

#### A country is not one household

A current account deficit combines the dealings of households, firms, banks, and government. It is not the same as a government budget deficit, and much foreign borrowing may be private. Ask **who** owes the money and what they can use to repay it.

### Exit Check (Unassisted Problem & Transfer)

Use this unit's sign convention.

> [!question] Unassisted problem  
> Amounts are in millions of pesos, and payments move through residents' deposits abroad.
>
> 1. Export goods: 200
> 2. Import goods: 290
> 3. Sell services: 50
> 4. Receive remittances: 40
> 5. Pay interest to foreign lenders: 20
> 6. A local firm borrows 70 from a foreign bank
> 7. A resident buys 15 of foreign company shares
>
> Find the trade balance, current account, and financial account. Then explain how residents' claims and foreigners' claims changed.

> [!check]- Answer & Why  
> **Trade balance:** $200 + 50 - 290 = -40$.
>
> **Current account:** $-40 + 40 - 20 = -20$.
>
> **Financial account:** the settlement legs for items 1 to 5 are $-200 + 290 - 50 - 40 + 20 = +20$. The loan is $+70 - 70 = 0$. The share purchase is $-15 + 15 = 0$. The total is $+20$.
>
> **Claims:** deposits abroad changed by $200 - 290 + 50 + 40 - 20 + 70 - 15 = +35$. Adding 15 of shares, residents' assets abroad rose by 50. Liabilities to foreigners rose by 70. The difference of 20 matches the current account deficit.

> [!question] Transfer: a minister's claim  
> Last year a country spent 500 more on imports than it earned, after its government sold 500 of bonds to a foreign fund and spent the money. A minister says: "That 500 was as good as export earnings. And since the balance of payments always balances, we cannot have a crisis."
>
> This year the fund will not lend again, no other private lender appears, and the country has no spare assets abroad.
>
> (a) Book last year's events. (b) Evaluate both claims. (c) What can happen this year?

> [!check]- Answer & Why  
> **(a)** The bond sale is financial account $+500$ (IOU given) and $-500$ (deposit got). The extra imports are current account $-500$ and financial account $+500$ (deposit used up). Totals: current account $-500$, financial account $+500$.
>
> **(b)** The first claim is false. Bonds leave a debt that carries interest and must be repaid, while export earnings leave no such debt. The second claim confuses an accounting identity with the ability to keep financing a deficit.
>
> **(c)** With nothing to borrow or sell, the country can no longer pay for that deficit. Imports must fall or exports and other receipts must rise. Imports usually can fall faster, often through lower spending and recession. An emergency official loan could make the adjustment more gradual. Interest and repayments still due add to the pressure, and failing to pay them would be default. The ledger would balance in every one of these outcomes.

### Retention Anchors

**Decision triggers**

- "Who is resident?" comes first.
- "What was given, and what was got?" identifies the two legs.
- "Is this earning, or a change in who owns or owes?" picks the account.

**Invariants**

- Give is plus, get is minus.
- Every transaction's two legs sum to zero.
- In this unit's convention, a current account deficit is matched by an equal financial account surplus.

**Error traps**

| Trap | Correction |
| --- | --- |
| Foreign investment counts as export earnings | It is a financial account entry that creates a foreign claim |
| Trade balance equals current account | Income and transfers also count |
| A deficit is automatically a loss | Look at what was received and what it can earn |
| A balanced ledger rules out crisis | Lost financing can force a painful adjustment |
| A negative financial account always means money left | Check the sign convention first |
