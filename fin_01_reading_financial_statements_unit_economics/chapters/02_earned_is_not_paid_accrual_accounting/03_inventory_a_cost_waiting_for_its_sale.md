## Inventory: A Cost Waiting for Its Sale

### Advance Organizer

**Where you are:** Chapter 2, *Earned Is Not Paid*. You have seen that revenue counts when goods are delivered, even if the cash arrives earlier or later. This unit applies the same timing idea to **costs**.

**What you already have:**

- The **income statement** is the scorecard for a period.
- The **balance sheet** lists what a company has, and who has a claim on it, at one instant.
- A **running tally** follows: opening + increases − decreases = closing.

**The problem solved:** A shop pays for goods in one month and sells them over several. Which month should carry the cost?

**Two terms first:**

- A **retailer** buys finished goods and resells them.
- **Inventory** is goods bought for sale that have not yet been sold. Shop workers often call it "stock". Here that means goods on a shelf, not the "balance at an instant" meaning of *stock*.

> [!question] Entry Prediction  
> A shop starts the month with 10 backpacks that cost $20 each. It buys 100 more at $20 each and sells 30 at $35 each. It also pays $250 for rent and wages. All buying, selling and paying is done in cash during the month, apart from the 10 bags bought earlier.
>
> Commit to one answer:
>
> - **A.** Loss of $1,200, and cash falls by $1,200.
> - **B.** Profit of $200, and cash falls by $1,200.
> - **C.** Profit of $200, and cash rises by $200.

> [!check]- Answer & Why  
> **B.** Profit counts the cost of only the **30 bags sold**. Cash counts payment for all **100 bags bought**. A treats buying as using up. C assumes profit and cash always move together.

### Concrete-to-Abstract Model

#### Follow one bag

| Moment | Cash | Inventory | Income statement |
| --- | --- | --- | --- |
| Shop buys the bag | ($20) | up $20 | nothing |
| Bag sits on the shelf | no change | stays $20 | nothing |
| Shop sells it for $35 | up $35 | down $20 | revenue $35, cost $20, gross profit $15 |

When the shop buys the bag, it swaps $20 of cash for a $20 bag. Both are **assets**. Nothing has been used up, so there is no expense yet.

The cost is **stored** in inventory. When the bag leaves with a customer, the stored $20 moves to the income statement as **cost of goods sold (COGS)**.

This is **matching costs to sales**: the cost of a sold item is counted in the same period as the revenue from selling it.

#### The whole month as a picture

```mermaid
flowchart LR
    O["Opening inventory<br/>10 bags: $200"] --> A
    P["Purchases<br/>100 bags: $2,000"] --> A
    A["Goods the shop could sell<br/>110 bags: $2,200"]
    A -->|"30 sold"| C["Cost of goods sold: $600<br/>(income statement)"]
    A -->|"80 unsold"| E["Closing inventory: $1,600<br/>(balance sheet asset)"]
    R["Revenue: $1,050"] -->|"add"| G["Gross profit: $450"]
    C -->|"subtract"| G
```

Every dollar of the $2,200 goes to one of two places: **used up** (COGS) or **still on hand** (closing inventory).

#### The invariant

The running tally for inventory is:

$$
\text{Closing} = \text{Opening} + \text{Purchases} - \text{COGS}
$$

Rearrange it to find the unknown:

$$
\text{COGS} = \text{Opening} + \text{Purchases} - \text{Closing}
$$

For the backpacks: $200 + 2{,}000 - 1{,}600 = 600$. As a check, 30 bags × $20 = $600.

In this unit, every bag costs the same $20 and each purchase is paid for in cash when it arrives. Changing prices and later payment would need extra steps.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one month, three statements

**Step 1. Find COGS.** $200 + 2{,}000 - 1{,}600 = 600$.  
*Why:* only goods that left the shelf count against this month's sales.

**Step 2. Build the income statement.**

| Income statement (month) | Amount |
| --- | --- |
| Revenue (30 × $35) | $1,050 |
| Cost of goods sold | ($600) |
| Gross profit | $450 |
| Operating expenses (rent, wages) | ($250) |
| Operating profit and net profit* | **$200** |

*This example has no interest or tax.

*Why:* rent and wages paid for this month's running of the shop, so they count now.

**Step 3. Track the cash.**

| Cash-flow statement (month) | Amount |
| --- | --- |
| Cash from customers | $1,050 |
| Cash paid for inventory | ($2,000) |
| Cash paid for rent and wages | ($250) |
| Operating cash flow | **($1,200)** |

*Why:* cash leaves when the shop pays, whether or not the bags have sold. Investing and financing cash flows are zero here.

**Step 4. Link the three statements.**

| Statement | What it shows |
| --- | --- |
| Income statement | $600 of bag cost used up |
| Balance sheet | inventory up from $200 to $1,600; cash $1,200 lower than at the start |
| Cash-flow statement | $2,000 paid for bags |

Profit is $200 and operating cash flow is ($1,200). The $1,400 gap is exactly the **growth in inventory**: $1{,}600 - 200 = 1{,}400$. So **net profit is not the same as cash generated**.

#### Faded practice: the shelf shrinks

