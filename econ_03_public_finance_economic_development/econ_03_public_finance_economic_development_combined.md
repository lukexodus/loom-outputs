# Econ 03 - Public Finance & Economic Development

## Syllabus

### Numbers and Market Building Blocks
- Percentages, Points, and Shares
- Reading Formulas Without Fear
- Growth, Interest, and the Value of Later Money
- National Income, Prices, and Currencies
- Stocks, Flows, and the Government's Books
- Who Buys, Who Sells, and at What Price
- Compared to What?

### Who Really Pays? Tax Incidence
- Cases: The Law Picks One Payer, the Market Another
- The Tax Wedge
- Who Can Walk Away? Elasticity
- Deriving the Burden Split
- Short Run, Long Run, and Prices of Assets
- Firms Don't Bear Taxes, People Do
- When the Simple Model Bends
- Your Incidence Call, Unaided

### What a Tax Costs Beyond the Money It Raises
- Bricked-Up Windows
- Why Double the Rate Is More Than Double the Harm
- Marginal, Average, and Progressive
- Revenue: A Rate Times a Moving Base
- Taxes and Transfers Together
- Score a Tax Proposal, Unaided

### Public Goods, Spillovers, and Subsidies
- The Flood Wall Nobody Wants to Fund
- Clubs and Commons
- Spillovers and Corrective Prices
- Subsidies: Who Captures the Money?
- Did the Subsidy Buy Anything New?
- Audit a Subsidy Scheme, Unaided

### Appropriations Politics: How Budgets Get Made
- The Bridge to Nowhere and the Shared Bill
- Reading a Sovereign Budget
- From Proposal to Appropriation
- Deficit Bias, Fiscal Rules, and Hidden Spending
- Diagnose a Budget's Politics, Unaided

### Debt Crises and Debt Dynamics
- Cities in Crisis: New York and Detroit
- Argentina, Greece, and the Japan Puzzle
- The Bathtub That Grows
- Deriving the Debt Dynamics Equation
- Spirals and Surprises
- Stress-Test a Sovereign Budget, Unaided

### Austerity, Default, and Who Bears Adjustment
- Two Consolidations: Canada and Greece
- The Fiscal Multiplier
- When Cutting Raises the Ratio
- Designing an Adjustment
- Who Pays When Government Does Not
- Judge an Adjustment Plan, Unaided

### Divergent Development and Growth Traps
- Similar Start, Different Finish
- Tractors, Skills, and Diminishing Returns
- Moving Workers: Structural Transformation
- Rules, Skills, and State Capacity
- Growth Traps
- Find the Binding Constraint, Unaided

### Industrial Policy and the Full Audit
- Protected Industries, Opposite Fates
- The Case for Intervention, Put to the Test
- Tariffs Are Taxes
- Capture and the Exit Problem
- Audit an Industrial Policy, Unaided
- Capstone: The National Dossier

---

# Numbers and Market Building Blocks

## Percentages, Points, and Shares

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

## Reading Formulas Without Fear

## Reading Formulas Without Fear

### Advance Organizer

**Goal.** You will turn a sentence about money into equations, substitute one into another a line at a time, and test the result with easy numbers.

**Why it matters.** Tax proposals and support schemes often arrive as sentences. Before you can judge one, you need to rebuild exactly what it claims.

**Refresher.**

- With basic arithmetic, 10% of an amount means $0.10$ multiplied by that amount.
- You can rearrange a simple equation: if $0.5x = 40$, divide both sides by $0.5$ to get $x = 80$.

**When the procedure applies.** Use it when a statement says how one amount is built from another. Money here is in pesos (₱), but the method works in any currency.

| New idea | Plain meaning |
| --- | --- |
| **Time-labelled symbol** | A letter standing for a number, with a small low label saying *when*: $P_{\text{last}}$ is pay last year, $P_{\text{this}}$ is pay this year |
| **Substitution** | Replacing a symbol with something equal to it |
| **Plug-in number check** | Trying an easy number to see whether your formula agrees with the sentence |

> [!question] Entry Prediction  
> A notice says, "Pay this year is 10% higher than pay last year." Ana writes $P = P + 0.10P$. Last year's pay was ₱20,000. If she solves her equation for $P$, what will she get, and why?

> [!check]- Answer & Why  
> Subtracting $P$ from both sides gives $0 = 0.10P$, so $P = 0$. Her equation says pay is zero.
>
> The solving was correct, but the writing was wrong. She used one letter for two different numbers: last year's ₱20,000 and this year's ₱22,000. With labels:
>
> $$
> P_{\text{this}} = P_{\text{last}} + 0.10\,P_{\text{last}}
> $$

### Conceptual Why + Worked Example

#### Why the moves work

- **One symbol names one number.** The letter $P$ says *what* is measured (pay). The label says *which* pay. $P_{\text{last}}$ and $P_{\text{this}}$ may be related, but they are not automatically equal.
- **Equal things can be swapped.** If $P_{\text{this}}$ and $1.10\,P_{\text{last}}$ are the same number, you may write either one.
- **A true rule works for every number it covers.** So you can test it with a convenient one, such as 100.

| Words | Symbols |
| --- | --- |
| "is" or "will be" | $=$ |
| "10% higher than last year's pay" | $P_{\text{last}} + 0.10\,P_{\text{last}}$ |
| "20% of this year's pay" | $0.20\,P_{\text{this}}$ |
| "pay minus tax" | $P - T$ |

#### Worked example: a tax proposal

> "This year's pay is 10% higher than last year's. A tax takes 20% of this year's pay. Take-home pay is pay minus tax."

**Question:** What is this year's take-home pay, written using only last year's pay?

**Start concrete.** If last year's pay was ₱20,000, this year's is ₱22,000. The tax is ₱4,400, leaving ₱17,600.

**Picture the links.** Each step below builds one amount from another.

```mermaid
flowchart LR
    A["P_last<br/>last year's pay"] -->|"× 1.10"| B["P_this<br/>this year's pay"]
    B -->|"× 0.20"| C["T_this<br/>tax"]
    B -->|"starting amount"| D["H_this<br/>take-home pay"]
    C -->|"subtracted"| D
```

**Step 1: Name the numbers.** Use $P_{\text{last}}$, $P_{\text{this}}$, $T_{\text{this}}$ (tax) and $H_{\text{this}}$ (take-home pay). Four different quantities get four names.

**Step 2: Write one equation for each sentence.**

$$
\text{(1)}\quad P_{\text{this}} = 1.10\,P_{\text{last}}
$$

$$
\text{(2)}\quad T_{\text{this}} = 0.20\,P_{\text{this}}
$$

$$
\text{(3)}\quad H_{\text{this}} = P_{\text{this}} - T_{\text{this}}
$$

Equation (1) says one whole of last year's pay plus a tenth of it makes $1.10$ of it.

**Step 3: Substitute one line at a time.**

| Line | Why this is allowed |
| --- | --- |
| $H_{\text{this}} = P_{\text{this}} - T_{\text{this}}$ | Start with what you want |
| $H_{\text{this}} = P_{\text{this}} - (0.20\,P_{\text{this}})$ | Equation (2) replaces the tax |
| $H_{\text{this}} = 0.80\,P_{\text{this}}$ | One whole minus $0.20$ leaves $0.80$ |
| $H_{\text{this}} = 0.80\,(1.10\,P_{\text{last}})$ | Equation (1) replaces this year's pay |
| $H_{\text{this}} = 0.88\,P_{\text{last}}$ | Multiply $0.80$ by $1.10$ |

**Step 4: Check from the words.** Let $P_{\text{last}} = 100$. Pay rises to 110, tax takes 22, and 88 remains. The formula also gives 88. ✓

Follow the original sentence when checking. If you only reuse your equations, a translation mistake will slip through.

**Read the result carefully.** Take-home pay this year equals 88% of last year's *pay*. This does not show that take-home pay fell. Last year's take-home pay, $H_{\text{last}}$, is a different number that the sentence never described.

#### Rebuild the formula instead of memorising it

The $0.88$ belongs only to this proposal. Change one detail and rebuild, again with last year's pay at ₱20,000.

| What changes | Reusing $0.88$ | Rebuilding |
| --- | --- | --- |
| Tax becomes 15% | ₱17,600, wrong | $0.85 \times 1.10 = 0.935$, giving ₱18,700 |
| Pay rise becomes 5% | ₱17,600, wrong | $0.80 \times 1.05 = 0.84$, giving ₱16,800 |

What you should remember is the routine: **name, translate, substitute, check**.

### Faded Example

> "This year's pay is 5% higher than last year's. A tax takes 10% of this year's pay. Each worker also gets a fixed cash support of ₱1,000 this year."

Let $M_{\text{this}}$ be the money in hand this year.

> [!question] Fill the missing steps
>
> 1. $P_{\text{this}} = \square\, P_{\text{last}}$
> 2. $T_{\text{this}} = \square\, P_{\text{this}}$
> 3. $M_{\text{this}} = P_{\text{this}} - T_{\text{this}} + 1{,}000$
> 4. $M_{\text{this}} = \square\, P_{\text{this}} + 1{,}000$
> 5. $M_{\text{this}} = \square\,(\square\, P_{\text{last}}) + 1{,}000$
> 6. $M_{\text{this}} = \square\, P_{\text{last}} + 1{,}000$
> 7. Check from the words using $P_{\text{last}} = 1{,}000$.

> [!check]- Answer & Why
>
> 1. $1.05$, because this is one whole plus $0.05$.
> 2. $0.10$, because the tax is a share of *this* year's pay.
> 3. $0.90$, the share left after tax.
> 4. $0.90\,(1.05\,P_{\text{last}})$, by substituting step 1.
> 5. $0.945$.
> 6. Pay is 1,050, tax is 105, and money in hand is $1{,}050 - 105 + 1{,}000 = 1{,}945$. The formula gives $945 + 1{,}000 = 1{,}945$. ✓
>
> The ₱1,000 is not multiplied because the sentence gives it as a fixed amount. It is not raised by the 5% or reduced by the tax.

### Boundary Conditions & Failure Modes

#### A lost bracket

Suppose a tax takes 20% of *the part of pay above ₱10,000*. For pay above that line:

$$
H = P - 0.20\,(P - 10{,}000) = 0.80P + 2{,}000
$$

The minus sign affects everything inside the bracket, so the ₱2,000 is **added**. At $P = 20{,}000$, tax is ₱2,000 and take-home pay is ₱18,000.

#### A rule used outside its range

Put $P = 5{,}000$ into $T = 0.20\,(P - 10{,}000)$ and you get $T = -1{,}000$. The formula now hands the worker money that nobody promised. No pay is above ₱10,000, so tax is zero and $H = P$.

#### One lucky check

Someone claims that a 20% tax on all pay leaves $H = P - 2{,}000$.

| Pay | Claimed take-home | Correct take-home |
| --- | --- | --- |
| ₱10,000 | ₱8,000 | ₱8,000 |
| ₱20,000 | ₱18,000 | ₱16,000 |

Use at least two different numbers. Also test each range separately when a rule changes at some amount.

#### Percent versus percentage points

Let $r$ be the share of pay taken as tax, with $r_{\text{last}} = 0.20$.

- "Up by 5 percentage points" means $r_{\text{this}} = r_{\text{last}} + 0.05 = 0.25$.
- "Up by 5 percent" means $r_{\text{this}} = 1.05\,r_{\text{last}} = 0.21$.

#### A sentence with missing information

"Tax is 20% of pay" may not say which year's pay. State your assumption or ask for the source wording. "Pay is higher this year" gives no amount, so you cannot calculate a number for this year's pay from it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: Unassisted problem  
> This year's pay is 8% higher than last year's. Last year, tax took 10% of last year's pay. This year, tax takes 15% of this year's pay.
>
> 1. Write $H_{\text{last}}$ and $H_{\text{this}}$ using only $P_{\text{last}}$.
> 2. What was the percentage change in take-home pay?
> 3. If this year's take-home pay is ₱18,360, what was last year's pay?
> 4. Check your work with an easy number.

> [!check]- Answer & Why
>
> 1. $H_{\text{last}} = 0.90\,P_{\text{last}}$ and $H_{\text{this}} = 0.85\,(1.08\,P_{\text{last}}) = 0.918\,P_{\text{last}}$.
> 2. $(0.918 - 0.90) / 0.90 = 0.02$, a 2% rise. The pay rise more than made up for the larger tax share.
> 3. $0.918\,P_{\text{last}} = 18{,}360$, so $P_{\text{last}} = 20{,}000$.
> 4. With last year's pay at 1,000, take-home was 900. This year pay is 1,080, tax is 162 and take-home is 918. The change is $18 / 900 = 2\%$. ✓

> [!question] Part B: Transfer, audit a claim  
> A support scheme says: "A workshop has 4 more workers this year than last year. Each worker is paid ₱10,000 a month this year. Monthly support is 15% of this year's total monthly pay."
>
> An officer writes $S_{\text{this}} = 1{,}500\,n_{\text{this}} + 6{,}000$, where $S$ is support and $n$ is the number of workers. Is this right? If not, rebuild it and test it.

> [!check]- Answer & Why  
> It is wrong. Build the links:
>
> $$
> n_{\text{this}} = n_{\text{last}} + 4
> $$
>
>
>
> $$
> S_{\text{this}} = 0.15 \times 10{,}000 \times n_{\text{this}} = 1{,}500\,(n_{\text{last}} + 4)
> $$
>
>
>
> $$
> S_{\text{this}} = 1{,}500\,n_{\text{last}} + 6{,}000
> $$
>
> The officer used $n_{\text{this}}$ where $n_{\text{last}}$ belongs, which counts the 4 new workers twice.
>
> **Check:** If $n_{\text{last}} = 10$, there are now 14 workers. Total pay is ₱140,000 and support is ₱21,000. The rebuilt formula gives ₱21,000, while the officer's gives ₱27,000.

### Retention Anchors

| When you notice... | Do this |
| --- | --- |
| "Last year" and "this year" | Give each quantity its own label |
| "Percent of" | Ask: percent of which amount, in which year? |
| An amount described in an earlier equation | Substitute it, keeping brackets |
| A fixed peso amount | Apply only the operations the sentence applies to it |
| "Above" or "below" some amount | Test each side of that line |
| A finished formula | Check it against the words with at least two numbers |

**Invariant:** each symbol keeps one meaning from the first line to the last.

**Common traps:** dropping year labels, losing brackets, checking only your own equations, and reusing an old answer after the sentence has changed.

## Growth, Interest, and the Value of Later Money

## Growth, Interest, and the Value of Later Money

### Advance Organizer

**Where this sits:** Chapter 0 builds your number tools. This unit adds the tool for comparing **money at different dates**.

**What you bring:**

- **Percentages, Points, and Shares:** a percentage is always a percentage *of some base*, and a move from 5% to 6% is one percentage point.
- **Reading Formulas Without Fear:** a formula is a short recipe that you can substitute numbers into, rearrange and check.

**Problem solved:** Government loans and support for industry often involve money paid or received years from now. A headline total can badly mislead you unless you know *when* the money moves.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. You lend $1,000 at 5\% a year and leave all the earnings in. After 20 years, do you have exactly $2,000, more, or less?
> 2. Is a promise of $1,000 in ten years worth the same as $1,000 in your hand today?

> [!check]- Answer & Why
>
> 1. **More: about $2,653.** Each year's 5% is calculated on a larger amount than the year before.
> 2. **No, provided money can earn something while you wait.** At 5% a year, about $614 today grows into $1,000 in ten years.

### Concrete-to-Abstract Model

#### A loan that grew ninefold

In 2011 the Poway Unified School District in California borrowed $105 million from investors, arranged to pay nothing for 20 years, and agreed to repay about $981 million by 2051. California later set new limits on this kind of borrowing. [voiceofsandiego](https://www.voiceofsandiego.org/2012/08/06/where-borrowing-105-million-will-cost-1-billion-poway-schools/)[voiceofsandiego](https://voiceofsandiego.org/2015/09/21/san-diego-unified-eyes-new-cabs-heartburn-or-heartbreak-not-included/)

How can a loan grow that much? Start with four words:

- **Principal:** the amount first borrowed or lent.
- **Interest:** the extra money charged for borrowing, or earned by lending.
- **Interest rate:** interest for one year, as a percentage of the amount owed at the start of that year.
- **Growth rate:** the percentage change in *anything* over a period, such as a wage or a town's population.

#### Build it one year at a time

Lend $1,000 at 5% a year. Nothing is paid out, so each year's ending amount becomes the next year's starting amount.

| Year | Start | Interest (5% of start) | End |
| --- | --- | --- | --- |
| 1 | $1,000.00 | $50.00 | $1,050.00 |
| 2 | $1,050.00 | $52.50 | $1,102.50 |
| 3 | $1,102.50 | $55.13 | $1,157.63 |

The *rate* stays at 5%, but the *base* grows, so the interest grows too. Earning interest on earlier interest is called **compounding**.

#### Turn the table into a formula

Ending with "the start plus 5% of the start" is the same as multiplying the start by $1.05$. So:

$$
1000 \times 1.05 \times 1.05 \times 1.05 = 1157.625
$$

A small raised number, called an **exponent**, is shorthand for repeated multiplication: $1.05^3$ means $1.05 \times 1.05 \times 1.05$.

Now name the parts:

- $A_0$ is the amount today (year 0).
- $A_t$ is the amount after $t$ years.
- $r$ is the yearly rate written as a decimal, so 5% is $0.05$.

$$
A_t = A_0 \times (1+r)^t
$$

#### Run it backward

Rearrange to find the unknown starting amount:

$$
A_0 = \frac{A_t}{(1+r)^t}
$$

Here $A_0$ is the **present value**: the amount today that would grow into the later amount $A_t$ at rate $r$. Working backward like this is called **discounting**.

```mermaid
flowchart LR
    A0["Today<br/>present value"] -->|"multiply by 1 + r"| A1["After 1 year"]
    A1 -->|"multiply by 1 + r"| A2["After 2 years"]
    A2 -->|"keep multiplying"| AT["After t years<br/>later amount"]
    AT -.->|"backward: divide by 1 + r, t times"| A0
```

**The rule that stays fixed:** with a steady rate, each step forward multiplies by the same number, and each step backward divides by it.

#### The same machine for growth

Suppose a typical yearly wage starts at $10,000 in two imaginary countries. These are made-up figures.

| Yearly wage growth | Multiplier over 30 years | Wage after 30 years |
| --- | --- | --- |
| 2% | about 1.81 | about $18,114 |
| 6% | about 5.74 | about $57,435 |

Small yearly differences can become large gaps. This matters later when you compare industrial histories, although the arithmetic alone does not tell you *why* one country grows faster.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: money now or more money later?

You are offered **$8,000 today** or **$10,000 in 5 years**. Money you set aside can earn 5% a year, and both payments are certain.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pick one date | Compare both offers *today* | Amounts from different dates cannot be compared directly |
| 2. Find the multiplier | $1.05^5 \approx 1.2763$ | Five years means five multiplications |
| 3. Discount the later offer | $10000 / 1.2763 \approx 7835$ | Dividing undoes the five years of growth |
| 4. Compare | $8,000 is greater than about $7,835 | Both are now values for today |
| 5. Check forward | $8000 \times 1.2763 \approx 10210$ | Taking the money now leaves you about $210 ahead in year 5 |

#### Your turn

> [!question] Faded practice  
> Choose between $9,000 today and $12,000 in 3 years. The rate is 10% a year. Fill the blanks.
>
> 1. Yearly multiplier: $1.10$
> 2. Three-year multiplier: ______
> 3. Present value of the later offer: $12000 /$ ______ $=$ ______
> 4. Forward check: $9000 \times$ ______ $=$ ______
> 5. Which offer is worth more, and why?

> [!check]- Answer & Why  
> 2. $1.10^3 = 1.331$, because the growth step happens three times.  
> 3. $12000 / 1.331 \approx 9016$.  
> 4. $9000 \times 1.331 = 11979$.  
> 5. **The later offer**, narrowly. It is worth about $16 more today, or $21 more in year 3. Waiting is not automatically worse: it depends on the amounts, the delay and the rate.

#### Repair 1: "5% for 20 years makes 100%"

This adds $5\%$ twenty times. Adding works only if the interest is taken out each year, so the base stays at the original amount (often called **simple interest**). When interest stays in, you multiply.

| Years at 5% | Adding: total multiplier | Compounding: total multiplier |
| --- | --- | --- |
| 1 | 1.05 | 1.05 |
| 5 | 1.25 | 1.28 |
| 10 | 1.50 | 1.63 |
| 20 | 2.00 | 2.65 |

A multiplier of 2.65 means a total increase of about **165%**, not 100%.

One extra percentage point matters too. Over 40 years, $100 grows to about $704 at 5%, but about $1,029 at 6%.

#### Repair 2: "$1,000 later is the same as $1,000 now"

At 5%, the present value of $1,000 due in ten years is:

$$
\frac{1000}{1.05^{10}} \approx 613.91
$$

Put $613.91 aside today and it grows to about $1,000. Having the full $1,000 today would let you end with about $1,629. The two are equal only if the rate is zero.

#### Back to Poway

The repayment was about 9.3 times the principal. As a simplification, pretend it was all paid at once after 40 years. A rate of 5.7% gives:

$$
105 \times 1.057^{40} \approx 964 \text{ million dollars}
$$

That is close to $981 million, so an ordinary-looking yearly rate can produce an enormous total over a long enough time.

This is **not the actual rate on the loan**. Real payments were spread over the later years. [Inference] Because some came due before year 40, the actual rate would be higher than this simplified figure.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A friend says, "4% a year for 25 years is 100%, so $500 becomes $1,000." The interest stays in the account. Without calculating the final figure, explain whether the true total is higher or lower, and why.

> [!check]- Answer & Why  
> **Higher.** The first year's 4% is calculated on $500, but later years' 4\% is calculated on $500 *plus earlier interest*. Adding $20 a year ignores that growing base. The actual total is about $1,333.

> [!question] Apply it to a new case  
> A government offers a factory a choice of grants (money it does not have to repay): **$2 million today** or **$2.5 million in 5 years**. A news report calls the second "25% more generous."
>
> 1. Judge that claim using a 6% yearly rate.
> 2. Does your ranking hold at 3%?
>
> Useful values: $1.06^5 \approx 1.338$ and $1.03^5 \approx 1.159$.

> [!check]- Answer & Why
>
> 1. $2.5 / 1.338 \approx 1.87$ million dollars today. This is **less** than $2 million. The "25% more" compares amounts paid at different dates.
> 2. $2.5 / 1.159 \approx 2.16$ million dollars today. Now the later grant is **worth more**. A lower rate means less growth to undo, so later money keeps more of its value today. Any present value claim should state its rate.

### Retention Anchors

**Core primitives**

- A **rate** is a percentage per period, applied to a stated base.
- **Compounding:** $A_t = A_0 (1+r)^t$
- **Present value:** $A_0 = A_t / (1+r)^t$

**Causal edges**

- Earnings stay in → the base grows → the same rate produces more money each year.
- Higher rate or longer time (with a positive rate) → larger future amount.
- Higher rate or longer delay (with a positive rate) → smaller present value of a fixed later payment.

**Boundary conditions**

- The short formula needs the **same rate every period**. If rates differ, multiply one year at a time. Up 10% then down 10% gives $1.10 \times 0.90 = 0.99$, which is 1% below the start.
- Match the rate to the period: a yearly rate goes with a count of years.
- These examples assume promised payments actually arrive.
- These calculations count money, not what that money can buy.
- Several payments on different dates must each be discounted separately and then added.

## National Income, Prices, and Currencies

## National Income, Prices, and Currencies

### Advance Organizer

A government says, "Our economy grew 20% this year, and our debt is under control." Before you can judge that, you need to know three things:

1. What "the economy" measures.
2. How much of the 20% is only higher prices.
3. Which currency the debt is owed in.

**A real case to hold on to.** From 1991, Argentina pegged its peso to the US dollar. A **peg** is an exchange rate that a government promises to hold fixed. Argentina's government debt was mainly owed in dollars. The country gave up the peg in January 2002, and within weeks one dollar cost more than 3 pesos instead of 1. What that does to a debt is something you will be able to work out yourself. [Learning from Argentina's Crisis +3](https://www.frbsf.org/economic-research/publications/economic-letter/2002/october/learning-from-argentina-crisis)

**Two refreshers.** A percentage change is measured against the starting value. Growth rates that act together multiply as growth factors, such as $1.10 \times 1.20$.

> [!question] Entry Prediction  
> In an invented country whose money is the **crown**, the only product is bread.
>
> - Last year the bread was worth 1,000 crowns, at 10 crowns a loaf.
> - This year it is worth 1,320 crowns, at 12 crowns a loaf.
>
> (a) By what percentage did the *number of loaves* grow?  
> (b) The government owes 2 billion US dollars. The price of one dollar moves from 50 to 75 crowns. It borrows nothing new. What happens to the debt counted in crowns?

> [!check]- Answer & Why  
> (a) **10%**, not 32%. Loaves went from $1000/10 = 100$ to $1320/12 = 110$. The rest of the money growth came from the higher price.
>
> (b) It rises from **100 billion to 150 billion crowns**. The government owes the same dollars, but each one now costs more crowns.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: What a country produces is also what it earns

A farmer grows wheat and sells it to a baker for 40 crowns. The baker turns it into bread and sells the bread to families for 100 crowns. Assume the farmer buys nothing from anyone else.

| Producer | Sales | Bought from others | Value added | Who receives the value added |
| --- | --- | --- | --- | --- |
| Farmer | 40 | 0 | 40 | workers 30, owner 10 |
| Baker | 100 | 40 | 60 | workers 35, owner 25 |
| **Total** | 140 | 40 | **100** | **100** |

**Value added** means what a producer sells minus what it bought from other producers.

Adding all sales gives 140, which counts the wheat twice: once as wheat and again inside the bread. Three routes give the correct figure:

- the **final** product, meaning the one not used up to make something else (bread, 100)
- the sum of value added ($40 + 60 = 100$)
- the sum of incomes ($30 + 10 + 35 + 25 = 100$)

**Gross domestic product (GDP)** is the value of all final goods and services produced inside a country during a period, usually a year. It measures total output and, seen from the other side, total income.

#### Step 2: Splitting money growth into prices and quantities

A **nominal** value is counted in the prices of its own time. A **real** value removes the effect of price changes. A general rise in prices is called **inflation**.

Return to the bread. The value is price times number of loaves, so it can be drawn as the area of a rectangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" width="100%" role="img" aria-label="Rectangle areas splitting money growth into a price part, a quantity part and an overlap">  
<title>Money growth as areas (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="340" fill="`#ffffff`" />  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Money growth as areas (svg_diagram)</text>  
<rect x="70" y="80" width="360" height="200" fill="`#dbe4f0`" stroke="`#333333`" />  
<rect x="70" y="40" width="360" height="40" fill="`#f6c99f`" stroke="`#333333`" />  
<rect x="430" y="80" width="36" height="200" fill="`#bfe3c0`" stroke="`#333333`" />  
<rect x="430" y="40" width="36" height="40" fill="`#e3c8ee`" stroke="`#333333`" />  
<text x="250" y="185" text-anchor="middle" font-size="14" fill="`#111111`">last year: 100 × 10 = 1,000</text>  
<text x="250" y="65" text-anchor="middle" font-size="13" fill="`#111111`">higher price on old loaves: +200</text>  
<text x="448" y="185" text-anchor="middle" font-size="12" fill="`#111111`">+100</text>  
<text x="448" y="65" text-anchor="middle" font-size="12" fill="`#111111`">+20</text>  
<text x="60" y="84" text-anchor="end" font-size="12" fill="`#111111`">10</text>  
<text x="60" y="44" text-anchor="end" font-size="12" fill="`#111111`">12</text>  
<text x="430" y="296" text-anchor="middle" font-size="12" fill="`#111111`">100</text>  
<text x="468" y="296" text-anchor="middle" font-size="12" fill="`#111111`">110</text>  
<text x="260" y="322" text-anchor="middle" font-size="13" fill="`#111111`">number of loaves</text>  
<text x="24" y="170" text-anchor="middle" font-size="13" fill="`#111111`" transform="rotate(-90 24 170)">price per loaf (crowns)</text>  
</svg>

The extra 320 crowns has three pieces: 200 from price alone, 100 from quantity alone, and 20 from the higher price applying to the extra loaves. That last corner is why $32\% \neq 20\% + 10\%$.

#### Step 3: The rule, derived

Label price $P$ and quantity $Q$, with 0 for last year and 1 for this year. Divide this year's money value by last year's:

$$
\frac{P_1 Q_1}{P_0 Q_0} = \frac{P_1}{P_0} \times \frac{Q_1}{Q_0}
$$

Call money growth $n$, inflation $p$ and real growth $g$:

$$
1+n = (1+p)(1+g) \qquad\Rightarrow\qquad g = \frac{1+n}{1+p} - 1
$$

Check with the bread: $1.32 / 1.20 - 1 = 0.10$.

The shortcut $g \approx n - p$ works when both rates are small. It drifts when they are large: here it gives 12% instead of 10%.

#### Worked example: two products

With many products you cannot add loaves to haircuts. Instead, value **this year's quantities at last year's prices**. The result is **real GDP**.

|  | Last year: quantity × price | This year: quantity × price | This year at last year's prices |
| --- | --- | --- | --- |
| Bread | 100 × 10 = 1,000 | 110 × 12 = 1,320 | 110 × 10 = 1,100 |
| Haircuts | 20 × 50 = 1,000 | 18 × 60 = 1,080 | 18 × 50 = 900 |
| **GDP** | **2,000** | **2,400** (nominal) | **2,000** (real) |

1. Money growth is $2400/2000 - 1 = 20\%$. This mixes prices and quantities.
2. Real growth is $2000/2000 - 1 = 0\%$. Prices are held fixed, so only quantity changes can show up.
3. Inflation is $2400/2000 - 1 = 20\%$. This compares the *same* quantities at new and old prices.
4. The check is $1.20 \times 1.00 = 1.20$.

More bread and fewer haircuts added up to no overall growth.

> [!question] Faded example: your turn  
> Rice goes from 200 sacks at 5 crowns to 240 sacks at 6. Bus rides go from 100 at 10 crowns to 90 at 12. Nominal GDP goes from 2,000 to 2,520. Find real GDP this year, real growth and inflation.

> [!check]- Answer & Why
>
> - Real GDP is $240 \times 5 + 90 \times 10 = 2100$, using old prices so that price changes cannot count as growth.
> - Real growth is $2100/2000 - 1 = 5\%$.
> - Inflation is $2520/2100 - 1 = 20\%$.
> - The check is $1.05 \times 1.20 = 1.26$, which matches money growth of 26%.

#### Step 4: Exchange rates and foreign debt

An **exchange rate** is the price of one currency in another. Here it is quoted as *crowns per dollar*. If it rises from 50 to 75, the crown is **weaker**, because you need more crowns to buy the same dollar.

| Government owes | At 50 per dollar | At 75 per dollar |
| --- | --- | --- |
| $2 billion | 100 billion crowns | **150 billion crowns** |
| 100 billion crowns | 100 billion crowns | 100 billion crowns |
| Yearly interest of 5% on the $2 billion | 5 billion crowns | **7.5 billion crowns** |

The rule for a foreign-currency debt is:

$$
\text{debt in home money} = \text{exchange rate} \times \text{debt in foreign money}
$$

**Watch the percentages.** The dollar became 50% more expensive. The crown did *not* lose 50%. One crown used to buy $1/50 = 0.020$ dollars and now buys $1/75 \approx 0.0133$, a loss of 33.3%.

**Compare the debt with income.** Suppose GDP is 400 billion crowns and the dollar debt is the only debt.

| Situation | Debt ÷ GDP |
| --- | --- |
| Before | 100 / 400 = 25% |
| Crown weakens, nominal GDP unchanged | 150 / 400 = 37.5% |
| Crown weakens, nominal GDP rises 10% | 150 / 440 ≈ 34.1% |

This ratio compares two sizes. The debt is not a slice taken out of GDP.

> [!question] Faded example: your turn  
> A government owes $3 billion. The rate moves from 40 to 50 crowns per dollar. Find the crown debt before and after, its percentage change, and how much value the crown lost.

> [!check]- Answer & Why  
> The debt goes from 120 to 150 billion crowns, up **25%**, the same rise as the price of the dollar. The crown's value goes from $1/40 = 0.025$ to $1/50 = 0.020$ dollars, down **20%**. The two percentages differ because they start from different bases.

### First-Principles Mechanism & Misconceptions

**Why output equals income.** Each crown a buyer pays is received by someone: a worker, an owner, a lender, a landlord, or the government if part of the price is a tax. When every receiver is counted once, the two totals match.

**Why a weak currency bites.** A government mostly collects taxes in its own money. A dollar debt has to be paid in dollars, so it must buy them at whatever the rate is now.

```mermaid
flowchart TD
    A["Crown weakens"] --> B["Each dollar costs more crowns"]
    B --> C["Dollar debt and interest grow in crowns"]
    B --> D["Imports, goods bought from abroad, tend to cost more"]
    D --> E["Inflation tends to rise"]
    E --> F["Nominal GDP can rise with no extra output"]
    C --> G["Debt compared with GDP"]
    F --> G
```

**Where the simple model stops:**

- A government or country that reliably earns dollars, for example by selling exports (goods sold abroad), is better protected.
- GDP leaves out unpaid work such as caring for your own children.
- New products and changes in quality make inflation hard to measure. Statistics offices also update the comparison prices often, instead of keeping one old year's prices for long.

> [!question] Predict: misconception 1  
> "GDP is 400 billion crowns, so the government has plenty of money to cover a 150 billion debt." True or false?

> [!check]- Answer & Why  
> **False.** *Refute:* GDP is the income of everyone producing in the country, mostly families and businesses. It is not a government bank account. *Repair:* if the government collects 15% of GDP in taxes, it receives 60 billion a year, and that must also pay for schools, roads and salaries. The debt is 2.5 times its yearly tax money. GDP tells you the size of the pool that taxes come from, not what the government holds.

> [!question] Predict: misconception 2  
> "Money GDP rose 20%, so people have 20% more goods and services." What would you need to check?

> [!check]- Answer & Why  
> **Check inflation.** *Refute:* in the bread and haircuts example, money GDP rose 20% and real GDP did not rise at all. *Repair:* divide the money growth factor by the price growth factor before saying anything about quantities.

### Contrasting Cases

| Case | Nominal change | Price change | What really happened |
| --- | --- | --- | --- |
| A. Big headline | +50% | +50% | $1.50/1.50 - 1 = 0\%$: no real growth |
| B. Dull headline | +2% | −3% (prices fell) | $1.02/0.97 - 1 \approx 5.2\%$: strong real growth |
| C. **Non-example:** an old house is resold | money changes hands | not relevant | The house is not new output. Only new services, such as the agent's work, count. |

For debt, compare two governments facing the same fall in their currency. One that owes dollars sees the debt jump when counted in home money. One that owes its own currency sees **no direct jump**, although it can still face other trouble, such as higher interest on new borrowing.

**Back to Argentina.** Government debt compared with GDP was close to 65% in 2001 and an estimated 119% by June 2002. For 2002, the IMF (International Monetary Fund, an international lender to governments) estimated that real GDP fell 11%, while consumer prices rose about 42% by year's end. [frbsf](https://www.frbsf.org/economic-research/publications/economic-letter/2002/october/learning-from-argentina-crisis)[imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)

Read this carefully. The two debt ratios come from different reports and may not be measured identically. The weaker peso was a major force, but falling output and other borrowing can also move the ratio, so do not assign the whole jump to the exchange rate.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain (i) why adding up all sales overstates GDP and (ii) why real growth is not exactly money growth minus inflation.

> [!check]- Answer & Why  
> (i) Goods used to make other goods are counted again inside the final product. Counting only final goods, or only value added, removes the repeat.
>
> (ii) Money value is price times quantity, so the growth factors **multiply**. Subtraction ignores the overlap, where higher prices apply to the extra quantity.

> [!question] 2. Discrimination  
> Which of these raises this year's real GDP?  
> (a) All prices double and quantities stay the same.  
> (b) Bakeries bake and sell more bread.  
> (c) A neighbour sells you a used bicycle.  
> (d) The government borrows dollars from abroad.

> [!check]- Answer & Why  
> **Only (b).** It is more current production. (a) changes only nominal value. (c) moves an item produced earlier. (d) moves money and creates a debt, but the loan itself produces nothing.

> [!question] 3. Novel transfer  
> A government in another country, whose money is the mark, owes $4 billion plus 90 billion marks. The rate moves from 20 to 30 marks per dollar. Nominal GDP moves from 500 to 600 billion marks, and inflation is 25%. It borrows nothing new.  
> Find the debt before and after, debt ÷ GDP before and after, and real growth. An official says, "The ratio barely moved, so all is well." Judge that claim.

> [!check]- Answer & Why
>
> - Debt before: $4 \times 20 + 90 = 170$ billion marks.
> - Debt after: $4 \times 30 + 90 = 210$ billion marks, up about 23.5%. Only the dollar part was revalued.
> - Ratio: $170/500 = 34\%$ before and $210/600 = 35\%$ after.
> - Real growth: $1.20/1.25 - 1 = -4\%$.
>
> **The claim is too comfortable.** The economy produced less. Higher prices enlarged nominal GDP and offset most of the debt increase in the ratio. A steady ratio does not show that output is healthy or that the dollar risk has gone.

> [!question] 4. Spiral link: growth, interest and later money  
> You lend 100 crowns for one year at 8% interest. Prices rise 10%. Are you able to buy more or less than before, and by what percentage?

> [!check]- Answer & Why  
> **About 1.8% less.** You get 108 crowns back, but the growth factor of what you can buy is $1.08/1.10 \approx 0.982$. An interest rate is nominal too, so inflation has to be divided out. When you judge the value of later money, ask what it will buy, not only how many crowns arrive.

### Retention Anchors

**Primitives**

- GDP: the value of final output produced in a country in a period, equal to the income it generates.
- Nominal uses the prices of the time. Real holds prices fixed.
- Exchange rate: the price of one currency in another. Always check which way it is quoted.

**Causal edges**

- Money growth factor = price factor × real growth factor.
- Weaker home currency → foreign debt and its interest cost more home money.
- Higher prices → nominal GDP can rise, which can soften or hide a rise in debt compared with GDP.

**Refuted**

- ✗ "GDP is the government's money." It is the whole country's production and income.
- ✗ "A bigger money figure means more goods." Divide out inflation first.
- ✗ "No new borrowing means the debt cannot grow." A foreign-currency debt can grow in home money through the exchange rate alone.

## Stocks, Flows, and the Government's Books

## Stocks, Flows, and the Government's Books

**Two refreshers.** A formula is a short sentence in symbols, and a label like $D_t$ means "D in year $t$" (ch00.it02). Peso amounts from different years are *nominal*, meaning not adjusted for price changes, unless stated otherwise (ch00.it04).

### Advance Organizer

"Deficit cut!" and "Debt hits record high!" can both be true about the same government in the same year. This unit shows why.

A government's **books** are its records of money coming in, going out, and still owed. You need to read them before you can judge whether a budget can keep going. You already know how to measure an economy's total income (GDP). Now you will track one player inside it, the government.

> [!question] Entry Prediction  
> The city of San Isidro (made up for this example) owes **₱100 million** on 1 January of Year 1.
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Money collected | ₱80M | ₱90M |
| Money paid out | ₱100M | ₱100M |
>
> The mayor announces, "We cut our shortfall in half!" What does the city owe at the end of Year 2?
>
> **A)** ₱50M **B)** ₱60M **C)** ₱110M **D)** ₱130M

> [!check]- Answer & Why  
> **D) ₱130M.** Year 1 falls short by ₱20M, so the city owes ₱120M. Year 2 falls short by another ₱10M, so it owes ₱130M.
>
> - **A** cuts the debt in half, but what was halved is the yearly shortfall.
> - **B** subtracts both shortfalls from the debt. A shortfall adds to what is owed.
> - **C** forgets that Year 1's borrowing is still owed in Year 2.

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: the city's cash

Five words do all the work here.

- **Revenue** is money the government receives and does *not* have to pay back, such as taxes and fees.
- **Spending** is money it pays out for things like salaries, roads, aid, and **interest** (the charge for borrowing).
- A **deficit** is spending minus revenue over a period, when spending is larger.
- A **surplus** is the reverse: revenue is larger than spending.
- **Debt** is the total amount still owed on a particular date.

Borrowed money is **not revenue**, because it must be paid back. Repaying the borrowed amount is **not spending** in these books. Borrowing and repaying change the debt directly. The *interest* on a loan does count as spending.

#### 2. Representational: the same story in pictures

| (₱ millions) | Year 1 | Year 2 |
| --- | --- | --- |
| Debt on 1 January | 100 | 120 |
| Spending | 100 | 100 |
| Revenue | 80 | 90 |
| Deficit | 20 | 10 |
| **Debt on 31 December** | **120** | **130** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" role="img" aria-label="Debt rises from 100 to 120 to 130 while the yearly deficit falls from 20 to 10">  
<title>Debt keeps rising while the deficit halves (svg_diagram)</title>  
<text x="300" y="22" text-anchor="middle" font-size="15" fill="currentColor">Debt keeps rising while the deficit halves (svg_diagram)</text>  
<line x1="40" y1="250" x2="560" y2="250" stroke="currentColor" stroke-width="1" />  
<rect x="80" y="100" width="90" height="150" fill="`#4a78b5`" />  
<rect x="255" y="100" width="90" height="150" fill="`#4a78b5`" />  
<rect x="255" y="70" width="90" height="30" fill="`#e08a2e`" />  
<rect x="430" y="70" width="90" height="180" fill="`#4a78b5`" />  
<rect x="430" y="55" width="90" height="15" fill="`#e08a2e`" />  
<text x="125" y="92" text-anchor="middle" font-size="14" fill="currentColor">100</text>  
<text x="300" y="62" text-anchor="middle" font-size="14" fill="currentColor">120</text>  
<text x="475" y="47" text-anchor="middle" font-size="14" fill="currentColor">130</text>  
<text x="352" y="90" font-size="13" fill="currentColor">+20 deficit</text>  
<text x="527" y="67" font-size="13" fill="currentColor">+10</text>  
<text x="125" y="270" text-anchor="middle" font-size="13" fill="currentColor">Start of Year 1</text>  
<text x="300" y="270" text-anchor="middle" font-size="13" fill="currentColor">End of Year 1</text>  
<text x="475" y="270" text-anchor="middle" font-size="13" fill="currentColor">End of Year 2</text>  
<text x="300" y="292" text-anchor="middle" font-size="12" fill="currentColor">₱ millions. Orange = what that year added.</text>  
</svg>

The orange piece gets smaller, but the whole bar still gets taller.

#### 3. The key distinction: stock vs. flow

- A **flow** is measured *over a stretch of time*: pesos **per year** or per month.
- A **stock** is measured *at one instant*: pesos **as of a date**.

A quick test is to freeze the clock. If the quantity is still there to count, it is a stock.

| Flow (per period) | Stock (at a date) |
| --- | --- |
| Revenue, spending | Debt |
| Deficit, surplus | Cash in the treasury |
| Water pouring from a tap | Water in a tank |

```mermaid
flowchart LR
    S["FLOW: spending this year<br/>(includes interest)"] --> G["FLOW: deficit or surplus<br/>spending minus revenue"]
    R["FLOW: revenue this year"] --> G
    G -->|"deficit fills it"| D[("STOCK: debt owed<br/>on a date")]
    G -->|"surplus can drain it"| D
    D -->|"more debt, more interest"| S
```

#### 4. Abstract: the invariant rule

Let $D_t$ be debt at the end of year $t$, $S_t$ spending during that year, and $R_t$ revenue during that year. In **simple books**, where nothing else touches the debt:

$$
D_t = D_{t-1} + (S_t - R_t)
$$

Rearranged, it says that the change in the stock equals the flow:

$$
D_t - D_{t-1} = S_t - R_t
$$

Plug-in check for Year 2: $130 = 120 + (100 - 90)$.

### Complete Worked Example: letting interest in

San Isidro pays **5% interest** on whatever it owed on 1 January. To keep the arithmetic simple, money borrowed during a year starts costing interest the next year.

| Step (₱ millions) | Year 1 | Year 2 | Why this step |
| --- | --- | --- | --- |
| Debt on 1 January | 100 | 120 | Last year's ending stock carries over |
| Interest at 5% | 5 | 6 | The stock sets the interest bill |
| Other spending | 95 | 94 | Salaries, roads, services |
| Total spending | 100 | 100 | Interest is spending too |
| Revenue | 80 | 90 | Only money not owed back |
| Deficit | 20 | 10 | Spending minus revenue |
| Debt on 31 December | 120 | 130 | Old stock plus this year's gap |

Notice the loop. The city trimmed other spending by ₱1M, but its interest bill grew by ₱1M, so total spending did not move. All of the deficit's improvement came from higher revenue.

### Faded Examples

> [!question] Faded Step 1: Year 3  
> The city starts with ₱130M owed. Other spending is ₱93.5M and revenue is ₱100M. Find the interest, the deficit, and the ending debt.

> [!check]- Answer & Why  
> Interest is $0.05 \times 130 = 6.5$. Total spending is $93.5 + 6.5 = 100$. The deficit is $100 - 100 = 0$, so debt stays at **₱130M**.
>
> A zero deficit (a **balanced budget**) stops the debt from growing. It repays nothing.

> [!question] Faded Step 2: Year 4  
> Year 4 is the same as Year 3, except that revenue is ₱110M. What happens?

> [!check]- Answer & Why  
> Spending is still ₱100M, so there is a surplus of ₱10M. If the city uses it to repay lenders, debt falls to $130 - 10 =$ **₱120M**.
>
> In simple books, only a surplus brings the debt down. If the city kept the ₱10M as cash, it would still owe ₱130M.

### First-Principles Mechanism & Misconceptions

**Why does this work?** A bill has to be paid from somewhere. If this year's revenue is not enough, the government uses cash saved earlier or borrows. In simple books it borrows, and that promise to repay stays on record until something removes it. A flow starts again from zero each year, while a stock carries the past forward.

#### Misconception 1: "Halving the deficit halves the debt"

> [!question] Predict  
> A country owes ₱500 billion. Its yearly deficit falls from ₱60 billion to ₱30 billion. What does it owe after the year with the smaller deficit?

> [!check]- Answer, Refutation & Repair  
> **₱530 billion.**
>
> **Refute:** ₱250 billion would require repaying ₱280 billion of the ₱530 billion that would otherwise be owed. A smaller deficit repays nothing.
>
> **Repair:** The deficit is the *speed* at which debt rises. Halving it slows the rise but does not reverse it.
>
> Picture a tank with the tap turned down halfway: the water still rises. The picture breaks in one place. A fuller tank does not open its own tap, but more debt raises the interest bill, which can widen later deficits.

**A real case: the Philippine national government.**

- The deficit shrank 6.32% in 2023, to ₱1.51 trillion from ₱1.61 trillion. Yet debt ended 2023 at a then-record ₱14.62 trillion, ₱1.2 trillion higher than a year before. [pressreader](https://www.pressreader.com/philippines/the-philippine-star/20240301/281870123386074)[pressreader](https://www.pressreader.com/philippines/business-world/20240201/281483576268686)
- In 2025, the deficit widened to ₱1.58 trillion from ₱1.51 trillion in 2024. [bworldonline](https://www.bworldonline.com/?p=734009)
- Debt at the end of 2025 was up ₱1.66 trillion from ₱16.05 trillion a year earlier. [gmanetwork](https://www.gmanetwork.com/news/money/economy/975224/ph-ends-2025-with-record-17-71-trillion-debt/story)

| ₱ trillion (nominal) | Deficit during year (flow) | Debt on 31 Dec (stock) | Change in debt |
| --- | --- | --- | --- |
| 2022 | 1.61 | 13.42 | (not shown) |
| 2023 | 1.51 | 14.62 | +1.20 |
| 2024 | 1.51 | 16.05 | +1.43 |
| 2025 | 1.58 | 17.71 | +1.66 |

Look closely: the last column never exactly matches the deficit. Real books are not simple books.

#### Boundary conditions: what else moves debt

The fuller rule is:

$$
\text{debt at end} = \text{debt at start} + \text{deficit} + \text{other changes}
$$

A surplus counts as a negative deficit, and "other changes" can be positive or negative.

| Other change | Effect on debt | Example |
| --- | --- | --- |
| Borrow extra and hold the cash | Up | Borrowing ahead of next year's bills |
| Use saved cash to cover a gap | Rises by less than the deficit | No new loan needed for that part |
| Exchange rate moves | Up or down | US$100M owed at ₱55 per dollar, then ₱58, adds ₱300M |
| Lenders cancel part of the debt | Down | Greece, below |

#### Misconception 2: "Deficit and debt mean the same thing"

> [!question] Predict  
> A finance minister says, "Our deficit is now zero, so the country is free of debt." Is that right?

> [!check]- Answer, Refutation & Repair  
> **No.**
>
> **Refute:** San Isidro had a zero deficit in Year 3 and still owed ₱130M.
>
> **Repair:** Ask two separate questions. "How big was this year's gap?" asks about the deficit, a flow. "How much is owed today?" asks about the debt, a stock. A country can have a small deficit with a huge debt, or a large deficit with a small debt.

### Contrasting Cases

| Case | Gap during the year | Debt | Lesson |
| --- | --- | --- | --- |
| Philippines, 2023 | Deficit, smaller than before | Rose | A shrinking deficit still adds |
| San Isidro, Year 4 | Surplus, used to repay | Fell | Repaying lowers the stock |
| Greece, 2012 | Still a deficit | Fell | Lenders wrote off part |
| **Non-example:** new ₱20M loan repays an old ₱20M loan | No effect on the gap | Unchanged | Swapping loans is neither revenue nor spending |

**Greece in numbers.** In a severe debt crisis, the government's debt fell from €355 billion in 2011 to €303 billion the next year after losses were imposed on lenders. The write-off reduced the debt by about €106 billion. Debt fell by much less than that, about €52 billion, so other items must have added roughly €54 billion back. [greekreporter](https://greekreporter.com/?p=80937)[iemed](https://www.iemed.org/?p=30110)

#### A further trap: the size of the debt vs. its weight

**Debt-to-GDP** is debt as a share of one year's GDP. It compares what is owed with the size of the economy.

- In the Philippines, this ratio improved to 60.2% in 2023 from 60.9%, even though the peso debt rose. [gmanetwork](https://www.gmanetwork.com/news/money/economy/895993/philippines-ended-2023-with-p14-62-t-debt-treasury/story/)
- In 2025, the *deficit* as a share of GDP improved to 5.63% from 5.70%, but the *debt* share rose to 63.2% from 60.7%. [business.inquirer.net](https://business.inquirer.net/577136/2025-budget-deficit-exceeds-target-at-p1-58t)[bworldonline](https://www.bworldonline.com/?p=728276)

> [!question] Predict  
> "Austerity" means cutting spending or raising taxes to shrink a deficit. Does a smaller deficit guarantee a lower debt-to-GDP ratio?

> [!check]- Answer & Why  
> **No.** A smaller deficit still raises the top of the fraction, and the bottom can move too.
>
> Made-up numbers: debt of 150 on GDP of 100 is 150%. A reduced deficit of 6 makes debt 156. If GDP shrinks to 96, the ratio is $156 / 96 = 162.5\%$.
>
> In Greece's crisis, the ratio kept climbing even though the deficit had been cut substantially, as GDP declined. How much spending cuts *themselves* move GDP is a separate question that this arithmetic cannot settle. [iemed](https://www.iemed.org/?p=30110)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two sentences and without looking back, explain why a shrinking deficit still adds to debt.

> [!check]- Answer & Why  
> Any deficit, however small, means spending exceeded revenue, and in simple books the difference is borrowed. That borrowing is added to everything already owed, so debt falls only if something removes some of it.
>
> A good answer separates the *size of this year's addition* from the *total*.

> [!question] 2. Discrimination  
> Label each as a stock or a flow: (a) taxes collected in 2025, (b) amount owed on 30 June, (c) interest paid this year, (d) cash in the treasury tonight. Then say whether a new loan is revenue.

> [!check]- Answer & Why  
> (a) Flow. (b) Stock. (c) Flow. (d) Stock. The test is whether it is measured over a period or at an instant.
>
> A new loan is **not revenue**, because it must be repaid. Counting it as revenue would make deficits seem to vanish simply by borrowing.

> [!question] 3. Novel transfer  
> A province owes ₱800M. In Year 1 it collects ₱400M and spends ₱460M. In Year 2 it collects ₱440M and spends ₱470M. Also in Year 2, the peso cost of each dollar rises by ₱2, and the province owes US$2M (already counted in its debt). Nothing else changes. A headline says, "Province halves deficit." What does it owe now?

> [!check]- Answer & Why
>
> - Year 1: deficit ₱60M, so debt is ₱860M.
> - Year 2: deficit ₱30M, so debt is ₱890M.
> - Exchange rate: $2\text{M} \times 2 = 4\text{M}$ pesos more, so debt is **₱894M**.
>
> The headline is true about the flow. The stock still rose by ₱94M, ₱4M of it with no spending at all.

> [!question] 4. Spiral link (ch00.it02: rearranging a formula)  
> In simple books, a town owes ₱250M and plans to spend ₱90M this year. What revenue does it need to end the year owing ₱240M?

> [!check]- Answer & Why  
> Solve $D_t = D_{t-1} + S_t - R_t$ for revenue:
>
> $$
> R_t = D_{t-1} + S_t - D_t = 250 + 90 - 240 = 100
> $$
>
> It needs **₱100M**. Check: a ₱10M surplus lowers ₱250M to ₱240M. Revenue must exceed spending because the goal is to shrink the stock.

### Retention Anchors

**Primitives**

- **Flow:** measured over a period (revenue, spending, deficit, surplus).
- **Stock:** measured at a date (debt, cash).
- **Deficit:** spending minus revenue. **Debt:** total still owed.

**Causal edges**

- Deficit → adds to debt
- Surplus used to repay → lowers debt
- More debt → more interest spending, other things unchanged
- Exchange rates, cash holdings, and write-offs → can move debt apart from the deficit

**Refuted**

- ✗ Half the deficit means half the debt. ✓ It means debt grows more slowly (in simple books, half as much is added).
- ✗ Deficit and debt are the same. ✓ One is a flow and the other a stock.
- ✗ A smaller deficit guarantees a lighter debt. ✓ Weight also depends on GDP.

**Next (ch00.it06):** who buys, who sells, and at what price, in numbers.

## Who Buys, Who Sells, and at What Price

## Who Buys, Who Sells, and at What Price

### Advance Organizer

**Where this sits:** Chapter 0, the building blocks. Later units put taxes and subsidies into markets, and this unit builds the market they go into.

**What you need:** adding, subtracting and comparing numbers, plus your everyday experience that some prices are too high for you to buy.

**Problem solved:** you have a list of possible buyers and a list of possible sellers. Who ends up trading, and at what price?

> [!question] Entry Prediction  
> At a town market, five people might each buy **one** basket of mangoes. Five sellers each have **one** basket. The baskets are identical.
>
| Buyer | Most they will pay | Seller | Least they will accept |
| --- | --- | --- | --- |
| Ben | ₱90 | Rey | ₱60 |
| Ella | ₱40 | Tess | ₱95 |
| Ana | ₱100 | Pia | ₱30 |
| Dan | ₱55 | Sol | ₱75 |
| Cora | ₱80 | Quin | ₱45 |
>
> Commit to three answers: How many baskets get sold? At roughly what price? If Tess announces ₱120, will she get it?

> [!check]- Answer & Why  
> **Three baskets**, at a price from **₱60 to ₱74** (in whole pesos). **Tess does not get ₱120.**
>
> A sale needs a buyer and a seller who both agree. Only in that price range do the number of willing buyers and willing sellers match. No buyer on the list will pay more than ₱100, so Tess can *ask* ₱120 but cannot *collect* it.

### Concrete-to-Abstract Model

#### Step 1: Each person has a limit

- A buyer's **willingness to pay** is the highest price at which that buyer still buys. Ana buys at ₱100 or less.
- A seller's **cost** is what it takes to supply the unit, such as picking and hauling, spent only if the sale happens. It is the lowest price the seller accepts. Pia sells at ₱30 or more.

So a trade can satisfy both people only if

$$
\text{seller's cost} \le \text{price} \le \text{buyer's willingness to pay}
$$

In this unit, someone facing a price exactly equal to their limit still agrees to trade.

#### Step 2: Try a price and count

Call out a price. Count the buyers whose limit reaches it, and the sellers whose cost it covers. Each trade needs one of each, so **the number of trades is the smaller count**.

| Price | Willing buyers | Willing sellers | Trades |
| --- | --- | --- | --- |
| ₱35 | 5 | 1 | 1 |
| ₱50 | 4 | 2 | 2 |
| **₱65** | **3** | **3** | **3** |
| ₱85 | 2 | 4 | 2 |
| ₱100 | 1 | 5 | 1 |

A **market-clearing price** is a price at which the number of units buyers want to buy equals the number sellers want to sell. ₱65 is one.

#### Step 3: Why prices tend to move there

At ₱85, four sellers want to sell but only two buyers want to buy. Two sellers will be left holding mangoes, so a left-out seller has a reason to ask less.

At ₱50, four buyers chase two baskets. A left-out buyer who can pay more has a reason to offer more.

```mermaid
flowchart TD
    A["Buyers' limits"] --> C["Try a price"]
    B["Sellers' costs"] --> C
    C --> D{"Compare the two counts"}
    D -- "More willing buyers" --> E["Left-out buyers offer more"]
    D -- "More willing sellers" --> F["Left-out sellers ask less"]
    E --> C
    F --> C
    D -- "Counts equal" --> G["Market-clearing price"]
```

This is a tendency that depends on people being able to see offers and switch between them. In experiments published by economist Vernon Smith in 1962, participants knew only their own limits, yet their trading prices tended to approach the clearing price.

#### Step 4: Sort the lists to find the cut

Sort buyers from highest limit to lowest, and sellers from lowest cost to highest. Then pair them row by row.

| Row | Buyer's limit | Seller's cost | Can they agree? |
| --- | --- | --- | --- |
| 1 | Ana ₱100 | Pia ₱30 | Yes |
| 2 | Ben ₱90 | Quin ₱45 | Yes |
| 3 | Cora ₱80 | Rey ₱60 | Yes |
| 4 | Dan ₱55 | Sol ₱75 | **No** |
| 5 | Ella ₱40 | Tess ₱95 | No |

Three rows work, so there are three trades. The price range comes from the **four people on either side of the cut** (rows 3 and 4):

- **Bottom of the range:** the *larger* of Rey's cost (₱60) and Dan's limit (₱55), which is ₱60.
- **Top of the range:** the *smaller* of Cora's limit (₱80) and Sol's cost (₱75), which is ₱75.

Exactly ₱75 does not work, because Sol would then also agree to sell, making four sellers for three buyers. In whole pesos, the range is ₱60 to ₱74.

#### Step 5: The same lists as a graph

- The **demand curve** shows, for each price, how many units buyers are willing to buy.
- The **supply curve** shows, for each price, how many units sellers are willing to sell.

To read either one, pick a price on the side, then look across to the line to find the number of baskets.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 360" width="100%" role="img">  
 <title>Staircase demand and supply curves for the mango market (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M70 34 V320 H480" />  
 <path d="M65 268 H70 M65 216 H70 M65 164 H70 M65 112 H70 M65 60 H70 M150 320 V325 M230 320 V325 M310 320 V325 M390 320 V325 M470 320 V325" />  
 </g>  
 <g fill="currentColor" font-size="12" font-family="sans-serif">  
 <text x="60" y="324" text-anchor="end">0</text>  
 <text x="60" y="272" text-anchor="end">20</text>  
 <text x="60" y="220" text-anchor="end">40</text>  
 <text x="60" y="168" text-anchor="end">60</text>  
 <text x="60" y="116" text-anchor="end">80</text>  
 <text x="60" y="64" text-anchor="end">100</text>  
 <text x="150" y="339" text-anchor="middle">1</text>  
 <text x="230" y="339" text-anchor="middle">2</text>  
 <text x="310" y="339" text-anchor="middle">3</text>  
 <text x="390" y="339" text-anchor="middle">4</text>  
 <text x="470" y="339" text-anchor="middle">5</text>  
 <text x="275" y="355" text-anchor="middle">Number of baskets</text>  
 <text x="12" y="22">Price (₱)</text>  
 </g>  
 <path d="M70 60 H150 V86 H230 V112 H310 V177 H390 V216 H470" fill="none" stroke="`#2563eb`" stroke-width="3" />  
 <path d="M70 242 H150 V203 H230 V164 H310 V125 H390 V73 H470" fill="none" stroke="`#ea580c`" stroke-width="3" stroke-dasharray="8 4" />  
 <path d="M310 125 V164" fill="none" stroke="`#16a34a`" stroke-width="7" />  
 <g font-size="12" font-family="sans-serif" text-anchor="middle">  
 <g fill="`#2563eb`">  
 <text x="110" y="53">Ana 100</text>  
 <text x="190" y="79">Ben 90</text>  
 <text x="270" y="105">Cora 80</text>  
 <text x="350" y="171">Dan 55</text>  
 <text x="430" y="210">Ella 40</text>  
 <text x="200" y="22">solid: demand</text>  
 </g>  
 <g fill="`#ea580c`">  
 <text x="110" y="258">Pia 30</text>  
 <text x="190" y="219">Quin 45</text>  
 <text x="270" y="180">Rey 60</text>  
 <text x="350" y="141">Sol 75</text>  
 <text x="430" y="66">Tess 95</text>  
 <text x="340" y="22">dashed: supply</text>  
 </g>  
 <text x="300" y="142" text-anchor="end" fill="`#16a34a`">clearing prices</text>  
 </g>  
</svg>

The green segment, where the two staircases overlap at 3 baskets, is the clearing range found in Step 4. With thousands of buyers and sellers, the steps become so small that economists usually draw smooth lines.

**Why the slopes differ:** as price falls, more buyers' limits are reached, so demand runs downward to the right. As price rises, more sellers' costs are covered, so supply runs upward.

**The invariant:** in every trade, the buyer's limit is at least the price, and the price is at least the seller's cost. At a clearing price, the two counts also match.

### Worked → Faded Practice + Misconception Repair

#### Worked example: used bicycles

Buyers' limits: Lito ₱1,800, Mara ₱3,000, Nico ₱1,200, Ofel ₱2,500.  
Sellers' costs: Uma ₱2,700, Vic ₱1,000, Willa ₱1,500, Xian ₱2,200.

| Action | Result | Why this step |
| --- | --- | --- |
| Sort buyers, high to low | 3,000 · 2,500 · 1,800 · 1,200 | Puts the most willing buyers first |
| Sort sellers, low to high | 1,000 · 1,500 · 2,200 · 2,700 | Puts the cheapest suppliers first |
| Pair row by row | Rows 1 and 2 work; row 3 fails (1,800 < 2,200) | A trade needs limit ≥ cost, so **2 trades** |
| Find the bottom | Larger of 1,500 and 1,800 = 1,800 | Keeps the third buyer out and the second seller in |
| Find the top | Smaller of 2,500 and 2,200 = 2,200 | Keeps the third seller out and the second buyer in |
| Check the ends | ₱1,801 to ₱2,199 | Exactly 1,800 or 2,200 would let a third person in |

Test ₱2,000: Mara and Ofel buy, Vic and Willa sell. Two and two.

> [!question] Faded step: sacks of onions  
> Buyers' limits, already sorted: 900 · 750 · 600 · 500 · 400.  
> Sellers' costs, unsorted: 650 · 300 · 800 · 450 · 550.
>
> 1. Sort the sellers: ___
> 2. Number of trades: ___
> 3. Clearing price range: larger of ___ and ___, up to smaller of ___ and ___
> 4. At ₱620, how many buyers and sellers are willing, and which way is the price pushed?

> [!check]- Answer & Why
>
> 1. 300 · 450 · 550 · 650 · 800.
> 2. **3 trades.** Rows 1 to 3 work (900/300, 750/450, 600/550). Row 4 fails because 500 < 650.
> 3. Larger of **550** and **500**, up to smaller of **600** and **650**, so **₱550 to ₱600**. Both ends are included here: each is the limit of someone who *is* trading, and no extra person joins at either number.
> 4. **2 buyers, 3 sellers.** The price is pushed **down**, because one willing seller has no buyer.

#### Misconception 1: "Sellers can charge whatever they like"

A seller can *post* any price, but a sale also needs a buyer to agree. In the mango market, Tess can write ₱120 on her sign and sell nothing. Even at ₱90, which Ana and Ben could pay, sellers with lower costs can offer them a better price.

A seller who is the *only* source has more room to set a high price. That seller still faces the buyers' limits: a higher price can mean fewer willing buyers.

#### Misconception 2: "Demand means what people want, regardless of price"

Ella may love mangoes, but at ₱65 she is not counted, because her limit is ₱40. **Demand** is the whole price-by-price list of how many units people are willing to buy. The count at one particular price is the **quantity demanded**.

Willingness to pay also depends on what a person *can* pay. A low figure does not prove a low need, which matters when judging public programs.

### Exit Check (Production & Transfer)

> [!question] Fish market  
> Each person buys or sells at most one identical bundle of fish.  
> Buyers' limits: 260 · 240 · 220 · 190 · 170 · 150.  
> Sellers' costs: 140 · 160 · 180 · 210 · 230 · 250.
>
> 1. How many bundles trade at a clearing price, and what is the price range? Explain why ₱230 would tend not to last.
> 2. The council now strictly enforces a rule that no bundle may sell for more than ₱170. How many bundles trade?
> 3. A vendor says, "Demand here is six bundles, because six people want fish." What is wrong with this?

> [!check]- Answer & Why
>
> 1. **3 bundles, ₱191 to ₱209.** Three rows work (260/140, 240/160, 220/180) and the fourth fails (190 < 210). The bottom is the larger of 180 and 190, and the top is the smaller of 220 and 210. Both of those cut numbers belong to people left out, so they are excluded.  
>    At ₱230, only 2 buyers are willing but 5 sellers are, so left-out sellers have a reason to ask less.
> 2. **2 bundles.** At ₱170, five buyers are willing but only two sellers (costs 140 and 160). The smaller count sets the trades. The lower price helps those who get a bundle, but one trade disappears because the seller with cost 180 will not sell. The price no longer settles *which* two of the five buyers are served; a queue, luck or favoritism might.
> 3. The count depends on the price. Six is the quantity demanded at ₱150 or less. At ₱200 it is three, and above ₱260 it is zero.

### Retention Anchors

**Core primitives**

- **Willingness to pay:** a buyer's highest acceptable price.
- **Cost:** a seller's lowest acceptable price.
- **Demand and supply curves:** the number of willing buyers or sellers at each price.
- **Market-clearing price:** the two numbers are equal.

**Causal edges**

- Higher price → the same number or fewer willing buyers.
- Higher price → the same number or more willing sellers.
- More willing buyers than sellers → upward pressure on price.
- More willing sellers than buyers → downward pressure on price.

**Boundary conditions**

- The model assumes identical goods, visible offers, freedom to switch, and no rule blocking the price.
- Clearing can give a **range** of prices, not only one number.
- The three-trade result assumes one common price. With separate private deals at different prices, the mango lists could produce four trades.
- When several people share the same limit at the cut, the counts may match only if someone who is indifferent stays out.
- A clearing price says the counts match. It does not say the outcome is fair or that everyone's needs are met.

## Compared to What?

## Compared to What?

### Advance Organizer

This is the last kind of tool you need before judging policy: a way to say what a choice **changed**. Tax proposals, budgets, subsidies and industrial plans all arrive with claims such as "it worked", "it failed" or "we've invested too much to stop". Each one hides a comparison, and your job is to find it.

You will learn three ideas:

- **Counterfactual baseline:** what would have happened without the choice. *Counterfactual* means "contrary to what actually happened".
- **Opportunity cost:** the value of the best alternative you give up.
- **One-more-unit (marginal) reasoning:** judging the next step by what it alone adds and costs. *Marginal* means "the next one".

**Refresher:** in *Who Buys, Who Sells, and at What Price*, the market-clearing price was where the quantity buyers want equals the quantity sellers offer, with buyers weighing willingness to pay and sellers weighing cost.

> [!question] Entry Prediction  
> City A starts taxing sugary drinks. Yearly sales fall from 1,000,000 litres to 920,000.
>
> City B is nearby and similar, with no tax. Its sales fall from 500,000 litres to 470,000.
>
> A's mayor says, "The tax removed 80,000 litres." What is your estimate? Commit to a number before opening.

> [!check]- Answer & Why  
> **About 20,000 litres.**
>
> B fell by $30{,}000 / 500{,}000 = 6\%$ with no tax. If A would also have fallen 6%, A would have sold $1{,}000{,}000 \times 0.94 = 940{,}000$ litres without the tax.
>
> It actually sold 920,000, so the tax accounts for $940{,}000 - 920{,}000 = 20{,}000$. The other 60,000 would have disappeared anyway.
>
> The answer depends on B being a fair stand-in for "A without the tax". We test that assumption below.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The "free" empty lot

A town owns an empty lot and can use it for **one** thing. Suppose building costs are the same for all three options, and these figures show what residents would be willing to pay for each.

| Use of the lot | Value to residents |
| --- | --- |
| Clinic | $9 million |
| Parking | $6 million |
| Park | $4 million |

Choosing the clinic means giving up the parking or the park, but never both, because the lot could only have held one of them. The **opportunity cost** of the clinic is the best one given up: parking, worth $6 million.

The town paid nothing for the lot this year, yet using it is not free. "Free" would mean that nothing else could have been done with it.

This also explains a seller's *cost* from the last unit. A farmer's cost of growing rice includes what the same land and time would have earned growing corn.

#### Scene 2: How many night buses?

The town can run up to five night buses. Each costs $400 a week.

| Bus | Extra benefit per week | Extra cost | Extra gain | Total gain |
| --- | --- | --- | --- | --- |
| 1st | $900 | $400 | +$500 | $500 |
| 2nd | $700 | $400 | +$300 | $800 |
| 3rd | $500 | $400 | +$100 | **$900** |
| 4th | $300 | $400 | −$100 | $800 |
| 5th | $100 | $400 | −$300 | $500 |

Run **three**. All five together still show a gain ($2,500 of benefit against $2,000 of cost), and the *average* bus brings $500. Both facts hide that the fourth and fifth buses each lose money for the town's residents.

The question is rarely "Is this programme good?" It is usually "Is the **next** piece of it worth more than it costs?"

#### Scene 3: Two paths through the same year

Now return to the drinks tax. Only one path happened. The other has to be estimated.

**Actual sales against the no-tax baseline (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 360" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Actual sales against the no-tax baseline (svg_diagram)</title>  
<line x1="70" y1="30" x2="70" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="320" x2="460" y2="320" stroke="currentColor" stroke-width="1" />  
<text x="120" y="340" text-anchor="middle" fill="currentColor">Last year</text>  
<text x="440" y="340" text-anchor="middle" fill="currentColor">This year</text>  
<text x="62" y="64" text-anchor="end" fill="currentColor">1,000k</text>  
<text x="62" y="244" text-anchor="end" fill="currentColor">940k</text>  
<text x="62" y="304" text-anchor="end" fill="currentColor">920k</text>  
<text x="78" y="22" fill="currentColor">Litres sold (axis does not start at zero)</text>  
<line x1="120" y1="60" x2="440" y2="240" stroke="`#888888`" stroke-width="3" stroke-dasharray="8 6" />  
<line x1="120" y1="60" x2="440" y2="300" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="120" cy="60" r="5" fill="`#2f80ed`" />  
<circle cx="440" cy="240" r="5" fill="`#888888`" />  
<circle cx="440" cy="300" r="5" fill="`#2f80ed`" />  
<text x="280" y="135" fill="currentColor">Without tax (estimated)</text>  
<text x="170" y="220" fill="`#2f80ed`">With tax (actual)</text>  
<path d="M470 60 h10 v180 h-10" fill="none" stroke="`#888888`" stroke-width="2" />  
<text x="488" y="150" fill="currentColor">−60k anyway</text>  
<path d="M470 242 h10 v58 h-10" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<text x="488" y="276" fill="`#e8590c`">−20k tax</text>  
<path d="M590 60 h10 v240 h-10" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="608" y="175" fill="currentColor">−80k total</text>  
<text x="608" y="193" fill="currentColor">before/after</text>  
</svg>

- **Before-and-after** compares this year's actual with last year's actual: −80,000.
- **With-and-without** compares this year's actual with this year's *baseline*: −20,000.

#### The abstract rule

All three scenes subtract one world from another:

$$
\text{Effect of a choice} = \text{outcome with it} - \text{outcome without it, at the same time}
$$

| Idea | "With" world | "Without" world |
| --- | --- | --- |
| Counterfactual baseline | The policy happens | The policy does not happen |
| Opportunity cost | Resources used this way | Resources in their best other use |
| Marginal reasoning | One more unit | Stop here |

---

### Worked Example: A Factory Grant

A government pays a factory $5,000,000, and the factory hires 200 people. The minister says each job cost $25,000. Records and similar factories suggest it would have hired 150 without the grant.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Set the baseline | 150 jobs | Credit needs a "without" world. |
| 2. Find the change caused | $200 - 150 = 50$ jobs | Only the difference belongs to the grant. |
| 3. Cost per **extra** job | $\$5{,}000{,}000 / 50 = \$100{,}000$ | The money bought 50 jobs, not 200. |
| 4. Name what was given up | For example, 100 nurses for a year at $50,000 each | The same money had other uses. |
| 5. Check the next unit | A second $5,000,000 adds only 20 jobs: $250,000 each | The first grant's result does not justify the second. |

This does **not** yet say the grant was bad. It tells you the real price of what was bought, so you can compare it with the alternative.

#### Your turn: the faded example

> [!question] Solar panel grants  
> A government gives $2,000 to every household that buys a solar panel. 1,000 households claim it, and 700 of them would have bought anyway.
>
> 1. Extra buyers = ______
> 2. Total spending = ______
> 3. Spending per extra buyer = ______
>
> Then: raising the grant to $3,000 would attract 100 more buyers, and every buyer would receive $3,000. What does **each of those 100** cost the government?

> [!check]- Answer & Why
>
> 1. $1{,}000 - 700 = 300$ extra buyers.
> 2. $1{,}000 \times \$2{,}000 = \$2{,}000{,}000$.
> 3. $\$2{,}000{,}000 / 300 \approx \$6{,}667$.
>
> **The raise:** new spending is $1{,}100 \times \$3{,}000 = \$3{,}300{,}000$. That is $1,300,000 more, for 100 more buyers, or **$13,000 each**.
>
> **Why so high?** The extra $1,000 also goes to all 1,000 households who were already buying. Marginal reasoning counts every cost the next step triggers, not just the payment to the newcomer.

---

### First-Principles Mechanism & Misconceptions

#### Why subtraction works

A choice can only be responsible for what **differs** because of it. Anything that happens in both worlds cancels when you subtract.

Write $A_{\text{last}}$ and $A_{\text{now}}$ for actual outcomes, and $B_{\text{now}}$ for the baseline. Then:

$$
\underbrace{A_{\text{now}} - A_{\text{last}}}_{\text{before-and-after}} = \underbrace{(A_{\text{now}} - B_{\text{now}})}_{\text{effect of policy}} + \underbrace{(B_{\text{now}} - A_{\text{last}})}_{\text{would have happened anyway}}
$$

Plug in the drinks numbers, in thousands: $-80 = (-20) + (-60)$. Before-and-after equals the true effect **only if** the second term is zero.

```mermaid
flowchart TD
    A["Claim: the policy did this"] --> B["What would have happened without it?"]
    B --> C["Find a stand-in: similar place, group or forecast"]
    C --> D{"Did both move alike before the policy?"}
    D -- "No" --> E["Weak baseline: find another"]
    D -- "Yes" --> F{"Did something else, or the policy itself, disturb the stand-in?"}
    F -- "Yes" --> E
    F -- "No" --> G["Effect = actual minus baseline"]
    G --> H["Compare with the best other use of the resources"]
```

**Boundary condition:** suppose City A's residents drive to City B for untaxed drinks. Then B is no longer "a world without the tax", because the tax changed B's sales too. A's shop sales also stop measuring how much A's residents drink.

#### Misconception 1: "It happened afterwards, so the policy caused it"

> [!question] Predict  
> *Austerity* means cutting spending or raising taxes to reduce borrowing. Greece did this severely after 2009, and its debt as a share of GDP then rose sharply.
>
> Does that prove austerity raised the debt share?

> [!check]- Answer & Why  
> **No. The rise alone proves neither that the cuts raised it nor that they failed to lower it.** You need the baseline.

**Refute.** The record is striking. Stripping out interest and the effects of the slump itself, Greece's budget went from a deficit of 13.6% of GDP in 2009 to a surplus of 5.8% in 2013. Yet its debt ratio rose 45.3 points, to 175% of GDP. That is before-and-after evidence. [lse](https://www.lse.ac.uk/asset-library/hellenic-observatory/greese-no87.pdf)

**Repair.** One research team used an economic model to build the missing world. It concluded that austerity was contractionary enough to push up debt-to-GDP ratios in high-debt economies. *Contractionary* means it shrank total output. This is a model-based estimate, so its baseline is only as good as the model. [cepr](https://cepr.org/article/austerity-aftermath-great-recession)

The baseline also needs to be **possible**. Greece turned to bailout loans from euro-area countries and others in May 2010. "Keep borrowing as before" was therefore not a realistic alternative. A fair comparison names what else was actually available, such as different loan terms, slower cuts or failing to repay. [lse](https://www.lse.ac.uk/asset-library/hellenic-observatory/greese-no75.pdf)

**How a cut can raise a ratio (made-up numbers):** without cuts, debt is 140 and GDP is 100, giving 140%. With cuts, debt is only 136, but GDP is 92, giving about 148%. Less debt, yet a higher share, because the total underneath shrank more. This can happen; it does not have to.

#### Misconception 2: "We've spent too much to stop now"

Money already spent, which no choice can recover, is called a **sunk cost**.

Harrisburg, Pennsylvania had a trash-burning plant that was deeply in debt. City leaders saw selling more bonds to rebuild and enlarge it as the only way out. A *bond* is a tradable IOU. The contractor later left the work unfinished and went bankrupt. By 2013, the city was near bankruptcy, largely because of about $260 million of debt it had guaranteed for upgrades and repairs to the plant. [NPR](https://www.npr.org/transcripts/127865023)[sec](https://www.sec.gov/news/press/2013/2013-82.htm)

> [!question] Predict  
> Use simplified, made-up numbers. A city already owes $100 million on a plant. A rebuild costs $120 million today and would bring in $90 million of extra income, measured in present value. Closing costs and brings in nothing further.
>
> A councillor says, "Without the rebuild, the first $100 million is wasted." Rebuild or close?

> [!check]- Answer & Why  
> **Close.**
>
|  | Old debt | New cost | New income | Net position |
| --- | --- | --- | --- | --- |
| Close | −100 | 0 | 0 | **−100** |
| Rebuild | −100 | −120 | +90 | **−130** |
>
> The old $100 million appears in **both rows**, so it cancels. The rebuild loses $30 million on its own terms. Trying to rescue the old money adds a new loss.

**Repair.** Ask only: from today, what differs between continuing and stopping? Old debt **still has to be paid**. It is simply not a reason to prefer one option.

**Boundary:** past spending can matter when it changes the future. A half-built bridge may be cheap to finish, and a machine may have resale value. Count those future amounts, not the past bill.

**What the Harrisburg facts do not show:** the debt and the failed rebuild do not reveal exactly how officials calculated. [Inference] A plan presented as the way out of old debt carries a sunk-cost risk, and should be tested on its new costs and new income.

---

### Contrasting Cases

Two countries tried to build up industries. Look for the comparison each judgment uses.

**South Korea, heavy and chemical industries, 1973–1979.** Economist Nathan Lane compared targeted industries with untargeted ones, year by year, before and after the policy began. He found that targeted industries' output grew by over 100% relative to the others, and that benefits lasted after the policy ended. The main tool was government-steered lending, with trade protection playing a smaller part. [Manufacturing Revolutions: Industrial Policy and Industrialization in South Korea +2](https://arxiv.org/pdf/2505.20566)

**Brazil, protected microcomputers, up to 1990.** Luzio and Greenstein found rapid progress, but slower than international competition could have delivered. Brazil's best machines for the price trailed world markets by three to five years. [kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/faculty/research/detail/1995/measuring-the-performance-of-a-protected-infant-industry-the)

|  | Korea case | Brazil case | Non-example |
| --- | --- | --- | --- |
| Claim | Targeted industries gained | Protected computers lagged | "Output rose, so protection worked" |
| Comparison | Targeted against untargeted industries | Brazilian against world machines | This year against earlier years |
| What it can show | Extra growth linked to the policy | A gap from what buyers might have had | Only that output changed |
| What to watch | The policy may also affect untargeted industries | World markets are an imperfect "Brazil without protection" | No baseline at all |

Neither case shows that protection **always** works or always fails. In Brazil, "computers improved quickly" was true and still did not settle the question. Korea's result concerns one package of policies in one period, not tariffs in general.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why do a sunk cost and a background trend drop out of a good comparison? Give one reason that covers both.

> [!check]- Answer & Why  
> Each is present **with and without** the choice, so subtracting one world from the other removes it. A choice cannot be credited with, blamed for or improved by something it does not change.

> [!question] 2. Discrimination  
> Which claim is a with-and-without comparison?
>
> A. "Unemployment fell from 9% to 7% after the training scheme."  
> B. "Unemployment fell 2 points in regions with the scheme and 2 points in similar regions without it."  
> C. "We have spent three years on the scheme, so it deserves a fourth."

> [!check]- Answer & Why  
> **B.** It has a stand-in for the missing world, and it suggests the scheme added roughly nothing to the fall in regional unemployment.
>
> A is before-and-after only. C uses past spending, not what a fourth year would add.
>
> B is still not proof. The regions need to have been moving alike beforehand, and nothing else should have disturbed one of them.

> [!question] 3. Novel transfer  
> A country protects phone assembly. Yearly output rises from 50 million phones to 80 million. Comparable unprotected industries grew 40% over the same period.
>
> (a) Estimate the policy's effect on output.  
> (b) Name two more things you need before calling the policy worthwhile.

> [!check]- Answer & Why  
> **(a)** The baseline is $50 \times 1.4 = 70$ million, so the estimated effect is $80 - 70 = 10$ million phones, not 30 million. This assumes phone assembly would have grown like the comparison industries.
>
> **(b)** Any two of these:
>
> - Opportunity cost: what the money, workers and higher prices paid by buyers could otherwise have achieved.
> - Marginal reasoning: whether one more year of protection adds more than it costs.
> - A world comparison: whether price and quality are closing the gap with foreign producers, or whether output survives only while protected.
>
> More output does not by itself mean a competitive industry.

> [!question] 4. Spiral link: who buys, who sells, at what price  
> Region X gives farmers fertiliser vouchers. Its rice price falls from $40 to $34 a sack. Region Y has the same good weather and no vouchers, and its price falls from $40 to $36. The two regions do not trade rice.
>
> What did the vouchers do to the price? Explain using supply.

> [!check]- Answer & Why  
> **About $2 of the $6 fall.**
>
> Good weather shifts supply to the right in both regions: farmers offer more at every price, so the market-clearing price falls. Y suggests X would have reached $36 without vouchers. Vouchers lower farmers' costs, shifting X's supply further right and taking the price to $34.
>
> The other $4 would have happened anyway. The no-trade condition matters because trade could let X's vouchers move Y's price, spoiling the baseline.

---

### Retention Anchors

**Primitives**

- **Counterfactual baseline:** the outcome without the choice, at the same time.
- **Opportunity cost:** the value of the best alternative given up.
- **Marginal reasoning:** extra benefit against all extra cost of the next step.
- **Sunk cost:** spent, unrecoverable and the same whatever you choose.

**Causal edges**

- Actual − baseline → estimated effect.
- Before-and-after = policy effect + what would have happened anyway.
- Policy disturbs the comparison group → baseline is contaminated.
- Output falls faster than debt → debt-to-GDP ratio rises.

**Refuted**

- ✗ "It came afterwards, so the policy caused it." → Ask what would have happened without it.
- ✗ "We've spent too much to stop." → Compare only what differs from today.

**The one question to carry forward:** *Compared to what?* The next chapter uses it to ask who really pays a tax, which may differ from whom the law names.

## Chapter 0 Synthesis: Numbers and Market Building Blocks

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Percentages, points, shares<br/>Ask: of what?"]
    B["Formulas<br/>Label each quantity and year"]
    C["Growth, interest, present value<br/>Compare money across dates"]
    D["GDP, prices, currencies<br/>Put money on comparable terms"]
    E["Stocks, flows, government books<br/>Track deficit and debt"]
    F["Buyers, sellers, price<br/>Willing counts set the pressure"]
    G["Compared to what?<br/>Baseline and opportunity cost"]
    H["Next chapter: who really pays a tax?"]

    A -->|a rate needs a base| B
    B -->|repeat a rate over time| C
    C -->|interest adds to spending| E
    D -->|exchange rates move foreign debt| E
    A -->|debt compared with GDP is a ratio| E
    D -->|GDP is the base of that ratio| E
    B -->|write limits and counts clearly| F
    F -->|a price change needs a baseline| G
    E -->|a debt change needs a baseline| G
    C -->|a later payoff has an alternative use of money| G
    G --> H
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Percentage points vs percent** | Subtracting one rate or share from another | Measuring that change against the starting rate | Calling 10% → 12% a "2% increase" |
| **Amount vs share** | Asking how many pesos | Asking how big it is relative to a total | Thinking a bigger share must mean more pesos |
| **Deficit vs debt** | Measuring the gap over a period (flow) | Measuring what is owed on a date (stock) | Saying a smaller deficit means smaller debt |
| **Nominal vs real** | You want money at the prices of the time | You want to compare quantities with prices held fixed | Counting inflation as extra goods |
| **Compounding vs present value** | Moving money from today to later | Moving a later payment back to today | Multiplying when you should divide |
| **Willingness to pay or cost vs price** | Describing a person's own limit | Describing what is actually charged | Assuming every buyer pays their highest limit |
| **Before-and-after vs counterfactual** | Describing what changed | Estimating what the choice caused | Giving the policy credit for everything |
| **Sunk cost vs opportunity cost** | The money is gone whatever you choose | A valuable alternative is still open | Continuing a project because of past spending |

### Interleaved Practice Set

All places and numbers below are made up for practice. Try each one before opening the answer.

> [!question] Problem 1: The minister's good news  
> Last year, a country's debt was ₱600 billion and its nominal GDP was ₱1,000 billion. This year it ran a deficit of ₱50 billion, all borrowed, with no other changes to debt. Prices rose 5% and real GDP grew 4%.
>
> A minister says, "Debt fell compared with GDP, so we paid some of it off." Check both parts of the claim.

> [!check]- Answer & Why  
> **Debt:** 600 + 50 = ₱650 billion. It rose by 50 / 600 = **8.3%**. Nothing was paid off on net.
>
> **Nominal GDP:** 1,000 × 1.05 × 1.04 = ₱1,092 billion.
>
> **Debt compared with GDP:**
>
> - Last year: 600 / 1,000 = 60%
> - This year: 650 / 1,092 ≈ 59.5%
>
> The ratio fell by about **0.5 points**, or about 0.8%. The first part of the claim is true and the second is false.
>
> **Why:** the debt grew, but its base, GDP, grew faster. Without the price rise, GDP would be ₱1,040 billion and the ratio would have *risen* to 62.5% (taking debt as unchanged at ₱650 billion).

> [!question] Problem 2: Who raised the price?  
> Five buyers will pay at most ₱50, ₱45, ₱40, ₱35, and ₱30 for a basket of fish. Five sellers have costs of ₱20, ₱25, ₱35, ₱45, and ₱55. Each trades at most one basket, at one common price.
>
> 1. The price is ₱38. Does the market clear?
> 2. Fuel then raises every seller's cost by ₱10. In the same week, a new stall rule begins. The price becomes ₱42. A councillor says, "The rule pushed up the price." Do you agree?

> [!check]- Answer & Why  
> **1.** At ₱38, the buyers at ₱50, ₱45, and ₱40 are willing, and so are the sellers at ₱20, ₱25, and ₱35. It is 3 and 3, so **yes, it clears**.
>
> **2.** The new costs are ₱30, ₱35, ₱45, ₱55, and ₱65. At ₱42 there are 3 willing buyers and 2 willing sellers... check carefully: buyers willing to pay at least ₱42 are only ₱50 and ₱45, so there are **2 buyers** and **2 sellers**. The market clears with 2 trades.
>
> The councillor has not shown that the rule did anything. Without the rule, fuel costs would still have risen, and ₱38 would no longer clear: there would be 3 buyers but only 2 sellers, pushing the price up. Any price above ₱40 and below ₱45 clears the new market, including ₱42.
>
> **Why:** the right baseline is "higher fuel cost, no rule", not "last week". Notice too that costs rose ₱10 while the price here rose only ₱4.

> [!question] Problem 3: The half-built market  
> A city has already spent ₱200 million on a market building. None of it can be recovered. Finishing costs ₱300 million today and would bring the city one payment of ₱399.3 million in 2 years. The best other use of the ₱300 million earns 10% a year. Assume nothing else differs.
>
> A critic says, "We would spend ₱500 million to get less than that. Stop now." What should the city do?

> [!check]- Answer & Why  
> **Finish it.**
>
> $$
> \text{Present value} = \frac{399.3}{(1.10)^2} = \frac{399.3}{1.21} = 330
> $$
>
> The payment is worth ₱330 million today, and getting it costs ₱300 million today. The gain is **₱30 million** in present value.
>
> The ₱200 million is **sunk**: it is gone whether the city finishes or stops. The opportunity cost of the ₱300 million is already counted through the 10% rate.
>
> **Check the boundary:** if the other use earned 20%, the present value would be 399.3 / 1.44 ≈ ₱277 million, which is less than ₱300 million. Then stopping would be better.

> [!question] Problem 4: Debt without borrowing  
> A government owes US$100 million. The exchange rate moves from ₱50 per dollar to ₱60 per dollar. There is no new borrowing and no repayment. Over the same period, nominal GDP rises from ₱20,000 million to ₱22,000 million.
>
> Write a formula for the debt in pesos. Then find how debt compared with GDP changed, in both points and percent.

> [!check]- Answer & Why  
> Let $F$ be the debt in dollars, $E$ the pesos per dollar, and $D$ the debt in pesos:
>
> $$
> D = E \times F
> $$
>
> - Before: 50 × 100 = ₱5,000 million, and 5,000 / 20,000 = **25%**
> - After: 60 × 100 = ₱6,000 million, and 6,000 / 22,000 ≈ **27.3%**
>
> The ratio rose about **2.3 points**, which is about a **9.1% increase**.
>
> **Why:** peso debt rose 20% while GDP rose only 10%. The weaker peso increased the debt even though no new dollars were borrowed.

### Novel Transfer Challenge

> [!question] The ice plant report  
> A fishing town borrowed to build an ice plant. A year later, the mayor's report makes two claims.
>
> - **Claim A:** "Fishers' total income rose from ₱50 million to ₱66 million. The plant raised their income by 32%."
> - **Claim B:** "Our deficit fell from ₱8 million last year to ₱4 million this year, so we halved our debt problem."
>
> You also learn:
>
> - Prices rose 20% over the year.
> - In a similar town with no ice plant, fishers' nominal income rose 27.2%.
> - Town debt at the start of this year was ₱40 million, and the deficit is the only thing changing it.
> - Next year, running the plant will cost the town ₱1.5 million and is expected to add ₱2.4 million to fishers' income.
>
> Judge both claims. Then decide whether the plant should keep running, and say what could change your answer.

> [!check]- Answer & Why  
> **Claim A overstates the effect.**
>
> - Real income growth in the town: 1.32 / 1.20 = 1.10, so **10%**.
> - Real growth in the similar town: 1.272 / 1.20 = 1.06, so **6%**.
> - Estimated effect of the plant: about **4 points** of real growth.
> - In this year's pesos: without the plant, income would be about 50 × 1.272 = ₱63.6 million. The estimated effect is 66 − 63.6 = **₱2.4 million**, not ₱16 million.
>
> This holds only if the other town is a fair comparison. If the plant drew fish buyers away from that town, its income would be pushed down and the plant's effect would look too large.
>
> **Claim B confuses a flow with a stock.** Debt went from ₱40 million to **₱44 million**, a 10% rise. A smaller deficit only means debt grew more slowly. Whether the debt became *heavier* also depends on the size of the town's economy or income.
>
> **Keep running, on these numbers.** The extra benefit (₱2.4 million) is larger than the extra cost (₱1.5 million). The money already spent building the plant is sunk if it cannot be recovered.
>
> **What could change the answer:**
>
> - Another use of the ₱1.5 million is worth more than ₱2.4 million.
> - The plant could be sold or rented out, which would be an alternative given up by keeping it.
> - The expected ₱2.4 million does not arrive.
> - There are other costs, such as major repairs.
>
> **A question for the next chapter:** the fishers get the benefit while the town pays the cost. Who finally bears that cost depends on how the town raises the money.


# Who Really Pays? Tax Incidence

## Cases: The Law Picks One Payer, the Market Another

## Cases: The Law Picks One Payer, the Market Another

### Advance Organizer

This course builds toward judging a tax plan, a budget, a subsidy or an industrial policy on your own. All of them raise the same first question: **who actually ends up paying?** A law can name who hands money to the government, but naming that person doesn't settle who ends up poorer.

You already have two tools for this:

- **Who Buys, Who Sells, and at What Price:** a price settles where the amount buyers want matches the amount sellers offer.
- **Compared to What?:** to measure what something *caused*, compare what happened with what would have happened without it.

> [!question] Entry Prediction  
> In 1990, the US Congress put a 10% tax on the part of a new boat's price above $100,000. It was meant to make wealthy yacht buyers pay.
>
> Who do you expect to end up poorer?
>
> - A) Only the wealthy buyers
> - B) Also the people who build boats
> - C) Only the boat dealers who send in the money
>
> Commit to one, with a one-line reason.

> [!check]- Answer & Why  
> **B is the possibility the law's design overlooked.** A wealthy buyer doesn't have to buy a new yacht. If enough buyers step away, the people who build yachts lose work.
>
> *How much* builders lost because of the tax is harder to say, because a recession hit at the same time. You will separate those two causes below.
>
> If you chose A, you followed the law's aim. If you chose C, you followed the path of the cash. Neither one tracks what people *do* next.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the boatyard

The tax took effect on January 1, 1991. Take an invented new yacht priced at $300,000. The tax is charged only on the part above $100,000: [lib.vt.edu](https://scholar.lib.vt.edu/VA-news/VA-Pilot/issues/1995/vp950618/06170274.htm)

$$
10\% \times (\$300{,}000 - \$100{,}000) = \$20{,}000
$$

A buyer facing that extra $20,000 can buy a used boat (the tax applied to new ones), keep the old boat, or spend the money on something else entirely.

Now look at the person building yachts. Her skill is shaping and finishing hulls, her home is near the yard, and another job at the same pay may be hard to find.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A buyer walks from an unsold new yacht toward a used boat while idle boatbuilders remain beside the new yacht.](Attachments/ch01_it01_v1.webp)
*The buyer the tax aims at can step away. The builders are left beside the yacht.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, the **buyer walks away** to a **used boat** with no tax. The **unsold new yacht** and the **idle boatbuilders** stay behind. The buyer may be a little worse off for settling on a second choice. The builder may lose her income. No $20,000 reaches the government from this sale, because there was no sale.

The picture shows *how* the harm can travel. It does not prove how much harm the tax did in 1991.

#### Representational: two causes, one outcome

```mermaid
flowchart TD
    T["Tax on new yachts above 100,000 dollars"] --> B["Some buyers switch to other things"]
    B --> S["Fewer new yachts sold"]
    R["1990-91 recession"] --> S
    S --> W["Builders lose hours, pay or jobs"]
```

Two arrows point into "fewer new yachts sold". Keep them separate in your head. The National Bureau of Economic Research dates that recession from July 1990 to March 1991, so it overlaps the start of the tax.

#### Abstract: three terms and one rule

| Term | Plain meaning | Question it answers |
| --- | --- | --- |
| **Statutory incidence** | Whom the law names to pay ("statutory" means written in law) | Who must hand over the money? |
| **Economic incidence** | Who ends up poorer, compared with a world without the tax ("incidence" means where it falls) | Whose pocket is lighter? |
| **Tax shifting** | Moving the burden from the person named to someone else, through a changed price, wage or rent | How did it get there? |

> **The rule:** when prices, wages and rents are free to move, compare how easily each side can change what it does. The side that finds it **harder** to change tends to carry **more** of the burden.

---

### Worked Example: a payroll tax split "half and half"

A **payroll tax** is a tax on wages. The main US one, for Social Security and Medicare, is divided equally in law between employers and employees. To see why that legal split need not be the real one, use a simpler, **invented** tax. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

**Setup:** the wage is $20 an hour. A new tax of $2 an hour is charged, $1 to the worker and $1 to the employer.

**Assumed behaviour:** the workers live in a one-industry town and need these jobs. The employer can fairly easily buy machines or hire elsewhere.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Baseline | No tax: worker gets $20, employer spends $20 | You need the "compared to what" |
| 2. Statutory | $1 on each side | This is only what the law says |
| 3. Behaviour | Employer can change easily; workers can't | This decides which way the wage moves |
| 4. What moves | The employer cuts back hiring unless labour gets cheaper. Workers accept a wage of $19.20 | The wage settles where jobs offered match people willing to work |
| 5. Worker | $\$19.20 - \$1 = \$18.20$, so $1.80 worse off | Compare with $20 |
| 6. Employer | $\$19.20 + \$1 = \$20.20$, so $0.20 worse off | Compare with $20 |
| 7. Check | $\$1.80 + \$0.20 = \$2.00$ | On each hour still worked, the $2 has to come from these two |

The law said 50/50. In this example the economic result is 90/10. The $19.20 is an assumed outcome chosen to fit the behaviour described. It is not a measurement of any real tax.

### Faded Example: a tax on landlords

A city charges landlords $200 a month for each rented flat. Before the tax, rent is $1,500. Both towns below are invented.

> [!question] Step A: you finish the arithmetic  
> In **Northtown**, tenants are tied down by jobs and schools. Owners can easily turn flats into offices. Some do, flats become scarcer, and rent settles at $1,650.
>
> How much worse off is the tenant each month? The landlord who keeps renting?

> [!check]- Answer & Why
>
> - Tenant: $\$1{,}650 - \$1{,}500 = \$150$ worse off.
> - Landlord: keeps $\$1{,}650 - \$200 = \$1{,}450$, so $50 worse off.
> - Check: $\$150 + \$50 = \$200$.
>
> The law named the landlord, but the tenant carries most of it. Owners could leave the rental business, and their leaving pushed rent up.

> [!question] Step B: now do the whole thing  
> In **Southtown**, tenants can easily move just across the city line, where there is no tax. The buildings are fit only for renting out as flats.
>
> Will rent settle nearer $1,530 or $1,650? Who carries how much?

> [!check]- Answer & Why  
> **Nearer $1,530.** If owners raise rent much, tenants leave and flats sit empty. The owners have no good other use for the buildings.
>
> - Tenant: $30 worse off.
> - Landlord: keeps $\$1{,}530 - \$200 = \$1{,}330$, so $170 worse off.
>
> Same tax and same legal payer as Northtown, but a very different economic incidence. What changed is who could change behaviour.

---

### First-Principles Mechanism & Misconceptions

#### Why the burden can move

1. Before the tax, the price makes the amount wanted match the amount offered.
2. The tax makes the deal less attractive to the side charged.
3. Some people on that side step back.
4. Now the two amounts no longer match.
5. The price moves until they match again. That movement hands part of the burden to the other side.

How far the price moves depends on **both** sides. If sellers are charged and buyers leave at the first sign of a higher price, the price can barely rise, so sellers keep most of the burden. If buyers stay put and sellers leave, the price rises a lot.

**Where the rule stops:**

- It assumes the price, wage or rent is free to move. If something holds it fixed, the chain can stall at step 5.
- It tells you the likely direction and rough weight. Exact dollar splits need evidence.
- People can be hurt by a deal that *stops happening*, such as the builder with no yacht to build. Counting only tax collected misses them.

#### Misconception 1: "Whoever the law charges bears the tax"

> [!question] Predict  
> A friend says: "The landlord pays the city, so tenants are completely safe." A second friend says: "No, landlords always just add it to the rent." Who is right?

> [!check]- Answer & Why  
> **Neither.**
>
> - **Refute the first:** in Northtown the landlord sent in $200 while the tenant ended up $150 poorer.
> - **Refute the second:** in Southtown the landlord could add only $30. Wanting a higher rent doesn't make tenants pay it.
> - **Repair:** the law tells you where to *start*. To find where the burden *ends*, ask what each side can do next and which way that pushes the price.

#### Misconception 2: "A tax aimed at rich buyers can only hurt rich buyers"

> [!question] Predict  
> "Builders aren't taxed and aren't rich buyers, so a yacht tax can't touch them." Find the broken link.

> [!check]- Answer & Why
>
> - **Refute:** builders' pay comes from buyers' purchases. A rich buyer has many other uses for the money, while a builder may have few other uses for her skill. If buyers step back, she feels it.
> - **Repair:** judge a tax by the responses it sets off, not by the wealth of the person it aims at. The US government's 2004 *Economic Report of the President* used this very case, noting that a significant part of the burden may fall on workers *if* buyers are quick to switch. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

#### Separating the tax from the recession

Boat output and jobs did fall. The same report says the claim that workers bore much of the tax cannot be conclusively determined, since the recession may have caused the decline. Congress repealed the tax in 1993. Repeal shows what lawmakers decided, not what caused the job losses. [gpo](https://www.gpo.gov/fdsys/pkg/ERP-2004/html/ERP-2004-chapter4.htm)

Here are **invented numbers** to show the method:

| New large boats sold | Number |
| --- | --- |
| Before (1990) | 100 |
| 1991 with recession but **no** tax (the counterfactual, never observed) | 80 |
| 1991 as it happened | 50 |

The total fall is 50. The recession accounts for $100 - 80 = 20$. The tax accounts for $80 - 50 = 30$.

The hard part is estimating that 80. One clue is what happened to boats priced just under $100,000, which met the recession but not the tax. It is an imperfect clue: a recession may hit expensive boats differently, and some buyers may have *moved down* to cheaper boats because of the tax.

---

### Contrasting Cases

| Case | Law charges or aims at | Who can change more easily? | Economic burden leans toward |
| --- | --- | --- | --- |
| Yacht tax, *if* buyers switch readily | Wealthy buyers (aim) | Buyers | Builders and the businesses selling to buyers |
| Invented split payroll tax | Worker and employer equally | Employer | Workers |
| Landlord tax, Northtown | Landlord | Owners | Tenants |
| Landlord tax, Southtown | Landlord | Tenants | Landlords, so little is shifted |
| **Non-example:** a yard loses orders in a recession with no tax | Nobody | Not relevant | No tax incidence at all, though builders are still hurt |

Southtown matters: sometimes the person named by law really does carry most of the tax. You find that out by checking, not by assuming.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how a tax charged to one person can end up costing another.

> [!check]- Answer & Why  
> The tax makes the deal less attractive to the person charged, so they buy, sell, hire or work less where they can. That changes the balance between what is wanted and what is offered, so a price, wage or rent moves. The move shifts part of the cost to the other side.
>
> A good answer includes **a change in behaviour** and **a change in price**. "They pass it on" skips both.

> [!question] 2. Discrimination  
> Label each statement as statutory incidence, economic incidence or tax shifting.
>
> - (i) "The act says hotel guests must pay $10 a night."
> - (ii) "Hotels cut room rates by $7 after the tax began, moving that cost onto themselves."
> - (iii) "Compared with no tax, guests are $3 a night poorer and hotels $7."

> [!check]- Answer & Why
>
> - (i) **Statutory:** it reports whom the law names.
> - (ii) **Shifting:** it describes the route, a price cut that moves burden from guests to hotels.
> - (iii) **Economic:** it reports the final result against a no-tax baseline.

> [!question] 3. Transfer to a new case  
> A town puts a $5 tax on each haircut, **paid by the customer**. Customers can easily get a haircut in the next town. The barbers have long leases and local licences. Before the tax, a haircut cost $30.
>
> Which way does the barber's price move, and who carries more?

> [!check]- Answer & Why  
> The barber's price is likely to **fall**, say to $26. The customer then pays $\$26 + \$5 = \$31$, only $1 more than before. The barber is $4 poorer on each haircut, and also loses any customers who still leave.
>
> The $26 is illustrative. What matters is the direction: customers can leave and barbers can't easily, so the burden shifts to barbers even though the law charged customers.

> [!question] 4. Spiral link: Compared to What?  
> "Boat-factory jobs fell 40% after the yacht tax, so the tax destroyed 40% of the jobs." What is wrong, and what would you need?

> [!check]- Answer & Why  
> It compares **after with before**. The right comparison is **with the tax against without the tax, at the same time**. The recession would probably have cut some jobs anyway.
>
> You would need a believable estimate of the no-tax path, for example from a similar untaxed business, checked for buyers switching into it. The error does not show that the tax did *nothing*. It shows that 40% is not yet a measure of its effect.

---

### Retention Anchors

**Primitives**

- **Statutory incidence:** whom the law names.
- **Economic incidence:** who ends up poorer than in a no-tax world.
- **Tax shifting:** the burden moving through a price, wage or rent.

**Causal chain**

- Tax → someone changes behaviour → price, wage or rent moves → burden lands.
- Harder to change → tends to carry more.
- Deal disappears → people can be hurt with no tax collected.

**Refuted**

- ✗ "The legal payer bears it." Check what both sides can do.
- ✗ "A tax on the rich stays with the rich." Their choices reach the people who sell to them and work for those sellers.
- ✗ "It fell after the tax, so the tax did all of it." Compare with the no-tax path.

## The Tax Wedge

## The Tax Wedge

### Advance Organizer

**Where you are.** Chapter 1 asks who really pays a tax. You have seen that the law can name one payer while the market puts the cost on another. Now you will calculate where the cost lands.

**What you need first:**

- **From "The Law Picks One Payer, the Market Another":** *statutory incidence* is who the law tells to pay, *economic incidence* is who actually ends up poorer, and *tax shifting* is moving that cost to someone else through a changed price.
- **From "Who Buys, Who Sells, and at What Price":** each buyer has a highest price they will pay, each seller has a cost (the lowest price they will accept), and the *market-clearing price* makes the number of willing buyers equal the number of willing sellers.

**The path.** First you need **two prices**, because one number cannot show both what a buyer pays and what a seller keeps once there is a tax. Then you can measure the **gap** between them. Only then can you test whether it matters **who gets the bill**.

All markets and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> Seven people might each buy one lunch box, and seven stalls might each sell one.
>
| Buyers' highest prices | $10, $9, $8, $7, $6, $5, $4 |
| --- | --- |
| **Sellers' costs** | **$2, $3, $4, $5, $6, $7, $8** |
>
> Without a tax, the price is $6 and 5 boxes are sold. The city now charges **$2 on every box sold** and sends the bill to the stalls.
>
> 1. What will a buyer pay: $6, $7, or $8?
> 2. If the city billed buyers instead, would buyers end up worse off, better off, or the same?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **$7.** At $8 only 3 people will buy. A stall would keep $8 − $2 = $6, so 5 stalls would want to sell. Two stalls would be left without customers, which pushes the price down.
> 2. **The same.** The bill changes which price is written on the sign. It does not change what buyers finally pay or what sellers finally keep. You will show both results below.

### Concrete-to-Abstract Model

#### Step 1: The market without a tax

Count who is willing at each price. Someone who exactly breaks even is counted as willing.

| Price | Willing buyers | Willing sellers | Result |
| --- | --- | --- | --- |
| $5 | 6 | 4 | Too few boxes |
| **$6** | **5** | **5** | **Clears** |
| $7 | 4 | 6 | Too many boxes |

This is a **competitive** market: we treat it as having many buyers and sellers, none able to set the price alone. The seven on each side are a small stand-in.

#### Step 2: Split the price in two

This tax is a **per-unit tax**: a fixed amount of money on each item sold.

- **Buyer price** ($P_B$): everything the buyer hands over for one box, including any tax.
- **Seller price** ($P_S$): what the seller keeps from that box, after any tax.

With no tax, these are the same number, $6. With the tax, $2 of what the buyer hands over goes to the city before the seller can keep it.

#### Step 3: The wedge

The **tax wedge** is the gap the tax puts between the two prices:

$$
P_B - P_S = t
$$

Here $t$ is the tax per box, $2. Now search for the pair of prices, $2 apart, where buyers and sellers match. Buyers look at $P_B$. Sellers look at $P_S$.

| $P_S$ | $P_B = P_S + 2$ | Willing buyers | Willing sellers |
| --- | --- | --- | --- |
| $4 | $6 | 5 | 3 |
| **$5** | **$7** | **4** | **4** |
| $6 | $8 | 3 | 5 |

So 4 boxes are sold, buyers pay $7, and sellers keep $5. Compared with $6 before, buyers lose $1 per box and sellers lose $1 per box. The city collects $2 × 4 = $8.

Notice that the city collects on the **4 boxes still sold**, not the 5 sold before.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 530 345" role="img" aria-label="A two dollar tax wedge between the demand and supply lines at four lunch boxes">  
<title>The tax wedge (svg_diagram)</title>  
<rect x="0" y="0" width="530" height="345" fill="`#ffffff`" />  
<rect x="110" y="125" width="200" height="50" fill="`#fde7b0`" />  
<line x1="110" y1="300" x2="495" y2="300" stroke="`#222222`" stroke-width="1.5" />  
<line x1="110" y1="300" x2="110" y2="35" stroke="`#222222`" stroke-width="1.5" />  
<line x1="160" y1="50" x2="460" y2="200" stroke="`#1f5fbf`" stroke-width="3" />  
<line x1="160" y1="250" x2="460" y2="100" stroke="`#2e7d32`" stroke-width="3" />  
<line x1="110" y1="125" x2="310" y2="125" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="110" y1="150" x2="360" y2="150" stroke="`#999999`" stroke-dasharray="2 4" />  
<line x1="110" y1="175" x2="310" y2="175" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="310" y1="125" x2="310" y2="175" stroke="`#c62828`" stroke-width="6" />  
<circle cx="360" cy="150" r="4" fill="`#222222`" />  
<line x1="310" y1="95" x2="310" y2="120" stroke="`#c62828`" stroke-width="1" />  
<g font-family="sans-serif" font-size="12" fill="`#222222`">  
<text x="104" y="129" text-anchor="end">Buyers pay $7</text>  
<text x="104" y="154" text-anchor="end">No tax: $6</text>  
<text x="104" y="179" text-anchor="end">Sellers keep $5</text>  
<text x="310" y="90" text-anchor="middle" fill="`#c62828`">Wedge = $2</text>  
<text x="210" y="168" text-anchor="middle">City: $2 × 4 = $8</text>  
<text x="465" y="204" fill="`#1f5fbf`">Demand</text>  
<text x="465" y="100" fill="`#2e7d32`">Supply</text>  
<text x="160" y="316" text-anchor="middle">1</text>  
<text x="210" y="316" text-anchor="middle">2</text>  
<text x="260" y="316" text-anchor="middle">3</text>  
<text x="310" y="316" text-anchor="middle">4</text>  
<text x="360" y="316" text-anchor="middle">5</text>  
<text x="410" y="316" text-anchor="middle">6</text>  
<text x="460" y="316" text-anchor="middle">7</text>  
<text x="300" y="336" text-anchor="middle">Lunch boxes sold</text>  
<text x="110" y="25" text-anchor="middle">Price per box</text>  
</g>  
</svg>

*The lines smooth the two lists. The wedge fits where the gap from supply up to demand is exactly $2.*

**The same search with equations.** The lines are $Q = 11 - P_B$ for buyers and $Q = P_S - 1$ for sellers, where $Q$ is the number of boxes. Substitute $P_B = P_S + 2$:

$$
11 - (P_S + 2) = P_S - 1
$$

This gives $P_S = 5$, so $P_B = 7$ and $Q = 4$. It matches the table.

> [!question] Checkpoint  
> Keep the same lunch box lists, but make the tax $4. Find the quantity, $P_B$, and $P_S$. Say why buyers and sellers look at different prices.

> [!check]- Answer & Why  
> **3 boxes, $P_B$ = $8, $P_S$ = $4.** Three buyers will pay at least $8, and three sellers have costs of $4 or less.
>
> Buyers care about what leaves their pocket. Sellers care about what stays in theirs. The tax makes those two amounts differ by $4. If this was hard, redo the Step 3 table with a gap of 4.

#### Step 4: Move the bill

To **remit** a tax means to physically hand the money to the government. The **posted price** is the number on the sign, which is paid to the seller.

**If stalls remit,** each stall needs its cost plus $2. The asking prices become $4, $5, $6, $7, $8, $9, $10. The market clears at a posted price of **$7**, with 4 willing on each side.

**If buyers remit,** each buyer must save $2 of their limit for the city. The most they will pay the stall becomes $8, $7, $6, $5, $4, $3, $2. The market clears at a posted price of **$5**, with 4 willing on each side.

```mermaid
flowchart TD
    T["Tax of $2 per box"] --> S["Stalls remit"]
    T --> B["Buyers remit"]
    S --> S1["Posted price $7<br/>Stall sends $2 to city"]
    B --> B1["Posted price $5<br/>Buyer sends $2 to city"]
    S1 --> R["Same result<br/>Buyer pays $7, seller keeps $5<br/>4 boxes, city gets $8"]
    B1 --> R
```

This is **invariance to who remits**: in this competitive case, moving the bill leaves the quantity, the buyer price, the seller price, and the revenue unchanged.

**Why it must happen.** Take one buyer whose limit is $b$ and one seller whose cost is $c$. Call the posted price $P$.

| Who remits | Posted prices both accept | A trade is possible when |
| --- | --- | --- |
| Seller | $c + t \le P \le b$ | $b - c \ge t$ |
| Buyer | $c \le P \le b - t$ | $b - c \ge t$ |

The symbol $\le$ means "is no more than," and $\ge$ means "is at least." In both rows, the buyer must value the box above the seller's cost by enough to cover the tax. **Who carries the money to the city does not enter that test.** The posted price simply adjusts by the amount of the tax.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a $1 tax on juice

| Buyers' highest prices | $5.75, $5.50, $5.25, $5.00, $4.75 |
| --- | --- |
| **Sellers' costs** | **$2.75, $3.50, $4.25, $5.00, $5.75** |

The city puts a $1 tax on each cup, billed to sellers.

| Action | Result | Why this step |
| --- | --- | --- |
| 1. Clear the market with no tax | $5.00, 4 cups | You need a "before" to compare with |
| 2. Write the wedge | $P_B = P_S + 1$ | The tax separates paid from kept |
| 3. Find matching counts | $P_S$ = $4.25, $P_B$ = $5.25, 3 cups | 3 buyers and 3 sellers are willing |
| 4. Compare with before | Buyers +$0.25, sellers −$0.75 | This is the economic incidence per cup |
| 5. Check the sum | $0.25 + $0.75 = $1 | The two changes must fill the wedge |
| 6. Find revenue | $1 × 3 = $3 | Only cups actually sold are taxed |

> [!warning] Misconception 1: "A $1 tax raises the buyer's price by exactly $1"  
> Test it. A full $1 rise would make $P_B$ = $6.00. No buyer on the list will pay that, so sales would be zero, while sellers keeping $5.00 would still want to sell 4 cups. That price cannot last.
>
> Here the buyer price rises by only **$0.25**. The lunch box case split its tax equally, but this one does not. **Half each is not a rule either.** Find the split from both lists. The next unit explains what shapes it.

#### Faded practice: you finish it

> [!question] A $3 tax, billed to buyers
>
| Buyers' highest prices | $16, $14, $12, $10, $8, $6 |
| --- | --- |
| **Sellers' costs** | **$4, $5, $6, $7, $8, $9** |
>
> Done for you: without a tax, the price is **$8** and **5** units are sold.
>
> Your turn:
>
> 1. Rewrite the most each buyer will pay the seller: $13, __, __, __, __, __
> 2. Find the posted price and quantity.
> 3. Find $P_B$, $P_S$, each side's change, and revenue.
> 4. Predict the posted price if sellers remit instead.

> [!check]- Answer & Why
>
> 1. **$13, $11, $9, $7, $5, $3.** Each buyer holds back $3 for the city.
> 2. **Posted price $7, 4 units.** Four buyers will pay the seller at least $7, and four sellers have costs of $7 or less.
> 3. **$P_B$ = $10, $P_S$ = $7.** Buyers pay $2 more than before and sellers keep $1 less. Revenue is $3 × 4 = $12. The check is $2 + $1 = $3.
> 4. **$10.** The sign now includes the tax, but buyers still pay $10 and sellers still keep $7.

> [!warning] Misconception 2: "Bill the sellers, and sellers bear the tax"  
> In the faded example, the law names **buyers**, yet sellers lose $1 per unit because the posted price falls from $8 to $7. If the law named **sellers**, buyers would still lose $2 because the posted price would rise to $10.
>
> A changed posted price is how the cost moves. To judge incidence, compare $P_B$ and $P_S$ with the no-tax price. Reading the name on the bill is not enough.

### Exit Check (Production & Transfer)

> [!question] Judge this proposal  
> A council proposes a **$15 charge per room-night**, billed to hosts. A supporter says, "Guests will pay nothing." An opponent says, "Bill guests instead, so hosts pay nothing." Assume a competitive market.
>
| Guests' highest prices | $100, $95, $90, $85, $80, $75 |
| --- | --- |
| **Hosts' costs** | **$40, $50, $60, $70, $80, $90** |
>
> 1. Find the nights rented and the price before and after the charge.
> 2. Find the posted price under each billing plan.
> 3. In two or three sentences, explain to both speakers what is wrong with their claims.

> [!check]- Answer & Why
>
> 1. **Before:** $80 and 5 nights. **After:** 4 nights, guests pay $85, hosts keep $70. Guests pay $5 more and hosts keep $10 less. The city collects $15 × 4 = $60.
> 2. **Hosts billed:** $85. **Guests billed:** $70, plus $15 paid to the city.
> 3. A model explanation: "The charge puts a $15 gap between what guests pay and what hosts keep. The posted price adjusts to whoever sends the money, so both plans leave guests paying $85 and hosts keeping $70. Each group bears part of the cost under either plan."
>
> A complete answer links **wedge → price adjustment → same final prices**. If you only said "it's the same," revisit the pair test in Step 4.

### Retention Anchors

**Core primitives**

- **Buyer price** $P_B$: all the buyer pays.
- **Seller price** $P_S$: what the seller keeps.
- **Tax wedge:** $P_B - P_S = t$.
- **Remit:** hand the tax to the government.

**Causal chain**

Per-unit tax → gap between $P_B$ and $P_S$ → quantity and prices adjust until buyers and sellers match → compare with the no-tax price to see who bears it.

**Boundary conditions**

- Invariance was shown for a **competitive** market where the posted price is free to move, everyone accounts for the full tax, and the same tax is collected in full under either billing plan. Do not assume it beyond these conditions without further argument.
- The buyer's price rise is **not automatically** equal to the tax, or to half of it.
- Revenue is the tax per unit × the quantity sold **after** the tax.

**One line to keep:** the law chooses who sends the money; in this competitive case, the two lists and the size of the tax determine who bears it.

## Who Can Walk Away? Elasticity

## Who Can Walk Away? Elasticity

### Advance Organizer

You already know that a tax opens a **wedge**: a gap, equal to the tax, between what the buyer pays and what the seller keeps. You also know that the split does not depend on who **remits** the tax (physically hands the money to the government).

In *The Law Picks One Payer, the Market Another*, the burden could land away from the person the law named. This unit answers **what decides where it lands**.

```mermaid
flowchart LR
    A["Law names a remitter"] --> B["Tax opens a wedge"]
    B --> C["This unit: which side absorbs more?"]
    C --> D["Next: how the split is derived"]
```

**Refresher:** a percentage change is the change divided by the starting value, times 100.

> [!question] Entry Prediction  
> A town adds a $2 tax per item, handed in by sellers, to two goods that each cost $10:
>
> 1. Bottled iced tea, at a market full of other drinks.
> 2. A daily heart medicine with no replacement, paid for by patients.
>
> For which good does the **buyer's** price rise more? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **The medicine.** A tea drinker can buy water or juice instead. A patient has nothing to switch to. The person with somewhere else to go is harder to charge. Both taxes are the same size and handed in by sellers, so neither fact can explain the difference.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the hot parcel

Picture a buyer and a seller passing a hot **tax parcel**. At the tea market, the **buyer** stands before **many open doors** (water, juice, coffee). The **seller** is in a room with **one narrow exit**: a stall, stock and suppliers set up for tea. Both touch the parcel, but most of it stays with the one who cannot easily leave.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A buyer with many open doors lightly touches a hot parcel while a seller in a room with one narrow exit holds most of it.](Attachments/ch01_it03_v1.jpg)
*Both sides touch the tax, but the side with fewer ways out holds more of it (here, the seller).*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

**How the picture maps:** doors are **outside options**, meaning what you can do instead if the price turns against you. The parcel is the tax. The share in each pair of hands is each side's burden.

**Where it breaks:** nobody actually throws anything or decides who holds it. Prices move until the amount buyers want equals the amount sellers offer. Also, the roles are not fixed: with the medicine, the buyer is the one in the narrow room.

#### Representational: measuring the doors

"Many doors" needs a number. Economists ask: **when the price changes by some percentage, by what percentage does the quantity change?** That ratio is **price elasticity**.

$$
\text{price elasticity} = \frac{\%\ \text{change in quantity}}{\%\ \text{change in price}}
$$

For buyers, price and quantity move in opposite directions, so the ratio comes out negative. By convention we drop the minus sign and compare sizes.

| Size of the ratio | Name | Meaning |
| --- | --- | --- |
| More than 1 | **Elastic** response | Quantity changes by a bigger percentage than price |
| Less than 1 | **Inelastic** response | Quantity changes by a smaller percentage than price |
| Exactly 1 | The dividing line | The two percentages match |

Each side has its own elasticity. **Demand elasticity** describes buyers. **Supply elasticity** describes sellers.

#### Worked Example: the tea tax

The numbers are invented for practice. Before the tax, tea sells for $10 and 1,000 bottles are sold. The town plans a $2 tax. Earlier price changes, with everything else unchanged, showed:

- When buyers' price rose from $10 to $11, purchases fell from 1,000 to 700.
- When sellers' price fell from $10 to $9, bottles offered fell from 1,000 to 900.

**Step 1: Buyers' elasticity.** Quantity changed 30% and price changed 10%, so $30 / 10 = 3$. *Why:* percentages let us compare responses on the same scale.

**Step 2: Sellers' elasticity.** Quantity changed 10% and price changed 10%, so $10 / 10 = 1$. *Why:* the burden depends on both sides, so one number is never enough.

**Step 3: Check the doors.** Buyers have other drinks. Sellers have fewer easy alternatives. *Why:* this confirms the numbers make sense, and gives you a method when numbers are missing.

**Step 4: Predict.** Buyers respond more, so **sellers absorb more** of the $2.

**Step 5: Compare with the result.** The market settles at 850 bottles. Buyers pay $10.50 and sellers keep $8.50.

|  | Before | After | Burden per bottle |
| --- | --- | --- | --- |
| Buyer pays | $10 | $10.50 | $0.50 |
| Seller keeps | $10 | $8.50 | $1.50 |
| Wedge | $0 | $2 | $2 in total |

The sellers remit all $2 and bear $1.50 of it.

#### Faded Example: your turn

> [!question] Fish at the harbour  
> Fish costs $20 a kilo and 500 kilos are sold. A $3 tax per kilo is proposed. Buyers have chicken, eggs and beans. The boats are equipped only for fishing, and the harbour is the only nearby place to sell.
>
> - A 10% rise in buyers' price cuts purchases by 20%.
> - A 10% fall in sellers' price cuts the fish offered by 5%.
>
> (a) Compute both elasticities. (b) Label each elastic or inelastic. (c) Who absorbs more?

> [!check]- Answer & Why  
> (a) Buyers: $20 / 10 = 2$. Sellers: $5 / 10 = 0.5$.
>
> (b) Buyers are elastic. Sellers are inelastic.
>
> (c) **Sellers (the boats) absorb more.** They keep fishing and selling even when the price they receive drops, while buyers readily switch food. For instance, the market could settle with buyers paying $20.60 and boats keeping $17.60: the wedge is $3, and the boats bear $2.40 of it.

#### Abstract: the invariant rule

> **The side that responds more to price, because it has better outside options, absorbs less of the tax. The other side absorbs more.**

Use it in three moves:

1. List what **each side** can do instead.
2. Where you have data, compute each side's elasticity.
3. Compare the two. The side with the weaker escape takes the larger share.

```mermaid
flowchart TD
    A["List both sides' outside options"] --> B{"Which side responds more to price?"}
    B -->|Buyers| C["Buyer price rises less than seller price falls"]
    B -->|Sellers| D["Seller price falls less than buyer price rises"]
    C --> E["Sellers absorb more"]
    D --> F["Buyers absorb more"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why escape protects you

Take the tea market and test two extreme attempts at splitting the $2.

| Attempt | Buyers want | Sellers offer | What happens |
| --- | --- | --- | --- |
| Buyers pay $12, sellers keep $10 | 400 | 1,000 | Unsold tea pushes the price down |
| Buyers pay $10, sellers keep $8 | 1,000 | 800 | Shortage pushes the price up |
| Buyers pay $10.50, sellers keep $8.50 | 850 | 850 | The amounts match, so the price settles |

A small price rise drives many buyers to other drinks, so sellers cannot push much of the tax onto them. It takes a large price drop to make sellers offer much less, so more of the tax stays with them. **No bargaining skill or legal instruction is needed.** The need for the two quantities to match does the work.

#### Boundary conditions

- **Compare the two sides.** Buyers can be inelastic and still absorb *less*, if sellers are even more inelastic.
- **The tax's coverage decides which doors count.** A tax on one brand of rice leaves other brands as an escape. A tax on all rice closes that door.
- **An elasticity belongs to a price range.** It can differ at another starting price.
- **Scope here:** markets with many buyers and sellers, where prices are free to move.

#### Misconception 1: "Elasticity is how steep the line looks"

> [!question] Predict  
> On a straight demand line, every $1 price rise cuts purchases by 100 units. Is elasticity the same at a price of $2 (800 units) and at $8 (200 units)?

> [!check]- Answer & Why  
> **No.** At $2, a $1 rise is +50% in price and −12.5% in quantity, giving 0.25. At $8, it is +12.5% in price and −50% in quantity, giving 4. The steepness is identical, but the starting values differ.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img" aria-label="Same slope, different elasticity (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Same slope, different elasticity (svg_diagram)</title>  
 <line x1="70" y1="270" x2="500" y2="270" stroke="currentColor" />  
 <line x1="70" y1="270" x2="70" y2="20" stroke="currentColor" />  
 <line x1="70" y1="30" x2="470" y2="270" stroke="currentColor" stroke-width="2.5" />  
 <circle cx="150" cy="78" r="5" />  
 <circle cx="110" cy="54" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="390" cy="222" r="5" />  
 <circle cx="350" cy="198" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="170" y="66">Price 8 to 9: price +12.5%, quantity −50%</text>  
 <text x="170" y="83" font-weight="bold">Elasticity 4 (elastic)</text>  
 <text x="345" y="165">Price 2 to 3: price +50%,</text>  
 <text x="345" y="181">quantity −12.5%</text>  
 <text x="345" y="198" font-weight="bold">Elasticity 0.25 (inelastic)</text>  
 <text x="62" y="82" text-anchor="end">8</text>  
 <text x="62" y="226" text-anchor="end">2</text>  
 <text x="150" y="288" text-anchor="middle">200</text>  
 <text x="390" y="288" text-anchor="middle">800</text>  
 <text x="285" y="310" text-anchor="middle">Quantity</text>  
 <text x="20" y="150" text-anchor="middle" transform="rotate(-90 20 150)">Price</text>  
</svg>

**Repair:** steepness compares *units* (dollars and items). Elasticity compares *percentages*. Stretching a chart's axis changes how steep a line looks without changing anyone's behaviour.

#### Misconception 2: "Buyers of necessities can just cut back"

> [!question] Predict  
> A mayor says: "Tax cooking gas. Families can simply use less, so sellers will end up paying." Suppose families have no other way to cook. Do you agree?

> [!check]- Answer & Why  
> **No.** A necessity with no substitute is exactly what people *cannot* cut much. Their purchases barely fall when the price rises, so demand is inelastic. If sellers have better options than families do, **families absorb most of the tax**.

**Repair:** wanting to avoid a tax is not the same as being able to. Ask, "What would they do instead?" If the honest answer is "pay up or go without something essential", their escape is weak.

---

### Contrasting Cases

Each tax case starts at $10 and 1,000 units, with a $2 tax remitted by sellers.

|  | Iced tea | Heart medicine | Rainy day (**non-example**) |
| --- | --- | --- | --- |
| What changes | $2 tax | $2 tax | Rain; price stays the same |
| Buyers' options | Many drinks | Almost none | Stay home |
| Sellers' options | Fewer | Can supply other towns | Not the issue |
| Buyer elasticity | 3 | 0.25 | Cannot be computed |
| Seller elasticity | 1 | 1 | Cannot be computed |
| Buyer burden | $0.50 | $1.60 | No tax |
| Seller burden | $1.50 | $0.40 | No tax |

The rain may cut tea sales by 30%, but there is **no price change** to compare that with. A fall in quantity alone is not price elasticity.

> [!question] One product, two tax designs  
> Design A taxes only Brand X rice. Design B taxes all rice. Under which design can sellers of Brand X shift more of the tax to buyers?

> [!check]- Answer & Why  
> **Design B.** Under A, buyers can switch to untaxed brands, so demand for Brand X is highly responsive. Under B, switching brands no longer avoids the tax. Buyers have fewer outside options, so more of the tax can reach them.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using the word "elastic", explain why the side with better alternatives bears less of a tax.

> [!check]- Answer & Why  
> If that side's price worsens even slightly, many of them switch or stop trading. The other side cannot push much cost onto them without losing those trades. Prices have to settle where the amounts bought and sold match, so the price moves more for the side that is slower to leave.

> [!question] 2. Discrimination  
> For Good X, price rises from $4 to $5 and purchases fall from 100 to 90. For Good Y, price rises from $40 to $41 and purchases fall from 100 to 90. Which demand is elastic?

> [!check]- Answer & Why  
> **Good Y.** X has a 25% price rise and a 10% quantity fall, giving 0.4 (inelastic). Y has a 2.5% price rise and a 10% quantity fall, giving 4 (elastic). Both changed by $1 and 10 units, so unit changes alone would mislead you.

> [!question] 3. Novel transfer  
> A beach town proposes a nightly room tax, paid by guests at the front desk. Travellers can pick from many similar beach towns. The hotel buildings have no other practical use. (a) Who absorbs more? (b) What changes if every beach town adopts the same tax?

> [!check]- Answer & Why  
> (a) **Hotels absorb more**, even though guests hand over the money. Guests can go elsewhere, while hotels have weak alternatives to renting rooms. They must accept a lower price before tax to keep guests.
>
> (b) Guests lose the untaxed-town escape, so their demand responds less and **their share rises**. Whether it exceeds the hotels' share depends on how their remaining options compare, such as holidays abroad, inland trips or staying home.

> [!question] 4. Spiral link  
> Think back to the law naming one payer while the market picked another. A new law says "the seller shall pay". What must you find out before saying who bears it?

> [!check]- Answer & Why  
> Find out **each side's outside options**, ideally measured as elasticities. The legal wording tells you who remits. It does not tell you how easily either side can leave, so it does not tell you the split.

---

### Retention Anchors

**Primitives**

- **Price elasticity:** percentage change in quantity divided by percentage change in price, compared by size.
- **Elastic / inelastic:** size above 1 / below 1.
- **Outside options:** what each side can do instead.

**Causal edges**

- Better outside options → stronger response to price → smaller share of the tax.
- Weaker outside options than the other side → larger share of the tax.
- Wider tax coverage → fewer untaxed escapes.

**Refuted**

- ✗ "Steep means inelastic." Compare percentages, not the look of the line.
- ✗ "Buyers of necessities can just cut back." Weak substitutes make cutting back hard.
- ✗ "The remitter is the bearer." The relative ability to walk away sets the split.

**Next:** you can now say *which* side bears more. The next unit derives *how much* more.

## Deriving the Burden Split

## Deriving the Burden Split

### Advance Organizer

A city announces a $1.00 levy on every bag of charcoal. The ordinance says **sellers must pay it**. A councillor says buyers are therefore protected. A vendor says the fair guess is half each. You will be able to settle this with a calculation.

**Goal:** starting from "quantity wanted equals quantity offered," derive how a small per-unit tax splits between buyers and sellers, check the result, and rebuild it from a blank page.

**What you already have**

- **The tax wedge:** a per-unit tax  opens a gap between the price buyers pay () and the price sellers keep (), so .
- **Elasticity and outside options:** the side that can more easily walk away reacts more strongly to a price change.
- **Reading formulas:** ask what each symbol stands for, then what happens when one gets bigger or smaller.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Pass-through rate** (, "rho") | The rise in the buyers' price divided by the tax. A rate of 0.75 means a $1.00 tax raises what buyers pay by $0.75. |
| **Burden-share formula** | A rule that predicts each side's share from the two elasticities |
| **Limiting cases** | Extreme inputs used to test whether a formula behaves sensibly |

**Two elasticities, both written as positive numbers**

- : the percentage **fall** in quantity wanted when the buyers' price rises 1%.
- : the percentage **rise** in quantity offered when the sellers' price rises 1%.

**When this procedure applies:** a small tax on each unit, many buyers and many competing sellers, and a price that is free to move until the market clears.

> [!question] Entry Prediction  
> Before the levy, charcoal costs $10 a bag and 2,000 bags sell each day. For buyers, . For sellers, . Sellers must hand the $1.00 to the city.
>
> How much will the price buyers pay rise: $0, $0.25, $0.50 or $0.75? Write down your choice and one reason.

> [!check]- Answer & Why  
> **$0.75.** The law names sellers, but that only says who sends the money. Buyers react less strongly to price (0.5) than sellers do (1.5), so buyers have the weaker exit and take the larger share.
>
> If you chose $0, you followed the legal label. If you chose $0.50, you assumed an even split. If you chose $0.25, you gave the larger share to the side that reacts more. The next section tests these guesses.

### Conceptual Why + Worked Example

#### Concrete: try every split and see which one works

The wedge fixes the **total** at $1.00. It does not say how to divide it. The market does that: the quantity buyers want must again equal the quantity sellers offer. (All numbers here are invented for teaching.)

| Buyers' price rises | Sellers' price falls | Bags wanted | Bags offered | Wanted minus offered |
| --- | --- | --- | --- | --- |
| $0.00 | $1.00 | 2,000 | 1,700 | 300 short |
| $0.25 | $0.75 | 1,975 | 1,775 | 200 short |
| $0.50 | $0.50 | 1,950 | 1,850 | **100 short** |
| $0.75 | $0.25 | 1,925 | 1,925 | **0, market clears** |
| $1.00 | $0.00 | 1,900 | 2,000 | 100 unsold |

To check one row, take the 50/50 split. A $0.50 rise is 5\% of $10, so bags wanted fall by , to 1,950. A $0.50 fall is also 5%, so bags offered fall by , to 1,850. Buyers want 100 more bags than sellers will bring, which pushes the price up further. **An even split does not clear this market.**

#### Representational: the wedge, cut unevenly

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" width="100%" role="img" aria-label="A 1.00 tax wedge: buyers' price rises from 10.00 to 10.75 and sellers' price falls from 10.00 to 9.75">  
<title>The 1.00 wedge, split (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="280" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="15" fill="`#1a1a1a`">  
<text x="320" y="26" text-anchor="middle" font-weight="bold">The 1.00 wedge, split (svg_diagram)</text>  
<rect x="260" y="55" width="100" height="135" fill="`#f4c7a1`" />  
<rect x="260" y="190" width="100" height="45" fill="`#b7d3f2`" />  
<line x1="245" y1="55" x2="375" y2="55" stroke="`#1a1a1a`" stroke-width="2" />  
<line x1="245" y1="190" x2="375" y2="190" stroke="`#1a1a1a`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="245" y1="235" x2="375" y2="235" stroke="`#1a1a1a`" stroke-width="2" />  
<text x="235" y="60" text-anchor="end">Buyers now pay 10.75</text>  
<text x="235" y="195" text-anchor="end">Old price 10.00</text>  
<text x="235" y="240" text-anchor="end">Sellers now keep 9.75</text>  
<text x="390" y="127">Buyers bear 0.75</text>  
<text x="390" y="218">Sellers bear 0.25</text>  
<text x="320" y="265" text-anchor="middle">Buyer elasticity 0.5, seller elasticity 1.5</text>  
</g>  
</svg>

#### The causal chain

```mermaid
flowchart TD
    A["Tax opens a wedge: pB - pS = t"] --> B["Buyers react to pB: quantity wanted falls"]
    A --> C["Sellers react to pS: quantity offered falls"]
    B --> D["Market clears: the two quantity changes are equal"]
    C --> D
    D --> E["Solve for the change in pB"]
    E --> F["Pass-through = eS / (eS + eD)"]
    F --> G["Check with numbers, then with extremes"]
```

#### Abstract: the full derivation beside the numbers

Start with no tax, one price  and quantity . The symbol  means "change in."

**Step 1. Write the wedge as changes.**

*Why:* both prices started at , so the gap between their changes is the new gap between the prices. With the numbers: .

**Step 2. Write how each side's quantity changes, as a share of .**

*Why:* elasticity times the percentage price change gives the percentage quantity change. The minus sign says that buyers want less when their price rises.

**Step 3. Require the market to clear.**

*Why:* the two quantities started equal and must end equal, so they must change by the same share. Multiply both sides by :

**Step 4. Substitute and solve.**

From Step 1, . So:

*Why:* we had two unknown price changes and two facts (the wedge and market clearing), which is enough to pin down both.

The sellers take the rest:

**Step 5. Plug in and check.**

Buyers pay $10.75 and sellers keep $9.75. Wanted: . Offered: . They match, at 1,925 bags.

#### Read the formula: your share uses the *other* side's elasticity

The buyers' share has  on top. The sellers' share has  on top. Step 3 shows why:

The two products must be equal. The side with the **larger** elasticity must therefore have the **smaller** price change. A small price move is enough to change its quantity by as much as the other side's.

This rules out two tempting rules:

- **"It is 50/50 unless the law says otherwise."** An even split happens when . The law's choice of who remits does not enter the formula.
- **"The more elastic side bears more."** The more elastic side bears **less**, because it has the better way out.

#### Limiting cases: test the extremes

| Extreme | What  becomes | Does it make sense? |
| --- | --- | --- |
| : buyers purchase the same amount despite a price change |  | Buyers cannot walk away, so they pay it all |
| : sellers offer the same amount despite a price change |  | Sellers cannot walk away, so they absorb it all |
| extremely large | Close to 1 | Sellers withdraw if their price drops much at all, so buyers pay |
| extremely large | Close to 0 | Buyers leave if their price rises much at all, so sellers pay |
| , above zero |  | Equal exits give equal shares |

Each of the first two rows assumes the other side's elasticity is above zero.

### Faded Example

A $2.00 levy is placed on each delivery of drinking water. This time **buyers** must pay it to the city, on top of the seller's listed price. Before the levy, the price is $20, there are 600 deliveries a week,  and .

**Step 1 (done):** . Here  is everything the buyer pays, **including the levy**.

**Step 2 (done):** wanted changes by . Offered changes by .

> [!question] Fill in Steps 3 to 5  
> 3. Write the market-clearing equation.  
> 4. Find , then  and .  
> 5. Check both quantity changes. What price will the seller **list**?

> [!check]- Answer & Why  
> **Step 3:** , because both quantities must change by the same share.
>
> **Step 4:** . So , and .
>
> **Step 5:** wanted: . Offered: . Both give 582 deliveries.
>
> **Listed price: $18.50.** The buyer adds $2.00 and pays $20.50 in total.
>
> **The trap:** the listed price *fell* by $1.50, which can look as if the levy made water cheaper. Always measure pass-through with the buyer's all-in price. Buyers remit the whole $2.00 but bear only $0.50.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Large tax and curved demand or supply | Elasticity can change as price moves | Treat the formula as an approximation. With straight-line demand and supply, using elasticities at the starting point, it is exact. |
| A tax already exists | and  start at different values, so Step 3 cannot cancel a shared | Redo Step 2 using each side's own starting price |
| The price is not free to move to where the market clears | Step 3 may be false | Do not apply the formula |
| Sellers can set prices with little competition | The model of competing sellers does not describe them | This derivation does not cover the case |
| Elasticities describe a different market | Leaving one district's sellers is easier than leaving all sellers in a country | Match the elasticities to exactly what is taxed |
| Both elasticities are zero | : many price splits clear the market | The model alone cannot predict the split |

**A sign error to catch:** if you enter  as  in this version of the formula, you get , or 150% pass-through. Here both elasticities go in as positive numbers. In this competitive model, with those signs,  must lie between 0 and 1.

**What the formula leaves open:** it says who bears the price burden. It does not say whether the tax is a good idea.

### Exit Check (Unassisted Problem & Transfer)

Cover everything above before you begin.

> [!question] Unassisted problem: rebuild, then calculate  
> A per-unit levy of $5 applies to a good priced at $50, with 500 units sold. Buyers' elasticity is 0.9 and sellers' is 0.6.
>
> First derive  in symbols, starting from the wedge and market clearing. Then find both new prices and the new quantity.

> [!check]- Answer & Why  
> **Derivation:**  and . Substituting gives , so .
>
> **Numbers:** . Buyers pay $52 and sellers keep $47.
>
> **Check:** wanted: . Offered: . The new quantity is 482.
>
> Sellers bear 60% because they react less than buyers here.

> [!question] Transfer: a subsidy  
> A government offers households $4 for each water filter they buy and says the money "goes to households." Before the subsidy, a filter costs $40 and 1,000 are sold. Buyers' elasticity is 2.0 and sellers' is 0.5. A subsidy makes the sellers' price exceed the buyers' net price: .
>
> (a) How much of the $4 do households gain?  
> (b) In a different market, a study finds that a $4 subsidy lowered the buyers' net price by $3 compared with what it would otherwise have been. What does this imply about ?

> [!check]- Answer & Why  
> **(a)** The wedge flips: . Market clearing is unchanged: . Solving:
>
> Households pay $39.20 net and sellers receive $43.20. Households gain only **$0.80, or 20\%**. Sellers gain $3.20. Quantity rises 4%, to 1,040. Paying households does not ensure that households keep the benefit.
>
> **(b)** . Since , the ratio is . Sellers react three times as strongly as buyers. This gives the ratio only, not either elasticity by itself. It also depends on a sound counterfactual baseline, meaning other causes of price changes have been separated out.

### Retention Anchors

**Decision triggers**

- "Sellers will pay this tax" or "this subsidy goes to households": ask who can more easily walk away.
- You see a new listed price: ask whether it includes the tax or subsidy.

**Rebuild it in five words**

| Word | Action |
| --- | --- |
| **Wedge** |  |
| **React** | Elasticity × percentage price change, for each side |
| **Match** | The quantity changes are equal |
| **Solve** |  |
| **Check** | Plug in numbers and test the extremes |

**Invariants (facts that stay true within this model)**

- Buyer share plus seller share equals 1.
- buyers' price change  sellers' price change, ignoring signs.
- Changing who remits does not change the split.

**Common traps**

- Assuming 50/50.
- Giving the more elastic side the larger share.
- Reading the legal taxpayer as the person who bears the burden.
- Using the listed price when it excludes the tax.

## Short Run, Long Run, and Prices of Assets

## Short Run, Long Run, and Prices of Assets

### Advance Organizer

You can already split a tax between buyers and sellers by asking who can more easily walk away. That answer describes one moment in time. This unit adds two ideas:

1. **Time.** People and money find ways to leave, so the burden can move.
2. **Asset prices.** An **asset** is something you own that keeps paying you, such as land or a building. A tax on future payments can hit today's owner all at once, through a lower sale price.

**Two refreshers:**

- **Burden split (ch01.it04):** buyers bear $\frac{E_S}{E_S+E_D}$ of a tax and sellers bear $\frac{E_D}{E_S+E_D}$, where $E_S$ and $E_D$ are the supply and demand elasticities written as positive numbers.
- **Present value (ch00.it03):** at interest rate $r$, an amount $X$ received one year from now is worth $\frac{X}{1+r}$ today.

---

### Entry Prediction

> [!question] Commit before reading on  
> **A.** A town puts a new tax of $100 per month on every rental apartment. Landlords must send in the money. Who bears more of it in the first month? Who bears more ten years later?
>
> **B.** A town puts a permanent yearly tax on land. Five years later, the owner sells a plot. Does the new owner bear the tax?

> [!check]- Answer & Why  
> **A.** In the usual case, landlords bear most of it at first, because their buildings are already standing and cannot leave. Over the years, fewer new apartments get built, so more of the burden moves to renters.
>
> **B.** If buyers fully account for the tax, **no**. The new owner sends in the money but paid a lower price for the plot. The loss fell on whoever owned it when the news of the tax arrived.

---

### Intuition to Formalism (Concreteness Fading)

#### Case 1: The apartment tax (worked example)

A town has 10,000 apartments renting at $1,000 a month. The new tax is $100 a month, paid by landlords. These numbers are made up to show the mechanism. Demand elasticity stays at 0.9 throughout, so that only supply changes.

**Step 1: The first month.** The buildings already exist. A landlord earning a bit less still rents them out, because an empty apartment earns nothing. Supply barely responds: $E_S = 0.1$.

$$
\text{Renter share} = \frac{0.1}{0.1+0.9} = 10\%
$$

**Step 2: Ten years later.** Old buildings have worn out, and builders have chosen where to put new money. Some chose other towns or other projects. Supply now responds strongly: $E_S = 2.7$.

$$
\text{Renter share} = \frac{2.7}{2.7+0.9} = 75\%
$$

**Step 3: Turn shares into prices.**

|  | Before tax | Short run | Long run |
| --- | --- | --- | --- |
| Renter pays | $1,000 | $1,010 | $1,075 |
| Landlord keeps | $1,000 | $910 | $975 |
| Tax wedge | $0 | $100 | $100 |
| Apartments | 10,000 | 9,910 | 9,325 |

**Step 4: Check it.** In the long run, rent is up 7.5%, so renters want $0.9 \times 7.5 = 6.75\%$ fewer apartments. Landlords keep 2.5% less, so they supply $2.7 \times 2.5 = 6.75\%$ fewer. The two sides match.

The law never changed. The tax is still $100 and the landlord still sends it in. Only the time allowed for adjustment changed.

The long-run change is hard to see, because it consists largely of buildings that never appear.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Two views of one street. Over ten years the existing buildings remain, a planned building is never built, and more people queue to rent.](Attachments/ch01_it05_v1.jpg)
*Existing buildings cannot leave; money not yet spent on new ones can.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

#### Naming what you just saw

- **Short-run incidence** is who bears a tax before quantities have had time to adjust much. **Long-run incidence** is who bears it after they have.
- A **factor** is an input used to produce something. **Factor mobility** is how easily that input can leave for another use or place.

| Factor in rental housing | Can it leave within months? | Within many years? |
| --- | --- | --- |
| Money not yet spent on building | Yes | Yes |
| Existing building | Hardly | Partly (wears out, gets converted) |
| Land under the building | No, it cannot be moved | No, though it can get a new use |

As mobile factors leave, the burden settles on whoever is left with weaker options: renters who need to live there, and owners of things that cannot move.

#### Case 2: A tax on land (worked example)

Ana owns a plot. A farmer or shopkeeper pays her $5,000 a year to use it. The interest rate is 5%. Assume the payments and the rate stay the same forever, with the first payment one year from now.

**Step 1: Price the stream.** What bank deposit would pay you $5,000 every year forever? One of $100,000, because 5% of $100,000 is $5,000. You withdraw the interest and the deposit stays whole. So the present value of a yearly payment $R$ that never ends is:

$$
PV = \frac{R}{r} = \frac{5{,}000}{0.05} = 100{,}000
$$

**Step 2: Add the tax.** A permanent tax of $1,000 a year is announced. Land cannot be moved or manufactured, so supply does not shrink and the user's payment stays at $5,000. Ana now keeps $4,000.

**Step 3: Reprice.**

$$
P = \frac{5{,}000 - 1{,}000}{0.05} = 80{,}000
$$

**Step 4: Read the loss.** The price falls by $20,000. That equals the present value of all the future tax bills: $\frac{1{,}000}{0.05} = 20{,}000$.

**Step 5: Sell to Ben.** Ben pays $80,000 and keeps $4,000 a year. His return is $\frac{4{,}000}{80{,}000} = 5\%$, the same as the bank. Ben sends in the tax but is no worse off than if he had put his money elsewhere.

This is **capitalisation**: expected future taxes get built into an asset's price today.

#### The abstract rule

$$
\text{Fall in asset price} = \text{present value of the expected extra burden on its owner}
$$

For a permanent yearly burden $B$ starting next year, that is $\frac{B}{r}$. The burden $B$ is what the owner actually loses after any shifting, which may be less than the tax bill.

#### Your turn (faded examples)

> [!question] Faded 1: Land  
> A plot earns $9,000 a year, $r = 6\%$, and a permanent tax of $1,800 a year is announced. Find the price before, the price after, and the loss. Then check the return for a buyer at the new price.

> [!check]- Answer & Why  
> Before: $\frac{9{,}000}{0.06} = 150{,}000$. After: $\frac{7{,}200}{0.06} = 120{,}000$. Loss: $30,000, which matches $\frac{1{,}800}{0.06}$.
>
> Buyer's return: $\frac{7{,}200}{120{,}000} = 6\%$. The buyer earns the normal return, so the whole loss stayed with the earlier owner.

> [!question] Faded 2: Apartments  
> A tax of $80 a month has $E_D = 0.6$. Supply elasticity is 0.2 in the short run and 1.8 in the long run. How many dollars do renters bear in each?

> [!check]- Answer & Why  
> Short run: $\frac{0.2}{0.8} = 25\%$, or $20. Long run: $\frac{1.8}{2.4} = 75\%$, or $60. Supply became easier to withdraw while demand stayed the same, so more of the burden moved to renters.

---

### First-Principles Mechanism & Misconceptions

#### Why time moves the burden

A tax lowers what the seller keeps. Sellers respond only as fast as they can redirect their resources. A finished building is stuck; a builder's unspent money is not. Elasticity therefore depends on the time allowed, and incidence follows elasticity.

Time does not always push burden toward buyers. Renters also gain options over time, such as moving to another town, which raises $E_D$. The long-run split depends on how much **each** side's elasticity grows.

#### Misconception 1: "Incidence is fixed the day a tax starts"

- **Predict:** If renters bear $10 of the $100 in month one, this belief says they bear $10 in year ten.
- **Refute:** In the worked example they bear $75 in year ten, with no change in the law.
- **Repair:** Always attach a time horizon to an incidence claim. Also keep the legal payer separate from the bearer: the landlord sends in all $100 in both periods.

#### Misconception 2: "Each later buyer of taxed land bears the old tax afresh"

- **Predict:** Ben pays the $1,000 bill, so this belief says Ben is $1,000 a year worse off than a normal investor.
- **Refute:** Ben paid $80,000 and keeps $4,000, a normal 5% return. His discount of $20,000, left in the bank, earns exactly $1,000 a year, enough to cover the bill.
- **Repair:** Ask what the buyer **paid**, not only what the buyer **remits**.

A consequence follows. If the town repeals the tax after Ben buys, the price returns to $100,000 and Ben gains $20,000. Ana, who took the loss, gets nothing back.

#### Boundary conditions

The clean result of full capitalisation needs several things to hold:

- **The news matters, not the first bill.** Prices move when buyers come to expect the tax, which can be before it is law.
- **Delay shrinks the fall.** Bills that start years from now have a smaller present value.
- **Doubt shrinks the fall.** If buyers think the tax may be repealed, they discount it less heavily into the price.
- **Spending can offset it.** If the revenue pays for a road that raises what users will pay for the land, the price reflects both the tax and the road.
- **Rules can redirect it.** Where rent is capped by law but the cap rises with taxes, the tax may reach renters instead of the price.

#### What the real evidence says

The arithmetic above is solid within its assumptions. How completely real markets follow it is **disputed**.

- Studying a 2007 Danish local-government reform that raised land taxes in some places and cut them in others, Høj, Jørgensen and Schou found sale price changes consistent with full capitalisation. [savearchive.zbw.eu](https://savearchive.zbw.eu/bitstream/11159/1082/1/arbejdspapir_land_tax.pdf)
- A later working draft on the same reform, by Nielsson, Wroblewski and Yding (November 2024), found no effect on home prices. The authors argue that vacation homes confounded the earlier estimate, and suggest that Danish rent rules letting taxes pass to renters may explain their result. [ckwroblewski.github.io](https://ckwroblewski.github.io/research/LVT_draft.pdf)

**[Unverified]** I have not checked whether that draft was later revised or published. The practical lesson is to treat full capitalisation as a prediction to test. Where prices fall by less than $\frac{B}{r}$, later buyers do carry the part that was not priced in.

---

### Contrasting Cases

| Case | Can supply shrink? | What happens over time | Who is hit |
| --- | --- | --- | --- |
| Tax on rental buildings | Yes, slowly | Burden moves as building slows | Mostly owners first, more renters later |
| Tax on land value | Essentially no | Burden stays put | Owner when the news arrives, through price |
| Yearly fee on a legally capped number of permits | No, while permits stay worth holding | Same pattern as land | Permit holder when the news arrives |
| **Non-example:** one-time charge on whoever owns land today | Not relevant | No future bills follow the land | Today's owner pays directly; nothing to capitalise |

The non-example matters. A lower sale price comes from bills that **future owners expect to pay**. A charge that can never reach a buyer gives the buyer no reason to offer less.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why a landlord's share of a rental tax can fall over ten years while the law stays the same.

> [!check]- Answer & Why  
> At first the buildings are already there, so supply barely responds and owners absorb most of the tax. Over time, money that would have built or replaced apartments goes elsewhere. Fewer apartments push rents up. The key link is **factor mobility**: a greater ability to leave raises $E_S$, which moves burden to renters, provided demand elasticity does not rise just as much.

> [!question] 2. Discrimination  
> A growing town can tax either the land under houses or the house structures, raising the same money. Which tax is more likely to show up in higher rents ten years later, and why?

> [!check]- Answer & Why  
> The **structure tax**. Builders can build fewer or smaller structures, so the supply of housing space can shrink. They cannot make the existing land disappear, so under the standard assumptions the land tax stays with owners. "Both are property taxes" hides the difference that matters.

> [!question] 3. Novel transfer  
> A city allows only 500 taxi permits. Each earns its holder $12,000 a year beyond all costs, and $r = 8\%$. A permanent yearly permit fee of $2,400 is announced. Find the old and new permit prices. Who bears the fee? Would you expect fares to rise in the long run?

> [!check]- Answer & Why  
> Old price: $\frac{12{,}000}{0.08} = 150{,}000$. New price: $\frac{9{,}600}{0.08} = 120{,}000$. Holders at the announcement lose $30,000, and later buyers earn the normal 8%.
>
> Fares should not rise because of the fee. A permit still earns $9,600, so all 500 stay in use and the supply of rides does not shrink. A long time horizon shifts burden only if something can actually adjust. If the fee were more than $12,000, permits would be handed back and the answer would change.

> [!question] 4. Spiral link: elasticity and present value  
> Suppose land supply elasticity is exactly zero. Use the burden split and then present value to show what happens to a user's payment and to the land's price when a yearly tax $T$ is announced.

> [!check]- Answer & Why  
> The user's share is $\frac{0}{0+E_D} = 0$, assuming $E_D$ is above zero. The payment $R$ is unchanged, so the owner keeps $R - T$. The price goes from $\frac{R}{r}$ to $\frac{R-T}{r}$, a fall of $\frac{T}{r}$.
>
> Elasticity tells you **who** cannot walk away. Present value tells you **when** that person takes the loss: all at once, when the future becomes expected.

---

### Retention Anchors

**Primitives**

- **Short run / long run:** before and after quantities have had time to adjust.
- **Factor mobility:** how easily an input can leave for another use or place.
- **Capitalisation:** expected future burdens built into today's asset price.
- **Permanent burden $B$ from next year:** price falls by $\frac{B}{r}$.

**Causal edges**

- More time → more ways to leave → higher elasticity → burden can move.
- Fixed supply + expected tax → lower net income → lower price now.
- Buyer pays a lower price → later tax bills are offset.

**Refuted**

- ✗ "Whoever sends in the money bears the tax."
- ✗ "Incidence is settled on day one."
- ✗ "Every new buyer of taxed land suffers the old tax again."

## Firms Don't Bear Taxes, People Do

## Firms Don't Bear Taxes, People Do

### Advance Organizer

In ch01.it01 you saw that the law can name one payer while the market picks another. In ch01.it05 you saw that the split can change between the short run and the long run, and that an expected future tax can lower an asset's price today. This unit opens up the payer that sounds most like a dead end: **"the company."**

A company can send money to the government, but the loss has to land on people. There are three main groups behind a firm:

| Group | What they get from the firm | How a tax can reach them |
| --- | --- | --- |
| **Owners** (including shareholders) | Profit, meaning sales minus costs | Lower profit, lower share price |
| **Workers** | Wages and benefits | Lower pay, slower raises, fewer jobs |
| **Customers** | Goods and services | Higher prices |

This unit covers two business taxes:

- A **corporate income tax** is charged on a company's profit.
- A **payroll tax** is charged on wages. The law may bill the employer, the worker, or both.

**Tax shifting** means the bill moves from whoever sends the money to someone else, through a changed price or wage.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. German towns set their own tax on business profits. When a town raises it, how much of each €100 of burden lands on workers at the taxed firms: about €0, €10, €50 or €100?
> 2. Chile sharply cut the payroll taxes that firms paid. Did the gain go mainly to owners or to workers?

> [!check]- Answer & Why
>
> 1. About €50, according to the best-known study of this tax.
> 2. To workers, through higher wages.
>
> If you guessed that owners take nearly everything in both cases, you followed the legal bill. The market can move it. The rest of the unit shows how, and why this result does not carry over to every place.

---

### Intuition to Formalism

#### Concrete: a bread company and a profit tax

A bakery company has these yearly figures, in thousands of pesos. There is no tax at first. Then a 20% tax on profit arrives, and the firm adjusts. To keep things simple, it bakes the same number of loaves, uses the same hours of work and pays the same for flour and rent.

| Line | Before tax | After tax and adjustment |
| --- | --- | --- |
| Sales | 1,000 | 1,004 |
| Wages | 600 | 594 |
| Flour, rent, other costs | 300 | 300 |
| Profit before tax | 100 | 110 |
| Tax at 20% | 0 | 22 |
| Profit kept | 100 | 88 |

Work through it in order:

1. **Find the tax collected:** $0.20 \times 110 = 22$. Use the new profit, because that is what gets taxed.
2. **Customers:** they pay $1{,}004 - 1{,}000 = 4$ more for the same bread.
3. **Workers:** they receive $600 - 594 = 6$ less for the same work.
4. **Owners:** they keep $100 - 88 = 12$ less.
5. **Check:** $4 + 6 + 12 = 22$. Every peso of tax has come out of a person's pocket.

The owners' share is $12 / 22 \approx 55\%$, not 100%.

#### Representational: three ways out

```mermaid
flowchart TD
    T["Tax bill sent to the firm"] --> F{"Who cannot easily get away?"}
    F -->|"Buyers have few substitutes"| C["Customers: higher prices"]
    F -->|"Workers have few other jobs"| W["Workers: lower pay or fewer jobs"]
    F -->|"Money is stuck in the business"| O["Owners: lower profit and share value"]
    C --> S["The shares add up to the tax collected"]
    W --> S
    O --> S
```

#### Abstract: the rule

With quantities and other costs held fixed, and measured against the same firm without the tax:

$$
\text{Tax collected} = \text{Owners' loss} + \text{Workers' loss} + \text{Customers' loss}
$$

The firm is the route the money travels. The people with the weakest **outside options** (the next best thing they could do instead) tend to absorb more of it.

In real life, workers' pay often does not visibly fall. It can simply rise more slowly than it would have. That is still a loss against the **counterfactual baseline**, meaning what would have happened without the tax.

> [!question] Faded Example: finish the split  
> Before tax: sales 500, wages 300, other costs 150. A 25% profit tax arrives. Afterward: sales 504, wages 294, other costs 150, with the same quantities.  
> Find the tax collected and each group's loss.

> [!check]- Answer & Why
>
> - Old profit: $500 - 300 - 150 = 50$
> - New profit before tax: $504 - 294 - 150 = 60$
> - Tax: $0.25 \times 60 = 15$
> - Profit kept: $60 - 15 = 45$
> - Losses: customers 4, workers 6, owners $50 - 45 = 5$
> - Check: $4 + 6 + 5 = 15$
>
> Workers carry the largest piece here, although the law taxed profit.

---

#### Concrete: a payroll tax

A worker earns ₱22,000 a month with no payroll tax. A new 10% tax is billed to the **employer**, calculated on the wage. Here are three possible outcomes:

| Outcome | New wage | Tax (10%) | Employer's total cost | Worker loses | Employer pays extra |
| --- | --- | --- | --- | --- | --- |
| Fully shifted to worker | 20,000 | 2,000 | 22,000 | 2,000 | 0 |
| Partly shifted | 21,000 | 2,100 | 23,100 | 1,000 | 1,100 |
| Not shifted | 22,000 | 2,200 | 24,200 | 0 | 2,200 |

In every row, the worker's loss plus the employer's extra cost equals the tax. The gap between what the employer pays and what the worker is paid is the **tax wedge**.

"Employer pays extra" is still not a final answer. That extra cost can go on to owners through lower profit, or to customers through higher prices.

> [!question] Faded Example: the middle case  
> The wage was ₱44,000. A 10% employer payroll tax arrives and the wage settles at ₱42,000. Who bears what at this first step?

> [!check]- Answer & Why
>
> - Tax: $0.10 \times 42{,}000 = 4{,}200$
> - Worker loses: $44{,}000 - 42{,}000 = 2{,}000$
> - Employer's cost: $42{,}000 + 4{,}200 = 46{,}200$, which is 2,200 more than before
> - Check: $2{,}000 + 2{,}200 = 4{,}200$
>
> The worker bears $2{,}000 / 4{,}200 \approx 48\%$ even though the law billed only the employer. The 2,200 still has to be traced to owners or customers.

---

### First-Principles Mechanism & Misconceptions

#### Corporate income tax shifting

The key question is what each group can do to avoid a worse deal.

- **Short run:** the ovens and buildings are already in place. Owners cannot move them quickly, so they tend to absorb much of a new profit tax.
- **Long run:** a lower after-tax return leads owners to invest less here or move money elsewhere. With fewer or older machines, each worker produces less, and pay grows more slowly.
- **Prices:** if buyers can easily get the same good from an untaxed seller, the firm has little room to charge more.

German evidence puts a number on one case. Fuest, Peichl and Siegloch (2018, *American Economic Review*) used a 20-year panel of German municipalities with 6,800 tax changes in the local business tax. Towns that changed their rate could be compared with towns that did not. They estimated that about 51 percent of the burden, on average, passed to workers. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:108:y:2018:i:2:p:393-418)[blogs.lse.ac.uk](https://blogs.lse.ac.uk/businessreview/?p=19404)

Read this with two limits:

1. The other half was not all shown to fall on owners. Prices and land values are other possible landing places.
2. This is a **town** tax. A national tax gives firms and workers different escape routes, so "workers always bear half" does not follow.

#### Payroll tax shifting

In the simple market model, the split depends on **elasticity**, meaning how strongly each side responds to a change in pay:

$$
\text{Workers' share} = \frac{e_D}{e_D + e_S}
$$

Here $e_D$ is the elasticity of employers' demand for workers and $e_S$ is the elasticity of workers' supply of work, both written as positive numbers. The formula is meant for a small tax.

Suppose $e_D = 1.0$ and $e_S = 0.2$. Workers' share is $1.0 / 1.2 \approx 83\%$. Workers keep working even when pay drops a little, while employers cut back hiring more readily when costs rise. So most of the burden reaches workers.

#### Misconception 1: "Taxing corporations spares households"

> [!question] Predict  
> A politician says: "Raise the corporate tax. Companies will pay, so no family loses anything." What is wrong?

> [!check]- Answer & Why  
> **Refute:** every owner, worker and customer belongs to a household. In the German case, workers bore about half.
>
> **Repair:** say "this tax reaches households as owners, workers or customers, in shares that depend on who can get away." This does not settle whether the tax is good policy. It only tells you who pays.

#### Misconception 2: "The employer share always comes out of profits"

> [!question] Predict  
> If a payroll tax billed to employers falls sharply, will profits rise by the whole amount?

> [!check]- Answer & Why  
> **Refute:** not necessarily. In Chile, Gruber (1997) studied manufacturing firms around the privatization of social security. The average payroll tax rate in his sample fell from 30% to 5% over this six year period. He found the change went fully on wages, with no effect on employment. Workers gained, not profits.  
> [nber](https://www.nber.org/papers/w5053.bib)  
> **Repair:** the legal label "employer share" does not tell you where the money lands. The opposite slogan, "it always comes out of wages," also fails, as the Swedish case below shows.

---

### Contrasting Cases

Sweden cut the employer payroll tax rate from 31% down to 15% for workers aged 26 or younger. Saez, Schoefer and Seim (2019) found no effect on take-home wages of young workers relative to slightly older ones, and a 2–3 percentage point increase in youth employment. Firms with many young workers grew, earned more profit, and raised the wages of all their workers, young and old. [eml.berkeley.edu](https://eml.berkeley.edu/~saez/saez-schoefer-seimNBER17sweden.pdf)[aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20171937)

| Case | Tax change | What moved | Who was affected | Lesson |
| --- | --- | --- | --- | --- |
| **German towns** | Local business tax changes, mostly increases | Wages | Workers about half; others the rest | A profit tax can reach pay |
| **Chile** | Large payroll tax cut | Wages rose | Workers got essentially all the gain | An employer tax can be carried by workers |
| **Sweden** | Payroll tax cut for young workers only | Youth jobs, profits, firm-wide pay | Gain spread over several groups | The young did not simply pocket it |

Chile and Sweden both cut a payroll tax billed to employers, yet the results differed. The reforms differed in country, period and coverage. Sweden's covered one age group who often work beside older colleagues. The authors point to decisions inside firms as important. **[Inference]** Paying noticeably different wages by age may have been hard for those firms. The next unit examines where the simple model bends.

Both payroll cases are **cuts**. Using them to predict the effect of an increase is an extra assumption, not something they measured.

#### Non-example: little room to shift

A government announces a one-time, surprise tax on profits **already earned last year**, and everyone believes it will never recur.

Last year's prices and wages are already paid. The tax does not change the gain from selling one more loaf or hiring one more worker from now on. In the simple model, today's owners bear it. It is a limiting case: a company tax with essentially no shifting. If people expect it to happen again, this conclusion no longer holds.

---

### Exit Check

Answer from memory, in writing, before opening each answer.

> [!question] 1. Mechanism recall  
> Explain how a corporate profit tax could lower wages, even though no worker ever receives the tax bill.

> [!check]- Answer & Why  
> The tax lowers what owners keep from investing. Over time they invest less in the taxed place. Workers then have fewer or older tools, produce less, and get smaller raises. Workers who cannot easily move to an equally good job absorb more. The key links are **return, investment, productivity and pay**. "The firm passes it on" is too vague unless you name the price or wage that changes.

> [!question] 2. Discrimination  
> Which claim is sound?  
> A. "The employer sends the money, so the employer bears it."  
> B. "Wages did not fall in pesos, so workers bear nothing."  
> C. "Workers bear part of it if their pay ends up lower than it would have been without the tax."

> [!check]- Answer & Why  
> **C.** A confuses who remits with who bears. B compares with the past instead of the counterfactual baseline. Pay can rise from ₱22,000 to ₱22,500 and still be a loss if it would otherwise have reached ₱23,000.

> [!question] 3. Novel transfer  
> A country raises its profit tax on copper mines. The mines sell at a world price they cannot influence. The ore cannot move. Miners could find similar pay in construction. Who is likely to bear the tax now, and what could change later?

> [!check]- Answer & Why
>
> - **Customers:** very little, because the mines cannot raise the world price.
> - **Workers:** probably little, because they can leave for similar pay if mines offer less.
> - **Owners:** probably most, since the ore and equipment already there are stuck.
> - **Later:** owners may explore and build less, which can reduce demand for miners and local suppliers. Workers with fewer alternatives, such as those in a remote mining town, would then be more exposed.
>
> This is a reasoned forecast, not a measured result.

> [!question] 4. Spiral link: asset prices (ch01.it05)  
> A surprise, permanent tax increase will cut a company's after-tax profit by ₱8 million every year. Investors use an 8% interest rate. Assume nothing is shifted. What happens to the company's total share value, and who bears it?

> [!check]- Answer & Why  
> Share value falls by about $8 / 0.08 = 100$ million pesos, because ₱100 million at 8% would produce ₱8 million a year.
>
> The people who own the shares **when the news arrives** bear it. A later buyer pays a lower price, so writing the tax cheques later does not mean bearing the original loss. This is **capitalisation**: future payments are built into today's price.

---

### Retention Anchors

**Primitives**

- A firm can send a tax payment; people bear the loss.
- Behind the firm are owners, workers and customers.
- Compare each group with its no-tax baseline.
- Tax collected equals the sum of the losses when quantities and other costs are held fixed.

**Causal edges**

- Few substitutes for buyers → more room to raise prices
- Few outside options for workers → more room for lower pay
- Capital stuck in place → owners absorb more now
- Lower after-tax return → less investment → slower wage growth
- Expected permanent tax → lower share price today

**Refuted misconceptions**

- ~~Taxing corporations spares households.~~ It reaches them through profits, pay or prices.
- ~~The employer payroll share always comes out of profits.~~ Chile shows it can be carried in wages.
- ~~The split is the same everywhere.~~ Germany, Chile and Sweden show that setting matters.

## When the Simple Model Bends

## When the Simple Model Bends

### Advance Organizer

**Where you are.** This is unit 7 of the tax incidence chapter. You can already work out who bears a tax in a **competitive market**, one with so many sellers that none can set its own price.

**Two refreshers.**

- **Deriving the Burden Split:** the side with fewer outside options (the less elastic side) bears more of the tax.
- **Firms Don't Bear Taxes, People Do:** a firm's share ends up with its owners, workers or customers.

**The problem this unit solves.** The simple model rests on quiet assumptions: sellers compete, buyers notice the tax, everyone pays what they owe, and prices move freely in both directions. When one of these fails, the prediction can miss badly. You will learn to spot which one failed and revise your answer.

> [!question] Entry Prediction  
> France cut the tax on sit-down restaurant meals from 19.6% to 5.5%. This was a **value-added tax (VAT)**, which you can treat here as a percentage tax already included in the menu price.
>
> Did menu prices fall (a) by nearly the full tax cut, (b) by about half of it, or (c) by only a small part of it? Write down your choice and one causal reason.

> [!check]- Answer & Why  
> **(c).** Thirty months later, prices were down only 1.9%, far less than the cut allowed. A lower tax creates room for a lower price, but does not by itself force any seller to use that room. The next section measures the gap. [ipp](https://www.ipp.eu/?p=24572)

---

### Concrete-to-Abstract Model

#### Case 1: The French restaurant cut

Take a meal that costs €20 before tax.

|  | Menu price |
| --- | --- |
| Old rate, 19.6% | 20 × 1.196 = €23.92 |
| New rate, 5.5%, fully passed on | 20 × 1.055 = €21.10 |
| What a 1.9% fall gives | about €23.47 |

Full pass-through meant a fall of €2.82, or about 11.8%. The actual fall was about €0.45, so the **pass-through rate** was roughly $0.45 / 2.82 \approx 16\%$.

Where did the rest go? The researchers compared restaurants with similar service businesses that got no cut. Owners kept more than 55% of the benefit, while customers, employees and suppliers shared the remainder. The wedge from unit 2 shrank, but the buyer price barely moved. Most of the gap went to the seller side. [aeaweb](https://www.aeaweb.org/doi/10.1257/pol.20170504)

#### Case 2: The shelf tag

In a US supermarket, shelf prices left out a 7.375% sales tax, which was added at the register. Researchers added tags showing the tax-included price on about 750 products for three weeks. Demand for them dropped by 8% compared with untagged products. [federalreserve](https://www.federalreserve.gov/pubs/feds/2009/200911/index.html)

The tax had not changed. Only its visibility had. **Tax salience** means how noticeable a tax is at the moment you decide whether to buy.

<!-- tapestry-visual:start id=ch01.it07.v1 -->
![Two shelves with identical goods. One shows only a pre-tax price. The other also shows a tax-included price. Both lead to the same register charge.](Attachments/ch01_it07_v1.jpg)
*Same tax, same checkout total; only visibility at the shelf differs.*
<!-- tapestry-visual:end id=ch01.it07.v1 -->

Why does this matter for incidence? Buyers who overlook a tax keep buying almost as before, so sellers feel less pressure to lower the shelf price. Buyers then carry more of the tax than their reaction to ordinary price changes would suggest. The experiment measured purchases, not who finally paid. The burden step comes from the authors' theory, which concludes that when salience matters, economic incidence depends on statutory incidence. [dash.harvard.edu](https://dash.harvard.edu/entities/publication/73120378-a63f-6bd4-e053-0100007fdf3b)

#### Case 3: Diesel and the tax collector

US states differ in who must send diesel tax to the government: the filling station, or a supplier higher up the chain. The simple model says this cannot matter.

It did. Moving collection from stations up to suppliers substantially raised how much of the tax showed up in pump prices, and raised tax revenue too. The researchers concluded that the likely explanation was **evasion**, meaning some sellers were not paying tax they owed. [nber](https://www.nber.org/papers/w19410)

A station that skips the tax can charge less. When the tax is collected from a few large suppliers, skipping it gets harder. The tax actually gets paid, and pump prices reflect it.

#### The structure behind the cases

**The invariant:** the wording of a law does not move a burden by itself. It matters when it changes what people **notice**, what they **actually pay**, or what price they are **allowed to set**.

**When legal assignment matters: a blocked price.** Suppose a worker earns exactly the legal minimum wage and a new payroll tax arrives. If the law charges the worker, it comes out of the worker's pay. If the law charges the employer, the employer cannot cut the wage below the minimum to shift it back. The cost must go elsewhere: to owners, customers, or reduced hiring and hours.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the only ferry

**Market power** means a seller can raise its price without losing all its customers. A town has one ferry. Each passenger costs the operator €20 to carry. At price $P$, the number of daily passengers is $100 - P$. A €10 tax per ticket is charged to the operator.

**Step 1: State the competitive benchmark.** With many ferries, each able to carry any number at €20 each, price would go from €20 to €30. *Why:* sellers with nothing to spare per ticket must pass on the whole tax.

**Step 2: Find the lone ferry's best price before tax.** Profit is (price − cost) × passengers.

| Price | Passengers | Profit before tax |
| --- | --- | --- |
| €50 | 50 | 30 × 50 = €1,500 |
| €60 | 40 | 40 × 40 = **€1,600** |
| €70 | 30 | 50 × 30 = €1,500 |

*Why:* a sole seller chooses its price by trading a fatter **margin** (price minus cost per ticket) against fewer riders.

**Step 3: Repeat with cost at €30.**

| Price | Passengers | Profit with tax |
| --- | --- | --- |
| €60 | 40 | 30 × 40 = €1,200 |
| €65 | 35 | 35 × 35 = **€1,225** |
| €70 | 30 | 40 × 30 = €1,200 |

**Step 4: Read the incidence.** The price rises €5 on a €10 tax, so pass-through is 50%. *Why:* passing on all €10 would drive away too many riders who still earn the operator money.

**Do not turn 50% into a rule.** It comes from this straight-line demand. If demand had a shape that made the best price always double the unit cost, a €10 tax would raise the price by €20, or 200% pass-through. Under market power, the burden-share formula from unit 4 is no longer enough.

#### Faded step 1

> [!question] A bigger tax  
> The same ferry now faces a €20 tax, so cost per passenger is €40. Compare prices of €65, €70 and €75. Which does it pick, and what is the pass-through rate?

> [!check]- Answer & Why
>
| Price | Profit |
| --- | --- |
| €65 | 25 × 35 = €875 |
| €70 | 30 × 30 = **€900** |
| €75 | 35 × 25 = €875 |
>
> It picks €70. The price is €10 above the untaxed €60, on a €20 tax: **50%**. Demand has the same shape, so the same rule of response applies.

#### Misconception repair 1: "A cut reaches buyers just as a rise does"

It need not. France later raised the restaurant rate twice.

**Worked check for 2012.** The rate went from 5.5% to 7%, and prices rose 0.75%. Full pass-through would be $1.07 / 1.055 - 1 \approx 1.42\%$. So about $0.75 / 1.42 \approx 53\%$ was passed on, compared with about 16% for the cut. [cepr](https://cepr.org/voxeu/columns/assessing-incidence-value-added-taxes)

> [!question] Faded step 2: the 2014 rise  
> The rate rose from 7% to 10%, and prices rose 1.14%. Find the pass-through rate using the same method. [voxeu](https://voxeu.org/article/assessing-incidence-value-added-taxes)

> [!check]- Answer & Why  
> Full pass-through is $1.10 / 1.07 - 1 \approx 2.80\%$. The rate is $1.14 / 2.80 \approx 41\%$. This is again far above the 16% for the cut.
>
> The authors divide by the change in percentage points and report 38%. Their conclusion points the same way: prices responded 4 to 5 times more to the rises than to the cut. [ipp](https://www.ipp.eu/?p=9095)

This is **asymmetric price adjustment**: prices respond by different proportions to rises and cuts. It is not only a French restaurant story. A study of many goods across European countries found that prices usually rise after VAT increases but generally do not drop after cuts. [voxeu](https://voxeu.org/article/assessing-incidence-value-added-taxes)

Market power alone does **not** explain it. Remove the ferry's €10 tax and its best price returns neatly from €65 to €60. Partial pass-through and asymmetry are different things. [Speculation] Price habits or customers watching rises more closely than missed cuts might contribute, but these cases do not establish the cause.

#### Misconception repair 2: "Who remits can never matter"

The claim is true under its assumptions: everyone sees the tax, everyone pays it, and prices can adjust. Diesel broke the second. The minimum wage example breaks the third. Shelf tags show the importance of the first.

The opposite slogan, "whoever the law names pays," is also wrong. A diesel supplier who sends in the money can still pass it down to drivers. **Ask what the legal design changes, then trace the price.**

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A ticket costs €50. A temporary tax cut lowers it to €49. When the old tax rate returns, it rises to €53. A minister says, "The tax is back where it started, so buyers are too." Explain the error. Would market power alone account for this pattern?

> [!check]- Answer & Why  
> Buyers now pay €3 more than at the start, although the tax rate is the same. The cut was passed on weakly and the restoration strongly, which is asymmetric adjustment. This assumes nothing else, such as costs or demand, changed.
>
> Market power alone is not enough. It can explain why less than the whole tax is passed on, but in the ferry model, reversing the tax also reverses the price.

> [!question] 2. Apply it to a new case  
> A city taxes short room rentals. Thousands of small hosts must send in the money, and many do not. The council proposes making two booking websites collect it. An adviser says, "This cannot affect guests, because only the collector changes." Predict the effect on guest prices and tax revenue, and name the failed assumption.

> [!check]- Answer & Why  
> Expect tax revenue to rise and guest prices to rise, at least on average. The failed assumption is that everyone already pays. Hosts who skipped the tax could charge less. Collection through the websites closes much of that gap.
>
> How much prices rise still depends on the outside options of guests and hosts, and on the websites' market power. Some hosts may absorb much of the tax. If all hosts had already paid, and guests saw the same total price, changing the collector would give little reason for prices to move.

---

### Retention Anchors

**Core ideas**

- **Pass-through under market power:** a price-setting seller's response depends on demand's shape as well as elasticity. It can be below or above 100%.
- **Tax salience:** a tax people overlook affects their choices differently from one they see.
- **Asymmetric price adjustment:** measure rises and cuts separately.
- **When legal assignment matters:** check whether it changes visibility, actual payment or a price's freedom to move.

**Causal links**

- Weak notice of a buyer-side tax → less pressure on sellers → more burden on buyers.
- Harder-to-skip collection → more tax paid → more of it reflected in price.
- Binding wage floor → wage cannot fall → the employer's charge cannot be shifted to that wage.

**Boundaries**

- The simple invariance result still works when its assumptions hold.
- A tax cut is permission for a lower price, not a guarantee of one.
- One country's pass-through number is evidence about that setting, not a constant to copy elsewhere.

**Next:** you will make a complete incidence call on your own.

## Your Incidence Call, Unaided

## Your Incidence Call, Unaided

### Advance Organizer

**Goal.** You will take a proposal you have never seen and write down who is likely to end up paying (or gaining), soon and later, and what would prove you wrong.

**What you need**

- **Short run vs. long run:** in the short run some things are stuck, such as buildings or contracts; in the long run they can move, and expected future costs can show up today in the price of an asset (something you own, like land or a shop).
- **When the simple model bends:** sellers with power over price, hidden charges, prices that rise more easily than they fall, and wages that cannot adjust can all change the result.
- **Compared to what?** An effect is measured against what would have happened without the policy (the **baseline**).

**When to use this.** Use it whenever someone proposes to add, cut or change a tax, fee, levy (another word for a compulsory charge) or subsidy (a tax run backwards: the government pays in).

This unit joins two earlier ideas into one written routine: the law picks one payer and the market may pick another, and the side that **can't walk away** carries more.

### The Incidence Audit: Six Lines

An **incidence audit** is a short written record of your call. ("Incidence" means where the burden or benefit finally lands.)

```mermaid
flowchart TD
    A["1. Legal payer: who sends the money?"] --> B["2. The change, against a baseline"]
    B --> C["3. Short run: who cannot leave yet?"]
    C --> D["4. Long run: what can move now?"]
    D --> E["5. Assumptions behind the call"]
    E --> F["6. Observation that would overturn it"]
    F --> G{"Later: was it observed?"}
    G -->|Yes| H["Revise the call and find the failed assumption"]
    G -->|No| I["Keep the call, still provisional"]
```

> [!question] Entry Prediction  
> A city announces that landlords must pay $100 a month for every rented flat. The mayor says, "Tenants will not pay a cent. The law puts this on owners."
>
> Is the mayor right next month? In ten years? Write one sentence for each before opening.

> [!check]- Answer & Why  
> **Next month: mostly right, but not because of the law.** The flats already exist and cannot be withdrawn quickly. Owners were already charging what the market would bear, so they are likely to absorb most of the charge.
>
> **In ten years: probably not.** Owners and builders can now build less, convert flats to other uses or invest elsewhere. With fewer flats than there would otherwise have been, rents are higher, and tenants carry part of the charge.
>
> Two traps are hiding here. **Naming the legal payer does not answer the question**, and **one verdict need not hold at every time horizon**.

### Why Each Line Is There

| Line | What you write | Why it matters |
| --- | --- | --- |
| 1. Legal payer | Who must send the money | It is your starting point, **not your answer** |
| 2. Change and baseline | What changes, how big, compared with what | Prices move for many reasons |
| 3. Short run | Who gains or pays while things are stuck | Those who can't leave absorb more |
| 4. Long run | Who gains or pays once things can move | Outside options grow with time |
| 5. Assumptions | What must be true for lines 3 and 4 | It shows where your call is weak |
| 6. Overturning observation | What result would change your mind | It makes the call testable |

In lines 3 and 4, end with **people**: customers, workers, owners, suppliers, landowners. "The company pays" is unfinished, because a company's money belongs to or comes from people.

### What Counts as Overturning Evidence

**Evidence that would overturn the call** is a specific result, written down *before* you see it, that your verdict says should not happen. A useful one has four parts:

1. **A quantity** you can measure, such as a price or a wage.
2. **A comparison** with something similar that the policy did not touch.
3. **A date** by which to look.
4. **A line** that separates "my call survives" from "my call fails."

"I'm wrong if the policy doesn't work" has none of these. "I'm wrong if, within two years, meal prices fall by more than half the full amount, relative to similar services" has all four.

### Worked Example: France's Restaurant Tax Cut

**The case.** In July 2009 France cut the value-added tax on sit-down restaurant meals from 19.6% to 5.5%. A value-added tax (VAT) is a sales tax that businesses collect and send to the government. Here, treat it as a percentage built into the menu price. [cepr](https://cepr.org/article/assessing-incidence-value-added-taxes)

First, we write the audit as a forecaster might have just before the change. This forecast is a teaching reconstruction.

**Line 1. Legal payer:** the restaurant.  
*Why:* it sends the VAT in. This does not tell us who gains from the cut.

**Line 2. Change and baseline:** take a meal priced at €10 before tax.

$$
\text{Old price} = 10 \times 1.196 = €11.96 \qquad \text{New price if fully passed on} = 10 \times 1.055 = €10.55
$$

$$
\frac{11.96 - 10.55}{11.96} \approx 11.8\%
$$

*Why:* this gives the yardstick for **full pass-through**, meaning diners get the whole cut. The tax rate fell 14.1 percentage points, but the menu price would fall only about 11.8 percent. The baseline is what happens to prices of similar services with no tax change.

**Line 3. Short run:** owners keep most of it.  
*Why:* menus are slow to change, and diners may not notice that a tax built into the price has fallen.

**Line 4. Long run:** diners get most of it.  
*Why:* new restaurants can open, and competition should push prices down.

**Line 5. Assumptions:** restaurants compete for customers, entry is fairly easy, and diners compare prices.

**Line 6. Overturning observation:** "If after two years prices are down by less than half of 11.8% (about 5.9%), relative to similar services, my long-run line is wrong."

#### Now check the forecast

- In the first month, meal prices fell only 1.4%. [cepr](https://cepr.org/voxeu/columns/assessing-incidence-value-added-taxes)
- Thirty months on, they were down only 1.9%. On our meal that is about €0.23 of a possible €1.41, a pass-through of about 16%. [halshs.archives-ouvertes.fr](https://halshs.archives-ouvertes.fr/halshs-02520828)
- The published study finds that owners kept more than 55 percent of the cut, with diners, employees and suppliers sharing the rest. An earlier version put the owners' share at 41 percent, so treat exact shares with care. [aeaweb](https://www.aeaweb.org/doi/10.1257/pol.20170504)[nber](https://www.nber.org/system/files/working_papers/w23848/w23848.pdf)

**Verdict on our audit.** The short-run line survives. The long-run line **fails its own test**: 1.9% is far short of 5.9%.

So we revise: "Owners remain major gainers after two and a half years." We also reopen line 5. The easy-competition assumption is suspect, since the researchers' evidence suggested competition did not directly shape the split. Thirty months may still not be the full long run. [cepr](https://cepr.org/voxeu/columns/assessing-incidence-value-added-taxes)

Two more lessons:

- Restaurant owners had signed an agreement to share the gain equally among customers, workers and themselves. The result was different. A promised split, like a legal one, does not fix the economic split. [halshs.archives-ouvertes.fr](https://halshs.archives-ouvertes.fr/halshs-02520828)
- When VAT later went back up, restaurants raised prices four to five times as much as they had lowered them. Do not assume a tax rise is a tax cut run in reverse. [cepr](https://cepr.org/voxeu/columns/assessing-incidence-value-added-taxes)

### Faded Example: A Hotel Night Levy

A beach town will charge **hotels** $6 per room per night. Rooms now cost $120. Nearby towns offer similar holidays.

Use the burden-share formula for a competitive market, where $E_s$ is the price elasticity of supply and $E_d$ is that of demand (both written as positive numbers):

$$
\text{Guests' share} = \frac{E_s}{E_s + E_d}
$$

Assume $E_d = 1.5$. Assume $E_s = 0.3$ in the short run and $4.5$ in the long run, when buildings can be converted to other uses.

> [!question] Fill the missing lines
>
> 1. Legal payer: the hotels.
> 2. Change and baseline: $6 a night, compared with similar towns that have no levy.
> 3. Short run: guests pay $____ of the $6, and the hotel side bears $____.
> 4. Long run: guests pay $____, and the hotel side bears $____. Which people on the hotel side are most stuck?
> 5. Assumptions: ____
> 6. Overturning observation (quantity, comparison, date, line): ____

> [!check]- Answer & Why  
> **3. Short run:** $0.3 / (0.3 + 1.5) = 1/6$. Guests pay **$1** and the hotel side bears **$5**. The rooms are already built, while tourists can go to the next town.  
> *Check:* the room price becomes $121, and the hotel keeps $121 - 6 = \$115$.
>
> **4. Long run:** $4.5 / (4.5 + 1.5) = 0.75$. Guests pay **$4.50** and the hotel side bears **$1.50**. Supply can now shrink. What remains tends to fall on whatever is hardest to move, especially **owners of the land**. Staff who can easily find similar work elsewhere bear little.  
> A hotel sold right after the announcement should fetch less, so **today's owner** takes the expected future losses in one hit.
>
> **5. Assumptions:** many competing hotels, the elasticity values above, guests see the full price, and staff have other job options.
>
> **6. One good answer:** "If within six months the room price rises by $4 or more, relative to similar towns, my short-run call that hotels bear most is wrong." Other lines work if they have all four parts.

### Boundary Conditions and Failure Modes

The six lines still help in these cases, but the simple formula or a quick verdict can mislead.

| Warning sign | What can break | What to do |
| --- | --- | --- |
| A few sellers control the market | Pass-through can be below or even above 100% | Don't rely on the competitive formula |
| The charge is hidden or easy to miss | Buyers may react less than the formula assumes | State what buyers actually see |
| A tax is cut instead of raised | Prices may fall less than they rose | Audit each direction separately |
| A wage sits at the legal minimum | It cannot fall, so who legally pays can matter | Trace prices, hours, jobs and profits |
| Contracts fix prices or wages | The legal payer may bear it until renewal | Date your short run |
| Something else changes at the same time | A before-and-after comparison misleads | Find an untouched comparison group |

Your audit gives a **likely** call, not a measurement. If you have no evidence on who can walk away, say so in line 5.

### Exit Check: Unassisted

> [!question] Problem: A Wage Levy  
> A government proposes a new levy of 5% of wages, sent in entirely by domestic employers. Audit it for two groups:
>
> - **Software developers**, who can easily switch to remote jobs with foreign employers that the levy does not cover.
> - **Cleaners** paid exactly the legal minimum wage.
>
> Write all six lines before opening.

> [!check]- Answer & Why  
> **1. Legal payer:** domestic employers, for both groups.
>
> **2. Change and baseline:** 5% of wages, compared with similar workers or firms not covered, or the earlier trend if no good comparison exists.
>
> **3. Short run:** for both groups, employers (their owners) are likely to bear much of it. Developers' contracts are already set, and cleaners' wages cannot legally fall. Some may move into prices quickly.
>
> **4. Long run:**
>
> - *Developers:* they can walk away, so employers can't easily cut their pay relative to the baseline. The cost is likely to stay on the employer side and move on to owners, customers or others who can't leave.
> - *Cleaners:* their cash wage is blocked from falling. The cost may reach customers through prices, owners through profits, or cleaners through fewer hours or jobs. If the minimum wage later rises more slowly than it otherwise would, cleaners bear part that way.
>
> **5. Assumptions:** remote jobs really are available, the minimum wage is enforced, and you know roughly whether cleaning firms' customers can do without the service.
>
> **6. Overturning observation, developers:** "If after two years their pay is about 5% lower than that of comparable uncovered developers, my call that they escape is wrong."  
> **Cleaners:** "If after two years prices, hours and jobs match the comparison group, then the cost has not visibly reached customers or cleaners, and owners are the likely bearers. If hours fall clearly, cleaners are bearing more than a wage figure shows."
>
> **Why:** the same legal rule gives different answers because the two groups have different options.

> [!question] Novel Case: A Childcare Voucher  
> Every family with a child in childcare will receive a $100 monthly voucher. All childcare centres compete. Places are limited by rooms and trained staff now, but new centres can open later.
>
> Assume $E_d = 0.75$, with $E_s = 0.25$ in the short run and $3$ in the long run. Who gains, and when? Would paying the $100 to centres instead change the answer? Name your overturning observation.

> [!check]- Answer & Why  
> **Legal receiver:** families. This is not the same as who gains.
>
> **Short run:** families' share is $0.25 / (0.25 + 0.75) = 25\%$, or **$25**. Fees rise by about $75, so a family's cost after the voucher falls by only $25. The other **$75** goes to the supply side: owners, and possibly staff or landlords.
>
> **Long run:** $3 / (3 + 0.75) = 80\%$. Families gain **$80** and the supply side **$20**, because new places can now open.
>
> **Paying centres instead:** in this simple competitive model, the split is the same. It could differ if families don't see the subsidy, fee rules block price changes or sellers have market power.
>
> **Overturning observation:** "If within six months fees rise by less than $30 relative to a similar area without vouchers, my claim that providers capture most is wrong." This line sits well below the predicted $75, so crossing it would be a serious miss.
>
> **Why it transfers:** for a subsidy, ask the same question as for a tax. Who can expand, leave or switch? The side that can adjust less takes more of the gain.

### Retention Anchors

**Decision triggers**

- Hear "X will pay"? Write "X sends the money," then ask who can walk away.
- Hear one verdict? Ask, "Over what period?"
- Hear "businesses pay"? Name which people: owners, workers, customers, suppliers or landowners.

**Invariants** (things to hold on to)

- In a simple competitive market, changing who legally sends the money does not change the final split.
- The side that can adjust less bears more of a tax and gains more from a subsidy.
- The two shares of a charge add to 100% in the two-sided formula.

**Error traps**

- Treating the legal payer as the answer.
- Copying the short-run verdict into the long run.
- Confusing percentage points of tax with a percentage change in price.
- Writing an overturning test with no comparison, date or line.
- Explaining away a failed forecast instead of revising an assumption.

**Six-word recall:** payer, change, soon, later, assumptions, overturn.

## Chapter 1 Synthesis: Who Really Pays? Tax Incidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Law names who sends the money<br/>(statutory incidence)"] --> B["Tax creates a wedge<br/>buyer price minus seller price = tax"]
    B --> C["Buyers and sellers change behaviour"]

    T["More time"] --> O["More outside options"]
    O --> E["Higher elasticity"]
    E -->|"more elastic side bears less"| D["Price, wage or rent moves"]
    C --> D
    C --> L["Some deals disappear<br/>(loss with no tax collected)"]

    M["Complications: market power,<br/>low visibility, collection, wage floor,<br/>rises and cuts behaving differently"] -->|"can change pass-through"| D

    D --> P["Burden reaches people:<br/>customers, workers, owners,<br/>suppliers, landowners"]
    F["Fixed supply and an expected lasting tax"] --> G["Asset price falls now<br/>(capitalisation)"]
    G --> P

    L --> Q["Economic incidence:<br/>who is worse off than with no tax"]
    P --> Q
```

### Side-by-Side Discrimination Table

| Do not confuse | First idea: use it when... | Second idea: use it when... | Failure mode |
| --- | --- | --- | --- |
| **Statutory vs economic incidence** | Asking who legally owes or sends the tax | Asking who ends up poorer | Treating the name in the law as the answer |
| **Elasticity vs slope** | Comparing *percentage* responses | Describing how a line is drawn in price and quantity units | "It looks steep, so it must be inelastic" |
| **Short run vs long run** | Buildings, machines, jobs or habits cannot yet adjust | People and capital have had time to move | Carrying the first verdict forward forever |
| **Simple competitive split vs market power** | Many buyers and sellers take the market price | A seller can choose its price | Assuming pass-through can never exceed 100% |
| **Tax revenue vs total burden** | Counting money collected: tax × quantity *after* tax | Counting all losses, including deals that no longer happen | Treating revenue as the whole cost |
| **Current owner vs later buyer** | The person held the asset when the lasting tax became expected | The person bought after the price had already fallen | Counting the same tax as a fresh loss for the new buyer |
| **Before-and-after vs no-tax comparison** | Describing what happened over time | Judging what the tax caused | Blaming the tax for every price or wage change |
| **Percentage points vs percent price change** | Stating how a tax *rate* changed | Stating how the amount paid changed | "Tax fell 10 points, so price should fall 10%" |

For the simple competitive case, with elasticities taken as sizes:

$$
\text{Buyer share}=\frac{E_S}{E_S+E_D}\qquad \text{Seller share}=\frac{E_D}{E_S+E_D}
$$

### Interleaved Practice Set

> [!question] Problem 1: The lobbyist's fix  
> In a competitive market, the no-tax price is €100 and 1,000 units are sold. Demand elasticity is 0.5 and supply elasticity is 2. Both curves are straight lines, and the elasticities are measured at the no-tax point. A tax of €10 per unit is sent in by sellers.
>
> 1. Find the buyer price, seller price, quantity and revenue.
> 2. A lobbyist says that making buyers send the tax would protect sellers. Is this right?

> [!check]- Answer & Why  
> **1.** Buyer share is $2/(2+0.5)=80\%$.
>
> - Buyers pay **€108** in total.
> - Sellers keep **€98**.
> - The buyer price rises 8%, so quantity falls by $0.5\times8\%=4\%$, to **960 units**.
> - Check the seller side: $2\times2\%=4\%$.
> - Revenue is $10\times960=$ **€9,600**.
>
> **2.** No. Under the competitive-market conditions, the listed price would become €98 and buyers would add €10. They still pay €108 and sellers still keep €98.
>
> Revenue is also not the whole loss: 40 units are no longer traded, and the gains from those deals disappear.

> [!question] Problem 2: The farm that changes hands  
> Farmland earns €5,000 a year and sells for €100,000. The interest rate is 5%. A permanent tax of €500 a year, starting next year, is announced unexpectedly. The land's supply and pre-tax rent stay fixed.
>
> Ana owns the land at the announcement and then sells it to Ben. Ben will send in every future tax payment. Who bears the tax? Would you give the same answer for a tax on new tractors?

> [!check]- Answer & Why  
> The land price falls by $500/0.05=$ **€10,000**, to €90,000.
>
> **Ana bears the burden.** Ben pays less for the land, and earns €4,500 on €90,000, which is still 5%. His tax payments are offset by the lower purchase price.
>
> **Tractors need a different analysis.** More can be built, or fewer. Over time, makers can cut production or switch to other goods. That can move more of the burden to farmers through tractor prices, and perhaps onward to others. The exact split depends on both sides' options, so you cannot copy the land result.

> [!question] Problem 3: "Pay still went up"  
> A new charge equal to 5% of pay is placed on employers. A year later, specialists' pay has risen from 100 to 102. At very similar firms without the charge, it rose from 100 to 104. A minister says, "Pay went up, so workers bear nothing."
>
> The same firm also employs cleaners at a legal minimum wage that binds. What do you conclude for each group?

> [!check]- Answer & Why  
> **Specialists:** the minister used the wrong baseline. If the other firms show the no-tax path, specialists are about 2 units of pay worse off, despite their raise. The charge is $5\%\times102=5.1$, so they carry roughly **40%** of it per worker. This counts pay only and relies on the comparison being a good one.
>
> **Cleaners:** their cash wage cannot fall below the minimum. The adjustment may instead reach jobs, hours, benefits, customers or owners. An unchanged hourly wage does not prove that cleaners escape.
>
> **Over time:** if the charge lowers the return on investment, firms may invest less, which can slow later wage growth.

> [!question] Problem 4: The half-hearted price cut  
> A sales tax on haircuts falls from 20% to 10%. The price before tax is €100, so the shelf price is €120. After the cut it is €117. Assume it would otherwise have stayed at €120.
>
> An earlier rise from 10% to 20% had moved the price from €110 to €119, again with nothing else changing. What happened, and what can you not yet conclude?

> [!check]- Answer & Why  
> Full pass-through of the cut would give a price of €110, a fall of about **8.3%**, not 10%.
>
> The actual fall is €3 out of a possible €10, so pass-through is **30%**. The earlier rise had pass-through of €9 out of €10, or **90%**.
>
> This is **asymmetric price adjustment**: the rise reached customers much more than the cut did. It does not fit a simple model in which the same conditions work equally in both directions.
>
> It does **not** by itself prove market power or show what causes the gap. You would need to check whether demand or costs differed between the two episodes, how much competition salons face, and whether prices fall further later.

### Novel Transfer Challenge

> [!question] The city of 200 food carts  
> A city allows exactly 200 food carts. Each needs a permit, and permits can be bought and sold. All 200 are in use, and a permit sells for €30,000.
>
> The city unexpectedly announces a permanent fee of €600 a year per permit, starting next year. The interest rate is 6%. A councillor says, "Vendors will just add it to meal prices, so customers will pay."
>
> 1. Make your own incidence call, covering current permit holders, future buyers and customers.
> 2. State one finding that would make you revise it.
> 3. Would your answer necessarily hold for a fee charged on **each meal**?

> [!check]- Answer & Why  
> **1. Current permit holders bear the fee, under the stated setup.**
>
> - The permit price falls by $600/0.06=$ **€10,000**, to about €20,000.
> - A later buyer sends in the fee but has been compensated by the lower purchase price.
> - The yearly fee does not change the cost of selling one more meal. With all 200 carts still operating under the same conditions, meal supply and prices should not change.
>
> This assumes that the permit keeps a positive value, the fee is expected to last, and vendors were already charging the price that served them best.
>
> **2. A possible overturning test:** within one year of the first payment, meal prices rise at least 2% more than in a similar city without the fee, or some permits fall idle. The 2% line is a chosen test threshold. Either result would call for another look at the assumptions, after checking for other causes such as higher food costs.
>
> **3. No.** A per-meal fee raises the cost of each extra sale. It can change prices and the number of meals sold, so customers, vendors and suppliers may share it. If the carts are already at full capacity, the result can differ again. Ask what can adjust, and over what period.


# What a Tax Costs Beyond the Money It Raises

## Bricked-Up Windows

## Bricked-Up Windows

### Advance Organizer

Chapter 1 asked **who** bears a tax. This chapter asks **how much** it costs them altogether, and whether the treasury receives all of it.

The one tool you need from earlier is the **tax wedge**: a tax opens a gap between what the buyer pays and what the seller keeps, equal to the tax on each unit.

By the end, you should be able to look at a tax proposal and separate two things: money that **changes hands**, and value that **disappears**.

> [!question] Entry Prediction  
> Around 1750, an English house with fewer than 10 windows paid no window tax. A house with 10 paid 6 pence on **every** window.
>
> A family would like 10 windows but builds 9, so the treasury collects no window tax from them. What does the tax cost this family: nothing, or something? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Something.** They give up a window they wanted, with its light and air, only because of the tax.
>
> Suppose (made-up figure) the 10th window was worth 40 pence a year to them beyond what it cost to build and keep. Having it would trigger 60 pence of tax, so they skip it. They lose 40 pence of value, and the treasury gains nothing from that loss.

---

### Intuition to Formalism

#### Step 1: The concrete case

England introduced a tax based on a home's number of windows in 1696 and repealed it in 1851. Windows were a rough stand-in for how valuable a house was, and an assessor could count them from the street. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

People did not simply pay. Owners boarded up windows or built houses with very few, and some homes had whole floors without any, with serious harm to health. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A Georgian brick house with some windows bricked up. A cutaway compares a bright room behind a glazed window with a dim room behind a sealed one.](Attachments/ch02_it01_v1.jpg)
*The sealed opening sends nothing to the treasury, yet the room behind it has lost its light.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

In the picture, the **glazed window** is one the tax can count. The **bricked-up window** pays nothing, but the **dim room** behind it is a real loss. (A blank window on an old house is not proof by itself, since some were built that way for symmetry.)

#### The rule people were reacting to

The schedule in force from 1747 to 1757 looked like this (12 pence = 1 shilling): [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

| Windows in the house | Charge on **each** window | Example bill |
| --- | --- | --- |
| Fewer than 10 | nothing | 9 windows: 0 |
| 10 to 14 | 6 pence | 10 windows: 60 pence |
| 15 to 19 | 9 pence | 15 windows: 135 pence |
| 20 or more | 1 shilling (12 pence) | 20 windows: 240 pence |

Use one-more-unit reasoning. Going from 9 windows to 10 does not add 6 pence to the bill. It adds **60 pence**, because all ten windows become taxable.

If the tax changed behaviour, houses should pile up just **below** each jump. Records for 493 homes in the town of Ludlow show exactly that: [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

| Just below a jump | Share of homes | One window fewer | One window more |
| --- | --- | --- | --- |
| **9 windows** | 18.4% | 3.9% | 4.6% |
| **14 windows** | 16.6% | 6.0% | 1.8% |
| **19 windows** | 7.1% | 3.4% | 0.7% [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax) |

Could builders simply have liked 9 windows? Here is the test. In 1761 the tax was extended to houses with 8 or 9 windows. In a later sample of 170 houses, the pile-up appeared at 7 windows, with 28.2% of homes there. The crowd moved when the rule moved. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

> **New term: behavioural response to tax.** Any change in what people do **because of** the tax, compared with what they would have done without it: buying less, making less, switching, redesigning or relocating.

#### Step 2: The trade list

Now strip the idea down to a list you can count. All figures here are made up.

Five households could each hire a cleaner for one Saturday. **Willingness to pay** is the most the household would pay. **Cost** is the least the cleaner would accept, counting fare, time and what else she could be doing.

A job is worth doing when willingness to pay exceeds cost. The difference is the **gain**, which the price splits between the two of them.

The government now charges **₱100 per job**. A job survives only if its gain can cover that ₱100.

**Worked example**

| Job | Willingness to pay | Cost | Gain without tax | Happens with ₱100 tax? | Treasury gets | Household + cleaner keep | Vanishes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | ₱700 | ₱400 | ₱300 | Yes | ₱100 | ₱200 | ₱0 |
| B | ₱650 | ₱420 | ₱230 | Yes | ₱100 | ₱130 | ₱0 |
| C | ₱600 | ₱450 | ₱150 | Yes | ₱100 | ₱50 | ₱0 |
| D | ₱560 | ₱480 | ₱80 | **No** | ₱0 | ₱0 | **₱80** |
| E | ₱520 | ₱500 | ₱20 | **No** | ₱0 | ₱0 | **₱20** |
| **Total** |  |  | **₱780** | 3 of 5 | **₱300** | **₱380** | **₱100** |

1. **Find the baseline.** Without the tax, all five jobs happen and create ₱780 of gain.
2. **Test each job.** D's gain of ₱80 is smaller than ₱100, so no price can satisfy both sides.
3. **Count the money collected.** Three surviving jobs × ₱100 = ₱300.
4. **Count what nobody gets.** The gains from D and E, ₱80 + ₱20 = ₱100.
5. **Check the books.** ₱380 + ₱300 + ₱100 = ₱780.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" aria-label="Without tax, households and cleaners keep all 780 pesos. With a 100 peso tax, they keep 380, the treasury gets 300, and 100 vanishes.">  
<title>Where the ₱780 of gains goes (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="250" fill="`#ffffff`" />  
<text x="40" y="26" font-family="sans-serif" font-size="16" font-weight="bold" fill="`#111111`">Where the ₱780 of gains goes (svg_diagram)</text>  
<text x="40" y="58" font-family="sans-serif" font-size="13" fill="`#111111`">No tax</text>  
<rect x="40" y="66" width="600" height="48" fill="`#1f5f99`" />  
<text x="340" y="95" font-family="sans-serif" font-size="14" fill="`#ffffff`" text-anchor="middle">Households + cleaners keep ₱780</text>  
<text x="40" y="142" font-family="sans-serif" font-size="13" fill="`#111111`">₱100 tax per job</text>  
<rect x="40" y="150" width="292" height="48" fill="`#1f5f99`" />  
<rect x="332" y="150" width="231" height="48" fill="`#2e7d4f`" />  
<rect x="563" y="150" width="77" height="48" fill="`#fdecea`" stroke="`#a32020`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="186" y="179" font-family="sans-serif" font-size="14" fill="`#ffffff`" text-anchor="middle">Still kept: ₱380</text>  
<text x="447" y="179" font-family="sans-serif" font-size="14" fill="`#ffffff`" text-anchor="middle">Treasury: ₱300</text>  
<text x="601" y="179" font-family="sans-serif" font-size="14" fill="`#a32020`" text-anchor="middle">₱100</text>  
<text x="447" y="220" font-family="sans-serif" font-size="13" fill="`#2e7d4f`" text-anchor="middle">moved</text>  
<text x="601" y="220" font-family="sans-serif" font-size="13" fill="`#a32020`" text-anchor="middle">gone</text>  
</svg>

> **New term: transfer.** Money that leaves one party and arrives with another. The ₱300 is lost to households and cleaners but still exists in the treasury.

> **New term: deadweight loss.** Gains that would have existed without the tax, do not happen with it, and reach **nobody**. Here it is ₱100. It is also called *excess burden*.

#### Step 3: The general rule

For each possible trade, with a tax of $t$ per trade:

$$
\text{trade survives if} \quad \text{willingness to pay} - \text{cost} \ge t
$$

(At exact equality the two sides are indifferent; we count the trade as happening.) Then:

$$
\text{loss to buyers and sellers} = \text{transfer to treasury} + \text{deadweight loss}
$$

In the list, households and cleaners lost ₱400 in order for the treasury to receive ₱300.

> [!question] Your turn (faded example)  
> Four tutoring sessions could happen. A tax of **₱90 per session** is proposed.
>
| Session | Willingness to pay | Cost |
| --- | --- | --- |
| W | ₱500 | ₱250 |
| X | ₱420 | ₱300 |
| Y | ₱390 | ₱330 |
| Z | ₱370 | ₱340 |
>
> Find (1) which sessions survive, (2) the transfer, (3) the deadweight loss, and (4) what students and tutors still keep.

> [!check]- Answer & Why  
> Gains are W ₱250, X ₱120, Y ₱60 and Z ₱30, for ₱460 in all.
>
> 1. **W and X survive**, because their gains are at least ₱90.
> 2. **Transfer:** 2 × ₱90 = **₱180**.
> 3. **Deadweight loss:** ₱60 + ₱30 = **₱90**. These are the gains of the sessions that never happen, **not** ₱90 of tax on each.
> 4. **Kept:** (₱250 − ₱90) + (₱120 − ₱90) = **₱190**.
>
> Check: ₱180 + ₱90 + ₱190 = ₱460.

---

### First-Principles Mechanism & Misconceptions

#### Why value disappears

A trade needs a price that both sides accept. Take job D. The household will pay at most ₱560, and the cleaner needs at least ₱480.

With a ₱100 wedge, the household's price must be ₱100 above what the cleaner keeps. If the cleaner keeps ₱480, the household must pay ₱580, which is too much. No deal is possible, so nothing is collected.

```mermaid
flowchart TD
    A["Tax opens a gap between buyer price and seller price"] --> B{"Is the gain from this trade at least as big as the tax?"}
    B -->|Yes| C["Trade still happens"]
    C --> D["Tax is collected: a TRANSFER"]
    B -->|No| E["People change behaviour: trade is dropped"]
    E --> F["Gain reaches nobody: DEADWEIGHT LOSS"]
```

The loss does not show up on any tax bill. You find it only by comparing with the **counterfactual baseline**: what would have happened without the tax.

#### Misconception 1: "A tax costs only what it collects"

> [!question] Predict  
> In the cleaning list, the treasury collects ₱300. A news report says, "The tax costs households and cleaners ₱300." Do you agree?

> [!check]- Answer & Why  
> **Refute:** They had ₱780 of gains before and keep ₱380 after. Their loss is **₱400**.
>
> **Repair:** The cost is the money paid (₱300) **plus** the gains given up to avoid paying (₱100). The cleaner for job D paid no tax at all and still lost the job's benefit.

#### Misconception 2: "A tax that raises little does little harm"

> [!question] Predict  
> Suppose the cleaning tax is **₱320 per job** instead. How much is collected, and how much is lost?

> [!check]- Answer & Why  
> **Refute:** The largest gain on the list is ₱300, so **every job is cancelled**. The treasury collects **₱0**, and the deadweight loss is the full **₱780**.
>
> **Repair:** Low revenue can mean people escaped by giving up the taxed thing, which is where the harm lies. Low revenue does not **prove** large harm either, since the activity may have been small to begin with. Compare with the baseline before judging.

#### The window tax, measured

Economists Wallace Oates and Robert Schwab used a simulation to estimate the window tax's deadweight loss. These are model estimates, not observed payments:

- Across all simulated households, the extra loss was about 14% of the tax paid. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)
- For households sitting at the jumps, it was about 62% of the tax they paid. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)
- For a household that stopped at 9 windows, no tax was paid, so its whole burden was deadweight loss. [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax)

#### Where the rule stops

- **No response, no deadweight loss.** If every trade still happens, the whole tax is a transfer. People are still poorer, but no gains have been destroyed.
- **Switching counts, but only the difference is lost.** Moving to a second choice that is almost as good loses little for each person.
- **Money spent on escaping is also lost.** Bricks and labour used only to seal a window could have built something useful.
- **Harm to others changes the verdict.** The trade list assumes a trade affects only the buyer and seller. If it also hurts bystanders, as pollution does, cutting it back can create a benefit that the list leaves out.

---

### Contrasting Cases

| Case | Behaviour changes? | Transfer | Deadweight loss |
| --- | --- | --- | --- |
| **Window tax**, 9-window house | Yes, stops below the jump | None from this house | The value of the forgone window, net of its cost |
| **Cleaning job A** | No, still hired | ₱100 | None |
| **Cleaning job E** | Yes, cancelled | None | ₱20 |
| **Non-example:** a tax on the bare value of land, whatever is built on it | In principle, no: the owner's choices cannot change the bill | The tax paid | In principle, none [lincolninst](https://www.lincolninst.edu/publications/articles/window-tax) |

The window tax and the land tax both concern property. The difference is whether your **own choice** can shrink the bill. You can brick up a window, but improving or neglecting your house does not change the value of the bare ground under this kind of tax. In practice, the difficulty lies in valuing bare land accurately.

The non-example is not painless. The owner still pays. It is simply money moved, with no activity given up.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can a tax leave people worse off by more than the treasury receives?

> [!check]- Answer & Why  
> The tax opens a wedge. Trades whose gain is smaller than the wedge stop happening. Their gains disappear without producing any revenue. The total loss to buyers and sellers is therefore the **transfer plus the deadweight loss**.

> [!question] 2. Discrimination  
> Label each as a transfer or destroyed value:
>
> - (a) The ₱100 paid on job B
> - (b) The cancelled gain on job D
> - (c) Bricks and labour used only to seal a window
> - (d) The lower amount the cleaner on job A takes home because of the tax

> [!check]- Answer & Why
>
> - (a) **Transfer.** The treasury receives it.
> - (b) **Destroyed.** Nobody receives the ₱80.
> - (c) **Destroyed.** Real effort was used up only to reduce a bill. The bricklayer is paid, but his work added nothing anyone wanted apart from the tax saving.
> - (d) **Transfer.** It is her share of the ₱100 wedge, which reaches the treasury.
>
> "Someone is worse off" does not settle the question. Ask whether **someone else receives it**.

> [!question] 3. Novel transfer  
> A city proposes: any business with **20 or more workers** pays ₱2,000 a year for **each** worker. A bakery has 19. Hiring a 20th would create ₱25,000 a year of gain, shared between bakery and worker.
>
> What happens? What is the transfer, what is the deadweight loss, and what evidence would you look for across the city?

> [!check]- Answer & Why  
> The 20th hire triggers 20 × ₱2,000 = **₱40,000** of tax, which exceeds the ₱25,000 gain. The bakery stays at 19.
>
> - **Transfer:** ₱0 from this bakery.
> - **Deadweight loss:** ₱25,000 a year, compared with the no-tax baseline. This assumes the ₱25,000 is measured after allowing for the worker's other options.
> - **Who bears it:** both the bakery and the person not hired, even though neither pays any tax.
> - **Evidence:** a new pile-up of firms at 19 workers and a gap just above. If firm sizes stayed as before, the prediction would be wrong.
>
> This is the window tax in another form: a jump in the bill invites people to stop just short of it.

> [!question] 4. Spiral link: the tax wedge  
> For job C (willingness to pay ₱600, cost ₱450, tax ₱100), what range of buyer prices keeps both sides willing? Does it matter whether the law tells the household or the cleaner to send in the ₱100?

> [!check]- Answer & Why  
> The cleaner must keep at least ₱450, so the buyer price must be at least ₱550. The household pays at most ₱600. The range is **₱550 to ₱600**, and the cleaner keeps ₱100 less than the buyer price.
>
> Who sends in the money does **not** matter in this model. The gain is still ₱150 and the wedge is still ₱100, so the job survives either way. Where the price lands in the range decides how the burden is shared.

---

### Retention Anchors

**Primitives**

- **Behavioural response:** what people do differently because of the tax.
- **Transfer:** money that moves from one party to another.
- **Deadweight loss:** gains that nobody receives because the activity does not happen.

**Causal edges**

- Tax → wedge between buyer and seller prices.
- Wedge bigger than a trade's gain → trade dropped → gain lost.
- Trade continues → tax collected → transfer.
- Private loss = transfer + deadweight loss.

**Refuted misconceptions**

- ✗ "A tax costs only what it collects." ✓ Add the value people give up to avoid it.
- ✗ "Little revenue means little harm." ✓ A tax can collect nothing and still destroy a great deal.

**One image to keep:** the bricked-up window. No money comes from it, and no light comes through it.

## Why Double the Rate Is More Than Double the Harm

## Why Double the Rate Is More Than Double the Harm

### Advance Organizer

**Goal.** Given a per-unit tax, you will measure the value it destroys, predict what happens when the rate changes, and compare one place to levy it with another.

**What you bring**

- **Bricked-Up Windows (ch02.it01):** when a tax makes people change what they do, value can be lost that nobody collects.
- **Deriving the Burden Split (ch01.it04):** the side that can respond less bears more of a tax, whoever hands over the money.

**Two terms for today**

- **Tax rate:** here, the dollars charged on each unit sold.
- **Tax base:** everything the rate is charged on, such as hotel nights in one town.

**When the procedure applies:** a tax changes the price of something people can buy or sell more or less of, and you can estimate how much the quantity falls.

### Entry Prediction

> [!question] Predict before reading on  
> A town charges $10 per hotel room-night. Yearly room-nights fall from 40,000 to 35,000. The council proposes $20. Demand and supply are straight lines.
>
> 1. Will tax revenue double?
> 2. Will the destroyed value double?

> [!check]- Answer & Why  
> Neither doubles. Sales fall to 30,000. Revenue rises from $350,000 to $600,000, about 1.7 times. Destroyed value rises from $25,000 to $100,000, **4 times**.
>
> Revenue grows by less than double because fewer nights are left to tax. Destroyed value grows by more because each lost night used to be a low-value one, and a bigger tax also wipes out higher-value nights.

### Conceptual Why + Worked Example

#### First, a real exit

In August 1980, Washington, D.C. put a 6 percent sales tax on gasoline. Prices rose by about 8 cents a gallon, many residents bought fuel in Maryland instead, and District sales fell 27 percent in the first 26 days. The levy had been forecast to raise $13 million a year. In November the City Council voted unanimously to repeal it. [Coveting Thy Neighbors' Taxation - ProQuest +2](https://www.proquest.com/docview/203279455)

A price rise of about 6 percent went with a much larger fall in sales. This is a very elastic response, because the outside option was a short drive away. `[Inference]` Treat the exact size as rough: 26 days of sales is not a careful comparison with what would have happened without the tax.

Not every lost District gallon was destroyed value, since many were simply bought elsewhere. The loss to those drivers was the bother of going out of their way, plus any trips no longer worth making.

#### Step 1: Find the trades that disappear

Now use the hotel town. Let $Q$ be room-nights in thousands.

- Buyers' willingness to pay for the next night (demand): $P_b = 100 - Q$
- Sellers' cost of providing it (supply): $P_s = 20 + Q$
- The tax wedge: $P_b = P_s + t$

|  | No tax | $10 tax |
| --- | --- | --- |
| Room-nights (thousands) | 40 | 35 |
| Buyer pays | $60 | $65 |
| Seller keeps | $60 | $55 |

**Why:** a night happens only if its value to the guest covers its cost **plus** the tax. The 5,000 nights between 35,000 and 40,000 no longer pass that test.

#### Step 2: Value each lost trade

A lost night was worth its willingness to pay minus its cost. Cut the 5,000 lost nights into five slices and read the gain at the middle of each.

| Slice (thousands of nights) | Gain per night | Value lost (thousands) |
| --- | --- | --- |
| 35 to 36 | $9 | $9 |
| 36 to 37 | $7 | $7 |
| 37 to 38 | $5 | $5 |
| 38 to 39 | $3 | $3 |
| 39 to 40 | $1 | $1 |
| **Total** | average $5 | **$25** |

**Why the average is half the tax:** the first night lost was worth almost $10 more than it cost, just short of the tax. The last was worth almost nothing above cost. With straight lines, the gains fall evenly between the two.

#### Step 3: See the triangle

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" width="100%" role="img" aria-label="Lost-trade triangles at taxes of 10 and 20 dollars (svg_diagram)" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Lost-trade triangles at taxes of 10 and 20 dollars (svg_diagram)</title>  
<line x1="80" y1="370" x2="570" y2="370" stroke="currentColor" />  
<line x1="80" y1="370" x2="80" y2="20" stroke="currentColor" />  
<polygon points="240,115 240,285 400,200" fill="`#d64535`" fill-opacity="0.18" stroke="`#d64535`" stroke-width="2" />  
<polygon points="320,157.5 320,242.5 400,200" fill="`#d64535`" fill-opacity="0.35" stroke="`#d64535`" stroke-width="2" />  
<line x1="240" y1="200" x2="320" y2="157.5" stroke="`#d64535`" stroke-dasharray="5 4" />  
<line x1="240" y1="200" x2="320" y2="242.5" stroke="`#d64535`" stroke-dasharray="5 4" />  
<line x1="80" y1="30" x2="560" y2="285" stroke="`#2f7be0`" stroke-width="3" />  
<line x1="80" y1="370" x2="560" y2="115" stroke="`#d9730d`" stroke-width="3" />  
<text x="345" y="205" text-anchor="middle" font-weight="bold">1</text>  
<text x="267" y="163" text-anchor="middle" font-weight="bold">2</text>  
<text x="267" y="248" text-anchor="middle" font-weight="bold">3</text>  
<text x="294" y="205" text-anchor="middle" font-weight="bold">4</text>  
<text x="500" y="240">Demand</text>  
<text x="505" y="115">Supply</text>  
<text x="72" y="119" text-anchor="end">70</text>  
<text x="72" y="162" text-anchor="end">65</text>  
<text x="72" y="204" text-anchor="end">60</text>  
<text x="72" y="247" text-anchor="end">55</text>  
<text x="72" y="290" text-anchor="end">50</text>  
<text x="240" y="388" text-anchor="middle">30</text>  
<text x="320" y="388" text-anchor="middle">35</text>  
<text x="400" y="388" text-anchor="middle">40</text>  
<text x="325" y="408" text-anchor="middle">Room-nights, thousands (axes do not start at zero)</text>  
<text x="20" y="200" text-anchor="middle" transform="rotate(-90 20 200)">Price, dollars</text>  
<text x="325" y="432" text-anchor="middle">Tax of 10: piece 1. Tax of 20: pieces 1 to 4.</text>  
</svg>

The **lost-trade triangle** is the shape formed by the trades a tax prevents. Its height is the tax, and its width is the lost quantity $\Delta Q$ (the change in $Q$):

$$
\text{Deadweight loss} = \tfrac{1}{2} \times t \times \Delta Q
$$

At $10: $\tfrac{1}{2} \times 10 \times 5{,}000 = \$25{,}000$.

Keep the transfer separate. The $350,000 of revenue moves from guests and hotels to the town. The $25,000 goes to nobody. Even if the law tells hotels to send in the tax, guests here pay $5 more and hotels keep $5 less.

#### Step 4: Change the rate

**Rate-squared growth of loss:** doubling the tax doubles the triangle's height **and** its width, so its area is multiplied by $2 \times 2 = 4$.

Solve $100 - Q = 20 + Q + t$ to get $Q = 40 - t/2$. The lost quantity is $t/2$, so:

$$
\text{Loss} = \tfrac{1}{2} \times t \times \tfrac{t}{2} = \tfrac{t^2}{4} \quad \text{(thousands of dollars)}
$$

| Tax | Nights (thousands) | Revenue (thousands) | Loss (thousands) | Loss per $100 raised |
| --- | --- | --- | --- | --- |
| $10 | 35 | $350 | $25 | about $7 |
| $20 | 30 | $600 | $100 | about $17 |
| $30 | 25 | $750 | $225 | $30 |

Going from $10 to $20 raises $250,000 more and destroys $75,000 more. Going from $20 to $30 raises only $150,000 more and destroys $125,000 more.

**Misconception:** "Deadweight loss rises in step with the rate." The tax per unit rises in step. The number of lost units rises too, and the loss depends on both multiplied together.

#### Step 5: Spread the base

Suppose the town also has a car-rental market with exactly the same demand and supply numbers.

| Plan | Revenue (thousands) | Loss (thousands) |
| --- | --- | --- |
| $20 on hotels only | $600 | $100 |
| $10 on hotels and on rentals | $700 | $50 |

**Broad base, low rate:** for similar markets, two small triangles destroy less than one large one. Here the broad plan raises **more** and destroys **half as much**. It works because each market gives up only its least valuable trades.

#### What the triangle cannot see

From 1989 to 1990, Britain introduced the Community Charge, widely called the poll tax: a charge on each adult. Buying or earning less did not reduce it much. It met mass protest and was replaced in 1993.

Picture two one-adult households, with yearly incomes of $10,000 and $100,000, each paying $500. One gives up 5 percent of its income and the other 0.5 percent.

**Misconception:** "The least distorting tax is automatically the fairest." The loss formula contains a tax and a lost quantity. It has no term for who pays or how well off they are. Fairness needs a separate argument.

### Faded Example

Two goods each start at a price of $30 and 60,000 units sold. Each gets a $6 tax. Both have supply $P_s = 18 + 0.2Q$, with $Q$ in thousands.

| Step | Good A: buyers leave easily | Good B: buyers have few options |
| --- | --- | --- |
| Demand | $P_b = 36 - 0.1Q$ | $P_b = 90 - Q$ |
| Solve $P_b = P_s + 6$ | $Q = 40$ | **you** |
| Lost quantity | 20 thousand | **you** |
| Loss | $\tfrac{1}{2} \times 6 \times 20 = 60$ thousand dollars | **you** |
| Revenue | $6 \times 40 = 240$ thousand dollars | **you** |
| Buyer price, seller price | $32, $26 | **you** |

> [!question] Fill in Good B, then go one step further
>
> 1. Complete the five missing entries.
> 2. Who bears more of the tax on B?
> 3. Raise B's tax to $12. Find the loss and the revenue, and compare them with A at $6.

> [!check]- Answer & Why  
> **1.** $90 - Q = 24 + 0.2Q$, so $Q = 55$. Lost quantity is 5 thousand. Loss is $\tfrac{1}{2} \times 6 \times 5 = 15$ thousand dollars. Revenue is $6 \times 55 = 330$ thousand dollars. Buyers pay $35 and sellers keep $29.
>
> **2.** Buyers bear $5 of the $6. **Why:** they respond little, so they cannot easily escape. The same weak response keeps the triangle narrow.
>
> **3.** $Q = 50$, loss is $\tfrac{1}{2} \times 12 \times 10 = 60$ thousand dollars, and revenue is $600,000. B at $12 destroys the same value as A at $6 but raises 2.5 times as much. Its own loss still quadrupled.
>
> So an inelastic base is cheaper in destroyed value, while its buyers carry most of the bill.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Curved demand or supply | "4 times" is only approximate, and can be poor for large changes | Estimate the lost quantity at each rate |
| A very large tax | The market can vanish. In the hotel town this happens at $80, after which a higher rate destroys nothing more | Check that quantity has not hit zero |
| A tax already exists | Adding $10 on top of $10 destroys $75,000 more, not $25,000 | Subtract old triangle from new |
| More time passes | Responses usually grow, so the triangle widens | State whether the estimate is short-run or long-run |
| The two bases respond differently | Equal rates no longer destroy the least; a lower rate on the more elastic base does better | Compare the extra loss from one more dollar raised in each |
| Demand and supply miss some value or harm from the trade | The triangle misstates the true loss | Do not treat it as the whole answer |

A **zero** triangle does not mean a painless tax. If quantity does not move at all, nothing is destroyed, but the full revenue still comes out of someone's pocket.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: from observed quantities  
> A market sold 40,000 units a year. A $4 per-unit tax cut this to 36,000. Assume straight lines and nothing else changed. A minister says, "Tripling the tax to $12 will triple the revenue and triple the damage." Test both claims with numbers.

> [!check]- Answer & Why  
> At $4: loss is $\tfrac{1}{2} \times 4 \times 4{,}000 = \$8{,}000$. Revenue is $4 \times 36{,}000 = \$144{,}000$.
>
> At $12: the lost quantity also triples, to 12,000, leaving 28,000 sold. Loss is $\tfrac{1}{2} \times 12 \times 12{,}000 = \$72{,}000$. Revenue is $12 \times 28{,}000 = \$336{,}000$.
>
> Damage rises **9 times**, because height and width both triple. Revenue rises only about **2.3 times**, because the higher rate applies to fewer units.

> [!question] Transfer: three ways to fill a budget gap  
> A county can raise about the same sum in one of three ways:
>
> - **A:** a steep per-night tax on lakeside cabins, when similar cabins sit just across the county line
> - **B:** a yearly charge on each hectare of land, whatever is built on it
> - **C:** the same yearly charge on every adult
>
> An adviser says, "C barely changes anyone's purchases, so it is clearly the fairest." Which probably destroys the most value? Who bears B? Is the adviser right?

> [!check]- Answer & Why  
> **A** probably destroys the most. Visitors have an easy outside option, so the lost quantity is large. This is the D.C. gasoline pattern.
>
> **B** destroys very little if the amount of land cannot change. Landowners bear it, and the price of land tends to fall to reflect the future charges (capitalisation).
>
> **C** may also destroy little, though people can respond by moving away or staying off official lists.
>
> The adviser's conclusion does not follow. A small loss shows that few valuable activities are prevented. It does not show that charging a poor adult and a rich adult the same sum is fair. B and C can have similar triangles while taking money from very different people.

### Retention Anchors

**Decision triggers**

- "We'll just raise the rate": ask how many **more** trades disappear.
- "This tax causes no distortion": ask who pays it.
- "Tax only this one thing": ask where buyers or sellers can go, and whether a broader base would allow a lower rate.

**Invariants (straight lines, one market, no earlier tax)**

- Loss = half × tax × lost quantity.
- Twice the rate gives four times the loss; three times the rate gives nine times.
- Revenue is transferred; the triangle is destroyed.

**Error traps**

- Using the quantity still sold, instead of the quantity **lost**, in the triangle.
- Counting revenue as destroyed value.
- Assuming the legal payer is the one who bears the tax.
- Treating a small triangle as proof of fairness.

**Related Topics:** Bricked-Up Windows (ch02.it01) · Who Can Walk Away? Elasticity (ch01.it03) · Deriving the Burden Split (ch01.it04)

## Marginal, Average, and Progressive

## Marginal, Average, and Progressive

### Advance Organizer

A shop adds a 10% sales tax and sends the money to the government. Suppose your incidence audit shows the whole tax reaches shoppers through higher prices. Every shopper faces the same 10%. Does the tax weigh the same on a poor household and a rich one?

**Goal.** Given any tax schedule, you will be able to:

1. Compute the tax owed when different slices of income have different rates.
2. Find income ranges where losing a government payment takes much of each extra dollar earned.
3. Classify a tax by the share of income it takes.

**Refreshers**

- **Percentages, points, and shares:** a share is part ÷ whole, and a move from 10% to 30% is a rise of 20 *percentage points* but a 200% *increase*.
- **Legal versus market payer:** the law names who hands over the money, but prices and wages can shift the burden to someone else.

**When to use this.** Use it whenever a proposal quotes "a rate". Ask: *rate on which dollar, as a share of what, and what else is lost when income rises?*

All examples use invented schedules, with yearly amounts in dollars, unless a real country is named.

---

> [!question] Entry Prediction  
> A tax has three **brackets** (slices of income, each with its own rate):
>
| Slice of income | Rate |
| --- | --- |
| 0 to 10,000 | 0% |
| 10,000 to 40,000 | 10% |
| Above 40,000 | 30% |
>
> Ana earns 40,000 and is offered a raise to 41,000. A friend says: "Refuse it. You'll enter the 30% bracket and take home less." Predict her take-home pay before and after.

> [!check]- Answer & Why  
> **Before:** tax is 10% of 30,000 = 3,000, so she keeps 37,000.
>
> **After:** tax is 3,000 plus 30% of the **new 1,000 only** = 3,300, so she keeps 37,700.
>
> The raise leaves her 700 better off. The friend applied 30% to all 41,000, giving a tax of 12,300. A higher bracket changes the rate only on the dollars **inside** that bracket. It never reaches back to the dollars below.

---

### Conceptual Why + Worked Example

#### Part 1: Income fills the brackets from the bottom

Think of the brackets as layers stacked on each other. The first dollars you earn fill the lowest layer. Only when it is full do dollars spill into the next one. A **threshold** is the income where one layer ends and the next begins.

This gives two different rates:

- The **marginal tax rate** is the share of the *next* dollar that goes in tax.
- The **average tax rate** is total tax ÷ total income.

**Worked example: income of 60,000**

| Step | Calculation | Why |
| --- | --- | --- |
| 1. First layer | 10,000 × 0% = 0 | Only the first 10,000 sits here |
| 2. Second layer | 30,000 × 10% = 3,000 | The layer's width is 40,000 − 10,000 |
| 3. Top layer | 20,000 × 30% = 6,000 | Only income above 40,000 |
| 4. Total tax | 0 + 3,000 + 6,000 = 9,000 | Add the layers |
| 5. Average rate | 9,000 ÷ 60,000 = 15% | The tax's weight on all her income |
| 6. Marginal rate | 30% | The next dollar lands in the top layer |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 390" width="100%" style="max-width:500px" role="img">  
<title>Tax on an income of 60,000, layer by layer (svg_diagram)</title>  
<text x="10" y="20" font-size="14" font-weight="bold" fill="currentColor">Bracket layers (svg_diagram)</text>  
<rect x="90" y="40" width="130" height="100" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<rect x="90" y="140" width="130" height="150" fill="currentColor" fill-opacity="0.18" stroke="currentColor" />  
<rect x="90" y="290" width="130" height="50" fill="currentColor" fill-opacity="0.05" stroke="currentColor" />  
<text x="80" y="45" font-size="13" text-anchor="end" fill="currentColor">60,000</text>  
<text x="80" y="145" font-size="13" text-anchor="end" fill="currentColor">40,000</text>  
<text x="80" y="295" font-size="13" text-anchor="end" fill="currentColor">10,000</text>  
<text x="80" y="345" font-size="13" text-anchor="end" fill="currentColor">0</text>  
<text x="235" y="95" font-size="13" fill="currentColor">20,000 × 30% = 6,000</text>  
<text x="235" y="220" font-size="13" fill="currentColor">30,000 × 10% = 3,000</text>  
<text x="235" y="320" font-size="13" fill="currentColor">10,000 × 0% = 0</text>  
<text x="10" y="375" font-size="13" fill="currentColor">Total 9,000. Average 15%. Next dollar 30%.</text>  
</svg>

#### Part 2: Classify by the average rate

Compare the **average** rate at low and high incomes.

| Type | As income rises, the average rate… |
| --- | --- |
| **Progressive** | rises |
| **Proportional** | stays the same |
| **Regressive** | falls |

Under the schedule above:

| Income | Tax | Average rate |
| --- | --- | --- |
| 20,000 | 1,000 | 5% |
| 60,000 | 9,000 | 15% |
| 200,000 | 51,000 | 25.5% |

The average rate rises, so the tax is **progressive**.

#### Part 3: Back to the sales tax

First settle who bears it. Here we assume shoppers bear all of it, even though the shop sends in the money. Then divide each household's tax by its **income**, not by its spending.

| Household income | Spending before tax | 10% tax | Tax ÷ income |
| --- | --- | --- | --- |
| 20,000 | 18,000 | 1,800 | 9% |
| 60,000 | 45,000 | 4,500 | 7.5% |
| 200,000 | 100,000 | 10,000 | 5% |

The richest household pays the **most dollars** and the **smallest share**. Measured against income, this flat sales tax is regressive, because higher-income households here spend a smaller part of what they earn.

If sellers had absorbed part of the tax, that part would fall on owners, workers, or suppliers. You would have to trace it to them before classifying.

#### Part 4: Lost benefits act like a tax

A **benefit** here means money the government pays to lower-income households. A **phase-out** shrinks that payment as earnings rise. Your **take-home income** is earnings − tax + benefit.

The **effective marginal tax rate** is the share of one more dollar of earnings that you do *not* keep, counting both extra tax and lost benefit:

$$
\text{Effective marginal rate} = \frac{\text{extra tax} + \text{benefit lost}}{\text{extra earnings}}
$$

**Worked example.** Keep the same tax brackets. Add a benefit of 6,000, reduced by 50 cents for each dollar earned above 15,000. Ben earns 20,000 and considers extra shifts worth 1,000.

| Step | At 20,000 | At 21,000 | Why |
| --- | --- | --- | --- |
| 1. Tax | 1,000 | 1,100 | 10% layer |
| 2. Benefit | 3,500 | 3,000 | 6,000 − half of earnings above 15,000 |
| 3. Take-home | 22,500 | 22,900 | Earnings − tax + benefit |

Ben earns 1,000 more and keeps 400. His effective marginal rate is **60%**, although his bracket says 10%.

```mermaid
flowchart LR
    E["Ben earns 1 more dollar"] --> T["Tax takes 10 cents"]
    E --> B["Benefit shrinks by 50 cents"]
    E --> K["Ben keeps 40 cents"]
    T --> M["Effective marginal rate 60%"]
    B --> M
```

**Now map the whole schedule.** The benefit runs out after 6,000 ÷ 0.5 = 12,000 of extra earnings, at an income of 27,000.

| Earnings range | Tax rate + withdrawal rate | Effective marginal rate |
| --- | --- | --- |
| 0 to 10,000 | 0 + 0 | 0% |
| 10,000 to 15,000 | 10 + 0 | 10% |
| **15,000 to 27,000** | **10 + 50** | **60%** |
| 27,000 to 40,000 | 10 + 0 | 10% |
| Above 40,000 | 30 + 0 | 30% |

The heaviest rate on an extra dollar falls on a **lower** earner, at double the top bracket rate. Yet at 20,000 Ben receives 2,500 more than he pays. His average rate, net of the benefit, is −12.5%, while his effective marginal rate is 60%.

---

### Faded Example

A new system has:

- **Tax:** 0% up to 8,000; 15% from 8,000 to 30,000; 25% above 30,000.
- **Benefit:** 4,000, reduced by 25 cents per dollar earned above 20,000.

Analyse Carla, who earns 32,000.

> [!question] Fill the blanks  
> **Step 1 (done).** Tax on the middle layer is 22,000 × 15% = 3,300. Tax on the top layer is 2,000 × 25% = 500.
>
> **Step 2.** Total tax = ____ and average tax rate = ____
>
> **Step 3.** Benefit received = ____ and take-home income = ____
>
> **Step 4.** Effective marginal rate on her next 1,000 = ____
>
> **Step 5.** The benefit reaches zero at earnings of ____. The range with the highest effective marginal rate is ____.

> [!check]- Answer & Why  
> **Step 2:** tax is 3,800, and 3,800 ÷ 32,000 ≈ 11.9%. The average is low because much of her income sits in the 0% and 15% layers.
>
> **Step 3:** the benefit is 4,000 − 0.25 × 12,000 = 1,000. Take-home is 32,000 − 3,800 + 1,000 = 29,200.
>
> **Step 4:** 25% tax + 25% withdrawal = **50%**. Check by plugging in 33,000: take-home is 29,700, so she keeps 500 of the extra 1,000.
>
> **Step 5:** the benefit ends at 20,000 + 4,000 ÷ 0.25 = 36,000. The worst range is **30,000 to 36,000**, where the top tax rate and the withdrawal overlap. From 20,000 to 30,000 the rate is 40%, and above 36,000 it falls back to 25%.

---

### Boundary Conditions & Failure Modes

#### 1. Cliffs: when a raise really can cost you money

A **cliff** is a benefit that vanishes all at once. Suppose a separate 2,000 payment goes only to people earning 25,000 or less, under the first tax schedule.

| Earnings | Tax | Payment | Take-home |
| --- | --- | --- | --- |
| 25,000 | 1,500 | 2,000 | 25,500 |
| 25,100 | 1,510 | 0 | 23,590 |

Earning 100 more costs 1,910, an effective marginal rate of 2,010%. Ordinary brackets do not cause this, but cliffs can.

#### 2. Withdrawals hidden inside the tax code

In the UK, the tax-free slice of income (the "personal allowance") shrinks by £1 for each £2 of income above £100,000. In England, Wales, and Northern Ireland, an extra £100 in that range is taxed £40 at the 40% rate. It also exposes £50 of formerly tax-free income, costing another £20. [gov.uk](https://www.gov.uk/income-tax-rates/tax-free-allowances-on-property-and-trading-income)

The result is an effective 60% rate between £100,000 and £125,140, higher than the 45% rate that applies above that range. This figure leaves out National Insurance, a separate charge on earnings, and Scotland uses different rates. [ifs](https://ifs.org.uk/taxlab/taxlab-taxes-explained/income-tax-explained)[gov.uk](https://www.gov.uk/income-tax-rates)

#### 3. A large step can blend two rates

A raise from 39,000 to 41,000 under the first schedule adds 100 + 300 = 400 in tax. That is 20% on average across the step, but no single dollar was taxed at 20%. Split any step at every threshold.

#### 4. A single rate is not always proportional

Tax 20% of income above 10,000 and nothing below. At 20,000 the average rate is 10%, and at 100,000 it is 18%. This "flat tax" is progressive.

#### 5. The income yardstick matters

Some households save this year and spend later, and some have an unusually bad year. A one-year snapshot can therefore make a sales tax look more regressive than it is over a lifetime. The US Congressional Budget Office notes that a value-added tax (a sales tax collected in stages) looks less regressive against lifetime income. [cbo](https://www.cbo.gov/budget-options/2016/52285)

An OECD study of 27 countries measured the same kind of tax against **spending** and found it roughly proportional or slightly progressive in most. Always state your yardstick. This unit uses annual income unless told otherwise. [oecd](https://www.oecd.org/tax/reassessing-the-regressivity-of-the-vat-b76ced82-en.htm)

#### 6. A rate is not a prediction

A 60% effective marginal rate tells you what Ben keeps. It does not tell you whether he will turn down the shifts. That depends on how responsive he is and what other options he has.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Tax:** 0% up to 15,000; 20% from 15,000 to 50,000; 40% above 50,000.  
> **Benefit:** 5,000, reduced by 40 cents per dollar earned above 25,000.
>
> a) For someone earning 30,000, find the tax, benefit, take-home income, and effective marginal rate.  
> b) For someone earning 80,000, find the average and marginal rates.  
> c) Is the tax progressive? Where is the effective marginal rate highest?

> [!check]- Answer & Why  
> **a)** Tax is 15,000 × 20% = 3,000. Benefit is 5,000 − 0.4 × 5,000 = 3,000. Take-home is 30,000. The effective marginal rate is 20 + 40 = **60%**. Tax and benefit cancel, so the net average rate is 0% even though the next dollar is heavily charged.
>
> **b)** Tax is 35,000 × 20% + 30,000 × 40% = 7,000 + 12,000 = 19,000. The average is 23.75% and the marginal rate is 40%.
>
> **c)** The tax is progressive, since the average rises from 10% at 30,000 to 23.75% at 80,000. The highest effective marginal rate is **60%, from 25,000 to 37,500**. The benefit ends at 25,000 + 5,000 ÷ 0.4 = 37,500.

> [!question] Transfer: the "shared" levy  
> A minister proposes a levy of 8% on wages up to 50,000, with nothing on wages above that. By law, employers pay half. The minister says: "It is one flat rate, and workers only carry 4%."
>
> Your incidence audit finds that workers bear the full 8% through lower pay. Lower-paid workers also receive a rent allowance that shrinks by 30 cents per extra dollar, including at a wage of 30,000. No such allowance exists at 200,000. Ignore other taxes.
>
> Classify the levy, compare the effective marginal rates at 30,000 and 200,000, and answer the minister.

> [!check]- Answer & Why
>
| Wage | Levy | Average rate | Effective marginal rate |
| --- | --- | --- | --- |
| 30,000 | 2,400 | 8% | 8 + 30 = **38%** |
| 50,000 | 4,000 | 8% | not needed here |
| 200,000 | 4,000 | 2% | **0%** |
>
> The levy is proportional up to 50,000 and **regressive** above it, so across the full range it is regressive. One rate is not enough to make a tax proportional, because the upper limit matters.
>
> "Workers only carry 4%" confuses the legal split with the economic burden. The audit says workers carry 8%. At the margin, the worker on 30,000 loses 38 cents of an extra dollar, while the worker on 200,000 loses nothing to this levy.

---

### Retention Anchors

**Decision triggers**

| When you hear… | Do this |
| --- | --- |
| "You'll move into a higher bracket" | Tax only the dollars above the threshold at the new rate |
| "Everyone pays the same rate" | Compute tax ÷ income at low, middle, and high incomes |
| "The benefit is targeted" | Find the withdrawal range and add its rate to the tax rate |
| "Employers (or shops) pay it" | Trace who bears it before classifying |

**Invariants**

- The **marginal** rate is about the next dollar. The **average** rate is about all the dollars.
- Progressive or regressive is judged by the **share of income**, not the number of dollars.
- Effective marginal rate = 1 − (change in take-home ÷ change in earnings).

**Error traps**

- Applying the top rate to all income.
- Reading the bracket table and missing a benefit phase-out or cliff.
- Calling a flat sales tax even across incomes without naming the yardstick.

**Next:** you have treated income as fixed while computing tax. The next unit asks what happens to government revenue when the thing being taxed changes along with the rate.

## Revenue: A Rate Times a Moving Base

## Revenue: A Rate Times a Moving Base

### Advance Organizer

**Where you are.** You have seen that a tax changes what people do and destroys some valuable trades. This unit asks what that response does to the **money collected**.

**Refreshers**

- Doubling a tax roughly quadruples the value destroyed (exactly, when demand is a straight line).
- The marginal rate applies to the next unit, while the average rate is total tax divided by the total amount taxed.

**The problem solved.** A proposal says, "Raise the rate and collect this much more." You will be able to check that claim.

**Three words to hold**

- **Base:** the thing the tax is counted on, such as packs sold, wages earned or shares traded.
- **Rate:** how much tax is charged on each unit of the base.
- **Revenue:** the money collected.

$$
\text{Revenue} = \text{Rate} \times \text{Base}
$$

The catch is that the base can change when the rate changes.

> [!question] Entry Prediction  
> A town charges $3 tax on each pack of cigarettes and sells 625 packs a week, collecting $1,875. A town with no such tax is ten minutes away. The council doubles the tax to $6 and expects $3,750.
>
> Will revenue be (a) $3,750, (b) between $1,875 and $3,750, or (c) below $1,875? Write one sentence saying why.

> [!check]- Answer & Why  
> In the town modelled below, sales fall to 250 packs and revenue is **$1,500**, so the answer is (c).
>
> (a) is right only if nobody changes anything. If any sales disappear, revenue must be below $3,750. Whether it lands in (b) or (c) depends on **how many** disappear.

### Concrete-to-Abstract Model

#### A real case: trading that moved away

Sweden taxed share trades made through local brokers. When a doubling of the rate was announced in 1986, 60% of the trading in the 11 most actively traded Swedish share classes moved to London. Sweden later dropped its transaction taxes, which had raised disappointing revenue and caused wide side effects. [Wikipedia](https://www.wikipedia.org/wiki/Swedish_financial_transaction_tax)[publications](https://publications.gc.ca/Collection-R/LoPBdP/BP/bp419-e.htm)

The shares still existed and people still traded them. Much of the trading simply happened where the tax did not reach.

#### Two towns, same rates

These numbers are invented for teaching. Assume sellers pass the whole tax on to buyers, so we only need to track how many packs buyers still purchase at each tax. Let $t$ be the tax per pack.

- **Border town:** packs per week $= 1000 - 125t$. Buyers can easily shop elsewhere.
- **Inland town:** packs per week $= 1000 - 50t$. Leaving is harder.

| Tax per pack | Border packs | Border revenue | Inland packs | Inland revenue |
| --- | --- | --- | --- | --- |
| $0 | 1,000 | $0 | 1,000 | $0 |
| $2 | 750 | $1,500 | 900 | $1,800 |
| $4 | 500 | $2,000 | 800 | $3,200 |
| $6 | 250 | $1,500 | 700 | $4,200 |
| $8 | 0 | $0 | 600 | $4,800 |
| $10 | 0 | $0 | 500 | $5,000 |
| $12 | 0 | $0 | 400 | $4,800 |

This is "Who can walk away?" again. The better your outside options, the faster the base shrinks.

#### Two forces inside every rate change

The **mechanical effect** is the change in revenue if nobody altered their behaviour:

$$
\text{Mechanical} = (\text{new rate} - \text{old rate}) \times \text{old base}
$$

The **behavioural effect** is the change caused by people altering the base:

$$
\text{Behavioural} = \text{new rate} \times (\text{new base} - \text{old base})
$$

Added together, they give exactly the new revenue minus the old revenue. Here is a rise from $2 to $4:

| Town | Mechanical | Behavioural | Total change |
| --- | --- | --- | --- |
| Border | $2 \times 750 = +1500$ | $4 \times (-250) = -1000$ | $+500$ |
| Inland | $2 \times 900 = +1800$ | $4 \times (-100) = -400$ | $+1400$ |

```mermaid
flowchart LR
    A["Rate rises"] --> M["Mechanical: more tax on each unit of the old base (+)"]
    A --> P["People respond"]
    E["How easily the base can move"] --> P
    P --> S["Base shrinks"]
    S --> B["Behavioural: tax lost on units that left (-)"]
    M --> N["Change in revenue"]
    B --> N
```

#### Finding the revenue peak

The **revenue-maximising rate** is the rate that collects the most money. (A graph of revenue against the rate is often called the **Laffer curve**.)

Use one-more-unit reasoning. Let $k$ be the number of packs lost for each extra $1 of tax. For a very small rise:

- you **gain** tax on the packs still sold, which is $1000 - kt$ for each $1 of rise
- you **lose** the old tax on departing packs, which is $k \times t$ for each $1 of rise

Revenue climbs while the gain is larger. It peaks where the two are equal:

$$
1000 - kt = kt \quad\Rightarrow\quad t^* = \frac{1000}{2k}
$$

For the border town, $t^* = 1000/250 = 4$. For the inland town, $t^* = 1000/100 = 10$. Both match the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Revenue against tax rate: the border town peaks at a tax of 4 with revenue 2000; the inland town peaks at a tax of 10 with revenue 5000" style="max-width:100%;height:auto">  
<title>Two revenue curves (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same starting sales, different peaks (svg_diagram)</text>  
<path d="M70 40 L70 300 L620 300" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 300 Q340 -200 610 300" fill="none" stroke="`#1c7ed6`" stroke-width="3" />  
<path d="M70 300 Q178 100 286 300" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<path d="M178 200 L178 300 M340 50 L340 300" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<circle cx="178" cy="200" r="4" fill="`#e8590c`" />  
<circle cx="340" cy="50" r="4" fill="`#1c7ed6`" />  
<g font-size="12" fill="currentColor">  
<text x="178" y="190" text-anchor="middle">Border peak: 2,000</text>  
<text x="352" y="44">Inland peak: 5,000</text>  
<text x="70" y="316" text-anchor="middle">0</text>  
<text x="178" y="316" text-anchor="middle">4</text>  
<text x="286" y="316" text-anchor="middle">8</text>  
<text x="340" y="316" text-anchor="middle">10</text>  
<text x="610" y="316" text-anchor="middle">20</text>  
<text x="345" y="338" text-anchor="middle">Tax per pack (dollars)</text>  
<text x="62" y="204" text-anchor="end">2,000</text>  
<text x="62" y="54" text-anchor="end">5,000</text>  
<text x="20" y="170" text-anchor="middle" transform="rotate(-90 20 170)">Weekly revenue</text>  
</g>  
</svg>

**The invariant.** Compare the percentage rise in the **tax rate** with the percentage fall in the base, for a small step:

- Base falls by a smaller percentage: revenue rises.
- The two percentages are equal: you are at the peak.
- Base falls by a larger percentage: revenue falls.

This compares against the tax, not the shop price, so it is not the same number as price elasticity.

**The peak is not automatically the best rate.** Value destroyed here is $\tfrac{1}{2} \times \text{tax} \times \text{packs lost}$. In the border town it rises from $250 at a $2 tax to $1,000 at $4. The town collects $500 more while destroying $750 more.

#### Three ways a base moves

| Response | What happens | Cigarette example | Legal? |
| --- | --- | --- | --- |
| Doing less | The activity itself shrinks | Smoke fewer packs | Yes |
| **Avoidance** | Rearranging affairs so that less is taxed | Buy in the next town, within legal limits | Yes |
| **Evasion** | Breaking the law to not pay tax that is owed | Buy smuggled packs | No |

All three shrink the taxed base. The distinction matters for the remedy: avoidance usually calls for changing what the law covers, while evasion calls for enforcement.

### Worked → Faded Practice + Misconception Repair

#### Worked example

A city charges 10% on $200m of business receipts (the money firms take in). It proposes 12\% and forecasts a base of $180m. Of the $20m drop, $8m is less business, $9m is legally moved outside the city's reach and $3m is unlawfully hidden.

1. **Current revenue:** $10\% \times 200 = 20$ ($ millions). *Why: you need a starting point for comparison.*
2. **Mechanical:** $2\% \times 200 = +4$. *Why: this isolates the rate change with the base frozen.*
3. **Behavioural:** $12\% \times (180 - 200) = -2.4$. *Why: each vanished dollar would have paid the new rate.*
4. **Total:** $4 - 2.4 = +1.6$. Check: $12\% \times 180 = 21.6$.
5. **Split the loss:** less business 0.96, avoidance 1.08, evasion 0.36. *Why: each points to a different problem.*
6. **Judge:** the frozen-base claim of $4m is 2.5 times the forecast gain. Since revenue still rises, the peak is above 10%. It is not necessarily above 12%.

#### Your turn (faded)

> [!question] Finish the estimate  
> A rate goes from 20% to 25%. The base is $400m now and is forecast to be $300m.
>
> 1. Current revenue: $80m
> 2. Mechanical effect: +$20m
> 3. Behavioural effect: ______
> 4. Total change: ______
> 5. What does this tell you about the peak? ______

> [!check]- Answer & Why  
> 3. $25\% \times (300 - 400) = -25$, a loss of $25m.  
> 4. $20 - 25 = -5$. Revenue falls from $80m to $75m.  
> 5. Assuming the curve has a single peak, the peak is **below 25%**. These two points cannot tell you whether it is also below 20%, because revenue might rise a little after 20% and then fall.

#### Repair 1: "Doubling a rate doubles revenue"

After doubling, new revenue divided by old revenue equals $2 \times (\text{new base} / \text{old base})$.

- If the base does not move, revenue doubles.
- If the base shrinks but keeps more than half, revenue rises by less than double.
- If less than half remains, revenue **falls**.

The border town going from $3 to $6 keeps 250 of 625 packs, or 40%. Revenue is therefore 80% of what it was.

#### Repair 2: "Tax cuts generally pay for themselves"

A cut reverses both signs. Mechanically you lose money, and behaviourally you gain some back. Cut the tax from $6 to $4:

| Town | Mechanical | Behavioural | Total change |
| --- | --- | --- | --- |
| Inland | $-1400$ | $+400$ | $-1000$ |
| Border | $-500$ | $+1000$ | $+500$ |

A cut **can** pay for itself when the starting rate is far enough above the peak, as in the border town. Below the peak it cannot.

**Evidence.** For the 2017 United States tax cuts, the Congressional Budget Office's figures implied that added growth would cover about 17% of the cost through 2027. Revenue later running high is not enough to overturn this, because you must compare with what would have happened without the law. The office's 2025 review did not credit the law with the extra revenue that came from high inflation and an immigration surge. [crfb](https://www.crfb.org/blogs/has-recent-economic-boom-offset-88-cost-tax-cut)[cbo](https://www.cbo.gov/system/files/2025-09/61644-2017-Tax-Act.pdf)

The answer varies by tax and country. One economic model estimated that in the long run 32% of a US cut in taxes on work and 51% of a cut in taxes on returns to savings and investment would pay for itself. The same study placed Denmark and Sweden past the peak for the second kind of tax. These are model estimates, not direct observations. Partial payback is common in them, while full payback is a special case that has to be shown. [nber](https://www.nber.org/system/files/working_papers/w15343/revisions/w15343.rev0.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using a formula, explain why a tax on an easily moved base reaches its revenue peak at a lower rate than a tax on a base that is stuck. Use "mechanical" and "behavioural".

> [!check]- Answer & Why  
> A rate rise gains money mechanically from the base that was there before, and loses money behaviourally on whatever leaves. When leaving is easy, each step up drives away more of the base, so the loss catches up with the gain sooner. It also leaves less base to collect the higher rate from. The peak is where the two forces just cancel.

> [!question] 2. A new case  
> A port charges $10,000 a year for each registered cargo ship and has 500 ships. A minister says cutting the fee to $8,000 will pay for itself. Owners can register their ships at another port by filing paperwork.
>
> - (a) How many ships are needed after the cut to collect the same revenue?
> - (b) If 560 register, what are the mechanical and behavioural effects?
> - (c) What evidence would you want before believing the minister?
> - (d) Classify these: one owner lawfully registers elsewhere; another uses the port unregistered, against the law.

> [!check]- Answer & Why  
> **(a)** Current revenue is $5,000,000. Solving $8000N = 5{,}000{,}000$ gives $N = 625$. A 20% fee cut needs 25% more ships, because a smaller fee must be collected from proportionally more of them.
>
> **(b)** Mechanical: $(-2000) \times 500 = -1{,}000{,}000$. Behavioural: $8000 \times 60 = +480{,}000$. The net change is a loss of $520,000.
>
> **(c)** Easy paperwork makes a large response **possible**, but does not prove it. Look at how registrations reacted to past fee changes here or at similar ports. Check whether rival ports would match the cut, which would weaken the response. Also ask how many ships would have registered anyway.
>
> **(d)** The first is avoidance, because it is a lawful rearrangement. The second is evasion, because a fee that is owed goes unpaid by breaking the law.

### Retention Anchors

**Core primitives**

- Revenue = rate × base.
- Mechanical effect: rate change × old base.
- Behavioural effect: new rate × base change.
- Revenue-maximising rate: where one more small rise adds nothing.
- Avoidance is lawful. Evasion is not.

**Causal edges**

- Higher rate → stronger reason to escape → smaller base → less revenue than the frozen-base estimate.
- Easier escape → more base lost per step → lower peak.
- More time → usually more ways to adjust → often a lower long-run peak.

**Boundary conditions**

- "Half the rate at which the base vanishes" works for the straight-line examples here, not for every tax.
- No single peak rate applies to all taxes. It depends on the base, the place, the rules and the time allowed.
- A cut pays for itself only if total revenue ends up at least as high as it would have been without the cut.
- The most revenue is not the same thing as the best policy.

## Taxes and Transfers Together

## Taxes and Transfers Together

### Advance Organizer

So far you have asked who really bears one tax. A government budget does many things at once: it **takes** money through taxes and **gives** money through payments. This unit puts both on one page for one household at a time.

**What you need first:**

- **Economic incidence:** who actually ends up poorer because of a tax, whoever hands the money to the government.
- **Average rate:** total tax divided by income.
- **Marginal rate:** the share taken from the *next* dollar earned, including any payment you lose by earning it.
- **Progressive / proportional / regressive:** the average rate rises, stays flat or falls as income rises.

**New everyday terms:**

- **Value-added tax (VAT):** a tax collected in stages as goods are made and sold. In our examples it ends up inside shop prices.
- **Cash transfer:** money the government pays a household without receiving a good or service in return.
- **Market income:** what a household receives before these taxes and transfers.

The households and policies in the worked examples are invented for teaching. Their results follow from the stated assumptions.

> [!question] Entry Prediction  
> A country adds a VAT that takes a **bigger share of income from poorer households**. In the same budget it pays every household the same cash amount.
>
> Must the poorest household be worse off? Must the package as a whole be regressive? Write down your answer and one reason.

> [!check]- Answer & Why  
> **No to both.** It depends on the sizes. The same cash amount is a larger share of a small income than of a large one. If the payment exceeds the VAT the poorest household bears, that household comes out ahead. You cannot tell from the tax alone.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Three households and one tax

Think of a bank statement. To know whether your balance rose, you read deposits as well as withdrawals.

Three households stand for three equally large **income groups**. Out of every $100 spent in shops, $10 is VAT. Assume the whole tax is passed to buyers, and nobody changes how much they earn or spend.

| Monthly | Ana (low) | Ben (middle) | Carla (high) |
| --- | --- | --- | --- |
| Market income | $1,000 | $3,000 | $10,000 |
| Spending | $1,000 | $2,700 | $8,000 |
| VAT borne (10% of spending) | $100 | $270 | $800 |
| VAT ÷ income | 10% | 9% | 8% |
| VAT ÷ spending | 10% | 10% | 10% |

**Burden by income group** means how much each group bears, usually as a share so that different incomes can be compared. The choice of "share of *what*" matters. Against income, this VAT is regressive. Against spending, it is proportional.

Real studies meet the same issue. An OECD study of 27 member countries found that VAT looks regressive when measured against income. Measured against spending, it was roughly proportional or slightly progressive in most of them, though even a roughly proportional VAT could push some households into poverty. [search.oecd.org](https://search.oecd.org/ctp/reassessing-the-regressivity-of-the-vat-b76ced82-en.htm)[dx.doi.org](https://dx.doi.org/10.1787/b76ced82-en)

#### Step 2: Add the payment

The VAT raises $100 + $270 + $800 = **$1,170**. The government pays each household $200 ($600 in total) and keeps $570 for other spending.

| Monthly | Ana | Ben | Carla |
| --- | --- | --- | --- |
| VAT borne | $100 | $270 | $800 |
| Minus cash received | $200 | $200 | $200 |
| **Net tax** (VAT − cash) | **−$100** | **+$70** | **+$600** |
| Net tax ÷ market income | −10% | +2.3% | +6% |
| Compared with no VAT and no payment | gains $100 | loses $70 | loses $600 |

A **negative** net tax means the household receives more than it pays.

**Why each step:**

1. **Fix the comparison.** Here it is "no VAT and no payment". "Gains" has no meaning without it.
2. **Trace the tax** to the people who bear it.
3. **Subtract the cash**, because a household lives on what is left after both.
4. **Divide by income** to compare households of different sizes of income.

#### Step 3: The picture

```mermaid
flowchart LR
    S["Shop sends VAT to treasury"] -->|"trace who bears it"| H["Household bears the tax in prices"]
    H -->|"money taken"| G["Government budget"]
    G -->|"cash transfer"| R["Household receives cash"]
    G -->|"money kept"| K["Other spending, not counted here"]
    H -->|"subtract"| N["Net tax = tax borne minus cash received"]
    R --> N
    N --> Q1["Sign: who gains or loses?"]
    N --> Q2["Share of income: progressive or not?"]
```

#### Step 4: The general rule

Let $Y$ be market income, $T$ the taxes a household **really bears**, and $B$ the cash it receives.

$$
\text{Net tax} = T - B \qquad \text{Net tax rate} = \frac{T - B}{Y}
$$

$$
\text{Income after taxes and transfers} = Y - T + B
$$

Working this out for households across the income range is **net fiscal incidence**. "Fiscal" means to do with the government budget.

It answers two different questions:

| Question | What to look at |
| --- | --- |
| Does this household gain or lose? | The **sign** of $T - B$ |
| Is the package progressive? | Whether $(T-B)/Y$ **rises** with income |

> [!question] Faded Example  
> Same three households. A new **fuel tax** costs Ana $80, Ben $180 and Carla $300 after incidence is traced. Every household gets $120.
>
> Ana is done: $80 - 120 = -40$, which is −4% of income. Complete Ben and Carla. Then say whether the package is progressive all the way up.

> [!check]- Answer & Why
>
> - **Ben:** $180 - 120 = +60$, which is **+2%** of $3,000.
> - **Carla:** $300 - 120 = +180$, which is **+1.8%** of $10,000.
>
> The rates run −4%, +2%, +1.8%. The package is progressive from Ana to Ben but slightly **regressive from Ben to Carla**. Check every step up the income range. One comparison of bottom with top would hide what happens in the middle.

---

### First-Principles Mechanism & Misconceptions

#### Why netting can reverse the picture

A tax that follows spending takes **more dollars** from those who spend more. An equal payment gives **the same dollars** to everyone. Put together, money can move from high spenders to low spenders even though the tax alone looked regressive.

#### Misconception 1: "One regressive tax makes the whole budget regressive"

> [!question] Predict  
> The VAT above takes 10%, 9% and 8% of income. Is the VAT-plus-$200 package regressive?

> [!check]- Answer & Why  
> **Refute:** The net rates are −10%, +2.3% and +6%. They **rise** with income, so the package is progressive.
>
> **Repair:** "Regressive" describes whatever you measured. A label for one tax does not carry over to the whole set of taxes and payments.

#### Misconception 2: "Seeing who pays tells you who gains overall"

> [!question] Predict  
> Ana pays VAT every time she shops. The shop sends the money to the treasury. Who is the loser here: the shop, Ana, both or neither?

> [!check]- Answer & Why  
> **Refute:** Under our full pass-through assumption, the shop sends the money but Ana bears the $100 through prices. She also receives $200, so overall she **gains** $100.
>
> **Repair:** There are three separate questions. Who *sends* the tax? Who *bears* it? After payments, who *comes out ahead*? As in "Firms Don't Bear Taxes, People Do", the first does not settle the second. The second does not settle the third.

#### The equity–efficiency trade-off

**Equity** here means how fairly income or burdens are shared. People can disagree about what is fair. **Efficiency** means losing as little value as possible to changed behaviour, the deadweight loss you met earlier.

Suppose the government wants Ana to gain **$500**, while still keeping $570.

**Design P (phased out):** VAT stays at 10%. Ana gets $600. The payment shrinks by 30 cents for each dollar earned above $1,000, reaching zero at $3,000.

**Design U (universal):** Everyone gets the same payment $P$, funded by a VAT share $t$ of spending. Total spending is $11,700.

Ana's target is $P - 1{,}000t = 500$, so $P = 500 + 1{,}000t$. The budget must satisfy:

$$
11{,}700t = 3P + 570
$$

Substituting gives $8{,}700t = 2{,}070$, so $t \approx 23.8\%$ and $P \approx \$738$.

|  | Design P | Design U |
| --- | --- | --- |
| Ana's net gain | $500 | $500 |
| VAT share of spending | 10% | about 23.8% |
| Taken from Ana's next $100 earned | $37 | about $23.80 |
| Who faces the higher rate | those in the phase-out range | everyone who spends |

**Where $37 comes from:** Ana earns $100 more and loses $30 of payment. She spends the remaining $70, which includes $7 of VAT. So $30 + 7 = 37$.

The **equity–efficiency trade-off** is this tension: moving more to poorer households can require rates that discourage earning, buying or trading.

- Design P costs less in total, but puts a high marginal rate on lower-middle earnings.
- Design U avoids the phase-out, but needs a much higher VAT on all spending.

The tables alone cannot say which loses less value. That depends on how strongly people respond (elasticity) and how many face each rate.

**Boundary conditions:**

- These tables are the **mechanical** effect. If people work or spend differently, revenue and burdens change.
- They count cash only. Whatever the $570 buys, such as schools or clinics, could also help households and is left out.
- A badly designed policy may leave room to improve fairness *and* efficiency together. The trade-off does not mean every fairer change must cost efficiency.

> [!question] Checkpoint  
> In one or two sentences: why is "Design P is cheaper, so it has no efficiency cost" wrong?

> [!check]- Answer & Why  
> Withdrawing the payment works like a tax on extra earnings. Ana loses $37 of her next $100 even though the VAT share is only 10%. A smaller budget cost does not mean a small marginal rate.

---

### Contrasting Cases

Same households and same 10% VAT. Only the payment changes.

|  | **Case A: $200 each** | **Case B: $50 each** |
| --- | --- | --- |
| Ana's net tax | −$100 (−10\%) | +$50 (+5%) |
| Ben's net tax | +$70 (+2.3\%) | +$220 (+7.3%) |
| Carla's net tax | +$600 (+6\%) | +$750 (+7.5%) |
| Progressive? | Yes | Yes |
| Does Ana gain? | **Yes** | **No** |

Case B is the trap: a package can be progressive and still leave the poorest household with less money.

This happens in measured data too. Higgins and Lustig studied 17 developing countries. In 15, the tax and transfer system was progressive and reduced poverty. Yet in 10 of those, at least a quarter of poor people paid more in taxes than they received in transfers. [sciencedirect](https://www.sciencedirect.com/science/article/pii/S0304387816300220)

**Non-example:** "Carla pays $800 of the $1,170 VAT, about 68%, so the VAT system is good for Ana."

This is **not** net fiscal incidence. It shows who supplies the revenue. It leaves out what Ana receives and what the $100 means relative to her income.

**Averages can hide households.** If some families at Ana's income never receive the $200, they are $100 worse off. An average for the group could still look positive. Ask both "what happens to the group?" and "who inside it is missed?"

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain how a tax that is regressive against income can be part of a package that helps poorer households.

> [!check]- Answer & Why  
> The household's position depends on tax borne **minus** cash received. An equal payment is a larger share of a small income, and it can exceed the tax a low-spending household bears. It *can* help, but only if the payment is large enough and actually reaches the household.

> [!question] 2. Discrimination  
> Net taxes are $30 on an income of $1,000, $150 on $3,000 and $900 on $10,000. Is the package progressive? Does the poorest household gain?

> [!check]- Answer & Why  
> The rates are 3%, 5% and 9%, so it is **progressive**. The poorest household still **loses** $30. Progressive compares shares across households. Gain or loss depends on the sign for each one.

> [!question] 3. Novel transfer  
> A government considers removing the 10% VAT on rice. Ana, Ben and Carla spend $300, $600 and $900 on rice. Assume prices fall by the full tax and purchases are unchanged.
>
> Compare this with keeping the VAT and using the same money for equal cash payments.

> [!check]- Answer & Why
>
|  | Ana | Ben | Carla |
| --- | --- | --- | --- |
| Saving from rice exemption | $30 | $60 | $90 |
| Saving ÷ income | 3% | 2% | 0.9% |
| Equal cash instead | $60 | $60 | $60 |
>
> The exemption costs $180. It helps Ana most **as a share of income**, but gives Carla the most **dollars**. Equal cash costs the same, doubles Ana's help, leaves Ben's unchanged and gives Carla less.
>
> The result depends on cash reaching households. A family that buys far more rice than others at its income could also do better under the exemption.

The real-world evidence points in a similar direction, with a condition. A World Bank paper drawing mainly on OECD evidence concludes that reduced VAT rates support poorer households less effectively than cash payments aimed at them, where a government can deliver such payments. A separate study found that fully compensating every poor household for losing reduced rates is very difficult. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/bitstreams/cfab3d8a-fb71-4af5-97c4-d5fad3fc2c60/download)[openaccess.wgtn.ac.nz](https://openaccess.wgtn.ac.nz/articles/thesis/The_Distributional_Effects_of_Value-Added_Taxes_in_OECD_Countries/17151065)

> [!question] 4. Spiral link: incidence, average and marginal  
> (a) A minister says, "Shops pay the VAT, so households bear nothing." Suppose only 60% is passed into prices. What happens to the other 40%?
>
> (b) Under Design P, Ana's average net tax rate is −50%, yet her marginal rate is 37%. How can both be true?

> [!check]- Answer & Why  
> **(a)** Ana bears $60 through prices, not $100. The other 40% does not vanish. It falls on people behind the shops and suppliers, such as owners or workers. Add it to *their* households. The legal duty to send the tax does not tell you this split.
>
> **(b)** The average rate describes her whole position: $(100 - 600)/1{,}000 = -50\%$. The marginal rate describes what happens to the **next** $100. A household can be a large net receiver and still keep only $63 of an extra $100.

---

### Retention Anchors

**Primitives**

- Net tax = tax **borne** − cash received.
- Burden by income group needs a stated denominator: income or spending.
- Net fiscal incidence applies the netting across the income range.

**Causal edges**

- Who sends the tax → *trace incidence* → who bears it → *subtract cash* → who gains or loses.
- Larger equal payment → needs more revenue if other spending is protected.
- Faster phase-out → higher marginal rate in that range.

**Refuted shortcuts**

- A regressive tax does **not** by itself make the budget regressive.
- A list of who pays does **not** show who gains.
- Progressive does **not** guarantee that the poorest gain.

**One-line recall:** *Trace it, net it, divide it, then check the next dollar.*

**Next:** Score a Tax Proposal, Unaided.

## Score a Tax Proposal, Unaided

## Score a Tax Proposal, Unaided

### Advance Organizer

**Goal.** You will take a tax proposal you have never seen and write a judgement that says what is gained, what is given up, and by whom.

**When to use this.** Use it whenever someone proposes to add, remove, raise, lower or swap a tax.

**Three things you already have:**

- **Double the rate, more than double the harm:** the value destroyed by lost trades grows roughly with the *square* of the tax rate.
- **Revenue is a rate times a moving base:** the base (the thing being taxed) can shrink or grow when the rate changes.
- **Taxes and transfers together:** judge what each household pays minus what it gets back.

**Two new tools:**

- The **four-lens scorecard** asks four separate questions about one proposal.
- A **trade-off verdict** is a short conclusion that names the gain, the sacrifice, the people on each side, and the priority that decides between them.

| Lens | Question | Tools you already have |
| --- | --- | --- |
| **Incidence** | Who *really* ends up paying, or being relieved? | Elasticity (how strongly people respond to price), capitalisation (future taxes built into today's asset price), short run and long run |
| **Efficiency** | Which worthwhile activity stops or starts? | Tax wedge, deadweight loss, marginal rate |
| **Revenue** | How much money arrives after people respond? | Rate times moving base |
| **Fairness** | How do the gains and losses line up with people's ability to pay? | Progressive or regressive, net of transfers |

```mermaid
flowchart TD
    A["Tax proposal"] --> B["Start: name the baseline and every change"]
    B --> C["Lens 1, Incidence: who pays or is relieved?"]
    C --> D["Lens 2, Efficiency: what activity stops or starts?"]
    D --> E["Lens 3, Revenue: rate times the base after response"]
    E --> F["Lens 4, Fairness: how does the pattern match ability to pay?"]
    C -->|"supplies the names"| F
    F --> G["Trade-off verdict: gain, sacrifice, for whom, what would change the call"]
```

> [!question] Entry Prediction  
> The town of Riverbend (invented figures) taxes property at 1% a year. Its land is worth $400 million and its buildings $600 million, so the tax raises $10 million.
>
> The mayor proposes taxing **land only**. An aide says: "Easy. 2.5% of $400 million is still $10 million, and since nobody can make less land, nobody is hurt."
>
> Predict: will 2.5% raise $10 million? Is anyone hurt?

> [!check]- Answer & Why  
> **No, and yes.** A higher yearly tax on land makes land less valuable to own, so its price falls. The base shrinks, and 2.5% raises only $8 million.
>
> Today's landowners are hurt, because the price of what they own drops.
>
> The aide mixed up two claims. "The tax does not reduce the amount of land" is about **efficiency**. It says nothing about **who loses** or **how much money arrives**.

### Conceptual Why + Worked Example

**Why four lenses?** Each can give a different answer for the same tax. A tax can destroy very little value and still land heavily on people with little cash. If you ask only one question, you miss the others.

**Why this order?** Incidence tells you who reacts and whose asset prices move. Those reactions decide what activity changes, which decides how much money arrives. Fairness comes last because it needs the names and amounts.

#### Start: baseline and changes

The baseline is what happens without the reform: the 1% property tax stays. The swap makes **two** changes, and you must score both.

1. The tax on buildings goes from 1% to zero.
2. The tax on land goes from 1% to a new rate, $t$.

Assume money can earn 5% a year elsewhere, and that the rent land earns before tax does not change. "Rent" here means what the use of the land is worth each year, whether the owner collects it from a tenant or enjoys it directly.

#### Lens 1: Incidence

A buyer of land pays a price $P$ at which the rent left after tax, $R - tP$, equals a 5% return:

$$
R - tP = 0.05P \quad\Longrightarrow\quad P = \frac{R}{0.05 + t}
$$

Today $P = 400$ and $t = 0.01$ (money in millions), so $R = 400 \times 0.06 = 24$.

- **The higher land tax** falls on whoever owns land when the reform is announced. It is capitalised: the price drops at once. In this model tenants pay no extra, because the amount of land is unchanged and so is what people will pay to use it.
- **The removed building tax** first helps owners of existing buildings, since they cannot be copied overnight. Over years, more construction pushes rents down and passes much of the gain to tenants.

This is the lesson of *Short Run, Long Run, and Prices of Assets*: the name on the tax bill does not settle who bears the tax, and the answer can change with time.

#### Lens 2: Efficiency

Take a building that costs $1,000,000. With no building tax, it needs $50,000 a year in rent to be worth building (5%). With the 1% tax, it needs $60,000.

A project that would earn $55,000 is worthwhile but **does not get built** under the old tax. That is a lost trade, and removing the tax recovers it. (Upkeep and wear are ignored here.)

The land tax is the same whether the owner builds or leaves the lot empty. Changing behaviour does not shrink the bill, so in this model it creates no deadweight loss. **Efficiency: gain.**

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Left, a short building with dashed unbuilt floors under a building tax. Right, an empty lot and a built lot of equal size carrying equal land tax tags.](Attachments/ch02_it06_v1.webp)
*A building tax can be avoided by building less; a land tax cannot.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

#### Lens 3: Revenue

First test the aide's 2.5%: $P = 24 / 0.075 = 320$, so revenue is $0.025 \times 320 = 8$. That is **$2 million short**.

Now solve for the rate that raises 10:

$$
t \times \frac{24}{0.05 + t} = 10 \;\Rightarrow\; 24t = 0.5 + 10t \;\Rightarrow\; t \approx 3.57\%
$$

**Plug-in check:** the land price is $24 / 0.0857 = 280$, and $3.57\%$ of 280 is 10.

So revenue can be matched, but only at a much higher rate than the aide said. **Revenue: unchanged, if the rate is set correctly.**

#### Lens 4: Fairness

Compare four properties, each worth $1,000,000 today. The last column is the short-run change in what the owner's property would sell for.

| Property (land + building) | Yearly bill now | Yearly bill after | Change in value |
| --- | --- | --- | --- |
| Apartment block ($200k + $800k) | $10,000 | $5,000 | +$100,000 |
| Town-average mix ($400k + $600k) | $10,000 | $10,000 | 0 |
| House on a big lot ($600k + $400k) | $10,000 | $15,000 | −$100,000 |
| Vacant lot ($1,000k + $0) | $10,000 | $25,000 | −$300,000 |

*Why the values move:* every land price falls 30% (400 to 280). Existing building prices rise 20% at first, because a yearly return of 6% before tax is now kept in full where only 5% is needed.

Building-heavy properties win and land-heavy properties lose. This does **not** yet tell you whether the reform is progressive or regressive, because property type is not income. A retired couple with a small pension and a big lot could be hit hard. A wealthy owner of a tall block could gain.

#### The trade-off verdict

> Compared with keeping the property tax, the land-only tax **gains** more worthwhile construction and, over time, is likely to lower rents for tenants, with the same revenue at about 3.57%. It **sacrifices** the wealth of today's land-heavy owners, including vacant-lot holders and some households with little cash. I would back it if more building matters more to you than shielding current landowners, ideally letting cash-poor owners delay payment until they sell. I would change my call if assessors could not value land separately from buildings, or if the losers turned out to be mostly low-income households.

Notice that the verdict does not add the lenses into one score. **A good proposal does not have to win on every lens.** This one improves efficiency, holds revenue steady, and imposes a real loss on an identifiable group. Whether that trade is worth it depends on a priority, so state the priority openly.

### Faded Example: "Make the Tourists Pay"

Harbour City proposes raising its hotel tax from $5 to $10 per room-night and sharing the extra money equally among its 100,000 households.

**Given:**

- Before tax, a room sells for $100 today, and 1,000,000 nights are sold.
- In the short run, supply elasticity is 0.5 and demand elasticity is 1.5 (sizes, ignoring minus signs).
- Under the new tax, nights fall to 982,000.
- With straight-line curves, having no tax at all would mean 1,018,000 nights.

**Start (done for you):** the baseline is the $5 tax. The changes are a tax rise of $5 and a new equal rebate.

> [!question] Fill in the missing steps  
> **A. Incidence.** How much of the extra $5 do guests bear in the short run? Who bears the rest?
>
> **B. Revenue.** What is the *extra* revenue, and the rebate per household?
>
> **C. Efficiency.** A lost-trade triangle is half × tax × nights lost compared with no tax. Find it at $5 and at $10.
>
> **D. Long run and fairness.** What changes once hotel supply can adjust? Who gains and who loses?
>
> **E. Verdict.** Write two or three sentences: gain, sacrifice, for whom.

> [!check]- Answer & Why  
> **A.** The guest share is supply elasticity divided by the sum of both: $0.5 / (0.5 + 1.5) = 25\%$. Guests bear $1.25 and hotels bear $3.75. Hotels cannot quickly move their rooms elsewhere, so they have the weaker outside option. "Make the tourists pay" is mostly false in the short run.
>
> **B.** New revenue is $10 \times 982{,}000$, or $9.82 million. Old revenue was $5 million. The extra $4.82 million is about **$48 per household**. Doubling the tax did not quite double revenue, because the base moved.
>
> **C.** At $5: $0.5 \times 5 \times 18{,}000$, or $45,000. At $10: $0.5 \times 10 \times 36{,}000$, or $180,000. The loss is four times as large, so the reform adds $135,000. Most of the money collected is moved from one group to another; this part is destroyed.
>
> **D.** Supply becomes more elastic as fewer hotels are built or kept open. More of the tax then shifts to guests, nights fall further, revenue is lower, and hotel workers may lose hours or jobs. Residents gain an equal rebate, which is a larger share of a small income. Hotel owners, staff and guests carry the cost.
>
> **E.** Sample: "Residents gain about $48 per household in the short run. Hotel owners bear most of the new burden at first, guests a quarter, with a modest efficiency loss that could grow as supply adjusts. I would back it if a transfer to residents outweighs the risk to hotel jobs, and reconsider if nights fell much faster than forecast."

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| No baseline | "It raises $10 million" sounds like new money | Ask "compared with what?" |
| Scoring half a swap | You see the tax removed and miss the one added | List every change first |
| Trusting the legal payer | "Hotels remit it, so hotels pay it" | Run your incidence audit |
| Frozen base | The 2.5% error | Recompute the base after people respond |
| Mixing time horizons | Short-run winners presented as permanent | Label each claim short run or long run |
| Ignoring rebates and phase-outs | A benefit that shrinks as income rises raises the effective marginal rate | Score taxes and transfers together |
| Forcing one total score | Your priorities get hidden inside the arithmetic | State the deciding priority in words |

**Where the Riverbend result weakens:**

- If an owner's "land value" assessment rises when they build, it works partly like a building tax again.
- If removing the building tax raises demand for land, land rent rises. The price drop and the required rate would then be smaller than calculated.

**Where the scorecard is incomplete:** it does not judge what the money is spent on. It also needs more than this when the purpose of a tax is to discourage the taxed activity itself.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Exempting food  
> Lowland charges a 10% sales tax on all spending: $200 million on food and $800 million on other goods. It proposes to exempt food and raise the rate on other goods to 12.5%, "keeping revenue the same."
>
| Household | Income | Total spending | Of which food |
| --- | --- | --- | --- |
| Lower-income | $20,000 | $20,000 | $8,000 |
| Higher-income | $100,000 | $60,000 | $9,000 |
>
> Spending figures are before tax. Score all four lenses and write a verdict.

> [!check]- Answer & Why  
> **Baseline and changes:** compared with 10% on everything, food goes to zero and other goods go to 12.5%.
>
> **Incidence:** if the tax change passes fully into prices, buyers of food are relieved and buyers of other goods pay more. Full pass-through is an assumption. Shops may pass a tax cut on less completely than a tax rise, so sellers could keep part of the food relief.
>
> **Efficiency:** likely a loss. The base is narrower and the rate higher, and harm grows faster than the rate. Food demand usually responds little to price, so removing its tax recovers little.
>
> **Revenue:** 12.5% of $800 million is $100 million only if other spending does not fall. A higher rate is likely to shrink that base, so the needed rate is probably **above 12.5%**.
>
> **Fairness** (holding spending fixed, at 12.5%):
>
| Household | Bill before | Bill after | Share of income |
| --- | --- | --- | --- |
| Lower-income | $2,000 | $1,500 | 10% → 7.5% |
| Higher-income | $6,000 | $6,375 | 6% → about 6.4% |
>
> The tax becomes **less regressive, but is still regressive**: the lower-income household still pays a larger share of its income.
>
> **Verdict:** "The exemption gains relief for households that spend heavily on food. It sacrifices a broad base and low rate, costs heavy buyers of other goods more, and may fall short of revenue. I would back it if protecting food budgets outweighs the added lost trades and no workable rebate is available."
>
> A strong answer may also compare a third option: keep the broad base and pay lower-income households a rebate.

> [!question] Transfer: A claim of total victory  
> A minister proposes scrapping a 4% tax charged each time a home is sold, and replacing it with a yearly land tax raising the same amount. She says: "It wins on every count." Test the claim.

> [!check]- Answer & Why  
> **Incidence:** today's landowners bear the new yearly tax through lower land prices. Removing the sale tax relieves some mix of buyers and sellers, depending on who has the weaker outside options.
>
> **Efficiency:** likely a gain. A sale tax blocks worthwhile moves. A worker who would gain $15,000 by moving closer to a better job will stay put if the move triggers $16,000 in tax. A yearly land tax is owed whether or not the home changes hands.
>
> **Revenue:** it can be matched only after allowing for the fall in land prices. It would probably be steadier than a sale tax, since sales rise and fall sharply `[Inference]`.
>
> **Fairness:** here the claim fails. Someone who recently paid the 4% now pays a yearly tax as well. An owner who never planned to sell gets a new bill and little relief.
>
> **Verdict:** "The swap gains easier moving and probably steadier revenue. It sacrifices the position of recent buyers and long-staying landowners. I would back it with a credit for sale tax recently paid, if mobility is the priority." The efficiency gain may be large, but it is not a win for everyone.

### Retention Anchors

**Decision triggers**

- "This raises the same revenue" → check whether the base was recalculated.
- "Companies, landlords or tourists will pay" → test incidence.
- "Everybody wins" → look for the person whose bill rises or whose asset loses value.

**Invariants**

- A swap has two sides. Score both.
- The legal payer does not by itself tell you who bears the burden.
- Winning on efficiency does not settle fairness.
- "Unknown, and here is the data I need" is a valid score.

**Verdict sentence to reuse**

> Compared with ___, this gains ___ for ___ and sacrifices ___ from ___. I would support it if ___ matters more than ___. I would change my call if ___.

**Common error traps:** judging from one lens, freezing the base, treating "less regressive" as "progressive", and presenting your own priority as if the numbers had chosen it.

## Chapter 2 Synthesis: What a Tax Costs Beyond the Money It Raises

**The chapter in one line:** a tax moves money and also changes what people do, so judge it by what it raises, what it destroys, and who ends up paying.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Tax rule: rate, base, thresholds"] --> M["Extra cost on the next unit"]
    T["Transfer rule: payment and phase-out"] --> M
    M --> W["Wedge between what one side pays and the other keeps"]
    E["How easily each side can walk away, and time to adjust"] --> B
    W --> B["Behaviour changes"]
    E --> I["Incidence: who really bears the tax"]
    R --> I
    B --> L["Some trades or work stop"]
    L --> D["Deadweight loss: nobody gets it"]
    B --> S["Base shrinks or moves"]
    S --> V["Revenue = rate x base"]
    R --> V
    V -. "can fund" .-> T
    I --> N["Net tax = tax borne - cash received"]
    T --> N
    N --> F["Net tax as a share of income: progressive or regressive?"]
    D --> J["Verdict: revenue, efficiency, fairness"]
    V --> J
    F --> J
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Transfer** vs **deadweight loss** | What money moved from one party to another? | What gains vanished because activity stopped? | Calling all revenue "waste", or missing the harm from a tax that collects little |
| **Marginal** vs **average** rate | What happens if I earn or buy one more? | How large is the total bill compared with the total? | Believing a higher bracket raises the tax on all income |
| **Bracket** vs **cliff** | Does the new rate apply only above a line? | Does crossing a line remove a whole sum at once? | Missing that earning more can leave someone with less |
| **Legal payer** vs **bearer** | Who sends the money to the government? | Whose price, pay or asset value changes? | "Shops pay it, so customers are safe" |
| **Mechanical** vs **behavioural** effect | What would the rate change raise on the old base? | How much does the change in the base add or remove? | Forecasting as if nobody adjusts |
| **Revenue-maximising** vs **best** rate | Which rate collects the most? | Which trade-off among revenue, harm and fairness do we accept? | Treating the top of the revenue curve as the goal |
| **Tax alone** vs **net tax** | Who bears this levy? | Who is better or worse off after cash comes back? | Calling a whole budget regressive because one tax is |
| **Regressive** vs **less regressive** | Does the share of income fall as income rises? | Has that fall merely become smaller than before? | Calling an improvement "progressive" |
| **Avoidance** vs **evasion** | Is the person lawfully changing what they do? | Is the person unlawfully hiding what they owe? | Treating every shrinking base as cheating |

### Interleaved Practice Set

Before calculating, decide which tool each question needs.

> [!question] 1. The river crossing  
> A city taxes boat crossings. Demand and supply are straight lines, there is one market, and there is no earlier tax.
>
| Tax per crossing | Crossings per day |
| --- | --- |
| $0 | 1,000 |
| $2 | 800 |
| $4 | 600 |
| $6 | 400 |
>
> The tax is now $4. A councillor says: "Raise it to $6. That is $2 more on 600 crossings, so $1,200 more a day."
>
> (a) Is the forecast right?  
> (b) What happens to deadweight loss?  
> (c) Compare this with the earlier rise from $2 to $4.

> [!check]- Answer & Why  
> **(a) No.** Revenue is $4 × 600 = $2,400 now and $6 × 400 = $2,400 after. The rise adds **nothing**.
>
> - Mechanical effect: $2 × 600 = +$1,200
> - Behavioural effect: $6 × (−200) = −$1,200
>
> **(b)** Loss goes from ½ × $4 × 400 = $800 to ½ × $6 × 600 = **$1,800**. That is $1,000 more destroyed for no extra money.
>
> **(c)** From $2 to $4, revenue rose from $1,600 to $2,400 (+$800) and loss rose from $200 to $800 (+$600). That rise bought some revenue at a cost. The next one buys none.
>
> **Watch out:** in this example revenue peaks at $5 ($2,500). That does not make $5 the best tax.

> [!question] 2. The extra shifts  
> Mara earns $20,000 and is offered shifts worth $2,000 more. Assume she bears the income tax herself.
>
> - Tax: nothing on the first $10,000, 10\% from $10,000 to $21,000, and 20\% above $21,000.
> - Benefit: $3,000, reduced by 30 cents for each dollar earned above $19,000.
>
> A friend says: "Don't take them. You'll hit the 20% bracket and end up poorer." Is the friend right? What rate does Mara actually face on the extra $2,000?

> [!check]- Answer & Why
>
|  | Earns $20,000 | Earns $22,000 |
| --- | --- | --- |
| Tax | $1,000 | $1,100 + $200 = $1,300 |
| Benefit | $2,700 | $2,100 |
| Take-home | $21,700 | $22,800 |
>
> **The friend is wrong that she ends up poorer:** she gains $1,100.
>
> **But the friend is right to look closely.** Her effective marginal rate is 1 − (1,100 ÷ 2,000) = **45%**, well above the 20% printed in the bracket table, because the benefit is being withdrawn at the same time.
>
> Her average tax rate is only about 5.9% ($1,300 ÷ $22,000), and after the benefit she is a net receiver of $800. If 45% is enough to make her refuse, the government collects nothing on those shifts and the gain from the work is lost.

> [!question] 3. The data levy  
> A levy on mobile data is paired with an equal $500 payment to every household. The figures below are the yearly tax each household **bears**. Assume there are equal numbers of the three types.
>
| Household | Income | Levy borne |
| --- | --- | --- |
| Low | $10,000 | $300 |
| Middle | $40,000 | $600 |
| High | $200,000 | $1,200 |
>
> (a) Is the levy progressive or regressive?  
> (b) Is the levy plus payment progressive or regressive?  
> (c) Does the payment cancel the deadweight loss?  
> (d) Does every low-income household gain?

> [!check]- Answer & Why
>
| Household | Levy ÷ income | Net tax | Net tax ÷ income |
| --- | --- | --- | --- |
| Low | 3% | −$200 | −2% |
| Middle | 1.5% | +$100 | +0.25% |
| High | 0.6% | +$700 | +0.35% |
>
> **(a) Regressive.** The share of income falls as income rises, even though the dollars rise.
>
> **(b) Progressive.** The net share now rises with income.
>
> **(c) No.** The payment is the same however much data a household uses, so the next gigabyte still carries the levy. Extra cash may shift demand a little, but the wedge remains.
>
> **(d) Not necessarily.** A low-income household that relies heavily on data and bears $700 would lose $200. A group figure can hide losers.
>
> The three households pay $2,100 and receive $1,500, leaving $600 per set of three for other uses.

> [!question] 4. The coffee-cart charge  
> A town puts a $3 charge per cup on street coffee carts, but not on cafés. It forecasts $30,000 a month from 10,000 cups. "The cart owners pay, so customers are unaffected."
>
> Afterwards, recorded sales are 2,000 cups. Some customers switched to cafés, and some carts sell cups without recording them.
>
> Assume first that all 8,000 missing cups are no longer sold by carts. Use straight lines, one market and no earlier tax. Then explain what changes once you allow for unrecorded sales.

> [!check]- Answer & Why  
> **On the first assumption:**
>
> - Revenue is $3 × 2,000 = **$6,000**, not $30,000.
> - Deadweight loss is ½ × $3 × 8,000 = **$12,000**, twice the revenue.
> - The triangle uses the 8,000 cups **lost**, not the 2,000 still sold.
>
> **With unrecorded sales:** those cups still happen, so they are not lost trades. The $12,000 figure then overstates the triangle from vanished sales, although hiding sales has its own costs and risks. Switching to cafés is lawful **avoidance**. Failing to record taxable cups is **evasion**.
>
> **On "customers are unaffected":** the owner sending the money does not settle who bears it. Check cart prices, owners' earnings and what switching customers gave up.
>
> **Design lesson:** an easy escape route shrinks a narrow base. A broader base might raise the same money at a lower rate, but you would have to check who bears that tax instead.

### Novel Transfer Challenge

> [!question] The tutoring app's "fairer fee"  
> A private tutoring app takes a flat 15% of each tutor's monthly bookings. It proposes:
>
> - 10% on the first $500 of bookings, and 25\% on bookings above $500
> - a $60 bonus to any tutor whose monthly bookings are **below $800**
>
> The company says: "Small tutors gain, and we will collect more."
>
> Suppose there are 100 tutors like Ana ($400 a month) and 100 like Ben ($1,500 a month).
>
> 1. Before anyone reacts, does the company collect more after paying bonuses?
> 2. Cara has $790 in bookings. Should she accept one more $20 lesson, looking only at this month's money?
> 3. Ben-type tutors each move $500 of lessons off the app. What happens to the company's net revenue? Are those lessons deadweight loss?
> 4. Give a verdict, and name what you would still need to know.

> [!check]- Answer & Why  
> **The key move:** this is not a government tax, but the fee still drives a wedge between what students pay and what tutors keep. The same tools apply.
>
> **1. No, even with bookings frozen.**
>
|  | Old fee | New fee minus bonus |
| --- | --- | --- |
| Ana | $60 | $40 − $60 = −$20 |
| Ben | $225 | $300 |
| 100 of each | $28,500 | $28,000 |
>
> Ana is $80 better off. Ben pays $75 more, and his average fee rises from 15% to 20%.
>
> **2. No.** At $790 she keeps $790 − $122.50 + $60 = $727.50. At $810 she keeps $810 − $127.50 = $682.50. Earning $20 more costs her $45, an effective marginal rate of **325%**. This is a cliff.
>
> **3. Net revenue falls to $15,500.** Each Ben now books $1,000 and pays $175. Compared with the old $28,500:
>
> - Mechanical effect: −$500
> - Behavioural effect: 100 × 25% × (−$500) = −$12,500
> - Total: **−$13,000**
>
> The moved lessons still happen, so their gains are **not** all lost. Any extra hassle or risk of arranging them off the app is a real cost. Lessons that are cancelled altogether are the deadweight loss.
>
> **4. A defensible verdict:** compared with the flat fee, this gains money for tutors with small bookings and sacrifices income from larger tutors, lessons near the $800 line and, on these numbers, company revenue. I would not support the cliff. Withdrawing the bonus gradually, at 30 cents per dollar from $600 to $800, would give a 55% effective rate in that range instead of a sudden loss. That change would also alter the cost of bonuses, so revenue must be recalculated.
>
> **Still needed:**
>
> - **Incidence:** do tutors raise lesson prices, so that students bear part of the fee?
> - **Behaviour:** how many lessons move or disappear, and how many tutors stay just below $800?
> - **Fairness:** do small bookings mean low income? A part-time tutor may have a large salary elsewhere.
>
> **I would change my call if** tutors could not easily leave or bunch below the line, and the cliff were removed.


# Public Goods, Spillovers, and Subsidies

## The Flood Wall Nobody Wants to Fund

## The Flood Wall Nobody Wants to Fund

### Advance Organizer

So far you have asked who really pays a tax and what value it destroys. This chapter asks the next question: **what should public money buy, and why can't ordinary buying and selling handle it?**

Two refreshers:

- **Who buys, who sells, at what price:** in an ordinary market, the seller hands over the good only to someone who pays the price.
- **Compared to what:** the value of a project is the difference between life with it and life without it.

This unit looks at what happens when the seller **cannot** hold the good back from non-payers.

Two words that look alike:

- A **levee** is a wall or raised bank that keeps river water out. This unit also calls it a flood wall.
- A **levy** is a charge that people are legally required to pay.

---

### Entry Prediction

> [!question] Commit before reading on  
> Riverbend has 100 households behind the same stretch of river. A flood wall costs $60,000. Compared with having no wall, it is worth $1,000 to **each** household.
>
> The mayor passes a hat: "Give whatever you like."
>
> Will the hat collect (a) about $100,000, (b) about $60,000, or (c) far less than $60,000? Write down your answer and one reason.

> [!check]- Answer & Why  
> **(c)** is the likely result. The wall is worth $100,000 in total and costs only $60,000. But each household decides about **its own** payment, and that payment barely changes how protected it is. The worked example below shows why.

---

### Intuition to Formalism

#### Step 1: The concrete scene

Picture two neighbours. One put $600 in the hat and the other put in nothing. When the river rises, the wall keeps **both** houses dry. No builder can make the water flow around the wall into only the non-payer's living room.

A new family then moves in behind the wall. Their protection takes nothing away from anyone else's.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A river on one side of a flood wall and three equally dry houses on the other: a payer, a non-payer and a newcomer.](Attachments/ch03_it01_v1.jpg)
*The wall cannot tell who paid, and one more house behind it uses up no protection.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

These are two separate properties:

| Term | Plain test | Flood wall |
| --- | --- | --- |
| **Non-excludable** | Is it impractical to stop non-payers from benefiting? | Yes. The non-payer stays dry too. |
| **Non-rival** | Does one person's use leave just as much for everyone else? | Yes. The newcomer takes nothing from you. |

A good with **both** properties is called a **public good**. "Good" here means anything people value, including a service such as protection.

#### Step 2: Worked example of one household's choice

To keep the arithmetic clean, assume the wall can be built bit by bit: 1% of the money buys 1% of the protection.

**1. Is the wall worth building?**  
Total value is $100 \times \$1{,}000 = \$100{,}000$. The cost is $60,000. Value exceeds cost by $40,000, so the town is better off with it.

**2. What is a fair-looking equal share?**  
$\$60{,}000 / 100 = \$600$. If everyone pays, each household gains $\$1{,}000 - \$600 = \$400$.

**3. What does *your* $600 change?**  
It buys $600 / 60{,}000 = 1\%$ of the wall. To you, 1% of the protection is worth $10. You would give up $600 to get $10. The other value your money creates goes to your 99 neighbours.

**4. Does it matter what the neighbours do?**

| Your gain | The other 99 all pay | The other 99 pay nothing |
| --- | --- | --- |
| **You pay $600** | $1{,}000 - 600 = \$400$ | $10 - 600 = -\$590$ |
| **You pay nothing** | $990 - 0 = \$990$ | $\$0$ |

In both columns, skipping leaves you **$590 better off**.

**5. Add up everyone's choice.**  
Every household faces the same table. If each follows its own money interest, the hat collects nothing. Each gets $0, although each could have gained $400.

This is the **free-rider problem**: when you benefit whether or not you pay, you have a reason to let others pay. If enough people reason this way, the good is underfunded or never built.

#### Step 3: Predicting a shortfall

Real people do not all give zero. Some feel a duty, and some want to be seen giving. In laboratory versions of this choice, people typically contribute part of their money at first, and contributions tend to fall as the game is repeated.

Suppose Riverbend's hat goes like this (illustrative figures):

| Households | Each gives | Total |
| --- | --- | --- |
| 15 | $600 | $9,000 |
| 25 | $200 | $5,000 |
| 60 | $0 | $0 |
| **100** |  | **$14,000** |

The shortfall is $\$60{,}000 - \$14{,}000 = \$46{,}000$. Generosity helped, but it covered less than a quarter of the cost.

#### Step 4: Your turn (faded example)

> [!question] The night watch  
> A street has 50 households. A year of night patrols costs $20,000 and protects the whole street. A full year is worth $700 to each household. Assume 1% of the money buys 1% of the patrols.
>
> 1. Is it worth doing?
> 2. What is the equal share, and what is that share's worth **to the household paying it**?
> 3. If 8 households give the full share and 10 give $100 each, what is the shortfall?

> [!check]- Answer & Why
>
> 1. Yes. $50 \times 700 = \$35{,}000$, which exceeds $20,000.
> 2. The share is $20{,}000 / 50 = \$400$. It buys 2\% of the patrols, worth $0.02 \times 700 = \$14$ to the payer. Paying $400 for $14 is why people hold back.
> 3. Collected: $8 \times 400 + 10 \times 100 = \$4{,}200$. Shortfall: **$15,800**.
>
> The trap is judging by question 1 alone. "Worth it for the street" and "worth it for me to chip in" are different comparisons.

#### Step 5: The invariant rule

Let $n$ be the number of households, $v$ the value of the whole project to each one, and $C$ its cost. With equal values and bit-by-bit building, the trap appears when:

$$
\underbrace{\frac{C}{n} < v}_{\text{worth it together}} \qquad \text{and} \qquad \underbrace{v < C}_{\text{not worth paying for on your own}}
$$

For Riverbend: $\$600 < \$1{,}000 < \$60{,}000$. Both hold.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

```mermaid
flowchart TD
    A["Non-excludable: non-payers are protected too"] --> B["Your protection barely depends on your payment"]
    B --> C["Skipping pays off for each household"]
    C --> D["Money raised falls short of cost"]
    E["Non-rival: one wall serves everyone at once"] --> F["Add all households' values for the same wall"]
    F --> G["Total value exceeds cost"]
    D --> H["Worth building, yet not funded"]
    G --> H
```

For an ordinary loaf of bread, one person eats it, so one person's value counts. For a non-rival wall, 100 households enjoy the **same** wall, so you add all 100 values. Non-excludability then stops that total from turning into payments.

#### Where the prediction weakens

- **One big beneficiary.** If a factory behind the river values the wall at $70,000, it may build the wall alone, and everyone else free-rides.
- **Small, visible groups.** When neighbours know who paid, reputation and pressure can raise contributions.
- **All-or-nothing pledges with refunds.** Suppose money is taken only if pledges reach $60,000. If your $600 might be the amount that decides it, pledging can make sense.
- **Changing technology.** Scrambling a television signal can turn a non-excludable service into an excludable one.

#### Misconception 1: "If people value something, a market will supply enough of it"

**Predict:** A builder knows the wall is worth $100,000 to the town and costs $60,000. It looks like an easy profit.

**Refute:** The builder can collect only what people choose to pay. The wall protects non-payers, so the builder has nothing to withhold.

**Repair:** A market needs value **and** a way to make payment a condition of receiving the benefit.

#### Misconception 2: "A public good is whatever government provides"

**Predict:** A government hands out free sandbags, so sandbags must be a public good.

**Refute:** A sandbag at your door cannot also sit at mine, so it is rival. It can be refused to anyone, so it is excludable. Government provision changes neither fact.

**Repair:** Classify the good by its two properties first. **Who provides it is a separate question.**

#### The lighthouse: separating the problem from the provider

A lighthouse beam is non-rival, and it is hard to hide from a passing ship that has not paid. Economists from John Stuart Mill to Paul Samuelson used lighthouses to argue for government involvement.

In 1974 Ronald Coase examined the history of England and Wales and found that private individuals had built and run a number of lighthouses. They did not row out and pass a hat:

1. The builder obtained a **patent** from the Crown, meaning an official grant of rights.
2. The patent allowed a charge on passing shipping.
3. The charge was collected **when ships reached port**, where a ship could not easily avoid it.

Later writers, including David Van Zandt and Elodie Bertrand, stressed how much this relied on state power: the Crown set up the right to charge and made payment enforceable. After an 1836 law, the remaining private lights were bought out and passed to Trinity House, a chartered body that managed lighthouses.

| What the history supports | What it does **not** show |
| --- | --- |
| A private operator can build and run a public good | That voluntary payments at sea would have funded it |
| Payment can be attached to something excludable, such as port use | That no public authority was needed |

The free-rider problem asks, **"How will beneficiaries be made to pay?"** It does not by itself answer, **"Who should build and run it?"**

One further catch comes from non-rivalry. One more ship using the light costs nothing extra. A charge that keeps a ship away therefore loses value while saving no cost.

---

### Contrasting Cases

| Case | Rival? | Excludable? | Verdict | Who might provide it |
| --- | --- | --- | --- | --- |
| Town flood wall | No | No | Public good | Town, or a contractor paid by levy |
| Unscrambled radio broadcast | No | No, in practice | Public good | Often private firms paid by advertisers |
| Free city sandbags (**non-example**) | Yes | Yes | Private good | City, though a shop could sell them |
| Public hospital bed (**non-example**) | Yes | Yes | Private good | Government or private hospital |

The radio station is useful to compare with the lighthouse. It gives the signal away and earns money from something it **can** withhold: advertising time.

Some goods have only one of the two properties. These mixed cases come in the next unit.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Explain why a household can want the wall built and still refuse to pay. Use the words "non-excludable" and "free-rider."

> [!check]- Answer & Why  
> The wall is **non-excludable**, so the household is protected even if it pays nothing. Its own payment adds little protection **to itself** compared with what it costs. It therefore has a reason to be a **free-rider** and rely on others. Wanting the wall and wanting to pay for it are separate decisions.

> [!question] 2. Discrimination  
> Classify each and give the two tests:  
> (a) a seat in a government-run university lecture hall with limited places;  
> (b) a privately paid fireworks display visible across the whole town;  
> (c) a password-protected film stream.

> [!check]- Answer & Why  
> (a) **Not a public good.** Seats are rival and entry can be refused, even though government provides them.  
> (b) **Public good.** One viewer does not reduce another's view, and stopping townspeople from looking up is impractical. A private payer does not change this.  
> (c) **Mixed case.** It is close to non-rival but excludable, so it fails one of the two tests.

> [!question] 3. Novel transfer  
> A group of 200 farmers wants research on a new planting method, to be published free for anyone to copy. It costs $400,000 and is worth $5,000 to each farmer. Assume each dollar adds progress evenly.
>
> Predict what voluntary giving will do. Then propose a remedy that does **not** require government staff to do the research.

> [!check]- Answer & Why  
> Total value is $200 \times 5{,}000 = \$1{,}000{,}000$, well above the cost. An equal share is $2,000, which buys 0.5% of the research, worth only $25 to the farmer paying. Expect free-riding and a shortfall.
>
> One remedy is a **compulsory levy** on all the farmers, with a research institute or private laboratory hired to do the work. Australia's grain growers, for example, pay a research levy. The levy deals with who pays, and the contract decides who does the work.
>
> A remedy that says only "ask farmers to be generous" may raise something, but it leaves the reason to skip in place.

> [!question] 4. Spiral link: buyers, sellers and who bears the cost  
> Riverbend requires a $600 levy per house and sends the bill to **property owners**, including landlords. Does that prove landlords bear the whole cost? If rents rise after the wall is built, does that prove the levy was passed to tenants?

> [!check]- Answer & Why  
> **No to both.** The bill shows only the **statutory** incidence, meaning who is legally required to pay. The **economic** burden depends on how rents and house prices respond, and on the outside options of landlords and tenants. With the number of houses fixed in the short run, landlords may find the levy itself hard to pass on.
>
> Rents could still rise because a flood-safe home is worth more to tenants. That is higher demand for the protected house, which is different from shifting the levy. To separate the two, compare with similar homes that got a levy without new protection, or protection without a levy.
>
> The link to buying and selling: the levy replaces the missing payment step for the wall, while the rental market can still move money between tenants and owners.

---

### Retention Anchors

**Primitives**

- **Non-excludable:** non-payers cannot practically be kept from benefiting.
- **Non-rival:** one person's use leaves just as much for others.
- **Public good:** has both properties.
- **Free-rider problem:** people benefit without paying, so voluntary funding can fall short.

**Causal edges**

- Non-excludability → weak reason to pay → shortfall
- Non-rivalry → many people's values add up for the same unit
- Shortfall + total value above cost → something worthwhile goes unfunded
- A way to make beneficiaries pay ≠ a government workforce to produce the good

**Refuted**

- ✗ "Government provides it, so it is a public good." → Apply the two tests.
- ✗ "People value it, so a market will supply enough." → Value must be able to turn into payment.
- ✗ "A private lighthouse means voluntary payment was enough." → The charge was backed by the Crown and collected at port.

## Clubs and Commons

## Clubs and Commons

### Advance Organizer

**Where you are:** Chapter 3, Public Goods, Spillovers, and Subsidies (Unit 23 of 56).

**Refresher from "The Flood Wall Nobody Wants to Fund":** a flood wall shelters payers and non-payers alike (**non-excludable**), and sheltering one more house takes nothing from the others (**non-rival**), so each household is tempted to free-ride.

**The problem this unit solves:** those two features can come apart. A good can have one without the other, and each mix fails in its own way. Before you can judge a plan to charge for something, fund it, privatise it or regulate it, you need to know which mix you are looking at.

> [!question] Entry Prediction  
> A fishing ground worked by many boats and an irrigation canal used by many farmers are both "shared".
>
> 1. Is the fish, or the water, the same kind of good as the flood wall's protection?
> 2. Must a shared resource end in ruin unless it is privatised or run by the state?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **No.** A fish caught or a bucket of water drawn is gone for everyone else. The flood wall's protection is not used up.
> 2. **No.** Ruin is a real risk, but some users have written and enforced their own rules for generations. Privatisation and state control are two options among at least three.

### Intuition to Formalism

#### Concrete: four things in a seaside town

- A **bakery loaf**. No payment, no bread. If you eat it, I cannot.
- A **ticketed cinema** with empty seats. No ticket, no entry. Your watching takes nothing from mine.
- An **open fishing ground**. Keeping boats out is hard. A fish you net is one I cannot.
- A **lighthouse beam**. Any passing ship can see it. One ship looking leaves it just as bright.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Two-by-two grid. Top row, users can be shut out: a bakery loaf (used up) and a ticketed cinema with empty seats (not used up). Bottom row, users cannot easily be shut out: a fishing ground (used up) and a lighthouse beam (not used up).](Attachments/ch03_it02_v1.jpg)
*Rows ask whether non-payers can be kept out; columns ask whether one use leaves less for others.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

#### Representational: two questions, four boxes

1. **Can a non-payer be kept out at reasonable cost?** (excludability)
2. **Does one person's use leave less for others?** (rivalry)

|  | **Rival** (use leaves less) | **Non-rival** (use leaves the same) |
| --- | --- | --- |
| **Excludable** | **Private good**: bakery loaf | **Club good**: uncrowded cinema |
| **Non-excludable** | **Common-pool resource**: fishing ground | **Public good**: lighthouse beam |

#### Abstract: the rule

The box depends on **how the good behaves when used**. It does not depend on who owns it or who provides it.

- A **club good** is excludable but non-rival (at least until it gets crowded).
- A **common-pool resource** is rival but hard to exclude people from.

### First-Principles Mechanism & Misconceptions

#### Club goods: you *can* charge, but charging has a cost

Because people can be shut out, a seller can collect money. Because one more user costs almost nothing, any price above that near-zero cost turns away some people who would have gained.

**Worked example: an uncrowded toll bridge.**  
With a ₱50 toll, 1,000 crossings happen each day. With no toll, 1,400 would. An extra crossing adds roughly ₱0 in wear. Assume demand is a straight line between those two points.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Toll revenue | ₱50 × 1,000 = ₱50,000 | Money moved from drivers to the operator. A transfer, not a loss. |
| 2. Crossings lost | 1,400 − 1,000 = 400 | Compare with the no-toll baseline. |
| 3. Value destroyed | ½ × 400 × ₱50 = ₱10,000 | Each lost crossing was worth between ₱0 and ₱50 to someone and cost about nothing to allow. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 260" role="img" style="max-width:520px;width:100%">  
<title>Lost-trade triangle on an uncrowded toll bridge (svg_diagram)</title>  
<line x1="60" y1="200" x2="490" y2="200" stroke="currentColor" />  
<line x1="60" y1="200" x2="60" y2="10" stroke="currentColor" />  
<polygon points="260,110 460,200 260,200" fill="currentColor" fill-opacity="0.2" />  
<line x1="60" y1="20" x2="460" y2="200" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="110" x2="260" y2="110" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="260" y1="110" x2="260" y2="200" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="52" y="114" text-anchor="end" font-size="12" fill="currentColor">₱50</text>  
<text x="52" y="204" text-anchor="end" font-size="12" fill="currentColor">₱0</text>  
<text x="60" y="218" text-anchor="middle" font-size="12" fill="currentColor">600</text>  
<text x="260" y="218" text-anchor="middle" font-size="12" fill="currentColor">1,000</text>  
<text x="460" y="218" text-anchor="middle" font-size="12" fill="currentColor">1,400</text>  
<text x="270" y="240" text-anchor="middle" font-size="12" fill="currentColor">Crossings per day (axis starts at 600)</text>  
<text x="110" y="35" font-size="12" fill="currentColor">Demand</text>  
<text x="340" y="125" font-size="12" fill="currentColor">Lost value: ₱10,000</text>  
<line x1="345" y1="130" x2="305" y2="170" stroke="currentColor" />  
</svg>

**The trade-off:** removing the toll recovers that ₱10,000 of value, but upkeep and construction still need money, and a replacement tax has its own lost-trade triangle and its own people who bear it.

**Boundary condition:** at rush hour each extra car slows the others. The bridge is now **rival**, and a toll does useful work by rationing scarce road space. Rivalry can change with crowding, and excludability can change with technology such as electronic toll readers.

> [!question] Your turn (faded)  
> A fenced, uncrowded park charges ₱40. It gets 500 visitors a day; free entry would bring 700. An extra visitor costs about ₱0. Step 1, revenue, is ₱40 × 500 = ₱20,000. Complete steps 2 and 3, assuming straight-line demand.

> [!check]- Answer & Why  
> Step 2: 700 − 500 = **200** visits lost. Step 3: ½ × 200 × ₱40 = **₱4,000** of value destroyed per day. The ₱20,000 is not part of the loss because it only changes hands. The ₱4,000 goes to nobody.

#### Common-pool resources: why sensible people overfish

Hard to exclude plus rival creates a trap. What I take is all mine. The damage from taking it is spread across everyone who uses the resource.

**Worked example: ten boats, one stock.** One extra tonne is worth ₱100,000 to the boat that lands it. Removing it from the breeding stock lowers the fleet's future catches by ₱150,000 in present value, shared equally.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. My gain | ₱100,000 | I keep the whole catch. |
| 2. My share of the damage | ₱150,000 ÷ 10 = ₱15,000 | Nine-tenths of the loss lands on others. |
| 3. My net | ₱100,000 − ₱15,000 = **+₱85,000** | So I take the tonne. |
| 4. Fleet's net | ₱100,000 − ₱150,000 = **−₱50,000** | The tonne destroys value overall. |
| 5. All ten do it | 10 × (−₱50,000) = **−₱500,000** | Each gains ₱100,000 but bears ₱150,000 of damage. |

Holding back alone does not rescue me. If the other nine fish and I abstain, I lose ₱135,000 instead of ₱50,000. This trap is often called the **tragedy of the commons**.

```mermaid
flowchart TD
    A["Hard to shut users out"] --> C["A fish I leave may be taken by another boat"]
    B["Each catch is rival"] --> D["Future loss is spread over all boats"]
    C --> E["Each boat takes more than is good for the group"]
    D --> E
    E --> F["Breeding stock shrinks"]
    F --> G["Future catches fall"]
```

> [!question] Change one number  
> Keep the figures but use 2 boats, then 1. Does a boat take the extra tonne?

> [!check]- Answer & Why  
> With 2 boats, my share of the damage is ₱75,000, still below ₱100,000, so I **take it**. With 1 boat, I bear all ₱150,000, so I **leave it**. Overuse comes from the gap between what a user gains and what that user bears. A single owner closes the gap. So can a rule that makes a breach costly.

#### Community governance of commons: the third route

**Community governance** means the users themselves decide who may take, how much, who does the upkeep, and what happens to rule-breakers.

Elinor Ostrom studied long-lasting cases and found no single rulebook that was best everywhere. What she did find were recurring design features. In plain words, the main ones are: [pressbooks](https://pressbooks.pub/cisi/chapter/sustaining-the-commons-11/)

| Feature | Question to ask | Why it works |
| --- | --- | --- |
| Clear boundaries | Who is in, and what is covered? | Restraint is not handed to outsiders. |
| Burdens match benefits | Do those who take more contribute more? | Members see the deal as fair. |
| Users shape the rules | Can those affected change them? | Rules fit local conditions. |
| Monitoring | Who checks, and do they answer to users? | Cheating gets seen. |
| Graduated penalties | Do punishments rise with repeat offences? | Cheating stops paying, without expelling people for one slip. |
| Cheap dispute settlement | Where do quarrels go? | Conflicts do not break the group. |

These are conditions that tend to accompany survival. They are not a guarantee.

#### Misconception 1: "Shared resources and public goods are the same thing"

> [!question] Predict  
> A village pond and a street lamp are both free to everyone. Ten times as many people start using each. What happens?

> [!check]- Answer & Why  
> **Refute:** the lamp lights ten times as many walkers about as well as before. The pond's water or fish run short.
>
> **Repair:** "shared" or "free" only answers the exclusion question. Ask the rivalry question too. A public good's main danger is **too little provision** (free-riding on the cost). A common-pool resource's main danger is **too much use**.

#### Misconception 2: "A commons is doomed unless privatised or state-run"

> [!question] Predict  
> Which would you expect to last longer: a fishery under a national government's catch limits, or canals run by the farmers themselves?

> [!check]- Answer & Why  
> **Refute:** it depends on how the rules work, not on the label. Canada's state-managed cod fishery collapsed, while some farmer-run canals in the Philippines have lasted for generations. Both are examined below.
>
> **Repair:** ask whether limits match the resource, whether breaches are seen and punished, and whether those in charge act on what users know. A state, an owner or a community can pass or fail that test.

### Contrasting Cases

#### Case A: Newfoundland's northern cod

This was not a lawless free-for-all. Canada had pushed its fishing limit out to 200 miles in 1977, and foreign fishing fell. Domestic fishing then swelled, with Newfoundland's fishers rising from 15,000 in 1975 to 35,000 in 1980. [thecanadianencyclopedia](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

Government catch limits were too generous. Federal scientists had overestimated the stock, and officials also lifted quotas for economic reasons. Inshore fishers challenged the numbers, and scientists later advised halving the quota, advice Ottawa did not follow. [thecanadianencyclopedia](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

By 1992 the breeding stock was down to about 1% of its estimated peak. A ban that July cost nearly 30,000 people in the province their jobs. It stayed in place until 2024, some 32 years later. [thecanadianencyclopedia +2](https://thecanadianencyclopedia.ca/en/article/cod-moratorium-of-1992)

Overfishing is the central story. The simultaneous collapse of capelin and other species suggests that ocean conditions may also have played a part. `[Inference]` [communities.springernature.com](https://communities.springernature.com/posts/climate-hiccups-and-fisheries-management-headaches)

#### Case B: the *zanjeras* of Ilocos

*Zanjeras* are irrigation societies in Ilocos Norte that govern themselves. Some trace back to the Spanish era, one to 1774. [lib.asu.edu](https://keep.lib.asu.edu/system/files/c160/Collaborative_resilience_to_episodic_2015.pdf)[opinion.inquirer.net](https://opinion.inquirer.net/?p=90020)

In Zanjera Danum, a membership share (*atar*) bundles rights with duties: water and a vote on one side, maintenance work on the other. Two design choices stand out: [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)

- A holder's plots are scattered across different blocks, so no one's fortune rests on a single spot along the canal. [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)
- Leaders are paid with plots at the tail end. Their pay is only worth something if water reaches the farthest fields. [seslibrary.asu.edu](https://seslibrary.asu.edu/sites/default/files/seslibrary/cases/zanjera_danum_irrigation_system_philippines_0.pdf)

Lasting does not mean isolated or invincible. A 30-year study of another zanjera found that partly linking up with the national irrigation agency was crucial to its success, and that the link had to be renegotiated repeatedly. The group faced new strain in the 2010s. [mdpi](https://www.mdpi.com/2076-0760/4/3/469)[www2.mdpi.com](https://www2.mdpi.com/2076-0760/4/3/469)

#### Side by side

|  | Northern cod before 1992 | Zanjera canals |
| --- | --- | --- |
| Good | Common-pool | Common-pool water, plus canals needing upkeep |
| Who set limits | Federal officials | Member-based associations |
| User knowledge | Warnings discounted | Built into local rules |
| Burden tied to benefit | Weakly `[Inference]` | Shares carry both |
| Outcome | Collapse | Long survival, with adaptation |

This is a comparison of two cases, not proof that communities always beat governments.

#### Sorting test, including a non-example

| Case | Shut out? | Rival? | Box |
| --- | --- | --- | --- |
| Uncrowded subscription video library | Yes | No | Club good |
| Free city street in a traffic jam | Not cheaply | Yes | Common-pool |
| Groundwater under many private wells | Not cheaply | Yes | Common-pool |
| **Non-example:** cheap rice sold by a government agency | Yes | Yes | **Private good** |

The rice is the trap. Government provides it, but that does not make it a public good.

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Every fisher knows the stock is shrinking. Why does knowing this not stop the overfishing?

> [!check]- Answer & Why  
> Each fisher keeps the whole gain from an extra catch but bears only a share of the damage. A fish left behind may be taken by someone else. Information alone changes neither fact. Something must change what a user gains or bears, or limit what a user may take.

> [!question] 2. Discrimination  
> Classify: (a) a half-empty gym with members only; (b) a forest anyone nearby can cut; (c) a storm warning broadcast on radio; (d) a seat on a full provincial bus.

> [!check]- Answer & Why  
> (a) **Club good**: excludable, non-rival while uncrowded. (b) **Common-pool**: hard to exclude, and a felled tree is gone. (c) **Public good**: anyone can tune in, and one listener takes nothing from another. (d) **Private good**: fare required, and an occupied seat is unavailable.

> [!question] 3. Put a number on the rule  
> In the ten-boat example, a fisher nets ₱85,000 by taking the forbidden tonne. How large must a fine be to deter this if every breach is caught? If only one breach in two is caught?

> [!check]- Answer & Why  
> Caught every time: **more than ₱85,000**. Caught half the time: the fine averages out to half its size per breach, so it must be **more than ₱170,000**. Weak monitoring demands harsher fines, which is why checking and penalties have to be designed together.

> [!question] 4. Novel transfer  
> A lake fishery used by 60 households is shrinking. Plan A sells the lake to one company. Plan B has a national agency set quotas. Plan C gives a village association the power to make rules. Classify the good, then name one thing you would check for each plan.

> [!check]- Answer & Why  
> It is a **common-pool resource**.
>
> - **A:** A sole owner bears the future losses, so has a reason to conserve. But check who bears the burden: the 60 households may lose their livelihood. An owner facing high interest rates, to whom future fish are worth little today, may also fish the lake down.
> - **B:** Check whether stock estimates are sound, whether quotas hold under political pressure, and whether anyone enforces them. Cod shows that a quota on paper is not enough.
> - **C:** Check boundaries (can outsiders be kept out?), monitoring, penalties and whether members share burdens fairly.
>
> No plan wins by its label.

> [!question] 5. Spiral link  
> A zanjera has both a flood-wall problem and a fishing-ground problem. Identify each, and explain how a share tackles both.

> [!check]- Answer & Why  
> **Flood-wall problem:** repairing the dam and canals helps all members, so each is tempted to skip the work. **Fishing-ground problem:** water is rival, so each is tempted to take too much. A share ties a **limited claim on water** to a **duty to work**: you cannot keep the benefit while dodging the cost. This still depends on someone enforcing the duty and the limit.

### Retention Anchors

**Primitives**

- Two questions: can non-payers be kept out, and does use leave less for others?
- Club good: excludable and non-rival.
- Common-pool resource: non-excludable and rival.
- Community governance: users make and enforce the rules.

**Causal edges**

- Near-zero cost of one more user + a price → lost trades.
- Crowding → a club good turns rival → a charge can ration it.
- Private gain + shared damage → overuse.
- Monitoring + rising penalties + fitting limits → restraint pays.

**Refuted**

- "Shared" does not mean "public good".
- A commons is not automatically doomed, and neither privatisation nor state control automatically saves it.
- Government provision does not decide which box a good belongs in.

## Spillovers and Corrective Prices

## Spillovers and Corrective Prices

### Advance Organizer

**Where this fits.** In *The Flood Wall Nobody Wants to Fund* (ch03.it01), a wall protected people whether or not they paid, so each person had a reason to wait for someone else to fund it.

This unit covers a wider family of cases. Something is bought and sold normally, but part of its cost or benefit lands on **someone outside the decision**. That leftover part is a **spillover**.

**The problem it solves.** A buyer compares *their own* benefit with *their own* cost. If other people are also affected, the market can produce too much of one thing and too little of another. You will learn to spot the spillover, put a number on it, and judge a tax or subsidy meant to fix it.

> [!question] Entry Prediction  
> A town has a crowded bridge. Cars crossing in the morning delay bus riders. The town charges each car ₱30, and some drivers stop crossing.
>
> Compared with no charge, is the town as a whole (drivers, bus riders, and government together) **better off, worse off, or unchanged**? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **It can be better off**, if the trips that stop were worth less to their drivers than what they cost everyone, and the charge is about the right size. The money paid only changes hands. The gain comes from *which trips no longer happen*. The numbers below show when this holds and when it fails.

### Intuition to Formalism (Concreteness Fading)

#### A real city first

Stockholm charged cars for crossing into its centre, first as a trial in 2006. The goal was to cut traffic across the boundary by 10–15%. Traffic fell 21% during the trial and was still down 20% five years later. [progress](https://www.progress.org/wiki/eliasson-stockholm-trial-2006/)[thecityfix](https://thecityfix.com/blog/toward-car-free-cities-stockholm-shows-the-sometimes-bumpy-road-to-congestion-charges/)

New York began a similar charge in January 2025. Its state government reports 27 million fewer vehicles entering the zone in the first year, an 11% drop. [governor.ny.gov](https://www.governor.ny.gov/news/less-traffic-better-transit-its-first-anniversary-governor-hochul-celebrates-transformational)

These results show that **a price changes how many trips happen**. They do not by themselves show that the price was the *right size*. For that we need to count value.

#### A small bridge with made-up numbers

Six drivers, A to F, might cross. Each has a different **willingness to pay** for the trip.

- The driver's own cost (fuel and time) is **₱40**.
- Each car also causes **₱30** of delay to bus riders, who have no say in the trip.

That ₱30 is an **external cost**: a cost that falls on people outside the decision, with nobody paying them for it.

The **full cost** of a trip is therefore ₱40 + ₱30 = **₱70**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" style="max-width:100%;height:auto">  
<title>Bridge trips: value against own cost and full cost (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Value of each trip vs. its cost (svg_diagram)</text>  
<g fill="`#6b8fb5`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.4">  
<rect x="78" y="50" width="74" height="260" />  
<rect x="168" y="76" width="74" height="234" />  
<rect x="258" y="102" width="74" height="208" />  
<rect x="348" y="141" width="74" height="169" />  
<rect x="438" y="167" width="74" height="143" />  
<rect x="528" y="193" width="74" height="117" />  
</g>  
<g fill="`#2e9e5b`" fill-opacity="0.55">  
<rect x="78" y="50" width="74" height="78" />  
<rect x="168" y="76" width="74" height="52" />  
<rect x="258" y="102" width="74" height="26" />  
</g>  
<g fill="`#d9534f`" fill-opacity="0.55">  
<rect x="348" y="128" width="74" height="13" />  
<rect x="438" y="128" width="74" height="39" />  
<rect x="528" y="128" width="74" height="65" />  
</g>  
<line x1="70" y1="310" x2="610" y2="310" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="310" stroke="currentColor" />  
<line x1="70" y1="128" x2="610" y2="128" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="70" y1="206" x2="610" y2="206" stroke="currentColor" stroke-width="2" />  
<g font-size="12" fill="currentColor" text-anchor="end">  
<text x="64" y="125">full</text>  
<text x="64" y="139">₱70</text>  
<text x="64" y="203">own</text>  
<text x="64" y="217">₱40</text>  
</g>  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="115" y="44">+30</text>  
<text x="205" y="70">+20</text>  
<text x="295" y="96">+10</text>  
<text x="385" y="121">−5</text>  
<text x="475" y="121">−15</text>  
<text x="565" y="121">−25</text>  
<text x="115" y="298">₱100</text>  
<text x="205" y="298">₱90</text>  
<text x="295" y="298">₱80</text>  
<text x="385" y="298">₱65</text>  
<text x="475" y="298">₱55</text>  
<text x="565" y="298">₱45</text>  
<text x="115" y="330">A</text>  
<text x="205" y="330">B</text>  
<text x="295" y="330">C</text>  
<text x="385" y="330">D</text>  
<text x="475" y="330">E</text>  
<text x="565" y="330">F</text>  
<text x="320" y="356">Green: value above full cost. Red: full cost above value.</text>  
</g>  
</svg>

#### Worked example 1: the external cost

**Step 1. What happens with no charge?** Each driver crosses if the trip is worth at least ₱40. All six cross.  
*Why:* drivers weigh only the cost they themselves pay.

**Step 2. Count total value.** For each trip, take value minus full cost.

$$
30+20+10-5-15-25=15
$$

*Why:* the bus riders' delay is real even though no driver pays it.

**Step 3. Charge ₱30 per trip.** A driver now faces 40 + 30 = 70. Only A, B, and C cross.

**Step 4. Count again.**

$$
30+20+10=60
$$

**Step 5. Explain the change.** Total value rose by 45, exactly the three red pieces (5 + 15 + 25). Trips D, E, and F were worth something to their drivers, but less than they cost everyone.

A charge like this is a **corrective tax**: a tax set to make the decider face a cost they were pushing onto others. (You may also see it called a *Pigouvian* tax, after the economist Arthur Pigou.)

#### Who gains and who loses

| Group | No charge | ₱30 charge | Change |
| --- | --- | --- | --- |
| Drivers (value − own cost − charge) | 195 | 60 | −135 |
| Bus riders (delay harm) | −180 | −90 | +90 |
| Government (charge collected) | 0 | 90 | +90 |
| **Total** | **15** | **60** | **+45** |

The ₱90 collected is a **transfer**: drivers lose it and government gains it. It does not add to or subtract from the total.

A higher total **does not mean everyone gains**. Drivers are worse off unless the revenue comes back to them in some form. That is a fairness question, separate from the efficiency result.

#### The mirror image: external benefit

When a household gets vaccinated, it also lowers the chance that neighbours get sick. That is an **external benefit**: a benefit to people outside the decision, which they do not pay for.

#### Worked example 2: vaccination

A shot costs ₱350 to provide. Each shot gives neighbours ₱200 of protection. Five households value their own protection differently.

| Household | Own value | Full value (own + 200) | Buys at ₱350? | Full value ≥ ₱350? | Buys at ₱150? |
| --- | --- | --- | --- | --- | --- |
| 1 | 500 | 700 | Yes | Yes | Yes |
| 2 | 400 | 600 | Yes | Yes | Yes |
| 3 | 300 | 500 | No | Yes | Yes |
| 4 | 200 | 400 | No | Yes | Yes |
| 5 | 100 | 300 | No | No | No |

**Step 1. Without help,** households 1 and 2 buy. *Why:* they ignore the ₱200 their neighbours receive.

**Step 2. Find the best number.** Households 1 to 4 have full value above cost. Household 5 does not.

**Step 3. Pay ₱200 per shot.** The household price becomes ₱150, and exactly households 1 to 4 buy.

**Step 4. Count the gain.** Households 3 and 4 add (500 − 350) + (400 − 350) = **200** of total value.

This payment is a **corrective subsidy**: government money that lets the decider "feel" the benefit they give others.

#### The abstract rule

$$
\text{full cost}=\text{own cost}+\text{external cost}
$$

$$
\text{full value}=\text{own value}+\text{external benefit}
$$

> **One more unit is worth having only if its full value is at least its full cost.**  
> A corrective tax per unit equals the external cost. A corrective subsidy per unit equals the external benefit. Both are measured at the best quantity.

```mermaid
flowchart TD
    A["Someone decides using own value and own cost"] --> B{"Does it spill onto outsiders?"}
    B -->|No| C["No corrective price needed for this"]
    B -->|"Harms them"| D["Too much happens"]
    B -->|"Helps them"| E["Too little happens"]
    D --> F["Tax each unit by the external cost"]
    E --> G["Subsidise each unit by the external benefit"]
    F --> H["Decision now reflects full cost or full value"]
    G --> H
```

### First-Principles Mechanism & Misconceptions

#### How to size the fix

Use three factors: **how many outsiders × effect on each × peso value of that effect**.

| Case | Calculation (illustrative) | Size |
| --- | --- | --- |
| Congestion | 400 bus riders × 0.05 extra minutes × ₱1.50 per minute | ₱30 per car |
| Vaccination | 0.04 infections prevented in others × ₱5,000 per infection | ₱200 per shot |

Three limits apply:

1. **The spillover changes with quantity.** One more car on a jammed bridge does more harm than on a quiet one. Size the charge at the level you are aiming for.
2. **The inputs are estimates.** The value of a minute or of an avoided illness is debatable, so give a range.
3. **Tax the thing that causes the harm.** A yearly car registration fee does not change whether someone crosses at 8 a.m.

Our bridge also simplifies real congestion, where drivers delay *each other* as well as buses.

#### Who really pays a corrective tax?

As in your incidence audit, **the person who hands over the money need not bear it**. A delivery firm charged at the bridge may pass some of the ₱30 to customers, depending on how strongly each side can respond. The corrective effect works because the price of the harmful activity rises, wherever the bill is first sent.

#### Misconception 1: "The right amount of pollution is always zero"

> [!question] Predict  
> Treat bus delay like pollution. The town could remove all of it by banning cars in the morning. Is the total higher or lower than with the ₱30 charge?

> [!check]- Answer & Why  
> **Lower.** A ban gives a total of 0, against 60 with the charge. The ban removes the harm, and also removes trips A, B, and C, which were worth more than their full cost.

**Refute.** Harm usually comes attached to something useful: transport, food, electricity. Removing all the harm can mean giving up more than you save.

**Repair.** Ask of each unit: *is it worth its full cost?* The best amount of a spillover is often above zero. It **can** be zero, or close to it, when the harm exceeds the value from the first unit, or a cheap clean substitute exists. Phasing out lead in petrol is a good example of aiming for none.

#### Misconception 2: "Every tax creates deadweight loss"

In *Bricked-Up Windows* (ch02.it01), taxing windows led people to block them up. Light and air were lost, and no revenue came from a blocked window.

> [!question] Predict  
> Now suppose the bridge had **no** bus riders and no spillover at all. The town still charges ₱30. What happens to total value?

> [!check]- Answer & Why  
> **It falls by 45.** Without the charge, the total is value minus ₱40 across all six trips: 60 + 50 + 40 + 25 + 15 + 5 = 195. With the charge, only A, B, and C cross: 150. The lost trips D, E, and F were worth 25 + 15 + 5 = 45 more than they cost.

**Refute.** The charge and the drivers' response are identical in both towns. In one, total value rises by 45. In the other, it falls by 45.

**Repair.** A tax destroys value when it stops trades that were **worth more than their full cost**. A well-sized corrective tax stops trades that were worth **less**, so it *removes* a loss that was already there.

"Corrective" is not a free pass. Too large a charge brings the loss back:

| Charge | Who crosses | Total value |
| --- | --- | --- |
| ₱0 | A to F | 15 |
| ₱30 | A, B, C | **60** |
| ₱55 | A | 30 |
| ₱70 | nobody | 0 |

### Contrasting Cases

| Case | Who is outside the decision? | Verdict | Fitting price |
| --- | --- | --- | --- |
| Factory smoke drifting over homes | Residents | External cost | Tax on the emissions |
| A shot that reduces spread of disease | Neighbours | External benefit | Subsidy per shot |
| Morning driving on a jammed road | Other road users | External cost that varies by hour | Charge higher at peak |
| **Non-example:** a new bakery draws customers from an old one | The old baker | Loss passes through ordinary competition | No corrective tax |

The non-example matters. The old baker is hurt, but mainly because customers **chose** to buy elsewhere and their gain comes with that choice. Being affected by other people's purchases and prices is not, on its own, an external cost.

#### Faded example: you finish it

A laundry's wastewater affects 200 households downstream, by ₱0.10 each per batch. The laundry's own cost is ₱50 per batch. Four possible batches are worth ₱90, ₱75, ₱65, and ₱55 to customers.

> [!question] Complete the steps
>
> 1. External cost per batch = ?
> 2. Which batches happen with no tax, and what is total value?
> 3. Which happen with the right tax, and what is total value?

> [!check]- Answer & Why
>
> 1. 200 × 0.10 = **₱20**, so full cost is ₱70.
> 2. All four are worth at least ₱50, so all happen. Total = 20 + 5 − 5 − 15 = **5**. The last two cost more in full than they are worth.
> 3. With a ₱20 tax, only the ₱90 and ₱75 batches happen. Total = 20 + 5 = **25**.
>
> A tax on each *batch* cuts batches but gives no reward for cleaning the water. A tax per unit of pollution would reward both, if it can be measured.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why a corrective tax can raise total value even though buyers pay more.

> [!check]- Answer & Why  
> Buyers ignore the external cost, so some units happen that are worth less than their full cost. The tax makes the decider face that cost, and those units stop. The payment itself is a transfer. The gain comes from no longer producing loss-making units.

> [!question] 2. Discrimination  
> Classify each as external cost, external benefit, or neither:  
> (a) a neighbour burns rubbish and smoke enters your house;  
> (b) you buy a more comfortable chair for your own room;  
> (c) a farmer's flowering trees feed a neighbour's bees, unpaid;  
> (d) many people start buying eggs and the price rises for you.

> [!check]- Answer & Why
>
> - (a) **External cost:** you bear harm from a decision you had no part in.
> - (b) **Neither:** in this description, the buyer gets the benefit and pays the cost.
> - (c) **External benefit:** the neighbour gains without paying.
> - (d) **Neither, in this unit's sense:** the effect travels through the market price. Buyers pay more and sellers receive more.

> [!question] 3. Novel transfer  
> A province proposes a ₱500 tax per gravel-truck trip. Dust harms 60 households by ₱2 each per trip, and road wear not paid for by the hauler is ₱80 per trip. An official says, "Only haulers will pay." Judge the proposal.

> [!check]- Answer & Why
>
> - **Size:** external cost is 60 × 2 + 80 = **₱200**. A ₱500 tax is ₱300 too high. For example, a trip worth ₱350 above the hauler's own cost adds ₱150 after the harm, yet the tax would stop it.
> - **Incidence:** haulers remit it, but builders and their customers may bear part through higher gravel prices. That depends on who has fewer alternatives.
> - **Target:** a per-trip tax may push haulers toward heavier loads, which could increase road wear. A charge linked to load and route may fit better.
> - **Verdict:** a corrective tax is justified, but this one is poorly sized. Start near ₱200 and check the estimates.

> [!question] 4. Spiral link  
> How is the flood wall from ch03.it01 related to an external benefit? Why might a small subsidy to each household be a weak fix there?

> [!check]- Answer & Why  
> Anyone who pays for part of the wall protects neighbours too, so it is a very strong external benefit. Because nobody can be excluded and one person's protection does not use up another's, each household gains little from its *own* payment relative to what everyone gains, and may free-ride. A large shared project usually needs joint funding or community organisation, not just a small price change for each buyer.

### Retention Anchors

**Primitives**

- **External cost:** harm to outsiders that the decider does not pay.
- **External benefit:** gain to outsiders that the decider is not paid for.
- **Corrective tax or subsidy:** a per-unit price set equal to that spillover.

**Causal edges**

- Ignored external cost → too much of the activity.
- Ignored external benefit → too little of it.
- Right-sized price → decisions reflect full cost or value → higher total value.
- Oversized price → worthwhile units are lost.
- Who sends the money → does not settle who bears it.

**Refuted**

- ✗ "Zero pollution is always best." Compare the value of each unit with its full cost.
- ✗ "Every tax destroys value." A well-sized tax on a harmful spillover can add value.

**Audit questions for any proposal:** Who is outside the decision? How large is the effect? Does the price hit the cause? Who finally pays?

## Subsidies: Who Captures the Money?

## Subsidies: Who Captures the Money?

### Advance Organizer

The last unit showed why a government might **subsidise** something with an external benefit. A **subsidy** is government money that makes a deal cheaper for the buyer or more rewarding for the seller. This unit asks the next question: **who ends up richer because of it?** To **capture** a subsidy means to end up with that gain, whoever's name is on the payment.

We need the tax split first, because a subsidy is the same machinery run backwards.

| What you already have | One-line refresher |
| --- | --- |
| Burden split (ch01.it04) | The side that responds less to price (the less **elastic** side) bears more of a tax. |
| Time and asset prices (ch01.it05) | Responses usually grow over time, and expected future gains or losses show up in an asset's price today. |
| Who the law names (ch01.it01) | The law can pick one payer while the market shifts the burden to another. |

> [!question] Entry Prediction  
> A town has exactly 10 flats, and no more can be built this year. All are rented at $1,000 a month. The government now gives **every** would-be renter a $200 monthly **voucher**, a coupon that can only be spent on rent.
>
> What rent will landlords end up asking? (A) $800, (B) $1,000, (C) $1,200. Say why before opening.

> [!check]- Answer & Why  
> **(C) $1,200**, in this deliberately simple town.
>
> At a $1,000 rent, a renter now pays only $800 from their own pocket. More than 10 households want a flat at that price, but there are still only 10 flats. Landlords can raise the rent until the out-of-pocket cost is back to $1,000, where just 10 households want one.
>
> The renter is named on the voucher, but the landlord captures all $200.

### Concrete-to-Abstract Model

#### The street where nothing gets built

Picture that town. Every **voucher holder** can bid more than before. They are bidding for the **same few flats**. The **posted rent** (the rent the landlord asks) goes up, and there is **no new building** to soak up the extra money.

<!-- tapestry-visual:start id=ch03.it04.v1 -->
![Renters holding identical vouchers queue outside a small block of flats while the landlord puts up a higher rent card next to an empty lot with no construction.](Attachments/ch03_it04_v1.webp)
*More money chases the same doors, so the rent sign moves and the building count does not.*
<!-- tapestry-visual:end id=ch03.it04.v1 -->

That is the extreme case. Real markets usually allow **some** response: a spare room gets rented out, or a builder adds a floor. So we need a rule that splits the money.

#### The subsidy wedge

With a tax, the buyer pays more than the seller receives. A per-unit subsidy $s$ reverses this: **the seller receives more than the buyer pays.**

$$
P_s - P_b = s
$$

Here $P_b$ is the buyer's net price (after the subsidy), and $P_s$ is the seller's total receipt per unit. This gap is the **subsidy wedge**. It is a tax wedge with the sign flipped: $t = -s$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 340" role="img" width="100%" font-family="sans-serif" font-size="13">  
<title>Subsidy wedge with steep supply (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<path d="M100 20 V300 H530" />  
<path d="M250 280 L380 20" stroke-width="2.5" />  
<path d="M140 100 L500 280" stroke-width="2.5" />  
<path d="M100 100 H340 M100 180 H300 M100 200 H340 M300 180 V300 M340 200 V300" stroke-dasharray="4 4" opacity="0.6" />  
<path d="M340 100 V200" stroke-width="6" />  
</g>  
<g fill="currentColor">  
<text x="12" y="16">Price (rent)</text>  
<text x="440" y="320">Quantity (flats)</text>  
<text x="386" y="30">Supply (steep)</text>  
<text x="462" y="262">Demand</text>  
<text x="12" y="104">Ps: seller gets</text>  
<text x="12" y="178">P*: old price</text>  
<text x="12" y="208">Pb: buyer pays</text>  
<text x="352" y="142">Sellers' gain: Ps − P*</text>  
<text x="352" y="194">Buyers' gain: P* − Pb</text>  
<text x="287" y="316">Q0</text>  
<text x="333" y="316">Q1</text>  
</g>  
</svg>

Read the thick bar. It is the whole subsidy. The old price $P^*$ cuts it into two pieces: the part sellers gain and the part buyers gain.

#### Subsidy incidence: flip the sign, solve again

**Subsidy incidence** is how the subsidy's value is actually divided between the two sides. Call the demand and supply elasticities $\varepsilon_d$ and $\varepsilon_s$, both written as positive numbers.

The buyer's price changes by $\Delta P_b$. The seller's price changes by $\Delta P_b + s$, because of the wedge. The market still has to clear, so the percentage change in quantity demanded equals the percentage change in quantity supplied:

$$
-\varepsilon_d \frac{\Delta P_b}{P^*} = \varepsilon_s \frac{\Delta P_b + s}{P^*}
$$

Solving for $\Delta P_b$ gives the split:

$$
\text{Buyers' share} = \frac{\varepsilon_s}{\varepsilon_s+\varepsilon_d} \qquad \text{Sellers' share} = \frac{\varepsilon_d}{\varepsilon_s+\varepsilon_d}
$$

These are the same fractions as for a tax. This version assumes a small change in a **competitive market** (many buyers and sellers, none able to set the price alone).

|  | Tax | Subsidy |
| --- | --- | --- |
| Wedge | Buyer pays above seller receipt | Seller receives above buyer payment |
| Quantity traded | Falls or stays put | Rises or stays put |
| Less elastic side | **Bears** more | **Collects** more |

> [!question] Checkpoint: the two extremes  
> What share do buyers get if supply is completely fixed ($\varepsilon_s = 0$)? What if supply can expand without limit at the same price ($\varepsilon_s$ enormous)? Assume demand has some response to price.

> [!check]- Answer & Why  
> **Fixed supply: 0%.** The fraction is $0/(0+\varepsilon_d)$. No extra units can appear, so buyers' extra money only bids up the price. This is the 10-flat town.
>
> **Unlimited supply: close to 100%.** $\varepsilon_d$ becomes tiny next to $\varepsilon_s$, so the fraction approaches 1. Sellers add units without needing a higher price.

#### Subsidy capitalisation: the gain moves into the asset

Suppose a subsidy lets a landowner charge $90 more rent **every year, forever**, with certainty. The interest rate is 5%.

What is that extra income worth today? A bank deposit of $1,800 at 5\% also pays $90 a year forever. So:

$$
\text{Value today} = \frac{\text{yearly gain}}{\text{interest rate}} = \frac{90}{0.05} = 1{,}800
$$

The land's price rises by about $1,800. This is **subsidy capitalisation**: a stream of future subsidy gains gets built into the price of the asset that earns them.

```mermaid
flowchart TD
    A["Subsidy tied to using land"] --> B["Renters of land bid more"]
    B --> C["Yearly land rent rises"]
    C --> D["Land sale price rises now"]
    D --> E["Owner at announcement gains"]
    D --> F["Later buyer pays for the subsidy up front"]
    F --> G["If subsidy is removed, later buyer takes the loss"]
```

A later buyer collects the higher rent but has already paid for it in the purchase price. If the subsidy might end, or supply might catch up, buyers will pay less than the full $1,800.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a rent subsidy, short run and long run

The numbers are made up. Rent is $1,000. A subsidy of $200 per flat per month goes to renters. In the short run, $\varepsilon_s = 0.2$ and $\varepsilon_d = 0.8$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the less elastic side | Supply (0.2 < 0.8) | It predicts that landlords get most. |
| 2. Renters' share | $0.2/(0.2+0.8) = 20\%$, or $40 | The *other* side's elasticity goes on top. |
| 3. Landlords' share | $80\%$, or $160 | The two shares must add to $200. |
| 4. New prices | $P_b = 960$, $P_s = 1{,}160$ | Subtract from and add to the old rent. |
| 5. Check the wedge | $1{,}160 - 960 = 200$ | Confirms the sign is right. |
| 6. Check the market clears | Demand: $0.8 \times 4\% = 3.2\%$. Supply: $0.2 \times 16\% = 3.2\%$ | Both sides choose the same new quantity. |

**Long run:** builders have had time, and $\varepsilon_s = 3.2$. Renters now get $3.2/(3.2+0.8) = 80\%$. They pay $840, and landlords receive $1,040. The voucher is identical, but the split has reversed because supply can now respond.

#### Your turn: a farm payment

A government pays **tenant farmers** $100 a year for each hectare they farm. The market rent for land is $400. Land barely expands: $\varepsilon_s = 0.1$. Farmers' demand for rented land has $\varepsilon_d = 0.9$.

Step 1 is done: **the buyer of land use is the tenant, and the seller is the landowner.**

> [!question] Finish steps 2 to 4  
> 2. How much of the $100 does each side capture?  
> 3. What rent does the landowner now receive, and what does the tenant pay after the subsidy?  
> 4. If the gain lasts forever and the interest rate is 5%, how much does a hectare's price rise?

> [!check]- Answer & Why  
> 2. Tenant: $0.1/(0.1+0.9) = 10\%$, or **$10**. Landowner: **$90**. Land supply is the side that can hardly respond.  
> 3. Rent received: **$490**. Tenant's net rent: $490 - 100 =$ **$390**. The tenant gets the cheque, then hands most of it on through higher rent.  
> 4. $90/0.05 =$ **$1,800**. Only the captured $90 is capitalised into the land, not the full $100.

**Reality check on farms.** A model prediction still needs testing. Standard theory says landowners should get essentially all of a US farm subsidy, but Barrett Kirwan's study found that tenant farmers kept about 75 percent, with about 25 percent going to landowners. He also found that landowners captured more where local rental markets were more competitive. So check whether the competitive assumption fits before trusting the formula's exact number. [econpapers.repec.org](https://econpapers.repec.org/RePEc:ags:umdrwp:42714)[econpapers.repec.org](https://econpapers.repec.org/RePEc:ucp:jpolec:v:117:y:2009:i:1:p:138-164)

#### Misconception 1: "Whoever is named gets the full value"

The name on the payment does not settle the split. In the simple competitive model, paying the renter or paying the landlord gives the same $P_b$ and $P_s$. The evidence shows both why this matters and where the simple model needs care:

- **Housing vouchers.** One study of US metro areas found that making vouchers more generous mainly raised landlords' rents, with little gain in housing quality. [aeaweb](https://www.aeaweb.org/doi/10.1257/pol.20150176)
- **Vouchers and everyone else's rent** is disputed. Susin's 2002 study found a large transfer from unsubsidised low-income renters to landlords, while Eriksen and Ross later found no significant overall effect on market rents. [atlantafed](https://www.atlantafed.org/-/media/documents/news/conferences/2013/resilience-rebuilding/13resiliencerebuildingpaperRoss.pdf)[cbpp](https://cbpp.org/research/housing/vouchers-can-help-families-afford-homes-with-little-impact-on-market-rents)
- **Wage subsidies.** Jesse Rothstein's simulation of the US Earned Income Tax Credit, a payment to low-paid workers, estimated that each dollar spent raises workers' after-tax incomes by only 73 cents, as employers gain through lower wages. This is a model result under his chosen assumptions, not a direct measurement. [nber](https://www.nber.org/papers/w14966)
- **A case that breaks the simple prediction.** Sweden cut a tax that employers paid on young workers, which works like a subsidy for hiring them. Researchers found no rise in young workers' pay relative to slightly older workers, and youth employment up 2–3 percentage points. Firms with many young staff raised pay for all their workers. Here, who legally received the break appears to have mattered. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20171937)

#### Misconception 2: "A $200 subsidy makes the price $200 cheaper"

In the worked example, renters' cost fell by only **$40** in the short run, even though the government paid $200 per subsidised flat. The posted rent rose by $160.

A buyer's price falls by the full subsidy only in limiting cases, such as supply that expands without limit at the same price. Also watch who is **not** subsidised: if only some renters get vouchers and rents rise, the others pay the higher rent with no help.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the formula, explain why the side with fewer good alternatives **collects** more of a subsidy and also **bears** more of a tax.

> [!check]- Answer & Why  
> That side does not change its quantity much when the price moves. With a subsidy, the other side wants to trade more and must offer this side a better price to get it, so the gain flows to the slow responder. With a tax, the other side can pull back, while the slow responder stays in the market and absorbs the worse price. It is the same weak outside option in both cases.

> [!question] 2. Transfer: a wage subsidy  
> The wage is $10 an hour. The government pays eligible low-paid **workers** an extra $2 per hour. Workers' supply elasticity is 0.2 and employers' demand elasticity is 0.6. Assume a competitive market where all workers are eligible.
>
> (a) Find the new posted wage and the workers' take-home pay.  
> (b) Now suppose some workers in the same market are **not** eligible. What happens to them if the posted wage falls?

> [!check]- Answer & Why  
> (a) Here workers are the **sellers**. Their share is $\varepsilon_d/(\varepsilon_s+\varepsilon_d) = 0.6/0.8 = 75\%$, or $1.50. Employers get $0.50. The posted wage falls to **$9.50**, and take-home pay is $9.50 + 2 =$ **$11.50**. The common mistake is to give the "buyer" formula to whoever receives the cheque.
>
> (b) They earn the lower posted wage and get no subsidy, so they are **worse off**. With only some workers eligible, the size of the wage fall would differ from (a), so do not reuse the $0.50 without recalculating.

> [!question] 3. Transfer: removing a payment  
> Mara buys farmland after a yearly per-hectare payment is already well established. She paid a price that included its expected value. The government unexpectedly abolishes it. Is Mara a winner from the original subsidy, and who is likely to have gained?

> [!check]- Answer & Why  
> Mara is not a clear winner: she paid up front for the income she expected. The owner when the payment was introduced (or first expected) got the jump in land value. When abolition lowers the rent the land can earn, the price falls and **Mara bears the loss**. This assumes the payment had been capitalised. To check, look for land prices and rents moving when the policy changed.

### Retention Anchors

**Core primitives**

- **Subsidy wedge:** $P_s - P_b = s$, a tax wedge with the sign flipped.
- **Subsidy incidence:** buyers' share is $\varepsilon_s/(\varepsilon_s+\varepsilon_d)$, and sellers get the rest.
- **Subsidy capitalisation:** expected future captured gains are built into today's asset price.

**Causal edges**

- Less elastic side → larger share of the subsidy.
- More time for supply to respond → usually a larger buyer share.
- Lasting gain tied to a scarce asset → higher asset price → the owner at the time gains.

**Boundary conditions**

- The formula is for small changes in competitive markets.
- Partial eligibility can leave unsubsidised people paying more or earning less.
- Price-setting power, pay norms and slow contract changes can move the real split away from the prediction.

**Four questions for any scheme:** Who can least easily walk away? Over what time span? Is there a scarce asset for the gain to settle into? What price data would prove the call wrong?

## Did the Subsidy Buy Anything New?

## Did the Subsidy Buy Anything New?

A government offers money off electric vehicles (EVs). Every credit gets claimed and the minister calls it a triumph. But some of those buyers had already decided to buy an EV, and the government paid them anyway.

This unit gives you a three-move audit for that problem: **Strip, Price, Sort**.

### Advance Organizer

**Goal.** Given any subsidy, you will work out how much new activity it bought, what each new unit cost the government, and who received the money.

**Two refreshers:**

- **Compared to what?** The *counterfactual baseline* is your best estimate of what would have happened this year without the policy, which may differ from what happened last year.
- **Who captures a subsidy?** Buyers and sellers split the benefit according to how strongly each responds to price, whoever formally receives the money.

**Use this procedure when** a government pays part of a price, gives a rebate (money back) or a tax credit (a cut in your tax bill), or holds a price below cost.

> [!question] Entry Prediction  
> Without a credit, 8,000 EVs would be sold this year. With a $5,000 credit, 10,000 are sold, and every buyer claims it. How much does the government pay **for each EV that exists because of the credit**? Write down a number before opening.

> [!check]- Answer & Why  
> **$25,000**, five times the credit.
>
> The government pays 10,000 × $5,000 = $50 million. Only 10,000 − 8,000 = 2,000 EVs are new. So $50 million ÷ 2,000 = $25,000.
>
> The tempting answer, $5,000, assumes every claimed credit changed someone's decision. Here 8 in 10 changed nothing.

### Conceptual Why + Worked Example

#### Three new ideas

| Move | New idea | Plain meaning | Why you need it |
| --- | --- | --- | --- |
| **Strip** | **Additionality** | The activity that happens *only because of* the policy | Paying for what would happen anyway buys no change |
| **Price** | **Fiscal cost per additional unit** | All government money spent ÷ number of new units | The advertised subsidy per unit hides payments that changed nothing |
| **Sort** | **Targeting and leakage** | *Targeting* is aiming money at a stated goal or group. *Leakage* is money that lands outside that aim | A program can raise sales and still send most money to people it did not mean to help |

```mermaid
flowchart TD
    A["Money paid on subsidised units"] --> B{"STRIP: would this unit<br/>exist anyway?"}
    B -->|Yes| C["Paid, but behaviour unchanged"]
    B -->|No| D["Additional unit"]
    C -->|"still counts as cost"| E["PRICE: total cost ÷ additional units"]
    D --> E
    E --> F{"SORT: who ends up<br/>with the money?"}
    F --> G["Inside the stated target"]
    F --> H["Outside it: leakage"]
```

#### Worked Example A: an EV credit

*Illustrative numbers.* The credit is $6,000. An estimate says 70,000 EVs would sell without it. With it, 100,000 sell and all claim. The goal is **more EVs on the road**.

**Step 1. Strip.** Additional units = 100,000 − 70,000 = **30,000**. The additional share is 30,000 ÷ 100,000 = **30%**.  
*Why:* the baseline, not zero, is the starting line.

**Step 2. Price.** Total cost = 100,000 × $6,000 = **$600 million**. Cost per additional EV = $600 million ÷ 30,000 = **$20,000**.  
*Why:* the government cannot tell the two kinds of buyer apart, so it pays both.

*Check:* when every unit gets the same payment, you can use a shortcut:

$$
\text{cost per additional unit}=\frac{\text{subsidy per unit}}{\text{additional share}}=\frac{\$6{,}000}{0.30}=\$20{,}000
$$

**Step 3. Sort.** Line up all households by income and cut them into five equal-sized groups, called *fifths*.

| Income fifth | Credits claimed | Money received |
| --- | --- | --- |
| Poorest | 1,000 | $6 million |
| Second | 3,000 | $18 million |
| Middle | 6,000 | $36 million |
| Fourth | 15,000 | $90 million |
| Richest | 75,000 | $450 million |

*Why:* a total hides its direction. Here the richest fifth receives 75% of the money.

The table shows who **claims**, which may differ from who **benefits**. If dealers raise the price by $1,500 because of the credit, buyers keep only $4,500 of the $6,000. The government's cost is unchanged.

**Step 4. State the verdict.** "The credit added 30,000 EVs at $20,000 each. Against the goal of new EVs, 70% of the money changed no purchase. Most claims went to the richest fifth."

This is not yet a verdict of "bad". You still have to ask what one extra EV is worth (its external benefit) and whether another design could get it for less.

#### What real evidence looks like

A study of the US federal credit, using 2014 sales and a statistical model of car buyers, estimated that without the subsidies EV purchases would have dropped by around 29 percent, and that 70 percent of credits went to households that would have bought an EV regardless. `[Inference]` If credit sizes were similar across buyers, that is roughly 1 ÷ 0.29, or about 3.4 credits paid per new EV. [nber](https://www.nber.org/digest/jun19/assessing-federal-subsidies-purchases-electric-vehicles)[nber](https://www.nber.org/papers/w25771.ris)

The study also asked "compared to what car?" and found that EVs tended to displace gasoline vehicles that were already relatively fuel-efficient. So each new EV cut less pollution than a comparison with an average car would suggest. [nber](https://www.nber.org/system/files/working_papers/w25771/revisions/w25771.rev0.pdf)

On income, US tax returns from 2006 to 2021 show that the richest fifth received over 80% of EV tax credits. That credit is no longer available for vehicles acquired after September 30, 2025, but the audit method carries over to any rebate. [escholarship](https://escholarship.org/content/qt3j68t131/qt3j68t131.pdf)[irs](https://www.irs.gov/energycreditfaqs)

> **Misconception: "High uptake proves the subsidy worked."** Uptake (how many people claim) counts changed and unchanged decisions together. A subsidy for something people already buy in large numbers will have huge uptake even if it changes nothing.

#### Worked Example B: a universal fuel subsidy

A government holds fuel $0.20 per litre below cost for **everyone**. The stated goal is to **help the poorest two fifths**. Assume the whole discount reaches drivers and riders through the pump price.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![A motorcycle and a large SUV refuel under the same discount; the SUV's pile of savings is much taller than the motorcycle's.](Attachments/ch03_it05_v1.jpg)
*The discount is equal per litre, not per household.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

The picture shows the mechanism: a **same discount per litre** times a **big tank** gives a **large saving**. Now put numbers on one typical household from each fifth, per month.

| Fifth | Income | Litres | Subsidy received | As share of income |
| --- | --- | --- | --- | --- |
| Poorest | $200 | 10 | $2 | 1% |
| Second | $400 | 20 | $4 | 1% |
| Middle | $700 | 35 | $7 | 1% |
| Fourth | $1,100 | 55 | $11 | 1% |
| Richest | $1,600 | 80 | $16 | 1% |
| **Total** | $4,000 | 200 | **$40** | 1% |

**Sort against the goal.** The poorest two fifths get $2 + $4 = $6 of $40, or 15%. Leakage is **85%**. The government spends $40 ÷ $6 = **$6.67 for each $1 that reaches the target**.

*Why the myth persists:* $2 really does matter to a household living on $200. But the richest household gets **eight times** as much money. "The poor would miss it" and "most of it goes elsewhere" are both true.

**Now subtract the taxes (net fiscal incidence).** Suppose the $40 is raised by a tax taking 1% of every income. Each household pays exactly what it receives, so the **net gain is zero for all five**.

Compare handing out the same $40 as equal cash, $8 per household, funded by the same tax:

| Fifth | Poorest | Second | Middle | Fourth | Richest |
| --- | --- | --- | --- | --- | --- |
| Net gain, fuel subsidy | $0 | $0 | $0 | $0 | $0 |
| Net gain, equal cash | +$6 | +$4 | +$1 | −$3 | −$8 |

Cheap fuel also encourages extra driving, which adds deadweight loss and pollution.

Real data point the same way. In developing countries, the richest fifth gets on average six times as much fuel subsidy as the poorest fifth. The fuel type matters: in India, gasoline was the most regressive fuel to subsidize, while low-income households mostly used kerosene, whose subsidy was less tilted toward the rich. [now more ever reforming energy subsidies throughout world +2](https://voxeu.org/voxeu/columns/now-more-ever-reforming-energy-subsidies-throughout-world)

> **Misconception: "Universal fuel subsidies mainly help the poor."** They deliver money in proportion to fuel bought. Households that buy the most fuel collect the most.

### Faded Example: a heat-pump rebate

A heat pump is an electric unit that heats or cools a home. A government offers a $2,000 rebate. Without it, 16,000 units would be installed. With it, 20,000 are installed and all claim. The poorest two fifths make 3,000 of those claims.

> [!question] Fill in the missing steps  
> **Step 1 (done for you).** Goal A is more installations. Goal B is helping the poorest two fifths. Baseline = 16,000.
>
> **Step 2.** Additional units = ______ ; additional share = ______
>
> **Step 3.** Total cost = ______ ; cost per additional unit = ______
>
> **Step 4.** Money leaked under Goal A = ______ ; under Goal B = ______
>
> **Step 5.** A redesign pays only the poorest two fifths. They still make 3,000 claims, of which 1,500 would have happened anyway. Find the new cost per additional unit. What is given up?

> [!check]- Answer & Why  
> **Step 2.** 20,000 − 16,000 = **4,000**; 4,000 ÷ 20,000 = **20%**.
>
> **Step 3.** 20,000 × $2,000 = **$40 million**; $40 million ÷ 4,000 = **$10,000**. The shortcut agrees: $2,000 ÷ 0.20.
>
> **Step 4.** Goal A: 16,000 × $2,000 = **$32 million** (80%) changed nothing. Goal B: 17,000 × $2,000 = **$34 million** (85%) went outside the group. The two leakage figures differ because the targets differ, so always name the goal first.
>
> **Step 5.** Cost = 3,000 × $2,000 = $6 million. Additional = 3,000 − 1,500 = 1,500. Cost per additional unit = **$4,000**. But total new installations fall from 4,000 to 1,500. Targeting bought each unit more cheaply and bought fewer of them. Which matters more depends on the goal.

### Boundary Conditions & Failure Modes

| Where the procedure can break | What goes wrong | What to do |
| --- | --- | --- |
| **"Before vs. after" used as the baseline** | Sales that were already rising get credited to the subsidy | Compare with similar places or people without the policy, or with a forecast |
| **Purchases only moved in time** | A rush before a deadline looks additional, then sales slump | Count over a window that covers both the rush and the slump |
| **No additional units** | You cannot divide by zero | Report "money spent, nothing new bought" |
| **The goal is to transfer money** | A pension need not change behaviour to do its job | Judge it mainly on targeting |
| **Targeting misses eligible people** | Forms and proof rules shut out some of those intended | Count the missed people as well as the leakage |
| **Sharp income cut-offs** | Earning slightly more loses the whole benefit, raising the effective marginal rate | Phase the benefit out gradually |
| **Indirect price effects** | Fuel costs feed into bus fares and food prices | Count these before judging who loses from reform |
| **Expanding the program** | The next buyers may respond differently from earlier ones | Estimate additionality for the *extra* money |

Two of these deserve a closer look.

**Deadlines.** When the US EV credit was given an early end date, commentators reported a jump in sales. Some of that may be purchases pulled forward, so counting only the rush months would mislead. [tax.thomsonreuters.com](https://tax.thomsonreuters.com/news/ev-sales-expected-to-dip-after-credits-expire-sept-30-industry-expert)

**Reform.** Leakage does not mean that removing a fuel subsidy is painless for the poor. An IMF review found that relative to income, the burden of reform was on average spread evenly across income groups, with over half coming through other goods' prices. A sound proposal therefore says what replaces the subsidy for poorer households. [imf](https://www.imf.org/external/pubs/cat/longres.aspx?sk=24184.0)

Design also moves additionality. The EV study's simulations found that giving lower-income households a larger incentive would have been both more cost effective and less regressive. [nber](https://www.nber.org/papers/w25771.pdf)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: fertiliser  
> A government pays $10 per bag of fertiliser. Last year, with no subsidy, farmers bought 700,000 bags. Crop prices have since risen, and analysts estimate farmers would buy 800,000 this year without help. With the subsidy they buy 1,000,000, all subsidised. Small farms buy 250,000 of these. The goal is **more fertiliser use on small farms**.
>
> Run Strip, Price, Sort. State your verdict in two sentences.

> [!check]- Answer & Why  
> **Strip.** The baseline is **800,000**, this year without the policy. Using last year's 700,000 would credit the subsidy with the effect of higher crop prices. Additional = 200,000 bags, or 20%.
>
> **Price.** Cost = 1,000,000 × $10 = $10 million. Cost per additional bag = **$50**.
>
> **Sort.** Large farms receive 750,000 × $10 = $7.5 million, so 75% leaks past the small-farm target.
>
> **Verdict.** "The government pays $50 for each extra bag, and three quarters of the money goes to large farms. It should test a design aimed at small farms."
>
> **Still unknown:** how many of the 200,000 *extra* bags are used on small farms. A 25% share of purchases does not tell you a 25% share of the *additional* purchases.

> [!question] Transfer: a home-buyer grant  
> Headline: "Runaway success! All 10,000 first-home grants of $20,000 claimed in three weeks." The goal is to turn renters into owners. Analysts estimate that 9,000 of these households would have bought anyway, and that the grant pushed up prices of starter homes by $15,000.
>
> What did the government pay per new owner, and who gained?

> [!check]- Answer & Why  
> **Ignore the three weeks.** Fast uptake shows that people like receiving money.
>
> **Strip.** Additional owners = 10,000 − 9,000 = **1,000**.
>
> **Price.** $200 million ÷ 1,000 = **$200,000 per new owner**.
>
> **Sort.** Against the goal, 90% of the money changed no decision. The higher price means home sellers capture about $15,000 of each $20,000, or **$150 million**, and grant buyers keep $50 million. Buyers of starter homes *without* a grant also pay more.
>
> **What could change the call:** evidence of a lower baseline, or of a much smaller price rise (for example, where builders can quickly add homes). Some of the 1,000 may also have only bought earlier, which would make the true cost per new owner even higher.

### Retention Anchors

**Decision triggers**

- "Sold out" or "record uptake" → ask **how many would have acted anyway**.
- "Helps ordinary families" → ask for **money by income fifth**, then subtract the taxes that pay for it.
- Any per-unit discount → ask **who buys the most units**.

**Invariants**

- Additional units = units with the policy − units in the baseline.
- Cost per additional unit = all money spent ÷ additional units.
- Leakage has meaning only after you name the target.

**Error traps**

- Dividing the cost by *all* subsidised units.
- Using last year as the baseline without checking what else changed.
- Treating the person who claims as the person who benefits.
- Confusing "a noticeable share of a poor household's income" with "most of the money goes to the poor".

**The one-line audit:** *Strip out what would have happened anyway, price each extra unit, then follow the money to see who got it.*

## Audit a Subsidy Scheme, Unaided

## Audit a Subsidy Scheme, Unaided

### Advance Organizer

**Goal:** given a subsidy you have never seen, decide whether to adopt, redesign or reject it, and say what evidence would change your mind.

**Use this when** a government pays, per unit or in total, to get more of something.

**Refreshers**

- **Clubs and Commons:** whether people can be shut out, and whether one person's use reduces another's, tells you what a market may undersupply or overuse.
- **Spillovers and Corrective Prices:** when an activity benefits bystanders, the market tends to produce too little, and a per-unit subsidy is one fix.
- **Did the Subsidy Buy Anything New?:** only activity that would *not* have happened anyway counts as additional.
- **Why Double the Rate Is More Than Double the Harm:** raising an already high tax rate destroys disproportionately more worthwhile activity.

> [!question] Entry Prediction  
> A city offers $1,000 for each home solar system. Each system gives neighbours $900 of cleaner-air benefit over its life, valued in today's money. Yearly sales rise from 10,000 to 12,000.
>
> The benefit to bystanders is real. Does the scheme make society better off?

> [!check]- Answer & Why  
> **Not as designed. It loses about $2.08 million per year of sales.**
>
> Only 2,000 systems create a *new* $900 benefit, but the city pays on all 12,000. Raising that money through taxes also does damage beyond the money collected. A real benefit is a reason to *examine* a subsidy, not proof that it works. The worked example below shows the arithmetic.

### Conceptual Why + Worked Example

#### Why a tax-funded dollar can cost more than a dollar

To hand someone $1, the government must raise it. The tax changes behaviour: some work, hiring or trade that was worth doing no longer happens. Suppose that lost value is 20 cents. Then:

- $1 **moves** from taxpayers to recipients. This is a transfer, not destroyed value.
- $0.20 is **destroyed**. Nobody receives it.

The total burden of raising $1 is $1.20. This multiplier is the **marginal cost of public funds**, written $m$. "Marginal" means the cost of raising one *more* dollar.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![A leaking bucket carried from taxpayers to recipients, arriving with less water than taxpayers gave up.](Attachments/ch03_it06_v1.jpg)
*The water that arrives is a transfer; the puddle is value destroyed.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

In the picture, water arriving is the transfer and the puddle is the extra loss. The analogy breaks in one place: no cash actually spills. The "leak" is work and trades that never happen. The leak also tends to grow as tax rates rise.

The size of $m$ is uncertain. Norway's cost–benefit practice has multiplied tax-financed costs by 1.2, while one Statistics Norway model study estimated about 1.05 for income or value-added taxes and about 1.2 for corporate and capital income taxes. Always test whether your verdict survives a different value. [ssb](https://www.ssb.no/en/nasjonalregnskap-og-konjunkturer/artikler-og-publikasjoner/samfunnsokonomiske-kostnader-av-a-kreve-inn-skatteinntekter)

#### Why finding a market failure is not enough

**Government failure** occurs when the government's own action leads to a poor result, possibly worse than doing nothing. Common causes are missing information, badly set rewards, weak checking and officials' own aims.

Northern Ireland's Renewable Heat Incentive aimed to replace fossil-fuel heating with greener fuel such as wood pellets. Cutting pollution is a sound aim. However, design flaws let users of medium-sized biomass boilers claim more in support than the fuel they burned cost. Fuel cost 4.39p per kilowatt-hour, leaving a profit of roughly 1.5p to 2p on each one, under a rate guaranteed for 20 years. The scheme therefore rewarded participants for producing excess heat. [www.niauditoffice.gov.uk +2](https://www.niauditoffice.gov.uk/node/873)

The lesson is to compare an **imperfect market** with the **imperfect government action actually proposed**, not with a flawless one.

#### The six-step audit

```mermaid
flowchart TD
    A["1. Name the failure"] -->|"None found"| T["No efficiency case: judge it as a transfer"]
    A -->|"Spillover or public good"| B["2. Count what is new"]
    B --> C["3. Trace who pays and who keeps"]
    C --> D["4. Weigh, including cost of public funds"]
    D -->|"Net loss"| X["Reject or redesign"]
    D -->|"Net gain"| E["5. Stress-test the government"]
    E -->|"Easy to game or cannot measure"| X
    E -->|"Holds up"| F["6. Rule, and state what would overturn it"]
    X -->|"New design"| B
```

#### The weighing formula

For a per-unit subsidy in an otherwise competitive market, with straight-line supply and demand:

$$
\text{Net gain} = E\,\Delta Q \;-\; \tfrac{1}{2}\,s\,\Delta Q \;-\; (m-1)\,G \;-\; m\,A
$$

| Term | Meaning | Why it is there |
| --- | --- | --- |
| $E\,\Delta Q$ | Outside benefit per unit × extra units | Only new units create new spillovers |
| $\tfrac{1}{2}\,s\,\Delta Q$ | Half the subsidy per unit × extra units | Extra units cost more to make than buyers value them; the gap runs from 0 to $s$ |
| $(m-1)\,G$ | Extra loss on total subsidy spending $G$ | Applies to **every** dollar, including payments for old activity |
| $m\,A$ | Running cost $A$, raised by tax | Staff time and checking use real resources |

The subsidy money itself is not subtracted, because it moves from one group to another. Only the leak is lost.

#### Worked example: the solar rebate

**Facts:** without the rebate, 10,000 systems sell at $4,000. With a $1,000 rebate, sellers raise the price to $4,300, buyers pay $3,300 after the rebate, and 12,000 sell. $E$ = $900, $A$ = $400,000, $m$ = 1.2. A payroll tax billed to employers funds it.

**Step 1: Name the failure.** Cleaner air benefits people who did not buy the system. This is an external benefit. *Without one, the efficiency case would already be gone.*

**Step 2: Count what is new.** $\Delta Q = 12{,}000 - 10{,}000 = 2{,}000$. Only 1 system in 6 is additional. Spending is $G = 1{,}000 \times 12{,}000$, or $12 million. Including running cost, the treasury spends $6,200 per additional system. *This measures budget effectiveness, not yet social gain.*

**Step 3: Trace who pays and who keeps.**

- Buyers' price falls by $700, so buyers keep 70% of the rebate.
- Sellers' price rises by $300, so sellers keep 30%.
- Employers receive the tax bill, but much of a payroll tax is commonly passed to workers through lower wages.

*The name on the rebate form or tax bill does not settle who gains or pays.* About $10 million of the $12 million goes to purchases that would have happened anyway.

**Step 4: Weigh.**

| Item | Calculation | Value |
| --- | --- | --- |
| Outside benefit | 900 × 2,000 | +$1,800,000 |
| Lost-trade triangle | ½ × 1,000 × 2,000 | −$1,000,000 |
| Funding loss | 0.2 × 12,000,000 | −$2,400,000 |
| Running cost | 1.2 × 400,000 | −$480,000 |
| **Net gain** |  | **−$2,080,000** |

*If you wrongly set $m = 1$, the result is +$400,000. Ignoring the funding leak reverses the verdict.* At $m = 1.05$, it is still negative (−$220,000).

**Step 5: Stress-test the government.** Can it verify installations? Can sellers raise prices further? Is total spending capped? Is there a date to review the rate? *A scheme that passed Step 4 could still fail here.*

**Step 6: Rule.** **Reject as designed.** Consider limiting the rebate to households unlikely to buy without it, then audit again, including the cost of identifying them. A much larger outside benefit or far more additional sales could overturn the verdict.

**Link back to corrective prices:** if funding caused no extra loss ($m = 1$), the best rate here would equal $E$, or $900. With $m = 1.2$ and so many existing buyers, no rate of this across-the-board rebate produces a net gain.

### Faded Example

A health ministry offers $10 off each flu vaccine dose. Without it, 100,000 doses sell at $30. With it, the seller's price is $32, the buyer pays $22 and 160,000 doses sell. Each extra dose protects others by $25. Running cost is $100,000 and $m = 1.2$.

**Step 1 (done):** vaccination protects other people, so there is an external benefit.

> [!question] Complete Steps 2 to 6  
> 2. Extra doses = ____; total subsidy spending = ____; treasury cost per extra dose = ____  
> 3. Buyers keep ____%; sellers keep ____%  
> 4. Net gain = ____ − ____ − ____ − ____ = ____  
> 5. Name one way the government could fail here.  
> 6. Verdict = ____, because ____

> [!check]- Answer & Why  
> **Step 2:** 60,000 extra doses; $1,600,000 subsidy spending; $1,700,000 ÷ 60,000 ≈ $28.33 per extra dose.
>
> **Step 3:** buyers keep 80% (price falls $8); sellers keep 20\% (price rises $2).
>
> **Step 4:** $1,500,000 − $300,000 − $320,000 − $120,000 = **+$760,000**.
>
> **Step 5:** for example, clinics claim for doses never given, or the ministry overestimates how many are additional.
>
> **Step 6:** **adopt, with checks on claims**, because the gain survives the triangle, funding loss and running cost.
>
> **Why this matters:** treasury cost per extra dose ($28.33) exceeds the outside benefit ($25), yet the scheme passes. Much of the spending is a transfer, and new buyers also gain some value from their doses. Do not treat every dollar spent as a dollar destroyed.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Extra units are unknown | The result depends on a guess | Compare with similar unsubsidised places; give a range |
| Curved demand or supply | The half-$s$ triangle is only approximate | Treat a result near zero as undecided |
| Public good with no market sales | There is no $\Delta Q$ price formula | Compare everyone's total willingness to pay with $m \times$ total cost |
| Money comes from cutting another programme | The tax multiplier may not be the right cost | Count the value lost from the cut programme |
| Funding tax also reduces a harm | The usual leak may be smaller, or $m$ may fall below 1 | Count the tax's own benefit once |
| Recipients are foreign firms | Their gain may not count in a national audit | Count money leaving the country as a cost |
| The aim is helping poorer households | A total sum ignores who receives the gain | Report fairness separately and state the trade-off |
| Very large scheme | $m$ may rise as taxes rise | Test higher values |
| People adapt to the rules | Early figures stop being reliable | Check whether payment can exceed the cost of claiming it |

A positive sum also does not show that this is the **best** option. Compare it with a corrective tax, a direct rule, a narrower subsidy and doing nothing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A government offers $200 per e-bike "to help commuters." Without it, 20,000 bikes sell at $1,000. With it, sellers charge $1,150, buyers pay $950 and 21,000 sell. Each extra bike creates $150 of outside benefit. Running cost is $200,000 and $m = 1.2$.
>
> Run the audit. Give a verdict and state one finding that could overturn it.

> [!check]- Answer & Why
>
> 1. **Failure:** an outside benefit is claimed, such as less pollution or congestion.
> 2. **New:** 1,000 bikes, under 5% of subsidised sales. Spending is $4.2 million.
> 3. **Capture:** sellers keep $150 of each $200 (75%), despite the "commuter" label. The funding source is not given, so its burden cannot yet be assigned.
> 4. **Weigh:** $150,000 − $100,000 − $840,000 − $240,000 = **−$1,030,000**.
> 5. **Government:** check false claims and further price increases. These would worsen an already weak case.
> 6. **Rule:** **reject as designed.**
>
> **What could overturn it:** with other figures unchanged, outside benefit would need to reach $1,180 per extra bike to break even. Evidence of far more additional sales would also require a new calculation.

> [!question] Transfer: a new kind of case  
> A province pays firms $120 for each tonne of plastic they *report* shredding. Collecting and shredding real waste costs $110. A firm can instead buy unused low-grade plastic for $90 and shred it for $10. Shredded plastic has no resale value, and reducing waste has a real outside benefit.
>
> Does lowering the payment solve the problem?

> [!check]- Answer & Why  
> **No.** At $120, real recycling earns $10 per tonne, while faking it earns $20. Real recycling requires a payment of at least $110, but faking already pays above $100. Every rate high enough to support real recycling also rewards faking.
>
> **Redesign:** pay only for waste whose source is verified, for example through checked collection records and audits. Include the checking cost in $A$, then repeat the weighing step. This is government failure through weak information and rewards, even though the market failure is real.

### Retention Anchors

**Six words:** Name, Count, Trace, Weigh, Stress, Rule.

**Decision triggers**

- "There is a spillover": ask how many units are **new**.
- "This helps buyers": ask what happened to the **seller's price**.
- "The programme costs $1": ask what raising that dollar **really costs**.
- "Paid per reported unit": ask how someone could **collect without delivering**.

**Invariants**

- A transfer is not destroyed value, but raising it can destroy value.
- Payments for old activity buy no new spillover, yet still carry the funding loss.
- The legal payer or recipient need not be the economic one.

**Error traps**

- "Market failure found, therefore intervene."
- "$1 of tax-funded spending costs the economy exactly $1."
- Subtracting the whole subsidy as destroyed value while ignoring recipients' gains.
- Giving a verdict without saying what evidence would reverse it.

**Next Steps:** audit one new scheme from memory using the six words. The next unit moves from whether a scheme deserves funding to how budgets actually get made.

## Chapter 3 Synthesis: Public Goods, Spillovers, and Subsidies

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Ask two questions: Can non-payers be kept out? Does use leave less for others?"]

    Q -->|"No, No"| PG["Public good"]
    Q -->|"Yes, No"| CL["Club good"]
    Q -->|"No, Yes"| CP["Common-pool resource"]

    PG --> FR["Free-riding"]
    FR --> UF["Worthwhile good goes unfunded"]
    UF --> FIX["Find a way to make beneficiaries pay"]

    CL -->|"uncrowded, but priced"| LT["Useful trips or uses are lost"]
    CL -->|"crowded"| CH["A charge can ration use"]

    CP --> OU["Private gain plus shared damage leads to overuse"]
    OU --> CG["Rules, monitoring, rising penalties"]

    SP["Spillover on outsiders"] --> EC["External cost: too much activity"]
    SP --> EB["External benefit: too little activity"]
    OU -.->|"is a form of"| EC
    EC --> TAX["Corrective tax"]
    EB --> SUB["Corrective subsidy"]

    SUB --> INC["Incidence: less elastic side gets more"]
    INC --> CAP["Lasting gain plus scarce asset: asset price rises"]
    SUB --> ADD["Additionality: how many units are new?"]

    FIX --> AUD["Audit: Name, Count, Trace, Weigh, Stress, Rule"]
    TAX --> AUD
    CAP --> AUD
    ADD --> AUD
    COST["Real cost of raising public money"] --> AUD
```

### Side-by-Side Discrimination Table

| Do not confuse | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Public good** vs **government-provided good** | It passes both tests: non-excludable and non-rival | You are only describing who supplies or pays | Calling anything free from government a public good |
| **Public good** vs **common-pool resource** | One person's use leaves as much for others | Each use leaves less for others | Fixing underfunding when the real danger is overuse |
| **Public good** vs **club good** | Non-payers cannot practically be kept out | They can be kept out | Assuming voluntary funding must fail, or charging where an extra user costs almost nothing |
| **Corrective tax** vs **corrective subsidy** | Outsiders are harmed | Outsiders gain | Encouraging the harm, or discouraging the benefit |
| **Legal recipient** vs **economic beneficiary** | You ask who receives the payment | You ask whose price or income actually improved | Crediting buyers with money that sellers captured |
| **Incidence** vs **capitalisation** | You ask how today's prices split the gain | Expected future gains attach to a scarce asset | Thinking a later buyer of the asset still gets the windfall |
| **Subsidised units** vs **additional units** | You are adding up what the scheme pays out | You are judging what the scheme changed | Making an expensive scheme look cheap |
| **Transfer** vs **lost value** | Money moves from one person to another | Resources are wasted or worthwhile activity is discouraged | Counting the whole subsidy as destroyed, or treating tax money as costless to raise |

### Interleaved Practice Set

> [!question] Problem 1: Cheap power, falling water  
> Farmers pump from one shared underground water supply, and the water level is falling. The government discounts electricity for pumps "to help poor farmers." The discount costs 100 million a year.
>
| Household income fifth (whole population) | Share of discounted electricity used | Taxes paid toward the 100 million |
| --- | --- | --- |
| Bottom | 5% | 8 million |
| Top | 45% | 40 million |
>
> (a) What kind of good is the water? (b) What does the discount do to it? (c) Who comes out ahead between these two fifths?

> [!check]- Answer & Why  
> **(a)** It is a **common-pool resource**. Keeping farmers out is hard, and water one farmer pumps is not there for another.
>
> **(b)** Each farmer already ignores part of the damage that pumping does to neighbours. Cheaper power makes pumping cheaper still, so it **worsens overuse**. The price moves in the wrong direction for an external cost.
>
> **(c)** The bottom fifth gets 5 million and pays 8 million, a **net loss of 3 million**. The top fifth gets 45 million and pays 40 million, a **net gain of 5 million**. This treats the discount received as the gain, which is a first estimate.
>
> The discount may still matter a lot to a poor farmer's budget. That does not mean most of the money reaches the poor. A better design could give poor households support that does not rise with pumping, alongside locally enforced pumping limits.

> [!question] Problem 2: Sort, then choose a tool  
> Name the type of good and the main problem, if any.
>
> 1. A toll bridge that is empty at night.
> 2. The same bridge, jammed at 6 p.m.
> 3. Mosquito fogging across an open neighbourhood, where one home's protection does not reduce another's.
> 4. A flu shot given free at a government clinic.

> [!check]- Answer & Why
>
> 1. **Club good.** A toll can turn away a trip that would cost almost nothing to serve.
> 2. **The bridge is now rival.** It is still excludable, so a peak-hour charge can ration crowded space.
> 3. **Public good.** Residents can wait for others to pay, so voluntary funding may fall short. A compulsory local fee is one option. The government need not do the spraying itself.
> 4. **Not a public good.** A dose used by one person cannot be used by another, and people can be turned away. It does carry an **external benefit**, because it can reduce spread to others. That can justify a subsidy, even though free government provision does not change the good's type.

> [!question] Problem 3: Record uptake  
> A rebate of 400 is offered on electric motor scooters (all amounts in dollars).
>
|  | Before | With rebate |
| --- | --- | --- |
| Seller's price | 4,000 | 4,100 |
| Buyer's net price | 4,000 | 3,700 |
| Scooters sold per year | 1,000 | 1,075 |
>
> Assume the rebate caused these changes. Each **additional** scooter gives outsiders 1,200 in cleaner-air benefit. Raising 1 of public money costs the economy an extra 0.20. The minister says, "All 1,075 rebates were claimed. It works."
>
> Who captures the rebate, what does each new sale cost, and does the scheme pass?

> [!check]- Answer & Why  
> **Trace.** Buyers gain 300 per scooter (75%). Sellers gain 100 (25%).
>
> **Count.** Additional scooters are 1,075 − 1,000 = **75**. Spending is 1,075 × 400 = **430,000**, or about **5,733 per additional scooter**.
>
> **Weigh.**
>
| Item | Amount |
| --- | --- |
| Cleaner air: 75 × 1,200 | +90,000 |
| New buyers valued the scooter below its cost, by 200 on average (half the rebate): 75 × 200 | −15,000 |
| Cost of raising the money: 0.20 × 430,000 | −86,000 |
| **Net** | **−11,000** |
>
> The rest of the 430,000 is a transfer to buyers and sellers, so it is not counted as destroyed value.
>
> **Rule.** It narrowly fails on these numbers. The verdict would reverse if the extra cost of raising money were below about **17.4%** (75,000 ÷ 430,000), or if the rebate produced enough additional sales. Weighing gains to particular buyers more heavily could also change the judgement, but that goal should be stated openly.

> [!question] Problem 4: The rent allowance  
> Students at one campus get a monthly housing allowance of 2,000. Very few new rooms can be built nearby. Rents rise by 1,600 for **all** renters in the area. Buyers of rental buildings expect the allowance to be permanent.
>
> Who gains or loses? What happens to someone who buys a building after the policy is priced in? What evidence could overturn your reading?

> [!check]- Answer & Why
>
> - **Students with the allowance** are 400 a month better off (2,000 − 1,600).
> - **Renters without it** are 1,600 a month worse off.
> - **Current landlords** collect higher rents.
> - **Owners at the time the policy becomes expected** also gain through a higher building price.
> - **A later buyer** pays for those expected rents up front, so gets no comparable windfall. Ending the allowance could then cause that buyer a loss.
>
> **Evidence against this reading:** rents near campus move in line with rents in a similar area without the allowance, or new rooms appear quickly and bring the increase down. The simple elasticity formula should not be applied mechanically here, because only some renters are eligible.

### Novel Transfer Challenge

> [!question] The 80% antibiotic discount  
> A health ministry proposes an 80% discount on **all** antibiotics because "curing infections protects everyone." A course costs 10 (all amounts in dollars), so the government pays 8.
>
> - Courses now: 10 million a year. Forecast with the discount: 13 million.
> - Of the 3 million extra courses, 1 million treat bacterial infections that would have gone untreated. The other 2 million are for colds and other illnesses that antibiotics cannot cure.
> - Each appropriate extra course gives others a benefit of 30 through less transmission.
> - **Every** extra course imposes a cost of 6 on others by encouraging drug resistance.
> - Raising 1 of public money costs an extra 0.20.
>
> (a) What shared resource is at risk? (b) What does each additional *useful* course cost the budget? (c) Compare the net spillover with the funding loss. (d) Redesign the scheme and name one way it could be gamed.

> [!check]- Answer & Why  
> **(a)** The **effectiveness of antibiotics** behaves like a common-pool resource. It is hard to shield others from one person's effect on it, and misuse leaves less effectiveness for later patients.
>
> **(b)** Spending is 13 million × 8 = **104 million**. Only 1 million courses are both new and useful, so that is **104 per additional useful course**.
>
> **(c)**
>
> - Transmission benefit: 1 million × 30 = +30 million
> - Resistance cost: 3 million × 6 = −18 million
> - Net spillover: **+12 million**
> - Funding loss: 0.20 × 104 million = **20.8 million**
>
> The spillovers alone do not cover the funding loss. This is not yet a full account. Large health gains to patients who were too short of cash to buy treatment could change the verdict, so you would need evidence on them. Purchases for colds should not be assumed valuable just because people were willing to pay.
>
> **(d)** A sensible redesign ties support to **a test or qualified diagnosis showing a bacterial infection**, and perhaps targets patients who cannot afford treatment. It could be gamed by prescribers recording false diagnoses, so it needs random audits and penalties that rise for repeat abuse. Testing and checking cost money, which must also be counted.
>
> **Also trace the money.** If a drug seller has price-setting power, it may raise its price and capture part of the discount. Monitor the pre-discount price.
>
> **The chapter lesson:** finding a spillover does not justify subsidising every unit. Aim the price at the activity that actually helps outsiders.


# Appropriations Politics: How Budgets Get Made

## The Bridge to Nowhere and the Shared Bill

## The Bridge to Nowhere and the Shared Bill

### Advance Organizer

In the last chapter you audited a subsidy: compare it with what would have happened anyway, then ask whether the gain beats the cost. This chapter asks a different question. **Why does spending that fails that audit still get funded?**

Here is the case. The proposed Gravina Island bridge in Alaska was expected to cost nearly $400 million and would have linked Ketchikan (population 8,200) to an island with 50 residents and an airport, already reachable by a five-minute ferry. In 2005 it secured a $223 million earmark. An **earmark** is a line in a law that reserves money for one named project. [politifact](https://www.politifact.com/truth-o-meter/statements/701)[yahoo](https://www.yahoo.com/news/alaskas-bridge-nowhere-plan-finally-scrapped-000330625.html)

Two tools you already have will do most of the work:

- **Compared to what?** The bridge's benefit is only the improvement over the ferry.
- **Cost of raising public funds:** taxes block some worthwhile trades, so spending $1 of tax money can cost society more than $1. This unit uses an illustrative $1.20.

> [!question] Entry Prediction  
> Suppose a $398 million bridge is paid for equally by 435 voting districts (the number of seats in the US House). All the benefit goes to your district, and residents value it at $60 million. This benefit figure is **invented** for practice. Ignore the extra cost of raising taxes for now.
>
> 1. Would your district want the bridge?
> 2. Roughly how small could the benefit be before your district stopped wanting it?
> 3. Is the country as a whole better off?

> [!check]- Answer & Why
>
> 1. **Yes.** Your district pays $398/435 \approx 0.9$ million dollars and gets 60 million.
> 2. About **$0.9 million**. Your district compares the benefit with its *own share* of the cost, not with the whole cost.
> 3. **No.** The country gains $60 million and pays $398 million, a net loss of $338 million.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A dinner table

Ten people agree to split one bill equally. Pasta costs $20 and lobster costs $60. To you, lobster is worth $15 more than pasta.

Eating alone, you would choose pasta, because paying $40 extra for $15 of extra enjoyment is a bad deal. At the shared table, your share of that extra $40 is only $4. You gain $15, pay $4, and come out $11 ahead.

The catch is that everyone can reason the same way.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Ten diners at a long table order lobster. One imagines only a thin slice of the cost, while a single shared bill grows so long that it spills onto the floor.](Attachments/ch04_it01_v1.jpg)
*Each order looks cheap to the person ordering, but the table pays for all of it.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

The table maps onto government like this: a diner is a district, lobster is a local project, and the shared bill is the national budget. The analogy breaks in three places. Diners order for themselves, while districts act through representatives. Diners can see each other's plates, while taxpayers rarely see thousands of projects. A real bill may also not be split equally.

Here is your payoff compared with everyone eating pasta:

| Your choice | If the other 9 choose pasta | If the other 9 choose lobster |
| --- | --- | --- |
| Pasta | $0 | −$36 |
| Lobster | +$11 | **−$25** |

Read down each column: lobster always improves your result by $11. Yet when everyone orders it, everyone ends up $25 worse off than if all had chosen pasta. Nobody cheated or miscalculated.

#### Step 2: The same structure as a flow

```mermaid
flowchart TD
    A["Cost goes into one national pot"] --> B["District sees only its small share"]
    C["Benefit lands in one district"] --> D["District comes out ahead"]
    B --> D
    D --> E["District asks for the project"]
    A --> F["Each outside payer loses very little"]
    F --> G["Few find it worth fighting"]
    E --> H["Many districts do the same"]
    G --> H
    H --> I["Total spending can exceed total value"]
```

#### Step 3: The rule

Define:

- $C$ = money cost of the project
- $m$ = cost to society of each tax dollar raised (here 1.2)
- $N$ = number of districts splitting the cost equally
- $b$ = benefit to your district
- $B$ = benefit to the whole nation, including your district

$$
\text{District payoff} = b - \frac{mC}{N} \qquad \text{National payoff} = B - mC
$$

Trouble lives where the first is positive and the second is negative:

$$
b > \frac{mC}{N} \quad \text{while} \quad B < mC
$$

Three names describe the parts:

- **Concentrated benefits, diffuse costs:** a few people each gain a lot, and many people each pay a little. ("Diffuse" means thinly spread.)
- **Pork-barrel project:** spending aimed at one area's benefit but paid from the shared national pot. The label is often used as an insult. Here it describes *who gains and who pays*, and whether the project loses value is a separate test.
- **Fiscal common-pool problem:** many groups draw on one shared pot, each counting only its own slice of the cost, so together they ask for too much. ("Fiscal" means to do with government money.)

#### Worked Example: the bridge, with every step

The $398 million cost is the real projection. The $60 million benefit and the equal split are assumptions.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Full social cost | $1.2 \times 398 = 477.6$ million | Raising the money does damage beyond the cash collected |
| 2. District's share | $477.6 / 435 \approx 1.1$ million | The district bears only its slice |
| 3. District payoff | $60 - 1.1 = +58.9$ million | This drives what local voters want |
| 4. National payoff | $60 - 477.6 = -417.6$ million | All benefits are local here, so $B = b$ |
| 5. Verdict | District supports, nation loses | The two tests use different costs |

The district would support this bridge for any benefit above about $1.1 million. The nation gains only above $477.6 million.

The invented $60 million is not a measurement of the real bridge. Supporters argued that it would improve airport access and open up island land, and a real audit would have to estimate those gains.

#### Faded Example: your turn

> [!question] A harbor deepening  
> A harbor project costs $87 million. It is split equally across 435 districts, with $m = 1.2$. All of its benefit, $5 million, goes to one district.
>
> - Step 1, full social cost: $1.2 \times 87 = 104.4$ million
> - Step 2, district's share: ______
> - Step 3, district payoff: ______
> - Step 4, national payoff: ______
> - Step 5, verdict: ______

> [!check]- Answer & Why
>
> - Share: $104.4/435 = 0.24$ million.
> - District payoff: $5 - 0.24 = +4.76$ million.
> - National payoff: $5 - 104.4 = -99.4$ million.
> - Verdict: the district supports a project that destroys value. It gets all of the $5 million but bears only $0.24 million of a $104.4 million cost.

---

### First-Principles Mechanism & Misconceptions

#### Why the pattern holds

**The asker pays only a slice.** A district that receives a project keeps the benefit and passes most of the cost to outsiders.

**The payers have little reason to resist.** Split across roughly 300 million Americans, $398 million is about $1.30 each. Spending even a few minutes opposing it could cost you more than that. Ketchikan, by contrast, had a lot at stake.

**The pot behaves like a commons.** In *Clubs and Commons*, a common-pool resource was one that is hard to keep people out of, where one person's use leaves less for others. The national budget fits: every district can ask, and a dollar spent on one project cannot be spent on another.

#### Misconception 1: "Projects pass only if national benefits exceed costs"

**Predict.** If this were true, lawmakers would test each project against its full national cost before funding it.

**Refute.** The bridge earmark sat inside one huge highway law. It was one of 6,371 earmarks, and the final bill passed the House 412-8 and the Senate 91-4. Those votes were on the whole package, so they do not show that anyone judged the bridge worth its cost. For a typical district, an equal share of the $223 million was only about $0.5 million. [HuffPost](https://www.huffpost.com/entry/bridge-to-nowhere_n_3727865)[webharvest](https://www.webharvest.gov/congress109th/20061114010640/http:/www.house.gov/transportation/highway/issues/safetealu.pdf)

**Repair.** Funding a project does not certify that it passes a national cost-benefit test. The district's test is $b > mC/N$, which is far easier to pass than $B > mC$. A local majority for a request is still not a national majority for a law. How requests are assembled into passing bills takes more machinery than this unit covers.

#### Misconception 2: "Wasteful spending exists only because officials are corrupt"

**Predict.** If this were true, replacing every official with an honest one would end the waste.

**Refute.** Take a completely honest representative who does exactly what local voters want. In the worked example, voters gain $58.9 million, so the representative asks for the bridge. At the dinner table, every diner was honest too.

**Repair.** Corruption happens and can make things worse, but it is **not required**. The way costs are shared is enough to produce waste. Change who pays, and the same honest person gives a different answer.

#### What happened when the bill came closer to home

After national criticism, Congress removed the bridge earmark but still gave the money to Alaska's transportation department to use freely. The bridge now competed with other things Alaska could buy. In 2007 the state dropped it, with the governor citing a funding shortfall of about $329 million and little appetite in Congress to fill it. [factcheck](https://www.factcheck.org/?p=14585)

[Inference] This fits the model, since a project looks different when it uses up your own funds. It does not prove the model, because public embarrassment was also at work.

#### Boundary conditions

- **If the district pays everything** (and keeps all the benefit), its test matches the national one.
- **Local benefit does not mean waste.** A project with $B > mC$ is worth doing even if one area gets most of it.
- **Benefits can spill over.** Count gains to outsiders in $B$, not only local gains.
- **Shares follow economic incidence.** The $1.30 figure assumes an equal split. Federal highway money comes largely from fuel taxes, and who really bears those depends on tax shifting, not on who sends in the payment.
- **The model predicts a pull, not every vote.** Lawmakers may also care about reputation or the national interest.

---

### Contrasting Cases

Cases B, C and D use invented numbers.

| Case | Who gains | Who pays | Total value | Classification |
| --- | --- | --- | --- | --- |
| **A. The bridge** ($60m assumed benefit) | One area | National pot | Loses | Pork-barrel and value-destroying |
| **B. Flood wall:** $600m benefit, $398m cost ($mC$ = $477.6m) | One area | National pot | Gains $122.4m | Targeted spending, but worth doing |
| **C. Sugar price rule:** 4,000 growers gain $400,000 each; 300 million buyers lose $8 each | Few growers | Many buyers, through prices | Loses $0.8bn | Concentrated and diffuse, but not a spending project |
| **D. Non-example:** town builds its own bridge | Town | Town | Same test for both | No cost-spreading problem |

Compare A with B: the *structure* is identical, but the verdict differs. You need the national test to call something wasteful.

Compare A with C: no government cheque is needed for the concentrated-benefit pattern. In C, growers gain $1.6 billion while buyers lose $2.4 billion.

In D the town may still make a mistake, but it cannot gain by pushing the cost onto outsiders.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can an honest representative support a project that costs the nation more than it is worth?

> [!check]- Answer & Why  
> The district receives the benefit but bears only a small share of the cost. The representative can serve local voters faithfully and still push a losing project, because the rest of the cost falls on people in other districts. Those people each lose too little to put up much of a fight.

> [!question] 2. Discrimination  
> There are 100 districts splitting national costs equally, and $m = 1.2$. Each project costs $100 million and all benefit is local. Which does the district support, and which destroy value?
>
> - **P:** a nationally funded road worth $150 million
> - **Q:** a nationally funded monument worth $10 million
> - **R:** a locally funded monument worth $10 million

> [!check]- Answer & Why  
> The full social cost is $120 million. A nationally funded project costs the district $1.2 million.
>
> - **P:** supported (+$148.8m) and creates value (+$30m). Targeted does not mean wasteful.
> - **Q:** supported (+$8.8m) but destroys value (−$110m). This is the common-pool failure.
> - **R:** rejected (−$110m) and would destroy value. The district faces the whole cost, so its test matches the national one.

> [!question] 3. Novel transfer  
> A national fund pays 80% of city stadium projects, and the city pays 20%. A stadium costs $100 million, $m = 1.2$, and all of its $30 million benefit is local. The city's taxpayers also bear 1% of national taxes.
>
> (a) Does the city want it? (b) What city share would make it just indifferent? (c) Does that share fix the problem for all stadiums?

> [!check]- Answer & Why  
> The full social cost is $120 million.
>
> **(a)** The city pays $0.2 \times 120 = 24$ directly, plus $0.01 \times 96 = 0.96$ through national taxes, for a total of $24.96 million. It gains about $5 million and says yes. The nation loses $90 million.
>
> **(b)** Let $f$ be the city's share:
>
> $$
> 120f + 0.01 \times 120(1-f) = 30
> $$
>
>
>
> $$
> 1.2 + 118.8f = 30, \quad f \approx 0.242
> $$
>
> That is about 24%.
>
> **(c)** No. A stadium worth $60 million would still be requested, although the nation would lose $60 million. When all benefits are local, the city needs to face essentially the whole cost. If some benefits spill over to outsiders, the city's cost share should roughly match its share of the benefit, so that good projects are not rejected.

> [!question] 4. Spiral link: commons and subsidy audit  
> (a) In the bridge story, what is the common-pool resource? Suggest one rule to protect it.
>
> (b) Suppose a state would have built a project anyway, and then receives a national grant for it. What is the grant's additionality?

> [!check]- Answer & Why  
> **(a)** The shared national budget, not the bridge. Possible rules, echoing how communities manage commons, include a cap on each district's requests, publishing each request with its sponsor's name, or requiring a local cost share. Each limits taking or makes it easier to monitor. None guarantees good projects.
>
> **(b)** About zero extra project. The grant replaces state money, which the state is then free to use elsewhere. Judge the grant by what that freed money actually changes, not by the project named on it.

---

### Retention Anchors

**Primitives**

- District test: $b > mC/N$
- National test: $B > mC$
- **Concentrated benefits, diffuse costs:** big gains for a few, small losses for many
- **Pork-barrel project:** local target, national bill
- **Fiscal common-pool problem:** each draws on the shared pot while counting only a slice of the cost

**Causal edges**

- Cost spread wider → each district's share falls → more projects look worthwhile locally
- Loss per payer is tiny → little reason to resist
- Many districts do the same → total spending can exceed total value
- Local payers cover more of the cost → local test moves toward the national one

**Refuted**

- ✗ "Funded means benefits beat costs." Local support and package votes do not apply that test to each project.
- ✗ "Waste requires corruption." Honest people facing a shared bill can produce it.
- ✗ "All targeted spending is waste." Check $B$ against $mC$.

**One-line habit:** For any project, ask *who gains, who really pays, and would the gainers still want it if they paid the whole bill?*

## Reading a Sovereign Budget

## Reading a Sovereign Budget

### Advance Organizer

**Goal.** Take a national ("sovereign") government's budget table and do four things:

- compute its two balances
- sort its spending by how hard it is to change
- find support hidden in the tax system
- test a politician's claim about closing the gap

**Two refreshers.**

- *Stocks and flows:* a deficit is this year's shortfall (a flow), while debt is the total still owed from borrowing (a stock).
- *Subsidies:* the person who is handed a subsidy is not necessarily the person who gains from it, because prices can shift.

**When to use this.** Use it whenever someone shows you a budget, promises to "cut waste", or announces a tax break as if it were free.

> [!question] Entry Prediction  
> In its 2026 budget year, the US government collected about $5.4 trillion and spent about $7.4 trillion.
>
> 1. Suppose it had spent nothing on two whole agencies, the Environmental Protection Agency ($17 billion) and the Department of Commerce ($15 billion). What share of the gap would that close?
> 2. A government can mail a family $20, or cut the family's tax bill by $20. Which adds more to the deficit?

> [!check]- Answer & Why
>
> 1. **About 1.6%.** The gap was about $1,992 billion, and $32 / 1992 \approx 0.016$. The two names sound large, but their lines are small next to the gap.
> 2. **Neither, if the family owes at least $20 in tax.** The government ends up $20 poorer and the family $20 richer either way. Only the label in the budget table differs.

### Conceptual Why + Worked Example

#### Start with a real sheet: two balances

These are the US totals for October 2025 to September 2026.

| Line | $ billions |
| --- | --- |
| Revenue | 5,403 |
| Total spending (also called "outlays") | 7,396 |
| of which: net interest on the public debt | 1,142 |

*Source: the Congressional Budget Office (CBO) summary for fiscal year 2026.* [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf)

The **overall balance** is revenue minus all spending. A negative number is a deficit.

$$
5{,}403 - 7{,}396 = -1{,}993
$$

CBO reports 1,992; the difference of 1 is rounding. [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf)

**Interest** is what the government pays lenders for money borrowed in the past. The **primary balance** leaves it out:

$$
\text{Primary balance} = \text{Revenue} - (\text{Total spending} - \text{Interest})
$$

$$
5{,}403 - (7{,}396 - 1{,}142) = -851
$$

**Why remove interest?** It separates two questions. The primary balance asks whether this year's revenue covers this year's programmes. The overall balance adds the bill left over from earlier years. Here, even with no interest bill at all, the government would still have been about $851 billion short.

Interest also took $1{,}142 / 5{,}403 \approx 21\%$ of revenue: about 21 cents of each dollar collected.

#### Sort spending by what it takes to change it

- **Interest** follows from debt already issued and the rates on it. A vote cannot simply remove it without failing to pay lenders what was promised.
- **Mandatory spending** flows under a standing law. Whoever qualifies gets paid, such as a retiree due a pension. To spend less, lawmakers must change that law.
- **Discretionary spending** is set by a vote on each year's spending bill, such as money for defence or agency staff. Without new approval, it does not continue.

"Mandatory" does not mean *more important*, and "discretionary" does not mean *optional*. The words describe the **legal route to a change**.

```mermaid
flowchart TD
    CODE["Tax owed under normal rules"] --> BREAK["Tax breaks: never collected, no spending line"]
    CODE --> REV["Revenue line"]
    REV --> PB["Primary balance"]
    MAND["Mandatory: change the standing law"] -->|subtract| PB
    DISC["Discretionary: set in the yearly vote"] -->|subtract| PB
    PB --> OB["Overall balance"]
    INT["Interest: fixed by past borrowing and rates"] -->|subtract| OB
```

For scale, CBO's February 2026 forecast for that year put mandatory spending at $4.5 trillion and net interest at $1.0 trillion, with discretionary spending at $1.9 trillion. So the *entire* discretionary budget, defence included, was about the size of the actual deficit. [budget.house.gov](https://budget.house.gov/press-release/chairman-arrington-on-cbo-baselinewe-must-reverse-the-curse)[budget.house.gov](https://budget.house.gov/imo/media/doc/cbo_baseline_february_2026.pdf)

This is why "just trim the waste" fails for a gap this large. Finding waste is worthwhile, but its size has to be compared with the size of the gap.

#### Tax breaks: spending that leaves no spending line

A **tax expenditure** is revenue a government gives up through a special rule that favours some activity or group. Common forms are:

- an **exemption** or **exclusion** (some income or purchase is not taxed)
- a **deduction** (an amount is subtracted before tax is calculated)
- a **credit** (an amount is subtracted from the tax bill itself)
- a **lower special rate**

Suppose a family owes $100 and the government wants to give it $20 for installing solar panels.

|  | Cheque route | Tax-credit route |
| --- | --- | --- |
| Tax collected | 100 | 80 |
| Cheque paid | 20 | 0 |
| Government's net gain | **80** | **80** |
| Family's net payment | **80** | **80** |

The claim "a tax break is not spending, because no money leaves the treasury" looks only at the second row. The money that never arrives has the same effect on the balance as money sent out.

The family named on the tax form may also not keep the gain. If installers respond to the credit by raising prices, they capture part of it, just as with a cash subsidy.

These breaks can be huge. The US Congress's Joint Committee on Taxation projected them at $2.3 trillion for fiscal 2026, more than all discretionary programmes. One of them, leaving employer-paid health insurance out of taxable income, was put at $240 billion, about 14 times the Environmental Protection Agency line. [crfb](https://www.crfb.org/blogs/jct-projects-tax-expenditures-will-be-23t-2026)

#### Complete worked example: Veridia

Veridia is an invented country. All figures are in billions of crowns, and revenue is **400**.

| Spending line | Amount | How it is set |
| --- | --- | --- |
| Interest | 60 | Past borrowing |
| Old-age pensions | 150 | Standing law |
| Public health insurance | 90 | Standing law |
| Defence | 70 | Yearly vote |
| Schools and roads | 80 | Yearly vote |
| Travel and consultants | 10 | Yearly vote |

A footnote adds that airlines are exempt from fuel tax, at an estimated cost of 25.

**Step 1: total the spending.** $60+150+90+70+80+10 = 460$. *Why:* headlines often quote a partial total, so build your own.

**Step 2: overall balance.** $400 - 460 = -60$. *Why:* this is the shortfall that must be covered this year, usually by borrowing.

**Step 3: primary balance.** $400 - (460 - 60) = 0$. *Why:* programmes are fully covered by revenue. The whole deficit equals the interest bill.

**Step 4: rank by difficulty of change.**

| Rank | Group | Amount | Share of spending |
| --- | --- | --- | --- |
| Hardest | Interest | 60 | 13% |
| Middle | Mandatory | 240 | 52% |
| Easier | Discretionary | 160 | 35% |

*Why:* a plan that relies on the lower rows needs only the yearly vote. "Easier" is legal, not political: cutting teachers' pay may be fiercely resisted.

**Step 5: look for tax breaks.** The airline exemption is support worth 25. Rewritten as spending, revenue becomes 425 and spending 485. The deficit is still 60. *Why:* this check shows that relabelling changes the size of the two totals, not the balance.

**Verdict.** Cutting all travel and consultants closes $10/60 \approx 17\%$ of the gap. Ending the airline exemption could close up to about 42% ($25/60$), if airlines did not change how much fuel they buy. They probably would, so treat 25 as a rough guide.

### Faded Example

**Oster**, another invented country, collects revenue of **500**.

| Spending line | Amount | How it is set |
| --- | --- | --- |
| Interest | 90 | Past borrowing |
| Pensions | 180 | Standing law |
| Child benefit | 60 | Standing law |
| Defence | 100 | Yearly vote |
| Courts and police | 80 | Yearly vote |
| Conferences | 5 | Yearly vote |

Phone makers also get a special low tax rate, estimated to cost 30.

> [!question] Fill the gaps
>
> 1. Total spending = ____
> 2. Overall balance = ____
> 3. Primary balance = 500 − (____ − ____) = ____
> 4. Mandatory total = ____, discretionary total = ____
> 5. Share of the deficit closed by scrapping conferences = ____
> 6. With the phone break rewritten as spending: revenue = ____, spending = ____, balance = ____

> [!check]- Answer & Why
>
> 1. **515.**
> 2. $500 - 515 = $ **−15**, a deficit.
> 3. $500 - (515 - 90) = $ **+75**, a primary *surplus*. Oster's revenue more than covers its programmes, but not programmes plus interest.
> 4. Mandatory **240**, discretionary **185**. Interest belongs in neither group here.
> 5. $5/15 \approx$ **33%**. A small line can matter when the gap is small. The error is assuming small lines can close *any* gap.
> 6. Revenue **530**, spending **545**, balance **−15**. Adding 30 to both sides leaves the difference unchanged.

### Boundary Conditions & Failure Modes

| Where the routine can mislead | What to do |
| --- | --- |
| **Which interest figure?** "Net" interest subtracts interest the government receives, and definitions differ. CBO notes its broader net interest measure is typically smaller than the public-debt figure used above. | State which figure you used. With the smaller one, the US primary deficit would be somewhat larger than 851. |
| **What is the "normal" tax?** A low rate on food could be called a break, or part of the basic design. | Name the comparison you are using (your counterfactual baseline). |
| **Is the estimate what repeal would raise?** People change behaviour, and tax rules interact. | Do not treat a tax-break estimate, or a sum of them, as guaranteed new revenue. |
| **Is the credit refundable?** A *non-refundable* credit cannot exceed the tax owed. A family owing $5 gets only $5 from a $20 credit. | Do not assume it matches a $20 cheque. |
| **Did a line really grow?** US Education Department outlays more than doubled in 2026, driven largely by how estimated student-loan costs were recorded. | Read the notes before concluding that services expanded. |
| **Do agency names match spending types?** One department can hold both mandatory and discretionary money. | Sort by programme where possible. [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf) |

Labels also differ between countries, so ask of each line: *what has to happen for this amount to change?*

Finally, the two balances describe one year. On their own they do not tell you whether the government can keep borrowing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Palisade  
> Revenue is 240 (billions). Spending lines are:
>
| Line | Amount | How it is set |
| --- | --- | --- |
| Interest | 45 | Past borrowing |
| Pensions | 90 | Standing law |
| Health entitlement | 40 | Standing law |
| Defence | 35 | Yearly vote |
| Education | 50 | Yearly vote |
| Official hospitality | 4 | Yearly vote |
>
> Steel firms also receive a tax credit estimated at 18. A minister says: "Cutting hospitality will fix the deficit, and the steel credit costs nothing."
>
> (a) Find both balances. (b) Rank the three spending types by difficulty of change. (c) Judge both claims. (d) By what percentage would *all* discretionary spending have to fall to close the deficit?

> [!check]- Answer & Why  
> **(a)** Spending is 264. Overall balance: $240 - 264 = -24$. Primary balance: $240 - (264 - 45) = +21$.
>
> **(b)** Hardest to easiest: interest (45), mandatory (130), discretionary (89).
>
> **(c)** Both claims fail. Hospitality closes $4/24 \approx 17\%$. The steel credit is revenue given up, so it affects the balance like a subsidy of about 18. Its true cost depends on what steel firms would have done without it.
>
> **(d)** $24/89 \approx 27\%$. That is more than a quarter of defence, education and hospitality combined, if cut evenly.

> [!question] Transfer: a new shock and a new policy
>
> 1. In Palisade, higher interest rates add 10 to the interest bill, with everything else unchanged. What happens to each balance?
> 2. The government offers a battery maker a ten-year **tax holiday** (no profit tax) and announces "zero budget cost". What would you need to know?

> [!check]- Answer & Why
>
> 1. The overall balance moves from −24 to **−34**. The primary balance stays **+21**, because it excludes interest. A government can see its deficit grow with no change to any programme or tax.
> 2. Ask what would happen **without** the holiday.
>    - If the factory would have been built anyway, the government gives up tax it would have collected and buys no extra investment.
>    - If it would not have been built, little profit-tax revenue is lost on this factory, since there would have been none to tax.
>    - Even then, check whether it draws workers and customers away from firms that do pay tax, and whether it costs public money in other ways, such as new roads.
>
> "No cheque written" answers none of these questions.

### Retention Anchors

**Decision triggers**

- See a deficit figure → also compute the primary balance.
- Hear "cut the waste" → divide the proposed saving by the gap.
- Hear "it's only a tax break" → rewrite it as a cheque and ask who ends up with the money.
- See a spending line → ask what legal step would change it.

**Invariants**

- Overall balance = primary balance − interest.
- Rewriting a tax break as spending raises revenue and spending equally, leaving the balance unchanged.

**Error traps**

- Subtracting interest from revenue when finding the primary balance. Interest is the item you leave *out*.
- Reading "mandatory" as untouchable, or "discretionary" as unimportant.
- Assuming that repealing a break raises exactly its estimated cost.
- Assuming the group named in a break is the group that gains.

## From Proposal to Appropriation

## From Proposal to Appropriation

### Advance Organizer

**Where you are.** *The Bridge to Nowhere and the Shared Bill* showed why a project with local benefits and a nationally shared cost is tempting. *Reading a Sovereign Budget* showed how to tell mandatory spending, discretionary spending, tax expenditures and interest apart. This unit asks how a spending line gets through, and what happens if it doesn't.

**The problem it solves.** A headline says "Lawmakers approve $50 million for coastal warnings." You should be able to ask:

1. Is this permission to run a programme, or actual money?
2. Who can still block it?
3. If nobody agrees by the deadline, what happens?

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Legislature | The elected body that passes laws (Congress, Parliament) |
| Chamber | One "house" of that body, such as a Senate |
| Bill | A proposed law |
| Veto | A power to reject a bill |
| Fiscal year | The government's budget year (US: October to September; Philippines: January to December) |

> [!question] Entry Prediction  
> A new law creates a Coastal Warning Programme and says up to $50 million a year may be provided for it.
>
> 1. Nothing else passes. How much can the agency spend?
> 2. Now suppose it received $50 million last year, and the new year starts with no new budget signed. Does the money keep flowing?
>
> Write down both guesses before reading on.

> [!check]- Answer & Why
>
> 1. **Zero**, if this is an ordinary law that only permits funding. A separate step has to provide the money.
> 2. **It depends on the country's fallback rule.** In the US, yearly funding stops unless a temporary law extends it. In the Philippines, last year's budget law carries on. Some spending, in both, is set up to continue without a yearly vote.

---

### Intuition to Formalism

#### Concrete: two laws, two different permissions

Follow the warning programme.

- **Law A** says: "There shall be a Coastal Warning Programme. Up to $50 million a year may be provided." The agency now has a mission and rules, but no money.
- **Law B** says: "$30 million is provided for the Programme for this fiscal year." The agency may now spend $30 million, not $50 million.

Law A is an **authorisation**: it creates or permits a programme, sets its rules and often suggests a ceiling. Law B is an **appropriation**: it gives legal power to spend a stated amount, for a stated purpose, in a stated period.

The two can come apart in both directions:

|  | Money appropriated | No money appropriated |
| --- | --- | --- |
| **Current authorisation** | The textbook case | A programme on paper only |
| **Expired or missing authorisation** | Happens often in the US | Nothing happens |

The lower-left box is large. The US Congressional Budget Office (CBO) counted 512 expired authorisations that still drew money in fiscal 2026, worth $494 billion. [cbo](https://cbo.gov/publication/62551)

**Boundary condition.** Some laws do both jobs at once. US Social Security has a standing appropriation, which is why it is *mandatory* spending. The 2005 US highway law that included the Alaska bridge money was also an exception of this kind.

#### Representational: the hurdles

A **veto point** is any stage where some person or group can stop the line. Here is a simplified route for a US yearly spending line.

```mermaid
flowchart TD
    REQ["President's budget request<br/>a proposal, not law"] --> HC{"House<br/>Appropriations Committee"}
    AUTH["Authorisation law<br/>separate track"] -. "permits and guides" .-> HC
    HC -->|yes| HF{"House vote:<br/>majority"}
    HF -->|yes| SC{"Senate<br/>Appropriations Committee"}
    SC -->|yes| SF{"Senate vote: usually<br/>60 of 100 to end debate"}
    SF -->|yes| SAME{"Both chambers approve<br/>identical text"}
    SAME -->|yes| PRES{"President signs,<br/>or two-thirds override a veto"}
    PRES -->|yes| MONEY["Appropriation:<br/>agency may spend"]
    HC -->|no| DEF["No new law:<br/>the fallback applies"]
    HF -->|no| DEF
    SC -->|no| DEF
    SF -->|no| DEF
    SAME -->|no| DEF
    PRES -->|no| DEF
```

The real order is messier. Chambers often work in parallel and bundle several spending bills into one.

#### Abstract: the invariant rule

> **A line changes only if every veto point agrees to the change. Otherwise the fallback happens.**

So you need two facts to predict an outcome: **who can block**, and **what the fallback is**.

---

### First-Principles Mechanism & Misconceptions

#### Why hurdles produce trades: logrolling

If you need other people's votes, you offer something for them. **Logrolling** means trading support: "I'll vote for your item if you vote for mine."

**Worked example.** A legislature has three members, for districts A, B and C. A and B each want a local project costing $90 million. Taxes split every cost equally, so each district pays $30 million per project. Each project is worth $75 million to its host district and nothing to the others. A majority of two passes a bill.

**Step 1. Vote on A's project alone.** Each member compares local benefit with local cost.

|  | A | B | C | Result |
| --- | --- | --- | --- | --- |
| Net gain ($m) | 75 − 30 = **+45** | **−30** | **−30** | Fails 1 to 2 |

**Step 2. Check its value to the whole country.** Benefit 75 is below cost 90, so the project destroys $15 million of value.

**Step 3. A and B put both projects in one bill.** A still gains from its own project but now also pays a share of B's.

|  | A | B | C | Result |
| --- | --- | --- | --- | --- |
| Net gain ($m) | 75 − 60 = **+15** | 75 − 60 = **+15** | **−60** | Passes 2 to 1 |

**Step 4. Total it.** Benefits are 150 and costs are 180, a loss of $30 million. It passes anyway, because the winning group only has to make **its own members** better off. C's loss has no power to stop it.

> [!question] Faded example: your turn  
> Keep everything the same, but each project is now worth only $55 million to its host. Will A and B still trade? What is the smallest benefit that makes a trade attractive?

> [!check]- Answer & Why  
> No. Each gets 55 − 60 = **−5**, so both prefer no bill at all. A host's benefit must exceed **$60 million**, its two cost shares. Below that, what you pay for your partner's project wipes out what you gain from yours.

**Logrolling is not automatically waste.** Raise each benefit to $120 million. Alone, each project still loses the vote 1 to 2, although it is worth more than its $90 million cost. The trade passes both: A and B gain 60 each, C loses 60, and the total gain is **+60**. Trading can rescue good projects as well as bad ones, so judge the items by cost and benefit, not by the fact of a deal.

#### A real echo: the bridge vote

In 2005 Senator Tom Coburn tried to move part of the Alaska bridge money to a Louisiana bridge damaged by Hurricane Katrina. The Senate rejected his amendment 82 to 15. Senator Patty Murray argued against "cherry-picking individual projects" from other states. [washingtontimes](https://www.washingtontimes.com/news/2005/oct/20/20051020-114125-8756r/)[politifact](https://politifact.com/factchecks/2010/oct/20/dino-rossi/earmark-attack-patty-murray-rings-true/)

[Inference] This looks like logrolling without a written contract: I leave your project alone, and expect you to leave mine alone. The vote by itself cannot prove each senator's motive.

#### Misconception 1: "Authorising a programme funds it"

- **Predict:** "The law says up to $50 million, so the agency has $50 million."
- **Refute:** Law A put nothing in the account. A ceiling is not a deposit.
- **Repair:** Ask two separate questions. *Is it permitted?* *Is it funded, for this period, and how much?*

#### When the deadline arrives: stopgaps and shutdowns

In the US, an agency generally may not spend without a current appropriation. Two tools and outcomes follow.

- A **continuing resolution** (CR, or "stopgap") is a temporary appropriation that usually keeps the old funding rate. It typically bars new activities that had no funding the year before. It must clear the veto points too. [core](https://core.ac.uk/download/71246384.pdf)
- A **shutdown** happens when neither a yearly bill nor a CR covers an agency. Much of its work stops and many staff are sent home. Work protecting life and property continues, as does spending funded under other laws, such as Social Security. A 2019 law guarantees federal workers their back pay.

This is routine politics, not a rare accident. The last year that needed no stopgap at all was fiscal 1997. A government-wide shutdown in late 2025 ran 43 days, a record, and the Department of Homeland Security alone went unfunded from February 14 to April 30, 2026. [everycrsreport +2](https://www.everycrsreport.com/files/2025-03-27_R46595_a87c245d29ebbdcae251ab0d5a9708d2748f28fd.html)

#### The fallback decides who has leverage

A **status-quo default** is what happens automatically if there is no new agreement. ("Default" here means the fallback setting, like a phone's default ringtone.)

Suppose a programme got 100 last year. The House would ideally give it 90 and the Senate 110. Each side accepts a new number only if it is at least as close to its favourite as the fallback is. If the fallback is 100:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" aria-label="Acceptance ranges around the fallback (svg_diagram)" width="100%">  
<title>Acceptance ranges around the fallback (svg_diagram)</title>  
<rect x="80" y="40" width="240" height="22" fill="`#3b82f6`" fill-opacity="0.45" />  
<rect x="320" y="78" width="240" height="22" fill="`#f59e0b`" fill-opacity="0.55" />  
<circle cx="200" cy="51" r="6" fill="`#3b82f6`" />  
<circle cx="440" cy="89" r="6" fill="`#d97706`" />  
<text x="80" y="32" font-size="14" fill="currentColor">House accepts 80 to 100 (favourite 90)</text>  
<text x="560" y="118" font-size="14" text-anchor="end" fill="currentColor">Senate accepts 100 to 120 (favourite 110)</text>  
<line x1="320" y1="20" x2="320" y2="140" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="60" y1="140" x2="580" y2="140" stroke="currentColor" stroke-width="1.5" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="80" y="158">80</text>  
<text x="200" y="158">90</text>  
<text x="320" y="158">100</text>  
<text x="440" y="158">110</text>  
<text x="560" y="158">120</text>  
<text x="320" y="178">Fallback = 100, the only point both accept</text>  
</g>  
</svg>

The ranges meet only at 100, so nothing moves. **Gridlock is stable when veto holders sit on opposite sides of the fallback.** If the fallback were zero, both would prefer many numbers to it. A deal would then be possible, but each side might threaten the painful fallback to get a better one.

A frozen number is not a frozen budget. With 3% inflation, a flat 100 buys $100 / 1.03 \approx 97.1$ in last year's prices. That is a real cut of about 2.9% that nobody voted for by name.

#### Misconception 2: "Budgets are rebuilt from zero each year"

- **Predict:** "Every year lawmakers start with a blank page and justify every item."
- **Refute:** For US fiscal 2026, CBO projected $4.5 trillion of mandatory spending, $1.9 trillion discretionary and $1.0 trillion of net interest. Only the discretionary part, about a quarter of the $7.4 trillion total, depends on yearly appropriations. Even that part is usually argued as changes from last year. [budget.house.gov](https://budget.house.gov/imo/media/doc/cbo_baseline_february_2026.pdf)
- **Repair:** Picture a **large base that carries over, plus contested changes to it**. Ending something often takes as much agreement as starting it.

---

### Contrasting Cases

#### Case 1: US, December 2026 (stopgap)

Funding was due to expire on December 11. A second CR, signed the next day, carries funding to March 19, 2027 for most of government. The same law settled the full year for only two of the 12 yearly spending bills. The next cliff is already dated. [iedconline](https://www.iedconline.org/news/2026/12/22/federal-policy-updates/congress-passes-fy2027-continuing-resolution-extends-government-funding-through-march-19/)

#### Case 2: Philippines (reenacted budget)

The Constitution supplies the fallback: if Congress has not passed the new budget bill by year-end, the previous year's budget law is treated as reenacted until it does. [lawphil](https://www.lawphil.net/judjuris/juri2025/dec2025/pdf/gr_274778_leonen.pdf)

- **2019.** A dispute between the two chambers left the government running on the 2018 budget for all of the first quarter. New programmes had no appropriations under the old law. The economic managers blamed the delay for dragging quarterly growth down to 5.6%. [dof](https://dof.gov.ph/?p=23549)[dbm](https://www.dbm.gov.ph/index.php/management-2/559-govt-spending-recovers-in-may-2019-reflects-catch-up-spending-efforts)
- **Now (30 December 2026).** Congress has ratified the ₱7.2 trillion budget for 2027, and the President is due to sign it on January 4. News reports say a reenacted budget may apply for a few January days. [tribune](https://tribune.net.ph/2026/12/28/palace-marcos-reviewing-gaa-2027)[manilastandard](https://manilastandard.net/news/314833936/congress-ratifies-p7-2-trillion-budget.html)

The Philippines has a president and two chambers, like the US. Its different fallback means a late budget delays new items without switching off the old ones.

#### Case 3: Parliamentary systems (confidence)

In a **parliamentary system**, the government stays in office only while the elected chamber supports it. Passing the budget (in British usage, granting **supply**) is a test of that support. A government that loses it is normally expected to resign or face an election.

In the UK, members of Parliament may propose cutting a spending estimate but not raising it. To cover the months before the main vote, Parliament approves an advance called a vote on account, normally 45% of what was already voted for the current year. With a government majority, the budget usually passes and shutdowns are not the expected risk. [hansardsociety](https://www.hansardsociety.org.uk/publications/guides/how-does-parliament-approve-government-spending-plans)[publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6989d6f7d3f57710b50a9bd1/E03533081_CG_Vote_on_Account_2026-27_PRINT.pdf)

Deadlock is still possible without that majority. France, which mixes a directly elected president with a government answerable to parliament, began 2026 on a stopgap "special law" that let the state keep taxing and borrowing. The budget passed in February after the government used a power to adopt it without a vote and survived two no-confidence motions. In Australia in 1975, an upper chamber blocked supply, and the crisis ended with the government's dismissal. [news.bgov.com](https://news.bgov.com/daily-tax-report-international/france-adopts-stopgap-budget-bill-into-2026-to-avert-shutdown)[PBS](https://www.pbs.org/newshour/world/french-parliament-clears-way-for-macrons-military-spending-boost-in-2026-budget)

#### Side by side, with a non-example

| Case | If no new agreement | What to predict |
| --- | --- | --- |
| US yearly spending | Authority lapses | Stopgap deals, or shutdown |
| Philippine budget | Old budget continues | Old items run, new ones wait |
| UK with a majority government | Confidence crisis if supply is refused | Budget usually passes |
| **Non-example:** US Social Security | Standing law keeps paying | No yearly appropriation fight to stop it |

A **tax expenditure** is another non-example: a tax break written into tax law never needs a yearly appropriation.

---

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why can a programme be authorised and still spend nothing?

> [!check]- Answer & Why  
> Authorisation creates or permits the programme. Only an appropriation gives legal power to spend an amount in a period. They are separate decisions with separate chances to fail.

> [!question] 2. Discrimination  
> Name what each shows.  
> (a) A member backs a dam in return for another member's support for a port.  
> (b) No budget passes, and last year's amounts continue.  
> (c) A Senate minority prevents a vote on a spending bill.  
> (d) A law sets up a new institute "with such sums as may later be provided."

> [!check]- Answer & Why  
> (a) **Logrolling:** support is exchanged. (b) **Status-quo default:** this happens without agreement. (c) **Veto point:** an actor can block. (d) **Authorisation without appropriation:** the institute exists in law but has no money yet.

> [!question] 3. Novel transfer  
> In the invented country of Isla, both chambers must agree on a subsidy. Last year it was 200, and the old budget continues if they don't. The lower house favours 150 and the upper house 240.  
> (a) What happens?  
> (b) With 4% inflation, what is the result worth in last year's prices?  
> (c) How does your answer change if the fallback is zero?

> [!check]- Answer & Why  
> (a) It **stays at 200**. The lower house accepts 100 to 200 and the upper house 200 to 280. These meet only at 200.  
> (b) $200 / 1.04 \approx 192.3$. The cash is unchanged but buys less.  
> (c) The lower house prefers anything from 0 to 300 over zero, and the upper house anything from 0 to 480. A range of deals now exists. The exact result depends on bargaining, and a standoff would cut off the subsidy.

> [!question] 4. Change the system  
> A prime minister's party holds a solid, united majority in a single chamber. Would you predict a US-style shutdown? What would change your answer?

> [!check]- Answer & Why  
> Generally no. The government that proposes the budget also commands the votes, and refusing supply would put its survival at stake. A split majority, a minority government or a powerful upper chamber adds veto points. Then you must check the country's fallback rule, not assume one from the label "parliamentary".

> [!question] 5. Spiral link: the shared bill  
> Why might a senator whose voters get nothing from the Alaska bridge still vote to protect it?

> [!check]- Answer & Why  
> Her voters' share of one bridge is small because the bill is spread nationally. The benefit of keeping her own projects safe is concentrated on her state. [Inference] Mutual restraint can therefore be worth more to her than the saving from cutting the bridge. This is the shared-bill problem held together by logrolling.

---

### Retention Anchors

**Primitives**

- **Authorisation:** permission for a programme.
- **Appropriation:** legal power to spend money.
- **Logrolling:** trading support.
- **Veto point:** a place where a change can be stopped.
- **Status-quo default:** what happens without agreement.

**Causal edges**

- Shared costs + need for a majority → trades that can benefit the coalition while harming the whole.
- More veto points → more ways for a change to fail.
- Fallback → who can afford to wait → bargaining outcome.
- Lapse fallback → shutdown risk. Carry-over fallback → delayed new items.

**Refuted**

- "Authorised means funded." Check for the appropriation.
- "Budgets start from zero." Much of the base carries over.
- "A flat budget means nothing changed." Inflation can cut its real value.

**Carry this sentence:** *Find who can block, then find what happens if they do.*

## Deficit Bias, Fiscal Rules, and Hidden Spending

## Deficit Bias, Fiscal Rules, and Hidden Spending

### Advance Organizer

In *The Bridge to Nowhere and the Shared Bill* (ch04.it01), each district grabbed projects because everyone else paid most of the cost. In *From Proposal to Appropriation* (ch04.it03), you saw that permitting a programme (authorisation) differs from providing its money (appropriation), and that several people can block a budget along the way.

This unit asks two questions about the **total**. Why does it tend to come out in deficit? And when a country builds a limit to stop that, what do politicians do next?

| Piece | Problem it addresses |
| --- | --- |
| Deficit bias | Why borrowing creeps up |
| Fiscal rules and escape clauses | How to limit it without being rigid |
| Off-budget and creative accounting | How limits get dodged |
| Independent fiscal watchdogs | Who notices the dodge |

> [!question] Entry Prediction  
> A country passes a law: "The budget must balance every year, no exceptions." A deep recession then cuts tax revenue sharply. Name two or three things you expect politicians to do.

> [!check]- Answer & Why  
> Likely responses are: cut spending or raise taxes while jobs are scarce; move spending somewhere the law does not count it; relabel items; or suspend or rewrite the law. The law changed what is *legal to report*. It did not remove the pressure to spend or the fall in revenue. That pressure goes to whichever exit costs politicians least.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two years in one town

A town's revenue is 90 in a bad year and 110 in a good year, so it averages 100. Its usual services cost 100.

|  | Bad year | Good year | Two-year total |
| --- | --- | --- | --- |
| Revenue | 90 | 110 | 200 |
| **Steady plan:** spending | 100 | 100 | 200 |
| Steady plan: balance | −10 | +10 | **0** |
| **Political path:** spending | 100 | 110 | 210 |
| Political path: balance | −10 | 0 | **−10** |

The bad-year deficit is the same on both paths. The difference is the good year. The extra 10 looks like spare money, so it gets spent or handed back as tax cuts. Repeat this over five cycles and the town has added 50 to its debt, and must pay interest on it out of later budgets.

**Deficit bias** is this tendency to run deficits more often, or larger, than a plan that counted everyone's costs would choose. The yardstick is a counterfactual baseline, as in *Compared to What?* (ch00.it07): here, the steady plan.

#### Concrete: two real crises

**Greece.** As a euro member, it was subject to a European limit on deficits of 3% of GDP. In October 2009 a new government raised the estimate of that year's deficit from 3.7% of GDP to 12.5%. After further revisions, the figure ended at 15.4%. A European Commission report found deliberate misreporting in 2009. A rule existed, but the number being checked was wrong. [euobserver](https://euobserver.com/economic/29258)[eu.vlex.com](https://eu.vlex.com/vid/the-greek-data-crises-871036842)

**New York City, 1975.** A city keeps an *operating budget* for daily costs such as salaries, and a *capital budget* for long-lasting things such as bridges. Borrowing is normal for the second. A 1975 federal briefing estimated that $715 million of operating costs sat inside the capital budget. Daily bills were being paid with long-term borrowing under a construction label. [fordlibrarymuseum](https://www.fordlibrarymuseum.gov/library/document/0039/1534535.pdf)

#### Representation: where the pressure goes

```mermaid
flowchart TD
    A["Pressure to spend now and tax later"] --> B["Fiscal rule limits the official number"]
    B --> C{"Which route costs the politician least?"}
    C --> D["Comply: cut spending or raise revenue"]
    C --> E["Use the escape clause"]
    C --> F["Hide it: move, relabel, retime, misreport"]
    C --> G["Rewrite, suspend or ignore the rule"]
    H["Independent watchdog and public attention"] -. "raises the cost of hiding or ignoring" .-> C
```

#### Abstract rule

> **A fiscal rule does not remove the pressure to spend. It changes the price of each way of responding. Predict behaviour by finding the cheapest route left open.**

---

### First-Principles Mechanism & Misconceptions

#### Why the bias exists

- **A shared bill, stretched across time.** This is the fiscal common-pool problem again, with an extra group at the table: future taxpayers, many of whom cannot vote yet.
- **Visible now, spread out later.** A new benefit has grateful recipients today. Its repayment is scattered across many people and years.
- **Good years create claimants.** A surplus invites every group to ask for a share.
- **Hopeful forecasts are cheap.** Predicting high revenue lets a budget look balanced when it is passed. The gap appears later.

**Boundary:** not every deficit shows bias. Borrowing in a recession, or for a long-lasting asset that passes a cost–benefit test, can be sensible. The warning sign is borrowing that is never offset in good years and buys nothing lasting.

#### Fiscal rules and escape clauses

A **fiscal rule** is a lasting numerical limit on a budget total: the deficit, the debt, spending, or revenue. An **escape clause** is a condition, written in advance, that lets the government exceed the limit temporarily.

| A sturdy escape clause states | A loose one says |
| --- | --- |
| What triggers it (deep recession, pandemic, disaster) | "Exceptional circumstances," undefined |
| Who must approve it | The minister who wants to spend |
| When it ends | Nothing |
| How the extra borrowing is offset | Nothing |

Rules are widespread but often missed. A 2025 IMF review found that deficits and debt remain well above the limits in countries' own rules. [imf](https://www.imf.org/-/media/files/publications/sdn/2025/english/sdnea2025004.pdf)

#### Misconception 1: "Balancing every single year is always prudent"

> [!question] Predict  
> Normal-year output (GDP) is 100 and revenue is 100. A recession pushes GDP to 95 and revenue to 95. Under strict yearly balance, what happens to spending, and when?

> [!check]- Answer & Why  
> Spending must fall to 95, or taxes must rise by 5, **during the recession**. That removes income from people just as sales and jobs are weak. In a boom with revenue of 105, the same rule permits spending of 105, adding fuel when the economy is already busy.

**Refute:** yearly balance makes the budget follow the economy up and down.

**Repair:** balance **over the ups and downs**, with deficits in weak years and surpluses in strong ones. Switzerland's "debt brake" for its federal budget does this with one formula. **Trend GDP** means the estimated output of a normal year.

$$
\text{spending ceiling} = \text{revenue} \times \frac{\text{trend GDP}}{\text{actual GDP}}
$$

The fraction on the right exceeds 1 when the economy is below trend, allowing a deficit, and drops below 1 in a boom, forcing a surplus. [link.springer.com](https://link.springer.com/content/pdf/10.1007/BF03399384.pdf)

**Worked example.** Trend GDP is 100.

| Step | Recession | Boom | Why |
| --- | --- | --- | --- |
| Actual GDP | 95 | 105 | Where the economy is |
| Revenue | 95 | 105 | Assume it moves with GDP |
| Trend ÷ actual | 100/95 ≈ 1.053 | 100/105 ≈ 0.952 | Corrects for the cycle |
| Ceiling | 95 × 100/95 = **100** | 105 × 100/105 = **100** | Spending stays steady |
| Balance at ceiling | **−5** | **+5** | They cancel |

Real revenue does not move exactly in step with GDP, and trend GDP is an estimate, so actual results are less tidy.

#### What if the plan turns out wrong?

The ceiling is set using forecasts. Switzerland then checks the final accounts and keeps a running tally, called the **compensation account**. A shortfall in that tally has to be made good by spending below the ceiling later. [newsd.admin.ch](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)

> [!question] Faded example  
> Trend GDP is 100 and actual GDP is 96. The government expected revenue of 96 and spent 100. Final revenue was only 94. (a) What was the planned ceiling? (b) What is the corrected ceiling? (c) What goes into the tally?

> [!check]- Answer & Why  
> (a) 96 × 100/96 = **100**. (b) 94 × 100/96 ≈ **97.9**. (c) 97.9 − 100 = **−2.1**, to be made up later. The tally matters because without it, a government could forecast high revenue every year, spend up to the inflated ceiling, and never pay for the error.

#### The Swiss escape clause

In events beyond the government's control, such as a pandemic, extraordinary spending above the ceiling is permitted. It is not free. A second tally records it, and a shortfall must normally be repaid from ordinary-budget surpluses within six years, though Parliament may lengthen that deadline. [newsd.admin.ch +2](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)

The record:

- Voters backed the rule by 85% in 2001. [files.avenir-suisse.ch](https://files.avenir-suisse.ch/production/uploads/2024/11/2024-11_essentials_18_debt_brake_en_neu.pdf)
- Federal debt fell by about CHF 27 billion from 2003 to 2019 (CHF means Swiss francs). [newsd.admin.ch](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)
- Pandemic and refugee costs went through the escape route, and CHF 26 billion was still to be offset at the end of 2025. [elibrary.imf.org](https://www.elibrary.imf.org/view/journals/002/2026/233/article-A001-en.xml)
- The rule still shapes choices: parliament approved a savings package worth about CHF 1.4 billion in 2027, and the 2027 budget meets the rule. [efd.admin.ch](https://www.efd.admin.ch/en/federal-finances)

People disagree on whether this is good. Supporters credit the rule with keeping debt low. Critics argue that Swiss debt is so low that the cuts are unnecessary. A rule can work as designed and still be argued to be too tight. [alliancesud](https://www.alliancesud.ch/en/the-debts-of-others-do-not-make-our-debt-brake-more-necessary)

#### Off-budget and creative accounting

**Off-budget** spending is public spending or borrowing kept outside the total that is checked. **Creative accounting** arranges or labels transactions so that the official number improves while the real position does not. It can be legal. Publishing false numbers is **misreporting**, a more serious step.

| Trick | What it looks like |
| --- | --- |
| Move it | A special fund or state company borrows instead of the budget |
| Relabel it | Salaries become "capital"; routine costs become "emergency" |
| Retime it | Push bills into next year; sell future revenue for cash today |
| Disguise it | A loan is dressed as a financial trade |
| Change its form | A cash subsidy becomes a tax expenditure (a special tax break) |

Greece gives an example of disguise. A *currency swap* is a contract to exchange payments in one currency for payments in another. Swaps arranged with Goldman Sachs in 2000–2001 lowered Greece's reported debt by €2.3 billion, with costs pushed into later years. The bank maintains that they complied with the European accounting rules of that time. These swaps are a separate matter from the 2009 deficit misreporting. [ibtimes](https://www.ibtimes.com/goldman-sachs-details-2001-greek-derivative-trades-375705)[goldmansachs](https://www.goldmansachs.com/media-relations/in-the-news/archive/greece.html)

**The detection test:** *Did what the government owns, owes, or must pay actually improve, or did only the label or location change?*

> [!question] Predict the response  
> A law caps government **spending**. A minister wants to give firms 5 billion for new equipment, but the cap is full. What is the likely move, and why?

> [!check]- Answer & Why  
> Offer a 5 billion **tax credit** instead. It lowers revenue rather than raising spending, so a spending cap misses it. The effect on the budget balance is about the same as a grant if take-up is the same. A sturdier design limits tax expenditures too, or checks the balance alongside spending.

#### Misconception 2: "A balanced-budget rule guarantees balanced budgets"

> [!question] Predict  
> Country A has a strict balance law. Country B has none. Can you conclude that A has the smaller true deficit?

> [!check]- Answer & Why  
> No. You need to know what A counts, who checks the numbers, what the exceptions are and what happens after a breach. Greece had a numerical limit and misreported. New York ran up operating costs inside its capital budget. B might also be balanced for other political reasons.

**Refute:** a rule is a statement about a measured number. It cannot enforce itself, and the measurement can be moved.

**Repair:** treat a rule as a fence with possible gates. Ask four questions.

1. **What is counted?** Anything outside it is where spending may move.
2. **When is it checked?** A forecast-only test rewards hopeful forecasts.
3. **What opens the escape clause?** Look for a trigger, an approver, an end date and a payback plan.
4. **Who can see a breach, and what follows?** No observer and no consequence means a weak rule.

#### Independent fiscal watchdogs

An **independent fiscal watchdog** (often called a fiscal council) is a public body, shielded from the governing party's control, that checks forecasts, estimates the cost of policies, or reports whether rules are being met. It normally cannot tax, spend or veto. Its power is to make a dodge **visible**, which raises the political price.

The IMF review reports that institutions such as these strengthen compliance. [Inference] Part of that link may arise because governments already inclined to obey rules are also more willing to create watchdogs. [imf](https://www.imf.org/-/media/files/publications/sdn/2025/english/sdnea2025004.pdf)

A watchdog is only as strong as its protection:

- **Hungary, 2010:** after the council's head criticised government budget plans, its funding was cut from 835 million forints to 10 million. [Wikipedia](https://en.wikipedia.org/wiki/Fiscal_Council_of_Hungary)
- **United Kingdom, 2022:** the government declined the watchdog's offer to assess a large package of tax and spending plans, and financial markets reacted sharply. Other weaknesses in the package also contributed. A later law lets the watchdog publish its own assessment when ministers do not ask for one. [wikipedia](https://wikipedia.com/wiki/Truss%27s_mini-budget)[finance.yahoo.com](https://sg.finance.yahoo.com/news/law-introduced-strengthen-obr-prevent-230100006.html)

Look for secure funding, protected leaders, full access to data and the right to publish.

---

### Contrasting Cases

**Germany, 2025–26: a legal route outside the limit.** In March 2025 Germany amended its debt brake and, among other changes, set up a €500 billion fund outside the ordinary budget for extra infrastructure. The key question is additionality: how much more gets built than would have been built anyway? [bruegel](https://www.bruegel.org/newsletter/what-does-german-debt-brake-reform-mean-europe)

The ifo research institute estimated that 95% of the fund's 2025 borrowing produced no additional investment; the IW institute put its figure at 86%. For the first half of 2026, ifo's estimate fell to 53%. These are economic estimates that depend on the chosen baseline, not findings that the law was broken. [cleanenergywire +2](https://www.cleanenergywire.org/news/economists-business-leaders-warn-misuse-one-year-after-germany-adopted-eu500bn-special-fund)

| Case | What happened | Open or hidden? | Lesson |
| --- | --- | --- | --- |
| Switzerland, pandemic | Borrowed under escape clause | Open, with payback | Flexibility and limits can coexist |
| Germany, special fund | Borrowing authorised outside the limit | Open, but additionality disputed | Legal and visible can still displace ordinary spending |
| New York, 1975 | Daily costs labelled capital | Obscured | Labels can defeat balance requirements |
| Greece, 2009 | Deficit badly understated | Misreported | A rule needs trustworthy numbers |
| **Non-example:** honestly recorded borrowing for a worthwhile bridge | Counted, published, inside the rule | Open | A deficit alone is not bias or trickery |

**Why a fund can fail to add anything** (made-up numbers): the budget originally planned 30 of rail investment. The government moves all 30 to a new borrowing fund, then spends the freed 30 on routine items. The fund reports 30 of "investment," total borrowing is up by 30, and rail investment is unchanged.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A Swiss-style rule has trend GDP of 100. (a) Actual GDP and revenue are both 92. Find the ceiling and balance. (b) In a normal year, with actual GDP and revenue both 100, officials claim trend GDP is 104. What happens?

> [!check]- Answer & Why  
> (a) Ceiling = 92 × 100/92 = **100**, so the balance is **−8**. The deficit is allowed because output is below normal, and matching surpluses are expected when it is above normal. (b) Ceiling = 100 × 104/100 = **104**, permitting a deficit of 4 in a normal year. An inflated estimate of "normal" loosens the rule without changing its wording, which is why independent estimates matter.

> [!question] 2. Discrimination  
> Classify each as use of an escape clause, creative accounting, or misreporting.  
> (a) After a major earthquake, the legislature approves extra borrowing with a five-year payback, as the law provides.  
> (b) A city sells 30 years of parking revenue to cover this year's salaries.  
> (c) A finance ministry leaves known unpaid hospital bills out of figures that are supposed to include them.

> [!check]- Answer & Why  
> (a) **Escape clause:** the trigger, approval and payback follow a rule set in advance. (b) **Creative accounting:** cash arrives now, but future revenue is gone, so the underlying shortfall is not solved. (c) **Misreporting:** the published number is false by the standard it claims to follow.

> [!question] 3. Novel transfer  
> A new rule says: "The central government's planned deficit may not exceed 3% of GDP, except in times of economic difficulty as declared by the finance minister." Only the budget forecast is checked. An election is next year. Predict the behaviour and propose two repairs.

> [!check]- Answer & Why  
> Expect hopeful revenue forecasts (only the plan is checked), spending shifted to funds or public bodies outside the central government (they are not counted), or a loosely justified declaration (the minister controls the exit, with no end date or payback). The election raises the cost of cutting spending, making these routes more attractive. These are likely pressures, not certainties. Repairs include: check final results and require offsets; widen what is counted; require legislative approval with a defined trigger, end date and payback; have an independent watchdog assess forecasts.

> [!question] 4. Spiral link  
> How is deficit bias like the shared bill behind the Bridge to Nowhere? Would a perfectly enforced limit on the total stop such a bridge?

> [!check]- Answer & Why  
> Both arise when those deciding receive the benefit but do not bear the full cost. The bridge spreads cost **across places**; deficit finance also spreads it **across time**. A limit on the total would not necessarily stop the bridge. It could be funded by cutting something more valuable. A total limit controls *how much*, while project scrutiny is needed to judge *what* is bought.

---

### Retention Anchors

**Primitives**

- **Deficit bias:** a tendency to borrow beyond what a full-cost plan would choose.
- **Fiscal rule:** a lasting numerical limit on a budget total.
- **Escape clause:** a pre-set, temporary exception.
- **Off-budget and creative accounting:** improving the checked number by moving or relabelling.
- **Fiscal watchdog:** an independent observer that makes dodges visible.

**Causal edges**

- Benefits now plus costs later → pressure to run deficits.
- Good-year windfalls spent → deficits do not cancel across the cycle.
- Tighter rule with cheap exits → more use of the exits.
- Visibility plus consequences → dodging costs more.

**Refuted misconceptions**

- "A balance rule guarantees balance." It limits a measured number, which can be dodged or falsified.
- "Balance every year is always prudent." It can force cuts or tax rises in a recession.

**One-line model:** ask what is counted, when it is checked, how one escapes and who is watching. Then follow the cheapest route.

## Diagnose a Budget's Politics, Unaided

## Diagnose a Budget's Politics, Unaided

### Advance Organizer

**Goal.** Given a budget summary you have never seen, you will say who gains and who pays (now and later), which lines are politically locked, and where pressure for future deficits sits.

**What you bring:**

- **Reading a budget:** revenue is money coming in, spending is money going out, and the deficit is this year's gap between them.
- **Deficit bias and hidden spending:** governments lean toward borrowing, and some costs are arranged so they don't show in the headline figure.
- **Incidence call:** the person who legally sends a tax to the government is often not the person who ends up poorer.

**When to use this.** Use it on any budget speech, subsidy plan or "fully funded" programme that announces who benefits and says little about who pays.

**A case to hold in mind.** In the United States, a 1997 law set up automatic cuts to doctors' Medicare fees when total spending on them grew too fast. On paper, that saved money. In practice, Congress passed temporary laws 17 times between 2003 and 2014 to stop the cuts, and in 2015 it repealed the formula. A saving written into law is not the same as a saving that happens. [data.issuelab.org](https://data.issuelab.org/resources/30063/30063.pdf)[medicareresources](https://medicareresources.org/?p=1012)

> [!question] Entry Prediction  
> Countries A and B each announce a deficit of 30 billion. B has also just signed a road contract paying a builder 8 billion a year for 20 years, starting next year. It has also promised some firms a 5-year tax break worth about 3 billion a year, starting next year.
>
> Have the two governments committed the same amount? Decide before opening.

> [!check]- Answer & Why  
> No. B has committed about $8 \times 20 = 160$ billion in payments and about $3 \times 5 = 15$ billion in lost tax, roughly 175 billion in all (simple sums, not present values). None of it appears in this year's deficit, because no money moves this year.
>
> The naive step is to read the headline deficit as the full list of promises. It is only **this year's gap**.

---

### Conceptual Why + Worked Example

#### Idea 1: The beneficiary–payer map

A **beneficiary–payer map** is a table that asks of every budget item: *who gains, who pays, and when?*

It works because every unit of spending is covered by someone. Taxpayers cover it now. If it is borrowed, someone covers it later through higher taxes, lower spending on other things, or higher prices. Borrowing often leaves open **which** later group that will be.

```mermaid
flowchart LR
    T["Taxes collected now: 200"] --> S["Spending this year: 230"]
    B["Borrowing now: 30"] --> S
    S --> G["People who gain now"]
    B --> L["Later payers, often not yet chosen"]
    C["Signed road contract: 6 a year for 15 years"] -.->|"not in this year's deficit"| L
    H["Tax holiday: about 4 a year"] -.->|"not in this year's deficit"| L
```

Solid arrows are inside this year's accounts. Dotted arrows are promises that sit outside them. The numbers come from the worked example below.

#### Idea 2: Commitment credibility

**Commitment credibility** is how likely a promise is to be kept when the day to keep it arrives. The promise may be to spend, tax, cut or stop.

Ask four questions:

| Question | Makes the promise stronger | Makes it weaker |
| --- | --- | --- |
| What happens if nobody acts? | The promise carries itself out | Someone must pass a new law to keep it |
| How hard is it to undo? | Many people can block a change | One decree or simple vote undoes it |
| Who loses when it is kept? | Losers are scattered or unaware | Losers are organised, or feel it sharply |
| What is the record? | Kept before, and an independent watchdog is checking | Postponed or rewritten before |

No single answer settles it. The Medicare cuts would have happened if nobody acted, yet doctors were organised and an ordinary law could stop the cuts.

A higher legal rank helps but does not guarantee anything. In 2016 Brazil wrote into its constitution a rule that limited federal spending growth (excluding interest) to inflation for 20 years. The limit was breached several times to allow more spending, and in 2023 a new framework replaced it, passed as a supplementary law, which needs far fewer votes than a constitutional amendment. [## 1. The New Proposed Rule Under Alternative Growth and Revenue Scenarios +2](https://www.imf.org/-/media/files/publications/cr/2023/english/1braea2023002.pdf.md)

#### The five-step procedure

1. **List** every commitment, including those outside the headline.
2. **Map** who gains and who pays, using economic incidence rather than legal labels.
3. **Lock-rate** each line:
   - **Locked:** continues automatically by standing law or contract.
   - **Sticky:** can legally change, but organised or visible losers make it hard.
   - **Open:** can realistically be changed at the yearly budget vote.
4. **Test** every future promise for credibility.
5. **Locate** the pressure, and say what evidence would change your call.

#### Worked example: Republic of Tarsia

All figures are invented, in billions.

**Revenue 200:** income tax 110, sales tax 80, and a new "employer-paid" payroll levy 10.  
**Spending 230:** pensions 70, public salaries 60, fuel subsidy 30, interest 20, roads and bridges 20, defence and other 30.  
**Headline deficit: 30.**

**Notes in the summary:**

- Pensions are tied by law to wages and grow 7% a year. Revenue grows 5% a year.
- The government has signed to pay 6 a year for 15 years for an expressway, starting next year.
- Electronics exporters get a 5-year tax holiday from next year, costing about 4 a year.
- The fuel subsidy "will end in year 3", just after an election. It has been postponed twice.

**Step 1: List.** Add the expressway and the tax holiday.  
*Why:* they cost nothing this year but bind later years. The expressway totals 90. In present value at 5% that is about 62, smaller than 90 but far from zero.

**Step 2: Map.**

| Item | Who gains | Who pays | Lock |
| --- | --- | --- | --- |
| Pensions 70 | Retirees now | Taxpayers now; a growing bill for later ones | Locked |
| Interest 20 | Lenders, repaid for money that funded earlier spending | Taxpayers | Locked |
| Salaries 60 | Public staff, users of their services | Taxpayers | Sticky |
| Fuel subsidy 30 | Fuel buyers, mostly in proportion to fuel used | Taxpayers now or later | Sticky |
| Roads and bridges 20 | Particular districts and builders | Taxpayers nationwide | Open for new projects |
| Defence and other 30 | Mostly the broad public | Taxpayers | Mixed |
| Expressway (0 this year) | Builder, later road users | Later taxpayers | Locked |
| Tax holiday (0 this year) | Exporters' owners, perhaps their workers | Others, later | Sticky once granted |

*Why the roads line matters:* it has the Bridge to Nowhere pattern. A few places gain a lot, while each national taxpayer pays too little to fight it.

*Why salaries are only "sticky":* they are voted each year, but cutting them provokes an organised group. A legal label does not tell you how politically locked a line is.

**The levy needs an incidence call.** Suppose workers' supply elasticity is 0.2 and employers' demand elasticity is 0.8 in size. The less responsive side bears more:

$$
\text{workers' share}=\frac{0.8}{0.2+0.8}=80\%
$$

So about 8 of the 10 falls on workers, mainly through slower wage growth, and about 2 on employers. "Employer-paid" describes who sends the money.

**Steps 3 and 4: Lock and test.** The lock ratings are in the table. Now the future promises:

- **Expressway payments: high credibility.** A signed contract is costly to break.
- **End of fuel subsidy: low.** Drivers would feel it at once, a decision is needed near an election, and it has slipped twice.
- **Tax holiday ending: low to medium.** Exporters will lobby hard for an extension.

**Step 5: Locate the pressure.** After five years:

$$
\text{pensions}=70(1.07)^5\approx 98.2,\qquad \text{revenue}=200(1.05)^5\approx 255.3
$$

Pensions rise from 35% of revenue to about 38.5%, up 3.5 percentage points. This revenue figure ignores the tax holiday, so the squeeze is slightly understated.

**Verdict.** The pressure sits in (a) locked pensions outgrowing revenue, (b) expressway payments missing from today's deficit, and (c) any forecast that counts the fuel saving. A call on (c) would change if the government began paying a cash transfer to affected households and then raised fuel prices on schedule.

---

### Faded Example

**Republic of Veld** (billions). Revenue 150, spending 165, headline deficit 15.

Spending: civil-service pensions 30, health 40, army 25, farm support 12, interest 8, other 50.

- Farm support is paid **per hectare**, voted yearly, and "will end in two years". Farmers are organised and decide several close districts.
- A temporary income tax cut worth 6 a year is written to expire just after next year's election.
- A state-owned hospital company has borrowed to build. The government has signed to pay its loan instalments of 2.5 a year for 10 years.
- Pensions grow 8% a year and revenue 4%.

> [!question] Fill the gaps
>
> 1. **List:** The headline misses a firm commitment totalling ____.
> 2. **Map:** Farm support is paid to farmers, but over time much of the gain likely goes to ____, because ____.
> 3. **Test:** The end of farm support has ____ credibility, and the tax cut's expiry has ____ credibility, because ____.
> 4. **Locate:** In five years pensions move from ____% of revenue to ____%.

> [!check]- Answer & Why
>
> 1. **25** ($2.5 \times 10$). The borrowing sits in a separate company, but the government has signed to repay it. Where the debt is recorded does not change who pays.
> 2. **Landowners.** A payment per hectare makes each hectare worth more, so rents and land prices tend to rise (capitalisation). A farmer who rents may keep little of it.
> 3. **Low** and **low.** Ending support hits an organised group with electoral weight. Letting the cut expire raises people's tax bills, which they will notice. Expiry happens if nobody acts, but that default is weak protection when an ordinary vote can extend the cut.
> 4. $30/150 = 20\%$ today. In year five, $30(1.08)^5 \approx 44.1$ and $150(1.04)^5 \approx 182.5$, giving about **24.2%**.

---

### Boundary Conditions & Failure Modes

| Where it can break | What to do |
| --- | --- |
| **Borrowed money is not labelled.** You cannot say pensions, rather than roads, were "the borrowed part". | Record borrowing against the budget as a whole. |
| **Elasticities are unknown.** | Give a direction or a range, and state your assumption. |
| **The summary is silent** on contracts or unpaid bills. | Write "not disclosed", not "zero". Look for audit or fiscal watchdog reports. |
| **A crisis arrives.** Lines that looked locked can be cut, and firm rules suspended. | Treat lock ratings as judgments about current politics, not laws of nature. |
| **Later payers also gain.** A durable bridge serves the people still paying for it. | Do not call all borrowing unfair. Check whether later payers get something. |
| **You want a verdict on whether the debt can be carried.** | This procedure locates pressure. It does not settle that question by itself. |

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem: Republic of Kalo  
> Figures are in billions. Revenue 90, spending 104. A law caps the deficit at 15, and the budget counts spending only when cash is paid.
>
> Spending: teacher salaries 28 (three-year union contract), pensions 24 (set by law), interest 9, electricity subsidy 15 (renewed yearly by decree), new stadium 4 (in the budget committee chair's district), other 24.
>
> Notes: Bills of 7 for work completed this year will be paid next January. The official plan shows the deficit falling to 2 next year, mainly because the electricity subsidy ends. The richest fifth of households use 35% of the subsidised power, and all the subsidy goes to households. Pensions grow 9% a year and revenue 6%.
>
> Name who gains and pays, what is locked, and where the pressure sits. Include the pension share in four years.

> [!check]- Answer & Why  
> **List.** The headline deficit is $104 - 90 = 14$, just under the cap. Adding the delayed bills gives **21**. The rule is met only because of when cash moves.
>
> **Map.**
>
> - Teachers and pupils, retirees, and lenders gain from their lines. Taxpayers pay now, and borrowing passes part of the total to later payers.
> - The richest fifth gets about $0.35 \times 15 = 5.25$ of the power subsidy.
> - The stadium's gains are concentrated in one district, with the cost spread nationally.
> - Contractors carry a cost now by waiting. Taxpayers pay the 7 next year.
>
> **Lock.** Pensions and interest are locked. Salaries are locked for the contract period and sticky afterwards. The subsidy is sticky: a decree can end it, but households would feel the price rise at once. A new stadium is legally open, though the chair's interest protects it.
>
> **Test.** The plan to end the subsidy has low credibility. It is easy to renew and unpopular to stop.
>
> **Locate.** If the subsidy stays, most of the promised improvement disappears, and the 7 in delayed bills lands next year. Pensions go from $24/90 \approx 26.7\%$ of revenue to $33.9/113.6 \approx 29.8\%$.
>
> **What would change the call:** the subsidy is actually cut, with support already in place for poorer households.

> [!question] Transfer: a national battery plan  
> A minister says: "Our plan raises money and costs nothing."
>
> - A new tariff (a tax on imports) of $20 applies to each imported battery, which costs $100 on the world market. Importers pay it.
> - This year buyers purchase 10 million batteries: 6 million imported and 4 million home-made.
> - New plants will get a $10 tax credit per battery, with no cap or end date. None are open yet.
> - By year four, new plants add 4 million batteries. Purchases stay at 10 million.
> - Both measures are promised to end "once the industry is competitive".
>
> Assume the world price does not change and home-made batteries sell for the same price as imports. Diagnose the plan.

> [!check]- Answer & Why  
> **Who pays.** The price rises to $120, so buyers bear the tariff even though importers send the money. They pay an extra $20 \times 10 = 200$ million dollars a year.
>
> **Who gains now.** The government collects $20 \times 6 = 120$ million. Existing producers take in $20 \times 4 = 80$ million more. That 80 passes from buyers to producers **without appearing in the budget**. It is extra sales money, not necessarily all profit.
>
> **Year four.** Imports fall to 2 million, so tariff revenue falls to 40 million. The tax credit costs $10 \times 4 = 40$ million. The net gain to the budget goes from 120 million to **zero**, while buyers still pay an extra 200 million.
>
> **Lock and credibility.** The end promise is weak. "Competitive" has no measure or date, so nothing happens by default, and the producers who would lose have every reason to argue they are not ready. Expect both measures to become sticky.
>
> **Pressure.** It sits in a shrinking tariff take and an uncapped credit that grows with output. This diagnosis does not decide whether the industry is worth building. It shows that "costs nothing" is false.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Paid by employers", "paid by importers" | Make an incidence call |
| "Over 15 years", "a state company will borrow" | Add it to your list of commitments |
| "Temporary", "will be phased out" | Run the four credibility questions |
| Large gains in one place, national funding | Check for concentrated benefits and diffuse costs |
| A line growing faster than revenue | Compound both and compare shares |

**Invariants**

- Every unit of spending is covered by someone, now or later.
- The headline deficit measures one year's recorded gap. It is not the list of everything promised.
- A promise is only as strong as the willingness to keep it when keeping it hurts.

**Common error traps**

- Treating the legal taxpayer as the person who bears the tax.
- Treating a yearly vote as proof that a line is easy to cut.
- Counting a scheduled saving as money already saved.
- Recording zero for something the summary simply does not mention.

**One-line routine:** List, map, lock-rate, test, locate.

## Chapter 4 Synthesis: Appropriations Politics: How Budgets Get Made

This chapter asks four questions about any budget: **who wants it, who pays, who can block it, and what gets left off the page?**

In the formulas below, $b$ is the benefit to one district, $B$ is the total benefit, $C$ is the project's cost, $N$ is the number of districts sharing the bill equally, and $m$ is the full cost of raising each unit of money ($m = 1$ means raising it costs nothing extra).

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Shared national bill"] --> B["Each district counts only its slice"]
    C["Concentrated benefits, diffuse costs"] --> D["Gainers push, payers barely resist"]
    B --> E["Project passes district test but may fail national test"]
    D --> E
    R["Local cost share"] -.->|"moves local test toward national"| B
    E --> F["Logrolling builds a majority"]
    V["Veto points and fallback rule"] --> F
    F --> G["Authorisation: permission"]
    G --> H["Appropriation: legal power to spend"]
    V --> H
    H --> J["Spending can exceed its total value"]
    K["Benefits now, costs later"] --> L["Deficit bias"]
    J -->|"if not fully paid for"| L
    L --> M["Fiscal rule limits a measured number"]
    M --> N["Exits: off-budget moves, relabelling, delay"]
    W["Watchdog"] -.->|"makes dodging costlier"| N
    N --> P["Commitments larger than the headline deficit shows"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure mode |
| --- | --- | --- | --- |
| District test vs national test | Will this district want it? ($b > mC/N$) | Is it worth doing? ($B > mC$) | Treating local support as proof of value |
| Authorisation vs appropriation | Is the programme permitted? | Is there legal power to spend? | Announcing a programme as funded when it isn't |
| Common-pool problem vs deficit bias | Are costs pushed onto **other payers**? | Are costs pushed into **later years**? | Fixing one and assuming the other is solved |
| Overall balance vs primary balance | How big is the gap including interest? | How big is it before interest? | Subtracting interest when finding the primary balance |
| Cash grant vs tax break | What is paid out? | What is left uncollected? | Thinking a tax break costs nothing |
| Legal payer vs true bearer | Who hands over the money? | Who ends up worse off? | Believing "employers pay" settles it |
| Lapse vs carry-over fallback | Does spending stop without agreement? | Does last year's budget continue? | Calling carry-over harmless when inflation is eroding it |
| Real saving vs accounting move | Did spending fall or revenue rise? | Did only the label, timing or location change? | Counting a better headline as a better position |
| Fiscal rule vs watchdog | What limit applies? | Who checks and exposes dodges? | Assuming a written limit enforces itself |

### Interleaved Practice Set

> [!question] Problem 1: Three halls, five districts  
> A legislature has 5 districts that share costs equally, with $m = 1.2$. Districts A, B and C each want a hall costing 100 that is worth 90, all of it to the host district.
>
> 1. Does each hall pass the district test? The national test?
> 2. A, B and C bundle all three. What does each gain or lose, and what is the total?
> 3. The bundle passes as an authorising law. Can contracts be signed?
> 4. Would a district still want its own hall, taken alone, if it paid 80% of the cost itself and shared the other 20% equally among all five?

> [!check]- Answer & Why
>
> 1. District: $90 > 1.2 \times 100 / 5 = 24$, so it passes. National: $90 < 120$, so it fails.
> 2. Each member pays a fifth of all three halls: $3 \times 120 / 5 = 72$. Net gain is $90 - 72 = +18$. Districts D and E each lose 72. Total: $3(18) - 2(72) = -90$.
> 3. Not on that law alone. Authorisation is permission; an appropriation is still needed, which is another point where the bundle can be stopped.
> 4. No. It pays $1.2 \times (80 + 20/5) = 100.8$, which is more than 90.
>
> **Why:** logrolling turns three losing projects into a winning coalition. Nobody has to be corrupt. A higher local share makes the district face more of the true cost.

> [!question] Problem 2: Meeting the rule  
> Revenue is 500. Total spending is 560, of which 40 is interest. GDP is 2,000. A rule caps the overall deficit at 2.5% of GDP. The finance minister proposes:
>
> - (a) cutting waste worth 4
> - (b) replacing a cash subsidy of 15 with a tax break of 15 to the same firms
> - (c) moving 12 of road spending to a state company that will borrow with a government guarantee
>
> Find the overall and primary balances. Does the plan meet the rule, and how much has really improved?

> [!check]- Answer & Why  
> **Start:** overall balance $= 500 - 560 = -60$. Primary balance $= 500 - (560 - 40) = -20$. The cap is 50, so the deficit is 10 too high.
>
> - (a) is a real saving of 4, but that is less than half of the 10 needed.
> - (b) changes nothing in the balance: revenue and spending both fall by 15.
> - (c) removes 12 from the measured deficit, but the roads are still built and the government still stands behind the debt.
>
> **Reported deficit:** $60 - 4 - 12 = 44$, which passes. **With the road borrowing counted:** 56, which fails. The only real improvement is 4. A watchdog should report the guarantee next to the headline figure.

> [!question] Problem 3: No budget by the deadline  
> One chamber wants school meals raised from 200 to 230. The other wants them cut in real terms. Inflation is 6%. A new flood programme worth 50 has been authorised. If there is no agreement, last year's appropriations carry over. Pensions are paid under a permanent law: they are now 100, growing 8% a year, while revenue is 500, growing 4% a year.
>
> 1. With no agreement, what happens to meals, floods and pensions?
> 2. Who can better afford to wait on meals?
> 3. What share of revenue do pensions take in 10 years?

> [!check]- Answer & Why
>
> 1. Meals stay at 200, worth $200/1.06 \approx 188.7$ in last year's prices, a real cut of about 5.7%. The flood programme gets nothing, since it was not in last year's appropriations. Pensions continue and keep growing under their law.
> 2. The chamber wanting a real cut, because the fallback delivers one without its doing anything.
> 3. Pensions: $100 \times 1.08^{10} \approx 216$. Revenue: $500 \times 1.04^{10} \approx 740$. The share rises from 20% to about **29%**.
>
> **Why:** find who can block, then what happens if they do. Changing pensions needs a change to the permanent law, not just the yearly budget.

> [!question] Problem 4: The "temporary" tax holiday  
> A bill gives employers in one industrial zone a five-year payroll tax holiday, estimated at 30 a year. The summary says employers will benefit and that savings phased in over 15 years will cover it.
>
> Rewrite the break as spending, say who may gain, and identify what you would not yet count as true.

> [!check]- Answer & Why
>
> - **As spending:** a cheque of 30 a year, about 150 over five years, to employers in the zone.
> - **Who gains:** possibly owners through profits, workers through wages or jobs, landowners through rents, or customers through prices. The name on the break does not settle it.
> - **Politics:** the gains are concentrated and the cost is spread thinly, so expect strong pressure to renew.
> - **Not yet true:** that the holiday will end in year five, that the later savings will happen, or that repeal would raise exactly 30. Behaviour changes, and both promises must survive the moment when keeping them hurts.
>
> **Why:** record the savings as a promise to test, not as money already held.

### Novel Transfer Challenge

> [!question] The cooperative ice plants  
> Ten fishing cooperatives fill a shared fund with equal levies totalling 100 a year. Any 6 can approve a budget. A rule says yearly spending cannot exceed that year's levies.
>
> Six cooperatives each want an ice plant. Bought outright, a plant costs 50. Each is worth 55 in total, all to its host. Buying six at once would break the rule, so they propose leasing each at 10 a year for 7 years, recorded as "rent". Take $m = 1$ and ignore interest and timing.
>
> 1. Will the six vote for the package?
> 2. Is it good for the federation?
> 3. What does the rule catch, and what does it miss?
> 4. What happens if the other four object in year 3?
> 5. Suggest a repair that keeps worthwhile plants possible.

> [!check]- Answer & Why
>
> 1. Yes. Each leased plant costs $10 \times 7 = 70$. Each member pays $6 \times 70 / 10 = 42$ for a plant worth 55, a gain of 13.
> 2. No. Total benefit is $6 \times 55 = 330$ and total cost is $6 \times 70 = 420$, a net loss of 90. The four outsiders each lose 42. Bought outright, each plant would pass the national test ($55 > 50$).
> 3. It catches the 300 upfront purchase. It sees only 60 a year under the lease and misses the 420 commitment. It has pushed a worthwhile project into a costly form.
> 4. Changing next year's budget does not by itself cancel a signed lease. The 60 is locked in, leaving only 40 of each year's levies for everything else.
> 5. Count the full lease at signing, have hosts pay a large share, and either buy plants one at a time or permit openly recorded borrowing for them. At an 80% host share, a member of this package would reject leasing (it pays $56 + 8.4 = 64.4$) but still accept outright purchase ($40 + 6 = 46$).
>
> **Why:** this joins the common-pool problem, a majority coalition, a rule dodge and a hidden commitment. In a real appraisal you would also discount the later payments, which would narrow the gap between leasing and buying.


# Debt Crises and Debt Dynamics

## Cities in Crisis: New York and Detroit

## Cities in Crisis: New York and Detroit

**Quick refresher:** debt is a **stock** (what is owed at a moment), while revenue and spending are **flows** (what comes in and goes out over a year). A budget shows those flows, and the **primary balance** is revenue minus all spending except interest.

### Advance Organizer

This chapter asks when borrowing turns into a crisis. You already know how to read a government's budget. Now you will see how a government can reach a day when it **cannot pay the bills in front of it**.

Two American cities show this:

- **New York, 1975**, where lenders stopped lending.
- **Detroit, 2013**, where the city filed for **bankruptcy**, a court process that can reduce debts a city is unable to pay.

You will learn three tools:

| Tool | The question it answers |
| --- | --- |
| Liquidity vs. solvency | Is the problem cash *now*, or ability to pay *ever*? |
| Rollover need | How much must lenders supply this year? |
| Shrinking tax-base spiral | Can a higher tax rate actually close the gap? |

> [!question] Entry Prediction  
> City A owes $400 million. City B, similar in size, owes $4,000 million. Which one is more likely to be unable to pay its bills this year? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You cannot tell from the totals.** You need to know how much falls due this year, what cash the city has, what its budget leaves over, and whether anyone will lend. The worked example below builds a case where the city with one tenth of the debt is the one in trouble.

### Intuition to Formalism (Concreteness Fading)

#### A concrete start: New York runs on new IOUs

A **note** is a short-term IOU: the city borrows now and repays within months. Cities often use notes to bridge the wait before tax money arrives.

New York went much further. For about ten years it covered budget gaps with optimistic assumptions and growing amounts of short-term debt. By early 1975 it owed $5 billion to $6 billion in short-term debt, against an operating budget of $11.5 billion. [gc.cuny.edu](https://newlaborforum.commons.gc.cuny.edu/2020/10/03/more-austerity-coming-lessons-from-new-yorks-1970s-fiscal-crisis/)[hosting.nyu.edu](https://polyarchives.hosting.nyu.edu/items/show/270)

Old notes were repaid by selling new ones. This is called **rolling over** debt, or **refinancing**. It works only while someone buys the new notes.

Then buyers vanished. Banks lost confidence in the city's numbers and managers, and no one bid for its notes or bonds (a **bond** is a longer-term IOU). In May 1975, federal officials were told that the city had to borrow about $750 million within days to cover payrolls, notes coming due and other bills. [wagner.nyu.edu](https://wagner.nyu.edu/files/faculty/publications/Forsythe_Debt_Management_in_NYC_ABFM_2008_Final.pdf)[fordlibrarymuseum](https://www.fordlibrarymuseum.gov/library/document/0039/1534535.pdf)

The city's buildings, residents and taxpayers had not disappeared overnight. What disappeared was **the next loan**.

#### A picture of the cash

| This year's cash | Question |
| --- | --- |
| Old debt coming due | What must be repaid? |
| + Interest | What does the borrowing cost? |
| − Primary surplus | What does the budget leave over? |
| − Spare cash | What is already in the bank? |
| **= Rollover need** | **What must lenders newly provide?** |

#### The abstract rule

**Rollover need** is the new borrowing a government must obtain to keep paying on time:

$$
N = D_{\text{due}} + I - PB - C
$$

Here $D_{\text{due}}$ is debt coming due, $I$ is interest, $PB$ is the primary balance (negative if there is a deficit), and $C$ is spare cash. If $N$ is zero or less, no new lender is needed.

This separates two different failures:

- **Liquidity** asks whether you can pay what is due **now**, using cash you have or can borrow. You are **illiquid** if lenders will supply less than $N$.
- **Solvency** asks whether your **future** primary surpluses are worth at least what you owe today:

$$
PV(\text{future primary surpluses}) \ge \text{amount owed today}
$$

$PV$ means present value: what those future amounts are worth in today's money. A government that fails this test is **insolvent** unless taxes, spending or the debts themselves change.

#### Worked example: small debt, big trouble

Two invented cities both borrow at 5%. Amounts are in millions. Neither has spare cash.

|  | Ashport | Borrowville |
| --- | --- | --- |
| Total debt | $400 | $4,000 |
| Due this year | $400 (all of it) | $200 |
| Interest this year | $20 | $200 |
| Primary surplus, each year for 10 years | $60 | $600 |

**Step 1: find rollover need,** because this shows who depends on a lender today.

- Ashport: $400 + 20 - 60 = 360$
- Borrowville: $200 + 200 - 600 = -200$, so it needs no new loan and has money left over.

**Step 2: test solvency,** because needing a loan is not the same as being unable ever to repay. At 5%, receiving $1 a year for 10 years is worth about $7.72 today.

- Ashport: $60 \times 7.72 \approx 463$, which exceeds 400. **Solvent.**
- Borrowville: $600 \times 7.72 \approx 4{,}632$, which exceeds 4,000. **Solvent.**

**Step 3: give the verdict.** If lenders refuse Ashport, it cannot pay $360 million of what is due, although its future surpluses could cover the debt. Borrowville owes ten times as much and is fine this year.

**Step 4: choose the remedy.** Ashport needs *time*: a temporary loan or later due dates. An insolvent city would need more than time.

#### Faded example: you finish it

> [!question] Carrow City  
> Amounts are in millions. Total debt is $800, of which $300 is due this year. Interest is $40. The primary surplus is $90 a year for 15 years, and spare cash is $20. At 5\%, $1 a year for 15 years is worth about $10.38 today. Lenders offer only $100.
>
> Step 1 (given): rollover need is $300 + 40 - 90 - 20$.  
> Step 2 (yours): is Carrow liquid?  
> Step 3 (yours): is Carrow solvent?  
> Step 4 (yours): what kind of remedy fits?

> [!check]- Answer & Why  
> **Step 2:** $N = 230$, but lenders offer 100. Carrow is **illiquid**, short by $130 million.
>
> **Step 3:** $90 \times 10.38 \approx 934$, which exceeds 800. It is **solvent**, if the surplus forecast holds.
>
> **Step 4:** Bridge the $130 million or push due dates later. Cutting what lenders are owed goes further than this diagnosis supports. The weak point is the forecast: if people start leaving Carrow, the $90 surplus may not last.

#### The second trap: the base walks away

A **tax base** is the total amount being taxed, such as the value of all property or all income earned in the city. Revenue is the tax rate times that base:

$$
R = t \times B
$$

Now picture a neighbourhood where half the families have left. In the scene below, each **occupied home** pays tax, while a **vacant lot** may bring in little or nothing. Yet the **water main**, the **same road** and each **streetlamp** still run past them all.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![A city block half made of vacant lots, with a continuous road, streetlamps and underground water main still serving the few occupied homes.](Attachments/ch05_it01_v1.jpg)
*Fewer households share a street that is just as long to maintain.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

Many city costs stay put when people leave. So do promises already made, such as debt payments and pensions for retired workers. The **shrinking tax-base spiral** is the loop that follows:

```mermaid
flowchart TD
    A["Residents and firms leave"] --> B["Tax base shrinks"]
    B --> C["Revenue falls at the old rate"]
    D["Costs that shrink slowly or not at all"] --> E["Budget gap"]
    C --> E
    E --> F["Raise tax rates"]
    E --> G["Cut services"]
    F --> H["Staying costs more"]
    G --> I["Staying offers less"]
    H --> A
    I --> A
```

### First-Principles Mechanism & Misconceptions

#### Why a higher rate can backfire

Raising $t$ has two effects. The **mechanical effect** collects more from the base that exists. The **behavioural effect** shrinks that base as people move, invest elsewhere or stop paying.

Suppose the base is $1,000 million and the rate rises from 3\% to 4\%. Revenue starts at $30 million.

| Base after the rise | Revenue at 4% | Compared with $30 million |
| --- | --- | --- |
| $1,000 (nobody responds) | $40 | Gain |
| $900 | $36 | Smaller gain |
| $750 | $30 | No gain |
| $700 | $28 | **Loss** |

The break-even base solves $0.04 \times B = 30$, giving $B = 750$. A fall of more than 25% means the higher rate raises **less** money.

**Timing matters.** Houses and families cannot move overnight, so revenue may rise at first and erode over years. A one-year gain does not prove the policy works.

**Who pays also matters.** The law may bill the property owner, but the burden can move into lower house prices or higher rents. Those who can leave escape more of it. Those who cannot are left carrying more.

#### Misconception 1: "A government can always tax enough to repay"

> [!question] Predict  
> Detroit needed money in 2013. Why not simply raise tax rates?

> [!check]- Answer & Why  
> **Refute:** The city's own bankruptcy lawyers reported that it was already taxing property at or near every legal limit, with income tax rates among Michigan's highest. A research report found its property tax rates were the highest in the state. Still, property tax revenue projected for 2016 was only $90 million, against $240 million in 1995. At one stage of the housing crisis, about half of property taxes went unpaid.  
> [the detroit bankruptcy two years later idetroit free pressi +2](https://jonesday.com/ja/insights/2015/07/the-detroit-bankruptcy-two-years-later-idetroit-free-pressi)  
> **Repair:** The power to set a rate is not the power to collect any amount. Law can cap the rate, the base can move or lose value, and bills can go unpaid. There is a revenue-maximising rate, and pushing past it loses money.

Economists have estimated this directly. A study of four US cities found that Houston, New York and Philadelphia were near the peak of what their taxes could raise, while Minneapolis had room left. This work uses data from around and after the 1970s crisis, so it supports the mechanism without measuring New York's exact position in 1975. It also shows that not every city is near its peak. [nber](https://www.nber.org/digest/feb04/local-revenue-hills-evidence-four-us-cities)

#### Misconception 2: "Crises happen only when debt is enormous"

> [!question] Predict  
> If a government's debt is modest, is it safe from a crisis?

> [!check]- Answer & Why  
> **Refute:** Ashport owed $400 million and could not pay without a lender. Borrowville owed $4,000 million and needed no new loan. New York's danger came heavily from how much was **short-term** and had to be replaced again and again.
>
> **Repair:** Compare what is due now with the cash you can get now (liquidity). Then compare everything owed with the present value of future surpluses (solvency). The size of the debt alone answers neither question.

#### Where these tools reach their limits

- Solvency depends on **forecasts**. During a crisis, people can honestly disagree about whether a city is only illiquid.
- The spiral is not automatic. It is stronger when residents can move easily and the taxes buy little that they value. Taxes that fund valued services may keep people.
- Population loss is rarely the only cause. Detroit's state also cut the revenue it shared with the city. [en.wikipedia.com](https://en.wikipedia.com/wiki/Detroit_bankruptcy)
- This unit covers city governments. National governments differ in ways that later units take up.

### Contrasting Cases

#### New York, 1975: the loans stop

The base was weakening: about 600,000 jobs disappeared between 1969 and 1976, and some 800,000 people moved out during the 1970s. The sharp break came when borrowing stopped. [Wikipedia](https://en.wikipedia.org/wiki/1975_New_York_City_fiscal_crisis)

The rescue mostly bought time and forced change. The state advanced money. In November it froze repayment on $2.4 billion of short-term notes. In December the federal government agreed to provide short-term seasonal loans. Banks and city pension funds also agreed to swap notes for longer-term bonds issued by a state-created agency. The city's return to selling its own notes began only in 1979. [dl.tufts.edu](https://dl.tufts.edu/teiviewer/parent/2b88qp35j/chapter/c1)[wagner.nyu.edu](https://wagner.nyu.edu/files/faculty/publications/Forsythe_Debt_Management_in_NYC_ABFM_2008_Final.pdf)

New York had both problems: an immediate cash failure and a real budget gap underneath. Time alone would not have been enough.

#### Detroit, 2013: the base has eroded

Population fell from a peak of 1.8 million in 1950 to about 700,000. Forecasts without debt relief showed past obligations taking 43% of city revenue in 2013 and 65% by 2017. Services had badly decayed, including buses, emergency response and streetlights. [Detroit bankruptcy +2](https://en.wikipedia.org/wiki/Detroit_bankruptcy)

The city filed in July 2013. The court found it insolvent, and the final settlement removed about $7 billion of roughly $18 billion in debts. The $18 billion figure is disputed: at least one analysis argued it was substantially inflated. [Axios](https://www.axios.com/local/detroit/2023/07/18/bankruptcy-revisited-detroit-michigan-2013)[core](https://core.ac.uk/download/71363666.pdf)

#### Side by side, with a non-example

| Feature | New York 1975 | Detroit 2013 | Non-example: Millbrook (invented) |
| --- | --- | --- | --- |
| Situation | Depends on rolling over notes | Long erosion of base | Borrows each spring, repays after tax day |
| Immediate trigger | Lenders stop | Cash runs short | None |
| Deeper problem | Budget gaps, weakening base | Base cannot carry obligations | Only a timing gap |
| What helps | Time **and** budget change | Debt reduction **and** rebuilding | Routine borrowing |
| Crisis? | Yes | Yes | **No** |

Millbrook borrows short-term, but lenders readily lend and reliable taxes repay them. **Short-term borrowing alone is not a crisis.** The danger is needing a loan you may not get.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the chain by which a higher tax rate can reduce a shrinking city's revenue.

> [!check]- Answer & Why  
> The higher rate raises the cost of staying. Some residents and firms leave, invest elsewhere or stop paying, and property may lose value. The base shrinks. Since $R = t \times B$, revenue falls if the base drops by a larger proportion than needed to offset the rate rise. Fixed costs then fall on fewer payers, which can start another round.

> [!question] 2. Discrimination  
> Classify each city.  
> (a) It could repay easily from future surpluses, but a large loan is due Friday and markets are closed.  
> (b) It has cash for two more years, but its future surpluses are worth half of what it owes.  
> (c) It owes a huge sum, little is due soon, and future surpluses comfortably exceed it.

> [!check]- Answer & Why  
> (a) **Illiquid but solvent.** The problem is timing.  
> (b) **Liquid for now but insolvent** unless something changes. Cash on hand can hide the problem.  
> (c) **Liquid and solvent,** on current forecasts. Size alone does not create a crisis.

> [!question] 3. Novel transfer  
> A town's main mine has closed. Its property tax base is $500 million and the rate is 2%. The council proposes 2.6% to cover pensions, promising 30% more revenue. Judge the claim. What is the break-even base, and what evidence would you ask for?

> [!check]- Answer & Why  
> The 30% gain assumes the base does not move. Current revenue is $0.02 \times 500 = 10$ million. Break-even is $10 / 0.026 \approx 385$ million, so a fall of more than about 23% makes the rise lose money. A smaller fall still cuts the promised gain.
>
> Ask for recent population and property price trends, unpaid tax bills, legal rate limits, how base responded to past increases and whether neighbouring towns tax less. Also ask how the base would have changed **without** the rise, since the mine closure would shrink it anyway.

> [!question] 4. Spiral link: short run, long run and asset prices  
> A city announces a permanent tax rise of $600 a year on each home, with no better services. At 5\%, $1 a year for 20 years is worth about $12.46 today. Counting 20 years, what may happen to a home's price now, who bears that, and what may follow later?

> [!check]- Answer & Why  
> Buyers count future tax bills now, so the price may fall by about $600 \times 12.46 \approx 7{,}500$ dollars if the burden is fully capitalised. The owner at the time of the announcement bears that loss, even by selling immediately. In the long run, lower values can shrink the assessed base, building and repairs may slow, and mobile households may leave.

### Retention Anchors

**Primitives**

- **Liquidity:** can you pay what is due now?
- **Solvency:** can future surpluses cover what you owe?
- **Rollover need:** debt due + interest − primary balance − spare cash.
- **Shrinking tax-base spiral:** exit shrinks the base, the response makes staying less attractive, and more leave.

**Causal edges**

- Much debt due soon → heavy dependence on lenders.
- Lenders stop + too little cash → missed payments or emergency rescue.
- Base shrinks + costs stay → budget gap.
- Higher rate → possible exit → smaller revenue gain, or a loss.

**Refuted**

- "A government can always tax enough." Rates have legal and behavioural limits.
- "Only enormous debt causes crises." Timing, cash and ability to pay matter.

**Next:** Argentina, Greece and the Japan puzzle carry these questions from cities to countries.

## Argentina, Greece, and the Japan Puzzle

## Argentina, Greece, and the Japan Puzzle

### Advance Organizer

In **Cities in Crisis**, New York and Detroit showed that a government can run short of cash when lenders stop lending and it cannot create money. This unit moves up to national governments. Many of them *can* create money, yet some still fail to pay. Others owe enormous sums and keep paying.

The problem to solve is this: **when you see a government's debt, what besides its size tells you whether it can break?**

Two terms first:

- A **bond** is a tradable IOU. A lender hands over money now, and the government promises interest and repayment on a set date.
- A **central bank** is the public institution that creates a country's money and steers short-term interest rates.

| You already have | This unit adds | The next unit adds |
| --- | --- | --- |
| Liquidity vs. solvency, rollover need, exchange rates | Which money is owed, who is owed, when, and what happens if payment fails | A closer look at how debt grows over time |

> [!question] Entry Prediction  
> Three national governments have debts of these sizes, compared with one year of national output (GDP):
>
> - **X:** a little over half of one year's output
> - **Y:** about one and a quarter years' output
> - **Z:** about two years' output
>
> Which of them failed to pay as promised? Write your guess, then name **one fact other than size** that you would want to know.

> [!check]- Answer & Why  
> X is Argentina in 2001 and Y is Greece in 2009. Both later failed to pay on the original terms. Z is Japan today, which has not.
>
> If you guessed that the biggest debtor must have failed, you used size alone. The missing facts are **which currency** is owed, **who** is owed, and **when** payment is due.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two made-up countries

Norland and Sudland each produce 100 billion of output a year, and each owes the equivalent of 100 billion.

|  | Norland | Sudland |
| --- | --- | --- |
| Owes | 100 billion crowns (its own money) | 100 billion US dollars (not its money) |
| Lenders | Mostly its central bank and local savers | Mostly foreign investment funds |
| Due this year | 10 billion crowns | 40 billion dollars |
| Collects taxes in | crowns | pesos |

At the start, 1 peso buys 1 dollar. Then trouble hits: lenders grow nervous, and the peso falls until it takes **2 pesos to buy 1 dollar**.

#### Worked example: what happens to Sudland?

Assume output stays at 100 billion pesos, so we can isolate the currency effect.

1. **Convert the total debt.** $100 \times 2 = 200$ billion pesos. *Why:* taxes arrive in pesos, so the burden must be measured in pesos.
2. **Compare it with output.** Before, the debt equalled one year's output. Now it equals two years'. *Why it matters:* Sudland borrowed nothing new, yet its debt became twice as heavy.
3. **Convert this year's bill.** $40 \times 2 = 80$ billion pesos. *Why:* this is the urgent number. It is 80% of a year's *entire output*, far more than a government could raise in spare tax money.
4. **Check the exit.** Sudland's central bank can create pesos but not dollars. Selling new pesos to buy dollars would push the peso down further.

Norland's debt is still 100 billion crowns, and its bill is still 10 billion crowns. A fall in the crown would raise the price of imports, but it would not change the number of crowns Norland owes.

#### Faded example: your turn

> [!question] Finish the third step  
> A country owes **20 billion dollars plus 100 billion pesos**. Output is 400 billion pesos. The exchange rate is 5 pesos per dollar.
>
> 1. Total debt in pesos: $20 \times 5 + 100 = 200$
> 2. Compared with output: $200 / 400$, or half a year's output
> 3. The rate moves to **10 pesos per dollar**, with output unchanged. What are the new total and its share of output?

> [!check]- Answer & Why  
> $20 \times 10 + 100 = 300$ billion pesos, and $300 / 400$ is three quarters of a year's output.
>
> Only the dollar part grew, from 100 to 200 billion pesos. The peso part stayed at 100. That is why the **mix** of currencies matters, not just the total.

#### Representational: follow one payment

```mermaid
flowchart TD
    A["A payment comes due"] --> B{"Will lenders lend<br/>the money again?"}
    B -->|Yes| C["New IOU replaces old<br/>No crisis today"]
    B -->|No| D{"Can spare tax money<br/>or savings cover it?"}
    D -->|Yes| E["Pay it"]
    D -->|No| F{"Can the country's own<br/>central bank create<br/>the money owed?"}
    F -->|Yes| G["Creating it is possible,<br/>but risks inflation.<br/>Government may still refuse to pay"]
    F -->|No| H["Outside rescue<br/>or sovereign default"]
```

#### Abstract: three concepts

1. **Currency of the debt** is the money the government promised to pay. The key test is whether the country's own monetary system can create it.
2. **Creditor base and maturity** describe who holds the debt and when each part falls due. Together they set how much must be re-borrowed soon, and from whom.
3. **Sovereign default** means a national government fails to pay on the original terms. It may miss a payment, or it may force lenders to accept less money, later dates or lower interest.

**The rule to keep:** size tells you how much is at stake. Currency, lenders and dates tell you how easily a payment can fail.

#### Why dates matter: same debt, different calendar

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Two repayment calendars for a debt of 200. One has four large yearly payments of 50; the other has twenty small yearly payments of 10.">  
 <title>Same 200 owed, two repayment calendars (svg_diagram)</title>  
 <text x="320" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Same 200 owed, two repayment calendars (svg_diagram)</text>  
 <text x="140" y="44" text-anchor="middle" font-size="13" fill="currentColor">Short: 50 due each year, 4 years</text>  
 <g fill="`#c2571a`">  
 <rect x="45" y="60" width="38" height="150" /><rect x="95" y="60" width="38" height="150" /><rect x="145" y="60" width="38" height="150" /><rect x="195" y="60" width="38" height="150" />  
 </g>  
 <text x="465" y="160" text-anchor="middle" font-size="13" fill="currentColor">Long: 10 due each year, 20 years</text>  
 <g fill="`#2a78a8`">  
 <rect x="318" y="180" width="11" height="30" /><rect x="333" y="180" width="11" height="30" /><rect x="348" y="180" width="11" height="30" /><rect x="363" y="180" width="11" height="30" /><rect x="378" y="180" width="11" height="30" /><rect x="393" y="180" width="11" height="30" /><rect x="408" y="180" width="11" height="30" /><rect x="423" y="180" width="11" height="30" /><rect x="438" y="180" width="11" height="30" /><rect x="453" y="180" width="11" height="30" /><rect x="468" y="180" width="11" height="30" /><rect x="483" y="180" width="11" height="30" /><rect x="498" y="180" width="11" height="30" /><rect x="513" y="180" width="11" height="30" /><rect x="528" y="180" width="11" height="30" /><rect x="543" y="180" width="11" height="30" /><rect x="558" y="180" width="11" height="30" /><rect x="573" y="180" width="11" height="30" /><rect x="588" y="180" width="11" height="30" /><rect x="603" y="180" width="11" height="30" />  
 </g>  
 <line x1="30" y1="210" x2="625" y2="210" stroke="currentColor" stroke-width="1" />  
 <text x="140" y="232" text-anchor="middle" font-size="12" fill="currentColor">years 1 to 4</text>  
 <text x="465" y="232" text-anchor="middle" font-size="12" fill="currentColor">years 1 to 20</text>  
 <text x="320" y="258" text-anchor="middle" font-size="12" fill="currentColor">Bar height = amount that must be repaid or re-borrowed that year</text>  
</svg>

Now suppose lenders raise the interest rate from 2% to 5%, and each year's due amount is re-borrowed at the start of that year.

- **Short calendar:** 50 gets the new rate in year one. Extra interest is $50 \times 0.03 = 1.5$.
- **Long calendar:** only 10 does. Extra interest is $10 \times 0.03 = 0.3$.
- **Once everything has been replaced:** both pay $200 \times 0.03 = 6$ extra a year.

*Why:* old bonds keep their old rate until they fall due. Long dates **delay** the pain and buy time to respond. They do not remove it.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

- **Currency:** a government taxes mostly in home money. If it owes someone else's money, it must obtain that money through trade, new loans or a rescue.
- **Lenders:** local banks, insurers and pension funds often need assets in home money, so they tend to stay longer. A central bank is very unlikely to stage a sudden exit. Foreign funds can leave more readily. These are tendencies, not guarantees.
- **Dates:** a debt is tested when it falls due. A large bill due next month is a liquidity problem, even for a borrower that might manage over ten years.

#### Three real cases

**Argentina.** By law, one peso was worth one dollar. About 97% of the government's debt was in foreign money, so its safety depended on that link holding. The government defaulted in December 2001, during a long recession, and dropped the link the following month. Measured against a year's output, the debt then exploded from 62% to 164%. Estimates differ between sources, but all show a huge jump. The jump came *after* the default. The risk of it was one reason lenders had already lost confidence. [intereconomics +2](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)

**Greece.** Greece used the euro, a currency shared with other countries, so its government could not order new euros to pay its bills. In late 2009, a new government revealed that the year's budget shortfall was almost double the earlier estimate. Lenders pulled back while an 8.5-billion-euro bond was due on 19 May 2010, and European governments and the International Monetary Fund (a lender funded jointly by member countries) stepped in. In 2012, private holders took a 53.5% cut to the face value of their bonds. That cut is called a **haircut**. [apps.dtic.mil +2](https://apps.dtic.mil/sti/pdfs/ADA517744.pdf)

The sequel is revealing. Greek debt was still about 160% of a year's output in 2023, but much of it was now owed to official European lenders, with one major block of loans averaging 42.5 years to repayment. The currency was the same. The lenders and dates were very different. Budgets and the economy changed too, so this is not a clean experiment. [collections.fes.de](https://collections.fes.de/publikationen/download/ftpack/plain/450116)

**Japan.** Government debt was roughly 207% of a year's output in the latest estimate used here. Yet the borrowing is nearly all in yen, with an average of about nine years to repayment. In June 2026, the Bank of Japan alone held 46.7% of government bonds, not counting very short-term bills. Most of the remaining bonds sat with domestic institutions. [imf](https://www.imf.org/en/publications/fandd/issues/2026/09/japans-debt-beyond-the-headlines-anand/index.md)[yxinsights](https://www.yxinsights.com/p/what-are-jgbs)

#### The Japan puzzle is not "Japan is safe forever"

`[Inference]` Currency, lenders and dates explain much of why Japan has avoided a crisis at a debt size far above Argentina's. They are not the whole story. The government also owns large financial assets, for example.

The cushion can also change:

- The Bank of Japan raised its policy interest rate to 1.5% on 18 December 2026. [regardsofwallstreet](https://www.regardsofwallstreet.com/news/bank-of-japan-rate-decision-december-18-2026-what-time)
- The IMF expects interest payments to about double between 2025 and 2031 as old debt is replaced. [imf](https://www.imf.org/en/publications/fandd/issues/2026/09/japans-debt-beyond-the-headlines-anand/index.md)
- Foreigners held about half of the very short-term bills in June 2026, even though they held a small share of longer bonds. [mof](https://www.mof.go.jp/english/policy/jgbs/reference/Others/holdings01.pdf)

#### Misconception 1: "There is one debt level that triggers crisis"

- **Predict:** if so, Japan should have failed long before Argentina.
- **Refute:** Argentina defaulted with debt far smaller, compared with its output, than Japan's.
- **Repair:** size still matters, because a bigger debt means a bigger interest bill when rates rise. Read it together with currency, lenders, dates and the budget's ability to pay. None of these alone is a verdict.

#### Misconception 2: "Countries cannot default"

- **Predict:** a government can always tax more or create money, so every bond gets paid.
- **Refute:** Argentina and Greece could not create what they owed. Even own-money debt can fail: in 1998 Russia suspended payment on some ruble-denominated government bonds. [newbagehot.yale.edu](https://newbagehot.yale.edu/node/257)
- **Repair:** taxing has political and economic limits. Creating money can bring high inflation and a falling currency. A government may judge default less damaging. Unlike Detroit, it has no ordinary bankruptcy court to run the process, so it bargains with lenders.

---

### Contrasting Cases

| Case | Currency | Lenders and dates | Outcome | What it teaches |
| --- | --- | --- | --- | --- |
| Argentina 2001 | Mostly foreign money | Lenders lost confidence | Default | Foreign-money debt can break at a moderate size |
| Greece 2010–12 | Shared euro it did not control | Large bills due; lenders pulled back | Rescue, then haircut | A familiar currency is not the same as a controllable one |
| Russia 1998 | Own ruble | Short-dated bonds under heavy pressure | Payment suspended | Own money does not rule out default |
| Japan, late 2026 | Own yen | Large central bank and domestic holdings; long average dates | No default | A very large debt can be carried under favourable terms |

**A non-example.** A government pays every bond in full and on time, but 40% inflation means the money buys much less. Lenders have suffered a real loss. It is still **not** a default in the usual sense, because the stated payment was made. Recall the difference between nominal and real values.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the three things to check besides size. For each, say in one sentence how it can cause or prevent a missed payment.

> [!check]- Answer & Why
>
> - **Currency:** if the government cannot create the money owed, it must get it from others. A fall in its own currency also makes that debt heavier.
> - **Lenders:** holders who are likely to re-lend reduce the chance of a cash gap. Holders who can leave quickly raise it.
> - **Dates:** more falling due soon means more must be re-borrowed soon. Long dates buy time.
>
> A list without the "how" is not enough, because a new case will not arrive labelled.

> [!question] 2. Discrimination  
> Which are sovereign defaults?
>
> - (a) A government pays its own-money bond on time during high inflation.
> - (b) A government makes holders swap bonds due next year for bonds due in ten years, with no real choice.
> - (c) A city files for bankruptcy.
> - (d) A government misses a dollar interest payment and does not make it good within the allowed time.

> [!check]- Answer & Why  
> **(b) and (d).** In (b), no payment has been "cancelled", but the original terms were broken by force. In (d), the promised payment was not made.
>
> (a) reduces what lenders can buy but keeps the stated promise. (c) is a default risk or failure by a **city**, not a national government.

> [!question] 3. New case  
> **Alta** owes 40% of a year's output. Of that debt, 90% is in dollars and half falls due within 12 months, mostly to foreign funds.  
> **Baja** owes 150%, in its own money, mostly to domestic pension funds, with an average of 12 years to repayment.
>
> (i) Which is more exposed to a sudden payment crisis? (ii) If it takes twice as many of Alta's pesos to buy a dollar, and peso output is unchanged, what does its debt become compared with output? (iii) Name one fact that could change your verdict.

> [!check]- Answer & Why  
> (i) **Alta.** It needs a lot of foreign money soon from lenders who may leave.
>
> (ii) The dollar part is $40 \times 0.9 = 36$ per 100 of output, and the peso part is 4. Doubling the dollar part gives $72 + 4 = 76$ per 100 of output.
>
> (iii) Examples: Alta holds a large stock of dollars or has a dependable rescue loan. Baja's debt turns out to be heavily short-dated, or its pension funds start selling and cannot be replaced. "Baja owes more" is not enough on its own to reverse the call.

> [!question] 4. Link back to the cities  
> New York in 1975 could not sell the new short-term IOUs it needed to pay old ones. What would be the same, and what could differ, for a national government borrowing in its own money?

> [!check]- Answer & Why  
> **Same:** both face rollover need. A borrower that depends on new loans to repay old ones is in trouble when lenders stop.
>
> **Different:** the national government's central bank may be able to create the money or buy the bonds, if law and policy allow. New York had no such tool of its own. That option can prevent a cash shortage, but it does not make the underlying budget costless or sound, and it can bring inflation.

---

### Retention Anchors

**Primitives**

- **Currency of the debt:** what must be paid, and can the home monetary system create it?
- **Creditor base and maturity:** who is owed, and how soon?
- **Sovereign default:** original terms broken by a national government.

**Causal edges**

- Home currency falls → foreign-money debt gets heavier.
- More debt due soon + lenders refuse → cash gap.
- Longer dates → higher rates reach the budget more slowly.
- Cash gap in money the government cannot create → rescue or default.

**Refuted**

- ✗ One debt level predicts crisis.
- ✗ Countries cannot default.
- ✗ Borrowing in your own money makes you completely safe.

**One-line recall:** *How much, in what money, to whom, and by when?*

## The Bathtub That Grows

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

## Deriving the Debt Dynamics Equation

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

## Spirals and Surprises

## Spirals and Surprises

### Advance Organizer

You can already project debt year by year. This unit covers the two ways a calm projection breaks: the **interest rate jumps**, or the **debt itself jumps**. You need this to judge whether a budget, subsidy scheme or industrial plan is sustainable, because its biggest risk may not be in its yearly deficit.

**Two refreshers**

- **Argentina, Greece and Japan (ch05.it02):** danger depends on who lends, in what currency and when repayment falls due, as well as on how large the debt is.
- **Debt dynamics (ch05.it04):** this year's debt share comes from last year's share, the interest rate $r$, the growth rate $g$ and the primary balance $pb$ (revenue minus non-interest spending).

$$
d_t = \frac{1+r_t}{1+g_t}\,d_{t-1} - pb_t
$$

Here $d$ is debt as a share of GDP, and a positive $pb$ is a surplus.

**Four words used below**

- A **bond** is a government IOU sold to lenders.
- Its **yield** is the yearly interest rate lenders currently demand to hold it.
- A **guarantee** is a promise to pay someone else's debt if they cannot.
- A **currency peg** is a promise to hold the exchange rate fixed.

> [!question] Entry Prediction  
> A government has low debt. Overnight it guarantees bank debts nearly twice the size of the whole economy. No money changes hands.
>
> 1. What happens to recorded government debt that night?
> 2. Can this decision still wreck the budget later?
> 3. If lenders suddenly demand a much higher rate, does the interest bill on **all** existing debt rise at once?
>
> Write down three answers before opening the box.

> [!check]- Answer & Why
>
> 1. **Almost nothing is recorded as debt that night.** A promise to pay *if* something happens is not yet a loan the government owes.
> 2. **Yes.** If the banks cannot pay, private losses can become public debt.
> 3. **Usually no.** Fixed-rate debt keeps its old rate until it falls due. The new rate reaches the budget as old debt is replaced.
>
> The pattern to carry forward: a risk can be large before it appears in any total, and a rate is locked only for as long as the loan lasts.

---

### Intuition to Formalism

#### Start small: the co-signer

You co-sign a friend's $10,000 loan. Your bank balance does not change, and your list of debts looks the same. Then your friend loses their job, and $10,000 is suddenly yours.

Nothing about your monthly budget predicted the size of that jump. A government that signs a guarantee is in the same position. Such a possible future bill is a **contingent liability**: a cost that becomes real only if some event happens.

#### Case 1: Ireland, where a promise became a bill

In late September 2008, Ireland's government faced what looked like a shortage of cash at its banks. It guaranteed nearly all the liabilities of the domestic banks for two years. The central bank later put the covered amount at €352 billion, about 192% of GDP. [commission.europa.eu](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)[centralbank](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)

The problem was deeper than short cash: the banks had large losses. The state ended up putting money into them. The deficit reached about 32% of GDP in 2010, and debt rose from 24% of GDP in 2007 to 87% in 2010. About 20 points of that 2010 deficit came from bank support. [commission.europa.eu](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)[centralbank](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)

Read this carefully:

- **Not all of the rise was banks.** Ordinary deficits were large too.
- **The guarantee itself was technically never called on.** [Inference] Its cost was to tie the state to the banks, making it much harder to leave losses with the banks' lenders. [karlwhelan](https://www.karlwhelan.com/Papers/Whelan-IrelandPaper-June2013.pdf)
- **Incidence moved.** Losses that could have fallen on private lenders fell partly on taxpayers.

#### Case 2: the euro area, where fear raised its own odds

Countries using the euro borrow in a currency that none of them can create alone. Italy's 10-year yield passed 7% in November and December 2011. Spain's peaked near 7.75% on 25 July 2012. [rizzofarrugia](https://rizzofarrugia.com/published-articles/weekly/mario-draghis-term-at-the-ecb/)[Forbes](https://www.forbes.com/sites/afontevecchia/2012/08/02/draghis-calculated-disappointing-of-the-market-paves-the-way-for-ecb-bond-buying/)

The next day the head of the European Central Bank (ECB) pledged to do what was needed to save the euro, and both countries' yields fell. The ECB then set up a bond-buying programme as a **backstop** (a promise to step in as buyer). It never bought a single bond under that programme. [CNN](https://www.cnn.com/2012/07/26/business/ecb-bond-buying/index.html)[howtoretireondividends](https://www.howtoretireondividends.com/post/fed-intervention-bond-yields)

[Inference] A promise that lowers rates without being used suggests that part of the spike was fear feeding on itself. How large a part is debated, since these countries also had real weaknesses.

Here is the loop. It is called a **self-fulfilling interest spiral**: the fear of non-payment raises the cost of borrowing, which makes non-payment more likely.

```mermaid
flowchart TD
    A["Lenders fear non-payment"] --> B["They demand a higher yield"]
    B --> C["Maturing debt is replaced at the higher rate"]
    C --> D["Average r rises, so r minus g widens"]
    D --> E["Surplus needed to hold debt steady rises"]
    E --> F["That surplus looks politically unlikely"]
    F --> A
    G["Credible backstop"] -. "weakens the fear" .-> A
    H["Long maturities"] -. "slow the pass-through" .-> C
    I["Low starting debt"] -. "keeps the needed surplus small" .-> E
```

#### Worked example: same country, two stories

Alta is an invented country. Debt is 100% of GDP, growth $g$ is 3%, the old debt costs 3%, and the primary surplus is 1% of GDP. Each year a quarter of the debt falls due and is replaced. (Growth and rates are both measured before removing inflation.)

**Calm story:** new loans cost 3%.

$$
d_1 = \frac{1.03}{1.03}\times 100 - 1 = 99
$$

Debt falls, so lending at 3% looks sensible.

**Fear story:** new loans cost 9%. Nothing else changes.

*Step 1: find the average rate.* Only the replaced quarter pays 9% in year 1.

$$
r_1 = 0.25\times 9\% + 0.75\times 3\% = 4.5\%
$$

*Why:* the law of motion uses the average cost of **all** debt, not today's headline yield.

*Step 2: roll forward, replacing another quarter each year.*

| Year | Share now at 9% | Average $r$ | Debt, % of GDP |
| --- | --- | --- | --- |
| Start | 0% | 3.0% | 100.0 |
| 1 | 25% | 4.5% | 100.5 |
| 2 | 50% | 6.0% | 102.4 |
| 3 | 75% | 7.5% | 105.9 |
| 4 | 100% | 9.0% | 111.0 |

*Why:* the damage starts small and speeds up, as the average rate climbs and applies to a larger debt.

*Step 3: find the surplus that would hold debt at 100% once the rate is fully 9%.*

$$
pb^* = \frac{r-g}{1+g}\,d = \frac{0.09-0.03}{1.03}\times 100 \approx 5.8
$$

Alta needed no surplus at 3% and needs about 5.8% of GDP at 9%. If voters will not accept that, the lenders' fear becomes reasonable. **Both stories can confirm themselves.**

> [!question] Faded Example A  
> Keep everything the same, but Alta starts with debt of **40%** of GDP. Find the surplus needed to hold debt steady at a 9% rate. Then explain whether fear has as much grip.

> [!check]- Answer & Why
>
> $$
> pb^* = \frac{0.06}{1.03}\times 40 \approx 2.3
> $$
>
> About 2.3% of GDP, compared with 5.8%. **Why it matters:** the same rate shock asks much less of a smaller debt, so a promise to pay is easier to believe. Low debt reduces the risk but does not remove it, as Ireland's jump from 24% shows.

#### Case 3: Argentina, where the ruler changed length

Argentina had pegged one peso to one US dollar, and 97% of its public debt was in foreign currency. It announced a default in late December 2001, and abandoned the peg in January 2002. [intereconomics](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)[frbsf](https://www.frbsf.org/wp-content/uploads/el2002-31.pdf)

Taxes are collected in pesos, so when the peso lost value, each dollar owed took far more pesos to repay. One estimate has public debt jumping from 54% of GDP in 2001 to 153% at the end of 2002, mainly because of the fall in the currency. Other measures differ in the exact figures but show a similar leap. [intereconomics](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)

> [!question] Faded Example B (invented numbers)  
> GDP is 300 billion pesos. The government owes US$120 billion plus 30 billion pesos. The rate moves from 1 peso per dollar to 3 pesos per dollar. Hold GDP fixed in pesos.
>
> Find the debt share before and after. How much of the change came from a deficit?

> [!check]- Answer & Why  
> **Before:** $120\times1 + 30 = 150$ billion pesos, so $150/300 = 50\%$.
>
> **After:** $120\times3 + 30 = 390$ billion pesos, so $390/300 = 130\%$.
>
> The jump is 80 percentage points, and **none** came from a deficit. The number of dollars owed did not change. Their price in pesos did.

#### The abstract rule

Ordinary debt dynamics need one more term:

$$
d_t = \underbrace{\frac{1+r_t}{1+g_t}\,d_{t-1}}_{\text{old debt: interest against growth}} - \underbrace{pb_t}_{\text{primary balance}} + \underbrace{s_t}_{\text{surprise jump}}
$$

The term $s_t$ stands for **debt jumps outside the deficit**: changes that your forecast of ordinary taxes and spending does not produce. Accountants often call these *stock-flow adjustments*.

One caution: official statistics may still record a rescue **inside** that year's deficit, as happened with Ireland in 2010. For planning, put it in $s_t$ because it was not ordinary tax-and-spend, and never count it twice.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A bathtub filled by a running tap, with a full bucket suspended above it that will tip into the tub if a latch is triggered.](Attachments/ch05_it05_v1.jpg)
*Deficits fill the tub steadily; a triggered guarantee arrives all at once.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

**How the picture maps:** the water is the debt stock, the tap is the yearly deficit flow, and the hanging bucket is a contingent liability. **Where it breaks:** real debt is measured against GDP, so the tub's size changes too. A currency fall can also swell the water already in the tub with nothing poured in.

---

### First-Principles Mechanism & Misconceptions

#### Why the spiral can happen

A government usually repays old bonds by issuing new ones (**rollover**). That works while lenders keep showing up. Each lender's willingness depends partly on what they expect **other** lenders to do.

- If others will lend, repayment is likely, so lending is safe.
- If others will run, the government may be unable to replace maturing debt, so running first is sensible.

The spiral has more grip when several of these hold together:

- Debt is high, so a rate rise costs a lot.
- Much of it falls due soon.
- It is in a currency no reliable backstop can supply.
- The surplus required is beyond what politics can deliver.

A backstop helps most with a **liquidity** problem (the government could pay at normal rates but cannot raise cash now). It cannot by itself cure a **solvency** problem (the government cannot pay even at normal rates).

#### Misconception 1: "Debt changes only through annual deficits"

**Predict:** A country balances its ordinary budget for five years. Must its debt share stay flat or fall?

**Refute:** No. A rescued bank, an assumed company loan or a currency fall can raise debt sharply. A change in $r-g$ moves the share too. An IMF dataset covering 1990–2014 found that a contingent liability that came due cost 6% of GDP on average, and as much as 40% for major financial-sector bailouts. [imf](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/The-Fiscal-Costs-of-Contingent-Liabilities-A-New-Dataset-43685)

**Repair:** Ask two questions of any budget: "What is the deficit?" and "What has the government promised to pay if something goes wrong?"

#### Misconception 2: "Today's low borrowing cost is locked in"

**Predict:** A government borrowed cheaply last year. Is its interest bill safe?

**Refute:** Only on fixed-rate debt that has not yet fallen due, and only in the currency it was borrowed in. In the Alta table, the average rate tripled within four years.

**Repair:** Ask how much falls due each year, how much has a floating rate (one that resets with the market), and how much is in foreign currency.

#### Misconception 3: "Every rate spike is just panic"

**Refute:** Sometimes lenders are correctly spotting that the government cannot pay. A spike alone does not show which case you are in.

**Repair:** Check whether debt would be manageable at a calm-period rate. If yes, suspect a liquidity spiral. If no, the problem is deeper than fear.

---

### Contrasting Cases

| Case | What changed | Where it enters | What to inspect in advance |
| --- | --- | --- | --- |
| Province takes over a failed water company's loans | A possible bill became real | $s_t$ | List of guarantees and the health of each borrower |
| Currency falls while debt is in dollars | The home-currency value of debt rose | $s_t$ | Foreign-currency share |
| Yields jump while much debt falls due | The average rate climbs quickly | $r_t$ | Repayment schedule |
| **Non-example:** planned borrowing for roads | A forecast deficit added debt | $pb_t$ | The budget itself |

The road borrowing may be wise or unwise, but it is not a surprise.

> [!question] Discriminate  
> Two countries each have debt of 100% of GDP, an old rate of 3% and growth of 3%. New yields jump to 9%. Country X must replace 25% of its debt this year. Country Y must replace 5%. Both pay fixed rates on the rest. Who is more exposed this year, and is the other one safe?

> [!check]- Answer & Why  
> **X:** $r = 0.25(9) + 0.75(3) = 4.5\%$.
>
> **Y:** $r = 0.05(9) + 0.95(3) = 3.3\%$.
>
> X is far more exposed this year. Y has **bought time**, not immunity. If yields stay at 9%, each new replacement pushes Y's average upward.

---

### Exit Check (Unassisted Production)

Close the material above and answer from memory.

> [!question] 1. Mechanism recall  
> Explain how a fear of non-payment can help cause non-payment. Name two conditions that make this more likely.

> [!check]- Answer & Why  
> Fear raises the yield. Maturing debt is replaced at that yield, which raises average $r$. The surplus needed to hold debt steady then rises. If it looks unachievable, the fear is reinforced.
>
> Any two of: high debt, much debt falling due soon, foreign-currency borrowing, no reliable backstop, limited political room for a surplus. **Why:** each one either makes the shock costlier, faster or harder to stop.

> [!question] 2. Discrimination  
> Classify each as $pb_t$, $r_t$, $s_t$, or "no debt change yet":
>
> (a) A government signs a guarantee for a railway's loan.  
> (b) The railway fails and the government assumes the loan.  
> (c) A tax cut is passed with no other change.  
> (d) Floating-rate bonds reset upward.

> [!check]- Answer & Why
>
> - **(a) No debt change yet.** Risk has risen, although the debt figure has not.
> - **(b) $s_t$.** The possible bill is now real.
> - **(c) $pb_t$.** Lower revenue worsens the primary balance, other things equal.
> - **(d) $r_t$.** The cost of existing debt changes without new borrowing.

> [!question] 3. Novel transfer: a power subsidy  
> A government keeps electricity cheap by having a state power company sell below cost. The company covers the gap with dollar loans that the government guarantees. Public debt is 40% of GDP. The company's loans are worth another 10% of GDP. The budget shows a small deficit.
>
> The price of a dollar in local currency then doubles, the company fails and the government takes over the loans. Hold local-currency GDP and all other debt fixed. Find the new debt share and give your judgment of the scheme.

> [!check]- Answer & Why  
> The loans are now worth $10\times2 = 20\%$ of GDP, so debt is $40 + 20 = 60\%$.
>
> **Judgment:** the scheme looked cheap because its cost sat in a company's borrowing. Electricity users gained first, while taxpayers carried a hidden risk. Two surprises stacked: a currency fall enlarged the loan, then the guarantee moved it onto the government. A sound review would list the guarantee, the losses building each year and the dollar exposure **before** failure.
>
> **What would change the call:** a company that earns enough dollars to repay, or one with no dollar exposure and a realistic path to covering its costs.

> [!question] 4. Spiral link to fiscal rules and hidden spending  
> A government faces a legal deficit limit. Why might it prefer guaranteeing a loan to paying a subsidy directly? What should an independent fiscal watchdog publish?

> [!check]- Answer & Why  
> A direct subsidy raises spending now. A guarantee may leave today's deficit unchanged, while the beneficiaries gain immediately. This rewards deficit bias and off-budget spending, because a later government may get the bill.
>
> The watchdog should publish each guarantee's size, currency, borrower health, trigger and estimated chance of being called. **Why:** a limit on the deficit alone can push risk to where the limit does not look.

---

### Retention Anchors

**Primitives**

- **Contingent liability:** a public bill that depends on a future event.
- **Self-fulfilling interest spiral:** fear raises borrowing costs and so strengthens the reason for fear.
- **Debt jump outside the deficit:** a change that the ordinary tax-and-spending forecast does not produce.

**Causal edges**

- Guarantee → event → public debt jumps.
- Higher yield → rollover → higher average $r$ → larger surplus needed.
- Currency fall → foreign-currency debt costs more at home → debt share can leap.
- Longer maturity → slower pass-through, giving time.

**Refuted**

- "Only deficits change debt." Rates, growth, currency moves and assumed liabilities do too.
- "Cheap borrowing stays cheap." It depends on maturity, rate type and currency.
- "Every spike is panic." Some reflect real inability to pay.

**Sources checked**

- [European Commission: banking inquiry written statements](https://commission.europa.eu/document/download/0730a020-6ac3-4bd3-a466-fde2714908fe_en?filename=written_statements_en.pdf)
- [Central Bank of Ireland: special bank interventions](https://www.centralbank.ie/docs/default-source/publications/quarterly-bulletins/quarterly-bulletin-signed-articles/treatment-of-special-bank-interventions.pdf?sfvrsn=6)
- [Whelan: Ireland's Economic Crisis](https://www.karlwhelan.com/Papers/Whelan-IrelandPaper-June2013.pdf)
- [CNN: July 2012 yield moves](https://www.cnn.com/2012/07/26/business/ecb-bond-buying/index.html)
- [Intereconomics: Argentina's experience](https://www.intereconomics.eu/contents/year/2016/number/4/article/can-argentinas-experience-help-predict-the-effects-of-a-potential-grexit.html)
- [IMF: contingent liabilities dataset](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/The-Fiscal-Costs-of-Contingent-Liabilities-A-New-Dataset-43685)

## Stress-Test a Sovereign Budget, Unaided

## Stress-Test a Sovereign Budget, Unaided

### Advance Organizer

Ireland's government debt was roughly a quarter of GDP in 2007. By 2012 it was well over 100%. Growth collapsed, tax revenue fell, and the government took on large bank losses. A forecast that extended the calm years would have missed all of this.

**Goal.** Given an unfamiliar budget, you will build a small debt table yourself, push it with bad news, and say what would break it.

**Use this procedure when** someone claims that a budget or debt plan is "sustainable", meaning it can carry on without the debt getting out of hand.

**What you already have:**

- **The debt equation:** last year's debt ratio grows with interest, shrinks with GDP growth, and is then changed by the budget.
- **Spirals and surprises:** interest rates can feed on fear, and debts can appear from outside the deficit.
- **Budget politics:** a planned budget is a political promise, and it may not be kept.

**Two new ideas:**

- A **scenario projection** runs the same equation several times with different assumed futures. The **baseline** is the official or most likely future. A **shock** is a specific piece of bad news.
- A **fragility-aware verdict** judges both where debt is heading and how easily that answer could flip.

> [!question] Entry Prediction  
> Meridia's debt is 80% of GDP. The average interest rate on it is 4%, and nominal GDP (measured in today's money, including inflation) grows 5% a year. The government spends 0.5% of GDP more than it collects, before interest.
>
> The forecast shows debt falling, so the finance minister calls it sustainable. **How far below 5% must growth fall for debt to rise instead: about 3 points, 1 point, or less than half a point?**

> [!check]- Answer & Why  
> **Less than half a point.** At about 4.65% growth, debt stops falling. The baseline shows the *direction* under one set of assumptions. It does not show the *margin of safety*. You have to calculate that separately.

### Conceptual Why

The equation, with everything measured as a percentage of GDP, is:

$$
d_t = d_{t-1}\times\frac{1+r_t}{1+g_t} - p_t + j_t
$$

| Symbol | Meaning | Watch out for |
| --- | --- | --- |
| $d_t$ | Debt ratio at the end of year $t$ | $d_{t-1}$ is last year's |
| $r_t$ | **Average** interest rate on all the debt | Not just the rate on new loans |
| $g_t$ | GDP growth rate | Nominal if $r$ is nominal |
| $p_t$ | Primary balance (revenue minus non-interest spending) | Surplus is positive, deficit is negative |
| $j_t$ | Debt jump outside the deficit | Bank rescue, called guarantee, currency loss |

Each step of the procedure answers a different question.

```mermaid
flowchart TD
    A[Collect starting debt, r, g, p and hidden risks] --> B[Run the baseline]
    B --> C[Change one input at a time]
    C --> D[Combine shocks that can arrive together]
    D --> E[Find the breakeven values]
    E --> F[Judge how plausible a breach is]
    F --> G[Verdict: path, breaking point, warning signs]
```

- **Baseline:** where does the plan say debt goes?
- **One shock at a time:** which input matters most?
- **Combined shock:** what if the bad news arrives together? A slump can weaken growth and the budget at once, and worried lenders can then raise rates.
- **Breakeven:** how large an error flips the answer?
- **Plausibility:** is an error that large believable?

A **breakeven value** is the value of one input at which debt stays exactly flat, holding the others fixed. You find it by setting $d_t = d_{t-1}$ and solving for that input.

### Worked Example: Meridia, Three Years

**Step 1: Set up the spreadsheet.** Put the year in column A, then $r$, $g$, $p$, $j$ and debt in columns B to F. Row 2 is the starting year, with `F2` = 80. In `F3` type:

`=F2*(1+B3)/(1+C3)-D3+E3`

Copy it down to row 5. *Why:* each row starts from the row above, so a bad year carries into every later year. Enter rates as percentages (4%), and enter debt, $p$ and $j$ as plain points of GDP (80, -0.5, 0).

**Step 2: Run the baseline.** For year 1:

$$
80\times\frac{1.04}{1.05}-(-0.5)=79.74
$$

*Why:* this reproduces the official claim before you challenge it. If you cannot reproduce it, something is being assumed that you have not been told.

**Step 3: Shock one input at a time.** Make one copy of the table per scenario.

- **Interest:** new borrowing costs 3 points more, and a third of the debt is replaced each year. The *average* rate therefore climbs gradually: 5%, 6%, 7%.
- **Growth:** $g$ is 2% instead of 5%.
- **Budget:** $p$ is -2.5 instead of -0.5.
- **Bank rescue:** $j$ is 10 in year 2.

*Why one at a time:* you can see which input does the damage. *Why phase in the rate:* old loans keep their old rate until they are repaid.

**Step 4: Combine.** Apply the interest, growth and budget shocks together.

| Scenario | Year 0 | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- | --- |
| Baseline | 80 | 79.74 | 79.48 | 79.22 |
| Interest | 80 | 80.50 | 81.77 | 83.82 |
| Growth | 80 | 82.07 | 84.18 | 86.33 |
| Budget | 80 | 81.74 | 83.46 | 85.17 |
| Bank rescue | 80 | 79.74 | 89.48 | 89.13 |
| Combined | 80 | 84.85 | 90.68 | 97.63 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 290" role="img" aria-label="Meridia debt paths under six scenarios" style="max-width:100%;height:auto">  
<title>Meridia scenario paths (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="11">  
<text x="10" y="14">Debt, % of GDP (axis starts at 75) (svg_diagram)</text>  
<text x="40" y="254">75</text><text x="40" y="208">80</text><text x="40" y="162">85</text><text x="40" y="116">90</text><text x="40" y="70">95</text>  
<text x="60" y="270">Year 0</text><text x="175" y="270">Year 1</text><text x="295" y="270">Year 2</text><text x="415" y="270">Year 3</text>  
<text x="440" y="45">Combined 97.6</text><text x="440" y="122">Bank rescue 89.1</text><text x="440" y="145">Growth 86.3</text><text x="440" y="160">Budget 85.2</text><text x="440" y="175">Interest 83.8</text><text x="440" y="215">Baseline 79.2</text>  
</g>  
<path d="M60 250H430M60 250V25" stroke="currentColor" stroke-width="1" fill="none" />  
<path d="M60 204H430" stroke="currentColor" stroke-width="0.5" stroke-dasharray="2 4" fill="none" />  
<g fill="none" stroke-width="2.5">  
<polyline points="70,204 190,206 310,209 430,211" stroke="`#2a9d5c`" />  
<polyline points="70,204 190,199 310,188 430,169" stroke="`#3b82c4`" stroke-dasharray="7 3" />  
<polyline points="70,204 190,185 310,166 430,146" stroke="`#d98c1f`" />  
<polyline points="70,204 190,188 310,172 430,156" stroke="`#8b5fbf`" stroke-dasharray="3 3" />  
<polyline points="70,204 190,206 310,117 430,120" stroke="`#888888`" stroke-dasharray="10 3 2 3" />  
<polyline points="70,204 190,159 310,106 430,42" stroke="`#d04545`" />  
</g>  
</svg>

The combined path ends 18.41 points above the baseline. The interest, growth and budget gaps added separately give only 17.66. The shocks **compound**: a weaker budget adds debt, and that extra debt then meets a higher $r$ and a lower $g$.

**Step 5: Find the breakevens** for year 1, one input at a time.

| Input | Baseline | Debt is flat at | Room for error |
| --- | --- | --- | --- |
| Average rate $r$ | 4% | 4.34% | 0.34 points |
| Growth $g$ | 5% | 4.65% | 0.35 points |
| Primary balance $p$ | -0.5 | -0.76 | 0.26 points of GDP |

The budget breakeven is the familiar debt-stabilising balance:

$$
p^*=\frac{r-g}{1+g}\,d=\frac{0.04-0.05}{1.05}\times 80=-0.76
$$

*Why:* a breakeven does not depend on which shock sizes you happened to choose.

**Step 6: Judge plausibility.** Ask what you learned from budget politics. Has this government met past budget targets? Is spending parked off the books? Does an independent watchdog check the growth forecast? Deficit bias and status-quo defaults make a promised $p$ easier to announce than to deliver.

Then check what the ratio table hides. With a third of Meridia's debt falling due yearly, its rollover need (old debt to replace plus the new deficit) is about 30% of GDP. A lending freeze could cause a liquidity crisis even while the baseline ratio is falling.

**Step 7: Write the verdict.** Use these three labels. They are teaching categories, not official thresholds.

| Verdict | Test |
| --- | --- |
| **Robust** | Debt stays manageable under each plausible shock, including combined ones |
| **Fragile** | Baseline is manageable, but a plausible shock causes a sustained rise or a large jump |
| **Unsustainable as planned** | Baseline itself keeps rising with no believable stopping point |

> **Meridia is fragile.** The baseline falls by only about a quarter of a point a year. It reverses if the average rate exceeds 4.34%, growth drops below 4.65%, or the primary deficit exceeds 0.76% of GDP. A combined shock takes debt near 98% in three years. I would watch the rate on new borrowing, actual growth, budget results against plan, and bank health. My call would improve if the government reliably ran a balance well above breakeven and lengthened its loans.

### Faded Example: Sorrel

Sorrel's debt is 60% of GDP, and 40% of it is owed in US dollars. Baseline: $r=7\%$, $g=8\%$, $p=0$.

> [!question] Fill in the blanks
>
| Scenario | Year 1 | Year 2 |
| --- | --- | --- |
| Baseline | 59.44 | 58.89 |
| Growth ($g=4\%$) | 61.73 | 63.51 |
| Interest ($r=9\%$, then $11\%$) | **A** | **B** |
| Currency (dollar costs 30% more in local money, year 1) | **C** | **D** |
| Combined (all three shocks) | **E** | **F** |
>
> **G:** What is the breakeven average rate in year 1 of the baseline?
>
> **H:** Give a verdict, including what breaks the path.

> [!check]- Answer & Why  
> **A = 60.56, B = 62.24.** Each year uses that year's rate and the previous year's debt.
>
> **C = 66.64, D = 66.03.** Dollar debt is $0.4\times60=24$ points. It becomes 30% larger in local money, so $j=7.2$. The ratio falls again in year 2 but stays far above the baseline. Check the *level* as well as the *direction*.
>
> **E = 70.08, F = 74.80.** Year 1 is $60\times1.09/1.04+7.2$. Year 2 is $70.08\times1.11/1.04$.
>
> **G = 8%.** With $p=0$ and $j=0$, debt is flat when $r=g$. The room for error is 1 point.
>
> **H: Fragile.** The baseline declines gently. A currency fall adds a large jump, slow growth produces a rise, and the combination adds about 15 points in two years. Watch the exchange rate, dollar repayments due, dollar earnings and reserves, and borrowing costs. The verdict would improve with more debt in local currency.

### Boundary Conditions and Failure Modes

| The table breaks when... | Why | What to do |
| --- | --- | --- |
| Rates depend on the debt itself | A fixed $r$ misses the self-fulfilling spiral | Link $r$ to last year's debt |
| Inputs move together | The sheet changes only what you type | Build combined scenarios deliberately |
| Debt is hidden or off-budget | The starting figure or $j$ is too small | List guarantees, state firms, banks, pensions |
| Cash runs short | A ratio does not show repayment dates | Check rollover need, currency and creditors |
| Real and nominal figures are mixed | $r$ and $g$ are no longer comparable | Put both on the same basis |

For the first problem, one illustrative formula for `B3` is `=4%+0.05%*MAX(0,F2-80)`. It adds 0.05 percentage points of interest for each point of debt above 80. The 0.05 is an assumption for testing, not an established constant.

Two further limits matter:

- Your scenarios are **not probabilities**. A combined path shows what could happen under stated assumptions, not how likely it is.
- "$r<g$" does not by itself mean safe. A large enough primary deficit still raises debt. Debt may eventually level off, but possibly far above anything lenders would finance.

### Exit Check (Unassisted Problem and Transfer)

> [!question] Exit 1: Dravia  
> Debt is 100% of GDP. The government forecasts $r=2\%$, $g=4\%$ and $p=-2$, and says that because $r<g$, debt is safe.
>
> Using a two-year table, test (a) the baseline, (b) $r$ rising to 3% then 4%, (c) $g=2\%$, and (d) both shocks together. Write the formula you would use, find the baseline breakeven $p$, and give a verdict.

> [!check]- Answer & Why  
> Formula, using the same layout: `=F2*(1+B3)/(1+C3)-D3+E3`
>
| Scenario | Year 1 | Year 2 |
| --- | --- | --- |
| Baseline | 100.08 | 100.15 |
| Interest | 101.04 | 103.04 |
| Growth | 102.00 | 104.00 |
| Combined | 102.98 | 107.00 |
>
> Breakeven: $p^*=(0.02-0.04)/1.04\times100=-1.92$. The planned -2 is slightly weaker, so debt **rises** a little even with $r<g$.
>
> The baseline rise does stop. At $d=104$, $p^*=-2$, so debt levels off there if the assumptions hold forever.
>
> **Verdict: fragile.** Either single shock removes the gap between $g$ and $r$ by year 2 or earlier. Debt then keeps rising while the deficit continues. In the combined case, $r$ ends above $g$ and the rise speeds up. The plan depends on growth staying above the interest rate. Watch that gap and the primary balance.

> [!question] Exit 2: Transfer to a city  
> A city cannot print money. Its debt is 150% of annual revenue, $r=5\%$, revenue grows 3%, and its primary surplus is 4% of revenue. It has also guaranteed a pension fund.
>
> A major employer may leave. In that case revenue shrinks 2%, the surplus falls to 1, and a pension shortfall of 30 points may land on the city. All ratios are measured against revenue. What is your one-year verdict?

> [!check]- Answer & Why
>
| Scenario | Debt after one year |
| --- | --- |
| Baseline | $150\times1.05/1.03-4=148.91$ |
| Employer leaves | $150\times1.05/0.98-1=159.71$ |
| Employer leaves and pension is called | $159.71+30=189.71$ |
>
> **Fragile.** The baseline breakeven surplus is about 2.91, so the planned 4 looks comfortable. That comfort depends on a tax base that one employer can damage.
>
> Revenue replaces GDP as the base because it is what the city can draw on. Residents and firms can also move away. Raising tax rates could then shrink the base further, giving the shrinking tax-base spiral. Detroit, which filed for bankruptcy in 2013, is a well-known case of a city whose base had been shrinking for decades.

### Retention Anchors

**Decision triggers**

- "Debt is forecast to fall" → ask **by how much, and what reverses it?**
- "$r$ is below $g$" → compare $p$ with $p^*$ and test whether the gap can close.
- "The government guarantees it" → add a $j$ scenario.
- "Borrowed in foreign currency" → shock the exchange rate.

**Invariants**

- Each year starts from the previous year's debt.
- $r$ is the average rate, and it must be on the same real or nominal basis as $g$.
- A verdict names the path, the breaking point, its plausibility and the warning signs.

**Error traps**

- **One baseline settles sustainability.** It settles only what follows from one set of assumptions.
- Testing shocks only one at a time.
- Looking at direction and ignoring a jump in level.
- Treating a falling ratio as proof that repayments can be financed this year.

## Chapter 5 Synthesis: Debt Crises and Debt Dynamics

**The chapter in one line:** find out *where the debt ratio is heading*, then whether the government *can get the cash on time*.

The main equation, with all values written as shares of GDP:

$$
d_t = \frac{1+r}{1+g}\,d_{t-1} - pb_t + j_t
$$

- $d$ is the debt ratio (debt ÷ GDP).
- $r$ is the average interest rate and $g$ is GDP growth, **both nominal or both real**.
- $pb$ is the primary balance, which is the budget balance before interest. A surplus is positive and a deficit is negative.
- $j$ is a debt jump outside the ordinary budget forecast, such as a called guarantee or a currency move.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Average interest rate r"] --> D["Debt ratio path"]
    G["Growth g"] --> D
    PB["Primary balance pb"] --> D
    J["Jumps j: guarantees, currency moves"] --> D

    E["Residents and firms leave"] --> B["Tax base shrinks"]
    B --> G
    B --> PB

    D --> F["Lender doubt"]
    F --> Y["Higher market yield"]
    Y -->|"as debt rolls over"| R

    M["Debt due soon"] --> N["Rollover need"]
    R --> N
    PB --> N
    C["Spare cash"] --> N

    N --> T{"Can it be financed?"}
    F --> T
    K["Currency of debt and creditor base"] --> F
    K --> T

    T -->|"yes"| O["Payments made, time gained"]
    T -->|"no"| X["Rescue, missed payment or default"]
```

Read it as two connected questions. The top half asks **where debt is heading**. The bottom half asks **whether today's bills can be paid**.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Liquidity** vs **solvency** | Can it pay what is due now? | Can future surpluses cover what it owes? | Calling a government safe because it is solvent on paper, while it lacks cash today |
| **Debt amount** vs **debt ratio** | How much money is owed? | How heavy is that debt compared with the economy? | "Debt rose, so the burden rose" |
| **Primary balance** vs **overall balance** | Does the budget cover non-interest spending? | Does it cover everything, interest included? | Using the overall balance in the equation and counting interest twice |
| **Market yield** vs **average rate** | What does new borrowing cost today? | What is the whole debt stock costing? | Applying today's yield to all the old fixed-rate debt at once |
| **Own-currency** vs **foreign-currency debt** | Can the home monetary system create the money owed? | Must the money be earned or borrowed from elsewhere? | Thinking own-currency debt is completely safe |
| **Deficit** vs **contingent liability** | What does the ordinary budget add to debt? | What bill could arrive if an event happens? | Ignoring guarantees until they are called |
| **Fear-driven spiral** vs **real inability to pay** | Would the government cope at normal interest rates? | Does it fail even at normal interest rates? | Calling every yield spike "panic" |
| **Falling ratio** vs **financeable year** | Where is the burden heading? | Is there enough cash for this year's payments? | Treating a good long-run path as protection from a cash gap |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The overnight jump  
> A country has debt of 60% of GDP. Half is owed in foreign money. The interest rate and growth rate are both 5% nominal, and the primary balance is zero.
>
> The price of foreign money, measured in local money, suddenly rises by 25%. Local-money GDP is unchanged at that moment.
>
> What is the new debt ratio? Did a deficit cause the change? What happens to the ratio next year if nothing else changes?

> [!check]- Answer & Why
>
> - The foreign-money debt rises from 30% to 30 × 1.25 = **37.5%** of GDP.
> - Total debt becomes 30 + 37.5 = **67.5%**.
> - **No deficit caused it.** This is a jump, $j = +7.5$ points.
> - Next year the ratio **stays at 67.5%**, because $r = g$ and $pb = 0$.
>
> **Why it matters:** a stable ratio does not undo an earlier jump. The government is now carrying a heavier burden, and its foreign-money payments are larger in local money.

> [!question] Problem 2: "We have a surplus, and we can raise taxes"  
> A city has 120 of debt due and 30 of interest this year. It expects a primary surplus of 20 and has 40 in spare cash. Lenders will provide only 50.
>
> To close the gap, the mayor wants to raise a tax rate from 10% to 12%. The tax base is now 2,000. With the higher rate, people and firms are expected to leave, and the base would fall to 1,600 this year.
>
> What is the cash gap before the tax change? Does the change help?

> [!check]- Answer & Why  
> **Before the change**
>
> - Rollover need = 120 + 30 − 20 − 40 = **90**.
> - Cash gap = 90 − 50 = **40**.
>
> **After the change**
>
> - Old revenue = 10% × 2,000 = 200.
> - New revenue = 12% × 1,600 = **192**.
> - The surplus falls from 20 to 12, so the need rises to 98 and the gap to **48**.
>
> **Why it matters:** a surplus did not remove the cash problem, and a higher rate did not bring more money. These figures show a liquidity problem. They are not enough to judge solvency, which depends on future surpluses.

> [!question] Problem 3: The promise comes due  
> A government has debt of 40% of GDP. Both $r$ and $g$ are 3%, and $pb = 0$. A bank guarantee is then called, adding debt worth 30% of GDP.
>
> Lenders now charge 7% on new borrowing. One quarter of the debt is refinanced each year.
>
> Find the debt-stabilising primary balance, $pb^*$, (a) when the average rate reflects the first quarter refinanced, and (b) when all the debt has been refinanced at 7%. Hold debt at 70% and growth at 3% for this comparison.

> [!check]- Answer & Why  
> Debt jumps from 40% to **70%**.
>
> **(a) First round**
>
> - Average $r$ = (0.75 × 3%) + (0.25 × 7%) = **4%**.
> - $pb^* = \frac{0.04-0.03}{1.03} \times 70 \approx$ **0.7% of GDP**.
>
> **(b) After full refinancing**
>
> - $pb^* = \frac{0.07-0.03}{1.03} \times 70 \approx$ **2.7% of GDP**.
>
> **Why it matters:** the guarantee raises the debt at once, while higher rates reach the budget gradually. Longer maturity buys time, but the required surplus keeps rising if the 7% rate lasts.

> [!question] Problem 4: The reassuring speech  
> A finance minister says: "Interest is 10% and real growth is only 3%, so debt is exploding. Still, any primary surplus will bring the ratio down."
>
> Debt is 80% of GDP, the 10% interest rate is nominal, inflation is 6% and the primary surplus is 0.5% of GDP. Check both claims for one year.

> [!check]- Answer & Why  
> First put growth on a nominal basis: $g = 1.03 \times 1.06 - 1 \approx$ **9.18%**.
>
> $$
> d_t = \frac{1.10}{1.0918} \times 80 - 0.5 \approx 80.1
> $$
>
> - **"Exploding" is overstated.** The ratio rises only from 80% to about 80.1% this year. Comparing 10% with 3% mixes nominal and real values.
> - **"Any surplus will bring it down" is false.** The surplus of 0.5% is smaller than the roughly 0.6% needed to hold the ratio steady.

### Novel Transfer Challenge

> [!question] The storm and the port  
> An island government uses another country's currency and cannot create it.
>
> **Today:** GDP is 1,000 and debt is 500. The government has also guaranteed 150 of a port company's debt.
>
> **Then a major storm hits.** Over the next year:
>
> - GDP falls 10%, and many workers move away.
> - Interest on the government's debt is 20.
> - The government runs a primary deficit of 30.
> - The port company fails, and the government takes on its 150 of debt. None of it is due this year.
> - The government must repay 100 of its own debt. It has 30 in spare cash.
> - Lenders will provide only 60, at 9%.
>
> 1. What is the debt ratio at the end of the year? How much of the rise comes from each cause?
> 2. Is there a cash gap?
> 3. If the average rate eventually reaches 9% and growth recovers to only 2% (both nominal), what primary balance would hold the new ratio steady?
> 4. Give a short verdict. Would a large tax rise solve the problem?

> [!check]- Answer & Why  
> **1. Debt ratio**
>
> Debt = 500 + 20 + 30 + 150 = **700**. GDP = **900**. The ratio rises from 50% to about **77.8%**.
>
| Cause | Change in ratio (percentage points) |
| --- | --- |
| Interest and the fall in GDP | +7.8 |
| Primary deficit (30 ÷ 900) | +3.3 |
| Port guarantee (150 ÷ 900) | +16.7 |
| **Total** | **+27.8** |
>
> **2. Cash gap**
>
> Rollover need = 100 + 20 − (−30) − 30 = **120**. Lenders provide 60, so the gap is **60**.
>
> **3. Stabilising balance**
>
> $$
> pb^* = \frac{0.09-0.02}{1.02} \times 77.8 \approx 5.3\%\text{ of GDP}
> $$
>
> The current balance is −30 ÷ 900 ≈ −3.3%. Closing the gap would take an improvement of about **8.6 percentage points of GDP**.
>
> **4. Verdict**
>
> - **Immediate risk:** the government cannot make all its planned payments without more money, spending cuts, new revenue or changed debt terms. It cannot create the currency it owes.
> - **Longer-run risk:** under the stress assumptions, the ratio keeps rising unless the budget improves sharply, growth is stronger or borrowing costs fall.
> - **Tax rise:** it might help, but it cannot be assumed to work. Higher rates could push more people to leave and shrink the base further.
> - **What could change the verdict:** aid, a rescue loan on easier terms, longer repayment dates or a strong recovery.
> - **Warning signs to watch:** emigration, tax receipts, new borrowing rates, cash on hand, upcoming repayment dates and other guarantees.
>
> This result depends on the assumed figures. It shows serious stress, but does not by itself prove that default will happen.

**Final recall:** *How much, in what money, to whom, by when, and what could make it jump?*


# Austerity, Default, and Who Bears Adjustment

## Two Consolidations: Canada and Greece

## Two Consolidations: Canada and Greece

### Advance Organizer

You can already project a debt ratio from interest, growth and the primary balance. This chapter asks what happens when a government **acts** to change that path, and who carries the cost.

The first new idea is **fiscal consolidation**: a deliberate set of tax rises, spending cuts or both, meant to improve the primary balance (revenue minus non-interest spending). "Austerity" is the everyday name for it.

The problem this unit solves is that two governments can both consolidate and see their debt ratios move in opposite directions. You need to be able to say why.

**Refresher.** The debt law of motion links this year's debt ratio to last year's, the interest rate, GDP growth and the primary balance. "Compared to what?" means a policy's effect is the gap between what happened and what would have happened without it.

> [!question] Entry Prediction  
> In 2009 Greece's government debt was about 127% of GDP. Over the next four years it raised taxes and cut spending heavily. In 2012 private lenders also agreed to cancel a large slice of what they were owed.
>
> By the end of 2013, was the debt ratio **much lower**, **about the same** or **much higher**? Commit to an answer, with one reason.

> [!check]- Answer & Why  
> **Much higher:** about 178% of GDP in 2013, up from 127% in 2009.  
> [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)  
> If you said "lower", you probably tracked only the top of the ratio (debt) and the direct effect of the cuts. The bottom of the ratio, GDP, was shrinking at the same time. The rest of this unit separates these moving parts.

---

### Intuition to Formalism

#### Concrete: two invented countries

Northland and Southland each start with debt of 100% of GDP and a primary balance of −3% of GDP. Each passes the same package, designed to turn that into a **surplus of +2%**.

- **Northland's** neighbours are booming and buy more of its exports. Its GDP (in money terms) grows 5%, and it pays 5% interest.
- **Southland's** neighbours are in a slump and lenders are nervous. Its GDP shrinks 6%, and it pays 6% interest. Because incomes fall, tax receipts drop and support spending rises, so its primary balance ends at **−1%**, not the planned +2%.

These names give the other two new ideas:

- **External tailwinds and headwinds** are forces outside the budget package that help or hurt while it takes effect. The main ones here are foreign demand for your exports, the cost of borrowing and the exchange rate.
- **Recession feedback** is the route by which consolidation shrinks the economy, and that shrinkage then works against the budget and the debt ratio.

#### Representational: the causal map

```mermaid
flowchart LR
    C["Consolidation: tax rises, spending cuts"] -->|"direct: improves"| P["Primary balance"]
    C -->|"weakens demand"| Y["GDP"]
    Y -->|"if GDP falls: less tax, more support"| P
    P -->|"surplus lowers, deficit raises"| D["Debt / GDP"]
    Y -->|"smaller GDP raises ratio"| D
    X["Export demand and currency"] -->|"tailwind or headwind"| Y
    R["Borrowing costs"] -->|"higher cost raises"| D
    R -->|"affects demand"| Y
    W["Debt write-down"] -->|"removes debt directly"| D
```

The package pushes the ratio **down** through the direct arrow and **up** through the GDP arrows. The outcome depends on the sizes of both and on the outside forces.

#### Abstract: the rule

$$
d_t = d_{t-1}\times\frac{1+r_t}{1+g_t} - p_t + j_t
$$

| Symbol | Meaning | What can move it |
| --- | --- | --- |
| $d_t$ | debt ÷ GDP this year | the result |
| $r_t$ | interest rate on the debt | lenders, central bank |
| $g_t$ | GDP growth in money terms | slump or boom, exports, prices |
| $p_t$ | primary surplus ÷ GDP (negative means deficit) | the package **and** the economy |
| $j_t$ | debt jumps outside the deficit | bank rescues (+), write-downs (−) |

**The invariant:** consolidation is judged by what it does to $p$, $g$ and $r$ *together*, compared with a no-consolidation path. A write-down sits in $j$. It is not a budget cut.

#### Worked example: Northland and Southland

**Step 1, Northland.** Use $d_{t-1}=100$, $r=0.05$, $g=0.05$, $p=2$ and $j=0$.

$$
d_t = 100 \times \frac{1.05}{1.05} - 2 = 98
$$

*Why it falls:* growth exactly offsets interest, so the whole surplus reduces the ratio.

**Step 2, Southland.** Use $r=0.06$, $g=-0.06$ and $p=-1$.

$$
d_t = 100 \times \frac{1.06}{0.94} + 1 \approx 113.8
$$

*Why it rises:* interest enlarges the top while the slump shrinks the bottom, adding about 12.8 points. The remaining deficit adds 1 more.

**Step 3, compare with no package.** Suppose that without it Southland's GDP would have shrunk only 1%, with a deficit of 3% and the same interest rate:

$$
100 \times \frac{1.06}{0.99} + 3 \approx 110.1
$$

*Why this matters:* under these assumed numbers, the package left the ratio higher than doing nothing. That verdict depends on the no-package path being possible. If no one would lend Southland the money for a 3% deficit, that path does not exist.

> [!question] Faded example  
> Eastland has $d_{t-1}=80$, $r=4\%$ and $g=-2\%$. It planned a surplus, but the slump left a **deficit** of 2% of GDP. Lenders then cancelled debt worth 10% of GDP.
>
> 1. Find $d_t$.
> 2. Find $d_t$ without the cancellation.
> 3. Did the falling ratio show that the budget package worked?

> [!check]- Answer & Why
>
> 1. $80 \times \frac{1.04}{0.98} + 2 - 10 \approx 76.9$
> 2. $80 \times \frac{1.04}{0.98} + 2 \approx 86.9$
> 3. **No.** The ratio fell from 80 to 76.9 only because of the $j$ term. Without it, the ratio rose by about 7 points. Crediting the budget for a write-down mixes up two different actions. To judge the package itself, you would still need the no-package path.

---

### First-Principles Mechanism & Misconceptions

#### Why consolidation can fight itself

A government's spending is someone's income, and a tax rise reduces what someone has left. When the government consolidates, demand for goods and labour can fall. That produces two effects:

1. **The budget effect:** a smaller tax base brings in less revenue, and more people need support. The primary balance improves by less than the package's face value.
2. **The ratio effect:** GDP is the bottom of debt ÷ GDP. If it shrinks, the ratio rises even with no new borrowing.

Tailwinds work against this. Foreign buyers can replace some of the lost domestic demand. Lower interest rates reduce $r$ and encourage private spending. A **depreciation** (a fall in the currency's price) makes your exports cheaper to foreigners.

#### Boundary conditions

- **Not every slump is recession feedback.** A banking crisis or a collapse in lending can shrink GDP with no budget cut at all.
- **Your own currency is no guarantee.** A cheaper currency helps only if foreigners can and will buy more. If your debt is in foreign currency, depreciation also raises the debt.
- **The next question is size.** How far GDP moves for a given cut is the subject of the next unit. Here, GDP paths are either observed or assumed.

> [!question] Misconception 1: "Austerity always shrinks debt-to-GDP"  
> The argument runs: less borrowing means less debt, so the ratio must fall. **Predict** which link breaks.

> [!check]- Answer & Why  
> **Refute:** Greece's ratio rose sharply during a very large consolidation.
>
> **Why the argument tempts:** it is right about the direct effect. A smaller deficit does mean less new borrowing than otherwise.
>
> **Repair:** slower growth of debt is not the same as a falling *ratio*. If GDP shrinks, the bottom falls. A deficit that is smaller but still positive also keeps adding to the top.

> [!question] Misconception 2: "Austerity can never bring the ratio down"  
> Someone who has studied Greece concludes that cuts always backfire. **Predict** what kind of case would refute this.

> [!check]- Answer & Why  
> **Refute:** Canada consolidated in the mid-1990s and its ratio fell.
>
> **Why the claim tempts:** recession feedback is real, and Greece is a vivid example.
>
> **Repair:** feedback is one force among several. Where growth holds up and borrowing costs fall, the direct improvement in the primary balance can lower the ratio. One Greece cannot establish "never", just as one Canada cannot establish "always".

---

### Contrasting Cases

#### Canada in the 1990s

Canada's federal government launched a large consolidation in its 1995 budget. The budget moved into surplus in fiscal year 1998, and the federal debt ratio fell from a peak of 66.8% to 53.7%. The outside conditions were helpful: [imf](https://www.imf.org/external/pubs/ft/fandd/2011/09/Jonas.htm)[fraserinstitute](https://www.fraserinstitute.org/sites/default/files/budget-that-changed-canada.pdf)

- **Exports and currency:** the IMF (International Monetary Fund) reports that, alongside a much weaker currency after adjusting for price differences, exports contributed over 3 percentage points to average GDP growth in 1993–2000. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781616353896/chap03.xml)
- **Borrowing costs:** Canada's central bank cut its policy interest rate in 1996–97 to well below the US level. It reports that lower market rates and a lower dollar softened the drag from the budget. [bankofcanada](https://www.bankofcanada.ca/2000/03/conduct-monetary-policy-live-next-door/)

How much credit belongs to these tailwinds is disputed. One commentator argues against the tailwind story, noting that the currency's slide began well before the 1995 budget. [finance.yahoo.com](https://ca.finance.yahoo.com/news/matthew-lau-comedic-policy-relief-100019583.html)

#### Greece in the 2010s

- **Borrowing costs:** Greece lost the ability to borrow from private markets in the first half of 2010 and relied on official rescue loans. [imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)
- **Currency:** it used the euro, so it had no national currency to depreciate and no interest rate of its own to cut.
- **Exports:** they stayed weak. By 2015 they had not passed their 2008 peak, and the IMF points to delayed reforms and weak euro-area demand, among other causes. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)
- **Slump:** real GDP fell 9.1% in 2011, 7.3% in 2012 and 3.2% in 2013. The IMF attributes the early downturn to several forces together: private money fleeing, lost confidence, the consolidation and shrinking credit. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

#### How much did the slump eat?

One measure of policy effort strips out the estimated effect of the boom or slump from the primary balance. On that measure, Greece's balance improved by 17.3 percentage points of GDP over 2010–13. The actual primary balance went from −10.5% in 2009 to +0.4% in 2013, about 11 points. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)[imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)

[Inference] The gap of roughly 6 points suggests how much the weak economy offset the effort. It is rough, because the figures come from different data releases, and the slump had causes besides the cuts.

#### Keep the write-down separate

In March 2012 Greece **restructured** its debt, meaning it changed the terms of what it owed, a negotiated form of default. It gave €106 billion of relief from private lenders. Yet total debt fell only from €356 billion at the end of 2011 to €305 billion at the end of 2012, partly because Greece had to borrow to cover the losses this caused its own banks. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

Rearrange the rule to see what the primary balance does **not** explain:

$$
\underbrace{\left[d_{t-1}\left(\tfrac{1+r}{1+g}-1\right)+j_t\right]}_{\text{interest, growth and jumps}} = d_t - d_{t-1} + p_t
$$

| Year | Debt ratio | Primary balance | Interest, growth and jumps |
| --- | --- | --- | --- |
| 2011 | 172.1 | −3.0 | not calculated here |
| 2012 | 159.6 | −1.4 | $-12.5 + (-1.4) = -13.9$ |
| 2013 | 177.9 | +0.4 | $18.3 + 0.4 = +18.7$ |

These debt and primary balance figures are from the IMF's 2017 review. In 2012 the write-down helped pull the ratio down. In 2013 the ratio jumped despite a small primary surplus. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

#### Side by side

| Question | Canada, 1990s | Greece, 2010s | Non-example |
| --- | --- | --- | --- |
| Deliberate package? | Yes | Yes | **No:** a boom lifts tax receipts with no change in law |
| Export demand | Strong tailwind | Weak | May be strong |
| Borrowing costs | Fell | Market access lost | Not the test |
| Currency | Own, depreciated | Shared euro | Not the test |
| Economy | Kept growing overall | Deep slump | Boom |
| Debt write-down | None | 2012 | None |
| Debt ratio | Fell | Rose overall | May fall, but consolidation gets no credit |

The two ratios are measured differently (Canada's figure is federal government only). Compare their **directions**, not their levels.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name the two routes by which recession feedback works against a consolidation.

> [!check]- Answer & Why  
> (1) A weaker economy lowers tax receipts and raises support spending, so the **primary balance** improves less than planned. (2) A smaller **GDP** shrinks the bottom of the ratio.
>
> The first affects $p$ and the second affects $g$. Keeping them apart stops you from counting only the budget damage.

> [!question] 2. Discrimination  
> Label each as consolidation, tailwind or headwind, debt restructuring, or none of these.
>
> - (a) Parliament raises sales tax and trims pensions.
> - (b) The main trading partner falls into recession.
> - (c) Lenders agree to accept repayment of only half.
> - (d) The government borrows to rescue a failing bank.

> [!check]- Answer & Why
>
> - (a) **Consolidation:** a deliberate change to taxes and spending.
> - (b) **Headwind:** an outside force that cuts export demand.
> - (c) **Debt restructuring:** it changes what is owed, through $j$.
> - (d) **None of these:** it is a debt jump ($j>0$), often from a contingent liability coming due.

> [!question] 3. Novel transfer  
> Meridia has its own floating currency. Debt is 90% of GDP, the interest rate is 7% and GDP in money terms is expected to shrink 1%. Its package targets a 2% surplus, but the slump will remove 2 points. Its main export customer is entering recession.
>
> A minister says: "We have our own currency, so we will repeat Canada." Calculate next year's ratio and judge the claim.

> [!check]- Answer & Why  
> The actual primary balance is $2-2=0$.
>
> $$
> d_t = 90 \times \frac{1.07}{0.99} \approx 97.3
> $$
>
> The ratio **rises** about 7 points. The claim fails because a currency is only one condition. A cheaper currency has less to work with when the main customer is cutting purchases, and nothing here shows that borrowing costs will fall. You should also ask what currency the debt is in.

> [!question] 4. Spiral link: compared to what?  
> A commentator says: "Greece's ratio rose from 127% to 178%, so the cuts caused all 51 points." What is wrong, and what would you need instead?

> [!check]- Answer & Why  
> The claim compares **before with after**, not **with cuts against without cuts**. The 51 points also mix interest, a shrinking GDP from several causes, continued deficits, bank-related borrowing and a write-down that pushed the other way.
>
> You would need a believable no-package path, including who would have lent the money. An IMF review in 2013 argued that a deep recession was unavoidable, and that defaulting with no new lending would have forced abrupt cuts anyway. The IMF's 2017 review also judged that the scale and speed of the adjustment most likely contributed to worse debt ratios. The IMF helped run these programmes, so weigh its account as an informed but interested one.  
> [imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)[imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)  
> Both points can hold: a slump may have been unavoidable **and** the chosen package may have deepened it.

---

### Retention Anchors

**Primitives**

- **Fiscal consolidation:** deliberate tax rises or spending cuts to improve the primary balance.
- **External tailwinds and headwinds:** export demand, borrowing costs and currency conditions that help or hurt.
- **Recession feedback:** consolidation weakens GDP, which then weakens the budget and raises the ratio.

**Causal edges**

- Package → higher $p$ → lower ratio (direct).
- Package → lower demand → lower GDP → weaker $p$ and a higher ratio (feedback).
- Export demand and currency → $g$; borrowing conditions → $r$ and $g$.
- Write-down → $j$ → debt. It is separate from the budget.

**Refuted**

- ✗ "Austerity always shrinks debt-to-GDP." Greece's ratio rose.
- ✗ "Austerity can never bring the ratio down." Canada's ratio fell.

**Three questions for any consolidation:** What happens to GDP? What outside forces are pushing? Compared with what path?

## The Fiscal Multiplier

## The Fiscal Multiplier

### Advance Organizer

**Goal.** Given a change in government spending, estimate how much total output (GDP) changes, and say which conditions could make your estimate wrong.

**Use this procedure when** someone claims that a spending plan will "add $X to the economy", or that a spending cut will "save $X with little harm".

**Refreshers**

- **Canada and Greece:** two governments tightened their budgets, and the surrounding conditions helped decide how much the economy suffered.
- **Reading formulas:** say each symbol in words, substitute numbers, then check that the result makes sense.

**Start with a concrete case.** A government pays a construction firm $100m to repair roads, money it would not otherwise have spent. The firm pays workers and suppliers. They buy lunches, haircuts and furniture. Those sellers now have extra income, and they spend some of it too.

> [!question] Entry Prediction  
> By how much does total output rise: exactly $100m, more, or less? Write down your answer and one reason.

> [!check]- Answer & Why  
> **It could be more or less.** The road work itself is $100m of output, and later purchases can add to it. But if the economy is already busy, or other policymakers push the opposite way, the repairs can displace other production and the total rises by less than $100m.
>
> "A dollar spent adds a dollar" counts only the first purchase and ignores everything that happens next.

### Conceptual Why: The Chain

One person's spending is another person's income. The **re-spending chain** is the sequence of purchases set off by the first one.

The chain fades because part of each round leaves it. These exits are called **leakages**:

- **Taxes:** the government takes a share of the new income.
- **Saving:** households keep a share of what is left after tax.
- **Imports:** a share of their spending buys goods made abroad, which adds to another country's output.

```mermaid
flowchart TD
    G["Government buys 100 of road repair"] --> Y["Someone earns new income"]
    Y -->|"tax share"| T["Leaves as tax"]
    Y -->|"after tax"| D["Take-home income"]
    D -->|"saved share"| S["Leaves as saving"]
    D -->|"spent share"| C["Household spending"]
    C -->|"import share"| M["Leaves as imports"]
    C -->|"local share"| L["Buys local output"]
    L -->|"next round, smaller"| Y
```

The **fiscal multiplier** is the change in total output per dollar of change in government spending, compared with what would have happened otherwise:

$$
\text{multiplier}=\frac{\text{change in GDP}}{\text{change in government spending}}
$$

### Worked Example, Part 1: Follow the Rounds

The government spends $100m. Out of each extra dollar of income:

- 20% goes in tax ($t=0.20$).
- 25% of take-home income is saved ($s=0.25$).
- 40% of household spending goes on imports ($m=0.40$).

**Step 1. Find the share passed to the next round.** Call it $c$.

$$
c=(1-t)\times(1-s)\times(1-m)=0.80\times0.75\times0.60=0.36
$$

*Why multiply?* Each leak applies only to what survived the one before. From $100: tax takes $20, leaving $80. Saving takes $20, leaving $60. Imports take $24, leaving **$36** for local sellers.

**Step 2. Add up the rounds.**

| Round | New local output ($m) | Running total ($m) |
| --- | --- | --- |
| 1 (road repair) | 100.00 | 100.00 |
| 2 | 36.00 | 136.00 |
| 3 | 12.96 | 148.96 |
| 4 | 4.67 | 153.63 |
| 5 | 1.68 | 155.31 |

*Why does the total settle?* Each round is only 36% of the one before, so later rounds become tiny.

**Step 3. Get the shortcut.** Let $K$ be the total output from $1 of first spending. It is that first dollar, plus a smaller copy of the whole chain that starts with $c$ dollars:

$$
K=1+cK \quad\Rightarrow\quad K(1-c)=1 \quad\Rightarrow\quad K=\frac{1}{1-c}
$$

In words: **one divided by the share that leaks out of each round.** This is the **simple multiplier**.

Here $K=1/0.64=1.5625$, so the total is about **$156m**.

**Step 4. Check it.** When the chain ends, all of the original $100m should have leaked out. Total income is $156.25m:

- Tax: $0.20\times156.25=31.25$
- Saving: $0.25\times125=31.25$
- Imports: $0.40\times93.75=37.50$

These add to **100**. ✓

### Worked Example, Part 2: Adjust for Real Conditions

The simple multiplier assumes that every order is met with *extra* production and that nobody else responds. Check both.

**Step 5. Is there idle capacity?** Idle capacity means unemployed workers and unused machines. Without it, a road firm has to pull workers off other jobs, or raise its prices. Higher prices raise money (nominal) GDP without raising real output.

Let $a$ be the share of the extra demand that becomes extra real output. Suppose $a=0.8$.

**Step 6. Does another policy push back?** The **central bank**, the public body that steers interest rates, may raise rates to restrain prices. That discourages private borrowing and spending. (How it does this belongs to Econ 02.)

Let $o$ be the share of the boost that gets cancelled. Suppose $o=0.25$.

**Step 7. Combine.**

$$
\text{adjusted multiplier}\approx\frac{a\times(1-o)}{1-c}=0.8\times0.75\times1.5625\approx0.94
$$

The $100m programme raises real output by about **$94m**. The chain alone said $156m.

This adjustment is a **rough teaching tool**. In real work, $a$ and $o$ are uncertain judgements, so try a range of values.

### The Multiplier Is Not a Constant

Here is the same $100m in three illustrative economies, each with $t=0.20$ and $s=0.25$:

| Conditions | $m$ | $a$ | $o$ | Output rise |
| --- | --- | --- | --- | --- |
| Deep slump, few imports, no pushback | 0.10 | 1.0 | 0 | about $217m |
| Worked example | 0.40 | 0.8 | 0.25 | about $94m |
| Boom, many imports, strong pushback | 0.60 | 0.3 | 0.5 | about $20m |

**What the evidence says.** A study of 44 countries found that the effect of government spending depends heavily on features such as a country's openness to trade and its exchange rate system. Multipliers were smaller in economies more open to trade. They were fairly large where the exchange rate was held fixed, and zero where it floated freely, a gap largely traced to how central banks responded. These are group averages, not a number to copy onto a particular country. [nber](https://www.nber.org/papers/w16479)[nber](https://www.nber.org/digest/mar11/country-characteristics-determine-effects-fiscal-stimulus)

The size is also disputed. In advanced economies, Blanchard and Leigh found that larger planned budget cuts went with weaker growth than forecast, especially early in the crisis that followed 2008. This suggests forecasters had assumed multipliers that were too small. Economists writing for the European Central Bank later agreed the effect had been underestimated, but concluded that the true multiplier stayed below 1 even at the height of the crisis. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:103:y:2013:i:3:p:117-20)[ecb.europa.eu](https://www.ecb.europa.eu/press/research-publications/resbull/2018/html/ecb.rb180905.bg.html)

### Faded Example

> [!question] Fill the missing steps  
> A government spends an extra $70m on school repairs. $t=0.20$, $s=0.25$, $m=0.50$. There is some idle capacity ($a=0.9$), and the central bank holds interest rates steady.
>
> 1. From $100 of new income, take-home pay is $80. Household spending is ____ and local sellers receive ____. So $c=$ ____.
> 2. Simple multiplier $=1/(1-c)=$ ____, so the chain total is ____.
> 3. $o=$ ____. The adjusted output rise is ____, giving a multiplier of ____.
> 4. Leak check on the unadjusted chain: tax + saving + imports $=$ ____.

> [!check]- Answer & Why
>
> 1. Spending is $60 and local sellers receive $30, so $c=0.30$. Half of household spending leaks abroad.
> 2. $1/0.70\approx1.43$, and $70\times1.43\approx$ **$100m**.
> 3. $o=0$, because rates are held steady and nothing is said about any other pushback. Output rises $0.9\times100=$ **$90m**, a multiplier of about **1.29**.
> 4. Tax 20 + saving 20 + imports 30 = **70**, which matches the first spending.
>
> The multiplier is still above 1 despite heavy imports, because there is spare capacity and no offset.

### Boundary Conditions & Failure Modes

| What goes wrong | Why the shortcut misleads | Repair |
| --- | --- | --- |
| Adding the leak rates: $0.20+0.25+0.40$ | Each rate has a different base | Multiply the surviving shares |
| The first purchase is imported | Round 1 is not local output | Start the chain with the local part only |
| The money is handed to households, not used to buy something | Some leaks before any output is bought | Start counting at their first local purchase |
| The economy is at full capacity | Extra orders mostly displace output or raise prices | Use a low $a$ |
| Another government body cuts at the same time | The net push is smaller than announced | Count the combined change against the baseline |
| Households expect tax rises to pay for the plan and save more | $s$ changes because of the policy | Raise $s$ and recalculate |
| A large multiplier is treated as proof of a good project | More output is not the same as enough value | Still run the cost–benefit test |

**Cuts run the chain in reverse.** A spending cut removes someone's income, which reduces their spending, and so on. Do not assume a cut has the same multiplier as an earlier increase: capacity, imports and the central bank's room to respond may all differ.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> During a slump, a government cuts purchases of local services by $30bn. $t=0.25$, $s=0.20$, and one third of household spending is on imports. Assume $a=1$. Lower interest rates from the central bank cancel 20% of the effect. How far does real output fall, and what is the multiplier?

> [!check]- Answer & Why
>
> - $c=0.75\times0.80\times\tfrac{2}{3}=0.40$
> - Simple multiplier: $1/0.60\approx1.67$, so the chain removes $50bn.
> - Adjust: $50\times1\times(1-0.20)=$ **$40bn fall**.
> - Multiplier: $40/30\approx$ **1.33**.
>
> The budget improves by less than $30bn once lost income reduces tax receipts. The next unit examines what this does to the debt-to-GDP ratio.

> [!question] 2. Transfer: an industrial policy claim  
> During a boom, a ministry plans to buy $10bn of solar panels, 80\% of them imported. It says: "The multiplier is 1.5, so GDP will rise by $15bn." Use $c=0.36$, $a=0.5$ and $o=0.25$. Evaluate the claim.

> [!check]- Answer & Why
>
> - Only **$2bn** of the first purchase is local output.
> - Simple chain: $2\times1.5625=3.125$ bn.
> - Adjust: $3.125\times0.5\times0.75\approx$ **$1.2bn**, a multiplier of about **0.12** on the $10bn.
>
> The claim borrows a number without checking the conditions behind it. It ignores the import leak in round 1, the busy economy and the offset.
>
> This does not show that the purchase is bad. Cleaner power may bring an external benefit. The case has to rest on that benefit compared with the cost, including the cost of raising the funds.

### Retention Anchors

**Decision triggers**

- "This spending will add $X": ask where each round leaks.
- "The multiplier is 1.5": ask in which economy, under what conditions and compared with what baseline.

**Procedure**

1. Find the local part of the first purchase.
2. Compute $c=(1-t)(1-s)(1-m)$.
3. Apply $1/(1-c)$.
4. Adjust for idle capacity and offsets.
5. State a range and the assumption that matters most.

**Invariants**

- In the completed simple chain, total leakages equal the first injection of spending.
- With everything else unchanged, more leakage, less idle capacity or more offset means a smaller multiplier.

**Error traps**

- "A dollar adds exactly a dollar."
- "The multiplier is a fixed number."
- "A multiplier above 1 means the project is worth it."

## When Cutting Raises the Ratio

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

## Designing an Adjustment

## Designing an Adjustment

### Advance Organizer

**Where this fits.** You have seen that a government under strain can default, and that cutting a deficit can sometimes *raise* the debt-to-GDP ratio. This unit takes the next step. Suppose a government has decided how much to adjust. **How should it build the package?** The next unit, *Who Pays When Government Does Not*, looks at the other path.

**Three refreshers**

- **When cutting raises the ratio:** a cut slows debt growth but can also shrink GDP, and the ratio rises if the GDP effect is the stronger one.
- **Scoring a tax:** ask who really bears it, what behaviour it changes, how much it raises, and whether that is fair.
- **Auditing a subsidy:** ask who really gains, how much *new* activity it buys, and at what cost.

**Four design choices are introduced here**

| Choice | Plain meaning |
| --- | --- |
| Timing and pace | When the measures start, and how fast they build up |
| Tax vs. spending mix | *Which* taxes rise and *which* spending falls |
| Protecting public investment | Whether to spare spending on long-lasting things such as pipes, roads and school buildings |
| Market credibility | Whether lenders believe the plan will happen and will be enough |

> [!question] Entry Prediction  
> Two governments each tighten their budget by the same 20 billion. **Plan A** mostly cancels road, school and water projects. **Plan B** closes a tax break used mainly by high earners and trims administrative costs.
>
> Which is likely to be easier to pass? Must both lower the debt-to-GDP ratio by the same amount in year one? Write down your answer and one reason.

> [!check]- Answer & Why  
> Plan A is often easier to pass, because a project that never gets built has no obvious victim today. The two need not move the ratio equally, or even in the same direction. Different measures remove different amounts of spending from the economy, so GDP, the bottom of the ratio, changes by different amounts.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A town and a water main

Port Alder, an invented town, has a $5 million budget gap. It can close it by postponing replacement of an old water main, which costs $5 million. Engineers say that if it waits, an emergency rebuild will cost $12 million in four years.

At 4% interest, the present value of that later bill is

$$
\frac{12}{1.04^4} \approx 10.3 \text{ million dollars}
$$

The town "saves" 5 today by taking on a cost worth about 10.3 today. This year's budget looks better while the town is worse off.

The condition matters. If failure were only *possible*, you would weigh the 10.3 by its chance. On these numbers, delay is a bad deal when the chance is above roughly one half (5 ÷ 10.3), before counting the harm to households left without water.

#### Step 2: A country and two equal packages (worked example)

Veridia, also invented, starts with GDP of 1,000 billion and debt of 900 billion, a ratio of 90%. The interest rate and the growth of GDP (both before adjusting for inflation) are 4%. Its primary balance (the budget before interest) is a deficit of 20.

**With no action**, next year's debt is $900 \times 1.04 + 20 = 956$, and GDP is 1,040. The ratio is **91.9%**.

Now apply two packages of 20. The multipliers below (GDP lost per 1 of tightening) are **made up for this case**, not general estimates.

| Plan | Measure | Size | Multiplier | GDP lost |
| --- | --- | --- | --- | --- |
| A | Cancel public investment | 16 | 1.2 | 19.2 |
| A | Trim running costs (salaries, supplies) | 4 | 0.8 | 3.2 |
| **A total** |  | **20** |  | **22.4** |
| B | Close a high-earner tax break | 10 | 0.4 | 4.0 |
| B | Trim running costs | 10 | 0.8 | 8.0 |
| **B total** |  | **20** |  | **12.0** |

**Recession feedback:** assume each 1 of lost GDP costs the budget 0.3, through lower tax receipts and higher benefit payments.

| Step | Why this step | Plan A | Plan B |
| --- | --- | --- | --- |
| Budget gain after feedback | A shrinking economy eats part of the saving | $20 - 0.3(22.4) = 13.3$ | $20 - 0.3(12) = 16.4$ |
| Remaining primary deficit | Start from 20 and subtract the gain | 6.7 | 3.6 |
| Next year's debt | Add that to $900 \times 1.04 = 936$ | 942.7 | 939.6 |
| Next year's GDP | Remove lost output from 1,040 | 1,017.6 | 1,028 |
| **Debt-to-GDP** | Divide debt by GDP | **92.6%** | **91.4%** |

The packages are the same size. In year one, B lowers the ratio compared with doing nothing (91.9%), while A **raises** it, even though A does reduce the debt itself (942.7 against 956).

This is a first-year result. If GDP recovers and the savings last, A can lower the ratio later. The longer-run question is what the cancelled projects would have added, and what bills their absence creates.

#### Step 3: Who bears it?

Judge the **economic** burden, meaning who ends up worse off, rather than who is legally named. Suppose your incidence audit gives the following result. The lower half of households earns 250 and the upper half earns 750.

| Plan | Burden on lower half | Burden on upper half | Pattern |
| --- | --- | --- | --- |
| A | 12, or 4.8% of income | 8, or 1.1% of income | Regressive |
| B | 4, or 1.6% of income | 16, or 2.1% of income | Progressive |

These splits are assumptions for the example. In a real case you have to establish them.

#### Step 4: The general picture

```mermaid
flowchart LR
    S["Chosen size"] --> P["Pace"]
    S --> M["Tax and spending mix"]
    S --> I["Public investment"]
    P --> G["Growth"]
    M --> G
    I --> G
    M --> F["Fairness"]
    I --> F
    P --> H["Staying power"]
    M --> H
    I --> H
    H --> C["Market credibility"]
    C --> B["Borrowing cost"]
    B --> D["Debt ratio path"]
    G --> D
```

**The invariant rule:** size tells you what the government *tries* to save. Design affects what it *actually* saves, who pays, whether the measures last, and what lenders charge.

For a first-year estimate:

$$
\text{GDP lost} \approx \sum (\text{size of each measure} \times \text{its multiplier})
$$

$$
\text{Budget gain} \approx \text{package size} - k \times \text{GDP lost}
$$

The symbol $\sum$ means "add up over all measures", and $k$ is the budget cost of each 1 of lost GDP (0.3 above).

---

### First-Principles Mechanism & Misconceptions

#### Timing and pace

A **front-loaded** plan does most of the work at once. A **phased** plan spreads it over several years.

| Front-loading makes more sense when | Phasing makes more sense when |
| --- | --- |
| Lenders are refusing to lend or charging sharply more | The government can still borrow on reasonable terms |
| Much debt must soon be replaced with new borrowing | Debt falls due far in the future |
| Later promises are unlikely to be kept | Later steps can be written into law now |
| The economy can absorb the cut | The economy is in a slump |

The **central bank**, which steers short-term interest rates, matters too. If it can lower rates while the budget tightens, the damage to GDP is softened. If it cannot, multipliers tend to be larger.

One IMF working paper found that fast consolidations had higher multipliers than gradual ones. It offered this as preliminary support for a steady pace where lenders and a believable plan allow it. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/fiscal-consolidations-and-growth-does-speed-matter-41045/index.md)

#### Tax vs. spending mix

"Taxes or spending?" is too coarse a question. A tax on work, a closed loophole and a sales tax land on different people and change behaviour differently. So do cuts to bridges, pensions and office budgets.

The averages are also **disputed**:

- Alesina, Favero and Giavazzi found that tax-based corrections were associated with large and long-lasting recessions, unlike spending-based ones. [imf](https://www.imf.org/external/pubs/ft/fandd/2018/03/alesina.htm)
- Other researchers argue that the central bank's differing response largely explains the gap. [imf](https://www.imf.org/external/pubs/ft/fandd/2018/03/alesina.htm)
- Perotti and Sala have argued that spending multipliers are in fact larger than tax multipliers. [ieo.imf.org](https://ieo.imf.org/-/media/IEO/Files/Seminars/perotti-presentation.ashx)

So do not memorise a winner. Examine each measure and the conditions around it.

#### Market credibility

Lenders charge a **risk premium**: extra interest for the chance of trouble with repayment. A believable plan can shrink it.

The size of the prize follows from the debt-stabilising primary balance, roughly $(r-g) \times d$, where $r$ is the interest rate, $g$ is growth and $d$ is the debt ratio. With debt at 90% of GDP, a rate 1 percentage point lower reduces the required balance by about 0.9% of GDP. The full gain arrives only as old debt is replaced at the new rate.

An announcement is weaker than a law. A study of 21 emerging economies found that the extra interest on government debt declined significantly after news that austerity measures had been approved by the legislature. [imf](https://www.imf.org/en/Publications/WP/Issues/2019/07/02/The-Rewards-of-Fiscal-Consolidation-Sovereign-Spreads-and-Confidence-Effect-46943)

Severity alone does not buy belief. A plan that crushes GDP, or provokes its own repeal, may leave lenders *more* worried.

#### Misconception 1: "Only the size of the package matters"

**Predict.** If this were true, Veridia's Plans A and B would end with the same ratio and the same burdens.

**Refute.** They end at 92.6% and 91.4%, with opposite fairness patterns.

**Repair.** Size is the first number you ask for. Then ask which measures, how fast, on whom, and whether they will last.

#### Misconception 2: "Cutting public investment is painless because few notice"

**Predict.** If this were true, postponing projects would free money with no later cost.

**Refute.** Port Alder traded 5 for a bill worth 10.3. During Latin America's fiscal adjustments of the 1980s and 1990s, stability was often bought through a drastic compression of public infrastructure spending. A World Bank study of that period concluded that major high-return projects were mistakenly cut. [sup](https://sup.org/books/politics/limits-stabilization)[lib.kyushu-u.ac.jp](https://catalog.lib.kyushu-u.ac.jp/ja/recordID/1001175846)

**Repair.** *Unnoticed* means the cost is delayed and spread thinly. It can still be large. This mirrors the bridge to nowhere: there, concentrated gains and a shared bill got a poor project **funded**. Here, thinly spread future losses can get a good project **cancelled**.

**Boundary condition.** Protecting investment does not mean protecting every item labelled "investment". A project should still pass a cost-benefit test that includes the cost of raising public funds. A bridge to nowhere fails it.

---

### Contrasting Cases

| Feature | Canada, mid-1990s | Latin American infrastructure squeeze | Non-example: sell an office and rent it back |
| --- | --- | --- | --- |
| What happened | Mainly spending cuts | Heavy compression of infrastructure | Cash arrives once, rent follows |
| Lasting improvement? | Yes, the debt ratio turned down | Weakened by lost future output | Not by itself |
| Lesson | Design and circumstances both mattered | Near-term saving can hurt long-run finances | A better cash figure is not an adjustment |

**Canada in more detail.** The 1995 plan relied far more on spending than on revenue, by a ratio of about seven to one. It also had help. Growth was led by strong export demand in late 1995, and interest rates declined significantly over the adjustment period. [canada](https://www.canada.ca/content/dam/fin/migration/pub/pdfs/update95-e.pdf)[policyoptions.irpp.org](https://policyoptions.irpp.org/?p=260220)

These are **tailwinds**, outside forces that make success easier. Canada shows that a spending-heavy plan *can* work. It does not show that one will work in a country whose customers are in recession and whose interest rates cannot fall.

**The non-example** matters because it can improve this year's reported deficit while adding rent to every future budget. It is creative accounting unless the sale itself leaves the government better off over time.

> [!question] Faded example: finish Plan Q  
> An invented country expects, with no action, debt of 420 and GDP of 520 next year (ratio 80.8%). It needs a package of 10, and $k = 0.3$. The multipliers are assumed.
>
| Step | Plan P: raise payroll tax | Plan Q: end a business subsidy that bought little new activity |
| --- | --- | --- |
| Multiplier | 1.0 | 0.4 |
| GDP lost | 10 | ? |
| Budget gain | 7 | ? |
| New debt | 413 | ? |
| New GDP | 510 | ? |
| Ratio | 81.0% | ? |
>
> Complete Plan Q. Then say what you still need to know before judging fairness.

> [!check]- Answer & Why  
> GDP lost is $10 \times 0.4 = 4$. Budget gain is $10 - 0.3(4) = 8.8$. New debt is $420 - 8.8 = 411.2$, new GDP is $520 - 4 = 516$, and the ratio is **79.7%**.
>
> The subsidy was buying little, so removing it removes little activity. Here the **spending** cut beats the tax rise, unlike Veridia's Plan B, where a tax measure was the gentlest. The specific measure matters more than its label.
>
> For fairness you need economic incidence. Who gained from the subsidy: owners, workers or customers? Who bears the payroll tax once wages adjust? The legal payer does not settle either question.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how two packages of equal size can produce different debt ratios and different borrowing costs.

> [!check]- Answer & Why  
> **Ratio:** measures have different multipliers, so they remove different amounts of GDP. More lost GDP means a bigger revenue and benefit hit, so more debt, and a smaller bottom number in the ratio.
>
> **Borrowing cost:** lenders price whether the measures will be enacted, will survive and will improve the debt path. Two packages with the same headline figure can differ on all three.

> [!question] 2. Discrimination  
> Which design choice is mainly at work in each case?  
> (a) A government keeps the same measures but introduces them over four years.  
> (b) It replaces a cut in school repairs with an equal cut in a poorly targeted subsidy.  
> (c) Parliament passes into law the later steps that were previously only promised.

> [!check]- Answer & Why  
> (a) **Timing and pace:** only the schedule changes.  
> (b) **Protecting public investment:** long-lasting assets are spared. It also changes *which spending* is cut, so the mix changes too.  
> (c) **Market credibility:** the measures and schedule are unchanged, but reversal is now harder, so lenders have more reason to believe them.

> [!question] 3. Novel transfer  
> A country is in a slump. A large share of its debt must be replaced within a year, and its risk premium is rising. It needs tightening worth 4% of GDP. Rank these, and state what would change your mind.
>
> - **X:** promise all 4% after the next election, with nothing passed now.
> - **Y:** pass 1.5% now from low-damage measures, and write the other 2.5% into law for the next two years, sparing sound investment.
> - **Z:** cut all 4% now, mostly from investment.

> [!check]- Answer & Why  
> **Y is the strongest on these facts.** It gives lenders evidence today, limits the immediate hit to a weak economy and keeps a route to the full amount.
>
> X delays the damage but offers little reason to believe it, which is risky when debt must be replaced soon. Z shows resolve but may shrink GDP sharply, create repair backlogs and provoke reversal. Ranking X against Z depends on whether lenders would still lend under X.
>
> You should change your view if lenders will not fund the gap even under Y (then more must be done at once, or outside support is needed), or if Y's later steps are likely to be repealed. A believable ranking also checks who bears each measure.

> [!question] 4. Spiral link: taxes and transfers together  
> A government needs a net 20. It raises a sales tax by 24 and pays 4 in targeted transfers to the lower half of households. The lower half bears one third of the tax. Using incomes of 250 (lower half) and 750 (upper half), is the **package** regressive or progressive?

> [!check]- Answer & Why  
> The lower half pays 8 and receives 4, a net burden of 4, or **1.6%** of income. The upper half pays 16, or **2.1%**. The package is **progressive**, although the sales tax alone takes 3.2% from the lower half and 2.1% from the upper half. Judge net fiscal incidence. This result fails if the transfers do not reach those households or are later withdrawn.

> [!question] 5. Spiral link: the shared bill  
> A ministry proposes cancelling routine bridge maintenance because "no one will complain." Using costs and political incentives, what is wrong with this reasoning?

> [!check]- Answer & Why  
> Silence measures visibility, not cost. The future losers are spread out and may not know they are losers, while groups facing immediate cuts are organised and loud. That pushes politicians toward the less visible cut even when it costs more. Compare the saving with the present value of later repairs and lost service, and keep the projects that pass the test.

---

### Retention Anchors

**Primitives**

- **Pace:** when the burden arrives.
- **Mix:** which measures carry it.
- **Public investment:** today's spending that provides later services.
- **Credibility:** lenders' belief that the plan will happen and be enough.

**Causal edges**

- Measures and conditions → multipliers → GDP → actual budget gain and debt ratio.
- Measures → economic incidence → fairness and political resistance.
- Enacted, durable, adequate plan → lower risk premium (possible, not guaranteed) → lower interest costs over time.
- Deferred sound investment → cash saved now → larger losses or bills later.

**Refuted**

- "Only size matters." Equal packages can differ in growth, fairness, staying power and borrowing cost.
- "Investment cuts are painless." Delayed costs are still costs.

**Five-question routine:** How much? How fast? Which measures? Who really pays? Will it last and be believed?

## Who Pays When Government Does Not

## Who Pays When Government Does Not

### Advance Organizer

You have traced who really bears a tax, tested whether debt can be sustained, and weighed spending cuts against tax rises. This unit covers the other route: the government **does not pay what it promised**.

That can happen openly, by changing the terms, or quietly, by letting prices rise so that the money repaid buys less. Either way, ask the question you ask of any tax: **who ends up poorer?**

Three refreshers:

- **Argentina, Greece, Japan:** the size of a debt alone does not settle the danger. Its currency and its lenders matter too.
- **Firms don't bear taxes, people do:** a company is a name on a contract, and its losses reach owners, workers or customers.
- **Prices and currencies:** debts are written in a currency, and inflation (a general rise in prices) cuts what each unit buys.

Four plain terms:

- A **bond** is a written IOU that a government sells to borrow.
- Its **holder** is whoever is owed.
- Its **face value** is the amount to be repaid at the end.
- A **default** is a failure to pay on the promised terms.

> [!question] Entry Prediction  
> A government says it will honour only 60 of every 100 it owes. A minister announces: "Foreign lenders will take the hit." Foreigners hold 25 of every 100 owed.
>
> 1. Of every 40 lost, how much falls first on people or firms at home?
> 2. Is the country as a whole certainly better off?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. If everyone takes the same cut, home holders lose 75% of the 40, which is **30**. Foreigners lose 10.
> 2. **No.** The 30 is mostly a move from some residents to others. The gain from outside is only the 10, and later costs can exceed it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete case

An invented country owes 100 billion, measured in today's value. It cuts every claim by 40%.

| Who holds the debt | Owed | Loses |
| --- | --- | --- |
| Home banks | 40 | 16 |
| Home pension fund | 25 | 10 |
| Home savers | 10 | 4 |
| Foreign lenders | 25 | 10 |
| **Total** | **100** | **40** |

The banks now have a problem. A bank's **capital** is the owners' cushion that absorbs losses before depositors are hit. A loss of 16 leaves that cushion too thin, so the government puts in 10 of new money. This is called **recapitalising** the banks.

Now redo the count:

| Group | Result compared with full repayment |
| --- | --- |
| Taxpayers | Owe 40 less, pay 10 to the banks: **gain 30** |
| Bank owners | Lose 16, get 10 back: **lose 6** |
| Pension fund members | **Lose 10** |
| Savers | **Lose 4** |
| Foreigners | **Lose 10** |

The losses (6 + 10 + 4 + 10) equal the taxpayers' gain of 30. Residents account for 20 of those losses. One person may be a taxpayer, a saver and a future pensioner all at once.

#### Step 2: The picture

```mermaid
flowchart TD
    A["Government pays less in real terms"]
    A --> B["Open route: terms rewritten"]
    A --> C["Quiet route: surprise inflation"]
    B --> D["First holders of the debt"]
    C --> D
    C --> K["Holders of cash and fixed pay"]
    D --> E["Banks"]
    D --> F["Pension funds"]
    D --> G["Home savers"]
    D --> H["Foreign lenders"]
    E --> E2["Bank owners, depositors, borrowers, workers"]
    F --> F2["Pensioners and contributors"]
    E2 -. "government rescue" .-> T["Taxpayers"]
    F2 -. "government top-up" .-> T
    A --> L["Later: dearer borrowing, scarcer credit"]
    L --> T
    L --> E2
```

#### Step 3: The general rule

> **A promise not kept in full works like a tax on whoever holds it. Trace it as you would a tax, then add what happens afterwards.**

Use four steps:

1. **Size** the loss.
2. Name the **first holder**.
3. Follow it to **people**.
4. Add the **aftermath**.

The first holder is like the statutory payer of a tax, the name the law picks. The final loser is the economic payer.

#### Sizing the open route: restructuring and haircuts

A **restructuring** is a rewrite of the debt's terms, by agreement or under pressure. It can cut the face value, lower the interest, or push payment dates later.

The **haircut** $h$ is the share of value the holder loses:

$$
h = 1 - \frac{PV_{\text{new}}}{PV_{\text{old}}}
$$

$PV$ is present value: what future payments are worth today.

**Worked example.** A bond promises 110 next year. The new terms promise 100 in five years with no interest. Use a discount rate of 10%.

| Step | Calculation | Why |
| --- | --- | --- |
| Old value | $110 / 1.10 = 100$ | Value the original promise |
| New value | $100 / 1.10^5 = 62.1$ | Waiting longer is worth less |
| Haircut | $1 - 62.1/100 = 37.9\%$ | Compare the two in today's money |

The face value is still 100, yet the holder has lost about 38%. "We did not cut the principal" does not mean nobody lost.

---

### First-Principles Mechanism & Misconceptions

#### Why the loss cannot disappear

The government planned to collect money from some people and hand it to holders. If it hands over less, taxpayers or users of public services keep more, and holders get less. That is a **transfer**.

The fight around the transfer can also **destroy value**. Banks lend less, firms cannot borrow, and jobs are lost.

#### Domestic vs. foreign loss-bearers

A **domestic loss-bearer** lives in the defaulting country. A **foreign** one does not. What counts is where the final loser lives, not where the bond was sold.

- A loss to a resident mostly shifts wealth **within** the country.
- A loss to a foreigner shifts wealth **into** the country.

The country as a whole, compared with full repayment, gets:

$$
\text{Net gain} = (h \times D \times s_F) - C_{\text{borrow}} - C_{\text{damage}}
$$

$D$ is the value of the debt, $s_F$ the foreign share, $C_{\text{borrow}}$ the extra cost of future borrowing, and $C_{\text{damage}}$ the lost income from disruption. All are in today's money. The formula assumes an equal haircut for all holders.

#### Misconception 1: "Default is free because foreigners take the loss"

**Predict.** In the case above, foreigners lose 10. Does the country come out 10 ahead?

**Refute.** Suppose the government will carry 60 of borrowing for five years and must now pay 1.5 percentage points more. That is 0.9 a year, worth about 3.9 today at a 5% discount rate. Suppose the bank squeeze also costs 8. The result is $10 - 3.9 - 8 = -1.9$. The country is **worse off**.

The borrowing penalty has evidence behind it. One study of restructurings found that bigger haircuts go with higher later borrowing costs and longer lock-outs from lending markets. This is a pattern across cases, so it does not prove the haircut caused the whole difference. [cepr](https://cepr.org/article/bad-haircut-not-forgotten-quickly)

**Repair.** Foreign losses are one line in the account. Add home losses, rescues and the aftermath.

**Boundary.** These numbers assume full repayment was possible. If it was not, compare default with the realistic alternative: harsh cuts, high inflation, or a later and messier default. Restructuring may then be the **least costly** choice.

#### The quiet route: inflation erosion of debt

**Inflation erosion** means rising prices shrink what a fixed money debt can buy.

A saver lends 100 at 5% interest, expecting 3% inflation. Actual inflation is 20%.

|  | Repaid in money | Worth in starting prices |
| --- | --- | --- |
| Expected | 105 | $105/1.03 = 101.9$ |
| Actual | 105 | $105/1.20 = 87.5$ |

Every payment arrived on time, yet the saver lost 14.4 of purchasing power.

**The surprise is essential.** A lender who expects high inflation demands high interest beforehand.

#### Misconception 2: "Inflation makes debt vanish and nobody pays"

**Predict.** The government's debt became lighter. Where did the gain come from?

**Refute.** It came from the saver's 14.4. Others can lose too: people holding cash, and workers or pensioners whose money income does not keep up.

**Repair.** Surprise inflation is a levy that needs no vote on a tax law and sends no bill.

**Boundary.** Erosion is weak or absent when:

- the debt is in **foreign currency** (a falling home currency usually makes it heavier);
- payments are **indexed**, meaning they rise with prices;
- the debt falls due **soon** and must be replaced at new, higher rates.

---

### Contrasting Cases

| Case | How the loss was imposed | Main lesson |
| --- | --- | --- |
| Greece, 2012 | Terms rewritten | Equal-looking rules can give unequal losses |
| Ghana, 2022–23 | Home-held debt exchanged | Who is included is a political fight |
| United States, 1946–74 | Inflation and held-down rates | Holders can lose without a missed payment |
| **Non-example:** routine refinancing | Old bond paid in full with new borrowing | No holder takes a cut |

#### Greece: a written haircut

- The 2012 exchange covered 97% of eligible privately held bonds, cutting face value by 53.5%. Measured in present value, estimates of the average loss run from 59% to 65%. [esm.europa.eu](https://www.esm.europa.eu/sites/default/files/esmdp11.pdf)[cesifo](https://www.cesifo.org/DocDL/cesifo1_wp4333.pdf)
- Losses were uneven: 75% or more on bonds due within a year, under 50% on those due after 2025. [economic-policy](https://www.economic-policy.org/wp-content/uploads/2013/04/zettelmeyer.pdf)
- Greek banks held many of the bonds. Rebuilding their capital cancelled a significant part of the debt reduction. [piie](https://www.piie.com/sites/default/files/publications/pb/pb13-3.pdf)

Outside options matter here, as with taxes. Most bonds sat with banks and other investors open to pressure from regulators and governments. A holder who cannot easily refuse is easier to load with the loss. [topcat.aeaweb.org](https://topcat.aeaweb.org/conference/2014/retrieve.php?pdfid=1084)

#### Ghana: choosing the losers

- Individual bondholders were first left out of the exchange, then brought in after pension funds were exempted. [theconversation](https://theconversation.com/ghanas-domestic-debt-restructuring-has-stalled-four-reasons-why-198239)
- A ratings agency warned that the exchange would significantly weaken banks' capital. [kitco](https://www.kitco.com/news/off-the-wire/2023-02-15/ghana-debt-exchange-apossignificantly-weakenapos-some-banks-says-fitch)

Exempting one group does not remove the need for relief. To save the same amount, others must lose more, or the government must tax more or spend less.

#### United States: no missed payment

- Federal debt fell from 106% of GDP in 1946 to 23% in 1974. [aeaweb](https://www.aeaweb.org/doi/10.1257/mac.20230357)
- Economists Acalin and Ball estimate that government surpluses before interest explain about 30 points of the fall, while distorted interest rates account for about 40. [aeaweb](https://www.aeaweb.org/research/wwii-debt-growth-us)
- Those distortions were surprise inflation and a pre-1951 cap holding interest rates down. [aeaweb](https://www.aeaweb.org/doi/10.1257/mac.20230357)

So growth helped, but holders of government debt also paid part of the bill.

#### Faded example: finish the audit

> [!question] Complete steps 2 and 3  
> A country owes 200: home banks 80, a home pension fund 60, foreigners 60. All take a 30% haircut. The government then puts 15 into the banks.
>
> - **Step 1 (done):** losses are banks 24, pensions 18, foreigners 18, for a total of 60.
> - **Step 2:** What do bank owners finally lose, and what do taxpayers gain? Check that the two sides balance.
> - **Step 3:** Extra borrowing costs are 6 and disruption costs are 14. Is the country better off than under full repayment (assumed possible)?

> [!check]- Answer & Why  
> **Step 2:** Bank owners lose $24 - 15 = 9$. Taxpayers gain $60 - 15 = 45$. Losses are $9 + 18 + 18 = 45$, so the sides balance. The rescue moves part of the loss from bank owners back to taxpayers.
>
> **Step 3:** $18 - 6 - 14 = -2$. The country is slightly worse off. Only the foreign loss brings wealth in, and the two later costs exceed it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does surprise inflation move wealth from lenders to a borrowing government, while correctly expected inflation largely does not?

> [!check]- Answer & Why  
> The interest rate is agreed beforehand. If inflation turns out higher than expected, the fixed repayment buys less than the lender bargained for, and the borrower's real burden falls. Expected inflation is already built into a higher rate, so the lender is compensated. Old loans can still carry rates set before expectations changed.

> [!question] 2. Discrimination  
> Which holders lose?
>
> - (a) A bond due to pay 110 next year will instead pay 100 in five years.
> - (b) A government repays 110 on time by borrowing at today's market rate.
> - (c) Home inflation hits 30% when 4% was expected, and all government debt is in US dollars.

> [!check]- Answer & Why
>
> - **(a) Lose.** Less money arrives, and later, so present value falls.
> - **(b) Do not lose.** The promise is kept. The new lender agrees to today's terms.
> - **(c) Dollar bondholders are not eroded by home inflation.** They are still owed dollars. Residents with cash or fixed local pay do lose. The government may now find the dollar debt harder to pay.

> [!question] 3. Novel transfer  
> A city owes 50 million. Residents hold 70%, largely through a local retirees' fund, and outsiders hold 30%. It imposes a 40% haircut. Higher future borrowing costs are worth 7 million today. The mayor says, "Outside investors are paying." Judge the claim, assuming full repayment was possible and there is no other damage.

> [!check]- Answer & Why  
> The total loss is 20 million: **14 million** on residents and **6 million** on outsiders. The city as a whole gets $6 - 7 = -1$ million.
>
> The claim is misleading. Residents bear most of the direct loss, and the borrowing penalty more than wipes out what outsiders give up. Retirees may lose heavily even though other taxpayers gain. If the fund is topped up from city taxes, part of the loss moves again.

> [!question] 4. Link back to tax incidence  
> A law states that "banks will absorb the whole loss." Name three kinds of people who might bear it, and say what decides the split.

> [!check]- Answer & Why  
> Possible bearers include **owners** (lower share value), **depositors** (lower interest on savings), **borrowers** (dearer or scarcer loans), **workers** (lower pay or lost jobs) and **taxpayers** (through a rescue).
>
> The split depends on who can get away. Borrowers or depositors with few alternatives are easier to pass costs to. Government rescue rules also matter. The law names the bank as first holder, but that does not settle who finally pays.

---

### Retention Anchors

**Primitives**

- **Restructuring:** rewriting what is owed or when.
- **Haircut:** present value lost, $1 - PV_{\text{new}}/PV_{\text{old}}$.
- **Inflation erosion:** unexpected price rises shrink fixed money claims.
- **Domestic vs. foreign:** ask where the final loser lives.

**Causal links**

- Unpaid promise → holder's loss → owners, savers, pensioners, borrowers or taxpayers.
- Bank losses → rescue or less lending.
- Bigger haircut → likely dearer and harder borrowing later.
- Inflation surprise → gain to fixed-rate, home-currency borrowers → loss to their lenders.

**Refuted ideas**

- "Foreigners take the loss, so it is free." Count home losses, rescues and the aftermath.
- "Inflation makes debt vanish." The holder pays through lost purchasing power.

**One line to keep:** *Size it, find the holder, follow it to people, then add what comes next.*

Sources:

- [ESM: The 2012 private sector involvement in Greece](https://www.esm.europa.eu/sites/default/files/esmdp11.pdf)
- [Zettelmeyer, Trebesch and Gulati: The Greek Debt Restructuring](https://www.cesifo.org/DocDL/cesifo1_wp4333.pdf)
- [Zettelmeyer, Trebesch and Gulati: The Greek Debt Exchange](https://www.economic-policy.org/wp-content/uploads/2013/04/zettelmeyer.pdf)
- [Zettelmeyer and others: conference version](https://topcat.aeaweb.org/conference/2014/retrieve.php?pdfid=1084)
- [Peterson Institute policy brief 13-3](https://www.piie.com/sites/default/files/publications/pb/pb13-3.pdf)
- [The Conversation: Ghana's domestic debt restructuring](https://theconversation.com/ghanas-domestic-debt-restructuring-has-stalled-four-reasons-why-198239)
- [Reuters via Kitco: Fitch on Ghana's banks](https://www.kitco.com/news/off-the-wire/2023-02-15/ghana-debt-exchange-apossignificantly-weakenapos-some-banks-says-fitch)
- [CEPR: Haircuts and the cost of sovereign default](https://cepr.org/article/bad-haircut-not-forgotten-quickly)
- [Acalin and Ball: World War II debt](https://www.aeaweb.org/doi/10.1257/mac.20230357)
- [AEA research highlight on Acalin and Ball](https://www.aeaweb.org/research/wwii-debt-growth-us)

## Judge an Adjustment Plan, Unaided

## Judge an Adjustment Plan, Unaided

### Advance Organizer

An **adjustment plan** is a government's promise to close a gap between spending and revenue by raising taxes, cutting spending, or both. By the end of this unit you should be able to take a plan you have never seen and answer three questions:

1. Does the debt ratio still fall if growth is worse than the plan hopes?
2. Who actually pays?
3. What breaks first?

The **debt ratio** is government debt divided by GDP, the economy's total yearly output and income.

**What you bring with you**

- **When cutting raises the ratio:** cuts can shrink GDP so much that debt divided by GDP goes up.
- **Designing an adjustment:** timing, the tax and spending mix, and protecting public investment change the outcome.
- **Who pays when government does not:** restructuring (changing the repayment terms) and inflation also place losses on people.
- **Stress-testing a sovereign budget:** you project debt year by year under less friendly assumptions.
- **Making an incidence call:** the person legally billed for a tax need not be the person who ends up poorer.

This unit adds two tools. A **plan stress test** reruns the plan's own debt path with less favourable assumptions. A **burden-and-risk verdict** is a short judgment naming the ratio result, the people who pay, and the first failure.

Use them whenever a plan says "debt will fall" or "only *they* will pay."

> [!question] Entry Prediction  
> In May 2010, Greece began a rescue programme built on large budget cuts and tax rises. It projected debt of 149% of GDP in 2013. In 2012, part of the debt owed to private lenders was also written off.
>
> By January 2013, what was the forecast for Greece's 2013 debt ratio?
>
> (a) About 130% (b) About 150% (c) About 180%
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **(c).** The forecast was 178.5% instead of 149%. Real GDP (GDP with inflation removed), set at 100 for 2009, had been projected at 96.5 for 2013 and was now forecast at 81.0.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)  
> The same source's breakdown shows that lower money-value GDP alone added 38.4 points to the ratio, while the write-off removed 26.6 points. A smaller bottom number in "debt ÷ GDP" outweighed a large debt reduction.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)  
> Do not blame the whole miss on the cuts. Worse starting conditions in 2009 accounted for 14.3 points. An IMF review found that large budget adjustment did happen, yet confidence and growth were not restored.  
> [piie](https://www.piie.com/sites/default/files/publications/papers/pisani-ferry20130419ppt.pdf)[imf](https://www.imf.org/en/Publications/CR/Issues/2016/12/31/Greece-Ex-Post-Evaluation-of-Exceptional-Access-under-the-2010-Stand-By-Arrangement-40639)  
> **The lesson:** a plan's growth forecast is an assumption to test, not a fact to accept.

### Conceptual Why + Worked Example

#### Why one calculation is not enough

The plan's measures push the debt ratio through several routes at once. Some pull it down and others push it up.

```mermaid
flowchart TD
    M["Plan: higher taxes and lower spending"] --> PB["Budget balance before interest improves"]
    M -->|"re-spending chain weakens"| G["GDP ends up lower than forecast"]
    G -->|"less tax revenue, more support spending"| PB
    G -->|"smaller bottom number"| D["Debt ratio"]
    PB -->|"less new borrowing"| D
    D -->|"lenders grow worried"| R["Interest rate"]
    R -->|"bigger interest bill"| D
    M --> W["People pay through prices, wages, services, asset values"]
```

The **primary balance** $pb$ is revenue minus spending, leaving interest out. A positive number is a surplus. The debt ratio $d$ then moves like this:

$$
d_{\text{this year}} = d_{\text{last year}} \times \frac{1+r}{1+g} - pb
$$

Here $r$ is the interest rate on the debt and $g$ is GDP growth. Both include inflation.

#### The seven-step routine

| Step | Action | Why it matters |
| --- | --- | --- |
| 1 | Pull out $d$, $r$, $g$, $pb$ and each measure | These are the claim's moving parts |
| 2 | Reproduce the plan's path | Catches arithmetic or hidden assumptions |
| 3 | Stress growth (and $r$) | The plan may ignore its own drag on GDP |
| 4 | Compare with no plan | "Debt rose" does not prove "the plan made it rise" |
| 5 | Trace each measure to who pays | Legal labels mislead |
| 6 | Find what breaks first | A good average can hide an early crisis |
| 7 | Give a verdict and what would overturn it | Keeps the judgment testable |

#### Worked example: the Republic of Lorvia (invented)

**The plan.** Debt is 100% of GDP, $r = 5\%$, and forecast growth is 4% a year. Today's primary balance is −2% of GDP. Measures worth 4% of GDP will turn it into +2%:

- a payroll tax on employers (1% of GDP)
- removal of a fuel subsidy (1.5%)
- a cut in public investment, such as roads and water pipes (1.5%)

The government says, "Debt will fall, and households pay nothing new in tax." A footnote shows the growth forecast assumes the measures do not slow the economy.

**Steps 1–2: reproduce the claim.** In year 1, $100 \times 1.05/1.04 - 2 = 98.96$. Repeating this gives 97.91, then **96.86**. The arithmetic is correct. The question is the assumption behind it.

**Step 3: stress it.** The **fiscal multiplier** $m$ is how much GDP falls for each 1 unit of budget tightening. For a plan of size $F$:

$$
g_{\text{stress}} \approx g_{\text{plan}} - m \times F
$$

$$
pb_{\text{stress}} = pb_{\text{plan}} - b \times m \times F
$$

The letter $b$ is the share of each unit of lost GDP that the budget loses, through weaker tax receipts and more support spending. Take $b = 0.4$.

Why try more than one $m$? Its size depends on conditions. It tends to be larger when there are many idle workers, the central bank cannot cut interest rates, or trading partners are cutting too.

- **Mild** ($m=0.5$): year-1 growth is $4 - 2 = 2\%$, and $pb = 2 - 0.8 = 1.2$. Assume growth of 3% afterwards.
- **Harsh** ($m=1.2$): year-1 growth is $4 - 4.8 = -0.8\%$, and $pb = 2 - 1.92 \approx 0.1$. Assume growth of 2% afterwards.

**Step 4: compare with no plan**, where $pb$ stays at −2 and growth at 4%.

| Debt ratio (% of GDP) | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Plan's claim | 99.0 | 97.9 | **96.9** |
| Mild stress | 101.7 | 102.5 | **103.3** |
| Harsh stress | 105.8 | 108.8 | **111.9** |
| No plan | 103.0 | 106.0 | **109.0** |

The mild case fails the promise but still beats no plan. The harsh case is *worse* than no plan over these three years. That does not show it stays worse later, because a recovery could let the stronger primary balance take effect.

You can also ask what growth would just hold the ratio flat:

$$
g^* = \frac{d(1+r)}{d+pb} - 1
$$

With the plan's $pb=2$, growth must be about 2.9%. With the harsh case's $pb=0.1$, it must be about 4.9%.

**Step 5: trace the burden.** **Economic incidence** means who ends up poorer after prices, wages and behaviour adjust.

| Measure | Legal or visible target | Likely bearer and reason | Evidence that would change the call |
| --- | --- | --- | --- |
| Employer payroll tax | Employers | Over time, largely workers through slower pay rises, if they have fewer ways out than employers. At first, employers or job seekers, if pay is slow to change | Pay keeps pace with that of similar untaxed workers, and hiring holds |
| Fuel subsidy removal | The government's own budget | Fuel users and buyers of transported goods. Poor households may lose a larger share of income even if rich ones lose more cash | Pump and transport prices barely move |
| Investment cut | Nobody gets a bill | Construction workers now, and later users of roads and water | The cancelled projects had benefits below their costs |

So "households pay nothing new" is false in substance. None of the three is billed to households as a new tax, yet households can bear all three.

**Step 6: what breaks first.** The earliest weak point is the growth assumption. Even mild drag turns a falling ratio into a rising one. Watch first-year GDP and tax receipts.

**Step 7: the burden-and-risk verdict.**

> Lorvia's promised fall in debt is not robust. Workers and fuel-dependent households probably carry much of the cost, with future users paying for lost investment. The growth forecast breaks first. I would revise this if output and tax receipts stayed near forecast after the measures began.

A better design might phase in the measures, protect worthwhile investment and send targeted cash to poorer households. That cash has a cost, so the plan would need to be recalculated.

### Faded Example

**The Republic of Tessa (invented).** Debt is 80% of GDP, $r=6\%$ and forecast growth is 5%. A plan moves $pb$ from −2 to +1 using:

- a higher corporate income tax (1.5% of GDP)
- a public-sector pay freeze (1.5%)

The forecast assumes no drag. A quarter of the debt must be repaid next year, and it is owed in foreign currency. Stress with $m=1$ and $b=0.4$.

The plan's year-1 ratio is $80 \times 1.06/1.05 - 1 = 79.8$.

> [!question] Fill the missing steps
>
> 1. Stressed growth = ?
> 2. Stressed primary balance = ?
> 3. Stressed year-1 ratio, and the no-plan ratio = ?
> 4. Who bears each measure?
> 5. What breaks first?
> 6. Write your verdict in three or four sentences.

> [!check]- Answer & Why
>
> 1. $5 - 1 \times 3 = 2\%$. The plan left out the drag, so subtract it.
> 2. $1 - 0.4 \times 3 = -0.2$. The expected surplus becomes a small deficit.
> 3. Stressed: $80 \times 1.06/1.02 + 0.2 = 83.3$. No plan: $80 \times 1.06/1.05 + 2 = 82.8$. In year 1, the stressed plan is slightly worse than no plan.
> 4. The corporate tax is shared among owners, workers and customers. If investment can easily move abroad, more may fall on workers over time. The pay freeze falls on public employees, whose pay buys less if prices rise.
> 5. **Refinancing** is the most dangerous early point. The country must find new loans to repay the old ones. A weaker ratio may raise $r$ or stop lenders altogether. A fall in the currency would also make the foreign debt larger in local money.
> 6. "The promised fall disappears under stress. Public workers pay directly, while the corporate tax is split among owners, workers and customers. Next year's foreign-currency repayment is the likely first break. Secured refinancing at an affordable rate would lower that concern."

### Boundary Conditions & Failure Modes

| When the routine can mislead | What to do |
| --- | --- |
| The forecast already includes some drag | Subtract only the *extra* drag: $(m_{\text{stress}} - m_{\text{plan}}) \times F$. Otherwise you count it twice |
| The multiplier is uncertain | Report a range and state where the verdict flips |
| A credible plan lowers borrowing costs, or exports boom | Run a favourable case too. A stress test should be demanding, not rigged |
| Nobody will lend without a plan | "No plan at unchanged $r$" is not a real option. Compare with restructuring, inflation or abrupt forced cuts |
| The government borrows in its own currency | A central bank may ease a cash shortage, but inflation and exchange-rate losses can follow |
| Debt is hidden outside the budget | Add guarantees and other possible bills, called **contingent liabilities** |
| The horizon is short | Separate the first-year result from the longer-run result |

A falling ratio also does not settle whether a plan is good. It can improve the debt figure while lowering people's incomes. Say both.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: judge this plan  
> A country has debt of 120% of GDP, $r=4\%$ and forecast growth of 4%. Its plan moves $pb$ from −1 to +2 by raising VAT, a sales tax collected by businesses (2% of GDP), and cutting public investment (1%). The government says, "Businesses pay the VAT."
>
> The forecast assumes no drag. Domestic banks hold most of the debt. The government has guaranteed a loan worth 15% of GDP to a state power company. The loan falls due in eight months, and the company cannot pay.
>
> Using $m=1$ and $b=0.4$, give the year-1 ratios, the growth needed to hold debt flat under stress, the burden, the first break and your verdict.

> [!check]- Answer & Why  
> **Ratios**
>
> - Plan: $120 \times 1.04/1.04 - 2 = 118$
> - Stress: growth is 1% and $pb=0.8$, so $120 \times 1.04/1.01 - 0.8 = 122.8$
> - No plan: $120 \times 1.04/1.04 + 1 = 121$
>
> **Growth needed:** $124.8/120.8 - 1 \approx 3.3\%$, well above the stressed 1%.
>
> **Burden:** much of the VAT is likely to reach shoppers through higher prices, though the share depends on demand, supply and competition. Households that spend most of their income feel it more heavily. The investment cut falls on construction workers and future users.
>
> **First break:** the guarantee. It is due soon and could lift the stressed ratio to about $122.8 + 15 = 137.8$. This debt jump never appears in the planned yearly deficit.
>
> **If it leads toward default:** losses may hit domestic banks, then potentially depositors, borrowers or taxpayers who fund a rescue.
>
> **Verdict:** the plan is not robust. A credible, funded solution for the power company, together with output holding near forecast, would change the assessment.

> [!question] Transfer: a city, not a country  
> A city raises its property tax rate by 20% and delays water-pipe maintenance. The tax now brings in $200 million. The plan assumes the taxable property base grows 3% a year and says, "Only landlords pay."
>
> The base has actually shrunk 1% a year recently. Households and firms can move to nearby suburbs. Debt payments funded by this tax will be $250 million in year 3.
>
> Judge the plan.

> [!check]- Answer & Why  
> **Stress the base.** With the higher rate, starting revenue would be $240 million if nothing else changed.
>
| Yearly change in base | Year-3 revenue | Against $250 million due |
| --- | --- | --- |
| +3% (plan) | $262 million | $12 million spare |
| −1% (recent trend) | $233 million | $17 million short |
| −3% (more people leave) | $219 million | $31 million short |
>
> **Burden:** "Only landlords" is unproven. Current owners may take a one-time fall in property value, especially on land, which cannot move. Over time, some tax on buildings may reach tenants through reduced supply and higher rents. If people can easily leave, rent increases are harder to impose. Delayed maintenance burdens residents through failures and larger repair bills later.
>
> **First break:** the tax base. Higher taxes and worse services can drive people away, which shrinks revenue and invites further tax rises. This is the shrinking tax-base spiral.
>
> **Verdict:** reject the revenue promise as stated. Stable property values, residents and businesses after the change would weaken this judgment.
>
> **Why the method transfers:** you still test the growth assumption, trace the true bearer and locate the failure. You do not need to force a national multiplier onto a city budget.

### Retention Anchors

**Decision triggers**

| When you hear | Ask |
| --- | --- |
| "Debt will fall" | At what growth and interest rate? |
| "The cuts will not hurt growth" | What happens if they do? |
| "Companies will pay" | Which owners, workers or customers? |
| "Debt rose, so the plan failed" | What would have happened without it? |
| "The average forecast is affordable" | What repayment or guarantee comes due first? |

**Invariants**

- Debt ratio and debt amount are different things.
- A legal payer is a starting clue, not an incidence result.
- Every verdict needs a comparison and evidence that could overturn it.

**Error traps**

- Taking the plan's growth forecast as given.
- Assuming budget cuts always reduce the debt ratio, or always raise it.
- Counting the multiplier drag twice.
- Forgetting that investment cuts and delayed maintenance have bearers even without a tax bill.

**The line to remember:** replay, stress, compare, trace, break, judge.

## Chapter 6 Synthesis: Austerity, Default, and Who Bears Adjustment

**The chapter in one line:** a government that must adjust can change its budget, rewrite its debts or let prices erode them. Each route has a size, a path and people who bear it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Debt pressure"] --> C["Consolidation: size, pace, mix"]
    A --> D["Restructuring"]
    A --> E["Surprise inflation"]

    C --> P["Direct gain in primary balance p"]
    C --> M["GDP falls, sized by the multiplier"]
    C --> I["Public investment cut"]
    C --> W["People: workers, owners, savers, taxpayers, service users"]

    M --> F["Lost revenue weakens p"]
    M --> G["GDP growth g"]
    I --> L["Later bills or weaker services"]
    L --> W

    X["Outside forces: exports, currency, lending conditions"] --> G
    X --> R["Interest rate r"]
    C -.-> K["Credibility"]
    K -. "may lower" .-> R

    P --> DR["Debt-to-GDP path"]
    F --> DR
    G --> DR
    R --> DR

    D --> J["Write-down, shown in j"]
    J --> DR
    D --> H["Holders lose"]
    E --> H
    E --> G
    D -. "may raise future" .-> R
    H --> W
    H --> B["Bank rescue or less lending"]
    B -->|"rescue adds debt"| DR
    B -->|"less lending"| G
```

### Side-by-Side Discrimination Table

A simple version of the debt path: **d(new) = d(old) × (1 + r)/(1 + g) − p + j**, where a write-down makes j negative.

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Debt amount** vs **debt ratio** | Asking how much is owed | Comparing debt with the size of the economy | "We borrowed less, so the ratio fell" |
| **Announced cut S** vs **actual saving S(1 − τm)** | Describing the policy | Estimating the budget gain | Counting lost revenue as if it never happened |
| **Multiplier m** vs **import share m** (same letter, different things) | Measuring how much GDP changes | Measuring how much of each spending round goes abroad | Plugging the import share into 1/(d + τ) |
| **Tax rate t** vs **budget response τ** | Working out leakage in the spending chain | Finding how much the budget loses per unit of lost GDP | Treating them as equal without checking |
| **Year-one effect** vs **multi-year path** | Judging the immediate hit | Asking whether savings build and the GDP loss fades | Calling the final verdict after one year |
| **Before and after** vs **with and without** | Describing what happened | Judging what the policy caused | "Debt rose, so the plan failed" |
| **Face-value cut** vs **haircut** | Tracking recorded debt | Measuring the present value holders lose | Missing losses from later payment or lower interest |
| **Legal payer** vs **economic bearer** | Saying who sends the money | Saying who ends up worse off | "Companies will pay" |
| **Expected** vs **surprise inflation** | It is already priced into interest rates | It was not priced in | "Any inflation wipes out debt" |

### Interleaved Practice Set

The numbers and places below are invented for practice.

> [!question] Problem 1: The minister's 10 billion  
> Isla has GDP of 500 and debt of 600 (both in billions) on its no-cut path. It cuts purchases by 10. Of those purchases, 66% would have been local production. In later rounds, the tax rate is 0.25, the saving share 0.2 and the import share 0.25. Each 1 of lost GDP costs the budget 0.25. Assume no other offsets and no change in interest costs.
>
> The minister says, "Debt falls by 10, so the ratio falls." Check both claims for year one.

> [!check]- Answer & Why  
> **Multiplier**
>
> - c = (1 − 0.25)(1 − 0.2)(1 − 0.25) = 0.45
> - m = 0.66 × 1/(1 − 0.45) = **1.2**
>
> **Budget**
>
> - GDP loss = 1.2 × 10 = 12
> - Lost revenue = 0.25 × 12 = 3
> - Actual saving = 10 − 3 = **7**
>
> **Ratio**
>
> - Without the cut: 600/500 = 120%
> - With the cut: 593/488 = **121.5%**
>
> Debt is lower by 7, not 10, and the ratio is higher. The shortcut agrees: 1/(d + τ) = 1/1.45 = 0.69, and 1.2 is above it.
>
> This does not show the cut fails over several years. Savings may build while the GDP loss fades.

> [!question] Problem 2: "Debt will fall"  
> A plan starts with debt at 100% of GDP. It assumes r = 5%, nominal growth g = 4% and a primary surplus p = 2% of GDP, with j = 0. The growth and surplus forecasts already include the effects of the cuts.
>
> 1. What is next year's ratio?
> 2. What if growth is 0% and the surplus only 1%?
> 3. An analyst subtracts the multiplier effect from the 4% forecast again. What is wrong?
> 4. A large bond falls due in three months. Why does that matter if the yearly forecast looks fine?

> [!check]- Answer & Why
>
> 1. 1.00 × 1.05/1.04 − 0.02 ≈ **99.0%**. The ratio falls slightly.
> 2. 1.00 × 1.05/1.00 − 0.01 = **104%**. The verdict reverses.
> 3. It counts the drag twice. The analyst may argue that the drag was **underestimated**, but should change only the difference and say why.
> 4. A plan can look affordable on average and still fail if the government cannot raise cash when payment is due. Ask who will lend, at what rate, and what guarantee exists.

> [!question] Problem 3: The "free" restructuring  
> A government has bonds with a face value of 100 billion, also worth 100 in present value. After an exchange, face value is 80 and present value is 50. Foreigners hold 60% of the bonds, local banks 30% and local pension funds 10%. The government then borrows 12 to rescue the banks.
>
> A minister says, "Debt fell by 50, and foreigners paid." Size it, find the holders and follow the losses.

> [!check]- Answer & Why  
> **Size**
>
> - Haircut = 1 − 50/100 = **50%**
> - Recorded face value falls by only **20**
> - After borrowing 12 for the rescue, recorded debt is down only **8**, other things equal
>
> **Holders' present-value losses**
>
> - Foreigners: 30
> - Local banks: 15
> - Local pension funds: 5
>
> **People**
>
> - Taxpayers take on the cost of the 12 rescue.
> - Bank owners or borrowers may bear losses the rescue does not cover.
> - Pensioners, contributors or taxpayers bear the pension loss, depending on who fills the gap.
>
> **What comes next:** borrowing may become dearer and harder. Do not simply add the rescue to the 50 as a second loss to the country, since it partly moves the banks' loss onto taxpayers.

> [!question] Problem 4: No new tax, no sacrifice?  
> A government freezes public wages in money terms. Inflation was expected to be 3% but turns out to be 10%. Savers hold one-year, home-currency bonds paying a fixed 5%. The government also owes dollar debt, and the local price of a dollar rises 10%.
>
> Who loses, and does inflation solve the debt problem?

> [!check]- Answer & Why
>
> - **Public workers:** their pay buys about 9.1% less (1/1.10 − 1).
> - **Bondholders:** they expected a real return of about +1.9% (1.05/1.03 − 1). They get about −4.5% (1.05/1.10 − 1).
> - **Government:** the fixed home-currency debt is easier to carry if its revenue and nominal GDP rise with prices.
> - **Dollar debt:** its local-currency value rises 10%, so inflation does not erode it in the same way.
>
> No new tax was passed, but people still paid. The overall effect on the ratio depends on the mix of debt, real growth and what lenders charge when they next lend.

### Novel Transfer Challenge

> [!question] The port city with no money press  
> Puerto Alon is a city that uses the national currency. Its local GDP is 1,000 million and its debt is 500 million. It must close a 40 million gap, and a bond payment is due in nine months.
>
> Much of its spending leaks outside the city. Its estimated multiplier for spending cuts is 0.5 to 0.9, and each 1 of lost local GDP costs the city 0.08 in revenue.
>
> - **Plan A:** delay water-pipe maintenance to save 40. Engineers estimate this adds repair costs worth 70 today.
> - **Plan B:** add a property surcharge raising 40. Many homes are rented, and few new ones can be built soon.
> - **Plan C:** delay and reduce bond payments. A local teachers' retirement fund holds 70% of the bonds.
>
> The mayor says, "A is painless, B falls on landlords and C falls on banks." Judge the three plans. What would change your answer?

> [!check]- Answer & Why  
> **Replay and stress Plan A.** Take the high multiplier, 0.9:
>
> - GDP loss = 36
> - Revenue loss = 2.9
> - Actual saving = 37.1
> - Debt ratio = 462.9/964 ≈ 48.0%, compared with 50% without the cut
>
> The threshold is 1/(0.50 + 0.08) ≈ 1.72, far above the estimated range. So the year-one ratio falls, unlike in Problem 1.
>
> **Compare.** A lower ratio does not make A a good plan. It saves 40 now and creates costs worth 70, a net loss of 30 before counting disrupted water service.
>
> **Trace.**
>
> - **A:** water users and future taxpayers bear the cost.
> - **B:** with few new homes possible soon, owners may carry much of the surcharge at first. Renters may carry more over time or if they have few alternatives.
> - **C:** the claim about banks is mostly wrong. Teachers, retirees, contributors or taxpayers may bear much of the loss.
>
> **Break the causal chain.** City tools are limited: it cannot create the national currency or set its exchange rate. Restructuring may also make the next loan dearer. National aid would change the picture.
>
> **Judge.** One defensible choice is B, with relief for low-income renters or households, while protecting essential maintenance. Arrange bridge finance if the surcharge arrives after the bond is due.
>
> **What could overturn it:**
>
> - Evidence that renters bear most of the surcharge and relief cannot reach them.
> - Collections that fall well short of 40.
> - No available bridge finance, making a negotiated payment delay necessary.
> - Better engineering evidence that some maintenance can safely wait.


# Divergent Development and Growth Traps

## Similar Start, Different Finish

## Similar Start, Different Finish

### Advance Organizer

So far you have judged single taxes, budgets and debts. This chapter asks a bigger question: **why do some economies pull far ahead of others over decades?**

It matters for policy. A minister who says "copy what that rich country did" is making a claim about *cause*. This unit gives you three tools for testing it:

1. **Income per person**, to measure the gap.
2. **Economic divergence**, to say whether the gap grew.
3. **Rival explanations**, to ask what else could have produced it.

It builds on two earlier ideas: GDP as total income, and asking "compared to what?"

> [!question] Entry Prediction  
> Around 1960, South Korea and the Philippines looked broadly similar in income. Today South Korea is far richer.
>
> Write down the **one cause** you would bet on. Then write **one fact** that would make you drop that bet.

> [!check]- Answer & Why  
> There is no settled single answer. Common bets are culture, schooling, who owned the farmland, selling factory goods abroad, and politics. The second sentence you wrote matters more than the first. If no fact could make you drop your bet, you have a belief you are not yet testing.

---

### Intuition to Formalism

#### Concrete: two places

Picture two invented economies. Early on, both have rice fields and small workshops. Decades later, one is crowded with factories shipping goods abroad. The other still produces much the same mix of things.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Four landscape panels. The top two show similar fields and small workshops. Below, one economy is filled with export factories and a container port, while the other looks much as it did before.](Attachments/ch07_it01_v1.jpg)
*Invented economies: similar starting scenes, very different later ones. The picture shows the puzzle, not its cause.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

The picture is a simplification. Real economies that fell behind, the Philippines included, still changed a lot. And a landscape cannot tell you how much each person earns.

#### Representational: measure the gap

A large country can have a large GDP simply because it has many people. So we divide.

**Income per person** is total GDP divided by the number of people:

$$
\text{income per person} = \frac{\text{GDP}}{\text{population}}
$$

Use *real* GDP (inflation removed) so that rising prices do not look like rising income. It is an average, so it does not tell you who receives the income.

**Worked example (invented numbers)**

|  | Economy A, start | Economy A, later | Economy B, start | Economy B, later |
| --- | --- | --- | --- | --- |
| Real GDP | $50 billion | $400 billion | $60 billion | $180 billion |
| People | 25 million | 50 million | 30 million | 60 million |
| **Income per person** | **$2,000** | **$8,000** | **$2,000** | **$3,000** |

- **Step 1: divide each GDP by its population.** This removes the effect of country size. B started with *more* total GDP, yet the same income per person.
- **Step 2: take the ratio, richer over poorer.** At the start it is $2{,}000/2{,}000 = 1$. Later it is $8{,}000/3{,}000 \approx 2.67$. A ratio compares the two on the same footing at each date.
- **Step 3: compare the two ratios.** It rose from 1 to 2.67, so the economies moved apart.

That moving apart is **economic divergence**: the ratio of the richer income per person to the poorer one rises over time. (You can also track the gap in dollars. The two measures can disagree, so this course uses the ratio unless it says otherwise.)

**Your turn (faded example)**

> [!question] Fill the blanks  
> Economy C: GDP goes from $90 billion with 30 million people to $480 billion with 40 million.  
> Economy D: GDP goes from $40 billion with 10 million people to $75 billion with 15 million.
>
> C: ___ → ___ per person. D: ___ → ___ per person. Richer/poorer ratio: ___ → ___. Divergence?

> [!check]- Answer & Why  
> C: $3,000 → $12,000. D: $4,000 → $5,000. The ratio goes from $4{,}000/3{,}000 \approx 1.33$ (D ahead) to $12{,}000/5{,}000 = 2.4$ (C ahead).
>
> Yes, this is divergence, and the leader also changed. Note that D's total GDP rose by almost 88%, but income per person rose only 25%, because its population grew by half.

#### The real case

- South Korea's income per person in 1960 was about $1,027 after removing inflation. The Philippines' was about $1,124. [perc.tamu.edu](https://perc.tamu.edu/blog/2024/07/s-korea-mexico.html)[fred.stlouisfed.org](https://fred.stlouisfed.org/data/NYGDPPCAPKDPHL)
- By 2024, South Korea's was about $37,048 and the Philippines' about $3,925. [theglobaleconomy](https://www.theglobaleconomy.com/South-Korea/GDP_per_capita_constant_dollars/)[jp.tradingeconomics.com](https://jp.tradingeconomics.com/philippines/gdp-per-capita)

|  | Korea ÷ Philippines | Korea's multiple since 1960 | Philippines' multiple |
| --- | --- | --- | --- |
| 1960 | about 0.9 | 1 | 1 |
| 2024 | about 9.4 | about 36 | about 3.5 |

By compounding, that is roughly 5.8% a year for Korea against 2% for the Philippines. These are World Bank-based figures in US dollars, taken from separate pages, so treat them as close estimates.

The measure affects the "similar start." In 1960 dollars, without the inflation adjustment, the Philippines shows about $270 per person and Korea about $159. Either way, Korea did not start clearly ahead. [georank](https://georank.org/covid/philippines/south-korea)

#### Abstract: the rule

**Rival explanations** are different causal stories that could each produce the same gap. To separate them, ask what each story says you *should* see.

A story gains support when it passes more of these checks than its rivals. Passing them still falls short of proof.

---

### First-Principles Mechanism & Misconceptions

#### Why one comparison cannot settle it

Korea and the Philippines differed in *many* ways at once. There is one outcome gap and many differences, so several stories fit it equally well. To tell them apart you need more variation: other countries, other periods, or regions inside one country. This is the "compared to what?" question, asked once for each story.

| Rival story | What fits it | What complicates it |
| --- | --- | --- |
| Farmland ownership | Korea's sweeping land reform broke up the large landowners; Philippine efforts largely failed [sinonk](https://sinonk.com/2017/06/12/yongusil-92-a-new-perspective-on-the-evolution-of-south-koreas-developmental-state/) | Need other places that redistributed land but did not take off |
| Selling factory goods abroad | After 1961, Korea's government added strong incentives to export [library.unt.edu](https://webarchive.library.unt.edu/eot2008/20080917203418/https://www.cbo.gov/ftpdocs/43xx/doc4306/1997doc10-Entire.pdf) | Why could Korean firms respond so strongly? |
| Schooling | Schooled workers may help factories | Robert Lucas's 1993 comparison found broadly similar school attendance around 1960, with more Filipinos in college |
| Rule without free elections | The Marcos years ended in a debt crisis | Korea was also ruled that way for long periods, while growing fast |

No row wins outright. The stories may also **work together**. For example, land reform may have helped spread schooling, which later helped exporters. `[Inference]` That chain is plausible and argued by some researchers, but this comparison alone does not prove it.

#### Misconception 1: "One factor explains it"

> [!question] Predict  
> "Culture explains why South Korea became rich." Name a comparison that tests this.

> [!check]- Answer & Why  
> **Refute:** North and South Korea shared a language and a long cultural history, yet their incomes later moved very far apart. Shared culture cannot by itself explain a gap between them.
>
> **Repair:** culture may still matter *together with* other things. "Not sufficient alone" is different from "irrelevant."

The same test applies to a single policy. A **tariff** is a tax on imports. Both Korea and many Latin American economies used high tariffs in some periods. So "it had tariffs" cannot by itself explain why one grew faster, and it gives no guarantee that protecting local firms will make them competitive. You would have to compare *what else* came with the tariffs.

#### Misconception 2: "Resource wealth guarantees prosperity"

> [!question] Predict  
> Two African countries both have diamonds. Should they end up similarly rich?

> [!check]- Answer & Why  
> **Refute:** no. Botswana and Sierra Leone are Africa's two main diamond exporters. Botswana is judged to have used the revenue to develop, while Sierra Leone had very low development alongside a long civil war.  
> [unctad](https://unctad.org/node/15845)  
> **Repair:** a resource is a possible source of income. What it does for people depends on who captures the money, how it is spent and whether fighting breaks out over it. It guarantees neither wealth nor poverty.

---

### Contrasting Cases

#### Case 1: Latin America and East Asia

- In 1950, Latin America's average income per person was over two and a half times East Asia's, leaving out China and Japan. By the early 2000s the positions had reversed. [imf](https://imf.org/external/pubs/ft/fandd/2006/06/elson.htm)
- Within that story, Mexico's income per person was about four times Korea's in 1960, and Korea passed it in 1988. [perc.tamu.edu](https://perc.tamu.edu/blog/2024/07/s-korea-mexico.html)

A popular story blames Latin America's 1980s debt crisis: dollar debts, higher interest costs and lenders refusing to roll loans over. Test the **timing**. From 1960 to 1980, output per working-age person rose 247% in Korea and 97% in Mexico. The growth gap existed *before* the crisis, so the crisis cannot be the whole story. It can still explain part of the later stall. [perc.tamu.edu](https://perc.tamu.edu/blog/2024/07/s-korea-mexico.html)

A second check: Korea had its own financial crisis in 1997 and resumed growth quickly. A crisis does not always produce the same long-run result.

#### Case 2: Botswana and other resource exporters

- Botswana had income of about $70 a year per person at independence in 1966, and it then grew about 7% a year per person up to 1999. [documents1.worldbank.org](https://documents1.worldbank.org/curated/pt/304221468001788072/930107812_201408253094647/additional/634310PUB0Yes0061512B09780821387450.pdf)
- Growth per person slowed to about 2% over 1991–2006. Success in one period does not lock in the next. [blogstest.lse.ac.uk](https://blogstest.lse.ac.uk/africaatlse/?p=9280)

| Rival story for Botswana vs. Sierra Leone | Evidence that would help separate it |
| --- | --- |
| Leaders were limited in how they could use public money | Records of diamond revenue: where did it go, and who could block misuse? |
| The diamonds differ: Sierra Leone's lie in riverbeds that individuals can dig; Botswana's mainly need large mines | Do easily dug resources go with more fighting in other countries too? |
| History and timing: Sierra Leone mined decades earlier | What did each government look like *before* diamond money arrived? |

#### Non-example: a wider dollar gap with no divergence in ratio

|  | Start | Later |
| --- | --- | --- |
| Richer economy | $4,000 | $8,000 |
| Poorer economy | $2,000 | $4,000 |
| Dollar gap | $2,000 | $4,000 |
| Ratio | 2 | 2 |

Both doubled. The dollar gap grew, but the ratio did not, so this is **not** divergence as defined here.

---

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why can't a comparison of just two countries usually identify a single cause?

> [!check]- Answer & Why  
> The two differ in many ways but show only one outcome gap, so several stories fit it. You need extra evidence (other countries, timing, changes within a country) in which the suspected factors vary separately.

> [!question] 2. Discrimination  
> Pair P goes from $1,000 and $2,000 to $3,000 and $6,000. Pair Q goes from $5,000 and $5,500 to $8,000 and $16,000. Which pair diverged?

> [!check]- Answer & Why  
> Only Q: its ratio rose from 1.1 to 2. P's ratio stayed at 2, even though its dollar gap rose from $1,000 to $3,000.

> [!question] 3. New case  
> A government has just found large lithium deposits. An adviser says, "Botswana proves minerals make countries rich. Borrow heavily now against future sales." Give your judgment, one rival story for Botswana's success and one piece of evidence you would demand.

> [!check]- Answer & Why  
> **Judgment:** the claim does not follow. Sierra Leone had diamonds without the same result.
>
> **Rival story (any one):** limits on leaders' use of money, the kind of deposit, or the political situation before mining.
>
> **Evidence:** for example, who controls the revenue and whether spending can be checked.
>
> **Debt risk:** lithium prices can fall. That shrinks the income meant to repay the loans, especially dangerous if the debt is in foreign currency and must be rolled over soon.

> [!question] 4. Spiral link: "compared to what?"  
> "Korea pushed exports and grew fast, so the export push caused all of its growth." What is the missing comparison?

> [!check]- Answer & Why  
> The missing item is the counterfactual baseline: how Korea would have grown *without* the push, with everything else the same. We cannot observe it. We can approximate it with similar economies, earlier periods or parts of the economy the policy did not reach. "All of its growth" claims more than this evidence can support.

---

### Retention Anchors

**Primitives**

- Income per person = real GDP ÷ population. It is an average.
- Economic divergence = the richer/poorer ratio of income per person rises.
- Rival explanations = several causal stories that fit the same gap.

**Causal edges**

- Many differences + one gap → the cause is not identified.
- Each story → a prediction → evidence that can weaken it.
- Four checks: timing, same ingredient elsewhere, same result without it, path change after the ingredient changed.

**Refuted**

- "One factor explains divergence." A factor can matter without being enough alone.
- "Resources guarantee prosperity." Compare Botswana with Sierra Leone.

**Sources:** [Texas A&M PERC: Korea and Mexico](https://perc.tamu.edu/blog/2024/07/s-korea-mexico.html) · [FRED: Philippines income per person](https://fred.stlouisfed.org/data/NYGDPPCAPKDPHL) · [Trading Economics: Philippines](https://jp.tradingeconomics.com/philippines/gdp-per-capita) · [TheGlobalEconomy: South Korea](https://www.theglobaleconomy.com/South-Korea/GDP_per_capita_constant_dollars/) · [GeoRank: Korea and Philippines](https://georank.org/covid/philippines/south-korea) · [IMF Finance & Development](https://imf.org/external/pubs/ft/fandd/2006/06/elson.htm) · [CBO memorandum](https://webarchive.library.unt.edu/eot2008/20080917203418/https://www.cbo.gov/ftpdocs/43xx/doc4306/1997doc10-Entire.pdf) · [You Jong-sung on land reform](https://sinonk.com/2017/06/12/yongusil-92-a-new-perspective-on-the-evolution-of-south-koreas-developmental-state/) · [World Bank: Botswana](https://documents1.worldbank.org/curated/pt/304221468001788072/930107812_201408253094647/additional/634310PUB0Yes0061512B09780821387450.pdf) · [LSE Africa blog](https://blogstest.lse.ac.uk/africaatlse/?p=9280) · [UNCTAD: diamonds](https://unctad.org/node/15845)

## Tractors, Skills, and Diminishing Returns

## Tractors, Skills, and Diminishing Returns

### Advance Organizer

In **Similar Start, Different Finish**, you saw that places with similar income per person can end up far apart, and that several rival explanations compete to say why.

This unit tests the simplest one: **"The winners just bought more machines."**

Two plain terms come first:

- **Capital** means things people have made that help produce other things, such as tractors, ovens, roads and factory buildings.
- **Investment** means using some of today's income to add capital instead of consuming it now.

Capital is a *stock* (how many tractors you have). Investment is a *flow* (how many you add this year).

This matters for judging public budgets. A plan that says "borrow, build, and growth will repay it" depends on how much extra output the next round of building really delivers.

> [!question] Entry Prediction  
> A farm has 4 workers and a fixed piece of land. With no tractor, it harvests 40 tonnes of rice a year. With 1 tractor, it harvests 70 tonnes.
>
> What will it harvest with 5 tractors? Write down a number and your reason.

> [!check]- Answer & Why  
> A tempting answer is $40 + (5 \times 30) = 190$ tonnes. That assumes every tractor does as much as the first.
>
> On the farm below, the harvest is only **110 tonnes**. The land and workers did not increase, so later tractors have less useful work to do.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete farm

The **first tractor** takes over the slowest, most exhausting job: ploughing. The **second** helps with hauling and with fields that were planted late. By the **fifth**, there are more tractors than workers to drive them. It mostly serves as a spare.

#### Step 2: The table and the picture

The last two columns show the same farm using a **better method**: a planting and machine-sharing schedule that cuts idle time and crop losses. These are illustrative numbers.

| Tractors | Harvest, old method (t) | Gain from this tractor | Harvest, better method (t) | Gain from this tractor |
| --- | --- | --- | --- | --- |
| 0 | 40 | n/a | 60 | n/a |
| 1 | 70 | +30 | 105 | +45 |
| 2 | 90 | +20 | 135 | +30 |
| 3 | 102 | +12 | 153 | +18 |
| 4 | 108 | +6 | 162 | +9 |
| 5 | 110 | +2 | 165 | +3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 340" role="img" aria-label="Tractors and harvest (svg_diagram)" style="max-width:100%;height:auto">  
<title>Tractors and harvest (svg_diagram)</title>  
<line x1="60" y1="290" x2="430" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="25" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,232 132,189 204,160 276,143 348,134 420,131" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<polyline points="60,203 132,138 204,95 276,69 348,56 420,52" fill="none" stroke="`#f59e0b`" stroke-width="3" stroke-dasharray="8 4" />  
<line x1="276" y1="139" x2="276" y2="78" stroke="currentColor" stroke-width="1.5" />  
<polygon points="276,72 271,83 281,83" fill="currentColor" />  
<text x="283" y="108" font-size="12" fill="currentColor">better method:</text>  
<text x="283" y="123" font-size="12" fill="currentColor">same tractors, more rice</text>  
<text x="430" y="50" font-size="13" fill="currentColor">Better method</text>  
<text x="430" y="135" font-size="13" fill="currentColor">Old method</text>  
<text x="56" y="307" font-size="12" fill="currentColor">0</text>  
<text x="128" y="307" font-size="12" fill="currentColor">1</text>  
<text x="200" y="307" font-size="12" fill="currentColor">2</text>  
<text x="272" y="307" font-size="12" fill="currentColor">3</text>  
<text x="344" y="307" font-size="12" fill="currentColor">4</text>  
<text x="416" y="307" font-size="12" fill="currentColor">5</text>  
<text x="210" y="330" font-size="13" fill="currentColor">Tractors</text>  
<text x="8" y="18" font-size="13" fill="currentColor">Harvest (tonnes)</text>  
<text x="30" y="236" font-size="12" fill="currentColor">40</text>  
<text x="30" y="207" font-size="12" fill="currentColor">60</text>  
</svg>

*Each curve flattens as tractors are added. A better method lifts the whole curve.*

#### Step 3: The abstract rule

Let $Y$ be output, $K$ the amount of capital, and $f(K)$ the harvest that $K$ tractors give under the old method, with workers and land fixed. Let $A$ measure how good the method is.

$$
Y = A \times f(K)
$$

Check it by plugging in. With 3 tractors, $f(3)=102$. The old method has $A = 1$, so $Y = 102$. The better method has $A = 1.5$, so $Y = 153$.

The three new ideas are:

1. **Capital accumulation:** the capital stock grows over time because new investment exceeds wear and tear.
2. **Diminishing returns:** when you keep adding *one* input while the others and the method stay fixed, each extra unit eventually adds less output than the one before.
3. **Productivity:** how much output you get from a given set of workers, land and tools. Here, that is $A$.

#### Worked example: how many tractors should the farm use?

Suppose each tractor costs the equivalent of **8 tonnes of rice a year**. This covers fuel, repairs, wear, and what the money could have earned elsewhere. The farm uses the old method.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Judge one more tractor at a time | Gains: 30, 20, 12, 6, 2 | The decision is about the *next* tractor, not the average one |
| 2. Compare each gain with its cost | 30, 20 and 12 exceed 8 | These tractors add more than they use up |
| 3. Stop when the gain falls short | The 4th adds 6, which is below 8 | It raises the harvest but leaves the farm 2 tonnes worse off |
| 4. State the result against doing nothing | 3 tractors: $102 - 24 = 78$ tonnes net, compared with 40 | The baseline is the same farm without tractors |

Notice that **more output is not the same as a worthwhile investment**.

> [!question] Your turn (faded example)  
> Now the farm uses the better method. A tractor still costs 8 tonnes a year. How many tractors should it use, and what is its harvest net of tractor costs?

> [!check]- Answer & Why  
> **4 tractors.** The 4th now adds 9 tonnes, which exceeds 8. The 5th adds only 3.
>
> Net harvest is $162 - (4 \times 8) = 130$ tonnes.
>
> Better methods do two things here. They raise output from the tractors already owned, and they make one more tractor worth buying. So productivity and investment can reinforce each other.

### First-Principles Mechanism & Misconceptions

#### Why do the gains fade?

A tractor does not produce rice by itself. It needs a driver, land and time. When those partners are fixed, the most valuable jobs get done first. Each new tractor is left with a less valuable job, and finally with almost none.

#### Why does buying machines alone run out of steam?

Machines wear out. Suppose the farm buys 1 tractor every year, and each year one fifth of its fleet wears out. Read fractions of a tractor as shares of working capacity.

$$
K_{\text{next}} = K_{\text{now}} + 1 - 0.2 \times K_{\text{now}}
$$

| Years passed | 0 | 1 | 2 | 3 | 5 | 10 | Very many |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fleet (tractors) | 0 | 1.0 | 1.8 | 2.4 | 3.4 | 4.5 | Approaches 5 |

At 5 tractors, wear is $0.2 \times 5 = 1$ per year. The whole yearly purchase just replaces what broke. Accumulation has stopped, even though investment continues.

(This farm buys by habit so you can see the mechanics. The worked example showed that stopping at 3 would pay better.)

```mermaid
flowchart LR
    I["Investment this year"] -->|adds to| K["Capital stock"]
    K -->|bigger stock, more wear| W["Wear and tear"]
    W -->|subtracts from| K
    K -->|extra gains shrink| Y["Output"]
    Y -->|part set aside| I
    A["Better methods and skills"] -->|more from the same inputs| Y
    A -->|raises payoff of next machine| I
```

#### Misconception 1: "More investment buys proportionally more growth forever"

> [!question] Predict  
> The farm doubles its purchases to 2 tractors a year. Wear is still one fifth of the fleet. Does the long-run harvest double?

> [!check]- Answer & Why  
> **Refute:** The fleet does settle at twice the size, 10 tractors, because $0.2 \times 10 = 2$. But 4 workers can hardly use tractors 6 to 10. If extra tractors add almost nothing, the harvest stays near 110 tonnes. Twice the investment buys nowhere near twice the output.
>
> **Repair:** Investment can raise the *level* of output, and growth can be fast while a capital-poor economy builds up. With methods and other inputs fixed, those gains fade. Growth that lasts needs productivity to keep improving, again and again.

One better method shifts the curve up once. The new curve still flattens.

#### Misconception 2: "Productivity just means working harder"

> [!question] Predict  
> With 3 tractors, the 4 workers supply 2,000 hours a season and harvest 102 tonnes. They then work 2,500 hours and harvest 120 tonnes. Did output per hour rise?

> [!check]- Answer & Why  
> **Refute:** No. It fell from $102{,}000 \div 2{,}000 = 51$ kg per hour to $120{,}000 \div 2{,}500 = 48$ kg. The harvest grew because more work went in.
>
> Compare the better method: the same 2,000 hours yield 153 tonnes, or 76.5 kg per hour.
>
> **Repair:** Productivity is about getting more from what you put in. Better scheduling, better techniques and new skills can do this. Longer or more exhausting days do not by themselves.

**A warning about the word.** News reports often use "productivity" to mean output per worker. That can rise simply because each worker has more machines. On our farm it rises from 10 to 25.5 tonnes per worker when 3 tractors arrive, with no change in method. In this unit, productivity means more output from the *same* workers, land and tools. Economists call this **total factor productivity**.

It is usually estimated as the growth left over after counting the added inputs. Measurement errors therefore end up in it too. Some studies also count skills as a separate input rather than as part of productivity.

### Contrasting Cases

| Case | What changes | What stays fixed | Verdict |
| --- | --- | --- | --- |
| Farm adds tractors | Tractors | Land, workers, method | **Diminishing returns** as gains shrink |
| City keeps adding buses to the same streets | Buses | Road space, method | **Diminishing returns** if each added bus carries fewer extra riders as streets clog |
| City redesigns routes using the same buses and drivers, carrying more riders | Method | Buses, drivers, streets | **Productivity gain** |
| Firm builds an identical second factory with its own land, workers and machines | All inputs | Method | **Not a test of diminishing returns**, since no input was held fixed |
| Drought cuts the harvest | Weather | Tractors and workers | **Not diminishing returns**, which is not caused by an outside shock |

#### Two industrialization histories

- **The Soviet Union** put a very large share of its output into investment. It industrialized quickly, but growth slowed markedly in later decades. A widely cited explanation is that it kept adding capital without enough improvement in how inputs were used. Economists also debate other causes and the quality of the data.
- **South Korea** also invested heavily, while repeatedly adopting better technology and production methods. It sustained rapid growth for decades, then slowed as it became richer. How much came from added inputs and how much from productivity is still debated.

The lesson is not that investment is useless. A high investment rate alone does not tell you whether growth will last. Ask what each new round of capital adds, and whether methods are improving.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain (a) why the fifth tractor adds less than the first, and (b) why a farm that buys the same number every year eventually stops expanding its fleet.

> [!check]- Answer & Why  
> (a) Workers, land and method are fixed. The first tractor gets the most valuable work, and later ones have less left to do.
>
> (b) Wear grows with the size of the fleet. Eventually yearly wear equals yearly purchases, so purchases only replace old machines.
>
> These are two separate forces: one limits what a machine **adds**, and the other limits how many machines a given investment can **maintain**.

> [!question] 2. Discrimination  
> Which shows diminishing returns, and which shows a productivity gain?
>
> A. Two bakers in one kitchen get 100, 180, 230 and 250 loaves from 1, 2, 3 and 4 ovens.  
> B. The bakery opens an identical second shop with its own staff, and output doubles.  
> C. The same bakers and ovens produce 20% more after reordering their tasks, using the same hours and ingredients per loaf.  
> D. A flour shortage cuts output.

> [!check]- Answer & Why  
> **A is diminishing returns.** The gains are 80, 50 and 20, with bakers and kitchen fixed.
>
> **C is a productivity gain.** Better organization produces more from the same workers, ovens and time.
>
> B scales up the whole operation. D is a shortage of an input, not a pattern of shrinking gains from adding one.

> [!question] 3. Novel transfer  
> A finance minister says: "Our last $10 billion of roads and ports raised yearly output by $2 billion. So borrowing $50 billion at 8\% interest will raise yearly output by $10 billion, and will easily pay for itself." The government collects 20% of output as tax. What is wrong with this?

> [!check]- Answer & Why  
> **First, the plan assumes constant returns.** The best routes and port sites are likely to be built first. Later projects may add much less.
>
> **Second, output is not government revenue.** Even if output rose by the full $10 billion, tax revenue would rise by about $2 billion a year. Interest is $0.08 \times 50 = 4$ billion dollars a year. That leaves a $2 billion gap before repaying anything or maintaining the roads.
>
> **Verdict:** The claim that it pays for itself is not supported. Some projects could still be worthwhile. Check each one's extra benefit and cost. The case would improve with evidence of severe transport bottlenecks, high-return projects, or wider productivity gains.

> [!question] 4. Spiral link: Compared to What?  
> Last year a farm had 1 tractor and the old method, and harvested 70 tonnes. This year a public program gives it a second tractor, and the better method also spreads. It harvests 135 tonnes. Officials credit the program with all 65 extra tonnes. Use the table to judge.

> [!check]- Answer & Why  
> The right baseline is **this year without the program**: 1 tractor with the better method, giving 105 tonnes. This assumes the method would have spread anyway.
>
> The second tractor therefore adds $135 - 105 = 30$ tonnes, not 65. The other 35 come from the method.
>
> Also ask whether the farm would have bought the tractor without help. If so, the program's *additional* effect on output could be zero.

### Retention Anchors

**Primitives**

- **Capital accumulation:** investment minus wear changes the capital stock.
- **Diminishing returns:** with other things fixed, extra units of one input eventually add less.
- **Productivity:** more output from the same inputs.

**Causal edges**

- Fixed partners → each added machine finds less useful work.
- Bigger capital stock → more wear to replace.
- Better methods → higher output and a higher payoff from the next machine.
- Ongoing productivity improvement → growth can continue.

**Refuted**

- ✗ "Double the investment, double the growth, forever." ✓ Gains from capital alone fade.
- ✗ "Productivity means working harder." ✓ It means using inputs more effectively.

**One question to carry into any budget:** *What will the next unit of spending add, compared with not spending it, and what keeps that gain from shrinking?*

## Moving Workers: Structural Transformation

## Moving Workers: Structural Transformation

### Advance Organizer

**Domain map:** income per person → capital accumulation → diminishing returns → productivity → **where people work** → why economies diverge.

The previous unit showed that piling more tractors and machines onto the same work yields shrinking gains. This unit adds a second source of growth: **the same people doing different work**.

| Term | Plain meaning |
| --- | --- |
| **Sector** | A broad type of work: farming, industry, or services (selling, transport, banking, teaching) |
| **Manufacturing** | Factory work. It is only one part of *industry*, which also includes construction, mining and utilities |
| **Output per worker** (productivity) | Value a group produces ÷ number of people producing it |

**Problem solved:** a government says "our economy became more productive." You need to know whether sectors got better, workers moved, or both, and whether the movement went the right way.

**Refresher (percentages and points):** a farm job share falling from 60% to 40% is a drop of 20 percentage points, but a 33% drop in the share itself.

> [!question] Entry Prediction  
> An island has 100 workers. 60 farm, each producing 2 units a year. 40 work in factories, each producing 8. Next year 20 farmers take factory jobs. **No farm and no factory gets any better.** Does average output per worker rise, fall, or stay the same? By how much?

> [!check]- Answer & Why  
> It rises from 4.4 to 5.6, about 27%. Each mover goes from producing 2 to producing 8. The average depends on what each sector produces per worker **and** on how many people are in each one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete case

|  | Farm workers | Factory workers | Total output | Average per worker |
| --- | --- | --- | --- | --- |
| Before | 60 × 2 = 120 | 40 × 8 = 320 | 440 | **4.4** |
| After | 40 × 2 = 80 | 60 × 8 = 480 | 560 | **5.6** |

The difference in output per worker between sectors (8 against 2) is a **sector productivity gap**. A lasting movement of workers and output between sectors as an economy develops is **structural transformation**.

#### Step 2: Picture the direction of each move

```mermaid
flowchart LR
    F["Farming<br/>output per worker: 2"]
    M["Factory<br/>output per worker: 8"]
    V["Street selling<br/>output per worker: 1.5"]
    F -->|"each mover: +6"| M
    F -->|"each mover: -0.5"| V
    M -->|"each mover: -6.5"| V
```

The sign of a move is **destination productivity minus origin productivity**. The label "left the farm" does not tell you the sign.

#### Step 3: Abstract rule

Let $s_i$ be sector $i$'s share of all workers and $y_i$ its output per worker. The economy's average $y$ adds up share × productivity across sectors:

$$
y = \sum_i s_i \, y_i
$$

The symbol $\sum_i$ means "do this for every sector, then add." Label the start year 0 and the end year 1. The change in the average splits exactly into two parts:

$$
y_1 - y_0 = \underbrace{\sum_i s_{i0}\,(y_{i1} - y_{i0})}_{\text{within: sectors improve}} + \underbrace{\sum_i y_{i1}\,(s_{i1} - s_{i0})}_{\text{shift: workers move}}
$$

- **Within effect:** holds job shares at their starting values and asks how much each sector improved.
- **Shift effect:** takes end-year productivity and asks what the change in job shares added or removed.

Other ways of choosing the years divide the total slightly differently between the two parts. The total is the same.

#### Worked example: sectors improve and workers move

Ten years on, the island's farmers have better tools and its factories better machines.

| Sector | $s_0$ | $y_0$ | $s_1$ | $y_1$ |
| --- | --- | --- | --- | --- |
| Farming | 0.6 | 2 | 0.4 | 3 |
| Factory | 0.4 | 8 | 0.6 | 9 |

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Start average | $0.6(2) + 0.4(8) = 4.4$ | Sets the baseline |
| 2. End average | $0.4(3) + 0.6(9) = 6.6$ | Gives the total change to explain: 2.2 |
| 3. Within | $0.6(3-2) + 0.4(9-8) = 1.0$ | Freezes job shares, so only improvement counts |
| 4. Shift | $3(0.4-0.6) + 9(0.6-0.4) = 1.2$ | Credits the destination and subtracts the origin |
| 5. Check | $1.0 + 1.2 = 2.2$ | Confirms nothing is missing |

**Reading:** movement supplied $1.2 / 2.2 \approx 55\%$ of the growth.

#### Reading a gap from real data

A shortcut needs only two published percentages:

$$
\frac{\text{sector output per worker}}{\text{economy average}} = \frac{\text{sector share of GDP}}{\text{sector share of jobs}}
$$

For the Philippines, GDP shares in 2025 were about 7.9% agriculture, 28.3% industry and 63.8% services. Job shares in early 2025 were about 20% agriculture, 18% industry and 62% services. [Wikipedia](https://en.wikipedia.org/wiki/Economy_of_the_Philippines)[wto](https://www.wto.org/english/tratop_e/ts4d_e/case_studies_e/philippines.pdf)

| Sector | GDP share ÷ job share | Compared with the average worker |
| --- | --- | --- |
| Agriculture | 7.9 ÷ 20 ≈ 0.40 | Less than half |
| Industry | 28.3 ÷ 18 ≈ 1.57 | About one and a half times |
| Services | 63.8 ÷ 62 ≈ 1.03 | About average |

Industry output per worker is roughly four times agriculture's. This is a rounded snapshot that pairs annual output with early-year jobs, and it describes **industry**, not factories alone.

### First-Principles Mechanism & Misconceptions

#### Why gaps create growth, and why they persist

A worker is the same single unit of labour wherever she works, but the tools, methods and scale around her differ. Moving her to where an hour produces more raises total output without any new invention.

In a smoothly working economy, people would move until gaps mostly closed. Large gaps persist when moving is costly or blocked: city housing is expensive, hiring is limited, family land is lost by leaving, or the worker lacks the schooling the job needs.

#### Boundary conditions

- **A mover may not reach the destination's average.** What counts is what the *extra* worker adds (one-more-unit reasoning). The twentieth new hire in a crowded factory may add much less than 8.
- **The origin can change too.** If farms are crowded, those who stay may each produce more after others leave.
- **Measured gaps can overstate real ones.** Farmers may work fewer hours, and food eaten at home is easily undercounted. Research by Gollin, Lagakos and Waugh (2014) found that adjusting for such factors shrinks the farm gap substantially but does not remove it.
- **The source runs down.** As the farm share gets small and gaps narrow, there is less left to gain from moving.

#### Misconception 1: "Growth comes only from each sector improving"

**Predict:** if every sector's productivity is frozen, growth should be zero.

**Refute:** the island grew from 4.4 to 5.6 with both sectors frozen.

**Repair:** the average has two levers, productivity inside sectors ($y_i$) and the mix of workers across them ($s_i$). Check both.

#### Misconception 2: "Every move out of farming raises productivity"

> [!question] Faded example: predict, then finish the calculation  
> Another country has three sectors. Farming and factories **both improve** over the decade.
>
| Sector | $s_0$ | $y_0$ | $s_1$ | $y_1$ |
| --- | --- | --- | --- | --- |
| Farming | 0.4 | 3 | 0.3 | 3.6 |
| Factory | 0.3 | 10 | 0.2 | 12 |
| Street services | 0.3 | 4 | 0.5 | 3.5 |
>
> Given: start average $= 5.4$ and within effect $= 0.69$. Find the end average and the shift effect. Did the economy become more productive?

> [!check]- Answer & Why  
> End average: $0.3(3.6) + 0.2(12) + 0.5(3.5) = 5.23$.
>
> Shift: $3.6(-0.1) + 12(-0.1) + 3.5(+0.2) = -0.86$.
>
> Check: $0.69 - 0.86 = -0.17 = 5.23 - 5.4$.
>
> The average **fell** about 3%. Workers left farms and factories for work that produced less than the factory jobs lost and grew more crowded as they arrived. Improvement inside two sectors was more than cancelled by movement.

**Repair:** ask "moved **to what**?" This has happened in real economies. McMillan and Rodrik found that after 1990, workers moved from low- to high-productivity sectors in Asia, but the opposite way in Latin America and Africa. A later update found that in Africa this shift began adding to productivity after 2000, so the pattern is not fixed. [nber](https://www.nber.org/papers/w17143.ack)[hks.harvard.edu](https://www.hks.harvard.edu/publications/globalization-structural-change-and-productivity-growth-update-africa)

#### Premature deindustrialisation

As countries grew richer, the factory share of jobs usually rose, peaked, then fell as services expanded. **Premature deindustrialisation** means the peak arrives at a much lower job share and a much lower income than it did for earlier industrialisers.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Schematic: an early industrialiser has a high factory job share peak at high income, a late one has a low peak at low income" style="width:100%;height:auto;font-family:sans-serif">  
<title>Factory job share humps, schematic (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="15" fill="currentColor">Factory job share: schematic, not to scale (svg_diagram)</text>  
<line x1="60" y1="270" x2="610" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="270" x2="60" y2="45" stroke="currentColor" stroke-width="1.5" />  
<path d="M 70 260 C 200 250, 270 70, 390 70 C 480 70, 530 150, 600 185" fill="none" stroke="`#2f7fd1`" stroke-width="3" />  
<path d="M 70 262 C 120 250, 150 190, 205 190 C 265 190, 320 225, 420 245" fill="none" stroke="`#d9772b`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="390" cy="70" r="5" fill="`#2f7fd1`" />  
<circle cx="205" cy="190" r="5" fill="`#d9772b`" />  
<text x="405" y="62" font-size="13" fill="currentColor">Early: high, late peak</text>  
<text x="130" y="175" font-size="13" fill="currentColor">Premature: low, early peak</text>  
<text x="335" y="300" text-anchor="middle" font-size="13" fill="currentColor">Income per person →</text>  
<text x="25" y="160" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 25 160)">Share of jobs in factories →</text>  
</svg>

| Country | Factory job share pattern | Real income per person when decline began |
| --- | --- | --- |
| Britain | Peaked near 45% before World War I | Early industrialisers: about $9,000–11,000 (1990 prices) |
| Brazil | Rose only from 12% to 15% over 1950–1980 | About $5,000 |
| India | Peaked at just 13% in 2002 | About $2,000 [newtimes](https://www.newtimes.co.rw/article/98933/the-perils-of-premature-de-industrialization/amp) |

These figures come from a Rodrik article of about 2013, so they show the historical pattern, not today's levels.

The Philippines shows a related form, a low plateau more than a sharp hump: the factory job share stayed around 10% for over five decades. [econ.upd.edu.ph](https://pre.econ.upd.edu.ph/index.php/pre/article/download/909/809)

**Causal account.** Rodrik points to technology and international trade: [archive.ourworldindata.org](https://archive.ourworldindata.org/20261123-231153/growth-and-structural-transformation-are-emerging-economies-industrializing-too-quickly.html)

1. Machines let factories produce more with fewer people. If sales do not grow as fast as output per worker, factory jobs shrink.
2. Cheaper imports from very productive producers can take over sales that local factories would have made.

The pattern is uneven: Asian countries and manufacturing exporters were largely spared, while Latin America was hit hard. [nber](https://www.nber.org/papers/w20935.ack)

**Why it matters:** factories have historically absorbed many workers without advanced schooling into comparatively productive jobs. If that door narrows early, workers leaving farms may land in low-output services, and the shift effect weakens or turns negative.

#### Peak test

| Check | Trap it prevents |
| --- | --- |
| Is it **manufacturing**, not all industry? | A construction boom disguising a factory decline |
| Is it **jobs**, not output? | Factory output can hold up while factory jobs fall |
| Is the fall **sustained** over years? | One bad month read as a peak. A Philippine monthly survey recorded 424,000 fewer manufacturing workers in December 2025 than in November, which alone cannot establish a trend |
| How **high** was the peak, and at what **income**? | Calling every decline "premature" [psa](https://psa.gov.ph/system/files/iesd/Press-Release-for-December-2025-LFS.pdf) |

### Contrasting Cases

| Case | What happened | Verdict | Deciding feature |
| --- | --- | --- | --- |
| South Korea, 1960s–1980s | Large flow from farms to factories; factory job share reached roughly 28% | Growth-raising structural transformation | Destination far more productive and able to hire at scale |
| Latin America after 1990 | Workers moved toward less productive activities | Growth-reducing structural change | Wrong direction of movement |
| Britain after its peak | Factory share fell from a very high level at comparatively high income | Deindustrialisation, **not** premature | High, late peak |
| India after 2002 | Factory share fell from 13% at low income | Premature deindustrialisation | Low, early peak |
| **Non-example:** farmers get tractors, nobody changes sector | Farm output per worker rises | Within-sector growth, **not** structural transformation | Job shares unchanged |

The labels describe patterns. They do not by themselves show what caused them, or that a different policy would have done better. That needs a counterfactual baseline.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain, without formulas, how average output per worker can rise when no sector improves. State the condition that must hold.

> [!check]- Answer & Why  
> Workers move from a lower-output sector to a higher-output one, so more people are counted at the higher level. The condition: what each mover adds at the destination must exceed what is lost at the origin. A higher destination *average* suggests this but does not guarantee it.

> [!question] 2. Discrimination  
> Which country shows premature deindustrialisation?
>
> - **P:** factory job share peaked at 30% at income $10,000, now 18%.
> - **Q:** peaked at 12% at income $2,500, then fell steadily for 15 years to 9%.
> - **R:** fell from 16% to 14% in one month.
>
> All incomes are in the same constant prices.

> [!check]- Answer & Why  
> **Q.** Its peak was low, came at low income, and the fall lasted. P deindustrialised from a high peak at a high income. R gives no basis for any verdict: one month may be seasonal or survey noise, and there is no information on a peak or on income.

> [!question] 3. Novel transfer  
> A national plan reports: "Output per worker rose, so our workers are better placed." In an economy of 100 workers, 10 factory workers (output 8 each) lost their jobs. 2 were hired by a new mine (output 40 each) and 8 took up street selling (output 2 each). All other workers were unchanged. Compute the change in the average and judge the claim.

> [!check]- Answer & Why  
> Output gained at the mine: $2 \times 40 = 80$. From selling: $8 \times 2 = 16$. Lost from factories: $10 \times 8 = 80$. Net: $+16$, or $+0.16$ per worker.
>
> The first half is true: the average rose. The conclusion does not follow: 8 of the 10 movers now produce a quarter of what they did. A very productive sector that hires few people can lift the average while most movers land somewhere worse. Ask who moved where, and how many the growing sector can absorb. Output per worker is also not the same as pay, which needs separate evidence.

> [!question] 4. Spiral link: tractors and diminishing returns  
> A crowded farm sector can get more tractors, or some of its workers can move to factory jobs. Why might each additional round of tractors add less, and can moving workers escape diminishing returns forever?

> [!check]- Answer & Why  
> With the same land and workers, each extra tractor has less useful work left to do, so it adds less output. Moving workers is a different source of gain because it changes the mix of work, not just the equipment. It is also limited: factories that take more workers without more equipment face diminishing returns themselves, gaps narrow, and fewer farmers remain to move. Sustained growth still needs productivity to rise inside sectors.

### Retention Anchors

**Primitives**

- Average output per worker = sum of (job share × output per worker).
- **Sector productivity gap:** output per worker differs across types of work.
- **Structural transformation:** workers and output shift lastingly between sectors.
- **Premature deindustrialisation:** factory job share peaks low and at low income.

**Causal edges**

- Move to higher added output → average rises.
- Move to lower added output → average falls, possibly despite sector improvements.
- Labour-saving machines and import competition → can cap factory hiring early.
- Gaps close and farm share shrinks → less growth left from moving.

**Refuted misconceptions**

- ~~Growth comes only from each sector improving.~~ The worker mix also counts.
- ~~Every move out of farming raises productivity.~~ The destination decides.
- ~~Any fall in factory jobs is premature.~~ Check the peak's height, its timing by income, and whether the fall lasts.

**Audit question:** *Who moved, from what to what, and how many can the destination absorb?*

## Rules, Skills, and State Capacity

## Rules, Skills, and State Capacity

### Advance Organizer

Earlier units asked what a policy does *if it happens*: who bears a tax, what a subsidy buys, whether a debt path holds. This unit asks whether it happens at all.

Two refreshers:

- **Tractors, skills, diminishing returns:** each extra machine adds less when the skills and know-how around it stay the same.
- **Deficit bias and fiscal rules:** governments lean toward borrowing, and rules meant to limit this can be dodged through escape clauses or off-budget accounting.

Here a reform **bites** when it changes what people actually do, not only what the law says. Three new ideas help you predict that: **institutions and secure property**, **human capital**, and **state capacity**.

> [!question] Entry Prediction  
> A country copies a rich country's property tax law word for word. Owners must pay 1% of their property's market value each year. Many buildings are missing from government records, officials can record low values, and many bills go unpaid.
>
> What will the treasury most likely collect, as a share of all property value?  
> **A)** About 1%, because that is the law.  
> **B)** Slightly under 1%.  
> **C)** A small fraction of 1%, with some payments going to officials instead.

> [!check]- Answer & Why  
> **C.** The law sets a rate, but a building must be listed, valued correctly and billed, and the bill must be paid. Each weak step shrinks what arrives. An official who can lower your value can also ask for a payment in return. The legal payer ("owners") tells you neither who bears the burden nor whether there is much tax to bear.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: A tree that takes five years

A farmer can spend $100 today planting fruit trees that pay $300 in five years. At a 10% interest rate, that $300 is worth about $186 today.

But an official, a powerful neighbour or the government might take the land first. Multiply the value by the chance she keeps it:

| Chance she keeps the harvest | Average value today | Cost | Plants? |
| --- | --- | --- | --- |
| 90% | about $168 | $100 | Yes |
| 40% | about $75 | $100 | No |

The soil, the trees and the farmer are identical. Only her confidence changed.

- **Institutions** are the rules people actually expect to be followed, written or unwritten, together with whatever makes them stick.
- **Secure property** is well-founded confidence that you will keep what you own and earn. That includes protection from the government itself.

#### Scene 2: Two classrooms

**Human capital** is the skills, knowledge and health that make a person more productive. Years in school are only one input to it. These numbers are invented to show the logic:

|  | Years in school | Learning per year | Total learning |
| --- | --- | --- | --- |
| Country A | 6 | 1.0 grade level | **6** |
| Country B | 10 | 0.4 grade level | **4** |

Country B wins on schooling and loses on human capital.

#### Scene 3: A tax bill that has to find a house

**State capacity** is a government's practical ability to carry out what it decides: keep records, collect money, deliver services and apply rules to people who resist. It is not the same as government size.

Return to the property tax. The rate people effectively pay to the treasury is:

$$
\text{effective rate} = \text{legal rate} \times \text{share listed} \times \frac{\text{recorded value}}{\text{true value}} \times \text{share of bills paid}
$$

With 60% of property listed, values recorded at half, and 70% of bills paid:

$$
1\% \times 0.6 \times 0.5 \times 0.7 = 0.21\%
$$

The law says 1%. The treasury gets about a fifth of that.

A real case shows the same moving parts. In Punjab, Pakistan, researchers used a lottery to change how some property tax teams were paid, giving them bonuses for performance. After two years, revenue in those areas was 9.3 log points higher than in comparison areas, which is roughly 10%. The catch: most properties in the bonus areas paid no extra tax but reported higher bribes. A stronger reason to collect also gave collectors more to bargain with. [gov.uk](https://www.gov.uk/research-for-development-outputs/tax-farming-redux-experimental-evidence-on-performance-pay-for-tax-collectors-igc-working-paper)[dspace.mit.edu](https://dspace.mit.edu/entities/publication/5d380486-1b1c-49c0-a4b0-8972e348d876)

#### The picture

```mermaid
flowchart TD
    A["Reform written into law"] --> B{"Can officials carry it out?<br/>records, skills, staff"}
    B -- "No" --> X["Stays on paper"]
    B -- "Yes" --> C{"Who enforces it,<br/>and do they want to?"}
    C -- "Nobody, or for a price" --> Y["Selective application or bribes"]
    C -- "Yes" --> D{"Who can override it,<br/>and at what cost?"}
    D -- "Easily, by those it restrains" --> Z["Suspended when it hurts"]
    D -- "Hard, or only for stated reasons" --> E["People expect it to last"]
    E --> F["Behaviour changes: the reform bites"]
```

#### The invariant rule

> **A reform bites to the extent that officials can carry it out, someone enforces it, and those who could override it are restrained, so that people expect it to last.**

The links work like the multiplication above: one link near zero drags the whole result toward zero, however good the others are.

---

### Worked Example: A new health insurance charge

**Proposal:** "Employers will pay a new charge of 4% of wages to fund health insurance. Workers pay nothing."

| Step | Question | Finding in this case | Why it matters |
| --- | --- | --- | --- |
| 1 | Can officials carry it out? | Large firms keep payrolls; many small firms pay cash | Without a record of wages, there is nothing to calculate 4% of |
| 2 | Who enforces? | The tax office can inspect large firms, rarely small ones | A rule applies where detection is likely |
| 3 | Who can override? | The finance minister can grant exemptions by decree | Influential firms may get out, and others will expect that |
| 4 | Who bears what is collected? | Assume workers have few alternatives to working and employers can adjust hiring more easily | Over time, much of the charge shows up as lower wage growth |

**Verdict:** the charge bites mainly on large, visible firms, and largely on *their workers*, despite "workers pay nothing". Some activity may shift into cash firms. Revenue will fall short of 4% of all wages.

> [!question] Faded Example: finish the audit  
> **Proposal:** "Raise compulsory schooling from 9 to 12 years. Growth will rise."
>
> Step 1 (done): Can officials carry it out? The ministry can announce it, but rural areas lack classrooms and trained teachers.
>
> Now complete:  
> Step 2: Who enforces attendance **and teaching**?  
> Step 3: Who can override or quietly weaken it?  
> Step 4: What must be true for extra years to become human capital and then growth?

> [!check]- Answer & Why  
> **Step 2:** Someone must check that pupils attend *and* that teachers show up and teach. Counting enrolment alone rewards filling seats.
>
> **Step 3:** A later budget can underfund it, local officials can stop checking, and families who need children's earnings can withdraw them.
>
> **Step 4:** Pupils must actually learn, and there must be productive work that uses those skills. More years with little learning is Country B.
>
> **Verdict:** enrolment may rise. A growth gain is not established by the proposal.

---

### First-Principles Mechanism & Misconceptions

#### Why this works

People act on the rules they **expect**, not the rules that are printed. Planting, building, studying and reporting income all cost something now and pay off (or are punished) later. Change the expected payoff and you change behaviour. That behaviour then shapes capital, skills and productivity.

#### Where the rule needs care

- **Some reforms largely enforce themselves.** If the people affected gain by following a rule and can see who breaks it, less state capacity is needed.
- **Override is not always bad.** A debt rule with no escape clause can force cuts in a deep recession. If the fiscal multiplier is large enough, those cuts can *raise* debt-to-GDP. Ask who can override, for what stated reason, and who checks.
- **Causation is debated.** Economists widely treat institutions as important for long-run income. Some argue that human capital comes first and helps produce better institutions. Richer countries can also afford better courts and schools, so the arrow can run both ways.

#### Misconception 1: "Copy a rich country's laws and you copy its institutions"

> [!question] Predict  
> Two countries adopt the same foreign commercial code. One adapts it, and its lawyers and traders already know the basic ideas. The other receives it unchanged and unfamiliar. Will courts work about equally well?

> [!check]- Answer & Why  
> **Refute:** Probably not. A study of 49 countries by Berkowitz, Pistor and Richard found that how law was originally transplanted and received mattered more than which legal family supplied it. Its measure of how well law works was roughly one third lower where foreign law arrived without familiarity or adaptation. This is cross-country evidence, so treat the size as an estimate.  
> [law.columbia.edu](https://scholarship.law.columbia.edu/faculty_scholarship/2449)  
> **Repair:** A law is text. An institution is text **plus** judges who can apply it, people who use it and expect it to hold, and limits on those who might ignore it.

#### Misconception 2: "Schooling alone produces growth"

> [!question] Predict  
> Across many countries, did bigger increases in workers' years of schooling go with faster growth in output per worker?

> [!check]- Answer & Why  
> **Refute:** Lant Pritchett's study found no association between the two in cross-country data. This does not mean education is worthless: individuals with more schooling commonly earn more.  
> [openknowledge.worldbank.org](https://openknowledge.worldbank.org/signposting/describedby/af05a49e-a261-5a8f-a999-51ba6d3abc56)  
> Three possible reasons for the gap: years produced little learning; demand for skilled work did not grow with supply; or skills went into work that mostly moves income around instead of creating it.
>
> **Repair:** Follow the whole chain: **seats → attendance → learning → productive use**.

Money does not automatically repair the chain either. Indonesia permanently doubled base pay for eligible teachers, and a lottery-based experiment sped up the raise in some schools. Teachers were more satisfied, but after two and three years there was no improvement in measures of teacher effort and no effect on student learning. This tested raises for teachers already employed, not whether higher pay later attracts stronger recruits. [nber](https://www.nber.org/papers/W21806)

---

### Contrasting Cases

#### Case 1: Two Koreas, two industrial histories

North and South Korea share a language and a long history. At division, the North held much of the heavy industry. Today the South is many times richer per person.

The South developed widespread private ownership, broad education and an administration able to carry out decisions. The North abolished most private property and concentrated control in the state.

**Limit:** this is not a clean experiment. War, foreign aid, alliances and access to world trade also differed. Secure property is also not identical to democracy: South Korea grew fast for decades under authoritarian rule.

#### Case 2: A secure claim without a copied legal code

From the late 1970s, Chinese farm households gained the right to keep what they produced beyond set obligations, while land stayed collectively owned. The arrangement was first worked out among farmers, without central approval, and was later endorsed. Justin Lin estimated that this shift away from collective farming accounted for about half of the output growth during 1978-84. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/183138/files/IAAE-CONF-276.pdf)[ideas.repec.org](https://ideas.repec.org/a/aea/aecrev/v82y1992i1p34-51.html)

The key was a claim that households could rely on enough to work harder.

#### Case 3: Two fiscal rules

**New York City, 1975 (a city debt crisis).** The city had been funding everyday costs with money meant for long-lived projects, hiding deficits. A state law then required balance under standard accounting rules, where the city charter had only required adopting a balanced budget. A state-created board gained power to approve or reject financial plans, contracts and borrowing. [comptroller.nyc.gov](https://comptroller.nyc.gov/reports/measuring-new-york-citys-budgetary-cushion-how-much-is-needed-to-weather-the-next-fiscal-storm)[a860-gpp.nyc.gov](https://a860-gpp.nyc.gov/downloads/wh246t12g?locale=en)

**European Union, 2003 (national deficits).** France and Germany were over the agreed deficit limits. The council of finance ministers declined to take the next enforcement step and paused the procedures. The EU's top court later struck down the council's conclusions, while confirming that the council still had discretion. [oenb](https://www.oenb.at/dam/jcr:cc820c95-6cb7-40bb-a69d-8ae8f4a7aa63/mop_2006_q1_analyses04_tcm16-42105.pdf)[ecb.europa.eu](https://www.ecb.europa.eu/pub/pdf/other/pp59_73_mb200508en.pdf)

|  | New York after 1975 | EU in 2003 |
| --- | --- | --- |
| Can the deficit be measured? | Better, under standard accounting | Yes, broadly |
| Who enforces? | A state board above the city | Ministers from member governments |
| Who can override? | The city could not on its own | Peers of the governments being judged |
| Result | Rule constrained choices | Enforcement paused |

[Inference] The contrast suggests that a rule holds better when the party it restrains cannot easily decide whether it applies.

#### Non-example: a big government is not automatically a capable one

A government that hires thousands of inspectors but cannot say which firms exist, or whether inspectors visit them, has grown in **size**. It has not necessarily gained **capacity**.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can two countries with identical laws get very different results?

> [!check]- Answer & Why  
> People respond to what they expect to happen. Expectations depend on whether officials can carry the law out, whether someone enforces it, and who can override it. The same text with a different chain behind it produces different payoffs, so different behaviour.

> [!question] 2. Discrimination  
> Which idea is the main weak point in each?  
> **a)** A shop owner will not expand because local officials often seize successful businesses.  
> **b)** Graduates hold certificates but cannot read a technical manual.  
> **c)** A government wants to send payments to poor households but has no reliable list of them.

> [!check]- Answer & Why  
> **a) Secure property.** Expanding costs money now, and the owner doubts she will keep the return.
>
> **b) Human capital.** The credential exists, but the productive skill does not.
>
> **c) State capacity.** The decision is made, but the government lacks the means to carry it out.

> [!question] 3. Novel transfer  
> A government plans a 2% yearly tax on commercial property, legally paid by owners. Total true property value is $500 billion, and the budget counts on $10 billion. Only 40% of property is listed, recorded values are half of true values, and 80% of bills are paid. A simple vote can grant exemptions.
>
> Estimate revenue. Then judge the budget, and say who might bear the tax.

> [!check]- Answer & Why  
> **Revenue:**
>
> $$
> 500 \times 2\% \times 0.4 \times 0.5 \times 0.8 = 1.6 \text{ billion}
> $$
>
> **Budget:** the gap is $8.4 billion before any behavioural response or new exemptions. Unless other measures fill it, borrowing will exceed the plan. Better records could raise revenue, but that takes time and capacity.
>
> **Incidence:** where the tax is applied and expected to last, owners of land are likely to bear much of the land portion, often through a lower sale price. Part of the tax on buildings may pass to tenants over time as less gets built, depending on how each side can respond. Unlisted owners avoid it, so two similar firms can face very different burdens.

> [!question] 4. Spiral link: fiscal rules  
> A new law caps the deficit at 3% of GDP. A simple parliamentary majority can suspend it "when necessary". State-owned companies' borrowing is not counted. Will it bite?

> [!check]- Answer & Why  
> **Weakly, at best.** The government usually controls a parliamentary majority, so the party being restrained can switch the rule off. Borrowing can also move off the budget, keeping the official deficit under 3% while risk builds up.
>
> **Stronger design:** define the events that allow suspension, require a path back, count state-company borrowing, and give an independent watchdog the data and skilled staff to report breaches. A watchdog informs and raises the political cost, but it cannot guarantee obedience.

---

### Retention Anchors

**Primitives**

- **Institutions:** rules people actually expect to hold, with what makes them stick.
- **Secure property:** confidence you will keep what you own and earn, including against the state.
- **Human capital:** productive skills, knowledge and health, not years seated.
- **State capacity:** ability to carry out decisions, not size of government.

**Causal edges**

- Secure claim → higher expected return → more investment and effort.
- Weak records or enforcement → gap between legal rate and effective rate → revenue shortfall.
- Easy override by the restrained party → people expect suspension → weak response.

**Refuted**

- "Copy the law, copy the institution." The text travels more easily than the enforcement and expectations behind it.
- "Schooling alone produces growth." Seats must become learning, and learning must find productive use.

**Three-question audit:** *Can officials carry it out? Who enforces it? Who can override it?*

## Growth Traps

## Growth Traps

### Advance Organizer

**Where you are.** You know why catch-up *should* happen. A worker with no tractor gains more from a first tractor than a well-equipped worker gains from a tenth one (diminishing returns). You also know what helps or hinders it: moving workers into more productive sectors, secure property, skills, and a government able to do its job.

**The problem this unit solves.** Some economies stay stuck, or appear to. A **trap** is more than slow growth. It is a **self-reinforcing loop**, where the bad result helps to cause itself. This unit covers four:

| Trap | Plain-words version |
| --- | --- |
| Poverty trap | Too poor to make the investment that would end the poverty |
| Middle-income trap (contested) | The method that got you halfway stops working |
| Resource curse and Dutch disease | A natural windfall damages the rest of the economy |
| Debt overhang | Old debt is so large that new investment mostly benefits old lenders |

> [!question] Entry Prediction  
> Two street vendors can each triple their profit potential with a ₱20,000 food cart. Living costs are ₱300 a day. Ana earns ₱300 a day. Ben earns ₱320. Nobody will lend to either. You give each a one-time gift of ₱5,000. In five years, who owns a cart?

> [!check]- Answer & Why  
> **Ben does. Ana probably does not.** Ben saves ₱20 a day, so he would get there even without the gift, which only speeds him up. Ana saves nothing, so ₱5,000 never grows into ₱20,000. If any of it gets spent in a bad week, she drifts back to where she started. A ₱20 daily difference separates **slow** from **stuck**.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, the vendor's arithmetic

Assume Ana and Ben cannot borrow, and a cart raises daily earnings to ₱500.

| Situation | Daily saving | What happens |
| --- | --- | --- |
| Ana, no help | 300 − 300 = ₱0 | Never buys the cart |
| Ana, gift of ₱5,000 | ₱0 from earnings | ₱15,000 short, with no way to close the gap |
| Ana, gift of ₱20,000 | 500 − 300 = ₱200 | Buys the cart and **stays** better off after the gift is gone |
| Ben, no help | 320 − 300 = ₱20 | Buys it after 20,000 ÷ 20 = 1,000 days, under 3 years |

The signature of a trap is in rows 2 and 3: **a small push fades, while a big enough push sticks.**

Now change one assumption. A lender offers Ana ₱20,000 at 2% a month. Interest is ₱400 a month, and the cart adds about ₱6,000 a month (₱200 × 30). The trap disappears. It depended on the purchase coming in one large lump **and** on borrowing being closed.

Countries can have a similar loop: low income → little saving and tax revenue → few roads and poor schools → low output per worker → low income.

#### Step 2: Representational, the trap map

Read the horizontal position as income this year, and the curve's height as the income it leads to next year. The dashed line means "no change." Where the curve is **above** the line, income rises. Where it is **below**, income falls.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 370" width="100%" role="img" aria-label="Trap map showing a low rest point, a tipping point and a high rest point">  
<title>Trap map (svg_diagram)</title>  
<rect x="0" y="0" width="480" height="370" fill="`#ffffff`" />  
<text x="240" y="18" font-size="14" font-weight="bold" text-anchor="middle" fill="`#111111`">Trap map (svg_diagram)</text>  
<line x1="60" y1="310" x2="445" y2="310" stroke="`#111111`" stroke-width="1.5" />  
<line x1="60" y1="310" x2="60" y2="30" stroke="`#111111`" stroke-width="1.5" />  
<line x1="60" y1="310" x2="430" y2="30" stroke="`#777777`" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="418" y="30" font-size="12" text-anchor="end" fill="`#555555`">no-change line</text>  
<path d="M60,288 C85,275 109,263 134,254 C153,247 171,240 190,226 C208,212 227,194 245,170 C264,146 282,128 301,114 C319,100 338,93 356,86 C381,77 405,70 430,64" fill="none" stroke="`#1565c0`" stroke-width="3" />  
<line x1="134" y1="254" x2="134" y2="310" stroke="`#999999`" stroke-dasharray="2 3" />  
<line x1="245" y1="170" x2="245" y2="310" stroke="`#999999`" stroke-dasharray="2 3" />  
<line x1="356" y1="86" x2="356" y2="310" stroke="`#999999`" stroke-dasharray="2 3" />  
<circle cx="134" cy="254" r="6" fill="`#c62828`" />  
<circle cx="245" cy="170" r="6" fill="`#ffffff`" stroke="`#111111`" stroke-width="2" />  
<circle cx="356" cy="86" r="6" fill="`#2e7d32`" />  
<text x="144" y="272" font-size="12" fill="`#c62828`">low rest point (trap)</text>  
<text x="255" y="188" font-size="12" fill="`#111111`">tipping point</text>  
<text x="344" y="72" font-size="12" text-anchor="end" fill="`#2e7d32`">high rest point</text>  
<line x1="72" y1="327" x2="120" y2="327" stroke="`#111111`" stroke-width="2" />  
<polygon points="128,327 118,322 118,332" fill="`#111111`" />  
<line x1="233" y1="327" x2="150" y2="327" stroke="`#111111`" stroke-width="2" />  
<polygon points="142,327 152,322 152,332" fill="`#111111`" />  
<line x1="256" y1="327" x2="342" y2="327" stroke="`#111111`" stroke-width="2" />  
<polygon points="350,327 340,322 340,332" fill="`#111111`" />  
<line x1="430" y1="327" x2="370" y2="327" stroke="`#111111`" stroke-width="2" />  
<polygon points="362,327 372,322 372,332" fill="`#111111`" />  
<text x="250" y="355" font-size="13" text-anchor="middle" fill="`#111111`">income this year (arrows show drift)</text>  
<text x="30" y="170" font-size="13" text-anchor="middle" fill="`#111111`" transform="rotate(-90 30 170)">income next year</text>  
</svg>

Start between the low point and the tipping point and you slide back. Cross the tipping point and you keep climbing.

**Link to diminishing returns:** if that were the only force, the curve would cross the line once, and everyone would head toward the same resting place. A trap needs something that bends the curve a second time, such as a lumpy purchase with no credit.

#### Step 3: Abstract, the three-part trap test

Write $Y_t$ for income this year and $Y_{t+1}$ for next year. A rest point is where $Y_{t+1} = Y_t$. Call something a trap only if all three hold:

1. **Loop:** you can draw causal arrows from the bad outcome back to itself.
2. **Persistence:** it lasts longer than a passing shock would explain.
3. **Threshold:** small pushes fade, but a large enough change sticks.

If you cannot show these, say "slow growth" or "trap not proven."

#### The same idea as a landscape

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![A mountain with a deep hollow, a wide halfway ledge, a slippery oil-stained slope and a climber with a heavy pack, each with a trail leading upward.](Attachments/ch07_it05_v1.jpg)
*Four ways a climb can stall, each with a route out.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

**How to map it:** height is income per person. The **poverty hollow** pulls you back down, the **stalling ledge** is flat going, the **slick resource slope** looks easy to stand on but slides, and the **heavy debt pack** makes each step benefit someone else. The **paths out** matter as much as the hazards.

**Where the picture breaks:** a mountain's shape is fixed, but policy and events can reshape an economy's "terrain." One country can face several traps at once. The ledge may not even exist.

### First-Principles Mechanism & Misconceptions

#### Trap 1: Poverty trap

**Why it happens:** a useful investment needs a minimum lump, current income leaves nothing over, and outside money is unavailable.

**Warning signs:** income flat for years, near-zero saving, no affordable credit, small aid that fades, and no practical way to move elsewhere.

**Boundary:** low income alone is not a trap. A review of the evidence found that traps of the kinds it examined are rare and largely limited to remote or otherwise disadvantaged areas, and pointed to promoting more migration as one response. [openknowledge.worldbank.org](https://openknowledge.worldbank.org/signposting/describedby/cdfbb820-fab0-529e-9333-3704446d566f)

#### Trap 2: Middle-income trap (contested)

**Proposed mechanism:** early growth comes from adding machines and moving workers off farms. Both run down: returns diminish, and fewer workers are left to move. Further growth needs better technology, management and skills. If schools, rules and established firms do not adapt, growth stalls.

**Warning signs:** heavy investment buying ever smaller gains, flat productivity, workers leaving farms mainly for low-output services, industry shrinking early (premature deindustrialisation), and few successful new firms.

**The case for it:** the World Bank reports that only 34 middle-income economies have reached high income since the 1990s, while 108 at the end of 2023 remained in the middle. [worldbank](https://www.worldbank.org/wdr2024)

**The case against:** Lant Pritchett and Lawrence Summers argue that any such tendency is very weak, and that the slowdowns are better explained as fast growth drifting back toward average (called **regression to the mean**). An unusually good run tends to be followed by an ordinary one, at any income level. [cepr](https://cepr.org/voxeu/columns/growth-slowdowns-middle-income-trap-vs-regression-mean)

#### Trap 3: Resource curse and Dutch disease

**Dutch disease** is one channel. The **resource curse** is the wider pattern of resource wealth going with poor long-run results.

**Worked example (fictional island, currency in crowns).** A shirt costs 200 crowns. Foreign buyers can get a rival shirt for US$4.40.

| Step | Before the gas find | After the gas find | Why |
| --- | --- | --- | --- |
| Exchange rate | 50 crowns per dollar | 40 crowns per dollar | Buyers of the gas need crowns, so crowns get dearer |
| Shirt price abroad | 200 ÷ 50 = US$4.00 | 200 ÷ 40 = US$5.00 | Same cost, stronger currency |
| Against the US$4.40 rival | Sells | Loses | The price rose 25% |

Factories close, and workers move to gas and local services. If the gas price later collapses, lost factories, skills and buyers do not return quickly. That slow return is what makes the damage self-reinforcing.

**Other channels:** government revenue swings with world prices, boom-time borrowing leaves debt for the bust, and a government funded by gas may answer less to taxpayers.

**Warning signs:** a strengthening currency, shrinking non-resource exports, a budget leaning on resource money, and permanent spending promises funded by temporary prices.

**Boundary:** owning resources is not the same as **depending** on them. One study finds that dependence rather than natural resource abundance undermines institutional development. The size and cause of the curse remain debated. [brookings](https://www.brookings.edu/articles/are-natural-resources-a-curse-a-blessing-or-a-double-edged-sword/?preview_id=939348)

#### Trap 4: Debt overhang

**Why it happens:** when a borrower cannot repay in full, extra income goes to lenders. That works like a heavy tax on new investment. The government signs the debt, but part of the **economic burden** lands on would-be investors, workers and taxpayers, who respond by investing less or leaving.

**Worked example (fictional city, ₱ millions, ignoring interest).** Port Salog owes 100 next year but can raise only 60. A port upgrade costs a private partner 20 today and adds 30 to what the city's economy can pay next year. Lenders can claim every peso up to what they are owed.

| Debt owed | Lenders get without upgrade | With upgrade, 90 is available | Partner keeps, against a cost of 20 | Upgrade built? |
| --- | --- | --- | --- | --- |
| 100 | 60 | Lenders take all 90 | 0 | No |
| 65 | 60 | Lenders take 65 | 25, a gain of 5 | Yes |

Cutting the debt from 100 to 65 **raises** what lenders collect, from 60 to 65. A smaller claim on a larger economy can be worth more.

```mermaid
flowchart LR
    A[Debt too large to repay] --> B[New gains go to old lenders]
    B --> C[Investment falls]
    C --> D[Income and tax base stay weak]
    D --> A
    E[Credible debt reduction] -. cuts the first link .-> B
```

**Warning signs:** old debt selling far below the amount written on it, falling investment, more money flowing to lenders than coming in, and new lenders staying away.

**Boundary:** a high debt-to-GDP ratio is not automatically overhang. If the debt can still be paid, extra gains stay mostly with whoever creates them. Relief also has costs: lenders may charge more later, and borrowers may expect another rescue.

**Austerity check:** cutting useful public investment to pay old debt can shrink income enough to leave debt-to-GDP no lower, or higher. Whether it does depends on the multiplier and the type of cut.

#### Misconception 1: "Poor countries catch up automatically"

- **Predict:** capital is scarce in poor countries, so returns are high and they must grow faster.
- **Refute:** the World Bank reports that since 1970, income per person in the typical (median) middle-income country has never risen above 10 percent of the US level. [worldbank](https://www.worldbank.org/wdr2024)
- **Repair:** diminishing returns creates an *opportunity* to catch up, other things equal. Institutions, skills, credit, sector shifts and debt decide whether it gets used. Catch-up is **conditional**.

#### Misconception 2: "A trap is permanent destiny"

- **Predict:** a self-reinforcing loop can never be broken.
- **Refute:** Ana escaped with a large enough push or a fair loan. A study of the 1989 Brady Plan, which reduced debts, concluded that it helped to restore investment and growth in a number of middle-income countries. [nber](https://www.nber.org/papers/w12187.pdf)
- **Repair:** a loop lasts only while its links hold. The remedy must cut the **right** link. The same study argued that relief was unlikely to do much for the poorest countries, because the world's poorest countries do not suffer from debt overhang; weak basic institutions were the larger obstacle. [nber](https://www.nber.org/papers/w12187.pdf)

### Contrasting Cases

[Unverified] The historical sketches in this table come from general knowledge and were not checked against a source for this unit.

| Case | What happened | Verdict | What separates it |
| --- | --- | --- | --- |
| South Korea, 1960s onward | Rose from poor to high income, shifting into ever more productive work | **Escaped** | Middle income did not stop it |
| Netherlands, after large gas finds (1959) | A stronger currency squeezed manufacturing; the economy stayed rich | **Dutch disease, not lasting ruin** | Sector damage need not mean national decline |
| Norway, oil | Saves much oil money abroad and limits how much enters the budget | **Curse largely avoided** | Rules soften currency and budget swings |
| Latin America, 1980s | Heavy debts, weak investment, a "lost decade" | **Overhang** | Debt reduction later helped several countries |
| **Non-example:** typhoon plus world recession | Growth drops for two years, then recovers | **Slow growth, not a trap** | No loop holding it down |

#### Faded example: the Philippines and the middle

In July 2026 the World Bank moved the Philippines into its upper-middle-income group. Its gross national income (GNI, the income of residents) per person was $4,850, and the group runs from $4,636 to $14,375 (US dollars). It came 39 years after the country was classified as lower-middle-income. [bworldonline](https://bworldonline.com/top-stories/2026/07/02/760634/philippines-now-an-upper-middle-income-country-world-bank-says/)[reports.psaintelligence.com](https://reports.psaintelligence.com/philippines/2026/07/philippines-attains-upper-middle-income-country-classification-by-the-world-bank/)

A columnist writes: "Those 39 years prove a middle-income trap, and the upgrade proves we are out for good."

> [!question] Faded Step 1  
> Does spending 39 years in one income group pass the three-part trap test?

> [!check]- Answer & Why  
> **Not by itself.** A long stay shows persistence at most, and even that is weak, because the country can keep growing while inside a wide band. You would still need a named loop and evidence of a threshold. The group boundaries are classification lines, not forces acting on the economy.

> [!question] Faded Step 2  
> How far above the lower line is US$4,850? Holding the upper line fixed for simplicity, about how long would it take to reach US$14,375 at 5% a year, and at 2% a year?

> [!check]- Answer & Why  
> The margin is US$214, about **4.6%** of the lower line. The target is about 2.96 times the start. Compounding gives roughly **23 years at 5%** and **55 years at 2%**. So the margin is thin, and "out for good" is unsupported. These are illustrations, not forecasts: real lines are updated, and exchange rates move the dollar figures.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, state the loop for each of the four traps in one line.

> [!check]- Answer & Why
>
> - **Poverty:** low income → no way to fund a lumpy investment → low income.
> - **Middle-income (contested):** old growth sources fade → upgrading fails → less capacity to fund and reward upgrading → stall.
> - **Resource:** boom → stronger currency → other industries shrink → greater dependence.
> - **Overhang:** unpayable debt → gains go to lenders → less investment → debt stays unpayable.
>
> Each line must return to its start. A list of bad features with no return arrow is a description, not a trap.

> [!question] 2. Discrimination  
> Country X grew 7% a year for a decade, then 3%. Country Y has collapsing investment, its debt sells at 40 centavos per peso owed, and extra revenue goes to old lenders. Which gives stronger evidence of a trap?

> [!check]- Answer & Why  
> **Country Y.** It shows the signs of overhang and a mechanism linking debt to weak investment back to debt. X may simply be drifting back toward an ordinary growth rate, and 3% can still raise living standards substantially. To call X trapped, you would need a loop and evidence that the slowdown goes beyond that drift.

> [!question] 3. Novel transfer  
> A government finds lithium. It plans to borrow heavily against future sales to fund permanent salary raises and a fuel subsidy, saying "the boom will end poverty." Judge the plan and name one change that lowers the risk.

> [!check]- Answer & Why  
> **High risk.**
>
> - **Sustainability:** permanent spending rests on a temporary and uncertain price. A fall leaves debt and salaries with less revenue, which can lead toward overhang.
> - **Trap risk:** export earnings or foreign borrowing spent at home can push the currency up and squeeze other exporters.
> - **Incidence:** a fuel subsidy helps buyers and sellers according to how responsive each side is, and often leaks to heavy fuel users. Future taxpayers or users of cut services may carry the bill.
> - **Poverty claim:** a windfall ends a poverty loop only if it reaches the broken link, such as schooling, roads or access to credit.
>
> **A safer change:** do not borrow against optimistic prices; save part of the revenue abroad and spend under a fiscal rule. This lowers the risk without removing it.

> [!question] 4. Spiral link  
> How does debt overhang differ from the self-fulfilling interest spiral you studied earlier?

> [!check]- Answer & Why  
> In the **interest spiral**, lenders' fear raises interest rates, which raises debt, which justifies more fear. The channel is the **cost of borrowing**. In **overhang**, the existing debt discourages investment because lenders would capture the gains. The channel is the **incentive to create income**. One borrower can suffer both, but new cheap lending that calms a panic does not by itself remove a debt too large to repay.

### Retention Anchors

**Primitives**

- **Trap** = loop + persistence + threshold.
- **Poverty trap:** too poor to make the lumpy investment, with no credit.
- **Middle-income trap:** a contested claim that upgrading stalls.
- **Resource curse:** dependence on a windfall hurts long-run results. **Dutch disease** is its currency and sector channel.
- **Debt overhang:** old lenders capture the reward from new investment.

**Causal edges**

- No saving + no credit → no investment → no saving.
- Resource boom → stronger currency → weaker other exports → more dependence.
- Unpayable debt → implicit tax on investment → weak growth → unpayable debt.

**Refuted misconceptions**

- Catch-up is possible, not automatic.
- Traps can be broken when the right link is changed.
- Slow growth, or a long stay in one income group, does not prove a trap.

## Find the Binding Constraint, Unaided

## Find the Binding Constraint, Unaided

### Advance Organizer

**Goal.** Given a country you have never seen, use its clues to name what is holding growth back and which growth trap, if any, fits.

**What you need first**

- **Growth traps (refresher):** a trap is a loop in which a bad condition produces behavior that keeps the condition in place.
- **Compared to what? (refresher):** a number is high or low only against a stated comparison, such as similar-income countries or the same country in an earlier year.

**Two new terms**

- **Binding constraint:** the shortage or obstacle whose relief would raise investment and growth the most right now.
- **Growth diagnostics:** the method of finding that constraint from clues, much as a doctor works from symptoms.

**Use this procedure when** growth or investment lags and the list of possible reforms is longer than the available money, time and government capacity.

**Link back.** *Similar Start, Different Finish* showed that economies starting alike can end far apart, and that several rival explanations can sound right. This unit tests those rivals against one country's evidence.

> [!question] Entry Prediction  
> A region's yearly output is limited by three things. Its power supply can support 60 units of output, its business lending can support 100 units, and its skilled workforce can support 140. Output equals the smallest of the three. You have $30 million, and each $1 million raises any one limit by 1 unit.
>
> Which gives more output: (A) $10 million on each, or (B) all $30 million on power?

> [!check]- Answer & Why  
> **B.** Plan A gives limits of 70, 110 and 150, so output is 70. Plan B gives limits of 90, 100 and 140, so output is 90.
>
> Plan A spends $20 million on limits that were not holding anything back. Doing a bit of everything feels safe, but here it loses 20 units of output.

### Conceptual Why + Worked Example

#### Why one limit can matter most

Picture the region as a barrel. Each stave (upright plank) is one limit, and the water it holds is output. Water spills over the shortest stave, so making the tall staves taller holds no extra water.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Barrel with three staves of different heights labeled power, lending and skills. Water spills over the shortest stave, power.](Attachments/ch07_it06_v1.jpg)
*Output rises only when the shortest stave is raised, and only until the next one takes over.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

In symbols, where $\min$ means "the smallest of":

$$
\text{output}=\min(\text{power},\ \text{lending},\ \text{skills})
$$

**Where the picture breaks:** you can see a short stave, but an economy does not display its limits. You have to infer them. Real inputs can also partly stand in for one another, which staves cannot.

#### The constraint moves

Now suppose you have $60 million.

| Plan | Power | Lending | Skills | Output |
| --- | --- | --- | --- | --- |
| Equal split, $20m each | 80 | 120 | 160 | 80 |
| All on power | 120 | 100 | 140 | 100 |
| $50m power, $10m lending | 110 | 110 | 140 | **110** |

Once power passes 100, lending becomes the short stave. The rule is to relieve what binds until something else binds, then diagnose again.

#### Four clue tests

| Test | Ask | A "yes" looks like |
| --- | --- | --- |
| **Price** | Is it unusually costly to get, compared with peers? | High loan rates after inflation; unusually high pay for graduates |
| **Response** | When its supply eased or tightened, did investment move with it? | Investment jumps when loans become available |
| **Workaround** | Are people paying to get around the shortage? | Own power generators; private staff training; moneylenders |
| **Survivors** | Do activities that need little of it do better than those that need a lot? | Power-light businesses grow while factories close |

The survivors test works like noticing which animals live in a desert. The ones you see are those that need little water.

#### The diagnostic map

These branches cover common candidates, not every possible one.

#### Matching a trap

A constraint is what holds growth back now. It counts as a trap only if you can trace a loop that keeps it in place.

| Trap | Loop or pattern you must see |
| --- | --- |
| Poverty trap | Low income → little saving → little investment → low income |
| Middle-income trap (contested) | Wages grow too high for the cheapest work before productivity is high enough for advanced work |
| Resource curse / Dutch disease | Resource boom → stronger currency and higher costs → other exporters shrink → heavier reliance on the resource |
| Debt overhang | Large old debt → new gains expected to go to creditors → little investment → debt stays heavy relative to income |

#### Worked example: Veranda (an invented country)

**Clue file**

- Investment is 15% of GDP. Similar-income countries invest 25%.
- Loans cost 22% a year, deposits pay 5%, and inflation is 4%. In peers, the rates after inflation are 6% on loans and 2% on deposits.
- Firms with their own profits invest far more than firms that need loans. Many borrow from moneylenders.
- When a foreign credit line briefly opened, investment jumped.
- Machine-heavy manufacturers struggle. Consultancies and market traders, which need little borrowing, thrive.
- Graduates find jobs at pay similar to peers. Power cuts are about as rare as in peers.

**Step 1: Set the comparison.** The investment gap is $25 - 15 = 10$ percentage points.  
*Why:* 15% alone does not say whether anything is wrong.

**Step 2: Remove inflation from the rates.** Using the approximation "rate after inflation = stated rate − inflation", loans cost $22 - 4 = 18\%$ and deposits pay $5 - 4 = 1\%$.  
*Why:* a borrower cares about the cost in real purchasing power.

**Step 3: Run the tests on each rival.**

| Test | Finance | Skills | Power |
| --- | --- | --- | --- |
| Price | 18% vs. 6%: yes | Normal pay: no | No sign |
| Response | Credit line raised investment: yes | No evidence | No evidence |
| Workaround | Moneylenders, own profits: yes | No sign | No sign |
| Survivors | Low-borrowing firms thrive: yes | No sign | No sign |

**Step 4: Name the constraint.** Finance binds.  
*Why:* all four clues point to it, and the file gives no comparable support for the rivals.

**Step 5: Dig one level down.** Savers receive 1% (peers: 2%) while borrowers pay 18% (peers: 6%). The gap between them is 17 points against 4. If savings were simply scarce, you would expect banks to offer savers high rates to attract deposits. The stronger reading is that the lending system moves savings to firms badly.

**Step 6: Check for a trap.** A poverty trap needs low income to choke off saving, which then keeps income low. This file does not show that loop. **Verdict: a finance constraint, with no named trap established.**

**Step 7: State what would overturn the call.** If loan rates fell to the peer level and investment stayed near 15%, finance was not the binding constraint.

### Faded Example

**Cordel (invented)**

- Investment is 14% of GDP; peers invest 24%.
- Loans cost 3% after inflation; peers pay 6%. Banks hold large unused deposits.
- Many university graduates are unemployed or driving taxis. Graduate pay is barely above school leavers' pay.
- Owners report officials seizing stock and inventing fees. Many keep savings abroad.
- Traders who can pack up overnight multiply. Factories are rare.
- During two years when courts stopped the seizures, investment rose to 19%.

**Step 1 (done).** The gap is $24 - 14 = 10$ points.

**Step 2 (done).** Finance is unlikely to bind: loans are cheaper than in peers and funds sit idle.

> [!question] Step 3: Is a shortage of skills binding?  
> Use at least one clue test.

> [!check]- Answer & Why  
> **No.** A scarce skill should command high pay and be snapped up. Here graduate pay is low and many graduates are idle, so the price test fails. Training more graduates would probably add to the unused supply.

> [!question] Step 4: Name the binding constraint  
> Match the remaining clues to the four tests.

> [!check]- Answer & Why  
> **Investors cannot count on keeping their returns** because property is insecure.
>
> - **Price:** seizures and invented fees are a heavy cost of holding business assets.
> - **Response:** investment rose from 14% to 19% when seizures stopped.
> - **Workaround:** owners move savings abroad.
> - **Survivors:** mobile traders multiply while factories, which cannot be moved, stay rare.

> [!question] Step 5: Which trap fits, and what would overturn your call?

> [!check]- Answer & Why  
> **No named trap is established.** Funds are idle, so the file does not show a poverty trap. It gives no evidence of a resource boom, a debt burden or a middle-income stall. "No trap" is a valid answer: the question asks which trap fits, *if any*.
>
> **Overturning evidence:** if property became reliably secure for long enough to be believed and investment still did not rise, look for a different constraint.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Banks ration loans | The posted rate looks low, but many firms are refused at any price | Check loan refusals, moneylenders and which firms survive |
| Wrong kind of skills | Graduates sit idle while firms cannot find technicians | Compare pay and vacancies skill by skill |
| Tied limits | Power and lending both stop output at 110, so raising only one adds nothing | Relieve both together |
| Partial substitutes | The "smallest limit" rule overstates how little other reforms add | Treat it as a guide to priority, not an exact forecast |
| Old diagnosis | The first fix worked and a new limit now binds | Run the tests again |
| Thin or conflicting clues | No candidate stands out | Say so, and name the data that would separate them |

#### Is reforming everything at once ever right?

Sometimes several changes belong together: limits may be tied, or fixes may be cheap and need little money or official attention. What is false is that reforming everything at once is **always** best. A long reform list can spread a budget and a government's limited capacity across things that are not holding growth back.

A diagnosis also shows only **where** to push. Whether a particular fix works, and whether its benefit exceeds its cost, still needs checking.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Ostra (invented)
>
> - Investment is 13% of GDP; peers invest 23%.
> - Public debt is 120% of GDP against 45% in peers, mostly owed to foreign lenders.
> - Loans cost 7% after inflation; peers pay 6%.
> - Graduates are employed at normal pay, and power is reliable.
> - Owners expect steep new taxes to pay the debt. They favor assets they can move abroad.
> - Factories are shrinking faster than consultancies.
> - Years ago creditors cancelled part of the debt. Investment rose for three years, until heavy borrowing rebuilt it.
>
> Name the binding constraint and any trap. Give one finding that would overturn your call.

> [!check]- Answer & Why  
> **Constraint:** expected returns are at risk from future taxes to service the debt.
>
> **Why:** finance is only slightly costlier than in peers, and skills and power show no strain. Moving assets abroad is a workaround, mobile businesses are surviving better, and investment responded when debt was cut.
>
> **Trap:** debt overhang. The clues link old debt → expected taxes → weak investment → a debt that stays heavy relative to income. High debt alone would not be enough; the link to investment decisions is what supports the call.
>
> **Overturning evidence:** a believable debt reduction that lowers expected taxes but leaves investment unchanged.

> [!question] Transfer: an island province  
> A governor proposes "fix everything now": $50 million split equally among power, roads and job training. Current limits are power 40, roads 70 and skills 90. Each $1 million raises one limit by 1 unit, and output equals the smallest limit.
>
> Other clues: power fails weekly, firms run their own diesel generators, fish canneries and ice plants close while handicraft shops survive, bank loans carry normal rates, and many graduates leave for the mainland.
>
> (a) What output does the governor's plan give?  
> (b) Design a better split and give its output.  
> (c) The governor says departing graduates prove a skills shortage. Respond.

> [!check]- Answer & Why  
> **(a)** Each area gets about $16.7 million, giving limits of about 56.7, 86.7 and 106.7. Output is about **56.7**.
>
> **(b)** First put $30 million into power, lifting it from 40 to 70, level with roads. Split the remaining $20 million equally between power and roads. Power gets $40 million and reaches 80; roads get $10 million and reach 80; skills stay at 90. Output is **80**.
>
> Putting all $50 million into power gives limits of 90, 70 and 90, so only 70. Both "everything equally" and "one thing forever" do worse than following the constraint as it moves.
>
> **(c)** Graduates leaving does not by itself show that skills are short. It suggests local demand for them may be weak, plausibly because firms cannot expand without dependable power. The power clues pass the workaround and survivors tests. The clues establish no named trap. If power became reliable and investment still did not rise, revisit the diagnosis.

### Retention Anchors

**Decision triggers**

| If you see | Test first |
| --- | --- |
| High loan rates, and firms with their own cash invest more | Finance |
| Idle deposits and little borrowing | Low or unsafe returns |
| Firms buying generators or trucking in water | Missing infrastructure |
| High graduate pay and costly private training | Skills |
| Savings sent abroad and a preference for movable assets | Ability to keep returns |

**Invariants**

1. Compare before judging.
2. Price, response, workaround, survivors.
3. A constraint is what holds back now; a trap needs a mechanism that keeps the economy stuck.
4. Relieving one constraint can move the limit elsewhere.

**Error traps**

- Treating every weakness as equally urgent.
- Reading a low posted loan rate as proof that credit is easy to get.
- Reading idle graduates as a skills shortage.
- Naming a trap without showing how it holds the economy in place.
- Reforming everything at once by default.

## Chapter 7 Synthesis: Divergent Development and Growth Traps

### Cross-Unit Mental Model Map

Solid arrows show how the economy works. Dashed arrows show how you investigate it.

```mermaid
flowchart TD
    I["Institutions and state capacity<br/>rules that hold and get carried out"]
    H["Human capital<br/>skills that find productive use"]
    K["Capital accumulation<br/>investment minus wear"]
    A["Productivity<br/>more output from the same inputs"]
    M["Structural transformation<br/>workers move between sectors"]
    Y["Growth in income per person"]
    D["Divergence<br/>richer to poorer ratio rises"]
    E["Rival explanations<br/>tested with four checks"]
    B["Binding constraint<br/>what holds back now"]
    T["Trap<br/>loop, persistence, threshold"]

    I -->|"secure expected returns"| K
    I -->|"support adoption of better methods"| A
    H --> A
    A -->|"raises payoff to the next machine"| K
    K -->|"gains fade if capital grows alone"| Y
    A -->|"can sustain growth"| Y
    M -->|"up or down, depending on destination"| Y
    T -->|"holds investment or upgrading down"| K
    Y -->|"different growth rates over time"| D

    D -.->|"ask why"| E
    E -.->|"narrows the candidates"| B
    B -.->|"a trap only if a mechanism keeps it there"| T
```

**The chapter in one line:** measure the gap, list rival stories, test what holds the economy back now, and only then ask whether something keeps it stuck.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A: Income gap** vs **B: Divergence** | You compare two places at one date | The richer/poorer *ratio* rises over time | Calling every large gap "divergence" |
| **A: Capital accumulation** vs **B: Productivity** | Output rises because there is more equipment | Output rises from using the same inputs better | Expecting endless growth from buying machines |
| **A: Diminishing returns** vs **B: Trap** | Each extra unit adds less, other inputs fixed | A loop keeps the economy below a threshold | Calling any slowdown a trap |
| **A: Within-sector gain** vs **B: Worker shift** | Output per worker rises inside a sector | The share of workers in each sector changes | Crediting migration for gains it did not cause |
| **A: Ordinary** vs **B: Premature deindustrialisation** | Factory job share falls after a high peak at high income | Share peaks low, at low income, and the fall lasts | Treating one bad year as premature decline |
| **A: Written law** vs **B: Institution** | You mean the text | You mean what people expect to be enforced | Copying a law and expecting the same behaviour |
| **A: Poverty trap** vs **B: Debt overhang** | No saving or credit blocks a lumpy investment | Old lenders would capture the reward from new investment | Offering new loans when the problem is who gets the return |
| **A: Resource curse** vs **B: Dutch disease** | You mean the broad long-run harm from dependence | You mean the currency and sector channel | Assuming any resource discovery dooms growth |
| **A: Binding constraint** vs **B: Trap** | Relieving it would raise growth now | It also reproduces itself over time | Naming a trap without showing the loop |

### Interleaved Practice Set

All places and numbers below are invented.

> [!question] 1. The minister's claim  
> Output per worker is measured in thousands.
>
| Sector | Job share, before | Output, before | Job share, after | Output, after |
| --- | --- | --- | --- | --- |
| Farming | 60% | 2 | 40% | 3 |
| Factories | 10% | 10 | 8% | 14 |
| Informal services | 30% | 1.8 | 52% | 2.5 |
>
> A minister says: "Moving people off farms drove our growth." Is that right? Can you also conclude that deindustrialisation is premature?

> [!check]- Answer & Why  
> **Average before:** (0.60 × 2) + (0.10 × 10) + (0.30 × 1.8) = **2.74**
>
> **Average after:** (0.40 × 3) + (0.08 × 14) + (0.52 × 2.5) = **3.62**, about 32% higher.
>
> **With the old job shares and new output levels:** (0.60 × 3) + (0.10 × 14) + (0.30 × 2.5) = **3.95**
>
> The claim is wrong. Gains inside sectors drove the rise. The change in job mix *lowered* the result from 3.95 to 3.62, even though every sector improved. Many workers went to the sector with the lowest output per worker.
>
> **Premature deindustrialisation:** not established. Factory share fell from 10% to 8%, but you still need the peak's height, the income level when it peaked, and whether the fall lasts.

> [!question] 2. The missing pumps  
> Farmers in a district could earn much more with an irrigation pump. Most cannot save enough to buy one. The posted bank rate is low, but banks reject small farmers. The few who got money from relatives bought pumps and now earn far more. Officials propose buying more tractors for the district.
>
> (a) What should you test first? (b) What would separate a poverty trap from a slower-acting constraint?

> [!check]- Answer & Why  
> **(a) Test finance first.** A low posted rate does not mean credit is available. Those with outside cash invest and gain. Still compare them with others, since farmers with helpful relatives may also have better land or skills.
>
> Tractors do not address the pump problem. Their added value also depends on fuel, mechanics, land and how many tractors already exist.
>
> **(b) Look for all three trap parts.**
>
> - **Loop:** low income → no saving or credit → no pump → low income.
> - **Threshold:** a partial sum does little, but enough to buy a whole pump changes the path.
> - **Persistence:** households without help stay stuck, while those given a one-off grant stay better off after it ends.
>
> If most households can save up and buy a pump within a few seasons, finance may slow investment without creating a trap.

> [!question] 3. Gas and blame  
> A country finds gas. Its currency strengthens, clothing exports fall, and budgets come to rely on gas. It copies a respected savings rule for gas revenue, but the president can suspend it at will. A neighbour without gas grows faster. A commentator says: "Gas doomed this country. The savings rule proves leaders tried everything."
>
> Evaluate both sentences.

> [!check]- Answer & Why  
> **First sentence:** plausible mechanism, unproven verdict. The stronger currency and weaker clothing exports fit Dutch disease. They do not show that gas lowered long-run income.
>
> Apply the four checks:
>
> - **Timing:** did the slowdown begin after the discovery?
> - **Same ingredient elsewhere:** have other gas producers done well?
> - **Same result without it:** have similar countries without gas also stalled?
> - **Path change:** what happened when gas revenue rose or fell?
>
> One faster neighbour may differ in many other ways.
>
> **Second sentence:** false. A rule the restrained person can override at will may not shape expectations. Ask whether officials can carry it out, who enforces it and who can override it.

> [!question] 4. Cheap loans, no takers  
> A government owes far more than it can pay. Investors expect creditors to claim much of any future gain through higher taxes. Banks hold idle deposits, and firms borrow little. Tax records are also weak. The proposal is a cheaper business loan programme.
>
> Will it work? What would you examine instead?

> [!check]- Answer & Why  
> **Probably not much.** Idle deposits and weak borrowing point towards low or unsafe returns more than a shortage of funds.
>
> The likely mechanism is **debt overhang**: expected future taxes to repay old lenders reduce the reward from investing now.
>
> Examine whether **credible debt restructuring** would raise investors' expected return. Test this by checking whether investment plans respond to news about repayment terms.
>
> Better tax records may strengthen state capacity, but more collection alone does not remove the overhang. Its effect depends on who is taxed and what investors expect the revenue to pay for.

### Novel Transfer Challenge

> [!question] The remittance valley  
> Many families in an isolated valley receive money from relatives abroad. Local wages and rents have risen, and several furniture workshops have lost sales to imports. Workshops run generators because power often fails. Owners report that inspectors demand larger "fees" from any business that visibly grows. Many families keep savings in gold.
>
> Two changes happened last year:
>
> - **North side:** power became reliable, but workshop investment barely moved.
> - **South side:** a court effectively stopped the inspectors' demands. Outages continued, yet workshops expanded.
>
> A consultant concludes: "Remittances have trapped the valley. Fix power, schools, credit and courts all at once."
>
> What is your diagnosis, what remains uncertain, and what would you do first?

> [!check]- Answer & Why  
> **Leading candidate: owners cannot count on keeping their returns.** Demands rise with success, savings sit in a movable form, and investment grew where the demands stopped. This fits better than power being the main limit *right now*.
>
> **Uncertainty:** this is one comparison. North and South may differ in markets or skills, and the changes may have had different amounts of time to work. Check investment trends before the changes, similar firms on both sides, and which firms closed (the survivors may be the ones with political protection).
>
> **Remittances:** higher local wages and rents could squeeze firms that compete with imports, much like Dutch disease. This is an analogy to test. The facts do not show a self-reinforcing loop or a threshold, and remittances also raise families' incomes. "Trapped" is not established.
>
> **Schools and credit:** the facts give little evidence that either is binding.
>
> **First action:** make limits on inspector demands enforceable, with published fees, an appeal route and someone independent who can punish violations. Then track investment.
>
> **What next:** if workshops expand, outages may become the new binding constraint. Relieving one limit can move it elsewhere.


# Industrial Policy and the Full Audit

## Protected Industries, Opposite Fates

## Protected Industries, Opposite Fates

### Advance Organizer

You can already diagnose which constraint is holding an economy back. This chapter asks what happens when a government tries to build a particular industry, and how to judge the attempt.

Two quick refreshers:

- **Find the Binding Constraint:** fix the shortage that currently limits progress most, because easing other things may do little.
- **When the Simple Model Bends:** a simple model's prediction can fail when its assumptions, such as free entry and real competition, do not hold.

This unit adds three ideas:

1. **Industrial policy instruments.** *Industrial policy* means government action that favours chosen industries, and the instruments are its tools.
2. **Protection vs. competitiveness.** Being shielded from rivals is different from being able to beat them.
3. **Export discipline.** Support depends on selling to foreign buyers who are free to say no.

> [!question] Entry Prediction  
> A government largely shuts out foreign computers so that local firms can catch up. Several local firms compete with each other, and the law gives the protection a fixed eight-year life. Will local computers catch up with foreign ones in price and performance while the protection lasts?
>
> Commit to **yes** or **no**, and write one reason.

> [!check]- Answer & Why  
> In Brazil, which did roughly this, they did not catch up. Local machines improved, but stayed years behind. Local rivals and an end date were real pressures, yet they did not expose firms to the best sellers in the world while the wall stood. Keep your reason and test it against the cases below.

### Intuition to Formalism

#### Concrete: two bicycle factories

These factories and numbers are invented. A bicycle sells for $100 on the world market. Each factory spends $140 to make one.

The government adds a **tariff**, which is a tax on **imports** (goods bought from abroad), of 50%. Assume an imported bicycle now costs $150, and local factories charge the same.

Both factories get the same wall. The conditions around it differ:

- **Factory A** must **export** (sell abroad) 30 of every 100 bicycles to keep its cheap government loans. The tariff ends after year 8.
- **Factory B** has no export requirement and no end date.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Two factories behind identical walls. One has an end date on its gate and a dock with foreign buyers who can refuse its bicycles. The other has no dock, no end date and worn machines.](Attachments/ch08_it01_v1.jpg)
*Same wall, different pressure: a stylised contrast, not a portrait of any country.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

In the picture, the **same tariff wall** protects both. Only one factory has an **end date posted** and **buyers who can refuse**. The other has **no export dock** and **no end date**. Its **ageing machines** show what can happen, not what must happen. Factory B still earns more if it cuts costs. The difference is that it can survive without doing so.

#### Worked example: how much pressure does A feel?

**Step 1. Find the profit per bicycle in each market.** We do this because the wall changes only the home price.

- At home: $150 - 140 = 10$ profit.
- Abroad: $100 - 140 = -40$, a loss.

**Step 2. Add up 100 bicycles.** The export rule forces the two markets together.

$$
70(10) + 30(-40) = -500
$$

Factory A now loses $500, so it must change something. Factory B sells all 100 at home and gains $1,000.

**Step 3. Find the cost at which A breaks even.** Call the cost per bicycle $c$. This tells us how far the rule pushes.

$$
70(150 - c) + 30(100 - c) = 0 \;\Rightarrow\; 13{,}500 = 100c \;\Rightarrow\; c = 135
$$

**Step 4. Interpret.** The rule pushes cost from 140 only down to 135. Profits at home can pay for losses abroad. A 30% requirement is pressure, but weak pressure.

**Step 5. Add the end date.** When the wall falls, the home price drops to about $100. A must then reach a cost of $100 or lose money on every bicycle. This works only if A believes the date will hold.

> [!question] Faded Example  
> **Factory C** must export **50** of every 100 bicycles. Prices are unchanged.
>
> 1. Fill the blanks: $50(150 - c) + \_\_(\_\_ - c) = 0$, so $c = \_\_$.
> 2. Now the government also pays C $30 for each exported bicycle. What is the new break-even cost? What does meeting the export target now show?

> [!check]- Answer & Why
>
> 1. $50(150 - c) + 50(100 - c) = 0$, so $c = 125$. A larger export share leaves less home profit to cover foreign losses, so the pressure is stronger.
> 2. Each export now brings in $100 + 30 = 130$, so $50(150 - c) + 50(130 - c) = 0$ and $c = 140$. C can meet the target without cutting cost at all. **Exports bought with a large enough subsidy do not show that a firm is competitive.**

### Three Real Histories

#### South Korea: the heavy industry drive, 1973–1979

Korea pushed heavy industry, meaning capital-hungry sectors such as steel, ships, machinery and chemicals. A main tool was **directed credit**: the government steered cheap loans to chosen firms. The home market was also protected in places.

The wider export system set targets by firm, industry and market, and rewarded firms that met them with heavily subsidised credit. So Korea combined shelter with a scoreboard that someone checked. [core](https://core.ac.uk/download/51175966.pdf)

A study comparing targeted with untargeted industries, before and after 1973, found that targeted output grew by more than 100% relative to the others, and output per worker by more than 15%. Benefits persisted after the drive ended. [arxiv](https://arxiv.org/html/2505.20566v1)[ora.ox.ac.uk](https://ora.ox.ac.uk/objects/uuid:2b8c31bb-7907-49f9-9c16-3ef0627a80be)

Do not read this as a clean recipe. The drive was wound back after 1979, amid high inflation and strain in favoured industries. Its total cost and the share of success owed to it are still debated.

#### Brazil: the computer market reserve

A **market reserve** sets a market aside for domestic firms. Brazil restricted foreign computers from the 1970s, and its 1984 law was meant to run for eight years, to October 1992. The reserve did end in 1992. [educapes.capes.gov.br](https://educapes.capes.gov.br/bitstream/capes/731785/1/prologica-e-a-politica-nacional-de-informatica.pdf)

Economists Luzio and Greenstein found that Brazilian microcomputers advanced quickly, but typically lagged international price-for-performance by three to five years. They estimated that buyers lost benefits approaching 20% of what Brazil spent on microcomputers. [kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/faculty/research/detail/1995/measuring-the-performance-of-a-protected-infant-industry-the)

They also report that once the government publicly committed to dismantling protection, domestic firms cut prices sharply, closed inefficient product lines, and the survivors moved much closer to international standards. [core](https://core.ac.uk/download/4837781.pdf)

So Brazil had local rivals and a dated end. What it lacked was a requirement to win customers who could choose the world's best.

#### India: the licensing era

A **licence** here is government permission to produce. Under a 1951 law, India's system restricted both the entry of new firms and the expansion of existing ones. Imports were also heavily restricted. [discovery-pp.ucl.ac.uk](https://discovery-pp.ucl.ac.uk/id/eprint/17775/1/17775.pdf)

This protected established firms twice: from foreign sellers and from new or growing Indian ones. A familiar image is the Ambassador car, based on a 1950s British design and built for decades with modest changes.

About a third of industries were freed from licensing in 1985, and most of the rest in 1991. The results were uneven. One study found that afterwards, industries grew faster in states with pro-employer labour rules than in pro-worker ones. How to classify those state rules is disputed. The broader lesson fits your diagnostics work: removing one constraint can expose another. [researchonline.lse.ac.uk](https://researchonline.lse.ac.uk/id/eprint/3690/1/license_raj.pdf)[cep.lse.ac.uk](https://cep.lse.ac.uk/_NEW/PUBLICATIONS/abstract.asp?index=2353)

#### Representational: the same questions, three answers

| Question | Korea | Brazil computers | India licensing |
| --- | --- | --- | --- |
| Main instruments | Directed credit, export targets, some protection | Import controls, market reserve | Licences, capacity limits, import restrictions |
| Rivalry | Export markets exposed firms to world sellers | Local firms competed; foreign sellers largely shut out | Entry and growth restricted |
| Performance demand | Export results linked to credit | Rules centred on national ownership and technology, not winning foreign buyers | No general results test for keeping protection |
| Exit | Drive wound back after 1979 | Eight-year term in 1984 law; ended 1992 | No scheduled end; dismantled in 1985 and 1991 |

The histories are messier than the factory picture. Brazil had an end date, and Korea's success did not come from a single dated expiry on each support.

#### Abstract: the invariant rule

```mermaid
flowchart TD
    P["Protection: tariff, ban, reserve or licence"] --> S["Home buyers have fewer ways to walk away"]
    S --> Q{"What still pressures the firm?"}
    Q --> R["Rivalry: who can take its customers?"]
    Q --> D["Performance demand: what is lost if it misses?"]
    Q --> E["Exit: when does support end?"]
    Q -->|"Nothing"| N["Little forces improvement"]
    R --> I["Pressure to cut cost and raise quality"]
    D --> I
    E --> I
    I --> A{"Can the firm respond? Skills, finance, power"}
    A -->|"Yes"| C["Competitiveness may follow"]
    A -->|"No"| F["Stays behind or closes"]
```

> **Rule:** Protection changes whom a firm must beat. It does not by itself make the firm able to beat anyone. Ask about **rivalry**, **performance demands** and **exit**, then ask whether the firm can respond.

### First-Principles Mechanism & Misconceptions

#### The causal why

Improving is costly and uncomfortable. A firm has strong reason to do it when failing to improve loses customers, support or survival. Protection weakens the first of these at home.

**Competitiveness** means winning a sale from a buyer who can go elsewhere, at a price that covers cost without special support. A protected firm can have large sales and high profits without it.

**Export discipline** tries to restore the pressure. It needs two parts:

- **An outside judge:** the foreign buyer, whom your government cannot order to purchase.
- **A consequence:** support shrinks or stops when the firm misses the target.

If either part is missing, the discipline is weak.

#### The instruments and their catch

| Instrument | What it does | What to check |
| --- | --- | --- |
| Tariff | Taxes imports | Does any strong rival remain? |
| Quota, ban or reserve | Limits or blocks outside sellers | Can home prices drift far from world prices? |
| Licence | Controls who may produce or expand | Does it block domestic challengers too? |
| Subsidy | Pays part of the cost or adds to revenue | Does payment depend on results? |
| Directed credit | Steers cheaper loans to chosen firms | Do loans stop after failure? |
| Export target | Sets a foreign sales goal | Are sales subsidised, and is the target enforced? |

#### Boundary conditions

- **Pressure is not ability.** Without skilled workers, finance or reliable power, a firm may fail however hard it is pushed.
- **World demand matters.** A global slump can make a capable firm miss its target, and a boom can flatter a weak one.
- **Exports are not automatically a test.** A firm selling scarce oil can export heavily while its management stays poor.

#### Misconception 1: "Protection reliably builds competitive industries"

> [!question] Predict  
> If a wall gives local firms higher prices and more profit, will they use the money to catch up?

> [!check]- Answer & Why  
> **Refute:** they may, but nothing about the wall requires it. Profit can be spent on upgrading or simply kept. Brazil's computer makers improved but remained years behind, even with local competition and a legal end date.
>
> **Repair:** protection buys time and revenue. What firms do with them depends on the surrounding pressures and on their ability to respond.

#### Misconception 2: "Industrial policy always fails"

> [!question] Predict  
> If Brazil and India show serious problems, does it follow that government should never be able to help an industry become competitive?

> [!check]- Answer & Why  
> **Refute:** no. Korea's targeted industries grew strongly relative to untargeted ones, with gains that outlasted the drive.
>
> **Repair:** "industrial policy" covers very different designs in very different settings. Judge the instruments, pressures and capabilities in the case at hand. One success does not show that copying its tools will work elsewhere.

### Contrasting Cases

| Case | What the government does | Verdict on pressure |
| --- | --- | --- |
| Example 1 | Cheap loans for shipbuilders, cut off if foreign orders miss a checked target | Strong export discipline, provided the cut-off is carried out |
| Example 2 | A ten-year import ban with six local phone makers competing | Some rivalry and an exit date, but no export discipline |
| Example 3 | A permanent payment on every exported shirt, with no target or review | Encourages exports, but weak discipline |
| Non-example | The same basic schooling funded for all children | Can raise productivity, but it does not favour a chosen industry |

The key contrast is between Examples 1 and 3. Both mention exports. Only Example 1 can take support away for poor results.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why the same tariff can sit beside improvement in one industry and stagnation in another.

> [!check]- Answer & Why  
> The tariff weakens pressure from foreign sellers at home. What happens next depends on the pressure that remains (domestic rivals, enforced performance demands, a believed end date) and on whether firms have the skills, finance and infrastructure to respond. The tariff's size alone does not tell you the outcome.

> [!question] 2. Discrimination  
> Which scheme has export discipline?
>
> A. Cheap loans to any firm that exports something, renewed automatically.  
> B. Cheap loans that shrink if a yearly export target is missed.  
> C. A ten-year import ban with five competing local firms.

> [!check]- Answer & Why  
> **B.** It combines a foreign buyer's judgement with a consequence. A has exports, but even one token shipment keeps the loans. C has domestic rivalry and an end date, but no foreign sales requirement. You would still check that B's target is enforced and that exports are not being bought with other subsidies.

> [!question] 3. Novel transfer  
> A country proposes a 40% tariff on solar panels. Three local assemblers will receive cheap loans "until the industry is mature". Each must report its export sales every year. Assess the plan and propose two changes.

> [!check]- Answer & Why
>
> - **Rivalry:** three assemblers may compete, but the tariff weakens foreign competition. Check that they can lose customers to one another and that new firms can enter.
> - **Performance demand:** reporting exports is not a demand. Nothing happens if sales are zero.
> - **Exit:** "until mature" sets no date and no measure.
> - **Ability:** ask whether power, skills, finance or something else is the binding constraint.
>
> Reasonable changes: reduce loans when a stated export or cost target is missed, and publish a schedule for lowering the tariff. These raise pressure but do not guarantee success. Home buyers also pay more while the wall stands, which belongs in your judgement.

> [!question] 4. Spiral link: Similar Start, Different Finish  
> Around 1970, Brazil had higher income per person than Korea. By 1990, Korea was well ahead. A classmate says, "Export discipline explains the whole gap." What is wrong with that claim?

> [!check]- Answer & Why  
> It moves from a plausible mechanism to a complete explanation. Rival explanations include differences in capital accumulation, schooling, institutions and economic stability. Brazil's severe debt troubles in the 1980s are one major example. Comparing a few industries or policies also does not show what each country's income would have been otherwise, which is the counterfactual baseline. A defensible claim is that export pressure may have contributed, alongside other causes.

### Retention Anchors

**Primitives**

- **Instruments:** tariffs, import limits, licences, subsidies, directed credit, export targets.
- **Protection:** a shield from rivals.
- **Competitiveness:** winning free buyers without that shield or special support.
- **Export discipline:** an outside buyer's verdict plus a consequence at home.

**Causal edges**

- More protection → less pressure from the excluded sellers.
- Enforced export demand → performance becomes harder to hide.
- Larger export subsidy → exports reveal less about competitiveness.
- Pressure + ability to respond → improvement becomes more likely, not certain.

**Refuted misconceptions**

- "Protection reliably builds competitive industries." It does not require firms to improve.
- "Industrial policy always fails." Korea is important contrary evidence, though not a universal recipe.
- "Any export proves competitiveness." Subsidies or natural resources can support exports.

**Three questions to carry forward:** Who can take its customers? What happens if it underperforms? When does support end?

## The Case for Intervention, Put to the Test

## The Case for Intervention, Put to the Test

### Advance Organizer

In *Protected Industries, Opposite Fates*, shielded industries ended up in very different places. This unit gives you a way to judge a proposal **before** its fate is known.

The pitch usually sounds like this: "Our new industry loses money today, but it will learn. Support it now and the country wins later."

You already own two of the tools needed:

- **Spillovers** (from *Spillovers and Corrective Prices*): when an activity benefits people who don't pay for it, the market tends to produce too little of it.
- **Present value** (from *Growth, Interest, and the Value of Later Money*): money arriving later is worth less today, so $X in year $t$ is worth $X/(1+r)^t$ now, where $r$ is the interest rate.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Two new firms each lose money while learning. Firm A's improved methods stay inside Firm A. Firm B's engineers leave and carry the methods to other local firms. Which has the stronger case for public support?
> 2. Support costs $100m today. The industry survives and returns $150m, all of it six years from now. The interest rate is 10%. Was the support worth it?

> [!check]- Answer & Why
>
> 1. **Firm B.** Firm A collects the reward for its own learning, so it already has a reason to pay for it. Firm B creates value that it cannot charge for.
> 2. **No.** $150/1.1^6 = 150/1.772 \approx \$84.7\text{m}$, which is less than $100m. Survival and even a larger dollar total are not enough.

### Intuition to Formalism

#### Scene 1: a battery workshop gets better

A new plant makes battery packs. The same pack can be bought from abroad for $90. This is the **world price**.

| Total packs ever made | Cost per pack | Compared with $90 |
| --- | --- | --- |
| 1,000 | $125 | loses |
| 2,000 | $100 | loses |
| 4,000 | $80 | competes |

Each time total experience doubles, cost falls 20%: $125 \times 0.8 = 100$, then $100 \times 0.8 = 80$. Workers make fewer mistakes and managers fix bottlenecks. Falling cost from accumulated production is **learning-by-doing**.

Now ask who gets the benefit of that learning.

```mermaid
flowchart TD
    A["Plant produces today at a loss"] --> B["Experience lowers cost"]
    B --> C["Stays inside the plant"]
    B --> D["Spreads to other firms"]
    C --> E["Plant earns it back later"]
    E --> F["Investors have a reason to fund it"]
    D --> G["Others gain without paying"]
    G --> H["Plant invests less than society would want"]
```

A **learning-by-doing spillover** is the part of this learning that lowers costs for *other* firms that did not pay for it. It is an external benefit created by producing.

The left branch is ordinary investment. A firm that loses now and profits later needs money up front, not necessarily government help. (This assumes lenders will fund a sound plan. A claim that they won't is a different argument and needs its own evidence.)

A real measurement shows both branches at once. In memory chips from 1974 to 1992, costs showed average learning rates of 20 percent, and a firm learned three times as much from its own extra output as from another firm's. The same study found that learning crossed national borders just as readily as it passed between firms in one country. A country paying for that learning would share the benefit with foreigners. [econpapers.repec.org](https://econpapers.repec.org/RePEc:ucp:jpolec:v:102:y:1994:i:6:p:1200-1227)

#### Scene 2: the warehouse and the mango farmers

Farmers would plant export mangoes if there were a cold warehouse nearby. An investor would build the warehouse if there were enough mangoes. A warehouse cannot be imported. Payoffs are in $ millions of present value, written as (warehouse owner, farmers):

|  | Farmers plant | Farmers don't plant |
| --- | --- | --- |
| **Warehouse built** | (+20, +30) | (−40, 0) |
| **Not built** | (0, −25) | (0, 0) |

Both investing creates 50 of value. But if nothing exists yet, neither side wants to move first, so both can stay at zero.

This is a **coordination failure**: everyone would gain by moving together, but no one is willing to move alone. Nobody needs to learn anything here.

A fix can be cheap. Suppose the government credibly promises to cover the owner's loss if farmers don't plant. The owner now cannot lose, so builds. Farmers see the warehouse and plant. The promise is never paid.

The problem would not need government if one firm could own both sides, if the parties could sign an enforceable joint contract, or if the missing piece could simply be bought from abroad.

#### The abstract rule: three gates

The **infant-industry payoff test** asks whether temporary support for a young ("infant") industry pays off. First name the reason the market gets it wrong. Then clear two further gates, which economists often call the Mill and Bastable tests.

```mermaid
flowchart TD
    P["Proposal to support an industry"] --> Q1{"Gate 1: a named market failure?"}
    Q1 -->|No| X["Reject the stated case"]
    Q1 -->|"Spillover or coordination"| Q2{"Gate 2: stands alone after support ends?"}
    Q2 -->|No| X
    Q2 -->|Yes| Q3{"Gate 3: PV of gains exceeds PV of costs?"}
    Q3 -->|No| X
    Q3 -->|Yes| Y["Case passes, if the estimates hold"]
```

**Gate 2** means that without any support, the industry's cost per unit $c$ is no higher than the world price $P_w$.

**Gate 3** compares two present values. For each year $t$, with quantity $Q_t$:

$$
\text{Cost during support} = (c_t - P_w)\,Q_t + m \times S_t
$$

$$
\text{Gain afterwards} = (P_w - c_t)\,Q_t + E_t
$$

- $S_t$ is the subsidy paid.
- $m$ is the extra damage from raising each public dollar (the deadweight loss of the taxes).
- $E_t$ is the spillover benefit to other firms.

Why isn't the whole subsidy a cost? Most of it is a **transfer** from taxpayers to the firm. What society actually loses is the extra resources used to make something that could have been bought for less, plus the damage done by raising the money.

Count only gains that **would not have happened anyway**.

### Worked Example: the battery plant, fully audited

This is a fresh set of assumed numbers. The plant makes 1 million packs a year, so every $1 per pack equals $1m. The world price is now $100. The subsidy covers the gap in years 1 and 2. Also, $m = 0.20$, $r = 10\%$, and the plant is obsolete after year 5. Each year from 3 to 5, its experience saves other local firms $15m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 345" role="img" aria-label="Cost per pack above the world price in years 1 and 2 and below it in years 3 to 5, with spillover benefits shown separately" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px">  
<title>Battery plant cost gap (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" fill="currentColor" font-weight="bold">Gap against the world price (svg_diagram)</text>  
<rect x="90" y="60" width="80" height="120" fill="`#d9534f`" fill-opacity="0.55" stroke="`#d9534f`" />  
<rect x="190" y="140" width="80" height="40" fill="`#d9534f`" fill-opacity="0.55" stroke="`#d9534f`" />  
<rect x="290" y="180" width="80" height="20" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<rect x="390" y="180" width="80" height="40" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<rect x="490" y="180" width="80" height="40" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<line x1="70" y1="180" x2="600" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="600" y="172" text-anchor="end" fill="currentColor">World price $100</text>  
<text x="130" y="52" text-anchor="middle" fill="currentColor">cost $130</text>  
<text x="130" y="125" text-anchor="middle" fill="currentColor">$30m</text>  
<text x="230" y="132" text-anchor="middle" fill="currentColor">cost $110</text>  
<text x="230" y="165" text-anchor="middle" fill="currentColor">$10m</text>  
<text x="330" y="216" text-anchor="middle" fill="currentColor">$95: +$5m</text>  
<text x="430" y="236" text-anchor="middle" fill="currentColor">$90: +$10m</text>  
<text x="530" y="236" text-anchor="middle" fill="currentColor">$90: +$10m</text>  
<text x="130" y="256" text-anchor="middle" fill="currentColor">Year 1</text>  
<text x="230" y="256" text-anchor="middle" fill="currentColor">Year 2</text>  
<text x="330" y="256" text-anchor="middle" fill="currentColor">Year 3</text>  
<text x="430" y="256" text-anchor="middle" fill="currentColor">Year 4</text>  
<text x="530" y="256" text-anchor="middle" fill="currentColor">Year 5</text>  
<text x="270" y="293" text-anchor="end" fill="currentColor">Spillover to other firms</text>  
<rect x="290" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<rect x="390" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<rect x="490" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<text x="330" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="430" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="530" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="320" y="335" text-anchor="middle" fill="currentColor">Above the line: extra cost. Below the line: the plant's own gain.</text>  
</svg>

**Step 1. Name the failure.** Local firms gain $15m a year without paying. That is a learning spillover. *Why first:* without it, there is no stated reason the plant's investors would undervalue the project.

**Step 2. Check that it stands alone.** From year 3, cost is $95 and then $90, below $100. *Why:* an industry that always needs support never reaches the payoff phase.

**Step 3. Price the costs.** Year 1 costs $30 + 0.2 \times 30 = 36$. Year 2 costs $10 + 0.2 \times 10 = 12$.

$$
PV_{cost} = \frac{36}{1.1} + \frac{12}{1.21} = 32.7 + 9.9 = 42.6
$$

**Step 4. Price the gains.** *Why discount:* these arrive later than the costs.

| Year | Discount factor $1/1.1^t$ | Own gain, PV | Spillover, PV |
| --- | --- | --- | --- |
| 3 | 0.751 | $5 \to 3.8$ | $15 \to 11.3$ |
| 4 | 0.683 | $10 \to 6.8$ | $15 \to 10.2$ |
| 5 | 0.621 | $10 \to 6.2$ | $15 \to 9.3$ |
| **Total** |  | **16.8** | **30.8** |

**Step 5. Judge.** Total gains are $16.8 + 30.8 = 47.6$, above costs of 42.6. **It passes by about $5m.**

**Step 6. Find what would overturn it.** The spillover must cover $42.6 - 16.8 = 25.8$. The three discount factors add to 2.055, so the break-even spillover is $25.8/2.055 \approx \$12.6\text{m}$ a year. The verdict depends heavily on a number that is hard to measure.

Notice the pattern. The plant alone would be a bad private investment, with gains of 16.8 against its own discounted losses of about 35.5. Society can still come out ahead because others gain too.

> [!question] Faded Example: finish the audit  
> A motor plant has a learning spillover (gate 1) and is cheaper than imports from year 2 (gate 2).
>
> - Year 1: cost gap $20m, subsidy $20m, $m = 0.25$.
> - Years 2 and 3: own gains $6m and $8m. Spillover $9m in each year.
> - Discount factors: year 1 = 0.909, year 2 = 0.826, year 3 = 0.751.
>
> The first step is done: year 1 cost is $20 + 0.25 \times 20 = 25$. (a) Does it pass gate 3? (b) Now suppose half the spillover goes to foreign firms, and you judge from the country's point of view.

> [!check]- Answer & Why  
> (a) Cost PV is $25 \times 0.909 = 22.7$. Own gains are $6 \times 0.826 + 8 \times 0.751 = 11.0$. Spillover is $9 \times (0.826 + 0.751) = 14.2$. Total gains of 25.2 exceed 22.7, so it **passes**.
>
> (b) The home spillover halves to 7.1. Gains become $11.0 + 7.1 = 18.1$, below 22.7, so it **fails** for this country. The world may still gain, but this country's taxpayers would be paying partly for other countries' benefit.

### First-Principles Mechanism & Misconceptions

#### Why the market can fall short

A firm invests when **its own** returns beat its costs. A spillover is a return that lands on someone else's books. So some projects are worth doing for society but not for the firm.

From the corrective-price rule, the matching support is a subsidy sized to the **external benefit**. It should not be sized to however large the firm's loss happens to be.

Three conditions limit the case:

- **Learning usually flattens.** Each new 20% cut needs another doubling, which takes more and more output.
- **The target moves.** Foreign producers learn too, so $P_w$ may fall while the infant is catching up.
- **Support can weaken the push to learn.** A firm guaranteed its home market may feel little pressure to cut cost. Having to sell abroad (export discipline) tests whether learning is real.

#### Misconception 1: "Any industry that learns deserves protection"

**Predict.** A call centre halves its handling time over three years. Should imports of call services be restricted to help it?

**Refute.** Almost every activity involves learning. If the call centre keeps the improvement, its own future profits already reward it. Restricting imports would make local buyers pay for something the firm had reason to do anyway.

**Repair.** Ask: *who benefits from the learning without paying?* Learning alone does not open gate 1. A measured spillover can.

#### Misconception 2: "It survived, so the support was worth it"

**Predict.** A protected industry now exports. Is the case closed?

**Refute.** Exporting speaks to gate 2 only. In the entry example, $150m returned on $100m still lost in present value. The industry might also have appeared later without support, so only the *head start* counts as a gain.

**Repair.** Compare the discounted gains **over what would have happened anyway** with the discounted costs.

### Contrasting Cases

**France, cotton spinning.** The Napoleonic wars cut some regions of the French Empire off from British competition more than others. The better-shielded regions expanded machine spinning more, and remained more active in it over the long run. Their higher industrial output per person lasted into the second half of the 1800s, but not beyond. The author also notes that France already had the underlying conditions that made the new technology profitable once British competition was held back. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)[cepr](https://cepr.org/article/temporary-protection-and-technology-adoption-evidence-napoleonic-blockade)

**United States, tinplate.** After the 1890 tariff (a tax on imports), a domestic industry took off. Douglas Irwin estimated that without the tariff, production would still have started about ten years later, as local input prices fell toward British ones. The tariff sped things up, but did not pass a cost-benefit test. [econpapers.repec.org](https://econpapers.repec.org/RePEc:nbr:nberwo:6835)

**Brazil, microcomputers.** Producers were strongly protected until 1990. They improved quickly, but their best price-for-performance usually trailed world markets by three to five years. Buyers' losses were large, approaching 20% of what the country spent on microcomputers. [kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/faculty/research/detail/1995/measuring-the-performance-of-a-protected-infant-industry-the)

| Case | Gate 2: stands alone? | Gate 3: worth it? | Lesson |
| --- | --- | --- | --- |
| French cotton | Largely yes | Not settled by this evidence | Temporary shelter *can* work |
| US tinplate | Yes | No, on Irwin's estimate | Success can cost too much |
| Brazil computers | Had not caught up | Doubtful, given large buyer losses **[Inference]** | Fast progress can still be too slow |
| **Non-example:** call centre | Yes | Not a public question | Private learning is not a market failure |

Protection does not reliably build competitive industries, and it does not always fail. You have to run the gates each time.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why learning-by-doing by itself does not justify support, and what has to be added. Then list the three gates.

> [!check]- Answer & Why  
> Learning the firm keeps is rewarded through its own later profits, so it already has a reason to invest. A case needs a failure such as learning that spreads to non-payers, or a coordination failure.
>
> The gates are: (1) name the failure, (2) stand alone at the world price without support, (3) discounted gains exceed discounted costs, counted against what would have happened anyway.

> [!question] 2. Discrimination  
> Label each claim as a spillover, a coordination failure, or neither as stated.
>
> - A. A software firm loses money while its staff, who stay for years, learn its own system.
> - B. An airline won't open an island route without hotels, and no one will build hotels without flights.
> - C. The first flower exporter works out how to grow for foreign buyers, and neighbouring farms copy it.
> - D. "This car plant will employ 5,000 people."

> [!check]- Answer & Why
>
> - **A: neither.** The firm keeps the learning.
> - **B: coordination failure.** Each side's investment pays only if the other moves.
> - **C: spillover.** Neighbours gain knowledge without paying for it.
> - **D: neither as stated.** Those workers may have had other productive jobs (opportunity cost). No market failure has been identified.

> [!question] 3. Novel transfer  
> A government plans to block scooter imports for eight years. Domestic cost starts at $1,500 and falls 10\% with each doubling of total output. Four doublings are expected. The world price is $1,000. In present value, the full social cost is $500m, the industry's own later gains are $200m, and home spillovers are estimated at $150m to $400m. The support will be paid for through higher scooter prices, and riders have few other ways to get around.
>
> (a) Does it stand alone? (b) What if the world price falls 5% over those years? (c) Judge gate 3. (d) Who mainly bears the cost?

> [!check]- Answer & Why  
> (a) $1500 \times 0.9^4 = 1500 \times 0.6561 \approx \$984$. It clears $1,000, but only barely.
>
> (b) The world price becomes $950, below $984, so it **fails gate 2**. The $200m of own gains can no longer be relied on.
>
> (c) Even with the price at $1,000, spillovers must be at least $500 - 200 = \$300\text{m}$. The estimated range runs both below and above that, so the case is **not established**. Better spillover evidence could change the call.
>
> (d) Mostly riders. Their demand is inelastic because they have few outside options. It makes no difference that no law calls this a tax on riders.

> [!question] 4. Spiral link: corrective prices and present value  
> (a) In a different plant, each pack loses $30 today and creates $8 (present value) of benefit for other firms. What per-pack subsidy does the corrective-price rule support? Will that alone get the pack made?
>
> (b) Redo the worked battery example at $r = 20\%$. Discount factors for years 1 to 5 are 0.833, 0.694, 0.579, 0.482, 0.402.

> [!check]- Answer & Why  
> (a) **$8**, the external benefit. The pack gets made only if the firm's own future learning gains are worth at least $30 - 8 = \$22$. A $30 subsidy would pay more than the spillover justifies.
>
> (b) Costs are $36 \times 0.833 + 12 \times 0.694 \approx 38.3$. Own gains are about 11.7 and spillovers about 21.9, for a total of 33.7. It now **fails**. Costs come early and gains come late, so a higher interest rate shrinks the gains more.

### Retention Anchors

**Primitives**

- **Learning-by-doing spillover:** one firm's production experience lowers others' costs without payment.
- **Coordination failure:** all gain by moving together, none by moving alone.
- **Infant-industry payoff test:** name the failure, stand alone, pay back in present value.

**Causal edges**

- Benefit lands on others → firm undercounts it → too little investment → a subsidy sized to that benefit can help.
- Each side waits for the other → nothing gets built → a credible guarantee or joint plan can move both.
- Costs early, gains late → higher $r$ → weaker case.
- Spillovers leak abroad → smaller national gain.

**Refuted**

- "It learns, so protect it." Private learning is ordinary investment.
- "It survived, so it paid." Survival ignores timing, cost and what would have happened anyway.
- "Protection builds competitive industries." Sometimes it does, and the record includes costly successes and lags that did not close.

## Tariffs Are Taxes

## Tariffs Are Taxes

### Advance Organizer

**Where you are:** Chapter 8 asks whether a government should push a particular industry to grow. This unit audits the most visible tool for doing that.

A **tariff** is a tax on a good as it crosses the border into a country. The firm that brings the good in (the **importer**) is billed by customs.

**What you need from earlier units:**

- **ch08.it02:** An argument for helping an industry is only the start, because the later gains still have to repay the costs.
- **ch01.it07:** When sellers have pricing power, a price can rise by more than the tax, and it can be slow to fall.
- **ch02.it02:** Doubling a tax rate roughly quadruples the value destroyed by lost trade, in the simple model.

**The problem this solves:** "We will tax foreign steel, foreigners will pay, and factory jobs will return." You will learn to test each part of that sentence.

> [!question] Entry Prediction  
> A government puts a tariff on imported washing machines. Domestic washer makers are not taxed. Clothes dryers are not taxed either.
>
> Commit to an answer for each: (1) What happens to the price of imported washers? (2) Of domestic washers? (3) Of dryers?

> [!check]- Answer & Why  
> All three can rise. After the 2018 US washer tariffs, washer prices jumped about 12 percent, and untaxed dryers became more expensive too.  
> [aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)  
> Domestic makers faced weaker foreign competition, so they could charge more. Washers and dryers are often bought as a pair and priced alike, so sellers spread the increase across both. The bill to buyers can therefore be larger than the tax the government collects.

### Concrete-to-Abstract Model

#### Concrete: follow one item

A store sells an imported item for $100. Of that, $50 is the price at the border. The other $50 covers trucking, warehousing and the store's margin.

A 10% tariff arrives, and the foreign seller does not lower its price.

| Stage | Before | After | Change in dollars | Change in percent |
| --- | --- | --- | --- | --- |
| Cost at the border, tariff included | $50 | $55 | +$5 | +10% |
| Store price | $100 | $105 | +$5 | +5% |

The store price rose only half as much **in percent**, yet the shopper paid the **whole** $5 tax. The percent is smaller only because the store price is a bigger starting number.

#### Representational: where the pressure travels

```mermaid
flowchart TD
    T["Tariff on imported steel"] --> L["Legal payer: importer at customs"]
    L -->|"bargains price down"| E["Foreign exporter earns less per unit"]
    L -->|"passes cost forward"| B["Buyers of imported steel pay more"]
    T -->|"weaker foreign competition"| D["Domestic steelmakers raise prices"]
    B --> I["Firms that use steel face higher costs"]
    D --> I
    I --> C["Higher prices, lost orders, pressure on jobs"]
    T -->|"may provoke"| R["Foreign tariffs on your exports"]
    R --> X["Your exporters lose sales"]
```

#### Three new ideas

- **Tariff incidence** is who really bears a tariff: foreign exporters, importers, firms further along, or final consumers. It is economic incidence applied to a border tax.
- **Downstream input costs** are the higher costs for firms that *use* the protected good to make something else. "Downstream" means later in the production chain, as a carmaker is downstream of a steel mill.
- **Retaliation** is a trading partner answering your tariff with its own tariff on your exports.

**The invariant (what stays true in every case):** for each imported unit still bought,

$$
\text{tariff per unit} = \text{rise in the buyer's tariff-included cost} + \text{fall in the exporter's price}
$$

This equation covers only the tariff itself. Domestic price increases, downstream damage, retaliation and lost trade come **on top**.

#### Why buyers can end up with most of it

Recall the burden-share formula. Here $\varepsilon_S$ is how strongly foreign supply responds to price, and $\varepsilon_D$ is how strongly domestic demand responds, both written as positive numbers.

$$
\text{buyers' share} = \frac{\varepsilon_S}{\varepsilon_S + \varepsilon_D}
$$

Suppose foreign sellers can easily ship elsewhere ($\varepsilon_S = 10$), while buyers have trouble switching ($\varepsilon_D = 1$). Buyers bear $10/11$, about 91%.

These two numbers are illustrative. The formula also assumes many competing sellers, so it cannot by itself explain the washer and dryer result.

#### What the studies measured: 2018–19 and 2025

| Study and episode | What it looked at | What it found |
| --- | --- | --- |
| Fajgelbaum and co-authors, 2018 | Import prices and the whole economy | Full pass-through. Buyers of imports lost $51 billion, and the net national loss was $7.2 billion after counting tariff revenue and producer gains |
| Flaaen, Hortaçsu and Tintelnot, 2018 washers | Store prices and jobs | About 1,800 added jobs, at roughly $815,000 a year in consumer cost for each |
| Kiel Institute, 2025 | Shipment records at the border | Foreign exporters absorbed about 4%, and US importers about 96% |
| Amiti, Heise and Weinstein (New York Fed blog), 2025–26 | Border, factory and store prices | Nearly 90% passed into import prices. Consumer goods prices rose about a quarter of a percent per percentage point of average tariff after a year [The Return to Protectionism +3](https://www.nber.org/index%2Ephp/papers/w25638) |

The first row shows **transfer versus destroyed value**. Of the $51 billion buyers lost, about $44 billion moved to the government and to domestic producers. The remaining $7.2 billion was a net loss to the country.

**Do not misread the "quarter."** It does *not* mean consumers paid a quarter of the tax and foreigners paid the rest. It compares a percent change in all sampled consumer goods prices, including US-made goods, with the tariff rate on imports. Your $100 item showed how a smaller percent can still carry the whole dollar cost.

The New York Fed authors also found that about a third of the consumer price effect came through US-made goods, which respond more slowly than imports. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/)

So before comparing two pass-through numbers, ask four questions:

1. At which stage: border, factory or store?
2. Divided by what: the tax in dollars, or the tariff rate in percentage points?
3. Over how long?
4. Compared with what would have happened otherwise?

> [!question] Check  
> One report says "about 90% pass-through." Another says "about 25%." Can both be right about the same tariffs?

> [!check]- Answer & Why  
> Yes. The first can describe how much of the tariff shows up in the import price at the border. The second can describe how much consumer goods prices rise for each point of tariff. They use different prices and different denominators, so subtracting one from the other means nothing.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a steel tariff

All numbers here are invented to show the method. Quantities are held fixed so you can see where the money moves.

- Imported steel costs $1,000 per tonne before the tariff.
- The tariff is 25%.
- The foreign seller cuts its price to $980.
- Domestic steelmakers raise their price from $1,000 to $1,150.
- A shelf maker buys 400 imported tonnes and 600 domestic tonnes.

**Step 1: find the new imported cost.** The tax applies to the new, lower price.

$$
980 \times 1.25 = 1{,}225
$$

**Step 2: split the tax.** The tax is $980 \times 0.25 = \$245$ per tonne. The buyer pays $225 more, and the exporter receives $20 less. Check: $225 + 20 = 245$. Buyers bear $225/245 \approx 92\%$.

**Step 3: count the downstream input cost.** The domestic steel counts too, although no tax is collected on it.

$$
(400 \times 225) + (600 \times 150) = 90{,}000 + 90{,}000 = \$180{,}000
$$

**Step 4: see where it goes.**

| Flow | Amount | Why |
| --- | --- | --- |
| Treasury collects | $98,000 | $400 \times 245$ |
| Of that, exporters bear | $8,000 | $400 \times 20$ |
| So the shelf maker bears, through imports | $90,000 | $98{,}000 - 8{,}000$ |
| Shelf maker also pays domestic mills | $90,000 | $600 \times 150$ |

The shelf maker pays $180,000 more, far above the $90,000 of tax it bears.

**Step 5: follow the next links.** The shelf maker can raise prices, accept lower profit or cut production. Foreign shelf makers still buy cheaper steel, so unless shelves are also protected, orders can shift to them.

#### Same goal, different tool: a production subsidy

A **production subsidy** pays domestic mills for each tonne they make. To give them the same $1,150 per tonne while the market price stays at $1,000, pay $150 per tonne.

| On these 1,000 tonnes | Tariff | Subsidy |
| --- | --- | --- |
| Domestic mills receive per tonne | $1,150 | $1,150 |
| Shelf maker's added cost | $180,000 | $0 |
| Government budget | +$98,000 | −$90,000 |
| Downstream input cost problem | Yes | No direct one |

Raising $90,000 in taxes has its own cost. If each public dollar costs the economy $1.30 (an assumed figure), the cost is $117,000.

The subsidy is not automatically a good idea. Apply what you learned in ch03.it04:

- **Who ends up with the money?** It may raise owners' profits or land values more than output or wages.
- **Is it additional?** Some subsidised tonnes would have been made anyway.
- **Will partners respond?** Subsidies can also provoke foreign tariffs.
- **Will the industry become competitive?** Neither tool ensures it. Recall export discipline and the infant-industry payoff test.

The subsidy's main advantage is that it helps the target without taxing the target's customers, and its cost is visible in the budget.

#### Faded practice: your turn

> [!question] Complete the audit  
> Imported aluminium costs $2,000 per tonne. A 10\% tariff arrives, and the foreign seller cuts its price to $1,960. Domestic aluminium rises from $2,000 to $2,100. A can maker buys 200 imported and 300 domestic tonnes.
>
> Step 1 is done for you: the new imported cost is $1{,}960 \times 1.10 = \$2{,}156$.
>
> 2. Split the tax per tonne between buyer and exporter.
> 3. Find the can maker's total added cost.
> 4. Find the tariff revenue, and explain why it differs from step 3.
> 5. Find the budget cost of a subsidy giving domestic producers the same $2,100, at $1.30 per public dollar.

> [!check]- Answer & Why  
> 2. The tax is $196. The buyer pays $156 more (about 80%), and the exporter receives $40 less (about 20\%). They add to $196.  
> 3. $(200 \times 156) + (300 \times 100) = 31{,}200 + 30{,}000 = \$61{,}200$.  
> 4. Revenue is $200 \times 196 = \$39{,}200$. Exporters bear $200 \times 40 = \$8{,}000$ of it, so the can maker bears $31,200 through imports. It then pays another $30,000 to domestic producers, which never reaches the Treasury.  
> 5. The payment is $300 \times 100 = \$30{,}000$, with an economic cost of $30{,}000 \times 1.30 = \$39{,}000$.

#### Misconception repair 1: "Foreign producers simply pay it"

**What is true:** exporters *can* bear part of it by cutting prices, especially if they have few other buyers. They can also lose sales even without cutting prices.

**What is wrong:** treating the foreign seller as the automatic payer. The border studies above found that most of the cost stayed with US buyers.

The legal side shows the same split between who is billed and who bears. In February 2026 the US Supreme Court struck down the tariffs imposed under one emergency-powers law. Those duties became refundable to importers, who had paid about $129 billion by December 2025 on most of the affected imports. A refund goes to the firm that paid customs, even if that firm had already passed the cost to someone else. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

Prices need not fall back either. An early Federal Reserve staff study found no sign of producer prices falling in the five months after the ruling. Replacement tariffs, slow price adjustment or expected new tariffs could all contribute. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

#### Misconception repair 2: "Protecting an input industry raises factory jobs overall"

**What is true:** protection can add jobs in the protected industry.

**What is missing:** the firms that buy its product, and the exporters hit by retaliation.

- **2018–19:** Flaaen and Pierce found that for manufacturing industries, higher exposure to the tariffs went with lower employment on net once import protection, input costs and retaliation were combined. [cepr](https://cepr.org/index%2Ephp/voxeu/columns/non-effect-tariffs-manufacturing-employment)
- **2025:** Kamal and Braun's December 2026 draft found that tariffs on inputs raised producer prices about 3.0% and cut output 4.1% in an industry with average exposure. Protection made up more than half the lost output, with no detectable net gain or employment change. [users.nber.org](https://users.nber.org/~confer/conf_papers/2540/f254077/f254077.pdf)

These results do not say the same thing. The first finds a net job decline, while the newer one finds no detectable change so far. Neither shows the promised overall gain. Both compare industries with more and less exposure, so they are not totals for the whole economy.

**Retaliation reverses the roles.** Now your exporters are the foreign sellers. In 2018, US exports targeted by retaliation fell sharply, while American sellers did not noticeably lower their pre-tariff prices. Foreign buyers paid the tax, and US exporters still lost business. The US government also spent roughly $23 billion on aid to farmers in 2018–19, a cost to set against tariff revenue. [business.columbia.edu](https://business.columbia.edu/sites/default/files-efs/pubfiles/26111/return_to_protectionism.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causal chain  
> In your own words, explain how a tariff meant to help steelworkers can harm workers in another factory, through two separate routes.

> [!check]- Answer & Why  
> **Input route:** the tariff raises the cost of imported steel and lets domestic mills charge more. Steel users face higher costs, raise prices or cut output, and may hire fewer people.
>
> **Retaliation route:** a partner taxes your exports. Foreign buyers purchase less, so exporting factories lose orders, even if they use no steel.
>
> A full answer then compares these losses with the gains in steel. It does not assume the sign of the total in advance.

> [!question] 2. Audit a new proposal  
> A country plans a 20% tariff on imported glass. A minister says, "Foreigners will pay, and jobs will rise." Glass makers employ 5,000 people, window makers employ 40,000, and the country sells mangoes to its main glass supplier.
>
> The import price is now $500 per unit, and you expect the seller to cut it to $475. A window retailing at $1,000 contains one unit, and you expect its price to rise by the full added glass cost.
>
> (a) Split the tax. (b) A headline later says retail prices rose "only 0.35% per point of tariff, so consumers paid 35%." Test it. (c) Name what you need before judging the jobs claim, and offer another tool.

> [!check]- Answer & Why  
> **(a)** The new cost is $475 \times 1.20 = \$570$. The tax is $95. The buyer pays $70 more (about 74\%), and the exporter bears $25 (about 26%). "Foreigners pay" is partly true and mostly false here.
>
> **(b)** The window rises from $1,000 to $1,070, or 7%, and $7\% / 20 = 0.35\%$ per point. But the $70 retail increase equals the entire $70 rise in imported glass cost. Dollar pass-through from the border to the store is 100%, so the headline's conclusion is false.
>
> **(c)** You need how much domestic glass prices and output respond, how exposed window makers are to foreign competition, whether window prices reduce sales, and whether mangoes face retaliation. The 40,000 versus 5,000 comparison shows that a lot is at risk, but headcounts alone do not prove a net loss.
>
> A per-unit subsidy for domestic glass would avoid directly raising window makers' costs. It still needs a budget source, additionality, a check on who receives the gain, and a reason to expect glass makers to become competitive.

### Retention Anchors

**Core primitives**

- **Tariff incidence:** who really bears a border tax.
- **Downstream input costs:** what users of the protected good pay, on imported *and* domestic supplies.
- **Retaliation:** foreign tariffs that hit your exporters.

**Causal edges**

- Tariff → exporter price cut and/or higher buyer cost. The two add to the tax per unit.
- Tariff → less competition → possible domestic price increases that raise no revenue.
- Dearer inputs → higher costs downstream → pressure on output and jobs.
- Retaliation → lost export sales.
- Production subsidy → support for producers without directly raising buyers' prices → a budget cost.

**Boundary conditions**

- Exporters bear more when they cannot easily sell elsewhere.
- Market power can push price increases above the tax, including on related goods.
- A border percentage and a store percentage need not measure the same thing.
- The 2025–26 evidence is still young, and tariff rules have changed repeatedly. Check the date of any rate or estimate.
- A net job result depends on gains in protected firms against losses in input users and exporters.

## Capture and the Exit Problem

## Capture and the Exit Problem

### Advance Organizer

**Where this fits.** You have already tested the case for helping an industry. There may be a real **market failure** (a gain that markets miss on their own, such as skills that spill over to other firms). Support can then pay off if the later gain beats the cost, and pushing firms to export keeps them honest. From the bridge-to-nowhere unit you also know the shared bill: when a few gain and everyone pays, poor projects survive.

**The problem this unit solves.** A policy that looks sound on paper must be run by real people, and someday it has to stop. You will learn to predict two things:

1. Who will fight to keep the support?
2. Can the government actually withdraw it?

Next, you will audit a whole industrial policy unaided.

> [!question] Entry Prediction  
> A government blocks cheap imported cars to help a new national carmaker "until it can compete." A deadline is written down. When it arrives, the firm still cannot compete. Its plants and parts suppliers employ many voters.
>
> Which is most likely?  
> (a) Protection ends on schedule.  
> (b) The deadline moves, or the help returns in another form.  
> (c) Car buyers organise and force an end.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **(b) is the best bet.** On deadline day, ending support causes a loss that is large, visible and lands on organised people. Keeping it causes a loss that is small per buyer and hidden in the price. (a) can happen, but something must make keeping the support costlier than ending it. (c) is unlikely because each buyer gains little from campaigning and can free-ride on others.

---

### Intuition to Formalism

#### Concrete case 1: Malaysia's national car

Malaysia founded Proton, its national carmaker, in 1983 and shielded it from imports.

- Under a regional free-trade agreement, Malaysia had to cut car tariffs (taxes on imports). The cut was due in 2003, but Malaysia obtained two more years, to January 2005, to shield Proton. [just-auto](https://www.just-auto.com/?p=12629)
- At the end of 2003, Malaysia did cut import duties, a year before the new date. But it added excise duties (taxes on particular goods) of 60–100 percent, and Proton was getting a half-price discount on that excise. [wardsauto](https://www.wardsauto.com/update-1-malaysia-lowers-car-import-duty-imposes-excise-duty)
- A 2012 review found that excise rules still gave domestic carmakers a decisive cost advantage, while Proton was running well below capacity and had lost money over five years. [carnegieendowment](https://carnegieendowment.org/research/2012/03/modern-industrial-policy-lessons-from-malaysias-auto-industry?lang=en)
- In 2016 came a RM1.5 billion government soft loan (a loan on easier terms than a bank would offer). [miti](https://www.miti.gov.my/miti/resources/Media%20Release/Media_Release_-_Response_to_Tun_Mahathirs_Accusations_on_Proton-Geely_Partnership.pdf)
- In 2017 China's Geely bought 49.9 percent of Proton, and the firm's sales later revived. The prime minister of the day said finding such a partner had been a condition for further government money. [iseas](https://www.iseas.edu.sg/articles-commentaries/trends-in-southeast-asia/shifting-to-a-higher-gear-the-saga-of-malaysias-national-carmaker-proton-by-pritish-bhattacharya-and-francis-e-hutchinson/)[scmp](https://www.scmp.com/week-asia/business/article/2132772/will-proton-be-political-football-mahathir-uses-against-najib)

#### Concrete case 2: Indonesia's aircraft programme

Indonesia's state aircraft maker, IPTN, set out to design its own passenger plane, the N-250.

- Its champion, B.J. Habibie, was both IPTN's chairman and the minister for research and technology. [globalsecurity](https://www.globalsecurity.org/military/world/indonesia/n250.htm)
- From 1994, money for the plane was diverted from the national reforestation budget. This was **off-budget** funding: money that bypasses the main budget, where it would be debated. [globalsecurity](https://www.globalsecurity.org/military/world/indonesia/n250.htm)
- In January 1998, during a financial crisis, Indonesia needed an emergency loan from the International Monetary Fund (IMF). It agreed to stop all budget and off-budget support, and credit privileges, for the aircraft maker's projects. [crawford-prod.anu.edu.au](https://crawford-prod.anu.edu.au/sites/default/files/2025-02/2003-05.pdf)
- Habibie became president that May. The government still depended on IMF lending, and the N-250 was cancelled, with only two built. The company itself survived under a new name. [Wikipedia](https://www.wikipedia.org/wiki/RAI_R-80)

---

#### Representational: the loop

Four new terms name the parts of what you just read.

| Term | Plain meaning | Small example |
| --- | --- | --- |
| **Rent-seeking** | Spending effort to win or keep a gain that a government rule creates, instead of making something better | Lobbying to keep an import tax |
| **Policy capture** | The people running a policy come to serve those it benefits, not its public goal | The minister overseeing a firm also chairs it |
| **Soft budget constraint** | A spender expects someone else to cover its losses, so its spending limit bends | "If we lose money, the treasury will lend again" |
| **Credible exit** | A way of ending support that will really be carried out, and that people believe | Help lapses automatically, and no substitute is allowed |

Here "**rent**" does not mean payment for an apartment. It means **extra income above what you would earn in open competition**.

```mermaid
flowchart TD
    A["Support: tariff, tax break, cheap loan"] --> B["Rent for a few"]
    B --> C["Holders organise: rent-seeking"]
    C --> D["Officials lean their way: capture"]
    D --> A
    D --> E["Rescue expected: soft budget"]
    E --> F["Weak pressure to cut costs"]
    F --> G["Firm needs support even more"]
    G --> C
    H["Scattered payers: buyers, taxpayers"] -. "weak pushback" .-> D
    X["Outside lock: lender, treaty, automatic lapse"] -. "can break the loop" .-> A
```

The loop feeds itself. A firm that stays costly needs protection more, so it has more reason to fight for it.

#### Abstract: the exit rule

At the moment of decision, the official compares two costs **as that official feels them**:

$$
\text{Support ends only if } C_{\text{keep}} > C_{\text{end}}
$$

- $C_{\text{end}}$ is the pain of stopping: lost jobs, angry suppliers, unpaid loans the government promised to cover, wounded national pride.
- $C_{\text{keep}}$ is the pain of continuing: budget strain, pressure from a lender or trading partner, loud complaints from payers.

This is a thinking tool, not a measured law. A **credible exit** is one designed so that, on the day, $C_{\text{keep}}$ will be larger than $C_{\text{end}}$, or so that support stops without anyone having to choose.

---

### Worked Example: who fights, and how hard?

*Karsa Motors is invented. Assume it sells 100,000 cars a year with or without protection, to keep the arithmetic simple.*

| Per car | Amount |
| --- | --- |
| Price under protection | $12,000 |
| Price of a similar import without protection | $10,000 |
| Karsa's cost, including a normal return to owners | $11,000 |

**Step 1: Find who really pays.** Buyers pay $2,000 extra per car:

$$
2{,}000 \times 100{,}000 = \$200\text{ million a year}
$$

*Why:* economic incidence falls on buyers even though no budget line shows it.

**Step 2: Split where the money goes.**

- Owners' rent: $(12{,}000 - 11{,}000) \times 100{,}000 = \$100$ million.
- Extra cost of making cars at home: $(11{,}000 - 10{,}000) \times 100{,}000 = \$100$ million.

*Why:* the first part is a transfer. The second pays for costlier production. Some of it may be rent too, such as above-market wages. Suppose 20,000 workers each earn $2,000 more than in their next-best job: that is $40 million of the second $100 million.

**Step 3: Rank the stakes per head.**

| Group | Stake | Organised? |
| --- | --- | --- |
| A few owners | $100 million a year, shared by few | Easily |
| 20,000 workers | $2,000 a year each, plus job risk | Often, through unions and local politicians |
| Car buyers | $2,000 only when buying, hidden in the price | Rarely |

*Why:* large stakes in few hands make organising worthwhile. **Prediction:** owners, workers, suppliers, host-region politicians and the sponsoring ministry will push to keep support.

**Step 4: Price the fight.** A five-year renewal gives owners $100 million a year. At 10 percent interest, its present value is about $379 million. Suppose a campaign raises the chance of renewal from 40 to 70 percent:

$$
0.30 \times 379 \approx \$114\text{ million}
$$

*Why:* that is the most the campaign is worth to the owners. The talent and time it uses up build no cars.

**Step 5: Check the budget limit.** Karsa could cut costs by $1,000 per car, which is hard, or seek renewal, which may be easier. If it believes rescue will come, cost-cutting slides down the list. *Why:* that is the soft budget constraint at work.

---

### Faded Example

*PanelCo is also invented.* It sells 5 million solar panels a year. The protected price is $130, the import price $100 and PanelCo's cost $120 (including a normal return). The main buyers are 40 large installation firms. The government has guaranteed PanelCo's bank loans. The tariff **lapses automatically** in three years unless parliament votes to renew it, and an independent auditor publishes the price gap yearly.

> [!question] Step 1: Money  
> Find the buyers' extra payment, PanelCo's rent, and the extra production cost.

> [!check]- Answer & Why
>
> - Buyers: $(130 - 100) \times 5\text{m} = \$150$ million.
> - Rent: $(130 - 120) \times 5\text{m} = \$50$ million.
> - Extra cost: $(120 - 100) \times 5\text{m} = \$100$ million.
>
> The last two add to the first. That check shows every extra dollar is accounted for.

> [!question] Step 2: Who lobbies, on which side?

> [!check]- Answer & Why  
> PanelCo, its workers and probably its lending banks will push to renew. Unlike Karsa's car buyers, the 40 installers are few and each pays a lot, so they are likely to **organise against** renewal. "Consumers are always too scattered" is not the rule. The rule is about stake per member and ease of organising.

> [!question] Step 3: Is the exit credible?

> [!check]- Answer & Why  
> **Partly.** Automatic lapse helps, because doing nothing ends support. Organised installers and a published price gap raise $C_{\text{keep}}$. The loan guarantee raises $C_{\text{end}}$: if PanelCo fails, the debt lands on the budget. Help could also return as cheap credit or a tax discount. A stronger design would limit the guarantee, ban substitute support and plan for displaced workers.

---

### First-Principles Mechanism and Misconceptions

#### Why exit is harder than entry

At the start, the firm and its workers may barely exist. Support itself **creates** the group that will defend it: investment sunk in plants, workers with special skills, towns built around suppliers. So $C_{\text{end}}$ tends to grow with time.

Capture does not require bribes. An official may rely on the firm for information, hope to work there later, or have staked a reputation on its success.

#### Misconception 1: "A real market failure guarantees a well-run policy"

> [!question] Predict  
> Suppose building aircraft really would teach engineering skills that spread across the economy. Does that tell you the programme will be run well?

> [!check]- Answer & Why  
> **Refute:** No. The spillover says a gain is *possible*. It says nothing about who picks the project, who checks results or who can stop it. Even granting IPTN's learning benefits, its champion sat on both sides of the desk and some money came from outside the normal budget.
>
> **Repair:** Ask two separate questions. *Is there a problem worth fixing? Will this government, facing these players, fix it and then stop?* Protection creates rent whether or not the firm ever becomes competitive.

#### Misconception 2: "A written sunset clause ensures support ends"

A **sunset clause** is text saying a measure expires on a set date.

> [!question] Predict  
> A tariff has a written end date. Name two ways the support can outlive it.

> [!check]- Answer & Why  
> **Refute:** (1) Move the date. (2) End that tool and replace it with another. Malaysia showed both with its treaty deadline: a two-year delay, then lower import duties paired with excise that favoured Proton. (This was a treaty schedule rather than a domestic sunset law, but the logic is the same.)
>
> **Repair:** A date is a promise. Its credibility depends on the incentives of whoever holds the pen on that date. Track **total support**, not one instrument.

**Boundary conditions.**

- A sunset still helps, especially when lapse is the default and substitutes are blocked.
- Lobbying is not always rent-seeking. Firms can supply useful facts or fight a harmful rule.
- Selling a state firm does not by itself remove rents. If protection stays, the rents can simply move from public to private owners. [carnegieendowment](https://carnegieendowment.org/research/2012/03/modern-industrial-policy-lessons-from-malaysias-auto-industry?lang=en)

---

### Contrasting Cases

| Case | Who holds the stake | What disciplines it | Exit lesson |
| --- | --- | --- | --- |
| Proton | Firm, workers, suppliers, national-pride backers | Trade treaty, budget strain, need for a partner | Support can **change form** and fade slowly |
| IPTN | State firm and a powerful champion | IMF loan conditions in a crisis | Exit can be **sharp** when an outsider holds the money |
| South Korea's export drive (1960s–70s) | Large business groups | Credit widely tied to export results | A test the official can observe makes withdrawal easier, though it does not prevent later rescues |
| **Non-example:** a private noodle shop with no public backing | Its owner | Customers and lenders | It loses money and closes. The budget limit is **hard** |

The lobbying groups listed for Proton and IPTN are what the model predicts from their stakes. The cases above document policy outcomes, not every lobbying effort.

**Also not rent-seeking:** a battery firm spending on a lab to cut its costs. It seeks profit by making something better.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how expecting a rescue can keep a firm uncompetitive, and why this makes exit harder later.

> [!check]- Answer & Why  
> If losses will be covered, the painful work of cutting costs is less urgent and lobbying looks attractive. Costs stay high, so the firm depends more on support. Ending it now means bigger losses and more jobs at risk, so $C_{\text{end}}$ rises. The key link is the *expectation*: the softness acts before any rescue money is paid.

> [!question] 2. Discrimination  
> Label each as rent-seeking, soft budget constraint, or policy capture.  
> (a) A steel firm hires former trade officials to keep an import ban.  
> (b) A state railway overspends, expecting the treasury to cover it.  
> (c) A regulator copies the industry's own draft rules because it shares the industry's aims.

> [!check]- Answer & Why  
> (a) **Rent-seeking:** effort spent keeping a rule-made gain. (b) **Soft budget constraint:** the spending limit bends because rescue is expected. (c) **Policy capture:** the decider now serves the group affected. One asks what the firm *does*, one what it *expects*, and one whom the official *serves*.

> [!question] 3. Novel transfer  
> A city bus company has had its losses covered by the national government for ten years. A new law says "no rescues after 2028." The city has borrowed heavily, the mayor belongs to the national ruling party, and there is an election in 2028. Who will lobby, will the rule hold, and what one change would help most?

> [!check]- Answer & Why  
> **Lobbyists:** city leaders, transport unions, lenders and riders in affected areas. National taxpayers are scattered.
>
> **Prediction:** the rule is likely to bend. Stopping buses in an election year makes $C_{\text{end}}$ high and visible, and past rescues have taught everyone to expect another.
>
> **One strong change:** agree an orderly, pre-set procedure in which lenders take losses and essential routes keep running. That lowers $C_{\text{end}}$, so refusing a bailout becomes believable. A sterner sentence in the law would not. Other changes are fine if you show which cost they shift.

> [!question] 4. Spiral link  
> How is a protected carmaker like the bridge to nowhere? And why can an excise discount or an off-budget fund weaken a spending rule?

> [!check]- Answer & Why  
> Both give **concentrated gains** paid from a **widely shared bill**, so defenders try harder than payers. The bridge spreads its cost across taxpayers, and protection spreads it across buyers. A tax discount or off-budget fund is support that does not appear as ordinary spending. A rule that watches only the visible line can be met on paper while the help continues.

---

### Retention Anchors

**Primitives**

- **Rent:** income above the open-competition level.
- **Rent-seeking:** effort to win or keep that rent.
- **Policy capture:** the decider serves the beneficiary.
- **Soft budget constraint:** rescue is expected, so limits bend.
- **Credible exit:** support really will stop, and people believe it.

**Causal edges**

- Big stake per head and easy organising → stronger lobbying.
- Expected rescue → weaker cost-cutting → deeper dependence.
- Guarantees and dependent jobs → higher $C_{\text{end}}$.
- Automatic lapse, blocked substitutes, outside pressure and survivable failure → more credible exit.

**Refuted**

- ✗ "A real market failure means the policy will be run well." → It only shows a gain is possible.
- ✗ "A sunset date ends support." → Dates can move and tools can be swapped.

**Four questions to carry:** Who holds the rent? Who decides on exit day? What happens if nobody acts? Where else could the support reappear?

## Audit an Industrial Policy, Unaided

## Audit an Industrial Policy, Unaided

### Advance Organizer

**Goal.** Given an industrial policy you have never seen, judge two things: whether its design makes sense, and whether the evidence shows it paid off.

An **industrial policy** is a government effort to grow particular industries, using tools such as tariffs, cheap loans, tax breaks or training.

**Refreshers**

- **Tariffs are taxes:** a tariff is a tax on imports, and much of it can land on buyers at home through higher prices.
- **Capture and exit:** supported firms lobby to keep their support, so a policy needs a believable way to stop.
- **Subsidy audit:** ask who really gains, what extra activity was bought, and at what cost. This is also "Compared to what?" again.
- **Binding constraint:** ask which shortage actually holds growth back before choosing a cure.

**When to use this procedure.** Use it when someone says a policy will build an industry, or has built one.

| Step | Question to ask | A good answer looks like |
| --- | --- | --- |
| 1. **Failure** | What gain do private buyers and sellers miss on their own? (a **market failure**) | A named one: skills that spill over to other firms, or investments that only pay if made together |
| 2. **Instrument** | Does the tool act on that failure? | It rewards the missing activity, with few side costs |
| 3. **Condition** | What must firms achieve, and when does support stop? | A measurable test, an end date and a believable exit |
| 4. **Comparison** | What happened to similar places or firms that got less? | A fair comparison group |
| 5. **Ledger** | Did the country gain more than it gave up? | Gains and costs both counted, in today's money |

Steps 1–3 are the **failure–instrument–condition design test**. You can run it before any results exist.

> [!question] Entry Prediction  
> A minister says: "We put a tariff on imported steel. Home steel output then rose 50%. The policy paid off."  
> Name **two** separate things missing from this argument.

> [!check]- Answer & Why  
> **1. A comparison.** Output might have risen anyway, for example because of a building boom. The 50% is the total change, not the change the tariff caused.
>
> **2. A cost count.** Even if the tariff caused all 50%, steel buyers may pay more, carmakers and builders face higher costs, and workers and machines were pulled from other uses.
>
> Fixing the first problem does not fix the second.

### Conceptual Why + Worked Example

#### The scene: cotton thread in wartime France

Around 1803, British firms led the world in spinning cotton thread by machine. During the Napoleonic Wars, a blockade disrupted British trade with the French Empire. It worked unevenly. Napoleon's control on land made it bite in the north, while British bases and Spain's 1808 uprising left southern routes more open. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)

So some French districts were suddenly shielded from British thread much more than others. Economist Réka Juhász studied what happened next.

#### Why this comparison is informative

A **natural experiment** is an accident of history that splits similar places into more-exposed and less-exposed groups, although nobody set up a trial. A **natural-experiment comparison** uses that split.

The key is *why* a place was protected. If officials protect the districts they expect to boom, later growth may reflect their good guess. Here, war geography did the sorting.

The arithmetic is called **difference-in-differences**:

$$
\text{Effect} = (\text{change in more-protected}) - (\text{change in less-protected})
$$

The second bracket stands in for what would have happened to the first group without the extra protection.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 320" width="100%" role="img" aria-label="Difference-in-differences with invented numbers. The more protected group rises from 30 to 90. The more exposed group rises from 40 to 55. Without the shock the protected group would have reached 45, so the gap is 45." font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Difference-in-differences, invented numbers (svg_diagram)</title>  
<text x="20" y="22" font-size="14">Spindles per 1,000 people, invented numbers (svg_diagram)</text>  
<line x1="100" y1="270" x2="420" y2="270" stroke="currentColor" stroke-width="1" />  
<line x1="100" y1="204" x2="420" y2="72" stroke="currentColor" stroke-width="3" />  
<line x1="100" y1="182" x2="420" y2="149" stroke="currentColor" stroke-width="1.5" />  
<line x1="100" y1="204" x2="420" y2="171" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<line x1="408" y1="77" x2="408" y2="170" stroke="currentColor" stroke-width="1" />  
<line x1="402" y1="77" x2="414" y2="77" stroke="currentColor" />  
<line x1="402" y1="170" x2="414" y2="170" stroke="currentColor" />  
<text x="398" y="127" text-anchor="end" font-size="14">Effect = 45</text>  
<text x="92" y="208" text-anchor="end">30</text>  
<text x="92" y="186" text-anchor="end">40</text>  
<text x="428" y="76">More protected: 90</text>  
<text x="428" y="153">More exposed: 55</text>  
<text x="428" y="175">Protected, no shock: 45</text>  
<text x="100" y="292" text-anchor="middle">1803</text>  
<text x="420" y="292" text-anchor="middle">1812</text>  
</svg>

The protected group rose by 60 and the exposed group by 15, so the effect is $60 - 15 = 45$. The groups may start at different levels. The method needs them to have been likely to *change* alike without the shock.

#### Run all five steps

**Step 1, failure.** A plausible one is **learning-by-doing spillovers**: mills get better by operating machines, and the know-how spreads to other firms. *Why this step:* if each mill kept all the gains, investors would have a reason to pay for the learning themselves.

**Step 2, instrument.** A blockade acts like a very steep tariff. It does reward home spinning. It also raises costs for every thread buyer, including weavers. *Why:* a tool can reach the target and still hit many bystanders.

**Step 3, condition.** There was no performance test and no planned exit. This was war, not a designed programme. *Why:* you cannot credit it as a model of good policy design.

**Step 4, comparison.** The real findings:

- Districts that were better shielded added more machine-spinning capacity than exposed ones. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)
- France's total count of spindles (the rods that each twist one thread) went from about 380,000 to about 1.4 million. That total is **not** the effect. The effect is the gap between districts. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- Wool yarn and leather showed no similar response. This is a **placebo check**: something protection should not move did not move, so a general regional boom is a less likely explanation. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- Before the blockade, there was a small difference in trends, which vanished after accounting for market size. Checking earlier **pre-trends** asks whether the groups were already drifting apart. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)
- The advantage lasted. Higher industrial income per person showed up into the later 1800s, then faded. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)

**Step 5, ledger.** Here you must separate two claims.

- **Output success:** the targeted activity grew, or became more capable, because of the policy.
- **Net national gain:** everything the country gained exceeds everything it gave up.

$$
\text{Net gain} = PV(\text{gains}) - PV(\text{value destroyed and extra resources used})
$$

$PV$ means present value. A higher price that simply moves money from a French buyer to a French mill is a **transfer**. It matters for who pays, but it is not itself a national loss.

The research above does not hand you this net number. To practise, **invent** one: protection destroys value worth 200 today, and learning yields 500 arriving in 20 years.

| Interest rate | Present value of 500 | Net gain |
| --- | --- | --- |
| 4% | $500 / 1.04^{20} \approx 228$ | $228 - 200 = +28$ |
| 6% | $500 / 1.06^{20} \approx 156$ | $156 - 200 = -44$ |

*Why this step:* the benefit looks two and a half times the cost, yet late gains can be worth less than early losses.

**Verdict.** Output success is supported by a strong comparison. Net national gain is not established by that finding alone. The design was blunt and unconditional.

Two cautions matter. France kept barriers against British goods after 1815, so lasting survival inside France does not by itself prove the mills could match free-trade prices. Juhász also reports export growth, which helps, but stresses that existing skills and an established cotton industry were in place. This is no blanket case for protection. [e.u-tokyo.ac.jp](https://www.cirje.e.u-tokyo.ac.jp/research/workshops/emf/paper2015/emf0217.pdf)

### Faded Example

**Korea's Heavy and Chemical Industry drive, 1973–1979.** Korea targeted steel, nonferrous metals, electronics, machinery, chemicals and shipbuilding. Tools included tax cuts, industrial complexes and government-backed foreign loans that let chosen firms borrow far more cheaply than at home. [nber](https://nber.org/digest-202111/south-koreas-industrial-policy-growth-inefficiency)[nber](https://www.nber.org/digest/202111/south-koreas-industrial-policy-growth-inefficiency)

**Step 1, failure (filled in).** [Inference] Two candidates are learning-by-doing, and **coordination failure**: a shipyard needs local steel, while a steel mill needs local buyers.

**Step 2, instrument (filled in).** Cheap credit lowers the cost of large early investments. It also steers lending toward firms the government picks, which may not be the best users of it.

> [!question] Your turn: Step 3, condition  
> The drive stopped after the president was assassinated in 1979. Does that show the design had a credible exit? [ora.ox.ac.uk](https://ora.ox.ac.uk/objects/uuid:2b8c31bb-7907-49f9-9c16-3ef0627a80be)

> [!check]- Answer & Why  
> **No.** It shows that support ended, not that an exit was built in. An end caused by a political shock differs from a published rule such as "firms that miss the target lose credit."
>
> To finish Step 3 you would need the programme's performance tests, and evidence that failing firms actually lost support. The facts given here do not settle that.

> [!question] Your turn: Step 4, comparison  
> Use invented output indexes. Targeted industries go from 100 to 260. Other manufacturing goes from 100 to 170. What is the estimated effect, and what must you check before believing it?

> [!check]- Answer & Why  
> $(260-100) - (170-100) = 160 - 70 = 90$ index points.
>
> **Check** that the two groups were moving alike before 1973, and that the targets were not chosen because they were already taking off. Also ask whether the policy changed the comparison group, for example by draining its workers or selling it cheaper inputs. Otherwise "other manufacturing" is not a clean picture of life without the policy.

> [!question] Your turn: Step 5, ledger  
> Sort each finding into **output success** or **evidence about net national gain**. Then give one verdict.
>
> - **A. Nathan Lane (2025):** targeted industries expanded and grew more competitive abroad, and industries buying their products benefited. The author makes no claim about net welfare (how much better off people are overall).
> - **B. Kim, Lee and Shin (2021):** individual plants became more productive, but workers, machines and money were spread worse across plants (**misallocation**). Targeted industry-regions as a whole gained no productivity relative to others. Productivity here means output from all inputs combined.
> - **C. Choi and Levchenko:** a model fitted to firm data estimates that without the drive, Korea's welfare would have been 3–4% lower. [arxiv +3](https://arxiv.org/abs/2505.20566v1)

> [!check]- Answer & Why  
> **A is output success.** It is strong evidence that the targeted and linked industries changed, but it does not subtract the programme's costs.
>
> **B is a warning about efficiency.** Faster plant-level productivity did not add up to faster industry-region productivity. It is not a complete national ledger either.
>
> **C is evidence about net gain**, and it points to a positive one. It rests on a model's assumptions. Earlier versions of the same research reported much larger figures, such as 22–31% and 13–21%, so treat the size with care.  
> [nber](https://www.nber.org/system/files/working_papers/w29263/revisions/w29263.rev0.pdf)[conference.nber.org](https://conference.nber.org/conf_papers/f170536.pdf)  
> **Verdict:** output success is well supported. A net national gain is supported by one model-based estimate, while another study finds serious waste inside the targeted sectors. These measure different things, so they do not simply cancel. "Korea proves industrial policy works" claims more than this shows.

### Boundary Conditions & Failure Modes

#### When the comparison breaks

| Problem | What goes wrong | What to do |
| --- | --- | --- |
| Targets were already rising | The gap includes momentum | Compare earlier trends |
| Resources move from comparison to target | The gap overstates the national gain | Check the national total |
| Comparison firms buy cheaper inputs from targets | The gap understates the effect | Trace buyers and suppliers |
| Benefits arrive slowly | Early results look like failure | State what has not yet had time to appear |
| Every similar firm got the policy | No clean comparison exists | Say the causal effect is unknown |

The second row is the sneakiest. If a policy merely moves 10 jobs from industry X to industry Y, the measured gap is $(+10) - (-10) = 20$, while the national gain in jobs is zero.

#### Why one flagship settles nothing

A programme backs several firms. Judge the **whole set**, against its whole cost.

| Invented programme | Firm results (net value) | Total |
| --- | --- | --- |
| Famous collapse | $-50, +20, +20, +20, +20$ | $+30$ |
| Famous champion | $+80, -30, -30, -30, -30$ | $-40$ |

The collapse appears in the programme that gained overall. The champion appears in the one that lost.

#### When a good study does not travel

A sound comparison tells you what happened *there*. Before applying it elsewhere, check that the same failure exists, that skills and suppliers are present, and that the government can actually withdraw support.

#### The procedure as a map

```mermaid
flowchart TD
    A["Policy proposal or record"] --> B["Design test: failure, instrument, condition"]
    B --> C{"Fair comparison available?"}
    C -->|No| D["Causal effect unknown"]
    C -->|Yes| E{"Gap survives the checks?"}
    E -->|No| F["Effect not shown"]
    E -->|Yes| G["Output success"]
    G --> H{"Full ledger counted?"}
    H -->|No| I["Net gain unproven"]
    H -->|Yes, gains exceed costs| J["Net national gain"]
    H -->|Yes, costs exceed gains| K["Net loss despite growth"]
```

A weak design does not prove a loss, and a strong design does not prove a gain. Report design and evidence separately.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the battery programme  
> The invented country of Tavora puts a tariff on imported battery cells and gives cell makers cheap loans. The stated reason is "batteries are the future." There is no end date, and struggling firms get new loans.
>
> **Output index (two equal five-year periods)**
>
|  | Five years before | At start | Five years after |
| --- | --- | --- | --- |
| Battery cells | 70 | 100 | 180 |
| Similar unprotected parts | 90 | 100 | 130 |
>
> **Money (millions, present value unless noted)**
>
> - E-bike makers and other buyers pay 90 more for cells. Of this, 60 goes to cell firms and the government, and 30 is destroyed or wasted in costlier production.
> - The loan subsidy costs the treasury 40. Raising each 1 of public money destroys a further 0.25.
> - The ministry predicts learning gains worth 90, arriving in 10 years. Use 5% interest.
> - A trading partner retaliates against Tavora's wine, destroying 20.
>
> Run all five steps. Who pays, what did the policy cause, and is there a net national gain?

> [!check]- Answer & Why  
> **1. Failure:** none is named. "The future" does not explain why private investors would miss the gain.
>
> **2. Instrument:** the tariff raises costs for industries that *use* cells. Even if learning spillovers exist, this is a broad tool.
>
> **3. Condition:** no test, no end date, and repeat loans. This invites a **soft budget constraint**, where firms expect rescue.
>
> **4. Comparison:** after the start, the gap is $(180-100)-(130-100) = 50$. But cells were already pulling ahead: $(100-70)-(100-90) = 20$. If that earlier difference would have continued, the policy effect is about $50 - 20 = 30$, not 80. That "if" is an assumption.
>
> **5. Ledger:**
>
> - Learning: $90/1.05^{10} \approx 55$
> - Buyer-side loss: 30
> - Cost of raising funds: $40 \times 0.25 = 10$
> - Retaliation: 20
> - Net: $55 - 30 - 10 - 20 = -5$
>
> The 60 and the 40 are transfers, so they are not subtracted again. They still tell you who pays: cell buyers (who may pass some on to their customers) and taxpayers.
>
> **Verdict:** some output effect is plausible, the design is poor, and even the ministry's own learning forecast does not give a net gain. That forecast has not been measured. Leaving out retaliation would wrongly show $+15$.

> [!question] Transfer: a new setting  
> A region gives 12 medical-device firms a shared testing lab and training, costing 8 million. Each firm must win export approval within four years or lose access. Eligibility follows an old postal boundary drawn for unrelated reasons.
>
> Jobs just inside the boundary rose from 400 to 520. Jobs just outside rose from 400 to 480. Investigators find that 15 jobs moved from outside to inside *because of the programme*.
>
> The best-known firm then went bankrupt. The opposition says, "Total failure." The government says, "Inside jobs rose by 120, so total success."
>
> Judge both claims. Find the cost per additional job.

> [!check]- Answer & Why  
> **Design:** there is a plausible shared-investment failure (no single small firm may afford a lab). The tools act on it directly, and there is a test with an exit. This is promising, provided the rule is enforced.
>
> **Comparison:** the boundary may give a natural experiment. The raw gap is $(520-400)-(480-400) = 40$.
>
> **Correct for movement:** the 15 moved jobs raised the inside figure and lowered the outside figure, so they inflate the gap twice. The corrected gap is $40 - 15 - 15 = 10$ jobs.
>
> **Cost per additional job:** $8{,}000{,}000 / 10 = 800{,}000$. The uncorrected figure of 200,000 makes it look four times cheaper.
>
> **The claims:** one bankruptcy does not show total failure, and losing weak firms may be the exit rule working. The rise of 120 does not show success, because most of it also happened outside or was relocation.
>
> **Still needed:** pre-trends on both sides, export and productivity results for all 12 firms, and a valuation of the gains against the cost, including the cost of raising the money. Jobs alone cannot establish a net gain.

### Retention Anchors

**Decision triggers**

- "Output rose after the policy" → Ask: **compared with what?**
- "It will create a new industry" → Ask: **which failure, which tool, what condition?**
- "The programme worked" → Ask: **output success, or net national gain?**
- "Look at what happened to the famous firm" → Ask: **what happened to the whole set?**

**Invariants**

- A total change is not a causal effect.
- A causal effect on the target is not yet a net gain.
- Transfers show who pays. Destroyed value and used-up resources reduce the national total.
- Later gains must be converted to present value.
- Design quality and measured results are separate judgments.

**Error traps**

- Treating targeted-industry growth as proof of payoff.
- Calling a tariff free because no subsidy appears in the budget.
- Trusting a comparison group that the policy itself changed.
- Turning one country, firm or war into a general rule.

## Capstone: The National Dossier

## Capstone: The National Dossier

### Advance Organizer

**Goal.** You will take a *dossier*, meaning a bundle of linked government proposals, and judge who really pays, whether the debt path holds, and whether the plan leads into a growth trap.

**What you bring:**

- **Tax scoring:** who bears a tax, what it destroys, what it raises and who it is fair to.
- **Subsidy audit:** who captures a subsidy and what each *extra* unit costs.
- **Adjustment plan:** whether spending cuts or tax rises lower debt once the economy reacts.
- **Industrial policy audit:** whether support for an industry fixes a real failure with a suitable tool and a way out.

**When to use this:** whenever proposals share money, markets or risk. A budget speech is the usual example.

**Two new ideas:**

1. **Integrated judgment:** one verdict on burden, debt and growth traps, where each part is analysed under the conditions the *other parts* create.
2. **Confidence and reversal conditions:** how firm your verdict is, and the specific fact that would flip it.

**Quick word bank**

| Term | Plain meaning |
| --- | --- |
| Elasticity | How strongly quantity responds to price (percent for percent) |
| Primary balance | Revenue minus spending, leaving out interest |
| $r$ and $g$ | Interest rate on government debt, and growth rate of GDP in money terms |
| Contingent liability | A bill due only if something happens, such as a loan guarantee |
| Tariff | A tax on imports |
| Binding constraint | The shortage whose removal would raise growth most |
| Multiplier | GDP change per 1 unit of spending or tax change |

> [!question] Entry Prediction  
> A minister says: "Employers will pay a new wage levy. It funds a battery subsidy. A tariff protects battery makers. The budget impact is zero, so debt is safe."
>
> Debt is 60% of GDP, the primary balance is zero, $r = 6\%$ and $g = 4\%$. **What happens to the debt ratio next year? Which other claim do you distrust most?**

> [!check]- Answer & Why  
> The ratio **rises**, to $60 \times 1.06 / 1.04 \approx 61.2\%$.
>
> "No change to the primary balance" only means the package adds nothing new. Interest still grows the debt faster than the economy grows.
>
> "Employers will pay" is also only a statement about who sends the money. And the tariff may change who receives the subsidy, which you will see below.

---

### Conceptual Why + Worked Example

#### Start with what has happened

**The legal recipient need not be the winner.** France cut the value-added tax (a tax collected on sales) on sit-down restaurant meals in 2009. One study estimates that owners captured 41% of the cut, employees 25%, suppliers 16% and consumers only 19%. [cepr](https://cepr.org/article/assessing-incidence-value-added-taxes)

**Debt depends on the economy underneath it.**

- When Detroit filed for bankruptcy in 2013, its revenue had fallen over 20% since 2008, partly because a shrinking population cut the tax base. [en.wikipedia.com](https://en.wikipedia.com/wiki/Detroit_bankruptcy)
- For advanced economies in the post-2008 crisis, IMF economists found that bigger planned cuts and tax rises went with weaker growth than forecast. Their natural reading was that multipliers were larger than forecasters had assumed, especially early on. [imf](https://www.imf.org/external/pubs/cat/longres.aspx?sk=40200)

**Support for industry has had very different results.**

- In South Korea's 1973–79 heavy industry drive, targeted industries expanded output by more than 100% relative to other manufacturing. Exports were central to the programme, and firms buying from the targeted industries also benefited. [academic.oup.com](https://academic.oup.com/qje/article-pdf/140/3/1683/63400136/qjaf025.pdf)[ifo](https://www.ifo.de/DocDL/cesifo1_wp11388.pdf)
- Brazil reserved its computer market for local firms. A study of its microcomputers found that similar models cost 70 to 100 percent more than abroad, and the industry never caught up. [core](https://core.ac.uk/download/4837781.pdf)

These two differ in industry, period and much else, so they do not prove that one design feature caused the gap. They do show that protection or support **guarantees nothing**. Korea's output growth also does not by itself settle the net national gain.

#### Why the parts cannot be judged alone

Each verdict rests on inputs: how easily supply responds, how fast the economy grows, what lenders charge. One proposal can change the inputs of another. Judge them separately and you use numbers that will no longer be true once the whole package passes.

#### The routine: Link, Pay, Path, Trap, Call

1. **Link:** list the parts and draw what each changes for the others.
2. **Pay:** find the economic incidence of each part (your incidence call).
3. **Path:** total the primary balance, then project debt in a normal and a stressed case (your budget stress test).
4. **Trap:** find the binding constraint and test failure, instrument and conditions (your growth diagnosis).
5. **Call:** give a verdict, a confidence grade and a reversal condition.

| Confidence | Use it when |
| --- | --- |
| **High** | The verdict holds across every plausible value of the uncertain inputs |
| **Medium** | One plausible change in one input would flip it |
| **Low** | A key input could easily fall on either side, or several inputs could flip the verdict |

A **reversal condition** must be checkable. "Things might change" fails. "Flips if growth reaches the interest rate" passes.

#### Worked example: the Republic of Altavia (invented)

**The facts** (money in crowns, per year):

- GDP is 1,000 billion, debt is 600 billion, the primary balance is zero, $r = 6\%$, $g = 4\%$.
- **Tax:** a 4% wage levy, legally paid by employers, raising 15 billion after behaviour changes. Elasticity of labour supply is 0.2; of employers' demand for labour, 0.6.
- **Tariff:** 60% on imported van battery packs. Imports nearly stop, and it collects 1.6 billion.
- **Subsidy:** 200,000 on every pack bought. Before it, 80,000 packs sell at 1,000,000 each. Buyers' demand elasticity is 0.75. Supply elasticity is 0.25 behind the tariff and would be 3 with open imports.
- **Borrowing:** a state bank borrows 60 billion in foreign currency, with a government guarantee, to build battery factories. It is left out of the budget.
- **Plan terms:** no export target and no end date. Firms name power cuts as their worst obstacle.

#### Move 1: Link

```mermaid
flowchart TD
    T["Battery tariff"] --> S["Imports stop, supply responds weakly"]
    S --> C["Subsidy mostly raises sellers' price"]
    C --> P["Primary balance"]
    T --> P
    L["Wage levy"] --> P
    L --> W["Lower pay over time"]
    T --> X["Exporters pay more for batteries"]
    X --> G["Slower growth g"]
    P --> D["Debt ratio"]
    G --> D
    H["Guaranteed foreign loan"] -.->|"if called"| D
    D --> R["Lenders may raise r"]
    R --> D
```

#### Move 2: Pay

**Levy.** The side that responds *less* bears *more*.

$$
\text{workers' share}=\frac{0.6}{0.2+0.6}=75\%
$$

Workers bear about 11 of the 15 billion, mostly as slower pay growth. *Why not employers?* Workers cannot easily reduce their work, while employers can more readily reduce hiring. In the short run, with pay fixed by contracts, employers bear more.

**Subsidy, behind the tariff.** For a subsidy, the less responsive side *gains* more.

$$
\text{buyers' share}=\frac{0.25}{0.25+0.75}=25\%
$$

Buyers' price falls by only 50,000 (5%), and sellers receive 150,000 more. Sales rise $0.75 \times 5\% = 3.75\%$, or 3,000 packs. The bill is $83{,}000 \times 200{,}000 = 16.6$ billion.

$$
\text{cost per extra pack}=\frac{16.6\text{ billion}}{3{,}000}\approx 5.5\text{ million}
$$

That is 5.5 times the price of a pack.

**The interaction.** With open imports, and the same starting point for comparison, buyers would get $3/3.75 = 80\%$. Sales would rise 12%, and each extra pack would cost about 1.9 million. **The tariff turns a mostly-buyer subsidy into a mostly-seller one.**

**Tariff.** Van makers and their customers pay more than they would with open imports. [Inference] Overall, wage earners fund much of a transfer to battery sellers, which is hard to defend on fairness.

#### Move 3: Path

The recurring budget effect is $15 + 1.6 - 16.6 = 0$. The primary balance that would hold debt steady is:

$$
0.60 \times \frac{0.06-0.04}{1.04}\approx 1.15\%\text{ of GDP}
$$

Altavia has zero, so debt drifts up.

Now stress it. These are **assumptions**, chosen to be harsh: dearer inputs cut $g$ to 3%, worried lenders lift $r$ to 8%, and in year 3 the guarantee is called. A weaker currency makes that bill about 66 billion, or 6% of GDP.

| Debt, % of GDP | Now | Yr 1 | Yr 2 | Yr 3 | Yr 4 | Yr 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Normal case | 60.0 | 61.2 | 62.3 | 63.5 | 64.7 | 66.0 |
| Stressed case | 60.0 | 62.9 | 66.0 | 75.2 | 78.8 | 82.6 |

*Why show both?* The first tests the government's own assumptions. The second tests what its own package could do to them. Under stress, holding debt at 60% would need a surplus of about 2.9% of GDP.

#### Move 4: Trap

| Test | Finding |
| --- | --- |
| Binding constraint | Evidence points to power cuts, which the plan leaves alone |
| Failure claimed | Learning-by-doing that spills over to other firms |
| Instrument | Tariff and purchase subsidy reward selling at home, not learning |
| Conditions | No export test and no exit, so firms can expect rescue and lobby for renewal |

The danger is a protected, high-cost industry that keeps drawing public money while growth stalls.

#### Move 5: Call

| Claim | Verdict | Confidence | Reverses if |
| --- | --- | --- | --- |
| "Employers pay" | Workers bear most in the long run | Medium | Demand for labour is less elastic than supply (below 0.2) |
| "Subsidy helps buyers" | Sellers gain most | Medium | Supply elasticity exceeds 0.75, for example if imports reopen |
| "Plan builds industry" | Fails the design test | High, as written | It gains proven spillovers, export tests, a dated exit and a fix for power |
| "Debt is safe" | Ratio rises | High while $r > g$ | $g$ reaches $r$ with no guarantee call, or the surplus reaches the steadying level |

**Overall: reject as written, with high confidence.** Two individual findings are only medium, yet the overall call is high. Even if both flipped in the government's favour, the debt drift and the weak plan design would remain. **A sound verdict need not be certain about everything.**

Note that one reversal is not automatically approval. Buyers getting most of a subsidy still does not show that the extra packs are worth 1.9 million each in public money.

---

### Faded Example

**Brisca (invented).** GDP is 200 billion and debt is 260 billion (130%). The primary balance is zero, $r = 5\%$ and $g = 2\%$.

The government proposes:

- cutting 4 billion of public investment in ports and power lines;
- a high tariff on power cable, to protect the only local maker, which cannot expand quickly.

The multiplier on this investment is estimated at 1.5. Each 1 billion of lost GDP loses 0.4 billion of revenue. World cable sellers can easily sell elsewhere, and the public grid company has few substitutes for cable.

The ministry says: "The cut takes 4 billion off debt, and foreign sellers will pay the tariff."

**Step 1: Link (done for you).** The cut lowers GDP, which lowers revenue. The tariff raises cable costs, so the remaining grid money buys less.

> [!question] Step 2: Path  
> Find next year's debt ratio **without** the cut, then **with** it.

> [!check]- Answer & Why  
> **Without:** debt is $260 \times 1.05 = 273$ and GDP is $200 \times 1.02 = 204$, so the ratio is **133.8%**.
>
> **With:** GDP falls by $1.5 \times 4 = 6$, to 198. Revenue falls by $0.4 \times 6 = 2.4$, so the net saving is only $4 - 2.4 = 1.6$. Debt is 271.4, and the ratio is **137.1%**.
>
> Debt in crowns falls, but GDP falls proportionally more. The ratio goes **up**.

> [!question] Step 3: Pay  
> Who bears the cable tariff?

> [!check]- Answer & Why  
> Mostly **domestic buyers**. Foreign supply is very elastic (sellers can go elsewhere) and demand is inelastic, so nearly the whole tariff passes into the price. The grid company pays first, then electricity users or taxpayers. The local maker gains from the higher price.

> [!question] Step 4: Call  
> Give a verdict on the cut, with a confidence grade and a reversal condition. Test a multiplier of 0.5. Then, if you can, find the break-even multiplier.

> [!check]- Answer & Why  
> At 0.5, GDP is 202, the revenue loss is 0.8 and debt is 269.8. The ratio is 133.6%, just **below** 133.8%.
>
> For break-even, with multiplier $m$:
>
> $$
> \frac{269+1.6m}{204-4m}=\frac{273}{204}\quad\Rightarrow\quad m\approx 0.58
> $$
>
> **Verdict:** the cut raises the ratio in year one. **Confidence: medium**, because the result depends on the multiplier estimate. **Reverses if** the multiplier is below about 0.58.
>
> This is a first-year result. A lasting saving could lower the ratio later if GDP recovers, but cutting useful ports and power lines could also lower long-run $g$. The tariff makes that risk worse.

---

### Boundary Conditions & Failure Modes

| Where the routine can break | What to do |
| --- | --- |
| Elasticities or the multiplier are unknown | Run a low and a high value. If the verdict flips, lower your confidence |
| Short run and long run disagree | Give both and name the period |
| A few sellers or buyers dominate the market | Do not rely on the share formula, since pass-through can differ widely, even above 100% |
| Large price changes | Treat elasticity results as approximations |
| $r$ and $g$ are treated as fixed | Ask what the package itself does to them |

**Two overcorrections to avoid.**

- Spending cuts do not *always* raise the debt ratio. Brisca with a multiplier of 0.5 shows a fall.
- Protection does not *always* fail. It needs the same design test each time.

#### The politics check

A good condition on paper may never be enforced.

- **Who must act to stop it?** A subsidy that continues automatically survives deadlock. One needing a yearly *appropriation* (a vote releasing the money) gets reviewed, though lobbying can still renew it.
- **Who notices?** Battery sellers gain a lot each and will organise. Workers each lose a little and may not.
- **What is hidden?** A guarantee left out of the budget can grow without a vote on its cost.

So write reversal conditions that someone independent can check, with a stated consequence: "If exports miss the target in year 3, support ends unless lawmakers vote to renew it."

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Corvan  
> GDP is 500 billion, debt is 400 billion, the primary balance is zero, $r = 7\%$ and $g = 5\%$. The dossier:
>
> - A land tax raising 5 billion a year, legally paid by **tenants**. The supply of land is fixed.
> - A home-buyer grant costing 8 billion a year, where planning rules block new building.
> - A steel tariff raising 1 billion, with no end date or export test. Car exporters use the steel. The government also guarantees 25 billion of the steelmaker's debt.
> - A one-off 10 billion of borrowing for flood defences. Their benefit is estimated at 14 to 25 billion in today's money. Each crown of public money costs society 1.25.
>
> Apply all five moves. Include next year's debt ratio, with and without a guarantee call.

> [!check]- Answer & Why  
> **Link:** the tariff raises exporters' costs, which can slow growth. The guarantee puts steel's risk on the budget. The grant adds to borrowing alongside the flood works.
>
> **Pay:**
>
> - Land tax: **owners** bear it, since land cannot be withdrawn. Who sends the money does not decide this. Land prices fall as the future tax is capitalised.
> - Grant: **sellers** capture most of it through higher house prices.
> - Tariff: car makers and their customers or workers pay.
>
> **Path:**
>
> - Year-one primary balance: $5 + 1 - 8 - 10 = -12$ billion.
> - Debt: $400 \times 1.07 + 12 = 440$. GDP: 525. Ratio: **83.8%**.
> - With the guarantee called: $465/525 =$ **88.6%**.
> - Holding 80% needs debt of 420, which means a primary **surplus of 8 billion**.
>
> **Trap:** the steel support has no export test or exit, and the guarantee invites rescue. Retaliation against exports is a further risk.
>
> **Flood defences:** these are a public good. Protection for one household does not reduce it for another, and non-payers cannot easily be left out, so private provision falls short. The cost is $10 \times 1.25 = 12.5$, below even the low benefit estimate of 14.
>
| Part | Call | Confidence | Reverses if |
| --- | --- | --- | --- |
| Land tax | Keep | High on owners bearing it | It also taxes buildings, whose supply can shrink over time |
| Grant | Reject | Medium to high | New building becomes responsive enough for buyers to gain, and cost per extra home passes a benefit test |
| Steel package | Reject | High, as written | Proven failure, fitting tool, export test and exit |
| Flood works | Approve | High within the stated range | Benefits fall below 12.5 billion |
>
> **What is left over:** dropping the grant and tariff leaves a recurring surplus of $+5$ billion. That is still short of what is needed. In year two, debt is $440 \times 1.07 - 5 = 465.8$ on GDP of 551.25, or **84.5%**. The revised package is better but **not yet enough** to stop the rise.

> [!question] Transfer: a city, not a country  
> Port Ellery is losing 2% of its residents a year. It proposes a sharp rise in its local business tax to repay stadium bonds, calling the stadium a growth plan. Firms can move to a neighbouring town ten minutes away. The city cannot create its own money. Give your call, confidence and reversal condition.

> [!check]- Answer & Why  
> **Link and Pay:** the tax pushes movable firms out. Over time, more of the burden falls on what cannot easily leave: landowners through lower property values, and residents tied to the area.
>
> **Path:** the city's tax base matters more than national GDP here. Fixed bond payments on a shrinking base can start a spiral of higher rates, more departures and less revenue, the pattern to watch for after Detroit.
>
> **Trap:** nothing shows that lack of a stadium is the binding constraint.
>
> **Call:** reject. **Confidence: medium to high** on the risk, low on its exact size.
>
> **Reverses if** evidence shows firms are unlikely to move *and* the stadium brings in enough *new* revenue, beyond spending merely shifted from elsewhere in the city, to cover the bonds.

---

### Retention Anchors

**Five moves:** Link → Pay → Path → Trap → Call.

**Decision triggers**

| When you hear | Check |
| --- | --- |
| "Firms will pay" | Who can least easily change behaviour? |
| "The subsidy helps buyers" | How easily can supply expand? |
| "It is fully funded" | Is the primary balance enough, given $r$ and $g$? |
| "Cuts will lower debt" | What happens to GDP and revenue? |
| "Protection will build industry" | What failure, what tool, what test, what exit? |
| "It costs the budget nothing" | What has been guaranteed? |

**Invariants**

- The law names who remits a tax. Markets decide who bears it.
- With a positive debt and no debt jumps, a zero primary balance and $r > g$ means a rising ratio.
- A change in one part can change another part's verdict.

**Error traps**

- Adding up separate verdicts without drawing the links.
- Treating more output as proof of national gain.
- Refusing to judge because something is uncertain.
- Claiming certainty without saying what would change your mind.

The finished answer to any dossier sounds like this: **"Here is my call, how sure I am, and what would change it."**

## Chapter 8 Synthesis: Industrial Policy and the Full Audit

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Named failure: spillover or coordination"] -->|"can justify"| T["Tool: tariff, import limit, licence, subsidy, credit, export target, guarantee"]

    T --> S["Shield from rivals or special support"]
    T --> I["Incidence: who really pays"]
    T --> B["Budget cost or contingent liability"]

    S --> LP["Weaker pressure to improve"]
    ED["Export discipline: buyer verdict plus home consequence"] --> PR["Pressure to perform"]
    LP -->|"offsets"| PR
    PR --> C["Capability gain: more likely, not certain"]
    AR["Ability to respond"] --> C

    I --> DI["Dearer downstream inputs"]
    T -->|"tariffs can provoke"| RT["Retaliation: lost exports"]

    C -->|"against a counterfactual, in present value"| N["Net national gain or loss"]
    DI --> N
    RT --> N
    B -->|"resources used"| N

    S --> R["Rent"]
    R --> RS["Rent-seeking: strongest when stakes are concentrated"]
    RS --> CAP["Policy capture"]
    CAP --> X["Exit loses credibility"]
    CE["Guarantees and dependent jobs raise cost of ending"] --> X
    X --> SB["Soft budget constraint: rescue expected"]
    SB --> LP
    SB --> B

    B --> D["Debt path: primary balance, r, g"]
    N --> CALL["Call, confidence, what would change it"]
    D --> CALL
    X --> CALL
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Private learning **B:** Learning spillover | The firm that pays to learn captures the gain | Other firms' costs fall without their paying | Subsidising ordinary investment |
| **A:** Spillover **B:** Coordination failure | One firm's action benefits others, so it does too little | Each side gains only if the others also move | Using a per-unit subsidy when the missing piece is joint commitment |
| **A:** Tariff **B:** Production subsidy | The aim or effect is to raise the cost of imports | The aim is to support output without directly raising buyer prices | Calling the tariff free, or forgetting the subsidy's budget cost |
| **A:** Legal remitter **B:** Economic bearer | Asking who sends the money to government | Asking whose price or income changes | "The importer pays, so consumers are safe" (or "foreigners pay it all") |
| **A:** Export growth **B:** Competitiveness | Reporting how much was sold abroad | Testing whether buyers choose it without special support | Reading subsidised exports as proof |
| **A:** Total change **B:** Causal effect | Describing before and after | Comparing with what would have happened otherwise | Crediting policy for a global boom |
| **A:** Target success **B:** Net national gain | Judging the supported industry | Counting effects on everyone, including timing and resources | "Output rose, so it paid" |
| **A:** Transfer **B:** Real loss | Money or value moves between residents | Resources are wasted or valuable trade disappears | Counting every payment as a national loss, or ignoring who was hurt |
| **A:** Rent **B:** Rent-seeking | Naming the extra income | Naming the effort to win or keep it | Missing the resources spent on lobbying |
| **A:** Capture **B:** Soft budget constraint | The decider serves the beneficiary | The firm expects rescue and limits bend | Assuming every bailout proves capture |
| **A:** Sunset date **B:** Credible exit | Reading the written end date | Judging whether all support will actually stop | Missing extensions and replacement tools |
| **A:** Design quality **B:** Measured result | Judging the choice using what was knowable | Judging what actually happened | Letting a lucky outcome excuse a weak design |

### Interleaved Practice Set

> [!question] Problem 1: The steel dividend  
> Imported steel costs 500 per tonne, and domestic steel sells at the same price. A tariff of 100 per tonne is imposed. Foreign exporters cut their pre-tariff price to 470, and domestic steelmakers raise their price to 560. After the tariff, local manufacturers buy 4 million imported tonnes and 6 million domestic tonnes.
>
> A minister says: "Foreigners pay, the Treasury gains, and steelmakers prosper. The country must be better off."
>
> Audit the claim.

> [!check]- Answer & Why  
> **Per imported tonne:** the buyer pays 470 + 100 = 570. Buyers bear 70 and foreign exporters bear 30.
>
| Flow | Amount |
| --- | --- |
| Tariff revenue | 100 × 4m = 400m |
| Part borne by foreign exporters | 30 × 4m = 120m |
| Extra paid by users on imports | 70 × 4m = 280m |
| Extra paid by users on domestic steel | 60 × 6m = 360m |
| Total extra paid by users on tonnes still bought | 640m |
>
> - The 360m raises **no government revenue**. It goes to domestic steel producers, partly as profit and partly to cover any higher costs.
> - Much of the 640m is a transfer. It does not all count as national loss.
> - The 120m borne by foreigners is a possible national gain.
> - Against it, count lost purchases, costlier domestic production, downstream job and output losses, and retaliation.
>
> **Call:** the claim is not established. The net result needs those missing effects. A higher price for steelmakers shows who benefits, not that the country gains.

> [!question] Problem 2: The battery pact  
> A lithium refinery and a battery plant are each unprofitable unless the other is built. The government offers a 4 billion loan guarantee, calls it "free", and sets a five-year sunset. The two projects would employ 8,000 people in one politically important district.
>
> Is there a case for support? What is wrong with the description and the exit plan?

> [!check]- Answer & Why  
> **Failure:** possibly coordination. First check why private contracts, a merger or imports of the missing input cannot solve it.
>
> **Tool:** a guarantee can help both sides commit. It cannot repair a project that stays unprofitable after both are built.
>
> **Not free:** it is a contingent liability. If, for illustration, default risk is 15% and the government loses 60% of the guaranteed amount on default, the expected loss is 4bn × 0.15 × 0.60 = **0.36bn**. The possible loss is larger than this average.
>
> **Exit risk:** concentrated jobs and owners make lobbying likely. A rescue may look cheaper than closure on decision day, and expected rescue weakens cost control.
>
> **Stronger design:**
>
> - Guarantee coverage falls on a published schedule and lapses automatically.
> - Lenders and owners keep part of the loss.
> - Performance tests have stated consequences.
> - Replacement credit, subsidies or tariffs require a fresh, public decision.
> - Worker transition support makes failure survivable.
>
> **Call:** conditional support could be defensible. Five years written on paper does not make the exit credible.

> [!question] Problem 3: Patience has a price  
> A solar programme uses 100 in resources at the end of each of years 1 and 2. It produces gains of 80 at the end of each of years 5, 6 and 7.
>
> 1. Does it pay at discount rate $r = 3\%$? At $10\%$?
> 2. An audit then finds that half of each year's gain would have occurred without the programme. What changes at 3%?

> [!check]- Answer & Why  
> Present value converts a later amount to today's value: $PV = X/(1+r)^t$.
>
| Discount rate | PV of gains | PV of costs | Net |
| --- | --- | --- | --- |
| 3% | 201.1 | 191.3 | **+9.7** |
| 10% | 135.9 | 173.6 | **−37.7** |
>
> Without discounting, gains of 240 exceed costs of 200. That comparison ignores timing.
>
> With half the gains occurring anyway, only the other half is caused by the programme. At 3%, the net result is about 100.5 − 191.3 = **−90.8**.
>
> **Why:** the discount rate can reverse the verdict, and so can the counterfactual. Survival or visible production would reveal neither.

> [!question] Problem 4: The champion's victory lap  
> A government gave 20 firms directed credit and export subsidies. One became world famous, six closed, and 13 still need support. Total exports from the group rose 300%. Public debt is 60% of GDP, the interest rate is 6%, nominal GDP growth is 4%, and the primary balance is zero. The primary balance is revenue minus spending before interest.
>
> The ministry says the policy succeeded and remains affordable. Evaluate both claims.

> [!check]- Answer & Why  
> **Success is unproven.**
>
> - Judge all 20 firms, including closures and dependants, not only the famous one.
> - Export subsidies blur what the sales reveal about competitiveness.
> - A 300% rise is a total change. It needs a credible comparison.
> - Unsupported local firms may be a poor comparison if directed credit drew finance away from them.
>
> **Stable debt is not delivered.** With no other debt changes:
>
> $$
> d_{next} = 0.60 \times \frac{1.06}{1.04} \approx 61.2\%
> $$
>
> The primary surplus needed to hold the ratio at 60% is about $\frac{0.06 - 0.04}{1.04} \times 0.60 \approx 1.15\%$ of GDP.
>
> **Call:** reject "proven success". The debt ratio is rising under the stated conditions, but that alone does not show a crisis or that this programme caused it. Cuts are not automatically the fix, because they can also change GDP and revenue.

### Novel Transfer Challenge

> [!question] The sovereign cloud mandate  
> Government agencies currently buy cloud services for 8 billion a year from foreign providers. A new rule requires them to buy from domestic firms, which charge 25% more for the same service.
>
> Supporters argue:
>
> - Data centres, reliable power and trained engineers will not appear without one another.
> - No tariff or subsidy is involved, so the rule costs nothing.
> - The rule expires after six years.
>
> Agencies would need expensive system changes to switch providers again. Write an audit using **Link → Pay → Path → Trap → Call**. State how sure you are and what would change your mind.

> [!check]- Answer & Why  
> **Link**
>
> - The purchase mandate is protection, like an import limit, even without a tariff.
> - Guaranteed demand could solve a coordination failure between data centres, power and training.
> - It also removes foreign competition for the protected contracts, weakening pressure to improve.
>
> **Pay**
>
> - If quantities stay the same, agencies pay an extra 8bn × 25% = **2bn a year**, or 12bn over six years before discounting.
> - Taxpayers pay through higher taxes or borrowing, or citizens lose other services.
> - The 2bn is not necessarily all national loss. Some may be profit transferred to local firms, while extra resources needed to deliver the service are a real cost.
> - Include switching costs, service quality, power demand on other users and possible retaliation.
>
> **Path**
>
> - The premium worsens the primary balance unless offset.
> - Whether the debt ratio rises also depends on existing debt, $r$, $g$, revenue and GDP effects.
> - Later capability gains must be incremental and discounted.
>
> **Trap**
>
> - Providers gain concentrated rents and have reason to lobby for renewal.
> - Switching costs raise $C_{\text{end}}$, the cost of ending support.
> - The sunset is weak if agencies are locked in.
>
> **Call:** reject the blanket mandate as described. Confidence is **moderate**: the design is weak, but the size of any spillover or coordination gain is unknown.
>
> A limited trial would be stronger:
>
> - Cover only part of government demand, with a declining price premium.
> - Require common data formats and tested ways to switch.
> - Set reliability and cost benchmarks, plus sales to buyers free to choose.
> - End preference automatically for firms that miss them.
>
> **What would change the call:** credible evidence that the mandate creates capability that would not otherwise arise, that other tools cannot create it as cheaply, and that discounted national gains exceed all costs.

