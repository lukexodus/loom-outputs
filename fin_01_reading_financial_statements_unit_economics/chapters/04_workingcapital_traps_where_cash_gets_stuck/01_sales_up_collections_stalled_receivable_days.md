## Sales Up, Collections Stalled: Receivable Days

### Advance Organizer

**Where you are:** Chapter 4 is about **working capital**, the money tied up in running day-to-day business. This unit covers the first place cash gets stuck: customers who have not paid yet.

**What you bring:**

- **Revenue before cash:** revenue is recorded when the work is delivered, even if payment comes later.
- **Working-capital swings:** a rise in accounts receivable is subtracted from profit to get operating cash flow.
- **Judgments:** the bad-debt allowance is an estimate of how much customers will never pay.

**The problem solved:** "Receivables rose by $420,000" tells you little on its own. You will turn that balance into a number of days, find what caused the change, and work out how much cash it trapped.

> [!question] Entry Prediction  
> A company sells $1,000 of services every day on **credit**. It sends an **invoice** (a bill stating what is owed) the same day, and every customer pays exactly 30 days later.
>
> 1. Once this routine is well established, how much is unpaid on any given day?
> 2. Customers then start taking 45 days, and sales do not change. What happens to revenue, profit, and cash?

> [!check]- Answer & Why
>
> 1. **$30,000.** The last 30 days of invoices are still waiting. Each day one new day of sales joins the unpaid pile and the oldest day is paid off.
> 2. **Revenue and profit stay the same**, assuming everyone still pays in the end, because the same work is delivered. The unpaid pile grows to **$45,000**, so **cash is $15,000 lower** than it would have been.
>
> The extra 15 days of waiting holds back 15 days of sales.

### Concrete-to-Abstract Model

#### The anomaly

Larkspur Systems sells software services to businesses. It bills after delivering the work, and its **payment terms** (the deadline printed on the invoice) are 30 days.

| Statement line | Year 1 | Year 2 |
| --- | --- | --- |
| Income statement: revenue (all on credit) | $3,650,000 | $4,380,000 |
| Income statement: net profit | $365,000 | $500,000 |
| Balance sheet: accounts receivable at year-end, before any bad-debt allowance | $300,000 | $720,000 |
| Cash-flow statement: operating cash flow | $440,000 | $160,000 |

Revenue rose 20% and profit rose about 37%, yet operating cash flow fell about 64%. Net profit is not the same as cash generated.

The Year 2 cash-flow statement shows the link (other working-capital lines did not change):

| Operating cash flow, Year 2 | Amount |
| --- | --- |
| Net profit | $500,000 |
| Add back depreciation (non-cash) | 80,000 |
| Subtract increase in receivables | (420,000) |
| **Operating cash flow** | **$160,000** |

#### How one sale moves through the statements

```mermaid
flowchart LR
    A["Work delivered and invoiced"] --> B["Income statement: revenue"]
    A --> C["Balance sheet: receivable rises"]
    B --> D["Net profit"]
    C -->|"customer pays"| E["Balance sheet: cash rises, receivable falls"]
    C -->|"balance grew over the period"| F["Cash-flow statement: subtract the increase"]
    D --> F
    F --> G["Operating cash flow"]
```

Think of receivables as a waiting line. Invoices join when work is delivered and leave when customers pay. The longer each one waits, the more are in the line.

#### From the line to a rule

First, find how much joins the line on a typical day. **Average daily sales** is the period's sales spread evenly over its days:

$$
\text{average daily sales} = \frac{\text{credit sales in the period}}{\text{days in the period}}
$$

If $1,000 joins daily and $30,000 is waiting, the line holds 30 days of sales. That count is **days sales outstanding (DSO)**, also called receivable days:

$$
\text{DSO} = \frac{\text{accounts receivable}}{\text{average daily sales}}
$$

Rearranged, it gives the rule that lets you predict cash:

$$
\text{accounts receivable} = \text{average daily sales} \times \text{DSO}
$$

This unit uses the **closing** (period-end) balance. Some analysts average the opening and closing balances, so use one method for every period you compare.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Larkspur

**Step 1: Find sales per day.** This puts both years on the same daily footing.

- Year 1: $3,650,000 ÷ 365 = $10,000
- Year 2: $4,380,000 ÷ 365 = $12,000

**Step 2: Convert each balance into days.** This shows how long the money is waiting.

