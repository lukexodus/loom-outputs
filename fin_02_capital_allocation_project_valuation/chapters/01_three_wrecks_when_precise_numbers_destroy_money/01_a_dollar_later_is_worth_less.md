## A Dollar Later Is Worth Less

### Advance Organizer

**Where you are.** This chapter looks at deals where neat-looking numbers lead to bad money decisions. One basic error is treating money received in different years as if it were the same thing.

**What you already have.** From *Compounding and Annualized Growth*: money growing at rate $r$ per year for $t$ years is multiplied by $(1+r)^t$.

**Problem solved here.** A buyer offers you money later instead of money now. You need a fair way to compare the two. This is the starting step of **discounted cash flow (DCF)** valuation, which means judging something by what its future money is worth today.

> [!question] Entry Prediction  
> A company is selling a warehouse and has two offers:
>
> - **Offer A:** $1,000,000 today
> - **Offer B:** $1,100,000 in 2 years
>
> Assume prices will not rise at all. The company can put money into another opportunity, about as risky as Offer B, that earns 8% per year.
>
> Which offer is better? Would your answer change if that other opportunity earned only 3%? Commit to both answers before opening the check.

> [!check]- Answer & Why  
> **At 8%, take A.** Invested for 2 years, $1,000,000 becomes $1{,}000{,}000 \times 1.08^2 = \$1{,}166{,}400$, which beats $1,100,000.
>
> **At 3%, take B.** Now A grows only to $1{,}000{,}000 \times 1.03^2 = \$1{,}060{,}900$, which is less than $1,100,000.
>
> The offers did not change. What you could do with the money in the meantime changed.

### Concrete-to-Abstract Model

#### The broken comparison

Suppose the finance team writes: "Offer B is $100,000 better, because $1,100,000 − $1,000,000 = $100,000."

The subtraction is correct, but the comparison is broken. One amount is available today and the other in 2 years. Money available today can be put to work during those 2 years.

#### Step 1: Ask what you give up

Accepting B means waiting, so you give up whatever today's money could have earned.

**Opportunity cost** is what you give up by not taking your best alternative. For money, it is the return on the best alternative of **about the same risk**. A **return** is what money earns, stated here as a percentage per year.

That rate is your **required return**: the least an offer must match to be worth choosing. Here it is 8%.

The "same risk" condition matters. A very safe bank deposit is not a fair match for a shaky promise, and a long-shot gamble is not a fair match for a safe one.

#### Step 2: Run compounding backwards

Compounding asks, "What will today's money become?" Now ask the reverse: "How much money today would become $1,100,000 in 2 years?"

Call that unknown amount $x$:

$$
x \times 1.08^2 = 1{,}100{,}000
$$

$$
x = \frac{1{,}100{,}000}{1.1664} \approx \$943{,}073
$$

Offer B is as good as about $943,073 today, which is less than Offer A's $1,000,000.

Working backwards like this is called **discounting**. The result, an amount expressed in today's money, is the **present value (PV)**.

#### The structure

```mermaid
flowchart LR
    A["Best alternative of similar risk"] -->|"sets the rate r"| P["Today: present value PV"]
    P -->|"compounding: multiply by (1 + r)^t"| C["Year t: cash amount C"]
    C -->|"discounting: divide by (1 + r)^t"| P
```

$$
PV = \frac{C}{(1+r)^t}
$$

- $C$ is the cash received later.
- $r$ is the required return per year, written as a decimal (8% = 0.08).
- $t$ is the number of years you wait.

**The rule that always holds:** compare amounts of money only after expressing them at the same date.

#### Which way does value move?

Here is the present value of $1,000 received later:

| Required return | Wait 2 years | Wait 10 years |
| --- | --- | --- |
| 5% | $907.03 | $613.91 |
| 10% | $826.45 | $385.54 |

- **Higher $r$, lower PV.** Your alternative grows faster, so you need less money today to match the later amount.
- **Longer $t$, lower PV.** Today's money has more time to grow, so a smaller starting amount is enough.

Both statements assume $r$ is above zero.

### Worked → Faded Practice + Misconception Repair

#### Worked example

A firm sells one of its business units. The buyer offers **$3,800,000 today** or **$5,000,000 in 4 years**. The buyer might struggle to pay later. Lending to a similarly risky company earns 9% a year, while a very safe bank deposit earns 4%.

| Step | Work | Why |
| --- | --- | --- |
| 1. Date each amount | $3.8 million is at year 0 (today); $5 million is at year 4 | Different dates cannot be compared directly |
| 2. Choose $r$ | 9% | The later payment is risky, so compare it with something similarly risky |
| 3. Find the growth multiplier | $1.09^4 = 1.41158$ | This is what 4 years of compounding does |
| 4. Divide | $5{,}000{,}000 / 1.41158 \approx \$3{,}542{,}126$ | This undoes the growth and gives PV |
| 5. Compare today's amounts | $3,800,000 > $3,542,126 | **Take the money today** |

