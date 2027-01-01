## Chapter 5 Synthesis: Trophic Cascades and Ecological Interventions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SUN["Sunlight"] -->|"(+) energy in"| PROD["Producers: kelp, algae, willows"]
    NUT["Limiting nutrient"] -->|"(+) raises growth ceiling"| PROD
    PROD -->|"(+) food, only part passes up"| GRAZ["Grazers: urchins, elk"]
    GRAZ -->|"(+) food, only part passes up"| PRED["Predators: otters, wolves"]
    PRED -->|"(−) eats"| GRAZ
    GRAZ -->|"(−) eats"| PROD

    PROD -->|"dead matter"| DEC["Decomposers"]
    GRAZ -->|"dead matter and waste"| DEC
    PRED -->|"dead matter and waste"| DEC
    DEC -->|"(+) releases nutrients"| NUT
    DEC -->|"(−) uses oxygen in cut-off water"| OXY["Bottom oxygen"]
    OXY -->|"(−) if oxygen runs out, mud can release P"| NUT

    PROD -.->|"energy leaves"| HEAT["Heat"]
    GRAZ -.->|"energy leaves"| HEAT
    PRED -.->|"energy leaves"| HEAT
    DEC -.->|"energy leaves"| HEAT

    ACT["Intervention: remove, restore or enrich"] -.->|"changes top-down push"| PRED
    ACT -.->|"changes bottom-up supply"| NUT
    ACT -->|"then check"| EVID["All stocks, flows, time path, comparison area, other causes"]
```

**How to read it:** Matter loops back through decomposers, while energy passes through and leaves as heat. Top-down effects travel from predators toward producers. Bottom-up effects travel from supply toward predators.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Top-down** vs **B: Bottom-up** | A change in eaters moves the levels below | A change in supply moves the levels above | Assuming only one can act at a time |
| **A: Keystone** vs **B: Most abundant** | Influence is far larger than the species' share of mass | You are only describing how much there is | Ranking importance by mass alone |
| **A: Trophic cascade** vs **B: Any indirect effect** | A predator's effect passes down feeding links | The go-between can be anything, such as oxygen or nutrients | Calling every chain of effects a cascade |
| **A: Stock** vs **B: Flow** | You ask how much is there now | You ask how much is made or moved per unit of time | Reading a flat stock as "nothing is happening" |
| **A: Energy flow** vs **B: Nutrient cycling** | You track how much food energy reaches a level | You track where atoms such as N and P go | Saying energy is recycled |
| **A: Limiting nutrient** vs **B: Smallest amount in grams** | You compare supply with the organism's recipe | You are only listing concentrations | Picking P just because its number is smaller |
| **A: Arrow signs** vs **B: Rates or a model** | You need the direction along one path | You need size, timing or the result of opposing paths | Treating (+) and (−) as amounts |
| **A: Balance point** vs **B: Time path** | You ask where the system could settle | You ask what happens on the way there | Missing delays, swings or deep lows |
| **A: Reintroduction** vs **B: Recovery** | A species has been put back | The other stocks and processes have actually returned | Declaring success because the animal is present |
| **A: Real oscillation** vs **B: Step-size artefact** | The pattern stays much the same with a smaller `dt` | The pattern changes a lot or disappears with a smaller `dt` | Explaining a computer error as ecology |

### Interleaved Practice Set

The scenarios and numbers below are made up for practice.

> [!question] Problem 1: Two changes in one lake  
> In a lake, pike eat small fish, small fish eat zooplankton (tiny grazing animals), and zooplankton eat algae. The water holds 0.30 g of available N and 0.10 g of available P per m³.
>
> In the same spring, managers add pike and a farm starts leaking nitrogen into the lake.
>
> 1. Which nutrient limits algae at the start?
> 2. Will algae rise or fall?
> 3. How could you separate the two causes?

> [!check]- Answer & Why
>
> 1. **Nitrogen.** The water has 3 g N per 1 g P, below the recipe of about 7 to 1. The 0.10 g of P could match about 0.70 g of N.
> 2. **The arrows alone cannot say.**
>    - Pike path: pike ↑ → small fish ↓ → zooplankton ↑ → algae ↓.
>    - Nitrogen path: N ↑ → algae ceiling ↑, until something else limits.
>
>    The two paths push in opposite directions, so you need their sizes and timing.
> 3. Compare similar enclosed sections of water: neither change, pike only, N only, and both. Track every level over time.
>
> **[Inference]** Enclosures can show what each cause is able to do, but a small enclosure may not behave like the whole lake.

> [!question] Problem 2: Small in mass, large in effect?  
> An island has 1 km² (1,000,000 m²) of habitat. Producers make 10,000 kJ per m² per year, and 10% of that becomes grazer production. A wild cat that eats only these grazers needs 2,000,000 kJ of food per year.
>
> 1. What is the largest number of cats the island's own production could feed?
> 2. What if the transfer efficiency is 5%?
> 3. The cats are a tiny share of the island's living mass. Can they still be a keystone?

> [!check]- Answer & Why
>
> 1. Grazer production is $10{,}000 \times 0.10 = 1{,}000$ kJ/m²/year. Each cat needs $2{,}000{,}000 / 1{,}000 = 2{,}000$ m². The limit is $1{,}000{,}000 / 2{,}000 = 500$ cats.
> 2. Grazer production halves to 500 kJ/m²/year, each cat needs 4,000 m², and the limit becomes **250 cats**.
> 3. **Yes, possibly.** Energy limits how many cats there can be. It does not say how strongly they affect the grazers and plants. To test this, keep cats out of some areas and compare them with similar untouched areas.
>
> These are upper limits, not forecasts. They assume cats get all the grazer production, which is very generous.

> [!question] Problem 3: The model says the kelp is negative  
> A student removes otters in this simulation with `dt = 1.0`. Kelp swings wildly and then drops to −40.
>
> 
>
```python
for step in range(steps):
    urchins += (urchin_growth(urchins, kelp) - otter_eating(urchins)) * dt
    grazing = graze_rate * urchins * kelp
    kelp += (kelp_growth(kelp) - grazing) * dt
