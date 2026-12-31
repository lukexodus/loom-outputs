## The Yield Curve: A Rate for Every Date

### Advance Organizer

**Position.** Chapter 2 of 9, *Bond Prices, Yields and the Curve* (unit 15 of 56). The next unit derives a shortcut for how one payment's price responds to its rate.

**Prerequisites.**

- **A credit cycle inverts (ch01.it02):** when a boom turns, short-term rates can rise above long-term rates, lenders tighten standards and borrowers who rely on refinancing get squeezed.
- **A bond is a bundle of dated promises (ch02.it01):** each coupon and the final principal is a separate payment on a separate date.
- **Yield (ch02.it02):** yield to maturity is the one rate that, applied to every payment, reproduces the bond's price.

**Problem solved.** Money for one year and money for ten years usually carry different rates. This unit prices each payment at the rate for its own date, then shows why that matters to a lender that borrows short and lends long.

**The case behind it.** Silicon Valley Bank (SVB) took in large deposits in 2020 and 2021, when rates were very low, and put much of the money into long-term US government bonds and government-backed bonds paid from pools of home loans. In 2022 the US central bank raised short-term rates sharply, and the market value of those bonds fell. At the end of 2022, one large block of them was worth about $15 billion less than the value shown in SVB's accounts, close to its total equity of about $16 billion. In March 2023 SVB announced a loss on bonds it had sold, depositors rushed to withdraw, and regulators closed it.

> [!question] Entry Prediction  
> A bank buys a 3-year bond paying 40 a year plus 1,000 at the end. It funds the purchase mostly with deposits whose rate resets every year.
>
| Time until payment | 1 year | 2 years | 3 years |
| --- | --- | --- | --- |
| Rate before | 2% | 3% | 4% |
| Rate after | 6% | 5.5% | 5% |
>
> Nobody defaults. (a) Which does more damage to the bond's price: the 4-point rise at 1 year or the 1-point rise at 3 years? (b) What happens to the bank's yearly income?

> [!check]- Answer & Why  
> **(a) The 1-point rise at 3 years.** Only 40 arrives at year 1, while 1,040 arrives at year 3. A large payment far away outweighs a large rate change on a small, near payment.
>
> **(b) Income is squeezed and can turn negative.** The coupon stays at 40, but the deposit cost follows the 1-year rate, which tripled.

---

### Concrete-to-Abstract Model

#### Concrete: one bond, three dates, three rates

The bond above is three separate promises. The market charges a different yearly rate for waiting one, two or three years.

| Payment date | Amount | Rate for that date | Present value |
| --- | --- | --- | --- |
| Year 1 | 40 | 2% | $40/1.02 = 39.22$ |
| Year 2 | 40 | 3% | $40/1.03^2 = 37.70$ |
| Year 3 | 1,040 | 4% | $1040/1.04^3 = 924.56$ |
| **Price** |  |  | **1,001.48** |

#### Representational: the curve

