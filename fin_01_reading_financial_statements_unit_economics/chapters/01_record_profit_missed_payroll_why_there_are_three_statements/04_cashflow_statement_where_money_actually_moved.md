## Cash-Flow Statement: Where Money Actually Moved

### Advance Organizer

You now have two views of a business:

| Statement | Question it answers | Type |
| --- | --- | --- |
| Income statement | Did the business make a profit? | Activity over a period (flow) |
| Balance sheet | What does it have, and who has a claim on it? | Balance at an instant (stock) |
| **Cash-flow statement** | **Where did cash come from, and where did it go?** | **Activity over a period (flow)** |

**Cash** means money in hand or in the bank. A **cash flow** is cash moving in (positive) or out (negative). As in your running tallies, parentheses mark a negative amount, so (500) means 500 went out.

In the opening anomaly, a wholesaler made a profit and still ran out of cash because of timing gaps. The cash-flow statement is where such a problem becomes visible. It also connects to the balance sheet, because it explains why the cash asset changed between one instant and the next.

> [!question] Entry Prediction  
> Two cafés each started the year with $10,000 in the bank.
>
> - Café Amber ended the year with **$40,000**.
> - Café Birch ended the year with **$14,000**.
>
> Which café had the healthier year? Commit to an answer (Amber, Birch, or "can't tell"), and name one thing you would want to know.

> [!check]- Answer & Why  
> **Can't tell.** A bank balance shows how much cash is there, not how it got there. Amber's money might have come from customers, from a loan, or from selling its equipment. You need the source of each change. Both cafés are opened up later in this unit, so keep your answer in mind.

### Intuition to Formalism

#### Concrete: one month at Rosa's bike shop

Rosa starts March with $8,000. Here is everything that happened:

1. Customers paid $12,000 for bikes and repairs.
2. She paid her bike supplier $7,000.
3. She paid $3,000 in wages.
4. She paid $1,500 in rent.
5. She bought a repair lift for $4,000, which she will use for years.
6. She sold her old delivery van for $2,500.
7. She received a new $6,000 bank loan.
8. She paid $200 of interest on an earlier loan.
9. She repaid $800 of the amount borrowed on that earlier loan.
10. She sold a $900 bike on credit. The customer has not paid yet.

A running tally of items 1 to 9 ends at $12,000. Cash is up $4,000, or 50%. That sounds like a great month. Now sort the events by **what kind of activity** moved the money.

#### Representational: three buckets

- **Operating cash flow** is cash from day-to-day trade: collecting from customers and paying to run the business.
- **Investing cash flow** is cash from buying or selling long-term things, such as equipment, vehicles and buildings.
- **Financing cash flow** is cash from or to the people who fund the business: lenders and owners.

**Worked example, step by step**

| Event | Bucket | Amount ($) | Why it goes there |
| --- | --- | --- | --- |
| Customers paid | Operating | 12,000 | Selling and repairing bikes is the daily trade. |
| Paid supplier | Operating | (7,000) | These bikes are bought to be resold, as part of that trade. |
| Wages | Operating | (3,000) | A cost of running the shop. |
| Rent | Operating | (1,500) | A cost of running the shop. |
| Bought repair lift | Investing | (4,000) | A long-term item kept to use, not to resell. |
| Sold old van | Investing | 2,500 | Selling a long-term item. |
| New bank loan | Financing | 6,000 | A lender supplied money that must be paid back. |
| Interest | Operating | (200) | The convention used in this course (see the boundary rules below). |
| Loan repayment | Financing | (800) | Returning the borrowed money to the lender. |
| Credit sale | **None** | 0 | No cash has moved. |

Add up each bucket and you have the statement:

| Rosa's Bike Shop: cash-flow statement, March | $ |
| --- | --- |
| Cash from customers | 12,000 |
| Paid to supplier | (7,000) |
| Wages | (3,000) |
| Rent | (1,500) |
| Interest paid | (200) |
| **Operating cash flow** | **300** |
| Repair lift bought | (4,000) |
| Van sold | 2,500 |
| **Investing cash flow** | **(1,500)** |
| New loan | 6,000 |
| Loan repayment | (800) |
| **Financing cash flow** | **5,200** |
| **Net change in cash** | **4,000** |
| Opening cash | 8,000 |
| **Closing cash** | **12,000** |

**Diagnosis:** the daily trade produced only $300. Most of the increase came from borrowing. Without the new loan, Rosa would have ended March with $6,000, which is *less* than she started with.

#### How it links to the balance sheet

```mermaid
flowchart LR
    B0["Balance sheet, end of February<br/>Cash 8,000"] --> T["Add the net change<br/>+4,000"]
    O["Operating<br/>+300"] --> T
    I["Investing<br/>(1,500)"] --> T
    F["Financing<br/>+5,200"] --> T
    T --> B1["Balance sheet, end of March<br/>Cash 12,000"]
```

#### Abstract: the invariant rule

This is your roll-forward applied to cash:

