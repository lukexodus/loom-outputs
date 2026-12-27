## Contribution Margin and Break-Even

### Advance Organizer

**Goal.** Find how many units a business must sell to stop losing money, and how many *extra* units a price cut demands. A **unit** is one thing sold, such as one bottle or one month of one subscription. **Volume** means the number of units sold.

**Refresher.** A **variable cost** rises with each unit sold, while a **fixed cost** stays the same across a range of volume, so a small drop in sales can cause a large drop in profit.

**When this procedure applies.** Use it when you can estimate three things:

- the price of one unit
- the variable cost of one unit
- the total fixed cost for the period

In this unit, "profit" means **operating profit**: what is left after cost of goods sold and operating expenses, before interest and tax.

> [!question] Entry Prediction  
> Tidewell, an illustrative bottle seller, sells 5,000 bottles a month at $20. Each bottle carries $8 of variable cost, and fixed costs are $48,000 a month. Profit is $12,000.
>
> A manager proposes: "Cut the price 10% to $18. We only need 10% more bottles to make it up."
>
> If volume does rise 10%, does profit rise, stay the same, or fall?

> [!check]- Answer & Why  
> **It falls, from $12,000 to $7,000.** At 5,500 bottles, each leaves $18 - 8 = 10$ dollars, so profit is $5{,}500 \times 10 - 48{,}000 = 7{,}000$.
>
> The price fell 10%, but the amount each bottle *leaves behind* fell from $12 to $10, which is about 17%. The variable cost did not shrink with the price.

### Conceptual Why + Worked Example

#### Start with one bottle

A customer pays $20. Making and selling that bottle uses up $6 of materials and $2 of sales commission. That leaves $12.

That $12 is not yet profit. It first has to help pay the fixed costs. It *contributes* toward them, and after they are fully paid, it contributes to profit.

- **Contribution margin** is revenue minus *all* variable costs. Per bottle it is $20 - 8 = 12$ dollars.
- **Contribution margin ratio** is contribution margin as a share of revenue: $12 / 20 = 60\%$. Of each sales dollar, 60 cents is available for fixed costs and then profit.
- **Break-even volume** is the number of units at which profit is exactly zero.

#### Tidewell's statement, re-sorted

| Cost line (5,000 bottles) | Amount | Where the statement puts it | Behavior |
| --- | --- | --- | --- |
| Materials, $6 per bottle | $30,000 | Cost of goods sold | Variable |
| Workshop rent and supervisor | $18,000 | Cost of goods sold | Fixed |
| Sales commission, $2 per bottle | $10,000 | Operating expenses | Variable |
| Salaries, software, shop rent | $30,000 | Operating expenses | Fixed |

```mermaid
flowchart TD
    R["Revenue 100,000"]
    R --> A["Income statement layout"]
    R --> B["Break-even layout"]
    A --> A1["Subtract cost of goods sold 48,000"]
    A1 --> A2["Gross profit 52,000"]
    A2 --> A3["Subtract operating expenses 40,000"]
    A3 --> P["Operating profit 12,000"]
    B --> B1["Subtract all variable costs 40,000"]
    B1 --> B2["Contribution margin 60,000"]
    B2 --> B3["Subtract all fixed costs 48,000"]
    B3 --> P
```

Both routes reach the same profit, but their middle numbers answer different questions.

#### Gross margin is not contribution margin

**Gross margin** is gross profit as a share of revenue. It subtracts cost of goods sold, which here includes fixed workshop costs and leaves out the variable commission.

| Bottles sold | Gross margin | Contribution margin ratio |
| --- | --- | --- |
| 4,000 | 47.5% | 60% |
| 5,000 | 52% | 60% |
| 6,000 | 55% | 60% |

Gross margin moves with volume because the $18,000 of fixed workshop cost is spread over more or fewer bottles. The contribution margin ratio holds still as long as price and variable cost per bottle hold still.

Suppose you take the shortcut "operating expenses ÷ gross margin" and get $40{,}000 / 0.52 \approx 76{,}923$ dollars of break-even sales. At that level Tidewell actually **loses** about $1,846.

