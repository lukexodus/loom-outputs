## Radians and the Unit Circle

### Advance Organizer

**Where this fits.** In ch14.it01 you defined sine and cosine as side ratios in a right triangle: $\sin\theta = \frac{\text{opposite}}{\text{hypotenuse}}$, $\cos\theta = \frac{\text{adjacent}}{\text{hypotenuse}}$. That definition has two limits that block calculus:

| Limit of the triangle version | Why it is a problem | What this unit adds |
| --- | --- | --- |
| Angles are measured in **degrees**, a historical choice (360 per turn) unrelated to any length | Calculus mixes angles with lengths and rates, so an arbitrary unit adds extra constants | **Radian measure**: an angle measured by arc length |
| A right triangle only has angles between $0^\circ$ and $90^\circ$ | A function (ch11.it01) should accept every input in its natural domain, but $\sin 120^\circ$ has no triangle | **Unit-circle coordinates**: cosine and sine read as the $x$ and $y$ of a point |
| Angles stop at a full turn and are never negative | Rotations can keep going and can run backward | **Angles of any size and sign** |

**The problem this solves.** By the end of the unit, any real number $\theta$ names one point on a circle, and $\cos\theta$ and $\sin\theta$ are just that point's coordinates.

**Next unit (ch14.it03).** Here most coordinates are either exact axis points or decimal approximations. The next unit shows how to find exact coordinates for certain angles.

> [!question] Entry Prediction  
> A circle has radius 1 and is centered at the origin. You start at the point $(1, 0)$ and walk **counterclockwise along the circle itself** a distance of exactly $\pi \approx 3.14$ units.  
> (a) Roughly how many degrees have you turned: about $3^\circ$, about $90^\circ$, about $180^\circ$, or about $360^\circ$?  
> (b) What are the coordinates of the point where you stop?  
> Commit to an answer before you open the check.

> [!check]- Answer & Why  
> (a) **About $180^\circ$, exactly.** The circumference is $2\pi r = 2\pi(1) = 2\pi$. Walking $\pi$ covers half the circle, which is half a turn, or $180^\circ$.  
> (b) **$(-1, 0)$.** Half a turn from the rightmost point lands on the leftmost point.  
> If you guessed about $3^\circ$, you treated "3.14" as a number of degrees. That is the first misconception this unit repairs. The 3.14 counts **lengths of arc**, and each one is a large slice of a turn.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: measuring a turn with string

Take a can and a piece of string cut to the **same length as the can's radius**. Lay the string along the rim, starting anywhere. Then draw lines from the center to both ends of the string. The angle between those lines is called **one radian**. "Radian" comes from "radius."

How many radius-lengths of string fit all the way around? The circumference is $2\pi r$, so

$$
\frac{2\pi r}{r} = 2\pi \approx 6.28 \text{ radius-lengths per full turn.}
$$

The $r$ cancels, so the answer is the same for a can, a dinner plate, or a Ferris wheel. This works because all circles are **similar** figures: corresponding lengths keep equal ratios. One radian is therefore the same angle on every circle.

#### Representational: the turn table

On a circle of radius 1, the arc length and the radian measure are the same number, since dividing by $r = 1$ changes nothing.

| Fraction of a full turn | Arc length on radius-1 circle | Radians | Degrees |
| --- | --- | --- | --- |
| 1 | $2\pi$ | $2\pi$ | $360^\circ$ |
| $\tfrac12$ | $\pi$ | $\pi$ | $180^\circ$ |
| $\tfrac14$ | $\tfrac{\pi}{2}$ | $\tfrac{\pi}{2}$ | $90^\circ$ |
| $\tfrac34$ | $\tfrac{3\pi}{2}$ | $\tfrac{3\pi}{2}$ | $270^\circ$ |
| $\tfrac{1}{2\pi}\approx 0.159$ | $1$ | $1$ | $\approx 57.3^\circ$ |

#### Abstract: the rule

**Radian measure.** For an angle at the center of a circle of radius $r > 0$ that cuts off an arc of length $s$:

$$
\theta = \frac{s}{r} \quad\Longleftrightarrow\quad s = r\theta.
$$

