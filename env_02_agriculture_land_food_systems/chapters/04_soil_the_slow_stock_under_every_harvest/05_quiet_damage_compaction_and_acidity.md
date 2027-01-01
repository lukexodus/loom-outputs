## Quiet damage: compaction and acidity

### Advance Organizer

A farm has to grow 600 tonnes of grain.

| Yield | Land needed (600 t ÷ yield) |
| --- | --- |
| 6 t per hectare | 100 ha |
| 4.4 t per hectare, some years later | about 136 ha |

The fertilizer rate never changed, yet the same harvest now needs about 36 more hectares. On the original 100 ha, the farm is 160 t short.

You have already met the parts of this problem:

- **Soil texture:** sand, loam and clay differ in pore sizes, which sets how much water the soil "bucket" can hold.
- **Nitrogen exits:** nitrogen leaves a field unused by leaching, loss as ammonia to air, gas loss from waterlogged soil, or runoff.
- **Finding the limit:** pale leaves after good rain show that water arriving does not mean the crop's needs are met.

This unit adds one link between **supply** and **harvest**:

**Water and nutrients in the soil → roots able to reach them → harvest**

Both kinds of quiet damage break the middle link.

> [!question] Entry Prediction  
> A field has had the same seed and the same nitrogen fertilizer for many years. Heavy carts cross it at harvest, sometimes when it is wet. Yield has slowly slid. A neighbour says, "Add more fertilizer."
>
> Predict: why might more fertilizer do little? Name one thing in the soil that could be in the way.

> [!check]- Answer & Why  
> More fertilizer raises the supply, but the problem may be **access**. The carts may have squeezed the soil so roots cannot get down. Long use of some nitrogen fertilizers may have made the soil acid, which damages roots. If roots are the bottleneck, extra nitrogen adds cost and leaves more unused.

### Chunked Structure & Dual Coding

**Compaction** is soil squeezed into a denser mass, so that many of its larger pores are lost. Those pores carry air and water and give roots a path. Heavy machines or trampling animals cause it, especially on wet soil. It can hide in the **subsoil**, the layer below the usual working depth, and stay there for years.

**Soil acidity** is measured by **pH**, a scale on which 7 is neutral and lower numbers are more acid. One whole step down means ten times more acidity, so pH 5 is ten times as acid as pH 6.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Three soil profiles. In the first, roots grow deep. In the second, roots bend sideways above a dense layer. In the third, roots in acid soil are short and stubby.](Attachments/ch04_it05_v1.jpg)
*Same rain, same fertilizer, different reach.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

In the picture, the **dense layer** blocks roots physically. The **stubby root tips** show chemical damage. In acid soil, roughly below pH 5.5, more aluminium (naturally present in soil minerals) dissolves into a form that poisons root tips. Acidity can also make phosphorus harder to get and weaken nitrogen fixation on legume roots.

```mermaid
flowchart TD
    M["Heavy loads on wet soil"] --> P["Large pores squeezed shut"]
    P --> B["Roots blocked, water drains slowly"]
    N["Years of ammonium or urea fertilizer"] --> H["Soil turns more acid"]
    H --> AL["Dissolved aluminium damages roots"]
    B --> R["Roots use less water and nutrients"]
    AL --> R
    R --> Y["Yield slowly falls"]
    R --> U["More nitrogen left unused"]
    U --> X["Escapes the field"]
    X -->|"leached nitrate leaves acid behind"| H
```

**Why nitrogen fertilizer can acidify.** Soil bacteria turn ammonium (a form of nitrogen supplied by many fertilizers, including urea after it breaks down) into nitrate. This releases acid. When roots take up the nitrate, some of that acid is cancelled. When the nitrate washes away, more acid stays behind. That closes a **feedback loop**: damaged roots → more leaching → more acid → more damaged roots.

Fertilizer is not the only cause. Removing harvests and heavy rain both carry away calcium and magnesium, which help offset acid.

**Liming** means adding ground limestone or a similar material to neutralise soil acid and raise pH.

| Question | Compaction | Acidity |
| --- | --- | --- |
| Field clue | Ponding, roots bent at a layer, worse in wheel tracks | Short, stubby roots, struggling legumes, often patchy |
| Confirming test | Dig a pit or push a metal probe into **moist** soil; compare with an untrafficked spot | Soil pH test, sampled in topsoil **and** below |
| Main response | Stay off wet soil, keep wheels in fixed lanes, loosen a confirmed layer when dry enough | Lime, at a rate from a soil test |
| Catch | Loosened soil can be squeezed again | Lime acts over months and moves down slowly |

Clay soils and soils rich in organic matter usually need more lime for the same rise in pH. Too much lime can make some nutrients, such as zinc and manganese, hard for crops to get.

**Example 1: how compaction shrinks the bucket**

A loam holds 150 mm of plant-available water per metre of depth. The crop uses 5 mm per day, and no rain falls. These are illustrative numbers.

| Step | Open soil | Compacted soil | Why |
| --- | --- | --- | --- |
| Rooting depth | 1.0 m | 0.3 m | The dense layer stops the roots |
| Water within reach | 1.0 × 150 = 150 mm | 0.3 × 150 = 45 mm | Water below the roots is largely out of reach |
| Days until used up | 150 ÷ 5 = 30 | 45 ÷ 5 = 9 | Store ÷ daily use |

The soil type is the same, but the usable bucket is much smaller. Water stress would begin even before these day counts, because the crop struggles before the store is empty.

**Example 2: why "more fertilizer" can fail**

