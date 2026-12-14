## Chaining Momentum and Energy

### Advance Organizer

**Goal:** Solve a problem that has two phases by splitting it into **stages** and choosing **one conservation law per stage**, with a reason for each choice. The classic example is a *ballistic pendulum*: a bullet embeds in a hanging block, and the block swings up.

**Quick refreshers.** From "Which Tool: Forces or Energy?": energy suits motion where only gravity or springs do work, and forces suit everything else. From "Collisions and Explosions in One Dimension": when objects interact only with each other, total momentum $\sum m\vec v$ stays the same, and a perfectly inelastic collision is one where the objects stick together.

**Two ideas introduced here:**

1. **Splitting a process into stages.** Cut the story at the moment the physics *changes character*.
2. **One justified law per stage.** Each stage gets the law that its forces actually allow, and you must say why.

**Use this procedure when** a problem has a sudden, short event (a collision or a catch) followed by a slower motion (a swing, a slide, or a spring compression), and you want a speed or height.

---

### Entry Prediction

A 0.010 kg bullet moving at 400 m/s embeds in a 1.990 kg block hanging on a string. A student says: "The bullet carried $\tfrac12 mv^2 = 800\ \text{J}$ of kinetic energy, and the swing turns all of it into gravitational potential energy $(m+M)gh$." Using the student's claim, how high does the block rise? Is that believable for a string 1.5 m long?

> [!question] Predict, then open  
> Compute $h$ from the student's claim before opening the answer.
>
> > [!check]- Answer & Why  
> > The total mass is $2.000\ \text{kg}$, so $h = \dfrac{800}{2.000 \times 9.8} \approx 40.8\ \text{m}$. A 1.5 m string cannot lift the block even 3.0 m (a full swing to the top). The claim fails because it uses *one* law (energy) across the *whole* event. The embedding is a violent, messy process that does not preserve mechanical energy. The worked example below shows where the energy went.

---

### Conceptual Why + Worked Example

#### Why each law belongs to its stage

```mermaid
flowchart LR
  A["BEFORE impact<br/>bullet at 400 m/s<br/>block at rest"] -->|"STAGE 1: impact (very brief)<br/>use MOMENTUM<br/>K is NOT conserved"| B["JUST AFTER impact<br/>bullet + block move together<br/>at shared speed V"]
  B -->|"STAGE 2: swing (slower)<br/>use ENERGY<br/>momentum is NOT conserved"| C["TOP OF SWING<br/>momentarily at rest<br/>height h"]
```

The shared speed $V$ is the **handoff quantity**. Stage 1 produces it and stage 2 consumes it.

|  | Stage 1: impact | Stage 2: swing |
| --- | --- | --- |
| System | bullet + block | bullet-in-block + Earth |
| Forces acting from outside | gravity and string tension, both **vertical** at this instant | gravity (vertical) and tension (along the string, tilting as it swings) |
| Law that works | Horizontal momentum is conserved | Mechanical energy is conserved |
| Why | No outside force has a horizontal part, so the axis-by-axis condition holds. The bullet-block forces are internal and cancel. | Tension is perpendicular to the motion, so it does zero work. Gravity is conservative. No sliding friction. |
| Law that fails | Energy: embedding generates thermal energy and deforms material | Momentum: once the string tilts, tension has a horizontal part that changes the block's horizontal momentum |

#### Worked example

Bullet $m = 0.010\ \text{kg}$ at $v = 400\ \text{m/s}$ embeds in a block of mass $M = 1.990\ \text{kg}$. Find the rise height $h$.

**Step 1: Mark the stages.** The cut falls between "bullet just finished embedding" and "block begins to rise." We pick this cut because the physics changes there: before it, bullet and block exchange internal forces, and after it, only gravity and tension act.

**Step 2: Stage 1 uses horizontal momentum.** Take $+x$ as the bullet's direction.

