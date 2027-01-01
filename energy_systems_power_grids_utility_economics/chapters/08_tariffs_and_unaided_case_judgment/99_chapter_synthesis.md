## Chapter 8 Synthesis: Tariffs and Unaided Case Judgment

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    N["System needs: energy, peak capacity, lines, stability"] --> I["Investment and operating cost"]
    I --> RB["Rate base and expenses"]
    RB --> RR["Allowed revenue requirement"]
    RR --> T["Tariff: fixed, kWh, kW and time-based prices"]
    T --> B["Bills by customer group"]
    T --> BH["Behaviour: shift, save, add solar or storage"]
    BH --> LS["Load shape: how much and when"]
    LS --> PK["Draw in tight hours"]
    PK --> N
    BH --> COL["Actual collections"]
    COL --> RS["Rate reset or decoupling"]
    RS --> T
    P["Generation or storage claim"] --> CT["Claim test: MW, MWh, hours, losses, cost, alternative"]
    LS --> CT
    CT --> I
    F["Failure evidence"] --> CF["Counterfactual defense test"]
    CF --> I
    RB -->|"return earned"| BIAS["Possible preference for building"]
    BIAS --> I
```

Read the loop from price to behaviour to peak to investment and back to price. Every case in this chapter enters that loop at a different point.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **kW (MW)** vs **kWh (MWh)** | Asking how much at once | Asking how much in total | A battery looks big enough but runs out mid-peak |
| **Revenue requirement** vs **tariff** | Asking how much may be collected | Asking how it is collected and from whom | A new price design is mistaken for a change in total cost |
| **Share of system peak** vs **billed demand** | Allocating cost between classes | Calculating what customers are charged for kW | Class revenue comes out wrong |
| **Time-of-use** vs **dynamic rate** | Prices are fixed in advance by clock block | Prices respond to actual conditions | A fixed schedule is assumed to catch an unusual peak |
| **Price signal** vs **demand response** | Describing what a tariff encourages | Describing a deliberate change in use, price-led or agreed | Hoped-for behaviour is counted as dependable |
| **Bill reduction (B)** vs **avoided cost (A)** | Asking what the solar owner saves | Asking what the system saves | The cost shift is missed or overstated |
| **Levelized cost** vs **system value** | Comparing cost per MWh under stated assumptions | Asking what that power is worth at that time and place | Cheap midday energy is treated as evening supply |
| **Before reset** vs **after reset** | Rates are unchanged, so the utility bears the gap (without decoupling) | New rates apply, so customers bear it | The wrong party is named as paying |
| **Possible** vs **pays** vs **best** | Testing physics, then money | Comparing with alternatives | A working technology is approved without being the right choice |

### Interleaved Practice Set

> [!question] Problem 1: The same amount, a different winner  
> Two shops each use 6,000 kWh a month. The Night Shop's highest draw is 40 kW at 3 a.m., and it draws 5 kW at most from 5 to 9 p.m. The Evening Shop's highest draw is 20 kW, at 7 p.m. The local network is tightest from 5 to 9 p.m.
>
> The current tariff is $0.10 per kWh plus $12 per kW of monthly maximum draw.
>
> 1. What does each shop pay?
> 2. The kW charge is changed to apply only to the 5 to 9 p.m. maximum. What price per kW collects the same total from these two shops, assuming usage does not change?
> 3. Who gains, and who loses?

> [!check]- Answer & Why  
> **1. Current bills**
>
> - Night Shop: $600 + (40 × $12) = **$1,080**
> - Evening Shop: $600 + (20 × $12) = **$840**
>
> **2. New price**  
> Demand revenue today is $480 + $240 = $720. The new billed demand is 5 + 20 = 25 kW. So the price is $720 / 25 = **$28.80 per kW**.
>
> **3. New bills**
>
> - Night Shop: $600 + (5 × $28.80) = **$744**, a gain of $336
> - Evening Shop: $600 + (20 × $28.80) = **$1,176**, a loss of $336
>
> The total stays at $1,920. The amount is unchanged, but the way of collecting it has moved money between customers.
>
> The new design follows cost causation more closely. It lowers future cost only if the Evening Shop can and does reduce its draw in tight hours. If it does, collections fall below forecast until a reset or decoupling corrects them.

> [!question] Problem 2: "The battery replaces the upgrade"  
> A line can carry 50 MW. On the design day, demand exceeds that limit by 4, 8, 10 and 6 MW in four successive evening hours. A proposal says a battery delivering 10 MW and 20 MWh makes a line upgrade unnecessary. Its round-trip efficiency is 80%.
>
> Judge the claim. Then say what demand response would have to do to rescue it.

> [!check]- Answer & Why  
> **Power:** 10 MW covers the largest excess of 10 MW, with nothing to spare.
>
> **Energy:** the excess totals 4 + 8 + 10 + 6 = **28 MWh**. The battery delivers 20 MWh, so it is **8 MWh short**. The claim fails as stated.
>
> **Charging:** delivering 20 MWh takes 20 / 0.8 = **25 MWh** of charging. You still need to show that the line has spare room to supply it before the next peak.
>
> **Rescue:** demand response that cuts a dependable 2 MW in each of the four hours removes 8 MWh. The remaining excesses are 2, 6, 8 and 4 MW, totalling 20 MWh.
>
> **Verdict:** Physically, the battery alone cannot do the job. Economically, not yet judged. The claim could hold with dependable demand response, the battery fully charged and no capacity reserved for other uses. I still need longer and hotter days, load growth, outage risk, and the costs of both options. The rescue leaves no energy margin.

> [!question] Problem 3: The solar reset  
> A class has 1,000 identical homes, each using 7,200 kWh a year. It must supply $1,200,000. The fixed charge is $10 a month, and the rest comes from a price of $0.15 per kWh.
>
> Then 200 homes add solar under net metering. Each cuts its billed use by 4,000 kWh a year. Each avoided kWh saves the system $0.06, and that saving lowers the revenue requirement.
>
> 1. What is the utility's gap before the reset, ignoring the avoided cost saving?
> 2. What is the new kWh price after the reset?
> 3. How much more do the 800 non-solar homes pay in total?

> [!check]- Answer & Why  
> **1. Gap before reset**  
> Billed use falls by 200 × 4,000 = 800,000 kWh. Revenue falls by 800,000 × $0.15 = **$120,000**. Without decoupling, the utility bears this until rates change. Any cost it actually avoids in that period offsets part of the gap.
>
> **2. New price**
>
> - New requirement: $1,200,000 − (800,000 × $0.06) = $1,152,000
> - Fixed revenue: 1,000 × $10 × 12 = $120,000
> - New billed use: 7,200,000 − 800,000 = 6,400,000 kWh
> - New price: ($1,152,000 − $120,000) / 6,400,000 = **$0.16125 per kWh**
>
> **3. Non-solar homes**  
> Each pays 7,200 × $0.01125 = $81 more a year. Together they pay **$64,800** more.
>
> The cost shift formula gives 200 × ($600 − $240) = $72,000. The difference of $7,200 is paid by the solar homes themselves, through the higher price on the kWh they still buy.
>
> If solar output arrived in the tight hours and deferred equipment, the avoided cost would be higher and the shift smaller.

> [!question] Problem 4: A fix with a price tag  
> After a blackout, a report finds that voltage rose, some generators tripped on overvoltage, and voltage then rose further. The utility says, "$200 million of batteries would have prevented this." The batteries would earn an 8% return and be depreciated evenly over 20 years.
>
> What do you conclude about the claim, and what is the approximate first-year cost to customers?

> [!check]- Answer & Why  
> **The claim cannot yet be judged.** The failed link is voltage control. The claim does not say whether the batteries would be set to absorb reactive power, how much they could absorb, how fast, or where they would sit. A battery's MWh rating answers none of these.
>
> **Compare cheaper options first:** check whether existing generators met their voltage control duties, whether control settings can change, and whether trip settings can safely be adjusted.
>
> **First-year cost:** return of $200M × 8\% = $16M, plus depreciation of $200M / 20 = $10M, for about **$26M**. This leaves out taxes and operating costs. It is a first-year figure, so do not compare it directly with a level annual cost.
>
> **Incentive:** the investment enlarges the rate base, so the owner may prefer it to a settings change. That is a reason to check the evidence, not proof that the proposal is wrong.

### Novel Transfer Challenge

> [!question] A very large new customer  
> A data centre wants to connect. It forecasts a steady 100 MW. Serving it needs network investment that adds $18 million a year to the revenue requirement. Its only proposed network charge is $10 per kW of monthly demand. It also offers to cut 30 MW during tight hours by running its backup generators.
>
> 1. At the forecast load, does its charge cover the added cost? What if demand reaches only 60 MW?
> 2. What charge would break even in each case?
> 3. Should the 30 MW offer reduce the size of the build?
> 4. Write a short trade-off memo: your choice, what it sacrifices, and what would change your mind.

> [!check]- Answer & Why  
> **1. Coverage**
>
> - At 100 MW: 100,000 kW × $10 × 12 = $12M, leaving **$6M a year** uncovered.
> - At 60 MW: 60,000 kW × $10 × 12 = $7.2M, leaving **$10.8M a year** uncovered.
>
> After a reset, other customers would likely pay the gap. Before it, the utility would, unless decoupling or another mechanism applies.
>
> **2. Break-even charge**
>
> - At 100 MW: $18M / (100,000 × 12) = **$15 per kW-month**
> - At 60 MW: $18M / (60,000 × 12) = **$25 per kW-month**
>
> A new large customer does not always raise others' bills. If it pays more than the cost it causes, their bills can fall.
>
> **3. The flexibility offer**  
> Only if the cut is contractually firm, available in the hours that size the equipment, and able to last as long as the tight period. A 4-hour event at 30 MW needs 120 MWh of on-site energy, through fuel or storage. You also need permit limits on generator running hours, emissions, starting reliability, and whether the line can actually be built smaller.
>
> **4. Sample memo**
>
> - **Decision:** whether to approve the connection and its tariff.
> - **Findings:** the proposed charge under-collects, and the load forecast is uncertain.
> - **Conflict:** connecting quickly versus protecting existing customers.
> - **Choice:** approve only with a charge of at least $15 per kW-month, a minimum payment that covers the $18M even at low load, exit fees, and tested curtailment terms.
> - **Sacrifice:** the data centre faces higher costs and may delay or go elsewhere.
> - **Flip condition:** I would accept a lower charge if evidence showed firm flexibility cuts the added annual cost to what that charge recovers. At $10 and full load, that means $12M or less.
>
> **Why this needs several lenses:** MW sizes the line, MWh tests the flexibility offer, the tariff decides who pays, the rate base shows who earns, and reliability evidence decides whether the promised cut can be counted.
