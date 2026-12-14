## Accumulation from rates: distance from speed and area under a rate graph

### Advance Organizer

**Where this fits.** So far you have gone from *distance* to *speed*: shrink a time interval, take a limit, and the average rate becomes an instantaneous rate (the derivative). This unit starts the reverse trip. You are **given the speed and want the distance**.

**The problem it solves.** A speedometer log, a water meter reading in litres per minute, and a power meter reading in watts all report *rates*. What people usually want is the *total*: how far, how much water, how much energy. Turning a rate into a total is called **accumulation**.

**Quick refreshers.** The speedometer problem (ch01) showed that a rate is a slope, $\Delta y/\Delta x$, with units like meters per second. The area of a rectangle is width × height.

```mermaid
flowchart TD
  A["Constant rate: total = rate x time"] --> B["Rectangle on the rate graph: area = total"]
  B --> C["Varying rate: no single rectangle fits"]
  C --> D["Cut time into slices; treat the rate as constant inside each slice"]
  D --> E["Left sum, right sum, midpoint sum"]
  E --> F["Monotone rate: left and right sums bracket the truth"]
  F --> G["Thinner slices: bracket narrows"]
```

---

> [!question] Entry Prediction  
> A car starts from rest at $t=0$ and speeds up so that its speed is $v(t)=t^2$ meters per second (m/s). At $t=4$ s it reads $16$ m/s. Which is closest to the distance it covers in those 4 seconds?  
> (a) about $0$ m, (b) about $20$ m, (c) $64$ m ($16 \text{ m/s} \times 4 \text{ s}$).  
> Commit to an answer and a one-line reason before opening the key.
>
> > [!check]- Answer & Why  
> > (b), about $20$ m. The car is slow for most of the trip. After 1 s it is only at 1 m/s and after 2 s only at 4 m/s. It reaches 16 m/s only at the very end, so (c) wrongly pretends the top speed lasted the whole time. It is not (a), because the speed is positive after $t=0$, so the car does move. The exact answer is about $21.3$ m, and you will see why below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (concrete): constant speed

A car holds $10$ m/s for $5$ s.

- Each second adds $10$ m, so after 5 seconds the total is $10 \times 5 = 50$ m.
- Units agree: $\dfrac{\text{m}}{\text{s}} \times \text{s} = \text{m}$. The seconds cancel.

Now a two-stage trip: $10$ m/s for 5 s, then $4$ m/s for 3 s.

- Stage 1: $10 \times 5 = 50$ m.
- Stage 2: $4 \times 3 = 12$ m.
- Total: $62$ m. Each stage contributes its own "rate × time", and the stages add.

#### Step 2 (representational): the rate graph

Draw the speed against time. Constant $10$ m/s for 5 s is a flat segment at height 10 over a time-width of 5. The rectangle under it has area $10 \times 5 = 50$.

> **Rule for constant rate.** Accumulated quantity = rate × time = **area of the rectangle** under the rate graph. The area carries the units of (rate units) × (time units). For a speed graph that is m/s × s = m, a distance.

The two-stage trip is two rectangles side by side, with total area $50 + 12 = 62$.

#### Step 3 (the problem): the rate changes continuously

For $v(t)=t^2$ no single rectangle fits, because the height keeps changing. The idea is to **cut time into slices and pretend the speed is constant inside each slice**. Each slice becomes a rectangle we can handle, and we add the rectangles.

The only choice is *which* speed to use for a slice:

| Name | Speed used in each slice |
| --- | --- |
| **Left sum** | speed at the **start** of the slice |
| **Right sum** | speed at the **end** of the slice |
| **Midpoint sum** | speed at the **middle** of the slice |

---

### Worked Example: $v(t)=t^2$ on $0 \le t \le 4$, slices 1 s wide

First, the speed table.

| $t$ (s) | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 3.5 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $v$ (m/s) | 0 | 0.25 | 1 | 2.25 | 4 | 6.25 | 9 | 12.25 | 16 |

**Left sum.** Four slices: $[0,1],[1,2],[2,3],[3,4]$. Each rectangle has width 1 s and height equal to the speed at its left edge, so its area is distance covered if the speed were frozen there.

- Distances: $0\times1,\ 1\times1,\ 4\times1,\ 9\times1 = 0,\ 1,\ 4,\ 9$.
- Total: $0+1+4+9 = 14$ m.

**Right sum.** Same slices, using the speed at each right edge.

- Distances: $1,\ 4,\ 9,\ 16$.
- Total: $1+4+9+16 = 30$ m.

**Why these two bracket the truth.** The car keeps speeding up, so within any slice its true speed is *at least* the start speed and *at most* the end speed. The true distance in each slice therefore lies between the left rectangle and the right rectangle. Adding slices keeps that ordering:

