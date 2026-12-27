## Pricing or Capping the Harm

### Advance Organizer

**Where you are.** In *The Generator Next Door*, you saw that an **external cost** is harm that falls on people outside a decision, so the private cost of an activity sits below its social cost. This unit asks which policy closes that gap, and at what cost.

**Tools you will reuse.**

- From *One More Trip*: keep going while the benefit of the next step covers its cost.
- From *Elasticity*: elasticity compares the percent change in a quantity with the percent change in a price.

**The problem.** Two ice plants run smoky generators beside a neighborhood. Cutting smoke costs the plants money, while the benefit goes to the neighbors. Left alone, a competitive ice market gives neither plant a reason to cut. The city must decide **who cuts, and by how much**.

Economists call cutting pollution **abatement**.

> [!question] Entry Prediction  
> Each plant releases 10 tonnes of smoke a month. Plant A can cut smoke cheaply, while Plant B finds it expensive. The city wants 8 fewer tonnes in total.
>
> 1. Is it cheapest for each plant to cut 4?
> 2. If the city instead charges for every tonne released, without assigning any cuts, which plant cuts more?

> [!check]- Answer & Why
>
> 1. No, not when their costs differ. Moving a tonne of cutting from the expensive plant to the cheap one leaves total smoke unchanged and saves money.
> 2. Plant A. Each plant cuts a tonne when cutting costs less than paying the charge, and A has more tonnes that pass this test.

### Concrete-to-Abstract Model

#### Concrete: the cost of each next tonne

The **marginal abatement cost** is the extra cost of cutting one more tonne.

| Tonne cut | Plant A | Plant B |
| --- | --- | --- |
| 1st | $10 | $30 |
| 2nd | $20 | $60 |
| 3rd | $30 | $90 |
| 4th | $40 | $120 |
| 5th | $50 | $150 |
| 6th | $60 | $180 |
| 7th | $70 | $210 |
| 8th | $80 | $240 |

**Uniform rule (each cuts 4).** A spends $10 + 20 + 30 + 40 = $100. B spends $30 + 60 + 90 + 120 = $300. The total is **$400**.

**Cheapest 8 tonnes.** Pick the eight smallest entries from both columns together. That takes six from A ($210) and two from B ($90), for a total of **$300**.

This is **least-cost abatement**: reaching a given total cut with the smallest total cutting cost.

#### Representational: one price, two different answers

Suppose the city charges $60 for every tonne released. A plant cuts a tonne if cutting costs $60 or less, and otherwise pays the charge. A cuts 6 and B cuts 2.

The picture below is a smooth version of the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Plant A's flat cost line reaches the charge of 60 at 6 tonnes. Plant B's steep cost line reaches it at 2 tonnes. At 4 tonnes each, A's next-tonne cost is 40 and B's is 120.">  
 <title>One price, unequal cuts (svg_diagram)</title>  
 <line x1="70" y1="300" x2="600" y2="300" stroke="currentColor" stroke-width="1.5" />  
 <line x1="70" y1="300" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
 <line x1="70" y1="300" x2="590" y2="213.3" stroke="`#1c7ed6`" stroke-width="3" />  
 <line x1="70" y1="300" x2="590" y2="40" stroke="`#e8590c`" stroke-width="3" />  
 <line x1="70" y1="235" x2="590" y2="235" stroke="`#2f9e44`" stroke-width="2.5" />  
 <line x1="200" y1="235" x2="200" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
 <line x1="460" y1="235" x2="460" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
 <line x1="330" y1="170" x2="330" y2="300" stroke="currentColor" stroke-dasharray="7 5" opacity="0.6" />  
 <circle cx="200" cy="235" r="5" fill="`#e8590c`" />  
 <circle cx="460" cy="235" r="5" fill="`#1c7ed6`" />  
 <circle cx="330" cy="170" r="4" fill="`#e8590c`" />  
 <circle cx="330" cy="256.7" r="4" fill="`#1c7ed6`" />  
 <g font-family="sans-serif" font-size="13" fill="currentColor">  
 <text x="70" y="24">Cost of next tonne cut (dollars)</text>  
 <text x="495" y="72" text-anchor="end">Plant B (steep)</text>  
 <text x="590" y="203" text-anchor="end">Plant A (flat)</text>  
 <text x="76" y="228">Charge = 60</text>  
 <text x="322" y="160" text-anchor="end">Equal cuts: 4 each</text>  
 <text x="339" y="183">120</text>  
 <text x="339" y="274">40</text>  
 <text x="62" y="239" text-anchor="end">60</text>  
 <text x="62" y="174" text-anchor="end">120</text>  
 <text x="62" y="109" text-anchor="end">180</text>  
 <text x="62" y="44" text-anchor="end">240</text>  
 <text x="70" y="318" text-anchor="middle">0</text>  
 <text x="200" y="318" text-anchor="middle">2</text>  
 <text x="330" y="318" text-anchor="middle">4</text>  
 <text x="460" y="318" text-anchor="middle">6</text>  
 <text x="590" y="318" text-anchor="middle">8</text>  
 <text x="330" y="343" text-anchor="middle">Tonnes cut by one plant</text>  
 </g>  
