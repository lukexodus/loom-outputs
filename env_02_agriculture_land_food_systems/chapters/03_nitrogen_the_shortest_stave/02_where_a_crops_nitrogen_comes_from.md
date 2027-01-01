## Where a crop's nitrogen comes from

### Advance Organizer

**Where you are:** Chapter 3, *Nitrogen: The Shortest Stave*, second unit.

**What you bring:**

- A harvest can be counted three ways: tonnes, food energy (kilocalories) and protein.
- Pale leaves after good rain can point to a limit other than water, such as a shortage of nitrogen.

**The problem this unit solves:** once you know nitrogen is the shortest stave, you need to know what can lengthen it, and how fast.

**A case to hold on to.** In 2021, Sri Lanka's government abruptly banned imports of chemical fertiliser, aiming to move to organic farming. Rice harvests then fell sharply, and the ban was largely reversed within the year. A shortage of foreign currency was hurting the country at the same time, so other things were changing too. Still, why couldn't farmers simply switch to another source of nitrogen?

> [!question] Entry Prediction  
> About 78% of air is nitrogen gas, and air moves in and out of a leaf through its pores. Your maize is pale because it is short of nitrogen. Which is true, and why?
>
> - **A.** The leaves will slowly make up the shortage from the air.
> - **B.** The roots will absorb the gas from air spaces in the soil.
> - **C.** The maize cannot use the gas in either place.

> [!check]- Answer & Why  
> **C.** Nitrogen gas is made of two nitrogen atoms bonded very tightly together. Maize has no way to split them, so the gas can pass in and out of the plant unused. Being surrounded by something is different from being supplied with it.

### Concrete-to-Abstract Model

#### Why the crop wants nitrogen

Picture two sacks of wheat of equal weight, one with more protein than the other. The higher-protein sack took more nitrogen out of its field.

Protein is built from small units called *amino acids*, and every one contains nitrogen. A plant's working machinery is largely protein. Its green, light-capturing pigment also contains nitrogen, which is why a nitrogen-short crop turns pale.

A standard rule of thumb is that protein is about 16% nitrogen by weight (it varies a little between foods):

$$
\text{nitrogen} = 0.16 \times \text{protein}
$$

So of the three harvest measures, **protein** is the one that tracks nitrogen. Starch and oil, which supply much of our food energy, contain essentially none.

Crops take in nitrogen mainly through their roots, dissolved in soil water, in two forms:

- **ammonium**, which is nitrogen joined to hydrogen
- **nitrate**, which is nitrogen joined to oxygen

#### The supply map

```mermaid
flowchart TD
  AIR["Nitrogen gas in air<br/>crop cannot use it directly"]
  BAC["Bacteria in legume roots"]
  LEG["Legume plant<br/>bean, pea, clover"]
  DEAD["Decaying remains and manure"]
  BAG["Bought fertiliser"]
  RAIN["Rain, small amount"]
  SOIL["Ammonium and nitrate<br/>dissolved at the roots"]
  CROP["Crop protein"]
  OUT["Carried off in harvest"]
  AIR -->|"limit: sugar, water, nutrients"| BAC
  BAC --> LEG
  LEG -->|"seeds or forage removed"| OUT
  LEG -->|"leftovers"| DEAD
  DEAD -->|"limit: amount, richness, warmth, moisture"| SOIL
  BAG -->|"limit: money and delivery"| SOIL
  RAIN -->|"limit: what the air carries"| SOIL
  SOIL -->|"limit: water and root reach"| CROP
  CROP --> OUT
```

#### Route 1: release from decay (mineralisation)

Spread manure, or leave bean leaves on the soil. Bacteria and fungi feed on this *organic matter* (material that came from living things). They keep some of its nitrogen to build their own bodies and release the surplus as ammonium. Other bacteria turn much of that into nitrate.

This release is **mineralisation**: nitrogen locked inside once-living material becomes simple dissolved forms that roots can take up.

Three things limit its speed:

