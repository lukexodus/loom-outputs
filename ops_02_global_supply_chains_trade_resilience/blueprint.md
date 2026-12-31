# Course Blueprint: Ops 02 - Global Supply Chains & Trade Resilience

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen global sourcing plan, freight disruption, or reshoring proposal, evaluate total cost of ownership, modal trade-offs, concentration chokepoints, and shock resilience unaided.
- **Assumed Prerequisites:** Basic arithmetic (add, subtract, multiply, divide), Rearranging a single equation for one unknown, Reading a simple table, map, or chart, Everyday experience of buying, selling, and receiving deliveries
- **Detected Pre-Training Gaps:** Supply-chain actors, flows, and supplier tiers, Cargo measures, carriers and forwarders, customs clearance, import duty, and bills of lading, Percentages of a base, day-prorated annual rates, and the cost of tied-up money, Fixed, variable, and sunk costs, Chance as long-run frequency and expected cost

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: From Sand to Showroom: Firms, Flows, and Tiers"]
    ch00_it02["ch00.it02: Boxes and Movers"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Crossing the Border"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Percentages, Time, and Tied-Up Money"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Fixed, Variable, and Sunk Costs"]
    ch00_it06["ch00.it06: Chance as Counting"]
    ch00_it04 --> ch00_it06
    ch01_it01["ch01.it01: Six Days in the Suez"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: The Long Way Round: Detours Eat Capacity"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: A Ten-Minute Fire: Nokia and Ericsson"]
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: The Missing Chip That Stopped the Car"]
    ch00_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: Three Handoffs, Not One"]
    ch00_it02 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch02_it02["ch02.it02: The Container Trap: FOB vs. FCA"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Paid Freight, Not Paid Risk: The C-Rules"]
    ch02_it01 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Insurance, Carrier Caps, and General Average"]
    ch02_it03 --> ch02_it04
    ch00_it06 --> ch02_it04
    ch02_it05["ch02.it05: Arrival Rules, Extremes, and Choosing a Term"]
    ch02_it02 --> ch02_it05
    ch02_it03 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Making Quotes Comparable: Landed Cost"]
    ch00_it04 --> ch03_it01
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: Money on the Water"]
    ch00_it04 --> ch03_it02
    ch01_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Hidden Lines: Defects, Delay Fees, and Setup"]
    ch00_it05 --> ch03_it03
    ch00_it06 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Currency and Cash Timing"]
    ch00_it04 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: The Showdown: Cheapest Price, Costliest Supplier"]
    ch03_it01 --> ch03_it05
    ch03_it02 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: Modes, Door to Door"]
    ch00_it02 --> ch04_it01
    ch01_it01 --> ch04_it01
    ch04_it02["ch04.it02: Feathers and Bricks: Chargeable Weight"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Air vs. Sea: The Break-Even Value per Kilogram"]
    ch03_it02 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Reliability Beats Average Speed"]
    ch00_it06 --> ch04_it04
    ch01_it01 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Shock Response: Wait, Reroute, or Air-Bridge"]
    ch00_it05 --> ch04_it05
    ch01_it02 --> ch04_it05
    ch01_it03 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Dreamliner: Delegating Too Much, Too Far"]
    ch00_it01 --> ch05_it01
    ch01_it04 --> ch05_it01
    ch05_it02["ch05.it02: The Cost Case: Relevant Cost and Break-Even Volume"]
    ch00_it05 --> ch05_it02
    ch03_it05 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Locked In: Specific Assets, Switching, and Holdup"]
    ch03_it03 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Make, Buy, or Ally"]
    ch05_it01 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch06_it01["ch06.it01: Mapping Past Tier 1"]
    ch00_it01 --> ch06_it01
    ch01_it04 --> ch06_it01
    ch05_it01 --> ch06_it01
    ch06_it02["ch06.it02: Measuring Concentration"]
    ch00_it04 --> ch06_it02
    ch00_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: The Diamond: Two Suppliers That Are Really One"]
    ch00_it06 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Floods, Straits, and Export Controls"]
    ch01_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Criticality Is Not Spend"]
    ch05_it03 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch07_it01["ch07.it01: Time-to-Survive vs. Time-to-Recover"]
    ch01_it03 --> ch07_it01
    ch04_it05 --> ch07_it01
    ch06_it05 --> ch07_it01
    ch07_it02["ch07.it02: Stress Tests Without a Crystal Ball"]
    ch00_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Resilience Toolkit"]
    ch05_it03 --> ch07_it03
    ch06_it03 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Pricing the Protection"]
    ch07_it02 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: The First 72 Hours"]
    ch04_it05 --> ch07_it05
    ch07_it01 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch08_it01["ch08.it01: Location TCO and the Break-Even Tariff"]
    ch03_it05 --> ch08_it01
    ch04_it03 --> ch08_it01
    ch05_it02 --> ch08_it01
    ch08_it02["ch08.it02: Where Is It From? Rules of Origin"]
    ch03_it01 --> ch08_it02
    ch06_it01 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Reshoring Is Not a Risk Eraser"]
    ch06_it03 --> ch08_it03
    ch06_it04 --> ch08_it03
    ch07_it01 --> ch08_it03
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Capstone: Audit a Global Sourcing Plan"]
    ch02_it05 --> ch08_it04
    ch03_it05 --> ch08_it04
    ch04_it03 --> ch08_it04
    ch05_it04 --> ch08_it04
    ch06_it05 --> ch08_it04
    ch07_it04 --> ch08_it04
    ch08_it05["ch08.it05: Capstone: Command a Freight Disruption"]
    ch02_it04 --> ch08_it05
    ch04_it05 --> ch08_it05
    ch07_it05 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Judge a Reshoring Proposal"]
    ch08_it01 --> ch08_it06
    ch08_it02 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it04 --> ch08_it06
```

## Chapter 0: Foundations: Chains, Cargo, Money, and Chance *(Pre-Training)*

Build the vocabulary and the reasoning about rates, costs, and chance that every later judgment rests on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | From Sand to Showroom: Firms, Flows, and Tiers | `conceptual` | Supply chain as linked transformations and handoffs, Goods, money, and information flows, Supplier tiers | Everyday experience of buying, selling, and receiving deliveries | A supply chain is just the ships and trucks that move things; A company buys directly from everyone its product depends on | - |
| `ch00.it02` | Boxes and Movers | `factual` | Cargo measures: kilograms, cubic meters, and containers (TEU/FEU), Carrier versus freight forwarder | ch00.it01 | A freight forwarder owns the ships and planes it books; Weight alone tells you how much room cargo needs | - |
| `ch00.it03` | Crossing the Border | `factual` | Export and import customs clearance, Import duty and who pays it, Bill of lading | ch00.it01, ch00.it02 | The exporting country pays the importing country's duty; A bill of lading is only a delivery receipt | - |
| `ch00.it04` | Percentages, Time, and Tied-Up Money | `procedural` | Percentage of a stated base, Annual rate scaled to a number of days, Opportunity cost of money tied up in goods | Basic arithmetic (add, subtract, multiply, divide), ch00.it01 | A given percentage is the same amount whatever it is taken of; Goods already paid for cost nothing more while they wait | - |
| `ch00.it05` | Fixed, Variable, and Sunk Costs | `conceptual` | Fixed cost, Variable cost per unit, Sunk cost | Basic arithmetic (add, subtract, multiply, divide) | Cost per unit is a constant property of a product; Money already spent should steer the next decision | - |
| `ch00.it06` | Chance as Counting | `mixed` | Chance as frequency over many years, Expected cost (frequency times loss), Rare but severe events | Basic arithmetic (add, subtract, multiply, divide), ch00.it04 | A 1-in-20-year event cannot strike again for another 19 years; Expected cost is what the firm will actually pay in a given year | - |

## Chapter 1: When the Chain Breaks: Canals, Chip Plants, and Idle Lines

Follow real maritime and semiconductor shocks from trigger to stalled production, earning the ideas of lead time, buffer, and propagation before any framework.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Six Days in the Suez | `conceptual` | Lead time, Chokepoint, Delayed, propagating disruption | ch00.it01, ch00.it02 | The disruption ends when the ship is refloated; Only cargo aboard the stuck ship is affected | `scene`: An unbranded giant container ship wedged diagonally across a canal far narrower than the ship is long, with loaded vessels queued into the distance on both sides |
| `ch01.it02` | The Long Way Round: Detours Eat Capacity | `mixed` | Rerouting, Round-trip time sets ships needed per weekly service, Freight-rate spillover | ch01.it01, Reading a simple table, map, or chart | A detour costs only extra fuel and days for the diverted boxes; Shipping lanes are independent of one another | - |
| `ch01.it03` | A Ten-Minute Fire: Nokia and Ericsson | `conceptual` | Single sourcing, Buffer measured in days of cover, Detection and response lag | ch01.it01 | A small fire means a short disruption; Firms hit by the same shock must suffer the same loss | - |
| `ch01.it04` | The Missing Chip That Stopped the Car | `conceptual` | Lead times stacked across tiers, Capacity reallocation after cancelled orders, Limited sub-tier visibility | ch00.it01, ch01.it03 | Restarting orders restarts supply within weeks; A cheap part cannot halt an expensive product | - |

## Chapter 2: Who Eats the Loss? Incoterms Risk Disputes

Settle cargo disputes by separating cost, risk, and ownership, then choose terms that leave risk with whoever can control and insure it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Three Handoffs, Not One | `conceptual` | Incoterms rule with a named place, Cost-transfer point, Risk-transfer point, Title as a separate contract question | ch00.it02, ch00.it03 | Whoever owns the goods automatically bears the risk; Incoterms transfer ownership and set payment terms | `annotated_object`: One physical route (seller dock, truck, terminal yard, ship deck, arrival port, buyer door) for an example sale, with cost, risk, and title flags planted at different spots and the title flag marked as set by the sales contract |
| `ch02.it02` | The Container Trap: FOB vs. FCA | `mixed` | FOB: risk passes when goods are on board, FCA: risk passes on handover to the buyer's carrier, Sea-only versus any-mode rules | ch02.it01 | FOB is the natural default for any export, containers included; Risk always passes when goods leave the seller's gate | - |
| `ch02.it03` | Paid Freight, Not Paid Risk: The C-Rules | `mixed` | CFR, CIF, CPT, CIP: seller pays carriage to destination, Two critical points: risk at origin, cost to destination, Insurance the seller must buy under CIF and CIP | ch02.it01, ch02.it02 | If the seller pays freight to my port, the seller carries the risk until arrival; CIF insurance covers every kind of loss | - |
| `ch02.it04` | Insurance, Carrier Caps, and General Average | `factual` | Carrier liability limits, Cargo insurance and insurable interest, General average | ch02.it03, ch00.it06 | The shipping line reimburses the full value of lost cargo; Owners of undamaged cargo owe nothing after a casualty | - |
| `ch02.it05` | Arrival Rules, Extremes, and Choosing a Term | `procedural` | Arrival rules DAP, DPU, and DDP, EXW and who handles clearance, Choosing a term by control and insurability | ch02.it02, ch02.it03, ch02.it04 | EXW is best for the buyer because its quoted price is lowest; DDP removes every supply risk for the buyer | - |

## Chapter 3: Beyond Unit Price: Total Cost of Ownership

Build a cost ledger line by line so that quotes on different terms become comparable and the cheapest price loses when it should.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Making Quotes Comparable: Landed Cost | `procedural` | Landed cost per unit, Cost lines each term leaves to the buyer, Customs value basis for duty | ch00.it04, ch02.it05 | Quotes on different terms can be ranked by price alone; Duty is charged on whatever total appears on the invoice | - |
| `ch03.it02` | Money on the Water | `procedural` | Carrying cost rate, In-transit (pipeline) stock, Extra buffer that long lead times demand | ch00.it04, ch01.it03, ch03.it01 | Goods cost nothing to finance until they reach the warehouse; Carrying cost is only storage rent | `metaphor_illustration`: A long see-through pipe from a factory across an ocean to a buyer, kept full of goods with banknotes trapped inside them, beside a short air pipe holding far less |
| `ch03.it03` | Hidden Lines: Defects, Delay Fees, and Setup | `mixed` | Cost of poor quality, Demurrage and detention, One-time onboarding cost spread over volume | ch00.it05, ch00.it06, ch03.it01 | A defective unit costs only its purchase price; One-time costs are negligible in a per-unit comparison | - |
| `ch03.it04` | Currency and Cash Timing | `mixed` | Exchange-rate exposure, Payment terms as hidden financing, Price-adjustment clause | ch00.it04, ch03.it02 | Invoicing in my own currency removes all currency risk; Payment terms are an accounting detail, not a cost | - |
| `ch03.it05` | The Showdown: Cheapest Price, Costliest Supplier | `procedural` | Total cost of ownership (TCO) ledger, Dominant cost driver, Break-even input that flips the ranking | ch03.it01, ch03.it02, ch03.it03, ch03.it04, Rearranging a single equation for one unknown | Lowest unit price means lowest total cost of ownership; A TCO figure is a hard fact rather than the result of stated assumptions | `comparison`: Two icebergs side by side: the supplier with the smaller visible price tip carries a far larger submerged mass of freight, duty, capital, defect, and delay costs |

## Chapter 4: Sea, Air, Rail, Road: Buying Time by the Kilogram

Choose and combine transport modes by weighing the freight bill against the cost of time and unreliability.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Modes, Door to Door | `factual` | Cost, speed, capacity, and emissions profile of each mode, Full versus shared container (FCL and LCL), Intermodal handoffs and door-to-door time | ch00.it02, ch01.it01 | Transit time is just the sailing or flying time; Air freight is never the economical choice | - |
| `ch04.it02` | Feathers and Bricks: Chargeable Weight | `procedural` | Volumetric weight, Chargeable weight as the greater of actual and volumetric, Density threshold | ch04.it01, Basic arithmetic (add, subtract, multiply, divide) | Freight is billed on scale weight alone; Packaging dimensions do not affect transport cost | `comparison`: Two same-size crates in an aircraft hold, one stuffed with pillows and one with steel bolts, taking identical space at very different weights |
| `ch04.it03` | Air vs. Sea: The Break-Even Value per Kilogram | `procedural` | Value density (value per kilogram), Carrying cost saved by faster transit, Break-even value density | ch03.it02, ch04.it02, Rearranging a single equation for one unknown | The lowest freight rate is always the lowest-cost mode; Total shipment value, not value per kilogram, decides the mode | - |
| `ch04.it04` | Reliability Beats Average Speed | `conceptual` | Transit-time variability, Planning for the late case, not the average, Schedule reliability | ch00.it06, ch01.it01, ch04.it03 | Average transit time is enough to plan supply; The mode that is faster on average is always the safer one | - |
| `ch04.it05` | Shock Response: Wait, Reroute, or Air-Bridge | `procedural` | Daily cost of a stoppage (lost margin), Split shipment: air bridge plus sea, Expedite-versus-wait comparison | ch00.it05, ch01.it02, ch01.it03, ch04.it03, ch04.it04 | In a crisis everything should move by air; Waiting is the free option | - |

## Chapter 5: Make, Buy, or Partner

Learn from sourcing failures that moving a company's boundary moves cost, control, capability, and risk together.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Dreamliner: Delegating Too Much, Too Far | `conceptual` | Make-or-buy boundary of the firm, Interface and integration risk, Supplier capability gap, Lost visibility into delegated sub-tiers | ch00.it01, ch01.it04 | Outsourcing transfers the risk to the supplier; A detailed contract replaces technical oversight | `annotated_object`: A generic unbranded wide-body airliner pulled apart into major sections from different partners, each joint flagged as a point of integration risk and further subcontractors fading from view behind each section |
| `ch05.it02` | The Cost Case: Relevant Cost and Break-Even Volume | `procedural` | Relevant (avoidable) cost, Break-even volume | ch00.it05, ch03.it05, ch05.it01, Rearranging a single equation for one unknown | Past investment in a plant is a reason to keep making in-house; All overhead charged to a part vanishes if it is outsourced | - |
| `ch05.it03` | Locked In: Specific Assets, Switching, and Holdup | `conceptual` | Relationship-specific asset, Switching and requalification cost, Holdup | ch03.it03, ch05.it01, ch05.it02 | If a supplier raises its price we can simply switch; A long-term contract removes dependence | - |
| `ch05.it04` | Make, Buy, or Ally | `mixed` | Core capability, Value and capability migrating to suppliers, Hybrid forms: joint venture, partial in-house, long-term agreement | ch05.it01, ch05.it02, ch05.it03 | Make-or-buy is settled by the cost calculation alone; A capability given up can be rebuilt quickly when needed | - |

## Chapter 6: See the Network: Concentration and Chokepoints

Generalize the cases into a network map that measures concentration and exposes the shared dependencies a supplier list hides.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Mapping Past Tier 1 | `procedural` | Bill of materials traced upstream, Supply network of nodes and links, Single point of failure | ch00.it01, ch01.it04, ch05.it01 | The approved-supplier list is the supply chain; Tier-1 suppliers know and disclose all their own dependencies | - |
| `ch06.it02` | Measuring Concentration | `procedural` | Supply share, Herfindahl–Hirschman Index (HHI), Effective number of sources | ch00.it04, ch00.it06, ch06.it01 | Two suppliers halve concentration whatever the split; Counting suppliers measures diversification | - |
| `ch06.it03` | The Diamond: Two Suppliers That Are Really One | `conceptual` | Shared sub-tier supplier (diamond structure), Independent versus common-cause failure, Concentration recomputed at tier 2 and beyond | ch00.it06, ch06.it01, ch06.it02 | Dual sourcing eliminates correlated tier-2 chokepoints; Separate tier-1 companies fail independently | `concept_diagram`: A diamond-shaped supply network: two apparently separate tier-1 suppliers, both fed through one narrow shared tier-2 neck, with both streams running dry when the neck is pinched |
| `ch06.it04` | Floods, Straits, and Export Controls | `mixed` | Geographic clustering, Route and port chokepoints, Policy chokepoints such as export controls | ch01.it02, ch06.it03 | Suppliers owned by different firms face different risks; A chokepoint is always a physical place | `scene`: Two rival suppliers' factories at opposite ends of one industrial estate, both standing in the same floodwater |
| `ch06.it05` | Criticality Is Not Spend | `conceptual` | Substitutability, Time to qualify an alternative, Node criticality | ch05.it03, ch06.it01, ch06.it03 | The highest-spend suppliers are the most critical; An alternative that exists on the market is available at once | - |

## Chapter 7: Survive the Shock: Recovery Time and the Price of Protection

Measure how long a firm can outlast a lost node, then buy the protection that is worth its cost or needed to survive.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Time-to-Survive vs. Time-to-Recover | `procedural` | Time-to-survive, Time-to-recover, Exposure gap | ch01.it03, ch04.it05, ch06.it05 | The supplier's repair time equals our downtime; Holding some inventory means we are protected | `metaphor_illustration`: A water tank draining to a factory tap while a crew repairs the broken inlet pipe: the water left is time-to-survive, the repair clock is time-to-recover, and the dry spell between them is the exposure gap |
| `ch07.it02` | Stress Tests Without a Crystal Ball | `mixed` | Node-removal stress test, Expected loss versus worst-case loss, Survival threshold | ch00.it06, ch07.it01 | A rare event with a small average loss can be ignored; Planning must wait for an accurate probability | - |
| `ch07.it03` | The Resilience Toolkit | `conceptual` | Buffer stock that buys time, Backup or reserved capacity, Design flexibility that admits substitutes, Early-warning visibility | ch05.it03, ch06.it03, ch07.it01 | Adding a second supplier fixes any concentration risk; Resilience just means holding more inventory | - |
| `ch07.it04` | Pricing the Protection | `procedural` | Annual resilience premium, Avoided loss, Break-even disruption frequency | ch07.it02, ch07.it03, Rearranging a single equation for one unknown | Protection is wasted money in a year with no disruption; The cheapest mitigation is the best one | - |
| `ch07.it05` | The First 72 Hours | `procedural` | Escalation triggers, Exposure triage, Allocation of scarce supply | ch04.it05, ch07.it01, ch07.it03 | Wait for full confirmation before acting; Scarce supply should be shared equally across products | - |

## Chapter 8: Reshore, Nearshore, or Stay: Judging Unseen Plans

Combine terms, total cost, modes, control, concentration, and recovery time to judge unfamiliar proposals without scaffolding.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Location TCO and the Break-Even Tariff | `procedural` | Reshoring, nearshoring, and friendshoring, Ramp-up and transition cost, Break-even tariff rate | ch03.it05, ch04.it03, ch05.it02, Rearranging a single equation for one unknown | A tariff automatically makes domestic production cheaper; Relocation is mainly a wage comparison | - |
| `ch08.it02` | Where Is It From? Rules of Origin | `factual` | Country of origin, Substantial transformation, Regional value content | ch03.it01, ch06.it01, ch08.it01 | Moving final assembly automatically changes the country of origin; Shipping through a third country changes where goods come from | - |
| `ch08.it03` | Reshoring Is Not a Risk Eraser | `conceptual` | Domestic concentration, Inherited upstream dependencies, Ramp-up fragility of skills, yield, and supplier base | ch06.it03, ch06.it04, ch07.it01, ch08.it01 | Reshoring automatically lowers risk; Domestic supply chains have no chokepoints | `comparison`: A spread offshore supply base with several routes in, beside one gleaming domestic plant that alone feeds a row of shelves and still draws its key input through one narrow imported channel |
| `ch08.it04` | Capstone: Audit a Global Sourcing Plan | `mixed` | Integrated evaluation memo, Assumption register, Recommendation flip conditions | ch02.it05, ch03.it05, ch04.it03, ch05.it04, ch06.it05, ch07.it04 | One composite score can settle the choice; A risk with missing data can be left out | - |
| `ch08.it05` | Capstone: Command a Freight Disruption | `procedural` | Staged decisions with revisit triggers, Log of known, unknown, and assumed facts | ch02.it04, ch04.it05, ch07.it05, ch08.it04 | A good response is one decision made once; The carrier or insurer will make the business whole | - |
| `ch08.it06` | Capstone: Judge a Reshoring Proposal | `mixed` | Ledger of risks removed, retained, and added, Phased or partial relocation | ch08.it01, ch08.it02, ch08.it03, ch08.it04 | A proposal is sound once the cost gap closes; The only choices are full reshoring or staying put | - |
