## Subsidy audit: an unfamiliar programme

### Advance Organizer

**Goal.** Given a farm programme you have never seen, trace it from its promise to the field and judge what it is likely to do.

**What you bring.** From the last unit, the person a payment is addressed to may not keep it, because landowners can raise rents and sellers can raise input prices. You also have the claim audit with its graded verdict, free pumping power in Punjab, and cheap fertiliser in Malawi and on the North China Plain.

**When to use this.** Use it whenever public money or rules change what a farmer pays, receives or may do.

> [!question] Entry Prediction  
> A government pays most of the cost of **drip irrigation** kits (thin pipes that drip water at the foot of each plant) "to save groundwater". Drip wastes far less water than flooding a field. Will the **aquifer** (the underground store that wells draw from) be better off, worse off, or can you not tell? Name the one fact you would ask for first.

> [!check]- Answer & Why  
> You cannot tell yet. Ask **what the farmer will do with the water no longer needed on the old field**. If spare land and free pumping let the farmer water more hectares, the aquifer can end up worse off. "Less water per hectare" says nothing certain about the total.

### Conceptual Why + Worked Example

#### Three ideas that drive the audit

1. **Stated aim versus changed incentive.** The *aim* is what the programme says it wants. The *changed incentive* is what now costs less, or pays more, for the person making the decision. Farmers respond to their own costs, returns and limits, so start there.
2. **Physical footprint trace.** Follow the farmer's new choice into **water, nitrogen and soil**, per hectare and in total, here and elsewhere.
3. **Redesign and its trade-off.** Change one rule to fix the main problem, then say what that fix gives up.

```mermaid
flowchart TD
    A["1. Stated aim"] --> B["2. Changed incentive: what costs less or pays more?"]
    B --> C["3. Farmer response: input rate, area, crop"]
    C --> W["4. Water"]
    C --> N["4. Nitrogen"]
    C --> S["4. Soil and land"]
    W --> P["5. Winners, losers, cost estimate"]
    N --> P
    S --> P
    P --> V["6. Verdict, missing evidence, redesign"]
    V -. "audit the redesign too" .-> B
```

#### Worked example: the "Bright Drop" programme (invented)

The state pays 75% of the cost of drip kits. One typical farm has 10 hectares (ha) but floods only 4 ha, leaving the rest unplanted. Pumping power is free but supplied for fixed hours, so the farm can pump 32,000 m³ a season. (One m³, a cubic metre, is 1,000 litres.)

**Step 1, aim:** "Save groundwater." *Why write it down:* it is the test the programme must pass, and it names what to measure.

**Step 2, changed incentive:** The kit becomes cheap. Each hectare now needs less pumped water, so the same free water can cover more land. *Why:* the programme lowered the cost of using drip. It put no limit or price on water.

**Step 3, response:** Water applied falls from 800 mm to 500 mm per ha. The farm keeps pumping its full 32,000 m³ and expands. Use this conversion:

$$
1 \text{ mm of water on } 1 \text{ ha} = 10 \text{ m}^3
$$

New area = 32,000 ÷ 5,000 = **6.4 ha**.

#### Step 4: trace the water

Water **consumed** leaves through the crop's leaves or evaporates from the soil. Here, assume all the rest sinks back to the aquifer as **return flow**. Rain adds the same amount in both cases, so leave it out.

<!-- tapestry-visual:start id=ch07.it07.v1 -->
![Before and after farm cross-sections. With drip, equal pumping waters a larger field and much less water seeps back to the aquifer.](Attachments/ch07_it07_v1.jpg)
*Same pumping, more crop, less water finding its way back down.*
<!-- tapestry-visual:end id=ch07.it07.v1 -->

| Per season, one farm | Flooding | Drip |
| --- | --- | --- |
| Applied per ha | 800 mm | 500 mm |
| Consumed per ha | 500 mm | 450 mm |
| Area irrigated | 4 ha | 6.4 ha |
| Pumped | 32,000 m³ | 32,000 m³ |
| **Consumed (net loss from aquifer)** | **20,000 m³** | **28,800 m³** |
| Return flow | 12,000 m³ | 3,200 m³ |

Net loss rises by 8,800 m³, or **44%**. *Why:* irrigation efficiency (consumed ÷ applied) improved from 62.5% to 90%, but the "wasted" water had been going back underground.

#### Step 4, continued: nitrogen and soil

**Nitrogen.** Each planted hectare gets 120 kg and the harvest carries off 70 kg (assume yield per hectare is unchanged). The **surplus**, what goes in but is not harvested, is 50 kg per ha. Across the farm it rises from 200 kg to 320 kg. Less drainage may mean less nitrate washed down from each hectare, so the total effect on groundwater is uncertain. [Inference]

**Soil.** Small, frequent watering may not flush salts below the roots. In a dry area, salt could build up, so ask for soil salt tests.

#### Step 5: people and money

A kit costs $1,200 per ha, of which the state pays $900.

