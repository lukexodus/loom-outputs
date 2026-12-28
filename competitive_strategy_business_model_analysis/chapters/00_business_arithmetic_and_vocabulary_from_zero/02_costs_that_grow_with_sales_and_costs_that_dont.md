## Costs That Grow With Sales and Costs That Don't

### Advance Organizer

**Goal.** By the end you can take a firm's price and costs, work out how many sales it needs to stop losing money, and say what one more sale does to its profit.

**What you already have.** From *One Stall, One Day*: revenue is price × number sold, profit is revenue minus costs, and profit margin is profit ÷ revenue. You can also solve an equation with one unknown.

**When to use this procedure.** Use it when someone says "we'll make money once we're bigger," when a firm cuts its price, or when two firms look equally healthy and you want to know whether they are.

**Two firms that look identical.** All firms and figures in this unit are invented unless marked as real.

- **BookIt** runs an appointment-booking app. It collects $20 per booking.
- **GlowBox** sells a $20 skincare box from its own website, with no shop in between.

| Last month | BookIt | GlowBox |
| --- | --- | --- |
| Sales | 1,000 | 1,000 |
| Revenue | $20,000 | $20,000 |
| Total costs | $16,000 | $16,000 |
| Profit | $4,000 | $4,000 |
| Profit margin | 20% | 20% |

Every measure from the last unit matches. Now look at how each firm spends its $16,000:

| Costs | BookIt | GlowBox |
| --- | --- | --- |
| Bills paid however many sales happen | $14,000 | $2,000 |
| Bills added by each sale | $2 per sale | $14 per sale |

> [!question] Entry Prediction  
> Next month each firm sells **500 more** (1,500 in total). Prices and costs stay as above.
>
> 1. How much does each firm's profit rise?
> 2. If instead each sells only 500 in total, which firm is in trouble?
>
> Write down your numbers before opening the answer.

> [!check]- Answer & Why
>
| Sales | BookIt profit | GlowBox profit |
| --- | --- | --- |
| 500 | 10,000 − 14,000 − 1,000 = **−$5,000** | 10,000 − 2,000 − 7,000 = **$1,000** |
| 1,000 | $4,000 | $4,000 |
| 1,500 | 30,000 − 14,000 − 3,000 = **$13,000** | 30,000 − 2,000 − 21,000 = **$7,000** |
>
> 1. BookIt gains $9,000 and GlowBox gains $3,000. Neither gains the $10,000 of extra revenue, because the extra sales bring extra bills. BookIt keeps $18 of each extra $20, while GlowBox keeps $6.
> 2. BookIt. Its large bill arrives whether or not customers do.
>
> Neither cost shape is simply better. BookIt wins when sales are high, and GlowBox holds up better when sales are low. A margin describes one level of sales: BookIt's is 20% at 1,000 sales and about 43% at 1,500.

### Conceptual Why + Worked Example

#### Four ideas

| Term | Plain meaning | Symbol |
| --- | --- | --- |
| **Fixed cost** | A cost that does not change when you sell one more, within a certain range of sales and period of time (rent, a salaried team) | $F$ |
| **Variable cost** | The extra cost each sale brings (materials, postage). Here it is stated per unit. | $v$ |
| **Contribution per unit** | Price minus variable cost: what one sale leaves over | $p - v$ |
| **Break-even quantity** | The number of sales at which profit is exactly zero | $Q^*$ |

**Why the method works.** Each sale brings in the price and immediately sends some of it back out as variable cost. What remains is the contribution. Contributions first pay off the fixed cost. Once it is fully paid, they become profit.

```mermaid
flowchart LR
  S["One more sale brings in 18"] --> V["Variable cost takes 12"]
  V --> C["Contribution left: 6"]
  C --> Q{"Fixed cost of 9,000 already covered?"}
  Q -- "Not yet" --> L["Loss shrinks by 6"]
  Q -- "Yes" --> P["Profit grows by 6"]
```

This gives one equation. With $Q$ as the number sold:

$$
\text{Profit} = (p - v) \times Q - F
$$

Setting profit to zero and solving for $Q$:

$$
(p - v) \times Q^* - F = 0 \quad\Rightarrow\quad Q^* = \frac{F}{p - v}
$$

#### Worked example: BrewPost

BrewPost sells coffee online at $18 a bag, one bag per order. Each order costs $6 for beans, $1 for the bag and box, $4 for shipping and $1 in card fees. Each month it pays $3,000 rent, $4,500 in salaries, $300 for website software and a preset $1,200 for ads.

**Step 1. Sort every cost.** Ask of each bill: *does it grow if one more bag sells?*  
*Why:* the two kinds behave differently, so they cannot be lumped together. Beans, packaging, shipping and card fees grow. Rent, salaries, software and the preset ad spend do not.

**Step 2. Add the variable costs per bag.**  
$v = 6 + 1 + 4 + 1 = \$12$

