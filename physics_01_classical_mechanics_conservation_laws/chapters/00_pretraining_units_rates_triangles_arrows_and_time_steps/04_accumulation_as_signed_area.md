## Accumulation as Signed Area

### Advance Organizer

**Refresher (ch00.it03):** the slope of a volume–time graph is the rate at which the volume changes, and the slope's sign says whether the volume is rising or falling.

This unit runs that idea **backwards**: you are given the rate and must recover how much the volume changed. Later mechanics repeatedly asks the same question: given how fast something is changing, how much has it changed altogether?

Terms used throughout:

| Term | Meaning |
| --- | --- |
| Volume $V$ | Amount of water in the tank, in litres (L). 1 L fills a cube 10 cm on each side. |
| Flow rate $r$ | Litres gained or lost per minute (L/min). |
| Sign convention | $r > 0$ means water enters the tank. $r < 0$ means water leaves it. |
| Change $\Delta V$ | Final volume minus starting volume. |
| Flow-rate graph | $r$ on the vertical axis, time $t$ on the horizontal axis. |

```mermaid
flowchart LR
    V["Volume-time graph (L)"] -->|"take the slope"| R["Flow-rate graph (L/min)"]
    R -->|"take the signed area"| D["Change in volume (L)"]
    S["Starting volume (L), supplied separately"] --> E["Final volume (L)"]
    D --> E
```

> [!question] Entry Prediction  
> A tank starts with **50 L**. A tap adds 6 L/min for 4 minutes. Everything is then shut for 2 minutes. Finally a drain removes 3 L/min for 4 minutes.
>
> How much water is in the tank at the end: **86 L, 62 L, 36 L or 12 L**? Commit to one, and write one sentence saying why.

> [!check]- Answer & Why  
> **62 L.** The tap adds $6 \times 4 = 24$ L, the pause adds nothing, and the drain removes $3 \times 4 = 12$ L. So $50 + 24 - 12 = 62$ L.
>
> - **86 L** counts the drained water as added.
> - **36 L** counts the drained water as added and also forgets the starting water.
> - **12 L** is the correct *change*, reported as if it were the final amount.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

A tap runs at 6 L/min for 4 minutes. Each minute delivers 6 L, so four minutes deliver $6 + 6 + 6 + 6 = 24$ L.

The units confirm it:

$$
\frac{\text{L}}{\text{min}} \times \text{min} = \text{L}
$$

#### Stage 2: Representational

On the flow-rate graph, the 6 L/min is a **height** and the 4 minutes is a **width**. Height × width is the area of a rectangle, so the 24 L appears as an area. Its unit comes from the axes (L/min × min), not from square centimetres of screen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 250" width="100%" style="max-width:500px" role="img" aria-label="(svg_diagram) Flow rate against time with signed areas">  
<title>(svg_diagram) Flow rate against time with signed areas</title>  
<rect x="0" y="0" width="500" height="250" fill="`#ffffff`" />  
<rect x="60" y="60" width="160" height="90" fill="`#9ecbff`" stroke="`#1f5fa8`" />  
<rect x="300" y="150" width="160" height="45" fill="`#ffc09f`" stroke="`#a8481f`" />  
<line x1="60" y1="35" x2="60" y2="215" stroke="#222" />  
<line x1="60" y1="150" x2="480" y2="150" stroke="#222" stroke-width="2" />  
<line x1="220" y1="150" x2="300" y2="150" stroke="`#1f5fa8`" stroke-width="5" />  
<g font-family="sans-serif" font-size="13" fill="#111">  
<text x="10" y="22">(svg_diagram) flow rate r (L/min)</text>  
<text x="38" y="65">+6</text>  
<text x="45" y="155">0</text>  
<text x="38" y="200">−3</text>  
<text x="140" y="110" text-anchor="middle">+24 L</text>  
<text x="260" y="140" text-anchor="middle">0 L</text>  
<text x="380" y="177" text-anchor="middle">−12 L</text>  
<text x="220" y="167" text-anchor="middle">4</text>  
<text x="300" y="142" text-anchor="middle">6</text>  
<text x="460" y="142" text-anchor="middle">10</text>  
<text x="480" y="170" text-anchor="end">t (min)</text>  
</g>  
</svg>

Area **above** the $r = 0$ line counts as positive. Area **below** it counts as negative. This is **signed area**.