- **Warmth and moisture.** Microbes work slowly in cold or very dry soil. Waterlogging pushes out the air many of them need.
- **Nitrogen richness.** Fresh bean leaves are fairly rich and release nitrogen readily. Straw is poor: microbes hold on to what it has and may even borrow dissolved nitrogen from the soil for a while.
- **Amount.** Only what is in the remains can come out.

Manure deserves care. Its nitrogen came from feed, so if the feed grew elsewhere, manure *moves* nitrogen from that land to yours. The animals also keep some in meat or milk.

#### Route 2: fixation on legume roots

*Legumes* are the bean family, including peas, clover and soybean. They partner with certain bacteria that live in small swellings on their roots, called *nodules*.

The bacteria split nitrogen gas and turn it into a form the plant can use. This is **fixation**. In return, the plant feeds the bacteria sugar made in its leaves.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A bean plant with its roots in soil. A magnified root nodule shows bacteria taking nitrogen gas from soil air, receiving sugar from the leaves and passing usable nitrogen to the plant.](Attachments/ch03_it02_v1.webp)
*A trade inside the root: the plant pays sugar, the bacteria supply usable nitrogen.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

What limits it:

- It needs a legume **and** suitable bacteria.
- It runs on sugar, so a stunted legume fixes little.
- Drought, waterlogging or a shortage of another nutrient such as phosphorus can slow it.
- If the soil already holds plenty of dissolved nitrogen, the legume uses that and fixes less.

The fixed nitrogen goes into the **legume** first. Harvesting the beans carries much of it away. A later crop mostly gets what is in the leftovers, and only as they decay (Route 1).

#### Route 3 and the small extras

**Bought fertiliser** arrives ready for roots, or quickly becomes so. Its supply is capped by what the farmer can afford and what actually reaches the farm. A blocked port can cut it off. It still needs water to carry it to roots.

**Rain** brings a little dissolved nitrogen. Some bacteria living freely in soil also fix a little.

#### The invariant

A crop gets only the nitrogen that **reaches its roots in a usable form while it is growing**. A large stock elsewhere, whether in air, straw or roots, is not a supply until something converts it into a fast enough flow.

| Route | Where the nitrogen was | Main cap on delivery |
| --- | --- | --- |
| Decay | In remains or manure | Amount, richness, warmth, moisture |
| Legume fixation | In air | Legume growth and growing conditions |
| Bought fertiliser | In a bag | Money, transport, application |
| Rain | In the air, in forms rain can wash down | Small and outside the farmer's control |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: can this field feed its wheat?

The numbers are illustrative. A farmer aims for 5 tonnes of wheat per hectare at 12% protein. Assume three quarters of the plant's nitrogen ends up in the grain. Also assume the crop captures every kilogram delivered, which is generous.

**Step 1: nitrogen in the grain.** We start from protein because that is where the nitrogen is.

$$
5000 \times 0.12 = 600 \text{ kg protein}
$$

$$
600 \times 0.16 = 96 \text{ kg nitrogen per hectare}
$$

**Step 2: nitrogen in the whole plant.** Stems, leaves and roots need it too.

$$
0.75 \times \text{total} = 96 \quad\Rightarrow\quad \text{total} = 128 \text{ kg}
$$

**Step 3: add the deliveries.** Decay is split into two periods because the same soil releases at different speeds.

| Source | Calculation | kg per hectare |
| --- | --- | --- |
| Decay, cool period | 60 days × 0.25 kg per day | 15 |
| Decay, warm period | 60 days × 0.75 kg per day | 45 |
| Rain | given | 8 |
| **Total** |  | **68** |

**Step 4: work back to a harvest.** Assume protein stays at 12%.

- Nitrogen in grain: $68 \times 0.75 = 51$ kg
- Protein: $51 \div 0.16 = 318.75$ kg
- Grain: $318.75 \div 0.12 \approx 2656$ kg, about **2.66 t/ha**

**Step 5: see the land consequence.** To grow 1,000 tonnes of wheat takes 200 ha at 5 t/ha, but about **376 ha** at 2.66 t/ha.

#### Faded example: wheat after beans