- **Public cost:** 6.4 × 900 = $5,760 per farm. For 2,000 such farms, about **$11.5 million**, buying about **17.6 million m³ more** water consumption each season.
- **Farmer:** pays 6.4 × 300 = $1,920. At $400 profit per irrigated ha (before kit cost), 2.4 extra ha earn $960 a season, repaying the kit in two seasons.
- **Other winners:** kit sellers, who may raise prices, and owners of land that can now be irrigated.
- **Losers:** taxpayers, neighbours with shallow wells, and later farmers who must pump from deeper.

#### Step 6: verdict and redesign

**Verdict:** under these assumptions the programme **fails its stated aim**, although it does grow more food. **Missing evidence:** pump meter readings, irrigated area before and after, and where unused water really goes.

**Redesign:** give the kit subsidy only with a metered pumping cap of 20,000 m³, plus $240 a season to the farmer.

- The farm irrigates 4 ha and consumes 18,000 m³, saving 2,000 m³ (10%) each season.
- The $240 repays the farmer's $1,200 kit share over five seasons (ignoring interest). Without it, the farmer gains no extra crop and has little reason to join.
- **Cost estimate:** $3,600 kit subsidy + $200 meter + $1,200 payments = $5,000 for 10,000 m³ saved over five seasons, or **$0.50 per m³**.

**Trade-off:** water is saved, but the extra 2.4 ha of crop is given up, and someone must check the meters.

### Faded Example

**The "Maize Security Price" (invented).** To "secure the nation's maize supply", the government buys all maize at $300 a tonne and resells it at the market price of $200. Assume resale leaves that price unchanged, and ignore storage costs. The region grows 100,000 ha. Nitrogen (N) costs $2.50 per kg, and each tonne of grain carries off 15 kg of N.

| N applied (kg per ha) | 0 | 50 | 100 | 150 | 200 |
| --- | --- | --- | --- | --- | --- |
| Yield (tonnes per ha) | 2.0 | 3.5 | 4.5 | 5.0 | 5.2 |

**Step 1, aim (done):** more maize.

**Step 2, incentive (done):** each extra tonne now earns the farmer $300 instead of $200.

**Step 3, response (half done):** each 50 kg step of N costs $125. At $200 a tonne the steps return $300, $200, $100 and $40, so the best tested rate is **100 kg**.

> [!question] Fill in the missing steps  
> **A.** What rate pays best at $300?  
> **B.** What is the N surplus per hectare before and after, counting fertiliser as the only input?  
> **C.** What does the programme cost each season, and what is the cost per *extra* tonne?  
> **D.** Name one soil risk, the winners and losers, and one redesign with its trade-off.

> [!check]- Answer & Why  
> **A.** The steps now return $450, $300, $150 and $60. The third beats $125 but the fourth does not, so **150 kg**.
>
> **B.** Before: 100 − (4.5 × 15) = **32.5 kg**. After: 150 − (5.0 × 15) = **75 kg**. Yield rises about 11% while surplus more than doubles, because of diminishing returns: the last dose adds little grain, so much of its N is left over.
>
> **C.** Cost = (300 − 200) × 5.0 × 100,000 = **$50 million**. Extra maize = 0.5 × 100,000 = 50,000 tonnes. That is **$1,000 per extra tonne** for grain that sells at $200. The bonus is also paid on all the tonnes that would have been grown anyway.
>
> **D.** **Soil risk:** a higher maize price can pull sloping grazing land under the plough, adding erosion and giving up stored carbon. **Winners:** maize growers (large ones most, since payment is per tonne), fertiliser sellers and landowners. **Losers:** taxpayers, users of polluted water and displaced grazers.
>
> **Sample redesign:** pay $475 per ha, not tied to output. This matches the farmers' gain: margin after N was 5.0 × 300 − 375 = $1,125 under the guarantee, against 4.5 × 200 − 250 = $650 at market price. It costs $47.5 million and returns surplus to 32.5 kg. **Trade-off:** 50,000 fewer tonnes, and rents may absorb part of the payment.

### Boundary Conditions & Failure Modes

The procedure always needs its assumptions checked. These can reverse or weaken a verdict:

| Check | What can happen |
| --- | --- |
| Can the farmer respond? | With no spare land and the same crop, Bright Drop *saves* 2,000 m³ per farm. |
| Is something else the limiting factor? | Cheap N adds little grain where water or phosphorus is short, but can add surplus. |
| Does the payment bite? | A guaranteed price below the market price changes little while it stays below. |
| Have prices moved? | A fertiliser price spike, as in 2021–22, changes the most profitable rate. Recalculate. |
| Where is the starting point? | Extra fertiliser helps much more on underfed fields than on over-fertilised ones. |
| What lies outside your boundary? | Lower inputs can mean more land elsewhere. "Local" food is not automatically lower in emissions, because production differences can outweigh transport. |

