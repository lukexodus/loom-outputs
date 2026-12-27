## Debt: The Second Lever

### Advance Organizer

**Where you are.** You have seen the first lever: fixed operating costs make operating profit swing harder than sales. Borrowed money adds a second lever below operating profit.

**What you bring:**

- **Operating leverage:** with fixed costs in place, a percentage change in sales causes a larger percentage change in operating profit.
- **Balance sheet claims:** lenders are owed set amounts, and owners keep what is left.
- **Financing and free cash flow:** repaying a loan is a financing outflow, and free cash flow is operating cash flow minus capital expenditure.

**The problem.** Harbor Home Goods, an invented retailer, reports a profit. Can it pay what it owes? All figures are in $ millions.

| Income statement, expected year |  |
| --- | --- |
| Sales | 100 |
| Variable costs (60% of sales) | (60) |
| Contribution margin | 40 |
| Fixed operating costs (includes depreciation of 3) | (32) |
| **Operating profit** | **8** |
| Interest | (4) |
| Tax at 25% | (1) |
| **Net profit** | **3** |

| Balance sheet today |  |  |  |
| --- | --- | --- | --- |
| Cash | 6 | Accounts payable | 12 |
| Inventory | 30 | Debt due within one year | 20 |
| Store equipment, net | 44 | Debt due in four years | 30 |
|  |  | Equity | 18 |
| **Total assets** | **80** | **Total liabilities and equity** | **80** |

The expected cash flow statement shows operating cash flow of 6 (net profit 3 plus depreciation 3) and capital expenditure of 2.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. If sales fall 10%, will operating profit still be larger than interest?
> 2. If sales do **not** fall, can Harbor repay the 20 from its own cash?

> [!check]- Answer & Why
>
> 1. **Only just equal.** Contribution margin falls to 36 and fixed costs stay at 32, so operating profit is 4. Interest is still 4.
> 2. **No.** Opening cash 6, plus operating cash flow 6, minus capital expenditure 2, gives 10. The repayment is 20. A profit of 3 does not produce the missing 10.

### Concrete-to-Abstract Model

#### 1. One loan, three statements

The **principal** is the borrowed amount still owed. **Interest** is the price paid for using it. They travel through the statements differently.

| Event | Income statement | Cash flow statement | Balance sheet |
| --- | --- | --- | --- |
| Borrow 50 | Nothing | Financing +50 | Cash +50, debt +50 |
| Incur and pay interest of 4 (before tax effects) | Expense of 4 | Outflow of 4 | Cash −4, equity −4 |
| Repay 20 | **Nothing** | Financing −20 | Cash −20, debt −20 |

Under US accounting standards (US GAAP), interest paid sits in operating cash flow. International standards (IFRS) have allowed a choice, and the newer IFRS 18, effective for periods starting in 2027, generally puts it in financing for non-financial companies. Check where a company shows it before comparing cash flows. This unit uses operating.

#### 2. Interest as a fixed charge

**Interest is a fixed charge:** it does not shrink when sales shrink. It depends on the amount borrowed and the rate. Harbor owes 50 at 8%, so it pays 4 in a good year or a bad one.

