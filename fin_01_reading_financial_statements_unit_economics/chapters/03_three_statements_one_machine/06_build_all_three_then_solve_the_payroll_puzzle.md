## Build All Three, Then Solve the Payroll Puzzle

### Advance Organizer

**Goal.** Turn a list of business events into an income statement, a balance sheet and a cash-flow statement. Then explain, line by line, why profit and cash moved differently.

**Prerequisite refresher.** Operating cash flow comes from running the business, investing cash flow from buying and selling long-term items, financing cash flow from lenders and owners, and free cash flow is operating cash flow minus spending on long-term assets.

**When to use this.** Use it when you have opening balances and a list of events, or when a company's success story needs testing against its records.

**What connects here.** In Chapter 1, a profitable wholesaler ran out of cash. You have since traced single events through the statements and seen how unpaid sales, stock and unpaid bills move cash. Now you assemble the whole machine.

**Two new ideas**

- **Three-statement construction:** building all three statements from one set of records.
- **Profit-to-cash reconciliation:** a line-by-line bridge from profit to the change in cash.

The statements follow **accrual accounting**, which records revenue when it is earned and expenses when they are matched to sales or used up, whether or not cash has moved. This unit does not ask how costs would change if sales changed.

### The Case

Harbor Supply is a wholesaler that sells goods by the case. These figures are a fresh example. It starts the quarter with:

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 75 | Accounts payable (owed to suppliers) | 25 |
| Accounts receivable (owed by customers) | 40 | Bank loan | 55 |
| Inventory | 30 | Owners' paid-in capital (money put in for shares) | 90 |
| Equipment, after depreciation | 60 | Retained earnings (profit kept in the business) | 35 |
| **Total** | **205** | **Total** | **205** |

*All table amounts are in thousands of dollars. Parentheses mean a reduction or an outflow. The examples ignore income tax and assume every customer will eventually pay.*

During the quarter:

1. Sold 2,000 cases at $100 each, all on credit.
2. Those cases had cost $70 each.
3. Bought 2,300 more cases at $70 each, on credit.
4. Collected $150,000 from customers.
5. Paid suppliers $150,000.
6. Staff earned $28,000 in wages, of which $26,000 was paid.
7. Paid $12,000 rent for two quarters. One quarter has been used.
8. Bought a truck for $20,000 cash.
9. Recorded $5,000 of depreciation.
10. Paid $1,000 interest and repaid $5,000 of the loan.
11. Paid owners a $4,000 dividend.

Next week, **$10,000 of payroll** falls due.

> [!question] Entry Prediction  
> Harbor's net profit for the quarter turns out to be $20,000. It started with $75,000 of cash. Will it end with about $95,000, about $75,000, or less than $10,000? Write down your choice and one reason.

> [!check]- Answer & Why  
> It ends with **$7,000**, which is $3,000 short of payroll. Adding profit to opening cash fails because some revenue has not been collected, some cash bought things that are not yet expenses, and some payments (loan repayment, dividend) never count as expenses.

### Conceptual Why + Worked Example

#### Why three statements fit together

The three statements are three views of the same events.

- The **balance sheet** shows what exists at one instant.
- The **income statement** shows the profit earned over the period.
- The **cash-flow statement** shows why cash changed over the period.

Every event has at least two effects that keep assets equal to liabilities plus equity. Rearranging that identity gives:

$$
\text{Change in cash}=\text{change in liabilities}+\text{change in equity}-\text{change in non-cash assets}
$$

So the change in cash can always be explained by the other balance-sheet lines. Profit is only one part of the change in equity.

```mermaid
flowchart TD
    A["Opening balance sheet"] --> B["Record each event's effects"]
    B --> C["Income statement"]
    B --> D["Closing balance sheet"]
    C -->|"net profit raises retained earnings"| D
    C -->|"net profit starts the bridge"| E["Cash-flow statement"]
    A --> F["Change in each balance-sheet line"]
    D --> F
    F -->|"explains profit versus cash"| E
    E -->|"ending cash must match"| D
```

#### Step 1: Record every event's effects

**Why:** if each row keeps the identity balanced, the finished statements will connect. RE means retained earnings. O, I and F mean operating, investing and financing cash.

