## Blind Case: The Expanding Retailer

### Advance Organizer

**Goal.** You will take a retail chain you have never seen and, from its three statements and store metrics, decide how healthy it really is.

**Refresher (ch08.it02).** For each odd number, name an innocent and a dangerous explanation, then find the evidence that would differ between them.

**When to use this.** Use it when you have at least two periods of statements and some store data, and nobody has told you what is wrong.

Two new tools organize the answer:

- **Severity-ranked findings** are your conclusions ordered by how badly and how soon each could hurt the business, not by the order you found them.
- A **diagnostic memo** is a short written diagnosis: the verdict first, then the ranked findings, each with computed evidence, a rival explanation and a test.

This unit builds on ch04.it06 (which trap is this?), ch05.it06 (debt as a second lever) and ch06.it03 (store economics and same-store sales).

> [!question] Entry Prediction  
> Larkfield Home, a fictional home-goods chain, reports that stores grew from 40 to 60, revenue rose 40%, and net profit rose 50%. An auditor signed the statements as compliant with accounting standards (GAAP).
>
> Predict: did its cash rise or fall? Is its underlying business earning more or less?

> [!check]- Answer & Why  
> Cash **fell** from 30 to 14, and profit from the underlying business fell by about 69%.
>
> None of the headline facts rules this out. Profit is not cash, because goods can be bought, stored or sold on credit on a different timeline from the money. Revenue can grow just by adding stores while each older store weakens. Accounting standards allow judgment, so compliant statements can still flatter results.

### Conceptual Why + Worked Example

#### Why the order of questions matters

Headlines pull your attention to growth and profit, which are easy to flatter. A fixed order makes you test the foundations first.

```mermaid
flowchart TD
    A["1. Do the statements tie?"] --> B["2. Does profit become cash?"]
    B --> C["3. Is the profit repeatable?"]
    C --> D["4. Does each store earn its keep?"]
    D --> E["5. Can it pay what is coming due?"]
    E --> F["Rank findings by severity"]
    F --> G["Write the diagnostic memo"]
```

All amounts below are in $ millions. Parentheses mean negative. These teaching statements are simplified and treat store rent as an operating cost.

#### The raw material

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 400 | 560 |
| Cost of goods sold | (240) | (336) |
| **Gross profit** | 160 | 224 |
| Store operating costs | (100) | (157) |
| Head-office overhead | (30) | (35) |
| Depreciation | (10) | (12) |
| Gain on building sale | 0 | 14 |
| **Operating profit** | 20 | 34 |
| Interest | (4) | (10) |
| Tax | (4) | (6) |
| **Net profit** | 12 | 18 |

| Balance sheet (year end) | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 14 |
| Accounts receivable | 8 | 26 |
| Inventory | 60 | 126 |
| Property and equipment, net | 90 | 120 |
| **Total assets** | 188 | 286 |
| Accounts payable | 40 | 86 |
| Accrued expenses | 10 | 12 |
| Debt | 50 | 88 |
| Share capital | 40 | 40 |
| Retained earnings | 48 | 60 |
| **Total liabilities + equity** | 188 | 286 |

| Cash-flow statement | Year 1 | Year 2 |
| --- | --- | --- |
| Net profit | 12 | 18 |
| Add back depreciation | 10 | 12 |
| Remove gain on sale | 0 | (14) |
| Change in receivables | (1) | (18) |
| Change in inventory | (6) | (66) |
| Change in payables | 6 | 46 |
| Change in accrued expenses | 1 | 2 |
| **Operating cash flow** | 22 | (20) |
| Capital expenditure | (16) | (58) |
| Building sale proceeds | 0 | 30 |
| New borrowing | 0 | 38 |
| Dividends | (4) | (6) |
| **Change in cash** | 2 | (16) |

**Store data and notes (Year 2):**

- The 20 new stores opened in the first week of the year and cost 2.4 each to build.
- Sales at the 40 older stores (same-store sales) fell 6%, from 400 to 376.
- New stores sold 166. Store operating costs were 101 for older stores and 56 for new ones.
- Revenue includes a December bulk sale of 18 to one distributor, payable in 180 days.
- Equipment's assumed useful life rose from 8 to 12 years, which cut depreciation by 5.
- Debt of 30 is due within 12 months. Management plans 25 more stores next year.

#### Step 1: Do the statements tie?

- Year 2 assets of 286 equal liabilities plus equity of 286.
- Retained earnings: $48 + 18 - 6 = 60$.
- Cash: $30 - 16 = 14$.

*Why:* a break here means you are analyzing a transcription error or something worse. Passing shows internal consistency only. It does not show that the judgments inside are sound.

#### Step 2: Does profit become cash?

Net profit was 18, but operating cash flow was (20), a gap of 38. **Free cash flow**, operating cash minus capital expenditure, was $-20 - 58 = -78$.

