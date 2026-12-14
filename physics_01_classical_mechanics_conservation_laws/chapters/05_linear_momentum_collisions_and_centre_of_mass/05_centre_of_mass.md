## Centre of Mass

### Advance Organizer

**Where this fits.** Earlier in this chapter you used momentum conservation to compare two snapshots: just before and just after a collision. That tells you the velocities afterwards, but not where the whole system travels as time passes. This unit gives you one tracking point for an entire system, the **centre of mass**. That point moves simply even when the insides are chaotic.

**The problem it solves.** A firework shell bursts into dozens of fragments flying in every direction. Following each fragment is hopeless. Yet one special point, an average of all the fragments' positions, keeps flying along the same smooth curve the intact shell would have followed.

**Two refreshers (one sentence each).**

- *ch01.it05:* Horizontal and vertical motion of a projectile run independently on one shared clock, so fall time depends only on the vertical motion.
- *ch05.it02:* Third-law pair forces are equal, opposite and last equally long, so total momentum of the interacting bodies changes only if something outside pushes.

**Three ideas this unit adds.**

1. **Mass-weighted average position**: the centre of mass is a calculated point, found by averaging positions with heavier bodies counting more.
2. **Total momentum = $M\vec v_{cm}$**: the system's momentum equals that of one particle with the total mass moving at the centre's velocity.
3. **Only external force accelerates the centre**: pushes between members of the system cannot change the centre's motion.

### Entry Prediction

> [!question] Commit before reading on  
> A 2 kg shell flies along a parabola over flat ground. Air resistance is negligible. Had it not burst, it would have landed **80 m** from the launch point. At the very top of its flight it bursts into two equal 1 kg pieces. Piece **A** has no horizontal motion after the burst, so it drops straight down and lands **40 m** from the launch point. Piece **B** keeps flying forward.
>
> Where does B land?  
> (a) 80 m, as if nothing happened to it  
> (b) 120 m  
> (c) 160 m  
> (d) It can't be determined without knowing the burst speeds

> [!check]- Answer & Why  
> **(b) 120 m.** The intact shell would have landed at 80 m. The pieces' average landing position stays at 80 m, and A landed 40 m short of that. So B must land 40 m beyond it: $(40 + 120)/2 = 80$. Option (d) is the tempting trap. The burst speeds look necessary, but the average-position idea lets you skip them entirely. Section 4b rebuilds this carefully, including the conditions under which it holds.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: two masses on a ruler

Take a very light ruler, which we treat as massless. Fix a 2 kg lump at the 0 m mark and a 6 kg lump at the 4 m mark. Rest the ruler on a fingertip. By experiment it balances at the **3 m** mark, three metres from the light lump and only one metre from the heavy one.

Now compute a *mass-weighted average position*. Multiply each position by its mass, add, and divide by the total mass:

$$
x_{cm} = \frac{2\cdot 0 + 6\cdot 4}{2+6} = \frac{24\ \text{kg·m}}{8\ \text{kg}} = 3\ \text{m}
$$

The units work: kg·m ÷ kg = m. The result is pulled toward the heavier lump. The distances also follow a pattern: $2\times 3 = 6\times 1 = 6$ kg·m.

*Why does balancing follow this arithmetic?* The honest answer needs rotation ideas that come in a later chapter. For now, treat the balance as a pointer and the **formula as the definition**. This unit tests what that definition predicts about *motion*.

#### Step 2. Representational: a worked table in two dimensions

**Worked example.** Three lumps sit at 2 kg at $(0,0)$, 3 kg at $(4,0)$ and 5 kg at $(0,6)$, with coordinates in metres. Find the centre of mass.

| Body | $m$ (kg) | $x$ (m) | $y$ (m) | $m\,x$ (kg·m) | $m\,y$ (kg·m) |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 0 | 0 | 0 | 0 |
| 2 | 3 | 4 | 0 | 12 | 0 |
| 3 | 5 | 0 | 6 | 0 | 30 |
| **Sum** | **10** |  |  | **12** | **30** |

