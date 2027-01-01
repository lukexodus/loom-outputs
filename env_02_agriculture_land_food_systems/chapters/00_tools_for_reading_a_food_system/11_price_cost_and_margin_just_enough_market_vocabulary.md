## Price, cost and margin: just enough market vocabulary

### Advance Organizer

This unit adds a money tool to your kit for reading a food system. Earlier tools track tonnes, water and other physical amounts. This one asks what a choice does to the **money** a farmer ends up with.

- **Refresher:** a *rate* is an amount per something, such as tonnes per hectare, and units cancel when you multiply rates correctly.
- **Problem solved:** given quantity, price and cost, work out whether a farmer gains from a choice.

> [!question] Entry Prediction  
> Ana grows maize (corn) on 1 hectare. She plans to use 6 bags of fertilizer and harvest 5.0 tonnes. With 8 bags she would harvest 5.1 tonnes. Each tonne sells for $200, and each bag costs $40.
>
> Should she add the 2 bags if her aim is more money? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The 2 extra bags bring 0.1 tonne more, worth $20, but they cost $80. Her harvest rises while she ends up $60 worse off. The rest of the unit builds the method behind this.

### Concrete-to-Abstract Model

All numbers here are made up for practice. Assume Ana sells her whole harvest.

#### Step 1: Price per unit

**Price per unit** is the money exchanged for *one unit* of something. It is a rate.

| Thing | Price per unit | Who pays |
| --- | --- | --- |
| Maize | $200 per tonne | A buyer pays Ana |
| Fertilizer | $40 per bag | Ana pays |
| Water | $0.05 per cubic metre (m³) | Ana pays |
| Farm work | $10 per day of work | Ana pays |

A price means little without its unit. "$40" could be per bag or per tonne.

#### Step 2: Revenue and cost

**Revenue** is the money coming in from what is sold. **Cost** is the money paid out to produce it.

With 4 bags of fertilizer, Ana harvests 4.5 tonnes:

$$
\text{Revenue} = 4.5 \text{ tonnes} \times \frac{\$200}{\text{tonne}} = \$900
$$

The tonnes cancel, leaving money.

Her water is a depth of 300 mm (0.3 m) over 1 hectare (10,000 m²), so the volume is 0.3 × 10,000 = 3,000 m³.

| Cost item | Quantity × price | Money |
| --- | --- | --- |
| Seed | one season's seed | $100 |
| Water | 3,000 m³ × $0.05 | $150 |
| Work | 25 days × $10 | $250 |
| Fertilizer | 4 bags × $40 | $160 |
| **Total cost** |  | **$660** |

#### Step 3: Margin

**Margin** is revenue minus cost. For Ana: $900 − $660 = **$240**.

A positive margin is what people usually call a *profit*. A negative margin is a *loss*.

#### The structure

```mermaid
flowchart LR
  I["Amounts used: bags, water, work days"] -->|"changes harvest"| Q["Harvest sold (tonnes)"]
  Q --> R["Revenue (money in)"]
  P["Selling price per tonne"] --> R
  I --> C["Cost (money out)"]
  IP["Price of each bag, m³, work day"] --> C
  R -->|"adds to"| M["Margin"]
  C -->|"subtracts from"| M
```

Notice that fertilizer reaches the margin by **two paths**. It can raise revenue through a bigger harvest, and it always raises cost when each bag has a price.

**The invariant** (the rule that holds in every case):

$$
\text{Margin} = (\text{quantity sold} \times \text{price per unit}) - \text{total cost}
$$

All parts must cover the same field and the same season.

### Worked → Faded Practice + Misconception Repair

#### Worked example: should Ana go from 4 bags to 6?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Set the baseline | 4 bags, 4.5 t | A gain is always a gain *compared with something*. |
| 2. Hold other things fixed | Same price, seed, water and work | Then the difference comes from fertilizer alone. |
| 3. Extra harvest | 5.0 − 4.5 = 0.5 t | Only the *added* tonnes bring added money. |
| 4. Extra revenue | 0.5 × $200 = $100 | Convert tonnes into money. |
| 5. Extra cost | 2 × $40 = $80 | The added bags must be paid for. |
| 6. Change in margin | $100 − $80 = **+$20** | Positive, so she gains. |

