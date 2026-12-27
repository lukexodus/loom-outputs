## IOUs Over Time: Interest, Rollover, and Default

### Advance Organizer

In 2010, Greece's government had IOUs coming due. An **IOU** ("I owe you") is a written promise to pay. Lenders would provide new loans to replace the old ones only on much harsher terms, and some became unwilling to lend at all. To follow that kind of crisis, you need to know what happens to a promise between the day it is made and the day it falls due.

**Where this sits:** this is the last unit of the toolkit chapter, just before the question of where money comes from.

**What you already have:**

- **Percent and percentage points:** a rise from 10% to 20% is 10 percentage points, but a 100 percent change.
- **Balance sheets:** an IOU is an asset to the lender and a liability to the borrower.
- **Rearranging:** if $x \times a = b$, then $x = b/a$.

**The problem this unit solves:** what is a future payment worth today, and what happens when a borrower cannot pay from money on hand?

> [!question] Entry Prediction  
> Mia holds an IOU that promises her $110 one year from now. New loans that are just as safe have been paying 10%. Today they start paying 20%. Her borrower is as reliable as before.
>
> If Mia sells the IOU today, will a buyer pay **more**, **less**, or **the same** as yesterday? Write down your reason.

> [!check]- Answer & Why  
> **Less.** The IOU still pays $110, but a buyer can now turn each $1 into $1.20 elsewhere. The buyer therefore needs to put up less money to end with $110. The price falls from $100 to about $91.67, as derived below.

---

### Concrete-to-Abstract Model

#### Step 1: Trace one loan

Ana lends Ben $100. Ben signs an IOU promising $110 in one year.

| When | Ana (lender) | Ben (borrower) |
| --- | --- | --- |
| Today | Hands over $100, receives the IOU | Receives $100, owes on the IOU |
| In one year | Receives $110 | Pays $110 |

The extra $10 is **interest**, the payment for using someone else's money. The **interest rate** is that payment for one year as a share of the amount borrowed:

$$
\text{interest rate} = \frac{110 - 100}{100} = 0.10 = 10\%
$$

So a one-year loan follows this rule:

$$
\text{amount lent} \times (1 + \text{rate}) = \text{payment due}
$$

#### Step 2: The due date arrives

Suppose Ben has only $10 to spare when the $110 falls due. He borrows a new $100 from Cara and pays Ana $100 plus his $10.

This is a **rollover**: replacing a debt that has come due with new borrowing. Ana is fully paid. Ben still owes an amount (a stock) of $100, now to Cara.

If nobody will lend to him in time, Ben cannot pay what he promised. That is a **default**: failing to make a promised payment in full and on time.

```mermaid
flowchart TD
    A["Old IOU comes due"] --> B{"Enough money on hand to pay it all?"}
    B -- "Yes" --> C["Pay it. That debt is gone"]
    B -- "No" --> D{"Will a lender give a new loan in time?"}
    D -- "Yes, and it covers the gap" --> E["Rollover: new loan helps pay the old one"]
    D -- "No" --> F["Default: the promise is broken"]
    E --> G["New IOU at today's terms"]
    G -. "later comes due" .-> A
```

Greece shows both branches. In May 2010 it turned to euro-area governments and the International Monetary Fund (IMF, an organisation of member countries that lends to governments in difficulty) for loans. In 2012, most privately held Greek government IOUs were exchanged for new ones, cutting the amount promised by 53.5%. Rating agencies, firms that grade borrowers' reliability, treated this as a default.

#### Step 3: What is the IOU worth today?

Return to Mia's promise of $110. To price it, ask one question:

> **What sum, lent today at the going rate, would grow into this payment?**

The **going rate** is the rate now available on new loans of the same safety and length. **Today's price of a future payment** is the sum that answers the question:

$$
\text{price} \times (1 + \text{rate}) = \text{payment}
$$

Divide both sides by $(1 + \text{rate})$:

$$
\text{price} = \frac{\text{payment}}{1 + \text{rate}}
$$

Why would buyers and sellers settle there? Take a going rate of 10%.

- **At a price of $105,** a buyer gets $110 next year. Lending that $105 elsewhere would give $115.50, so the buyer refuses.
- **At a price of $95,** the IOU turns $95 into $110, far better than the $104.50 available elsewhere. Competing buyers bid the price up.
- **At $100,** both routes give $110.

Now change only the going rate, holding the promise and its safety fixed:

| Going rate | Calculation | Price today |
| --- | --- | --- |
| 5% | $110 / 1.05$ | $104.76 |
| 10% | $110 / 1.10$ | $100.00 |
| 20% | $110 / 1.20$ | $91.67 |

```mermaid
flowchart LR
    A["Going rate rises"] --> B["Money lent today grows into more"]
    B --> C["Less money is needed to reach the same payment"]
    C --> D["Price of the old IOU falls"]
```

**The invariant:** for a fixed payment that is sure to arrive, a higher going rate means a lower price today. A lower going rate means a higher price.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a city's one-year IOUs

A city borrows $1,000 at 5\%. Each year it has $50 of tax money left over after its other spending. Just after it borrows, the going rate jumps to 8% and stays there.

**1. Find the promise.** $1000 \times 1.05 = 1050$.  
*Why:* the rate agreed at the start fixes what the city must pay.

**2. Reprice the IOU.** $1050 / 1.08 \approx 972.22$.  
*Why:* a buyer now compares it with new loans paying 8%. The lender's asset could be sold for $27.78 less, while the city still owes $1,050.

