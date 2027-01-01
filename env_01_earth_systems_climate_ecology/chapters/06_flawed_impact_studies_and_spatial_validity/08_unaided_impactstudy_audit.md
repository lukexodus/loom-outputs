## Unaided Impact-Study Audit

### Advance Organizer

**Goal.** Given a land-use study you have never seen, you can find its flaws, rank the ones that could **reverse its conclusion**, and specify a better study.

A **land-use study** here is a report on what changing the use of land (building, farming, clearing, planting) does to its surroundings.

**You already have these tools:**

| Earlier unit | One-sentence refresher |
| --- | --- |
| Control sites and BACI (ch06.it02) | Impact = change at the affected site − change at a similar unaffected site, both measured before and after. |
| Shifting baselines (ch06.it03) | A "before" measurement taken after damage has started makes later damage look smaller. |
| Fragmentation (ch06.it05) | The same total area split into pieces has more edge and weaker connections. |
| Resolution and zones (ch06.it06) | Averaging over large map blocks can hide or exaggerate a local change. |
| Watershed ledger (ch06.it07) | In the land area draining to one outlet, rain = evapotranspiration (water returned to the air) + runoff + storage change. |

From *Dissect a Study That Claims 'No Impact'* (ch06.it01) you know how to spot an impact claim. From the *Unaided Offset Audit* (ch04.it07) you have three verdicts: **supported**, **overstated**, **unverifiable**.

**When to use this procedure:** whenever a report moves from "we measured things" to "therefore the project is fine (or harmful)."

> [!question] Entry Prediction  
> A 412-page report contains 96 bird surveys. Near a new warehouse, the average number of forest bird species per survey was 30 before construction and 29 after. The report concludes: **"No impact on forest birds."**
>
> Before reading on: could the true impact be much worse than a loss of 1 species? What single piece of information would you ask for?

> [!check]- Answer & Why  
> Yes. Ask what happened over the same period at a **similar place without the project**.
>
> "30 → 29" tells you what changed, not what the project changed. If bird numbers rose across the region after good rains, the site *should* have risen too. The 96 surveys cannot answer this if none were made at a comparison site.

---

### Conceptual Why + Worked Example

#### Why length and data do not make a study valid

A **validity threat** is a specific reason the evidence could point to the wrong conclusion.

More measurements reduce random scatter. They do not repair a design that compares the wrong things. With no comparison site, 9,600 surveys would give a very precise value for "change at the site" and still could not separate the project from the weather.

So audit **fit**, not volume. **Conclusion–evidence match** means checking that each part of the conclusion is backed by a measurement of that same thing:

- **What** quantity is claimed?
- **Where** does the claim apply?
- **When**, over what period?
- **Compared with what?**

#### The five-step audit

```mermaid
flowchart TD
    A["1. Pin the claim: what, where, when, compared with what"] --> B["2. Match each part to evidence"]
    B --> C{"Claimed thing actually measured?"}
    C -- "No" --> D["Broken link: Tier 1"]
    C -- "Yes" --> E["3. List threats and run the flip test"]
    E --> F["Shown flip: Tier 1"]
    E --> G["Could flip, size unknown: Tier 2"]
    E --> H["Changes size only: Tier 3"]
    E --> I["Cosmetic: Tier 4"]
    D --> J["4. Test any no-net-loss ledger"]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K["5. Verdict, redesign, decision rule"]
```

**Ranking validity threats** means ordering flaws by their power to change the answer, not by how easy they are to notice. The **flip test** asks two questions of each flaw:

1. **Direction:** does it push the result *toward* the report's conclusion?
2. **Size:** could the hidden error be large enough to reverse that conclusion?

| Tier | Meaning |
| --- | --- |
| 1 | The claimed thing was never measured, or a recalculation reverses the answer |
| 2 | Pushes toward the claim and could plausibly reverse it, but the size is unknown |
| 3 | Changes the size or certainty, not the answer |
| 4 | Presentation only |

#### Worked example: the warehouse report

All studies in this unit are invented for practice.

The project cleared 40 ha of forest. The report makes two claims:

- **Claim A:** "The project has had no impact on forest birds."
- **Claim B:** "Planting 60 ha of seedlings ensures no net loss of forest habitat."

Buried in the report you find:

| Average forest bird species per survey | Before | After |
| --- | --- | --- |
| Forest beside the project | 30 | 29 |
| Similar reserve 8 km away (Appendix F) | 30 | 36 |

You also find that the "before" surveys were made after the access track had been cut. The study stops at the project fence. The new road splits the remaining forest in two. Species names are spelled inconsistently.

**Step 1: Pin the claim.** Claim A is about birds, beside the project, after construction, and implicitly compared with *what would have happened without it*.

*Why:* "no impact" is always a comparison between two worlds, even when the report does not say so.

**Step 2: Match claim to evidence.** The headline compares the site with its own past. The claim needs a comparison with the site without the project.

*Why:* this is a mismatch, but the appendix lets us repair it.

**Step 3: Recalculate.**

$$
\text{Impact} = (29 - 30) - (36 - 30) = -1 - 6 = -7 \text{ species per survey}
$$

*Why:* the reserve suggests the site might have reached about 36 without the project. The report's own data turn "no change" into a shortfall of 7.

**Step 3, continued: rank the threats.**

| Flaw | Pushes toward the claim? | Flip test | Tier |
| --- | --- | --- | --- |
| Headline ignores the comparison site | Yes | −1 becomes −7 | **1** |
| Baseline taken after the track was cut | Yes, the starting point was already lowered | Size unknown | 2 |
| Forest split in two | Unknown; harm may still be developing | Needs surveys in both pieces over several years | 2 |
| Nothing measured beyond the fence | Does not test either claim as worded | Matters if the claim widens to water or downstream life | 3 |
| Inconsistent spelling | No | Changes nothing, provided species can still be identified | 4 |

*Why the order:* a demonstrated reversal comes before a suspected one. The fence problem is real, but it cannot reverse a claim that is only about birds and forest.

#### Step 4: Testing a "no net loss" mitigation claim

**Mitigation** is action meant to reduce or make up for damage. **No net loss** claims that gains at least equal losses. Ask five questions:

1. **Same kind** of habitat?
2. **Connected place**, ideally the same watershed?
3. Gain measured **against what would happen anyway**?
4. What is the **chance of success**?
5. **When** does the gain actually exist?

Area alone is not enough, so give each area a **habitat score** from 0 (useless to the species of concern) to 1 (as good as an undisturbed reference forest). Then **quality hectares = area × score**.

$$
\text{Net} = A_{\text{planted}} \times (S_{\text{with}} - S_{\text{without}}) \times p \; - \; A_{\text{lost}} \times S_{\text{lost}}
$$

Here $A$ is area, $S$ is score and $p$ is the chance of success. This assumes cleared land scores 0 and failed planting adds nothing.

Suppose the report's appendices give:

- Cleared forest score: 0.8
- Planted site at year 20: 0.6 with planting, 0.3 from natural regrowth without it
- Chance of success: 0.7

$$
\text{Loss} = 40 \times 0.8 = 32
$$

$$
\text{Gain} = 60 \times (0.6 - 0.3) \times 0.7 = 12.6
$$

$$
\text{Net} = 12.6 - 32 = -19.4 \text{ quality hectares}
$$

*Why:* "60 planted minus 40 cleared = 20 ha gained" treats seedlings as mature forest, ignores natural regrowth and assumes nothing fails. Even at year 20 the claim falls short, and in year 1 the gain is close to zero.

Breaking even would take $32 / (0.3 \times 0.7) \approx 152$ ha, if the other assumptions held. The kind and connection questions would still need answers.

#### Step 5: Verdict, redesign, decision rule

**Verdicts.** Claim A is **overstated**: the comparison data point to a loss, although one reserve cannot fix its exact size. Claim B is **overstated**: it fails on the report's own numbers.

**Redesign, aimed at the top flaws:**

- Use several matched comparison sites, surveyed in the same seasons with the same effort.
- Rebuild the baseline from records made before the track, and state that this is weaker than a planned "before" survey.
- Survey both forest pieces, at edges and interiors, across several wet and dry years.
- Count planting gains only after they are measured.

**Decision rule, written before new data arrive:** keep "no impact" only if (site change − comparison change) lies within the ordinary year-to-year spread among comparison sites, and that spread is small enough to detect a loss that matters.

---

### Faded Example

