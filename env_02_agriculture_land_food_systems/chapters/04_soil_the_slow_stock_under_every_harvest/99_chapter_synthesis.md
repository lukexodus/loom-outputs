## Chapter 4 Synthesis: Soil: The Slow Stock Under Every Harvest

The chapter's thread is that **a harvest is a flow, and soil is the slow stock that helps produce it.** The stock can run down while the flow still looks healthy.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    WHY["Time horizon, tenure, cash need, prices"] -->|shape| CHOICE["Farm management choices"]

    CHOICE --> TILL["Tillage or no-till with residue"]
    CHOICE --> ADD["Organic additions and removals"]
    CHOICE --> IRR["Irrigation and drainage"]
    CHOICE --> LOAD["Heavy loads on wet soil"]
    CHOICE --> NFERT["Long ammonium or urea use"]

    TILL -->|residue adds cover| COVER["Ground cover"]
    COVER -->|lowers| ERO["Water and wind erosion"]
    SLOPE["Slope, rain, wind, dry loose ground"] -->|drive| ERO

    ADD -->|change| SOM["Soil organic matter"]
    SOM -->|feeds| DEC["Decomposers"]
    DEC -->|glues and burrows| CRUMB["Crumbs and channels"]
    DEC -->|release nutrients| ACCESS["Root access to water and nutrients"]
    CRUMB -->|more water entry, less runoff| ERO

    ERO -->|removes topsoil| SOM
    ERO -->|beyond formation plus deposition| STOCK["Shrinking soil stock"]

    LOAD -->|squeezes pores| COMP["Compaction"]
    COMP -->|restricts| ACCESS
    COMP -->|reduces water entry| CRUMB

    NFERT -->|lowers pH| ACID["Acidity"]
    ACID -->|restricts| ACCESS
    LIME["Lime"] -->|raises pH| ACID

    IRR -->|adds water and salt| SALT["Salt in root zone"]
    IRR -->|surplus without enough exit| TABLE["Rising water table"]
    TABLE -->|moves salt upward| SALT
    TABLE -->|waterlogs roots| ACCESS
    SALT -->|restricts| ACCESS

    STOCK -->|less room for water and nutrients| HARVEST["Harvest"]
    ACCESS -->|supports| HARVEST
    MASK["Fertilizer and good weather"] -->|can hide decline| HARVEST

    HARVEST -->|income feeds back| WHY
    HARVEST -->|lower yield means more land| LAND["Land needed for same demand"]
