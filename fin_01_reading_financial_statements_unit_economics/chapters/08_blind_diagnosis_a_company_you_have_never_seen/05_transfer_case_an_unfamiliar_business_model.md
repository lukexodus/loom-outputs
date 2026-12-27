## Transfer Case: An Unfamiliar Business Model

### Advance Organizer

**Goal.** You will diagnose a company that sells a device together with a long service contract. You will choose what to measure, pick the tools that fit, and defend a verdict that says what would overturn it.

**Prerequisite refresher (ch08.it04).** In the hypergrowth subscription case, you ranked findings by severity, weighed rival explanations, and stated your confidence and missing evidence.

**When this procedure applies.** Use it when no familiar template fits: the company mixes a product and a service, cash arrives on a different schedule from the work, or contracts run for years.

This unit adds two skills:

- **Adapting the unit to a new model:** deciding what "one piece of this business" is before calculating anything.
- **Answering the strongest counter-reading:** building the best case *against* your verdict, then naming the evidence that would settle it.

All companies here are invented teaching cases, and money is in US dollars.

---

### The anomaly

ColdLink installs temperature sensors in pharmacy and restaurant fridges and monitors them. Each customer signs a 48-month contract that cannot be cancelled, pays nothing up front, and pays $100 a month. Its headline results look excellent:

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Revenue | 1,680 | 5,280 |
| Operating profit | (210) | 720 |

Operating profit covers 2026 interest of 100 more than seven times. Revenue is recorded for the sensor kit as soon as it is installed.

> [!question] Entry Prediction
>
> 1. Was cash from operations in 2026 positive or negative?
> 2. Name one tool from the subscription case that could mislead you here.

> [!check]- Answer & Why
>
> 1. **Negative: (1,960).** ColdLink books a large part of each contract on day one but collects it over 48 months. Profit records what was earned; cash records what arrived.
> 2. **Monthly recurring revenue.** Part of the $100 is an installment for a box already delivered. Treating all of it as repeating service income overstates the service business.
>
> If you predicted positive cash because profit was positive, that is the trap the Profitable Wholesaler (ch01.it01) fell into.

---

### Conceptual Why + Worked Example

```mermaid
flowchart TD
    A["1. Map what is delivered and paid, and when"] --> B["2. Choose the unit"]
    B --> C["3. Trace one unit: profit and cash"]
    C --> D["4. Choose tools: keep, change or drop"]
    D --> E["5. Link the three statements"]
    E --> F["6. Test cost behavior and accounting choices"]
    F --> G["7. Verdict and strongest counter-reading"]
    G --> H["State what would overturn it"]
```

#### Step 1: Map the promises and the payments

*Why first:* every later choice depends on the gap between delivering and collecting.

| Promise | When delivered | When paid | When booked as revenue |
| --- | --- | --- | --- |
| Sensor kit | Day one | Over 48 months | Day one: $2,880 |
| Monitoring | Over 48 months | Over 48 months | $40 each month |

ColdLink has split the $4,800 contract into $2,880 for the kit and $1,920 for monitoring. So of each $100 received, $40 pays for this month's service and $60 repays the kit.

(Simplification: actual accounting standards would also trim the up-front figure to reflect the years of waiting, and record the difference later as interest income. This case leaves that out.)

#### Step 2: Choose the unit

| Candidate unit | Verdict | Why |
| --- | --- | --- |
| One kit sale | Reject | Ignores service cost and late payment |
| One subscriber-month | Reject | Hides the large spending at the start |
| The whole company | Use later | Mixes old and new customers |
| **One 48-month contract** | **Choose** | Holds the full promise, cost and payment pattern |

As in "Revenue Tripled, Losses Tripled" (ch06.it01), the unit must show whether *one more* of the thing the company sells helps or hurts.

#### Step 3: Trace one contract

| Item | Amount |
| --- | --- |
| Kit, paid at signing | (1,800) |
| Installation, paid at signing | (200) |
| Customer acquisition cost (advertising and sales pay) | (400) |
| Monthly payment less $15 running cost | +85 a month |

- **Acquisition payback** (months until cash spent is recovered): $2{,}400 \div 85 = 28.2$, so during month 29.
- **48-month cash:** $85 \times 48 - 2{,}400 = 1{,}680$, ignoring shared overhead.
- **Lifetime value to acquisition cost:** value before acquisition cost is $4{,}080 - 2{,}000 = 2{,}080$, and $2{,}080 \div 400 = 5.2$.

