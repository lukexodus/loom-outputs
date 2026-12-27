## Income Statement: The Period's Scorecard

### Advance Organizer

**Where this fits.** The last unit showed a wholesaler that reported a profit and still ran out of cash. This unit opens up the statement that reported the profit. The balance sheet comes next.

**What you already have:**

- **Flow:** a flow measures activity *over a period*, unlike a balance, which is measured *at an instant*.
- **Percent of a base:** divide the part by the base, then multiply by 100.
- **Profit:** value earned minus value used up, which can differ from cash movement because of timing gaps.

**The problem solved.** "We sold $100,000" does not tell you whether the business made money. The **income statement** is a period's scorecard. It starts with what was earned and subtracts what was used up, in stages, so you can see *where* the money was made or lost.

> [!question] Entry Prediction  
> Lumen Lamps sold 2,000 lamps at $50 each this quarter and ended with $6,000 of profit after all costs. Suppose it had charged 10% less, sold the same number of lamps and had the same costs. Would the profit:
>
> **A.** fall by about 10%, **B.** fall by about half, or **C.** turn into a loss?
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **C.** The price cut removes $10,000 of sales value ($5 × 2,000 lamps). No cost falls with it, because Lumen still supplies 2,000 lamps and still pays its rent and staff. A $10,000 hole is bigger than a $6,000 profit. Once tax is worked through, the result is a $2,000 loss.

---

### Concrete-to-Abstract Model

#### The case: one quarter at Lumen Lamps

1. Sold 2,000 lamps at $50 each. Customers have paid $65,000 so far and promise to pay the other $35,000 later.
2. Those 2,000 lamps cost $30 each to buy from the supplier.
3. Shop rent for the quarter was $12,000.
4. Staff wages were $14,000.
5. Advertising was $4,000.
6. Interest on a bank loan was $2,000.
7. Tax is 25% of the profit left after interest (a made-up rate for this example).
8. The company borrowed another $20,000.
9. The owner took $3,000 out for personal use.

#### Sort each event

Three new terms do the sorting:

- **Revenue** (also called *sales*) is the value earned by supplying goods or services to customers during the period. A sale on credit counts, even before the cash arrives.
- **Cost of goods sold (COGS)** is what the items *that were sold* cost the business.
- **Operating expenses** are the other costs of running the business, such as rent, office or shop wages, and advertising.

| Event | Where it goes | Why |
| --- | --- | --- |
| 1. Lamp sales | Revenue: 2,000 × $50 = $100,000 | All of it was earned, including the unpaid $35,000 |
| 2. Cost of those lamps | COGS: 2,000 × $30 = $60,000 | This value left with the customers |
| 3, 4, 5. Rent, wages, advertising | Operating expenses: $30,000 | Used up in running the business |
| 6. Interest | Its own line: $2,000 | The price of using a lender's money |
| 7. Tax | Its own line, calculated last | The government's share of profit |
| 8. New loan | **Not on this statement** | It creates a liability; nothing was earned |
| 9. Owner's withdrawal | **Not on this statement** | It hands the owner part of their claim; it is not a cost of making sales |

#### Assemble the statement

Subtract in order. Each stopping point answers a different question.

| Lumen Lamps, one quarter | Amount | Margin | Question answered |
| --- | --- | --- | --- |
| Revenue | $100,000 | 100% | How much did we sell? |
| Cost of goods sold | ($60,000) |  |  |
| **Gross profit** | **$40,000** | **40%** | Does selling the product itself make money? |
| Operating expenses | ($30,000) |  |  |
| **Operating profit** | **$10,000** | **10%** | Does the business as run make money, before loan costs and tax? |
| Interest | ($2,000) |  |  |
| Profit before tax | $8,000 | 8% |  |
| Tax (25% × $8,000) | ($2,000) |  |  |
| **Net profit** | **$6,000** | **6%** | What is left for the owners? |

A **margin** is a profit layer as a percent of revenue. A 40% gross margin means each sales dollar leaves 40 cents after paying for the goods.

#### The structure

