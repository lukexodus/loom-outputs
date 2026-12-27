## Blind Case: The Hypergrowth Subscription Company

[Inference] **This label covers the whole unit.** All companies and figures are invented for practice. Calculations can be checked from the tables, but explanations of *why* numbers moved, and all verdicts, are judgments that go beyond the data.

### Advance Organizer

**Goal.** Given a software company you have never seen, decide whether it is **compounding** (each round of customers pays back its cost and leaves more to reinvest) or **burning** (using up cash without a proven way to earn it back).

**When this applies.** Use it when customers pay repeatedly for continuing access, which is called a *subscription*.

**Where you are.** In *Blind Case: The Expanding Retailer* you practiced unaided diagnosis on a retailer. This case is a software seller, so look closely at advance payments, customer retention, and software costs.

**Prerequisite check.** Make sure each line below makes sense before going on.

| Term | Plain meaning |
| --- | --- |
| Deferred revenue | Money received or invoiced for service not yet delivered. It is a liability. |
| Free cash flow | Operating cash flow minus spending on long-term assets |
| Runway | Cash divided by the rate at which it is being used up |
| ARR (annual recurring revenue) | One year's worth of subscription revenue at today's rate |
| NRR (net revenue retention) | What last year's customers pay now, divided by what they paid then |
| Cohort | Customers who joined in the same period |
| CAC (customer acquisition cost) | Sales and marketing spent to win customers |
| Payback period | Time for gross profit from new customers to repay CAC |
| Lifetime value | Total gross profit expected from a customer before leaving |
| Capitalize | Record a payment as an asset and expense it gradually |
| Stock-based pay | Paying staff in ownership shares, a real expense with no cash paid out |
| Adjusted EBITDA | Profit before interest, tax, depreciation and amortization, with further items the company chooses to remove |

> [!question] Entry Prediction  
> A company's slide says: "Revenue up 80%. Operating cash flow positive. Adjusted EBITDA positive. Lifetime value is 8 times CAC." Its income statement shows a net loss of 30 million.
>
> Is it compounding or burning? Which single fact settles it?

> [!check]- Answer & Why  
> No single fact settles it.
>
> - The net loss does not prove bad unit economics. Acquisition cost is expensed now, while the customer may pay for years.
> - Revenue growth does not prove good economics. New sales can hide customers leaving.
> - Positive operating cash flow can come from customers paying early.
> - Adjusted figures and lifetime value depend on choices the company makes.

---

### Conceptual Why + Worked Example

#### Start concrete: one subscription

A customer pays $120 on 1 January for twelve months of software.

| Date | Cash received so far | Revenue earned so far | Deferred revenue left |
| --- | --- | --- | --- |
| 1 January | 120 | 0 | 120 |
| 31 January | 120 | 10 | 110 |
| 31 December | 120 | 120 | 0 |

Cash arrives first and revenue follows. The company looks cash-rich before it has done the work.

> [!question] Checkpoint 1  
> A customer pays $1,200 on 1 January for one year. What are cash received, revenue, and deferred revenue on 31 March?

> [!check]- Answer & Why  
> Cash is 1,200, revenue is 300, and deferred revenue is 900. Three of twelve months have been delivered, so three twelfths is earned. The rest is still owed as service.

#### The principle: the subscription engine

```mermaid
flowchart LR
    S[Acquisition spending: cash out first] --> C[Customer pays in advance]
    C --> K[Cash rises]
    C --> D[Deferred revenue rises]
    D -->|service delivered| R[Revenue recorded]
    R --> Q{Customer renews?}
    Q -->|Yes| C
    Q -->|No| L[Replacement customer needed]
    L --> S
```

**Subscription-model diagnosis** tests each link in that loop, in this order:

| Step | Question | Why it comes here |
| --- | --- | --- |
| 1. Tie | Do the three statements connect? | Later work relies on them |
| 2. Cash | How much of the cash is early payment? | Profit and cash can diverge |
| 3. Survival | How long can it last? | A good model can still run out of money |
| 4. Retention | Do customers stay? | This decides what acquisition is worth |
| 5. Payback | Does acquisition spending return? | This tests the unit, one group of new customers |
| 6. Presentation | What do choices and adjustments flatter? | Allowed choices can change the picture |
| 7. Verdict | What do you conclude, and how surely? | Judgment comes after evidence |

