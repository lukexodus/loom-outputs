## Capstone: Three-Lens Verdict on a Mixed Dossier

### Advance Organizer

**Goal.** Take a *dossier* (a bundle of documents about one place) and judge every important claim in it without help.

**Prerequisite refreshers**

| Skill | One-sentence refresher |
| --- | --- |
| Offset audit (ch04.it07) | Net benefit is what happened minus what would have happened anyway, after leakage and reversal risk. |
| Impact-study audit (ch06.it08) | Compare the change at the affected site with the change at a matched untouched site, inside a boundary wide enough to catch the effects. |
| Projection audit (ch08.it05) | A projection is an if–then statement tied to a scenario, a reference period and a spread of model runs. |
| Intervention audit (ch08.it06) | Trace second-order effects, check for alternative stable states, and write down a prediction and a stop trigger before acting. |

**When to use this.** Use it when several documents are offered as one case, especially when each looks reasonable alone.

**Three new tools**

- **Three-lens audit:** examine each claim for its *budget* (do the energy or mass accounts close?), its *tipping* risk (can the system jump, or fail to come back?) and its *spatial* validity (was the right area measured against the right comparison?).
- **Cross-document contradiction check:** find the same land, tonne, water or year in two documents and test whether both descriptions can be true.
- **Confidence-graded verdict:** give each claim a verdict (**supported**, **overstated** or **unverifiable**) and, separately, a confidence grade.

| Confidence | Test |
| --- | --- |
| **High** | The verdict holds even if each unknown is set in the claim's favour, within physically reasonable limits. |
| **Medium** | The verdict rests on a stated, plausible assumption that the dossier does not test. |
| **Low** | One plausible new measurement could reverse the verdict. |

> [!question] Entry Prediction  
> A district emits 60,000 tonnes (t) of CO₂ per year. Its pledge says: "We planted 5,000 hectares (ha). Each hectare absorbs 12 t CO₂ per year. We are therefore net zero."
>
> The multiplication is correct. Write down three ways the conclusion could still fail, including one that you could only find by reading a *different* document.

> [!check]- Answer & Why
>
> - **The rate:** 12 t/ha/yr may be a hoped-for figure, not a measured one.
> - **The comparison:** the land might have gained carbon without planting.
> - **The other document:** whatever used the land before may have moved elsewhere and cleared something. A land-cover map or water study may show this while the pledge does not.
>
> Correct arithmetic shows only that the numbers agree with each other. It does not show that they describe the world.

### Conceptual Why + Worked Example

#### Why three lenses, then a cross-check

Each lens catches a failure the others can miss. A carbon ledger can close while the study boundary leaves out the damage. A well-designed local study can say nothing about whether a lake will return to its old state. A document can pass all three and still conflict with its neighbour.

A single "true" or "false" for the whole dossier destroys information. One document may contain a sound calculation, an exaggerated headline and an untested promise. The decision-maker needs to know which is which, how firm each finding is and what to measure next.

```mermaid
flowchart TD
    A["Claim register: claim, unit, place, period, compared with what"] --> B["Budget lens"]
    A --> C["Tipping lens"]
    A --> D["Spatial lens"]
    B --> E["Cross-document check: same land, tonne, water, year"]
    C --> E
    D --> E
    E --> F["Verdict plus confidence, one per claim"]
    F --> G["Evidence request, written prediction, stop trigger"]
```

#### The Marrow Lake dossier

The places and local figures in this unit are invented for training. "Similar lakes" and annex data are part of the fictional record.

| Document | Headline claims | Supporting data |
| --- | --- | --- |
| **P: Projection** | P1: "The district will warm 0.7 °C by 2050." P2: "A mild 2026 confirms warming is slow." P3: "No local threshold will be reached." | Reference period 2001–2020. Global CO₂ emissions fall steadily from 40 billion tonnes (Gt) per year in 2027 to zero in 2050. 650 Gt emitted from the period's midpoint to 2026. District warms 1.4 °C per 1 °C globally. |
| **O: Offset pledge** | O1: "The district will be net zero by 2030." | 5,000 ha of grazed rangeland planted at the start of 2023. Claimed 12 t CO₂/ha/yr. Sample plots measure 4; unplanted comparison plots gain 1. A 20% buffer (credits held back against loss). |
| **L: Land-use study** | L1: "The planting has no effect on the lake." | Before–after measurements inside the planted area only. |
| **I: Intervention** | I1: "Adding predator fish will clear the murky lake by 2029, permanently." | Phosphorus (the nutrient limiting algae here) flows, listed below. |
| **Annex** | None | Herders moved off the rangeland and cleared 600 ha of wetland forest, releasing 300 t CO₂/ha (satellite images and herder survey). |