$$
14 \le \text{true distance} \le 30.
$$

**Midpoint sum.** Use the speeds at $0.5,\ 1.5,\ 2.5,\ 3.5$ with width 1: $0.25+2.25+6.25+12.25 = 21$ m. This is a single best guess, not a bracket.

(svg_diagram) The graph below shows the left sums as solid rectangles (all under the curve) and the right sums as dashed outlines (all poking above it).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 200" role="img" aria-label="(svg_diagram) Speed v = t squared on 0 to 4 seconds with solid left-endpoint rectangles under the curve and dashed right-endpoint rectangles above it">  
 <title>(svg_diagram) Left and right rectangles for v = t^2, slices 1 s wide</title>  
 <g stroke="currentColor" fill="none" stroke-width="1">  
 <line x1="50" y1="170" x2="265" y2="170" />  
 <line x1="50" y1="170" x2="50" y2="5" />  
 </g>  
 <g fill="currentColor" fill-opacity="0.25" stroke="currentColor" stroke-width="1">  
 <rect x="100" y="160" width="50" height="10" />  
 <rect x="150" y="130" width="50" height="40" />  
 <rect x="200" y="80" width="50" height="90" />  
 </g>  
 <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3">  
 <rect x="50" y="160" width="50" height="10" />  
 <rect x="100" y="130" width="50" height="40" />  
 <rect x="150" y="80" width="50" height="90" />  
 <rect x="200" y="10" width="50" height="160" />  
 </g>  
 <polyline fill="none" stroke="currentColor" stroke-width="2.5" points="50,170 75,167.5 100,160 125,147.5 150,130 175,107.5 200,80 225,47.5 250,10" />  
 <g fill="currentColor" font-size="10" font-family="sans-serif">  
 <text x="47" y="183">0</text><text x="97" y="183">1</text><text x="147" y="183">2</text><text x="197" y="183">3</text><text x="247" y="183">4</text>  
 <text x="268" y="185">t (s)</text>  
 <text x="8" y="14">v (m/s)</text>  
 <text x="30" y="14">16</text>  
 <text x="40" y="173">0</text>  
 <text x="55" y="195">solid = left sum (under) · dashed = right sum (over)</text>  
 </g>  
</svg>

**What halving the slices does.** Use slices 0.5 s wide, reading speeds from the table.

- Left: $(0+0.25+1+2.25+4+6.25+9+12.25)\times 0.5 = 35 \times 0.5 = 17.5$ m.
- Right: $(0.25+1+2.25+4+6.25+9+12.25+16)\times 0.5 = 51\times 0.5 = 25.5$ m.

The bracket tightened from $[14,30]$ to $[17.5,25.5]$.

---

### First-Principles Mechanism & Misconceptions

#### Why finer slices help

Inside a slice the speed can only wander between its start value and its end value. If the slice is narrow, those two values are close, and the rectangle error is small.

Here is the exact size of the bracket for a speed that only increases. Write the right sum minus the left sum with 1-s slices:

$$
(1+4+9+16)-(0+1+4+9).
$$

Every term cancels except the last right-edge speed and the first left-edge speed, which gives $16-0=16$. Multiply by the slice width and you get the general rule:

$$
\text{(right sum)} - \text{(left sum)} = \big(v_{\text{end}}-v_{\text{start}}\big)\times\text{slice width}.
$$

| Slice width (s) | Left sum (m) | Right sum (m) | Gap (m) |
| --- | --- | --- | --- |
| 2 | 8 | 40 | 32 |
| 1 | 14 | 30 | 16 |
| 0.5 | 17.5 | 25.5 | 8 |
| 0.1 | 20.54 | 22.14 | 1.6 |

Each row's gap equals $16\times$ the width, so the gap shrinks in step with the width. This is the same "settles toward a value" pattern as the shrinking-$h$ table in ch01. Both sums close in on about $21.3$ m, and the midpoint sum with 0.1-s slices gives about $21.33$ m. A later unit turns "settles toward" into a precise limit.

> [!note] Direction of travel  
> Derivatives took distance in and gave speed out. Here speed goes in and distance comes out. Whether these two really undo each other is what this chapter eventually proves. For now, treat accumulation as its own tool.

#### Misconception 1: "the area under a speed graph is the area of the region the object moves through"

