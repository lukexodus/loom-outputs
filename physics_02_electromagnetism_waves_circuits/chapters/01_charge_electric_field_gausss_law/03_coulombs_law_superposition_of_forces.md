## Coulomb's Law & Superposition of Forces

### Advance Organizer

**Goal.** Given a few small charged objects at known positions, compute the total electric force on any one of them as a magnitude and a direction.

**What you already own.**

- **Charge:** two signs, conserved, counted in units of $e$.
- **Vectors:** arrows you can resolve into components and add.
- **Force:** Newton's second law, $\vec F = m\vec a$, tells you what a force does to a mass.
- **Units and scaling:** prefixes like $\mu$ (micro, $10^{-6}$) and $n$ (nano, $10^{-9}$), and what "inverse-square" means.

**New in this unit (three ideas).**

1. The force between two tiny charged objects follows an inverse-square rule.
2. That rule needs a constant, written $k$ or $\varepsilon_0$.
3. With several charges, you add the individual pushes and pulls as vectors.

**When to use this procedure.** Use it when the problem says "point charges," "small charged spheres," or "charges at the corners of a triangle," and nothing is moving.

> [!question] Entry Prediction  
> Two tiny beads carry $+3.0\ \mu\text{C}$ and $+2.0\ \mu\text{C}$ and sit $0.30$ m apart. (a) Which bead is pushed harder, the $3.0$ one or the $2.0$ one? (b) If you slide them to $0.60$ m apart, does the push become half as strong, or something else? Commit to both answers before opening the key.

> [!check]- Answer & Why  
> (a) Neither. Both beads feel exactly the same size of push, pointing in opposite directions. The pair of forces obeys Newton's third law, so the larger charge cannot push harder on the smaller one.  
> (b) Not half. Doubling the separation cuts the force to one quarter, because the force goes as $1/r^2$.  
> The naive steps "bigger charge wins" and "twice as far, half as strong" both fail. The worked example below puts numbers on each.

---

### Conceptual Why + Worked Example

#### The rule, built from four observations

A **point charge** is a charged object so small, compared with the distances in the problem, that its size doesn't matter. The unit of charge is the **coulomb** (C). It is enormous: one electron carries only $1.602\times10^{-19}$ C. Realistic lab charges are therefore $\mu$C or nC.

Experiments, starting with Coulomb's torsion balance in the 1780s, show four things about two point charges $q_1$ and $q_2$:

1. **Direction.** The force on each acts along the straight line joining them. Like signs push apart. Opposite signs pull together.
2. **Linear in each charge.** Doubling $q_1$ doubles the force. Doubling $q_2$ also doubles it. The force is proportional to the product $q_1 q_2$.
3. **Inverse-square in distance.** Doubling $r$ divides the force by $2^2=4$. Tripling $r$ divides it by $9$.
4. **Mutual.** The forces on the two charges are equal in size and opposite in direction.

Together, the magnitude is

$$
F = k\,\frac{|q_1|\,|q_2|}{r^2},\qquad k \approx 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2
$$

Many books write $k = \dfrac{1}{4\pi\varepsilon_0}$, with $\varepsilon_0 \approx 8.85\times10^{-12}\ \text{C}^2/(\text{N·m}^2)$. The factor $4\pi$ is a bookkeeping convention that keeps formulas tidy in later units. For now, treat $k$ and $\varepsilon_0$ as two names for one measured fact.

**Dimensional check.** $\text{N·m}^2/\text{C}^2 \times \text{C}^2/\text{m}^2 = \text{N}$. ✓

**Sense of scale.** Two $1$ C charges $1$ m apart would push on each other with about $9\times10^{9}$ N. That is the weight of roughly a million tonnes. This is why practical charges are $\mu$C and nC.

#### Superposition of forces

When a third charge is present, each pair still pushes exactly as if the others weren't there. The total force on one charge is therefore the **vector sum** of the pair forces on it. This pair-by-pair adding is called **superposition**. It is an experimental fact, not an extra assumption.

For direction bookkeeping, write the force on charge 1 from charge 2 as

$$
\vec F_{1\leftarrow 2} = k\,\frac{q_1 q_2}{r^2}\,\hat r_{21}
$$

