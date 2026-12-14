## Chapter 3 Synthesis: Force Models: Slopes, Friction, Ropes, Curves, Springs and Drag

Every unit in this chapter uses the same method: isolate a body, name each force and its agent, choose axes that suit the motion, then apply $\Sigma F = ma$. What changes is the rule for each force and what you know about $a$.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Isolate each body<br/>and name every force"] --> B["Choose axes to suit the motion:<br/>along surface, along rope, or toward centre"]
    B --> P["Perpendicular or radial equation"]
    P --> N["Normal force N"]
    N --> F{"Surfaces sliding?"}
    F -->|"No"| FS["Static friction: solved from ΣF = ma,<br/>capped at μs N"]
    F -->|"Yes"| FK["Kinetic friction: μk N"]
    FS -->|"Required value exceeds cap"| FK
    R["Ideal rope:<br/>one T, shared size of a"] --> S["ΣF = ma<br/>along the direction of motion"]
    FS --> S
    FK --> S
    X["Spring: kx,<br/>set by position"] --> S
    D["Drag: c v²,<br/>set by speed"] --> S
    X -.->|"radial force in a circle"| P
    S --> Q{"What is known about a?"}
    Q -->|"a = 0"| E["Rest or constant velocity:<br/>forces balance, including terminal velocity"]
    Q -->|"Circle: inward part = v²/r"| C["Real inward forces supply m v²/r"]
    Q -->|"a constant"| K["Constant-acceleration relations apply"]
    Q -->|"a changes with x or v"| L["Solve instant by instant"]
    L -->|"new x or v changes the force"| S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **A:** static friction. **B:** kinetic friction | The surfaces are not sliding. Solve for $f_s$, then check $f_s \le \mu_s N$. | The surfaces are sliding. Set $f_k = \mu_k N$. | Writing $f_s = \mu_s N$ for a resting box can invent a force large enough to push it backward. |
| **A:** slope axes. **B:** radial axes | The motion or possible motion is along the slope. | The body moves in a circle, so one axis points at the centre. | On a frictionless banked curve $N = mg/\cos\theta$, not $mg\cos\theta$. |
| **A:** $T = mg$. **B:** $T$ from $\Sigma F = ma$ | The hanging body has $a = 0$ and only $T$ and weight act on it. | The hanging body accelerates. | You lose the net force that makes it accelerate. |
| **A:** kinetic friction. **B:** drag | Solid surfaces slide. In this model the force does not depend on speed. | A body moves through a fluid. The force grows with speed. | You predict a terminal speed from constant friction, or constant $a$ with drag. |
| **A:** constant force. **B:** spring force | The force keeps the same size as the body moves. | The force depends on stretch or compression. | Using the starting $a$ in $v^2 = u^2 + 2as$ overestimates the speed gained as a spring relaxes. |
| **A:** $a = 0$. **B:** $v = 0$ | Velocity is not changing, so $\Sigma F = 0$. | The body is momentarily stopped. $\Sigma F$ may be nonzero. | You claim a ball has no net force at the top of its flight. |
| **A:** real inward force. **B:** $mv^2/r$ | Drawing the free-body diagram. | Writing the right side of the radial equation. | Drawing $mv^2/r$ as an arrow counts a force that has no agent. |

### Interleaved Practice Set

Use $g = 9.8\ \text{m/s}^2$. Ropes and springs are light, and pulleys are ideal (massless and frictionless). Before calculating, say which force rules apply.

> [!question] Problem 1: Which way does friction point?  
> A $4.0\ \text{kg}$ block sits on a $30^\circ$ incline with $\mu_s = 0.40$ and $\mu_k = 0.30$. A rope runs from it up the slope, over a pulley at the top, to a hanging mass $m_2$. The system is released from rest.
>
> (a) For $m_2 = 3.0\ \text{kg}$, find the friction force and the tension.  
> (b) For $m_2 = 4.0\ \text{kg}$, find the acceleration and the tension.

> [!check]- Answer & Why  
> The perpendicular equation gives $N = (4.0)(9.8)\cos30^\circ = 33.9\ \text{N}$. The static cap is $\mu_s N = 13.6\ \text{N}$. The block's downhill weight component is $19.6\ \text{N}$.
>
> **(a)** The hanger pulls with $29.4\ \text{N}$ if at rest. To stay still, friction must supply $29.4 - 19.6 = 9.8\ \text{N}$ **down** the slope. This is under the cap, so nothing moves: $f_s = 9.8\ \text{N}$ and $T = 29.4\ \text{N}$.
>
> **(b)** Holding still would need $39.2 - 19.6 = 19.6\ \text{N}$, which exceeds the cap. The block slides up the slope, so $f_k = (0.30)(33.9) = 10.2\ \text{N}$ points down the slope.
>
> - Hanger: $39.2 - T = 4.0a$
> - Block: $T - 19.6 - 10.2 = 4.0a$
>
> Adding gives $a = 1.18\ \text{m/s}^2$, and then $T = 34.5\ \text{N}$.
>
> **Why:** friction opposes attempted or actual sliding. Here that sliding is uphill, so friction points downhill.

> [!question] Problem 2: The stretched spring on a rough floor  
> A $2.0\ \text{kg}$ block on a level floor ($\mu_s = 0.50$, $\mu_k = 0.40$) is attached to a horizontal spring with $k = 200\ \text{N/m}$. It is pulled out and released from rest.
>
> (a) What happens if the stretch is $3.0\ \text{cm}$?  
> (b) What is the initial acceleration if the stretch is $8.0\ \text{cm}$?  
> (c) In case (b), why can't you use that acceleration for the whole trip?

