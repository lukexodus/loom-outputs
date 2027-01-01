## Pale leaves after good rain: finding the limit

### Advance Organizer

Grain prices have jumped, as they did worldwide in 2008 and again in 2022. A district office wants more food from the same land, so it offers farmers free irrigation pumps.

One farmer grows maize (corn). Rain has been good all season, yet her plants are pale, and the older, lower leaves are turning yellow. Will a pump raise her harvest?

**Where this fits.** The last chapter was about water. This chapter adds **nutrients**: substances a plant must take in, mostly from the soil, in order to grow. You will learn to work out which single shortage is holding a field back.

**Two refreshers:**

- **Loops, delays and bottlenecks:** a bottleneck is the one part that caps the whole system. A loop feeds a result back into its cause, and a delay separates an action from its effect.
- **Timing and lost yield:** a water shortage cuts growth, and it costs the most yield when it hits a sensitive growth stage.

> [!question] Entry Prediction  
> The farmer installs the pump and irrigates. Her yellowing field will:  
> **A.** yield clearly more  
> **B.** yield about the same  
> **C.** yield a little more, because extra water always helps a bit
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **Most likely B.** Good rain means the plants probably already have the water they can use. The yellowing suggests something else is short, possibly nitrogen. Water added to a field that is not short of water has nothing to fix.
>
> If you chose C, hold on to that reason. It is the idea this unit tests. Note also that yellow leaves are a clue and not proof.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete picture

A **stave** is one of the upright wooden boards that make up a barrel. Imagine a barrel whose staves are cut to different heights. Pour liquid in, and it spills over the shortest one.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A barrel with four staves of different heights. Amber liquid, representing harvest, spills over the shortest stave, Nitrogen. Phosphorus is next shortest, then Water, then Potassium.](Attachments/ch03_it01_v1.jpg)
*The shortest stave sets the harvest level. Raise it, and the next-shortest takes over.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

**How the picture maps to a field:**

| In the barrel | In the field |
| --- | --- |
| One stave | One thing the crop needs |
| Height of that stave | The harvest that supply alone could support |
| Level of the amber liquid | The harvest you actually get |
| Shortest stave | What is holding the harvest back now |

The amber liquid is **harvest**, not irrigation water. Water is one of the staves.

#### Step 2: The same field as numbers

Here is the farmer's field, with made-up but realistic figures in tonnes per hectare (t/ha). Each figure is a **ceiling**: the most the field could yield if only that supply held it back.

| Supply | Ceiling (t/ha) |  |
| --- | --- | --- |
| Nitrogen | 3 | ← smallest |
| Phosphorus | 5 |  |
| Water | 6 |  |
| Potassium | 7 |  |

Her harvest is about **3 t/ha**. The plentiful water and potassium cannot make up for the missing nitrogen.

#### Step 3: Worked example

**Question 1: What does irrigation do?**  
Suppose the water ceiling rises from 6 to 8. The smallest ceiling is still nitrogen, at 3. **Gain: 0 t/ha.**  
*Why:* the pump raised a stave that was not spilling.

**Question 2: What does nitrogen fertilizer do?** (Fertilizer is a material added to soil to supply nutrients.)  
Suppose the nitrogen ceiling rises from 3 to 8. The ceilings are now nitrogen 8, phosphorus 5, water 6, potassium 7. The smallest is 5. **New harvest: 5 t/ha.**  
*Why it stops at 5 and not 8:* phosphorus is now the shortest stave.

**Question 3: How big is the change?**

$$
\frac{5-3}{3}\times 100 \approx 67\%
$$

**Question 4: What does this mean for land?**  
Suppose the district needs 600 tonnes of maize.

| Harvest | Land needed (demand ÷ yield) |
| --- | --- |
| 3 t/ha (nitrogen left short) | 200 ha |
| 5 t/ha (nitrogen supplied) | 120 ha |

*Why it matters:* skipping the missing nutrient saves fertilizer but needs 80 more hectares for the same food. Using less of an input therefore does not automatically mean a smaller total footprint. The fertilizer has impacts too, so both sides must be counted.

#### Step 4: Your turn (faded example)

A second field is in a dry district.

| Supply | Ceiling (t/ha) |
| --- | --- |
| Water | 2.5 |
| Potassium | 3.5 |
| Nitrogen | 4.5 |
| Phosphorus | 5.5 |

