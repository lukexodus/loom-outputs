## Organic matter: the soil's sponge and pantry

### Advance Organizer

In 2021–2022, world nitrogen fertilizer prices more than doubled, driven partly by costly natural gas. Many farmers applied less. How much a field suffered from such a cut depended partly on what its soil could supply by itself.

**Where this sits:** you have the water bucket, crop nitrogen, and erosion by water. This unit connects all three through one small part of the soil, usually only a few percent of its weight.

**Problem it solves:** when someone claims a farm practice will "save water", "replace fertilizer" or "stop erosion", you can trace whether it could, and by roughly how much.

Two refreshers:

- **Texture and the bucket:** sand, silt and clay proportions set the pore sizes, which set how much plant-available water a soil can hold.
- **Crop nitrogen:** it can come from decaying organic matter (mineralisation), bacteria on legume roots, or synthetic fertilizer.

> [!question] Entry Prediction  
> Two neighbouring fields have the same loam texture, slope, crop and rain. Field A's soil is 4% organic matter by weight. Field B's is 1.5%. Fertilizer becomes expensive, so both farmers apply half as much. Then a heavy storm arrives.
>
> 1. Which field loses more water as runoff?
> 2. Which crop is likely to yellow first from nitrogen shortage?
> 3. If soil is only grit that holds roots up, what would you expect instead?
>
> Write down your answers before opening the box.

> [!check]- Answer & Why
>
> 1. **Field B**, most likely. Its surface clumps break apart more easily under raindrops, which seals the gaps that let water in.
> 2. **Field B**. It has a smaller store of organic matter, so less nitrogen is released from it each season.
> 3. **No difference**, because both have the same mineral grains. Real fields with equal texture can behave very differently, so the grains are not the whole story.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a lump in a glass

Take a dry, pea-to-marble-sized lump of soil from each field and lower each into a glass of still water. Typically the lump rich in organic matter holds its shape much longer. The poor one falls apart into cloudy mud. Something is gluing the first lump together.

#### What is in the glue

**Soil organic matter** is the part of soil that is alive or was once alive: living organisms, dead roots and leaves, manure, and dark, partly rotted material.

**Decomposers** are the living things that feed on the dead material: bacteria, fungi, earthworms and many small animals. As they feed, they do four things:

- burn some of it for energy, releasing carbon dioxide into the air;
- release spare nitrogen in forms that roots can take up (mineralisation);
- leave sticky substances and fine fungal threads that bind grains together;
- in the case of larger animals such as earthworms, dig burrows.

#### Crumbs and channels

**Crumb structure** means mineral grains and organic matter clumped into small crumbs. Fine pores *inside* a crumb hold water. Wider gaps *between* crumbs, plus **channels** left by worms and old roots, let water and air move down.

In the picture below, compare the crumbed soil, where water soaks in through channels, with the loose grains that form a surface crust and send soil away in runoff.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Left soil has crumbs and channels, and rain soaks downward. Right soil has a sealed surface crust, and muddy water runs off downhill.](Attachments/ch04_it02_v1.jpg)
*Same rain, same slope: surface structure decides how much water gets in.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

#### Representational: one stock, several effects

```mermaid
flowchart TD
    IN["Inflow: roots, residues, manure, compost"] --> OM[("Stock: soil organic matter")]
    OM -->|"food for"| DEC["Decomposers"]
    DEC -->|"outflow"| CO2["Carbon dioxide to air"]
    DEC -->|"release"| N["Plant-usable nitrogen"]
    DEC -->|"glues, threads, burrows"| CR["Crumbs and channels"]
    CR --> W["More water enters and is held"]
    CR --> E["Less soil washed away"]
    N --> G["Crop growth"]
    W --> G
    G -->|"reinforcing loop"| IN
    E -->|"protects"| OM
```

#### Abstract: the invariant rule

$$
\text{change in organic matter} = \text{additions} - (\text{decomposed} + \text{washed or blown away})
$$

When the stock **rises**, expect better water entry, somewhat more water storage, a larger yearly nitrogen release and more resistance to erosion. When it **falls**, expect the reverse.

#### Worked Example 1: the pantry

**Question:** how much nitrogen does a soil with 3% organic matter release per hectare per year?

