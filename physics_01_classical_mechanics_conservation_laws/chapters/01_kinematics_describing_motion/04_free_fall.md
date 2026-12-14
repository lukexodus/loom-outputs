## Free Fall

### Advance Organizer

**Where you are.** This is Chapter 1, Kinematics, which describes *how* things move and leaves *why* for later. You apply your constant-acceleration tools to the most common real case: something dropped or thrown straight up or down.

**Refresher.** With constant acceleration, the velocity–time ($v$–$t$) graph is a straight line, so $v = v_0 + at$, the displacement is the trapezium-shaped area under that line, and removing $t$ gives $v^2 = v_0^2 + 2a\,\Delta y$.

**Problem solved.** You will find how high a thrown object goes, when it lands, and how fast it is moving, all from one set of equations.

**Words for this unit**

| Term | Plain meaning |
| --- | --- |
| **Free fall** | Motion after release when Earth's gravity is the only influence counted, even while the object is still going up |
| **Apex** | The highest point of the flight |
| **Air resistance** (or **drag**) | The way air hinders an object moving through it |
| **Idealisation** | A deliberate simplification that leaves out a small effect |

> [!question] Entry Prediction  
> A ball is thrown straight up. At the apex it is momentarily not moving.
>
> 1. What is its acceleration at that instant: zero, $9.8\ \text{m/s}^2$ downward, or something else?
> 2. A $1\ \text{kg}$ steel ball and a $5\ \text{kg}$ steel ball are dropped together from $2\ \text{m}$. Which lands first?
>
> Write down an answer **and a reason** before opening.

> [!check]- Answer & Why
>
> 1. **$9.8\ \text{m/s}^2$ downward.** Acceleration measures how fast velocity is *changing*, not how big the velocity is. At the apex the velocity is zero but is in the middle of changing from upward to downward.
> 2. **They land essentially together.** Air hardly affects either ball over $2\ \text{m}$, and without air, the rate of fall does not depend on how heavy the object is.
>
> If you guessed otherwise, keep your reason in mind. Both ideas are tested below.

### Concrete-to-Abstract Model

#### Case 1: a coin and a sheet of paper

Try this now.

1. Drop a coin and a flat sheet of paper from shoulder height. The coin lands well before the paper.
2. Crumple the same sheet into a tight ball and drop both again. They now land nearly together.

The paper did not get any heavier. Only its **shape** changed, so the lag in step 1 came from the air.

This suggests the idealisation we will use: **treat air resistance as negligible**. It works well for small, dense objects moving fairly slowly, such as a coin or stone over a few metres.

With the air ignored, every object near Earth's surface has the same downward acceleration, called $g$:

$$
g \approx 9.8\ \text{m/s}^2
$$

Read this as "each second, the velocity changes by $9.8\ \text{m/s}$ in the downward direction."

#### Case 2: a ball thrown straight up at 19.6 m/s

Choose **up as positive**, put the origin at the release point, and start the clock at release. Each second, subtract $9.8$ from the velocity. For each one-second step, the change in height is the average velocity times $1\ \text{s}$.

| $t$ (s) | $v$ (m/s) | Height $y$ (m) | $a$ (m/s²) | What is happening |
| --- | --- | --- | --- | --- |
| 0 | $+19.6$ | $0$ | $-9.8$ | Just released, rising |
| 1 | $+9.8$ | $14.7$ | $-9.8$ | Rising, slowing |
| 2 | $0$ | $19.6$ | $-9.8$ | Apex |
| 3 | $-9.8$ | $14.7$ | $-9.8$ | Falling, speeding up |
| 4 | $-19.6$ | $0$ | $-9.8$ | Back at release height |

