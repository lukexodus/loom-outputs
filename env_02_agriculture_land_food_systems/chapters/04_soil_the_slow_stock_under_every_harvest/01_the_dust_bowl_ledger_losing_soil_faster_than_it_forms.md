## The Dust Bowl ledger: losing soil faster than it forms

### Advance Organizer

You have tracked water and nitrogen moving through a field. Both need somewhere to be held, and that is the **soil**. This unit asks whether the field keeps its soil.

- **Bank-account refresher (ch00.it05):** a stock changes by what flows in minus what flows out.
- **Water-ledger refresher (ch02.it04):** rain either soaks into the root zone or leaves, for example as runoff over the surface.

The new stock is **topsoil**, the darker upper layer where most roots and much of the plant nutrients are. By the end you should be able to compare two fields and say which loses more in a storm or in a dry wind. Field numbers below are illustrative unless a source is named.

### Entry Prediction

> [!question] Commit before reading on
>
> 1. A field loses 1 cm of topsoil over a few bad years. The farmer then looks after it perfectly. Will nature rebuild that centimetre in about one season, 10 years, or a few hundred years?
> 2. Two sloping fields get the same downpour. One is freshly sown and bare, the other is under grass. Which loses more soil, and why?

> [!check]- Answer & Why
>
> 1. Usually **a few hundred years**. Soil often forms at less than 0.1 mm per year, and 10 mm at 0.05 mm per year takes 200 years.
> 2. **The bare field.** Raindrops hit its soil directly and knock grains loose, and the running water meets little to slow it.

### Intuition to Formalism

#### Concrete: a price spike, then bare ground

During the First World War, wheat prices were high. On the southern Great Plains of the United States, farmers cleared large areas of native grassland to sow wheat. This was **expansion**: more production by using more area. The clearing continued through the 1920s.

Around 1930 the wheat price collapsed, and drought began soon after. Crops failed and many fields were left with little on them. Strong winds lifted the dry, exposed soil. In May 1934 one storm carried Plains dust as far as New York and Washington. The period became known as the **Dust Bowl**.

Notice the competing explanations. Drought mattered, and wind mattered. But the grass that had protected the ground through earlier droughts was now gone over huge areas.

#### Three ideas you need

**1. Soil formation rate** is how fast new soil is made, usually in millimetres per year. Rock and other material under the soil slowly breaks down through water, chemical reactions, frost and roots. This is very slow.

To turn depth into weight, use volume = depth × area. A 1 mm layer over 1 hectare (10,000 m²) is 10 m³. A cubic metre of topsoil weighs roughly 1.3 t, so:

$$
1 \text{ mm of soil on } 1 \text{ ha} \approx 13 \text{ t}
$$

**2. Erosion** is soil being loosened and carried away.

- **By water:** raindrops knock grains loose, and runoff carries them downhill. Where runoff gathers, it cuts small channels (called *rills*) that can grow into large ditches (*gullies*).
- **By wind:** wind rolls and bounces grains along dry, bare ground. Each landing grain knocks others loose, and the finest dust can travel very far.

**3. Ground cover and slope** control how hard water and wind can work.

- **Ground cover** is whatever shields the surface: living leaves, or dead stalks such as the stubble left standing after harvest.
- **Slope** is steepness. A 5% slope drops 5 m over 100 m of horizontal distance.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Bare slope with splashing grains and muddy channelled runoff, beside a covered slope where leaves catch drops and water soaks in.](Attachments/ch04_it01_v1.jpg)
*Same rain and slope: cover takes the hit and slows the water.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, **bare soil** takes each **raindrop splash** and feeds the **muddy runoff**. **Ground cover** absorbs the hit and slows the flow, leaving more time for **water soaking in**.

#### Representational: the flows

```mermaid
flowchart LR
    R["Rock and material below"] -->|"formation: very slow"| S[("Topsoil stock")]
    I["Soil washed or blown in"] -->|"deposition"| S
    S -->|"erosion: can be fast"| O["Soil leaves the field"]
    RAIN["Heavy rain"] -->|"loosens and carries"| O
    WIND["Dry strong wind"] -->|"loosens and carries"| O
    SL["Steeper slope"] -->|"faster runoff"| O
    C["Ground cover"] -.->|"shields and slows: less loss"| O
```

#### Worked Example: the ledger for one hectare

**Given:** formation is 0.05 mm per year (a generous figure for many places). A bare-prone wheat field erodes 1.5 mm per year.