**Check by the long route:** revenue is $1,000 and cost is $740, so the margin is $260. That is $20 above $240. ✓

#### The whole picture

| Bags | Harvest (t) | Extra tonnes from last step | Revenue | Cost | Margin |
| --- | --- | --- | --- | --- | --- |
| 0 | 2.0 | n/a | $400 | $500 | −$100 |
| 2 | 3.5 | 1.5 | $700 | $580 | $120 |
| 4 | 4.5 | 1.0 | $900 | $660 | $240 |
| **6** | 5.0 | 0.5 | $1,000 | $740 | **$260** |
| 8 | **5.1** | 0.1 | $1,020 | $820 | $200 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img">  
<title>Revenue and cost for five fertilizer plans (svg_diagram)</title>  
<rect x="70" y="20" width="14" height="14" fill="`#3b82a0`" />  
<text x="90" y="32" font-size="13" fill="currentColor">Revenue</text>  
<rect x="170" y="20" width="14" height="14" fill="`#d08a3e`" />  
<text x="190" y="32" font-size="13" fill="currentColor">Cost</text>  
<text x="260" y="32" font-size="13" fill="currentColor">Dashed box = largest margin (svg_diagram)</text>  
<line x1="30" y1="270" x2="620" y2="270" stroke="currentColor" />  
<rect x="54" y="190" width="34" height="80" fill="`#3b82a0`" />  
<rect x="92" y="170" width="34" height="100" fill="`#d08a3e`" />  
<rect x="174" y="130" width="34" height="140" fill="`#3b82a0`" />  
<rect x="212" y="154" width="34" height="116" fill="`#d08a3e`" />  
<rect x="294" y="90" width="34" height="180" fill="`#3b82a0`" />  
<rect x="332" y="138" width="34" height="132" fill="`#d08a3e`" />  
<rect x="414" y="70" width="34" height="200" fill="`#3b82a0`" />  
<rect x="452" y="122" width="34" height="148" fill="`#d08a3e`" />  
<rect x="534" y="66" width="34" height="204" fill="`#3b82a0`" />  
<rect x="572" y="106" width="34" height="164" fill="`#d08a3e`" />  
<rect x="400" y="54" width="100" height="276" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="90" y="288">0 bags, 2.0 t</text>  
<text x="210" y="288">2 bags, 3.5 t</text>  
<text x="330" y="288">4 bags, 4.5 t</text>  
<text x="450" y="288">6 bags, 5.0 t</text>  
<text x="570" y="288">8 bags, 5.1 t</text>  
<text x="90" y="314">margin −100</text>  
<text x="210" y="314">margin 120</text>  
<text x="330" y="314">margin 240</text>  
<text x="450" y="314">margin 260</text>  
<text x="570" y="314">margin 200</text>  
</g>  
</svg>

Read the **gap** between each pair of bars, not the height of the revenue bar. Each 2-bag step adds less harvest (diminishing returns), yet each costs the same $80. Once a step brings in less than $80, it lowers the margin.

Here, suppose water is the bottleneck past 6 bags: the crop lacks the water to make much use of more fertilizer.

#### Faded practice: the selling price falls

Maize now sells for **$120 per tonne**. Harvests and costs stay the same, and Ana knows the price before buying fertilizer.

> [!question] Finish the calculation  
> The first two steps are done for you:
>
| Step | Extra revenue | Extra cost | Change in margin |
| --- | --- | --- | --- |
| 0 → 2 bags | 1.5 × $120 = $180 | $80 | +$100 |
| 2 → 4 bags | 1.0 × $120 = $120 | $80 | +$40 |
| 4 → 6 bags | ? | ? | ? |
| 6 → 8 bags | ? | ? | ? |
>
> Which plan is best now? Does Ana make a profit with it?

