## What Money Buys: Indexes, Compounding, and Real Values

### Advance Organizer

In 1970 the United States federal minimum wage was $1.60 an hour. By 1980 it was $3.10, almost double. Those years are remembered for **stagflation**, meaning fast-rising prices together with a weak job market. Did an hour of minimum-wage work buy more at the end of the decade than at the start?

**Goal.** By the end you can build a price index, strip price change out of a money amount, and compound a growth rate year by year.

**Refreshers**

- A percent change is the change divided by the starting value, while percentage points measure the plain gap between two percentages.
- To rearrange an equation, do the same operation to both sides until the unknown stands alone.

**When to use this.** Use it whenever money amounts from different times are compared, such as pay, prices, budgets or export earnings. Later judgments about price shocks and currency crises rest on it.

> [!question] Entry Prediction
>
> 1. A worker's hourly pay rises from $1.60 to $3.10. Can the worker buy more? What else would you need to know?
> 2. A $100 grocery bill rises by 10\% a year for three years. Is the final bill $130?

> [!check]- Answer & Why
>
> 1. You cannot tell from pay alone. Pay says how many dollars arrive, not what each dollar buys. You need to know how much prices changed over the same period.
> 2. No. It is $133.10. The second and third increases apply to a bill that has already grown, so each one adds more than $10.

---

### Conceptual Why + Worked Example

A dollar is a measuring stick whose length can change. When prices generally rise, which is called **inflation**, each dollar buys less. Your **purchasing power** is the quantity of goods and services your money can buy.

#### Step 1: Measure a price against a starting point

A **price index** reports a price relative to its price in a chosen **base year**, which is set to 100.

$$
\text{Price index in a year} = \frac{\text{price in that year}}{\text{price in the base year}} \times 100
$$

Suppose we track one good, a loaf of bread, with Year 1 as the base.

| Year | Price of a loaf | Calculation | Price index |
| --- | --- | --- | --- |
| 1 | $2.00 | $2.00 / 2.00 \times 100$ | 100 |
| 2 | $2.50 | $2.50 / 2.00 \times 100$ | 125 |
| 3 | $3.00 | $3.00 / 2.00 \times 100$ | 150 |

An index of 150 means the price is 50% above the base year. From Year 2 to Year 3 the index rises 25 **points**, but the price rises $25/125 = 20\%$. Index points and percent changes match only when you start from 100.

#### Step 2: Remove the price change

The **nominal value** is the money amount as written at the time. The **real value** is that amount adjusted to what it would buy at base-year prices.

$$
\text{Real value} = \frac{\text{nominal value}}{\text{price index}} \times 100
$$

**Why divide?** An index of 150 says things cost 1.5 times as much as in the base year. Dividing by 1.5 undoes that increase.

Say weekly pay is $40 in Year 1 and $45 in Year 3.

| Year | Nominal pay | Index | Real pay (Year 1 dollars) | Check: loaves bought |
| --- | --- | --- | --- | --- |
| 1 | $40 | 100 | $40 | $40 / 2.00 = 20$ |
| 3 | $45 | 150 | $30 | $45 / 3.00 = 15$ |

Nominal pay rose 12.5%, yet real pay fell 25%. The loaf count confirms it, going from 20 to 15. **A bigger money amount does not guarantee more purchasing power.**

```mermaid
flowchart TD
    P0["Price of the good in the base year"] --> I["Price index = current price ÷ base price × 100"]
    P1["Price of the same good in a later year"] --> I
    N["Money amount in that later year (nominal)"] --> R["Real value = nominal ÷ index × 100"]
    I --> R
    R --> C["Compare with other amounts in base-year money"]
```

#### Back to the minimum wage

Official statisticians track many goods and services together. The US **Consumer Price Index (CPI)** combines them into one index, and the arithmetic for removing price change is the same. Its base is the 1982–84 average, set to 100.

| Year | Nominal minimum wage | CPI (annual average) | Real wage (1982–84 dollars) |
| --- | --- | --- | --- |
| 1970 | $1.60 | 38.8 | $1.60 / 38.8 \times 100 \approx 4.12$ |
| 1980 | $3.10 | 82.4 | $3.10 / 82.4 \times 100 \approx 3.76$ |

The wage rose about 94%, but the index rose about 112%. The real wage therefore **fell about 9%**. The worker received more dollars and could buy less.

#### Step 3: Compound a growth rate

**Compound growth** means each period's percentage applies to the amount at the end of the previous period, including earlier increases.

A rise of 10% turns an amount into 110% of what it was, so multiply by **1.10**. This multiplier is the **growth factor**. Here is the grocery bill:

| Year | Starting bill | Increase (10% of the start) | Ending bill |
| --- | --- | --- | --- |
| 1 | $100.00 | $10.00 | $110.00 |
| 2 | $110.00 | $11.00 | $121.00 |
| 3 | $121.00 | $12.10 | $133.10 |

**Three years of 10% growth add 33.1%, not 30%.** When the rate stays the same, you can write the repeated multiplication with an exponent:

$$
\text{Final} = \text{Start} \times (1 + r)^n
$$

Here $r$ is the growth rate as a decimal and $n$ is the number of years. So $100 \times 1.10^3 = 133.10$.

