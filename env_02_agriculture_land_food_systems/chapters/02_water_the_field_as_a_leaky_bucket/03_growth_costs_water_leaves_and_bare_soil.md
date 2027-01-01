## Growth costs water: leaves and bare soil

### Advance Organizer

This chapter treats a field as a leaky bucket. The last unit showed how much water different soils can hold for plants. This unit follows water that leaves **upward, into the air**, and asks two questions: what does the crop get in return, and which part can a farmer save?

These questions matter when a dry season cuts a harvest, food prices jump, and someone promises a farming method that "saves water."

- **Refresher on loops, delays and bottlenecks:** an effect can circle back to change its own cause (loop), arrive late (delay), or be held back at one narrow step (bottleneck).
- **Refresher on "Same rain, one crop wilts first":** soil texture and pore size set how much water a soil can hold between field capacity and wilting point, which is its plant-available water.

> [!question] Entry Prediction  
> Over one season, the roots of a maize crop on 1 hectare take up about 3,500 tonnes of water. When the plants are at their fullest, roughly how much water is inside them?
>
> A. 3,000 tonnes  
> B. 1,750 tonnes  
> C. 400 tonnes  
> D. 40 tonnes
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **D, about 40 tonnes**, or roughly 1% of what was taken up. A plant is mostly water, so it is tempting to think it keeps what it drinks. But what a plant *contains* and what *passes through* it are very different amounts.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the "full tank" proposal

After a dry season, maize is scarce in a market town and its price spikes. At a meeting, someone proposes: "Water the young crop until the plants are full, then stop. A full plant is a full tank, and we can plant more hectares with the water we save."

Test this with one hectare. The numbers below are rounded, illustrative values for a warm-season maize crop.

**Worked Example**

**Step 1. Put depth and weight in the same units.** One millimetre of water over one hectare is

$$
0.001\text{ m} \times 10{,}000\text{ m}^2 = 10\text{ m}^3
$$

One cubic metre of water weighs about 1 tonne, so **1 mm on 1 ha = 10 tonnes**. *Why:* we need to compare water inside plants (weighed) with water used by a field (often given as a depth).

**Step 2. Find what passed through the plants.** Over the season, 350 mm went in through the roots and out through the leaves:

$$
350 \times 10 = 3{,}500\text{ tonnes}
$$

*Why:* this is a flow, added up over many weeks.

**Step 3. Compare it with what the plants hold.** At their fullest they hold about 40 tonnes, which is only 4 mm:

$$
40 \div 3{,}500 \approx 0.011 \approx 1\%
$$

*Why:* this compares a stock with a flow over the season. The tank is tiny next to what runs through it.

**Step 4. Count what never entered a plant.** Another 150 mm turned into vapour straight from the soil surface: $150 \times 10 = 1{,}500$ tonnes.

**Step 5. Judge the proposal.** On a warm day a leafy maize crop can pass about 5 mm, or 50 tonnes, through its leaves. That is **more than the 40 tonnes it holds**. A "full" crop cannot run for even one such day on its tank alone. It needs the soil to keep supplying it.

#### Representational: two routes to the air

```mermaid
flowchart LR
    S["Water held in soil"] -->|"root uptake"| P["Water inside plants<br/>small stock: about 4 mm"]
    P -->|"transpiration through leaf pores<br/>350 mm per season"| A["Air"]
    S -->|"soil evaporation<br/>150 mm per season"| A
    C["Carbon dioxide in air"] -->|"enters through leaf pores"| P
    P --> G["Plant growth"]
```

Three terms name what you just calculated:

- **Transpiration:** water leaving a plant as vapour (water in gas form), mostly through tiny adjustable openings in its leaves called **leaf pores** (botanists call them *stomata*). These are not the soil pores from the last unit.
- **Soil evaporation:** water turning to vapour directly from the soil surface, without passing through a plant.
- **Crop water use:** the two combined (also called *evapotranspiration*).

#### Abstract: the rule

$$
\text{Crop water use} = \text{Transpiration} + \text{Soil evaporation}
$$

Here, $350 + 150 = 500$ mm, or 5,000 tonnes per hectare.

For the water inside the plants, mass balance still applies:

$$
\text{change in plant water} \approx \text{uptake} - \text{transpiration}
$$

The small amount built chemically into plant material is left out. **The invariant:** a growing crop is a small stock of water with a very large flow through it. When transpiration outruns uptake, even briefly, the stock shrinks and leaves droop.

