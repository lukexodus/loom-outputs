## Cheap fertilizer in Malawi and on the North China Plain

### Advance Organizer

In Punjab, free power made one more hour of pumping cost the farmer nothing, and the water table sank. This unit follows the same chain for fertilizer: **price of one more sack → what the farmer does → what happens in the field.**

You need two earlier ideas. Each extra sack adds less grain than the one before. Nitrogen that crops don't use can leave by four exits: as ammonia into the air, down to groundwater, off into streams, or as gas from waterlogged soil.

The problem to solve: is cheap fertilizer a good thing? The answer depends on which field receives it.

A **fertilizer subsidy** is a government paying part of the cost of fertilizer, so that the farmer pays less than the full price.

- **Malawi** discounts the sack at the point of sale. For the 2026/27 season, eligible farmers pay K20,000 (Malawi kwacha) for each 50 kg bag of urea and of NPK. Urea is a nitrogen fertilizer, and NPK is a blend of nitrogen, phosphorus and potassium. [sffrfm](https://sffrfm.org/?gc=793874294816&gt=GOVERNMENT+LAUNCHES+2026%2F2027+FARM+INPUTS+SUBSIDY+PROGRAMME+&v=story)
- **China** subsidised the factories, through cheap electricity, natural gas and transport, plus a tax exemption. These supports were almost entirely removed by 2015. [publications.pik-potsdam.de](https://publications.pik-potsdam.de/pubman/item/item_27123_5/component/file_28146/27123oa.pdf)

> [!question] Entry Prediction  
> Field A gets very little nitrogen. Field B already gets a great deal. Each receives the same extra 50 kg sack of urea.
>
> 1. Which field gains more grain?
> 2. Which field has more of that sack left over to escape?
>
> Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **A gains more grain. B has more nitrogen left over.** A's crop is short of nitrogen, so it can build new protein and grain with it. B's crop already has about all it can use, so the extra has few places to go except the soil and the four exits. This assumes nitrogen really is what limits A, a condition tested below.

### Concrete-to-Abstract Model

#### Concrete: two maize fields

Picture a pale, thin maize crop on a Malawian smallholding and a dark, dense one on the North China Plain. Both get one more sack.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Two maize fields receive identical fertilizer sacks. The pale field turns greener as plants take up nitrogen. The already green field barely changes while excess nitrogen moves into the soil and a stream.](Attachments/ch07_it02_v1.webp)
*Same sack, different starting point. Runoff to the stream is only one of the four exits.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

#### Representational: one curve, two positions

Your **starting point on the response curve** is how much nitrogen the field already gets before the extra sack arrives. To isolate its effect, put both fields on one curve.

These are **made-up teaching numbers**, not measurements from either country. One 50 kg sack of urea is 46% nitrogen, so it carries 23 kg of nitrogen (N). A hectare is the area in each case.

| Sacks per hectare | 1 | 2 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N applied (kg/ha) | 23 | 46 | 184 | 207 | 230 | 253 | 276 |
| Maize grain (t/ha) | 1.80 | 2.30 | 4.20 | 4.30 | 4.35 | 4.37 | 4.37 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="(svg_diagram) Same curve, same sack, two starting points" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Same curve, same sack, two starting points</title>  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-weight="bold" fill="`#111111`">(svg_diagram) Same sack, two starting points</text>  
<line x1="60" y1="300" x2="610" y2="300" stroke="`#333333`" />  
<line x1="60" y1="300" x2="60" y2="35" stroke="`#333333`" />  
<g fill="`#333333`" text-anchor="end">  
<text x="52" y="304">0</text>  
<text x="52" y="249">1</text>  
<text x="52" y="194">2</text>  
<text x="52" y="139">3</text>  
<text x="52" y="84">4</text>  
</g>  
<g fill="`#333333`" text-anchor="middle">  
<text x="60" y="318">0</text>  
<text x="150" y="318">2</text>  
<text x="240" y="318">4</text>  
<text x="330" y="318">6</text>  
<text x="420" y="318">8</text>  
<text x="510" y="318">10</text>  
<text x="600" y="318">12</text>  
<text x="330" y="342">Sacks of urea per hectare</text>  
</g>  
<text x="18" y="170" transform="rotate(-90 18 170)" text-anchor="middle" fill="`#333333`">Grain (t/ha)</text>  
<polyline points="60,234 105,201 150,173.5 195,148.75 240,126.75 285,107.5 330,91 375,77.25 420,69 465,63.5 510,60.75 555,59.6 600,59.6" fill="none" stroke="`#1b5e20`" stroke-width="3" />  
<polyline points="105,201 150,201 150,173.5" fill="none" stroke="`#c75000`" stroke-width="3" />  
<circle cx="105" cy="201" r="5" fill="`#c75000`" />  
<circle cx="150" cy="173.5" r="5" fill="`#c75000`" />  
<text x="162" y="194" fill="`#111111`">Field A: +1 sack</text>  
<text x="162" y="212" fill="`#111111`">+500 kg grain</text>  
<line x1="510" y1="60.75" x2="555" y2="59.6" stroke="`#6a1b9a`" stroke-width="6" />  
<circle cx="510" cy="60.75" r="5" fill="`#6a1b9a`" />  
<circle cx="555" cy="59.6" r="5" fill="`#6a1b9a`" />  
<text x="532" y="96" text-anchor="middle" fill="`#111111`">Field B: +1 sack</text>  
<text x="532" y="114" text-anchor="middle" fill="`#111111`">+20 kg grain</text>  
</svg>

#### Abstract: the rule that stays the same

```mermaid
flowchart TD
    S["Fertilizer subsidy"] --> P{"Is the next sack cheaper or newly affordable?"}
    P -- "No: it replaces a sack the farmer would have bought" --> Z["Little change in the field"]
    P -- "Yes" --> M["More nitrogen applied"]
    M --> C{"Starting point, and is nitrogen the limit?"}
    C -- "Starved, nitrogen limits" --> G["Large grain gain, smaller share left over"]
    C -- "Saturated, or something else limits" --> L["Little grain, large share left over"]
    L --> E["Water and soil decide which exit"]
    G --> E
```

**Invariant:** the subsidy changes a price. The field's starting point and limits decide how much of the extra nitrogen becomes grain.

**Over-application** means applying past the rate where the next sack's extra grain is worth the sack's **full** price. Where the curve is flat, it is unmistakable: more nitrogen and no more grain.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one more cheap sack

Field A starts at 1 sack and Field B at 10. Take 15 kg of N leaving the field in each tonne of maize grain **[Inference: rounded from the protein content of maize]**.

| Step | Field A (1 → 2 sacks) | Field B (10 → 11 sacks) | Why this step |
| --- | --- | --- | --- |
| 1. Extra grain | 2.30 − 1.80 = 0.50 t | 4.37 − 4.35 = 0.02 t | The starting point sets the gain. |
| 2. N in extra grain | 0.50 × 15 = 7.5 kg | 0.02 × 15 = 0.3 kg | Only this part leaves as food. |
| 3. Rest of the sack | 23 − 7.5 = 15.5 kg | 23 − 0.3 = 22.7 kg | This stays in stalks, roots and soil, or escapes. |
| 4. Whole-field balance before (in − out) | 23 − 27 = **−4 kg** | 230 − 65 = **+165 kg** | A is mining its soil. B already has a large surplus. |
| 5. Balance after | 46 − 34.5 = **+11.5 kg** | 253 − 66 = **+187 kg** | The sack ends A's mining and enlarges B's surplus. |

This simple balance counts only sacks in and grain out. The leftover is **not all lost**, but a larger surplus puts more nitrogen at risk. Heavy rain on sandy soil favours leaching, slopes favour runoff, urea left on the surface can lose ammonia, and waterlogging favours gas loss.

#### Reality check from the North China Plain

Across 148 maize fields, farmers applied 263 kg N per hectare, harvested 8,500 kg of grain and lost an estimated 108 kg of N. With a recommended 158 kg, the figures were 8,900 kg of grain and 52 kg lost. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2683139)

