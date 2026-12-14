## Projectiles: Two Motions, One Clock

### Advance Organizer

**Goal.** Given a thrown, kicked or launched object you haven't seen before, you will find where it goes and when, by building one table for sideways motion and one for up-and-down motion.

**Two words first.**

- A **projectile** is an object that has been let go and is then influenced only by gravity.
- **Air drag** is the air's resistance to something moving through it. In this unit we ignore it.

**What you already have**

- **Vectors as arrows:** one slanted arrow can be replaced by a horizontal arrow and a vertical arrow that, placed tip-to-tail, rebuild it.
- **Free fall:** with air drag ignored, an object in flight has a downward acceleration of $9.8\ \text{m/s}^2$ while rising, at the top and while falling.

**When this applies:** after release, before the object touches anything, near Earth's surface, with air drag small enough to ignore.

> [!question] Entry Prediction  
> Two coins leave a table edge at the same instant. Coin A simply drops. Coin B is flicked off horizontally.
>
> 1. Which lands first?
> 2. While B is in the air, what is pushing it forward?
>
> Write down both answers and a reason before opening the key.

> [!check]- Answer & Why
>
> 1. **They land together.** Both start with zero *vertical* velocity, fall the same height and have the same downward acceleration. B's sideways motion does not appear anywhere in that list.
> 2. **Nothing.** The flick acted only while something was touching the coin. After that, B keeps its sideways velocity because nothing is changing it.
>
> If you said B lands later because it travels farther, you were right that its path is longer. It also moves faster along that path, since it has sideways velocity as well as falling velocity.

**Try it.** Lay a ruler flat at a table corner with one end sticking out past the edge. Put coin A on that overhanging end and coin B on the table just beside the ruler, near the edge. Flick the ruler sideways into B. The ruler slides out from under A while knocking B outward. Listen for the landings: you should hear them almost as one click.

### Conceptual Why + Worked Example

#### See it first: a dropped ball and a launched ball

One ball is dropped. Another leaves the same point horizontally at $3\ \text{m/s}$. Take $x$ positive forward, $y$ positive **up**, and the clock at zero on release.

| $t$ (s) | Launched $x$ (m) | Launched $v_x$ (m/s) | Both balls $v_y$ (m/s) | Both balls $y$ (m) |
| --- | --- | --- | --- | --- |
| 0.0 | 0.00 | 3.0 | 0.00 | 0.00 |
| 0.1 | 0.30 | 3.0 | −0.98 | −0.05 |
| 0.2 | 0.60 | 3.0 | −1.96 | −0.20 |
| 0.3 | 0.90 | 3.0 | −2.94 | −0.44 |
| 0.4 | 1.20 | 3.0 | −3.92 | −0.78 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 290" width="100%" style="max-width:440px" role="img">  
<title>(svg_diagram) Dropped and launched balls are at the same height at the same instant</title>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.4">  
<line x1="60" y1="40" x2="360" y2="40" /><line x1="60" y1="52" x2="360" y2="52" /><line x1="60" y1="89" x2="360" y2="89" /><line x1="60" y1="150" x2="360" y2="150" /><line x1="60" y1="236" x2="360" y2="236" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<circle cx="60" cy="52" r="6" /><circle cx="60" cy="89" r="6" /><circle cx="60" cy="150" r="6" /><circle cx="60" cy="236" r="6" />  
</g>  
<g fill="currentColor">  
<circle cx="60" cy="40" r="6" /><circle cx="135" cy="52" r="6" /><circle cx="210" cy="89" r="6" /><circle cx="285" cy="150" r="6" /><circle cx="360" cy="236" r="6" />  
</g>  
<g fill="currentColor" font-size="12">  
<text x="372" y="44">0.0 s</text><text x="372" y="58">0.1 s</text><text x="372" y="93">0.2 s</text><text x="372" y="154">0.3 s</text><text x="372" y="240">0.4 s</text>  
<text x="60" y="262" text-anchor="middle">dropped</text><text x="340" y="262" text-anchor="middle">launched</text>  
<text x="210" y="22" text-anchor="middle">equal sideways steps: 0.30 m every 0.1 s</text>  
<text x="220" y="283" text-anchor="middle">(svg_diagram) Same instant, same height</text>  
</g>  
</svg>

