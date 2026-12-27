## Anomaly Drill: Which Trap Is This?

### Advance Organizer

**Goal.** Given several years of statements, you will name the working-capital trap (collections, stock, or supplier terms), estimate the cash at stake, and test whether the year-end snapshot can be trusted.

**Prerequisite refresher.** In *The Growth Trap*, a growing company could be profitable and still run short of cash, because it had to fund stock and customer credit before the cash came back.

**When this applies.** Use this procedure when profit and operating cash flow tell different stories, or when a balance moves in a way that sales do not explain.

| Trap | Balance | Compare it with | Days measure | Warning sign |
| --- | --- | --- | --- | --- |
| Collections (*Sales Up, Collections Stalled*) | Accounts receivable | Sales | Days sales outstanding (DSO) | DSO rises |
| Stock (*Full Warehouse, Empty Account*) | Inventory | Cost of goods sold (COGS) | Days inventory outstanding (DIO) | DIO rises |
| Supplier terms (*Borrowing From Suppliers*) | Accounts payable | COGS | Days payable outstanding (DPO) | DPO falls (cash leaves) or jumps (cash flow is flattered) |

Two ideas are new:

- **Balances outgrowing sales:** a balance changes by a clearly different percentage from the activity that creates it. Receivables come from sales. Inventory and payables are measured against COGS, which is sales counted at cost.
- **Seasonal period-end distortion:** the balance sheet shows one day, and that day may sit unusually high or low in the company's yearly cycle.

All amounts below are in $ thousands. All retailers are invented. A year has 365 days, days use year-end balances unless an average is stated, and the earliest year shown is the comparison baseline.

> [!question] Entry Prediction  
> Alder is a retailer. Over two years its sales rose 40% and its net profit rose 50%, from 200 to 300. In the latest year, will operating cash flow be about 300, well above it, or far below it? What single check would a hurried reader skip?

> [!check]- Answer & Why  
> It is **far below: 6**. Profit counts a sale when the goods are delivered, even if the customer has not paid. A hurried reader sees rising sales and profit and skips comparing each balance with the activity behind it.

### Conceptual Why + Worked Example

#### Why days reveal the trap

A balance can rise for two reasons: the business got bigger, or each dollar now stays stuck longer. Converting a balance to days separates them.

$$
\text{Days} = \frac{\text{Balance}}{\text{Annual activity} / 365}
$$

Let $D$ be days and $f$ be daily activity (sales or COGS). Then:

$$
\Delta\text{Balance} = \underbrace{D_{old}(f_{new}-f_{old})}_{\text{growth}} + \underbrace{(D_{new}-D_{old})f_{new}}_{\text{change in days}}
$$

The $\Delta$ sign means "change in." To measure the **cash at stake** against a baseline:

$$
\text{Cash at stake} = (D_{now} - D_{base}) \times f_{now}
$$

For receivables and inventory, a positive answer is extra cash stuck. For payables, a fall in days means extra cash has gone to suppliers.

#### Worked example: Alder

**Income statement**

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 3,650 | 4,380 | 5,110 |
| COGS | 2,190 | 2,628 | 3,066 |
| Gross profit | 1,460 | 1,752 | 2,044 |
| Operating expenses (excluding depreciation) | 1,120 | 1,330 | 1,540 |
| Depreciation | 80 | 90 | 100 |
| Operating profit | 260 | 332 | 404 |
| Interest and tax | 60 | 82 | 104 |
| Net profit | 200 | 250 | 300 |

**Balance sheet at year-end**

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Cash | 250 | 226 | 202 |
| Accounts receivable (after allowance) | 300 | 540 | 910 |
| Inventory | 360 | 432 | 504 |
| Equipment, net of depreciation | 600 | 660 | 720 |
| **Total assets** | **1,510** | **1,858** | **2,336** |
| Accounts payable | 240 | 288 | 336 |
| Debt | 300 | 400 | 580 |
| Equity | 970 | 1,170 | 1,420 |
| **Total liabilities and equity** | **1,510** | **1,858** | **2,336** |

**Cash-flow statement** (indirect method)

