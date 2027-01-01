## How the Map Changes the Verdict: Resolution and Zones

### Advance Organizer

**Goal.** Take one land-cover map, summarize it in different ways, and decide whether a study's verdict survives. *Land cover* means what is on the ground, such as forest, water or bare soil.

**What you already have**

- **Boundaries and cumulative effects:** the study boundary decides which effects get counted and which are missed.
- **Areas and map scale:** area grows with the square of length, and a 100 m × 100 m square is 1 hectare (ha).
- **Averages, spread and tallies:** one average can hide very unequal values, so also check the range and count how many exceed a limit.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Spatial resolution** | The size of the smallest square the map records. Each square is a *pixel*. Smaller pixels mean finer resolution. |
| **Aggregation-zone effect** | The same data give different results when you move the lines around the areas you total up (the *zones*). |
| **Sampling coverage** | The share of the area that was actually observed, both overall and within each zone. |

**When to use this procedure:** whenever a claim says "only X% was affected", "no area exceeded the limit" or "we found no damage".

> [!question] Entry Prediction  
> A road is built through a 36 ha forest. Each cell below is a 100 m pixel. **X** is cleared and · is forest. North is at the top.
>
|  | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | · | · | **X** | · | · | · |
| 2 | · | · | **X** | · | · | · |
| 3 | · | · | **X** | · | · | · |
| 4 | · | · | **X** | · | · | · |
| 5 | · | · | **X** | · | · | · |
| 6 | · | · | **X** | · | · | · |
>
> Now redraw it with 300 m pixels. Each large pixel takes whatever covers **most** of it (the *majority rule*). How much cleared land will the new map show?

> [!check]- Answer & Why  
> **None.** Each 300 m pixel holds 9 small cells. The road fills at most 3 of those 9, so forest wins the majority every time. The road is still on the ground, but the map has no way to record a minority inside a pixel.

### Conceptual Why + Worked Example

#### Why the steps work

A zone's result is a ratio:

$$
\text{share cleared} = \frac{\text{cleared area in the zone}}{\text{total area of the zone}}
$$

- **Changing zone lines** changes which cleared cells share a denominator. A concentrated strip can be spread thinly over several zones or packed into one.
- **Changing pixel size** with the majority rule replaces many cells with one label. The minority inside each pixel is discarded.

So you test a verdict by changing these choices on purpose and watching what moves.

```mermaid
flowchart TD
    A[Write down claim, limit and finest map] --> B[Count cleared area at finest resolution]
    B --> C[Re-summarize at a second pixel size]
    C --> D[Re-summarize under two zonings]
    D --> E[Check sampling coverage by zone]
    E --> F{Same verdict every way?}
    F -->|Yes| G[Report that it holds across these choices]
    F -->|No| H[Report which choices it depends on]
```

#### The worked case

**The claim:** "Clearing is 17% of the region, below our 25% limit. We divided the region into three strips running east–west, and none exceeds the limit. There is no significant local damage."

The limit here is invented for practice: an area is flagged if **more than 25%** of it is cleared. Before the road, all 36 cells were forest, so every X is new clearing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 410" width="100%" style="max-width:460px" role="img" aria-label="Four summaries of one road through a forest: fine pixels, coarse pixels, and two sets of zones">  
<title>One road, four summaries (svg_diagram)</title>  
<rect x="0" y="0" width="360" height="410" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="11" fill="`#111111`">  
<text x="24" y="30">A. 100 m pixels: 17% cleared</text>  
<text x="192" y="30">B. 300 m pixels: 0% cleared</text>  
<text x="24" y="230">C. Strips running east–west</text>  
<text x="192" y="230">D. Strips running north–south</text>  
</g>  
<g fill="`#3f6b4a`">  
<rect x="24" y="40" width="144" height="144" />  
<rect x="192" y="40" width="144" height="144" />  
<rect x="24" y="240" width="144" height="144" />  
<rect x="192" y="240" width="144" height="144" />  
</g>  
<g fill="`#e8b55d`">  
<rect x="72" y="40" width="24" height="144" />  
<rect x="72" y="240" width="24" height="144" />  
<rect x="240" y="240" width="24" height="144" />  
</g>  
<path d="M48 40V184M72 40V184M96 40V184M120 40V184M144 40V184M24 64H168M24 88H168M24 112H168M24 136H168M24 160H168" stroke="`#ffffff`" stroke-width="1" fill="none" />  
<path d="M48 240V384M72 240V384M96 240V384M120 240V384M144 240V384M24 264H168M24 288H168M24 312H168M24 336H168M24 360H168" stroke="`#ffffff`" stroke-width="1" fill="none" />  
<path d="M216 240V384M240 240V384M264 240V384M288 240V384M312 240V384M192 264H336M192 288H336M192 312H336M192 336H336M192 360H336" stroke="`#ffffff`" stroke-width="1" fill="none" />  
<path d="M264 40V184M192 112H336M24 288H168M24 336H168M240 240V384M288 240V384" stroke="`#111111`" stroke-width="3" fill="none" />  
<g fill="`#ffffff`">  
<rect x="114" y="255" width="36" height="18" />  
<rect x="114" y="303" width="36" height="18" />  
<rect x="114" y="351" width="36" height="18" />  
</g>  
<g font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="132" y="268">17%</text>  
<text x="132" y="316">17%</text>  
<text x="132" y="364">17%</text>  
<text x="216" y="400">0%</text>  
<text x="264" y="400">50%</text>  
<text x="312" y="400">0%</text>  
</g>  
</svg>

