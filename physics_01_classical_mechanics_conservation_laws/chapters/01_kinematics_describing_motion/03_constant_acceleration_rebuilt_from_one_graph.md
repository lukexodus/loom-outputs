## Constant Acceleration, Rebuilt from One Graph

### Advance Organizer

**Goal.** Rebuild the equations for steadily changing velocity from one sketch, then pick the right one for an unseen problem. You do not need to memorise a formula sheet.

**Two refreshers.**

- **Algebra moves:** you can square a number, undo a square with a square root (remembering both signs, $\pm$), and substitute one equation into another to remove an unknown.
- **Velocity and acceleration:** velocity $v$ is the slope of the position–time graph, and acceleration $a$ is the slope of the velocity–time (v–t) graph.

**When this procedure applies.** It applies when the acceleration is **constant**: the velocity changes by the same amount in every equal slice of time, so the v–t graph is one straight line. We treat the moving object as a point moving along a straight line.

**The five quantities.** Choose a positive direction and start a clock at the beginning of the motion you are studying.

| Symbol | Meaning | SI unit |
| --- | --- | --- |
| $v_0$ | velocity when the clock reads zero ("v-nought") | m/s |
| $v$ | velocity at the end of the interval | m/s |
| $a$ | constant acceleration | m/s² |
| $t$ | time elapsed since the clock started | s |
| $\Delta x$ | displacement: final position minus starting position | m |

> [!question] Entry Prediction  
> A cyclist speeds up steadily from 2 m/s to 10 m/s in 4 s.
>
> 1. How far does she travel: 8 m, 24 m or 40 m?
> 2. When she has covered **half that distance**, is her velocity below 6 m/s, exactly 6 m/s, or above 6 m/s?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **24 m.** 8 m assumes she stays at her slowest velocity, and 40 m assumes she stays at her fastest. A steady climb from 2 to 10 m/s averages 6 m/s, and $6 \times 4 = 24$ m.
> 2. **Above 6 m/s.** She reaches 6 m/s at half the *time* (2 s). In those 2 s she averages only 4 m/s and covers 8 m, which is short of 12 m. She reaches the 12 m mark later, when she is faster. Half the time is not half the distance.

---

### Conceptual Why + Worked Example

#### Start with numbers

A cart starts at 3 m/s and gains 2 m/s every second.

| Time (s) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Velocity (m/s) | 3 | 5 | 7 | 9 | 11 |

Cut the motion into 1 s strips. Each strip has a straight top, so its area is exactly the average of its two end heights times 1 s: $4 + 6 + 8 + 10 = 28$ m.

#### Now draw it

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 290" role="img" aria-label="Velocity-time line split into a rectangle and a triangle (svg_diagram)" style="max-width:100%;height:auto">  
<title>Velocity-time line split into a rectangle and a triangle (svg_diagram)</title>  
<rect x="60" y="196" width="360" height="54" fill="`#4a90d9`" fill-opacity="0.25" />  
<polygon points="60,196 420,196 420,52" fill="`#e0912f`" fill-opacity="0.3" />  
<line x1="60" y1="250" x2="465" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="250" x2="60" y2="30" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="196" x2="420" y2="52" stroke="currentColor" stroke-width="3" />  
<line x1="60" y1="196" x2="420" y2="196" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="52" x2="420" y2="52" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="420" y1="250" x2="420" y2="52" stroke="currentColor" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="20" text-anchor="middle">v (m/s)</text>  
<text x="472" y="254">t (s)</text>  
<text x="52" y="200" text-anchor="end">v₀ = 3</text>  
<text x="52" y="56" text-anchor="end">v = 11</text>  
<text x="60" y="268" text-anchor="middle">0</text>  
<text x="150" y="268" text-anchor="middle">1</text>  
<text x="240" y="268" text-anchor="middle">2</text>  
<text x="330" y="268" text-anchor="middle">3</text>  
<text x="420" y="268" text-anchor="middle">4</text>  
<text x="240" y="228" text-anchor="middle">rectangle: 3 × 4 = 12 m</text>  
<text x="325" y="170" text-anchor="middle">triangle: ½ × 4 × 8 = 16 m</text>  
<text x="175" y="118" text-anchor="middle">slope = a = 2 m/s²</text>  
<text x="430" y="128">rise = a·t = 8</text>  
</g>  
</svg>

