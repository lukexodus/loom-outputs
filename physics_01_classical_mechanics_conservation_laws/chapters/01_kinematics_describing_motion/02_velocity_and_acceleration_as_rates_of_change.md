## Velocity and Acceleration as Rates of Change

### Advance Organizer

**Where this fits.** In `ch01.it01` you built the stage for describing motion: a reference frame (an origin, an axis with a positive direction, and a clock), a *position* $x$ measured along it, and *displacement* $\Delta x = x_{\text{final}} - x_{\text{initial}}$, a signed change in position. In `ch00.it03` you learned that a rate of change is a slope, and in `ch00.it04` that accumulated change is signed area under a rate graph.

**The problem this unit solves.** A table of positions tells you *where* something was. It does not tell you *how fast* it was moving, or *how that speed was itself changing*. This unit gives you two precise quantities for those two questions, and a stacked three-graph picture that connects them. Later chapters ask *why* motion changes. Before that, you need an exact language for *how* it changes.

**Terms we will use (all built here):**

- **Velocity:** how fast position changes, with a sign for direction along the axis. Its unit is m/s ("metres per second").
- **Acceleration:** how fast *velocity* changes. Its unit is (m/s)/s, written $\text{m/s}^2$ ("metres per second, per second").
- **Speed:** velocity with the sign dropped (the size only).

> [!question] Entry Prediction  
> A cart is shoved up a long, gentle ramp. Take "up the ramp" as the positive $x$ direction. It rolls up, stops for an *instant* at its highest point, then rolls back down. At that exact instant of being stopped, is its acceleration **zero**, **positive**, or **negative**? Commit to an answer and a one-line reason before reading on.

> [!check]- Answer & Why  
> It is **negative** (about $-2\ \text{m/s}^2$ in the data below), not zero. At the top, the *velocity* is zero, but it is not *staying* zero. It is passing through zero on its way from positive (rising) to negative (descending). Acceleration measures how fast velocity is changing, and velocity is changing the whole time. "Velocity is zero" and "acceleration is zero" are two different statements about two different quantities.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the cart's logbook

A sensor logs the cart's position once per second. Positive $x$ is up the ramp, and $x = 0$ is where the cart was shoved.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 7 | 12 | 15 | 16 | 15 | 12 | 7 | 0 |

Read the table as a story. The cart gains 7 m in the first second but only 1 m in the fourth, so it is slowing. Between $t=4$ and $t=5$ it loses 1 m (it is now coming *back*), and it loses 7 m in the last second, so it is speeding up on the return.

#### Stage 2 — Representational: three stacked graphs

The same trip is drawn below three times, sharing one clock. The vertical dashed line marks $t = 4$ s, so you can read all three graphs at the same moment.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 505" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>(svg_diagram) Linked x–t, v–t and a–t graphs for the cart: position rises then falls, velocity falls steadily through zero, acceleration stays constant and negative</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<line x1="60" y1="30" x2="60" y2="150" /><line x1="60" y1="150" x2="480" y2="150" />  
<line x1="60" y1="235" x2="60" y2="365" /><line x1="60" y1="300" x2="480" y2="300" />  
<line x1="60" y1="405" x2="60" y2="475" /><line x1="60" y1="430" x2="480" y2="430" />  
</g>  
<line x1="270" y1="20" x2="270" y2="480" stroke="currentColor" stroke-dasharray="4 4" stroke-width="1" />  
<polyline fill="none" stroke="`#2a6fdb`" stroke-width="2.5" points="60,150 112.5,97.5 165,60 217.5,37.5 270,30 322.5,37.5 375,60 427.5,97.5 480,150" />  
<line x1="60" y1="240" x2="480" y2="360" stroke="`#d9531e`" stroke-width="2.5" />  
<line x1="60" y1="460" x2="480" y2="460" stroke="`#2a8a4a`" stroke-width="2.5" />  
<text x="8" y="25">x (m)</text><text x="68" y="45">peak: 16 m</text>  
<text x="8" y="240">v (m/s)</text><text x="68" y="252">+8</text><text x="440" y="352">−8</text>  
<text x="278" y="292">v = 0 at t = 4 s</text>  
<text x="8" y="408">a (m/s²)</text><text x="278" y="452">a = −2, never zero</text>  
<text x="66" y="445">0</text>  
<text x="56" y="495">0</text><text x="266" y="495">4</text><text x="476" y="495">8</text><text x="495" y="495">t (s)</text>  
</svg>

Notice that the position graph is a hill, the velocity graph is a straight sloping line that crosses zero at the hilltop, and the acceleration graph is flat but *below* the axis.

