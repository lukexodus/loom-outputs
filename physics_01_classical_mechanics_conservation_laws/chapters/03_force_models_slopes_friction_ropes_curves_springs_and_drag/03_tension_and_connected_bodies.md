## Tension and Connected Bodies

### Advance Organizer

**Goal.** Solve problems where two or more objects are joined by a rope: a block dragged along a table by a hanging weight, or two weights over a pulley. You will draw **one free-body diagram per object**, link the diagrams with two facts about the rope, and solve the pair of equations together.

**You already have:**

- $\Sigma F = ma$ applied component by component (ch02), including weight $mg$ and the normal force $N$ solved from $\Sigma F = ma$ (ch02.it05 refresher: $N$ is whatever the surface must push with so the object does not accelerate into it, and it equals $mg$ only in special cases).
- Solving **two linked equations** by substitution or adding (ch00.it02 refresher: use one equation to remove an unknown from the other).
- The third law: the two forces of an interaction pair act on **different bodies** (ch02.it03).

**Use this procedure when** two or more bodies are connected by a rope and you must find an acceleration or a rope force. It does not apply as-is when the rope goes slack or is heavy (see Boundary Conditions).

**New ideas (three):** tension as a rope's pull along itself; the ideal rope and pulley assumptions; shared acceleration linking two diagrams.

---

> [!question] Entry Prediction  
> A 4 kg block sits on a **frictionless** table. A light rope runs from the block over a frictionless pulley at the table's edge to a hanging 1 kg mass. Released from rest, the hanging mass speeds up downward. Its weight is $mg = 1 \times 9.8 = 9.8\ \text{N}$.
>
> Is the rope's tension $T$ **larger than, equal to, or smaller than** 9.8 N? Argue using only the hanging mass's diagram, before computing anything.

> [!check]- Answer & Why  
> **Smaller than 9.8 N.** The hanging mass has two forces on it: weight $mg$ down and the rope's pull $T$ up. It accelerates downward, so the net force is downward and $mg - T > 0$, which means $T < mg$. If $T$ were equal to 9.8 N, the forces would cancel and the mass could only hover or move at constant velocity. The solved value below is $T = 7.84\ \text{N}$.

---

### Conceptual Why + Worked Example

#### What tension is

**Tension** is the pull a rope exerts along its own length on whatever is attached to it. Imagine cutting the rope anywhere and clamping a force meter into the gap: the number it reads is the tension at that spot.

Three facts about tension, each tied to a named agent (the rope):

- It pulls **along the rope and away from the object**. A rope can pull but cannot push.
- The rope pulls on the block, and the block pulls back on the rope with an equal and opposite force. That is a third-law pair, and the two forces act on different bodies. The block's diagram contains only the rope's pull on it.
- The tension is **one number per rope segment**, not one number per end.

**Misconception check: "two people pulling with 100 N each make 200 N of tension."**  
Tie one end of the rope to a wall and pull the other end with 100 N. The rope is at rest, so the wall must pull back with 100 N, and a force meter in the middle reads **100 N**. Now swap the wall for a second person who pulls with 100 N. The rope's end feels exactly the same 100 N pull, so the tension is **still 100 N**. A second pull does not add; it takes over the wall's job.

#### The two ideal-rope assumptions that link the diagrams

| Assumption | What it means | What it buys you |
| --- | --- | --- |
| **Massless rope, massless frictionless pulley** | The rope and pulley have negligible mass, and the pulley only redirects the rope | **Same $T$ at both ends.** Take a piece of massless rope: $\Sigma F = m a = 0 \times a = 0$, so the two end forces must be equal in size however fast it accelerates. |
| **Rope does not stretch (and stays taut)** | The rope's length is fixed | **Same acceleration magnitude** for both bodies. If one moves 1 m along the rope, so does the other. |

Notice the first row is about the rope's mass, not the third law. The equal tensions at the two ends come from the rope being massless.

