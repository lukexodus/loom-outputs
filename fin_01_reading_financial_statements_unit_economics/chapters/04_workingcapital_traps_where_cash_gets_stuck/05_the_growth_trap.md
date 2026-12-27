## The Growth Trap

### Advance Organizer

In **The Cash Conversion Cycle** (ch04.it04), you measured how long cash is tied up: days inventory outstanding (DIO) + days sales outstanding (DSO) − days payable outstanding (DPO). In **Build All Three** (ch03.it06), you linked the income statement, balance sheet and cash-flow statement.

This unit puts the two together to answer a forward-looking question: **if sales grow, how much more cash gets stuck, and who supplies it?** It returns to the profitable wholesaler that ran out of cash (ch01.it01).

All companies here are invented. A year has 365 days, and interest and taxes are ignored.

### Entry Prediction

> [!question] Before reading on, commit to an answer  
> Harbor Supply is a wholesaler. It has $200,000 in cash and earns $182,500 of net profit. Next year its sales **and** its profit will double. Customers, stock and suppliers will keep the same timing. Without a loan or new owner money, will its year-end cash be (a) about double, (b) higher by about the $365,000 profit, or (c) below zero?

> [!check]- Answer & Why  
> **(c).** Cash would end at **negative $350,000**, which means Harbor cannot pay all its bills as planned. Doubling sales ties up an extra $915,000 in customer IOUs and stock, net of what suppliers are still waiting to be paid. The $365,000 profit and the $200,000 already on hand do not cover it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Follow one order

Harbor buys goods for $700 and sells them for $1,000. It spends another $250 running the business, so it earns $50.

| Day | Event | Income statement | Cash |
| --- | --- | --- | --- |
| 0 | Goods arrive | nothing yet | nothing yet |
| 30 | Harbor pays the supplier | nothing yet | $700 goes **out** |
| 75 | Harbor delivers to the customer | $1,000 revenue, $700 cost of goods sold | nothing from the customer yet |
| 135 | The customer pays | nothing new | $1,000 comes **in** |

The $250 of running costs is paid along the way. Harbor's money for the goods is gone for **105 days** (day 30 to day 135). Profit appears on day 75, but the customer's cash arrives 60 days later.

#### Step 2: Many orders at once

Harbor starts new orders every day, so many are always in progress. Picture cash as water in a pipe that runs from **supplier paid** to **customer collects**.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Three water pipes from supplier payment to customer collection: a base pipe, a wider pipe and a longer pipe. The wider and longer pipes hold more water than the base pipe.](Attachments/ch04_it05_v1.jpg)
*A wider pipe (more daily business) or a longer pipe (more days) holds more cash.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

**How the picture maps:** the width of the pipe is daily business, its length is days of waiting, and the water inside is cash you cannot spend.

**Where it breaks:** receivables are recorded at *selling price*, while inventory and payables are recorded at *cost*, so one pipe cannot give the exact figure. Water also always comes out the far end, but a customer may never pay and stock may never sell.

The exact figure comes from the balance sheet. Here, **operating working capital** means receivables + inventory − payables. It leaves out cash and loans. Below, "working capital" means this.

| Harbor today | Calculation | Amount |
| --- | --- | --- |
| Receivables | 60 days (DSO) × $10,000 daily sales | $600,000 |
| Inventory | 75 days (DIO) × $7,000 daily cost of goods sold | $525,000 |
| Payables | 30 days (DPO) × $7,000 daily cost of goods sold | ($210,000) |
| **Working capital** |  | **$915,000** |

#### Step 3: Worked example, Harbor doubles

**1. Project the income statement.** This tells you the size of next year's business and its profit.

|  | This year | Next year |
| --- | --- | --- |
| Revenue | $3,650,000 | $7,300,000 |
| Cost of goods sold | ($2,555,000) | ($5,110,000) |
| Gross profit | $1,095,000 | $2,190,000 |
| Operating expenses (includes $40,000 depreciation) | ($912,500) | ($1,825,000) |
| **Net profit** | **$182,500** | **$365,000** |

