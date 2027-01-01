## Joules, Watts, and Watts per Square Metre

### Advance Organizer

**Where this fits:** You are building the ledger toolkit (Chapter 0). You can already track a stock with inflows and outflows. This unit gives the **energy ledger** its units.

**Problem it solves:** One report says a surface receives "40 W/m²". Another says it received "7 MJ". To compare them, or to catch a claim that mixes them up, you must convert between them.

**Refresher (ch00.it02):** A rate is an amount per time, and units that appear on both the top and the bottom of a calculation cancel.

| Question | Unit | Role in the ledger |
| --- | --- | --- |
| How much energy? | joule (J) | An amount |
| How fast is energy moving? | watt (W) | A rate |
| How fast, for each patch of surface? | W/m² | A rate shared over a surface |

In this unit, a **square metre** (m²) is one square patch of surface, 1 m long on each side. You will only count these patches. Converting between area units comes next, in ch00.it05.

---

> [!question] Entry Prediction  
> A kettle heater passes 1,000 W into water for 3 minutes. A small lamp gives out 10 W for a whole day (24 hours).
>
> Which one passes on more energy? Commit to a choice, and guess by how many times.

> [!check]- Answer & Why  
> The **small lamp** passes on 4.8 times as much.
>
> - Kettle: $1{,}000 \text{ J/s} \times 180 \text{ s} = 180{,}000 \text{ J}$
> - Lamp: $10 \text{ J/s} \times 86{,}400 \text{ s} = 864{,}000 \text{ J}$
>
> Watts tell you only **how fast**. A total also depends on **how long**. If you chose the kettle, you compared speeds when the question asked for amounts.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete scene

A lamp hangs over a stone floor tile. The tile covers 2 square metres (two 1 m squares side by side). You switch the lamp on, and the tile gets warmer.

Something is passing from the lamp to the tile. We call it **energy**: a countable amount that must be moved or changed in form for something to warm up, move or light up. Its unit is the **joule (J)**. One joule is about what it takes to lift a 100 g apple by 1 metre.

Suppose (made-up round numbers) that 80 J of energy lands on the tile every second.

| Time the lamp has been on | Energy delivered to the tile so far | How fast it is arriving |
| --- | --- | --- |
| 1 s | 80 J | 80 J each second |
| 10 s | 800 J | 80 J each second |
| 1 min | 4,800 J | 80 J each second |
| 5 min | 24,000 J | 80 J each second |

The middle column **grows**. The right column **stays the same**.

- The middle column is **energy**, an amount.
- The right column is **power**, the rate at which energy is moved or converted. Its unit is the **watt (W)**: $1 \text{ W} = 1 \text{ J/s}$.

So the lamp is delivering 80 W to the tile. "Delivered so far" does not mean "still in the tile", because a warm tile passes energy on to its surroundings.

#### Stage 2: The picture

The lamp takes 200 J from the wall socket each second, but only 80 J of that lands on the tile.

```mermaid
flowchart LR
    W["Wall socket"] -->|"200 J each second"| L["Lamp"]
    L -->|"80 J each second"| T[("Tile: stored energy is a stock")]
    L -->|"120 J each second"| R["Elsewhere: lamp body and room"]
    T -->|"energy passed on"| S["Air and floor"]
```

Now compare the same 80 W landing on different amounts of surface.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 245" width="100%" style="max-width:540px" role="img" aria-label="(svg_diagram) The same 80 watts spread over one square metre and over two square metres">  
<title>(svg_diagram) Same power, different power per area</title>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="270" y="18">(svg_diagram) Each dot = 10 J arriving every second</text>  
<text x="120" y="48">A: one square (1 m²)</text>  
<text x="380" y="48">B: two squares (2 m²)</text>  
<text x="120" y="208">80 W on 1 m²</text>  
<text x="120" y="230">= 80 W/m²</text>  
<text x="380" y="208">80 W on 2 m²</text>  
<text x="380" y="230">= 40 W/m²</text>  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<rect x="60" y="60" width="120" height="120" />  
<rect x="260" y="60" width="120" height="120" />  
<rect x="380" y="60" width="120" height="120" />  
</g>  
<g fill="currentColor">  
<circle cx="84" cy="100" r="7" /><circle cx="108" cy="100" r="7" /><circle cx="132" cy="100" r="7" /><circle cx="156" cy="100" r="7" />  
<circle cx="84" cy="140" r="7" /><circle cx="108" cy="140" r="7" /><circle cx="132" cy="140" r="7" /><circle cx="156" cy="140" r="7" />  
<circle cx="300" cy="100" r="7" /><circle cx="340" cy="100" r="7" /><circle cx="300" cy="140" r="7" /><circle cx="340" cy="140" r="7" />  
<circle cx="420" cy="100" r="7" /><circle cx="460" cy="100" r="7" /><circle cx="420" cy="140" r="7" /><circle cx="460" cy="140" r="7" />  
</g>  
</svg>

**Power per area** is the power divided by the number of square metres it is spread over. Its unit, **W/m²**, reads "watts per square metre": joules each second on each one-metre square. Our 2 m² tile receives $80 \div 2 = 40 \text{ W/m}^2$.

