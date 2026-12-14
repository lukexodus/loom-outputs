## Rotational Dynamics and Massive Pulleys

### Advance Organizer

**Goal.** By the end you can set up and solve any problem where a rope runs over a wheel that has real mass and the wheel speeds up as the hanging masses move. You will find the acceleration and the rope pulls (tensions) on both sides.

**Where this applies.** Pulleys, winches, fishing reels and elevator drums all have a rope driving a wheel that turns around a fixed axle. In earlier units the wheel was treated as weightless, a mere direction-changer.

**Quick refreshers (things you already own):**

- *Tension and connected bodies (ch03.it03).* A rope pulls along itself, and masses joined by a taut rope share one acceleration, so each mass gets its own force diagram.
- *Moment of inertia (ch06.it04).* $I=\sum m r^2$ measures how hard a body is to spin up about a stated axis. Mass far from the axis counts more.
- *Torque and angular acceleration (ch06.it01–03).* Torque is force times perpendicular lever arm. Angular acceleration $\alpha$ is how quickly the spin rate changes, in rad/s². Points on a rim obey $a_t=r\alpha$.

**New terms, pre-trained.**

- A **fixed axis** is a line through the wheel that does not move, like an axle held in bearings.
- A **rigid body** keeps its shape, so every piece of it has the same $\alpha$.
- A **massive pulley** is one whose $I$ is not negligible.

**Three new ideas.** (1) $\Sigma\tau=I\alpha$ for a body on a fixed axis. (2) The two rope pulls on a massive pulley are *unequal*. (3) A link equation, $a=R\alpha$, ties the straight-line motion of the masses to the spin of the wheel.

**A concrete picture first.** Wrap a rope around a bicycle wheel and another around a heavy iron flywheel of the same size, and pull each with the same force. The bicycle wheel spins up quickly and the flywheel barely stirs. The same pull produces the same torque, but the flywheel's $I$ is larger, so its $\alpha$ is smaller. Now hang a mass on each rope. The falling mass must "drag" the wheel up to speed, so it cannot fall as freely.

---

> [!question] Entry Prediction  
> A 2.0 kg mass and a 1.0 kg mass hang on opposite sides of a pulley. If the pulley is weightless, the heavier mass accelerates downward at $9.8/3\approx 3.27$ m/s². Now swap in a heavy pulley, a solid wheel that has to be spun up.
>
> (a) Is the acceleration of the masses larger than, smaller than, or the same as 3.27 m/s²?  
> (b) Is the rope's pull on the 2.0 kg side the same as, larger than, or smaller than its pull on the 1.0 kg side?
>
> *Hint for (b):* what must be true of the net torque on a wheel for it to go from rest to spinning?
>
> > [!check]- Answer & Why  
> > (a) **Smaller.** Some of the "falling effort" goes into spinning up the wheel, so the masses speed up more slowly. The wheel acts like extra inertia in the system.
> >
> > (b) **Larger on the 2.0 kg side.** The wheel starts at rest and ends up spinning, so it has an angular acceleration, which requires a nonzero net torque. Each rope segment pulls the rim at the same distance $R$ from the axis, so the torques differ only if the pulls differ. If the tensions were equal, their torques would cancel and the wheel could never speed up. The belief "tension is the same on both sides of a pulley" holds only when the pulley's $I$ is negligible.

---

### Conceptual Why + Worked Example

#### Why $\Sigma\tau=I\alpha$ works

Mentally slice the wheel into tiny pieces of mass $m_i$ at distances $r_i$ from the axis. In an earlier unit you showed that for *one* point mass, $\tau=mr^2\alpha$. The pieces of a rigid wheel are locked together, so they all share the same $\alpha$. The pushes the pieces exert on each other come in equal-and-opposite pairs (third law) and cancel in the total, so only outside torques remain. Adding the torque equations of all pieces gives:

$$
\Sigma\tau_{\text{external}}=\Big(\sum m_i r_i^2\Big)\alpha = I\,\alpha
$$