Two limits remain. Your cost estimate is only as good as its stated assumptions, especially how long equipment lasts. And more tonnes grown does not show that more food reaches the people who need it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the "SunPump" grant (invented)  
> To "cut diesel pollution and raise farm incomes", the state pays 80% of a $4,000 solar pump. A farm irrigates 3 ha. Diesel pumping costs $0.12 per m³ and uses 0.1 litre per m³, and each litre releases 2.7 kg of CO2. Solar pumping costs nothing extra per m³. The crop sells for $250 a tonne. Unconsumed water returns to the aquifer. Fertiliser rate is fixed. There are 1,000 such farms.
>
| Applied (mm) | 300 | 400 | 500 | 600 | 700 |
| --- | --- | --- | --- | --- | --- |
| Consumed (mm) | 270 | 340 | 400 | 435 | 450 |
| Yield (t per ha) | 2.5 | 3.6 | 4.4 | 4.8 | 4.9 |
>
> Write the full six-step audit, with your own cost estimate and one redesign.

> [!check]- Answer & Why  
> **1. Aim:** less diesel pollution, higher incomes.
>
> **2. Incentive:** one more m³ falls from $0.12 to zero in running cost.
>
> **3. Response:** 100 mm on 1 ha is 1,000 m³, or $120 with diesel. Extra steps from 300 mm earn $275, $200, $100 and $25. The farm moves from **500 mm to 700 mm**.
>
> **4. Water:** pumping rises from 15,000 to 21,000 m³ (+40%), but consumption rises from 12,000 to 13,500 m³ (+12.5%). Across 1,000 farms that is 1.5 million m³ more lost each season. **Nitrogen:** drainage rises from 100 to 250 mm, so more nitrate is likely to wash down, partly offset by greater harvest removal. [Inference] **Soil:** check for a shallow water table, since extra seepage could waterlog roots or bring up salt.
>
> **5. Money and people:** public cost is $3,200 per farm, $3.2 million in all. Diesel saved is 1,500 litres, about 4.05 t of CO2 a season. Over an assumed 10-season life, that is about **$79 of grant per tonne of CO2**, ignoring emissions from making the equipment. The farm's margin after pumping rises from $1,500 to $3,675. Winners include adopters and pump sellers. Taxpayers pay, and neighbours may face deeper water.
>
> **6. Verdict:** likely to meet both stated aims, with a water cost the aims leave out. **Missing evidence:** water table trend and any expansion of irrigated area.
>
> **Sample redesign:** connect the panels to the power grid and buy unused power, worth $0.12 for each m³ not pumped. If the panels could pump 21,000 m³, a farm stopping at 500 mm earns $720 for unused power. Its total, $3,300 + $720 = $4,020, beats $3,675. **Trade-off:** 1.5 fewer tonnes per farm, plus grid lines, meters and $720 a season, partly offset by the value of the electricity. A metered water cap is another valid answer.

> [!question] Transfer: the "Clean Fields Bonus" (invented)  
> To "reduce farming's environmental damage", a state pays $300 per ha each year to farmers who stop using synthetic nitrogen. On 10,000 enrolled ha, yield falls from 5.0 to 3.5 tonnes per ha. Demand is fixed, and the shortfall is grown on newly cleared land yielding 3.0 tonnes per ha. Audit it.

> [!check]- Answer & Why  
> **Aim and incentive:** less damage is the aim, but the payment rewards *not buying an input*, not a measured fall in damage.
>
> **Trace:** the shortfall is 10,000 × 1.5 = 15,000 tonnes, requiring **5,000 ha** of new land. Total land for the same food rises 50%. Nitrogen surplus and runoff on enrolled land may fall, depending on what manure or nitrogen-fixing crops replace the fertiliser. Clearing gives up habitat and stored carbon, and disturbed soil can erode. Water effects need local data.
>
> **Money and people:** $3 million a year. Enrolled farmers gain if the payment exceeds lost profit. Farms that already used little synthetic nitrogen have the most reason to join, so some money buys no change. Taxpayers and people relying on the cleared land lose.
>
> **Verdict:** the broad claim is not supported by these numbers. A local gain is possible, but it comes with a large land cost. **Missing evidence:** long-run yields and where replacement crops really grow.
>
> **Redesign:** pay for measured cuts in surplus while yield is maintained, using split doses, better timing or crop rotation. **Trade-off:** measuring is costly, and cuts per hectare may be smaller than from stopping synthetic nitrogen.

### Retention Anchors

**Decision triggers**

- "To save X": ask whether one more unit of X now costs the user anything.
- "More efficient": ask what happens to the amount saved.
- "Guaranteed price": recalculate the best input rate and check whether land use expands.
- "Greener per hectare": check the total land needed for the same food.

**Invariants**

- Aim → incentive → response → water, nitrogen, soil → people and money → verdict and redesign.
- Always state a baseline, a total and a cost with its assumptions.
- Every redesign gets its own audit and names what it gives up.

**Error traps**

- Treating a good intention as a result.
- Confusing water pumped with water consumed.
- Dividing cost by *all* output when the programme caused only the *extra* output.
- Assuming the named recipient keeps the money.
