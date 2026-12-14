## Gauss's Law: Enclosed Charge Fixes Net Flux

### Advance Organizer

**Where this fits.** In the last unit you learned *flux*: for a small patch of surface, multiply the field component pointing straight through the patch by the patch's area, then add up all the patches. On a closed surface (a skin with no holes, like a balloon, separating an inside from an outside), outward flux counts as positive and inward flux as negative.

**The problem.** Adding patch by patch is slow, especially for a lumpy surface. Gauss's law says the total for any closed surface depends on **one number**: how much charge is inside.

**Three ideas this unit adds:**

1. **Gauss's law**, the rule linking net flux to enclosed charge.
2. **Gaussian surface**, an *imaginary* closed boundary you draw in space. Nothing physical sits there. Charges and fields pass straight through it.
3. **The link to the inverse-square law**, which explains *why* the rule works.

**Refreshers.** A sphere of radius $r$ has surface area $4\pi r^2$ (ch00.it02). Flux through a patch is $E\,\Delta A$ when the field is perpendicular to it (ch01.it07).

> [!question] Entry Prediction  
> A $+2.0\ \text{nC}$ point charge sits at the center of an imaginary sphere of radius $10\ \text{cm}$. The net outward flux through that sphere is some number. Now you swap in a sphere of radius $20\ \text{cm}$, same center, same charge. Is the net outward flux **larger, smaller, or the same**? Commit to a guess and a one-sentence reason before opening the answer.
>
> > [!check]- Answer & Why  
> > **The same.** The field is weaker at the bigger sphere (it falls as $1/r^2$), but the surface is bigger by exactly the compensating factor (it grows as $r^2$). The two changes cancel, so the radius drops out. The worked example below shows the numbers.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (Worked Example)

A $+2.0\ \text{nC}$ charge ($2.0\times10^{-9}\ \text{C}$) sits at the center of two imaginary spheres, radius $r = 0.10\ \text{m}$ and $r = 0.20\ \text{m}$. Use $k = 8.99\times10^{9}\ \text{N·m}^2/\text{C}^2$.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 240" width="100%" role="img">  
<title>(svg_diagram) One +q at the center of two imaginary spheres, radius r and 2r; the same eight field lines cross both</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<circle cx="220" cy="120" r="45" stroke-dasharray="5 4" />  
<circle cx="220" cy="120" r="90" stroke-dasharray="5 4" />  
<line x1="230" y1="120" x2="328" y2="120" marker-end="url(#ah1)" />  
<line x1="227" y1="127" x2="296" y2="196" marker-end="url(#ah1)" />  
<line x1="220" y1="130" x2="220" y2="228" marker-end="url(#ah1)" />  
<line x1="213" y1="127" x2="144" y2="196" marker-end="url(#ah1)" />  
<line x1="210" y1="120" x2="112" y2="120" marker-end="url(#ah1)" />  
<line x1="213" y1="113" x2="144" y2="44" marker-end="url(#ah1)" />  
<line x1="220" y1="110" x2="220" y2="12" marker-end="url(#ah1)" />  
<line x1="227" y1="113" x2="296" y2="44" marker-end="url(#ah1)" />  
<circle cx="220" cy="120" r="9" />  
</g>  
<text x="220" y="124" text-anchor="middle" font-size="12" fill="currentColor">+</text>  
<text x="8" y="20" font-size="12" fill="currentColor">inner dashed circle: radius r</text>  
<text x="8" y="38" font-size="12" fill="currentColor">outer dashed circle: radius 2r</text>  
<text x="8" y="228" font-size="12" fill="currentColor">same 8 lines cross both</text>  
</svg>

**Inner sphere ($r = 0.10\ \text{m}$):**

1. *Field on the sphere.* From ch01.it04, a point charge's field has magnitude $E = kq/r^2$ and points straight away from the charge. Every point on the sphere is the same distance $r$ from the charge, so $E$ is the same everywhere on it and is perpendicular to the surface.  
   $E = \dfrac{(8.99\times10^{9})(2.0\times10^{-9})}{(0.10)^2} = \dfrac{17.98}{0.010} \approx 1.80\times10^{3}\ \text{N/C}$.
