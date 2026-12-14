## Angular Momentum

### Advance Organizer

For straight-line motion you have a two-link chain: a push (force $F$) changes the quantity of motion (momentum $p = mv$), by $F = \Delta p/\Delta t$. For spinning you built a matching link: a twist (torque $\tau$) speeds up a rigid body, by $\Sigma\tau = I\alpha$. This unit adds the missing quantity on the spinning side, **angular momentum** ($L$). *Angular* means measured around a point, and *momentum* means quantity of motion. It is the "about-a-point" version of $p$, and its rate of change is torque.

It solves a gap: $\Sigma\tau = I\alpha$ only covers a rigid body turning on a fixed axle. A ball flying through the air has no axle, yet it can still push a door around. $L$ describes both.

Three one-line refreshers:

- **ch05.it01:** Momentum $p = mv$ is a vector, and a force changes it by $\Delta p = F\,\Delta t$.
- **ch06.it02:** Torque is force times perpendicular lever arm, signed by rotation sense, and equals the 2D cross product $\tau = xF_y - yF_x$.
- **ch06.it05:** For a rigid body on a fixed axis, $\Sigma\tau = I\alpha$ with $I = \Sigma m r^2$.

Three ideas are new here: particle $L$ = momentum × perpendicular distance, rigid-body $L = I\omega$, and external torque = $\Delta L \div \Delta t$.

```mermaid
flowchart LR
  subgraph S1["Straight-line world"]
    F["Force F"] -->|"F = Δp / Δt"| P["Momentum p = m v"]
  end
  subgraph S2["About-a-point world"]
    T["Torque τ = x·F_y − y·F_x"] -->|"τ = ΔL / Δt"| L["Angular momentum L = x·p_y − y·p_x"]
  end
  F -->|"× perpendicular distance"| T
  P -->|"× perpendicular distance"| L
```

> [!question] Entry Prediction  
> A closed door is hinged on its left side and is 0.9 m wide. You throw the same 0.5 kg ball at the same 10 m/s twice, always perpendicular to the door. Throw A hits the door's free edge, 0.9 m from the hinge. Throw B hits the door right next to the hinge. Which throw swings the door more? The ball's mass and speed are identical, so what is different about the two throws?

> [!check]- Answer & Why  
> Throw A swings the door much more. Throw B barely moves it, because a push near the hinge has almost no lever arm. The ball's momentum $mv = 5$ kg·m/s is the same in both, so momentum alone cannot explain the difference. What differs is how far the ball's line of motion passes from the hinge. Angular momentum is the quantity that builds that distance in.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: a puck sliding past you

A 2 kg puck slides on frictionless ice at 3 m/s in the $+x$ direction along the line $y = 4$ m. You stand at the origin $O$. Its momentum is $p = (6, 0)$ kg·m/s.

#### Step 2 — Representational: a table and a picture

Take the 2D cross product of position with momentum, the same pattern as torque: $L = x\,p_y - y\,p_x$.

| Puck position $(x, y)$ | Distance $r$ to you | $L = x\cdot 0 - 4\cdot 6$ |
| --- | --- | --- |
| $(-6, 4)$ | 7.2 m | −24 kg·m²/s |
| $(0, 4)$ | 4.0 m | −24 kg·m²/s |
| $(6, 4)$ | 7.2 m | −24 kg·m²/s |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 240" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Perpendicular distance d versus straight-line distance r for a moving puck (svg_diagram)</title>  
<line x1="20" y1="60" x2="420" y2="60" stroke="currentColor" stroke-dasharray="4 4" opacity="0.5" />  
<text x="24" y="48" fill="currentColor">line of motion of the puck</text>  
<circle cx="80" cy="190" r="5" fill="currentColor" />  
<text x="64" y="214" fill="currentColor">O (you)</text>  
<line x1="80" y1="190" x2="80" y2="60" stroke="currentColor" stroke-width="2" />  
<path d="M80,74 L94,74 L94,60" fill="none" stroke="currentColor" />  
<text x="88" y="135" fill="currentColor">d = 4 m</text>  
<line x1="80" y1="190" x2="260" y2="60" stroke="currentColor" stroke-width="1.5" opacity="0.7" />  
<text x="178" y="148" fill="currentColor">r (keeps changing)</text>  
<circle cx="260" cy="60" r="7" fill="currentColor" />  
<line x1="268" y1="60" x2="350" y2="60" stroke="currentColor" stroke-width="2.5" marker-end="url(#arr)" />  
<text x="285" y="84" fill="currentColor">p = 6 kg·m/s</text>  
<text x="200" y="214" fill="currentColor">clockwise about O, so L = −24</text>  
</svg>

