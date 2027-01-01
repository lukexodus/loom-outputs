## Sand, loam and clay: what sets the size of the bucket

### Advance Organizer

In the field-as-a-bucket picture, rain fills a store and the crop draws it down. From *Same rain, one crop wilts first*: **plant-available water** is the water between **field capacity** (what the soil still holds after the excess drains away) and the **wilting point** (where plants can no longer pull water out).

This unit explains why two soils can have such different amounts of it, and why some drain much more slowly than others.

Picture an imagined farming district. Three neighbours plant maize in the same week and get the same heavy rain. Then three dry weeks follow. One crop wilts while the other two stay green, and people in town start asking whether maize prices will jump.

A smaller harvest is one possible cause of a price spike. Stored grain, roads and trade also decide whether food reaches buyers. Soil physics explains only the growing part of that chain.

> [!question] Entry Prediction  
> Three fields (sand, loam, clay) grow the same crop with roots reaching the same depth. All are soaked, allowed to drain, then get no more rain.
>
> 1. Which runs dry first?
> 2. Which lasts longest?
> 3. Which drains slowest after the soaking?
>
> Write down your three answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Sand** runs dry first, because many of its gaps are so wide that water drains straight out and is never stored.
> 2. **Loam** usually lasts longest, often with clay close behind. Clay holds the most water in total, but much of it is held too tightly for roots.
> 3. **Clay** drains slowest, because water creeps through very narrow gaps.
>
> If you chose clay for question 2, keep that reason in mind. The next sections test it.

### Intuition to Formalism

#### Step 1: Look at the grains

Soil is made partly of mineral particles, which are sorted into three size classes:

| Particle | Approximate width | Rough feel when wet |
| --- | --- | --- |
| Sand | 0.05 to 2 mm | Gritty |
| Silt (the middle size) | 0.002 to 0.05 mm | Smooth, silky |
| Clay | under 0.002 mm | Sticky |

**Soil texture** is the share of sand, silt and clay in a soil. A "sand" is mostly sand particles. A "clay" has a large share of clay particles. A **loam** is a blend in which no one size dominates how the soil behaves.

#### Step 2: Look at the gaps

Water is stored in the gaps between particles, called **pores**. **Pore size** means how wide those gaps are. Large grains tend to leave wide gaps, and tiny particles leave very narrow ones.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Magnified cross-sections of sand, loam and clay showing wide gaps in sand, mixed gaps in loam and very narrow gaps in clay.](Attachments/ch02_it02_v1.jpg)
*Smaller particles leave narrower gaps (schematic, not to scale).*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

Pore width decides what happens to water:

| Pore width (rough) | What gravity does | Can roots get the water? | Most typical of |
| --- | --- | --- | --- |
| Wide (over about 0.03 mm) | Empties it within a day or two | Only briefly, before it leaves | Sand |
| Medium | Water stays | **Yes** | Loam |
| Very fine (under about 0.0002 mm) | Water stays | No, held too tightly | Clay |

Every real soil has all three kinds of pore. Texture changes the proportions.

#### Step 3: Put numbers on it

**Water-holding capacity** (as used here) is the plant-available water a soil can store per metre of depth:

$$
\text{capacity} = \text{field capacity} - \text{wilting point}
$$

Some sources use "water-holding capacity" to mean *all* the water held at field capacity. Always check which is meant.

The values below are illustrative, chosen within the typical ranges in FAO Irrigation and Drainage Paper 56. All are in mm of water per metre of soil depth.