**Step 1. Find the net change**, because both flows act on the same stock.

$$
0.05 - 1.5 = -1.45 \text{ mm per year}
$$

**Step 2. Convert to weight**, because erosion is often reported in tonnes.

$$
1.45 \text{ mm/year} \times 13 \text{ t/ha per mm} \approx 19 \text{ t/ha per year}
$$

**Step 3. Apply the delay.** The yearly loss is about the thickness of a coin, so it is easy to miss. To lose 100 mm takes:

$$
100 \div 1.45 \approx 69 \text{ years}
$$

**Step 4. Compare with rebuilding**, because loss and recovery run at different speeds.

$$
100 \div 0.05 = 2{,}000 \text{ years}
$$

**Step 5. Change one thing.** Good cover cuts erosion to 0.1 mm per year. The net is now $-0.05$ mm per year, and losing 100 mm takes 2,000 years. The soil is still shrinking, but 29 times more slowly.

These rates are in a realistic range. A 2007 review by David Montgomery found middle values of roughly 1.5 mm per year for conventionally plowed fields and 0.02 mm per year for soil formation. Individual fields differ widely.

#### Faded Practice

> [!question] Your turn  
> A hillside field forms soil at 0.04 mm per year and erodes at 0.84 mm per year. Find:  
> (a) the net change in mm per year, (b) the net loss in t/ha per year, (c) the years needed to lose 40 mm, (d) the years needed to re-form 40 mm if erosion stopped completely.

> [!check]- Answer & Why  
> (a) $0.04 - 0.84 = -0.8$ mm per year. Inflow minus outflow.  
> (b) $0.8 \times 13 = 10.4$ t/ha per year.  
> (c) $40 \div 0.8 = 50$ years.  
> (d) $40 \div 0.04 = 1{,}000$ years. Recovery uses only the formation rate, which is why it takes 20 times as long as the loss.

#### Abstract: the invariant rule

$$
\text{change in soil} = \text{formed} + \text{deposited} - \text{eroded}
$$

To predict erosion, ask in this order:

1. **What is the carrier**, water or wind?
2. **How exposed is the surface?**
3. **What makes that carrier stronger here?**

| Factor | Heavy rain | Dry wind |
| --- | --- | --- |
| Little ground cover | Much more loss | Much more loss |
| Steeper or longer slope | More loss: water speeds up or gathers | Usually matters much less, though exposed hilltops catch more wind |
| Long open stretch with no barriers | Matters mainly if the ground slopes | More loss: more grains get moving |
| Surface condition | Worse if water cannot soak in fast enough | Worse if dry and loose |

### First-Principles Mechanism & Misconceptions

#### Why loss can outrun formation

Forming soil means **breaking down solid material**, mostly underneath the soil you already have. Eroding soil only means **moving grains that are already loose** at the top. The second job is far quicker.

Cover works because it takes the energy first. A leaf or stalk receives the raindrop's impact, and stems slow water and air near the ground. Roots also help hold soil in place.

#### What a thinner soil does to the harvest

- **Less water storage.** If each 10 cm of soil holds 15 mm of plant-available water, losing 10 cm removes that 15 mm, unless the layer below can replace it.
- **Nutrients leave too.** Eroded topsoil carries nitrogen and phosphorus into ditches and streams.
- **The damage can be hidden.** Extra fertilizer or good rain may keep yields up for years while the stock keeps shrinking.

This also shows why "lower input" does not automatically mean lower harm. A badly underfed crop may grow thin and leave more ground exposed. If its yield is lower, meeting the same demand also needs more land. Using less fertilizer can be right, but you have to check what happens to cover, yield and area.

#### Boundary conditions

- **Soil lost here may land elsewhere.** Downhill fields and river flood plains can gain soil. That is deposition, not fast formation.
- **Averages hide big events.** A few violent storms can cause much of the loss over many years.
- **Rates vary.** Rainfall, soil texture, rock type and farming all change them. Do not apply one figure to every field.

#### Misconception: "Lost topsoil grows back within a few seasons"

> [!question] Predict  
> A storm strips an average of 5 mm from a field. The farmer adds fertilizer, and the next three harvests are normal. Has the soil grown back?

> [!check]- Answer & Why  
> **No.** At 0.05 mm per year, 5 mm takes about 100 years to form. Three seasons would add about 0.15 mm. The normal harvests show that nutrients, water and remaining depth were enough for now. They do not measure the soil stock.