**2. Rebuild working capital at the new size.** Balances depend on daily activity, so apply the same days to the doubled daily figures.

$$
\text{New WC} = (60 \times 20{,}000) + (75 \times 14{,}000) - (30 \times 14{,}000) = 1{,}830{,}000
$$

**3. Take the change.** Only the *increase* needs new cash, because the first $915,000 is already tied up.

$$
1{,}830{,}000 - 915{,}000 = 915{,}000
$$

This is **incremental working capital**: the extra working capital needed to move from the old level of business to the new one.

**4. Find the cash Harbor can supply itself.** Depreciation used no cash, so add it back. Equipment spending of $40,000 does use cash.

$$
365{,}000 + 40{,}000 - 40{,}000 = 365{,}000
$$

Harbor also wants to keep at least $100,000 in the bank, so only $100,000 of its $200,000 is spare.

**5. Compare.**

$$
915{,}000 - 365{,}000 - 100{,}000 = 450{,}000
$$

The **funding gap** is $450,000: cash the plan needs that the business cannot supply. A lender or an owner must provide it, or the plan must change.

#### Step 4: Check it through all three statements

Suppose Harbor borrows the $450,000.

| Cash-flow statement | Amount |
| --- | --- |
| Net profit | $365,000 |
| Add back depreciation | $40,000 |
| Increase in receivables | ($600,000) |
| Increase in inventory | ($525,000) |
| Increase in payables | $210,000 |
| **Operating cash flow** | **($510,000)** |
| Investing: equipment | ($40,000) |
| Financing: new loan | $450,000 |
| **Change in cash** | **($100,000)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash | $200,000 | $100,000 |
| Receivables | $600,000 | $1,200,000 |
| Inventory | $525,000 | $1,050,000 |
| Equipment | $400,000 | $400,000 |
| **Total assets** | **$1,725,000** | **$2,750,000** |
| Payables | $210,000 | $420,000 |
| Loan | $0 | $450,000 |
| Equity (includes retained profit) | $1,515,000 | $1,880,000 |
| **Total liabilities + equity** | **$1,725,000** | **$2,750,000** |

Profit is positive and the balance sheet balances, yet operations *used* $510,000 of cash.

#### Faded example: your turn

> [!question] Northline Parts: the first step is done for you  
> Daily sales rise from $8,000 to $10,000, and daily cost of goods sold rises from $5,000 to $6,250. DSO is 45, DIO is 60 and DPO is 30, all unchanged. Next year's net profit is $100,000. Depreciation equals equipment spending, there are no dividends, and spare cash is $10,000.
>
> **Step 1 (done):** old working capital = 360,000 + 300,000 − 150,000 = $510,000.
>
> Find (2) new working capital, (3) incremental working capital and (4) the funding gap.

> [!check]- Answer & Why  
> **2.** 450,000 + 375,000 − 187,500 = **$637,500**, because each balance follows the new daily activity.
>
> **3.** 637,500 − 510,000 = **$127,500**, because only the increase needs new cash.
>
> **4.** 127,500 − 100,000 − 10,000 = **$17,500 gap**. Depreciation and equipment spending cancel, so profit is the internal cash.

#### The abstract rule

$$
\text{Incremental WC} = \text{New WC} - \text{Old WC}
$$

$$
\text{Internal cash} = \text{Net profit} + \text{Non-cash expenses} - \text{Equipment spending} - \text{Dividends}
$$

$$
\text{Funding gap} = \text{Incremental WC} - \text{Internal cash} - \text{Spare cash}
$$

A positive result means outside money or a changed plan. Zero or negative means this growth is **self-funded** over the period.

Shortcut: if all the days stay the same and cost of goods sold stays the same percentage of sales, working capital grows by the same percentage as sales.

### First-Principles Mechanism & Misconceptions

#### Why growth takes cash first

