## Operating Leverage

### Advance Organizer

You can already split costs into **variable** (rise with each unit sold) and **fixed** (stay put within a volume range). **Contribution margin** is sales minus variable costs, and **break-even** is the sales level where contribution only just covers fixed costs. You can also estimate these from two periods of published statements.

This unit answers the next question: **if sales move by some percentage, how far will profit move?** That explains the earlier puzzle of sales down 10% and profit down 60%. It also gives you a test for reported profit that "should not" look as good as it does. The next unit applies this to different kinds of business.

Throughout, amounts are in thousands of dollars unless marked per unit, taxes are ignored, and "profit" means **operating profit**.

> [!question] Entry Prediction  
> Two companies each have sales of $1,000 and operating profit of $100 today.
>
> - **Kestrel Software** has variable costs of 20% of sales and fixed costs of $700.
> - **Harbor Goods**, a shop, has variable costs of 70% of sales and fixed costs of $200.
>
> Each sells 10% more units at the same prices. By what percentage does each profit rise? What if each sells 10% fewer?

> [!check]- Answer & Why  
> Kestrel's profit moves **80%** up or down. Harbor's moves **30%**. Equal profit today does not mean equal sensitivity, because the two profits are built from different amounts of contribution and fixed cost. If you answered 10% for both, you assumed profit moves in proportion to sales. The worked example below shows why it does not.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what one sale does

| Per unit | Kestrel (one software licence) | Harbor (one kitchen item) |
| --- | --- | --- |
| Price | $100 | $20 |
| Variable cost | $20 (server use, support) | $14 (wholesale cost) |
| Contribution | $80 | $6 |
| Units sold | 10,000 | 50,000 |
| Fixed costs per period | $700,000 (developers, office) | $200,000 (rent, core staff) |

Each extra Kestrel sales dollar leaves 80 cents after variable cost. Each extra Harbor sales dollar leaves only 30 cents.

#### Worked example: rebuild the profit at each sales level

1. **Change sales.** More or fewer units are sold at the same price.
2. **Change variable costs by the same percentage.** Each unit carries its own cost.
3. **Subtract to get contribution.** It therefore moves by that same percentage.
4. **Subtract the unchanged fixed costs.** This is the step that breaks proportionality.
5. **Compare the new profit with the old profit of 100.**

| Kestrel | Sales −20% | Sales −10% | Today | Sales +10% |
| --- | --- | --- | --- | --- |
| Sales | 800 | 900 | 1,000 | 1,100 |
| Variable costs | 160 | 180 | 200 | 220 |
| Contribution | 640 | 720 | 800 | 880 |
| Fixed costs | 700 | 700 | 700 | 700 |
| **Operating profit** | **(60)** | **20** | **100** | **180** |
| Profit change | −160% | −80% | — | +80% |

| Harbor | Sales −20% | Sales −10% | Today | Sales +10% |
| --- | --- | --- | --- | --- |
| Sales | 800 | 900 | 1,000 | 1,100 |
| Variable costs | 560 | 630 | 700 | 770 |
| Contribution | 240 | 270 | 300 | 330 |
| Fixed costs | 200 | 200 | 200 | 200 |
| **Operating profit** | **40** | **70** | **100** | **130** |
| Profit change | −60% | −30% | — | +30% |

This magnifying effect of fixed operating costs is called **operating leverage**. A lever is a rigid bar that turns on a fixed point, and it can turn a small movement into a large one.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Two levers hinged on the left. Equal small hand movements produce a modest swing at the tip of the low fixed cost lever and a much larger swing, up and down, at the tip of the high fixed cost lever.](Attachments/ch05_it04_v1.jpg)
*Same sales push, different profit swing: a hinge closer to the hand magnifies both rises and falls.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

**How the picture maps:** the hand's **sales push** is the percentage change in sales. The tip's **profit swing** is the percentage change in profit. Higher fixed costs, with today's sales and profit held equal, act like a **hinge** closer to the hand.

**Where it breaks:** a real lever magnifies by the same amount wherever it sits. A company's magnification changes as soon as its sales level changes. A lever also has no break-even point where profit turns into loss.