> [!question] Faded steps  
> **Step 1 (done for you):** The smallest ceiling is water, so the harvest is about 2.5 t/ha.  
> **Step 2:** Nitrogen fertilizer raises the nitrogen ceiling to 7. What is the harvest?  
> **Step 3:** Instead, irrigation raises the water ceiling to 6. What is the harvest, and what limits it now?  
> **Step 4:** The district needs 350 tonnes. How much land is needed before and after irrigation?

> [!check]- Answer & Why  
> **Step 2:** Still **2.5 t/ha**. Water remains the smallest ceiling.  
> **Step 3:** The smallest of 6, 3.5, 4.5 and 5.5 is **3.5 t/ha**, so **potassium** limits now. The gain is 1.0 t/ha, although the water ceiling rose by 3.5.  
> **Step 4:** Before: $350 \div 2.5 = 140$ ha. After: $350 \div 3.5 = 100$ ha.
>
> The same pump that was useless on the first field helps here. The input did not change; the shortest stave did.

#### Step 5: The general rule

The crop's harvest sits near the smallest of the ceilings. In symbols, where "min" means "the smallest of":

$$
\text{Yield} \approx \min(\text{water ceiling},\ \text{nitrogen ceiling},\ \text{phosphorus ceiling},\ \text{potassium ceiling})
$$

Now the names:

- **Limiting factor:** the supply with the smallest ceiling, which is holding yield back now.
- **Shifting bottleneck:** once you relieve one limiting factor, another takes its place.

"Scarcest" means scarcest **compared with what the crop needs**, not smallest by weight. A crop needs far more of some things than others.

```mermaid
flowchart TD
    A["Estimate the ceiling for each supply"] --> B["Smallest ceiling = limiting factor"]
    B --> C{"Does the proposed input raise that one?"}
    C -- "No" --> D["Yield stays about the same"]
    C -- "Yes" --> E["Yield rises, at most to the next ceiling"]
    E --> F["A new limiting factor takes over"]
    F --> B
```

### First-Principles Mechanism & Misconceptions

#### Why one shortage can cap everything

A plant cannot freely swap one need for another. Each does a different job:

| Nutrient | One main job | Common warning sign, especially in maize |
| --- | --- | --- |
| **Nitrogen** | Building the green material that captures light | Pale plant; older leaves yellow from the tip along the middle vein |
| **Phosphorus** | Handling energy inside the plant; early root growth | Stunted young plants; dark or purplish leaves |
| **Potassium** | Helping leaf pores open and close, which manages water | Yellow, then brown and dry, edges on older leaves |

A **nutrient deficiency** means the plant cannot get enough of a nutrient for normal growth. With these three, signs often show first on **older leaves**, because the plant can move these nutrients out of old leaves to feed new growth.

Signs are evidence, not a verdict. Waterlogged roots, disease and normal ageing can also yellow leaves. To separate these competing explanations, a farmer can get a soil test, or add the suspected nutrient to a small strip and compare it with the untreated crop beside it. The untreated crop is the baseline, and both get the same weather.

#### Misconception: "Adding more of any input raises yield"

> [!question] Predict  
> On the first field, nitrogen took the harvest from 3 to 5 t/ha. The farmer reasons: "Nitrogen worked. The same amount again will add another 2 t/ha." Will it?

> [!check]- Refute and Repair  
> **No.** After the first addition, phosphorus is the limit at 5 t/ha. Raising the nitrogen ceiling further leaves the smallest ceiling at 5.
>
> **Why the mistake is tempting:** the first addition really did work, so it feels like a property of nitrogen. It was a property of nitrogen **being short on that field at that time**.
>
> **Repair:** before each new addition, ask again which supply is scarcest now.

Too much can also **lower** yield. Excess water fills the air spaces that roots need. Very heavy nitrogen can make grain stalks tall and weak, so they fall over. Heavy fertilizer doses can damage young roots.

#### Where the barrel picture breaks

The barrel is a first estimate, and it fails in these ways:

1. **Real limits are softer.** Gains shrink as you near the next limit (diminishing returns). When two staves are nearly level, raising both can do much more than raising either one.
2. **Staves affect each other.** Nutrients reach roots dissolved in soil water, so dry soil can leave a crop short of nitrogen that is present in the ground.
3. **There are more than four staves.** Light, temperature, pests and disease can limit too.
4. **Heights change during the season.** Water may be plentiful at planting and scarce at flowering.
5. **A tall stave does no harm in a barrel,** but excess of an input can harm a crop.

### Contrasting Cases

