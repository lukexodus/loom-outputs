## Revenue Pulled Forward

### Advance Organizer

**Where you are.** The last unit showed that accounting judgment can make profit rise while cash stays flat. This unit applies that idea to the top line, **revenue**, and asks whether this quarter's sales really belong to this quarter.

**What you bring:**

- **Judgment (ch07.it01):** the accounting rules leave room for estimates, and estimates move profit.
- **Receivable days (ch04.it01):** the number of days of sales that customers still owe.
- **Cash before revenue (ch02.it02):** cash and revenue can arrive in different periods. Revenue can also come first (ch02.it01, *booked, not banked*).

**The problem this solves.** A company reports a great quarter. You need to tell whether customers wanted more, or whether the company moved later sales into now.

All companies below are invented. Tax and interest are left out, and each quarter has 90 days.

> [!question] Entry Prediction  
> A manufacturer usually ships 50,000 units a quarter to a **distributor** (a middle company that buys goods and resells them to stores). In the last week of the year it ships 20,000 extra units and gives extra time to pay. Shoppers buy no more than usual.
>
> Compared with a normal quarter, what happens to (a) operating cash flow this quarter, (b) receivable days, and (c) sales next quarter?

> [!check]- Answer & Why  
> **(a) Cash is about unchanged** if the company shipped from existing stock. The extra units have been billed but not paid for.
>
> **(b) Receivable days rise**, because the extra sales are all still unpaid at quarter end.
>
> **(c) Sales fall below normal.** The distributor already holds goods it has not sold, so it orders less. If you predicted "next quarter is normal," you treated the extra shipment as new demand.

### Concrete-to-Abstract Model

#### The grounded case: Brightbrew

Brightbrew makes coffee makers. It sells each one to a distributor for $50, and each costs $30 to make. That $30 is a **variable cost** (it rises with each unit). Other operating expenses are **fixed** at $600,000 a quarter.

| Units | Q3 | Q4 | Next Q1 |
| --- | --- | --- | --- |
| Brightbrew ships (and reports as sales) | 50,000 | **70,000** | **30,000** |
| Shoppers buy | 50,000 | 50,000 | 50,000 |
| Change in unsold stock at distributor | 0 | +20,000 | −20,000 |

This is **channel stuffing**: pushing more goods into a reseller than it can sell in the usual time, often near the end of a period. The inducements are typically longer payment time, discounts, or permission to send goods back. Here, the extra units get 120 days to pay instead of 45.

In the picture, **the seller books both** shipments. One **sale reaches shoppers**. The other **stalls at the distributor**, where **unsold boxes pile up**.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Side-by-side comparison: on the left, boxes flow from a factory through a distributor to shoppers; on the right, the same boxes accumulate unsold in the distributor's warehouse.](Attachments/ch07_it02_v1.jpg)
*The shipments look the same when they leave the seller. The difference is whether shoppers ever pull them through.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

#### The structure

```mermaid
flowchart TD
    A["Q4 push: 20,000 extra units on long payment terms"]
    A --> B["Q4 revenue and profit rise"]
    A --> C["Q4 receivables rise, cash does not"]
    A --> D["Distributor holds unsold units"]
    D --> E["Q1 orders fall"]
    E --> F["Q1 revenue and profit drop"]
    C --> G["Q1 old balance still unpaid, receivable days jump"]
    E --> G
```

#### The invariant

Cash collected from customers is tied to revenue through the balance sheet:

$$
\text{Cash from customers} = \text{Revenue} - \text{increase in receivables} + \text{increase in deferred revenue}
$$

Recording a sale raises revenue. If nobody has paid, receivables rise by the same amount and **cash does not move**. And if shoppers' demand is unchanged, pulling a sale forward **moves** revenue between quarters without creating any.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Brightbrew through three statements

**Step 1: Income statement.** *Why start here? This is where the good news appears.*

| ($ thousands) | Normal quarter | Q4 with push | Q1 after |
| --- | --- | --- | --- |
| Revenue | 2,500 | 3,500 | 1,500 |
| Cost of goods sold | 1,500 | 2,100 | 900 |
| Gross profit | 1,000 | 1,400 | 600 |
| Fixed operating expenses | 600 | 600 | 600 |
| **Operating profit** (here also net profit) | **400** | **800** | **0** |

Revenue rose 40%, but profit rose 100%. This is **operating leverage**: fixed costs stayed put, so every extra $20 of contribution per unit went straight to profit. The degree of operating leverage is $1{,}000 / 400 = 2.5$, and $2.5 \times 40\% = 100\%$.

It works in reverse too. Break-even is $600{,}000 / 20 = 30{,}000$ units, exactly what Brightbrew ships in Q1.

**Step 2: Balance sheet.** *Why? A sale with no cash must be sitting somewhere.*

