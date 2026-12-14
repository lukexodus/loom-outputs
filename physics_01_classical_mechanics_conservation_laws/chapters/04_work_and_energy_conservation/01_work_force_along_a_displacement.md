## Work: Force Along a Displacement

### Advance Organizer

You can already predict motion by drawing a free-body diagram, applying $\Sigma F = ma$ and stepping forward in time. That gets long when forces change along the way. This chapter builds a shortcut that follows **what each force does along the path**. The first piece is a number called **work**.

| You already have | This unit adds | Coming next |
| --- | --- | --- |
| Forces as arrows on a free-body diagram | How much of each arrow acts *along the movement* | What that does to an object's speed |

Three tools to reload:

- **Free-body diagram:** a sketch of one chosen object showing every force on it, each from a named agent.
- **Vector components:** an arrow can be replaced by an $x$ part and a $y$ part, each with a sign.
- **Signed area:** area under a rate graph gives an accumulated change, and area below the axis counts as negative.

Two terms are new. The **point of application** is the spot where a force touches or acts on the object. **Perpendicular** means at $90^\circ$, and **parallel** means along the same line.

> [!question] Entry Prediction  
> An upward force supports a 10 kg box in three situations. In each, is the work done by that force positive, negative or zero? Commit to all three.
>
> - **A.** Your hands hold the box still for 60 s.
> - **B.** Your hands carry it 5 m horizontally at constant velocity.
> - **C.** A lift floor carries it 3 m upward at constant velocity.

> [!check]- Answer & Why  
> **A: zero.** The box does not move.
>
> **B: zero.** The force points up and the movement is sideways, so no part of the force lies along the movement.
>
> **C: positive.** The force and the movement both point up.
>
> If A or B surprised you, you were probably judging by tiredness. The physics quantity depends on the force and the movement of the point where it acts.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: pulling a crate with a slanted rope

You pull a crate with 50 N along a rope angled $36.9^\circ$ above the floor, and the crate moves 4 m horizontally. For this angle, $\cos\theta = 0.8$ and $\sin\theta = 0.6$.

Split the pull into two parts:

- Along the floor: $50 \times 0.8 = 40$ N. This part points the way the crate goes.
- Straight up: $50 \times 0.6 = 30$ N. This part is perpendicular to the movement.

Only the along-the-movement part counts:

$$
W_{\text{pull}} = (40\ \text{N})(4\ \text{m}) = 160\ \text{J}
$$

The unit **joule** (J) is one newton-metre: $1\ \text{J} = 1\ \text{N·m} = 1\ \text{kg·m}^2/\text{s}^2$.

#### 2. Representational: read the sign from the arrows