2. *Flux per patch.* The field is perpendicular to every patch, so each patch contributes $E\,\Delta A$ with no angle correction. Adding all patches gives $E$ times the total area.
3. *Total area.* $4\pi r^2 = 4\pi(0.010) \approx 0.126\ \text{m}^2$.
4. *Net flux.* $\Phi = (1.80\times10^{3})(0.126) \approx 2.26\times10^{2}\ \text{N·m}^2/\text{C}$.

**Outer sphere ($r = 0.20\ \text{m}$):** the same steps give $E = 17.98/0.040 \approx 449.5\ \text{N/C}$, area $= 4\pi(0.040) \approx 0.503\ \text{m}^2$, and $\Phi \approx 2.26\times10^{2}\ \text{N·m}^2/\text{C}$.

#### Step 2: Representational (Table)

| Sphere radius | Field $E$ on surface | Area $4\pi r^2$ | Net flux $E\cdot A$ |
| --- | --- | --- | --- |
| $0.10\ \text{m}$ | $\approx 1800\ \text{N/C}$ | $\approx 0.126\ \text{m}^2$ | $\approx 226$ |
| $0.20\ \text{m}$ | $\approx 450\ \text{N/C}$ | $\approx 0.503\ \text{m}^2$ | $\approx 226$ |

Doubling $r$ cut $E$ to $\tfrac14$ and multiplied area by $4$. The flux did not move.

#### Step 3: Abstract (the rule)

Write the radius-free result symbolically. With $k = \dfrac{1}{4\pi\varepsilon_0}$ (ch01.it03):

$$
\Phi = \frac{kq}{r^2}\cdot 4\pi r^2 = 4\pi k q = \frac{q}{\varepsilon_0}
$$

Check with $\varepsilon_0 = 8.85\times10^{-12}\ \text{C}^2/(\text{N·m}^2)$: $\dfrac{2.0\times10^{-9}}{8.85\times10^{-12}} \approx 226$. It matches.

**Gauss's law** generalizes this from a sphere around one charge to *any* closed surface around *any* charges:

$$
\Phi_{\text{net}} = \oint \vec E\cdot d\vec A = \frac{Q_{\text{enc}}}{\varepsilon_0}
$$

Here $\oint$ means "sum over every patch of the whole closed surface" (the surface integral from ch01.it07). $Q_{\text{enc}}$ is the **signed sum of all charge inside**, and charge outside is not counted. This is an established result of electrostatics.

#### Step 4: Faded Example

A closed Gaussian surface of any shape contains $+4.0\ \text{nC}$ and $-1.5\ \text{nC}$. A separate $+6.0\ \text{nC}$ charge sits outside it.

> [!question]  
> (a) What is $Q_{\text{enc}}$? (b) What is the net flux, in $\text{N·m}^2/\text{C}$? (c) Is the flux outward or inward?
>
> > [!check]- Answer & Why  
> > (a) Add signed charges *inside only*: $4.0 + (-1.5) = +2.5\ \text{nC}$. The $+6.0\ \text{nC}$ is outside and does not enter $Q_{\text{enc}}$.  
> > (b) $\Phi = \dfrac{2.5\times10^{-9}}{8.85\times10^{-12}} \approx 2.8\times10^{2}\ \text{N·m}^2/\text{C}$.  
> > (c) **Outward**, because $Q_{\text{enc}}$ is positive. The sign of the net flux is the sign of the enclosed charge.

### First-Principles Mechanism & Misconceptions

**Why radius cancels.** A charge's field falls as $1/r^2$, and the area of a sphere around it grows as $r^2$. Their product is constant. This is the link to the inverse-square law: Gauss's law is the inverse-square law restated as a statement about surfaces.

**Why shape doesn't matter** (a sketch, not a full proof). Picture a narrow cone of directions fanning out from the charge. At distance $r$, the cone's cross-section has area proportional to $r^2$, and the field through it is proportional to $1/r^2$, so the flux through *any* cross-section of that cone is the same. If a surface patch is tilted, flux counts only the field component perpendicular to the patch, which is exactly the cone's cross-section. Whatever shape the surface has, each cone delivers the same flux, and all the cones together give $q/\varepsilon_0$.