#### Putting all three together

Pay starts at $1,000 and grows 5% a year. The price of the good we track grows 10% a year. What happens to real pay after two years?

1. **Compound pay,** because each raise builds on the last: $1000 \times 1.05^2 = 1102.50$.
2. **Compound the index,** because price rises also build on each other: $100 \times 1.10^2 = 121$.
3. **Remove the price change:** $1102.50 / 121 \times 100 \approx 911.16$.
4. **Compare in the same base-year money:** $(911.16 - 1000)/1000 \approx -8.9\%$.

Pay rose every year, and purchasing power still fell.

---

### Faded Example

A bowl of noodles costs $4.00 in Year 1 (the base), $4.40 in Year 2 and $4.84 in Year 3. Monthly pay is $800 in Year 1 and grows 8% a year.

> [!question] Fill in the missing steps
>
> 1. Index: Year 1 = 100, Year 2 = ____, Year 3 = ____
> 2. Year 3 nominal pay: $800 \times$ ____ $\times$ ____ $=$ ____
> 3. Year 3 real pay: ____ $/$ ____ $\times 100 =$ ____
> 4. Percent change in real pay from Year 1: ____
> 5. Check your answer by counting bowls in Year 1 and Year 3.

> [!check]- Answer & Why
>
> 1. Year 2 = **110** and Year 3 = **121**. Each price is divided by the base price of $4.00, not by the previous year's price.
> 2. $800 \times 1.08 \times 1.08 = \mathbf{933.12}$. The second raise applies to the already raised pay.
> 3. $933.12 / 121 \times 100 \approx \mathbf{771.17}$. Dividing removes the 21% price rise.
> 4. About **−3.6%**. Pay grew more slowly than the noodle price.
> 5. Year 1 buys $800/4.00 = 200$ bowls. Year 3 buys $933.12/4.84 \approx 192.8$ bowls, also a fall of about 3.6%.

---

### Boundary Conditions & Failure Modes

**Subtracting percentages is only a shortcut.** "Pay growth minus price growth" roughly works when both changes are small. For the minimum wage it gives $94 - 112 = -18$, about double the true fall of 9%. For large changes, divide the growth factors:

$$
\text{Real change} = \frac{\text{pay growth factor}}{\text{price growth factor}} - 1
$$

**Changing rates need separate factors.** A 5% rise followed by a 20% rise is $1.05 \times 1.20 = 1.26$, a 26% rise. The single-exponent formula assumes one constant rate.

**Falls do not cancel equal rises.** A 50% rise followed by a 50% fall gives $1.50 \times 0.50 = 0.75$, leaving you 25% below the start.

**Use one base year throughout.** Changing the base changes the real dollar figures, but not the percent change between two years. With 1970 as the base, the 1980 index is about 212.4 and the real wage is about $1.46. Compared with $1.60, that is still a fall of about 9%.

**An index only covers what it measures.** A bread index tells you about bread. Even the CPI may not match one household's spending, and changes in product quality make comparisons harder.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bus ride costs $1.50 in Year 1 (the base). The fare rises 20\% in Year 2, then 25\% in Year 3. A monthly salary goes from $2,000 in Year 1 to $2,950 in Year 3.
>
> 1. What is the Year 3 fare index?
> 2. Measured in bus rides, did real salary rise or fall, and by what percent?
> 3. What Year 3 salary would have kept real salary unchanged?

> [!check]- Answer & Why
>
> 1. $100 \times 1.20 \times 1.25 = \mathbf{150}$. The 25% applies to the already higher fare.
> 2. Real salary is $2950/150 \times 100 \approx 1966.67$, a **fall of about 1.7%**. Adding 20% and 25% would give an index of 145 and a false *gain* of about 1.7%. Here the adding error reverses the conclusion.
> 3. Set $S / 150 \times 100 = 2000$. Rearranging gives $S = \mathbf{3000}$.

> [!question] Transfer: a currency crisis (hypothetical)  
> A country's money is rapidly losing value. Prices rise 50% a year for three years. The government announces that it has **tripled** public employees' pay over the same period and calls this a large gain for them. Evaluate the claim.

> [!check]- Answer & Why  
> The claim is false for purchasing power. Prices are multiplied by $1.50^3 = 3.375$, while pay is multiplied by 3. Real pay changes by $3/3.375 - 1 \approx \mathbf{-11\%}$.
>
> The tempting error is to add $50 + 50 + 50 = 150\%$, so prices would be only 2.5 times higher and workers would seem to gain. Compounding shows prices are 237.5% higher, while tripled pay is only 200% higher.

---

### Retention Anchors

**Decision triggers**

- When you see money amounts from different years, ask what happened to prices.
- When you see a yearly rate over several years, multiply growth factors.
- When you see "record pay," "record spending" or "record exports," ask whether the figure is nominal or real.

**Invariants**

- The base year's index is 100.
- Real value = nominal value ÷ price index × 100.
- Real value rises only if the money amount grows proportionally more than the price index.

**Error traps**

- "More dollars means I can buy more." Check the index first.
- "Three years at 10% is 30%." It is 33.1%.
- "The index rose 25 points, so prices rose 25%." That holds only when the starting index is 100.
- Comparing real values that use different base years.
