## Chapter 2 Synthesis: Earned Is Not Paid: Accrual Accounting

The chapter rests on one idea: **profit follows what was earned and used up, while cash follows what was received and paid.** When those happen at different times, the balance sheet holds the difference.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    E["Business activity"] --> T{"Do cash and earning or using happen together?"}

    T -->|"Delivered, not yet collected"| AR["Accounts receivable<br/>asset"]
    T -->|"Collected, not yet delivered"| DR["Deferred revenue<br/>liability"]
    T -->|"Used, not yet paid"| AP["Payables and accrued expenses<br/>liabilities"]
    T -->|"Paid, not yet used or sold"| AS["Inventory, prepaids,<br/>long-lived assets"]

    AR -->|"recorded on delivery"| REV["Revenue"]
    DR -->|"released as delivered"| REV
    AP -->|"recorded as cost is incurred"| EXP["Expenses"]
    AS -->|"COGS, use, depreciation"| EXP

    J["Judgments: loss rate,<br/>useful life, salvage value"] -->|"change the size of"| EXP
    J -->|"change asset values"| AR
    J -->|"change asset values"| AS

    REV --> P["Profit"]
    EXP --> P
    T -->|"actual receipts and payments"| C["Cash"]

    P --> G{"Why do profit and cash differ?"}
    C --> G
    G --> U["Then ask: does each sale earn<br/>more than it costs, and can cash<br/>last until it arrives?"]
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | If you mix them up |
| --- | --- | --- | --- |
| **Accounts receivable** vs **deferred revenue** | You delivered first and the customer owes you | The customer paid first and you owe delivery | You treat an obligation as something you own, or the reverse |
| **Accounts payable** vs **accrued expense** | The supplier has billed you and you haven't paid | The cost has built up but no bill has arrived | You may leave out a cost because there is no bill, which overstates profit |
| **Prepaid expense** vs **inventory** | You paid ahead for something you will use, such as insurance | You hold goods, or materials for them, that will be sold | You expense by the calendar when the sale should set the timing, or the reverse |
| **Capitalize** vs **expense** | The spending buys or substantially improves a long-lived asset | The spending is routine or used up this period | Capitalizing routine costs flatters this year's profit and operating cash flow |
| **Bad-debt allowance** vs **write-off** | You estimate losses before knowing which debts will fail | You give up on a specific debt | You charge the same loss to profit twice |
| **Depreciation** vs **paying for the asset** | You are recording the asset's use | Cash is leaving to buy it or repay what was borrowed for it | You think depreciation drains cash each year |
| **Profit** vs **cash flow** | You ask what was earned after the costs of earning it | You ask what money moved | A profitable business runs short, or a cash-rich one looks healthier than it is |

### Interleaved Practice Set

All amounts are in dollars. Ignore taxes. Try each problem before opening the answer.

> [!question] Problem 1: One month at a print shop  
> The shop starts March with no balances other than cash. During March it:
>
> - delivers orders worth 9,000 on credit and collects 5,000 of that
> - receives 3,000 in advance for an April job
> - buys paper for 4,000 cash and has 1,500 of it left at month end (the rest went into the delivered orders)
> - pays 2,400 for six months of insurance starting 1 March
> - owes staff 2,000 for March work, to be paid in April
>
> What are March's profit and change in cash?

> [!check]- Answer & Why  
> **Profit is 4,100.**
>
> - Revenue: 9,000 (delivered, whether or not collected)
> - Paper used: 4,000 − 1,500 = 2,500
> - Insurance used: 2,400 ÷ 6 = 400
> - Wages: 2,000
> - Profit: 9,000 − 2,500 − 400 − 2,000 = 4,100
>
> **Cash rises by 1,600:** 5,000 + 3,000 − 4,000 − 2,400 = 1,600.
>
> **Why they differ:** start with profit of 4,100. Subtract receivables (4,000), inventory (1,500) and prepaid insurance (2,000). Add deferred revenue (3,000) and wages owed (2,000). The result is 1,600.

> [!question] Problem 2: Same payment, four stories  
> A café pays 6,000 cash on 1 January. How much reduces January profit in each separate case?
>
> - **A.** Coffee beans bought for resale, with one third sold in January
> - **B.** Rent for January through December
> - **C.** A new oven, used from 1 January, with a 5-year life and no salvage value (straight-line)
> - **D.** Routine servicing of equipment, all done in January

