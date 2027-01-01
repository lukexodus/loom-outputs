## What the Curve May Leave Out

### Advance Organizer

In **Inside a Climate Model**, you saw that a model splits the world into grid cells, keeps energy and mass ledgers in each, and is run many times (an *ensemble*). In **Rating Tipping Risk**, you rated a tipping change by its likelihood, consequence and reversibility.

This unit is about the finished chart. A **projection** is an if–then result: *if* emissions follow this path, *then* the model computes this curve. The curve can only contain what the model calculates, displayed the way the chart-maker summarised it.

Your job is to **annotate** it: write notes on the chart saying which processes it may not capture and how each would change the ledgers.

> [!question] Entry Prediction  
> A chart shows the carbon stored in one region's forests, averaged over five model runs. It slopes evenly from 100 down to 50 GtCO₂ between the 2030s and 2080s.
>
> 1. In any *one* run, does the forest decline evenly?
> 2. The model notes say "no wildfire." What fire loss did the model use? What fire loss will the real world have?

> [!check]- Answer & Why
>
> 1. **You can't tell from the average.** Each run might decline evenly, or each might crash suddenly at a different time.
> 2. The model used **zero**. The real value is **unknown**, which is different from zero. A process you don't calculate still operates.

---

### Intuition to Formalism

#### Concrete: a carbon ledger with a blank line

**Worked example.** All projection numbers here are made up for practice.

A report says: humans emit 2,200 GtCO₂ from now to 2100, and warming rises smoothly from about 1.4 °C to 2.4 °C. A footnote says the model has **no permafrost carbon**. (Permafrost is ground that stays frozen year-round and holds old plant remains.)

**Step 1. Check what the curve accounts for.** Using about 0.45 °C of warming per 1,000 GtCO₂:

$$
2.2 \times 0.45 \approx 1.0\ ^\circ\text{C}
$$

*Why:* this shows which ledger produced the rise. Human emissions are in it; thawing soil is not. (Other gases are ignored to keep this simple.)

**Step 2. Find an outside estimate for the blank line.** The IPCC, the UN's climate science assessment body, uses a central figure of 18 PgC per °C for CO₂ from permafrost by 2100, with a range of 3–41. One PgC is one billion tonnes of carbon. [egusphere.copernicus.org](https://egusphere.copernicus.org/preprints/2025/egusphere-2025-1714/egusphere-2025-1714-AC1-supplement.pdf)[woodwellclimate](https://www.woodwellclimate.org/review-of-permafrost-science-in-ipccs-ar6-wg1/)

*Why:* the model cannot tell you the size of something it never computed.

**Step 3. Convert and apply.**

$$
18 \times \tfrac{44}{12} = 66\ \text{GtCO}_2 \text{ per °C}
$$

Apply it to the 1.0 °C still to come. This simplification ignores thaw already set in motion by past warming.

**Step 4. Translate back into warming.**

$$
66 \times \frac{0.45}{1000} \approx 0.03\ ^\circ\text{C}
$$

| Ledger line | In the curve? | Added CO₂ | Added warming |
| --- | --- | --- | --- |
| Human emissions | Yes | 2,200 Gt | about 1.0 °C |
| Permafrost CO₂ | **No** | about 66 Gt (11–150) | about 0.03 °C (0.005–0.07) |

**Step 5. Annotate honestly.** The central addition is modest by 2100, roughly a year and a half of today's human emissions. But it is effectively one-way on human timescales. The estimate also excludes methane, and it misses processes such as abrupt thaw, where ground collapses and exposes deeper carbon. [woodwellclimate](https://woodwellclimate.org/wp-content/uploads/2022/06/Review-of-permafrost-science-in-IPCCs-AR6-WG1-report.pdf)

**Step 6. Avoid double counting.** The IPCC's *remaining carbon budgets* already include a permafrost estimate. If a report uses those, don't subtract it again.

#### Representational: where the blank line sits

```mermaid
flowchart LR
    E["Human CO2 emissions"] --> A["Extra CO2 in the air"]
    A --> W["Warming"]
    W -. "left out of this model" .-> T["Permafrost thaws"]
    S["Frozen soil carbon stock"] -.-> T
    T -. "added CO2 and CH4" .-> A
```

