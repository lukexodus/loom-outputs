## Growth, Interest, and the Value of Later Money

### Advance Organizer

**Where this sits:** Chapter 0 builds your number tools. This unit adds the tool for comparing **money at different dates**.

**What you bring:**

- **Percentages, Points, and Shares:** a percentage is always a percentage *of some base*, and a move from 5% to 6% is one percentage point.
- **Reading Formulas Without Fear:** a formula is a short recipe that you can substitute numbers into, rearrange and check.

**Problem solved:** Government loans and support for industry often involve money paid or received years from now. A headline total can badly mislead you unless you know *when* the money moves.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You lend $1,000 at 5\% a year and leave all the earnings in. After 20 years, do you have exactly $2,000, more, or less?
> 2. Is a promise of $1,000 in ten years worth the same as $1,000 in your hand today?

> [!check]- Answer & Why
>
> 1. **More: about $2,653.** Each year's 5% is calculated on a larger amount than the year before.
> 2. **No, provided money can earn something while you wait.** At 5% a year, about $614 today grows into $1,000 in ten years.

### Concrete-to-Abstract Model

#### A loan that grew ninefold

In 2011 the Poway Unified School District in California borrowed $105 million from investors, arranged to pay nothing for 20 years, and agreed to repay about $981 million by 2051. California later set new limits on this kind of borrowing. [voiceofsandiego](https://www.voiceofsandiego.org/2012/08/06/where-borrowing-105-million-will-cost-1-billion-poway-schools/)[voiceofsandiego](https://voiceofsandiego.org/2015/09/21/san-diego-unified-eyes-new-cabs-heartburn-or-heartbreak-not-included/)

How can a loan grow that much? Start with four words:

- **Principal:** the amount first borrowed or lent.
- **Interest:** the extra money charged for borrowing, or earned by lending.
- **Interest rate:** interest for one year, as a percentage of the amount owed at the start of that year.
- **Growth rate:** the percentage change in *anything* over a period, such as a wage or a town's population.

#### Build it one year at a time

Lend $1,000 at 5% a year. Nothing is paid out, so each year's ending amount becomes the next year's starting amount.

| Year | Start | Interest (5% of start) | End |
| --- | --- | --- | --- |
| 1 | $1,000.00 | $50.00 | $1,050.00 |
| 2 | $1,050.00 | $52.50 | $1,102.50 |
| 3 | $1,102.50 | $55.13 | $1,157.63 |

The *rate* stays at 5%, but the *base* grows, so the interest grows too. Earning interest on earlier interest is called **compounding**.

#### Turn the table into a formula

Ending with "the start plus 5% of the start" is the same as multiplying the start by $1.05$. So:

$$
1000 \times 1.05 \times 1.05 \times 1.05 = 1157.625
$$

A small raised number, called an **exponent**, is shorthand for repeated multiplication: $1.05^3$ means $1.05 \times 1.05 \times 1.05$.

Now name the parts:

- $A_0$ is the amount today (year 0).
- $A_t$ is the amount after $t$ years.
- $r$ is the yearly rate written as a decimal, so 5% is $0.05$.

$$
A_t = A_0 \times (1+r)^t
$$

#### Run it backward

Rearrange to find the unknown starting amount:

$$
A_0 = \frac{A_t}{(1+r)^t}
$$

Here $A_0$ is the **present value**: the amount today that would grow into the later amount $A_t$ at rate $r$. Working backward like this is called **discounting**.

```mermaid
flowchart LR
    A0["Today<br/>present value"] -->|"multiply by 1 + r"| A1["After 1 year"]
    A1 -->|"multiply by 1 + r"| A2["After 2 years"]
    A2 -->|"keep multiplying"| AT["After t years<br/>later amount"]
    AT -.->|"backward: divide by 1 + r, t times"| A0
```

**The rule that stays fixed:** with a steady rate, each step forward multiplies by the same number, and each step backward divides by it.

#### The same machine for growth

Suppose a typical yearly wage starts at $10,000 in two imaginary countries. These are made-up figures.

| Yearly wage growth | Multiplier over 30 years | Wage after 30 years |
| --- | --- | --- |
| 2% | about 1.81 | about $18,114 |
| 6% | about 5.74 | about $57,435 |

Small yearly differences can become large gaps. This matters later when you compare industrial histories, although the arithmetic alone does not tell you *why* one country grows faster.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: money now or more money later?

You are offered **$8,000 today** or **$10,000 in 5 years**. Money you set aside can earn 5% a year, and both payments are certain.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pick one date | Compare both offers *today* | Amounts from different dates cannot be compared directly |
| 2. Find the multiplier | $1.05^5 \approx 1.2763$ | Five years means five multiplications |
| 3. Discount the later offer | $10000 / 1.2763 \approx 7835$ | Dividing undoes the five years of growth |
| 4. Compare | $8,000 is greater than about $7,835 | Both are now values for today |
| 5. Check forward | $8000 \times 1.2763 \approx 10210$ | Taking the money now leaves you about $210 ahead in year 5 |

#### Your turn

> [!question] Faded practice  
> Choose between $9,000 today and $12,000 in 3 years. The rate is 10% a year. Fill the blanks.
>
> 1. Yearly multiplier: $1.10$
> 2. Three-year multiplier: ______
> 3. Present value of the later offer: $12000 /$ ______ $=$ ______
> 4. Forward check: $9000 \times$ ______ $=$ ______
> 5. Which offer is worth more, and why?

> [!check]- Answer & Why  
> 2. $1.10^3 = 1.331$, because the growth step happens three times.  
> 3. $12000 / 1.331 \approx 9016$.  
> 4. $9000 \times 1.331 = 11979$.  
> 5. **The later offer**, narrowly. It is worth about $16 more today, or $21 more in year 3. Waiting is not automatically worse: it depends on the amounts, the delay and the rate.

#### Repair 1: "5% for 20 years makes 100%"

This adds $5\%$ twenty times. Adding works only if the interest is taken out each year, so the base stays at the original amount (often called **simple interest**). When interest stays in, you multiply.

| Years at 5% | Adding: total multiplier | Compounding: total multiplier |
| --- | --- | --- |
| 1 | 1.05 | 1.05 |
| 5 | 1.25 | 1.28 |
| 10 | 1.50 | 1.63 |
| 20 | 2.00 | 2.65 |

A multiplier of 2.65 means a total increase of about **165%**, not 100%.

One extra percentage point matters too. Over 40 years, $100 grows to about $704 at 5%, but about $1,029 at 6%.

#### Repair 2: "$1,000 later is the same as $1,000 now"

At 5%, the present value of $1,000 due in ten years is:

$$
\frac{1000}{1.05^{10}} \approx 613.91
$$

Put $613.91 aside today and it grows to about $1,000. Having the full $1,000 today would let you end with about $1,629. The two are equal only if the rate is zero.

#### Back to Poway

The repayment was about 9.3 times the principal. As a simplification, pretend it was all paid at once after 40 years. A rate of 5.7% gives:

$$
105 \times 1.057^{40} \approx 964 \text{ million dollars}
$$

That is close to $981 million, so an ordinary-looking yearly rate can produce an enormous total over a long enough time.

This is **not the actual rate on the loan**. Real payments were spread over the later years. [Inference] Because some came due before year 40, the actual rate would be higher than this simplified figure.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A friend says, "4% a year for 25 years is 100%, so $500 becomes $1,000." The interest stays in the account. Without calculating the final figure, explain whether the true total is higher or lower, and why.

> [!check]- Answer & Why  
> **Higher.** The first year's 4% is calculated on $500, but later years' 4\% is calculated on $500 *plus earlier interest*. Adding $20 a year ignores that growing base. The actual total is about $1,333.

> [!question] Apply it to a new case  
> A government offers a factory a choice of grants (money it does not have to repay): **$2 million today** or **$2.5 million in 5 years**. A news report calls the second "25% more generous."
>
> 1. Judge that claim using a 6% yearly rate.
> 2. Does your ranking hold at 3%?
>
> Useful values: $1.06^5 \approx 1.338$ and $1.03^5 \approx 1.159$.

> [!check]- Answer & Why
>
> 1. $2.5 / 1.338 \approx 1.87$ million dollars today. This is **less** than $2 million. The "25% more" compares amounts paid at different dates.
> 2. $2.5 / 1.159 \approx 2.16$ million dollars today. Now the later grant is **worth more**. A lower rate means less growth to undo, so later money keeps more of its value today. Any present value claim should state its rate.

### Retention Anchors

**Core primitives**

- A **rate** is a percentage per period, applied to a stated base.
- **Compounding:** $A_t = A_0 (1+r)^t$
- **Present value:** $A_0 = A_t / (1+r)^t$

**Causal edges**

- Earnings stay in → the base grows → the same rate produces more money each year.
- Higher rate or longer time (with a positive rate) → larger future amount.
- Higher rate or longer delay (with a positive rate) → smaller present value of a fixed later payment.

**Boundary conditions**

- The short formula needs the **same rate every period**. If rates differ, multiply one year at a time. Up 10% then down 10% gives $1.10 \times 0.90 = 0.99$, which is 1% below the start.
- Match the rate to the period: a yearly rate goes with a count of years.
- These examples assume promised payments actually arrive.
- These calculations count money, not what that money can buy.
- Several payments on different dates must each be discounted separately and then added.
