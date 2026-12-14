## Work, Path Sums & Energy Conservation

### Advance Organizer

You can already use $F = ma$ to find acceleration instant by instant. This unit adds a second tool: compare the **start** and the **end** of a motion, often without tracking the time in between. Later electricity and circuit chapters reuse this energy bookkeeping.

The learning path is:

**dot product + sum of slivers → work → kinetic energy → potential energy → energy conservation**

Each step depends on the one before it.

#### What you need first

- **Force and acceleration:** the net force (all forces added as vectors) on an object of mass $m$ obeys $\vec F_{net} = m\vec a$.
- **Dot product:** it measures the aligned amount, $\vec F\cdot\vec d = F\,d\cos\theta = F_x d_x + F_y d_y$, where $\theta$ is the angle between the two arrows.
- **Antiderivative:** a definite integral adds up many slivers, for example $\int_a^b x\,dx = \tfrac12 b^2 - \tfrac12 a^2$.

Some words used below:

| Term | Plain meaning |
| --- | --- |
| Displacement $\Delta\vec l$ | A small arrow from where the object was to where it is now |
| Weight $mg$ | Earth's downward pull, with $g \approx 9.8\ \text{m/s}^2$ near the surface |
| Normal force | A surface's push, at right angles to the surface |
| Friction (sliding) | A surface's drag along the surface, against the sliding |
| Joule (J) | $1\ \text{J} = 1\ \text{N}\cdot\text{m}$ |

> [!question] Readiness Check  
> A 10 N force makes a $60^\circ$ angle with a 3 m displacement. What is $\vec F\cdot\vec d$? What is it if the angle is $90^\circ$?

> [!check]- Answer & Why  
> $10\times 3\times\cos 60^\circ = 15$. At $90^\circ$ it is $0$, because none of the force is aligned with the displacement. If this felt shaky, review the dot product (ch00.it06) before going on.

> [!question] Entry Prediction  
> You slowly carry a 5 kg box from the floor to a shelf that is 1.5 m higher and 2 m to the side.
>
> - **Route A:** straight up 1.5 m, then 2 m sideways (3.5 m of travel).
> - **Route B:** straight along the diagonal (2.5 m of travel).
>
> On which route do you do more *work* on the box? Commit to an answer and a reason.

> [!check]- Answer & Why  
> Neither. Both take 73.5 J. Only the part of your force that lines up with each bit of motion counts, and your force on a slowly carried box points upward. So only the rise matters. The next section shows this step by step.

---

### Intuition to Formalism

#### Step 1: Concrete. The box and the shelf