> [!check]- Answer & Why
>
> - **4 → 6:** 0.5 × $120 = $60, minus $80, gives **−$20**.
> - **6 → 8:** 0.1 × $120 = $12, minus $80, gives **−$68**.
>
> **4 bags is now best**, down from 6, because each extra tonne is worth less while each bag costs the same.
>
> **She still makes a loss:** revenue is 4.5 × $120 = $540 and cost is $660, so the margin is **−$120**. The best of these five plans is not automatically a profitable one.
>
> If she has not spent anything yet, "do not plant" is another choice. With no revenue and no cost, its margin is $0, which beats −$120.

#### Misconception repair: "A bigger harvest always means a bigger profit"

This is false, for two separate reasons.

1. **The extra tonnes can cost more than they earn.** Going from 6 to 8 bags raised the harvest and lowered the margin by $60.
2. **The price may differ.** Compare two seasons on the same field:

| Season | Harvest | Price per tonne | Revenue | Cost | Margin |
| --- | --- | --- | --- | --- | --- |
| A | 4 t | $250 | $1,000 | $660 | **$340** |
| B | 5 t | $180 | $900 | $740 | **$160** |

Season B has more maize and less money. Price and cost changed at the same time as the harvest, so the harvest alone cannot tell you the result.

**When is a bigger harvest better for profit?** When the extra revenue it brings is larger than any extra cost, with other things unchanged.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A neighbour says, "I harvested more this year than last, so I must have made more money." Explain why this does not follow, and list what you would ask for.

> [!check]- Answer & Why  
> Harvest is only one part of the margin. Revenue also depends on the selling price, and the margin also depends on cost. A larger harvest can come with a lower price, or with extra inputs that cost more than the added tonnes earn.
>
> Ask for **quantity sold, selling price per tonne and total cost, for both years**. Then compare the two margins.

> [!question] 2. New case: paying for more water  
> A rice farmer has 2 hectares. She considers adding 100 mm of irrigation (water brought to the field) across the whole area. She expects 0.4 extra tonnes **per hectare**. Water costs $0.06 per m³, and the extra work costs $30 in total.
>
> - (a) Does she gain at $250 per tonne of rice?
> - (b) Does she gain at $170 per tonne?
> - (c) At $170, a government offers to pay half the water price. What changes?

> [!check]- Answer & Why  
> **Quantities:** the water volume is 0.1 m × 20,000 m² = 2,000 m³. The extra harvest is 0.4 × 2 = 0.8 t.
>
> **Extra cost:** 2,000 × $0.06 = $120 for water, plus $30 for work, gives $150.
>
> - **(a)** Extra revenue is 0.8 × $250 = $200. The margin changes by **+$50**, so she gains.
> - **(b)** Extra revenue is 0.8 × $170 = $136. The margin changes by **−$14**, so she does not gain.
> - **(c)** Her water cost falls to $60 and her extra cost to $90. The margin changes by **+$46**, so she now gains.
>
> **Why (c) matters:** the water and the rice are physically the same as in (b). The payment changed who bears the cost, which can change the farmer's choice. It can lead to 2,000 m³ being pumped that would otherwise have stayed where it was.

### Retention Anchors

**Core primitives**

- **Price per unit:** money per one tonne, bag, m³ or work day.
- **Revenue:** quantity sold × selling price per unit.
- **Cost:** money paid out to produce, adding up each quantity × its price.
- **Margin:** revenue − cost. Positive is profit; negative is loss.

**Causal edges**

- More input → possibly more harvest → more revenue.
- More input → more cost, when the input has a price.
- Diminishing returns → each added step earns less → a further step can lower the margin.
- Lower selling price → each extra tonne is worth less → less input may be worth buying.

**Test for any choice:** name the baseline, then ask whether **extra revenue exceeds extra cost**.

**Boundary conditions**

- "Gains from a choice" and "makes a profit" are different questions. A choice can shrink a loss without ending it.
- The step-by-step comparison assumes other things stay fixed. If price or other costs also change, recompute both margins in full.
- These examples take the price as given and assume the expected harvest arrives. A real farmer may know neither in advance.
- Margin counts only money received and paid. An underground water store is a stock, and pumping is a flow out of it. A positive margin does not show that the flow can continue.