| ($ thousands) | Start of Q4 | End Q4, normal | End Q4, with push | End Q1 |
| --- | --- | --- | --- | --- |
| Cash | 700 | 1,100 | 1,100 | 1,000 |
| Receivables | 1,250 | 1,250 | **2,250** | **1,750** |
| Inventory | 900 | 900 | 300 | 900 |
| **Total assets** | **2,850** | **3,250** | **3,650** | **3,650** |
| Accounts payable | 500 | 500 | 500 | 500 |
| Equity | 2,350 | 2,750 | 3,150 | 3,150 |
| **Liabilities + equity** | **2,850** | **3,250** | **3,650** | **3,650** |

The push shipped from stock, so inventory fell. In Q1, Brightbrew spends cash rebuilding it. The extra $1,000,000, shipped late in Q4 on 120 days, is still not due at the end of Q1.

**Step 3: Operating cash flow (indirect method).** *Why? It strips out profit that has not turned into cash.*

| ($ thousands) | Q4, normal | Q4, with push | Q1 |
| --- | --- | --- | --- |
| Net profit | 400 | 800 | 0 |
| (Increase) or decrease in receivables | 0 | (1,000) | 500 |
| (Increase) or decrease in inventory | 0 | 600 | (600) |
| **Operating cash flow** | **400** | **400** | **(100)** |

Profit doubled and cash did not change. **Net profit is not cash generation.**

**Step 4: Receivable days.** *Why? It scales the balance to the sales behind it.*

| Quarter end | Calculation | Days |
| --- | --- | --- |
| Normal | $1{,}250 \div (2{,}500 \div 90)$ | 45 |
| Q4 | $2{,}250 \div (3{,}500 \div 90)$ | about 58 |
| Q1 | $1{,}750 \div (1{,}500 \div 90)$ | 105 |

**The two-quarter verdict.** An honest Q4 and Q1 would give revenue of $5,000,000 and profit of $800,000. The pushed version gives exactly the same totals. Its cash flow so far is $300,000 instead of $800,000, because $500,000 more is still waiting to be collected. If the distributor sends goods back instead of paying, some of that profit disappears too.

#### Misconception repair: "A shipment is a real, final sale"

A shipment is a truck moving. A sale, under **GAAP** and **IFRS**, requires **control** of the goods to pass to the customer: the customer can now use or resell them and generally carries the rewards and risks of having them.

- If the distributor may **return** goods, the seller must estimate the returns and leave them out of revenue. That estimate is a judgment call.
- If a side promise says "pay only when you resell," there may be **no sale at all** yet.

**GAAP compliance does not rule out manipulation.** A push can follow the recognition rules, if control truly passed and returns were fairly estimated, and still mislead readers about demand. Hiding return rights or side promises to record revenue crosses into breaking the rules.

#### Second route: bill-and-hold

In a **bill-and-hold sale**, the seller bills the customer and records revenue while the goods **stay in the seller's own warehouse**. This can be legitimate. Control must have passed, and all four conditions below must hold.

| Condition | Plain test |
| --- | --- |
| Real reason for waiting | For example, the customer asked because its new store is not ready |
| Goods set apart | They are identified as this customer's |
| Ready to go | They could be transferred now |
| No redirecting | The seller cannot use them or send them to someone else |

On the statements it resembles stuffing: receivables up, recorded inventory down, no cash. The physical pile is inside the seller's own building.

#### Third route: unbilled revenue estimates

Some work is **earned over time** and recorded before any invoice is sent. The amount rests on an estimate of progress. It sits on the balance sheet as an asset, often labeled **unbilled receivables** or **contract assets**.

**Worked case: Ledgerline**, a software company, charges a fixed $1,000,000 for a setup project. Assume the contract qualifies for over-time recognition, with progress measured as:

$$
\text{Progress} = \frac{\text{cost spent so far}}{\text{expected total cost}}
$$

By the end of Q4 it has spent $240,000 in cash and billed nothing.

| ($ thousands) | Honest estimate | Optimistic estimate |
| --- | --- | --- |
| Expected total cost | 800 | 600 |
| Progress | 30% | 40% |
| Q4 revenue (= unbilled asset) | 300 | 400 |
| Q4 cost | 240 | 240 |
| Q4 gross profit | 60 | 160 |
| Q4 operating cash flow | (240) | (240) |

Changing one estimate added $100,000 of profit and **zero cash**.

It also flatters **unit economics** (what one customer or project earns). The project appears to keep 40% of its price rather than 20%. Suppose winning this client cost $250,000. The optimistic view shows $400,000 − $250,000 = +$150,000. The honest one shows $200,000 − $250,000 = −$50,000. Signing more such clients grows revenue and grows the losses. **High revenue growth does not validate unit economics.**

> [!question] Faded step: Ledgerline in Q1  
> In Q1 it becomes clear that total cost will be $800,000. Ledgerline spends another $320,000 (total spent: $560,000) and still bills nothing. It booked $400,000 of revenue in Q4.
>
> 1. Cumulative progress = 560 ÷ 800 = ?
> 2. Q1 revenue = revenue earned to date − revenue already booked = ?
> 3. Q1 gross profit = ?
> 4. Ending unbilled balance and Q1 operating cash flow = ?

