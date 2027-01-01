## What is in a harvest: tonnes, food energy and protein

### Advance Organizer

A news report says, "This season's harvest fell to 40,000 tonnes." Is that enough food? Weight alone cannot tell you. You first need to know **what** was harvested and **what is inside it**.

You already know that a rate is an amount per something, such as tonnes per hectare, and that units should cancel correctly. This unit chains a few rates together:

**land → weight of harvest → what is in that weight → how many days of eating**

| Idea | What it means | Question it answers |
| --- | --- | --- |
| **Tonne (t)** | A weight: 1 t = 1,000 kg | How heavy is the harvest? |
| **Kilocalorie (kcal)** | An amount of energy. The "Calories" on food labels are kilocalories. | How much fuel does it give a body? |
| **Protein** | A part of food that the body uses to build and repair itself, measured in grams | How much body-building material does it give? |
| **Person-day** | Enough of something for one person for one day | How far does it go? |

For energy, this unit uses **2,100 kcal per person per day**, a common planning figure in emergency food aid. For protein, it uses a rounded **50 g per person per day**. These are averages for a mixed population, so a particular person may need more or less.

> [!question] Entry Prediction  
> Two trucks each carry exactly 1 tonne. One holds wheat grain and the other holds fresh tomatoes. About how many times as much food energy is on the wheat truck: the same, 2 times, 5 times or 20 times?

> [!check]- Answer & Why  
> **About 19 times**, so "20 times" is closest. The trucks weigh the same, but most of a tomato is water. Water adds weight and gives no food energy.

### Chunked Structure & Dual Coding

#### What one tonne holds

These are rounded values for the raw food. Real values vary with the crop type and how dry it is.

| 1 tonne of | Water (approx.) | Food energy | Protein | Person-days of energy |
| --- | --- | --- | --- | --- |
| Wheat grain | 12% | 3,400,000 kcal | 120 kg | about 1,620 |
| Soybeans (dry) | 9% | 4,400,000 kcal | 360 kg | about 2,100 |
| Potatoes | 80% | 750,000 kcal | 20 kg | about 360 |
| Tomatoes | 94% | 180,000 kcal | 9 kg | about 86 |

#### The chain from field to person-days

```mermaid
flowchart LR
    A["Land<br/>(hectares)"] -->|"× tonnes per hectare"| B["Harvest<br/>(tonnes)"]
    B -->|"× kcal per tonne"| C["Food energy<br/>(kcal)"]
    C -->|"÷ 2,100 kcal per person-day"| D["Person-days<br/>of energy"]
    B -->|"× kg protein per tonne"| E["Protein<br/>(kg, then grams)"]
    E -->|"÷ 50 g per person-day"| F["Person-days<br/>of protein"]
```

#### Worked Example 1: one hectare of wheat

A 1-hectare field gives 3 t of wheat. How many person-days does it hold?

**Step 1. Turn weight into energy**, because bodies run on energy, not on weight.

$$
3 \text{ t} \times 3{,}400{,}000 \frac{\text{kcal}}{\text{t}} = 10{,}200{,}000 \text{ kcal}
$$

The tonnes cancel and kcal remain.

**Step 2. Divide by one person's daily need**, to see how many daily portions fit into that total.

$$
10{,}200{,}000 \text{ kcal} \div 2{,}100 \frac{\text{kcal}}{\text{person-day}} \approx 4{,}860 \text{ person-days}
$$

That is about 13 people for a year, since $4{,}860 \div 365 \approx 13$.

**Step 3. Check protein separately**, because enough energy does not guarantee enough protein.

$$
3 \text{ t} \times 120 \frac{\text{kg}}{\text{t}} = 360 \text{ kg} = 360{,}000 \text{ g}
$$

$$
360{,}000 \text{ g} \div 50 \frac{\text{g}}{\text{person-day}} = 7{,}200 \text{ person-days}
$$

**Reading the result:** if wheat were the only food, its energy would cover 4,860 person-days and its protein 7,200. Energy would run out first. This still would not be a healthy diet, which also needs fats, vitamins, minerals and the right mix of protein building blocks.

**In general:**

$$
\text{person-days of energy} = \frac{\text{tonnes} \times \text{kcal per tonne}}{2{,}100}
$$

The answer is an upper limit on what people can eat. Some of a harvest may be lost, fed to animals, saved as seed or removed in processing, such as the husk on rice.

#### Worked Example 2: same land, different crop

One hectare could instead give 20 t of potatoes.

1. Energy: $20 \times 750{,}000 = 15{,}000{,}000$ kcal.
2. Person-days: $15{,}000{,}000 \div 2{,}100 \approx 7{,}140$.
3. Compare on the **same land**: potatoes give 7,140 person-days and wheat gives 4,860.

A tonne of potatoes holds much **less** energy than a tonne of wheat. A hectare of potatoes in this example still gives **more**, because it produces far more tonnes. This does not make potatoes the right choice everywhere, since soil, water, storage and diet also matter.

#### Faded Example: a season short of fertiliser

Fertiliser is material added to soil to supply what plants need to grow. Suppose a village farms 50 ha of wheat. It normally gets 3 t per hectare, but in a season with too little fertiliser it gets 2.4 t per hectare. These are illustrative figures.

> [!question] Complete the steps
>
> 1. Normal harvest: $50 \times 3 = 150$ t, which is about 243,000 person-days of energy.
> 2. Short-season harvest in tonnes: ______
> 3. Short-season person-days: ______
> 4. Percentage change from the normal baseline: ______
> 5. Hectares needed to get 150 t at 2.4 t per hectare: ______

