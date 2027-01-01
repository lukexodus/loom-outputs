## Anatomy of a green claim

### Advance Organizer

You can already work out yields, land needs, water use and nitrogen losses. Real claims, though, rarely arrive as arithmetic. They arrive as words such as "sustainable", "regenerative" or "kind to nature". This unit turns such words into a sentence you can check.

Two earlier ideas do most of the work:

- **Compared with what?** A percentage change means nothing until you know its baseline, the value it is measured against.
- **Two scoreboards:** the same harm can be counted per hectare of land or per tonne of food, and the two can disagree.

All numbers in this unit are invented to keep the arithmetic clear. They are not measurements of real farms.

> [!question] Entry Prediction  
> A flour bag says **"Meadow wheat: sustainably grown."** The company adds that a hectare of Meadow wheat loses 27 kg of nitrogen into water, while a hectare of usual wheat loses 36 kg.
>
> Does buying Meadow flour send less nitrogen into water? Choose **yes**, **no** or **can't tell yet**, and write one sentence saying why.

> [!check]- Answer & Why  
> **Can't tell yet.** The figures are per hectare, but you buy flour, not hectares. You need to know how much wheat each hectare grows.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a bakery's order

A bakery needs **40 tonnes of wheat**. Usual fields yield 8 t per hectare. Meadow fields yield 5 t per hectare.

**Worked example 1: rewriting "sustainably grown"**

**Step 1. Name the metric.** A **metric** is the specific thing being measured, with its unit. "Sustainably grown" names nothing measurable. The company's data does: *kilograms of nitrogen lost into water*, by draining down through the soil or running off the surface.

*Why:* the metric fixes what the claim is about. This one says nothing about water use, soil loss or land.

**Step 2. Name the denominator.** The **denominator** is the "per what": per hectare, per tonne, per meal. The bakery wants a certain weight of wheat, so use per tonne.

$$
\frac{36\ \text{kg N/ha}}{8\ \text{t/ha}} = 4.5\ \text{kg N/t} \qquad \frac{27\ \text{kg N/ha}}{5\ \text{t/ha}} = 5.4\ \text{kg N/t}
$$

*Why:* hectares cancel, leaving nitrogen lost for each tonne the bakery buys. (N is the symbol for nitrogen.)

**Step 3. Name the comparison baseline.** This is **what would happen otherwise**. Without Meadow wheat, the bakery would buy usual wheat.

$$
\frac{5.4 - 4.5}{4.5} = +20\%
$$

**Step 4. Write the full sentence.**

> Meadow wheat loses **20% more** nitrogen into water, **per tonne of wheat**, than the usual wheat the bakery would otherwise buy.

#### Representational: every scoreboard side by side

| What is counted | Usual | Meadow | Change |
| --- | --- | --- | --- |
| Nitrogen lost per hectare | 36 kg | 27 kg | −25% |
| Wheat per hectare | 8 t | 5 t | −37.5% |
| Nitrogen lost per tonne | 4.5 kg | 5.4 kg | **+20%** |
| Land for the 40 t order | 5 ha | 8 ha | +60% |
| Nitrogen lost for the whole order | 180 kg | 216 kg | **+20%** |

"25% less per hectare" is true. It just answers a different question from the bakery's.

If the bakery used only 5 hectares of Meadow wheat, losses on those fields would be 135 kg, but it would get only 25 t. The other 15 t would have to be grown somewhere else, with its own losses. This is displaced production.

#### A harder baseline: what would have happened anyway?

**Worked example 2: a claim made during a price spike**

A programme says: *"Our farms cut nitrogen fertilizer by 20%."* They went from 150 to 120 kg of nitrogen per hectare. That same year, gas prices jumped and pushed fertilizer prices up.

1. **Metric:** kilograms of nitrogen *applied*. This is not the same as nitrogen *lost* into water.
2. **Denominator:** per hectare, because that is what was reported.
3. **Before-and-after comparison:** $(120-150)/150 = -20\%$.
4. **What happened otherwise:** similar farms outside the programme went from 150 to 123 kg.
5. **Compare with that:** $(120-123)/123 \approx -2.4\%$.

> Programme farms applied about **2% less** nitrogen, **per hectare**, than **similar farms outside the programme in the same season**.

*Why:* the price rise would have hit programme farms anyway, so the programme cannot take credit for the whole fall. "Otherwise" can never be observed directly on the same farm in the same season. Similar neighbours are an estimate of it, and a poor one if they differ in soil, crops or money.

#### Abstract: the rule that survives every example

> **[How much] more or less [metric], per [denominator], than [comparison baseline].**