#### Stated confidence and missing evidence

Suppose receivables double. You can be sure they doubled. You cannot be sure why.

So each finding gets a confidence level and the **missing evidence** that could change your mind.

| Confidence | Meaning | Tag |
| --- | --- | --- |
| High | Follows by arithmetic from the given figures | None needed |
| Medium | Best explanation, but a rival remains possible | [Inference] |
| Low | Possible story with little to separate it from rivals | [Speculation] |

A company claim you have not checked is tagged [Unverified].

---

#### Worked case: Tallyloop (all amounts in millions of dollars)

**Income statement**

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 50 | 90 |
| Cost of revenue | (15) | (27) |
| **Gross profit** | 35 | 63 |
| Sales and marketing | (30) | (60) |
| Research and development | (12) | (16) |
| General and administrative | (10) | (13) |
| "One-time" restructuring (reorganizing costs) | (2) | (3) |
| **Operating loss** | (19) | (29) |
| Interest | (1) | (1) |
| **Net loss** (no tax) | (20) | (30) |

**Balance sheet**

|  | End Year 1 | End Year 2 |
| --- | --- | --- |
| Cash | 36 | 27 |
| Accounts receivable | 8 | 21 |
| Equipment, net | 5 | 6 |
| Capitalized software, net | 6 | 14 |
| **Total assets** | 55 | 68 |
| Payables and accrued expenses | 7 | 11 |
| Deferred revenue, within 12 months | 20 | 28 |
| Deferred revenue, beyond 12 months | 0 | 10 |
| Debt | 10 | 10 |
| Paid-in capital (owners' contributions, including share pay) | 70 | 91 |
| Accumulated deficit (all losses to date) | (52) | (82) |
| **Total liabilities and equity** | 55 | 68 |

**Cash-flow statement, Year 2**

| Line | Amount |
| --- | --- |
| Net loss | (30) |
| Depreciation and amortization | 6 |
| Stock-based pay | 21 |
| Increase in receivables | (13) |
| Increase in payables and accrued | 4 |
| Increase in deferred revenue | 18 |
| **Operating cash flow** | **6** |
| Equipment purchases | (3) |
| Capitalized software development | (12) |
| **Investing cash flow** | **(15)** |
| Financing cash flow | 0 |
| **Change in cash** | **(9)** |

**Notes to the accounts**

- This year the company began offering a 20% discount for paying two years ahead.
- Capitalized development was 4 in Year 1 and 12 in Year 2. Its amortization sits in cost of revenue.
- The debt is due 14 months after the end of Year 2.
- The auditor gave a clean opinion, meaning the statements were judged fairly presented under the accounting rules.

**Subscription data**

| ARR movement | Year 1 | Year 2 |
| --- | --- | --- |
| Opening ARR | 32 | 70 |
| New customers | 40 | 56 |
| Added by existing customers | 2 | 4 |
| Lost or reduced | (4) | (18) |
| **Closing ARR** | 70 | 112 |

| Cohort: share of starting ARR kept | Start | After 12 months | After 24 months |
| --- | --- | --- | --- |
| Joined Year 0 | 100% | 92% | 86% |
| Joined Year 1 | 100% | 70% | not yet known |

#### Step 1: Tie the statements

- Cash: $36 + 6 - 15 + 0 = 27$, matching the balance sheet.
- Deficit: $-52 - 30 = -82$.
- Paid-in capital: $70 + 21 = 91$, because share pay adds to owners' capital.
- Software: $6 + 12 - 4 = 14$. Equipment: $5 + 3 - 2 = 6$.

*Why:* matching totals show the statements are consistent with one another. They do not show that the estimates inside them are sound.

#### Step 2: Separate profit from cash

Net loss is 30, yet operating cash flow is +6. The bridge is mostly share pay (21) and advance payments (18).

$$
\text{Free cash flow} = 6 - 15 = -9
$$

> [!question] Checkpoint 2  
> How much cash did customers actually pay in Year 2? Use revenue, receivables, and deferred revenue.

> [!check]- Answer & Why  
> $90 - 13 + 18 = 95$. Rising receivables mean some amounts were not collected. Rising deferred revenue means some amounts arrived or were invoiced before being earned.

Of the 18 increase in deferred revenue, 10 covers service more than a year away. Without that 10, free cash flow would be about $-19$. With no growth in deferred revenue at all, it would be $-27$. These scenarios hold everything else equal.

#### Step 3: Test survival (revisiting runway)

| Scenario | Yearly burn | Runway on 27 of cash |
| --- | --- | --- |
| As reported | 9 | 3.0 years |
| Without two-year prepayments | 19 | about 1.4 years |
| Deferred revenue stays flat | 27 | 1.0 year |

The debt matters too. Setting aside 10 to repay it leaves 17, which is under one year at a burn of 19.

Operating profit is negative, so it does not cover the interest at all.

#### Step 4: Test retention (revisiting cohorts)

$$
\text{NRR} = \frac{70 + 4 - 18}{70} = 80\%
$$

In Year 1 it was $(32+2-4)/32 \approx 94\%$. The newer cohort kept 70% after a year, against 92% for the older one.

Without new customers, ARR would have fallen from 70 to 56. Instead it rose 60% to 112. This is **new sales masking decay**, and it refutes the idea that strong growth outweighs weak retention.

#### Step 5: Test payback

Gross margin is $63/90 = 70\%$. Treat all sales and marketing as acquisition cost, a simplification.

$$
\text{Payback} = \frac{60}{56 \times 0.70} \times 12 \approx 18 \text{ months}
$$

In Year 1 it was $30 / (40 \times 0.70) \times 12 \approx 13$ months.

The simple formula assumes nobody leaves. If 30% leave at the first renewal, year one returns 39.2 and leaves 20.8 to recover. Year two then returns about 27.4 per year, so payback is about **21 months**.

Now test the "8 times" claim. A shortcut for undiscounted lifetime value is yearly gross profit divided by the yearly loss rate.

| Loss rate used | Lifetime value | Ratio to CAC of 60 |
| --- | --- | --- |
| 8% (older cohort, first year) | 490 | 8.2 |
| 26% (whole base, Year 2) | about 153 | 2.5 |
| 30% (newest cohort) | about 131 | 2.2 |

[Inference] The company's figure rests on an old cohort that does not resemble the newest one.

#### Step 6: Test cost structure and presentation

| Share of revenue | Year 1 | Year 2 |
| --- | --- | --- |
| Sales and marketing | 60.0% | 66.7% |
| Research and development | 24.0% | 17.8% |
| General and administrative | 20.0% | 14.4% |

Revenue rose 40 while the operating loss grew 10, so the **incremental operating margin** is $-25\%$.

For a rough break-even, assume cost of revenue varies with sales and other operating costs are fixed for the year:

$$
\text{Break-even revenue} \approx \frac{60+16+13+3}{0.70} \approx 131
$$

[Inference] This is only a guide, because sales spending is a management choice and cost of revenue includes some fixed amortization.

**The research line.** Total development spending was $16 + 12 = 28$ in Year 2. The capitalized share rose from $4/16 = 25\%$ to $12/28 \approx 43\%$.

At last year's 25%, expense would be 5 higher:

| Measure | Reported | At 25% capitalized |
| --- | --- | --- |
| Research expense as share of revenue | 17.8% | 23.3% |
| Operating cash flow | 6 | 1 |
| Free cash flow | (9) | (9) |

Most of the apparent research efficiency comes from the change in capitalized share. Free cash flow is unaffected because the same cash was paid either way.

**Adjusted EBITDA** (revisiting adjusted profits):

$$
-29 + 6 + 21 + 3 = +1
$$

It removes 21 of share pay and a "one-time" charge that appeared in both years. At the 25% capitalized share, it would be about $-4$.

**GAAP** and **IFRS** are the two main sets of accounting rules. Following them does not rule out earnings management, because they leave room for judgment. Adjusted EBITDA and lifetime value are also outside the standard statements.

**Receivable days** rose from $8/50 \times 365 \approx 58$ to $21/90 \times 365 \approx 85$.

#### Step 7: State the verdict

[Inference] **Tallyloop is burning and has not shown that its newest customers compound.** The reason is weakening retention combined with dependence on advance payments, not the net loss by itself.

| Finding, most severe first | Confidence | Missing evidence that could change it |
| --- | --- | --- |
| Newer customers are retained far worse | High for the gap; [Speculation] that product fit is the cause | Losses by customer type and reason; later cohort results |
| Cash depends on prepayments | High for the arithmetic; [Inference] that runway is shorter than reported burn suggests | Renewal dates, prepayment demand, cash forecast |
| Headline metrics flatter | High for the effect of the adjustments | Company's full metric definitions |
| Capitalized share jumped | High for the jump; [Speculation] that it is unjustified | Project records; which costs met the capitalizing conditions |
| Receivable days rose | High for the rise; [Speculation] about the cause | Invoice dates, unpaid amounts by age, later collections |

A rival explanation for receivables is that large advance invoices were sent near year-end. That raises receivables and deferred revenue together, without any customer paying late.

> [!question] Checkpoint 3  
> A classmate says, "Tallyloop's management is manipulating earnings." Rate this claim.

> [!check]- Answer & Why  
> Low confidence: [Speculation]. The capitalization jump and flattering adjustments are red flags, but a new product could legitimately raise capitalized costs. A red flag tells you where to look. It does not establish intent or fraud.

---

### Faded Example

Harborline also reports a loss. Complete the blanks. Amounts are in millions.

**Income statement, this year:** revenue 40 (last year 30), cost of revenue 8, sales and marketing 18, research 14, administration 8. Operating loss and net loss are both 8. Last year's operating loss was 9.

| Balance sheet | Opening | Closing |
| --- | --- | --- |
| Cash | 50 | 48 |
| Receivables | 4 | 5 |
| Equipment, net | 3 | 3 |
| Payables and accrued | 3 | 4 |
| Deferred revenue | 10 | 13 |
| Paid-in capital | 80 | 83 |
| Accumulated deficit | (36) | (44) |

**Other data:** depreciation 1, share pay 3, equipment purchases 1, no debt. ARR opened at 30, gained 17 from new customers and 5 from existing ones, and lost 2.

> [!question] Fill in the steps
>
> 1. **Tie (done):** assets are 56, liabilities 17, equity 39.
> 2. **Operating cash flow:** $-8 + 1 + 3 - \_\_ + \_\_ + \_\_ = \_\_$
> 3. **Free cash flow and runway:** __
> 4. **NRR:** __
> 5. **Payback in months:** __
> 6. **Incremental operating margin (done):** $(-8 - (-9))/10 = +10\%$
> 7. **Verdict, confidence, and one missing piece of evidence:** __

> [!check]- Answer & Why  
> 2. $-8+1+3-1+1+3 = -1$. The receivables increase holds back cash; the other two increases add it.  
> 3. Free cash flow is $-1 - 1 = -2$. Reported runway is $48/2 = 24$ years. With flat deferred revenue, burn is 5 and runway about 10 years.  
> 4. $(30+5-2)/30 = 110\%$. Last year's customers now pay more in total, even after losses.  
> 5. Gross margin is $32/40 = 80\%$. Payback is $18/(17 \times 0.8) \times 12 \approx 16$ months.  
> 6. Each extra revenue dollar improved operating results by 10 cents.  
> 7. [Inference] Compounding, with medium confidence, despite the net loss. Missing: cohort results over several years, to check that 110% is not a temporary price increase or a few large customers.
>
> Even counting just five flat years of gross profit, value is $13.6 \times 5 = 68$, or about 3.8 times CAC. This rough test avoids assuming a very long customer life.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Operating loss | Interest coverage and degree of operating leverage are hard to interpret | Use cash, runway, and incremental margin |
| Very low loss rate | Lifetime value becomes enormous | Cap the years and show several assumptions |
| Young cohorts | Long-term retention is unknown | State that it is missing |
| Multi-year contracts | Customers cannot yet leave, so retention can look stable | Check what is up for renewal |
| Billing terms change | Deferred revenue and cash swing | Separate timing from customer behavior |
| Sales take months to close | This year's spending may win next year's customers | Compare several periods |
| Clean audit opinion | It does not show each judgment was cautious | Still read policies and estimate changes |

---

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. For each finding, give a confidence level and missing evidence.

> [!question] Problem A: Pinegate  
> Pinegate says: "We are profitable, growing 50%, and our audit opinion is clean." Diagnose it. Amounts are in millions.
>
> **Income statement:** revenue 60 (last year 40), cost of revenue 18, sales and marketing 27, research 5 (last year 8), administration 6, net profit 4. No interest or tax.
>
| Balance sheet | Opening | Closing |
| --- | --- | --- |
| Cash | 30 | 15 |
| Billed receivables | 6 | 9 |
| Unbilled revenue (earned by estimate, not yet invoiced) | 1 | 9 |
| Equipment, net | 2 | 2 |
| Capitalized software, net | 3 | 12 |
| Payables and accrued | 5 | 6 |
| Deferred revenue | 16 | 14 |
| Paid-in capital | 50 | 52 |
| Accumulated deficit | (29) | (25) |
>
> **Cash flow:** net profit 4, depreciation and amortization 3, share pay 2, billed receivables (3), unbilled revenue (8), payables 1, deferred revenue (2). Equipment purchases (1), capitalized development (11) (last year 2). No financing.
>
> **ARR:** opening 48, new 36, added by existing 1, lost 13, closing 72.

> [!check]- Answer & Why  
> **Cash:** operating cash flow is $-3$ and free cash flow is $-15$. Cash collected is $60-3-8-2=47$. Runway is $15/15 = 1$ year. A net profit is not cash generation.
>
> **Retention:** NRR is $(48+1-13)/48 = 75\%$. Growth depends on replacing heavy losses.
>
> **Payback:** $27/(36 \times 0.7) \times 12 \approx 13$ months. The shortcut lifetime value is $25.2/(13/48) \approx 93$, about 3.4 times CAC. [Inference] Acquisition looks less alarming than cash and retention, but these estimates rest on a short history.
>
> **Accounting:** the capitalized share rose from $2/10 = 20\%$ to $11/16 \approx 69\%$. At 20%, the 4 profit would become a loss of about 3.8. Unbilled revenue also rose by 8, which is 40% of the 20 revenue increase.
>
> **Verdict:** [Inference] Burning, and the reported profit is weak evidence of health.
>
> **Confidence:** high for the calculations. [Speculation] The estimates or capitalization may be too aggressive.
>
> **Missing evidence:** later invoicing and collection of the unbilled 9, how project completion was estimated, development project records, and cohort results. A clean audit opinion does not remove these questions.

> [!question] Problem B: Transfer to a new situation  
> Cedarpoint, a software company, moved from annual advance billing to monthly billing this year. Amounts are in millions.
>
|  | Last year | This year |
| --- | --- | --- |
| Revenue | 50 | 60 |
| Net loss | 3 | 3 |
| Operating cash flow | 8 | (6) |
| Change in deferred revenue | +4 | (15) |
| NRR | 108% | 108% |
| Payback | 14 months | 14 months |
>
> Cash is 40, with no debt and negligible long-term asset purchases. An analyst says the business is collapsing. Do you agree?

> [!check]- Answer & Why  
> Not on this evidence. Operating cash flow excluding the deferred revenue change was $8-4=4$ last year and $-6+15=9$ this year. The reported fall comes from billing timing. Runway is about $40/6 \approx 6.7$ years.
>
> [Inference] This is mainly a billing transition, with medium confidence.
>
> **Missing evidence:** retention of customers after they move to monthly billing, since they can leave sooner; collection failures; and how much of the remaining deferred revenue will still unwind. An unchanged NRR may not yet reflect customers who have only recently switched.

**Ready to move on?** You should be able to explain in your own words why Harborline's loss and Pinegate's profit lead to opposite verdicts from what the bottom line suggests. If not, return to the single subscription table and follow the cash again.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Deferred revenue rising fast | Recalculate cash without the unusual part |
| Fast growth | Remove new sales and check what remains |
| A lifetime value claim | Find the loss rate behind it |
| A capitalized share jumping | Restate at the old share |
| "Adjusted profit" | Add back the costs and check which recur |
| Any causal story | State confidence, a rival, and missing evidence |

**Invariants**

- Assets equal liabilities plus equity.
- Opening cash plus the three cash flows equals closing cash.
- Moving a payment between expense and capitalized asset changes profit and operating cash flow, but not free cash flow as defined here (before tax effects).

**Error traps**

- A net loss alone does not prove bad unit economics.
- A net profit alone does not prove cash generation.
- Revenue growth does not cancel weak retention.
- Accounting compliance does not guarantee high-quality earnings.
- A red flag is a reason to investigate, not proof of fraud.
