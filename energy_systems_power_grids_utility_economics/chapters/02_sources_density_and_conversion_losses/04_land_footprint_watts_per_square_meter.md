## Land Footprint: Watts per Square Meter

### Advance Organizer

You now have two tools:

- **Energy density** (ch02.it02) is the energy in each kilogram or liter of fuel. It is why a small uranium pellet can stand against a tonne of coal.
- **Capacity factor** (ch02.it03) turns a plant's nameplate (maximum) rating into its average output.

This unit answers a question that comes up in project filings and public hearings: **how much land does this need, and is the site really as small as claimed?**

Two units of area appear throughout:

- A **hectare (ha)** is 10,000 m², a square 100 m on each side.
- A **square kilometer (km²)** is 1,000,000 m², or 100 ha.

> [!question] Entry Prediction  
> Picture 1 km² of ground inside a large solar farm. Averaged over a whole year, day and night, roughly how much power does it deliver?
>
> (a) about 100 MW (b) about 40 MW (c) about 10 MW
>
> Commit to one, and write down why.

> [!check]- Answer & Why  
> **(c), about 10 MW.** Measured plants come out at roughly 6 to 13 MW per km², depending on what land is counted. If you chose (b), you may have been thinking of nameplate rating. Panels reach their rating only under strong sun and produce nothing at night, so the yearly average is far lower.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a filing on the commission's desk

A regulated utility's rate case includes an invented project, **Sunfield Solar**. The filing says:

> 300 MW of solar on a compact 350-hectare site. Expected capacity factor: 25%.

The commission must judge the money the utility asks to recover. If the site is too small for the output promised, either more land will be needed or less energy will arrive.

#### Representational: three boxes

| Step | Question | Sunfield | Why this step |
| --- | --- | --- | --- |
| 1 | What is the average output? | 300 MW × 0.25 = **75 MW** | Land must be judged on what arrives over the year, not the maximum rating |
| 2 | What area is claimed, in km²? | 350 ha ÷ 100 = **3.5 km²** | 1 MW per km² equals 1 W per m², so the arithmetic becomes easy |
| 3 | What does each square meter have to deliver? | 75 ÷ 3.5 = **21 W/m²** | This number can be compared with real plants |

#### The comparison

A Berkeley Lab study measured more than 90% of large US solar plants built through 2019. It counted only the ground occupied by the panel arrays and nearby equipment. For **tracking** plants (panels that turn to follow the sun), the median energy was 394 MWh per year per acre. The **median** is the middle plant: half are higher and half are lower. [energy](https://www.energy.gov/sites/default/files/2022-01/lbnl_ieee-land-requirements-for-utility-scale-pv.pdf)

Converted, that is about **11 W/m²** of year-round average power.

Sunfield claims 21 W/m², almost twice the median. At 11 W/m², its arrays alone would need about 75 ÷ 11 ≈ **6.8 km² (680 ha)**.

**Verdict:** the claim is not proven false, since newer panels can do better than those in the study. But the filing needs to show a site layout that explains a near-doubling.

#### Abstract: the invariant rule

**Land power density** ($S$) is the average power delivered per unit of land:

$$
S=\frac{P_{\text{average}}}{A}\qquad\text{so}\qquad A=\frac{P_{\text{average}}}{S}
$$

$$
P_{\text{average}}=\text{nameplate}\times\text{capacity factor}
$$

Here $A$ is the land area. Keep this shortcut: **1 W/m² = 1 MW/km²**.

Some sources report the upside-down version, land needed per unit of yearly energy, in **hectares per TWh per year**. A large number then means *more* land. To convert:

$$
S\ (\text{W/m}^2)\approx\frac{11{,}400}{\text{ha per TWh per year}}
$$

The 11,400 comes from spreading 1 TWh over the 8,760 hours in a year (about 114 MW) and dividing by 10,000 m² per hectare.

---

#### Which land did you count?

A solar farm collects its energy where it stands. A coal plant does not: its fuel comes from somewhere else.

- **Plant footprint:** land at the generating site.
- **Fuel-chain footprint:** land used elsewhere to get fuel to the plant and handle what is left over, such as mines, processing sites, wells, pipelines and waste storage.

```mermaid
flowchart LR
    subgraph FC["Fuel-chain footprint (off site)"]
        M["Mine or well"] --> P["Processing"] --> T["Transport route"]
    end
    subgraph PF["Plant footprint (inside the fence)"]
        G["Generating station"]
    end
    T --> G
    G --> W["Waste storage, on or off site"]
    FC --> TOT["Total land"]
    PF --> TOT
    W --> TOT
```

$$
A_{\text{total}}=A_{\text{plant}}+A_{\text{fuel chain}}
$$

A second study, by Lovering and colleagues, collected data on real power plants and added fuel-chain land where there is fuel. Its medians are below, with my conversion to W/m².

| Source (land counted) | ha per TWh per year | ≈ W/m² |
| --- | --- | --- |
| Nuclear (plant and uranium chain) | 7.1 | 1,600 |
| Wind (turbine pads and roads only) | 130 | 88 |
| Natural gas (equipment and roads only) | 410 | 28 |
| Coal (plant and mining chain) | 1,000 | 11 |
| Natural gas (whole gas field) | 1,900 | 6 |
| Ground-mounted solar | 2,000 | 5.7 |
| Wind (whole wind farm) | 12,000 | 0.95 |
| Crops or trees grown to burn | 58,000 | 0.2 |

The share of land lying in the fuel chain is over 90% for gas, about 55% for coal, over 99% for grown fuel crops, but only about 10% for nuclear. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9258890/)

