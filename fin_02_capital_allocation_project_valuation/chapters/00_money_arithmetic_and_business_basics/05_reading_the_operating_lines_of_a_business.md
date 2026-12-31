## Reading the Operating Lines of a Business

### Advance Organizer

A business can sell a lot and still keep very little. This unit reads the few lines that show the difference.

| What you already know | What it does here |
| --- | --- |
| Reading values from a table | Find sales and costs in a short business summary |
| Percent changes are multipliers (up 30% means × 1.30) | Compare how fast sales and costs grew |
| Lenders have a fixed claim and owners get the rest | Keep *running* the business separate from *funding* it |

**Operating** means "to do with running the business": making, selling and delivering. It does not depend on whether lenders or owners supplied the money.

```mermaid
flowchart TD
    R["Revenue: value of what was sold"] -->|"start with"| P["Operating profit"]
    C["Operating costs: cost of running the business"] -->|"subtract"| P
    P -->|"divide by revenue"| M["Operating margin"]
    P -->|"subtract tax on it"| A["After-tax operating profit"]
    A -.->|"separate question: who gets what"| F["Lenders (fixed claim), then owners (the rest)"]
```

> [!question] Entry Prediction  
> A meal-kit business announces: "Great year. Sales are up 30%!"
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | $200,000 | $260,000 |
| Costs of running the business | $170,000 | $238,000 |
>
> Before calculating, guess: did the business keep **more**, **less** or **the same** in Year 2? Then check.

> [!check]- Answer & Why  
> **Less.** It kept $30,000 in Year 1 and $22,000 in Year 2.
>
> Sales grew by $60,000, but costs grew by $68,000. The extra costs were larger than the extra sales, so what was left shrank by $8,000. The announcement was true and still left out what mattered.

### Chunked Structure & Dual Coding

#### Chunk 1: The two starting lines

| Line | Plain meaning | Meal-kit examples |
| --- | --- | --- |
| **Revenue** | Value of what the business sold in the period (price × quantity, for each product) | Meal boxes sold |
| **Operating costs** | Costs of running the business during that period | Ingredients, wages, packaging, delivery, kitchen rent |

Three things stay **out** of these two lines:

- **Money borrowed** is not revenue, because nothing was sold.
- **Payments to lenders** (repayment, and interest, the price of borrowing) are not operating costs. They come from how the business was funded.
- **Payouts to owners** are not operating costs. They share out what the business earned.

#### Chunk 2: What is left, as an amount and as a share

**Operating profit** is revenue minus operating costs. It is an amount of money. If costs exceed revenue, it is negative, called an **operating loss**.

**Operating margin** is operating profit as a fraction of revenue. It answers: "Of each dollar sold, how much was left after running costs?"

#### Chunk 3: Tax on operating profit

Tax here is a percentage of **operating profit**, not of revenue. What remains is **after-tax operating profit**.

This is a measure of what the operations earned, worked out as if no money had been borrowed. The actual tax bill can differ, because borrowing can change it. The 25% used below is a made-up round number, and real tax rules differ by place.

#### Worked Example: Year 1

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Operating profit | 200,000 − 170,000 = **30,000** | Running costs must be covered before anything is left |
| 2. Operating margin | 30,000 ÷ 200,000 = **15%** | Revenue is the base, so this is what was left per dollar sold (15 cents) |
| 3. Tax | 30,000 × 0.25 = **7,500** | Tax applies to the profit, not to all the sales |
| 4. After-tax operating profit | 30,000 × (1 − 0.25) = **22,500** | Keeping 75% is a multiplier of 0.75 |

The same steps in general form, where $t$ is the tax rate:

$$
\text{Operating profit} = \text{Revenue} - \text{Operating costs}
$$

$$
\text{Operating margin} = \frac{\text{Operating profit}}{\text{Revenue}}
$$

$$
\text{After-tax operating profit} = \text{Operating profit} \times (1 - t)
$$

#### Faded Example: Year 2

> [!question] Fill the blanks  
> Revenue is $260,000, operating costs are $238,000 and the tax rate is 25%.
>
> 1. Operating profit = 260,000 − 238,000 = 22,000
> 2. Operating margin = 22,000 ÷ ______ = ______
> 3. Tax = ______ × 0.25 = ______
> 4. After-tax operating profit = 22,000 × ______ = ______

> [!check]- Answer & Why  
> 2. 22,000 ÷ **260,000** = **8.5%** (rounded). Use the same year's revenue as the base.  
> 3. **22,000** × 0.25 = **5,500**. Only the profit is taxed.  
> 4. 22,000 × **0.75** = **16,500**.
>
> Each dollar sold left about 8.5 cents before tax, down from 15 cents.

#### See the two years side by side

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img" font-family="sans-serif" font-size="14">  
<title>Revenue split into operating costs and operating profit for two years (svg_diagram)</title>  
<text x="10" y="20" fill="currentColor">Thousands of dollars. Full bar = revenue (svg_diagram)</text>  
<text x="10" y="62" fill="currentColor">Year 1</text>  
<rect x="80" y="40" width="340" height="34" fill="`#546e7a`" />  
<rect x="420" y="40" width="60" height="34" fill="`#2e7d32`" />  
<text x="250" y="62" fill="`#ffffff`" text-anchor="middle">costs 170</text>  
<text x="450" y="62" fill="`#ffffff`" text-anchor="middle">30</text>  
<text x="490" y="62" fill="currentColor">= 200</text>  
<text x="10" y="122" fill="currentColor">Year 2</text>  
<rect x="80" y="100" width="476" height="34" fill="`#546e7a`" />  
<rect x="556" y="100" width="44" height="34" fill="`#2e7d32`" />  
<text x="318" y="122" fill="`#ffffff`" text-anchor="middle">costs 238</text>  
<text x="578" y="122" fill="`#ffffff`" text-anchor="middle">22</text>  
<text x="606" y="122" fill="currentColor">= 260</text>  
<text x="80" y="160" fill="currentColor">Grey: operating costs. Green: operating profit.</text>  
</svg>