Here $\hat r_{21}$ is the unit vector pointing from charge 2 toward charge 1. A positive product $q_1q_2$ gives a push along $\hat r_{21}$, which means away from charge 2 (repulsion). A negative product reverses it (attraction).

```mermaid
flowchart TD
  A["1. Sketch charges and axes; convert to SI units"] --> B["2. Choose ONE target charge"]
  B --> C["3. For each other charge: magnitude = k times q1 times q2 divided by r squared"]
  C --> D["4. Direction: like charges push away, unlike charges pull toward"]
  D --> E["5. Resolve each arrow into x and y components"]
  E --> F["6. Add all x components; add all y components"]
  F --> G["7. Magnitude and angle from the two sums"]
  G --> H["8. Check: units, sketch direction, believable size"]
```

#### Worked example: three charges at the corners of a right triangle

**Problem.** Put $Q=+2.0\ \mu\text{C}$ at the origin (the right-angle corner). Put $A=+3.0\ \mu\text{C}$ at $(0.30\text{ m},\,0)$ and $B=-4.0\ \mu\text{C}$ at $(0,\,0.40\text{ m})$. Find the net force on $Q$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 310" role="img" aria-labelledby="t1" style="max-width:420px;width:100%;color:inherit;font-family:sans-serif">  
 <title id="t1">(svg_diagram) Right-triangle charge layout with force arrows acting on Q</title>  
 <line x1="140" y1="260" x2="290" y2="260" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
 <line x1="140" y1="260" x2="140" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
 <line x1="290" y1="260" x2="140" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
 <text x="215" y="278" font-size="12" text-anchor="middle" fill="currentColor">0.30 m</text>  
 <text x="128" y="165" font-size="12" text-anchor="end" fill="currentColor">0.40 m</text>  
 <text x="235" y="150" font-size="12" fill="currentColor">0.50 m</text>  
 <line x1="128" y1="260" x2="68" y2="260" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="140" y1="248" x2="140" y2="203" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <line x1="130" y1="253" x2="80" y2="215" stroke="currentColor" stroke-width="2.5" stroke-dasharray="6 3" marker-end="url(#ah)" />  
 <circle cx="140" cy="260" r="12" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="290" cy="260" r="12" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="140" cy="60" r="12" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="140" y="265" font-size="16" text-anchor="middle" fill="currentColor">+</text>  
 <text x="290" y="265" font-size="16" text-anchor="middle" fill="currentColor">+</text>  
 <text x="140" y="65" font-size="16" text-anchor="middle" fill="currentColor">−</text>  
 <text x="140" y="298" font-size="12" text-anchor="middle" fill="currentColor">Q +2.0 μC</text>  
 <text x="290" y="298" font-size="12" text-anchor="middle" fill="currentColor">A +3.0 μC</text>  
 <text x="140" y="38" font-size="12" text-anchor="middle" fill="currentColor">B −4.0 μC</text>  
 <text x="6" y="252" font-size="12" fill="currentColor">from A: 0.60 N</text>  
 <text x="150" y="222" font-size="12" fill="currentColor">from B: 0.45 N</text>  
 <text x="6" y="205" font-size="12" fill="currentColor">net: 0.75 N (dashed)</text>  
</svg>

*Arrows are drawn on $Q$ only, at 100 px per newton.*

**Step 1: Pair $Q$–$A$, magnitude.** The distance is $r=0.30$ m. Convert $\mu\text{C}$ to C by multiplying by $10^{-6}$:

$$
F_A = \frac{(8.99\times10^{9})(2.0\times10^{-6})(3.0\times10^{-6})}{(0.30)^2} = \frac{0.05394}{0.090} \approx 0.599\ \text{N}
$$

*Why this step:* the charges are given in $\mu$C and the distance in m, so the SI conversion has to happen before $k$ is used.

**Step 2: Pair $Q$–$A$, direction.** Both charges are positive, so they repel. $A$ is on the $+x$ side of $Q$, so $Q$ is pushed toward $-x$:

$$
\vec F_A = (-0.599,\ 0)\ \text{N}
$$