**Why does solar show 5.7 here and 11 above?** The second study counts more around the arrays, including roads and support facilities. It also relies partly on older area measurements. [Inference] These two differences probably explain much of the gap. Always ask what was inside the line, and when it was measured.

#### Worked example: a coal proposal

**Claim:** a 1,000 MW coal plant with a 60% capacity factor sits on "one compact block of 100 ha."

1. **Average output:** 1,000 × 0.60 = 600 MW. *Why: land benchmarks are based on energy actually produced.*
2. **Total land at the coal benchmark:** 600 ÷ 11.4 ≈ 53 km², or about 5,300 ha. *Why: this boundary includes the mines.*
3. **Compare:** 100 ha is about 2% of 5,300 ha. *Why: the claim and the benchmark count different things.*
4. **Verdict:** 100 ha may describe the main plant block. It does not describe the land needed to keep the plant running.

#### Faded example: you finish it

> [!question] Ridgeline Wind  
> A filing says: "200 MW of wind, 35% capacity factor, occupying only 80 ha."
>
> 1. Average output = ?
> 2. Implied W/m² = ?
> 3. Which row of the table does this match?
> 4. How large is the whole wind farm likely to be?

> [!check]- Answer & Why
>
> 1. 200 × 0.35 = **70 MW**.
> 2. 80 ha = 0.8 km², so 70 ÷ 0.8 ≈ **88 W/m²**.
> 3. **Wind, pads and roads only.**
> 4. 70 ÷ 0.95 ≈ **74 km²** (about 7,400 ha).
>
> The claim is reasonable for ground physically built on and misleading as the extent of the project. Much of the land between turbines can stay in farming or grazing, but the project still spreads roads, views and siting negotiations across it.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Wind turbines on small pads joined by narrow roads, with farmland between them, all enclosed by a dashed boundary much larger than the built area.](Attachments/ch02_it04_v1.webp)
*Footprint is the pads and roads; spacing area is everything inside the outer boundary.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

---

### First-Principles Mechanism & Misconceptions

#### Why sources differ so much

Recall **stocks and flows**.

- **Solar and wind tap a flow.** Sunlight and moving air arrive spread thinly across the landscape. To collect more, you must intercept more of the flow, which takes more area. Wind turbines also need gaps, because one placed close behind another receives air that has already been slowed.
- **Fuel plants draw down a stock.** The fuel is already concentrated in a deposit, so the generating station can be compact. The land question moves to how much ground must be disturbed to extract that stock, year after year.