Today's payments to suppliers support **tomorrow's, larger** sales. Today's collections come from **earlier, smaller** sales. While the business keeps growing, the money going out is sized for a bigger company than the money coming in.

```mermaid
graph TD
    G["Sales grow"] --> R["Receivables rise"]
    G --> I["Inventory rises"]
    G --> P["Payables rise"]
    R -- "adds" --> W["Incremental working capital"]
    I -- "adds" --> W
    P -- "subtracts" --> W
    G --> N["Internal cash from profit"]
    W --> C{"Is the extra need larger than internal plus spare cash?"}
    N --> C
    C -- "Yes" --> F["Funding gap"]
    C -- "No" --> S["Self-funded"]
```

#### Boundary conditions

- **Negative working capital** reverses the effect: growth *releases* cash.
- **Changing days** change the answer. Slower collection widens the gap, and faster collection narrows it.
- **Timing within the year** matters. A yearly total can show enough cash even though stock must be bought months before the profit is collected.
- **When growth stops** and the days hold, working capital stops rising. Profit is no longer absorbed by further increases.

#### Misconception 1: "High revenue growth proves the business is working"

> [!question] Predict  
> A company's revenue doubles. What else must you know before calling this good news?

> [!check]- Answer & Why  
> **Refute:** revenue records what was delivered. It does not show whether each sale earns a profit, whether customers have paid, or what cash was needed to make the sale.
>
> **Repair:** look at profit per sale, then cash tied up per sale. Harbor earns **5 cents** of profit on each sales dollar. Its working capital is about **25 cents** for each dollar of yearly sales (915,000 ÷ 3,650,000). So each *added* sales dollar ties up about 25 cents once, while earning 5 cents in the year. These two numbers are a basic view of its **unit economics**: what one unit of business earns and requires.

#### Misconception 2: "Growing faster will fix a cash shortage"

> [!question] Predict  
> Harbor cannot fund 100% growth. Would 200% growth bring in enough extra profit to solve it?

> [!check]- Answer & Why  
> **Refute:** no. With the same days and a 5% net profit, the gap gets much larger.
>
| Sales growth | Net profit | Incremental WC | Funding gap |
| --- | --- | --- | --- |
| 0% | $182,500 | $0 | none ($282,500 to spare) |
| 50% | $273,750 | $457,500 | $83,750 |
| 100% | $365,000 | $915,000 | $450,000 |
| 200% | $547,500 | $1,830,000 | $1,182,500 |
>
> **Repair:** grow more slowly, raise money, or change the economics. To find Harbor's self-funded limit, let $g$ be the growth rate and set the gap to zero:
>
> $$
> 915{,}000g = 182{,}500(1+g) + 100{,}000
> $$
>
>
>
> $$
> g \approx 38.6\%
> $$
>
> Or keep 100% growth and collect 15 days faster (saves $300,000) while holding 15 fewer days of stock (saves $210,000). The $510,000 saved exceeds the $450,000 gap, *if* customers and operations allow those changes.

#### Misconception 3: "The accounts follow the rules, so the profit is real cash"

> [!question] Predict  
> Harbor's statements follow accounting standards (GAAP or IFRS). Does that guarantee its $365,000 profit can be spent?

> [!check]- Answer & Why  
> **Refute:** no. The standards record revenue when it is earned, which can be well before it is collected. They also rely on estimates, such as the bad-debt allowance. An estimate that is too hopeful, by mistake or on purpose, makes profit look better.
>
> **Repair:** read profit beside operating cash flow. When selling to many new customers, ask whether credit terms were loosened and whether the bad-debt allowance reflects the added risk. A difference between profit and cash is a reason to investigate. It is not proof of manipulation.

### Contrasting Cases

In each of the first two cases, business doubles and timing stays the same.

|  | Wholesaler (Harbor) | Grocery retailer | Software sold by annual subscription |
| --- | --- | --- | --- |
| Who pays first? | Harbor pays its supplier first | Shoppers pay before suppliers are paid | Customers pay a year ahead |
| Working capital today | $915,000 | ($1,675,000) | ($550,000) |
| Working capital after doubling | $1,830,000 | ($3,350,000) | ($1,100,000) |
| Effect of growth on cash | ties up $915,000 | releases $1,675,000 | releases $550,000 |

