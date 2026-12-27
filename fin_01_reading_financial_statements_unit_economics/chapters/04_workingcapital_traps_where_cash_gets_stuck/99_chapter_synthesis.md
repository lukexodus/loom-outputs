## Chapter 4 Synthesis: Working-Capital Traps: Where Cash Gets Stuck

[Unverified] This label covers the entire response. The businesses and figures are invented for practice, and the causal links are simplified from your unit anchors. I have not checked them against an outside source.

**Prerequisites.** We need these first, because every problem below depends on them:

- A **balance** is an amount at one moment, such as unpaid bills today. An **activity** is an amount over a period, such as sales for a year.
- **COGS** (cost of goods sold) is what the sold goods cost you. It is not what you sold them for.
- **Days = balance ÷ daily activity.** If customers owe 300 and you sell 10 a day on credit, that is 30 days of sales.

**Checkpoint:** explain why inventory is divided by daily COGS rather than daily sales. If you can't yet, revisit Inventory Days.

### Cross-Unit Mental Model Map

Start with a shop. It buys stock, the stock sits, it sells on credit, then it waits to be paid. Paying the supplier later shortens the time its own cash is stuck.

```mermaid
flowchart TD
    G["Business grows or shrinks"] --> S["Daily credit sales"]
    G --> C["Daily COGS"]
    S --> AR["Receivables"]
    DSO["DSO: days to collect"] --> AR
    C --> INV["Inventory"]
    DIO["DIO: days in stock"] --> INV
    C --> AP["Payables"]
    DPO["DPO: days to pay"] --> AP
    AR -->|"adds"| WC["AR + Inventory − AP"]
    INV -->|"adds"| WC
    AP -->|"subtracts"| WC
    DSO -->|"adds"| CCC["Cash conversion cycle in days"]
    DIO -->|"adds"| CCC
    DPO -->|"subtracts"| CCC
    WC -->|"rises"| USE["Cash used"]
    WC -->|"falls"| REL["Cash released"]
    USE --> GAP{"More than available cash?"}
    GAP -->|"yes"| FUND["Funding gap: raise money or change plan"]
    AR --> OLD["Old invoices"]
    OLD --> ALW["Larger allowance"]
    INV --> STALE["Stale stock"]
    STALE --> WD["Write-down"]
    ALW --> LOSS["Lower profit, no new cash movement"]
    WD --> LOSS
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| **Balance** vs **days** | How much money is tied up? | How long is it tied up compared with activity? | Calling a bigger balance slower when the business simply grew |
| **DSO** vs **DIO** | How long do customers take to pay? (use credit sales) | How long does stock sit? (use COGS) | Dividing inventory by sales |
| **DIO** vs **DPO** | How long do we hold goods? | How long do we take to pay suppliers? | Forgetting that DPO is subtracted |
| **CCC** vs **AR + Inventory − AP** | What is the timing gap in days? | What is the net amount in money? | Assuming a flat CCC means flat cash needs |
| **Write-down** vs **buying stock** | Has value been lost? (lowers profit) | Has cash been paid for goods? (lowers cash) | Counting the same cash leaving twice |
| **Stretching payments** vs **holding a new pace** | Did DPO rise this period? (extra cash kept) | Is DPO now steady? (no further boost if daily cost is steady) | Expecting a one-time boost every year |
| **Profit** vs **operating cash flow** | What was earned under accounting rules? | What cash did operations bring in or use? | Treating either one alone as proof of health |

### Interleaved Practice Set

Use 365-day years and closing balances. Try each one before opening the answer.

> [!question] Problem 1: "Nothing changed"  
> A wholesaler reports the following. All sales are on credit.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 3,650,000 | 4,380,000 |
| COGS | 2,190,000 | 2,628,000 |
| Receivables | 400,000 | 600,000 |
| Inventory | 300,000 | 360,000 |
| Payables | 240,000 | 360,000 |
>
> The owner says, "Our cash cycle is the same, so nothing changed." Is that right?

> [!check]- Answer & Why
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| DSO | 40 | 50 |
| DIO | 50 | 50 |
| DPO | 40 | 50 |
| CCC | 50 | 50 |
| AR + Inventory − AP | 460,000 | 600,000 |
>
> No. Customers are paying 10 days slower, and the company is paying suppliers 10 days slower. The two cancel in **days**.
>
> In **money**, an extra 140,000 is tied up:
>
> - Growth at the old days accounts for 92,000.
> - The changes in DSO and DPO account for 48,000. Slower collection uses 120,000, and slower payment holds back 72,000.
>
> Next, ask why collections slowed and whether suppliers agreed to wait.

> [!question] Problem 2: The "improvement"  
> A phone accessory seller has inventory of 500,000 and annual COGS of 1,825,000. Some cases that cost 80,000 fit a discontinued phone. They are now expected to bring in only 30,000 after selling costs.
>
> Assume the write-down is shown outside COGS, and ignore tax. What happens to profit, cash and DIO? Did the business improve?

> [!check]- Answer & Why
>
> - **Write-down:** 80,000 − 30,000 = 50,000.
> - **Profit:** falls by 50,000, and so does equity.
> - **Cash:** no new movement. In the indirect cash flow method, the lower profit is offset by the fall in inventory.
> - **DIO:** falls from 100 days (500,000 ÷ 5,000) to 90 days (450,000 ÷ 5,000).
>
> The business did not improve. DIO fell without a single extra sale. A larger allowance on old invoices can flatter DSO in the same way, if DSO uses receivables after the allowance.

> [!question] Problem 3: The cash surge  
> Last year, profit and operating cash flow were both 250,000. This year, profit is still 250,000, but operating cash flow is 520,000. Daily COGS stayed at 6,000. DPO went from 30 to 75 days.
>
> How much of the jump came from payables? What happens next year if DPO stays at 75? What if it returns to 30? Assume other items have no effect.

> [!check]- Answer & Why  
> Payables rose from 180,000 to 450,000. That 270,000 explains the whole jump.
>
> - **Stays at 75:** payables stay flat, so operating cash flow is about 250,000.
> - **Returns to 30:** payables fall by 270,000, so operating cash flow is about **−20,000**.
>
> The surge came from waiting to pay, not from earning more. Check for supplier agreement, lost discounts and late fees.

> [!question] Problem 4: Shrinking with a negative cycle  
> A grocer has DSO of 2, DIO of 20 and DPO of 52 days. Daily sales are 10,000 (all treated as credit sales for DSO), and daily COGS is 8,000.
>
> Sales and COGS then fall by 25%, and the days stay the same. Is cash released or used?

> [!check]- Answer & Why  
> CCC = 20 + 2 − 52 = **−30 days**.
>
|  | Before | After |
| --- | --- | --- |
| Receivables | 20,000 | 15,000 |
| Inventory | 160,000 | 120,000 |
| Payables | 416,000 | 312,000 |
| AR + Inventory − AP | −236,000 | −177,000 |
>
> The balance **rises** by 59,000, so cash is **used**. The grocer had been holding suppliers' money, and a smaller business holds less of it.

### Novel Transfer Challenge

One idea to secure first: a **customer deposit** is money received before you deliver. You still owe the goods, and the deposit sits outside the CCC formula.

> [!question] The furniture workshop's big break  
> A workshop builds furniture for households, which pay deposits. It is offered hotel contracts that would **replace** its household work. Daily sales (10,000) and daily COGS (6,000) would stay the same.
>
|  | Households now | Hotels proposed |
| --- | --- | --- |
| DSO | 0 | 60 |
| DIO | 30 | 45 |
| DPO | 30 | 30 |
| Customer deposits held | 200,000 | 0 |
>
> It has 200,000 in spare cash and expects 90,000 of internal cash during the changeover. The owner says, "Sales aren't growing, so we won't need more money."
>
> 1. Find the CCC before and after.
> 2. How much extra cash does the switch tie up?
> 3. What is the funding gap?
> 4. What would negotiating DSO down to 30 days do?

> [!check]- Answer & Why  
> **1. CCC** goes from 30 + 0 − 30 = **0 days** to 45 + 60 − 30 = **75 days**.
>
> **2. Extra cash tied up** must include the deposits:
>
|  | Now | Proposed |
| --- | --- | --- |
| Receivables | 0 | 600,000 |
| Inventory | 180,000 | 270,000 |
| Less payables | 180,000 | 180,000 |
| Less deposits | 200,000 | 0 |
| Net cash tied up | **−200,000** | **690,000** |
>
> The change is **890,000**. A CCC of zero hid the fact that customers were funding the business by 200,000.
>
> **3. Funding gap:** 890,000 − 200,000 − 90,000 = **600,000**.
>
> **4. DSO of 30** makes receivables 300,000, which cuts the gap to **300,000**. It does not close it.
>
> The owner is wrong. Cash needs depend on **timing and terms** as well as sales growth. Before signing, the workshop could ask for deposits or faster payment, arrange financing, or take on the contracts in stages. This simplified answer also doesn't show how quickly the gap would build, so a month-by-month cash forecast is the next check.

**Ready to advance?** You should be able to explain aloud why a flat CCC, a falling DIO or a cash surge can each mislead, then apply that to a business not shown here.