A ratio of 5.2 looks strong. It does not show that $2,400 goes out first. These totals also count a dollar in month 48 the same as a dollar today, which flatters long contracts.

Booked profit starts differently. On day one it is $2{,}880 - 2{,}000 - 400 = +480$, then rises by $40 - 15 = 25$ a month.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>(svg_diagram) One contract: booked profit versus cash over 48 months</title>  
 <rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
 <line x1="60" y1="150" x2="600" y2="150" stroke="`#888888`" stroke-width="1" />  
 <line x1="60" y1="30" x2="60" y2="300" stroke="`#888888`" stroke-width="1" />  
 <line x1="60" y1="121" x2="588" y2="49" stroke="`#1f5fbf`" stroke-width="3" />  
 <line x1="60" y1="294" x2="588" y2="49" stroke="`#c2410c`" stroke-width="3" stroke-dasharray="8 4" />  
 <line x1="68" y1="123" x2="68" y2="288" stroke="`#444444`" stroke-width="1.5" stroke-dasharray="3 3" />  
 <circle cx="371" cy="150" r="5" fill="`#c2410c`" />  
 <text x="80" y="102" font-size="14" fill="`#1f5fbf`">Booked profit (starts +480)</text>  
 <text x="96" y="300" font-size="14" fill="`#c2410c`">Cash (starts -2,400)</text>  
 <text x="78" y="210" font-size="13" fill="`#222222`">Day-one gap: 2,880 owed</text>  
 <text x="380" y="170" font-size="13" fill="`#222222`">Month 29: cash recovered</text>  
 <text x="500" y="35" font-size="13" fill="`#222222`">Both end 1,680</text>  
 <text x="14" y="154" font-size="13" fill="`#222222`">0</text>  
 <text x="54" y="322" font-size="13" fill="`#222222`">Month 0</text>  
 <text x="560" y="322" font-size="13" fill="`#222222`">Month 48</text>  
</svg>

**Invariant:** in this case, total profit and total cash for a finished contract are equal. Accounting changes the *timing*. The vertical gap is the **unbilled receivable**: money booked as earned but not yet billed to the customer.

#### Step 4: Choose the tools

| Tool | Decision | What it shows here |
| --- | --- | --- |
| Gross margin | **Change:** split it | Kit: 30.6%. Service: 62.5%. The blended 36.4% hides two businesses |
| Days sales outstanding | **Change meaning** | $3{,}960 \div 5{,}280 \times 365 \approx 274$ days. This reflects contract design, not necessarily late payers |
| Receivable aging | **Limited** | Amounts not yet billed cannot be overdue. Track what share of each cohort (customers who started together) still pays |
| Recurring revenue | **Change** | Billing is 2,400 a year, but earned service revenue is only 960 |
| Churn (share of customers lost) | **Do not rely on "non-cancellable"** | Customers may still stop paying |
| Days inventory outstanding | Keep | 36.5 days in both years: no sign of a kit pile-up |
| Days payable outstanding | Keep | Up from about 55 to 69 days: suppliers are waiting longer |
| Interest coverage | **Not enough** | 7.2 times uses profit, but debts are paid with cash |
| Same-store sales | Drop | There are no stores |

There is no single checklist for every industry. You keep the questions (does a unit pay back, and can the company survive until it does?) and change the measurements.

#### Step 5: Link the three statements

**Income statement**

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Kit revenue | 1,440 | 4,320 |
| Service revenue | 240 | 960 |
| **Total revenue** | **1,680** | **5,280** |
| Kits and installation | (1,000) | (3,000) |
| Service running cost | (90) | (360) |
| **Gross profit** | **590** | **1,920** |
| Sales and marketing | (200) | (600) |
| Overhead, including depreciation | (600) | (600) |
| **Operating profit** | **(210)** | **720** |
| Interest | (40) | (100) |
| **Net profit** (tax ignored) | **(250)** | **620** |

The case assumes 500 customers signed on 1 January 2025 and 1,500 more on 1 January 2026.

**Balance sheet, 31 December**

| ($ thousands) | 2025 | 2026 |
| --- | --- | --- |
| Cash | 1,200 | 590 |
| Unbilled receivable, due within 12 months | 360 | 1,440 |
| Unbilled receivable, due later | 720 | 2,520 |
| Inventory | 100 | 300 |
| Equipment, net of depreciation | 250 | 300 |
| **Total assets** | **2,630** | **5,150** |
| Accounts payable | 150 | 550 |
| Loan, due 31 December 2027 | 500 | 2,000 |
| Equity | 1,980 | 2,600 |
| **Liabilities + equity** | **2,630** | **5,150** |

