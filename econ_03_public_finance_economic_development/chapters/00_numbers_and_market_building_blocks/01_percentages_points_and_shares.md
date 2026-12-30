## Percentages, Points, and Shares

### Advance Organizer

**Goal.** By the end you can compute a share and a change without help, and explain why a tax rate going from 10% to 12% is both "up 2 points" and "up 20%".

**What you need.** Only basic arithmetic: add, subtract, multiply and divide.

**When you use this.** Use it whenever a tax proposal, a budget or a plan to support an industry hands you numbers with a % sign, or asks you to compare a piece with a whole.

**One word first.** *Per cent* means "per hundred". So $12\% = \frac{12}{100} = 0.12$, and "12% of 500" means $0.12 \times 500 = 60$.

| Tool | Question it answers |
| --- | --- |
| **Share of a total** | How much of the whole is this piece? |
| **Percentage change** | How big is the move compared with where it started? |
| **Percentage points** | How far apart are two percentages? |

---

> [!question] Entry Prediction  
> Write down your answers before opening the box.
>
> 1. A sales tax rate goes from 10% to 12%. One headline says "tax up 2%". Another says "tax up 20%". Which would you trust?
> 2. A town's road budget is cut by 50%, then later raised by 50%. Is it back where it started?

> [!check]- Answer & Why
>
> 1. The rate rose **20%**, which is also **2 percentage points**. "Up 2%" mixes up the two. The 2 is the gap between the rates, while 20% compares that gap with the old rate of 10.
> 2. **No.** It ends at 75% of where it started. The cut is half of the *large* starting amount, but the rise is half of the *small* amount left after the cut.

---

### Conceptual Why + Worked Example

#### The one idea: every percentage has a base

The **base** is the number you divide by. It is the "of what?" behind every percentage. "Up 20%" means nothing until you know 20% *of what*. Most mistakes come from silently switching bases.

```mermaid
flowchart TD
A["A question about a number"] --> B{"A piece of a whole, or a move?"}
B -->|"Piece of a whole"| C["Share = part ÷ total"]
B -->|"A move"| D{"Is the thing that moved already a percentage?"}
D -->|"No: money, cars, people"| E["Percentage change = (end − start) ÷ start"]
D -->|"Yes: a rate or a share"| F{"What do you want to know?"}
F -->|"Gap between the two percentages"| G["Percentage points = end − start"]
F -->|"Gap compared with the starting percentage"| E
```

To turn any of these divisions into a percentage, multiply by 100.

#### Worked Example A: One tax change, three true numbers

In February 2006 the Philippines raised its value-added tax (VAT, a tax charged on most sales) from 10% to 12%. Take an item priced at 1,000 pesos before tax, and suppose that price stays the same.

**Step 1. Find the gap between the rates.**

$$
12\% - 10\% = 2 \text{ percentage points}
$$

*Why points?* Both numbers are already percentages. Subtracting them tells you how far the rate moved.

**Step 2. Find the percentage change in the rate.**

$$
\frac{12 - 10}{10} = 0.20 = 20\%
$$

*Why divide by 10?* The question is how big the move is compared with the rate you started from.

**Step 3. See what this does in money.**

|  | Old rate | New rate |
| --- | --- | --- |
| Price before tax | 1,000 | 1,000 |
| Tax charged | 100 | 120 |
| Price at the till | 1,100 | 1,120 |

The extra 20 pesos can be compared with three different bases:

| Compare 20 pesos with | Result | Meaning |
| --- | --- | --- |
| Price before tax (1,000) | 2% | This is where the "2" comes from |
| Old tax (100) | 20% | The tax charged is a fifth bigger |
| Old till price (1,100) | about 1.8% | The amount at the till rises much less than 20% |

*Why this matters:* a supporter might say "only 2 points", and an opponent might say "20% more tax". Both can be accurate. Your job is to name the base. (Whether sellers really keep the pre-tax price at 1,000 is a separate question that this arithmetic cannot answer.)

#### Worked Example B: A town in a money squeeze

These numbers are invented. A town with heavy loans plans to pay out $80 million. Under pressure, it cuts the total to $64 million, but its loan payments are fixed.

**Step 1. Compute each share as part ÷ total.** For loan payments at the start:

$$
\frac{16}{80} = 0.20 = 20\%
$$

