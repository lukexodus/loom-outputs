## Spread Blowouts Without a Single Default

### Advance Organizer

**Start with two real episodes.**

- **2023, Silicon Valley Bank.** Interest rates had risen, so the market value of its long-term bonds had fallen. These were mainly US government and government-agency securities. Depositors ran, and the bank had to deal with losses that its accounting had partly left out of view.
- **March 2020, corporate bonds.** In about five weeks, the extra yield on bonds of large, well-regarded US companies went from about 1 percentage point to about 4. Government bond yields *fell* over the same weeks, yet corporate bond prices dropped sharply. Most of these companies went on making every payment.

The first episode was mainly about government interest rates. The second was about the extra yield on top of them.

**Three words to know first**

| Term | Plain meaning |
| --- | --- |
| **Government yield** ($r$) | The yield on a government bond of the same maturity, treated here as the baseline |
| **Credit spread** ($s$) | The extra yield a corporate bond pays above that baseline |
| **Spread widening** | The spread gets bigger. A large, fast widening is often called a *blowout*. |

So a corporate bond's yield is $y = r + s$.

**Goal.** Given a bond portfolio and a market shock, you will split the price change into a **rate loss** and a **spread loss**, and check whether the holder survives it.

**What you already have**

- **DV01** is the dollar change in value when a yield moves by 1 basis point (0.01 percentage point).
- **Market value** is what a bond would sell for now. **Book value** under amortized-cost accounting can ignore that change.
- **A spread pays for** expected default loss, plus a premium for bearing risk, plus a premium for being hard to sell.

**When to use this procedure:** whenever a holding's yield contains a spread, especially if the holder borrows money, can face withdrawals, or has hedged "the interest rate risk."

---

> [!question] Entry Prediction  
> A fund owns $100 million of 5-year corporate bonds. Government yields fall by 0.50 points. The bonds' spread widens by 3 points. No company misses any payment.
>
> Does the fund gain, lose, or break even? Commit to a rough dollar figure before reading on.

> [!check]- Answer & Why  
> It **loses about $11 million**. The bond's yield is government yield plus spread, so it rises by $-0.50 + 3.00 = 2.50$ points. A higher yield means a lower price today.
>
> The tempting answer is "no default, so no loss." That confuses the *promised payments*, which have not changed, with *what those promises are worth today*, which has.

---

### Conceptual Why + Worked Example

#### See it with one bond

Take a zero-coupon bond that promises $100 in five years. The government yield is 3% and the spread is 1%.

|  | Before | After |
| --- | --- | --- |
| Promised payment in year 5 | $100 | $100 |
| Government yield $r$ | 3.00% | 2.50% |
| Spread $s$ | 1.00% | 4.00% |
| Total yield $y$ | 4.00% | 6.50% |
| Price today, $100/(1+y)^5$ | $82.19 | $72.99 |

The top row did not change. The bottom row fell by about 11%. Buyers now demand a higher return for holding the same promise, so they pay less for it.

Demand for a higher return can come from any part of the spread: a higher chance of default, more reluctance to bear risk, or more difficulty selling. A wider spread therefore does not show that any default has happened, or that one will.

#### Two legs, one price

```mermaid
flowchart TD
    G["Government yield moves"] --> RL["Rate leg of price change"]
    S["Spread moves"] --> SL["Spread leg of price change"]
    H["Government bond hedge"] -. "offsets only this" .-> RL
    RL --> V["Change in market value"]
    SL --> V
    D["Actual default: broken payment promise"] -. "separate source of loss, not needed" .-> V
    V --> E["Holder's equity = assets minus liabilities"]
    E --> Q{"Is the loss bigger than equity?"}
    Q -- "Yes" --> I["Insolvent at market value"]
    Q -- "No" --> C["Solvent, but check cash needs"]
```

#### Naming the sensitivities

You know **modified duration**: the approximate percentage price change for a 1-point move in yield. Call it $D_r$ when the thing moving is the government yield.

**Spread duration** ($D_s$) is the approximate percentage price change for a 1-point move in the *spread*, with the government yield held still.

For a plain fixed-rate bond with no early-repayment rights, $D_s$ equals $D_r$. The price depends only on the sum $r+s$, so it does not matter which part moved. Some instruments break this equality, as you will see later.

This gives the **rate vs spread loss decomposition**, where $V$ is market value:

$$
\Delta V \approx \underbrace{-D_r \, V \, \Delta r}_{\text{rate leg}} \; \underbrace{- \, D_s \, V \, \Delta s}_{\text{spread leg}}
$$

The dollar version per basis point is the **spread DV01** $= D_s \times V \times 0.0001$.

