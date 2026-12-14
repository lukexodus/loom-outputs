## Collisions and Explosions in One Dimension

### Advance Organizer

**Goal.** By the end you can take a short, violent event along a straight line (two carts bumping, a skater pushing off a wall of another skater, a block bursting apart) and find the unknown velocities. You do this by building a before-and-after table and applying the right conservation rule, with no memorised formula.

**What you already own (one-line refreshers).**

- *Algebra moves (ch00.it02):* when two equations share two unknowns, solve one for an unknown and substitute it into the other.
- *Kinetic energy (ch04.it02):* $K = \tfrac12 m v^2$. It is a scalar, so it is never negative and has no direction.
- *Momentum conservation (ch05.it02):* momentum $p = mv$ is signed, and the forces two objects exert on each other are an equal-and-opposite pair, so their impulses cancel inside the system.

**When this procedure applies.** The event is brief, it happens along one line, and outside forces (friction, gravity along the track) are negligible *during* the event. Choose a positive direction first. Every velocity then carries a sign: $+$ means "with the arrow", $-$ means "against it".

**New ideas this unit adds.**

1. *Perfectly inelastic* events (objects end up moving together) and *explosive* events (one object bursts into pieces).
2. *Elastic* collisions, which conserve kinetic energy as well as momentum.
3. The *relative-velocity reversal* rule, which turns a messy quadratic into a simple linear equation.

---

> [!question] Entry Prediction  
> Two identical 1 kg carts sit on a frictionless track. Cart A moves at $+4$ m/s and hits cart B, which is at rest. Velcro on the bumpers makes them stick. A student says: "Nothing outside pushes on the carts, so *everything* is conserved, so the pair keeps moving at 4 m/s and keeps all its energy."
>
> (a) What is the true final speed? (b) How much kinetic energy do the carts have before and after?

> [!check]- Answer & Why  
> (a) Momentum before is $1\times 4 + 1\times 0 = 4$ kg·m/s. After sticking, the 2 kg pair has $2\,v_f = 4$, so $v_f = +2$ m/s. The speed halves because the same momentum is now shared by twice the mass.
>
> (b) Before: $\tfrac12(1)(4)^2 = 8$ J. After: $\tfrac12(2)(2)^2 = 4$ J. Half the kinetic energy is gone.
>
> The student's mistake is lumping two different conserved-or-not quantities together. Momentum *is* conserved, because the internal forces cancel. Kinetic energy is not, because the Velcro deformed and warmed. The energy became thermal energy and sound, which is the same kind of "lost to heat" bookkeeping you used for friction in ch04.it05.

---

### Conceptual Why + Worked Example

#### Why one rule always works and the other sometimes does

During the collision, A pushes on B and B pushes on A with an equal-and-opposite pair of forces for exactly the same time. Their impulses ($F\Delta t$) are equal and opposite, so what A gains in momentum B loses. The system's total momentum cannot change. This holds for *any* collision, sticky or bouncy, because it relies only on the third-law pair.

Kinetic energy has no such guarantee. The forces do work, and that work can go into squashing, heating, or making sound. So kinetic energy has to be checked case by case.

| Event type | What happens | Momentum | Kinetic energy |
| --- | --- | --- | --- |
| **Perfectly inelastic** | Objects stick, one common final velocity | conserved | drops (the maximum possible loss) |
| **Explosive** | One object starts whole, then bursts into pieces | conserved | *rises* (stored energy is released) |
| **Elastic** | Objects bounce, nothing is lost to heat | conserved | conserved |

#### The method, every time

1. Pick a positive direction and draw a **before / after table** with mass, velocity (signed), and momentum for each object.
2. Write **total $p_{\text{before}} = p_{\text{after}}$**.
3. Add a second condition *only if the problem type gives one* (stick, or elastic).
4. Solve. Then check units and sanity.

```mermaid
flowchart TD
    A[Brief event along a line] --> B[Choose + direction, build before/after table]
    B --> C[Always write: total p before = total p after]
    C --> D{What kind of event?}
    D -->|Objects stick| E[One common final velocity v]
    D -->|One piece bursts apart| F[p before often 0, so pieces' momenta cancel]
    D -->|Bounce, no energy lost| G[Add: relative velocity reverses]
    E --> H[Solve; K drops]
    F --> I[Solve; K rises]
    G --> J[Solve two linear equations; K unchanged]
```

#### Worked Example 1: perfectly inelastic (head-on, opposite directions)

