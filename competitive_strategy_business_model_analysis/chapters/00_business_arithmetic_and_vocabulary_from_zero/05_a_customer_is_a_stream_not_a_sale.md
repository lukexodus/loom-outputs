## A Customer Is a Stream, Not a Sale

### Advance Organizer

**Goal.** By the end you can take a company that earns from repeat customers and work out whether winning one more customer adds money or destroys it.

**What you already have.** A *variable cost* grows with each sale, such as the food in a meal box. A *fixed cost* does not, such as head-office rent. *Contribution* is price minus variable cost: the money a sale leaves to cover fixed costs and then profit.

**When to use this.** Use it when customers pay again and again: subscriptions, apps, delivery services, phone plans, gyms.

**Four new terms**

| Term | Plain meaning |
| --- | --- |
| **Churn rate** | Share of the customers you had at the start of a period who leave during it |
| **Average customer lifetime** | How long a customer stays, on average |
| **Customer lifetime value (LTV)** | Total contribution one customer brings over that stay |
| **Customer acquisition cost (CAC)** | What you spend, on average, to win one new customer |

Start with two invented companies. Both charge $40 a month.

> [!question] Entry Prediction
>
|  | QuickBox (snack boxes sold straight to shoppers) | SteadyShelf (household refills) |
| --- | --- | --- |
| Cost to win a customer | $30 | $120 |
| Variable cost per customer per month | $34 | $16 |
| Share of customers leaving each month | 25% | 4% |
>
> QuickBox wins customers four times more cheaply. Which company makes money on a new customer?

> [!check]- Answer & Why  
> **SteadyShelf does, and QuickBox loses money.** A QuickBox customer stays about 4 months and leaves $6 a month, so $24 in total. That is less than the $30 spent to win them. A SteadyShelf customer stays about 25 months and leaves $24 a month, so $600 against $120.
>
> The tempting shortcut is "cheap to win means healthy". It looks at what goes out on day one and ignores what comes back afterwards.

### Conceptual Why + Worked Example

#### Why one divided by churn gives the lifetime

Picture 1,000 customers. Each month 10% leave (100 people) and 100 new ones join, so the total stays at 1,000.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![A leaking bucket refilled by a tap at the same rate it leaks, so its water level stays constant.](Attachments/ch00_it05_v1.jpg)
*When inflow equals leak, the level holds while the water inside keeps being replaced.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

The water is your customers: the **tap** is new sign-ups, the **leak** is churn and the **level** is your customer count. The picture breaks in two places. Water drops are all alike, while some customers are far more likely to leave than others. A bucket also shows no money: each customer pays while inside and cost something to pour in.

Now run the pool for 120 months:

- **Customer-months served:** $1{,}000 \times 120 = 120{,}000$
- **Customers who finished a stay:** $100 \times 120 = 12{,}000$
- **Months per customer:** $120{,}000 \div 12{,}000 = 10$

In general, with $N$ customers, monthly churn $c$ (written as a decimal) and $T$ months:

$$
\text{Average lifetime} = \frac{N \times T}{c \times N \times T} = \frac{1}{c}
$$

The pool size and the length of time cancel out. Only churn remains. (The people already inside at the start and still inside at the end blur the count slightly, and that blur shrinks as the run gets longer.)

**Average does not mean typical.** At 10% churn, multiply 0.9 by itself to see how many of one month's sign-ups remain. About 53% are left after six months and 48% after seven. Half are gone before month seven, while a few stay for years and pull the average up to 10.

#### From lifetime to a verdict

```mermaid
flowchart TD
    S["Spending to win customers"] --> CAC["Acquisition cost per new customer"]
    S --> P["Customer pool"]
    P -->|"churn rate"| L["Customers who leave"]
    L --> T["Average lifetime = 1 / churn"]
    P --> M["Monthly contribution per customer"]
    T --> V["Lifetime value = contribution x lifetime"]
    M --> V
    V --> D{"Lifetime value greater than acquisition cost?"}
    CAC --> D
    D -->|"Yes"| Y["Each new customer helps pay fixed costs"]
    D -->|"No"| X["More sign-ups do not help, and below cost they deepen the loss"]
```

#### Worked example: QuickBox and SteadyShelf

| Step | QuickBox | SteadyShelf | Why this step |
| --- | --- | --- | --- |
| 1. Churn = leavers ÷ starting customers | 500 ÷ 2,000 = 25% | 200 ÷ 5,000 = 4% | New joiners stay out of the bottom number, so growth cannot hide leaving |
| 2. Lifetime = 1 ÷ churn | 1 ÷ 0.25 = 4 months | 1 ÷ 0.04 = 25 months | Turns a monthly leaving rate into a length of stay |
| 3. Monthly contribution = price − variable cost | $40 − $34 = $6 | $40 − $16 = $24 | Money spent serving the customer is not yours to keep |
| 4. LTV = contribution × lifetime | $6 × 4 = **$24** | $24 × 25 = **$600** | Adds up what one customer leaves behind |
| 5. CAC = winning spend ÷ new customers | $15,000 ÷ 500 = **$30** | $24,000 ÷ 200 = **$120** | Spend and sign-ups must cover the same period |
| 6. LTV − CAC | **−$6** | **+$480** | The verdict per customer |
| 7. Months to break even = CAC ÷ contribution | 5 | 5 | How long a customer must stay to repay CAC |

