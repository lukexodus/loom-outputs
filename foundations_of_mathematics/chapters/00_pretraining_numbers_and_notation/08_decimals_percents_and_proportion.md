## Decimals, Percents, and Proportion

### Advance Organizer

**Where you are:** You can already write $a/b$ as $a$ copies of $1/b$, find a common denominator, and multiply and divide fractions (the previous unit). This unit adds three tools built from those same ideas: **decimals** (fractions whose bottom number is always $10$, $100$, $1000$, and so on), **percent** (a fraction whose bottom number is always $100$, used as a multiplier), and **ratio and proportion** (comparing two amounts by multiplying, not subtracting).

**Problem solved:** Fractions like $\tfrac{3}{8}$ and $\tfrac{2}{5}$ are hard to compare at a glance because their denominators differ. Decimals and percents put every quantity on one shared scale, so comparing, ordering, and combining them becomes routine. They also let you predict what happens when a price rises and then falls.

**Quick refresher (the previous unit):** To multiply fractions, multiply tops and multiply bottoms. To divide by a fraction, multiply by its reciprocal. Both come up below.

**Spiral link (Fractions as Numbers):** A fraction is a *number* with a position on the number line, not just a pair of whole numbers. Every decimal and percent in this unit is a fraction in disguise and sits at an exact point on that same line.

> [!question] Entry Prediction  
> A shirt costs $100$. The store raises the price by $20\%$. Next month it lowers the new price by $20\%$. Do you predict the final price is **more than**, **less than**, or **exactly** $100$? Commit to a guess and a one-sentence reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **Less than $100$.** The $20\%$ rise is taken from $100$ and adds $20$, giving $120$. The $20\%$ fall is taken from $120$ (the *new* price), and $20\%$ of $120$ is $24$, so the price drops by $24$, ending at $96$. The two "$20\%$"s are measured against different starting amounts, so they do not cancel. The sections below show how to see this by multiplication.

### Concrete-to-Abstract Model

#### Decimals: place value that continues past the ones place

You know that in $345$, each digit's place is worth $10$ times the place to its right: hundreds, tens, ones. Keep going to the right of the ones place and each place is worth **one-tenth** of the one before it. A dot, the **decimal point**, marks where the ones place ends.

| Place | hundreds | tens | ones | **.** | tenths | hundredths | thousandths |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Worth | $100$ | $10$ | $1$ |  | $\tfrac{1}{10}$ | $\tfrac{1}{100}$ | $\tfrac{1}{1000}$ |
| Digit in $345.627$ | $3$ | $4$ | $5$ |  | $6$ | $2$ | $7$ |

So $345.627 = 300 + 40 + 5 + \tfrac{6}{10} + \tfrac{2}{100} + \tfrac{7}{1000}$.

**Invariant (decimals as base-ten fractions):** A decimal is a fraction whose denominator is a power of ten, with the digits counting how many of each unit. For example:

$$
0.45 = \frac{4}{10} + \frac{5}{100} = \frac{40}{100} + \frac{5}{100} = \frac{45}{100}
$$

Here the common-denominator idea from earlier units does the work: $\tfrac{4}{10}$ becomes $\tfrac{40}{100}$ by multiplying by $1$ in the form $\tfrac{10}{10}$. Reading a decimal aloud follows the same pattern: $0.45$ is "forty-five hundredths" because $45$ copies of $\tfrac{1}{100}$.

**Comparing decimals:** Give both numbers the same last place so you are counting the same unit.

$$
0.5 = \frac{5}{10} = \frac{50}{100} \qquad\text{and}\qquad 0.45 = \frac{45}{100}
$$

Now it is plain: $50$ hundredths is more than $45$ hundredths, so $0.5 > 0.45$.

**Converting a fraction to a decimal:** A fraction means division (from "division as the inverse of multiplication," $\tfrac{a}{b}$ is the number that, multiplied by $b$, gives $a$). So $\tfrac{3}{8}$ is $3 \div 8$:

$$
\frac{3}{8} = 0.375 \quad\text{because}\quad 0.375 \times 8 = 3.000
$$

