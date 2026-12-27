## A Diagnostic Order of Questions

### Advance Organizer

**Goal.** You receive a company you have never seen: an income statement, a balance sheet, a cash-flow statement, some unit metrics and a few footnotes. You will judge its economic health without help.

**When this applies.** Use this procedure on a company that sells goods or services, when nobody has told you what is wrong with it.

**What you bring** (one line each):

- **Anomaly drill:** an odd pattern in the statements can point to a specific trap.
- **Liquidity and runway:** compare liquid assets with near-term bills, and see how many months the cash lasts.
- **Cohorts:** new sales can hide decay among older customers.
- **Footnotes:** the notes reveal the judgments behind the numbers.

**The procedure in one line:** ask five questions in a fixed order, and answer each against a comparison.

All companies and peer figures in this unit are invented for teaching.

> [!question] Entry Prediction  
> Alder & Pine, a home-goods retailer, reports these results for Year 2:
>
> - Revenue up 30%
> - Net profit up 60%
> - Current ratio (current assets ÷ current liabilities) of 1.45, against 1.5 for similar retailers
> - Interest coverage (operating profit ÷ interest) of 5 times
>
> Is it healthier than last year? Which single line would you check before answering?

> [!check]- Answer & Why  
> You cannot tell yet, and the company turns out to be much weaker. Check **operating cash flow** and the **cash balance**. Operating cash flow is −$19 million, and cash fell from $30 million to $8 million.
>
> All four figures above are correct. None of them answers whether the company can pay its bills. Profit records value earned minus value used up, while cash records money that actually moved.

---

### Conceptual Why + Worked Example

#### Why a list of ratios is not a diagnosis

You could compute thirty ratios for Alder. Some would look good and some bad, and you would still have no conclusion. A **diagnosis** answers questions about the business, and a ratio is useful only as evidence for one of them.

The **diagnostic question order** is:

```mermaid
flowchart TD
    Q0["Start: do the three statements tie together?"] --> Q1["1. Can it survive?<br/>cash, runway, debt due"]
    Q1 --> Q2["2. Is the cash real?<br/>profit vs operating cash, working capital"]
    Q2 --> Q3["3. What drives profit?<br/>fixed and variable costs, leverage"]
    Q3 --> Q4["4. Does each unit pay?<br/>store, order or customer economics"]
    Q4 --> Q5["5. Can the numbers be trusted?<br/>footnotes, estimates, red flags"]
    Q5 -. "revise earlier answers" .-> Q1
```

| Order | Why it sits here |
| --- | --- |
| 1. Survive | A company that runs out of cash never collects its future profits. |
| 2. Cash real | Profit can rise while cash drains away. |
| 3. Drivers | Once you know what profit is worth in cash, ask what would move it. |
| 4. Unit | Growth helps only if each added store, order or customer pays back. |
| 5. Trust | By now you know which numbers your answers lean on, so you know which to test. |

#### The comparison rule

A ratio has **no universal good or bad value**. Judge it with two comparisons:

- **Own history:** the same company and measure in earlier periods. This shows *change*.
- **Peers:** companies with a similar business model in the same period. This shows whether the *level* is unusual.

|  | Close to peers | Far from peers |
| --- | --- | --- |
| **Stable vs. own history** | Nothing flagged (still not proof of health) | A lasting difference in model or policy to understand |
| **Moved vs. own history** | A change to explain, possibly industry-wide | Start investigating here |

Business-model fingerprints tell you who counts as a peer. A grocer turns inventory fast and often collects from shoppers before paying suppliers. A software firm has little inventory and a high gross margin. An airline carries heavy assets and large fixed costs. Comparing across these types misleads.

#### The case: Alder & Pine

**Income statement** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 200 | 260 |
| Cost of goods sold | 120 | 156 |
| Gross profit | 80 | 104 |
| Cash operating expenses | 60 | 78 |
| Depreciation | 8 | 6 |
| Operating profit | 12 | 20 |
| Interest | 2 | 4 |
| Tax | 2.5 | 4 |
| **Net profit** | **7.5** | **12** |

