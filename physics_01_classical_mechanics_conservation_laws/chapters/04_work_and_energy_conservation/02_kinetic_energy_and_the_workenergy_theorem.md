## Kinetic Energy and the Work-Energy Theorem

### Advance Organizer

**Where you are.** In the last unit you calculated **work**: how much a force pushes *along* a movement. This unit answers the next question: **what does that work change?**

**Three tools you will reuse:**

- **Constant acceleration (ch01.it03):** from the v–t graph, $v_f^2 = v_i^2 + 2a\,\Delta x$, where $i$ means "initial" and $f$ means "final".
- **Second law (ch02.it02):** the net force changes velocity, $\Sigma F = ma$.
- **Work (ch04.it01):** work is (force component along the movement) × (displacement). It is positive if the force helps the motion, negative if it opposes it, and zero if it is sideways. Its unit is the **joule**: $1\text{ J} = 1\text{ N·m}$.

**Problem solved here.** You will be able to link forces and distances straight to speeds, without finding the time.

> [!question] Entry Prediction  
> A car moving at 10 m/s brakes and stops in 10 m. The same car, with the **same braking force**, is now moving at 20 m/s. How far does it need to stop: about 14 m, 20 m, 40 m or 80 m? Write down your choice and one reason.

> [!check]- Answer & Why  
> **40 m.** The car has twice as much speed to lose, so braking takes twice as long. Its average speed during that time is also twice as large. Twice the speed for twice the time gives **four times** the distance. If you chose 20 m, you probably counted only one of those two doublings.

### Concrete-to-Abstract Model

#### Concrete: trace the braking

Take a 1000 kg car with a 5000 N braking force. Forward is positive, so

$$
a = \frac{\Sigma F}{m} = \frac{-5000}{1000} = -5\text{ m/s}^2
$$

The car loses 5 m/s every second. Start at 20 m/s:

| Second | Speed change (m/s) | Average speed (m/s) | Distance (m) |
| --- | --- | --- | --- |
| 1st | 20 → 15 | 17.5 | 17.5 |
| 2nd | 15 → 10 | 12.5 | 12.5 |
| 3rd | 10 → 5 | 7.5 | 7.5 |
| 4th | 5 → 0 | 2.5 | 2.5 |
| **Total** | 20 → 0 |  | **40** |

The last two rows are exactly the stop from 10 m/s: **10 m**. Getting from 20 down to 10 m/s takes another **30 m**. Losing the "fast" 10 m/s costs three times the distance of losing the "slow" 10 m/s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 190" width="100%" role="img">  
<title>Stopping distances drawn to scale (svg_diagram)</title>  
<text x="10" y="18" font-size="13" fill="currentColor">Motion →     Braking force 5000 N ←     (svg_diagram)</text>  
<text x="10" y="67" font-size="12" fill="currentColor">Car A</text>  
<rect x="60" y="50" width="75" height="26" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="135" y="50" width="25" height="26" fill="`#4a90d9`" fill-opacity="0.6" stroke="currentColor" />  
<text x="60" y="44" font-size="12" fill="currentColor">10</text>  
<text x="128" y="44" font-size="12" fill="currentColor">5</text>  
<text x="155" y="44" font-size="12" fill="currentColor">0 m/s</text>  
<text x="205" y="67" font-size="12" fill="currentColor">total 10 m</text>  
<text x="10" y="135" font-size="12" fill="currentColor">Car B</text>  
<rect x="60" y="118" width="175" height="26" fill="`#e08a3c`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="235" y="118" width="125" height="26" fill="`#e08a3c`" fill-opacity="0.45" stroke="currentColor" />  
<rect x="360" y="118" width="75" height="26" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="435" y="118" width="25" height="26" fill="`#4a90d9`" fill-opacity="0.6" stroke="currentColor" />  
<text x="60" y="112" font-size="12" fill="currentColor">20</text>  
<text x="228" y="112" font-size="12" fill="currentColor">15</text>  
<text x="353" y="112" font-size="12" fill="currentColor">10</text>  
<text x="431" y="112" font-size="12" fill="currentColor">5</text>  
<text x="456" y="112" font-size="12" fill="currentColor">0</text>  
<text x="225" y="170" font-size="12" fill="currentColor">total 40 m</text>  
</svg>

#### Representational: why speed appears squared

For constant acceleration, distance is average speed × time, and $a\,\Delta t$ is the change in velocity. So:

$$
a\,\Delta x = a \cdot \frac{v_i+v_f}{2}\,\Delta t = (v_f - v_i)\cdot\frac{v_i+v_f}{2} = \frac{v_f^2 - v_i^2}{2}
$$

(When you expand the brackets, the two mixed terms cancel.) The **½ comes from averaging** the start and end velocities.

Now multiply both sides by $m$, and replace $ma$ with $\Sigma F$:

$$
\underbrace{\Sigma F\,\Delta x}_{\text{net work}} = \underbrace{\tfrac12 m v_f^2 - \tfrac12 m v_i^2}_{\text{change in something about motion}}
$$

#### Abstract: name the quantity

The quantity $\tfrac12 mv^2$ is called **kinetic energy**, $K$. "Kinetic" means "due to motion".

$$
K = \tfrac12 mv^2 \qquad\qquad W_{\text{net}} = \Delta K = K_f - K_i
$$

The second statement is the **work-energy theorem**. $W_{\text{net}}$, the **net work**, is the sum of the work done by *every* force on the object.

**Unit check:** $\text{kg}\cdot(\text{m/s})^2 = (\text{kg·m/s}^2)\cdot\text{m} = \text{N·m} = \text{J}$.

**Check against the car:** at 10 m/s, $K = 50{,}000$ J and the brakes do $-5000 \times 10 = -50{,}000$ J of work. At 20 m/s, $K = 200{,}000$ J, so removing it takes 40 m.

#### Does it survive changing forces and curves?

**Changing force:** cut the path into thin strips, each with a nearly constant force. Each strip's net work equals its own $\Delta K$. When you add them, each strip's final $K$ cancels the next strip's initial $K$:

$$
(K_1-K_i) + (K_2-K_1) + (K_f-K_2) = K_f - K_i
$$

So $W_{\text{net}}$ is the signed area under the net-force-versus-position graph.

**Two dimensions (constant force):** apply the result to each axis, then add:

$$
F_x\Delta x + F_y\Delta y = \tfrac12 m\,(v_{xf}^2+v_{yf}^2) - \tfrac12 m\,(v_{xi}^2+v_{yi}^2)
$$

The left side is the dot product $\vec F\cdot\Delta\vec r$, where $\vec F$ is the net force and $\Delta\vec r$ is the displacement. On the right, Pythagoras gives $v_x^2+v_y^2 = v^2$. The result is again $\Delta K$. Curved paths can be handled with thin strips too.

