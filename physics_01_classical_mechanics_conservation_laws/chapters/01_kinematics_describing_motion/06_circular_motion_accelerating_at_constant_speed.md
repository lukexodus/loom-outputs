## Circular Motion: Accelerating at Constant Speed

### Advance Organizer

**Where this fits.** So far this chapter has described motion along a line and the curved arcs of projectiles, using position, velocity, acceleration and their graphs. Now the speed stays at one number while the *direction* keeps changing: a car on a roundabout, the tip of a clock hand, the Moon circling Earth.

**The problem it solves.** We defined acceleration as the rate of change of *velocity*, and velocity is an arrow with a length and a direction. Does turning the arrow count as a change? If so, how big is it and which way does it point? You already have every tool needed to answer.

**Three-sentence refreshers:**

- *ch00.it05:* Triangles with the same shape ("similar") have equal ratios between corresponding sides.
- *ch00.it06:* A vector is an arrow with a length and a direction. The change $\Delta$ is "final minus initial", drawn from the tip of the initial arrow to the tip of the final arrow when their tails sit together.
- *ch01.it02:* Acceleration is $\Delta v \div \Delta t$, the rate at which the velocity changes.

**Words pre-trained for this unit:**

- *Radius* $r$: the distance from the centre of a circle to its edge.
- *Chord*: a straight segment joining two points on a circle.
- *Constant speed*: the *length* of the velocity arrow never changes.
- *Uniform circular motion*: moving around a circle at constant speed.

**New ideas (three):** the velocity arrow points along the path (the *tangent*). At constant speed on a circle, $\Delta v$ is still not zero and points inward. Similar triangles give its size, $v^2/r$.

### Entry Prediction

> [!question] Commit before reading on  
> A toy train runs around a circular track of radius $2.0\ \text{m}$ at a steady $4.0\ \text{m/s}$ on the speedometer, seen from above.
>
> 1. Is its acceleration zero or not zero?
> 2. If not zero, which way does it point: forward along the track, backward, outward away from the centre, or inward toward the centre?
> 3. Which size is closest: $0$, $2$, $8$, or $32\ \text{m/s}^2$?

> [!check]- Answer & Why  
> Not zero. It points **inward** toward the centre, and it is about $8\ \text{m/s}^2$ (just under $g$). The speedometer reports only the *length* of the velocity arrow. Acceleration depends on the whole arrow, and the arrow keeps turning. You will build all three answers below instead of taking them on trust.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (concrete): the velocity arrow lies along the path

Velocity is displacement divided by a time $\Delta t$. Take $\Delta t$ very small. In that instant the train moves a tiny distance, and the tiny piece of track it covers looks almost straight, like a zoomed-in curve (the slope idea from ch01.it01). So the velocity arrow points along that tiny straight piece. The straight line a curve *looks like* when you zoom in on one point is called the **tangent** there.

Take the train running counterclockwise seen from above, speed $4.0\ \text{m/s}$:

| Train at | Velocity arrow (length $4.0\ \text{m/s}$) points |
| --- | --- |
| 3 o'clock (east side) | north |
| 12 o'clock (north side) | west |
| 9 o'clock (west side) | south |
| 6 o'clock (south side) | east |

All four arrows have the same length but different directions. Subtracting two equal-length arrows that point different ways cannot give zero.

#### Step 2 (concrete numbers): a worked example of subtracting two arrows

**Worked Example 1.** Use a reference frame with its origin at the centre of the track, $+x$ east and $+y$ north. The train starts at 3 o'clock, $(2.0,\,0)\ \text{m}$, and a quarter-turn later it is at 12 o'clock, $(0,\,2.0)\ \text{m}$.

1. **Write both velocity arrows as components.** At 3 o'clock the train heads north, so $\vec v_1 = (0,\ +4.0)\ \text{m/s}$. At 12 o'clock it heads west, so $\vec v_2 = (-4.0,\ 0)\ \text{m/s}$. *Why:* components let us subtract arrows with plain signed arithmetic.
2. **Subtract: $\Delta\vec v = \vec v_2 - \vec v_1$.** $\Delta\vec v = (-4.0 - 0,\ 0 - 4.0) = (-4.0,\ -4.0)\ \text{m/s}$. *Why:* this is the "change arrow" from ch00.it06, final minus initial.
3. **Size and direction of $\Delta\vec v$.** Pythagoras gives $\sqrt{4.0^2 + 4.0^2} = 5.66\ \text{m/s}$. Both components are negative and equal, so it points southwest.
4. **Find the time taken.** The circumference is $2\pi r = 2\pi(2.0) = 12.57\ \text{m}$, so a quarter is $3.14\ \text{m}$. Speed is constant, so $\Delta t = 3.14 \div 4.0 = 0.785\ \text{s}$.
5. **Average acceleration.** $\Delta v \div \Delta t = 5.66 \div 0.785 = 7.2\ \text{m/s}^2$, pointing southwest.
6. **Direction check.** Halfway through the quarter-turn the train is at $(1.41,\ 1.41)$, northeast of the centre. Southwest from there points straight at the centre. The acceleration points **inward**.

