## Same extra harvest: more field, or more from each field

### Advance Organizer

**Where you are:** Chapter 1, *Land and Yield: Every Harvest Takes Up Ground*.

**What you bring:** A **rate** is an amount per something, such as kilograms per person. A **hectare** (ha) is 10,000 m² of ground, and 1 mm of water spread over 1 ha is 10 m³.

**The problem this solves:** Maize prices jump, and someone says, "We need more maize, so we must plough more land." By the end of this unit you can test that sentence with one line of arithmetic, then ask what each alternative would use up.

> [!question] Entry Prediction  
> A village harvests 400 tonnes of maize from 100 ha. Next year it wants 500 tonnes. What is the **smallest** number of extra hectares it must farm?
>
> A) 25 ha B) 100 ha C) Possibly none
>
> Commit to an answer, and a reason, before opening the box.

> [!check]- Answer & Why  
> **C.** If each hectare gives more grain, the same 100 ha can supply 500 tonnes.
>
> **A** is right only if each hectare keeps giving what it gave before, and any new ground is just as good.
>
> **B** treats the extra 100 *tonnes* as 100 *hectares*. Tonnes measure grain and hectares measure ground, so you need a rate to get from one to the other.

### Concrete-to-Abstract Model

#### Start with the field

The village gets 400 tonnes from 100 ha. Share the harvest equally across the ground, and each hectare supplied 4 tonnes.

That number is the **yield**: the amount harvested from each hectare, here written in tonnes per hectare (t/ha). The total harvest, in tonnes, is the **production**.

$$
\text{yield} = \frac{\text{production}}{\text{area harvested}} = \frac{400 \text{ t}}{100 \text{ ha}} = 4 \text{ t/ha}
$$

Multiply both sides by the area:

$$
\text{production} = \text{yield} \times \text{area}
$$

Check the units: $\text{t/ha} \times \text{ha} = \text{t}$.

This follows from what yield *means*, so it holds for every harvest. It does not tell you *why* a yield is high or low.

#### Two levers

Because production has two factors, there are two deliberate ways to raise it:

- **Expansion:** farm more hectares.
- **Intensification:** get more from the same hectares, for example with more water, more fertilizer, better seed or better-timed work.

```mermaid
flowchart LR
    E["Expansion"] -->|raises| A["Area (ha)"]
    I["Intensification"] -->|raises| Y["Yield (t/ha)"]
    W["Weather and pests"] -->|raise or lower| Y
    A --> P["Production (t)"]
    Y --> P
    E -.->|uses up| G["More ground, plus inputs on it"]
    I -.->|uses up| M["More inputs or skill on the same ground"]
```

**Inputs** are the things a farmer puts in: seed, water, fertilizer and work. Notice the weather arrow. A good rainy season can raise yield with nobody intensifying anything.

**What never changes:** any change in production comes from a change in area, in yield, or both.

#### See the ground each route takes

In the picture, both landscapes deliver the **same total harvest**. The **compact high-yield fields** leave more **standing forest**. The **sprawling low-yield fields** have spread onto **cleared forest ground**.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Two same-sized landscapes with equal piles of harvested maize. On the left, dense fields fill two thirds of the land and forest fills one third. On the right, thinner fields fill five sixths of the land, leaving a narrow band of forest.](Attachments/ch01_it02_v1.jpg)
*Equal harvests, unequal ground: higher yield fits the same grain onto fewer hectares.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

The picture shows only ground. It hides any extra water or fertilizer used on the compact fields. Also, new fields do not always come from forest; they may come from pasture or other land.

### Worked → Faded Practice + Misconception Repair

#### Worked example: two routes to 100 extra tonnes

The numbers here are invented for practice. The village farms 100 ha at 4 t/ha, relying on rain alone. It applies 80 kg of **nitrogen** per hectare as fertilizer (nitrogen is a nutrient plants need to grow). It wants 500 tonnes.

**Step 1. Set the baseline.** $4 \times 100 = 400$ t.  
*Why:* "extra" has no meaning without a starting point.

