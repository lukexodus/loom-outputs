## Chapter 6 Synthesis: Flawed Impact Studies and Spatial Validity

**The chapter in one sentence:** an impact verdict holds only if it compares the right quantity, in the right places, over the right time, against a credible account of what would have happened.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CLAIM["Impact claim: what did the project change?"] --> CF["Compare what happened with what would have happened"]

    CF --> BA["Before-after alone mixes project effect with other changes"]
    BA -->|"add a matched control"| BACI["BACI: change at site minus change at control"]

    CF --> TIME["Time: compared with which past state?"]
    TIME --> SHIFT["Late baseline hides earlier loss"]

    CF --> SPACE["Space: where did the study look?"]
    SPACE --> FENCE["Carriers move effects past the fence line"]
    FENCE --> REACH["Control within reach subtracts shared harm"]
    REACH --> BACI
    FENCE --> CUM["Other pressures add to a cumulative total"]
    SHIFT --> CUM

    SPACE --> FRAG["Fragmentation: less interior, lower connectivity"]
    SPACE --> MAP["Pixel size and zone lines can hide local damage"]
    SPACE --> SHED["Watershed: P = ET + Q + change in storage"]
    SHED --> LOAD["Load depends on concentration and water volume"]

    BACI --> AUDIT["Audit: which flaw most changes the answer?"]
    CUM --> AUDIT
    FRAG --> AUDIT
    MAP --> AUDIT
    LOAD --> AUDIT
    AUDIT --> VERDICT["Verdict: supported, unsupported, or disproved"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask | Use B when you ask | Failure mode if swapped |
| --- | --- | --- | --- |
| **A:** Before–after change / **B:** BACI estimate | What changed here? | How much of the change can be attributed to the project? | Weather or regional trends get credited to the project |
| **A:** Control site / **B:** Historical reference | What would have happened without the project? | What condition did this system have at a stated earlier time? | A degraded control is treated as healthy, or an old state as the no-project outcome |
| **A:** Off-site effect / **B:** Cumulative impact | What reaches beyond the footprint? | What do all pressures add up to for one resource? | A small project share hides a large shared total |
| **A:** Habitat area / **B:** Fragmentation | How much habitat remains? | How is it arranged, and for which species? | Equal hectares are treated as equal value |
| **A:** Interior habitat / **B:** Connectivity | Is there enough room away from edges? | Can the organism move between patches? | A corridor is assumed to restore lost interior |
| **A:** Pixel size / **B:** Zone boundaries | What is the smallest feature the map can show? | How are mapped values grouped? | A missed feature or a diluted hotspot reads as "no impact" |
| **A:** Concentration / **B:** Load | How strong is it in the water? | How much material left the watershed? | Higher flow exports more while concentration stays flat |
| **A:** "Unsupported" / **B:** "Disproved" | Does the evidence fail to establish the claim? | Does the evidence show the claim is false? | A weak study is read as proof of the opposite |

### Interleaved Practice Set

> [!question] Problem 1: "The water is no dirtier"  
> A hillside is partly cleared for a project. A matched, unaffected watershed serves as control. Rain is 2,000 mm in every period at both places. Storage change is zero and no other water crosses the boundaries. Concentrations are flow-weighted annual means.
>
| Watershed | Period | ET (mm) | Sediment (mg/L) |
| --- | --- | --- | --- |
| Project | Before | 1,500 | 40 |
| Project | After | 1,200 | 40 |
| Control | Before | 1,500 | 30 |
| Control | After | 1,400 | 30 |
>
> The report says: "Rain and concentration did not change, so the project had no effect." Test the claim with a number.

> [!check]- Answer & Why  
> **1. Find runoff** with $Q = P - ET - \Delta S$.
>
> - Project: 500 mm before, 800 mm after.
> - Control: 500 mm before, 600 mm after.
>
> **2. Find export** with $C \times Q \div 100$.
>
> - Project: 200 → 320 kg/ha per year.
> - Control: 150 → 180 kg/ha per year.
>
> **3. Apply BACI.**
>
> $$
> (320 - 200) - (180 - 150) = +90 \text{ kg/ha per year}
> $$
>
> **Why:** unchanged rain does not mean unchanged runoff, and unchanged concentration does not mean unchanged load. The estimated project effect is 90 kg/ha per year of extra sediment, assuming the control shows how the project watershed would have changed.

> [!question] Problem 2: "Forest area is almost unchanged"  
> A square forest measures 1,000 m × 1,000 m. A 10 m road will cut it into two nearly equal halves, each about 500 m × 1,000 m. Edge effects for a particular bird reach 100 m inward. A map with 30 m pixels and majority-rule labels reports "no change detected."
>
> Estimate the interior habitat before and after, and explain the map result. Ignore the road's width in the area arithmetic.

> [!check]- Answer & Why  
> **Before:** interior is 800 m × 800 m = **64 ha**.
>
> **After:** each half has 300 m × 800 m = 24 ha, so the total is **48 ha**.
>
> Interior falls by **16 ha, or 25%**, although total area barely changes.
>
> **The map:** a 10 m road crossing a 30 m pixel covers about a third of it when it runs straight along the grid. Forest keeps the majority, so the road can disappear from the map.
>
> **Still unknown:** whether the bird will cross the road. Loss of interior follows from the stated edge distance, but loss of connectivity needs movement evidence.

> [!question] Problem 3: "Only 5%"  
> Seagrass in a bay covered 400 ha in 1970, 250 ha in 2000 and 200 ha in 2020. A new project will remove 10 ha and reports "only a 5% loss." Three other approved projects will remove 8, 12 and 10 ha. Assume the areas do not overlap and nothing recovers.
>
> What should the report add?

> [!check]- Answer & Why
>
> - **This project against 2020:** 10 ÷ 200 = 5%. The arithmetic is correct.
> - **All approved projects against 2020:** 40 ÷ 200 = **20%**.
> - **Total loss from 1970:** the bay would have 160 ha left, so (400 − 160) ÷ 400 = **60%**.
>
> **Why:** the 5% figure answers a narrow question. It omits the other pressures and the loss that happened before the chosen baseline.
>
> **Caution:** 1970 is the earliest record given, not proof of the natural state. The 60% also combines past and expected losses, and none of it should be attributed to this project alone.

> [!question] Problem 4: Which flaw decides?  
> A 400-page study covers a 1,000 ha region divided into two 500 ha zones. The rule is that no zone may lose more than 8% of its forest, and both zones start fully forested. A 60 ha clearing is split evenly by the zone line. The official zones are meant to represent two village catchments, but the true catchment boundary puts all 60 ha in one of them. Both true catchments are also 500 ha.
>
> The study also has unlabelled photos and an incomplete insect list. Which flaw matters most for the forest-limit verdict?

> [!check]- Answer & Why  
> **The zone boundary matters most.**
>
> - Official zones: 30 ÷ 500 = 6% each, so both pass.
> - True catchments: 60 ÷ 500 = 12% in one and 0% in the other, so one **fails**.
>
> The total stays at 60 ha, but the verdict reverses. The photo and insect-list problems may matter for other claims, but they do not change this calculation.
>
> **Why:** rank flaws by their power to change the answer. The boundary here is justified by what the zones are meant to represent, not by which result it produces.

### Novel Transfer Challenge

> [!question] The bridge and the fireflies  
> A brightly lit bridge opens over a mangrove river known for firefly displays. Counts are averages from the same survey method and season.
>
| Location | Before | After |
| --- | --- | --- |
| Beside the bridge | 200 | 150 |
| Control, 300 m downstream, visibly lit by the bridge | 220 | 180 |
| Far site, dark, similar habitat, tracked the bridge site for three years before | 240 | 228 |
>
> The study concludes: "The bridge caused a loss of only 10. A satellite night-light map with 500 m pixels shows no clear change. Impact is negligible." A resort with outdoor lighting is also planned across the river.
>
> Audit the conclusion. Give a revised estimate, a verdict and the next measurement you would take.

> [!check]- Answer & Why  
> **1. The chosen control is within reach.**  
> The study calculated (150 − 200) − (180 − 220) = −10. The nearby site is lit by the bridge, so it may share the harm, which then gets subtracted away.
>
> **2. Use the better control.**
>
> $$
> (150 - 200) - (228 - 240) = -38
> $$
>
> The far site has a stronger case: it is dark, has similar habitat and tracked the bridge site before. It should still be checked for other differences arising after the bridge opened.
>
> **3. The satellite map does not settle it.**  
> A 500 m pixel can average away a narrow strip of intense light. It also does not directly measure light at the mangrove leaves or count fireflies.
>
> **4. Cumulative and spatial questions remain.**  
> The resort could add light to the same habitat. The bridge might also separate groups of fireflies, but that is a hypothesis until movement or distribution evidence supports it.
>
> **5. Verdict.**  
> "Negligible impact" is **unsupported**. The better comparison suggests about 38 fewer fireflies per standard survey than expected. Report the survey spread and counting error before treating that figure as precise.
>
> **6. Next measurement.**  
> Before the resort opens, measure ground-level light and repeat firefly counts at increasing distances from the bridge, with dark sites for comparison, over several nights and seasons.
>
> - Losses concentrated where bridge light is strongest, fading with distance, would **strengthen** the lighting explanation.
> - Similar declines at matched dark sites would **weaken** it.
