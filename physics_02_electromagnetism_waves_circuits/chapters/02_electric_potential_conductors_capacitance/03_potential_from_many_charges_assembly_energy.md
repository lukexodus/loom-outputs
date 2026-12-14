## Potential from Many Charges & Assembly Energy

### Advance Organizer

**Goal.** By the end you will be able to do two things without using vector components:

1. Find the electric potential $V$ at any point near several point charges.
2. Find the total work needed to assemble a group of charges from far apart into a given arrangement.

**Prerequisites, in one line each.**

- *ch01.it06 (slice, then integrate):* a spread-out charge is cut into small pieces $dq$, each piece is treated like a point charge, and the contributions are summed.
- *ch02.it02 (sum forward, slope back):* the potential difference is $\Delta V = -\int \vec E\cdot d\vec l$, and the field is the negative slope of $V$.

**When this procedure applies.** Use it when the sources are fixed point charges, or pieces that can be treated as point charges, and you want a voltage or an energy. It is the shortcut for any "many charges" potential or energy question.

**New ideas (three).** The potential of one point charge, $kq/r$. Potentials add as plain numbers ("scalar superposition"). The energy of an arrangement is counted pair by pair.

> [!question] Entry Prediction  
> Two identical charges, each $+3.0\ \text{nC}$, sit $0.20\ \text{m}$ apart. Point $M$ is exactly halfway between them. At $M$ the two electric fields point in opposite directions and cancel, so $E = 0$ there.
>
> A classmate says: "The pushes cancel at $M$, so the potential at $M$ must be zero too."
>
> Is the classmate right? Take $V=0$ very far away and $k = 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2$. Commit to a number before opening the answer.
>
> > [!check]- Answer & Why  
> > The classmate is wrong. $V_M = 2\times\dfrac{(8.99\times10^9)(3.0\times10^{-9})}{0.10} \approx 540\ \text{V}$.
> >
> > *Why:* $E$ is the **slope** of $V$, not its height. At $M$ the slope is zero, but a positive test charge had to be pushed in from far away against the repulsion of both charges, so the work per charge is positive. Cancelling pushes at one point do not erase the work done along the way. You will see the calculation in the first worked example.

### Conceptual Why + Worked Example

#### Why a single point charge has $V = kq/r$

Start from the definition you already know, with the reference point "far away." Far away means so distant that the charge's influence is negligible, and we call the potential there zero. Only potential *differences* are measurable, so choosing the zero is a bookkeeping choice.

Move along a straight radial line from far away to distance $r$. The field of a point charge $q$ is $E = kq/r'^2$:

$$
V(r) - V(\infty) = -\int_{\infty}^{r} \frac{kq}{r'^2}\,dr' = -kq\left[-\frac{1}{r'}\right]_{\infty}^{r} = \frac{kq}{r}
$$

(The antiderivative of $1/r'^2$ is $-1/r'$, and $1/\infty = 0$.)

Three quick checks:

- **Dimensions:** $\dfrac{(\text{N·m}^2/\text{C}^2)(\text{C})}{\text{m}} = \text{N·m/C} = \text{J/C} = \text{V}$. ✓
- **Slope back:** $-\dfrac{d}{dr}\dfrac{kq}{r} = \dfrac{kq}{r^2}$, which is the field. ✓
- **Sign:** positive $q$ gives positive $V$. Negative $q$ gives negative $V$, and the sign travels with the charge.

#### Why potentials add as plain numbers

The field of many charges is a vector sum: $\vec E = \vec E_1 + \vec E_2 + \cdots$. The potential is $-\int \vec E\cdot d\vec l$, and an integral of a sum is the sum of the integrals. So

$$
V = V_1 + V_2 + \cdots = \sum_i \frac{k q_i}{r_i}
$$

Here $r_i$ is the distance from charge $i$ to the point, and $q_i$ keeps its sign. There are no components because $V$ is *energy per charge*, and energy has no direction. Only the distance to each source matters.

|  | Electric field $\vec E$ | Potential $V$ |
| --- | --- | --- |
| Kind of quantity | vector (needs direction) | scalar (a signed number) |
| One point charge | $kq/r^2$, along the line to it | $kq/r$ |
| Many charges | add components | add signed numbers |
| Falls off as | $1/r^2$ | $1/r$ |

**Misconception refuted: "potentials add as vectors."** They do not. $V$ has no direction, so there is nothing to resolve into components. If you catch yourself drawing arrows for $V$, stop.

#### Worked Example A: potential at a point

$q_1 = +4.0\ \text{nC}$ sits at the origin and $q_2 = -2.0\ \text{nC}$ at $(0.30\ \text{m},\,0)$. Find $V$ at $P = (0,\,0.40\ \text{m})$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Distances | $r_1 = 0.40\ \text{m}$. $r_2 = \sqrt{0.30^2+0.40^2} = 0.50\ \text{m}$ | Only distances matter, not directions. |
| 2. Each charge alone | $V_1 = \dfrac{(8.99\times10^9)(4.0\times10^{-9})}{0.40} = +89.9\ \text{V}$ | Positive charge gives positive $V$. |
|  | $V_2 = \dfrac{(8.99\times10^9)(-2.0\times10^{-9})}{0.50} = -36.0\ \text{V}$ | Keep the minus sign inside the number. |
| 3. Add | $V_P = 89.9 + (-36.0) = +53.9\ \text{V}$ | Scalar superposition: ordinary signed addition. |

For contrast, the *field* at the same point needed two unit vectors, four components and a square root to reach about $173\ \text{N/C}$. The potential took three lines.

**Spiral link (ch01.it05, the dipole).** Take $+q$ and $-q$ and look at the midpoint. The fields point the same way there, because both push or pull toward the negative charge, so $E$ doubles. The potentials are $+kq/r$ and $-kq/r$ and cancel, so $V=0$. In the entry prediction, like charges cancelled $E$ but added $V$. Fields cancel when their directions oppose. Potentials cancel when their signs oppose.

#### Why assembly energy is counted by pairs

Define $U$ as the total work an outside agent does to bring the charges in from far away, one at a time and slowly, so none gain kinetic energy. This equals the potential energy of the arrangement.

Path independence from ch02.it02 means the total does not depend on route or order. Only the final positions matter. Lay out one convenient order:

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 275" role="img" aria-label="(svg_diagram) Assembling three charges one at a time from far away" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>(svg_diagram) Assembling three charges one at a time from far away</title>  
 <rect x="5" y="5" width="170" height="230" rx="8" fill="none" stroke="currentColor" opacity="0.35" />  
 <rect x="185" y="5" width="170" height="230" rx="8" fill="none" stroke="currentColor" opacity="0.35" />  
 <rect x="365" y="5" width="170" height="230" rx="8" fill="none" stroke="currentColor" opacity="0.35" />  
 <rect x="545" y="5" width="170" height="230" rx="8" fill="none" stroke="currentColor" opacity="0.35" />

<text x="90" y="25" text-anchor="middle" font-weight="bold">0. All far away</text>  
<circle cx="40" cy="80" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="40" y="84" text-anchor="middle">q₁</text>  
<circle cx="135" cy="70" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="135" y="74" text-anchor="middle">q₂</text>  
<circle cx="88" cy="150" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="88" y="154" text-anchor="middle">q₃</text>  
<text x="90" y="208" text-anchor="middle">work so far: 0</text>

<text x="270" y="25" text-anchor="middle" font-weight="bold">1. Place q₁</text>  
<circle cx="270" cy="105" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="270" y="109" text-anchor="middle">q₁</text>  
<text x="270" y="150" text-anchor="middle" font-size="11">(q₂, q₃ still far away)</text>  
<text x="270" y="208" text-anchor="middle">nothing to push against</text>  
<text x="270" y="224" text-anchor="middle">W₁ = 0</text>

<text x="450" y="25" text-anchor="middle" font-weight="bold">2. Bring in q₂</text>  
<circle cx="405" cy="150" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="405" y="154" text-anchor="middle">q₁</text>  
<circle cx="495" cy="150" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="495" y="154" text-anchor="middle">q₂</text>  
<line x1="519" y1="60" x2="503" y2="135" stroke="currentColor" stroke-dasharray="4 3" marker-end="url(#ah)" />  
<text x="450" y="130" text-anchor="middle" font-size="11">r₁₂</text>  
<text x="450" y="208" text-anchor="middle">W₂ = q₂ · V₁</text>  
<text x="450" y="224" text-anchor="middle">V₁ = kq₁ / r₁₂</text>

<text x="630" y="25" text-anchor="middle" font-weight="bold">3. Bring in q₃</text>  
<circle cx="590" cy="175" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="590" y="179" text-anchor="middle">q₁</text>  
<circle cx="670" cy="175" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="670" y="179" text-anchor="middle">q₂</text>  
<circle cx="630" cy="105" r="14" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="630" y="109" text-anchor="middle">q₃</text>  
<line x1="695" y1="45" x2="643" y2="94" stroke="currentColor" stroke-dasharray="4 3" marker-end="url(#ah)" />  
<text x="630" y="208" text-anchor="middle" font-size="11">W₃ = q₃ · (V₁ + V₂)</text>  
<text x="630" y="224" text-anchor="middle" font-size="11">V₁+V₂ = kq₁/r₁₃ + kq₂/r₂₃</text>

<text x="360" y="262" text-anchor="middle" font-weight="bold">U = W₂ + W₃ = kq₁q₂/r₁₂ + kq₁q₃/r₁₃ + kq₂q₃/r₂₃ (each pair appears once)</text>  
</svg>

Reading the diagram:

- The first charge costs nothing, because no field exists yet.
- Each later charge is brought into the potential made by the charges **already placed**, and the work is its charge times that potential.
- Every pair meets exactly once, when the later member arrives.

For $N$ charges there are $N(N-1)/2$ pairs: 3 pairs for 3 charges, 6 for 4.

$$
U = \sum_{\text{pairs } (i<j)} \frac{k\,q_i q_j}{r_{ij}}
$$

#### Worked Example B: assembling a triangle

$q_1 = +2.0\ \text{nC}$, $q_2 = +2.0\ \text{nC}$ and $q_3 = -2.0\ \text{nC}$ sit at the corners of an equilateral triangle with side $a = 0.10\ \text{m}$. Find $U$.

| Step | Work | Why |
| --- | --- | --- |
| 1. Place $q_1$ | $W_1 = 0$ | No other charge, so no force to work against. |
| 2. Bring $q_2$ to distance $a$ from $q_1$ | $V_1 = \dfrac{(8.99\times10^9)(2.0\times10^{-9})}{0.10} = 179.8\ \text{V}$ | Potential made by $q_1$ at the spot $q_2$ will occupy. |
|  | $W_2 = q_2V_1 = (2.0\times10^{-9})(179.8) = +3.60\times10^{-7}\ \text{J}$ | Like charges repel, so positive work is needed. |
| 3. Bring $q_3$ to the corner $a$ from both | $V = 179.8 + 179.8 = 359.6\ \text{V}$ | Scalar superposition at the third corner. |
|  | $W_3 = (-2.0\times10^{-9})(359.6) = -7.19\times10^{-7}\ \text{J}$ | A negative charge is pulled in, so the agent does negative work. |
| 4. Total | $U = 0 + 3.60\times10^{-7} - 7.19\times10^{-7} = -3.6\times10^{-7}\ \text{J}$ | Same as $\dfrac{kq^2}{a}(+1-1-1)$. |

**Meaning of the sign.** Negative $U$ means assembling this arrangement gave energy out overall. To pull the three charges apart to infinity you would have to supply $+3.6\times10^{-7}\ \text{J}$.

**Misconception refuted: "system energy is $\sum q_iV_i$."** Try it. Let $V_i$ be the potential at charge $i$ due to the *other* two:

- Charge 1: $V=0$, so $q_1V_1 = 0$.
- Charge 2: $V=0$, so $q_2V_2 = 0$.
- Charge 3: $V = 359.6\ \text{V}$, so $q_3V_3 = -7.19\times10^{-7}\ \text{J}$.

The sum is $-7.19\times10^{-7}\ \text{J}$, which is $2U$. Each pair shows up twice, once from each member's point of view. The correct statement is $U = \tfrac12\sum_i q_iV_i$, and the pair sum is the safer form.

**Check with code.**

```python
from itertools import combinations
from math import dist

k = 8.99e9  # N·m²/C²

# (charge in coulombs, (x, y) in meters)
charges = [(2.0e-9, (0.0, 0.0)),
           (2.0e-9, (0.10, 0.0)),
           (-2.0e-9, (0.05, 0.0866))]

# Correct: each pair once
U = sum(k * qa * qb / dist(pa, pb)
        for (qa, pa), (qb, pb) in combinations(charges, 2))

# Tempting but wrong: sum of q_i * V_i (V from the others)
naive = 0.0
for i, (qi, pi) in enumerate(charges):
    Vi = sum(k * qj / dist(pi, pj)
             for j, (qj, pj) in enumerate(charges) if j != i)
    naive += qi * Vi

print(U, naive, naive / U)
```

You should see roughly $-3.6\times10^{-7}$, $-7.2\times10^{-7}$ and a ratio of $2.0$. Change the order of the list. $U$ does not change, which is path independence at work.

### Faded Example

Three charges lie on a line: $q_1 = +1.0\ \text{nC}$ at $x=0$, $q_2 = +1.0\ \text{nC}$ at $x = 0.20\ \text{m}$, and $q_3 = -2.0\ \text{nC}$ at $x = 0.10\ \text{m}$, midway between them. Find $U$ by assembling in the order $q_1$, $q_2$, $q_3$.

> [!question] Fill in the blanks
>
> 1. $W_1 = $ ___ (why?)
> 2. Potential from $q_1$ at $q_2$'s spot: $V_1 = k q_1 / $ ___ $=$ ___ V. Then $W_2 = q_2V_1 = $ ___ J.
> 3. Potential at $q_3$'s spot from $q_1$ and $q_2$: each is ___ m away, so $V = $ ___ V.
> 4. $W_3 = q_3 V = $ ___ J.
> 5. $U = W_1+W_2+W_3 = $ ___ J. Is the arrangement net bound or net repelling?
>
> > [!check]- Answer & Why
> >
> > 1. $W_1 = 0$. Nothing else is present to push on $q_1$.
> > 2. $V_1 = \dfrac{(8.99\times10^9)(1.0\times10^{-9})}{0.20} = 44.95\ \text{V}$, so $W_2 = (1.0\times10^{-9})(44.95) = +4.5\times10^{-8}\ \text{J}$.
> > 3. Both are $0.10\ \text{m}$ away: $V = 89.9 + 89.9 = 179.8\ \text{V}$ (a plain sum, with no cancellation because both are positive).
> > 4. $W_3 = (-2.0\times10^{-9})(179.8) = -3.6\times10^{-7}\ \text{J}$.
> > 5. $U = 0 + 4.5\times10^{-8} - 3.6\times10^{-7} \approx -3.15\times10^{-7}\ \text{J}$, so the arrangement is net bound.
> >
> > *Why this works:* the strong attraction of the central negative charge to both neighbors outweighs the weak repulsion between the two far-apart positives. As a pair-sum check, $k\left[\dfrac{(1)(1)}{0.20}+\dfrac{(1)(-2)}{0.10}+\dfrac{(1)(-2)}{0.10}\right]\times10^{-18} = k(-35\times10^{-18}) \approx -3.15\times10^{-7}\ \text{J}$. ✓

### Boundary Conditions & Failure Modes

```mermaid
flowchart TD
  A["What do I need?"] --> B["Potential V at a point"]
  A --> C["Energy of an arrangement"]
  B --> B1["For each charge: kq/r with its own sign"]
  B1 --> B2["Add the numbers (no components)"]
  C --> C1["Bring charges in one at a time from far away"]
  C1 --> C2["Each newcomer: its charge times V from those already placed"]
  C2 --> C3["Sum of k·qi·qj/rij over each pair once"]
  B2 --> D{"Do the charges extend to infinity?"}
  C3 --> D
  D -- "No" --> E["V = 0 at infinity is a fine reference"]
  D -- "Yes" --> F["Choose a finite reference and use differences only"]
```

| Failure mode | What goes wrong | What to do |
| --- | --- | --- |
| **Infinite line or sheet** | The "$V=0$ at infinity" reference cannot be used (details below). | Pick a finite reference distance and report only differences $\Delta V$. |
| **Distance shrinks to zero** | $kq/r \to \infty$ as $r\to0$. A true point charge is an idealization. | Treat real charges as having finite size. |
| **Self-energy omitted** | $U$ counts only interactions *between* charges, not the work to build each charge. | Fine for fixed charges. Do not use $U$ as the total energy of the charges themselves. |
| **Fast assembly** | The derivation assumed slow movement with no kinetic energy. | This unit covers static arrangements only. |
| **Wanting a direction** | $V$ alone has no direction. | Recover direction from slope: $E = -dV/dr$ along the direction you pick. |

**Why infinity fails for a line.** An infinitely long line with charge per length $\lambda$ has $E = 2k\lambda/r$. Integrating from a reference distance $r_0$ to $r$ gives $V(r)-V(r_0) = -2k\lambda\ln(r/r_0)$. Pushing $r_0\to\infty$ makes $\ln r_0\to\infty$, so no finite answer exists. For an infinite sheet the field is constant, so $V$ changes linearly forever, which also diverges. Both problems arise because the charge itself extends to infinity. The *differences* in $V$ stay perfectly finite.

> [!question] Boundary Check  
> An infinitely long line has $\lambda = +1.0\ \text{nC/m}$, so $2k\lambda = 17.98\ \text{V}$. (a) Can you find $V$ at $r = 0.10\ \text{m}$ relative to infinity? (b) What is $V(0.50\ \text{m}) - V(0.10\ \text{m})$?
>
> > [!check]- Answer & Why  
> > (a) No. The reference at infinity diverges for this source, as shown above.  
> > (b) $\Delta V = -17.98\,\ln(0.50/0.10) = -17.98\times1.609 \approx -28.9\ \text{V}$. *Why:* the potential drops as you move away from a positive line, and the difference is finite even though the absolute value relative to infinity is not.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Four charges sit at the corners of a square of side $a = 0.20\ \text{m}$. Going around the square, the charges alternate: $+1.0\ \text{nC}$, $-1.0\ \text{nC}$, $+1.0\ \text{nC}$, $-1.0\ \text{nC}$.
>
> (a) Find $V$ at the center of the square. (b) Find the work needed to assemble the square from far-apart charges. (c) How many pairs are there, and which pairs are *opposite* in sign?
>
> > [!check]- Answer & Why  
> > **(a)** Every corner is the same distance from the center, and two charges are positive and two negative, so the four terms cancel: $V_{\text{center}} = 0$.
> >
> > **(c)** $N(N-1)/2 = 6$ pairs. The 4 side pairs are opposite-signed. The 2 diagonal pairs are same-signed.
> >
> > **(b)** Sides: $4\times\left(-\dfrac{kq^2}{a}\right)$. Diagonals: $2\times\dfrac{kq^2}{\sqrt2\,a}$. So
> >
> > $$
> > U = \frac{kq^2}{a}\left(-4+\sqrt2\right) = \frac{(8.99\times10^9)(10^{-18})}{0.20}(-2.586) \approx -1.16\times10^{-7}\ \text{J}
> > $$
> >
> > *Why:* attractive pairs outnumber repulsive ones, so the net is negative. The $\sum q_iV_i$ shortcut would give $-2.32\times10^{-7}\ \text{J}$, double the right value, because it counts each pair from both ends. The point to notice is that $V=0$ at the center but $U\neq0$. Potential at a point and energy of an arrangement are different quantities.

> [!question] Transfer (spiral link to ch01.it06)  
> A thin ring of radius $R = 0.30\ \text{m}$ carries total charge $Q = +6.0\ \text{nC}$ spread evenly around it. (a) Find $V$ at a point on the ring's axis, $0.40\ \text{m}$ from the ring's center. (b) How much work does an outside agent do to bring a $+2.0\ \text{nC}$ point charge slowly from far away to that point? (c) Why did this need no angles or components, unlike the field of the ring?
>
> > [!check]- Answer & Why  
> > **(a)** Slice the ring into pieces $dq$. Every piece is the same distance $r=\sqrt{0.30^2+0.40^2} = 0.50\ \text{m}$ from the axis point, so $V=\int\dfrac{k\,dq}{r} = \dfrac{kQ}{r} = \dfrac{(8.99\times10^9)(6.0\times10^{-9})}{0.50}\approx 108\ \text{V}$.
> >
> > **(b)** $W = qV = (2.0\times10^{-9})(108) \approx 2.2\times10^{-7}\ \text{J}$ (positive, since like charges repel).
> >
> > **(c)** Because $V$ is a scalar, the slices add as plain numbers, and every slice has the same distance. For the field, each slice's push points a different way and the sideways components cancel by symmetry, which is why the ch01.it06 derivation needed a cosine factor. The potential skips that step.

### Retention Anchors

**Decision triggers**

- "Find the voltage or potential at a point from several charges" → $V=\sum kq_i/r_i$, signed numbers, no components.
- "Find the work to assemble" or "energy of an arrangement" → bring charges in one at a time, or sum $kq_iq_j/r_{ij}$ over each pair once.
- "Source extends to infinity (line or sheet)" → use a finite reference and report $\Delta V$.

**Invariants**

- $V$ is a scalar: one number per point, with the sign of its source.
- $U$ does not depend on assembly order (path independence).
- $N$ charges make $N(N-1)/2$ pairs. Count them before you add.
- Sign of $U$: negative means net attraction (energy given up on assembly), positive means net repulsion.

**Error traps**

- Drawing arrows or using components for $V$.
- Assuming $E=0$ at a point means $V=0$ there. $E$ is slope, and $V$ is height.
- Writing $U=\sum q_iV_i$ without the $\tfrac12$ (each pair counted twice).
- Dropping the sign of a negative charge inside $kq/r$.
- Using "$V=0$ at infinity" for an infinitely long line or sheet.

**Next unit:** ch02.it04, Conductors in Electrostatic Equilibrium.