#### Deriving break-even

Let $p$ be price, $v$ variable cost per unit, $F$ total fixed cost, and $Q$ the number of units.

$$
\text{Profit} = pQ - vQ - F = (p - v)Q - F
$$

Break-even means profit is zero, so set it to zero and solve for $Q$:

$$
0 = (p - v)Q - F
$$

$$
F = (p - v)Q
$$

$$
Q_{\text{break-even}} = \frac{F}{p - v}
$$

In words: **how many $12 contributions does it take to cover $48,000?**

To get break-even *sales dollars*, multiply units by price. This is the same as dividing fixed cost by the ratio:

$$
\text{Break-even sales} = \frac{F}{(p-v)/p}
$$

#### Worked example: Tidewell

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Sort costs | $v = 6 + 2 = 8$ and $F = 18{,}000 + 30{,}000 = 48{,}000$ | Behavior decides, whichever statement line the cost sits on |
| 2. Contribution per unit | $20 - 8 = 12$ | This is what one more sale adds toward fixed costs |
| 3. Ratio | $12 / 20 = 0.60$ | Needed to answer in dollars of sales |
| 4. Break-even units | $48{,}000 / 12 = 4{,}000$ | Count the contributions needed |
| 5. Break-even sales | $48{,}000 / 0.60 = 80{,}000$ | Same point, measured in dollars |
| 6. Check | $4{,}000 \times 12 - 48{,}000 = 0$ | Catches a mis-sorted cost only if the arithmetic used it inconsistently, so also re-read step 1 |

If the division gives a fraction, round **up**. With $F = 50{,}000$, the result is 4,166.7, and 4,166 bottles would still leave a small loss. You need 4,167.