The distance $r$ to the puck changes from 7.2 m to 4.0 m and back, but $L$ never moves. The number that matters is $d$, the **perpendicular distance** (the shortest, right-angle distance) from $O$ to the line the momentum points along.

#### Step 3 — Abstract: the rule

$$
L = x\,p_y - y\,p_x = \pm\, p\, d = \pm\, m v d
$$

Counterclockwise is $+$ and clockwise is $-$. The units are kg·m/s × m = kg·m²/s. The cross product is the signed area of the parallelogram built on $\vec r$ and $\vec p$, and area = base × height gives $p \times d$. This is the same trick that gave torque its lever arm.

For this puck nothing pushes it, so $p$ and $d$ stay fixed and $L$ stays at −24 kg·m²/s. That is a direct computation, not a new law.

> **Worked Example 1 — one particle, several origins.** Same puck, $p = 6$ kg·m/s along $+x$ on the line $y = 4$.
>
| Origin placed at | Perpendicular distance $d$ | Rotation sense | $L$ |
| --- | --- | --- | --- |
| $(0, 0)$ | 4 m | clockwise | −24 |
| $(0, 1)$ | 3 m | clockwise | −18 |
| $(2, 4)$ (on the line) | 0 m | none | 0 |
| $(0, 6)$ (below the line) | 2 m | counterclockwise | +12 |
>
> *Why each row:* moving the origin changes $d$ because $d$ is measured from the origin. Putting the origin on the line makes $d = 0$, since the line passes straight through you. Putting it on the other side flips the apparent rotation sense, so the sign flips. The puck never changed, yet $L$ took four different values.

#### Rigid bodies: $L = I\omega$

> **Worked Example 2 — circling particle.** A 3 kg mass moves counterclockwise at 4 m/s on a circle of radius 2 m about $O$ at the centre.
>
> 1. The velocity is perpendicular to the radius, so the perpendicular distance equals $r = 2$ m. *Reason:* the line of motion is tangent to the circle, and a tangent meets the radius at a right angle.
> 2. $L = mvd = 3 \times 4 \times 2 = +24$ kg·m²/s.
> 3. Cross-check with spin: $\omega = v/r = 2$ rad/s and $I = mr^2 = 12$ kg·m², so $I\omega = 24$. ✓

A rigid body is many tiny masses $m_i$ at distances $r_i$, all turning at the same $\omega$ about an axis through $O$. Each speed is $v_i = r_i\omega$ and each is perpendicular to its radius, so each contributes $m_i r_i (r_i \omega)$. Adding them gives

$$
L = \Big(\sum m_i r_i^2\Big)\omega = I\omega
$$

> [!question] Faded Example A — dumbbell  
> Two 1 kg balls sit at the ends of a light 1 m rod, spinning counterclockwise at $\omega = 6$ rad/s about the rod's midpoint (the origin). **Step 1 (given):** each ball is 0.5 m from the axis. Fill in the rest:  
> (a) the speed $v$ of each ball;  
> (b) $L$ of each ball from $mvd$, and the total;  
> (c) $I$ and then $I\omega$, to compare with (b);  
> (d) the vector sum of the two momenta.

> [!check]- Answer & Why  
> (a) $v = r\omega = 0.5 \times 6 = 3$ m/s each, in opposite directions.  
> (b) Each ball has $L = 1 \times 3 \times 0.5 = 1.5$ kg·m²/s, counterclockwise. Both are $+$ because both turn the same way about $O$, so the total is **3.0**.  
> (c) $I = 2 \times 1 \times 0.5^2 = 0.5$ kg·m², so $I\omega = 3.0$ kg·m²/s, which matches (b).  
> (d) The momenta are +3 and −3 m/s in the same line direction, so the total momentum is **0**. Opposite velocities cancel in $p$, but opposite sides of the axis do not cancel in $L$. The two quantities are independent.

