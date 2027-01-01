## Reading a Curve Without Calculus

### Advance Organizer

**Goal:** take a graph you have never seen and answer three questions with basic arithmetic.

| Question | Move | Typical place you meet it |
| --- | --- | --- |
| How fast is it changing? | **Slope** | A tank level in an accident report |
| How much has piled up in total? | **Area** under the line | A pumping record, a part pulled until it snaps |
| What value sits at this spot? | **Powers-of-ten axis** | Cost against number of parts, bends survived before cracking |

**Refresher (Double It, Square It, Root It):** when one quantity is multiplied by some factor, a linked quantity may be multiplied by that factor, by its square, or by its square root.

**When this applies:** whenever one quantity is drawn against another. The **horizontal axis** is the ruler along the bottom, and the **vertical axis** is the ruler up the side.

> [!question] Entry Prediction  
> Two parts are pulled until they break. "Stretch" means how much longer the part has become. A kilonewton (kN) is 1,000 newtons.
>
> - **Part G**, a glass-like rod: the force climbs in a straight line to 6 kN at 2 mm of stretch, then the rod snaps.
> - **Part M**, a metal strip: the force climbs to 4 kN at 2 mm, then to 5 kN at 4 mm, stays at 5 kN, and the strip breaks at 8 mm.
>
> 1. Which part has more area under its line?
> 2. An axis is marked 1, 10, 100, 1,000 at equal spacing. What value is exactly midway between 100 and 1,000?

> [!check]- Answer & Why
>
> 1. **Part M**, by a wide margin (33 against 6, worked out below), even though Part G reaches the higher force. The peak records one instant. The area takes in the whole journey.
> 2. **About 316**, not 550. On this axis each equal step *multiplies*, so half a step is a multiplier that, used twice, gives 10.

### Conceptual Why + Worked Example

Before any move, read both axis titles, their units, and how the tick marks are numbered. A shape means nothing until you know what it is drawn against.

#### Move 1: Slope is rise over run

$$
\text{slope}=\frac{\text{rise}}{\text{run}}=\frac{\text{change in the vertical quantity}}{\text{change in the horizontal quantity}}
$$

**Why it works:** dividing shares the total change equally over each unit along the bottom. That gives a **rate**: how much per one.

**Worked example.** A fuel tank overflows at a height of 12 m. The level is 4 m at 1:00 and 7 m at 3:00.

| Step | Calculation | Why |
| --- | --- | --- |
| Rise | $7-4=3$ m | Only the *change* tells you about speed |
| Run | $3-1=2$ h | The time that change took |
| Slope | $3/2=1.5$ m per hour | Level gained in each hour |
| Room left | $12-7=5$ m | Distance still to go |
| Time left | $5/1.5\approx 3.3$ h, so about 6:20 | Valid only if the rate stays the same |

A checklist line reading "3:00, level below 12 m ✓" is true, but it records one height. It cannot show that the tank will overflow in just over three hours, and ticking it stops no pump.

A slope can also expose a broken instrument. In the 2005 Buncefield fuel depot disaster in England, a tank's level gauge stuck, so its reading stayed flat while fuel was still being pumped in. A separate high-level cut-off switch also failed. The tank overflowed, leading to a major explosion and fire. Safeguards are like slices of Swiss cheese, each with holes, and here the holes lined up.

The shape of a line shows how the slope behaves, which links back to your scaling rules:

| Relationship | Line shape on ordinary axes | Slope as you move right |
| --- | --- | --- |
| Proportional | Straight, starting at zero | Stays the same |
| Square-law | Bends upward | Grows |
| Square-root | Rises, then levels off | Shrinks |

#### Move 2: Area is found by counting squares

**Why it works:** at a steady 300 litres per minute for 40 minutes, you pump $300\times40=12{,}000$ L. On a graph, that is height times width, which is the area of a rectangle. When the rate changes, grid squares cut the shape into small "rate × time" pieces that you can add.

