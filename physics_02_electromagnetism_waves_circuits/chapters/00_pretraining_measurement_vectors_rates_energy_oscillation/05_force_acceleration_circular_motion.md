## Force, Acceleration & Circular Motion

### Advance Organizer

**Where this fits.** Physics 02 covers electric fields, circuits, magnetic induction, and waves. Almost every problem in it has the same skeleton: *something pushes or pulls on an object, and the object's velocity changes as a result.* A charge in an electric field, an electron bent into a loop, a satellite held in orbit: each one needs the link between **forces** and **motion**. This unit builds that link with one object you can picture, a ball whirled on a string.

**What problem it solves.** Given what acts on an object, predict how it accelerates, and given a motion, work out the force it requires.

**Two refreshers you will use:**

- **Vectors** (ch00.it03): arrows with a size and a direction. They add tip to tail, and they split into components.
- **Rates of change** (ch00.it04): acceleration is how fast velocity changes. You measure it as (change in velocity) ÷ (time taken), then shrink the time interval to get the rate at one instant.

**Three ideas to build (plus one you already own):**

1. The **free-body diagram**, a bookkeeping sketch of the forces on one object.
2. **Newton's second and third laws.**
3. **Centripetal acceleration**, the inward acceleration of anything moving on a circle.

**Defaults used throughout:** $g = 9.8\ \text{m/s}^2$. Strings are massless and do not stretch. The ball moves on a smooth horizontal surface, so gravity and the surface's push cancel. We work only at speeds far below the speed of light, from the viewpoint of someone standing still on the ground. That is an *inertial frame*, a viewpoint that is not itself accelerating or spinning.

---

> [!question] Entry Prediction  
> You whirl a ball on a string in a horizontal circle at **constant speed**, seen from directly above. Commit to answers before reading on:
>
> 1. At one instant, which way does the ball's **acceleration** point? (a) along its motion, (b) away from the center, (c) toward the center, (d) it has none, because its speed is constant.
> 2. The string snaps at that instant. Which path does the ball follow? (a) straight outward along the radius, (b) straight along the direction it was moving, (c) it keeps curving.
>
> > [!check]- Answer & Why
> >
> > 1. **(c) toward the center.** Acceleration means the velocity *vector* is changing, and direction is part of a vector. Constant speed with changing direction is still acceleration. Option (d) mixes up speed with velocity.
> > 2. **(b) straight along the direction it was moving.** The only force holding the ball on the circle was the string's inward pull. With the string gone, nothing pulls the ball inward or outward, so its velocity stops changing. The next sections explain why this rules out an "outward force."

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: what you feel

Whirl a 0.20 kg ball on a 0.80 m string at 4.0 m/s. Your hand feels a steady tug pulling it toward the ball. Faster whirling gives a stronger tug, and a heavier ball gives a stronger tug. Your hand must keep pulling the ball *inward* the whole time, even though the ball is moving *sideways*.

**Pre-training the words:**

- A **force** is a push or a pull. It is a vector, measured in **newtons** (N), where $1\ \text{N} = 1\ \text{kg·m/s}^2$.
- **Mass** $m$ measures how strongly an object resists changes in its velocity, in kilograms.
- The **net force** is the vector sum of *all* forces acting on one object.

#### Stage 2 — Representational: the free-body diagram

A **free-body diagram (FBD)** reduces a situation to one object (a dot) and the arrows of every force acting **on** it. Each arrow starts at the dot and carries a label naming its source.

(svg_diagram)

<svg viewBox="0 0 400 280" width="400" role="img" aria-label="(svg_diagram) Top view of a ball on a string with velocity tangent and tension toward the center">  
<title>(svg_diagram) Top view: ball moving on a circle; velocity is tangent, the only horizontal force (tension T) points to the center</title>  
<defs>  
<marker id="ahb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="`#1f6feb`" /></marker>  
<marker id="ahr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="`#d1242f`" /></marker>  
</defs>  
<circle cx="140" cy="140" r="90" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<circle cx="140" cy="140" r="4" fill="currentColor" />  
<text x="100" y="162" font-size="12" fill="currentColor">hand (center)</text>  
<circle cx="230" cy="140" r="9" fill="currentColor" />  
<line x1="230" y1="131" x2="230" y2="55" stroke="`#1f6feb`" stroke-width="3" marker-end="url(#ahb)" />  
<text x="242" y="85" font-size="13" fill="`#1f6feb`">v (along the path)</text>  
<line x1="221" y1="140" x2="158" y2="140" stroke="`#d1242f`" stroke-width="3" marker-end="url(#ahr)" />  
<text x="180" y="130" font-size="13" fill="`#d1242f`">T (string on ball)</text>  
<text x="140" y="262" font-size="12" text-anchor="middle" fill="currentColor">dashed circle = the path, radius r</text>  
</svg>

