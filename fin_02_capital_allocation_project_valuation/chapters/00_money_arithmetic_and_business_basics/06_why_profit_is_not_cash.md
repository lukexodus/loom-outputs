## Why Profit Is Not Cash

### Advance Organizer

**Refresher (ch00.it05):** revenue minus operating costs gives operating profit, operating profit divided by revenue gives the margin, and tax is charged on that profit.

This unit asks a new question: **if a business made a profit, is that much more money in its bank account?** Usually not. Any later judgment about whether a purchase or project is affordable depends on telling the two apart.

- **Profit** records what the business *earned* and *used up* during a period.
- **Cash** records money that actually *arrived* and *left*.

All figures below are invented and in **₱ thousands**.

> [!question] Entry Prediction  
> A print shop starts with 150 in cash. Every month it delivers 100 of printing and pays 80 of costs that same month. Its customers pay **two months after delivery**. Ignore tax.
>
> It earns 20 of profit every month. Can it pay all its bills for the first four months? Write down your guess for its lowest cash level.

> [!check]- Answer & Why  
> **No. It is 10 short in month 2**, after "earning" 40 of profit. It pays 80 in each of months 1 and 2 but collects nothing until month 3. The next section traces this line by line.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the timing gap

The **timing gap** is the delay between making a sale and receiving its money. The books here use **accrual accounting**, which counts revenue in the period it is earned, even if the customer has not paid yet. [accountingcoach](https://www.accountingcoach.com/financial-statements/explanation/7)

**Worked Example 1**

1. **Find profit.** Each month: $100 - 80 = 20$. *Why:* the printing was delivered, so the sale counts now.
2. **Find cash in.** Month 1 sales are collected in month 3. *Why:* only payment puts money in the bank.
3. **Find cash out.** 80 each month. *Why:* staff and suppliers do not wait for your customers.
4. **Keep a running count.** Ending cash = starting cash + cash in − cash out.

| Month | Sales | Costs | Profit | Cash in | Cash out | Cash at end |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 80 | 20 | 0 | 80 | **70** |
| 2 | 100 | 80 | 20 | 0 | 80 | **−10** |
| 3 | 100 | 80 | 20 | 100 | 80 | **10** |
| 4 | 100 | 80 | 20 | 100 | 80 | **30** |

A cash level of −10 means a bill goes unpaid unless someone supplies at least 10 more.

**Trace the gap.** After month 2, if profit were cash, the shop would hold $150 + 40 = 190$. It actually has −10. The difference of 200 is exactly two months of sales that customers still owe.

#### Concrete: buying something that lasts

A **long-lived asset** is something bought once and used for more than a year, such as a printer, truck or building.

**Depreciation** spreads such an asset's cost over the periods in which it is used. It is a **non-cash charge**: it lowers profit, but no money is paid to anyone when it is recorded. [sec](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements)

**Worked Example 2**

The shop pays 120 cash for a printer that will last 4 years and then be worth nothing. Each year it collects 200 of sales and pays 140 of costs. Tax is 20% of operating profit.

1. **Spread the cost.** $120 / 4 = 30$ per year. *Why:* each year uses up an equal share. This equal-share method is called **straight-line** depreciation.
2. **Find operating profit.** $200 - 140 - 30 = 30$.
3. **Find tax and profit after tax.** Tax is $0.20 \times 30 = 6$, leaving $24$.
4. **Find the change in cash.** Subtract only what was paid: costs, tax, and the printer when bought.

| Year | Profit after tax | Depreciation | Printer payment | Change in cash |
| --- | --- | --- | --- | --- |
| 1 | 24 | 30 | 120 | $200-140-6-120 = -66$ |
| 2 | 24 | 30 | 0 | $200-140-6 = 54$ |
| 3 | 24 | 30 | 0 | $54$ |
| 4 | 24 | 30 | 0 | $54$ |
| **Total** | **96** | **120** | **120** | **96** |

Over the printer's whole life, total profit equals total cash change here (96). Year by year they differ widely. The printer hits cash all at once but hits profit in four slices.

#### Representational: two records of the same events

```mermaid
flowchart LR
    S["Goods delivered"] -->|"counted now"| P["Profit"]
    S -->|"not yet paid"| R["Money customers owe"]
    R -->|"later, when collected"| C["Cash"]
    A["Buy a long-lived asset"] -->|"money leaves now"| C
    A -->|"cost spread over its life"| D["Depreciation"]
    D -->|"subtracted each period"| P
```

#### Abstract: the invariant rule

Start from profit after tax, then correct for each mismatch:

$$
\begin{aligned}\text{Change in cash} ={}& \text{Profit after tax} - \text{Increase in money customers owe} \\ &+ \text{Depreciation} - \text{Spending on long-lived assets}\end{aligned}
$$

- **Money customers owe** (accountants call it *receivables*): if it rises, some profit has not arrived as cash. If it falls, you collected old sales, and subtracting a negative adds cash.
- **Depreciation is added back** because it was subtracted to get profit but was never paid.
- **Asset spending is subtracted** because it was paid but not fully charged against this period's profit.

Check month 2 of Example 1: $20 - 100 + 0 - 0 = -80$, and cash did fall from 70 to −10.

**Boundary:** this short rule assumes other costs and tax are paid in the period they arise. It also leaves out unsold stock, delayed payments to suppliers, new loans, loan repayments and money moving to or from owners. Each of those can widen or narrow the gap.

> [!question] Faded Example  
> A delivery business starts with 100. In month 1 it buys scooters for 90, used over 18 months. Each month it delivers 50 of services, collected **one month later**, and pays 35 of costs. Ignore tax.
>
> Month 1 is done for you: depreciation $= 90/18 = 5$, profit $= 50-35-5 = 10$, cash $= 100+0-35-90 = -25$.
>
> Find cash at the end of months 2 and 3. How much extra money does the business need, and by when?

> [!check]- Answer & Why
>
> - Month 2: $-25 + 50 - 35 = -10$
> - Month 3: $-10 + 50 - 35 = 5$
>
> It needs **at least 25, available in month 1**. Depreciation of 5 never appears in the cash count because the full 90 was already paid. The first month's sales arrive in month 2.

### First-Principles Mechanism & Misconceptions

Profit and cash answer different questions, so they use different trigger events.

| Event | Affects profit when | Affects cash when |
| --- | --- | --- |
| Sale on credit | goods or service delivered | customer pays |
| Asset purchase | asset is used, through depreciation | seller is paid |

The U.S. securities regulator's beginner guide makes the same distinction: an income statement can show a profit, while a cash flow statement shows whether cash was generated. [sec](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements)

#### Misconception 1: "Depreciation is money paid out each year"

> [!question] Predict  
> In year 2 of Example 2, the books show 30 of depreciation. How much money leaves the bank because of that line?

> [!check]- Answer & Why  
> **Refute:** none is paid to anyone. Year 2 payments are 140 of costs and 6 of tax. The printer's 120 left in year 1.
>
> **Repair:** depreciation is a *record* of using up something already paid for. Counting both the 120 purchase and the later 30 charges as cash would count the printer twice.

Depreciation can still affect cash **indirectly**. In Example 2, it lowers taxable profit from 60 to 30, cutting tax from 12 to 6. That saving comes from paying less tax; the depreciation entry itself brings in no money. **[Simplification]** This unit lets tax use the same depreciation as the books. Actual tax rules can differ.

#### Misconception 2: "A profitable firm cannot run short of cash"

> [!question] Predict  
> The print shop in Example 1 doubles its business: 200 of sales and 160 of costs each month, same two-month delay, same 150 starting cash. Does doubling profit solve its problem?

> [!check]- Answer & Why  
> **Refute:** it gets worse. Month 1 ends at $150 - 160 = -10$, one month earlier than before. By month 2 it is at −170.
>
> **Repair:** under these payment terms, growth means paying for more work before collecting for it. Debt is a fixed promised claim: a lender due on Friday needs cash on Friday, not a record of profit.

### Contrasting Cases

| Case | What happens in the period | Profit after tax | Change in cash | Cause of the gap |
| --- | --- | --- | --- | --- |
| **A. Builder** | All sales collected; depreciation 20; buys excavator for 200 | 40 | $40+20-200=-140$ | Asset spending, partly offset by depreciation |
| **B. Gym, January** | Collects 120 for a year of membership; earns 10 this month; pays 7 of costs | 3 (tax ignored) | $120-7=113$ | Timing, in reverse: cash comes first |
| **C. Old factory** | Collects 100; pays 80; depreciation 30; no tax | −10 | +20 | Depreciation is non-cash |
| **Non-example: stall** | Collects 90 at once; pays 100; no assets | −10 | −10 | No gap: it is selling below cost |

- **B is not free money.** The gym must still pay to serve members in the months ahead. The rule above covers customers who owe *you*; here you owe customers service.
- **C is not necessarily healthy.** Its cash is positive now, but replacing worn equipment will require payment.
- **The stall** can run out of cash, but faster collection of sales it already collects instantly cannot help. Its problem is the loss.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, name the two sources of profit–cash gaps taught here. Why is depreciation added back to profit?

> [!check]- Answer & Why  
> The two sources are **timing** (when sales are collected) and **spending on long-lived assets**, whose cost reaches profit gradually as depreciation. Depreciation is added back because it reduced profit without any matching payment in that period. Adding it back reverses a subtraction; it creates no money.

> [!question] 2. Discrimination  
> Which is the main issue for each firm: timing, asset spending, or an actual loss?
>
> 1. A supplier has rising profit, but clients now take 90 days to pay instead of 30.
> 2. A clinic collects instantly, earns a profit, and has just bought a scanner outright.
> 3. A café collects instantly, buys no assets, and pays more in costs than it sells.

> [!check]- Answer & Why
>
> 1. **Timing:** more earned revenue is waiting to be collected.
> 2. **Asset spending:** the scanner is paid now and charged to profit over its life.
> 3. **Actual loss:** neither faster collection nor spreading an asset's cost explains it.

> [!question] 3. Novel transfer: repair a broken business case  
> A spreadsheet proposes a new machine costing 160, used for 4 years. Tax is ignored. The analyst says, "Year 1 shows a profit, so we need no funding."
>
| Row | A: Year | B: Revenue | C: Cash costs | D: Depreciation | E: Asset spending | F: Owed by customers at year-end | G: Profit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 1 | 300 | 230 | 40 | 160 | 60 | 30 |
| 3 | 2 | 500 | 380 | 40 | 0 | 125 | 80 |
>
> The analyst's cash column uses `=G2`. Nothing was owed before Year 1. Write correct formulas for H2 and H3, then find the smallest starting cash that covers both years, judged at year-ends.

> [!check]- Answer & Why
>
> - H2: `=G2+D2-E2-F2`, giving $30+40-160-60=-150$
> - H3: `=G3+D3-E3-(F3-F2)`, giving $80+40-0-65=55$
>
> The project needs **at least 150** of starting cash. The running change is −150 after Year 1 and −95 after Year 2. In H3, only the *increase* in money owed is subtracted. Year-end totals could also hide a deeper shortage during a year.

> [!question] 4. Spiral link to ch00.it05  
> A firm has revenue of 400 and a 25% operating margin, already after 30 of depreciation. Tax is 20%. The money customers owe rises by 50, and the firm buys equipment for 90. Under the unit's boundary conditions, what is the change in cash?

> [!check]- Answer & Why  
> Operating profit is $0.25 \times 400 = 100$. Tax is 20, so profit after tax is 80.
>
> $$
> 80 - 50 + 30 - 90 = -30
> $$
>
> A healthy margin does not guarantee rising cash. Margin measures profit per peso of revenue, not collection speed or asset payments.

### Retention Anchors

**Primitives**

- **Timing gap:** a sale and its payment can fall in different periods.
- **Long-lived asset spending:** money may leave long before the cost finishes reaching profit.
- **Depreciation:** a non-cash charge that spreads an asset's cost.

**Causal edges**

- Customers owe more → cash falls behind profit.
- Asset bought outright → cash drops now; profit absorbs the cost later.
- Growth while paying before collecting → a larger cash need.

**Refuted**

- ~~Depreciation is paid out each year.~~ It records use; it can affect tax, but is not itself a payment.
- ~~Profit means the firm cannot run out of cash.~~ Bills depend on cash available on the due date.

**Sources for the accounting definitions:** [SEC, Beginners' Guide to Financial Statements](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements); [AccountingCoach, Financial Statements](https://www.accountingcoach.com/financial-statements/explanation/7). The examples and their arithmetic are constructed for this unit.