**Worked example.** A pump speeds up, runs steadily, then slows to a stop.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 215" width="100%" style="max-width:480px" role="img" aria-label="Flow rate against time, shaded area under a ramp up, steady section and ramp down">  
<title>Counting squares under a pumping record (svg_diagram)</title>  
<polygon points="60,160 140,40 300,40 340,160" fill="`#4a90d9`" fill-opacity="0.3" stroke="`#4a90d9`" stroke-width="3" />  
<path d="M60 40V160 M100 40V160 M140 40V160 M180 40V160 M220 40V160 M260 40V160 M300 40V160 M340 40V160 M60 40H340 M60 80H340 M60 120H340 M60 160H340" stroke="currentColor" stroke-opacity="0.3" fill="none" />  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="10" y="22">Flow rate (L per minute)</text>  
<text x="52" y="164" text-anchor="end">0</text><text x="52" y="124" text-anchor="end">100</text><text x="52" y="84" text-anchor="end">200</text><text x="52" y="44" text-anchor="end">300</text>  
<g text-anchor="middle"><text x="60" y="176">0</text><text x="100" y="176">10</text><text x="140" y="176">20</text><text x="180" y="176">30</text><text x="220" y="176">40</text><text x="260" y="176">50</text><text x="300" y="176">60</text><text x="340" y="176">70</text>  
<text x="200" y="200">Time (minutes)</text></g>  
</g>  
</svg>

1. **Value one square first**, because a count means nothing without it: $10\text{ min}\times100\text{ L/min}=1{,}000$ L.
2. **Count the pieces.** A sloped section here is a triangle, which is half of its surrounding rectangle.

| Section | Squares |
| --- | --- |
| Speeding up (2 wide, 3 tall, halved) | 3 |
| Steady (4 wide, 3 tall) | 12 |
| Slowing (1 wide, 3 tall, halved) | 1.5 |
| **Total** | **16.5** |

3. **Convert:** $16.5\times1{,}000=16{,}500$ L. If the tank had only 15,000 L of free space, 1,500 L spilled.

For wiggly lines, count a part-square as 1 if it is at least half filled and as 0 otherwise. The result is an estimate.

#### The peak is not the whole story

Now apply both moves to the two parts from your prediction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" width="100%" style="max-width:520px" role="img" aria-label="Force against stretch: Part G peaks higher and breaks early, Part M peaks lower and covers a far larger area">  
<title>Higher peak, smaller area (svg_diagram)</title>  
<polygon points="50,220 130,100 210,70 370,70 370,220" fill="`#4a90d9`" fill-opacity="0.2" />  
<polygon points="50,220 130,40 130,220" fill="`#e07b39`" fill-opacity="0.45" />  
<path d="M50 40V220 M90 40V220 M130 40V220 M170 40V220 M210 40V220 M250 40V220 M290 40V220 M330 40V220 M370 40V220 M50 40H370 M50 70H370 M50 100H370 M50 130H370 M50 160H370 M50 190H370 M50 220H370" stroke="currentColor" stroke-opacity="0.25" fill="none" />  
<polyline points="50,220 130,40" fill="none" stroke="`#e07b39`" stroke-width="3" />  
<polyline points="50,220 130,100 210,70 370,70" fill="none" stroke="`#4a90d9`" stroke-width="3" stroke-dasharray="8 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="22">Force (kN)</text>  
<text x="138" y="36">G snaps ×</text><text x="362" y="62" text-anchor="end">M breaks ×</text>  
<g text-anchor="end"><text x="42" y="224">0</text><text x="42" y="194">1</text><text x="42" y="164">2</text><text x="42" y="134">3</text><text x="42" y="104">4</text><text x="42" y="74">5</text><text x="42" y="44">6</text></g>  
<g text-anchor="middle"><text x="50" y="237">0</text><text x="90" y="237">1</text><text x="130" y="237">2</text><text x="170" y="237">3</text><text x="210" y="237">4</text><text x="250" y="237">5</text><text x="290" y="237">6</text><text x="330" y="237">7</text><text x="370" y="237">8</text><text x="210" y="260">Stretch (mm)</text></g>  
</g>  
</svg>

One square is $1\text{ mm}\times1\text{ kN}=1$ kN·mm.

| Reading | Part G (solid) | Part M (dashed) |
| --- | --- | --- |
| Highest force | 6 kN | 5 kN |
| First slope | $6/2=3$ kN per mm | $4/2=2$ kN per mm |
| Area | $\tfrac12\times2\times6=6$ | $4+9+20=33$ |

For Part M, the three pieces are a triangle $(\tfrac12\times2\times4=4)$, a sloped-top strip with average height 4.5 $(4.5\times2=9)$, and a rectangle $(4\times5=20)$.

Part G wins on peak and first slope. Part M has 5.5 times the area. So "stronger" (withstands more force) does **not** automatically mean "tougher" (loosely, harder to break apart). The next unit explains what this area measures.

#### Move 3: On a powers-of-ten axis, equal steps multiply

**Why use one:** part quantities may run from 1 to 10,000. On an ordinary axis 10,000 mm long, the values 1, 10 and 100 would all be crammed into the first 100 mm. A powers-of-ten axis gives each jump of ×10 the same space.