#### Worked Example 1: rectangles with signs

**Problem:** the tank above starts at 50 L. Find the volume at $t = 10$ min.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Split the time into 0–4, 4–6 and 6–10 min. | The rate is constant within each piece, so each piece is a rectangle. |
| 2 | 0–4 min: $(+6)(4) = +24$ L | Water enters, so the height is positive. |
| 3 | 4–6 min: $(0)(2) = 0$ L | Time passes but no water moves. |
| 4 | 6–10 min: $(-3)(4) = -12$ L | Water leaves, so the height is negative. The width (elapsed time) stays positive. |
| 5 | $\Delta V = 24 + 0 - 12 = +12$ L | The total change is all the gains and losses combined. |
| 6 | $V_{\text{end}} = 50 + 12 = 62$ L | The graph supplies only the change. The 50 L comes from the problem statement. |

#### When the rate keeps changing: thin strips

Now the tap is closed gradually: $r$ falls steadily from 6 L/min to 0 over 4 minutes. No single rate applies, so height × width cannot be used on the whole interval.

Cut the time into **thin strips**. Within one strip, pretend the rate stays at its value at the strip's start, find that rectangle's area, and add all the rectangles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 220" width="100%" style="max-width:400px" role="img" aria-label="(svg_diagram) Four strips over a falling flow rate">  
<title>(svg_diagram) Four strips over a falling flow rate</title>  
<rect x="0" y="0" width="400" height="220" fill="`#ffffff`" />  
<g fill="`#9ecbff`" stroke="`#1f5fa8`">  
<rect x="60" y="50" width="60" height="120" />  
<rect x="120" y="80" width="60" height="90" />  
<rect x="180" y="110" width="60" height="60" />  
<rect x="240" y="140" width="60" height="30" />  
</g>  
<line x1="60" y1="35" x2="60" y2="170" stroke="#222" />  
<line x1="60" y1="170" x2="340" y2="170" stroke="#222" />  
<line x1="60" y1="50" x2="300" y2="170" stroke="`#c0392b`" stroke-width="3" />  
<g font-family="sans-serif" font-size="13" fill="#111">  
<text x="10" y="22">(svg_diagram) r (L/min): red line is the true rate</text>  
<text x="42" y="55">6</text>  
<text x="42" y="175">0</text>  
<text x="90" y="188" text-anchor="middle">0–1</text>  
<text x="150" y="188" text-anchor="middle">1–2</text>  
<text x="210" y="188" text-anchor="middle">2–3</text>  
<text x="270" y="188" text-anchor="middle">3–4</text>  
<text x="340" y="207" text-anchor="end">t (min)</text>  
</g>  
</svg>

With 1-minute strips, the estimate is $6(1) + 4.5(1) + 3(1) + 1.5(1) = 15$ L. This is too big: every rectangle pokes above the red line. Using each strip's **end** rate gives rectangles that are too small.

| Strip width | Using start rates (too big) | Using end rates (too small) | Gap |
| --- | --- | --- | --- |
| 1 min | 15 L | 9 L | 6 L |
| 0.5 min | 13.5 L | 10.5 L | 3 L |
| 0.1 min | 12.3 L | 11.7 L | 0.6 L |

The true change is trapped between the two estimates, and both close in on **12 L**.

**Triangle shortcut:** the region under the red line is a triangle. A second copy of it, turned half a turn, completes a rectangle 4 wide and 6 high. One triangle is therefore half that rectangle:

$$
\Delta V = \tfrac{1}{2} \times \text{base} \times \text{height} = \tfrac{1}{2}(4)(6) = 12 \text{ L}
$$

#### Stage 3: Abstract invariant

$$
\Delta V = \text{signed area between the flow-rate graph and the line } r = 0
$$

$$
V_{\text{end}} = V_{\text{start}} + \Delta V
$$

- Straight graph pieces: add rectangle and triangle areas, each with its sign.
- Curved graph: add thin strips. The sum is approximate and improves as the strips narrow.

#### Faded Example

A tank starts at **40 L**. Its flow rate is:

- 0–3 min: constant $+4$ L/min
- 3–7 min: falls steadily from $+4$ to $-4$ L/min
- 7–9 min: constant $-4$ L/min

**Given:** the first piece is a rectangle, $(+4)(3) = +12$ L.