|  | Year 2 | Year 3 |
| --- | --- | --- |
| Net profit | 250 | 300 |
| Add back depreciation | 90 | 100 |
| Increase in receivables | (240) | (370) |
| Increase in inventory | (72) | (72) |
| Increase in payables | 48 | 48 |
| **Operating cash flow** | **76** | **6** |
| Capital expenditure | (150) | (160) |
| New borrowing | 100 | 180 |
| Dividends | (50) | (50) |
| **Change in cash** | **(24)** | **(24)** |

**Step 1: Check the links.** Year 3 cash is $226 - 24 = 202$, which matches the balance sheet. Equity is $1{,}170 + 300 - 50 = 1{,}420$. *Why:* this confirms you are reading one connected set of statements.

**Step 2: Compare profit with cash.** Profit was 300, but operating cash flow was 6. Free cash flow was $6 - 160 = -154$. Borrowing covered much of the hole. *Why:* net profit is not cash generation.

**Step 3: Compare growth rates, Year 1 to Year 3.**

| Balance | Balance growth | Matching activity growth | Verdict |
| --- | --- | --- | --- |
| Receivables | +203% | Sales +40% | **Outgrowing** |
| Inventory | +40% | COGS +40% | In step |
| Payables | +40% | COGS +40% | In step |

*Why:* this locates the balance that broke pace. Revenue growth alone says nothing about whether the sales turn into cash.

**Step 4: Convert to days.** DSO went from 30 to 45 to **65**. DIO stayed at 60 and DPO at 40. The trap is **collections**.

**Step 5: Price it.** Daily sales in Year 3 are 14.

$$
(65 - 30) \times 14 = 490
$$

About 490 more is tied up than at the baseline collection speed. The Year 3 increase of 370 splits into growth, $45 \times 2 = 90$, and slower collection, $20 \times 14 = 280$. *Why:* most of the latest cash drain comes from slower collection, not from growth.

#### Step 6: Test the snapshot

A year-end balance can be unusual in either direction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 200" role="img" aria-label="A balance over four quarter-ends. It peaks in the third quarter and drops at year-end, well below the four-quarter average." style="max-width:100%;height:auto" fill="currentColor">  
<title>Year-end snapshot versus typical balance (svg_diagram)</title>  
<line x1="50" y1="170" x2="470" y2="170" stroke="currentColor" stroke-width="1" />  
<polyline points="80,100 180,80 280,40 380,140" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="90" x2="420" y2="90" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<circle cx="80" cy="100" r="4" />  
<circle cx="180" cy="80" r="4" />  
<circle cx="280" cy="40" r="5" />  
<circle cx="380" cy="140" r="5" />  
<text x="280" y="25" text-anchor="middle" font-size="13">Seasonal peak</text>  
<text x="395" y="145" font-size="13">Year-end</text>  
<text x="428" y="94" font-size="13">Average</text>  
<text x="80" y="190" text-anchor="middle" font-size="12">Q1</text>  
<text x="180" y="190" text-anchor="middle" font-size="12">Q2</text>  
<text x="280" y="190" text-anchor="middle" font-size="12">Q3</text>  
<text x="380" y="190" text-anchor="middle" font-size="12">Q4</text>  
</svg>

**Seasonal snapshot (svg_diagram):** the Q4 dot is the only one an annual balance sheet shows.

| Alder receivables | Q1 | Q2 | Q3 | Q4 (year-end) | Average |
| --- | --- | --- | --- | --- | --- |
| Year 1 | 290 | 300 | 310 | 300 | 300 |
| Year 3 | 850 | 880 | 920 | 910 | 890 |

Average-based DSO went from 30 to $890 / 14 \approx 63.6$, giving about $890 - (30 \times 14) = 470$ at stake. This is close to 490, so the year-end figure is representative here. *Why:* compare average with average and year-end with year-end.

#### Step 7: Check the estimate

|  | Year 1 | Year 3 |
| --- | --- | --- |
| Receivables before allowance | 315 | 928 |
| Bad-debt allowance | 15 | 18 |
| Allowance as share of receivables | 4.8% | 1.9% |
| Receivables more than 90 days old | 5% | 22% |

Older debts usually carry more risk, yet the allowance share fell. At the Year 1 rate, the Year 3 allowance would be about 44, not 18. Receivables and cumulative pre-tax profit would then be about 26 lower.