Read across any dashed line: the two balls have **identical vertical tables**. So a horizontally launched ball cannot land later than a dropped one from the same height.

#### Why the two directions don't interfere

Gravity's acceleration points straight down. So in any short time $\Delta t$, the change in velocity $\Delta \vec v = \vec a\,\Delta t$ is a **straight-down arrow**. Add a straight-down arrow tip-to-tail onto the velocity arrow and only its vertical part changes. The horizontal part is left as it was.

This is **independent horizontal and vertical motion**:

|  | Horizontal ($x$) | Vertical ($y$, up positive) |
| --- | --- | --- |
| Acceleration | $0$ | $-9.8\ \text{m/s}^2$ |
| Velocity | $v_x = v_{0x}$ (constant) | $v_y = v_{0y} - 9.8t$ |
| Displacement | $\Delta x = v_{0x}t$ | $\Delta y = v_{0y}t - 4.9t^2$ |

The subscript $0$ means "at the start". You can rebuild every entry from a velocity–time graph. Horizontally, the area is a rectangle. Vertically, it is a rectangle $v_{0y}t$ plus a triangle $\tfrac12(-9.8t)(t)$.

> **Misconception: "the throw keeps pushing the ball, then wears off."**  
> Ask what is touching the ball after release. The hand is gone, and we are ignoring the air. Nothing is there to push it. The hand gave the ball a **starting velocity**, which is not a stored push. The equal sideways steps in the diagram show that nothing is wearing off.

#### Splitting a slanted launch

A ball is often launched at an angle, but your tables need separate starting values. Splitting the launch arrow into those two values is called **resolving the launch velocity**.

Take $25\ \text{m/s}$ at $53.1^\circ$ above horizontal. The arrow is the longest side of a right triangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 205" width="100%" style="max-width:260px" role="img">  
<title>(svg_diagram) Launch velocity split into horizontal and vertical components</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="40" y1="170" x2="145" y2="30" /><line x1="40" y1="170" x2="145" y2="170" stroke-dasharray="6 3" /><line x1="145" y1="170" x2="145" y2="30" stroke-dasharray="6 3" /><path d="M70 170 A30 30 0 0 0 58 146" />  
</g>  
<g fill="currentColor">  
<polygon points="145,30 141.8,42.6 133.8,36.6" /><polygon points="145,170 133,165 133,175" /><polygon points="145,30 140,42 150,42" />  
</g>  
<g fill="currentColor" font-size="12">  
<text x="30" y="90">25 m/s</text><text x="73" y="159">53.1°</text><text x="55" y="188">v₀ₓ = 15 m/s</text><text x="153" y="105">v₀ᵧ = 20 m/s</text>  
<text x="130" y="202" text-anchor="middle">(svg_diagram) Resolving the launch</text>  
</g>  
</svg>

- Side next to the angle: $v_{0x} = 25\cos 53.1^\circ = 15\ \text{m/s}$
- Side opposite the angle: $v_{0y} = 25\sin 53.1^\circ = 20\ \text{m/s}$
- Pythagoras check: $\sqrt{15^2 + 20^2} = 25$ ✓

The $25$ itself goes into **neither** table. Only its components do.

#### Time is the bridge

Both tables describe the same ball, so a given instant has the same $t$ in both. This is **time as the link between axes**: find $t$ using whichever table has enough information, then carry it to the other.

```mermaid
flowchart TD
    A["1. Choose origin, positive directions, clock"] --> B["2. Split the launch velocity"]
    B --> X["x table: a = 0"]
    B --> Y["y table: a = -9.8"]
    X --> Q{"3. Which table has enough to give t?"}
    Y --> Q
    Q --> T["4. Solve for t there"]
    T --> C["5. Use the same t in the other table"]
    C --> K["6. Check signs, units and size"]
```

#### Worked example: a kick on flat ground