**Where the retailer's figure comes from:** receivables of $200,000 + inventory of $1,500,000 − payables of $3,375,000. The released cash is still owed to suppliers. A fall in sales can reverse the effect.

**Where the software figure comes from:** receivables of $100,000 − deferred revenue of $600,000 − payables of $50,000. Deferred revenue is included here because it is part of running the business: cash received for service still owed.

Now suppose the software company **loses $400,000** next year, with no depreciation. Operating cash flow is −400,000 + 550,000 = **+$150,000**. Cash rises even though the business is losing money, so rising cash does not prove the unit economics work either.

**Non-example:** a company with flat sales buys a $500,000 warehouse and runs short of cash. That may require funding, but it is capital spending, not incremental working capital. It is not the growth trap.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without formulas, explain why a profitable, growing company can run short of cash.

> [!check]- Answer & Why  
> It pays for stock and waits for customers on a growing volume of business. The extra cash tied up, after allowing for supplier credit, can exceed the cash that profit supplies. Spare cash and then outside money must cover the difference.

> [!question] 2. Discrimination  
> Two firms will each grow sales 40% with unchanged days and costs as a percentage of sales. Neither has spare cash. Firm P has $150,000 of working capital and will generate $100,000 of internal cash. Firm Q has $900,000 of working capital and will generate $200,000. Which needs outside money?

> [!check]- Answer & Why  
> **Q.** P needs 40% × 150,000 = $60,000 and has $40,000 left over. Q needs 40% × 900,000 = $360,000, leaving a **$160,000 gap**. Q generates twice as much internal cash but ties up six times as much working capital.

> [!question] 3. Novel transfer  
> A furniture maker has daily sales of $4,000, daily cost of goods sold of $2,500, DSO of 40, DIO of 90 and DPO of 35. Next year both daily figures rise 60%, and DSO rises to 50. Net profit will be $120,000, depreciation $30,000, equipment spending $70,000 and dividends $20,000. It has $90,000 in cash and must keep $50,000. Find the funding gap.

> [!check]- Answer & Why
>
> - **Old WC:** 160,000 + 225,000 − 87,500 = $297,500.
> - **New WC:** daily sales are $6,400 and daily cost is $4,000, so 320,000 + 360,000 − 140,000 = $540,000.
> - **Incremental WC:** $242,500.
> - **Internal cash:** 120,000 + 30,000 − 70,000 − 20,000 = $60,000.
> - **Spare cash:** $40,000.
> - **Funding gap:** 242,500 − 60,000 − 40,000 = **$142,500**.
>
> The slower collection alone accounts for $64,000 of the added working capital (10 days × $6,400). Applying 60% to the old working capital would miss it.

> [!question] 4. Spiral link  
> Harbor's sales and profit both rise 100%. Why doesn't an equal percentage rise in profit keep its cash safe?

> [!check]- Answer & Why  
> Equal percentages apply to different bases. Working capital rises 100% from $915,000, adding **$915,000** of cash need. Profit rises 100% from $182,500 to only **$365,000**. Compare money amounts, not just growth rates. This is how the wholesaler can report higher profit and still run out of cash.

### Retention Anchors

**Primitives**

- **Incremental working capital:** new working capital minus old working capital.
- **Funding gap:** the cash need left after internal and spare cash are used.

**Causal edges**

- More daily business → larger balances → cash tied up or released.
- Longer collection or stock days → more cash tied up.
- Longer supplier payment days → less cash tied up.
- Extra need greater than available cash → outside money or a changed plan.

**Refuted misconceptions**

- Revenue growth does **not** by itself prove the business works.
- Faster growth does **not** fix a shortage when each added sale ties up more cash than the business can supply.
- Rule-following profit is **not** the same as cash in the bank.
