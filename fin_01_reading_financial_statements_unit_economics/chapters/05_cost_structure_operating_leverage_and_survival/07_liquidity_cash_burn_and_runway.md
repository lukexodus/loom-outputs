## Liquidity, Cash Burn, and Runway

### Advance Organizer

**Goal:** work out how many months a company can keep paying its bills, then check how much of that answer depends on money that is already promised to someone else.

**Use this procedure when** a company is using up cash, has large payments due within a year, or holds money that customers paid in advance. All companies and figures here are invented for teaching.

**We need four earlier ideas first**, because runway is built from them:

| Earlier idea | One-sentence refresher |
| --- | --- |
| Free cash flow | Operating cash flow minus capital expenditure (spending on long-lived assets), with borrowing and share sales listed separately. |
| Debt | A loan brings interest and dated repayments that are owed whether business is good or bad. |
| Paid up front | Cash received before delivery is **deferred revenue**, a liability, until the company delivers. |
| Working capital swings | Rising receivables or inventory use cash, while rising payables or deferred revenue add cash. |

> [!question] Prerequisite check
>
> 1. Operating cash flow is (1.0) and capital expenditure is 0.5. What is free cash flow?
> 2. A customer pays $1,200 for 12 months of service. How much deferred revenue remains after 3 months?

> [!check]- Answer & Why
>
> 1. $-1.0 - 0.5 = -1.5$. Buying equipment uses cash on top of what operations used.
> 2. $900. Three months of service ($300) has been earned, and the other nine months are still owed.
>
> If either one was hard, revisit free cash flow or deferred revenue before going on.

#### Start with a person

You have $6,000 in your account. Each month you spend $1,500 more than you earn. It looks like you can last 4 months.

But $2,000 of that money belongs to friends, for a trip you are organizing. You also owe a $1,000 deposit next week. The money that is truly yours and free is $3,000, which lasts **2 months**.

| Term | Meaning | In the story |
| --- | --- | --- |
| **Liquid assets** | Cash, and things that become cash quickly with little loss of value | The $6,000 |
| **Near-term obligations** | What must be paid or delivered within 12 months | The deposit and the trip |
| **Cash burn** | Net cash used up per period, before new borrowing or share sales | $1,500 a month |
| **Runway** | How long the cash lasts if the stated assumptions hold | 4 months naive, 2 months adjusted |

For a company, liquid assets include cash, **cash equivalents** (very short-term, very safe investments that convert to a known amount of cash), other investments that can be sold quickly, and, less certainly, receivables. Inventory must first be sold and collected, so it is left out. Prepaid expenses will not normally turn back into cash.

The story stops working in one place: a company's burn can change when its sales change. We return to that under Boundary Conditions.

> [!question] Entry Prediction  
> Larkspur Software sells annual subscriptions, often paid in advance. This year its cash **rose** from 10.8 to 12.0 ($ millions), and its net loss was 2.4, or 0.2 a month.
>
> A colleague says: "Cash went up. Even without that, 12.0 ÷ 0.2 gives 60 months of runway."
>
> Predict whether the real figure is longer or shorter than 60 months, and name two things the colleague has not checked.

> [!check]- Answer & Why  
> It is much shorter.
>
> - **A loss is not burn.** The loss includes non-cash costs, and it leaves out working capital swings and capital expenditure.
> - **A rising balance can be borrowed.** You need to see *why* cash rose.
> - **Some cash may be customers' advance payments**, and some may be needed soon for loan repayments.

### Conceptual Why + Worked Example

#### The five steps and why each exists

```mermaid
flowchart TD
    A["1. Snapshot: liquid assets vs. obligations within 12 months"] --> B["2. Usable cash: remove cash that cannot be spent"]
    B --> C["3. Monthly burn from free cash flow"]
    C --> D{"Did a temporary or growing source hold burn down?"}
    D -- "Yes" --> E["Restate without that help"]
    D -- "No" --> F["4. Walk the months and subtract repayments when due"]
    E --> F
    F --> G["Base runway"]
    G --> H["5. Stress floor: also remove customer advances"]
```

1. **Snapshot.** This asks whether today's resources cover today's promises.
2. **Usable cash.** Cash locked up as a guarantee (**restricted cash**) cannot pay wages.
3. **Burn.** Use cash flows, because bills are paid with cash and not with profit.
4. **Timeline.** A repayment has a date, and you can run out on that date.
5. **Stress floor.** This shows how much of your answer rests on customers' money.

#### Larkspur's three statements ($ millions, Year 2)

