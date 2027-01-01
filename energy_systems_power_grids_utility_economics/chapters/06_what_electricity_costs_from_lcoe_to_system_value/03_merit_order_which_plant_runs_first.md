## Merit Order: Which Plant Runs First

### Advance Organizer

A small grid needs **750 MW** right now. Four plants could supply it, with 1,100 MW between them, so some capacity will sit idle. This unit answers three questions: **who runs, what is each megawatt-hour (MWh) worth, and what does each plant have left over to pay for itself?**

| Plant | Size (MW) | Running cost ($ per MWh) |
| --- | --- | --- |
| A: Wind (as much as today's wind allows) | 200 | 0 |
| B: Coal | 400 | 30 |
| C: Gas | 300 | 50 |
| D: Oil | 200 | 140 |

All money is in US dollars, and all numbers are invented for teaching. **Running cost** means fuel and variable cost per MWh: the money spent only because the plant produces.

Three refreshers:

- **Costs, Choices and Incentives:** marginal cost is the extra cost of one more unit, and it is what matters when deciding whether to make that unit.
- **Who Does What:** generators own plants, and the system operator keeps supply matched to load and directs output.
- **Anatomy of a Plant's Budget:** a plant pays capital cost, fixed yearly operating cost, and fuel and variable cost.

Where this fits: levelized cost of electricity (LCOE) spreads *all* of one plant's costs over its output. This unit asks a different question: once plants already exist, which ones should produce?

> [!question] Entry Prediction  
> The grid needs 750 MW for one hour. Every running plant is paid the **same price** per MWh (a *uniform price*). How much does the wind farm get per MWh?
>
> (a) $0, its own running cost  
> (b) About $26, the average cost of the power produced  
> (c) $50  
> (d) $140

> [!check]- Answer & Why  
> **(c) $50.** The cheapest plants are used first. Wind gives 200 MW and coal 400 MW, so gas must supply the last 150 MW. Gas is the last plant needed, so its running cost sets the price for everyone, including wind. The sections below show why.

### Intuition to Formalism (Concreteness Fading)

#### Where running cost comes from

A plant's **heat rate** is the fuel energy it burns per MWh of electricity. Multiply by the fuel price, then add other variable costs.

| Plant | Heat rate × fuel price | + other variable | = running cost |
| --- | --- | --- | --- |
| Coal | 10 GJ/MWh × $2.50/GJ = $25 | $5 | **$30/MWh** |
| Gas | 7 GJ/MWh × $6/GJ = $42 | $8 | **$50/MWh** |
| Oil | 10 GJ/MWh × $13/GJ = $130 | $10 | **$140/MWh** |

The GJ units cancel, leaving dollars per MWh.

#### The picture: a staircase of plants

Line the plants up from cheapest to most expensive. Each becomes a step: **width** is its size, **height** is its running cost. This is the **marginal-cost dispatch stack**, also called the **merit order**. *Dispatch* means telling a plant how much to produce.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 385" role="img" aria-label="Merit order stack at 750 MW (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Merit order stack at 750 MW (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="385" fill="`#ffffff`" />  
<rect x="70" y="220" width="100" height="100" fill="`#b7e4c7`" />  
<rect x="170" y="220" width="200" height="40" fill="`#b7e4c7`" />  
<rect x="170" y="260" width="200" height="60" fill="`#c9ccd1`" stroke="`#444444`" />  
<rect x="370" y="220" width="75" height="100" fill="`#c9ccd1`" stroke="`#444444`" />  
<rect x="445" y="220" width="75" height="100" fill="none" stroke="`#888888`" stroke-dasharray="4 3" />  
<rect x="520" y="40" width="100" height="280" fill="none" stroke="`#888888`" stroke-dasharray="4 3" />  
<line x1="70" y1="320" x2="170" y2="320" stroke="`#222222`" stroke-width="5" />  
<line x1="70" y1="220" x2="445" y2="220" stroke="`#b00020`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="445" y1="30" x2="445" y2="320" stroke="`#1d4ed8`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="70" y1="30" x2="70" y2="320" stroke="`#222222`" />  
<line x1="70" y1="320" x2="625" y2="320" stroke="`#222222`" />  
<g fill="`#222222`">  
<text x="445" y="22" text-anchor="middle" fill="`#1d4ed8`">Demand 750 MW</text>  
<text x="80" y="212" fill="`#b00020`">Price $50, set by gas</text>  
<text x="120" y="272" text-anchor="middle">keeps $10,000</text>  
<text x="270" y="245" text-anchor="middle">keeps $8,000</text>  
<text x="270" y="295" text-anchor="middle">fuel etc.</text>  
<text x="408" y="270" text-anchor="middle">keeps $0</text>  
<text x="570" y="180" text-anchor="middle">idle</text>  
<text x="62" y="324" text-anchor="end">0</text>  
<text x="62" y="264" text-anchor="end">30</text>  
<text x="62" y="224" text-anchor="end">50</text>  
<text x="62" y="44" text-anchor="end">140</text>  
<text x="70" y="336" text-anchor="middle">0</text>  
<text x="170" y="336" text-anchor="middle">200</text>  
<text x="370" y="336" text-anchor="middle">600</text>  
<text x="520" y="336" text-anchor="middle">900</text>  
<text x="620" y="336" text-anchor="middle">1,100</text>  
<text x="120" y="355" text-anchor="middle">Wind</text>  
<text x="270" y="355" text-anchor="middle">Coal</text>  
<text x="445" y="355" text-anchor="middle">Gas</text>  
<text x="570" y="355" text-anchor="middle">Oil</text>  
<text x="345" y="377" text-anchor="middle">Cumulative size (MW)</text>  
<text x="18" y="175" text-anchor="middle" transform="rotate(-90 18 175)">Running cost and price ($/MWh)</text>  
</g>  
</svg>

*Grey is running cost. Green is money left after running cost, for one hour. Dashed outlines are unused capacity.*

#### Worked Example: demand is 750 MW

**Step 1. Sort by running cost.** Wind, coal, gas, oil. *Why:* this meets demand with the least spending on fuel and other variable costs.

**Step 2. Fill demand from the cheapest end, keeping a running total.**

| Plant | Produces (MW) | Running total (MW) |
| --- | --- | --- |
| Wind | 200 | 200 |
| Coal | 400 | 600 |
| Gas | **150** of 300 | 750 |
| Oil | 0 | 750 |

**Step 3. Find the last plant needed.** Gas. It is the **price-setting marginal unit**: the plant that would supply one more MWh if demand rose slightly. *Why its cost sets the price:* one more MWh here costs $50 to make.

**Step 4. Pay every running plant that price.** Price = **$50/MWh**.

**Step 5. Subtract running cost.** What remains is the **margin above running cost**. Over one hour, 1 MW produces 1 MWh.

| Plant | (Price − running cost) × MWh | Margin |
| --- | --- | --- |
| Wind | (50 − 0) × 200 | $10,000 |
| Coal | (50 − 30) × 400 | $8,000 |
| Gas | (50 − 50) × 150 | $0 |
| Oil | did not run | $0 |

**Check:** buyers pay 750 × $50 = $37,500. Running costs are $0 + $12,000 + $7,500 = $19,500. The difference, $18,000, equals the total margin.

#### Faded Example: demand is 1,000 MW instead

> [!question] Complete the steps  
> The order is the same. Wind gives 200, coal 400, gas 300.
>
> 1. Which plant is now marginal, and how much does it produce?
> 2. What is the price?
> 3. What margin does the **gas** plant keep in one hour?

> [!check]- Answer & Why
>
> 1. **Oil, 100 MW.** The first three plants total 900 MW, leaving 100 MW.
> 2. **$140/MWh.** One more MWh would now come from oil.
> 3. **(140 − 50) × 300 = $27,000.** Gas kept nothing when it was marginal. It earns a margin once a costlier plant sets the price.

#### The abstract rule

1. Sort available plants by running cost $c$, lowest first.
2. Add their sizes until the total reaches demand.
3. The price $p$ is the running cost of the last plant used.
4. Each running plant producing $q$ MW for $t$ hours keeps:

$$
\text{margin} = (p - c)\times q \times t
$$

### First-Principles Mechanism & Misconceptions

#### Why would an owner offer power at running cost?

Each owner tells the operator the lowest price it will accept: its **offer**. Under a uniform price, your offer mostly decides *whether you run*, while someone else's offer usually decides *what you are paid*. Suppose your running cost is $30:

- **Offer $45.** If the price turns out to be $40, you sit idle and give up $10 per MWh of margin.
- **Offer $20.** If the price turns out to be $25, you run and lose $5 per MWh.
- **Offer $30.** You run exactly when running pays.

This is the incentive behind the stack. The argument assumes no owner can move the price. A plant near the margin, or an owner of many plants, may gain by offering above cost. This unit sets that case aside.

#### What the margin is for

Margin is **not profit**. It must first cover fixed yearly operating cost, and what remains goes toward capital.

Take the coal plant and assume, artificially, that the 750 MW situation repeats for 6,000 hours a year.

| Coal plant, per year | Amount |
| --- | --- |
| Margin: $8,000 × 6,000 h | $48 million |
| Fixed yearly operating cost | −$20 million |
| Left toward capital | $28 million |
| Annualized capital cost | $40 million |
| **Shortfall** | **$12 million** |

The plant gains money every hour it runs, yet does not repay its investment. It should still run today, because the capital is already spent. Closing it would lose the $48 million margin to save only $20 million of fixed cost.

```mermaid
flowchart LR
    A[Running cost of each plant] --> B[Stack, cheapest first]
    D[Demand] --> E[Last plant needed]
    B --> E
    E --> F[One price for all running plants]
    F --> G[Price minus own running cost, times MWh]
    G --> H[Pay fixed yearly cost]
    H --> I[Remainder goes toward capital]
```

#### Misconception 1: "Each plant is paid only its own cost"

> [!question] Predict  
> If that were true under the uniform-price rule, what would the 750 MW hour leave the coal plant to put toward its $60 million of yearly fixed and capital costs?

> [!check]- Answer & Why  
> **Nothing.** Paying $30 for power that costs $30 to make leaves zero margin.
>
> **Refute:** under a uniform price, coal receives $50, not $30.
>
> **Repair:** your *own* cost decides your place in line. The *marginal* plant's cost decides the price. Some auctions do pay each seller its own offer, but then sellers have a reason to offer above running cost, so you cannot assume the total bill would fall.

#### Misconception 2: "The average plant sets the price"

> [!question] Predict  
> The power produced at 750 MW costs $19,500 ÷ 750 = $26/MWh on average. What happens if the price is set there?

> [!check]- Answer & Why  
> **Coal ($30) and gas ($50) would lose money on every MWh**, so they would not choose to run. Only 200 MW of wind would remain against 750 MW of demand.
>
> **Repair:** the price must be high enough to keep the *last needed* plant willing to run. That is a question about the margin of the stack, not its middle.

#### Misconception 3: "The plant with the lowest LCOE runs first"

Compare two plants. A wind farm has an LCOE of $60 and a running cost of $0. A coal plant has an LCOE of $55 and a running cost of $45. **Wind runs first**, despite the higher LCOE, because its capital is spent whether it produces or not.

LCOE helps compare what it costs to build and run one plant. By itself, it does not say when that plant runs, what price it receives, or what else the grid needs around it.

#### Where the simple rule stops

- **Physical limits.** Minimum stable output, ramp rates, transmission limits, local generation requirements and reserve needs can force a costlier plant to run while a cheaper one is held back.
- **Speed.** The stack plans output. The first seconds after a plant trips are handled by frequency response.
- **Storage.** You cannot treat electricity like a fuel pile. A battery can offer power only within its power rating and state of charge, and it loses energy in the round trip.
- **Edges.** If demand lands exactly where one step ends, this rule does not pick a single price. Market rules must.
- **Shortage.** If demand exceeds all available capacity, there is no marginal plant to supply more, and load may have to be shed.

### Contrasting Cases

| Case | What changes | Order | Marginal plant and price | What to notice |
| --- | --- | --- | --- | --- |
| **Base**, 750 MW | Nothing | Wind, coal, gas, oil | Gas, $50 | Gas keeps $0 |
| **Cheap gas**, 750 MW | Gas fuel falls to $2/GJ, so gas costs $22 | Wind, **gas, coal**, oil | Coal (250 MW), $30 | The order follows cost, not fuel type |
| **Gas trips**, 750 MW | The 300 MW gas plant is gone | Wind, coal, oil | Oil (150 MW), $140 | Buyers' bill goes from $37,500 to $105,000 for the hour |
| **Sunny, light demand**, 450 MW | Add 300 MW solar at $0, coal switched off | Wind and solar first | Wind or solar, $0 | 500 MW is available, so 50 MW is curtailed |

The last case assumes coal can switch off. If it had to stay at a minimum output, more wind or solar would have to be curtailed.

The bill comparisons assume all power is bought at this one price, with no separate contracts.

#### Non-example: an average rate in a rate case

A regulated utility files a **rate case** asking for $300 million a year, and expects to sell 3 million MWh. The average rate is $300 million ÷ 3 million MWh = **$100/MWh**.

|  | Uniform-price stack | Rate-case average |
| --- | --- | --- |
| Number comes from | Running cost of the last plant needed | Total approved revenue ÷ sales |
| Includes capital directly? | No | Yes |
| Question answered | What is one more MWh worth now? | What must customers pay to cover approved costs? |

Here an average really does set the customer's rate, but it is not a merit-order price. The utility or system operator can still use a stack to decide which plants run. Also, approval of a capital cost does not show that the money was spent efficiently. A higher approved cost can mean a higher bill.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how the price is found, and why a wind farm can receive $50 when its running cost is $0.

> [!check]- Answer & Why  
> Plants are used from lowest to highest running cost until demand is met. The last one needed sets one price for all running plants, because it shows the cost of one more MWh. Wind's low cost puts it first in line but does not limit what it is paid.

> [!question] 2. Discrimination  
> Start from the base case (750 MW). Taken one at a time, which changes move the price?
>
> (a) The wind farm's capital cost doubles.  
> (b) Coal's running cost rises from $30 to $40.  
> (c) Gas's running cost rises from $50 to $60.  
> (d) Demand rises from 750 to 850 MW.

> [!check]- Answer & Why  
> **Only (c).** Gas is marginal, so its running cost is the price.
>
> (a) Capital cost is not part of running cost. (b) Coal stays cheaper than gas, so only coal's margin shrinks. (d) Gas output rises to 250 MW, but gas is still the last plant needed.

> [!question] 3. Novel transfer  
> An island grid has demand of 210 MW:
>
| Plant | MW | Running cost ($/MWh) |
| --- | --- | --- |
| Diesel | 50 | 180 |
| Gas | 80 | 70 |
| Geothermal | 100 | 10 |
| Solar | 60 | 0 |
>
> A proposal says: "Geothermal gets $70 and costs only $10 to run, so building it pays off." Its fixed operating cost is $8 million a year and its annualized capital cost is $25 million. Assume these conditions hold 5,000 hours a year. Test the claim.

> [!check]- Answer & Why  
> **Stack:** solar 60, geothermal 100 (total 160), then gas 50 (total 210). Gas sets the price at **$70**.
>
> **Geothermal margin:** (70 − 10) × 100 = $6,000 per hour, or $30 million a year.
>
> **Need:** $8 million + $25 million = $33 million. **Shortfall: $3 million.**
>
> The claim fails under these assumptions. A positive hourly margin justifies *running* an existing plant, not necessarily *building* one. As a cross-check, total cost per MWh is $10 + $33 million ÷ 500,000 MWh = $76, which is above $70.

> [!question] 4. Spiral link: costs, choices and incentives  
> A coal owner says: "We spent heavily building this plant, so we should offer $45, not our $30 running cost." Gas sometimes sets the price at $40. What happens then, and what is the flaw?

> [!check]- Answer & Why  
> The coal plant is **left idle** at a $40 price and gives up $10 of margin on each MWh it could have sold. Money already spent does not change the cost of producing one more MWh. The plant needs margin to repay capital, but turning down profitable hours leaves it with less. The exception is an owner whose offer can move the price, which is a matter of market influence rather than past spending.

### Retention Anchors

**Primitives**

- **Merit order (dispatch stack):** available plants sorted by running cost.
- **Price-setting marginal unit:** the last plant needed to meet demand.
- **Margin above running cost:** (price − running cost) × MWh.

**Causal edges**

- Lower running cost → earlier place in line.
- Demand and the stack → marginal plant → one price.
- Price minus own running cost → margin → fixed operating cost first, then capital.
- Marginal plant's fuel price rises → price rises (while it stays marginal).
- Zero-running-cost supply added → costlier plants can be pushed out of use → price can fall.

**Refuted**

- ✗ "Each plant is paid its own cost." Under a uniform price, all running plants get the marginal price.
- ✗ "The average plant sets the price." The last needed plant does.
- ✗ "Lowest LCOE runs first." Running cost decides the order.
- ✗ "A positive margin means the investment is repaid." Compare yearly margin with fixed plus capital costs.
