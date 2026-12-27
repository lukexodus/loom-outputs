## Reverse-Engineering Cost Behavior From Published Statements

### Advance Organizer

**Goal.** From two years of a company's reports, estimate how much of each revenue dollar goes to costs that rise with sales, how much cost stays put, and what could make that estimate wrong.

**Refreshers**

- **Contribution margin and break-even:** contribution margin is revenue minus variable cost, and break-even is where it exactly covers fixed cost.
- **Capitalize or expense:** a cost can be expensed now, or recorded as an asset (capitalized) and expensed later, as with a delivery van.

**Where this connects.** The income statement is the period's scorecard. In "Sales Down 10%, Profit Down 60%," you *knew* which costs were fixed and predicted profit. Now you work backward from how profit moved to estimate the split.

**When it applies.** Use it when you have at least two comparable periods of **published statements** (the reports a company releases to outsiders) and no internal cost records.

> [!question] Entry Prediction  
> Larkfield makes furniture and sells it in its own shops ($ thousands).
>
| Income statement | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 1,000 | 1,200 |
| Cost of goods sold (COGS) | 600 | 670 |
| Gross profit | 400 | 530 |
| Operating expenses | 300 | 330 |
| Operating profit | 100 | 200 |
>
> A classmate says, "COGS is variable and operating expenses are fixed." Using Year 1, predict both cost lines for Year 2. Where does the rule fail?

> [!check]- Answer & Why  
> The rule says COGS is 60 cents per revenue dollar and operating expenses stay at 300. It predicts COGS of $0.60 \times 1{,}200 = 720$ and expenses of 300.
>
> Reported COGS is 670 and reported expenses are 330. **Both labels fail.** COGS rose less than sales, so something in it may be holding still. Operating expenses rose, so something in them may be moving with sales. The statement never claimed either line was purely one kind.

### Conceptual Why + Worked Example

#### Function labels are not behavior labels

A label **by function** says what a cost was *for*: making the goods, or selling and running the business. A label **by behavior** says what the cost *does when sales volume changes*: moves with it (variable), holds still (fixed), or jumps at a threshold (step). Income statements generally do not label costs by behavior.

| Line on statement | Could contain variable cost | Could contain fixed or step cost |
| --- | --- | --- |
| COGS | Wood, fabric, hourly assembly pay | Factory rent, equipment depreciation, supervisor salaries |
| Operating expenses | Sales commissions, packaging | Shop rent, head-office salaries |

Some companies reporting under IFRS list costs by type instead, such as "employee costs" or "materials." That still does not tell you behavior: employee costs can mix hourly and salaried pay.

#### Why comparing two years works

Start concretely. Larkfield's total operating cost (COGS plus operating expenses) went from 900 to 1,000 while revenue went from 1,000 to 1,200. So **200 more revenue came with 100 more cost**, or 50 cents per extra dollar.

In general, suppose each year follows the same rule, where $v$ is the variable-cost share of revenue and $F$ is fixed cost:

$$
\text{Cost} = F + v \times \text{Revenue}
$$

Subtract Year 1 from Year 2. $F$ appears in both, so it cancels, leaving only the part that moved. This is the **two-period change estimate** ($\Delta$ means "change in"):

$$
v = \frac{\Delta \text{Cost}}{\Delta \text{Revenue}} \qquad F = \text{Cost} - v \times \text{Revenue}
$$

The catch is the phrase *same rule*. The method assumes that $F$, selling prices, the blend of products sold (**mix**) and the cost of each unit all stayed put.

#### The procedure

```mermaid
flowchart TD
    A["Step 1: Line up revenue and total operating cost for both years"] --> B["Step 2: Estimate v, then F"]
    B --> C["Step 3: Translate into contribution margin and break-even"]
    C --> D["Step 4: Check the balance sheet, cash flow and notes"]
    D --> E{"Did anything break the same-rule assumption?"}
    E -- Yes --> F["Step 5: Restate to like-for-like and estimate again"]
    E -- No --> G["Step 6: Report the estimate and what could mislead"]
    F --> G
```