A phone-case shop, with all amounts in cash:

| Item | Amount |
| --- | --- |
| Opening inventory | $500 |
| Purchases | $900 |
| Closing inventory | $200 |
| Revenue | $1,800 |
| Operating expenses | $300 |

> [!question] Your turn  
> Step 1 is set up: COGS = 500 + 900 − ___. Finish it. Then find operating profit and operating cash flow, and explain the gap.

> [!check]- Answer & Why
>
> - COGS = 500 + 900 − 200 = **$1,200**
> - Operating profit = 1,800 − 1,200 − 300 = **$300**
> - Operating cash flow = 1,800 − 900 − 300 = **$600**
>
> Cash beats profit by $300 because inventory fell by $300. The shop sold some goods it had paid for earlier. Their cost counts against profit now, but no cash leaves for them now.

#### Misconception repair: "Buying stock is an expense on the day it is paid for"

Test that rule on the backpacks. Suppose next month the shop buys nothing, sells all 80 remaining bags at $35 and pays $250 in operating expenses.

| Profit under each rule | Month 1 | Month 2 |
| --- | --- | --- |
| Wrong: expense when paid | ($1,200) | $2,550 |
| Right: expense when sold | $200 | $950 |

The wrong rule shows a disastrous month followed by a brilliant one. It charges Month 1 for bags that Month 2 sells, so Month 2's sales appear to cost nothing. Yet each bag earned the same $15 of gross profit in both months.

**Repair:** paying changes cash. **Selling** turns the stored cost into an expense.

#### Statement anomaly: growth that deserves questions

| Retailer | Quarter 1 | Quarter 2 |
| --- | --- | --- |
| Revenue | $10,000 | $15,000 |
| COGS | $6,000 | $9,000 |
| Operating expenses | $3,000 | $3,500 |
| Net profit (no interest or tax) | $1,000 | $2,500 |
| Closing inventory (Quarter 1 opened at $4,000) | $4,000 | $12,000 |
| Operating cash flow (all in cash) | $1,000 | ($5,500) |

Revenue rose 50% and profit rose 150%, but inventory tripled and cash drained. For Quarter 2, purchases were $9{,}000 + 12{,}000 - 4{,}000 = 17{,}000$.

This is a **red flag**, meaning a reason to investigate, not proof of trouble. The shop may be stocking up for a busy season. Ask:

1. Are the extra goods likely to sell, and at what price?
2. Was the closing inventory actually counted and priced correctly?

**Why the count matters:** the formula trusts the closing figure. Record it $1,000 too high and COGS comes out $1,000 too low, so profit comes out $1,000 too high. Cash does not change. Neat, professional-looking statements can still flatter profit.

**Why growth is not enough:** also check **unit economics**, meaning what one unit brings in compared with what it costs. A bag bought for $20 and sold for $18 loses $2. Selling more of them raises revenue and deepens the loss.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why did paying for 100 backpacks not lower Month 1's profit by $2,000?

> [!check]- Answer & Why  
> Payment exchanged one asset (cash) for another (inventory). Only the 30 bags sold were used up in earning the month's revenue, so only their $600 cost counted. The unsold cost stays on the balance sheet until those bags leave.

> [!question] 2. Transfer to a new company  
> A headphone store reports the following, with all sales and payments in cash and no interest or tax:
>
| Item | Amount |
| --- | --- |
| Opening inventory | $3,000 |
| Purchases | $8,000 |
| Closing inventory | $6,000 |
| Revenue | $7,500 |
| Operating expenses | $1,500 |
>
> (a) Find COGS, net profit and operating cash flow.  
> (b) A recount shows closing inventory is really $5,200. What changes?  
> (c) What would you investigate?

> [!check]- Answer & Why  
> **(a)** COGS = 3,000 + 8,000 − 6,000 = **$5,000**. Net profit = 7,500 − 5,000 − 1,500 = **$1,000**. Operating cash flow = 7,500 − 8,000 − 1,500 = **($2,000)**.
>
> **(b)** COGS becomes **$5,800** and net profit falls to **$200**. Operating cash flow stays ($2,000), because a recount moves no money. The $800 of goods is no longer on hand, so the formula counts it among the goods that left.
>
> **(c)** Ask where the $800 of goods went (miscounted, broken, stolen or sold without being recorded), why the first count was higher, and why inventory grew so much compared with sales.

### Retention Anchors

**Core primitives**

- **Inventory:** a cost stored as an asset.
- **COGS:** opening inventory + purchases − closing inventory.
- **Matching:** the cost of an item counts when its sale counts.

**Causal edges**

- Buy and pay → cash down, inventory up, profit unchanged.
- Sell → inventory down, COGS up, revenue recorded.
- Inventory grows → cash trails profit, *when all else is paid and collected in cash*.
- Inventory shrinks → cash runs ahead of profit, under the same condition.
- Closing inventory overstated → COGS understated → profit overstated.

**Boundary conditions**

- "Goods that left" may include stolen or broken items, so the formula's result can contain more than sales.
- If customers pay later or in advance, that creates a second gap between profit and cash.
- Rising inventory can be sensible preparation or a warning. The numbers tell you to ask, not which answer is true.