#### Step 1: Budget lens

*Why first:* a claim that breaks conservation of mass or energy cannot be rescued by good site design.

**Temperature cross-check (P1).** Steadily falling emissions form a triangle on a time-series graph:

$$
\tfrac12 \times 40 \times 24 = 480 \text{ Gt CO}_2
$$

Total since the reference midpoint is $650 + 480 = 1130$ Gt. Using about 0.45 °C of global warming per 1,000 Gt CO₂:

$$
1.13 \times 0.45 \approx 0.51\ ^\circ\text{C global},\qquad 0.51 \times 1.4 \approx 0.71\ ^\circ\text{C local}
$$

The 0.7 °C is consistent *for that scenario*. If emissions instead stayed at 40 Gt/yr, the total would be $650 + 960 = 1610$ Gt, giving about 1.0 °C locally. This shortcut counts CO₂ only, so it is a consistency check, not a second projection.

**Carbon ledger (O1), 2023–2026**

| Entry | Calculation | t CO₂ removed |
| --- | --- | --- |
| Claimed | $12 \times 5000 \times 4$ | 240,000 |
| Measured growth | $4 \times 5000 \times 4$ | 80,000 |
| Minus growth that would have happened anyway | $1 \times 5000 \times 4$ | −20,000 |
| Minus leakage (damage pushed elsewhere) | $600 \times 300$ | −180,000 |
| **Physical net** | $80{,}000 - 20{,}000 - 180{,}000$ | **−120,000** |

So far the project has added CO₂ to the air. At a net gain of $3 \times 5000 = 15{,}000$ t/yr, repaying the deficit takes another 8 years, if the rate holds.

Now test O1 generously. Ignore leakage and suppose growth reaches the claimed 12 t in 2030. The additional removal is $(12-1) \times 5000 = 55{,}000$ t, or 44,000 t after the buffer. Both fall short of 60,000 t. *Why do this:* a finding that survives generous assumptions earns high confidence.

**Phosphorus ledger (I1), lake water, t per year**

$$
\text{change} = (\underbrace{6}_{\text{streams}} + \underbrace{2}_{\text{bottom mud}}) - (\underbrace{3}_{\text{river out}} + \underbrace{4}_{\text{settling}}) = +1
$$

The stock is rising. Stream input was 4 t/yr before 2022, so it is up 50%. Adding predator fish does not directly reduce any incoming flow.

#### Step 2: Tipping lens

*Why:* a budget gives direction and size, but not whether reversing the input reverses the outcome.

- **Lake.** Predator fish eat small fish, more water fleas (tiny grazers) survive, and they eat more algae. This trophic cascade could clear the water for a time. Records from similar lakes show they turn murky above about 5.5 t/yr of stream phosphorus, but clear again only below about 3. That is hysteresis: the way back differs from the way in. At 6 t/yr, the lake is far from the return threshold.
- **Forest.** Fire can return stored carbon to the air within days. Fossil CO₂ that it was meant to balance has a long tail lasting centuries or more. This is a durability mismatch.
- **Threshold claim (P3).** An average temperature does not show how often fire weather or heatwaves occur. P gives no frequencies and no local thresholds.

P2 also fails here: one mild year is weather plus internal variability. Climate evidence is the long-run pattern.

#### Step 3: Spatial lens

- L measured only inside the planting. It could not detect effects in the wetland or lake, and it has no comparison site. The relevant boundary is the watershed (all land draining to the lake).
- O drew its accounting boundary around the trees, leaving out where the cattle went.
- P's local ratio comes from a large-area calculation. It may miss differences between lake shore and hills.

#### Step 4: Cross-document contradiction check

```mermaid
flowchart LR
    O["O: rangeland planted"] --> H["Annex: herders move"]
    H --> W["Annex: 600 ha wetland forest cleared"]
    W --> C["CO2 released"]
    W -.->|"possible, untested"| P["I: stream phosphorus 4 to 6 t per year"]
    P --> M["I: lake murky"]
    L["L: no effect on lake"] -.->|"did not measure"| M
    T["P: warming district"] -.->|"fire risk, unquantified"| O
```

| Shared item | Conflict |
| --- | --- |
| Land | O counts gains on the rangeland; the annex shows losses its boundary omits. |
| Lake | L asserts no effect; I records a 50% rise in input over the same years. |
| Future forest | O treats storage as secure; P cannot show that fire risk stays unchanged. |

The wetland link to phosphorus is **not established**. Fertiliser use or a run of wet years are competing explanations. Rejecting L1 does not prove its opposite.

#### Step 5: Confidence-graded verdicts

