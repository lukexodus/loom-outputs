## Switching off synthetic fertilizer: Sri Lanka, 2021

### Advance Organizer

**Where you are:** Chapter 5 tests farming claims by counting the whole system. This unit tests a common one: "cutting farm inputs is better for the planet."

**What you already have:**

- **Compared with what?** A percentage change means little until you name the starting point and what would have happened otherwise.
- **Two scoreboards:** A farm can look better per hectare (10,000 square metres of land) and worse per tonne (1,000 kg of food).
- **The nitrogen ledger:** Nitrogen entering a field must leave in the harvest, be lost, or change the amount held in the soil.
- **Anatomy of a green claim:** Find what is said to improve, how it is measured, and against what.

**The problem solved:** When inputs are cut, you will predict the harvest, land need and pollution, without blaming the cut for everything else that went wrong at the same time.

> [!question] Entry Prediction  
> A government suddenly stops imports of **synthetic fertilizer** (factory-made plant nutrients) a few months before the main rice planting. Commit to an answer for each:
>
> 1. Will the harvest stay about the same, dip slightly, or fall sharply?
> 2. Will nitrogen pollution **per tonne of rice** necessarily fall?
> 3. To grow the same amount of rice, will the country need less, the same, or more land?

> [!check]- Answer & Why
>
> 1. **A sharp fall is the better prediction** if crops depend heavily on that fertilizer and no substitute is ready, because nitrogen is a building block the plant cannot do without.
> 2. **Not necessarily.** Pollution per hectare may fall while the harvest falls even faster.
> 3. **More land**, if yield (harvest per hectare) falls and the amount of rice required stays the same.

### Concrete-to-Abstract Model

#### The case

In April and May 2021, Sri Lanka's government banned imports of chemical fertilizer, aiming to move the country to organic farming. It was also short of foreign currency, the money needed to buy imports, and fertilizer was costing it about 400 million US dollars a year. [aeaweb](https://www.aeaweb.org/conference/2024/program/paper/9ESZ74dF)

