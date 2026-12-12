## Angles, Cosine, and Sine

### Advance Organizer

**Where this fits.** In the last unit you used the Pythagorean theorem to find the distance between two points. In this unit you will use that distance idea on one special circle to turn "how far have I turned?" into two ordinary signed numbers. Later chapters need this whenever something is described by a direction and a length.

**The problem it solves.** On a graph, a point is located by two numbers, an ordered pair. Often the natural description is instead "go this far, turned by this much." We need a reliable bridge between the two descriptions.

**New terms, in plain words:**

- **Angle:** the amount of turning between two straight lines that meet at a point. We measure it in **degrees**, written $^\circ$. One full turn is $360^\circ$, a half turn is $180^\circ$, and a quarter turn is $90^\circ$.
- **Unit circle:** the circle of radius 1 centered at the origin. The **radius** is the distance from the center to any point on the circle.
- **$\theta$ (theta):** a Greek letter we use as a name for an angle, just as $x$ is a placeholder for a number.

> [!question] Entry Prediction  
> A point starts at $(1, 0)$ on the unit circle and slides **counterclockwise** (the direction opposite to clock hands, so it first moves upward). Without calculating, predict its coordinates after a quarter turn ($90^\circ$) and after a half turn ($180^\circ$).
>
> > [!check]- Answer & Why  
> > After $90^\circ$ the point is at the very top, $(0, 1)$. After $180^\circ$ it is at the far left, $(-1, 0)$. The circle has radius 1, so the point is always exactly 1 unit from the origin. A quarter turn puts it straight up, 1 unit above the origin. A half turn puts it straight left, 1 unit to the left, so its across number is **negative**. Keep that negative number in mind, because it is the key to this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a clock hand exactly 1 unit long, pinned at the origin. At the start it points right, along the positive across axis (the horizontal axis). Now turn it counterclockwise by some angle $\theta$. The tip of the hand lands somewhere on the unit circle.

Every tip position is an ordered pair, so it has an **across** number and an **up** number. We give those two numbers names:

- $\cos\theta$ ("cosine of theta") is the **across** coordinate of the tip.
- $\sin\theta$ ("sine of theta") is the **up** coordinate of the tip.

So the tip is at $(\cos\theta,\ \sin\theta)$. That is the whole definition. Nothing else is hidden inside the words "cosine" and "sine."

#### Step 2: Representational picture

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 320" role="img" aria-labelledby="t1" style="max-width:360px;width:100%;height:auto;font-family:sans-serif">  
 <title id="t1">(svg_diagram) Unit circle with the tip at 30 degrees, showing cos as the across coordinate, sin as the up coordinate, and the sign of each in the four quadrants</title>  
 <line x1="20" y1="160" x2="300" y2="160" stroke="currentColor" stroke-width="1.5" />  
 <line x1="160" y1="300" x2="160" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <circle cx="160" cy="160" r="100" fill="none" stroke="currentColor" stroke-width="2" />  
 <line x1="160" y1="160" x2="246.6" y2="110" stroke="currentColor" stroke-width="2" />  
 <line x1="160" y1="160" x2="246.6" y2="160" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
 <line x1="246.6" y1="160" x2="246.6" y2="110" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
 <circle cx="246.6" cy="110" r="4" fill="currentColor" />  
 <path d="M200 160 A40 40 0 0 0 194.6 140" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="206" y="153" font-size="13" fill="currentColor">θ</text>  
 <text x="252" y="104" font-size="13" fill="currentColor">tip = (cos θ, sin θ)</text>  
 <text x="188" y="177" font-size="12" fill="currentColor">cos θ (across)</text>  
 <text x="252" y="140" font-size="12" fill="currentColor">sin θ</text>  
 <text x="252" y="153" font-size="12" fill="currentColor">(up)</text>  
 <text x="196" y="60" font-size="13" fill="currentColor">(+, +)</text>  
 <text x="62" y="60" font-size="13" fill="currentColor">(−, +)</text>  
 <text x="62" y="265" font-size="13" fill="currentColor">(−, −)</text>  
 <text x="196" y="265" font-size="13" fill="currentColor">(+, −)</text>  
 <text x="262" y="176" font-size="11" fill="currentColor">1</text>  
 <text x="166" y="50" font-size="11" fill="currentColor">1</text>  
