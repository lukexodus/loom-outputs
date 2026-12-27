## Chapter 6 Synthesis: Unit Economics: Retail and Subscription Breakdowns

The whole chapter asks one question: **does one more unit earn back what it costs, soon enough, and are there enough units to cover everything else?** The unit might be an order, a store, a subscriber or a cohort.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Choose the unit: order, store, customer, cohort"] --> A["Assign costs by what causes them"]
    A --> C["Contribution per unit"]
    C --> S{"Contribution above zero?"}
    S -->|"No"| L["More volume deepens the loss"]
    S -->|"Yes"| N["Number of units x contribution"]
    N --> P["Operating result after shared costs and acquisition spending"]

    O["Opening or acquisition cost"] --> PB["Payback"]
    C --> PB
    CH["Churn or revenue decay"] --> LT["Lifetime"]
    LT --> LTV["Lifetime value"]
    C --> LTV
    PB --> V{"Recovered within the unit's life?"}
    LT --> V

    CH --> CE["Subscriber ceiling: sign-ups / churn"]
    CE --> N
    CH --> CO["Older cohorts shrink"]
    NEW["New stores or new cohorts"] --> G["Headline growth"]
    CO --> G
    G -.->|"can hide"| W["Weak existing units"]

    O --> CASH["Cash timing"]
    PRE["Prepayments, stretched payables, new shares"] --> CASH
    CASH -.->|"differs from"| P
