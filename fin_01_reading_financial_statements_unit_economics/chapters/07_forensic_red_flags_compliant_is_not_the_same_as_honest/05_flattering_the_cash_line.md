## Flattering the Cash Line

### Advance Organizer

**Where you are.** This is Chapter 7, on forensic red flags, meaning warning signs that a set of statements looks healthier than the business is.

**What you bring**

- **Rising profit, flat cash:** judgment calls in accounting can lift profit without lifting cash.
- **Payable days:** paying suppliers later leaves cash in your account for longer.
- **Free cash flow:** this is operating cash flow minus capital spending, and financing cash flow shows money raised from or returned to lenders and owners.

**The problem solved.** Many readers distrust profit and trust cash. But the operating cash flow line can be flattered too. You will learn to separate cash the business can produce again from cash that was borrowed or pulled forward.

> [!question] Entry Prediction  
> A furniture retailer reports net profit up from $18m to $24m, and operating cash flow up from $30m to $94m. Sales rose 25%, yet customers owe it *less* than a year ago. It owes suppliers $100m, up from $40m.
>
> How much of the $94m can the business produce again: nearly all, about half, or very little? Commit, and name the reason.

> [!check]- Answer & Why  
> **Very little, about $14m in this case.** The clues are that receivables fell while sales grew, and payables grew far faster than sales. Both raise cash. Neither shows that the stores got better at earning it. You will prove the $14m below.

### Concrete-to-Abstract Model

#### Three moves on a $100 bill

**1. Selling receivables (factoring).** A customer owes you $100 in 60 days. A finance firm (the *factor*) buys that invoice today for $98. You get cash now, but nothing arrives in 60 days, because the customer's payment belongs to the factor. The $2 is the price of getting paid early.

**2. Supplier finance program** (also called *reverse factoring*). You owe a supplier $100 in 60 days. You arrange for a bank to pay the supplier early, minus a fee, and you pay the bank the $100 on day 150. The supplier is happy, and you keep your cash for 90 extra days.

**3. Period-end cash window dressing.** A $100 bill is due December 29. You pay it on January 3. The December 31 balance sheet shows $100 more cash, and it is gone days later.

#### The supplier finance structure

```mermaid
flowchart LR
    S["Supplier"] -->|"1. delivers goods"| C["Company"]
    B["Bank"] -->|"2. pays supplier early, less a fee"| S
    C -->|"3. pays bank much later"| B
    B -.->|"if bank withdraws the program"| R["Company must pay sooner: cash drains"]
```

Ordinary trade credit has two parties: you and your supplier. Here a lender has stepped into the middle. The extra 90 days exist because a bank is willing to fund them, and the bank can stop, often just when the company looks weak.

The amount usually still sits in accounts payable, and payments still run through operating cash flow. (Some arrangements are classed as debt, depending on their terms.) US GAAP, from 2023, and IFRS, from 2024, require companies to report the size of these programs in the notes, the explanatory pages attached to the statements.

#### The picture to hold

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![A tank filled by a spring and a borrowed bucket, read by an inspector, with a pipe that later drains the borrowed water.](Attachments/ch07_it05_v1.jpg)
*The gauge reads one instant. It cannot tell spring water from borrowed water.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The **spring** is cash from normal operations. The **bucket** is a boost. The **level** is cash, a balance at an instant.

The analogy has limits. A factored invoice is not literally returned: the reversal is that the customer's payment never reaches you. And a program that keeps its size can stay in place for years.

#### The invariant

A boost raises this year's operating cash only to the extent that it **grew** during the year. Apply the roll-forward idea to each of the three balances:

$$
\text{Repeatable operating cash} = \text{Reported} - \Delta F - \Delta S - \Delta H
$$

Here $\Delta$ means closing amount minus opening amount.

| Symbol | Balance to track | Warning signs |
| --- | --- | --- |
| $F$ | Invoices sold that customers have not yet paid | Days sales outstanding (DSO) falls while sales grow; notes mention sold receivables |
| $S$ | Amount owed under supplier finance | Days payable outstanding (DPO) jumps; notes mention supplier finance |
| $H$ | Payments deliberately held past period end | Cash and payables spike at year-end, then fall early next period |

If a balance **shrank**, $\Delta$ is negative and you add cash back, because this year carried the cost of an earlier boost.

"Repeatable" here means cleared of these three boosts. It does not certify that everything left will recur.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Marlow & Pine

