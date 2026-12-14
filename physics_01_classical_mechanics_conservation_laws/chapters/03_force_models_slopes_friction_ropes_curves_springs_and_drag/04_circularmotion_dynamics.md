## Circular-Motion Dynamics

### Advance Organizer

**Goal.** For a flat bend, a hilltop or a vertical loop, you will build the force equation from a diagram, solve it, and find when the circle can no longer be maintained.

**What you already have**

- **Circular motion:** an object moving at speed $v$ on a circle of radius $r$ has an acceleration of size $v^2/r$ toward the centre, because its velocity keeps changing direction.
- **Normal force:** $N$ is a surface's push, perpendicular to the surface. You solve for it from $\Sigma F = ma$, and it need not equal $mg$.
- **Friction:** static friction takes whatever value is needed, up to a limit of $\mu_s N$.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Radial | Along the line through the circle's centre |
| Tangential | Along the direction of travel, touching the circle |
| Centripetal | "Centre-seeking": it describes a **direction** |
| Centrifugal | "Centre-fleeing": pointing outward |
| Crest | The rounded top of a hill |

**When to use this procedure:** the object is following a curved path, and you want a force, or the speed at which something slips, goes slack or lifts off.

Throughout, $g = 9.8\ \text{m/s}^2$, air resistance is neglected, and each object is treated as a point particle.

> [!question] Entry Prediction  
> Commit to an answer for each before opening the key.
>
> 1. A car turns left, and you feel pressed against the right-hand door. What object is pushing you outward?
> 2. The door flies open and your seat is perfectly slippery. Seen from the ground, what path do you start to follow?
> 3. A car drives over a crest. Is the road's push on it greater than, equal to, or less than $mg$?

> [!check]- Answer & Why
>
> 1. **Nothing pushes you outward.** Your body tends to keep going straight while the car turns left. The door moves into your path and pushes you **left**, toward the centre.
> 2. **A straight line**, along the direction you were moving at that instant. With no sideways force, your velocity does not turn.
> 3. **Less than $mg$.** At the crest the centre of the circle is below the car, so the acceleration points down. The downward force must therefore beat the upward one. Writing $N = mg$ would mean zero net force and a car moving in a straight line.

---

### Conceptual Why + Worked Example

#### Start with one concrete case

A $0.20$ kg puck slides on a frictionless table, tied by a string to a nail. It circles at $2.0$ m/s with radius $0.50$ m.

Its acceleration is $v^2/r = (2.0)^2/0.50 = 8.0\ \text{m/s}^2$ toward the nail. So the net force toward the nail must be

$$
ma = 0.20 \times 8.0 = 1.6\ \text{N}
$$

Now ask **who** supplies it. Gravity and the table's push are vertical and cancel. The only horizontal agent is the string. Therefore the tension is $T = 1.6$ N.

That gives the central idea:

$$
\underbrace{\Sigma F_{\text{inward}}}_{\text{real forces, each with an agent}} = \underbrace{\frac{mv^2}{r}}_{\text{mass × required acceleration}}
$$

The right-hand side is **not a force**. It is the value the real forces must add up to if the object is to stay on this circle. The units agree: $\text{kg}\cdot(\text{m/s})^2/\text{m} = \text{kg}\cdot\text{m/s}^2 = \text{N}$.

> [!warning] Misconception: "Centripetal force is an extra arrow"  
> Suppose you draw the tension **and** a separate "centripetal force" $mv^2/r$. Then $T + mv^2/r = mv^2/r$, which gives $T = 0$: a limp string holding a circling puck. That is absurd. "Centripetal" names the direction of the net force. Tension, friction, gravity or $N$ does the actual pulling or pushing.

> [!warning] Misconception: "A centrifugal force throws riders outward"  
> Every real force has an agent. From the ground, no object pushes a rider outward. Inertia carries the rider straight on, and the wall, door or seat gets in the way and pushes **inward**.

#### The procedure

```mermaid
flowchart TD
    A["Freeze one instant and mark the circle's centre"] --> B["Draw real forces, each with a named agent"]
    B --> C["Radial axis: positive toward the centre"]
    C --> D["Sum of inward components = m v² / r"]
    D --> E["Add a perpendicular equation if needed"]
    E --> F{"Is N or T negative, or friction above its limit?"}
    F -- "No" --> G["The circle is possible"]
    F -- "Yes" --> H["The circle fails: lift-off, slack string or skid"]
```