1. **List each body's mass and coordinates.** Positions are vectors, so each component (x and y) is averaged separately.
2. **Multiply mass × coordinate in each row.** This is the weighting step: a body with more mass counts more.
3. **Add each column.** This gives $M = 10$ kg, $\sum m x = 12$ kg·m and $\sum m y = 30$ kg·m.
4. **Divide each sum by $M$.** $x_{cm} = 12/10 = 1.2$ m and $y_{cm} = 30/10 = 3.0$ m.
5. **Sense-check.** An average must lie between the smallest and largest value in each axis. $1.2$ is between 0 and 4, and $3.0$ is between 0 and 6. The point is pulled up toward the 5 kg lump, as expected.

> [!question] Faded example: finish the table  
> Three lumps sit at 1 kg at $(0,0)$, 1 kg at $(4,0)$ and 2 kg at $(0,3)$. Steps 1–3 are done: $M = 4$ kg and $\sum m x = 4$ kg·m. Complete $\sum m y$, then find $(x_{cm}, y_{cm})$ and run the sense-check.

> [!check]- Answer & Why  
> $\sum m y = 1\cdot 0 + 1\cdot 0 + 2\cdot 3 = 6$ kg·m. So $x_{cm} = 4/4 = 1$ m and $y_{cm} = 6/4 = 1.5$ m, giving $(1,\ 1.5)$. Sense-check: 1 is between 0 and 4, and 1.5 is between 0 and 3. The point sits closer to the heavy 2 kg lump than the midpoint of the three would. Each component is averaged on its own, which is why the work stays arithmetic.

#### Step 3. Abstract: the rule

For bodies with masses $m_1, m_2, \dots$ at position vectors $\vec r_1, \vec r_2, \dots$ and total mass $M = m_1 + m_2 + \cdots$:

$$
\vec r_{cm} = \frac{m_1\vec r_1 + m_2\vec r_2 + \cdots}{M} = \frac{\sum m_i \vec r_i}{M}
$$

In components, $x_{cm} = \sum m_i x_i / M$ and $y_{cm} = \sum m_i y_i / M$. For a continuous object, slice it into thin strips, each treated as a small mass, and add up as before. For a *uniform* object with a centre of symmetry, such as a uniform rod's middle, the average lands on that centre.

### First-Principles Mechanism & Misconceptions

#### 4a. From a position average to a force law

Ask what happens as time passes. Over a short interval $\Delta t$, each body's position changes by its own $\Delta\vec r_i$ (new minus old). The masses stay fixed. Rearrange the definition to $M\vec r_{cm} = \sum m_i\vec r_i$. Then the changes obey

$$
M\,\Delta\vec r_{cm} = \sum m_i\,\Delta\vec r_i.
$$

Divide both sides by $\Delta t$. Each side becomes a rate of change of position, which is a velocity:

$$
M\vec v_{cm} = \sum m_i\vec v_i = \vec P
$$

**Concept 2: total momentum $= M\vec v_{cm}$.**

Apply the same move to velocities. The rate of change of velocity is acceleration, and Newton's second law gives each body's $m_i\vec a_i$ as the net force on it:

$$
M\vec a_{cm} = \sum m_i\vec a_i = \sum(\text{net force on body } i)
$$

Split each body's net force into two kinds. **External** forces are pushes or pulls from agents outside the chosen system, such as Earth's gravity, the ground or a hand. **Internal** forces are pushes between members of the system. Internal forces come in third-law pairs: A pushes B with $\vec F$, and B pushes A with $-\vec F$. Both bodies are in your sum, so each pair adds to zero.

$$
\boxed{M\vec a_{cm} = \vec F_{ext,\,total}}
$$

**Concept 3: only external force accelerates the centre.** This is the same fact as ch05.it02. If $\vec F_{ext,total} = 0$, then $\vec v_{cm}$ and $\vec P$ are constant.

```mermaid
graph TD
  A["Each body: m_i a_i = external force + internal force"] --> B["Add up over all bodies in the chosen system"]
  B --> C["Internal forces are third-law pairs: equal, opposite, both inside the sum, so they total zero"]
  B --> D["External forces do not pair up inside the system, so they remain"]
  C --> E["M a_cm = total external force"]
  D --> E
  E --> F["No external force: v_cm constant and P constant"]
  E --> G["Only gravity: a_cm = g, so the centre follows a parabola"]
```

A subtlety from ch02.it03 matters here. Third-law partners act on *different bodies*, so they never cancel on a single body. That is exactly why each piece of an exploding shell speeds up. They cancel only after you choose a system that contains *both* bodies.

#### 4b. Worked trace: the entry-prediction shell