Since $s$ and $r$ are both lengths, their units cancel. A radian measure is therefore a **pure number**.

**Conversion.** The key fact is $\pi \text{ rad} = 180^\circ$. That means $\dfrac{\pi}{180^\circ}$ and $\dfrac{180^\circ}{\pi}$ each equal 1. Converting between units is then just **multiplying by 1**, the same move used for equivalent fractions.

#### Worked Examples (every line has a reason)

**WE1. Convert $135^\circ$ to radians.**

| Line | Reason |
| --- | --- |
| $135^\circ \cdot \dfrac{\pi}{180^\circ}$ | Multiply by 1 written so that degrees cancel |
| $= \dfrac{135\pi}{180}$ | Degrees cancel; multiply the numerators |
| $= \dfrac{3\pi}{4}$ | Reduce by the common factor 45 |

Reasonableness check: $135^\circ$ is $\frac{3}{8}$ of a turn, and $\frac{3}{8}(2\pi) = \frac{3\pi}{4}$. ✓

**WE2. Convert $2$ radians to degrees.**

| Line | Reason |
| --- | --- |
| $2 \cdot \dfrac{180^\circ}{\pi}$ | Multiply by 1 written so that $\pi$ cancels and degrees remain |
| $= \dfrac{360^\circ}{\pi} \approx 114.6^\circ$ | Multiply, then approximate with $\pi \approx 3.1416$ |

Reasonableness check: $2 \times 57.3^\circ \approx 114.6^\circ$. ✓

**WE3. Arc length.** A circle has radius $5$ cm. An angle of $0.8$ rad cuts off an arc of length $s = r\theta = 5(0.8) = 4$ cm.

| Line | Reason |
| --- | --- |
| $s = r\theta$ | Rearranged definition of radian measure |
| $s = 5(0.8) = 4$ cm | Substitute; radians carry no unit, so the answer is in cm |

#### Faded Examples

> [!question] Faded Example 1: Convert $\dfrac{5\pi}{6}$ to degrees  
> Line 1: $\dfrac{5\pi}{6}\cdot \dfrac{?}{?}$ (choose the form of 1 that cancels $\pi$)  
> Line 2: $= \dfrac{5 \cdot 180^\circ}{6}$  
> Line 3: $= \;?$

> [!check]- Answer & Why  
> Line 1 uses $\dfrac{180^\circ}{\pi}$. The $\pi$ must go in the denominator so that it cancels the $\pi$ in the numerator.  
> Line 3: $\dfrac{900^\circ}{6} = 150^\circ$.  
> Check: $\frac{5\pi}{6}$ is $\frac{5}{12}$ of $2\pi$, and $\frac{5}{12}\cdot 360^\circ = 150^\circ$. ✓

> [!question] Faded Example 2: Convert $240^\circ$ to radians  
> You write every line, with a reason beside each one.

> [!check]- Answer & Why  
> $240^\circ \cdot \dfrac{\pi}{180^\circ}$: multiply by 1 so that degrees cancel.  
> $= \dfrac{240\pi}{180}$: multiply the numerators.  
> $= \dfrac{4\pi}{3}$: reduce by the common factor 60.  
> Check: $240^\circ$ is $\frac{2}{3}$ of a turn, and $\frac{2}{3}(2\pi) = \frac{4\pi}{3}$. ✓

#### From triangle to coordinates

Place an acute angle $\theta$ at the center of the **unit circle**, the circle of radius 1 centered at the origin with equation $x^2 + y^2 = 1$. One side of the angle lies along the positive $x$-axis. The other side meets the circle at a point $P = (x, y)$.

Drop a vertical line from $P$ to the $x$-axis. This makes a right triangle whose hypotenuse is the radius, which has length 1. Using the ratios from ch14.it01:

$$
\cos\theta = \frac{\text{adjacent}}{1} = x, \qquad \sin\theta = \frac{\text{opposite}}{1} = y.
$$

