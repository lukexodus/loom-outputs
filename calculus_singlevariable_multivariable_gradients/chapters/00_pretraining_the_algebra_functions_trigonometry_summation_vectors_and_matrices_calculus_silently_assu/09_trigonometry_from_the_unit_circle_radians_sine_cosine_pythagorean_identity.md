## Trigonometry from the unit circle: radians, sine, cosine, Pythagorean identity

### Advance Organizer

**Where you are.** This is Chapter 0, the pre-training chapter. It collects the algebra and geometry that calculus uses without comment. This unit adds the one family of functions calculus needs for anything that rotates, oscillates, or repeats: sine and cosine.

**What you already have.** Three earlier ideas carry this unit:

- A function is a rule that gives exactly one output for each input, written $f(x)$.
- A point $(x, y)$ is located on the plane by moving $x$ across and $y$ up.
- In a right triangle with legs $a$, $b$ and hypotenuse $c$, $a^2 + b^2 = c^2$.

**The problem this unit solves.** Angles are usually measured in degrees, where a full turn is 360. That number is a historical convention, so it makes formulas clumsy. Calculus needs an angle unit built from the geometry itself. This unit builds that unit (the *radian*) and then defines sine and cosine as coordinates on a circle. Everything else, including the identity $\sin^2\theta + \cos^2\theta = 1$, follows from the Pythagorean theorem.

**Four ideas, in order:**

1. Radian measure as distance walked along a circle of radius 1.
2. $\cos\theta$ and $\sin\theta$ as the $(x, y)$ coordinates of where you stop.
3. The identity $\sin^2\theta + \cos^2\theta = 1$.
4. Exact values at $0, \pi/6, \pi/4, \pi/3, \pi/2$ from two special triangles.

> [!question] Entry Prediction  
> Picture a circular track with radius 1 meter, centered at the origin $(0,0)$ of a coordinate plane. You start at $(1, 0)$ and walk counterclockwise along the track until you have gone exactly one quarter of the way around. Commit to two predictions before opening the key.
>
> 1. How many meters did you walk? (Hint: the distance all the way around a circle of radius $r$ is $2\pi r$.)
> 2. What are your coordinates $(x, y)$ at the stopping point?

> [!check]- Answer & Why  
> **Distance:** the full lap is $2\pi \cdot 1 = 2\pi$ meters, so a quarter lap is $2\pi/4 = \pi/2 \approx 1.571$ meters.  
> **Coordinates:** a quarter turn counterclockwise from the rightmost point $(1,0)$ lands at the topmost point $(0, 1)$.  
> **Why this matters:** the distance walked, $\pi/2$, is the *radian measure* of a quarter turn. The coordinates, $0$ and $1$, are $\cos(\pi/2)$ and $\sin(\pi/2)$. The rest of the unit generalizes this one trip.

### Concrete-to-Abstract Model

#### Step 1 — Measure angle by distance walked

Keep the track of radius 1 (the **unit circle**). Stand at $(1,0)$ and walk counterclockwise. The straight line from the origin to your position sweeps out an angle with the positive $x$-axis. Instead of counting degrees, record how far you walked along the track.

**Definition.** The **radian measure** of an angle is the arc length walked on the unit circle to sweep it out. The symbol $\theta$ (theta) names an angle. A *radian* is a unit of arc length on a circle of radius 1, so unlike a degree it has a geometric meaning.

| Fraction of a lap | Degrees | Arc length walked (radians) |
| --- | --- | --- |
| full lap | 360° | $2\pi$ |
| half lap | 180° | $\pi$ |
| quarter lap | 90° | $\pi/2$ |
| one sixth of a lap | 60° | $\pi/3$ |
| one eighth of a lap | 45° | $\pi/4$ |
| one twelfth of a lap | 30° | $\pi/6$ |

Every row is the same fraction of a lap applied to both the 360 and the $2\pi$. Because $360° = 2\pi$ radians, we get the conversion rule:

$$
\text{radians} = \text{degrees} \times \frac{\pi}{180}, \qquad \text{degrees} = \text{radians} \times \frac{180}{\pi}.
$$

