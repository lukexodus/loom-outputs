## Conservation of Angular Momentum

### Advance Organizer

**Goal.** By the end of this unit you can:

- choose an axis about which the unknown outside forces have no twisting effect,
- use "angular momentum before = angular momentum after" to find a new spin rate, and
- account for what happens to kinetic energy ($K$).

**Concrete starting point.** Sit on a swivel chair with a heavy book in each outstretched hand and get someone to spin you. Pull the books into your chest and you spin faster. Push them out and you slow down. Nobody touched you in between, so the speed-up came from rearranging your own mass.

**Prerequisites in one line each.**

- *ch04.it05:* friction turns ordered kinetic energy into thermal energy, and an energy ledger must account for it.
- *ch07.it01:* a spinning rigid body has kinetic energy $K = \tfrac12 I\omega^2$, where $I = \sum m r^2$ is its moment of inertia about the axis.
- *ch07.it02:* a rigid body has angular momentum $L = I\omega$, a moving point mass has $L = $ momentum × perpendicular distance, and an outside torque changes $L$ at the rate $\tau = \Delta L/\Delta t$.

**When this procedure applies.**

- The scene has rotation, and something is unknown (a hinge force, an axle force, a skater's muscle forces) that you do not want to solve for.
- The question asks for a spin rate before or after something changes: mass moves in or out, a lump sticks on, or a projectile hits a pivoted body.

**Concepts introduced (three).**

1. Zero outside torque about a chosen axis.
2. Changing $I$ changes $\omega$.
3. Rotational collisions about a pivot.

---

> [!question] Entry Prediction  
> A skater on frictionless ice spins at $\omega_i = 2.0\ \text{rad/s}$ with arms out, where her moment of inertia is $I_i = 4.0\ \text{kg·m}^2$. She pulls her arms in, so $I_f = 1.0\ \text{kg·m}^2$.
>
> Two friends predict her new spin rate:
>
> - **Ana:** "Energy is conserved, so $K$ stays the same."
> - **Ben:** "The spin quantity $I\omega$ stays the same."
>
> Predict $\omega_f$ under each rule. Which prediction makes $K$ larger, and by how much?

> [!check]- Answer & Why
>
> - **Ana's rule** ($K$ constant): $\tfrac12(4.0)(2.0)^2 = \tfrac12(1.0)\omega_f^2$ gives $\omega_f = 4.0\ \text{rad/s}$.
> - **Ben's rule** ($I\omega$ constant): $(4.0)(2.0) = (1.0)\omega_f$ gives $\omega_f = 8.0\ \text{rad/s}$.
>
> Real skaters reach Ben's number. Under Ben's rule, $K_i = \tfrac12(4.0)(2.0)^2 = 8.0\ \text{J}$ and $K_f = \tfrac12(1.0)(8.0)^2 = 32\ \text{J}$, so kinetic energy quadruples. That is only possible because her arm muscles feed energy in. Ana's "$K$ is conserved" is wrong here because the body is not an isolated, passive system. Ben's rule holds because nothing outside twists her.

---

### Conceptual Why + Worked Example

#### Why $L$ stays fixed

From ch07.it02, an outside torque changes angular momentum at the rate $\tau_{\text{ext}} = \Delta L/\Delta t$. If $\tau_{\text{ext}} = 0$ about an axis, then $\Delta L = 0$ about that axis. Forces *between parts* of the system do not count as outside. Each such force has an equal and opposite partner (the third-law pair you met in ch05.it02), so their twisting effects cancel in the total, just as internal pushes cancel in total momentum. This unit assumes the usual case where the pair forces act along the line joining the two parts.

A force has **zero torque about an axis** in two situations:

- its line of action passes through the axis, so the lever arm is zero (a hinge force, taking the axis through the hinge), or
- it points parallel to the axis.

In the 2D vector picture, a particle at position $(x, y)$ with momentum $(p_x, p_y)$ has

$$
L = x\,p_y - y\,p_x,
$$

which is the signed area of the parallelogram built from the position arrow and the momentum arrow. It equals momentum × perpendicular distance. Counterclockwise is positive.

#### The procedure

```mermaid
flowchart TD
  A["1. Name the system: everything that moves in the event"] --> B["2. List outside forces; mark any with unknown size"]
  B --> C["3. Put the axis where the unknown force acts, so its lever arm is zero"]
  C --> D{"Net outside torque about this axis ~ 0 during the event?"}
  D -- "yes" --> E["4. Write L_before = L_after about that axis"]
  D -- "no" --> F["Change the axis, or L is not conserved. Stop."]
  E --> G["5. Evaluate L: I times omega for rigid pieces, x*p_y - y*p_x for particles"]
  G --> H["6. Solve for omega, then check K = L squared over 2I"]
```

---

#### Worked Example A: the skater, step by step

**Step 1: System.** The skater's whole body.

**Step 2: Outside forces.** Gravity and the ice's normal force, both vertical. Friction is negligible. Her arm and leg muscle forces are internal.

**Step 3: Axis.** Take the vertical line through her spine. Gravity and the normal force both run parallel to it, so their torque about it is zero. The net outside torque is zero.

**Step 4: Conserve.**

$$
L_i = I_i\omega_i = (4.0)(2.0) = 8.0\ \text{kg·m}^2/\text{s}.
$$

*Why this works:* she changes $I$, but $\Delta L = 0$.

**Step 5: Solve.**

$$
\omega_f = \frac{L}{I_f} = \frac{8.0}{1.0} = 8.0\ \text{rad/s}.
$$

**Step 6: Energy ledger.** Substitute $\omega = L/I$ into $K = \tfrac12 I\omega^2$:

$$
K = \frac{L^2}{2I}.
$$

With $L$ fixed, shrinking $I$ by a factor of 4 raises $K$ by a factor of 4.

|  | $I$ (kg·m²) | $\omega$ (rad/s) | $L = I\omega$ | $K = L^2/2I$ |
| --- | --- | --- | --- | --- |
| Arms out | 4.0 | 2.0 | 8.0 | 8.0 J |
| Arms in | 1.0 | 8.0 | 8.0 | 32 J |
| Change |  |  | 0 | **+24 J** |

The extra 24 J comes from her muscles, which pull the hands and arms inward while they are still circling. Chemical energy in her body pays for it. Spinning faster is not free.

---

### Worked Example B: clay hits a hinged rod

**Situation (top view).** A uniform rod of mass $M = 2.0\ \text{kg}$ and length $\ell = 1.2\ \text{m}$ lies on a frictionless horizontal table. One end is pinned by a hinge, and the rod can swing freely about it. A clay ball ($m = 0.30\ \text{kg}$) moves at $v = 5.0\ \text{m/s}$, perpendicular to the rod, and sticks to the free end. The rod's moment of inertia about the hinge is given as $I_{\text{rod}} = \tfrac13 M\ell^2 = 0.96\ \text{kg·m}^2$ (this comes from summing $mr^2$ over thin strips).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img" aria-labelledby="t1" style="max-width:100%;height:auto">  
<title id="t1">Top view of clay hitting the free end of a hinged rod (svg_diagram)</title>  
<rect x="60" y="104" width="400" height="12" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="60" cy="110" r="7" fill="currentColor" />  
<text x="20" y="145" font-size="13" fill="currentColor">hinge</text>  
<text x="20" y="162" font-size="11" fill="currentColor">(unknown force,</text>  
<text x="20" y="176" font-size="11" fill="currentColor">lever arm 0)</text>  
<circle cx="460" cy="190" r="9" fill="currentColor" />  
<line x1="460" y1="178" x2="460" y2="128" stroke="currentColor" stroke-width="2" />  
<polygon points="460,122 454,134 466,134" fill="currentColor" />  
<text x="474" y="160" font-size="13" fill="currentColor">clay, v = 5.0 m/s (+y)</text>  
<line x1="60" y1="84" x2="460" y2="84" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<text x="200" y="76" font-size="13" fill="currentColor">perpendicular distance d = 1.2 m</text>  
<text x="60" y="30" font-size="12" fill="currentColor">Axis through the hinge. L_clay = x·p_y − y·p_x = (1.2)(1.5) − 0 = +1.8 (counterclockwise)</text>  
</svg>

**Step 1: System.** Rod + clay.

**Step 2: Outside forces.** The table's normal force and gravity cancel and are vertical. The **hinge force** is large and unknown during the hit.

**Step 3: Axis.** Take it through the hinge. The hinge force acts *at* the axis, so its lever arm is zero. The impact is very brief (a tiny $\Delta t$), so any finite torque from other forces adds a negligible $\Delta L$. Conserve $L$ about the hinge.

**Step 4: $L$ before** (only the clay moves):

$$
L_i = m v d = (0.30)(5.0)(1.2) = 1.8\ \text{kg·m}^2/\text{s}.
$$

**Step 5: $L$ after** (rod and clay turn together at $\omega_f$):

$$
I_f = I_{\text{rod}} + m\ell^2 = 0.96 + 0.30(1.2)^2 = 0.96 + 0.432 = 1.392\ \text{kg·m}^2,
$$

$$
\omega_f = \frac{1.8}{1.392} \approx 1.29\ \text{rad/s}.
$$

**Step 6: Energy ledger.** Before the hit, $K_i = \tfrac12(0.30)(5.0)^2 = 3.75\ \text{J}$. After, $K_f = \tfrac12 L\omega_f = \tfrac12(1.8)(1.293) \approx 1.16\ \text{J}$. About 2.6 J (69%) became thermal energy and deformation in the clay. This is the same kind of loss you saw in sticking collisions in ch05.it06.

---

### The momentum trap

Does ordinary momentum survive too? Check it.

|  | Calculation | $p$ (kg·m/s) |
| --- | --- | --- |
| Before | clay: $0.30 \times 5.0$ | 1.50 |
| After, rod | CM speed $= \omega(0.6) = 0.776$ m/s; $2.0 \times 0.776$ | 1.55 |
| After, clay | speed $= \omega(1.2) = 1.55$ m/s; $0.30 \times 1.55$ | 0.47 |
| After, total |  | **2.02** |

Total momentum *rose* by about 0.52 kg·m/s. The hinge pushed the rod forward during the hit. $L$ about the hinge is conserved because that push has no lever arm about the hinge. $p$ is not conserved because the hinge force is an outside force.

> **Misconception refuted.** "If $L$ is conserved, then $p$ must be too." These are separate laws with separate conditions. $L$ about an axis needs zero outside *torque* about that axis. $p$ needs zero outside *force*. A pivot can satisfy the first while breaking the second.

---

### Faded Example

> [!question] Faded Example: clay dropped on a turntable  
> A turntable (disc) has $I_T = 1.5\ \text{kg·m}^2$ and spins at $\omega_i = 4.0\ \text{rad/s}$ on a frictionless axle. A lump of clay, $m = 0.50\ \text{kg}$, is dropped straight down from rest onto the rim, $R = 0.60\ \text{m}$ from the axis. It sticks.
>
> **Given for you:**
>
> - *Step 1–2 (done):* System is turntable + clay. The axle force acts on the axis and gravity is vertical.
> - *Step 3 (done):* Take the vertical axis through the axle. Net outside torque is zero.
> - *Step 4 (done):* $L_i = I_T\omega_i = (1.5)(4.0) = 6.0\ \text{kg·m}^2/\text{s}$.
>
> **Your turn:**  
> (a) Why does the falling clay contribute nothing to $L_i$?  
> (b) Find $I_f$ and $\omega_f$.  
> (c) Find $K_i$, $K_f$, and the percentage of $K$ lost. Where does it go?

> [!check]- Answer & Why  
> **(a)** The clay's velocity is vertical, parallel to the axis. Its position arrow from the axis and its momentum arrow, viewed from above, span zero area, so $x\,p_y - y\,p_x = 0$. It has no tendency to circle.
>
> **(b)** $I_{\text{clay}} = mR^2 = 0.50(0.60)^2 = 0.18$, so $I_f = 1.5 + 0.18 = 1.68\ \text{kg·m}^2$. Then $\omega_f = L/I_f = 6.0/1.68 \approx 3.57\ \text{rad/s}$. Adding mass at the rim raises $I$, so $\omega$ drops.
>
> **(c)** $K_i = \tfrac12(1.5)(4.0)^2 = 12.0\ \text{J}$. $K_f = \tfrac12 L\omega_f = \tfrac12(6.0)(3.57) \approx 10.7\ \text{J}$. The loss is about 1.3 J, roughly 11%. Sticking is a friction process: the clay slides against the moving disc until it matches its speed, and that sliding warms both. Check: $K_f/K_i = I_T/I_f = 1.5/1.68 \approx 0.89$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Axle or hinge has real friction | A frictional torque acts about the axis, so $L$ is not conserved | Include that torque, or treat only the brief collision |
| Axis chosen *away* from the hinge (e.g. the rod's centre) | The hinge force now has a lever arm, so there is outside torque and $L$ changes | Move the axis to the hinge |
| Someone pushes off the ground or a wall (a skater's blade digging in, a hand on a post) | An outside torque is applied | $L$ is not conserved for that system |
| Long swing after the hit | Gravity's torque over a long time changes $L$ | Conservation covers only the brief impact; the swing is a separate matter, taken up when ch07.it04 compares the three ledgers |
| "$K$ is the same before and after" | Not true for sticking collisions or internal energy sources | Do the $K = L^2/2I$ ledger and name the source or sink |
| Mixed sign conventions | The clay's $L$ is counted positive while the rod's is negative | Pick counterclockwise positive and keep it |

**Scope in this unit.** All rotation here is about a single fixed axis seen from above, so $L$ is a signed number rather than a full 3D arrow.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> The rod from Example B is now $M = 1.5\ \text{kg}$, $\ell = 1.2\ \text{m}$, hinged at one end, so $I_{\text{rod}} = \tfrac13 M\ell^2$. A clay ball, $m = 0.20\ \text{kg}$ at $v = 6.0\ \text{m/s}$, strikes perpendicular to the rod at $0.80\ \text{m}$ from the hinge and sticks.
>
> (a) Find $\omega_f$.  
> (b) How much kinetic energy is lost?  
> (c) Calculate the total momentum before and after the hit. What does the comparison say about the hinge force during the impact?

> [!check]- Answer & Why  
> **(a)** Axis at the hinge, so the hinge force has zero lever arm. $L_i = mvd = 0.20(6.0)(0.80) = 0.96$. $I_{\text{rod}} = \tfrac13(1.5)(1.44) = 0.72$ and $I_{\text{clay}} = 0.20(0.80)^2 = 0.128$, so $I_f = 0.848\ \text{kg·m}^2$. Then $\omega_f = 0.96/0.848 \approx 1.13\ \text{rad/s}$.
>
> **(b)** $K_i = \tfrac12(0.20)(6.0)^2 = 3.6\ \text{J}$. $K_f = \tfrac12 L\omega_f = \tfrac12(0.96)(1.132) \approx 0.54\ \text{J}$. Loss $\approx 3.06\ \text{J}$ (85%).
>
> **(c)** $p_i = 0.20(6.0) = 1.20$. After the hit, the rod's CM moves at $\omega(0.60)$ and the clay at $\omega(0.80)$, so $p_f = 1.132\,(1.5 \times 0.60 + 0.20 \times 0.80) = 1.132 \times 1.06 = 1.20$. The momenta match, so the hinge delivered **no impulse**. This is not a coincidence: $0.80\ \text{m}$ is exactly two-thirds of the rod's length. Striking at that point makes the hinge's push vanish. Struck farther out (as in Example B, at the free end), the hinge must push forward. This also shows that zero hinge impulse is a special result, while $L$ conservation about the hinge holds for *any* strike point.

> [!question] Transfer: a person walks inward  
> A turntable with $I_T = 200\ \text{kg·m}^2$ turns freely on a frictionless axle at $\omega_i = 0.50\ \text{rad/s}$. A 50 kg person stands at the rim, $R = 2.0\ \text{m}$ from the axis (treat her as a point mass). She walks slowly to the exact centre.
>
> (a) Find the final $\omega$.  
> (b) Find the change in the system's kinetic energy.  
> (c) Where does the energy come from, and why can't you use "momentum conserved" for the person alone?

> [!check]- Answer & Why  
> **(a)** System = person + turntable. The axle force acts on the axis and gravity and the normal force are vertical, so $\tau_{\text{ext}} = 0$ about the axle. Her foot forces on the turntable are an internal pair. $I_i = 200 + 50(2.0)^2 = 400\ \text{kg·m}^2$, so $L = 400(0.50) = 200$. At the centre her $I = 0$, so $I_f = 200$ and $\omega_f = 200/200 = 1.0\ \text{rad/s}$.
>
> **(b)** $K_i = \tfrac12(400)(0.50)^2 = 50\ \text{J}$ and $K_f = \tfrac12(200)(1.0)^2 = 100\ \text{J}$. So $\Delta K = +50\ \text{J}$.
>
> **(c)** The energy comes from her muscles, as with the skater: the same $L^2/2I$ rise from a smaller $I$. The person alone is not a closed system. The turntable pushes on her with friction at her feet, so her own angular momentum changes while the *pair's* total stays fixed.

---

### Retention Anchors

**Decision triggers (when to reach for this procedure):**

- A hinge, axle, or pivot exerts an unknown force: put the axis there.
- Mass moves in or out while spinning with no outside twisting: use $L = I\omega$, fixed.
- A lump sticks to, or a projectile hits, a rotating or pivoted body: conserve $L$ about the pivot, then run the $K$ ledger.

**Invariants:**

- $L_i = L_f$ about the *same* axis, and only if the net outside torque about it is zero.
- $K = \dfrac{L^2}{2I} = \tfrac12 L\omega$, so $K$ rises when $I$ falls at fixed $L$.
- A pivot can leave $L$ conserved while changing $p$.

**Common error traps:**

1. Treating "$K$ stays constant" as the spin rule for a skater or turntable. $L$ is the conserved quantity, and $K$ changes.
2. Assuming $p$ must be conserved because $L$ is. A hinge push breaks it.
3. Choosing the axis at the centre of mass when the hinge force is unknown, which makes the hinge torque appear.
4. Forgetting the clay's own $m\ell^2$ when computing $I_f$.
5. Counting a vertically falling object as having angular momentum about a vertical axis. It has none.
6. Applying conservation across a long swing, where gravity's torque matters.

**Next:** ch07.it04 places energy, momentum, and angular momentum side by side and asks which ledger answers which question.
