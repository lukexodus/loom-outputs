## Percentages, Ratios, and Growth

### Advance Organizer

**Goal.** By the end of this unit you can name the **base** behind any percentage, turn totals into amounts per single unit, work a growth rate forwards and backwards, and explain why a 50% fall followed by a 50% rise does not get you back to the start.

**What you need.** You need basic arithmetic with whole numbers and decimals, and the ability to rearrange an equation to find one unknown.

**When this applies.** Use it whenever a company reports a claim such as "up 40%", "costs are 20% of the total", or "$9 per box".

Three ideas do the work:

| Idea | Question it answers | Example |
| --- | --- | --- |
| **Percent of a base** | How big is this part compared with that whole? | 30 of 200 customers is 15% |
| **Per-unit ratio** | How much is there for each one? | $600 over 50 boxes is $12 per box |
| **Percentage change** | How far did it move from where it started? | 80 to 100 is a 25% rise |

A **ratio** is one number divided by another. The **base** is the number you compare against, which usually goes on the bottom of the division.

> [!question] Entry Prediction  
> Write down both answers before opening the key.
>
> 1. A shop has 800 orders in January. Orders fall 50% in February, then rise 50% in March. How many orders are there in March?
> 2. Another shop says, "Orders are up 25%, to 2,500." Were last year's orders 1,875?

> [!check]- Answer & Why
>
> 1. **600, not 800.** The fall is 50% of 800, which removes 400 and leaves 400. The rise is 50% of **400**, which adds only 200. The same percentage was applied to two different bases.
> 2. **No, they were 2,000.** The 25% was measured on last year's number, not on 2,500. Check it: 25% of 2,000 is 500, and 2,000 + 500 = 2,500. Taking 25% off 2,500 uses the wrong base.

### Conceptual Why + Worked Example

#### Why the base comes first

**Percent** means "per hundred". It rescales any base to 100 so that different sizes can be compared.

$$
\text{percent} = \frac{\text{part}}{\text{base}} \times 100\%
$$

The same equation can be rearranged to find whichever piece is missing. Suppose a lender charges 6% interest per year on an $8,000 loan, with the balance unchanged all year.

- **Find the part:** $0.06 \times 8{,}000 = 480$, so the interest is $480.
- **Find the rate:** $480 \div 8{,}000 = 0.06$, which is 6%.
- **Find the base:** $480 \div 0.06 = 8{,}000$, so the loan is $8,000.

A **per-unit ratio** divides a total by a count: $480 over 12 months is $40 **per month**. Always keep the "per what" label, because a number without it cannot be interpreted.

#### Why growth multiplies

**Percentage change** always uses the **old** value as its base:

$$
\text{change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\%
$$

Call the change $g$, written as a decimal. The new value is the old value plus $g$ times the old value:

$$
\text{new} = \text{old} \times (1 + g)
$$

- **Forwards:** multiply. A 10% rise on 7,000 is $7{,}000 \times 1.10 = 7{,}700$.
- **Backwards:** divide. If 7,700 is the result of a 10% rise, the start was $7{,}700 \div 1.10 = 7{,}000$.
- **A fall:** $g$ is negative. A 10% fall multiplies by $0.90$. Reports may show it in parentheses, as (10%).

```mermaid
flowchart TD
    A["Name the base: percent OF what, or change FROM what?"] --> B{"What is asked?"}
    B -->|"Share of a whole"| C["part ÷ base"]
    B -->|"Amount for each one"| D["total ÷ count, keep the unit label"]
    B -->|"Size of a change"| E["(new − old) ÷ old"]
    B -->|"Value after a change"| F["old × (1 + g)"]
    B -->|"Value before a change"| G["new ÷ (1 + g)"]
    B -->|"Gap between two percents"| H["subtract: percentage points"]
```

#### Worked example: a fast-growing meal-kit company

Harbor Kits sells meal boxes by **subscription**, meaning customers sign up to receive boxes repeatedly. Each column below is one **quarter**, a three-month reporting period. "Order value" is the total price of all boxes delivered in the quarter.

| Harbor Kits | Quarter 1 | Quarter 2 |
| --- | --- | --- |
| Subscribers at start | 4,000 | 5,000 |
| Subscribers who joined | 2,000 | 3,500 |
| Subscribers who left | (1,000) | (1,500) |
| Subscribers at end | 5,000 | 7,000 |
| Boxes delivered | 30,000 | 42,000 |
| Order value | $1,500,000 | $1,890,000 |
| Delivery cost | $240,000 | $378,000 |

The headline says **"Subscribers up 40%!"** Test what that does and does not show.

**Step 1: Check the roll-forward.** $5{,}000 + 3{,}500 - 1{,}500 = 7{,}000$.  
*Why:* if opening, increases, decreases and closing do not agree, every ratio built on them is suspect.

**Step 2: Compute the change in each total, with Quarter 1 as the base.**

- Subscribers at end: $(7{,}000 - 5{,}000) \div 5{,}000 = 40\%$
- Boxes: $(42{,}000 - 30{,}000) \div 30{,}000 = 40\%$
- Order value: $(1{,}890{,}000 - 1{,}500{,}000) \div 1{,}500{,}000 = 26\%$

*Why:* boxes rose 40% but their value rose only 26%, so something changed for each box.

**Step 3: Convert totals to amounts per box.**

| Per box | Quarter 1 | Quarter 2 | Change |
| --- | --- | --- | --- |
| Order value | $50 | $45 | (10%) |
| Delivery cost | $8 | $9 | 12.5% |

*Why:* a total can rise just because there are more boxes. Dividing by the box count removes that effect of size.

**Step 4: Compute shares within each quarter.**

- Delivery cost as a share of order value: $240{,}000 \div 1{,}500{,}000 = 16\%$, then $378{,}000 \div 1{,}890{,}000 = 20\%$.
- Leavers as a share of starting subscribers: $1{,}000 \div 4{,}000 = 25\%$, then $1{,}500 \div 5{,}000 = 30\%$.

*Why:* each share uses its own quarter's base. The second one divides a flow (leaving, over the quarter) by a stock (subscribers at the starting instant).

**Step 5: Say how the shares moved, using the right words.**

Delivery cost went from 16% to 20% of order value. That is:

- a rise of **4 percentage points** ($20 - 16$), the plain gap between two percentages;
- a rise of **25 percent** ($4 \div 16$), the change measured against the starting 16%.

Both are correct, and they are **not interchangeable**. "Delivery cost share rose 4%" would wrongly suggest that 16% became about 16.6%.

**Verdict.** The 40% growth is real. Over the same period, each box was worth 10% less, cost 12.5% more to deliver, and a larger share of starting subscribers left. **A growing total does not show that each unit is getting better.** These figures alone do not settle the company's overall health, but they tell you the headline is not enough.

#### Why a fall and a rise do not cancel

(svg_diagram) The rise is measured on a smaller base than the fall.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" width="100%" role="img" aria-label="Bars showing 100 falling to 50, then rising to 75, still 25 below the start">  
 <title>(svg_diagram) A 50% fall then a 50% rise</title>  
 <line x1="20" y1="200" x2="500" y2="200" stroke="currentColor" stroke-width="1" />  
 <line x1="130" y1="40" x2="490" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="6 5" />  
 <rect x="40" y="40" width="90" height="160" fill="`#4f7fd9`" />  
 <rect x="215" y="120" width="90" height="80" fill="`#d9823b`" />  
 <rect x="390" y="80" width="90" height="120" fill="`#3f9b6d`" />  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="85" y="220">Start: 100</text>  
 <text x="260" y="220">After fall: 50</text>  
 <text x="435" y="220">After rise: 75</text>  
 <text x="172" y="102">−50% of 100</text>  
 <text x="347" y="102">+50% of 50</text>  
 <text x="435" y="64">25 short</text>  
 <text x="260" y="30">starting level</text>  
 </g>  
</svg>

Multiply the two growth factors:

$$
100 \times 0.50 \times 1.50 = 75
$$

The combined change is a **25% fall**. To find the rise $r$ that really restores the start after a 50% fall, solve for the one unknown:

$$
0.50 \times (1 + r) = 1 \quad\Rightarrow\quad 1 + r = 2 \quad\Rightarrow\quad r = 100\%
$$

The order does not matter either: rising 50% and then falling 50% also gives $1.50 \times 0.50 = 0.75$.

### Faded Example

> [!question] Fill in the missing steps  
> A company rents out software for a monthly fee. A customer who pays is called an **account**.
>
|  | Month 1 | Month 2 |
| --- | --- | --- |
| Accounts at start | 220 | 250 |
| Joined | 60 | 90 |
| Left | (30) | (40) |
| Accounts at end | 250 | ? |
| Total fees for the month | $20,000 | $21,000 |
| Support cost | $3,000 | $4,200 |
>
> For "per account", divide by accounts at the **end** of the month.
>
> 1. **Roll-forward (done for you in part):** $250 + 90 - 40 = $ ____
> 2. Change in accounts at end: (____ − 250) ÷ ____ = ____
> 3. Change in total fees: ____
> 4. Fees per account: Month 1 = $20,000 ÷ 250 = $80. Month 2 = ____. Change = ____
> 5. Support cost as a share of fees: Month 1 = ____. Month 2 = ____
> 6. The share moved by ____ percentage points, which is a ____ percent rise.

> [!check]- Answer & Why
>
> 1. **300.** Opening plus increases minus decreases gives closing.
> 2. $(300 - 250) \div 250 = $ **20%**. The base is Month 1's ending count.
> 3. $1{,}000 \div 20{,}000 = $ **5%**. Fees grew much more slowly than accounts.
> 4. $21{,}000 \div 300 = $ **$70**, a change of $(70 - 80) \div 80 = $ **(12.5%)**. Each account now brings in less.
> 5. **15%** and **20%**. Each uses its own month's fee total as the base.
> 6. **5 percentage points**, which is a **33.3% rise** ($5 \div 15$). Points measure the gap, while percent measures the gap against where it started.

### Boundary Conditions & Failure Modes

The arithmetic can be correct while the conclusion is wrong. Check these cases.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Old value is zero | Dividing by zero is impossible, so there is no percentage change | Report the amounts |
| Old value is negative | The sign misleads (see below) | Report the change in amount |
| Tiny base | 2 customers to 6 is "200% growth" but only 4 people | Show the counts beside the percent |
| Growth over two periods | +10% then +20% is not +30% | Multiply: $1.10 \times 1.20 = 1.32$, or +32% |
| Periods of different length | A month's flow looks small beside a quarter's | Compare equal periods |
| Stock divided into a flow | Start, end or average count gives different answers | State your choice and keep it the same |

**Negative base.** Equity, the owner's leftover claim, is negative when a company owes more than it has. If equity moves from ($200) to $100, the formula gives:

$$
\frac{100 - (-200)}{-200} = -150\%
$$

The position **improved** by $300, yet the formula shows a negative percentage.

**Averaging percentages.** Store A loses 10% of 100 accounts, which is 10. Store B loses 50% of 900 accounts, which is 450. The combined loss is $460 \div 1{,}000 = 46\%$, not the simple average of 30%. Add the parts and the bases first, then divide.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: an online shop
>
> - Year 2 had 15,000 orders, which was 25% more than Year 1.
> - Total order value was $600,000 in Year 1 and $675,000 in Year 2.
> - The share of orders returned was 4% in Year 1 and 6% in Year 2.
>
> Find:
>
> 1. Year 1's order count.
> 2. The change in order value per order.
> 3. The change in the return share, stated two ways.
> 4. The percentage change in the **number** of returned orders.
> 5. If orders fall 20% in Year 3, the rise needed in Year 4 to get back to 15,000.

> [!check]- Answer & Why
>
> 1. $15{,}000 \div 1.25 = $ **12,000**. Divide, because the 25% was based on Year 1.
> 2. $50 falls to $45, a **10% fall**. Total value rose 12.5% only because there were more orders.
> 3. **Up 2 percentage points**, or **up 50 percent** ($2 \div 4$).
> 4. Returns were $0.04 \times 12{,}000 = 480$ and $0.06 \times 15{,}000 = 900$. The change is $420 \div 480 = $ **87.5%**. It exceeds 50% because both the share and the order count rose: $1.50 \times 1.25 = 1.875$.
> 5. Year 3 is $15{,}000 \times 0.80 = 12{,}000$. Then $3{,}000 \div 12{,}000 = $ **25%**. The recovery is larger than the fall in percentage terms because its base is smaller.

> [!question] Transfer: the owner's thin slice  
> A business has assets of $500,000 and liabilities (amounts owed) of $400,000. The owner's equity is the leftover, $100,000. The assets then lose 10% of their value, and the amount owed stays the same.
>
> 1. By what percentage does equity change?
> 2. What percentage rise in assets would restore the starting position?
> 3. Why are the percentage changes in assets and equity so different?

> [!check]- Answer & Why
>
> 1. Assets become $450,000, so equity is $50,000. Equity **falls 50%**.
> 2. Assets must regain $50,000 on a base of $450,000, which is about **11.1%**. Equity would need to rise **100%**.
> 3. The same $50,000 is divided by different bases. It is 10% of assets but 50% of equity. The amount owed did not shrink, so the owner's leftover absorbed the whole loss. A small change in a large number can be a large change in a small leftover.

### Retention Anchors

**Decision triggers**

- You see a percent: ask **"of what?"**
- You see growth: ask **"from what, over which period?"**
- You see a rising total: ask **"what happened per unit?"**
- You need the earlier value: **divide** by $(1 + g)$.
- You compare two percentages: decide between **points** (subtract) and **percent** (subtract, then divide by the old one).

**Invariants**

- $\text{new} = \text{old} \times (1 + g)$
- Changes over successive periods **multiply**.
- After a fall of $f$ (a decimal below 1), restoring the start takes a rise of $f \div (1 - f)$.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Down 50%, then up 50%, so we're even." | You are at 75% of the start. |
| "The share rose from 16% to 20%, so it rose 4%." | It rose 4 points, or 25 percent. |
| "Up 25% to 2,500, so it was 1,875." | It was $2{,}500 \div 1.25 = 2{,}000$. |
| "Customers are up 40%, so each sale is doing well." | Check the per-unit amounts and the shares. |