### First-Principles Mechanism & Misconceptions

#### Why torque equals the rate of change of $L$

Take one particle and let a tiny time $\Delta t$ pass. Its position changes by $(\Delta x, \Delta y) = (v_x\Delta t,\ v_y\Delta t)$ and its momentum by $(\Delta p_x, \Delta p_y) = (F_x\Delta t,\ F_y\Delta t)$, since $F = \Delta p/\Delta t$. Expanding the new $L$:

$$
L_{\text{new}} = (x+\Delta x)(p_y+\Delta p_y) - (y+\Delta y)(p_x+\Delta p_x)
$$

$$
\Delta L = \underbrace{(\Delta x\,p_y - \Delta y\,p_x)}_{\text{motion term}} + \underbrace{(x\,\Delta p_y - y\,\Delta p_x)}_{\text{force term}} + (\text{products of two tiny changes})
$$

- **The motion term vanishes.** It equals $(v_x\Delta t)(m v_y) - (v_y\Delta t)(m v_x) = 0$. Velocity and momentum point the same way, so their cross product is zero.
- **The products of two tiny changes** shrink faster than $\Delta t$, so they drop out as $\Delta t$ shrinks.
- **The force term** is $(xF_y - yF_x)\Delta t = \tau\,\Delta t$.

$$
\boxed{\tau = \frac{\Delta L}{\Delta t}}
$$

For many particles, add the equations. The pushes between two particles are equal and opposite (third law). If each push points along the line joining the pair, the two torques have the same lever arm and cancel. Only external torques are left, so $\Sigma\tau_{\text{external}} = \Delta L_{\text{total}}/\Delta t$.

For a rigid body whose $I$ is a fixed number, $\Delta L/\Delta t = I\,\Delta\omega/\Delta t = I\alpha$, so this contains $\Sigma\tau = I\alpha$.

> **Worked Example 3 — pushing the door.** A hand pushes the door perpendicular to its surface with 40 N, 0.9 m from the hinge, for 0.05 s. The door starts at rest, and its $I$ about the hinge is given as 3.0 kg·m². Take the origin at the hinge.
>
> 1. $\tau = F\,d = 40 \times 0.9 = 36$ N·m. *Reason:* the force is perpendicular to the door, so the lever arm is the full 0.9 m. The unknown hinge force acts at the origin, so its lever arm is zero and it adds no torque. That is why the hinge makes a good origin.
> 2. $\Delta L = \tau\,\Delta t = 36 \times 0.05 = 1.8$ kg·m²/s.
> 3. $L_{\text{start}} = 0$, so $L_{\text{end}} = 1.8 = I\omega$, giving $\omega = 1.8/3.0 = 0.6$ rad/s.
> 4. Units: N·m·s = kg·m²/s ✓.

> [!question] Faded Example B — spinning up a wheel  
> A wheel with $I = 0.4$ kg·m² starts at rest. A steady 2 N force acts tangentially on its rim (radius 0.5 m) for 3 s. **Step 1 (given):** $\tau = F d = 2 \times 0.5 = 1.0$ N·m.  
> Step 2: find $\Delta L$.  
> Step 3: find the final $\omega$.  
> Step 4: check it independently with $\alpha = \tau/I$ and $\omega = \alpha t$.

> [!check]- Answer & Why  
> Step 2: $\Delta L = \tau\Delta t = 1.0 \times 3 = 3.0$ kg·m²/s.  
> Step 3: $L_{\text{end}} = I\omega$, so $\omega = 3.0/0.4 = 7.5$ rad/s.  
> Step 4: $\alpha = 1.0/0.4 = 2.5$ rad/s², and $\omega = 2.5 \times 3 = 7.5$ rad/s ✓. The two routes agree because $\Delta L/\Delta t = I\alpha$ when $I$ is a fixed number.

#### Boundary conditions