So 40% less nitrogen came with slightly more grain and about half the loss. The recommended practice also used soil testing during the season, so rate was not the only thing that changed. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2683139)

Cheap fertilizer is described as having encouraged Chinese farmers to overuse it. Habit and not knowing one's position on the curve plausibly mattered too **[Inference]**. [ourworldindata](https://ourworldindata.org/data-insights/chinas-use-of-fertilizers-peaked-a-decade-ago)

> [!question] Faded step: Field C  
> Use the teaching curve. A sack at full price costs as much as **120 kg of maize**. The subsidy cuts this to **40 kg of maize**. Extra grain from each sack is: 8th = 150 kg, 9th = 100 kg, 10th = 50 kg, 11th = 20 kg.
>
> A farmer buys each sack that returns more than it costs her.
>
> 1. How many sacks does she use before and after the subsidy?
> 2. How much extra grain results?
> 3. How much of the added N is **not** in that grain?

> [!check]- Answer & Why
>
> 1. **Before: 8 sacks**, because the 9th returns 100 kg and costs 120 kg. **After: 10 sacks**, because the 10th returns 50 kg and costs 40 kg, but the 11th returns only 20 kg.
> 2. 100 + 50 = **150 kg of grain**.
> 3. Added N is 2 × 23 = 46 kg. The grain holds 0.15 × 15 = 2.25 kg. So about **44 kg** is not in the grain.
>
> The farmer is acting sensibly at the price she sees. By the full price, sacks 9 and 10 are over-application: they cost 240 kg of maize to grow 150 kg. Damage from escaped nitrogen would add to that cost.

