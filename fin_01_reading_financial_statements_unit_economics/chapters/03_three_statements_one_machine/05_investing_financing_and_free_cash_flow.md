## Investing, Financing, and Free Cash Flow

### Advance Organizer

**Where you are:** Chapter 3, *Three Statements, One Machine*, Unit 20 of 53.

**What you already have:**

- **Profit to Cash II:** changes in working capital, such as more inventory or more unpaid customer bills, make operating cash differ from profit.
- **The cash-flow statement:** every cash movement is sorted into operating, investing, or financing.
- **The delivery van:** a capitalized purchase takes cash now but reaches the income statement gradually, as depreciation.

**The problem this unit solves:** a company can report a profit *and* a bigger bank balance while its business uses more cash than it produces. You will learn to spot this and name who supplied the difference.

> [!question] Entry Prediction  
> Harbor Roasters, a coffee company, reports these figures for one year ($ thousands):
>
| Item | Amount |
| --- | --- |
| Net profit | 40 |
| Opening cash | 50 |
| Closing cash | 80 |
| Operating cash flow | 30 |
| Equipment and vans bought | (100) |
| New bank loan | 120 |
| Dividends paid | (20) |
>
> Profit is positive and cash rose by 30. **Did the business itself produce spare cash this year?** Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Operations brought in 30, but equipment and vans took 100, leaving the business 70 short.
>
> The bank supplied 120. That covered the 70 shortfall and the 20 dividend, and the remaining 30 raised the cash balance. The higher balance came from a lender, not from selling coffee.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

Harbor's vans and machines are **capital expenditure** (capital spending on long-lasting items). The full 100 leaves the bank now, under investing. The income statement charges only a slice each year as depreciation. That is one reason a profit of 40 can sit beside a large cash drain.

So ask: *after running the business and buying its equipment, what cash is left?* That amount is **free cash flow (FCF)**:

$$
\text{FCF} = \text{Operating cash flow} - \text{Capital spending}
$$

For Harbor, $30 - 100 = -70$.

"Free" means available for lenders, owners, or the cash pile. It does **not** mean every dollar is free of existing promises.

#### Step 2: Money from and to funders

**Debt and share funding flows** are cash movements between the company and its lenders or owners. Two terms first: **principal** is the amount borrowed, and a **buyback** is the company paying cash to take back its own shares (ownership slices).

| Event | Cash | Cash-flow section | Balance sheet | Income statement at that moment |
| --- | --- | --- | --- | --- |
| Borrow | In | Financing | Liability up | Nothing |
| Repay principal | Out | Financing | Liability down | Nothing |
| Sell new shares | In | Financing | Equity up | Nothing |
| Buy back shares | Out | Financing | Equity down | Nothing |
| Pay dividend | Out | Financing | Retained earnings down | Nothing |
| Buy equipment | Out | Investing | Long-term asset up | Nothing yet |

Interest is different from principal. It is an expense, and under US GAAP paying it is an operating cash flow. IFRS has allowed a choice. A newer standard, IFRS 18, required for reporting periods starting from January 2027, puts interest paid in financing for most ordinary companies. Check where interest sits before comparing two companies' FCF.

#### Step 3: The structure

The **self-funding test** asks whether FCF also covers debt repayments, dividends, and buybacks. If it does not, someone or something else must.

```mermaid
flowchart TD
    A["Operating cash flow"] --> C["Free cash flow"]
    B["Capital spending"] -->|subtract| C
    C --> D{"Covers repayments, dividends and buybacks?"}
    D -->|Yes| E["Passes: self-funded, any surplus is spare"]
    D -->|No| F["Fails: there is a shortfall"]
    G["Lenders: new borrowing"] --> F
    H["Owners: new shares"] --> F
    I["Buyers: asset sales"] --> F
    J["Past cash: balance falls"] --> F
```

#### Step 4: The invariant

$$
\text{Self-funding result} = \text{FCF} - (\text{Debt repaid} + \text{Dividends} + \text{Buybacks})
$$

Zero or more passes. Below zero fails. This is a working test for diagnosis, not a measure defined by accounting standards.

