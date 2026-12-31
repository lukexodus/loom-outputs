## A Bond Is a Bundle of Dated Promises

### Advance Organizer

In March 2023, Silicon Valley Bank, a large US bank, announced that it had sold a block of top-grade bond holdings at a loss of about $1.8 billion after tax. Depositors rushed to withdraw, and regulators closed the bank two days later.

In *The Bank That Bought Safe Bonds*, you saw how bonds can be expected to repay in full and still be worth less on the day they must be sold. This unit shows **how to calculate that value today**.

**Goal:** given any fixed set of promised payments and one interest rate, write the rule, build the table and state what the bundle is worth.

**What you bring:**

- **Present value** (*Compounding and Present Value*): an amount $A$ due in $t$ years is worth $A/(1+r)^t$ today at yearly rate $r$.
- **Debt contracts** (*Debt Contracts: Who Owes Whom, and When*): the contract states who pays, how much and on what date.
- **Row rules** (*Write Your Own Rules*): write one formula, then substitute into it row by row.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Cash-flow schedule** | A dated list of every payment still to come |
| **Price as summed present values** | Value each payment today, then add those values |
| **Zero-coupon bond** | A bond with no coupons and only one payment, on one date |

**When the procedure applies:** the payment amounts and dates are fixed, you assume they will arrive, and you are given a **discount rate**. That is the yearly return you could earn elsewhere on money at similar risk. Here, one rate applies to every date.

> [!question] Entry Prediction  
> A bond has a **face value** (the principal printed on the contract) of $100. It pays a 3\% coupon, meaning $3 a year, for three years, and returns the $100 at the end of year 3. You can earn 5% a year elsewhere at similar risk.
>
> What is the most you should pay today?
>
> - A. $100, the face value
> - B. $109, the total of all the payments
> - C. Some other amount (above or below $100?)
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **C, and below $100.**
>
> Put $100 into the 5\% alternative instead. You could collect $5, $5 and then $105. The bond gives only $3, $3 and $103, which is less on every date. So it is not worth $100 to you.
>
> B is even further off. It counts a dollar arriving in three years the same as a dollar in your hand, although the dollar in your hand can earn 5% a year in the meantime.
>
> The exact figure is built below.

### Conceptual Why + Worked Example

#### Start with one envelope

Picture a sealed envelope that pays $100 on a stated date and nothing before then. That is a **zero-coupon bond**. Its price today is the present value of its one payment.

At 5%, compare three such envelopes:

| Payment date | Calculation | Value today |
| --- | --- | --- |
| Year 1 | $100/1.05$ | $95.24 |
| Year 5 | $100/1.05^{5}$ | $78.35 |
| Year 10 | $100/1.05^{10}$ | $61.39 |

In the picture, the **promised amount (outline)** is the same for all three. The **value today (filled)** shrinks as the date moves further away. The **unfilled share** is not money that has gone missing. It is the growth your smaller sum could earn before the date arrives.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Three same-sized envelopes on a timeline at years 1, 5 and 10. Each promises 100 dollars. Their filled portions shrink from about 95 percent to 78 percent to 61 percent, leaving a growing empty share.](Attachments/ch02_it01_v1.jpg)
*Same promise, later date, smaller value today (at a 5% discount rate).*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

#### A coupon bond is several envelopes held together

The bond in your prediction has this **cash-flow schedule**:

| End of year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Payment | $3 | $3 | $103 (coupon plus principal) |

It delivers exactly the same cash, on the same dates, as three zero-coupon bonds paying $3, $3 and $103. If you can buy and sell freely, identical cash on identical dates should cost the same. So price each envelope and add.

#### Write the row rule

| Symbol | Meaning | Here |
| --- | --- | --- |
| $F$ | face value | 100 |
| $c$ | coupon rate | 0.03 |
| $r$ | discount rate | 0.05 |
| $t$ | year of a payment | 1, 2, 3 |
| $T$ | maturity (last year) | 3 |

**Payment rule:** before the last year, $CF_t = c \times F$. In the last year, $CF_T = c \times F + F$. ($CF_t$ means the cash paid in year $t$.)

**Discounting row rule:**

$$
PV_t = CF_t \times DF_t \qquad \text{where} \qquad DF_t = \frac{1}{(1+r)^t}
$$

**Price:**