Halfway between two ticks means multiplying the lower one by $\sqrt{10}\approx3.16$, because $3.16\times3.16\approx10$. This is your square root at work.

| Fraction of the way to the next tick | Multiply the lower tick by about |
| --- | --- |
| 0.3 | 2 |
| 0.5 | 3.16 |
| 0.7 | 5 |
| 1 | 10 |

**Worked example.** Compare two ways of making a plastic clip, using illustrative prices:

- **3D printing** (building each part up layer by layer): $20 per part.
- **Injection moulding** (squirting melted plastic into a shaped metal mould): $10,000 once for the mould, then $1 per part.

The mould cost is shared among all $N$ parts, so the moulded cost per part is $10{,}000/N+1$.

| Parts made | 1 | 10 | 100 | 1,000 | 10,000 |
| --- | --- | --- | --- | --- | --- |
| Printed, per part ($) | 20 | 20 | 20 | 20 | 20 |
| Moulded, per part ($) | 10,001 | 1,001 | 101 | 11 | 2 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 265" width="100%" style="max-width:520px" role="img" aria-label="Cost per part against number of parts on powers-of-ten axes: printing stays flat, moulding falls and crosses it near 530 parts">  
<title>Cost crossover on powers-of-ten axes (svg_diagram)</title>  
<path d="M60 40V220 M140 40V220 M220 40V220 M300 40V220 M380 40V220 M60 40H380 M60 85H380 M60 130H380 M60 175H380 M60 220H380" stroke="currentColor" stroke-opacity="0.25" fill="none" />  
<polyline points="60,161.5 380,161.5" fill="none" stroke="`#e07b39`" stroke-width="3" />  
<polyline points="60,40 140,85 220,130 260,152 300,173 340,192 380,207" fill="none" stroke="`#4a90d9`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="278" cy="161.5" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="22">Cost per part (dollars)</text>  
<text x="66" y="155">printed (solid)</text><text x="112" y="62">moulded (dashed)</text><text x="284" y="153">about 530</text>  
<g text-anchor="end"><text x="52" y="224">1</text><text x="52" y="179">10</text><text x="52" y="134">100</text><text x="52" y="89">1,000</text><text x="52" y="44">10,000</text></g>  
<g text-anchor="middle"><text x="60" y="237">1</text><text x="140" y="237">10</text><text x="220" y="237">100</text><text x="300" y="237">1,000</text><text x="380" y="237">10,000</text><text x="220" y="258">Number of parts</text></g>  
</g>  
</svg>

1. **Find where the lines cross**, since that is where the cheaper choice swaps. The dot is about 0.7 of the way from 100 to 1,000, so it reads about $100\times5=500$.
2. **Check by algebra**, since reading by eye is rough: $10{,}000/N+1=20$ gives $N=10{,}000/19\approx526$.
3. **Decide:** below about 530 parts, print. Above it, mould.

In this model, 3D printing does **not** get cheaper per part as moulding does. Each printed part needs its own machine time and material, and there is no large mould cost to spread.

### Faded Example

> [!question] Fill the blanks  
> **Part P:** force climbs in a straight line from zero to 4 kN at 1 mm, then in a straight line to 6 kN at 3 mm, stays at 6 kN, and P breaks at 5 mm.  
> **Part Q:** force climbs in a straight line from zero to 8 kN at 2 mm, then Q snaps.
>
> 1. First slope of P (done for you): $4/1=4$ kN per mm.
> 2. First slope of Q: ______
> 3. Area under P: $2+$ ______ $+$ ______ $=$ ______ kN·mm
> 4. Area under Q: ______ kN·mm
> 5. Which has the higher peak, and which the larger area?
> 6. In a separate test, a bracket is bent back and forth until it cracks. (Cracking from repeated loading is called **fatigue**.) Its dot sits halfway between 10,000 and 100,000 on a powers-of-ten axis. It survived about ______ bends.

> [!check]- Answer & Why  
> 2. $8/2=4$ kN per mm. P and Q start out equally steep, so their early behaviour cannot tell them apart.  
> 3. $2+10+12=24$. The middle piece has average height $(4+6)/2=5$ over a width of 2. The last piece is $6\times2$.  
> 4. $\tfrac12\times2\times8=8$. It is a triangle, so halve the rectangle.  
> 5. Q has the higher peak (8 against 6 kN). P has three times the area (24 against 8). Peak and area rank the parts in opposite orders.  
> 6. $10{,}000\times3.16\approx31{,}600$. The ordinary midpoint, 55,000, would overstate the bracket's life by about 74%.

