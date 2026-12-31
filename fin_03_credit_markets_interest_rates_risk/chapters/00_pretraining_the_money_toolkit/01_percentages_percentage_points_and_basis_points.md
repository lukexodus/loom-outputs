## Percentages, Percentage Points and Basis Points

### Advance Organizer

In March 2023, a US lender called Silicon Valley Bank failed. In the year before, interest rates had jumped. **Interest** is the fee paid for using someone else's money, and an **interest rate** states that fee as a share of the sum, usually per year.

The US central bank, the Federal Reserve, steers a very short-term interest rate inside a target range. The top of that range was 0.25% in early March 2022 and 4.75% in early February 2023. The bank had put much money into long-term investments that paid fixed, low rates. When market rates jumped, those investments lost market value, customers rushed to withdraw, and the bank failed. Later units explain that chain.

This unit handles the first link: **how big was the rate move, and what is it worth in money?**

**Goal.** Take any rate move and:

1. State the absolute move (how far the rate itself travelled).
2. State the relative move (how big that is compared with where it started).
3. Turn it into money per year on a stated sum.

**Refresher.** You already know that decimals and fractions are two ways to write the same number, so $0.25 = \frac{1}{4}$.

**When this applies.** Use it whenever someone says a rate, price or share "rose" or "fell". Every money figure here assumes one full year and a sum that stays the same.

> [!question] Entry Prediction  
> Commit to an answer for both before opening the key.
>
> 1. You have $1,000 in an investment. It loses 50%, then gains 50%. How much do you have?
> 2. A rate goes from 2% to 3%. Has it risen by 1%?

> [!check]- Answer & Why
>
> 1. **$750.** Losing 50\% of $1,000 leaves $500. The 50\% gain is then measured on $500, so it adds only $250.
> 2. **Not in the usual relative sense.** It rose by 1 **percentage point**. Compared with its starting level of 2, a rise of 1 is half as much again, so the rate rose by **50%**.
>
> Both traps have the same cause: a percentage means nothing until you know what it is a percentage *of*.

### Conceptual Why + Worked Example

#### Idea 1: A percentage of an amount

"Percent" means "per hundred". So 3% is $\frac{3}{100}$, or 0.03. The **base** is the amount the percentage is taken from.

$$
\text{part} = \frac{\text{percent}}{100} \times \text{base}
$$

For example, 3% of $200 is $0.03 \times 200 = \$6$.

#### Idea 2: Percentage points versus percentage change

When the thing that moves is itself a percentage, there are two honest ways to measure the move.

| Measure | Question it answers | How to get it | 2% → 3% |
| --- | --- | --- | --- |
| **Percentage points** (absolute) | How far did the rate travel? | new rate − old rate | 1 percentage point |
| **Percentage change** (relative) | How big is that next to the start? | (new − old) ÷ old × 100 | 50% |

#### Idea 3: The basis point

A **basis point** (bp, often said "bip") is one hundredth of a percentage point.

$$
1 \text{ bp} = 0.01 \text{ percentage points} \qquad 100 \text{ bp} = 1 \text{ percentage point}
$$

It exists for two reasons. Small moves matter on large sums, and "25 basis points" can only mean an absolute move. A useful anchor: **1 bp on $1,000,000 is $100 per year.**

#### The procedure

```mermaid
flowchart TD
    A["A rate moves from old to new"] --> B["Subtract: new minus old"]
    B --> C["Absolute move in percentage points"]
    C --> D["Multiply by 100: basis points"]
    C --> E["Divide by 100, times the sum: money per year"]
    C --> F{"Is the old rate zero?"}
    F -->|No| G["Divide by old rate, times 100: percentage change"]
    F -->|Yes| H["Percentage change is undefined"]
```

#### Worked Example