*Tan is cleared and green is forest. Thick lines mark large pixels (B) or zones (C and D).*

**Step 1. Count at the finest resolution.** The road covers 6 cells, or 6 ha. The share is $6/36 = 17\%$.  
*Why:* this is your reference. Every other summary is compared with it.

**Step 2. Change the pixel size.** At 300 m, each pixel covers $3 \times 3 = 9$ ha. The two western pixels are each 3/9 cleared and get labeled forest. The map shows 0 ha cleared, a percent change of −100% from 6 ha.  
*Why:* this tests whether the feature is too narrow to survive coarse mapping.

The map also loses the *fragmentation*. At 100 m, the road separates 12 ha of forest in the west from 18 ha in the east. At 300 m, the forest looks fully connected.

**Step 3. Total by the study's zones (C).** Each strip has 12 ha, with 2 ha cleared: 17%, 17%, 17%. No strip is flagged.  
*Why:* this reproduces the study's arithmetic, which turns out to be correct.

**Step 4. Total by a second zoning (D).** Keep the same data and zone size, but turn the strips. The results are 0%, **50%**, 0%. The middle strip is flagged.  
*Why:* holding zone size fixed shows that the position of the lines alone changed the verdict.

| Summary | Region share | Highest zone | Range between zones | Flagged zones |
| --- | --- | --- | --- | --- |
| East–west strips | 17% | 17% | 0 points | 0 of 3 |
| North–south strips | 17% | 50% | 50 points | 1 of 3 |

**The misconception to drop: "the regional average will reveal local damage."** The average is 17% in both rows, while one 12 ha area is half cleared. With equal-sized zones that cover the whole region, the zone shares must average back to the regional share. The average therefore cannot tell you where the damage sits.

**Step 5. Check coverage.** Suppose the field team visited only columns E and F, near an easy entrance, and saw no clearing. Overall coverage is $12/36 = 33\%$. Coverage of the middle north–south strip is **0%**.  
*Why:* "we found nothing" says nothing about places nobody looked.

**Step 6. Give the verdict.** "No significant local damage" is **overstated**. It holds for the study's east–west strips and fails for north–south strips. The road is visible at 100 m and disappears at 300 m.

**Which zoning is right?** Neither is right automatically. Choose zones that match what could be harmed, for example distance from the road or the area an animal population uses. Choose them *before* seeing the results.

Geographers call the pixel-size and zone-line problems together the **modifiable areal unit problem**.

### Faded Example

A new 36 ha forest has one compact clearing. The limit is the same.

|  | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | · | **X** | **X** | · | · | · |
| 2 | · | **X** | **X** | · | · | · |
| 3 | · | **X** | · | · | · | · |
| 4 | · | · | · | · | · | · |
| 5 | · | · | · | · | · | · |
| 6 | · | · | · | · | · | · |

> [!question] Fill in the blanks
>
> 1. **Fine count (done):** 5 ha of 36, or 14%.
> 2. **300 m pixels:** the northeast, southwest and southeast pixels are forest. The northwest pixel is ____, so the map shows ____% cleared.
> 3. **North–south strips:** columns A–B are 3/12 = 25% (not flagged). Columns C–D are ____. Columns E–F are ____.
> 4. **East–west strips:** rows 1–2 are ____, rows 3–4 are ____, rows 5–6 are ____.
> 5. **Coverage:** a team surveyed all of rows 4–6 and reported no clearing. Overall coverage is ____. Coverage of rows 1–2 is ____.
> 6. **Verdict** on "our survey shows the region is uncleared": ____, because ____.