**Given** (take $g = 9.8$ m/s²): a 2 kg shell with horizontal speed 20 m/s, an apex 19.6 m up and 40 m from launch, and an intact range of 80 m. At the apex it bursts into two 1 kg pieces. Piece A has horizontal speed 0, and both pieces have zero vertical speed right after the burst.

1. **Check that the burst fits momentum.** Before the burst, horizontal momentum is $2\times 20 = 40$ kg·m/s. After it, $1\cdot 0 + 1\cdot v_B = 40$, so $v_B = 40$ m/s forward.
2. **Check the centre's velocity.** $v_{cm} = (1\cdot 0 + 1\cdot 40)/2 = 20$ m/s. The burst did not change it, because the burst forces are internal.
3. **Find the external force.** Only gravity acts, with $m g$ on each piece. The sum is $(1+1)g = M g$, so $\vec a_{cm} = \vec g$, exactly the intact shell's acceleration. The centre also starts at the same point with the same velocity, so it follows the same parabola.
4. **Compare fall times.** Both pieces start 19.6 m up with zero vertical speed, so both fall for $t = \sqrt{2(19.6)/9.8} = 2$ s. This is the shared clock from ch01.it05.
5. **Landing points.** A lands at 40 m. B lands at $40 + 40\times 2 = 120$ m. Their average is $(40+120)/2 = 80$ m, the intact landing point.

**Payoff.** Once you know the centre lands at 80 m and A lands at 40 m, B's landing follows without any burst speeds. Solve $(40 + x_B)/2 = 80$ to get $x_B = 120$ m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 240" role="img" aria-label="(svg_diagram) Shell burst at apex: pieces A and B, with centre of mass on the original parabola" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Shell burst at apex: the centre of mass stays on the intact shell's parabola</title>  
<line x1="10" y1="200" x2="350" y2="200" stroke="currentColor" stroke-opacity="0.5" />  
<path d="M20 200 Q120 44 220 200" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-dasharray="5 4" />  
<path d="M120 122 Q220 122 320 200" fill="none" stroke="`#2b6cb0`" stroke-width="1.5" />  
<line x1="120" y1="122" x2="120" y2="200" stroke="`#c05621`" stroke-width="1.5" />  
<line x1="120" y1="141" x2="220" y2="141" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="2 3" />  
<circle cx="120" cy="122" r="4" fill="currentColor" />  
<circle cx="120" cy="141" r="4" fill="`#c05621`" />  
<circle cx="220" cy="141" r="4" fill="`#2b6cb0`" />  
<circle cx="170" cy="141" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="120" cy="200" r="4" fill="`#c05621`" />  
<circle cx="320" cy="200" r="4" fill="`#2b6cb0`" />  
<circle cx="220" cy="200" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="120" y="110" font-size="10" text-anchor="middle" fill="currentColor">burst at apex</text>  
<text x="170" y="164" font-size="10" text-anchor="middle" fill="currentColor">centre, 1 s after burst</text>  
<text x="120" y="216" font-size="10" text-anchor="middle" fill="currentColor">A: 40 m</text>  
<text x="220" y="216" font-size="10" text-anchor="middle" fill="currentColor">centre: 80 m</text>  
<text x="320" y="216" font-size="10" text-anchor="middle" fill="currentColor">B: 120 m</text>  
<text x="190" y="20" font-size="10" fill="currentColor">dashed: path of the intact shell</text>  
<text x="190" y="34" font-size="10" fill="`#c05621`">orange: piece A</text>  
<text x="190" y="48" font-size="10" fill="`#2b6cb0`">blue: piece B</text>  
</svg>

*Reading the diagram:* at any instant, the open circle (centre) sits on the dashed path, midway between A and B because their masses are equal. At landing, A and B are 40 m behind and 40 m ahead of the intact landing point.

#### 4c. Boundary conditions: when the prediction stops working

| Assumption behind $M\vec a_{cm} = \vec F_{ext}$ | If it fails |
| --- | --- |
| Every piece is included in the system | A piece you left out pushes the others from outside, so its pushes count as external. |
| Total mass in the system stays constant | Mass leaving the system carries momentum away, so keep the exhaust and the rocket in the same system. |
| Only gravity (the known external force) acts | Ground contact, drag or wind pushes pieces differently, so the centre leaves the parabola. |

