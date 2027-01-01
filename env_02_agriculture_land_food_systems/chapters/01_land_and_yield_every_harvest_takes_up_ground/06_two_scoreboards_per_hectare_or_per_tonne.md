## Two scoreboards: per hectare or per tonne

### Advance Organizer

**Where you are.** You have asked whether extra harvest should come from more field or more from each field. You can also work out the land a town needs: **hectares = tonnes demanded ÷ yield**. And you know a new field costs whatever was there before it, such as wildlife habitat or carbon stored in plants and soil.

**The problem now.** Someone says, "This farm is gentler on the land." Gentler *per what*? One patch of ground, or one sack of food? The two can give opposite answers.

> [!question] Entry Prediction  
> These numbers are invented to keep the arithmetic clean. **Nitrogen** is a plant nutrient in fertilizer and manure. Some of it escapes the field into water or air, where it can cause harm.
>
| Farm | Wheat yield | Nitrogen lost |
| --- | --- | --- |
| Intensive | 6 t/ha | 30 kg/ha |
| Gentle | 4 t/ha | 24 kg/ha |
>
> A town needs 1,200 t of wheat a year. Which farming method loses less nitrogen **in total**? Write down your answer and your reason.

> [!check]- Answer & Why  
> **The intensive method:** 6,000 kg against 7,200 kg. The gentle field loses less on each hectare, but the town needs many more gentle hectares. If you chose "gentle" from the 24 against 30, you read only one scoreboard.

### Concrete-to-Abstract Model

#### Concrete: feed the same town twice

Hold the town's demand fixed at 1,200 t and count both ways.

|  | Intensive | Gentle |
| --- | --- | --- |
| Nitrogen lost per hectare | 30 kg | **24 kg** |
| Land needed (1,200 ÷ yield) | **200 ha** | 300 ha |
| Nitrogen lost in total | **6,000 kg** | 7,200 kg |
| Nitrogen lost per tonne of wheat | **5 kg** | 6 kg |

