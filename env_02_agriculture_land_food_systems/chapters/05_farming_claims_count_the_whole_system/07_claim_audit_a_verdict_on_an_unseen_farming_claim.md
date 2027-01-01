## Claim audit: a verdict on an unseen farming claim

> **[Inference] Label for the whole unit:** The audit routine and its grading rules are a teaching method, and some explanations are reasoning rather than checked fact. All practice farms, towns, prices and numbers are **invented**. Real-world findings carry citations.

### Advance Organizer

**Goal:** Take a farming or food claim you have never seen, calculate with it, and give a verdict on each part. Also state the number that would change that verdict.

**Use this routine when** someone says that a farming method, subsidy or food policy *will cause* a result, such as less pollution, less water use, lower emissions or an end to a shortage.

**What you need first.** We need these because the audit reuses each one.

| Earlier idea | One-sentence refresher |
| --- | --- |
| Local tomato | Transport is only one part of a food's emissions, so growing conditions can outweigh distance. |
| Sri Lanka, 2021 | A ban on chemical fertilizer imports, announced in May and revoked in November, was followed by a sharply lower rice harvest. |
| Sparing or sharing | You can farm less land intensively and spare the rest, or farm more land gently and share it with wildlife. |
| Soil carbon | Soil can gain carbon, but the gain levels off and can be lost again. [spglobal](https://www.spglobal.com/energy/en/news-research/blog/agriculture/081022-sri-lanka-crisis-food-organic-farming)[fas.usda.gov](https://www.fas.usda.gov/data/sri-lanka-grain-and-feed-annual-2) |

> [!question] Entry Prediction  
> Farm method A grows 6 tonnes of wheat per hectare using 180 kg of nitrogen fertilizer. Method B grows 3.5 tonnes using 90 kg. A leaflet says: "B halves fertilizer, so switching to B halves the fertilizer behind our bread."
>
> The town needs 420 tonnes of wheat. Predict the total fertilizer under each method.

> [!check]- Answer & Why
>
> - A needs $420 \div 6 = 70$ hectares, using $70 \times 180 = 12{,}600$ kg.
> - B needs $420 \div 3.5 = 120$ hectares, using $120 \times 90 = 10{,}800$ kg.
>
> Total fertilizer falls by only about **14%**, and B needs **50 more hectares**.
>
> **Why the shortcut fails:** "half per hectare" ignores that each hectare now feeds fewer people. This is the two scoreboards again: per hectare and per tonne.

### Conceptual Why + Worked Example

#### The audit sequence

The **audit sequence** is four questions asked in a fixed order. Each one blocks a particular mistake.

| Step | Ask | Mistake it blocks |
| --- | --- | --- |
| 1. **Metric** | What is measured, per what, compared with what? | Swapping "per hectare" for "per tonne" |
| 2. **Boundary** | What is counted? Where does each kilogram or litre end up? | Leaving out a stage or an escape route |
| 3. **Yield** | How much food comes out, and how much land gives the *same* food? | Comparing unequal harvests |
| 4. **Displacement** | If output or costs change, what happens somewhere else? | Missing food grown elsewhere, or new land brought into use |

At steps 3 and 4, also ask about **incentives**: does the farmer or buyer have a reason to do what the claim assumes?

```mermaid
flowchart TD
    C["Split the claim into parts"] --> M["1. Metric: what, per what, against what"]
    M --> B["2. Boundary: what is counted"]
    B --> Y["3. Yield: same food, how much land"]
    Y --> D["4. Displacement: what changes elsewhere"]
    D --> Q{"Could a missing number reverse the answer?"}
    Q -->|Yes| U["Undetermined: name that number"]
    Q -->|No| R{"Which way does the evidence point?"}
    R -->|For the part| S["Supported: give the flip number"]
    R -->|Against or no backing| N["Unsupported: give the flip number"]
```

#### Two more tools

**Missing evidence** is a fact you need but were not given. Do not fill it with a guess. Name it, then work out which value of it would reverse your answer. Call that value the **flip number**.

A **graded verdict** gives each part of a claim its own grade:

- **Supported:** the evidence and your calculation back it.
- **Unsupported:** they do not back it, or they point the other way. This is not always proof that it is false.
- **Undetermined:** a missing fact could push the answer either way.

A claim is **not** simply wholly true or wholly false. One sentence can hold a sound part, a weak part and an open part.

#### Worked example: the low-input wheat leaflet

**Claim:** "Our method halves fertilizer. It halves nitrogen pollution. It is better for the environment."

Use methods A and B from above. Pretend each tonne of wheat carries away 20 kg of nitrogen. Assume fertilizer is the only nitrogen coming in, and the soil's nitrogen store stays the same.

**Step 1, metric.** "Pollution" is vague, so choose something you can calculate. **Nitrogen surplus** is nitrogen put in minus nitrogen harvested.  
*Why:* with an unchanged soil store, mass balance says the surplus must leave the field. It has the four exits you know: down to groundwater, into the air as ammonia, off as gas from waterlogged soil, or away in runoff.

**Step 2, boundary.** Count the fields growing the town's 420 tonnes. Fertilizer factory emissions are not given, so note them as missing.  
*Why:* you must say what you left out before anyone can trust what you counted.

**Step 3, yield.**

| Per hectare | A | B |
| --- | --- | --- |
| Nitrogen in | 180 kg | 90 kg |
| Nitrogen harvested | $6 \times 20 = 120$ kg | $3.5 \times 20 = 70$ kg |
| Surplus | 60 kg | 20 kg |

For 420 tonnes, A leaves $70 \times 60 = 4{,}200$ kg of surplus. B leaves $120 \times 20 = 2{,}400$ kg, which is about 43% less.  
*Why:* equal food makes the comparison fair.

**Step 4, displacement.** Suppose no extra local land exists. B's 70 hectares grow only 245 tonnes and leave 1,400 kg of surplus. The other 175 tonnes must come from elsewhere.

Let $s$ be the surplus per tonne there. The saving disappears when:

$$
1{,}400 + 175s = 4{,}200 \quad\Rightarrow\quad s = 16 \text{ kg per tonne}
$$

For the surplus to be *halved*, to 2,100 kg, $s$ would have to be only 4.  
*Why:* the pollution from replacement food still happens, even though it is outside the town.

**Incentive check.** Suppose wheat sells for $200 per tonne and nitrogen costs $1 per kg. Counting only those, A earns $1{,}200 - 180 =$ $1,020 per hectare and B earns $700 - 90 =$ $610. B would need about $317 per tonne to match A. The leaflet gives no reason to expect that price.

**Graded verdict**

| Part | Grade | Number that would change it |
| --- | --- | --- |
| Halves fertilizer *per hectare* | Supported | B using more than 90 kg |
| Halves surplus *for the same food* | Unsupported | Replacement wheat at 4 kg surplus per tonne or less |
| Cuts surplus at all for the same food | Undetermined if wheat comes from elsewhere | Break-even at 16 kg per tonne |
| "Better for the environment" | Undetermined | What the extra 50 hectares was before, plus the effects not yet counted |

**A real-world caution.** A review of European studies found organic farms generally had lower nitrogen losses per unit of field area, but higher losses per unit of product. In our invented case, B stayed lower per tonne on the same farm type. So calculate each case; lower input does not automatically mean a lower total footprint. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/22947228/)

