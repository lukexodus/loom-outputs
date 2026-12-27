## Sales Down 10%, Profit Down 60%: Fixed vs. Variable

### Advance Organizer

So far, financial statements have told you **what happened** in a period and where the cash went. This chapter asks **what would happen if the business sold more or less**.

The income statement is the period's scorecard: revenue, minus costs, leaves profit. It reports what each cost **was**, not how that cost would **respond** to different sales. To predict that, you sort costs by their behavior as **volume** (the number of units sold) changes.

> [!question] Entry Prediction  
> A coffee chain sells each cup for $5. Here is one month.
>
| Line | Amount |
| --- | --- |
| Revenue (120,000 cups) | $600,000 |
| Beans and milk | (144,000) |
| Cups, lids, napkins | (36,000) |
| Shop rent | (150,000) |
| Staff on scheduled shifts | (160,000) |
| Equipment depreciation | (40,000) |
| **Operating profit** | **$70,000** |
>
> Next month it sells 10% fewer cups at the same price, and the shift schedule is already set.
>
> 1. Which cost lines will shrink?
> 2. Will the average cost of one cup go down, stay the same, or go up?

> [!check]- Answer & Why
>
> 1. Only **beans and milk** and **cups, lids, napkins** shrink, because each cup not sold is a cup not made. The rent, the scheduled shifts, and the depreciation charge stay the same.
> 2. Average cost per cup **goes up**, from about $4.42 to $4.74. The costs that did not shrink are now shared among fewer cups.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: ask one question of every line

**"If we sold more or fewer cups this month, would this total change?"**

- **Variable cost:** the total moves in proportion to volume. Sell 10% fewer cups and you use 10% less milk.
- **Fixed cost:** the total does not move with volume, within a given period and range of sales. An empty shop still owes its rent.

#### Worked Example: predict next month

**Step 1. Sort the lines.**

| Variable | Per cup | Fixed | Per month |
| --- | --- | --- | --- |
| Beans and milk | $1.20 | Rent | $150,000 |
| Cups, lids, napkins | $0.30 | Scheduled staff | $160,000 |
|  |  | Depreciation | $40,000 |
| **Total** | **$1.50** | **Total** | **$350,000** |

*Why:* a recipe ties the first group to each cup. A lease, a shift schedule, and a depreciation schedule set the second group before any cup is sold.

**Step 2. Flex only what moves.** Volume falls to 108,000 cups.

- Revenue: $108{,}000 \times \$5 = \$540{,}000$
- Variable cost: $108{,}000 \times \$1.50 = \$162{,}000$
- Fixed cost: still $\$350{,}000$

**Step 3. Find profit.**

$$
\$540{,}000 - \$162{,}000 - \$350{,}000 = \$28{,}000
$$

**Step 4. Compare.** Profit fell from $70,000 to $28,000, a drop of $42,000, or **60\%**. Revenue fell by $60,000, but costs fell by only $18,000 to cushion it.

```mermaid
flowchart LR
    Q["Cups sold down 12,000"] --> R["Revenue down 60,000"]
    Q --> V["Variable cost down 18,000"]
    Q -. "no effect" .-> F["Fixed cost stays 350,000"]
    R -- "lowers profit" --> P["Operating profit down 42,000"]
    V -- "cushions the fall" --> P
```

#### Faded Example: your turn

> [!question] Fill the blanks for 126,000 cups
>
> - Revenue: $126{,}000 \times $5 =$ ____
> - Variable cost: ____
> - Fixed cost: ____
> - Operating profit: ____
> - Average total cost per cup: ____

> [!check]- Answer & Why
>
> - Revenue: $630,000
> - Variable cost: $126{,}000 \times \$1.50 = \$189{,}000$, since it follows cups
> - Fixed cost: $350,000, since this volume is still in the range the current setup can handle
> - Operating profit: $\$630{,}000 - \$189{,}000 - \$350{,}000 = \$91{,}000$
> - Average cost: $\$539{,}000 / 126{,}000 \approx \$4.28$
>
> Sales rose 5% and profit rose 30%. Fixed cost magnifies the change in both directions.

#### Representational: the same business at three volumes

| Cups sold | Variable total | Fixed total | Variable per cup | Fixed per cup | Total per cup |
| --- | --- | --- | --- | --- | --- |
| 90,000 | $135,000 | $350,000 | $1.50 | $3.89 | $5.39 |
| 108,000 | $162,000 | $350,000 | $1.50 | $3.24 | $4.74 |
| 120,000 | $180,000 | $350,000 | $1.50 | $2.92 | $4.42 |

Read down the columns. The **totals** and the **per-cup** figures behave in opposite ways. At 90,000 cups, a cup costs more than its $5 price.

#### Abstract: the invariant rule

Let $Q$ be units sold, $v$ the variable cost per unit, and $F$ the total fixed cost.

$$
\text{Total cost} = F + vQ \qquad\qquad \text{Average cost per unit} = v + \frac{F}{Q}
$$

This holds only while $v$ and $F$ stay put: same supplier prices, same lease, and a volume the current setup can serve.