#### Stage 3: The abstract rule

$$
P = \frac{E}{t} \qquad E = P \times t \qquad \text{power per area} = \frac{P}{A}
$$

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $E$ | Energy moved or converted | J |
| $t$ | How long it went on | s |
| $P$ | Power | W = J/s |
| $A$ | Number of square metres | m² |

To go from a W/m² figure all the way back to joules, multiply by the surface and then by the time:

$$
\frac{\text{J}}{\text{s} \cdot \text{m}^2} \times \text{m}^2 \times \text{s} = \text{J}
$$

The m² cancels, then the s cancels, and only joules remain.

#### Worked Example 1: From joules to W/m²

**Given:** The 2 m² tile receives 24,000 J in 5 minutes, at a steady rate.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Put time in seconds | $5 \times 60 = 300 \text{ s}$ | A watt is defined per **second** |
| 2. Find the power | $24{,}000 \text{ J} \div 300 \text{ s} = 80 \text{ W}$ | Sharing the total over the seconds gives the rate |
| 3. Share over the surface | $80 \text{ W} \div 2 \text{ m}^2 = 40 \text{ W/m}^2$ | This gives the power on each one-metre square |

#### Worked Example 2: From W/m² back to a day's energy

**Given:** The tile receives a steady 40 W/m² on 2 m² for one full day.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Recover the whole tile's power | $40 \text{ W/m}^2 \times 2 \text{ m}^2 = 80 \text{ W}$ | Both squares receive energy |
| 2. Put the day in seconds | $24 \times 60 \times 60 = 86{,}400 \text{ s}$ | This matches the "per second" inside the watt |
| 3. Find the energy | $80 \text{ J/s} \times 86{,}400 \text{ s} = 6{,}912{,}000 \text{ J}$ | Amount = rate × time |
| 4. Use a prefix | $\approx 6.9 \text{ MJ}$ | Mega (M) means a million |

#### Faded Example: your turn

> [!question] Fill the gaps  
> A tile covering **half** a square metre receives 18,000 J in 10 minutes (600 s), at a steady rate.
>
> 1. Power = ______ W
> 2. Power per area = ______ W/m²
> 3. Energy in one full day at this rate = ______ MJ

> [!check]- Answer & Why
>
> 1. $18{,}000 \div 600 = 30 \text{ W}$. Divide by seconds to get a rate.
> 2. $30 \div 0.5 = 60 \text{ W/m}^2$. A whole square lit the same way would receive twice what this half square does, so the per-square figure is **larger** than 30.
> 3. $30 \times 86{,}400 = 2{,}592{,}000 \text{ J} \approx 2.6 \text{ MJ}$. Use the tile's power in watts here. If you use 60, you must also multiply by 0.5 m².

---

### First-Principles Mechanism & Misconceptions

#### Why these three quantities

- **Energy** is needed because it can be followed. It is not created or destroyed; it moves between places and changes form. That makes a ledger possible.
- **Power** is needed because totals depend on how long you watched. A rate lets you compare a 3-minute process with a day-long one.
- **Power per area** is needed because a larger surface can collect more. Dividing by the number of squares puts large and small surfaces on equal terms.

#### Misconception 1: "A watt is a stored amount of energy"

> [!question] Predict  
> A lamp gives out 40 W. After it has been on for 10 seconds, how many watts has it given out?

> [!check]- Answer & Why  
> **Refute:** "400 W" treats watts as something that piles up. What piles up is **joules**: $40 \text{ J/s} \times 10 \text{ s} = 400 \text{ J}$. The power is 40 W at second 1 and still 40 W at second 10.
>
> **Repair:** Read "W" as "joules each second". When the lamp is switched off, no watts are left over inside it. The flow is simply 0 J each second.

#### Misconception 2: "Energy gets used up"

> [!question] Predict  
> After a long time under the lamp, the tile stops getting warmer. The lamp is still delivering 80 W to it. Where is that energy going?

> [!check]- Answer & Why  
> **Refute:** "The tile uses it up" would make energy vanish from the ledger. It does not vanish. The warm tile is now passing 80 J each second to the air and floor.
>
> **Repair:** Apply change in stock = inflows − outflows, one second at a time.
>
| Moment | Into the tile | Out of the tile | Change in stored energy |
| --- | --- | --- | --- |
| Early, tile still cool | 80 J | 10 J | +70 J |
| Later, tile warmer | 80 J | 50 J | +30 J |
| Much later | 80 J | 80 J | 0 J |
>
> A warmer tile passes energy on faster, so the outflow grows until it matches the inflow. In everyday speech, "used up" means the energy has spread out as mild warmth that is hard to use again. It still exists.

#### Boundary conditions

| Watch for | What to do |
| --- | --- |
| The power a device **draws** differs from the power that **arrives** | State where you are measuring. The lamp draws 200 W, but the tile receives 80 W. |
| The power changes partway through | Use $E = P \times t$ on each steady stretch, then add. 80 W for 100 s, then 20 W for 100 s, gives $8{,}000 + 2{,}000 = 10{,}000$ J. |
| The light is bright in some spots and dim in others | One W/m² figure is total power divided by total squares. It hides the uneven spots. |
| A W/m² figure has no surface or direction | Ask which surface, and whether the energy is going in or out. |

