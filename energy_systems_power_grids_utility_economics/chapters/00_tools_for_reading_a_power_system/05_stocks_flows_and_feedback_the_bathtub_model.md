## Stocks, Flows and Feedback: The Bathtub Model

### Advance Organizer

A **grid** is the connected system of power plants, power lines and electricity users. Many grid puzzles share one shape: something builds up or drains away, and something else reacts to it.

- A battery fills during a sunny afternoon.
- A power line heats up until it switches itself off, and a **blackout** (a widespread loss of power) spreads.
- An electricity company's costs rise, but its prices change months later.

You can already read power-versus-time graphs and add up hourly rectangles. This unit uses those skills to answer two questions: **where will a stored amount go next**, and **will a disturbance die down or grow?** The next unit turns to systems built from many independent parts.

> [!question] Entry Prediction  
> A battery is charged by the solar power left over after a town's needs are met. The leftover grows until noon, then shrinks steadily and reaches zero at 4 pm. It never turns negative before then, and the battery never fills up.
>
> When does the battery hold the most energy: **noon** or **4 pm**? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **4 pm.** After noon the leftover is smaller, but it is still *adding* energy. The battery holds less only once more is taken out than put in. Noon is when the battery fills **fastest**, not when it is **fullest**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the bathtub

Picture a bathtub with the tap running and the drain open. The water in the tub is an amount you could scoop out and measure. The tap and drain are rates: litres per minute.

- Tap faster than drain: the water rises.
- Drain faster than tap: the water falls.
- Tap equal to drain: the level holds, even though water is still moving.

The water in the tub is a **stock**: an amount that has built up. The tap and drain are **flows**: amounts per unit of time that add to the stock or take from it.

#### Representational: the same tub as a grid battery

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="A tank holding stored energy, with charging power flowing in, discharging power flowing out, and a capacity line" fill="currentColor" font-family="sans-serif" font-size="14">  
 <title>Bathtub model of a grid battery (svg_diagram)</title>  
 <text x="320" y="20" text-anchor="middle" font-size="16">Bathtub model of a grid battery (svg_diagram)</text>  
 <rect x="222" y="160" width="196" height="88" fill="`#3b82f6`" opacity="0.35" />  
 <path d="M220 90 V250 H420 V90" fill="none" stroke="currentColor" stroke-width="3" />  
 <line x1="220" y1="105" x2="420" y2="105" stroke="currentColor" stroke-dasharray="6 5" />  
 <text x="430" y="110">Capacity (tub rim)</text>  
 <path d="M50 65 H265 V140" fill="none" stroke="currentColor" stroke-width="3" />  
 <polygon points="257,138 273,138 265,153" />  
 <text x="145" y="52" text-anchor="middle">Inflow: charging (MW)</text>  
 <line x1="420" y1="232" x2="575" y2="232" stroke="currentColor" stroke-width="3" />  
 <polygon points="573,224 573,240 590,232" />  
 <text x="515" y="217" text-anchor="middle">Outflow: discharging (MW)</text>  
 <text x="320" y="198" text-anchor="middle">Stock: stored energy</text>  
 <text x="320" y="218" text-anchor="middle">(MWh)</text>  
</svg>

**Charging** means putting energy into the battery; **discharging** means taking it out. The unit tells you which is which. MWh is an amount, so it can be a stock. MW is energy per unit time, so it describes a flow.

#### Worked Example: one day at a solar-fed battery

Some grids, California's is a well-known case, plot demand *minus* solar output across a day. The line sags at midday and climbs steeply toward evening. Its shape earned the nickname **duck curve**.

Here is a small made-up version. A 400 MWh battery starts with 100 MWh and absorbs or supplies the difference between solar output and town demand. Ignore losses for now. Each power value is the average over that hour.

| Hour | Solar in (MW) | Demand out (MW) | Net flow (MW) | Stored at end (MWh) |
| --- | --- | --- | --- | --- |
| 10–11 | 80 | 50 | +30 | 130 |
| 11–12 | 100 | 50 | +50 | 180 |
| 12–13 | **110** | 55 | +55 | 235 |
| 13–14 | 100 | 60 | +40 | 275 |
| 14–15 | 85 | 65 | +20 | 295 |
| 15–16 | 65 | 65 | 0 | **295** |
| 16–17 | 40 | 75 | −35 | 260 |
| 17–18 | 10 | 90 | −80 | 180 |

1. **Find the net flow**, inflow minus outflow. Only the difference can change what is stored. In 10–11 it is $80 - 50 = 30$ MW.
2. **Turn power into energy.** A net 30 MW lasting 1 hour is $30 \times 1 = 30$ MWh.
3. **Add it to what was already there**, because the battery keeps earlier energy: $100 + 30 = 130$ MWh.
4. **Repeat hour by hour.** Solar is highest in 12–13, but the stock is still climbing about two hours later.

#### Faded Example

