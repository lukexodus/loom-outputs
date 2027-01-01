## Chapter 2 Synthesis: Water: The Field as a Leaky Bucket

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    TX["Soil texture and pore size"] --> WHC["Water-holding capacity: FC minus WP"]
    WHC --> BK["Bucket size: plant-available water"]
    RD["Rooting depth"] --> BK

    IN["Rain and irrigation, and their timing"] --> ST["Water stored in root zone"]
    BK -->|"sets the upper limit"| ST
    ST -->|"no more room"| OUT["Runoff and drainage"]

    WX["Hot, dry, windy air"] -->|"raises demand"| USE["Crop water use: transpiration plus soil evaporation"]
    COV["Soil cover"] -->|"cuts evaporation"| USE
    USE -->|"draws down"| ST

    ST -->|"runs low"| STRESS["Water stress: leaf pores narrow"]
    STRESS --> YL["Lost yield"]
    STAGE["Growth stage"] -->|"sets how much is lost"| YL
    YL --> LAND["More land needed for the same food"]

    SRC["River or aquifer"] --> WD["Water withdrawn"]
    WD --> IN
    METHOD["Delivery method: flood or drip"] --> CONS["Water consumed"]
    METHOD --> RF["Return flow"]
    OUT -->|"only the usable part"| RF
    CONS -->|"leaves less for"| DS["Downstream users"]
    RF -->|"adds back for"| DS

    WD -->|"if from an aquifer"| NET["Pumping minus recharge"]
    NET -->|"if positive"| WT["Water table falls"]
    WT --> COST["Longer lift and higher cost"]
    COST -->|"brakes pumping, weakly if power is cheap"| WD