```mermaid
flowchart TD
    A["All forces on the particle"] --> B["Net force"]
    B --> C["Component along the motion"]
    B --> D["Component sideways to the motion"]
    C -->|"times distance, summed with sign"| E["Net work"]
    E --> F["Change in kinetic energy"]
    F --> G["Speed rises or falls"]
    D --> H["Direction turns, kinetic energy unchanged"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: pulling a crate

A 10 kg crate is already sliding at 2.0 m/s. A rope pulls it with 50 N at 37° above the floor for 5.0 m. The kinetic friction coefficient is $\mu_k = 0.25$. Use $g = 9.8$ m/s², $\cos37^\circ \approx 0.80$ and $\sin37^\circ \approx 0.60$. **Find the final speed.**

**Step 1: split the rope force.** Only the along-floor part does work, but the upward part still matters for friction.

$$
T_x = 50(0.80) = 40\text{ N}, \qquad T_y = 50(0.60) = 30\text{ N}
$$

**Step 2: solve for the normal force.** There is no vertical acceleration, so $N + 30 - (10)(9.8) = 0$, giving $N = 68$ N. Notice that $N$ is **not** $mg = 98$ N, because the rope carries part of the weight.

**Step 3: find friction.** $f_k = \mu_k N = 0.25 \times 68 = 17$ N, backwards.

**Step 4: add the work from each force.**

| Force | Work over 5.0 m | Why |
| --- | --- | --- |
| Rope | $+40 \times 5.0 = +200$ J | helps the motion |
| Friction | $-17 \times 5.0 = -85$ J | opposes it |
| Normal force | 0 | perpendicular |
| Weight | 0 | perpendicular |
| **Net** | **+115 J** |  |

**Step 5: apply the theorem.** $K_i = \tfrac12(10)(2.0)^2 = 20$ J, so $K_f = 20 + 115 = 135$ J.

$$
v_f = \sqrt{\frac{2K_f}{m}} = \sqrt{\frac{2(135)}{10}} = \sqrt{27} \approx 5.2\text{ m/s}
$$

#### Faded example: you finish it

> [!question] Sliding down a ramp  
> A 4.0 kg box slides 3.0 m **down** a 37° ramp. It starts at 1.0 m/s and $\mu_k = 0.25$.
>
> - **Given:** the weight is 39.2 N. Its component down the ramp is $39.2 \times 0.60 = 23.52$ N.
> - **Given:** $K_i = \tfrac12(4.0)(1.0)^2 = 2.0$ J.
> - **You:** find (a) $N$, (b) $f_k$, (c) $W_{\text{net}}$, (d) $v_f$.

> [!check]- Answer & Why  
> (a) $N = 39.2 \times 0.80 = 31.36$ N, because there is no acceleration perpendicular to the ramp.  
> (b) $f_k = 0.25 \times 31.36 = 7.84$ N, pointing up the ramp because the box slides down.  
> (c) $W_{\text{net}} = (23.52 - 7.84)(3.0) = 47.04$ J. The normal force does no work.  
> (d) $K_f = 2.0 + 47.04 = 49.04$ J, so $v_f = \sqrt{2(49.04)/4.0} \approx 5.0$ m/s.
>
> Add the work to $K_i$, not to the initial speed. Speeds do not add this way.

#### Misconception repair

**✗ "Doubling the speed doubles the kinetic energy."**  
If that were true, the same brakes would need only twice the distance. The trace shows 10 m against 40 m. Since $K$ depends on $v^2$, **2× speed means 4× K**, and **3× speed means 9× K**.

**✗ "Kinetic energy points in the direction of motion."**  
Slide a 2.0 kg puck at 3.0 m/s east: $K = 9.0$ J. Slide it at 3.0 m/s west: $K = \tfrac12(2.0)(-3.0)^2 = 9.0$ J. It is the same, not −9.0 J. Kinetic energy is a **scalar** (a size only, with no direction), and because $m > 0$ and $v^2 \ge 0$, **it is never negative**.

Keep the two signs separate:

| Quantity | Can be negative? | Meaning of a negative value |
| --- | --- | --- |
| $K$ | No | (not possible) |
| $\Delta K$ | Yes | the object slowed down |
| $W_{\text{net}}$ | Yes | the net force opposed the motion overall |

Kinetic energy is also **not a force**. A puck gliding on frictionless ice keeps its $K$ with no forward force at all.

### Exit Check (Production & Transfer)

Try all three without looking back.

> [!question] 1. Explain the cause  
> Without using $\tfrac12mv^2$, explain to a friend why tripling a car's speed makes the braking distance nine times as long, for the same braking force.

> [!check]- Answer & Why  
> The same force gives the same deceleration. Three times the speed therefore takes three times as long to remove. The average speed while braking is also three times as large. Distance is average speed × time, so it grows by $3 \times 3 = 9$. This covers braking distance only, not the distance travelled while the driver is still reacting.

> [!question] 2. A new situation  
> A 2.0 kg puck slides **west** at 3.0 m/s on frictionless ice. A steady 6.0 N **eastward** force starts to act and never stops.  
> (a) How far west does the puck go before it is momentarily at rest?  
> (b) What is its speed when it gets back to where the force started?  
> (c) What is its speed 4.5 m east of that point?

> [!check]- Answer & Why  
> $K_i = \tfrac12(2.0)(3.0)^2 = 9.0$ J.  
> (a) The force opposes the westward motion, so $-6.0d = 0 - 9.0$, giving $d = 1.5$ m.  
> (b) The work is −9.0 J going out and +9.0 J coming back, so the net work is zero. $K = 9.0$ J and the speed is **3.0 m/s**, now eastward. The velocity has reversed, but $K$ has not changed.  
> (c) Only the displacement from start to finish matters for this *constant* force: $W_{\text{net}} = 6.0 \times 4.5 = 27$ J. So $K = 36$ J and $v = 6.0$ m/s. That is twice the speed and four times the $K$.

> [!question] 3. Where the simple model stops  
> A skater stands still, pushes off a wall and glides away. The point where her hand touches the wall does not move. Did the wall's force do work on her hand? Where did her kinetic energy come from?

> [!check]- Answer & Why  
> The wall's force did **no work** at the contact point, because that point had no displacement. It did provide the net force that accelerated her. Her kinetic energy came from **internal energy**, meaning energy stored inside her body and released by her muscles.
>
> She changes shape as she pushes, so she cannot be treated as a single particle for work. Writing "wall force × distance her body moved" can give the right change in the motion of her centre, but that product is not work actually delivered by the wall.

### Retention Anchors

**Core primitives**

- $K = \tfrac12mv^2$: a scalar, never negative, measured in joules.
- $W_{\text{net}}$: the signed sum of the work done by all forces.
- $W_{\text{net}} = \Delta K$.

**Causal edges**

- Net force along the motion → speed increases → $K$ increases.
- Net force against the motion → speed decreases → $K$ decreases.
- Net force only sideways → direction changes → $K$ stays the same.
- Same stopping force → stopping distance ∝ $v^2$ (∝ means "is proportional to").

**Boundary conditions**

- The theorem is exact for a **particle** in Newton's mechanics, using an inertial frame. It is an excellent model for a rigid object that slides without turning.
- **Self-propelled or deforming bodies** (a skater, a car with its engine, clay hitting a wall) also convert internal energy. Do not assume each external force's work accounts for the whole change.
- The value of $K$ depends on the **reference frame**: a seated train passenger has $K = 0$ relative to the train, but not relative to the ground.
- At speeds close to the speed of light, $\tfrac12mv^2$ is no longer accurate.

**One-line rebuild:** start with $\Sigma F = ma$, multiply by distance, use average velocity, and $\tfrac12mv^2$ appears.