*Reading the diagram:* the blue velocity arrow is **not** a force, so it never belongs in an FBD. It is drawn only to show the direction of motion. The red tension arrow is the only horizontal force. Seen from the side, gravity (down) and the surface's push (up) cancel, so they add nothing sideways.

| FBD rule | Why |
| --- | --- |
| Draw only forces **on** the chosen object | Motion of an object depends only on what acts on *it* |
| Label each arrow with its source ("string," "gravity") | Every force must have something causing it |
| Never draw "$ma$" or velocity as a force | They are results or descriptions, not pushes or pulls |

---

### Newton's Second and Third Laws

**Second law.** The net force on an object and its acceleration are tied together:

$$
\vec F_{\text{net}} = m\,\vec a
$$

This is a *vector* equation. The acceleration points in the **same direction** as the net force, and its size is $F_{\text{net}}/m$. A special case: if $\vec F_{\text{net}} = 0$, then $\vec a = 0$, so velocity does not change. The object keeps its speed and direction, or stays at rest.

**Third law.** If object A pushes on object B with a force, then B pushes back on A with a force of **equal size and opposite direction**. The two forces of a pair act on **different objects**.

Applied to the ball: the string pulls the ball inward with $T$, and the ball pulls the string (and so your hand) outward with $T$. These two arrows would appear on two *different* FBDs, one for the ball and one for the hand, so they never cancel each other.

> [!question] Quick Check — Third Law  
> A student says: "The string pulls the ball in with 4 N and the ball pulls the string out with 4 N, so the forces cancel and the ball shouldn't accelerate." Find the flaw.
>
> > [!check]- Answer & Why  
> > The two forces act on **different objects**. To find the ball's acceleration you add only forces **on the ball**: just the inward 4 N from the string. That gives a nonzero net force. The 4 N outward pull acts on the string and hand, so it belongs in a different FBD.

---

### Deriving Centripetal Acceleration (Concrete → Abstract)

We now know the ball accelerates toward the center. How big is that acceleration? We find it from the definition: average acceleration is (change in velocity) ÷ (time), then we shrink the interval.

(svg_diagram)

<svg viewBox="0 0 400 240" width="400" role="img" aria-label="(svg_diagram) Two similar isosceles triangles: radii with arc, and velocity vectors with velocity change">  
<title>(svg_diagram) Position triangle (radii r, arc Δs) and velocity triangle (velocities v, change Δv) share the same apex angle φ</title>  
<defs>  
<marker id="ahb2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="`#1f6feb`" /></marker>  
<marker id="ahr2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="`#d1242f`" /></marker>  
</defs>  
<line x1="100" y1="200" x2="68.9" y2="84.1" stroke="currentColor" stroke-width="2" />  
<line x1="100" y1="200" x2="131.1" y2="84.1" stroke="currentColor" stroke-width="2" />  
<line x1="68.9" y1="84.1" x2="131.1" y2="84.1" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="62" y="150" font-size="13" text-anchor="end" fill="currentColor">r</text>  
<text x="138" y="150" font-size="13" fill="currentColor">r</text>  
<text x="100" y="72" font-size="13" text-anchor="middle" fill="currentColor">Δs = v·Δt</text>  
<text x="100" y="172" font-size="13" text-anchor="middle" fill="currentColor">φ</text>  
<text x="100" y="220" font-size="12" text-anchor="middle" fill="currentColor">circle's center</text>  
<line x1="280" y1="200" x2="256.7" y2="113.1" stroke="`#1f6feb`" stroke-width="2.5" marker-end="url(#ahb2)" />  
<line x1="280" y1="200" x2="303.3" y2="113.1" stroke="`#1f6feb`" stroke-width="2.5" marker-end="url(#ahb2)" />  
<line x1="259" y1="113.1" x2="299" y2="113.1" stroke="`#d1242f`" stroke-width="2.5" marker-end="url(#ahr2)" />  
<text x="248" y="165" font-size="13" text-anchor="end" fill="`#1f6feb`">v (before)</text>  
<text x="312" y="165" font-size="13" fill="`#1f6feb`">v (after)</text>  
<text x="280" y="100" font-size="13" text-anchor="middle" fill="`#d1242f`">Δv</text>  
<text x="280" y="172" font-size="13" text-anchor="middle" fill="currentColor">φ</text>  
<text x="280" y="220" font-size="12" text-anchor="middle" fill="currentColor">arrows drawn tail to tail</text>  
</svg>