The dashed path is a **reinforcing feedback**: warming releases carbon, which adds warming.

#### Concept 1: weakly modelled or missing processes

- A **missing** process has no calculation in the model at all.
- A **weakly modelled** process is there, but crudely: too coarse for the grid, built on little data, or with parts left out.

Which processes fall where **depends on the model**, so read its documentation. For permafrost, an earlier generation of models did not include permafrost carbon dynamics at all, and many newer ones still represent it poorly or not at all. [par.nsf.gov](https://par.nsf.gov/servlets/purl/10501430)

#### Concept 2: averaging smooths out abrupt change

Return to your prediction. In each run below, the forest loses 50 GtCO₂ suddenly, but in a different decade.

| End of decade | Run A | Run B | Run C | Run D | Run E | **Average** |
| --- | --- | --- | --- | --- | --- | --- |
| 2030s | 100 | 100 | 100 | 100 | 100 | **100** |
| 2040s | **50** | 100 | 100 | 100 | 100 | **90** |
| 2050s | 50 | **50** | 100 | 100 | 100 | **80** |
| 2060s | 50 | 50 | **50** | 100 | 100 | **70** |
| 2070s | 50 | 50 | 50 | **50** | 100 | **60** |
| 2080s | 50 | 50 | 50 | 50 | **50** | **50** |

**Five cliffs make one ramp (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Five runs each drop sharply from 100 to 50 in different decades, while their average slopes down evenly">  
<title>Five cliffs make one ramp (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M80,30 V270 H610" />  
</g>  
<g stroke="`#888888`" stroke-width="2" fill="none">  
<path d="M100,60 H196 V240 H600" />  
<path d="M100,60 H292 V240" />  
<path d="M100,60 H388 V240" />  
<path d="M100,60 H484 V240" />  
<path d="M100,60 H580 V240 H600" />  
</g>  
<polyline points="100,60 196,96 292,132 388,168 484,204 580,240" fill="none" stroke="`#e8730c`" stroke-width="4" />  
<g fill="`#e8730c`">  
<circle cx="100" cy="60" r="5" /><circle cx="196" cy="96" r="5" /><circle cx="292" cy="132" r="5" /><circle cx="388" cy="168" r="5" /><circle cx="484" cy="204" r="5" /><circle cx="580" cy="240" r="5" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="196" y="50">A</text><text x="292" y="50">B</text><text x="388" y="50">C</text><text x="484" y="50">D</text><text x="580" y="50">E</text>  
<text x="60" y="64">100</text><text x="60" y="244">50</text>  
<text x="100" y="290">2030s</text><text x="196" y="290">2040s</text><text x="292" y="290">2050s</text><text x="388" y="290">2060s</text><text x="484" y="290">2070s</text><text x="580" y="290">2080s</text>  
<text x="24" y="150" transform="rotate(-90 24 150)">carbon stock (GtCO₂)</text>  
<text x="340" y="312">grey: single runs · orange: average of the five</text>  
</g>  
</svg>

The orange line is correct arithmetic. It describes **the group**, and none of its members behaves that way. The same smoothing happens when you average many places that flip at different times, or average across many years.

#### Concept 3: low-likelihood, high-impact storyline

A **low-likelihood, high-impact storyline** is a physically plausible chain of events leading to a severe outcome, shown *beside* the main projection. It is not the expected result.

**Sea level, a mass ledger.** Under very high emissions, the IPCC's central range for 2100 is 0.63–1.01 m of rise relative to 1995–2014. Its storyline says rise approaching 2 m by 2100 cannot be ruled out, because ice-sheet processes are so uncertain. [ipcc](https://ipcc.ch/report/ar6/syr/figures/figure-3-4)[realclimate](https://www.realclimate.org/index.php/archives/2021/08/sea-level-in-the-ipcc-6th-assessment-report-ar6/)

The chain runs like this:

1. Floating **ice shelves**, which hold back glaciers on land, break up early.
2. The glaciers behind them speed up.
3. Where the bedrock gets deeper inland, retreat exposes thicker ice, which flows out faster still (a reinforcing loop).

What does an extra metre mean as mass? About 360 Gt of water raises global sea level by 1 mm:

$$
1{,}000\ \text{mm} \times 360\ \tfrac{\text{Gt}}{\text{mm}} = 360{,}000\ \text{Gt}
$$

That much extra mass would have to move from land to ocean.

#### Abstract: the invariant and the annotation card

$$
\text{change in a real stock} = \text{net flow the model computes} + \text{net flow it leaves out}
$$

The second term is **unknown, not zero**. It can be large or small, and it can push either way.

For each candidate process, write:

| Note | Question to answer |
| --- | --- |
| **Status** | Missing, weakly modelled, or included? |
| **Ledger** | Which stock, flow or energy term changes, and in which direction? |
| **Shape** | Gradual or abrupt? What warming threshold, how fast, reversible? |
| **Size** | A number with a range, or "unquantified" |

Then add one note about the curve itself: **what was averaged?**

#### Faded example: an energy ledger

Dark algae grow on bare Greenland ice. One study concluded that leaving them out of predictive models causes systematic underestimation of Greenland's future contribution to sea level. [scholars.duke.edu](https://scholars.duke.edu/publication/1644916)

> [!question] Complete the card  
> Practice numbers: 200 W/m² of sunlight reaches the ice. A model holds albedo (the fraction reflected) at 0.55. With algae it is 0.45.
>
> **Status:** missing from this model. **Ledger:** ? **Shape:** ? **Size of the local energy change:** ?

> [!check]- Answer & Why  
> **Size:** absorbed = incoming × (1 − albedo).
>
> - Model: 200 × 0.45 = 90 W/m²
> - With algae: 200 × 0.55 = 110 W/m²
> - Difference: **+20 W/m², about 22% more absorbed**
>
> **Ledger:** more absorbed energy → more melt → less ice stock on land → more water in the ocean.
>
> **Shape:** longer melt seasons and more exposed bare ice could give algae more room, reinforcing the loss. This applies to dark patches and the season they grow, so do **not** spread 20 W/m² over the whole ice sheet or whole year.

---

### First-Principles Mechanism & Misconceptions

**Why do processes get left out or blurred?**

| Cause | Example |
| --- | --- |
| Smaller than a grid cell | A crack splitting an ice shelf |
| Rare or slow, so there is little data to build from | Large ice-sheet retreat |
| Depends on biology or chemistry not fully written into equations | Algae growth, soil microbes |

**Why does averaging hide cliffs?** Each run has its own natural variability, so a threshold can be crossed at different times. Averaging turns uncertainty about **when** into what looks like gradualness in **how**.

#### Misconception 1: "If it's not in the models, it can't happen."

**Predict:** A model has no way for a floating ice shelf to shatter. Does that protect the shelf?

**Refute:** No. Antarctica's Larsen B ice shelf broke apart within weeks in 2002, while large climate models had no calculation for such a break-up. Leaving out an equation sets the effect to zero **inside the computer only**.

**Repair:** "Not modelled" means "this model cannot tell you." It means neither impossible nor certain to happen.

#### Misconception 2: "A smooth average curve means change will be smooth."

**Predict:** The orange line falls by 10 per decade. Should a forest manager plan for that?

**Refute:** In every run above, the manager gets no loss for a while, then loses half the stock within a decade.

**Repair:** Ask what was averaged, then look at individual runs and places.

#### Two neighbouring traps

- **A jagged single run is not tipping.** One cold or hot year is closer to *weather* and variability. Climate is the long-run statistics. A tipping change is one that keeps itself going and does not simply bounce back.
- **A smooth curve can still hide real gradual change.** Not every ramp is an average of cliffs. Some processes respond roughly in proportion to warming. You need evidence about the mechanism, not just suspicion.

---

### Contrasting Cases

| Case | What the chart shows | What it may hide | Annotation |
| --- | --- | --- | --- |
| **Kelp coast** (illustrative) | Regional kelp declines gently with warming | Lost sea otters → urchins boom → individual coves flip to bare rock | Missing trophic cascade; averaging over coves hides abrupt flips |
| **Overshoot and return** | Temperature rises past a target, then falls back | Lost land ice or forest may not return along the same path | Falling temperature does not mean restored stocks (hysteresis) |
| **Growing forest sink** | Land keeps absorbing more CO₂ | Phosphorus shortage limiting growth, absent from many models | Missing limit; the sink may be **overstated** |
| **Non-example: Arctic summer sea ice** | Ice area shrinks as warming rises | Details are imperfect, but the process is included and expected to recover with cooling | Don't label it an unmodelled point of no return |

The kelp case also works in reverse. Bringing otters back can reduce urchins and help kelp recover, but urchins often must fall well below the level that triggered the collapse. Recovery need not retrace the decline.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how every run can contain a sudden drop while the average looks gradual. Then explain why "not modelled" differs from "zero."

> [!check]- Answer & Why  
> The drops happen at **different times**, so each time step's average includes only a small share of runs that are newly dropping. "Not modelled" means the calculation omitted that flow. The real stock still receives whatever that flow actually is.

> [!question] 2. Discrimination  
> Which note on a very-high-emissions sea-level chart is a proper storyline?
>
> - **A:** "Seas will rise 2 m by 2100."
> - **B:** "If ice shelves break up early and retreat becomes self-sustaining, rise approaching 2 m by 2100 cannot be ruled out. The central range is 0.63–1.01 m."
> - **C:** "Ice is uncertain, so anything could happen."

> [!check]- Answer & Why  
> **B.** It states the condition, the mechanism, the outcome and how it relates to the central range. A turns a possibility into a forecast. C gives no chain or size, so nobody can evaluate it or plan around it.

> [!question] 3. Novel transfer  
> A company claims its forest project **guarantees** 6 MtCO₂ of removal. The projection shows the forest stock rising evenly from 10 Mt in 2030 to 16 Mt in 2090. The growth model has no fire. Without the project, assume the land would stay at 10 Mt.
>
> Suppose a fire in 2060 destroys half the stock. Find the net effect just after it, annotate the claim, and judge it: supported, overstated or unverifiable?

> [!check]- Answer & Why  
> The stock gains 1 Mt per decade, so in 2060 it is 13 Mt. After the fire it is 6.5 Mt. Compared with the no-project world, the net is 6.5 − 10 = **−3.5 Mt**.
>
> **Annotation:** fire is missing; it moves carbon from forest to air abruptly. Regrowth takes decades and is not assured. Its likelihood is unquantified here.
>
> **Verdict: overstated.** A guarantee cannot rest on a curve that sets reversal to zero. This does not show that the fire will happen or that the project can never remove carbon.
>
> **Evidence request:** local fire history, future fire estimates, and the size of the buffer reserve set aside for losses.

> [!question] 4. Spiral link: tipping elements and risk  
> Using **Rating Tipping Risk**, which needs more reversibility weight: Arctic summer sea ice loss or large ice-sheet loss? Then explain why you can't look for rising variability or slower recovery in an average of many runs.

> [!check]- Answer & Why  
> **Ice-sheet loss** needs more weight: rebuilding that ice would take thousands of years or longer, while summer sea ice can recover much faster with cooling.
>
> Averaging many runs cancels their separate wiggles, erasing much of the behaviour those warning signs depend on. You need individual runs or observed records, and even these can give false alarms or miss a tip.

---

### Retention Anchors

**Primitives**

- **Missing:** not calculated. **Weakly modelled:** calculated crudely or partly.
- **Average curve:** a summary of a group, not necessarily any member's path.
- **Storyline:** a plausible chain to a severe outcome, not a forecast.

**Causal edges**

- Process left out → ledger term absent → curve may be too high or too low.
- Cliffs at different times → averaging → smooth ramp.
- Darker ice → more absorbed energy → more melt → more ocean mass.

**Refuted**

- ~~Not in the models, so it can't happen.~~ The model is silent, and the world is not bound by it.
- ~~Smooth average, so smooth change.~~ Check what was averaged.
- ~~Temperature comes back, so everything comes back.~~ Some stocks show hysteresis.

**One line to keep:** *Ask what the curve never calculated, and what it averaged away.*