Assume each tonne of grain removes 15 kg of nitrogen, and the field's roots are now damaged.

| Case | N applied (kg/ha) | Yield (t/ha) | N removed (kg/ha) | Use efficiency (out ÷ in) | Surplus (kg/ha) |
| --- | --- | --- | --- | --- | --- |
| Earlier | 150 | 6.0 | 90 | 0.60 | 60 |
| Now | 150 | 4.4 | 66 | 0.44 | 84 |
| Now, more N | 190 | 4.6 | 69 | 0.36 | 121 |

1. **Compare the first two rows.** The input is unchanged but less comes out, so something else has changed.
2. **Check the extra input.** Another 40 kg of N buys only 0.2 t of grain.
3. **Check the money.** At an illustrative $200 per tonne of grain and $1.20 per kg of N, revenue rises $40 while cost rises $48.
4. **Check where the rest goes.** The surplus grows. Some may leach and add still more acid.
5. **Test before treating.** Check pH and compaction, and rule out weather, pests and other nutrients.

**Your turn (faded example)**

A soil holds 120 mm of available water per metre. The crop uses 6 mm per day. Healthy roots reach 1.2 m, but roots here stop at 0.5 m.

> [!question] Complete the steps
>
> 1. Water within reach: healthy = ____ mm; here = ____ mm.
> 2. Days until used up: healthy = ____; here = ____.
> 3. An 18-day dry spell hits at flowering. Which crop runs out?
> 4. Roots turn sideways at 0.5 m. Which test comes next?

> [!check]- Answer & Why
>
> 1. Healthy: 1.2 × 120 = **144 mm**. Here: 0.5 × 120 = **60 mm**. Depth of roots sets how much of the store is usable.
> 2. Healthy: 144 ÷ 6 = **24 days**. Here: 60 ÷ 6 = **10 days**.
> 3. **Both** would use up their starting store only if the spell exceeded 24 days, so only the **shallow-rooted crop** runs out in 18. Flowering is often a sensitive stage, so yield can suffer badly.
> 4. **Dig a pit or probe the moist soil** and compare with an untrafficked spot. Sideways roots suggest a dense layer but do not prove it. A pH test below the surface also checks for an acid layer.

### Discriminative Contrast

| Confusable pair | First | Second | Telling them apart |
| --- | --- | --- | --- |
| Compaction vs sandy soil | Damage that reduces root reach and drainage | Natural texture with a small water store | Compare with an untrafficked spot of the same texture |
| Acidity vs nitrogen shortage | Roots are damaged | Too little nitrogen is supplied | pH test and root inspection; both can give pale plants |
| Lime vs fertilizer | Mainly corrects acid | Mainly supplies nutrients | Ask whether the problem is pH or supply |
| Compaction vs rising water table | Water held up by a squeezed layer | Wetness coming up from below | Check the water table depth and dig for a dense layer |

**Key Points**

- A falling yield does **not** by itself show a need for more fertilizer.
- Lime does not undo compaction, and loosening does not correct acidity.
- Cutting nitrogen may slow new acid, but it does not remove existing acid. If yield also falls, meeting the same demand takes more land.
- One field can have both kinds of damage, or neither.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The old fertilizer habit  
> After many years of urea, a maize field yields less. Roots are short and stubby, and a legume grown in rotation does poorly. Name the likely problem, the confirming test and the next action.

> [!check]- Answer & Why  
> **Likely acidity.** Confirm with a **soil pH test** in the topsoil and below. If pH is too low for the crop, get a lime rate from the soil test and apply lime ahead of planting. Adding more urea does not repair roots and can add acid.

> [!question] 2. The new harvester  
> A heavier harvester worked a wet field. Afterwards, water ponds and crops are weak along the wheel tracks. A salesman offers lime. What do you say?

> [!check]- Answer & Why  
> The pattern points to **compaction**. Dig or probe moist soil in the tracks and between them. Lime targets acid and will not promptly reopen squeezed pores. Keep machines off wet soil and in fixed lanes, and loosen only a confirmed layer when conditions are dry enough.

> [!question] 3. Pale, but is it damage?  
> A field is pale. Soil pH is 6.4, roots are deep and healthy, and a probe meets the same resistance as in an untrafficked spot. What next?

> [!check]- Answer & Why  
> These results make acidity and compaction **unlikely**. Look for another limit, such as a nutrient shortage, nitrogen lost after heavy rain, or disease. A pale leaf is a clue, not a diagnosis.

> [!question] 4. The crisis claim  
> Bread prices double in two months. An official says acid soils caused it and proposes cheaper nitrogen fertilizer. Evaluate the claim.

> [!check]- Answer & Why  
> Acid damage usually builds slowly, so by itself it is a **weak explanation for a sudden spike**. Check whether the harvest actually fell, whether food is reaching buyers, and what else changed, such as imports or trade restrictions. Cheaper nitrogen would not correct acidity and could encourage more surplus. Where tests confirm acid soil, support for testing and liming fits the cause better, though it will not lower prices at once.

### Retention Anchors

- **Supply is not access.**
- **Compaction = squeezed pores.** Think heavy load plus wet soil.
- **Lower pH = more acid.** One step means ten times.
- **Long ammonium or urea use → test pH.**
- **Wheel-track pattern → dig or probe.**
- **Lime treats acid; fertilizer feeds.**
- **Slow damage ≠ sudden shock.**

**Next Steps**

Next, ask who has a reason to look after soil: **Mining or building: who has a reason to care for soil** (ch04.it06).