Look at step 7. **Both need exactly 5 months to break even**, but one customer stays 4 months on average and the other 25. A break-even time means little until you set it beside the lifetime.

**Trap: LTV is not all the money a customer pays.** QuickBox collects $\$40 \times 4 = \$160$ per customer, over five times its CAC. It looks wonderful. But $136 of that goes on serving the customer.

**Step 8: check the whole company.** Each month QuickBox's 500 new customers each lose $6, a total of −$3,000 before any fixed cost. SteadyShelf's 200 new customers each add $480, a total of $96,000. With fixed costs of $60,000 a month, SteadyShelf earns $36,000 profit. This shortcut works when the pool is steady:

$$
\text{Monthly profit} = \text{new customers} \times (\text{LTV} - \text{CAC}) - \text{fixed costs}
$$

#### The same trap in a real company

Blue Apron, a meal-kit company, sold shares to the public in 2017. It disclosed spending $94 to win a customer. Reporting at the time put the money coming in at roughly $900 to $1,000 per customer over three years. That is money before the cost of serving them, so it is not LTV. [Fortune](https://dc.fortune.com/2017/06/01/blue-apron-ipo-s1-public/)[inc](https://www.inc.com/inc.com/blue-apron-ipo-resounding-meh.html)

The company had not directly published churn figures. Marketing professor Daniel McCarthy estimated them from public data and found that 72 percent of customers might leave within six months. He also estimated that winning a customer cost $147 in early 2017, requiring about 4.5 months to earn back, and that most had left by then. These are an outsider's modeled estimates, not company figures. [Slate](https://slate.com/business/2017/06/blue-apron-customer-retention-low.html)[businessinsider](https://businessinsider.in/blue-apron-has-a-much-bigger-problem-than-amazon/articleshow/59385677.cms)

Blue Apron had been an early leader that did well before rivals crowded in. Arriving early and signing up many people does not by itself make them stay. [thespoon](https://thespoon.tech/blue-aprons-biggest-problem-pre-ipo-finding-loyal-customers/)

### Faded Example

TableHop is an invented food-delivery app connecting diners with restaurants. It was first in its city and is still the biggest. The founder says: "With this many diners and restaurants, the money takes care of itself."

- 50,000 active diners at the start of the month; 6,250 stop using it during the month
- Each diner orders 4 times a month
- Per order, TableHop takes in $7 and has $5 of variable cost
- It spent $500,000 this month on vouchers and ads and won 6,250 new diners

> [!question] Fill in the missing steps
>
> 1. Churn = 6,250 ÷ 50,000 = 12.5%
> 2. Average lifetime = **____**
> 3. Monthly contribution per diner = 4 × ($7 − $5) = $8
> 4. LTV = **____**
> 5. CAC = $500,000 ÷ 6,250 = $80
> 6. Verdict per diner, and monthly result before fixed costs = **____**
> 7. With contribution and CAC unchanged, what churn rate would make LTV equal CAC? **____**

> [!check]- Answer & Why  
> 2. $1 \div 0.125 = 8$ months.  
> 4. $\$8 \times 8 = \$64$.  
> 6. $\$64 - \$80 = -\$16$ per new diner. Across 6,250 new diners that is −$100,000 a month. Cross-check: $50{,}000 \times \$8 - \$500{,}000 = -\$100{,}000$.  
> 7. Solve $\$8 \div c = \$80$, so $c = 0.10$. Churn must fall below 10% for a diner to repay the cost of winning them.
>
> **Why the founder is wrong:** being first and biggest appears nowhere in the arithmetic unless it actually changes churn, contribution or CAC. Many connected users might improve those numbers, but you have to see it in them.

### Boundary Conditions & Failure Modes

#### When 1 ÷ churn misleads

Suppose half of new sign-ups leave at 40% a month (2.5-month average stay) and half at 4% (25 months). The true average for a new sign-up is $0.5 \times 2.5 + 0.5 \times 25 = 13.75$ months.

In the **first month**, churn among them is 22%. Applying the formula gives $1 \div 0.22 \approx 4.5$ months, which is far too short. In a long-settled, steady pool, the loyal people have piled up, overall churn is about 7.3%, and 1 ÷ 0.073 gets back to about 13.75.

**The formula needs a settled pool.** A young or fast-changing company does not have one. The error can also run the other way: if customers tire of a product after a year, a six-month-old company will not have seen it yet, and its lifetime figure will be too high.

#### Other ways it breaks

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Mixing periods | Yearly contribution times a lifetime in months | Use one unit throughout |
| Multiplying monthly churn by 12 | 10% a month is about 72% a year, not 120% | Multiply the share who *stay*, 0.9, twelve times |
| Tiny churn, young firm | 0.5% a month implies a stay of almost 17 years | Ask how long anyone has actually stayed |
| No clear leaving moment | A shopper who has not bought lately may return | State a rule, such as no purchase in 6 months |
| Counting a discount twice or not at all | CAC or contribution is wrong | Put each first-order discount in one place only |
| Treating LTV > CAC as profit | Fixed costs are still unpaid | Run step 8 |
| Freezing today's numbers | A price rise or a rival's offer can move churn | Recalculate under worse cases |
| Ignoring the wait | $1 in month 25 is counted like $1 today | Treat long waits with caution; the next unit looks at money tied up |

Running the operation very well can raise contribution by trimming variable cost. That helps, but it does not guarantee that LTV beats CAC if customers leave quickly.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the meditation app  
> An app charges $12 a month, with $3 of variable cost per subscriber. It starts the month with 40,000 subscribers, loses 3,200 and wins 3,200 new ones after spending $288,000. Fixed costs are $100,000 a month.
>
> The founder says, "Lifetime value is $150, far above what we spend to win someone."
>
> Find churn, lifetime, LTV, CAC, months to break even and monthly profit. Then judge the founder's claim.

> [!check]- Answer & Why
>
> - Churn: $3{,}200 \div 40{,}000 = 8\%$
> - Lifetime: $1 \div 0.08 = 12.5$ months
> - Contribution: $\$12 - \$3 = \$9$
> - LTV: $\$9 \times 12.5 = \$112.50$
> - CAC: $\$288{,}000 \div 3{,}200 = \$90$
> - Months to break even: $\$90 \div \$9 = 10$
> - Monthly profit: $3{,}200 \times \$22.50 - \$100{,}000 = -\$28{,}000$
>
> The founder's $150 is $\$12 \times 12.5$, which is all the money paid, not the money kept. LTV is still above CAC, so each customer helps. **The company still loses money** because those gains do not yet cover fixed costs. Passing the per-customer test is necessary for this steady pool to profit, but it is not enough.

> [!question] Problem 2: a rival's counter-move  
> A long-established home internet provider keeps $30 of contribution per customer per month. Churn is 2\% a month and CAC is $600.
>
> A new rival offers cheap switching deals. Analysts expect churn to reach 4% and CAC to reach $900.
>
> Does either change alone make a new customer lose money? Do both together? Which does more damage, and what would you watch?

> [!check]- Answer & Why
>
| Case | LTV | CAC | LTV − CAC |
| --- | --- | --- | --- |
| Today | $30 ÷ 0.02 = $1,500 | $600 | +$900 |
| Churn only rises | $750 | $600 | +$150 |
| CAC only rises | $1,500 | $900 | +$600 |
| Both | $750 | $900 | **−$150** |
>
> Neither change alone turns the result negative, but both together do. Churn does more damage: doubling it halves the lifetime and removes $750, while the CAC rise removes $300.
>
> Watch monthly churn. With CAC at $900, the break-even churn is $\$30 \div \$900 \approx 3.3\%$. Being long established gave a strong starting position, not a guarantee that it lasts. A price cut to hold customers would also need testing, because it lowers the $30.

### Retention Anchors

**Decision triggers**

- "Customers pay every month" → ask for churn before admiring sales.
- "We win customers cheaply" → ask how much each one leaves behind and for how long.
- "Lifetime value is huge" → ask whether variable costs were subtracted and how churn was measured.
- "A rival is offering a deal" → recalculate with higher churn and higher CAC together.

**Invariants**

- $L = 1 \div c$, for a settled, steady pool
- $\text{LTV} = m \times L$, where $m$ is contribution per period, not price
- $\text{CAC} = \text{winning spend} \div \text{new customers won}$
- LTV > CAC exactly when lifetime is longer than the months needed to break even

**Error traps**

- Money paid is not lifetime value.
- A cheap first sale says nothing about whether the customer stays.
- LTV above CAC is not yet company profit.
- Being first or biggest counts only if it shows up in churn, contribution or CAC.

Sources for the Blue Apron case:

- [Slate / Business Insider on Blue Apron's retention](https://slate.com/business/2017/06/blue-apron-customer-retention-low.html)
- [Business Insider India on McCarthy's estimates](https://businessinsider.in/blue-apron-has-a-much-bigger-problem-than-amazon/articleshow/59385677.cms)
- [Fortune on the IPO filing](https://dc.fortune.com/2017/06/01/blue-apron-ipo-s1-public/)
- [Inc. on the share sale](https://www.inc.com/inc.com/blue-apron-ipo-resounding-meh.html)
- [The Spoon on early success and competition](https://thespoon.tech/blue-aprons-biggest-problem-pre-ipo-finding-loyal-customers/)
