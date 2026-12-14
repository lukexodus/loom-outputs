## Angular Kinematics and Radians

### Advance Organizer

**Where you are.** You have spent five chapters describing motion of a point (position, velocity, acceleration), what causes it (forces), and what is conserved (energy, momentum). Chapter 6 asks a new question: how do we describe and explain a *spinning* object, where different parts move at different speeds? This unit builds the **description** of rotation (the kinematics). Later units ask what causes it.

**Two refreshers you will use:**

- *Constant acceleration, rebuilt from one graph (ch01.it03):* on a velocity-time graph, acceleration is the slope, and the change in position is the area under the line. A straight-line graph gives a trapezium area.
- *Circular motion (ch01.it06):* a point moving in a circle at constant speed $v$ on radius $r$ still accelerates, because its velocity arrow keeps turning. That acceleration points inward with size $v^2/r$.

**The problem this unit solves.** A spinning disc has thousands of points, each with a different speed. Tracking each one is hopeless. We want **one number for the whole disc**, plus a rule that converts it into the speed at any chosen radius.

**New terms (each defined where it appears):** radian, angular velocity $\omega$, angular acceleration $\alpha$, tangential acceleration $a_t$.

> [!question] Entry Prediction  
> A flat disc turns steadily, making exactly one full turn every 2.0 s. Ant A sits 0.10 m from the centre. Ant B sits 0.40 m from the centre. Both ride the disc without slipping.
>
> Commit to a prediction before reading on: (a) Which ant moves faster along its path, A, B, or the same? (b) By what factor?

> [!check]- Answer & Why  
> **(a) Ant B is faster. (b) Exactly 4 times faster.** In one turn, each ant travels once around its own circle. The circle's length is $2\pi r$, so B covers 4 times as much path (because $0.40 / 0.10 = 4$) in the *same* 2.0 s. Same time and 4 times the distance means 4 times the speed. What the two ants share is *how fast the whole disc turns*, not how fast they move along their paths. This is the central idea of the unit.

---

### Concrete-to-Abstract Model

#### Step 1: Concrete case, with numbers

Take the disc from the prediction. In one full turn (2.0 s):

|  | Radius $r$ | Path in one turn $2\pi r$ | Speed = path ÷ time |
| --- | --- | --- | --- |
| Ant A | 0.10 m | 0.628 m | 0.314 m/s |
| Ant B | 0.40 m | 2.51 m | 1.26 m/s |

The turn is the same for both. The path length and the speed scale with $r$. We need a way to say "how much the disc has turned" that does not depend on which ant we look at.

#### Step 2: Representation. An angle measured by arc ÷ radius

Look at two points on the same two spokes of a disc: one near the centre, one far out. The arcs between the spokes differ in length, but they are the *same fraction* of their circles. Two sectors with the same opening are scaled copies of each other, so the **ratio arc ÷ radius is fixed** (the same "similar shapes keep side ratios" idea you used for similar triangles).

(svg_diagram) Same turn, two radii: the arc grows with $r$, the ratio arc ÷ radius does not.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 190" width="100%" role="img" aria-labelledby="t1 d1" style="max-width:520px;color:inherit">  
 <title id="t1">(svg_diagram) Arcs at two radii for the same angle</title>  
 <desc id="d1">Two rays from a centre O separated by one radian. An inner arc at radius r1 and an outer arc at radius r2 span the same angle; the outer arc is longer by the ratio r2 over r1.</desc>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <line x1="60" y1="150" x2="190" y2="150" />  
 <line x1="60" y1="150" x2="138" y2="29" />  
 <path d="M 120 150 A 60 60 0 0 0 92.4 99.5" stroke-width="3" />  
 <path d="M 180 150 A 120 120 0 0 0 124.8 49.1" stroke-width="3" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="12">  
 <circle cx="60" cy="150" r="3" />  
 <text x="46" y="168">O</text>  
 <text x="84" y="166">r₁</text>  
 <text x="144" y="166">r₂</text>  
 <text x="118" y="132">θ</text>  
 <text x="70" y="112" text-anchor="end">s₁</text>  
 <text x="108" y="64" text-anchor="end">s₂</text>  
 <text x="196" y="154">s₂ / r₂ = s₁ / r₁ = θ</text>  
 </g>  