#### Worked example: first pass

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Total cost | Year 1: $600+300=900$. Year 2: $670+330=1{,}000$ | Combining lines avoids trusting function labels |
| 2. Variable share | $v = 100/200 = 0.50$ | Only the change can reveal what moves |
| 2. Fixed cost | $F = 900 - 0.50\times1{,}000 = 400$ | Whatever the variable part does not explain |
| 3. Contribution margin ratio | $1 - 0.50 = 50\%$ | Share of each dollar left to cover $F$ |
| 3. Break-even revenue | $400 / 0.50 = 800$ | Contribution equals fixed cost here |

Plugging in Year 2 gives $400+0.50\times1{,}200=1{,}000$. This checks your arithmetic **only**. A straight line always passes through two points, so a perfect fit is no evidence that the estimate is right.

#### Step 4: open the other statements

| Balance sheet, year-end | Year 1 | Year 2 |
| --- | --- | --- |
| Accounts receivable | 80 | 95 |
| Inventory | 150 | 440 |
| Accounts payable | 70 | 130 |

| Year 2 operating cash flow (indirect method) | Amount |
| --- | --- |
| Net profit (no interest or tax, to keep it simple) | 200 |
| Add back depreciation | 60 |
| Receivables increase | (15) |
| Inventory increase | (290) |
| Payables increase | 60 |
| **Operating cash flow** | **15** |

Profit doubled to 200, yet operations produced only 15 of cash. **Net profit is not cash generation.** Inventory nearly tripled while revenue rose 20%.

The notes (explanations attached to the statements) say:

- Selling prices and mix were unchanged, and no locations were added.
- Factory fixed costs were 100 in each year.
- In Year 1, the factory made what it sold. In Year 2, it made more, and **30 of that year's factory fixed cost is still in inventory**.

#### Step 5: restate and estimate again

Why does inventory affect a *cost* estimate? Factory costs, including fixed ones, attach to the goods made. They reach COGS only when those goods are sold. Building extra stock therefore parks part of the factory rent and depreciation on the balance sheet.

To compare like with like, add the 30 back: Year 2 cost becomes 1,030.

| Measure | As reported | Restated |
| --- | --- | --- |
| $v$ | 0.50 | $130/200=$ **0.65** |
| $F$ | 400 | $900-650=$ **250** |
| Contribution margin ratio | 50% | **35%** |
| Break-even revenue | 800 | $250/0.35\approx$ **714** |
| Year 2 operating profit | 200 | **170** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="Two cost lines through the Year 1 point. The reported line starts at fixed cost 400 with a gentle slope. The restated line starts at 250 with a steeper slope." font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="320" y="20" text-anchor="middle" font-weight="bold">A small change in Year 2 tilts the whole line (svg_diagram)</text>  
<rect x="455.7" y="40" width="77.2" height="300" fill="currentColor" opacity="0.08" />  
<line x1="70" y1="340" x2="620" y2="340" stroke="currentColor" />  
<line x1="70" y1="340" x2="70" y2="40" stroke="currentColor" />  
<line x1="70" y1="240" x2="610" y2="65" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="455.7" y1="115" x2="532.9" y2="90" stroke="currentColor" stroke-width="3" />  
<line x1="70" y1="277.5" x2="610" y2="50" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="455.7" y1="115" x2="532.9" y2="82.5" stroke="`#d9730d`" stroke-width="3" />  
<circle cx="455.7" cy="115" r="5" />  
<circle cx="532.9" cy="90" r="4" />  
<circle cx="532.9" cy="82.5" r="4" fill="`#d9730d`" />  
<text x="78" y="230">Reported: F = 400, v = 0.50</text>  
<text x="78" y="300" fill="`#d9730d`">Restated: F = 250, v = 0.65</text>  
<text x="448" y="108" text-anchor="end">Year 1</text>  
<text x="542" y="100">Year 2</text>  
<text x="494" y="332" text-anchor="middle">observed</text>  
<text x="455.7" y="357" text-anchor="middle">1,000</text>  
<text x="532.9" y="357" text-anchor="middle">1,200</text>  
<text x="70" y="357" text-anchor="middle">0</text>  
<text x="345" y="380" text-anchor="middle">Revenue (thousands)</text>  
<text x="20" y="190" text-anchor="middle" transform="rotate(-90 20 190)">Total operating cost</text>  
</svg>

