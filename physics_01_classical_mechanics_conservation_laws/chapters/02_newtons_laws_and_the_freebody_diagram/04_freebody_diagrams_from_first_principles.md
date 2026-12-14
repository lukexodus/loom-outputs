## Free-Body Diagrams from First Principles

### Advance Organizer

**Goal.** Take a scene you have never seen, decide which object you are asking about, draw every force on it, and turn the drawing into two equations.

**What you already have**

- A **reference frame** (from *Frames, Position, and Displacement*) fixes which directions count as positive.
- The **Second Law** says the net force on a mass sets its acceleration: $\Sigma\vec F = m\vec a$.
- The **Third Law** says that when A pushes on B, B pushes back on A with an equal, opposite force of the same type, and the two act on *different* bodies.

**New in this unit**

1. **Choosing the system:** deciding which object the diagram is about.
2. **Force inventory:** finding every force on it.
3. **Diagram to equations:** turning arrows into signed components.

A **free-body diagram** (FBD) is a drawing of one object, shrunk to a dot, with an arrow for each force acting *on* it. "Free" means the surroundings are erased and only their pushes and pulls remain.

**When to use it.** Use it when you need an acceleration or an unknown force, the object can be treated as a point, and you watch from an **inertial frame** (a viewpoint that is not speeding up, slowing or turning, such as the ground, to a good approximation).

> [!question] Entry Prediction  
> A hockey puck has left the stick and is sliding to the right on perfectly smooth ice. Ignore air. Which forces act on it?
>
> - **A.** Gravity down, ice up, and a "force of motion" to the right
> - **B.** Gravity down and ice up only
> - **C.** Gravity down, ice up, and an arrow labelled $ma$ to the right
>
> Commit to one, and say what is causing each arrow.

> [!check]- Answer & Why  
> **B.** Earth pulls the puck down and the ice pushes it up. Nothing pushes it to the right. The stick did push it, but that push ended when contact ended.
>
> **Why A fails:** no object is supplying the "force of motion". The puck keeps moving because, by the First Law, velocity stays the same when the net force is zero.
>
> **Why C fails:** $ma$ is not a push or a pull. It is what the forces add up to. Here they add to zero, so $a = 0$.

---

### Conceptual Why + Worked Example

#### The scene

A worker pushes a 20 kg crate to the right across a level floor. Her hands push with 50 N, aimed 37° **below** horizontal. The floor rubs backward on the crate with 10 N and pushes up on it with 226 N. Earth pulls it down with 196 N. Ignore air. **Find the crate's acceleration.**

Two terms first. The floor's push at right angles to its surface is the **support push** (physicists call it the *normal force*, where "normal" means perpendicular). Its rubbing force along the surface is **friction**.

Treat all these sizes as measured values. The next unit explains where gravity's size and the support push come from.

#### Step 1: Choose the system

Draw an imaginary closed loop around the **crate alone**. What is inside is the **system**. Everything else is the surroundings.

*Why:* in $\Sigma\vec F = m\vec a$, the loop decides all three things: whose mass $m$ is, whose acceleration $\vec a$ is, and which forces go into the sum.

#### Step 2: Set the frame

Take $+x$ to the right and $+y$ up, fixed to the floor.

*Why:* every arrow needs a sign, and a sign means nothing until a positive direction is stated.

#### Step 3: Take the force inventory

First walk around the loop and ask **"What touches it?"** Each touch can supply a **contact force**. Then ask **"What acts without touching?"** These are **long-range forces**. In this unit's scenes, that means gravity.

| Force on the crate | Agent (by what?) | Kind | Direction | Size |
| --- | --- | --- | --- | --- |
| Hand push | Worker's hands | contact | 37° below $+x$ | 50 N |
| Support push | Floor | contact | $+y$ | 226 N |
| Friction | Floor | contact | $-x$ | 10 N |
| Gravity | Earth | long-range | $-y$ | 196 N |

Air also touches the crate, but we have chosen to ignore it.

*Why sweep this way:* it gives you a finite list to check, so you neither forget a force nor invent one.

