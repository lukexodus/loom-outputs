## Chapter 5 Synthesis: Farming Claims: Count the Whole System

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Farming claim"] --> B["Fix metric, denominator, baseline"]
    B --> C["Compare the same food"]
    C --> D["Draw the same box for each option"]
    D --> E["Count stages: growing, packing, transport, waste"]
    E --> F["Convert gases to CO2e"]

    N["Less available nitrogen, when limiting"] -->|lowers| Y["Yield"]
    Y -->|"divides per-hectare impact"| C
    Y -->|"sets area needed for same food"| L["Land"]
    L -->|"extra or displaced production enters the box"| D
    L --> S["Spare or share: depends on wildlife response"]
    Y -->|"better margin or cheaper crop"| R["Rebound: more area or more use"]
    R -->|"erodes expected saving"| S
    R -->|"raises total use"| W["Water or other resource total"]

    I["More carbon input to soil"] --> K["Soil carbon stock rises"]
    K -->|"losses rise with stock"| T["Saturation: gain shrinks"]
    P["Practice stops or decay speeds up"] -->|"stock falls"| K
    K -->|"only the rise counts as storage"| F

    F --> V["Verdict per claim part, with flip number"]
    S --> V
    T --> V
    W --> V
```

### Side-by-Side Discrimination Table

A **flip number** is the value of one input at which the verdict reverses.

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Per hectare** vs **per tonne** | Asking about pressure on a particular field or area | Comparing ways to supply the same food | A low-yield system looks better while needing more land |
| **Stage saving** vs **whole-box saving** | Describing one step, such as trucking | Judging the food's total impact | A large cut to a small stage is reported as a large total cut |
| **Food miles** vs **total per kg** | Describing transport distance | Comparing climate impact of supplies | Heating, cultivation or transport mode is missed |
| **Organic** vs **low-input** | The rule excludes synthetic fertilizer | The farm buys less input, possibly including synthetic fertilizer | Results from one are credited to the other |
| **Transition shock** vs **long-run yield gap** | Measuring disruption during a switch | Measuring the difference once the system has adjusted | One bad season is treated as permanent performance |
| **Land sparing** vs **land sharing** | Wildlife drops sharply under light farming, and spared land can be protected | Wildlife tolerates light farming but drops at high yields | One arrangement is applied to every species |
| **Carbon stock** vs **carbon storage** | Stating how much carbon is there now | Stating how much it has risen over a period | Carbon-rich soil is assumed to be absorbing a lot |
| **Saturation** vs **reversal** | The stock still rises or levels off, but gains shrink | The stock falls | A slowing sink is confused with an emitting soil |
| **Water withdrawn** vs **water consumed** | Asking how much is pumped or diverted | Asking how much does not return for reuse | Less pumping is reported as water saved |
| **Food grown** vs **food arriving** | Measuring harvest | Measuring supply that reaches buyers | Growing more is proposed when losses on the way are the constraint |
| **Unsupported** vs **contradicted** | The evidence needed to decide is missing | The evidence shows the opposite | A missing number is treated as proof of falsehood |

### Interleaved Practice Set

All figures are invented for practice and are not measurements of real farms, crops or places.

> [!question] 1. The tomato stall  
> A stall says: "Our tomatoes travel 50 km, not 2,000 km, so they are far greener." Both supplies go by road at 0.10 kg CO2e per tonne-km.
>
| Per kg bought | Local heated | Distant unheated |
| --- | --- | --- |
| Growing, kg CO2e | 1.8 | 0.4 |
| Packing, kg CO2e | 0.1 | 0.1 |
| Distance, km | 50 | 2,000 |
| Fraction eaten | 95% | 80% |
>
> (a) Compare totals at the market. (b) Find the local growing figure that makes them tie. (c) Does counting food eaten change the ranking? Ignore disposal emissions.

> [!check]- Answer & Why  
> **(a)** $E = G + P + d \times f / 1000$
>
> - Local: $1.8 + 0.1 + 50 \times 0.10/1000 = 1.905$ kg CO2e/kg
> - Distant: $0.4 + 0.1 + 2000 \times 0.10/1000 = 0.700$ kg CO2e/kg
>
> Local transport is much lower, but its total is about 2.7 times higher.
>
> **(b)** $G + 0.1 + 0.005 = 0.700$, so $G = 0.595$ kg CO2e/kg. Below this, local wins at the market.
>
> **(c)** Per kg eaten: local $1.905 / 0.95 \approx 2.01$; distant $0.700 / 0.80 = 0.875$. The ranking holds, although the gap narrows in ratio.
>
> **Verdict:** shorter distance is supported. "Far greener" is contradicted on CO2e for these figures.

> [!question] 2. Less nitrogen, more nature?  
> A region must supply 4,500 t of rice. In the first season of a trial, nitrogen falls from 150 to 90 kg/ha and yield falls from 5.0 to 4.5 t/ha. Each tonne harvested removes 15 kg of nitrogen. The claim is: "This cuts nitrogen losses and frees land for nature."
>
> Audit both parts and give a flip number for each.

> [!check]- Answer & Why
>
| For 4,500 t | Before | After |
| --- | --- | --- |
| Area, ha | 900 | 1,000 |
| Nitrogen in, kg | 135,000 | 90,000 |
| Nitrogen out in harvest, kg | 67,500 | 67,500 |
| In minus out, kg | 67,500 | 22,500 |
>
> **Nitrogen:** the surplus that stays or escapes falls by two thirds. This supports lower loss potential in that season, but does not measure each exit or the long-run result. The flip yield satisfies $(4500/Y) \times 90 - 67{,}500 = 67{,}500$, so $Y = 3.0$ t/ha.
>
> **Land:** contradicted for the same food. The region needs 100 ha **more**. The flip yield is 5.0 t/ha. Above it, less area would be needed, although protection would still decide whether that land went to nature.
>
> **Why:** a win on nitrogen does not settle land.

> [!question] 3. The permanent offset  
> A farm emits 3.0 t CO2e per hectare each year. A new practice raised soil carbon input from 2 to 3 t C/ha/year. The yearly loss fraction is 0.05. The soil started at 40 t C/ha and now holds 50. The farm says: "Our soil cancels our emissions, permanently." Assume yield and other emissions are unchanged.
>
> Test the claim at the start, now, at the new resting level, and if the practice stops now.

> [!check]- Answer & Why  
> Yearly change in stock = input − (loss fraction × stock). Multiply t C by 3.67 for t CO2.
>
| Moment | Soil change, t C/ha/year | Soil CO2, t/ha/year | Net farm result, t CO2e/ha/year |
| --- | --- | --- | --- |
| Start, stock 40 | +1.0 | 3.7 stored | about 0.7 net removal |
| Now, stock 50 | +0.5 | 1.8 stored | about 1.2 net emission |
| Resting, stock 60 | 0 | 0 | 3.0 net emission |
| Stops at stock 50 | −0.5 | 1.8 released | about 4.8 net emission |
>
> The resting level is $3 / 0.05 = 60$ t C/ha. The claim held at the start and does not hold now. To cancel emissions, storage must be at least $3.0 / 3.67 \approx 0.82$ t C/ha/year, which requires a stock below about 44 t C/ha.
>
> "Permanently" is contradicted: the gain saturates and can reverse.

> [!question] 4. The water-saving upgrade  
> A farm switches from flood to drip irrigation, then expands using the water it no longer pumps. Unconsumed water returns to a source that downstream users can draw on.
>
|  | Flood | Drip |
| --- | --- | --- |
| Area, ha | 10 | 13 |
| Withdrawn, m³/ha | 10,000 | 7,000 |
| Consumed, m³/ha | 6,000 | 6,500 |
| Yield, t/ha | 4.0 | 5.0 |
>
> The claim is: "We save water." Which versions of it survive?

> [!check]- Answer & Why
>
| Measure | Before | After | Result |
| --- | --- | --- | --- |
| Total withdrawn, m³ | 100,000 | 91,000 | 9% lower |
| Total consumed, m³ | 60,000 | 84,500 | about 41% higher |
| Food, t | 40 | 65 | higher |
| Consumed per tonne, m³ | 1,500 | 1,300 | about 13% lower |
>
> - **"We pump less":** supported.
> - **"We use less water per tonne":** supported.
> - **"We leave more water for others":** contradicted. Return flow drops from 40,000 to 6,500 m³.
>
> **Flip number:** total consumption matches the old level at $60{,}000 / 6{,}500 \approx 9.2$ ha. Any larger drip area consumes more than before.
>
> **Why:** efficiency per tonne and total pressure on the source are different metrics. Expansion is the rebound.

### Novel Transfer Challenge

> [!question] The tower lettuce  
> An indoor vertical farm in a city advertises: **"Zero food miles, 95% less land, 90% less water. The climate-friendly lettuce that saves forests."** It would replace 300 t of highland field lettuce a year. All figures are invented.
>
|  | Vertical farm | Highland field |
| --- | --- | --- |
| Electricity, kWh/kg | 10 | not counted (negligible) |
| Electricity factor, kg CO2e/kWh | 0.70 | not applicable |
| Other growing emissions, kg CO2e/kg | 0 | 0.30 |
| Packing, kg CO2e/kg | 0.10 | 0.10 |
| Road distance, km (0.10 kg CO2e/t-km) | 20 | 250 |
| Yield, kg/m² of land/year | 60 | 3 |
>
> Grade each part separately, give flip numbers where possible, and test whether storing carbon in the freed land could cover any extra emissions. Use 1.8 t CO2/ha/year as a temporary storage rate.

> [!check]- Answer & Why  
> **Climate per kg**
>
> - Vertical: $10 \times 0.70 + 0.10 + 20 \times 0.10/1000 = 7.102$ kg CO2e
> - Field: $0.30 + 0.10 + 250 \times 0.10/1000 = 0.425$ kg CO2e
>
> **Land for 300 t:** vertical 0.5 ha; field 10 ha; at most 9.5 ha freed.
>
| Claim part | Grade | Reason | Flip number |
| --- | --- | --- | --- |
| Zero food miles | Contradicted | It travels 20 km, and the transport saving is only 0.023 kg CO2e/kg | 0 km |
| 95% less land | Supported for the growing site | $1 - 3/60 = 95\%$; land used to generate electricity is outside these figures | A vertical yield below 60 makes the cut smaller than 95% |
| 90% less water | Unsupported | No figures, denominator, or withdrawn-versus-consumed distinction | Missing: water consumed per kg for both |
| Climate-friendly | Contradicted | About 16.7 times the field's CO2e | Electricity factor about 0.032 kg/kWh, or use about 0.46 kWh/kg at 0.70 |
| Saves forests | Unsupported | Freed farmland is not automatically protected forest | Missing: what happens to the 9.5 ha, and whether demand changes |
>
> **Can the freed land compensate?**
>
> - Extra emissions: $300{,}000 \times (7.102 - 0.425) \approx 2{,}000{,}000$ kg, or about 2,000 t CO2e a year.
> - Soil storage: $9.5 \times 1.8 \approx 17$ t CO2 a year.
>
> Storage covers under 1%, and it saturates and can reverse. This tests soil storage only; regrowing vegetation would need its own figures.
>
> **Bottom line:** the design can save land while worsening climate impact. Cleaner electricity could reverse the climate verdict, but it would not by itself establish the water or forest claims.
