## Full Warehouse, Empty Account: Inventory Days

### Advance Organizer

**Where you are:** Chapter 4 is about places where cash gets stuck. The last unit covered cash stuck with customers who haven't paid. This one covers cash stuck on the shelf.

**What you bring:**

- *Receivable days* measure how many days of average sales are still uncollected.
- *Inventory* is a cost stored as an asset until the goods are sold, when it becomes *cost of goods sold* (COGS).

**The problem solved:** A company can report rising sales and rising profit while its bank balance shrinks. You will learn to measure how long stock sits, and to tell stock bought for coming demand from stock that has stopped selling.

> [!question] Entry Prediction  
> A kitchen retailer's sales rose 50% this year. Net profit rose from $60,000 to $105,000. Stock in the warehouse tripled, from $120,000 to $360,000.  
> Did its day-to-day operations **add** cash or **use** cash? Commit to an answer and one reason.

> [!check]- Answer & Why  
> Operations **used** $70,000. Profit counts the cost of goods only when they are *sold*. Cash leaves when they are *bought and paid for*. The extra goods on the shelf absorbed more cash than the profit brought in.

### Concrete-to-Abstract Model

#### Start with one shelf

You hold 100 blenders that cost $40 each, and you sell 2 a day. The shelf would last $100 / 2 = 50$ days.

In dollars, that is $4,000 of stock divided by $80 of cost leaving per day, again **50 days**.

This is **days inventory outstanding (DIO)**, or "inventory days": how many days the current stock would last at the year's average rate of selling, measured at cost.

$$
\text{DIO} = \frac{\text{closing inventory}}{\text{COGS for the year} / 365}
$$

The bottom uses COGS, not revenue, because inventory is recorded at **cost**. Revenue includes your markup, so dividing by it would make stock seem to move faster than it does.

This unit uses the year-end (closing) balance. Some analysts average the opening and closing balances, so compare companies only on the same basis.

#### The case: Copperpot Kitchen (fictional)

All figures are in $ thousands. Parentheses mean negative amounts.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,200 | 1,800 |
| Cost of goods sold | (730) | (1,095) |
| **Gross profit** | **470** | **705** |
| Operating expenses (including depreciation) | (380) | (555) |
| **Operating profit** | **90** | **150** |
| Interest and tax | (30) | (45) |
| **Net profit** | **60** | **105** |

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 100 | 60 |
| Accounts receivable | 40 | 50 |
| Inventory | 120 | 360 |
| Equipment, net | 200 | 220 |
| **Total assets** | **460** | **690** |
| Accounts payable | 90 | 135 |
| Loan | 100 | 180 |
| Equity | 270 | 375 |
| **Liabilities + equity** | **460** | **690** |

| Cash flow statement | Year 2 |
| --- | --- |
| Net profit | 105 |
| Add back depreciation (non-cash) | 30 |
| Increase in inventory | (240) |
| Increase in receivables | (10) |
| Increase in payables | 45 |
| **Operating cash flow** | **(70)** |
| Equipment bought (investing) | (50) |
| New borrowing (financing) | 80 |
| **Change in cash** | **(40)** |

Without the $80,000 loan, the $100,000 opening cash could not have covered the $120,000 used by operations and equipment. Free cash flow was $-70 - 50 = -120$.

#### Derive the days

| Step | Year 1 | Year 2 | Why |
| --- | --- | --- | --- |
| Daily COGS | 730 / 365 = 2 | 1,095 / 365 = 3 | Cost leaving the shelf per day |
| DIO | 120 / 2 = **60 days** | 360 / 3 = **120 days** | Stock divided by daily outflow |

Now split the $240,000 rise. At the old 60 days, Year 2's faster selling would need $60 \times 3 = 180$ of stock.

- **$60,000** of the rise (120 to 180) matches the higher sales pace.
- **$180,000** (180 to 360) comes from goods staying longer.

#### The structure

```mermaid
flowchart LR
    C["Cash"] -->|"pay supplier"| I["Inventory (asset)"]
    I -->|"sold"| G["COGS (expense)"]
    G --> P["Profit"]
    I -->|"loses value"| W["Write-down (expense, no new cash)"]
    W --> P
    I -->|"just sits"| S["Cash stays stuck, profit untouched"]
```