**Break-even chart (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 350" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Tidewell break-even chart (svg_diagram): revenue crosses total cost at 4,000 bottles and 80,000 dollars</title>  
<polygon points="70,300 70,196 390,126.7" fill="`#d9534f`" opacity="0.18" />  
<polygon points="390,126.7 550,40 550,92" fill="`#3a9d5d`" opacity="0.22" />  
<line x1="70" y1="300" x2="560" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="30" stroke="currentColor" />  
<line x1="70" y1="196" x2="550" y2="196" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="70" y1="196" x2="550" y2="92" stroke="`#d9822b`" stroke-width="3" />  
<line x1="70" y1="300" x2="550" y2="40" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="390" y1="126.7" x2="390" y2="300" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="390" cy="126.7" r="5" fill="currentColor" />  
<line x1="470" y1="83.3" x2="470" y2="109.3" stroke="`#3a9d5d`" stroke-width="3" />  
<g fill="currentColor">  
<text x="70" y="318" text-anchor="middle">0</text>  
<text x="230" y="318" text-anchor="middle">2,000</text>  
<text x="390" y="318" text-anchor="middle">4,000</text>  
<text x="550" y="318" text-anchor="middle">6,000</text>  
<text x="310" y="340" text-anchor="middle">Bottles sold per month</text>  
<text x="62" y="304" text-anchor="end">0</text>  
<text x="62" y="217" text-anchor="end">40</text>  
<text x="62" y="131" text-anchor="end">80</text>  
<text x="62" y="44" text-anchor="end">120</text>  
<text x="70" y="18">Dollars (thousands)</text>  
<text x="556" y="40">Revenue</text>  
<text x="556" y="90">Total cost</text>  
<text x="556" y="200">Fixed</text>  
<text x="380" y="112" text-anchor="end">Break-even</text>  
<text x="130" y="232">Loss</text>  
<text x="478" y="126">Profit 12</text>  
</g>  
</svg>

Left of the crossing, the red gap is loss. Right of it, the green gap is profit.

#### The price cut

To keep the old profit, require profit to equal a target $T$ instead of zero. The same rearrangement gives:

$$
Q = \frac{F + T}{p - v}
$$

At the new $18 price:

$$
Q = \frac{48{,}000 + 12{,}000}{18 - 8} = 6{,}000
$$

| Scenario | Bottles | Revenue | Contribution margin | Profit |
| --- | --- | --- | --- | --- |
| Today, $20 | 5,000 | $100,000 | $60,000 | $12,000 |
| $18, 10\% more bottles | 5,500 | $99,000 | $55,000 | $7,000 |
| $18, 20\% more bottles | 6,000 | $108,000 | $60,000 | $12,000 |

Volume must rise **20%** just to stand still. In the last row, revenue grows 8% and profit grows 0%, so revenue growth alone says nothing about whether each sale got better.

The percentage trap is about the base. The same $2 is 10\% of the $20 price but about 16.7% of the $12 contribution. The required volume is old contribution over new contribution: $12 / 10 = 1.20$.

### Faded Example

Ledgerlite, an illustrative software company, charges $50 per subscriber per month and has 1,800 subscribers. Profit is $12,000.

| Cost line (monthly) | Where the statement puts it | Behavior |
| --- | --- | --- |
| Hosting, $6 per subscriber | Cost of goods sold | Variable |
| Platform upkeep salaries, $14,000 | Cost of goods sold | Fixed |
| Support tool licenses, $4 per subscriber | Operating expenses | Variable |
| Other salaries and office, $46,000 | Operating expenses | Fixed |

> [!question] Fill the missing steps
>
> 1. Variable cost per subscriber $= 6 + 4 = 10$. *(done)*
> 2. Total fixed cost $= 14{,}000 + 46{,}000 = 60{,}000$. *(done)*
> 3. Contribution margin per subscriber $=$ ______
> 4. Contribution margin ratio $=$ ______
> 5. Break-even subscribers $=$ ______ and break-even monthly sales $=$ ______
> 6. Price falls 20% to $40. Subscribers needed to keep $12,000 of profit $=$ ______, an increase of ______ %.

> [!check]- Answer & Why  
> 3. $50 - 10 = 40$. Only costs that rise with a subscriber come out here.  
> 4. $40 / 50 = 80\%$. The gross margin is lower, about 72.4%, because it also subtracts the fixed platform salaries (and skips the license cost).  
> 5. $60{,}000 / 40 = 1{,}500$ subscribers, and $60{,}000 / 0.80 = 75{,}000$ dollars.  
> 6. The new contribution is $40 - 10 = 30$. Then $(60{,}000 + 12{,}000) / 30 = 2{,}400$, an increase of **33.3%** over 1,800.
>
> A 20% price cut removed 25% of each subscriber's contribution ($10 of $40). Revenue would rise from $90,000 to $96,000 while profit stays flat.

### Boundary Conditions & Failure Modes

#### 1. Contribution margin is zero or negative

If $p \le v$, no break-even volume exists. With a negative contribution, each extra sale deepens the loss. The formula returns a negative number, which is a warning and not a target.

#### 2. A fixed cost steps up

Say Tidewell's workshop can make at most 5,500 bottles, and a second shift adds $8,000 of fixed cost, raising capacity to 9,000. The 6,000-bottle answer is now impossible at $48,000 of fixed cost. Recalculate:

$$
Q = \frac{56{,}000 + 12{,}000}{10} = 6{,}800
$$

The price cut now needs **36%** more volume. Always check that your answer lies inside the volume range where your fixed cost holds.

#### 3. Variable cost changes with price, or the product mix shifts

If commission were 10% of price instead of a flat $2, it would fall to $1.80 at the new price. Contribution would be $10.20, and the target would be 5,883 bottles.

With several products that have different ratios, a single break-even sales figure holds only while each product keeps the same share of sales.

#### 4. Break-even profit is not break-even cash

Suppose Tidewell breaks even in a month. Fixed costs include $5,000 of depreciation, customer balances rise $6,000, inventory rises $9,000, and nothing else changes. By the indirect method:

$$
0 + 5{,}000 - 6{,}000 - 9{,}000 = -10{,}000
$$

Profit is zero, yet operations used $10,000 of cash. Equipment purchases and loan repayments could take still more.

#### 5. Building unsold stock raises reported profit

GAAP and IFRS count fixed production costs, such as workshop rent, as part of the cost of inventory. The model above assumes Tidewell makes what it sells.

Now let it make 5,400 bottles and sell 4,500 at $20:

- The break-even layout gives $4{,}500 \times 12 - 48{,}000 = 6{,}000$ of profit.
- Each bottle made carries $18{,}000 / 5{,}400$ of workshop cost.
- The 900 unsold bottles hold $3,000 of that cost on the balance sheet.
- Reported profit is therefore **$9,000**, with no extra sale.

Cash is worse off, because materials for 900 extra bottles cost $5,400. This can be innocent, such as stocking up before a busy season. It can also be used to flatter profit while following the accounting rules. **Red flag:** profit improves while inventory grows faster than sales and operating cash flow weakens.

Published statements also do not normally label costs as variable or fixed. When you analyze an outside company, your split is an estimate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An illustrative phone-case retailer reports this month, having sold 8,000 cases at $25. It bought and sold the same number of cases.
>
| Line | Amount |
| --- | --- |
| Revenue | $200,000 |
| Cost of goods sold: cases at $9 each | $72,000 |
| Cost of goods sold: warehouse rent | $20,000 |
| Operating expenses: commission at $1 per case | $8,000 |
| Operating expenses: salaries, software, shop rent | $70,000 |
| Operating profit | $30,000 |
>
> 1. Find the contribution margin per case and the ratio.
> 2. Find break-even cases and sales.
> 3. The price drops 20%. How many cases keep profit at $30,000, and what percentage increase is that?

> [!check]- Answer & Why
>
> 1. Variable cost is $9 + 1 = 10$, so contribution is $25 - 10 = 15$ and the ratio is **60%**. The gross margin of 54% is a different number because it includes rent and omits commission.
> 2. Fixed cost is $20{,}000 + 70{,}000 = 90{,}000$. Break-even is $90{,}000 / 15 = 6{,}000$ cases, or $90{,}000 / 0.60 = 150{,}000$ dollars.
> 3. The new price is $20 and contribution is $10. Cases needed are $(90{,}000 + 30{,}000) / 10 = 12{,}000$, an increase of **50%**.
>
> A 20% price cut removed one third of each case's contribution ($5 of $15). Keeping two thirds means selling $3/2$ as many.

> [!question] Transfer: the growth story  
> A software firm charges a flat $30 per user per month. Each user costs $34 a month in computing fees. Fixed costs are $50,000. Users doubled from 2,000 to 4,000, and the founder says, "Revenue doubled. Scale will get us to break-even."
>
> Test the claim. Then find break-even users if computing fees can be cut to $20.

> [!check]- Answer & Why  
> Contribution is $30 - 34 = -4$ per user.
>
| Users | Revenue | Profit |
| --- | --- | --- |
| 2,000 | $60,000 | -$58,000 |
| 4,000 | $120,000 | -$66,000 |
>
> The claim is false. Revenue doubled and the loss **grew**, because every user costs more than they pay. More volume cannot fix this. The price, the variable cost, or both must change.
>
> At $20 of fees, contribution is $10 and break-even is $50{,}000 / 10 = 5{,}000$ users. That assumes the $50,000 still holds at that size and the lower fee is actually achieved.

### Retention Anchors

**Decision triggers**

- "How many must we sell?" means $F / (p - v)$.
- "How much in sales?" means $F$ divided by the contribution margin ratio.
- "Should we cut the price?" means recompute contribution per unit **first**, then $(F + T) / (p_{\text{new}} - v)$.

**Invariants**

- Break-even is the point where total contribution margin equals total fixed cost.
- Sort costs by whether they move with volume, wherever they appear on the statement.
- Required volume multiple for the same profit is old contribution per unit divided by new, provided fixed cost and the target profit are unchanged.

**Error traps**

- Using gross margin in place of the contribution margin ratio.
- Matching a 10% price cut with 10% more volume.
- Ignoring a fixed-cost step that your answer crosses.
- Reading break-even profit as break-even cash.
- Treating revenue growth as proof that each sale makes money.
- Treating rule-following accounts as proof that profit was not flattered.