> [!check]- Answer & Why  
> 2. $50 \times 2.4 = 120$ t.  
> 3. $120 \times 3{,}400{,}000 \div 2{,}100 \approx 194{,}000$ person-days. About 49,000 person-days are missing.  
> 4. $(120 - 150) \div 150 = -20\%$. The baseline is the normal harvest.  
> 5. $150 \div 2.4 = 62.5$ ha, which is 12.5 ha or **25% more land**. The harvest fell by 20%, but making up for it takes 25% more land, because the two percentages start from different baselines.

### Discriminative Contrast

#### Equal weight is not equal food

<!-- tapestry-visual:start id=ch00.it04.v1 -->
![Two scales show equal weights of wheat grain and tomatoes; the wheat contains little water and the tomatoes are mostly water.](Attachments/ch00_it04_v1.jpg)
*The scales agree, but the food inside does not.*
<!-- tapestry-visual:end id=ch00.it04.v1 -->

The **same weight** on both scales does not mean the **same food energy**. One tonne of wheat holds about 1,620 person-days of energy, while one tonne of tomatoes holds about 86. Tomatoes are still worth eating for other things they supply, including vitamins.

#### Three more pairs that are easy to confuse

| Pair | First | Second |
| --- | --- | --- |
| Energy and protein | Fuel, counted in kcal | Building material, counted in grams |
| Per tonne and per hectare | What is packed into the food | What is also affected by how much the land grows |
| Food that exists and food people get | Person-days in the harvest | Person-days that reach people who can obtain them |

The last pair matters in a crisis. In 2007–08, world rice prices roughly tripled within months even though the world rice harvest had not collapsed. Export bans and rushed buying played a large part, and other things were changing at the same time. A failed harvest can cause hunger, but hunger can also occur where enough food exists, if people cannot reach it or afford it.

#### What this count cannot settle

| Claim | Why you need more than the claim |
| --- | --- |
| "Using less fertiliser per hectare means less harm overall." | If each hectare grows less, the same food needs more land. Count both. |
| "Local food always means lower emissions." | Person-days say nothing about emissions (gases that warm the climate). Transport is often a small share, and how food is grown can matter more. A local crop in a heated greenhouse may cause more than an imported field crop. |
| "Enough was grown, so everyone will eat." | Growing food and getting it to people are separate steps. |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Produce  
> How many person-days of energy and of protein are in 2 t of dry soybeans?

> [!check]- Answer & Why  
> **Energy:** $2 \times 4{,}400{,}000 \div 2{,}100 \approx 4{,}190$ person-days.
>
> **Protein:** $2 \times 360 = 720$ kg, or 720,000 g. Then $720{,}000 \div 50 = 14{,}400$ person-days.
>
> The two answers differ because energy and protein are separate contents with separate daily needs.

> [!question] 2. Discriminate  
> Farm A grows 8 t of wheat. Farm B grows 30 t of tomatoes. A headline says B "produces far more food". Is that right for food energy?

> [!check]- Answer & Why  
> **No.** A: $8 \times 3{,}400{,}000 \div 2{,}100 \approx 12{,}950$ person-days. B: $30 \times 180{,}000 \div 2{,}100 \approx 2{,}570$ person-days.
>
> B has nearly 4 times the weight, but A has about 5 times the food energy. The headline compared tonnes of unlike foods.

> [!question] 3. Crisis  
> A town of 10,000 people needs all its food energy supplied for 90 days. Officials promise 1,000 t of potatoes. Is it enough? If not, how many tonnes are needed? What would the right tonnage still not guarantee?

> [!check]- Answer & Why  
> **Need:** $10{,}000 \times 90 = 900{,}000$ person-days.
>
> **Supplied:** $1{,}000 \times 750{,}000 \div 2{,}100 \approx 357{,}000$ person-days, enough for only about 36 days.
>
> **Tonnes needed:** rearrange the equation.
>
> $$
> \text{tonnes} = \frac{900{,}000 \times 2{,}100}{750{,}000} = 2{,}520 \text{ t}
> $$
>
> Even 2,520 t would not guarantee that the potatoes arrive unspoiled, reach every household or provide a complete diet.

> [!question] 4. Judge a farming claim  
> Method X gives 4 t of wheat per hectare using 100 kg of fertiliser per hectare. Method Y gives 3 t using 50 kg. A seller says, "Y halves the fertiliser needed to feed the region." The region needs 1,200 t of wheat. Test the claim.

> [!check]- Answer & Why  
> **X:** $1{,}200 \div 4 = 300$ ha, using $300 \times 100 = 30{,}000$ kg of fertiliser.
>
> **Y:** $1{,}200 \div 3 = 400$ ha, using $400 \times 50 = 20{,}000$ kg.
>
> For the same food, Y cuts fertiliser by **one third, not half**, and needs **one third more land**. Whether total harm is lower depends also on what that extra 100 ha was before, such as forest or existing farmland, and on effects on water, soil and wildlife.

### Retention Anchors

- **1 tonne = 1,000 kg.** It tells you weight, not food value.
- **Food "Calorie" = 1 kcal.** Plan with about 2,100 kcal per person per day.
- **Protein is counted separately.** Plan with about 50 g per person per day.
- **Person-days:** tonnes × kcal per tonne ÷ 2,100.
- **Water is weight without food energy.**
- **Per tonne ≠ per hectare.** A food with less per tonne can give more per hectare.
- **Same food from a smaller harvest per hectare needs more hectares.**
- **In the harvest ≠ on the plate.**
