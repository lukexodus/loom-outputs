## What was there before the field

### Advance Organizer

You can already work out how much land a harvest takes: land needed = demand ÷ yield. This unit asks the next question: **if one place grows less, where do the missing tonnes come from, and what was on that land before?**

This matters whenever someone says "we farm more gently now" or "we returned this farmland to nature." Both may be good choices, but you cannot judge them by looking only at the place that changed.

Two quick refreshers:

- **Supply networks (ch00.it07):** food reaches people through nodes and links, so a blocked link or chokepoint can leave people short even when the food exists.
- **Field or yield (ch01.it02):** extra harvest can come from more hectares (expansion) or from more tonnes on each hectare (intensification).

> [!question] Entry Prediction  
> A valley cuts its fertilizer use, and its harvest falls by a quarter. Buyers elsewhere still want the same amount of grain. What happens to the total harm to nature from growing that grain?
>
> A. It falls by about a quarter.  
> B. It stays exactly the same.  
> C. It could fall or rise, and the valley alone cannot tell you.
>
> Commit to a letter and one reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The valley may well benefit from using less fertilizer. But the buyers still want the missing grain. If it is grown on newly cleared land somewhere else, that land loses what it held before. To judge the change, you must count both places.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the valley and the frontier

All numbers in this unit's examples are invented to make the reasoning clear.

A valley farms 1,000 hectares of maize at 6 tonnes per hectare, so it grows 6,000 tonnes. It then uses much less nitrogen fertilizer (the main nutrient farmers add to help crops grow), and yield drops to 4.5 tonnes per hectare.

The valley now grows 4,500 tonnes. **1,500 tonnes are missing.**

Suppose, to keep things simple, that all of it is replaced by farmers in a distant frontier region. They clear forest and get 3 tonnes per hectare:

$$
\frac{1{,}500 \text{ t}}{3 \text{ t/ha}} = 500 \text{ ha of new field}
$$

Nobody in the valley cleared a tree. Yet 500 hectares of forest are gone, and they are gone because of a change in the valley.

#### Representational: how the message travels

Usually no one phones the frontier to ask for more maize. The message travels through **price**. Less grain for sale pushes the price up, and a higher price changes what buyers and farmers do.

```mermaid
flowchart TD
    A["Harvest falls in one region"] --> B["Less grain for sale"]
    B --> C["Price rises"]
    C --> D["Buyers use less"]
    C --> E["Farmers elsewhere grow more"]
    E --> F["Higher yield on existing fields"]
    E --> G["New fields are cleared"]
    G --> H["Habitat lost and stored carbon released"]
    B --> I["Stored grain is drawn down for a while"]
```

Three new ideas are in this picture:

- **Land-use change:** land switches from one use to another, such as forest to cropland, grassland to cropland, or cropland to housing.
- **Displaced production (leakage):** output that stops in one place gets produced somewhere else instead.
- **Habitat and stored carbon given up:** what the converted land was providing before, and no longer provides.

#### Abstract: the missing-tonnes ledger

This is a mass balance. Every missing tonne must be accounted for:

$$
\text{missing} = \text{less used} + \text{from storage} + \text{from higher yields} + \text{from new land}
$$

Then two results follow:

$$
\text{new land (ha)} = \frac{\text{tonnes from new land}}{\text{yield on new land (t/ha)}}
$$

$$
\text{leakage share} = \frac{\text{tonnes grown elsewhere instead}}{\text{tonnes lost here}}
$$

"Grown elsewhere" covers both higher yields and new land. Storage is left out because drawing it down grows nothing. It is also a stock, so it runs out if the shortfall continues.

### First-Principles Mechanism & Misconceptions

#### What the new land gives up

Land that has never been farmed is not empty.

**Habitat** is the living space a species needs for food, shelter and breeding. A ploughed field supports far fewer of the species that lived in the forest, wetland or natural grassland before it.

**Stored carbon** is carbon held in trunks, roots, dead plant matter and soil. It is a stock. Clearing starts a flow of that carbon into the air as carbon dioxide, a gas that warms the climate. Burning releases it quickly, while rotting and disturbed soil release it over years. Regrowing a forest can take many decades.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Cutaway comparing a forest that stores carbon in trees, roots and soil and shelters animals with a crop field on the same land that holds less carbon, while carbon rises into the air.](Attachments/ch01_it05_v1.jpg)
*Converting land trades what it held for what it now grows.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