Convert the balances into days so that growth alone cannot explain them:

| Measure | Calculation (Year 2) | Year 1 | Year 2 |
| --- | --- | --- | --- |
| Days inventory outstanding | 126 / 336 × 365 | 91 | 137 |
| Days sales outstanding | 26 / 560 × 365 | 7 | 17 |
| Days payable outstanding | 86 / 336 × 365 | 61 | 93 |
| Cash conversion cycle | inventory + sales − payable days | 38 | 60 |

*Why:* inventory is absorbing cash, and slower payment to suppliers is hiding part of the damage. At Year 1's payment speed, payables would be about 56, not 86. Operating cash flow would then have been about (50).

#### Step 3: Is the profit repeatable?

Strip out what came from a one-off event or a changed estimate.

| Operating profit bridge | Amount |
| --- | --- |
| Reported | 34 |
| Less building gain (will not recur) | (14) |
| Less benefit of longer useful lives | (5) |
| **Comparable operating profit** | 15 |

After interest of 10 and 25% tax, comparable net profit is $(15 - 10) \times 0.75 = 3.75$. Against 12 last year, that is **down about 69%**, while reported profit is up 50%.

The bulk sale needs its own test. At a 40% gross margin it contributes 7.2. Without it, comparable profit before tax becomes a loss of 2.2.

*Why:* both the gain and the life change can be fully GAAP-compliant. Compliance means the rules were followed, not that this year's profit will happen again.

#### Step 4: Does each store earn its keep?

**Four-wall contribution** is a store's sales minus its goods and operating costs, before head office. The gross margin here is 40%.

| Per store | 40 stores, Year 1 | Same 40, Year 2 | 20 new, Year 2 |
| --- | --- | --- | --- |
| Revenue | 10.0 | 9.4 | 8.3 |
| Gross profit | 4.0 | 3.76 | 3.32 |
| Operating cost | 2.5 | 2.53 | 2.80 |
| Four-wall contribution | 1.5 | 1.24 | 0.52 |

- **Operating leverage:** older-store sales fell 6%, but contribution fell about 18%. Costs that stay put magnify a sales decline roughly threefold here.
- **Margin of safety:** treating store costs as fixed, a new store breaks even at $2.80 / 0.40 = 7.0$ of sales. It sells 8.3, only about 16% above that.
- **Payback:** a new store takes $2.4 / 0.52 \approx 4.6$ years to recover its build cost, before inventory, interest or head office.

*Why:* the revenue change of +160 is made of (24) from older stores, +166 from new stores and +18 from the bulk sale. **A growing store count does not mean a healthy chain.** It can cover up shrinking stores.

#### Step 5: Can it pay what is coming due?

Cash of 14 faces debt of 30 due within a year, plus payables of 86 and accruals of 12. Interest coverage (operating profit ÷ interest) fell from 5.0 to 3.4 reported, or 1.5 comparable.

At Year 2's free cash burn of 6.5 a month, cash of 14 is about **two months of runway** without new money. The 25 planned stores would need another 60 just to build.

*Why:* borrowing magnifies trouble. Interest is owed whether or not stores perform.

#### Testing the rival explanations

| Signal | Benign story | Dangerous story | Discriminating evidence |
| --- | --- | --- | --- |
| Inventory up 66 | Stocking new stores | Goods not selling | 20 stores at the old 1.5 each explain only 30. Check stock age. |
| Payable days 61 → 93 | Better negotiated terms | Late payment | Supplier contracts, overdue balances, halted shipments |
| Bulk sale | A real new channel | Sales pulled forward or returnable | Shipment dates, return rights, cash later received |
| Longer useful lives | Equipment really lasts longer | Profit propped up | Actual replacement history |

#### The diagnostic memo

> **Verdict:** Larkfield is in serious danger of running out of cash. Its reported profit growth hides a weaker business.
>
> 1. **Critical, liquidity:** free cash flow (78), cash 14, debt of 30 due within a year.
> 2. **High, working-capital trap:** inventory days 91 → 137; stretched payables flatter operating cash by about 30.
> 3. **High, store economics:** same-store sales −6%, contribution at those stores −18%, new-store payback about 4.6 years.
> 4. **High, earnings quality:** reported profit +50%, comparable profit −69%, with the bulk sale still to be verified.
>
> **Sound:** gross margin held at 40%, and new stores cover their own operating costs.
>
> **Action:** pause openings, secure funding for the debt, and run the inventory and bulk-sale tests.

### Faded Example

