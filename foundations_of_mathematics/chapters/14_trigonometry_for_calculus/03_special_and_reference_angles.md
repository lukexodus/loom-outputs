## Special and Reference Angles

### Advance Organizer

**Where you are.** This is Chapter 14, Unit 68: Trigonometry for Calculus. You already know two facts that this unit builds on:

- **Radians and the unit circle (ch14.it02).** The point you reach by turning an angle $\theta$ from the positive $x$-axis on the circle of radius 1 is $(\cos\theta, \sin\theta)$.
- **Simplifying radicals (ch06.it04).** A radical in a denominator is rationalized by multiplying by 1 in a useful form. For example, $\frac{1}{\sqrt2}=\frac{1}{\sqrt2}\cdot\frac{\sqrt2}{\sqrt2}=\frac{\sqrt2}{2}$.

**The problem this unit solves.** A calculator reports $\sin(\pi/4)\approx 0.7071$. That decimal is rounded, so it is not exact. Calculus answers need the exact value, $\frac{\sqrt2}{2}$, and you will often need it with no calculator. This unit gives you a way to **rebuild** exact values instead of memorizing a table:

| New tool | What it gives you |
| --- | --- |
| **Two special right triangles** (45-45-90 and 30-60-90) | The *size* of sine and cosine for $\frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}$ |
| **Reference angle** | Shrinks any angle down to one of those three angles |
| **Quadrant signs** | The *sign* (+ or −) the answer must carry |

**Conventions used throughout.** Angles are in radians. Degrees appear in parentheses only to help you picture the angle. "Exact value" means a value written with integers, fractions, and radicals, with no rounded decimals. The quadrants are numbered I, II, III, IV, going counterclockwise and starting at the upper right.

---

> [!question] Entry Prediction  
> You know that the angle $\frac{\pi}{6}$ (30°) lands at the point $\left(\frac{\sqrt3}{2}, \frac12\right)$. The angle $\frac{5\pi}{6}$ (150°) is $\frac{\pi}{6}$ short of a half-turn, so it lands in Quadrant II.  
> **Predict** $\sin\frac{5\pi}{6}$ and $\cos\frac{5\pi}{6}$. Describe how the two points are related geometrically.

> [!check]- Answer & Why  
> $\sin\frac{5\pi}{6}=\frac12$ and $\cos\frac{5\pi}{6}=-\frac{\sqrt3}{2}$.  
> **Why:** Turning $\frac{\pi}{6}$ up from the *negative* $x$-axis is the mirror image of turning $\frac{\pi}{6}$ up from the *positive* $x$-axis. The mirror is the $y$-axis. Reflecting across the $y$-axis keeps the height ($y$) and flips the sign of the horizontal position ($x$). The two points form congruent triangles. Only the direction they face differs. That single idea, *same triangle with a different sign*, is the whole unit.

---

### Concrete-to-Abstract Model

#### Step 1 (concrete): Triangle A is half a square

Take a square with side 1 and cut it along a diagonal. You get a right triangle with these properties:

- Both legs have length 1. The legs are the two sides that meet at the right angle.
- The two acute angles are equal because the shape is symmetric. ("Acute" means smaller than a right angle.) Since the angles sum to $\pi$ and the right angle is $\frac{\pi}{2}$, each acute angle is $\frac{\pi}{4}$ (45°).
- The hypotenuse, by the Pythagorean theorem (ch10.it01), is $\sqrt{1^2+1^2}=\sqrt2$.

The unit circle needs a hypotenuse of exactly 1, because the hypotenuse is the radius. So scale every side by $\frac{1}{\sqrt2}$. Similar triangles keep their angles when scaled.

$$
\text{legs: } \frac{1}{\sqrt2}=\frac{\sqrt2}{2} \quad(\text{rationalized}), \qquad \text{hypotenuse: } 1
$$

#### Step 2 (concrete): Triangle B is half an equilateral triangle

Take an equilateral triangle with side 2. All three angles are equal, so each is $\frac{\pi}{3}$ (60°). Drop a vertical line from the top corner straight down to the base. By symmetry, this line does two things:

- It cuts the base into two pieces of length 1.
- It halves the top angle into two angles of $\frac{\pi}{6}$ (30°).

