## Chapter 1 Synthesis: Land and Yield: Every Harvest Takes Up Ground

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    POP["People x need per person"] --> D["Crop demand in tonnes"]
    USE["Crops used for feed and fuel"] --> D
    D --> A["Area needed = demand / yield"]
    Y["Yield in t/ha"] --> A
    LIM["Limits: water, nutrients, soil"] -->|"hold yield below potential"| Y
    Y -->|"if low: little cash, few inputs"| LIM

    A --> Q{"Enough suitable ground?"}
    Q -->|"raise yield"| INT["Intensification"]
    Q -->|"add ground"| EXP["Expansion"]
    Q -->|"buy it in"| IMP["Imports, grown elsewhere"]

    INT -->|"if it works"| Y
    INT -->|"may add impacts"| SCORE["Judge per hectare, per tonne and in total"]
    EXP --> LUC["Land-use change: habitat and carbon at risk"]
    IMP -->|"may cause it elsewhere"| LUC
    LUC --> SCORE

    A --> H["Harvest = yield x area harvested"]
    H --> R["Reaching people: H + I - X - L - change in stores"]
    IMP --> R
    R --> P["Price: what buyers want now vs what is offered"]
    D --> P
    P -->|"early buying, delayed selling"| R
```

Read it from the top: demand and yield together set how much ground is needed. Each way of closing a shortfall has its own costs. Growing enough is still a separate step from food reaching people at a price they can pay.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode |
| --- | --- | --- | --- |
| **A:** Harvest grown vs **B:** food reaching people | How much came off the fields? | How much is on offer after trade, losses and stores? | Assuming a record harvest rules out a price spike |
| **A:** Yield vs **B:** production | How much does each hectare give? | How much is there altogether? | Reading higher production as higher yield, when area may have grown |
| **A:** Intensification vs **B:** expansion | Can the same ground give more? | Where would extra ground come from? | Treating either route as free |
| **A:** Per hectare vs **B:** per tonne | What happens to this piece of ground? | What does this amount of food cost in impact? | Calling a practice gentler without checking yield |
| **A:** Potential vs **B:** actual yield | What could excellent local management achieve? | What do farmers harvest now? | Expecting every gap to be cheap or possible to close |
| **A:** Cropland vs **B:** grazing-only land | Could this ground grow a crop for people? | Is grazing its only farming use? | Counting all livestock land as the same |
| **A:** Percent fall in yield vs **B:** percent rise in land | How much less does each hectare give? | How much more ground holds the harvest steady? | Saying a 20% fall needs 20% more land (it needs 25%) |

### Interleaved Practice Set

> [!question] Problem 1: The town with two harvests  
> A town of 20,000 people needs 150 kg of rice per person per year. Its fields give 4 t/ha per harvest, with two harvests a year. Assume no losses.
>
> 1. How much physical field does the town need?
> 2. Next year, yields fall by 25% and the population grows by 10%. How much field is needed now?
> 3. The town has 450 ha. Does it follow that people will go hungry?

> [!check]- Answer & Why
>
> 1. Demand is 20,000 × 0.15 t = **3,000 t a year**. Yearly yield is 4 × 2 = 8 t/ha. Area is 3,000 ÷ 8 = **375 ha**.
> 2. Demand becomes 3,300 t and yearly yield becomes 6 t/ha, so area is 3,300 ÷ 6 = **550 ha**. That is about 47% more land (1.10 ÷ 0.75), not 35%.
> 3. **No.** The 450 ha would give 2,700 t, leaving a 600 t shortfall. Stores or imports might fill it. Whether people go hungry also depends on price, income and distribution.

> [!question] Problem 2: The record that didn't help  
> Figures are in thousand tonnes. L means losses and anything else diverted from food. ΔS is positive when stores are being filled.
>
|  | H | I | X | L | ΔS |
| --- | --- | --- | --- | --- | --- |
| Year 1 | 100 | 5 | 15 | 10 | 0 |
| Year 2 | 104 | 1 | 15 | 10 | +8 |
>
> In Year 2 the price jumps. An official says, "It can't be supply, because we had a record harvest." Test this claim. What would you check next?

> [!check]- Answer & Why  
> Year 1: 100 + 5 − 15 − 10 − 0 = **80**. Year 2: 104 + 1 − 15 − 10 − 8 = **72**.
>
> The harvest rose 4%, but the amount reaching people **fell 10%**. The official looked at H alone.
>
> Next, ask who added to stores and when. Buying before the price rose would support the idea that hoarding helped drive it. Buying only afterwards would suggest it was a response, though it could still have made the rise worse. Also check why imports fell and whether demand changed.

> [!question] Problem 3: The gentler field  
> You need 600 t of wheat. Method A yields 3 t/ha and loses 12 kg of nitrogen per hectare to waterways. Method B yields 6 t/ha and loses 20 kg per hectare. Which is better for the water?

> [!check]- Answer & Why
>
|  | Method A | Method B |
| --- | --- | --- |
| Land needed | 200 ha | 100 ha |
| Nitrogen lost per tonne | 4.0 kg | about 3.3 kg |
| Total nitrogen lost | 2,400 kg | 2,000 kg |
>
> **Method B loses less in total** for the same food, even though it loses more per hectare. With these yields, A would need to lose less than 10 kg/ha to come out ahead.
>
> This settles only the total nitrogen. Where it lands matters too, since a sensitive lake may be near one set of fields. Pesticides, soil and the use of the extra 100 ha need separate judgments.

> [!question] Problem 4: Three plans, no new clearing  
> A region wants more food without clearing forest.
>
> - **Plan A:** 100 ha of maize yielding 5 t/ha now feeds beef cattle. Grow it for people to eat instead. For this exercise, beef returns 5% of the feed's calories as food.
> - **Plan B:** Remove cattle from steep hills that can't grow crops.
> - **Plan C:** Help farmers on 200 ha of rice raise yields from 3 t/ha toward a local potential of 6 t/ha.
>
> Which plans add food, and what must you check?

> [!check]- Answer & Why
>
> - **Plan A can add a lot.** The 500 t of maize now yields beef with the calories of about 25 t of maize. Eating the maize directly could give up to 475 t more in calorie terms. Check that it is suitable and acceptable as human food, what protein is lost and what happens to farm incomes.
> - **Plan B reduces food** if the cattle live only on that grazing. It frees no cropland. There could still be other reasons for it, such as restoring habitat or reducing erosion.
> - **Plan C can add food.** Closing the whole gap would mean 600 t more rice, and closing half would mean 300 t. First find what limits yield (water, nutrients, soil, cash) and whether the extra inputs pay for themselves.
>
> Don't rank A and C on tonnes alone. Maize and rice differ, and the plans differ in how hard they are to carry out.

### Novel Transfer Challenge

> [!question] Solar panels on the rice land  
> An island grows 5,000 t of rice a year on 1,000 ha, at 5 t/ha. Residents eat 4,800 t and the other 200 t is exported. The local potential yield is 7 t/ha with the existing water supply.
>
> A company proposes solar panels on 200 ha, with no rice grown under them. Supporters say, "We lose only a fifth of the land, so a fifth more yield makes up for it."
>
> 1. Is the supporters' arithmetic right?
> 2. What yield would feed residents if the population grew by 5%?
> 3. If the lost output were instead grown abroad at 3 t/ha, how much land would it take?
> 4. What would you want to know before deciding?

> [!check]- Answer & Why
>
> 1. **Not for keeping the same output.** 5,000 t ÷ 800 ha = 6.25 t/ha, which is **25%** higher. A 20% rise gives 4,800 t, enough for today's residents but with nothing left to export.
> 2. Demand would be 5,040 t, so the yield needed is 5,040 ÷ 800 = **6.3 t/ha**. That is below the potential, but it means closing 65% of the yield gap.
> 3. Replacing all 1,000 t would take about **333 ha**, more than the 200 ha given up here. Ask what is on that land now.
> 4. Useful questions include:
>    - What limits yield today, and can farmers afford to remove that limit?
>    - What extra impacts would higher yields bring?
>    - How exposed would the island be to an import price spike, and how large are its stores?
>    - Could the panels go on roofs or on land that can't grow crops?
>    - What do the panels provide, such as replacing imported fuel, and who gains or loses?
>
> **Why:** The food arithmetic does not by itself reject the project. It shows what has to be true for the supporters' promise to hold. The energy benefit belongs on a separate scoreboard, to be weighed openly against the food and land costs.