**Derivation, one causal step at a time:**

1. In a short time $\Delta t$ the ball travels an arc of length $\Delta s = v\,\Delta t$.
2. By the definition of a radian, the angle swept is $\varphi = \Delta s / r$.
3. The velocity arrow always points along the tangent, a quarter-turn from the radius. So when the ball sweeps angle $\varphi$, the velocity arrow also turns by exactly $\varphi$. Its length stays $v$.
4. Both triangles in the diagram are isosceles with the same apex angle $\varphi$, so they are similar. For small $\varphi$ the arc is nearly the straight chord:

$$
\frac{\Delta v}{v} = \frac{\Delta s}{r} \quad\Rightarrow\quad \Delta v = \frac{v\,\Delta s}{r} = \frac{v\cdot v\,\Delta t}{r}
$$

5. Divide by $\Delta t$:

$$
a_c = \frac{\Delta v}{\Delta t} = \frac{v^2}{r}
$$

6. **Direction:** as $\varphi$ shrinks, the base angles of the velocity triangle approach 90°, so $\Delta v$ is perpendicular to $v$. It lies on the side the velocity is turning toward, which is the center.

**The rule (centripetal acceleration):** an object moving at constant speed $v$ on a circle of radius $r$ has acceleration of size $v^2/r$ pointing at the center. Combined with the second law, the inward net force must be

$$
F_{\text{net}} = \frac{m v^2}{r}.
$$

"Centripetal" means "center-seeking." It names the *direction* of the required net force. It is not a new kind of force with its own arrow.

**Scaling:**

| Change | Effect on $a_c$ | Effect on required $F$ |
| --- | --- | --- |
| Double $v$ (same $r$, $m$) | $\times 4$ | $\times 4$ |
| Double $r$ (same $v$, $m$) | $\times \tfrac12$ | $\times \tfrac12$ |
| Double $m$ (same $v$, $r$) | no change | $\times 2$ |

**Dimension check:** $\dfrac{(\text{m/s})^2}{\text{m}} = \text{m/s}^2$, which is the unit of acceleration.

---

#### Run It: the Shrinking Interval

This script computes the *average* acceleration over shorter and shorter intervals, the same shrinking-interval idea as in ch00.it04. For a ball at angle $\theta$ on the circle, the arrow tangent to the circle has components $(-\sin\theta,\ \cos\theta)$ times $v$. This follows from the side-ratio definitions, so take it as given here.

```python
import math

r, v = 0.80, 4.0            # metres, metres per second
w = v / r                   # angle gained per second (radians/s): arc / radius, per second

def velocity(t):
    angle = w * t           # radians swept since t = 0
    return (-v * math.sin(angle), v * math.cos(angle))

v1 = velocity(0.0)
for dt in [0.5, 0.1, 0.01, 0.001]:
    v2 = velocity(dt)
    dvx, dvy = v2[0] - v1[0], v2[1] - v1[1]
    avg_a = math.hypot(dvx, dvy) / dt
    print(f"dt = {dt:<6} |avg a| = {avg_a:.3f} m/s^2   dv = ({dvx:+.5f}, {dvy:+.5f})")
print("v^2 / r =", v**2 / r)
```