**Invariant:**

$$
\text{Closing stock} = \text{opening} + \text{purchases} - \text{cost of goods sold} - \text{write-downs}
$$

Here COGS means the cost of the goods actually sold. Copperpot bought $360 - 120 + 1{,}095 = 1{,}335$ of goods and sold only 1,095 of them.

The "just sits" arrow is the trap. Unsold stock creates **no expense by itself**, so the income statement can look healthy while cash is tied up.

### Worked → Faded Practice + Misconception Repair

#### Worked example: where are the extra days?

A company-wide DIO is a blend. Break it into product lines.

| Product line | Stock | COGS for year | Daily COGS | DIO |
| --- | --- | --- | --- | --- |
| Blenders and kettles | 168 | 1,022 | 2.8 | **60 days** |
| Soda makers | 192 | 73 | 0.2 | **960 days** |
| **Total** | **360** | **1,095** | **3.0** | **120 days** |

**Step 1: Locate.** The core line still turns in 60 days. The problem is soda makers.

**Step 2: Test whether it is still selling.** Of the soda makers' $73,000 in annual COGS, only $3,000 fell in the last quarter. Demand has nearly stopped, so even 960 days is too hopeful.

**Step 3: Check the units.** Each soda maker cost $40 and lists at $64, an apparent $24 gross profit. There are 4,800 on the shelf, and the last quarter sold just 75. At that pace they would last 16 years.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Cutaway water tank with clear water flowing out above a trapped layer of sludge, with a bracket showing that both count toward the total level.](Attachments/ch04_it02_v1.jpg)
*The total level counts both what flows and what is stuck.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

In the picture, the water level is the inventory balance, the outflow is COGS, and the sludge is stock that no longer sells. The analogy breaks in two places. Stock is made of distinct items, so you can identify the stuck ones by product and age. Stuck goods can also often be cleared at a lower price.

#### Write-downs: when the recorded cost is no longer true

**Obsolescence** means stock loses value because it is outdated, replaced, out of fashion or expired.

A **write-down** lowers the recorded amount of stock when it can no longer bring in what it cost. The general rule is to carry inventory at the lower of its cost and its **net realizable value**: expected selling price minus the costs of finishing and selling it. (Some US methods use a somewhat different test.)

**Step 4: Value the soda makers.** A clearance price of $28, less $3 selling cost, gives $25 per unit against a $40 cost.

$$
(40 - 25) \times 4{,}800 = \$72{,}000 \text{ write-down}
$$

**Step 5: Trace all three statements.** Here the write-down is included in the COGS line, and tax is held unchanged to keep the example simple.

| Year 2 item ($ thousands) | Before | After | Linkage |
| --- | --- | --- | --- |
| Gross profit | 705 | 633 | Expense rises by 72 |
| Net profit | 105 | 33 | Falls by 72 |
| Inventory | 360 | 288 | Asset falls by 72 |
| Equity | 375 | 303 | Less retained profit |
| Add-back for write-down | 0 | 72 | Non-cash expense |
| Operating cash flow | (70) | (70) | **Unchanged** |

Cash check: $33 + 30 + 72 - 240 - 10 + 45 = -70$. The balance sheet also still balances at 618 on each side.

The cash was spent when the goods were paid for. The write-down **admits** that part of it will not come back.

#### Why this is a forensic issue

Gross margin (gross profit as a percent of revenue) was about 39% in both years, so the unit economics *looked* steady. After the write-down, Year 2's margin is about 35%.

Accounting standards (GAAP and IFRS) require write-downs, but the expected selling price is an **estimate**. An optimistic estimate delays the expense. Following the required format does not prove the judgment is right, and knowingly ignoring evidence of lost value breaks the rules.

| Red flag | What it may mean | What to check |
| --- | --- | --- |
| DIO climbs while margin holds steady | Old stock not yet written down | Stock by age and product line |
| Profit positive, operating cash negative | Cash absorbed by the balance sheet | Which cash-flow line absorbed it |
| Inventory allowance (the set-aside for lost value) shrinks as stock ages | Estimate has become more optimistic | The notes to the statements |
| Huge write-down, then unusually rich margins | Estimate may have been too harsh, shifting profit to later | Sale prices of written-down goods |