A company has borrowed $8,000,000. Its yearly rate moves with the market and goes from **3.00% to 3.75%**. What changed?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Old yearly interest | $0.0300 \times 8{,}000{,}000 = \$240{,}000$ | Sets the starting cost in money. |
| 2. Absolute move | $3.75 - 3.00 = 0.75$ points | Subtracting shows how far the rate travelled. |
| 3. In basis points | $0.75 \times 100 = 75$ bp | Each point holds 100 bp. |
| 4. Relative move | $\frac{0.75}{3.00} \times 100 = 25\%$ | Compares the move with the **old** rate. |
| 5. Extra money per year | $\frac{0.75}{100} \times 8{,}000{,}000 = \$60{,}000$ | The sum is charged the extra 0.75%. |

**Check it two ways.** The new interest is $0.0375 \times 8{,}000{,}000 = \$300{,}000$, which is $60,000 more than before. Also, 25% of the old $240,000 is $60,000.

Notice which number goes where. The **0.75%** applies to the sum borrowed. The **25%** applies to the old interest bill. Applying 25% to $8,000,000 would give $2,000,000, which is badly wrong.

#### Back to the 2022–23 rate shock

The top of the target range moved from 0.25% to 4.75%.

- Absolute move: 4.50 percentage points, or **450 bp**.
- Relative move: $\frac{4.50}{0.25} \times 100 = 1{,}800\%$.
- On an illustrative $1,000,000 charged at a rate that rose by the full 450 bp: **$45,000 more per year**.

The 1,800% sounds enormous partly because the starting rate was tiny. The 450 bp tells you what it costs. This is not a calculation of the bank's loss, which depends on how investment prices react to rates.

### Faded Example

A family business has borrowed $2,500,000. Its yearly rate goes from **4.00% to 4.60%**.

> [!question] Fill in steps 2 to 5
>
> 1. Old yearly interest: $0.0400 \times 2{,}500{,}000 = \$100{,}000$ *(done for you)*
> 2. Absolute move: ______ percentage points = ______ bp
> 3. Relative move: ______ ÷ ______ × 100 = ______ %
> 4. Extra money per year: ______
> 5. Check: find the new yearly interest and subtract the old.

> [!check]- Answer & Why  
> 2. $4.60 - 4.00 = 0.60$ points $= 60$ bp. Subtraction gives the absolute move.  
> 3. $\frac{0.60}{4.00} \times 100 = 15\%$. The old rate is the base because the question is "how big compared with before?"  
> 4. $\frac{0.60}{100} \times 2{,}500{,}000 = \$15{,}000$. Use the point move on the sum borrowed.  
> 5. $0.0460 \times 2{,}500{,}000 = \$115{,}000$, and $115{,}000 - 100{,}000 = \$15{,}000$. The two routes agree.

### Boundary Conditions & Failure Modes

#### Failure 1: Equal percentages down and up do not cancel

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 220" width="100%" style="max-width:420px" role="img" aria-label="Bars showing 100 falling by half to 50, then rising by half to only 75 (svg_diagram)">  
 <title>Each percentage change uses its own base (svg_diagram)</title>  
 <g fill="currentColor" font-size="13" font-family="sans-serif" text-anchor="middle">  
 <rect x="35" y="40" width="60" height="140" fill-opacity="0.35" />  
 <rect x="150" y="110" width="60" height="70" fill-opacity="0.35" />  
 <rect x="265" y="75" width="60" height="105" fill-opacity="0.35" />  
 <line x1="25" y1="40" x2="335" y2="40" stroke="currentColor" stroke-dasharray="5 4" />  
 <line x1="25" y1="180" x2="335" y2="180" stroke="currentColor" />  
 <text x="65" y="32">100</text>  
 <text x="180" y="102">50</text>  
 <text x="295" y="67">75</text>  
 <text x="65" y="198">Start</text>  
 <text x="180" y="198">Lose 50%</text>  
 <text x="180" y="214">(half of 100)</text>  
 <text x="295" y="198">Gain 50%</text>  
 <text x="295" y="214">(half of 50)</text>  
 </g>  
