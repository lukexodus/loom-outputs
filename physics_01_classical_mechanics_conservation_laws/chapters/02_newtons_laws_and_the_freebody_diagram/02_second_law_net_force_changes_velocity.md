## Second Law: Net Force Changes Velocity

### Advance Organizer

**Where this fits.** Chapter 2 is about the link between pushes and motion. Last unit (ch02.it01) gave you two tools. A *force* is a push or pull by a named agent. A *net force* is the vector sum of all the forces on an object, and if it is zero the velocity does not change.

**The problem this unit solves.** The first law only handles the case "net force is zero." Now the net force is *not* zero. How much does the velocity change, and in what direction?

**Refresher from earlier units.** Time-stepping (ch00.it07) means you rebuild motion by repeating *new = old + rate × Δt*. Circular motion (ch01.it06) showed that a constant-speed turn still has an acceleration pointing inward. We will reuse both.

**What you will build:** one rule that connects the push to the change in velocity, in numbers, step by step.

---

> [!question] Entry Prediction  
> A puck slides on slick ice at 2 m/s in the $+x$ direction. Looking down from above, you start a steady 1.0 N push in the $+y$ direction (sideways). The puck has mass 0.50 kg. Which happens?  
> (a) It immediately slides straight along $+y$.  
> (b) It keeps moving along $+x$ as if nothing happened.  
> (c) It keeps moving in $+x$ while also picking up speed in $+y$, so the path bends gradually.
>
> Commit to an answer before you scroll.

> [!check]- Answer & Why  
> **(c).** The push does not redirect the puck. It adds a little $+y$ velocity every second. The $+x$ velocity is untouched because nothing pushes in $x$. Early on the path is almost along $+x$, then it bends steadily toward $+y$. Answer (a) is a common intuition, but it assumes the puck "goes where it is pushed." The next sections show why that is wrong.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two carts, one push

Push an empty shopping cart for one second, then push a cart full of groceries with the same effort for one second. The empty cart ends up moving noticeably faster. The full cart changed its velocity less.

This gives the first new idea. **Mass** is a measure of how strongly an object resists changes in its velocity. A bigger mass means the same push produces a smaller change in velocity. We measure mass in kilograms (kg).

The second idea is a unit. We need a unit of force so we can write numbers like "2 N." One **newton** (N) is defined as the push that changes the velocity of a 1 kg object by 1 m/s every second:

$$
1\ \text{N} = 1\ \text{kg·m/s}^2
$$

Check it against the units you already know. Force divided by mass should give acceleration, and $\dfrac{\text{kg·m/s}^2}{\text{kg}} = \text{m/s}^2$. That is exactly the unit of acceleration, so the units are consistent.

#### Worked Example: the sideways push, traced step by step

**Setup.** The puck has mass $m = 0.50$ kg, starts at the origin, and has velocity $(2.0,\ 0)$ m/s. The only horizontal force is a steady 1.0 N push in $+y$. We look at horizontal motion only, from above. Up-and-down effects are handled in a later unit, so we do not model them here. We use time steps of $\Delta t = 1$ s.

**Step 1: find the acceleration, one component at a time.**

- $x$: the net force is 0, so $a_x = 0/0.50 = 0$ m/s².
- $y$: the net force is 1.0 N, so $a_y = 1.0/0.50 = 2.0$ m/s².

*Why:* each component of the push only changes the matching component of velocity, and the mass divides the push into an acceleration.

**Step 2: update the velocity.** Use *new = old + rate × Δt*, with acceleration as the rate. Each second, $v_y$ grows by $2.0 \times 1 = 2.0$ m/s.

**Step 3: update the position.** Use the average of the old and new velocity over the step (the trapezium area from earlier). This is exact when acceleration is constant.

| Time (s) | $v_x$ (m/s) | $v_y$ (m/s) | Δ$x$ (m) | Δ$y$ (m) | Position $(x,\ y)$ (m) |
| --- | --- | --- | --- | --- | --- |
| 0 | 2 | 0 | — | — | (0, 0) |
| 1 | 2 | 2 | 2 | $\frac{0+2}{2}=1$ | (2, 1) |
| 2 | 2 | 4 | 2 | $\frac{2+4}{2}=3$ | (4, 4) |
| 3 | 2 | 6 | 2 | $\frac{4+6}{2}=5$ | (6, 9) |