So for acute angles, **$P = (\cos\theta, \sin\theta)$**. The coordinates *are* the ratios, because the hypotenuse is 1.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 320" role="img" aria-label="Unit circle with arc theta and point P equals cos theta, sin theta (svg_diagram)">  
<title>Unit circle: angle θ as arc length from (1,0); landing point P = (cos θ, sin θ) (svg_diagram)</title>  
<line x1="20" y1="160" x2="310" y2="160" stroke="#888" stroke-width="1" />  
<line x1="160" y1="20" x2="160" y2="300" stroke="#888" stroke-width="1" />  
<text x="312" y="164" font-size="12" fill="#888">x</text>  
<text x="164" y="22" font-size="12" fill="#888">y</text>  
<circle cx="160" cy="160" r="120" fill="none" stroke="#555" stroke-width="1.5" />  
<path d="M 280 160 A 120 120 0 0 0 224.8 59" fill="none" stroke="`#c0392b`" stroke-width="4" />  
<line x1="160" y1="160" x2="280" y2="160" stroke="`#2c3e50`" stroke-width="2" />  
<line x1="160" y1="160" x2="224.8" y2="59" stroke="`#2c3e50`" stroke-width="2" />  
<line x1="224.8" y1="59" x2="224.8" y2="160" stroke="`#2c3e50`" stroke-width="1.5" stroke-dasharray="4 3" />  
<path d="M 185 160 A 25 25 0 0 0 173.5 139" fill="none" stroke="`#2c3e50`" stroke-width="1.5" />  
<text x="188" y="150" font-size="13">θ</text>  
<text x="176" y="108" font-size="13">1</text>  
<text x="176" y="177" font-size="12">cos θ</text>  
<text x="229" y="118" font-size="12">sin θ</text>  
<circle cx="224.8" cy="59" r="4" fill="`#2c3e50`" />  
<circle cx="280" cy="160" r="4" fill="`#2c3e50`" />  
<text x="232" y="50" font-size="13">P = (cos θ, sin θ)</text>  
<text x="284" y="178" font-size="12">(1, 0)</text>  
<text x="286" y="96" font-size="12" fill="`#c0392b`">arc length = θ</text>  
</svg>

#### The general definition: angles of any size and sign

Now drop the triangle and keep the walk.

**Definition (unit-circle coordinates).** For any real number $\theta$, start at $(1,0)$ and walk along the unit circle a distance of $|\theta|$:

- **counterclockwise** if $\theta > 0$,
- **clockwise** if $\theta < 0$,
- not at all if $\theta = 0$.

Call the landing point $P(\theta)$. Then

$$
\cos\theta = \text{the } x\text{-coordinate of } P(\theta), \qquad \sin\theta = \text{the } y\text{-coordinate of } P(\theta).
$$

A walk longer than $2\pi$ simply goes around more than once. Each full turn of $2\pi$ brings you back to $(1,0)$.

```mermaid
flowchart LR
  A["Angle θ (any real number)"] --> B["Sign of θ sets direction<br/>+ counterclockwise, − clockwise"]
  A --> C["Size |θ| sets distance<br/>arc length walked"]
  B --> D["Walk from (1, 0) along x² + y² = 1"]
  C --> D
  D --> E["Landing point P(θ)"]
  E --> F["cos θ = x-coordinate"]
  E --> G["sin θ = y-coordinate"]
```

**Axis landmarks** (these are exact, since each is a whole number of quarter turns):

| $\theta$ | Walk | $P(\theta)$ | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- | --- | --- |
| $0$ | none | $(1,0)$ | $1$ | $0$ |
| $\frac{\pi}{2}$ | ¼ turn counterclockwise | $(0,1)$ | $0$ | $1$ |
| $\pi$ | ½ turn counterclockwise | $(-1,0)$ | $-1$ | $0$ |
| $\frac{3\pi}{2}$ | ¾ turn counterclockwise | $(0,-1)$ | $0$ | $-1$ |
| $-\frac{\pi}{2}$ | ¼ turn clockwise | $(0,-1)$ | $0$ | $-1$ |

**WE4. Locate $\theta = 7\pi$.**