| Item | Before ($ million) | Share | After ($ million) | Share |
| --- | --- | --- | --- | --- |
| Salaries | 36 | 45% | 32 | 50% |
| Roads | 20 | 25% | 12 | 18.75% |
| Loan payments | 16 | 20% | 16 | 25% |
| Everything else | 8 | 10% | 4 | 6.25% |
| **Total** | **80** | **100%** | **64** | **100%** |

*Why add up to 100%?* The four items cover the whole budget with no overlap, so their shares must make one whole.

**Step 2. Describe what happened to loan payments.**

- The amount changed by $\frac{16 - 16}{16} = 0\%$.
- The share rose by $25 - 20 = 5$ percentage points.
- The share rose by $\frac{25 - 20}{20} = 25\%$.

*Why did the share rise when the payments did not?* A share has two ingredients, the part and the total. Here the total shrank.

**Step 3. Look at salaries.** The amount *fell* by $\frac{4}{36} \approx 11.1\%$, yet the share *rose* by 5 points. A bigger share does not mean more money.

#### Worked Example C: Down 50%, then up 50%

Start the road budget at 100 units.

**Step 1. Cut by 50%.** The base is 100, so you lose 50 and have 50.

**Step 2. Raise by 50%.** The base is now 50, so you gain only 25 and have 75.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 260" width="100%" role="img" aria-label="Bars show 100, then 50 after a 50 percent cut, then 75 after a 50 percent rise, leaving a gap of 25">  
<title>Down 50% then up 50% does not return to the start (svg_diagram)</title>  
<line x1="30" y1="40" x2="410" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<text x="180" y="30" text-anchor="middle" font-size="12" fill="currentColor">starting level = 100</text>  
<line x1="30" y1="200" x2="410" y2="200" stroke="currentColor" stroke-width="1" />  
<rect x="40" y="40" width="70" height="160" fill="`#5b8def`" />  
<rect x="170" y="120" width="70" height="80" fill="`#5b8def`" />  
<rect x="300" y="80" width="70" height="120" fill="`#5b8def`" />  
<rect x="300" y="40" width="70" height="40" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="335" y="64" text-anchor="middle" font-size="12" fill="currentColor">25 short</text>  
<text x="75" y="220" text-anchor="middle" font-size="12" fill="currentColor">Start: 100</text>  
<text x="205" y="220" text-anchor="middle" font-size="12" fill="currentColor">After −50%: 50</text>  
<text x="205" y="238" text-anchor="middle" font-size="11" fill="currentColor">lost half of 100</text>  
<text x="335" y="220" text-anchor="middle" font-size="12" fill="currentColor">After +50%: 75</text>  
<text x="335" y="238" text-anchor="middle" font-size="11" fill="currentColor">gained half of 50</text>  
</svg>

**Step 3. Find the rise that would get you back.** Call it $r$:

$$
50 + 50r = 100 \quad\Rightarrow\quad r = 1 = 100\%
$$

*Why so large?* You need to regain 50 units, but you are now measuring from a base of only 50.

---

### Faded Example

#### Part 1: A rate change

Japan raised its standard consumption tax (a tax on purchases) from 8% to 10% in October 2019. Take an item priced at 5,000 yen before tax, taxed at the standard rate, and suppose that price stays the same.

> [!question] Fill in steps 2 to 4
>
> 1. Gap between the rates: $10 - 8 = 2$ percentage points. *(done for you)*
> 2. Percentage change in the rate: (____ − ____) ÷ ____ = ____%
> 3. Tax charged: before ____ yen, after ____ yen
> 4. Percentage change in the till price: ____%

> [!check]- Answer & Why  
> 2. $(10 - 8) \div 8 = 25\%$. The base is the old rate, 8. The same 2-point move is a bigger percentage change here than from 10 to 12, because it starts from a smaller number.  
> 3. **400** and **500** yen. Each is the rate times the price before tax.  
> 4. $(5{,}500 - 5{,}400) \div 5{,}400 \approx 1.85\%$. The base is now the whole old till price, most of which did not change.

#### Part 2: A shrinking total

Invented numbers: a port city's budget falls from $300 million to $250 million. Its loan payments stay at $45 million.