Why $7.2$ and not the $8$ we predicted? A quarter-turn is a big step, and the inward direction itself rotates during it (west at the start, south at the end), so the average blurs. Shrinking the step, with each row computed the same way, shows the trend:

| Turn angle used | Average acceleration |
| --- | --- |
| $90^\circ$ | $7.20\ \text{m/s}^2$ |
| $45^\circ$ | $7.80\ \text{m/s}^2$ |
| $10^\circ$ | $7.99\ \text{m/s}^2$ |
| tiny step (limit) | $8.0\ \text{m/s}^2 = 4.0^2 \div 2.0$ |

#### Step 3 (abstract): why the limit is $v^2/r$ for *any* circle

Zoom in on two close moments, A and B. The left panel shows the positions. The right panel shows the two velocity arrows moved so their tails touch, with $\Delta\vec v$ drawn between their tips.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 285" width="100%" style="max-width:600px;font-family:sans-serif;font-size:13px" role="img" aria-label="Left: top view of a circle with positions A and B, two radii to the centre O, and a dashed chord. Right: the two velocity arrows drawn tail to tail with the change arrow between their tips.">  
<title>Position triangle and velocity triangle in circular motion (svg_diagram)</title>  
<text x="150" y="14" text-anchor="middle" font-weight="bold" fill="currentColor">Positions (top view)</text>  
<text x="420" y="14" text-anchor="middle" font-weight="bold" fill="currentColor">Velocity arrows, tails together</text>  
<circle cx="150" cy="150" r="100" fill="none" stroke="#888" stroke-width="1.5" />  
<line x1="150" y1="150" x2="200" y2="63.4" stroke="#888" stroke-width="1.5" />  
<line x1="150" y1="150" x2="100" y2="63.4" stroke="#888" stroke-width="1.5" />  
<line x1="200" y1="63.4" x2="100" y2="63.4" stroke="#888" stroke-width="1.5" stroke-dasharray="4 3" />  
<line x1="200" y1="63.4" x2="156.7" y2="38.4" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="100" y1="63.4" x2="56.7" y2="88.4" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<path d="M191.3 58.4 L186.3 67.1 L195 72.1" fill="none" stroke="#888" stroke-width="1" />  
<path d="M91.3 68.4 L96.3 77.1 L105 72.1" fill="none" stroke="#888" stroke-width="1" />  
<path d="M176 135 A30 30 0 0 0 124 135" fill="none" stroke="currentColor" stroke-width="1" />  
<circle cx="200" cy="63.4" r="3.5" fill="currentColor" />  
<circle cx="100" cy="63.4" r="3.5" fill="currentColor" />  
<circle cx="150" cy="150" r="3.5" fill="currentColor" />  
<text x="208" y="62" fill="currentColor">A</text>  
<text x="86" y="62" fill="currentColor">B</text>  
<text x="150" y="167" text-anchor="middle" fill="currentColor">O</text>  
<text x="150" y="112" text-anchor="middle" fill="currentColor">θ</text>  
<text x="150" y="80" text-anchor="middle" fill="currentColor">s</text>  
<text x="178" y="112" fill="currentColor">r</text>  
<text x="122" y="112" text-anchor="end" fill="currentColor">r</text>  
<text x="162" y="32" fill="`#2563eb`">v<tspan dy="3" font-size="10">A</tspan></text>  
<text x="26" y="104" fill="`#2563eb`">v<tspan dy="3" font-size="10">B</tspan></text>  
<text x="150" y="272" text-anchor="middle" fill="currentColor">Triangle O-A-B: sides r, r and chord s</text>  
<line x1="420" y1="120" x2="359.4" y2="85" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="420" y1="120" x2="359.4" y2="155" stroke="`#2563eb`" stroke-width="2.5" marker-end="url(#hb)" />  
<line x1="359.4" y1="85" x2="359.4" y2="155" stroke="`#dc2626`" stroke-width="2.5" marker-end="url(#hr)" />  
<path d="M398.35 107.5 A25 25 0 0 0 398.35 132.5" fill="none" stroke="currentColor" stroke-width="1" />  
<circle cx="420" cy="120" r="3.5" fill="currentColor" />  
<text x="381" y="124" text-anchor="middle" fill="currentColor">θ</text>  
<text x="390" y="92" fill="`#2563eb`">v<tspan dy="3" font-size="10">A</tspan></text>  
<text x="390" y="156" fill="`#2563eb`">v<tspan dy="3" font-size="10">B</tspan></text>  
<text x="350" y="124" text-anchor="end" fill="`#dc2626`">Δv</text>  
<text x="300" y="225" fill="currentColor">Triangle of arrows: sides v, v and |Δv|</text>  
<text x="300" y="245" fill="currentColor">Same apex angle θ ⇒ same shape,</text>  
<text x="300" y="263" fill="currentColor">so |Δv| / v = s / r</text>  
</svg>