**3. Reach the first due date.** The city pays $50 itself and borrows $1,000 to cover the rest.  
*Why:* $1,050 is due and only $50 is on hand. The new loan carries the new 8% rate.

**4. Reach the second due date.** The city owes $1000 \times 1.08 = 1080$. With $50 on hand, it must borrow $1,030.  
*Why:* interest is now $80, which is $30 more than the city can cover. The debt grows.

The city has not defaulted. It will default if lenders refuse the new loan and it cannot find the money another way, such as by raising taxes or cutting spending.

#### Your turn

> [!question] Faded Practice  
> A port company borrows $2,000 for one year at 4\%, so it promises **$2,080**. It has $80 to spare each year. Just after it borrows, the going rate rises to 6% and stays there.
>
> 1. What is today's price of the IOU?
> 2. How much must the company borrow at the first due date?
> 3. How much must it borrow at the second?

> [!check]- Answer & Why
>
> 1. $2080 / 1.06 \approx$ **$1,962.26**. The promise is fixed, but buyers now require growth at 6%.
> 2. $2080 - 80 =$ **$2,000**. Its spare money covers only the interest, so the original amount is rolled over.
> 3. $2000 \times 1.06 = 2120$, then $2120 - 80 =$ **$2,040**. The new rate creates $120 of interest, and the $40 it cannot cover is added to the debt.

#### Repair 1: "A safe borrower must pay every debt down to zero"

Rollover can be routine. Take a company that owns a toll bridge, borrows $1,000 at 5\%, and reliably earns $200 a year after costs. It can pay the $50 interest and replace the $1,000 each time it falls due. The debt stays level and every lender is paid as promised.

This is also why a government's debt differs from a typical household's. A person's working life ends, so lenders expect repayment within it. A government has no planned end date and can roll over debt for generations.

That does not make rollover guaranteed. Each due date depends on someone being willing to lend, and Greece shows that a government can lose that willingness. Judge safety by whether the borrower can keep meeting payments and attracting lenders, not by whether the debt ever reaches zero.

#### Repair 2: "My IOU keeps its value when rates rise"

Keep three numbers separate, using Mia's case:

| Number | Before | After rates go from 10% to 20% |
| --- | --- | --- |
| Amount promised in one year | $110 | $110 |
| Going rate on new loans | 10% | 20% |
| Price a buyer pays today | $100 | $91.67 |

If Mia keeps the IOU and Ben pays, she still receives $110. But $100 lent today would now return $120. Her old promise is less attractive, and its resale price shows that. If she counts the IOU at resale value on her balance sheet, her net worth falls even though no payment has been missed.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "The borrower will definitely pay, so this IOU cannot lose value." Explain the mistake in two or three sentences without using a formula.

> [!check]- Answer & Why  
> Certain payment protects **what arrives on the due date**, not what someone will pay for the promise today. If new, equally safe loans start paying more, buyers can reach the same future sum by putting up less money. They will buy the old IOU only if its price falls enough to match.

> [!question] 2. Stretch the time  
> An IOU pays $121 in **two** years and nothing before then. The going rate, per year, rises from 10% to 20%. Using compound growth, find both prices. Is the percent fall larger or smaller than for Mia's one-year IOU?

> [!check]- Answer & Why  
> Ask what sum grows into $121 over two years: $\text{price} \times (1 + \text{rate})^2 = 121$.
>
> - At 10%: $121 / 1.21 = 100$.
> - At 20%: $121 / 1.44 \approx 84.03$.
>
> The price falls about **16%**, compared with about 8.3% for the one-year IOU. The buyer is stuck with the old, lower rate of growth for two years instead of one, so a bigger price cut is needed to make up for it.

> [!question] 3. Read a government's trouble  
> A government has a large IOU due next month and cannot pay it from money on hand. It also has other IOUs outstanding, including one paying 500 million in a year. Lenders who accepted 4% now demand 25% because they doubt they will be repaid. Find the old price and new price of the one-year IOU, then trace what could happen next month.

> [!check]- Answer & Why
>
> - **Price:** $500 / 1.04 \approx 480.77$ million before, and $500 / 1.25 = 400$ million after. Here the required rate rose because of doubt about this borrower, and a higher required rate still means a lower price.
> - **Next month:** it could roll over at a much higher rate, find a lender such as the IMF, raise taxes or cut spending if that can be done in time, or default.
> - **Trade-off:** rolling over avoids missing a payment now but makes later payments larger. Spending cuts or tax rises put the burden on people today. Default reduces or delays what is paid, but lenders lose and future borrowing is likely to become harder.

---

### Retention Anchors

**Core ideas**

- **Interest rate:** one year's interest as a share of the amount borrowed.
- **Rollover:** new borrowing replaces debt that has come due.
- **Default:** a promised payment is not made in full and on time.
- **Today's price:** the sum that would grow into the future payment at the going rate.

**Causal links**

- Higher going rate → lower price of an existing fixed promise.
- Higher rate at rollover → more interest to pay → possibly more borrowing.
- No money on hand and no willing lender → default.
- Greater doubt about repayment → higher rate demanded → lower price.

**Boundaries**

- $\text{price} = \text{payment} / (1 + \text{rate})$ covers one payment one year away. For two years, divide by $(1 + \text{rate})^2$.
- Compare loans of the same safety and length.
- The price result assumes the promised payment is fixed. An IOU whose payments adjust with the going rate behaves differently.
- A rise in rates changes an old IOU's price, not its promised payment.
