## Chapter 6 Synthesis: See the Network: Concentration and Chokepoints

The chapter in one line: **map what you depend on, find what fails together, then ask what stops and for how long.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Map past tier 1:<br/>required items, sites, links, own sites"] --> B["Find each source's share<br/>of each item"]
    A --> C{"Shared deeper site?<br/>(diamond)"}
    A --> D{"Shared Ground, Passage<br/>or Permission?"}
    B --> E["Group shares that<br/>can fail together"]
    C -->|yes| E
    D -->|yes| E
    E --> F["Recompute HHI and<br/>effective sources"]

    A --> G["What stops if this<br/>site or link is lost?"]
    H["Substitutes, stock, time to qualify,<br/>lead time"] --> I["How long it stops"]
    G --> J["Criticality:<br/>what is lost in total"]
    I --> J

    J --> K["Expected disruption cost"]
    L["Likelihood,<br/>estimated separately"] --> K
    K --> M["Total cost of ownership"]

    F --> N["Choose what to fix first"]
    J --> N
    M --> N
    N -->|"the network changes"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you mix them up |
| --- | --- | --- | --- |
| **Supplier list** vs **network map** | Whom do we buy from? | What must work for goods to arrive? | You stop at tier 1 and miss sites, links and your own plants. |
| **Supplier count** vs **effective sources** | How many names are there? | How evenly is volume spread? | A 95/5 split gets treated like a 50/50 split. |
| **Diamond** vs **shared condition** | Do branches depend on the same deeper source? | Can separate sites be hit by the same ground, passage or permission problem? | You find no common supplier and wrongly assume independence. |
| **Passage** vs **Permission** | Can the goods physically get through? | Is the movement or sale allowed? | A new route is offered as the fix for a licence problem. |
| **Spend** vs **criticality** | How much money goes to this item? | What do we lose if it is missing? | A cheap, irreplaceable part gets ignored. |
| **HHI** vs **likelihood** | How concentrated are the sources? | How probable is the disrupting event? | An HHI of 0.50 is misread as a 50% chance of disruption. |
| **Time to qualify** vs **lead time** | How long until a replacement is approved? | How long from order to arrival? | The recovery time is badly understated. |
| **Risk transfer** vs **continuity** | Who pays for the loss? | Can we still get the goods? | Insurance is treated as if it were inventory. |
| **Unit price** vs **TCO** | What does one unit cost to buy? | What does owning this sourcing choice cost, including expected disruption? | A small saving buys a large exposure. |

### Interleaved Practice Set

> [!question] 1. The kettle that looks dual-sourced  
> A kettle maker buys thermostats from A (60%) and B (40%). Both A and B get all their metal discs from plant C. No substitute disc is approved. The company spends far more on cartons, which many firms can supply at once.
>
> What are the effective sources at tier 1 and after tracing upstream? Which deserves attention first, discs or cartons?

> [!check]- Answer & Why  
> **Tier 1:** HHI = 0.6² + 0.4² = 0.52, so effective sources = 1/0.52 ≈ **1.92**.
>
> **After tracing:** 100% depends on C, so HHI = 1 and effective sources = **1**.
>
> **Discs come first.** Losing C stops both thermostat suppliers, and no approved replacement exists. Higher carton spend does not make cartons more critical.

> [!question] 2. The rebalance that looks safer  
> A firm buys a resin from X (50%), Y (30%) and Z (20%). Y and Z are different companies whose plants sit on the same flood plain. A manager proposes a new split of X 30%, Y 30%, Z 40%, saying it is more balanced.
>
> Is the manager right?

> [!check]- Answer & Why
>
|  | By company name | Grouped by flood exposure |
| --- | --- | --- |
| Current HHI | 0.38 | 0.50 (X 50, Y+Z 50) |
| Current effective sources | 2.63 | 2.00 |
| Proposed HHI | 0.34 | 0.58 (X 30, Y+Z 70) |
| Proposed effective sources | 2.94 | 1.72 |
>
> **No, not for flood risk.** The company names look more balanced, but volume moves into the shared hazard. The grouping assumes one flood can stop both Y and Z, which should be checked site by site.