#### Worked example: a fuller ledger

Return to the valley and its 1,500 missing tonnes. Now assume that over several years buyers use 300 t less, higher yields elsewhere supply 450 t, and new land supplies the rest at 3 t/ha. Storage has no lasting effect.

**Step 1: find the tonnes from new land.** The ledger must balance.

$$
1{,}500 - 300 - 450 = 750 \text{ t}
$$

**Step 2: turn tonnes into hectares.** Land is what gets converted, so divide by the new land's yield.

$$
750 \div 3 = 250 \text{ ha}
$$

**Step 3: find the leakage share.** This shows how much of the valley's cut simply moved.

$$
\frac{450 + 750}{1{,}500} = 0.8 = 80\%
$$

**Step 4: ask what was there.** Say each forest hectare held 200 t of carbon and ends up holding 60 t as a field. The difference is what gets released over time.

$$
(200 - 60) \times 250 = 35{,}000 \text{ t of carbon}
$$

**Step 5: state the verdict with its limits.** The valley's gain from using less fertilizer must now be weighed against 250 ha of lost forest. The ledger does not say the change was wrong. It says what has to be on both sides of the comparison.

#### Faded example: retiring rice land

A region stops farming 200 ha of rice land, which yielded 5 t/ha, and lets trees regrow. Buyers use less for 20% of the missing rice. Higher yields elsewhere supply 30%. New land, at 2.5 t/ha, supplies the rest.

> [!question] Your turn
>
> 1. How many tonnes are missing?
> 2. How many tonnes come from new land?
> 3. How many hectares are cleared?
> 4. What is the leakage share?
> 5. Total cropland area changes by how much? Is nature therefore unaffected?

> [!check]- Answer & Why
>
> 1. $200 \times 5 = 1{,}000$ t.
> 2. New land supplies $100\% - 20\% - 30\% = 50\%$, which is 500 t.
> 3. $500 \div 2.5 = 200$ ha.
> 4. $(300 + 500) \div 1{,}000 = 80\%$.
> 5. Total area changes by zero: 200 ha retired and 200 ha cleared. Nature is still affected. Old habitat and its stored carbon can be lost quickly, while the regrowing land may take decades to recover and may never hold the same species. Equal hectares do not mean an equal trade.

#### Refute and repair

> [!question] Predict  
> "Our country now grows 10,000 tonnes less of a crop, so the harm from farming that crop has dropped by 10,000 tonnes' worth." What must be true for this to hold?

> [!check]- Answer & Why  
> **Refuted as a general rule.** It holds only if nobody grows replacement tonnes, and if the land left behind causes no new harm. If buyers keep buying, some or most of the production can move. If it moves to lower-yield land, each tonne takes more hectares than before.
>
> **Repair:** "Production here fell by 10,000 t. Now trace how much is replaced, where, at what yield, and what that land held."

> [!question] Predict  
> "That grassland is not producing anything, so ploughing it costs nothing." What is being left out?

> [!check]- Answer & Why  
> **Refuted.** The grassland provides habitat and holds carbon, much of it in the soil. It may also feed grazing animals. Ploughing gives up some or all of these.
>
> **Repair:** "This land has no crop harvest now, but converting it still gives something up."

#### When the replacement changes

Leakage is not always large, and it is not always bad.

- **Yield does not fall:** if a farm was using far more fertilizer than its crop could use (deep into diminishing returns), trimming it may cost almost no harvest. Then there is little or nothing to replace.
- **Little spare land:** replacement may come more through higher prices, higher yields and people using less. Poorer buyers often cut back first.
- **Timing:** clearing and planting take seasons. Stored grain may hide the effect at first.
- **Evidence:** you rarely can tag a particular cleared hectare to a particular lost tonne. `[Inference]` The link is estimated from market behaviour, so treat exact figures with caution and compare against a baseline of what would have happened anyway.

### Contrasting Cases

#### Same drop, different endings

Each row starts with a region producing 1,000 t less.

| Case | What happens | Displaced? | New land |
| --- | --- | --- | --- |
| A | Demand holds, replaced at 2 t/ha on cleared land | Yes | 500 ha |
| B | Demand holds, replaced at 5 t/ha on cleared land | Yes | 200 ha |
| C | Demand holds, existing fields elsewhere raise yields | Yes | None |
| Non-example | Buyers want 1,000 t less, so farmers grow less | No | None |