*Check:* the $y$ column should follow $\tfrac12 a_y t^2 = t^2$, which gives 1, 4, 9. It does.

(svg_diagram) Representational view: the path from the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300" role="img" aria-labelledby="pathTitle">  
 <title id="pathTitle">(svg_diagram) Puck path under a constant sideways push: the path bends gradually toward +y</title>  
 <line x1="40" y1="260" x2="330" y2="260" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="260" x2="40" y2="25" stroke="currentColor" stroke-width="1.5" />  
 <text x="335" y="275" font-size="12" fill="currentColor">x (m)</text>  
 <text x="46" y="28" font-size="12" fill="currentColor">y (m)</text>  
 <polyline points="40,260 85,254 130,236 175,206 220,164 265,110 310,44" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="40" cy="260" r="4" fill="currentColor" />  
 <circle cx="130" cy="236" r="4" fill="currentColor" />  
 <circle cx="220" cy="164" r="4" fill="currentColor" />  
 <circle cx="310" cy="44" r="4" fill="currentColor" />  
 <text x="50" y="280" font-size="11" fill="currentColor">t=0 s, v=(2, 0)</text>  
 <text x="140" y="256" font-size="11" fill="currentColor">t=1 s, v=(2, 2)</text>  
 <text x="232" y="180" font-size="11" fill="currentColor">t=2 s, v=(2, 4)</text>  
 <text x="300" y="38" font-size="11" text-anchor="end" fill="currentColor">t=3 s, v=(2, 6)</text>  
</svg>

*Reading the picture:* the direction of motion at each dot is the direction of its velocity. It tilts from 0° to about 45°, then 63°, then 72° above the $x$ axis ($\tan^{-1}(2/2)$, $\tan^{-1}(4/2)$, $\tan^{-1}(6/2)$). The force never changed direction. The *velocity* gradually turned toward it.

#### Abstract: the invariant rule

Every step above was the same two moves:

$$
\Sigma F_x = m\,a_x,\qquad \Sigma F_y = m\,a_y
$$

Here $\Sigma F$ ("sigma F") means the net force, the vector sum of every push on the object. Each component is handled separately. Equivalently, $a = \Sigma F / m$, so acceleration points the same way as the net force and shrinks as mass grows.

```mermaid
flowchart LR
  A["Net force ΣF (vector sum of pushes)"] -->|"divide by m"| B["Acceleration a"]
  B -->|"multiply by Δt"| C["Change in velocity Δv"]
  C -->|"v_new = v_old + Δv"| D["New velocity"]
  D -->|"average velocity × Δt"| E["New position"]
  E -->|"re-check pushes, repeat"| A
```

#### Faded Example 1: you fill in the key steps

A puck of mass $m = 2.0$ kg has velocity $(0,\ 3.0)$ m/s. A steady net force of $(4.0,\ 0)$ N acts on it, and $\Delta t = 1$ s.

> [!question]  
> Find the acceleration, then the velocity after 1 s and after 2 s.

> [!check]- Answer & Why  
> $a_x = 4.0/2.0 = 2.0$ m/s² and $a_y = 0/2.0 = 0$.  
> After 1 s: $v = (0 + 2.0,\ 3.0) = (2.0,\ 3.0)$ m/s.  
> After 2 s: $v = (4.0,\ 3.0)$ m/s.  
> The $y$ velocity never changes because there is no force in $y$. The puck was moving along $+y$, got a sideways push in $+x$, and its path bends. This is the same pattern as the worked example, with the roles of $x$ and $y$ swapped.

#### Faded Example 2: you set up the components

A puck of mass 1.0 kg is at rest. Agent A pushes it with $(6.0,\ 0)$ N. Agent B pushes it with 5.0 N at 53.1° above the $+x$ axis, so B's components are $(3.0,\ 4.0)$ N, because $\cos 53.1° = 0.6$ and $\sin 53.1° = 0.8$.

> [!question]  
> Find the net force, the acceleration, and the velocity after 2 s.

> [!check]- Answer & Why  
> Net force by components: $\Sigma F_x = 6.0 + 3.0 = 9.0$ N and $\Sigma F_y = 0 + 4.0 = 4.0$ N.  
> Acceleration: $a = (9.0,\ 4.0)/1.0 = (9.0,\ 4.0)$ m/s².  
> Velocity after 2 s: $(0,0) + (9.0,\ 4.0)\times 2 = (18,\ 8)$ m/s.  
> *Why add components first:* the rule uses the *net* force. Applying $F = ma$ to each push separately and then forgetting to combine them is the usual slip.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule has this shape