Check: $45 \times \pi/180 = \pi/4$ ✓.

#### Step 2 — Arc length and sector area for any radius

Now take a circle of any radius $r$ and an angle $\theta$ in radians. The fraction of a lap is $\theta/(2\pi)$.

- **Arc length:** the fraction times the full circumference, $\dfrac{\theta}{2\pi}\cdot 2\pi r = r\theta$.
- **Sector area** (the pizza slice): the fraction times the full area, $\dfrac{\theta}{2\pi}\cdot \pi r^2 = \dfrac{r^2\theta}{2}$.

The $2\pi$ and $\pi$ cancel *only because $\theta$ is in radians*. For $r = 1$ these become arc length $\theta$ (the definition) and area $\theta/2$.

#### Step 3 — Coordinates make sine and cosine

Walk an arc of length $\theta$ and stop at a point $P$. Its coordinates depend on $\theta$ and only on $\theta$, so each coordinate is a function of $\theta$ with one output per input. We name them:

$$
\cos\theta = x\text{-coordinate of } P, \qquad \sin\theta = y\text{-coordinate of } P.
$$

The diagram below shows one stopping point at $\theta = \pi/3$ and marks the other standard angles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 360" role="img" aria-label="Unit circle with point P at angle pi over 3, cosine as horizontal distance, sine as vertical distance" style="max-width:380px;width:100%;height:auto;font-family:sans-serif;font-size:13px;color:inherit">  
 <title>Unit circle (svg_diagram): cos θ is the x-coordinate, sin θ is the y-coordinate, radius = 1</title>  
 <line x1="40" y1="180" x2="330" y2="180" stroke="currentColor" stroke-width="1" />  
 <line x1="180" y1="330" x2="180" y2="30" stroke="currentColor" stroke-width="1" />  
 <text x="326" y="198" fill="currentColor">x</text>  
 <text x="186" y="40" fill="currentColor">y</text>  
 <circle cx="180" cy="180" r="120" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <line x1="180" y1="180" x2="240" y2="76.1" stroke="currentColor" stroke-width="2" />  
 <line x1="240" y1="76.1" x2="240" y2="180" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <line x1="180" y1="180" x2="240" y2="180" stroke="currentColor" stroke-width="3" />  
 <path d="M 205 180 A 25 25 0 0 0 192.5 158.4" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="240" cy="76.1" r="4" fill="currentColor" />  
 <circle cx="283.9" cy="120" r="3" fill="currentColor" />  
 <circle cx="264.9" cy="95.1" r="3" fill="currentColor" />  
 <circle cx="180" cy="60" r="3" fill="currentColor" />  
 <circle cx="300" cy="180" r="3" fill="currentColor" />  
 <text x="232" y="68" text-anchor="end" fill="currentColor">P at π/3</text>  
 <text x="272" y="88" fill="currentColor">π/4</text>  
 <text x="292" y="122" fill="currentColor">π/6</text>  
 <text x="186" y="56" fill="currentColor">π/2</text>  
 <text x="304" y="198" fill="currentColor">0</text>  
 <text x="196" y="122" text-anchor="end" fill="currentColor">1</text>  
 <text x="208" y="198" fill="currentColor">cos θ</text>  
 <text x="246" y="150" fill="currentColor">sin θ</text>  
 <text x="212" y="172" fill="currentColor">θ</text>  
</svg>

The solid horizontal segment has length $\cos\theta$, the dashed vertical segment has length $\sin\theta$, and the slanted segment is a radius of length 1. Together they form a right triangle.

#### Step 4 — The invariant: the Pythagorean identity

Apply $a^2 + b^2 = c^2$ to that right triangle. The legs are $\cos\theta$ and $\sin\theta$ and the hypotenuse is 1:

$$
\cos^2\theta + \sin^2\theta = 1^2 = 1.
$$

Here $\sin^2\theta$ means $(\sin\theta)^2$, the sine squared, not the sine of a squared angle. Equivalently, every point $(x, y)$ on the unit circle satisfies $x^2 + y^2 = 1$. This is the circle's equation, and the identity is that equation written with $x = \cos\theta$ and $y = \sin\theta$. The identity holds for **every** $\theta$, not just the special ones.