**Cash-flow statement, 2026**

| ($ thousands) | Amount | Why |
| --- | --- | --- |
| Net profit | 620 | Starting point |
| Depreciation | 100 | Expense with no cash paid now |
| Unbilled receivable rose | (2,880) | Booked, not collected |
| Inventory rose | (200) | Cash tied up in kits |
| Payables rose | 400 | Payment delayed |
| **Operating cash flow** | **(1,960)** |  |
| Equipment bought | (150) | Investing |
| Borrowing | 1,500 | Financing |
| **Change in cash** | **(610)** | 1,200 falls to 590 |

```mermaid
flowchart LR
    IS["Income statement: net profit 620"] -->|"adds to"| EQ["Balance sheet: equity 1,980 to 2,600"]
    IS -->|"starts"| CF["Cash flow: operating (1,960)"]
    BS["Balance sheet changes"] -->|"adjust profit"| CF
    CF -->|"with investing and financing"| CASH["Balance sheet: cash 1,200 to 590"]
```

Net profit of 620 did **not** produce 620 of cash. Free cash flow (operating cash flow less equipment bought) was $-1{,}960 - 150 = -2{,}110$. ColdLink failed the self-funding test and borrowed to cover part of the gap.

#### Step 6: Test cost behavior and accounting choices

**Fixed and variable.** Kits, installation and acquisition rise with each *new* customer. Running cost rises with each *active* customer. Overhead (600) is fixed within this range, and interest (100) is a fixed charge.

Each active contract earns $25 \times 12 = 300$ a year in service margin. Covering 700 thousand of overhead and interest from service alone takes **2,334 contracts**. ColdLink has 2,000, so its 2026 profit depends on booking new kit sales. Operating profit also rose sharply: of the extra 3,600 of revenue, 930 (25.8%) became extra operating profit. That is the incremental margin, and here it depends on continued kit sales.

**The split.** A note says ColdLink also sells the kit alone for $2,400 and monitoring alone for $50 a month. Over 48 months both are worth $2,400, which points to a 50/50 split instead of 60/40.

| 2026 ($ thousands) | Reported, 60% kit | Restated, 50% kit |
| --- | --- | --- |
| Revenue | 5,280 | 4,800 |
| Operating profit | 720 | 240 |
| Operating cash flow | (1,960) | (1,960) |

Two-thirds of operating profit rests on this one choice. This is revenue pulled forward (ch07.it02).

Following accounting standards does not rule this out. Standards such as GAAP and IFRS require estimates, and estimates leave room for favorable choices. A choice can also break the rules: if kits are regularly sold alone at $2,400, 60% would be hard to defend.

**Missing allowance.** ColdLink records no bad-debt allowance. If 10% of the 3,960 receivable is never collected, the loss is 396, more than half of reported operating profit. A contract that stops at month 24 leaves cash at $-2{,}400 + 85 \times 24 = -360$.

#### Step 7: Verdict and strongest counter-reading

To answer a counter-reading: **state** it at full strength, **concede** what is true, **find** the assumption it rests on, and **name** the deciding evidence.

**State it:** "Each contract makes $1,680. The cash shortfall is only growth spending. Stop selling and cash pours in."

**Concede:** this is largely right. With no new sales in 2027, ColdLink would collect 2,400 while its profit statement showed a loss of 100.

**Test it** (assuming everyone pays and no new kits are bought):

| 2027 cash ($ thousands) | Amount |
| --- | --- |
| Opening cash | 590 |
| Collections | 2,400 |
| Service cost, cash overhead, interest | (960) |
| Supplier bills | (550) |
| **Available for the loan** | **1,480** |
| Loan due | (2,000) |
| **Shortfall** | **(520)** |

Even the friendly scenario cannot repay the loan.

**Severity-ranked verdict**

1. **Critical:** ColdLink needs new funding or a loan extension before December 2027.
2. **High:** faster growth consumes more cash, because each contract takes 29 months to recover.
3. **High:** reported profit depends on a doubtful revenue split.
4. **Open:** there is no evidence yet that customers pay through month 29 and beyond.
5. **Watch:** suppliers are being paid more slowly.

**Conclusion:** the contract can make money if customers keep paying, but the company cannot currently fund itself, and reported profit looks flattered. These facts do not establish fraud.

**Confidence:** high on the funding gap, moderate on the split, low on long-run contract returns.

**What would overturn it:** committed funding that covers the shortfall would remove finding 1. Proof that kits are rarely sold alone, with support for 60%, would weaken finding 3. Heavy payment stoppages in the 2025 cohort would make the verdict worse.