**Step 3. Add the fixed costs per month.**  
$F = 3{,}000 + 4{,}500 + 300 + 1{,}200 = \$9{,}000$

**Step 4. Find the contribution per unit.**  
$p - v = 18 - 12 = \$6$  
*Why:* only $6 of each $18 is available to pay the fixed bills.

**Step 5. Set profit to zero and solve.**  
$6Q^* - 9{,}000 = 0$, so $Q^* = 1{,}500$ bags a month.

**Step 6. Check by rebuilding profit the long way.**  
Revenue is $1{,}500 \times 18 = 27{,}000$. Variable costs are $1{,}500 \times 12 = 18{,}000$. Then $27{,}000 - 18{,}000 - 9{,}000 = 0$. ✓

**Step 7. Predict one more sale.** At 2,000 bags, profit is $6 \times 2{,}000 - 9{,}000 = \$3{,}000$. At 2,001 bags it is $3,006. The extra sale adds **$6, not $18**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" aria-label="(svg_diagram) BrewPost break-even: revenue and total cost lines cross at 1,500 bags" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) BrewPost break-even chart</title>  
<polygon points="80,340 80,280 368,160" fill="`#d9534f`" fill-opacity="0.18" />  
<polygon points="368,160 560,40 560,80" fill="`#2e8b57`" fill-opacity="0.22" />  
<path d="M80 30 V340 H570" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="80" y1="280" x2="560" y2="280" stroke="currentColor" stroke-width="1.5" stroke-dasharray="7 5" />  
<line x1="80" y1="340" x2="560" y2="40" stroke="`#2e8b57`" stroke-width="3" />  
<line x1="80" y1="280" x2="560" y2="80" stroke="`#d9534f`" stroke-width="3" />  
<line x1="368" y1="160" x2="368" y2="340" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="368" cy="160" r="5" />  
<g text-anchor="middle">  
<text x="80" y="358">0</text>  
<text x="176" y="358">500</text>  
<text x="272" y="358">1,000</text>  
<text x="368" y="358">1,500</text>  
<text x="464" y="358">2,000</text>  
<text x="560" y="358">2,500</text>  
<text x="320" y="385">Bags sold per month</text>  
</g>  
<g text-anchor="end">  
<text x="72" y="344">0</text>  
<text x="72" y="244">15,000</text>  
<text x="72" y="144">30,000</text>  
<text x="72" y="44">45,000</text>  
<text x="355" y="140">Break-even: 1,500 bags</text>  
<text x="465" y="80">Revenue = 18Q</text>  
<text x="555" y="272">Fixed cost = 9,000</text>  
</g>  
<text x="84" y="20">Dollars per month</text>  
<text x="430" y="170">Total cost = 9,000 + 12Q</text>  
<text x="150" y="267">loss</text>  
<text x="567" y="64">profit</text>  
</svg>

The vertical gap between the two lines is profit or loss. It changes by $6 for every bag.

### Faded Example

**QuickDrop** is a food-delivery app that connects diners, restaurants and couriers. Treat what QuickDrop keeps, $7 per order, as its price. Each order costs it $4.50 for the courier and $1.00 for card fees and support. Each month it pays $45,000 to engineers, $9,000 for offices and $6,000 for computer servers.

> [!question] Fill the missing steps
>
> 1. Sort the costs: *done for you.* Courier, card and support are variable. Engineers, offices and servers are fixed.
> 2. $v =$ ______
> 3. $F =$ ______
> 4. Contribution per order $=$ ______
> 5. $Q^* =$ ______
> 6. Profit at 50,000 orders $=$ ______
> 7. A manager offers $2 off every order, saying "volume will cover it." At 50,000 orders, profit is now ______

> [!check]- Answer & Why  
> 2. $v = 4.50 + 1.00 = \$5.50$. Both bills arrive with each order.  
> 3. $F = 45{,}000 + 9{,}000 + 6{,}000 = \$60{,}000$.  
> 4. $7.00 - 5.50 = \$1.50$. The app keeps $7 but only $1.50 is free to pay fixed bills.  
> 5. $Q^* = 60{,}000 \div 1.50 = 40{,}000$ orders a month.  
> 6. $1.50 \times 50{,}000 - 60{,}000 = \$15{,}000$.  
> 7. The price is now $5, so contribution is $5 - 5.50 = -\$0.50$. Profit is $-0.50 \times 50{,}000 - 60{,}000 = -\$85{,}000$. Each order now loses money before any fixed bill is counted, so more orders deepen the loss.

### Boundary Conditions & Failure Modes

#### 1. Contribution is zero or negative

If $p \le v$, **there is no break-even quantity**. The formula either divides by zero or returns a negative number of sales, which means nothing.