| Event | Asset effects | Liability and equity effects | Profit | Cash |
| --- | --- | --- | --- | --- |
| 1. Credit sales | Receivable +200 | RE +200 | +200 | 0 |
| 2. Cost of cases sold | Inventory (140) | RE (140) | (140) | 0 |
| 3. Stock bought on credit | Inventory +161 | Payable +161 | 0 | 0 |
| 4. Collections | Cash +150, receivable (150) | None | 0 | +150 O |
| 5. Supplier payments | Cash (150) | Payable (150) | 0 | (150) O |
| 6. Wages | Cash (26) | Accrued wages +2, RE (28) | (28) | (26) O |
| 7. Rent | Cash (12), prepaid rent +6 | RE (6) | (6) | (12) O |
| 8. Truck | Cash (20), equipment +20 | None | 0 | (20) I |
| 9. Depreciation | Equipment (5) | RE (5) | (5) | 0 |
| 10. Interest and repayment | Cash (6) | Loan (5), RE (1) | (1) | (1) O, (5) F |
| 11. Dividend | Cash (4) | RE (4) | 0 | (4) F |
| **Total** |  |  | **20** | **(68)** |

A dividend lowers retained earnings but is not an expense. It hands profit to owners and is not a cost of earning it.

#### Step 2: Build the income statement

**Why:** only the Profit column belongs here.

| Income statement for the quarter | Amount |
| --- | --- |
| Revenue | 200 |
| Cost of goods sold | (140) |
| **Gross profit** | **60** |
| Wages, rent and depreciation (28 + 6 + 5) | (39) |
| **Operating profit** | **21** |
| Interest | (1) |
| **Net profit** | **20** |

#### Step 3: Roll every balance forward

**Why:** each closing balance is its opening balance plus increases minus decreases. Retained earnings is $35+20-4=51$.

| Balance-sheet line | Opening | Change | Closing |
| --- | --- | --- | --- |
| Cash | 75 | (68) | 7 |
| Accounts receivable | 40 | 50 | 90 |
| Inventory | 30 | 21 | 51 |
| Prepaid rent | 0 | 6 | 6 |
| Equipment | 60 | 15 | 75 |
| **Total assets** | **205** | **24** | **229** |
| Accounts payable | 25 | 11 | 36 |
| Accrued wages | 0 | 2 | 2 |
| Bank loan | 55 | (5) | 50 |
| Paid-in capital | 90 | 0 | 90 |
| Retained earnings | 35 | 16 | 51 |
| **Total liabilities and equity** | **205** | **24** | **229** |

#### Step 4: Build the cash-flow statement and bridge

**Why:** the indirect method starts with profit, then removes the differences between profit and cash.

| Line | Amount | Why profit and cash differ | Running total |
| --- | --- | --- | --- |
| Net profit | 20 | Starting point | 20 |
| Add depreciation | 5 | Expense with no cash paid now | 25 |
| Receivables rose | (50) | Sales exceeded collections | (25) |
| Inventory rose | (21) | Purchases exceeded the cost of cases sold | (46) |
| Prepaid rent rose | (6) | Paid before use | (52) |
| Payables rose | 11 | Purchases exceeded supplier payments | (41) |
| Accrued wages rose | 2 | Earned by staff but not yet paid | **(39)** |
| **Operating cash flow** | **(39)** |  |  |
| Truck (investing cash flow) | (20) | Long-term asset paid for now | (59) |
| Loan repayment (financing) | (5) | Returns borrowed money | (64) |
| Dividend (financing) | (4) | Pays owners | (68) |
| **Change in cash** | **(68)** |  |  |

Opening cash of 75 less 68 gives **7**, matching the balance sheet.

#### Step 5: Write the diagnosis

> Harbor earned $20,000 of profit but its cash fell by $68,000. Customers still owe $50,000 more than at the start. Additional stock and prepaid rent absorbed $27,000. Higher unpaid supplier bills and wages, plus the depreciation add-back, offset $18,000. Operations therefore used $39,000. The truck, loan repayment and dividend used another $29,000. Harbor has $7,000 for a $10,000 payroll.

Free cash flow is $-39-20=-59$ thousand, so Harbor did not fund itself from operations this quarter. One quarter does not show whether this will continue.

#### Step 6: Check the unit figures

| Per case sold | Calculation | Result |
| --- | --- | --- |
| Gross profit | $60,000 ÷ 2,000 | $30.00 |
| Operating profit | $21,000 ÷ 2,000 | $10.50 |
| Operating cash flow | ($39,000) ÷ 2,000 | ($19.50) |

A positive profit per case can sit beside negative cash per case. A revenue-growth headline reports none of these three figures. The cash figure includes the timing of this quarter's purchases and collections, so it is not a permanent loss on each case.

### Faded Example