Keep one half. It has hypotenuse 2, short leg 1, and angles $\frac{\pi}{6}, \frac{\pi}{3}, \frac{\pi}{2}$. The long leg, by the Pythagorean theorem, is $\sqrt{2^2-1^2}=\sqrt3$. Scale every side by $\frac12$:

$$
\text{short leg } \tfrac12,\quad \text{long leg } \tfrac{\sqrt3}{2},\quad \text{hypotenuse } 1
$$

**Self-check.** The short leg sits opposite the smallest angle, $\frac{\pi}{6}$. A smaller angle always faces a shorter side. The Pythagorean theorem also confirms the sides: $\left(\frac12\right)^2+\left(\frac{\sqrt3}{2}\right)^2=\frac14+\frac34=1$. ✓

#### Step 3 (representational): both triangles with hypotenuse 1

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 255" width="500" height="255" role="img" aria-labelledby="sprt"><title id="sprt">The two special right triangles scaled to hypotenuse 1 (svg_diagram)</title><g fill="none" stroke="currentColor" stroke-width="2"><polygon points="40,200 180,200 40,60" /><polyline points="40,186 54,186 54,200" /><polygon points="260,200 433,200 260,100" /><polyline points="260,186 274,186 274,200" /></g><g font-family="sans-serif" font-size="14" fill="currentColor"><text x="95" y="220">√2/2</text><text x="2" y="135">√2/2</text><text x="118" y="122">1</text><text x="140" y="194">π/4</text><text x="46" y="92">π/4</text><text x="330" y="220">√3/2</text><text x="226" y="155">1/2</text><text x="350" y="140">1</text><text x="390" y="194">π/6</text><text x="266" y="130">π/3</text></g><g font-family="sans-serif" font-size="12" fill="currentColor"><text x="30" y="245">A: half a square (45-45-90)</text><text x="250" y="245">B: half an equilateral (30-60-90)</text></g></svg>

Read the values straight off the triangles. In each row, sine is the side opposite the angle, cosine is the side adjacent to it, and tangent is opposite divided by adjacent.

| Angle | sin (opposite) | cos (adjacent) | tan (opp/adj) |
| --- | --- | --- | --- |
| $\frac{\pi}{6}$ | $\frac12$ | $\frac{\sqrt3}{2}$ | $\frac{1/2}{\sqrt3/2}=\frac{1}{\sqrt3}=\frac{\sqrt3}{3}$ |
| $\frac{\pi}{4}$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt2}{2}$ | $1$ |
| $\frac{\pi}{3}$ | $\frac{\sqrt3}{2}$ | $\frac12$ | $\sqrt3$ |

Notice that the $\frac{\pi}{6}$ and $\frac{\pi}{3}$ rows swap sine and cosine. They are the *same triangle* seen from its two different acute corners. What is opposite one corner is adjacent to the other.

---

#### Step 4 (abstract): the invariant

Place either triangle inside the unit circle. Put its hypotenuse along the radius and lay one leg flat on the $x$-axis. Then:

- the horizontal leg $= |x| = |\cos\theta|$
- the vertical leg $= |y| = |\sin\theta|$

**Invariant:** *The triangle fixes the size. The quadrant fixes the sign.* This holds wherever the angle points, because the triangle formed between the point and the $x$-axis is always congruent to one of the two special triangles.

**Reference angle.** The *terminal side* is the ray where the turning stops. The **reference angle** $\theta'$ is the acute angle between the terminal side and the nearest part of the $x$-axis. It is always measured to the $x$-axis, never to the $y$-axis, and it is always positive. For $0\le\theta<2\pi$:

| Quadrant | Where $\theta$ lies | Reference angle $\theta'$ | Sign of $x$ (cos) | Sign of $y$ (sin) | Sign of tan $=\frac{y}{x}$ |
| --- | --- | --- | --- | --- | --- |
| I | $0<\theta<\frac{\pi}{2}$ | $\theta$ | + | + | + |
| II | $\frac{\pi}{2}<\theta<\pi$ | $\pi-\theta$ | − | + | − |
| III | $\pi<\theta<\frac{3\pi}{2}$ | $\theta-\pi$ | − | − | + |
| IV | $\frac{3\pi}{2}<\theta<2\pi$ | $2\pi-\theta$ | + | − | − |