### Faded Example

**Claim:** "Local tomatoes always have lower emissions. So subsidising our winter greenhouses will cut the city's food emissions."

CO2-equivalent (CO2e) is the single bookkeeping unit for warming gases.

| Invented data | Local heated greenhouse | Distant open field |
| --- | --- | --- |
| Growing, kg CO2e per kg of tomatoes | 2.0 | 0.4 |
| Truck distance | 40 km | 2,000 km |

The truck emits 0.1 kg CO2e per tonne-kilometre (one tonne carried one kilometre).

> [!question] Fill the missing steps  
> **Step 1, metric (done):** kg CO2e per kg of tomatoes delivered in winter, local against distant.
>
> **Step 2, boundary:** growing plus transport. Transport for 1 kg is $0.001 \text{ t} \times$ distance $\times 0.1$.
>
> - Local total = ______
> - Distant total = ______
>
> **Step 3, flip number:** local wins only if its growing emissions are below ______.
>
> **Step 4, displacement:** what must the subsidised tomatoes do for city emissions to change in the claimed way? ______
>
> **Verdict:** "always" is ______. "The winter subsidy cuts emissions" is ______.

> [!check]- Answer & Why
>
> - **Local:** $2.0 + 0.004 = 2.004$ kg.
> - **Distant:** $0.4 + 0.2 = 0.6$ kg.
> - **Flip number:** $0.6 - 0.004 =$ about **0.596 kg**. *Why:* this is the growing figure at which the two totals tie.
> - **Displacement:** the local tomatoes must *replace* distant ones, and have lower emissions than those they replace. If people simply eat more tomatoes, emissions are added.
> - **"Always": Unsupported.** One fair counterexample defeats "always".
> - **Winter subsidy: Unsupported.** Each replaced kilogram *adds* about 1.4 kg CO2e.
>
> Summer tomatoes from unheated local fields would be **undetermined**, because no data for them were given.

