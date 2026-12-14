## Cold-Scenario Synthesis

### Advance Organizer

**Where you are.** This is the last unit of classical mechanics. You already have the tools: forces, energy, momentum, angular momentum and oscillations.

**The problem solved here.** A new problem does not announce which tool it needs. You will practise choosing a model, rebuilding its equations and checking your own answer.

**Refreshers**

- **Static equilibrium:** an object that stays at rest has zero net force ($\Sigma F=0$) and zero net torque, or turning effect ($\Sigma\tau=0$).
- **Massive pulleys:** $\Sigma\tau=I\alpha$, and the rope tensions on the two sides can differ, where $I$ measures resistance to spin change and $\alpha$ is angular acceleration.
- **Three ledgers:** energy, momentum and angular momentum each have their own condition for staying constant.
- **Oscillation energy:** with no friction, energy passes back and forth between motion and spring while the total stays fixed.
- **Pendulums:** the simple timing result relies on $\sin\theta\approx\theta$, which works only for small angles in radians.

> [!question] Entry Prediction  
> Two frictionless ramps each drop 2.5 m. One is straight and one is scoop-shaped. A block starts from rest at the top of each.
>
> Which is the same on both ramps: the **bottom speed**, the **travel time**, both or neither? Write down your reason.

> [!check]- Answer & Why  
> Only the **bottom speed** is necessarily the same. The height drop fixes how much gravitational energy becomes motion energy. The shape decides *when* the block gets fast. A steep start builds speed early, so the travel time can differ.

### Concrete-to-Abstract Model

#### Two look-alike problems

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 200" role="img">  
 <title>Straight ramp and curved ramp with equal height (svg_diagram)</title>  
 <g fill="none" stroke="#888" stroke-width="3">  
 <path d="M30,40 L220,150 L30,150 Z" />  
 <path d="M320,40 C330,125 390,150 510,150 L320,150 Z" />  
 </g>  
 <rect x="34" y="28" width="16" height="16" fill="`#e08a2e`" transform="rotate(30 42 36)" />  
 <rect x="320" y="26" width="16" height="16" fill="`#e08a2e`" />  
 <g fill="#888" font-family="sans-serif" font-size="14">  
 <text x="36" y="110">2.5 m</text>  
 <text x="150" y="143">30°</text>  
 <text x="326" y="110">2.5 m</text>  
 <text x="30" y="175">A: length 5.0 m. Find the TIME.</text>  
 <text x="320" y="175">B: curved. Find the bottom SPEED.</text>  
 <text x="30" y="195">(svg_diagram)</text>  
 </g>  
</svg>

**Ramp A needs forces, because time is asked.** The slope is constant, so the acceleration is constant.

- Along the ramp: $mg\sin30^\circ = ma$, so $a = 4.9\ \text{m/s}^2$.
- From rest, distance is the area under the speed–time graph: $L=\tfrac12 at^2$.
- So $t=\sqrt{2L/a}=\sqrt{10/4.9}\approx 1.43\ \text{s}$.

Perpendicular to the ramp there is no acceleration, so $N=mg\cos30^\circ$. Here $N$ is the surface's push at right angles to itself. For a 1.0 kg block it is 8.5 N, not the 9.8 N weight.

**Ramp B needs energy, because the slope keeps changing.** There is no single acceleration to use.

- The surface push is always at right angles to the motion, so it does no work.
- Gravity's stored energy becomes motion energy: $mgh=\tfrac12 mv^2$.
- So $v=\sqrt{2gh}=\sqrt{49}=7.0\ \text{m/s}$.

The energy equation contains no time. It cannot tell you how long the trip takes.

#### The choosing procedure

Three words first. The **system** is the set of objects you keep accounts for. A **snapshot** is one chosen instant. **External** means coming from outside the system.

