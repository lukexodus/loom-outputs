# Course Blueprint: Env 01 - Earth Systems, Climate & Ecology

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen climate projection, carbon-offset claim, land-use impact study, or ecological intervention, evaluate energy/mass budgets, tipping-point risks, and spatial-impact validity unaided.
- **Assumed Prerequisites:** Basic arithmetic, Rearranging a single equation, Basic computer use
- **Detected Pre-Training Gaps:** Stock-and-flow (ledger) reasoning from systems thinking, Rates, units, and unit cancellation, Large-number prefixes, ratios, and percent change, Energy, power, and power per unit area, Area units and map scale, Atoms, molecules, and conservation of mass, Time-series graphs and average rate of change (no calculus), Averages, spread, and frequency tallies (no formal statistics), Minimal programming: variables, update assignment, and loops

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: The Ledger Rule: What Changes a Stock"]
    ch00_it02["ch00.it02: Rates and Units That Cancel"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Gigatonnes Without Fear: Big Numbers, Ratios, and Percent"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Joules, Watts, and Watts per Square Metre"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Areas and Map Scale"]
    ch00_it02 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Atoms Don't Vanish"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: Reading Change: Time Series, Slope, and Trend"]
    ch00_it02 --> ch00_it07
    ch00_it08["ch00.it08: Typical and Unusual: Averages, Spread, and Tallies"]
    ch00_it03 --> ch00_it08
    ch00_it09["ch00.it09: Your First Simulation: A Stock Stepped Through Time"]
    ch00_it01 --> ch00_it09
    ch00_it02 --> ch00_it09
    ch01_it01["ch01.it01: The Planet's Bank Statement: Sunlight In, Heat Out"]
    ch00_it01 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Why Divide by Four: A Disk of Sunlight on a Sphere"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Albedo: Reflected Light Never Heats"]
    ch01_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch01_it04["ch01.it04: Warmer Things Glow Harder: How a Planet Finds Its Temperature"]
    ch01_it01 --> ch01_it04
    ch00_it07 --> ch01_it04
    ch00_it09 --> ch01_it04
    ch01_it05["ch01.it05: The Greenhouse Ledger: An Atmosphere That Absorbs and Re-emits"]
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch00_it06 --> ch01_it05
    ch01_it06["ch01.it06: Audit a Broken Energy Budget"]
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Why More CO2 Still Matters: Heat Escapes From Higher Up"]
    ch01_it05 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: Forcing: Sizing the Nudge"]
    ch02_it01 --> ch02_it02
    ch00_it03 --> ch02_it02
    ch02_it03["ch02.it03: Loops That Amplify and Loops That Damp"]
    ch01_it03 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Derive the Warming: Forcing ÷ Restoring Strength"]
    ch02_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: The Slow Ocean: Lag and Warming in the Pipeline"]
    ch02_it04 --> ch02_it05
    ch00_it09 --> ch02_it05
    ch02_it06["ch02.it06: Weather Is Not Climate: Noisy Days on a Moving Floor"]
    ch00_it07 --> ch02_it06
    ch00_it08 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Shifted Odds: Extremes and the Baseline You Measure From"]
    ch02_it06 --> ch02_it07
    ch00_it08 --> ch02_it07
    ch03_it01["ch03.it01: The Carbon Statement: What Went In, What Stayed"]
    ch00_it01 --> ch03_it01
    ch00_it03 --> ch03_it01
    ch00_it06 --> ch03_it01
    ch03_it02["ch03.it02: Tonnes of Carbon, Tonnes of CO2, Parts per Million"]
    ch03_it01 --> ch03_it02
    ch00_it03 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch03_it03["ch03.it03: Closing the Budget: Where the Emissions Went"]
    ch03_it02 --> ch03_it03
    ch00_it09 --> ch03_it03
    ch03_it04["ch03.it04: How Long Does It Last? Turnover vs. the Lingering Excess"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Cumulative Emissions and the Remaining Budget"]
    ch03_it04 --> ch03_it05
    ch02_it04 --> ch03_it05
    ch03_it06["ch03.it06: Net Zero Is Not a Frozen Concentration"]
    ch03_it05 --> ch03_it06
    ch02_it05 --> ch03_it06
    ch03_it07["ch03.it07: Methane and Friends: Comparing Unlike Pulses"]
    ch03_it04 --> ch03_it07
    ch02_it02 --> ch03_it07
    ch04_it01["ch04.it01: Two Worlds, One Forest: Additionality"]
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Avoided Is Not Removed"]
    ch04_it01 --> ch04_it02
    ch03_it06 --> ch04_it02
    ch04_it03["ch04.it03: Counting Carbon in Trees"]
    ch04_it01 --> ch04_it03
    ch03_it02 --> ch04_it03
    ch00_it05 --> ch04_it03
    ch00_it08 --> ch04_it03
    ch04_it04["ch04.it04: Permanence: Carbon That Can Come Back"]
    ch04_it03 --> ch04_it04
    ch03_it04 --> ch04_it04
    ch00_it09 --> ch04_it04
    ch04_it05["ch04.it05: Leakage: Widen the Boundary and Look Again"]
    ch04_it01 --> ch04_it05
    ch00_it05 --> ch04_it05
    ch04_it06["ch04.it06: When Planting Trees Warms"]
    ch01_it03 --> ch04_it06
    ch02_it02 --> ch04_it06
    ch04_it03 --> ch04_it06
    ch04_it07["ch04.it07: Unaided Offset Audit"]
    ch04_it02 --> ch04_it07
    ch04_it04 --> ch04_it07
    ch04_it05 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Otters, Urchins, Kelp: A Cascade and Its Reversal"]
    ch00_it01 --> ch05_it01
    ch02_it03 --> ch05_it01
    ch05_it02["ch05.it02: Naming the Levels: The Energy Pyramid"]
    ch05_it01 --> ch05_it02
    ch00_it03 --> ch05_it02
    ch00_it04 --> ch05_it02
    ch00_it06 --> ch05_it02
    ch05_it03["ch05.it03: Code a Cascade: Linked Populations"]
    ch05_it01 --> ch05_it03
    ch00_it09 --> ch05_it03
    ch05_it04["ch05.it04: Who Is in Control? Keystones, Top-Down, Bottom-Up"]
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Nothing Is Wasted: Decomposers and Limiting Nutrients"]
    ch05_it02 --> ch05_it05
    ch00_it06 --> ch05_it05
    ch05_it06["ch05.it06: Judging an Intervention: Reintroductions, Removals, Surprises"]
    ch05_it03 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch06_it01["ch06.it01: Dissect a Study That Claims 'No Impact'"]
    ch04_it01 --> ch06_it01
    ch02_it06 --> ch06_it01
    ch00_it08 --> ch06_it01
    ch06_it02["ch06.it02: Control Sites and the BACI Design"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Compared With What? Shifting Baselines"]
    ch06_it01 --> ch06_it03
    ch02_it07 --> ch06_it03
    ch06_it04["ch06.it04: Beyond the Fence Line: Boundaries and Cumulative Effects"]
    ch06_it02 --> ch06_it04
    ch04_it05 --> ch06_it04
    ch06_it05["ch06.it05: Same Area, Different Habitat: Fragmentation"]
    ch06_it04 --> ch06_it05
    ch00_it05 --> ch06_it05
    ch05_it04 --> ch06_it05
    ch06_it06["ch06.it06: How the Map Changes the Verdict: Resolution and Zones"]
    ch06_it04 --> ch06_it06
    ch00_it05 --> ch06_it06
    ch00_it08 --> ch06_it06
    ch06_it07["ch06.it07: The Watershed Ledger: Where the Rain Goes"]
    ch06_it04 --> ch06_it07
    ch05_it05 --> ch06_it07
    ch00_it01 --> ch06_it07
    ch06_it08["ch06.it08: Unaided Impact-Study Audit"]
    ch06_it02 --> ch06_it08
    ch06_it03 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: The Lake That Would Not Clear"]
    ch05_it05 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch07_it02["ch07.it02: Balls and Valleys: Resilience and Thresholds"]
    ch07_it01 --> ch07_it02
    ch01_it04 --> ch07_it02
    ch07_it03["ch07.it03: Code a Tipping Point, Then Try to Walk It Back"]
    ch07_it02 --> ch07_it03
    ch00_it09 --> ch07_it03
    ch07_it04["ch07.it04: Three Shapes of Recovery"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Naming Landscapes: Biomes and Their Climate Envelopes"]
    ch07_it04 --> ch07_it05
    ch06_it07 --> ch07_it05
    ch02_it06 --> ch07_it05
    ch07_it06["ch07.it06: Earth's Tipping Elements"]
    ch07_it05 --> ch07_it06
    ch02_it04 --> ch07_it06
    ch03_it04 --> ch07_it06
    ch07_it07["ch07.it07: Early Warnings and Their Limits"]
    ch07_it02 --> ch07_it07
    ch02_it06 --> ch07_it07
    ch00_it08 --> ch07_it07
    ch07_it08["ch07.it08: Rating Tipping Risk"]
    ch07_it06 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch08_it01["ch08.it01: A Projection Is Not a Forecast: Scenarios"]
    ch03_it05 --> ch08_it01
    ch02_it06 --> ch08_it01
    ch08_it02["ch08.it02: Inside a Climate Model: Grid Boxes and Ensembles"]
    ch08_it01 --> ch08_it02
    ch02_it04 --> ch08_it02
    ch00_it09 --> ch08_it02
    ch08_it03["ch08.it03: From Global to Local: Baselines and Regional Change"]
    ch08_it02 --> ch08_it03
    ch02_it07 --> ch08_it03
    ch06_it06 --> ch08_it03
    ch08_it04["ch08.it04: What the Curve May Leave Out"]
    ch08_it02 --> ch08_it04
    ch07_it08 --> ch08_it04
    ch08_it05["ch08.it05: Unaided Audit: A Climate Projection"]
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Unaided Audit: An Ecological Intervention"]
    ch05_it06 --> ch08_it06
    ch06_it02 --> ch08_it06
    ch07_it08 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Three-Lens Verdict on a Mixed Dossier"]
    ch04_it07 --> ch08_it07
    ch06_it08 --> ch08_it07
    ch08_it05 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Ledger Toolkit: Quantities, Balances, and a First Simulation *(Pre-Training)*

Every later audit is a ledger check, so learn to count, convert, graph, and simulate balances from nothing.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | The Ledger Rule: What Changes a Stock | `conceptual` | Stock, Inflow and outflow, Change in stock = inflows − outflows | Basic arithmetic | Reducing an inflow makes the stock fall, even while inflow still exceeds outflow; A steady stock means nothing is flowing | - |
| `ch00.it02` | Rates and Units That Cancel | `procedural` | Rate (amount per time), Unit cancellation, Amount = rate × time | ch00.it01, Rearranging a single equation | A rate and an amount are interchangeable | - |
| `ch00.it03` | Gigatonnes Without Fear: Big Numbers, Ratios, and Percent | `procedural` | Metric prefixes and powers of ten, Ratio, Percent change | ch00.it02 | A billion is only a little bigger than a million; A 50% cut followed by a 50% rise returns to the start | - |
| `ch00.it04` | Joules, Watts, and Watts per Square Metre | `conceptual` | Energy (joule), Power (watt = joule per second), Power per area (W/m²) | ch00.it02 | A watt is a stored amount of energy; Energy gets used up rather than moved or converted | - |
| `ch00.it05` | Areas and Map Scale | `procedural` | Area units (m², hectare, km²), Map scale, Area grows with the square of length | ch00.it02, ch00.it03 | Doubling the side of a square doubles its area | - |
| `ch00.it06` | Atoms Don't Vanish | `conceptual` | Atom, Molecule (CO2, CH4, H2O), Conservation of mass | ch00.it01 | Burning destroys matter; Trees build their wood mainly from soil | - |
| `ch00.it07` | Reading Change: Time Series, Slope, and Trend | `procedural` | Time-series graph, Slope as average rate of change, Trend | ch00.it02 | The highest point of a curve is where it is changing fastest | - |
| `ch00.it08` | Typical and Unusual: Averages, Spread, and Tallies | `procedural` | Average, Spread (range), Tally above a threshold | ch00.it03 | The average is the value to expect on any particular day | - |
| `ch00.it09` | Your First Simulation: A Stock Stepped Through Time | `procedural` | Variable, Update assignment, for loop over time steps | ch00.it01, ch00.it02, Basic computer use | stock = stock + inflow is a contradictory equation rather than an instruction to update | - |

## Chapter 1: Earth's Energy Balance Sheet

Treat the planet as a ledger of sunlight absorbed and heat emitted, and let the imbalance decide whether it warms or cools.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Planet's Bank Statement: Sunlight In, Heat Out | `conceptual` | Incoming sunlight, Outgoing infrared (heat) radiation, Energy imbalance | ch00.it01, ch00.it04 | Earth takes in sunlight but sends no energy back out; A hot afternoon shows the whole planet gained energy | - |
| `ch01.it02` | Why Divide by Four: A Disk of Sunlight on a Sphere | `mixed` | Sunlight-intercepting disk, Sphere area = four disks (shown geometrically), Global average input = beam ÷ 4 (derived) | ch01.it01, ch00.it05 | Every square metre of Earth receives the full solar beam all the time | `annotated_object`: A parallel sunbeam striking Earth: the flat disk of light the planet intercepts, beside the full curved surface (day and night sides) that shares it and is four times larger. |
| `ch01.it03` | Albedo: Reflected Light Never Heats | `procedural` | Albedo, Absorbed = incoming × (1 − albedo) (derived), Ice, ocean, land, and cloud contrasts | ch01.it02, ch00.it03 | Only the ground reflects sunlight, so clouds do not count | - |
| `ch01.it04` | Warmer Things Glow Harder: How a Planet Finds Its Temperature | `conceptual` | Emission rises with temperature (pattern built from measured data), Self-restoring response, Equilibrium temperature | ch01.it01, ch00.it07, ch00.it09 | Any imbalance keeps the planet warming forever; At equilibrium, energy stops flowing | `metaphor_illustration`: A bucket under a steady tap with holes in its side: deeper water leaks faster until outflow matches inflow, with water level standing for temperature and the leak for emitted heat. |
| `ch01.it05` | The Greenhouse Ledger: An Atmosphere That Absorbs and Re-emits | `conceptual` | Infrared-absorbing gases, Downward (back) radiation, Greenhouse effect | ch01.it03, ch01.it04, ch00.it06 | Greenhouse gases trap heat so that none escapes; The ozone hole is the main cause of global warming | - |
| `ch01.it06` | Audit a Broken Energy Budget | `procedural` | Accounting boundary (space vs. surface), Closure check, Double-counted flux | ch01.it05 | Back radiation is new energy added to the planet's total | - |

## Chapter 2: Forcing, Feedbacks, Lags, and Why Weather Is Not Climate

Nudge the energy ledger, trace the loops that amplify and the ocean that delays the response, and separate noisy days from a shifting long-run state.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Why More CO2 Still Matters: Heat Escapes From Higher Up | `conceptual` | Air cools with altitude, Effective emission height, Reduced heat escape | ch01.it05, ch00.it07 | CO2's effect is already saturated, so adding more changes nothing | `annotated_object`: A tall slice of atmosphere, warm at the ground and cold aloft, with the level where infrared finally escapes shown higher and colder under more CO2. |
| `ch02.it02` | Forcing: Sizing the Nudge | `conceptual` | Radiative forcing, Equal extra forcing per CO2 doubling (read from a table), Forcing vs. temperature response | ch02.it01, ch00.it03 | Doubling CO2 doubles the greenhouse effect; Forcing and warming are the same thing | - |
| `ch02.it03` | Loops That Amplify and Loops That Damp | `conceptual` | Reinforcing feedback, Balancing feedback, Water-vapour and ice–albedo loops | ch01.it03, ch01.it04, ch02.it02 | 'Positive' feedback means a good outcome; Any reinforcing loop causes runaway warming | - |
| `ch02.it04` | Derive the Warming: Forcing ÷ Restoring Strength | `procedural` | Restoring strength (extra heat lost per °C), Equilibrium warming = forcing ÷ restoring strength (derived), Climate sensitivity as a range | ch02.it02, ch02.it03, Rearranging a single equation | Climate sensitivity is one exactly known number | - |
| `ch02.it05` | The Slow Ocean: Lag and Warming in the Pipeline | `mixed` | Heat capacity, Thermal lag, Transient vs. equilibrium warming | ch02.it04, ch00.it09 | Temperature responds instantly and fully to a change in forcing | - |
| `ch02.it06` | Weather Is Not Climate: Noisy Days on a Moving Floor | `conceptual` | Weather, Climate as long-run statistics, Internal variability vs. forced trend | ch00.it07, ch00.it08, ch02.it05 | Weather is climate, so one record cold week disproves long-term warming; If weather cannot be forecast weeks ahead, climate cannot be projected decades ahead | `metaphor_illustration`: A walker heading steadily uphill while a leashed dog darts from side to side: the dog's zigzag is weather and the walker's path is climate. |
| `ch02.it07` | Shifted Odds: Extremes and the Baseline You Measure From | `procedural` | Change in threshold-exceedance frequency, Reference (baseline) period, Attribution as changed odds | ch02.it06, ch00.it08 | A 1 °C shift in the average barely changes how often extremes occur; A single event is either wholly caused by climate change or unrelated to it | - |

## Chapter 3: Carbon Balance Sheets

Follow carbon atoms between stores so that every change in the air equals what flowed in minus what flowed out.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Carbon Statement: What Went In, What Stayed | `conceptual` | Carbon stores (air, ocean, land, rock), Annual carbon fluxes, Fast-cycle vs. geological carbon | ch00.it01, ch00.it03, ch00.it06 | Human emissions are too small beside natural flows to matter | `scene`: A landscape cross-section showing where carbon physically sits (air, trees, soil, surface and deep ocean, fossil layers far underground), with deep carbon being brought up and released. |
| `ch03.it02` | Tonnes of Carbon, Tonnes of CO2, Parts per Million | `procedural` | CO2-to-carbon mass ratio 44/12 (derived from atomic masses), Concentration in ppm, ppm-to-gigatonne conversion (derived by counting molecules) | ch03.it01, ch00.it03, ch00.it06 | A tonne of carbon and a tonne of CO2 are the same thing; At a few hundred ppm, CO2 is too scarce to matter | - |
| `ch03.it03` | Closing the Budget: Where the Emissions Went | `procedural` | Sources and sinks, Airborne fraction, Budget closure and unexplained residual | ch03.it02, ch00.it09 | Natural sinks will always absorb the same share of whatever is emitted | - |
| `ch03.it04` | How Long Does It Last? Turnover vs. the Lingering Excess | `conceptual` | Residence time = stock ÷ outflow (derived), Adjustment time of an excess, Long tail of a CO2 pulse | ch03.it03 | CO2 lasts only a few years because its molecules are exchanged quickly | - |
| `ch03.it05` | Cumulative Emissions and the Remaining Budget | `procedural` | Cumulative emissions, Warming per cumulative tonne (read from data), Remaining carbon budget (derived) | ch03.it04, ch02.it04 | Holding annual emissions constant is enough to stop warming | - |
| `ch03.it06` | Net Zero Is Not a Frozen Concentration | `conceptual` | Net-zero CO2 emissions, Sink uptake counteracting thermal lag, Overshoot and drawdown | ch03.it05, ch02.it05 | Decades of substantial further warming are locked in even after net-zero CO2; Net zero means nothing is emitted at all | - |
| `ch03.it07` | Methane and Friends: Comparing Unlike Pulses | `mixed` | Short- vs. long-lived gases, Global warming potential (built by adding up yearly forcing), Time-horizon choice | ch03.it04, ch02.it02 | A tonne of CO2-equivalent behaves the same whichever gas it came from | - |

## Chapter 4: Auditing Carbon-Offset Claims

An offset is a claimed change to the carbon ledger compared with a world that never happened, so every link in that comparison must be tested.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Two Worlds, One Forest: Additionality | `conceptual` | Counterfactual baseline, Additionality, Net effect as the difference between worlds | ch03.it03 | Buying an offset automatically removes that much CO2 from the air | `comparison`: The same forest parcel decades later with and without the project, shown once where logging was truly imminent and once where it never was. |
| `ch04.it02` | Avoided Is Not Removed | `conceptual` | Emission avoidance, Carbon removal, What a net-zero claim requires | ch04.it01, ch03.it06 | Paying to keep a forest standing pulls your flight's CO2 back out of the air | - |
| `ch04.it03` | Counting Carbon in Trees | `procedural` | Carbon per hectare from sample plots, Growth over time, Promised vs. already-measured credits | ch04.it01, ch03.it02, ch00.it05, ch00.it08 | A newly planted sapling offsets its lifetime carbon immediately | - |
| `ch04.it04` | Permanence: Carbon That Can Come Back | `mixed` | Reversal risk (fire, pests, logging), Durability mismatch, Buffer reserve | ch04.it03, ch03.it04, ch00.it09 | Carbon stored in a tree is stored for good | - |
| `ch04.it05` | Leakage: Widen the Boundary and Look Again | `conceptual` | Project accounting boundary, Activity-shifting leakage, Double counting | ch04.it01, ch00.it05 | If the forest inside the project survived, total emissions fell by that amount | `annotated_object`: An aerial view of an intact protected block of forest with fresh clearings crowding just outside its edges along a road. |
| `ch04.it06` | When Planting Trees Warms | `mixed` | Albedo penalty of new forest, Evaporative cooling, Latitude and snow dependence | ch01.it03, ch02.it02, ch04.it03 | Planting trees anywhere always cools the climate | - |
| `ch04.it07` | Unaided Offset Audit | `procedural` | Risk-discounted net tonnage, Supported / overstated / unverifiable verdict, Evidence request | ch04.it02, ch04.it04, ch04.it05, ch04.it06 | A certified carbon offset guarantees one tonne of net removal | - |

## Chapter 5: Trophic Cascades and Ecological Interventions

Food-web links carry changes far beyond neighbouring species, so removing or restoring one can reverse the state of an ecosystem.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Otters, Urchins, Kelp: A Cascade and Its Reversal | `conceptual` | Predator–prey link, Indirect effect, Trophic cascade | ch00.it01, ch02.it03 | A species affects only what it eats and what eats it | `comparison`: The same coastal seabed side by side: dense kelp with sea otters and few urchins, versus an urchin barren with the otters gone. |
| `ch05.it02` | Naming the Levels: The Energy Pyramid | `mixed` | Trophic level, Transfer efficiency, Energy pyramid (built by repeated multiplication) | ch05.it01, ch00.it03, ch00.it04, ch00.it06 | Energy recycles through food webs the way matter does; Exactly 10% passes upward at every step | - |
| `ch05.it03` | Code a Cascade: Linked Populations | `procedural` | Coupled stocks, Delayed response, Overshoot and oscillation | ch05.it01, ch00.it09 | Populations glide smoothly to one fixed level after any disturbance | - |
| `ch05.it04` | Who Is in Control? Keystones, Top-Down, Bottom-Up | `conceptual` | Keystone species, Top-down control, Bottom-up control | ch05.it02 | The most abundant species is always the most influential | - |
| `ch05.it05` | Nothing Is Wasted: Decomposers and Limiting Nutrients | `conceptual` | Decomposers, Nutrient recycling, Limiting nutrient | ch05.it02, ch00.it06 | Adding nutrients always makes an ecosystem healthier | - |
| `ch05.it06` | Judging an Intervention: Reintroductions, Removals, Surprises | `mixed` | Second-order effects of interventions, Causal evidence vs. coincidence, Competing explanations | ch05.it03, ch05.it04 | Restoring a lost predator simply rewinds the ecosystem; A vivid cascade story is settled science | - |

## Chapter 6: Flawed Impact Studies and Spatial Validity

A land-use impact study is only as trustworthy as its comparison, baseline, boundary, and scale.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Dissect a Study That Claims 'No Impact' | `mixed` | Impact claim, Before–after confounding, Missing comparison site | ch04.it01, ch02.it06, ch00.it08 | Any change after construction was caused by it; No measured change proves there was no impact | - |
| `ch06.it02` | Control Sites and the BACI Design | `procedural` | Matched control site, Before–After–Control–Impact (BACI), Impact = change at site − change at control (derived) | ch06.it01 | Any nearby untouched area makes a valid control | - |
| `ch06.it03` | Compared With What? Shifting Baselines | `conceptual` | Shifting baseline, Historical reference condition, Natural range of variation | ch06.it01, ch02.it07 | The oldest data in a report represent the natural state | - |
| `ch06.it04` | Beyond the Fence Line: Boundaries and Cumulative Effects | `conceptual` | Study-area boundary, Off-site effects, Cumulative impact | ch06.it02, ch04.it05 | Impacts stop at the property line; Many individually small impacts stay small in total | `scene`: A bounded construction footprint whose effects reach past it (sediment plume downstream, road noise into woodland, a severed wildlife route) beside earlier developments in the same valley. |
| `ch06.it05` | Same Area, Different Habitat: Fragmentation | `conceptual` | Habitat fragmentation, Edge effect, Connectivity | ch06.it04, ch00.it05, ch05.it04 | Keeping the same total area keeps the same habitat value | `comparison`: Equal forest area shown as one compact block, as scattered slivers, and as patches joined by a corridor, with the disturbed edge zone visible. |
| `ch06.it06` | How the Map Changes the Verdict: Resolution and Zones | `procedural` | Spatial resolution, Aggregation-zone effect, Sampling coverage | ch06.it04, ch00.it05, ch00.it08 | A region-wide average will reveal local damage | - |
| `ch06.it07` | The Watershed Ledger: Where the Rain Goes | `procedural` | Watershed boundary, Rain = evapotranspiration + runoff + storage change (derived), Nutrient export | ch06.it04, ch05.it05, ch00.it01 | Worse downstream floods can only come from more rain, not from changed land cover | - |
| `ch06.it08` | Unaided Impact-Study Audit | `procedural` | Ranking validity threats, Conclusion–evidence match, Testing 'no net loss' mitigation claims | ch06.it02, ch06.it03, ch06.it05, ch06.it06, ch06.it07 | A long, data-rich report is therefore a valid one | - |

## Chapter 7: Tipping Points, Hysteresis, and Non-linear Recovery

Self-reinforcing loops can flip a system into a new state that does not reverse when the original stress is removed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Lake That Would Not Clear | `conceptual` | Alternative stable states, Self-maintaining feedback, Hysteresis | ch05.it05, ch02.it03 | Removing the stress returns an ecosystem along the same path it took to degrade | `comparison`: Two cross-sections of a shallow lake with the same nutrient input: clear water with rooted plants sheltering tiny algae grazers, versus green murk over bare sediment stirred by bottom-feeding fish. |
| `ch07.it02` | Balls and Valleys: Resilience and Thresholds | `conceptual` | Basin of attraction, Resilience, Tipping threshold | ch07.it01, ch01.it04 | A system that looks unchanged must be far from its threshold | `metaphor_illustration`: A ball in one of two valleys, shown in three successive landscapes as stress makes its valley shallower until it rolls into the other. |
| `ch07.it03` | Code a Tipping Point, Then Try to Walk It Back | `procedural` | Conditional rule (if), Forward and backward stress sweep, Hysteresis gap | ch07.it02, ch00.it09 | Easing the stress to just below the tipping value flips the system back | - |
| `ch07.it04` | Three Shapes of Recovery | `conceptual` | Proportional (near-linear) recovery, Hysteretic recovery, Irreversibility on human timescales | ch07.it03 | Given enough time, every ecosystem returns linearly to its prior equilibrium | - |
| `ch07.it05` | Naming Landscapes: Biomes and Their Climate Envelopes | `factual` | Biome, Temperature–rainfall envelope, Native open ecosystems (savanna, grassland, peatland) | ch07.it04, ch06.it07, ch02.it06 | Treeless land is degraded land waiting to be planted | - |
| `ch07.it06` | Earth's Tipping Elements | `factual` | Tipping element (ice sheets, ocean overturning, permafrost, rainforest, reefs), Warming threshold range, Response timescale | ch07.it05, ch02.it04, ch03.it04 | Crossing a threshold means collapse happens overnight; Thresholds are precisely known temperatures | - |
| `ch07.it07` | Early Warnings and Their Limits | `conceptual` | Slower recovery from small shocks, Rising variability, False alarms and missed tips | ch07.it02, ch02.it06, ch00.it08 | Every tipping point announces itself in time to act | - |
| `ch07.it08` | Rating Tipping Risk | `procedural` | Cascade between tipping systems, Likelihood–consequence rating, Reversibility weighting | ch07.it06, ch07.it07 | An uncertain or low likelihood means the risk can be ignored | - |

## Chapter 8: Reading Projections and Auditing Unseen Cases

Combine ledgers, loops, and spatial checks into defensible, conditional verdicts on material never seen before.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | A Projection Is Not a Forecast: Scenarios | `conceptual` | Emissions scenario, Conditional (if–then) projection, Scenario generation and plausibility | ch03.it05, ch02.it06 | The highest line on a scenario chart is what scientists predict will happen | - |
| `ch08.it02` | Inside a Climate Model: Grid Boxes and Ensembles | `conceptual` | Grid-cell energy and mass bookkeeping, Ensemble of runs, Scenario, model, and natural-variability spread | ch08.it01, ch02.it04, ch00.it09 | A wide range means scientists know nothing; A climate model just extends past trends forward | `annotated_object`: A globe divided into three-dimensional grid boxes, with one column pulled out to show air layers, ocean below, exchanges with neighbours, and a mountain or coastline smaller than the box. |
| `ch08.it03` | From Global to Local: Baselines and Regional Change | `procedural` | Matching reference periods, Regional vs. global warming, Downscaling limits | ch08.it02, ch02.it07, ch06.it06 | 2 °C of global warming means every place warms by 2 °C | - |
| `ch08.it04` | What the Curve May Leave Out | `conceptual` | Weakly modelled or missing processes, Averaging smooths out abrupt change, Low-likelihood, high-impact storyline | ch08.it02, ch07.it08 | If a process is missing from the models, it cannot happen; A smooth average curve means change will be smooth | - |
| `ch08.it05` | Unaided Audit: A Climate Projection | `procedural` | Back-of-envelope budget cross-check, Scenario–claim match, Calibrated uncertainty statement | ch08.it03, ch08.it04 | An expert-sounding number needs no independent sanity check | - |
| `ch08.it06` | Unaided Audit: An Ecological Intervention | `mixed` | Written prediction before acting, Monitoring against controls, Stop-or-revise trigger | ch05.it06, ch06.it02, ch07.it08 | One successful precedent guarantees the same outcome elsewhere | - |
| `ch08.it07` | Capstone: Three-Lens Verdict on a Mixed Dossier | `procedural` | Three-lens audit (budget, tipping, spatial), Cross-document contradiction check, Confidence-graded verdict | ch04.it07, ch06.it08, ch08.it05, ch08.it06 | A sound verdict must be a simple true or false | - |