$$
mv = (m+M)V \;\Rightarrow\; V = \frac{(0.010)(400)}{2.000} = 2.0\ \text{m/s}
$$

Check units: kg·m/s ÷ kg = m/s. ✓

**Step 3: Stage 2 uses energy.** Draw a bar chart for the snapshot just after impact and the snapshot at the top, with zero height at the lowest point:

| Snapshot | Kinetic $K$ | Potential $U$ |
| --- | --- | --- |
| Just after impact | $\tfrac12(2.000)(2.0)^2 = 4.0\ \text{J}$ | $0$ |
| Top of swing | $0$ | $(2.000)(9.8)h$ |

Setting $K_i + U_i = K_f + U_f$ gives

$$
4.0 = (2.000)(9.8)\,h \;\Rightarrow\; h = \frac{4.0}{19.6} \approx 0.20\ \text{m}
$$

Equivalently, $h = V^2/2g$, and the mass cancels.

**Step 4: Audit the energy.** Before impact the bullet had $800\ \text{J}$. Just after impact the pair has $4.0\ \text{J}$. The embedding converted $800 - 4.0 = 796\ \text{J}$ into thermal energy, deformation and sound. That is $99.5\%$ of the original. This refutes the student's claim directly: the bullet's kinetic energy does not become the swing's potential energy, because almost all of it is gone before the swing starts.

**Step 5: Limit check.** The kinetic energy remaining after the impact is the fraction $\dfrac{m}{m+M}$ of the original: $\dfrac{0.010}{2.000} = 0.5\%$ ✓. A heavy block means most energy is lost, and as $M \to 0$ nothing is lost. That is the sensible direction.

---

### Faded Example

Same apparatus, new question: a 0.020 kg bullet embeds in a 0.980 kg block. The block rises $h = 0.20\ \text{m}$. Find the bullet's speed $v$ before impact. Work *backward* through the stages. The handoff speed $V$ is the link between them.

> [!question] Fill in the blanks
>
> 1. Stage 2 law: __________. Equation for $V$: __________. Value: __________
> 2. Stage 1 law: __________. Equation for $v$: __________. Value: __________
> 3. How much kinetic energy was lost in the impact?
>
> > [!check]- Answer & Why
> >
> > 1. **Energy** (swing: tension does no work, gravity conservative). Setting $\tfrac12(m+M)V^2 = (m+M)gh$ gives $V = \sqrt{2gh} = \sqrt{2(9.8)(0.20)} \approx 1.98\ \text{m/s}$. The mass cancels, so you need no mass to find $V$ from $h$.
> > 2. **Horizontal momentum** (impact: no horizontal outside force). Setting $mv = (m+M)V$ gives $v = \dfrac{(1.000)(1.98)}{0.020} \approx 99\ \text{m/s}$. Here the total mass $1.000\ \text{kg}$ matters, because momentum depends on mass.
> > 3. Before: $\tfrac12(0.020)(99)^2 \approx 98\ \text{J}$. After: $\tfrac12(1.000)(1.98)^2 \approx 1.96\ \text{J}$. Lost $\approx 96\ \text{J}$ (98%, matching $1 - m/(m+M) = 0.98$).

---

### Boundary Conditions & Failure Modes

The two-law chain works only when its assumptions hold.