</svg>

Read the picture like this. The dashed across segment and the dashed up segment are the two numbers that locate the tip. The pair in each corner shows the signs (across, up) that a tip has when it lands in that quarter of the graph.

#### Step 3: Abstract rule

> **Rule.** For any angle $\theta$ measured counterclockwise from the positive across axis, the point on the unit circle at that angle is $(\cos\theta,\ \sin\theta)$.
>
> - $\cos\theta$ is positive when the tip is right of the up axis and negative when it is left.
> - $\sin\theta$ is positive when the tip is above the across axis and negative when it is below.

---

### First-Principles Mechanism & Misconceptions

#### Why the numbers are tied together

The tip is always exactly 1 unit from the origin. By the distance rule from the Pythagorean theorem, the distance from the origin to $(x, y)$ is $\sqrt{x^2 + y^2}$. Setting that equal to 1 and squaring both sides gives, for the tip,

$$
(\cos\theta)^2 + (\sin\theta)^2 = 1.
$$

This is the Pythagorean theorem applied to the right triangle formed by the two dashed segments and the hand. The hand is the longest side and has length 1. This fact is the engine of the unit: if you know one of the two numbers, the other is forced up to a sign.

#### Where the key values come from

**$0^\circ$, $90^\circ$, $180^\circ$, $270^\circ$, $360^\circ$.** These are the tip on an axis, so they are read directly off the picture. For example, $270^\circ$ is straight down, $(0, -1)$. A full turn of $360^\circ$ returns to $(1, 0)$.

**$45^\circ$.** The hand sits exactly halfway between the across and up axes, so across equals up. Call that shared number $a$. Then $a^2 + a^2 = 1$, so $2a^2 = 1$ and $a^2 = \tfrac12$. Taking the positive square root, $a = \tfrac{1}{\sqrt2} = \tfrac{\sqrt2}{2} \approx 0.707$.

**$30^\circ$ and $60^\circ$.** Draw the tip at $30^\circ$ and its mirror image across the across axis, at $-30^\circ$. The two hands make a $60^\circ$ angle at the origin and both have length 1. In a triangle the three angles add to $180^\circ$, and two equal sides force two equal angles, so the other two angles are each $\tfrac{180^\circ - 60^\circ}{2} = 60^\circ$. All three angles are $60^\circ$, so all three sides are 1. The short side joining the two tips has length 1, and it is cut in half by the across axis. So the up number at $30^\circ$ is $\tfrac12$. Then $\cos^2 30^\circ = 1 - \tfrac14 = \tfrac34$, so $\cos 30^\circ = \tfrac{\sqrt3}{2} \approx 0.866$. At $60^\circ$ the roles swap, because the tip is as far from the up axis as $30^\circ$ is from the across axis.

| $\theta$ | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- |
| $0^\circ$ | $1$ | $0$ |
| $30^\circ$ | $\tfrac{\sqrt3}{2}$ | $\tfrac12$ |
| $45^\circ$ | $\tfrac{\sqrt2}{2}$ | $\tfrac{\sqrt2}{2}$ |
| $60^\circ$ | $\tfrac12$ | $\tfrac{\sqrt3}{2}$ |
| $90^\circ$ | $0$ | $1$ |
| $180^\circ$ | $-1$ | $0$ |
| $270^\circ$ | $0$ | $-1$ |
| $360^\circ$ | $1$ | $0$ |

#### Worked Example: the angle $150^\circ$

**Goal:** find $\cos 150^\circ$ and $\sin 150^\circ$.

1. **Locate the tip.** $150^\circ$ is between $90^\circ$ (straight up) and $180^\circ$ (straight left), so the tip is in the upper-left region. Across is negative, up is positive.
2. **Find a known partner.** $150^\circ$ is $30^\circ$ short of a half turn ($180^\circ - 150^\circ = 30^\circ$). Its tip is therefore the mirror image, across the up axis, of the $30^\circ$ tip.
3. **Apply the mirror.** Mirroring across the up axis flips the sign of the across number and leaves the up number alone. The $30^\circ$ tip is $\left(\tfrac{\sqrt3}{2}, \tfrac12\right)$.
4. **Result.** $\cos 150^\circ = -\tfrac{\sqrt3}{2}$ and $\sin 150^\circ = \tfrac12$.
5. **Check.** $\left(-\tfrac{\sqrt3}{2}\right)^2 + \left(\tfrac12\right)^2 = \tfrac34 + \tfrac14 = 1$. ✓