| Line | Reason |
| --- | --- |
| $7\pi = 6\pi + \pi$ | Split off whole turns; $6\pi$ is 3 full turns of $2\pi$ |
| After $6\pi$: back at $(1,0)$ | Each full turn returns to the start |
| Remaining $\pi$: half turn counterclockwise, to $(-1,0)$ | Positive sign means counterclockwise |
| $\cos 7\pi = -1,\ \sin 7\pi = 0$ | Read off the coordinates |

> [!question] Faded Example 3: Locate $\theta = -\dfrac{3\pi}{2}$  
> Line 1: The sign is negative, so walk ______.  
> Line 2: $\frac{3\pi}{2}$ is ___ of a turn. Pass through $(0,-1)$, then $(-1,0)$, and land at ___.  
> Line 3: $\cos\left(-\frac{3\pi}{2}\right) = \;?$, $\ \sin\left(-\frac{3\pi}{2}\right) = \;?$

> [!check]- Answer & Why  
> Line 1: **clockwise**, because a negative angle runs clockwise.  
> Line 2: $\frac{3\pi}{2}$ is **¾** of a turn, since $\frac{3\pi/2}{2\pi} = \frac34$. Clockwise from $(1,0)$, the first quarter reaches $(0,-1)$, the second reaches $(-1,0)$, and the third lands at **$(0,1)$**.  
> Line 3: $\cos = 0$ and $\sin = 1$. Going ¾ of a turn clockwise lands on the same point as going ¼ of a turn counterclockwise.

### First-Principles Mechanism & Misconceptions

**Why radians, causally.** A radian measure is a ratio of two lengths, $\theta = s/r$, so it is a pure number. That is why the arc-length formula is simply $s = r\theta$. In degrees, the same formula needs an extra conversion factor: $s = \frac{\pi}{180} r d$. Calculus will repeatedly link angles to lengths and rates of change. Measuring angles by length removes that stray constant at the source. As a result, in calculus **an angle written with no unit means radians**.

**Why coordinates, causally.** Each real $\theta$ produces exactly one walk, and each walk ends at exactly one point. So $\theta \mapsto \cos\theta$ and $\theta \mapsto \sin\theta$ each give **one output per input**, which makes them functions (ch11.it01). Their natural domain is **all real numbers**.

**Boundary conditions.**

- $\theta = s/r$ requires $r \neq 0$, the same hidden-division-by-zero check as before. A circle of radius 0 has no arcs to measure.
- $s$ is measured **along the curve**. The straight chord between the two points is shorter than the arc.
- "$\cos\theta = x$" holds only on the circle of **radius 1**. On a circle of radius $r$, the landing point is $(r\cos\theta,\ r\sin\theta)$. Every length scales by $r$ because the circles are similar.
- Calculators have a degree mode and a radian mode. $\sin 2$ means 2 radians unless a degree sign is written.

#### Misconception 1: "π radians is about 3.14 degrees"

> [!question] Predict  
> Without converting, is $\pi$ radians a tiny angle (a sliver) or a large angle (a big fraction of a turn)? Use the string-around-a-can picture.

> [!check]- Answer & Why  
> **Large: half a turn.** Each radian is one radius-length of arc, which is a wide slice of about $57.3^\circ$. Laying about 3.14 of those slices end to end covers half the circle.

**Refute.** $\pi$ rad $= \frac{\pi}{2\pi}$ of a turn $= \frac12$ turn $= 180^\circ$. A 3.14-degree angle would be less than $1\%$ of a turn, while $\pi$ radians is $50\%$ of a turn.

**Repair.** "Radian" is a **unit**, just as "degree" is. The number $\pi \approx 3.14$ counts how many radius-lengths of arc you walked. The conversion is the equality $\pi \text{ rad} = 180^\circ$, not $\pi = 180$. Also note that $1 \text{ rad} \approx 57.3^\circ$, so $1 \text{ rad} > 1^\circ$.

#### Misconception 2: "Sine exists only for acute angles"

> [!question] Predict  
> No right triangle can contain an angle of $\pi$ (a straight line). Is $\sin\pi$ undefined, $0$, or $1$?

