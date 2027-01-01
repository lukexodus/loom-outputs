## Warmer Things Glow Harder: How a Planet Finds Its Temperature

### Advance Organizer

In **The Planet's Bank Statement** you booked sunlight coming in and heat going out, and the difference was the energy imbalance. This unit answers the next question: **if the books don't balance, what happens next, and where does it stop?** You need this to judge any claim of the form "this change adds heat, so temperature will…".

Three refreshers:

- **Planet ledger:** absorbed sunlight = incoming × (1 − albedo), where albedo is the fraction reflected, and outgoing heat leaves as **infrared** (radiation like light, but invisible to our eyes).
- **Time series:** the slope of a temperature graph tells you how fast temperature is changing over that stretch.
- **Stepped simulation:** you update a stock one time step at a time, using new = old + change.

> [!question] Entry Prediction  
> A bare planet starts very cold, at −40 °C. It steadily absorbs 238 W/m² of sunlight but gives off only about 168 W/m² of heat. Sunlight and albedo never change. What happens?
>
> A. It warms at the same rate forever.  
> B. It warms quickly at first, then more slowly, and levels off.  
> C. It warms until it stops giving off heat, then stays put.  
> D. It stays at −40 °C.
>
> Write down your letter and one reason.

> [!check]- Answer & Why  
> **B.** The surplus warms the planet, and a warmer planet gives off more heat. That shrinks the surplus, so warming slows. It levels off when heat out equals sunlight absorbed.
>
> A assumes the outflow never changes. C mixes up "no *net* change" with "no flow". D would require inflow to equal outflow, and here it doesn't.

---

### Intuition to Formalism

#### Concrete: a leaky bucket

A tap runs steadily into a bucket with holes up its side. When the water is shallow, only a little leaks out, so the level rises. Deeper water covers more holes and pushes harder, so the leak grows. At one particular depth, the leak matches the tap and the level holds.

<!-- tapestry-visual:start id=ch01.it04.v1 -->
![Two buckets under identical taps. The shallow one has weak side jets and a rising level. The deep one has strong side jets that match the tap, and its level holds steady.](Attachments/ch01_it04_v1.webp)
*Same tap, different depths: deeper water leaks harder, until leak matches tap.*
<!-- tapestry-visual:end id=ch01.it04.v1 -->

| In the bucket | On the planet |
| --- | --- |
| Tap | Absorbed sunlight |
| Water level | Temperature |
| Side jets | Emitted heat |
| Level holding steady | Temperature holding steady |

**Where the analogy breaks:**

- An empty bucket leaks nothing, but a planet at 0 °C is far from "empty": it still gives off a lot of heat.
- The bucket's numbers don't match a planet's. Only the direction carries over: **higher level, bigger outflow**.
- Water level measures stored water directly. Temperature is a reading that goes up and down with stored heat.

#### Representational: how much does a warm surface give off?

Physicists have measured the heat given off by surfaces at many temperatures. These values are for an ideal dull-black surface, which good laboratory surfaces come very close to.

| Surface temperature | Heat emitted (W/m²) |
| --- | --- |
| −40 °C | 168 |
| −30 °C | 198 |
| −20 °C | 233 |
| −10 °C | 272 |
| 0 °C | 316 |
| 10 °C | 364 |

The pattern is that **emission rises with temperature**, and the curve gets steeper as it goes. Put that curve on the same axes as a fixed 238 W/m² of absorbed sunlight:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Emitted and absorbed power against temperature (svg_diagram)</title>  
<line x1="80" y1="320" x2="610" y2="320" stroke="currentColor" />  
<line x1="80" y1="320" x2="80" y2="30" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="80" y="340">−40</text><text x="184" y="340">−30</text><text x="288" y="340">−20</text><text x="392" y="340">−10</text><text x="496" y="340">0</text><text x="600" y="340">10</text>  
<text x="340" y="366">Temperature (°C)</text>  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="72" y="324">150</text><text x="72" y="268">200</text><text x="72" y="212">250</text><text x="72" y="156">300</text><text x="72" y="100">350</text><text x="72" y="44">400</text>  
</g>  
<text x="90" y="34" fill="currentColor">W/m²</text>  
<line x1="80" y1="221.4" x2="600" y2="221.4" stroke="`#d98200`" stroke-width="3" />  
<polyline points="80,300.4 184,266.2 288,227 392,183.4 496,134.1 600,79.8" fill="none" stroke="`#d6336c`" stroke-width="3" />  
<line x1="152.8" y1="276.7" x2="152.8" y2="221.4" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="496" y1="134.1" x2="496" y2="221.4" stroke="currentColor" stroke-dasharray="4 3" />  
<circle cx="302.6" cy="221.4" r="6" fill="currentColor" />  
<g fill="currentColor">  
<text x="100" y="212">in &gt; out: warms</text>  
<text x="504" y="182">out &gt; in: cools</text>  
<text x="312" y="244">settles near −18.6 °C</text>  
<text x="590" y="68" text-anchor="end">emitted (rises with T)</text>  
<text x="590" y="240" text-anchor="end">absorbed 238 (fixed)</text>  
</g>  
<line x1="170" y1="305" x2="260" y2="305" stroke="currentColor" stroke-width="2" />  
<polygon points="270,305 258,300 258,310" fill="currentColor" />  
<line x1="470" y1="305" x2="355" y2="305" stroke="currentColor" stroke-width="2" />  
<polygon points="345,305 357,300 357,310" fill="currentColor" />  
</svg>