("Fixed" here means fixed with respect to sales. If a loan's rate resets with market rates, the charge can still change.)

| Sales | Contribution margin | Fixed operating costs | Operating profit | Interest | Profit before tax | Interest coverage |
| --- | --- | --- | --- | --- | --- | --- |
| 100 | 40 | 32 | 8 | 4 | 4 | 2.0 |
| 95 | 38 | 32 | 6 | 4 | 2 | 1.5 |
| 90 | 36 | 32 | 4 | 4 | 0 | 1.0 |
| 85 | 34 | 32 | 2 | 4 | (2) | 0.5 |

**Interest coverage** is the number of times operating profit could pay the interest:

$$
\text{Interest coverage}=\frac{\text{Operating profit}}{\text{Interest expense}}
$$

Watch the two levers multiply. A 5% sales fall cuts operating profit by 25% (from 8 to 6). It cuts profit before tax by 50% (from 4 to 2). Operating leverage did the first step, and interest did the second.

**Figure (svg_diagram): where operating profit stops covering interest**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Operating profit versus interest (svg_diagram)</title>  
<rect x="166.7" y="40" width="173.3" height="260" fill="`#d97706`" opacity="0.15" />  
<line x1="80" y1="300" x2="600" y2="300" stroke="currentColor" />  
<line x1="80" y1="40" x2="80" y2="300" stroke="currentColor" />  
<line x1="80" y1="256.7" x2="600" y2="256.7" stroke="currentColor" stroke-dasharray="3 4" opacity="0.6" />  
<line x1="80" y1="170" x2="600" y2="170" stroke="`#dc2626`" stroke-width="2.5" />  
<line x1="80" y1="300" x2="600" y2="40" stroke="`#2563eb`" stroke-width="3" />  
<circle cx="513.3" cy="83.3" r="5" fill="`#2563eb`" />  
<circle cx="340" cy="170" r="5" fill="`#dc2626`" />  
<circle cx="166.7" cy="256.7" r="5" fill="`#2563eb`" />  
<g fill="currentColor">  
<text x="80" y="28">Operating profit (blue), millions</text>  
<text x="596" y="162" text-anchor="end">Interest = 4 (red)</text>  
<text x="502" y="76" text-anchor="end">Today: sales 100, profit 8</text>  
<text x="352" y="192">Coverage 1.0 at sales 90</text>  
<text x="178" y="276">Operating break-even: 80</text>  
<text x="253" y="58" text-anchor="middle">Profit, but below interest</text>  
<text x="70" y="261" text-anchor="end">0</text>  
<text x="70" y="175" text-anchor="end">4</text>  
<text x="70" y="88" text-anchor="end">8</text>  
<text x="80" y="318" text-anchor="middle">75</text>  
<text x="166.7" y="318" text-anchor="middle">80</text>  
<text x="340" y="318" text-anchor="middle">90</text>  
<text x="513.3" y="318" text-anchor="middle">100</text>  
<text x="340" y="340" text-anchor="middle">Sales, millions</text>  
</g>  
</svg>

**The rule behind the picture.** For this test, add interest to fixed costs:

$$
\text{Sales at coverage }1.0=\frac{\text{Fixed operating costs}+\text{Interest}}{\text{Contribution margin ratio}}=\frac{32+4}{0.40}=90
$$

Without debt, Harbor's sales could fall 20% before operating profit reached zero. With debt, they can fall only 10% before profit before tax reaches zero.

#### 3. Debt maturity

**Debt maturity** is when the principal must be repaid. One company can have several dates. Harbor owes 20 within a year and 30 in four years.

Coverage cannot see these dates, because repayment is not an expense. You need a second test, run for each period in which debt falls due:

$$
\text{Opening cash}+\text{Free cash flow}\ \ge\ \text{Repayment due}
$$

This assumes no new borrowing, share sales, asset sales or dividends. Interest is already inside free cash flow here, so do not subtract it again.

```mermaid
flowchart TD
    A["Sales fall"] --> B["Operating profit falls faster"]
    B --> C{"Operating profit covers interest?"}
    I["Interest stays put"] --> C
    C -- "No" --> D["Gate 1 fails: interest must come from cash or new money"]
    B --> E["Free cash flow usually weakens"]
    E --> F{"Opening cash + free cash flow covers repayment?"}
    M["Maturity date arrives"] --> F
    F -- "No" --> G["Gate 2 fails: find new money or miss the payment"]
```

The gates can fail separately. Missing a promised payment is called **default**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor with a 10% sales fall

Assume the cost behaviour holds, and unsold goods raise inventory by 2.

**Step 1: Rebuild operating profit.** Sales are 90 and variable costs are 54, leaving 36. Subtract fixed costs of 32 to get 4.  
*Why:* only variable costs fall with sales.

**Step 2: Test coverage.** $4/4=1.0$. Profit before tax and net profit are both 0.  
*Why:* all operating profit now goes to the lender.

**Step 3: Move from profit to cash.**

| Cash line | Amount |
| --- | --- |
| Net profit | 0 |
| Add back depreciation | 3 |
| Inventory increase | (2) |
| **Operating cash flow** | **1** |
| Capital expenditure | (2) |
| **Free cash flow** | **(1)** |

*Why:* depreciation used no cash this year, while buying extra inventory did.

**Step 4: Test the maturity.** Cash available is $6+(-1)=5$. The repayment is 20, so the gap is **15**.  
*Why:* repayment uses cash and never appeared in net profit.

**Step 5: Check the balance sheet just before repayment.**

- Assets are cash 5, inventory 32 and equipment 43, for a total of 80.
- Liabilities of 62 plus equity of 18 also total 80.

Paying 20 out of 5 is impossible. Harbor must **refinance** (replace the old loan with a new one), raise money from owners, sell assets, or default. A lender looking at coverage of 1.0 has good reason to refuse or to charge more, which would raise the fixed charge again.

#### Faded practice: Pier Outfitters

Pier has sales of 200, variable costs of 70%, fixed operating costs of 44 (including depreciation of 5) and interest of 6. It has opening cash of 4 and owes 12 this year.

Sales then fall 10%. Accounts payable **rises** by 6, capital expenditure is 3, tax is 25%, and other working capital is unchanged.

**Given:** sales are 180, contribution margin is $180\times0.30=54$, and operating profit is $54-44=10$.

> [!question] Complete the diagnosis
>
> 1. Find interest coverage and net profit.
> 2. Find free cash flow and the cash left after repayment.
> 3. Remove the payables increase. Does your verdict change, and why should you check this?

> [!check]- Answer & Why
>
> 1. Coverage is $10/6\approx1.67$. Profit before tax is 4, tax is 1, and net profit is 3.
> 2. Operating cash flow is $3+5+6=14$. Free cash flow is $14-3=11$. Cash after repayment is $4+11-12=3$.
> 3. **Yes.** Without the 6, cash available is $4+5=9$, which is 3 short of the repayment. Lower sales would normally mean fewer purchases and lower payables. A rise suggests Pier may be paying suppliers late to repay the lender. Better negotiated terms could also explain it, so read the notes and check days payable outstanding.

#### Repairing two misconceptions

**"A profitable firm can always service its debt."** To *service* debt is to pay its interest and principal on time. Harbor expects net profit of 3 yet is 10 short of its repayment. Profit measures value earned minus value used up. It does not say that enough cash will exist on a given date.

**"Covering the interest means the debt is safe."** Harbor's expected coverage is 2.0. That ratio says nothing about the 20 falling due, and a 10% sales fall would take it to 1.0. No single coverage number is safe for every business.

#### Red flags the ratio can hide

| What you see | Why it matters | What to check |
| --- | --- | --- |
| Debt due soon exceeds cash plus likely free cash flow | Repayment depends on outside money or asset sales | Balance sheet and debt maturity notes |
| Payables rise while sales fall | Operating cash flow may be temporarily flattered | Days payable outstanding |
| Coverage improves but cash does not | An estimate may have raised operating profit | Changes in useful lives and allowances |
| Sales grow and coverage falls | Borrowed growth is not paying its way well | New interest against new operating profit |
| Year-end cash looks unusually high | A seasonal peak may hide a low point when payment is due | Balances at other dates |

Two examples show why the middle rows matter:

- **Following accounting rules does not rule out flattering choices.** If Harbor lengthens its equipment's useful life and depreciation falls from 3 to 2, operating profit becomes 9. Coverage rises from 2.0 to 2.25, but the change brings in no cash. Standards permit justified changes in estimates, so judge whether this one is justified.
- **Revenue growth does not prove the economics work.** Suppose borrowed money funds new stores, lifting sales from 100 to 120, operating profit from 8 to 9 and interest from 4 to 7. Sales grow 20%, while coverage falls to about 1.29.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> Borrowing changes none of Harbor's operating costs. Why does it still shrink the sales fall Harbor can absorb before losing money before tax?

> [!check]- Answer & Why  
> Interest is an extra charge that does not fall with sales. The contribution margin must now cover fixed operating costs **and** interest. That uses up part of the cushion, raising the sales needed from 80 to 90. Operating profit at any sales level is unchanged, but less of it, if any, is left for owners.

> [!question] 2. Stress a new company  
> Lumen Furniture has these figures:
>
> - Sales of 60, variable costs of 50%, and fixed operating costs of 24 (including depreciation of 2)
> - Interest of 2 a year, tax of 25%, and capital expenditure of 1 a year
> - Opening cash of 5, with no repayment in year 1 and 25 due at the end of year 2
> - No working capital changes
>
> Year 1 sales are 60. Year 2 sales fall to 54. A manager says, "We cover interest 3 times and owe nothing this year, so the debt is safe."
>
> Find year 2 coverage, the sales level at coverage 1.0, and any cash gap at maturity. Then judge the claim.

> [!check]- Answer & Why  
> **Year 1:** operating profit is $30-24=6$, so coverage is 3.0. Net profit is 3, free cash flow is $3+2-1=4$, and closing cash is 9.
>
> **Year 2:** operating profit is $27-24=3$, so coverage is 1.5. Net profit is 0.75 and free cash flow is $0.75+2-1=1.75$.
>
> **Coverage 1.0:** sales are $(24+2)/0.50=52$, about 13% below 60.
>
> **Maturity:** cash available is $9+1.75=10.75$. Against 25 due, the gap is **14.25**.
>
> **Verdict:** the claim is wrong. Gate 1 passes in both years, but Gate 2 fails in year 2. "Nothing due this year" only delays the test. Even with sales held at 60, cash available would be only $9+4=13$.

### Retention Anchors

**Core primitives**

- **Interest as a fixed charge:** it does not fall when sales fall.
- **Interest coverage:** operating profit divided by interest expense.
- **Debt maturity:** the date principal must be repaid.

**Causal edges**

- Sales fall → operating profit falls faster → coverage falls.
- Interest → profit before tax swings even harder than operating profit.
- Repayment → cash and debt both fall, with no expense recorded.
- Weak coverage → new borrowing may become harder or costlier.

**Boundary conditions**

- Coverage below 1.0 is a serious warning, but cash on hand may still pay the interest for a while.
- Coverage above 1.0 does not show that principal can be repaid.
- The sales formula holds only while the variable cost percentage, fixed costs and interest stay as assumed.
- Annual totals can hide a cash shortfall on a particular date within the year.

**The two questions to carry forward:** Does operating profit cover interest? Will there be cash when the principal falls due?
