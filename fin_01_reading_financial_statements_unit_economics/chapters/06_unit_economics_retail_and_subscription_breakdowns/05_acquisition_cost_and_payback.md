## Acquisition Cost and Payback

### Advance Organizer

**Goal.** Work out what a company pays to win a customer, how many months that money takes to come back, and how much cash disappears in the meantime.

**Three refreshers:**

- **Subscriptions and the Leaky Bucket:** the churn rate is the share of customers lost per period, and average customer lifetime is about 1 ÷ churn rate.
- **Contribution Margin and Break-Even:** contribution is price minus variable cost, the amount a sale leaves toward fixed costs and profit.
- **Investing, Financing, and Free Cash Flow:** free cash flow is operating cash flow minus capital expenditure.

**When this applies.** Use it when a company spends money to win customers who then pay repeatedly, such as subscriptions, delivery apps, or online shops with repeat buyers.

**The puzzle to solve.** A company's revenue and customer count are both rising, yet its cash is falling. You need to tell whether the cash will come back.

> [!question] Entry Prediction  
> Brewline sells a $30 monthly coffee box. Each box costs $18 to buy, pack, ship, and charge to a card. Brewline spends $60 on sales and marketing for each new subscriber.
>
> 1. How many months until the $60 is back?
> 2. If Brewline signs up twice as many people each month, what happens to its cash in the first months?

> [!check]- Answer & Why
>
> 1. **5 months, not 2.** A box returns only $30 - 18 = 12$ dollars. The other $18 is used up delivering it.
> 2. **Cash falls faster.** Each sign-up costs $60 early and returns it $12 at a time, so more sign-ups mean more money waiting to come back.

### Conceptual Why + Worked Example

#### The three ideas

**Customer acquisition cost (CAC)** is the sales and marketing spend needed to win one new customer. *Sales and marketing* means the cost of finding and persuading buyers.

**Blended vs. paid acquisition.** Some customers arrive through paid efforts such as ads. Others are **organic**: they come through referrals, unpaid search, or word of mouth.

- **Blended CAC** divides spend by *all* new customers.
- **Paid CAC** divides spend by only the customers that paid efforts brought in.

**Acquisition payback period** is the number of months of contribution needed to recover CAC.

$$
\text{CAC} = \frac{\text{acquisition spend}}{\text{new customers}} \qquad \text{Payback months} = \frac{\text{CAC}}{\text{monthly contribution per customer}}
$$

#### Brewline's quarter (3 months)

| Item | Amount |
| --- | --- |
| Paid ads | $120,000 |
| Marketing team salaries | $45,000 |
| Marketing software and agency fees | $15,000 |
| **Total sales and marketing** | **$180,000** |
| Subscribers at start | 7,300 |
| New from paid ads | 1,500 |
| New organic | 1,500 |
| Subscribers lost | (1,200) |
| **Subscribers at end** | **9,100** |
| Price per month | $30 |
| Variable cost per box | $18 |
| Average customer lifetime | 20 months |

#### Steps 1 to 3: compute CAC

**Step 1: gather all the acquisition spend: $180,000.** *Why:* ads do not run themselves. Leaving out salaries and tools makes each customer look cheaper than it was.

**Step 2: count gross new customers: 3,000.** *Why:* the spend bought every new sign-up, including those that only replaced lost ones. Using the net increase ($9{,}100 - 7{,}300 = 1{,}800$) would mix churn into CAC.

**Step 3: divide both ways.**

$$
\text{Blended CAC} = \frac{180{,}000}{3{,}000} = \$60 \qquad \text{Paid CAC} = \frac{180{,}000}{1{,}500} = \$120
$$

*Why charge everything to paid customers:* this unit assumes the team and tools exist to run paid campaigns. If a company splits the cost differently, ask for the rule.

#### Steps 4 to 6: compute payback

**Step 4: find monthly contribution:** $30 - 18 = \$12$. *Why:* only contribution is free to repay CAC.

**Step 5: divide.**

| Basis | CAC | Payback |
| --- | --- | --- |
| Blended | $60 | $60 / 12 = 5$ months |
| Paid | $120 | $120 / 12 = 10$ months |