**Step 3: Pair $Q$–$B$.** The distance is $r=0.40$ m:

$$
F_B = \frac{(8.99\times10^{9})(2.0\times10^{-6})(4.0\times10^{-6})}{(0.40)^2} = \frac{0.07192}{0.16} \approx 0.450\ \text{N}
$$

The signs differ, so $Q$ is attracted toward $B$, which is up the $+y$ axis:

$$
\vec F_B = (0,\ +0.450)\ \text{N}
$$

*Why a smaller force from a larger charge:* $B$ has the larger charge but is farther away, so the factor $1/r^2$ more than cancels the advantage.

**Step 4: Add components separately.**

$$
F_x = -0.599 + 0 = -0.599\ \text{N},\qquad F_y = 0 + 0.450 = +0.450\ \text{N}
$$

**Step 5: Magnitude and direction.**

$$
F_{\text{net}}=\sqrt{0.599^2+0.450^2}\approx 0.749\ \text{N},\qquad \theta = \tan^{-1}\!\left(\frac{0.450}{0.599}\right)\approx 36.9^\circ\ \text{above the } -x \text{ axis}
$$

That is $143^\circ$ measured from $+x$. The arrow points up and to the left, between "pushed away from $A$" and "pulled toward $B$". ✓

**Step 6: Check against the first misconception.** $Q$ (2.0 $\mu$C) is pushed by $A$ (3.0 $\mu$C) with $0.599$ N. By the same formula, $A$ is pushed by $Q$ with $0.599$ N toward $+x$. The product $q_1q_2$ is symmetric, so there is no "bigger charge pushes harder."

**Step 7: Check against the second misconception.** Move $A$ out to $0.60$ m. The force becomes $0.599/4 \approx 0.150$ N, a quarter and not a half.

**Step 8: Link to Newton's second law.** If $Q$ were a $5.0$ g bead ($5.0\times10^{-3}$ kg) free to move, its initial acceleration would be

$$
a=\frac{F}{m}=\frac{0.749}{5.0\times10^{-3}}\approx 150\ \text{m/s}^2
$$

in the same direction as the net force, which is about $15$ times $g$. ✓

**Runnable cross-check.** This short script repeats the procedure (unit vector, sign rule, sum). It should print approximately `-0.599 0.4495 0.749 143.1`:

```python
import math
k = 8.99e9

def force_on(target, other):
    (q1, x1, y1), (q2, x2, y2) = target, other
    dx, dy = x1 - x2, y1 - y2          # points from 'other' toward 'target'
    r = math.hypot(dx, dy)
    f = k * q1 * q2 / r**2             # positive means repulsion
    return f * dx / r, f * dy / r

Q = ( 2.0e-6, 0.00, 0.00)
A = ( 3.0e-6, 0.30, 0.00)
B = (-4.0e-6, 0.00, 0.40)

fxa, fya = force_on(Q, A)
fxb, fyb = force_on(Q, B)
fx, fy = fxa + fxb, fya + fyb
print(fx, fy, math.hypot(fx, fy), math.degrees(math.atan2(fy, fx)))
```

---

### Faded Example

**Problem.** Use the same triangle. Find the net force on $B=-4.0\ \mu\text{C}$ at $(0,\ 0.40\text{ m})$, caused by $Q=+2.0\ \mu\text{C}$ at the origin and $A=+3.0\ \mu\text{C}$ at $(0.30\text{ m},\ 0)$.

**Step 1: Force of $Q$ on $B$.** You already know the size from the worked example, because the two forces in a pair are ______ in size and opposite in direction.

- Magnitude: ______ N
- Direction on $B$: toward $Q$, i.e. along ______ ($+y$ or $-y$)?

**Step 2: Force of $A$ on $B$.**

- Distance $AB$ (use the 3-4-5 triangle): ______ m
- Magnitude: $k\,|q_A||q_B|/r^2 =$ ______ N
- Attract or repel? ______
- Unit vector from $B$ toward $A$: $(\,\_\_\_,\ \_\_\_\,)$. *(Hint: the displacement is $(+0.30,\,-0.40)$ and its length is $0.50$.)*
- Components of this force: $(\,\_\_\_,\ \_\_\_\,)$ N

