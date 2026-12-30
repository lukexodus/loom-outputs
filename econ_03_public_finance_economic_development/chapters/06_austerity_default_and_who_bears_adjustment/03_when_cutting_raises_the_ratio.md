## When Cutting Raises the Ratio

### Advance Organizer

**Goal.** Given a spending cut, work out whether it raises or lowers debt-to-GDP in the first year, and whether that result can reverse later.

**You already have two tools:**

- **Fiscal multiplier:** how much GDP falls for each 1 of spending cut. A multiplier of 1.5 means a cut of 2 lowers GDP by 3.
- **Debt law of motion:** $d_t = d_{t-1}\frac{1+r}{1+g} - pb_t$. This year's ratio depends on last year's ratio, interest $r$, growth $g$ and the primary balance $pb$. A cut can improve $pb$ while pushing $g$ down.

**When to use this procedure:** any time someone says "we will cut spending, so the debt ratio will fall."

**A case to hold in mind.** Greece was cutting its budget while its debt ratio went from roughly 127% of GDP in 2009 to above 170% in 2011. Canada cut in the mid-1990s and its ratio fell, helped by strong U.S. demand and falling interest rates. Greece's rise does not by itself show that the cuts caused it, because deficits were also still adding debt. To judge the cut, you must compare with what would have happened **without** it.

> [!question] Entry Prediction  
> Without any cut, a country would end the year with GDP of 100 billion and debt of 120 billion (ratio 120%). Government revenue is 40% of GDP. It now cuts spending by 2 billion, and the multiplier is 1.5.
>
> Will the year-end ratio be **above or below** 120%? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Above: about 122.9%.** Debt does fall, but only by 0.8 billion, because a smaller economy pays less tax. GDP falls by 3 billion. The bottom of the fraction shrinks by a bigger proportion than the top.
>
> If you said "below, because the deficit is smaller," you tracked only the debt and held GDP still.

### Conceptual Why + Worked Example

The ratio is a fraction, **debt ÷ GDP**, and a spending cut moves both parts.

- **Debt effect:** the cut means less borrowing, so the top of the fraction is smaller. This pushes the ratio **down**.
- **Income effect:** the cut lowers the nation's income (GDP), so the bottom of the fraction is smaller. This pushes the ratio **up**.

In the growing-bathtub picture, debt was the water and GDP was the size of the tub. Now picture draining some water while the tub itself shrinks. There is less water, yet the waterline can sit higher on the smaller tub.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![A large bathtub beside a smaller one. The smaller tub holds less water, but the water reaches higher up its sides relative to its own height.](Attachments/ch06_it03_v1.jpg)
*Less water, smaller tub, higher relative waterline: debt falls while debt-to-GDP rises.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

**Where the picture breaks:** draining a real tub does not shrink it, but a spending cut can shrink GDP. A real tub also overflows at 100%, while debt can exceed a year's GDP.

#### The two routes

```mermaid
flowchart LR
    C[Spending cut] --> B[Less borrowing]
    C --> Y[GDP falls by multiplier x cut]
    Y --> T[Tax revenue falls]
    T -->|claws back part of the saving| B
    B -->|debt effect| DOWN[Pushes ratio down]
    Y -->|income effect| UP[Pushes ratio up]
```

#### Worked example, step by step

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. New GDP | $100 - 1.5 \times 2 = 97$ | The multiplier turns the cut into lost income. |
| 2. Lost revenue | $0.40 \times 3 = 1.2$ | Taxes are collected out of income that no longer exists. |
| 3. Actual deficit saving | $2 - 1.2 = 0.8$ | The announced cut overstates the saving. |
| 4. New debt | $120 - 0.8 = 119.2$ | Debt is lower only by the actual saving. |
| 5. New ratio | $119.2 / 97 \approx 122.9\%$ | Compare with the 120% no-cut baseline. |

Split the change into its two parts:

- Debt effect alone (GDP held at 100): $119.2/100 = 119.2\%$, a change of **−0.8 points**.
- Income effect (GDP now 97): $119.2/97 = 122.9\%$, a change of **+3.7 points**.
- Net: **+2.9 points**.