> [!question] Check your model  
> Using only the diagram and the table above, predict $\cos(\pi)$ and $\sin(\pi)$. Then confirm that your answer satisfies $\cos^2 + \sin^2 = 1$.

> [!check]- Answer & Why  
> An arc of length $\pi$ is half a lap, which ends at the leftmost point $(-1, 0)$. So $\cos\pi = -1$ and $\sin\pi = 0$. Check: $(-1)^2 + 0^2 = 1$ ✓.  
> **Why:** cosine and sine are coordinates, so they can be negative. Left of the $y$-axis means negative $x$, which means negative cosine. The identity involves squares, so the sign does not break it.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A — Arc length and sector area on a larger circle

*Problem.* A runner on a circular track of radius 5 m sweeps through 36° around the center. Find the arc length and the sector area.

| Step | Work | Why |
| --- | --- | --- |
| 1. Convert to radians | $\theta = 36 \times \dfrac{\pi}{180} = \dfrac{\pi}{5}$ | The formulas $r\theta$ and $r^2\theta/2$ are valid only for radians. |
| 2. Arc length | $r\theta = 5 \cdot \dfrac{\pi}{5} = \pi$ m | Fraction of lap times circumference, simplified. |
| 3. Sector area | $\dfrac{r^2\theta}{2} = \dfrac{25 \cdot \pi/5}{2} = \dfrac{5\pi}{2}$ m² | Fraction of lap times circle area, simplified. |
| 4. Cross-check | 36° is $36/360 = 1/10$ of a lap. Circumference $10\pi$, so $10\pi/10 = \pi$ ✓. Area $25\pi/10 = 5\pi/2$ ✓. | The two independent routes agree, which confirms the radian formulas. |

> [!question] Faded Step A  
> A circle has radius 3 m. A sector spans 60°. Complete the table: (1) $\theta$ in radians, (2) arc length, (3) sector area. Then cross-check using the fraction of a lap.

> [!check]- Answer & Why  
> (1) $\theta = 60 \times \pi/180 = \pi/3$.  
> (2) Arc length $= r\theta = 3 \cdot \pi/3 = \pi$ m.  
> (3) Area $= \dfrac{r^2\theta}{2} = \dfrac{9 \cdot \pi/3}{2} = \dfrac{3\pi}{2}$ m².  
> Cross-check: 60° is $1/6$ of a lap. Circumference $6\pi$, so $6\pi/6 = \pi$ ✓. Area $9\pi/6 = 3\pi/2$ ✓.  
> **Why it works:** the radius-times-angle formula is just "fraction of a lap times the full circle," with the $\pi$'s cancelling because the angle was in radians.

#### Worked Example B — Exact values at $\pi/4$ and $\pi/3$ from special triangles

*Goal.* Find $\cos\theta$ and $\sin\theta$ exactly, with no calculator, at $\theta = \pi/4$ and $\theta = \pi/3$.

**At $\pi/4$ (45°).** The point $P$, the origin, and the foot of the dashed segment form a right triangle with a 45° angle at the origin. A right triangle with one 45° angle has a second acute angle of 45° too, so the two legs are equal. Call each leg $a$, with hypotenuse 1.

1. Pythagorean theorem: $a^2 + a^2 = 1$, so $2a^2 = 1$ and $a^2 = \tfrac12$.
2. Take the positive root, since lengths here are positive: $a = \dfrac{1}{\sqrt2}$.
3. Remove the radical from the denominator by multiplying top and bottom by $\sqrt2$: $\dfrac{1}{\sqrt2}\cdot\dfrac{\sqrt2}{\sqrt2} = \dfrac{\sqrt2}{2}$.

So $\cos\dfrac{\pi}{4} = \sin\dfrac{\pi}{4} = \dfrac{\sqrt2}{2} \approx 0.707$.

**At $\pi/3$ (60°).** Draw an equilateral triangle with all sides 1 (all angles 60°). Drop a straight line from the top vertex to the middle of the base. By symmetry it splits the triangle into two identical right triangles, each with hypotenuse 1, a short base of $\tfrac12$, and angles 30°, 60°, 90°.

