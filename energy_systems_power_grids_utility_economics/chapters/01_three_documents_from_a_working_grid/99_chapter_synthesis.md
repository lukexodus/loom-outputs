## Chapter 1 Synthesis: Three Documents From a Working Grid

The three documents each answer a different question. The **timeline** asks what happened, the **chart** asks what must happen hour by hour, and the **filing** asks who pays. One physical grid and one set of roles sit underneath all three.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph GRID["The shared network"]
        GEN["Generation"] --> WIRES["Transmission and distribution"]
        WIRES --> LOAD["Load"]
        LOAD -->|"load plus losses must be met"| GEN
    end

    subgraph BLACKOUT["Timeline: when a path is lost"]
        TRIP["A line disconnects"] --> SHIFT["Flow shifts to other lines"]
        SHIFT --> HEAT["More current, more heat, more sag"]
        HEAT --> MORE["Further trips more likely"]
        MORE --> TRIP
        INFO["Lost information"] --> DELAY["Delayed action"]
        DELAY --> MORE
    end

    subgraph DUCK["Chart: a day with solar"]
        SOLAR["Strong midday solar"] --> NET["Low net load"]
        NET --> CURT["Curtailment at the floor"]
        SUNSET["Sunset"] --> RAMP["Steep evening ramp"]
        CURT -.->|"some surplus may be stored"| BATT["Batteries, limited in GW and GWh"]
        BATT -.->|"helps cover"| RAMP
    end

    subgraph MONEY["Filing: who pays"]
        FILE["Utility files a rate case"] --> REVIEW["Others examine it"]
        REVIEW --> DECIDE["Commission decides"]
        DECIDE --> BILL["Bills change or do not"]
    end

    WIRES --> TRIP
    LOAD --> NET
    RAMP -->|"other supply must respond"| GEN
    WIRES -.->|"new equipment may be requested"| FILE
    BATT -.->|"cost may be requested, if utility owned"| FILE
    OP["Operator directs"] --> GEN
    OP --> WIRES
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Trigger** vs **contributing condition** | Naming the event that set *this* chain moving | Naming what was already true that made it worse | You fix the last spark and leave the weakness in place |
| **Order in time** vs **cause** | Listing what happened first | Showing that one event changed the next | "It came first, so it caused it" |
| **Disconnection** vs **blackout** | Equipment takes something out of service | Customers lose power | You assume every trip spreads, ignoring redundancy |
| **Demand** vs **net load** | Asking how much customers use (check how rooftop solar is counted) | Asking what remains after wind and solar used | You plan the evening from the wrong curve |
| **Curtailment** vs **storage charging** | Possible output goes unused | Surplus is kept for later | You count lost energy as if it were available tonight |
| **GW** vs **GWh** | Asking how fast power flows | Asking how much energy is delivered or held | A battery looks big enough but fills early or cannot discharge fast enough |
| **Requested** vs **approved** | The utility has filed | The commission has decided | You report a proposal as a price change |
| **Requested revenue** vs **profit** | Total yearly money asked for | The earnings part within it | You treat the whole increase as investor gain |
| **Overall percent** vs **bill impact** | Describing the total change | Describing one customer at a stated usage | Low-use households' increase gets understated |
| **Operator** vs **owner** | Asking who directs equipment in real time | Asking who holds and maintains it | Blame or repair duty goes to the wrong party |
| **Job** vs **company** | Asking what function is performed | Asking which firm performs it | You assume one firm can only do one job |

### Interleaved Practice Set

The numbers and events below are invented for practice.

> [!question] Problem 1: The noon surplus and the small battery  
> At noon, demand is 20 GW, wind supplies 2 GW, and 16 GW of solar is available. Net load cannot go below a 5 GW floor. The surplus lasts 3 hours at a steady rate. A battery can charge at up to 2 GW and hold 4 GWh. Ignore losses and exports.
>
> How much energy is curtailed over the 3 hours? Who decides moment to moment how the grid absorbs this, and does that person or body need to own the battery?

> [!check]- Answer & Why
>
> - Without curtailment, net load would be $20 - 2 - 16 = 2$ GW. The floor is 5 GW, so the surplus is **3 GW**.
> - Over 3 hours, the surplus energy is $3 \times 3 = 9$ GWh.
> - The battery charges at 2 GW and is **full after 2 hours**, holding 4 GWh.
> - Curtailment is $9 - 4 = $ **5 GWh**.
>
> The **operator** directs real-time balancing and does not need to own the battery. The battery's GW limit leaves 1 GW unused from the start, and its GWh limit leaves all 3 GW unused in the last hour.