A 2 kg cart moves at $+3$ m/s toward a 4 kg cart moving at $-1$ m/s. They stick. Find the common velocity and the kinetic energy lost.

|  | mass (kg) | $v_{\text{before}}$ (m/s) | $p_{\text{before}}$ | $v_{\text{after}}$ |
| --- | --- | --- | --- | --- |
| Cart 1 | 2 | $+3$ | $+6$ | $v$ |
| Cart 2 | 4 | $-1$ | $-4$ | $v$ |

- **Step 1: total momentum before.** $+6 + (-4) = +2$ kg·m/s. The minus sign matters: cart 2's momentum partly cancels cart 1's.
- **Step 2: conservation.** $(2+4)\,v = +2$. Both carts share one velocity because they are stuck.
- **Step 3: solve.** $v = \dfrac{2}{6} = +0.33$ m/s. It is positive, so the pair drifts the way cart 1 was going, which makes sense because cart 1 had more momentum.
- **Step 4: energy ledger.** $K_{\text{before}} = \tfrac12(2)(3)^2 + \tfrac12(4)(1)^2 = 9 + 2 = 11$ J. $K_{\text{after}} = \tfrac12(6)(0.33)^2 \approx 0.33$ J. About **10.7 J** became heat, sound, and deformation.

Notice that nearly all the kinetic energy vanished while the momentum total stayed at $+2$ kg·m/s the whole time. *Momentum is not lost in inelastic collisions. Kinetic energy is.*

---

### Explosions and Elastic Collisions

#### Worked Example 2: an explosion

A 3 kg cart is at rest with a compressed spring between two halves, held by a thread. The thread burns. The 1 kg piece flies off at $-6$ m/s. Find the velocity of the 2 kg piece and the kinetic energy released.

|  | mass (kg) | $v_{\text{before}}$ | $p_{\text{before}}$ | $v_{\text{after}}$ | $p_{\text{after}}$ |
| --- | --- | --- | --- | --- | --- |
| Piece 1 | 1 | 0 | 0 | $-6$ | $-6$ |
| Piece 2 | 2 | 0 | 0 | $v$ | $2v$ |

- **Step 1: conservation.** Everything started at rest, so total $p_{\text{before}} = 0$. Then $-6 + 2v = 0$.
- **Step 2: solve.** $v = +3$ m/s. The pieces move in opposite directions because their momenta must cancel.
- **Step 3: energy.** $K_{\text{after}} = \tfrac12(1)(36) + \tfrac12(2)(9) = 18 + 9 = 27$ J, from $K_{\text{before}} = 0$. The 27 J came from energy stored in the spring. An explosion is an inelastic collision played in reverse: kinetic energy *increases*, but momentum is still conserved.
- **Pattern worth remembering.** The lighter piece got the bigger speed (6 vs 3 m/s). Equal and opposite momenta with half the mass means twice the speed.

#### Why elastic collisions need an extra idea

For an elastic collision, momentum and kinetic energy are both conserved. That gives one linear equation and one *quadratic* equation (velocities squared). Solving quadratics is clumsy and gives an extra answer that means "nothing happened". A short trick removes the quadratic.

Let object 1 (mass $m_1$) go from $u_1$ to $v_1$, and object 2 (mass $m_2$) go from $u_2$ to $v_2$.

**Momentum:** $m_1u_1 + m_2u_2 = m_1v_1 + m_2v_2$. Collect each object's terms on its own side:

$$
m_1(u_1 - v_1) = m_2(v_2 - u_2) \quad (A)
$$

**Kinetic energy:** $\tfrac12m_1u_1^2 + \tfrac12m_2u_2^2 = \tfrac12m_1v_1^2 + \tfrac12m_2v_2^2$. Cancel the halves and collect the same way:

$$
m_1(u_1^2 - v_1^2) = m_2(v_2^2 - u_2^2)
$$

Use the fact that $a^2 - b^2 = (a-b)(a+b)$. (Quick check: $5^2 - 3^2 = 16$ and $(5-3)(5+3) = 2\times 8 = 16$.) Then:

$$
m_1(u_1 - v_1)(u_1 + v_1) = m_2(v_2 - u_2)(v_2 + u_2) \quad (B)
$$

Divide (B) by (A). This is allowed whenever the objects actually collide, because then $u_1 \neq v_1$. Everything common cancels:

$$
u_1 + v_1 = v_2 + u_2 \quad\Longrightarrow\quad \boxed{u_1 - u_2 = v_2 - v_1}
$$