```

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What to do | Failure mode |
| --- | --- | --- | --- |
| **Water erosion** vs **wind erosion** | Water follows slope and runoff. Wind strips dry, loose, open ground, even when flat. | Slow runoff for water. Keep cover for both. | Calling flat land safe. |
| **Soil loss** vs **organic matter decline** | Erosion carries soil away. Organic matter can also fall in place when losses exceed additions. | Check both cover and the balance of additions and removals. | Assuming that soil which stays put is unchanged. |
| **Salinisation** vs **waterlogging** | Salt limits growth in the first. Water-filled pores limit roots in the second. They can occur together. | Measure root-zone salt and water table depth. | Adding water when there is no adequate exit. |
| **Flushing** vs **drainage** | Flushing moves salt down. Drainage takes the salty water away. | Plan both, including where the water goes. | Moving the problem to someone downstream. |
| **Compaction** vs **acidity** | Compaction is squeezed pores, often patterned along wheel tracks. Acidity is chemical and shows on a pH test. | Dig or probe for compaction. Test pH for acidity. | Buying more fertilizer when roots cannot use what is there. |
| **Lime** vs **fertilizer** | Lime treats acid. Fertilizer supplies nutrients. | Use each for its own job, guided by tests. | Expecting one to replace the other. |
| **Better soil** vs **better income** vs **less total land** | These concern erosion, this season's money, and land needed for the same demand. | Answer each question separately. | Treating one benefit as proof of all three. |
| **Time horizon** vs **tenure security** | Horizon is how far ahead the farmer can wait. Security is how reliably they will still have access. | Ask about both, plus cash need. | Assuming a long lease guarantees soil care. |

### Interleaved Practice Set

> [!question] 1. The sloping rented field  
> A farmer rents 3 ha of sloping land for 2 more years. It loses about 1 mm of soil a year, forms at most 0.1 mm, and gains none by deposition. Harvests have been good.
>
> a) About how many tonnes does the stock shrink each year?  
> b) Why can harvests stay good?  
> c) What might persuade the farmer to protect the soil?

> [!check]- Answer & Why  
> **a)** The net loss is at least 1 − 0.1 = 0.9 mm a year. Then 0.9 × 13 t × 3 ha ≈ **35 t a year**.
>
> **b)** Fertilizer and good weather can hide a shrinking stock. A good harvest does not show which way the stock is moving.
>
> **c)** A longer and safer lease, shared costs with the owner, or a protective step that pays back within 2 years. Keeping residue on the slope is one option to test, but the farmer may need that residue for fodder or fuel, and it may affect weeds and yield.

> [!question] 2. White crust and poor strips  
> An irrigated field has a white crust at its low end, where an auger hole fills with water at 1 m. Elsewhere, crops are poor in straight strips matching tractor wheels. A neighbour says, "Give the whole field more water."
>
> What is likely going on, and what would you check first?

> [!check]- Answer & Why  
> There may be **two separate problems**.
>
> At the low end, the crust and shallow water point to salinisation with a high water table. Measure root-zone salt and water table depth, then look for a drainage exit. More water without enough drainage can raise the table further.
>
> The strips suggest compaction. Dig or probe inside and outside the wheel tracks. If confirmed, keep heavy loads off wet soil. Extra water will not reopen squeezed pores in any quick or reliable way.
>
> The lesson is to match each pattern to its cause before treating the field as one problem.

> [!question] 3. More urea, less maize  
> A farmer on a one-year lease has used urea for many years and removes the maize stalks for fodder. Yields are slipping. Soil pH has fallen from 6.0 to 5.0.
>
> What does the pH change mean? Would more urea fix the problem? Who might pay for a remedy?

> [!check]- Answer & Why  
> One pH step means the soil is **ten times more acid**. Acidity can limit root access to nutrients, so supplying more may not help, and continued urea use can add to the acidity.
>
> Lime treats the acid, with the amount based on a soil test. It does not replace the nutrients that crops remove.
>
> Removing stalks also reduces organic additions. This may weaken crumbs and the soil's nutrient store over time, although the fodder has real value to the farmer.
>
> If lime pays back within one season, the farmer has a reason to buy it. If much of the gain comes later, cost sharing or a longer lease could change the choice.

> [!question] 4. The no-till sales pitch  
> A seller says, "No-till stops erosion and raises yields everywhere." You farm 10 ha in a cool, wet place on heavy clay. Suppose a local trial shows yields 5% below your usual 3 t/ha.
>
> How much grain would you give up each year, and how would you judge the claim?

> [!check]- Answer & Why  
> The loss would be 10 × 3 × 0.05 = **1.5 t a year**.
>
> Both parts of the claim go too far. Residue cover usually reduces erosion but does not stop it completely. Yield depends on climate, crop, residue, rotation, weeds and years under no-till. Saved water helps yield only when water is limiting, which may not be the case here.
>
> Weigh the erosion benefit against lost grain, weed control costs and other savings. If total demand stays the same, the missing 1.5 t must be grown or supplied from elsewhere.

### Novel Transfer Challenge

> [!question] The solar lease  
> A company leases dry, windy farmland for 25 years to install solar panels, then will return it to the owner for cropping. The plan is to:
>
> - scrape the ground bare before building,
> - drive heavy trucks in whenever the schedule requires, including after rain,
> - wash panels often with slightly salty groundwater.
>
> Identify the soil risks. Then explain why a 25-year lease may not be enough to make the company care, and suggest what would.

> [!check]- Answer & Why  
> **Soil risks**
>
> - Bare, dry, loose ground invites wind erosion. Water running off panel edges may also cut into soil in heavy rain.
> - Trucks on wet soil can compact it.
> - Wash water can leave salt behind as it evaporates, especially along drip lines if rain is too little to flush it.
> - Removing plants and topsoil reduces organic matter and its future additions, weakening crumbs.
>
> **Incentives**
>
> The company has long and perhaps secure access, but it earns from electricity, not crop yield. The owner receives the damaged or improved soil much later. A long lease helps only when the party making the choice also expects to gain from soil care.
>
> **What could change the choice**
>
> - A contract with soil measurements at the start, during the lease and at handback.
> - Money set aside for restoration if agreed conditions are not met.
> - Requirements to keep plant cover, limit traffic on wet ground and test wash water and root-zone salt.
>
> Plant cover may need management so it does not shade the panels, and restrictions on wet-day traffic may delay construction. Those costs should be negotiated before the lease is signed.