1. The 60° angle sits at a bottom corner. Place it at the origin with the hypotenuse of length 1 as the radius.
2. The leg next to that angle is the half-base, so $\cos\dfrac{\pi}{3} = \dfrac12$.
3. The other leg, the height $h$, comes from the Pythagorean theorem: $\left(\tfrac12\right)^2 + h^2 = 1$. So $h^2 = 1 - \tfrac14 = \tfrac34$ and $h = \dfrac{\sqrt3}{2}$.

So $\sin\dfrac{\pi}{3} = \dfrac{\sqrt3}{2} \approx 0.866$.

> [!question] Faded Step B  
> Use the same half-equilateral triangle to find $\cos\dfrac{\pi}{6}$ and $\sin\dfrac{\pi}{6}$. Which angle of the triangle is now at the origin, and which leg is the $x$-coordinate?

> [!check]- Answer & Why  
> The 30° angle (π/6) is now at the origin, with the hypotenuse of length 1 as the radius. The leg *next to* the 30° angle is the height, so $\cos\dfrac{\pi}{6} = \dfrac{\sqrt3}{2}$. The leg *across from* the 30° angle is the half-base, so $\sin\dfrac{\pi}{6} = \dfrac12$.  
> **Why:** it is the same triangle, but the roles of the two legs swap when you move from the 60° angle to the 30° angle. Check with the identity: $\left(\tfrac{\sqrt3}{2}\right)^2 + \left(\tfrac12\right)^2 = \tfrac34 + \tfrac14 = 1$ ✓.

The edge angles come straight from the circle's coordinates: at $0$ the point is $(1,0)$, and at $\pi/2$ it is $(0,1)$.

| $\theta$ (rad) | Degrees | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- | --- |
| $0$ | 0° | $1$ | $0$ |
| $\pi/6$ | 30° | $\dfrac{\sqrt3}{2}$ | $\dfrac12$ |
| $\pi/4$ | 45° | $\dfrac{\sqrt2}{2}$ | $\dfrac{\sqrt2}{2}$ |
| $\pi/3$ | 60° | $\dfrac12$ | $\dfrac{\sqrt3}{2}$ |
| $\pi/2$ | 90° | $0$ | $1$ |

Notice the cosine column reads top to bottom as $1, \tfrac{\sqrt3}{2}, \tfrac{\sqrt2}{2}, \tfrac12, 0$, and the sine column is the same list reversed.

#### Worked Example C — Using the identity to find the missing coordinate

*Problem.* An angle $\theta$ between 0 and $\pi/2$ has $\cos\theta = \dfrac35$. Find $\sin\theta$.

1. Start from the identity: $\sin^2\theta + \cos^2\theta = 1$.
2. Substitute: $\sin^2\theta + \dfrac{9}{25} = 1$.
3. Isolate: $\sin^2\theta = 1 - \dfrac{9}{25} = \dfrac{25}{25} - \dfrac{9}{25} = \dfrac{16}{25}$.
4. Square-root: $\sin\theta = \pm\dfrac45$.
5. Choose the sign. The angle is between 0 and $\pi/2$, so the point is in the upper right of the plane, where $y > 0$. Therefore $\sin\theta = +\dfrac45$.

Step 5 is the reason the identity alone does not finish the job. It gives $\sin^2$, and the picture decides the sign. The point $(3/5, 4/5)$ is on the circle: $0.36 + 0.64 = 1$ ✓.

> [!question] Faded Step C  
> An angle between 0 and $\pi/2$ has $\sin\theta = \dfrac{8}{17}$. Find $\cos\theta$, and justify the sign.

> [!check]- Answer & Why  
> $\cos^2\theta = 1 - \dfrac{64}{289} = \dfrac{225}{289}$, so $\cos\theta = \pm\dfrac{15}{17}$. For an angle between 0 and $\pi/2$ the point is right of the $y$-axis, so $x > 0$ and $\cos\theta = \dfrac{15}{17}$.  
> **Why:** the identity is the circle's equation, which fixes the *size* of the second coordinate. The quadrant fixes its *sign*.