Corner Cycle, a bike shop, opens with cash 40, receivables 5, inventory 60, equipment 25, payables 30, paid-in capital 80 and retained earnings 20.

This quarter it:

- sold 400 bikes at $300 each, receiving $110,000 immediately and leaving $10,000 on credit;
- recorded their cost at $200 each;
- bought $100,000 of stock on credit and paid suppliers $95,000;
- collected $8,000 from credit customers;
- paid $25,000 of operating expenses;
- recorded $3,000 of depreciation;
- bought $35,000 of fixtures with cash.

> [!question] Fill the missing steps  
> Amounts are in thousands.
>
> 1. Net profit = 120 − ___ − 25 − 3 = ___
> 2. Closing receivables = 5 + 10 − ___ = ___
> 3. Closing inventory = 60 + ___ − ___ = ___
> 4. Closing payables = ___
> 5. Operating cash flow = profit ___ + depreciation 3 − receivable rise ___ − inventory rise ___ + payable rise ___ = ___
> 6. Closing cash = 40 + operating cash flow ___ − fixtures 35 = ___
> 7. Check the balance sheet, then explain in two sentences why profit and cash differ.

> [!check]- Answer & Why
>
> 1. $120-80-25-3=12$. Only the cost of bikes **sold** is cost of goods sold.
> 2. $5+10-8=7$.
> 3. $60+100-80=80$.
> 4. $30+100-95=35$.
> 5. $12+3-2-20+5=-2$. Extra receivables and stock absorb cash, while extra unpaid bills conserve it.
> 6. $40-2-35=3$.
> 7. Assets are $3+7+80+57=147$. Liabilities plus equity are $35+80+(20+12)=147$.
>
> Corner Cycle earned $12,000, but operations used $2,000, mainly because stock rose by $20,000. It then spent $35,000 on fixtures, so cash fell by $37,000.

### Boundary Conditions & Failure Modes

#### A balanced sheet can still be wrong

**Balancing catches one-sided errors. It cannot confirm that an event happened or was recorded correctly.**

Suppose Harbor also records a $30,000 sale of goods, costing $21,000, that it has not delivered. Revenue has not yet been earned.

| Measure | Correct | With the early sale |
| --- | --- | --- |
| Net profit | 20 | 29 |
| Receivables | 90 | 120 |
| Inventory | 51 | 30 |
| Total assets | 229 | 238 |
| Liabilities plus equity | 229 | 238 |
| Operating cash flow | (39) | (39) |

Reported profit rises 45%, the sheet balances, and no extra cash exists. Leaving a real bill completely unrecorded can also leave a sheet balanced.

#### Following accounting standards still involves judgment

GAAP and IFRS are sets of accounting rules. They require some amounts to be estimated, including the allowance for customers who may not pay.

Suppose $2,000 and $9,000 are being considered as Harbor's allowance. The first gives profit of $18,000 and the second $11,000. Cash is identical. Ask what evidence supports the estimate and whether the method changed. Choosing a figure just to hit a profit target is biased reporting, yet it can be hard to detect from the totals. A statement that a company follows GAAP is therefore no guarantee against earnings manipulation.

#### Operating cash flow can also be distorted

Suppose $8,000 recorded as part of the truck was really a routine repair. A repair should be an expense, but here it sits in equipment.

| Ignoring any related depreciation | As recorded | Corrected |
| --- | --- | --- |
| Net profit | 20 | 12 |
| Operating cash flow | (39) | (47) |
| Spending on long-term assets | (20) | (12) |
| Free cash flow | (59) | (59) |

The error flatters both profit and operating cash flow. Free cash flow exposes the full spending.

#### Other places the shortcut fails

- **Exchanges without cash:** equipment financed directly by a loan changes two balances but creates no cash flow.
- **Asset sales:** remove the gain from operating cash flow and show the full sale proceeds under investing.
- **Different rules:** this unit puts interest paid in operating cash flow, as US GAAP does. Under IFRS 18, for reporting periods beginning on or after 1 January 2027, most non-financial companies show it in financing and begin the indirect method with operating profit.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the software company  
> TaskNest sells software subscriptions. It opens with cash $100,000, receivables $10,000, equipment $30,000, deferred revenue $20,000 (paid by customers for service still owed), paid-in capital $200,000 and retained earnings of ($80,000).
>
> This quarter it:
>
> - collects the $10,000 receivable;
> - collects $240,000 in advance for new annual subscriptions and delivers $60,000 of that service;
> - delivers all the $20,000 of service owed at the start;
> - pays $30,000 of hosting and support costs, which are its cost of goods sold;
> - incurs $90,000 of sales and marketing expense and pays $75,000;
> - pays $40,000 of salaries and also gives $10,000 of stock-based pay;
> - records $5,000 of depreciation;
> - buys $8,000 of equipment with cash.
>
> It served 250 customers. Revenue last quarter was $50,000.
>
> Build all three statements and reconcile profit to operating cash flow. Then assess the chief executive's claim: "Revenue grew 60% and cash nearly tripled what we earned, so our customers are clearly profitable."