> [!check]- Answer & Why  
> 2. **Cleared**, because 5 of its 9 cells are cleared. The map shows 9/36 = **25%**. The coarse map *inflates* 5 ha into 9 ha, a rise of 80%. Coarsening can exaggerate damage as well as erase it.  
> 3. C–D: 2/12 = **17%**. E–F: **0%**. No north–south strip is flagged, because the clearing is split across two of them.  
> 4. **33%** (4/12, flagged), **8%** (1/12), **0%**. Both zonings add up to 5 ha, which checks your counting.  
> 5. **50%** overall (18/36) and **0%** of rows 1–2.  
> 6. **Unverifiable from that survey**, because it never observed the top half. The full map shows the claim is in fact false. High overall coverage did not protect against a gap in the one place that mattered.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Before and after maps use different pixel sizes | A change of method looks like a change on the ground | Use the same pixels, zones and labeling method for both |
| Zones drawn after seeing the data | Lines can hide damage, or dramatize it (column C alone is 100% cleared) | Fix zones in advance and justify them |
| Narrow features such as roads or strips of trees | A single straight strip narrower than half a pixel vanishes under the majority rule | Use pixels small compared with the feature |
| Coarse data split into small squares | No new detail appears | Obtain data recorded at finer resolution |
| Very fine pixels | Shadows or single tree gaps may be mislabeled | Check some pixels on the ground |

Two further limits apply:

- **Recording fractions helps only partly.** If each 300 m pixel stored "33% cleared" instead of "forest", the total area would be preserved. The road's shape, and the split it causes, would still be lost.
- **A map shows where change is, not what caused it.** Attributing change to a project still needs a before–after comparison with a matched control site.

Real satellite mapping often labels mixed pixels in more complicated ways than a strict majority rule. Ask how the labels were assigned.

When clearing is nearly everywhere or nearly absent, reasonable choices of pixels and zones may all agree. Then the verdict is sturdy, and you can say so.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A pipeline and a work yard are built in a 36 ha forest. Cells are 100 m.
>
|  | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | · | · | · | · | · | · |
| 2 | · | · | · | · | · | · |
| 3 | **X** | **X** | **X** | **X** | **X** | **X** |
| 4 | · | · | · | **X** | **X** | **X** |
| 5 | · | · | · | **X** | **X** | · |
| 6 | · | · | · | · | · | · |
>
> A consultant reports: "Mapped at 300 m, clearing is 25%, within our limit of no more than 25%. It is confined to the southeast." Field plots covering all of columns A–B are offered as support.
>
> Evaluate the claim. Use both resolutions, east–west and north–south strips of two cells' width, and sampling coverage.

> [!check]- Answer & Why  
> **Fine resolution:** 11/36 = **31%**, which is over the limit.
>
> **300 m:** only the southeast pixel (5/9) is cleared, giving **25%**. The other pixels hold at most 3/9, so the western part of the pipeline vanishes. The coarse map also shows forest as continuous, although the pipeline cuts north from south.
>
| Zoning | Zone shares | Flagged |
| --- | --- | --- |
| East–west (rows 1–2, 3–4, 5–6) | 0%, 75%, 17% | rows 3–4 |
| North–south (A–B, C–D, E–F) | 17%, 33%, 42% | C–D and E–F |
>
> **Coverage:** the plots cover 12/36 = 33% of the region, but 0% of columns C–F. They show 17% clearing against a true 31%.
>
> **Verdict: overstated.** The 25% figure is an artifact of the coarse pixels, "confined to the southeast" is false, and the plots miss the more heavily cleared side. The range across zones also shows concentrated damage that the regional figure hides.

> [!question] Transfer: a carbon-offset claim  
> An offset project protects 10,000 ha of forest. Its report says "zero deforestation". The evidence is a map with 500 m pixels using the majority rule, plus 40 plots of 1 ha each, all beside the access road and all still forested.
>
> 1. Counting in whole hectares, how much of the project could be cleared while the map still shows zero?
> 2. What is the sampling coverage?
> 3. Give a verdict and request evidence.

> [!check]- Answer & Why
>
> 1. Each pixel is 500 m × 500 m = 25 ha. Up to 12 ha can be cleared before cleared land becomes the majority. There are $10{,}000 / 25 = 400$ pixels, so $400 \times 12 = 4{,}800$ ha, or **48%**, could be cleared. This is the most the map could hide, not an estimate of what happened.
> 2. $40 / 10{,}000 = $ **0.4%**, all in one kind of location.
> 3. **Unverifiable.** Neither source can rule out substantial clearing away from the road. Request finer before and after maps made by the same method, plots spread across the whole project and chosen in advance, and results for zones fixed in advance. An offset claim would also need a matched control site to show what would have happened without protection.

### Retention Anchors

**Decision triggers**

- "Only X% of the region" → ask for the range and the highest zone.
- "No change detected" → ask for pixel size, labeling rule and coverage by zone.
- "No zone exceeds the limit" → move the zone lines and recount.

**Invariants**

- The same fine-pixel data, fully divided into non-overlapping zones, keep the same total cleared area however you draw the lines.
- Majority-rule coarsening does **not** have to keep the total. It can erase or inflate.
- A regional average does not locate damage.

**Error traps**

- Assuming finer or coarser always means less damage. The direction depends on the pattern.
- Reading high overall coverage as coverage of every part.
- Picking the zoning that gives the answer you like.
- Comparing maps made with different pixels or zones.

**One sentence to keep:** before trusting a map's verdict, ask what one pixel can hide, where the zone lines run and where nobody looked.
