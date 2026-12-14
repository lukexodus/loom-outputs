## Forces & Torques on Current Loops

### Advance Organizer

**Where this sits.** Chapter 4, Unit 45 of 77. You know the magnetic force on **one moving charge**. A current is a huge number of moving charges, so this unit adds those forces along a wire, then around a closed loop.

**Refreshers**

- **ch00.it06 (cross product and torque):** $\vec a\times\vec b$ has size $ab\sin\phi$ and a right-hand-rule direction, and torque $\vec\tau=\vec r\times\vec F$ measures the twisting effect of a force applied at position $\vec r$ from an axis.
- **ch03.it01 (current):** $I=dq/dt$ is the charge passing a point per second, and conventional current points the way positive charge would move.
- **ch04.it01 (magnetic force):** a charge $q$ moving at velocity $\vec v$ in a magnetic field $\vec B$ feels $\vec F=q\,\vec v\times\vec B$.

**Problem solved.** Why does a current-carrying coil between magnets twist, and how can that twist be made to continue as a motor?

**Model assumptions.** The coil is flat and rigid, the current $I$ is held at a given value, and $\vec B$ is the magnet's field. Unless stated otherwise, $\vec B$ is **uniform**, meaning it has the same size and direction everywhere the coil goes.

> [!question] Entry Prediction  
> A rectangular coil sits between a magnet's north pole (left) and south pole (right), so $\vec B$ points to the right. The flat face of the coil is horizontal, and the coil carries a steady current. It is free to move in any way.
>
> Which happens when the current is switched on?  
> **(a)** It slides toward one pole. **(b)** It twists without sliding. **(c)** It slides and twists. **(d)** Nothing, because the forces all cancel.
>
> Commit to a letter and one reason.

> [!check]- Answer & Why  
> **(b).** The forces on opposite sides are equal and opposite, so their sum is zero and the coil's center does not accelerate. Two of those forces act along **different lines**, so they still twist it.
>
> If you chose (d), you checked the force sum but not the torque sum. These are separate questions.

### Concrete-to-Abstract Model

#### Step 1: From one charge to a whole wire

Take a straight piece of wire of length $L$. At any instant it contains some amount $Q$ of mobile charge, drifting at the drift velocity $\vec v_d$ (the slow average velocity of the charge carriers).

1. All of $Q$ passes out of the end in the time $\Delta t=L/v_d$.
2. So the current is $I=Q/\Delta t=Qv_d/L$, which rearranges to $Qv_d=IL$.
3. The total magnetic force is $\vec F=Q\,\vec v_d\times\vec B$.

Define $\vec L$ as a vector with the wire's length, pointing **along the conventional current**. Then:

$$
\boxed{\vec F = I\,\vec L\times\vec B}\qquad F=ILB\sin\phi
$$

Here $\phi$ is the angle between the wire and the field. This is the **force on a wire**. It applies to a straight piece with the same $\vec B$ all along it.

**Concrete numbers.** The unit of $B$ is the tesla, $1\ \text{T}=1\ \text{N/(A·m)}$. A $0.10$ m wire carrying $2.0$ A across a $0.50$ T field feels $F=(2.0)(0.10)(0.50)=0.10$ N. If the wire lies **along** the field, $\sin\phi=0$ and the force is zero.

#### Step 2: Bend the wire into a rectangle

The rectangle has two sides of length $a$ **parallel to the axle** (the line it can spin about) and two sides of width $b$ crossing the axle.

The picture below looks straight down the axle. The coil appears as a slanted line, and the two sides of length $a$ appear as circles. The symbol ⊙ means current out of the page, and ⊗ means current into the page.

The arrow $\hat n$ is the unit vector perpendicular to the coil's face. To find its direction, curl your right-hand fingers along the current; your thumb points along $\hat n$. The angle $\theta$ is measured between $\hat n$ and $\vec B$.