> [!check]- Answer & Why
>
> 1. **70%**, so revenue earned to date is $700,000.
> 2. $700,000 − $400,000 = **$300,000**.
> 3. $300,000 − $320,000 = **a $20,000 loss**. Q1 absorbs the revenue that Q4 took early.
> 4. The unbilled balance is **$700,000**. Operating cash flow is **−$320,000**, which checks as −20 profit − 300 increase in the unbilled asset.
>
> Profit over both quarters is 160 − 20 = 140, the same as the honest path (60 + 80). The estimate changed **when** profit appeared, not how much the work had earned.

**Where to look:** billed receivables can seem normal while the unbilled balance swells. Add the two together before computing days.

#### Misconception repair: "Receivables outgrowing sales is just growth"

Test it with arithmetic. If Brightbrew's sales had grown 40%, spread evenly and on the same 45-day terms:

$$
\text{Expected receivables} = \frac{3{,}500}{90} \times 45 = 1{,}750
$$

Receivables would grow 40% and days would **stay at 45**. The actual balance was 2,250, up 80%. Growth explains the first $500,000 of the increase, but not the other $500,000.

Rising days is a **question, not a verdict**. Honestly longer terms, or ordinary sales bunched near the period end, can also raise it. "We grew" alone does not explain it.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In your own words: why can a quarter-end push raise profit sharply, leave operating cash flow unchanged, and then hurt the next quarter?

> [!check]- Answer & Why  
> **Profit rises** because revenue is recorded when control is judged to pass, and fixed costs do not rise with the extra units. **Cash is unchanged** because the extra sales are sitting in receivables. **The next quarter suffers** because the customer already holds the goods while end demand is the same, so it orders less. A complete answer links all three: income statement, balance sheet, and later demand.

> [!question] Apply it to a new company  
> Kestrel Home sells security cameras.
>
| ($ thousands) | Q2 | Q3 |
| --- | --- | --- |
| Revenue | 1,800 | 2,340 |
| Cost of goods sold | 1,080 | 1,404 |
| Fixed operating expenses | 450 | 450 |
| Net profit | 270 | 486 |
| Receivables, end | 900 | 1,440 |
| Inventory, end | 600 | 276 |
| Accounts payable, end | 300 | 300 |
>
> Q3 revenue includes $540,000 billed for cameras still in Kestrel's warehouse. Kestrel proposed the delay, and it may ship those cameras to other buyers.
>
> 1. Compare receivable days and compute Q3 operating cash flow.
> 2. Should the $540,000 be Q3 revenue? Restate Q3 profit.
> 3. Suppose the customer takes these cameras in Q4, orders that much less, and its usual need is $1,800,000 a quarter. Predict Kestrel's Q4 profit.

> [!check]- Answer & Why  
> **1.** Days go from $900 \div (1{,}800 \div 90) = 45$ to $1{,}440 \div (2{,}340 \div 90) \approx 55$. Revenue grew 30% and receivables 60%. Q3 operating cash flow is 486 − 540 + 324 = **$270,000**, no higher than Q2's profit level despite 80\% more profit. (With steady balances in Q2, its cash flow was also $270,000.)
>
> **2. No.** Kestrel can redirect the goods, which fails a required condition. Its having proposed the delay also casts doubt on the reason for waiting. Remove revenue of 540 and cost of 324: Q3 revenue is 1,800 and profit **270**. Receivables return to 900 and inventory to 600. Cash does not change, because none was ever received for these goods. The whole apparent improvement came from the held cameras.
>
> **3.** Q4 revenue is 1,800 − 540 = 1,260. Gross profit at 40% is 504, less fixed costs of 450, giving **$54,000**. A 30% drop in revenue from the usual level cuts profit by 80% because of operating leverage.

### Retention Anchors

**Core primitives**

| Pattern | What happens | Signature to trace |
| --- | --- | --- |
| Channel stuffing | Excess goods pushed to a reseller | Receivables and days up, weaker later orders |
| Bill-and-hold | Billed goods stay with the seller | Receivables up, recorded inventory down, goods still on site |
| Unbilled revenue estimate | Progress is recorded before invoicing | Unbilled asset up, later revenue and margin squeezed |

**Causal edges**

- Revenue recorded without payment → receivables or unbilled assets rise → profit runs ahead of cash.
- Fixed costs unchanged → extra recorded sales raise profit by a larger percentage.
- Same end demand → revenue taken now is missing later.
- More optimistic progress estimate → more profit now, no extra cash.

**Boundary conditions**

- Shipping does not by itself make a sale. Control, return rights and side promises matter.
- Bill-and-hold and unbilled revenue can both be fully legitimate.
- Rising receivable days calls for an explanation; it does not prove fraud.
- Following GAAP or IFRS does not guarantee that a quarter shows lasting demand.