```mermaid
flowchart TD
  R["Ideal rope + pulley"] -->|"same T at both ends"| B1["Block diagram: sum of F = m1 a"]
  R -->|"same T at both ends"| B2["Hanger diagram: sum of F = m2 a"]
  R -->|"no stretch: same a"| B1
  R -->|"no stretch: same a"| B2
  B1 --> S["Two equations, two unknowns: T and a"]
  B2 --> S
  S --> X["Substitute or add: find a, then T"]
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Table-and-hanger setup with one free-body diagram per body" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Table-and-hanger setup and its two free-body diagrams (svg_diagram)</title>  
 <g stroke="currentColor" fill="none" stroke-width="2">  
 <rect x="20" y="100" width="220" height="16" />  
 <rect x="70" y="60" width="60" height="40" />  
 <circle cx="250" cy="92" r="12" />  
 <path d="M130,80 L250,80 A12,12 0 0 1 262,92 L262,165" />  
 <rect x="242" y="165" width="40" height="40" />  
 </g>  
 <g fill="currentColor">  
 <text x="78" y="85">m₁ = 4 kg</text>  
 <text x="288" y="190">m₂ = 1 kg</text>  
 <text x="95" y="140">frictionless table</text>  
 <text x="150" y="70">rope</text>  
 </g>  
 <g stroke="currentColor" fill="none" stroke-width="2" marker-end="url(#ah)">  
 <line x1="400" y1="90" x2="400" y2="35" />  
 <line x1="400" y1="90" x2="400" y2="150" />  
 <line x1="400" y1="90" x2="465" y2="90" />  
 <line x1="560" y1="90" x2="560" y2="35" />  
 <line x1="560" y1="90" x2="560" y2="150" />  
 </g>  
 <g fill="currentColor">  
 <circle cx="400" cy="90" r="4" />  
 <circle cx="560" cy="90" r="4" />  
 <text x="408" y="42">N</text>  
 <text x="408" y="148">m₁g</text>  
 <text x="470" y="85">T</text>  
 <text x="568" y="42">T</text>  
 <text x="568" y="148">m₂g</text>  
 <text x="365" y="20">Block diagram (a → right)</text>  
 <text x="520" y="20">Hanger (a ↓)</text>  
 <text x="330" y="190">Linked by: same T (massless rope and pulley)</text>  
 <text x="330" y="210">and same a (rope does not stretch).</text>  
 </g>  
</svg>

#### Worked example: the entry-prediction system

A 4 kg block on a frictionless table is tied over a frictionless pulley to a hanging 1 kg mass. Use $g = 9.8\ \text{m/s}^2$. Find $a$ and $T$.

**Step 1: Choose the systems.** Take two systems, the block and the hanger, with one diagram each. *Why:* the rope force $T$ is internal to a single "block + hanger" system, so it would vanish from the equations. Separate diagrams make it visible and solvable.

**Step 2: List the forces on each body.**

- Block: weight $m_1 g$ down (Earth), normal force $N$ up (table), tension $T$ to the right (rope). The table is frictionless, so no friction.
- Hanger: weight $m_2 g$ down (Earth), tension $T$ up (rope).

**Step 3: Pick axes that follow the rope.** For the block, positive is to the right, toward the pulley. For the hanger, positive is **down**. *Why:* the block moves right exactly when the hanger moves down. With these choices both bodies have the **same positive acceleration $a$**, so a single symbol serves both diagrams.

**Step 4: Write $\Sigma F = ma$ for each body.**

- Block, vertical: $N - m_1 g = 0$, so $N = 4 \times 9.8 = 39.2\ \text{N}$. This does not involve $T$ or $a$.
- Block, horizontal: $T = m_1 a$. (1)
- Hanger, vertical (down positive): $m_2 g - T = m_2 a$. (2)

**Step 5: Eliminate $T$.** Substitute (1) into (2):

$$
m_2 g - m_1 a = m_2 a \quad\Rightarrow\quad a = \frac{m_2 g}{m_1 + m_2} = \frac{1 \times 9.8}{4 + 1} = 1.96\ \text{m/s}^2
$$

**Step 6: Back-substitute for $T$.**

$$
T = m_1 a = 4 \times 1.96 = 7.84\ \text{N}
$$

**Step 7: Check.**

- *Second equation:* $m_2 g - T = 9.8 - 7.84 = 1.96 = m_2 a$. ✓
- *Units:* kg·m/s² = N. ✓
- *Prediction:* $T = 7.84\ \text{N} < 9.8\ \text{N}$. ✓
- *Limit $m_1 \to 0$:* $a \to g$ and $T \to 0$. The hanger is in free fall, as it should be with nothing to drag.
- *Limit $m_1 \to \infty$:* $a \to 0$ and $T \to m_2 g$. Only here, when the hanger does not accelerate, does tension equal the hanging weight.

**Misconception check: "tension equals the hanging weight."** This is true only when the hanger's acceleration is zero. Whenever the hanger accelerates, $T \ne m_2 g$.

---

### Faded Example

**Atwood machine.** A frictionless, massless pulley carries a light rope with a 3 kg mass on one side and a 2 kg mass on the other. Released from rest, the 3 kg mass descends. Use $g = 9.8\ \text{m/s}^2$.

Given so far:

- One diagram per mass. Each has weight down and tension $T$ up. There is no table and no normal force.
- Axes: for the 3 kg mass, positive is **down**; for the 2 kg mass, positive is **up**. Both then share the same positive acceleration $a$.
- Equation for the 3 kg mass: $3g - T = 3a$. (A)

> [!question] Your turn
>
> 1. Write the equation for the 2 kg mass (up is positive).
> 2. Combine it with (A) to find $a$.
> 3. Find $T$, and check it using (A).
> 4. Is $T$ larger or smaller than $2g$? Larger or smaller than $3g$? Explain in words.

> [!check]- Answer & Why
>
> 1. The 2 kg mass is pulled up by $T$ and down by $2g$, and it accelerates **up**: $T - 2g = 2a$. (B)
> 2. Add (A) and (B). The $T$ terms cancel: $3g - 2g = 3a + 2a$, so $a = g/5 = 1.96\ \text{m/s}^2$. Adding works because $T$ appears with opposite signs. This is the same two-linked-equations move from ch00.it02.
> 3. From (B), $T = 2(g + a) = 2(9.8 + 1.96) = 23.52\ \text{N}$. Check with (A): $3(9.8 - 1.96) = 3 \times 7.84 = 23.52\ \text{N}$. ✓
> 4. $T = 23.52\ \text{N}$, while $2g = 19.6\ \text{N}$ and $3g = 29.4\ \text{N}$, so $2g < T < 3g$. The 2 kg mass accelerates **up**, so the upward force on it ($T$) must exceed its weight. The 3 kg mass accelerates **down**, so its weight must exceed $T$. The tension is a compromise between the two weights, so it cannot equal either one.

---

### Boundary Conditions & Failure Modes

| If this assumption fails... | What breaks | What to do |
| --- | --- | --- |
| **Rope has real mass** (a heavy chain) | Tension varies along the rope: the top segment must hold up the segments below it. "Same $T$ at both ends" is false. | Treat the rope as a body with its own diagram, or avoid the ideal model. |
| **Pulley has mass or friction** | The tensions on the two sides differ, because the pulley's own turning needs a net push from the two rope forces. | This needs rotational ideas, which come later. Until then, state "ideal pulley" explicitly. |
| **Rope stretches** | The bodies no longer share one acceleration, and the link is lost. | Treat the rope as inextensible, or model the stretch separately. |
| **Rope goes slack** | A rope cannot push, so $T = 0$ and the two diagrams decouple. Each body moves on its own. | If your solved $T$ comes out **negative**, the rope-taut assumption was wrong. Redo with $T = 0$. |
| **Friction on the table** | The model still works, but the block's diagram gains a friction force. | Add kinetic friction $\mu_k N$ opposite the sliding direction. Use assume-stick-then-test first if motion is not certain. |

**Direction guess.** You pick the positive direction by guessing which way things move. If the solved $a$ is negative, the system moves the opposite way. The size is still right, but the diagrams' arrow-sign choices need flipping.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 6 kg block sits on a **frictionless** slope inclined at $30^\circ$. A light rope runs from the block, parallel to the slope, over a frictionless pulley at the top of the slope, to a 2 kg mass hanging freely. Use $g = 9.8\ \text{m/s}^2$ and $\sin 30^\circ = 0.5$.
>
> Draw one diagram per body. Find the acceleration, say which way the block moves, and find the tension. Show a check using the *other* body's equation.

> [!check]- Answer & Why  
> **Setup.** Block: weight resolved along the slope gives $m_1 g \sin 30^\circ = 6 \times 9.8 \times 0.5 = 29.4\ \text{N}$ down the slope. The normal force balances the into-the-slope component and does not affect the along-slope motion. The rope pulls up the slope with $T$. Hanger: weight $19.6\ \text{N}$ down, $T$ up.
>
> **Direction.** The block's pull down the slope (29.4 N) exceeds the hanger's weight (19.6 N), so the block slides **down** the slope and the hanger rises. Take "block down the slope" and "hanger up" as the positive directions so both share $a$.
>
> **Equations.**
>
> - Block: $29.4 - T = 6a$.
> - Hanger: $T - 19.6 = 2a$.
>
> Add them: $9.8 = 8a$, so $a = 1.225\ \text{m/s}^2$.
>
> **Tension.** From the hanger, $T = 19.6 + 2(1.225) = 22.05\ \text{N}$.
>
> **Check with the block.** $29.4 - 22.05 = 7.35 = 6 \times 1.225$. ✓
>
> **Why it makes sense.** $T = 22.05\ \text{N}$ lies between 19.6 N and 29.4 N, as the Atwood result did. The slope only changed the block's driving force from $m_1 g$ to $m_1 g \sin 30^\circ$ (the limit check from the slope unit). The rope-linking method was identical.

> [!question] Transfer: Tension depends on which body the rope must accelerate  
> Two crates sit on a frictionless floor, joined by a light rope: crate A (3 kg) and crate B (2 kg). A person pulls horizontally on crate B with a steady 10 N force, so the order is person, B, rope, A.
>
> 1. Find the acceleration and the tension in the rope.
> 2. Now the person pulls on crate A instead (person, A, rope, B), again with 10 N. What is the tension now?
> 3. In both cases, is the tension 10 N? Explain why or why not, using the "100 N at each end" idea.

> [!check]- Answer & Why
>
> 1. Treat both crates together to get $a$: $a = 10 / (3 + 2) = 2\ \text{m/s}^2$. Then draw crate A alone: the rope is its only horizontal force, so $T = m_A a = 3 \times 2 = 6\ \text{N}$. Check on crate B: $10 - T = 4 = 2 \times 2$, so $T = 6\ \text{N}$. ✓
> 2. The acceleration is unchanged at $2\ \text{m/s}^2$. Now the rope's job is to accelerate crate B: $T = m_B a = 2 \times 2 = 4\ \text{N}$.
> 3. **Neither is 10 N.** The rope's tension is the force needed to accelerate the crate behind it, and it differs from the applied force. The "100 N at each end" idea says a tension equals the pull at *one* end when the rope is balanced. Here the rope is not balanced by a wall; it transmits only the part of the 10 N that the trailing crate needs. The hand's 10 N is shared among all the mass being accelerated, and the rope carries only what the mass behind it needs.

---

### Retention Anchors

**Decision triggers**

- Rope joins two or more bodies and you need an internal force: **one diagram per body**, not one for the whole system.
- Choose each body's positive axis **along the rope's direction of travel** so both share the same $a$.
- Unknowns $T$ and $a$ with two equations: **add or substitute**.

**Invariants (for an ideal rope and pulley)**

- Same $T$ throughout the rope (massless rope and pulley).
- Same $a$ in magnitude for all connected bodies (inextensible rope).
- $T$ is never negative. A rope pulls, never pushes.

**Common error traps**

| Trap | Why it fails |
| --- | --- |
| "$T = m_2 g$ always" | Only true when the hanger does not accelerate. Otherwise the hanger's net force is nonzero. |
| "$N = mg$ on the block" | It happens to hold here (flat, nothing vertical but weight and $N$), but it is solved from $\Sigma F = ma$, not assumed. On a slope $N$ is not $mg$. |
| "Two 100 N pulls give 200 N tension" | The second pull replaces the wall. The tension is 100 N. |
| "Equal $T$ at both ends comes from the third law" | It comes from the rope being massless. The third law pairs each end's force with a force on the rope. |
| Different symbols for the two accelerations | An inextensible rope forces the same magnitude. Use one $a$. |
| Solved $T < 0$ | The rope-taut assumption is violated. Set $T = 0$ and the bodies move independently. |
