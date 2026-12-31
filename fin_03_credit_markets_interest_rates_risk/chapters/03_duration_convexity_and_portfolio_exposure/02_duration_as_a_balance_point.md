## Duration as a Balance Point

### Advance Organizer

In 2022, interest rates rose sharply. At the end of that year, Silicon Valley Bank (SVB) held about $91 billion of mostly government-backed bonds in one portfolio. Their market value was about $15 billion below the value on the bank's books, while the bank's total equity was about $16 billion.

In March 2023, SVB sold other bonds at a loss of about $1.8 billion and announced plans to raise new money. Depositors, many with balances above the government guarantee limit, then tried to withdraw $42 billion in one day. Regulators closed the bank the next morning.

```mermaid
flowchart LR
    A["Yields rise"] --> B["Present values of future payments shrink"]
    B --> C["Bond market value falls"]
    C --> D["Assets minus liabilities shrinks"]
    D --> E["Depositors fear a shortfall"]
    E --> F["Withdrawals surge"]
    F --> G["Forced bond sales"]
    G --> H["Paper loss becomes realized loss"]
    H --> E
```

This unit answers the question behind arrow B → C: **how hard does a given bond fall when its yield rises?**

- **You already have (ch03.it01):** for a single payment due in $T$ years, modified duration is $T/(1+y)$, where $y$ is the yield.
- **You also have (ch00.it07):** a weighted average counts each value in proportion to its weight.
- **You add now:** the same measure for a bond with many payments.

Assumed throughout: payments are annual, compounding is annual, one yield discounts every payment, and promised payments arrive.

> [!question] Entry Prediction  
> Two bonds both mature in 3 years and both yield 10%.
>
> - Bond A pays nothing until one payment at year 3.
> - Bond B pays $100 at years 1 and 2, then $1,100 at year 3.
>
> If both yields rise by the same small amount, does A fall more, B fall more, or do they fall by the same percentage? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **A falls by a larger percentage.** All of A's value waits until year 3. Part of B's value arrives at years 1 and 2, and near payments are less sensitive to the yield than far ones. The same maturity does not mean the same sensitivity.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Bond B is three small zero-coupon bonds

As in ch02.it01, a bond is a bundle of dated promises. Each promise can be treated as its own zero-coupon bond. Find what each one is worth today, then ask what **share** of the bond's price it makes up. That share is its **present-value weight**.

**Worked example** (face value $1,000, coupon 10%, yield 10%):

| Year $t$ | Payment | Present value | Weight | $t \times$ weight |
| --- | --- | --- | --- | --- |
| 1 | $100 | $100/1.10 = 90.91$ | 0.0909 | 0.0909 |
| 2 | $100 | $100/1.21 = 82.64$ | 0.0826 | 0.1653 |
| 3 | $1,100 | $1100/1.331 = 826.45$ | 0.8264 | 2.4793 |
| **Total** |  | **$1,000.00** | **1.000** (rounded) | **2.7355** |

1. **Discount each payment**, because a dollar received later is worth less today.
2. **Divide each present value by the price**, because a piece's pull on the bond's percentage change depends on how much of the price it is.
3. **Average the dates using those weights:** 2.74 years. This is the **Macaulay duration**.
4. **Divide by $1+y$:** $2.7355/1.10 = 2.487$. This is the bond's **modified duration**.
5. **Use it.** The yield rises 10 basis points ($\Delta y = 0.001$). The price change is about $-2.487 \times 0.001 = -0.249\%$, or $-\$2.49$. Repricing all three payments at 10.10\% gives $-\$2.48$.

#### Representational: the payments on a beam

Picture a beam marked in years. At each payment date, place a coin stack sized by that payment's **present value**. The point where the beam balances is the Macaulay duration. For Bond B it sits at 2.74 years, pulled slightly left of Year 3 by the two small coupon stacks. Bond A has a single stack, so its balance point is directly under Year 3.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Two time beams. The coupon bond has two small coin stacks and one large one and balances just before year 3. The zero-coupon bond has one stack and balances exactly at year 3.](Attachments/ch03_it02_v1.jpg)
*Coupons move value earlier, so the coupon bond balances before maturity; the zero balances at maturity.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**What maps:** position is payment date, stack weight is present value, and the fulcrum is Macaulay duration.

**Where the analogy breaks:**

