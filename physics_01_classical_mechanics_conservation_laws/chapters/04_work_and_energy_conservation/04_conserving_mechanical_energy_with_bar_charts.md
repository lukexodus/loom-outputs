## Conserving Mechanical Energy with Bar Charts

### Advance Organizer

**Goal.** You will draw "before" and "after" energy bars for a ramp, swing or spring launcher, turn them into one equation, and solve for a speed, height or compression.

**Why this comes now.** You can already calculate each kind of energy. The new skill is comparing those energies at two moments.

**Refresher (ch04.it03).** **Potential energy** $U$ is energy stored in an arrangement: $U_g=mgh$ for height $h$ above a zero you choose, and $U_s=\tfrac12 kx^2$ for a spring stretched or compressed by $x$ from its natural length.

| You also need | Meaning |
| --- | --- |
| Kinetic energy $K=\tfrac12 mv^2$ | Energy of motion, never negative |
| Work $W=\vec F\cdot\Delta\vec r$ (constant force) | Only the part of the force along the displacement counts |
| Net work $=\Delta K$ | $\Delta$ means "final minus initial" |
| Joule (J) | $1\text{ J}=1\text{ N·m}=1\text{ kg·m}^2/\text{s}^2$ |

**When the procedure applies.** It applies when gravity and ideal springs are the only forces that do net work. An **ideal spring** has negligible mass, obeys $F=-kx$, and gives back all the energy it stores.

Throughout this unit, $g=9.8\text{ m/s}^2$ and air resistance is neglected. **Frictionless** means a surface pushes only perpendicular to itself, with no rubbing force.

> [!question] Readiness Check  
> With the floor as zero height, find: (a) $U_g$ of a 2.0 kg book 1.5 m up; (b) $U_s$ of a 100 N/m spring stretched 0.20 m; (c) $K$ of a 2.0 kg cart moving at 3.0 m/s.

> [!check]- Answer & Why  
> (a) $2.0\times9.8\times1.5=29.4$ J, because gravitational energy grows in proportion to height.  
> (b) $\tfrac12\times100\times0.20^2=2.0$ J. The stretch is squared because spring force grows as you stretch, giving a triangular area under the force graph.  
> (c) $\tfrac12\times2.0\times3.0^2=9.0$ J.  
> If any of these stalled you, revisit ch04.it03 or the kinetic energy unit first, because every bar in this unit is one of these three numbers.

---

> [!question] Entry Prediction  
> Three frictionless slides start at the same height and end at the same floor. One is long and gentle, one short and steep, one wavy (with no bump higher than the start). A child starts from rest on each.
>
> 1. Which child is fastest at the bottom?
> 2. Do they all take the same time?
>
> Write down your answers and one reason for each.

> [!check]- Answer & Why
>
> 1. All three reach the **same speed**. They drop through the same height, so gravity does the same work on each (for equal masses; you will see that mass cancels too).
> 2. The times generally **differ**. Speed at the end says nothing about how quickly each child built up that speed or how far they travelled.
>
> If you chose "steepest is fastest", you may be mixing up a larger acceleration with a larger final speed. The steep slide speeds you up faster, but for a shorter time.

---

### Conceptual Why + Worked Example

#### Watch one cart first

A 0.50 kg cart is released **from rest** at A, 2.5 m above the lowest point B of a fixed, frictionless track. It then climbs to a hilltop C, 1.6 m above B. How fast is it at B and at C?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" role="img">  
<title>Cart track with snapshots A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="230" fill="`#ffffff`" />  
<line x1="20" y1="200" x2="500" y2="200" stroke="`#888888`" stroke-dasharray="5 4" />  
<line x1="20" y1="50" x2="150" y2="50" stroke="`#888888`" stroke-dasharray="5 4" />  
<line x1="300" y1="104" x2="470" y2="104" stroke="`#888888`" stroke-dasharray="5 4" />  
<path d="M40 50 C80 70 130 200 220 200 C300 200 320 104 390 104 C430 104 450 130 490 150" fill="none" stroke="`#222222`" stroke-width="3" />  
<circle cx="43" cy="43" r="8" fill="`#1f6fb2`" />  
<circle cx="220" cy="192" r="8" fill="`#1f6fb2`" />  
<circle cx="390" cy="96" r="8" fill="`#1f6fb2`" />  
<text x="56" y="38" font-size="14" fill="`#222222`">A: at rest, h = 2.5 m</text>  
<text x="175" y="218" font-size="14" fill="`#222222`">B: h = 0</text>  
<text x="350" y="80" font-size="14" fill="`#222222`">C: h = 1.6 m</text>  
</svg>

