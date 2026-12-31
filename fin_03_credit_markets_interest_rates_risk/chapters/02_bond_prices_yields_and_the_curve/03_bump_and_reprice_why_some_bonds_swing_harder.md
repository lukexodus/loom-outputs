## Bump and Reprice: Why Some Bonds Swing Harder

### Advance Organizer

In March 2023, Silicon Valley Bank failed while holding large amounts of US government and government-backed securities. The trouble was not missed payments on those securities. Interest rates had risen sharply, and the market value of its long-dated holdings had fallen.

At the end of 2022, one block of its securities (labelled "held to maturity") was worth about $15 billion less in the market than the value shown in its accounts. The bank's total equity was about $16 billion. In March 2023 it reported a loss on securities it had sold, depositors rushed to withdraw, and regulators closed it.

This extends **The Bank That Bought Safe Bonds**: "safe from default" and "safe from price falls" are different claims.

**Goal.** Given several bonds, rank which prices will fall most when yields rise, then prove the ranking by calculation.

**You need:** **A Bond Is a Bundle of Dated Promises** (price is the sum of each payment's present value), and last unit's **yield**, the single rate that makes those present values add up to the price.

**Terms for this unit**

- **Bump:** add a stated amount to a yield, such as +100 basis points (bp), which is +1 percentage point.
- **Reprice:** calculate the price again at the new yield.
- **Rate sensitivity:** the *percentage* change in a bond's price for a stated bump.

**Use this procedure when** a bond's promised payments are fixed and you want to know what a change in yield does to its price today. Unless stated otherwise, bonds here have face value 100, pay coupons once a year, and are repriced instantly, with no time passing.

> [!question] Entry Prediction  
> Three government bonds are certain to pay. Each has a yield of 4%, which then jumps to 5%.
>
> - **A:** 2-year, 4% coupon
> - **B:** 10-year, 8% coupon
> - **C:** 10-year, zero coupon (one payment of 100 at year 10)
>
> Before calculating, rank them from largest to smallest **percentage** price fall. Do they all carry the same risk? Does B's large coupon make it the most sensitive?

> [!check]- Answer & Why  
> **C, then B, then A.** All three can be free of default risk and still have very different rate sensitivity.
>
> C makes you wait 10 years for all your money. B also runs 10 years, but hands much of its value back earlier through coupons. A is finished in 2 years. The bigger coupon makes B *less* sensitive than C.

### Conceptual Why + Worked Example

#### Why waiting matters

A bond is a bundle of dated payments, so follow one payment $X$ due in year $t$. Its present value is $X/1.04^t$ before the bump and $X/1.05^t$ after. Divide new by old:

$$
\frac{\text{new value}}{\text{old value}}=\left(\frac{1.04}{1.05}\right)^t
$$

The payment size $X$ cancels. The percentage fall depends on **how long you wait**. The higher rate is applied once for every year of waiting, so its effect compounds.

| Payment due | New value ÷ old value | Fall in present value |
| --- | --- | --- |
| Year 1 | 0.9905 | 0.95% |
| Year 2 | 0.9810 | 1.90% |
| Year 5 | 0.9533 | 4.67% |
| Year 10 | 0.9087 | 9.13% |

This gives the **maturity effect**: with the same starting yield and bump, a later single payment falls by a larger percentage. For ordinary bonds priced at or above face value, longer maturity likewise means a larger fall when coupon rates match.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![A hinged beam tilted downward. A point near the hinge has dropped a little, while a point far from the hinge has dropped much more.](Attachments/ch02_it03_v1.jpg)
*One tilt, different drops: distance from today magnifies the effect.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

In the picture, the hinge is today, distance along the beam is waiting time, and the tilt is the rate bump. The analogy breaks in two places. A beam's drop is exactly proportional to distance, while percentage falls are not (year 10 is 9.13%, less than five times year 2's 1.90%). The beam also does not show how much of a bond's value sits at each date.

#### Worked example: rank, then reprice

**Step 1. List the dated payments.** This shows where the money sits in time.

- A: 4 in year 1, then 104 in year 2.
- B: 8 in each of years 1 to 9, then 108 in year 10.
- C: 100 in year 10.

**Step 2. Predict the ranking.** C has all its value at year 10. B has some value earlier. A has all its value by year 2. Predicted: C > B > A.

**Step 3. Reprice at both yields.** Use the same payments and change only the rate, so the rate is the sole cause of the price change.

For A:

$$
P_{4\%}=\frac{4}{1.04}+\frac{104}{1.04^2}=100.00 \qquad P_{5\%}=\frac{4}{1.05}+\frac{104}{1.05^2}=98.14
$$

