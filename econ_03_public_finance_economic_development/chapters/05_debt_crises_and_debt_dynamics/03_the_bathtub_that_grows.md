## The Bathtub That Grows

### Advance Organizer

**Where you are:** Chapter 5 of 9, Debt Crises and Debt Dynamics (unit 35 of 56). You have seen governments run into trouble with debt. Now you will work out by hand which way the debt burden is moving.

**What you already have:**

- **Compounding:** interest earns further interest, and growth builds on earlier growth.
- **Stocks and flows:** debt is a *stock* (an amount standing at a moment), while a deficit is a *flow* (an amount added over a period).
- **Sovereign budget:** the *primary balance* is revenue minus all spending *except* interest.
- **Argentina, Greece, Japan:** the size of a debt alone does not tell you whether a government is in trouble.

**The problem solved here:** "Debt is up" says little until you compare it with the income that supports it. That comparison is the **debt-to-GDP ratio**, the debt divided by one year's GDP:

$$
\text{debt-to-GDP ratio}=\frac{\text{debt}}{\text{GDP}}
$$

A country owing 500 with a yearly GDP of 1,000 has a ratio of 50%.

> [!question] Entry Prediction  
> A government ran a budget deficit in both of these years (amounts in billions). Did its ratio rise in both, fall in both, or neither? Commit before opening.
>
|  | Debt, start → end | GDP, previous year → this year |
| --- | --- | --- |
| Year A | 226.3 → 234.7 | 460.6 → 491.8 |
| Year B | 343.7 → 394.7 | 1,438.1 → 1,554.5 |

