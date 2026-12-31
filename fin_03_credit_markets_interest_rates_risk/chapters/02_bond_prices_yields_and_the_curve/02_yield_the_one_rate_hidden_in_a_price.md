## Yield: The One Rate Hidden in a Price

### Advance Organizer

**Where you are.** You know that a bond is a bundle of dated promises: fixed payments on fixed dates, each worth its present value today, and the price is the sum of those values.

**The problem.** In March 2023, Silicon Valley Bank announced a loss of about $1.8 billion on bonds it had sold after interest rates rose, and it failed within days. Many of its bonds were considered very safe from default. To see how a safe bond can lose money, you need to read the interest rate that is hidden inside its price.

**Words used below:**

| Term | Plain meaning |
| --- | --- |
| Face value | The principal repaid at maturity (here usually $100) |
| Coupon rate | The yearly coupon as a percentage of face value |
| Market price | What a buyer will pay for the bond today |
| AAA rating | A rating agency's top grade: its opinion that default is very unlikely |

All bonds below pay one coupon a year, and prices are worked out just after any coupon has been paid.

> [!question] Entry Prediction  
> Harbor Bank (an invented example) paid $100 for a 3-year bond with face value $100 and a 3% coupon rate. The next day, new bonds that are just as safe pay 5%. The old bond's issuer is perfectly healthy.
>
> 1. Will a buyer pay more than, less than, or exactly $100 for Harbor's bond?
> 2. Will that buyer earn 3% a year?

> [!check]- Answer & Why
>
> 1. **Less than $100.** Nobody will pay $100 for $3 a year when the same $100 buys $5 a year elsewhere. The price has to drop until the old bond is as good a deal as the new one.
> 2. **No, about 5%.** The buyer receives the same $3 coupons but pays less and still collects $100 at maturity. That gain makes up the gap.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

Harbor's bond still promises exactly the same money:

| Year | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Payment | $3 | $3 | $103 |

A buyer who wants 5% a year discounts every payment at 5%:

$$
\frac{3}{1.05}+\frac{3}{1.05^2}+\frac{103}{1.05^3} = 2.86+2.72+88.98 \approx 94.55
$$

(The rounded parts add to 94.56. Keeping all the decimals gives 94.55.)

The rate rose by 2 percentage points (200 basis points). The price fell by $5.45, which is 5.45\% of $100. These are different measurements, so keep their units apart.

Repeat the calculation at other rates:

| Rate the buyer requires | Price of the 3% bond | Name for this situation |
| --- | --- | --- |
| 1% | $105.88 | **Premium**: price above face value |
| 3% | $100.00 | **Par**: price equals face value |
| 5% | $94.55 | **Discount**: price below face value |

#### Step 2: The structure

```mermaid
flowchart TD
    A["Fixed promised payments"] --> C["Price = sum of present values"]
    B["Required yield rises"] --> D["Every discount factor shrinks"]
    D --> C
    C --> E["Price falls"]
```

#### Step 3: The general rule

Let $P$ be the price, $C$ the yearly coupon, $F$ the face value, $n$ the years to maturity and $y$ a rate written as a decimal:

$$
P=\frac{C}{1+y}+\frac{C}{(1+y)^2}+\dots+\frac{C+F}{(1+y)^n}
$$

The **yield to maturity** (or just **yield**) is the single value of $y$, used for every payment date, that makes the right side equal the market price.

So the formula can be read in two directions. If you know the required yield, you can calculate the price. If you know the market price, you can search for the yield.

#### Why price must fall when yield rises

This is the **inverse price–yield link**. Follow one term of the formula:

1. $y$ goes up, so $(1+y)^t$ gets bigger for every payment year $t$.
2. The payment on top of the fraction does not change.
3. A fixed positive amount divided by a bigger number is smaller.
4. Every term shrinks, so their sum, $P$, must shrink.

Run the steps backwards for a falling yield: every term grows, so the price rises.

#### Why coupon versus yield tells you which side of par

Work backwards from maturity for the 3% bond at a 3% yield:

- One year before the end: $103/1.03 = 100$.
- Two years before: you will hold something worth 100 plus a 3 coupon a year later, so again $103/1.03 = 100$.
- Each earlier year repeats this, so the price is par.

Now raise the yield above 3%. The inverse link says the price drops below par. Lower the yield below 3% and the price rises above par.

| Compare | Price | Reason |
| --- | --- | --- |
| Coupon rate < yield | Discount | The coupons pay too little, so a lower price makes up the difference |
| Coupon rate = yield | Par | The coupons pay exactly the required rate |
| Coupon rate > yield | Premium | The coupons pay extra, so buyers pay extra for them |

### Worked → Faded Practice + Misconception Repair

#### Worked example: find the yield by trial and error

A 3-year bond has face value $100, a 4\% coupon rate and a market price of **$94.65**. Find its yield.

**1. Predict the side.** The price is below par, so the yield must be **above 4%**. This tells you where to start searching.

**2. Guess 5% and price the bond.**

$$
\frac{4}{1.05}+\frac{4}{1.05^2}+\frac{104}{1.05^3}\approx 97.28
$$

This is higher than 94.65. A price that is too high means the guess is **too low**, so raise it.

**3. Guess 7%.**

$$
\frac{4}{1.07}+\frac{4}{1.07^2}+\frac{104}{1.07^3}\approx 92.13
$$

