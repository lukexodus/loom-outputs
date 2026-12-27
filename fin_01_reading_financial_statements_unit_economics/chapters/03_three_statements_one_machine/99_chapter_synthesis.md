## Chapter 3 Synthesis: Three Statements, One Machine

**[Unverified] This label covers the whole sheet.** I built it from your retention anchors and introductory accounting principles, without checking an outside source. All companies and figures in the problems are invented for practice.

### Cross-Unit Mental Model Map

Each layer needs the one before it:

1. **Record events**, because every statement is built from them.
2. **Link balance sheets** through retained earnings (accumulated profit kept in the business) and cash.
3. **Explain why profit differs from cash**, using non-cash items and then timing gaps.
4. **Judge funding**, using free cash flow (FCF): operating cash flow minus capital spending.

"Working capital" below means day-to-day balances such as receivables (owed by customers), inventory and payables (owed to suppliers).

```mermaid
flowchart TD
    E["Business event"] --> BS["Balance sheet<br/>Assets = Liabilities + Equity"]
    E --> Q1{"Value earned or used up now?"}
    E --> Q2{"Cash moved?"}
    U["Revenue and cost per unit"] --> NP
    Q1 -->|Yes| NP["Net profit or loss"]
    NP -->|Profit raises, loss lowers| RE["Retained earnings"]
    DIV["Dividend declared"] -->|Lowers| RE
    DIV -->|Creates| PAY["Dividend payable"]
    RE --> BS
    PAY --> BS
    NP -->|Starting point| ADJ["Remove non-cash items<br/>and sale gains or losses"]
    ADJ --> WC["Adjust for working-capital changes"]
    WC --> OCF["Operating cash flow"]
    Q2 -->|Investing| ICF["Investing cash flow"]
    Q2 -->|Financing| FIN["Financing cash flow"]
    Q2 -->|Operating| OCF
    PAY -->|When paid| FIN
    OCF --> CASH["Opening cash + three flows<br/>= closing cash"]
    ICF --> CASH
    FIN --> CASH
    CASH --> BS
    OCF --> FCF["Free cash flow"]
    ICF -->|Subtract capital spending only| FCF
    FCF --> TEST{"Covers repayments,<br/>dividends and buybacks?"}
```

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when asking | Use B when asking | Failure mode |
| --- | --- | --- | --- |
| Net profit / Operating cash flow | What was earned after expenses? | What cash did operations produce or use? | Treating profit as money in the bank |
| Revenue / Borrowing | Was value earned from a customer? | Was money received that must be repaid? | Counting a loan as income |
| Expense / Dividend | What was used up to run the business? | What was distributed to owners? | Subtracting dividends to get profit |
| Dividend declared / Dividend paid | Has the company created the obligation? | Has the cash left? | Reducing retained earnings twice |
| Non-cash add-back / Working-capital change | Did an item affect profit without using cash? | Did an operating asset or liability change? | Thinking depreciation brings in cash |
| Gain on sale / Sale proceeds | How much above book value (the recorded amount) was the price? | How much cash arrived? | Counting the gain twice |
| Operating expense / Capital purchase | Is the benefit used up now? | Will the benefit last into later periods? | Flattering profit by recording an expense as an asset |
| Operating cash flow / FCF | What did operations generate? | What remains after capital spending? | Ignoring the cost of equipment |
| Retained earnings / Cash | How much accumulated profit was kept? | How much money is held? | Trying to "spend" retained earnings |
| Balanced / Correct | Do the totals tie? | Are the amounts, categories and periods right? | Treating a tie as proof |
| Growth / Unit economics | Is total activity rising? | Does each sale earn more than it costs? | Scaling a loss |

### Interleaved Practice Set

Try each one before opening the answer. Assume no taxes or interest.

> [!question] 1. Four events, three statements  
> Kestrel Bikes has these events during a year:
>
> - Borrows 500
> - Buys equipment for 300 cash
> - Sells goods for 200 on credit (customers have not paid). The goods came from existing inventory and cost 120
> - Records 30 of depreciation
>
> Find net profit, the three cash flows and FCF. Then show that the balance-sheet changes balance.

> [!check]- Answer & Why  
> **Net profit:** 200 − 120 − 30 = **50**
>
> **Operating cash flow:** 50 + 30 (depreciation) − 200 (receivables rose) + 120 (inventory fell) = **0**
>
> **Investing:** **−300**. **Financing:** **+500**. **Cash change:** **+200**.
>
> **FCF:** 0 − 300 = **−300**
>
> **Balance check:**
>
> - Assets: cash +200, receivables +200, inventory −120, equipment +270, for a total of **+550**
> - Claims: debt +500 and retained earnings +50, for a total of **+550**
>
> **Why:** There was profit of 50, but no cash came from customers. The higher cash balance came from borrowing.
>
> **If you missed it:** Take one event at a time and ask the four questions from "One Event, Every Footprint."

> [!question] 2. A loss with more cash  
> A snack-box company starts with zero cash. Customers prepay 40,000 for 2,000 boxes at 20 each. By year-end it has delivered 1,200 boxes. Each box costs 23 in cash to supply, paid at delivery. There are no other costs.
>
> Find profit and operating cash flow. Can the remaining cash cover the boxes still owed?