#### Where the rule stops

A land figure depends on choices about what to count:

- **Shared land:** farming between turbines, or panels on an existing roof, may add little or no new land use.
- **Left out of the Lovering study:** land for manufacturing the equipment, power line corridors, offshore area, and underground mine workings. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9258890/)
- **Accidents:** the study's separate estimate for the Chernobyl and Fukushima exclusion zones adds 3.9 ha per TWh per year to nuclear. That is a large addition to 7.1, yet the total stays far below the other rows. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9258890/)
- **Spread:** real sites vary widely around each median. Use benchmarks to flag claims that need evidence, not to settle small differences.

#### Misconception 1: "Energy-dense fuel guarantees a small total footprint"

**Predict:** two power plants burn wood with about the same energy per kilogram. Should their land use be similar?

> [!question] Commit first  
> Yes or no, and what else would you need to know?

> [!check]- Answer & Why  
> **No.** You need to know where the wood comes from.

**Refute:** in the Lovering study, plants burning leftover residues had a median of 130 ha per TWh per year. Those burning purpose-grown trees had 58,000, about **450 times more**. Some of this gap is a counting choice: residues are given no growing land because that land is charged to the original product.

**Repair:** energy density tells you how many tonnes you need. It says nothing about how much land each tonne costs.

$$
\text{fuel-chain land}=\text{tonnes needed}\times\text{land per tonne}
$$

High energy density shrinks only the first factor. Nuclear does well because its tonnage is tiny *and* the measured land for supplying it is modest. You have to check both.

#### Misconception 2: "Nameplate per hectare is what the land delivers"

**Predict:** the Berkeley Lab medians for panel rating are 0.87 MW per hectare for fixed panels and 0.59 for tracking panels. That is 87 and 59 W/m².

> [!question] Commit first  
> Does a fixed-panel site deliver about 47% more average power per square meter than a tracking site?

> [!check]- Answer & Why  
> **No.** The measured averages are about 12.6 W/m² for fixed and 11.1 W/m² for tracking, a gap of only about 14%.

