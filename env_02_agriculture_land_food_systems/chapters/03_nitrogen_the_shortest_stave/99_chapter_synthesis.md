## Chapter 3 Synthesis: Nitrogen: The Shortest Stave

**The chapter in one line:** find what is scarcest, work out what relieving it buys, then follow the nitrogen to the harvest, the soil and the exits.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GAS["Gas price"] --> FERT["Fertiliser price"]
    TRADE["Blocked trade routes"] --> FERT
    FERT --> RATE["Nitrogen rate the farmer chooses"]
    CROP["Crop price"] --> RATE

    SOURCES["Sources: fertiliser, fixation, manure brought in, rain"] --> SUPPLY["Usable nitrogen in the field"]
    RATE --> SOURCES
    MIN["Mineralisation: release from the soil store"] --> SUPPLY
    STORE["Soil nitrogen store"] --> MIN

    SUPPLY --> LIMIT{"Is nitrogen the shortest stave?"}
    LIMIT -->|"Yes"| YIELD["Yield rises, by less with each extra dose"]
    LIMIT -->|"No"| OTHER["Fix water or another nutrient first"]

    YIELD --> REMOVE["Nitrogen removed in harvest"]
    SUPPLY --> EXITS["Four exits: leaching, runoff, ammonia, gases from waterlogged soil"]
    PRACTICE["Timing, placement, split doses, cover crops"] -->|"reduce"| EXITS

    SOURCES --> LEDGER["Soil change = inputs - harvest - losses"]
    REMOVE --> LEDGER
    EXITS --> LEDGER
    LEDGER --> STORE

    YIELD --> LAND["Land needed for a fixed food demand"]
    YIELD --> FOOD["Food produced"]
    FOOD --> ACCESS{"Can people get it and afford it?"}
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Nutrient deficiency / **B:** limiting factor | A nutrient is too low for normal growth | You ask what is capping yield *now* (it may be water) | You add nitrogen to a pale, waterlogged or dry crop and gain little |
| **A:** Mineralisation / **B:** fixation | Nitrogen is released from once-living material | Legume root bacteria capture nitrogen gas | You count old soil nitrogen as new supply |
| **A:** Moving nitrogen / **B:** adding nitrogen | Manure carries it from one field to another | Fixation or Haber-Bosch brings it in from the air | You think manure alone can expand the whole food system's supply |
| **A:** Best-paying rate / **B:** highest-yield rate | The farmer compares extra harvest with extra cost | You only ask for the most grain per hectare | The last sacks cost more than they earn |
| **A:** Surplus ($I - H$) / **B:** soil change ($I - H - L$) | You compare inputs with harvest removal | You ask what happened to the soil store | A positive surplus gets read as "savings", though losses may have taken it all |
| **A:** Leaching / **B:** runoff | Dissolved nitrogen drains *down* | Water carries it *across* the surface | You pick a fix for the wrong path |
| **A:** Ammonia loss / **B:** waterlogging loss | Urea or manure sits on the surface in warmth and wind | Nitrate sits in oxygen-poor soil | Covering urea is expected to solve a drainage problem |
| **A:** Per-hectare impact / **B:** total impact | You judge one field's intensity | Food demand is held fixed and all land is counted | A low-yield system looks greener than it is |
| **A:** Production shortage / **B:** access failure | Harvests and stocks are too small | Food exists but people cannot reach or afford it | You send fertiliser to fix a road or income problem |

### Interleaved Practice Set

> [!question] 1. The sack that stopped paying  
> A maize farmer's extra harvest from successive sacks of urea is **300, 220, 150, 90 and 40 kg**. A sack costs $30 and holds 23 kg of nitrogen. Maize sells for $0.25 per kg.
>
> Gas then rises by $10 per MMBtu, and the rise is fully passed on.
>
> (a) How many sacks paid before, and how many pay now?  
> (b) What happens to the harvest?  
> (c) What else would you check before predicting what farmers do?

> [!check]- Answer & Why  
> **(a)** Before: break-even is 30 ÷ 0.25 = **120 kg**. Sacks 1–3 beat it, so buy **3**.
>
> Extra cost per kg of nitrogen is 36 × 10 ÷ 820 ≈ $0.44. Per sack that is 23 × 0.44 ≈ $10.10, so a sack now costs about $40.10.
>
> New break-even is 40.10 ÷ 0.25 ≈ **160 kg**. The third sack gives only 150 kg, so buy **2**.
>
> **(b)** Harvest falls by **150 kg**.
>
> **(c)** Check the crop price. At about $0.33 per kg, break-even returns to about 120 kg and the third sack pays again. Also check whether the sacks were bought before the spike.
>
> **Why:** the decision depends on the *extra* harvest and *both* prices.

> [!question] 2. The "efficient" field  
> Per hectare, for one season:
>
|  | Field A | Field B |
| --- | --- | --- |
| Fertiliser N | 40 kg | 120 kg |
| Rain N | 5 kg | 5 kg |
| N removed in harvest | 55 kg | 80 kg |
| N lost | 10 kg | 30 kg |
>
> A soil test says mineralisation released 35 kg in Field A. Field A's owner says: "My nitrogen use efficiency is far higher, so my farming is greener and sustainable." Evaluate.