So a smaller deficit does **not** guarantee a lower ratio right away.

#### From numbers to a rule

The **self-defeating threshold** is the multiplier at which the two effects exactly cancel in year one. Above it, the cut raises the ratio.

Let $Y$ and $D$ be GDP and debt without the cut, $d = D/Y$, $S$ the cut, $m$ the multiplier, and $\tau$ (tau) revenue as a share of GDP. The ratio rises when:

$$
\frac{D - S + \tau mS}{Y - mS} > \frac{D}{Y}
$$

1. Multiply both sides by $Y(Y - mS)$, which is positive: $Y(D - S + \tau mS) > D(Y - mS)$.
2. Remove $DY$ from both sides: $-YS + \tau mSY > -DmS$.
3. Divide by $SY$: $-1 + \tau m > -dm$.
4. Collect the $m$ terms:

$$
m > \frac{1}{d + \tau}
$$

The size of the cut $S$ has cancelled out. In our case the threshold is $1/(1.2 + 0.4) = 0.625$, and 1.5 is well above it.

**Plug-in check** with $m = 0.625$: GDP is 98.75, lost revenue is 0.5, debt is 118.5, and $118.5/98.75 = 120\%$. The ratio is unchanged, as it should be.

| Starting ratio $d$ | Revenue share $\tau$ | Threshold |
| --- | --- | --- |
| 30% | 0.20 | 2.00 |
| 60% | 0.40 | 1.00 |
| 120% | 0.40 | 0.63 |
| 180% | 0.50 | 0.43 |

High debt and high revenue shares make a first-year rise more likely.

#### First year vs. longer run

The **first-year effect** is what you just calculated. The **longer-run effect** can differ, because the GDP hit may fade while the debt savings keep piling up.

Assume the cut of 2 stays in place every year. The GDP loss is 3, then 1.5, then zero. The no-cut baseline stays at 120%, and interest on the saved amounts is ignored.

| Year | GDP | Saving this year | Debt | Ratio |
| --- | --- | --- | --- | --- |
| 1 | 97.0 | 0.8 | 119.2 | **122.9%** |
| 2 | 98.5 | 1.4 | 117.8 | **119.6%** |
| 3 | 100.0 | 2.0 | 115.8 | **115.8%** |
| 4 | 100.0 | 2.0 | 113.8 | **113.8%** |

The ratio rises first and then drops below the baseline. So a first-year rise does **not** prove the consolidation can never work. The fading GDP loss is an assumption you must defend in any real case.

IMF researchers Eyraud and Weber described this pattern: tightening can lift the debt ratio at first, but the rise is temporary and debt eventually declines. That is a finding from their analysis, not a guarantee for every country. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/the-challenge-of-debt-reduction-during-fiscal-consolidation-40381)

### Faded Example

Without a cut, GDP would be 500 and debt 400. Revenue is 30% of GDP. The government cuts 10, and the multiplier is 1.2.

> [!question] Fill the missing steps
>
> 1. Baseline ratio: $400/500 = 80\%$ *(done for you)*
> 2. New GDP = ______
> 3. Lost revenue = ______
> 4. New debt = ______
> 5. New ratio = ______
> 6. Threshold = ______. Does it agree with step 5?

> [!check]- Answer & Why  
> 2. $500 - 1.2 \times 10 = 488$, because the multiplier applies to the cut.  
> 3. $0.30 \times 12 = 3.6$, using the **GDP lost**, not the size of the cut.  
> 4. $400 - (10 - 3.6) = 393.6$, since only 6.4 is actually saved.  
> 5. $393.6/488 \approx 80.7\%$, which is up about 0.7 points.  
> 6. $1/(0.8 + 0.3) \approx 0.91$. The multiplier of 1.2 is above it, so a rise is expected. The two methods agree.

### Boundary Conditions & Failure Modes