| Step | Why it works |
| --- | --- |
| Freeze one instant | The inward direction changes as the object moves |
| Real forces only | $\Sigma F$ counts interactions, and $ma$ is their result |
| Radial axis toward centre | The turning acceleration lies wholly on this line. On slopes you aligned an axis with the acceleration for the same reason |
| Set inward sum to $mv^2/r$ | This is $\Sigma F = ma$ on the radial axis |
| Perpendicular equation | Supplies another unknown, often $N$ |
| Test the limits | Algebra can demand a force that the real contact cannot give |

A force toward the centre enters with a $+$ sign, a force away from it with a $-$ sign, and a force at right angles to the radius does not appear.

#### The lose-contact condition

A surface can **push but not pull**, so $N \ge 0$. A string can **pull but not push**, so $T \ge 0$. The borderline between keeping and losing contact is therefore $N = 0$, and the borderline for a string going slack is $T = 0$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 545" font-family="sans-serif" font-size="14">  
<title>Circular-motion force diagrams (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="545" fill="`#ffffff`" />  
<line x1="320" y1="10" x2="320" y2="535" stroke="`#cccccc`" />  
<line x1="10" y1="268" x2="630" y2="268" stroke="`#cccccc`" />  
<g fill="`#222222`" text-anchor="middle" font-weight="bold">  
<text x="160" y="22">A. Flat bend (from above)</text>  
<text x="480" y="22">B. Crest (side view)</text>  
<text x="160" y="292">C. Top of loop</text>  
<text x="480" y="292">D. Bottom of loop</text>  
</g>  
<path d="M 173.6 249.6 A 130 130 0 0 0 173.6 50.4" fill="none" stroke="`#777777`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="90" cy="150" r="4" fill="`#222222`" />  
<circle cx="220" cy="150" r="10" fill="`#555555`" />  
<line x1="208" y1="150" x2="130" y2="150" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="220" y1="138" x2="220" y2="70" stroke="`#1f618d`" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#ahV)" />  
<text x="62" y="172" fill="`#222222`">centre</text>  
<text x="140" y="172" fill="`#b03a2e`">friction</text>  
<text x="228" y="82" fill="`#1f618d`">v (not a force)</text>  
<path d="M 393.4 180 A 100 100 0 0 1 566.6 180" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="480" cy="120" r="10" fill="`#555555`" />  
<line x1="480" y1="110" x2="480" y2="68" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="480" y1="130" x2="480" y2="200" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="480" cy="230" r="4" fill="`#222222`" />  
<text x="490" y="82" fill="`#b03a2e`">N</text>  
<text x="490" y="198" fill="`#b03a2e`">mg</text>  
<text x="492" y="234" fill="`#222222`">centre</text>  
<text x="480" y="258" fill="`#222222`" text-anchor="middle">inward is down: mg − N = mv²/r</text>  
<circle cx="160" cy="400" r="80" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="160" cy="330" r="9" fill="`#555555`" />  
<line x1="153" y1="339" x2="153" y2="368" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="167" y1="339" x2="167" y2="386" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="160" cy="400" r="4" fill="`#222222`" />  
<text x="134" y="364" fill="`#b03a2e`">N</text>  
<text x="176" y="378" fill="`#b03a2e`">mg</text>  
<text x="170" y="414" fill="`#222222`">centre</text>  
<text x="160" y="532" fill="`#222222`" text-anchor="middle">inward is down: N + mg = mv²/r</text>  
<circle cx="480" cy="400" r="80" fill="none" stroke="`#777777`" stroke-width="3" />  
<circle cx="480" cy="470" r="9" fill="`#555555`" />  
<line x1="480" y1="461" x2="480" y2="410" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<line x1="480" y1="479" x2="480" y2="512" stroke="`#b03a2e`" stroke-width="3" marker-end="url(#ahF)" />  
<circle cx="480" cy="400" r="4" fill="`#222222`" />  
<text x="490" y="440" fill="`#b03a2e`">N</text>  
<text x="490" y="508" fill="`#b03a2e`">mg</text>  
<text x="492" y="398" fill="`#222222`">centre</text>  
<text x="480" y="532" fill="`#222222`" text-anchor="middle">inward is up: N − mg = mv²/r</text>  
</svg>

*Figure 1 (svg_diagram): the method stays the same while the signs follow the direction of the centre. Arrow lengths are not to scale. In panel A, $N$ and $mg$ point out of and into the page.*

#### Worked Example A: a car on a flat bend

A $1200$ kg car takes a flat bend of radius $50$ m at a steady $14$ m/s. The coefficient of static friction is $\mu_s = 0.80$. Does it skid? What is its fastest safe speed?

**1. Forces and agents.** Gravity $mg$ (Earth, down), normal force $N$ (road, up), friction $f$ (road on tyres, sideways toward the centre).  
*Why static friction:* the car moves forward, but its tyres are not sliding **sideways** across the road.

**2. Vertical axis.** The car does not accelerate up or down:

$$
N - mg = 0 \Rightarrow N = 11760\ \text{N}
$$

*Why $N = mg$ here:* the equation says so for this flat road. It is a result, not a starting rule.

**3. Radial axis.** Friction is the only inward force:

$$
f = \frac{mv^2}{r} = \frac{1200 \times 14^2}{50} = 4704\ \text{N}
$$

**4. Test the limit.** The maximum is $\mu_s N = 0.80 \times 11760 = 9408$ N. Since $4704 < 9408$, the car **does not skid**.  
*Why not set $f = \mu_s N$ at step 3:* static friction supplies only what is needed.

**5. Fastest speed.** At the borderline, friction is at its maximum:

$$
\mu_s mg = \frac{mv^2}{r} \Rightarrow v = \sqrt{\mu_s g r} = \sqrt{0.80 \times 9.8 \times 50} \approx 19.8\ \text{m/s}
$$

The mass cancels. On a wet road with $\mu_s = 0.35$, the limit drops to about $13.1$ m/s, so the same car at $14$ m/s would skid.

#### Worked Example B: a vertical loop

A $60$ kg rider goes round a circular loop of radius $8.0$ m. Measured speeds are $12$ m/s at the top and $20$ m/s at the bottom. Find the seat's push at each point, and the slowest speed at the top that keeps contact.

Here $mg = 60 \times 9.8 = 588$ N.

**Top** (panel C). The centre is below, so inward is down. The rider is upside down, and the seat is above the rider, so it pushes **down**.

$$
N + mg = \frac{mv^2}{r} \Rightarrow N = \frac{60 \times 12^2}{8.0} - 588 = 1080 - 588 = 492\ \text{N}
$$

*Why both are positive:* both point toward the centre.

**Bottom** (panel D). The centre is above, so inward is up. Now gravity points away from the centre.

$$
N - mg = \frac{mv^2}{r} \Rightarrow N = \frac{60 \times 20^2}{8.0} + 588 = 3000 + 588 = 3588\ \text{N}
$$

*Why so large:* the seat must cancel gravity **and also** turn the rider upward. This is about $6$ times the rider's weight.

**Slowest speed at the top.** Set $N = 0$, so gravity alone does the turning:

$$
mg = \frac{mv^2}{r} \Rightarrow v = \sqrt{gr} = \sqrt{9.8 \times 8.0} \approx 8.9\ \text{m/s}
$$

**Check below the limit.** At $7.0$ m/s the equation gives $N = 367.5 - 588 = -220.5$ N. A seat cannot pull, so the rider cannot follow this circle on the seat's push and gravity. A safety harness would have to supply the pull.

---

### Faded Example

A $900$ kg car drives over a crest of radius $30$ m at $12$ m/s. Find the road's push, then the speed at which the car just leaves the road.

**Step 1 (given).** Forces: $mg$ from Earth, down; $N$ from the road, up.

**Step 2 (given).** The centre of the circle is below the car.

> [!question] Fill in Steps 3 to 6
>
> - **Step 3:** The positive radial direction is ______.
> - **Step 4:** The radial equation is ______ $= \dfrac{mv^2}{r}$.
> - **Step 5:** $N =$ ______ N.
> - **Step 6:** At lift-off, ______ $= 0$, so $v =$ ______ m/s.

> [!check]- Answer & Why
>
> - **Step 3: down**, because positive means toward the centre.
> - **Step 4: $mg - N$.** Gravity points inward and the road's push points outward. The outward push is real: the road is its agent.
> - **Step 5:** $mg = 8820$ N and $mv^2/r = 900 \times 144/30 = 4320$ N, so $N = 8820 - 4320 = 4500$ N. This is about half of $mg$, which is why you feel light on a hilltop.
> - **Step 6:** $N = 0$, so $mg = mv^2/r$ and $v = \sqrt{9.8 \times 30} \approx 17$ m/s. **Above** this speed, gravity is too weak to bend the path as sharply as the road curves, and the car leaves the ground.
>
> Compare with the loop: both limits come out as $\sqrt{gr}$. On a crest it is a **maximum** speed. At the top of a loop it is a **minimum** speed. Derive the direction of the limit from $N \ge 0$ each time.

---

### Boundary Conditions & Failure Modes

| Situation | What changes |
| --- | --- |
| **You adopt the spinning viewpoint** (a "rotating frame") | A rider at rest in that view has zero acceleration there. To balance the forces you must add an outward centrifugal term $mv^2/r$. It is bookkeeping with no agent |
| **You stay on the ground** (an inertial frame) | No centrifugal term. Never mix the two descriptions |
| **A rigid rod, or a track that grips from both sides** | It can push or pull, so $N = 0$ or $T = 0$ is no longer a point of failure |
| **Speed is changing** | The radial equation still holds at each instant using the speed at that instant. Forces along the path change the speed, so $v^2/r$ is only the radial part of the acceleration |
| **Contact is lost or the string goes slack** | The circle equation stops applying. With only gravity acting, use projectile motion |
| **The car skids** | Friction becomes kinetic, and the car no longer follows the bend |

For a vertical loop, this unit gives you no way to predict the speed at one height from the speed at another. Each speed must be given.

**Limit check:** as $r$ becomes very large, the path approaches a straight line and $mv^2/r$ approaches zero. A crest then gives $N = mg$, as a flat road should.

---

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Draw a diagram before writing any equation.

> [!question] Problem 1: ball on a string  
> A $0.25$ kg ball swings in a vertical circle on a string of length $0.80$ m. Its speed is $4.0$ m/s at the top and $6.9$ m/s at the bottom.
>
> 1. Find the tension at the top and at the bottom.
> 2. Find the minimum speed at the top for the string to stay taut.
> 3. What happens if the ball is moving at only $2.0$ m/s when it is at the top?

> [!check]- Answer & Why  
> Here $mg = 2.45$ N.
>
> 1. **Top:** both forces point down, toward the centre. $T + mg = mv^2/r$, so $T = 0.25 \times 16/0.80 - 2.45 = 5.0 - 2.45 \approx 2.6$ N.  
>    **Bottom:** tension points inward and gravity outward. $T - mg = mv^2/r$, so $T = 0.25 \times 47.61/0.80 + 2.45 \approx 17.3$ N. A string is under much more strain here.
> 2. Set $T = 0$: $v = \sqrt{gr} = \sqrt{9.8 \times 0.80} = 2.8$ m/s.
> 3. The equation would need $T = 1.25 - 2.45 = -1.2$ N. A string cannot push, so it goes slack and the ball leaves the circle, moving as a projectile until the string tightens again.

> [!question] Problem 2 (transfer): the conical pendulum  
> A $0.20$ kg ball on a $1.0$ m string moves in a **horizontal** circle while the string makes a steady $37^\circ$ angle with the vertical. The string traces out a cone. Take $\sin 37^\circ = 0.60$ and $\cos 37^\circ = 0.80$.
>
> 1. Find the tension and the speed.
> 2. A classmate draws tension, gravity and an outward "centrifugal force", while working from the ground. What is wrong?

> [!check]- Answer & Why
>
> 1. The circle is horizontal and its centre is directly **below the support point**, level with the ball. So the radial axis is horizontal, not along the string. The radius is $r = 1.0 \times 0.60 = 0.60$ m.  
>    **Vertical** (no acceleration): $T\cos 37^\circ = mg$, so $T = 1.96/0.80 = 2.45$ N.  
>    **Radial:** $T\sin 37^\circ = mv^2/r$, so $1.47 = 0.20\,v^2/0.60$. This gives $v^2 = 4.41$ and $v = 2.1$ m/s.  
>    Only the inward **component** of tension turns the ball. The other component holds it up. Note that $T$ is larger than $mg$.
> 2. From the ground, the outward arrow has no agent. Including it would suggest the forces balance, and balanced forces give straight-line motion, not a circle.

**Gate:** move on when you can solve both without looking, and can say why each force has its sign. If a sign went wrong, redraw the diagram with the centre marked first. If you used $N = mg$ or $T = mg$ without an equation, redo the faded example.

---

### Retention Anchors

**Decision triggers**

| You read | You do |
| --- | --- |
| "Bend", "loop", "crest", "circle" | Mark the centre, then point the radial axis at it |
| "Just leaves", "just stays on" | Set $N = 0$ |
| "String just goes slack" | Set $T = 0$ |
| "Just skids" on a flat bend | Set friction to $\mu_s N$ |

**Invariants**

- Real inward components minus outward ones equal $mv^2/r$.
- Every force arrow has a named agent.
- $N \ge 0$ for a surface and $T \ge 0$ for a string.

**Error traps**

- Drawing $mv^2/r$ as an arrow.
- Adding an outward force while working from the ground.
- Assuming $N = mg$ on a crest, in a loop or anywhere without checking the equation.
- Pointing the radial axis along a string or a slope when the circle's centre lies elsewhere.
- Treating $\sqrt{gr}$ as always a minimum or always a maximum.