</svg>

**Definition.** The angle $\theta$ (theta) that a turn opens is

$$
\theta = \frac{s}{r}
$$

where $s$ is the arc length and $r$ is the radius. The unit is the **radian (rad)**. One radian is the angle whose arc is exactly one radius long. Because $s$ and $r$ are both lengths, the radian is a length ÷ length ratio, a pure number. "rad" is a label that tells you which angle unit you used.

Rearranged, this is the link between angle and distance travelled:

$$
s = r\theta \qquad (\theta \text{ in radians})
$$

#### Step 3: Invariant. A full turn is $2\pi$ rad

One full turn has arc $s = 2\pi r$ (the circumference), so

$$
\theta_{\text{full turn}} = \frac{2\pi r}{r} = 2\pi \approx 6.28\ \text{rad}
$$

The $r$ cancels, which is why a full turn is $2\pi$ rad for *every* circle.

| Turn | Degrees | Radians |
| --- | --- | --- |
| Full turn | 360° | $2\pi \approx 6.28$ |
| Half turn | 180° | $\pi \approx 3.14$ |
| Quarter turn | 90° | $\pi/2 \approx 1.57$ |
| One radian | ≈ 57.3° | 1 |

To convert, multiply degrees by $\pi/180$.

---

#### Step 4: Rates of turning, from the graph argument you already own

You already know that an average rate is a change divided by a time, and that an instantaneous rate is the slope of a zoomed-in curve. Apply the same idea to angle. Pick a positive turning direction (say counterclockwise), exactly as you chose a positive direction for $x$. A turn the other way is then negative.

- **Angular velocity** $\omega$ (omega) is the rate of change of angle: $\omega = \Delta\theta / \Delta t$, the slope of a $\theta$–$t$ graph. Unit: rad/s.
- **Angular acceleration** $\alpha$ (alpha) is the rate of change of $\omega$: $\alpha = \Delta\omega / \Delta t$, the slope of an $\omega$–$t$ graph. Unit: rad/s².

Now the constant-acceleration argument transfers line by line. Take an $\omega$–$t$ graph that is a straight line from $\omega_0$ (starting value) to $\omega$ (value at time $t$):

- Slope is $\alpha$, so $\omega = \omega_0 + \alpha t$.
- The area under the line is a trapezium, which is the angle turned: $\Delta\theta = \tfrac12(\omega_0 + \omega)\,t$.
- Eliminating $t$ between those two statements gives $\omega^2 = \omega_0^2 + 2\alpha\,\Delta\theta$.

| Straight-line motion (ch01.it03) | Rotation (this unit) |
| --- | --- |
| $x$ | $\theta$ |
| $v$ | $\omega$ |
| $a$ | $\alpha$ |
| $v = v_0 + at$ | $\omega = \omega_0 + \alpha t$ |
| $\Delta x = \tfrac12(v_0+v)t$ | $\Delta\theta = \tfrac12(\omega_0+\omega)t$ |
| $v^2 = v_0^2 + 2a\Delta x$ | $\omega^2 = \omega_0^2 + 2\alpha\Delta\theta$ |

You do not need to memorise this table. It is the *same graph*, with new symbols on the axes. If you forget a line, redraw the straight-line $\omega$–$t$ graph and read the slope and area. These relations hold only while $\alpha$ is constant, which is when the graph is a straight line.

#### Step 5: Rim relations, from $s = r\theta$

Now connect to the speeds of the ants. On a **rigid** disc (one that does not stretch or bend, so every point keeps its distance from the centre), a point at radius $r$ stays at that radius. In a short time $\Delta t$ the disc turns by $\Delta\theta = \omega\,\Delta t$, so the point travels an arc

$$
s = r\,\Delta\theta = r\omega\,\Delta t \quad\Rightarrow\quad v = \frac{s}{\Delta t} = r\omega
$$

The same step for the *change* in speed, with $r$ fixed:

$$
\Delta v = r\,\Delta\omega \quad\Rightarrow\quad a_t = \frac{\Delta v}{\Delta t} = r\alpha
$$

Here $a_t$ is the **tangential acceleration**: the part of a point's acceleration that points along its path and changes its *speed*. Check it against the ants: $\omega = 2\pi/2.0 = 3.14$ rad/s, so $v_A = 0.10 \times 3.14 = 0.314$ m/s and $v_B = 0.40 \times 3.14 = 1.26$ m/s. These match the table. ✔

**Directions (vector geometry).** A point's velocity vector is *tangent* to its circle, which means perpendicular to the radius arrow drawn from the centre to the point. A point has two perpendicular acceleration components:

- $a_t = r\alpha$ along the tangent (changes speed), and
- the inward (centripetal) component $a_c = v^2/r$ (changes direction). Substituting $v = r\omega$ gives $a_c = r\omega^2$.

Because the two are perpendicular, the total size is $\sqrt{a_t^2 + a_c^2}$ (Pythagorean theorem).

```mermaid
graph LR
  TH["θ (rad): how far the disc has turned"] -->|slope of θ-t| OM["ω (rad/s): turning rate, shared by every point"]
  OM -->|slope of ω-t| AL["α (rad/s²): change in turning rate"]
  TH -->|"× r  (s = rθ)"| S["s: arc length at radius r"]
  OM -->|"× r"| V["v = rω: speed at radius r, tangent to path"]
  AL -->|"× r"| AT["a_t = rα: speed-changing acceleration"]
  OM -->|"v²/r with v = rω"| AC["a_c = rω²: inward, direction-changing"]
```

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

A disc starts from rest and speeds up with constant $\alpha = 3.0$ rad/s² for 4.0 s. A point sits 0.25 m from the centre. Find (i) $\omega$ at 4.0 s, (ii) the number of full turns, (iii) the point's speed, tangential acceleration, and inward acceleration at 4.0 s, and (iv) the size of its total acceleration.

**Step 1: Choose a positive direction and list what we know.** Counterclockwise is positive. $\omega_0 = 0$ (starts from rest), $\alpha = +3.0$ rad/s², $t = 4.0$ s, $r = 0.25$ m.  
*Why:* a single sign convention keeps every later sign meaningful, as it did for straight-line motion.

**Step 2: Final turning rate.** $\omega = \omega_0 + \alpha t = 0 + (3.0)(4.0) = 12$ rad/s.  
*Why:* the slope of the $\omega$–$t$ graph is $\alpha$, so $\omega$ climbs by 3.0 rad/s every second. After 4 s it has climbed by 12.

**Step 3: Angle turned.** $\Delta\theta = \tfrac12(\omega_0+\omega)t = \tfrac12(0+12)(4.0) = 24$ rad.  
*Why:* this is the area of the triangle under the $\omega$–$t$ line. Turns $= 24 / 2\pi = 3.8$ turns. Dividing by $2\pi$ converts radians into full turns, since one turn is $2\pi$ rad.

**Step 4: Rim quantities at 4.0 s.**

- Speed: $v = r\omega = (0.25)(12) = 3.0$ m/s.
- Tangential acceleration: $a_t = r\alpha = (0.25)(3.0) = 0.75$ m/s².
- Inward acceleration: $a_c = r\omega^2 = (0.25)(144) = 36$ m/s².

*Why:* the rim relations apply because the disc is rigid, so $r$ is fixed. *Cross-check:* $v^2/r = 9.0/0.25 = 36$ m/s², which agrees with $r\omega^2$. ✔ *Dimension check:* rad/s × m gives m/s, because rad carries no dimension.

**Step 5: Total acceleration.** The components are perpendicular, so $a = \sqrt{0.75^2 + 36^2} \approx 36$ m/s².  
*Why:* tangent and inward directions are at 90°, so we add them with the Pythagorean theorem. The result is almost entirely inward, because at 12 rad/s the point is already moving fast and its direction is changing quickly, while its speed is changing slowly.

#### Faded example

