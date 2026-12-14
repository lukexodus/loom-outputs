## Chapter 6 Synthesis: Rotation: Torque and Moment of Inertia

The chapter comes down to one chain: **a force acting at a distance from an axis makes a torque, moment of inertia resists it, and the result is angular acceleration.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    AX["Choose an axis and a positive turning direction"]
    F["Forces, each drawn where it acts"]
    LEV["Lever arm d: perpendicular distance from axis to line of action"]
    TAU["Torque: τ = F d = r F sin θ"]
    NET["Net torque Στ"]
    MASS["Mass and its distance from the axis"]
    I["Moment of inertia: I = Σ m r²"]
    LAW["Rotational law: Στ = I α"]
    EQ["Static equilibrium: ΣFx = 0, ΣFy = 0, Στ = 0"]
    ALPHA["Angular acceleration α"]
    KIN["If α is constant: ω = ω₀ + α t and Δθ = ½(ω₀ + ω) t"]
    RIM["Rigid body, radians: s = r θ, v = r ω, a_t = r α"]
    IN["Inward acceleration: a_c = r ω²"]
    ROPE["Rope on a wheel: a = R α, plus ΣF = m a for each hanging mass"]

    AX --> LEV
    F --> LEV
    LEV --> TAU
    TAU --> NET
    AX --> I
    MASS --> I
    NET --> LAW
    I --> LAW
    LAW -->|"at rest, so α = 0"| EQ
    F --> EQ
    LAW -->|"turning rate changes"| ALPHA
    ALPHA --> KIN
    ALPHA --> RIM
    KIN -->|"gives ω"| IN
    RIM --> ROPE
    ROPE -->|"tensions feed back as torques"| TAU
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** $\sum F = 0$ **B:** $\sum \tau = 0$ | Asking whether the object's centre of mass accelerates | Asking whether its turning rate changes | "Forces cancel, so it can't spin." Two opposite forces on a steering wheel still turn it. |
| **A:** distance $r$ **B:** lever arm $d$ | Using $rF\sin\theta$, with the angle included | Using $Fd$, with $d$ perpendicular to the force's line | Using the length of a rod or ladder as $d$ when the force is not perpendicular to it |
| **A:** $\sum\tau = 0$ **B:** $\sum\tau = I\alpha$ | $\alpha = 0$ (at rest or turning steadily) | The turning rate is changing | Balancing torques on a pulley that is speeding up |
| **A:** mass $m$ **B:** moment of inertia $I$ | Linear motion: $\sum F = ma$ | Rotation about a stated axis: $\sum\tau = I\alpha$ | Thinking equal masses must have equal $I$ |
| **A:** $a_t = r\alpha$ **B:** $a_c = r\omega^2$ | Finding how fast the *speed* changes | Finding how fast the *direction* changes | Saying a point has no acceleration because $\alpha = 0$ |
| **A:** torque (N·m) **B:** work (J) | Turning effect, using the perpendicular part of $\vec F$ | Energy transfer over a displacement, using the parallel part | Quoting torque in joules |
| **A:** $T = mg$ **B:** $mg - T = ma$ | The hanging mass has $a = 0$ | The hanging mass is accelerating | Using the weight as the tension in a moving system |
| **A:** ideal pulley **B:** massive pulley | Pulley mass is negligible and its axle frictionless, so $T_1 = T_2$ | Pulley has $I$, so $(T_1 - T_2)R = I\alpha$ | "Same rope, same tension" |

### Interleaved Practice Set

Before calculating, decide for each problem: **is anything changing its turning rate, and about which axis?** Use $g = 10\ \text{m/s}^2$.

> [!question] Problem 1: The shop sign arm  
> A uniform rod (mass $6.0\ \text{kg}$, length $2.0\ \text{m}$) is hinged to a wall and held horizontal by a cable attached to its free end. The cable makes $30^\circ$ with the rod.  
> (a) Find the cable tension.  
> (b) The cable snaps. Find the angular acceleration and the tip's acceleration at that instant. Use $I_{\text{end}} = \tfrac13 ML^2$.  
> (c) Can you use $\omega = \omega_0 + \alpha t$ for the rest of the swing?

> [!check]- Answer & Why  
> **(a)** The rod is at rest, so take torques about the hinge. This removes the unknown hinge force.
>
> $$
> T(2.0)\sin 30^\circ = (60)(1.0) \Rightarrow T = 60\ \text{N}
> $$
>
> **(b)** Now only the weight has a torque about the hinge: $\tau = 60\ \text{N·m}$. With $I = \tfrac13(6.0)(2.0)^2 = 8.0\ \text{kg·m}^2$:
>
> $$
> \alpha = \frac{60}{8.0} = 7.5\ \text{rad/s}^2, \qquad a_t = L\alpha = 15\ \text{m/s}^2
> $$
>
> The inward part is zero at this instant because $\omega = 0$. The tip accelerates faster than a freely falling object, because the rest of the rigid rod pulls it along.
>
> **(c)** No. As the rod swings down, the weight's lever arm shrinks, so $\tau$ and $\alpha$ change.

> [!question] Problem 2: The adjustable spinner  
> Two $1.0\ \text{kg}$ balls sit on a light rod, each $0.20\ \text{m}$ from a central axle. A motor supplies a constant torque of $0.40\ \text{N·m}$.  
> (a) Find $\alpha$.  
> (b) Both balls are moved out to $0.40\ \text{m}$. Find the new $\alpha$.  
> (c) At the same $\omega$ as before, how do each ball's speed and inward acceleration compare?  
> (d) A student suggests pushing very hard straight toward the axle to help it spin up. Does this work?

