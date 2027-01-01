## When the bucket runs low: timing and lost yield

### Advance Organizer

You have a field modelled as a leaky bucket. Now you will connect that bucket to the harvest, and from there to land needed and food prices.

Two refreshers:

- **Yield gap** (ch01.it07) is potential yield minus actual yield. A shortage of water at the wrong moment is one cause of that gap.
- **The daily water ledger** (ch02.it04) is: water stored today = water stored yesterday + rain − crop water use − runoff − deep drainage.

**The problem this unit solves:** two seasons get the same rain, but one harvest is much worse. Why?

> [!question] Entry Prediction  
> A maize field's root zone can hold 100 mm of plant-available water, and it starts full. Both seasons receive 400 mm of rain.
>
> The four **growth stages** are: *building* leaves and stem, *flowering* (pollen lands on thread-like silks, and each pollinated silk can become a kernel), *grain filling* (kernels swell), and *ripening* (grain dries).
>
| Rain (mm) | Building | Flowering | Grain filling | Ripening | Total |
| --- | --- | --- | --- | --- | --- |
| Season A | 20 | 110 | 200 | 70 | 400 |
| Season B | 100 | 20 | 210 | 70 | 400 |
>
> If never short of water, the crop would use 150, 100, 180 and 70 mm in these stages. Which season loses more yield? Write down your reason.

> [!check]- Answer & Why  
> **Season B loses far more.** Each season has one dry spell. A's comes while the plant is building leaves. B's comes at flowering, when the number of kernels is being decided. A kernel that never forms cannot be filled by later rain. The worked example below puts numbers on this.

### Concrete-to-Abstract Model

#### A real case

In May 2012 the US Department of Agriculture expected a maize yield of about 10.4 t/ha. The harvest came in near 7.7 t/ha, a percentage change of about −26%. Severe dry weather struck the main maize region in early summer, including the flowering period, and maize prices reached record highs.

Extreme heat arrived at the same time. Because other things were changing together, this episode alone cannot tell us how much of the loss came from timing of water. For that we need a model where we change one thing at a time.

#### Water stress

**Water stress** is the state where roots cannot supply water as fast as the crop needs it.

1. The bucket runs low, so the remaining water is held more tightly by the soil.
2. The plant narrows its leaf pores to stop drying out.
3. Those same pores let in carbon dioxide, the raw material for growth. Less gets in.
4. Growth slows, and young leaves, silks or kernels may fail.

Stress begins **before** the wilting point. For many field crops it starts when roughly half of the plant-available water is gone, though this varies with crop and weather.

We measure its size as a **shortfall**: the water the crop would have used if well supplied, minus what it actually used.

#### Sensitive growth stage

A **sensitive growth stage** is a period when a given shortfall costs an unusually large share of the harvest. For maize, flowering is the standout.

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![Two maize ears. The one from a season with an early dry spell has full rows; the one stressed at flowering has bare gaps.](Attachments/ch02_it05_v1.jpg)
*Illustrative contrast: rain after flowering cannot create kernels that were never set.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

The United Nations Food and Agriculture Organization (FAO) publishes rough **stage sensitivity numbers**, written $K$. For maize:

| Stage | $K$ | A 20% shortfall in this stage costs about |
| --- | --- | --- |
| Building | 0.4 | 8% of the harvest |
| Flowering | 1.5 | 30% of the harvest |
| Grain filling | 0.5 | 10% of the harvest |
| Ripening | 0.2 | 4% of the harvest |

#### The structure

```mermaid
flowchart TD
    R["Rain in this period"] --> B["Bucket of stored water"]
    B -->|"above capacity"| L["Runoff and deep drainage"]
    B --> U["Actual crop water use"]
    D["Crop demand in this period"] --> U
    U --> S["Shortfall: demand minus use"]
    D --> S
    S --> W["Water stress: leaf pores narrow"]
    W --> Y["Yield lost"]
    G["Growth stage at that moment"] -->|"sets how costly"| Y
```

The rule that carries over to new cases, for a single dry spell, is:

$$
\text{fraction of harvest lost} \approx K_{\text{stage}} \times \frac{\text{shortfall in that stage}}{\text{demand in that stage}}
$$

