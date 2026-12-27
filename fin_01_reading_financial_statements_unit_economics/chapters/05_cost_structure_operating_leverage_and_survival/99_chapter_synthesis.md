## Chapter 5 Synthesis: Cost Structure, Operating Leverage, and Survival

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    BM["Business model"] --> CB["Cost behavior: variable, fixed, step"]
    PS["Published statements"] -.->|"estimate from changes"| CB
    PV["Price and volume"] --> CM["Contribution margin"]
    CB -->|"variable cost"| CM
    CB -->|"fixed and step costs"| FC["Fixed operating costs"]
    CM --> OP["Operating profit"]
    FC --> OP
    CM --> BE["Break-even and target volume"]
    FC --> BE
    FC -->|"magnify swings"| OL["Operating leverage"]
    OL --> OP
    OP --> COV["Interest coverage"]
    INT["Interest: a fixed charge"] --> COV
    OP --> PBT["Profit before tax"]
    INT --> PBT
    INV["Production above sales"] -->|"holds fixed cost in inventory"| OP
    PBT -.->|"adjust for non-cash items"| CF["Cash flow"]
    WC["Inventory, receivables, payables, advances"] --> CF
    CAP["Capital spending and principal repayment"] --> CF
    CF --> RW["Runway and survival"]
    DUE["Due dates within the year"] --> RW
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Contribution margin ratio **B:** Gross margin | Predicting how profit responds to volume | Describing revenue left after cost of revenue | Gross margin can contain fixed costs and omit variable selling costs |
| **A:** Fixed cost **B:** Step cost | Volume stays inside the current range | Volume may cross a capacity limit | Break-even answer assumes capacity you do not have |
| **A:** Contribution margin ratio **B:** Incremental margin | You know how costs behave | You only have two periods of results | Reading price, mix, steps or one-offs as pure cost behavior |
| **A:** Operating leverage **B:** Debt (financial leverage) | Explaining swings in operating profit | Explaining further swings in profit before tax | Judging risk from operations while ignoring interest |
| **A:** Interest coverage **B:** Runway | Asking whether operating profit covers interest | Asking whether cash is there on each due date | "Coverage is above 1, so we can repay the loan" |
| **A:** Accounting loss **B:** Cash burn | Measuring performance under accrual accounting | Measuring how fast cash is leaving | Dividing cash by the accounting loss |
| **A:** Break-even profit **B:** Break-even cash | Revenue must cover expenses | Receipts must cover payments | Missing inventory, capital spending and principal |

### Interleaved Practice Set

> [!question] Problem 1: The price cut  
> A meal-kit company sells 8,000 kits a month at a price of 20. Variable cost is 12 per kit and fixed cost is 40,000.
>
> A manager proposes cutting the price by 10%. Above 10,000 kits, the company must lease more space for an extra 9,000 a month, and the lease stays for the year once signed.
>
> How many kits keep monthly profit unchanged? What happens to the margin of safety?

> [!check]- Answer & Why  
> **Today:** contribution per kit is 8, so profit is 8 × 8,000 − 40,000 = 24,000.
>
> **After the cut:** contribution per kit is 18 − 12 = 6.
>
> - Ignoring the step: (40,000 + 24,000) / 6 = 10,667 kits. This crosses 10,000, so the answer is not valid.
> - Including the step: (49,000 + 24,000) / 6 = **12,167 kits**, about 52% more volume.
>
> **Margin of safety** (1 ÷ DOL):
>
> - Today: DOL = 64,000 / 24,000 = 2.67, so the margin is 37.5%.
> - After: DOL = 73,002 / 24,002 = 3.04, so the margin is about 32.9%.
>
> The company must work much harder for the same profit and can absorb a smaller percentage fall in sales.

> [!question] Problem 2: Two annual reports and a loan  
> Amounts are in thousands.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 600 |
| Operating costs | 440 | 500 |
| Interest expense | 40 | 40 |
>
> Estimate the cost structure. Then find interest coverage if sales fall 20% from Year 2.

> [!check]- Answer & Why  
> **Cost behavior:** v = 60 / 100 = 0.60 and F = 440 − 0.60 × 500 = 140.
>
> **At sales of 480:** operating profit = 0.40 × 480 − 140 = 52. Coverage falls from 100 / 40 = 2.5 to 52 / 40 = **1.3**.
>
> **The two levers:**
>
> - Sales fall 20%.
> - Operating profit falls 48% (DOL of 2.4 × 20%).
> - Profit before tax falls from 60 to 12, or 80%.
>
> Coverage reaches 1.0 at sales of 450, which is 25% below Year 2.
>
> **What could mislead:** this two-point estimate assumes the same cost rule in both years. Price, mix, steps, one-offs, inventory or accounting changes could break it.