- Year 1: $300,000 ÷ $10,000 = **30 days**, which matches the terms.
- Year 2: $720,000 ÷ $12,000 = **60 days**, twice the terms.

**Step 3: Split the $420,000 increase.** More sales and slower payment both lengthen the line, so measure them separately.

| Cause | Calculation | Cash tied up |
| --- | --- | --- |
| More sales, at the old 30 days | ($12,000 − $10,000) × 30 | $60,000 |
| Slower collection, at the new daily sales | (60 − 30) × $12,000 | $360,000 |
| **Total increase** |  | **$420,000** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 330" role="img" aria-label="Receivables drawn as area. The Year 1 rectangle is 30 days wide and 10 thousand dollars per day tall. A thin strip on top adds 60 thousand from higher sales. A large block to the right adds 360 thousand from 30 extra days of waiting." style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Receivables as area: days unpaid times sales per day</title>  
<text x="10" y="24" font-size="15" font-weight="bold" fill="currentColor">(svg_diagram) Receivables = days unpaid × sales per day</text>  
<rect x="90" y="110" width="210" height="160" fill="`#5b84d6`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="90" y="78" width="210" height="32" fill="`#3da872`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="300" y="78" width="210" height="192" fill="`#e08a2e`" fill-opacity="0.45" stroke="currentColor" />  
<line x1="90" y1="270" x2="540" y2="270" stroke="currentColor" />  
<line x1="90" y1="270" x2="90" y2="60" stroke="currentColor" />  
<text x="195" y="186" font-size="14" text-anchor="middle" fill="currentColor">Year 1 balance</text>  
<text x="195" y="206" font-size="14" text-anchor="middle" fill="currentColor">$300k</text>  
<text x="195" y="99" font-size="13" text-anchor="middle" fill="currentColor">more sales: +$60k</text>  
<text x="405" y="170" font-size="14" text-anchor="middle" fill="currentColor">slower collection</text>  
<text x="405" y="190" font-size="14" text-anchor="middle" fill="currentColor">+$360k</text>  
<text x="82" y="83" font-size="12" text-anchor="end" fill="currentColor">$12k</text>  
<text x="82" y="115" font-size="12" text-anchor="end" fill="currentColor">$10k</text>  
<text x="82" y="62" font-size="12" text-anchor="end" fill="currentColor">per day</text>  
<text x="90" y="288" font-size="12" text-anchor="middle" fill="currentColor">0</text>  
<text x="300" y="288" font-size="12" text-anchor="middle" fill="currentColor">30</text>  
<text x="510" y="288" font-size="12" text-anchor="middle" fill="currentColor">60</text>  
<text x="300" y="312" font-size="13" text-anchor="middle" fill="currentColor">days of sales still unpaid</text>  
</svg>

**Misconception repair: "A bigger receivables balance just means more sales."** Here, growth explains only $60,000 of the $420,000. The other $360,000 exists because collection slowed. Revenue growth alone does not show that the business earns its cash back well.

#### What could have caused the slowdown?

DSO shows **that** collection changed, not **why**. Possible explanations include:

- Longer terms offered to win customers
- A large customer struggling or disputing its bill
- Billing mistakes or weak follow-up
- Revenue recorded before the work was really delivered

The last one is a serious accounting warning sign. A rise in DSO is a reason to investigate, not proof of wrongdoing.

#### Are all those receivables collectible?

A **receivable aging** sorts unpaid invoices by how long ago they were issued. DSO gives one average; aging shows what is inside it.

| Age of invoice | Year 1 | Year 2 | Illustrative share never collected | Year 2 expected loss |
| --- | --- | --- | --- | --- |
| 0–30 days | $270,000 | $360,000 | 1% | $3,600 |
| 31–60 days | 24,000 | 180,000 | 5% | 9,000 |
| 61–90 days | 6,000 | 80,000 | 20% | 16,000 |
| Over 90 days | 0 | 100,000 | 50% | 50,000 |
| **Total** | **$300,000** | **$720,000** |  | **$78,600** |

With 30-day terms, the share past due went from 10% to 50%.

**Misconception repair: "Every receivable is as good as cash."** A receivable is a promise. It cannot pay wages today, and part of it may never arrive.

Suppose Larkspur's allowance is only 1% of the total, or $7,200. If the rates above are realistic, it needs $78,600. Recording the extra $71,400 expense would cut profit from $500,000 to $428,600 (ignoring tax). Operating cash flow stays at $160,000, because no cash moves.