#### Representational: the exact profit lines

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" role="img" aria-label="Operating profit against sales for Kestrel and Harbor">  
 <title>Profit versus sales for two firms (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="440" fill="`#ffffff`" />  
 <text x="320" y="22" font-size="14" text-anchor="middle" fill="`#111111`">Operating profit vs. sales, thousands (svg_diagram)</text>  
 <line x1="80" y1="40" x2="80" y2="350" stroke="`#555555`" />  
 <line x1="80" y1="209.1" x2="600" y2="209.1" stroke="`#555555`" />  
 <text x="72" y="100" font-size="11" text-anchor="end" fill="`#111111`">200</text>  
 <text x="72" y="157" font-size="11" text-anchor="end" fill="`#111111`">100</text>  
 <text x="72" y="213" font-size="11" text-anchor="end" fill="`#111111`">0</text>  
 <text x="72" y="326" font-size="11" text-anchor="end" fill="`#111111`">(200)</text>  
 <line x1="80" y1="333.1" x2="600" y2="62.5" stroke="`#1f5fbf`" stroke-width="3" />  
 <line x1="80" y1="220.4" x2="600" y2="118.9" stroke="`#b35900`" stroke-width="3" stroke-dasharray="8 5" />  
 <circle cx="426.7" cy="152.7" r="5" fill="`#111111`" />  
 <text x="420" y="138" font-size="12" text-anchor="end" fill="`#111111`">Today: sales 1,000, profit 100</text>  
 <text x="595" y="54" font-size="12" text-anchor="end" fill="`#1f5fbf`">Kestrel (steep)</text>  
 <text x="595" y="108" font-size="12" text-anchor="end" fill="`#b35900`">Harbor (flat, dashed)</text>  
 <circle cx="318.3" cy="209.1" r="4" fill="`#1f5fbf`" />  
 <circle cx="137.8" cy="209.1" r="4" fill="`#b35900`" />  
 <line x1="318.3" y1="209.1" x2="318.3" y2="385" stroke="`#1f5fbf`" stroke-dasharray="3 4" />  
 <line x1="137.8" y1="209.1" x2="137.8" y2="415" stroke="`#b35900`" stroke-dasharray="3 4" />  
 <line x1="426.7" y1="152.7" x2="426.7" y2="415" stroke="`#777777`" stroke-dasharray="3 4" />  
 <text x="80" y="364" font-size="11" text-anchor="middle" fill="`#111111`">600</text>  
 <text x="253" y="364" font-size="11" text-anchor="middle" fill="`#111111`">800</text>  
 <text x="427" y="364" font-size="11" text-anchor="middle" fill="`#111111`">1,000</text>  
 <text x="600" y="364" font-size="11" text-anchor="middle" fill="`#111111`">1,200</text>  
 <line x1="318.3" y1="385" x2="426.7" y2="385" stroke="`#1f5fbf`" stroke-width="3" />  
 <text x="434" y="389" font-size="11" fill="`#1f5fbf`">Kestrel room to fall: 125</text>  
 <line x1="137.8" y1="415" x2="426.7" y2="415" stroke="`#b35900`" stroke-width="3" />  
 <text x="434" y="419" font-size="11" fill="`#b35900`">Harbor room to fall: 333</text>  
</svg>

Kestrel's steeper line gains more to the right of today and loses more to the left. It also reaches zero sooner: at sales of 875, against about 667 for Harbor.

#### Abstract: the invariant rule

Let $S$ be sales, $m$ the contribution margin ratio, $F$ fixed costs, and $g$ the change in unit sales written as a decimal.

$$
\text{Old profit: } P = mS - F
$$

$$
\text{New profit: } P_{new} = mS(1+g) - F
$$

Subtract the old from the new. $F$ cancels, leaving a money change of $mSg$. Divide by the old profit:

$$
\frac{\Delta P}{P} = g \times \frac{mS}{P}
$$

The multiplier is the **degree of operating leverage (DOL)**:

$$
\text{DOL} = \frac{\text{Contribution}}{\text{Operating profit}}
$$

So **% change in profit = DOL × % change in sales**. Kestrel's DOL is $800/100 = 8$, and Harbor's is $300/100 = 3$.

#### The second gauge: room before loss

**Margin of safety** is how far sales can fall from today before operating profit reaches zero. It is usually stated as a share of today's sales:

$$
\text{Margin of safety} = \frac{S - S_{\text{break-even}}}{S}
$$

Since $S_{\text{break-even}} = F/m$, this becomes $(mS - F)/mS$, which is profit over contribution. When profit is positive:

$$
\text{Margin of safety} = \frac{1}{\text{DOL}}
$$

Kestrel's margin is $1/8 = 12.5\%$. Harbor's is $1/3 = 33.3\%$.

#### Faded example: start from published figures

A company publishes these two years. Assume only unit volume changed; prices, unit costs and fixed costs held steady.

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Sales | 2,000 | 2,200 |
| Total operating costs | 1,800 | 1,880 |
| Operating profit | 200 | 320 |

- **Step 1, done for you.** Costs rose 80 while sales rose 200. Only variable costs moved, so they are 40% of sales and $m = 0.60$.
- **Step 2, done for you.** Year 1 fixed costs are $1{,}800 - 0.40 \times 2{,}000 = 1{,}000$.

> [!question] Your steps  
> For Year 1, find (3) DOL, (4) the margin of safety, and (5) the profit if sales had instead fallen 10%.

> [!check]- Answer & Why  
> 3. Contribution is $0.60 \times 2{,}000 = 1{,}200$, so DOL $= 1{,}200/200 = 6$.  
> 4. Margin of safety $= 1/6 \approx 16.7\%$. Break-even sales are about 1,667.  
> 5. Profit changes by $6 \times (-10\%) = -60\%$, giving **80**. Direct check: $0.60 \times 1{,}800 - 1{,}000 = 80$.
>
> This is "sales down 10%, profit down 60%". The fall does not require any new mistake by management. An unchanged fixed cost base is enough to produce it.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart LR
  A["Kestrel unit volume rises 10%"] --> B["Sales rise 10%"]
  A --> C["Variable costs rise 10%"]
  B --> D["Contribution rises 10%: 800 to 880"]
  C --> D
  D --> E["All of the extra 80 reaches profit"]
  F["Fixed costs stay at 700"] --> E
  E --> G["80 on a base of 100: profit up 80%"]
```

The whole mechanism is **an undiluted money change measured against a smaller base**. Contribution of 800 gains 80, which is 10%. Profit gains the same 80, but its base is only 100.

#### Misconception 1: "Profit grows in proportion to revenue"

- **Predict:** sales up 10% means profit up 10%.
- **Refute:** Kestrel's profit rose 80% and Harbor's 30%.
- **Repair:** under our assumptions, *contribution* moves in proportion to sales. *Profit* does so only when fixed costs are zero, where DOL equals 1.

#### Misconception 2: "High operating leverage is always an advantage"

- **Predict:** Kestrel is the better business because its profit grows faster.
- **Refute:** with sales down 20%, Kestrel loses 60 while Harbor still earns 40.
- **Repair:** leverage is a multiplier with no preferred direction. Judge it together with how likely sales are to fall and how much margin of safety exists.

#### Where the rule stops working

| Condition that changes | What goes wrong |
| --- | --- |
| **Sales level moves** | DOL must be recalculated. Kestrel's is 36 at sales of 900, 8 at 1,000 and about 4.9 at 1,100. |
| **A step cost is triggered** | If Kestrel grows 30% and must add a support team costing 100, profit is 240, not the predicted 340. |
| **Price changes instead of volume** | Variable costs do not rise with price. A 10% price rise takes *both* firms from 100 to 200, if unit sales hold. |
| **Profit is zero or negative** | DOL is undefined or misleading. Work with money amounts instead. |

Published statements do not label costs as fixed or variable. Cost of goods sold is a label for function, not behavior, so any DOL you calculate from outside is an **estimate**.

#### Profit swing is not cash swing

Suppose Harbor's receivables plus inventory, minus payables, stay at 25% of sales. When sales rise by 100, another 25 of cash gets tied up. Profit rises by 30, but operating cash flow rises only from 100 to 105, assuming no other changes. A 30% profit gain becomes a 5% cash gain.

#### Forensic red flag: the leverage that went missing

A year later, Kestrel's unit sales have fallen 10% from today's level. You expect profit of 20. It reports **70**, in statements prepared under GAAP. Kestrel's fixed 700 consists of 600 of cash costs and 100 of depreciation.

|  | Today | Expected after fall | Reported |
| --- | --- | --- | --- |
| Sales | 900 + 100 = 1,000 | 900 | 900 |
| Variable costs | 200 | 180 | 180 |
| Cash fixed costs | 600 | 600 | 600 |
| Depreciation | 100 | 100 | **50** |
| Operating profit | 100 | 20 | **70** |
| Depreciation added back | 100 | 100 | 50 |
| **Operating cash flow before working capital** | **200** | **120** | **120** |

The notes reveal that management lengthened the equipment's estimated useful life. Follow the three statements:

- **Income statement:** less depreciation raises profit by 50.
- **Balance sheet:** equipment carries a value 50 higher than it otherwise would, and retained earnings are 50 higher.
- **Cash-flow statement:** profit is 50 higher and the add-back is 50 lower, so cash is unchanged.

The belief that **following GAAP rules out earnings manipulation** fails here. Useful life is an estimate, so a change can be permitted and still make a weak year look much stronger. The gap does not prove bad intent: the equipment may really last longer. It tells you what to investigate and to remove the 50 when comparing years.

### Contrasting Cases

| Case | Sales | Contribution | Fixed | Profit | DOL | Margin of safety | What it teaches |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kestrel today | 1,000 | 800 | 700 | 100 | 8 | 12.5% | High fixed costs, close to break-even |
| Harbor today | 1,000 | 300 | 200 | 100 | 3 | 33% | Less magnification |
| Harbor with higher rent | 1,000 | 300 | 270 | 30 | 10 | 10% | Modest fixed costs can still give high DOL |
| Kestrel at triple volume | 3,000 | 2,400 | 700 | 1,700 | 1.4 | 71% | Large fixed costs can give low DOL |

DOL is not a permanent trait of an industry or a measure of fixed cost alone. It depends on **how large fixed costs are relative to contribution right now**.

**Non-example: growth with negative contribution.** A firm sells a unit for $10 that carries $12 of variable cost, with fixed costs of $100.

|  | Before | After doubling |
| --- | --- | --- |
| Units | 100 | 200 |
| Sales | $1,000 | $2,000 |
| Variable costs | $1,200 | $2,400 |
| Fixed costs | $100 | $100 |
| Operating profit | ($300) | ($500) |

Revenue doubles and the loss grows. No volume reaches break-even while each sale loses $2. High revenue growth does **not** by itself show that unit economics work: price or variable cost has to change.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using a formula, explain why profit can move by a larger percentage than sales.

> [!check]- Answer & Why  
> Variable costs move with units, so contribution moves in step with sales. Fixed costs do not move, so the entire money change in contribution reaches profit. Profit is smaller than contribution when fixed costs exist, so the same money change is a larger percentage of profit.

> [!question] 2. Discrimination  
> Firm P has contribution of 900 and profit of 450. Firm Q has contribution of 200 and profit of 20. Sales volume falls 10% at both. Which loses more money, and which loses a larger share of its profit?

> [!check]- Answer & Why  
> **P loses more money:** 90, against 20 for Q. **Q loses a larger share:** its DOL is 10, so its profit falls 100%, while P's DOL is 2 and its profit falls 20%. P also has the larger fixed costs (450 against 180), yet the lower DOL. Fixed cost size alone does not settle sensitivity.

> [!question] 3. Novel transfer  
> A cinema chain has sales of 800, variable costs of 480 and fixed costs of 240, including 60 of depreciation.
>
> (a) Find DOL, margin of safety and expected profit after a 15% fall in ticket and snack volume.
>
> (b) Volume does fall 15%, but reported profit is 62. Depreciation is still 60. You find that 30 of routine repairs was recorded as new equipment. Ignore any depreciation on it. What happened to profit and to the cash-flow statement?

> [!check]- Answer & Why  
> (a) Contribution is 320 and profit is 80, so **DOL = 4** and **margin of safety = 25%**. Profit should fall $4 \times 15\% = 60\%$, to **32**.
>
> (b) Recording the repairs as equipment (capital expenditure) removes 30 of expense, lifting profit from 32 to 62. On the cash-flow statement, the 30 payment moves from operating to investing. Operating cash flow looks 30 better, investing cash flow shows 30 more outflow, and total cash is unchanged. Routine repairs normally belong in expense, so this is a serious red flag. Rising operating cash flow would not clear the profit of suspicion.

> [!question] 4. Spiral link: percentage bases  
> Kestrel's sales volume falls 10% from today, then rises 10% from that lower level. Does profit return to 100?

> [!check]- Answer & Why  
> **No.** Sales go from 1,000 to 900, then to 990, not 1,000, because the second 10% applies to a smaller base. Profit goes from 100 to 20, then to **92**. At sales of 900, DOL is $720/20 = 36$, so the 10% recovery lifts profit by 360%. A very large percentage gain from a tiny base can still leave you below where you started.

### Retention Anchors

**Primitives**

- **Operating leverage:** fixed operating costs make profit move by a larger percentage than sales.
- **DOL** = contribution ÷ operating profit, measured at one sales level.
- **Margin of safety** = percentage sales can fall before break-even = 1 ÷ DOL, when profit is positive.

**Causal edges**

- Volume changes → contribution changes proportionally → fixed costs stay → the whole money change reaches profit.
- Closer to break-even → smaller profit base → higher DOL and less margin of safety.
- Reported profit far from the leverage prediction → check price, cost behavior, estimates and what was recorded as an asset.

**Refuted beliefs**

- Profit does not generally grow in proportion to revenue.
- High operating leverage magnifies losses as well as gains.
- Revenue growth cannot repair negative contribution by volume alone.
- A profit change is not the same as a cash change.
- GAAP compliance does not remove management judgment from profit.