- **The impact must be brief and finished before the swing starts.** If the bullet takes a long time to stop inside the block, gravity and tension act during the impact and the clean momentum cut blurs.
- **The string must be vertical at impact.** If it were tilted, tension would have a horizontal part and horizontal momentum would not be conserved even for a brief event.
- **The swing must lack sliding friction or heavy drag.** Air resistance makes the computed $h$ a slight overestimate.
- **The string must stay taut.** The rise $h$ cannot exceed the string length for a simple swing. If the block would go much higher, use the radial force equation at the top to check that tension stays positive.
- **A bullet that passes through** still conserves momentum, but the block and bullet no longer share a speed, so you need an extra piece of data.
- **One law stretched across both stages fails in both directions.** Energy through the impact overshoots by about 40 m. Momentum through the swing fails because momentum drops from $4.0\ \text{kg·m/s}$ to zero at the top, which proves an outside force (tension's horizontal part) changed it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 0.050 kg bullet at 120 m/s embeds in a 2.950 kg block hanging from a 2.0 m string. Find (a) the shared speed just after impact, (b) the maximum angle $\theta$ the string reaches from vertical, using $h = L(1-\cos\theta)$, and (c) the kinetic energy lost in the impact. Name the law for each stage and justify it.
>
> > [!check]- Answer & Why  
> > (a) Momentum, because no horizontal outside force acts in the brief impact: $V = \dfrac{(0.050)(120)}{3.000} = 2.0\ \text{m/s}$.  
> > (b) Energy, because tension does no work and gravity is conservative: $h = \dfrac{V^2}{2g} = \dfrac{4.0}{19.6} \approx 0.204\ \text{m}$. Then $\cos\theta = 1 - \dfrac{0.204}{2.0} \approx 0.898$, so $\theta \approx 26^\circ$.  
> > (c) Before: $\tfrac12(0.050)(120)^2 = 360\ \text{J}$. After: $\tfrac12(3.000)(2.0)^2 = 6.0\ \text{J}$. Lost: $354\ \text{J}$ ($98\%$, which matches $M/(m+M) = 2.95/3.00$).

> [!question] Transfer: three stages  
> A 1.0 kg clay lump starts from rest at the top of a frictionless curved ramp, 1.8 m above a frictionless horizontal track. At the bottom it hits a stationary 3.0 kg cart head-on and sticks. The cart then compresses a spring (stiffness $k = 400\ \text{N/m}$) attached to a wall. Find the maximum compression, and name the law for each of the three stages.
>
> > [!check]- Answer & Why  
> > *Stage 1, ramp (energy):* the normal force is perpendicular to motion and does no work, so $v = \sqrt{2gh} = \sqrt{2(9.8)(1.8)} \approx 5.94\ \text{m/s}$.  
> > *Stage 2, sticking (horizontal momentum):* no horizontal outside force during the brief collision, so $V = \dfrac{(1.0)(5.94)}{4.0} \approx 1.49\ \text{m/s}$. Kinetic energy drops from $17.6\ \text{J}$ to $4.41\ \text{J}$, a loss of $13.2\ \text{J}$, which is $75\% = M/(m+M)$.  
> > *Stage 3, spring (energy):* the track is frictionless, so $\tfrac12 kx^2 = 4.41\ \text{J}$ gives $x = \sqrt{\dfrac{2(4.41)}{400}} \approx 0.15\ \text{m}$.  
> > Using energy straight from the ramp to the spring would give $x \approx 0.30\ \text{m}$, double the correct value, because it ignores the 13.2 J lost in stage 2.

---

### Retention Anchors

**Decision triggers**

- "Sticks," "embeds," or "catches" means a collision: use **momentum** for that stage.
- "Swings," "slides," "rises," or "compresses" with only gravity or springs doing work means **energy** for that stage.
- Always write the handoff quantity ($V$) first, then say which stage produces it and which consumes it.

**Invariants**

- Momentum is a vector, so check it axis by axis, and only where no outside force has a component on that axis.
- Mechanical energy is conserved only when outside forces do no work and nothing is converted to thermal energy.
- When a perfectly inelastic collision starts with one object at rest, the surviving fraction of kinetic energy is $\dfrac{m}{m+M}$.

**Error traps**

- Using $\tfrac12 mv^2$ of the bullet as the swing's energy. The impact has already dissipated most of it.
- Using the bullet's mass alone in the swing equations. After impact, the moving mass is $m+M$.
- Conserving momentum through the swing. Tension, an outside force, changes it.
- Skipping the justification. A law without a stated reason is a guess.