A related difference: IFRS requires a write-down to be reversed if value recovers, up to original cost. US GAAP does not allow that reversal.

#### Faded example: your turn

> [!question] Trailhead Outfitters  
> Figures are in $ thousands.
>
| Line | Stock | Annual COGS | Daily COGS |
| --- | --- | --- | --- |
| Hiking gear | 175 | 1,277.5 | 3.5 |
| Smart tents | 185 | 182.5 | 0.5 |
>
> Company DIO is $360 / 4 = 90$ days, up from 50. Hiking gear is at $175 / 3.5 = 50$ days. Smart tents have almost stopped selling. They can fetch 150 in total, with 15 of selling costs.
>
> Find (a) smart-tent DIO, (b) the write-down, and (c) its effect on net profit, inventory and cash, ignoring tax.

> [!check]- Answer & Why  
> **(a)** $185 / 0.5 = 370$ days. The whole company's rise from 50 days traces to this line.
>
> **(b)** Net realizable value is $150 - 15 = 135$, so the write-down is $185 - 135 = 50$.
>
> **(c)** Net profit falls by 50 and inventory falls by 50. Cash does not change, because the write-down records lost value and pays nobody.

#### Misconception repair

**"More inventory is strength, because it is an asset."**

An asset is expected to bring future value, and its recorded amount is not a promise. Copperpot's extra stock used cash, needed a loan, takes up space, and included goods worth less than they cost. More stock helps only if customers will buy it, at a price above cost, soon enough.

Three related traps appear in the same case:

| Claim | What Copperpot shows |
| --- | --- |
| "Net profit means cash came in." | Profit was 105, but operations used 70. |
| "50% sales growth proves the unit economics work." | A $24 profit per unit is earned only if the unit sells near list price. |
| "GAAP compliance rules out a flattering picture." | The size and timing of a write-down depend on estimates. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a write-down cut net profit sharply while leaving operating cash flow unchanged?

> [!check]- Answer & Why  
> It is an expense with no cash payment at that moment. It reduces profit and inventory together. On the cash-flow statement it is added back, because the cash left earlier, when the goods were paid for.

> [!question] 2. Transfer to new companies  
> Companies A and B each have annual COGS of 730 ($ thousands). Each saw inventory rise from 100 to 180.
>
> - **A** holds the extra 80 for a signed customer order shipping next month. Its other items sell as before.
> - **B** holds an extra 80 of an old e-bike battery with no sales in six months. It can sell the lot for 55, with 5 of selling costs. No write-down is recorded.
>
> Compute DIO before and after. Which stock is a warning, and what should B record?

> [!check]- Answer & Why  
> Daily COGS is $730 / 365 = 2$, so **both** went from 50 to 90 days. The ratio alone cannot separate them.
>
> **A** is stocking up for identified demand. Cash is still tied up, so check that the order is firm, profitable and likely to be paid.
>
> **B** holds stock that has stopped selling. Net realizable value is $55 - 5 = 50$, so it should record a write-down of $80 - 50 = 30$. Profit (ignoring tax) and inventory each fall by 30, and cash is unchanged. DIO becomes $150 / 2 = 75$ days on the old COGS, or about 72 if the 30 is included in COGS. That "improvement" happens without selling anything.

### Retention Anchors

**Core primitives**

- DIO = closing inventory ÷ (annual COGS ÷ 365).
- Obsolescence is lost usefulness or demand. A write-down records the lost value.

**Causal edges**

- Stock bought and paid for → cash leaves before any expense appears.
- Stock stays longer → DIO rises → more cash is tied up.
- Value drops below cost → write-down → profit, inventory and equity fall, with no new cash movement.

**Boundary conditions**

- Rising DIO is a question, not a verdict. Look for orders, recent sales and stock age.
- No single number of days is good for every business. Compare a company with its own history and with similar sellers.
- Very low DIO can also mean empty shelves and missed sales.
- A company average can hide one dead product line.
- A pure software subscription business may hold no inventory, so this measure may not apply.