A real case is **MoviePass**. In 2017 it cut its US price to $9.95 a month for up to one film a day, while generally paying cinemas for each ticket used. A typical ticket cost about $9, so a member who went three times could bring in $9.95 and cost about $27 [Inference: illustrative arithmetic, not company accounts]. Here the "sale" is one member-month, and the ticket bills are its variable cost. The original service shut down in 2019.

#### 2. A fixed cost is fixed only up to a point

BrewPost's packing room can handle 2,500 bags a month. Going beyond that requires a second room and another worker, adding $6,000 a month.

| Bags | Fixed cost | Profit |
| --- | --- | --- |
| 2,000 | $9,000 | $3,000 |
| 2,500 | $9,000 | $6,000 |
| 2,501 | $15,000 | **$6** |
| 3,500 | $15,000 | $6,000 |

One extra bag wipes out $5,994 of profit. BrewPost must sell 1,000 bags beyond the old limit just to get back to where it was.

So "fixed" means *unchanged by the next sale within this range*. It does not mean unchanged however large the firm grows. Over longer periods, leases get renegotiated and teams grow or shrink.

#### 3. Price or variable cost changes along the way

A bulk discount on beans lowers $v$. A sale event lowers $p$. Calculate each range separately with its own numbers.

The result also says only how many sales are **needed**. It says nothing about whether that many buyers will show up.

#### 4. What this arithmetic does not prove

- **"We run tighter than anyone."** If BrewPost cuts $1 from $v$, contribution rises to $7 and break-even falls to 1,286 bags. That is a real gain. But a rival that buys the same packing machine may get the same $1. Running well is not, by itself, a strategy that protects profit.
- **"We got there first."** Reaching break-even first does not show that your buyers will stay.
- **"Our app has a huge crowd, and the crowd draws more people."** A crowd does not repair a negative contribution, and this arithmetic cannot show that rivals are unable to gather one too.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> CaseCraft sells phone cases online at $25. Each sale costs $7 for the case, $5 for shipping and $1 in card fees. Monthly bills that do not change with sales are $2,400 rent, $5,000 wages and $1,000 software.
>
> Find the break-even quantity, the profit at 900 cases, and the effect of the 901st sale.

> [!check]- Answer & Why  
> $v = 7 + 5 + 1 = 13$ and $F = 2{,}400 + 5{,}000 + 1{,}000 = 8{,}400$. Contribution is $25 - 13 = 12$.
>
> $Q^* = 8{,}400 \div 12 = 700$ cases.
>
> Profit at 900 is $12 \times 900 - 8{,}400 = \$2{,}400$.
>
> The 901st sale adds **$12**, not $25, because $13 leaves with it.

> [!question] Transfer: a pitch and an established firm  
> **A.** A snack-delivery start-up says: "We charge $10, each order costs us $11, and fixed costs are $5,000 a month. At 100,000 orders the fixed cost is spread so thin that we'll be profitable." Judge the claim.
>
> **B.** IronHall, a long-established gym, charges $30 a month per member. Each member adds $5 of monthly cost. Fixed costs are $50,000 for up to 4,000 members. Above that, a second floor raises them to $80,000. Should IronHall welcome member number 4,100 if growth stops there? How many members restore the profit it had at 4,000?

> [!check]- Answer & Why  
> **A.** The claim is false. Contribution is $10 - 11 = -1$. Profit at 100,000 orders is $-100{,}000 - 5{,}000 = -\$105{,}000$. Spreading the fixed cost shrinks it to 5 cents per order, but each order still costs $11 before that 5 cents. The price must rise above $11, or the variable cost must fall below $10, before volume can help.
>
> **B.** At 4,000 members, profit is $25 \times 4{,}000 - 50{,}000 = \$50{,}000$. At 4,100 it is $25 \times 4{,}100 - 80{,}000 = \$22{,}500$. Growth that stops at 4,100 **lowers** profit by $27,500, even though contribution is positive.
>
> To restore $50,000: $25Q - 80{,}000 = 50{,}000$, so $Q = 5{,}200$ members (assuming the second floor can hold them). The expansion makes sense only if IronHall can expect to pass that number.

### Retention Anchors

**Decision triggers**

- "We'll profit at scale" → find $p - v$ first.
- A price cut → recalculate contribution and break-even.
- A big growth target → ask where the next jump in fixed cost occurs.

**Invariants**

- $\text{Profit} = (p - v) \times Q - F$
- $Q^* = F \div (p - v)$, only when $p > v$. Round up to a whole sale.
- With price and costs unchanged, one more sale moves profit by $p - v$, both before and after break-even.

**Error traps**

| Trap | Correction |
| --- | --- |
| An extra sale adds its full price to profit | It adds price minus variable cost |
| Fixed costs never change | They hold only within a range and period |
| Enough volume fixes any loss | It cannot when contribution is zero or negative |
| Equal margins mean equal firms | Different cost shapes react differently to the same change in sales |

This unit took price as given. Next comes *What Buyers and Suppliers Would Accept*, which asks what limits a price.
