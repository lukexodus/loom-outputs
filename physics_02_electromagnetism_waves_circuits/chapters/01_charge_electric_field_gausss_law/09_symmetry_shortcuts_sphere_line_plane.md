## Symmetry Shortcuts: Sphere, Line & Plane

### Advance Organizer

**Goal:** Learn a repeatable procedure that turns Gauss's law into a one-line formula for $E$. You will derive three results (ball, long line, wide sheet) and explain why their falloffs with distance differ.

**Prerequisites, and why we need each first:**

| Prerequisite | One-sentence refresher | Why we need it |
| --- | --- | --- |
| Slice-and-integrate (ch01.it06) | Cut a charged object into tiny pieces $dq$, add each piece's field as a vector, and let mirror-image pieces cancel their sideways components. | The "mirror cancellation" idea is how we will decide which way $E$ points. |
| Gauss's law (ch01.it08) | The total outward flux through any closed imaginary surface equals $Q_{\text{enc}}/\varepsilon_0$. | It is the single equation we will solve. |
| Round-object geometry (ch00.it02) | A sphere of radius $r$ has surface area $4\pi r^2$ and volume $\tfrac{4}{3}\pi r^3$. A cylinder's side has area $2\pi r L$. | We will need these areas to count flux. |

Useful constants: $k = \dfrac{1}{4\pi\varepsilon_0} \approx 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2$ and $\varepsilon_0 \approx 8.85\times10^{-12}\ \text{C}^2/(\text{N·m}^2)$.

**When this procedure applies:** the charge pattern is perfectly symmetric (a uniform ball, an endless line, an endless flat sheet). Otherwise Gauss's law is still true but cannot be solved for $E$.

**Defaults assumed in this unit:** charge is spread uniformly, objects are idealized as infinite where stated, and charge is held in place (it cannot move around).