The ball above is kicked from ground level. Find its time in the air, landing distance and greatest height.

**Step 1: Frame.** Origin at the kick, $x$ forward, $y$ up. *Why:* this fixes every sign before any numbers go in.

**Step 2: Split.** $v_{0x} = 15$, $v_{0y} = +20\ \text{m/s}$. *Why:* each table needs its own starting velocity.

**Step 3: Choose the table for $t$.** "Lands" means $\Delta y = 0$, a vertical fact. *Why:* we don't yet know the horizontal distance, so the $x$ table can't give $t$.

**Step 4: Find landing $v_y$, then $t$.** From the link between $v^2$ and displacement:

$$
v_y^2 = v_{0y}^2 + 2a_y\,\Delta y = 20^2 + 2(-9.8)(0) = 400
$$

So $v_y = \pm 20$. *Why choose $-20\ \text{m/s}$:* at landing the ball is moving down. ($+20$ is the launch instant.) Then

$$
-20 = 20 - 9.8t \quad\Rightarrow\quad t = \frac{40}{9.8} = 4.08\ \text{s}
$$

**Step 5: Carry $t$ across.**

$$
\Delta x = 15 \times 4.08 = 61.2\ \text{m}
$$

**Greatest height.** At the top $v_y = 0$. *Why:* the ball has stopped rising and not yet started falling.

$$
0 = 20^2 - 19.6\,\Delta y \quad\Rightarrow\quad \Delta y = 20.4\ \text{m}
$$

**Step 6: Check with a trace.**

| $t$ (s) | $x$ (m) | $y$ (m) | $v_x$ (m/s) | $v_y$ (m/s) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 15 | +20.0 |
| 1 | 15 | 15.1 | 15 | +10.2 |
| 2 | 30 | 20.4 | 15 | +0.4 |
| 3 | 45 | 15.9 | 15 | −9.4 |
| 4.08 | 61.2 | 0 | 15 | −20.0 |

Near the top, $v_y$ is almost zero but $v_x$ is still $15\ \text{m/s}$. The ball is **not** at rest there.

### Faded Example

> [!question] Ball toward a wall  
> A ball is thrown from $1.5\ \text{m}$ above the ground at $10\ \text{m/s}$, $36.9^\circ$ above horizontal. A wall stands $4.0\ \text{m}$ away. How high up does the ball hit, and is it rising or falling?
>
> **Frame (given):** origin on the ground below the hand, so $y_0 = 1.5\ \text{m}$; $x$ toward the wall, $y$ up.
>
> 1. $v_{0x} = $ ______ and $v_{0y} = $ ______
> 2. The table that can give $t$ is ______ because ______
> 3. $t = $ ______
> 4. $y = y_0 + $ ______ $= $ ______
> 5. $v_y = $ ______, so the ball is ______

> [!check]- Answer & Why
>
> 1. $v_{0x} = 10\cos36.9^\circ = 8.0\ \text{m/s}$ and $v_{0y} = 10\sin36.9^\circ = 6.0\ \text{m/s}$.
> 2. The **$x$ table**, because the distance to the wall is known and $v_x$ is constant. This is the reverse of the kick: "hits the wall" is a horizontal condition.
> 3. $t = 4.0/8.0 = 0.50\ \text{s}$.
> 4. $y = 1.5 + 6.0(0.50) - 4.9(0.50)^2 = 3.3\ \text{m}$. The starting height is added because the ball did not start at $y=0$.
> 5. $v_y = 6.0 - 9.8(0.50) = +1.1\ \text{m/s}$, so it is still **rising**. The sign tells you the direction.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Shuttlecock, feather, hard-hit ping-pong ball | Air drag is too large to ignore | Include drag and step both motions together |
| Still in the hand, sliding on a ramp, engine firing | Gravity is not the only influence | Start the tables once it is coasting freely |
| Bounce or collision | Velocity changes suddenly | End the tables; start new ones afterwards |
| Flights over a very large part of Earth | "Down" changes direction and gravity may weaken | This flat, constant-gravity model no longer fits |