A and B show how sensitive land needs are to yield. C is leakage without land-use change, although higher yields may need extra water or fertilizer, which have costs of their own. In the last row, no tonnes are missing.

#### A fertilizer episode

In 2021 Sri Lanka abruptly banned imports of chemical fertilizer. Rice harvests fell, the country imported more rice, and the ban was largely lifted later that year. Imports are displaced production in plain view: other fields grew that rice. The trade figures alone do not show whether any land was newly cleared for it. The country also faced a money crisis, so not every hardship that followed came from the ban.

#### "But ours is local"

A town replaces rice from a distant plain (5 t/ha) with rice from nearby hillsides (2 t/ha). For 1,000 t, the land needed rises from 200 ha to 500 ha. The trip is shorter, but if forest is cleared for those extra 300 ha, the carbon released may outweigh the transport saved. **Local can be better or worse for emissions**, depending on how and where the food is grown.

#### A price spike without a harvest collapse

In 2008 rice prices jumped even though the world harvest was large. Major exporters restricted sales and importers rushed to buy, including the Philippines. The problem lay mainly in **who could reach the rice**, and at what price.

So do not assume every shortage means too little was grown. Check the harvest, the storage, the trade links and what buyers can afford. Other price spikes have involved bad harvests, fuel and fertilizer costs, or crops used for fuel, often several at once.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, trace the chain from "a region harvests less" to "carbon is released somewhere else." Name at least one point where the chain can weaken or stop.

> [!check]- Answer & Why  
> Less grain for sale → higher price → farmers elsewhere respond → some clear new land → habitat is lost and stored carbon is released.
>
> It weakens if buyers use less, existing fields raise yields, or stored grain covers a short gap. It does not start if demand fell along with production.

> [!question] 2. Discrimination  
> Which one involves displaced production?
>
> A. A broken bridge delays harvested rice from reaching a city by two weeks.  
> B. Rice fields become housing, and people keep buying as much rice as before.  
> C. Farmers plant less of a crop because buyers no longer want it.

> [!check]- Answer & Why  
> **B.** Demand remains while local output falls, so the rice must come from elsewhere unless use or storage changes. It is also land-use change: cropland to housing.
>
> A is a reach problem, since the rice exists. C has no missing tonnes.

> [!question] 3. Novel transfer  
> A new subsidy moves 2,000 t of maize per year from food into fuel. Harvests at home are unchanged. A quarter of the missing food maize is never replaced. Half of the **replaced** amount comes from new land yielding 4 t/ha. How much land is converted, and what would you need to know before judging the policy?

> [!check]- Answer & Why  
> Replaced: $2{,}000 \times 0.75 = 1{,}500$ t. From new land: $750$ t. Land: $750 \div 4 = 187.5$ ha.
>
> The harvest did not fall, but tonnes still went missing from **food**. To judge the policy, you need to know what the converted land held, what fuel the maize replaces, and who ate less when prices rose. Real estimates of land cleared because of crop-based fuel vary widely.

> [!question] 4. Spiral link: supply networks  
> Floods cut the only road into a farming district. Food prices double in the nearby city, and an official proposes clearing forest to grow more. Evaluate the proposal.

> [!check]- Answer & Why  
> The evidence points to a blocked link at a chokepoint, not yet to a production failure. First check whether the district's harvest and storage are intact. If they are, restore the road or open a redundant route.
>
> Clearing forest would take too long to help now, would give up habitat and stored carbon, and its food might face the same blocked road.

### Retention Anchors

**Primitives**

- **Land-use change:** land switches from one use to another.
- **Displaced production (leakage):** output lost here is grown elsewhere.
- **Given up on conversion:** habitat, stored carbon and any earlier use such as grazing.

**Causal edges**

- Less harvest with the same demand → price pressure → some mix of less use and more growing elsewhere.
- Lower yield on new land → more hectares for the same tonnes.
- Clearing → habitat lost and carbon released, with recovery taking far longer than clearing.

**Refuted shortcuts**

- "Less here means that much less harm overall." Trace the missing tonnes first.
- "Lower-input farming is automatically gentler overall." Check what happens to yield.
- "Unfarmed land is free." Ask what it holds.
- "Local always means lower emissions." Check yield and land conversion too.
- "A shortage means we grew too little." Check reach and price.

**Carry this question:** *If not here, then where, and what was there before?*
