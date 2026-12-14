## Young's Double Slit

### Advance Organizer

**Goal.** Given a laser, two slits and a screen, you will place every bright and dark stripe and predict how the stripes move when anything changes.

**Three refreshers**

- **Triangles and radians:** in a right triangle, $\sin\theta$ = opposite/hypotenuse and $\tan\theta$ = opposite/adjacent, and an angle in radians is arc length divided by radius.
- **Superposition and coherence:** overlapping waves add their fields point by point, and a steady pattern needs sources that keep a fixed phase (timing) relationship.
- **Wavefronts:** by Huygens' idea, each small opening reached by a wave acts as a new source that sends wavelets spreading outward.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Slit | A very thin straight opening in an opaque card |
| $d$ | Center-to-center distance between the two slits |
| $L$ | Distance from the slits to the screen |
| $y$ | Position on the screen, measured from the central point |
| Fringe | One stripe of the pattern, bright or dark |
| $m$ | A counting number $0, \pm1, \pm2, \dots$ that labels fringes (not the unit "metre") |

**When this procedure applies:** one wavelength, two narrow slits that emit in step, and a screen much farther away than the slit spacing.

**Figure 1: Two-slit geometry (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img">  
<title>Laser, two slits, and a point P on a distant screen</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<path d="M20 160 H125 M113 153 L125 160 L113 167" />  
<path d="M140 40 V124 M140 136 V184 M140 196 V280" stroke-width="6" />  
<path d="M560 30 V290" stroke-width="4" />  
<path d="M140 130 L560 70 M140 190 L560 70" />  
<path d="M140 160 H560 M140 160 L560 70" stroke-dasharray="6 5" stroke-width="1" />  
<path d="M220 160 A80 80 0 0 0 218 143" />  
<path d="M118 130 V190 M112 130 H124 M112 190 H124" stroke-width="1" />  
<path d="M585 70 V160 M579 70 H591 M579 160 H591" stroke-width="1" />  
<path d="M140 298 H560 M140 292 V304 M560 292 V304" stroke-width="1" />  
</g>  
<g fill="currentColor" font-size="15" font-family="sans-serif">  
<text x="25" y="145">laser light</text>  
<text x="100" y="165">d</text>  
<text x="150" y="122">S₁</text>  
<text x="150" y="212">S₂</text>  
<circle cx="560" cy="70" r="5" />  
<text x="540" y="58">P</text>  
<text x="330" y="94">r₁</text>  
<text x="370" y="135">r₂</text>  
<text x="228" y="156">θ</text>  
<text x="595" y="120">y</text>  
<text x="345" y="315">L</text>  
<text x="535" y="22">screen</text>  
</g>  
</svg>

> [!question] Entry Prediction  
> Red light of wavelength 600 nm passes through two slits 0.20 mm apart onto a screen 2.0 m away.
>
> 1. Do you see two bright stripes (one behind each slit), one blob, or many stripes?
> 2. If the slits are moved to 0.10 mm apart, do the stripes get closer together or farther apart?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Many evenly spaced stripes**, about 6 mm apart near the center. Light from each narrow slit spreads over a wide region, and the two spread-out waves reinforce in some places and cancel in others.
> 2. **Farther apart**, about 12 mm. Slits that are closer together need a *steeper* angle to build up the same difference in travel distance.
>
> If you said "two stripes" or "closer together", you made the two most common errors. Both are taken apart below.

---

### Conceptual Why + Worked Example

#### Step A: Compare two travel distances

Light is an electromagnetic wave. What adds at the screen is the **electric field** from each slit, and brightness (intensity) goes as the square of the resulting field amplitude.

The laser hits the card head-on, so one wavefront reaches both slits at the same moment. The slits start **in phase**: their crests leave together. Any mismatch at point P comes only from one route being longer. That extra distance is the **path difference**, $\Delta r = r_2 - r_1$.

Take $\lambda = 600$ nm and walk up the screen from the center:

| Extra distance $\Delta r$ | In wavelengths | What arrives at P | Result |
| --- | --- | --- | --- |
| 0 nm | 0 | crest with crest | Bright |
| 300 nm | ½ | crest with trough | Dark |
| 600 nm | 1 | crest with crest | Bright |
| 900 nm | 1½ | crest with trough | Dark |
| 1200 nm | 2 | crest with crest | Bright |

#### Misconception 1: "Each slit casts its own bright stripe"

A very narrow slit does not cast a sharp shadow-picture of itself. It acts as a wavelet source and spreads a broad glow across the screen.

Call the brightness from one slit alone $I_0$. With both slits open:

- Where the fields are in step, the amplitude doubles, so the brightness is $4I_0$.
- Where they are opposite, the amplitudes cancel, so the brightness is $0$.
- Averaged over many fringes, the brightness is $2I_0$, exactly the two slits' worth of energy.

Opening a second slit can make a spot **darker**. No energy is destroyed; it is delivered to the bright fringes instead.

#### Step B: Turn the path difference into a triangle

The screen is far away compared with $d$, so the two rays to P are very nearly parallel. For $d = 0.25$ mm and $L = 2$ m, their directions differ by only about $d/L \approx 0.0001$ rad.

Draw a line from $S_1$ that meets the lower ray at a right angle, at point Q. Beyond that line, both routes are essentially equal. The only extra piece is $S_2Q$.

**Figure 2: Close-up at the slits, angle exaggerated (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 330" width="70%" role="img">  
<title>Right triangle at the slits showing the extra path d sine theta</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<path d="M100 130 L336 20 M100 290 L336 180" />  
<path d="M100 130 V290" />  
<path d="M100 130 L161 261" />  
<path d="M100 290 L161 261" stroke-width="6" />  
<path d="M170 257 L166 248 L157 252" stroke-width="1" />  
<path d="M100 290 H230" stroke-dasharray="6 5" stroke-width="1" />  
<path d="M100 170 A40 40 0 0 0 117 166 M140 290 A40 40 0 0 0 136 273" />  
<path d="M165 305 L132 279" stroke-width="1" />  
</g>  
<g fill="currentColor" font-size="15" font-family="sans-serif">  
<text x="70" y="128">S₁</text>  
<text x="70" y="295">S₂</text>  
<text x="80" y="215">d</text>  
<text x="103" y="188">θ</text>  
<text x="146" y="283">θ</text>  
<text x="170" y="261">Q</text>  
<text x="338" y="24">to P</text>  
<text x="338" y="184">to P</text>  
<text x="130" y="320">S₂Q = extra path = d sin θ</text>  
</g>  
</svg>

**Why is the angle at $S_1$ also $\theta$?** The line $S_1Q$ is perpendicular to the ray, and the slit card is perpendicular to the central axis. Tilting both lines by 90° does not change the angle between them.

In triangle $S_1QS_2$ the hypotenuse is $d$ and the side opposite $\theta$ is the extra path:

$$
\Delta r = d\sin\theta
$$

#### Step C: State the fringe conditions

The phase difference is $\phi = 2\pi\,\Delta r/\lambda$. The fields reinforce when $\phi$ is a whole number of cycles and cancel when it is a half cycle more:

$$
\textbf{Bright: } d\sin\theta = m\lambda \qquad \textbf{Dark: } d\sin\theta = \left(m+\tfrac12\right)\lambda
$$

The central bright fringe is $m=0$. Going upward, the dark fringes are $m = 0, 1, 2, \dots$, so the **third** dark fringe has $m = 2$.

#### Step D: Convert angle to screen position

From Figure 1, $y = L\tan\theta$. This is measured from the midpoint between the slits.

When $\theta$ is small, $\sin\theta \approx \tan\theta \approx \theta$ (in radians). Then $y \approx L\sin\theta$, which gives

$$
y_{\text{bright}} \approx \frac{m\lambda L}{d} \qquad \Delta y = \frac{\lambda L}{d}
$$

Here $\Delta y$ is the **fringe spacing**: the distance from one bright fringe to the next. It does not depend on $m$, so the fringes are evenly spaced.

```mermaid
flowchart TD
    A["Check model: one wavelength, slits in step, L much larger than d, narrow slits"] --> B["Convert every length to metres"]
    B --> C{"Which fringe?"}
    C -->|Bright| D["sin θ = mλ / d"]
    C -->|Dark| E["sin θ = (m + 1/2)λ / d"]
    D --> F{"How large is the size of sin θ?"}
    E --> F
    F -->|"Above 1"| G["No such fringe exists"]
    F -->|"About 0.1 or less"| H["y ≈ L sin θ"]
    F -->|"Between 0.1 and 1"| I["θ = arcsin, then y = L tan θ"]
```

#### Complete Worked Example

**Problem.** A red laser with $\lambda = 633$ nm lights slits with $d = 0.250$ mm. The screen is at $L = 2.00$ m. Find the fringe spacing, the third bright fringe above center, and the first and third dark fringes above center.

**1. Convert units.** *Why: mixing nm, mm and m is the easiest way to be wrong by a factor of 1000.*  
$\lambda = 6.33\times10^{-7}$ m, $d = 2.50\times10^{-4}$ m.

**2. Test the angle.** *Why: this decides whether the simple linear formula is allowed.*  
$\sin\theta_3 = 3\lambda/d = 7.6\times10^{-3}$. This is far below 0.1, so it is allowed.

**3. Find the spacing.** *Why: every other position is a multiple of it.*

$$
\Delta y = \frac{\lambda L}{d} = \frac{(6.33\times10^{-7})(2.00)}{2.50\times10^{-4}} = 5.06\times10^{-3}\ \text{m} = 5.06\ \text{mm}
$$

**4. Check dimensions.** *Why: it catches an upside-down formula.* (m × m)/m = m. ✓

**5. Place the fringes.** *Why: bright fringes sit at whole multiples of $\Delta y$, dark ones at half-integer multiples.*

- Third bright ($m=3$): $3 \times 5.064 = 15.2$ mm
- First dark ($m=0$): $0.5 \times 5.064 = 2.53$ mm
- Third dark ($m=2$): $2.5 \times 5.064 = 12.7$ mm

The pattern below center is the mirror image.

#### How each parameter moves the fringes

This is the scaling skill from the start of the course: $\Delta y \propto \lambda$, $\propto L$, and $\propto 1/d$.

| Change from the worked example | New $\Delta y$ | Why |
| --- | --- | --- |
| Screen moved to $L = 4.00$ m | 10.1 mm | Same angles, longer lever arm |
| $d$ halved to 0.125 mm | 10.1 mm | Steeper angle needed to gain one $\lambda$ |
| Green laser, 532 nm | 4.26 mm | Less extra path needed per fringe |
| Whole setup under water, $n = 1.33$ | 3.81 mm | Frequency is unchanged, wavelength becomes $\lambda/n$ |
| Laser power doubled | 5.06 mm | Brighter, but geometry and $\lambda$ are unchanged |

#### Misconception 2: "Moving the slits closer packs the fringes closer"

It feels natural that shrinking the apparatus shrinks the pattern. But the first side fringe requires $d\sin\theta = \lambda$. The right side is fixed by the laser, so if $d$ goes **down**, $\sin\theta$ must go **up**. The fringes spread **apart**.

#### Runnable check: add the two waves yourself

This script uses the exact slit-to-point distances, with no parallel-ray or small-angle shortcut. Each wave is a phasor (an arrow of length 1 at angle $2\pi r/\lambda$), and the two arrows are added as vectors.

```python
import math

lam = 633e-9    # wavelength (m)
d   = 0.250e-3  # slit separation (m)
L   = 2.00      # slits to screen (m)

def brightness(y):
    r1 = math.hypot(L, y - d/2)   # sqrt(L^2 + (y - d/2)^2), top slit
    r2 = math.hypot(L, y + d/2)   # bottom slit
    p1 = 2*math.pi*r1/lam
    p2 = 2*math.pi*r2/lam
    ex = math.cos(p1) + math.cos(p2)
    ey = math.sin(p1) + math.sin(p2)
    return ex**2 + ey**2          # one slit alone would give 1

for n in range(7):
    y = n * lam * L / (2*d)       # steps of half a fringe spacing
    print(f"{n/2:3.1f}  {y*1000:6.3f} mm  {brightness(y):.3f}")
```

Expected output:

```plaintext
0.0   0.000 mm  4.000
0.5   2.532 mm  0.000
1.0   5.064 mm  4.000
1.5   7.596 mm  0.000
2.0  10.128 mm  4.000
2.5  12.660 mm  0.000
3.0  15.192 mm  4.000
```

The exact calculation lands on the predicted positions, alternating between $4I_0$ and zero.

---

### Faded Example

> [!question] Measure an unknown wavelength  
> A laser lights slits with $d = 0.300$ mm, and the screen is at $L = 1.50$ m. The distance from the 5th bright fringe below center to the 5th bright fringe above center is 26.6 mm. Fill in each blank.
>
> 1. *(Given)* Convert: $d = 3.00\times10^{-4}$ m. Measuring across many fringes reduces the fractional reading error.
> 2. Number of fringe spacings between $m=-5$ and $m=+5$: ____
> 3. Therefore $\Delta y$ = ____
> 4. Rearrange $\Delta y = \lambda L/d$: $\lambda$ = ____ = ____ nm
> 5. Check the small-angle condition for the 5th fringe: $\sin\theta_5 \approx$ ____
> 6. Position of the 2nd dark fringe above center: $m$ = ____, so $y$ = ____

> [!check]- Answer & Why  
> 2. **10.** Count the gaps from $-5$ to $+5$, not the 11 bright fringes.  
> 3. $26.6/10 =$ **2.66 mm**.  
> 4. $\lambda = \Delta y\,d/L = (2.66\times10^{-3})(3.00\times10^{-4})/1.50 = 5.32\times10^{-7}$ m = **532 nm** (green).  
> 5. $\sin\theta_5 = 5\lambda/d \approx$ **0.0089**, well below 0.1, so the linear formula is justified.  
> 6. $m =$ **1** (dark fringes start at $m=0$), so $y = 1.5 \times 2.66 =$ **3.99 mm**.

---

### Boundary Conditions & Failure Modes

| Requirement | What goes wrong without it |
| --- | --- |
| $L \gg d$ (screen far compared with slit spacing) | Rays are not nearly parallel, so $d\sin\theta$ is inaccurate. Use the two exact distances. |
| Small angle (for $\Delta y = \lambda L/d$ only) | Fringes are no longer evenly spaced. |
| Coherent slits | Two independent lasers drift in phase, the fringes shift too fast to see, and the screen averages to $2I_0$. |
| Matching polarization directions | Polarizers at 90° to each other over the two slits make the fields perpendicular. They cannot cancel, so the fringes vanish. |
| Single wavelength | White light gives a white center, then colored fringes that overlap and wash out. Red (longer $\lambda$) spreads more than blue. |
| Narrow slits | This model treats each slit as one line of wavelet sources. With wider slits, the fringes do not all keep equal brightness. |

#### Where the linear formula breaks

Small-angle accuracy, comparing $\tan\theta$ with $\sin\theta$:

| $\theta$ | $\sin\theta$ | $\tan\theta$ | Difference |
| --- | --- | --- | --- |
| 1° | 0.0175 | 0.0175 | 0.02% |
| 5° | 0.0872 | 0.0875 | 0.4% |
| 10° | 0.174 | 0.176 | 1.5% |
| 30° | 0.500 | 0.577 | 15% |

Now shrink the spacing to $d = 2.00$ µm, keeping 633 nm and $L = 2.00$ m. Since $|\sin\theta| \le 1$, we need $|m| \le d/\lambda = 3.16$. There are only **seven** bright directions: $m = 0, \pm1, \pm2, \pm3$.

| $m$ | $\theta$ | True $y = L\tan\theta$ | Linear formula $m\lambda L/d$ |
| --- | --- | --- | --- |
| 1 | 18.5° | 0.667 m | 0.633 m |
| 2 | 39.3° | 1.64 m | 1.27 m |
| 3 | 71.7° | 6.05 m | 1.90 m |

The condition $d\sin\theta = m\lambda$ still holds here, because $L \gg d$. Only the small-angle shortcut fails.

If $d < \lambda$, the only bright direction left is $m=0$.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted problem  
> A laser with $\lambda = 650$ nm lights slits with $d = 0.130$ mm. The screen is 2.60 m away.
>
> 1. Find the fringe spacing.
> 2. Where is the 4th dark fringe above center?
> 3. You swap lasers. The new 5th bright fringe lands where the old 4th bright fringe was. Find the new wavelength.
> 4. With either laser, you cover one slit. What happens to the brightness at a spot that was dark?

> [!check]- Answer & Why
>
> 1. $\Delta y = \lambda L/d = (6.50\times10^{-7})(2.60)/(1.30\times10^{-4}) = $ **13.0 mm**. The angles are about 0.005 rad per fringe, so the linear form is safe.
> 2. The 4th dark fringe has $m=3$, so $y = 3.5\times13.0 =$ **45.5 mm**.
> 3. Same position with the same $d$ and $L$ means the same path difference: $5\lambda' = 4(650\ \text{nm})$, so $\lambda' =$ **520 nm**. More fringes fit into the same distance, so the wavelength must be shorter.
> 4. It goes from 0 to $I_0$, **brighter**, and equal to one quarter of the old bright-fringe value. With one wave there is nothing to cancel it.

> [!question] Transfer: two radio antennas  
> Two vertical antennas 7.50 m apart broadcast in phase at 100 MHz with equal strength. A receiver moves far away, in the horizontal plane, on one side of the antenna line. Measure $\theta$ from the perpendicular bisector (the "straight ahead" direction).
>
> 1. In which directions is the signal strongest, and in which is it zero?
> 2. A straight road runs parallel to the antenna line, 1.00 km away. How far from the central point is the first strong spot to one side?

> [!check]- Answer & Why  
> The antennas play the role of the slits. First find $\lambda = c/f = (3.00\times10^8)/(1.00\times10^8) = 3.00$ m, so $\lambda/d = 0.400$.
>
> 1. **Strongest:** $\sin\theta = 0.4m$, giving $\theta = 0°, \pm23.6°, \pm53.1°$. **Zero:** $\sin\theta = 0.4(m+\tfrac12)$, giving $\theta = \pm11.5°, \pm36.9°, \pm90°$. At 90° you are along the antenna line, where the path difference is the full $d = 2.5\lambda$, a half-cycle mismatch.
> 2. $y = L\tan 23.6° = 1000 \times 0.436 =$ **436 m**. The shortcut $\lambda L/d$ gives 400 m, about 8% short, because $\sin\theta = 0.4$ is not small. $L \gg d$ still holds, so $d\sin\theta$ itself is fine.

---

### Retention Anchors

**Decision triggers**

- "Two sources, same frequency, locked in step" → compare path lengths in units of $\lambda$.
- "Far screen or far receiver" → $\Delta r = d\sin\theta$.
- "Small angle" → $\Delta y = \lambda L/d$. Otherwise use $\arcsin$, then $L\tan\theta$.

**Invariants**

- Whole number of wavelengths → bright. Half-integer number → dark (for sources in phase).
- Spacing grows with $\lambda$ and $L$, and **shrinks** as $d$ grows.
- Interference moves energy around the screen. It does not create or destroy it.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Two slits, two stripes" | Each narrow slit spreads widely; together they make many fringes. |
| "Closer slits, closer fringes" | Smaller $d$ means larger angles. |
| Third dark fringe uses $m=3$ | It uses $m=2$. |
| Counting bright fringes instead of gaps | $N$ bright fringes in a row span $N-1$ spacings. |
| Using $\lambda L/d$ everywhere | First check that $\sin\theta$ is small. |

**One-line memory:** *extra path $d\sin\theta$, counted in wavelengths, decides bright or dark.*