$$
\text{Closing cash} = \text{Opening cash} + \text{Operating} + \text{Investing} + \text{Financing}
$$

Each of the last three terms can be positive or negative. If the result does not match the cash on the closing balance sheet, something is missing, double-counted or given the wrong sign.

#### Your turn: Rosa's April

> [!question] Faded Example  
> April opens with $12,000. Events: customers paid $9,000; supplier paid $6,500; wages $3,000; rent $1,500; interest $150; loan repayment $850; a spare set of long-term workshop tools sold for $1,000.
>
> Fill in the blanks:
>
> - Operating = 9,000 − 6,500 − 3,000 − ____ − ____ = ____
> - Investing = ____
> - Financing = ____
> - Closing cash = ____
>
> Then say in one sentence what happened.

> [!check]- Answer & Why
>
> - Operating = 9,000 − 6,500 − 3,000 − 1,500 − 150 = **(2,150)**. Rent and interest belong here.
> - Investing = **1,000**. Tools kept for years are long-term items, so selling them is not daily trade.
> - Financing = **(850)**. Only the repayment involves returning money to a lender in this bucket.
> - Closing cash = 12,000 − 2,150 + 1,000 − 850 = **10,000**.
>
> The daily trade used up cash in April, and selling tools covered part of the gap. Rosa still has $10,000, but that balance alone would hide the problem.

### First-Principles Mechanism & Misconceptions

#### Why three buckets?

The same $1,000 can have very different futures, depending on where it came from.

| Source | Can it happen again? | What limits it |
| --- | --- | --- |
| Operating | Yes, if customers keep buying and paying | The strength of the trade itself |
| Investing (selling things) | Only while there are things left to sell | A van can be sold once |
| Financing (loans, owner money) | Only if lenders or owners agree again | Loans must be repaid, usually with interest |

A business is **self-funding** in a period when operating cash flow is positive and large enough to pay for its long-term purchases and loan repayments. If it is not, the gap must come from savings, new loans, owner money or asset sales.

#### Sorting test

```mermaid
flowchart TD
    A{"Did cash move?"} -->|No| N["No line on the statement"]
    A -->|Yes| B{"Borrowed money, repayment,<br/>or owners putting in or taking out?"}
    B -->|Yes| F["Financing"]
    B -->|No| C{"Buying or selling<br/>a long-term item?"}
    C -->|Yes| I["Investing"]
    C -->|No| O["Operating"]
```

#### Boundary rules

- **Purpose matters.** A bike bought to resell is operating. A van bought to use for years is investing.
- **Split loan payments.** The borrowed amount itself (the *principal*) is financing. Interest is the price of borrowing, and this course counts it as operating. Some companies show interest paid under financing, so read the line labels before comparing two companies.
- **A minus sign is not a verdict.** Negative investing may mean the business is buying equipment to grow. Negative financing may mean it is paying off debt.
- **One period is not a trend.** A seasonal business can have negative operating cash flow while preparing for its busy months. Check several periods.
- **Layouts differ.** Many published statements start the operating section from net profit and then adjust it. The total answers the same question. Later chapters give you the tools to read those adjustments.

#### Misconception 1: "A rising bank balance proves the business is doing well"

**Predict:** return to your café answer. **Refute** it, or confirm it, with the buckets:

| $ | Café Amber | Café Birch |
| --- | --- | --- |
| Opening cash | 10,000 | 10,000 |
| Operating | (20,000) | 25,000 |
| Investing | 0 | (18,000) |
| Financing | 50,000 | (3,000) |
| **Closing cash** | **40,000** | **14,000** |

Amber's daily trade lost $20,000 of cash, and $50,000 of financing covered it. Birch's trade generated $25,000, enough to buy equipment and pay down a loan with money left over.

**Repair:** replace "Did cash go up?" with "**Which bucket** moved it?"

#### Misconception 2: "Net profit is the cash the business generated"

> [!question] Predict first  
> A wholesaler reports revenue $50,000, cost of goods sold $30,000 and operating expenses $12,000, with no interest or tax. Customers have paid only $35,000 so far; the rest was sold on credit. The wholesaler has paid its supplier $30,000 and all $12,000 of expenses. What are net profit and operating cash flow?

> [!check]- Answer & Why
>
> - Net profit = 50,000 − 30,000 − 12,000 = **8,000**
> - Operating cash flow = 35,000 − 30,000 − 12,000 = **(7,000)**
>
> **Refuted:** the business is profitable and its trade still drained cash. The $15,000 difference between the two results is the money customers have not yet paid.
>
> **Repair:** profit measures value earned minus value used up. Operating cash flow measures money that actually arrived and left. Read both.

### Contrasting Cases

Three businesses, one year each. All figures are cash in dollars.

|  | A: Kitchenware shop | B: Meal-box seller | C: Print shop |
| --- | --- | --- | --- |
| Operating | 40,000 | (30,000) | (12,000) |
| Investing | (25,000) | (10,000) | 90,000 (sold building) |
| Financing | (10,000) | 80,000 (from owners) | (20,000) |
| **Net change** | **5,000** | **40,000** | **58,000** |
| Reading | Self-funding | Living on owner money | Living on an asset sale |