- Nothing is paid at the balance point. It is an average date.
- Real weights stay put, but these stacks change size when the yield changes.
- The beam assumes every stack really arrives, so it says nothing about default.

#### Faded example: your turn

> [!question] Fill in the missing steps  
> A 2-year bond has face value $1,000, a 25% coupon and a 25% yield.
>
| Year | Payment | Present value | Weight |
| --- | --- | --- | --- |
| 1 | $250 | $200 | ? |
| 2 | $1,250 | ? | ? |
>
> Find the Macaulay duration, the modified duration and the approximate percentage price change for a 10 basis point rise.

> [!check]- Answer & Why
>
> - Year 2 present value: $1250/1.5625 = \$800$. The price is $1,000.
> - Weights: 0.2 and 0.8, because each is that piece's share of the price.
> - Macaulay duration: $1(0.2) + 2(0.8) = 1.8$ years.
> - Modified duration: $1.8/1.25 = 1.44$.
> - Price change: $-1.44 \times 0.001 = -0.144\%$.

#### Abstract: the invariant rule

Here $\sum_t$ means "add up over every payment date," $P$ is the price and $PV_t$ is the present value of the payment at date $t$.

$$
w_t=\frac{PV_t}{P}, \qquad D_{mac}=\sum_t t\,w_t
$$

$$
D_{mod}=\frac{D_{mac}}{1+y}, \qquad \frac{\Delta P}{P}\approx -D_{mod}\,\Delta y
$$

### First-Principles Mechanism & Misconceptions

#### Why the weighted average appears

Each payment is a zero-coupon bond with modified duration $t/(1+y)$. So its change in money is about:

$$
\Delta PV_t \approx -PV_t \cdot \frac{t}{1+y}\cdot \Delta y
$$

The bond's change is the sum of these pieces. Divide that sum by $P$:

$$
\frac{\Delta P}{P} \approx -\frac{1}{1+y}\left(\sum_t t\,\frac{PV_t}{P}\right)\Delta y
$$

The bracket is $D_{mac}$. The weighted average is not an extra definition laid on top. It falls out of adding up the zeros.

#### Misconception 1: "Duration is just time to maturity"

> [!question] Predict  
> A 30-year bond has a 10% coupon and a 10% yield. Is its Macaulay duration near 30, 20 or 10 years?

> [!check]- Answer & Why  
> **Refute:** it is about **10.4 years**.
>
> **Repair:** coupons arrive for decades before the final repayment, and the far-off face value is heavily discounted. Maturity is the date of the *last* payment. Duration is the value-weighted *average* date. They are equal for a zero-coupon bond, where one payment holds all the weight.

#### Misconception 2: "A bond's duration stays the same whatever its yield is"

> [!question] Predict  
> A promise pays $500 at year 1 and $1,000 at year 10. If its yield is 15% instead of 5%, does its balance point move earlier, move later or stay put?

> [!check]- Answer & Why  
> **Refute:** it moves **earlier**, from 6.07 years to 4.26.
>
| Yield | PV of year 1 | PV of year 10 | Year 10 weight | $D_{mac}$ |
| --- | --- | --- | --- | --- |
| 5% | $476.19 | $613.91 | 56% | 6.07 |
| 15% | $434.78 | $247.18 | 36% | 4.26 |
>
> **Repair:** the higher yield cuts the near payment's value by about 9% and the far one's by about 60%, because the far payment is divided by $(1+y)$ ten times. Weight slides toward today.
>
> **Boundary:** a zero's Macaulay duration always equals its maturity. Its modified duration $T/(1+y)$ still changes with the yield.

#### What duration does not tell you

- **It is not a default measure.** AAA, the top credit rating, is an opinion about repayment. A long AAA bond can still swing hard when yields move. Nor does AAA guarantee low **tail risk** (the chance of rare, very bad outcomes): many AAA-rated mortgage-linked securities lost heavily in 2007–09.
- **It does not make a hedge complete.** An offsetting position sized for small, equal yield moves can still be hurt by unequal moves or margin calls. In 2022, UK pension funds that had borrowed to hedge faced margin calls when government bond yields jumped, forcing asset sales until the Bank of England stepped in.
- **It does not separate cash trouble from value trouble.** In a panic, withdrawals force sales, sales turn paper losses into realized ones, and visible losses cause more withdrawals.
- **It is a small-change approximation** using one yield. When yields for different maturities move by different amounts, one number cannot describe the result.