</svg>

At 4 tonnes each, B's last tonne costs $120 while A's costs only $40. That gap is wasted money.

#### Two instruments that use a price

A **corrective per-unit charge** (also called a Pigouvian tax) is a fee on each unit of harm, set equal to the external cost of that unit. Here, assume each tonne does $60 of harm to neighbors. The $60 charge makes each plant face that harm in its own decision.

A **tradable permit cap** limits total pollution by issuing a fixed number of permits. Each permit allows one tonne, and plants may buy and sell them. Here the cap is 12 permits.

```mermaid
flowchart TD
    G["Goal: less smoke from two plants"]
    G --> U["Uniform rule: each cuts 4"]
    G --> C["Charge: 60 per tonne released"]
    G --> P["Cap: 12 tradable permits"]
    U --> U1["Regulator decides who cuts"]
    U1 --> U2["12 tonnes released, cutting cost 400"]
    C --> C1["Each plant cuts while cost is 60 or less"]
    C1 --> C2["A cuts 6, B cuts 2, cutting cost 300"]
    P --> P1["Permits trade while both sides gain"]
    P1 --> P2["A cuts 6, B cuts 2, cutting cost 300"]
```

#### Abstract: the invariant

Write the cost lines as $MC_A = 10q_A$ and $MC_B = 30q_B$, where $q$ is tonnes cut. To cut 8 at least cost:

$$
10q_A = 30q_B, \qquad q_A + q_B = 8
$$

$$
10q_A = 30(8 - q_A) \;\Rightarrow\; q_A = 6,\; q_B = 2,\; MC = 60
$$

> [!important] Invariant  
> At least cost, the last tonne cut costs the same at every plant that still has room to adjust either way. A common price produces this, because each plant compares its own cost with the same number.

**Elasticity check.** Raise the charge from $60 to $90, and A goes from 6 to 9 tonnes while B goes from 2 to 3. A adds more tonnes, but both rise by the same percentage (40% on the midpoint base, matching the 40% price rise). Both have an elasticity of 1. The flatter line means more **tonnes per dollar**, which is not the same as a larger **percent response**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trading the 12 permits

**Step 1: Set the start.** The city gives each plant 6 free permits. Each releases 10 tonnes without cutting, so each must first cut 4.  
*Why:* this is the same starting point as the uniform rule.

**Step 2: Look for a gain.** A can cut one extra tonne and sell the freed permit. B can buy it and cut one tonne less.  
*Why:* a trade happens when B's saving exceeds A's extra cost.

| Trade | A's extra cost | B's saving | Joint gain |
| --- | --- | --- | --- |
| 1st permit | $50 (5th tonne) | $120 (4th tonne) | $70 |
| 2nd permit | $60 (6th tonne) | $90 (3rd tonne) | $30 |
| 3rd permit | $70 (7th tonne) | $60 (2nd tonne) | −$10, no trade |

**Step 3: Find the price.** Any price from $60 to $70 supports exactly two trades. Take $65.  
*Why:* A will sell two permits but not a third, and B wants two but not a third.

**Step 4: Check both sides.**

| Plant | Cutting cost | Permit money | Net cost | Without trade |
| --- | --- | --- | --- | --- |
| A | $210 | receives $130 | $80 | $100 |
| B | $90 | pays $130 | $220 | $300 |

Both gain, so trade here is not "one side wins what the other loses." Smoke released is 4 + 8 = **12 tonnes**, exactly the cap.

**Step 5: Compare with the charge.** The cuts are identical, but the bills differ. Under the $60 charge, A also pays $240 on its remaining smoke and B pays $480. That $720 is a **transfer** to the city, not resources used up.

Cutting 8 tonnes avoids $480 of harm. Net of cutting costs, society gains $180 with a price instrument and $80 with the uniform rule.

#### Faded step: your turn

> [!question] A print shop and a dye shop  
> Each releases 12 units. The k-th unit cut costs $20k at shop C and $30k at shop D. So C's costs run 20, 40, 60, … and D's run 30, 60, 90, …
>
> The city wants 10 units cut.
>
> 1. **Given:** the uniform rule makes each cut 5, at a cost of $300 for C and $450 for D.
> 2. **You:** under a $120 charge, how much does each cut?
> 3. **You:** what is the total cutting cost, and the saving over the uniform rule?
> 4. **You:** with 7 permits each, who sells, how many, and in what price range?