#### Complete worked example

The fund holds $100 million of the bond above.

**Step 1: Split the shock.** $\Delta r = -0.50$ points $= -50$ bp. $\Delta s = +3.00$ points $= +300$ bp.  
*Why:* the two moves have different causes and different hedges.

**Step 2: Find the sensitivities.** For a zero-coupon bond, $D_r = 5/1.04 = 4.81$, and here $D_s = 4.81$.  
*Why:* use the duration at the *starting* yield, because that is where the shock begins.

**Step 3: Convert to DV01.** $4.81 \times 100{,}000{,}000 \times 0.0001 \approx$ $48,077 per bp, for both rate and spread.  
*Why:* dollars can be added across holdings, while percentages cannot be added directly.

**Step 4: Compute each leg.**

| Leg | Calculation | Result |
| --- | --- | --- |
| Rate | yields fell 50 bp: $+50 \times 48{,}077$ | **+$2.40m** |
| Spread | spread rose 300 bp: $-300 \times 48{,}077$ | **−$14.42m** |
| Total, first estimate | sum | **−$12.02m** |
| Default loss | no promise broken | **$0** |

*Why report them separately:* the total hides that the spread did all the damage while government yields were helping.

**Step 5: Check the size of the shock.** A 250 bp net move is large. This bond's convexity of about 27.7 adds back $\tfrac12 \times 27.7 \times (0.025)^2 \approx 0.87\%$. The estimate becomes −$11.15m. Exact repricing gives **−$11.20m**.  
*Why:* the straight-line estimate overstates losses for plain bonds when moves are large.

**Step 6: Ask who is holding it.** Suppose the fund bought the $100m with $10m of its own equity and $90m of repo borrowing. Equity is now $10 - 11.20 = -1.20$ million.

The fund is **insolvent at market value with zero defaults**. Its lender will also see weaker collateral and demand cash, which can force sales before any recovery in price.

---

### Faded Example

A fund holds two plain fixed-rate bonds. Government yields **fall 40 bp** at every maturity. The fund had hedged its rate risk with an offsetting position in government bonds that has the same total rate DV01.

|  | Bond A | Bond B |
| --- | --- | --- |
| Market value | $60m | $40m |
| $D_r = D_s$ | 3 | 7 |
| Rate DV01 | $18,000 | $28,000 |
| Spread widening | 150 bp | 250 bp |

> [!question] Fill in the missing steps
>
> 1. Spread loss on A = ______
> 2. Spread loss on B = ______
> 3. Rate gain on the two bonds = ______
> 4. Gain or loss on the hedge = ______
> 5. Total change for the hedged fund = ______
> 6. Did the hedge help in this scenario?

> [!check]- Answer & Why
>
> 1. $18{,}000 \times 150 =$ **$2.7m loss**. Spread DV01 equals rate DV01 for these plain bonds.
> 2. $28{,}000 \times 250 =$ **$7.0m loss**. B is the smaller holding but does most of the damage, because it has both a longer duration and a wider move.
> 3. $(18{,}000 + 28{,}000) \times 40 =$ **+$1.84m**.
> 4. **−$1.84m**. The hedge is built to move opposite to the bonds when government yields move, so it loses when yields fall.
> 5. $-9.7 + 1.84 - 1.84 =$ **−$9.70m**.
> 6. **No.** Without it the loss would have been $7.86m. The hedge did its job, which was to cancel the rate leg. It was never able to cancel the spread leg.
>
> A hedge removes the risk it is matched to. It does not remove all risk. Here the rate leg happened to be helping, so removing it made this outcome worse.

---

### Boundary Conditions & Failure Modes

#### 1. Averaging the spread moves carelessly

In the faded example, the portfolio spread duration is $0.6 \times 3 + 0.4 \times 7 = 4.6$. The value-weighted average widening is $0.6 \times 150 + 0.4 \times 250 = 190$ bp. Multiplying them gives a loss of $8.74m, but the correct figure is $9.70m.

The longer bond also had the bigger move. **Compute each holding's loss first, then add.**

#### 2. Large shocks blur the split

The total exact loss is well defined. How it divides between the two legs depends on which you apply first. For the worked example:

| Order of repricing | Rate leg | Spread leg | Total |
| --- | --- | --- | --- |
| Rate first, then spread | +$2.44m | −$13.64m | −$11.20m |
| Spread first, then rate | +$2.06m | −$13.25m | −$11.20m |

State your order, or show the convexity adjustment as its own line.

#### 3. Spread duration can differ from rate duration

Some loans have a coupon that **resets** every few months to follow short-term rates. Their price barely reacts to rate moves, so $D_r$ is near zero. The extra margin over those rates is usually fixed for years, so $D_s$ can still be large.