```mermaid
flowchart TD
    S{"Is the scene inside our models?"}
    S -->|no| Z["Stop and name what is missing"]
    S -->|yes| A["Name the system, snapshots and unknown. Split into stages"]
    A --> B{"For this stage: brief hit, stick or burst?"}
    B -->|yes| C{"External impulse negligible?"}
    C -->|yes| D["Linear momentum. Add kinetic energy only if elastic"]
    C -->|no| E{"External angular impulse about some axis negligible?"}
    E -->|yes| F["Angular momentum about that axis"]
    E -->|no| X["The outside impulse must be known"]
    B -->|no| G{"What is asked or happening?"}
    G -->|"force, acceleration or time"| H["Net force = ma, net torque = I alpha"]
    G -->|"speed, height or stretch without time"| I["Energy ledger with work and heat"]
    G -->|"object stays at rest"| J["Net force = 0 and net torque = 0"]
    G -->|"back-and-forth timing"| K["Restoring force, then angular frequency"]
```

An **impulse** is force accumulated over time, and it changes momentum. An **angular impulse** is torque accumulated over time, and it changes angular momentum. A hit is **elastic** if the total motion energy is unchanged. A **restoring force** pushes back toward the resting position.

The diagram is a starting guide. Some questions need two tools in a row, such as energy for a speed and then forces for the push on a curved track.

**The invariant:** the unknown, and what stays constant during each stage, choose the model. The picture does not.

#### Rebuild, don't recall

Remember a small kit and derive the rest when you need it.

| Start from | You can rebuild |
| --- | --- |
| Velocity and acceleration as slopes, change as area | Motion with constant acceleration |
| $\Sigma F=ma$ and work $=F_{\parallel}\Delta x$ | Motion energy $\tfrac12mv^2$ |
| $\Sigma F=ma$ and equal, opposite interaction forces | Momentum conservation |
| $\Sigma\tau=I\alpha$ and $I=\Sigma mr^2$ | Angular momentum changes |
| $\Sigma F=ma$ and spring force $-kx$ | Oscillation timing |

You also need the force rules themselves: weight $mg$, spring force $-kx$, sliding friction $\mu_kN$ and the static friction limit $\mu_sN$.

**Sample rebuild (constant net force along a line).** Start with distance as average velocity times time:

$$
\Delta x=\frac{v_0+v}{2}\,t,\qquad t=\frac{v-v_0}{a}
$$

Substitute for $t$, then multiply both sides by $ma$:

$$
\Sigma F\,\Delta x=\tfrac12mv^2-\tfrac12mv_0^2
$$

The left side is net work. The right side is the change in motion energy.

#### Audit every answer: ULSS

Apply it to Ramp A's result, $t=\sqrt{2L/(g\sin\theta)}$.

| Check | Question | Ramp A |
| --- | --- | --- |
| **Units** | Do they match the unknown? | $\sqrt{\text{m}/(\text{m/s}^2)}=\text{s}$ |
| **Limits** | Do extreme cases behave? | Flat ramp: time grows without limit. Vertical: free fall |
| **Signs** | Does direction make sense? | Time is positive |
| **Size** | Is it believable? | 5 m at an average 3.5 m/s takes about 1.4 s |

Passing an audit does not prove an answer right. Failing one tells you something is wrong.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: slide, stick, squash

A 1.0 kg block slides from rest down a frictionless curved ramp of height 2.5 m. On the flat, frictionless floor it hits and sticks to a resting 1.0 kg block. That block is attached to a relaxed, light spring fixed to a wall, with $k=200$ N/m.

**Find** the greatest compression and the time from impact to reach it.

**Plan.** There are three stages: slide, hit, squash. Each gets its own justification.

**Stage 1: slide.** Take the block and Earth as the system. There is no friction and no time is asked, so use energy.

$$
m_1gh=\tfrac12m_1v^2\quad\Rightarrow\quad v=7.0\ \text{m/s}
$$