This is the rotational partner of $\Sigma F=ma$. Torque plays the role of force, $I$ of mass, and $\alpha$ of acceleration.

#### Why the two tensions differ

The rope touches the rim on the left and on the right. Each segment pulls *along itself*, tangent to the rim, so each lever arm is exactly $R$. The two pulls tend to turn the wheel in opposite senses, so the net torque is

$$
\Sigma\tau=(T_1-T_2)\,R
$$

with the sign set by which way the wheel actually turns. The axle's force and the wheel's own weight both act *at the axis*, where the lever arm is zero, so they add no torque.

#### Why $a=R\alpha$ links the two worlds

If the rope does not slide on the rim, a point of rope touching the rim moves along with the rim. The rope's acceleration $a$ is therefore the rim's tangential acceleration, and you already know $a_t=r\alpha$ from the rim relations. At the rim, $r=R$, so

$$
a=R\alpha
$$

This single equation makes both hanging masses (which share $a$ through the ideal rope) and the wheel one connected system.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" width="100%" role="img" aria-label="Massive pulley with unequal tensions">  
<title>(svg_diagram) Massive pulley: heavier side moves down, T1 greater than T2, wheel turns clockwise</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="260" cy="80" r="45" />  
<line x1="215" y1="80" x2="215" y2="200" />  
<line x1="305" y1="80" x2="305" y2="200" />  
<rect x="190" y="200" width="50" height="40" />  
<rect x="275" y="200" width="60" height="50" />  
<path d="M238 60 A30 30 0 0 1 282 60" marker-end="url(#ah)" />  
<line x1="203" y1="200" x2="203" y2="165" marker-end="url(#ah)" />  
<line x1="215" y1="240" x2="215" y2="269" marker-end="url(#ah)" />  
<line x1="317" y1="200" x2="317" y2="153" marker-end="url(#ah)" />  
<line x1="305" y1="250" x2="305" y2="309" marker-end="url(#ah)" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<circle cx="260" cy="80" r="3" />  
<text x="268" y="98">I, R</text>  
<text x="252" y="40">α (clockwise = +)</text>  
<text x="172" y="180">T₂</text>  
<text x="326" y="170">T₁ &gt; T₂</text>  
<text x="222" y="275">m₂g</text>  
<text x="312" y="295">m₁g</text>  
<text x="200" y="224">m₂</text>  
<text x="297" y="230">m₁</text>  
</g>  
</svg>

*Arrow lengths are drawn to scale for the numbers below. The heavy side's tension is smaller than its weight, so that mass speeds up downward, and the light side's tension is larger than its weight, so that mass speeds up upward.*

#### The procedure as a map

```mermaid
graph TD
  A["Mass 1 (heavy, moves down): m1 g - T1 = m1 a"] --> E["Unknowns: a, T1, T2, alpha"]
  B["Mass 2 (light, moves up): T2 - m2 g = m2 a"] --> E
  C["Pulley: (T1 - T2) R = I alpha"] --> E
  D["Link: a = R alpha"] --> E
  E --> F["4 equations, 4 unknowns: substitute to eliminate"]
```

Counting unknowns against equations is your completeness check. Here there are four of each.

---

#### Worked Example

**Problem.** A 2.0 kg mass ($m_1$) and a 1.0 kg mass ($m_2$) hang from a rope over a pulley of radius $R=0.10$ m and moment of inertia $I=0.020$ kg·m². The rope does not slip and the axle is frictionless. Released from rest, find $a$, $T_1$ and $T_2$. Use $g=9.8$ m/s².

**Step 1: Direction convention.** The heavier mass will go down, so call "$m_1$ down", "$m_2$ up" and "clockwise" all positive. *Why:* if every sign matches the actual motion, a single positive $a$ and a single positive $\alpha$ describe the whole machine, which is the same one-convention rule from earlier kinematics.

