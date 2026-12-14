## Chapter 1 Synthesis: Kinematics: Describing Motion

This chapter built one toolkit in layers. A **frame** gives positions signs. Changes in position give **velocity**, and changes in velocity give **acceleration**. When acceleration is constant, one graph rebuilds every equation. That graph handles **free fall**, extends sideways into **projectiles**, and bends into **circular motion**. Throughout, the same habit applies: declare the frame and signs first, then reason.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Frame: origin, axes, + direction, clock"] --> P["Position"]
    P -->|"final minus initial"| D["Displacement"]
    D -->|"divide by time"| V["Velocity (signed)"]
    V -->|"divide change by time"| A["Acceleration (signed)"]
    V -->|"slope of x-t graph"| G1["Graph reading"]
    A -->|"slope of v-t graph"| G1
    G1 -->|"signed area reverses slope"| G1
    A -->|"a is constant: v-t is one straight line"| C["Constant-acceleration relations"]
    C -->|"a = -9.8 m/s2, up positive"| FF["Free fall"]
    FF -->|"add a sideways table, same clock"| PR["Projectile motion"]
    A -->|"direction change counts as acceleration"| CM["Circular motion: a = v2/r, inward"]
    CM -->|"release: leaves along the tangent"| PR
    CM --> NX["Next chapter: what produces acceleration"]
    PR --> NX
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Displacement** vs **distance** | You need *net change of position*, with direction and sign: $\Delta\vec r = \vec r_f - \vec r_i$. | You need the *total path length*, e.g. how far the odometer ticked. | Saying one lap displaces you 400 m. It is 0 m, while the distance is 400 m. |
| **Velocity** vs **speed** | The answer needs a sign or direction (the slope of $x$–$t$). | You only need "how fast", $\lvert v\rvert$. | Treating negative velocity as "slowing down" or "going backwards in position". Negative $v$ only means motion in the $-$ direction. |
| **Velocity** vs **acceleration** | Asking *how position changes* ($v=\Delta x/\Delta t$). | Asking *how velocity changes* ($a=\Delta v/\Delta t$). | Thinking "fast means large $a$" or "stopped means $a=0$". A cart at the top of its slide has $v=0$ and $a\neq 0$. |
| **Slope** vs **area** (on graphs) | You want a rate: $x$–$t$ slope gives $v$, $v$–$t$ slope gives $a$. | You want an accumulated change: $v$–$t$ area gives $\Delta x$, $a$–$t$ area gives $\Delta v$. | Reading a height as a slope, or forgetting that area below the axis is negative. |
| **Constant-$a$ relations** vs **area under a curve** | $a$ is the same at every instant in one stage ("steadily", "uniformly"). | $a$ changes, or the $v$–$t$ graph is curved. | Using one equation across a change of acceleration, or running a braking calculation past the moment of stopping. |
| **Free fall** vs **projectile** | Motion is along one vertical line. | There is also a sideways velocity. Use two tables on one clock. | Putting the full launch speed in a table, or mixing horizontal numbers into vertical equations. |
| **Straight-line $a$** vs **circular $a$** | The speed changes along a line ($a$ along $\vec v$). | Speed is constant but the direction turns ($a=v^2/r$, inward, $\perp \vec v$). | Concluding "constant speed means $a=0$". Direction changes count. |

### Interleaved Practice Set

> [!question] **Problem 1 — Up, over, and down**  
> Take *up* as positive. A ball leaves the ground at $+14.7\ \text{m/s}$ (use $g = 9.8\ \text{m/s}^2$).  
> (a) Find $v$ at $t = 1.0\ \text{s}$ and at $t = 2.0\ \text{s}$.  
> (b) At $t = 2.0\ \text{s}$, is the ball speeding up or slowing down?  
> (c) What is the acceleration at the very top? How high is the top?

> [!check]- Answer & Why  
> (a) Use $v = v_0 - gt$. At 1.0 s, $v = 14.7 - 9.8 = +4.9\ \text{m/s}$ (still rising). At 2.0 s, $v = 14.7 - 19.6 = -4.9\ \text{m/s}$ (now falling).  
> (b) $v$ is negative and $a=-9.8$ is negative. The signs match, so it is **speeding up**, even though $a$ is "negative". This is the same-sign rule for speeding up.  
> (c) $a = -9.8\ \text{m/s}^2$, the same as at every instant, because the apex is only where $v=0$. For the height, use $v^2 = v_0^2 - 2g\,\Delta y$ with $v=0$: $\Delta y = \dfrac{14.7^2}{2(9.8)} \approx 11.0\ \text{m}$.

> [!question] **Problem 2 — Braking, and flipping the frame**  
> A car moves at $20\ \text{m/s}$ and brakes steadily at $5\ \text{m/s}^2$ (the size of its acceleration).  
> (a) Taking the direction of travel as $+x$, find the stopping distance and stopping time.  
> (b) How far does it travel in 6 s of braking?  
> (c) Redo (a) with the frame flipped so the car moves in the $-x$ direction. What are $v_0$, $a$, and the displacement?

