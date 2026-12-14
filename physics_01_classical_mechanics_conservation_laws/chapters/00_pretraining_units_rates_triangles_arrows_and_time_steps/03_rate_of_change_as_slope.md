## Rate of Change as Slope

**Refreshers**

- **Units (ch00.it01):** every quantity is a number × a unit, and both sides of an equation must have matching dimensions.
- **Graphs:** the point $(2, 60)$ means "go 2 along the horizontal axis, then 60 up the vertical axis".

### Advance Organizer

Mechanics keeps asking **"how fast is this changing?"** This unit builds one tool that answers it for any quantity: water in a tank, the reading on a car's trip-meter, the mass of a leaking bag.

It also matters for conservation laws later. A **conserved** quantity is one whose total stays the same, so its rate of change is zero at every moment.

| Question | Tool in this unit |
| --- | --- |
| How fast did it change over a stretch of time? | average rate |
| How fast is it changing right now? | instantaneous rate |
| Is it going up or down? | the sign of the slope |

> [!question] Entry Prediction  
> Write down both answers before reading on.
>
> 1. Tank A holds 200 L, with the tap shut and no leak. Tank B holds 15 L, with a hose running into it. Which tank's amount of water is changing faster?
> 2. A bus's trip-meter goes from 0 km to 6 km in 15 minutes. Must it have been climbing by 0.4 km per minute at minute 7?

> [!check]- Answer & Why
>
> 1. **Tank B.** Its contents are changing. Tank A holds more water, but that amount is not changing at all. *How much there is* and *how fast it changes* are different questions.
> 2. **No.** The value $6 \div 15 = 0.4$ km per minute summarises the whole 15 minutes. At minute 7 the bus might have been stopped, or moving much faster.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete tank

In this unit, a tank's **level** means the amount of water in it, in litres (L).

A tank starts with 20 L. A tap fills it for 2 minutes, everything is shut for 3 minutes, and then a drain is open for 4 minutes. We assume the flow is steady within each stage.

| Moment | A | B | C | D |
| --- | --- | --- | --- | --- |
| Time $t$ (min) | 0 | 2 | 5 | 9 |
| Level (L) | 20 | 60 | 60 | 20 |

#### Step 2: The same story as a picture