**Step 2: Force equation for each mass, with its own tension.**

$$
m_1g-T_1=m_1a \qquad\qquad T_2-m_2g=m_2a
$$

*Why separate tensions:* the rope is one rope, but the wheel is in the way, so it is not "one tension" any more. Each segment gets its own symbol.

**Step 3: Torque equation for the pulley.** The right rope pulls the rim in the clockwise (+) sense and the left rope in the counterclockwise (−) sense:

$$
(T_1-T_2)R=I\alpha
$$

**Step 4: Link.** $\alpha=a/R$, so the torque equation becomes $(T_1-T_2)R=I\,a/R$, i.e.

$$
T_1-T_2=\frac{I}{R^2}\,a
$$

*Dimension check:* $I/R^2$ has units kg·m²/m² = kg, so $(I/R^2)a$ is kg·m/s², a force. ✓

**Step 5: Eliminate the tensions by substitution.** From Step 2, $T_1=m_1g-m_1a$ and $T_2=m_2g+m_2a$. Subtract:

$$
T_1-T_2=(m_1-m_2)g-(m_1+m_2)a
$$

Set this equal to $(I/R^2)a$:

$$
(m_1-m_2)\,g=\Big(m_1+m_2+\frac{I}{R^2}\Big)\,a
$$

*Why this reads well:* the left side is the net "pulling weight". The right side is total inertia times $a$, where the wheel contributes an *effective mass* of $I/R^2$.

**Step 6: Numbers.** $I/R^2=0.020/0.010=2.0$ kg, so

$$
a=\frac{(1.0)(9.8)}{2.0+1.0+2.0}=1.96\ \text{m/s}^2
$$

A weightless pulley would give 3.27 m/s², so the wheel really does slow the motion, as you predicted.

**Step 7: Back-substitute for the tensions.**

$$
T_1=2.0(9.8-1.96)=15.68\ \text{N}\qquad T_2=1.0(9.8+1.96)=11.76\ \text{N}
$$

**Step 8: Independent check.** $\alpha=a/R=19.6$ rad/s². Then $I\alpha=0.020\times19.6=0.392$ N·m and $(T_1-T_2)R=3.92\times0.10=0.392$ N·m. ✓ Also $T_1\lt m_1g=19.6$ N and $T_2\gt m_2g=9.8$ N, matching the motion directions.

---

### Faded Example

Now you fill in the key steps. The first part is done for you.

**Problem.** A 3.0 kg block sits on a frictionless table. A rope runs from it over a pulley at the table's edge to a 2.0 kg mass hanging freely. The pulley has $R=0.20$ m and $I=0.12$ kg·m². The rope does not slip. Find $a$ and both tensions.

*Given (done):* call the block's motion toward the pulley, the hanging mass moving down, and clockwise rotation all positive. Table-side tension is $T_a$ and hanging-side tension is $T_b$.

- Block, horizontal: $T_a=Ma$ with $M=3.0$ kg. *(The normal force and weight cancel vertically, so they do not matter.)*
- Hanging mass: $mg-T_b=ma$ with $m=2.0$ kg.