$$
P = PV_1 + PV_2 + \dots + PV_T
$$

$DF_t$ is the discount factor: the value today of $1 due in year $t$.

#### Fill the table

| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) | Why this row looks this way |
| --- | --- | --- | --- | --- |
| 1 | 3 | $1/1.05 = 0.952381$ | 2.8571 | One year of waiting |
| 2 | 3 | $1/1.05^2 = 0.907029$ | 2.7211 | Same cash, one more year of missed growth |
| 3 | 103 | $1/1.05^3 = 0.863838$ | 88.9753 | Final coupon **and** principal arrive together |
| **Total** | **109** |  | **94.5535** | Add only the values measured today |

**The bond is worth $94.55.** Keep extra decimals in the rows and round at the end.

```mermaid
flowchart LR
    B["3-year coupon bond<br/>face 100, coupon 3 percent"] --> Z1["Zero-coupon piece<br/>3 due in year 1<br/>worth 2.8571 today"]
    B --> Z2["Zero-coupon piece<br/>3 due in year 2<br/>worth 2.7211 today"]
    B --> Z3["Zero-coupon piece<br/>103 due in year 3<br/>worth 88.9753 today"]
    Z1 --> P["Sum of values today<br/>price 94.55"]
    Z2 --> P
    Z3 --> P
```

#### Why the sum is the right price

Run it forward round by round. Put $94.5535 into the 5% alternative and pay yourself exactly what the bond would pay.

| Year | Start | After 5% growth | Pay out | Left over |
| --- | --- | --- | --- | --- |
| 1 | 94.5535 | 99.2812 | 3 | 96.2812 |
| 2 | 96.2812 | 101.0952 | 3 | 98.0952 |
| 3 | 98.0952 | 103.0000 | 103 | **0.0000** |

The pot covers every promise and ends empty. That is what makes $94.55 the matching price.

Run the same test on the two tempting answers:

- Starting with **$100** (face value) leaves about $6.31 over.
- Starting with **$109** (payments simply added) leaves about $16.72 over.

In both cases you would have paid more than necessary to create the same payments.

### Faded Example

> [!question] Fill the missing steps  
> A 3-year bond has face value $1,000 and a 6% annual coupon. The discount rate is 4%.
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 60 | $1/1.04 = 0.961538$ | 57.6923 |
| 2 | 60 | ? | ? |
| 3 | ? | ? | ? |
| **Price** |  |  | ? |
>
> 1. Complete the table.
> 2. Name the zero-coupon bonds that make up this bundle.
> 3. Is the price equal to face value?

> [!check]- Answer & Why
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 60 | 0.961538 | 57.6923 |
| 2 | 60 | $1/1.04^2 = 0.924556$ | 55.4734 |
| 3 | **1,060** | $1/1.04^3 = 0.888996$ | 942.3361 |
| **Price** |  |  | **1,055.50** |
>
> - **Year 3 is 1,060** because the last coupon and the principal share a date. Leaving out either one breaks the schedule.
> - **The bundle** is three zero-coupon bonds: $60 due in year 1, $60 due in year 2 and $1,060 due in year 3.
> - **The price is above face value.** The procedure adds the values of the promised payments. Nothing forces that sum to equal the printed principal. Here it is higher, while in the worked example it was lower.

### Boundary Conditions & Failure Modes

#### When the simple table is not enough

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The borrower may default | A promised payment may never arrive | Do not treat the promised-payment total at a safe rate as the value |
| Payments can change or arrive early, as when homeowners repay mortgages that back a security | The schedule is not fixed | State the schedule you are assuming; the price depends on it |
| Payments are every six months | $t$ and $r$ may be measured in different units | Count half-years and use a half-year rate |
| Some payments have already been made | Past cash gets counted again | List only payments still to come |
| You must sell during a panic | Buyers may offer less than your calculated value | Treat the calculation and the cash offer as separate numbers |

#### "It is rated AAA, so little can go badly wrong"

AAA is a rating agency's highest grade for credit quality: its opinion about being paid as promised. It does not fix today's price or rule out **tail risk**, meaning rare but large losses. In 2007–2009, many mortgage-linked securities rated AAA were sharply downgraded and lost heavily.

Even certain payment leaves price risk. A $100 ten-year zero-coupon bond calculated at 2\% is worth $82.03. After an interest-rate shock to 5%, rerunning the row gives $61.39.