**Figure 1 (svg_diagram): tank level against time**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img">  
<title>Tank level against time (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2"><path d="M60 200H500M60 150H500M60 100H500M60 50H500M156 250V40M300 250V40M492 250V40" /></g>  
<path d="M60 30V250H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,200 156,100 300,100 492,200" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<g fill="`#2563eb`"><circle cx="60" cy="200" r="4" /><circle cx="156" cy="100" r="4" /><circle cx="300" cy="100" r="4" /><circle cx="492" cy="200" r="4" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="68" y="217">A</text><text x="150" y="90">B</text><text x="298" y="90">C</text><text x="494" y="190">D</text>  
<text x="56" y="268">0</text><text x="152" y="268">2</text><text x="296" y="268">5</text><text x="488" y="268">9</text>  
<text x="36" y="254">0</text><text x="32" y="204">20</text><text x="32" y="154">40</text><text x="32" y="104">60</text><text x="32" y="54">80</text>  
<text x="245" y="290">time (min)</text><text x="66" y="30">level (L)</text>  
</g>  
</svg>

#### Step 3: Worked example, rate over a stretch

The symbol $\Delta$ (Greek "delta") means **"change in"**, always worked out as **later value − earlier value**.

**Find the rate from A to B.**

1. Change in level: $\Delta \text{level} = 60 - 20 = +40$ L. *Why: a rate describes change, so the starting 20 L must be subtracted off.*
2. Change in time: $\Delta t = 2 - 0 = 2$ min. *Why: 40 L in 2 minutes is very different from 40 L in 2 hours.*
3. Divide: $40 \text{ L} \div 2 \text{ min} = +20$ L/min. *Why: dividing gives the change for each single minute.*

**Find the rate from C to D.**

$$
\frac{20 - 60}{9 - 5} = \frac{-40 \text{ L}}{4 \text{ min}} = -10 \text{ L/min}
$$

The minus sign comes out of "later − earlier". It says the level is **falling**.

**Find the rate from B to C:** $(60 - 60) \div 3 = 0$ L/min. The level is high, but it is not changing.

#### Step 4: The abstract rule

$$
\text{average rate} = \frac{\Delta \text{quantity}}{\Delta t}
$$

On a graph, $\Delta \text{quantity}$ is the **rise** and $\Delta t$ is the **run**. Rise ÷ run is called the **slope** of the straight line joining the two points. So an average rate *is* a slope.

| Line goes (left to right) | Sign of slope | Tank meaning |
| --- | --- | --- |
| uphill | positive | filling |
| flat | zero | level unchanged |
| downhill | negative | draining |

A steeper line on the *same axes* means a faster change. Stretching an axis can change how steep a line looks, so always calculate from the numbers and units.

> [!question] Faded Example  
> A second tank holds 50 L at $t = 3$ min and 38 L at $t = 7$ min. Fill in the blanks.
>
> 1. $\Delta \text{level} = \_\_\_ - \_\_\_ = \_\_\_$ L
> 2. $\Delta t = \_\_\_$ min
> 3. Average rate $= \_\_\_$, which means the tank is, overall, $\_\_\_$.

> [!check]- Answer & Why
>
> 1. $38 - 50 = -12$ L (later − earlier).
> 2. $7 - 3 = 4$ min. The time is a change too, not the clock reading 7.
> 3. $-12 \div 4 = -3$ L/min, so the tank is draining overall. It lost 3 L per minute *on average*. Two readings cannot tell you what happened in between.

---

#### Step 5: What about one single instant?

Now water flows in faster and faster. In this example the level follows $\text{level} = 5t^2$, with level in litres and $t$ in minutes (the 5 carries the unit L/min²).

**How fast is the tank filling at exactly $t = 2$ min?**

At one instant, $\Delta t = 0$ and $\Delta \text{level} = 0$, and $0 \div 0$ has no value. So we use short stretches next to $t = 2$ and make them **shorter and shorter**.

| Stretch after 2 min | Average rate (L/min) | Stretch before 2 min | Average rate (L/min) |
| --- | --- | --- | --- |
| 2 to 3 | 25 | 1 to 2 | 15 |
| 2 to 2.5 | 22.5 | (not needed) |  |
| 2 to 2.1 | 20.5 | 1.9 to 2 | 19.5 |
| 2 to 2.01 | 20.05 | 1.99 to 2 | 19.95 |

A sample row: from 2 to 2.1 min, the level goes from $20$ to $5 \times 2.1^2 = 22.05$ L, so the rate is $2.05 \div 0.1 = 20.5$ L/min.

Both sides close in on **20 L/min**. That shared value is the **instantaneous rate** at $t = 2$.

#### Step 6: The picture of zooming in

If you magnify a smooth curve around one point, it looks more and more like a straight line. That line is the **tangent line** at the point. Its slope is the instantaneous rate.

**Figure 2 (svg_diagram): curve, one-minute joining line (dashed) and tangent line at 2 min**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" role="img">  
<title>Tangent line and joining line on a filling curve (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2"><path d="M60 164H500M60 68H500M200 260V20M340 260V20M480 260V20" /></g>  
<path d="M60 15V260H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 260Q270 260 480 44" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<line x1="200" y1="260" x2="480" y2="68" stroke="`#dc2626`" stroke-width="2" />  
<line x1="340" y1="164" x2="480" y2="44" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<circle cx="340" cy="164" r="5" fill="`#2563eb`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="56" y="277">0</text><text x="196" y="277">1</text><text x="336" y="277">2</text><text x="476" y="277">3</text>  
<text x="36" y="264">0</text><text x="32" y="168">20</text><text x="32" y="72">40</text>  
<text x="240" y="295">time (min)</text><text x="66" y="22">level (L)</text>  
<text x="415" y="135">tangent</text><text x="365" y="90">2 to 3 min</text>  
</g>  
</svg>

**Worked example: reading a tangent line**

1. Pick two points **on the tangent line**, far apart: $(1, 0)$ and $(3, 40)$. *Why the line: its slope is what we want. Why far apart: a small reading error then matters less.*
2. Calculate the slope: $(40 - 0) \div (3 - 1) = +20$ L/min. *Why this matches the table: the tangent is what the shrinking joining lines settle towards.*

On a hand-drawn graph, a tangent gives an **estimate**, because you judge by eye how the line should lie.

> [!question] Faded Example  
> For the same tank, find the rate at $t = 1$ min, where the level is 5 L.
>
| Stretch | Average rate (L/min) |
| --- | --- |
| 1 to 2 | 15 |
| 1 to 1.1 | 10.5 |
| 1 to 1.01 | ___ |
| 0.99 to 1 | ___ |
>
> Instantaneous rate at 1 min ≈ ___. The tangent there passes through $(3, \_\_\_)$.

> [!check]- Answer & Why
>
> - 1 to 1.01: $(5.1005 - 5) \div 0.01 = 10.05$
> - 0.99 to 1: $(5 - 4.9005) \div 0.01 = 9.95$
> - Both sides close in on **10 L/min**.
> - The tangent starts at $(1, 5)$ and rises 10 L per minute for 2 minutes, so it passes through $(3, 25)$.
>
> The level at 1 min is 5 L, while the rate is 10 L/min. They are different quantities with different units.

---

### First-Principles Mechanism & Misconceptions

#### Why the method works

A rate compares two changes, so it needs two different moments. An instantaneous rate is the value those comparisons **approach** as the two moments squeeze together. It works for a smooth graph because, up close, the curve is nearly straight, so every tiny stretch gives nearly the same slope.

```mermaid
flowchart TD
    Q["How fast is a quantity changing?"] --> W{"Over a stretch, or at one instant?"}
    W -->|"Stretch"| A["Average rate: change in quantity ÷ change in time"]
    W -->|"Instant"| Z{"Zoomed in, is it one straight line through the point?"}
    Z -->|"Yes"| T["Instantaneous rate: slope of the tangent line"]
    Z -->|"No: corner or jump"| N["No single instantaneous rate"]
    A --> S["Sign: positive is net rise, negative is net fall, zero is no net change"]
    T --> S2["Sign: positive is rising, negative is falling, zero is momentarily level"]
```

#### Misconception 1: "A large value means a large rate"

> [!question] Predict  
> A full 1000 L tank sits undisturbed all night. What is its rate of change at midnight?

> [!check]- Answer & Why  
> **Refute:** the rate is **0 L/min**, despite the large value. Every stretch of time around midnight has $\Delta \text{level} = 0$.
>
> **Repair:** the *value* is the height of the graph. The *rate* is the slope of the graph. Ask "is it changing?", not "is there a lot?"

#### Misconception 2: "The average rate holds at every instant"

A car's trip-meter (distance counter) gives this simplified record, with a steady climb while moving and a stop at a red light.

| Time (min) | 0 | 4 | 6 | 10 |
| --- | --- | --- | --- | --- |
| Trip-meter (km) | 0 | 2.4 | 2.4 | 4.8 |

> [!question] Predict  
> Find the average rate over all 10 minutes. Then find the rate at minute 5.

> [!check]- Answer & Why  
> The average is $4.8 \div 10 = 0.48$ km/min. At minute 5 the rate is $0$ km/min, because the car is stopped.
>
> **Refute:** in this record the meter climbs at 0.6 km/min while moving and 0 while stopped. It *never* climbs at 0.48 km/min.
>
> **Repair:** an average is the single steady rate that *would* give the same total change in the same total time. It uses only the end readings and hides everything between them.

#### Boundary: where the model breaks

At point **B** in Figure 1, stretches just before give $+20$ L/min and stretches just after give $0$ L/min. Zooming in never removes the bend. The two sides disagree, so **there is no single instantaneous rate at a sharp corner**. You can still state the rate just before and just after.

A **jump** is worse. Suppose the graph is modelled as leaping by 30 L in no time when a bucket is dumped in. A 0.1 min stretch containing the jump gives 300 L/min, and a 0.01 min stretch gives 3000 L/min. The values never settle.

Real pouring takes some time. Corners and jumps are features of a simplified model, and a finer record might show a smooth but very quick change.

---

### Contrasting Cases

| Case | Value | Rate | What it shows |
| --- | --- | --- | --- |
| Full tank, tap shut | high (200 L) | 0 L/min | large value, no change |
| Nearly empty tank, hose on | low (15 L) | +12 L/min | small value, fast change |
| Tank P filling | any | +4 L/min | the **larger filling rate** |
| Tank Q draining | any | −6 L/min | the **faster change** |
| Tank in Figure 1, A to D | 20 L at both ends | average 0 L/min | zero average, yet not constant |
| **Non-example:** point B | 60 L | no single value | a corner has no one tangent line |

Two phrases need care. **"Largest filling rate"** means the most positive value, and $+4$ is greater than $-6$. **"Fastest change"** compares sizes and ignores the sign, and 6 is greater than 4.

---

### Exit Check (Unassisted Production)

Answer all four without looking back.

> [!question] 1. Mechanism recall  
> Why can't you find an instantaneous rate by setting $\Delta t = 0$? What do you do instead, and when does that fail?

> [!check]- Answer & Why  
> With $\Delta t = 0$, the quantity has had no time to change, giving $0 \div 0$, which has no value. Instead, find average rates over shorter and shorter stretches on both sides, and take the value they approach. On a graph, this is the slope of the tangent line.
>
> It fails at a corner, where the two sides approach different values, and at a jump, where the ratios grow without settling.

**Figure 3 (svg_diagram): a tank over 10 minutes, with tangent lines at P and R**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" role="img">  
<title>Tank level curve with moments P, Q, R and S (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.18"><path d="M60 246H500M60 222H500M60 198H500M60 174H500M60 150H500M60 126H500M60 102H500M60 78H500M60 54H500M60 30H500M104 270V30M148 270V30M192 270V30M236 270V30M280 270V30M324 270V30M368 270V30M412 270V30M456 270V30M500 270V30" /></g>  
<path d="M60 20V270H505" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 246C118.67 246 177.33 54 236 54C294.67 54 353.33 150 412 150L500 150" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<g stroke="`#dc2626`" stroke-width="2"><line x1="104" y1="222" x2="192" y2="78" /><line x1="236" y1="30" x2="412" y2="174" /></g>  
<g fill="`#2563eb`"><circle cx="148" cy="150" r="5" /><circle cx="236" cy="54" r="5" /><circle cx="324" cy="102" r="5" /><circle cx="456" cy="150" r="5" /></g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="155" y="162">P</text><text x="232" y="72">Q</text><text x="327" y="94">R</text><text x="452" y="140">S</text>  
<text x="56" y="287">0</text><text x="144" y="287">2</text><text x="232" y="287">4</text><text x="320" y="287">6</text><text x="408" y="287">8</text><text x="493" y="287">10</text>  
<text x="36" y="274">0</text><text x="32" y="226">20</text><text x="32" y="178">40</text><text x="32" y="130">60</text><text x="32" y="82">80</text><text x="25" y="34">100</text>  
<text x="245" y="305">time (min)</text><text x="66" y="18">level (L)</text>  
</g>  
</svg>

> [!question] 2. Discrimination  
> Use Figure 3.
>
> 1. At which of P, Q, R, S is the filling rate positive, negative or zero?
> 2. Estimate the rates at P and at R.
> 3. A classmate says, "The filling rate is largest at Q, because the tank is fullest there." Correct this.

> [!check]- Answer & Why
>
> 1. P is **positive** (uphill). R is **negative** (downhill). Q and S are **zero** (the tangent is flat).
> 2. At P, the tangent passes through $(1, 20)$ and $(3, 80)$: $60 \div 2 = +30$ L/min. At R, it passes through $(4, 100)$ and $(8, 40)$: $-60 \div 4 = -15$ L/min.
> 3. Q has the highest *level* (90 L), but its *rate* is 0. The largest filling rate among these moments is at **P**, where the curve is steepest uphill.
>
> The tangent at P crosses the curve. That is allowed: a tangent is defined by matching the curve's direction up close, not by staying on one side of it. Q is a smooth peak rather than a corner, so it does have a rate.

> [!question] 3. Novel transfer  
> Sand leaks from a bag. There is no graph, only readings. Assume the change is smooth.
>
| Time (s) | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- |
| Mass of bag and sand (g) | 540 | 521 | 500 | 477 |
>
> Estimate the rate of change of mass at 10 s. Explain your choice of readings and what the sign means.

> [!check]- Answer & Why  
> Use the shortest stretches on each side of 10 s:
>
> - 9 to 10 s: $(500 - 521) \div 1 = -21$ g/s
> - 10 to 11 s: $(477 - 500) \div 1 = -23$ g/s
>
> A good estimate is **about −22 g/s**, which also equals the average from 9 to 11 s: $(477 - 521) \div 2 = -22$ g/s. The negative sign means the mass is decreasing.
>
> The 8 to 10 s average ($-20$ g/s) reaches farther from the moment you care about. The mass itself, 500 g, is not the rate.

> [!question] 4. Spiral link: dimension check  
> A student writes: "Filling rate $= \Delta t \div \Delta \text{level} = 0.05$." Separately, another writes: "The filling rate is 30 L." Use units to diagnose both.

> [!check]- Answer & Why
>
> - The first ratio has units of **min/L**. It gives the minutes needed per litre, not the litres gained per minute. A filling rate must be $\Delta \text{level} \div \Delta t$, and the bare number 0.05 also needs its unit.
> - "30 L" is an **amount**, not a rate. A rate needs amount ÷ time, such as 30 L/min.
>
> The unit check from ch00.it01 catches both errors. It cannot catch a wrong sign or wrong readings, so check those separately.

---

### Retention Anchors

**Primitives**

- $\Delta$ = later − earlier.
- Average rate = $\Delta \text{quantity} \div \Delta t$ = slope of the line joining two points.
- Instantaneous rate = slope of the tangent line, approached by shrinking the stretch.
- Rate units = quantity units ÷ time units.

**Causal edges**

- Quantity increasing → positive slope.
- Quantity decreasing → negative slope.
- Smooth curve → nearly straight up close → one instantaneous rate.
- Corner → two sides disagree → no single rate.
- Jump → ratios never settle → no single rate.

**Refuted misconceptions**

- ✗ "A large value means a large rate." → Height is the value and slope is the rate.
- ✗ "The average rate holds at every instant." → The average hides stops, speed-ups and reversals.