> [!question] Your steps
>
> 1. Write the pulley's torque equation in terms of $T_a$, $T_b$, $R$, $I$ and $\alpha$. (Which tension turns the wheel in the positive sense?)
> 2. Use $a=R\alpha$ to remove $\alpha$.
> 3. Combine all three equations to get $a$ as a single formula, then compute it.
> 4. Find $T_a$ and $T_b$.
> 5. Check with the torque equation.
>
> > [!check]- Answer & Why
> >
> > 1. The hanging side pulls the rim in the positive sense and the table side pulls oppositely: $(T_b-T_a)R=I\alpha$.
> > 2. With $\alpha=a/R$: $T_b-T_a=\dfrac{I}{R^2}a$, and $I/R^2=0.12/0.04=3.0$ kg.
> > 3. Substitute $T_a=Ma$ and $T_b=mg-ma$: $mg-ma-Ma=\dfrac{I}{R^2}a$, so $mg=\Big(M+m+\dfrac{I}{R^2}\Big)a$. Then $a=\dfrac{(2.0)(9.8)}{3.0+2.0+3.0}=\dfrac{19.6}{8.0}=2.45$ m/s².
> > 4. $T_a=Ma=3.0\times2.45=7.35$ N. $T_b=m(g-a)=2.0\times7.35=14.7$ N.
> > 5. $\alpha=2.45/0.20=12.25$ rad/s². $I\alpha=0.12\times12.25=1.47$ N·m, and $(T_b-T_a)R=7.35\times0.20=1.47$ N·m. ✓
> >
> > **Why it works:** the structure is identical to the worked example. Every body that moves in a line gets a force equation, the wheel gets a torque equation, and $a=R\alpha$ stitches them together. The table block just replaces the lifted mass. Here $T_b\gt T_a$ again, because the hanging side drives the wheel. The effective inertia in the denominator is the sum of all three: block, hanging mass, and the wheel's $I/R^2$.

---

### Boundary Conditions & Failure Modes

This procedure is only as good as its assumptions. Check each one before you trust an answer.

| Assumption | Why it is needed | What breaks if false |
| --- | --- | --- |
| **Fixed axis** | $\Sigma\tau=I\alpha$ as used here needs the axis to stay put, so the axle force and weight have zero lever arm. | If the wheel itself can fall or roll away, those forces matter and this single equation is not enough. |
| **Rigid body** | One $\alpha$ for the whole wheel. | A flexible or stretching wheel has different $\alpha$ in different parts. |
| **Rope does not slip** | Rope acceleration equals rim acceleration, so $a=R\alpha$. | If the rope slides, $a\neq R\alpha$ and friction between rope and rim becomes a new unknown. |
| **Ideal rope** (light, no stretch) | Both masses share one $a$, and each segment has one tension along its length. | A heavy or stretchy rope needs extra modelling. |
| **Frictionless axle** | Only rope torques act. | Axle friction adds a third torque, $(T_1-T_2)R-\tau_{\text{fric}}=I\alpha$. |
| **Rope stays taut** | Tension cannot be negative. | If a computed tension comes out negative, the rope has gone slack and the model has failed. |

**Common failure modes**

- Using $T_1=T_2$ "because it is the same rope". This forces $\alpha=0$.
- Using the wrong $I$. It must be about *this* axis and given for *this* wheel. Never substitute $mR^2$ unless the problem says all the mass is on the rim.
- Mixing sign conventions, for example calling a mass moving up positive while the wheel's clockwise motion is also positive.
- Forgetting the weight terms when converting the equations to $a$.

**Limit check.** If $I\to0$, the effective mass $I/R^2\to0$ and $T_1-T_2\to0$, recovering the weightless-pulley result from earlier units. If $I$ is very large, $a\to0$ and the wheel barely turns.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 5.0 kg mass ($m_1$) and a 3.0 kg mass ($m_2$) hang from a rope over a pulley of radius $R=0.25$ m with $I=0.50$ kg·m². The rope does not slip and the axle is frictionless. Released from rest, find the acceleration of the masses and the tension on each side. Use $g=9.8$ m/s². Then verify your answer using the torque equation.
>
> > [!check]- Answer & Why  
> > **Setup.** The heavier mass goes down, so use the convention "heavy down, light up, clockwise positive". $m_1g-T_1=m_1a$, $T_2-m_2g=m_2a$, $(T_1-T_2)R=I\alpha$, and $\alpha=a/R$.
> >
> > **Effective mass of the wheel:** $I/R^2=0.50/0.0625=8.0$ kg.
> >
> > **Solve:** $(m_1-m_2)g=(m_1+m_2+I/R^2)\,a$, so $a=\dfrac{2.0\times9.8}{5.0+3.0+8.0}=\dfrac{19.6}{16}=1.225\approx1.2$ m/s².
> >
> > **Tensions:** $T_1=5.0(9.8-1.225)=42.875\approx42.9$ N and $T_2=3.0(9.8+1.225)=33.075\approx33.1$ N.
> >
> > **Check:** $\alpha=1.225/0.25=4.9$ rad/s², so $I\alpha=0.50\times4.9=2.45$ N·m. And $(T_1-T_2)R=9.8\times0.25=2.45$ N·m. ✓ Also $T_1\lt m_1g=49$ N and $T_2\gt m_2g=29.4$ N, as the motion requires.
> >
> > **Why:** the wheel adds the equivalent of an 8.0 kg mass to the moving inertia. A weightless pulley would give $a=19.6/8.0=2.45$ m/s², twice as large.