The whole bar got longer while the green end got shorter.

#### The same logic in a spreadsheet

Keep the inputs (tax rate, revenue, costs) apart from the calculations.

| Row | A | B (Year 1) | C (Year 2) |
| --- | --- | --- | --- |
| 1 | Tax rate (input) | 25% |  |
| 3 | Revenue (input) | 200000 | 260000 |
| 4 | Operating costs (input) | 170000 | 238000 |
| 5 | Operating profit | `=B3-B4` | `=C3-C4` |
| 6 | Operating margin | `=B5/B3` | `=C5/C3` |
| 7 | Tax | `=MAX(0,B5)*$B$1` | `=MAX(0,C5)*$B$1` |
| 8 | After-tax operating profit | `=B5-B7` | `=C5-C7` |

`$B$1` stays fixed when you copy across. `MAX(0, …)` stops a loss from producing negative tax. That is a simplification for this unit, since real rules for losses vary.

### Discriminative Contrast

#### "Revenue grew" versus "profit grew"

Start from Year 1 and raise revenue by 30% every time, to $260,000. Only the cost growth changes.

| Cost growth | Operating costs | Operating profit | Margin | Compared with Year 1 |
| --- | --- | --- | --- | --- |
| +25% | 212,500 | 47,500 | 18.3% | Profit up, margin up |
| +30% | 221,000 | 39,000 | 15.0% | Profit up, margin unchanged |
| +35% | 229,500 | 30,500 | 11.7% | Profit up slightly, margin **down** |
| +40% | 238,000 | 22,000 | 8.5% | Profit down, margin down |

**Higher revenue does not guarantee higher profit.** You need to know what happened to costs.

- If revenue and costs use the **same multiplier**, profit uses it too and margin does not move.
- In the +35% row, costs grew by a larger *percentage* than revenue, yet profit rose. The costs started from a smaller base, so they added only $59,500 against $60,000 of extra revenue. Compare **amounts** to judge profit.
- Faster percentage growth in costs than in revenue always lowers the margin, when both start positive.

#### Other look-alike pairs

| Pair | First | Second |
| --- | --- | --- |
| Operating profit vs margin | An amount: $30,000 | A share of revenue: 15% |
| Operating cost vs loan repayment | Comes from running the business | Comes from how it was funded |
| Tax on profit vs "tax on sales" | 25% × 30,000 = 7,500 | 25% × 200,000 = 50,000, which is the wrong base and exceeds the whole profit |

You may see operating profit labelled **EBIT** (earnings before interest and tax). The two are often close, but check what a given report includes.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Read and compute  
> A car wash reports these amounts for one year. The tax rate is 20%.
>
| Item | Amount |
| --- | --- |
| Washes sold | $80,000 |
| Wages | $36,000 |
| Water and supplies | $14,000 |
| Site rent | $18,000 |
| Loan repayment | $5,000 |
| Payout to owner | $3,000 |
>
> Find the operating profit, operating margin and after-tax operating profit.

> [!check]- Answer & Why
>
> - Operating costs = 36,000 + 14,000 + 18,000 = **68,000**
> - Operating profit = 80,000 − 68,000 = **12,000**
> - Margin = 12,000 ÷ 80,000 = **15%**
> - After-tax operating profit = 12,000 × 0.80 = **9,600**
>
> The loan repayment and owner payout are left out. They concern funding and sharing, not running the car wash.

> [!question] 2. Which is bigger?  
> Firm X sells $500,000 and has operating profit of $40,000. Firm Y sells $200,000 and has operating profit of $30,000. Which has the larger profit, and which has the higher margin?

> [!check]- Answer & Why  
> **X has the larger profit** ($40,000). **Y has the higher margin** (15% against X's 8%). Profit measures how much was left in total, and margin measures how much was left per dollar sold. Neither answer settles the other.

> [!question] 3. Test the growth claim  
> The meal-kit business raises revenue by 30% from $200,000. By what percentage can operating costs rise from $170,000 before operating profit drops below $30,000?

> [!check]- Answer & Why  
> About **35.3%**. New revenue is 260,000, so costs can be at most 260,000 − 30,000 = 230,000. The multiplier is 230,000 ÷ 170,000 ≈ 1.353. Costs growing faster than that wipe out the gain from the extra sales and more.

> [!question] 4. Work backwards  
> A firm has after-tax operating profit of $45,000, a tax rate of 25% and an operating margin of 12%. What is its revenue?

> [!check]- Answer & Why  
> **$500,000.** First reverse the tax multiplier: 45,000 ÷ 0.75 = 60,000 of operating profit. Then use 60,000 = 0.12 × Revenue, so Revenue = 60,000 ÷ 0.12 = 500,000. The 12% margin applies to profit **before** tax, so dividing 45,000 by 0.12 would mix the two.

### Retention Anchors

- **Revenue** is what was sold. **Operating profit** is what is left after running costs.
- **Margin** = operating profit ÷ revenue.
- **After tax** = operating profit × (1 − tax rate).
- **Amount ≠ share:** a bigger profit can come with a smaller margin.
- **Running ≠ funding:** lender and owner payments are not operating costs.
- **When you hear "sales are up," ask:** "By how much did costs go up?"

Next unit: **Why Profit Is Not Cash**.