**Step 2. Find the gap.** $500 - 400 = 100$ t.

**Step 3. Expansion: hold yield at 4 and solve for area.**  
$500 = 4 \times \text{area}$, so area $= 125$ ha, which is **25 ha more**.  
*Why:* with yield fixed, area is the only unknown. This assumes the new ground is as good as the old.

**Step 4. Intensification: hold area at 100 and solve for yield.**  
$500 = \text{yield} \times 100$, so yield $= 5$ t/ha, which is **1 t/ha more**.

**Step 5. Name what each route uses up.**  
*Why:* equal tonnes do not mean equal costs.

- The new 25 ha need the usual nitrogen: $25 \times 80 = 2{,}000$ kg.
- Suppose reaching 5 t/ha takes 40 kg more nitrogen on every hectare: $100 \times 40 = 4{,}000$ kg.
- Suppose it also takes 200 mm of **irrigation** (watering on purpose): $200 \times 10 \times 100 = 200{,}000$ m³.

| Route to 500 t | Area | Yield | Extra ground | Extra nitrogen | Extra irrigation water |
| --- | --- | --- | --- | --- | --- |
| Expansion | 125 ha | 4 t/ha | 25 ha | 2,000 kg | 0 m³ |
| Intensification | 100 ha | 5 t/ha | 0 ha | 4,000 kg | 200,000 m³ |

Intensification saved ground but used more nitrogen and water. Expansion also needs more seed and work for its 25 new hectares.

Why add water *and* nitrogen? If water is the **bottleneck** (the shortage holding growth back), extra fertilizer alone may do little. Even with enough water, **diminishing returns** apply: beyond some point, each further dose of fertilizer adds less grain than the one before.

> [!question] Quick check: poorer new ground  
> The new land yields only 2.5 t/ha. How many new hectares does expansion need, and what happens to the village's average yield?

> [!check]- Answer & Why  
> The gap is 100 t, so new area $= 100 / 2.5 = 40$ ha, not 25 ha.
>
> Average yield becomes $500 / 140 \approx 3.6$ t/ha. It falls even though the old fields perform as before, because the average now includes weaker ground. "Just as good as the old land" is an assumption you should always check.

#### Faded practice

A district grows rice on 200 ha at 3 t/ha. It wants 750 tonnes. Each hectare now receives 60 kg of nitrogen and 40 days of work. The figures are again invented.

- **Expansion:** new ground yields 3 t/ha and gets the same inputs per hectare.
- **Intensification:** better-timed planting and weeding reach the target on the old land, using 15 more days of work per hectare and no extra nitrogen.

**Step 1 (done for you):** baseline $= 3 \times 200 = 600$ t, so the gap is 150 t.

> [!question] Your steps 2 to 4  
> 2. What area does expansion need?  
> 3. What yield does intensification need?  
> 4. What extra ground, nitrogen and work does each route use?

> [!check]- Answer & Why  
> **Step 2:** $750 / 3 = 250$ ha, so 50 ha more. Yield is held fixed, so area must move.
>
> **Step 3:** $750 / 200 = 3.75$ t/ha. Area is held fixed, so yield must move.
>
> **Step 4:**
>
| Route | Extra ground | Extra nitrogen | Extra work |
| --- | --- | --- | --- |
| Expansion | 50 ha | 3,000 kg | 2,000 days |
| Intensification | 0 ha | 0 kg | 3,000 days |
>
> Intensification does not always mean more fertilizer. Here it means more work and better timing. Whether that is the better bargain depends on what is scarce: ground, fertilizer or workers.
>
> A larger harvest does carry more nutrients off the field. By mass balance, the soil's stock runs down over the years unless enough is put back.

#### Misconception repair

> **"Growing more food always means farming more land."**

It is tempting because, if a farmer's yield stays fixed, more land is the only lever. The identity shows that yield is a second one.