> [!check]- Answer & Why
>
> - **Cuts:** C cuts 6 and D cuts 4, because those are the last units costing $120 or less.
> - **Cost:** C spends $420 and D spends $300, a total of $720. The uniform rule costs $750, so the saving is $30.
> - **Trade:** C sells 1 permit to D. C's extra cut costs $120, and D avoids a $150 cut.
> - **Price:** $120 to $140. Above $140, C would want to sell a second permit. Below $120, D would want to buy a second one, and C would not sell even the first.
> - **Why:** the plants' costs determine who cuts. The starting permits determine who has to buy from whom.

#### Misconception repair

> [!warning] "Making every firm cut equally is the cheapest route"  
> Equal cuts make the **quantities** match. Least cost needs the **marginal costs** to match. In the ice case, equal quantities cost $400 and equal marginal costs cost $300. The two coincide only if the cost conditions happen to make equal cuts equalize marginal costs, as with identical plants.

> [!warning] "Permit trading lets total pollution rise above the cap"  
> A buyer may release more, but only because the seller must release less. A went from 6 permits to 4, and B went from 6 to 8. The total stayed at 12.
>
> This depends on enforcement. If smoke is not measured, or cheating is not penalized, actual releases can exceed the permits held.

**Where the fixed total is not enough.** A cap controls *how much* is released, not *where*. If B sits beside a school and buys permits, local harm can rise while the total stays the same. Trading works best when a tonne does similar harm wherever it is released.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> The regulator does not know either plant's costs. Why can a single price still split the cutting at least cost?

> [!check]- Answer & Why  
> Each plant knows its own costs and cuts every tonne that is cheaper to cut than to pay for. Both compare with the **same price**, so their marginal costs line up. No cheaper reshuffling of cuts remains.
>
> Under a charge, the regulator still needs cost information to predict the **total** cut. Under a cap, the total is fixed, and trading reveals the price.

> [!question] 2. A new filter arrives  
> A new filter halves every entry in the ice-plant cost table. Each plant still starts with 10 tonnes of smoke. Predict cuts and price under (a) the unchanged $60 charge and (b) the unchanged 12-permit cap.

> [!check]- Answer & Why  
> The new cost lines are $5q_A$ and $15q_B$.
>
> **(a) Charge:** A cuts all 10 tonnes, since even its 10th costs only $50. B cuts 4. Releases fall to 6 tonnes, and the price stays at $60. A has hit a limit, so its marginal cost need not equal B's.
>
> **(b) Cap:** total cutting stays at 8, so $5q_A = 15(8 - q_A)$. A cuts 6, B cuts 2, releases stay at 12, and the permit price falls to about $30.
>
> **Why:** a charge holds the price steady and lets quantity respond. A cap holds quantity steady and lets price respond.

> [!question] 3. Charging the wrong thing  
> A city taxes each block of ice instead of each tonne of smoke. Would a plant install a smoke filter? When would total smoke barely fall?

> [!check]- Answer & Why  
> The tax gives no reason to install a filter, because a cleaner block pays the same tax as a dirty one. Smoke falls only if ice output falls. If ice buyers respond weakly to price (inelastic demand), output and smoke barely change, although the city still collects revenue.
>
> **Why:** an incentive changes the behavior it is attached to. Charge the harm to reward every way of reducing it.

### Retention Anchors

| Instrument | City fixes | Market decides | A cost surprise shows up in |
| --- | --- | --- | --- |
| Uniform rule | each plant's cut | no reallocation | total cutting cost |
| Per-unit charge | price of releasing | cuts and total releases | total releases |
| Tradable cap | total releases | permit price and who cuts | permit price |

**Core primitives**

- **Corrective per-unit charge:** a fee per unit of harm, equal to its external cost.
- **Tradable permit cap:** a fixed total, with permits that can be bought and sold.
- **Least-cost abatement:** matching marginal cutting costs across sources.

**Causal edges**

- Common price → each firm cuts while cost is at or below price → cheap cutters cut more.
- Differing marginal costs → gain from shifting cuts → permit trade.
- Lower cutting costs → more cutting under a charge, or a lower permit price under a binding cap.

**Boundary conditions**

- Releases must be measured and the rules enforced.
- Location must matter little, or trading may concentrate harm.
- A charge is "corrective" only if it matches the external cost. A cap can also be set too loose or too tight.
- A cap looser than what firms would release anyway does not bind.
- These examples hold ice output fixed. A charge or permit price can also raise ice prices and reduce output, a second-order effect that depends on elasticity.