#### Faded Example 1: the angle $120^\circ$

> [!question] Your turn  
> $120^\circ$ is $60^\circ$ short of a half turn. Use the same mirror idea (across the up axis) with the $60^\circ$ tip $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ to find $(\cos 120^\circ,\ \sin 120^\circ)$, and check it with the squares rule.
>
> > [!check]- Answer & Why  
> > The mirror flips only the across sign, so $(\cos 120^\circ, \sin 120^\circ) = \left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$. Check: $\tfrac14 + \tfrac34 = 1$ ✓. The tip is in the upper-left region, so across negative and up positive is exactly what we expect.

#### Faded Example 2: the angle $330^\circ$

> [!question] Your turn  
> $330^\circ$ is $30^\circ$ short of a full turn. In which region is the tip, what are the signs, and what is $(\cos 330^\circ,\ \sin 330^\circ)$?
>
> > [!check]- Answer & Why  
> > Reaching $330^\circ$ means going nearly all the way around, so the tip is in the lower-right region: across positive, up negative. It is the mirror image, across the across axis, of the $30^\circ$ tip. That mirror flips only the up sign. So $(\cos 330^\circ, \sin 330^\circ) = \left(\tfrac{\sqrt3}{2}, -\tfrac12\right)$. Check: $\tfrac34 + \tfrac14 = 1$ ✓.

---

#### Misconception: "Cosine and sine are never negative"

**Predict.** Many learners guess that $\cos\theta$ and $\sin\theta$ can never be negative, because they have seen them as the lengths of triangle sides, and a length cannot be negative. Under that belief, what would $\cos 180^\circ$ be?

> [!question] Commit first  
> Under that belief, would the tip at $180^\circ$ still be at $(-1, 0)$? Decide, then reveal.
>
> > [!check]- Answer & Why  
> > The belief fails. The tip at $180^\circ$ is at $(-1, 0)$, 1 unit **left** of the origin, so its across coordinate, $\cos 180^\circ$, is $-1$. An across coordinate is negative whenever the point is left of the up axis, and that happens for many angles.

**Refute.** The coordinates of a point can be negative, as you learned with axes and ordered pairs. Since $\cos\theta$ and $\sin\theta$ are defined as coordinates, they inherit signs. The earlier "length" idea hides the sign.

**Repair.** The triangle you draw with the two dashed segments does have positive side lengths. Those lengths are $|\cos\theta|$ and $|\sin\theta|$ (absolute values). The sign is added back by asking which side of each axis the tip is on.

**Boundary conditions.**

- $\cos\theta$ and $\sin\theta$ always stay between $-1$ and $1$, because the tip never leaves a circle of radius 1.
- A single sign pair does not identify one angle. Many angles share the same region.

---

### Contrasting Cases

| Case | Point | On the unit circle? | Reads as $(\cos\theta, \sin\theta)$? | Why |
| --- | --- | --- | --- | --- |
| A: $45^\circ$ | $\left(\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}\right)$ | Yes: $\tfrac12 + \tfrac12 = 1$ | Yes | Equal across and up, both positive |
| B: $225^\circ$ | $\left(-\tfrac{\sqrt2}{2}, -\tfrac{\sqrt2}{2}\right)$ | Yes: $\tfrac12 + \tfrac12 = 1$ | Yes | Same magnitudes as A, both signs flipped (tip is in the lower-left region) |
| C: $120^\circ$ | $\left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$ | Yes: $\tfrac14 + \tfrac34 = 1$ | Yes | Across negative, up positive, upper-left region |
| **Non-example** | $(3, 4)$ | **No:** $\sqrt{9+16} = 5$, not 1 | **No** | Its distance from the origin is 5, so it lies on a bigger circle. It is **not** $(\cos\theta, \sin\theta)$ for any $\theta$. |