The shop with the **smallest** cash increase is in the strongest position of the three.

#### Look inside B: growth that costs money

The meal-box seller doubled its sales from 5,000 boxes to 10,000, taking revenue from $100,000 to $200,000. But each box brings in $20 and uses $23 of cash, with all operating costs included.

$$
10{,}000 \times (\$20 - \$23) = -\$30{,}000
$$

At 5,000 boxes the drain was $15,000. Doubling sales **doubled the drain**. Revenue growth does not show that each sale is worth making. Check what one unit brings in against what it uses up.

#### Non-example: an event that belongs in no bucket

A supplier delivers $4,000 of goods today, with payment due next month. This is real business activity, but no cash has moved, so today it appears in none of the three buckets. When the payment is made, it will be an operating cash outflow.

#### Red flags you can now spot

A **red flag** is a warning sign that calls for a closer look. It is not proof of wrongdoing.

- Net profit is positive while operating cash flow is negative, especially period after period.
- Cash rises mainly because of financing.
- Asset sales are covering a shortfall in the daily trade.

### Exit Check (Unassisted Production)

Answer from memory before opening any answer.

> [!question] 1. Mechanism recall  
> Name the three buckets, write the equation linking them to the bank balance, and explain why operating cash is judged differently from the other two.

> [!check]- Answer & Why  
> Operating, investing and financing. Closing cash = opening cash + operating + investing + financing.
>
> Operating cash comes from the trade itself, so it can recur as long as customers buy and pay. Asset sales run out when the assets do. Loans and owner money depend on someone agreeing to provide them, and loans must be repaid.

> [!question] 2. Discrimination  
> Sort each event into operating, investing, financing or none.
>
> - (a) Paid the electricity bill
> - (b) Repaid $5,000 of loan principal
> - (c) Bought a delivery truck for cash
> - (d) Owner put in $10,000
> - (e) Made a sale on credit, not yet paid
> - (f) Paid interest on a loan

> [!check]- Answer & Why
>
> - (a) **Operating**: a cost of daily running.
> - (b) **Financing**: borrowed money going back to the lender.
> - (c) **Investing**: a long-term item kept for use.
> - (d) **Financing**: money from an owner, who funds the business.
> - (e) **None**: no cash moved.
> - (f) **Operating** under this course's convention. It differs from (b) because interest is the price of the loan, not the loan itself.

> [!question] 3. Novel transfer  
> Harbor Gym reports net profit of $30,000. Its cash was $20,000 at the start of the year and $52,000 at the end. Operating cash flow was (18,000). Investing cash flow was 45,000, from selling a building.
>
> - (a) Find financing cash flow.
> - (b) The manager says, "Profitable, and cash up 160%. Best year ever." Evaluate this.
> - (c) If operating cash flow stays at (18,000) a year and no other cash moves, how many full years can the gym cover?

> [!check]- Answer & Why
>
> - (a) Financing = 52,000 − 20,000 − (−18,000) − 45,000 = **5,000**. Subtracting a negative operating figure adds 18,000.
> - (b) The 160% is arithmetically right (32,000 ÷ 20,000), but the conclusion is not supported. The daily trade **used** $18,000 despite the reported profit. The increase came from selling a building (45,000) and new financing (5,000), neither of which is dependable income. This is a red flag: find out why profit and operating cash differ.
> - (c) 52,000 ÷ 18,000 is about 2.9, so **two full years**. Cash runs short during the third.

> [!question] 4. Spiral link: back to the missed payroll  
> The wholesaler from Misconception 2 starts the year with $3,000. Operating cash flow is (7,000), with no investing or financing. Run the tally. What does the result mean for wages, and what would have to change?

> [!check]- Answer & Why  
> 3,000 − 7,000 = **(4,000)**. With no overdraft (permission to take the bank account below zero), the business cannot actually pay out money it lacks. Some payments, possibly wages, would be missed despite the $8,000 profit.
>
> It needs at least $4,000 more: by collecting from customers sooner (operating), selling a long-term item (investing), or getting a loan or owner money (financing). Only better operating cash flow addresses a gap that comes from the trade itself.

### Retention Anchors

**Primitives**

- **Operating:** cash from the daily trade.
- **Investing:** cash from buying or selling long-term items.
- **Financing:** cash from or to lenders and owners.
- **Check:** opening cash plus the three buckets equals closing cash.

**Causal edges**

- Credit sale, unpaid → profit can rise while cash does not.
- Weak operating cash → the gap must be filled by savings, assets sold, loans or owner money.
- Each unit losing cash + more units → a bigger drain.

**Refuted misconceptions**

- "More cash in the bank means a good year." Check which bucket supplied it.
- "Net profit is cash generated." Check operating cash flow.
- "Fast revenue growth means the business works." Check the cash per unit.

**Next:** why the income statement can count a sale before the money arrives.
