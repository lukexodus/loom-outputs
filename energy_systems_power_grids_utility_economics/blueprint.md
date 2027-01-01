# Course Blueprint: Energy Systems, Power Grids & Utility Economics

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen power-generation proposal, blackout post-mortem, storage claim, or utility tariff case, evaluate energy density, conversion losses, grid stability, and rate-basing incentives unaided.
- **Assumed Prerequisites:** Addition, subtraction, multiplication and division with a calculator, Rearranging a single equation to solve for one unknown, Reading plain English and simple tables, Everyday experience of switching household appliances on and off
- **Detected Pre-Training Gaps:** Units and metric prefixes from kilo to tera, and converting between them, Power as a rate versus energy as an amount, Percentages, chained multiplication and weighted averages, Reading time-series graphs and finding energy from summed hourly rectangles, without calculus, Stocks, flows, feedback loops and delays, Nodes, links, shared signals and partial failure in networked systems, Fixed, variable, marginal and opportunity cost, and incentives, Interest, present value and level annual payments, Writing short programs with variables, lists, loops and conditions

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Economics | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Reading Quantities: What '500 MW' and '900 kWh' Say"]
    ch00_it02["ch00.it02: Power and Energy: The Rate and the Amount"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Percentages, Loss Chains and Weighted Averages"]
    ch00_it04["ch00.it04: Load Graphs: Energy Is the Area Under Power"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Stocks, Flows and Feedback: The Bathtub Model"]
    ch00_it06["ch00.it06: Networks of Independent Parts"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Costs, Choices and Incentives"]
    ch00_it08["ch00.it08: Money Across Time: Interest and Level Payments"]
    ch00_it03 --> ch00_it08
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Write a Calculation as a Program"]
    ch00_it01 --> ch00_it09
    ch00_it02 --> ch00_it09
    ch00_it10["ch00.it10: Step Through a Day: Lists, Loops and Conditions"]
    ch00_it04 --> ch00_it10
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: From Power Plant to Wall Socket"]
    ch00_it02 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: A Blackout Timeline: 14 August 2003"]
    ch00_it05 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: A Duck-Curve Chart: Solar Switched Off at Noon"]
    ch00_it04 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: A Rate-Case Filing: What the Utility Asks For"]
    ch00_it07 --> ch01_it04
    ch01_it01 --> ch01_it04
    ch01_it05["ch01.it05: Who Does What: Generator, Operator, Utility, Regulator"]
    ch01_it02 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Turning Something Into Electricity"]
    ch00_it02 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch02_it02["ch02.it02: Energy Density: A Fuel Pellet Against a Tonne of Coal"]
    ch00_it01 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Nameplate Megawatts and Capacity Factor"]
    ch00_it03 --> ch02_it03
    ch00_it04 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Land Footprint: Watts per Square Meter"]
    ch02_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Follow the Cooling Tower: Where Fuel Heat Goes"]
    ch00_it03 --> ch02_it05
    ch02_it01 --> ch02_it05
    ch02_it06["ch02.it06: Derive the Carnot Ceiling and Read a Heat Rate"]
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: The Loss Chain: Fuel to Light Bulb"]
    ch00_it03 --> ch02_it07
    ch00_it10 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch02_it08["ch02.it08: Unaided: Physical Audit of a Generation Proposal"]
    ch00_it10 --> ch02_it08
    ch02_it04 --> ch02_it08
    ch02_it07 --> ch02_it08
    ch03_it01["ch03.it01: No Warehouse: Supply Meets Demand Instantly"]
    ch00_it05 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch03_it02["ch03.it02: Frequency: The Grid's Shared Speedometer"]
    ch00_it06 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Inertia: Spinning Mass Buys Seconds"]
    ch02_it01 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Droop: Cooperation Without a Conductor"]
    ch00_it05 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Reserves in Layers: Seconds, Minutes, Hours"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: The Last Defense: Load Shedding and Generator Trips"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Code a Second-by-Second Frequency Model"]
    ch00_it10 --> ch03_it07
    ch03_it03 --> ch03_it07
    ch03_it04 --> ch03_it07
    ch04_it01["ch04.it01: Why Transmission Uses High Voltage"]
    ch00_it03 --> ch04_it01
    ch01_it01 --> ch04_it01
    ch02_it07 --> ch04_it01
    ch04_it02["ch04.it02: Power Takes Every Path"]
    ch00_it06 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Congestion: Cheap Power That Cannot Arrive"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Voltage: The Other Way a Grid Goes Unstable"]
    ch03_it02 --> ch04_it04
    ch04_it01 --> ch04_it04
    ch04_it05["ch04.it05: N−1: Surviving the Loss of Any One Part"]
    ch03_it05 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it06["ch04.it06: Cascades: One Trip Becomes a Regional Blackout"]
    ch00_it05 --> ch04_it06
    ch01_it02 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch04_it07["ch04.it07: Split, Survive, Restart: Islands and Black Start"]
    ch03_it06 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch04_it08["ch04.it08: Unaided: Write a Blackout Post-Mortem"]
    ch04_it03 --> ch04_it08
    ch04_it07 --> ch04_it08
    ch05_it01["ch05.it01: Sun and Wind: Variable and Uncertain"]
    ch01_it03 --> ch05_it01
    ch02_it03 --> ch05_it01
    ch05_it02["ch05.it02: Code the Duck: Net Load and Ramps"]
    ch00_it10 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Curtailment: Why Zero-Fuel Energy Is Discarded"]
    ch04_it03 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: You Cannot Tank Electricity: Storage Is Conversion"]
    ch02_it07 --> ch05_it04
    ch03_it01 --> ch05_it04
    ch05_it05["ch05.it05: Megawatts Versus Megawatt-Hours of Storage"]
    ch00_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Code a State-of-Charge Bookkeeper"]
    ch00_it05 --> ch05_it06
    ch05_it02 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: From Seconds to Seasons: Which Storage Fits"]
    ch00_it08 --> ch05_it07
    ch02_it02 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch05_it08["ch05.it08: Unaided: Test a Storage Claim"]
    ch05_it03 --> ch05_it08
    ch05_it07 --> ch05_it08
    ch06_it01["ch06.it01: Anatomy of a Plant's Budget"]
    ch00_it07 --> ch06_it01
    ch02_it03 --> ch06_it01
    ch06_it02["ch06.it02: Derive and Code LCOE"]
    ch00_it08 --> ch06_it02
    ch00_it10 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Merit Order: Which Plant Runs First"]
    ch00_it07 --> ch06_it03
    ch01_it05 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Prices by Hour and Place"]
    ch04_it03 --> ch06_it04
    ch05_it03 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Same LCOE, Different Worth"]
    ch05_it02 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: When Storage Pays: The Round-Trip Spread Test"]
    ch05_it06 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch06_it07["ch06.it07: System Costs: Backup, Balancing, Wires and Spill"]
    ch03_it05 --> ch06_it07
    ch05_it07 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch06_it08["ch06.it08: Paying for Availability"]
    ch06_it03 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it09["ch06.it09: Unaided: Value a Proposal as a System Would"]
    ch02_it08 --> ch06_it09
    ch06_it07 --> ch06_it09
    ch06_it08 --> ch06_it09
    ch07_it01["ch07.it01: Why One Set of Wires"]
    ch00_it07 --> ch07_it01
    ch01_it04 --> ch07_it01
    ch07_it02["ch07.it02: Inside the Filing: What Enters Rate Base"]
    ch00_it05 --> ch07_it02
    ch00_it08 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Allowed Return"]
    ch00_it03 --> ch07_it03
    ch00_it07 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Build the Revenue Requirement"]
    ch00_it10 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: The Rate Case as a Contest"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Capital Bias: When Building Beats Saving"]
    ch04_it03 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: Between Rate Cases: Lag and the Sales Incentive"]
    ch07_it04 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it08["ch07.it08: Changing What Gets Rewarded"]
    ch07_it06 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch07_it09["ch07.it09: Unaided: Read a Filing for Its Incentives"]
    ch07_it08 --> ch07_it09
    ch08_it01["ch08.it01: From Revenue Requirement to a Bill"]
    ch00_it03 --> ch08_it01
    ch07_it04 --> ch08_it01
    ch08_it02["ch08.it02: Peaks and Price Signals"]
    ch05_it02 --> ch08_it02
    ch06_it04 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Rooftop Solar, Net Metering and the Cost Shift"]
    ch00_it05 --> ch08_it03
    ch06_it05 --> ch08_it03
    ch07_it07 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Unaided: An Unseen Generation Proposal"]
    ch03_it05 --> ch08_it04
    ch06_it09 --> ch08_it04
    ch08_it05["ch08.it05: Unaided: An Unseen Blackout Post-Mortem"]
    ch03_it07 --> ch08_it05
    ch04_it08 --> ch08_it05
    ch08_it06["ch08.it06: Unaided: An Unseen Storage Claim"]
    ch05_it08 --> ch08_it06
    ch06_it06 --> ch08_it06
    ch08_it07["ch08.it07: Unaided: An Unseen Tariff Case"]
    ch07_it09 --> ch08_it07
    ch08_it03 --> ch08_it07
    ch08_it08["ch08.it08: Unaided: A Mixed Dossier With No Labels"]
    ch08_it04 --> ch08_it08
    ch08_it05 --> ch08_it08
    ch08_it06 --> ch08_it08
    ch08_it07 --> ch08_it08
```

## Chapter 0: Tools for Reading a Power System *(Pre-Training)*

Build the quantity, graph, system, money and coding tools that every later case depends on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Reading Quantities: What '500 MW' and '900 kWh' Say | `mixed` | Unit attached to a quantity, Metric prefixes kilo to tera, Conversion by canceling units | Addition, subtraction, multiplication and division with a calculator, Reading plain English and simple tables | The number carries the meaning and the unit is decoration | - |
| `ch00.it02` | Power and Energy: The Rate and the Amount | `conceptual` | Energy as an amount (joule, watt-hour), Power as energy per unit time, Energy equals power times time | ch00.it01, Everyday experience of switching household appliances on and off | kW and kWh are interchangeable; Consumption is measured in kilowatts per hour | - |
| `ch00.it03` | Percentages, Loss Chains and Weighted Averages | `procedural` | Percentage as a ratio, Multiplying fractions along a chain, Weighted average | Addition, subtraction, multiplication and division with a calculator, Rearranging a single equation to solve for one unknown | Percentage losses along a chain simply add; Two rates can be averaged without regard to the size of each share | - |
| `ch00.it04` | Load Graphs: Energy Is the Area Under Power | `procedural` | Power-versus-time graph, Energy as summed hourly rectangles, Peak versus average demand | ch00.it02 | The height of the curve shows the energy used; Average demand is enough to decide how much equipment is needed | - |
| `ch00.it05` | Stocks, Flows and Feedback: The Bathtub Model | `conceptual` | Stock and flow, Balancing and reinforcing feedback, Delay | Addition, subtraction, multiplication and division with a calculator, Everyday experience of switching household appliances on and off | A stock stops rising as soon as its inflow stops growing; A correction takes effect the instant it is made | - |
| `ch00.it06` | Networks of Independent Parts | `conceptual` | Nodes and links, Shared signal versus central command, Partial failure and redundancy | Reading plain English and simple tables, ch00.it05 | A system either works as a whole or fails as a whole; Parts can coordinate only if a central controller instructs each one | - |
| `ch00.it07` | Costs, Choices and Incentives | `conceptual` | Fixed versus variable cost, Marginal cost, Opportunity cost, Incentive | Addition, subtraction, multiplication and division with a calculator, Reading plain English and simple tables | Average cost per unit is the cost of making one more; Organizations pursue their stated mission however they are paid | - |
| `ch00.it08` | Money Across Time: Interest and Level Payments | `procedural` | Compound interest, Present value, Level annual payment that repays capital | ch00.it03, ch00.it07, Rearranging a single equation to solve for one unknown | A dollar in ten years is worth a dollar today; Spreading a cost over n years just means dividing it by n | - |
| `ch00.it09` | Write a Calculation as a Program | `procedural` | Variable, Arithmetic expression, Printed result with its unit | ch00.it01, ch00.it02 | A variable updates itself when the values it was computed from change later; The computer keeps track of physical units on its own | - |
| `ch00.it10` | Step Through a Day: Lists, Loops and Conditions | `procedural` | List of hourly values, For loop, Running total, If condition | ch00.it04, ch00.it09 | A loop handles the whole list in one step; A running total can be reset to zero inside the loop without harm | - |

## Chapter 1: Three Documents From a Working Grid

Meet the grid through a blackout timeline, a curtailment chart and a rate filing before any theory names what is going on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | From Power Plant to Wall Socket | `conceptual` | Generation, Transmission and distribution, Load | ch00.it02, ch00.it06 | Electricity from a particular plant travels to a particular home; The wires hold a reserve of electricity waiting to be used | `annotated_object`: One landscape running from plant to step-up transformer, high-voltage towers, substation, street poles and house, each labeled with its job |
| `ch01.it02` | A Blackout Timeline: 14 August 2003 | `mixed` | Post-mortem timeline, Trigger versus contributing condition, Protective disconnection | ch00.it05, ch01.it01 | The first thing that broke is the whole cause; Blackouts happen only when there is too little generation | - |
| `ch01.it03` | A Duck-Curve Chart: Solar Switched Off at Noon | `mixed` | Demand versus net load, Curtailment, Evening ramp | ch00.it04, ch01.it01 | Curtailed solar means the panels are faulty; Each added panel delivers as much useful energy as the last | - |
| `ch01.it04` | A Rate-Case Filing: What the Utility Asks For | `mixed` | Regulated utility and commission, Rate case, Requested revenue and bill impact | ch00.it07, ch01.it01 | A regulated utility sets its own prices; The whole requested increase is extra profit | - |
| `ch01.it05` | Who Does What: Generator, Operator, Utility, Regulator | `factual` | System operator, Vertically integrated versus restructured sector, Division of accountability | ch01.it02, ch01.it03, ch01.it04 | One company owns and runs the whole grid everywhere; The system operator owns the plants it directs | - |

## Chapter 2: Sources, Density and Conversion Losses

Every generation proposal is first a physical ledger: how concentrated the source is and how much survives each conversion.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Turning Something Into Electricity | `conceptual` | Primary energy source, Energy conversion, Spinning generator versus solar panel | ch00.it02, ch01.it01 | Power plants create energy; Every source of grid power spins a turbine | - |
| `ch02.it02` | Energy Density: A Fuel Pellet Against a Tonne of Coal | `conceptual` | Energy per kilogram, Energy per liter, Gravitational energy of raised water | ch00.it01, ch02.it01 | Batteries come close to liquid fuels in energy per kilogram; The densest source is automatically the cheapest | `comparison`: Roughly equal energy shown side by side at relative bulk: one reactor fuel pellet, a tonne of coal, fuel drums, a stack of battery modules and a volume of raised water |
| `ch02.it03` | Nameplate Megawatts and Capacity Factor | `procedural` | Nameplate capacity, Capacity factor, Dispatchable versus variable output | ch00.it03, ch00.it04, ch02.it01 | A 100 MW solar farm supplies the same yearly energy as a 100 MW nuclear unit; Capacity factor measures how efficiently fuel is converted | - |
| `ch02.it04` | Land Footprint: Watts per Square Meter | `conceptual` | Power per unit of land, Plant versus fuel-chain footprint | ch02.it02, ch02.it03 | An energy-dense fuel guarantees a small total footprint; Nameplate power per hectare is what the land delivers on average | - |
| `ch02.it05` | Follow the Cooling Tower: Where Fuel Heat Goes | `conceptual` | Heat and temperature in kelvin, Heat engine, Rejected heat | ch00.it03, ch02.it01 | Waste heat is sloppy engineering that could be removed entirely; The white plume from a cooling tower is smoke | `annotated_object`: Cutaway thermal plant with fuel heat entering the boiler, a thin stream of work leaving the generator and a thick stream of heat leaving through condenser and cooling tower |
| `ch02.it06` | Derive the Carnot Ceiling and Read a Heat Rate | `procedural` | Entropy ledger (heat divided by temperature), Carnot efficiency limit, Heat rate | ch02.it05, Rearranging a single equation to solve for one unknown | Enough engineering can push a heat engine to 100% efficiency; A higher heat rate means a better plant | - |
| `ch02.it07` | The Loss Chain: Fuel to Light Bulb | `procedural` | End-to-end efficiency, Grid delivery losses, Primary versus delivered energy | ch00.it03, ch00.it10, ch02.it06 | A kWh of electricity and a kWh of fuel heat are equivalent; Improving any stage by one point saves the same amount of fuel | - |
| `ch02.it08` | Unaided: Physical Audit of a Generation Proposal | `mixed` | Annual energy and fuel ledger, Plausibility check against physical limits | ch00.it10, ch02.it04, ch02.it07 | The quoted megawatts settle how much electricity the project will deliver | - |

## Chapter 3: Balance Every Second: Frequency and Reserves

Supply must match demand instant by instant, and frequency is the shared gauge every generator reads.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | No Warehouse: Supply Meets Demand Instantly | `conceptual` | Instantaneous power balance, Imbalance drawn from spinning machines | ch00.it05, ch01.it01, ch02.it01 | Electricity is produced ahead of time and stockpiled like fuel | - |
| `ch03.it02` | Frequency: The Grid's Shared Speedometer | `conceptual` | Alternating-current frequency, Synchronous machines locked together, Frequency as imbalance signal | ch00.it06, ch03.it01 | Each power station sets its own frequency; A plant failure disturbs frequency only in its own neighborhood | `metaphor_illustration`: Many riders driving one long shared chain uphill: chain speed is frequency, the slope is demand and one rider stopping slows everyone |
| `ch03.it03` | Inertia: Spinning Mass Buys Seconds | `conceptual` | Energy stored in rotating mass, Rate of change of frequency, Inverter-connected sources | ch02.it01, ch03.it02 | Inertia can cover a shortfall for as long as needed; Batteries and inverters cannot help hold frequency | - |
| `ch03.it04` | Droop: Cooperation Without a Conductor | `conceptual` | Primary frequency response, Droop rule, Decentralized control | ch00.it05, ch03.it03 | A control room must command each generator before it responds; Primary response returns frequency exactly to its normal value | - |
| `ch03.it05` | Reserves in Layers: Seconds, Minutes, Hours | `conceptual` | Automatic secondary control, Spinning and non-spinning reserve, Sizing to the largest single loss | ch03.it04 | Reserve always means a spare plant sitting switched off; One kind of reserve can serve every timescale | - |
| `ch03.it06` | The Last Defense: Load Shedding and Generator Trips | `mixed` | Automatic and operator-ordered load shedding, Generator self-protection trip, Controlled versus uncontrolled outage | ch03.it05 | Deliberate rotating outages mean the grid has already collapsed; Generators stay connected however far frequency falls | - |
| `ch03.it07` | Code a Second-by-Second Frequency Model | `procedural` | Time-step simulation, Frequency low point, One-parameter experiment | ch00.it10, ch03.it03, ch03.it04 | More inertia prevents the drop instead of only slowing it | - |

## Chapter 4: Wires, Voltage and Cascading Failure

The network fails in its own ways: flows follow physics, overloads move to neighbors and one trip can become thousands.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Why Transmission Uses High Voltage | `procedural` | Voltage and current, Line loss as current squared times resistance, Step-up and step-down transformers | ch00.it03, ch01.it01, ch02.it07 | Raising voltage wastes more energy in the line; Doubling the power sent merely doubles the line loss | - |
| `ch04.it02` | Power Takes Every Path | `conceptual` | Flow split across parallel paths, Thermal limit and line sag, Physical path versus contract path | ch00.it06, ch04.it01 | Power follows the contracted route from seller to buyer; A line goes out of service only if something cuts it | - |
| `ch04.it03` | Congestion: Cheap Power That Cannot Arrive | `conceptual` | Transmission constraint, Congestion, Local generation requirement | ch04.it02 | Enough generation somewhere means enough everywhere | - |
| `ch04.it04` | Voltage: The Other Way a Grid Goes Unstable | `conceptual` | Voltage operating band, Reactive power as voltage support, Voltage collapse and overvoltage | ch03.it02, ch04.it01 | Grid stability is only a matter of frequency and inertia; Only low voltage is dangerous | - |
| `ch04.it05` | N−1: Surviving the Loss of Any One Part | `conceptual` | Contingency, N−1 criterion, Security margin | ch03.it05, ch04.it02 | Meeting N−1 means a blackout cannot happen; Unused capacity on a line is wasted money | - |
| `ch04.it06` | Cascades: One Trip Becomes a Regional Blackout | `conceptual` | Overload redistribution cascade, Reinforcing failure loop, Loss of situational awareness | ch00.it05, ch01.it02, ch04.it04, ch04.it05 | Protective relays always stop a cascade; A cascade is a run of unrelated bad luck | `scene`: Parallel transmission corridors through wooded country: one sagging line arcing into a tree while its neighbors take on the extra load |
| `ch04.it07` | Split, Survive, Restart: Islands and Black Start | `conceptual` | Interconnection as mutual aid and contagion, Islanding, Black-start restoration order | ch03.it06, ch04.it06 | Power can be restored by switching everything on at once; More interconnection only ever makes a grid safer | `concept_diagram`: A regional map broken into electrical islands, each showing local generation against local demand, with balanced islands lit and short ones dark |
| `ch04.it08` | Unaided: Write a Blackout Post-Mortem | `mixed` | Causal chain reconstruction, Defense-layer audit | ch04.it03, ch04.it07 | Whichever generator type lost the most output is automatically the root cause | - |

## Chapter 5: The Duck Curve and the Storage Question

Variable supply moves the hard problem from how much energy to when, and storage shifts it only at a price.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Sun and Wind: Variable and Uncertain | `conceptual` | Predictable variability, Forecast error, Correlated output across sites | ch01.it03, ch02.it03 | Variable and unpredictable mean the same thing; Spreading wind farms guarantees that enough are always producing | - |
| `ch05.it02` | Code the Duck: Net Load and Ramps | `procedural` | Ramp rate, Minimum stable plant output, Net load as solar capacity grows | ch00.it10, ch05.it01 | Solar lowers the evening peak as much as it lowers midday load | - |
| `ch05.it03` | Curtailment: Why Zero-Fuel Energy Is Discarded | `conceptual` | Oversupply curtailment, Congestion curtailment, System flexibility | ch04.it03, ch05.it02 | The right amount of curtailment is always zero | - |
| `ch05.it04` | You Cannot Tank Electricity: Storage Is Conversion | `conceptual` | Storage as conversion to another form, Round-trip efficiency, Standing losses | ch02.it07, ch03.it01 | Electricity can be stored like fuel in a tank; A battery gives back everything put into it | `comparison`: A fuel tank filled once and left waiting, beside pumped-hydro reservoirs where energy must pass through machines on the way up and again on the way down, leaking each time |
| `ch05.it05` | Megawatts Versus Megawatt-Hours of Storage | `conceptual` | Power rating, Energy capacity, Duration | ch00.it02, ch05.it04 | A 100 MW battery can supply 100 MW indefinitely; A higher MW rating means longer backup | `metaphor_illustration`: A huge water tank with a thin spout beside a small tank with a wide spout, tank size standing for MWh and spout width for MW |
| `ch05.it06` | Code a State-of-Charge Bookkeeper | `procedural` | State of charge, Power and energy limits, Charge-discharge rule | ch00.it05, ch05.it02, ch05.it05 | Every MWh charged at noon is available at night; A full store can be emptied at any rate | - |
| `ch05.it07` | From Seconds to Seasons: Which Storage Fits | `conceptual` | Cycles per year, Capital cost per delivered MWh, Multi-day and seasonal shortfall | ch00.it08, ch02.it02, ch05.it06 | A battery fleet sized for one evening can ride through a windless winter week | - |
| `ch05.it08` | Unaided: Test a Storage Claim | `mixed` | Claim decomposition, Homes-powered check | ch05.it03, ch05.it07 | 'Powers 100,000 homes' also tells you for how long | - |

## Chapter 6: What Electricity Costs: From LCOE to System Value

LCOE prices a plant on its own, while a grid pays for when, where and how dependably energy arrives.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Anatomy of a Plant's Budget | `factual` | Capital cost per kW, Fixed yearly operating cost, Fuel and variable cost per MWh | ch00.it07, ch02.it03 | A cost per kW and a cost per kWh can be compared directly | - |
| `ch06.it02` | Derive and Code LCOE | `procedural` | Annualized capital cost, Levelized cost of electricity, Sensitivity to capacity factor and interest rate | ch00.it08, ch00.it10, ch06.it01 | LCOE is a fixed property of a technology; The plant that is cheapest to build has the lowest LCOE | - |
| `ch06.it03` | Merit Order: Which Plant Runs First | `conceptual` | Marginal-cost dispatch stack, Price-setting marginal unit, Margin above running cost | ch00.it07, ch01.it05, ch06.it01 | In a uniform-price market each plant is paid only its own cost; The average plant sets the price | - |
| `ch06.it04` | Prices by Hour and Place | `conceptual` | Hourly price variation, Negative price, Locational price difference | ch04.it03, ch05.it03, ch06.it03 | A negative price shows the market is broken; Location never affects what electricity is worth | - |
| `ch06.it05` | Same LCOE, Different Worth | `conceptual` | Capture price, Capacity value in the tight hours, Value self-cannibalization | ch05.it02, ch06.it02, ch06.it04 | LCOE alone captures full system cost; Every MWh is worth the same | `comparison`: Two plants carrying the same cost tag per MWh: a solar field delivering into an already sunny midday beside a dispatchable plant delivering on a dark, cold peak evening |
| `ch06.it06` | When Storage Pays: The Round-Trip Spread Test | `procedural` | Arbitrage spread, Break-even selling price after losses, Stacked revenue sources | ch05.it06, ch06.it04 | Any gap between a low and a high price is profit | - |
| `ch06.it07` | System Costs: Backup, Balancing, Wires and Spill | `conceptual` | Adequacy and firming cost, Network and balancing cost, Dependence on the existing mix | ch03.it05, ch05.it07, ch06.it05 | Integration cost is one fixed surcharge per MWh for each technology; Only wind and solar impose costs on the rest of the system | - |
| `ch06.it08` | Paying for Availability | `conceptual` | Resource adequacy target, Scarcity price, Capacity payment | ch06.it03, ch06.it05 | Selling energy at running cost is enough to keep backup plants open | - |
| `ch06.it09` | Unaided: Value a Proposal as a System Would | `mixed` | System-value memo, Missing-cost checklist | ch02.it08, ch06.it07, ch06.it08 | The lowest-LCOE bid is automatically the least-cost choice | - |

## Chapter 7: The Regulated Utility: Rate Base and Incentives

A cost-of-service utility earns on what it invests, so follow the rate base to predict what it will want to build.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Why One Set of Wires | `conceptual` | Economies of scale, Natural monopoly, Regulatory compact | ch00.it07, ch01.it04 | Competition lowers cost in every part of the power sector, wires included | - |
| `ch07.it02` | Inside the Filing: What Enters Rate Base | `conceptual` | Rate base, Depreciation, Used-and-useful and prudence tests | ch00.it05, ch00.it08, ch07.it01 | Rate base is the utility's annual spending; Everything a utility pays for earns a return | `annotated_object`: A utility yard where substations, poles and meters are tagged as earning a return with worn value written down, while fuel deliveries and payroll are tagged as pass-through expense |
| `ch07.it03` | The Allowed Return | `procedural` | Debt and equity, Allowed return on equity, Weighted average cost of capital | ch00.it03, ch00.it07, ch07.it02 | The allowed return is guaranteed profit; The allowed return is just the interest rate on the utility's loans | - |
| `ch07.it04` | Build the Revenue Requirement | `procedural` | Revenue requirement identity, Pass-through expense, Test year | ch00.it10, ch07.it03 | Utility profit is a markup on every dollar it spends | - |
| `ch07.it05` | The Rate Case as a Contest | `factual` | Intervenors and consumer advocate, Disallowance, Settlement | ch07.it04 | The commission must accept the utility's numbers as filed | - |
| `ch07.it06` | Capital Bias: When Building Beats Saving | `conceptual` | Averch–Johnson effect, Capital versus operating spending incentive, Non-wires alternative | ch04.it03, ch07.it04 | Rate-of-return regulation rewards capital efficiency; The cheapest fix for customers is also the most profitable for the utility | `comparison`: One overloaded neighborhood solved two ways: a new substation that enlarges the earning asset pile, beside households paid to shift evening use, which adds nothing to it |
| `ch07.it07` | Between Rate Cases: Lag and the Sales Incentive | `conceptual` | Regulatory lag, Throughput incentive, Revenue decoupling | ch07.it04, ch07.it05 | Utility profit is fixed between rate cases however much is sold | - |
| `ch07.it08` | Changing What Gets Rewarded | `conceptual` | Revenue or price cap with productivity factor, Total-expenditure treatment, Performance incentive metric | ch07.it06, ch07.it07 | Performance-based regulation removes perverse incentives altogether | - |
| `ch07.it09` | Unaided: Read a Filing for Its Incentives | `mixed` | Incentive trace, Rate-base growth check | ch07.it08 | A stated reliability rationale settles whether spending is prudent | - |

## Chapter 8: Tariffs and Unaided Case Judgment

Turn a revenue requirement into bills, then judge unseen proposals, outages, storage claims and tariffs without scaffolds.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | From Revenue Requirement to a Bill | `procedural` | Customer class allocation, Fixed and volumetric charges, Demand charge | ch00.it03, ch07.it04 | A bill is essentially fuel cost times kWh | - |
| `ch08.it02` | Peaks and Price Signals | `conceptual` | Cost causation, Time-of-use and dynamic rates, Demand response | ch05.it02, ch06.it04, ch08.it01 | Customers using equal monthly kWh impose equal cost on the grid | `comparison`: Two homes with identical monthly energy: one running oven, car charger and air conditioning together at dusk, one spreading them out, with the street transformer strained only by the first |
| `ch08.it03` | Rooftop Solar, Net Metering and the Cost Shift | `conceptual` | Net metering, Cost shift between customers, Rising-rate feedback spiral | ch00.it05, ch06.it05, ch07.it07, ch08.it02 | A home with net-zero yearly kWh imposes no grid cost; Rooftop solar can never lower costs for other customers | - |
| `ch08.it04` | Unaided: An Unseen Generation Proposal | `mixed` | Integrated proposal verdict, Statement of missing evidence | ch03.it05, ch06.it09 | A proposal can be judged on one headline number | - |
| `ch08.it05` | Unaided: An Unseen Blackout Post-Mortem | `mixed` | Counterfactual defense test, Proportionate remedy | ch03.it07, ch04.it08 | One added technology would have prevented the whole event | - |
| `ch08.it06` | Unaided: An Unseen Storage Claim | `mixed` | Physical-then-economic claim test, Conditions under which a claim holds | ch05.it08, ch06.it06 | A claim that is physically possible is therefore economic | - |
| `ch08.it07` | Unaided: An Unseen Tariff Case | `mixed` | Winners-and-losers analysis, Amount collected versus way of collecting it | ch07.it09, ch08.it03 | Redesigning a tariff changes how much revenue the utility is allowed | - |
| `ch08.it08` | Unaided: A Mixed Dossier With No Labels | `mixed` | Choosing which lenses apply, Cross-lens trade-off memo | ch08.it04, ch08.it05, ch08.it06, ch08.it07 | Each case belongs to either engineering or economics, not both | - |
