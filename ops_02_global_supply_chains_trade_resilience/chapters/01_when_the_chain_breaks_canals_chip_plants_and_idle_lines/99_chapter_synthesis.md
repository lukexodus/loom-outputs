## Chapter 1 Synthesis: When the Chain Breaks: Canals, Chip Plants, and Idle Lines

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Canal blockage"] --> Q["Queue at the chokepoint"]
    Q --> B["Reopening: bunched arrivals"]
    B --> SC{"Enough spare capacity?"}
    SC -->|"Little or none"| BL["Backlog lingers or a new queue forms"]
    SC -->|"Plenty"| CL["Backlog clears quickly"]

    A --> R["Reroute the long way"]
    R --> RT["Longer round trip"]
    RT --> SH["More ships needed, or fewer departures"]
    SH --> FR["Pressure on freight rates and other lanes"]

    F["Fire at a sole or shared supplier"] --> RL["Recovery time plus stacked lead time"]
    C["Cancelled chip order"] --> CR["Slot reassigned, reorder joins a queue"]
    CR --> RL

    Q --> W["Longer wait for parts"]
    BL --> W
    RT --> W
    SH --> W
    RL --> W

    V["Sub-tier visibility"] --> D["Shorter detection lag"]
    D --> E["Earlier response, more alternatives"]
    E -->|"can shorten"| W

    W --> X{"Wait longer than days of cover?"}
    X -->|"Yes"| STOP["Line slows or stops"]
    X -->|"No"| OK["Buffer absorbs the shock"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A: Lead time** vs **B: Days of cover** | "How long until new goods are ready to use?" | "How long can we keep going on current stock?" | Reordering only when stock is nearly gone |
| **A: Detection lag** vs **B: Response lag** | "How long until we knew it was serious?" | "Once we knew, how long until parts arrived?" | Buying better alerts when the real delay is production |
| **A: Chokepoint** vs **B: Single sourcing** | "Do many flows share one narrow point?" | "Does one part come from one supplier?" | Adding suppliers who all use the same route or upstream plant |
| **A: Backlog stops growing** vs **B: Backlog shrinks** | Capacity equals new demand | Capacity exceeds new demand | Declaring recovery while the queue is unchanged |
| **A: More ships** vs **B: Fewer departures** | A longer loop, and extra ships are available to keep the schedule | A longer loop with the same fleet | Assuming a detour only adds transit time |
| **A: Downstream disruption** vs **B: Freight-rate spillover** | "Who is waiting for the delayed cargo?" | "Who pays more because ships and cargo shifted?" | Thinking an unaffected lane is fully insulated |

### Interleaved Practice Set

> [!question] 1. Wait or go around?  
> A factory uses 200 motors a day and has 3,600 in stock. Its next shipment is due in 12 days, and nothing else is coming. A canal on the route closes. Waiting is estimated to add 9 days (closure plus queue). Diverting now adds 10 days. Which is better, and does either keep the line running?

> [!check]- Answer & Why
>
> - Days of cover: 3,600 ÷ 200 = **18 days**.
> - Wait: arrival on day 21, leaving a **3-day gap** (600 motors).
> - Divert: arrival on day 22, leaving a **4-day gap** (800 motors).
>
> Waiting is slightly better **on this estimate**, but neither keeps the line running at full rate. The factory should look for at least 600 motors elsewhere or slow production early. If the closure and queue could add more than 10 days, diverting becomes the better choice.

> [!question] 2. The missing ships  
> A weekly service has a 70-day round trip. A detour raises it to 91 days, and the operator has only 11 ships of similar size. What happens to the schedule? Why might a shipper on a different lane care?

> [!check]- Answer & Why
>
> - Before: 70 ÷ 7 = **10 ships**.
> - Needed now: 91 ÷ 7 = **13 ships**.
> - With 11 ships: 91 ÷ 11 ≈ **one sailing every 8.3 days**, or about 15% less space per week at the same speed.
>
> Importers may face longer waits and need more cover. If the operator pulls ships from another lane, or cargo switches routes, that other lane can face upward price pressure. The model gives the direction, not the exact rate.

> [!question] 3. Two suppliers, one fire  
> A carmaker buys a controller from two suppliers. Both rely on the same chip plant, which burns. The carmaker has 30 days of cover and learns the fire is serious on day 10. A replacement route needs 14 days in a queue, 40 days of chip production, 10 days of assembly and testing, and 6 days of shipping, all in sequence. How long is the gap? What if detection had taken only 1 day?

> [!check]- Answer & Why
>
> - Response lag: 14 + 40 + 10 + 6 = **70 days**.
> - Replacement arrives on day 10 + 70 = **day 80**, so the gap is **50 days**.
> - With 1-day detection, it arrives on day 71, so the gap is **41 days** (assuming the same queue).
>
> Earlier detection helps, but it cannot remove the stacked production time. The two direct suppliers were not independent because they shared an upstream source.

> [!question] 4. Same math, different queue  
> After a reopening, a port has 60 ships waiting. It can handle 25 a day while 20 new ships arrive daily. Separately, a chip maker has a 60,000-chip backlog, makes 100,000 a week, and receives 100,000 in new orders a week. When does each backlog clear?

> [!check]- Answer & Why
>
> - Port: spare capacity is 25 − 20 = 5 ships a day, so 60 ÷ 5 = **12 days**.
> - Chip maker: spare capacity is zero, so the backlog **never clears** under these conditions.
>
> To clear it in 12 weeks, the chip maker would need 5,000 chips a week of spare capacity, through more output or fewer new orders. Total capacity alone does not tell you the recovery time.

### Novel Transfer Challenge

> [!question] The hospital's saline  
> A hospital uses 400 bags of saline a day and has 4,800 bags. It buys from two distributors. On day 0, a flood shuts the one factory that fills bags for both. The hospital learns this is serious on day 4 and immediately does three things:
>
> - Cuts use to 300 bags a day.
> - Orders from an overseas maker **by air**: 7 days in a queue, 10 days of production, 3 days of transport. This supplies only 150 bags a day.
> - Orders from the same maker **by sea**: 7 days in a queue, 10 days of production, 30 days of transport. This restores the full 300 bags a day.
>
> Assume nothing else is in transit.
>
> 1. When does the stock run out?
> 2. How many bags is the hospital short before the sea supply arrives?
> 3. A canal blockage then forces the sea cargo onto a detour that adds 12 days. What changes?

> [!check]- Answer & Why  
> **1. Stock runs out around day 15.**  
> By day 4 it has used 1,600 bags, leaving 3,200. At 300 a day, that lasts about 10.7 more days.
>
> **2. It is short 6,850 bags.**
>
> - Air supply starts on day 4 + 20 = **day 24**.
> - Sea supply starts on day 4 + 47 = **day 51**.
> - Days 4 to 24: need 6,000, have 3,200, so short **2,800**.
> - Days 24 to 51: short 150 a day for 27 days, or **4,050**.
>
> **3. The shortfall grows by 1,800 bags, to 8,650.**  
> Sea supply moves to day 63, adding 12 days × 150 bags. The hospital should seek more air volume, another independent source, or further safe conservation. Air space may also become tighter or costlier as cargo switches from sea.
>
> **Why it matters:** the hospital had two distributors but one shared source. Air bought time without closing the whole gap. Follow the same chain each time: **trigger, delay, buffer, recovery**.