**The derivation, one cause per step:**

1. **Position triangle O-A-B.** It is isosceles (two sides equal to $r$) with chord $s$ and apex angle $\theta$ at the centre.
2. **Each velocity arrow is perpendicular to its radius.** The base angle at A of the position triangle is $(180^\circ-\theta)/2$. As B slides toward A, $\theta \to 0$, so this angle approaches $90^\circ$. The chord AB turns into the tangent, so the tangent meets the radius at $90^\circ$. This is the right-angle mark in the diagram.
3. **The velocity triangle is the position triangle turned a quarter-turn.** Turning both arrows $90^\circ$ keeps the angle between them, so the angle between $\vec v_A$ and $\vec v_B$ is also $\theta$. The velocity triangle is isosceles (sides $v$, $v$, $|\Delta v|$) with the same apex angle, so it has the same shape.
4. **Similar triangles keep ratios.** $\dfrac{|\Delta v|}{v} = \dfrac{s}{r}$.
5. **Chord to distance.** For a tiny $\Delta t$ the chord is almost the distance travelled, $s \approx v\,\Delta t$.
6. **Combine.** $|\Delta v| = v\cdot\dfrac{v\,\Delta t}{r}$, so

   $$
   a = \frac{|\Delta v|}{\Delta t} = \frac{v^2}{r}.
   $$
7. **Direction.** In the velocity triangle the base angles are also $(180^\circ-\theta)/2 \to 90^\circ$. So $\Delta\vec v$ is perpendicular to $\vec v$ (the tangent), which means it lies along the radius. The picture shows it pointing toward O: **inward**. An inward acceleration like this is called **centripetal** ("centre-seeking").

**Dimension check:** $\text{m}^2/\text{s}^2 \div \text{m} = \text{m/s}^2$, which is the unit of acceleration.

#### Faded Example

**Faded Example.** A point on the rim of a spinning disc has $r = 0.50\ \text{m}$ and speed $3.0\ \text{m/s}$. The disc turns counterclockwise seen from above. Use the 3 o'clock point.

*Step 1 (given):* the radius runs east, the tangent is perpendicular to it, and the motion is counterclockwise, so $\vec v$ points **north**.

> [!question] Step 2: Which way does the acceleration point at that moment?

> [!check]- Answer & Why  
> **West**, toward the centre. $\Delta\vec v$ is perpendicular to the tangent and lies along the radius, and it points to the side the velocity arrow is turning toward, which is inward.

> [!question] Step 3: How big is it? Include a dimension check.

> [!check]- Answer & Why  
> $a = v^2/r = 3.0^2/0.50 = 9.0/0.50 = 18\ \text{m/s}^2$. Units: $\text{m}^2/\text{s}^2 \div \text{m} = \text{m/s}^2$ ✓.

> [!question] Step 4: The disc speeds up until the rim moves at $6.0\ \text{m/s}$ (assume that speed is then steady). Predict $a$ *without* a calculator, then confirm.

> [!check]- Answer & Why  
> Doubling $v$ gives $2^2 = 4$ times the acceleration. That gives $72\ \text{m/s}^2$, and $6.0^2/0.50 = 72$ ✓. Doubling $v$ makes the chord $s = v\Delta t$ twice as long *and* makes each arrow twice as long, so $|\Delta v|$ grows by $2\times 2$.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart LR
  A["Velocity arrow is tangent, so it turns as the object goes round"] --> B["Two arrows of equal length v but different directions"]
  B --> C["Δv = v_B − v_A is not zero"]
  C --> D["Velocity triangle is the position triangle turned 90°, so they are similar"]
  D --> E["|Δv| / v = s / r"]
  E --> F["Short Δt: s ≈ v·Δt"]
  F --> G["a = |Δv| / Δt = v² / r, pointing to the centre"]