**The revenue trap.** $60 / 30 = 2$ months is wrong. After 2 months Brewline has collected $60 of revenue but spent $36 on boxes. Only $24 has come back, and $36 is still missing.

**Step 6: compare with customer lifetime.** Paid payback of 10 months is inside the 20-month average lifetime. The simple formula assumes the customer stays, so departures make real recovery slower than 10 months.

#### Step 7: trace it through the three statements

```mermaid
flowchart LR
    S["Acquisition spend"] --> IS["Income statement: expense up, profit down"]
    S --> CF["Cash-flow statement: operating cash flow down"]
    IS --> RE["Balance sheet: retained earnings down"]
    CF --> CASH["Balance sheet: cash down"]
    S --> NEW["New customers join"]
    NEW --> M["Contribution arrives month by month"]
    M -->|slowly refills| CASH
```

Advertising and salaries are generally expensed as they are incurred. Management may call them an "investment", but the cash leaves through **operating** cash flow, so free cash flow takes the full hit now.

#### Step 8: see the cash dip

Suppose Brewline signs 500 paid customers every month at $120 each. Assume the first $12 arrives at the end of the joining month, nobody leaves, and other fixed costs are ignored.

Each month, the spend is $500 \times 120 = \$60{,}000$. Contribution grows by $6,000 a month as customers accumulate.

