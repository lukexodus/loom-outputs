## To plough or not: tillage and what it trades

### Advance Organizer

You are in Chapter 4, on the soil under every harvest. Two ideas carry forward:

- **The soil ledger:** soil forms very slowly, so erosion faster than formation shrinks the stock.
- **Organic matter:** it acts as the soil's sponge (holding water) and pantry (holding nutrients).

From the last chapter, keep one more: food can also be gained by cutting losses, without growing more.

This unit takes up one decision a farmer makes every season: **disturb the soil before planting, or leave it alone?** The answer changes weeds, erosion, water and yield together. Your job is to work out what is traded **on a particular field**.

> [!question] Entry Prediction  
> Two maize fields are both watered only by rain (**rainfed**).
>
> - **Hill field:** sloping, in a dry area.
> - **Flat field:** level, in a rainy area, and slow to dry out.
>
> Both farmers stop ploughing and leave last season's stalks on the ground. Will yield change the same way on both? Commit to an answer and one reason.

> [!check]- Answer & Why  
> Probably not. Covering the soil saves water. On the dry hill field, water is likely the limiting factor, so saving it can protect or raise yield. The flat field already has plenty, and a cover that keeps it wet can lower yield. These are tendencies, and a real field can differ.

### Concrete-to-Abstract Model

#### The case

Maize prices have just spiked, so every sack counts. Before planting, the hill farmer runs a plough through the field. Weeds and old stalks are buried, and the soil looks clean and loose. Then a heavy storm arrives. With nothing covering it, loose soil washes downhill in brown streams.

The plough solved one problem and exposed the field to another.

**Tillage** means mechanically turning or stirring soil, usually to prepare for planting or to kill weeds.

**No-till** means planting into unploughed soil. In the version studied here, **crop residue** (leftover stalks, leaves and straw) stays on top as a cover.

| What happens | Tillage | No-till with residue |
| --- | --- | --- |
| Weeds | Many are uprooted or buried | Need another control, often **herbicide** (weed-killing chemical) |
| Surface in a storm | Often bare and loose | Shielded from raindrops |
| Crumbs and channels | Broken up in the tilled layer | Left largely in place |
| Soil wetness | Dries faster | Stays wetter |
| Tractor or animal work | More passes | Fewer passes |

Neither column is the "good" one. A drier surface is a loss on a thirsty field and can be a gain on a soggy one.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Side-by-side hillside cutaways. The bare ploughed side loses muddy runoff downhill. The residue-covered side lets more water soak in through soil channels.](Attachments/ch04_it03_v1.jpg)
*Same slope, same storm: the cover changes where the water and soil go.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

#### The causal structure

```mermaid
flowchart TD
    A["Stop tilling and keep residue"] --> B["Surface stays covered"]
    A --> C["Weeds are no longer buried"]
    A --> D["Fewer field passes"]
    B --> E["Less erosion"]
    B --> F["Less runoff and soil evaporation"]
    B --> G["Surface stays wetter and cooler"]
    F -->|"field short of water"| H["Yield can rise"]
    G -->|"field already wet"| I["Yield can fall"]
    C --> J["Another weed control needed"]
    J -->|"weeds escape it"| I
    D --> K["Less fuel and labour"]
```

#### The invariant

**A tillage choice moves weeds, erosion and yield together, and the field's conditions set how far each one moves.** So ask four things:

1. What limits this field: water, wetness, weeds, or something else?
2. How exposed is it to erosion (slope, heavy rain, wind)?
3. Will residue actually stay on the ground?
4. How will weeds be controlled, and what will that cost?

Compare against the **same field tilled** as your baseline.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the hill field

All field numbers here are **invented for practice**. They are per hectare for one crop a year. Maize sells at ₱16,000 per tonne.

|  | Plough | No-till with residue |
| --- | --- | --- |
| Yield | 3.0 t | 2.9 t |
| Tillage cost | ₱6,000 | ₱0 |
| Weed control cost | ₱3,000 | ₱7,000 |
| Other costs | ₱20,000 | ₱20,000 |
| Soil lost per year | 18 t | 3 t |

**Step 1: Margin.** *Why: the farmer has to live on this.*

- Plough: $3.0 \times 16{,}000 - 29{,}000 = ₱19{,}000$
- No-till: $2.9 \times 16{,}000 - 27{,}000 = ₱19{,}400$