```

**Scaling in both variables.** $|\Delta v| = v\cdot(s/r)$ with $s = v\Delta t$. Doubling $v$ doubles both $v$ and $s$, so $a$ becomes $4\times$. Doubling $r$ leaves $v$ and $s$ unchanged but halves $s/r$, so $a$ becomes $\tfrac12\times$. A bigger circle bends the path more gently, so the arrow turns less per metre travelled.

**Boundary conditions.**

- The formula assumes **constant speed**. If the speed also changes, there is an extra acceleration *along* the track, a tangential piece equal to the rate of change of speed. The inward piece is still $v^2/r$, but the total acceleration is the arrow sum of both.
- It is exact only in the small-$\Delta t$ limit (the table of shrinking steps showed this).
- This unit only *describes* the acceleration. It does not say what in the surroundings produces it. That is the next chapter's question.

#### Misconception 1: "Constant speed means zero acceleration"

> [!question] Predict  
> The train's speedometer is steady at $4.0\ \text{m/s}$. A classmate says: "Nothing is speeding up or slowing down, so the acceleration is zero." Which step in the Worked Example would break first if they were right?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Step 2 breaks. If $a$ were zero then $\Delta\vec v$ would be $(0,0)$, but we computed $(-4.0,\,-4.0)\ \text{m/s}$. The speedometer reports only the *length* of $\vec v$. **Repair:** acceleration is the rate of change of the whole velocity *arrow*. A change in length *or* a change in direction counts. Constant speed means the length is fixed, not that the arrow is unchanged.

#### Misconception 2: "A released object flies radially outward"

> [!question] Predict  
> A hammer thrower spins the hammer head in a horizontal circle (seen from above, ignoring its fall and air). At the instant of release the head is at the thrower's right-hand side. Which way does it fly: straight outward along the radius, or some other direction?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** it flies along the **tangent**. At the instant of release the velocity arrow is tangent to the circle, and an arrow does not "remember" the radius. Once nothing is changing the arrow, $a = 0$ and the rate definition says $\vec v$ stays the same, in direction and in length. **Repair:** an outward path would need an *outward* velocity component, and the arrow had none (a tangent is perpendicular to the radius). The inward acceleration was what kept bending the arrow. Remove it and the bending stops.

### Contrasting Cases

| Case | $v$ | $r$ | Does the velocity arrow change? | Acceleration |
| --- | --- | --- | --- | --- |
| **A.** Toy train | $4.0\ \text{m/s}$ | $2.0\ \text{m}$ | direction only | $8.0\ \text{m/s}^2$ inward |
| **B.** Hammer head (illustrative values) | $25\ \text{m/s}$ | $1.8\ \text{m}$ | direction only | $\approx 347\ \text{m/s}^2$ inward ($\approx 35\,g$) |
| **C.** Moon around Earth (nearly circular) | $\approx 1.0\times10^{3}\ \text{m/s}$ | $\approx 3.8\times10^{8}\ \text{m}$ | direction only | $\approx 2.7\times10^{-3}\ \text{m/s}^2$ inward |
| **D.** Train on the same circle, doubled speed | $8.0\ \text{m/s}$ | $2.0\ \text{m}$ | direction only | $32\ \text{m/s}^2$ ($4\times$) |
| **E.** Train at original speed on a circle of double radius | $4.0\ \text{m/s}$ | $4.0\ \text{m}$ | direction only | $4.0\ \text{m/s}^2$ ($\tfrac12\times$) |
| **Non-example 1.** Train on a straight track | $4.0\ \text{m/s}$ | no circle | no | $0$ |
| **Non-example 2.** Train on the circle, speeding up from $3.0$ to $5.0\ \text{m/s}$ | changing | $2.0\ \text{m}$ | direction **and** length | inward part plus a tangential part; $v^2/r$ gives only the inward part |

**What the table shows.**

- Cases A to C span toy-sized to astronomical, and the same recipe works because only $v$ and $r$ enter.
- Non-example 1 is a circle of infinite radius: $r\to\infty$ gives $a = v^2/r \to 0$, which agrees with the straight-line result.
- Non-example 2 is the boundary of the model: constant speed is what lets $v^2/r$ describe the *whole* acceleration.
- The test for any scenario is the same: *does the velocity arrow change in length or direction?* If yes, there is acceleration.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From a blank page, sketch the velocity arrows at two close moments for an object in uniform circular motion. Show $\Delta\vec v$, explain why it points inward, and derive $a = v^2/r$ in your own words.

> [!check]- Answer & Why  
> Tangent arrows $\vec v_A$, $\vec v_B$ of equal length $v$ with angle $\theta$ between them. $\Delta\vec v = \vec v_B - \vec v_A$ runs tip to tip, and for small $\theta$ it is perpendicular to $\vec v$, so it lies along the radius toward the centre. The velocity triangle is the position triangle (sides $r$, $r$, $s$) turned $90^\circ$, so $|\Delta v|/v = s/r$. With $s \approx v\Delta t$ this gives $|\Delta v|/\Delta t = v^2/r$.

> [!question] 2. Discrimination  
> Which of these have non-zero acceleration, and in what direction? (a) A car cruising straight at $30\ \text{m/s}$. (b) A car on a circular track at a steady $10\ \text{m/s}$. (c) A ball at the very top of a vertical throw, where its speed is momentarily $0$. (d) A car on a straight road speeding up.

> [!check]- Answer & Why  
> Only (a) is zero, since its arrow is unchanged. (b) is inward, because the arrow turns. (c) is $9.8\ \text{m/s}^2$ downward: $v = 0$ for an instant, but the velocity is still changing (the slope of the $v$–$t$ graph is $-g$). Speed zero does not mean acceleration zero. (d) points forward, along the velocity, because the arrow lengthens. The test is the same in every case: does the velocity arrow change in length or direction?

> [!question] 3. Novel transfer  
> (a) A cyclist rides a curve of radius $12\ \text{m}$ at a steady $6.0\ \text{m/s}$. Find her acceleration. (b) She rides the same curve at $12\ \text{m/s}$. Predict the new value by scaling, then check. (c) A ride moves its riders on a circle at $10\ \text{m/s}$, and the designers want $a \le 20\ \text{m/s}^2$. What is the smallest allowable radius?

> [!check]- Answer & Why  
> (a) $a = 6.0^2/12 = 3.0\ \text{m/s}^2$, inward. (b) Doubling $v$ gives $4\times$, so $12\ \text{m/s}^2$, and $12^2/12 = 12$ ✓. (c) Rearrange: $r = v^2/a = 100/20 = 5.0\ \text{m}$. A smaller $r$ would bend the path more sharply and push $a$ above the limit, which is the scaling-in-$r$ result run backward.

> [!question] 4. Spiral link (vectors and rates)  
> A runner at point P moves $4.0\ \text{m/s}$ due east. $2.0\ \text{s}$ later, at point Q, she moves $4.0\ \text{m/s}$ due north. Find $\Delta\vec v$ (size and direction) and the average acceleration. Does she turn left or right, and how can you tell from $\Delta\vec v$?

> [!check]- Answer & Why  
> With $x$ east and $y$ north, $\vec v_P = (4.0,\,0)$ and $\vec v_Q = (0,\,4.0)$. Then $\Delta\vec v = (-4.0,\,+4.0)\ \text{m/s}$, so $|\Delta\vec v| = \sqrt{16+16} = 5.66\ \text{m/s}$, pointing northwest. $\Delta v\div\Delta t = 5.66/2.0 = 2.8\ \text{m/s}^2$, northwest. The acceleration points toward the inside of the turn, so the centre lies northwest of her path, which is a **left** turn (east to north). This reuses tip-to-tail subtraction (ch00.it06), Pythagoras (ch00.it05) and acceleration as $\Delta v\div\Delta t$ (ch01.it02).

### Retention Anchors

**Lean primitives**

- Velocity arrow = tangent to the path, length = speed.
- Acceleration = change of the *arrow* per time, so a change of direction counts.
- Uniform circular motion: $a = v^2/r$, directed inward (centripetal).

**Causal edges**

- Turning arrow → $\Delta\vec v \ne 0$ → inward, because $\Delta\vec v \perp \vec v$ in the small-step limit.
- Velocity triangle ∼ position triangle → $|\Delta v|/v = s/r$.
- $s \approx v\Delta t$ → $a = v^2/r$.
- Double $v$ → $4\times a$. Double $r$ → $\tfrac12\times a$.

**Refuted misconceptions**

- *"Constant speed means zero acceleration"*: speed is the arrow's length. The direction changes, so $\Delta\vec v \neq 0$.
- *"A released object flies radially outward"*: it leaves along the tangent, the direction of its velocity arrow at that instant.

**Boundary**

- If the speed also changes, there is an extra tangential piece of acceleration along the velocity.

**Next:** this chapter has described motion without asking what produces it. The next chapter starts the "why" side of mechanics.