> [!question] Problem 3: Same sales, double the profit  
> A factory sells 8,000 units at 50 in each of two years. Variable production cost is 30 per unit and fixed production overhead is 120,000 a year. It produces 8,000 units in Year 1 and 12,000 in Year 2. Both levels are within normal capacity.
>
> Assume no opening inventory, no other costs, and all sales and production costs settled in cash. Compare profit and cash.

> [!check]- Answer & Why
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400,000 | 400,000 |
| Cost of goods sold | 360,000 (8,000 × 45) | 320,000 (8,000 × 40) |
| **Profit** | **40,000** | **80,000** |
| Production cash paid | 360,000 | 480,000 |
| **Cash flow** | **+40,000** | **−80,000** |
>
> In Year 2, 4,000 unsold units carry 10 of fixed overhead each. That puts **40,000** in inventory instead of expense, which explains the whole profit increase. Sales and cost behavior did not improve.
>
> The accounts can follow the rules and still show a profit rise that says little about demand.

> [!question] Problem 4: "We have 18 months"  
> A software company has 900,000 in cash. Last quarter it burned an average of 50,000 a month, but that figure was helped by payables rising 60,000 over the quarter. A loan of 280,000 is due in month 8.
>
> Of the cash, 300,000 came from customers who prepaid for service not yet delivered. Estimate the runway.

> [!check]- Answer & Why  
> **Restate burn:** 50,000 + 60,000 / 3 = **70,000 a month**.
>
> **Put the loan on the timeline:**
>
> - After month 7: 900,000 − 490,000 = 410,000.
> - After month 8: 410,000 − 70,000 − 280,000 = 60,000.
> - Month 9: cash runs out.
>
> So runway is a little under **9 months**, not 18.
>
> **The advances:** do not automatically subtract them, because the cost of delivering the service may already be in burn. If customers can demand refunds, test that case. Holding back 300,000 leaves too little to repay the loan in month 8.
>
> **Assumptions:** burn stays at 70,000, the stretched payables need no catch-up, and no new financing arrives.

### Novel Transfer Challenge

> [!question] The island ferry's second boat  
> Amounts are annual and in thousands. A ferry operator has revenue of 1,000, variable costs of 30% of revenue, fixed operating costs of 550 (including depreciation of 150) and interest of 60.
>
> A second boat, fully loan-financed, would add 200 of fixed operating cost (including depreciation of 50), 40 of interest and 100 of principal repayment a year. The owner expects revenue of 1,400.
>
> Opening cash is 120. The forecast cash flows with the boat, after interest and principal, are:
>
| Q1 (off-season) | Q2 | Q3 (peak) | Q4 |
| --- | --- | --- | --- |
| −180 | +60 | +390 | −40 |
>
> The owner says: "Profit rises and we add 230 of cash in the year. Buy it." Do you agree?

> [!check]- Answer & Why  
> **Not on this plan.**
>
|  | Today | With boat, sales 1,400 | With boat, sales 1,100 |
| --- | --- | --- | --- |
| Operating profit | 150 | 230 | 20 |
| Interest | 60 | 100 | 100 |
| Profit before tax | 90 | 130 | −80 |
| Interest coverage | 2.5 | 2.3 | 0.2 |
>
> 1. **The upside is real but modest.** Incremental margin is 80 / 400 = 20%, far below the 70% contribution ratio, because the boat brings a step in fixed cost.
> 2. **The downside is severe.** Operating break-even rises from about 786 to 1,071, which is above today's entire revenue. Covering interest needs sales of about 1,214.
> 3. **The annual total hides a failure.** Cash after Q1 is 120 − 180 = **−60**. The company cannot reach its peak season without more cash, even if the full-year forecast is right.
>
> **What to require before buying:**
>
> - A committed source of off-season funding with room to spare, or a repayment schedule matched to the peak season.
> - Evidence for the 40% sales increase.
> - A check on whether season-pass money is already in the forecast, so it is not counted twice.
> - Alternatives such as chartering a boat only in peak season, which may avoid a year-round fixed cost.