> [!question] Entry Prediction  
> Imagine three charged objects, each positively charged: a ball, a very long thin wire, and a very wide flat sheet. You stand at some distance from each (from the ball's center, from the wire, from the sheet) and then move to **twice** that distance.
>
> By what factor does the field strength $E$ change for each one? Commit to three guesses before opening the answer. Your "point charge" instinct will be right for only one of them.

> [!check]- Answer & Why
>
> - **Ball:** $E$ drops to $\tfrac14$, the familiar inverse-square law. From outside, a ball looks like a point charge.
> - **Wire:** $E$ drops to $\tfrac12$. The field falls as $1/r$, not $1/r^2$.
> - **Sheet:** $E$ does **not change at all**.
>
> Each answer follows from how the area of the best Gaussian surface grows as you move away. We derive this below. If you guessed inverse-square for all three, your instinct treated every object as a point charge. That is the misconception this unit refutes.

---

### Conceptual Why + Worked Example

#### Why symmetry rescues Gauss's law

Gauss's law gives **one equation** about a **sum** over the whole closed surface:

$$
\sum E_\perp\,\Delta A \;=\; \frac{Q_{\text{enc}}}{\varepsilon_0}
$$

Here $E_\perp$ is the part of $\vec E$ pointing straight out through each small patch $\Delta A$. This sum contains the unknown $E$ at every patch. Normally you cannot solve for it, because the field could be different at each patch.

Symmetry rescues us. Suppose we can choose a surface where, on every patch, either:

1. $E$ has the **same size** and points **straight out** (perpendicular), or
2. $E$ runs **along** the surface, so that patch contributes **zero** flux.

Then $E$ factors out of the sum, and flux becomes $E \times (\text{area of the patches where it counts})$. The surface is a bookkeeping tool: we pick it because it makes the arithmetic trivial.

> [!warning] Misconception to refute: "$E = Q/(\varepsilon_0 \times \text{area})$ for any shape"  
> That formula comes from the sum **only when** $E$ is constant and perpendicular on the whole surface. Counter-case: wrap a **cube** around a point charge. The total flux is exactly $Q/\varepsilon_0$, but $E$ is strongest at the middle of each face. It is weaker toward the corners (farther away and tilted). Dividing flux by area gives only an *average* $E_\perp$, not the field at any particular spot. Gauss's law is true for every shape, but it can be solved for $E$ only when the symmetry makes $E$ uniform on the surface.

#### The three symmetries side by side

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" role="img" font-family="sans-serif" font-size="13">  
<title>Gaussian surfaces for a charged ball, a long line and a wide sheet (svg_diagram)</title>  
<circle cx="120" cy="115" r="30" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<text x="120" y="120" text-anchor="middle" fill="currentColor">+Q</text>  
<circle cx="120" cy="115" r="70" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="190" y1="115" x2="222" y2="115" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="50" y1="115" x2="18" y2="115" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="120" y1="45" x2="120" y2="13" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="120" y1="185" x2="120" y2="217" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="120" y="242" text-anchor="middle" fill="currentColor">Ball: sphere, area 4πr²</text>  
<line x1="360" y1="12" x2="360" y2="218" stroke="currentColor" stroke-width="4" />  
<path d="M320 70 V160 M400 70 V160" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<ellipse cx="360" cy="70" rx="40" ry="10" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<ellipse cx="360" cy="160" rx="40" ry="10" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="402" y1="115" x2="436" y2="115" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="318" y1="115" x2="284" y2="115" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="360" y="242" text-anchor="middle" fill="currentColor">Line: cylinder side, area 2πrL</text>  
<line x1="515" y1="115" x2="685" y2="115" stroke="currentColor" stroke-width="4" />  
<rect x="570" y="65" width="60" height="100" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="600" y1="63" x2="600" y2="28" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="600" y1="167" x2="600" y2="202" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="600" y="242" text-anchor="middle" fill="currentColor">Sheet: pillbox, two caps 2A</text>  
</svg>

Dashed shapes are the imaginary Gaussian surfaces and arrows show the direction of $E$. Notice that in the line and sheet cases, some part of the surface has $\vec E$ running *along* it, which means zero flux through that part.

#### The procedure

```mermaid
flowchart TD
  A[Charge pattern given] --> B{By mirror cancellation, can you state the direction of E at every point?}
  B -- no --> X[Gauss still true but cannot solve for E]
  B -- yes --> C{Is there a closed surface where E is constant and perpendicular, or parallel so flux is zero?}
  C -- no --> X
  C -- yes --> D[Flux equals E times the area where E counts]
  D --> F[Find charge enclosed by that surface]
  F --> G[Set flux equal to Qenc over epsilon0 and solve for E]
  G --> H[Sanity check units and the continuity of E]
```

#### Worked Example 1: Uniformly charged ball

**Problem.** An insulating ball of radius $R = 0.10$ m holds a total charge $Q = +5.0$ nC spread **uniformly through its volume**. Find $E$ at $r = 0.20$ m (outside) and at $r = 0.05$ m (inside), measured from the center.

**Step 1: Direction, by symmetry.** Rotating the ball about its center leaves it looking identical. If $\vec E$ had a sideways part at some point, rotating the ball around the line through that point would have to swing the vector around. But the charge pattern did not change, so the field cannot change. The only direction that survives every rotation is **radially outward**. Also, $E$ can depend only on $r$, the distance from the center.

**Step 2: Choose the surface.** A sphere of radius $r$ concentric with the ball. On it, $E$ is perpendicular to the surface and has one value everywhere. This is exactly the "constant and perpendicular" case.

**Step 3: Flux.** Because $E$ factors out:

$$
\Phi = E\,(4\pi r^2)
$$

**Step 4: Enclosed charge.** This is where the outside and inside cases differ.

- Outside ($r > R$): the surface encloses the whole ball, so $Q_{\text{enc}} = Q$.
- Inside ($r < R$): the surface encloses only a smaller ball. Volume scales as $r^3$, so the fraction enclosed is $(r/R)^3$, giving $Q_{\text{enc}} = Q\,\dfrac{r^3}{R^3}$.

**Step 5: Solve** $E\,(4\pi r^2) = Q_{\text{enc}}/\varepsilon_0$.

Outside:

$$
E = \frac{Q}{4\pi\varepsilon_0 r^2} = \frac{kQ}{r^2}
$$

This is the point-charge result, so from outside, a uniform ball acts as if all its charge sat at its center. Numerically, $kQ = (8.99\times10^9)(5.0\times10^{-9}) = 44.95$ N·m²/C, so at $r = 0.20$ m:

$$
E = \frac{44.95}{(0.20)^2} \approx 1.1\times10^{3}\ \text{N/C, pointing outward}
$$

Inside:

$$
E = \frac{1}{4\pi\varepsilon_0 r^2}\cdot\frac{Qr^3}{R^3} = \frac{kQ\,r}{R^3}
$$

The field **grows linearly** with $r$ inside. At $r = 0.05$ m:

$$
E = \frac{(44.95)(0.05)}{(0.10)^3} \approx 2.2\times10^{3}\ \text{N/C}
$$

**Step 6: Sanity check.** At the surface ($r = R$) both formulas give $kQ/R^2 = 4.5\times10^{3}$ N/C, so the field does not jump. At $r = 0.05$ m (half of $R$) we got half the surface value, and at $r = 0.20$ m (twice $R$) we got a quarter of it. Both match the formulas. The units are N/C throughout.

#### Worked Example 2: Long line of charge

**Problem.** An endless straight wire carries a uniform **line charge density** $\lambda$ (charge per meter, in C/m). Find $E$ at a distance $r$ from the wire.

**Step 1: Direction.** Mirror cancellation (from ch01.it06). For any bit of charge above the point you are examining, there is an equal bit the same distance below. Their components **along** the wire cancel. Rotating the wire about its own axis changes nothing, which rules out any swirling sideways component. So $\vec E$ points **radially away from the wire**, and its size depends only on the distance $r$ from the wire.

**Step 2: Surface.** A can-shaped cylinder of radius $r$ and length $L$, centered on the wire. On the curved side, $E$ is constant and perpendicular. On the two flat end caps, $\vec E$ runs along the surface, so the area vector and $\vec E$ are perpendicular and the flux is zero.

**Step 3: Flux.** Only the curved side counts:

$$
\Phi = E\,(2\pi r L)
$$

**Step 4: Enclosed charge.** The can swallows a length $L$ of wire: $Q_{\text{enc}} = \lambda L$.

**Step 5: Solve.** $E\,(2\pi r L) = \lambda L/\varepsilon_0$. The length $L$ cancels (a good sign, since the answer should not depend on our arbitrary choice of can length):

$$
E = \frac{\lambda}{2\pi\varepsilon_0\, r} = \frac{2k\lambda}{r}
$$

The field falls as $1/r$.

#### Why the falloffs differ

| Object | Area that carries flux | Enclosed charge | Result |
| --- | --- | --- | --- |
| Ball (outside) | $4\pi r^2$ grows like $r^2$ | fixed $Q$ | $E \propto 1/r^2$ |
| Line | $2\pi r L$ grows like $r$ | $\lambda L$, fixed | $E \propto 1/r$ |
| Sheet | two caps, $2A$ does **not** grow | $\sigma A$, fixed | $E$ constant |

In each case $E = \dfrac{Q_{\text{enc}}}{\varepsilon_0 \times (\text{effective area})}$. Only the **effective area** differs. The same number of field lines (fixed enclosed charge) spreads over a surface that grows at different rates. The sheet's surface does not grow at all, so its field does not weaken with distance.

---

### Faded Example

> [!question] Faded Example: Wide sheet of charge  
> **Problem.** An endless flat sheet carries a uniform **surface charge density** $\sigma = +4.0$ nC/m² (charge per square meter). Find $E$ at 0.010 m and at 1.0 m from the sheet.
>
> **Step 1: Direction (given).** Mirror cancellation: for charge on one side of the point, there is matching charge on the other side, so all sideways components cancel. By the same symmetry, $\vec E$ is perpendicular to the sheet, pointing away from it on **both** sides, with equal size at equal distances.
>
> **Step 2: Surface (given).** A "pillbox": a short cylinder that pokes through the sheet, with one flat cap on each side, each cap a distance $d$ from the sheet and each with area $A$.
>
> **Step 3: Flux (you finish).** (a) What is the flux through the curved side wall, and why? (b) What is the total flux through both caps in terms of $E$ and $A$?
>
> **Step 4: Enclosed charge (you finish).** Which piece of the sheet sits inside the pillbox, and how much charge is that in terms of $\sigma$ and $A$?
>
> **Step 5: Solve (you finish).** Set flux $= Q_{\text{enc}}/\varepsilon_0$, solve for $E$, and compute a number using $\varepsilon_0 = 8.85\times10^{-12}$.
>
> **Step 6: Interpret (you finish).** Compare your answers at 0.010 m and 1.0 m. What happened to $d$ in your algebra?

> [!check]- Answer & Why  
> **(a)** The side wall has **zero flux**, because $\vec E$ is perpendicular to the sheet, so it runs *parallel* to the wall and never pokes through it.
>
> **(b)** Each cap has flux $EA$ (constant, perpendicular, outward), so the total is $2EA$.
>
> **Step 4:** The pillbox slices out a patch of sheet of area $A$, so $Q_{\text{enc}} = \sigma A$.
>
> **Step 5:** $2EA = \sigma A/\varepsilon_0$, so the area $A$ cancels and
>
> $$
> E = \frac{\sigma}{2\varepsilon_0} = \frac{4.0\times10^{-9}}{2(8.85\times10^{-12})} \approx 2.3\times10^{2}\ \text{N/C}
> $$
>
> **Step 6:** The answer is about 226 N/C at **both** 0.010 m and 1.0 m. The distance $d$ never appeared in the algebra, because moving the caps farther away does not change their area or the enclosed charge. The field of a sheet does not weaken with distance. This refutes the second misconception, that a sheet's field weakens like a point charge's.
>
> **Why it is not a paradox:** Farther from the sheet you "see" more of it, but the added charge is also farther away and at more oblique angles. For an ideal endless sheet these two effects cancel exactly.

---

### Boundary Conditions & Failure Modes

**1. Real objects are not infinite.** The line and sheet results hold **near** a real object and **far from its ends and edges**. Slicing a finite rod of length $L$ and integrating (the ch01.it06 method) gives the field on its perpendicular bisector. Comparing it with the infinite-line formula gives a ratio $\dfrac{L/2}{\sqrt{r^2 + (L/2)^2}}$. For a 2.0 m rod:

| Distance $r$ | Finite rod ÷ infinite-line formula |
| --- | --- |
| 0.02 m | ≈ 1.000 |
| 0.20 m | ≈ 0.981 |
| 1.0 m | ≈ 0.707 |
| 10 m | ≈ 0.100 |

You can reproduce these values:

```python
import math
L = 2.0            # rod length in meters
half = L / 2
for r in [0.02, 0.2, 1.0, 10.0]:
    ratio = half / math.sqrt(r**2 + half**2)
    print(f"r = {r:5.2f} m -> finite/infinite = {ratio:.3f}")
```

Close to the rod (distance much less than half its length) the infinite-line formula is excellent. Far away, the rod looks like a point charge and the field falls as $1/r^2$, which is why the ratio at 10 m is about $L/(2r) = 0.1$. The same logic applies to a sheet: its field is roughly constant only at distances **much smaller than the sheet's size**.

**2. Broken symmetry.** If the ball's charge is denser on one side, or the density varies with angle, no direction argument works and no surface has constant $E$. Gauss's law remains true but cannot be solved for $E$. Note that ball density may vary with $r$ (denser toward the center, say) and spherical symmetry still holds.

**3. Other charges break the symmetry too.** Gauss's $E$ is the field of **all** charges, inside and outside the surface. A uniform ball plus a lone charge nearby is no longer spherically symmetric, so the shortcut fails even though each piece alone is symmetric.

**4. Wrong surface.** If you choose a surface where $E$ varies (the cube around a point charge), $E$ cannot come out of the sum.

**5. Mixing up enclosed charge.** Inside a ball, only the charge within radius $r$ counts, not the whole $Q$.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A (unassisted)  
> A very long straight wire carries a uniform line charge density $\lambda = +2.0$ nC/m.
>
> (a) Find the magnitude and direction of $E$ at 0.50 m from the wire.  
> (b) Find $E$ at 1.0 m.  
> (c) In one sentence, explain why doubling the distance did **not** quarter the field.

> [!check]- Answer & Why  
> **(a)** $E = \dfrac{2k\lambda}{r} = \dfrac{2(8.99\times10^9)(2.0\times10^{-9})}{0.50} \approx 72$ N/C, directed **radially away** from the wire (positive charge).
>
> **(b)** At 1.0 m, $E \approx 36$ N/C, half the previous value.
>
> **(c)** The Gaussian can's side area grows only in proportion to $r$ (it is $2\pi r L$), not as $r^2$, while the enclosed charge stays fixed. So the same field-line count spreads over twice the area, and $E$ halves.

> [!question] Problem B (transfer to a new case)  
> An insulating ball of radius $R = 0.20$ m carries a uniform total charge $Q = +8.0$ nC spread through its volume.
>
> (a) Find $E$ at $r = 0.10$ m. (b) Find $E$ at $r = 0.40$ m. (c) A classmate computes the field at 0.10 m as $kQ/r^2$ and gets 7.2×10³ N/C. Identify the error.

> [!check]- Answer & Why  
> Here $kQ = (8.99\times10^9)(8.0\times10^{-9}) \approx 71.9$ N·m²/C.
>
> **(a)** Inside: $E = \dfrac{kQ\,r}{R^3} = \dfrac{(71.9)(0.10)}{(0.20)^3} \approx 9.0\times10^{2}$ N/C. Check: this is half the surface value $kQ/R^2 \approx 1.8\times10^3$ N/C, as expected at $r = R/2$.
>
> **(b)** Outside: $E = \dfrac{kQ}{r^2} = \dfrac{71.9}{(0.40)^2} \approx 4.5\times10^{2}$ N/C. Check: twice $R$ gives a quarter of the surface value.
>
> **(c)** The classmate used the **whole** charge $Q$ for a surface that encloses only the fraction $(r/R)^3 = (0.10/0.20)^3 = \tfrac18$ of it. The correct answer is $\tfrac18$ of the wrong enclosed charge but over the same area $4\pi r^2$, which is $7.2\times10^3 \times \tfrac18 \approx 9.0\times10^2$ N/C, matching (a). The inside field is larger than the outside field here simply because the point is closer to the surface charge-rich region of the ball than the far point is to the center.

---

### Retention Anchors

**Decision triggers**

| If you see... | Then use... |
| --- | --- |
| Uniform ball, shell, or any density depending only on distance from a center | Concentric **sphere**, area $4\pi r^2$ |
| Very long line or cylinder, density depends only on distance from the axis | Coaxial **cylinder**, only the curved side counts, area $2\pi r L$ |
| Very wide flat sheet, uniform density | **Pillbox** through the sheet, only the two caps count, total area $2A$ |
| Irregular shape, charge denser on one side, or extra nearby charges | Do not use this shortcut; go back to slice-and-integrate |

**Invariants**

- Direction first, by mirror/rotation arguments, then surface, flux, $Q_{\text{enc}}$, solve.
- $E = Q_{\text{enc}}/(\varepsilon_0 \times \text{effective area})$ holds only for these symmetric surfaces.
- Falloffs: ball outside $1/r^2$, line $1/r$, sheet constant.
- Fields must match where regions meet (at $r = R$ for the ball).

**Common error traps**

- Using total $Q$ inside a ball instead of the enclosed fraction.
- Counting the end caps of the line's cylinder (their flux is zero).
- Applying the infinite-sheet or infinite-line result when the distance is comparable to or larger than the object's size.
- Applying $E = Q/(\varepsilon_0 A)$ to a cube or any non-symmetric surface.

The next unit keeps these same fields but asks a different question about them: instead of the force on a charge, how much energy per unit charge is involved.