| Month | Contribution | Spend | Monthly cash | Running total |
| --- | --- | --- | --- | --- |
| 1 | $6,000 | $60,000 | ($54,000) | ($54,000) |
| 3 | $18,000 | $60,000 | ($42,000) | ($144,000) |
| 6 | $36,000 | $60,000 | ($24,000) | ($234,000) |
| 10 | $60,000 | $60,000 | $0 | ($270,000) |
| 14 | $84,000 | $60,000 | $24,000 | ($210,000) |
| 19 | $114,000 | $60,000 | $54,000 | $0 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img">  
<title>Cumulative cash dip at two acquisition speeds (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<line x1="80" y1="70" x2="600" y2="70" stroke-width="1" />  
<line x1="80" y1="15" x2="80" y2="300" stroke-width="1" />  
<line x1="340" y1="70" x2="340" y2="300" stroke-width="1" stroke-dasharray="2 4" />  
<polyline stroke-width="3" points="80,70 132,110.8 184,142 236,163.6 288,175.6 314,178 340,178 392,170.8 444,154 496,127.6 548,91.6 574,70 600,46" />  
<polyline stroke-width="3" stroke-dasharray="9 5" points="80,70 132,151.6 184,214 236,257.2 288,281.2 314,286 340,286 392,271.6 444,238 496,185.2 548,113.2 574,70 600,22" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="72" y="74" text-anchor="end">0</text>  
<text x="72" y="182" text-anchor="end">-270k</text>  
<text x="72" y="290" text-anchor="end">-540k</text>  
<text x="80" y="318" text-anchor="middle">Month 0</text>  
<text x="340" y="318" text-anchor="middle">Month 10</text>  
<text x="574" y="318" text-anchor="middle">Month 19</text>  
<text x="340" y="168" text-anchor="middle">500 per month (solid)</text>  
<text x="340" y="304" text-anchor="middle">1,000 per month (dashed)</text>  
</g>  
</svg>

At 1,000 sign-ups a month, the dip doubles to $540,000. The turning points stay at months 10 and 19. This is **The Growth Trap** again: healthy-looking units can still run a company out of cash.

With a whole-number payback of $P$ months, $N$ new paid customers a month, and monthly contribution $c$:

$$
\text{Deepest dip} = N \times c \times \frac{P(P-1)}{2}
$$

For Brewline: $500 \times 12 \times 45 = \$270{,}000$. A longer payback deepens the dip much faster than in proportion.

#### Step 9: price the *extra* customers

Next quarter, Brewline doubles its spend.

| Measure | This quarter | Next quarter |
| --- | --- | --- |
| Sales and marketing | $180,000 | $360,000 |
| New paid | 1,500 | 2,400 |
| New organic | 1,500 | 1,500 |
| Blended CAC | $60 | $92.31 |
| Paid CAC | $120 | $150 |

The extra $180,000 bought only 900 extra customers:

$$
\frac{360{,}000 - 180{,}000}{3{,}900 - 3{,}000} = \$200 \text{ each, a payback of } 16.7 \text{ months}
$$

**A low blended CAC does not show that more growth will be cheap.** Organic sign-ups stayed flat, and the extra ad money bought costlier customers. The old $60 average hid a $200 price for growth.

### Faded Example

TaskHarbor sells a software subscription.

| Quarterly item | Amount |
| --- | --- |
| Sales and marketing | $480,000 |
| Customers at start | 2,000 |
| Customers lost | 100 |
| Customers at end | 2,700 |
| New customers who were organic | 300 |
| Price per month | $100 |
| Variable cost per customer per month | $20 |
| Average customer lifetime | 60 months |

> [!question] Fill the missing steps
>
> 1. New customers = end − start + lost = ______
> 2. Blended CAC = ______ and paid CAC = ______
> 3. Monthly contribution = ______
> 4. Blended payback = ______ and paid payback = ______
> 5. TaskHarbor plans to sign 200 paid customers a month at the same paid CAC. Deepest dip = ______
> 6. Which payback should guide that plan, and why?

> [!check]- Answer & Why
>
> 1. $2{,}700 - 2{,}000 + 100 = 800$. The roll-forward recovers gross sign-ups. The net increase of 700 would overstate CAC.
> 2. Blended: $480{,}000 / 800 = \$600$. Paid: $480{,}000 / 500 = \$960$.
> 3. $100 - 20 = \$80$.
> 4. Blended: $600 / 80 = 7.5$ months. Paid: $960 / 80 = 12$ months.
> 5. $200 \times 80 \times \frac{12 \times 11}{2} = \$1{,}056{,}000$, reached around months 11 and 12.
> 6. **Paid, at least.** The plan adds paid customers, and spending more does not automatically add organic ones. Extra customers may cost more than $960, so test that too. Payback is well inside 60 months, but the company still needs cash to survive the dip.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Contribution is zero or negative | There is no payback | Fix the unit before adding volume |
| Customers leave | Simple payback is too optimistic | Compare with lifetime; if payback is as long or longer, the spend is not recovered on average |
| Annual plan paid upfront | Cash returns before revenue is earned | Show cash timing separately; the unearned part is deferred revenue |
| Customers pay late | Cash returns after contribution is earned | Add the collection delay |
| Spend this period wins customers next period | CAC distorts when spend jumps or drops | Match spend to the sign-ups it produced |
| Free first boxes sit outside marketing | CAC is understated | Add them to CAC once, without counting them twice |
| Marketing also targets existing customers | CAC is overstated | Remove that spend if it is disclosed |
| Some sales commissions are recorded as an asset | The period's expense differs from its spend | Use the commissions actually incurred |

#### Statement red flags

- **Accounting compliance does not certify CAC.** Neither GAAP nor IFRS defines it. Compliant statements can sit beside a company-made CAC that leaves out salaries, so recompute it.
- **A profit jump after marketing is cut** does not prove growth was economic. The cost stops at once while existing customers keep contributing.
- **Sales and marketing rising faster than new customers** means CAC is climbing, even if revenue looks strong.

### Exit Check (Unassisted Problem & Transfer)

PetPantry sells pet food by subscription. Amounts in this table and the next are in **thousands of dollars**.

| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 6,000 | 10,800 |
| Cost of goods sold | 3,000 | 5,400 |
| Fulfillment and payment costs (variable) | 1,200 | 2,160 |
| Sales and marketing | 900 | 3,600 |
| General and administrative | 800 | 1,000 |
| **Operating profit** | **100** | **(1,360)** |

| Year 2 cash flow (no interest, tax, or financing) | Amount |
| --- | --- |
| Net loss | (1,360) |
| Depreciation | 100 |
| Increase in deferred revenue | 500 |
| Increase in accounts payable | 300 |
| Increase in inventory | (240) |
| **Operating cash flow** | **(700)** |
| Capital expenditure | (200) |
| **Free cash flow** | **(900)** |
| Cash: opening 2,000, closing | 1,100 |

| Unit metrics | Year 1 | Year 2 |
| --- | --- | --- |
| New paid customers | 9,000 | 24,000 |
| New organic customers | 6,000 | 6,000 |
| Monthly revenue per customer | $50 | $50 |
| Monthly churn rate | 9% | 9% |

> [!question] Unassisted problem
>
> 1. For Year 2, find blended CAC, paid CAC, and the cost of each *extra* customer compared with Year 1. Find the payback for each.
> 2. The chief executive says: "Revenue is up 80%. CAC pays back in 8 months and customers stay about 11. Double the spend." Judge this.
> 3. Why is the free cash outflow smaller than the operating loss? Does that improve acquisition payback?
> 4. A separate new program would add 1,000 paid customers a month at $180 each. Ignoring churn for the dip calculation, can current cash carry it?

> [!check]- Answer & Why  
> **1.** Contribution margin is $(10{,}800 - 5{,}400 - 2{,}160)/10{,}800 = 30\%$, so each customer contributes $15 a month.
>
| Basis | CAC | Payback |
| --- | --- | --- |
| Blended | $3{,}600{,}000/30{,}000 = \$120$ | 8 months |
| Paid | $3{,}600{,}000/24{,}000 = \$150$ | 10 months |
| Extra | $2{,}700{,}000/15{,}000 = \$180$ | 12 months |
>
> **2.** Reject it. Average lifetime is $1/0.09 \approx 11.1$ months. The extra customers need 12 months, so on average they leave before repaying their cost. The 8-month figure leans on organic customers. Revenue rose 80% while operating profit swung from $100,000 to a $1,360,000 loss.
>
> **3.** Depreciation is non-cash, customers prepaid, and PetPantry had not yet paid some bills. Inventory and capital expenditure partly offset these. None of it changes what a customer costs or contributes. Prepaid orders still have to be filled.
>
> **4.** No. With $P = 12$, the program's dip is $1{,}000 \times 15 \times 66 = \$990{,}000$. If the current outflow of $75,000 a month also continues, 11 months uses another $825,000. The total, $1,815,000, exceeds $1,100,000 in cash. Churn would make it worse, and this program may never recover its spend.

> [!question] Transfer: an online grocer  
> A grocer's revenue has tripled. It spent $90,000 to win 2,000 shoppers. An average order is $40. Per order, goods cost $28, picking and delivery $7, payment fees $1, and discounts $1. Shoppers order twice a month, and 15% leave each month.
>
> Does the growth show that the units work?

> [!check]- Answer & Why  
> **No.**
>
> - CAC is $90{,}000/2{,}000 = \$45$.
> - Contribution per order is $40 - 28 - 7 - 1 - 1 = \$3$, or $6 a month.
> - Payback is $45/6 = 7.5$ months.
> - Average lifetime is $1/0.15 \approx 6.7$ months.
>
> The average shopper leaves before repaying the acquisition cost. Using revenue would give $45/80 \approx 0.6$ months, which looks excellent and is badly wrong. Higher contribution per order, cheaper acquisition, or longer retention would have to come before faster growth.

### Retention Anchors

**Decision triggers**

- "We are growing fast" → ask for CAC, contribution, and payback.
- "Our CAC is low" → ask whether it is blended, and what the extra customers cost.
- "It pays back quickly" → check that the figure uses contribution, then compare it with lifetime.
- "We will spend more" → compare the cash dip with cash on hand and existing cash burn.

**Invariants**

- Payback divides by **contribution**, never revenue.
- Faster acquisition at the same CAC and contribution deepens the dip.
- Profit, cash, and unit economics answer different questions. Read all three.

**Common traps**

- Counting net customer growth as new customers.
- Leaving salaries or sign-up giveaways out of CAC.
- Treating prepaid cash as if it were already earned.
- Treating a short payback as proof the company can afford the wait.