**Balance sheet at year-end** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 30 | 8 |
| Accounts receivable (customers owe Alder) | 10 | 32 |
| Inventory | 30 | 57 |
| Equipment, net of depreciation | 60 | 84 |
| **Total assets** | **130** | **181** |
| Accounts payable (Alder owes suppliers) | 20 | 32 |
| Debt (portion due within 12 months) | 30 (5) | 57 (35) |
| Equity | 80 | 92 |
| **Liabilities + equity** | **130** | **181** |

**Cash-flow statement** ($ millions)

| Line | Year 1 | Year 2 |
| --- | --- | --- |
| Operating cash flow | 14 | −19 |
| Investing (equipment bought) | −10 | −30 |
| Financing (net borrowing) | 0 | 27 |
| Change in cash | 4 | −22 |

**Unit metrics and footnotes, Year 2**

- Stores went from 20 to 28. Same-store sales (sales at stores already open a year earlier) fell 2%.
- Revenue came from old stores (196), new stores (32) and a new program selling to businesses on credit (32).
- Each new store cost $3 million in equipment plus $1.5 million in opening inventory.
- Four-wall contribution (what a store earns before head-office costs) is $1.8 million a year at older stores and $0.6 million at new ones.
- Variable selling costs are 10% of revenue in both years. Other cash operating costs are fixed.
- Note A: equipment is now assumed to last longer. This cut Year 2 depreciation by $5 million.
- Note B: revenue includes $9 million of **bill-and-hold** sales (billed to the customer, but the goods are still in Alder's warehouse).

#### Step 0: Tie the statements together

*Why:* if the statements do not connect, every later step rests on an error or a missing item.

```mermaid
flowchart LR
    NP["Income statement<br/>net profit 12"] --> EQ["Equity<br/>80 + 12 = 92"]
    NP --> CF["Cash-flow statement<br/>starts from profit 12"]
    CH["Balance-sheet changes<br/>receivables, inventory,<br/>payables, equipment, debt"] --> CF
    CF --> CASH["Cash<br/>30 - 22 = 8"]
    CASH --> BAL["Assets 181 =<br/>liabilities 89 + equity 92"]
    EQ --> BAL
```

No dividends were paid, so equity rose by exactly the net profit. All links hold. This shows the statements are consistent, **not** that they are truthful.

#### Question 1: Can it survive?

*Why first:* this sets how urgent everything else is.

- Liquid assets are cash 8 + receivables 32 = **40**.
- Near-term obligations are payables 32 + debt due 35 = **67**.
- **Free cash flow** (operating cash flow minus equipment purchases) is −19 − 30 = **−49**, about 4.1 a month.
- **Runway** is $8 / 4.1 \approx 2$ months without new funding. Stopping all equipment purchases stretches it to about 5 months.

**Comparison:** the current ratio fell from 2.8 to 1.45. It sits near the peer figure of 1.5, yet Alder depends on new borrowing or refinancing. Interest coverage of 5 times also looks comfortable, but it says nothing about repaying the 35 that falls due.

**Answer:** survival is at risk.

#### Question 2: Is the cash real?

*Why:* walk from profit to cash and find where the money went.

| Profit-to-cash step | $ millions |
| --- | --- |
| Net profit | 12 |
| Add back depreciation (no cash left this year) | +6 |
| Receivables rose by 22 (sales not collected) | −22 |
| Inventory rose by 27 (cash turned into goods) | −27 |
| Payables rose by 12 (suppliers not yet paid) | +12 |
| **Operating cash flow** | **−19** |

Now convert the balances into days: balance ÷ annual revenue (or cost of goods sold) × 365.

| Measure | Year 1 | Year 2 | Peers |
| --- | --- | --- | --- |
| Days sales outstanding (days to collect) | 18 | 45 | 8 |
| Days inventory outstanding (days goods sit) | 91 | 133 | 95 |
| Days payable outstanding (days to pay suppliers) | 61 | 75 | 60 |
| Cash conversion cycle (collect + hold − pay) | 48 | 103 | 43 |

Receivables grew 220% and inventory 90%, while revenue grew 30%. Paying suppliers more slowly also flattered the result. At 61 days, payables would have been about 26, and operating cash flow about −25.

**Answer:** reported profit is not turning into cash.

#### Question 3: What drives profit?

*Why:* sort costs by **behavior**. Variable costs move with sales, and fixed costs do not. **Contribution margin** is revenue minus variable costs.

| Reported figures | Year 1 | Year 2 |
| --- | --- | --- |
| Contribution margin (30% of revenue) | 60 | 78 |
| Fixed costs, including depreciation | 48 | 58 |
| Operating profit | 12 | 20 |
| Degree of operating leverage (contribution ÷ operating profit) | 5.0 | 3.9 |
| Break-even revenue (fixed costs ÷ 30%) | 160 | 193 |
| Margin of safety (how far sales can fall before a loss) | 20% | 26% |

A leverage of 3.9 means a 10% fall in sales would cut operating profit by about 39%, if the cost structure holds. The **incremental margin** (added profit ÷ added revenue) is $8/60 = 13\%$. That is well under 30% because new stores added fixed costs.

**Provisional answer:** the cushion *appears* to have improved. Question 5 will test that.

#### Question 4: Does each unit pay?

*Why:* 30% revenue growth does not show that the growth is worth buying.

- A new store needs 4.5 up front and earns 0.6 a year, so payback is **7.5 years**.
- The same outlay at an older store's 1.8 a year pays back in **2.5 years**.
- Old-store sales are shrinking, down 2% against +1% at peers.
- The business program added 32 of revenue, while total receivables rose by 22. Much of that revenue may still be uncollected.

New stores often earn more as they mature, so track whether these climb. **On current figures, the growth does not pay.**

#### Question 5: Can the numbers be trusted?

*Why last:* you can now measure how much your earlier answers depend on judgment calls.

- **Note A:** equipment rose from 60 to 84, yet depreciation *fell* from 8 to 6.
- **Note B:** bill-and-hold revenue of 9 carries a contribution of $9 \times 30\% = 2.7$.

| Operating profit test | $ millions |
| --- | --- |
| Reported | 20 |
| Remove the benefit of the longer equipment life | −5 |
| Remove the bill-and-hold contribution | −2.7 |
| **Without both** | **12.3** (Year 1: 12) |

Accounting standards (GAAP and IFRS) require estimates and permit bill-and-hold revenue when strict conditions are met. **Following the rules does not rule out flattering choices.** The test proves no wrongdoing. It shows that almost all the profit growth rests on these two items.

Now go back to Question 3. Without both items, break-even is $63/0.3 = 210$ on revenue of 251, so the margin of safety is about **16%**. The apparent improvement from 20% to 26% becomes a decline.

#### The diagnosis

Alder is **weaker than last year**. It has about two months of cash and large debt falling due. Profit is stuck in receivables and inventory, new stores pay back slowly, and reported profit growth leans on two accounting judgments.

---

### Faded Example

**Brightcart** sells kitchenware online. It has no debt, and it paid no tax or interest in these years.

| $ millions | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 80 | 140 |
| Cost of goods sold | 44 | 77 |
| Fulfillment, delivery and payment costs | 12 | 28 |
| Marketing (all paid advertising) | 12 | 28 |
| Other operating costs | 11 | 6 |
| Operating profit = net profit | 1 | 1 |

| Balance sheet, $ millions | Year 1 | Year 2 |
| --- | --- | --- |
| Cash | 25 | 11 |
| Receivables | 2 | 3 |
| Inventory | 8 | 18 |
| Equipment | 4 | 5 |
| Capitalized software (development cost recorded as an asset) | 3 | 12 |
| Accounts payable | 7 | 13 |
| Equity | 35 | 36 |

| Year 2 cash flow | $ millions |
| --- | --- |
| Operating cash flow | −2 |
| Equipment bought | −2 |
| Software development capitalized | −10 |

**Metrics and note:**

- Orders: 1.6 million, then 2.8 million, at $50 each.
- New customers in Year 2: 1.0 million, of whom 0.5 million came from paid ads.
- Older customer groups place 3 orders in total before they stop buying.
- Capitalized development was $1 million in Year 1 and $10 million in Year 2. Year 2 software amortization (the yearly expensing of that asset) was $1 million.

**Questions 1 and 2, done for you**

1. **Survive:** free cash flow is −2 − 12 = −14, so runway is $11 / (14/12) \approx 9$ months. There is no debt.
2. **Cash real:** profit is +1 but operating cash flow is −2, mainly because inventory rose by 10.

> [!question] Your turn: Questions 3, 4 and 5  
> 3. What was contribution per order, before marketing, in each year? Why did profit stay flat while revenue rose 75%?  
> 4. What is the Year 2 customer acquisition cost, blended (all new customers) and paid-only? Does a paid customer pay back?  
> 5. What would Year 2 operating profit be with no development capitalized? Which of your earlier cash figures changes?

> [!check]- Answer & Why  
> **3.** Year 1: 50 − 27.50 − 7.50 = **$15.00**. Year 2: 50 − 27.50 − 10.00 = **$12.50**. Gross margin held at 45%, but fulfillment cost per order rose. Extra contribution was absorbed by more marketing. Profit stayed at 1 only because reported other costs fell from 11 to 6.
>
> **4.** Blended: 28 ÷ 1.0 million = **$28**. Paid: 28 ÷ 0.5 million = **$56**. Lifetime contribution is 3 × 12.50 = $37.50, before any discounting for time. A paid customer therefore **loses $18.50**. The blended figure mixes in customers the ads did not bring, which hides the loss.
>
> **5.** Expense the 10 and remove the 1 of amortization: $1 - 10 + 1 = -8$, a loss of $8 million. Operating cash flow would be −12 instead of −2. **Free cash flow stays −14**, because capitalizing only moves the outflow from operating to investing.
>
> **Diagnosis:** growth is losing money on paid customers, the reported profit depends on capitalization, and about 9 months of cash remain.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Young company | Little or no history | Lean on peers, unit economics and runway |
| No close peer | Level comparisons mislead | Lean on own history |
| Whole industry under strain | "Same as peers" sounds safe | Still test survival in cash terms |
| Business model changed (Alder's credit sales) | Old history is not like-for-like | Separate the new activity |
| Seasonal business | Year-end balances may be unusual | Compare the same date each year |
| Banks and insurers | Working capital and cash flow mean something different | Do not use this evidence list |

**Procedure traps**

- **Stopping early.** A failed survival question does not end the work. The other four show whether new money would fix anything.
- **Skipping the loop back.** Question 5 can reverse an earlier answer, as it did for Alder.
- **Calling every flag fraud.** Earnings management can stay within the rules. Fraud involves intentional deception that breaks them. A red flag alone establishes neither.

**Three beliefs the cases disprove**

| Belief | Counterexample |
| --- | --- |
| Net profit equals cash generated | Alder: profit 12, operating cash flow −19 |
| Fast growth shows the unit economics work | Brightcart: revenue +75%, loss on each paid customer |
| Following accounting standards rules out manipulation | Permitted judgments can still carry most of the profit growth |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Recall first  
> Without scrolling up, write the five questions in order and one piece of evidence for each.

> [!check]- Answer & Why
>
> 1. **Can it survive?** Cash, runway, debt due soon.
> 2. **Is the cash real?** Profit-to-cash walk, working-capital days.
> 3. **What drives profit?** Fixed and variable costs, operating leverage, margin of safety.
> 4. **Does each unit pay?** Store, order or customer contribution against what it costs to get.
> 5. **Can the numbers be trusted?** Footnotes, changed estimates, unusual sales or cash moves.
>
> Compare against own history and peers at every step.

> [!question] Unassisted problem: Summit Tools  
> Diagnose Summit using all five questions.
>
| $ millions | Year 1 | Year 2 | Peers, Year 2 |
| --- | --- | --- | --- |
| Revenue | 120 | 132 |  |
| Cost of goods sold (all variable) | 72 | 79.2 |  |
| Operating expenses (fixed, including depreciation of 4) | 36 | 40 |  |
| "One-time" restructuring charge (treat as fixed) | 3 | 4 |  |
| Operating profit | 9 | 8.8 |  |
| Interest | 1 | 0.8 |  |
| Tax | 2 | 2 |  |
| Net profit | 6 | 6 |  |
| Cash | 10 | 14 |  |
| Receivables | 24 | 18 |  |
| Inventory | 20 | 28 |  |
| Equipment, net | 40 | 40 |  |
| Accounts payable | 12 | 12 |  |
| Debt (2 due within a year) | 22 | 22 |  |
| Equity | 60 | 66 |  |
| Operating cash flow | 9 | 8 |  |
| Equipment bought | −4 | −4 |  |
| Days sales outstanding | 73 | ? | 70 |
| Days inventory outstanding | 101 | ? | 100 |
>
> Units sold were 1.2 million in both years. Price rose from $100 to $110, and variable cost per unit from $60 to $66.
>
> Footnote: in December of Year 2, Summit sold $14 million of receivables to a finance company for cash.

> [!check]- Answer & Why  
> **1. Survive:** yes for the near term. Cash of 14 covers payables of 12 plus debt due of 2. Interest coverage is 11 times.
>
> **2. Cash real:** no, not as reported. Days sales outstanding shows $18 \times 365/132 \approx 50$, an apparent big improvement. Add back the sold receivables and it is $32 \times 365/132 \approx 88$, *worse* than Year 1 and peers. Operating cash flow without the sale is 8 − 14 = **−6**. Selling receivables brings cash forward, and it does not show that customers paid faster.
>
> **3. Drivers:** all revenue growth came from price. Contribution per unit rose from $40 to $44, but higher fixed costs left operating profit slightly down. Break-even is $44/0.40 = 110$, giving a margin of safety of about 17%, down from about 19%.
>
> **4. Unit:** each unit still contributes before fixed costs, but volume is not growing. There is no customer data, so you cannot say whether the same buyers are staying.
>
> **5. Trust:** the receivable sale flatters cash. A restructuring charge in both years looks recurring, so do not add it back as unusual. Inventory is up 40% on flat volume (days: 129), so check for stale goods needing a write-down.
>
> **Diagnosis:** not in immediate danger, but weaker than the reported cash flow and collection days suggest.

> [!question] Transfer: a different fingerprint  
> FreshLane is a grocer. One classmate says, "Its current ratio is below 1, so it is failing." Another says, "Grocers always run below 1, so it is fine." Who is right?
>
| Measure | Year 1 | Year 2 | Grocer peers |
| --- | --- | --- | --- |
| Current ratio | 0.7 | 0.6 | 0.7 |
| Cash conversion cycle (days) | −18 | −4 | −20 |
| Days payable outstanding | 45 | 33 | 46 |
| Same-store sales change | +1% | −3% | +2% |
| Cash ($ millions) | 30 | 14 |  |
| Operating cash flow ($ millions) | 20 | 7 |  |
>
> Year 2 cost of goods sold was $372 million, equipment purchases $12 million and debt repayment $11 million.

> [!check]- Answer & Why  
> **Neither.** Both judge one ratio against a fixed rule.
>
> A current ratio below 1 and a negative cash conversion cycle can be normal for a grocer, because shoppers pay before suppliers are due. The warning is the **movement** away from FreshLane's own history and from peers. Paying 12 days sooner used about $372 \times 12/365 \approx 12$ million of cash. That is close to the 13 million fall in operating cash flow.
>
> Survival now needs a runway and debt-due check. Free cash flow was 7 − 12 = −5, and cash also went to repaying debt. Then find out why payment terms changed (supplier notes), test how falling same-store sales interact with fixed costs, and check what each store earns. The data given cannot complete Questions 3 to 5.

---

### Retention Anchors

**The sequence:** Survive → Cash → Drivers → Unit → Trust, then loop back.

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Profit up, operating cash down | Walk from profit to cash, line by line |
| Receivables or inventory growing faster than sales | Convert to days and compare |
| Depreciation falling while equipment grows | Read the estimate footnote |
| Fast growth | Test the payback on the newest units |
| Sudden improvement in collections | Look for receivable sales |

**Invariants**

- A ratio is evidence for a question, never the answer by itself.
- Every level and change needs a comparison: own history, peers or both.
- Tied statements can still rest on flattering judgments.

**Error traps**

- "Profitable, so solvent."
- "Growing, so the model works."
- "Within the rules, so nothing to check."
- "Below 1 is always bad."