#### 4d. Misconception 1: "the centre of mass must lie inside the material"

> [!question] Predict  
> Four equal 1 kg beads form a ring: at $(1,0)$, $(0,1)$, $(-1,0)$ and $(0,-1)$ m. A friend says the centre of mass must be on one of the beads, or at least on the ring. Where does the definition put it?

> [!check]- Answer & Why  
> $\sum m x = 1(1 + 0 - 1 + 0) = 0$ and $\sum m y = 1(0 + 1 + 0 - 1) = 0$, so the centre is at $(0,0)$, which is empty space in the middle of the ring. The rule is an average of positions, and averages need not coincide with any sample. The average of 1 and 3 is 2, not a number you started with.

**Refute with a second case.** Treat a right-angle boomerang as two uniform 1 kg arms along the x and y axes, each 4 m long. By symmetry, each arm acts like a point at its middle, at $(2,0)$ and $(0,2)$. The average is $(1,1)$, which has $x \neq 0$ and $y \neq 0$, so it is off both arms, in the crook.

**Repair.** The centre of mass is a *calculated position*, not a piece of material. A thrown hoop tumbles, but its empty centre follows a smooth parabola (the tumbling itself belongs to the rotation chapters). The laws $\vec P = M\vec v_{cm}$ and $M\vec a_{cm} = \vec F_{ext}$ apply to that empty point just as well.

#### 4e. Misconception 2: "internal forces can shift an isolated system's centre"

> [!question] Predict  
> A 60 kg person stands at the left end of a 6 m, 120 kg uniform raft floating on still water, with water drag negligible. The person walks to the right end. The raft slides backward. A classmate argues: "Her feet pushed the raft, so the system's centre must have moved." Using the centre-of-mass rule, how far does the raft slide?