**Refute:** fixed-tilt plants have the higher power density, but on energy per acre the two types are much closer, because tracking panels get more energy from each megawatt of rating. And both averages are far below the nameplate figures. [energy](https://www.energy.gov/sites/default/files/2022-01/lbnl_ieee-land-requirements-for-utility-scale-pv.pdf)

**Repair:** multiply by capacity factor **before** comparing land.

One trap in filings: a solar farm has two ratings, the **panel rating** (all panels added up) and the smaller **grid-connection rating** (the most it can send out). The 87 and 59 above are panel ratings. Pair each capacity factor with the rating it was calculated from.

---

### Contrasting Cases

All squares below are drawn to the same scale. Each delivers **600 MW on average**, using the Lovering medians.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 340" width="100%" role="img" aria-label="Squares to scale showing land for 600 MW average output (svg_diagram)" fill="currentColor" font-family="sans-serif" font-size="12">  
 <title>Land for 600 MW average output (svg_diagram)</title>  
 <text x="10" y="18" font-size="14" font-weight="bold">Land for 600 MW average (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1.5" fill="currentColor" fill-opacity="0.2">  
 <rect x="27" y="284" width="6" height="6" />  
 <rect x="80" y="264" width="26" height="26" />  
 <rect x="155" y="244" width="46" height="46" />  
 <rect x="240" y="217" width="73" height="73" />  
 <rect x="350" y="187" width="103" height="103" />  
 <rect x="490" y="39" width="251" height="251" />  
 </g>  
 <g text-anchor="middle">  
 <text x="30" y="308">Nuclear</text><text x="30" y="325">0.4 km²</text>  
 <text x="93" y="308">Wind pads</text><text x="93" y="325">6.8 km²</text>  
 <text x="178" y="308">Gas sites</text><text x="178" y="325">22 km²</text>  
 <text x="276" y="308">Coal</text><text x="276" y="325">53 km²</text>  
 <text x="401" y="308">Solar</text><text x="401" y="325">105 km²</text>  
 <text x="615" y="308">Whole wind farm</text><text x="615" y="325">630 km²</text>  
 </g>  
</svg>

Purpose-grown fuel crops would need about 3,000 km², too large to fit this drawing.

| Case | Where the land is | What a "tiny site" claim usually misses |
| --- | --- | --- |
| Nuclear | Mostly the plant site | Little on these medians; check accident and waste assumptions |
| Coal | Plant and mines, about half each | The mines |
| Gas | Mostly wells and pipelines | The supply network, and whether the whole field is counted |
| Solar | The collecting site itself | Capacity factor |
| Wind | Depends heavily on the boundary | Pads versus the whole farm, about a 90-fold difference |

**Non-examples (not land power densities):**

- **24 MJ per kg of coal** is an energy density. It contains no area.
- **0.59 MW of panel rating per hectare** contains area but no average output. It describes what was installed, not what arrives over a year.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a fuel plant have a very compact station but still a large total footprint? Why can't a solar farm shrink its site in the same way?

> [!check]- Answer & Why  
> A fuel plant draws on a concentrated stock, so the station is compact, but getting the fuel may disturb much land elsewhere (the fuel-chain footprint). A solar farm collects a flow that arrives spread over the ground, so for a given technology and location, more average output requires more collecting area.

> [!question] 2. Discrimination  
> Which of these express land use per unit of *average* output?
>
> (a) 55 MJ per kg (b) 70 MW nameplate per km² (c) 11 MW average per km² (d) 2,000 ha per TWh per year

> [!check]- Answer & Why  
> **(c) and (d).** (c) is land power density. (d) is the same idea turned upside down, about 5.7 W/m². (a) has no area. (b) has area but uses the maximum rating, so you would still need a capacity factor.

> [!question] 3. Novel transfer  
> A utility proposes a 400 MW gas plant with a 50% capacity factor "on just 15 hectares." Test the claim.

> [!check]- Answer & Why  
> Average output is 200 MW. Counting gas equipment and roads at about 28 W/m², total land is about 200 ÷ 28 ≈ **7 km² (700 ha)**. Counting the whole gas field at about 6 W/m², it is about **33 km²**.
>
> The 15 ha may well be correct for the plant, since over 90% of gas land is in the fuel chain. It is only about 2% of the smaller total. The right finding is "true for the station, incomplete for the project." The whole-field figure rests on only four observations in that study, so treat it as rough.

> [!question] 4. Spiral link  
> A speaker says: "One uranium pellet matches a tonne of coal, so a nuclear project's land is smaller by the same ratio." What does energy density establish, and what does it leave open?

> [!check]- Answer & Why  
> It establishes that far less fuel mass is needed for the same energy. It does not fix the land ratio, because the land also depends on land per tonne of fuel (more ore must be dug than the finished fuel weighs), the plant site and waste handling. The medians still favor nuclear strongly, at 7.1 against 1,000 ha per TWh per year, but that rests on measured land, not on the pellet comparison.

---

### Retention Anchors

**Primitives**

- Land power density = average power ÷ land area.
- 1 W/m² = 1 MW/km².
- Total footprint = plant footprint + fuel-chain footprint.

**Causal edges**

- Nameplate × capacity factor → average output → ÷ W/m² → land needed.
- Energy spread thinly as a flow → larger collecting area.
- Concentrated fuel stock → compact station, with land moved into the fuel chain.
- Wider counting boundary → larger area and lower W/m².

**Refuted**

- ✗ "Dense fuel means small total footprint." ✓ Check tonnes needed **and** land per tonne.
- ✗ "Nameplate per hectare is what the land delivers." ✓ Apply capacity factor first.

**The one question to ask of any "tiny site" claim:** *tiny for which output, counting which land?*

**Sources:** [Bolinger and Bolinger, solar land requirements](https://www.energy.gov/sites/default/files/2022-01/lbnl_ieee-land-requirements-for-utility-scale-pv.pdf) · [Lovering et al., land-use intensity of electricity](https://pmc.ncbi.nlm.nih.gov/articles/PMC9258890/)