**Figure: end view of the coil (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" aria-label="End view of a current loop in a uniform field, showing opposite forces on two sides that produce a clockwise torque">  
<rect x="10" y="60" width="50" height="200" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="35" y="166" text-anchor="middle" font-size="22" fill="currentColor">N</text>  
<rect x="460" y="60" width="50" height="200" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="485" y="166" text-anchor="middle" font-size="22" fill="currentColor">S</text>  
<line x1="90" y1="30" x2="420" y2="30" stroke="`#1c7ed6`" stroke-width="2" />  
<polygon points="432,30 418,24 418,36" fill="`#1c7ed6`" />  
<line x1="90" y1="295" x2="420" y2="295" stroke="`#1c7ed6`" stroke-width="2" />  
<polygon points="432,295 418,289 418,301" fill="`#1c7ed6`" />  
<text x="440" y="35" font-size="16" fill="`#1c7ed6`">B</text>  
<line x1="173.4" y1="110" x2="346.6" y2="210" stroke="currentColor" stroke-width="5" />  
<circle cx="260" cy="160" r="4" fill="currentColor" />  
<text x="250" y="182" text-anchor="end" font-size="13" fill="currentColor">axle</text>  
<circle cx="173.4" cy="110" r="12" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="173.4" cy="110" r="3" fill="currentColor" />  
<text x="155" y="115" text-anchor="end" font-size="14" fill="currentColor">side 1 (out)</text>  
<circle cx="346.6" cy="210" r="12" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M339 202 L354 218 M354 202 L339 218" stroke="currentColor" stroke-width="2" />  
<text x="366" y="215" font-size="14" fill="currentColor">side 2 (in)</text>  
<line x1="173.4" y1="97" x2="173.4" y2="60" stroke="`#d9480f`" stroke-width="4" />  
<polygon points="173.4,48 167,62 180,62" fill="`#d9480f`" />  
<text x="185" y="70" font-size="16" fill="`#d9480f`">F1</text>  
<line x1="346.6" y1="223" x2="346.6" y2="260" stroke="`#d9480f`" stroke-width="4" />  
<polygon points="346.6,272 340,258 353,258" fill="`#d9480f`" />  
<text x="358" y="258" font-size="16" fill="`#d9480f`">F2</text>  
<line x1="260" y1="160" x2="299" y2="92.4" stroke="`#2f9e44`" stroke-width="3" />  
<polygon points="305,82 303.8,95.1 294.2,89.6" fill="`#2f9e44`" />  
<text x="290" y="78" text-anchor="end" font-size="15" fill="`#2f9e44`">n̂</text>  
<path d="M295 160 A35 35 0 0 0 277.5 129.7" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="298" y="142" font-size="14" fill="currentColor">θ</text>  
<line x1="173.4" y1="160" x2="260" y2="160" stroke="currentColor" stroke-width="1.5" stroke-dasharray="4 4" />  
<line x1="173.4" y1="124" x2="173.4" y2="160" stroke="currentColor" stroke-width="1.5" stroke-dasharray="4 4" />  
<text x="216" y="156" text-anchor="middle" font-size="12" fill="currentColor">(b/2) sin θ</text>  
<path d="M320.2 74 A105 105 0 0 1 358.7 124.1" fill="none" stroke="`#d9480f`" stroke-width="2" />  
<polygon points="362.1,133.5 364.3,122 353.1,126.2" fill="`#d9480f`" />  
<text x="362" y="100" font-size="16" fill="`#d9480f`">τ (clockwise)</text>  
</svg>

#### Step 3: Add the four side forces

| Side | Force | Effect |
| --- | --- | --- |
| Side 1 (length $a$) | $IaB$, up | twists clockwise |
| Side 2 (length $a$) | $IaB$, down | twists clockwise |
| Front crossing side (width $b$) | along the axle, one way | cancels the back side |
| Back crossing side (width $b$) | along the axle, the other way | cancels the front side |

**Net force.** Up cancels down, and front cancels back. The total is **zero**.

**Torque.** The crossing sides push parallel to the axle, so they cannot turn the coil about it. Sides 1 and 2 each have a **lever arm** (the perpendicular distance from the axle to the line of the force) of $(b/2)\sin\theta$. Both twist the same way:

$$
\tau = 2\times(IaB)\times\frac b2\sin\theta = I\,(ab)\,B\sin\theta = IAB\sin\theta
$$

where $A=ab$ is the coil's area. This is the **torque on a loop**.

#### Step 4: Name the invariant

Stacking $N$ identical turns multiplies every force by $N$. Collect everything that belongs to the coil into one vector, the **magnetic dipole moment**:

$$
\boxed{\vec\mu = NIA\,\hat n}\qquad\text{units: A·m}^2
$$

Then, in a uniform field:

$$
\boxed{\vec F_{\text{net}}=0 \qquad \vec\tau=\vec\mu\times\vec B \qquad \tau=\mu B\sin\theta}
$$

The torque turns $\vec\mu$ **toward** $\vec B$.

These results hold for a flat loop of **any shape**:

- **Force:** $\vec F_{\text{net}}=I\left(\sum\Delta\vec L\right)\times\vec B$. Walking all the way around a closed loop returns you to the start, so $\sum\Delta\vec L=0$.
- **Torque:** slice the loop into thin rectangles carrying the same current. Shared edges carry opposite currents and cancel, leaving the outline, while the rectangle areas add to $A$.

**Connection to ch01.it05.** An electric dipole (charges $+q$ and $-q$) in a uniform electric field also feels zero net force but a torque that lines it up with the field. The current loop borrows the name "dipole" because it responds to an outside field in the same way.

The diagram below shows the causal chain.

```mermaid
flowchart LR
    I["Current I around a closed loop"] --> S["Force I L × B on each side"]
    B["Uniform field B"] --> S
    S --> Z["Vector sum of forces = 0"]
    S --> T["Forces act along different lines"]
    Z --> C["Center of mass does not accelerate"]
    T --> R["Torque = μ × B"]
    R --> A["μ is turned toward B"]
```

#### Runnable experiment: check the sum yourself

This script builds the four sides, applies $N I\vec L\times\vec B$ to each, and adds the forces and torques. A positive torque means clockwise in the figure. The last lines preview the next idea by averaging over a full turn, with and without reversing the current.

```python
from math import sin, cos, radians

N, I, a, b, B = 50, 2.0, 0.10, 0.060, 0.30   # turns, A, m, m, T

def cross(u, v):
    return (u[1]*v[2] - u[2]*v[1], u[2]*v[0] - u[0]*v[2], u[0]*v[1] - u[1]*v[0])

def coil(theta_deg, current):
    t = radians(theta_deg)
    x, y, h = -b/2*sin(t), b/2*cos(t), a/2
    corners = [(x, y, -h), (x, y, h), (-x, -y, h), (-x, -y, -h)]
    net, clockwise = [0, 0, 0], 0
    for start, end in zip(corners, corners[1:] + corners[:1]):
        L = [e - s for s, e in zip(start, end)]
        mid = [(s + e) / 2 for s, e in zip(start, end)]
        F = [N * current * c for c in cross(L, (B, 0, 0))]
        net = [p + q for p, q in zip(net, F)]
        clockwise -= cross(mid, F)[2]
    return net, clockwise

for theta in (90, 30, 0, -30):
    net, tau = coil(theta, I)
    print(theta, [round(f, 6) + 0 for f in net], round(tau, 4) + 0)

angles = [k + 0.5 for k in range(360)]
steady = sum(coil(d, I)[1] for d in angles) / 360
switched = sum(coil(d, I if sin(radians(d)) > 0 else -I)[1] for d in angles) / 360
print("average, no commutator:", round(steady, 4) + 0)
print("average, commutator:   ", round(switched, 4))
```

Output:

```plaintext
90 [0.0, 0.0, 0.0] 0.18
30 [0.0, 0.0, 0.0] 0.09
0 [0.0, 0.0, 0.0] 0.0
-30 [0.0, 0.0, 0.0] -0.09
average, no commutator: 0.0
average, commutator:    0.1146
```

#### Step 5: Keep it turning with a commutator

With a fixed current, the torque is $\mu B\sin\theta$. The coil turns toward $\theta=0$, overshoots because it is already moving, and $\theta$ becomes negative. Now $\sin\theta<0$, so the torque **reverses** and slows the coil. It swings back and forth about $\theta=0$, much like the restoring pattern $x''=-\omega^2x$ for small angles, and friction eventually stops it there.

A **commutator** fixes this. It has two parts:

- A **split ring**: a metal ring cut into two insulated halves that spin with the coil, each joined to one end of the coil's wire.
- Two **brushes**: stationary contacts, connected to the source, that rub against the ring.

Every half turn, at $\theta=0^\circ$ and $180^\circ$, each brush crosses onto the other half-ring. The current **in the coil** reverses, so $\vec\mu$ flips. The torque then keeps the same rotation sense:

$$
\tau=\mu B\,\lvert\sin\theta\rvert
$$

```mermaid
flowchart TD
    A["Torque pushes clockwise"] --> B["Coil reaches θ = 0: torque is zero"]
    B --> C["Momentum carries the coil past"]
    B --> D["Brushes swap half-rings"]
    D --> E["Coil current reverses, so μ flips"]
    C --> F["Torque is still clockwise"]
    E --> F
    F --> G["Half a turn later the swap repeats"]
    G --> A
```

**Boundary.** A single coil has **dead spots** where the torque is zero. A motor at rest exactly there may not start. Practical motors use several coils set at different angles, which also smooths the torque.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** $N=50$, $a=0.10$ m, $b=0.060$ m, $I=2.0$ A, $B=0.30$ T.  
**Find:** the net force, the torque at $\theta=90^\circ$ and $30^\circ$, and the average torque with a commutator.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Force on one long side, all turns | $NIaB=(50)(2.0)(0.10)(0.30)=3.0$ N | Each side is perpendicular to $\vec B$, so $\sin\phi=1$ |
| 2. Net force | $3.0-3.0=0$ N | Opposite currents give opposite forces |
| 3. Lever arm at $90^\circ$ | $(0.030)\sin90^\circ=0.030$ m | Torque needs the perpendicular distance |
| 4. Torque at $90^\circ$ | $2(3.0)(0.030)=0.18$ N·m | Both sides twist the same way |
| 5. Check with $\mu$ | $\mu=(50)(2.0)(0.0060)=0.60$ A·m², so $\mu B=0.18$ N·m | An independent route to the same value |
| 6. Torque at $30^\circ$ | $(0.18)\sin30^\circ=0.090$ N·m | The forces are unchanged but the lever arm is halved |

**Average torque with a commutator.** The torque pattern repeats every half turn, so average over $0$ to $\pi$:

$$
\bar\tau=\frac1\pi\int_0^\pi \mu B\sin\theta\,d\theta=\frac{2\mu B}{\pi}=\frac{2(0.18)}{\pi}\approx0.115\ \text{N·m}
$$

This agrees with the script.

**Unit check:** $\text{A·m}^2\times\text{T}=\text{A·m}^2\times\dfrac{\text N}{\text{A·m}}=\text{N·m}$.

#### Faded example

> [!question] Complete steps 2 to 5  
> A coil has $N=20$, $a=0.080$ m (parallel to the axle), $b=0.050$ m, $I=1.5$ A, in $B=0.40$ T. It is at $\theta=53.1^\circ$, where $\sin\theta=0.80$.
>
> 1. **Done for you:** force on each long side $=NIaB=(20)(1.5)(0.080)(0.40)=0.96$ N.
> 2. Lever arm of each long side $=$ ______
> 3. Total torque $=$ ______
> 4. Check using $\mu B\sin\theta$: ______
> 5. If the current is reversed by hand, what happens to the net force and the torque?

> [!check]- Answer & Why  
> 2. $(b/2)\sin\theta=(0.025)(0.80)=0.020$ m. Use half the width, because the axle runs through the middle.  
> 3. $\tau=2(0.96)(0.020)=0.0384$ N·m. There are two sides, and their torques add.  
> 4. $\mu=(20)(1.5)(0.080\times0.050)=0.12$ A·m², so $\tau=(0.12)(0.40)(0.80)=0.0384$ N·m.  
> 5. The net force stays zero. The torque keeps its size but reverses direction, because both side forces flip while their positions stay the same.

#### Misconception repair

**Misconception 1: "Each side feels a force, so the whole loop accelerates."**

Newton's second law for a whole object uses the **vector sum** of external forces: $\vec F_{\text{net}}=M\vec a_{\text{cm}}$, where $M$ is the mass and $\vec a_{\text{cm}}$ is the acceleration of the center of mass. In a uniform field the sum is zero, so $\vec a_{\text{cm}}=0$. A loop initially at rest may rotate, but its center stays put. The individual forces are still real and can stretch or squeeze the coil.

**Where this breaks: a non-uniform field.** At $\theta=90^\circ$, suppose the upward-force side sits in $0.50$ T and the other in $0.40$ T. For one turn with $I=2.0$ A and $a=0.10$ m, the forces are $0.10$ N up and $0.08$ N down. The net force is $0.02$ N up. This is a simplified local picture, since real non-uniform fields usually change direction as well as size.

**Misconception 2: "A DC motor keeps spinning with the same loop current all the time."**

DC means the **source** pushes one way. If the **coil** current also never reversed, the torque $\mu B\sin\theta$ would be positive for half a turn and negative for the other half. Its average over a full turn is zero. The commutator converts the one-way source current into a coil current that reverses every half turn.

**A related puzzle.** The magnetic force does no work on a point charge, yet a motor does mechanical work. The energy comes from the source that maintains the current, not from the magnet. The detailed energy accounting needs ideas from later in the course.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without looking back, explain to a classmate why a rectangular coil in a uniform field twists but does not move sideways. Then explain why the twisting would reverse without a commutator. Use the words **force**, **line of action** and **lever arm**.

> [!check]- Answer & Why  
> Opposite sides carry current in opposite directions, so $I\vec L\times\vec B$ gives equal and opposite **forces**. Their sum is zero, so the center does not accelerate. The forces on the two sides parallel to the axle have different **lines of action**, so each has a **lever arm** and both twist the same way.
>
> After the coil passes $\theta=0$, the forces keep their directions, but the two sides have swapped positions relative to the field-aligned line through the axle. The torque therefore points the other way. Reversing the coil current at that moment reverses both forces and keeps the rotation sense.

> [!question] 2. Transfer: steering a satellite  
> A small satellite turns itself using a flat **circular** coil with $N=200$, radius $0.10$ m and $I=0.50$ A, in Earth's field of about $3.0\times10^{-5}$ T. Treat the field as uniform across the coil.
>
> (a) Find the maximum torque and the coil orientation that gives it.  
> (b) Can this coil push the satellite into a higher orbit?  
> (c) Name one rotation it cannot produce at this instant.

> [!check]- Answer & Why  
> (a) $\mu=NI\pi r^2=(200)(0.50)\pi(0.10)^2\approx3.14$ A·m². So $\tau_{\max}=\mu B\approx9.4\times10^{-5}$ N·m, when $\hat n$ is perpendicular to $\vec B$ (the coil's face contains the field direction). The shape does not matter beyond its area.
>
> (b) No, not in this model. A uniform field gives zero net force on a closed loop, so the coil can rotate the satellite but not shift its center.
>
> (c) It cannot twist the satellite **about the direction of $\vec B$**. $\vec\tau=\vec\mu\times\vec B$ is always perpendicular to $\vec B$.

> [!question] 3. Transfer: the wrong ring  
> A builder replaces the split ring with **two complete rings**, one joined to each end of the coil, with one brush on each. The source is DC. The coil starts at rest at $\theta=90^\circ$. Describe its motion, with and without friction.

> [!check]- Answer & Why  
> Each end of the coil stays connected to the same terminal, so the coil current **never reverses**. The torque is $\mu B\sin\theta$, which always pulls $\hat n$ back toward $\vec B$.
>
> Without friction, the coil swings between $\theta=+90^\circ$ and $-90^\circ$, fastest at $\theta=0$. With friction, the swings shrink and it settles with $\hat n$ along $\vec B$. It does not run as a motor. The wires can turn without tangling, but turning contacts alone do not switch the current.

### Retention Anchors

**Core primitives**

| Idea | Relation | Meaning |
| --- | --- | --- |
| Force on a wire | $\vec F=I\vec L\times\vec B$ | $\vec L$ points along the conventional current |
| Magnetic dipole moment | $\vec\mu=NIA\hat n$ | Right-hand curl sets $\hat n$ |
| Torque on a loop | $\vec\tau=\vec\mu\times\vec B$ | Turns $\vec\mu$ toward $\vec B$ |
| Commutator | Reverses coil current each half turn | Keeps the torque in one rotation sense |

**Causal edges**

- Current in a field → force on each side.
- Opposite forces → zero sum; separate lines of action → torque.
- Rotation past alignment + fixed current → torque reverses.
- Rotation past alignment + commutator → current reverses → torque sense is preserved.

**Boundary conditions**

- **Zero net force** requires a closed loop in a **uniform** field. A non-uniform field can push the whole loop.
- **Zero torque** occurs when $\vec\mu$ is parallel to $\vec B$ (stable: a small tilt is corrected) or opposite to it (unstable: a small tilt grows).
- $\vec F=I\vec L\times\vec B$ applies directly to a straight piece in one field value; otherwise, add up short pieces.
- The motor description assumes the current's size is given. It does not yet say what sets that current while the coil spins.
