## The Watershed Ledger: Where the Rain Goes

**[Unverified] This label covers the whole unit**, because all practice catchments and their numbers are invented. Real field findings are cited.

### Advance Organizer

**Goal.** You will balance the water and nitrogen records for an area of land before and after clearing or paving, then test a study's claim about runoff.

**Use this procedure** when someone says a land change did, or did not, affect flooding, stream flow or water pollution downstream.

**What you already have:**

- **Ledger rule:** a stock changes by inflows minus outflows.
- **Decomposers and limiting nutrients:** decomposers release nutrients from dead material, and living things reuse them.
- **Boundaries and cumulative effects:** harm can show up beyond a project's fence.

**The learning path.** We need a *boundary* first, because a ledger means nothing until you know what is inside it. Then comes the water ledger. Nutrients come last, because water carries them.

> [!question] Entry Prediction  
> A report says: "Storms have not grown. Paving creates no water. So the new shopping centre upstream cannot have worsened flooding in town."
>
> Which step in this reasoning fails? Write your answer before opening.

> [!check]- Answer & Why  
> Paving creates no water, but it can change **where the rain goes**. Less water soaks in, so more runs off, and it can run off sooner. The same storm can then produce a bigger flood.
>
> This does not prove that the centre caused the flooding. It shows only that "no extra rain" cannot rule it out.

### Conceptual Why + Worked Example

#### Idea 1: The watershed boundary

Picture a roof. Rain on one side of the ridge reaches one gutter, and rain on the other side reaches a different one.