#### Misconception Repair 1 — "$\sin(a+b) = \sin a + \sin b$"

This feels natural because it looks like the distributive law, $c(a+b) = ca + cb$. But sine is not "multiply by $c$." It is a function, and in general $f(a+b) \ne f(a) + f(b)$. Test it with the substitution check from earlier, which refutes a claim with one counterexample.

Take $a = b = \dfrac{\pi}{6}$.

- Left side: $\sin\!\left(\dfrac{\pi}{6}+\dfrac{\pi}{6}\right) = \sin\dfrac{\pi}{3} = \dfrac{\sqrt3}{2} \approx 0.866$.
- Right side: $\sin\dfrac{\pi}{6} + \sin\dfrac{\pi}{6} = \dfrac12 + \dfrac12 = 1$.

Since $0.866 \ne 1$, the claim is false. A second counterexample, $a = b = \dfrac{\pi}{2}$, gives left $\sin\pi = 0$ and right $1 + 1 = 2$. The right side exceeds 1, which no $y$-coordinate on a radius-1 circle ever can.

**Why it fails, in the picture.** Doubling the angle doubles the arc walked, but the *height* does not double. The track curves, so height grows quickly at first, then flattens near the top and shrinks. A correct rule for $\sin(a+b)$ exists, and a later unit derives it. It is not a plain sum.

#### Misconception Repair 2 — "Radians are just another unit like degrees"

Suppose that were true. Then $r\theta$ would give arc length in any angle unit. Test a quarter lap on the unit circle:

- Radians: $\theta = \pi/2$, so $r\theta = \pi/2 \approx 1.57$ ✓. This matches the quarter of a $2\pi$-meter lap.
- Degrees: $\theta = 90$, so $r\theta = 90$. That is an arc of 90 meters on a track whose full lap is only about 6.28 meters. ✗

The formula is not tied to "angle" in general. It is tied to the specific unit that *is* arc length on the unit circle. The same holds for the sector area $r^2\theta/2$ and, in later units, for derivatives of sine and cosine.

**Boundary condition.** Calculators and code libraries have a degree mode and a radian mode, and computing languages typically assume radians. The number $30$ means 30 *radians* (about 4.8 full laps) if you meant 30°. In radian mode, $\sin(30) \approx -0.988$, not $0.5$. Always convert first: $30° = \pi/6$, and $\sin(\pi/6) = 0.5$.

### Exit Check (Production & Transfer)

Do these without looking back at the worked examples.

> [!question] Exit Check 1 — Causal explanation  
> In your own words, explain *why* $\sin^2\theta + \cos^2\theta = 1$ is true for every angle $\theta$, and not only for the special angles in the table. Name the definitions and the earlier fact it depends on.

> [!check]- Answer & Why  
> For any $\theta$, walk an arc of length $\theta$ along the unit circle to a point $P$. By definition $\cos\theta$ is the $x$-coordinate of $P$ and $\sin\theta$ is the $y$-coordinate. The segment from the origin to $P$ is a radius, so its length is 1. The coordinates and the radius form a right triangle (or, at the axes, a degenerate one), so the Pythagorean theorem gives $x^2 + y^2 = 1^2$, i.e. $\cos^2\theta + \sin^2\theta = 1$.  
> **Why it holds for every angle:** the argument never used a specific value of $\theta$. It used only that $P$ is on a circle of radius 1. Any angle gives such a point.

> [!question] Exit Check 2 — Application in radians  
> A wheel has radius 0.4 m and turns through an angle of 2.5 radians. (a) How far does a point on the rim travel along the arc? (b) What area does the swept sector cover?

> [!check]- Answer & Why  
> (a) Arc length $= r\theta = 0.4 \times 2.5 = 1$ m.  
> (b) Sector area $= \dfrac{r^2\theta}{2} = \dfrac{(0.16)(2.5)}{2} = \dfrac{0.4}{2} = 0.2$ m².  
> **Why:** the angle was given in radians, so no conversion was needed and both formulas apply directly.