> [!check]- Answer & Why  
> Money received before delivery is a liability called **unearned revenue**: the company still owes the goods.
>
> - **Revenue:** 1,200 × 20 = 24,000
> - **Costs:** 1,200 × 23 = 27,600
> - **Net loss:** **−3,600**
> - **Unearned revenue:** 800 × 20 = 16,000
> - **Operating cash flow:** −3,600 + 16,000 = **+12,400**
>
> The remaining 800 boxes will cost 800 × 23 = **18,400**. With only 12,400 on hand, the company is **6,000 short**, assuming costs stay the same and no other money comes in.
>
> **Why:** Advance payments lifted cash, but each box loses 3. More orders on the same terms would add cash at first and a larger loss later.

> [!question] 3. Same spending, different picture  
> Two companies each collect 500 in cash revenue, pay 200 of ordinary costs, and pay another 200 to build software. Suppose they judge the software spending differently:
>
> - **A** records all 200 as an expense.
> - **B** records it as a long-term asset and writes off 40 this year (amortization).
>
> Compare profit, operating cash flow, investing cash flow and FCF. Which company generated more total cash?

> [!check]- Answer & Why
>
| Measure | A | B |
| --- | --- | --- |
| Net profit | 100 | 260 |
| Operating cash flow | 100 | 300 |
| Investing cash flow | 0 | −200 |
| FCF | 100 | 100 |
| Total cash change | +100 | +100 |
>
> **Neither generated more cash.** B looks stronger on profit and operating cash flow because of how the spending was classified.
>
> FCF matches **only if** its definition counts the software spending as capital spending. If a company's definition leaves it out, B would report FCF of 300.
>
> **Why it matters:** The treatment must be supported by the facts and the accounting rules. It is not a free choice.

> [!question] 4. Steady cash, but how?  
> Marlow Print reports:
>
> - Net profit 150, including a gain from selling equipment with a book value of 50 for 90
> - Depreciation 60
> - Receivables up 45, inventory down 10, payables down 15
> - Equipment purchases of 100
> - Loan repayment of 30, with no new loans or share sales
> - Retained earnings of 400 at the start and 470 at the end
>
> Dividends were paid in full this year and nothing else moved retained earnings. Find the dividend, the three cash flows and FCF. Did Marlow fund itself from FCF?

> [!check]- Answer & Why  
> **Dividend:** 400 + 150 − 470 = **80**
>
> **Operating cash flow:** 150 + 60 − 40 (gain) − 45 + 10 − 15 = **120**
>
> **Investing:** −100 + 90 = **−10**
>
> **Financing:** −30 − 80 = **−110**
>
> **Cash change:** 120 − 10 − 110 = **0**
>
> **FCF:** 120 − 100 = **20**
>
> **No.** Repayment and dividends needed 110, but FCF supplied 20. The **90** shortfall was covered by the equipment sale.
>
> **Why:** An unchanged cash balance can hide a funding gap. Ask whether the company can keep selling assets without hurting its operations.

### Novel Transfer Challenge

> [!question] The battery-swap turnaround  
> Tidewater rents charged batteries to delivery riders. Its founder says: "We are profitable, operations generate cash and our cash went up. We have turned the corner."
>
> **Opening balance sheet**
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 100 | Payables | 60 |
| Receivables | 40 | Loan | 300 |
| Batteries | 500 | Share capital | 200 |
|  |  | Retained earnings | 80 |
| **Total** | **640** | **Total** | **640** |
>
> **This year**
>
> - Revenue 600; ending receivables 80
> - Operating costs 520, excluding the items below; ending payables 150
> - Staff paid with shares: 50
> - Depreciation 40. It was 100 last year, and management now assumes batteries last longer
> - Batteries with a book value of 30 sold for 90
> - New batteries bought for 150 cash
> - Loan repayment of 20; no dividends
>
> **Tasks**
>
> 1. Build profit, the three cash flows and the closing balance sheet.
> 2. Test the founder's claim.
> 3. Name the information you would ask for next.

> [!check]- Answer & Why  
> **1. Build the statements**
>
> **Net profit:** 600 − 520 − 50 − 40 + 60 (gain) = **50**
>
> **Operating cash flow:** 50 + 50 (share pay) + 40 (depreciation) − 60 (gain) − 40 (receivables) + 90 (payables) = **130**
>
> **Investing:** 90 − 150 = **−60**. **Financing:** **−20**.
>
> **Cash:** 100 + 130 − 60 − 20 = **150**
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 150 | Payables | 150 |
| Receivables | 80 | Loan | 280 |
| Batteries | 580 | Share capital | 250 |
|  |  | Retained earnings | 130 |
| **Total** | **810** | **Total** | **810** |
>
> **2. Test the claim**
>
> The three statements tie, but the evidence does not yet show a turnaround.
>
> - **Sale gain:** 60 of the profit came from selling batteries.
> - **Estimate change:** Had depreciation stayed at 100, profit would be 60 lower. Without both this effect and the gain, the result is a **loss of 70**. This is a what-if comparison, not proof that the new estimate is wrong.
> - **Slower payments to suppliers:** Payables rose by 90. Had they stayed flat, operating cash flow would be **40** instead of 130.
> - **FCF:** 130 − 150 = **−20**.
> - **Share pay:** It used no cash, but it can dilute existing owners (shrink their share of the company).
>
> **3. Ask for**
>
> - Evidence on actual battery life
> - Revenue and full cost per battery swap, including battery wear
> - The age of unpaid supplier bills and customer balances
> - How much of the 150 purchase replaced old batteries and how much added capacity
> - Several years of results
>
> **Ready to move on?** Explain, without looking, why profit, operating cash flow and the cash balance can each rise while the business model remains unproven. If one of the three is hard to explain, revisit its bridge in the map first.
