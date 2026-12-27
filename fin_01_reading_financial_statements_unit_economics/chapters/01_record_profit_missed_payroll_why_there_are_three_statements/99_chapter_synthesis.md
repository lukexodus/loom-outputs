## Chapter 1 Synthesis: Record Profit, Missed Payroll: Why There Are Three Statements

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EV["Business events"] --> VALUE["Value earned and used up"]
    EV --> MONEY["Money in and out"]

    VALUE --> IS["Income statement, over a period<br/>Revenue minus expenses = Net profit"]
    MONEY --> CF["Cash-flow statement, over a period<br/>Operating + Investing + Financing"]

    IS -->|"profit raises equity, loss lowers it"| BS["Balance sheet, on one date<br/>Assets = Liabilities + Equity"]
    CF -->|"closing cash is the cash line"| BS

    EV -->|"earning and paying on different dates"| GAP["Timing gap"]
    GAP --> OWED["Money owed by customers: asset"]
    GAP --> GOODS["Unsold goods: asset"]
    GAP --> BILLS["Unpaid bills: liability"]
    OWED --> BS
    GOODS --> BS
    BILLS --> BS

    FUND["Loans and owner money"] -->|"financing cash, not revenue"| CF
    FUND -->|"changes liabilities or equity"| BS
```

The income statement says whether the trade **earned**. The cash-flow statement says where money **moved**. The balance sheet shows what is **left over and still unsettled**.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you swap them |
| --- | --- | --- | --- |
| **Net profit** vs **operating cash flow** | Did we earn more than we used up? | Did daily trade bring in more money than it paid out? | A profitable firm is assumed able to pay wages |
| **Revenue** vs **cash from customers** | How much value did we earn this period? | How much did customers actually pay this period? | Unpaid sales are treated as money in hand |
| **Cost of goods sold (COGS)** vs **money paid for goods** | What did the goods we *sold* cost? | What did we pay suppliers this period? | Unsold stock is wrongly deducted from profit |
| **Gross** vs **operating** vs **net profit** | Gross: does the selling price cover the goods? | Operating: does it also cover running costs? Net: what remains after interest and tax? | A good gross margin hides heavy running costs or loan costs |
| **Income statement** vs **balance sheet** | What happened *during* a period? | What exists and is owed *on a date*? | A period's total is read as something the firm still has |
| **Operating** vs **financing** cash | Did the trade supply the money? | Did lenders or owners supply it? | Borrowed money is mistaken for success |
| **Equity** vs **cash** | What is left for owners after debts? | How much money can be spent? | Owners' claim is mistaken for a pile of money |

### Interleaved Practice Set

All amounts are in thousands.

> [!question] Problem 1: Where did the gain go?  
> On 1 March a shop has cash of 40, owner's equity of 40 and nothing else. During March:
>
> - It buys goods for 60, paying 45 now and owing 15.
> - It sells goods that cost 40 for a price of 70. Customers pay 30 now and owe 40, due 30 April.
> - It pays 20 in rent and wages.
>
> There is no interest or tax. (a) Find net profit and the change in cash. (b) Build the 31 March balance sheet. (c) Wages of 20 are due on 5 April. What do you conclude?

> [!check]- Answer & Why  
> **(a)** Net profit is 70 − 40 − 20 = **10**. The cash change is 30 − 45 − 20 = **−35**, leaving 5.
>
> **(b)**
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 5 | Owed to supplier | 15 |
| Owed by customers | 40 | Equity (40 + 10) | 50 |
| Unsold goods | 20 |  |  |
| **Total** | **65** | **Total** | **65** |
>
> The 45 difference between profit (+10) and cash (−35) is money owed by customers (40), plus unsold goods (20), less the unpaid supplier bill (15).
>
> **(c)** Cash of 5 cannot cover wages of 20. Unless customers pay early or other money arrives, the shop is **15 short**, even though March was profitable.

> [!question] Problem 2: Sort the month  
> A business (a) receives a bank loan of 100, (b) buys a delivery van for 80 in cash, (c) collects 25 owed from a sale recorded last month, and (d) pays 10 to its owner as a withdrawal.
>
> What is the total effect on this month's profit and on cash, by bucket? Ignore loan interest and later wear on the van.

> [!check]- Answer & Why
>
| Event | Profit | Cash bucket | Balance sheet |
| --- | --- | --- | --- |
| Loan | 0 | Financing +100 | Cash up, loan debt up |
| Van | 0 | Investing −80 | Cash down, van up |
| Collection | 0 | Operating +25 | Cash up, money owed by customers down |
| Withdrawal | 0 | Financing −10 | Cash down, equity down |
>
> Operating is +25, investing −80 and financing +90, so cash rises by **35**. Profit changes by **0**.
>
> The sale behind (c) already counted as revenue last month. Counting it again would record the same sale twice.

> [!question] Problem 3: Same rise, different story  
> Two firms each increased cash by 50 this year.
>
|  | Firm A | Firm B |
| --- | --- | --- |
| Operating | +70 | −40 |
| Investing | −20 | +30 (sold equipment) |
| Financing | 0 | +60 (new loan) |
>
> Firm B also reports a net profit of 25. Which gives more reason for concern, and what would you check next?

> [!check]- Answer & Why  
> **Firm B.** Its daily trade used cash, and the rise came from selling equipment and borrowing. Those sources are limited: equipment can be sold only once, and loans must be repaid.
>
> Firm B's profit is 65 higher than its operating cash flow. Check its balance sheet for growth in money owed by customers or unsold goods, or a fall in unpaid bills. Also check when the loan is due.
>
> One year does not prove failure. A firm building up stock before a busy season could look like this for a while.

> [!question] Problem 4: The repaired margin  
> A firm has revenue of 500, COGS of 300, operating expenses of 150, interest of 20 and tax of 10.
>
> (a) It cuts prices by 10% and sells the same number of items. Tax is zero if there is a loss. Find the new gross margin, operating profit and net profit.  
> (b) A manager then moves 30 of costs from COGS to operating expenses. What improves?  
> (c) The firm has cash of 30, customers owe it 120 due in 60 days, and it owes 90 due in two weeks. Can it pay?

> [!check]- Answer & Why  
> **(a)** Revenue is 450. Gross profit is 150, so gross margin falls from 40% to **33.3%**. Operating profit falls from 50 to **0**. Net profit falls from 20 to **−20**.
>
> **(b)** Gross profit becomes 180 and gross margin returns to **40%**. Operating profit stays 0 and net profit stays −20. The relabelling changed the appearance, not the result. Ask why those costs moved.
>
> **(c)** **Not from these resources in time.** Current assets of 150 exceed current debts of 90, but only 30 is cash now. The firm is **60 short** in two weeks unless it finds other money or agrees new dates.

### Novel Transfer Challenge

> [!question] The studio that is rich in January  
> A fitness studio starts on 1 January with cash of 50 and equity of 50. That day it sells 100 one-year memberships at 12 each, **all paid up front**. Serving each member costs 1.1 per month, paid monthly. There are no other costs, interest or tax.
>
> (a) For January, find revenue, net profit and the change in cash.  
> (b) Build the 31 January balance sheet.  
> (c) If nobody else joins, what happens by December?  
> (d) The owner says, "Operating cash is huge, so let's sell twice as many." Respond.
>
> *Hint: if the money is in the bank but has not been earned, what does the studio still owe?*

> [!check]- Answer & Why  
> **(a)** Revenue is only the value delivered in January: 100 members × 1 = **100**. Expenses are 110, so there is a **loss of 10**. Cash changes by 1,200 − 110 = **+1,090**, all of it operating.
>
> **(b)**
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 1,140 | Service still owed to members | 1,100 |
|  |  | Equity (50 − 10) | 40 |
| **Total** | **1,140** | **Total** | **1,140** |
>
> Most of the cash is matched by a duty to provide 11 more months of service.
>
> **(c)** The year's costs are 100 × 1.1 × 12 = 1,320. The money available is 50 + 1,200 = 1,250. The studio is **70 short** and cannot pay December's costs in full. The year's loss is 120.
>
> **(d)** Each membership brings in 12 and costs 13.2 to serve, a **loss of 1.2 each**. With 200 members, January cash looks even larger (2,230), but the year ends **190 short** instead of 70.
>
> This is the wholesaler's timing gap in reverse. The wholesaler earned before collecting. The studio collects before earning. Strong operating cash in one period does not show that each unit makes money. Read it with the income statement and the balance sheet.
