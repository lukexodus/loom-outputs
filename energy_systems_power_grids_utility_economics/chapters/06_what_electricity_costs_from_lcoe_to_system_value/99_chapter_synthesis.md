## Chapter 6 Synthesis: What Electricity Costs: From LCOE to System Value

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CAP["Build cost in $/kW<br/>turned into a yearly payment"] --> YC["Yearly cost<br/>$/kW-year"]
    FIX["Fixed cost<br/>$/kW-year"] --> YC
    RUN["Running cost per MWh<br/>heat rate × fuel price + variable"] --> LCOE["LCOE<br/>yearly cost ÷ yearly MWh"]
    YC --> LCOE
    CF["Capacity factor<br/>sets yearly MWh"] --> LCOE

    RUN --> MERIT["Merit order<br/>lowest running cost first"]
    LOAD["Demand and net load<br/>by hour"] --> MERIT
    MERIT --> PRICE["Price by hour and place<br/>set by the marginal block"]
    LINE["Line limits"] --> PRICE

    PRICE --> MARGIN["Yearly margin<br/>vs fixed + capital"]
    PRICE --> CAPTURE["Capture price<br/>output-weighted"]
    PRICE --> STORE["Storage test<br/>buy ÷ efficiency + costs"]
    STORE -.->|"charging and discharging<br/>change net load"| LOAD

    MIX["Existing mix and<br/>size of the addition"] --> LOAD
    MIX --> SYS["Wires and balancing"]
    MIX --> CAPV["Capacity value<br/>dependable MW in tight hours"]

    CAPV --> PAY["Capacity payment or<br/>scarcity earnings"]
    PAY --> MARGIN

    LCOE --> NET["Net cost = own + wires + balancing<br/>− energy value − availability value"]
    CAPTURE --> NET
    CAPV --> NET
    SYS --> NET
    NET --> VERDICT["Verdict with limits<br/>and reversal condition"]