No-till is ahead by only ₱400, despite the lower yield.

**Step 2: Soil ledger.** *Why: tonnes are easier to judge as depth.* One millimetre of soil over a hectare weighs about 12 t.

- Plough: $18 \div 12 = 1.5$ mm a year, or 30 mm in 20 years
- No-till: $3 \div 12 = 0.25$ mm a year, or 5 mm in 20 years

A global compilation puts the middle (median) soil production rate at 0.017 mm a year. No-till loses far less here, but still more than that typical rate of formation. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1948917/table/T1)

**Step 3: Land for a fixed demand.** *Why: a lower yield has to be made up somewhere.* Suppose buyers need 870 t.

- Plough: $870 \div 3.0 = 290$ ha
- No-till: $870 \div 2.9 = 300$ ha

No-till needs 10 more hectares, which could mean clearing habitat. Total soil loss is still much lower: $300 \times 3 = 900$ t against $290 \times 18 = 5{,}220$ t.

**Step 4: A price spike.** *Why: prices change what a missing 0.1 t is worth.* The two margins are equal when

$$
3.0p - 29{,}000 = 2.9p - 27{,}000 \quad\Rightarrow\quad p = ₱20{,}000 \text{ per tonne}
$$

Above that price, ploughing earns slightly more this season. At ₱24,000 it earns ₱43,000 against ₱42,600. The spike has not changed how much soil washes away.

**Verdict for this field:** no-till with residue gives up a little yield and some land, adds weed-control dependence, and saves much soil. [Inference] With these numbers I would favour it, provided the residue stays and the weeds remain controllable. That is a judgement about priorities, which arithmetic alone cannot settle.

> [!question] Faded step: the flat, slow-drying field  
> Same ₱16,000 price. Invented figures per hectare:
>
|  | Plough | No-till with residue |
| --- | --- | --- |
| Yield | 5.0 t | 4.6 t |
| Total cost | ₱40,000 | ₱37,000 |
| Soil lost per year | 2 t | 1 t |
>
> Find (a) both margins, (b) the land each needs to supply 920 t, and (c) what is traded.

> [!check]- Answer & Why  
> **(a)** Plough: $5.0 \times 16{,}000 - 40{,}000 = ₱40{,}000$. No-till: $4.6 \times 16{,}000 - 37{,}000 = ₱36{,}600$.
>
> **(b)** Plough: $920 \div 5.0 = 184$ ha. No-till: $920 \div 4.6 = 200$ ha.
>
> **(c)** No-till saves 1 t of soil per hectare, but gives up 0.4 t of maize (8%) and ₱3,400, and needs 16 more hectares. Total soil loss falls from 368 t to 200 t.
>
> **Why it differs from the hill:** this flat field had little erosion to prevent, and extra wetness did not help. On these numbers, ploughing is defensible.

#### Misconception repair: "No-till always raises yields"