**Refute:** crops regrow each season, but the mineral material they stand in does not.

**Repair:** judge soil by comparing **loss rate with formation rate**, not by how green the next crop looks. Fertilizer replaces some nutrients, not lost depth.

### Contrasting Cases

| Case | Conditions | Main risk | Why |
| --- | --- | --- | --- |
| **A. Bare hillside** | 8% slope, just sown, thunderstorm | High water erosion | Exposed grains and fast runoff |
| **B. Grass hillside** | Same slope and storm | Much lower water erosion | Only cover changed |
| **C. Open plain** | Flat, bare, dry fine sand, strong wind | High wind erosion | Loose grains with a long open run |
| **D. Same plain, protected** | Standing stubble and tree rows | Much lower wind erosion | Wind is slowed at the surface |
| **Non-example** | Rain carries dissolved nitrogen down below the roots | This is leaching, not erosion | A nutrient leaves, but the soil grains stay |

Case C shows that a flat field is not automatically safe. A is dangerous mainly in the storm, while C is dangerous mainly in the wind.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why ground cover reduces both water and wind erosion.

> [!check]- Answer & Why  
> Cover shields grains from direct impact and slows moving water or air near the surface. Less force means fewer grains are loosened and less can be carried. Roots add some holding power. A complete answer names **protection** and **slowing**, not just "plants hold soil".

> [!question] 2. Discrimination  
> Which field is most at risk in a downpour, and which in a dry gale?
>
> - F1: 10% slope, bare, recently sown
> - F2: 10% slope, dense pasture
> - F3: flat, bare, dry fine sand, 800 m of open ground upwind
> - F4: flat, same sand, standing stubble, tree rows every 150 m

> [!check]- Answer & Why  
> **Downpour: F1.** It combines exposure with a slope that speeds runoff. **Dry gale: F3.** It is bare, loose and dry with a long open run. F2 shows that slope alone does not settle the answer, and F4 shows that sandy soil alone does not either.

> [!question] 3. Novel transfer  
> Wheat prices spike. A ministry proposes paying farmers to sow dry hill pasture. It says: "A five-year trial kept yields steady, and any lost soil grows back by next season." The trial measured erosion of 12 t/ha per year. Assume formation of 0.65 t/ha per year. Evaluate the claim over 20 years.

> [!check]- Answer & Why  
> **Ledger:** $12 - 0.65 = 11.35$ t/ha lost per year. Over 20 years that is 227 t/ha, or about 17.5 mm ($227 \div 13$). Re-forming it at 0.05 mm per year takes about 350 years.
>
> **The claim:** regrowth by next season is false. Steady yields over five years do not show that the soil stock is steady.
>
> **Trade-off:** the extra wheat is a real benefit during a price spike. Refusing the plan may shift planting elsewhere (leakage). Better questions are whether flatter cropland could supply it, whether cover could cut losses enough, and which slopes should stay in grass. A one-off price spike can lead to soil loss that lasts far longer than the high price.

> [!question] 4. Spiral link: two ledgers, one storm  
> In a 40 mm storm, 15 mm runs off a bare field and 5 mm runs off a covered one. How much more water does the covered field keep from running off, per hectare? What does this mean for soil? (1 mm on 1 ha = 10 m³.)

> [!check]- Answer & Why  
> $15 - 5 = 10$ mm, which is **100 m³ per hectare**. In the water ledger, less runoff leaves more water to soak in, though some may later evaporate or drain below the roots. In the soil ledger, less and slower runoff generally carries less soil. One change, cover, improves both outflows.

### Retention Anchors

**Primitives**

- **Formation rate:** how fast soil is made, often under 0.1 mm per year.
- **Erosion:** water or wind loosens soil and carries it away.
- **Cover and slope:** cover shields and slows; slope speeds runoff.
- **Handy conversion:** 1 mm on 1 ha ≈ 13 t.

**Causal edges**

- Less cover → more exposed grains → more water and wind erosion.
- Steeper slope → faster runoff → more water erosion.
- Dry, loose, open ground → more wind erosion.
- Erosion greater than formation plus deposition → shrinking soil stock → less room for water and nutrients.

**Refuted**

- "Topsoil grows back in a few seasons." Often, centimetres take centuries.
- "A good harvest proves the soil is fine." Fertilizer and weather can hide a shrinking stock.
- "Flat land cannot erode badly." Bare, dry flat land can lose a great deal to wind.