> [!check]- Answer & Why  
> **2 m backward.** The system is person + raft. The vertical external forces (weight and the water's upward push) cancel, and drag is negligible, so there is no horizontal external force. Put the raft's middle at $x = 0$, so the person starts at $-3$ m. $x_{cm} = (60(-3) + 120(0))/180 = -1$ m. After the walk, the raft's middle is at $d$ and the person is at $d + 3$, so $x_{cm} = (60(d+3) + 120d)/180 = d + 1$. The centre cannot move, so $d + 1 = -1$ and $d = -2$ m. The person ends at $x = +1$ m, a net 4 m, not 6 m, relative to the water. Check: $60 \times 4 = 120 \times 2 = 240$ kg·m.

**Repair.** The foot-raft push is a third-law pair. It moves *parts* in opposite directions (the raft back, the person forward) while the mass-weighted average stays put. The centre moves only with an external force. If the water dragged on the raft, the centre would move and this result would fail.

### Contrasting Cases

Ask one question of every case: *besides gravity, does any push on the chosen system come from outside it?*

| Case | Internal event | External forces besides gravity | What the centre does |
| --- | --- | --- | --- |
| **1. Burst sideways at apex** (worked in 4b) | A drops, B shoots forward at 40 m/s | None | Stays on the intact shell's parabola; lands at 80 m |
| **2. Burst up/down at apex**: A goes down at 10 m/s, B goes up at 10 m/s, both keep 20 m/s horizontally | Vertical ±10 m/s kick | None until a piece lands | Still on the parabola: the $\pm 10t$ vertical shifts cancel in the average |
| **3. Two skaters pull on a rope on frictionless ice** | Rope tension (internal pair) | Weight and ice push cancel vertically; no horizontal force | Stays exactly where it began |
| **Non-example: Case 2 after A lands** (about 1.2 s after the burst; B lands about 3.3 s after) | Same burst | **Ground pushes A**, which is external | The prediction ends. The ground's force changes $\vec a_{cm}$, and B's landing no longer follows the simple rule |

**Pattern.** Cases 1–3 never meet an outside push, so internal chaos drops out. In the non-example, a fragment touches the ground, and the target mental model ends. Wind drag would end it too: it acts differently on a flat fragment than on a compact one, and it is external.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, write the 3–4 line chain that leads from "each body obeys $m_i\vec a_i = $ net force" to $M\vec a_{cm} = \vec F_{ext}$. Say where the third law enters and why cancellation needs a system containing both bodies of a pair.

> [!check]- Answer & Why  
> Add the equations: $\sum m_i\vec a_i = M\vec a_{cm}$ equals the sum of all net forces. Split each body's net force into external and internal parts. Internal forces come in third-law pairs: equal and opposite. Because both bodies are in your sum, each pair totals zero. Only external forces remain: $M\vec a_{cm} = \vec F_{ext,total}$. A pair never cancels on a single body, because its two forces act on different bodies. It cancels only when both bodies belong to the system you add over.

> [!question] 2. Discrimination  
> For each case, is the stated system's centre-of-mass velocity constant (ignoring gravity)? Give the one-line reason.  
> (i) An astronaut drifts in deep space, tosses a wrench, and the system is astronaut + wrench.  
> (ii) A firework's fragments fly after one fragment hits a tree, and the system is all fragments.  
> (iii) A car speeds up on a level road, and the system is the car.

> [!check]- Answer & Why  
> (i) **Constant.** The toss force is an internal pair, and no outside force acts. (ii) **Not constant.** The tree's push on one fragment is external to the fragment system. (iii) **Not constant.** The engine's forces are internal to the car, so the car accelerates only because the road pushes it forward on the tyres, and the road is external. In each case, ask what is outside the chosen system and pushing it.

> [!question] 3. Novel transfer  
> Two skaters on frictionless ice, 50 kg at $x = 0$ and 70 kg at $x = 6$ m, are at rest. They pull toward each other on a rope until they meet. At what $x$ do they meet, and how far does each travel?

> [!check]- Answer & Why  
> $x_{cm} = (50\cdot 0 + 70\cdot 6)/120 = 3.5$ m. Rope tension is internal, weight and ice push cancel vertically, and no horizontal external force exists. The centre starts at rest, so it stays at 3.5 m. They meet there. The 50 kg skater travels 3.5 m and the 70 kg skater 2.5 m. The lighter skater moves further. Check: $50 \times 3.5 = 70 \times 2.5 = 175$ kg·m.

> [!question] 4. Spiral link  
> A 3 kg shell would land 90 m from launch. At its apex it bursts into a 2 kg piece that drops straight down and a 1 kg piece that continues forward. (a) Where does each piece land? (b) Why do both reach the ground at the same time? (c) The burst pushes the 2 kg piece with force $\vec F$ and the 1 kg piece with $-\vec F$. These act on different bodies, so why do they not change $\vec a_{cm}$?

> [!check]- Answer & Why  
> (a) The apex is at 45 m, so the 2 kg piece lands at **45 m**. The centre lands at 90 m, so $(2\cdot 45 + 1\cdot x)/3 = 90$, giving $x = \mathbf{180\ m}$ for the 1 kg piece. (b) Both start at apex height with zero vertical speed, and vertical motion does not depend on horizontal speed, so they fall for the same time on the same clock (ch01.it05). (c) Each force is real and unbalanced *on its own piece*, which is why the pieces' motions change (ch02.it03: pairs act on different bodies). Add both pieces into one system and the pair sums to $\vec F + (-\vec F) = 0$, so only gravity remains in $\vec F_{ext}$.

### Retention Anchors

**Lean primitives**

- $\vec r_{cm} = \sum m_i\vec r_i / M$ is a *calculated* mass-weighted average, and it can lie in empty space.
- $\vec P = \sum m_i\vec v_i = M\vec v_{cm}$.
- $M\vec a_{cm} = \vec F_{ext,total}$: only outside pushes accelerate the centre.

**Causal edges**

- Position average, taken as a rate of change, gives $\vec P = M\vec v_{cm}$. Taken again, it gives $M\vec a_{cm} = \vec F_{ext}$.
- Third-law pairs inside one chosen system sum to zero, so internal forces drop out.
- Only gravity acting means $\vec a_{cm} = \vec g$, so the centre keeps the intact object's parabola, even through a burst.

**Refuted misconceptions**

- The centre of mass need not lie inside the material (ring: $(0,0)$; boomerang: $(1,1)$).
- Internal forces move the parts but not the centre (raft: the person gains 4 m, the raft loses 2 m, and the centre stays at $-1$ m).

**Boundary:** the parabola prediction ends when a fragment touches the ground or anything external, or when drag matters. The pieces must all be in the system, and the mass must stay constant.

**Bridge:** ch05.it06 chains momentum and energy by choosing which conservation law applies to each event.