In words: **the velocity of 1 relative to 2 before the collision equals the velocity of 2 relative to 1 after it.** The two objects approach each other at some relative speed and separate at the *same* relative speed. This is the **relative-velocity reversal** rule. It is linear, so together with momentum you have two linear equations and can substitute.

#### Worked Example 3: elastic collision

A 1 kg cart at $+6$ m/s hits a 2 kg cart at rest. The collision is elastic. Find both final velocities.

- **Step 1: reversal rule.** $u_1 - u_2 = 6 - 0 = 6$, so $v_2 - v_1 = 6$, which gives $v_2 = v_1 + 6$.
- **Step 2: momentum.** $(1)(6) + (2)(0) = 1\cdot v_1 + 2\cdot v_2$, so $6 = v_1 + 2v_2$.
- **Step 3: substitute** (the ch00.it02 move). $6 = v_1 + 2(v_1 + 6) = 3v_1 + 12$, so $v_1 = -2$ m/s and $v_2 = +4$ m/s.
- **Step 4: check with energy.** $K_{\text{before}} = \tfrac12(1)(36) = 18$ J. $K_{\text{after}} = \tfrac12(1)(4) + \tfrac12(2)(16) = 2 + 16 = 18$ J. ✓

The light cart bounces *backwards* ($-2$ m/s) off the heavier one, and the heavy cart moves forward. The sign tells you the direction without any extra reasoning.

---

### Faded Example

> [!question] Faded Example A: explosion (you finish it)  
> A 4 kg block rests on a frictionless surface and splits into a 1 kg piece and a 3 kg piece. The 1 kg piece moves at $-9$ m/s.
>
> - Total $p_{\text{before}} = \;?$
> - Write the conservation equation and solve for the 3 kg piece's velocity $v$.
> - Find the total kinetic energy after.
>
> Where did that energy come from?

> [!check]- Answer & Why  
> $p_{\text{before}} = 0$ because the block was at rest. Then $(1)(-9) + 3v = 0$, so $v = +3$ m/s. The pieces must carry equal and opposite momenta ($-9$ and $+9$ kg·m/s).
>
> $K_{\text{after}} = \tfrac12(1)(81) + \tfrac12(3)(9) = 40.5 + 13.5 = 54$ J.
>
> The energy was stored inside the block (compressed spring, chemical energy of an explosive). The explosion converts it to kinetic energy. Momentum bookkeeping never needs to know how much was stored. It only constrains the *ratio* of the pieces' velocities.

> [!question] Faded Example B: elastic catch-up (you finish it)  
> A 3 kg cart at $+4$ m/s catches a 1 kg cart ahead of it moving at $+2$ m/s. The bump is elastic.
>
> - Relative velocity before: $u_1 - u_2 = \;?$ So $v_2 - v_1 = \;?$
> - Write the momentum equation.
> - Substitute and solve for $v_1$ and $v_2$.
> - Verify with kinetic energy.

> [!check]- Answer & Why  
> $u_1 - u_2 = 4 - 2 = 2$, so $v_2 = v_1 + 2$.
>
> Momentum: $3(4) + 1(2) = 14 = 3v_1 + v_2$.
>
> Substitute: $14 = 3v_1 + v_1 + 2 = 4v_1 + 2$, so $v_1 = 3$ m/s and $v_2 = 5$ m/s.
>
> Check: $K_{\text{before}} = \tfrac12(3)(16) + \tfrac12(1)(4) = 24 + 2 = 26$ J. $K_{\text{after}} = \tfrac12(3)(9) + \tfrac12(1)(25) = 13.5 + 12.5 = 26$ J. ✓
>
> The catch-up makes physical sense: the rear cart slows (4 to 3) and the front cart speeds up (2 to 5), and the front one ends up faster, so they separate. If you had got $v_2 < v_1$, they would still be overlapping, which is impossible.

---

### Boundary Conditions & Failure Modes

**The ideals are endpoints, not the whole story.** Look at the *relative velocity after* the collision:

| Case | Relative velocity after | Kinetic energy |
| --- | --- | --- |
| Perfectly inelastic | 0 (they move together) | maximum possible loss |
| Real collisions (car bumpers, rubber balls, tennis balls) | smaller than before, but not 0 | partly lost |
| Elastic | exactly reverses | none lost |

Most real collisions fall in the middle. For those, momentum conservation still holds, but you need extra information (such as measured final speeds) to finish. Elastic is an excellent approximation for hard steel balls or air-track gliders with magnetic bumpers.

**Failure modes.**