```

### Side-by-Side Discrimination Table

In this chapter's notes, the letter $c$ stands for contribution in one unit and for churn in another. Below, both are written as words.

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Gross margin **B:** Contribution | Judging price against cost of goods | Asking whether one more order or customer pays | Ignoring shipping, returns and card fees |
| **A:** Total sales growth **B:** Same-store sales | Measuring how big the chain has become | Asking whether existing stores are improving | Openings hide decline |
| **A:** Four-wall contribution **B:** Chain profit | Judging one store | Judging the whole company | Forgetting head office, replacement spending, interest and tax |
| **A:** Subscriber churn **B:** Net revenue retention | Counting who leaves | Tracking what last year's customers now spend | Upgrades can hide lost customers |
| **A:** ARR **B:** Revenue (and **cash**) | A snapshot run rate | What has been earned (cash is what has been received) | Treating ARR or prepayments as earnings |
| **A:** Blended CAC **B:** Paid CAC | Describing the average across all new customers | Deciding whether to buy more customers with ads | Free sign-ups make ads look cheap |
| **A:** Payback **B:** LTV ÷ CAC | Asking how long cash is tied up | Asking how much comes back over a lifetime | A good ratio can still mean a long, unaffordable wait |
| **A:** Profit **B:** Cash flow | Asking what was earned after costs | Asking whether bills can be paid | Rising cash read as profit |

### Interleaved Practice Set

> [!question] Problem 1: The coffee box  
> A monthly coffee box lists at $40, but a standing promo cuts the charge to $30. Per box, coffee costs $14, packing and shipping $6, the card fee is 3% of the charge, and support costs $0.10.
>
> Monthly churn is 10%, the company gets 500 sign-ups a month, CAC is $45, and fixed costs are $50,000 a month (not counting acquisition spending).
>
> A manager says: "Margin is $16, so LTV is $160 and LTV/CAC is over 3. Keep growing." Do you agree?

> [!check]- Answer & Why  
> **No.**
>
> - Contribution = 30 − 14 − 6 − 0.90 − 0.10 = **$9**, not $16.
> - Lifetime ≈ 1 / 0.10 = 10 months, so LTV = **$90** and LTV/CAC = **2.0**.
> - Simple payback = 45 / 9 = **5 months**. Allowing for customers who cancel along the way, the average sign-up takes about 7 months to repay.
> - Ceiling = 500 / 0.10 = **5,000 subscribers**.
> - At the ceiling: (5,000 × 9) − 50,000 − (500 × 45) = **−$27,500 a month**.
> - Break-even needs about 8,056 subscribers, well above the ceiling.
>
> **Why:** A positive contribution and LTV above CAC do not guarantee a profitable company. If churn fell to 5%, with everything else unchanged, the ceiling would be 10,000 and the monthly result there would be **+$17,500**.

> [!question] Problem 2: The expanding chain  
> Last year, 20 stores each sold $1.0m. This year those stores each sold $0.95m, and 6 new stores each sold $0.8m over a full year. Variable costs are 60\% of sales, and fixed store costs are $0.3m per store. Each new store cost $0.4m to open and has a 10-year lease.
>
> The headline reads "Sales up 19%." What is underneath it? Assume new-store results stay flat.

> [!check]- Answer & Why
>
> - Same-store sales: **−5%**.
> - Contribution per old store: $0.10m → $0.08m, a **20% fall**.
> - Total store contribution: $2.0m → $1.72m, **down 14%** while sales rose 19%.
> - New-store contribution = 0.8 × 40% − 0.3 = $0.02m.
> - Payback = 0.4 / 0.02 = **20 years**, twice the lease term.
>
> **Why:** Openings lift total sales even when the old stores weaken and the new ones never repay. Also check whether the new stores are taking customers from the old ones.

> [!question] Problem 3: The shrinking cohort  
> In Year 1, a software firm earned $1,000k, all from that year's new customers. In Year 2, those customers paid $700k and new customers paid $600k. The Year 2 cohort cost $900k to acquire, and contribution margin is 60%.
>
> (a) What is net revenue retention? (b) If sales stop in Year 3 and every cohort keeps 70% each year, what is revenue? (c) Is the Year 2 cohort a bad investment?

> [!check]- Answer & Why  
> **(a)** NRR = 700 / 1,000 = **70%**. Total revenue still rose 30%, to $1,300k.
>
> **(b)** 700 × 0.7 + 600 × 0.7 = **$910k**, a 30% fall.
>
> **(c) Not necessarily.** The cohort's yearly contribution is about $360k, $252k, $176k and $123k. The running total passes $900k in its **4th year**.
>
> **Why:** Decay and payback are separate tests. This assumes retention holds at 70% with only a short history behind it. It also ignores overhead and the lower value of later money.

> [!question] Problem 4: The very good quarter  
> On 1 October an app sells 1,000 annual plans at $120, paid up front. It spends $50 per customer on advertising then, and $4 per customer per month on service. There are no refunds, tax or other costs.
>
> At 31 December the founder says: "We made $58,000, and we have $120,000 of annual recurring earnings." Correct this.

> [!check]- Answer & Why
>
> - **Cash:** 120,000 − 50,000 − 12,000 = **+$58,000**.
> - **Revenue:** 1,000 × 10 × 3 months = **$30,000**.
> - **Profit:** 30,000 − 12,000 − 50,000 = **−$32,000**.
> - **Deferred revenue:** **$90,000**, which is service still owed.
> - **ARR:** $120,000, a run rate and not earnings.
> - **Payback:** 50 / (10 − 4) ≈ **8.3 months** of contribution.
>
> **Why:** The $90,000 gap between cash and profit is the deferred revenue. About $36,000 of the cash on hand must still go to serving these customers over the next nine months.

### Novel Transfer Challenge

> [!question] The scooter fleet  
> A shared e-scooter firm reports revenue **up 80%**. Its fleet grew from 1,000 to 2,250 scooters.
>
| Per scooter or ride | Last year | This year |
| --- | --- | --- |
| Rides per scooter per month | 100 | 80 |
| Charge per ride, after promos | $2.00 | $2.00 |
| Cost caused by each ride | $1.20 | $1.20 |
| Permit and insurance per scooter per month | $24 | $24 |
>
> A scooter costs $480 and lasts 10 months on average. Head office costs $100,000 a month. Ride figures for zones open in both years show the same fall from 100 to 80.
>
> The CEO proposes (i) adding more scooters and (ii) selling a $30 prepaid monthly pass with unlimited rides. Pass holders are expected to ride 40 times a month. Assess both.

> [!check]- Answer & Why  
> **Choose the unit.** Each ride contributes $0.80, but the money is invested in a **scooter**, so follow one scooter over its life.
>
> - Monthly contribution per scooter: last year 80 − 24 = $56; this year 64 − 24 = **$40**.
> - Payback: last year about 8.6 months; this year **12 months**.
> - Life is 10 months, so a scooter returns $400 of its $480 cost, **losing $80** before head office.
> - Recovering the cost within 10 months needs $48 a month, or **90 rides**.
>
> **Look under the growth.** Revenue rose from $200,000 to $360,000 a month, but rides per scooter in the same zones fell 20%.
>
> **Whole company, holding the fleet at 2,250:**
>
> - Scooter contribution: 2,250 × 40 = $90,000.
> - Replacements: 225 × 480 = $108,000.
> - Head office: $100,000.
> - Monthly cash result: **−$118,000**.
>
> **(i) More scooters:** Reject on these figures. Each one fails to repay itself, and extra scooters may reduce rides on the others.
>
> **(ii) The pass:** 30 − (40 × 1.20) = **−$18 per pass per month**, before any scooter costs. Cash arrives early, but each expected pass holder loses money. Compared with paying per ride, the loss could be even larger if holders were already frequent riders.
>
> **What to test instead:** Price, cost per ride, scooter life and rides per scooter. A smaller fleet might raise rides on each scooter, but that needs evidence, and head office costs would still have to be covered.
