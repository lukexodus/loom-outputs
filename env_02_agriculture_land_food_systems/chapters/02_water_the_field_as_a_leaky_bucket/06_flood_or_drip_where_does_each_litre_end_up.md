## Flood or drip: where does each litre end up?

### Advance Organizer

You are in Chapter 2, *Water: The Field as a Leaky Bucket*. In **the daily water ledger**, soil water rose with rain and irrigation and fell with crop water use, runoff and deep drainage.

Now zoom out from one field to a river that several farms share. Water that leaks out of one bucket may flow into someone else's.

**The problem this solves:** food prices have spiked after a drought, and a ministry proposes to pay farmers to change how they water. It promises *more food and more water left over*. You will learn to test that promise.

Two terms first:

- **Flood irrigation:** water is released to spread over the field in a shallow sheet.
- **Drip irrigation:** pipes with small openings release water slowly, close to the plant roots.

> [!question] Entry Prediction  
> Two farms share a river. The **upstream** farm takes its water first, and the **downstream** farm takes from what is left. The upstream farm switches from flood to drip.
>
> Does the downstream farm get more water, less water, or can you not tell? Write one sentence saying **why** before opening the answer.

> [!check]- Answer & Why  
> **You cannot tell yet.** Drip changes how much water the upstream farm needs to take, and also how much of that water *comes back*. The downstream farm depends on both. It also matters what the upstream farmer does with any spare water, such as planting more land.

### Concrete-to-Abstract Model

#### The grounded case: follow the water

Picture the same crop on the same soil, watered two ways.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Side-by-side cross-sections of flood and drip irrigated fields. Arrows show water rising through crop leaves, evaporating from soil, running off, and seeping below roots toward a river. Flood has larger evaporation, runoff and seepage arrows than drip.](Attachments/ch02_it06_v1.jpg)
*Same field, two methods: drip shrinks evaporation and also shrinks the water that finds its way back.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

Trace each route in the picture:

1. **Up through crop leaves.** This is transpiration, the part that supports growth. It ends up in the air.
2. **Evaporates without helping the crop.** This also ends up in the air.
3. **Runs off the surface** or **seeps below roots.** This water is still liquid. Some of it can find its way **back to the river** or into underground water that others use.

In the daily ledger, runoff and deep drainage were losses *to the field*. They are not necessarily losses *to the region*.

#### Three new ideas

| Term | Plain meaning |
| --- | --- |
| **Water withdrawn** | All the water taken from a river or from underground for the farm |
| **Water consumed** | The withdrawn water that does *not* come back for others to use: mostly what goes into the air |
| **Return flow** | Withdrawn water that runs or seeps back to where it can be used again |

Water that drains into the sea, or into water too salty to use, does not count as return flow. It is consumed.

**Irrigation efficiency** is the share of the water that does the intended job. In this lesson:

$$
\text{irrigation efficiency} = \frac{\text{water transpired by the crop}}{\text{water withdrawn}}
$$

Here we separate the two parts of crop water use: transpiration counts as useful, while soil evaporation does not. Other sources may count differently, so always ask what is on the top and bottom of the fraction.

#### The structure

A river is a supply network, as in **Who can reach what**: farms are nodes and water routes are links. Return flow is a link that is easy to miss because much of it runs underground.

```mermaid
flowchart TD
    A["River arriving"] -->|withdrawn| B["Upstream farm"]
    A -->|left in river| D["Downstream farm's supply"]
    B -->|through crop leaves| C["Air: consumed"]
    B -->|other evaporation| C
    B -->|return flow| D
```

#### The invariant

Every withdrawn unit has to go somewhere:

$$
\text{withdrawn} = \text{consumed} + \text{return flow}
$$

So if all return flow gets back to the river before the downstream farm:

$$
\text{downstream supply} = \text{river arriving} - \text{withdrawn} + \text{return flow}
$$

$$
\text{downstream supply} = \text{river arriving} - \text{consumed}
$$

**Downstream users feel the change in consumption, not simply the change in withdrawal.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: drip, then more land

The river brings 200 units in a season (1 unit = 1,000 cubic metres). The upstream farm irrigates 10 hectares.

