## Electric Flux: Field Through a Surface

### Advance Organizer

**Where this fits.** So far in this chapter you built a chain: charges exert forces, a **field** is the force per unit test charge at each point, and fields from many charges add as vectors. Every one of those steps asked the same question: *what is the field at this point?*

**The problem this unit solves.** Sometimes the useful question is about a whole surface instead: *how much of the field crosses this surface?* This unit builds a single number that answers it, called **electric flux**. It uses three tools you already have:

- the dot product, as "aligned amount" ($\vec a\cdot\vec b = ab\cos\theta$)
- the cross product, for the direction perpendicular to a surface
- sums of slivers (Riemann sums), for surfaces that curve or fields that vary

By the end you will predict the **sign and size** of the flux through flat, tilted, and closed surfaces. A later unit asks what the total flux through a *closed* surface can reveal. This unit only builds the measuring tool.

**Words to pre-train:**

| Term | Plain meaning |
| --- | --- |
| **Normal** | A direction exactly perpendicular (90°) to a surface, sticking straight out of its face |
| **Patch** | A small piece of a surface, small enough to be nearly flat |
| **Closed surface** | A surface with no gaps, like a sealed box or balloon. Nothing gets from inside to outside without crossing it |
| **Open surface** | A surface with an edge, like a hoop, a sheet, or a bowl |

### Entry Prediction

