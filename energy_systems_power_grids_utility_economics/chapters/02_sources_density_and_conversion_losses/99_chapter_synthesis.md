## Chapter 2 Synthesis: Sources, Density and Conversion Losses

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Primary energy source"] -->|"fuel heat"| H["Heat engine: steam or gas turbine"]
    P -->|"moving water or wind"| T["Turbine without a heat engine"]
    P -->|"sunlight"| S["Solar panel and inverter"]

    C["Carnot ceiling: 1 - Tc/Th"] -.->|"limits"| H
    H --> R["Rejected heat, handled by cooling"]

    H --> G["Electricity leaving the plant"]
    T --> G
    S --> G

    N["Nameplate MW: a rate"] -->|"x 8,760 x capacity factor"| E["Yearly MWh: an amount"]
    G --> E

    E -->|"divide by efficiency"| F["Source energy needed"]
    F -->|"divide by energy per kg"| M["Fuel mass"]
    M -->|"energy per liter sets bulk"| L["Tanks and delivery"]

    E -->|"average MW / land power density"| PL["Plant land"]
    M -->|"mining and supply"| FL["Fuel-chain land"]
    PL --> TL["Total footprint"]
    FL --> TL

    G -->|"multiply fractions kept"| D["Electricity at the meter"]
    G --> ST["Storage: convert, hold, convert back"]
    ST --> D
    D -.->|"yearly totals cannot answer"| Q["Is power available at this hour?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if swapped |
| --- | --- | --- | --- |
| **A:** MW / **B:** MWh | Asking how fast, at one moment | Asking how much, over a period | Treating a plant's size as its output |
| **A:** Capacity factor / **B:** Efficiency | Comparing actual output with full-time output at rating | Comparing useful output with energy input | Calling a 20% CF solar farm "20% efficient" |
| **A:** Energy per kg / **B:** Energy per liter | Weight limits you | Space limits you | Picking a light fuel that needs huge tanks |
| **A:** Efficiency / **B:** Heat rate | You want the fraction converted (higher is better) | You want fuel heat per kWh (lower is better) | Preferring the plant that burns more fuel |
| **A:** Carnot ceiling / **B:** Actual efficiency | Testing whether a heat-engine claim is possible | Calculating real fuel use | Budgeting fuel as if the plant were ideal |
| **A:** Percentage points / **B:** Relative percent | Stating the gap between two percentages | Stating the change as a share of the starting value | Misjudging which upgrade saves more |
| **A:** Plant land / **B:** Total footprint | Asking what fits on the site | Asking what the whole supply chain occupies | Calling a compact station "low land" without counting fuel |
| **A:** Yearly energy / **B:** Hourly availability | Sizing fuel and annual supply | Checking whether demand is met at 7 p.m. | Replacing evening supply with midday output |

### Interleaved Practice Set

> [!question] Problem 1: The bigger plant  
> A mayor says: "The 100 MW solar farm is 2.5 times the size of the 40 MW gas plant, so it can replace it with energy to spare." Assume CF is 18% for solar and 60% for gas, and the solar farm yields 6 W/m². Check the claim, and estimate the solar land area.

> [!check]- Answer & Why
>
> - Solar: 100 × 8,760 × 0.18 = **157,680 MWh**
> - Gas: 40 × 8,760 × 0.60 = **210,240 MWh**
> - Solar land: average output is 18 MW, and 6 W/m² is 6 MW/km², so about **3 km²**
>
> The claim is false. The solar farm has 2.5 times the rating but delivers only 75% as much energy. It also produces essentially nothing after dark, so even equal yearly MWh would not make it a replacement. The 3 km² excludes transmission corridors and manufacturing supply chains, so state the boundary when comparing it with gas, and count the gas fuel chain too.

> [!question] Problem 2: Three claims about one boiler  
> A steam plant has a heat rate of 9,475 Btu/kWh, steam at 540 °C and cooling water at 27 °C. A vendor offers (a) a retrofit to 70% efficiency at the same temperatures, or (b) a retrofit to a heat rate of 8,500. A third person says warmer summer water at 37 °C "makes no difference." Judge all three, and find the rejected heat per kWh today.

> [!check]- Answer & Why  
> Current efficiency is 3,412 ÷ 9,475 = **36%**. Each kWh of electricity needs about 2.78 kWh of fuel heat, so roughly **1.78 kWh** leaves as heat.
>
> The ceiling is 1 − 300/813 = **63%**.
>
> - (a) is **impossible**, because 70% exceeds the ceiling.
> - (b) means 3,412 ÷ 8,500 = **40%**. It passes the physics test, but that does not prove the vendor can deliver it. Check that both heat rates use the same basis.
> - The warm-water claim is wrong in direction. The ceiling falls to 1 − 310/813 = about **62%**, and real output tends to drop too.

> [!question] Problem 3: Which point is worth more?  
> A household uses 200 kWh a month at the meter. The coal plant keeps 35% of the fuel energy, and delivery keeps 90% of the plant's electricity. Assume coal holds 24 MJ/kg. How much coal is that per month? Which saves more coal: one extra percentage point at the plant, or one in delivery?

> [!check]- Answer & Why  
> End-to-end efficiency is 0.35 × 0.90 = 0.315. Fuel heat is 200 ÷ 0.315 = 635 kWh, or about 2,286 MJ. That is about **95 kg of coal**.
>
| Change | End-to-end | Coal per month | Saved |
| --- | --- | --- | --- |
| Plant 35% → 36% | 0.324 | 92.6 kg | about 2.6 kg |
| Delivery 90% → 91% | 0.3185 | 94.2 kg | about 1.0 kg |
>
> The plant point wins. One point on 35 is a relative gain of about 2.9%, while one point on 90 is about 1.1%. This ranks fuel savings only, not which upgrade is cheaper.

> [!question] Problem 4: Sunshine for the evening  
> A town wants **100 MWh delivered** each evening from pumped water raised 300 m, filled by solar. Assume generation from the raised water keeps 90%, the full round trip keeps 80%, and solar CF averages 20%. Find the water volume and the solar rating needed. Does the Carnot limit apply?

> [!check]- Answer & Why
>
> - Energy to hold uphill: 100 ÷ 0.90 = 111 MWh, or 4.0 × 10¹¹ J
> - Water mass: 4.0 × 10¹¹ ÷ (9.8 × 300) ≈ 1.36 × 10⁸ kg, about **136,000 m³**
> - Solar energy needed: 100 ÷ 0.80 = 125 MWh a day
> - Solar rating: 125 ÷ (24 × 0.20) ≈ **26 MW**
>
> Carnot does **not** apply, because neither solar panels nor water turbines are heat engines. The losses are still real. The 26 MW figure works only on average, so cloudy stretches need a larger array, extra stored water or backup.

### Novel Transfer Challenge

> [!question] Power from a warm ocean  
> An island is offered a floating plant that runs a heat engine between warm surface water (27 °C) and cold deep water (5 °C). The brochure says:
>
> - Net rating 10 MW, CF 80%
> - Thermal efficiency 9%
> - "There is no fuel, so efficiency hardly matters."
> - "It can fully replace our diesel station."
>
> The diesel station supplies 60,000 MWh a year, and the island's evening peak is 12 MW. Audit the proposal and give a verdict.

> [!check]- Answer & Why  
> **Yearly energy:** 10 × 8,760 × 0.80 = **70,080 MWh**. This exceeds 60,000 MWh, so the yearly ledger passes if the CF claim holds.
>
> **The hour that matters:** 10 MW cannot meet a 12 MW peak. At least **2 MW** must come from elsewhere, and all of it when the plant is down.
>
> **Physical limit:** 1 − 278/300 = **7.3%**. A claimed 9% is impossible at these temperatures, and a real net figure must be lower still, especially with pumping to power.
>
> **Why efficiency still matters:** suppose the real figure were 3% (an assumption for illustration). Making 10 MW would take about **333 MW** of heat from the warm water and reject about **323 MW** to the cold side. Free heat still has to be moved, so low efficiency means large pipes, pumps and heat exchangers.
>
> **Footprint:** a small platform is not the whole boundary. Ask about pipes, the undersea cable and the affected water.
>
> **Verdict:** reject the proposal as written. The efficiency claim breaks a physical limit, and full replacement fails on peak power. A revised offer could still be worth studying if it shows a credible net efficiency, supports the 80% CF and covers the peak and outages with other capacity.