> [!check]- Answer & Why  
> **$0$.** The walk of length $\pi$ lands at $(-1,0)$, and the $y$-coordinate there is $0$.

**Refute.** The triangle picture was never the definition for every angle. It was the acute-angle case of a coordinate reading. At $\theta = \frac{3\pi}{2}$, the landing point is $(0,-1)$, so $\sin\frac{3\pi}{2} = -1$. Sine can even be negative, which no ratio of triangle side lengths could ever produce.

**Repair.**

- **Definition:** $\sin\theta$ is the $y$-coordinate of $P(\theta)$, for every real $\theta$.
- **Special case:** for $0 < \theta < \frac{\pi}{2}$, the triangle under $P$ shows that this agrees with opposite/hypotenuse.

### Contrasting Cases

|  | Input | Where it lands | $\cos$ | $\sin$ | What it shows |
| --- | --- | --- | --- | --- | --- |
| **Case A** | $\theta = \frac{\pi}{2}$ | $(0,1)$, top of the circle | $0$ | $1$ | An axis angle; the coordinates are exact |
| **Case B** | the point $(-0.6,\ 0.8)$ | On the circle: $(-0.6)^2 + 0.8^2 = 0.36 + 0.64 = 1$ ✓ | $-0.6$ | $0.8$ | Its angle lies between $\frac{\pi}{2}$ and $\pi$ (wider than a right angle), yet its sine is perfectly well defined |
| **Case C** | $\theta = -\pi$ vs. $\theta = \pi$ | Both land at $(-1,0)$ | $-1$ | $0$ | Different walks can land on the same point; the direction changes the route, not the endpoint |
| **Non-example 1** | the point $(1,1)$ | Off the circle: distance $\sqrt{1^2+1^2} = \sqrt2 \neq 1$ | ✗ | ✗ | Its coordinates are **not** the cosine and sine of its angle, because the "read coordinates" rule holds only at distance 1 |
| **Non-example 2** | "$\sin 2 \approx 0.0349$" | That is the $y$-coordinate for $2^\circ$ | ✗ | ✗ | Wrong unit. Two radians is about $114.6^\circ$, landing upper-left of the circle near $(-0.416,\ 0.909)$, so $\sin 2 \approx 0.909$ |

The common thread: **the angle tells you where to walk, the unit circle tells you where you stop, and only then do you read the coordinates.** Each non-example breaks one link in that chain. Non-example 1 is off the circle, and Non-example 2 used the wrong unit.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Using only the definition $\theta = \frac{s}{r}$ and the circumference formula, explain why one full turn is $2\pi$ radians on **every** circle, not just on the unit circle.

> [!check]- Answer & Why  
> A full turn cuts off the whole circumference, so $s = 2\pi r$. Then $\theta = \frac{2\pi r}{r} = 2\pi$. The radius cancels because $r \neq 0$. Since the answer does not depend on $r$, it is the same on every circle. This is the similarity argument in algebraic form.

> [!question] 2. Discrimination  
> For each statement, say true or false and give the reason.  
> (a) $1 \text{ rad} > 1^\circ$  
> (b) $\sin\pi$ is undefined because no triangle has a $180^\circ$ angle.  
> (c) $\cos\left(-\frac{\pi}{2}\right) = 0$  
> (d) $\frac{\pi}{2}$ and $\frac{5\pi}{2}$ land on the same point.

> [!check]- Answer & Why  
> (a) **True.** $1 \text{ rad} \approx 57.3^\circ$.  
> (b) **False.** Sine is the $y$-coordinate of the landing point $(-1,0)$, so $\sin\pi = 0$. The triangle version is only the acute-angle special case.  
> (c) **True.** A quarter turn clockwise lands at $(0,-1)$, whose $x$-coordinate is $0$.  
> (d) **True.** $\frac{5\pi}{2} = 2\pi + \frac{\pi}{2}$. One full turn returns to $(1,0)$, and the remaining quarter turn lands at $(0,1)$.

