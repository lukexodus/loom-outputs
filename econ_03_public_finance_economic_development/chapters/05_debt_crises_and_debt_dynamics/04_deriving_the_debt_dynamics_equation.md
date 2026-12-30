## Deriving the Debt Dynamics Equation

### Advance Organizer

**Goal.** Build one line of arithmetic that turns last year's debt-to-GDP ratio into this year's. Then solve it for the budget balance that holds the ratio still.

**What you already have**

- **The Bathtub That Grows:** debt is the water, GDP (total yearly output and income) is a tub that can grow, and the debt ratio is how full the tub is.
- **Reading Formulas Without Fear:** say each symbol in words, plug in numbers, then check an easy case.
- **National Income, Prices, and Currencies:** "nominal" figures include price rises, while "real" figures strip them out.

**When to use this.** Use it when someone claims a budget, subsidy or borrowing plan is "affordable" and you have figures for debt, interest, growth and the primary balance. The **primary balance** is revenue minus spending, *not counting interest*.

> [!question] Entry Prediction  
> Two countries each owe 80% of GDP, and each has a primary balance of exactly zero. Country A pays 9% interest on its debt. Country B pays 3%.
>
> Whose debt ratio rises this year? Commit to an answer, and name anything else you would want to know.

> [!check]- Answer & Why  
> You cannot tell without growth. Suppose GDP in cash terms grows 12% in A and 1% in B.
>
> - **A:** $80 \times 1.09 / 1.12 = 77.9\%$. The ratio **falls**.
> - **B:** $80 \times 1.03 / 1.01 = 81.6\%$. The ratio **rises**.
>
> The interest rate makes the top of the fraction (debt) grow. Economic growth makes the bottom (GDP) grow. What matters for the ratio is which grows faster. The rest of this unit shows where that calculation comes from.

---

### Conceptual Why + Worked Example

#### Start with the money

A made-up country, Meridia, had these figures:

| Item | Value |
| --- | --- |
| Debt at the end of last year | 120 billion |
| GDP last year | 200 billion |
| Interest rate on the debt (nominal) | 8% |
| GDP growth (nominal) | 5% |
| This year's primary balance | surplus of 2.1 billion |

Last year's ratio was $120/200 = 60\%$. Now work through this year.

1. **Interest:** $0.08 \times 120 = 9.6$ billion. *Why:* the old debt charges rent.
2. **New debt:** $120 + 9.6 - 2.1 = 127.5$ billion. *Why:* interest adds to the debt, and a primary surplus pays some of it off.
3. **New GDP:** $200 \times 1.05 = 210$ billion. *Why:* the tub grew.
4. **New ratio:** $127.5 / 210 = 60.7\%$.

#### Now replace the numbers with symbols

| Symbol | In words |
| --- | --- |
| $D_t$, $D_{t-1}$ | debt at the end of this year, and of last year |
| $Y_t$, $Y_{t-1}$ | GDP this year, and last year |
| $r$ | average interest rate on the existing debt |
| $g$ | growth rate of GDP |
| $PB_t$ | primary balance in money (surplus is positive, deficit is negative) |
| $d_t = D_t/Y_t$ | debt ratio |
| $pb_t = PB_t/Y_t$ | primary balance as a share of GDP |

#### Derive it, line by line

**Line 1.** Write down what moves the debt.

$$
D_t = D_{t-1} + rD_{t-1} - PB_t
$$

*Why:* debt is a stock. We assume only two flows change it: interest and the primary balance.

**Line 2.** Collect the two $D_{t-1}$ terms.

$$
D_t = (1+r)D_{t-1} - PB_t
$$

*Why:* keeping the old debt (the 1) and adding interest (the $r$) is one multiplication.

**Line 3.** Divide every term by this year's GDP.

$$
\frac{D_t}{Y_t} = \frac{(1+r)D_{t-1}}{Y_t} - \frac{PB_t}{Y_t}
$$

*Why:* we care about debt compared with the income that has to carry it. Dividing both sides by the same number keeps them equal.

**Line 4.** In the debt term only, write $Y_t$ as $(1+g)Y_{t-1}$.

$$
d_t = \frac{(1+r)D_{t-1}}{(1+g)Y_{t-1}} - pb_t
$$

*Why:* this pairs last year's debt with last year's GDP, which together make last year's ratio.

**Line 5.** Replace $D_{t-1}/Y_{t-1}$ with $d_{t-1}$.

$$
\boxed{d_t = \frac{1+r}{1+g}\,d_{t-1} - pb_t}
$$

This is the **debt law of motion**: the rule that carries the ratio from one year to the next.