---

### Faded Example: PureTap

PureTap rents water purifiers to offices for $50 a month on 36-month contracts. **PureTap keeps ownership of each machine.** It depreciates each one evenly over 60 months.

**Step 1 (done): unit** = one machine on one 36-month contract.

**Step 2 (done): cash.** At signing: machine 900, installation 100, acquisition 150. Each month: 50 received less 12 servicing = +38.

> [!question] Faded Step A  
> Find the payback month and the total cash over 36 months, assuming the machine is worthless afterwards. What if the office stops paying after month 24?

> [!check]- Answer & Why  
> Payback: $1{,}150 \div 38 \approx 30.3$, so month 31. Over 36 months: $38 \times 36 - 1{,}150 = 218$. Stopping after month 24 gives $38 \times 24 - 1{,}150 = -238$. The margin for error is thin: only about five months after payback.

**Step 3 (done): income statement.** There were 1,000 machines from last year, and 2,000 more were installed on 1 January.

| ($ thousands) | This year |
| --- | --- |
| Revenue | 1,800 |
| Servicing | (432) |
| Depreciation | (540) |
| Installation and acquisition of new contracts | (500) |
| Cash overhead | (200) |
| **Operating profit** (no interest or tax) | **128** |

New machines cost 1,800. Working capital did not change.

> [!question] Faded Step B  
> Find operating cash flow and free cash flow. Why could stopping at operating cash flow mislead you?

> [!check]- Answer & Why  
> Operating cash flow: $128 + 540 = 668$. Free cash flow: $668 - 1{,}800 = -1{,}132$. The machines are capital expenditure, so their purchase appears under investing. Operating cash flow looks healthy while the business consumes cash.

> [!question] Faded Step C  
> Restate operating profit using a 36-month life.

> [!check]- Answer & Why  
> Monthly depreciation becomes $900 \div 36 = 25$. For 3,000 machines for a year, that is 900. Operating profit is $128 - (900 - 540) = -232$. The assumed life turns profit into loss. A life longer than the contract needs evidence.

> [!question] Faded Step D  
> Which ColdLink concern drops out, and what replaces it? Then state PureTap's best defense and the evidence that would decide it.

> [!check]- Answer & Why  
> **Drops out:** the unbilled receivable, because revenue and billing move together. **Replaces it:** how long a machine keeps earning, shown by useful life and reuse.
>
> **Best defense:** "Returned machines go to new customers, so they really last 60 months." That could be true, and it would also improve the unit economics beyond 218.
>
> **Deciding evidence:** the share of returned machines actually reinstalled, their repair cost, and how long they keep running. If few are reused, depreciation is too low.

---

### Boundary Conditions & Failure Modes

| Situation | Why the procedure can break | What to do |
| --- | --- | --- |
| Several unlike businesses reported together | One "average unit" describes none of them | Diagnose each segment separately |
| No cohort or contract data | You cannot test whether customers keep paying | Give a conditional verdict with low confidence |
| Contracts that are easy to cancel | The stated term overstates customer lifetime | Use observed churn and reassess up-front revenue |
| Company sells its receivables (factoring) | Operating cash flow can look stronger | Read the notes and remove the one-time pull of cash |
| Banks and insurers | Debt, interest and cash play different operating roles | Use tools designed for those businesses |
| Very long contracts | Simple lifetime totals ignore the cost of waiting | Say so, and do not rely on lifetime value alone |

---

### Exit Check (Unassisted Problem & Transfer)

#### Unassisted problem: BrightCell

BrightCell installs home batteries. Each customer pays $10,000 at signing for a battery and 10 years of monitoring and maintenance.

- Revenue: $6,000 on installation, then $400 a year.
- Costs per contract: $6,500 battery and installation, $1,000 acquisition, $300 servicing each year.
- Customers: 1,000 signed on 1 January last year and 3,000 on 1 January this year.

| This year ($ thousands) | Amount |
| --- | --- |
| Battery revenue | 18,000 |
| Service revenue | 1,600 |
| Battery and installation cost | (19,500) |
| Servicing | (1,200) |
| Acquisition | (3,000) |
| Overhead | (2,000) |
| **Operating loss** | **(6,100)** |

| Balance sheet ($ thousands) | Start of year | End of year |
| --- | --- | --- |
| Cash | 1,000 | 5,300 |
| Inventory | 4,000 | 4,000 |
| Deferred revenue (paid for, not yet earned) | 3,600 | 14,000 |
| Equity | 1,400 | (4,700) |