*Figure (svg_diagram): The vertical gap between the lines is the imbalance. It points the temperature toward the crossing from either side.*

#### Worked example: step the planet through time

We need one more number: how far temperature moves in a year for each W/m² of imbalance. Call it $k$. It depends on how much material has to be warmed, and here we simply hand it to you: $k = 0.1$ °C per year for each W/m².

Each year, do four things:

1. **Look up emission** at the current temperature, because outflow depends on the present state.
2. **Find the imbalance:** absorbed − emitted, which tells you the direction and strength of the push.
3. **Convert it to a temperature change:** $k$ × imbalance.
4. **Update**, then repeat with the new temperature.

The emitted values below are read from the smooth curve through the measurements.

| Year | Start (°C) | Emitted | Imbalance | Change (°C) | End (°C) |
| --- | --- | --- | --- | --- | --- |
| 1 | −40.00 | 167.5 | +70.5 | +7.05 | −32.95 |
| 2 | −32.95 | 188.7 | +49.3 | +4.93 | −28.02 |
| 3 | −28.02 | 204.7 | +33.3 | +3.33 | −24.69 |
| 4 | −24.69 | 216.1 | +21.9 | +2.19 | −22.50 |

The steps shrink: 7, then 5, then 3, then 2 degrees. Nobody told the planet to slow down. The slowing comes from recalculating emission every year.

#### Abstract: the invariant rule

$$
\text{imbalance} = \text{absorbed} - \text{emitted}(T)
$$

$$
T_{\text{new}} = T + k \times \text{imbalance}
$$

The **equilibrium temperature** $T^*$ is the temperature at which the two flows match:

$$
\text{emitted}(T^*) = \text{absorbed}
$$

"Equilibrium" here means the temperature has no reason to change. You can find **where** it settles without any loop: find the temperature whose emission equals the absorbed power. To find **how quickly**, you need $k$ and the loop.

---

### First-Principles Mechanism & Misconceptions

#### Why it settles

Atoms and molecules in a warmer object jostle more vigorously, and the object gives off more radiation. So warming raises the outflow, which eats into the surplus that caused the warming. Cooling does the reverse.

This is a **self-restoring response**: move the temperature away from $T^*$ in either direction, and the resulting imbalance pushes it back.

```mermaid
flowchart LR
    A["Absorbed sunlight (held fixed)"] -->|adds| G["Imbalance = absorbed − emitted"]
    G -->|"positive warms, negative cools"| T["Temperature"]
    T -->|"warmer emits more"| E["Emitted heat"]
    E -->|subtracts| G
```

#### Misconception 1: "Any imbalance keeps the planet warming forever"

> [!question] Predict  
> Year 1 warmed the planet by 7.05 °C. Using only that number, someone forecasts the temperature after 10 years. What do they get, and what is wrong with it?

> [!check]- Answer & Why  
> **Their forecast:** −40 + 10 × 7.05 = **+30.5 °C**.
>
> **Refute:** At 30.5 °C the planet would emit far more than 238 W/m², so it would be cooling. It could never have climbed there under this sunlight.
>
> **Repair:** An imbalance changes the temperature, and the temperature changes the imbalance. In the loop, the planet is near −19 °C by year 10. The first slope is not a long-term trend.

#### Misconception 2: "At equilibrium, energy stops flowing"