#### Step cost: fixed, until it jumps

Suppose the current shift schedule can serve **up to 130,000 cups**. Beyond that, the chain must add a crew costing $30,000 a month, even for one extra cup.

A **step cost within a volume range** is flat inside each band of volume and jumps when you cross into the next one.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" width="100%" role="img" aria-label="Total cost against cups sold for variable, fixed, and step costs (svg_diagram)">  
 <title>Three cost behaviors: total cost against cups sold (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="1.5" fill="none">  
 <path d="M40 50 V190 H210" />  
 <path d="M280 50 V190 H450" />  
 <path d="M520 50 V190 H690" />  
 </g>  
 <g stroke="currentColor" stroke-width="3.5" fill="none">  
 <path d="M40 190 L200 70" />  
 <path d="M280 110 H440" />  
 <path d="M520 130 H610" />  
 <path d="M610 90 H685" />  
 <path d="M610 130 V90" stroke-dasharray="4 4" stroke-width="2" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
 <text x="125" y="28" font-weight="bold">Variable (svg_diagram)</text>  
 <text x="365" y="28" font-weight="bold">Fixed</text>  
 <text x="605" y="28" font-weight="bold">Step</text>  
 <text x="125" y="210">cups sold →</text>  
 <text x="365" y="210">cups sold →</text>  
 <text x="605" y="210">cups sold →</text>  
 <text x="125" y="235">per cup: constant</text>  
 <text x="365" y="235">per cup: falls</text>  
 <text x="605" y="235">per cup: falls, then jumps</text>  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="12">  
 <text x="44" y="48">total cost</text>  
 <text x="284" y="48">total cost</text>  
 <text x="524" y="48">total cost</text>  
 <text x="616" y="145">130,000</text>  
 </g>  
</svg>

> [!question] Does more volume always mean more profit?  
> Compare profit at 130,000 cups with profit at 132,000 cups.

> [!check]- Answer & Why
>
| Cups | Revenue | Variable | Fixed, including crews | Profit |
| --- | --- | --- | --- | --- |
| 130,000 | $650,000 | $195,000 | $350,000 | $105,000 |
| 132,000 | $660,000 | $198,000 | $380,000 | $82,000 |
>
> Selling 2,000 **more** cups **cuts** profit by $23,000, because those cups trigger a whole new crew. Revenue growth on its own does not show that the growth pays.

### First-Principles Mechanism & Misconceptions

**Why the two behaviors exist.** A variable cost is used up **by each unit**: no latte, no milk used. A fixed cost buys **capacity** (the ability to serve customers) for a stretch of time: the month's rent buys the space whether one person walks in or thousands do. A step cost is capacity bought in chunks, since you cannot schedule a sliver of a crew for one extra cup.

#### Misconception 1: "Fixed cost per cup stays constant"

> [!question] Predict  
> A manager says, "A cup costs us $4.42, so 108,000 cups will cost about $477,000." Is that right?

> [!check]- Answer & Why  
> **Refute:** actual cost is $\$162{,}000 + \$350{,}000 = \$512{,}000$. The manager is $35,000 too low.
>
> **Repair:** the $4.42 contains about $2.92 of fixed cost, which is true **only at 120,000 cups**. Losing 12,000 cups does not remove any rent. Forecast with **total** fixed cost plus per-unit variable cost, never with an average that has fixed cost baked in.

#### Misconception 2: "Fixed costs can never change"

> [!question] Predict  
> The lease renews and rent rises from $150,000 to $165,000. Has rent become a variable cost?

> [!check]- Answer & Why  
> **Refute:** no. Rent changed because a **contract** changed, not because cup sales did.
>
> **Repair:** "fixed" means **not driven by volume**, within a stated period and range. Fixed costs can rise, be renegotiated, or be removed by closing a shop. Over one month a lease is locked; over several years it is a choice.

#### Boundary: fixed does not mean paid in cash

Depreciation behaves as a fixed cost here, but no cash leaves for it this month; the cash left when the equipment was bought. So the $28,000 profit at 108,000 cups is **not** the month's cash generation.

#### Forensic flag: lowering cost per unit by making too much

Under both US GAAP and IFRS, the cost of **making** inventory includes a share of fixed production cost. That share waits on the balance sheet until the goods are sold.

The chain's roasting arm sells 4,000 bags at $10, all for cash. Variable cost is $4 a bag and fixed roasting cost is $12,000 a month. It starts with no inventory, and both output levels below are within normal capacity.

|  | Make 4,000 | Make 6,000 |
| --- | --- | --- |
| Cost per bag made | $4 + $3 = $7 | $4 + $2 = $6 |
| Revenue | $40,000 | $40,000 |
| Cost of goods sold (4,000 bags) | (28,000) | (24,000) |
| **Gross profit** | **$12,000** | **$16,000** |
| Ending inventory | $0 | $12,000 |
| Cash paid to roast | $28,000 | $36,000 |
| **Cash left from the month** | **$12,000** | **$4,000** |

Same sales, yet profit is $4,000 higher and cash is $8,000 lower. The $4,000 "gain" is fixed cost parked in unsold bags.

Following the accounting rules therefore does not guarantee that higher profit reflects better business. **Warning sign:** days inventory outstanding climbs while profit margins improve. It is a reason to investigate, not proof of manipulation, since stocking up before a busy season can be sound.

### Contrasting Cases

#### Case A vs. Case B: same scorecard, different behavior

The coffee chain and a snack wholesaler each report $600,000 revenue and $70,000 profit. Sales volume then falls 10% at unchanged prices.

|  | Coffee chain | Snack wholesaler |
| --- | --- | --- |
| Variable cost before | $180,000 | $500,000 |
| Fixed cost | $350,000 | $30,000 |
| Profit before | $70,000 | $70,000 |
| Revenue after | $540,000 | $540,000 |
| Variable cost after | $162,000 | $450,000 |
| **Profit after** | **$28,000** | **$60,000** |
| **Profit change** | **−60%** | **about −14%** |

The wholesaler's costs shrink along with its sales. The coffee chain's mostly stay. Identical revenue and profit hid this difference.

#### Across industries

| Cost | Behavior | Why |
| --- | --- | --- |
| Coffee: milk | Variable | Used up cup by cup |
| Software subscription firm: cloud fees billed per active user | Variable | Each added user adds a charge |
| Software firm: salaries of the core engineering team | Fixed | Same team whether users rise or fall a little |
| Software firm: one support agent per 2,000 users | Step | Added in chunks |
| Retail: commission paid per item sold | Variable | No sale, no commission |

#### Non-example: it changed, but it is not variable

The shop's heating bill is $4,000 in July and $9,000 in January. The total moved a lot, but **weather** moved it, not cups sold. A cost that differs between months is not automatically variable. Ask what **caused** the change.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without numbers, explain why average cost per unit rises when volume falls, even though no price or contract changed.

> [!check]- Answer & Why  
> Total fixed cost stays the same while the number of units sharing it shrinks, so each unit carries a larger share. Variable cost per unit is unchanged. The whole rise comes from $F/Q$.

> [!question] 2. Discrimination  
> A bakery sells loaves. Classify each cost by how it responds to loaves sold in a month:  
> (a) flour; (b) an insurance premium that rose 8% at renewal; (c) one supervisor for every 5,000 loaves or part of that; (d) a paper bag for each loaf.

> [!check]- Answer & Why  
> (a) **Variable:** each loaf uses flour.  
> (b) **Fixed:** the renewal changed it, not the number of loaves.  
> (c) **Step:** flat within each 5,000-loaf band, then it jumps.  
> (d) **Variable:** one more loaf means one more bag.

> [!question] 3. Novel transfer  
> A gym has 2,000 members paying $50 a month. Variable cost is $8 per member. Fixed cost is $70,000 and covers up to 2,200 members. Above that, another $12,000 is needed.  
> (a) Find profit at 2,000 and at 1,800 members.  
> (b) The owner says, "Growing to 2,300 members is 15% more revenue, so it is clearly worth it." Evaluate.

> [!check]- Answer & Why  
> (a) At 2,000: $\$100{,}000 - \$16{,}000 - \$70{,}000 = \$14{,}000$.  
> At 1,800: $\$90{,}000 - \$14{,}400 - \$70{,}000 = \$5{,}600$.  
> Members fell 10% and profit fell 60%, because $70,000 did not move.
>
> (b) At 2,300: $\$115{,}000 - \$18{,}400 - \$82{,}000 = \$14{,}600$. Revenue rises 15%, but profit rises only $600, about 4%, because the growth crosses a step. The revenue figure alone does not justify the plan.

> [!question] 4. Spiral link: the income statement  
> You receive one month's income statement for an unfamiliar company. It shows revenue, several cost lines, and operating profit. Why can't the totals alone tell you next month's profit if sales fall 10%? What else do you need?

> [!check]- Answer & Why  
> The statement records one period's results. It does not show which costs would move with volume. You need to know what **drives** each line (recipe, contract, schedule, or per-sale fee), the volume range over which fixed costs hold, and whether selling prices stay the same. Cutting every line by 10% would assume that every cost is variable.

### Retention Anchors

**Primitives**

- **Variable cost:** total moves with volume; per unit stays constant.
- **Fixed cost:** total stays constant within a period and range; per unit falls as volume rises.
- **Step cost:** flat within a band, jumps at its edge.

**Causal edges**

- Volume falls → revenue and variable cost fall, fixed cost stays → profit can fall by a much larger percentage than sales.
- More fixed cost in the mix → bigger profit swings for the same sales change.
- Volume crosses a step → cost jumps → profit can fall even as sales rise.
- Production exceeds sales → some fixed production cost waits in inventory → profit rises without matching cash.

**Refuted**

- ✗ "Fixed cost per unit is constant." The **total** is constant; the per-unit share changes.
- ✗ "Fixed costs never change." They can change, but volume within the range is not what changes them.
- ✗ "More revenue proves the economics work." Check what costs the growth brings with it.