Draw the force $\vec F$ and the displacement $\vec d$ with their tails together. Then look at the "shadow" the force casts on the line of the displacement. This shadow is called the **projection**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" role="img" aria-label="Sign of work from arrow geometry (svg_diagram)">  
<title>Sign of work from arrow geometry (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="240" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Sign of work from arrow geometry (svg_diagram)</text>  
<line x1="40" y1="170" x2="180" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="180,170 168,165 168,175" fill="`#111111`" />  
<line x1="40" y1="170" x2="120" y2="110" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="120,110 113.4,121.2 107.4,113.2" fill="`#1d4ed8`" />  
<line x1="120" y1="110" x2="120" y2="184" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="40" y1="184" x2="120" y2="184" stroke="`#b91c1c`" stroke-width="5" />  
<text x="110" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ &lt; 90°: W &gt; 0</text>  
<line x1="260" y1="170" x2="380" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="380,170 368,165 368,175" fill="`#111111`" />  
<line x1="260" y1="170" x2="260" y2="70" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="260,70 255,82 265,82" fill="`#1d4ed8`" />  
<circle cx="260" cy="184" r="4" fill="`#b91c1c`" />  
<text x="315" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ = 90°: W = 0</text>  
<line x1="510" y1="170" x2="610" y2="170" stroke="`#111111`" stroke-width="3" />  
<polygon points="610,170 598,165 598,175" fill="`#111111`" />  
<line x1="430" y1="170" x2="510" y2="170" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="510" y1="170" x2="430" y2="110" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="430,110 442.6,113.2 436.6,121.2" fill="`#1d4ed8`" />  
<line x1="430" y1="110" x2="430" y2="184" stroke="`#555555`" stroke-dasharray="4 4" />  
<line x1="430" y1="184" x2="510" y2="184" stroke="`#b91c1c`" stroke-width="5" />  
<text x="515" y="214" text-anchor="middle" font-size="14" fill="`#111111`">θ &gt; 90°: W &lt; 0</text>  
<text x="320" y="234" text-anchor="middle" font-size="12" fill="`#111111`">black = displacement, blue = force, red = shadow of force</text>  
</svg>

#### 3. Abstract: the rule

For a **constant** force and a **straight-line** displacement:

$$
W = F\,d\cos\theta
$$

Here $F$ and $d$ are magnitudes (never negative) and $\theta$ is the angle between the two arrows. The sign comes entirely from $\cos\theta$. Work is a **scalar**: a single number, possibly negative, with no direction.

This "multiply one arrow by the other's shadow" operation is the **dot product**:

$$
W = \vec F \cdot \vec d = F\,d\cos\theta = F_x\,\Delta x + F_y\,\Delta y
$$

**Why the component form works:** the displacement is its $x$ leg plus its $y$ leg, placed tip to tail. Their shadows on the force's line add up to the shadow of the whole displacement. The $x$ leg contributes $F_x\Delta x$ and the $y$ leg contributes $F_y\Delta y$.

**Check with numbers.** Take $\vec F = (40, 30)$ N and $\vec d = (3, 4)$ m.

- Components: $W = (40)(3) + (30)(4) = 240$ J.
- Geometry: the magnitudes are 50 N and 5 m. The arrows sit at $36.9^\circ$ and $53.1^\circ$, so $\theta = 16.2^\circ$ and $\cos\theta \approx 0.96$. Then $W = 50 \times 5 \times 0.96 = 240$ J.

#### Worked Example: every force on the crate

The same 10 kg crate is pulled 4 m to the right. The kinetic friction coefficient is $\mu_k = 0.25$.

**Step 1: find the forces.** Work needs each force's size and direction, so start with the free-body diagram. Vertically there is no acceleration:

$$
N + 30 - (10)(9.8) = 0 \Rightarrow N = 68\ \text{N}
$$

Notice that $N$ is **not** $mg = 98$ N, because the rope carries part of the load. Friction is then $f_k = 0.25 \times 68 = 17$ N.

**Step 2: compare each arrow with the displacement.** Do this before multiplying, so you know the sign to expect.

| Force | Angle to displacement | Work |
| --- | --- | --- |
| Rope pull, 50 N | $36.9^\circ$ | $50 \times 4 \times 0.8 = +160$ J |
| Friction, 17 N | $180^\circ$ | $17 \times 4 \times (-1) = -68$ J |
| Normal, 68 N | $90^\circ$ | $0$ |
| Gravity, 98 N | $90^\circ$ | $0$ |

**Step 3: add them.** Work values are signed numbers, so they add directly: $+92$ J. As a check, the net force is $40 - 17 = 23$ N forward, and $23 \times 4 = 92$ J.

#### Faded Example: a block sliding down a ramp

A 5 kg block slides 2 m **down** a fixed $36.9^\circ$ ramp with $\mu_k = 0.5$.

> [!question] Fill in the steps  
> **Given:** $N = mg\cos\theta = 49 \times 0.8 = 39.2$ N.
>
> 1. Find the friction force and its work.
> 2. Find the angle between gravity and the displacement, then gravity's work.
> 3. Find the normal force's work and the total.

> [!check]- Answer & Why
>
> 1. $f_k = 0.5 \times 39.2 = 19.6$ N, pointing up the ramp, opposite the motion. $W_f = -19.6 \times 2 = -39.2$ J.
> 2. Gravity points straight down and the motion is $36.9^\circ$ below horizontal, so the angle between them is $53.1^\circ$, with cosine $0.6$. $W_g = 49 \times 2 \times 0.6 = +58.8$ J.
> 3. $W_N = 0$ because $N$ is perpendicular to the ramp surface. The total is $+19.6$ J.
>
> The angle in $W = Fd\cos\theta$ is between **the force and the displacement**. It is not automatically the ramp angle.

---

### When the Force Changes: Area Under the Graph

You push a crate along a line. You push with 40 N for 2 m, ease off steadily to zero over the next 2 m, then pull **back** with 10 N for the last 2 m while it is still moving forward.

No single value of $F$ describes this trip. Cut it into thin steps $\Delta x$. Within one step the force is nearly constant, so that step's work is about $F_x\,\Delta x$, which is the area of a thin strip. Adding the strips gives the area under the graph. This is the same move you used to get $\Delta x$ from a $v$–$t$ graph.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 280" role="img" aria-label="Work as signed area on a force-position graph (svg_diagram)">  
<title>Work as signed area on a force-position graph (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="280" fill="`#ffffff`" />  
<text x="300" y="22" text-anchor="middle" font-size="15" fill="`#111111`">Work as signed area (svg_diagram)</text>  
<polygon points="60,200 60,60 220,60 380,200" fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2" />  
<rect x="380" y="200" width="160" height="35" fill="`#fecaca`" stroke="`#b91c1c`" stroke-width="2" />  
<line x1="220" y1="60" x2="220" y2="200" stroke="`#1d4ed8`" stroke-dasharray="4 4" />  
<line x1="60" y1="200" x2="570" y2="200" stroke="`#111111`" stroke-width="2" />  
<line x1="60" y1="40" x2="60" y2="250" stroke="`#111111`" stroke-width="2" />  
<text x="20" y="42" font-size="13" fill="`#111111`">Fx (N)</text>  
<text x="52" y="65" text-anchor="end" font-size="13" fill="`#111111`">40</text>  
<text x="52" y="205" text-anchor="end" font-size="13" fill="`#111111`">0</text>  
<text x="52" y="240" text-anchor="end" font-size="13" fill="`#111111`">−10</text>  
<text x="220" y="216" text-anchor="middle" font-size="13" fill="`#111111`">2</text>  
<text x="380" y="192" text-anchor="middle" font-size="13" fill="`#111111`">4</text>  
<text x="540" y="192" text-anchor="middle" font-size="13" fill="`#111111`">6</text>  
<text x="575" y="218" text-anchor="middle" font-size="13" fill="`#111111`">x (m)</text>  
<text x="140" y="135" text-anchor="middle" font-size="15" fill="`#111111`">+80 J</text>  
<text x="265" y="170" text-anchor="middle" font-size="15" fill="`#111111`">+40 J</text>  
<text x="460" y="223" text-anchor="middle" font-size="15" fill="`#111111`">−20 J</text>  
</svg>

| Segment | Shape | Signed area | Why this sign |
| --- | --- | --- | --- |
| 0 to 2 m | Rectangle | $40 \times 2 = +80$ J | Push is along the motion |
| 2 to 4 m | Triangle | $\tfrac12 \times 2 \times 40 = +40$ J | Weaker, but still along the motion |
| 4 to 6 m | Rectangle | $-10 \times 2 = -20$ J | Force opposes the motion |

The total is $W = +100$ J. Multiplying the starting force by the whole distance, $40 \times 6 = 240$ J, would be wrong.

**Invariant:** the work done by a force equals the signed area under its $F_x$–$x$ graph, where $F_x$ is the component along the line of motion. The "below the axis is negative" reading assumes motion toward increasing $x$. Travelling the other way reverses the sign of each area.

---

### First-Principles Mechanism & Misconceptions

#### Why only the parallel part?

Work is a **definition**, chosen to measure how much a force acts along a movement. The perpendicular part of a force can bend a path, as the inward force does in circular motion, but it pushes neither forward nor backward along that path.

#### Choosing a method

```mermaid
flowchart TD
    A[Pick one force on one object] --> B{Does its point of application move?}
    B -- No --> Z[W = 0]
    B -- Yes --> C{Is the force always perpendicular to the motion?}
    C -- Yes --> Z
    C -- No --> D{Constant force and straight displacement?}
    D -- Yes --> E[F d cos theta, or Fx dx + Fy dy]
    D -- No --> F[Signed area: force component along motion against distance]
```

#### Misconception 1: "Holding a heavy box does work on it"

> [!question] Predict  
> You hold a box for ten minutes and your arms burn. A shelf holds an identical box at the same height for a year. Which does more work on its box?

> [!check]- Answer & Why  
> **Refute:** neither does any. Both boxes have zero displacement. The shelf does the same supporting job with no fuel or power supply at all, so supporting a weight cannot by itself require work on it.
>
> **Repair:** your tiredness is real, but it comes from inside your muscles. Tiny molecular grips repeatedly pull, let go and grab again to keep the tension up, using fuel each time. That internal activity is not work done **on the box**.

#### Misconception 2: "The normal force never does work"

> [!question] Predict  
> A 60 kg person stands in a lift that speeds up **upward** at $1.2\ \text{m/s}^2$ while rising 3 m. How much work does the floor's normal force do?

> [!check]- Answer & Why  
> **Refute:** it is not zero. The floor pushes up and the person moves up, so the arrows are parallel.
>
> **Repair:** $N - mg = ma$ gives $N = 60(9.8 + 1.2) = 660$ N, so $W_N = 660 \times 3 = +1980$ J. Gravity does $-588 \times 3 = -1764$ J.
>
> "Normal" means perpendicular to the **surface**. It does zero work only when it is also perpendicular to the **movement**. Also, $N$ here is 660 N, not $mg = 588$ N.

#### Boundary conditions

- **$Fd\cos\theta$ needs a constant force**, in both size and direction, and a straight displacement. Otherwise use small steps.
- **Follow the point of application.** When you start walking without slipping, ground friction speeds you up, yet the planted sole does not move while friction acts on it. That friction does no work on you. Treating your whole body as one point hides this.
- **Displacement depends on the observer.** This unit measures it from the ground. Someone riding in the lift sees the box stay put and would calculate zero work.
- **Flipping your positive axis does not flip the sign of work.** Both $F_x$ and $\Delta x$ change sign, so their product does not.

---

### Contrasting Cases

| Case | Arrow geometry | Work | What it teaches |
| --- | --- | --- | --- |
| Friction on a box sliding to a stop | Opposite the motion | Negative | Force opposes displacement |
| Static friction on a 20 kg crate riding, without slipping, on a truck that speeds up at $2\ \text{m/s}^2$ for 5 m | 40 N along the motion | $+200$ J | Friction can do positive work |
| String tension on a ball in a horizontal circle | Always perpendicular to velocity | Zero | A real force and real motion can still give zero |
| **Non-example:** straining against a wall | No displacement | Zero | Effort is not work |
| **Non-example:** a "force of the throw" on a puck gliding on frictionless ice | No such force exists | Nothing to calculate | Motion does not need a forward force |

For the last row, name the agent. Nothing is pushing the puck forward after release, so that arrow does not belong on the diagram.

---

### Exit Check (Unassisted Production)

Answer each one on paper before opening it.

> [!question] 1. Mechanism recall  
> A classmate says "work is force times distance." Name two things this misses.

> [!check]- Answer & Why  
> First, only the force component **along** the displacement counts, which is why a perpendicular force gives zero. Second, the result has a **sign**, negative when that component opposes the movement. Also, the simple product only applies to a constant force. A changing force needs the area under its graph.

> [!question] 2. Discrimination  
> Give the sign of the work and a reason.
>
> - (a) Gravity on a rising ball
> - (b) Gravity on a satellite in a circular orbit
> - (c) Road's normal force on a parked car
> - (d) Air drag on a skydiver at terminal velocity

> [!check]- Answer & Why
>
> - (a) **Negative:** gravity points down and the ball moves up.
> - (b) **Zero:** the inward pull is perpendicular to the velocity at every instant.
> - (c) **Zero:** there is no displacement.
> - (d) **Negative:** drag points up and the skydiver moves down. Zero net force and constant speed do not make each individual force's work zero.

> [!question] 3. Novel transfer  
> A rope lowers a 20 kg crate 4 m. The crate speeds up downward at $1.8\ \text{m/s}^2$. Find the work done by the rope and by gravity.

> [!check]- Answer & Why  
> Taking down as positive: $mg - T = ma$, so $T = 20(9.8 - 1.8) = 160$ N.
>
> $W_T = -160 \times 4 = -640$ J, because tension points up while the crate moves down.
>
> $W_g = +196 \times 4 = +784$ J.
>
> Setting $T = mg$ would be wrong, because the crate is accelerating.

> [!question] 4. Graph transfer and spiral link  
> A motor's force on a cart falls steadily from $+30$ N at $x = 0$ to $-10$ N at $x = 8$ m. The cart moves in the $+x$ direction throughout. Find the total work. At what position is the accumulated work greatest? Which earlier graph method is this?

> [!check]- Answer & Why  
> The force drops 5 N per metre, so it crosses zero at $x = 6$ m.
>
> The positive area is $\tfrac12(6)(30) = 90$ J and the negative area is $\tfrac12(2)(10) = 10$ J, so the total is $+80$ J.
>
> Accumulated work peaks at $x = 6$ m, at 90 J, because every strip after that is negative.
>
> This is accumulation as signed area, as when you found $\Delta x$ from a $v$–$t$ graph.

> [!question] 5. Vector link  
> A constant force $(10, 8)$ N acts on an object that moves from position $(1, 5)$ m to $(7, 2)$ m in a straight line. Find the work, and explain how the $y$ parts affect it.

> [!check]- Answer & Why  
> The displacement is final minus initial: $\vec d = (6, -3)$ m.
>
> $W = (10)(6) + (8)(-3) = 60 - 24 = +36$ J.
>
> The $y$ force points up while the object moves down in $y$, so that part contributes negatively. The $x$ contribution is larger, so the total is positive.

---

### Retention Anchors

**Primitives**

- Constant force, straight path: $W = \vec F\cdot\vec d = Fd\cos\theta = F_x\Delta x + F_y\Delta y$
- Changing force: $W$ = signed area under force-along-motion against position
- $1\ \text{J} = 1\ \text{N·m}$

**Causal edges**

- Force has a part along the motion → positive work
- Force has a part against the motion → negative work
- Force perpendicular to the motion, or point of application not moving → zero work

**Refuted**

- ✗ "Tiring means work." A shelf supports a box with no fuel supply.
- ✗ "Normal force never does work." A rising lift floor does positive work.
- ✗ "Normal force equals $mg$." Solve for it from $\Sigma F = ma$.

**One-line habit:** name the force, draw it tail to tail with the displacement, predict the sign, then calculate.