> [!question] Predict the Output  
> At $t=0$ the ball is at the far right of the circle moving straight up, so the center lies in the $-x$ direction. What number should `|avg a|` approach as `dt` shrinks, and what should `dv` look like?
>
> > [!check]- Answer & Why  
> > It should approach $v^2/r = 16/0.80 = 20\ \text{m/s}^2$, and `dv` should point almost purely in $-x$. Expected output:
> >
> > 
> >
> > ```
> > dt = 0.5    |avg a| = 15.184 m/s^2   dv = (-2.39389, -7.20457)
> > dt = 0.1    |avg a| = 19.792 m/s^2   dv = (-1.91770, -0.48967)
> > dt = 0.01   |avg a| = 19.998 m/s^2   dv = (-0.19992, -0.00500)
> > dt = 0.001  |avg a| = 20.000 m/s^2   dv = (-0.02000, -0.00005)
> > v^2 / r = 20.0
> > ```
> >
> > Long intervals underestimate the acceleration because the velocity arrow swings around a large angle, so the straight chord $\Delta v$ is shorter than the true arc. The $y$-part of `dv` fades toward zero as the interval shrinks, so $\Delta v$ points exactly toward the center in the limit.

---

#### Worked Example (complete)

**Problem.** A 0.20 kg ball moves at constant 4.0 m/s on a 0.80 m string on a smooth horizontal surface. Find its acceleration and the string tension.

| Step | Work | Reason |
| --- | --- | --- |
| 1. FBD | Horizontal: only $T$, toward the hand. Vertical: gravity down, surface up, which cancel | The string is the only thing pushing or pulling sideways |
| 2. Direction of $\vec a$ | Toward the center | Second law: $\vec a$ is parallel to $\vec F_{\text{net}}=\vec T$ |
| 3. Size of $a$ | $a = v^2/r = (4.0)^2/0.80 = 16/0.80 = 20\ \text{m/s}^2$ | Centripetal rule |
| 4. Force | $T = ma = 0.20 \times 20 = 4.0\ \text{N}$ | Second law |
| 5. Sanity check | Weight is $0.20\times 9.8 \approx 2.0$ N, so the string pulls about twice the ball's weight | A hefty tug, which matches what a hand feels |
| 6. Third law | The ball pulls the hand outward with 4.0 N | Equal and opposite, on a different object |

---

#### Faded Example 1

**Problem.** Same ball and string, but now moving at **8.0 m/s**. Find $T$. Steps 1 and 2 are done: the FBD is the same, and $a$ points to the center.

> [!question] Complete Steps 3–5  
> 3. Compute $a = v^2/r$.  
> 4. Compute $T = ma$.  
> 5. Compare with the 4.0 N answer. Does the scaling table predict your result?
>
> > [!check]- Answer & Why  
> > 3. $a = 64/0.80 = 80\ \text{m/s}^2$.  
> > 4. $T = 0.20 \times 80 = 16\ \text{N}$.  
> > 5. Doubling $v$ gave $4\times$ the force ($4.0 \to 16$ N). That matches the table, because $v$ enters squared.

#### Faded Example 2 (mostly yours)

**Problem.** A string can safely pull with at most 25 N. A 0.50 kg ball moves on it in a circle of radius 1.0 m. What is the greatest speed that keeps the string intact?

> [!question] Solve It  
> Set up the FBD, state the equation, rearrange for $v$, and compute.
>
> > [!check]- Answer & Why  
> > The only horizontal force is $T$, and it supplies the whole inward net force: $T = mv^2/r$. Rearranging gives $v^2 = Tr/m = (25)(1.0)/0.50 = 50$, so $v = \sqrt{50} \approx 7.1\ \text{m/s}$. Past this speed the required inward force exceeds 25 N, the string cannot supply it, and it snaps.

---

### First-Principles Mechanism & Misconceptions

**The causal chain:**

```mermaid
flowchart LR
  A["Identify every force ON the object (FBD)"] --> B["Add them as vectors: net force"]
  B --> C["Second law: a = F_net / m, same direction as F_net"]
  C --> D["a is the rate of change of the velocity vector"]
  D --> E["Velocity turns toward the net force"]
  E --> F["Constant-speed circle: F_net points to the center, size m v^2 / r"]
```