> [!question] Fill the missing steps: the farm cluster  
> **Claim:** "The new farms have not increased nutrient export from the river basin." (**Nutrient export** is the amount of nutrient leaving in the water per unit of time.)
>
> **Evidence:** a 180-page report with 400 water samples from 10 stations, collected in the dry season, one year before and one year after. Values are nitrate concentration in mg/L. Appendix pages are unnumbered.
>
| Station | Before | After |
| --- | --- | --- |
| Average of all 10 | 2.0 | 2.2 |
| F, just below the farms | 2.0 | 5.0 |
| U, upstream of the farms | 2.0 | 1.8 |
>
> **Step 1 (done for you):** *What:* nutrient amount per time. *Where:* leaving the basin. *When:* after the farms, presumably all year. *Compared with:* the basin without the farms.
>
> **Step 2:** Calculate the impact at F using U as the comparison.
>
> **Step 3:** Explain why the 10-station average looks so calm.
>
> **Step 4:** Was the claimed quantity measured? What is missing?
>
> **Step 5:** Put these in tiers: unnumbered pages, averaging, dry-season-only sampling, no flow measurements.
>
> **Step 6:** Give a verdict and a redesign.

> [!check]- Answer & Why  
> **Step 2:** $(5.0 - 2.0) - (1.8 - 2.0) = +3.2$ mg/L. The upstream station fell slightly, so the farms did not inherit a general rise.
>
> **Step 3:** F is one station in ten, so its rise of 3.0 adds only 0.3 to the average. Small falls elsewhere offset part of that. This is the aggregation effect.
>
> **Step 4:** No. The report measured concentration (mg/L), but the claim is about export (mg/s):
>
> $$
> \text{export} = \text{concentration (mg/L)} \times \text{flow (L/s)}
> $$
>
> Flow is missing, and so is the wet season.
>
> **Step 5:**
>
> - **No flow measurements: Tier 1.** The claimed quantity was never measured.
> - **Averaging: Tier 1.** It hides a large local rise that station data reveal.
> - **Dry season only: Tier 2.** Rain can wash much more nutrient off fields, but this report cannot show how much.
> - **Unnumbered pages: Tier 4.**
>
> **Step 6:** The export claim is **unverifiable**. Any wider reassurance that nitrate did not rise is **overstated**, given station F.
>
> **Redesign:** measure concentration and flow together above the farms, below them and at the basin outlet. Sample through wet and dry periods, including storms, over several years. Add a matched stream without new farms. Report each station before any average.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead you | What to do |
| --- | --- | --- |
| No data bound a flaw's size | You invent a number and call it a shown flip | Keep it in Tier 2 and request evidence |
| Several small flaws push the same way | Each looks harmless alone | Also test their combined effect |
| A flaw pushes *against* the claim | You count it as grounds for rejection | Check direction; the conclusion may survive or become stronger |
| Comparison site is also affected, such as downstream | The impact cancels itself out | Verify the comparison is outside the project's reach |
| Comparison site differs for its own reason, such as a local fire | The difference is credited to the project | Use several matched sites |
| One unusually wet or dry survey year | A weather event is treated as the site's climate or normal condition | Survey across several years |
| Recovery drawn as a straight line to the old condition | An assumption is read as a measurement | Ask for measured progress; allow for delay, partial recovery or a different outcome |
| The lost species or place cannot be matched elsewhere | A larger area appears to compensate | Do not net it off; prioritise avoiding the loss |

**Finding a flaw does not prove the opposite claim.** "This study cannot show no harm" is different from "this project caused harm." Say which one your evidence supports.

Habitat scores are judgments too. Recalculate with a reasonable low and high score. If the verdict changes, say that it depends on the score.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the resort report  
> A 312-page report with 1,400 photographs claims **no net loss of mangrove habitat** and **no harm to shore birds** at year 3.
>
> - 10 ha of mangrove (score 0.9) were cleared.
> - 20 ha of seedlings were planted on a mudflat where shore birds feed (score for shore birds: 0.7).
> - Expected mangrove score of the planting at year 3: 0.2. Without planting, the mudflat would have no mangrove (score 0).
> - Seedling survival at 3 months was 96%, and the report assumes this holds at year 3. A similar nearby planting had 50% survival at year 3.
> - Shore birds were counted only inside the resort fence. The mudflat lies outside it.
> - Assume the planted mudflat no longer serves shore birds.
>
> Treat survival as the chance of success. Give a verdict on each claim, rank the three most important flaws and specify a redesign.