A fan blade tip is 0.30 m from the axis. The fan is turning at $\omega_0 = +8.0$ rad/s when the power is cut, and it slows with constant $\alpha = -2.0$ rad/s² (negative because it opposes the positive turning direction). Steps 1 and 2 are done for you.

1. **Setup:** positive direction = the fan's current turning direction; $\omega_0 = +8.0$ rad/s, $\alpha = -2.0$ rad/s², final $\omega = 0$.
2. **Stopping time:** $\omega = \omega_0 + \alpha t \Rightarrow 0 = 8.0 + (-2.0)t \Rightarrow t = 4.0$ s.
3. **Your turn:** how many radians does the fan turn before stopping, and what was the blade tip's speed just as the power was cut?

> [!question] Faded Step  
> Finish step 3. Give $\Delta\theta$ in radians (and in turns) and the tip's initial speed. Use the trapezium-area idea, not a memorised formula.

> [!check]- Answer & Why  
> $\Delta\theta = \tfrac12(\omega_0 + \omega)t = \tfrac12(8.0 + 0)(4.0) = 16$ rad, which is $16 / 2\pi \approx 2.5$ turns. The $\omega$–$t$ graph is a straight line falling from 8.0 to 0 over 4.0 s, so the area is a triangle with base 4.0 and height 8.0. The tip's initial speed is $v = r\omega_0 = (0.30)(8.0) = 2.4$ m/s. *Cross-check with the elimination formula:* $\omega^2 = \omega_0^2 + 2\alpha\Delta\theta \Rightarrow 0 = 64 + 2(-2.0)\Delta\theta \Rightarrow \Delta\theta = 16$ rad ✔. The negative $\alpha$ is why the blade slows. Dropping the sign would give a fan that speeds up forever.

#### Misconception repair

**Misconception 1: "Every point on a spinning disc moves at the same linear speed."**

*Refutation:* compare arc lengths in one turn. Ant A (0.10 m) travels $2\pi(0.10) = 0.63$ m, and Ant B (0.40 m) travels $2\pi(0.40) = 2.5$ m, in the *same* time. They cannot have the same speed. What every point on a rigid disc shares is the **angle turned per second**, $\omega$. Speed is $v = r\omega$, so it grows in proportion to the distance from the axis. At the centre ($r = 0$) the speed is zero, which makes sense, because that point only spins in place.

**Misconception 2: "Degrees work in $s = r\theta$."**

*Refutation:* test it with a full turn. If $\theta = 360$ (degrees), the formula gives $s = 360\,r$. The true arc of a full turn is the circumference, $2\pi r \approx 6.28\,r$. The formula is off by a factor of about 57. Test it with a small angle too: a 1° arc on a 1 m radius is about 0.0175 m, but "$s = r\theta$" with $\theta = 1$ would say 1 m. The relation $s = r\theta$ is true *because* a radian is *defined* as arc ÷ radius. Degrees are a different unit, defined as $1/360$ of a turn, and they carry a hidden conversion factor of $\pi/180$.

**Boundary conditions (when this model works and when it breaks):**

- $s = r\theta$ and $v = r\omega$ require **radians**.
- A single shared $\omega$ requires a **rigid body**. A stretching rubber band or swirling water has no one $\omega$ for the whole object.
- The "$\omega_0 + \alpha t$" family of equations requires **constant $\alpha$** (a straight-line $\omega$–$t$ graph).
- These are *descriptions* of turning. Nothing yet says what *causes* $\alpha$. That is the next unit's question.

---

### Exit Check (Production & Transfer)

> [!question] Question 1 (causal explanation)  
> In two or three sentences and without looking back: why does a point farther from the centre of a spinning disc move faster, even though the whole disc completes each turn in the same time? Then say why the formula $s = r\theta$ would give a wrong answer if $\theta$ were in degrees.

> [!check]- Answer & Why  
> In one turn the disc turns through the same angle at every radius, but the outer point's circle is longer ($2\pi r$ grows with $r$), so it covers more path in the same time. That means a larger speed, $v = r\omega$, with the same $\omega$ for everyone. The formula $s = r\theta$ comes from the definition of the radian as arc ÷ radius. With $\theta$ in degrees, a full turn would give $360\,r$ instead of the true $2\pi r$, so the result would be wrong by a factor of $180/\pi \approx 57$.