> [!question] Your turn  
> Beans grew on this field last season. They fixed 120 kg of nitrogen per hectare. The leftovers on the field hold 40 kg, and half of that is released while the wheat grows.
>
> 1. *(Done for you)* Background decay and rain still deliver 68 kg.
> 2. What is the total delivery?
> 3. What grain harvest can it support?
> 4. How large is the gap from 128 kg?
> 5. Why not add all 120 kg?

> [!check]- Answer & Why  
> 2. $68 + 20 = 88$ kg per hectare.  
> 3. $88 \times 0.75 = 66$ kg in grain. Then $66 \div 0.16 = 412.5$ kg protein, and $412.5 \div 0.12 = 3437.5$ kg, about **3.44 t/ha**.  
> 4. $128 - 88 = 40$ kg.  
> 5. Only 40 kg remained in the leftovers, and only half of that was released in time. The beans helped, but fixation by last season's crop is not the same as delivery to this one.

#### Misconception repair

**"Crops take nitrogen gas straight from the air."** The idea is tempting because plants *do* take carbon dioxide from air through their leaves. Nitrogen gas is different: a pale crop can stand in open air and stay pale. Legumes are no real exception, since **bacteria** do the splitting, and a legume cannot do it without them.

**"Using no bought fertiliser automatically means a smaller footprint."** Impact per hectare may well fall. But if yield also falls and demand stays the same, more land is needed. In the worked example that meant 376 ha instead of 200. The extra could cost habitat and stored carbon, at home or wherever replacement food is grown. To judge, compare impact per tonne and total footprint, not only impact per hectare. The result can go either way.

The word "local" does not settle this either: it tells you where a crop grew, not how it got its nitrogen or what that cost.

**Back to Sri Lanka.** Removing one route did not speed up the others. Manure needs animals and feed, legumes need land and a growing season, and decay runs at the pace of material and weather. This helps explain the fall in harvests, though the currency crisis must be weighed as a competing cause.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A farmer spreads plenty of manure and sows into cold soil. Three weeks later the seedlings are pale. Give a causal explanation, and say what you expect as the soil warms.

> [!check]- Answer & Why  
> Much of the manure's nitrogen is still locked in organic matter. Cold microbes release it slowly, so the flow to the roots falls short of what the seedlings need, even though the stock in the soil may be large. The nitrogen gas overhead cannot fill the gap.
>
> As the soil warms, and if it stays moist, release should speed up and new growth may turn greener. If it does not, check competing explanations: manure that is poor in nitrogen, waterlogging, damaged roots or a different missing nutrient.

> [!question] 2. Judge a new claim  
> A programme says: "Next season, replacing all bought fertiliser with clover and compost will grow the same grain with a smaller environmental footprint." (*Compost* is partly decayed plant or food waste.) What must be true for this to hold?

> [!check]- Answer & Why  
> There are two claims, and each needs its own evidence.
>
> **Same grain:** compost and clover leftovers must release enough nitrogen *during the grain's season*. Ask how much compost is available, how rich it is and how fast it releases. Clover must have been grown already, or it needs land and time first, and only some of its nitrogen reaches the grain.
>
> **Smaller footprint:** compare total footprint for the same amount of food. If yield drops, or clover displaces a grain harvest, more land may be needed elsewhere. Count where the compost material came from too.
>
> The claim is not impossible. It is unproven until measured supply and yields support it. A field with ample material and warm, moist soil could give a very different result from one without.

### Retention Anchors

**Core primitives**

- Protein contains nitrogen (about 16% by weight).
- **Mineralisation:** decay releases nitrogen from once-living material.
- **Fixation:** bacteria on legume roots turn nitrogen gas into a usable form.
- Bought fertiliser is a third main route, and rain adds a little.

**Causal edges**

- Warmer, suitably moist soil → faster release from decay.
- Healthier legume growth → more sugar for bacteria → more potential fixation.
- Less usable nitrogen → less protein and growth → lower yield.
- Lower yield with unchanged demand → more land needed.

**Boundary conditions**

- Gas in the air is not a supply to the crop.
- Manure can move nitrogen between fields without adding any to the wider food system.
- More nitrogen does not help much when water or another nutrient is the shortest stave.
- Growing food is not the same as getting it to buyers. A hunger crisis may be a distribution failure that no change in nitrogen supply would fix.