Think of the puck as a point carrying a velocity. A force gives it a small velocity change in every time step. A steady net force means the *same* $\Delta v$ every second. Mass sets the exchange rate: with $a = \Sigma F/m$, doubling the mass halves the velocity change per second for the same push.

The new velocity is the old velocity plus the change, so a force **modifies** velocity. It does not set it. The puck carries its old velocity forward and the force edits it step by step. That is why the path in the worked example bends gradually.

**Boundary conditions (when this model applies):**

- **Constant mass.** The form $\Sigma F = ma$ assumes the mass does not change during the motion.
- **Inertial frame.** It assumes a frame where Newton's first law holds, meaning a frame that is not itself accelerating.
- **Point particle.** It treats the object as a single point, as in the point-particle model from the kinematics chapter.

When any of these fails, the rule above gives wrong predictions.

#### Misconception 1: "Force is proportional to velocity"

**Predict.** Two 0.50 kg pucks get the same 1.0 N sideways push for 1 s. Puck P moves at 2 m/s and puck Q at 20 m/s along $+x$. Which one gets the bigger change in velocity?

> [!question]  
> Decide, then compute $\Delta v$ for each.

> [!check]- Answer & Why  
> **Refute.** Both have $a_y = 1.0/0.50 = 2.0$ m/s², so both get $\Delta v_y = 2.0$ m/s. The velocity *change* is identical.  
> Puck P ends at $(2,\ 2)$ m/s and Puck Q at $(20,\ 2)$ m/s. Q's path bends less *visibly*, but its sideways velocity gain is the same.  
> **Repair.** Force sets the *rate of change* of velocity, not the velocity. A steady net force adds the same $\Delta v$ each second at any speed. A moving object with zero net force keeps its velocity without any push (first law).

#### Misconception 2: "Objects always move in the direction of the net force"

**Predict.** You toss a ball straight up at 9.8 m/s. Ignore air. The only force is Earth's downward pull. Is the ball moving *down* during the first second?

> [!question]  
> Use "up is positive." The acceleration is $-9.8$ m/s². Compute the velocity at $t=0,\ 0.5,\ 1,\ 2$ s.

> [!check]- Answer & Why  
> $v = 9.8 - 9.8\,t$, giving $+9.8,\ +4.9,\ 0,\ -9.8$ m/s.  
> **Refute.** The force points down the entire time, yet the ball moves *up* for the first second. At $t = 0.5$ s the velocity is $+4.9$ m/s, upward, with a downward net force.  
> **Repair.** The net force sets the direction of the *change* in velocity (the acceleration), not the direction of motion. A downward $\Delta v$ added to an upward velocity first shrinks it, reaches zero at the top, and then makes it negative. At the top, $v = 0$ but the net force is still downward, because the velocity is still changing.

---

### Contrasting Cases

All cases use a 0.50 kg puck with velocity $(2,\ 0)$ m/s and a 1 s time step.

| Case | Net force (N) | $a$ (m/s²) | Velocity after 1 s (m/s) | What happened |
| --- | --- | --- | --- | --- |
| A: push along motion | (1.0, 0) | (2, 0) | (4, 0) | Speeds up, path stays straight |
| B: push against motion | (−1.0, 0) | (−2, 0) | (0, 0) | Slows to a stop (velocity can reach zero while force is nonzero) |
| C: push sideways | (0, 1.0) | (0, 2) | (2, 2) | Speed and direction both change; path bends |
| D: heavier puck, 2.0 kg, same sideways push | (0, 1.0) | (0, 0.5) | (2, 0.5) | Same push, smaller bend: more mass resists more |
| **Non-example E:** two equal opposite pushes | (1.0, 0) + (−1.0, 0) = (0, 0) | (0, 0) | (2, 0) | Pushes exist, but the *net* force is zero, so nothing changes. This is the first law |

**What varies, what stays fixed.** The direction of the net force relative to the velocity decides whether the puck speeds up (A), slows down (B), or bends (C). The mass decides how big the change is (C vs D). Case E shows that individual pushes do not change velocity unless their sum does.

