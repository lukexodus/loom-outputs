# Course Blueprint: Env 02 - Agriculture, Land & Food Systems

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen food-security crisis, agricultural subsidy, or sustainable-farming claim, evaluate soil/water/nitrogen physics, yield trade-offs, and commodity-market incentives unaided.
- **Assumed Prerequisites:** Arithmetic with whole numbers, decimals and fractions, Rearranging a single equation with one unknown, Basic computer use (typing, saving and opening a file), Everyday familiarity with food, farming and buying things
- **Detected Pre-Training Gaps:** Units, rates and unit cancellation, Percentage change, baselines and fair comparison, Area, water depth and volume, Food mass, food energy and protein, Stocks, flows and mass balance, Feedback, delay and bottlenecks, Supply networks and chokepoints, Writing variables, expressions and loops in code, Reading response curves and diminishing returns, Price, cost and margin

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Amounts per something: units and rates"]
    ch00_it02["ch00.it02: Compared with what? Percentages and fair comparisons"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Rain on a field: hectares, millimetres and cubic metres"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: What is in a harvest: tonnes, food energy and protein"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: The field as a bank account: stocks and flows"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Loops, delays and bottlenecks"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Who can reach what: supply networks"]
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: First script: name a quantity and compute with it"]
    ch00_it01 --> ch00_it08
    ch00_it09["ch00.it09: Stepping a stock through time in code"]
    ch00_it05 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Reading curves: when more input gives less extra"]
    ch00_it01 --> ch00_it10
    ch00_it02 --> ch00_it10
    ch00_it11["ch00.it11: Price, cost and margin: just enough market vocabulary"]
    ch00_it01 --> ch00_it11
    ch01_it01["ch01.it01: A 2008 puzzle: a record rice harvest, a tripled price"]
    ch00_it02 --> ch01_it01
    ch00_it11 --> ch01_it01
    ch01_it02["ch01.it02: Same extra harvest: more field, or more from each field"]
    ch00_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it03["ch01.it03: How much land feeds a town?"]
    ch00_it04 --> ch01_it03
    ch00_it09 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: The leak in the middle: crops fed to animals"]
    ch00_it04 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: What was there before the field"]
    ch00_it07 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it06["ch01.it06: Two scoreboards: per hectare or per tonne"]
    ch01_it03 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch01_it07["ch01.it07: Why real fields fall short: the yield gap"]
    ch00_it06 --> ch01_it07
    ch01_it02 --> ch01_it07
    ch02_it01["ch02.it01: Same rain, one crop wilts first"]
    ch00_it03 --> ch02_it01
    ch00_it05 --> ch02_it01
    ch02_it02["ch02.it02: Sand, loam and clay: what sets the size of the bucket"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Growth costs water: leaves and bare soil"]
    ch00_it06 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: The daily water ledger"]
    ch00_it09 --> ch02_it04
    ch02_it01 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: When the bucket runs low: timing and lost yield"]
    ch01_it07 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Flood or drip: where does each litre end up?"]
    ch02_it04 --> ch02_it06
    ch02_it07["ch02.it07: Pumping faster than rain refills"]
    ch00_it05 --> ch02_it07
    ch00_it11 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Pale leaves after good rain: finding the limit"]
    ch00_it06 --> ch03_it01
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: Where a crop's nitrogen comes from"]
    ch00_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Bread from air: fertilizer and its energy bill"]
    ch00_it11 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Each extra sack adds less"]
    ch00_it10 --> ch03_it04
    ch00_it11 --> ch03_it04
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: The field's nitrogen ledger"]
    ch00_it09 --> ch03_it05
    ch03_it02 --> ch03_it05
    ch03_it06["ch03.it06: Four exits: how nitrogen escapes a field"]
    ch02_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Cutting losses without cutting harvest"]
    ch03_it04 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: The Dust Bowl ledger: losing soil faster than it forms"]
    ch00_it05 --> ch04_it01
    ch02_it04 --> ch04_it01
    ch04_it02["ch04.it02: Organic matter: the soil's sponge and pantry"]
    ch02_it02 --> ch04_it02
    ch03_it02 --> ch04_it02
    ch04_it03["ch04.it03: To plough or not: tillage and what it trades"]
    ch03_it07 --> ch04_it03
    ch04_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Salt left behind: the irrigation trap"]
    ch02_it04 --> ch04_it04
    ch02_it06 --> ch04_it04
    ch02_it07 --> ch04_it04
    ch04_it05["ch04.it05: Quiet damage: compaction and acidity"]
    ch02_it02 --> ch04_it05
    ch03_it06 --> ch04_it05
    ch04_it06["ch04.it06: Mining or building: who has a reason to care for soil"]
    ch00_it11 --> ch04_it06
    ch04_it01 --> ch04_it06
    ch04_it02 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Anatomy of a green claim"]
    ch00_it02 --> ch05_it01
    ch01_it06 --> ch05_it01
    ch05_it02["ch05.it02: Drawing the box: from fertilizer plant to fork"]
    ch00_it09 --> ch05_it02
    ch03_it03 --> ch05_it02
    ch03_it06 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: The local tomato: when food miles matter and when they do not"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Switching off synthetic fertilizer: Sri Lanka, 2021"]
    ch00_it02 --> ch05_it04
    ch01_it06 --> ch05_it04
    ch03_it05 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: Sparing or sharing: two ways to arrange a landscape"]
    ch01_it05 --> ch05_it05
    ch01_it06 --> ch05_it05
    ch05_it06["ch05.it06: Can soil store it all? Testing carbon-farming promises"]
    ch04_it02 --> ch05_it06
    ch04_it03 --> ch05_it06
    ch05_it02 --> ch05_it06
    ch05_it07["ch05.it07: Claim audit: a verdict on an unseen farming claim"]
    ch05_it03 --> ch05_it07
    ch05_it04 --> ch05_it07
    ch05_it05 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: One harvest must last a year: grain stocks"]
    ch00_it02 --> ch06_it01
    ch00_it05 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch06_it02["ch06.it02: Why a small shortfall makes a big price jump"]
    ch00_it11 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Plant now, sell months later"]
    ch00_it06 --> ch06_it03
    ch00_it09 --> ch06_it03
    ch03_it04 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Back to 2008: how a rice panic builds"]
    ch00_it07 --> ch06_it04
    ch01_it01 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: 2010 and 2022: drought, war and costly fertilizer"]
    ch03_it03 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Food, feed or fuel: energy policy bids for grain"]
    ch01_it04 --> ch06_it06
    ch06_it02 --> ch06_it06
    ch06_it07["ch06.it07: Futures and the speculation argument"]
    ch06_it03 --> ch06_it07
    ch07_it01["ch07.it01: Free pumping power in Punjab, a sinking water table"]
    ch00_it11 --> ch07_it01
    ch02_it07 --> ch07_it01
    ch07_it02["ch07.it02: Cheap fertilizer in Malawi and on the North China Plain"]
    ch03_it04 --> ch07_it02
    ch03_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Price floors and butter mountains"]
    ch06_it01 --> ch07_it03
    ch06_it02 --> ch07_it03
    ch06_it03 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Guarding the border: quotas, tariffs and rice"]
    ch06_it04 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Paying without steering? Payments, insurance and green strings"]
    ch04_it06 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it06["ch07.it06: Who actually keeps the money?"]
    ch07_it02 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: Subsidy audit: an unfamiliar programme"]
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Food in the stalls, hunger in the villages: Bengal, 1943"]
    ch00_it07 --> ch08_it01
    ch06_it02 --> ch08_it01
    ch08_it02["ch08.it02: Four tests of food security"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: When prices spike, who goes hungry?"]
    ch00_it09 --> ch08_it03
    ch06_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Field to mouth: losses and last-mile chokepoints"]
    ch00_it07 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Responding: grain, cash or open borders"]
    ch07_it04 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Diagnosing a crisis you have not seen"]
    ch06_it05 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: one dossier, three judgments"]
    ch05_it07 --> ch08_it07
    ch07_it07 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Tools for Reading a Food System *(Pre-Training)*

Before judging any farming claim, the learner must count amounts, track what flows in and out, write a small script and compare fairly.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Amounts per something: units and rates | `procedural` | Unit, Rate (amount per something), Unit-cancellation check | Arithmetic with whole numbers, decimals and fractions | A number means something without its unit; Multiplying and dividing are interchangeable if the answer looks plausible | - |
| `ch00.it02` | Compared with what? Percentages and fair comparisons | `procedural` | Percentage change, Baseline, Other things changing at the same time | ch00.it01 | A 50% fall followed by a 50% rise returns to the start; If one thing followed another, the first caused it | - |
| `ch00.it03` | Rain on a field: hectares, millimetres and cubic metres | `procedural` | Hectare, Water depth in millimetres, Volume as depth times area | ch00.it01 | A rainfall figure in millimetres is a total volume regardless of field size | - |
| `ch00.it04` | What is in a harvest: tonnes, food energy and protein | `factual` | Tonne, Kilocalorie as food energy, Protein | ch00.it01 | Equal weights of different foods feed people equally | - |
| `ch00.it05` | The field as a bank account: stocks and flows | `conceptual` | Stock, Flow, Mass balance (change = in − out) | ch00.it01 | If the inflow is shrinking, the stock must be shrinking; A large stock can be drawn on indefinitely | - |
| `ch00.it06` | Loops, delays and bottlenecks | `conceptual` | Feedback loop, Delay, Bottleneck | ch00.it05 | Improving any step of a chain improves the output | - |
| `ch00.it07` | Who can reach what: supply networks | `conceptual` | Nodes and links, Chokepoint, Redundant route | ch00.it05 | If enough exists somewhere in a network, it reaches everyone | - |
| `ch00.it08` | First script: name a quantity and compute with it | `procedural` | Variable, Arithmetic expression, Running a script and printing output | ch00.it01, Basic computer use (typing, saving and opening a file) | '=' claims two things are equal rather than storing a value | - |
| `ch00.it09` | Stepping a stock through time in code | `procedural` | Loop, Update rule, List of inputs per time step | ch00.it05, ch00.it08 | Each pass of the loop recomputes from the starting value | - |
| `ch00.it10` | Reading curves: when more input gives less extra | `mixed` | Axes and data points, Extra output per extra input, Diminishing returns | ch00.it01, ch00.it02 | A rising curve means every step adds as much as the last | - |
| `ch00.it11` | Price, cost and margin: just enough market vocabulary | `mixed` | Price per unit, Revenue and cost, Margin | ch00.it01, Everyday familiarity with food, farming and buying things | A bigger harvest always means a bigger profit | - |

## Chapter 1: Land and Yield: Every Harvest Takes Up Ground

Food demand is met by yield times area, so how hard we farm also decides how much land we farm.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | A 2008 puzzle: a record rice harvest, a tripled price | `conceptual` | Price spike, Food grown versus food reaching buyers, Competing explanations | ch00.it02, ch00.it11 | Food gets expensive only when harvests fail | - |
| `ch01.it02` | Same extra harvest: more field, or more from each field | `mixed` | Yield, Production = yield × area, Expansion versus intensification | ch00.it01, ch00.it03 | Growing more food always means farming more land | `comparison`: Two landscapes with the same total harvest: compact high-yield fields beside standing forest, and sprawling low-yield fields where the forest used to be |
| `ch01.it03` | How much land feeds a town? | `procedural` | Food demand from population, Land requirement (demand ÷ yield), Sensitivity to yield | ch00.it04, ch00.it09, ch01.it02, Rearranging a single equation with one unknown | Halving yield raises land need only a little | - |
| `ch01.it04` | The leak in the middle: crops fed to animals | `mixed` | Feed conversion loss, Food, feed and fuel uses of a crop, Cropland versus grazing-only land | ch00.it04, ch01.it03 | A calorie of meat costs the same land as a calorie of grain; All livestock take food away from people | - |
| `ch01.it05` | What was there before the field | `conceptual` | Land-use change, Habitat and stored carbon given up, Displaced production (leakage) | ch00.it07, ch01.it02 | Producing less here cuts total impact by the same amount; Unfarmed land costs nothing to convert | - |
| `ch01.it06` | Two scoreboards: per hectare or per tonne | `mixed` | Impact per hectare, Impact per tonne, Total footprint for a fixed demand | ch01.it03, ch01.it05 | Lower-input farming automatically lowers the total ecological footprint; Higher yield always means a smaller footprint | - |
| `ch01.it07` | Why real fields fall short: the yield gap | `conceptual` | Potential yield, Actual yield, Yield gap | ch00.it06, ch01.it02 | Any farm can reach record yields by adding more inputs | - |

## Chapter 2: Water: The Field as a Leaky Bucket

A crop grows only while its root-zone store can meet what the air pulls out, so yield follows the soil-water ledger.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Same rain, one crop wilts first | `conceptual` | Field capacity, Wilting point, Plant-available water | ch00.it03, ch00.it05 | All the water in moist soil is available to roots; Rain on an already full soil is saved for later | `annotated_object`: Cutaway of a root zone as a layered store: water that drains away, water roots can take, and water held too tightly to use |
| `ch02.it02` | Sand, loam and clay: what sets the size of the bucket | `conceptual` | Soil texture, Pore size, Water-holding capacity | ch02.it01 | Clay holds the most water, so it always gives crops the most | - |
| `ch02.it03` | Growth costs water: leaves and bare soil | `conceptual` | Transpiration through leaf pores, Soil evaporation, Crop water use (the two combined) | ch00.it06, ch02.it01 | Plants keep most of the water they take up | - |
| `ch02.it04` | The daily water ledger | `procedural` | Root-zone water balance, Runoff, Deep drainage | ch00.it09, ch02.it01, ch02.it03 | All rain that lands on a field is used by the crop | - |
| `ch02.it05` | When the bucket runs low: timing and lost yield | `mixed` | Water stress, Sensitive growth stage, Harvest per unit of water | ch01.it07, ch02.it04 | Only a season's total rainfall matters | - |
| `ch02.it06` | Flood or drip: where does each litre end up? | `mixed` | Water withdrawn versus water consumed, Irrigation efficiency, Return flow | ch02.it04 | More efficient irrigation always leaves more water for everyone else | `comparison`: Flood-irrigated and drip-irrigated field cross-sections showing where water goes: into the crop, into the air, or seeping back for downstream users |
| `ch02.it07` | Pumping faster than rain refills | `conceptual` | Aquifer and water table, Recharge versus pumping, Pumping cost rising with depth | ch00.it05, ch00.it11, ch02.it06 | Groundwater refills every rainy season | - |

## Chapter 3: Nitrogen: The Shortest Stave

Yield is capped by the scarcest requirement, and nitrogen is often it: costly to make and easy to lose.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Pale leaves after good rain: finding the limit | `conceptual` | Limiting factor, Nutrient deficiency (nitrogen, phosphorus, potassium), Shifting bottleneck | ch00.it06, ch02.it05 | Adding more of any input raises yield | `metaphor_illustration`: A barrel with staves of unequal height labelled water, nitrogen, phosphorus and potassium, holding water only up to the shortest stave |
| `ch03.it02` | Where a crop's nitrogen comes from | `mixed` | Nitrogen as a building block of protein, Release from decaying organic matter (mineralisation), Fixation by bacteria on legume roots | ch00.it04, ch03.it01 | Crops take nitrogen gas straight from the air | - |
| `ch03.it03` | Bread from air: fertilizer and its energy bill | `mixed` | Synthetic ammonia (Haber-Bosch), Fossil fuel as feedstock and heat, Energy-to-fertilizer price link | ch00.it11, ch03.it02 | Nitrogen fertilizer is mined from the ground | - |
| `ch03.it04` | Each extra sack adds less | `procedural` | Yield response curve, Value of extra harvest versus cost of extra input, Most profitable rate | ch00.it10, ch00.it11, ch03.it01 | The best fertilizer rate is the one giving the highest yield | - |
| `ch03.it05` | The field's nitrogen ledger | `procedural` | Nitrogen budget, Nitrogen use efficiency (out ÷ in), Surplus versus soil mining | ch00.it09, ch03.it02 | The highest nitrogen use efficiency marks the healthiest field; Unused nitrogen simply waits in the soil for next season | - |
| `ch03.it06` | Four exits: how nitrogen escapes a field | `conceptual` | Leaching to groundwater, Ammonia loss to air, Gas loss from waterlogged soil, including nitrous oxide (denitrification), Runoff into streams | ch02.it04, ch03.it05 | Manure and other organic nitrogen cannot pollute | `annotated_object`: Field cross-section after heavy rain showing nitrogen leaving down toward a well, up into the air, out of a waterlogged patch, and off a slope into a stream |
| `ch03.it07` | Cutting losses without cutting harvest | `mixed` | Matching supply timing to crop demand, Placement and split doses, Rotation and cover crops | ch03.it04, ch03.it06 | Less nitrogen pollution always means less food | - |

## Chapter 4: Soil: The Slow Stock Under Every Harvest

Soil builds over centuries and can be spent in seasons, so every practice either draws it down or maintains it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Dust Bowl ledger: losing soil faster than it forms | `conceptual` | Soil formation rate, Erosion by water and wind, Ground cover and slope | ch00.it05, ch02.it04 | Lost topsoil grows back within a few seasons | - |
| `ch04.it02` | Organic matter: the soil's sponge and pantry | `conceptual` | Soil organic matter, Crumb structure and channels, Decomposers in soil | ch02.it02, ch03.it02 | Soil is inert grit that only holds roots up | - |
| `ch04.it03` | To plough or not: tillage and what it trades | `mixed` | Tillage, No-till with crop residue left on top, Trade-off among weeds, erosion and yield | ch03.it07, ch04.it01, ch04.it02 | No-till always raises yields | - |
| `ch04.it04` | Salt left behind: the irrigation trap | `mixed` | Salinisation, Waterlogging from a rising water table, Drainage and salt flushing | ch02.it04, ch02.it06, ch02.it07 | Irrigating with fresh water cannot make land salty | `annotated_object`: Soil cross-section across seasons: water table creeping up to the roots, water evaporating, salt crust left at the surface |
| `ch04.it05` | Quiet damage: compaction and acidity | `factual` | Compaction, Soil acidity (pH), Liming | ch02.it02, ch03.it06 | A falling yield on a fertilized field means it needs more fertilizer | - |
| `ch04.it06` | Mining or building: who has a reason to care for soil | `mixed` | Soil as a capital stock, Delayed payback on soil care, Farmer's time horizon and tenure security | ch00.it11, ch04.it01, ch04.it02, ch04.it05 | A good harvest this year shows the soil is healthy; Farmers who degrade soil simply do not understand it | - |

## Chapter 5: Farming Claims: Count the Whole System

A sustainability claim holds only if it survives its denominator, its boundary and the question of where lost production goes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Anatomy of a green claim | `conceptual` | Metric, Denominator (per hectare, per tonne, per meal), Comparison baseline (what happens otherwise) | ch00.it02, ch01.it06 | A label such as 'natural' or 'sustainable' tells you the impact | - |
| `ch05.it02` | Drawing the box: from fertilizer plant to fork | `procedural` | System boundary, Life-cycle stages, CO2-equivalent as a bookkeeping unit | ch00.it09, ch03.it03, ch03.it06, ch05.it01 | Packaging and transport are usually the largest part of a food's impact | - |
| `ch05.it03` | The local tomato: when food miles matter and when they do not | `mixed` | Emissions per tonne-kilometre by transport mode, Production-stage differences between places, Air-freight and heated-greenhouse cases | ch05.it02 | Local food always reduces emissions; Transport never matters | `comparison`: A fuel-heated greenhouse near town and a distant open-air field supplying the same tomatoes, with the energy spent at each step visible |
| `ch05.it04` | Switching off synthetic fertilizer: Sri Lanka, 2021 | `mixed` | Organic and low-input systems, Nitrogen supply limit, Transition shock versus long-run yield gap | ch00.it02, ch01.it06, ch03.it05, ch05.it01 | Lower-input farming automatically lowers the total ecological footprint; Low-input methods are therefore never worthwhile | - |
| `ch05.it05` | Sparing or sharing: two ways to arrange a landscape | `conceptual` | Land sparing, Land sharing, Rebound: higher yields inviting expansion | ch01.it05, ch01.it06 | Higher yields automatically save wild land | `comparison`: Aerial view of one region twice with equal harvest: intensive blocks beside a large intact reserve, versus wildlife-friendly fields spread over the whole area |
| `ch05.it06` | Can soil store it all? Testing carbon-farming promises | `conceptual` | Soil carbon storage, Saturation, Reversibility | ch04.it02, ch04.it03, ch05.it02 | Soil can keep absorbing farm emissions indefinitely | - |
| `ch05.it07` | Claim audit: a verdict on an unseen farming claim | `procedural` | Audit sequence (metric, boundary, yield, displacement), Missing evidence, Graded verdict | ch05.it03, ch05.it04, ch05.it05, ch05.it06 | A claim is either wholly true or wholly false | - |

## Chapter 6: Commodity Markets: Why Food Prices Jump

Eating cannot wait and harvests cannot be rushed, so thin stocks turn modest shocks into spikes that policy can amplify.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | One harvest must last a year: grain stocks | `mixed` | Carryover stock, Stocks-to-use ratio, Buffer against shocks | ch00.it02, ch00.it05, ch01.it02 | Each year's food comes only from that year's harvest | - |
| `ch06.it02` | Why a small shortfall makes a big price jump | `conceptual` | Buyers who cannot cut back much, Supply fixed until the next harvest, Price as rationing | ch00.it11, ch06.it01 | A 5% smaller harvest raises prices by about 5% | `metaphor_illustration`: Musical chairs played for sacks of grain: with spare chairs the walk stays calm, with one too few it turns into a scramble |
| `ch06.it03` | Plant now, sell months later | `procedural` | Planting decision under expected price, Production lag, Boom-and-bust swing | ch00.it06, ch00.it09, ch03.it04, ch06.it02 | Farmers can raise output as soon as prices rise | - |
| `ch06.it04` | Back to 2008: how a rice panic builds | `mixed` | Export restriction, Panic buying and hoarding, Import dependence on a thin world market | ch00.it07, ch01.it01, ch06.it02 | A price spike proves world production collapsed | - |
| `ch06.it05` | 2010 and 2022: drought, war and costly fertilizer | `mixed` | Harvest failure in a major exporter, Blocked shipping route, Input-price transmission to the next harvest | ch03.it03, ch06.it03, ch06.it04 | All food price spikes have the same cause | `comparison`: A drought-scorched wheat field beside a port where loaded grain ships cannot leave: food never grown versus food that cannot move |
| `ch06.it06` | Food, feed or fuel: energy policy bids for grain | `mixed` | Biofuel blending mandate, Demand that barely responds to price, Food-energy price link | ch01.it04, ch06.it02 | Biofuel crops use only spare land and surplus grain | - |
| `ch06.it07` | Futures and the speculation argument | `conceptual` | Futures contract, Hedging, Speculation | ch06.it03 | Speculators alone cause food price spikes | - |

## Chapter 7: Subsidies: Follow the Incentive to the Field

A subsidy changes a price or a risk someone faces, so follow that change to soil, water, nitrogen and whoever finally gains.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Free pumping power in Punjab, a sinking water table | `mixed` | Input subsidy, Cost of one more unit to the user, Incentive-to-physics chain | ch00.it11, ch02.it07 | A subsidy's effect ends at the farmer's income | `scene`: Pumps running over flooded rice paddies, with a cutaway showing the water table sinking below older, now-dry wells |
| `ch07.it02` | Cheap fertilizer in Malawi and on the North China Plain | `mixed` | Fertilizer subsidy, Starting point on the response curve, Over-application | ch03.it04, ch03.it06, ch07.it01 | A fertilizer subsidy is good or bad everywhere alike | `comparison`: Two maize fields given the same extra sack: a pale, starved crop that greens up, and a lush one whose excess washes into a stream |
| `ch07.it03` | Price floors and butter mountains | `mixed` | Guaranteed minimum price, Government purchase and storage, Surplus disposal | ch06.it01, ch06.it02, ch06.it03, ch07.it01 | Price support costs only the government budget | - |
| `ch07.it04` | Guarding the border: quotas, tariffs and rice | `mixed` | Import tariff, Import quota, Producer gain versus consumer cost | ch06.it04, ch07.it03 | Protecting farmers also makes food cheaper for poor households | - |
| `ch07.it05` | Paying without steering? Payments, insurance and green strings | `mixed` | Payment not tied to output (decoupled), Subsidized crop insurance, Conditional environmental payment | ch04.it06, ch07.it03 | Payments not tied to output cannot change farm decisions | - |
| `ch07.it06` | Who actually keeps the money? | `conceptual` | Incidence (who really gains), Absorption into land rents, Capture by input suppliers | ch07.it02, ch07.it04, ch07.it05 | Whoever receives a subsidy is the one who benefits | - |
| `ch07.it07` | Subsidy audit: an unfamiliar programme | `procedural` | Stated aim versus changed incentive, Physical footprint trace, Redesign and its trade-off | ch07.it06 | A well-intended subsidy delivers its intended outcome | - |

## Chapter 8: Food Security: From Food Existing to Food Eaten

Hunger turns on whether people can reliably get and use food, so check access, logistics and stability before blaming the harvest.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Food in the stalls, hunger in the villages: Bengal, 1943 | `conceptual` | Availability versus access, Entitlement: what a household can command, Wage-price squeeze | ch00.it07, ch06.it02 | Food shortages are primarily failures of production; Production never matters in a famine | `scene`: A stocked grain stall and a labourer's family whose day's wage now buys only a sliver of what it used to |
| `ch08.it02` | Four tests of food security | `factual` | Food security as four tests, Utilisation (diet quality and health), Stability over time | ch08.it01 | Enough calories per person nationally means everyone is food secure | - |
| `ch08.it03` | When prices spike, who goes hungry? | `procedural` | Food share of household spending, Net food buyer or seller, Coping strategies | ch00.it09, ch06.it04, ch08.it02 | High food prices help all farm households | - |
| `ch08.it04` | Field to mouth: losses and last-mile chokepoints | `mixed` | Post-harvest loss, Storage and cold chain, Last-mile chokepoint | ch00.it07, ch08.it02 | Food loss is mainly household waste everywhere | - |
| `ch08.it05` | Responding: grain, cash or open borders | `mixed` | In-kind food aid, Cash transfer, Public reserves and open trade | ch07.it04, ch08.it03, ch08.it04 | The right answer to any hunger crisis is to ship in food | - |
| `ch08.it06` | Diagnosing a crisis you have not seen | `procedural` | Diagnosis across production, price, access and logistics, Early warning signals, Disconfirming evidence | ch06.it05, ch08.it05 | The first visible shock is the root cause | - |
| `ch08.it07` | Capstone: one dossier, three judgments | `procedural` | Integrated verdict across physics, land and markets, Cross-effects between interventions, Stated uncertainty | ch05.it07, ch07.it07, ch08.it06 | Each intervention can be judged in isolation | - |