For typical shares, a research review puts efficiency near 90% for drip and 50% for surface methods such as flooding, with return flows of about 30% and 5% of water applied. The rest is the other evaporation: 20% for flood and 5% for drip. Real fields vary. We also assume nothing is lost between the river and the field. [cgspace.cgiar.org](https://cgspace.cgiar.org/rest/bitstreams/157660/retrieve)

**Step 1: set the baseline with flood.** *Why: a claim of saving needs something to compare against.*

| From 100 units withdrawn | Units |
| --- | --- |
| Through crop leaves | 50 |
| Other evaporation | 20 |
| Return flow | 30 |
| **Consumed** (50 + 20) | **70** |
| **Downstream supply** (200 − 70) | **130** |

**Step 2: switch to drip and keep withdrawing 100.** *Why: a farmer who is still allowed 100 units has a reason to use them.*

- Through leaves: 90
- Other evaporation: 5
- Return flow: 5

**Step 3: ask where the extra crop water goes.** *Why: the crop on 10 hectares was using 50 units, or 5 per hectare.* With 90 units, the farmer can water $90 \div 5 = 18$ hectares.

**Step 4: do the downstream balance.** *Why: this is the test of the ministry's promise.*

- Consumed: $90 + 5 = 95$
- Downstream supply: $200 - 95 = 105$
- Percentage change from baseline: $(105 - 130) \div 130 \approx -19\%$

**Result:** if yield per hectare holds, the upstream farm grows 80% more. The downstream farm loses 25 units, although the upstream intake never changed. Whether total food rises depends on what those 25 units would have grown downstream.

#### Faded practice: same drip, same land

The farmer stays on 10 hectares and now withdraws only **60** units.

> [!question] Complete the ledger
>
> 1. Through leaves $= 0.90 \times 60 =$ ____
> 2. Other evaporation $=$ ____
> 3. Return flow $=$ ____
> 4. Consumed $=$ ____
> 5. Downstream supply $=$ ____
>
> Withdrawal fell by 40 units. Did the downstream farm gain 40?

> [!check]- Answer & Why
>
> 1. Through leaves: **54**
> 2. Other evaporation: $0.05 \times 60 =$ **3**
> 3. Return flow: $0.05 \times 60 =$ **3**
> 4. Consumed: $54 + 3 =$ **57**
> 5. Downstream supply: $200 - 57 =$ **143**
>
> **The gain is 13 units, not 40.** Of the 40 units no longer withdrawn, 27 would have flowed back anyway (30 before, 3 now). Only the fall in consumption, from 70 to 57, is newly freed.
>
> This is still a real saving, and the crop transpires a little more (54 against 50). Yield may rise if the crop was short of water before.

#### Misconception repair

> **Tempting claim:** "More efficient irrigation always leaves more water for everyone else."

Your two ledgers used the same technology and got opposite results:

| Drip choice | Withdrawn | Consumed | Downstream vs flood |
| --- | --- | --- | --- |
| Expand to 18 hectares | 100 | 95 | 25 less |
| Stay at 10 hectares | 60 | 57 | 13 more |

The claim fails because efficiency describes *shares on one farm*. It does not limit how much that farm consumes.

This happens outside classroom numbers. A study modelling the Upper Rio Grande in North America found that subsidies for water-saving irrigation were unlikely to reduce water use under conditions common to many rivers. A subsidy here means public money that lowers the farmer's cost of new equipment. A later review argued that higher efficiency is not usually associated with lower water consumption. [agris.fao.org](https://agris.fao.org/search/en/records/65de48840f3e94b9e5ccee1a)[cgspace.cgiar.org](https://cgspace.cgiar.org/rest/bitstreams/157660/retrieve)

The opposite claim, "drip never saves water", is also wrong. It can save water when total consumption actually falls. A **cap** (an enforced upper limit) on water consumed or land irrigated helps make that happen.

The same caution applies to "uses fewer inputs, so has a smaller footprint". Taking less water in at the farm gate does not by itself show that less water is used up.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why a farm can cut its withdrawal sharply while freeing only a little water for others.

> [!check]- Answer & Why  
> Part of the original withdrawal was already coming back as runoff or seepage, and other users could take it again. Cutting withdrawal also cuts that return flow. Others gain only by the amount that **consumption** falls.
>
> A strong answer names the return flow and compares consumption before and after.

> [!question] 2. Test a new claim  
> A subsidy promises: "Drip will cut farm withdrawals by 35% and free that water for the city."
>
| Per season, in units | Before | After |
| --- | --- | --- |
| Withdrawn | 80 | 52 |
| Runoff plus deep drainage | 24 | 4 |
>
> How much water is freed if:
>
> - **A.** The farm is inland, and all drainage returns to the city's river above its intake?
> - **B.** The farm is on the coast, and all drainage goes to the sea?
> - **C.** The inland farmer later expands, withdraws 80 again, and returns only 6?

> [!check]- Answer & Why  
> **A: 8 units.** Consumption goes from $80 - 24 = 56$ to $52 - 4 = 48$. The claim of 28 units greatly overstates the gain.
>
> **B: 28 units.** The drainage could not be reused, so it was effectively consumed. Consumption falls from 80 to 52, and the 35% claim holds, provided that water can be delivered to the city.
>
> **C: none; the city loses 18 units.** Consumption rises from 56 to $80 - 6 = 74$.
>
> **Why it matters:** the same equipment can save much, save little or make shortage worse. Before paying, ask where drainage goes, what limits consumption and irrigated area, and how both will be measured.

### Retention Anchors

**Core primitives**

- **Withdrawn:** what is taken.
- **Consumed:** what does not come back for use.
- **Return flow:** what comes back.
- **Irrigation efficiency:** useful share of withdrawal, not a measure of water saved.

**Causal edges**

- Higher efficiency → less withdrawal needed for the same transpiration.
- Higher efficiency → often a smaller share returning.
- Spare allowance → more land or thirstier crops → possibly more consumption.
- More consumption upstream → less supply downstream.

**Boundary conditions**

- Drainage to the sea or unusably salty water is not return flow.
- Return flow may arrive late, such as after a crop's sensitive growth stage.
- Returned water may carry salts or farm chemicals, so quantity alone does not show it is usable.
- A downstream shortage can be a problem of *who receives the water*, even when the river's total supply is unchanged.

**One question to carry:** *How much less water is consumed, and who gets the difference?*

**Sources**

- [Grafton and colleagues, "The paradox of irrigation efficiency", *Science* (2018)](https://cgspace.cgiar.org/rest/bitstreams/157660/retrieve)
- [Ward and Pulido-Velazquez, "Water conservation in irrigation can increase water use", *PNAS* (2008)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2584147)