This is a **forensic red flag**: a pattern that demands an explanation. It does not prove wrongdoing. Accounting standards (GAAP or IFRS) require judgment in estimates, so a company's claim of compliance does not settle whether the judgment was sound.

```mermaid
flowchart TD
    A["Compare net profit with operating cash flow"] --> B["Compare balance growth with sales or COGS growth"]
    B --> C{"Which balance broke pace?"}
    C -->|"Receivables"| D["Collections: check DSO"]
    C -->|"Inventory"| E["Stock: check DIO"]
    C -->|"Payables"| F["Supplier terms: check DPO"]
    D --> G["Price the change in days"]
    E --> G
    F --> G
    G --> H["Compare year-end with quarterly average"]
    H --> I["Question estimates and timing"]
```

Run all three branches, because a company can have more than one trap, or none.

### Faded Example

Birch is another retailer. Fill each blank.

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 3,650 | 4,015 | 4,380 |
| COGS | 2,190 | 2,409 | 2,628 |
| Net profit | 180 | 200 | 220 |
| Depreciation | 60 | 60 | 60 |
| Receivables | 100 | 110 | 120 |
| Inventory | 540 | 726 | 1,080 |
| Payables | 270 | 297 | 324 |

| Inventory by quarter-end | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| Year 1 | 600 | 660 | 780 | 540 |
| Year 3 | 1,300 | 1,450 | 1,890 | 1,080 |

The expense for writing down old stock was 22 in Year 1 and 5 in Year 3. Over the same period, stock more than a year old increased.

> [!question] Complete the diagnosis
>
> 1. From Year 1 to Year 3, sales and COGS grew 20%. Inventory grew ____%, and payables grew ____%.
> 2. DIO was 90 days in Year 1. In Year 3 it was ____ days.
> 3. Year-end cash at stake is ____.
> 4. Year 3 operating cash flow is $220 + 60 -$ ____ (receivables) $-$ ____ (inventory) $+$ ____ (payables) $=$ ____.
> 5. Using quarterly averages, Year 1 DIO is ____, Year 3 DIO is ____, and cash at stake is ____.
> 6. What should you ask about the write-down?

> [!check]- Answer & Why
>
> 1. Inventory grew **100%** and payables **20%**. Only inventory broke pace.
> 2. Daily COGS is $2{,}628 / 365 = 7.2$, so DIO is $1{,}080 / 7.2 =$ **150 days**. The trap is **stock**.
> 3. $(150 - 90) \times 7.2 =$ **432**.
> 4. $220 + 60 - 10 - 354 + 27 =$ **−57**. These are the changes from Year 2 to Year 3. The company reports a profit while operations consume cash.
> 5. Year 1 average stock is 645, giving **107.5 days**. Year 3 average stock is 1,430, giving about **199 days**. Cash at stake is $1{,}430 - (107.5 \times 7.2) =$ **656**. The year-end snapshot understates the typical tie-up. Peak stock reaches 1,890.
> 6. Ask why the write-down fell while old stock rose. Request stock ages and recent selling prices. If stock is worth less than its recorded cost, both inventory and profit may be overstated. The pattern alone does not prove it.

### Boundary Conditions & Failure Modes

| Situation | How the shortcut can mislead | What to do |
| --- | --- | --- |
| The baseline year was unusual | The cash estimate is too high or too low | Compare several years and explain the choice |
| The business adds store credit or changes what it sells | Days may change for a deliberate reason | Ask whether the new pattern earns enough and collects as promised |
| It buys another business late in the year | Balances include the new business, but sales include only a few weeks of it | Separate the acquired amounts |
| Sales are shrinking | Falling balances can lift operating cash flow for a while | Check days as well as cash |
| The cycle peaks between quarter-ends | A quarterly average still misses the peak | Request monthly balances |
| Subscription software bills once a year | Cash and deferred revenue jump in the billing month | Compare the same month across years and follow revenue as it is earned |

The cash-at-stake figure is an estimate of the difference from a baseline. It does not promise that the money can be recovered. This drill covers cash stuck in balances; how profit responds when sales change belongs to the next unit.

