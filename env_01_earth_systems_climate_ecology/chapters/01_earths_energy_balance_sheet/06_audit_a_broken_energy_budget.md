## Audit a Broken Energy Budget

### Advance Organizer

**Goal:** given an energy-budget table you have never seen, find the flow that is missing, counted twice, or in the wrong units, then repair it.

**Refresher (The Greenhouse Ledger):** the atmosphere absorbs infrared (heat) radiation from the surface and emits it both upward to space and downward as **back radiation**.

**When this applies:** any table or diagram that lists energy flowing in and out of something. In this unit each flow is a **flux**, the energy crossing one square metre each second, in W/m².

You need three new ideas:

| Idea | Plain meaning |
| --- | --- |
| **Accounting boundary** | The imaginary line around the thing you are keeping books for. Only flows that cross it count. |
| **Closure check** | Total in minus total out must equal the change in the stored amount (the stock) over time. |
| **Double-counted flux** | One flow entered twice, perhaps under two names, or as a whole and again as a part. |

This extends *Sunlight In, Heat Out*: the same bank statement, now with more than one account.

> [!question] Entry Prediction  
> A report lists these flows for **the whole planet**, in W/m²:
>
> - **In:** sunlight 340, back radiation 340
> - **Out:** reflected sunlight 100, infrared to space 240
>
> It concludes that Earth is gaining 340 W/m². What went wrong?

> [!check]- Answer & Why  
> Back radiation travels from the atmosphere to the surface. Both are **inside** the planet, so this flow never crosses the line between Earth and space. Remove it: $340 - (100 + 240) = 0$.
>
> The naive step is "it points toward the ground, so it is an input." Whether a flow is an input depends on **which boundary it crosses**.

### Conceptual Why + Worked Example

#### The map you are auditing

These are rounded teaching values, close to published global, year-round averages. The arrows for reflected sunlight are combined into one.

```mermaid
flowchart TB
    IN["Space: arriving sunlight"]
    OUT["Space: leaving energy"]
    subgraph PLANET["Space boundary: the whole planet"]
        A["Atmosphere"]
        subgraph SURFACE["Surface boundary"]
            G["Land and ocean surface"]
        end
    end
    IN -->|"340 sunlight"| A
    A -->|"100 reflected"| OUT
    A -->|"160 sunlight absorbed below"| G
    G -->|"360 infrared absorbed by air"| A
    G -->|"100 evaporation and rising warm air"| A
    A -->|"340 back radiation"| G
    G -->|"40 infrared straight to space"| OUT
    A -->|"200 infrared to space"| OUT
```

Of the 340 arriving, 100 is reflected and 160 reaches and is absorbed by the surface, so the atmosphere absorbs the remaining 80.

#### Why the procedure works

Energy is not created or destroyed inside your boundary. So if the stored amount changes, the change must have crossed the line:

$$
\text{total in} - \text{total out} = \text{change in stock per time}
$$

If a budget claims to be balanced, the right side is zero. Any **leftover** is a clue.

#### The five steps

1. **Draw the boundary.** Name what is inside.
2. **Match the units.** Every entry needs W/m², measured over the same kind of square metre.
3. **Sort every flow:** crosses inward, crosses outward, or does not cross.
4. **Run the closure check** and compare the leftover with the entries.
5. **Repair, then re-check** the other boundaries.

#### Worked example: a consultant's table

The table claims that both pages are balanced.

| Page | In (W/m²) | Out (W/m²) |
| --- | --- | --- |
| Planet | Sunlight 1360; back radiation 340 | Reflected 100; infrared to space 240 |
| Surface | Absorbed sunlight 160; back radiation 340 | Surface infrared 400 |

**Planet page**

- **Boundary:** between Earth and space, *because the page is about the whole planet*.
- **Units:** 1360 is per square metre of a surface facing the Sun directly. The other entries are averaged over the whole sphere, which has four times the area of the intercepting disk. So $1360 \div 4 = 340$. *The unit symbol matched, but the square metres did not.*
- **Sort:** back radiation does not cross the space boundary, *because it starts and ends inside*. Remove it from this page.
- **Closure:** $340 - (100 + 240) = 0$. Repaired.

**Surface page**

- **Boundary:** just around land and ocean. Back radiation **does** cross this line, so it stays.
- **Closure:** $(160 + 340) - 400 = +100$.
- **Diagnose:** a positive leftover means an extra inflow or a missing outflow. The map shows an outflow of 100 that is absent: evaporation and rising warm air. *Both carry energy away from the surface without being radiation.*
- **Repair:** $500 - (400 + 100) = 0$.

**Cross-check the atmosphere:** in $= 80 + 360 + 100 = 540$, and out $= 340 + 200 = 540$.

#### Why back radiation is not new energy

The surface emits 400, although the planet absorbs only $340 - 100 = 240$ from the Sun. That can look like extra energy from nowhere.

It is energy passing back and forth **inside** the planet. The surface sends energy up, and the atmosphere sends some down again. Like moving money between your own two accounts, this can make large transaction totals without adding to your combined wealth. The comparison is limited: these energy flows run continuously, and some energy leaks to space all the time.

Back radiation is still real. Delete it from the surface page and that page fails by 340. It belongs in the surface budget and does not belong in the planet's income.

#### Reading the leftover

| Clue (leftover = in − out) | Suspect |
| --- | --- |
| Positive | Extra inflow or missing outflow |
| Negative | Missing inflow or extra outflow |
| Same size as one entry | That entry is duplicated or does not cross; or an equal flow is missing |
| Twice one entry | That entry is in the wrong column |
| About 1020 too much incoming | 1360 was used where 340 belongs |
| Absurdly large or small | Mismatched units |