---

### Contrasting Cases

#### Same ideas, different behaviour

| Case | Power | Time or surface | Result | What it shows |
| --- | --- | --- | --- | --- |
| A: Kettle heater | 1,000 W | 3 min | 180,000 J | High power can give a modest total |
| B: Small lamp | 10 W | 24 h | 864,000 J | Low power adds up over a long time |
| C: Lamp on 1 square | 80 W | 1 m² | 80 W/m² | Concentrated |
| D: Same lamp power on 4 squares | 80 W | 4 m² | 20 W/m² | Same power, spread thinner |

#### A look-alike that is not power

Battery labels often use the **watt-hour (Wh)**: the energy moved by 1 W kept up for 1 hour.

$$
1 \text{ Wh} = 1 \text{ J/s} \times 3{,}600 \text{ s} = 3{,}600 \text{ J}
$$

| Statement | What kind of quantity | Why |
| --- | --- | --- |
| "This battery holds 15 Wh" | **Energy** (54,000 J) | Watts × time gives an amount |
| "This charger delivers 15 W" | **Power** | It says how fast energy moves |
| "This battery holds 15 W" (non-example) | Meaningless | A rate cannot be held in store |
| "The tile received 5 MJ" | Energy only | Without a time you cannot find watts; you also need the surface to find W/m² |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> A lamp runs for an hour and is then switched off. Explain what happens to the **power** and what has happened to the **energy** it gave out.

> [!check]- Answer & Why  
> The power was a flow of joules per second, so it drops to zero when the lamp is off. Nothing called "watts" was saved up. The energy given out over the hour has not disappeared. It is either still stored in warmed objects or has been passed on to other places. A full answer separates the **rate** (stops) from the **amount** (still has to be accounted for).

> [!question] 2. Discrimination  
> Which statements make sense? Fix the ones that do not.
>
> - (a) "The heater stores 1,500 W."
> - (b) "The heater delivered 5.4 MJ in one hour."
> - (c) "The lamp used up 360,000 J, so that energy no longer exists."
> - (d) "The surface receives 25 W/m²."

> [!check]- Answer & Why
>
> - (a) **Does not make sense.** A watt is a rate. Say "the heater delivers 1,500 W".
> - (b) **Makes sense.** It is an amount over a stated time: $5{,}400{,}000 \div 3{,}600 = 1{,}500$ W, if steady.
> - (c) **Wrong.** The lamp converted and passed on that energy. It still belongs somewhere in the ledger.
> - (d) **Makes sense.** It is a rate for each one-metre square. A total in joules would also need the surface and the time.

> [!question] 3. Novel transfer: audit an assessment  
> An impact assessment for a seedling nursery says: "The warming mat delivers 150 W/m² to 3 m² of trays. Over one 8-hour night, that totals 3,600 J."
>
> Check the total. If it is wrong, find the likely mistake.

> [!check]- Answer & Why
>
> - Power: $150 \times 3 = 450$ W
> - Time: $8 \times 3{,}600 = 28{,}800$ s
> - Energy: $450 \times 28{,}800 = 12{,}960{,}000$ J $\approx 13$ MJ
>
> The report is too small by a factor of 3,600. The likely mistake is $450 \times 8 = 3{,}600$, which multiplies watts by **hours**. That gives 3,600 **Wh**, wrongly labelled as joules. Also note that 13 MJ is the energy delivered to the trays. The claim does not tell you how much electricity the mat draws.

> [!question] 4. Spiral link: rates, units and stocks  
> A tile receives a steady 80 W and passes on a steady 50 W for 2 minutes. By how much does its stored energy change? Show the units cancelling. What would have to happen for the change to become zero?

> [!check]- Answer & Why  
> Net rate into the stock: $80 - 50 = 30 \text{ J/s}$.
>
> $$
> 30 \, \frac{\text{J}}{\text{s}} \times 120 \text{ s} = 3{,}600 \text{ J}
> $$
>
> The stored energy **rises** by 3,600 J, because inflow exceeds outflow. The s cancels, leaving an amount. The change becomes zero when outflow equals inflow, here 80 W each way. Energy would still be moving through the tile.

---

### Retention Anchors

**Primitives**

- **Energy (J):** an amount that moves or changes form.
- **Power (W = J/s):** how fast energy moves or changes form.
- **Power per area (W/m²):** power shared over one-metre squares.

**Causal edges**

- Power × time → energy delivered.
- Same power on more squares → fewer W/m².
- W/m² × square metres × seconds → joules.
- Power in greater than power out → stored energy rises.
- Power in equal to power out → stored energy holds steady while energy keeps flowing.

**Refuted misconceptions**

- ~~A watt is a stored amount.~~ A watt is a joule **each second**.
- ~~Energy gets used up.~~ It is moved or converted, and the ledger must say where it went.

**One-line audit habit:** For any energy claim, ask: *amount or rate? over what time? on what surface? measured where?*