> [!question] 3. Novel transfer  
> A Ferris wheel has radius $20$ m, and its hub is at the origin. A rider starts at the rightmost point, $(20, 0)$, and the wheel turns counterclockwise until the rider has traveled $30$ m along the rim.  
> (a) Through what angle, in radians, has the wheel turned?  
> (b) Using $\cos 1.5 \approx 0.071$ and $\sin 1.5 \approx 0.997$, find the rider's position.  
> (c) Check that the answer is reasonable.

> [!check]- Answer & Why  
> (a) $\theta = \frac{s}{r} = \frac{30}{20} = 1.5$ rad. This is the definition of radian measure, and the meters cancel.  
> (b) The radius is 20, not 1, so scale the unit-circle point by 20: $(20\cos 1.5,\ 20\sin 1.5) \approx (1.4,\ 19.9)$ m.  
> (c) $1.5$ is just under $\frac{\pi}{2} \approx 1.571$, a quarter turn. So the rider should be just short of the top point $(0, 20)$, a little to the right. The result $(1.4,\ 19.9)$ matches.

> [!question] 4. Spiral link (ch10.it02 and ch14.it01)  
> (a) Use the circle equation to confirm that $(-0.28,\ 0.96)$ lies on the unit circle.  
> (b) For the angle $\theta$ whose walk lands there, state $\cos\theta$ and $\sin\theta$.  
> (c) Explain why the right-triangle definition from ch14.it01 could not have given you these values directly.  
> (d) Locate $\theta = -\frac{7\pi}{2}$ and state its cosine and sine.

> [!check]- Answer & Why  
> (a) $(-0.28)^2 + 0.96^2 = 0.0784 + 0.9216 = 1$. The point is at distance 1 from the origin by the distance formula, so it is on the unit circle.  
> (b) $\cos\theta = -0.28$ and $\sin\theta = 0.96$. On the unit circle, cosine and sine are the coordinates.  
> (c) The cosine is negative, and its angle is wider than a right angle. A ratio of triangle side lengths is never negative, and a right triangle cannot contain such an angle. Only the coordinate definition reaches it.  
> (d) $-\frac{7\pi}{2} = -2\pi - \frac{3\pi}{2}$. One full clockwise turn returns to $(1,0)$. Three more quarter turns clockwise pass $(0,-1)$ and $(-1,0)$, then land at $(0,1)$. So $\cos = 0$ and $\sin = 1$.

### Retention Anchors

**Lean primitives**

- $\theta = \dfrac{s}{r}$ and $s = r\theta$: radians are arc length per radius, a pure number.
- $\pi \text{ rad} = 180^\circ$, a full turn is $2\pi$, and $1 \text{ rad} \approx 57.3^\circ$.
- $P(\theta)$: walk $|\theta|$ along the unit circle from $(1,0)$, counterclockwise if $\theta > 0$ and clockwise if $\theta < 0$.
- $\cos\theta = x$ of $P(\theta)$ and $\sin\theta = y$ of $P(\theta)$, for every real $\theta$.
- Axis landmarks: $0 \to (1,0)$, $\frac{\pi}{2} \to (0,1)$, $\pi \to (-1,0)$, $\frac{3\pi}{2} \to (0,-1)$.

**Causal edges**

- All circles are similar, so radius-lengths per turn is a constant ($2\pi$), so one radian is the same angle on every circle.
- The hypotenuse equals the radius, which is 1, so the triangle ratios equal the coordinates, so the coordinate definition extends the triangle definition.
- One input gives one walk, which gives one landing point. So sine and cosine are functions with domain all real numbers.
- Whole turns return to $(1,0)$, so you can strip off multiples of $2\pi$ before locating an angle.
- Radius $r$ instead of 1 scales the landing point to $(r\cos\theta,\ r\sin\theta)$.

**Refuted misconceptions**

- ✗ "$\pi$ rad $\approx 3.14^\circ$" → ✓ $\pi$ rad $= 180^\circ$. Here 3.14 counts radius-lengths of arc, not degrees.
- ✗ "Sine exists only for acute angles" → ✓ Sine is a $y$-coordinate, defined for every real angle and sometimes zero or negative (for example $\sin\pi = 0$ and $\sin\frac{3\pi}{2} = -1$).