> [!question] Question 2 (novel application)  
> A playground roundabout starts from rest and speeds up uniformly at $\alpha = 0.20$ rad/s² for 5.0 s. Child P sits 2.5 m from the axis, and child Q sits 1.0 m from the axis. At $t = 5.0$ s, find: (a) $\omega$; (b) the angle turned, in radians and turns; (c) the speeds of P and Q; (d) P's tangential and inward accelerations.

> [!check]- Answer & Why  
> **(a)** $\omega = \omega_0 + \alpha t = 0 + (0.20)(5.0) = 1.0$ rad/s. The roundabout is rigid, so P and Q share this value.  
> **(b)** $\Delta\theta = \tfrac12(0 + 1.0)(5.0) = 2.5$ rad, which is $2.5 / 2\pi \approx 0.40$ turn. This is the area of the triangle under the $\omega$–$t$ line.  
> **(c)** $v_P = r\omega = (2.5)(1.0) = 2.5$ m/s and $v_Q = (1.0)(1.0) = 1.0$ m/s. The ratio 2.5 : 1.0 matches the ratio of their radii, as the rigid-disc model predicts.  
> **(d)** $a_t = r\alpha = (2.5)(0.20) = 0.50$ m/s² along the path, and $a_c = r\omega^2 = (2.5)(1.0)^2 = 2.5$ m/s² inward. *Check:* $v^2/r = 6.25/2.5 = 2.5$ ✔. The speed-changing part ($a_t$) is smaller than the direction-changing part ($a_c$), and the two are perpendicular.

> [!question] Question 3 (spot the error)  
> A student says: "The arc of a 90° turn at a radius of 2.0 m is $s = r\theta = (2.0)(90) = 180$ m." Find the error and give the correct value.

> [!check]- Answer & Why  
> The student used degrees in a formula that requires radians. Convert first: $90° = \pi/2 \approx 1.57$ rad. Then $s = (2.0)(1.57) = 3.1$ m. Sanity check: a quarter of the circumference $2\pi(2.0) = 12.6$ m is $3.1$ m ✔. A 180 m arc would be bigger than 14 whole circles of this size, which is clearly impossible for a quarter turn.

---

### Retention Anchors

**Core primitives**

- **Radian:** $\theta = s/r$. A ratio of two lengths, so the unit is a pure number labelled "rad". One full turn is $2\pi$ rad.
- **Angular velocity** $\omega = \Delta\theta/\Delta t$ (rad/s) and **angular acceleration** $\alpha = \Delta\omega/\Delta t$ (rad/s²). They are the slopes of the $\theta$–$t$ and $\omega$–$t$ graphs.
- **Rim relations:** $s = r\theta$, $v = r\omega$, $a_t = r\alpha$, each one the angular quantity multiplied by $r$.

**Causal edges**

- The same graph argument (slope = rate, area = change) that gave $v = v_0 + at$ gives $\omega = \omega_0 + \alpha t$ and $\Delta\theta = \tfrac12(\omega_0+\omega)t$.
- Similar sectors keep arc ÷ radius fixed, so one $\theta$ describes every radius at once.
- One shared $\omega$ plus a radius gives the speed at that radius, and speed grows in proportion to $r$.
- Spiral link to ch01.it06: $a_c = v^2/r$ becomes $a_c = r\omega^2$ once $v = r\omega$ is substituted. A point on a speeding-up disc has both an inward component and a tangential component, perpendicular to each other.

**Boundary conditions**

- Radians are required for $s = r\theta$, $v = r\omega$, and $a_t = r\alpha$.
- One shared $\omega$ requires a rigid body.
- The constant-$\alpha$ equations require a straight-line $\omega$–$t$ graph.
- Signs follow one chosen positive turning direction. A slowing disc has $\alpha$ opposite to $\omega$.

**Next:** ch06.it01 gave you the *language* of rotation. The next unit, ch06.it02, begins asking what a push must look like to change a spinning object's $\omega$.