For B, every coupon is 8, so add the ten discount factors once and multiply by 8. Then add the present value of the 100 principal. The ten factors sum to 8.1109 at 4% and 7.7217 at 5%.

$$
P_{4\%}=8(8.1109)+\frac{100}{1.04^{10}}=132.44 \qquad P_{5\%}=8(7.7217)+\frac{100}{1.05^{10}}=123.17
$$

For C:

$$
P_{4\%}=\frac{100}{1.04^{10}}=67.56 \qquad P_{5\%}=\frac{100}{1.05^{10}}=61.39
$$

**Step 4. Convert to percentages.** You can invest the same amount in any bond, so percentage change makes the comparison fair.

$$
\text{percentage change}=\frac{P_{\text{new}}-P_{\text{old}}}{P_{\text{old}}}\times 100
$$

| Bond | Price fall per 100 face | **Percentage fall** | Loss on $1,000 invested |
| --- | --- | --- | --- |
| A: 2-year, 4% | 1.86 | **1.86%** | $18.59 |
| B: 10-year, 8% | 9.28 | **7.01%** | $70.06 |
| C: 10-year zero | 6.17 | **9.13%** | $91.26 |

**Step 5. Check the prediction.** C > B > A holds. C is about five times as sensitive as A, although neither can default.

#### Why a bigger coupon dampens the swing

Look at the money column: B drops 9.28 and C only 6.17. This is the trap behind "higher coupon, more sensitive." B loses more money *per bond* because it costs far more. Per dollar invested, it loses less.

Split B into two chunks:

| Chunk of B | At 4% | At 5% | Percentage fall |
| --- | --- | --- | --- |
| Coupons, years 1–9 | 59.48 | 56.86 | 4.40% |
| Final 108, year 10 | 72.96 | 66.30 | 9.13% |
| Whole bond | 132.44 | 123.17 | 7.01% |

The early coupons fall less and pull the whole bond's percentage fall below C's. This is the **coupon effect**: with the same maturity, starting yield and bump, a higher coupon gives a smaller percentage change.

```mermaid
flowchart TD
    A["Same +100 bp on each yield"] --> B["Each extra year of waiting compounds the effect"]
    B --> C{"When does the bond's value arrive?"}
    C -->|"By year 2"| D["A falls 1.86%"]
    C -->|"Spread over years 1 to 10"| E["B falls 7.01%"]
    C -->|"All at year 10"| F["C falls 9.13%"]
```

### Faded Example

Two default-free 5-year bonds have a yield of 5%, which rises to 6%.

- **X:** zero coupon
- **Y:** 10% coupon

The five discount factors at 6% add to 4.2124, and $1/1.06^5=0.74726$.

| Step | X | Y |
| --- | --- | --- |
| Predicted larger percentage fall | ? | ? |
| Price at 5% | 78.35 | 121.65 |
| Price at 6% | 74.73 | ? |
| Percentage fall | ? | ? |
| Loss on $2 million invested | ? | ? |

> [!question] Fill the missing steps  
> State your prediction and its reason first. Then complete the table.

> [!check]- Answer & Why  
> **Prediction:** X falls more. Maturities match, and Y returns part of its value earlier through coupons.
>
> **Reprice Y:** $10(4.2124)+100(0.74726)=116.85$
>
> **X:** $(78.35-74.73)/78.35\approx 4.63\%$, a loss of about $92,600 on $2 million.
>
> **Y:** $(121.65-116.85)/121.65\approx 3.94\%$, a loss of about $78,900.
>
> Y drops more money per bond (4.80 against 3.63) but less per dollar invested. Small differences in the last digit come from rounding.

### Boundary Conditions & Failure Modes

#### When the ranking shortcut breaks

**1. The bumps differ.** Short-term and long-term rates can move by different amounts, as when rates invert. Suppose A's yield jumps from 4% to 7% while C's moves only from 4% to 4.5%. A then falls 5.42% and C falls 4.68%. Apply each bond's own bump.

**2. The two effects pull opposite ways.** B is longer than a 7-year zero but pays a high coupon. For 4% to 5%, B falls 7.01% and the 7-year zero 6.48%. An 8-year zero falls 7.37%, more than B. "Longer" and "higher coupon" alone cannot settle this, so reprice.

**3. Very long bonds priced far below face value.** With a 1% coupon and a yield moving from 10% to 11%, a 30-year bond falls about 13.8%, but a 100-year bond only about 9.1%. "Longer always swings more" is false here.

**4. Payments change when rates change.** This comparison holds the promised payments fixed. If a coupon resets with market rates, these rankings do not apply.

#### What a top rating does not tell you

A AAA rating is a rating agency's highest grade for **default** risk. It does not limit **tail risk**, the chance of a rare but very large loss. If C is rated AAA and its yield jumps from 4% to 7%, its price falls from 67.56 to 50.83, a loss of about 25%, with every promise still intact.