You do not need to memorize the sign columns. Ask "left or right?" to get the sign of $x$, and "up or down?" to get the sign of $y$. Tangent is positive exactly when $x$ and $y$ share a sign, which happens in Quadrants I and III. (Tangent is a quotient, and the established sign rules for division apply.)

---

#### Step 5: the full reconstruction procedure

```mermaid
flowchart TD
  A["Angle θ (any size or sign)"] --> B["Add or subtract full turns 2π until 0 ≤ θ < 2π (same terminal side)"]
  B --> C{"Terminal side on an axis?"}
  C -- yes --> D["Read the point directly: (1,0), (0,1), (−1,0), (0,−1)"]
  C -- no --> E["Identify the quadrant"]
  E --> F["Reference angle θ′ = acute angle to the x-axis"]
  E --> G["Signs: x > 0 in I and IV; y > 0 in I and II"]
  F --> H["Special triangle gives the size: 1/2, √2/2, or √3/2"]
  H --> I["Attach the sign → exact value"]
  G --> I
```

**Axis angles** have no triangle to draw, because the triangle collapses to a line. Read them directly from the points. For example, $\frac{\pi}{2}$ gives $(0,1)$, so $\sin\frac{\pi}{2}=1$ and $\cos\frac{\pi}{2}=0$. At this angle $\tan\frac{\pi}{2}=\frac{1}{0}$, which is **undefined**, because division by zero is undefined.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: $\cos\frac{4\pi}{3}$

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $\pi=\frac{3\pi}{3}<\frac{4\pi}{3}<\frac{4.5\pi}{3}=\frac{3\pi}{2}$ | Write both quadrant boundaries over the common denominator 3 to compare. The angle lies in **Quadrant III**. |
| 2 | $\theta'=\frac{4\pi}{3}-\pi=\frac{\pi}{3}$ | In Quadrant III, the terminal side is past the negative $x$-axis by $\theta-\pi$. |
| 3 | $\lvert\cos\frac{\pi}{3}\rvert=\frac12$ | In Triangle B, the side *adjacent* to $\frac{\pi}{3}$ is the short leg. |
| 4 | $x<0$ in Quadrant III | The point is left of the center. |
| 5 | $\cos\frac{4\pi}{3}=-\frac12$ | Combine the size from step 3 with the sign from step 4. |

**Reasonableness check.** $\frac{4\pi}{3}$ is $\frac{\pi}{3}$ past a half-turn, so the point is below and to the left of the center: $\left(-\frac12,-\frac{\sqrt3}{2}\right)$. A cosine of $-\frac12$ fits that picture.

#### Worked Example 2: $\sin\left(-\frac{3\pi}{4}\right)$

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $-\frac{3\pi}{4}+2\pi=\frac{5\pi}{4}$ | Adding one full turn keeps the same terminal side and gives an angle in $[0, 2\pi)$. |
| 2 | $\pi<\frac{5\pi}{4}<\frac{3\pi}{2}$, so **Quadrant III**; $\theta'=\frac{5\pi}{4}-\pi=\frac{\pi}{4}$ | Use the Quadrant III reference-angle rule. |
| 3 | $\lvert\sin\frac{\pi}{4}\rvert=\frac{\sqrt2}{2}$ | Triangle A: both legs equal $\frac{\sqrt2}{2}$. |
| 4 | $y<0$ in Quadrant III | The point is below the center. |
| 5 | $\sin\left(-\frac{3\pi}{4}\right)=-\frac{\sqrt2}{2}$ | Combine size and sign. |

**Cross-check.** Turning clockwise by $\frac{3\pi}{4}$ (135°) passes the negative $y$-axis and stops $\frac{\pi}{4}$ below the negative $x$-axis. That is Quadrant III again, which agrees with step 2.

---

> [!question] Faded Step 1: $\tan\frac{5\pi}{6}$  
> The quadrant is given: $\frac{\pi}{2}<\frac{5\pi}{6}<\pi$, so the angle is in **Quadrant II**. Fill in the rest:  
> (a) the reference angle, (b) the size of the tangent, (c) the sign, (d) the exact value.