| Claim | Verdict | Confidence | Deciding reason | Evidence that could change it |
| --- | --- | --- | --- | --- |
| P1 as an unconditional forecast | Overstated | High | One scenario presented as "will" | Restatement as conditional, with scenarios and run spread |
| P1 as "about 0.7 °C *if* emissions follow this path" | Supported | Medium | Cross-check agrees; local ratio untested | Downscaled ensemble, other gases |
| P2 | Overstated | High | One year cannot set a trend | A long record, judged as a trend |
| P3 | Unverifiable | High | No threshold or frequency data | Fire-weather and heat frequencies, lake temperature limits |
| O1 | Overstated | High | Falls short even with generous assumptions | Much larger verified cuts or removals |
| L1 | Unverifiable | High | Boundary and design cannot detect the effect | Watershed sampling with matched control streams |
| I1, "permanently" | Overstated | Medium | Input is well above the borrowed return threshold | This lake's own threshold evidence |
| I1, temporary clearing | Unverifiable | High | No trial or comparison | Controlled pilot in enclosed lake sections |

**Decision.** Withdraw the net-zero claim. Trace and reduce phosphorus sources before large-scale stocking. Run a pilot with untouched comparison sections and write the prediction first, for example: "Treated water will be clearer than comparison water for two summers." Revise if the difference disappears in the second summer. Request wetland-to-lake sampling and a background clearing rate from a matched district.

### Faded Example

**Kestrel Coast dossier**

- **Pledge:** 200 ha of planted mangroves (salt-tolerant shore trees) claim to offset a ferry fleet's 2,000 t CO₂/yr. Claimed rate 10 t/ha/yr; measured 6; unplanted mudflat 1; buffer 25%. Planting began in 2022 and no displaced activity was found.
- **Study:** fish per survey line in a no-fishing zone rose from 40 to 60 between 2022 and 2026. At the outside comparison site they rose from 40 to 52.
- **Projection:** "The reef will stay healthy to 2050." Its scenario reaches 1.5 °C global warming in 2040 with no later fall. Its reference table puts the warm-water reef threshold at 1.0–1.5 °C.
- **Map annex:** the mangroves were planted inside the study's comparison site.

> [!question] Complete the missing steps
>
> 1. Budget: creditable removal = ( ___ − ___ ) × 200 × ___ = ___ t/yr, covering ___% of emissions.
> 2. Study: estimated ban effect = ___ − ___ = ___ fish per survey line.
> 3. Tipping: by 2040 the scenario is at the ___ of the threshold range, so the reef claim is ___ (confidence: ___).
> 4. Cross-check: the conflict is ___. If mangroves added fish to the comparison site, the ban effect is ___estimated.
> 5. Give a verdict and confidence for "the fleet is fully offset" and for "the ban added 20 fish per survey line."

> [!check]- Answer & Why
>
> 1. $(6-1) \times 200 \times 0.75 = 750$ t/yr, covering **37.5%**. Subtract the comparison gain before applying the buffer to the additional removal.
> 2. $20 - 12 = 8$ fish. The other 12 is the change seen without the ban, assuming the sites are otherwise matched.
> 3. **Top** of the range, so the claim is **overstated**, **medium** confidence. The threshold is a global range applied locally; an untested local refuge could matter.
> 4. The comparison site is no longer untouched because it received the planting. The ban effect would be **under**estimated, since extra fish inflate the comparison change.
> 5. **Fully offset:** overstated, high confidence. Even the claimed 10 t gives only $(10-1) \times 200 \times 0.75 = 1350$ t. **20 fish:** overstated, high confidence, because the outside site also rose. The replacement figure of 8 is **low** confidence: request an unplanted matched comparison site.

### Boundary Conditions & Failure Modes

| Situation | Failure | Response |
| --- | --- | --- |
| A needed number is absent | Inventing it and reporting a firm result | Test a plausible range; if the verdict changes, grade it low or call the claim unverifiable. |
| A lens has nothing to act on | Manufacturing a concern | Record "not triggered" and why. |
| Documents use different reference periods or units | Declaring a false contradiction | Convert to a common unit and period first. |
| Two documents agree | Treating agreement as independent proof | Check whether both copied one source. |
| No early-warning signs appear | Concluding no tipping risk | Signals such as slower recovery or rising variability can miss a tip. |
| The case is severe but unlikely | Deleting it because it is unlikely | Rate likelihood and consequence, and give weight to irreversibility. |
| Confidence is high | Reading it as "high risk" | Confidence describes the evidence for a verdict; risk describes what could happen. |