**Stage 2: hit.** Take both blocks. The hit is so brief that the spring barely compresses, so its impulse is negligible. Sticking creates heat and dents, so use momentum, not motion energy.

$$
m_1v=(m_1+m_2)V\quad\Rightarrow\quad V=3.5\ \text{m/s}
$$

**Stage 3: squash.** Take the blocks and spring. Now no energy leaves, so motion energy becomes spring energy. Call the greatest compression $A$, the amplitude.

$$
\tfrac12(2.0)(3.5)^2=\tfrac12(200)A^2\quad\Rightarrow\quad A=0.35\ \text{m}
$$

**Timing.** Energy has no clock, so return to force: $-kx=Ma$, with $M=2.0$ kg. This gives $a=-(k/M)x$. Matching $a=-\omega^2x$ gives $\omega=\sqrt{k/M}=10$ rad/s. Here $\omega$ is the angular frequency, the rate at which the oscillation's cycle angle advances.

Going from the relaxed point to greatest compression is one quarter cycle:

$$
t=\frac{\pi/2}{\omega}\approx0.157\ \text{s}
$$

**Audit.** $A=V\sqrt{M/k}$ has units of metres. A stiffer spring gives less compression. Both results are positive, and 35 cm is believable for this speed and mass.

**The tempting shortcut.** Writing $m_1gh=\tfrac12kA^2$ gives 0.49 m, which is too large. It skips the sticking hit, where 24.5 J of motion energy drops to 12.25 J. The other half becomes heat and deformation.

#### Faded example: the heavy pulley

A string wraps around a pulley and holds a hanging 2.0 kg block. The pulley has mass 3.0 kg, all at its rim (outer edge). Its axle is frictionless and the string does not slip. The block falls 1.96 m from rest.

Given setup, with down positive for the block and $R$ the pulley radius:

- Block: $mg-T=ma$
- Pulley: $TR=I\alpha$
- Link: $a=R\alpha$

> [!question] Finish it  
> Rebuild $I$. Then find $a$, the string tension $T$ and the fall time. Check the result with a second method.

> [!check]- Answer & Why  
> All the pulley mass $M$ is at distance $R$, so $I=\Sigma mr^2=MR^2$.
>
> The pulley equation becomes $TR=MR^2(a/R)$, so $T=Ma$. Adding this to the block equation gives:
>
> $$
> a=\frac{mg}{m+M}=3.92\ \text{m/s}^2,\qquad T=Ma\approx11.8\ \text{N}
> $$
>
> From $1.96=\tfrac12at^2$, we get $t=1.00$ s and $v=3.92$ m/s.
>
> **Energy check:** $mgh\approx38.4$ J. The block's $\tfrac12mv^2$ plus the pulley's $\tfrac12I\omega^2=\tfrac12Mv^2$ also totals 38.4 J.
>
> **Why $T$ is less than 19.6 N:** the block accelerates downward, so the upward pull must be smaller than its weight. A massless pulley would give $a=g$ and $T=0$.

#### Misconception repair

**"It's a ramp, so I use the ramp method."** There is no single ramp method. Ramp A asked for time and had constant acceleration, so forces worked. Ramp B asked for speed on a changing slope, so energy worked.

**"A moving block carries a forward force."** This is the *impetus fallacy*. Test it on a block sliding *up* a frictionless ramp after release. The only forces are Earth's pull and the ramp's push. No agent pushes it up the slope. It keeps moving because it already has velocity, while gravity's along-slope part reduces that velocity.

### Exit Check (Production & Transfer)

Use blank paper and no formula sheet.

> [!question] 1. The struck pendulum  
> A light rod 1.0 m long hangs from a frictionless pivot, with a 1.0 kg ball at its bottom end. A 1.0 kg lump of clay moving horizontally at 7.0 m/s hits the rod **halfway down** and sticks. Treat the ball and clay as points and ignore the rod's mass.
>
> 1. Which law applies during the hit? Explain why linear momentum does or does not work.
> 2. Find the greatest swing angle.
> 3. Later, friction has reduced the swinging to a tiny amount. Find its period.
> 4. Would that period be accurate for the first swing?
>
> Audit your answers.

