## Business-Model Fingerprints: Grocer, Software, Airline

### Advance Organizer

**Where you are:** Chapter 5 of 9, Cost Structure, Operating Leverage, and Survival (unit 32 of 53).

**Prerequisite refreshers:**

- **Operating leverage:** when some costs are fixed, operating profit changes by a larger percentage than revenue does.
- **Income statement:** the period's scorecard, running from revenue, through costs, down to profit.

**Connections backward:** you will reuse *percent of a base* and *percentage change*, and the method of estimating cost behavior from two periods of published statements.

**Problem solved:** companies differ in size, so their dollar amounts are hard to compare. This unit turns each statement into a shape, then uses that shape, the balance sheet, and the cash flows to work out what kind of business produced it.

> [!question] Entry Prediction  
> **Gross margin** is gross profit as a share of revenue. Company X keeps 80 cents of gross profit from each sales dollar. Company Y keeps 25 cents.
>
> 1. Which keeps more **operating** profit from each sales dollar?
> 2. Is Company Y a bad business?
>
> Write down your answers and the reason for each.

> [!check]- Answer & Why  
> Neither question can be answered from gross margin alone.
>
> 1. Operating profit is what remains after operating expenses too. A company with 80 cents of gross profit and 90 cents of operating expenses per sales dollar loses money.
> 2. A small share of each sale can still work if sales are large, little money is tied up, and cash arrives before bills are due. A thin margin does leave less room for error.

### Concrete-to-Abstract Model

#### Grounded case: same profit, different businesses

All amounts are in millions of dollars. Both companies are fictional.

| Line | Company X | Company Y |
| --- | --- | --- |
| Revenue | 1,460 | 7,300 |
| Cost of revenue (cost of goods sold) | 292 | 5,475 |
| Gross profit | 1,168 | 1,825 |
| Operating expenses | 949 | 1,606 |
| **Operating profit** | **219** | **219** |

The operating profits are identical. Now divide every line by that company's own revenue.

| Line | Company X | Company Y |
| --- | --- | --- |
| Revenue | 100% | 100% |
| Cost of revenue | 20% | 75% |
| Gross profit | 80% | 25% |
| Operating expenses | 65% | 22% |
| **Operating profit (operating margin)** | **15%** | **3%** |

X keeps 15 cents of each sales dollar as operating profit. Y keeps 3 cents and needs five times the revenue to earn the same amount.

#### The first new tool: the common-size income statement

A **common-size income statement** restates every line as a percentage of revenue for the same period.

$$
\text{line share}=\frac{\text{line amount}}{\text{revenue}}\times 100\%
$$

**Invariant:** revenue is always 100%, and the subtotals still subtract correctly. For Y, $100-75-22=3$.

**Boundary:** the common-size statement shows where each sales dollar went. It does **not** show which costs are fixed. Statement lines are labeled by function (what the cost was for), so you must infer behavior (what the cost does when sales change).

#### Structural model

```mermaid
flowchart TD
    A["What the business does"] --> B["What drives each cost"]
    A --> C["When customers pay and suppliers are paid"]
    A --> D["How much equipment is needed"]
    B --> E["Common-size shape"]
    B --> F["Profit kept from added revenue"]
    C --> G["Balance sheet traces"]
    D --> H["Depreciation and capital expenditure"]
    E --> I["Matched business model"]
    F --> I
    G --> I
    H --> I
```

No single clue identifies a business. A match is convincing when the four clues agree.

#### The second new tool: incremental margin

**Incremental margin** is the share of *added* revenue that became *added* operating profit.

$$
\text{incremental margin}=\frac{\text{change in operating profit}}{\text{change in revenue}}
$$

Suppose revenue rises by 100 and operating profit rises by 40. The incremental margin is 40%, whatever the old operating margin was.

- **Operating margin** describes the average sales dollar.
- **Incremental margin** describes the change between two periods.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: match three anonymized companies

The three companies are a grocer, a software company, and an airline. The software company sells access to its program for a period, often paid in advance.

##### Step 1: Put all three on a common size

Company Z lists its expenses by type and shows no gross profit line, so here is its statement in full.

| Company Z line | $ millions | Share of revenue |
| --- | --- | --- |
| Revenue | 3,650 | 100% |
| Wages | 1,095 | 30% |
| Fuel | 876 | 24% |
| Equipment rent and maintenance | 438 | 12% |
| Depreciation | 365 | 10% |
| Other operating expenses | 584 | 16% |
| **Operating profit** | **292** | **8%** |