### Stage 3 — Abstract: the invariant rules

Over a time window from $t_1$ to $t_2$:

$$
v_{\text{avg}} = \frac{\Delta x}{\Delta t}, \qquad a_{\text{avg}} = \frac{\Delta v}{\Delta t}
$$

These are the "average rate = Δquantity ÷ Δtime" rule from `ch00.it03`, applied twice. **Instantaneous** velocity is the slope of the $x$–$t$ graph at one moment, found by shrinking the window until the curve looks straight. **Instantaneous** acceleration is the same move one level up, on the $v$–$t$ graph.

```mermaid
graph LR
  X["x–t graph<br/>position"] -->|"slope: ÷ Δt"| V["v–t graph<br/>velocity"]
  V -->|"slope: ÷ Δt"| A["a–t graph<br/>acceleration"]
  A -->|"signed area: × Δt"| V
  V -->|"signed area: × Δt"| X
```

Slope takes you *down* the chain, and signed area takes you back *up*. Both are the reverse-operation pair from `ch00.it04`.

#### Worked Example: the cart, turned into all three graphs

**Step 1: velocity from position (slope direction).** Take each 1 s window of the table and divide the change in $x$ by 1 s.

| window (s) | 0–1 | 1–2 | 2–3 | 3–4 | 4–5 | 5–6 | 6–7 | 7–8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\Delta x$ (m) | +7 | +5 | +3 | +1 | −1 | −3 | −5 | −7 |
| $v_{\text{avg}}$ (m/s) | +7 | +5 | +3 | +1 | −1 | −3 | −5 | −7 |

*Why:* with $\Delta t = 1$ s the division changes nothing numerically, but the *unit* becomes m/s. Each value is the velocity of the window's midpoint (0.5 s, 1.5 s, …), since an average best describes the middle of its window.

**Step 2: acceleration from velocity (slope again).** Between consecutive midpoints, $v$ changes by $5-7 = -2$, then $3-5 = -2$, and so on, always $-2$ m/s every 1 s. So $a = \dfrac{-2\ \text{m/s}}{1\ \text{s}} = -2\ \text{m/s}^2$ throughout. *Why:* acceleration is defined as the rate of change of velocity, so we subtract velocities and divide by the time between them.

**Step 3: zoom in to confirm.** A finer sensor gives $x(3.9) = 15.99$ m and $x(4.1) = 15.99$ m. The slope across this short 0.2 s window is $\dfrac{0}{0.2} = 0$, so $v(4) = 0$ m/s. *Why:* a shorter window hugs the curve more tightly, so the average approaches the instantaneous value.

**Step 4: area direction (reverse check).** Along the $a$–$t$ graph, the signed area is $(-2\ \text{m/s}^2)(8\ \text{s}) = -16\ \text{m/s}$. That is the total change in velocity, from $+8$ m/s at $t=0$ to $-8$ m/s at $t=8$ s. For position, add the 1 s strips under the $v$–$t$ graph: $7+5+3+1 = +16$ m going up and $-1-3-5-7 = -16$ m coming down, for a net $0$ m, matching $x(8) - x(0) = 0$. *Why:* signed area accumulates the rate, and each strip's area is rate × time, which has the unit of the quantity below it.

### First-Principles Mechanism & Misconceptions

**Mechanism.** Velocity is a *signed* rate. Its sign tells you the direction along your axis, and its size tells you how quickly position changes. Acceleration is a signed rate of the *velocity*. A positive $a$ means $v$ is moving toward more positive values, and a negative $a$ means toward more negative values. The sign of $a$ describes the direction of the *change in $v$*, not whether the object is "slowing."

**What decides speeding up or slowing down:** compare the signs of $v$ and $a$.

- **Same sign** → the velocity arrow is getting longer → **speeding up**.
- **Opposite signs** → the velocity arrow is getting shorter → **slowing down**.

#### Misconception 1: "Negative acceleration always means slowing down"

> [!question] Predict  
> In the cart's logbook, look at the window $t = 6$ to $7$ s: $v = -5$ m/s and $a = -2\ \text{m/s}^2$. Is the cart speeding up or slowing down?

> [!check]- Answer & Why  
> **Speeding up.** Its speed rises from 4 m/s to 6 m/s across this stretch, since the velocity is more negative at the end. Both $v$ and $a$ are negative (same sign), so $a$ pushes $v$ further in the direction it already points.

**Refute.** The same $a = -2\ \text{m/s}^2$ gave *slowing down* during the first four seconds (when $v>0$) and *speeding up* in the last four (when $v<0$). The sign of $a$ alone cannot decide the outcome.

