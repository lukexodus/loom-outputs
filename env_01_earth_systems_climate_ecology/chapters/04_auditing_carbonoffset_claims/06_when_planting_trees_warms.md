## When Planting Trees Warms

### Advance Organizer

**Where you are.** You are auditing carbon-offset claims. You can already count the carbon a forest stores. This unit adds the item that a carbon count leaves out: **sunlight**.

**What you bring:**

- **Albedo** is the share of sunlight a surface reflects, and reflected light never heats.
- **Forcing** is the size of a nudge to Earth's energy balance in W/m², as judged from space (positive warms, negative cools).
- **Counting carbon in trees** turns sample plots into tonnes per hectare, and carbon × 44/12 gives CO₂.

**The problem.** An environmental impact assessment says:

> "We will plant dark conifers on snowy northern pasture. Each hectare will remove 250 tonnes of CO₂. The project therefore cools the climate."

Suppose every tonne is real and permanent. Does "therefore" follow?

> [!question] Entry Prediction  
> Which is right, and why?  
> **A.** It must cool, because CO₂ is removed.  
> **B.** It must warm, because trees are dark.  
> **C.** The tonnage alone cannot tell us.

> [!check]- Answer & Why  
> **C.** Removing CO₂ pushes toward cooling. Replacing a bright surface with a dark one pushes toward warming, because less sunlight is reflected. The answer depends on which push is bigger. A rejects the second push, and B assumes it always wins.

---

### Concrete-to-Abstract Model

#### Concrete: two plantings

Picture a northern pasture in early spring. The open field is covered in white snow. Next to it, a conifer forest looks nearly black, because the needles stick up above the snow. Now picture a humid tropical pasture beside a rainforest. There is no snow, and both surfaces are fairly dark.

<!-- tapestry-visual:start id=ch04.it06.v1 -->
![Side-by-side sketch. Snow reflects much more sunlight than nearby conifers, while tropical pasture and rainforest reflect similar, smaller amounts and the rainforest releases water vapour.](Attachments/ch04_it06_v1.webp)
*The darkening is large where trees replace snow and small where they replace green pasture.*
<!-- tapestry-visual:end id=ch04.it06.v1 -->

#### Idea 1: the albedo penalty of new forest

The **albedo penalty** is the warming caused when a new forest absorbs more sunlight than the land it replaced. In the picture, compare **Bright snow** with **Dark conifers**: that contrast is the penalty.

It starts with a relation you know: absorbed = incoming × (1 − albedo). So the *extra* absorption is:

$$
\text{extra absorbed} = \text{incoming} \times (\text{old albedo} - \text{new albedo})
$$

#### Idea 2: evaporative cooling

Trees draw water up through their roots and release it from their leaves. Turning liquid water into vapour takes energy, which is why sweating cools your skin. This is **evaporative cooling**.

It can be large. Evaporating 1 kg of water takes about 2.45 million joules. If a forest evaporates 1 mm more water per day than pasture (1 kg on each m²), the extra energy taken from the surface is:

$$
\frac{2{,}450{,}000 \text{ J}}{86{,}400 \text{ s}} \approx 28 \text{ W for each m²}
$$

But energy is not destroyed. When the vapour condenses into cloud droplets higher up, **that heat is released into the air**. So evaporation mostly *moves* heat from the ground upward.

- **Surface boundary:** real cooling of the ground.
- **Space boundary:** the moved heat is not, by itself, heat that has left Earth.

Extra clouds formed from that vapour could reflect more sunlight and add global cooling. How much is uncertain and varies by place, so do not assume a number for it.

#### Idea 3: latitude and snow dependence

**Latitude** is how far a place is from the equator. It matters because it changes the other ingredients.

| Site | What planting does to brightness | Tree growth and water | Likely net result |
| --- | --- | --- | --- |
| Humid tropics | Small darkening | Fast growth, much evaporation | Usually cooling |
| Middle latitudes | Depends on snow and soil | Moderate | Can go either way |
| Snowy far north | Large darkening | Slow growth | Smaller cooling, or net warming |