> [!question] Your turn: shrink the battery  
> Use the same day, but the battery holds at most **250 MWh**. Energy that does not fit is thrown away by turning the solar panels down. This is called **curtailment**.
>
> Step 1 (done): at 1 pm the battery holds 235 MWh, so it has $250 - 235 = 15$ MWh of room.  
> Step 2 (yours): how much is curtailed in 13–14?  
> Step 3 (yours): how much is curtailed in total by 4 pm?

> [!check]- Answer & Why  
> **Step 2:** 40 MWh arrives and only 15 MWh fits, so **25 MWh** is curtailed.  
> **Step 3:** The battery is now full, so all 20 MWh from 14–15 is also curtailed. The 15–16 net flow is zero. Total: $25 + 20 = 45$ MWh.  
> **Why:** a full tub cannot accept more, however useful that water would be later. A curtailment chart shows this overflow.

#### Abstract: the invariant rule

$$
\text{stock at end} = \text{stock at start} + (\text{inflow} - \text{outflow}) \times \text{time}
$$

This works for each stretch of time with steady flows. For changing flows, apply it to each stretch in turn. On a graph, the change in stock is the area **between** the inflow line and the outflow line, counted as positive when inflow is higher.

### First-Principles Mechanism & Misconceptions

#### Why stocks lag behind flows

A stock keeps everything that has been added and not yet removed. Its current value therefore depends on the whole history of the flows. A flow's value only tells you which way the stock is moving **now**, and how fast.

#### Misconception 1: "A stock stops rising when its inflow stops growing"

> [!question] Predict  
> A reservoir's inflow climbs to 500 litres per second, then stays exactly there. Outflow stays at 300. What does the water level do?

> [!check]- Answer & Why  
> **Refute:** it does not level off. It keeps rising.  
> **Repair:** every second, 200 more litres arrive than leave. A flat inflow line means a *steady rise*, not a steady level. The level holds only when inflow **equals** outflow, or it can rise no further once it reaches the rim and spills.

#### Misconception 2: "Electricity can be stored like fuel in a tank"

Electricity on the grid is not piled up somewhere as electricity. A battery converts it into chemical energy and converts it back later. Another method pumps water uphill and lets it run down through a turbine later. Each conversion loses some energy.

With illustrative figures, suppose 90% of the energy sent in gets stored, and 90% of the stored energy comes back out. Sending in 100 MWh returns $100 \times 0.9 \times 0.9 = 81$ MWh.

So a storage claim needs three checks: **how much** it holds (MWh), **how fast** it can fill or empty (MW), and **how much comes back**.

#### Feedback: when the stock steers its own flow

A **feedback loop** exists when the level of something changes the flows that change that level.

- A **balancing** loop pushes against a disturbance. It *damps* it, meaning it shrinks it. A float valve in a water tank does this: the lower the water, the wider the valve opens.
- A **reinforcing** loop pushes the disturbance further the same way. It *amplifies* it.

A blackout shows the second kind. In August 2003, about 50 million people in the northeastern United States and Ontario lost power. The official investigation traced the start to lines in Ohio that sagged into trees and switched off (engineers say they **tripped**). A failed alarm system left control-room staff unaware. As trouble spread, each lost line pushed power onto others, which then became more likely to trip.

```mermaid
flowchart LR
    subgraph B["Balancing: pushes back"]
        B1["Water below target"] --> B2["Valve opens more"]
        B2 -->|"adds water"| B3["Water level rises"]
        B3 -->|"gap shrinks, valve closes"| B2
    end
    subgraph R["Reinforcing: pushes further"]
        R1["One line trips"] --> R2["Other lines carry more"]
        R2 -->|"heat builds up"| R3["Another line trips"]
        R3 --> R2
    end
```

**Test for any loop:** follow a change once around. If it comes back opposing itself, the loop is balancing. If it comes back adding to itself, the loop is reinforcing. Neither word means "good" or "bad".

#### Delay

A **delay** is the time between a change and its effect. It can sit in *noticing* (old or missing information) or in *acting* (the response takes time to arrive). Heat also takes time to build in a power line, which is why an overloaded line does not trip the instant more power reaches it.

#### Misconception 3: "A correction takes effect the instant it is made"

A tank holds 60 litres and you want 100. Nothing drains. Each minute you read the level and order **half the gap you see**. A negative order means draining.

| Minute | Level if orders arrive by the next reading | Level if orders take 2 minutes | Order placed in the delayed case |
| --- | --- | --- | --- |
| 0 | 60 | 60 | +20 |
| 1 | 80 | 60 | +20 |
| 2 | 90 | 80 | +10 |
| 3 | 95 | 100 | 0 |
| 4 | 97.5 | **110** | −5 |
| 5 | 98.75 | **110** | −5 |
| 6 | 99.4 | 105 | −2.5 |
| 7 | 99.7 | 100 | 0 |
| 8 | 99.8 | 97.5 | +1.25 |

**Why it overshoots** (goes past the target): at minute 1 the level still reads 60, so you order again for a gap you have already ordered water to fill. Those extra orders all arrive later.