The **yield curve** plots today's yearly rate against the time until payment, for borrowers of the same default risk, in the same currency.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340" role="img" aria-label="Upward-sloping curve A at 2, 3 and 4 percent and inverted curve B at 6, 5.5 and 5 percent" font-family="sans-serif" font-size="13" fill="currentColor">  
 <title>Two yield curves over the same three dates (svg_diagram)</title>  
 <text x="300" y="22" text-anchor="middle" font-size="15">Same three dates, two shapes (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1" opacity="0.25">  
 <line x1="80" y1="208" x2="520" y2="208" />  
 <line x1="80" y1="136" x2="520" y2="136" />  
 <line x1="80" y1="64" x2="520" y2="64" />  
 </g>  
 <line x1="80" y1="280" x2="520" y2="280" stroke="currentColor" />  
 <line x1="80" y1="45" x2="80" y2="280" stroke="currentColor" />  
 <text x="70" y="284" text-anchor="end">0%</text>  
 <text x="70" y="212" text-anchor="end">2%</text>  
 <text x="70" y="140" text-anchor="end">4%</text>  
 <text x="70" y="68" text-anchor="end">6%</text>  
 <text x="120" y="300" text-anchor="middle">1 year</text>  
 <text x="300" y="300" text-anchor="middle">2 years</text>  
 <text x="480" y="300" text-anchor="middle">3 years</text>  
 <text x="300" y="325" text-anchor="middle">Time until payment</text>  
 <g stroke="currentColor" stroke-dasharray="2 4" opacity="0.6">  
 <line x1="120" y1="208" x2="120" y2="64" />  
 <line x1="300" y1="172" x2="300" y2="82" />  
 <line x1="480" y1="136" x2="480" y2="100" />  
 </g>  
 <text x="126" y="142">+4 points</text>  
 <text x="306" y="130">+2.5</text>  
 <text x="486" y="123">+1</text>  
 <polyline points="120,208 300,172 480,136" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
 <polyline points="120,64 300,82 480,100" fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="9 5" />  
 <g fill="`#2f7ed8`">  
 <circle cx="120" cy="208" r="5" /><circle cx="300" cy="172" r="5" /><circle cx="480" cy="136" r="5" />  
 <text x="120" y="228" text-anchor="middle">2%</text>  
 <text x="300" y="192" text-anchor="middle">3%</text>  
 <text x="480" y="156" text-anchor="middle">4%</text>  
 <text x="496" y="141">A: upward</text>  
 </g>  
 <g fill="`#d9534f`">  
 <circle cx="120" cy="64" r="5" /><circle cx="300" cy="82" r="5" /><circle cx="480" cy="100" r="5" />  
 <text x="120" y="52" text-anchor="middle">6%</text>  
 <text x="300" y="70" text-anchor="middle">5.5%</text>  
 <text x="480" y="88" text-anchor="middle">5%</text>  
 <text x="496" y="104">B: inverted</text>  
 </g>  
</svg>

| Shape | Meaning | Example |
| --- | --- | --- |
| **Upward-sloping** | Longer waits carry higher rates | A: 2%, 3%, 4% |
| **Inverted** | Shorter waits carry higher rates | B: 6%, 5.5%, 5% |

#### Abstract: the invariant

A **maturity-specific discount rate** $r_t$ is the yearly rate used for a single payment arriving $t$ years from now. With payment $C_t$ on date $t$:

$$
P = \frac{C_1}{1+r_1} + \frac{C_2}{(1+r_2)^2} + \dots + \frac{C_n}{(1+r_n)^n}
$$

**Each date's payment is discounted at that date's rate.** For a zero-coupon bond, its yield to maturity is the curve's rate for its date.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a lender meets an inversion

**Setup.** The bank buys the bond for 1,001.48 using 980 of deposits and 21.48 of equity. The equity cushion is deliberately thin so the effect is visible. Assume deposits pay the 1-year rate. Curve A then jumps to curve B before any coupon is paid.

**Step 1: reprice each payment.** *Why:* market value depends on today's rate for each remaining date.

| Date | Value on A | Value on B | Loss |
| --- | --- | --- | --- |
| Year 1 | 39.22 | $40/1.06 = 37.74$ | 1.48 |
| Year 2 | 37.70 | $40/1.055^2 = 35.94$ | 1.77 |
| Year 3 | 924.56 | $1040/1.05^3 = 898.39$ | 26.17 |
| **Total** | **1,001.48** | **972.07** | **29.41** |

The total is computed before rounding. The smallest rate rise causes the largest loss because it applies to the largest and most distant payment.

**Step 2: recompute yearly income.** *Why:* the bond's coupon is fixed, while the deposit cost resets.

- Before: $40 - 0.02 \times 980 = 40 - 19.60 = +20.40$
- After: $40 - 0.06 \times 980 = 40 - 58.80 = -18.80$

**Step 3: apply the balance-sheet identity at market value.** *Why:* a sale today brings in the market price, not the repayment value.

- Before: $1001.48 - 980 = +21.48$
- After: $972.07 - 980 = -7.93$

Selling everything would no longer repay the depositors.

**Step 4: test "just wait until maturity."** *Why:* waiting works only if the funding stays and remains affordable. If the 1-year rate stayed at 6% for all three years, the income shortfalls would total $3 \times 18.80 = 56.40$. The bond's 1,000 principal exceeds the 980 of deposits by only 20. The bank ends at least 36.40 short, even though the bond paid in full.

```mermaid
flowchart TD
    A["Curve A jumps to curve B<br/>short rate now above long rate"]
    A --> B["Deposit cost resets<br/>19.60 to 58.80"]
    A --> C["Rates on the bond's dates rise<br/>price 1,001.48 to 972.07"]
    B --> D["Yearly income turns negative"]
    C --> E["Market-value equity below zero"]
    D --> F["Depositors doubt the bank"]
    E --> F
    F --> G["Run: cash needed now"]
    G --> H["Forced sale: paper loss becomes real"]
    H --> F
    H --> I["Contagion: lenders with similar<br/>holdings and funding are questioned"]
```

#### Faded practice

> [!question] Faded step 1: price off a new curve  
> A bond pays 30, 30 and then 530 at years 1, 2 and 3. The rates are 5%, 4.5% and 4%. The first two present values are $30/1.05 = 28.57$ and $30/1.045^2 = 27.47$. Find the third present value and the price, then name the shape.

> [!check]- Answer & Why  
> Third value: $530/1.04^3 = 471.17$. Price: $28.57 + 27.47 + 471.17 = 527.21$.
>
> The curve is **inverted**, since $5\% > 4.5\% > 4\%$. The year-3 payment uses 4% and an exponent of 3 because both the rate and the waiting time belong to that date.

> [!question] Faded step 2: income squeeze  
> A lender holds that bond and owes 480 of deposits at the 1-year rate. Find its yearly income at 5%, then at 7%.

> [!check]- Answer & Why  
> At 5%: $30 - 24.00 = +6.00$. At 7%: $30 - 33.60 = -3.60$.
>
> The income side depends on the short rate because that is what the lender pays to keep its funding. The coupon was fixed when the bond was issued.

#### Misconception repair: "there is one interest rate at any moment"

**Test it.** Price the original bond on curve A using only the 1-year rate of 2% for all three payments. The result is 1,057.68, which is 56.20 more than 1,001.48. A buyer using that single rate would overpay.

**What about yield to maturity?** The bond's yield at 1,001.48 is about 3.95%. That is a one-number summary of *this bond's* three rates, weighted toward year 4% because most of the money arrives then. A different bundle of payments on the same curve can have a different yield.

**Shape is not direction.** "Inverted" compares rates across dates on one day. It does not say which way any rate moved. If curve A became 6%, 4%, 3%, it would be inverted, yet a single payment due in year 3 would **gain** value because its rate fell from 4% to 3%.

#### Three related traps

| Claim | Why it fails |
| --- | --- |
| "AAA, the top grade from a credit rating agency, means a large loss is very unlikely." | A rating addresses default. The price of a bond that never defaults still falls when the rates for its dates rise. |
| "A hedge removes the risk." | A hedge tied to one point on the curve may miss a move at another. It can also demand cash: in 2022, a jump in long-term UK government bond rates caused margin calls on pension funds' hedging positions and pushed them to sell. |
| "The bank is only short of cash; its value is a separate matter." | In a panic the two feed each other. Withdrawals force sales at curve-based or worse prices, and the losses cause more withdrawals. |

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> In a short causal chain, explain how an inversion can sink a lender that borrows short and lends long even if every borrower pays in full.

> [!check]- Answer & Why
>
> 1. The short rate rises, so funding becomes more expensive each time it resets.
> 2. Income from older, fixed payments does not rise with it, so the yearly margin shrinks or turns negative.
> 3. If the rates for the loan's dates also rose, its market value falls and the equity cushion shrinks.
> 4. Funders who see this may withdraw or refuse to refinance.
> 5. The lender then sells at market value, turning a paper loss into a real one.
>
> Full repayment arrives too late, and may be too small to cover the added funding cost. The inversion alone does not guarantee failure: the outcome depends on what resets, what is fixed, the size of the equity cushion and whether funders stay.

> [!question] Novel application  
> A finance company owns a loan that makes one payment of 1,210 in two years. It borrows 1,040 for one year at a time.
>
| Rate | 1 year | 2 years | 10 years |
| --- | --- | --- | --- |
| Today | 4% | 6% | 6.5% |
| After the shock | 8% | 7% | 6.5% |
>
> The finance chief says: "The borrower is AAA, and we have a hedge that pays when the 10-year rate rises. We are safe."
>
> 1. Find the loan's price and the market-value equity, before and after.
> 2. If the company pays 8% in both years, what is left after repaying its debt?
> 3. Assess both of the chief's reassurances.

> [!check]- Answer & Why  
> **1. Price and equity**
>
|  | Price | Equity |
| --- | --- | --- |
| Before | $1210/1.06^2 = 1076.90$ | 36.90 |
| After | $1210/1.07^2 = 1056.86$ | 16.86 |
>
> The loan uses the 2-year rate because its only payment is two years away. More than half the equity cushion disappears.
>
> **2. Two-year outcome.** Debt grows to $1040 \times 1.08^2 = 1213.06$, so $1210 - 1213.06 = -3.06$. At a steady 4% the company would have kept $1210 - 1040 \times 1.04^2 = 85.14$. Unpaid interest is added to the borrowing here, which is why the debt compounds.
>
> **3. Reassurances.** The AAA rating speaks to whether the 1,210 will be paid, not to funding cost or today's price. The hedge pays nothing because the 10-year rate did not move. The exposure sits at 1 year (funding) and 2 years (loan value), so an offsetting position would need to respond to those rates, and could itself require cash if they moved the other way.

---

### Retention Anchors

**Core primitives**

- **Yield curve:** today's rates plotted against time until payment, for comparable default risk and one currency.
- **Maturity-specific discount rate:** the rate $r_t$ for a payment due in $t$ years.
- **Upward-sloping / inverted:** long rates above short rates / short rates above long rates.

**Causal edges**

- Payment date → its rate → its present value → summed price.
- Short rate up → funding cost up → margin on fixed-rate lending down.
- Rate for an asset's date up → asset price down → equity down.
- Funding withdrawn → forced sale → realised loss → further pressure and possible contagion.

**Boundary conditions**

- The curve used here gives rates for single payments. Published government curves often show yields on coupon-paying bonds, which can differ from these.
- Real curves can rise over some dates and fall over others.
- Actual deposit rates often lag the 1-year market rate, which softens the squeeze while depositors stay.
- Riskier borrowers pay more than the government at the same date.
- Inversion describes shape. Price changes depend on how each date's rate *moved*.