Tidewater Outfitters has also expanded, from 30 to 36 stores. Complete the diagnosis. Amounts are in $ millions.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 300 | 345 |
| Cost of goods sold | (180) | (207) |
| Store operating costs | (74) | (82) |
| Head office | (20) | (21) |
| Depreciation | (8) | (9) |
| **Operating profit** | 18 | 26 |
| Interest | (2) | (2) |
| Tax (25%) | (4) | (6) |
| **Net profit** | 12 | 18 |

| Balance sheet | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 25 | 19.5 |
| Inventory | 45 | 52 |
| Property and equipment, net | 60 | 71 |
| Capitalized store costs | 0 | 10 |
| **Total assets** | 130 | 152.5 |
| Accounts payable | 30 | 34.5 |
| Debt (due in 3 years) | 30 | 30 |
| Share capital + retained earnings | 70 | 88 |
| **Total liabilities + equity** | 130 | 152.5 |

| Cash flow | Year 1 | Year 2 |
| --- | --- | --- |
| Operating cash flow | 20 | 24.5 |
| Capital expenditure | (12) | (30) |

**Notes:** In Year 2, 10 of routine store repair and staff training was recorded as an asset (capitalized). The same kind of spending was expensed in Year 1. None has been amortized (expensed gradually) yet.

**Done for you:** the balance sheet ties. Inventory days hold near 91 and payable days near 61, so working capital is keeping pace with sales.

> [!question] Missing Step 1  
> Restate Year 2 net profit, operating cash flow, capital expenditure and free cash flow as if the 10 had been expensed. Assume cash tax is unchanged.

> [!check]- Answer & Why
>
> - Operating profit is $26 - 10 = 16$. Pretax profit is 14, and at 25% tax, net profit is **10.5**, down 12.5% rather than up 50%.
> - Operating cash flow is $24.5 - 10 = 14.5$.
> - Capital expenditure is $30 - 10 = 20$.
> - Free cash flow is $14.5 - 20 = -5.5$, the same as reported.
>
> Capitalizing moved a cash payment from the operating section to the investing section. It changed where the cash appears, not how much left.

**Store data:** the 30 older stores sold 303. The 6 new stores sold 42 and each cost 2.5 to build. With the 10 put back, operating costs were 77 for older stores and 15 for new ones. An earlier group of stores sold 7 each in year one and 10 by year three.

> [!question] Missing Step 2  
> Compute new-store payback from first-year results, then from mature sales of 10, holding store costs steady. Gross margin is 40%.

> [!check]- Answer & Why
>
> - First year: $7 \times 0.40 - 2.5 = 0.3$ per store, so payback is $2.5 / 0.3 \approx 8.3$ years.
> - Mature: $10 \times 0.40 - 2.5 = 1.5$, so payback is about 1.7 years.
>
> The earlier group's history supports a normal ramp-up rather than weak new stores. It does not guarantee it, so track the second-year sales.

> [!question] Missing Step 3  
> Give the one-line verdict and rank the two most serious findings.

> [!check]- Answer & Why  
> **Verdict:** a basically solvent chain whose reported profit is overstated.
>
> 1. **Earnings quality (high):** capitalizing 10 turns a profit decline into apparent growth. This is large relative to reported pretax profit of 24.
> 2. **Negative free cash flow (moderate):** 5.5 a year against cash of 19.5 is about 3.5 years of runway, and interest coverage is 8 even after restating.
>
> The same expansion headline as Larkfield leads to a much less urgent diagnosis.

### Boundary Conditions & Failure Modes

| Where the procedure can mislead | What to do |
| --- | --- |
| Year-end balances in a seasonal business | Compare the same date each year, or average several balances. |
| New stores still ramping up | Compare them with earlier groups at the same age. |
| Only two periods | A difference is not yet a trend. Get more history and peers. |
| Negative working capital | It can be a normal strength, but it can unwind when sales fall. |
| Store leases | Under current IFRS and US GAAP, most are on the balance sheet. |
| IFRS lease presentation | Lease principal payments appear in financing, so subtract them when judging store cash. |
| Fixed-cost assumption | Store costs can step up or down outside the current volume range. |

A red flag is **not proof of fraud**. It may reflect honest judgment, aggressive earnings management or deliberate deception. The numbers tell you where to investigate.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted case: Copperbell Pharmacy

Amounts are in $ millions. Management's headline reads: "Adjusted EBITDA up 20% and operating cash flow up." EBITDA is profit before interest, tax, depreciation and amortization. "Adjusted" means management also removed items it chose.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 500 | 600 |
| Cost of goods sold | (350) | (420) |
| Store operating costs | (105) | (134) |
| Head office | (20) | (22) |
| Depreciation | (10) | (13) |
| "One-time" charges | (5) | (7) |
| **Operating profit** | 10 | 4 |
| Interest | (4) | (8) |
| Tax (expense) / credit | (1.5) | 1 |
| **Net profit** | 4.5 | (3) |
| Management's adjusted EBITDA | 25 | 30 |