```

**The chapter in one line:** soil and roots set the size of the bucket, weather and timing decide when it runs low, and where you get the water decides who else goes without.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode |
| --- | --- | --- | --- |
| **A:** Total water in soil **B:** Plant-available water | How wet is the soil? | What can these roots actually use? | Assuming clay always gives crops the most |
| **A:** Transpiration **B:** Soil evaporation | What water loss is tied to growth? | What loss could soil cover reduce? | Calling all vapour "waste" |
| **A:** Seasonal rain total **B:** Daily ledger | Roughly how wet was the season? | Did the crop have water *when it needed it*? | Counting drained or runoff water as crop water |
| **A:** Empty store **B:** DRY day (unmet demand) | Is anything left for tomorrow? | Did the crop go short today? | Flagging a day DRY although demand was met |
| **A:** Water per hectare **B:** Water per amount of food | What does this field need? | What does producing this harvest cost? | Praising a low-use, low-yield field that needs more land |
| **A:** Water withdrawn **B:** Water consumed | How much is taken from the source? | How much does not come back for use? | Treating a smaller withdrawal as an equal saving |
| **A:** Irrigation efficiency **B:** Water saved | What share of the withdrawal is useful? | How much less is consumed, and who gets it? | Expanding the irrigated area with the "spare" water |
| **A:** Pumping stops the fall **B:** The aquifer recovers | Does pumping now equal recharge? | Is recharge exceeding pumping long enough to refill it? | Thinking a stable water table means lost water is back |
| **A:** Water stress **B:** Food crisis | Did roots fail to meet crop need? | Could people get enough food? | Jumping from a DRY flag to a shortage |

### Interleaved Practice Set

> [!question] Problem 1: The storm that "made up for it"  
> Two fields grow the same crop with roots 1 m deep. The sandy field holds 60 mm of plant-available water and the loam holds 150 mm. Both start full. The crop needs 6 mm a day.
>
> There are 12 days without rain, then a 90 mm storm. A neighbour says: "The storm brought more than the 72 mm the crop needed, so neither field went short."
>
> Using the simple ledger, which days are DRY in each field? How much of the storm does each field keep? (Ignore crop use on the storm day.)

> [!check]- Answer & Why  
> **Sand:** 60 ÷ 6 = 10 days of supply. Day 10 empties the store but still meets demand, so it is **not** DRY. Days 11 and 12 are DRY, with a shortfall of 12 mm. The storm refills 60 mm, and the other 30 mm runs off or drains.
>
> **Loam:** after 12 days it has 150 − 72 = 78 mm left, so there are no DRY days. It has room for 72 mm of the storm, and 18 mm runs off or drains.
>
> **Why the neighbour is wrong:** rain that arrives on day 13 cannot supply day 11. Also, the sand cannot store all of it.
>
> **Limit:** a real crop usually feels stress before the store is completely empty, so this ledger is likely to understate the problem. The DRY flags also do not tell you how much yield was lost.

> [!question] Problem 2: One irrigation, two moments  
> A maize field can yield 8 tonnes per hectare with no stress. Use this rough rule for one moderate dry spell:
>
> *share of yield lost ≈ K × share of that stage's water need that was missed*
>
> Use K = 1.5 for flowering and K = 0.4 for leafy growth. Assume each stage needs 150 mm. A dry spell will leave the crop 30 mm short in one of these stages.
>
> 1. What is the yield in each case?
> 2. How much land would each case need to produce 560 tonnes?
> 3. Season-long crop water use is 470 mm in both cases. What is the harvest per unit of water used?

> [!check]- Answer & Why  
> The missed share is 30 ÷ 150 = 20% in both cases.
>
|  | Flowering shortfall | Leafy-growth shortfall |
| --- | --- | --- |
| Yield lost | 1.5 × 20% = 30% | 0.4 × 20% = 8% |
| Yield | 5.6 t/ha | 7.36 t/ha |
| Land for 560 t | 100 ha | about 76 ha |
| Water used per ha | 4,700 t (about 4,700 m³) | 4,700 t (about 4,700 m³) |
| Harvest per water **used by the crop and soil** | about 1.19 kg/m³ | about 1.57 kg/m³ |
>
> **Why:** the same shortfall and the same total water use give different harvests because **timing** differs. If you have only one irrigation to give, protect flowering.
>
> **Limit:** do not simply add up these percentages for several severe dry spells, and do not use maize K values for another crop.

> [!question] Problem 3: The water-saving upgrade  
> A farm withdraws 1,000 thousand m³ from a river.
>
| Under flood watering | Thousand m³ |
| --- | --- |
| Transpired by the crop | 500 |
| Evaporated from soil | 100 |
| Returned to the river, usable and on time | 400 |
>
> With drip, the same crop area needs only 625: 500 transpired, 50 evaporated and 75 returned. The farmer keeps the right to withdraw 1,000 and expands the irrigated area until it is all used.
>
> What happens to efficiency, consumption and downstream supply?

> [!check]- Answer & Why  
> **Efficiency** rises from 500 ÷ 1,000 = 50% to 500 ÷ 625 = 80%.
>
> The area can grow by 1,000 ÷ 625 = **1.6 times**.
>
|  | Flood | Drip with expansion |
| --- | --- | --- |
| Withdrawn | 1,000 | 1,000 |
| Consumed | 600 | 880 |
| Returned | 400 | 120 |
>
> Downstream users get **280 thousand m³ less**, even though the farm is more efficient and withdraws no more than before.
>
> **Without expansion**, consumption would fall from 600 to 550. The real saving would be 50, not the 375 drop in withdrawal.

> [!question] Problem 4: Which change helps the well?  
> A field sits over an aquifer with a drainable share of 0.10. Assume the aquifer area matches the field area. Each year the farmer pumps 500 mm and 200 mm returns as recharge.
>
> - **Option A (soil cover):** pumping drops to 450 mm, and recharge stays at 200 mm.
> - **Option B (drip):** pumping drops to 380 mm, and recharge drops to 90 mm.
>
> How fast does the water table fall now, and under each option? Which option helps more?

> [!check]- Answer & Why  
> Fall in water table = (pumping − recharge) ÷ drainable share.
>
|  | Net loss | Fall per year |
| --- | --- | --- |
| Now | 300 mm | 3.0 m |
| Option A | 250 mm | 2.5 m |
| Option B | 290 mm | 2.9 m |
>
> **Option A helps more**, although B cuts pumping by more. A reduces water that was being lost as vapour. B mostly reduces water that was going back into the aquifer.
>
> **Neither stops the fall.** That needs pumping to equal recharge, and even then the water already lost is not restored. A water table that rises each rainy season could still be falling from year to year.

### Novel Transfer Challenge

> [!question] The rooftop garden and the 10 dry days  
> A school grows vegetables in rooftop beds covering 20 m². The soil is 0.2 m deep and holds 150 mm of plant-available water per metre. The beds start full, and a rain tank holds 600 litres. No rain is expected for 10 days.
>
> - The beds need 7 mm a day with bare soil, or 5 mm a day with soil cover.
> - With a hose, 60% of tank water stays in the root zone. With drip, 90% does. The rest drains off the roof and is not collected.
> - 1 mm of water on 1 m² is 1 litre.
>
> 1. With bare soil and no watering, on which day does demand first go unmet?
> 2. Which mix of cover (yes or no) and watering method gets through all 10 days?
> 3. A student says: "Drip leaves us spare water, so let's double the bed area." Does that work?
> 4. If the water ledger shows no DRY days, can the school promise a full harvest?

> [!check]- Answer & Why  
> **1. Bucket size:** 150 mm/m × 0.2 m = 30 mm. Bare beds use 28 mm in four days, leaving 2 mm. Demand first goes unmet on **day 5**.
>
> **2. Ten-day ledger:** the total supply is the 30 mm in the soil plus whatever the tank delivers. The tank holds the equivalent of 600 ÷ 20 = 30 mm before losses.
>
| Choice | Supply | Need | Result |
| --- | --- | --- | --- |
| Bare, hose | 30 + 18 = 48 mm | 70 mm | 22 mm short |
| Bare, drip | 30 + 27 = 57 mm | 70 mm | 13 mm short |
| Covered, hose | 30 + 18 = 48 mm | 50 mm | 2 mm short |
| **Covered, drip** | 30 + 27 = 57 mm | 50 mm | **Enough** |
>
> Only **cover plus drip** works. Water only as room opens in the soil, or the extra will drain away.
>
> **3. Doubling the area does not work.** With cover and drip, 40 m² needs 20 mm beyond what the soil stores, which is 800 litres delivered. At 90% efficiency, that takes about **889 litres** from a 600-litre tank. The apparent spare water on the original beds is only about 156 litres.
>
> **4. No.** The ledger is simplified, and stress can start before the soil store is empty. Vegetables also have their own sensitive stages, and other problems such as pests or poor soil nutrients can lower the harvest.
>
> **The transferable habit:** size the bucket, run the days in order, trace where each litre goes, and check what any "saved" water is then used for.