|  | Case A: wet season | Case B: dry spell | Case C: cool early season | Non-example: empty shops |
| --- | --- | --- | --- | --- |
| **What you see** | Pale plants, yellow older leaves | Wilting at flowering; soil test shows ample nutrients | Small, purplish young maize | Town short of grain while farm stores are full; bridge washed out |
| **Likely limit** | Nitrogen | Water | Phosphorus | Transport link |
| **Useful action** | Supply nitrogen | Supply water if available | Confirm, then address phosphorus supply | Repair the bridge or use another route |
| **Poor action** | More irrigation | More fertilizer | More nitrogen | Subsidise fertilizer to fix today's shortage |

In Case C, cold soil can slow phosphorus uptake even when the soil holds some, so confirm the cause before buying.

The last column is a **non-example**. It has a bottleneck, but not a limiting factor on crop growth. The food was grown and did not reach buyers, so a field remedy misses the problem. Check where the shortage sits before assuming it is a production failure.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In three sentences or fewer: why can extra water do nothing for a nitrogen-short field, and what happens after nitrogen is supplied?

> [!check]- Answer & Why  
> Yield is held near the ceiling set by the scarcest supply, here nitrogen, and water cannot do nitrogen's job. Supplying nitrogen raises yield only until the next-scarcest supply becomes the limit. The bottleneck has then shifted.

> [!question] 2. Discrimination  
> Which nutrient would you suspect in each field, and what would you do before spending money?  
> **X:** older leaves yellowing from the tip along the middle vein  
> **Y:** older leaves with brown, dry edges  
> **Z:** stunted young plants with purplish leaves

> [!check]- Answer & Why  
> **X:** nitrogen. **Y:** potassium. **Z:** phosphorus.  
> Before spending, rule out other causes and check with a soil test or a small treated strip. Similar signs can come from different problems, and buying the wrong nutrient raises the wrong stave.

> [!question] 3. Novel transfer  
> After a price spike, a government proposes free nitrogen fertilizer only, and claims harvests will rise by the same percentage everywhere. Each region farms 100 ha. The fertilizer raises the nitrogen ceiling to 6 t/ha.
>
| Ceiling (t/ha) | North | South |
| --- | --- | --- |
| Water | 4 | 2 |
| Nitrogen | 1.5 | 4 |
| Phosphorus | 3.5 | 4.5 |
| Potassium | 5 | 5 |
>
> Evaluate the claim. Find the change in total production and say what you would propose.

> [!check]- Answer & Why  
> **The claim is false.**
>
> - **North:** yield goes from 1.5 to 3.5 t/ha (about +133%); phosphorus then limits.
> - **South:** yield stays at 2 t/ha (0%), because water limits.
> - **Total:** from $150 + 200 = 350$ t to $350 + 200 = 550$ t, about +57%.
>
> **Better proposal:** send nitrogen to the North, check phosphorus there next, and look at water options for the South. Also ask whether the water exists to be used, and whether the crisis is partly about food not reaching buyers.

> [!question] 4. Spiral link: yield gap, bottlenecks and delays  
> A field's potential yield is 9 t/ha and its actual yield is 3. Nitrogen raises it to 5.  
> (a) What fraction of the yield gap closed, and why not all of it?  
> (b) Describe a loop that could keep a poor farm short of nitrogen, and name the delay in it.

> [!check]- Answer & Why  
> **(a)** The gap was $9 - 3 = 6$ t/ha and 2 t/ha closed, so **one third**. A yield gap can have several causes stacked in order. Removing one bottleneck exposes the next.
>
> **(b)** Little nitrogen → small harvest → little money → little fertilizer next season → small harvest again. The delay is the season between buying an input and selling the crop. This is one possible loop, and it will not describe every poor farm.

### Retention Anchors

**Primitives**

- **Limiting factor:** the scarcest supply relative to need; it caps yield now.
- **Nutrient deficiency:** too little of a nutrient for normal growth (nitrogen, phosphorus, potassium).
- **Shifting bottleneck:** relieving one limit hands control to the next.

**Causal edges**

- Raise the shortest stave → yield rises, at most to the next limit.
- Raise any other stave → yield stays about the same, or falls if the excess harms the crop.
- Yield stays low while demand is fixed → more land is needed.
- Warning sign → suspicion → test → action.

**Refuted**

- ~~More of any input raises yield.~~ Only relieving what is actually limiting does.
- ~~Less input always means less total impact.~~ Count the extra land too.
- ~~A food shortage always calls for more production.~~ First check whether food is reaching buyers.

**One question to carry:** *What is scarcest now, and what comes next?*