> [!check]- Answer & Why  
> **Neither.** In Year A the ratio *fell*, from 49.1% to 47.7%. In Year B it *rose*, from 23.9% to 25.4%.
>
> In A, debt grew about 3.7% and GDP about 6.8%. In B, debt grew about 14.8% and GDP about 8.1%. A deficit tells you the debt went up. It does not tell you whether debt went up *faster than GDP*.
>
> These are US federal fiscal years 1959 and 1975, using debt held by the public (debt owed to lenders outside the government's own accounts). Year A had the biggest deficit in more than a decade, and the ratio still fell. Later GDP revisions shift the levels a little. [govinfo](https://www.govinfo.gov/content/pkg/ERP-1998/html/ERP-1998-table78.htm)

### Concrete-to-Abstract Model

#### The grounded case: America after the Second World War

The US debt-to-GDP ratio fell from 106% in 1946 to 23% in 1974. Yet the debt in dollars rose, from about $242 billion to $344 billion, and the budget was in deficit in 20 of those 28 years. [imf](https://www.imf.org/en/publications/wp/issues/2024/01/12/did-the-u-s-542865)[govinfo](https://www.govinfo.gov/content/pkg/ERP-1998/html/ERP-1998-table78.htm)

The debt did not shrink. GDP, measured in the money of each year, grew more than six-fold, through both more output and higher prices.

Growth did not do all the work. Economists Julien Acalin and Laurence Ball estimate that without two other forces, the ratio would have fallen only to 74%. Those forces were primary surpluses and unusually low inflation-adjusted interest rates, caused by officially held-down rates early on and by inflation that lenders had not expected. This is an estimate from a "what if" reconstruction, not a direct observation. [aeaweb](https://www.aeaweb.org/doi/10.1257/mac.20230357)

#### Picture it: the growing tub

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![A slowly enlarging bathtub holding water labelled as debt. A float-linked interest tap runs harder as water rises, a government tap adds water, a drain removes it, and a side gauge shows how full the tub is relative to its size.](Attachments/ch05_it03_v1.jpg)
*Water can rise while the tub looks emptier, if the tub grows faster than the water.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

| In the picture | In the economy | Why it behaves that way |
| --- | --- | --- |
| Water | Debt (stock) | It stays until something removes it |
| Tub size | GDP | A bigger economy can support more debt |
| Interest tap | Interest bill (flow) | More debt means more interest at the same rate |
| Government tap | Primary deficit (flow) | Non-interest spending exceeds revenue |
| Drain | Primary surplus (flow) | Revenue exceeds non-interest spending |
| Fill mark | Debt-to-GDP ratio | Water compared with tub size |

The **interest snowball** is the interest tap feeding itself: unpaid interest joins the debt, and next year's interest is charged on that larger amount. **Economic growth** is the tub enlarging. The two are in a race, and the government's tap or drain can tip it.

**Where the picture breaks:**

- A real tub overflows at a known brim. Debt has **no fixed brim**, and no single ratio at which every country fails.
- The picture's tub grows on its own. In an economy, changing taxes and spending can also change how fast GDP grows.
- The interest tap depends on the *rate* as well as the water level, and lenders can raise the rate on new borrowing.

#### The structure: one year of the loop

```mermaid
flowchart TD
    D0["Debt at start of year"] -->|"times interest rate"| I["Interest bill"]
    D0 --> D1["Debt at end of year"]
    I -->|"adds"| D1
    P["Primary balance"] -->|"deficit adds, surplus subtracts"| D1
    Y0["Last year's GDP"] -->|"grows by growth rate"| Y1["This year's GDP"]
    D1 -->|"top"| R["Debt-to-GDP ratio"]
    Y1 -->|"bottom"| R
    D1 -.->|"starts next year"| D0
    Y1 -.->|"starts next year"| Y0
```

A **year-by-year debt simulation** simply walks this loop:

1. Interest = interest rate × debt at the start of the year.
2. New debt = old debt + interest + primary deficit (or − primary surplus).
3. New GDP = old GDP × (1 + growth rate).
4. Ratio = new debt ÷ new GDP.
5. Carry the new debt and GDP into the next year.

Use an interest rate and a growth rate that are both in money terms, inflation included. Mixing one inflation-adjusted figure with one unadjusted figure gives wrong answers. These exercises also assume that only interest and the primary balance change the debt.

#### The invariant

> The ratio **rises** when debt grows by a larger percentage than GDP, **falls** when it grows by a smaller percentage, and **holds** when the two match.

With a primary balance of zero, debt grows at exactly the interest rate. The race is then plainly interest rate against growth rate. A primary deficit makes debt grow faster than the interest rate alone would, and a surplus makes it grow slower.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: deficits every year, ratio falling

**Start:** debt 600, GDP 1,000, ratio 60%. Interest 4%, growth 6%, primary deficit 10 each year.

| Year 1 step | Arithmetic | Why this step |
| --- | --- | --- |
| Interest | 4% × 600 = 24 | Lenders charge on what is already owed |
| New debt | 600 + 24 + 10 = 634 | Interest and the primary gap are both borrowed |
| New GDP | 1,000 × 1.06 = 1,060 | The supporting income has grown |
| Ratio | 634 ÷ 1,060 = 59.8% | Compare burden with income |

Now repeat, using each year's ending figures:

| Year | Interest | Debt | GDP | Ratio |
| --- | --- | --- | --- | --- |
| Start | n/a | 600.00 | 1,000.00 | 60.0% |
| 1 | 24.00 | 634.00 | 1,060.00 | 59.8% |
| 2 | 25.36 | 669.36 | 1,123.60 | 59.6% |
| 3 | 26.77 | 706.13 | 1,191.02 | 59.3% |

**Check with the invariant:** in year 1, debt grew 34 ÷ 600 = 5.7% and GDP grew 6%. The top grew more slowly than the bottom, so the ratio fell.

#### Worked example 2: a primary surplus, ratio rising

**Start:** debt 600, GDP 1,000. Interest **8%**, growth **2%**, primary **surplus** 10.

| Year | Interest | Debt | GDP | Ratio |
| --- | --- | --- | --- | --- |
| 1 | 48.00 | 600 + 48 − 10 = 638.00 | 1,020.00 | 62.5% |
| 2 | 51.04 | 638 + 51.04 − 10 = 679.04 | 1,040.40 | 65.3% |

The government collects more than it spends on everything except interest, but the surplus of 10 is far smaller than the interest of 48. The rest is borrowed, so the *overall* budget is still in deficit, and debt outruns GDP.

#### Faded step 1: you finish it

> [!question] Complete the simulation  
> Debt 900, GDP 1,500 (ratio 60%). Interest 5%, growth 8%, primary deficit 27 each year.
>
> Year 1 interest = 5% × 900 = **45**. Now find year 1's debt, GDP and ratio. Then run year 2 on your own.

> [!check]- Answer & Why
>
| Year | Interest | Debt | GDP | Ratio |
| --- | --- | --- | --- | --- |
| 1 | 45.0 | 900 + 45 + 27 = 972.0 | 1,620.0 | 60.0% |
| 2 | 48.6 | 972 + 48.6 + 27 = 1,047.6 | 1,749.6 | 59.9% |
>
> In year 1, debt and GDP both grew 8%, so the ratio held even with a primary deficit. In year 2, the same 27 is a smaller slice of a larger debt. Debt grew about 7.8% against GDP's 8%, so the ratio edged down.

#### Faded step 2: no steps given

> [!question] Predict, then verify  
> Debt 400, GDP 1,000. Interest 2%, growth 5%, primary deficit 50. Growth is well above the interest rate. Is the ratio sure to fall? Predict, then simulate one year.

> [!check]- Answer & Why  
> **No.** Interest = 8, debt = 400 + 8 + 50 = 458, GDP = 1,050, so the ratio goes from 40% to **43.6%**.
>
> Growth beats the interest rate, but the primary deficit adds so much that debt grows 14.5% while GDP grows 5%. You need both the race *and* the government's tap or drain.

#### Misconception repair

**"Any deficit makes the debt ratio rise."** A deficit makes the debt rise. The ratio rises only if debt outgrows GDP, as worked example 1 and US fiscal 1959 show.

Keep two comparisons separate. *Against last year*, the ratio can fall despite a deficit. *Against the same year without that deficit* (your counterfactual baseline), a deficit leaves the ratio higher, provided GDP is the same in both cases.

**"Debt must be repaid to zero to be safe."** A government can repay bonds as they fall due by issuing new ones (rolling them over). The post-war US lowered its ratio enormously while owing *more* dollars.

Safety depends on whether lenders will keep rolling the debt over at a rate the budget can bear. That turns on the interest rate, growth, the currency of the debt, who holds it and when it falls due. This does not make debt harmless: interest still has to be covered, and a low ratio is no guarantee, as Argentina's default at a far lower ratio than Japan's showed.

> [!question] Test a third claim: "Spending cuts always lower the ratio"  
> Debt 1,500, GDP 1,000, interest 4%. Compare two assumed outcomes for next year:
>
> - **No cuts:** primary deficit 30, GDP grows 2%.
> - **Cuts:** primary balance zero, GDP *shrinks* 4%.
>
> Which leaves the lower ratio?

> [!check]- Answer & Why  
> **No cuts:** debt = 1,500 + 60 + 30 = 1,590. Ratio = 1,590 ÷ 1,020 = **155.9%**.
>
> **Cuts:** debt = 1,560. Ratio = 1,560 ÷ 960 = **162.5%**.
>
> The cuts reduce the debt but reduce GDP by proportionally more, so the ratio is higher. The reverse is also possible: if GDP still grew 1% with the cuts, the ratio would be 1,560 ÷ 1,010 = 154.5%, lower than without them. The growth figures here are assumptions. The arithmetic shows that "always" is wrong, not that cuts always backfire. It also covers only one year.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A commentator says: "The US ran deficits in most years from 1947 to 1974, so its debt burden must have grown." Explain the error in two or three sentences. Then name one conclusion the US case does **not** support.

> [!check]- Answer & Why  
> Deficits added to the dollar debt, but the burden is measured against GDP. GDP in money terms grew far faster than the debt, so the ratio fell.
>
> Any of these is unsupported:
>
> - "Growth alone did it." Primary surpluses and low inflation-adjusted rates mattered too.
> - "Deficits never matter." Larger ones can make debt outgrow GDP, as in fiscal 1975.
> - "Any country can repeat this." Its interest rates, growth and budgets may differ.

> [!question] 2. Judge a new subsidy scheme  
> A government has debt 2,000 and GDP 2,500 (ratio 80%). Interest is 7%, growth 5% and the primary balance zero. It proposes a new fuel subsidy costing 50 this year, paid for by borrowing.
>
> 1. Find next year's ratio with and without the subsidy, assuming the same growth.
> 2. A critic says the subsidy is why the ratio will rise. Is that right?
> 3. A supporter says it will lift growth from 5% to 8%. Check the arithmetic, then say how you would judge the claim.

> [!check]- Answer & Why  
> **1.** Interest = 140. Without the subsidy: 2,140 ÷ 2,625 = **81.5%**. With it: 2,190 ÷ 2,625 = **83.4%**.
>
> **2.** Only partly. The ratio rises about 1.5 points without the subsidy, because a 7% interest rate is beating 5% growth. The subsidy adds about 1.9 points more. Comparing with the baseline separates the two.
>
> **3.** GDP would be 2,700, giving 2,190 ÷ 2,700 = **81.1%**. That is slightly below the no-subsidy 81.5%, though still above today's 80%.
>
> The claim requires 75 of extra output in one year from a subsidy of 50. Treat it as unproven until there is evidence of *additionality*: output that would not have happened anyway. If growth stays at 5%, the supporter's case on the ratio fails. This test does not settle who benefits or whether the subsidy is fair.

### Retention Anchors

**Core primitives**

- **Ratio:** debt ÷ GDP.
- **Debt after one year:** old debt + interest + primary deficit, or − primary surplus.
- **GDP after one year:** old GDP × (1 + growth rate).

**Causal edges**

- More debt → more interest at the same rate → more debt (the snowball).
- Faster growth → bigger denominator (the bottom of the fraction) → downward pull on the ratio.
- Primary deficit → faster debt growth. Primary surplus → slower debt growth.
- Debt outgrows GDP → ratio rises.

**Boundary conditions**

- A deficit does not by itself mean a rising ratio, and a primary surplus does not guarantee a falling one.
- A higher market rate reaches the interest bill gradually when old debt carries fixed rates and matures later.
- The simulation is only as good as its assumed rates and balances. Ask what happens if growth is lower or interest higher.
- The ratio shows direction and size of burden. It does not, on its own, show whether lenders will keep lending.