> [!question] Complete the trace
>
> 1. At what time does $r$ cross zero?
> 2. What are the two signed triangle areas between 3 and 7 min?
> 3. What is the area from 7 to 9 min?
> 4. What is the volume at 9 min?
> 5. At what time was the tank fullest?

> [!check]- Answer & Why
>
> 1. The rate drops 8 L/min over 4 min, which is 2 L/min each minute. Starting at $+4$, it reaches zero after 2 min, at **$t = 5$ min**.
> 2. 3–5 min: $+\tfrac{1}{2}(2)(4) = +4$ L. 5–7 min: $-\tfrac{1}{2}(2)(4) = -4$ L. Split at the crossing because the sign changes there.
> 3. $(-4)(2) = -8$ L.
> 4. $\Delta V = 12 + 4 - 4 - 8 = +4$ L, so $V = 40 + 4 = 44$ L.
> 5. At **$t = 5$ min**, holding $40 + 12 + 4 = 56$ L. The volume rises while $r > 0$, even when $r$ is shrinking, and falls only once $r < 0$.

### First-Principles Mechanism & Misconceptions

#### Why area gives the change

1. A flow rate states how many litres move **per minute**.
2. Multiplying by the number of minutes gives the litres moved.
3. A changing rate hardly changes within a very short strip, so treating it as constant there causes only a small error.
4. Adding the strips combines every small gain and loss. A negative height times a positive width gives a negative contribution.

#### Slope and area are reverse operations

Track the volume in Worked Example 1:

| $t$ (min) | 0 | 4 | 6 | 10 |
| --- | --- | --- | --- | --- |
| $V$ (L), found using area | 50 | 74 | 74 | 62 |

Now take slopes of these volume values:

| Interval | Slope of $V$ | Original $r$ |
| --- | --- | --- |
| 0–4 min | $(74-50)/4 = +6$ L/min | $+6$ |
| 4–6 min | $(74-74)/2 = 0$ L/min | $0$ |
| 6–10 min | $(62-74)/4 = -3$ L/min | $-3$ |

Area takes you from rate to change, and slope takes you from volume back to rate. The round trip has one gap: slope uses only **differences** in volume, so it discards the starting level. Area cannot restore information that the rate graph never held.

#### Misconception 1: "Area is always positive"

> [!question] Predict  
> A tank holds 20 L and drains at 5 L/min for 3 min. A student says: "The area is $5 \times 3 = 15$, so the tank now holds 35 L." What does the tank actually hold?

> [!check]- Answer & Why  
> **Refute:** a draining tank cannot gain water. It holds 5 L.
>
> **Repair:** the flow rate is $-5$ L/min, so the signed area is $(-5)(3) = -15$ L and $V = 20 - 15 = 5$ L. A shape's size is positive, but a graph area used for change carries the sign of the rate.

#### Misconception 2: "The area is the final value"

> [!question] Predict  
> Tanks P and Q have **identical** flow-rate graphs with a signed area of $+12$ L. P starts at 10 L and Q starts at 80 L. Do they finish with the same volume?

> [!check]- Answer & Why  
> **Refute:** P finishes at 22 L and Q at 92 L. One graph, two different final volumes, so the graph alone cannot determine the final volume.
>
> **Repair:** the area is what **happened to** the tank (+12 L). Add it to what the tank **already had**. The area equals the final volume only in the special case of an empty start.

#### Boundary conditions

| Situation | What to do |
| --- | --- |
| Starting volume unknown | Report only $\Delta V$. The final volume cannot be found. |
| Tap and drain open together | Add the signed rates first. $+6$ and $-2$ give a net $+4$ L/min. |
| Unrecorded leak | The area misses it. The graph must include every flow. |
| Tank overflows or runs dry | The graph stops describing the water in the tank from that moment. Split the problem there. |
| Rate in L/min, time in seconds | Convert to matching units before multiplying. |
| Vertical axis does not start at zero | Measure height from $r = 0$, not from the bottom of the plot. |

### Contrasting Cases

Each tank starts at 30 L and is observed for 4 minutes.

