## Chapter 4 Synthesis: Auditing Carbon-Offset Claims

**The chapter in one sentence:** a credit is only as good as the difference between two worlds, after you subtract what moved elsewhere, what came back and what warmed by another route, with each tonne claimed once.

$$
N = G - L - R - A
$$

| Term | Meaning (all in t CO₂ or CO₂-equivalent, over the same period) |
| --- | --- |
| $N$ | Net climate benefit |
| $G$ | Gain inside the project boundary, compared with the baseline |
| $L$ | Leakage caused outside the boundary |
| $R$ | Stored carbon that comes back |
| $A$ | Albedo penalty |

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Credit money"] --> C["Changed action"]
    C --> P["Project world: measured carbon<br/>(t C x 44/12 = t CO2)"]
    B["Counterfactual baseline<br/>tested on comparison sites"] --> G["G: additional gain<br/>inside the boundary"]
    P --> G
    G --> T{"What kind of gain?"}
    T -->|"inflow made smaller"| AV["Avoidance"]
    T -->|"outflow from air to store"| RM["Removal"]
    AV --> N["N = G - L - R - A"]
    RM --> N
    C -->|"activity displaced"| L["L: leakage"]
    C -->|"darker new forest"| A["A: albedo penalty"]
    G -->|"fire, pests, logging, storms"| R["R: carbon comes back"]
    BU["Buffer reserve"] -.->|"covers only up to its size"| R
    L -->|"subtract"| N
    A -->|"subtract"| N
    R -->|"subtract"| N
    N --> V{"Seller's claim vs<br/>your low to high range"}
    V -->|"above high case"| O["Overstated"]
    V -->|"at or below low case,<br/>every line evidenced"| S["Supported"]
    V -->|"anything else"| U["Unverifiable"]
    OW["Owner check: each tonne<br/>claimed once"] --> V
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure mode |
| --- | --- | --- | --- |
| **Baseline** vs **starting stock** | What would have happened over this period without the project? | What was there on day one? | Treating all standing or new carbon as the project's doing |
| **Avoidance** vs **removal** | Did the project make an inflow to the air smaller? | Did it take CO₂ out of the air and store it? | Saying protection "pulls back" a flight's CO₂ |
| **Measured** vs **forecast** | How much is there today? | How much is promised later? | Counting a sapling as its grown self |
| **Carbon (C)** vs **CO₂** | What is in the tree or plot data? | What is in the credit claim? | Forgetting the factor of 44/12 |
| **Leakage** vs **reversal** | Did the project push emissions elsewhere? | Did carbon it stored come back? | Checking the forest itself and missing the clearing next door, or the reverse |
| **Buffer** vs **durability** | Are there spare credits to cover a loss? | Will the carbon stay stored, and for how long? | Believing a buffer prevents fires or restores burned carbon |
| **Leakage** vs **double counting** | Is less CO₂ avoided than it looks? | Is the same tonne claimed more than once? | Fixing the tonnage but never checking the owner |
| **Carbon stored** vs **climate effect** | How much CO₂ is held out of the air? | What is the result once albedo is included? | Assuming every new forest cools the planet |

### Interleaved Practice Set

> [!question] 1. The flight receipt  
> A seller offers 180,000 t of credits from a protected forest and says they "remove your flight's CO₂." Over 10 years:
>
> - The seller's baseline is 500 ha cleared.
> - Comparison sites suggest 200 ha, with a plausible range of 150 to 260 ha.
> - With the project, 50 ha are still cleared inside the boundary.
> - The project pushes an extra 40 ha of clearing outside.
> - Each cleared hectare releases 400 t CO₂. Ignore reversal and albedo.
>
> What is your estimate and verdict? What is wrong with the wording?

> [!check]- Answer & Why  
> $N = (\text{baseline ha} - 50) \times 400 - (40 \times 400)$
>
| Case | Baseline | $G$ | $L$ | $N$ |
| --- | --- | --- | --- | --- |
| Low | 150 ha | 40,000 | 16,000 | **24,000 t** |
| Central | 200 ha | 60,000 | 16,000 | **44,000 t** |
| High | 260 ha | 84,000 | 16,000 | **68,000 t** |
>
> **Overstated:** 180,000 t is well above the high case.
>
> **Wording:** this is avoidance, not removal. It keeps other CO₂ from entering the air and takes none of the flight's CO₂ back out.
>
> **What would change the verdict:** with the same leakage, sound comparison sites would have to show about 540 ha of clearing to support 180,000 t.

> [!question] 2. "Offset today"  
> A company planted 30 ha of seedlings on grazing land some years ago and advertises "3,000 t CO₂ offset today."
>
> - Plots now show 12 t C/ha in the trees and other vegetation.
> - Without planting, the land would now hold 2 t C/ha.
> - The displaced grazing has caused 100 t CO₂ of clearing elsewhere.
>
> How much of the claim exists now, before any reversal or albedo deduction?