**Check by running forwards:** $3,800,000 invested at 9\% becomes about $5,364,010, which beats $5,000,000.

**What the wrong rate would do:** using the bank's 4% gives a PV of about $4,274,021 and reverses the decision. The arithmetic would be flawless, but the rate would describe the wrong alternative.

In a spreadsheet, keep the three inputs apart from the calculation:

| Cell | Meaning | Entry |
| --- | --- | --- |
| B1 | Later cash | `5000000` |
| B2 | Required return | `9%` |
| B3 | Years | `4` |
| B4 | Present value | `=B1/(1+B2)^B3` |

#### Your turn (faded step)

> [!question] Complete the comparison  
> A city can receive **$1,600,000 today** or **$2,000,000 in 3 years** from a private company. An alternative of similar risk earns 7% a year.
>
> - Given: the dates are year 0 and year 3.
> - Given: $r = 0.07$.
> - **You do:** find the growth multiplier, find the present value of the later payment, and choose.

> [!check]- Answer & Why  
> Multiplier: $1.07^3 = 1.225043$
>
> Present value: $2{,}000{,}000 / 1.225043 \approx \$1{,}632{,}596$
>
> **Choose the later payment.** It is worth about $1,632,596 today, more than $1,600,000. Money today does not automatically win. The later amount only has to be large enough to make up for what you give up by waiting.
>
> If you got about $1,652,893, you divided by $1.21 = 1 + 3 \times 0.07$. That leaves out the growth earned on earlier growth.

#### Misconception repair: "We discount only because of inflation"

**Inflation** is a general rise in prices over time, so each dollar buys less.

Test the claim by removing inflation completely. Prices are frozen, and you can still earn 5% elsewhere at similar risk.

- $1,000 received today becomes $1,050 in a year, which buys more than $1,000 does.
- So $1,000 arriving in a year is worth only $1{,}000 / 1.05 = \$952.38$ today.

Inflation is gone, but discounting remains. The required return can reflect several things:

- **Waiting:** you cannot use the money in the meantime.
- **Risk:** riskier alternatives usually have to offer more.
- **Expected inflation:** people usually demand more when they expect prices to rise.

Inflation can push $r$ up, but it is not the only reason $r$ exists. An ordinary quoted interest rate already reflects expected inflation, so do not reduce the cash a second time for it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a colleague why a higher required return makes a future payment worth less today. Do not answer with "because the formula divides by a bigger number."

> [!check]- Answer & Why  
> A strong answer: "A higher required return means my alternative grows money faster. I therefore need to invest less today to end up with the same later amount. The promised payment is worth only as much as that smaller starting sum."
>
> The key link is **what you could earn elsewhere → how much you need today → present value**. The promised cash itself has not changed.

> [!question] 2. Apply it to a new case  
> A software maker settles a dispute and may choose **$600,000 in 2 years** or **$700,000 in 5 years**. Both payments carry similar risk.
>
> (a) Which is worth more if the required return is 6%?  
> (b) The required return falls to 3%. Predict what happens to each present value, then calculate and choose.

> [!check]- Answer & Why  
> **(a) At 6%, the earlier payment wins.**
>
> - $600{,}000 / 1.06^2 \approx \$533{,}998$
> - $700{,}000 / 1.06^5 \approx \$523{,}081$
>
> The extra $100,000 does not make up for 3 more years of waiting.
>
> **(b) At 3%, both values rise and the later payment wins.**
>
> - $600{,}000 / 1.03^2 \approx \$565{,}558$
> - $700{,}000 / 1.03^5 \approx \$603{,}826$
>
> The later value rises more because the rate change compounds over 5 years instead of 2. Waiting now costs less, so the larger, later amount comes out ahead.

### Retention Anchors

**Core ideas**

- **Required return:** what your best alternative of similar risk would earn.
- **Discounting:** compounding run backwards.
- **Present value:** $PV = C/(1+r)^t$.

**Cause and effect** (other things unchanged, with positive cash and $r > 0$)

- $r$ rises → PV falls.
- $t$ rises → PV falls.
- $C$ rises → PV rises.

**Boundaries**

- If $r = 0$, later and present amounts are equal. If $r$ is below zero, which has occurred for some interest rates, the later amount has a *higher* present value than its face amount.
- Zero inflation does not mean $r = 0$.
- If the later amount is uncertain, use its scenario-weighted value for $C$, and still choose $r$ from an alternative of similar risk.
- This unit handles **one** later payment.
