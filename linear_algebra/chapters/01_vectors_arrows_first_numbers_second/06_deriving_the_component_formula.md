## Deriving the Component Formula

### Advance Organizer

**Where you are:** Chapter 1 (Vectors: Arrows First, Numbers Second), Unit 18 of 53. You can already add, scale, and subtract arrows, find lengths, and compute a dot product *geometrically*.

**Two quick refreshers:**

- **ch01.it05 (Dot Product as a Shadow):** $\vec u \cdot \vec v$ = (signed length of $\vec u$'s shadow on the line of $\vec v$) × $\|\vec v\|$. The sign is positive if the shadow points the same way as $\vec v$, negative if it points backward, and zero if $\vec u \perp \vec v$.
- **ch01.it03 (Deriving Vector Algebra Rules):** We proved rules like $c(\vec u + \vec w) = c\vec u + c\vec w$ by checking them piece by piece. Today we prove rules for the dot product the same way, except the "pieces" are shadows.

**The problem this unit solves:** The shadow definition needs an *angle* or a careful drawing. In practice you usually have only components, such as $\vec u = (3, 4)$ and $\vec v = (4, 3)$, and no protractor. By the end of this unit you will:

1. Derive $\vec u \cdot \vec v = u_1 v_1 + u_2 v_2$ *from* the shadow picture.
2. Run it backward to get $\cos\theta$, the angle between two arrows.
3. Compute projections from components alone.

**New terms (4):** standard unit vectors, symmetry and linearity of the dot product, the component formula, and the cosine of the angle between vectors.

---

> [!question] Entry Prediction  
> Split $\vec u = (3, 4)$ into an **east piece** $(3, 0)$ and a **north piece** $(0, 4)$. Do the same to $\vec v = (4, 3)$: east piece $(4, 0)$, north piece $(0, 3)$.  
> If you "dot" every piece of $\vec u$ with every piece of $\vec v$, you get four products: east·east, east·north, north·east, north·north. **Predict which of the four are zero, and why.** Then predict the total.

> [!check]- Answer & Why  
> **east·north and north·east are zero.** An east arrow and a north arrow are perpendicular, so each one's shadow on the other's line is a single point, which has length 0.  
> The survivors are east·east, $(3,0)\cdot(4,0) = 3 \times 4 = 12$ (the arrows lie on the same line, so the shadow *is* the arrow), and north·north, $(0,4)\cdot(0,3) = 4 \times 3 = 12$.  
> **Predicted total: 24.** The rest of this unit justifies the step you just took on faith: that you are *allowed* to split arrows into pieces and add up the dot products.

---

### Concrete-to-Abstract Model

#### Stage 1: The concrete case

You walk a displacement $\vec u = (3, 4)$ metres (3 east, 4 north). A straight path runs in direction $\vec v = (4, 3)$. **How many metres of progress did you make along the path?** That progress is the shadow of $\vec u$ on the path's line, and the shadow definition gives it as $(\vec u \cdot \vec v) / \|\vec v\|$. To compute $\vec u \cdot \vec v$ we still need either an angle or a formula. The steps below build the formula.

#### Stage 2: New concept — the cosine of the angle between vectors

Let $\theta$ be the angle between $\vec u$ and $\vec v$ when both start at the same point. It ranges from $0^\circ$ to $180^\circ$.

Rotate the picture so that $\vec v$'s line is horizontal. The tip of $\vec u$ now sits on a circle of radius $\|\vec u\|$, at angle $\theta$ from the direction of $\vec v$. That circle is the unit circle scaled by $\|\vec u\|$, so the tip is at $\|\vec u\|(\cos\theta, \sin\theta)$. Its shadow on the horizontal line is the first coordinate:

$$
\text{signed shadow length of } \vec u \text{ on } \vec v\text{'s line} = \|\vec u\| \cos\theta
$$

The sign takes care of itself. When $\theta > 90^\circ$, $\cos\theta < 0$, and the shadow points backward. Multiplying by $\|\vec v\|$ gives the **angle form**:

$$
\vec u \cdot \vec v = \|\vec u\|\,\|\vec v\| \cos\theta
$$

This is still the shadow definition, written with a cosine.

#### Stage 3: Three building blocks

**(a) Standard unit vectors.** Name the two length-1 arrows along the axes:

$$
\vec i = (1, 0) \text{ (one step east)}, \qquad \vec j = (0, 1) \text{ (one step north)}
$$

By scalar multiplication and tip-to-tail addition, both of which you already know, any arrow is $u_1$ copies of $\vec i$ followed by $u_2$ copies of $\vec j$:

$$
\vec u = (u_1, u_2) = u_1\vec i + u_2\vec j
$$

Their dot products come straight from the shadow picture:

| Product | Shadow reasoning | Value |
| --- | --- | --- |
| $\vec i \cdot \vec i$ | $\vec i$ lies on its own line, so its shadow has length 1, times $\|\vec i\| = 1$ | $1$ |
| $\vec j \cdot \vec j$ | same reasoning | $1$ |
| $\vec i \cdot \vec j$, $\vec j \cdot \vec i$ | perpendicular, so the shadow is a point | $0$ |

**(b) Symmetry: $\vec u \cdot \vec v = \vec v \cdot \vec u$.** In the angle form, $\|\vec u\|\,\|\vec v\|\cos\theta$, the angle between the two arrows is the same whichever one you measure from, and multiplying numbers is commutative. So swapping the roles of $\vec u$ and $\vec v$ does not change the value. *Shadow of u on v* times $\|\vec v\|$ always equals *shadow of v on u* times $\|\vec u\|$.

**(c) Linearity of the dot product: shadows scale and add.**

- **Scaling rule:** $(c\vec u)\cdot\vec v = c(\vec u \cdot \vec v)$. Stretching $\vec u$ by a factor $c$ stretches its shadow by the same factor $c$. If $c < 0$, the arrow flips and so does its shadow, so the sign flips too.
- **Adding rule:** $(\vec u + \vec w)\cdot\vec v = \vec u\cdot\vec v + \vec w\cdot\vec v$. Place $\vec w$ tip-to-tail after $\vec u$. The shadows also land tip-to-tail on $\vec v$'s line, so the shadow of the sum is the sum of the shadows:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" role="img" aria-label="Shadows add tip-to-tail (svg_diagram)">  
<title>Shadows add tip-to-tail (svg_diagram)</title>  
<line x1="20" y1="220" x2="400" y2="220" stroke="currentColor" stroke-width="1" />  
<text x="330" y="212" font-size="12" fill="currentColor">line of v</text>  
<line x1="40" y1="220" x2="150" y2="140" stroke="currentColor" stroke-width="2" marker-end="url(#ah18)" />  
<text x="78" y="168" font-size="14" fill="currentColor">u</text>  
<line x1="150" y1="140" x2="300" y2="90" stroke="currentColor" stroke-width="2" marker-end="url(#ah18)" />  
<text x="220" y="105" font-size="14" fill="currentColor">w</text>  
<line x1="40" y1="220" x2="300" y2="90" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2,3" marker-end="url(#ah18)" />  
<text x="185" y="168" font-size="13" fill="currentColor">u + w</text>  
<line x1="150" y1="140" x2="150" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<line x1="300" y1="90" x2="300" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
<line x1="40" y1="232" x2="150" y2="232" stroke="currentColor" stroke-width="4" />  
<line x1="150" y1="242" x2="300" y2="242" stroke="currentColor" stroke-width="4" />  
<text x="60" y="258" font-size="12" fill="currentColor">shadow of u</text>  
<text x="190" y="262" font-size="12" fill="currentColor">shadow of w</text>  
<text x="20" y="20" font-size="12" fill="currentColor">Shadow of (u + w) = shadow of u, then shadow of w, laid end to end</text>  
</svg>

If $\vec w$ pointed backward along the line, its shadow would be negative and would subtract. The rule still holds because the lengths are *signed*. Symmetry then carries both rules over to the second slot: $\vec u\cdot(c\vec v) = c(\vec u\cdot\vec v)$ and $\vec u\cdot(\vec v + \vec w) = \vec u\cdot\vec v + \vec u\cdot\vec w$.

#### Stage 4: The derivation

Write both arrows as pieces and use the adding and scaling rules in each slot:

$$
\vec u\cdot\vec v = (u_1\vec i + u_2\vec j)\cdot(v_1\vec i + v_2\vec j)
$$

Expanding gives four terms, laid out as a grid:

|  | $v_1\vec i$ | $v_2\vec j$ |
| --- | --- | --- |
| $u_1\vec i$ | $u_1v_1(\vec i\cdot\vec i) = u_1v_1 \cdot 1$ | $u_1v_2(\vec i\cdot\vec j) = 0$ |
| $u_2\vec j$ | $u_2v_1(\vec j\cdot\vec i) = 0$ | $u_2v_2(\vec j\cdot\vec j) = u_2v_2 \cdot 1$ |

The off-diagonal terms are zero because $\vec i \perp \vec j$. The diagonal terms are plain products because $\vec i$ and $\vec j$ have length 1. This gives the **component formula**:

$$
\boxed{\vec u\cdot\vec v = u_1v_1 + u_2v_2}
$$

```mermaid
flowchart TD
  A["Shadow definition: u·v = signed shadow of u on v's line × ‖v‖"] --> B["Angle form: u·v = ‖u‖ ‖v‖ cos θ"]
  A --> C["Unit-vector table: i·i = 1, j·j = 1, i·j = 0"]
  B --> D["Symmetry: u·v = v·u"]
  A --> E["Linearity: shadows scale and add"]
  F["Components: u = u1 i + u2 j"] --> G["Component formula: u·v = u1v1 + u2v2"]
  C --> G
  D --> G
  E --> G
  G --> H["cos θ = u·v / (‖u‖ ‖v‖)"]
  B --> H
  G --> I["Projection of u onto v = (u·v / ‖v‖²) v"]
```

**Invariant:** The component formula introduces nothing new. It is the shadow definition, calculated piece by piece. Every route through the diagram leads back to the top box.

#### Stage 5: Running the formula backward

| Want | Formula | Where it comes from |
| --- | --- | --- |
| Angle between arrows | $\cos\theta = \dfrac{\vec u\cdot\vec v}{\|\vec u\|\,\|\vec v\|}$ | Solve the angle form for $\cos\theta$ |
| Signed shadow length of $\vec u$ on $\vec v$ | $\dfrac{\vec u\cdot\vec v}{\|\vec v\|}$ | Shadow definition, divided by $\|\vec v\|$ |
| Projection (shadow as an arrow) | $\dfrac{\vec u\cdot\vec v}{\|\vec v\|^2}\,\vec v$ | Shadow length × unit vector $\dfrac{\vec v}{\|\vec v\|}$ |

**Back to the walk:** $\vec u\cdot\vec v = 3(4) + 4(3) = 24$, and $\|\vec u\| = \|\vec v\| = 5$. So $\cos\theta = \tfrac{24}{25} = 0.96$, and your progress along the path is $\tfrac{24}{5} = 4.8$ metres.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: $\vec u = (5, 1)$, $\vec v = (2, 3)$

Find the angle between the arrows and the projection of $\vec u$ onto $\vec v$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Dot product | $5(2) + 1(3) = 13$ | Component formula. Pair east with east and north with north; the cross terms are already gone. |
| 2. Lengths | $\|\vec u\| = \sqrt{26}$, $\|\vec v\| = \sqrt{13}$ | Pythagorean theorem on the components |
| 3. Cosine | $\cos\theta = \dfrac{13}{\sqrt{26}\sqrt{13}} = \dfrac{13}{\sqrt{338}} = \dfrac{13}{13\sqrt 2} = \dfrac{1}{\sqrt2}$ | Angle form solved for $\cos\theta$; $338 = 169 \times 2$ |
| 4. Angle | $\theta = 45^\circ$ | Key angle value: $\cos 45^\circ = \tfrac{1}{\sqrt2}$ |
| 5. Projection | $\dfrac{13}{13}(2,3) = (2, 3)$ | $\|\vec v\|^2 = 13$; the shadow happens to equal $\vec v$ exactly |
| 6. Self-check | $\vec u - \text{proj} = (3, -2)$; $(3,-2)\cdot(2,3) = 6 - 6 = 0$ ✓ | The part of $\vec u$ left over after removing the shadow must be perpendicular to $\vec v$. The perpendicularity test confirms it. |

#### Faded example: $\vec u = (-3, 1)$, $\vec v = (2, 1)$

Given: $\|\vec u\| = \sqrt{10}$ and $\|\vec v\| = \sqrt5$.

> [!question] Faded Step  
> Complete steps 1, 3, 4, 5, and 6 from the worked example. Before you calculate, predict: is $\theta$ acute or obtuse? Look at which way $\vec u$ points compared with $\vec v$.

> [!check]- Answer & Why  
> **Prediction:** $\vec u$ points mostly west and $\vec v$ points mostly east, so the shadow points backward and $\theta$ is obtuse.
>
> 1. $\vec u\cdot\vec v = (-3)(2) + (1)(1) = -5$. The negative sign is the backward shadow showing up in the numbers.
> 2. $\cos\theta = \dfrac{-5}{\sqrt{10}\sqrt5} = \dfrac{-5}{\sqrt{50}} = \dfrac{-5}{5\sqrt2} = -\dfrac{1}{\sqrt2}$
> 3. $\theta = 135^\circ$, because $\cos 135^\circ = -\tfrac{1}{\sqrt2}$.
> 4. Projection $= \dfrac{-5}{5}(2,1) = (-2, -1)$. It points *against* $\vec v$, as a negative shadow should.
> 5. Check: $\vec u - \text{proj} = (-1, 2)$, and $(-1,2)\cdot(2,1) = -2 + 2 = 0$ ✓

#### Misconception repair

> **Misconception [Inference]:** "The component formula $u_1v_1 + u_2v_2$ is a separate number-crunching rule that has nothing to do with the shadow picture."

**Why it's tempting:** The formula contains no angles and no drawings, so it looks like a different operation that happens to share the name "dot product."

**Refutation using the walk example:** Calculate $\vec u = (3,4)$ dotted with $\vec v = (4,3)$ in three ways.

- **Pieces of the shadow:** $\vec u$'s east piece $(3,0)$ contributes $(3,0)\cdot(4,3) = 3 \times 4 = 12$. By symmetry, this is the shadow of $\vec v$ on the east axis (length 4) times the length of $(3,0)$, which is 3. The north piece $(0,4)$ contributes $4 \times 3 = 12$. Added tip-to-tail, the shadows give 24.
- **Component formula:** $3(4) + 4(3) = 24$. This is the same two contributions, written in one line.
- **Protractor:** $\vec u$ sits about $53^\circ$ above east and $\vec v$ about $37^\circ$, so $\theta \approx 16^\circ$. Then $5 \times 5 \times \cos 16^\circ \approx 25 \times 0.96 = 24$.

All three agree because they are one calculation. Each term $u_kv_k$ is the contribution of one axis-piece's shadow. The formula is the shadow picture with the perpendicular cross terms already removed.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> **(a) Causal explanation.** In two or three sentences, say which property of $\vec i$ and $\vec j$ makes the cross terms vanish, and which property turns the diagonal terms into plain products $u_1v_1$ and $u_2v_2$. If $\vec i\cdot\vec j$ were $\tfrac12$ instead of 0, what would happen to the formula?
>
> **(b) Novel application.** A ramp runs in direction $\vec v = (4, 3)$. A box is pushed with $\vec u = (2, 9)$. Find (i) $\cos\theta$, (ii) the signed shadow length of the push along the ramp, (iii) the projection vector, and (iv) a check that confirms your answer.
>
> **(c) Transfer.** Find the number $k$ for which $(k, 2)$ is perpendicular to $(3, -6)$.

> [!check]- Answer & Why  
> **(a)** The cross terms vanish because $\vec i \perp \vec j$: each one's shadow on the other's line is a point, so $\vec i\cdot\vec j = 0$. The diagonal terms become plain products because $\vec i$ and $\vec j$ have length 1, so $\vec i\cdot\vec i = \vec j\cdot\vec j = 1$. If $\vec i\cdot\vec j$ were $\tfrac12$, the off-diagonal cells of the grid would survive and the formula would gain an extra term $\tfrac12(u_1v_2 + u_2v_1)$. The short formula depends on perpendicular, unit-length axis arrows.
>
> **(b)** $\vec u\cdot\vec v = 2(4) + 9(3) = 35$, $\|\vec v\| = 5$, $\|\vec u\| = \sqrt{85}$.  
> (i) $\cos\theta = \dfrac{35}{5\sqrt{85}} = \dfrac{7}{\sqrt{85}} \approx 0.76$. This is positive, so the angle is acute and the push helps along the ramp.  
> (ii) Shadow length $= \tfrac{35}{5} = 7$.  
> (iii) Projection $= \tfrac{35}{25}(4,3) = (5.6,\ 4.2)$.  
> (iv) $\vec u - \text{proj} = (-3.6,\ 4.8)$, and $(-3.6)(4) + (4.8)(3) = -14.4 + 14.4 = 0$ ✓. The leftover part is perpendicular to the ramp. As a second check, $\|(5.6, 4.2)\| = \sqrt{31.36 + 17.64} = \sqrt{49} = 7$, which matches (ii).
>
> **(c)** Perpendicular means the dot product is 0: $3k + 2(-6) = 0$, so $3k = 12$ and $k = 4$. Check: $(4,2)\cdot(3,-6) = 12 - 12 = 0$ ✓. The component formula turns a geometric condition (perpendicular) into one equation you can rearrange.

---

### Retention Anchors

**Core primitives**

- $\vec i = (1,0)$, $\vec j = (0,1)$, and $\vec u = u_1\vec i + u_2\vec j$.
- $\vec i\cdot\vec i = \vec j\cdot\vec j = 1$ and $\vec i\cdot\vec j = 0$.
- Angle form: $\vec u\cdot\vec v = \|\vec u\|\,\|\vec v\|\cos\theta$.
- Component formula: $\vec u\cdot\vec v = u_1v_1 + u_2v_2$.

**Causal edges**

- Shadow on the scaled unit circle → $\|\vec u\|\cos\theta$ → angle form → symmetry.
- Shadows stretch with the arrow and add tip-to-tail → the scaling and adding rules (linearity of the dot product).
- Symmetry + linearity + the unit-vector table → the four-term grid, in which the cross terms die → component formula.
- Component formula run backward → $\cos\theta$, shadow length, projection.
- Perpendicularity test on $\vec u - \text{proj}$ → a built-in self-check for every projection.

**Boundary conditions**

- The short formula relies on the axis arrows being perpendicular *and* length 1. Remove either fact and extra or rescaled terms appear.
- $\cos\theta$ and the projection are undefined when either vector (for projection, $\vec v$) is the zero vector, because the denominator is 0 and the zero arrow has no direction.
- $\theta$ lies between $0^\circ$ and $180^\circ$. The sign of $\vec u\cdot\vec v$ tells you whether the angle is acute (+), right (0), or obtuse (−).
- The dot product is a **number**. The projection is an **arrow**. Don't mix them up.

**Next:** ch01.it07, Unaided Vector Workshop. You will apply everything from Chapter 1 without worked scaffolds.