| Income statement | Amount |
| --- | --- |
| Revenue (last year: 14.6) | 14.0 |
| Cost of goods sold | (4.0) |
| Operating expenses (includes depreciation 0.6 and stock-based pay 0.9) | (12.1) |
| **Operating loss** | **(2.1)** |
| Interest | (0.3) |
| **Net loss** | **(2.4)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash (none restricted) | 10.8 | 12.0 |
| Accounts receivable | 2.0 | 3.5 |
| Equipment, net | 2.0 | 1.8 |
| **Total assets** | **14.8** | **17.3** |
| Accounts payable | 0.8 | 0.8 |
| Accrued expenses | 0.5 | 0.5 |
| Deferred revenue | 7.5 | 5.5 |
| Loan | 0.0 | 6.0 |
| Equity | 6.0 | 4.5 |
| **Liabilities + equity** | **14.8** | **17.3** |

| Cash flow statement | Amount |
| --- | --- |
| Net loss | (2.4) |
| Add back depreciation and stock-based pay | 1.5 |
| Receivables increase | (1.5) |
| Deferred revenue decrease | (2.0) |
| **Operating cash flow** | **(4.4)** |
| Capital expenditure | (0.4) |
| New loan | 6.0 |
| **Change in cash** | **1.2** |

The statements link up. Cash moves from 10.8 to 12.0, and equity moves from 6.0 by the loss (2.4) and stock-based pay (+0.9) to 4.5.

Of the loan, 4.0 is due in month 6 of next year and 2.0 is due in three years.

#### Step 1: Snapshot

- Liquid assets: $12.0 + 3.5 = 15.5$
- Due in cash within 12 months: $0.8 + 0.5 + 4.0 = 5.3$
- Also owed as service (deferred revenue, assumed due within the year): $5.5$

Liquid assets are about 2.9 times the cash obligations, and still exceed them after adding the service owed (10.8 in total). **The snapshot looks safe.** It says nothing yet about how fast cash is leaving.

#### Steps 2 and 3: Usable cash and burn

Usable cash is 12.0, since none is restricted.

$$
\text{monthly burn} = \frac{-(\text{operating cash flow} - \text{capital expenditure})}{12} = \frac{-(-4.4-0.4)}{12} = 0.4
$$

The loss is 0.2 a month, but **burn is 0.4**. Here is the bridge for the year:

| From loss to burn | Amount |
| --- | --- |
| Accounting loss | 2.4 |
| Less non-cash costs | (1.5) |
| Plus cash not yet collected | 1.5 |
| Plus service delivered for money received earlier | 2.0 |
| Plus equipment bought | 0.4 |
| **Cash burn** | **4.8** |

Deferred revenue *fell*, which made burn worse. This unit's cautious rule is to keep that effect in the burn unless there is evidence the fall has stopped.

The naive runway is $12.0 / 0.4 = 30$ months.

#### Step 4: Walk the timeline

| Point in time | Calculation | Cash |
| --- | --- | --- |
| Today |  | 12.0 |
| Month 6, before repayment | $12.0 - 6 \times 0.4$ | 9.6 |
| Month 6, after repayment | $9.6 - 4.0$ | 5.6 |
| Cash reaches zero | $5.6 / 0.4 = 14$ more months | **month 20** |

**Base runway is 20 months.** The other 2.0 of the loan would still be owed after the money is gone.

#### Step 5: Stress floor