**Repair.** Use the two-sign rule above. "Negative" is a *direction* on your axis, not a verdict on speed.

#### Misconception 2: "Faster means larger acceleration"

> [!question] Predict  
> A jet cruises in a perfectly straight line at a constant 250 m/s. A cart on a track sits at rest at the instant it starts to move, and in the next second its velocity grows to 2 m/s. Which one has the larger acceleration?

> [!check]- Answer & Why  
> **The cart**: $a = \dfrac{2\ \text{m/s}}{1\ \text{s}} = 2\ \text{m/s}^2$, while the jet has $a = 0$ because its velocity is not changing at all. Acceleration compares velocity *now* with velocity *a moment later*, not how big the velocity is.

**Repair.** Velocity answers "how fast is the position changing?" and acceleration answers "how fast is the velocity changing?" Neither implies the other.

**Boundary conditions.**

- Everything here is **one-axis (straight-line) motion**. Signs stand in for direction.
- **Averages over long windows hide reversals.** The cart's *whole-trip* average velocity is $\dfrac{0\ \text{m}}{8\ \text{s}} = 0$, even though it reached 8 m/s. Use windows short enough that the motion doesn't reverse or change character inside them.
- Zooming in only works for smooth motion. A sudden jump in velocity has no single well-defined slope at the jump itself.

### Contrasting Cases

| Case | $v$ | $a$ | Sign comparison | What happens |
| --- | --- | --- | --- | --- |
| A. Jet cruising straight | $+250$ m/s | $0$ | (no change) | Fast, **zero** acceleration |
| B. Cart at the top ($t=4$ s) | $0$ | $-2\ \text{m/s}^2$ | $v$ crossing zero | Stopped for an instant, **still accelerating** |
| C. Cart rising ($t=1.5$ s) | $+5$ m/s | $-2\ \text{m/s}^2$ | opposite | Slowing down |
| D. Cart returning ($t=6.5$ s) | $-5$ m/s | $-2\ \text{m/s}^2$ | same | Speeding up |
| E. Cyclist leaving a stop | $+0.5$ m/s | $+0.5\ \text{m/s}^2$ | same | Speeding up (see Faded Example) |
| **Non-example:** "the car is going fast" | large $\lvert v\rvert$ | unknown | none | Describes speed, **says nothing** about $a$ |

**What varies and what stays fixed.** Cases B, C and D share *the same* $a$, yet they differ in what the motion looks like. Cases A and B show that "fast" and "accelerating" can separate in *both* directions: A is fast with no acceleration, B is stationary with acceleration. The two-sign rule explains C versus D, and the non-example reminds you that a phrase like "going fast" never answers an acceleration question.

#### Faded Example: a cyclist pulling away

A cyclist starts at rest on a straight path, with east as positive. Positions are logged every 2 s:

| $t$ (s) | 0 | 2 | 4 | 6 |
| --- | --- | --- | --- | --- |
| $x$ (m) | 0 | 1 | 4 | 9 |

**Step 1 (given).** $\Delta x$ per 2 s window: $1,\ 3,\ 5$ m. So $v_{\text{avg}} = 0.5,\ 1.5,\ 2.5$ m/s at midpoints $t = 1,\ 3,\ 5$ s.

> [!question] Step 2  
> Find the acceleration between the first two midpoints. Watch the time gap: it is *not* 1 s.

> [!check]- Answer & Why  
> $a = \dfrac{1.5 - 0.5\ \text{m/s}}{3 - 1\ \text{s}} = \dfrac{1.0}{2} = 0.5\ \text{m/s}^2$. The midpoints are 2 s apart, so we divide by 2 s. The next pair gives $\dfrac{2.5-1.5}{2} = 0.5\ \text{m/s}^2$ also, so $a$ is steady.

> [!question] Step 3  
> Is the cyclist speeding up or slowing down? Use the sign rule, then say what the $v$–$t$ graph looks like.

> [!check]- Answer & Why  
> $v>0$ and $a>0$ (same sign) → **speeding up**. The $v$–$t$ graph is a straight line sloping upward, with a slope of $0.5\ \text{m/s}^2$.

> [!question] Step 4  
> If $a$ stays $0.5\ \text{m/s}^2$, what is the velocity 2 s after the last midpoint ($t=7$ s)? Use signed area under the $a$–$t$ graph.