- **Fixed origin.** The derivation assumed the origin $O$ does not move. Measure $L$ and $\tau$ about the same fixed point.
- **Cancelling internal torques** assumed the forces between particles point along the line joining them.
- **$L = I\omega$** gives the component of $L$ along a fixed axis. For a symmetric body spinning about its axis, $L$ points along $\omega$. In general 3D motion, $L$ need not be parallel to $\omega$. A dumbbell mounted slantwise on an axle has an $L$ that tilts away from the axle, and $I\omega$ gives only its axle component. This unit stays in a plane, where $L$ is a signed number.

#### Misconception 1: "Only rotating objects have angular momentum"

> [!question] Predict  
> A 0.5 kg ball flies straight at 10 m/s and is not spinning at all. Its path is perpendicular to the door and passes 0.9 m from the hinge. What is its $L$ about the hinge? What would it be if the same throw were aimed straight at the hinge?

> [!check]- Refute & Repair  
> **Refute:** $L = mvd = 0.5 \times 10 \times 0.9 = 4.5$ kg·m²/s for the edge throw. The ball has no spin, yet $L \ne 0$. Aimed at the hinge, $d = 0$ and $L = 0$, even though the momentum is the same. This is exactly the difference you predicted at the start.  
> **Repair:** $L$ measures how far the motion's line passes from a chosen point, not whether the object spins. Any moving particle has $L$ about almost every point. How the ball's 4.5 and the door's spin are linked is left for the next unit. For now, the door's spin comes from the push it receives, as in Example 3.

#### Misconception 2: "L belongs to the object, like mass, with no reference point needed"

> [!question] Predict  
> In Worked Example 1, one unchanged puck had four different $L$ values. Does the puck "have" a single angular momentum? What must you always state when giving a value?

> [!check]- Refute & Repair  
> **Refute:** the same puck gave −24, −18, 0 and +12, with a sign flip, depending only on where $O$ was placed. Mass does not change when you move your origin, so $L$ is not like mass.  
> **Repair:** always say "$L$ about point $O$." It is like writing a coordinate, which means nothing without an origin. A related slip is using the distance $r$ to the particle instead of the perpendicular distance $d$. The table showed that $r$ varies while $L$ is constant.

### Contrasting Cases

| Case | Setup | $L$ about the stated point | Why |
| --- | --- | --- | --- |
| A | 2 kg puck, 3 m/s straight, line 4 m from $O$ | −24, same everywhere on the path | $p$ and $d$ both fixed |
| B | Same puck aimed straight at $O$ | 0 | $d = 0$, so the line passes through $O$ |
| C | 3 kg mass circling $O$ at 2 m, 4 m/s | +24 | $d = r$, and it equals $I\omega$ |
| D | Dumbbell, 6 rad/s about its midpoint | +3.0 | $L = \Sigma m r^2\omega = I\omega$ |
| **Non-example** | The dumbbell's total momentum | $p_{\text{total}} = 0$, yet $L = 3.0$ | $p$ and $L$ measure different things, so "momentum is zero" does not mean "$L$ is zero" |

Cases A and B have the same speed and mass, so only the geometry ($d$) differs. Cases C and D are the same physics, one particle versus many. The non-example is the trap: a zero total momentum tells you nothing about $L$.

### Exit Check (Unassisted Production)

> [!question] Exit 1 — Mechanism recall  
> Starting from $F = \Delta p/\Delta t$, explain in two or three sentences why $\Delta L/\Delta t$ equals torque for one particle. Which term disappears, and why?

> [!check]- Answer & Why  
> When $\Delta t$ passes, $L = xp_y - yp_x$ changes through both the position change and the momentum change. The position-change term is $\Delta x\,p_y - \Delta y\,p_x$, which is zero because velocity points along momentum and the cross product of parallel vectors is zero. The momentum-change term is $x\Delta p_y - y\Delta p_x = (xF_y - yF_x)\Delta t = \tau\Delta t$. So $\Delta L/\Delta t = \tau$.