**The multiplier is uncertain and depends on conditions.** Lower interest rates, a weaker currency or strong foreign demand can offset a cut. Without those offsets, the multiplier can be larger. Early in the crisis after 2008, advanced economies with bigger planned consolidations tended to grow less than forecasters had expected. Blanchard and Leigh read this as multipliers having been underestimated. So test a range of values, not one. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:103:y:2013:i:3:p:117-20)

**The deficit itself may not shrink.** If $\tau m \ge 1$, lost revenue is at least as big as the cut. With $\tau = 0.4$, that requires a multiplier of 2.5 or more.

**The GDP loss may not fade.** If GDP stayed at 97 in our example, the savings of 0.8 a year would still bring the ratio below 120%, but only in year 5. A loss that keeps growing, or fresh cuts that keep hitting GDP, can delay the reversal further.

**The government may not last until the reversal.** A first-year rise can alarm lenders, raise interest rates and make rollover harder. That can start a self-fulfilling spiral even if the year-3 arithmetic looked fine.

**The comparison may be wrong.** The threshold compares "cut" with "no cut." It does not compare this year with last year. A ratio can rise from last year and still be lower than it would have been without the cut.

**Other budget items may move.** If unemployment benefits rise as GDP falls, add that extra cost per unit of lost GDP to $\tau$. This lowers the threshold.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without a cut, GDP would be 800 and debt 480. Revenue is 35% of GDP. The government cuts 16, and the multiplier is 0.8.
>
> Does the ratio rise or fall in year one, and by how much? What multiplier would leave it unchanged?

> [!check]- Answer & Why
>
> - GDP: $800 - 12.8 = 787.2$
> - Lost revenue: $0.35 \times 12.8 = 4.48$
> - Debt: $480 - (16 - 4.48) = 468.48$
> - Ratio: $468.48/787.2 \approx 59.5\%$, down about 0.5 points from 60%.
> - Threshold: $1/(0.60 + 0.35) \approx 1.05$
>
> The ratio falls because 0.8 is below the threshold, so the debt effect outweighs the income effect.

> [!question] Transfer: the fuel subsidy  
> A government permanently scraps a fuel subsidy worth 2% of GDP. Its debt ratio is 150% and revenue is 45% of GDP. Assume a first-year multiplier of 1.0, with the GDP loss halving in year two. A year later, a headline says: "Ratio up, so subsidy reform can never cut debt."
>
> Judge the headline with numbers. Start from GDP = 100 and keep the no-cut baseline flat.

> [!check]- Answer & Why  
> **Year one:** the threshold is $1/(1.50 + 0.45) \approx 0.51$, so a rise is expected. GDP is 98, lost revenue is 0.9, debt is $150 - 1.1 = 148.9$, and the ratio is about **151.9%**.
>
> **Year two:** GDP is 99, lost revenue is 0.45, debt is $148.9 - 1.55 = 147.35$, and the ratio is about **148.8%**.
>
> The headline is wrong to say "never." Under these assumptions, the ratio is below baseline by year two. Before endorsing the reform as safe for debt, you would check whether the GDP loss really fades, whether the government can keep borrowing through year one, and whether part of the subsidy comes back as other spending.
>
> Who bears the higher fuel price is a separate incidence question. A better debt ratio does not answer it.

### Retention Anchors

**Decision triggers**

- You hear "cuts reduce the debt ratio": ask what happens to GDP.
- You see high debt and a large revenue share: compute $1/(d+\tau)$.
- You see a first-year rise: ask whether the GDP loss is fading.

**Invariants**

- Actual saving = cut − lost revenue $= S(1 - \tau m)$.
- The ratio rises in year one when $m > 1/(d+\tau)$, under the assumptions above.
- Debt savings can accumulate year after year, while a fading GDP loss does not.

**Error traps**

- Counting the announced cut as the deficit saving.
- Holding GDP fixed.
- Applying $\tau$ to the cut instead of to the lost GDP.
- Comparing with last year instead of with the no-cut baseline.
- Treating a first-year result as the final verdict, in either direction.