> [!question] Exit Check 3 — Error diagnosis and repair  
> A classmate says: "A 30° slice of a circle of radius 6 has arc length $r\theta = 6 \times 30 = 180$." (a) Explain what is wrong. (b) Give the correct arc length. (c) Is the classmate's number plausible for a full lap of that circle?

> [!check]- Answer & Why  
> (a) The formula $r\theta$ requires $\theta$ in radians, and the classmate used degrees.  
> (b) $30° = 30 \times \pi/180 = \pi/6$ rad, so arc length $= 6 \cdot \pi/6 = \pi \approx 3.14$.  
> (c) No. The full circumference of this circle is $2\pi \cdot 6 \approx 37.7$, so a 30° piece cannot be 180 long. Comparing against the circumference is a quick way to catch a unit mistake.

> [!question] Exit Check 4 — Transfer with the identity  
> A point on the unit circle in the upper right quarter of the plane (both coordinates positive) has $y$-coordinate $\dfrac{5}{13}$. (a) Find its $x$-coordinate. (b) Is this angle larger or smaller than $\pi/6$? Use the table to decide.

> [!check]- Answer & Why  
> (a) $x = \cos\theta$ and $\sin\theta = \tfrac{5}{13}$. So $\cos^2\theta = 1 - \tfrac{25}{169} = \tfrac{144}{169}$, and with $x > 0$ we get $x = \dfrac{12}{13}$.  
> (b) $\sin\dfrac{\pi}{6} = \dfrac12 = 0.5$, and $\dfrac{5}{13} \approx 0.385 < 0.5$. Along the first quarter of the circle the height increases as the angle grows, so a smaller height means a smaller angle: $\theta < \pi/6$.  
> **Why:** the identity gives the missing coordinate, and the picture of height rising from 0 at $\theta = 0$ to 1 at $\theta = \pi/2$ lets us compare angles.

### Retention Anchors

**Core primitives**

- Radian measure of an angle is the arc length walked on the unit circle, so $2\pi$ rad $= 360°$ and $\text{rad} = \text{deg}\times\pi/180$.
- For a circle of radius $r$ and angle $\theta$ in radians: arc length $= r\theta$ and sector area $= r^2\theta/2$.
- $\cos\theta$ and $\sin\theta$ are the $x$- and $y$-coordinates of the point reached after walking arc length $\theta$ from $(1, 0)$ counterclockwise.
- $\sin^2\theta + \cos^2\theta = 1$ for every $\theta$.
- Exact values come from two triangles (the 45–45–90 and the half-equilateral 30–60–90): $\left(\tfrac{\sqrt3}{2}, \tfrac12\right)$ at $\pi/6$, $\left(\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}\right)$ at $\pi/4$, $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ at $\pi/3$.

**Causal edges**

- Angle defined as arc length leads to the clean formulas $r\theta$ and $r^2\theta/2$, because the $2\pi$ and $\pi$ cancel.
- Point on a radius-1 circle leads to the legs and hypotenuse of a right triangle, which leads to the identity via the Pythagorean theorem.
- The identity fixes the size of one coordinate, and the quadrant fixes its sign.

**Boundary conditions**

- $r\theta$ and $r^2\theta/2$ hold **only in radians**. A degree value must be converted first.
- $\sin(a+b) \ne \sin a + \sin b$ in general, because sine is a curved function, not a straight-line rule. Counterexample: $a=b=\pi/6$.
- $\sin^2\theta$ means $(\sin\theta)^2$.
- Software defaults to radians, so convert degree inputs before calling a sine or cosine function.

**Looking ahead (preview, not used in this unit).** In later units, a point moving around a circle has both coordinates depending on one input $\theta$: $(x, y) = (r\cos\theta,\ r\sin\theta)$. That is a function with one input and two outputs, which is exactly the situation the multivariable chain rule and the Jacobian handle. It is why rotation in Physics 02 and the sine/cosine position encodings in Machine Learning both rely on this unit. The rate-of-change formulas for sine and cosine will also hold only in radians, which is why we fixed the unit now.