> [!question] Complete the reasoning
>
> 1. Loan share before: $45 \div 300 = 15\%$. *(done for you)*
> 2. Loan share after: ____%
> 3. Change in the share: ____ points, which is a ____% change
> 4. To restore a $300 million total, the budget must rise by ____%

> [!check]- Answer & Why  
> 2. $45 \div 250 = 18\%$.  
> 3. **+3 points**, and $3 \div 15 = $ **+20%**. The payments did not move. The smaller total made them a bigger piece.  
> 4. $50 \div 250 = $ **20%**. The fall was only $50 \div 300 \approx 16.7\%$. The money is the same $50 million, but the rise is measured from a smaller base.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Starting value is zero | You cannot divide by zero, so there is no percentage change | Report the amounts |
| Very small base | Going from 2 clinics to 6 is "up 200%" but only 4 clinics | Give the amount beside the percentage |
| Negative starting value | The sign of the answer can mislead | Describe the change in plain amounts |
| Overlapping categories | Shares can add to more than 100% | Check that nothing is counted twice |
| "It rose by 2%" said about a rate | It could mean 2 points or 2% of the old rate | Find both the old and new rates |

**Do not simply average percentages with different bases.** Suppose 10 of 100 small firms get a subsidy (government money to help them), which is 10%. Also, 30 of 50 large firms get one, which is 60%. The share across all firms is not the halfway figure of 35%. It is:

$$
\frac{10 + 30}{100 + 50} = \frac{40}{150} \approx 26.7\%
$$

There are more small firms, so their lower share counts for more.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Unassisted Problem  
> Invented numbers: a city budget rises from $400 million to $500 million. Spending on clinics rises from $60 million to $70 million.
>
> 1. What is the clinics' share before and after?
> 2. How did that share change in percentage points, and in percent?
> 3. What was the percentage change in clinic money?
> 4. Separately, the city's bus riders fall by 40%, from 50,000. What percentage rise would bring them back?

> [!check]- Answer & Why
>
> 1. $60 \div 400 = $ **15%**, then $70 \div 500 = $ **14%**.
> 2. **Down 1 point**. In percent, $1 \div 15 \approx $ **6.7% lower**. The base is the old share, 15.
> 3. $10 \div 60 \approx $ **16.7% higher**. Clinics got more money but a smaller share, because the total grew faster (25%) than clinic money did.
> 4. Riders fall to 30,000. Then $20{,}000 \div 30{,}000 \approx $ **66.7%**. The rise must be larger than 40% because it starts from a smaller base.

> [!question] Transfer: Test a minister's claim  
> A country raises its tariff (a tax on goods brought in from abroad) on motorbikes from 10% to 15%. The numbers below are invented.
>
|  | Before | After |
| --- | --- | --- |
| All motorbikes sold | 1,000,000 | 600,000 |
| Home-made motorbikes sold | 200,000 | 180,000 |
>
> The minister says: "We raised the tariff by only 5%. Home makers' share went from 20% to 30%, so our industry is now 10% bigger."
>
> Correct the statement.

> [!check]- Answer & Why
>
> - **Tariff:** it rose by **5 percentage points**, which is a $5 \div 10 = $ **50% increase** in the rate.
> - **Home share:** $200{,}000 \div 1{,}000{,}000 = 20\%$ and $180{,}000 \div 600{,}000 = 30\%$. That is **up 10 points**, or **50%**.
> - **Home industry size, measured by bikes sold:** $(180{,}000 - 200{,}000) \div 200{,}000 = $ **10% smaller**.
>
> The share rose because total sales fell by 40%, much faster than home-made sales fell. "10 points more of the market" was wrongly turned into "10% bigger". These numbers also do not show *why* sales fell, or whether home makers became any better at making motorbikes.

---

### Retention Anchors

**Decision triggers**

- When you see "of the total", divide the part by the total.
- When you see "rose by" or "fell by", divide the change by the starting value.
- When a rate or share moves, say whether you mean **points** or **percent**.

**Invariants**

- Every percentage has a base, so ask "of what?"
- Shares that cover a whole without overlap add to 100%.
- After a fall, the percentage rise needed to recover is bigger than the percentage fall.

**Error traps**

- **10% to 12% is not a 2% increase.** It is 2 points, and a 20% increase.
- **Down 50% then up 50% is not back to the start.** It leaves you at 75%.
- **A bigger share is not necessarily a bigger amount.** Check what happened to the total.