**Figure 1: two routes to one shelf (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 270" width="100%" style="max-width:440px" fill="none" stroke="currentColor" font-family="sans-serif" font-size="13">  
<title>Two routes from floor to shelf (svg_diagram)</title>  
<line x1="20" y1="232" x2="380" y2="232" stroke-width="2" />  
<line x1="245" y1="82" x2="350" y2="82" stroke-width="4" />  
<path d="M60 220 L60 70 L260 70" stroke-width="2" />  
<path d="M60 220 L260 70" stroke-width="2" stroke-dasharray="7 5" />  
<rect x="48" y="208" width="24" height="24" />  
<circle cx="260" cy="70" r="5" fill="currentColor" />  
<path d="M330 120 L330 170 M323 160 L330 170 L337 160" stroke-width="2" />  
<g fill="currentColor" stroke="none">  
<text x="68" y="140">A: up 1.5 m</text>  
<text x="120" y="60">A: across 2 m</text>  
<text x="168" y="162">B: diagonal 2.5 m</text>  
<text x="270" y="62">shelf</text>  
<text x="290" y="190">weight 49 N</text>  
<text x="40" y="255">start (floor)</text>  
</g>  
</svg>

The box's weight is $5\times 9.8 = 49$ N. Moving it slowly and steadily means its acceleration is essentially zero. So the net force is zero, and your hands push **up** with 49 N. (We ignore the tiny pushes that start and stop it.)

Multiply each displacement by the part of your force that lies along it:

| Route | Piece | Angle between your force and motion | Your work |
| --- | --- | --- | --- |
| A | up 1.5 m | $0^\circ$ | $49\times1.5\times1 = 73.5$ J |
| A | across 2 m | $90^\circ$ | $49\times2\times0 = 0$ J |
| B | diagonal 2.5 m | $\cos\theta = 1.5/2.5 = 0.6$ | $49\times2.5\times0.6 = 73.5$ J |

**Work** is this "force along the motion, times distance moved" quantity. It is a plain number with a sign, not an arrow:

- **Positive:** the force has a part along the motion.
- **Negative:** the force has a part against the motion. Gravity does $-73.5$ J here.
- **Zero:** the force is at right angles to the motion, or nothing moves.

#### Step 2: Abstract. Work as a sum along a path

A path may curve and the force may change. Cut the path into slivers so short that each is nearly straight, with a nearly constant force. Take a dot product on each and add them:

$$
W = \lim\sum \vec F\cdot\Delta\vec l = \int_{\text{path}} \vec F\cdot d\vec l
$$

This is the "accumulation as a sum of slivers" idea from ch00.it08. Here the slivers are pieces of a route.

**Worked example with a changing force.** A force along $x$ is $F_x = (6\ \text{N/m})\,x$, and the object moves from $x=0$ to $x=2$ m. Use four slivers of 0.5 m, each with the force at its middle:

| Sliver middle (m) | 0.25 | 0.75 | 1.25 | 1.75 |
| --- | --- | --- | --- | --- |
| Force (N) | 1.5 | 4.5 | 7.5 | 10.5 |
| Work (J) | 0.75 | 2.25 | 3.75 | 5.25 |

The total is 12 J. The integral agrees: $\int_0^2 6x\,dx = 3x^2\Big|_0^2 = 12$ J. On a graph of $F_x$ against $x$, this is the signed area under the line.

> [!question] Checkpoint 1 (faded example)  
> A sled moves 10 m across flat ground. A rope pulls with 40 N at $60^\circ$ above horizontal.
>
> 1. Rope: $W = F\,d\cos\theta =$ ____
> 2. Normal force: $W =$ ____, because ____
> 3. In your own words, why is work not simply "force times distance"?

> [!check]- Answer & Why
>
> 1. $40\times10\times0.5 = 200$ J.
> 2. $0$ J, because it is at right angles to the motion.
> 3. Only the part of the force along the displacement counts. If you wrote 400 J, redo the Step 1 table.

#### Step 3: Kinetic energy, or what net work changes

**Concrete.** A 2 kg cart starts at rest on a frictionless floor (no drag). A 4 N net force pushes it, so $a = 2\ \text{m/s}^2$. Then $v = 2t$. The average speed from rest is half the final speed, so $x = t^2$.

| $t$ (s) | $v$ (m/s) | $x$ (m) | Net work $4x$ (J) | $\tfrac12 mv^2$ (J) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 2 | 1 | 4 | 4 |
| 2 | 4 | 4 | 16 | 16 |
| 3 | 6 | 9 | 36 | 36 |

The last two columns match in every row.

**Why it happens.** Over a short time $\Delta t$, the cart moves $\Delta x \approx v\,\Delta t$, so

$$
F\,\Delta x \approx \left(m\frac{\Delta v}{\Delta t}\right)(v\,\Delta t) = mv\,\Delta v
$$

Adding the slivers gives an integral over speed:

$$
W_{net} = \int_{v_i}^{v_f} mv\,dv = \tfrac12 mv_f^2 - \tfrac12 mv_i^2
$$

In two dimensions, do this once for the $x$ parts and once for the $y$ parts, then add. Pythagoras gives $v_x^2+v_y^2 = v^2$.

We name $K = \tfrac12 mv^2$ the **kinetic energy**, the energy of motion. The result is the **work-energy theorem**:

$$
W_{net} = K_f - K_i = \Delta K
$$

$W_{net}$ means the work of **all** forces added together. In the box example, $+73.5 - 73.5 = 0$, which matches a box whose speed does not change.

> [!question] Checkpoint 2 (faded example)  
> The 2 kg cart moving at 6 m/s is braked by a 9 N force against its motion. How far does it go before stopping?
>
> 1. $K_i =$ ____ and $K_f =$ ____
> 2. Work by the brake over distance $d$: ____
> 3. Set work equal to $\Delta K$: $d =$ ____

> [!check]- Answer & Why
>
> 1. $K_i = 36$ J and $K_f = 0$.
> 2. $-9d$. It is negative because the force opposes the motion.
> 3. $-9d = 0 - 36$, so $d = 4$ m. You never needed the stopping time.

#### Step 4: Potential energy and conservation

**Why gravity is special.** Gravity is $(F_x, F_y) = (0, -mg)$. On every sliver of any route:

$$
\vec F\cdot\Delta\vec l = -mg\,\Delta y
$$

All the small height changes add to the total height change. So $W_g = -mg\,(y_f - y_i)$, **whatever the route**.

**Friction is different.** Slide a box across a floor from P to Q with a constant 10 N friction force. Friction points against every step, so its work is $-10 \times$ (total path length).

| Route from P to Q | Length | Friction's work |
| --- | --- | --- |
| Straight | 5 m | $-50$ J |
| L-shaped (3 m, then 4 m) | 7 m | $-70$ J |

**The abstract rule.** A force is **conservative** if its work between any two points is the same for every route. Equivalently, its total work around every **closed loop** (a route ending where it began) is zero.

Only for such a force can we give each position one number $U$, the **potential energy**:

$$
\Delta U = U_f - U_i = -W_{cons}
$$

Here $W_{cons}$ is the work done by the conservative force. For gravity near Earth, $U = mgy$, where you choose which height is $y=0$. Only *changes* in $U$ affect the physics.

**Energy conservation.** Split the net work into $W_{cons} + W_{other}$. Then $-\Delta U + W_{other} = \Delta K$, so

$$
K_i + U_i + W_{other} = K_f + U_f
$$

If $W_{other} = 0$, then $K+U$ stays constant.

**Worked example.** A 4 kg box starts at rest and slides down a **frictionless** ramp that is 5 m long and drops 2.5 m.

1. Choose $y=0$ at the bottom, so $U_f = 0$.
2. The box starts at rest, so $K_i = 0$.
3. The normal force is at right angles to the motion, so $W_{other}=0$.
4. $U_i = 4\times9.8\times2.5 = 98$ J, so $K_f = 98$ J.
5. $\tfrac12(4)v^2 = 98$ gives $v = 7$ m/s.

> [!question] Checkpoint 3 (faded example)  
> Use the same ramp, now with 9.8 N of friction.
>
> 1. $W_{other} =$ ____
> 2. $K_f =$ ____
> 3. $v =$ ____
> 4. Why does friction go in $W_{other}$ and not in $U$?

> [!check]- Answer & Why
>
> 1. $-9.8\times5 = -49$ J.
> 2. $0 + 98 - 49 = 49$ J.
> 3. $v=\sqrt{2\times49/4}\approx 4.95$ m/s.
> 4. Friction's work depends on the path length, so no single number per position can record it.

---

### First-Principles Mechanism & Misconceptions

#### The causal chain

Forces along the motion change speed. Work adds up that effect along the route. If a force's total depends only on the two endpoints, we can record it in advance as a difference in $U$.

```mermaid
flowchart TD
    A["A force acts on a moving object"] --> B{"Is its value fixed by position alone?"}
    B -- "No, as with sliding friction" --> N["No potential energy: count it in W_other"]
    B -- "Yes" --> C{"Same work on EVERY route between any two points?"}
    C -- "No: some closed loop gives nonzero work" --> N
    C -- "Yes: shown for all routes" --> Y["Conservative: define U with change in U = minus work"]
```

One loop with nonzero work is enough to **disprove** "conservative". One loop with zero work does **not** prove it, because another loop might fail.

#### Misconception 1: "Work is force times distance, whatever the direction"

> [!question] Predict  
> You hold the 5 kg box at a constant height and walk 2 m at constant velocity. How much work do your hands do on it?

> [!check]- Answer & Why  
> **Refute:** $49\times2 = 98$ J is wrong. If 98 J of net work went into the box, it would have to speed up or store the energy, and it does neither. Its height and speed are unchanged.
>
> **Repair:** use $\vec F\cdot\Delta\vec l$. The force is up and the motion is sideways, so $W=0$. Your muscles do use chemical energy to hold the load, but that is not mechanical work done on the box.

#### Misconception 2: "Potential energy belongs to the object alone"

> [!question] Predict  
> You lift the same 5 kg box by 1.5 m on the Moon, where $g\approx1.6\ \text{m/s}^2$. Is the gain in potential energy still 73.5 J?

> [!check]- Answer & Why  
> **Refute:** no. It is $5\times1.6\times1.5 = 12$ J. The box, its mass and the height change are the same. Its partner in the interaction changed.
>
> **Repair:** gravitational potential energy belongs to the **box-planet system** (the interacting pair) and depends on their arrangement. "The box's potential energy" is a convenient shorthand when the planet barely moves.

#### Where this model applies and where it needs care

| Statement | Condition or limit |
| --- | --- |
| $U = mgy$ | Near a planet's surface, where $g$ is effectively constant |
| $W_{net} = \Delta K$ | Objects treated as a single point; spinning or squashing needs more care |
| $K+U$ is constant | Only when $W_{other} = 0$ |
| Friction has no $U$ | Total energy is not destroyed: it goes largely into warming the surfaces |

---

### Contrasting Cases

| Situation | Work by the named force | Why |
| --- | --- | --- |
| Lifting the box straight up (your force) | Positive | Force along the motion |
| Lowering it slowly (your force) | Negative | Force against the motion |
| Ball on a string, horizontal circle (string tension, the string's pull) | Zero | Tension points to the centre, at right angles to the velocity, so it turns the ball without changing its speed |
| **Non-example:** 10 N push on a 0.5 m wrench that does not budge | Zero | The torque is $5\ \text{N}\cdot\text{m}$ (a cross product), but nothing is displaced |

The wrench shows that matching units do not mean matching quantities.

#### Runnable experiment: add the slivers yourself

This script cuts each straight leg of a route into 1000 slivers and adds $F_x\Delta x + F_y\Delta y$.

```python
from math import hypot

def work(force, corners, n=1000):
    total = 0.0
    for (x0, y0), (x1, y1) in zip(corners, corners[1:]):  # each leg
        dx, dy = (x1 - x0) / n, (y1 - y0) / n             # one sliver
        for i in range(n):
            Fx, Fy = force(dx, dy)
            total += Fx*dx + Fy*dy
    return total

def gravity(dx, dy):
    return 0.0, -49.0

def friction(dx, dy):          # 10 N against the direction of motion
    step = hypot(dx, dy)       # length of the sliver
    return -10.0*dx/step, -10.0*dy/step

# Route C overshoots the shelf height, then comes back down
C = [(0, 0), (0, 2.5), (2, 2.5), (2, 1.5)]
print(round(work(gravity, C), 2))
print(round(work(friction, [(0, 0), (3, 0), (3, 4)]), 2))
```

> [!question] Predict before running  
> What two numbers print?

> [!check]- Answer & Why  
> `-73.5` and `-70.0`. Gravity cares only about the net rise of 1.5 m, so the overshoot cancels. Friction opposes both legs, so its losses accumulate over all 7 m and nothing cancels.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Explain why gravity's work depends only on the change in height, and why the same argument fails for friction.

> [!check]- Answer & Why  
> Gravity is the same downward vector on every sliver, so each contributes $-mg\,\Delta y$, and the $\Delta y$ values add to the net height change. Friction turns to oppose each step, so each contributes a negative amount set by the sliver's length. Those amounts add to the path length, which depends on the route.

> [!question] 2. Discrimination  
> A force has $F_x = (2\ \text{N/m})\,y$ and $F_y = 0$. Its value depends only on position. Take it around the rectangle $(0,0)\to(3,0)\to(3,2)\to(0,2)\to(0,0)$, in metres. Is it conservative?

> [!check]- Answer & Why  
> No. The bottom side gives 0 because $y=0$. Both vertical sides give 0 because the force is at right angles to them. On the top, $F_x = 4$ N and $\Delta x = -3$ m, giving $-12$ J. The loop total is $-12$ J, not zero. Depending only on position is therefore **not enough** to guarantee a potential energy.

> [!question] 3. Novel transfer  
> An elastic launcher pushes a 0.020 kg puck along a frictionless line with $F_x = -(200\ \text{N/m})\,x$. The puck is released from rest at $x = -0.10$ m. Define a potential energy with $U=0$ at $x=0$, then find the speed at $x=0$.

> [!check]- Answer & Why  
> $U(x) - U(0) = -\int_0^x (-200s)\,ds = 100x^2$, in joules with $x$ in metres. A potential energy exists because on a line, a force fixed by position alone has work given by an antiderivative evaluated at the two ends. At release, $U = 100(0.10)^2 = 1$ J. So $\tfrac12(0.020)v^2 = 1$, giving $v = 10$ m/s. The force changes with position, so constant acceleration formulas would not apply.

> [!question] 4. Spiral link  
> A ball on a frictionless table is whirled in a circle by a string at steady speed. Using centripetal acceleration (ch00.it05) and the dot product (ch00.it06), explain why a nonzero net force leaves $K$ unchanged.

> [!check]- Answer & Why  
> The net force is the tension, pointing toward the centre with size $mv^2/r$. Each sliver of motion is along the circle, at right angles to that force, so $\vec F\cdot\Delta\vec l = 0$. Zero net work means $\Delta K = 0$. The force changes the velocity's direction, not its size.

**Ready to advance?** You should be able to explain all four answers and set up a new case yourself. For a miss on 1 or 2, revisit Step 4. For 3, revisit Steps 2 and 4. For 4, revisit Steps 1 and 3.

---

### Retention Anchors

**Primitives**

- Work: $W = \int \vec F\cdot d\vec l$
- Kinetic energy: $K = \tfrac12 mv^2$
- Potential energy: $\Delta U = -W_{cons}$
- Energy balance: $K_i + U_i + W_{other} = K_f + U_f$

**Causal edges**

- Force along the motion → positive work → speed rises (if it is the net force).
- Same work on every route → conservative → $U$ can be defined.
- Work depends on the route → no $U$ for that force.

**Refuted misconceptions**

- ~~Work is force times distance in any direction.~~ Only the aligned part counts.
- ~~Potential energy belongs to one object.~~ It belongs to the interacting system.

**Next:** ch00.it13 studies back-and-forth motion, where a force like the launcher's keeps pulling an object toward a middle point and energy shifts between $U$ and $K$.
