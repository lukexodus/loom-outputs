## Debt Dynamics: Interest, Growth, and the Primary Balance

### Advance Organizer

**Goal.** Given this year's debt, GDP, interest rate, growth rate and budget, you will calculate next year's debt burden and say whether it is rising, falling or holding steady.

**Refreshers**

- **Money values and compounding (ch00.it02):** A nominal value is counted in today's money, a real value is adjusted for price changes, and growth rates multiply.
- **Stocks and flows (ch00.it05):** A stock is a level at a moment, like water in a tub, while a flow is what runs in or out over a period.
- **Greece and Japan (ch08.it01):** Both carried large public debts but had very different fates, so debt size alone does not settle what happens.

**Use this procedure when** someone asks "Is this government's debt getting heavier?", for example after an interest-rate rise, an inflation shock, a currency fall or a budget change.

> [!question] Entry Prediction  
> A country owes 100 and its GDP (the value of what it produces in a year) is 100. This year the government spends 3 more than it takes in, and borrows to cover it. Over the same year, GDP measured in money grows to 106.
>
> Is the debt burden heavier or lighter at year-end? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Lighter.** Debt rose from 100 to 103, but GDP rose from 100 to 106. The burden went from $100/100 = 100\%$ to $103/106 \approx 97.2\%$.
>
> The naive step is to watch only the debt. The burden compares debt with the economy that has to support it, and here the economy grew faster than the debt.

### Conceptual Why + Worked Example

#### A real episode first

In 1946, after the Second World War, US federal debt held by the public was about $242 billion, roughly **106\% of GDP**. In 1974 it was about $344 billion, roughly **23% of GDP**.

The money owed went *up*, while the burden fell by more than three quarters. GDP in money terms grew more than sixfold, through both real growth and inflation. Low interest rates in the early part of the period and budget surpluses in some years also helped.

#### Three tools

**1. Debt-to-GDP ratio**, written $d$:

$$
d = \frac{D}{Y}
$$

Here $D$ is the debt (a stock) and $Y$ is one year's GDP in money terms (a flow). A ratio of 80% means the debt equals 80% of a year's output.

**2. Primary balance**, written $PB$: government revenue (mostly taxes) minus government spending, **not counting interest**.

- Positive means a **primary surplus**.
- Negative means a **primary deficit**.

The overall budget balance is $PB$ minus interest. Separating them shows what current taxes and programmes are doing, apart from the cost of past borrowing.

**3. Interest–growth differential**, $r - g$:

- $r$ is the average interest rate the government pays on its debt.
- $g$ is the growth rate of GDP.

Both must be nominal, or both real. Interest makes the top of the ratio grow, and GDP growth makes the bottom grow. The differential tells you which is winning.

#### The causal picture

```mermaid
flowchart LR
    D["Debt now"] --> DN["Debt next year"]
    I["Interest: r x debt"] -->|"adds"| DN
    P["Primary balance"] -->|"surplus subtracts, deficit adds"| DN
    Y["GDP now"] -->|"grows at rate g"| YN["GDP next year"]
    DN -->|"top of fraction"| R["Debt ratio next year"]
    YN -->|"bottom of fraction"| R
```

#### Deriving the rule

**Step 1. Accumulate the debt.** Next year's debt is the old debt, plus interest, minus any primary surplus. A primary deficit is a negative $PB$, so subtracting it adds to debt.

$$
D_{next} = D(1+r) - PB
$$

**Step 2. Grow the economy.**

$$
Y_{next} = Y(1+g)
$$

**Step 3. Divide the first by the second**, because the burden is debt *relative to GDP*.

$$
\frac{D_{next}}{Y_{next}} = \frac{D}{Y}\cdot\frac{1+r}{1+g} - \frac{PB}{Y_{next}}
$$

**Step 4. Rename.** Let $pb$ be the primary balance as a share of that same year's GDP.

$$
\boxed{d_{next} = d\,\frac{1+r}{1+g} - pb}
$$

**Step 5. Find the dividing line.** Set $d_{next} = d$ and solve for $pb$. This gives the primary balance that holds the ratio still:

$$
pb^* = d\,\frac{r-g}{1+g}
$$

If the actual $pb$ is above $pb^*$, the ratio falls. If it is below $pb^*$, the ratio rises.

#### Worked example A: a primary deficit, yet the ratio falls

Debt is 800, GDP is 1000, $r = 4\%$, nominal $g = 7\%$, and the primary deficit is 1% of next year's GDP.

| Step | Calculation | Why |
| --- | --- | --- |
| Starting ratio | $800/1000 = 80\%$ | Sets the comparison point |
| Next GDP | $1000 \times 1.07 = 1070$ | The bottom grows |
| Interest | $0.04 \times 800 = 32$ | Cost of past borrowing |
| Primary balance | $-0.01 \times 1070 = -10.7$ | Negative means deficit |
| Next debt | $800 + 32 - (-10.7) = 842.7$ | Both items add to debt |
| Next ratio | $842.7/1070 \approx 78.8\%$ | Divide new by new |