> [!question] Problem 2: The sagging line  
> On a hot afternoon, an operator's alarm display stops updating. A heavily loaded line sags into a tree and disconnects. Nearby lines then carry more, and two of them trip. A commentator says: "There wasn't enough generation, and the operator is to blame because the operator runs the grid."
>
> Name the trigger of the line chain and one contributing condition. Then test the commentator's two claims.

> [!check]- Answer & Why
>
> - **Trigger of this line chain:** the first line touching the tree and disconnecting.
> - **Contributing conditions:** the stale alarm display (delayed action) or the already heavy loading (less room to absorb a loss).
> - **"Not enough generation":** not shown. An outage does not prove a shortage, and this account describes a failure of paths.
> - **"The operator is to blame":** not yet established. Apply **authority, information, time** to each party. Tree trimming may belong to the line owner. The operator lacked current information, so ask who maintained the display and how long there was to act.

> [!question] Problem 3: Two households, one headline  
> A utility files to pay for a new line. The fixed monthly charge would go from ₱100 to ₱250, and the energy price from ₱10.00 to ₱10.50 per kWh. A headline reads: "Power bills up 8% to prevent blackouts."
>
> Compute the change for a 50 kWh household and a 500 kWh household. Then name two things the headline gets wrong or leaves unproven.

> [!check]- Answer & Why
>
| Household | Current | Proposed | Change |
| --- | --- | --- | --- |
| 50 kWh | ₱600 | ₱775 | +₱175, about **29%** |
| 500 kWh | ₱5,100 | ₱5,500 | +₱400, about **8%** |
>
> - **It is only a request.** Bills have not changed unless the commission approves.
> - **8% is not everyone's percent.** The higher fixed charge hits low-use households harder in percentage terms.
> - **"Prevent blackouts" is unproven.** A new line can add an alternative route, but it cannot rule out every chain of failures. Ask what problem it solves and what evidence supports it.

> [!question] Problem 4: Four neighborhood claims  
> Judge each claim:
>
> 1. "I signed a solar plan, so the electricity in my house comes straight from that solar farm."
> 2. "Unused noon power waits in the transmission lines until evening."
> 3. "The operator ordered the solar farm to reduce output, so the operator owns it."
> 4. "Solar was curtailed here, so the whole grid must have had too much."

> [!check]- Answer & Why
>
> 1. **Wrong physically.** Sources and users share a network. A plan can govern who gets paid without creating a private path to your house.
> 2. **Wrong.** Wires are a path, not a tank. Storage is separate equipment with its own owner and cost.
> 3. **Wrong.** Directing is not owning.
> 4. **Not necessarily.** Crowded local lines can force curtailment even when the wider system could use the power.

### Novel Transfer Challenge

> [!question] A data center comes to an island  
> An island has local solar and a distant power station. The station reaches the town over two identical lines, each able to carry 140 MW. The station cannot run below 40 MW.
>
|  | Noon | Evening (6 hours later) |
| --- | --- | --- |
| Town demand | 100 MW | 130 MW |
| Solar available | 70 MW | 0 MW |
>
> A data center drawing a constant 40 MW wants to connect in the town. A supporter says: "It will soak up our wasted solar, so it's good for the grid."
>
> 1. Before and after the data center, find noon curtailment, evening net load and the evening ramp.
> 2. Can either line carry the evening flow alone, before and after?
> 3. The utility then files for a third line, paid for through a higher fixed charge on all customers. What would you ask?
>
> Ignore losses and assume there is no wind or storage.

> [!check]- Answer & Why  
> **1. The daily shape**
>
|  | Before | After |
| --- | --- | --- |
| Noon net load | 40 MW (floor) | 70 MW |
| Noon curtailment | 10 MW | 0 MW |
| Evening net load | 130 MW | 170 MW |
| Ramp over 6 hours | 15 MW per hour | about 16.7 MW per hour |
>
> **2. Redundancy**
>
> - **Before:** one line can carry all 130 MW, so losing the other can be absorbed.
> - **After:** one line would face 170 MW against a 140 MW limit. In normal operation each carries 85 MW and looks comfortable, but losing one now risks tripping the other. Avoiding that takes at least 30 MW of load reduction or supply that does not use these lines, delivered quickly.
>
> The supporter is **right about noon and incomplete about the evening**. The same new load removes curtailment and also removes the backup path at the peak.
>
> **3. The filing**
>
> - **How much more, for what, and what happens to a bill at what usage?**
> - Would the line be needed without the data center? If not, why should all households pay, and should the data center pay more of it?
> - What alternatives were examined, such as evening load reduction by the data center, local storage or local generation?
> - Does the utility earn a return on the line, giving it a reason to prefer building over a cheaper option?
> - Has the commission approved it, or is it still only requested?