Millimetres divided by millimetres cancel, so the result is a plain fraction. Treat it as a planning estimate for moderate shortfalls (up to about half of a stage's demand). Variety, heat and soil all shift the real number.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Seasons A and B

This field yields **8 t/ha** when water never runs short.

**Step 1. Run the ledger, one stage at a time.** We do this because the crop uses water from the bucket, not directly from the season's rain total.

- Available = water at start + rain
- Use = the smaller of demand and available
- Anything left above 100 mm spills (runoff or deep drainage)

To keep the arithmetic short, each stage is one step and the crop takes every stored drop at full rate. Real crops slow down earlier, and a daily ledger catches short dry spells that this version hides.

**Season A**

| Stage | Start | Rain | Demand | Use | Shortfall | End |
| --- | --- | --- | --- | --- | --- | --- |
| Building | 100 | 20 | 150 | 120 | **30** | 0 |
| Flowering | 0 | 110 | 100 | 100 | 0 | 10 |
| Grain filling | 10 | 200 | 180 | 180 | 0 | 30 |
| Ripening | 30 | 70 | 70 | 70 | 0 | 30 |

**Season B**

| Stage | Start | Rain | Demand | Use | Shortfall | End |
| --- | --- | --- | --- | --- | --- | --- |
| Building | 100 | 100 | 150 | 150 | 0 | 50 |
| Flowering | 50 | 20 | 100 | 70 | **30** | 0 |
| Grain filling | 0 | 210 | 180 | 180 | 0 | 30 |
| Ripening | 30 | 70 | 70 | 70 | 0 | 30 |

**Step 2. Compare the totals.** Both seasons have 400 mm of rain, 470 mm of crop use, a 30 mm shortfall and 30 mm left over. Only the timing differs.

**Step 3. Weight each shortfall by its stage.** This is needed because equal millimetres do unequal damage.

- A: $0.4 \times \frac{30}{150} = 0.08$, so 8% is lost and the yield is **7.36 t/ha**.
- B: $1.5 \times \frac{30}{100} = 0.45$, so 45% is lost and the yield is **4.40 t/ha**.

**Step 4. Ask what each unit of water delivered.** **Harvest per unit of water** is the harvest divided by the water used to grow it. Here the denominator is crop water use (transpiration plus soil evaporation). Always check which water a claim is dividing by.

| Case | Harvest (kg/ha) | Water used (mm) | kg per hectare per mm | kg per m³ |
| --- | --- | --- | --- | --- |
| Never short | 8,000 | 500 | 16.0 | 1.60 |
| Season A | 7,360 | 470 | 15.7 | 1.57 |
| Season B | 4,400 | 470 | 9.4 | 0.94 |

The last column uses volume = depth × area: 1 mm on 1 ha is 10 m³. A and B used the same water, but B got about 40% less grain from each cubic metre.

#### Faded step: finish Season C

> [!question] Your turn  
> Season C also gets 400 mm. Complete the last two rows, then find the percentage lost, the yield, and the harvest per mm.
>
| Stage | Start | Rain | Demand | Use | Shortfall | End |
| --- | --- | --- | --- | --- | --- | --- |
| Building | 100 | 110 | 150 | 150 | 0 | 60 |
| Flowering | 60 | 90 | 100 | 100 | 0 | 50 |
| Grain filling | ? | 100 | 180 | ? | ? | ? |
| Ripening | ? | 100 | 70 | ? | ? | ? |

> [!check]- Answer & Why
>
> - Grain filling: start 50, use 150, **shortfall 30**, end 0.
> - Ripening: start 0, use 70, shortfall 0, end 30.
> - Loss: $0.5 \times \frac{30}{180} \approx 0.083$, about **8%**.
> - Yield: about **7.33 t/ha**.
> - Harvest per unit of water: $7{,}333 \div 470 \approx 15.6$ kg per hectare per mm.
>
> **Why:** the shortfall is the same 30 mm as in Season B, but kernel number was already set during a well-watered flowering. Stress now mainly limits how heavy each kernel gets, which costs less in this case. "Less sensitive" does not mean harmless: a larger or longer shortfall here could still do serious damage.

#### Misconception repair: "Only the season's total rain matters"

Consider Season D, which gets **540 mm**, far more than A, B or C.

| Stage | Start | Rain | Use | Spilled | Shortfall | End |
| --- | --- | --- | --- | --- | --- | --- |
| Building | 100 | 300 | 150 | 150 | 0 | 100 |
| Flowering | 100 | 150 | 100 | 50 | 0 | 100 |
| Grain filling | 100 | 20 | 120 | 0 | **60** | 0 |
| Ripening | 0 | 70 | 70 | 0 | 0 | 0 |

The loss is $0.5 \times \frac{60}{180}$, about **17%**. That is twice Season A's loss, despite 140 mm more rain.

**Why:** the bucket has a fixed size. The 200 mm that spilled early was not saved for the later dry spell. To predict damage, ask **when** the rain came, **how much the soil could hold**, and **what stage** the crop was in when it ran low. Total rain still matters, but it does not answer these questions.

#### A trade-off: does using less water always shrink the footprint?

Suppose the Season B farmer can irrigate (add water to the field). Adding 30 mm at flowering removes the shortfall and restores 8 t/ha. Now hold demand fixed at 8,000 t of maize, and assume every hectare gets Season B weather.

| Choice | Land needed (demand ÷ yield) | Added water | Total crop water use |
| --- | --- | --- | --- |
| Add nothing | about 1,818 ha | 0 m³ | about 8.5 million m³ |
| Add 30 mm at flowering | 1,000 ha | 300,000 m³ | 5.0 million m³ |

The lower-input choice needs about 818 more hectares, which means more habitat and stored carbon given up if that land is newly cleared. This does not prove irrigation is always better. The added water has to come from somewhere, and this table does not count the costs of getting it. It shows that **lower input per hectare does not guarantee a lower total footprint**.

### Exit Check (Production & Transfer)

> [!question] 1. Same sky, different soil  
> Two neighbouring maize fields get identical rain by stage: 100, 60, 200 and 70 mm. Demand and $K$ values are as above. The loam field holds 100 mm of plant-available water. The sandy field holds 50 mm. Both start full, and both yield 8 t/ha when never short.
>
> Find each yield, and explain the difference causally.

> [!check]- Answer & Why  
> **Loam:** it carries 50 mm into flowering. With 60 mm of rain it has 110 mm, which covers the 100 mm demand. No stage runs short, so the yield is **8 t/ha**.
>
> **Sand:** it ends the building stage empty. At flowering it has only the 60 mm of rain, a shortfall of 40 mm. The loss is $1.5 \times \frac{40}{100} = 60\%$, so the yield is **3.2 t/ha**.
>
> **Why:** rain and timing are identical. The smaller bucket carries less water across the gap, so stress lands on the stage where kernel number is set. Soil texture changes what a dry spell does.

> [!question] 2. Test an official claim  
> Maize prices in a country have spiked. An official says: "Season rainfall was 104% of average, so the harvest cannot be the problem. Traders must be hoarding."
>
> What is wrong with this reasoning, and what evidence would you request?

> [!check]- Answer & Why  
> **The flaw:** an above-average total does not rule out a dry spell at flowering, so it cannot rule out a poor harvest. It also does not show that the harvest *was* poor, or that traders are innocent.
>
> **Evidence on production:** rain by week or stage compared with flowering dates, soil storage in the main maize areas, measured yields and harvested area (production = yield × area), and heat or pest damage as competing explanations.
>
> **Evidence on food reaching buyers:** stocks at the start and end of the period, imports and exports, transport blockages, and demand changes. A shortage in shops can arise even with a normal harvest, and a poor harvest need not empty shops if stocks or imports fill the gap.
>
> **Why:** a price spike is an outcome with several possible causes. One rainfall total cannot separate them.

### Retention Anchors

**Core primitives**

- **Water stress:** roots cannot keep up with the crop's need, so leaf pores narrow and growth suffers.
- **Sensitive growth stage:** a period when a shortfall costs an unusually large share of yield. In maize, this is above all flowering.
- **Harvest per unit of water:** harvest ÷ water. State which water is in the denominator.

**Causal edges**

- Rain timing and bucket size → when the bucket runs low
- Low bucket → water stress → lost growth
- Stage at the time of stress → size of the yield loss
- Lower yield at fixed demand → more land needed

**Boundary conditions**

- The $K$ rule is a rough estimate for one moderate dry spell. It does not simply add up several severe ones.
- $K$ values differ between crops, so do not carry maize numbers to another crop.
- The stage-by-stage ledger is simplified and tends to understate stress.
- Water stress explains only part of a yield gap, and a smaller harvest is only part of a food crisis.

**Next:** if timely water can protect a harvest, how you deliver it matters. The next unit follows each litre under flood and drip watering.