In the picture, each block is 50 hectares.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Four intensive blocks lose 6,000 kg of nitrogen; six gentle blocks lose 7,200 kg (svg_diagram)">  
<title>Same 1,200 t of wheat, two land areas (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="260" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#1a1a1a`">  
<text x="20" y="28" font-weight="bold">Intensive: 200 ha × 30 kg = 6,000 kg lost</text>  
<g fill="`#f2c14e`" stroke="`#5c4300`">  
<rect x="20" y="42" width="94" height="66" /><rect x="122" y="42" width="94" height="66" /><rect x="224" y="42" width="94" height="66" /><rect x="326" y="42" width="94" height="66" />  
</g>  
<g text-anchor="middle">  
<text x="67" y="80">1,500 kg</text><text x="169" y="80">1,500 kg</text><text x="271" y="80">1,500 kg</text><text x="373" y="80">1,500 kg</text>  
</g>  
<text x="20" y="145" font-weight="bold">Gentle: 300 ha × 24 kg = 7,200 kg lost</text>  
<g fill="`#b7dfa8`" stroke="`#245c1c`">  
<rect x="20" y="159" width="94" height="66" /><rect x="122" y="159" width="94" height="66" /><rect x="224" y="159" width="94" height="66" /><rect x="326" y="159" width="94" height="66" />  
<rect x="428" y="159" width="94" height="66" stroke-dasharray="6 4" stroke-width="2" /><rect x="530" y="159" width="94" height="66" stroke-dasharray="6 4" stroke-width="2" />  
</g>  
<g text-anchor="middle">  
<text x="67" y="197">1,200 kg</text><text x="169" y="197">1,200 kg</text><text x="271" y="197">1,200 kg</text><text x="373" y="197">1,200 kg</text><text x="475" y="197">1,200 kg</text><text x="577" y="197">1,200 kg</text>  
</g>  
<text x="526" y="247" text-anchor="middle">100 extra hectares</text>  
</g>  
</svg>

Each gentle block is cleaner, but there are two more of them.

#### Change the numbers, change the verdict

Now suppose a better gentle method yields **5 t/ha** and loses only **15 kg/ha**.

- Per tonne: 15 ÷ 5 = **3 kg**, which beats the intensive 5 kg.
- Land: 1,200 ÷ 5 = **240 ha**.
- Total nitrogen: 240 × 15 = **3,600 kg**, well under 6,000 kg.

This time the gentle field has the smaller nitrogen footprint. It still uses 40 ha more land.

#### Name the three quantities

- **Impact per hectare:** how much of one effect (here, nitrogen lost) comes from one hectare in a year.
- **Impact per tonne:** how much of that effect comes with each tonne of food harvested.
- **Total footprint for a fixed demand:** the whole amount of that effect needed to supply a set quantity of food.

Each effect gets **its own** footprint. Kilograms of nitrogen and hectares of land cannot be added together.

```mermaid
flowchart TD
    H["Impact per hectare"] --> PT["Impact per tonne"]
    Y["Yield in t/ha"] -->|divides| PT
    PT -->|"times tonnes demanded"| TOT["Total footprint"]
    D["Fixed demand in tonnes"] --> TOT
    D --> L["Hectares needed"]
    Y -->|divides| L
    L --> LAND["Habitat and stored carbon given up"]
    B["What was there before"] --> LAND
```

#### The invariant

Check the units. Hectares cancel:

$$
\frac{\text{kg lost / ha}}{\text{t harvested / ha}} = \text{kg lost per t}
$$

So:

$$
\text{impact per tonne} = \frac{\text{impact per hectare}}{\text{yield}}
$$

$$
\text{total footprint} = \text{impact per tonne} \times \text{tonnes demanded}
$$

To compare two methods, demand cancels out:

$$
\frac{\text{gentle total}}{\text{intensive total}} = \frac{\text{fraction of per-hectare impact that remains}}{\text{fraction of yield that remains}}
$$

- First case: $\frac{24/30}{4/6} = 1.2$, so the gentle total is 20% **larger**. It kept 80% of the impact but only about 67% of the harvest.
- Second case: $\frac{15/30}{5/6} = 0.6$, so the gentle total is 40% **smaller**. It kept 50% of the impact and about 83% of the harvest.

**The rule:** a gentler field lowers the total only if its impact per hectare falls by a **bigger fraction** than its yield does.

Land itself is the simple case. Land per tonne is 1 ÷ yield, so a lower-yielding method always needs more hectares for the same food.

### Worked → Faded Practice + Misconception Repair

#### Worked example: does pushing for more yield always help?

A region needs 600 t of grain. Field M yields 5 t/ha and loses 20 kg of nitrogen per hectare. Field H gets much more fertilizer, yields 6 t/ha and loses 36 kg per hectare.

| Step | Field M | Field H | Why this step |
| --- | --- | --- | --- |
| 1. Land = demand ÷ yield | 600 ÷ 5 = 120 ha | 600 ÷ 6 = 100 ha | Equal food makes the comparison fair |
| 2. Per tonne = per ha ÷ yield | 20 ÷ 5 = 4 kg/t | 36 ÷ 6 = 6 kg/t | Puts both on the food scoreboard |
| 3. Total = per tonne × demand | 2,400 kg | 3,600 kg | Gives the footprint |
| 4. Check: per ha × land | 20 × 120 = 2,400 | 36 × 100 = 3,600 | Two routes must agree |

**Verdict:** H spares 20 ha but loses 1,200 kg **more** nitrogen.

**Why:** you have met diminishing returns, where added inputs buy less and less extra output. Here the sixth tonne per hectare comes with 16 kg of extra loss. The first five averaged 4 kg each.

#### Faded example: your turn

A region needs 800 t of maize. Compare diesel fuel used.

|  | Field T | Field R (less machine work) |
| --- | --- | --- |
| Yield | 5 t/ha | 4 t/ha |
| Diesel | 100 L/ha | 60 L/ha |
| Land for 800 t | 160 ha | 200 ha |

> [!question] Complete the comparison
>
> 1. Find litres per tonne for each field.
> 2. Find total litres for each.
> 3. At what yield would R use the **same** total diesel as T, if R still burns 60 L/ha?

> [!check]- Answer & Why
>
> 1. T: 100 ÷ 5 = **20 L/t**. R: 60 ÷ 4 = **15 L/t**.
> 2. T: 20 × 800 = **16,000 L**. R: 15 × 800 = **12,000 L**.
> 3. Set R's litres per tonne equal to T's: $60 / y = 20$, so $y = 3$ **t/ha**. Below 3 t/ha, R would burn more in total.
>
> R wins on diesel because it keeps 60% of the fuel use and 80% of the yield. It still needs 40 ha more land.

#### Misconception repair

| Claim | Why it tempts | What breaks it | Better statement |
| --- | --- | --- | --- |
| "Using fewer inputs automatically shrinks the total footprint." | Each field really can be cleaner | First case: 20% less loss per hectare, 20% **more** in total | Compare the drop in impact with the drop in yield |
| "Higher yield always means a smaller footprint." | Less land really is needed | Field H: less land, 50% more nitrogen lost | Check every impact; yield can be bought at a high price |

#### What real comparisons show

Organic farming is one set of rules that restricts certain inputs. A 2012 review of European studies found it generally did better per unit of area, but not necessarily per unit of product. For nitrogen washed out of fields, the typical (median) result for organic was 31% lower per area but 49% higher per unit of product. This does not settle every farm or crop: results varied widely, and the evidence is European. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/22947228/)[ec.europa.eu](https://wikis.ec.europa.eu/download/attachments/44157443/Organic%20farming%20systems_Nutrient%20leaching%20and%20run-off_27.pdf?api=v2)

#### Before you trust either scoreboard

- **The place matters.** For the pond beside one field, loss per hectare nearby may matter more than the regional total.
- **Count all the land.** If a method needs a year growing plants only to feed the soil, that ground and year count too.
- **Spared land must stay spared.** If the saved hectares are ploughed for something else, the habitat benefit disappears.
- **Extra land comes from somewhere.** Clearing forest differs from reusing an idle field. Moving the crop elsewhere is displaced production (leakage).
- **Demand may move.** If cheaper grain leads people to use more, the fixed-demand calculation no longer holds.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a field can do less harm per hectare while the food supply it belongs to does more harm in total.

> [!check]- Answer & Why  
> Lower yield means each hectare supplies less food, so the same demand needs more hectares. If the number of hectares grows by a bigger factor than the harm per hectare shrinks, their product rises. A complete answer names **fixed demand**, **yield** and **hectares**.

> [!question] 2. Judge a new claim  
> A government proposes paying rice farmers to switch methods. Its announcement says: "Pesticide (pest-killing chemical) use per hectare falls 30%, so national pesticide use will fall 30%."
>
> Current farming yields 5 t/ha using 2.0 kg of pesticide per hectare. The new method yields 3.5 t/ha using 1.4 kg. The country needs 7,000 t from these farms. Test the claim. What else should the government check?

> [!check]- Answer & Why
>
|  | Current | New |
| --- | --- | --- |
| Pesticide per tonne | 0.4 kg | 0.4 kg |
| Land needed | 1,400 ha | 2,000 ha |
| Total pesticide | 2,800 kg | 2,800 kg |
>
> **The claim is false.** National use does not fall at all, and 600 more hectares are needed. The yield and the pesticide per hectare both fell by 30%, so the two effects cancel.
>
> **Check next:**
>
> - Where the 600 ha would come from, and what is there now.
> - What happens without them. The old 1,400 ha would grow only 4,900 t, leaving 2,100 t to import, go without or find some other way.
> - Which chemicals are used. A kilogram of one can be far more harmful than a kilogram of another.
> - Whether yields under the new method would really be 3.5 t/ha. Anything higher would make total use fall.
>
> If supporters add that the rice is local, that does not change this field calculation. Transport effects must be measured separately.

### Retention Anchors

**Core primitives**

- Impact per hectare: the scoreboard for a piece of ground.
- Impact per tonne = impact per hectare ÷ yield: the scoreboard for food.
- Total footprint = impact per tonne × tonnes demanded.

**Causal edges**

- Lower yield → more hectares for the same food → more habitat or stored carbon at risk.
- Gentler practice → lower impact per hectare → lower total **only if** that gain outruns the yield loss.
- Heavier input use → higher yield → less land, but possibly much more of another impact.

**Boundary conditions**

- Compare the same food and the same demand.
- Judge each impact separately.
- Ask where the extra land comes from, and where the harm lands.

**One question to carry:** "Lower per *what*, and how much food does it deliver?"