The cash roll-forward then forces this to balance, assuming there are no other investing or financing lines:

$$
\text{New borrowing} + \text{New shares} + \text{Asset sales} - \text{Increase in cash} = -\,\text{Self-funding result}
$$

A fall in cash counts as a negative increase, so subtracting it adds a source. For Harbor, the result is $-70 - 20 = -90$, and the sources are $120 - 30 = 90$. It balances.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a fast-growing software company

CloudDesk sells software by subscription (often called SaaS, "software as a service"). Customers pay recurring fees. Figures are in $ millions.

Revenue rose from 100 to 150. Opening cash was 30 and closing cash was 50.

| Cash-flow line | Amount |
| --- | --- |
| Net loss | (20) |
| Add back depreciation | 5 |
| Add back stock-based pay | 12 |
| Increase in accounts receivable | (15) |
| Increase in deferred revenue | 8 |
| **Operating cash flow** | **(10)** |
| Capital spending | (15) |
| New borrowing | 10 |
| Debt repaid | (5) |
| New shares sold | 40 |
| **Change in cash** | **20** |

**1. Read operating cash: $-10$.** *Why:* this shows whether running the business produces cash. Customers paying early (deferred revenue) helped by 8, while unpaid customer bills absorbed 15.

**2. Subtract capital spending: $-10 - 15 = -25$.** *Why:* the company needs its equipment and systems as well as its daily operations.

**3. Run the self-funding test: $-25 - 5 = -30$.** *Why:* the loan repayment also has to be paid. CloudDesk fails.

**4. Name the funders: $10 + 40 - 20 = 30$.** *Why:* lenders and share buyers supplied 50. Of that, 30 covered the shortfall and 20 raised the cash balance. Most of the money came from share buyers.

**5. Diagnose.** Revenue grew $50 / 100 = 50\%$, but each revenue dollar used up about 17 cents of free cash flow ($-25 / 150$). Without the new loan and shares, and with everything else unchanged, closing cash would have been **zero** ($30 - 10 - 15 - 5$).

**6. Look behind the add-back.** Paying staff 12 in shares saved cash, but it shrinks each existing owner's slice. Had the same pay been in cash, FCF would have been about $-37$, ignoring tax effects.

#### Faded practice: a retailer opening stores

Northgate Outfitters reports the following ($ millions). Opening cash was 45 and closing cash was 40.

| Cash-flow line | Amount |
| --- | --- |
| Net profit | 30 |
| Add back depreciation | 20 |
| Increase in inventory | (25) |
| Increase in accounts payable | 10 |
| **Operating cash flow** | **35** |
| Capital spending on new stores | (75) |
| New borrowing | 50 |
| Debt repaid | (5) |
| Dividends | (10) |

> [!question] Your turn  
> Step 1 is done: operating cash flow is 35.
>
> 2. What is free cash flow?
> 3. What is the self-funding result?
> 4. Who or what supplied the shortfall?

> [!check]- Answer & Why  
> **2.** $35 - 75 = -40$. New stores cost more than operations produced.
>
> **3.** $-40 - 5 - 10 = -55$. The repayment and dividend add to what must be paid.
>
> **4.** The lender supplied 50 and the company's earlier cash supplied 5 (the balance fell from 45 to 40). Together that is 55.
>
> **Reading it:** profit is 30 and operating cash is positive, yet the expansion depends on borrowing. So does part of the payout, since FCF cannot cover any of the dividend.

#### Misconception repair

**"Borrowing brought in cash, so the business is strong."** A loan raises cash and a liability by the same amount. It creates no revenue and no profit, and it leaves equity unchanged at that moment. It shows that a lender agreed to lend, on a promise of repayment. That is not cash earned from customers.

**"Negative FCF means the business is failing."** The same FCF can come from very different businesses:

|  | Northgate | Rustline (another retailer) |
| --- | --- | --- |
| Operating cash flow | 35 | (30) |
| Capital spending | 75 | 10 |
| **Free cash flow** | **(40)** | **(40)** |