> [!check]- Answer & Why  
> **1. Angular momentum about the pivot.** The pivot can deliver a sideways impulse, so the linear momentum of rod, ball and clay need not stay constant. That force acts *at* the pivot, so it has no lever arm and no torque there. Gravity also has no torque while the rod hangs vertically.
>
> $$
> I=(1.0)(1.0)^2+(1.0)(0.5)^2=1.25\ \text{kg·m}^2
> $$
>
>
>
> $$
> mur=I\omega\quad\Rightarrow\quad(1.0)(7.0)(0.5)=1.25\,\omega\quad\Rightarrow\quad\omega=2.8\ \text{rad/s}
> $$
>
> Linear momentum falls from 7.0 to 4.2 kg·m/s, which shows that the pivot did push.
>
> **2. Energy, after the hit.** The ball rises $1.0(1-\cos\theta)$ and the clay rises $0.5(1-\cos\theta)$.
>
> $$
> \tfrac12(1.25)(2.8)^2=(9.8)(1.0+0.5)(1-\cos\theta)
> $$
>
> This gives $\cos\theta=2/3$, so $\theta\approx48^\circ$. Energy is valid here because the sticking is over and the pivot is frictionless.
>
> **3. Restoring torque.** $-14.7\sin\theta=1.25\,\alpha$. For small angles, $\alpha\approx-11.76\,\theta$. Matching this to $\alpha=-\Omega^2\theta$ gives $\Omega=3.43$ rad/s, where $\Omega$ is the oscillation's angular frequency. The period is $2\pi/\Omega\approx1.83$ s.
>
> **4. Not fully.** At $48^\circ$, or 0.84 rad, $\sin\theta$ is noticeably smaller than $\theta$. The restoring torque is weaker than the approximation assumes, so the true period is somewhat longer.
>
> **Audit:** a faster lump would swing higher, as expected. The hit loses most of the motion energy (24.5 J to 4.9 J), so a start-to-finish energy equation would fail.

> [!question] 2. Is it in scope?  
> Which of these can you solve with this course's models? Say why.
>
> - (a) The average force on a puck, given its mass, velocity change and contact time.
> - (b) The flow pattern of water swirling down a drain.
> - (c) The momentum of a particle at 90% of light speed.
> - (d) How a car's metal crumples during a crash.
> - (e) The behaviour of an electron inside an atom.

> [!check]- Answer & Why  
> **Only (a).** Impulse equals change in momentum, so average force is that change divided by contact time.
>
> - (b) is **fluid flow**: neighbouring parts of a liquid move differently and interact continuously.
> - (c) is **relativistic**, meaning near light speed, where $p=mv$ is no longer accurate.
> - (d) involves **strong deformation**. Momentum can relate speeds before and after a crash, but it cannot predict the crumpled shape.
> - (e) is **quantum**, the physics of very small systems, where a particle following one definite path is not an adequate model.

### Retention Anchors

**Core primitives**

- System, snapshots, stages and unknown.
- Force rules, $\Sigma F=ma$, $\Sigma\tau=I\alpha$ and equal, opposite interactions.
- Energy, momentum and angular momentum ledgers.

**Causal edges**

- Net force changes momentum.
- Net torque changes angular momentum.
- Work and other energy transfers across the system boundary change its total energy.
- A restoring force proportional to displacement produces sinusoidal (sine-shaped) oscillation.

**Boundary conditions**

- Constant-acceleration relations need constant acceleration.
- Each conservation law needs its own condition, checked for each stage.
- The small-angle pendulum result needs small swings.
- Fluid flow, strong deformation, near-light speeds and quantum systems need other models.

**Final habit:** choose, justify, rebuild, solve, audit.