#### The same data as pictures

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" font-family="sans-serif" font-size="12">  
<title>Thrown ball: height snapshots and velocity-time graph (svg_diagram)</title>  
<text x="10" y="16" fill="currentColor" font-weight="bold">Snapshots, heights to scale (svg_diagram)</text>  
<text x="10" y="34" fill="`#1c7ed6`">solid = velocity</text>  
<text x="130" y="34" fill="`#e8590c`">dashed = acceleration</text>  
<g stroke="currentColor" stroke-opacity="0.25">  
<line x1="10" y1="60" x2="310" y2="60" />  
<line x1="10" y1="115" x2="310" y2="115" />  
<line x1="10" y1="280" x2="310" y2="280" />  
</g>  
<g fill="currentColor" font-size="10">  
<text x="8" y="56">19.6 m</text>  
<text x="8" y="111">14.7 m</text>  
<text x="8" y="276">0 m</text>  
</g>  
<g fill="currentColor">  
<circle cx="50" cy="280" r="6" />  
<circle cx="105" cy="115" r="6" />  
<circle cx="160" cy="60" r="6" />  
<circle cx="215" cy="115" r="6" />  
<circle cx="270" cy="280" r="6" />  
</g>  
<g stroke="`#1c7ed6`" stroke-width="2.5" marker-end="url(#ff-v)">  
<line x1="50" y1="280" x2="50" y2="230" />  
<line x1="105" y1="115" x2="105" y2="90" />  
<line x1="215" y1="115" x2="215" y2="140" />  
<line x1="270" y1="280" x2="270" y2="330" />  
</g>  
<g stroke="`#e8590c`" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#ff-a)">  
<line x1="66" y1="280" x2="66" y2="310" />  
<line x1="121" y1="115" x2="121" y2="145" />  
<line x1="176" y1="60" x2="176" y2="90" />  
<line x1="231" y1="115" x2="231" y2="145" />  
<line x1="286" y1="280" x2="286" y2="310" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="160" y="50">v = 0</text>  
<text x="50" y="348">0 s</text>  
<text x="105" y="348">1 s</text>  
<text x="160" y="348">2 s</text>  
<text x="215" y="348">3 s</text>  
<text x="270" y="348">4 s</text>  
</g>  
<text x="10" y="366" fill="currentColor" font-size="10">Motion is purely vertical; columns are spread out only so you can see them.</text>  
<text x="350" y="50" fill="currentColor" font-weight="bold">Velocity (m/s) against time (s)</text>  
<line x1="380" y1="62" x2="380" y2="300" stroke="currentColor" />  
<line x1="380" y1="180" x2="615" y2="180" stroke="currentColor" />  
<line x1="380" y1="70" x2="600" y2="290" stroke="`#1c7ed6`" stroke-width="2.5" />  
<g fill="`#1c7ed6`">  
<circle cx="380" cy="70" r="4" />  
<circle cx="435" cy="125" r="4" />  
<circle cx="490" cy="180" r="4" />  
<circle cx="545" cy="235" r="4" />  
<circle cx="600" cy="290" r="4" />  
</g>  
<g fill="currentColor">  
<text x="375" y="74" text-anchor="end">+19.6</text>  
<text x="375" y="184" text-anchor="end">0</text>  
<text x="375" y="294" text-anchor="end">−19.6</text>  
<text x="435" y="196" text-anchor="middle">1</text>  
<text x="486" y="196" text-anchor="middle">2</text>  
<text x="545" y="196" text-anchor="middle">3</text>  
<text x="600" y="196" text-anchor="middle">4</text>  
<text x="500" y="170">apex: v = 0</text>  
<text x="455" y="105">same slope everywhere:</text>  
<text x="455" y="121">−9.8 m/s²</text>  
</g>  
</svg>

The velocity arrows shrink, vanish, then flip. The acceleration arrow **never changes**. On the graph, that is one straight line passing through zero without bending.

#### The invariant (what stays the same)

With **up positive**, $a = -g$ for the whole flight: rising, at the apex, and falling. Put this into your constant-acceleration equations, with $y_0$ and $v_0$ the starting height and velocity:

$$
v = v_0 - gt
$$

$$
y - y_0 = \tfrac{1}{2}(v_0 + v)\,t = v_0 t - \tfrac{1}{2}gt^2
$$

$$
v^2 = v_0^2 - 2g\,(y - y_0)
$$

The second form of the height equation comes from substituting $v = v_0 - gt$ into the trapezium area.

#### One sign convention, start to finish

A **sign convention** is your choice of which direction counts as positive. Choose once and do not switch at the apex.