| Soil | Field capacity | Wilting point | Water-holding capacity |
| --- | --- | --- | --- |
| Sand | 110 | 40 | **70** |
| Loam | 270 | 110 | **160** |
| Clay | 380 | 240 | **140** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 350" role="img" aria-label="Water held in one metre of sand, loam and clay (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Water held in 1 m of sand, loam and clay (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="350" fill="`#ffffff`" />  
<text x="260" y="22" text-anchor="middle" fill="`#111111`" font-weight="bold">Water held in 1 m of soil, mm (svg_diagram)</text>  
<line x1="60" y1="280" x2="480" y2="280" stroke="`#111111`" stroke-width="1.5" />  
<rect x="90" y="256" width="80" height="24" fill="`#c9a27a`" />  
<rect x="90" y="214" width="80" height="42" fill="`#8ecae6`" />  
<rect x="230" y="214" width="80" height="66" fill="`#c9a27a`" />  
<rect x="230" y="118" width="80" height="96" fill="`#8ecae6`" />  
<rect x="370" y="136" width="80" height="144" fill="`#c9a27a`" />  
<rect x="370" y="52" width="80" height="84" fill="`#8ecae6`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="130" y="273">40</text>  
<text x="130" y="240">70</text>  
<text x="130" y="207">total 110</text>  
<text x="270" y="252">110</text>  
<text x="270" y="171">160</text>  
<text x="270" y="111">total 270</text>  
<text x="410" y="213">240</text>  
<text x="410" y="99">140</text>  
<text x="410" y="45">total 380</text>  
<text x="130" y="298">Sand</text>  
<text x="270" y="298">Loam</text>  
<text x="410" y="298">Clay</text>  
</g>  
<rect x="90" y="318" width="14" height="14" fill="`#8ecae6`" />  
<text x="110" y="330" fill="`#111111`">Crop can use</text>  
<rect x="270" y="318" width="14" height="14" fill="`#c9a27a`" />  
<text x="290" y="330" fill="`#111111`">Held too tightly</text>  
</svg>

Clay has the tallest bar but not the tallest blue part.

#### Step 4: The general rule

The size of *this crop's* bucket depends on the soil **and** on how deep the roots reach:

$$
\text{bucket (mm)} = \text{capacity (mm per m)} \times \text{rooting depth (m)}
$$

#### Worked example: who runs dry first?

Roots reach 1 m. Each field starts at field capacity, gets no rain, and its store falls by 5 mm per day (taken as given).

1. **Find each capacity.** Subtract the wilting point, because that water is out of reach: 70, 160 and 140 mm per m.
2. **Multiply by rooting depth.** At 1 m the buckets are 70, 160 and 140 mm.
3. **Divide by the daily fall.** This turns a stock and a flow into a time. The units check out: mm ÷ (mm per day) = days.

$$
\text{Sand: } \frac{70}{5} = 14 \qquad \text{Loam: } \frac{160}{5} = 32 \qquad \text{Clay: } \frac{140}{5} = 28 \text{ days}
$$

These day counts are simplified. Real plants start to struggle before the store is completely empty, so trouble arrives sooner.

> [!question] Your turn (faded example)  
> A sandy loam (between sand and loam in texture) has field capacity 200 and wilting point 80 mm per m. Roots reach 0.8 m, and the store falls by 4 mm per day. Step 1 is done: capacity = 200 − 80 = 120 mm per m. Find the bucket size and the days until empty.

> [!check]- Answer & Why  
> Bucket = 120 × 0.8 = **96 mm**, because the crop can only draw on the depth its roots reach.  
> Days = 96 ÷ 4 = **24 days**, because a stock divided by a steady outflow gives the time it lasts.

### First-Principles Mechanism & Misconceptions

**Why narrow pores hold water harder.** Water clings to solid surfaces. In a narrow pore, all the water is close to a wall, so the grip is strong. In the middle of a wide pore, the grip is weak and gravity wins.

**Why narrow pores drain slowly.** The walls also drag on moving water. In an idealised round tube, halving the width doubles the suction holding the water. Under the same push, it also cuts the flow to about one sixteenth. So a clay can stay soggy for days. Heavy rain may also soak in slowly and sit in puddles. While pores stay full of water, roots get less air.

```mermaid
flowchart LR
    T["Soil texture"] --> P["Mix of pore sizes"]
    P --> W["Wide pores: drain fast"]
    P --> M["Medium pores: usable water"]
    P --> F["Very fine pores: slow, tightly held"]
    M --> C["Water-holding capacity"]
    D["Rooting depth"] --> B["Bucket size"]
    C --> B
    B --> N["Days until dry"]
    R["Daily fall in store"] --> N
```

#### The clay misconception

**Predict.** "Clay holds the most water, so it always gives crops the most."

**Refute.** In the table, clay holds 380 mm against loam's 270 mm. Yet clay offers the crop 140 mm against loam's 160 mm, because 240 mm stays locked in the clay.

**Repair.** Ask two questions in order: *how much does the soil hold*, and *how much of that can roots remove?*

**Limits of the rule.**

- Loam does not beat clay in every real field. Their typical ranges overlap.
- Clay particles often stick together into clumps, with wide cracks and channels between them. Such a clay can drain much better than a tightly packed one.
- Squashing soil with heavy machinery removes wide pores and slows drainage.
- Shallow rock or a hard layer can limit rooting depth and shrink the bucket on any texture.

#### Why this reaches land use

Suppose that in a dry season a loam yields 4 t/ha and a sand 2 t/ha (invented figures). Growing 1,200 t takes 300 ha of loam or 600 ha of sand. A smaller bucket can therefore mean more land for the same food, if lack of water is what lowers the yield. Lower use of inputs per hectare does not by itself show a lower total footprint.

### Contrasting Cases

| Case | Calculation | Bucket | What it shows |
| --- | --- | --- | --- |
| Sand, roots to 1.5 m | 70 × 1.5 | 105 mm | Depth can offset a low capacity |
| Loam, roots to 0.5 m | 160 × 0.5 | 80 mm | A good texture can still give a small bucket |
| Clay, roots to 1 m | 140 × 1.0 | 140 mm | Large, though much more water is locked away |

**Non-example.** A clay at its wilting point still contains 240 mm of water per metre. That is more than a sand at field capacity (110 mm). None of it counts towards the crop's bucket. Wet-looking or heavy soil is not proof of usable water.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why does water in very fine pores count towards field capacity but not towards water-holding capacity?

> [!check]- Answer & Why  
> Narrow pores grip water strongly. Gravity cannot drain it, so it is still there at field capacity. Roots cannot pull it out either, so it is below the wilting point and gets subtracted.

> [!question] 2. Discrimination  
> Soil P has field capacity 370 and wilting point 230. Soil Q has 260 and 100 (all mm per m). Which holds more water, which gives a crop more, and which is more likely the clay?

> [!check]- Answer & Why  
> **P holds more** (370 against 260). **Q gives more**: 160 against 140 mm per m. **P is more likely the clay**, because a high wilting point signals many very fine pores. Field capacity alone would have ranked them the wrong way for the crop.

> [!question] 3. Novel transfer  
> A city council says: "Grow our vegetables on the sandy land beside town instead of trucking them from a loam district. Local means lower emissions." The sandy land would be watered by pump. What does soil physics add, and is the claim established?

> [!check]- Answer & Why  
> Sand has a small bucket, so it likely needs small waterings often, and water added beyond what it can hold drains away. Pumping that water uses energy. If yields are also lower, more land is needed.
>
> The claim is **not established**. Shorter trips cut transport emissions, but you must compare total emissions per tonne for both options, including growing, pumping and transport. Local could still come out lower. Distance alone cannot tell you.

> [!question] 4. Spiral link  
> Two fields get the same rain, and one crop wilts first. Give two different soil-related reasons, and one check for each.

> [!check]- Answer & Why
>
> - **Lower water-holding capacity**, from texture. Check the shares of sand, silt and clay, or measure field capacity and wilting point.
> - **Shallower rooting depth**, from rock or a hard layer. Dig and see how far the roots go.
>
> Both shrink the bucket, so the same daily fall empties it sooner. Other things could also differ, so check before settling on one explanation.

### Retention Anchors

**Primitives**

- **Soil texture:** the share of sand, silt and clay.
- **Pore size:** the width of the gaps that hold and pass water.
- **Water-holding capacity:** field capacity minus wilting point, per metre of soil.

**Causal edges**

- Smaller particles → narrower pores → stronger grip and slower drainage.
- Mostly wide pores (sand) → little stored → runs dry first.
- Mostly narrow pores (clay) → drains slowest and locks away much water.
- Capacity × rooting depth → bucket size.

**Refuted**

- ~~Clay holds the most water, so it always gives crops the most.~~ Total water held is not usable water.

**Next:** why growth costs water, for leaves and bare soil.