The whole shape is a **trapezium** (a four-sided shape with one pair of parallel sides, also called a trapezoid). Here the parallel sides are the two vertical edges, of heights $v_0$ and $v$.

#### Relation 1: read the slope

Slope is rise divided by run, so $a = \dfrac{v - v_0}{t}$. Multiply by $t$ and add $v_0$:

$$
v = v_0 + at
$$

**Why it works:** you start with $v_0$, and every second adds another $a$. Check: $3 + 2 \times 4 = 11$ m/s.

#### Relation 2: measure the area

The area under a v–t line is the displacement, because each thin strip is (velocity) × (small time). The trapezium is as wide as $t$, and its average height is halfway between its ends:

$$
\Delta x = \frac{v_0 + v}{2}\,t
$$

**Why halfway:** the part of the line above the middle height exactly fills the gap below it.

You can also add the rectangle $v_0 t$ to the triangle $\tfrac12 \times t \times at$:

$$
\Delta x = v_0 t + \tfrac12 a t^2
$$

Both are the same area. Check: $\frac{3 + 11}{2} \times 4 = 28$ m, and $12 + 16 = 28$ m.

#### Relation 3: remove the clock

Sometimes you neither know the time nor need it. Relation 1 gives $t = \dfrac{v - v_0}{a}$ (when $a \neq 0$). Substitute this into Relation 2:

$$
\Delta x = \frac{(v + v_0)}{2}\cdot\frac{(v - v_0)}{a}
$$

Multiply out the top: $(v + v_0)(v - v_0) = v^2 - v v_0 + v_0 v - v_0^2 = v^2 - v_0^2$. The middle terms cancel, so:

$$
v^2 = v_0^2 + 2a\,\Delta x
$$

Check: $11^2 = 121$, and $3^2 + 2 \times 2 \times 28 = 121$.

> [!question] Close the loop  
> For the cyclist ($v_0 = 2$ m/s, $a = 2$ m/s², moving forward), what is her velocity at 12 m?

> [!check]- Answer & Why  
> $v^2 = 2^2 + 2 \times 2 \times 12 = 52$, so $v \approx 7.2$ m/s. We take the positive root because she is moving in the positive direction. It is above 6 m/s, as the graph argument predicted.

#### Choosing a relation

Each relation leaves one quantity out. Pick the one that leaves out what you neither know nor want.

```mermaid
flowchart TD
    A{"Is a constant for the whole interval?"}
    A -->|"No, it jumps between steady values"| B["Split into stages and treat each one"]
    B --> A
    A -->|"No, it keeps changing"| C["Use the area under the actual v-t graph"]
    A -->|"Yes"| D["List knowns and wanted: v0, v, a, t, Δx"]
    D --> E{"Which quantity is the spare?"}
    E -->|"Δx"| F["v = v0 + at"]
    E -->|"a"| G["Δx = (v0 + v)t / 2"]
    E -->|"t"| H["v² = v0² + 2aΔx"]
    E -->|"v, and t is known"| I["Δx = v0 t + at² / 2"]
    E -->|"v, but t is wanted"| J["First find v from v² relation, then t from v = v0 + at"]
```

The last branch matters. Solving $\Delta x = v_0 t + \tfrac12 a t^2$ for $t$ gives a **quadratic** (the unknown appears both squared and unsquared). Two simple solves avoid it.

#### Worked example: finding an unknown time

*A motorcycle moving at 6 m/s speeds up at a constant 2 m/s² over the next 40 m. How long does this take?*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Set the frame | Forward is positive; clock and position start at zero where the speeding up begins | Signs and $t$ have no meaning without this |
| 2. List | $v_0 = 6$, $a = 2$, $\Delta x = 40$; want $t$; $v$ unknown | Three knowns are enough |
| 3. Choose | $t$ is wanted but sits squared in the direct route, so find $v$ first | Avoids $40 = 6t + t^2$ |
| 4. First solve | $v^2 = 36 + 2(2)(40) = 196$, so $v = \pm 14$ | Squaring hides the sign |
| 5. Pick the sign | $v = +14$ m/s | It started forward and only gained forward velocity |
| 6. Second solve | $t = \dfrac{14 - 6}{2} = 4$ s | Velocity gained divided by gain per second |
| 7. Check by area | $\dfrac{6 + 14}{2} \times 4 = 40$ m ✓ | An independent relation recovers the given distance |