These are leads, not proof. Confirm each one by asking what the flow actually does.

### Faded Example

> [!question] Complete the repair  
> A student's **surface** page claims to be balanced.
>
| In | Out |
| --- | --- |
| Absorbed sunlight: 160 W/m² | Surface infrared: 400 W/m² |
| Back radiation: 340 W/m² | Evaporation and rising air: 0.36 MJ per m² per hour |
| Greenhouse warming of the ground: 340 W/m² |  |
>
> 1. **Boundary (done):** around the surface only.
> 2. **Units:** 1 MJ is 1,000,000 J, so 0.36 MJ per m² per hour = ____ W/m².
> 3. **Closure:** leftover after converting = ____.
> 4. **Sort:** the faulty entry is ____, because ____.
> 5. **Repair:** new leftover = ____.

> [!check]- Answer & Why  
> 2. $360{,}000\ \text{J} \div 3600\ \text{s} = 100\ \text{W/m}^2$. Seconds turn an amount of energy into a rate, as in *Rates and Units That Cancel*.  
> 3. $(160 + 340 + 340) - (400 + 100) = +340$.  
> 4. "Greenhouse warming of the ground" is **back radiation under a second name**. The greenhouse effect describes what that downward flow does; it does not deliver a separate flow.  
> 5. $500 - 500 = 0$.

### Boundary Conditions & Failure Modes

**A leftover can be real.** Measurements show that Earth is currently gaining energy, on the order of 1 W/m². Our rounded table hides this. Do not force a measured budget to zero; ask whether there is evidence that the stored energy is changing by that amount.

**A closed page can still be wrong.** "340 in; 140 reflected and 200 infrared out" closes perfectly, yet both outflows are off by 40 and the errors cancel.

**The outer boundary cannot see inner mistakes.** Change back radiation to 500 and the planet page still closes. The surface and atmosphere pages expose the problem.

**Local budgets need more arrows.** At one place or hour, sunlight may be zero, and winds or ocean currents can carry energy sideways across the boundary. Do not apply the global averages there.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: repair this budget without looking back  
> A report claims that both pages are balanced. Find every fault and show the corrected closure.
>
| Page | In | Out |
| --- | --- | --- |
| Planet | Average sunlight: 340 W/m² | Reflected: 100 W/m²; infrared from atmosphere to space: 200 W/m² |
| Surface | Absorbed sunlight: 13.824 MJ per m² per day; back radiation: 340 W/m² | Surface infrared emitted: 400 W/m²; surface infrared absorbed by atmosphere: 360 W/m²; evaporation and rising air: 100 W/m² |

> [!check]- Answer & Why  
> **Planet:** $340 - 300 = +40$. The **missing** flow is surface infrared that passes straight to space. It crosses the space boundary even though it was not emitted by the atmosphere. Corrected: $340 - (100 + 200 + 40) = 0$.
>
> **Surface units:** $13{,}824{,}000\ \text{J} \div 86{,}400\ \text{s} = 160\ \text{W/m}^2$.
>
> **Surface closure:** $(160 + 340) - (400 + 360 + 100) = -360$. The 360 is **double-counted**: it is the part of the 400 that the atmosphere absorbs. Corrected: $500 - (400 + 100) = 0$.

> [!question] Part B: transfer to a forest carbon claim  
> A **carbon offset** is a payment for a claimed climate benefit, used to counterbalance someone else's emissions. A seller says a forest (trees plus soil) removes 5 tonnes of carbon per hectare each year:
>
| Flow (tonnes of carbon per hectare per year) | Amount | Seller's entry |
| --- | --- | --- |
| Taken from air by plant growth | 12 | +12 |
| Leaves falling from trees to soil | 3 | +3 |
| Released to air by the living plants | 6 | −6 |
| Released to air by microbes and fungi in soil | 4 | −4 |
| Wood cut and trucked out of the forest | 1 | not listed |
>
> Field measurements show the forest's carbon stock rose by 1 tonne per hectare that year. Audit the claim. Does the corrected figure guarantee lasting removal?

> [!check]- Answer & Why  
> **Boundary:** around trees and soil together.
>
> - Leaf fall moves carbon from one part of the forest to another. It does not cross the boundary, so counting it as a gain is wrong.
> - Trucked wood crosses the boundary outward and is missing.
>
> **Closure:** $12 - 6 - 4 - 1 = +1$, which matches the measured stock change. The seller's figure is too high by $3 + 1 = 4$.
>
> **No guarantee.** One year's stock increase does not show that the carbon will stay there. The budget also stops at the forest edge, so it says nothing about when the trucked wood's carbon returns to the air. It does not show what would have happened without the payment either.

### Retention Anchors

**Decision triggers**

- "In" or "out": **of what?** Draw the boundary first.
- Mixed J, MJ, W, or time periods: convert before adding.
- 1360 beside global averages: check the area basis.
- "Total removal" or "total input": look for internal transfers.

**Invariants**

- In − out = change in stock per time.
- A flow that starts and ends inside the boundary cannot change the total inside it.
- Back radiation counts for the surface, not as new energy for the planet.

**Common traps**

- Listing a mechanism ("greenhouse warming") and its flow (back radiation) as two inputs.
- Subtracting reflection twice: entering *absorbed* sunlight as income and also listing reflected sunlight as an outflow.
- Treating a zero leftover as proof that every entry is correct.
- Mixing tonnes of carbon with tonnes of CO₂; they measure different masses.