```

**Reading the map:** the chapter asks three separate questions. *What does the plant cost?* (LCOE). *When does it run and what does it earn?* (merit order and price). *What is it worth to this system?* (capture price, capacity value, system costs).

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** $/kW **B:** $/MWh | Stating the price to build capacity | Stating cost or price per unit of energy | Adding or ranking them directly |
| **A:** Battery build $/kWh **B:** Cost per kWh delivered | Buying storage capacity | Judging whether a cycle pays | Reading the build price as the cost of each delivered kWh |
| **A:** Running cost **B:** LCOE | Deciding whether a built plant runs now | Comparing average lifetime production cost | "Lowest LCOE runs first" |
| **A:** LCOE **B:** Capture price | Asking what a MWh costs | Asking what the plant's average MWh sells for | Treating equal cost as equal worth |
| **A:** Energy value **B:** Availability value | Valuing delivered MWh | Valuing dependable MW in tight hours | Assuming high annual output means high dependability |
| **A:** Cycling floor **B:** Building floor | The store already exists: buy ÷ efficiency + wear | The store is not yet built: add fixed cost ÷ delivered MWh | Idling a built store over sunk cost, or building one that only covers cycling |
| **A:** Scarcity price **B:** Capacity payment | Paying through high prices in tight hours | Paying for being available, run or not | Believing either one guarantees performance |
| **A:** Backup **B:** Balancing | Dependable MW are missing | Surprises, swings or sudden loss must be covered | Applying one permanent surcharge per technology |
| **A:** Spill **B:** Storage loss | Available output is not used | Energy is lost between charging and discharging | Counting spill twice (in delivered MWh and again as a charge) |
| **A:** Hourly price difference **B:** Locational price difference | Demand or net load changes the marginal block | A full line splits the supply stack | Using one annual average for every hour and place |

### Interleaved Practice Set

All figures are invented for practice.

> [!question] Problem 1: The plant that earns and still loses  
> A gas plant costs $1,000/kW to build. The yearly capital payment is 10\% of that. Fixed cost is $20/kW-year. Heat rate is 7 MMBtu/MWh, fuel is $8/MMBtu and variable cost is $4/MWh. It runs at full output for half the year (CF 0.50), and the average price in those hours is $80/MWh.
>
> 1. Find the running cost and the LCOE.
> 2. Would it run in an hour priced at $55?
> 3. Does its yearly margin repay the investment?
> 4. It is already built. Does a shortfall in item 3 mean it should close?

> [!check]- Answer & Why
>
> 1. Running cost = 7 × 8 + 4 = **$60/MWh**. Yearly capital plus fixed = 100 + 20 = $120/kW-year. Yearly output = 8.76 × 0.50 = 4.38 MWh per kW. LCOE = 120 ÷ 4.38 + 60 = **$87.40/MWh**.
> 2. **No.** The price is below the $60 running cost, so each MWh would lose $5.
> 3. Margin = (80 − 60) × 4.38 = **$87.60/kW-year**, against $120 needed. It is short by **$32.40/kW-year**.
> 4. **Not necessarily.** The margin covers the $20 fixed cost with $67.60 left to put toward capital. If closing would not remove the capital commitment, staying open loses less. Building another one at these prices would not pay.
>
> **Why:** running cost decides dispatch, LCOE describes average cost, and the yearly margin test decides whether the investment is recovered.

> [!question] Problem 2: Two incomes, one battery  
> A battery has 80% round-trip efficiency, wear of $10 per MWh delivered and a fixed yearly cost of $9,000. It can deliver 1 MWh per cycle, 300 cycles a year. It buys at $40 and sells at $80. Separately, it is offered $5,000 a year to **stay full and idle** through every evening as reserve. Arbitrage also sells in the evening.
>
> A promoter says: "$6,000 from trading plus $5,000 from reserve beats $9,000. Build it." Is that right?

> [!check]- Answer & Why  
> **No.**
>
> - Cycling floor = 40 ÷ 0.80 + 10 = **$60/MWh**. At $80, cycling earns $20 per delivered MWh.
> - Trading margin = 20 × 300 = **$6,000 a year**.
> - Building floor = 60 + 9,000 ÷ 300 = **$90/MWh**, above the $80 selling price.
> - The two incomes need the same stored energy at the same time, so they **cannot be added**. The best single use is $6,000, leaving a $3,000 yearly shortfall.
>
> **Decision:** do not build on these figures. If it were already built, trading would be the better of the two uses.

> [!question] Problem 3: Same LCOE, two locations  
> Two projects each have 100 MW and an LCOE of $70/MWh. The system values availability at $60,000 per MW-year.
>
|  | Solar, remote | Flexible gas, near town |
| --- | --- | --- |
| Yearly MWh | 219,000 | 438,000 |
| Sales pattern | 70% at $30, 30\% at $60 | Capture price $75 |
| Dependable MW | 10 | 90 |
| Wires, per MWh | $8 | $2 |
| Balancing, per MWh | $4 | $0 |
>
> Find each net cost per MWh. Which is the better addition?

> [!check]- Answer & Why  
> Solar capture price = 0.70 × 30 + 0.30 × 60 = **$39/MWh**. The simple average of $30 and $60 ($45) would be wrong.
>
> Availability value per MWh:
>
> - Solar: 10 × 60,000 ÷ 219,000 = $2.74
> - Gas: 90 × 60,000 ÷ 438,000 = $12.33
>
> Net cost = own + wires + balancing − energy value − availability value:
>
> - **Solar:** 70 + 8 + 4 − 39 − 2.74 = **+$40.26/MWh**
> - **Gas:** 70 + 2 + 0 − 75 − 12.33 = **−$15.33/MWh**
>
> A negative net cost means value exceeds cost. **Gas is the better addition under these figures.**
>
> **Limits:** pollution and fuel-price risk are not priced here and must be stated beside the result. A cheaper line, a different existing mix or much higher fuel prices could change the verdict.

> [!question] Problem 4: Keeping the standby plant  
> A standby plant needs $90,000 per MW-year for fixed and capital costs. Its running cost is $150/MWh and the price cap is $1,150/MWh. The system expects 40 tight hours a year. Assume the price hits the cap in those hours, the plant runs fully in them and it earns no margin otherwise.
>
> 1. What capacity payment closes the gap?
> 2. What happens if the cap falls to $650?
> 3. A 100 MW / 400 MWh battery is proposed as a replacement. The tight window can last 6 hours and needs 100 MW throughout. Is it a like-for-like replacement?

> [!check]- Answer & Why
>
> 1. Scarcity margin = (1,150 − 150) × 40 = $40,000. Required payment = **$50,000 per MW-year**.
> 2. Margin = (650 − 150) × 40 = $20,000. Required payment rises to **$70,000 per MW-year**.
> 3. **No.** Even fully charged, with all 400 MWh deliverable, it gives 100 MW for only 4 hours. Spread over 6 hours it gives about **66.7 MW**.
>
> **Why:** a lower cap moves cost recovery away from energy prices, and availability depends on duration as well as MW. A payment also does not guarantee performance, so the contract needs a performance test.

### Novel Transfer Challenge

> [!question] The ice plant that says it is a power plant  
> An island town's supply line is full every evening from 5 to 10 pm. A fishing-port ice plant in the town proposes an insulated ice store. It would make extra ice at midday and cut its demand in the evening.
>
> - It can avoid **40 MWh** each evening, spread as 8 MW over 5 hours.
> - To do so it must use **44 MWh** at midday.
> - Midday price is $20/MWh and local evening price is $120/MWh.
> - It works 200 days a year.
> - The store costs **$900,000 a year** (capital payment plus fixed cost).
> - The system pays $60,000 per dependable MW-year, and its contract counts daily shifting as availability.
>
> The plant generates nothing. Should the town support building it? State the verdict, and what would reverse it.

> [!check]- Answer & Why  
> **Treat it as storage.** Its "round-trip efficiency" is 40 ÷ 44, about 91%.
>
> **Running test**
>
> - Cycling floor = 20 × 44 ÷ 40 = **$22/MWh**, with no extra wear cost assumed.
> - The $120 evening price is well above it.
>
> **Building test**
>
> - Yearly avoided energy = 40 × 200 = 8,000 MWh.
> - Fixed cost per avoided MWh = 900,000 ÷ 8,000 = $112.50.
> - Building floor on energy alone = 22 + 112.50 = **$134.50/MWh**, above $120.
>
> **Add availability**
>
> - Energy margin = (120 − 22) × 8,000 = $784,000.
> - Availability payment = 8 MW × 60,000 = $480,000.
> - Total = $1,264,000, against $900,000. Surplus = **$364,000 a year**.
>
> These incomes **can be added here** because the same daily action earns both and the contract permits it. Compare Problem 2, where one use blocked the other.
>
> **Verdict:** support it, conditionally.
>
> **Reversal conditions**
>
> - With the availability payment, break-even evening price is **$74.50**. A line upgrade that pushes the local price below this would reverse the verdict.
> - Without the payment, $120 is not enough.
> - Many similar stores could raise the midday price, lower the evening price and move the tight window.
> - If the ice store cannot sustain 8 MW for all 5 hours, its dependable MW and payment must be cut.
>
> **Why this transfers:** value comes from moving demand in time at the constrained place. LCOE of generation does not apply, but the spread test, location, capacity value and limits on duration all do.
