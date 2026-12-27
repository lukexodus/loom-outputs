## One Event, Every Footprint

### Advance Organizer

**Goal.** Take any business event, trace it through the balance sheet, income statement and cash-flow statement, and check that the result still balances. You will not need debits or credits, the bookkeeper's two-column notation.

**What you are building on**

- **Balance sheet:** at one instant, assets (what the business has) equal liabilities (what it owes) plus equity (the owner's leftover claim).
- **Booked, not banked:** revenue is recorded when the business delivers, even if the customer pays later (accounts receivable).
- **Cash-flow statement:** it records only cash that moved, sorted into operating (running the business), investing (long-term assets) and financing (lenders and owners).
- **Paid up front:** cash received before delivery is deferred revenue, a liability.
- **Bills and prepayments:** an unpaid cost is an accrued expense (a liability), and a cost paid early is a prepaid expense (an asset).
- **Capitalize or expense:** a long-lived purchase becomes an asset, and depreciation later charges its cost as an expense.

**When to use this.** Use it whenever someone describes a transaction, or when the three statements seem to tell different stories.

The companies here are invented. Taxes are ignored, and cash-flow placement follows US accounting standards (US GAAP).

> [!question] Entry Prediction  
> A shop has a month with two events. It borrows $40,000 from a bank. It also delivers goods that cost $6,000 to a customer for $10,000, to be paid next month.
>
> The owner says, "Our best month ever. We are $50,000 richer."
>
> Predict the month's **profit**, **change in cash** and **change in equity**.

> [!check]- Answer & Why
>
> - **Profit is $4,000:** revenue of 10,000 minus cost of goods sold of 6,000.
> - **Cash rose $40,000:** all of it is borrowed. The sale has brought in no cash yet.
> - **Equity rose $4,000:** the loan added an asset (cash) and an equal liability (the debt), so the owner's leftover claim did not change.
>
> The $50,000 adds borrowed money to sales, and neither figure is profit.

### Conceptual Why + Worked Example

#### Why one event leaves several footprints

The identity "assets = liabilities + equity" must hold before and after every event. So one amount cannot change alone. This is the **two-sided effect of every event**: at least two balance-sheet amounts move, in a way that keeps the identity true.

"Two-sided" does not mean one change on each side of the equals sign. Buying equipment with cash raises one asset and lowers another.

The other two statements answer separate questions.

|  | **Cash moved now** | **No cash moved now** |
| --- | --- | --- |
| **Profit changes now** | Cash sale | Credit sale, depreciation |
| **Profit unchanged now** | Loan, equipment purchase, customer advance | Buying inventory on credit |

#### The procedure

```mermaid
flowchart TD
    A["Business event"] --> B["1. Balance sheet: change at least two amounts"]
    B --> C{"2. Value earned or used up now?"}
    C -- Yes --> D["Income statement line, and equity moves with it"]
    C -- No --> E["No income statement line"]
    D --> F{"3. Did cash move?"}
    E --> F
    F -- Yes --> G["Cash-flow line: operating, investing or financing"]
    F -- No --> H["No cash-flow line"]
    G --> I{"4. Do the changes balance?"}
    H --> I
    I -- No --> J["Find the missing or wrong entry"]
    I -- Yes --> K["Arithmetic agrees; truth still needs checking"]
```

Step 4 is the **balance check as an error detector**. The symbol $\Delta$ means "change in":

$$
\Delta\text{Assets} = \Delta\text{Liabilities} + \Delta\text{Equity}
$$

#### Worked example: Cedar Office Supply

Cedar starts the month with these balances.

| Assets | $ | Liabilities and equity | $ |
| --- | --- | --- | --- |
| Cash | 20,000 | Accounts payable | 10,000 |
| Accounts receivable | 0 | Deferred revenue | 0 |
| Inventory | 30,000 | Loan | 20,000 |
| Equipment | 50,000 | Equity | 70,000 |
| **Total** | **100,000** | **Total** | **100,000** |

**Event A, credit sale.** Cedar delivers goods costing $7,000 for $12,000, payable later.

- *Balance sheet:* receivables +12,000, because the customer now owes Cedar. Inventory (7,000), because the goods have left. Parentheses mean a decrease.
- *Income statement:* revenue 12,000 and cost of goods sold 7,000, because delivery happened. Equity +5,000.
- *Cash flow:* none, because nobody has paid.
- *Check:* $+5{,}000 = 0 + 5{,}000$ ✓

**Event B, loan draw.** Cedar borrows $25,000.

- *Balance sheet:* cash +25,000 and loan +25,000, because the money comes with a duty to repay.
- *Income statement:* nothing, because Cedar earned no value.
- *Cash flow:* financing +25,000, because the cash came from a lender.
- *Check:* $+25{,}000 = +25{,}000 + 0$ ✓

**Event C, equipment purchase.** Cedar pays $18,000 cash for shelving it will use for years.

- *Balance sheet:* cash (18,000) and equipment +18,000, because one asset was swapped for another.
- *Income statement:* nothing yet. Depreciation will charge the cost over the years of use.
- *Cash flow:* investing (18,000), because it bought a long-term asset.
- *Check:* $0 = 0 + 0$ ✓

**Event D, customer advance.** A customer pays $6,000 now for desks Cedar will deliver next month.

- *Balance sheet:* cash +6,000 and deferred revenue +6,000, because Cedar owes the customer desks.
- *Income statement:* nothing, because nothing has been delivered.
- *Cash flow:* operating +6,000, because it is cash from a customer.
- *Check:* $+6{,}000 = +6{,}000 + 0$ ✓

#### All footprints together

| Balance-sheet item | Start | A | B | C | D | End |
| --- | --- | --- | --- | --- | --- | --- |
| Cash | 20,000 |  | +25,000 | (18,000) | +6,000 | 33,000 |
| Receivables | 0 | +12,000 |  |  |  | 12,000 |
| Inventory | 30,000 | (7,000) |  |  |  | 23,000 |
| Equipment | 50,000 |  |  | +18,000 |  | 68,000 |
| **Total assets** | **100,000** | **+5,000** | **+25,000** | **0** | **+6,000** | **136,000** |
| Accounts payable | 10,000 |  |  |  |  | 10,000 |
| Deferred revenue | 0 |  |  |  | +6,000 | 6,000 |
| Loan | 20,000 |  | +25,000 |  |  | 45,000 |
| Equity | 70,000 | +5,000 |  |  |  | 75,000 |
| **Total liabilities and equity** | **100,000** | **+5,000** | **+25,000** | **0** | **+6,000** | **136,000** |

| Income statement | $ | Cash-flow statement | $ |
| --- | --- | --- | --- |
| Revenue | 12,000 | Operating (D) | +6,000 |
| Cost of goods sold | (7,000) | Investing (C) | (18,000) |
|  |  | Financing (B) | +25,000 |
| **Profit** | **5,000** | **Change in cash** | **+13,000** |

**Read the result.** Profit was $5,000 and cash rose $13,000, yet the profitable sale supplied none of that cash. Without the loan, cash would have *fallen* by $12,000. **Net profit is not the same as cash generated.**

### Faded Example

Continue from Cedar's ending balances.

> [!question] Fill the missing footprints
>
> - **E:** A customer pays $4,000 of the amount owed from Event A.
> - **F:** Cedar delivers half of the desk order from Event D. Those desks cost Cedar $1,800.
> - **G:** Cedar repays $5,000 of the amount borrowed and also pays $500 of interest, the lender's charge.
>
| Event | Balance-sheet changes | Income statement | Cash flow | Balances? |
| --- | --- | --- | --- | --- |
| E | Cash +4,000; receivables (4,000) | ? | ? | ? |
| F | ? | Revenue 3,000; cost of goods sold (1,800) | ? | ? |
| G | ? | ? | ? | ? |
>
> After filling the table, find ending total assets.

> [!check]- Answer & Why
>
| Event | Balance-sheet changes | Income statement | Cash flow | Check |
| --- | --- | --- | --- | --- |
| E | Cash +4,000; receivables (4,000) | None | Operating +4,000 | 0 = 0 + 0 |
| F | Deferred revenue (3,000); inventory (1,800); equity +1,200 | Revenue 3,000; cost (1,800) | None | (1,800) = (3,000) + 1,200 |
| G | Cash (5,500); loan (5,000); equity (500) | Interest expense (500) | Financing (5,000); operating (500) | (5,500) = (5,000) + (500) |
>
> - **E is not new revenue.** The sale was counted in Event A. Counting it again would record one sale twice.
> - **F earns revenue without cash.** The cash arrived in Event D, and delivery now reduces what Cedar owes the customer.
> - **G has two different parts.** Repaying borrowed money settles a liability and is not an expense. Interest is an expense. US GAAP places interest paid in operating cash flow; international standards (IFRS) can place it differently.
>
> **Ending total assets:** cash 31,500 + receivables 8,000 + inventory 21,200 + equipment 68,000 = **$128,700**. Liabilities of 53,000 plus equity of 75,700 give the same total.

### Boundary Conditions & Failure Modes

#### Not every happening is recorded

A customer signing an order, with no payment and no delivery, generally creates no entry. Start the procedure only when something has been exchanged, earned, used up or otherwise must be recorded.

#### Equity can change without profit

If an owner puts $10,000 into the business, cash and equity both rise. It is a financing cash flow, not revenue.

#### A balanced result can still be wrong

| Error | Does it balance? | Why |
| --- | --- | --- |
| Only one side of a loan is entered | No | An asset rose with no matching claim |
| A loan is recorded as revenue | **Yes** | Cash and equity both rise, so profit is falsely inflated |
| Equipment is recorded as an expense | **Yes** | Cash and equity both fall, so profit is understated |
| A sale is invented | **Yes** | Fake receivables match fake equity |

The check tests arithmetic agreement. To test truth, ask for evidence: a loan agreement, proof of delivery, or a supplier invoice.

#### Following the rules still leaves judgment

Suppose customers owe $100,000. A bad-debt allowance of 5\% lowers profit and receivables by $5,000 when first recorded. An estimate of 2% lowers them by only $2,000.

Both versions balance, and the second shows $3,000 more profit. Accounting standards require a supportable estimate, but there can be room within that requirement. A company can use that room to flatter profit, so compliance alone does not rule out manipulation. An unsupported or deliberately false estimate breaks the rules.

#### Growth does not repair a losing sale

A retailer buys each item for $10 and sells it for $8. Selling 1,000 items gives $8,000 of revenue and a $2,000 loss. Selling 3,000 gives $24,000 of revenue and a $6,000 loss.

Every sale can be traced and balanced correctly. Revenue has tripled, and so has the loss.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace a month  
> Northgate Retail has four events:
>
> 1. It buys a $30,000 van, paying the dealer $10,000 cash and promising the dealer the remaining $20,000 later.
> 2. It sells goods for $8,000 cash. The goods cost $5,000.
> 3. It receives a $700 electricity bill for this month, payable next month.
> 4. It pays $2,400 rent for future months.
>
> Find profit, cash flow by section, and the changes in assets, liabilities and equity.

> [!check]- Answer & Why
>
| Event | Assets | Liabilities | Equity | Cash flow |
| --- | --- | --- | --- | --- |
| 1 | Equipment +30,000; cash (10,000) | Owed to dealer +20,000 | 0 | Investing (10,000) |
| 2 | Cash +8,000; inventory (5,000) | 0 | +3,000 | Operating +8,000 |
| 3 | 0 | Accrued expense +700 | (700) | None |
| 4 | Cash (2,400); prepaid rent +2,400 | 0 | 0 | Operating (2,400) |
>
> - **Profit:** 8,000 − 5,000 − 700 = **$2,300**.
> - **Cash flow:** operating +5,600, investing (10,000), financing 0, for a change of **(4,400)**.
> - **Balance:** assets +23,000 = liabilities +20,700 + equity +2,300.
>
> The dealer's $20,000 never passed through Northgate's cash, so it is not a cash-flow line. The electricity was used now, while the rent covers later months.

> [!question] Problem 2: Find the error  
> A business borrowed $12,000, collected $5,000 already owed by a customer, and made a $9,000 credit sale of goods costing $6,000.
>
> A clerk reports these changes: cash +17,000, receivables +14,000, inventory (6,000), loan +12,000, equity +3,000.
>
> Use the balance check to find the mistake.

> [!check]- Answer & Why  
> Assets changed by +25,000, but liabilities plus equity changed by +15,000. The gap is 10,000.
>
> A gap equal to **twice** an amount suggests that amount was entered in the wrong direction. Half of 10,000 is 5,000, the collection. The clerk added it to receivables instead of subtracting it.
>
> Receivables should change by +9,000 − 5,000 = +4,000. Assets then change by +15,000, which balances. The "twice" pattern is a clue, so confirm it against the events.

> [!question] Transfer: The subscription company  
> Orbit sells scheduling software by subscription. On the first day of the month, customers pay $24,000 for 12 equal months of service. Orbit delivers the first month and pays $1,500 to run its computer servers for that month.
>
> A draft report shows $24,000 of revenue and $22,500 of profit. It balances.
>
> Is it right? What would the correct three footprints be at month-end?

> [!check]- Answer & Why  
> It is wrong. Orbit has earned only one month: 24,000 ÷ 12 = $2,000.
>
| Statement | Correct month-end result |
| --- | --- |
| Income statement | Revenue 2,000 − server cost 1,500 = profit 500 |
| Balance-sheet changes | Cash +22,500 = deferred revenue +22,000 + equity +500 |
| Cash-flow statement | Operating +22,500 |
>
> The draft treats 22,000 of undelivered service as profit instead of a liability. It still balances because the same 22,000 was moved from liabilities into equity.
>
> Operating cash is +22,500 in both versions, so cash will not expose the error. Compare the revenue with what was actually delivered. Recording the full year's payment as revenue now breaks revenue recognition rules.

### Retention Anchors

**Decision triggers.** For every event, ask in order:

1. What balance-sheet amounts changed?
2. Was value earned or used up now?
3. Did cash move, and for what kind of activity?
4. Do the changes balance?

**Invariants**

- Every recorded event changes at least two amounts.
- $\Delta\text{Assets} = \Delta\text{Liabilities} + \Delta\text{Equity}$.
- The cash change on the balance sheet matches the event's total cash-flow lines.
- An event need not appear on all three statements.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "We borrowed, so we made money." | Cash and debt rose; borrowing itself creates no profit. |
| "Profit rose, so cash rose." | Profit and cash answer different questions. |
| "Each transaction goes on one statement." | One event can leave footprints on all three. |
| "It balances, so it is right." | Balanced entries can use the wrong amount, category or period. |
| "Sales are growing, so the business works." | Check what each sale earns after its costs. |