> [!question] 3. Is the backup worth it?  
> A valve costs little per year but has one source. Losing it stops the line, losing USD 100,000 of margin per week. A replacement takes 12 weeks to qualify, then 6 weeks of lead time. There is no stock.
>
> Qualifying a backup in advance costs USD 40,000 per year and would cut the stop to 6 weeks. The estimated chance of losing the main source is 5% per year. Does the backup lower expected TCO?

> [!check]- Answer & Why
>
|  | Without backup | With backup |
| --- | --- | --- |
| Stop length | 18 weeks | 6 weeks |
| Loss if it happens | USD 1,800,000 | USD 600,000 |
| Expected loss per year | USD 90,000 | USD 30,000 |
| Plus backup cost | 0 | USD 40,000 |
| Compared total | USD 90,000 | USD 70,000 |
>
> **Yes, by about USD 20,000 per year.** The break-even probability is 40,000 / 1,200,000 ≈ 3.3%.
>
> This assumes the backup is independent, has enough capacity and costs nothing beyond the USD 40,000. If both sources share an upstream site, the calculated benefit may disappear.

> [!question] 4. "We are insured, and we have two countries"  
> Two suppliers in different countries each provide half of a required part. Both ship through the same strait. The cargo is insured. If the strait closes, the detour delays every arrival by 14 days. You hold 10 days of stock.
>
> What problem remains?

> [!check]- Answer & Why  
> There is a supply gap of about **4 days** (14 − 10). The two countries share one **passage**, so for a closure they behave as one source group.
>
> Insurance may pay for some losses, depending on its terms, but it does not deliver parts. Options include more stock, a supplier on an independent route or a tested faster way to ship. Also check ship capacity, because longer voyages tie up ships for longer.

### Novel Transfer Challenge

> [!question] The city water utility  
> A water utility gets its disinfectant from three places:
>
> - North Co. supplies 45%.
> - South Co. supplies 35%.
> - The utility's own on-site generator makes 20% and is already at full capacity.
>
> North and South both repackage chemical from **one plant**. The generator needs special cells from one foreign maker, shipped under an export licence.
>
> A test reagent costs very little, comes from one supplier and is required before water can be released. Approving another takes 16 weeks, followed by 4 weeks of lead time. The utility holds 6 weeks of reagent.
>
> 1. How concentrated is disinfectant supply?
> 2. Does making it in-house solve the problem?
> 3. What would you do first, and what is still unknown?

> [!check]- Answer & Why  
> **1. Concentration**
>
> - By name: HHI = 0.45² + 0.35² + 0.20² = 0.365, or about **2.74** effective sources.
> - Tracing the shared plant: HHI = 0.80² + 0.20² = 0.68, or about **1.47** effective sources.
>
> If the plant stops, 80% of normal supply is exposed once downstream stock runs out. The generator cannot increase output to cover it.
>
> **2. In-house production**
>
> It helps with the 20% it can supply, but has its own **permission** dependency. A refused or suspended licence could stop it once usable spare cells run out. Owning the generator does not mean owning every input.
>
> **3. First actions**
>
> - **Reagent:** if supply is lost now and approval starts that day, the gap is 16 + 4 − 6 = **14 weeks** with no released water. Start qualifying a second source now, and add stock if shelf life allows.
> - **Disinfectant:** find or approve supply that does not depend on the shared plant, and check how long current stock lasts.
> - **Cells:** check spares, licence status and other approved makers.
>
> **Still unknown:** disinfectant stock, how long a plant outage would last, the cell maker's site and deeper sources, transport routes, whether a new reagent source shares anything with the old one, and the likelihood of each event. Keep these marked unknown until checked.
>
> **Why:** the reagent never becomes part of the disinfectant and barely registers in spend, yet its loss can stop every release.