Company X's operating expenses split into research and development (20%), sales and marketing (35%), and general administration (10%). Company Y's split into wages, rent, and other running costs (20%) and depreciation (2%).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 225" role="img" aria-label="Common-size bars for companies X, Y and Z (svg_diagram)" style="width:100%;max-width:740px;font-family:sans-serif">  
<title>Common-size bars for companies X, Y and Z (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="225" fill="`#ffffff`" />  
<text x="20" y="22" font-size="14" font-weight="bold" fill="`#111111`">Where each sales dollar goes (svg_diagram)</text>  
<g font-size="13" fill="`#111111`">  
<text x="20" y="60">Company X</text>  
<rect x="110" y="40" width="116" height="30" fill="`#9ecae1`" />  
<rect x="226" y="40" width="377" height="30" fill="`#fdd0a2`" />  
<rect x="603" y="40" width="87" height="30" fill="`#74c476`" />  
<text x="168" y="60" text-anchor="middle">20%</text>  
<text x="414" y="60" text-anchor="middle">65%</text>  
<text x="646" y="60" text-anchor="middle">15%</text>  
<text x="20" y="105">Company Y</text>  
<rect x="110" y="85" width="435" height="30" fill="`#9ecae1`" />  
<rect x="545" y="85" width="116" height="30" fill="`#fdd0a2`" />  
<rect x="661" y="85" width="11.6" height="30" fill="`#bcbddc`" />  
<rect x="672.6" y="85" width="17.4" height="30" fill="`#74c476`" />  
<text x="327" y="105" text-anchor="middle">75%</text>  
<text x="603" y="105" text-anchor="middle">20%</text>  
<text x="696" y="105">3%</text>  
<text x="20" y="150">Company Z</text>  
<rect x="110" y="130" width="475.6" height="30" fill="`#fdd0a2`" />  
<rect x="585.6" y="130" width="58" height="30" fill="`#bcbddc`" />  
<rect x="643.6" y="130" width="46.4" height="30" fill="`#74c476`" />  
<text x="348" y="150" text-anchor="middle">82%</text>  
<text x="615" y="150" text-anchor="middle">10%</text>  
<text x="667" y="150" text-anchor="middle">8%</text>  
<rect x="110" y="190" width="14" height="14" fill="`#9ecae1`" />  
<text x="130" y="202">Cost of revenue</text>  
<rect x="265" y="190" width="14" height="14" fill="`#fdd0a2`" />  
<text x="285" y="202">Running costs</text>  
<rect x="405" y="190" width="14" height="14" fill="`#bcbddc`" />  
<text x="425" y="202">Depreciation shown</text>  
<rect x="575" y="190" width="14" height="14" fill="`#74c476`" />  
<text x="595" y="202">Operating profit</text>  
</g>  
</svg>

##### Step 2: Read the balance sheet traces

These are year-end balances in millions of dollars. Deferred revenue is money collected for service not yet provided.

| Balance | X | Y | Z |
| --- | --- | --- | --- |
| Accounts receivable | 240 | 60 | 100 |
| Inventory | 0 | 450 | 73 |
| Accounts payable | 40 | 675 | 220 |
| Deferred revenue | 584 | 0 | 730 |
| Property and equipment, after depreciation | 146 | 1,825 | 4,380 |

Company Y collects in 3 days (days sales outstanding), holds goods for 30 days (days inventory outstanding), and pays suppliers in 45 days (days payable outstanding).

$$
\text{cash conversion cycle}=3+30-45=-12\text{ days}
$$

*Why it matters:* Y receives customers' cash about 12 days **before** it pays for the goods.

##### Step 3: Match, and justify from cost behavior

| Company | Match | Cost behavior | Supporting traces | What would weaken the match |
| --- | --- | --- | --- | --- |
| Y | **Grocer** | Goods cost is mostly variable: each extra sale requires buying the item. Rent and much of staffing are fixed or step costs. | 75% goods cost, fast collection, stocked shelves | Long collection times or no inventory |
| X | **Software** | One more user adds little cost. Development spending does not rise automatically with each sale. | 20% cost of revenue, no inventory, large advance payments | Heavy inventory or high goods cost |
| Z | **Airline** | Once flights are scheduled, aircraft, crew, and most fuel are spent whether seats are full or empty. | Equipment is 120% of revenue; tickets are paid before travel | Little equipment or no advance payments |

A subtle point about Z: fuel **varies with flights flown**, but it changes very little when one more passenger boards a scheduled flight. "Fixed" or "variable" depends on what is changing.

##### Step 4: Test the match with a second year

|  | X: Software | Y: Grocer | Z: Airline |
| --- | --- | --- | --- |
| Revenue, year 1 → 2 | 1,460 → 1,752 | 7,300 → 8,030 | 3,650 → 4,015 |
| Operating profit, year 1 → 2 | 219 → 365 | 219 → 292 | 292 → 511 |
| Added revenue | 292 | 730 | 365 |
| Added operating profit | 146 | 73 | 219 |
| **Incremental margin** | **50%** | **10%** | **60%** |

The reasons behind each result:

- **Airline:** added passengers filled capacity that was largely already paid for, so 60 cents of each added dollar became operating profit.
- **Grocer:** each added dollar first had to buy more goods. Some running costs also stepped up.
- **Software:** 50% is below the 80% gross margin, so operating expenses grew along with sales.

##### Step 5: Connect to operating leverage

For a two-year comparison, degree of operating leverage (DOL) can be rewritten as:

$$
\text{DOL}=\frac{\text{incremental margin}}{\text{starting operating margin}}
$$

|  | Software | Grocer | Airline |
| --- | --- | --- | --- |
| DOL | $50/15=3.3$ | $10/3=3.3$ | $60/8=7.5$ |

The grocer and the software company have the same DOL for different reasons. The grocer has a small profit base; the software company keeps more of each added dollar.

Now run the airline backward. Assume costs behave the same way on the way down, and revenue falls 15% from year 1, which is 547.5.

$$
\text{operating profit}=292-0.60\times547.5=-36.5
$$

A 15% fall in sales turns an 8% margin into a loss.

##### Step 6: Follow profit into cash

Year 2 figures, in millions of dollars, using the indirect method. Parentheses mean cash used.

|  | Software | Grocer | Airline |
| --- | --- | --- | --- |
| Net profit | 292 | 234 | 409 |
| Add depreciation | 40 | 160 | 365 |
| Receivables increase | (48) | (6) | (10) |
| Inventory increase | 0 | (45) | (7) |
| Payables increase | 8 | 68 | 22 |
| Deferred revenue increase | 117 | 0 | 73 |
| **Operating cash flow** | **409** | **411** | **852** |
| Capital expenditure | (70) | (220) | (720) |
| **Free cash flow** | **339** | **191** | **132** |

The airline reports the most profit and the least free cash flow, because it spends heavily on equipment. The three-statement chain is:

- Net profit starts the cash flow statement and also increases retained earnings.
- Changes in balance sheet accounts explain why cash differs from profit.
- Capital expenditure raises equipment on the balance sheet; depreciation later lowers it and appears as an expense.

#### Faded practice: the fast grower

Company W says its 75% gross margin and rapid growth prove that its economics work.

| Line, $ millions | Year 1 | Year 1 share | Year 2 | Year 2 share |
| --- | --- | --- | --- | --- |
| Revenue | 800 | 100% | 1,280 | 100% |
| Cost of revenue | 200 | 25% | 320 | ? |
| Gross profit | 600 | 75% | 960 | ? |
| Operating expenses | 760 | 95% | 1,280 | ? |
| Operating profit | (160) | (20%) | (320) | ? |

> [!question] Complete the diagnosis  
> Fill in the year 2 shares, calculate the incremental margin, and judge the company's claim.

> [!check]- Answer & Why  
> Year 2 shares are 25%, 75%, 100%, and (25%).
>
> $$
> \text{incremental margin}=\frac{-320-(-160)}{1280-800}=\frac{-160}{480}\approx-33\%
> $$
>
> Each added sales dollar came with about 33 cents **more** operating loss. Revenue grew 60%, but operating expenses grew about 68%.
>
> The gross margin held steady, yet operating expenses consumed all of revenue. Growth so far has not shown that the economics work. It could improve if some spending is temporary and stops rising, but that needs evidence from later periods.
>
> DOL is not useful here because the starting operating profit is negative.

#### Misconception repair

##### "A thin margin means a bad business."

The grocer's 3% margin comes with a negative cash conversion cycle. It also earns $219/1825=12\%$ in operating profit per dollar of property and equipment, against $292/4380\approx6.7\%$ for the airline.

The risk is real, though. If goods cost rose from 75% to 76% of revenue with nothing else changing, the grocer would lose 73 of its 219 operating profit, one third of the total. Judge a thin margin together with sales volume, money tied up, cash timing, and stability.

##### "A high gross margin guarantees operating profit."

Company W keeps 75 cents of gross profit and still loses money. Gross profit must cover operating expenses before any operating profit exists.

##### "Net profit is the cash the business generated."

Step 6 shows otherwise. Customer prepayments, unpaid supplier bills, inventory, depreciation, and capital expenditure all separate profit from cash.

##### "Following accounting standards means profit cannot be shaped."

GAAP and IFRS require estimates, and estimates involve judgment.

Suppose the airline's aircraft cost 7,300, were expected to last 20 years with no value at the end, and are 8 years old. Annual depreciation is 365, and 4,380 of cost remains undepreciated. Management now says 15 years remain instead of 12.

|  | Before | After |
| --- | --- | --- |
| Annual depreciation | $4380/12=365$ | $4380/15=292$ |
| Operating profit | 292 | 365 |
| Operating margin | 8% | 10% |

Operating profit rises 25%, while no extra ticket is sold and this change moves no cash.

The change can be fully legitimate if evidence shows the aircraft will last longer. It is a **red flag** worth investigating if it arrives just in time to meet a profit target, lacks an operating reason, or is out of line with similar companies. Read the notes to the statements for changes in estimates.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> An airline has an 8% operating margin but a 60% incremental margin. Explain how both can be true, and why this is dangerous when demand falls.

> [!check]- Answer & Why  
> The operating margin spreads all costs over all revenue. The incremental margin looks only at what changed.
>
> Flights already scheduled carry large costs that change little with one more passenger, so much of an added ticket becomes profit. The same structure works in reverse: a lost ticket removes revenue but removes little cost. Profit therefore falls quickly from a small base.

> [!question] Transfer: diagnose an unseen company  
> Company T describes itself as a software business that has "doubled its operating margin." All amounts are in millions of dollars.
>
| Item | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,460 | 1,825 |
| Cost of revenue | 292 | 365 |
| Research and development expense | 365 | 310 |
| Other operating expenses | 657 | 785 |
| Operating profit | 146 | 365 |
| Year-end accounts receivable | 240 | 550 |
| Year-end deferred revenue | 584 | 456 |
>
> In year 2, net profit is 292, depreciation is 60, equipment purchases are 73, and there are no other balance sheet changes apart from the item below. The company also paid 146 for development work and recorded it as an asset (**capitalized** it) instead of an expense. This is shown under investing cash flow, and none of it has been amortized yet. It did not do this in year 1.
>
> Diagnose the reported improvement, using common-size figures, incremental margin, and cash flow.

> [!check]- Answer & Why  
> **Reported picture**
>
| Share of revenue | Year 1 | Year 2 |
| --- | --- | --- |
| Cost of revenue | 20% | 20% |
| Research and development | 25% | 17% |
| Other operating expenses | 45% | 43% |
| Operating margin | 10% | 20% |
>
> Reported incremental margin is $(365-146)/365=60\%$.
>
> **Accounting effect:** total development spending is $310+146=456$, which is still 25% of revenue. Spending did not become leaner; part of it moved to the balance sheet. Treating it as an expense gives operating profit of $365-146=219$, a 12% margin, and an incremental margin of only $(219-146)/365=20\%$.
>
> **Receivables:** average daily sales went from 4 to 5, but days sales outstanding rose from 60 to 110. Revenue is being recorded much faster than cash is collected.
>
> **Deferred revenue:** it fell from 40% to 25% of revenue. Customers are paying less in advance.
>
> **Cash:**
>
> - Operating cash flow: $292+60-310-128=-86$
> - Free cash flow: $-86-73-146=-305$
>
> The company reports 292 of net profit while free cash flow is negative 305.
>
> **Verdict:** the improvement is poorly supported. Capitalizing development can be allowed under accounting standards when conditions are met, so this alone does not show wrongdoing. Combined with slower collection and fewer advance payments, it calls for checking the capitalization policy, the age of receivables, the bad-debt allowance, and the terms offered to customers.
>
> **Why free cash flow helps:** expensing or capitalizing the 146 changes operating cash flow, but free cash flow stays at negative 305 either way.

### Retention Anchors

**Core primitives**

- Common-size line = line amount ÷ revenue.
- Incremental margin = change in operating profit ÷ change in revenue.
- DOL (two-period) = incremental margin ÷ starting operating margin.

**Causal edges**

- What the business does → cost behavior → common-size shape and incremental margin.
- Payment timing → receivables, payables, deferred revenue → cash that differs from profit.
- Equipment needs → capital expenditure now, depreciation later.
- Large fixed costs + falling sales → profit drops faster than revenue.

**Typical fingerprints** [Inference: rough rules of thumb for illustration; real companies overlap]

| Model | Income statement | Balance sheet |
| --- | --- | --- |
| Grocer | High goods cost, thin operating margin | Inventory, large payables, few receivables |
| Software | Low cost of revenue, large development and selling expenses | No inventory to speak of, deferred revenue |
| Airline | Wages, fuel, depreciation | Heavy equipment, advance ticket money |

**Boundary conditions**

- Incremental margin mixes changes in volume, prices, sales mix, and costs. It is not a pure contribution margin ratio.
- It can mislead when revenue barely changes, when a step cost jumps, or when one-time items appear.
- Companies may place similar costs on different lines, which affects gross margin comparisons.
- A fingerprint identifies a likely model. It does not prove that the company is healthy or that its accounting is sound.