| Phase | Sign of $v$ | Sign of $a$ | Speed |
| --- | --- | --- | --- |
| Rising | $+$ | $-$ | Decreasing (signs oppose) |
| Apex | $0$ | $-$ | Momentarily zero |
| Falling | $-$ | $-$ | Increasing (signs agree) |

A negative acceleration does **not** automatically mean "slowing down."

### Worked -> Faded Practice + Misconception Repair

#### Worked example: throw from a balcony

A ball is thrown straight up at $14.7\ \text{m/s}$ from a balcony $19.6\ \text{m}$ above the ground. Find (a) the time to the apex, (b) the apex height, and (c) the velocity and time just before it hits the ground.

**Step 0: set up.** Up is positive, the origin is on the ground, and the clock starts at release. So $y_0 = +19.6\ \text{m}$, $v_0 = +14.7\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$.  
*Why:* fixing the signs first means the algebra tracks direction for you.

**Step 1: time to apex.** The apex is the instant when $v = 0$.

$$
0 = 14.7 - 9.8t \;\Rightarrow\; t = 1.5\ \text{s}
$$

*Why:* "highest point" is a statement about velocity, and it gives the missing number.

**Step 2: apex height.** Use the area under the $v$–$t$ graph.

$$
y = 19.6 + \tfrac{1}{2}(14.7 + 0)(1.5) = 30.6\ \text{m (rounded)}
$$

*Why:* the height equals the starting height **plus** the displacement.

**Step 3: velocity at the ground.** The ground is $y = 0$. Time is unknown, so use the equation without $t$.

$$
v^2 = 14.7^2 - 2(9.8)(0 - 19.6) = 600.25
$$

$$
v = -24.5\ \text{m/s}
$$

*Why the minus sign:* a square root gives $\pm 24.5$. The ball is moving downward just before landing, so choose the negative value.

**Step 4: landing time.**

$$
-24.5 = 14.7 - 9.8t \;\Rightarrow\; t = 4.0\ \text{s}
$$

*Why:* one equation covers the whole flight, so there is no need to split it at the apex.

**Check:** $y(4) = 19.6 + 14.7(4) - 4.9(4)^2 = 0$. ✓

#### Faded practice: you finish it

> [!question] Complete steps 3 to 5  
> A ball is thrown straight up from ground level at $24.5\ \text{m/s}$. Describe it at $t = 4.0\ \text{s}$.
>
> - **Step 1 (given):** up positive, $y_0 = 0$, $v_0 = +24.5\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$.
> - **Step 2 (given):** the apex occurs when $0 = 24.5 - 9.8t$, so $t = 2.5\ \text{s}$.
> - **Step 3:** $v(4.0) = \ ?$
> - **Step 4:** $y(4.0) = \ ?$
> - **Step 5:** Is the ball rising or falling? How do you know?

> [!check]- Answer & Why
>
> - **Step 3:** $v = 24.5 - 9.8(4.0) = -14.7\ \text{m/s}$.
> - **Step 4:** $y = \tfrac{1}{2}(24.5 + (-14.7))(4.0) = 19.6\ \text{m}$. The signed average handles the rise and the partial fall together.
> - **Step 5:** Falling, because $v$ is negative. This agrees with $4.0\ \text{s}$ being later than the apex at $2.5\ \text{s}$. A positive $y$ only says the ball is still above its starting point, not which way it is moving.

#### Misconception 1: "Heavier objects fall faster"

Suppose it were true, so a heavy stone naturally falls faster than a light one. Now **tie them together** and ask how the pair falls.

- **Argument A:** the slower light stone holds back the faster heavy one, so the pair falls *slower* than the heavy stone alone.
- **Argument B:** the pair is heavier than the heavy stone alone, so it must fall *faster*.

One starting idea gives two opposite answers, so the idea is faulty. Equal rates of fall remove the contradiction, and experiments where air is removed confirm this. On the airless Moon in 1971, an Apollo 15 astronaut dropped a hammer and a feather, and they landed together. (The Moon's $g$ is smaller than Earth's, but it is the same for both objects.)

**Why the belief feels right:** in air, light and spread-out objects really do lag. The cause is how much the air affects them compared with their heaviness, as your crumpled paper showed.

#### Misconception 2: "Acceleration is zero at the apex"

Look $0.1\ \text{s}$ on either side of the apex:

| Instant | Velocity (m/s) |
| --- | --- |
| $0.1\ \text{s}$ before | $+0.98$ |
| Apex | $0$ |
| $0.1\ \text{s}$ after | $-0.98$ |

$$
a = \frac{\Delta v}{\Delta t} = \frac{-0.98 - 0.98}{0.2} = -9.8\ \text{m/s}^2
$$

The velocity is passing **through** zero, not resting there. If acceleration switched off when $v$ reached zero, nothing would change the velocity again, and the ball would hang in mid-air.

#### Where the model applies and where it breaks

| Condition | Model works | Model breaks |
| --- | --- | --- |
| Time window | After release, before impact | While in the hand, or during the landing |
| Air | Drag is negligible (dense, compact, fairly slow) | Feather, parachute, skydiver at high speed |
| Height | Tiny compared with Earth's radius (about $6400\ \text{km}$) | Hundreds of kilometres up, where $g$ is noticeably smaller |

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A classmate uses $a = -9.8$ on the way up and $a = +9.8$ on the way down, keeping up as positive. Explain what is wrong. Then say what would change if someone chose **down** as positive from the start.

> [!check]- Answer & Why  
> Gravity's acceleration points **downward in every phase**. With up positive it is $-9.8\ \text{m/s}^2$ throughout. The switch from rising to falling is a change in the sign of **velocity**, not acceleration. Using $+9.8$ on the way down would mean a falling ball's upward-positive velocity is increasing, so it would slow its fall and turn back up.
>
> With down positive, $a = +9.8\ \text{m/s}^2$ throughout, a rising ball has negative $v$, and positions above the origin are negative. The signs of the numbers flip, but times, speeds and heights above the ground are physically the same.

> [!question] 2. New situation: the sandbag  
> A hot-air balloon is **rising** at a steady $4.9\ \text{m/s}$. When it is $98\ \text{m}$ above the ground, a sandbag is released (not thrown). Ignore air resistance. Treat the bag as a point.
>
> 1. What are the bag's velocity and acceleration just after release?
> 2. How high does it get?
> 3. How fast is it moving just before landing, and how long after release does it land?

> [!check]- Answer & Why  
> Up positive, origin on the ground.
>
> 1. $v_0 = +4.9\ \text{m/s}$, $a = -9.8\ \text{m/s}^2$. The bag was already moving with the balloon, so it keeps that velocity at the instant of release. "Released" means no *extra* velocity, not zero velocity.
> 2. At the apex $v = 0$: $0 = 4.9^2 - 2(9.8)(y - 98)$, so $y = 99.2\ \text{m}$ (rounded). It rises a little before falling.
> 3. $v^2 = 4.9^2 - 2(9.8)(0 - 98) = 1944.81$, so $v = -44.1\ \text{m/s}$, a speed of $44.1\ \text{m/s}$. Then $-44.1 = 4.9 - 9.8t$ gives $t = 5.0\ \text{s}$.
>
> **Boundary note:** at speeds this high, drag on a real sandbag may be noticeable, so expect a somewhat longer fall and a lower landing speed than the model predicts.

### Retention Anchors

**Core primitives**

- $g \approx 9.8\ \text{m/s}^2$, directed downward.
- Up positive means $a = -g$ in every phase of free fall.
- $v = v_0 - gt$
- $y - y_0 = v_0 t - \tfrac{1}{2}gt^2$
- $v^2 = v_0^2 - 2g(y - y_0)$

**Causal edges**

```mermaid
flowchart TD
    A["Air resistance negligible, near Earth's surface"] --> B["Acceleration is constant: 9.8 m/s² downward"]
    B --> C["v-t graph is one straight line"]
    C --> D["Velocity: positive, then zero, then negative (up positive)"]
    C --> E["Signed area under the line gives change in height"]
    D --> F["Apex occurs where v = 0, with a still -9.8"]
    E --> F
```

**Boundary conditions**

- Valid only between release and impact.
- Needs negligible drag.
- Needs heights small compared with Earth's radius.

**One-line test:** "Which way is positive, what is $v_0$ with its sign, and what do I know at the instant I care about?"

**Next:** *Projectiles: Two Motions, One Clock* extends these tools to objects that also travel sideways.