It does not. A study pooling many earlier trials (a **meta-analysis**) found that no-till lowered yields by 5.7% on average compared with conventional tillage. It covered 610 studies, 48 crops and 63 countries. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC6128901)[espace.curtin.edu.au](https://espace.curtin.edu.au/handle/20.500.11937/75596?show=full)

The average hides large differences:

- In dry climates, no-till combined with residue and **rotation** (changing crops between seasons) significantly raised rainfed yields. [espace.curtin.edu.au](https://espace.curtin.edu.au/handle/20.500.11937/75596?show=full)
- In moist climates, no-till yields averaged 6 to 9 percent lower. [ucdavis](https://www.ucdavis.edu/news/no-till-agriculture-may-not-bring-hoped-boost-global-crop-yields-study-finds)
- In dry areas, no-till without those two companions lowered yields. [ucdavis](https://www.ucdavis.edu/news/no-till-agriculture-may-not-bring-hoped-boost-global-crop-yields-study-finds)
- Crop matters too: oilseeds, cotton and legumes matched tilled yields, while maize and rice lost more than wheat. [espace.curtin.edu.au](https://espace.curtin.edu.au/handle/20.500.11937/75592?show=full)

**Uncertainty:** a reanalysis by Tanadini and Mehrabi argued that the factors used, including residue and dryness, explain the differences little better than chance. The version found is a preprint, meaning it had not been peer reviewed. Treat the patterns above as starting guesses to test locally. [biorxiv](https://www.biorxiv.org/content/10.1101/179358v1.full.pdf+html)

**A related trap: "Less work on the field means a smaller total footprint."** Fewer passes save fuel per hectare. If yield also falls, meeting the same demand takes more land, as Step 3 showed. Count both before deciding.

#### How strong is the erosion case?

Much stronger than the yield case. In 39 direct comparisons, no-till reduced erosion by a median factor of 20, and by at least 2.5. The size of the benefit varies enormously between sites. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1948917/figure/F4)

The cost often shows up in weed control. No-till relies primarily on herbicides. Repeating the same ones can breed **herbicide resistance**: the few weeds that survive the spray multiply. This is not inevitable. A nine-year Pennsylvania experiment found that herbicide use could be cut when diverse rotations and several control methods were combined. [phys](https://phys.org/news/2021-08-no-till-production-farmers-herbicide-weeds.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why the same switch to no-till with residue can raise yield on one field and lower it on another.

> [!check]- Answer & Why  
> A strong answer links the practice to what limits the field. Residue reduces runoff and evaporation, so more water stays available. Where water stress limits the crop, that can raise yield. Where soil is already wet, extra wetness can lower it, and escaped weeds can lower yield on either kind of field.
>
> **Why this matters:** "no-till saves water" describes a mechanism. Whether saved water becomes grain depends on whether the crop lacked it.

> [!question] 2. Apply it to a new case  
> During a grain shortage, an official says: "Pay every farmer to stop ploughing. Harvests will rise and the shortage will end."
>
> One applicant has a sloping rainfed field in a dry area. She feeds nearly all her stalks to her goats, and one weed there survives the usual herbicide. What would you tell the official, about this field and about the claim?

> [!check]- Answer & Why  
> **This field:** do not assume a gain.
>
> - With the stalks removed, most of the cover that protects soil and water is missing. Dry-area evidence warns that no-till without residue and rotation can lower yield.
> - The surviving weed needs another control, such as rotation, hand weeding or occasional tillage.
> - The slope still makes erosion a real concern. Options are to keep enough stalks on the ground and find other goat feed, which has a cost, or to grow a cover crop.
>
> **A fair test:** run tilled and no-till strips side by side in the same seasons. Record yield, weeds, soil loss and costs, so that weather affects both alike.
>
> **The claim:** "harvests will rise" does not hold everywhere. "The shortage will end" also assumes that too little production is the cause. Check storage losses, transport and whether grain is reaching buyers at prices they can pay.

### Retention Anchors

**Core primitives**

- **Tillage:** turning or stirring soil.
- **No-till with residue:** planting into unploughed soil under last crop's leftovers.
- **The trade:** weeds, erosion and yield must be judged together.

**Causal edges**

- Residue cover → less erosion, runoff and evaporation
- Saved water → more yield **only if** water was limiting
- No burying of weeds → another weed control is needed
- Lower yield → more land for the same demand
- Higher crop price → each lost tonne costs more

**Boundary conditions**

- The yield result depends on climate, crop, residue, rotation, weeds and years under no-till.
- A global average cannot predict one field.
- Less erosion does not mean zero erosion.
- Good for soil, good for this season's income and good for total land use are three separate questions.

**Sources**

- Pittelkow et al. (2015), *Nature* 517: [record and abstract](https://espace.curtin.edu.au/handle/20.500.11937/75596?show=full)
- Pittelkow et al. (2015), *Field Crops Research* 183: [record and abstract](https://espace.curtin.edu.au/handle/20.500.11937/75592?show=full)
- UC Davis: [summary of the *Nature* study](https://www.ucdavis.edu/news/no-till-agriculture-may-not-bring-hoped-boost-global-crop-yields-study-finds)
- Montgomery (2007), *PNAS*: [soil erosion and agricultural sustainability](https://pmc.ncbi.nlm.nih.gov/articles/PMC1948917)
- Tanadini and Mehrabi: [preprint reanalysis](https://www.biorxiv.org/content/10.1101/179358v1)
- Penn State: [weed control in no-till](https://www.psu.edu/news/research/story/no-till-production-farmers-can-cut-herbicide-use-control-weeds-protect-profits)