- **"Every collision conserves kinetic energy."** Refuted by Worked Example 1 and the entry prediction. Two clay lumps that stick lose most of their kinetic energy. Only use the reversal rule if the problem says *elastic*.
- **Using the reversal rule for a stick-together collision.** There the relative velocity afterward is 0, not reversed.
- **Sign slips.** Forgetting the minus on a leftward velocity changes total momentum and gives a wrong answer. Always write the table with signs.
- **Hidden external impulse.** A ball bouncing off a wall changes its own momentum, because the wall pushes on it and the wall is bolted to the Earth. The ball alone is not an isolated system, so don't apply conservation to the ball alone. The same applies if friction or a strong external force acts for a long time *during* the event.
- **Dividing by zero.** The reversal derivation assumed $u_1 \neq v_1$. If nothing changes, there was no collision to analyse.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 4 kg cart moves at $+3$ m/s toward a 2 kg cart moving at $-3$ m/s on a frictionless track.
>
> (a) They stick together. Find the common velocity and the kinetic energy lost.
>
> (b) Now suppose the same carts instead collide *elastically*. Find both final velocities and show that kinetic energy is unchanged.
>
> (c) In which case (a or b) is the lost-energy answer zero, and why?

> [!check]- Answer & Why  
> **(a)** $p_{\text{before}} = 4(3) + 2(-3) = 12 - 6 = +6$. Then $(4+2)v = 6$, so $v = +1$ m/s. $K_{\text{before}} = \tfrac12(4)(9) + \tfrac12(2)(9) = 18 + 9 = 27$ J. $K_{\text{after}} = \tfrac12(6)(1) = 3$ J. Lost: **24 J**, nearly 90% of it, because the carts nearly cancel each other's motion.
>
> **(b)** $u_1 - u_2 = 3 - (-3) = 6$, so $v_2 = v_1 + 6$. Momentum: $6 = 4v_1 + 2v_2 = 4v_1 + 2v_1 + 12$, so $v_1 = -1$ m/s and $v_2 = +5$ m/s. Check: $K_{\text{after}} = \tfrac12(4)(1) + \tfrac12(2)(25) = 2 + 25 = 27$ J ✓.
>
> **(c)** In (b), the elastic case. The bumpers return the energy that a sticky bumper would dissipate. Momentum is $+6$ kg·m/s in both cases.

> [!question] Transfer: a heavy truck and a light ball  
> A 1000 kg truck moves at $+10$ m/s and hits a stationary 1 kg ball in a perfectly elastic collision. Estimate the ball's speed afterward. Is it more than, less than, or equal to the truck's original speed? Give your reasoning with the reversal rule, then compute it.

> [!check]- Answer & Why  
> Reversal rule: $u_1 - u_2 = 10$, so $v_{\text{ball}} - v_{\text{truck}} = 10$. The truck is so heavy that its velocity barely changes, so $v_{\text{truck}} \approx 10$ and the ball leaves at about $10 + 10 = 20$ m/s: **roughly twice the truck's speed**.
>
> Exactly: $v_{\text{ball}} = v_{\text{truck}} + 10$ and $10{,}000 = 1000\,v_{\text{truck}} + v_{\text{ball}}$, so $1001\,v_{\text{truck}} = 9990$, giving $v_{\text{truck}} \approx 9.98$ m/s and $v_{\text{ball}} \approx 19.98$ m/s.
>
> Why the factor of two: relative to the truck, the ball approaches at 10 m/s and must recede at 10 m/s, and the truck is essentially moving at 10 m/s the whole time. This is the same reason a tennis ball leaves a racket faster than the racket's own speed.

---

### Retention Anchors

**Decision triggers.**

- "Stick together" or "move off together" → one common final velocity.
- "Bursts apart" or "released spring" from rest → total momentum is 0, so the pieces' momenta cancel.
- "Elastic" or "bounce with no energy loss" → add the relative-velocity reversal equation $u_1 - u_2 = v_2 - v_1$.
- Anything else → conserve momentum, then ask what extra information the problem gives.

**Invariants.**

- Total momentum (with signs) is the same before and after, provided no net external impulse acts during the event.
- Kinetic energy is conserved *only* in elastic collisions. It falls in inelastic ones and rises in explosions.

**Common error traps.**

1. Dropping the sign on a negative velocity.
2. Using kinetic energy conservation on a collision that sticks.
3. Applying conservation to a single object that a wall or the ground is pushing on.
4. Getting a final answer where the objects would pass through each other. Always check the physical sense.

**Next:** in the next unit the objects will no longer move along a single line, and the conservation rule will need to be applied direction by direction.