#### A hedge can offset value and still run out of cash

A fund owes 100 in 10 years. It holds a hedge that gains and loses exactly like a 10-year zero worth 67.56, and it has 2.00 in spare cash. Yields rise from 4% to 5%.

| Item | Effect | Cash today? |
| --- | --- | --- |
| Present value of the debt falls | Gain of 6.17 | No |
| Hedge loses value | Loss of 6.17 | Yes: margin call for 6.17 |

On paper, the two cancel. In cash, the fund is short 4.17 and may have to sell assets at once. The hedge removed one risk and left a **gain–loss timing mismatch**. In September 2022, a sudden jump in UK government bond yields triggered collateral calls on pension funds' borrowed-money hedges. The resulting forced sales pushed prices down further, and the Bank of England stepped in.

```mermaid
flowchart TD
    A["Yields jump"] --> B["Bond and hedge values fall"]
    B --> C["Margin calls or withdrawals demand cash"]
    C --> D["Forced sales"]
    D --> E["Prices fall further"]
    E --> F["Other holders lose value"]
    F --> C
```

The loop is a contagion path. Borrowing makes it more dangerous because a small percentage fall in assets can consume a large share of equity.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Three default-free bonds have a yield of 3%, which rises to 4%.
>
> - **P:** 3-year, 3% coupon
> - **Q:** 15-year, zero coupon
> - **R:** 15-year, 9% coupon
>
> 1. Rank their percentage falls before calculating.
> 2. Check by repricing.
> 3. You hold $30 million of P and $5 million of Q, at market value. Which holding loses more money?

> [!check]- Answer & Why  
> **1. Ranking:** Q > R > P. Q's value all arrives at year 15, R returns some earlier, and P ends at year 3.
>
> **2. Repricing:**
>
| Bond | At 3% | At 4% | Percentage fall |
| --- | --- | --- | --- |
| P | 100.00 | 97.22 | 2.78% |
| Q | 64.19 | 55.53 | 13.49% |
| R | 171.63 | 155.59 | 9.34% |
>
> **3. Money at risk:** P loses about $0.83 million and Q about $0.67 million. P is less sensitive, but you hold six times as much. **Exposure depends on both sensitivity and amount held.**

> [!question] Transfer: two banks with "safe" assets  
> North Bank and South Bank each have assets of 100, deposits of 92 and equity of 8. All assets are AAA-rated, default-free government bonds with a 4% yield.
>
> - North holds 2-year, 4% coupon bonds.
> - South holds 10-year zeros.
>
> Yields rise to 5%. Depositors then demand 30 from each bank. A quick sale brings in 2% less than the new market price.
>
> Find each bank's equity before and after the sale. Is South's problem only a shortage of cash?

> [!check]- Answer & Why  
> **After the yield rise:**
>
> - North: assets are 98.14, so equity is $98.14-92=6.14$.
> - South: assets are 90.87, so equity is $90.87-92=-1.13$.
>
> **After raising 30:** each bank must sell bonds with market value $30/0.98=30.61$, losing an extra 0.61.
>
> - North's equity is 5.53. It is damaged but still **solvent** (assets exceed debts).
> - South's equity is $-1.74$. It has 60.26 of assets against 62 of remaining deposits.
>
> South is not merely **illiquid** (short of cash now). It is also **insolvent** at market value: its assets are worth less than what it owes. The two feed each other. Depositors who see the shortfall have reason to withdraw first, and each discounted sale makes the shortfall larger.
>
> Waiting until maturity would repay the bonds in full, but only if the bank can keep its funding for 10 years. Even then, it may have to pay more for that funding while still earning the old return.

### Retention Anchors

**Decision triggers**

- "Rates rose; who is hurt most?" Ask **when each bond's value arrives**.
- Same coupon and yield, different maturity: longer usually swings more (see the far-below-face exception).
- Same maturity and yield, different coupon: **lower coupon swings more**.
- Effects conflict, or bumps differ: **reprice**.

**Procedure:** list payments → predict → reprice → convert to percentages → multiply by amount held → compare with equity and available cash.

**Invariant for one dated payment**

$$
\text{fraction lost}=1-\left(\frac{1+y_{\text{old}}}{1+y_{\text{new}}}\right)^t
$$

**Error traps**

- "Government bonds are all equally risky." Equal freedom from default does not mean equal rate sensitivity.
- "A bigger coupon means more sensitivity." Compare percentages, not money change per bond.
- "AAA means no large losses." The rating does not cap price falls.
- "Hedged means safe." Check when the cash must be paid.
- "It is only a liquidity problem." Check what the assets would fetch against what is owed.