#### Misconception repair: "Fertilizer subsidies are good" (or "bad")

Neither verdict travels from field to field. Starting point matters, and **being short of nitrogen is still no guarantee of a large gain**.

In Malawi, the official programme evaluation used 16.8 kg of maize per kg of N. A study of farmers in the Central Region estimated only 2.6 kg under ideal conditions. For one 23 kg-N sack, that is about 390 kg of grain against 60 kg. Weeds, acid soil, late delivery or poor rain can be the tighter limit. [onlinelibrary.wiley.com](https://onlinelibrary.wiley.com/doi/full/10.1093/ajae/aav048)[cgspace.cgiar.org](https://cgspace.cgiar.org/server/api/core/bitstreams/73ae18e5-a6f2-487e-8c5d-9d06f31b0b5b/content)

A subsidised sack is also not always an extra sack. One analysis found that subsidising 100 kg of fertilizer raised the amount applied by only 31.6 kg, because it displaced fertilizer farmers would have bought. [cgspace.cgiar.org](https://cgspace.cgiar.org/server/api/core/bitstreams/73ae18e5-a6f2-487e-8c5d-9d06f31b0b5b/content)

"Less fertilizer is always greener" fails too. On the teaching curve, growing 23 t of maize takes 10 ha at 2 sacks (2.3 t/ha) but about 12.8 ha at 1 sack (1.8 t/ha). The extra land has its own cost in habitat and stored carbon.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why the same subsidised sack can be useful on one field and mostly wasted on another. Use "starting point" and "limiting factor".

> [!check]- Answer & Why  
> A good answer links these steps. The subsidy makes a sack cheaper, which can lead the farmer to apply more. A starting point low on the curve means the added nitrogen can produce much grain, **provided nitrogen is the limiting factor**. High on the flat part, or where water, weeds or acidity limit growth, the crop takes up little of it. The unused nitrogen adds to the surplus at risk of escaping.

> [!question] 2. Transfer: an unseen claim  
> A government announces: "Half-price urea in every district will raise the wheat harvest without harming water." The price cut applies to every sack.
>
> - **District P** applies 25 kg N/ha. Its soil is strongly acidic.
> - **District Q** applies 220 kg N/ha on sandy, heavily irrigated land.
>
> Predict the grain gain and nitrogen loss in each, grade the claim, and name one missing piece of evidence.

> [!check]- Answer & Why
>
> - **P:** The starting point is low, so a large gain is possible, but acidity may be the limiting factor. If it is, the gain will be small and much of the added N will go unused. Liming could shift the bottleneck so that nitrogen pays.
> - **Q:** Expect a small gain if the field is near the flat part of its curve, as 220 kg suggests. Sandy soil plus heavy irrigation favours deep drainage, so leaching to groundwater is the main concern.
> - **Verdict:** The claim is **not supported as a blanket statement**. The harvest may rise, mostly where nitrogen limits it. "Without harming water" is doubtful, especially in Q.
> - **Missing evidence:** trial strips in each district comparing grain at the current rate and one sack more. Soil pH in P, nitrate in groundwater under Q, and how much application actually rises would also help.
>
> The key move is refusing to give one verdict for two different starting points.

### Retention Anchors

**Core primitives**

- **Fertilizer subsidy:** government pays part of the fertilizer cost.
- **Starting point:** nitrogen the field already gets before the next sack.
- **Over-application:** sacks whose extra grain is not worth their full price.

**Causal edges**

- Cheaper next sack → more may be applied.
- Low on the curve **and** nitrogen-limited → more grain per kg of N.
- Flat part of the curve → little grain, larger surplus.
- Surplus + water and soil conditions → which exit, and how much escapes.

**Boundary conditions**

- A discount that only replaces fertilizer the farmer would have bought changes little in the field.
- A starved crop with another bottleneck may respond weakly.
- Less fertilizer can mean more land for the same harvest.
- This chain predicts grain and nitrogen in the field. It does not show whether hungry households can get the extra food.

**One question to carry:** *Where on the curve is this field, and what else is holding it back?*