The shaded band is all you observed. Dashed parts, including the fixed-cost starting points, are projections.

The restated COGS line alone rose 100 on 200 of revenue, implying $600-0.5\times1{,}000=100$ of fixed cost. That matches the factory note, which is independent support.

#### Step 6: the verdict

"Roughly 65 cents of each revenue dollar is variable and fixed cost is about 250, assuming stable price, mix and capacity. Reported profit was helped by building inventory."

This treatment of factory cost is **permitted** under accounting standards, which also set limits on it. So **compliance does not rule out flattering profit**. The pattern is a red flag to investigate, not proof of intent: Larkfield might be stocking up for an expected rush. In real filings, you will rarely be handed the 30, so you may only be able to say which direction the distortion runs.

### Faded Example

Copperfield is an outdoor-goods retailer ($ thousands).

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 2,000 | 2,500 |
| COGS | 1,200 | 1,450 |
| Operating expenses | 650 | 750 |
| Year-end inventory | 300 | 375 |

Note: a second stockroom, leased from the start of Year 2, added 50 of rent. Prices and mix were unchanged.

> [!question] Fill in the missing steps
>
> 1. Total cost: Year 1 = 1,850. Year 2 = ____
> 2. The stockroom rent is a ____ cost, so like-for-like Year 2 cost = ____
> 3. $v$ = ____ / 500 = ____
> 4. Old fixed cost = ____. Fixed cost going forward = ____
> 5. Break-even revenue going forward = ____
> 6. Days inventory outstanding (inventory / COGS × 365): Year 1 ≈ 91. Year 2 ≈ ____. Is there a red flag?

> [!check]- Answer & Why
>
> 1. **2,200.**
> 2. A **step** cost. Like-for-like cost is **2,150**. Left in, the jump would be mistaken for cost that rises with every sale.
> 3. $300/500=$ **0.60**.
> 4. Old: $1{,}850-0.60\times2{,}000=$ **650**. Going forward: **700**, because the rent is still being paid. Remove the step to *measure* $v$, then add it back to *forecast*.
> 5. $700/0.40=$ **1,750**.
> 6. $375/1{,}450\times365\approx$ **94**. Inventory grew about in line with sales, so there is no strong flag. An inventory increase alone is not evidence of a problem.
>
> Skipping the step adjustment gives $v=0.70$, $F=450$ and break-even of 1,500, which understates the real hurdle by 250.

### Boundary Conditions & Failure Modes

| What changed | How it misleads | What to do |
| --- | --- | --- |
| Selling price | Revenue moves without matching volume or cost | Restate Year 2 units at the Year 1 price |
| Mix | A shift between products changes average $v$ | Look for product-line detail in the notes |
| Step in capacity | A jump looks variable, or a removal looks like savings | Remove it to estimate, then restore it to forecast |
| Input cost or efficiency | Cost per unit is no longer the same | Adjust if disclosed; otherwise widen your range |
| One-off item | A non-repeating charge or gain distorts $\Delta$Cost | Remove it |
| Inventory build or run-down | Fixed factory cost moves into or out of inventory | Check inventory against sales |
| Accounting choice or estimate | Capitalizing, longer asset lives or a smaller bad-debt allowance lowers expense | Read the notes and restate both years the same way |

**A price trap in miniature.** A shop sells 100 items at $10, with cost of $900. Next year it sells the same 100 items at $11, and cost is still $900. The formula gives $v=0/100=0$. The cost of an item did not vanish; revenue changed for a reason the method cannot see.

**Warning signs**