```
>
> Find the update-order error. What else should the student check before drawing an ecological conclusion?

> [!check]- Answer & Why  
> **Order error:** `grazing` uses the new urchin number, while the urchin change used the old stocks. Compute all flows first, then update all stocks.
>
> **Eating link:** grazing should leave the kelp and partly enter the urchins. A separate `urchin_growth` function can break that link.
>
> 
>
```python
for step in range(steps):
    grazing = graze_rate * urchins * kelp
    births = conversion * grazing
    deaths = death_rate * urchins
    otter_loss = otter_eating(urchins)

    urchins += (births - deaths - otter_loss) * dt
    kelp += (kelp_growth(kelp) - grazing) * dt
```
>
> **Step size:** negative kelp is impossible. Rerun the baseline and the otter removal with a smaller `dt`, such as 0.1 and then 0.01, keeping the same total simulated time (so use more steps). Fixing the order alone does not guarantee a sensible result.

> [!question] Problem 4: "Cutting runoff did nothing"  
> Farm runoff into a pond was stopped a year ago. The amount of algae measured each summer has not changed. The bottom water still has no oxygen in summer. A report concludes, "Cutting runoff does not work."
>
> Is the conclusion supported, overstated or unverifiable? What evidence would you ask for?

> [!check]- Answer & Why  
> **Overstated.** One year with a flat algae stock does not show that the action can never work.
>
> - The mud may be releasing stored P, which keeps feeding algae.
> - Algae may be growing and being eaten at different rates while the stock stays flat.
> - Weather or another nutrient source may be hiding a change.
>
> Ask for N and P levels over several years, P release from the mud, algae growth and grazing rates, a check that runoff really stopped, and data from a similar pond.
>
> **[Inference]** Oxygen loss makes mud release a likely suspect, but it does not prove that it is happening here.

### Novel Transfer Challenge

> [!question] The seabird island  
> On a hypothetical island, introduced cats eat rats and seabirds. Introduced rats eat seabird eggs. The seabirds catch fish far out at sea, then nest on the island, where their droppings reach the soil and wash onto a nearby reef.
>
> A manager says, "Remove the cats. The birds will recover, and the island and reef will be healthier."
>
> 1. Trace both paths from cats to seabirds.
> 2. How could a change in bird numbers affect plants and reef algae?
> 3. Why might the island support more birds than its own producers could feed?
> 4. Judge the claim and propose a better plan.

> [!check]- Answer & Why  
> **1. Two opposing paths**
>
> - Direct: cats removed → less hunting of birds → birds ↑.
> - Indirect: cats removed → rats ↑ → more eggs eaten → birds ↓.
>
> The net result depends on how many birds, eggs and rats are actually eaten.
>
> **2. Nutrient path**
>
> Birds ↑ → more droppings → more N and P on land and reef → more growth, **if** those nutrients are limiting. More reef algae is not automatically healthier. It depends on how much grows and whether grazers eat it.
>
> **3. Food crosses the boundary**
>
> The birds get their energy from the sea, so island production does not set their food limit. Nesting space or predators may limit them instead.
>
> **4. Verdict: unverifiable as stated**
>
> The claim needs cat diet data, rat numbers, egg survival, and a definition of "healthier" for the island and reef.
>
> **[Inference]** A safer plan would be to control cats and rats together. Removing rats alone could push cats to eat more birds, at least for a while. Removing cats alone could release the rats.
>
> Monitor rats, egg survival, birds, soil and water nutrients, plants, reef algae and grazers, before and after. Compare with a similar island that has not been treated. Expect delays: seabird numbers may take years to recover, and the reef may respond later still.