The lenses cannot create missing evidence, and a lens-by-lens pass can still miss a process that no document mentions. State what was outside your review.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: Highmoor dossier  
> Peat is waterlogged soil made of partly rotted plants.
>
> - **Projection:** "Rainfall will rise 10% by 2060, so the peat will stay wet." Appendix: 20 model runs range from −15% to +10%, averaging −4%.
> - **Pledge:** 1,000 ha of drained peat planted with timber "removes 20,000 t CO₂ each year." Trees absorb 20 t/ha/yr; drained peat releases 35; intact wet peat nearby removes a net 1.
> - **Study:** river samples taken upstream of the plantation in 2021 and 2026 show no change, so "there is no water impact."
> - **Intervention:** "Blocking the drains will restore the original peatland in 2 years." Annex: 300 mm of peat has been lost; intact peat builds about 1 mm per year.
>
> Audit with all three lenses, find the contradictions, and give graded verdicts with the evidence you would request.

> [!check]- Answer & Why  
> **Budget.** Project balance is $20 - 35 = -15$ t/ha/yr. Against intact peat it is $-15 - 1 = -16$, or **16,000 t CO₂ added per year**. The claim has the wrong sign.
>
> **Tipping.** Rebuilding the lost depth takes about $300 \div 1 = 300$ years. Restoring water and restoring the former peat store are different outcomes.
>
> **Spatial.** Water flows downstream, so upstream samples cannot detect the plantation's effect.
>
> **Contradictions.** Rainfall is offered as proof of wet peat while drains remove its water. The pledge depends on drained-land timber, while the intervention would end that drainage, so its future growth figure may no longer apply.
>
| Claim | Verdict | Confidence | Request |
| --- | --- | --- | --- |
| Rain will rise 10% | Overstated | High: the wettest run is presented as certain | Full spread under stated scenarios |
| 20,000 t removed yearly | Overstated (reversed) | High: still negative without the comparison | Measured peat and tree flows |
| No water impact | Unverifiable | High: wrong sampling location | Downstream and matched-river sampling |
| Original state in 2 years | Overstated | High: even tripled build-up needs about 100 years | Water levels and emissions after a controlled rewetting |
>
> Do not conclude that drain blocking is useless. It may greatly reduce emissions; this dossier does not measure by how much.

> [!question] Transfer: a city roof programme  
> A city raises the albedo (fraction of sunlight reflected) of 2 km² of roofs from 0.2 to 0.6. Average incoming sunlight there is 200 W/m². It claims: (a) "This measurably cools the planet," and (b) "Summer 2026 was 1 °C cooler than 2025, proving the roofs work locally."
>
> Earth's area is about $5.1 \times 10^{14}$ m². Total human-caused warming push (forcing) is roughly 3 W/m². Judge both claims.

> [!check]- Answer & Why  
> **Energy budget.** Extra reflection is $(0.6 - 0.2) \times 200 = 80$ W/m². Over $2 \times 10^6$ m², that is $1.6 \times 10^8$ W. Spread over Earth:
>
> $$
> \frac{1.6 \times 10^8}{5.1 \times 10^{14}} \approx 3 \times 10^{-7}\ \text{W/m}^2
> $$
>
> This is about one ten-millionth of 3 W/m², and an upper estimate because some reflected light is absorbed on its way out.
>
> **(a) Overstated, high confidence.** The effect exists in the energy budget but is far too small to detect globally.
>
> **(b) Unverifiable as proof, high confidence.** Two summers mix weather with any roof effect, with no comparison area. Request several years of before and after data from roof districts and matched districts (BACI: Before–After–Control–Impact).
>
> Less absorbed sunlight makes cooler roofs physically expected. The size of any neighbourhood air cooling remains unmeasured. The tipping lens is not triggered by the information given.

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| "Net zero" or "offsets" | Build the ledger: measured, comparison, leakage, reversal. |
| "Will" about the future | Ask: under which scenario, against which period, with what spread? |
| "No impact" | Ask whether the design and boundary could have detected one. |
| "Restore" or "permanent" | Compare the forward threshold with the return threshold. |
| A recent season used as proof | Separate weather from long-run statistics. |
| Several documents | Trace each shared place, tonne, flow and year across them. |

**Invariants**

- Change in stock = inflows − outflows.
- Net effect = the difference between the world with the action and the world without it.
- Every verdict carries a confidence grade, a deciding reason and evidence that could change it.

**Error traps**

- A dossier does not need one true-or-false answer. Judge claim by claim.
- An offset purchase or planting does not guarantee net removal.
- Removing the pressure does not guarantee a straight return to the old state.
- One mild or extreme season does not establish a climate trend.
- "Unverifiable" does not mean "false," and rejecting a claim does not prove its opposite.