The world record shows it being used. From 1961 to 2023, cereal production grew about 3.5-fold. Cereal land did increase, but higher yields delivered most of the growth. That is a world total, and countries differ. Brazil, for example, combined higher yields with more farmed land. [ourworldindata](https://ourworldindata.org/data-insights/global-cereal-production-has-grown-much-faster-than-population-in-the-last-half-century)[ourworldindata](https://ourworldindata.org/yields-vs-land-use-how-has-the-world-produced-enough-food-for-a-growing-population)

Do not swing to the opposite error, "higher yields mean less land gets farmed." The identity shows what is *possible*, not what people will choose. During a price spike, the extra revenue may make it worthwhile to buy more fertilizer **and** plough more ground.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the model  
> Why can no harvest ever contradict "production = yield × area"? Why can the identity still not tell a village which route to take?

> [!check]- Answer & Why  
> Yield is *defined* as production divided by area harvested. Multiplying it by area must give production back.
>
> The identity says which combinations of yield and area reach a target. It says nothing about the water, fertilizer, work or ground needed to get there, or which of these is scarce. You need facts about the actual place for that.

> [!question] 2. Test a headline  
> "Country X's wheat harvest is up 12%, so its farmers must have ploughed more land." Last year: 2.00 million ha produced 6.00 million tonnes. This year: 1.92 million ha produced 6.72 million tonnes. Judge the claim. Then give two competing explanations for what did change.

> [!check]- Answer & Why  
> The claim is **false**. Area fell by 4%. Yield rose from $6.00 / 2.00 = 3.0$ to $6.72 / 1.92 = 3.5$ t/ha.
>
> Possible explanations include intensification (more inputs or better seed) and better weather or fewer pests. The poorest fields dropping out of use could also raise the average. These figures cannot separate the explanations. You would want data on rainfall, input use and which fields were left unplanted.

> [!question] 3. Test a leaflet  
> "Our method uses 30% less fertilizer per hectare, so switching cuts fertilizer use by 30%." A district now farms 80 ha at 5 t/ha, using 100 kg of nitrogen per hectare. The new method uses 70 kg per hectare and yields 4 t/ha. The district must keep the same harvest, and new ground performs like the old under each method. What really happens? What if the new yield were 3 t/ha?

> [!check]- Answer & Why  
> The harvest to keep is $5 \times 80 = 400$ t. Nitrogen used now is $80 \times 100 = 8{,}000$ kg.
>
> **At 4 t/ha:** area $= 400 / 4 = 100$ ha, and nitrogen $= 100 \times 70 = 7{,}000$ kg. The total saving is **12.5%**, not 30%, and it takes **20 ha more ground**.
>
> **At 3 t/ha:** area $\approx 133$ ha, and nitrogen $\approx 9{,}333$ kg. That is about **17% more** nitrogen than now.
>
> The leaflet's error is moving from "per hectare" to "in total" without checking whether the number of hectares changes. Using less per hectare *can* save a lot, especially if yield holds up. It does not do so automatically.

### Retention Anchors

**Core primitives**

- **Yield:** harvest per hectare, a rate (t/ha).
- **Production:** yield × area harvested.
- **Expansion:** more area.
- **Intensification:** more from the same ground through deliberate changes.

**Causal edges**

- More area, at the same average yield → more production, using more ground and the inputs applied to it.
- Higher yield on the same area → more production, often using more water, fertilizer, work or skill.
- Lower yield with the same harvest target → more area needed.

**Boundary conditions**

- New ground may yield more or less than old ground.
- Weather and pests change yield too.
- Harvested area counts a field twice if it is harvested twice. Adding a second harvest is a way to get more per year from the same ground.
- Production is what gets harvested, not necessarily what reaches buyers.
- A tonne of one crop need not supply the same food energy or protein as a tonne of another.

**One question to carry forward:** *Where do the extra tonnes come from, and what does that route use up?*

Sources:

- [Our World in Data: Global cereal production has grown much faster than population](https://ourworldindata.org/data-insights/global-cereal-production-has-grown-much-faster-than-population-in-the-last-half-century)
- [Our World in Data: Yields vs. land use](https://ourworldindata.org/yields-vs-land-use-how-has-the-world-produced-enough-food-for-a-growing-population)