Northgate's operations produce cash, and it is spending heavily on new stores. Rustline's operations drain cash before it buys anything. Northgate may be investing sensibly, but that depends on whether the new stores later produce enough cash. Rustline needs evidence that its operations can turn around.

**"Net profit is the cash the business generated."** Northgate earned a profit of 30 and had FCF of $-40$. Profit, operating cash, and FCF answer three different questions.

**"Fast growth proves the economics work."** CloudDesk grew 50% while failing the self-funding test. Growth shows that sales are rising. It does not show that those sales will ever leave spare cash.

**"The accounts follow GAAP, so they cannot be steered."** Accounting standards leave room for judgment, and FCF itself is not a GAAP or IFRS measure, so companies may define it differently. Watch for these:

| Move | What flatters the picture | What to check |
| --- | --- | --- |
| Treating a cost as a long-term asset | Profit and operating cash look higher now | FCF, and why capital spending jumped |
| Postponing equipment purchases | This year's FCF rises | Capital spending over several years |
| Publishing an "adjusted" FCF | Chosen cash costs may be left out | Rebuild it from the statement |

The first move has an instructive limit. Spending 10 recorded as an expense gives operating cash of $-10$ and FCF of $-10$. Recorded as an asset, it gives operating cash of 0, capital spending of 10, and FCF of $-10$ again (ignoring tax effects). FCF sees through the label.

The line between judgment and rule-breaking matters. In 2002, WorldCom disclosed that about $3.8 billion of fees for using other firms' networks had been wrongly recorded as capital spending. That violated GAAP. It shows why operating cash should never be read without the investing section.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a new loan is left out of free cash flow even though it puts real cash in the bank.

> [!check]- Answer & Why  
> FCF measures the cash left after operations and capital spending. A loan comes from a funder and creates a duty to repay, so it is a way of *covering* a shortfall. Counting it inside FCF would hide the very shortfall you are trying to find.

> [!question] Apply it to a new company  
> Vista Fitness, a gym chain, says: "Profitable, paying dividends, and cash is up." Opening cash was 10 and closing cash was 14 ($ millions).
>
| Cash-flow line | Amount |
| --- | --- |
| Net profit | 25 |
| Remove gain on sale of a building | (12) |
| Add back depreciation | 6 |
| Increase in accounts receivable | (4) |
| **Operating cash flow** | **15** |
| Capital spending | (35) |
| Cash from selling the building | 30 |
| New borrowing | 20 |
| Debt repaid | (8) |
| Dividends | (18) |
>
> Find FCF and the self-funding result, name the funders, and judge the company's claim. State one thing you would investigate next.

> [!check]- Answer & Why  
> **FCF:** $15 - 35 = -20$.
>
> **Self-funding result:** $-20 - 8 - 18 = -46$. It fails.
>
> **Funders:** the building buyer supplied 30 and the lender 20. Of that 50, 46 covered the shortfall and 4 raised cash.
>
> **Judgment:** each part of the claim is true, but together they mislead. Profit includes a 12 gain from the building. The dividend was not covered by FCF. The same building cannot be sold again, and without that 30 the company would have needed another 16 just to avoid running out of cash ($14 - 30 = -16$), other things unchanged.
>
> **Investigate next:** whether the 35 of capital spending replaces worn equipment or opens new gyms, and when the debt falls due. Replacement spending is likely to recur just to stay in business. Spending on new gyms is worth it only if they later produce cash.

### Retention Anchors

**Core primitives**

- **Free cash flow** = operating cash flow − capital spending.
- **Funding flows** = borrowing, repayment, share sales, buybacks, and dividends.
- **Self-funding test:** does FCF cover repayments, dividends, and buybacks?

**Causal edges**

- Capital purchase → cash leaves now → expense arrives gradually as depreciation.
- New loan → cash and liability rise → no revenue or profit.
- Shortfall → new debt, new shares, asset sales, or a lower cash balance.

**Boundary conditions**

- Negative FCF is a question, not a verdict. Check operating cash, what the spending bought, and whether funding can continue.
- Positive FCF does not prove health. Postponed equipment purchases can produce it.
- One year can mislead, so compare several.
- Check how FCF was defined, where interest was classified, and how much pay was given in shares.