> [!check]- Answer & Why  
> (a) Here $v_0 = +20$ and $a = -5$ (opposite signs, so slowing). Time to stop: $0 = 20 - 5t \Rightarrow t = 4\ \text{s}$. Distance: $0 = 20^2 + 2(-5)\Delta x \Rightarrow \Delta x = 40\ \text{m}$.  
> (b) The car stops at 4 s and then stays put, so the answer is **40 m**. Plugging $t=6$ into the displacement formula gives $30\ \text{m}$, which is wrong because the formula assumed braking continues and the car would begin reversing.  
> (c) Now $v_0 = -20\ \text{m/s}$ and $a = +5\ \text{m/s}^2$. The displacement is $-40\ \text{m}$. The physics is identical. Only the signs changed, and the distance travelled is still 40 m.

> [!question] **Problem 3 — Rolling off a cliff**  
> A ball rolls off the edge of a $20\ \text{m}$ high cliff, leaving horizontally at $15\ \text{m/s}$. Ignore air resistance.  
> (a) How long until it lands, and how far from the base does it land?  
> (b) What are its velocity components and speed just before impact?  
> (c) What is the magnitude of its displacement from the launch point? Is it equal to the distance travelled along the curved path?  
> (d) If launched at $30\ \text{m/s}$ instead, what changes?

> [!check]- Answer & Why  
> (a) Vertical table (down negative): $\Delta y = -20 = -\tfrac12(9.8)t^2 \Rightarrow t \approx 2.02\ \text{s}$. Horizontal: $x = 15 \times 2.02 \approx 30.3\ \text{m}$.  
> (b) $v_x = 15\ \text{m/s}$ (unchanged). $v_y = -9.8 \times 2.02 \approx -19.8\ \text{m/s}$. Speed $= \sqrt{15^2 + 19.8^2} \approx 24.8\ \text{m/s}$.  
> (c) Displacement $= \sqrt{30.3^2 + 20^2} \approx 36.3\ \text{m}$ (a straight arrow from start to finish). The curved path is longer, so **distance > $|\Delta\vec r|$**.  
> (d) The fall time stays 2.02 s because the vertical table is unchanged. The range doubles to about 60.6 m. Both directions share one clock, and the sideways speed does not affect the fall.

> [!question] **Problem 4 — Same size of acceleration, different story**  
> Car A speeds up in a straight line from rest to $10\ \text{m/s}$ in $5\ \text{s}$. Car B drives around a flat circular curve of radius $50\ \text{m}$ at a steady $10\ \text{m/s}$.  
> (a) Find each car's acceleration magnitude and direction.  
> (b) Car B completes one full lap. What are its displacement, distance, and average velocity for the lap?  
> (c) If B's speed doubles on the same curve, what happens to $a$?

> [!check]- Answer & Why  
> (a) Car A: $a = \Delta v/\Delta t = 10/5 = 2\ \text{m/s}^2$, along its velocity. Car B: $a = v^2/r = 100/50 = 2\ \text{m/s}^2$, directed **inward**, perpendicular to its velocity. The sizes match but the directions and effects differ: A changes speed, B changes direction.  
> (b) Displacement $= 0$ (back at the start). Distance $= 2\pi(50) \approx 314\ \text{m}$. Average velocity $= 0$. Average speed is still $10\ \text{m/s}$.  
> (c) $a \propto v^2$, so doubling $v$ gives $4\times$, or $8\ \text{m/s}^2$. A full-lap average hides this: the average acceleration over a lap is also zero, yet the instantaneous $a$ is never zero. Use short windows for instantaneous values.

### Novel Transfer Challenge

> [!question] **The Ferris wheel release**  
> A Ferris wheel has radius $10\ \text{m}$, and its centre is $12\ \text{m}$ above the ground. It turns at a steady rim speed of $5\ \text{m/s}$. A rider at the very top lets go of a small ball. Treat the ball as a particle and ignore air resistance.  
> (a) What is the rider's acceleration (size and direction) just before release?  
> (b) What is the ball's velocity at the moment of release? Does it fly "outward" (upward)?  
> (c) How long does the ball take to reach the ground, and how far horizontally does it travel?  
> (d) What is the ball's acceleration just after release? Compare with (a).

> [!check]- Answer & Why  
> (a) Uniform circular motion: $a = v^2/r = 25/10 = 2.5\ \text{m/s}^2$, directed toward the centre, which at the top is **downward**.  
> (b) The ball leaves along the tangent. At the top, the tangent is horizontal, so $\vec v = 5\ \text{m/s}$ horizontally and $v_y = 0$. It does **not** fly radially outward.  
> (c) The release point is $12 + 10 = 22\ \text{m}$ above ground, so this is a horizontal launch. Vertical (down negative): $-22 = -\tfrac12(9.8)t^2 \Rightarrow t \approx 2.12\ \text{s}$. Horizontal: $x = 5 \times 2.12 \approx 10.6\ \text{m}$. The ball's impact velocity is about $v_x=5$, $v_y \approx -20.8\ \text{m/s}$.  
> (d) $a = 9.8\ \text{m/s}^2$ downward, which is a jump from $2.5$ to $9.8$. While on the wheel, the rider's acceleration is set by the circular path (the seat holds them on it). Once free, only gravity sets the ball's acceleration. Horizontal velocity stays constant, and the vertical and horizontal motions run on one clock. The same toolkit covers all of it: a frame with signs, tangent velocity, $a=v^2/r$, and two projectile tables.