#### "It only needs cash, so it is still sound"

A bank holds that ten-year bond, scaled to $100 **million** face value. It owes depositors $75 million and has no other assets or debts.

| $ millions | At 2% | At 5% |
| --- | --- | --- |
| Bond value today | 82.03 | 61.39 |
| Deposits owed | 75.00 | 75.00 |
| Equity | **7.03** | **−13.61** |

At 5%, the bank is **insolvent at market value**: its assets are worth less than its liabilities. If depositors leave now, selling the bond cannot repay them. If they stay only because the bank pays them 5% a year, $75 million grows to about $122 million in ten years, while the bond pays $100 million.

In a panic, the need for cash and the question of solvency feed each other. Doubts about solvency trigger withdrawals, and forced sales at low prices deepen the hole.

#### "It is hedged, so the risk is gone"

A hedge can offset one loss and still create a cash problem. In 2022, many UK pension schemes used borrowed-money positions to hedge interest-rate risk. When rates jumped, those positions required cash or collateral quickly, although the pensions being protected were due over many years. Forced selling followed, and the Bank of England intervened.

Ask of any hedge: **when does each side require or deliver cash?**

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4-year bond has face value $100 and a 5% annual coupon. The discount rate is 8%.
>
> Write the row rule, build the full table, find the price and list the zero-coupon pieces.

> [!check]- Answer & Why  
> **Rule:** $PV_t = CF_t/(1.08)^t$, with $CF_t = 5$ for years 1 to 3 and $CF_4 = 105$.
>
| $t$ | $CF_t$ ($) | $DF_t$ | $PV_t$ ($) |
| --- | --- | --- | --- |
| 1 | 5 | 0.925926 | 4.6296 |
| 2 | 5 | 0.857339 | 4.2867 |
| 3 | 5 | 0.793832 | 3.9692 |
| 4 | 105 | 0.735030 | 77.1781 |
| **Price** |  |  | **90.06** |
>
> **Pieces:** zero-coupon bonds paying $5 in years 1, 2 and 3, and $105 in year 4.
>
> **Why:** each payment is discounted for its own waiting time. The total promised is $120 and the face value is $100, but neither is the calculated price.

> [!question] Transfer: a loan and a bank run  
> A bank lent $300. The borrower will repay $100 of principal at the end of each of the next three years, plus 10% interest on the amount still owed during that year.
>
> The discount rate is now 12%. The bank's books still show the loan at $300. Depositors are owed $295 and all want it today. The bank has no other assets.
>
> If it can sell the loan at your calculated value, can it pay them? Assume every loan payment would arrive.

> [!check]- Answer & Why  
> **Schedule:** the amounts owed during the three years are 300, 200 and 100. So the payments are $130, $120 and $110.
>
| $t$ | $CF_t$ ($) | $PV_t = CF_t/1.12^t$ ($) |
| --- | --- | --- |
| 1 | 130 | 116.0714 |
| 2 | 120 | 95.6633 |
| 3 | 110 | 78.2958 |
| **Price** | **360 promised** | **290.03** |
>
> **No. It is $4.97 short.**
>
> - The books show $5 of equity ($300 − $295), but the value today gives −$4.97.
> - The $360 of future payments is not $360 available today.
> - The method still works although principal comes back in pieces. Build the schedule from the contract, then discount each row.
> - A forced-sale offer below $290.03 would make the shortfall larger.

### Retention Anchors

**Decision trigger:** when you see promised cash on future dates and need its value today, run five steps:

1. **Schedule** every remaining payment.
2. **Write** the row rule.
3. **Discount** each row.
4. **Add** the present values.
5. **Check** by rolling the price forward; it should end at zero, apart from rounding.

**Invariants**

- A coupon bond is a bundle of zero-coupon bonds.
- With a positive discount rate, each future payment is worth less today than its promised amount.
- With a positive discount rate, the price is less than the simple total of future payments.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The bond is worth its face value." | Calculate the price; it may be below, above or equal |
| "Add up everything I will receive." | Discount first, then add |
| Forgetting principal in the last row | Read the contract date by date |
| Using the coupon rate to discount | Coupon rate sets the **cash paid**; discount rate sets its **value today** |
| "A top rating, a hedge or waiting removes the risk." | Check today's value, cash deadlines and what you owe |