> [!question] Entry Prediction  
> Rain falls straight down at a steady rate. You hold a flat square net (a hoop with a mesh) and measure how much water it catches per second.
>
> 1. **Flat, face up** (the line sticking straight out of the net's face points straight up, along the rain): it catches some amount, call it $R$.
> 2. **Tilted** so that the line sticking out of the net's face makes 60° with the rain direction: roughly what fraction of $R$ does it catch? (Pick one: all of $R$, more than half, exactly half, less than half.)
> 3. **Held vertically** (edge-on to the rain): how much?
> 4. The rain itself is just as heavy in all three cases. So what changed?
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> 2. **Exactly half** ($\cos 60° = 0.5$). 3. **Zero.** 4. The rain did not change. What changed is the **orientation of the net relative to the rain**. A tilted net presents a smaller "shadow" to the rain, and an edge-on net presents none. Electric flux works the same way, with the field playing the role of the rain.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: rain through a hoop

The rain picture says the catch depends on two things: how heavy the rain is, and how squarely the hoop faces it. Replace "rain" with "electric field" and "catch rate" with "flux", and you have the plan. One caution comes first.

**Boundary.** Nothing flows in an electric field. Charges are not streaming through your hoop. The word *flux* comes from the Latin for "flow", but here it is only a **bookkeeping number** for how much of the field points *through* a surface rather than *along* it.

#### Stage 2 — Representational: the tilted hoop

Below is a side view of a flat hoop (the thick line) in a uniform field. The arrows are $\vec E$, and the dashed-looking angle $\theta$ sits between $\vec E$ and the hoop's normal.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 240" role="img" aria-label="(svg_diagram) Side view of a flat hoop tilted in a uniform field; the area vector is perpendicular to the hoop and makes angle theta with the field" style="max-width:480px;width:100%;color:currentColor">  
 <title>(svg_diagram) Tilted hoop in a uniform field, edge-on side view</title>  
 <line x1="20" y1="70" x2="450" y2="70" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="20" y1="130" x2="450" y2="130" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <line x1="20" y1="190" x2="450" y2="190" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
 <text x="26" y="58" font-size="15" fill="currentColor">E (uniform field)</text>  
 <line x1="179" y1="95" x2="301" y2="165" stroke="currentColor" stroke-width="6" stroke-linecap="round" />  
 <text x="300" y="190" font-size="13" fill="currentColor">hoop (edge view)</text>  
 <line x1="240" y1="130" x2="275" y2="69" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
 <text x="282" y="62" font-size="14" fill="currentColor">A (area vector, ⟂ hoop)</text>  
 <path d="M 280 130 A 40 40 0 0 0 260 95.4" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="286" y="116" font-size="14" fill="currentColor">θ</text>  
</svg>

The **area vector** $\vec A$ packages two facts about a flat patch into one arrow:

- its **length** is the patch's area, in m²
- its **direction** is the normal to the patch

Only the part of $\vec E$ along $\vec A$ pokes *through* the hoop. The part perpendicular to $\vec A$ slides along the hoop's face and never crosses it. That is exactly the dot product's "aligned amount."

Take a hoop with $E A = 45\ \text{N·m}^2/\text{C}$ (the values from the first worked example below) and tilt it:

| Angle $\theta$ between $\vec E$ and $\vec A$ | $\cos\theta$ | Flux $= EA\cos\theta$ (N·m²/C) | Picture |
| --- | --- | --- | --- |
| 0° | 1 | **+45** | face-on, maximum |
| 30° | 0.866 | +39.0 | slightly tilted |
| 60° | 0.5 | +22.5 | half the face-on value |
| 90° | 0 | **0** | edge-on, field skims along |
| 120° | −0.5 | −22.5 | field enters the *back* face |
| 180° | −1 | **−45** | face-on, but pointing the other way |

#### Stage 3 — Abstract: the rule

For a **flat patch in a uniform field**:

$$
\Phi_E = \vec E\cdot\vec A = E A\cos\theta
$$

- The unit is $(\text{N/C})(\text{m}^2) = \text{N·m}^2/\text{C}$.
- A flat patch has **two** possible normals. For an open surface like a hoop, you simply **choose** one and state it. Choosing the other flips the sign and changes nothing else.
- For a patch spanned by two edge vectors $\vec a$ and $\vec b$, the area vector is $\vec A = \vec a\times\vec b$. Its magnitude is the parallelogram's area, and its direction comes from the right-hand rule.

#### Worked Example 1 — Hoop in a uniform field

A square hoop is 0.30 m on a side. A uniform field $E = 500\ \text{N/C}$ points along $+x$. Find the flux for four orientations.

1. **Area.** $A = 0.30 \times 0.30 = 0.09\ \text{m}^2$. *Why first:* flux needs the patch's size, and the area vector's length is this number.
2. **Face-on, normal along $+x$** ($\theta = 0°$). $\Phi = (500)(0.09)(\cos 0°) = +45\ \text{N·m}^2/\text{C}$. *Why:* all of $\vec E$ is aligned with the normal, so all of it crosses.
3. **Tilted, $\theta = 60°$.** The component of $\vec E$ along the normal is $E\cos 60° = 250\ \text{N/C}$, so $\Phi = (250)(0.09) = +22.5$. *Cross-check by shadow:* the hoop's shadow facing the field is $A\cos 60° = 0.045\ \text{m}^2$, and $(500)(0.045) = 22.5$. Both views agree.
4. **Edge-on, $\theta = 90°$.** $\cos 90° = 0$, so $\Phi = 0$. *Why:* $\vec E$ has no component along the normal. The field is 500 N/C right at the hoop, yet none of it crosses.
5. **Normal chosen as $-x$, $\theta = 180°$.** $\Phi = -45$. *Why:* same hoop, same field, opposite bookkeeping choice, so the sign flips.
6. **Unit check.** $(\text{N/C})\cdot\text{m}^2 = \text{N·m}^2/\text{C}$, which is not the unit of $E$. That already tells you flux and field strength are different quantities.

#### Faded Example 1 — You finish it

> [!question] Faded Example 1  
> A rectangular frame is 0.50 m by 0.20 m in a uniform field of 300 N/C. The angle between $\vec E$ and the frame's **normal** is 30°.
>
> (a) What is the area? (b) What is $\cos 30°$ (use 0.866)? (c) What is the flux? (d) What is the flux if you choose the opposite normal?

> [!check]- Answer & Why  
> (a) $A = 0.50\times0.20 = 0.10\ \text{m}^2$. (b) $\cos30° = 0.866$. (c) $\Phi = (300)(0.10)(0.866) \approx +26.0\ \text{N·m}^2/\text{C}$. The component of $\vec E$ along the normal is $300\cos30° \approx 260\ \text{N/C}$, which is what crosses. (d) The opposite normal makes $\theta = 150°$, so $\Phi \approx -26.0$. Only the sign convention changed.

### First-Principles Mechanism & Misconceptions

#### Why the sum over patches?

Real surfaces curve, and real fields vary from place to place. The formula $EA\cos\theta$ needs a *flat* patch and a *uniform* field. The fix is the same trick as in Riemann sums. **Cut the surface into patches small enough that each is nearly flat and the field is nearly constant on it**, apply the formula to each, and add them up:

$$
\Phi_E \approx \sum_i \vec E_i\cdot\Delta\vec A_i \;\longrightarrow\; \int \vec E\cdot d\vec A \quad(\text{patches shrink})
$$

The symbol $\int \vec E\cdot d\vec A$ means "the limit of this sum as the patches shrink." For a **closed** surface, the same sum is written $\oint \vec E\cdot d\vec A$, with a circle on the integral sign.

Here is a runnable check. A flat sheet occupies the points $(x,\,y,\,z{=}x)$ for $x$ and $y$ from 0 to 1 m, so it is tilted 45°. The field is $\vec E = (kx,0,0)$ with $k = 100\ \text{N/C per m}$, which grows as $x$ increases. We cut the sheet into $N$ strips, each tilted, with area $\sqrt2\,\Delta x$ times 1 m:

```python
import numpy as np

k = 100.0                                   # N/C per metre
n_hat = np.array([1, 0, -1]) / np.sqrt(2)   # chosen normal (opposite choice flips sign)
Ly = 1.0

for N in (4, 100, 1000):
    dx = 1.0 / N
    dA = np.sqrt(2) * dx * Ly               # tilted strip: length sqrt(2)*dx
    flux = 0.0
    for i in range(N):
        x = i * dx                          # sample E at the strip's left edge
        E = np.array([k * x, 0, 0])
        flux += np.dot(E, n_hat) * dA       # this patch's E·ΔA
    print(N, flux)
```

> [!question] Predict the output  
> For $N=4$, is the printed flux above or below the exact value $\int_0^1 100x\,dx \times 1 = 50$? Why? And what happens as $N$ grows?

> [!check]- Answer & Why  
> It prints about **37.5**, which is below 50. Each strip is sampled at its *left* edge, where the field is smallest within that strip, and the field grows with $x$, so every patch is slightly underestimated. For $N=4$ the patch values are $E\cdot\Delta x = 0, 6.25, 12.5, 18.75$, summing to 37.5 (the two $\sqrt2$ factors cancel). For $N=100$ and $N=1000$ it prints about 49.5 and 49.95, approaching 50 as the patches shrink. This is the Riemann-sum idea applied to a surface.

#### The closed-surface sign convention

On a **closed** surface the inside and outside are unambiguous, so we no longer get to choose a normal freely. **Convention: every patch's area vector points outward.** Then:

- **Positive** patch flux: field **leaving** through that patch.
- **Negative** patch flux: field **entering** through that patch.
- The **net flux** is the total of leaving minus entering.

#### Worked Example 2 — A closed box in a uniform field

A cube has sides of 0.10 m, so each face has $A = 0.01\ \text{m}^2$. A uniform $E = 400\ \text{N/C}$ points along $+x$.

1. **Right face.** The outward normal is $+x$, so $\theta=0°$: $\Phi = (400)(0.01) = +4.0$. *Why:* the field leaves here.
2. **Left face.** The outward normal is $-x$, so $\theta = 180°$: $\Phi = -4.0$. *Why:* the field enters here.
3. **The four other faces.** The normals are $\pm y, \pm z$, perpendicular to $\vec E$, so $\theta = 90°$ and $\Phi = 0$.
4. **Net.** $+4.0 - 4.0 + 0 = 0\ \text{N·m}^2/\text{C}$.

#### Faded Example 2 — A box in a growing field

> [!question] Faded Example 2  
> Same cube (0.10 m sides) but now the field is $\vec E = (kx,0,0)$ with $k = 2000\ \text{N/C per m}$. The cube's left face is at $x = 0.10$ m and its right face at $x = 0.20$ m.
>
> (a) What is $E$ at each of those two faces? (b) What is the flux through each? (c) What is the flux through the four side faces? (d) What is the net flux?

> [!check]- Answer & Why  
> (a) Left: $E=2000(0.10)=200$ N/C. Right: $E=2000(0.20)=400$ N/C. (b) Left face (outward normal $-x$): $-(200)(0.01) = -2.0$. Right face (outward normal $+x$): $+(400)(0.01) = +4.0$. (c) The field points along $x$, parallel to those faces, so the flux is $0$. (d) Net $= -2.0 + 4.0 = +2.0\ \text{N·m}^2/\text{C}$. More field leaves than enters because the field is stronger on the exit side. What would cause such a field is a question for the next unit.

#### Misconception 1 — "Flux is the field strength at the surface"

> [!question] Predict  
> In Worked Example 1, the field at the hoop is 500 N/C in all four orientations. Predict: is the flux the same in all four? What does that say about "flux = field strength at the surface"?

> [!check]- Answer & Why  
> **Refute:** the fluxes were $+45$, $+22.5$, $0$, and $-45$ with the same 500 N/C at the hoop each time, so flux cannot be field strength. In the edge-on case the field is strong yet the flux is exactly zero. **Repair:** flux = (field component *along the normal*) × (area), summed over the surface. It depends on *three* things: field, area, and orientation. The units also differ: N/C versus N·m²/C.

#### Misconception 2 — "Zero net flux means zero field on the surface"

> [!question] Predict  
> In Worked Example 2 the net flux is zero. Is the field zero on the surface of the box? Before answering, say what the field is on each face.

> [!check]- Answer & Why  
> **Refute:** the field is 400 N/C on *every* face. It is certainly not zero. **Repair:** net flux is a *total with signs*. Here 4.0 leaves, 4.0 enters, and they cancel. Zero net flux says "as much goes out as comes in." It does not say the field vanishes. Conversely, Faded Example 2 shows a nonzero net total, which happens when the field differs between the entry and exit sides.

**Boundary conditions.**

- $\vec E\cdot\vec A$ works only for a **flat** patch with a **uniform** field. Otherwise, shrink the patch and sum.
- For an **open** surface the sign is arbitrary until you declare a normal.
- For a **closed** surface the normal is always outward.

### Contrasting Cases

| Case | Field at surface | Flux | What it teaches |
| --- | --- | --- | --- |
| Hoop face-on | 500 N/C | **+45** | Maximum: $\vec E \parallel \vec A$ |
| Hoop tilted 60° | 500 N/C | **+22.5** | Same field, half the flux: orientation matters |
| Hoop edge-on | 500 N/C | **0** | Strong field, zero flux |
| Box, uniform field | 400 N/C everywhere | +4.0, −4.0, 0, 0, 0, 0 → net **0** | Exit and entry cancel |
| Box, growing field | 200 and 400 N/C | −2.0, +4.0, 0… → net **+2.0** | Unequal exit/entry gives nonzero net |
| *Non-example:* "just read $E$" | 500 N/C | *(not a flux)* | Wrong unit (N/C), no area, no angle |

**Pattern.** The field's *strength* is the same in the first three rows, but the flux ranges from +45 to 0. In the box rows, the field is nonzero on every face in both cases, yet the net can be zero or nonzero. Flux tracks **how the field meets the surface**, never the field strength alone.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A sheet of area 0.40 m² sits in a uniform 250 N/C field. (a) Why is the flux zero when the sheet is edge-on, even though the field is 250 N/C right there? (b) On a closed surface, what does a *negative* flux through one patch mean?

> [!check]- Answer & Why  
> (a) Only the component of $\vec E$ along the area vector counts, since the perpendicular part skims along the surface. Edge-on, the normal is at 90° to $\vec E$, so that component is $250\cos 90° = 0$. (b) The area vector points outward, so a negative value means the field has a component pointing **inward**: field *entering* through that patch.

> [!question] 2. Discrimination (field vs. flux)  
> Rank these four flat surfaces from largest to smallest flux, and say which sits in the strongest field.  
> (i) $E=100$ N/C, $A=2$ m², $\theta=0°$ (ii) $E=200$ N/C, $A=1$ m², $\theta=60°$ (iii) $E=400$ N/C, $A=1$ m², edge-on (iv) $E=100$ N/C, $A=2$ m², $\theta=180°$

> [!check]- Answer & Why  
> Fluxes: (i) $+200$, (ii) $200\cdot1\cdot0.5=+100$, (iii) $0$, (iv) $-200$ N·m²/C. Ranking: **(i) > (ii) > (iii) > (iv)**. The strongest field is (iii), 400 N/C, yet it has the middle-to-lowest flux. This is Misconception 1 in action.

> [!question] 3. Novel transfer — an angle-to-the-surface trap  
> A flat sheet of area 0.50 m² is in a uniform field of 120 N/C. The field makes a **30° angle with the sheet's surface itself** (not with its normal). What is the flux, taking the normal on the side the field arrives from? Remember the angle in the formula is measured to the normal.

> [!check]- Answer & Why  
> The normal is perpendicular to the surface, so the angle between $\vec E$ and the normal is $90° - 30° = 60°$. $\Phi = (120)(0.50)\cos60° = +30\ \text{N·m}^2/\text{C}$. A common error is using $\cos 30°$, which would give $52$ and mix up surface and normal. Sanity check: a field only 30° from the surface skims it mostly, so the flux should be *less* than the face-on value of 60, and 30 is.

> [!question] 4. Novel transfer — a closed can  
> A closed cylinder (a can) has circular end caps of radius 0.10 m. A uniform field of 200 N/C points along the cylinder's axis. Find the flux through each cap, through the curved wall, and the net. (Use $\pi r^2 = 0.0314\ \text{m}^2$.)

> [!check]- Answer & Why  
> The cap where the field exits has outward normal along $\vec E$: $\Phi = +(200)(0.0314) \approx +6.28$. The entry cap has outward normal opposite to $\vec E$: $\Phi \approx -6.28$. On the curved wall, $\vec E$ is parallel to the surface at every point, so the flux is $0$. Net $= 0$. As with the cube, the field is nonzero everywhere, so zero net flux does not mean zero field.

> [!question] 5. Spiral link (cross product, dot product)  
> A flat patch is spanned by edge vectors $\vec a = (0.20,\,0,\,0)$ m and $\vec b = (0,\,0.30,\,0)$ m. The field is $\vec E = (30,\,0,\,50)$ N/C. Find $\vec A=\vec a\times\vec b$ and then $\Phi=\vec E\cdot\vec A$. What happens if you use $\vec b\times\vec a$ instead?

> [!check]- Answer & Why  
> $\vec a\times\vec b = (0,\,0,\,0.20\cdot0.30 - 0) = (0,\,0,\,0.06)\ \text{m}^2$. Its magnitude is the patch's area and it points along $+z$ (right-hand rule). $\Phi = (30)(0)+(0)(0)+(50)(0.06) = +3.0\ \text{N·m}^2/\text{C}$. Only the $z$-component of $\vec E$ matters, because $\vec A$ points purely along $z$. Using $\vec b\times\vec a$ reverses the normal and gives $-3.0$, which is the same arbitrary-sign choice as before.

### Retention Anchors

- **Primitive:** flux through a flat patch in a uniform field is $\Phi_E=\vec E\cdot\vec A = EA\cos\theta$, in N·m²/C.
- **Area vector:** length = area, direction = normal. For a patch spanned by $\vec a,\vec b$, use $\vec A=\vec a\times\vec b$.
- **Causal edge:** only the field component *along the normal* crosses the surface. The perpendicular part skims along it.
- **Causal edge:** curved surface or varying field → cut into patches, add $\vec E_i\cdot\Delta\vec A_i$, and let patches shrink to get $\int\vec E\cdot d\vec A$.
- **Sign convention:** open surface, you choose the normal. Closed surface, the normal points **outward**, so + means leaving and − means entering.
- **Boundary:** nothing flows. Flux is a bookkeeping number, not a current of anything.
- **Refuted:** "flux = field strength at the surface." A strong field edge-on gives zero flux, and the units differ.
- **Refuted:** "zero net flux = zero field." A box or can in a uniform field has nonzero field on every face, but exits and entries cancel.