Across foods, transport averages about 6% of the carbon footprint. That average helps you know what to check, but it cannot settle a particular case such as air-freighted produce. [archive.ourworldindata.org](https://archive.ourworldindata.org/20261211-155537/food-transport-by-mode.html)

### Boundary Conditions & Failure Modes

| Where the routine can break | What to do |
| --- | --- |
| The claim has nothing measurable ("farming in harmony") | Grade it undetermined and state what measure is needed. |
| First-year results are treated as permanent | Separate the shock of switching from the long-run yield gap. |
| Other things changed at the same time | List competing explanations before naming a cause. |
| A yearly soil carbon gain is multiplied over many decades | Check for levelling off and reversal. |
| A flip number assumes everything else stays fixed | Say so. Extra fertilizer, for example, gives diminishing returns. |
| Two harms pull opposite ways (less runoff, more land) | Report both. Arithmetic alone cannot say which matters more. |
| A hidden assumption decides the answer | State it and test the other possibility, as in the first exit check. |

The audit grades **the evidence you have**. A new measurement can change a grade, and that is the routine working as intended.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Split the claim, run the four steps, grade each part and give a flip number.

> [!question] Exit 1: the drip subsidy  
> **Claim:** "Subsidised drip irrigation cuts water pumped per hectare by 30%, protects the aquifer (the underground water store), and gives more crop per drop."
>
| Per hectare, one season | Flood | Drip |
| --- | --- | --- |
| Pumped from the aquifer | 1,000 mm | 700 mm |
| Used by plants and soil evaporation | 600 mm | 650 mm |
| Drains back to the aquifer | 400 mm | 50 mm |
| Harvest | 5 t | 6 t |
>
> Farmers irrigate 100 hectares now and plan 130 with drip. Note: 1 mm of water on 1 hectare is 10 m³.

> [!check]- Answer & Why
>
| Measure | Flood, 100 ha | Drip, 130 ha |
| --- | --- | --- |
| Pumped | 1,000,000 m³ | 910,000 m³ |
| Consumed (does not return) | 600,000 m³ | 845,000 m³ |
| Harvest per 1,000 m³ consumed | 0.83 t | 0.92 t |
>
> - **30% less pumping per hectare: Supported.** Total pumping falls only 9%.
> - **Protects the aquifer: Unsupported.** Consumption rises about 41%, because drainage that returned to the aquifer is now much smaller and the area grows.
> - **More crop per drop: Supported**, about 11% more per unit consumed.
> - **Flip number:** drip consumes no more than before only if the area is at most $600{,}000 \div 6{,}500 =$ about **92 hectares**.
> - **Still missing:** recharge from rain and other sources. You need it to say whether the water table will actually fall.
>
> **Why:** flood versus drip turns on where each litre ends up. Cheaper pumping and bigger harvests also give farmers a reason to expand, which is rebound.
>
> **Test the assumption:** if drainage went into salty water that could never be reused, all pumped water would count as lost. Drip on 130 hectares would then save 9%, and the break-even area would be about 143 hectares. The aquifer grade would flip.

> [!question] Exit 2 (new kind of case): the price spike  
> **Claim:** "Rice prices in Kellan town jumped, so the harvest failed. A fertilizer subsidy will end the shortage."
>
> - The supplying district usually grows 50,000 t a year. This year it grew 49,000 t.
> - The town usually receives 1,000 t a month. Last month it received 400 t.
> - The main bridge washed out before last month. The only other road can carry 400 t a month.
> - The next harvest is five months away.

> [!check]- Answer & Why
>
> - **Metric:** food *grown* fell 2%. Food *arriving* in town fell 60%.
> - **Boundary:** the whole path from field to buyer, including the road.
> - **Yield:** a 2% fall is far too small on its own to account for the 60% fall.
> - **Displacement:** where is the rice that no longer reaches town? It is **missing evidence**: it could be waiting near farms, sold elsewhere or spoiling.
>
| Part | Grade | What would change it |
| --- | --- | --- |
| The harvest failed | Unsupported | A corrected count showing a very large fall, near the scale of the 60% |
| The bridge is limiting arrivals | Supported: arrivals equal the other road's capacity | That road being able to carry 1,000 t while arrivals stayed at 400 t |
| A subsidy will end the shortage now | Unsupported: it neither widens the road nor grows rice this month | Evidence that it could add food or transport capacity now |
| A subsidy will raise the next harvest | Undetermined | How much extra yield the extra fertilizer would give |
>
> **Why:** a price spike shows that something changed, not *what* changed. Shortages are not automatically production failures, and you should not assume they are always distribution failures either.

**This question has mattered in real history.** Amartya Sen argued that in the Bengal famine of 1943, food output was only slightly below the year before, and he stressed people's ability to obtain food. Others dispute the supply figures and argue there was a significant shortage of rice in 1943. [lrb](https://lrb.co.uk/v03/n21/vijay-joshi/enough-to-eat)[nybooks](https://www.nybooks.com/articles/2011/03/24/truth-about-bengal-famine/)

**You are ready to move on** if you can explain why each grade was given and change one number to reverse a grade. If Exit 1 was hard, revisit water consumed against water withdrawn. If Exit 2 was hard, revisit food grown against food reaching buyers.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "Uses less per hectare" | Recalculate for the same food. |
| "Local" | Compare growing and transport together. |
| "Saves water" | Separate pumped from consumed, then check the area. |
| "Cuts nitrogen" | Do in minus out, then follow the four exits. |
| "Prices jumped, so grow more" | Compare food grown with food arriving. |
| "Always" | Look for one fair counterexample. |

**Invariants**

- Same food before comparing totals.
- What goes in either stays, leaves in the harvest or escapes.
- Every part gets its own grade and its own flip number.

**Error traps**

- Grading the whole claim with one word.
- Guessing a missing number instead of naming it.
- Reading "unsupported" as "proven false".
- Stopping the count at the farm gate or the town border.

**Your learning arc:** you began by counting per hectare, moved to counting for the same food, then followed what moves elsewhere. Next comes the question of how one harvest has to last a year.