> [!question] Predict: push harder  
> Keep the 2-minute delay, but order the **whole gap** each minute. Work out the level up to minute 8. Does it settle?

> [!check]- Answer & Why  
> The levels are **60, 60, 100, 140, 140, 100, 60, 60, 100**. It swings between 60 and 140 and never settles (this repeated swinging is called **oscillation**).  
> **Why:** the loop is still balancing, since every order opposes the gap you see. But the gap you see ignores water already on the way. A strong correction plus a delay turns a damping loop into an unsteady one.

**Boundary conditions.** A balancing loop can only act within its limits: a fully open valve cannot open further. A reinforcing loop does not grow forever either. It stops when something runs out, such as lines left to trip.

### Contrasting Cases

| Case | What is stored or counted | Does it change its own flow? | Verdict |
| --- | --- | --- | --- |
| Refrigerator with a thermostat (automatic temperature switch) | Heat inside | Yes: warmer inside switches cooling on | **Balancing**, short delay |
| Electricity company asking a government regulator to approve new prices (a **rate case**) after costs rise | The company's cash | Yes: falling cash leads to a request for higher prices | **Balancing**, delay often of many months |
| Lines tripping one after another | Number of lines out | Yes: more lines out strains the rest | **Reinforcing** |
| Water heater on a clock timer (**non-example**) | Heat in the water | No: it switches by the clock, whatever the temperature | **No feedback** |

The refrigerator and the timer-run heater both switch on and off. Only the refrigerator *checks the result* of what it did.

> [!question] Discriminate  
> Sunshine fills a battery through solar panels. Is this a feedback loop?

> [!check]- Answer & Why  
> **Not by itself.** The battery level does not change the sunshine. If a controller turns the panels down as the battery nears full, the stock now affects its inflow, and that creates a balancing loop. Ask whether an arrow runs **back** from the stock to a flow.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two sentences how a stock can keep rising while its inflow is falling.

> [!check]- Answer & Why  
> The stock changes according to inflow **minus** outflow. While inflow is still larger than outflow, each moment adds more than it removes, even if the surplus is getting smaller.

> [!question] 2. Discrimination  
> Label each as balancing, reinforcing or no feedback:  
> (a) A float valve refilling a rooftop water tank.  
> (b) Rumours of a diesel shortage make people buy early, stations run low, and the rumours spread further.  
> (c) A street light switched by a clock.

> [!check]- Answer & Why  
> (a) **Balancing:** a low level opens the valve, which removes the gap.  
> (b) **Reinforcing:** the shortage comes back stronger after one trip around the loop.  
> (c) **No feedback:** nothing about the street's brightness reaches the clock.

> [!question] 3. Transfer: a storage claim  
> "Our 50 MWh battery can carry a town that draws 20 MW through a 6-hour night." The battery starts full and nothing recharges it. Evaluate the claim.

> [!check]- Answer & Why  
> **It fails.** The night needs $20 \times 6 = 120$ MWh. At 20 MW, 50 MWh lasts only $50 \div 20 = 2.5$ hours, and losses on the way out would shorten that. Even a battery able to deliver 20 MW can run empty, because **rate** and **amount** are separate limits.

> [!question] 4. Transfer: a post-mortem  
> A report says: "Each minute, the controller ordered extra power equal to the full shortfall. Extra power took 10 minutes to arrive. A large surplus followed." Diagnose the failure and give two fixes.

> [!check]- Answer & Why  
> This is a **balancing loop with a long delay and a strong correction**. The controller kept ordering for a shortfall it had already ordered power to cover.  
> Any two fixes: subtract orders already on the way from the shortfall; order only a fraction of the gap; shorten the delay. Each reduces the pile-up of corrections that have not yet taken effect.

> [!question] 5. Connect back to hourly rectangles  
> A store starts with 10 MWh. Inflow is 60 MW for 3 hours. Outflow is 40 MW for the first 2 hours, then 90 MW in the third. Find the largest and final stored energy, ignoring losses.

> [!check]- Answer & Why  
> The hourly changes are $+20$, $+20$ and $-30$ MWh, so the stock goes $10 \to 30 \to 50 \to 20$. **Largest: 50 MWh. Final: 20 MWh.** The inflow never fell, yet the stock did, because outflow rose above it.

### Retention Anchors

**Primitives**

- **Stock:** an amount that has built up (MWh, litres).
- **Flow:** an amount per unit time that changes a stock (MW, litres per minute).
- **Balancing loop:** opposes a disturbance. **Reinforcing loop:** amplifies it.
- **Delay:** the time before a change is noticed or a response takes effect.

**Causal edges**

- Inflow greater than outflow → stock rises.
- Stock changes its own flow → feedback exists.
- Delay plus strong correction → overshoot, possibly continuing oscillation.

**Refuted misconceptions**

- "Inflow stopped growing, so the stock stopped rising." Compare inflow with **outflow**.
- "I corrected it, so it is corrected." Count what is **still on the way**.
- "Storage is just a fuel tank for electricity." Check **amount, rate and losses**.