### Contrasting Cases

**Examples** (all yield 10%; price change is for a 10 basis point rise):

| Bond | Maturity | $D_{mac}$ | $D_{mod}$ | Price change |
| --- | --- | --- | --- | --- |
| 3-year zero | 3 | 3.00 | 2.73 | about −0.27% |
| 3-year, 10% coupon | 3 | 2.74 | 2.49 | about −0.25% |
| 10-year, 10% coupon | 10 | 6.76 | 6.14 | about −0.61% |
| 30-year, 10% coupon | 30 | 10.37 | 9.43 | about −0.94% |

**Non-examples** (all for the 3-year, 10% coupon bond):

| Calculation | Result | Verdict |
| --- | --- | --- |
| Date of last payment | 3.00 | Maturity, which ignores earlier payments |
| Plain average of dates 1, 2, 3 | 2.00 | Ignores payment size |
| Dates weighted by undiscounted dollars | 2.77 | Ignores present value |
| Dates weighted by present value | 2.74 | **Macaulay duration** |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why a coupon bond's modified duration is a weighted average of its payment dates, divided by $1+y$.

> [!check]- Answer & Why  
> Each payment is a zero with modified duration $t/(1+y)$. The bond's money change is the sum of the pieces' changes. Dividing by the price turns each piece's value into its weight $PV_t/P$. The shared $1/(1+y)$ factors out, leaving $\sum_t t\,w_t$.

> [!question] 2. Discrimination  
> At a 10% yield, compare a 5-year zero with a 6-year, 15% coupon bond whose Macaulay duration is 4.51 years. Which has the larger percentage fall for the same small yield rise?

> [!check]- Answer & Why  
> **The 5-year zero.** Its modified duration is $5/1.1 = 4.55$, against $4.51/1.1 = 4.10$ for the coupon bond. The longer maturity is misleading because large coupons move value earlier.

> [!question] 3. Novel transfer  
> A lender will receive $400 at the end of each of years 1, 2 and 3. The yield is 10%. Find the price, both durations and the approximate money change if the yield rises 20 basis points.

> [!check]- Answer & Why
>
> - Present values: 363.64, 330.58 and 300.53, so the price is **$994.74**.
> - $D_{mac} = (363.64 + 2\times330.58 + 3\times300.53)/994.74 = 1.94$ years.
> - $D_{mod} = 1.94/1.1 = 1.76$.
> - Change: $-1.76 \times 0.002 \times 994.74 \approx$ **−$3.50**.
>
> The loan matures in 3 years but balances before year 2, because much of its value is repaid early.

> [!question] 4. Judge the claim  
> A treasurer says: "Our bonds are AAA and we can wait for repayment, so a long duration is no danger." The bank's deposits can be withdrawn at any time. What is wrong?

> [!check]- Answer & Why
>
> - AAA addresses default, not the fall in market value when yields rise.
> - Waiting works only if the bank is never forced to sell. Withdrawable deposits can force a sale at today's market value.
> - A long duration means a larger fall for a given small rise, which can eat into equity and itself trigger the withdrawals.

> [!question] 5. Spiral link (ch02.it03)  
> By bumping and repricing, you found that lower-coupon bonds swing harder than higher-coupon bonds of the same maturity and yield. Explain this with the beam.

> [!check]- Answer & Why  
> A lower coupon puts smaller stacks on the early dates, so more of the weight sits at maturity. The balance point moves right, duration rises and the percentage price change grows.

### Retention Anchors

**Primitives**

- **Present-value weight:** one payment's share of the bond's price.
- **Macaulay duration:** the value-weighted average payment date, in years.
- **Modified duration:** $D_{mac}/(1+y)$, the approximate percentage price fall per 1 percentage point rise in yield, applied to small changes.

**Causal edges**

- Higher coupon → more weight on early dates → shorter duration.
- Higher yield → distant payments lose more weight → shorter duration (for a bond with several payments).
- Longer duration → larger percentage price change for the same small yield move.

**Refuted**

- ✗ Duration is maturity. ✓ They match for a zero-coupon bond; coupons pull duration earlier.
- ✗ Duration is fixed. ✓ It depends on the yield.
- ✗ AAA, hedged or "only illiquid" means safe. ✓ Each leaves a route to loss.