> [!check]- Answer & Why
>
> - Added carbon: $(12 - 2) \times 30 = 300$ t C
> - As CO₂: $300 \times \tfrac{44}{12} = 1{,}100$ t CO₂
> - After leakage: $1{,}100 - 100 = 1{,}000$ t CO₂
>
> **Overstated as a statement about today.** At most about 1,000 t is there, so at least 2,000 t of the claim is not. Later growth might supply it, but that is a forecast. Reversal or albedo deductions could only lower today's figure.
>
> **Traps:** stopping at 300 compares carbon with CO₂. Using all 12 t C/ha skips the baseline.

> [!question] 3. After the fire  
> A project measured 100,000 t CO₂ of additional stored carbon. It sold 80,000 credits and held 20,000 in a buffer. A fire then released 30,000 t of the additional stock. An audit also finds that 5,000 of the sold credits are claimed by two different companies. The brochure still says "permanently offsets your fossil emissions."
>
> How far do the claims exceed the carbon still stored?

> [!check]- Answer & Why
>
> - Carbon still stored: $100{,}000 - 30{,}000 = 70{,}000$ t
> - Fire loss beyond the buffer: $30{,}000 - 20{,}000 = 10{,}000$ t
> - Total claimed: $80{,}000 + 5{,}000 = 85{,}000$ t
> - **Excess: 15,000 t**, of which 10,000 comes from reversal and 5,000 from double counting
>
> **"Permanently" is unsupported.** The buffer is now used up, so the next loss has no cover. Tree storage is also reliable for far less time than added fossil carbon persists.

> [!question] 4. Two forests, same tonnage  
> Two new forests each hold 50,000 t CO₂ more than their baselines, and each seller claims 50,000 t of climate benefit.
>
|  | Forest X | Forest Y |
| --- | --- | --- |
| Replaced | Snowy high-latitude grassland | Degraded tropical farmland |
| Albedo penalty (CO₂-equivalent) | 65,000 t | 5,000 t |
| Leakage | 0 | 20,000 t |
>
> Seller X adds: "Our forest floor is cooler in summer, so it cools the planet." Ignore reversal. Evaluate both.

> [!check]- Answer & Why
>
> - **X:** $50{,}000 - 0 - 0 - 65{,}000 = -15{,}000$ t. On these figures it warms overall.
> - **Y:** $50{,}000 - 20{,}000 - 0 - 5{,}000 = 25{,}000$ t. It helps, by half of what is claimed.
>
> Both claims are **overstated** on these estimates.
>
> **The cooler floor does not rescue X.** Local cooling does not establish global cooling: heat used to evaporate water is released again where the vapour condenses. Compare carbon and albedo in the same units at the space boundary.

### Novel Transfer Challenge

> [!question] The sinking seaweed  
> A fictional company, Tidewell, grows seaweed on offshore lines, sinks it into deep water and advertises "11,000 t CO₂ durably removed this year." Without the company, no seaweed would be grown there. Your evidence for the year:
>
| Item | Finding |
| --- | --- |
| Seaweed sunk (measured) | 5,000 t dry weight, 30% carbon |
| Share of that CO₂ replaced from the air into seawater (modelled) | 60% to 90% |
| Lost plankton uptake because the seaweed used their nutrients | 1,100 to 2,200 t CO₂ |
| Return to air from deep water over the promised period (modelled) | 500 to 1,000 t CO₂ |
| Boat and equipment emissions | 300 t CO₂ |
>
> A port authority also counts Tidewell's tonnes in its own climate report, while Tidewell sells them to an airline.
>
> Give a range, a verdict and the evidence that would change it. Which ideas from the forest cases carry over?

> [!check]- Answer & Why  
> **Convert first:** $5{,}000 \times 0.30 = 1{,}500$ t C, and $1{,}500 \times \tfrac{44}{12} = 5{,}500$ t CO₂.
>
| Line | High case | Low case |
| --- | --- | --- |
| Drawn from the air (90% or 60% of 5,500) | 4,950 | 3,300 |
| Boat and equipment emissions | −300 | −300 |
| Lost plankton uptake | −1,100 | −2,200 |
| Return from depth | −500 | −1,000 |
| **Net** | **3,050 t** | **−200 t** |
>
> **Verdict: overstated.** The claim of 11,000 t is far above the high case. The low case is slightly below zero, so even a net benefit is not yet established.
>
> **What carries over:**
>
> - **Removal test:** find the outflow from the *air*. Carbon taken from seawater counts only as far as the air replaces it.
> - **Leakage logic:** lost plankton uptake is an effect outside the farm that the project caused. It is an ecological spillover rather than moved human activity, but it gets its own line.
> - **Permanence:** water that carries carbon down can bring it back up.
> - **Measurement:** the sunk weight is measured, but air uptake and return are modelled.
> - **Ownership:** the port and the airline cannot both use the same tonnes. This is a separate failure from the size of $N$.
>
> **What does not automatically carry over:** nothing here shows an albedo effect, so do not invent a number for it. Ask whether one has been assessed.
>
> **What would change the verdict:** supporting 11,000 t would take far more measured sinking, since even full air replacement of this year's harvest gives only 5,500 t before deductions. A smaller claim could be supported if measurements showed it sat at or below a well-evidenced low case, with a single owner.