Some fractions never end: $\tfrac{1}{3} = 0.333\ldots$ (the $3$ repeats forever). A bar over the repeating digit is the usual shorthand, $0.\overline{3}$.

#### Percent: a fraction over $100$, used as a multiplier

**Percent** means "per hundred." So $20\%$ is $20$ copies of $\tfrac{1}{100}$:

$$
20\% = \frac{20}{100} = 0.20 = \frac{1}{5}
$$

"Of" in "$20\%$ of $120$" means multiply (the earlier unit's "a fraction of a fraction"):

$$
20\% \text{ of } 120 = \frac{20}{100} \times 120 = 0.20 \times 120 = 24
$$

**Percent as a multiplier.** This is the key idea. Raising a price by $20\%$ means keeping all of it ($100\%$, or the factor $1$) and adding $0.20$ more:

$$
\text{new price} = 1 \times \text{old} + 0.20 \times \text{old} = (1 + 0.20)\times \text{old} = 1.20 \times \text{old}
$$

Lowering by $20\%$ means keeping $100\% - 20\% = 80\%$ of it, a factor of $0.80$.

| Change | What you keep | Multiplier |
| --- | --- | --- |
| Rise $20\%$ | $100\% + 20\%$ | $1.20$ |
| Fall $20\%$ | $100\% - 20\%$ | $0.80$ |
| Rise $5\%$ | $100\% + 5\%$ | $1.05$ |
| Fall $50\%$ | $100\% - 50\%$ | $0.50$ |

**Successive changes multiply their factors.** Each new percent applies to the *result so far*, so you chain the multipliers:

$$
\text{final} = \text{start} \times 1.20 \times 0.80 = \text{start} \times 0.96
$$

A factor of $0.96$ means you end with $96\%$ of the start, which is a net **fall of $4\%$**.

#### Ratio and proportion: comparing by multiplication

A **ratio** compares two quantities by how many times one fits into the other. "$3$ cups of flour to $2$ cups of sugar" is written $3:2$ and can also be read as the fraction $\tfrac{3}{2}$. Equivalent ratios come from multiplying both parts by the same number, which is exactly "equivalent fractions as multiplication by $1$":

$$
3:2 = 6:4 = 9:6 = 30:20
$$

A **proportion** is a statement that two ratios are equal. To find a missing amount, use the multiplier connecting the two equal ratios.

*Example:* A recipe uses $3$ cups of flour for $2$ cups of sugar. How much flour goes with $10$ cups of sugar?

The sugar went from $2$ to $10$, which is a factor of $10 \div 2 = 5$. The flour must scale by the same factor: $3 \times 5 = 15$ cups.

(svg_diagram) Structural picture of the proportion, showing that both quantities are scaled by the same factor:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 190" role="img" aria-label="(svg_diagram) Proportion: both amounts multiplied by the same factor 5">  
 <title>(svg_diagram) Proportion: flour and sugar both scaled by factor 5</title>  
 <rect x="30" y="30" width="120" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="90" y="56" text-anchor="middle" font-size="16" fill="currentColor">flour: 3</text>  
 <rect x="30" y="110" width="120" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="90" y="136" text-anchor="middle" font-size="16" fill="currentColor">sugar: 2</text>  
 <rect x="370" y="30" width="120" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="430" y="56" text-anchor="middle" font-size="16" fill="currentColor">flour: ?</text>  
 <rect x="370" y="110" width="120" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="430" y="136" text-anchor="middle" font-size="16" fill="currentColor">sugar: 10</text>  
 <line x1="155" y1="50" x2="365" y2="50" stroke="currentColor" stroke-width="2" />  
 <polygon points="365,50 355,45 355,55" fill="currentColor" />  
 <text x="260" y="42" text-anchor="middle" font-size="15" fill="currentColor">× 5</text>  
 <line x1="155" y1="130" x2="365" y2="130" stroke="currentColor" stroke-width="2" />  
 <polygon points="365,130 355,125 355,135" fill="currentColor" />  
 <text x="260" y="122" text-anchor="middle" font-size="15" fill="currentColor">× 5</text>  
</svg>

**Invariant (ratio and proportion):** Two amounts stay in the same ratio exactly when both are multiplied by the *same* factor. Adding the same number to both breaks the ratio. (Adding $8$ to both $3$ and $2$ gives $11:10$, which is not $3:2$.)

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: converting between forms

**Problem:** Write $\tfrac{7}{20}$ as a decimal and as a percent.

1. **Make the denominator $100$.** Since $20 \times 5 = 100$, multiply top and bottom by $5$ (this is multiplying by $\tfrac{5}{5} = 1$, so the value is unchanged): $\tfrac{7}{20} = \tfrac{35}{100}$.
2. **Read it as a decimal.** $35$ copies of $\tfrac{1}{100}$ is $0.35$.
3. **Read it as a percent.** "Per hundred" is exactly what $\tfrac{35}{100}$ is, so it is $35\%$.

**Answer:** $\tfrac{7}{20} = 0.35 = 35\%$. Shortcut that follows from step 3: to convert a decimal to a percent, multiply by $100$ (move the point two places right); to go back, divide by $100$.

#### Worked example 2: a percent-change chain

**Problem:** A phone costs $800$. It is discounted $25\%$, then a further $10\%$ off the sale price. What is the final price, and what single percent off is that?

1. **Write each change as a multiplier.** A $25\%$ discount keeps $75\%$, so the factor is $0.75$. A $10\%$ discount keeps $90\%$, so the factor is $0.90$.
2. **Chain them.** Each discount applies to the result of the one before, so multiply: $0.75 \times 0.90 = 0.675$.
3. **Apply to the start.** $800 \times 0.675 = 540$.
4. **Find the single equivalent change.** Keeping $0.675 = 67.5\%$ means losing $100\% - 67.5\% = 32.5\%$.

**Answer:** The final price is $540$, equivalent to a single $32.5\%$ discount. Note this is *not* $25\% + 10\% = 35\%$, because the second discount was taken from a smaller number.

#### Faded practice

> [!question]  
> A town's population is $2000$. It grows by $10\%$, then grows by another $10\%$. Fill in the blanks:
>
> 1. Multiplier for a $10\%$ rise: $\_\_\_$
> 2. Combined factor: $\_\_\_ \times \_\_\_ = \_\_\_$
> 3. Final population: $2000 \times ___ = ___$
> 4. Is this the same as a single $20\%$ rise? Why or why not?
>
> > [!check]- Answer & Why
> >
> > 1. $1.10$ (keep $100\%$, add $10\%$).
> > 2. $1.10 \times 1.10 = 1.21$.
> > 3. $2000 \times 1.21 = 2420$.
> > 4. **No.** A single $20\%$ rise gives $2000 \times 1.20 = 2400$. The second $10\%$ is taken from the already-grown $2200$, so it adds $220$ instead of $200$. The combined factor $1.21$ means a $21\%$ rise: the extra $1\%$ is "growth on the growth."

#### Misconception repair 1: "A $20\%$ rise followed by a $20\%$ fall restores the original"

**Why it feels right:** The numbers $20$ and $20$ look like they should cancel, the way $+20$ and $-20$ do in signed movement.

**Why it fails:** Signed movement adds *fixed amounts*. A percent is a *fraction of the current amount*, so its size depends on what it is applied to. The factors are $1.20$ and $0.80$:

$$
1.20 \times 0.80 = 0.96 \neq 1
$$

To undo a rise by factor $1.20$, you need the **reciprocal** factor $\tfrac{1}{1.20} = 0.8\overline{3}$, which is a fall of about $16.7\%$, not $20\%$. (The reciprocal is the number that multiplies with the original to give $1$, which is why it reverses the change.)

#### Misconception repair 2: "$0.45$ is greater than $0.5$ because $45 > 5$"

**Why it feels right:** With whole numbers, more digits means a bigger number. But here the digits sit in *different places*.

**Why it fails:** The digit $5$ in $0.5$ is in the tenths place, so it is worth $\tfrac{5}{10}$. The digits $45$ in $0.45$ end in the hundredths place, so they are worth $\tfrac{45}{100}$. Compare in a shared unit:

$$
0.5 = 0.50 = \frac{50}{100} > \frac{45}{100} = 0.45
$$

Adding a zero on the right of a decimal never changes its value (it is multiplying top and bottom by $10$, which is multiplying by $1$), so you can always pad to equal length before comparing.

### Exit Check (Production & Transfer)

> [!question]  
> **Part A (explain).** In your own words, why does a $50\%$ increase followed by a $50\%$ decrease leave you with *less* than you started with? Use multipliers in your explanation.
>
> **Part B (transfer).** A recipe makes $12$ muffins using $3$ eggs. You want to make $20$ muffins. (i) How many eggs are needed? (ii) Write the ratio of eggs to muffins as a decimal. (iii) A store sells the eggs at a price that rises $10\%$ and then falls $10\%$. By what percent is the final price different from the original?
>
> > [!check]- Answer & Why  
> > **Part A.** The $50\%$ increase multiplies by $1.5$, and the $50\%$ decrease multiplies by $0.5$. Chained: $1.5 \times 0.5 = 0.75$, so you end with $75\%$ of the start. The decrease is taken from the *larger* amount, so it removes more than the increase added. To get back to the start after $\times 1.5$, you would need $\times \tfrac{1}{1.5} = \tfrac{2}{3}$, a fall of only about $33.3\%$.
> >
> > **Part B.**  
> > (i) Muffins went from $12$ to $20$, a factor of $\tfrac{20}{12} = \tfrac{5}{3}$. Eggs scale by the same factor: $3 \times \tfrac{5}{3} = 5$ eggs.  
> > (ii) $3:12 = \tfrac{3}{12} = \tfrac{1}{4} = 0.25$ eggs per muffin. (Check with part i: $20 \times 0.25 = 5$. ✓)  
> > (iii) Factors: $1.10 \times 0.90 = 0.99$. The final price is $99\%$ of the original, a net fall of **$1\%$**. Even a small symmetric rise-and-fall leaves a gap, because the fall is taken from the bigger number.

### Retention Anchors

**Core primitives**

- A decimal is a base-ten fraction: each place right of the point is worth $\tfrac{1}{10}$ of the place before it.
- Percent means "per hundred": $p\% = \tfrac{p}{100}$.
- A percent change is a **multiplier**: rise $p\%$ gives $1 + \tfrac{p}{100}$; fall $p\%$ gives $1 - \tfrac{p}{100}$.
- A ratio compares two amounts by multiplication; equal ratios come from scaling both parts by the same factor.

**Causal edges**

- Pad decimals to the same last place, then compare numerators, because equal denominators make the count of units decisive.
- Successive percent changes multiply because each applies to the result of the previous one.
- A rise and a fall of the same percent do not cancel because the factors $(1+r)$ and $(1-r)$ multiply to $1 - r^2$, which is below $1$. (Here $r$ is the percent written as a decimal, for example $0.20$; you will meet this pattern with letters later.)
- To undo a change, multiply by the **reciprocal** of its factor.

**Boundary conditions**

- Adding the same amount to both parts of a ratio **breaks** it; only multiplying by the same factor preserves it.
- Percentages of *different* base amounts cannot be added directly ($25\%$ of $800$ plus $10\%$ of $800$ is not the same as a $25\%$-then-$10\%$ chain).
- Some fractions (such as $\tfrac{1}{3}$) have repeating decimals that never end, so a terminating decimal is only exact when the denominator, after reducing, has only the prime factors $2$ and $5$.
- A "percent of" with the whole at $100\%$ can exceed $100\%$ (for example $150\%$ means a factor of $1.5$); percent is not limited to parts of a whole.

**Next:** The unit ahead, *Powers, Grouping, and Order of Operations*, will give you notation for repeated multiplication (like $1.1 \times 1.1 \times 1.1$) and rules so that a long calculation reads one way only.