Now the price is too low, so the answer lies between 5% and 7%.

**4. Guess 6%.**

$$
\frac{4}{1.06}+\frac{4}{1.06^2}+\frac{104}{1.06^3}\approx 94.65
$$

It matches. **The yield is 6%.** If it had not matched, you would keep narrowing the range.

**5. Interpret it.** You pay $94.65 and are promised $4+4+104 = 112$. Your return comes from the coupons **and** from the $5.35 gap between your price and the face value.

#### Faded practice

A 2-year bond has face value $100, a 5\% coupon rate and a price of **$96.38**. A first guess of 6% gives a price of $98.17.

> [!question] Finish the search  
> Before calculating: was your starting direction "above 5%" or "below 5%", and why? Should the next guess be higher or lower than 6%? Then find the yield.

> [!check]- Answer & Why
>
> - **Above 5%**, because the price is below par.
> - **Higher than 6%**, because $98.17 is above the market price. A higher yield pulls the price down.
> - Try 7%: $5/1.07 + 105/1.07^2 = 4.67 + 91.71 = 96.38$. **The yield is 7%.**

#### Misconception 1: "The coupon rate is what a buyer earns today"

The coupon rate is set against **face value**. It fixes the size of the payments and ignores what you paid for them.

In the worked example, the coupon rate is 4% and the yield is 6%. Even dividing the coupon by the price, $4/94.65 \approx 4.23\%$, falls short, because it leaves out the $5.35 gained at maturity.

Yield has conditions too. It is a **promised** rate: you get it if the issuer pays in full, you hold to maturity, and each coupon is reinvested at that same yield.

#### Misconception 2: "Rising rates are good news for holders of existing fixed-rate bonds"

New money can be lent at the higher rate, but money already locked into an old bond cannot. The holder's coupons stay the same while the bond's market price falls.

A AAA rating does not prevent this. The rating is about the chance of **default**, and Harbor's price fell with no change in that chance. A top rating also does not rule out rare, severe losses.

Return to the bank from *The Bank That Bought Safe Bonds*. Suppose Harbor holds $10 million in cash and $100 million face value of the 3% bond, and owes depositors $106 million:

| ($ millions) | Bonds at face value | Bonds at market price (5% yield) |
| --- | --- | --- |
| Cash + bonds | 10 + 100 = 110 | 10 + 94.55 = 104.55 |
| Deposits | 106 | 106 |
| Equity | **+4** | **−1.45** |

If depositors stay, and the issuer pays, the bonds still repay $100 million at maturity. If depositors withdraw more than the $10 million in cash, Harbor must sell bonds at the lower price and the loss becomes real.

Depositors who see the right-hand column also have a reason to leave first. During a panic, "short of cash" and "short of assets" cannot be judged separately: the need for cash decides which column counts.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Without saying "because they move in opposite directions," explain to a new colleague why a rise in yield must lower the price of a fixed-payment bond.

> [!check]- Answer & Why  
> The bond's payments are fixed. A higher yield means each payment is divided by a larger number, so each present value is smaller. The price is the sum of those present values, so it falls.
>
> In economic terms, a buyer who can earn more elsewhere will only take the same payments at a lower price.

> [!question] New case  
> A fund buys a 2-year AAA bond with face value $100 and a 6\% coupon rate for **$103.77**. A manager says, "We earn 6% and, with that rating, we cannot lose."
>
> 1. Predict whether the yield is above or below 6%, then find it by trial and error.
> 2. Right after the purchase, the yield on this bond jumps to 7% and investors in the fund demand their cash. What happens?

> [!check]- Answer & Why  
> **1. Below 6%**, because the price is at a premium.
>
> - Try 5%: $6/1.05 + 106/1.05^2 = 101.86$. This is below 103.77, so the guess is too high.
> - Try 4%: $6/1.04 + 106/1.04^2 = 103.77$. **The yield is 4%**, not 6%. Part of each large coupon offsets the $3.77 paid above face value, which is not repaid.
>
> **2.** The new price is $6/1.07 + 106/1.07^2 = 98.19$. The bond has lost $5.58, or about 5.4% of the purchase price. The bond is now at a discount because its 6% coupon rate is below the 7% yield.
>
> To raise cash, the fund must sell near $98.19, turning the fall into a real loss. The AAA rating speaks to repayment by the issuer and gives no promise about the sale price today.

### Retention Anchors

**Core primitives**

- **Yield to maturity:** the one rate that makes the summed present values equal the market price.
- **Par, premium, discount:** price equal to, above, or below face value.
- **Coupon rate:** sets the payments. **Yield:** reflects the price paid for them.

**Causal edges**

- Yield up → each present value down → price down.
- Yield down → each present value up → price up.
- Coupon rate below yield → discount. Equal → par. Above → premium.
- Lower market price + forced sale → realized loss → less equity.

**Boundary conditions**

- The inverse link is shown here for positive payments that stay fixed when the yield changes.
- Yield is not a guaranteed return: default, early sale, or a different reinvestment rate can change what you earn.
- A top rating does not protect the market price from a rise in yield.
- A hedge (an offsetting position) can reduce this price risk, but it does not remove all risk. For example, it can bring margin calls that need cash before the matching gain arrives.

**Next:** *Bump and Reprice* uses the same move (change the yield, recalculate the price) to compare different bonds.