### First-Principles Mechanism & Misconceptions

#### Why a leaf cannot take in gas without losing water

A plant builds most of its dry body using **carbon dioxide**, a gas in the air. It uses sunlight to turn carbon dioxide and water into sugar, a process called *photosynthesis*.

A leaf is covered by a waxy skin that blocks water well, but also blocks carbon dioxide. To feed itself, the leaf must open its pores. Inside are air spaces lined with **wet cell surfaces**, where carbon dioxide dissolves before entering the cells. That wetness keeps the inside air very humid.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Leaf cross-section showing carbon dioxide entering an open pore while water vapour leaves through the same pore from moist internal cells.](Attachments/ch02_it03_v1.jpg)
*One opening, two flows: opening the pore for carbon dioxide also lets water vapour out.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

Each gas has a net movement from where it is more concentrated to where it is less concentrated. In the table, "per million" means molecules of that gas in every million molecules of air. Values are rounded for a warm, moderately humid day.

| Gas | Inside the leaf | Outside air | Difference | Net movement |
| --- | --- | --- | --- | --- |
| Water vapour | 31,000 | 16,000 | 15,000 | **Out** |
| Carbon dioxide | 220 | 420 | 200 | **In** |

#### Why the trade is so lopsided

The water difference is 75 times the carbon dioxide difference. Water molecules are also lighter and spread faster. The result is that **on the order of a hundred or more water molecules leave for each carbon dioxide molecule that enters**. The exact figure changes with the crop and the weather.

- **Hotter, drier or windier air** speeds up water loss.
- **Cooler, humid, still air** slows it.
- **At night**, most crops largely close their pores, since there is no sunlight to build sugar. Pineapple is an exception: it opens its pores at night, when cooler air means less water is lost.

Transpiration is a cost, but it also does useful work. Evaporation cools the leaf, and the upward flow carries dissolved minerals from the roots.

#### Which losses can a farmer cut?

| Water leaving the field | What the crop gets for it | Can the farmer cut it? |
| --- | --- | --- |
| Transpiration | Carbon dioxide intake, cooling, mineral transport | **Not for free.** Closing pores also restricts carbon dioxide. Choice of crop and season can change how much water is lost per unit of carbon dioxide gained. |
| Soil evaporation | Nothing it can build with | **Partly.** Cover soil with straw or other material (*mulch*), get leaf shade over the ground sooner, or wet the surface less often. |

Weeds transpire too. That water is lost from the field without growing the crop, so controlling weeds can save it.

Soil evaporation is fastest when the surface is wet and exposed to sun and wind. Once the top layer dries, it slows sharply. A leafy crop that shades the ground also reduces it.

#### The loop at the pore

As soil water falls toward the wilting point, many crops partly close their pores. Water loss slows, so the soil dries more slowly. This is a **balancing loop**. Its price is less carbon dioxide and slower growth. The pore is a single **bottleneck** that affects both flows.

#### Misconception check: "Plants keep most of the water they take up"

> [!question] Predict, then repair  
> A student says: "A fresh cucumber is over 90% water, so most of the water its plant drank must still be in the plant and its fruit." What is wrong with this reasoning?

> [!check]- Answer & Why  
> **Refute:** "90% water" describes what is inside the cucumber *now*. It says nothing about how much water passed through the plant while it grew. In the maize example, the plants were also mostly water, yet held only about 1% of the season's uptake.
>
> **Repair:** "A plant is mostly water, but typically more than 95% of the water its roots take up leaves again as vapour." The error is treating a stock as if it were the total flow.

### Contrasting Cases

| Case | What changes | Verdict |
| --- | --- | --- |
| Straw over often-wetted soil around young maize | Less sun and wind reach the wet surface | Cuts **soil evaporation** without closing leaf pores |
| The same straw under a dense crop that already shades the ground | Little evaporation was left to prevent | Small saving. The same action has a different effect |
| A coating that blocks leaf pores | Less gas moves in either direction | Cuts **transpiration**, and restricts carbon dioxide intake |
| **Non-example:** water inside harvested tomatoes trucked to market | Liquid leaves inside a product | Neither transpiration nor soil evaporation |

#### Faded example: does a thinner crop save water?

A claim says: "Plant fewer maize plants. Lower water use means a smaller footprint." Here are illustrative figures for one site where water can be supplied to either crop.

| Per hectare | Dense crop | Thin crop |
| --- | --- | --- |
| Transpiration | 350 mm | 220 mm |
| Soil evaporation | 150 mm | 230 mm |
| Crop water use | 500 mm | 450 mm |
| Grain yield | 8 tonnes | 5 tonnes |