> [!question] Predict  
> A car drives a winding mountain road at a steady $10$ m/s for $5$ s. The speed graph is a flat rectangle. Does the rectangle's area, $50$, describe the *land* the car travels over, or something else? What would a faster car on the same road change?
>
> > [!check]- Refute & Repair  
> > **Refute.** The graph's horizontal axis is *time*, not position, and its vertical axis is *speed*, not a sideways distance. The rectangle is not a map. A car on a straight road and one on a winding road, both at $10$ m/s for $5$ s, produce the identical rectangle. A faster car on the same road makes a taller rectangle, even though the land is unchanged.  
> > **Repair.** The area counts *accumulated distance along the path* (m/s × s = m). The picture is a ledger, not a map.  
> > **Boundary.** The area is really accumulated *change in position*. If the speed graph goes below zero (moving backward), the backward stretch is subtracted. Distance along the path and net displacement are then different, and a later unit treats this carefully.

#### Misconception 2: "a left-endpoint sum always underestimates"

> [!question] Predict  
> A car brakes with speed $v(t)=16-t^2$ m/s on $0\le t\le 4$, giving speeds $16, 15, 12, 7, 0$ at $t=0,1,2,3,4$. With 1-s slices, will the left sum be too small or too big?
>
> > [!check]- Refute & Repair  
> > **Refute.** The speed is *falling*, so the start of each slice is its fastest moment. Left sum: $(16+15+12+7)\times1=50$. Right sum: $(15+12+7+0)\times1=34$. The true distance is about $42.7$ m, so the left sum is too big.  
> > **Repair.** "Left underestimates" is a fact about *increasing* rates, not about left sums. The rule is: left sum = start-of-slice speed, so it underestimates when speed rises and overestimates when speed falls.  
> > **Boundary.** Even this "monotone" statement fails if the rate rises and falls within the span, as the Contrasting Cases show.

#### Bridge ahead: the same pattern with two changing inputs

Accumulation rests on one move: **small change ≈ rate × small step**. The same move works when a quantity depends on *two* inputs. This is a preview for later chapters; nothing here depends on it.

A rectangle has length $l=5$ and width $w=3$, so area $15$. Grow $l$ by $0.1$ and $w$ by $0.2$.

- Estimate: the area gains about $w\times0.1 + l\times0.2 = 0.3 + 1.0 = 1.3$. Each term is "rate of area per unit change of that side, with the other side held fixed" × the step.
- Check: $5.1\times3.2=16.32$, so the true gain is $1.32$. The missing $0.02$ is the tiny corner $0.1\times0.2$ you met in the product-rule rectangle.

Now let both sides change in time, $l$ at $2$ m/s and $w$ at $1$ m/s, at the instant $l=5,\ w=3$. Dividing the estimate by the time step gives the area's growth rate: $3\cdot2+5\cdot1=11$ m²/s. This is the multivariable chain rule in embryo: rates multiply along each path, then the paths add. Physics 02 uses it to accumulate work as force × small displacement. In machine learning, the list of "rate per input" numbers for a loss is called the **gradient**, and training nudges each input by a small step. Both ideas are defined properly in later units.

---

### Faded Examples

#### Faded Example 1 (the braking car, most steps given)

Speeds at $t=0,1,2,3,4$: $16, 15, 12, 7, 0$ m/s. Slice width $1$ s.

> [!question] Step A  
> The speed only decreases. Which sum is the upper bound, left or right?
>
> > [!check]- Answer & Why  
> > The left sum. On each slice the start speed is the largest the car has, so the left rectangle is at least as tall as the true motion in that slice.

> [!question] Step B  
> Compute both sums and state the bracket. Then check your gap against $\lvert v_{\text{end}}-v_{\text{start}}\rvert\times\text{width}$.
>
> > [!check]- Answer & Why  
> > Left $=16+15+12+7=50$. Right $=15+12+7+0=34$. Bracket: $34\le d\le 50$ m. Gap: $50-34=16$, and $\lvert 0-16\rvert\times1=16$, matching the cancellation rule.

> [!question] Step C  
> Use the midpoint speeds $15.75, 13.75, 9.75, 3.75$ to produce a single estimate. Does it fall inside your bracket?
>
> > [!check]- Answer & Why  
> > $15.75+13.75+9.75+3.75=43$ m, inside $[34,50]$. The midpoint rectangle tends to cancel overshoot on one half of the slice against undershoot on the other, so it lands near the truth (about $42.7$ m).

#### Faded Example 2 (you drive more of it)

A cyclist's speed in m/s at $t=0,5,10,15,20$ s is $2, 6, 9, 11, 12$. Slices are 5 s wide.

> [!question] Produce the bracket for the distance in 20 s, say which sum is which, and verify your gap with the cancellation rule.
>
> > [!check]- Answer & Why  
> > The speed only rises, so left is the lower bound. Left $=(2+6+9+11)\times5=28\times5=140$ m. Right $=(6+9+11+12)\times5=38\times5=190$ m. Bracket: $140\le d\le190$ m. Gap check: $(12-2)\times5=50=190-140$. ✓

---

### Contrasting Cases