---

### Faded Example

> [!question] Fill the blanks  
> A car moving at 20 m/s brakes with a steady acceleration of size 4 m/s². How long does it take to travel the next 42 m?
>
> 1. Forward is positive, so $a =$ ______ m/s². (Why that sign?)
> 2. Known: $v_0 = 20$, $\Delta x = 42$. Wanted: $t$. First find ______ using the relation ______.
> 3. $v^2 =$ ______, so $v = \pm$ ______.
> 4. The physical choice is $v =$ ______ because ______.
> 5. $t =$ ______ s.
> 6. Check with the trapezium area: ______.

> [!check]- Answer & Why
>
> 1. $a = -4$. The acceleration points opposite to the forward velocity, so the car slows.
> 2. Find $v$ using $v^2 = v_0^2 + 2a\,\Delta x$, which does not contain $t$.
> 3. $v^2 = 400 + 2(-4)(42) = 64$, so $v = \pm 8$.
> 4. $v = +8$ m/s. A braking car slows toward a stop and has not reversed.
> 5. $t = \dfrac{8 - 20}{-4} = 3$ s.
> 6. $\dfrac{20 + 8}{2} \times 3 = 42$ m ✓.
>
> **About the other root:** $v = -8$ gives $t = 7$ s. It describes an object that keeps the same acceleration, stops, reverses and passes the 42 m mark again. A braking car does not do that: at 5 s it stops and its acceleration is no longer $-4$ m/s².

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "These equations fit any motion"

A tricycle starts from rest, speeds up for 5 s to 10 m/s, holds that velocity for 10 s, then slows to rest in 5 s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 195" role="img" aria-label="Stop-and-go velocity-time graph in three stages (svg_diagram)" style="max-width:100%;height:auto">  
<title>Stop-and-go velocity-time graph in three stages (svg_diagram)</title>  
<polygon points="60,150 160,50 360,50 460,150" fill="`#4a90d9`" fill-opacity="0.25" stroke="currentColor" stroke-width="2" />  
<line x1="160" y1="50" x2="160" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="360" y1="50" x2="360" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="60" y1="150" x2="490" y2="150" stroke="currentColor" />  
<line x1="60" y1="150" x2="60" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="20" text-anchor="middle">v (m/s)</text>  
<text x="52" y="54" text-anchor="end">10</text>  
<text x="60" y="168" text-anchor="middle">0</text>  
<text x="160" y="168" text-anchor="middle">5</text>  
<text x="360" y="168" text-anchor="middle">15</text>  
<text x="460" y="168" text-anchor="middle">20 s</text>  
<text x="127" y="130" text-anchor="middle">25 m</text>  
<text x="260" y="105" text-anchor="middle">100 m</text>  
<text x="393" y="130" text-anchor="middle">25 m</text>  
</g>  
</svg>

> [!question] Test the shortcut  
> Someone uses $v_0 = 0$, $v = 0$, $t = 20$ s in $\Delta x = \frac{v_0 + v}{2}t$. What do they get, and what does the graph say?

> [!check]- Answer & Why  
> The shortcut gives **0 m**. The graph area gives $25 + 100 + 25 =$ **150 m**. The shortcut assumes one straight line from the first velocity to the last, which here runs flat along zero. The acceleration was $+2$, then $0$, then $-2$ m/s², so each stage needs its own calculation.

#### Misconception 2: "Average velocity is always $(v_0 + v)/2$"

Here is a velocity that does **not** change steadily.

| Time (s) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Actual velocity (m/s) | 0 | 1 | 4 | 9 | 16 |
| Straight line between the ends | 0 | 4 | 8 | 12 | 16 |

> [!question] Is the average 8 m/s?  
> Estimate the displacement using 1 s strips, then divide by 4 s.