> [!check]- Answer & Why  
> **(a)** $I = 2(1.0)(0.20)^2 = 0.080\ \text{kg·m}^2$, so $\alpha = 0.40/0.080 = 5.0\ \text{rad/s}^2$.
>
> **(b)** $I = 0.32\ \text{kg·m}^2$, so $\alpha = 1.25\ \text{rad/s}^2$. Doubling $r$ makes $I$ four times larger, so $\alpha$ is one quarter as large.
>
> **(c)** Both double, since $v = r\omega$ and $a_c = r\omega^2$ are each proportional to $r$ at fixed $\omega$.
>
> **(d)** No. A force whose line passes through the axis has zero lever arm and therefore zero torque.

> [!question] Problem 3: The well bucket  
> A $2.0\ \text{kg}$ bucket hangs from a rope wound on a solid disc pulley (mass $4.0\ \text{kg}$, radius $0.10\ \text{m}$, $I = \tfrac12 MR^2$). It is released from rest and falls $2.5\ \text{m}$. Find the acceleration, the tension, the fall time, and the number of turns the pulley makes.

> [!check]- Answer & Why  
> Write one equation for the bucket, one for the wheel, and the link between them:
>
> $$
> mg - T = ma, \qquad TR = I\alpha, \qquad a = R\alpha
> $$
>
> The wheel's effective inertia is $I/R^2 = M/2 = 2.0\ \text{kg}$. So:
>
> $$
> a = \frac{20}{2.0 + 2.0} = 5.0\ \text{m/s}^2, \qquad T = 2.0(10 - 5.0) = 10\ \text{N}
> $$
>
> The acceleration is constant, so $2.5 = \tfrac12(5.0)t^2$ gives $t = 1.0\ \text{s}$.
>
> The pulley turns $\theta = s/R = 25\ \text{rad}$, which is about $4.0$ turns.
>
> **Check:** $T$ is only half the bucket's weight. If you had set $T = mg$, the bucket could not accelerate.

> [!question] Problem 4: The grinding wheel  
> A solid disc (mass $4.0\ \text{kg}$, radius $0.50\ \text{m}$) starts from rest. A constant $3.0\ \text{N}$ force acts tangentially at its rim. After $2.0\ \text{s}$, find $\omega$, the angle turned, and the size of the total acceleration of a point on the rim.

> [!check]- Answer & Why  
> $I = \tfrac12(4.0)(0.50)^2 = 0.50\ \text{kg·m}^2$ and $\tau = (3.0)(0.50) = 1.5\ \text{N·m}$, so $\alpha = 3.0\ \text{rad/s}^2$.
>
> Then $\omega = 6.0\ \text{rad/s}$ and $\Delta\theta = \tfrac12(0 + 6.0)(2.0) = 6.0\ \text{rad}$.
>
> The rim point has two perpendicular accelerations:
>
> - Tangential: $a_t = r\alpha = 1.5\ \text{m/s}^2$
> - Inward: $a_c = r\omega^2 = 18\ \text{m/s}^2$
>
> $$
> a = \sqrt{18^2 + 1.5^2} \approx 18\ \text{m/s}^2
> $$
>
> They combine by Pythagoras, not by simple addition. The inward part already dominates after only two seconds.

### Novel Transfer Challenge

> [!question] The two-radius drum  
> A drum has two grooves of radius $0.20\ \text{m}$ and $0.10\ \text{m}$ joined rigidly on one frictionless axle, with total $I = 0.040\ \text{kg·m}^2$. Mass A hangs from the large groove and mass B ($4.0\ \text{kg}$) from the small groove, on opposite sides, so they turn the drum in opposite directions.  
> (a) What mass A keeps the system at rest?  
> (b) A is replaced by a $3.0\ \text{kg}$ mass. Find $\alpha$, both accelerations and both tensions.  
> (c) Which tension is larger? Does this agree with your pulley intuition?

> [!check]- Answer & Why  
> **(a)** At rest, each tension equals the weight it holds. Balance torques, not forces:
>
> $$
> m_A g(0.20) = (4.0)g(0.10) \Rightarrow m_A = 2.0\ \text{kg}
> $$
>
> **(b)** A now moves down. The drum has one shared $\alpha$, but the ropes have different accelerations: $a_A = 0.20\,\alpha$ and $a_B = 0.10\,\alpha$.
>
> - A: $30 - T_A = 3.0(0.20\,\alpha)$
> - B: $T_B - 40 = 4.0(0.10\,\alpha)$
> - Drum: $0.20\,T_A - 0.10\,T_B = 0.040\,\alpha$
>
> Substituting the first two into the third gives $2.0 = 0.20\,\alpha$. So:
>
> - $\alpha = 10\ \text{rad/s}^2$
> - $a_A = 2.0\ \text{m/s}^2$ downward
> - $a_B = 1.0\ \text{m/s}^2$ upward
> - $T_A = 24\ \text{N}$ and $T_B = 44\ \text{N}$
>
> **(c)** $T_B$ is larger, even though A's side drives the motion. The rule "the driving side has the larger tension" holds only when **both ropes act at the same radius**. The general rule compares torques: $T_A(0.20) = 4.8\ \text{N·m}$ exceeds $T_B(0.10) = 4.4\ \text{N·m}$. The difference, $0.40\ \text{N·m}$, equals $I\alpha$.
>
> **Takeaway:** when a setup is unfamiliar, go back to the basics. Choose the axis, find each lever arm, write one equation per body, then link the motions through each radius.