> [!question] Predict  
> The planet has settled at −18.6 °C. In one second, how much energy arrives at an average square metre, and how much leaves?

> [!check]- Answer & Why  
> **238 J arrives and 238 J leaves.**
>
> **Refute:** If emission stopped, sunlight would still be arriving, so the imbalance would be +238 W/m² and the planet would warm again.
>
> **Repair:** Equilibrium means **zero net flow**, not zero flow. The stored heat holds steady because equal amounts enter and leave, like the full bucket with the tap still running.

#### The loop in code

```python
def emitted(T):                          # W/m², with T in °C
    return 5.67e-8 * (T + 273.15)**4     # smooth curve that matches the table

absorbed = 340 * (1 - 0.30)              # 238 W/m²
k = 0.1                                  # °C per year per W/m²
T = -40.0

for year in range(1, 31):
    imbalance = absorbed - emitted(T)    # recalculated EVERY year
    T = T + k * imbalance
    print(year, round(T, 1), round(imbalance, 1))
```

Treat `emitted` as a ready-made lookup; you don't need to derive it. The run reaches about −19.6 °C in year 7 and is within 0.1 °C of −18.6 °C by about year 12. In this run, roughly two-thirds of the remaining gap survives each year.

> [!question] Faded Example: start too warm  
> Same planet, but it starts at 0 °C. Year 1 is done. Complete years 2 and 3 (absorbed = 238, $k = 0.1$).
>
| Year | Start (°C) | Emitted | Imbalance | Change (°C) | End (°C) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.00 | 315.6 | −77.6 | −7.76 | −7.76 |
| 2 | −7.76 | 281.3 | ? | ? | ? |
| 3 | ? | 263.4 | ? | ? | ? |

> [!check]- Answer & Why  
> **Year 2:** imbalance −43.3, change −4.33, end **−12.09 °C**.
>
> **Year 3:** start −12.09, imbalance −25.4, change −2.54, end **−14.63 °C**.
>
> The planet emits more than it absorbs, so it cools. Cooling lowers emission, so each drop is smaller than the last. It heads to the same −18.6 °C that the cold start reached.

#### Boundary conditions: what this model does not say

- **Sunlight and albedo are held fixed.** If either changes, the equilibrium moves.
- **It is not yet the real Earth.** The model gives about −19 °C, but Earth's measured average near the ground is about 15 °C. This bare-planet ledger leaves out something the air does, which the next unit adds.
- **Real settling is slower and more drawn out,** partly because the ocean is deep. Don't quote "12 years" as a fact about Earth.
- **The loop's steps must be small enough.** Set `k = 1` and the temperature swings wildly. That is a fault of the oversized step, not planetary behaviour.
- **Weather is not climate.** $T$ is a whole-planet average followed over years. A cold week in one city does not show that the planet's balance has shifted.
- **Not everything returns.** We showed self-restoring behaviour for *this* rule. Don't assume a damaged forest or lake will retrace its path to its old state.

---

### Contrasting Cases

| Case | What differs | Where it ends | How it gets there |
| --- | --- | --- | --- |
| A. Cold start, −40 °C | Starting point | −18.6 °C | Warms, with shrinking steps |
| B. Warm start, 0 °C | Starting point | −18.6 °C | Cools, with shrinking steps |
| C. Albedo falls to 0.25 | Absorbed rises to 255 | About −14 °C (**new** equilibrium) | Warms from the old value, then levels off |
| D. $k$ = 0.05 instead of 0.1 | More material to warm | −18.6 °C | Same destination, slower |
| **Non-example:** tank with a fixed-rate pump | Outflow ignores the level | No settling level if tap ≠ pump | Fills or drains at a steady rate until full or empty |

The non-example shows what does the work. Having an inflow and an outflow is not enough. **The outflow has to respond to the level.** If the tap and pump happen to match, the tank holds at *any* level, and nothing pulls it back to a particular one.

> [!question] Faded Code: darken the planet (case C)  
> The settled planet's albedo drops from 0.30 to 0.25. Fill in the four blanks, then predict the direction and size of the first step.
>
> 
>
```python
absorbed = 340 * (1 - ____)
T = ____
for year in range(30):
    imbalance = ____
    T = ____
```