> [!check]- Answer & Why
>
> - **Field A:** 45 − 55 − 10 = **−20 kg**. NUE is 55 ÷ 45 ≈ **122%**.
> - **Field B:** 125 − 80 − 30 = **+15 kg**. NUE is 80 ÷ 125 = **64%**.
>
> Field A's efficiency is above 100% because it is **drawing down the soil store**. The 35 kg of mineralisation is not added as an input, since that nitrogen was already inside the field.
>
> **What is fair in the claim:** A lost less nitrogen this season, both per hectare and per kg harvested.
>
> **What is not:** "sustainable" does not follow from a falling store. A also removes less nitrogen in its harvest. For the same crop at the same protein level, matching B would take about 80 ÷ 55 ≈ **1.45 times the land**.
>
> B is not automatically fine either: 30 kg still left the field.

> [!question] 3. Friday's urea  
> A farmer plans to spread a full season's urea on the surface of a young crop. It is warm and windy, a heavy storm is forecast tonight, the field slopes, and its bottom corner stays waterlogged for days.
>
> Which exits are open? What would you change, and does a cover crop or a switch to local manure solve it?

> [!check]- Answer & Why  
> **Exits:**
>
> - **Ammonia** from urea on the surface in warm wind, before the rain arrives.
> - **Runoff** down the slope in the storm.
> - **Leaching** where water drains through.
> - **Nitrogen gas and nitrous oxide** from the waterlogged corner, once nitrate forms there.
>
> **Changes:** wait until after the storm, split the dose to match crop uptake, and place or cover the urea. Treat the wet corner separately, for example by improving drainage or not fertilising it while it is saturated. Better drainage can increase leaching if nitrate is still waiting there.
>
> **Cover crop:** it can catch leftovers later, but it does little about tonight's losses.
>
> **Local manure:** manure can leave by all four exits, and "local" says nothing about how much escapes.
>
> **Harvest:** if nitrogen is limiting, keeping more of it can raise yield or hold yield with less fertiliser. The schedule still has to survive the weather, labour and delivery.

> [!question] 4. The half-price promise  
> A minister halves the sack price from $30 to $15 and says this will end hunger. Maize sells for $0.25 per kg.
>
> - **District A** farms get 300, 220, 150, 90, 40 kg from successive sacks.
> - **District B** is short of water and gets 100, 40, 10 kg.
>
> Where does output rise, what does the government pay per extra kg, and does hunger end?

> [!check]- Answer & Why  
> Break-even falls from **120 kg** to **60 kg**.
>
> - **District A:** farmers go from 3 sacks to 4, adding 90 kg. The subsidy is paid on all 4 sacks, so it costs $60, or about **$0.67 per extra kg**. That is well above the crop's $0.25 price. Of the $60, $45 goes to sacks they would have bought anyway.
> - **District B:** farmers go from 0 sacks to 1, adding 100 kg. It costs $15, or **$0.15 per extra kg**.
>
> District B responds better *at this margin*, but its gains stop quickly because **water is the next limit**.
>
> **Hunger:** more maize does not show that hungry households can reach or afford it. Check prices, incomes, roads and distribution.

### Novel Transfer Challenge

> [!question] The island that stopped importing  
> The island of Veska grows its own wheat on 1,000 hectares and needs **4,000 tonnes** a year. It bans imported fertiliser. Farmers switch to manure from local chickens, which eat **imported feed**.
>
| Per hectare | Before | First season after |
| --- | --- | --- |
| Wheat yield | 4.0 t | 2.8 t |
| Total N inputs | 105 kg | 50 kg |
| N removed in harvest | 70 kg | 49 kg |
| N lost | 30 kg | 20 kg |
>
> Officials announce: "Nitrogen losses are down by a third, our food is now local and green, and we no longer depend on outsiders."
>
> Test all three claims and predict what may happen next.

> [!check]- Answer & Why  
> **Claim 1: losses are down a third.** This is true *per hectare*. Meeting demand now needs 4,000 ÷ 2.8 ≈ **1,429 hectares**, or 429 more.
>
> - Before: 1,000 × 30 kg = **30 t** of nitrogen lost.
> - After: 1,429 × 20 kg ≈ **28.6 t** lost.
>
> The total falls by only about 5%. This assumes the new land exists and performs as well as the old, which is optimistic. Using it also has its own environmental costs.
>
> **Claim 2: local and green.** The manure's nitrogen came in with the feed. Growing that feed used land and nitrogen elsewhere, with losses there too. "Local" does not measure any of this.
>
> **Claim 3: no dependence.** The dependence has moved from imported fertiliser to **imported feed**.
>
> **What happens next:**
>
> - Before: 105 − 70 − 30 = **+5 kg** per hectare.
> - After: 50 − 49 − 20 = **−19 kg** per hectare.
>
> The soil store is now falling. If this continues, mineralisation is likely to weaken and yields may drop further, so the first season may flatter the policy.
>
> **Food security:** if the extra land is unavailable, 1,000 hectares give only 2,800 t, a **1,200 t gap**. Imports or stocks might fill it, so hunger is not automatic. Check who can still get food at a price they can pay.
>
> **A better test of any alternative:** is nitrogen limiting, which exits does the change close, what happens to harvest and soil over several seasons, and what land is needed at home and abroad?