> [!check]- Answer & Why
>
| Case | January expense | Reason |
| --- | --- | --- |
| A | 2,000 | Only the cost of beans sold counts (6,000 ÷ 3) |
| B | 500 | One of twelve months is used (6,000 ÷ 12) |
| C | 100 | 6,000 ÷ 5 = 1,200 a year, or 100 a month |
| D | 6,000 | Routine work is used up now |
>
> Cash falls by 6,000 in every case. **The size of a payment does not tell you the size of the expense.**

> [!question] Problem 3: Two honest-looking forecasts  
> A delivery firm has 20,000 of profit **before** bad debts and van depreciation. It has 50,000 of receivables and no earlier allowance. Its van cost 40,000, has a salvage value of 5,000 and was in use all year.
>
> Manager A expects 4% of receivables to go uncollected and a 7-year van life. Manager B expects 10% and a 5-year life. Find each profit. Who has more cash?

> [!check]- Answer & Why
>
|  | Manager A | Manager B |
| --- | --- | --- |
| Bad-debt expense | 2,000 | 5,000 |
| Depreciation | 35,000 ÷ 7 = 5,000 | 35,000 ÷ 5 = 7,000 |
| Profit | 13,000 | 8,000 |
>
> **Neither has more cash.** Changing the estimates moves profit and asset values but no money. A higher profit is not automatically the better estimate. Ask what evidence supports the loss rate and the van's life.

> [!question] Problem 4: Clean up the draft  
> A shop's draft December profit is 12,000. You find that:
>
> 1. closing inventory was recorded at 8,000 but is really 6,500
> 2. a 4,000 customer advance was recorded as revenue, though nothing has been delivered or spent on it
> 3. December electricity of 700 was left out because the bill arrives in January
>
> What is the corrected profit, and what happens to cash?

> [!check]- Answer & Why  
> **Corrected profit is 5,800:** 12,000 − 1,500 − 4,000 − 700.
>
> - Overstated inventory understated COGS by 1,500.
> - The advance is deferred revenue of 4,000, a liability.
> - The electricity is an accrued expense of 700, also a liability.
>
> **Cash does not change.** The corrections fix the records, not the money that moved.

### Novel Transfer Challenge

> [!question] The drone cleaning plans  
> A new business cleans windows by drone.
>
> - On 1 January it buys a drone for 12,000 cash, with a 4-year life and no salvage value (straight-line).
> - On 1 July it sells 40 twelve-month cleaning plans at 1,200 each, all paid up front.
> - Delivering one plan costs 125 a month in labour and supplies, paid as the work is done.
>
> By 31 December the owner says: "Cash went up, so the plans work. Let's sell 100 more."
>
> 1. What are the year's profit and change in cash?
> 2. What is still owed to customers in the accounts?
> 3. Is the owner right?
> 4. Would a 6-year drone life solve the problem?
>
> Assume there are no other transactions, and ignore any rules about recording expected future losses early.

> [!check]- Answer & Why  
> **1. A loss of 9,000, while cash rises by 6,000.**
>
> - Revenue: 40 × 1,200 × 6/12 = 24,000
> - Delivery cost: 40 × 125 × 6 = 30,000
> - Depreciation: 12,000 ÷ 4 = 3,000
> - Profit: 24,000 − 30,000 − 3,000 = a loss of 9,000
> - Cash: 48,000 − 12,000 − 30,000 = up 6,000
>
> **2. Deferred revenue of 24,000.** This is six months of service still to be delivered.
>
> **3. No.** Each plan brings in 1,200 but costs 1,500 to deliver (125 × 12), so it loses 300 **before** counting the drone. Selling 100 more on the same terms adds 30,000 of losses over the life of those plans, even though cash jumps by 120,000 at the moment of sale.
>
> The existing plans also need another 30,000 of delivery spending (40 × 125 × 6). Cash on hand is only 6,000, leaving a **shortfall of 24,000** unless money comes from somewhere else.
>
> **4. No.** Depreciation would fall from 3,000 to 2,000 and the loss from 9,000 to 8,000. Cash would be the same, and each plan would still lose 300. The fix has to come from a higher price or a lower delivery cost.
>
> **The lesson to carry forward:** check the timing (cash against earning), then the judgments (estimates), then the economics (what each sale earns against what it costs).