*A tempting false rule* is "velocity = force × something," so that a force of 1.0 N would hold the puck at a fixed speed. Case A refutes it: the force of 1.0 N did not hold the speed fixed, it kept adding 2 m/s every second.

---

### Exit Check (Unassisted Production)

> [!question]  
> **1. Mechanism recall.** In your own words, what does a steady net force do to an object's velocity each second, and what does mass change about that?

> [!check]- Answer & Why  
> A steady net force adds the same change in velocity every second, namely $\Delta v = (\Sigma F/m)\,\Delta t$ in the direction of the net force. A larger mass divides the same force into a smaller acceleration, so the velocity changes more slowly. The velocity is edited step by step; it is never replaced by the force.

> [!question]  
> **2. Discrimination.** A ball tossed upward has just reached its highest point and is momentarily at rest (ignore air). Which is true at that instant?  
> (a) The net force is zero because the velocity is zero.  
> (b) The net force is downward and the acceleration is $-9.8$ m/s².  
> (c) The net force is upward because the ball was just moving up.

> [!check]- Answer & Why  
> **(b).** The net force depends on what is pushing or pulling right now, not on velocity. Earth's pull has not gone away, so the acceleration is still $-9.8$ m/s². Option (a) confuses "zero velocity" with "zero net force." Option (c) mixes up direction of motion with direction of force (Misconception 2).

> [!question]  
> **3. Novel transfer.** A 0.40 kg puck at the origin moves with velocity $(-3.0,\ 0)$ m/s. A steady net force of $(1.2,\ 1.6)$ N acts on it. Find its acceleration, its velocity after 1 s, and its position after 1 s. Is it moving in the direction of the force at $t = 1$ s?

> [!check]- Answer & Why  
> $a = (1.2/0.40,\ 1.6/0.40) = (3.0,\ 4.0)$ m/s².  
> Velocity at 1 s: $(-3.0 + 3.0,\ 0 + 4.0) = (0,\ 4.0)$ m/s.  
> Position: $\Delta x = \frac{-3.0 + 0}{2}\times 1 = -1.5$ m and $\Delta y = \frac{0 + 4.0}{2}\times 1 = 2.0$ m, so the puck is at $(-1.5,\ 2.0)$ m.  
> **No**, it is not moving in the force's direction. The force points up-right, but at $t=1$ s the puck is moving straight up. The force has only partly cancelled the leftward velocity so far. This is the same lesson as the rising ball.

> [!question]  
> **4. Spiral link (circular motion and time-stepping).** A 0.50 kg puck moves at a constant 4.0 m/s around a circle of radius 2.0 m. Using the inward acceleration $v^2/r$ from ch01.it06, what must the net force on it be, in size and direction? Why does that net force change the puck's *direction* without changing its *speed*?

> [!check]- Answer & Why  
> $a = v^2/r = 16/2.0 = 8.0$ m/s² toward the centre. Then $\Sigma F = ma = 0.50 \times 8.0 = 4.0$ N, directed toward the centre.  
> The net force points the same way as the acceleration, so it is sideways to the velocity at every instant. In each small time step, $\Delta v = a\,\Delta t$ is perpendicular to $v$. That turns the velocity without lengthening it, exactly like Case C but with the sideways push rotating as the puck moves. Which agents supply this 4.0 N is a question for later units. Here we only need the *net* to be 4.0 N inward.

---

### Retention Anchors

**Lean primitives**

- Mass $m$: resistance to velocity change (kg).
- $\Sigma F = ma$, applied one component at a time: $\Sigma F_x = ma_x$, $\Sigma F_y = ma_y$.
- 1 N = 1 kg·m/s².
- Boundary: constant mass, inertial frame, point particle.

**Causal edges**

- Net force → ÷ m → acceleration → × Δt → Δv → new velocity → new position → repeat.
- Net force along the velocity changes speed; net force across the velocity bends the path.
- Net force zero → Δv zero → velocity constant (first law as a special case).

**Refuted misconceptions**

- ~~Force is proportional to velocity.~~ A steady net force adds the same Δv each second at any speed.
- ~~Objects always move in the direction of the net force.~~ The force sets the direction of the *change* in velocity. A rising ball has a downward net force the whole time.

**Next:** ch02.it03 (Third Law: Pairs Act on Different Bodies).