```mermaid
flowchart TD
    R["Revenue 100,000"] --> G["Gross profit 40,000"]
    C["Cost of goods sold 60,000"] -->|subtract| G
    G --> O["Operating profit 10,000"]
    E["Operating expenses 30,000"] -->|subtract| O
    O --> P["Profit before tax 8,000"]
    I["Interest 2,000"] -->|subtract| P
    P --> N["Net profit 6,000"]
    T["Tax 2,000"] -->|subtract| N
```

**Invariant:** every sales dollar ends up in exactly one place.

$$
\text{Revenue} = \text{COGS} + \text{Operating expenses} + \text{Interest} + \text{Tax} + \text{Net profit}
$$

For Lumen: $60{,}000 + 30{,}000 + 2{,}000 + 2{,}000 + 6{,}000 = 100{,}000$.

As a span, this statement needs a time label. "$6,000 net profit" means little until you know whether it took a week, a quarter or ten years.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: where does each shock land?

**Rule:** find the line the change enters. Layers above it stay the same. The first profit layer below it moves, and so does every layer after that.

Take three separate shocks to Lumen, one at a time:

1. **Price cut of 10%**, with the same number of lamps sold. It enters at revenue, so gross profit is hit first.
2. **Rent rises $3,000.** It enters at operating expenses, so operating profit is hit first.
3. **The loan gets $2,000 costlier.** It enters at interest, so operating profit is untouched and profit before tax is hit first.

| Line | Original | Price cut | Rent rise | Costlier loan |
| --- | --- | --- | --- | --- |
| Revenue | $100,000 | **$90,000** | $100,000 | $100,000 |
| COGS | ($60,000) | ($60,000) | ($60,000) | ($60,000) |
| Gross profit | $40,000 | **$30,000** | $40,000 | $40,000 |
| Operating expenses | ($30,000) | ($30,000) | **($33,000)** | ($30,000) |
| Operating profit | $10,000 | **$0** | **$7,000** | $10,000 |
| Interest | ($2,000) | ($2,000) | ($2,000) | **($4,000)** |
| Profit before tax | $8,000 | **($2,000)** | **$5,000** | **$6,000** |
| Tax | ($2,000) | **$0** | **($1,250)** | **($1,500)** |
| Net profit | $6,000 | **($2,000)** | **$3,750** | **$4,500** |

The parentheses on the bottom line mean a **loss**. These examples assume a loss brings no tax and no refund; real tax rules are more involved.

Notice the size of the price cut's effect. Revenue fell 10%, gross profit fell 25%, and operating profit fell 100%. The same $10,000 is a larger share of each smaller layer.

#### Faded practice: Cedar Cycles

In one quarter Cedar sold 400 bikes at $300 each. Each bike cost Cedar $210. Showroom rent was $9,000, wages $15,000 and interest $4,000. Tax is 25\% of profit before tax. Cedar also borrowed $30,000.

The first two lines are done: revenue is $120,000 and COGS is $84,000.

> [!question] Finish the statement
>
> 1. Find gross, operating and net profit, with each margin.
> 2. Where does the $30,000 loan go?
> 3. If interest had been $7,000, which layer would change first, and what would net profit be?

> [!check]- Answer & Why
>
> 1. Gross profit: $120{,}000 - 84{,}000 = 36{,}000$, a 30% margin. Operating profit: $36{,}000 - (9{,}000 + 15{,}000) = 12{,}000$, a 10% margin. Profit before tax: $12{,}000 - 4{,}000 = 8{,}000$. Tax is $2,000, so net profit is **$6,000**, a 5% margin.
> 2. Nowhere on this statement. Borrowed money must be repaid, so it is a liability and not revenue.
> 3. Profit before tax changes first, falling to $5,000. Tax is then $1,250 and net profit **$3,750**. Gross and operating profit stay the same, because a loan's price changes nothing about buying, selling or running the shop.

#### Misconception 1: "Revenue is profit, so growing sales means a healthier business"

Revenue is the *top* of the statement, before anything has been subtracted. Suppose Lumen cuts its price to $45 and sales rise to 2,400 lamps, with operating expenses and interest unchanged.

