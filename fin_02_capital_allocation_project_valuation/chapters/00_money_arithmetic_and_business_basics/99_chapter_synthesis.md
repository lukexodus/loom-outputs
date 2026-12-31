## Chapter 0 Synthesis: Money Arithmetic and Business Basics

The chapter follows one chain: **changes drive sales, sales and costs drive profit, timing turns profit into cash, and claims decide who gets that cash.** When the future is uncertain, run the whole chain once per scenario, then weight the results.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Percent changes become multipliers"] --> G["Compound over n periods"]
    M --> REV["Revenue"]
    G --> REV
    REV --> OP["Operating profit"]
    COST["Running costs paid in cash"] -->|reduce| OP
    COST -->|reduce| CASH
    DEP["Depreciation"] -->|reduces| OP
    OP --> AT["After-tax operating profit"]
    AT --> CASH["Cash available on the due date"]
    DEP -->|added back, not a payment| CASH
    ASSET["Buying long-lived assets"] -->|reduces| CASH
    REC["Increase in what customers owe"] -->|reduces| CASH
    OPEN["Opening cash"] --> CASH
    CASH --> LEND["Lender is paid up to the promise"]
    LEND --> OWN["Owners get any remainder"]
    LEND --> WT["Weight each scenario's result"]
    OWN --> WT
    SHEET["Spreadsheet with linked inputs"] -.->|calculates| REV
    SHEET -.->|calculates| CASH
    SHEET -.->|calculates| LEND