```mermaid
flowchart LR
    A["Last year's ratio<br/>60.0%"] --> B["Multiply by (1 + r) ÷ (1 + g)<br/>1.08 ÷ 1.05"]
    R["Interest rate r<br/>pushes the ratio up"] --> B
    G["Growth rate g<br/>pushes the ratio down"] --> B
    B --> C["Before the primary balance<br/>61.7%"]
    C --> D["Subtract primary balance<br/>surplus of 1.0%"]
    D --> E["This year's ratio<br/>60.7%"]
```

**Plug-in check:** Meridia's surplus is $2.1/210 = 1\%$ of GDP. So $d_t = (1.08/1.05)(0.60) - 0.01 = 0.607$. This matches the money calculation.

#### Solve for the balance that holds the ratio steady

"Steady" means this year's ratio equals last year's. Call both $d$, and call the balance that achieves this $pb^*$.

$$
d = \frac{1+r}{1+g}\,d - pb^*
$$

Move $pb^*$ to the left and $d$ to the right:

$$
pb^* = \frac{1+r}{1+g}\,d - d
$$

Write the lone $d$ as $\frac{1+g}{1+g}d$, then subtract the fractions. The 1s cancel:

$$
\boxed{pb^* = \frac{r-g}{1+g}\,d}
$$

$pb^*$ is the **debt-stabilising primary balance**. The term $r-g$ is the **interest–growth gap**.

**For Meridia:** $pb^* = (0.03/1.05) \times 0.60 = 1.71\%$ of GDP, or 3.6 billion. Its actual surplus is 1%, so it is short by about 0.7 percentage points.

Check the result: $120 + 9.6 - 3.6 = 126$, and $126/210 = 60\%$. The debt **rose by 6 billion** while the ratio stayed put. Holding the ratio steady does not require paying the debt down.

#### Read the sign of the gap

| Gap | Primary balance that holds the ratio steady (when debt is positive) |
| --- | --- |
| $r > g$ | a surplus |
| $r = g$ | exactly zero |
| $r < g$ | a deficit, **up to a limit** set by the formula |

The gap is only one input. The starting debt $d$ sets how much the gap matters: a 3-point gap needs roughly five times the surplus at 150% debt as at 30%.

#### The trap: mixing nominal and real

A country has debt of 70% of GDP, a **nominal** interest rate of 10%, **real** growth of 3% and inflation of 6%.

| Method | Interest | Growth | $pb^*$ |
| --- | --- | --- | --- |
| Wrong: mixed | 10% nominal | 3% real | 4.76% |
| Right: both nominal | 10% | $1.03 \times 1.06 - 1 = 9.18\%$ | 0.53% |
| Right: both real | $1.10/1.06 - 1 = 3.77\%$ | 3% | 0.53% |

The mixed version overstates the required surplus about nine times. It counts inflation inside the interest rate but leaves it out of growth.

Both correct versions agree because, with inflation written as $\pi$:

$$
\frac{1+r_{nominal}}{1+g_{nominal}} = \frac{(1+r_{real})(1+\pi)}{(1+g_{real})(1+\pi)} = \frac{1+r_{real}}{1+g_{real}}
$$

The inflation factor cancels, provided you use the same one on both.

---

### Faded Example

The made-up city of Rivermouth is losing employers. Its local economy is shrinking, and so is its tax base.

| Item | Value |
| --- | --- |
| Debt at the end of last year | 20 billion |
| Local GDP last year | 50 billion |
| Nominal interest rate | 6% |
| Nominal growth of local GDP | **minus** 2% |
| This year's primary balance | **deficit** of 0.5% of GDP |

> [!question] Fill the blanks
>
> 1. Last year's ratio: $d_{t-1} = $ ____
> 2. Multiplier: $(1+r)/(1+g) = $ ____ $/$ ____ $=$ ____
> 3. With its sign, $pb_t = $ ____
> 4. This year's ratio: $d_t = $ ____
> 5. Stabilising balance: $pb^* = $ ____
> 6. Change needed in the primary balance: ____ percentage points