**Verdict:** falling. Debt rose by 42.7, but GDP rose proportionally more.

The dividing line is $pb^* = 0.80 \times (-0.03/1.07) \approx -2.2\%$. This country could run a primary deficit of about 2.2% of GDP and still hold the ratio at 80%.

#### Worked example B: a primary surplus, yet the ratio rises

Now swap the rates, so $r = 7\%$ and $g = 4\%$. The government also tightens to a **surplus** of 1% of GDP.

- Next GDP is $1040$.
- Interest is $56$, and the surplus is $10.4$.
- Next debt is $800 + 56 - 10.4 = 845.6$.
- Next ratio is $845.6/1040 \approx 81.3\%$.

**Verdict:** rising. Holding steady needs $pb^* = 0.80 \times (0.03/1.04) \approx 2.3\%$, and a 1% surplus is not enough.

#### Who pays when inflation surprises? (link to ch03.it05)

Take $d = 80\%$, a fixed $r = 4\%$, 3% real growth and $pb = 0$.

| Inflation | Nominal $g$ | Next ratio |
| --- | --- | --- |
| 2%, as expected | about 5.1% | about 79.2% |
| 8%, a surprise | about 11.2% | about 74.8% |

The surprise raises money GDP, but the interest owed on the old fixed-rate debt does not change. The government's burden shrinks because lenders are repaid in money that buys less.

This does not work for free forever. Once lenders expect higher inflation, new borrowing carries higher interest rates. Debt whose payments rise with prices (inflation-indexed debt) is not eroded this way. Paying for deficits by creating ever more money risks the hyperinflation you studied earlier.

### Faded Example

Debt is 600, GDP is 500, $r = 3\%$, nominal $g = 5\%$, and the primary deficit is 2% of next year's GDP.

**Step 1 (done for you):** $d = 600/500 = 120\%$.

> [!question] Fill in Steps 2 to 5  
> 2. $Y_{next} = \underline{\qquad}$  
> 3. Interest $= \underline{\qquad}$ and $PB = \underline{\qquad}$  
> 4. $D_{next} = \underline{\qquad}$ and $d_{next} = \underline{\qquad}$  
> 5. $pb^* = \underline{\qquad}$, so the ratio is $\underline{\qquad}$.
>
> **Then:** repeat with growth of only 1%. What changes, and why?

> [!check]- Answer & Why  
> 2. $500 \times 1.05 = 525$.  
> 3. Interest is $0.03 \times 600 = 18$. $PB = -0.02 \times 525 = -10.5$.  
> 4. $D_{next} = 600 + 18 + 10.5 = 628.5$, and $d_{next} = 628.5/525 \approx 119.7\%$.  
> 5. $pb^* = 1.20 \times (-0.02/1.05) \approx -2.3\%$. The actual $-2\%$ is above that line, so the ratio is **falling**, though slowly.
>
> **With $g = 1\%$:** GDP is 505 and $PB = -10.1$, so debt is 628.1 and the ratio is about **124.4%**. The new dividing line is $pb^* \approx +2.4\%$. The budget policy is the same share of GDP, but $r - g$ changed sign, so a deficit that was compatible with a falling ratio now goes with a rising one.

### Boundary Conditions & Failure Modes

The accumulation logic is bookkeeping, but the short formula rests on assumptions. Check each one.

**Mixing real and nominal.** Subtracting *real* growth from a *nominal* interest rate makes debt look far more dangerous than it is.

**Confusing $r$ with the policy rate.** $r$ is the average rate on all existing debt. A central-bank rate rise reaches it gradually, as old loans come due and are rolled over at new rates. Debt that comes due soon reprices faster.

**Foreign-currency debt.** If the local currency depreciates, the same dollar debt costs more local money. The formula above misses this jump. Argentina's public debt went from roughly half of GDP at the end of 2001 to well over 100% a year later, largely because its peg broke and much of the debt was in dollars.

**Debt added outside the budget balance.** If a government takes on bank losses, debt can jump without appearing in that year's primary balance.

**Treating $r$, $g$ and $pb$ as independent.** Suppose debt is 150, GDP is 100, $r = g = 3\%$ and $pb = 0$, so the ratio would hold at 150%. The government now cuts spending by 1. Assume taxes take 40% of GDP.

| Assumed spending multiplier | GDP next year | Improvement in $PB$ | Next ratio |
| --- | --- | --- | --- |
| 1.5 | $103 - 1.5 = 101.5$ | $1 - 0.6 = 0.4$ | about 151.8% |
| 0.5 | $103 - 0.5 = 102.5$ | $1 - 0.2 = 0.8$ | just under 150% |

