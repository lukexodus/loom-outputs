## Chapter 7 Synthesis: Forensic Red Flags: Compliant Is Not the Same as Honest

This chapter comes down to one question: **how much of this result would survive a stricter but reasonable view?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Pressure to show a good result"] --> J["Room for judgment or timing"]

    J --> R["Pull revenue forward"]
    J --> E["Capitalize costs or stretch asset life"]
    J --> C["Build and release reserves, or take a big bath"]
    J --> F["Factor, use supplier finance, delay payments"]
    J --> A["Adjust the headline measure"]

    R --> R1["Profit up, receivables or unbilled assets up"]
    E --> E1["Profit and assets up, operating cash up only if costs are capitalized"]
    C --> C1["Profit moves between years, no cash effect"]
    F --> F1["Operating cash up for a while"]
    A --> A1["Headline up, statements unchanged"]

    R1 --> N["Read the footnotes: what changed, when, how much, which way"]
    E1 --> N
    C1 --> N
    F1 --> N
    A1 --> N

    N --> X["Recast on a stricter basis"]
    X --> U["Test unit economics and earnings quality"]
    U --> V{"Is the gap explained and supported?"}
    V -->|"Yes"| OK["Judgment looks reasonable"]
    V -->|"No or unclear"| Q["Investigate further; this alone does not prove fraud"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First one is... | Second one is... | How to tell them apart | Common mistake |
| --- | --- | --- | --- | --- |
| Aggressive judgment vs fraud | A favorable but arguable choice | Knowing deception about facts that matter | Look for evidence of knowledge and deceit, such as hidden side letters | Calling every red flag fraud |
| Channel stuffing vs bill-and-hold | Extra goods pushed to a reseller | Billed goods still held by the seller | Ask where the goods are and who controls them | Treating shipment, or non-shipment, as the whole answer |
| Capitalizing costs vs stretching asset life | Moves a cost onto the balance sheet | Spreads an existing asset's cost over more years | Capitalizing running costs raises operating cash flow; a longer life does not change cash (ignoring tax) | Saying both flatter cash |
| Reserve release vs big bath | Profit goes up now | Profit goes down now, helping later years | Roll the reserve or asset value forward | Ignoring a "one-time" charge after its year |
| Factoring vs supplier finance | Collects from customers early | Pays the bank for supplier bills later | Watch receivables sold for the first, financed payables for the second | Missing the debt-like risk |
| Change in boost vs level of boost | Adjusts this year's cash flow | Adjusts the year-end balance sheet | Ask "flow during the year" or "amount still outstanding" | Subtracting the whole balance from cash flow |
| Accounting choice vs adjusted measure | Changes the reported statements | Changes what the headline counts | Reconcile the headline back to reported profit | Assuming a reconciliation proves the add-backs are fair |

### Interleaved Practice Set

For all problems, ignore taxes and financing fees.

> [!question] Problem 1: Strong year?  
> A software firm reports operating profit of 200 and operating cash flow of 260. The notes show:
>
> - It capitalized 90 of routine maintenance staff cost this year, and amortized 30 of such costs.
> - Sold receivables still unpaid by customers were 40 last year-end and 100 this year-end. These were treated as sales.
>
> On a stricter view, what are operating profit and operating cash flow? What changes on the balance sheet for the sold receivables?

> [!check]- Answer & Why  
> **Profit:** 200 − 90 + 30 = **140**. Expense the running cost, and remove the amortization that would no longer exist.
>
> **Operating cash flow:** 260 − 90 − 60 = **110**. The 90 moves from investing to operating outflow. Only the 60 *increase* in sold receivables comes out. Amortization is non-cash, so the 30 does not affect cash flow.
>
> **Balance sheet:** add back **100** of receivables and **100** of debt-like financing, using the full level outstanding. The capitalized asset would also be removed.

> [!question] Problem 2: A 20% profit rise  
> Profit rose from 100 to 120. This year includes:
>
> - A warranty reserve release of 25.
> - A December shipment to a distributor: revenue 60, cost of goods 36. A side letter says the distributor pays only if it resells, and may return the rest. Treat this as not yet a sale.
>
> Last year had no similar items. What happened to underlying profit, and what did these two items do to cash?

> [!check]- Answer & Why  
> **Underlying profit:** 120 − 25 − (60 − 36) = **71**, down **29%** from 100.
>
> Remove only the shipment's *profit* of 24, not its revenue of 60, because its cost goes back into inventory too.
>
> **Cash:** neither item brought in any cash this year. The release is a bookkeeping reversal, and the distributor has not paid.

> [!question] Problem 3: Two headlines  
> Equipment cost 400, with no resale value, and was being depreciated evenly over 5 years. After 2 years, the firm raises the **total** life to 8 years. This year's net profit is 150.
>
> The firm also adds back restructuring costs of 32 and reports "adjusted profit" of 182. It has had restructuring costs of 30, 35 and 28 in the three earlier years.
>
> What is this year's profit on a like-for-like basis? Does the life change affect cash or EBITDA?

> [!check]- Answer & Why  
> **Old depreciation:** 400 ÷ 5 = 80 a year. After 2 years, 240 remains.
>
> **New depreciation:** 240 ÷ 6 remaining years = 40 a year. Profit is therefore **40 higher** than under the old assumption.
>
> **Like-for-like profit:** 150 − 40 = **110**. Do not add back the 32, because restructuring has appeared four years running. The headline of 182 is 72 higher than this view.
>
> **Cash and EBITDA:** the life change affects **neither**. EBITDA already excludes depreciation.
>
> The longer life may be justified. The note should explain why.

> [!question] Problem 4: The new chief executive  
> In Year 1, a new chief executive wrote good inventory down from 100 to 20. In Year 2, it sold for 150. Also, a supplier bill of 45 normally paid on 31 December of Year 2 was paid on 3 January. Reported Year 2 operating cash flow was 90.
>
> Compare reported and stricter gross margin on this stock. What is Year 2 cash flow with normal payment timing?

> [!check]- Answer & Why  
> **Reported margin:** (150 − 20) ÷ 150 = **87%**.
>
> **Without the excess write-down:** (150 − 100) ÷ 150 = **33%**.
>
> Across both years, total profit on this stock is still 50 (−80, then +130). The write-down moved profit between years and made the "turnaround" look dramatic.
>
> **Cash flow:** 90 − 45 = **45**. Year 3 will carry the delayed payment, so its cash flow will be depressed by it.

### Novel Transfer Challenge

> [!question] The scooter fleet  
> An e-scooter rental company is raising money to triple its fleet. Each scooter costs 600. Per scooter per month, it earns 80, spends 35 on charging and collection, and needs 15 of routine repairs.
>
> Its investor slide shows **20 profit per scooter per month**: 80 − 35 − 25 depreciation, assuming a 24-month life. Repairs are capitalized and left off the slide. Service records suggest scooters last about **12 months**.
>
> Company-wide this year:
>
> - Reported operating cash flow is 6m.
> - Capitalized repairs are 3m.
> - Supplier-financed running bills rose from 2m to 9m.
> - "One-time" vandalism losses are excluded from adjusted profit for the third year in a row.
>
> Would you expect tripling the fleet to help? What is stricter operating cash flow? What would you check next?

> [!check]- Answer & Why  
> **Unit economics:** 80 − 35 − 15 − (600 ÷ 12) = **−20 per scooter per month**.
>
> Over 12 months, each scooter produces (80 − 35 − 15) × 12 = 360 before its purchase cost of 600. That is a **loss of 240 per scooter**, even before vandalism.
>
> Even if the 24-month life were right, including repairs cuts monthly profit from 20 to **5**.
>
> **Growth:** on these figures, tripling the fleet would multiply the losses. It could only help if price, usage, costs or scooter life improved enough.
>
> **Operating cash flow:** 6m − 3m − (9m − 2m) = **−4m**. The reported inflow becomes an outflow.
>
> **Check next:**
>
> - Asset life: the depreciation policy, any change to it, and actual retirement records.
> - Capitalization: what the repair spending buys, and whether it creates a lasting benefit.
> - Supplier finance: payment terms, amounts due soon, and what happens if the bank withdraws.
> - Adjusted profit: the vandalism history and the walk back to reported profit.
>
> **Conclusion:** the business case is unsupported on this evidence. That is a serious reason not to rely on the slide, but it does not by itself prove fraud. Intent and knowledge are separate questions.