**Three beliefs to drop**

| Belief | Counterexample |
| --- | --- |
| "Net profit is cash generated." | Alder earned 300 and generated 6 from operations. |
| "Fast sales growth proves each sale is good business." | Alder grew 40% while collecting much more slowly. Growth does not show that sales pay back in cash. |
| "GAAP compliance rules out manipulation." | Estimates and payment timing leave room to shape what a reader sees, even when entries are recorded under the rules. |

### Exit Check (Unassisted Problem & Transfer)

#### Problem: Cedar

|  | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Sales | 7,300 | 8,760 | 10,220 |
| COGS | 5,110 | 6,132 | 7,154 |
| Net profit | 240 | 290 | 330 |
| Depreciation | 100 | 120 | 140 |
| Receivables | 100 | 120 | 140 |
| Inventory | 700 | 840 | 980 |
| Payables | 840 | 840 | 588 |
| Operating cash flow | not shown | 250 | 58 |

| Payables by quarter-end | Q1 | Q2 | Q3 | Q4 |
| --- | --- | --- | --- | --- |
| Year 1 | 830 | 850 | 840 | 840 |
| Year 3 | 600 | 610 | 590 | 588 |

> [!question] Unassisted diagnosis  
> Name the trap. Estimate the cash at stake, explain the gap between Year 3 profit and operating cash flow, and decide whether the year-end figure is representative. What can the statements not tell you?

> [!check]- Answer & Why  
> **Trap: supplier terms.** COGS rose 40% from Year 1 to Year 3, but payables fell 30%. Receivables stay at 5 days and inventory at 50 days, so their growth is in step with the business. DPO fell from 60 to 50 to **30 days**.
>
> **Cash at stake:** $(60 - 30) \times 19.6 =$ **588**.
>
> **Year 3 bridge:** $330 + 140 - 20 - 140 - 252 = 58$. The terms belong on the cash-flow statement through the fall in payables.
>
> **Snapshot:** Year 3 average payables are 597, or about 30.5 days, so year-end is representative. The average-based estimate is about $(60 \times 19.6) - 597 = 579$.
>
> **Unknown:** the statements do not say why DPO fell. Suppliers may have tightened credit, or Cedar may have chosen to pay early for a discount. Check supplier terms and the discounts received.

#### Transfer: the sudden cash improvement

Elm, a garden-supply retailer, reports net profit of 200 and depreciation of 30 in both years. Operating cash flow jumped from 230 to 600. Receivables and inventory did not change. Annual COGS is 3,650. Last year-end payables were 420. This year's quarter-end payables were 410, 400, 420, and **790**. Management says the accounts comply with GAAP and that cash generation has transformed.

> [!question] Is the improvement real?  
> Explain the jump, estimate the unusual cash amount, and name the evidence you would request.

> [!check]- Answer & Why  
> Payables rose by $790 - 420 = 370$, which equals the jump from 230 to 600. Daily COGS is 10, so year-end DPO is **79 days**. The first three quarters average 410, or **41 days**.
>
> About **370** of cash appears to be held by paying suppliers later at year-end. This may reverse next quarter, so it should not be treated as a lasting improvement.
>
> Request next quarter's payments, supplier agreements, purchase dates, and due dates. A late seasonal purchase or newly negotiated terms could explain the spike. Recording an unpaid bill correctly can comply with GAAP while the year-end cash picture still misleads.

### Retention Anchors

**Decision triggers**

- Profit rises while operating cash flow stalls: compare each balance with its activity.
- Cash flow jumps without a matching profit change: check payables first, then the other balances.
- A seasonal company reports one comfortable year-end balance: request the quarterly or monthly path.

**Invariants**

- Receivables pair with sales. Inventory and payables pair with COGS.
- Compare year-end with year-end, and average with average.
- A higher asset balance uses cash in the indirect method. A higher payable balance holds cash.

**Common error traps**

- Calling every large increase a problem before adjusting for growth.
- Stopping after finding the first trap.
- Treating a high DPO as automatically healthy.
- Treating a red flag as proof.

**Next Steps:** You can now locate cash stuck in balances. The next unit asks why profit can fall much faster than sales.