Latitude is only a clue. A **bright, dry** site near the tropics can also carry a large penalty. A 2024 global mapping study found that albedo offsets are especially severe in dryland and boreal (far-northern) settings, though some sites with a net benefit exist in every major ecosystem type. It also found that estimates counting only carbon may be as much as 81% too high. [adsabs.harvard.edu](https://ui.adsabs.harvard.edu/abs/2024NatCo..15.2275H)

#### Representational: the two ledgers

#### Abstract: the invariant

$$
\text{net forcing} = \text{albedo warming} - \text{carbon cooling}
$$

Both terms must be in the **same units** and judged at the **same boundary**. Positive means net warming. Evaporation is not added as a third cooling term, though a fuller study would add any measured change in clouds.

---

### Worked → Faded Practice + Misconception Repair

#### Two conversion tools

**Carbon side.** One tonne of CO₂ removed and kept out reduces Earth's heating by roughly **400 W** in total. Here is where that comes from:

1. Near today's level, 1 ppm of CO₂ (about 7.8 billion tonnes) changes forcing by about 0.013 W/m².
2. Multiply by Earth's area, 5.1 × 10¹⁴ m², and divide by the tonnes. This gives about 830 W per tonne in the air.
3. The ocean and land give back about half of what you remove (the airborne-fraction idea run in reverse), leaving about 400 W.

**Sunlight side.** Clouds and air block some of the light reflected at the ground from reaching space. We count **0.7** of the ground-level change.

`[Inference]` Both are rounded teaching factors. Real audits model them by place, season and time span. The site numbers below are illustrative, not measurements.

#### Worked example: the snowy northern site

| Half of year | Sunlight at ground | Open land albedo | Forest albedo |
| --- | --- | --- | --- |
| Snowy half | 70 W/m² | 0.60 | 0.25 |
| Snow-free half | 170 W/m² | 0.18 | 0.12 |

The mature forest holds an extra **250 t CO₂ per hectare**.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Snowy half | 70 × (0.60 − 0.25) = 24.5 W/m² | Snow makes the contrast large. |
| 2. Snow-free half | 170 × (0.18 − 0.12) = 10.2 W/m² | Sun is stronger, but the contrast is small. |
| 3. Year average | (24.5 + 10.2) ÷ 2 = 17.35 W/m² | The two halves are equally long. |
| 4. Move to space boundary | 17.35 × 0.7 ≈ **12.1 W/m² warming** | Only this counts globally. |
| 5. Carbon effect per hectare | 250 × 400 = 100,000 W | Tonnes become watts. |
| 6. Per m² of forest | 100,000 ÷ 10,000 = **10 W/m² cooling** | Now both terms share units. |
| 7. Net | 12.1 − 10 = **+2.1 W/m²** | The project warms. |

The carbon cooling is spread over the whole globe. Step 6 assigns it back to the planted area only so the two terms can be compared. It is **not** a local thermometer reading.

#### Faded practice: the humid tropical site

Sunlight at ground is 200 W/m² all year. Albedo falls from 0.18 (pasture) to 0.13 (forest). The forest holds an extra 500 t CO₂ per hectare, and evaporates 1 mm more per day.

> [!question] Complete the ledger
>
> 1. Extra absorbed at ground = ____
> 2. Albedo warming at space boundary = ____
> 3. Carbon cooling per m² = ____
> 4. Net forcing = ____
> 5. Should you add the 28 W/m² of evaporative cooling to line 4?

> [!check]- Answer & Why
>
> 1. 200 × (0.18 − 0.13) = **10 W/m²**.
> 2. 10 × 0.7 = **7 W/m² warming**.
> 3. 500 × 400 ÷ 10,000 = **20 W/m² cooling**.
> 4. 7 − 20 = **−13 W/m²**, a net cooling. The penalty is real but smaller than the carbon effect.
> 5. **No.** The 28 W/m² is a surface-boundary transfer, and the heat reappears higher up. Adding it would mix boundaries and overstate the global cooling. It still matters for how hot the ground gets locally.

#### Misconception repair: "Planting trees anywhere always cools the climate"

**Why it sounds right:** trees do remove CO₂, and shade does feel cool.

**Where it breaks:** the northern site stored every promised tonne and still came out warming. A carbon credit counts tonnes. It does not count sunlight, so **it cannot guarantee a net climate benefit**.

Three related traps:

- **"It felt cooler under the trees."** One afternoon is weather at one spot. A climate claim needs long-run statistics, and a global claim needs the space ledger.
- **"So northern forests are bad."** This does not follow. We compared planting on open land. Clearing an existing forest releases stored carbon and has other ecological costs, so it needs its own ledger.
- **"If it goes wrong, we remove the trees and are back where we started."** Carbon released by fire or decay can affect the air for a very long time, and a burned forest may not regrow as before. Do not assume a simple rewind.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain how the same number of stored tonnes can cool in one place and warm in another. Then say why evaporation does not automatically rescue a project.

> [!check]- Answer & Why  
> Stored carbon gives a cooling effect, but planting also changes how much sunlight the surface absorbs. Where trees replace snow or bright soil, albedo drops sharply and the extra absorption can exceed the carbon cooling. Where they replace already-dark land, the penalty is small. Evaporation cools the ground but releases that heat higher up, so it cannot simply be added to the space ledger.

> [!question] 2. Audit a new case  
> An assessment proposes trees on **bright, dry grassland** with no snow:
>
> - Sunlight at ground: 240 W/m² all year
> - Albedo: 0.26 before, 0.18 after
> - Added stored carbon: **30 t of carbon** per hectare
>
> It claims: "No snow, so there is no albedo problem. The project cools."
>
> **(a)** Find the net forcing. **(b)** Name the error in the claim. **(c)** How much CO₂ per hectare would be needed to break even?

> [!check]- Answer & Why  
> **(a)** Albedo warming: 240 × 0.08 = 19.2 W/m², and × 0.7 = 13.44 W/m². Carbon: 30 × 44/12 = 110 t CO₂, and 110 × 400 ÷ 10,000 = 4.4 W/m² cooling. Net: 13.44 − 4.4 ≈ **+9.0 W/m², warming**.
>
> **(b)** Snow is one cause of a large penalty, not the only one. What matters is the albedo change multiplied by the sunlight. Here the sun is strong all year and growth is limited.
>
> **(c)** Set carbon cooling equal to 13.44 W/m². Then tonnes × 400 ÷ 10,000 = 13.44, so tonnes = **336 t CO₂ per hectare**, about three times what is offered.
>
> If you used 30 as tonnes of CO₂, you skipped the 44/12 conversion and understated the carbon effect.

---

### Retention Anchors

**Core primitives**

- **Albedo penalty:** extra sunlight absorbed because a new forest is darker than what it replaced.
- **Evaporative cooling:** energy taken from the ground to vaporize water, released again where the vapour condenses.
- **Latitude and snow dependence:** place sets the sunlight, the brightness replaced, the growth and the water.

**Causal edges**

- Trees store carbon → less CO₂ → less heat trapped → cooling.
- Darker surface → more sunlight absorbed → warming.
- More evaporation → cooler ground → heat moved upward.

**Boundary conditions**

- Compare both effects in the same units at the space boundary.
- A large penalty can come from snow **or** bright dry ground.
- Local cooling does not establish global cooling.
- Tonnes stored do not by themselves establish a net climate benefit.

**One-line test:** *What did the trees replace, how much sun hits it, and how much carbon do they hold?*