The main rice season, called **Maha**, is sown in September and harvested by March. The ban was reversed in November 2021, when that crop was already planted. [spglobal](https://www.spglobal.com/commodityinsights/en/market-insights/blogs/agriculture/081022-sri-lanka-crisis-food-organic-farming)

Official figures for Maha 2021/22, compared with the season before, show that average yield fell by about 34%, and output of paddy (rice still in its husk) fell by 37% to 1.93 million tonnes. [news.ejustice.lk](https://news.ejustice.lk/national-average-rice-yield-hits-nearly-50-year-low-in-maha-season-amid-fertiliser-ban/)

#### Two kinds of farming

- **Organic system:** farming under rules that exclude synthetic fertilizer and most synthetic pesticides. Nitrogen comes from **legumes** (beans and related plants, whose root bacteria capture nitrogen from air), animal manure and **compost** (rotted plant and food waste).
- **Low-input system:** farming that buys fewer inputs. It may still use some synthetic fertilizer. Every organic farm limits certain inputs, but not every low-input farm is organic.

#### Why yield can fall: the nitrogen supply limit

The **nitrogen supply limit** is the ceiling on harvest set by how much nitrogen reaches the crop when it needs it.

$$
\text{yield ceiling} = \frac{\text{nitrogen the crop takes up per hectare}}{\text{nitrogen needed per tonne of harvest}}
$$

The units check out: $(\text{kg N/ha}) \div (\text{kg N/t}) = \text{t/ha}$, where N means nitrogen and t means tonne.

These round numbers are **illustrative**, not Sri Lankan measurements. Assume rice takes up 20 kg of nitrogen for each tonne of grain.

| Nitrogen taken up (kg N per hectare) | With synthetic fertilizer | Sudden switch |
| --- | --- | --- |
| From the soil's own supply | 40 | 40 |
| From synthetic fertilizer | 50 | 0 |
| From hastily gathered compost | 0 | 20 |
| **Total** | **90** | **60** |
| **Yield ceiling** | **4.5 t/ha** | **3.0 t/ha** |

Why not just add more compost? **Urea**, a common synthetic fertilizer, is 46% nitrogen. Compost is often around 1%. Delivering 100 kg of nitrogen takes about 217 kg of urea or 10,000 kg of compost. Compost also releases its nitrogen slowly, as it decays.

Manure and compost mostly **move** nitrogen that some plant captured earlier. Taking them from another field leaves that field's ledger with less.

#### The structure

```mermaid
flowchart TD
    A["Synthetic fertilizer cut"] --> B["Less nitrogen reaches crop"]
    S["Substitutes: legumes, manure, compost"] --> B
    B --> C["Lower yield per hectare"]
    O["Other shocks in the same period"] --> C
    C --> D{"Same food still needed"}
    D --> E["Farm more land"]
    D --> F["Import: land use and pollution move abroad"]
    D --> G["Go without"]
```

**Invariant (the rule that carries to new cases):** for a fixed amount of food, lower yield means that more land must be used somewhere, or someone gets less food.

$$
\text{total impact} = \text{impact per hectare} \times \frac{\text{food required}}{\text{yield}}
$$

This counts impacts on the farmed hectares. Clearing new land adds lost habitat and stored carbon on top.

#### Sudden shock is different from a lasting gap

- **Transition shock:** the extra harvest loss caused by switching faster than farms can adapt. Substitute nutrients are scarce, legume rotations are not yet in place and farmers are learning new methods.
- **Long-run yield gap:** the difference that remains between established, well-managed organic fields and conventional ones (those using synthetic inputs).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" font-family="sans-serif" font-size="14">  
<title>Transition shock versus long-run yield gap (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<path d="M60 20 V250 H610" stroke-width="1.5" />  
<path d="M60 70 H600" stroke-width="2.5" stroke-dasharray="8 5" />  
<path d="M60 70 H180 L225 210 C300 205 330 125 450 120 H600" stroke-width="3" />  
<path d="M180 30 V250" stroke-width="1" stroke-dasharray="3 4" />  
<path d="M245 125 V205 M238 125 H252 M238 205 H252" stroke-width="1.5" />  
<path d="M540 74 V116 M533 74 H547 M533 116 H547" stroke-width="1.5" />  
</g>  
<g fill="currentColor">  
<text x="186" y="36">sudden switch</text>  
<text x="360" y="58">conventional yield</text>  
<text x="258" y="225">transition shock (extra dip)</text>  
<text x="420" y="100">long-run gap</text>  
<text x="300" y="280">time</text>  
<text x="20" y="180" transform="rotate(-90 20 180)">yield per hectare</text>  
</g>  
</svg>

*Shape only, not Sri Lankan data. The size and speed of any recovery vary.*

Across many studies, organic yields average lower than conventional ones, with estimates of roughly 19–25%, and large differences by crop and site. One large analysis found that when only the organic fields used multiple crops together or crop rotations, the gap shrank to about 8–9%. [hal.inrae.fr](https://hal.inrae.fr/hal-02631037/document)[food.berkeley.edu](https://food.berkeley.edu/wp-content/uploads/2014/09/Ponisios-et-al.-PRSLDiversificationPracticespdf.pdf)

A single disrupted season in Sri Lanka therefore **cannot** tell us the long-run gap.

### Worked → Faded Practice + Misconception Repair

#### Worked example: does less input mean less pollution?

**Illustrative case:** a district must supply 4,500 t of rice. **Nitrogen loss** means nitrogen escaping into water or air.

| Per hectare | Conventional | Low-input |
| --- | --- | --- |
| Yield | 4.5 t | 3.0 t |
| Nitrogen loss | 40 kg | 30 kg |

**Step 1. Score per hectare.** Loss falls from 40 to 30 kg, a 25% drop. *Why:* this answers what happens on one piece of land.

**Step 2. Score per tonne.**

$$
\frac{40}{4.5} \approx 8.9 \text{ kg N/t} \qquad \frac{30}{3.0} = 10 \text{ kg N/t}
$$

The low-input system loses **more** per tonne. *Why:* loss fell 25%, but harvest fell 33%.

**Step 3. Find the land needed.**

$$
\frac{4{,}500}{4.5} = 1{,}000 \text{ ha} \qquad \frac{4{,}500}{3.0} = 1{,}500 \text{ ha}
$$

*Why:* the comparison is fair only if both systems deliver the same food.

**Step 4. Find the total loss.**

$$
40 \times 1{,}000 = 40{,}000 \text{ kg} \qquad 30 \times 1{,}500 = 45{,}000 \text{ kg}
$$

Total loss rises 12.5%, and 500 more hectares are needed.

> [!question] Faded step: import the shortfall  
> The district keeps low-input farming on only its original 1,000 ha and imports the rest. The imported rice is grown conventionally (4.5 t/ha, 40 kg N lost per ha).
>
> 1. How many tonnes are imported? ____
> 2. How much land grows them elsewhere? ____
> 3. What are the total land use and nitrogen loss? ____

> [!check]- Answer & Why
>
> 1. Local harvest is $1{,}000 \times 3.0 = 3{,}000$ t, so imports are **1,500 t**.
> 2. $1{,}500 \div 4.5 \approx$ **333 ha**.
> 3. Land is about **1,333 ha**. Nitrogen loss is $(1{,}000 \times 40 \times 0.75) + (333.3 \times 40) \approx$ **43,300 kg**, about 8% above the original 40,000 kg.
>
> **Why:** local fields look cleaner, but part of the production has moved. This is **displaced production (leakage)**. Transport effects are left out here.

#### Separating the ban from everything else

The before-and-after fall is not automatically the effect of the ban. The baseline you want is what would have happened **without** it.

| Competing explanation | How to check it |
| --- | --- |
| Bad weather | Compare rainfall and temperature with earlier seasons. |
| Less area planted | Look at yield and area separately. |
| Currency shortage or world prices | Ask whether farmers could have obtained fertilizer without the ban. |
| Events after the harvest | They cannot have caused a loss that had already happened. |

A study by World Bank economists, using satellite images and weather data, found that rice yields fell about 32% while cultivated area stayed unchanged, and that environmental conditions could not explain the decline. [aeaweb](https://www.aeaweb.org/conference/2024/program/paper/9ESZ74dF)

The same study also ran an economic simulation that raised the fertilizer price by the amount later observed. It produced only a 7.9% fall in rice yield, about a quarter of the observed drop. [aeaweb](https://www.aeaweb.org/conference/2024/program/paper/9ESZ74dF)

[Inference] These methods answer different questions. A higher average price is not the same as fertilizer being unavailable during critical weeks. The evidence strongly supports a large role for lost fertilizer, but the exact share caused by the ban alone is uncertain.

Harvest is also only part of food supply. A country short of rice can import it if it can pay, and Sri Lanka's currency shortage made that harder.

#### Misconception repair

**"Lower-input farming automatically lowers the total footprint."** It does not. A review of European studies found that organic farming often had lower nitrogen losses per hectare but higher ones per unit of product, with more land needed. It also used less energy. The result depends on which impact you measure and how much yield changes. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/22947228/)

**"So low-input methods are never worthwhile."** Also wrong. Where fields receive more fertilizer than crops can use, cutting the excess may cost little or no harvest. In a large Chinese programme, better management was accompanied by about 11% higher grain yields with 15–18% less nitrogen fertilizer. That was improved conventional farming, not organic farming. [altmetric](https://www.altmetric.com/details/34057916)

Legume rotations, better timing and careful placement can also reduce the need for purchased nitrogen. If water is the limiting factor instead, extra nitrogen may add little.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why a sudden fertilizer cut can reduce pollution per field yet raise total pollution for the food a country eats.

> [!check]- Answer & Why  
> Less fertilizer can reduce nitrogen lost from each hectare. It can also reduce the nitrogen reaching the crop, which lowers yield. Supplying the same food then needs more hectares, at home or abroad. Total pollution rises **if** the increase in land outweighs the reduction in loss per hectare.
>
> **Why the "if" matters:** the direction depends on the sizes of both changes.

> [!question] 2. A new case  
> A country's North suddenly loses synthetic fertilizer. Its South does not. Both have a dry season. Maize yield was 5 t/ha in both. It becomes 3.15 t/ha in the North and 4.5 t/ha in the South.
>
> After several years, well-managed northern low-input farms reach 4.2 t/ha. **Leaching** (nitrogen washing down below the roots) is 24 kg N/ha, against 30 for conventional farms.
>
> The country needs 1,000,000 t of maize.
>
> 1. Estimate the effect of the cut in the first season, and state your assumption.
> 2. Compare long-run land need and total leaching, if all the maize comes from one system or the other.
> 3. Is the low-input system better?

> [!check]- Answer & Why  
> **1.** Assume that without the cut, the North would have changed like the South, down 10% to 4.5 t/ha. The estimated effect is $4.5 - 3.15 = 1.35$ t/ha, or **30% of the expected yield**. The full 37% fall also includes the dry season. The estimate weakens if the regions differ in soil, rainfall or access to water.
>
> **2.**
>
|  | Conventional | Low-input |
| --- | --- | --- |
| Land needed | 200,000 ha | about 238,100 ha |
| Leaching per tonne | 6.0 kg N | about 5.7 kg N |
| Total leaching | 6,000 t N | about 5,714 t N |
>
> **3.** It is better on leaching, by about 5%, but needs about 19% more land. Whether that trade is worthwhile depends on what the extra 38,100 ha would otherwise be.
>
> **Why:** leaching per hectare fell 20% while yield fell only 16%, so this case goes the opposite way from the worked example. Also, the first-season 30% effect is not the long-run 16% gap.

### Retention Anchors

**Core primitives**

- **Organic and low-input:** organic excludes synthetic fertilizer by rule. Low-input means buying less, and may still include it.
- **Nitrogen supply limit:** harvest cannot exceed what the available nitrogen can build.
- **Transition shock and long-run gap:** the disruption of switching is separate from the lasting yield difference.

**Causal edges**

- Less available nitrogen → lower yield, when nitrogen is limiting.
- Lower yield with the same food required → more land, more imports, or less food per person.
- Impact per hectare ÷ yield → impact per tonne.

**Boundary conditions**

- Where nitrogen is heavily over-applied, cutting it may barely affect yield.
- One shock season does not measure long-run performance.
- A before-and-after change does not isolate one cause.
- A win on nitrogen does not settle land, energy or other impacts.