> [!check]- Answer & Why  
> **No.** The strips give $0.5 + 2.5 + 6.5 + 12.5 = 22$ m, an average of about 5.5 m/s. Thinner strips settle near 21.3 m, or about 5.3 m/s. The curve stays below the straight line between the ends, so it encloses less area. The halfway rule is guaranteed only when the v–t graph is straight.

#### Other places to stop and think

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A braking object reaches $v = 0$ and stays stopped | The equations carry on and predict backward motion | Find the stopping time first and end the stage there |
| An object really does reverse with the same $a$ | $\Delta x$ is displacement, which can be less than distance travelled | Split at $v = 0$ to total the distance |
| $v^2$ comes out negative | No real velocity exists | The object never reaches that position under this acceleration |
| $a = 0$ | You cannot divide by $a$ | Use $\Delta x = v_0 t$ |
| Several stages | Each clock and displacement restarts | The final velocity of one stage is $v_0$ for the next; add the displacements |

---

### Exit Check (Unassisted Problem & Transfer)

Close the notes. For each problem, sketch the v–t graph first.

> [!question] A. Unassisted  
> A tram passes a signpost at 5 m/s and speeds up at a constant 1.5 m/s². How long does it take to reach a second post 32 m ahead, and how fast is it going there?

> [!check]- Answer & Why  
> Find $v$ first, because going straight for $t$ would give a quadratic.  
> $v^2 = 25 + 2(1.5)(32) = 121$, so $v = +11$ m/s (still moving forward).  
> $t = \dfrac{11 - 5}{1.5} = 4$ s.  
> Check: $\dfrac{5 + 11}{2} \times 4 = 32$ m ✓.

> [!question] B. Transfer: two stages  
> A driver moving at 18 m/s sees a stalled truck 40 m ahead. For 0.8 s she has not yet touched the brake, so the velocity stays the same. She then brakes at a constant $-5$ m/s². Does she stop in time? If not, how fast is she going at impact?

> [!check]- Answer & Why  
> **Stage 1** ($a = 0$): $\Delta x = 18 \times 0.8 = 14.4$ m, leaving $25.6$ m.  
> **Stage 2** ($a = -5$): stopping needs $0 = 18^2 + 2(-5)\Delta x$, so $\Delta x = 32.4$ m. That exceeds 25.6 m, so **she hits the truck**.  
> At 25.6 m of braking: $v^2 = 324 - 10(25.6) = 68$, so $v \approx 8.2$ m/s.  
> The stages must be separate because $a$ changes when the brake is applied.

> [!question] C. Transfer: not about motion  
> Water flows into an empty drum. The flow rate starts at 2 litres per second and increases steadily by 0.5 litres per second, every second. How long until the drum holds 96 litres?

> [!check]- Answer & Why  
> The structure is identical: flow rate plays the role of $v$, its steady rate of increase plays the role of $a$, and volume (the area under the rate graph) plays the role of $\Delta x$.  
> Final rate: $q^2 = 2^2 + 2(0.5)(96) = 100$, so $q = 10$ L/s.  
> Time: $t = \dfrac{10 - 2}{0.5} = 16$ s.  
> Check: $\dfrac{2 + 10}{2} \times 16 = 96$ L ✓. The relations come from the geometry of a straight rate line, so they work for any steadily changing rate.

---

### Retention Anchors

**Rebuild in three moves:** draw one straight v–t line, then take its **slope** ($v = v_0 + at$), take its **area** (trapezium), and **remove $t$** ($v^2 = v_0^2 + 2a\,\Delta x$).

| Trigger | Action |
| --- | --- |
| "Steadily", "uniformly", "constant acceleration" | These relations apply |
| Distance given, time wanted, final velocity unknown | Find $v$ first, then $t$ |
| "Then brakes", "then cruises", "after a delay" | Split into stages |
| Curved v–t graph | Use the area under the curve |

**Invariants.**

- Within one stage, $a$ is the same at every instant.
- Displacement is the signed area under the v–t line.
- From rest, doubling the time gives four times the displacement. At the same braking acceleration, doubling the speed gives four times the stopping distance.

**Error traps.**

- Giving $a$ a positive sign automatically when the object is slowing while moving in the positive direction.
- Taking the positive square root without checking the direction of motion.
- Using one equation across a change in acceleration.
- Running a braking calculation past the moment the object stops.