There was no investing or financing cash flow, interest or tax.

> [!question] Exit Problem
>
> 1. Choose the unit. Find its cash at signing and its 10-year total.
> 2. Reconcile the operating loss to the change in cash.
> 3. If sales stop next year, how long would the cash last?
> 4. Name one tool that needs changing.
> 5. Give a verdict, answer management's claim that "customers finance our growth," and say what would overturn you.

> [!check]- Answer & Why
>
> 1. **Unit:** one 10-year contract. At signing: $10{,}000 - 6{,}500 - 1{,}000 = +2{,}500$. Lifetime: $2{,}500 - 10 \times 300 = -500$. It brings cash early and loses money overall, before overhead.
> 2. Deferred revenue rose $14{,}000 - 3{,}600 = 10{,}400$. So operating cash flow is $-6{,}100 + 10{,}400 = 4{,}300$, which matches cash rising from 1,000 to 5,300.
> 3. There are no new collections. Cash paid out is $1{,}200 + 2{,}000 = 3{,}200$ a year, so 5,300 lasts about **1.7 years (20 months)**. This assumes overhead stays.
> 4. **Lifetime value to acquisition cost:** value before acquisition is only 500 against a cost of 1,000, so 0.5. Payback from cash looks instant and hides the loss. You must count the remaining obligation. (Cash burn and runway with no new sales is also a valid answer.)
> 5. **Verdict:** serious distress risk hidden by prepayments. Remaining servicing is about 10,500 ($1{,}000 \times 8 \times 300 + 3{,}000 \times 9 \times 300$), against 5,300 of cash. **Concede:** prepayment does provide real funding. **But** that money is already owed as service, and each sale adds a lifetime loss. Revenue growth here does not validate the unit.  
>    **Overturn:** verified cost cuts that make the contract clearly profitable and also cover overhead. To merely break even before overhead, battery plus installation must fall to 6,000, *or* servicing to 250 a year.
>
> Compare with ColdLink: it showed profit while losing cash. BrightCell shows losses while gaining cash. The sign of either one alone does not give the diagnosis.

#### Transfer: a model you have not seen

A company places an $8,000 blood analyzer in a clinic free of charge. The clinic agrees to buy at least 100 test cartridges a month for 60 months. The company keeps $4 per cartridge after cartridge cost. Clinics actually **use** 70 a month on average, and the minimum has never been enforced. In December, shipments to distributors rose 60% above the monthly average, with payment terms stretched from 30 to 180 days.

> [!question] Novel Case  
> What is the unit? Compare promised with actual payback. Identify the red flag, then state a verdict and what would overturn it.

> [!check]- Answer & Why  
> **Unit:** one placed analyzer and its stream of cartridges over 60 months.
>
> **Promised:** $100 \times 4 = 400$ a month, so payback in 20 months. **Actual:** $70 \times 4 = 280$, so $8{,}000 \div 280 \approx 28.6$, during month 29. If usage holds, the 60-month total is $280 \times 60 - 8{,}000 = 8{,}800$, before servicing and overhead.
>
> **Why the tool changes:** actual use per placed analyzer matters more than the contract minimum, because an unenforced promise does not produce cash.
>
> **Red flag:** possible **channel stuffing** (pushing distributors to take goods early). A shipment spike with longer terms can pull sales forward.
>
> **Verdict:** the placed analyzer appears profitable at current use, but December sales are not yet trustworthy.
>
> **Overturn:** usage averaging below about 33 cartridges a month ($8{,}000 \div 60 \div 4$) would fail to recover the analyzer. On December, evidence of matching clinic demand, normal returns and on-time collection would weaken the concern.

---

### Retention Anchors

**Decision triggers**

- Product and service sold together: map delivery, payment and booking separately.
- Profit and operating cash point in different directions: inspect receivables and deferred revenue first.
- Company owns the deployed equipment: check free cash flow and useful life.
- Customers pay in advance: compare cash with the cost of the service still owed.

**Invariants**

- Choose the unit before choosing ratios.
- Profit and cash answer different questions.
- Growth helps only if the unit pays off *and* the company can fund the wait.
- A verdict needs a confidence level and a fact that could change it.

**Error traps**

- "Net profit is positive, so cash is fine." ColdLink: profit 620, operating cash (1,960).
- "Revenue tripled, so the model works." BrightCell's added contracts each lose money.
- "It follows accounting standards, so the number cannot be managed." Estimates can move profit sharply.
- "One checklist fits everyone." ColdLink, PureTap and BrightCell each hide their risk in a different place.