Go from A to C using only what you already know.

- Two forces act on the cart: gravity and the track's **normal force** (the perpendicular push of the surface).
- The normal force is always perpendicular to the cart's motion, so its dot product with each small step is zero. It does **no work**.
- Gravity does work through the net drop of $2.5-1.6=0.9$ m: $W=0.50\times9.8\times0.9=4.41$ J.
- Net work equals $\Delta K$, so the cart has $K=0+4.41=4.41$ J at C.

Now compare the two moments:

| Moment | $K$ (J) | $U_g$ (J) | $K+U_g$ (J) |
| --- | --- | --- | --- |
| A | 0 | 12.25 | **12.25** |
| C | 4.41 | 7.84 | **12.25** |

$U_g$ fell by exactly as much as $K$ rose. The sum $K+U$ is called **mechanical energy**, and here it stayed the same.

#### Idea 1: Choose a system and two snapshots

A **system** is the set of objects whose energy you count. Here it is **cart + Earth**. Earth must be included because gravitational potential energy belongs to the cart–Earth arrangement. With a spring launcher, include the spring too.

Anything not in the system is **external** (outside). The track is external, but its force does no work here.

A **snapshot** is one frozen instant. You pick two:

- **Initial (i):** usually where you know the most.
- **Final (f):** where the unknown you want lives.

"Released from rest" and "highest point of a vertical launch" are helpful snapshots because $K=0$ there.

You do not need to draw every moment between them. A **conservative** force (gravity, ideal spring) does work that depends only on the start and end positions.

> [!question] Checkpoint 1  
> A spring on a table launches a puck, which slides up a frictionless ramp and stops for an instant. You want the compression needed to reach a given height. Name the system and the two snapshots.

> [!check]- Answer & Why  
> System: puck + spring + Earth, so that both kinds of potential energy are counted. Initial: spring compressed, puck at rest. Final: puck momentarily at rest at the given height. Both snapshots have $K=0$, and the speed in between never needs to be found.

#### Idea 2: The energy bar chart