> [!check]- Answer & Why  
> Amounts are in thousands.
>
| Income statement | Amount |
| --- | --- |
| Revenue (60 + 20) | 80 |
| Cost of goods sold | (30) |
| Gross profit | 50 |
| Sales, salaries, stock pay, depreciation (90 + 40 + 10 + 5) | (145) |
| Operating loss and net loss | (95) |
>
| Cash-flow statement | Amount |
| --- | --- |
| Net loss | (95) |
| Depreciation and stock-based pay | 15 |
| Receivables fell | 10 |
| Deferred revenue rose | 160 |
| Accrued sales expense rose | 15 |
| **Operating cash flow** | **105** |
| Investing cash flow | (8) |
| Financing cash flow | 0 |
| **Change in cash** | **97** |
| Opening cash | 100 |
| **Closing cash** | **197** |
>
| Closing balance sheet | Amount |
| --- | --- |
| Cash 197 + receivables 0 + equipment 33 | **230** |
| Deferred revenue | 180 |
| Accrued expense | 15 |
| Paid-in capital | 210 |
| Retained earnings | (175) |
| **Liabilities plus equity** | **230** |
>
> **Diagnosis.** There are no "earnings" here: TaskNest lost $95,000. Cash rose mainly because customers paid before receiving service. TaskNest still owes $180,000 of service, which will cost money to deliver.
>
> Per customer served, revenue is $320, gross profit $200 and operating loss $380. Revenue did grow 60%, but growth and cash received do not show that customers are profitable. This quarter also does not prove they can never be profitable, since some selling expense may win business lasting beyond it.

> [!question] Transfer: the furniture chain  
> A chain reports net profit of $90,000 and a balanced balance sheet. You learn:
>
> - depreciation was $10,000;
> - profit includes a $40,000 gain from selling a building for $100,000;
> - receivables rose $35,000, inventory rose $5,000 and payables rose $8,000;
> - revenue includes a $25,000 sale of sofas costing $15,000. They remain in the warehouse, and the buyer has not yet accepted them;
> - new equipment costing $50,000 was financed directly by the lender.
>
> Find operating cash flow. What is profit after correcting the sofa sale and setting aside the building gain? How do the building and equipment transactions appear in cash flows?

> [!check]- Answer & Why  
> **Operating cash flow** is $90+10-40-35-5+8=28$, or $28,000.
>
> **Sofas:** they have not been delivered or accepted, so remove the $25,000 revenue and $15,000 cost. Profit falls by $10,000 to $80,000. Receivables fall and inventory rises in the correction, leaving operating cash flow at $28,000.
>
> **Building:** setting aside the one-off gain leaves **$40,000** of profit, compared with the $90,000 headline. The full $100,000 received is an investing inflow.
>
> **Equipment:** the lender-financed purchase adds equipment and debt without moving the company's cash. It is disclosed as a non-cash transaction, not as investing outflow plus financing inflow.
>
> The original balance sheet could balance despite the premature sale because both sides included its effect.

### Retention Anchors

**Decision triggers**

- Profit is up but cash is not: inspect changes in balance-sheet lines.
- Cash is up despite a loss: check advance payments, unpaid expenses, borrowing and asset sales.
- Profit and operating cash both look strong: check what was recorded as a long-term asset.
- Revenue is growing: check profit and cash per unit separately.

**Invariants**

- Assets = liabilities + equity.
- Closing retained earnings = opening + net profit − dividends.
- Operating + investing + financing cash flow = change in cash.
- Cash-flow ending cash = balance-sheet cash.

**Error traps**

- Net profit is not cash generated.
- A balanced sheet does not prove the entries are true.
- An increase in a non-cash asset is subtracted only when the change reflects a cash-versus-profit difference; separate investing and non-cash exchanges.
- A dividend or loan repayment uses cash without being an operating expense.

Next, you will look more closely at what happens when sales rise but customers are slow to pay.