Per hectare, water use falls: $(450 - 500) \div 500 = -10\%$. Soil evaporation rises because more ground is exposed.

> [!question] Finish the analysis  
> The town needs **40 tonnes of grain**. For each option, find the land needed and the total crop water use in tonnes. Does the claim hold?

> [!check]- Answer & Why
>
| For 40 tonnes of grain | Dense | Thin |
| --- | --- | --- |
| Land | $40 \div 8 = 5$ ha | $40 \div 5 = 8$ ha |
| Water | $5 \times 500 \times 10 = 25{,}000$ t | $8 \times 450 \times 10 = 36{,}000$ t |
>
> The claim fails here. The thin crop needs 3 more hectares and **44% more water** for the same grain. Lower use per hectare does not automatically mean a lower total footprint, because yield changes the land required.
>
> **Boundary:** this result depends on these figures. Where rain is the only supply and the soil cannot support a dense crop to harvest, thinner planting can be the better choice.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a leaf loses water while taking in carbon dioxide.

> [!check]- Answer & Why  
> The leaf must open pores to let carbon dioxide through its waxy skin. Carbon dioxide dissolves into wet cell surfaces inside, which keep the internal air humid. Outside air is usually drier, so water vapour has a net movement out through the same opening. A complete answer includes **one shared opening**, **a wet interior** and **a difference in concentration**.

> [!question] 2. Discrimination  
> A 2-hectare field has a crop water use of 400 mm, and one quarter of that is soil evaporation. Mulch halves soil evaporation. How many tonnes of evaporation are avoided? Must total crop water use fall by the same amount?

> [!check]- Answer & Why  
> Total use is $2 \times 400 \times 10 = 8{,}000$ tonnes. Soil evaporation is 2,000 tonnes, so **1,000 tonnes** of evaporation are avoided.
>
> Total use need not fall by 1,000 tonnes. Water kept in the soil may later be taken up and transpired. If the crop had been short of water, it might now keep its pores open longer. Total use could stay similar while a larger share goes through the plants.

> [!question] 3. Novel transfer  
> A seller says: "Our leaf spray cuts transpiration by 30% with no effect on yield. Every farm should use it." What would you doubt, and what evidence would you ask for?

> [!check]- Answer & Why  
> **Doubt:** blocking or closing pores usually restricts carbon dioxide along with water, so "no effect" needs support. Less evaporation can also leave leaves warmer.
>
> **Ask for:** sprayed and unsprayed plots with the same crop, soil, weather and watering, with measured water use *and* yield. Also ask where it was tested. A result from a short dry spell may not apply to a well-watered season. "Every farm" is a much broader claim than one trial can support.

> [!question] 4. Spiral link: loops and delays  
> Why might straw spread at planting save much more water than the same straw spread ten weeks later? Use the idea of a delay, and describe one loop involving leaves.

> [!check]- Answer & Why  
> **Delay:** leaves take weeks to grow large enough to shade the ground. Until then much of the soil is exposed, so early straw covers a surface that could lose a lot of water, especially if it is often wet.
>
> **Reinforcing loop:** more leaf area lets the crop capture more sunlight and carbon dioxide, which builds still more leaf area. This also adds shade, reducing soil evaporation, while raising transpiration. The loop does not continue without end: leaves begin to shade one another, and growth depends on continued water supply.

### Retention Anchors

**Primitives**

- **Transpiration:** vapour leaving the plant, mostly through leaf pores.
- **Soil evaporation:** vapour leaving the soil surface directly.
- **Crop water use:** transpiration plus soil evaporation.
- **Conversion:** 1 mm over 1 ha is about 10 tonnes of water.

**Causal edges**

- Open pores → carbon dioxide in **and** water vapour out.
- Hot, dry, windy air → faster water loss.
- Bare, wet soil → more soil evaporation.
- Soil cover → less evaporation.
- Drying soil → pores partly close → less water loss and less growth.
- Lower water use per hectare + much lower yield → possibly more total water and land.

**Refuted misconceptions**

- ~~Plants keep most of the water they take up.~~ They hold a small stock and pass a large flow.
- ~~All water leaving a field is equally wasted.~~ Transpiration is tied to growth; soil evaporation is not.
- ~~Lower use per hectare always means a smaller footprint.~~ Compare totals for the same amount of food.

**Next:** these flows go into a daily water ledger.
