## From Power Plant to Wall Socket

### Advance Organizer

In *Power and Energy*, you saw that **power** is the rate (watts) and **energy** is the amount (watt-hours). In *Networks of Independent Parts*, you saw that linked parts can partly fail while the rest keep working. This unit puts both onto a physical map.

The problem it solves: when a socket goes dead, *what broke, and where?* You need this map before you can read an account of a real blackout.

Three words to know first:

- **Grid:** the whole connected system of power stations, wires and users.
- **Voltage** (volts, V): how hard the electrical push is.
- **Current** (amperes, A): how much electricity flows past a point each second.

### Entry Prediction

> [!question] Commit before reading on  
> You switch on a rice cooker. Where does its power come from in that first second?
>
> - **A.** A reserve sitting in the nearby wires, refilled later.
> - **B.** The one power station assigned to your neighbourhood.
> - **C.** The power stations on the shared grid, which now have to supply slightly more.

> [!check]- Answer & Why  
> **C.** The wires are a path, not a tank, so there is no reserve to draw down (A). Homes on a shared grid are not normally wired to one assigned station (B). Your cooker adds to the total being drawn, and the sources feeding the grid have to make up that extra almost at once. If you chose A or B, keep your reason in mind. Both ideas are tested below.

### Intuition to Formalism

#### Concrete: two blackouts, one dead socket

One evening your street goes dark, but houses across the road stay lit. Months later, your whole province goes dark. At your socket the two events look identical, yet the fault may be in very different places.

To find it, walk the path from left to right:

1. **Generation** is putting electric power into the grid, for example at a power station.
2. **Transmission and distribution** is carrying that power to users. *Transmission* is the long-distance part, on tall towers at very high voltage. *Distribution* is the local part, on street poles or buried cables at lower voltage.
3. **Load** is what is drawing power at a given moment: one fan, one house or a whole city. It is a **power**, so it is measured in W, kW or MW.

Two pieces of equipment join these stages. A **transformer** raises or lowers voltage. A **substation** is a fenced yard of equipment where voltage is changed and lines branch off.

In the picture, follow the power from the **power plant**, through the **step-up transformer** (which raises voltage), along the **high-voltage towers**, down at the **substation**, along the **street poles** (with one last step down) and into the **house**.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A left-to-right landscape showing a power plant, step-up transformer, tall transmission towers, substation, street poles with a small transformer, and a house, joined by one continuous line.](Attachments/ch01_it01_v1.jpg)
*One path, different hardware: very high voltage for distance, lower voltage near people.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

#### Why the towers and the street poles differ

The power carried is voltage × current. For the same power, more voltage means less current. Take one rule about wires as given: **the power wasted as heat grows with current × current**.

Here is the same simplified wire delivering about 1 MW:

| Voltage | Current needed | Heat wasted in the wire |
| --- | --- | --- |
| 10,000 V | 100 A | 50 kW (5%) |
| 100,000 V | 10 A | 0.5 kW (0.05%) |

Ten times the voltage gives one tenth of the current, and so one hundredth of the heating. That is why long hauls use very high voltage. High voltage is also dangerous and needs wide clearances, so it is stepped down before it reaches homes (about 230 V at a Philippine socket).

#### Representational: the path branches

```mermaid
flowchart LR
    PA["Generation: Plant A"] --> T1["Transmission point 1"]
    PB["Generation: Plant B"] --> T2["Transmission point 2"]
    T1 --- T2
    T2 --- T3["Transmission point 3"]
    T1 --- T3
    T3 --> S["Substation"]
    S --> L1["Distribution line 1"] --> H1["Load: your street"]
    S --> L2["Distribution line 2"] --> H2["Load: across the road"]
```

(Transformers at the plants and on the poles are left out to keep the branching clear.)