> [!check]- Answer & Why  
> (a) $\theta'=\pi-\frac{5\pi}{6}=\frac{\pi}{6}$. In Quadrant II, the terminal side falls short of the negative $x$-axis by $\pi-\theta$.  
> (b) In Triangle B, tangent is opposite over adjacent: $\frac{1/2}{\sqrt3/2}=\frac{1}{\sqrt3}=\frac{\sqrt3}{3}$. Rationalize by multiplying by $\frac{\sqrt3}{\sqrt3}$.  
> (c) In Quadrant II, $x<0$ and $y>0$. A positive divided by a negative is negative.  
> (d) $\tan\frac{5\pi}{6}=-\frac{\sqrt3}{3}$.  
> **Why this works:** The Entry Prediction's mirror image has the same legs, so it has the same tangent size. Only the horizontal direction flipped.

> [!question] Faded Step 2 (no scaffolding): $\cos\frac{11\pi}{4}$

> [!check]- Answer & Why  
> $\frac{11\pi}{4}-2\pi=\frac{3\pi}{4}$. This is the same terminal side, now in $[0,2\pi)$.  
> $\frac{\pi}{2}<\frac{3\pi}{4}<\pi$, so the angle is in Quadrant II, and $\theta'=\pi-\frac{3\pi}{4}=\frac{\pi}{4}$.  
> The size is $\frac{\sqrt2}{2}$ from Triangle A. The sign is negative, because the point is left of center.  
> So $\cos\frac{11\pi}{4}=-\frac{\sqrt2}{2}$.  
> **Why:** No angle is "too big." Removing full turns never moves the point, so it never changes the value.

---

#### Misconception Repair: "$\sin\left(\frac{\pi}{6}+\frac{\pi}{3}\right)=\sin\frac{\pi}{6}+\sin\frac{\pi}{3}$"

**Test it.** Compute the angle first, then take the sine.

$$
\text{Left side: } \sin\left(\tfrac{\pi}{6}+\tfrac{\pi}{3}\right)=\sin\tfrac{\pi}{2}=1 \qquad \text{(the point } (0,1)\text{)}
$$

$$
\text{Right side: } \tfrac12+\tfrac{\sqrt3}{2}=\tfrac{1+\sqrt3}{2}\approx 1.366
$$

The two sides are not equal. Worse, the right side is **impossible** as a sine. A sine is the $y$-coordinate of a point on a circle of radius 1, so it can never exceed 1.

**Why the intuition fails.** "sin" is the name of a function, not a number multiplied by the angle. The expression $\sin\frac{\pi}{6}$ means "the height of the point reached by turning $\frac{\pi}{6}$." It does not mean $\sin\times\frac{\pi}{6}$. Distribution, $a(b+c)=ab+ac$, is a property of *multiplication*. Most functions do not distribute over addition. You have already seen this pattern:

- $(a+b)^2\neq a^2+b^2$ (square of a binomial)
- $\sqrt{9+16}=\sqrt{25}=5\neq 3+4=7$ (simplifying radicals, ch06.it04)

**Geometric reason.** Adding angles *rotates* the terminal side. The second turn of $\frac{\pi}{3}$ starts from a tilted position, so its rise is not stacked straight on top of the first rise. Heights do not add when the direction keeps changing.

**Safe rule for now:** Combine the angles *first*. Then find the reference angle and use a triangle.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> Without using any table, explain why $\sin\frac{\pi}{3}=\cos\frac{\pi}{6}$. Then explain why the legs of the 45-45-90 triangle must both be $\frac{\sqrt2}{2}$ once the hypotenuse is 1.

> [!check]- Answer & Why  
> **First part.** $\frac{\pi}{3}$ and $\frac{\pi}{6}$ are the two acute corners of the *same* 30-60-90 triangle. The long leg, $\frac{\sqrt3}{2}$, is opposite the $\frac{\pi}{3}$ corner, which makes it $\sin\frac{\pi}{3}$. The same leg is adjacent to the $\frac{\pi}{6}$ corner, which makes it $\cos\frac{\pi}{6}$. One side, viewed from two corners, gives two names.  
> **Second part.** The two acute angles are equal, so the legs are equal. Call each leg $s$. The Pythagorean theorem gives $s^2+s^2=1$, so $2s^2=1$ and $s^2=\frac12$. A length is positive, so $s=\frac{1}{\sqrt2}=\frac{\sqrt2}{2}$.  
> Each step follows from geometry you already proved. That is why you can rebuild the values instead of recalling them.