**Step 3: Add.**

- $F_x =$ ______ N and $F_y =$ ______ N

**Step 4: Magnitude and direction.**

- $|\vec F| =$ ______ N, pointing about ______° below the $+x$ axis.

> [!question] Fill in every blank above before opening the key. Then ask yourself: did the $Q$–$B$ force on $B$ really need a fresh calculation?

> [!check]- Answer & Why  
> **Step 1.** Equal in size (Newton's third law, built into the symmetric $q_1q_2$ in Coulomb's law). Magnitude $0.450$ N. $B$ is attracted toward $Q$, which lies below it, so the direction is $-y$: $(0,\,-0.450)$ N.
>
> **Step 2.** Distance $AB = 0.50$ m. Magnitude: $\dfrac{(8.99\times10^{9})(3.0\times10^{-6})(4.0\times10^{-6})}{0.50^2} = \dfrac{0.1079}{0.25}\approx 0.432$ N. The charges have opposite signs, so the force is attractive (toward $A$). The unit vector from $B$ toward $A$ is $(0.30,\,-0.40)/0.50 = (0.6,\,-0.8)$. Components: $0.432\times(0.6,\,-0.8) = (+0.259,\ -0.345)$ N.
>
> **Step 3.** $F_x = 0 + 0.259 = +0.259$ N. $F_y = -0.450 - 0.345 = -0.795$ N.
>
> **Step 4.** $|\vec F| = \sqrt{0.259^2 + 0.795^2}\approx 0.836$ N. The angle is $\tan^{-1}(0.795/0.259)\approx 72^\circ$ below $+x$.
>
> **Why the shortcut worked:** the pair force is mutual, so re-deriving it adds only room for arithmetic mistakes. The hypotenuse pair needs components because its line of action is tilted. The $(0.6,\,-0.8)$ unit vector is the same sine and cosine of the triangle's angle you already know.

---

### Boundary Conditions & Failure Modes

This procedure is a model, and it applies only under these conditions.

| Situation | What happens | What to do |
| --- | --- | --- |
| **Charges that are not small compared with their separation** (e.g. two big plates, or two spheres almost touching) | "Distance $r$" becomes ambiguous. Different parts of each object are at different distances. | Point-charge Coulomb is not enough. A fixed, spherically symmetric charge seen from *outside* may be treated as a point at its center. |
| **Charges on conductors, close together** | Mobile charge slides around when another charge comes near, so the positions in your sketch are no longer fixed. | Coulomb's law with fixed positions fails. This is why a charged comb attracts neutral paper through polarization, even though a naive "net charge is zero" calculation gives zero force. |
| **Material between the charges** (water, oil) | The force is weakened. | Air is close enough to vacuum. For water, the vacuum result is far too large. |
| **Moving or accelerating charges** | The rule describes only static charges. | Not applicable yet. Later units on magnetism and induction deal with motion. |
| **Distance in cm, charge in $\mu$C** | Numbers are off by powers of ten. | Convert to SI first and run the dimensional check. |

**Common procedural failures.**

- **Adding magnitudes.** $0.599 + 0.450 = 1.049$ N is wrong. The arrows are perpendicular, so you must add components.
- **Forgetting the square.** Using $1/r$ instead of $1/r^2$.
- **Direction by guesswork.** Always sketch first. State "like repel, unlike attract" for each pair, then confirm your final arrow lies in the quadrant the sketch predicts.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> A $-5.0$ nC charge sits at the origin. A $+6.0$ nC charge sits at $(0.060\text{ m},\,0)$ and a $-8.0$ nC charge sits at $(0,\,0.080\text{ m})$. Find the magnitude and direction of the net force on the $-5.0$ nC charge. Sketch first, and state the direction of each pair force before calculating.