| Case | Rate behavior | Left sum | Right sum | What you may conclude |
| --- | --- | --- | --- | --- |
| A. Constant: $10$ m/s over 5 s | flat | $50$ | $50$ | Exact: one rectangle is the answer. |
| B. Speeding up: $v=t^2$, $[0,4]$, 1-s slices | increasing | $14$ | $30$ | Left is a lower bound, right an upper bound. |
| C. Braking: $v=16-t^2$, $[0,4]$, 1-s slices | decreasing | $50$ | $34$ | Left is an **upper** bound, right a lower bound. |
| **Non-example D.** Samples at $t=0$ and $t=2$ both read $4$ m/s, but the car sped up to $10$ m/s in between | rises then falls | $8$ | $8$ | Neither sum is a bound. The two endpoint speeds miss the middle. |

**What to take from the table.**

- A, B, and C all have rates that move in one direction only. That one-way movement is what makes left and right sums trap the truth.
- Case D breaks it. Both sums agree at $8$ m, yet the true distance in that stretch is larger. Agreement between two sums does not prove accuracy if the rate can move both ways between samples. Add more samples inside the stretch before trusting either sum.
- The cases also separate geometry from accumulation: the road shape never appears in any of the numbers, only speed values and time-widths.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why a left sum and a right sum bracket the true distance when the speed only increases. Then state what the gap between them equals.
>
> > [!check]- Answer & Why  
> > In each slice the true speed lies between the start speed (smallest) and end speed (largest), so the true slice distance sits between the left and right rectangles; adding slices preserves this. The gap is $(v_{\text{end}}-v_{\text{start}})\times\text{slice width}$, because after subtracting, all middle terms cancel. The gap therefore shrinks when the slices get thinner.

> [!question] 2. Discrimination  
> A leaking tank loses water at rates $10, 7, 5, 4$ L/min at $t=0,1,2,3$ min. Which of left and right is the overestimate, and what is the bracket for the total water lost in 3 minutes?
>
> > [!check]- Answer & Why  
> > The rate is falling, so left is the overestimate. Left $=(10+7+5)\times1=22$ L. Right $=(7+5+4)\times1=16$ L. Bracket: $16\le \text{lost}\le 22$ L. Gap check: $\lvert4-10\rvert\times1=6=22-16$. ✓

> [!question] 3. Novel transfer  
> Water flows into a tank at rates $3, 5, 6, 6.5$ L/min at $t=0,2,4,6$ min. Give the bracket for litres added in 6 minutes. Then explain, using units, why the answer is in litres and not litres per minute.
>
> > [!check]- Answer & Why  
> > The rate rises, so left is the lower bound. Left $=(3+5+6)\times2=28$ L. Right $=(5+6+6.5)\times2=35$ L. Bracket: $28\le\text{added}\le35$ L. Gap check: $(6.5-3)\times2=7$. ✓ Each rectangle is (L/min) × (min), so minutes cancel and litres remain: an accumulated amount, not a rate.

> [!question] 4. Spiral link (rates and secant slopes)  
> In ch00 and ch01 you used a table of *distances* to get average speeds as secant slopes $\Delta s/\Delta t$. What is the exact opposite operation in this unit, what inputs does it take, and what does it produce?
>
> > [!check]- Answer & Why  
> > Secant slope turns a table of *accumulated quantity* (distance) into a *rate* by dividing a change by a time-width. Slicing does the reverse: it takes a table of *rates* (speeds), multiplies each by a time-width, and adds the pieces to get an accumulated quantity (distance). One divides by $\Delta t$, the other multiplies by it, which is why the units flip between m/s and m.

---

### Retention Anchors

- **Primitive.** Constant rate × time = accumulated quantity = area of a rectangle under the rate graph. Units: (m/s) × s = m.
- **Primitive.** A varying rate is approximated by constant-rate slices: left sum (start speed), right sum (end speed), midpoint sum (middle speed).
- **Causal edge.** Rate moves only one way, so each slice's truth is trapped between its left and right rectangles, so left and right sums bracket the answer.
- **Causal edge.** The gap between right and left sums is $\lvert v_{\text{end}}-v_{\text{start}}\rvert\times\text{width}$, so thinner slices give a tighter bracket.
- **Refuted.** The area under a speed graph is not the land the object travels over. It is accumulated distance, a ledger of rate × time.
- **Refuted.** "Left always underestimates" is false. Left underestimates for increasing rates and overestimates for decreasing rates.
- **Boundary.** Bracketing needs a rate that moves in one direction. For a rate that rises and falls between samples, add samples before trusting any sum, and treat negative rates as subtracting.
- **Forward bridge.** "Small change ≈ rate × small step," summed over steps or over several inputs, underlies accumulated work in physics and the gradient in machine learning.