- **$v$ below 0, $v$ above 1, or $F$ below 0:** suspect a broken assumption. A plausible-looking answer can still be wrong.
- **Tiny revenue change:** if revenue moves by only 10, an unrelated cost wobble of 5 shifts $v$ by 0.50.
- **Far from the observed range:** fixed costs that hold at today's volume may not hold at half or double.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem
>
| $ thousands | Year 1 | Year 2 |
| --- | --- | --- |
| Revenue | 800 | 1,000 |
| COGS | 480 | 590 |
| Operating expenses | 220 | 280 |
>
> Year 2 expenses include a one-time legal settlement of 30. Prices, mix, capacity and inventory were unchanged. Estimate $v$, $F$ and break-even revenue.

> [!check]- Answer & Why  
> Like-for-like Year 2 cost is $590+280-30=840$, against 700 in Year 1.
>
> $v=140/200=0.70$. $F=700-0.70\times800=140$. Break-even revenue is $140/0.30\approx467$.
>
> Leaving in the settlement gives $v=0.85$ and $F=20$. It would treat a single legal bill as a cost that recurs with every sale.

> [!question] B. Transfer: a software company  
> Tallyleaf sells yearly software subscriptions ($ thousands unless noted).
>
|  | Year 1 | Year 2 |
| --- | --- | --- |
| Average paid accounts (count) | 1,000 | 1,800 |
| Yearly price per account ($) | 1,200 | 1,000 |
| Revenue | 1,200 | 1,800 |
| Total operating cost | 1,300 | 1,580 |
| Operating profit | (100) | 220 |
>
> - In Year 2, Tallyleaf began capitalizing 200 of development work of a kind it had expensed before. The software is not yet in use, so there is no amortization.
> - Year 2 operating cash flow is 510, including a 260 rise in deferred revenue. Investing cash flow is (200).
>
> The CEO says, "Revenue is up 50% and we are profitable. The model is proven."
>
> 1. Make the cost comparison like-for-like and remove the price change. Find $v$ and $F$.
> 2. Find $v$ and break-even revenue at the *new* price.
> 3. What do you tell the CEO about profit and cash?

> [!check]- Answer & Why  
> **1.** Add back the capitalized work: Year 2 cost is $1{,}580+200=1{,}780$. Value Year 2 accounts at the old price: $1{,}800\times\$1{,}200=2{,}160$ thousand.
>
> $v=(1{,}780-1{,}300)/(2{,}160-1{,}200)=480/960=0.50$, and $F=1{,}300-0.50\times1{,}200=700$.
>
> **2.** Variable cost per account is $0.50\times\$1{,}200=\$600$. At $1,000, $v=600/1{,}000=0.60$. Break-even revenue is $700/0.40=1{,}750$.
>
> **3.** On the old accounting basis, profit is $1{,}800-1{,}780=20$, not 220. Revenue is barely above break-even, and each account now contributes $400 instead of $600. **Fast growth did not show that each sale became more profitable.**
>
> Cash minus the development spending is $510-200=310$. Of that, 260 came from customers paying ahead for service Tallyleaf still has to provide. It is real cash, but it is not yet earned and it carries a future cost. Without that increase, only 50 remains.
>
> Using reported figures would give $v\approx0.47$ and break-even of about 1,390, far too optimistic.

### Retention Anchors

**Decision triggers**

- "Which costs are fixed?" and only published reports: compare changes across periods.
- Profit up sharply while operating cash falls: inspect working capital, especially inventory.
- A new footnote on capitalizing, estimates or capacity: restate before estimating.

**Invariants**

- $v=\Delta\text{Cost}/\Delta\text{Revenue}$, then $F=\text{Cost}-vR$.
- The result is an **estimate** that holds only if the same cost rule applied in both years.
- Always state what would mislead: **price, mix, steps**, then one-offs, inventory and accounting choices.

**Error traps**

- Reading COGS as entirely variable, or operating expenses as entirely fixed.
- Treating a perfect two-point fit as proof.
- Equating profit with cash, growth with healthy economics, or compliance with a clean picture.