| Part | Question it answers |
| --- | --- |
| Metric | Less of **what**? |
| Denominator | **Per** what? |
| Comparison baseline | Compared with **what happens otherwise**? |

$$
\text{change} = \frac{\text{option per unit} - \text{baseline per unit}}{\text{baseline per unit}} \times 100\%
$$

> [!question] Faded example: you finish it  
> *"Green Furrow maize protects the soil."*
>
| Per hectare, per year | Usual (otherwise) | Green Furrow |
| --- | --- | --- |
| Soil eroded | 12 t | 6 t |
| Maize harvested | 9 t | 7.5 t |
>
> Step 1 is done: the metric is tonnes of soil eroded.  
> Step 2: using a per-tonne-of-maize denominator, find both values.  
> Step 3: find the percentage change from the baseline.  
> Step 4: write the full sentence.

> [!check]- Answer & Why  
> Step 2: usual is $12/9 \approx 1.33$ t of soil per tonne of maize. Green Furrow is $6/7.5 = 0.80$.
>
> Step 3: $(0.80 - 1.33)/1.33 \approx -40\%$.
>
> Step 4: Green Furrow loses about **40% less soil, per tonne of maize, than the usual method**.
>
> The claim survives, but it is smaller than the 50% seen per hectare, because each hectare also grows less maize.

### First-Principles Mechanism & Misconceptions

#### Why the denominator can flip the answer

A per-tonne figure is a division:

$$
\text{loss per tonne} = \frac{\text{loss per hectare}}{\text{yield per hectare}}
$$

A "gentler" method can shrink the top and the bottom of this fraction. When both fall, **loss per tonne falls only if loss per hectare falls by a bigger percentage than yield does.**

```mermaid
flowchart TD
    A["Switch to Meadow method"] --> B["Loss per hectare: down 25%"]
    A --> C["Yield: down 37.5%"]
    B --> D["Loss per tonne: up 20%"]
    C --> D
    C --> E["40 t order needs 8 ha, not 5"]
    B --> F["Order loses 216 kg, not 180"]
    E --> F
```

#### Choosing the denominator

No denominator is always right. It follows from the question.

| Your question | Useful denominator |
| --- | --- |
| Is this patch of land under less pressure? | Per hectare |
| Which way of supplying the same crop does less harm? | Per tonne |
| How do different foods compare? | Per million kilocalories, per kg of protein, or per meal |

Per tonne can mislead when the tonnes hold different food:

| Water consumed | Watery vegetable | Dry grain |
| --- | --- | --- |
| Per tonne | 200 m³ | 900 m³ |
| Food energy per tonne | 0.2 million kcal | 3.0 million kcal |
| Per million kcal | **1,000 m³** | **300 m³** |

The vegetable looks better per tonne, and the grain looks better per unit of food energy. "Per meal" also works, but only after you say what a meal is, for example 600 kcal eaten.

#### Misconception: "A label such as 'sustainable' tells you the impact"

> [!question] Predict  
> A second farm also prints "sustainably grown". It had been applying more fertilizer than its wheat could use, and it cut back:
>
| Per hectare | Before (would have continued) | After |
| --- | --- | --- |
| Nitrogen applied | 220 kg | 180 kg |
| Nitrogen lost into water | 55 kg | 36 kg |
| Wheat harvested | 8.0 t | 7.9 t |
>
> Does its loss per tonne move in the same direction as Meadow's?

> [!check]- Answer & Why  
> **No.** It falls from $55/8.0 \approx 6.9$ to $36/7.9 \approx 4.6$ kg per tonne, about **34% less**. Meadow's was 20% more.

**Refute:** the same word sits on two products whose results move in opposite directions. The word therefore cannot tell you the direction, let alone the size.

**Why they differ:** the second farm was far along the flat part of the yield response curve. Its last kilograms of nitrogen added very little wheat and a lot of surplus. Removing them cost almost no yield. So using less fertilizer does not automatically help per tonne, and does not automatically hurt either.

**Repair:** treat a label as a reason to ask the three questions. Some labels are backed by certification, meaning an outside body checks that the farm follows a written rulebook. That can tell you which practices were used. You still need measurements to know how much changed. Likewise, "local" tells you *where* something was grown, not *how much* of any harm it caused.

### Contrasting Cases

A company says drip irrigation, which delivers water slowly near the roots, "saves 30% water" compared with flooding the field.

| Drip compared with flooding | Flood | Drip | Change |
| --- | --- | --- | --- |
| Water **withdrawn** (taken from river or well) per ha | 8,000 m³ | 5,600 m³ | −30% |
| Water **consumed** (evaporated or transpired) per ha | 5,000 m³ | 5,250 m³ | +5% |
| Harvest per ha | 8 t | 8.8 t | +10% |
| Water consumed per tonne | 625 m³ | about 597 m³ | about −4.5% |