#### Misconception 1: "Motion needs a force in the direction of motion"

> [!question] Predict  
> A puck slides on frictionless ice at constant velocity. Is there a forward force on it? And in the circling ball, does any force point along the ball's motion?
>
> > [!check]- Answer & Why  
> > No forward force is needed for the puck: its net force is zero, and it simply keeps moving. For the circling ball, the string's force points at the center, perpendicular to the motion, and none points forward. The prediction "force along the motion" fails both times.

**Refute.** If motion needed a forward force, the puck would stop the moment you removed pushes. On ice it does not. If force along the motion were needed, the whirled ball could not move in a circle, because its only horizontal force is sideways to its path. Two more checks: a ball thrown upward has $v=0$ at the top yet still feels gravity ($F \ne 0$). And a car speeding up on a straight road has force and acceleration *along* its motion.

**Repair.** A force changes **velocity**, not "keeps motion going." Everyday objects stop because friction is a force that opposes their motion. Ask "which way is the velocity *changing*?" and that is the direction of the net force.

#### Misconception 2: "An outward centrifugal force acts on the ball"

> [!question] Predict  
> Watching from the ground, list every horizontal force on the whirled ball. Is there an outward one?
>
> > [!check]- Answer & Why  
> > Only one: the string's inward pull. Nothing in the surroundings pushes the ball outward, so no outward arrow belongs in the FBD.

**Refute.** Suppose an outward force really balanced the string's pull. Then the net force would be zero and the ball would move in a straight line, not a circle. Suppose instead an outward force existed *alongside* the tension. When the string breaks, only the inward force disappears, and the ball would shoot radially outward. In reality it leaves along the tangent, as in the entry prediction.

**Repair.** The outward tug your hand feels is the **third-law partner**, the ball pulling on your hand. It acts on your hand, not on the ball. The "flung outward" feeling is the ball's tendency to keep going straight while the string keeps turning it.

**Boundary conditions.**

- The rules above hold in an inertial frame, such as the ground. In a frame that spins with the ball, people write a "centrifugal" term as bookkeeping. That is outside this unit and is not a force on the ball in the ground frame.
- The model needs speeds far below light and a constant radius at constant speed. If the speed changes, there is also acceleration along the path (see the table below).

---

### Contrasting Cases

|  | **Case A:** Ball on string, smooth table | **Case B:** Car on a flat curve | **Case C:** Electron circling in a field | **Non-example 1:** Puck sliding straight | **Non-example 2:** Car speeding up, straight road |
| --- | --- | --- | --- | --- | --- |
| Force supplying the center-directed net force | Tension from the string | Friction from the road on the tires | A field's force on a charge (details come in later units) | None needed | None toward a center |
| $F_{\text{net}}$ | $mv^2/r$ inward | $mv^2/r$ inward | $mv^2/r$ inward | $0$ | Forward along motion |
| $a$ | $v^2/r$ inward | $v^2/r$ inward | $v^2/r$ inward | $0$ | Along the velocity |
| Direction vs. velocity | Perpendicular | Perpendicular | Perpendicular | n/a | Parallel |
| What changes about velocity | Direction only | Direction only | Direction only | Nothing | Speed only |

**What varies and what stays fixed:** the *source* of the force differs (string, friction, a field), but whenever motion is a constant-speed circle the net force always points to the center with size $mv^2/r$. The rule does not care what supplies the force. The non-examples show the rule's limits: no circle gives no centripetal acceleration, and speeding up in a straight line is acceleration of another kind.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Without notes, explain in 4–6 sentences why a ball moving on a circle at **constant speed** must be accelerating, which way the acceleration points, and where the formula $v^2/r$ comes from.
>
> > [!check]- Answer & Why  
> > Acceleration is the rate of change of the velocity *vector*, and the ball's direction keeps changing even though its speed does not. Over a short time $\Delta t$ the ball sweeps an angle $\varphi=\Delta s/r=v\Delta t/r$, and the velocity arrow turns by the same angle. The position triangle and velocity triangle are similar, so $\Delta v/v=\Delta s/r$. This gives $\Delta v/\Delta t = v^2/r$. As $\Delta t$ shrinks, $\Delta v$ becomes perpendicular to the velocity and points toward the center.