### Boundary Conditions & Failure Modes

| Trap | Why the move breaks | What to do |
| --- | --- | --- |
| Judging slope by how steep it looks | Stretching either axis changes the look | Calculate from the axis numbers |
| Quoting one slope for a curve | The slope differs from place to place | Name the two points. Choose them close together for the rate near one spot |
| Extending a slope into the future | The rate may change | State that you assumed a steady rate |
| Trusting a flat line | It may be true, or the sensor may be stuck | Compare with an independent fact, such as whether the pump is on |
| Counting squares on a powers-of-ten axis | Equal-looking squares hold different amounts | Return to ordinary axes before using area |
| Taking area on any graph | Height × width may have no useful meaning, as with level × time here | Check what one square stands for |
| Area under cost per part | Total cost is cost per part × quantity at *one point*, not the area | Multiply the two readings |
| Looking for zero on a powers-of-ten axis | Going left gives 1, 0.1, 0.01 and never reaches zero | Do not place a zero on it |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: reading an incident record  
> A tank overflows at 11 m. Its gauge reads 2.0 m at 1:00, 3.5 m at 2:00, and 5.0 m at 3:00, 4:00 and 5:00. The pump ran at the same rate throughout, and no fuel was meant to leave. The 5:00 checklist says "level below 11 m ✓".
>
> (a) Find the slope from 1:00 to 3:00, and from 3:00 to 5:00.  
> (b) What do you conclude, and when could the tank overflow?  
> (c) At another tank with 14,000 L of free space, a pump runs at 200 L per minute for 60 minutes, then slows in a straight line to zero over 30 minutes. Using squares of 10 minutes × 100 L per minute, does it overflow?

> [!check]- Answer & Why  
> (a) $(5-2)/2=1.5$ m per hour, then $0$.  
> (b) A flat level while fuel is entering and none should be leaving is a contradiction. Suspect a stuck gauge or an unplanned outflow, and stop the pump while finding out. If the gauge is stuck, the true level at 5:00 is $5+1.5\times2=8$ m, and overflow comes $3/1.5=2$ hours later, at 7:00. The tick only repeats the faulty reading.  
> (c) The steady part is $6\times2=12$ squares. The slowing part is $\tfrac12\times3\times2=3$ squares. The total is $15\times1{,}000=15{,}000$ L, so **1,000 L overflows**.

> [!question] Transfer: choosing a process  
> A metal bracket can be **machined** (cut from a solid block) for $24 each, or **cast** (poured as liquid metal into a mould) for $6,000 of mould cost plus $4 each. The planned quantity is a dot halfway between 100 and 1,000 on a powers-of-ten axis. A colleague reads it as 550 and predicts a large saving from casting.
>
> (a) What quantity is it really?  
> (b) Which process is cheaper there, and by how much per part?  
> (c) Where is the crossover?

> [!check]- Answer & Why  
> (a) $100\times3.16\approx316$ parts, because half a step multiplies by $\sqrt{10}$.  
> (b) Casting costs $6{,}000/316+4\approx23$ dollars, so it is only about $1 cheaper. At the misread 550 it would seem to cost about $14.90, a saving of about $9. The axis error inflates the case for casting.  
> (c) $6{,}000/N+4=24$ gives $N=300$. The plan sits just above the crossover, so a small drop in orders would reverse the choice.

### Retention Anchors

```mermaid
flowchart TD
    A["Read both axes: quantity, unit, tick pattern"] --> B{"What is being asked?"}
    B -->|"How fast?"| C["Slope: rise over run between two points"]
    B -->|"How much in total?"| D{"Ordinary axes, and does height times width mean something?"}
    D -->|"Yes"| E["Value one square, then count"]
    D -->|"No"| F["Do not use area"]
    B -->|"What value is here?"| G{"Do equal steps add or multiply?"}
    G -->|"Add"| H["Read by equal additions"]
    G -->|"Multiply by ten"| I["Halfway means lower tick times 3.16"]
```

**Decision triggers**

- "How quickly?" or "per hour" points to **slope**.
- "In total" or "altogether" points to **area**.
- Ticks reading 1, 10, 100 point to **multiplying steps**.

**Invariants**

- Slope units are vertical units *per* horizontal unit.
- Area units are vertical units *times* horizontal units.

**Error traps**

- The highest point is one fact. Also check the slope, the area and where the line ends.
- Equal spacing does not always mean equal additions.
- A ticked box records a reading. It does not test the trend or prove that the reading is true.