Marlow & Pine sells furniture through its own stores and in bulk to hotels on credit. All figures are in $m.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400 | 500 |
| Cost of goods sold | (240) | (300) |
| **Gross profit** | 160 | 200 |
| Operating expenses, including depreciation | (132) | (160) |
| **Operating profit** | 28 | 40 |
| Interest and fees | (4) | (8) |
| Tax | (6) | (8) |
| **Net profit** | 18 | 24 |

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 20 | 40 |
| Accounts receivable | 40 | 30 |
| Inventory | 60 | 80 |
| Property and equipment, net | 180 | 205 |
| **Total assets** | **300** | **355** |
| Accounts payable | 40 | 100 |
| Bank debt | 80 | 59 |
| Equity | 180 | 196 |
| **Total liabilities + equity** | **300** | **355** |

The statements link together: equity rises by profit less dividends ($180 + 24 - 8 = 196$), and the change in cash comes from the cash-flow statement in Step 4.

#### Step 1: Test the balances against sales

| Measure | Year 1 | Year 2 |
| --- | --- | --- |
| DSO | 37 days | 22 days |
| Days inventory outstanding | 91 days | 97 days |
| DPO | 61 days | 122 days |

**Why:** balances normally grow with activity. Receivables shrinking while sales rise, and payable days doubling, each need a cause.

#### Step 2: Find and size each boost

All three were zero at the end of Year 1. At the end of Year 2:

- **$F = 30$.** The notes show hotel invoices sold outright to a factor, so the factor bears the loss if a hotel never pays. Under the rules, that sale removes the receivable and the cash counts as operating. (If Marlow had kept the main risk, it would generally be recorded as borrowing.)
- **$S = 40$.** The notes show this much of accounts payable sits in a supplier finance program.
- **$H = 10$.** This is your estimate from the first-quarter report: bills due in late December were paid in January. Companies rarely state this outright.

**Why:** the warning signs tell you where to look. The amounts tell you how much to remove.

#### Step 3: Restate operating cash

$$
94 - 30 - 40 - 10 = 14
$$

**Why:** reported operating cash flow *more than tripled* from $30m. Repeatable operating cash *fell by more than half*.

#### Step 4: Carry it through the cash-flow statement

| Cash-flow statement | Year 1 | Year 2 reported | Year 2 restated |
| --- | --- | --- | --- |
| Net profit | 18 | 24 | 24 |
| Add back depreciation | 18 | 20 | 20 |
| Receivables change | (4) | 10 | (20) |
| Inventory change | (6) | (20) | (20) |
| Payables change | 4 | 60 | 10 |
| **Operating cash flow** | **30** | **94** | **14** |
| Capital spending | (25) | (45) | (45) |
| **Free cash flow** | **5** | **49** | **(31)** |
| Dividends | (6) | (8) | (8) |
| Bank debt change | 3 | (21) | (21) |
| Factoring and supplier finance funding | 0 | 0 | 70 |
| **Change in cash** | **2** | **20** | **10** |

**Why:** the factor's and bank's $70m is funding, so it belongs in financing. The held $10m is not funding at all. In the restated view it has simply been paid.

#### Step 5: Check the restated balance sheet

| Year 2 year-end | Reported | Restated |
| --- | --- | --- |
| Cash | 40 | 30 |
| Receivables | 30 | 60 |
| Inventory + property and equipment | 285 | 285 |
| **Total assets** | **355** | **375** |
| Accounts payable | 100 | 50 |
| Debt and debt-like funding | 59 | 129 |
| Equity | 196 | 196 |
| **Total liabilities + equity** | **355** | **375** |

It balances. Marlow appeared to double its cash *and* repay debt. Restated, debt-like funding rose from $80m to $129m. Underlying DSO is 44 days (hotels are paying more slowly), and underlying DPO is unchanged at 61 days.

#### Step 6: Ask whether the growth pays

Of the $100m sales growth, $60m came from hotels and $40m from 10 new stores. Here is one store per year, in $m:

| One store | Mature | New, first year |
| --- | --- | --- |
| Sales | 8.0 | 4.0 |
| Cost of goods sold (60%, variable) | (4.8) | (2.4) |
| Delivery and payment costs (5%, variable) | (0.4) | (0.2) |
| Rent, staff, utilities (fixed) | (1.9) | (1.9) |
| **Store-level contribution** | **0.9** | **(0.5)** |

Each sales dollar leaves 35 cents after variable costs. A store therefore breaks even at $1.9 / 0.35 \approx 5.4$, or $5.4m of sales. New stores are below that. Each costs $4.5m to open and would repay it in 5 years *only if* it reaches mature performance. Growth has added fixed costs before it has proved it can cover them.

#### Misconception repair