> [!question] Novel Case (Transfer)  
> A rope is wound around a wheel of radius $R=0.50$ m and $I=1.0$ kg·m², mounted on a fixed horizontal axle. A 2.0 kg mass hangs from the free end of the rope and is released from rest. There is only *one* rope segment between the wheel and the mass. Find $a$ and the tension $T$.
>
> > [!check]- Answer & Why  
> > **Equations.** Mass: $mg-T=ma$. Wheel: $TR=I\alpha$ (a single tension, one sense of torque). Link: $\alpha=a/R$.
> >
> > **Solve.** $T=\dfrac{I}{R^2}a$, with $I/R^2=1.0/0.25=4.0$ kg. Then $mg=(m+I/R^2)\,a$, so $a=\dfrac{19.6}{2.0+4.0}\approx3.27$ m/s².
> >
> > **Tension:** $T=m(g-a)=2.0\times6.53\approx13.1$ N, which is less than the weight 19.6 N, as expected for a mass that accelerates downward.
> >
> > **Check:** $\alpha=a/R=6.53$ rad/s², so $I\alpha=6.53$ N·m, and $TR=13.07\times0.50\approx6.53$ N·m ✓.
> >
> > **Why it is the same procedure:** the "other side" of the rope simply does not exist, so there is only one tension and one torque. The method (force equation, torque equation, link) does not change. This also shows that a hanging mass never "just hangs" when it is attached to a wheel: its tension is less than $mg$ whenever it is speeding up the wheel.

---

### Retention Anchors

**Decision triggers (when to reach for this)**

- A rope or cable runs over or around a wheel that has real mass, and the wheel's $I$ is given or can be found: use a torque equation for the wheel.
- The problem says "the pulley has mass", "moment of inertia", or "solid disc" rather than "ideal pulley": expect $T_1\neq T_2$.
- Count unknowns before solving. A two-mass machine needs $a$, $\alpha$, $T_1$, $T_2$ and four equations, one fewer if there is a single rope segment.

**Invariants (always true in this model)**

- Each rope segment pulls tangentially, with lever arm $R$.
- Rope acceleration equals rim acceleration: $a=R\alpha$.
- The wheel's effective extra inertia in a straight-line equation is $I/R^2$ (units: kg).
- Tension on the side the wheel is being driven *from* exceeds tension on the side being driven *toward*.

**Error traps**

| Trap | Fix |
| --- | --- |
| "Same rope means same tension." | A massless pulley allows equal tensions. A massive one needs a net torque, so they must differ. |
| Setting $\Sigma\tau=0$ for a pulley that is speeding up. | $\Sigma\tau=0$ only if $\alpha=0$. Use $\Sigma\tau=I\alpha$. |
| Writing $T=mg$ for a hanging mass that accelerates. | Use the full equation $mg-T=ma$. |
| Mixed sign conventions between masses and wheel. | Pick positive directions that match the actual motion, once, at the start. |
| Forgetting the link $a=R\alpha$ and leaving $\alpha$ unsolved. | Always write the link as the last equation before eliminating. |
| Using $I=mR^2$ by default. | Use the $I$ given for the actual wheel and axis. |