| Line | Before | After |
| --- | --- | --- |
| Revenue | $100,000 | $108,000 |
| COGS | ($60,000) | ($72,000) |
| Gross profit | $40,000 | $36,000 |
| Net profit | $6,000 | $3,000 |

Revenue rose 8% while net profit fell 50%. Each lamp now leaves only $15 to cover the other costs instead of $20, and the extra 400 lamps do not make up the difference. Growth helps only if what it adds to gross profit exceeds what it costs to get and serve the extra sales.

#### Misconception 2: "Gross, operating and net profit all say the same thing"

They test different things. A business can have a healthy gross profit and an operating loss (the product earns, but running the business costs too much). It can also have an operating profit and a net loss (the business earns, but not enough to pay its interest).

**A warning sign to watch.** The line between COGS and operating expenses can take judgment, and companies draw it differently. For example, one may put delivery costs in COGS and another in operating expenses. Moving a cost from COGS to operating expenses *raises gross profit* while leaving operating and net profit exactly the same. So when gross margin improves but operating margin does not, ask what moved.

#### Misconception 3: "Net profit is the cash the business made"

Lumen's net profit is $6,000. Now assume it paid its supplier, running costs, interest and tax in full this quarter:

- Cash received from customers: $65,000
- Cash paid out: $60{,}000 + 30{,}000 + 2{,}000 + 2{,}000 = 94{,}000$
- Cash change from this trading: **($29,000)**

The statement counts the full $100,000 of sales, but $35,000 is still only a promise. That timing gap is how a profitable business can miss payroll (its staff's pay).

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why does a rent rise change operating margin but not gross margin, while a costlier loan changes neither?

> [!check]- Answer & Why  
> Each margin only reflects the costs subtracted *at or above* its layer. Rent is an operating expense: it comes after gross profit and before operating profit, so only operating profit and the layers below it move. Interest comes after operating profit, so it cannot reach either of those margins. It lowers profit before tax and net profit.

> [!question] Diagnose a new company  
> A manager at Brightway Coffee says: "Sales grew 30% and gross margin improved, so we are much healthier." Tax is 25% of profit before tax.
>
| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | $200,000 | $260,000 |
| COGS | ($120,000) | ($143,000) |
| Operating expenses | ($60,000) | ($100,000) |
| Interest | ($5,000) | ($9,000) |
>
> 1. Calculate the three profits and their margins for both years.
> 2. Judge the manager's claim.
> 3. Name one thing you would ask to see.

> [!check]- Answer & Why  
> **1. The layers**
>
| Layer | Year 1 | Year 2 |
| --- | --- | --- |
| Gross profit | $80,000 (40\%) | $117,000 (45%) |
| Operating profit | $20,000 (10\%) | $17,000 (about 6.5%) |
| Net profit | $11,250 (about 5.6\%) | $6,000 (about 2.3%) |
>
> **2. The claim does not hold.** Sales and gross profit grew, but operating profit fell 15% and net profit fell about 47%. Operating expenses rose by $40,000, which is more than the $37,000 gain in gross profit. Higher interest then cut into what was left.
>
> **3. Ask for a breakdown of COGS and operating expenses for both years**, to see whether any cost changed sides. If $13,000 had moved out of COGS, the whole gross margin "improvement" from 40% to 45% would be a relabeling. The numbers alone do not show that this happened; they give you a reason to check. Asking why operating expenses and interest rose would also be a good answer.

---

### Retention Anchors

**Core primitives**

- **Revenue:** value earned from customers in the period.
- **Gross profit:** revenue − COGS.
- **Operating profit:** gross profit − operating expenses.
- **Net profit:** operating profit − interest − tax.
- **Margin:** a profit layer ÷ revenue × 100.

**Causal edges**

- Price cut → revenue falls → every profit layer can fall.
- Rent rise → operating profit and everything below it fall.
- Costlier loan → profit before tax and net profit fall.
- A cost moved from COGS to operating expenses → gross profit rises, operating and net profit do not.

**Boundary conditions**

- "Same number sold" is an assumption. If a price change also changes how many are sold, recalculate both revenue and COGS.
- The statement covers a period, so always read its time label.
- Borrowing and owners' withdrawals are not revenue or expenses.
- Net profit is not the change in cash.