**Why drag ruins independence.** For a typical thrown ball, drag acts against the motion and grows with the **total** speed $\sqrt{v_x^2 + v_y^2}$. So how quickly $v_x$ shrinks depends partly on $v_y$. The axes are now **coupled**: you can't fill one table without the other. You would use your update rule, new = old + rate × $\Delta t$, on both at each small time step.

**A shortcut that often misfires.** "Time up equals time down" holds here only when the ball lands at its launch height. For a cliff or balcony, use the landing $\Delta y$, including its sign.

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Draw the launch, write both tables, then solve. Use $g = 9.8\ \text{m/s}^2$ and ignore air drag.

> [!question] Unassisted: the cliff throw  
> A stone is thrown from a cliff edge $25\ \text{m}$ above flat ground at $20\ \text{m/s}$, $36.9^\circ$ above horizontal. Find:
>
> 1. its time in the air
> 2. how far from the cliff base it lands
> 3. its speed just before landing
> 4. A friend says, "At the top the stone has stopped, and then the leftover throw runs out." Correct this.

> [!check]- Answer & Why  
> **Setup:** origin at the launch point, up positive. $v_{0x} = 16\ \text{m/s}$, $v_{0y} = 12\ \text{m/s}$, and at landing $\Delta y = -25\ \text{m}$ (below the start).
>
> 1. $v_y^2 = 12^2 + 2(-9.8)(-25) = 634$, so $v_y = -25.2\ \text{m/s}$ (moving down). Then $-25.2 = 12 - 9.8t$ gives $t = 3.79\ \text{s}$.
> 2. $\Delta x = 16 \times 3.79 = 60.7\ \text{m}$. The vertical table set the duration; the horizontal table used it.
> 3. Speed is the length of the velocity arrow: $\sqrt{16^2 + 25.2^2} = 29.8\ \text{m/s}$.
> 4. At the top only $v_y$ is zero. The stone still moves sideways at $16\ \text{m/s}$. Nothing touches it after release, so there is no leftover push to run out.
>
> **If you got a different time:** check the sign of $\Delta y$, and check that you did not use $20\ \text{m/s}$ as a component.

> [!question] Transfer: the leaking pipe  
> Water shoots horizontally from a hole $0.80\ \text{m}$ above the floor and lands $1.20\ \text{m}$ out.
>
> 1. How fast does it leave the hole?
> 2. If it left twice as fast from the same hole, what would happen to the time of fall and the landing distance?

> [!check]- Answer & Why  
> Treat each drop as a projectile.
>
> 1. Horizontal launch means $v_{0y} = 0$. With up positive, $-0.80 = -4.9t^2$, so $t = 0.404\ \text{s}$. Then $v_{0x} = 1.20/0.404 = 2.97\ \text{m/s}$. The height acts as a timer, and the distance then reveals the speed.
> 2. The fall time is **unchanged**, since neither the height nor $v_{0y}$ changed. The distance **doubles** to $2.40\ \text{m}$, since $\Delta x = v_{0x}t$ with the same $t$.

### Retention Anchors

**Decision triggers**

| When you read | Write down |
| --- | --- |
| "Launched at angle $\theta$ above horizontal" | $v_0\cos\theta$ and $v_0\sin\theta$ |
| "Launched horizontally" | $v_{0y} = 0$ |
| "Highest point" | $v_y = 0$ |
| "Hits the ground" | A known $\Delta y$, with its sign |
| "Reaches a wall" | A known $\Delta x$ |

**Invariants** (true throughout one flight in this model)

- $v_x$ stays constant.
- $a_y$ stays $-9.8\ \text{m/s}^2$, including at the top.
- Both tables share one clock.

**Error traps**

- Putting the full launch speed into a table.
- Mixing a horizontal quantity into a vertical equation.
- Setting the whole velocity to zero at the top.
- Losing the negative sign on a downward velocity or drop.
- Inventing a forward push after release.

**Rebuild it from one sentence:** *gravity changes only the vertical velocity, and both directions run on the same clock.*