| Case | Flow rate | Signed area | Final volume | What it shows |
| --- | --- | --- | --- | --- |
| A | Constant $+3$ | $+12$ L | 42 L | Steady filling |
| B | Falls steadily $+6 \to 0$ | $+12$ L | 42 L | A **falling** rate graph can still mean a **rising** volume |
| C | Falls steadily $+3 \to -3$ | $+3 - 3 = 0$ L | 30 L | Zero net change does not mean nothing happened |
| D | Constant $-3$ | $-12$ L | 18 L | Same shape size as A, opposite effect |

A and B reach the same final volume by different histories: the total area does not tell you the shape of the journey.

**Non-example:** a graph of **volume** (not flow rate) stays at 30 L for 4 minutes. The area under it is $30 \times 4 = 120$ L·min. That unit is not litres, so it is not a change in volume. The actual change is zero. The area rule applies when the vertical axis is a **rate of the quantity you want**.

### Exit Check (Unassisted Production)

Work without looking back.

> [!question] 1. Mechanism recall  
> A flow rate falls along a curve. At $t = 0, 1, 2$ min it reads 8, 5 and 3 L/min.  
> (a) Estimate the change from 0 to 3 min using 1-minute strips and start rates.  
> (b) Explain why each product is measured in litres.  
> (c) Is your estimate too big or too small, and how would you improve it?

> [!check]- Answer & Why  
> (a) $8(1) + 5(1) + 3(1) = 16$ L.  
> (b) L/min × min = L: each product is the water moved during that strip.  
> (c) **Too big.** The rate is falling, so each strip's start rate is the highest rate within it. Narrower strips follow the curve more closely and shrink the error.

> [!question] 2. Discrimination  
> A tank starts at 15 L. Its flow rate falls steadily from $+8$ to $+2$ L/min over 4 min. Is the volume rising or falling, and what is the final volume?

> [!check]- Answer & Why  
> **Rising throughout**, because $r$ stays positive. It rises more slowly as time goes on.
>
> Split the area into a rectangle, $(2)(4) = 8$ L, and a triangle on top, $\tfrac{1}{2}(4)(6) = 12$ L. So $\Delta V = +20$ L and the final volume is **35 L**. The downward slope of the *rate* graph says the filling is slowing, not that water is leaving.

> [!question] 3. Novel transfer  
> A phone battery reads 35%. Its charge changes at $+20$ percentage points per hour for 2 h. It is then unplugged, and the rate slides steadily from 0 to $-10$ points per hour over 3 h. After that it stays at $-10$.  
> (a) What is the reading at 5 h?  
> (b) How much longer until it is back to 35%?

> [!check]- Answer & Why  
> (a) Charging: $(+20)(2) = +40$. Sliding drain: $-\tfrac{1}{2}(3)(10) = -15$. Reading: $35 + 40 - 15 = $ **60%**.  
> (b) Let $T$ be the extra hours: $60 - 10T = 35$, so $T = $ **2.5 h**.
>
> The method carries over because the graph shows the rate of change of the quantity you want.

> [!question] 4. Spiral link: slope, then area  
> A tank's volume goes in straight lines through these points (min, L): $(0, 12)$, $(3, 30)$, $(5, 30)$, $(9, 10)$.  
> (a) Find the three flow rates.  
> (b) Check that their signed areas reproduce the total change.  
> (c) Which fact about the tank could you not recover from the flow rates alone?

> [!check]- Answer & Why  
> (a) Slopes: $(30-12)/3 = +6$, then $0$, then $(10-30)/4 = -5$ L/min.  
> (b) $(6)(3) + (0)(2) + (-5)(4) = 18 + 0 - 20 = -2$ L, which matches $10 - 12 = -2$ L.  
> (c) The **starting volume of 12 L**. Slopes record only changes, so the same rates fit a tank starting at any level with enough water and room.

### Retention Anchors

**Primitives**

- Rate × time = change (constant rate).
- Signed area between the rate graph and zero = change.
- Changing rate: sum thin strips. For straight pieces, use rectangles and triangles.
- Final value = starting value + change.

**Causal edges**

- $r > 0$ → volume rises.
- $r = 0$ → volume holds.
- $r < 0$ → volume falls.
- Narrower strips → smaller error.
- Slope: volume graph → rate graph. Area: rate graph → change.

**Refuted**

- "Area is always positive." Negative rates contribute negative change.
- "Area is the final value." It is only the change.
- "A falling rate graph means a falling quantity." The **sign** of the rate decides that.