#### Step 4: Draw the diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 280" width="100%" style="max-width:460px" role="img">  
<title>Free-body diagram of the crate (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2.5" fill="none">  
<line x1="200" y1="150" x2="200" y2="35" />  
<line x1="200" y1="150" x2="200" y2="250" />  
<line x1="200" y1="150" x2="135" y2="150" />  
<line x1="200" y1="150" x2="272" y2="204" />  
<line x1="200" y1="150" x2="290" y2="150" stroke-width="1" stroke-dasharray="4 4" />  
<path d="M230 150 A30 30 0 0 1 224 168" stroke-width="1" />  
<line x1="385" y1="60" x2="425" y2="60" stroke-width="1.5" />  
<line x1="385" y1="60" x2="385" y2="22" stroke-width="1.5" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<circle cx="200" cy="150" r="6" />  
<polygon points="200,35 195,47 205,47" />  
<polygon points="200,250 195,238 205,238" />  
<polygon points="135,150 147,145 147,155" />  
<polygon points="272,204 259,201 265,193" />  
<text x="10" y="18">Crate FBD (svg_diagram)</text>  
<text x="210" y="50">floor on crate (support) 226 N</text>  
<text x="190" y="264" text-anchor="end">Earth on crate 196 N</text>  
<text x="128" y="145" text-anchor="end">floor on crate</text>  
<text x="128" y="162" text-anchor="end">(friction) 10 N</text>  
<text x="278" y="207">hands on crate 50 N</text>  
<text x="238" y="167">37°</text>  
<text x="428" y="64">+x</text>  
<text x="378" y="17">+y</text>  
</g>  
</svg>

*Arrow lengths are not to scale.* All tails start at the dot, and every label reads "**agent on system**".

#### Step 5: Split each arrow into components

Use $\cos 37^\circ \approx 0.80$ and $\sin 37^\circ \approx 0.60$.

| Force on the crate | $x$ component (N) | $y$ component (N) |
| --- | --- | --- |
| Hands | $+50(0.80) = +40$ | $-50(0.60) = -30$ |
| Support | $0$ | $+226$ |
| Friction | $-10$ | $0$ |
| Gravity | $0$ | $-196$ |
| **Sum** | $+30$ | $0$ |

*Why:* perpendicular components do not mix, so one vector equation becomes two ordinary equations.

#### Step 6: Write both equations and solve

$$
\Sigma F_x = ma_x:\qquad 40 - 10 = 20\,a_x
$$

$$
\Sigma F_y = ma_y:\qquad 226 - 30 - 196 = 20\,a_y
$$

The first gives $a_x = 1.5\ \text{m/s}^2$, to the right. Units check: $\text{N/kg} = \text{m/s}^2$.

The second gives $a_y = 0$. This matches the scene, since the crate neither sinks into the floor nor lifts off it.

Notice that the floor pushes with **226 N**, while Earth pulls with **196 N**. The floor's support is not automatically equal to gravity. Here the floor must also balance the downward part of the hand push.

#### Two arrows that do not belong

**Wrong arrow 1: the crate's push back on the hands.** The Third Law says it exists, but it acts *on the hands* and changes *their* motion. If you wrongly add it (50 N, up and to the left), the $x$ equation becomes $40 - 10 - 40 = 20a_x$, giving $a_x = -0.5\ \text{m/s}^2$. The same mistake would cancel every push anyone ever made.

**Wrong arrow 2: "$ma$" drawn as a force.** Here $ma_x = 30$ N. Adding it as an arrow gives $40 - 10 + 30 = 60 = 20a_x$, so $a_x = 3.0\ \text{m/s}^2$, double the true value. No agent supplies it. It belongs on the right side of the equation only.

Run every candidate arrow through this filter:

```mermaid
flowchart TD
    A["Candidate arrow"] --> B{"Can you name what exerts it?"}
    B -->|No| X["Reject: ma or force of motion"]
    B -->|Yes| C{"Does it act ON the system?"}
    C -->|No| Y["Reject: belongs on another diagram"]
    C -->|Yes| D{"Is the agent OUTSIDE the loop?"}
    D -->|No| Z["Reject: internal force"]
    D -->|Yes| E["Draw it"]
```

#### Moving the loop changes the diagram

Ana (50 kg) pushes Ben (75 kg) with 150 N on smooth ice. Take $+x$ from Ana toward Ben. Only horizontal forces are listed.

| Loop around | Horizontal forces on the system | Result |
| --- | --- | --- |
| Ben | Ana on Ben, $+150$ N | $a_\text{Ben} = +2.0\ \text{m/s}^2$ |
| Ana | Ben on Ana, $-150$ N | $a_\text{Ana} = -3.0\ \text{m/s}^2$ |
| Both | none from outside | the two pushes are internal |

With both inside the loop, the Third Law pair is inside too, and its two forces add to zero. To find the push, or either skater's acceleration, the loop must go around **one skater**.

---

### Faded Example

> [!question] Complete the drone diagram  
> A 2.0 kg drone is currently moving at 8 m/s toward $+x$. Earth pulls it down with 19.6 N. Its spinning rotors interact with the air, and the air pushes on the drone with 25 N, tilted 37° **from the vertical** toward $+x$. A headwind also pushes on the drone's body with 5.0 N toward $-x$. Find $a_x$ and $a_y$.
>
> **System (given):** the drone. **Frame (given):** $+x$ forward, $+y$ up.
>
| Force on the drone | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Earth on drone | $0$ | $-19.6$ |
| ______ | ______ | ______ |
| ______ | ______ | ______ |
| **Sum** | ______ | ______ |
>
> $x$ equation: ______ $= (2.0)\,a_x$
>
> $y$ equation: ______ $= (2.0)\,a_y$
>
> Also decide: does the 8 m/s add a row?

> [!check]- Answer & Why
>
| Force on the drone | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Earth on drone | $0$ | $-19.6$ |
| Air on drone (through rotors) | $25(0.60) = +15$ | $25(0.80) = +20$ |
| Air on drone (headwind) | $-5.0$ | $0$ |
| **Sum** | $+10$ | $+0.4$ |
>
> $10 = 2.0\,a_x$, so $a_x = 5.0\ \text{m/s}^2$.
>
> $0.4 = 2.0\,a_y$, so $a_y = 0.20\ \text{m/s}^2$.
>
> **Why sine gives $x$ here:** the angle is measured from the vertical, so the side next to the angle points along $y$. Read the triangle each time instead of assuming that cosine means $x$.
>
> **Why 8 m/s adds nothing:** velocity describes the drone's state. It is not a push by any agent.
>
> **Why the drone's push on the air is absent:** it acts on the air, not on the drone.

---

### Boundary Conditions & Failure Modes

#### 1. The dot forgets *where* forces act

Lay a ruler on a smooth table. Push its two ends with equal 3 N forces in opposite directions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 160" width="100%" style="max-width:460px" role="img">  
<title>Top view of a ruler with opposite pushes at its two ends (svg_diagram)</title>  
<rect x="80" y="70" width="300" height="18" fill="none" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2.5">  
<line x1="95" y1="135" x2="95" y2="90" />  
<line x1="365" y1="23" x2="365" y2="68" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<polygon points="95,90 90,102 100,102" />  
<polygon points="365,68 360,56 370,56" />  
<circle cx="230" cy="79" r="4" />  
<text x="105" y="128">3 N</text>  
<text x="375" y="40">3 N</text>  
<text x="230" y="150" text-anchor="middle">Top view (svg_diagram): net force is zero, yet the ruler spins</text>  
</g>  
</svg>

The point diagram correctly says that the ruler's middle does not accelerate. It cannot say that the ruler starts to spin. When rotation matters, you must also record where each force acts, which a later chapter covers.

#### 2. An accelerating viewpoint

In a braking bus you seem to be "thrown forward". No agent pushes you forward. You tend to keep your velocity while the bus loses its own. Draw the diagram from the ground frame, where the only horizontal forces on you come from things touching you, and they point backward.

#### 3. One loop, different accelerations

A single $m\vec a$ with one shared $\vec a$ needs all parts of the system to accelerate together. The two skaters do not, so draw them separately.

#### 4. Ignored forces

"Ignore air" is a modelling choice. State it. If air noticeably affects the motion, a diagram without it gives wrong numbers.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper with a loop, a labelled diagram and both equations before opening the keys.

> [!question] Problem: the slowing trunk  
> A 40 kg trunk slides **to the right** on a level floor and loses 2.0 m/s of speed each second. A mover pushes on it with 50 N, aimed 37° below the rightward horizontal. Earth pulls the trunk with 392 N. The floor's support push is 422 N. The trunk presses down on the floor with 422 N. Ignore air.
>
> Find the size of the friction force $f$ on the trunk. Use $\cos 37^\circ \approx 0.80$ and $\sin 37^\circ \approx 0.60$.

> [!check]- Answer & Why  
> **Loop:** the trunk. **Frame:** $+x$ right, $+y$ up.
>
| Force on the trunk | $x$ (N) | $y$ (N) |
| --- | --- | --- |
| Mover | $+40$ | $-30$ |
| Floor support | $0$ | $+422$ |
| Floor friction | $-f$ | $0$ |
| Earth | $0$ | $-392$ |
>
> The trunk is slowing while moving in $+x$, so $a_x = -2.0\ \text{m/s}^2$.
>
> $$
> x:\quad 40 - f = 40(-2.0) = -80 \quad\Rightarrow\quad f = 120\ \text{N}
> $$
>
>
>
> $$
> y:\quad -30 + 422 - 392 = 0 = 40\,a_y
> $$
>
> **Why the net force points left:** net force follows acceleration, not velocity. The trunk moves right while the net force of $-80$ N points left.
>
> **Why "trunk presses on floor" is left out:** that force acts on the floor. It is the Third Law partner of the support push.

> [!question] Transfer: what pushes a car?  
> A 1200 kg car on a level road speeds up toward $+x$ at $1.5\ \text{m/s}^2$. Air pushes backward on it with 400 N. Earth pulls it down with 11 760 N, and the road's total support push is 11 760 N. The tyres grip without skidding.
>
> A friend draws a forward arrow labelled "engine force". With the loop around the whole car, is that right? Find the forward force on the car and name its agent.

> [!check]- Answer & Why  
> **The "engine force" arrow is wrong.** The engine is inside the loop, so whatever it does to other car parts is internal. The engine turns the wheels, the tyres push **backward on the road**, and the **road pushes forward on the tyres**. That outside force is friction.
>
> $$
> x:\quad F_\text{road} - 400 = (1200)(1.5) = 1800 \quad\Rightarrow\quad F_\text{road} = 2200\ \text{N}
> $$
>
>
>
> $$
> y:\quad 11\,760 - 11\,760 = 0 = 1200\,a_y
> $$
>
> **Why friction points forward:** it opposes the tyre surface slipping backward over the road, which need not be opposite to the car's motion. On very slippery ice the engine can spin the wheels while the car barely speeds up, because the road can supply very little forward push.
>
> The two vertical forces match here because no other force has a vertical part. The crate showed that this is not automatic.

---

### Retention Anchors

**Decision triggers**

| When you... | Do this |
| --- | --- |
| read a new scene | loop the object the question is about |
| have a loop | list what touches it, then add gravity |
| are about to draw an arrow | say "**by** what, **on** what?" |
| have a diagram | set axes, then write $\Sigma F_x = ma_x$ and $\Sigma F_y = ma_y$ |
| need a force between two bodies | loop just one of them |

**Invariants**

- Only outside forces acting **on** the system appear.
- Forces go on the diagram and the left side. $m\vec a$ goes on the right.
- Velocity can point one way while net force points another.

**Error traps**

- A "force of motion" has no agent.
- A force your object exerts belongs on the other object's diagram.
- A support push need not equal gravity's pull.
- A dot diagram cannot tell you whether something will spin.

**Next:** *Weight, Normal Force, and Scale Readings* examines the size of gravity's pull and how to find a support push from your diagram.