**What varies and what stays.** The angles and signs vary across A, B, and C. What stays fixed is that the squares add to 1. The non-example breaks that one rule, and nothing else is needed to rule it out.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, what do $\cos\theta$ and $\sin\theta$ each mean on the unit circle, and why must $(\cos\theta)^2 + (\sin\theta)^2 = 1$?
>
> > [!check]- Answer & Why  
> > $\cos\theta$ is the across coordinate and $\sin\theta$ is the up coordinate of the tip of a hand of length 1 turned by $\theta$ counterclockwise from the positive across axis. The squares add to 1 because the distance from the origin to the tip is $\sqrt{(\cos\theta)^2 + (\sin\theta)^2}$ by the Pythagorean theorem, and the tip is always 1 unit from the origin. Squaring both sides gives the result.

> [!question] 2. Discrimination  
> Which of these can be $(\cos\theta, \sin\theta)$ for some angle: $(0.6, 0.8)$, $(0.6, 0.6)$, $(-0.8, 0.6)$, $(1, 1)$? For each one that can, name the region the tip is in.
>
> > [!check]- Answer & Why  
> > Test whether the squares add to 1.
> >
> > - $(0.6, 0.8)$: $0.36 + 0.64 = 1$ ✓. Both positive, so the upper-right region.
> > - $(0.6, 0.6)$: $0.36 + 0.36 = 0.72 \ne 1$ ✗.
> > - $(-0.8, 0.6)$: $0.64 + 0.36 = 1$ ✓. Across negative, up positive, so the upper-left region.
> > - $(1, 1)$: $1 + 1 = 2 \ne 1$ ✗ (the distance from the origin is $\sqrt2$).

> [!question] 3. Novel transfer  
> An angle $\theta$ has $\cos\theta = -\tfrac12$ and its tip is above the across axis. Find $\sin\theta$ and give the angle $\theta$ from the key-values table.
>
> > [!check]- Answer & Why  
> > From the squares rule, $\sin^2\theta = 1 - \tfrac14 = \tfrac34$, so $\sin\theta = \pm\tfrac{\sqrt3}{2}$. "Above the across axis" means up is positive, so $\sin\theta = \tfrac{\sqrt3}{2}$. A tip at $\left(-\tfrac12, \tfrac{\sqrt3}{2}\right)$ is the $120^\circ$ point from the faded example. The sign information picks the single correct square root.

> [!question] 4. Spiral link (points, axes, distance)  
> Consider the point $(-0.6, 0.8)$. (a) Use the distance between two points, with the origin as the second point, to decide whether it lies on the unit circle. (b) If it does, between which two key angles on the table does its angle lie?
>
> > [!check]- Answer & Why  
> > (a) The distance to the origin is $\sqrt{(-0.6)^2 + 0.8^2} = \sqrt{0.36 + 0.64} = \sqrt1 = 1$, so it is on the unit circle. This is the Pythagorean distance from the last unit, restated as "$\cos^2 + \sin^2 = 1$." (b) The across number is negative and the up number is positive, so the tip is in the upper-left region, between $90^\circ$ and $180^\circ$.

---

### Retention Anchors

- **Primitives.** The angle $\theta$ is measured counterclockwise from the positive across axis, with $360^\circ$ for a full turn. The unit circle has radius 1. $(\cos\theta, \sin\theta)$ is the tip of a length-1 hand turned by $\theta$.
- **Causal edges.**
  - Tip on a circle of radius 1 → distance from the origin is 1 → $(\cos\theta)^2 + (\sin\theta)^2 = 1$.
  - Region of the tip → signs of across and up → signs of $\cos\theta$ and $\sin\theta$.
  - Mirror of a known tip across an axis → flip one sign only.
- **Key values to hold.** $\left(\tfrac{\sqrt3}{2}, \tfrac12\right)$ at $30^\circ$, $\left(\tfrac{\sqrt2}{2}, \tfrac{\sqrt2}{2}\right)$ at $45^\circ$, $\left(\tfrac12, \tfrac{\sqrt3}{2}\right)$ at $60^\circ$, and the four axis points.
- **Refuted misconception.** "Cosine and sine are never negative" is false. Triangle side *lengths* are positive, but $\cos\theta$ and $\sin\theta$ are signed coordinates, and the triangle's sides have lengths $|\cos\theta|$ and $|\sin\theta|$.