Accounting standards (GAAP and IFRS) require an estimate but leave judgment about its inputs. Statements prepared under those rules can still rest on optimistic assumptions, and the rules do not stop someone from misusing that judgment.

#### Faded practice: Tidewater Software

Tidewater bills all its sales on credit.

|  | Last year | This year |
| --- | --- | --- |
| Credit sales | $7,300,000 | $8,030,000 |
| Closing receivables | $1,100,000 | $880,000 |

**Step 1 (done for you):** average daily sales are $20,000 last year and $22,000 this year.

> [!question] Your turn  
> **Step 2:** Find DSO for both years.  
> **Step 3:** Split the change in receivables into a sales part and a speed part. Was cash trapped or released?

> [!check]- Answer & Why  
> **Step 2:** $1,100,000 ÷ $20,000 = **55 days**. $880,000 ÷ $22,000 = **40 days**.
>
> **Step 3:**
>
> - Sales part: ($22,000 − $20,000) × 55 = **+$110,000**
> - Speed part: (40 − 55) × $22,000 = **−$330,000**
> - Net change: **−$220,000**
>
> **$220,000 of cash was released.** A falling receivable is added to profit in the cash-flow statement. Sales grew while the balance shrank, because faster collection more than offset the growth.
>
> This is a one-time release from shortening the line. Staying at 40 days does not release the same amount again.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A. Explain:** Why can slower collection reduce cash while leaving revenue unchanged?
>
> **B. Apply:** Copper Kettle is a kitchen-supply retailer. Some shoppers pay immediately at the till, and restaurants buy on 30-day credit. The quarter has 90 days.
>
| This quarter | Amount |
| --- | --- |
| Till sales (paid immediately) | $1,800,000 |
| Credit sales (same as last quarter) | $900,000 |
| Opening receivables | $350,000 |
| Closing receivables, before allowance | $600,000 |
| Net profit | $200,000 |
| Depreciation | $30,000 |
| Bad-debt allowance | $9,000 |
| Closing receivables older than 90 days | $90,000 |
>
> A manager says: "Receivables are only 20 days of sales, comfortably within our 30-day terms."
>
> 1. Test the manager's claim.
> 2. Find the change in DSO, the cash effect, and operating cash flow. Other working-capital lines did not change.
> 3. Is the allowance believable if about half of invoices older than 90 days are never paid?

> [!check]- Answer & Why  
> **A.** Revenue is recorded when goods or services are delivered. Cash arrives when the customer pays. Waiting longer changes only the second event, so more of the recorded revenue sits in receivables instead of cash. Profit can still fall if some of the money looks uncollectible.
>
> **B1. The claim is wrong.** The manager divided by all sales: $600,000 ÷ $30,000 = 20 days. Till sales never create a receivable, so they hide the delay. Credit sales per day are $900,000 ÷ 90 = $10,000, giving **60 days**, twice the terms.
>
> **B2.** Opening DSO was $350,000 ÷ $10,000 = 35 days, so collection slowed by 25 days. That **trapped $250,000** (25 × $10,000). Operating cash flow is $200,000 + $30,000 − $250,000 = **−$20,000**. The business reported a profit while its operations used cash.
>
> **B3. No.** The over-90 group alone implies about $45,000 of losses, against an allowance of $9,000. Profit before tax effects is overstated by at least $36,000. Ask for the full aging, the largest overdue customers, any disputes or changed terms, and how much has been collected since quarter-end.

### Retention Anchors

**Core primitives**

- **Average daily sales:** credit sales ÷ days in the period.
- **DSO:** receivables ÷ average daily sales, or how many days of sales remain unpaid.
- **Receivable aging:** unpaid invoices sorted by age.

**Causal edges**

- With sales unchanged, DSO up by one day → one more day of sales trapped.
- With sales unchanged, DSO down by one day → one day of sales released.
- With DSO unchanged, higher daily sales → a larger receivables balance.
- Older unpaid invoices → more doubt about collection → possibly a larger allowance and lower profit.

**Boundary conditions**

- Use **credit sales** where you can. Including till sales can hide slow payers.
- Match the days to the sales period (365 for a year, about 90 for a quarter).
- DSO is an average. A reasonable-looking figure can still contain very old invoices.
- Compare DSO with the payment terms and with the company's own history.
- Longer terms may be a deliberate choice, but they still tie up cash.
