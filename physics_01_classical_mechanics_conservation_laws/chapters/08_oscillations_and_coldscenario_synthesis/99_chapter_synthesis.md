## Chapter 8 Synthesis: Oscillations and Cold-Scenario Synthesis

### Cross-Unit Mental Model Map

**Start with one picture.** A lump of clay hits a block on a spring and sticks, and the block then swings back and forth. The hit and the swing are two different **stages**, so each needs its own rule.

**Check these words before you continue:**

- **Equilibrium:** the position where the net force is zero.
- **Amplitude ($A$):** the largest distance from equilibrium.
- **Period ($T$):** the time for one full cycle.
- **Angular frequency ($\omega$):** the turning rate of the matching circle, in rad/s, with $T = 2\pi/\omega$.
- **Stiffness ($k$):** the restoring force per metre of displacement.
- **Ledger:** a before-and-after account of momentum, angular momentum or energy.

```mermaid
flowchart TD
    A["Cold scenario: choose system, snapshots, stages, unknown"] --> B{"What happens in this stage?"}
    B -->|"Brief hit or sticking"| C["Momentum or angular momentum ledger<br/>(check its condition)"]
    B -->|"Back-and-forth motion"| D["Find equilibrium<br/>measure x from there"]
    D --> E["Restoring force proportional to displacement<br/>F = -kx"]
    P["Pendulum: tangential force -mg sin θ"] -->|"small angles only"| E
    E --> F["ΣF = ma gives a = -ω²x"]
    F --> G["Circle shadow<br/>x = A cos(ωt + φ)"]
    F --> H["Timing<br/>ω² = k/m, T = 2π/ω"]
    E --> I["Energy ledger<br/>K + U = ½kA²"]
    C -->|"gives the starting speed"| I
    I --> J["Amplitude, and speed at any x"]
    J --> G
    H --> G
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Momentum** vs **mechanical energy** ledger | A brief hit has negligible outside impulse (force × time) | No energy turns into heat or deformation, and no unaccounted outside work is done | Using energy across a sticking hit |
| **Linear** vs **angular** momentum | Outside forces give negligible impulse along a line | Outside torques give negligible angular impulse about an axis | Conserving a quantity without checking the axis or direction |
| **Energy** vs **$x(t)$** | You want speed at a *position* | You want position or direction at a *time* | Expecting energy to give the sign of $v$ or the time |
| **Maximum speed** vs **maximum acceleration** | At equilibrium: $v_{max}=\omega A$ | At turning points: $a_{max}=\omega^2 A$ | Saying "it stops, so the force is zero" |
| **$\omega$** vs **$f$** | You are working inside $\cos(\omega t+\varphi)$ | You are counting cycles per second: $f=\omega/2\pi$ | Using rad/s as if it were Hz |
| **Spring** vs **pendulum** period | $T=2\pi\sqrt{m/k}$: depends on mass and stiffness | $T\approx 2\pi\sqrt{L/g}$: depends on length and gravity | Putting bob mass into the pendulum period |
| **Energy** vs **small-angle formula** for a pendulum | Any release angle, for speed (with negligible drag) | Small swings, for period | Assuming both have the same angle limit |
| **Natural length** vs **equilibrium** | Finding the spring's actual stretch | Measuring $x$ for the oscillation | Leftover constant force in $a=-\omega^2x$ |

### Interleaved Practice Set

Try each problem before opening its answer. For each stage, say **which rule you chose and why** before calculating.

> [!question] Problem 1: Clay and block  
> A 0.50 kg block rests at equilibrium on a frictionless table, attached to a spring with $k = 60$ N/m. A 0.10 kg clay lump moving at 6.0 m/s along the spring's line hits the block and sticks. Find the amplitude, the period, and the time until the block first stops.

> [!check]- Answer & Why  
> **Stage 1, the hit (momentum).** The hit is brief, so the spring has almost no time to push.
>
> $$
> (0.10)(6.0) = (0.60)V \quad\Rightarrow\quad V = 1.0 \text{ m/s}
> $$
>
> **Stage 2, the swing (energy and timing).** The table is frictionless.
>
> $$
> \omega=\sqrt{60/0.60}=10 \text{ rad/s}
> $$
>
> The hit happens at equilibrium, so $V$ is the maximum speed.
>
> $$
> A = V/\omega = 0.10 \text{ m}, \qquad T = 2\pi/10 \approx 0.63 \text{ s}
> $$
>
> The first stop is a quarter cycle later: $T/4 \approx 0.16$ s.
>
> **Audit.** Kinetic energy falls from 1.8 J to 0.30 J during the hit. Setting 1.8 J equal to $\tfrac12kA^2$ would give about 0.24 m, which is too large.
>
> **If stuck:** separate "during the hit" from "after the hit".

> [!question] Problem 2: Hanging spring and a matching pendulum  
> A 0.40 kg mass hangs at rest from a light spring, stretching it 0.10 m. You pull it down another 0.030 m and release it. Use $g = 9.8$ m/s². Assume no damping and that the spring obeys $F=-kx$ in both stretch and compression.
>
> 1. Find the period, maximum speed and maximum acceleration.
> 2. What length of simple pendulum has the same period for small swings?
> 3. Both are taken to the Moon ($g = 1.6$ m/s²). What happens to each period?

> [!check]- Answer & Why  
> **Static stage (force balance).**
>
> $$
> k(0.10)=(0.40)(9.8) \quad\Rightarrow\quad k = 39.2 \text{ N/m}
> $$
>
> **Motion about the new equilibrium.** Here $A = 0.030$ m and $\omega^2 = k/m = 98$ s⁻².
>
> 1. $T = 2\pi/\sqrt{98} \approx 0.63$ s, $v_{max}=\omega A \approx 0.30$ m/s, and $a_{max}=\omega^2A \approx 2.9$ m/s².
> 2. $g/L = 98$, so $L = 0.10$ m. This equals the static stretch because both $k/m$ and $g/L$ equal $g/0.10$ here.
> 3. The spring period stays about 0.63 s because $m$ and $k$ are unchanged. The pendulum period becomes $\sqrt{9.8/1.6}\approx 2.5$ times longer, about 1.57 s.
>
> **Why.** Gravity moves the spring's centre but does not set its period. Gravity *is* the pendulum's restoring effect.
>
> **If stuck:** draw the forces at rest first, then displace the mass.

> [!question] Problem 3: Read the equation  
> A 2.0 kg block on a frictionless spring moves as $x = 0.20\cos(5t)$, with $x$ in metres and $t$ in seconds. When does it first reach $x = +0.10$ m? What is its velocity there, and how is the energy split?

> [!check]- Answer & Why  
> **Time (circle shadow).** $\cos(5t)=0.5$, so $5t=\pi/3$ and $t\approx 0.21$ s.
>
> **Speed (energy).**
>
> $$
> v_{\text{speed}}=\omega\sqrt{A^2-x^2}=5\sqrt{0.20^2-0.10^2}\approx 0.87 \text{ m/s}
> $$
>
> It started at $+0.20$ m and is heading toward the centre, so $v \approx -0.87$ m/s.
>
> **Energy.** $k=m\omega^2=50$ N/m and $E=\tfrac12kA^2=1.0$ J. At this point $U=0.25$ J and $K=0.75$ J.
>
> **Trap.** Half the distance does not mean one eighth of a period. The time here is $T/6$ because the speed changes along the way.
>
> **If stuck:** sketch the arrow on its circle at $60^\circ$.

> [!question] Problem 4: A large swing  
> A small bob on a light 1.0 m string is released from rest at $60^\circ$. Ignore drag and use $g = 9.8$ m/s². Find the speed and string tension at the bottom. Can you use $T=2\pi\sqrt{L/g}$ for the period?

> [!check]- Answer & Why  
> **Speed (energy, valid at this large angle).** The drop in height is $h=L(1-\cos60^\circ)=0.50$ m.
>
> $$
> v=\sqrt{2gh}\approx 3.1 \text{ m/s}
> $$
>
> **Tension (net force toward the pivot).** At the bottom the bob is moving on a circle.
>
> $$
> F_T - mg = \frac{mv^2}{L} \quad\Rightarrow\quad F_T = 2mg
> $$
>
> **Period.** The formula gives about 2.01 s, but this is only a small-angle estimate. At $60^\circ$ the ideal pendulum's period is about 7% longer, roughly 2.15 s.
>
> **Why.** The energy ledger never used $\sin\theta\approx\theta$. The period formula did.
>
> **If stuck:** ask which approximation each equation depends on.

### Novel Transfer Challenge

This uses a new setup, a **torsion pendulum**: a disc hanging from a wire that twists back and forth. You need torque (turning effect), rotational inertia $I$ (resistance to changes in spin) and $\Sigma\tau=I\alpha$. If any of these is shaky, review it first.

> [!question] The twisting disc and the dropped ring  
> A horizontal disc ($I=0.020$ kg·m²) hangs from a vertical wire. Twisting it by angle $\theta$ produces a restoring torque $\tau=-\kappa\theta$, where $\kappa = 0.50$ N·m/rad is the wire's twisting stiffness. It oscillates with angular amplitude 0.40 rad and no damping.
>
> A non-spinning ring ($I=0.060$ kg·m²) is lowered until it barely clears the disc, then dropped centrally onto it. It sticks quickly.
>
> Find the new period and amplitude if the drop happens:
>
> - **Case A:** as the disc passes through equilibrium
> - **Case B:** when the disc is momentarily at a turning point
>
> *Hint: which spring-block quantities do $\theta$, $I$ and $\kappa$ resemble?*

> [!check]- Answer & Why  
> **Map the pattern.** $x\to\theta$, $m\to I$, $k\to\kappa$. So $\omega=\sqrt{\kappa/I}$.
>
|  | Before | After |
| --- | --- | --- |
| $I$ (kg·m²) | 0.020 | 0.080 |
| $\omega$ (rad/s) | 5.0 | 2.5 |
| $T$ (s) | 1.26 | 2.51 |
>
> The new period is the **same in both cases**: four times the inertia doubles $T$.
>
> **Case A.** The disc's spin rate $\Omega$ is at its maximum: $\Omega=\omega\theta_{max}=2.0$ rad/s. (Here $\Omega$ is how fast the disc turns, while $\omega$ sets the timing of the oscillation.)
>
> Angular momentum about the wire is conserved through the brief sticking. Friction between disc and ring is internal, gravity gives no torque about this axis, and the wire torque is zero at equilibrium.
>
> $$
> (0.020)(2.0)=(0.080)\Omega' \quad\Rightarrow\quad \Omega'=0.50 \text{ rad/s}
> $$
>
>
>
> $$
> \theta'_{max}=\Omega'/\omega' = 0.50/2.5 = 0.20 \text{ rad}
> $$
>
> Energy falls from 0.040 J to 0.010 J. The missing 0.030 J leaves the mechanical ledger while the surfaces slip and stick.
>
> **Case B.** The disc and ring both have zero spin, so there is no slipping. The amplitude stays **0.40 rad** and the energy stays 0.040 J.
>
> **Audit.** The same ring changes the timing equally in both cases, but the energy loss depends on *when* it lands.
>
> **Ready to move on?** Explain without equations why A loses amplitude and B does not. Then predict what a spring-block does when clay drops vertically onto it at each of those two moments.