| Balance sheet | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 20 | 16 |
| Receivables | 10 | 12 |
| Inventory | 70 | 105 |
| Property and equipment, net | 80 | 112 |
| **Total assets** | 180 | 245 |
| Accounts payable | 70 | 120 |
| Debt | 60 | 78 |
| Equity | 50 | 47 |
| **Total liabilities + equity** | 180 | 245 |

| Cash flow, Year 2 | Amount |
| --- | --- |
| Net profit | (3) |
| Depreciation | 13 |
| Change in receivables | (2) |
| Change in inventory | (35) |
| Change in payables | 50 |
| **Operating cash flow** (Year 1 was 16) | 23 |
| Capital expenditure | (45) |
| New borrowing | 18 |
| **Change in cash** | (4) |

**Store data and notes:**

- 15 stores opened at the start of Year 2, taking the count from 50 to 65. Each cost 2.5 to build.
- The older 50 sold 480. The new 15 sold 120.
- Store costs were 105 for older stores and 29 for new ones. The 29 includes 6 of launch costs, which management removes from adjusted EBITDA.
- A new supplier finance program has a bank pay suppliers, with Copperbell repaying the bank later. Payables include 30 owed to the bank.
- Debt of 55 is due in nine months.
- "One-time" charges have appeared in each of the last four years.

> [!question] Unassisted Problem  
> Write a diagnostic memo: a verdict and severity-ranked findings, each with computed evidence. For your top two, give a rival explanation and a test.

> [!check]- Answer & Why  
> **Verdict:** Copperbell faces an urgent refinancing and cash problem that its headline measures hide.
>
> 1. **Critical, debt and liquidity:** cash plus receivables of 28 is well short of the 55 debt due, before 30 owed to the bank and 90 to suppliers. Coverage fell from 2.5 to 0.5.
>    - *Rival:* the lender will simply renew.
>    - *Test:* a signed renewal or committed credit line.
> 2. **Critical, cash flow flattered:** treating the 30 as borrowing, operating cash flow is (7), not 23, and free cash flow is (52), not (22). Debt becomes 108.
>    - *Rival:* the program mainly helps suppliers get paid early, on unchanged terms.
>    - *Test:* compare payment terms before and after, and check the program disclosure.
> 3. **High, older stores:** sales are down 4%, while four-wall contribution falls from 45 to 39 (13%), showing operating leverage.
> 4. **High, inventory:** days rose from 73 to 91, and stock per store from 1.4 to about 1.6. Check ageing and write-downs.
> 5. **Medium, presentation:** adjusted EBITDA adds back launch costs and recurring charges. Before charges, but keeping launch costs, EBITDA went from 25 to 24.
>
> **Sound:** gross margin held at 30%. New stores contribute 13 before launch costs, about 0.87 each. Payback is about 2.9 years, or 3.3 including launch costs.

#### Transfer case: the grocer's "permanent" advantage

A grocery chain has cash of 25. Its annual cost of goods sold is 730, inventory lasts 30 days, and it pays suppliers in 60 days. Management says this negative working capital permanently funds its growth.

> [!question] Transfer  
> Sales volume and cost of goods sold fall 10%. What happens to cash from inventory and payables if the days stay unchanged? What if suppliers also cut terms to 45 days?

> [!check]- Answer & Why  
> Daily cost of goods sold starts at 2, so inventory is 60 and payables are 120. After the decline it is 1.8.
>
> - **Same days:** inventory falls to 54, releasing 6. Payables fall to 108, using 12. The net cash **outflow is 6**.
> - **45-day terms:** payables fall to 81, using 39. Against the 6 released by inventory, the outflow is **33**, more than the cash on hand.
>
> Negative working capital is supplier funding that depends on sales volume and supplier terms. These outflows come on top of any lost profit.

### Retention Anchors

**Decision triggers**

- Profit up while operating cash is down: reconcile them line by line.
- Inventory or receivables outgrowing sales: convert to days and test why.
- Payable days jumping: ask who is really financing the company.
- Revenue up with more stores: separate older stores from new ones.
- A gain, changed estimate, capitalized cost or "adjusted" figure: rebuild comparable profit.
- Cash low and debt due soon: move liquidity to the top.

**Invariants**

- Assets = liabilities + equity.
- Profit and cash differ through timing, non-cash items and classification.
- Reclassifying a payment between cash-flow sections does not create cash.

**Error traps**

- "Net profit is cash." Larkfield earned 18 and used 20 in operations.
- "Revenue growth proves the stores work." Its older stores shrank.
- "More stores means health." Each new store had a thin cushion.
- "GAAP compliance rules out manipulation." Permitted judgment can still flatter profit.
- "Every red flag is equally serious." Rank by survival, then lasting earning power, then presentation.