> [!check]- Answer & Why  
> $N = 19.6\ \text{N}$, so the static cap is $9.8\ \text{N}$.
>
> **(a)** The spring pulls with $(200)(0.030) = 6.0\ \text{N}$. Static friction matches it with $6.0\ \text{N}$, and the block stays put.
>
> **(b)** The spring pulls with $16\ \text{N}$, which beats the cap. Then $f_k = 7.84\ \text{N}$ and $a = (16 - 7.84)/2.0 = 4.1\ \text{m/s}^2$ toward natural length.
>
> **(c)** The spring force shrinks as the stretch shrinks, while kinetic friction stays the same size. So $a$ changes throughout the motion.
>
> **Why:** a spring at rest need not be at natural length when friction is present.

> [!question] Problem 3: The tension when the parachute opens  
> An $18\ \text{kg}$ crate hangs by a cord below a $2.0\ \text{kg}$ parachute. The parachute's drag is $F_d = cv^2$ with $c = 8.0\ \text{kg/m}$. Neglect drag on the crate.
>
> (a) Find the terminal speed and the cord tension at that speed.  
> (b) At an instant when both are moving down at $10\ \text{m/s}$ with the parachute fully open, find the acceleration and tension.

> [!check]- Answer & Why  
> **(a)** For the whole system, $(20)(9.8) = 8.0v_t^2$, so $v_t = 4.9\ \text{m/s}$. For the crate alone, $a = 0$, so $T = (18)(9.8) = 176\ \text{N}$.
>
> **(b)** Drag is $(8.0)(10)^2 = 800\ \text{N}$ upward. For the system, $800 - 196 = 20a$, so $a = 30\ \text{m/s}^2$ **upward**. For the crate, $T - 176 = (18)(30.2)$, so $T = 720\ \text{N}$.
>
> **Why:** the velocity is downward while the acceleration is upward. The cord must both support the crate and slow it, so its tension is about four times the crate's weight.

> [!question] Problem 4: Braking on a crest  
> A $1000\ \text{kg}$ car crosses the top of a hill of radius $40\ \text{m}$ at $15\ \text{m/s}$. The driver locks the wheels, and $\mu_k = 0.80$. Find the braking deceleration at that instant and compare it with level ground.

> [!check]- Answer & Why  
> The centre of the circle is below the car, so take downward as positive: $mg - N = mv^2/r$.
>
> This gives $N = 1000(9.8 - 15^2/40) = 4175\ \text{N}$. Friction is $f_k = (0.80)(4175) = 3340\ \text{N}$, so the deceleration is $3.3\ \text{m/s}^2$.
>
> On level ground it would be $\mu_k g = 7.8\ \text{m/s}^2$.
>
> **Why:** the radial equation sets $N$, and $N$ sets the friction. The car has less than half its usual braking on the crest.

### Novel Transfer Challenge

> [!question] The self-braking descender  
> A device lowers a $5.0\ \text{kg}$ tool bag on a cord that unwinds from a spool. Inside, two small shoes of $0.50\ \text{kg}$ each spin with the spool. Each is pulled inward by a spring. As the speed rises, the shoes move outward until they rub on a fixed circular housing.
>
> - At contact, the shoes move in a circle of radius $0.10\ \text{m}$ at the same speed $v$ as the cord.
> - Each spring ($k = 620\ \text{N/m}$) is then stretched $5.0\ \text{cm}$.
> - The coefficient of kinetic friction between shoe and housing is $0.50$.
> - At steady speed, the cord tension equals the **total** friction on the two shoes. (This follows from the spool's radius matching the shoes' circle.)
>
> Neglect the shoes' weight, the spool's inertia and any other friction.
>
> (a) At what speed do the shoes first press on the housing?  
> (b) What steady speed does the bag reach?  
> (c) If the load is doubled, does the steady speed grow by a factor of $\sqrt{2}$, as it would for $cv^2$ drag?

> [!check]- Answer & Why  
> **Set up one shoe.** The spring pulls inward with $(620)(0.050) = 31\ \text{N}$. The housing can only push, and it pushes inward with $N$:
>
> $$
> 31 + N = \frac{(0.50)v^2}{0.10} \quad\Rightarrow\quad N = 5.0v^2 - 31
> $$
>
> **(a)** Contact begins where $N = 0$: $v = \sqrt{31/5.0} = 2.5\ \text{m/s}$. Below this speed there is no braking.
>
> **(b)** At steady speed $a = 0$, so $T = mg = 49\ \text{N}$. Total friction is $2\mu_k N = (1.0)N$, so $N = 49\ \text{N}$. Then $5.0v^2 - 31 = 49$, giving $v = 4.0\ \text{m/s}$.
>
> **(c)** No. A $10\ \text{kg}$ load needs $N = 98\ \text{N}$, so $v = \sqrt{129/5.0} = 5.1\ \text{m/s}$. That is a factor of $1.27$, not $1.41$, because the spring offsets the braking force.
>
> **Why it works:** a faster spool needs more inward force on each shoe. The spring's share is fixed at this radius, so the housing supplies the rest. That raises $N$, which raises friction and slows the bag. It is the same balancing loop as terminal velocity, built from a spring, circular motion, friction and a rope, with no fluid drag.