> [!check]- Answer & Why  
> **Mangrove ledger, using 50% survival:**
>
> $$
> 20 \times (0.2 - 0) \times 0.5 - 10 \times 0.9 = 2 - 9 = -7 \text{ quality hectares}
> $$
>
> **Using the report's 96%:** $3.84 - 9 = -5.16$. It still fails.
>
> **Mudflat ledger:** $20 \times 0.7 = 14$ quality hectares of shore bird habitat lost. Do not add this to the mangrove ledger, since the habitats and their scores differ.
>
> **Verdicts:** both claims are **overstated**.
>
> **Ranking:**
>
> 1. **Tier 1:** the mangrove gain is far smaller than the loss.
> 2. **Tier 1:** the planting removes mudflat habitat, while bird counts were made somewhere else. The evidence does not match the claim.
> 3. **Tier 3:** the 96% survival assumption. It exaggerates the gain but does not change the verdict.
>
> The photographs do not repair either ledger. The survival figure is an obvious weakness, yet correcting it is not what decides the case.
>
> **Redesign:**
>
> - Avoid converting the feeding mudflat. Look for degraded former mangrove ground, such as abandoned fish ponds.
> - Count shore birds on the mudflat and on matched mudflats, before and after, across seasons and tides.
> - Measure mangrove survival and habitat score over many years, and count only measured gains.
> - **Decision rule:** claim no net loss only when measured, comparison-adjusted gain is at least 9 quality hectares and the replacement causes no unaccounted loss.

> [!question] Transfer: a carbon claim  
> A forest protection project claims **60,000 t of CO2 avoided** over 10 years.
>
> - Protected area: 1,000 ha, each holding carbon equal to 300 t CO2. Assume clearing releases all of it.
> - The report assumes that without protection, 2% of the original area would be cleared each year. That rate comes from a logging boom.
> - No protected forest was lost.
> - Matched unprotected forests lost 0.5% of their original area per year during the same 10 years.
> - Because of the project, loggers cleared an extra 20 ha of similar forest next door.
>
> What net amount do these facts support? Which flaw matters most? Is this carbon removal?

> [!check]- Answer & Why  
> **Report's baseline:** $1000 \times 0.02 \times 10 = 200$ ha, and $200 \times 300 = 60{,}000$ t.
>
> **Comparison-based baseline:** $1000 \times 0.005 \times 10 = 50$ ha, or $15{,}000$ t.
>
> **Leakage (clearing pushed elsewhere):** $20 \times 300 = 6{,}000$ t.
>
> **Net:** $15{,}000 - 6{,}000 = 9{,}000$ t, before any reduction for future reversal risk.
>
> **Verdict:** **overstated**. There is support for some benefit, but not for 60,000 t.
>
> **Ranking:** the unsuitable baseline comes first, removing 45,000 t. Leakage comes second, removing another 6,000 t. Both matter because the claim is a specific quantity that someone may buy or count.
>
> **Not removal:** this is emission *avoidance*. Keeping forest standing prevents a release; the calculation shows no extra CO2 taken out of the air. It also does not guarantee the benefit will last, because of fire, pests or later logging.
>
> **Evidence request:** how comparison forests were matched, and clearing data for a wider ring around the project.

---

### Retention Anchors

**Decision triggers**

| When you see... | Ask... |
| --- | --- |
| "No change" | Compared with what would have happened? |
| A basin or regional average | What happened at the places nearest the project? |
| Concentration, but a claim about totals | Where are the flow and time? |
| "We planted more than we cleared" | Same kind, what quality, what gain over no action, how likely, and when? |
| Hundreds of pages | Which measurement supports this sentence of the conclusion? |

**Invariants**

- Impact is a difference between what happened and a credible estimate of what would have happened.
- Evidence must match the claim's quantity, place, time and comparison.
- Rank by power to change the answer.
- A promised gain is not a measured gain.

**Error traps**

- Treating volume of data as validity.
- Listing ten flaws without saying which one decides the case.
- Saying "disproved" when you have shown only "unsupported."
- Netting one kind of habitat against another.
- Proposing "collect more data" without saying what, where, when and which result would change the verdict.