**Assumptions:** the top 15 cm of one hectare weighs about 2,000 t. Organic matter is about 5% nitrogen. We take 2% of that nitrogen as released each year, the middle of a 1% to 3% range that shifts with moisture, temperature and the kind of organic matter. [extension.oregonstate.edu](https://extension.oregonstate.edu/sites/default/files/documents/em9281.pdf)

1. **Size the organic matter stock**, because only this part holds the pantry:

   $$
   2{,}000 \text{ t soil} \times 0.03 = 60 \text{ t organic matter}
   $$
2. **Find the nitrogen locked inside it**, because crops need the nitrogen, not the whole 60 t:

   $$
   60 \text{ t} \times 0.05 = 3 \text{ t N} = 3{,}000 \text{ kg N}
   $$
3. **Take the yearly release**, because most of the nitrogen stays locked in any one year:

   $$
   3{,}000 \text{ kg N} \times 0.02 = 60 \text{ kg N per hectare per year}
   $$

**Meaning:** at 2% organic matter the same steps give 40 kg. Losing one percentage point costs about 20 kg of nitrogen per hectare every year under these assumptions.

#### Worked Example 2: the sponge

**Question:** a loam gains 1 percentage point of organic **carbon** in its top 300 mm. How much extra plant-available water can it store?

Organic matter is a bit over half carbon, so this is a large gain of about 1.7 points of organic matter.

1. **Use the measured average.** Pooled studies find that this gain adds about 1.16 mm of available water per 100 mm of soil. [agris.fao.org](https://agris.fao.org/search/en/records/65df2f3a63b8185d9cab777b)
2. **Scale to the depth**, because 300 mm is three layers of 100 mm:

   $$
   1.16 \times 3 \approx 3.5 \text{ mm}
   $$
3. **Compare with demand**, assuming the crop uses 5 mm a day in hot weather:

   $$
   3.5 \text{ mm} \div 5 \text{ mm per day} = 0.7 \text{ days}
   $$

**Meaning:** the extra *storage* is real but small. The sponge can be oversold.

**Now compare water entry** (illustrative numbers). In a 40 mm storm on soil with room to store it, a crumbed field sheds 5 mm and a crusted field sheds 20 mm. The crumbed field keeps 15 mm more, or three days of crop water use. In this case, getting water *in* matters more than the added storage.

#### Faded Example: your turn

> [!question] A field slips from 4% to 2.5% organic matter  
> Use the same assumptions as Worked Example 1. The first two steps are done:
>
> 1. Before: $2{,}000 \times 0.04 = 80$ t organic matter
> 2. After: $2{,}000 \times 0.025 = 50$ t organic matter
>
> Now find (3) the nitrogen in each stock, (4) the yearly release from each, and (5) the least amount of urea, a fertilizer that is 46% nitrogen, needed to supply the lost amount.

> [!check]- Answer & Why  
> 3. $80 \times 0.05 = 4$ t, or 4,000 kg N. $50 \times 0.05 = 2.5$ t, or 2,500 kg N.  
> 4. $4{,}000 \times 0.02 = 80$ kg N per year. $2{,}500 \times 0.02 = 50$ kg. The loss is **30 kg N per hectare per year**.  
> 5. $30 \div 0.46 \approx 65$ kg urea per hectare per year.
>
> **Why "least":** crops capture only part of applied nitrogen, since some leaches or escapes to air. Replacing 30 kg in the crop's reach would usually take more than 65 kg of urea. Urea alone also does not directly restore the lost crumbs.

### First-Principles Mechanism & Misconceptions

#### Why it holds water and resists erosion

- **Entry:** raindrops hammer bare soil. Weak crumbs shatter, and the fine pieces plug surface gaps into a crust. Water then runs off. Stable crumbs keep the gaps open.
- **Storage:** organic matter and crumbing add pores that hold water against drainage but still let roots take it. The effect on plant-available water is usually larger in sandy soils than in clays. [agris.fao.org](https://agris.fao.org/search/en/records/65df2f3a63b8185d9cab777b)
- **Erosion:** a crumb is heavier and harder to carry than its separate fine grains, and less runoff means less force to carry anything.

#### Why losses can feed themselves

The topsoil is usually richest in organic matter, and erosion removes it first. Crumbs weaken, runoff rises and more topsoil leaves. Less water and nitrogen also mean less crop growth, so fewer roots and residues go back. This is a reinforcing feedback loop with a long delay: damage or recovery can take years to show clearly.

#### Misconception: "Soil is inert grit that only holds roots up"

> [!question] Predict  
> Plants can be grown in washed sand if water and every nutrient are supplied again and again. Does that show field soil is only a root holder?

> [!check]- Answer & Why  
> **Refute:** it shows plants need water and nutrients, which a grower *can* deliver by hand. In washed sand, the grower does the storing and timing. In a field, rain and fertilizer arrive in bursts, and the soil must hold them and release them between supplies. Soil organic matter and decomposers also release nitrogen and build crumbs, which clean sand does not do on its own.
>
> **Repair:** soil is a living, porous **store-and-release system**. Its mineral grains set much of the framework, and organic matter and living things change how that framework behaves.

#### Boundary conditions

- **The pantry must be restocked.** Harvests carry nitrogen away. If additions and fixation do not cover removals and losses, the soil is being mined.
- **Texture still matters.** Organic matter does not turn sand into loam.
- **Release is not on command.** Warmth and moisture drive decomposers, so supply may not match the crop's peak demand.
- **Climate sets the pace.** Warm, moist conditions, common in the tropics, speed decomposition and can make the stock harder to build.
- **Imported compost comes from somewhere.** Moving it may enrich one field while drawing nutrients from another.
- **Soil is not distribution.** Better soil can support production, but it cannot by itself move food past a blocked road or make it affordable.

### Contrasting Cases

| Case | What changes | Water | Nitrogen | Erosion |
| --- | --- | --- | --- | --- |
| **A. Sandy field** gets compost every season for years | Stock likely rises if additions exceed losses | Storage and crumbing improve; still sandy | Release grows gradually | Likely less |
| **B. Sloping loam** has residues removed every harvest and left bare | Inflow shrinks, surface exposed | More runoff | Release declines over time | Likely more |
| **Non-example: urea only** on a field | Nitrogen added directly | No immediate change in crumbs | Quick supply this season | No direct protection |

Urea can still help indirectly: a bigger crop leaves more roots and residue, *if* they stay in the field.

#### Does using less fertilizer always help nature?

Suppose a region needs 100 t of grain. Farmers stop fertilizer without replacing the nitrogen, and over several years yield falls from 4 to 2.5 t per hectare (illustrative).

|  | Before | After |
| --- | --- | --- |
| Land needed (demand ÷ yield) | $100 \div 4 = 25$ ha | $100 \div 2.5 = 40$ ha |

The extra 15 ha may come from habitat, or from farms elsewhere. Lower input per hectare has **not** automatically meant a smaller total footprint. The answer could differ if legumes or other nitrogen sources kept yields up.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain the chain from "decomposers feed on residue" to "less soil washes off a slope". Then name the second thing decomposers supply to the crop.

> [!check]- Answer & Why  
> Feeding produces sticky substances, fungal threads and burrows. These build stable crumbs and channels. Crumbs resist raindrops, so the surface seals less, more water soaks in, less runs off and less soil is carried away. The second supply is **plant-usable nitrogen** from mineralisation.
>
> **Why it matters:** the same living activity serves both the sponge and the pantry.

> [!question] 2. Discrimination  
> Which action most directly adds to the organic matter stock: (a) applying urea, (b) returning rice straw to the field, (c) burning the straw, (d) adding sand?

> [!check]- Answer & Why  
> **(b)**. Straw is an organic inflow. (a) adds nitrogen but little organic material. (c) sends most of the straw's carbon into the air. (d) changes texture, not organic matter.
>
> Returning straw does not mean all of it stays: decomposers release much of its carbon as carbon dioxide.

> [!question] 3. Novel transfer  
> A campaign says: "Pay farmers to add compost this year. Next season we can stop importing fertilizer, and the city's rice shortage will end." The shortage began when a flood cut the main road. Evaluate the claim.

> [!check]- Answer & Why
>
> - **Timing:** organic matter is a slow stock, so one season is unlikely to transform it.
> - **Nitrogen budget:** check how much nitrogen the compost supplies in that season against what the crop removes. Only part of it is released at once.
> - **Source:** check where enough compost would come from and what that place gives up.
> - **Cause:** a cut road is a distribution failure at a chokepoint. Restore it or use a redundant route.
>
> **Verdict:** compost may be worthwhile for soil over several years, but this evidence supports neither promise.

> [!question] 4. Spiral link: bucket and nitrogen  
> A sandy field grows a legume cover crop between harvests and keeps its residue. Predict the effect on nitrogen, organic matter, erosion and texture.

> [!check]- Answer & Why
>
> - **Nitrogen:** bacteria on the legume roots fix nitrogen from the air, and some becomes available as the residue decomposes.
> - **Organic matter:** roots and residue add to the inflow, so the stock can rise over time if this exceeds losses.
> - **Erosion:** ground cover shields the surface from raindrops.
> - **Texture:** essentially unchanged by the cover crop. The bucket may improve a little, but the soil remains sandy.
>
> **Check before recommending it:** the cover crop also uses water, which can matter in a dry season.

### Retention Anchors

**Primitives**

- **Soil organic matter:** living and once-living material in soil; a slow stock.
- **Decomposers:** organisms that consume dead material, release nutrients and help build structure.
- **Crumbs and channels:** clumped grains and passages that hold water and let it move.

**Causal edges**

- Additions greater than losses → stock rises.
- Decomposers → nitrogen release, glues and burrows.
- Stable crumbs → more water entry → less runoff → less erosion.
- Lost topsoil → less organic matter → weaker crumbs → more loss.

**Refuted**

- "Soil is only inert grit": it stores, releases and changes with living activity.
- "Organic matter is a giant sponge": its gain in storage is often modest.
- "The soil pantry replaces fertilizer forever": removed nitrogen must be replaced.
- "Less input always means less footprint": lower yields can require more land.