```

The arrow from running costs to cash is a reminder that costs matter twice only in the sense that they appear in both views. When you calculate cash from after-tax operating profit, those costs are **already deducted**, so don't subtract them again.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Multiply multipliers **B:** Add percentages | Changes happen one after another | Amounts are parts of the same base | Treating −50% then +50% as break-even |
| **A:** Compound annual rate **B:** Simple average of yearly rates | You need the steady rate linking start to end | You only want to describe a typical yearly figure | Projecting with the simple average and missing the actual end value |
| **A:** Operating profit **B:** Margin | You ask how much is left | You ask what share of revenue is left | Calling a bigger profit "better margins" |
| **A:** Profit **B:** Cash | You ask how operations performed in the period | You ask whether a bill can be paid on its date | Assuming a profitable firm can always pay |
| **A:** Depreciation **B:** Asset purchase | You are measuring profit and tax | You are tracking money leaving | Counting both as cash payments |
| **A:** Running costs **B:** Funding payments | The cost comes from operating the business | Money goes to lenders or owners | Putting loan repayment into operating profit |
| **A:** Debt **B:** Equity | A fixed amount is promised and paid first | The claim is on what remains | Treating an owner forecast as a promise |
| **A:** Most likely case **B:** Weighted average | You ask which single outcome has the biggest weight | You ask for the balance point of all outcomes | Ignoring small but severe scenarios |
| **A:** `MIN` **B:** `MAX` | There is a ceiling | There is a floor | Owners showing a negative payout |
| **A:** `B2` **B:** `$B$2` | The reference should move when copied | It must stay on one input | Later rows silently pointing at blank cells |

### Interleaved Practice Set

Before calculating, decide which tool each question needs.

> [!question] Problem 1: "Sales are up!"  
> Last year a supplier had revenue of 800,000 and operating costs of 680,000. This year units sold rose 10%, the price per unit fell 5%, and total operating costs rose 6%.
>
> Did the business improve? Compare revenue, operating profit and margin.

> [!check]- Answer & Why
>
|  | Last year | This year |
| --- | --- | --- |
| Revenue | 800,000 | 800,000 × 1.10 × 0.95 = **836,000** |
| Operating costs | 680,000 | 680,000 × 1.06 = **720,800** |
| Operating profit | 120,000 | **115,200** |
| Margin | 15.0% | about **13.8%** |
>
> Revenue rose 4.5%, but operating profit fell 4% and margin fell by about 1.2 percentage points. Costs grew faster than revenue.
>
> **Watch for:** +10% and −5% do not make +5%. The multipliers give +4.5%.

> [!question] Problem 2: The forecast that collapses  
> Revenue is 500,000 in year 0 and is forecast to reach 665,500 in year 3.
>
> 1. What is the annualized growth rate?
> 2. A sheet has 500,000 in `B1`, the rate in `B2`, blank rows 3 and 4, and years 1 to 3 in `A5:A7`. `B5` contains `=B1*(1+B2)^A5` and is copied down to `B7`. What happens, and how do you fix it?

> [!check]- Answer & Why  
> **Rate:** $(665{,}500 / 500{,}000)^{1/3} - 1 = 1.331^{1/3} - 1 = 10\%$. Dividing the total 33.1% growth by 3 gives about 11.0%, which overshoots when compounded.
>
> **Sheet:** The input references move down with each copy.
>
> - `B5` shows 550,000, which is correct.
> - `B6` becomes `=B2*(1+B3)^A6` and shows 0.1.
> - `B7` becomes `=B3*(1+B4)^A7` and shows 0.
>
> **Fix:** `=$B$1*(1+$B$2)^A5`. The results become 550,000, 605,000 and 665,500. Neither wrong row raises an error message, so inspect the last row.

> [!question] Problem 3: Profitable, so the loan is safe?  
> A firm starts the year with 70,000 in cash. It records 400,000 of sales but collects only 340,000. It pays 250,000 of running costs and buys equipment for 90,000 in cash. Depreciation is 30,000. Tax is 25% of operating profit and is paid during the year. A 50,000 loan repayment is due at year-end, after all the other payments. Ignore interest.
>
> What is after-tax operating profit? What do the lender and owners get?

> [!check]- Answer & Why  
> **Profit:** 400,000 − 250,000 − 30,000 = 120,000. After tax: 120,000 × 0.75 = **90,000**.
>
> **Cash:** 70,000 + 340,000 − 250,000 − 30,000 tax − 90,000 equipment = **40,000**.
>
> **Claims:** The lender gets 40,000 and is **10,000 short**. Owners get 0.
>
> **Why:** Customers still owe 60,000, and the equipment took 90,000 of cash while only 30,000 reached profit this year. Profit of 90,000 does not pay a bill when the cash is 40,000.

> [!question] Problem 4: Average first, or split first?  
> Year-end cash will be 40,000 (25% weight), 100,000 (50%) or 180,000 (25%). A lender is owed 80,000.
>
> Find the weighted average payment to the lender and to the owners.

> [!check]- Answer & Why
>
| Scenario | Weight | Cash | Lender | Owners |
| --- | --- | --- | --- | --- |
| Weak | 25% | 40,000 | 40,000 | 0 |
| Base | 50% | 100,000 | 80,000 | 20,000 |
| Strong | 25% | 180,000 | 80,000 | 100,000 |
| **Weighted** | 100% | **105,000** | **70,000** | **35,000** |
>
> In a sheet, the lender formula is `MIN(cash, owed)` and the owner formula is `MAX(cash - owed, 0)`.
>
> Averaging cash first would give the lender 80,000 and owners 25,000. That hides the weak case, where the promise is broken. Apply the payment rule in each scenario, then average.

### Novel Transfer Challenge

> [!question] The ice plant near the fishing port  
> An ice plant has 250,000 in cash and spends 200,000 of it on a new freezer at the start of the year. Depreciation on the freezer is 40,000 a year.
>
> - Normal-season revenue is 500,000. A good season (30% weight) is 20% higher. A normal season has 50% weight. A stormy season (20% weight) is 30% lower.
> - Running costs, excluding depreciation, are 300,000 in every season and are paid in cash.
> - At year-end, customers still owe 10% of the year's revenue.
> - Tax is 25% of operating profit, is zero if there is a loss, and is paid during the year.
> - A lender is owed 120,000 at year-end. Ignore interest.
>
> A partner says: "Weighted average revenue is exactly 500,000, the same as a normal season. So just model the normal season. The lender gets paid in full."
>
> Is the partner right? Show what the lender and owners can expect.

> [!check]- Answer & Why  
> The revenue claim is right: $0.30 \times 1.20 + 0.50 \times 1.00 + 0.20 \times 0.70 = 1.00$. The conclusion is wrong.
>
|  | Good | Normal | Stormy |
| --- | --- | --- | --- |
| Weight | 30% | 50% | 20% |
| Revenue | 600,000 | 500,000 | 350,000 |
| Operating profit | 260,000 | 160,000 | 10,000 |
| Tax | 65,000 | 40,000 | 2,500 |
| Cash collected (90%) | 540,000 | 450,000 | 315,000 |
| **Year-end cash** | **225,000** | **160,000** | **62,500** |
| Lender receives | 120,000 | 120,000 | 62,500 |
| Owners' remainder | 105,000 | 40,000 | 0 |
>
> Year-end cash is 50,000 left after the freezer, plus collections, minus running costs and tax.
>
> **Weighted results:**
>
> - Cash: **160,000**
> - Lender: **108,500**, not 120,000
> - Owners: **51,500**, not 40,000
>
> **Why:** The lender's payment has a ceiling, so a good season cannot make up for a stormy one. The owners' remainder has a floor of zero in this setup. Modelling only the average revenue misses both.
>
> The stormy season also shows a **profit and a shortfall together**: after-tax operating profit is 7,500, yet the lender is short 57,500.
>
> **What this does not settle:** The owners' 51,500 is not a measure of whether the freezer is worth buying. That needs the cash flows over its life and a way to compare money received at different times, which is where *A Dollar Later Is Worth Less* begins.