**Why outside charge cancels.** A cone from an outside charge enters the surface (negative flux) and leaves it again (positive flux). By the same cone argument, the entering and leaving amounts are equal, so each cone contributes zero net.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 200" width="100%" role="img">  
<title>(svg_diagram) A charge outside a closed surface: each line enters and leaves, so net flux is zero</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<ellipse cx="250" cy="100" rx="70" ry="45" stroke-dasharray="5 4" />  
<line x1="70" y1="100" x2="400" y2="100" marker-end="url(#ah2)" />  
<line x1="68" y1="96" x2="400" y2="64" marker-end="url(#ah2)" />  
<line x1="68" y1="104" x2="400" y2="136" marker-end="url(#ah2)" />  
<circle cx="58" cy="100" r="9" />  
</g>  
<text x="58" y="104" text-anchor="middle" font-size="12" fill="currentColor">+</text>  
<text x="110" y="24" font-size="12" fill="currentColor">each line enters (negative flux) and leaves (positive flux): net 0</text>  
<text x="180" y="185" font-size="12" fill="currentColor">dashed ellipse = Gaussian surface</text>  
</svg>

#### Misconception 1: "Charges outside the surface have no effect on $E$ at the surface"

Tempting belief: since $Q_{\text{outside}}$ is missing from Gauss's law, outside charges must not change the field on the surface.

> [!question]  
> Keep the $+2.0\ \text{nC}$ charge at the center of the $r = 0.10\ \text{m}$ sphere. Add a second $+2.0\ \text{nC}$ charge on the $x$-axis at $x = +0.30\ \text{m}$, outside the sphere. (a) Does the field at the sphere's point $x = +0.10\ \text{m}$ still equal $1800\ \text{N/C}$? (b) Does the net flux change?
>
> > [!check]- Answer & Why  
> > **Predict → Refute.** (a) No. At $x=+0.10$, the inner charge gives $1798\ \text{N/C}$ in $+x$. The outside charge is $0.20\ \text{m}$ away and pushes in $-x$ with $17.98/0.040 \approx 450\ \text{N/C}$. The net field is $\approx 1.35\times10^{3}\ \text{N/C}$ outward. At the far point $x=-0.10$, the outside charge is $0.40\ \text{m}$ away and adds $\approx 112\ \text{N/C}$ in the same direction as the inner field, giving $\approx 1.91\times10^{3}\ \text{N/C}$ outward. So outside charge clearly changes $E$ on the surface.  
> > **Repair.** (b) The net flux is unchanged at $\approx 226$: the near side loses outward flux and the far side gains it, and the changes cancel in the total. Outside charge reshapes the field on the surface but cannot change the *net* flux.

#### Misconception 2: "Changing the surface's shape changes the net flux"

> [!question]  
> You stretch the $r=0.10\ \text{m}$ sphere into a long egg that still encloses the $+2.0\ \text{nC}$ charge (and nothing else). Does the net flux go up, down, or stay the same? What *would* change it?
>
> > [!check]- Answer & Why  
> > **Refute.** It stays $\approx 226$. Each cone of field from the charge delivers the same flux no matter where the surface cuts it, and tilting the patch only trades field-direction against patch-area.  
> > **Repair.** Net flux changes only if the **enclosed charge** changes, for example when a charge crosses the surface or you add charge inside. Reshaping around the same enclosed charge changes only *how the flux is distributed* across patches.

#### Boundary conditions