</svg>

The loss was taken from 100, but the gain was taken from 50. To climb from 50 back to 100 you must gain 50 on a base of 50, which is a **100% gain**.

#### Failure 2: A starting value of zero

If a rate goes from 0.00% to 4.50%, the percentage change would require dividing by zero. It does not exist. Report **450 bp** instead. The bottom of the Federal Reserve's range made exactly this move between early March 2022 and early February 2023.

#### Failure 3: "Rates rose 2%"

Starting from 5%, this phrase could mean two things.

| Reading | New rate | Extra per year on $1,000,000 |
| --- | --- | --- |
| Up 2 percentage points (200 bp) | 7.00% | $20,000 |
| Up 2 percent of the old rate (10 bp) | 5.10% | $1,000 |

One reading costs 20 times the other. Say "points" or "basis points" for absolute moves.

#### Failure 4: The wrong sum or period

The method gives money on the sum the new rate **actually applies to**. If only part of a borrowing is charged the new rate, use only that part. The result is for one full year on an unchanged sum, so do not quote it for other periods without further work.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem 1: A falling rate  
> A borrower owes $6,400,000. The yearly rate goes from 5.25% to 4.50%.
>
> 1. State the move in percentage points and in basis points.
> 2. State the percentage change in the rate.
> 3. State the change in yearly interest in dollars.
> 4. Separately, an investment falls 20%. What percentage gain restores it?

> [!check]- Answer & Why
>
> 1. $4.50 - 5.25 = -0.75$ points, a **fall of 75 bp**. The minus sign records direction.
> 2. $\frac{-0.75}{5.25} \times 100 \approx -14.3\%$. The base is the old rate, 5.25, not the new one.
> 3. $\frac{0.75}{100} \times 6{,}400{,}000 = \$48{,}000$ **less per year**. Check: $336,000 − $288,000 = $48,000.
> 4. **25%.** Picture 100 falling to 80. You need 20 back, measured on 80: $\frac{20}{80} \times 100 = 25\%$.

> [!question] Problem 2: "We're protected"  
> A company owes $15,000,000 at a rate that moves with the market. It has bought a **hedge**, a side deal that pays it money when something it fears happens. This hedge pays all the extra interest on $12,000,000 of the borrowing when rates rise. The rate goes from 3.50% to 5.75%.
>
> The finance chief says, "We're hedged, so this costs us nothing." Is that right? Give the move in bp, the percentage change in the rate, and the extra yearly cost the company still pays.

> [!check]- Answer & Why  
> **The claim is wrong.**
>
> - Move: $5.75 - 3.50 = 2.25$ points $= 225$ bp.
> - Percentage change: $\frac{2.25}{3.50} \times 100 \approx 64.3\%$.
> - Unprotected sum: $15{,}000{,}000 - 12{,}000{,}000 = \$3{,}000{,}000$, which is 20% of the borrowing.
> - Extra cost still paid: $\frac{2.25}{100} \times 3{,}000{,}000 = \$67{,}500$ per year.
>
> Without the hedge the extra cost would be $337,500, so the hedge removes $270,000, or 80%. It shrinks this exposure but does not erase it. Always ask **how much of the sum** is covered.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "The rate rose from A to B" | Subtract for points, then multiply by 100 for bp. |
| "How big a jump is that?" | Divide the move by the **old** value, then multiply by 100. |
| "What does it cost?" | Apply the point move to the affected sum. |
| "It rose 2%" (about a rate) | Ask: 2 points, or 2% of the old rate? |

**Invariants**

- 100 bp = 1 percentage point.
- 1 bp on $1,000,000 = $100 per year.
- Every percentage has a base. Name it before calculating.

**Common error traps**

- Calling a move from 2% to 3% "a 1% rise".
- Believing a 50% loss is repaired by a 50% gain.
- Applying the percentage change of a rate to the sum borrowed.
- Treating "hedged" as "fully covered".