| Tempting belief | What Marlow shows | Better rule |
| --- | --- | --- |
| Rising operating cash flow proves earnings are real | Cash flow tripled while repeatable cash fell | Test where the cash came from |
| Supplier finance is ordinary trade credit | A bank funds $40m and can withdraw | Treat it as debt-like |
| Net profit equals cash generated | Profit 24, reported cash 94, repeatable cash 14 | Reconcile all three |
| Fast sales growth proves the unit economics | New stores lose $0.5m each in year one | Test contribution per unit |
| Following GAAP or IFRS rules out flattery | These moves can all be reported within the rules | Compliance limits the latitude; it does not remove it |

None of this proves fraud. Factoring and supplier finance are legitimate tools. The error is reading their cash as if operations had earned it.

#### Faded practice: Tallyfox

Tallyfox sells software subscriptions. It factors annual invoices and runs a supplier finance program for its cloud hosting bills. Reported operating cash flow is $18m and capital spending is $6m.

| Balance, $m | Opening | Closing |
| --- | --- | --- |
| Sold invoices still unpaid by customers | 6 | 15 |
| Supplier finance owed | 5 | 2 |
| Payments held past year-end | 2 | 7 |

Step 1 is done for you: $\Delta F = 15 - 6 = 9$, so subtract **9**, not 15. The first $6m of the program already existed at the start of the year.

> [!question] Finish the restatement  
> Find $\Delta S$ and $\Delta H$, then repeatable operating cash flow and restated free cash flow.

> [!check]- Answer & Why
>
> - $\Delta S = 2 - 5 = -3$. The program shrank, so Tallyfox used $3m of this year's cash to unwind an earlier boost. Subtracting a negative adds it back.
> - $\Delta H = 7 - 2 = 5$. Holding $7m helped this year, but paying last year's held $2m hurt it. The net boost is $5m.
> - Repeatable operating cash: $18 - 9 - (-3) - 5 = 7$, or $7m.
> - Free cash flow: reported $18 - 6 = 12$; restated $7 - 6 = 1$.
>
> Most of the apparent spare cash was not produced by repeatable operations.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why starting a supplier finance program raises operating cash flow without improving the business. Then say what happens if the bank ends it.

> [!check]- Answer & Why  
> The bank pays the supplier, so the company's own payment moves later. Less cash leaves during the period, and payables rise, which the cash-flow statement counts as a source of operating cash. Sales, costs and margins need not change at all.
>
> Economically, the company has borrowed from a bank to pay a supplier. If the bank withdraws, and suppliers will not wait as long on their own, the company must pay sooner. Payables shrink and cash drains, possibly when it is least able to raise more.

> [!question] 2. Transfer to a new case  
> Quillstack, a software company, grew revenue 40% and reports a net loss of $6m. Operating cash flow went from negative $4m last year (no boosts) to **positive $8m**.
>
> - In December it offered a large discount for paying three years upfront. It collected $9m that relates to years two and three, recorded as deferred revenue.
> - Sold invoices still unpaid by customers rose from zero to $4m.
> - A typical customer pays $500 a month at a 70\% gross margin, 4\% of customers leave each month, and winning one costs $9,000.
>
> (a) Restate operating cash flow. (b) Does the growth show a healthy business?

> [!check]- Answer & Why  
> **(a)** $8 - 9 - 4 = -5$, or **negative $5m**, slightly worse than last year.
>
> The $4m is factoring. The $9m is not debt, and it properly counts as operating cash under the rules. But it is a **pulled-forward boost**: those customers will not pay again in years two and three, while Quillstack must still serve them. The normal first-year prepayment is not removed.
>
> **(b)** No. Monthly gross profit per customer is $500 \times 0.70 = 350$, or $350. Average lifetime is $1 / 0.04 = 25$ months. Undiscounted lifetime value is $350 \times 25 = 8{,}750$, or $8,750, **below** the $9,000 cost of winning the customer. Payback takes about 26 months, longer than the average customer stays.
>
> On these figures, faster growth loses more money. The discount would lower lifetime value further for those who took it. The positive cash line hid both problems.

### Retention Anchors

**Core primitives**

- **Factoring:** selling what customers owe you, to get cash early for a fee.
- **Supplier finance:** a bank pays your supplier, and you pay the bank later.
- **Window dressing:** timing payments or collections to flatter cash on the reporting date.

**Causal edges**

- Sold receivables grow → receivables fall → operating cash rises.
- Supplier finance grows → payables rise → operating cash rises, along with debt-like risk.
- Payments held past year-end → cash and payables both rise → both reverse soon after.
- Boost shrinks → operating cash is depressed.

**Boundary conditions**

- Adjust cash flow by the **change** in a boost, not its total.
- Adjust the balance sheet by the **level** still outstanding.
- A steady program adds no change to this year's cash flow, but its withdrawal risk remains.
- A warning sign is a reason to look, not proof of wrongdoing.
- Cleaner cash flow still needs sound unit economics behind it.