Of the 12.0 in the bank, 5.5 matches service customers have paid for and not yet received. Remove it: $12.0 - 5.5 = 6.5$. After 6 months of burn and the 4.0 repayment, 0.1 remains, so the floor is $6 + 0.1/0.4 = 6.25$ months.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 170" role="img" aria-label="Larkspur cash split (svg_diagram): 4.0 for loan repayment, 5.5 matching customer advances, 2.5 remaining">  
<title>Larkspur cash split (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="170" fill="`#ffffff`" />  
<text x="20" y="28" font-family="sans-serif" font-size="15" font-weight="bold" fill="`#111111`">Larkspur's 12.0M of cash (svg_diagram)</text>  
<rect x="20" y="48" width="187" height="54" fill="`#9b2c2c`" />  
<rect x="207" y="48" width="256" height="54" fill="`#8a5a00`" />  
<rect x="463" y="48" width="117" height="54" fill="`#1f6f43`" />  
<text x="113" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">4.0</text>  
<text x="335" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">5.5</text>  
<text x="521" y="80" text-anchor="middle" font-family="sans-serif" font-size="16" fill="`#ffffff`">2.5</text>  
<text x="113" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Loan due in month 6</text>  
<text x="335" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Matches customer advances</text>  
<text x="521" y="124" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Remaining</text>  
<text x="20" y="153" font-family="sans-serif" font-size="12" fill="`#111111`">The remaining 2.5 covers 6.25 months of burn at 0.4 a month.</text>  
</svg>

The floor is deliberately harsh. Delivering a service may cost much less than the price collected, and some delivery cost is already inside the burn. The floor is a test of dependence on advances, not a forecast.

**Diagnosis:** 60 months (colleague), then 30 (cash-based), then 20 (with debt), with a floor near 6. The cash increase came from the loan.

Two more warning signs deserve investigation. Receivables went from about 50 days of sales to about 91 while revenue fell. Operating profit is negative, so none is available to cover interest.

### Faded Example

Harbor & Pine sells kitchenware. Revenue grew from 18.0 to 30.0 (up about 67%), and it reports a **profit** of 0.6. Figures are in $ millions.

| Cash flow statement | Amount |
| --- | --- |
| Net profit | 0.6 |
| Depreciation | 0.8 |
| Inventory increase | (4.2) |
| Accounts payable increase | 2.4 |
| Gift card balance increase (customer advances) | 0.4 |
| **Operating cash flow** | **0.0** |
| Capital expenditure | (3.0) |
| New loan | 3.5 |
| **Change in cash (4.0 to 4.5)** | **0.5** |

| At year end | Amount |
| --- | --- |
| Cash (none restricted) | 4.5 |
| Inventory | 6.9 |
| Accounts payable | 4.2 |
| Gift card balance | 1.2 |
| Loan (1.5 due next month, the rest after the period analyzed) | 3.5 |

Supplier payment time rose from 60 to 84 days. At this year's purchasing pace (using cost of goods sold of 0.05 a day), 60 days would mean payables of 3.0.

> [!question] Fill the missing steps  
> **Step 1 (done for you):** liquid assets are 4.5. Cash obligations are $4.2 + 1.5 = 5.7$, plus 1.2 of goods owed to gift card holders. The snapshot does **not** cover them.
>
> **Steps 2–3:** monthly burn = ______ and naive runway = ______
>
> **Restate without the extra supplier delay:** cash = ______ and monthly burn = ______
>
> **Step 4:** base runway = ______
>
> **Step 5:** stress floor = ______

> [!check]- Answer & Why
>
> - **Burn:** $3.0 / 12 = 0.25$. **Naive runway:** $4.5 / 0.25 = 18$ months.
> - **Restated cash:** $4.5 - (4.2 - 3.0) = 3.3$. That extra 1.2 is in the bank only because suppliers have not been paid on the old schedule.
> - **Restated burn:** $(3.0 + 1.2) / 12 = 0.35$. Without the delay, the year would have used 1.2 more.
> - **Base runway:** month 1 leaves $3.3 - 0.35 - 1.5 = 1.45$. Then $1 + 1.45/0.35 \approx 5.1$ months.
> - **Stress floor:** starting cash is $3.3 - 1.2 = 2.1$. Month 1 leaves 0.25, so the floor is about 1.7 months.
>
> **What this shows:** a profitable, fast-growing company can have a short runway. Profit was 0.6 while free cash flow was (3.0). Inventory also went from 90 to 138 days, so ask whether some of it will be hard to sell.
>
> **About accounting rules:** following GAAP or IFRS does not stop a company from timing real payments to make year-end cash look larger. The payable can be recorded correctly while the balance still flatters. The statements show the delay, but they do not show why it happened.

### Boundary Conditions & Failure Modes

| When this happens | Why the simple formula fails | What to do |
| --- | --- | --- |
| Sales are seasonal or bills are lumpy | An average hides the low point | List cash month by month |
| Sales volume is changing | Burn changes too | Rebuild burn from contribution margin and fixed cash costs |
| Free cash flow is positive | There is no burn to divide by | Still test each dated payment |
| A credit line is agreed but unused | It may have conditions | Show runway with and without it |
| A loan "will surely be renewed" | Renewal is not cash yet | Assume repayment until renewal is signed |
| Interest paid appears under financing (possible under IFRS) | Free cash flow leaves it out | Add it to burn |
| The past year no longer resembles today | Old burn misleads | Use recent months, allowing for season |

**Growth does not prove the sales make money.** Suppose a snack-box company has monthly fixed cash costs of $300,000, with no other cash needs.

| Contribution margin per box | Burn at 50,000 boxes | Burn at 100,000 boxes |
| --- | --- | --- |
| ($2) | $400,000 | $500,000 |
| $2 | $200,000 | $100,000 |

With a negative margin, more sales bring the end closer. With a positive margin, growth can reduce burn, provided fixed costs stay put and working capital does not absorb the gain.

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem

Tallis Analytics sells software subscriptions paid in advance ($ millions).

| Income statement | Amount |
| --- | --- |
| Revenue | 10.0 |
| Cost of goods sold | (3.0) |
| Operating expenses (includes depreciation 0.4 and stock-based pay 1.0) | (12.8) |
| Interest | (0.2) |
| **Net loss** | **(6.0)** |

| Balance sheet | Start | End |
| --- | --- | --- |
| Cash (end figure includes 1.0 restricted; none at start) | 10.8 | 9.0 |
| Accounts receivable | 1.0 | 1.2 |
| Equipment, net | 1.0 | 0.8 |
| Accounts payable | 0.6 | 0.8 |
| Deferred revenue | 2.0 | 5.0 |
| Loan (all due next month) | 2.0 | 2.0 |
| Equity | 8.2 | 3.2 |

| Cash flow statement | Amount |
| --- | --- |
| Net loss | (6.0) |
| Depreciation and stock-based pay | 1.4 |
| Receivables increase | (0.2) |
| Payables increase | 0.2 |
| Deferred revenue increase | 3.0 |
| **Operating cash flow** | **(1.6)** |
| Capital expenditure | (0.2) |

> [!question] Diagnose Tallis  
> Find usable cash, the monthly loss, the monthly burn, the naive runway, the base runway if advances stop growing, and the stress floor. Then state a verdict in one sentence.

> [!check]- Answer & Why
>
> - **Usable cash:** $9.0 - 1.0 = 8.0$.
> - **Monthly loss:** 0.5. **Reported monthly burn:** $1.8/12 = 0.15$.
> - **Naive runway:** $8.0/0.15 \approx 53$ months.
> - **Burn with advances held flat:** $(1.8 + 3.0)/12 = 0.4$. The increase in prepayments was holding burn down.
> - **Base runway:** month 1 leaves $8.0 - 0.4 - 2.0 = 5.6$, so runway is $1 + 5.6/0.4 = 15$ months.
> - **Stress floor:** starting cash is $8.0 - 5.0 = 3.0$. Month 1 leaves 0.6, so the floor is $1 + 0.6/0.4 = 2.5$ months.
>
> **Verdict:** Tallis depends heavily on customers continuing to pay early, and 53 months badly overstates its safety.
>
> Here burn was *smaller* than the loss, while at Larkspur it was larger. A loss can miss in either direction.

#### Transfer: a new kind of business

A festival organizer has $7.0 million in cash on December 31, of which $6.0 million matches advance ticket sales. Last year it made a profit and had positive free cash flow. Its plan for next year:

- Fixed cash costs of $0.2 million each month
- Artist deposits of $2.0 million in April
- Remaining event costs of $4.0 million in July
- No further ticket money before the event, and no other cash flows

> [!question] Is it safe?  
> Find when cash runs short. Then decide whether full ticket refunds could be paid from cash if the event were cancelled at the end of April, with deposits not returned.

> [!check]- Answer & Why
>
| End of | Cash ($ millions) |
| --- | --- |
| March | $7.0 - 0.6 = 6.4$ |
| April | $6.4 - 0.2 - 2.0 = 4.2$ |
| June | $4.2 - 0.4 = 3.8$ |
| July | $3.8 - 0.2 - 4.0 = -0.4$ |
>
> The company is **short 0.4 in July**, despite a profitable year and a large December balance. That balance was measured just after customers paid and before the major costs.
>
> At the end of April it holds 4.2 against 6.0 of tickets, so it could not refund them all from cash. Whether refunds are legally owed depends on the ticket terms and applicable law.

### Retention Anchors

**Decision triggers**

- When you see a large cash balance, ask whose it is and when it must leave.
- When cash rises during a loss, look at financing and working capital.
- When customer advances or payable days change sharply, restate burn.

**Invariants**

- Runway is a conditional calculation, so state its assumptions with the number.
- Burn comes from cash flows, not from net profit or loss.
- Dated repayments belong on the timeline.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Plenty of cash, so no liquidity risk" | Check burn, due dates and advances. |
| "The accounting loss is the burn" | Bridge from loss to cash. |
| "We are profitable, so runway does not matter" | Growth and capital spending can still use up cash. |
| "Revenue is soaring, so the sales work" | Check contribution margin and the cash tied up by growth. |
| "The statements follow the rules, so cash is not flattered" | Check the timing of payments and collections. |
