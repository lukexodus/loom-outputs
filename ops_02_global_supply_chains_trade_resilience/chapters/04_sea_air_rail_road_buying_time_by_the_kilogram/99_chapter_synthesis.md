## Chapter 4 Synthesis: Sea, Air, Rail, Road: Buying Time by the Kilogram

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Need date and deadline"] --> B["Modes that can meet it, door to door"]
    C["Packed weight and volume"] --> D["Chargeable weight"]
    D --> E["Freight bill for each mode"]
    E --> F["Air premium per actual kg"]
    B --> G["Door-to-door days saved"]
    F --> H["Break-even value per kg"]
    G --> H
    I["Carrying rate"] --> H
    H --> J["Routine mode choice"]
    K["Goods value per actual kg"] --> J
    B --> L["Transit-time variability"]
    L --> M["Planning days and buffer stock"]
    J --> N["Total cost: freight, carrying, rescue"]
    M --> N
    O["Shared chokepoint"] --> P["Disruption"]
    P --> Q["Gap from stock-out to usable arrival"]
    M --> Q
    Q --> R{"Compare wait, reroute, air-bridge"}
    D --> R
    S["Lost margin and penalties"] --> R
```

Read it as three questions:

1. **What does the move cost?** Space or scale sets the bill.
2. **Is speed or predictability worth paying for?** Compare value per kg, then add the cost of lateness.
3. **What if it breaks?** Size the response to the gap.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Actual vs. volumetric weight** | The cargo is dense, so scale weight is larger | The cargo is bulky, so volumetric weight is larger | Underestimating the bill |
| **Value per kg vs. total shipment value** | Choosing a mode with the break-even test | Judging how much money is at stake | Flying a large but low-density-value order |
| **Break-even value vs. gap test** | Planning a routine mode choice | Responding to a looming stockout | Ignoring lost margin in a crisis |
| **Average transit vs. planning days** | Describing typical performance, or estimating average goods in transit | Deciding when to order and how much buffer to hold | Stock runs out on late shipments |
| **Schedule reliability vs. transit-time variability** | Asking how often vessels arrive on time | Asking how widely your door-to-door times spread | Missing how late the late ones are |
| **Original due date vs. stock-out date** | Tracking the carrier's delay | Sizing the shortage | Flying units for days already covered |
| **FCL vs. LCL** | Volume justifies renting the whole box | A shared box is cheaper and extra handling is acceptable | Paying for empty space, or overlooking handling time and fees |
| **Different suppliers vs. different routes** | Protecting against one factory failing | Protecting against one port or passage closing | Both "backups" stop together |

### Interleaved Practice Set

Assume all figures are illustrative. Try each one before opening the answer.

> [!question] Problem 1: The 21-day shortcut  
> Goods are worth USD 200 per actual kg. The carrying rate is 30% per year. Air costs USD 4 more per actual kg.
>
> Sea takes 2 days for pickup, 4 days waiting at port, 22 days sailing and 5 days for clearance and delivery. Air takes 7 days door to door.
>
> A colleague says, "Flying saves 21 days, so stay with sea." Are they right? Assume both modes meet the deadline.

> [!check]- Answer & Why  
> **No.** They compared 22 sailing days with about 1 flying day.
>
> - Door-to-door sea time is 2 + 4 + 22 + 5 = 33 days.
> - Days saved are 33 − 7 = **26**.
> - The break-even value is (365 × 4) ÷ (0.30 × 26) ≈ **USD 187 per kg**.
>
> The goods are worth USD 200 per kg, so **air wins** in this cost ledger. With 21 days, the threshold would be about USD 232 and the decision would wrongly flip to sea.
>
> The margin is small, so check the estimates and each mode's variability before committing.

> [!question] Problem 2: The expensive cartons  
> A USD 40,000 order weighs 200 kg and fills 1.8 m³. Air costs USD 5 per chargeable kg, using a divisor of 6,000 cm³/kg. Sea LCL costs USD 300 in total.
>
> Both prices are all-in and door to door. Air saves 30 days, the carrying rate is 25%, and both meet the deadline with the same buffer. Which mode do you choose?

> [!check]- Answer & Why  
> **Choose sea.**
>
> - Volumetric weight is 1.8 × 1,000,000 ÷ 6,000 = **300 kg**, which exceeds the 200 kg actual weight.
> - The air bill is 300 × 5 = USD 1,500.
> - The premium is 1,500 − 300 = USD 1,200, or **USD 6 per actual kg**.
> - The break-even value is (365 × 6) ÷ (0.25 × 30) = **USD 292 per kg**.
> - The goods are worth 40,000 ÷ 200 = **USD 200 per kg**.
>
> The value is below the threshold. USD 40,000 sounds large, but the total does not decide the mode here.

> [!question] Problem 3: "Fly a thousand"  
> You hold 600 units and use 50 per day. The delayed sea shipment will be usable in 20 days. Each lost unit of production costs USD 30 in margin, with no recovery.
>
> The supplier can air-ship units that arrive in 5 days. A carton holds 20 units, weighs 16 kg and fills 0.15 m³. The divisor is 6,000. Air costs USD 6 per chargeable kg plus a USD 500 fixed fee. Count freight and fee as the only added costs.
>
> Your manager says, "Fly 1,000." What do you recommend?

> [!check]- Answer & Why  
> **Fly 400 units.**
>
> - Stock lasts 600 ÷ 50 = 12 days, so air arrives in time.
> - The gap is 20 − 12 = 8 days, or **400 units**, which is 20 cartons.
> - Each carton's volumetric weight is 25 kg, which exceeds its 16 kg actual weight.
> - The cost is (20 × 25 × 6) + 500 = **USD 3,500**.
> - The margin protected is 400 × 30 = **USD 12,000**.
> - The net benefit is **USD 8,500**.
>
> The other 600 units would add USD 4,500 in freight and prevent no shortage during this gap.

> [!question] Problem 4: The faster lane  
> You use 20 units per day, each worth USD 50. The carrying rate is 25%.
>
| Lane | Average transit | Days covering 95% of shipments | Extra freight per year |
| --- | --- | --- | --- |
| A | 30 days | 45 days | None |
| B | 33 days | 37 days | USD 1,200 |
>
> Which lane looks cheaper? Assume steady demand, and that the supplier owns the goods until arrival.

> [!check]- Answer & Why  
> **Lane B**, despite being slower on average and charging more freight.
>
> - Planning for A takes 45 − 37 = 8 more days of cover.
> - That is 8 × 20 = 160 extra units, worth USD 8,000.
> - Carrying them costs 8,000 × 0.25 = **USD 2,000 per year**.
> - B costs USD 1,200 more in freight, so it comes out **USD 800 per year ahead**.
>
> Both lanes still have 5% of shipments beyond the planning days. Ask how late those are and what rescuing them costs.

### Novel Transfer Challenge

> [!question] The island solar installer  
> Your crews install 5 home solar systems per day. Each system needs one inverter and one rail set, and earns USD 600 in margin. If work stops, 40% of the affected jobs can be recovered later at no extra cost.
>
> You have 30 inverters and 80 rail sets. A port closure means your sea shipment of both will be usable in 14 days.
>
> - A second inverter supplier offers a sea order, but it passes through the same port.
> - Inverters can be flown in, arriving in 4 days. Each packed inverter weighs 20 kg and fills 0.06 m³.
> - Air uses a divisor of 6,000 and costs USD 7 per chargeable kg, plus a USD 400 fixed fee.
>
> **a)** What do you do now?  
> **b)** What changes if the sea shipment slips to day 20?

> [!check]- Answer & Why  
> **a) Air-bridge 40 inverters, and no rail sets.**
>
> - Inverters last 6 days and rail sets last 16 days.
> - The inverter gap is 14 − 6 = 8 days, or **40 units**.
> - Volumetric weight is 10 kg per inverter, so the **20 kg actual weight** sets the bill.
> - The cost is (40 × 20 × 7) + 400 = **USD 6,000**.
> - Lost margin per stopped day is 5 × 600 × 60% = USD 1,800.
> - The loss avoided is 8 × 1,800 = **USD 14,400**, for a net benefit of **USD 8,400**.
>
> The second supplier is not a dependable fix because it shares the closed port.
>
> **b) Both parts now matter.**
>
> - The inverter gap grows to 14 days, or **70 units**.
> - Rail sets run out after day 16, leaving a 4-day gap, or **20 sets**.
> - Flying inverters for days 17 to 20 is useless without the matching rails.
>
> Price the rail sets' chargeable weight and lead time, then test the extra 4 days using **both** parts' air costs. Also check whether a reroute could deliver sooner or for less.
>
> Set the decision point early enough that rail sets can still arrive before day 16.