A spending cut can raise or lower the ratio in the first year, depending on how strongly GDP responds. This one-year illustration does not settle the longer-run effect.

**Reading "stable" as "safe".** A flat ratio does not guarantee that lenders will keep rolling the debt over. Currency and central-bank backstop arrangements still matter.

**Copying household logic.**

|  | Typical household | Government |
| --- | --- | --- |
| Time horizon | Usually expected to repay within a lifetime | Can roll debt over indefinitely while lenders are willing |
| Income | Cannot make others pay it | Can tax |
| Money | Cannot issue it | Can, if it controls its own currency |
| Effect of cutting spending | Too small to move national income | Can lower GDP and its own tax revenue |

These powers are real but limited. Taxing has economic and political limits, money creation can cause inflation, and it cannot directly create the foreign currency needed for foreign-currency debt.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> Debt is 270. GDP is 300 this year and 312 next year. The interest rate on the debt is 6% (nominal). The government runs a primary surplus of 1% of next year's GDP.
>
> Find next year's debt ratio and the ratio-stabilizing primary balance. A minister says, "Real growth is only 1%, so the gap between interest and growth is 5 points." Evaluate that claim.

> [!check]- Answer & Why
>
> - Starting ratio: $270/300 = 90\%$. Nominal $g = 312/300 - 1 = 4\%$.
> - Interest is $16.2$ and $PB = 3.12$.
> - $D_{next} = 270 + 16.2 - 3.12 = 283.08$.
> - $d_{next} = 283.08/312 \approx 90.7\%$, so it is **rising despite a primary surplus**.
> - $pb^* = 0.90 \times 0.02/1.04 \approx 1.7\%$.
>
> The minister is wrong because he subtracted real growth from a nominal rate. The consistent nominal gap is $6 - 4 = 2$ points.

> [!question] 2. Transfer: a peg breaks  
> A country's debt ratio is 60%, and 70% of that debt is in dollars. Its peg breaks and the local price of a dollar rises 50% at the start of the year. Inflation helps push nominal GDP up 20%. The interest rate on all the debt is 8%, and the primary surplus is 2% of next year's GDP.
>
> Since $g$ is far above $r$ and there is a surplus, does the ratio fall?

> [!check]- Answer & Why  
> **No, it rises to about 70.9%.** Take starting GDP as 100.
>
> - Revalue first: dollar debt goes from $42$ to $63$. With $18$ of local debt, the total is $81$.
> - Add interest and subtract the surplus: $81 \times 1.08 - 0.02 \times 120 = 85.08$.
> - Divide by new GDP: $85.08/120 = 70.9\%$.
>
> Without the revaluation, the ratio would have fallen to 52%. A favourable $r - g$ was overwhelmed by the balance-sheet effect of depreciation. Inflation does not erode dollar debt the way it erodes fixed-rate local-currency debt.

> [!question] 3. Transfer: a central-bank decision  
> A central bank raises its policy rate by 4 points. Public debt is 100% of GDP, in local currency. A quarter of it comes due each year, and the rest has fixed rates. Assume new borrowing rates rise by the full 4 points and stay there. What happens to the government's $r$ and to $pb^*$, holding $g$ fixed?

> [!check]- Answer & Why  
> In year one, only a quarter reprices, so average $r$ rises about **1 point**. $pb^*$ rises by about 1% of GDP (slightly less after dividing by $1+g$). After four years the whole debt has repriced, so the increase is about **4 points** of GDP.
>
> The delay comes from rollover. "Holding $g$ fixed" is a simplification: tightening usually slows spending and may lower $g$ for a time, which would raise $pb^*$ further.

### Retention Anchors

**Decision triggers**

- "Debt is at a record high in money terms": divide by GDP first.
- "The government has a deficit": separate the primary balance from interest, then compare with $pb^*$.
- "Rates went up": ask how much debt reprices, and when.
- "The currency fell": ask what currency the debt is in.

**Invariants**

$$
d_{next} = d\,\frac{1+r}{1+g} - pb \qquad\qquad pb^* = d\,\frac{r-g}{1+g}
$$

For small rates, the change in the ratio is roughly $(r-g)\,d - pb$. With very high inflation, use the exact formula.

**Error traps**

- "Debt must shrink in money terms for the burden to fall." The US example shows otherwise.
- "Any deficit raises the ratio." It depends on the size of the deficit relative to debt and growth.
- "A primary surplus guarantees a falling ratio." A large enough $r - g$ or a revaluation can outweigh it.
- Never pair a real rate with a nominal one.

**Next:** this unit treated $r$ as given. The next one looks at what happens when it moves sharply, using the euro area in 2010–12 and UK government borrowing in 2022.