| Stage | Job | One way it can fail | Possible effect |
| --- | --- | --- | --- |
| Generation | Put power in | A plant suddenly stops | Shortfall felt across the grid |
| Transmission | Move bulk power far | A tower falls | None if other routes can carry it; wide blackout if not |
| Substation | Change voltage, split routes | Equipment fire | The areas it feeds go dark |
| Distribution | Deliver locally | A branch breaks a line | One street or neighbourhood goes dark |
| Load | Draw power | Total draw exceeds what can be supplied or carried | Some users may lose supply |

#### Abstract: the rule

Moment by moment:

$$
\text{Generation} = \text{Load} + \text{Losses on the way}
$$

All three are **powers**. "Losses" means power that enters the grid but never reaches a user, much of it as heat.

#### Worked example

At 7 pm, 200 homes each draw 1 kW. These *illustrative* figures show how much of its input each stage passes on: step-up transformer 99%, transmission 97%, substation 99%, distribution 95%. How much must be generated?

1. **Find the load:** $200 \times 1 = 200$ kW. *Why:* load is everything being drawn right now.
2. **Find the fraction that arrives:** $0.99 \times 0.97 \times 0.99 \times 0.95 \approx 0.903$. *Why:* each stage passes on a fraction of what the previous stage delivered, so you multiply.
3. **Work backwards:** $\text{Generation} \times 0.903 = 200$, so $\text{Generation} = 200 / 0.903 \approx 221$ kW. *Why divide:* the losses come out of what was *sent*, not what arrived.
4. **Find the losses:** $221 - 200 = 21$ kW.

If this held steady for 2 hours, generation would supply about $221 \times 2 = 442$ kWh of **energy**.

#### Your turn

> [!question] Faded example  
> On the same path, 100 of the homes each switch on a 1 kW air conditioner. Keep the stage percentages unchanged. Find the new load, the new generation, and the **rise** in generation.

> [!check]- Answer & Why
>
> - **Load:** $200 + 100 = 300$ kW.
> - **Generation:** $300 / 0.903 \approx 332$ kW.
> - **Rise:** $332 - 221 = 111$ kW.
>
> The load rose by 100 kW but generation had to rise by about 111 kW, because the extra power also suffers losses on the way. Holding the percentages fixed is a simplification: heavier current usually raises the fraction lost in wires.

### First-Principles Mechanism & Misconceptions

#### Why supply and use must match

A wire gives electricity a route. It has no compartment where unused power collects. So when load rises, the extra has to be supplied from sources as it happens, and when load falls, those sources have to put in less.

#### Misconception 1: "My electricity comes from one particular plant"

> [!question] Predict  
> Your neighbour signs up with a company advertising "power from our solar farm". The farm and her house are both on the shared grid. Do that farm's electrons now travel to her house?

> [!check]- Refute & Repair  
> **No.** All sources feed the shared network and all loads draw from it. Electricity carries no label, and a sales contract does not steer it. Where power flows depends on the physical connections and on what is being put in and drawn out.
>
> Most grids also use **alternating current**: the push reverses direction many times a second (60 full cycles per second in the Philippines). The electrons shuffle back and forth instead of making a trip from plant to house.
>
> **Repair:** the contract can decide *who gets paid* for putting power into the grid. It does not create a private route.

**A picture to hold:** several riders on one long bicycle, all driving a shared chain.

- **What maps:** the riders are generators, the chain is the grid, and the effort needed to turn the back wheel is the load. Asking which rider's push reached the wheel makes no sense. If the load gets heavier, the riders must push harder.
- **Where it breaks:** a chain is one loop moving one way, and one break stops everything. A grid branches, its current alternates, and it can have alternative routes.

**Boundary condition:** a lone diesel generator wired to one house *does* supply that particular house, because there is no shared network.

#### Misconception 2: "The wires hold a reserve of electricity"

> [!question] Predict  
> Every source feeding a grid vanishes at the same instant, but every wire stays intact. For how long do the lights run on what is left in the wires?