Much of the extra water used in flooding drained back as return flow. Under drip, the less stressed crop transpires more. "Saves 30%" is right about withdrawals and wrong if the listener thinks 30% more water is left for everyone else.

Now compare the structure of three claims:

|  | Example: trimmed fertilizer | Example: drip irrigation | Non-example: "Natural, in harmony with the land" |
| --- | --- | --- | --- |
| Metric | Nitrogen lost into water | Water withdrawn | None |
| Denominator | Per tonne of wheat | Per hectare | None |
| Baseline | Carrying on at 220 kg | Flooding the field | None |
| Can you calculate? | Yes: −34% | Yes: −30% | **No** |

A near miss is *"We apply 90 kg of nitrogen per hectare."* It has a metric and a denominator, so it is a useful measurement. Without a baseline, it does not show that anything is better.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Recall the mechanism  
> How can a method lose less nitrogen per hectare yet more per tonne of food?

> [!check]- Answer & Why  
> Loss per tonne is loss per hectare divided by yield. If yield falls by a bigger percentage than loss per hectare, the result rises. For a fixed amount of food, the method needs so many extra hectares that they outweigh the saving on each one.

> [!question] 2. Discriminate  
> For each claim, name any missing part. Which has all three, and what might still be weak about it?
>
> - A. "Our eggs are farmed with the planet in mind."
> - B. "Our tomatoes use 40% less water."
> - C. "Our rice consumed 15% less water per tonne than the same farms' average over the previous three years."
> - D. "Our beans yield 3 t per hectare."

> [!check]- Answer & Why
>
> - **A** lacks all three.
> - **B** gives a size and a rough metric (water, but withdrawn or consumed?). It lacks a denominator and a baseline.
> - **C** has all three. Its weakness is that "before" may differ from "otherwise". A cooler or wetter season could lower water consumption without any change in farming.
> - **D** has a metric and a denominator but no baseline. It is a measurement, not a claim of improvement.

> [!question] 3. Transfer to a new case  
> During a food-price spike, a government subsidises fertilizer, meaning it pays part of the cost. It says: *"Our subsidy raised grain output 10% and secured the food supply."* National output went from 20 to 22 million tonnes. Rainfall also improved, and the best estimate is that output would have reached 21.4 million tonnes without the subsidy.
>
> Rewrite the output claim. Then say what metric and denominator would test whether food actually reached people who needed it.

> [!check]- Answer & Why  
> **Rewrite:** the subsidy raised grain output about **2.8%**, as a national total for the season, compared with the estimated output without it. The calculation is $(22 - 21.4)/21.4$. Most of the 10% rise would have happened anyway.
>
> **Food reaching people:** one good choice is *meals eaten per person per day in low-income households*, compared with the estimate without the subsidy. Grain grown is not the same as food reaching buyers. It can be exported, fed to animals, turned into fuel, lost in storage or priced out of reach. A bigger harvest can help, but the output figure alone cannot show that hunger fell.

> [!question] 4. Connect back to yield and land  
> A region must supply 1,200 t of grain. The current method yields 6 t/ha and loses 30 kg of nitrogen per hectare. A "nature-friendly" method yields 4 t/ha and loses 22 kg per hectare. Find the land and total nitrogen loss for each. Write the claim sentence for the total, and name one further consequence.

> [!check]- Answer & Why
>
> - Current: $1200/6 = 200$ ha, and $200 \times 30 = 6{,}000$ kg lost.
> - New: $1200/4 = 300$ ha, and $300 \times 22 = 6{,}600$ kg lost.
>
> The new method loses **10% more nitrogen, per 1,200 t of grain supplied, than continuing the current method**, although it loses about 27% less per hectare.
>
> It also needs 100 more hectares. Taking them from forest or grassland would be land-use change, giving up habitat and stored carbon.

### Retention Anchors

**Primitives**

- **Metric:** what is measured, with its unit.
- **Denominator:** per what.
- **Comparison baseline:** what would happen otherwise.

**The sentence:** *this much less of what, per what, compared with what.*

**Causal links**

- Per hectare ÷ yield → per tonne.
- Lower yield + same demand → more land, or food grown elsewhere.
- A price spike or weather change → before-and-after differences that the practice did not cause.
- Less water withdrawn does not necessarily mean less water consumed.

**Refuted:** a label does not tell you the impact. "Less fertilizer" does not settle it either. You need the metric, the denominator, the baseline and the numbers.