- Gauss's law is always true for any closed surface, any shape, any arrangement of charges.
- It gives only **net flux**, not $E$ at each point. A surface enclosing $+5\ \text{nC}$ and $-5\ \text{nC}$ has net flux $0$, yet the field on it is generally not zero (ch01.it04's dipole).
- The surface must be **closed**, and no point charge should sit exactly on it.

### Contrasting Cases

| Case | Surface | Charge inside | Net flux | Lesson |
| --- | --- | --- | --- | --- |
| A | Sphere, radius $r$ around $+q$ | $+q$ | $+q/\varepsilon_0$ | Radius cancels (inverse-square) |
| B | Lumpy potato around the same $+q$ | $+q$ | $+q/\varepsilon_0$ | Shape is irrelevant |
| C | Any closed surface around $+q$ and $-q$ | $0$ | $0$ | Net zero, yet $E \neq 0$ on the surface |
| D | Sphere with $+q$ just *outside* | $0$ | $0$ | Outside charge cancels in the net |
| **Non-example** | An *open* disc in front of $+q$ | n/a | no rule; depends on disc size and tilt | Gauss's law needs a **closed** surface |

> [!question]  
> Case C and the non-example both fail to give "flux $= $ something simple from the charge." What is the difference in *why*?
>
> > [!check]- Answer & Why  
> > In Case C the law applies and correctly gives $0$. The flux is zero as a **net**, though patches inside the surface may carry large flux in and out. In the non-example the surface is **open**, so the cancellation argument (every cone that enters must leave) does not hold and the law does not apply at all.

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** In your own words, explain why the net flux from a point charge through a sphere does not depend on the sphere's radius. Name the two quantities that change and how each scales with $r$.
>
> > [!check]- Answer & Why  
> > The field on the sphere scales as $1/r^2$ and the sphere's area scales as $r^2$. Flux is field times area (field perpendicular everywhere), so $r^2/r^2 = 1$ and the radius drops out, leaving $4\pi kq = q/\varepsilon_0$.

> [!question]  
> **Discrimination.** A closed surface encloses $+5.0\ \text{nC}$ and $-5.0\ \text{nC}$. A student says "net flux is zero, so $\vec E = 0$ everywhere on the surface." Right or wrong? Give the reason.
>
> > [!check]- Answer & Why  
> > Wrong. $Q_{\text{enc}} = 0$ gives net flux $0$, but zero *net* means outward and inward patches cancel, not that every patch is zero. Like a dipole, the field on the surface is generally nonzero.

> [!question]  
> **Novel transfer.** A measurement over a closed surface finds net outward flux of $+339\ \text{N·m}^2/\text{C}$. (a) Find $Q_{\text{enc}}$. (b) A $+1.0\ \text{nC}$ charge that was outside is moved inside. What is the new net flux? Use $\varepsilon_0 = 8.85\times10^{-12}\ \text{C}^2/(\text{N·m}^2)$.
>
> > [!check]- Answer & Why  
> > (a) Rearrange $\Phi = Q_{\text{enc}}/\varepsilon_0$: $Q_{\text{enc}} = \varepsilon_0\Phi = (8.85\times10^{-12})(339) \approx 3.0\times10^{-9}\ \text{C} = +3.0\ \text{nC}$.  
> > (b) Now $Q_{\text{enc}} = 4.0\ \text{nC}$, so $\Phi = \dfrac{4.0\times10^{-9}}{8.85\times10^{-12}} \approx 452\ \text{N·m}^2/\text{C}$. Moving a charge from outside to inside is what changes the flux.

> [!question]  
> **Spiral link (ch01.it03/04).** Suppose, hypothetically, the electric force law fell as $1/r^3$, so $E = kq/r^3$. Using the same sphere method, how would the net flux through a sphere of radius $r$ depend on $r$? What does this say about the role of the inverse-square law?
>
> > [!check]- Answer & Why  
> > $\Phi = \dfrac{kq}{r^3}\cdot 4\pi r^2 = \dfrac{4\pi kq}{r}$, so doubling the radius *halves* the flux. The radius no longer cancels, and enclosed charge would not fix the flux. Gauss's law holds *because* the force is exactly inverse-square. This is a thought experiment, since real Coulomb force is inverse-square.

### Retention Anchors

**Lean primitives**

- Net flux through a closed surface $= Q_{\text{enc}}/\varepsilon_0$, where $Q_{\text{enc}}$ is the signed sum of charge *inside*.
- Gaussian surface: an imaginary closed boundary, any shape, that fields and charges pass through freely.

**Causal edges**

- Field $\propto 1/r^2$ and area $\propto r^2$ $\rightarrow$ flux independent of radius.
- Cone cross-section $\propto r^2$ and field $\propto 1/r^2$ $\rightarrow$ each cone's flux is fixed $\rightarrow$ shape does not matter.
- Outside charge: each cone enters and leaves $\rightarrow$ net $0$.
- Enclosed charge changes $\rightarrow$ net flux changes. Nothing else changes it.

**Refuted misconceptions**

- "Outside charges don't affect $E$ on the surface." They do change $E$ patch by patch, but not the net flux.
- "Shape changes net flux." Not for a fixed enclosed charge.

**Boundary:** always true, but it gives only net flux, not $E$ at each point. The next unit (ch01.it09) asks when knowing the net flux is enough to pin down $E$ at a point.
