## Chapter 8 Synthesis: Blind Diagnosis: A Company You Have Never Seen

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Unfamiliar company: map what is sold, delivered and paid"] --> B["1 Survive: cash vs near-term obligations"]
    B --> C["2 Cash: walk from profit to cash"]
    C --> D["3 Drivers: what changed, and against what comparison"]
    D --> E["4 Unit: does one more store, customer or asset pay off"]
    E --> F["5 Trust: which judgments flatter the numbers"]
    F -->|"new doubt, loop back"| B

    S["Unsold stock or slow collection"] -->|"ties up cash"| C
    P["Stretched payables, sold receivables, prepayments"] -->|"can lift cash for now"| C
    J["Estimates, capitalized costs, early revenue"] -->|"can lift profit"| F
    E -->|"weak unit plus growth"| G["Larger funding need"]
    G --> B

    D --> H["Anomaly: measure it"]
    F --> H
    H --> I["Write rival explanations"]
    I --> K["Find evidence that separates them"]
    K --> L["Size the effect"]
    L --> M["Verdict, confidence, and what would change it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode |
| --- | --- | --- | --- |
| **A: Profit** vs **B: Operating cash flow** | Did the period's activity earn more than it cost? | Did operations bring in or use cash? | Treating profit as money in the bank |
| **A: Operating cash flow** vs **B: Free cash flow** | What did day-to-day operations generate? | What is left after capital spending? | Missing heavy asset purchases or capitalized costs |
| **A: Real working capital improvement** vs **B: Financed improvement** | Are customers paying sooner or stock selling faster? | Were receivables sold or suppliers paid later? | Projecting a temporary boost into future years |
| **A: Total growth** vs **B: Older-unit performance** | Is the whole business getting bigger? | Are existing stores or customers holding up? | New units hiding decline in old ones |
| **A: Payback** vs **B: Lifetime contribution** | How long until the money comes back? | How much does the unit return before it is gone? | A payback longer than the unit's life, or a lifetime value built on a weak loss rate |
| **A: Expensing** vs **B: Capitalizing** | Is the benefit used up now? | Does the cost create an asset with future benefit that meets the accounting rules? | Profit and operating cash look better, but free cash flow does not change (before tax) |
| **A: Survival problem** vs **B: Earnings quality problem** | Can it pay what falls due? | Do the reported numbers reflect lasting earning power? | Debating a footnote while cash runs out |
| **A: Red flag** vs **B: Verdict** | What needs investigating? | What do the evidence and its size support? | Calling one odd ratio proof of fraud |

### Interleaved Practice Set

Work each one before opening the answer. Ignore tax throughout.

> [!question] Problem 1: A record year at a kitchen supplier  
> Marlin Supply reports profit of 200 in Year 2, including depreciation of 50. It has 150 in cash, and a loan of 300 is due in six months.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 3,650 | 4,380 |
| Cost of goods sold | 2,190 | 2,628 |
| Inventory (year-end) | 360 | 648 |
| Receivables (year-end) | 300 | 540 |
| Payables (year-end) | 270 | 324 |
>
> Use year-end balances and a 365-day year. What is operating cash flow, what is your first concern, and what would you investigate?

> [!check]- Answer & Why  
> **Operating cash flow** = 200 + 50 − 288 (inventory) − 240 (receivables) + 54 (payables) = **−224**.
>
| Days | Year 1 | Year 2 |
| --- | --- | --- |
| Inventory | 60 | 90 |
| Receivables | 30 | 45 |
| Payables | 45 | 45 |
>
> **First concern: survival.** Cash of 150 cannot repay 300, and operations are currently using cash. Unless that turns around quickly, Marlin needs new financing or an extension.
>
> **Materiality:** at last year's days, inventory would be 432 and receivables 360. That is 396 less cash tied up, so operating cash flow would have been about **+172**.
>
> **Rivals for the inventory build:**
>
> - Stocking up for confirmed new orders. Look for signed orders and sales of that stock after year-end.
> - Stock that is not selling. Look for an ageing report, discounting and missing write-downs.
>
> For receivables, check whether credit terms were loosened and how much has been collected since year-end.

> [!question] Problem 2: The fast-growing kiosk chain  
> A drinks chain reports revenue up 35% from opening kiosks. Each kiosk costs 240 to equip and sits on a five-year lease. Older kiosks produce 80 a year in cash contribution. The newest produce 40.
>
> This year the company changed the equipment's assumed useful life from 5 to 10 years. Assume straight-line depreciation, no resale value, and the new life applied to a new kiosk from opening.
>
> Does growth help? What happened to reported profit per new kiosk?

> [!check]- Answer & Why  
> **Payback:** older kiosks take 240 ÷ 80 = **3 years**. The newest take 240 ÷ 40 = **6 years**, which is longer than the lease. Over five years a new kiosk returns 200, or **40 less than it cost**, before central costs and financing.
>
> **Reported profit per new kiosk**, before central costs:
>
> - 5-year life: 40 − 48 = **−8**
> - 10-year life: 40 − 24 = **+16**
>
> The estimate change turns a loss into a profit without bringing in any more cash.
>
> **Rivals that could soften the verdict:**
>
> - New kiosks are still ramping up. Compare older kiosks **at the same age**.
> - Equipment really can be moved and reused after the lease. Look for a record of redeployment and the cost of moving it.
>
> **Provisional verdict:** on current figures, more growth destroys value. Confidence is moderate until you see results by opening year.

> [!question] Problem 3: "Our best cash year yet"  
> A distributor has sales of 3,650 and cost of goods sold of 2,190. It reports operating cash flow of +250. Over the year, receivables fell from 600 to 300 and payables rose from 240 to 420.
>
> A footnote says it sold 300 of receivables to a finance company in the final week. How much of the cash result would you treat as repeatable?

> [!check]- Answer & Why  
> Reported receivable days fell from **60 to 30**, and payable days rose from **40 to 70**.
>
> - Without the sale, receivables would still be about 600, or 60 days. Collection did not improve.
> - At 40 days, payables would still be 240. The delay added 180 of cash.
>
> **Adjusted operating cash flow** = 250 − 300 − 180 = **−230**.
>
> **Why:** the sale brought next period's collections forward, and the payables increase postponed payments. Either could be repeated, but repeating them is not the same as operations generating cash.
>
> **Discriminating evidence for payables:** newly agreed supplier terms point to a lasting change. Overdue invoices, late fees or suppliers cutting off credit point to cash stress. Also check whether the finance company can demand money back if customers do not pay.

> [!question] Problem 4: The profitable subscription firm  
> A tutoring software company reports:
>
> - Net profit: 10
> - Operating cash flow: 150
> - Capital spending: 100 (80 of capitalized development and 20 of equipment)
>
> Development spending was 100. The company capitalized 80% this year against 25% before. Deferred revenue rose 130, compared with a usual rise of 40, after it launched a three-year prepaid plan.
>
> Restate profit, operating cash flow and free cash flow (operating cash flow minus capital spending). Ignore any change in amortization.

> [!check]- Answer & Why  
> At the old 25% share, only 25 would be capitalized, so **55 more** would be expensed.
>
|  | Reported | Old capitalized share | Also without unusual prepayments (90) |
| --- | --- | --- | --- |
| Net profit | 10 | **−45** | −45 |
| Operating cash flow | 150 | **95** | **5** |
| Capital spending | 100 | 45 | 45 |
| Free cash flow | 50 | **50** | **−40** |
>
> - Capitalization moved 55 between cash-flow sections but **created no cash**.
> - Removing the unusual prepayments does not change profit, because that cash had not yet been earned as revenue.
> - The prepayment cash is real, but the company still owes the service and may not collect this much again.
>
> **Rival for the capitalization jump:** a major product may have newly met the rules for capitalizing. Check project milestones, the launch plan and the policy footnote.

### Novel Transfer Challenge

> [!question] CrateLoop: a business you have not met  
> CrateLoop rents reusable delivery crates to grocers and collects a refundable deposit on each.
>
> **One crate**
>
> - Costs 30
> - Makes 10 trips a year
> - Earns a 2.00 fee per trip, with 1.20 of washing and transport cost per trip
>
> **The company** (totals in thousands)
>
> - Average fleet: 40,000 crates, costing 1,200
> - Depreciation: 200, based on a six-year life with no resale value
> - Net profit: 90
> - Increase in customer deposits: 150
> - Crate purchases: 600
> - Cash: 100
> - Loan due in nine months: 250
> - Deposits owed to customers: 500
>
> A note shows that **25% of crates are lost or broken each year**. No separate charge is booked for them, and the company has never kept a deposit for a lost crate. The contract terms on this are not disclosed. Assume no other working capital changes.
>
> Choose the unit, test whether it pays off, examine profit and cash, and give a verdict.

> [!check]- Answer & Why  
> **Unit:** one crate over its working life.
>
> **Survive.** Cash of 100 is below the 250 loan, and deposits of 500 may have to be refunded. This is the most urgent issue.
>
> **Cash.** Operating cash flow = 90 + 200 + 150 = **440**. Free cash flow = 440 − 600 = **−160**.
>
> **Drivers.** A 25% loss rate means replacing about 10,000 crates a year, costing **300**. The other 300 of purchases is growth. Without the increase in deposits, operating cash flow is 290, which **does not quite cover replacement (−10)**.
>
> **Unit.** Each crate contributes 10 × (2.00 − 1.20) = **8 a year**. At a steady 25% loss rate, average life is about **4 years**. Lifetime contribution is about 32 against a cost of 30. That leaves only 2 to cover central costs and financing.
>
> **Trust.** Depreciation over four years would be 1,200 ÷ 4 = 300, not 200. Profit moves from 90 to **−10**, so the estimate is clearly material.
>
> **Rivals and discriminating evidence:**
>
| Explanation of the losses | Evidence to look for |
| --- | --- |
| One-off event | Loss rates over several years and the cause of this year's losses |
| Ongoing loss or breakage | Similar rates across years and customers |
| Losses are recoverable from customers | Contract terms allowing deposits to be kept |
>
> **Verdict:** fragile, and growth should not be assumed to help. Confidence is **moderate**: the funding gap is visible now, but the unit's economics depend on the loss rate and contract.
>
> **What could change it:** the average deposit is 500,000 ÷ 40,000 = 12.50 per crate. If CrateLoop can keep it on 10,000 lost crates, that is up to **125 of income a year**, enough to change the unit verdict materially. Keeping a deposit brings no new cash at that moment, because the money arrived earlier. Cash benefits only if a fresh deposit is collected on the replacement crate. It also would not by itself show how the 250 loan will be repaid.