Land behaves similarly. A **watershed** (also called a catchment) is all the land whose surface water drains to one chosen point, called the **outlet**. The **watershed boundary** is the high ground around it. A **stream gauge** at the outlet measures the water flowing past.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Watershed boundary, map view (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Watershed boundary, map view (svg_diagram)</title>  
<path d="M300,30 C400,30 470,90 440,170 C420,230 350,240 320,265 C290,240 200,230 180,170 C150,90 220,30 300,30 Z" fill="`#4a9d5b`" fill-opacity="0.15" stroke="`#8a6d3b`" stroke-width="3" stroke-dasharray="8 5" />  
<path d="M320,265 L310,180 L250,90 M310,180 L370,80 M320,265 L320,305" fill="none" stroke="`#2f7fd1`" stroke-width="4" />  
<rect x="345" y="135" width="55" height="40" fill="`#888888`" />  
<circle cx="320" cy="265" r="7" fill="`#d9534f`" />  
<rect x="300" y="300" width="40" height="22" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M150,115 L178,125 M470,155 L402,155 M450,85 L505,60" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="10" y="110" fill="currentColor">Ridge line = boundary</text>  
<text x="475" y="160" fill="currentColor">Paved parcel</text>  
<text x="450" y="45" fill="currentColor">Outside: drains elsewhere</text>  
<text x="335" y="270" fill="currentColor">Outlet with stream gauge</text>  
<text x="350" y="316" fill="currentColor">Town downstream</text>  
</svg>

The project fence surrounds only the grey parcel. Its water does not stop at the fence.

#### Idea 2: The water ledger

Water is measured as a **depth**: 1 mm of rain is a 1 mm layer spread over the ground. To get a volume, multiply by area:

$$
1\text{ mm}\times 1\text{ ha}=0.001\text{ m}\times 10{,}000\text{ m}^2=10\text{ m}^3
$$

Inside the boundary, rain has three possible entries in our simple ledger:

```mermaid
flowchart LR
    P["Rain (P)"] --> S["Water stored in the catchment: soil, underground, ponds"]
    S --> ET["Back to the air (ET)"]
    S --> Q["Out past the gauge (Q)"]
```

- **Evapotranspiration (ET):** evaporation from wet surfaces, plus water that plants draw from soil and release through their leaves.
- **Runoff (Q):** in this unit, *all* water leaving past the gauge, whether it ran over the surface or seeped through the ground first.
- **Storage change (ΔS):** water held at the end minus water held at the start. Δ means "change in".

The ledger rule gives $\Delta S = P - ET - Q$. Rearranged:

$$
P = ET + Q + \Delta S
$$

> [!question] Checkpoint 1  
> In one year, P = 800 mm, Q = 300 mm and ΔS = −50 mm. Find ET, and explain what the minus sign means.

> [!check]- Answer & Why  
> $ET = 800 - 300 - (-50) = 550$ mm.
>
> The negative ΔS means the catchment ran down its store by 50 mm. That water helped supply ET and runoff, on top of the year's rain.

#### Idea 3: Nutrient export

**Nutrient export** is the mass of a nutrient that water carries out of the catchment in a given time. Here the nutrient is nitrogen dissolved as **nitrate**, a form plants can take up. We count only the mass of the nitrogen.

**Concentration** is the milligrams in each litre (mg/L), which equals grams in each m³. Export is concentration × water volume. Converting units for one hectare gives:

$$
\text{Export (kg/ha)}=\frac{C\text{ (mg/L)}\times Q\text{ (mm)}}{100}
$$

> [!question] Checkpoint 2  
> Concentration halves while runoff triples. Does export rise or fall?

> [!check]- Answer & Why  
> It rises: $0.5 \times 3 = 1.5$ times the old export. A cleaner-looking sample can still go with a bigger load, because there is much more water.

#### What field evidence shows

At Hubbard Brook, a forest research site in the United States, all vegetation on one watershed was cut in late 1965, and herbicide held back regrowth for two years. [agris.fao.org](https://agris.fao.org/search/fr/records/65deb8bf63b8185d9ca94061)

- Compared with what was expected without cutting, yearly stream flow rose by 33 cm (39%) in the first year and 27 cm (28%) in the second. [agris.fao.org](https://agris.fao.org/search/ru/records/65deb8bf63b8185d9ca94061)
- Nitrate concentrations were 41 times the undisturbed level in the first year and 56 times in the second. [agris.fao.org](https://agris.fao.org/search/ru/records/65deb8bf63b8185d9ca94061)
- Researchers link such nitrogen losses to less uptake by plants, plus faster release and conversion of nitrogen in the soil. This is your decomposer loop with much of the "reuse" step removed. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC193556)

For sealed ground (**impervious** means water cannot soak through), a widely reproduced generalized diagram shows surface runoff of about 10% of rain under natural cover and 55% where 75–100% of the surface is impervious. These are illustrations, not values for every site. They count surface runoff only, so they are not the same as our gauge total Q. [waterboards.ca.gov](https://www.waterboards.ca.gov/rwqcb2/water_issues/programs/stormwater/ISDC/Nemo_Fact_Sheet.pdf)

#### The five-step procedure

1. **Bound it:** choose the outlet where the concern is, then trace the watershed.
2. **Balance water** before and after, using the same units and period.
3. **Compare with a control** watershed that did not change (BACI).
4. **Split the runoff change** into rain, ET and storage parts.
5. **Balance nitrogen**, then give a verdict and request missing evidence.

#### Worked example: Millrace catchment

A 200 ha forest catchment has 80 ha cleared and developed, with paving and lawns. The study claims: **"Runoff rose because the later year was wetter."**

**Step 1: Bound it.** The gauge sits just above the town, and all 80 ha drain to it. *Why:* the gauge must capture the changed land and sit where the concern is.

**Steps 2 and 3: Balance and compare.** Each column is one full year, after construction for "after".

| mm per year | Before | After | Change |
| --- | --- | --- | --- |
| Rain, P | 1,000 | 1,030 | +30 |
| Runoff, Q (gauged) | 380 | 560 | +180 |
| Storage change, ΔS (from groundwater and soil readings) | +20 | −20 | −40 |
| ET = P − Q − ΔS | 600 | 490 | −110 |
| Control watershed Q | 400 | 420 | +20 |

The BACI estimate is $180 - 20 = 160$ mm. *Why:* the control shows roughly what weather alone did. As a volume, $160\times200\times10 = 320{,}000$ m³ per year.

**Step 4: Split the change.**

$$
\Delta Q_{\text{change}} = \text{change in }P - \text{change in }ET - \text{change in }\Delta S
$$

$$
180 = 30 - (-110) - (-40) = 30 + 110 + 40
$$

*Why:* every extra millimetre of runoff must come from some ledger line. Rain supplies at most 30 mm of the rise directly. Lower ET supplies 110 mm. Putting less water into storage supplies 40 mm, though weather can affect that line too.

**Step 5: Nitrogen.** Stream concentration went from 0.5 to 2.0 mg/L.

| kg of nitrogen per ha per year | Before | After |
| --- | --- | --- |
| In: rain | 6 | 6 |
| In: lawn fertilizer | 0 | 10 |
| Out: stream (C × Q ÷ 100) | 1.9 | 11.2 |
| Remainder: stored or lost to air (not measured) | 4.1 | 4.8 |

Export is about 5.9 times higher. [Inference] Reduced plant uptake and new fertilizer are both plausible causes, but this table cannot separate them.

**Verdict:** the rain explanation is **overstated**. The control suggests about 160 of the 180 mm rise is not explained by the year's weather. **Evidence request:** several years of data, proof the control is well matched, and fertilizer records.

#### The flood is a storm question

Yearly totals cannot describe one flood. Suppose the same 50 mm storm is gauged before and after:

| One 50 mm storm on 200 ha | Before | After |
| --- | --- | --- |
| Storm runoff | 5 mm = 10,000 m³ | 15 mm = 30,000 m³ |
| Time taken to pass the gauge | 10 h | 5 h |
| Average flow rate | 1,000 m³/h | 6,000 m³/h |

The rain is identical. Three times the water in half the time gives **six times the average flow rate**. So worse floods do *not* require more rain. Real urban surfaces shed rain more quickly. [oehha.ca.gov](https://calenviroscreen.oehha.ca.gov/media/downloads/ecotoxicology/fact-sheet/watercyclefacts_0.pdf)

### Faded Example

A 50 ha catchment is partly paved. The study says: **"Rain was unchanged, so paving added no water downstream."** All the changed land drains to the gauge, and ΔS is zero in both years.

|  | Before | After |
| --- | --- | --- |
| P (mm) | 1,200 | 1,200 |
| Q (mm) | 480 | 720 |
| ET (mm) | ______ | ______ |
| Control Q (mm) | 500 | 470 |
| Nitrate-nitrogen (mg/L) | 1.0 | 1.5 |
| Export (kg/ha) | 4.8 | ______ |

> [!question] Fill the gaps
>
> 1. Find both ET values.
> 2. Find the BACI runoff impact in mm and m³.
> 3. Find the "after" export and the raw increase for the whole catchment.
> 4. Judge the claim.

> [!check]- Answer & Why
>
> 1. ET before = 720 mm and after = 480 mm. With equal rain and no storage change, every extra mm of runoff is a mm that did not return to the air.
> 2. $240 - (-30) = 270$ mm. Then $270\times50\times10 = 135{,}000$ m³. The control's runoff *fell*, so without paving, runoff here would probably have fallen too. The impact is therefore larger than the raw 240 mm.
> 3. $1.5\times720/100 = 10.8$ kg/ha. The raw increase is $(10.8-4.8)\times50 = 300$ kg per year. This before–after figure is not control-adjusted, because we have no control nitrogen data.
> 4. **Overstated**, and contradicted by the gauge. Unchanged rain does not mean unchanged runoff.

### Boundary Conditions & Failure Modes

| When it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Water moves underground across the ridge | Surface boundary misses an inflow or outflow | Request groundwater evidence |
| Water is piped in or out | The three-term ledger is incomplete | Add each pipe as its own line |
| ET is calculated as the leftover | The ledger closes automatically, hiding errors | Ask for an independent ET estimate |
| Only one year is compared | Weather and storage may dominate | Request several years on each side |
| Samples miss storms | Export may be badly wrong | Sample across low and high flows |
| Gauge is far downstream | A local effect is blended with much other water | Check near the project *and* downstream |
| Vegetation regrows | Early effects may not persist | Track over time |

"Unpaved" does not guarantee that water soaks in. An EPA-hosted document notes that compacted unpaved parking areas should be treated as impervious. [yosemite.epa.gov](https://yosemite.epa.gov/oa/eab_web_docket.nsf/Attachments%20By%20ParentFilingId/DFAFE8750D6B5A1585257C51005674E5/$FILE/EPA-BAFB-00001211%20(1314-1321).pdf)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: test this study  
> A 300 ha catchment is partly cleared and paved, and all changed land drains to the gauge.
>
|  | Before | After |
| --- | --- | --- |
| P (mm) | 900 | 960 |
| Q (mm) | 270 | 420 |
| ΔS (mm) | 0 | −10 |
| Control Q (mm) | 290 | 320 |
| Nitrate-nitrogen (mg/L) | 2.0 | 2.0 |
>
> The study claims: "More rain explains the extra runoff. Nitrate concentration is unchanged, so no extra nitrogen goes downstream."
>
> Balance the water, split the runoff change, estimate the impact, test both claims and request evidence.

> [!check]- Answer & Why  
> **ET:** before $900-270-0=630$ mm; after $960-420-(-10)=550$ mm.
>
> **Split:** $150 = 60 + 80 + 10$ (more rain, less ET, less water going into storage).
>
> **BACI:** $150-30=120$ mm, or $120\times300\times10=360{,}000$ m³ per year.
>
> **Nitrogen:** export goes from $5.4$ to $8.4$ kg/ha. That is 3.0 kg/ha more, or 900 kg per year over 300 ha. Same concentration × more water = more mass.
>
> **Verdicts:** the rain claim is **overstated**, since weather explains only part of the rise. The "no extra nitrogen" claim is contradicted by the mass calculation. The 900 kg is a raw change, not all attributable to clearing.
>
> **Request:** multi-year records, control matching, control nitrate data and storm sampling.

> [!question] Transfer: trees for carbon  
> A carbon project will plant trees on 500 ha of pasture that makes up a whole catchment. It says: "Rain will not change, so downstream water will not change."
>
> Now P = 700 mm, ET = 560 mm and ΔS = 0. A projection for the grown forest gives ET = 650 mm, with P and ΔS unchanged. Test the claim.

> [!check]- Answer & Why  
> Runoff now is $700-560=140$ mm. Projected runoff is $700-650=50$ mm.
>
> That is 90 mm less, a 64% drop, or $90\times500\times10=450{,}000$ m³ less per year.
>
> The claim does not follow, because more ET leaves less water for the stream. But 450,000 m³ is a **projection**. Its size is unverifiable until the ET estimate is tested, for example against comparable planted and unplanted catchments over several years. A carbon gain also does not show that the water effect is acceptable.

### Retention Anchors

**Decision triggers**

- "Rain did not change, so runoff did not": check ET and storage.
- "Concentration did not change, so load did not": multiply by water volume.
- "No effect on site": find the watershed and look downstream.

**Invariants**

- $P = ET + Q + \Delta S$, when no other water crosses the boundary.
- Export (kg/ha) = C (mg/L) × Q (mm) ÷ 100.
- Impact = change at the site − change at the control.

**Error traps**

- Treating the project fence as the watershed boundary.
- Dropping the sign of ΔS or of the control's change.
- Using yearly totals to settle a single-storm flood claim.
- Treating a leftover term as a measurement.