> [!question] 2. Discrimination  
> For each, say whether the net force is zero, along the motion, or toward a center: (a) a puck on frictionless ice at constant velocity; (b) a ball whirled at constant speed; (c) a car speeding up on a straight road; (d) a ball at the very top of its flight after being thrown straight up (momentarily at rest).
>
> > [!check]- Answer & Why  
> > (a) **Zero**: no change in velocity. (b) **Toward the center**: direction changes, speed does not. (c) **Along the motion**: only the speed changes. (d) **Not zero, and downward**: gravity still acts even though $v=0$ for an instant. Velocity being zero does not mean the net force is zero. The net force decides the *change* in velocity.

> [!question] 3. Novel Transfer  
> (a) A 1200 kg car rounds a flat curve of radius 50 m at 15 m/s. What inward force must the road supply, and what supplies it? (b) An electron (mass $9.11\times10^{-31}$ kg) moves at $2.0\times10^{6}$ m/s on a circle of radius 0.010 m. What inward force must act on it?
>
> > [!check]- Answer & Why  
> > (a) $a=v^2/r=225/50=4.5\ \text{m/s}^2$, so $F=ma=1200\times4.5=5400\ \text{N}$, provided by friction between the road and the tires. (b) $a=(2.0\times10^6)^2/0.010=4.0\times10^{14}\ \text{m/s}^2$, and $F=ma=(9.11\times10^{-31})(4.0\times10^{14})\approx3.6\times10^{-16}\ \text{N}$, directed toward the center of the circle. The method is identical for both: FBD, then $a=v^2/r$, then $F=ma$. Later units will identify which force a field supplies, and this number is what it must equal.

> [!question] 4. Spiral Link (vectors + rates of change)  
> The ball from the worked example (center in the $-x$ direction) has velocity $\vec v_1=(0,\ 4.000)$ m/s at $t=0$ and $\vec v_2=(-0.200,\ 3.995)$ m/s at $t=0.010$ s. Compute $\Delta\vec v$ and the average acceleration vector. Which way does it point, and how does its size compare with $v^2/r=20$?
>
> > [!check]- Answer & Why  
> > $\Delta\vec v=\vec v_2-\vec v_1=(-0.200,\ -0.005)$ m/s. Dividing by 0.010 s gives $(-20,\ -0.5)\ \text{m/s}^2$. Its size is $\sqrt{400+0.25}\approx20.0\ \text{m/s}^2$, matching $v^2/r$, and it points almost exactly in $-x$, toward the center. The small $-y$ part is left over because this is an *average* over an interval, and it shrinks as the interval shrinks.

---

### Retention Anchors

**Primitives**

- **Force:** a push or pull, a vector, in newtons ($1\ \text{N}=1\ \text{kg·m/s}^2$).
- **Free-body diagram:** one object, with arrows for every force *on* it only.
- **Second law:** $\vec F_{\text{net}}=m\vec a$, with $\vec a$ parallel to $\vec F_{\text{net}}$.
- **Third law:** equal and opposite forces, acting on *different* objects.
- **Centripetal acceleration:** $a_c=v^2/r$, directed to the center.

**Causal edges**

- Net force → acceleration → change of the *velocity vector*, which can be direction only.
- Constant-speed circle → the net force is perpendicular to the velocity, with size $mv^2/r$.
- Doubling $v$ gives $4\times$ the force. Doubling $r$ gives $\tfrac12$.
- No inward force (string cut) → no acceleration → straight-line motion along the tangent.

**Refuted misconceptions**

- ~~Motion needs a force along the motion.~~ Force changes velocity. Zero net force means constant velocity, and a force perpendicular to the motion only turns it.
- ~~An outward centrifugal force acts on the ball.~~ In the ground frame only the inward tension acts. The felt outward tug is the ball's third-law pull on your hand.

**Boundaries:** inertial frames, speeds far below light, forces added only for the chosen object.

**Next:** ch00.it06 builds the tools for measuring how much of one vector lies along another and for describing the turning effect of a force.