> [!question] Exit 2: Novel application  
> Point $P$ sits on the unit circle at angle $\frac{7\pi}{6}$.  
> (a) Give the exact coordinates of $P$.  
> (b) Use the distance formula to find the exact distance from $P$ to $(1,0)$.  
> (c) Check that your answer is reasonable.

> [!check]- Answer & Why  
> (a) $\pi<\frac{7\pi}{6}<\frac{3\pi}{2}$, so the angle is in Quadrant III, with $\theta'=\frac{\pi}{6}$. Triangle B gives the sizes $|x|=\frac{\sqrt3}{2}$ and $|y|=\frac12$. Both coordinates are negative in Quadrant III, so $P=\left(-\frac{\sqrt3}{2},-\frac12\right)$.  
> (b) Apply the distance formula from $(1,0)$ to $P$:
>
> $$
> d=\sqrt{\left(1+\tfrac{\sqrt3}{2}\right)^2+\left(\tfrac12\right)^2}=\sqrt{1+\sqrt3+\tfrac34+\tfrac14}=\sqrt{2+\sqrt3}
> $$
>
> The first square expands by the square-of-a-binomial pattern: $1+2\cdot\frac{\sqrt3}{2}+\frac34$. The constants then combine: $1+\frac34+\frac14=2$.  
> (c) $\sqrt{2+\sqrt3}\approx\sqrt{3.73}\approx1.93$. No two points on a circle of radius 1 can be farther apart than the diameter, 2. $P$ is only $\frac{\pi}{6}$ past the point $(-1,0)$, which is directly opposite $(1,0)$, so the distance should be just under 2. ✓

> [!question] Exit 3: Scaling transfer  
> A 6 m ladder leans against a wall and makes an angle of $\frac{\pi}{3}$ with the ground. How high up the wall does the ladder reach? Give an exact answer.

> [!check]- Answer & Why  
> The ladder, the wall, and the ground form a 30-60-90 triangle with hypotenuse 6 m. That is Triangle B scaled by 6. The wall height is opposite the $\frac{\pi}{3}$ angle, so it is the long leg:
>
> $$
> 6\cdot\tfrac{\sqrt3}{2}=3\sqrt3\ \text{m}\approx5.2\ \text{m}
> $$
>
> **Why scaling is legitimate:** Similar triangles have equal ratios of corresponding sides. So every side of this triangle is 6 times the matching side of the hypotenuse-1 version.  
> **Reasonableness check:** $5.2<6$, and a steep ladder should reach most of its own length up the wall. ✓

---

### Retention Anchors

**Core primitives**

- **Triangle A, half a square:** legs $\frac{\sqrt2}{2}$, hypotenuse 1, angles $\frac{\pi}{4},\frac{\pi}{4}$.
- **Triangle B, half an equilateral triangle:** short leg $\frac12$ opposite $\frac{\pi}{6}$, long leg $\frac{\sqrt3}{2}$ opposite $\frac{\pi}{3}$, hypotenuse 1.
- **Reference angle:** the acute angle from the terminal side to the *$x$-axis*.
- **Quadrant signs:** left means $x<0$ and down means $y<0$. Tangent is positive in Quadrants I and III.

**Causal edges**

- The Pythagorean theorem and symmetry produce the side lengths. Scaling to hypotenuse 1 turns those lengths into sine and cosine.
- Reflecting across an axis gives a congruent triangle. That is why the size depends only on the reference angle.
- Position (quadrant) determines sign. Sign and size together give the exact value.
- $\frac{1}{\sqrt2}\to\frac{\sqrt2}{2}$ and $\frac{1}{\sqrt3}\to\frac{\sqrt3}{3}$ by rationalizing (ch06.it04).

**Boundary conditions**

- **Axis angles** ($0,\frac{\pi}{2},\pi,\frac{3\pi}{2}$) have no triangle. Read the point directly. Tangent is undefined where $x=0$.
- Reduce any angle into $[0,2\pi)$ by full turns *before* choosing a quadrant.
- **sin does not distribute:** $\sin(A+B)\neq\sin A+\sin B$. Combine the angles first.
- The triangles give exact values only for angles whose reference angle is $\frac{\pi}{6}$, $\frac{\pi}{4}$, or $\frac{\pi}{3}$. Other angles need other tools.

**Next:** ch14.it04, Graphs of Trigonometric Functions. The exact points you can now produce become the plotted points of the sine and cosine curves.