> [!check]- Answer & Why  
> **Pair 1.** The $+6.0$ nC charge is $0.060$ m away. $F_1 = \dfrac{(8.99\times10^{9})(5.0\times10^{-9})(6.0\times10^{-9})}{0.060^2} = \dfrac{2.697\times10^{-7}}{3.6\times10^{-3}}\approx 7.49\times10^{-5}$ N. The signs are opposite, so the force is attractive, toward $+x$: $(+7.49\times10^{-5},\,0)$ N.
>
> **Pair 2.** The $-8.0$ nC charge is $0.080$ m away. $F_2 = \dfrac{(8.99\times10^{9})(5.0\times10^{-9})(8.0\times10^{-9})}{0.080^2} = \dfrac{3.596\times10^{-7}}{6.4\times10^{-3}}\approx 5.62\times10^{-5}$ N. Both charges are negative, so they repel. The other charge is above, so the push is toward $-y$: $(0,\,-5.62\times10^{-5})$ N.
>
> **Net.** $F_x = +7.49\times10^{-5}$ N, $F_y = -5.62\times10^{-5}$ N. The magnitude is $\sqrt{7.49^2+5.62^2}\times10^{-5}\approx 9.36\times10^{-5}$ N. The angle is $\tan^{-1}(5.62/7.49)\approx 36.9^\circ$ below $+x$ (down and right).
>
> **Why it works:** the sketch predicts the quadrant before any arithmetic, nanocoulombs were converted with $10^{-9}$, and the perpendicular components were added separately instead of adding magnitudes.

> [!question] Problem 2 (transfer)  
> A $+q$ charge and a $+4q$ charge are fixed $1.00$ m apart on a straight line. A third small charge is placed on the line between them. Where must it sit so that the net force on it is zero? Does your answer depend on the third charge's size or sign?

> [!check]- Answer & Why  
> Between the two fixed charges, their pushes (or pulls) on the third charge point in opposite directions, so they can cancel. Let $x$ be the distance from the $+q$ charge. The distance to the $+4q$ charge is $1-x$. Cancellation requires the two magnitudes to match:
>
> $$
> \frac{k\,q\,|q_3|}{x^2}=\frac{k\,(4q)\,|q_3|}{(1-x)^2}
> $$
>
> The $k$, $q$, and $|q_3|$ all divide out, leaving $(1-x)^2 = 4x^2$. Both $x$ and $1-x$ are positive, so $1-x = 2x$, which gives $x = \tfrac13$ m, about $0.33$ m from the smaller charge.
>
> The answer does **not** depend on the third charge's size or sign. Its charge cancels out of the balance, though a different sign would swap which pushes are attractions and which are repulsions. The point sits closer to the smaller charge because the force falls as $1/r^2$, so the larger charge must be farther away to deliver the same force.

---

### Retention Anchors

**Decision triggers.**

- "Small charged objects, fixed in place, in air" → use $F = k|q_1||q_2|/r^2$ for each pair.
- "More than two charges" → pick one target, find each pair force separately, then add the arrows as vectors.
- "Distance changes by a factor $n$" → force changes by $1/n^2$.
- "Which charge pushes harder?" → neither. The pair is equal and opposite.

**Invariants.**

- The force on charge 1 from charge 2 equals minus the force on charge 2 from charge 1.
- Like signs repel. Unlike signs attract. The force lies along the line joining the pair.
- Pair forces do not interfere with each other. Only their vector sum matters.
- $k = 1/(4\pi\varepsilon_0)\approx 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2$. Units: N·m²/C² × C²/m² = N.

**Common error traps.**

| Trap | Repair |
| --- | --- |
| Forgetting $\mu \to 10^{-6}$ or $n \to 10^{-9}$ | Convert to SI first. A force of $10^{9}$ N means you skipped a prefix. |
| Adding force magnitudes instead of components | Sketch the arrows. Add $x$ and $y$ separately, then recombine. |
| Using $r$ instead of $r^2$ | Run the dimensional check and the sanity test "double $r$ → ÷4". |
| Guessing direction | State "attract" or "repel" for each pair before calculating. |
| Believing the larger charge pushes harder | The formula contains $q_1q_2$. Swapping the labels changes nothing. |
| Treating a neutral object as feeling no force | Its mobile charge can rearrange, so the point-charge model breaks. |

**Looking ahead.** The next unit takes this same skill and asks a different question. Instead of "what is the force on this charge here?", it asks how to describe what a charge does to the space around it, so the answer doesn't depend on which charge you place there.