> [!question] Exit 2 — Discrimination  
> Which of these have $L = 0$ about the point $O$?  
> (a) A 1,200 kg car at 20 m/s on a straight road passing 30 m from $O$.  
> (b) The same car driving straight toward $O$, on a line through $O$.  
> (c) A wheel spinning on a fixed axle through $O$, with $O$ at its centre.  
> (d) A rock at rest 5 m from $O$.

> [!check]- Answer & Why  
> **(b) and (d) are zero.** (a) is $1200 \times 20 \times 30 = 720{,}000$ kg·m²/s, not zero, even though the car is not rotating. (b) has $d = 0$. (c) has $L = I\omega \ne 0$, even though the wheel's centre is stationary and its total momentum is zero. (d) has $p = 0$, so $L = 0$.

> [!question] Exit 3 — Novel transfer (geometry)  
> A 2 kg particle is at $(3, 2)$ m with velocity $(1, 4)$ m/s. Find its $L$ about the origin, and its $L$ about the point $(3, 2)$.

> [!check]- Answer & Why  
> About the origin: $L = m(xv_y - yv_x) = 2(3\cdot4 - 2\cdot1) = 2(10) = +20$ kg·m²/s, counterclockwise. About $(3, 2)$ the particle's position relative to that origin is $(0, 0)$, so $L = 0$. The particle sits at the origin and a zero-length lever arm gives nothing.

> [!question] Exit 4 — Novel transfer (rigid body)  
> A disc with $I = 0.4$ kg·m² spins counterclockwise at 5 rad/s. A brake applies a steady clockwise torque of 2 N·m for 1.5 s. Find the final $\omega$, with its direction.

> [!check]- Answer & Why  
> $L_{\text{start}} = I\omega = 0.4 \times 5 = +2.0$. $\Delta L = \tau\Delta t = (-2)(1.5) = -3.0$. $L_{\text{end}} = -1.0$, so $\omega = -1.0/0.4 = -2.5$ rad/s. The disc is now spinning **clockwise** at 2.5 rad/s: the brake stopped it and then kept going. Keeping signs is what makes this come out right.

> [!question] Exit 5 — Spiral link (ch05.it01 and ch06.it02)  
> A 1 kg particle starts at rest at $(2, 0)$ m. A steady force of 5 N in the $+y$ direction acts for 0.4 s. Find $\Delta L$ about the origin in two ways: (i) from torque, and (ii) from the particle's final momentum and position.

> [!check]- Answer & Why  
> (i) $\tau = xF_y - yF_x = 2 \times 5 - 0 = 10$ N·m. The force has no $x$-component and $x$ stays 2 m, so $\tau$ stays 10, giving $\Delta L = 10 \times 0.4 = 4.0$ kg·m²/s.  
> (ii) The impulse gives $p_y = F\Delta t = 2$ kg·m/s and $p_x = 0$. Then $L = x\,p_y - y\,p_x = 2 \times 2 - y \times 0 = 4.0$. ✓  
> Both routes agree. Torque is just the force's version of the same cross product that defines $L$.

### Retention Anchors

**Lean primitives**

- $L$ is always about a named point $O$. Particle: $L = x p_y - y p_x = \pm\, m v d$, where $d$ is the perpendicular distance from $O$ to the line of motion.
- Rigid body turning on a fixed axis: $L = I\omega$, because $L = \Sigma m_i r_i^2 \omega$. Units are kg·m²/s.
- External torque about a fixed point: $\tau = \Delta L/\Delta t$.

**Causal edges**

- $F = \Delta p/\Delta t$, crossed with position, becomes $\tau = \Delta L/\Delta t$. The motion term vanishes because $v \parallel p$.
- Internal pair torques cancel, leaving only external torques (for forces along the line joining the pair).
- For a rigid body with fixed $I$, $\Delta L/\Delta t$ reduces to $I\alpha$.
- A free particle's $L$ stays fixed by direct computation: $p$ and $d$ do not change.

**Refuted misconceptions**

- "Only spinning things have $L$": a non-spinning ball has $L = mvd$.
- "$L$ is like mass and needs no reference point": one puck gave −24, −18, 0 and +12 depending on the origin.
- Also remember: $r$ is not $d$, and $p_{\text{total}} = 0$ does not imply $L = 0$.