> [!check]- Answer & Why
>
> 1. $20/50 = 40\%$.
> 2. $1.06/0.98 = 1.0816$. Negative growth makes the bottom number smaller than 1.
> 3. $-0.005$, because a deficit is negative.
> 4. $(1.0816)(0.40) - (-0.005) = 43.8\%$. Subtracting a negative adds to the ratio.
> 5. $(0.06 - (-0.02))/0.98 \times 0.40 = 3.27\%$ surplus. The gap is 8 points, not 4.
> 6. $3.27 - (-0.5) = $ about 3.8 points.
>
> **Why it matters:** a 6% rate might look manageable, but a shrinking economy turns it into an 8-point gap. Raising tax rates or cutting services to find that surplus could drive more people and firms away, which is the shrinking tax-base spiral. The formula tells you the size of the surplus needed, not whether the city can deliver it.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Mixing nominal and real | The gap is wrong by about the inflation rate | Match $r$ and $g$ before subtracting |
| Using today's new borrowing rate as $r$ | Older debt may still carry older rates | Use the average rate, then check how soon debt matures |
| Debt in foreign currency | Exchange-rate moves change the debt, which Line 1 leaves out | Treat the one-line result as incomplete |
| Shortcut $pb^* \approx (r-g)\,d$ | It drifts when growth in cash terms is high | Divide by $(1+g)$ |
| "Stable means safe" | Lenders may still refuse to roll over maturing debt | Check liquidity and rollover need separately |
| Treating inputs as fixed | A policy may change $r$ or $g$ as well as $pb$ | State what you assume about each |

**The shortcut in numbers:** with $r = 40\%$, $g = 30\%$ and $d = 100\%$, the exact answer is 7.7% of GDP. The shortcut says 10%.

**A crisis to picture:** in the early 2010s, Greece faced soaring market borrowing rates while its GDP was shrinking. Both sides of the gap moved against it. Cheaper official loans meant the average rate it paid differed greatly from the market rate, so the choice of $r$ mattered.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A country has debt of 90% of GDP, a nominal interest rate of 7%, real growth of 2%, inflation of 4% and a primary surplus of 0.5% of GDP.
>
> Find this year's debt ratio, the stabilising primary balance and the change needed.

> [!check]- Answer & Why  
> **Match the terms first:** $g_{nominal} = 1.02 \times 1.04 - 1 = 6.08\%$.
>
> **This year's ratio:** $(1.07/1.0608)(0.90) - 0.005 = 90.3\%$.
>
> **Stabilising balance:** $(0.07 - 0.0608)/1.0608 \times 0.90 = 0.78\%$ surplus.
>
> **Change needed:** about 0.28 points more surplus.
>
> If you got a required surplus of about 4.4%, you set real growth against a nominal interest rate.

> [!question] Problem 2: Transfer to an industrial policy  
> A minister proposes a permanent, borrowed subsidy for a new battery industry, costing 1.5% of GDP a year. The country's debt is 50% of GDP, its primary balance is currently zero, nominal interest is 4% and nominal growth is 6%.
>
> The minister says: "We borrow more cheaply than we grow, so this costs nothing in debt terms."
>
> (a) Test the claim. (b) What nominal growth rate would hold the ratio at 50% with the subsidy in place?

> [!check]- Answer & Why  
> **(a)** The stabilising balance is $(0.04 - 0.06)/1.06 \times 0.50 = -0.94\%$. The country can hold 50% with a primary deficit of up to about 0.94% of GDP. The subsidy creates a 1.5% deficit, which exceeds that limit.
>
> This year's ratio is $(1.04/1.06)(0.50) + 0.015 = 50.6\%$, so it **rises even though $r < g$**. If all inputs stayed fixed, it would keep climbing by smaller steps toward about 80%.
>
> **(b)** Solve $0.50 = (1.04/(1+g))(0.50) + 0.015$. Then $0.485 = 0.52/(1+g)$, so $g = 7.2\%$.
>
> **Why it matters:** the subsidy must add about 1.2 points to nominal growth, and keep adding it, assuming the interest rate and other budget items stay unchanged. Higher prices do not show that the industry raised real output. Ask for evidence of additionality: what growth would happen *because of* the subsidy, compared with no subsidy. A protected or subsidised firm that never becomes productive leaves the cost without the growth.

---

### Retention Anchors

**Decision triggers**

- "We can afford it because rates are low" → ask for growth, starting debt and the primary balance.
- "Debt went up" → check whether the *ratio* went up.
- "Growth is 3%" next to "interest is 10%" → ask whether each is real or nominal.

**Invariants**

$$
d_t = \frac{1+r}{1+g}\,d_{t-1} - pb_t \qquad pb^* = \frac{r-g}{1+g}\,d
$$

- A surplus is positive and is subtracted. A deficit is negative and so adds to the ratio.
- Easy check: if $r = g$ and $pb = 0$, the ratio must not move.

**Common traps**

- Judging sustainability by the interest rate alone.
- Subtracting real growth from a nominal interest rate.
- Reading "$r < g$" as "any deficit is fine".
- Reading "the ratio is steady" as "the government is safe".

**One-sentence model:** interest swells the debt, growth swells the economy that carries it, and the primary balance decides whether the budget offsets the difference.