"Low duration" may therefore mean low *rate* duration only. Bonds with call or prepayment rights also need care, because the expected payment dates can shift when rates or spreads move.

#### 4. A borrower near or in default

The price then depends mostly on how much will be recovered. A small-change duration estimate is no longer a reliable tool. Use default and recovery analysis instead.

#### 5. "It's only a paper loss"

If the issuer pays in full and you can hold to maturity, you will receive the promised cash. That condition matters a great deal.

- A forced seller turns the lower price into a realized loss.
- Selling a large amount when buyers are scarce can push the price down further.
- Lenders and depositors may act on market value even when the books do not show it.

In a panic, a shortage of cash and a shortage of equity can feed each other, so you cannot safely judge one without the other.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A fund holds:
>
| Holding | Value | $D_r$ | $D_s$ | Spread move |
| --- | --- | --- | --- | --- |
| Fixed-rate bonds | $120m | 4 | 4 | +200 bp |
| Resetting-coupon loans | $80m | 0.2 | 4.5 | +300 bp |
>
> Government yields **rise 100 bp**. No borrower misses a payment. Using first-order estimates, find the rate loss, spread loss, total loss and percentage loss. How much could a perfect government-bond rate hedge have offset?

> [!check]- Answer & Why  
> **Rate leg**
>
> - Bonds: $4 \times 120 \times 0.01 =$ $4.80m
> - Loans: $0.2 \times 80 \times 0.01 =$ $0.16m
> - Total: **$4.96m loss**
>
> **Spread leg**
>
> - Bonds: $4 \times 120 \times 0.02 =$ $9.60m
> - Loans: $4.5 \times 80 \times 0.03 =$ $10.80m
> - Total: **$20.40m loss**
>
> **Total:** $25.36m, or **12.68\%** of $200m, with zero defaults.
>
> A perfect rate hedge offsets only the **$4.96m**, leaving $20.40m. The loans have almost no rate sensitivity, yet they produce the larger spread loss.

> [!question] Problem 2: Transfer  
> A bank has this balance sheet:
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | $10m | Uninsured deposits | $60m |
| Corporate bonds (amortized cost) | $90m | Insured deposits | $32m |
|  |  | Equity | $8m |
>
> Market value equals book value at the start. Rate risk is fully hedged. The bonds have $D_s = 6$, and spreads widen 200 bp with no defaults. Depositors then withdraw $20m.
>
> Assume deposits are worth their face amount, ignore convexity, and ignore any extra price drop from selling.
>
> (a) What is equity at market value before the withdrawals? (b) What do the books show after the bank meets them? (c) Is the bank safe?

> [!check]- Answer & Why  
> **(a)** Spread loss $= 6 \times 90 \times 0.02 =$ $10.8m. Market-value equity $= 8 - 10.8 =$ **−$2.8m**. The books still show +$8m.
>
> **(b)** The bank pays $10m from cash and must sell bonds to raise another $10m. Bonds now sell for 88% of book value, so it gives up $10/0.88 =$ $11.36m of book value. The realized loss is $1.36m, and **book equity falls to $6.64m**.
>
> **(c)** **No.** The remaining bonds carry an unrealized loss of $10.8 - 1.36 =$ $9.44m, which exceeds the $6.64m of book equity. Market-value equity is still $6.64 - 9.44 = -2.80$ million. It also has no cash left, while $40m of uninsured deposits could still leave.
>
> The sale did not create the economic loss. It moved part of it onto the books. The rate hedge could not help, because the loss came from the spread. Allowing for convexity would shrink the estimated loss somewhat, probably by less than $1m, which would not rescue the $8m of equity. Extra price drops from selling would make things worse.

---

### Retention Anchors

**Decision triggers**

- You see a corporate yield: split it into $r + s$.
- You hear "rate risk is hedged": ask what happens if spreads widen.
- You hear "duration is low": ask whether that means rate duration or spread duration.
- You find a loss: compare it with equity and with the cash that could be demanded.

**Invariants**

- A wider spread lowers the price of a plain fixed-rate bond, even if every payment arrives.
- Rate loss, spread loss and default loss are separate lines.
- The two legs can point in opposite directions.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "No default means no loss" | Market value can fall heavily with every payment made |
| "Government yields fell, so my bonds rose" | Only if the spread did not widen by more (for plain bonds where $D_r = D_s$) |
| "The hedge covers it" | A government-bond hedge covers the rate leg only |
| Averaging duration and spread moves separately | Add each holding's dollar loss |
| "The books show equity, so it is solvent" | Check market value and who can demand cash |