An **energy bar chart** shows each kind of energy at each snapshot as a bar whose height is its amount in joules. For the cart:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" role="img">  
<title>Energy bar chart for the cart at A, B and C (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="215" fill="`#ffffff`" />  
<line x1="30" y1="170" x2="490" y2="170" stroke="`#222222`" stroke-width="2" />  
<line x1="30" y1="47.5" x2="490" y2="47.5" stroke="`#888888`" stroke-dasharray="5 4" />  
<rect x="85" y="47.5" width="30" height="122.5" fill="`#d9822b`" />  
<rect x="210" y="47.5" width="30" height="122.5" fill="`#1f6fb2`" />  
<rect x="370" y="125.9" width="30" height="44.1" fill="`#1f6fb2`" />  
<rect x="405" y="91.6" width="30" height="78.4" fill="`#d9822b`" />  
<g font-size="13" fill="`#222222`" text-anchor="middle">  
<text x="65" y="163">0</text><text x="100" y="40">12.25</text>  
<text x="225" y="40">12.25</text><text x="260" y="163">0</text>  
<text x="385" y="119">4.41</text><text x="420" y="85">7.84</text>  
<text x="65" y="186">K</text><text x="100" y="186">U</text>  
<text x="225" y="186">K</text><text x="260" y="186">U</text>  
<text x="385" y="186">K</text><text x="420" y="186">U</text>  
<text x="82" y="206">A</text><text x="242" y="206">B</text><text x="402" y="206">C</text>  
<text x="300" y="20">Dashed line: total of 12.25 J</text>  
</g>  
</svg>

Read it as moving a fixed stock of blocks between columns. The columns change; their sum does not.

The $K$ bar is **not** a forward force stored in the cart. Energy has no direction. On a level frictionless stretch, a moving cart needs no forward force to keep moving (Newton's first law).

#### Idea 3: Turn the bars into one equation

The general reason matches the cart calculation. When only gravity and ideal springs do work:

$$
W_{\text{net}}=K_f-K_i \quad\text{and}\quad W_{\text{net}}=-(U_f-U_i)
$$

The minus sign says that when the force does positive work, stored energy goes down. Set the two expressions equal and rearrange:

$$
\boxed{K_i+U_i=K_f+U_f}
$$

Here $U$ means **all** potential energies in the system added together: $U=U_g+U_s$.

```mermaid
flowchart TD
    A["1. Choose the system"] --> B{"Does friction, drag, a motor or an outside push do net work?"}
    B -- Yes --> X["Stop: this equation does not hold"]
    B -- No --> C["2. Choose snapshots i and f"]
    C --> D["3. Choose the zero of height"]
    D --> E["4. Draw bars, marking zeros and unknowns"]
    E --> F["5. Write one term for each bar"]
    F --> G["6. Solve and sanity-check"]
```

#### The complete worked solution

| Step | Work | Why this step |
| --- | --- | --- |
| System | Cart + Earth | So $U_g$ is counted |
| Check forces | Normal force does zero work; no friction | Permits the equation |
| Snapshots | i = A, f = B | A is fully known; B holds the unknown |
| Zero height | At B | Makes $U_f=0$ |
| Bars | $U_i$ and $K_f$ are nonzero | Zero bars remove terms |
| Equation | $mgh_A=\tfrac12 mv_B^2$ | One term per nonzero bar |
| Solve | $v_B=\sqrt{2\times9.8\times2.5}=7.0$ m/s | Mass cancels; square root undoes the square |

For **C**, keep the same initial snapshot and change the final one:

$$
mgh_A=\tfrac12 mv_C^2+mgh_C
$$

$$
v_C=\sqrt{2g(h_A-h_C)}=\sqrt{2\times9.8\times0.9}=4.2\text{ m/s}
$$

**Sanity check:** C is higher than B, so the cart should be slower at C. It is.

> [!question] Checkpoint 2  
> Move the zero of height to C. Recalculate $U$ at A and B, then find $K$ at B.

> [!check]- Answer & Why  
> $U_A=0.50\times9.8\times0.9=4.41$ J and $U_B=0.50\times9.8\times(-1.6)=-7.84$ J.  
> $K_B=K_A+U_A-U_B=0+4.41-(-7.84)=12.25$ J, as before.  
> Moving the zero shifts every $U$ by the same amount, so the *differences* are unchanged. A negative $U$ bar is drawn below the axis. $K$ can never be negative.

#### Why steepness does not change the final speed

Use vectors, with $y$ pointing up. Gravity is $\vec F=(0,-mg)$ and one small step along the track is $\Delta\vec r=(\Delta x,\Delta y)$:

$$
W_{\text{step}}=(0)(\Delta x)+(-mg)(\Delta y)=-mg\,\Delta y
$$

The horizontal part $\Delta x$ drops out. Add all the small steps and only the **total height change** remains. A steeper or wigglier track changes the route, but not this sum.

#### Same final speed, different travel time

Race two straight frictionless ramps, both 2.5 m high. From the incline unit, acceleration along a ramp is $a=g\sin\theta$. The length is $L=h/\sin\theta$, and from rest $t=v/a$.

| Ramp angle $\theta$ | Length | Acceleration | Final speed | Time |
| --- | --- | --- | --- | --- |
| 30° | 5.0 m | 4.9 m/s² | 7.0 m/s | 1.43 s |
| about 53° ($\sin\theta=0.8$) | 3.125 m | 7.84 m/s² | 7.0 m/s | 0.89 s |

Same speed, but the steep ramp wins by more than half a second. Curved tracks differ too: a track that dips steeply at first gains speed early, and a suitably shaped one can beat a shorter straight track.

Notice also that on the 30° ramp the normal force is $mg\cos30°$, which is less than $mg$. It still does zero work.

> [!question] Checkpoint 3  
> A classmate says, "Both carts finish at 7.0 m/s, so they arrive together." Which quantity is missing from the bar chart, and how would you find it?

> [!check]- Answer & Why  
> **Time** is missing. The bars compare two snapshots and contain no clock. Find the acceleration from the forces, then use kinematics. This is possible here because each straight ramp has a constant acceleration.

---

### Faded Example: Spring Launcher to Ramp

A spring with $k=160$ N/m is compressed 0.20 m against a 0.40 kg cart and released from rest. The cart leaves the spring on a level frictionless track, then climbs a frictionless 30° ramp.

Snapshots: **A** (spring compressed), **B** (on the level, spring relaxed), **C** (highest point). The system is cart + spring + Earth. Zero height is the level track.

> [!question] Fill in steps 1 to 4
>
| Snapshot | $K$ | $U_g$ | $U_s$ |
| --- | --- | --- | --- |
| A | 0 | 0 | **(1) ___ J** |
| B | 3.2 J? Explain: **(2)** ___ | 0 | 0 |
| C | 0 | $mgh_C$ | 0 |
>
> (3) Write the A-to-B equation and solve for $v_B$.  
> (4) Write the A-to-C equation and solve for $h_C$. Then find the distance travelled **along** the ramp.

> [!check]- Answer & Why  
> (1) $U_s=\tfrac12\times160\times0.20^2=3.2$ J.  
> (2) At B the spring is relaxed and the height is zero, so all 3.2 J must be in $K$.  
> (3) $3.2=\tfrac12\times0.40\times v_B^2$, so $v_B^2=16$ and $v_B=4.0$ m/s.  
> (4) $3.2=0.40\times9.8\times h_C$, so $h_C\approx0.82$ m. Along the ramp, $d=h_C/\sin30°\approx1.63$ m.  
> The angle affects the **distance along the ramp**, not the **height reached**. Mass does not cancel here because the spring energy contains no $m$.

> [!question] Fade further  
> The compression is doubled to 0.40 m. Without starting over, what happens to $U_s$, $v_B$ and $h_C$? Assume the ramp is long enough.

> [!check]- Answer & Why  
> $U_s$ becomes 4 times as large (12.8 J) because it depends on $x^2$. Since $K\propto v^2$, $v_B$ doubles to 8.0 m/s. Since $U_g\propto h$, $h_C$ becomes 4 times as large, about 3.27 m.

---

### Boundary Conditions & Failure Modes

**The rule:** $K_i+U_i=K_f+U_f$ holds only when no external or non-conservative force does net work. A **non-conservative** force is one whose work cannot be captured by a potential energy that depends only on position.

| Situation | Use the equation? | Reason |
| --- | --- | --- |
| Fixed frictionless track | Yes | Normal force is perpendicular to motion |
| Swing on a rope from a fixed point, no drag | Yes | Tension is perpendicular to motion |
| Kinetic friction or air drag acts while moving | No | These forces do work that $U$ does not include |
| Hand or motor pushes along the motion | No | An outside force does work |
| You need time | Not enough alone | Snapshots contain no clock |
| You need direction | Not enough alone | $v^2$ gives speed only |

**Impossible answers are information.** Could the 0.50 kg cart pass over a 3.0 m hill after starting from rest at 2.5 m? At the top, $U=14.7$ J, more than the 12.25 J available, so $K=-2.45$ J. Negative kinetic energy is impossible: the cart turns back before reaching the top.

On a track with several hills, check the **highest point on the way**, not just the destination.

When friction acts, you need more than this equation. That is the subject of the next unit.

---

### Exit Check (Unassisted Problem & Transfer)

Draw the bars before writing any equation.

> [!question] 1. Unassisted: the swing  
> A child sits on a swing with 2.0 m ropes. She is released from rest with the ropes at 60° from vertical. Neglect friction and drag, and treat her as a point. Find her speed (a) at the lowest point and (b) when the ropes are at 30° from vertical.

> [!check]- Answer & Why  
> Height above the lowest point is $h=L(1-\cos\theta)$: the pivot is $L$ above the bottom, and the seat hangs $L\cos\theta$ below the pivot.  
> At 60°, $h=1.0$ m. At 30°, $h\approx0.268$ m.  
> (a) $v=\sqrt{2\times9.8\times1.0}\approx4.4$ m/s.  
> (b) $v=\sqrt{2\times9.8\times(1.0-0.268)}\approx3.8$ m/s.  
> Tension does no work because it points along the rope, perpendicular to the velocity. Only the height change matters, even though the path is curved and the acceleration keeps changing. Mass cancels.

> [!question] 2. Novel case: a block falls onto a spring  
> A 0.50 kg block is dropped from rest above an upright ideal spring with $k=245$ N/m. The spring compresses at most 0.20 m. Assume no energy is lost at contact. (a) How far above the top of the relaxed spring was the block released? (b) How fast was it moving when it first touched the spring?

> [!check]- Answer & Why  
> Take zero height at the lowest point. There, $K=0$ and $U_g=0$, with $U_s=\tfrac12\times245\times0.20^2=4.9$ J.  
> (a) At release, $U_g=0.50\times9.8\times(h+0.20)$. Setting $4.9(h+0.20)=4.9$ gives $h=0.80$ m. The fall **includes the compression distance**.  
> (b) From release to first touch, the block drops 0.80 m and the spring is still relaxed: $v=\sqrt{2\times9.8\times0.80}\approx4.0$ m/s.

> [!question] 3. Transfer: connect to projectiles  
> From a balcony 7.5 m high, three balls are thrown at 7.0 m/s: one upward, one horizontally, one downward. (a) Compare their speeds just before hitting the ground. (b) For the horizontal throw, find the landing direction and flight time. (c) Explain why part (b) needs more than the bar chart.

> [!check]- Answer & Why  
> (a) All have $\tfrac12 mv_f^2=\tfrac12 m(7.0)^2+mg(7.5)$, so $v_f^2=49+147=196$ and $v_f=14$ m/s. Kinetic energy has no direction, so the launch angle does not enter.  
> (b) Horizontal velocity stays 7.0 m/s. By Pythagoras, the downward speed is $\sqrt{14^2-7^2}\approx12.1$ m/s. The direction is $\tan^{-1}(12.1/7.0)\approx60°$ below horizontal. From vertical motion, $t=12.1/9.8\approx1.24$ s.  
> (c) The chart gives only the speed. Direction and time came from "two motions, one clock".

**Gate to move on:** explain aloud why a steeper frictionless ramp gives the same final speed but a shorter time. If you cannot, revisit the dot product step for the speed, or the incline unit for the time.

---

### Retention Anchors

**Decision triggers**

- You are asked for a speed, height or spring compression by comparing two moments.
- Only gravity and ideal springs do net work.

**Invariant**

- $K+U_g+U_s$ is the same in both snapshots, when the condition above holds.

**Routine**

- System → force check → snapshots → zero height → bars → equation → sanity check.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Steeper means faster at the bottom" | Only the height change sets the change in speed squared |
| "Same final speed means same time" | The chart has no clock |
| Using distance along the ramp as $h$ | $h$ is vertical |
| Forgetting compression in the fall distance | Measure both snapshots from one zero |
| Cancelling mass with a spring present | Cancel only if every term contains $m$ |
| Treating $K$ as a force or an arrow | Energy has no direction |