> [!check]- Refute & Repair  
> **No noticeable time.** Lines hold a minute amount of energy in the electric and magnetic fields around them, but it is not a usable reserve.
>
> **Repair:** think "conveyor of power", never "tank of electricity". Some grids have batteries, but a battery is separate equipment with limits and losses of its own. It must be charged using power supplied earlier. You cannot fill the wires the way you fill a fuel tank.

### Contrasting Cases

| Case | What happened | Which stage? | Key clue |
| --- | --- | --- | --- |
| A | A branch snaps the line on your street | Distribution | Neighbours across the road are still lit |
| B | A typhoon topples one transmission tower, and another route takes over | Transmission failure, **no blackout** | A broken part need not mean lost service |
| C | A large plant stops, and others cannot cover the shortfall | Generation | Wires can be intact while users lose supply |
| D | Rooftop solar panels power part of a house | Generation right beside the load | The stages are **jobs**, not fixed distances |
| **Non-example** | Your house's main switch is off | No grid stage failed | Only your house is dark, and the grid outside is working |

The lesson across A to C: your dead socket alone cannot locate the fault. Ask **who else is dark**, then trace upstream to what those places share.

### Exit Check

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Sketch the path from plant to socket. For each stage, write its job and one way it can fail.

> [!check]- Answer & Why  
> Plant (generation; a unit stops) → step-up transformer (raises voltage; equipment fails) → transmission lines (long-distance carrying; a tower falls) → substation (lowers voltage and splits routes; equipment fire) → distribution lines (local delivery; a branch breaks a wire) → house (load; total draw exceeds what can be supplied or carried).
>
> Voltage goes up for the long haul to cut current and therefore heating. It comes down near people for safe use.

> [!question] 2. Discrimination  
> Three neighbourhoods fed by different distribution lines from the same substation go dark together. Elsewhere in the city the lights are on. Where do you look first?

> [!check]- Answer & Why  
> At the **substation**, or the transmission supplying it, because that is what the three share. Three separate street-line faults at the same moment are possible but less likely, especially in calm weather. A storm could break several lines at once, so treat this as a first place to check, not a proof.

> [!question] 3. Novel transfer  
> A proposal says: "Our new remote plant puts out 50 MW, so it will cover the city's 50 MW load." Only 92% of what leaves the plant would reach city users. What is wrong, and what else must you check?

> [!check]- Answer & Why  
> Only $50 \times 0.92 = 46$ MW would arrive, leaving 4 MW short. Covering 50 MW would take $50 / 0.92 \approx 54.3$ MW leaving the plant.
>
> You must also check that a transmission route exists with enough room to carry it, and whether the plant can supply that power *at the times* the load occurs. Generation that cannot reach the load, or is absent when the load is there, does not cover it.

> [!question] 4. Spiral link: networks of independent parts  
> In the branching diagram, what goes dark if the link between points 1 and 3 breaks? What if distribution line 1 breaks?

> [!check]- Answer & Why
>
> - **Link 1–3:** possibly nothing. Plant A can still reach point 3 through point 2, provided that route can carry the extra power. This is redundancy.
> - **Line 1:** your street goes dark, while across the road stays lit. This is partial failure, and the diagram shows no backup route for your street.
>
> Redundancy belongs to particular paths, not automatically to the whole network.

### Retention Anchors

**Primitives**

- **Generation:** puts power in.
- **Transmission and distribution:** carry it, far and then locally.
- **Load:** what is drawing power right now.

**Causal edges**

- Higher voltage → less current for the same power → less heating in the wires.
- Losses → generation must exceed load.
- Load rises → sources must supply more, almost at once.
- Fault location plus available alternative routes → who goes dark.

**Refuted**

- ~~My power travels from one particular plant.~~ Sources and users share a network.
- ~~The wires keep a reserve.~~ They are a path, not a tank.

**Next:** you will use this map to follow the 14 August 2003 blackout.