> [!check]- Answer & Why  
> Area $= 0.5\ \text{m/s}^2 \times 2\ \text{s} = 1.0$ m/s of velocity change, so $v = 2.5 + 1.0 = 3.5$ m/s. The area under a rate graph is the accumulated change in the quantity it measures.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: (a) why is the *slope* of an $x$–$t$ graph a velocity? (b) Why is the unit of acceleration $\text{m/s}^2$, and what does "$2\ \text{m/s}^2$" mean in plain language?

> [!check]- Answer & Why  
> (a) Slope is "rise ÷ run." On an $x$–$t$ graph, the rise is a change in position (m) and the run is a change in time (s), so slope has the unit m/s and measures how fast position changes. (b) Acceleration is a change in velocity (m/s) divided by the time it took (s), giving (m/s)/s $=\text{m/s}^2$. "$2\ \text{m/s}^2$" means velocity grows by 2 m/s every second.

> [!question] 2. Discrimination  
> Using the two-sign rule, classify each case as speeding up, slowing down, or constant speed: (i) $v=+5$ m/s, $a=+2\ \text{m/s}^2$; (ii) $v=-5$ m/s, $a=-2\ \text{m/s}^2$; (iii) $v=-5$ m/s, $a=+2\ \text{m/s}^2$; (iv) $v=+5$ m/s, $a=0$.

> [!check]- Answer & Why  
> (i) speeding up (same sign). (ii) speeding up (same sign, despite $a<0$). (iii) **slowing down** (opposite signs, despite $a>0$). (iv) constant speed ($a=0$ means $v$ is not changing). Case (iii) shows that positive acceleration can mean slowing, the mirror image of Misconception 1.

> [!question] 3. Novel transfer  
> A skater glides along a straight rink, east positive. Her positions at $t = 0,\ 1,\ 2,\ 3$ s are $0,\ 2,\ 6,\ 12$ m. (a) Find $v_{\text{avg}}$ for each 1 s window. (b) Find her acceleration. (c) Is she speeding up or slowing down?

> [!check]- Answer & Why  
> (a) $\Delta x = 2,\ 4,\ 6$ m, so $v_{\text{avg}} = 2,\ 4,\ 6$ m/s. (b) Velocity rises 2 m/s each second, so $a = +2\ \text{m/s}^2$. (c) $v>0$ and $a>0$ (same sign), so speeding up. Each step is a slope: first of $x$–$t$, then of $v$–$t$.

> [!question] 4. Boundary check  
> A cart rolls from $x=0$ out to $x=10$ m and back to $x=0$ over 20 s. (a) What is its average velocity over the whole 20 s? (b) Does that mean it was never moving fast? (c) How would you detect the reversal?

> [!check]- Answer & Why  
> (a) $\Delta x = 0$, so $v_{\text{avg}} = 0$. (b) No: the long window averaged a positive stretch against a negative stretch, so they cancelled. (c) Use short windows (for example 1 s), where the average velocity changes sign at the turnaround. Long-window averages can hide a reversal, so instantaneous values need a short enough window.

> [!question] 5. Spiral link (accumulation as signed area)  
> A cart has $v=+2$ m/s at $t=0$. Its $a$–$t$ graph shows $a=+3\ \text{m/s}^2$ for 5 s. What is its velocity at $t=5$ s? Then say which direction of the slope/area pair you used and why it works.

> [!check]- Answer & Why  
> Signed area $=3\ \text{m/s}^2\times 5\ \text{s}=15$ m/s of velocity change, so $v = 2+15 = 17$ m/s. This is the *area* direction: acceleration is the rate of change of $v$, so accumulating (rate × time) over the window recovers the total change in $v$, the reverse of taking a slope.

### Retention Anchors

- **Primitives:** velocity $= \dfrac{\Delta x}{\Delta t}$ (m/s, signed); acceleration $= \dfrac{\Delta v}{\Delta t}$ ($\text{m/s}^2$, signed); speed $= |v|$.
- **Causal edges:** $x$–$t$ slope → $v$; $v$–$t$ slope → $a$; $a$–$t$ signed area → $\Delta v$; $v$–$t$ signed area → $\Delta x$. Slope and area are reverse operations.
- **Speeding up or slowing down:** same sign for $v$ and $a$ → speeding up; opposite signs → slowing down.
- **Refuted:** "negative $a$ means slowing" ($v<0$, $a<0$ speeds up); "faster means more acceleration" (a jet at constant velocity has $a=0$); "stopped means $a=0$" (the cart at the top has $v=0$ but $a=-2\ \text{m/s}^2$).
- **Boundary:** one axis only; long averages can hide reversals, so use short windows for instantaneous values.
- **Next:** `ch01.it03` rebuilds the case where $a$ is constant, using just these graphs.