> [!check]- Answer & Why
>
> 
>
```python
absorbed = 340 * (1 - 0.25)          # 255 W/m²
T = -18.6                            # start from the old equilibrium
for year in range(30):
    imbalance = absorbed - emitted(T)
    T = T + 0.1 * imbalance
```
>
> At the start, emission is still 238, so the imbalance is +17 and the first step is **+1.7 °C**. Temperature changes only after the imbalance has had time to act. It settles near −14 °C, where emission reaches 255.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> In two or three sentences and no formulas, explain why a planet with a surplus warms more and more slowly.

> [!check]- Answer & Why  
> The surplus raises the temperature. A warmer planet emits more heat while absorbed sunlight stays the same, so the surplus shrinks. A smaller surplus means a smaller warming each year.
>
> A complete answer includes the middle link: **emission rises with temperature**. "It approaches equilibrium" only names the result.

> [!question] 2. Discrimination  
> Which change moves the equilibrium temperature: (a) starting hotter, (b) having more water to warm, or (c) reflecting more sunlight?

> [!check]- Answer & Why  
> **Only (c).** It changes the absorbed power, so a different emission, and therefore a different temperature, is needed to match it. Here the new equilibrium is colder.
>
> (a) changes only where you begin. (b) lowers $k$, which changes how fast you arrive.

> [!question] 3. Write the loop from a blank page  
> A planet receives a global average of 500 W/m², has albedo 0.20, starts at −20 °C and has $k = 0.1$. You may reuse `emitted(T)`. Write the loop. Before "running" it, predict where it settles using the table (20 °C emits 419 W/m²).

> [!check]- Answer & Why
>
> 
>
```python
absorbed = 500 * (1 - 0.20)          # 400 W/m²
T = -20.0
for year in range(30):
    imbalance = absorbed - emitted(T)
    T = T + 0.1 * imbalance
    print(T)
```
>
> **Prediction:** 400 lies between 364 (10 °C) and 419 (20 °C), so it settles at about **17 °C**.
>
> **Speed:** emission starts at 233, so the first step is about +17 °C, and later steps shrink.
>
> Check that `imbalance` is calculated **inside** the loop. If it sits outside, the surplus never shrinks and you have built Misconception 1.

> [!question] 4. Transfer: audit an impact assessment  
> A report says: "A land-cover change lowers planetary albedo from 0.30 to 0.29. In this bare-planet model, year-one warming is 0.34 °C, so warming after 100 years will be 34 °C."
>
> Check both claims. The planet starts settled at −18.6 °C, incoming is 340 W/m² and $k = 0.1$.
>
| Temperature | Emitted (W/m²) |
| --- | --- |
| −19 °C | 236.6 |
| −18 °C | 240.3 |
| −17 °C | 244.1 |

> [!check]- Answer & Why  
> **Year one is right.** Absorbed = 340 × 0.71 = 241.4, the imbalance is 241.4 − 238 = 3.4, and 0.1 × 3.4 = **0.34 °C**.
>
> **The 100-year claim is wrong.** It treats the first imbalance as permanent. Emission reaches 241.4 between −18 and −17 °C, at about −17.7 °C. Total warming in this model is about **0.9 °C**, not 34 °C.
>
> A sound report would recalculate emission as temperature changes. It should also say that a bare-planet model is too simple to forecast real Earth.

> [!question] 5. Spiral link: the ledger rule  
> In this unit's simulation, name the stock, the inflow and the outflow. What is new compared with a simulation where both flows are fixed?

> [!check]- Answer & Why  
> **Stock:** stored heat, which we track through temperature. **Inflow:** absorbed sunlight. **Outflow:** emitted heat.
>
> **New:** the outflow depends on the current state, so it must be recalculated at every step.
>
> The ledger rule itself is unchanged: only actual flows move a stock. The same test applies to a carbon offset, where a promised removal on paper changes nothing until carbon is really taken out, and it counts only while it stays out.

---

### Retention Anchors

**Primitives**

- **Emission rises with temperature:** a warmer surface gives off more power per square metre.
- **Self-restoring response:** moving away from balance creates an imbalance that pushes back.
- **Equilibrium temperature:** the temperature where emitted = absorbed.

**Causal edges**

- Surplus → warming → more emission → smaller surplus
- Deficit → cooling → less emission → smaller deficit
- Absorbed power changes → equilibrium temperature moves
- More material to warm (smaller $k$) → slower approach, same equilibrium

**Refuted misconceptions**

- ✗ "Any imbalance warms the planet forever." ✓ Under fixed absorption in this model, warming shrinks the imbalance to zero.
- ✗ "Equilibrium means energy stops flowing." ✓ Energy keeps flowing in and out at equal rates.
