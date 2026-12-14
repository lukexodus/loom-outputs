## Single-Slit Diffraction

### Advance Organizer

In the double-slit unit, **two very narrow slits separated by $d$ gave bright fringes where $d\sin\theta = m\lambda$**. Each slit was treated as a single point source.

A real slit has a width. This unit asks what **one** opening of width $a$ does to a wave. The answer tells you how much any wave spreads after squeezing through a gap.

| Term | Plain meaning |
| --- | --- |
| **Aperture** | The opening the wave passes through |
| **Diffraction** | Spreading of a wave after passing an opening or edge |
| **Wavelet** | A small circular wave sent out by one point of a wavefront (Huygens' idea) |
| **Maximum / minimum** | A brightest spot / a dimmest (here, fully dark) spot |

> [!question] Entry Prediction  
> A red laser ($\lambda = 650$ nm) passes through a vertical slit $0.10$ mm wide and hits a wall $2.0$ m away.
>
> 1. Is the central bright patch about $0.1$ mm, $1$ mm, or $3$ cm wide?
> 2. You narrow the slit to $0.050$ mm. Does the patch become half as wide, stay the same, or become twice as wide?

> [!check]- Answer & Why
>
> 1. About **$2.6$ cm**, which is 260 times wider than the slit. The light does not simply cast a slit-shaped stripe.
> 2. **Twice as wide.** Squeezing the opening makes the wave spread *more*. The rest of this unit shows why.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — slowly close the slit

Here is the central bright band for the same laser and wall:

| Slit width $a$ | Central band width on wall |
| --- | --- |
| $0.40$ mm | $6.5$ mm |
| $0.20$ mm | $13$ mm |
| $0.10$ mm | $26$ mm |
| $0.050$ mm | $52$ mm |

Each time $a$ is halved, the band doubles. On both sides of it you also see dark gaps and much fainter bright bands. (If you try this with a laser pointer, never aim it at anyone's eyes.)

#### Step 2: Representational — wavelets across the aperture

A flat wavefront arrives head-on, so **every point across the slit starts in phase**. By Huygens' idea, each of those points sends out its own wavelet. The screen shows the sum of all of them.

Pick a direction at angle $\theta$ from straight ahead. The screen is very far away, so the paths from all slit points to one screen spot are nearly parallel.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%" role="img" aria-label="Slit geometry and path difference (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Slit geometry and path difference (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" opacity="0.45">  
<line x1="45" y1="60" x2="45" y2="260" />  
<line x1="75" y1="60" x2="75" y2="260" />  
<line x1="105" y1="60" x2="105" y2="260" />  
</g>  
<g stroke="currentColor" stroke-width="6">  
<line x1="150" y1="25" x2="150" y2="80" />  
<line x1="150" y1="240" x2="150" y2="290" />  
</g>  
<g stroke="`#e8590c`" stroke-width="2.5" fill="none">  
<line x1="150" y1="80" x2="304" y2="8" />  
<line x1="150" y1="160" x2="350" y2="67" />  
</g>  
<g stroke="`#1c7ed6`" stroke-width="2" stroke-dasharray="6 4" fill="none">  
<line x1="150" y1="120" x2="330" y2="36" />  
<line x1="150" y1="200" x2="368" y2="98" />  
</g>  
<line x1="150" y1="80" x2="180.7" y2="145.7" stroke="currentColor" stroke-width="1.5" stroke-dasharray="3 3" />  
<line x1="150" y1="160" x2="180.7" y2="145.7" stroke="`#2f9e44`" stroke-width="5" />  
<line x1="150" y1="160" x2="330" y2="160" stroke="currentColor" stroke-dasharray="4 4" opacity="0.6" />  
<path d="M 220 160 A 70 70 0 0 0 213.4 130.4" fill="none" stroke="currentColor" />  
<text x="226" y="148" fill="currentColor">θ</text>  
<line x1="132" y1="80" x2="132" y2="240" stroke="currentColor" />  
<line x1="127" y1="80" x2="137" y2="80" stroke="currentColor" />  
<line x1="127" y1="240" x2="137" y2="240" stroke="currentColor" />  
<text x="118" y="178" fill="currentColor">a</text>  
<line x1="168" y1="155" x2="215" y2="210" stroke="`#2f9e44`" />  
<text x="220" y="215" fill="currentColor">extra path = (a/2) sin θ</text>  
<text x="220" y="235" fill="currentColor">orange pair: top point and middle point</text>  
<text x="220" y="255" fill="currentColor">blue pair: same spacing, a/2 apart</text>  
<text x="20" y="280" fill="currentColor">incoming wave</text>  
<text x="380" y="50" fill="currentColor">to far screen →</text>  
</svg>

A point a distance $s$ below the top edge travels an extra $s\sin\theta$. Its **phase lag** (how far its arrow is rotated) is $2\pi s\sin\theta/\lambda$.

#### Pair the wavelets

Choose the angle where $a\sin\theta = \lambda$. Pair the top point with the middle point. They are $a/2$ apart, so their path difference is $(a/2)\sin\theta = \lambda/2$. They cancel.

Slide both points down together. **Every** point in the top half has a cancelling partner in the bottom half. The whole slit adds to zero: **dark**.

> [!question] Faded Step: the next dark  
> Now let $a\sin\theta = 2\lambda$. Into how many equal strips should you cut the slit so that neighbouring strips cancel? Show the path difference.

> [!check]- Answer & Why  
> **Four strips.** Partners sit $a/4$ apart, so the path difference is $(a/4)\sin\theta = \lambda/2$. Strip 1 cancels strip 2, and strip 3 cancels strip 4. Cutting into only two strips would give partners a path difference of $\lambda$, which shows no cancellation.

#### Chain the arrows

Refresher: **a phasor is an arrow whose length is a wave's amplitude and whose angle is its phase, and same-frequency waves add tip to tail.**

Cut the slit into many tiny pieces, each giving a tiny arrow. Each arrow is turned slightly from the one before, so the chain bends into a circular arc. The total turn from one edge to the other is $\Phi = 2\pi a\sin\theta/\lambda$. The arc's length never changes. Only its curl does.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 215" width="100%" role="img" aria-label="Phasor chains curling up as the angle grows (svg_diagram)" font-family="sans-serif" font-size="13" text-anchor="middle">  
<title>Phasor chains curling up as the angle grows (svg_diagram)</title>  
<text x="320" y="20" fill="currentColor">Orange = chain of wavelet arrows. Blue = their total.</text>  
<line x1="30" y1="130" x2="130" y2="130" stroke="`#e8590c`" stroke-width="6" />  
<line x1="30" y1="130" x2="128" y2="130" stroke="`#1c7ed6`" stroke-width="2.5" />  
<polygon points="134,130 123,125 123,135" fill="`#1c7ed6`" />  
<path d="M 240 130 A 31.8 31.8 0 0 0 240 66.3" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<line x1="240" y1="130" x2="240" y2="70" stroke="`#1c7ed6`" stroke-width="2.5" />  
<polygon points="240,66 235,76 245,76" fill="`#1c7ed6`" />  
<circle cx="400" cy="114.1" r="15.9" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<circle cx="400" cy="130" r="4.5" fill="`#1c7ed6`" />  
<circle cx="560" cy="119.4" r="10.6" fill="none" stroke="`#e8590c`" stroke-width="4" />  
<line x1="560" y1="130" x2="560" y2="113" stroke="`#1c7ed6`" stroke-width="2.5" />  
<polygon points="560,108.8 556,116 564,116" fill="`#1c7ed6`" />  
<g fill="currentColor">  
<text x="80" y="160">Φ = 0</text>  
<text x="80" y="180">straight line</text>  
<text x="80" y="200">I/I₀ = 1</text>  
<text x="240" y="160">Φ = π</text>  
<text x="240" y="180">half circle</text>  
<text x="240" y="200">I/I₀ = 0.41</text>  
<text x="400" y="160">Φ = 2π</text>  
<text x="400" y="180">closed circle</text>  
<text x="400" y="200">I/I₀ = 0</text>  
<text x="560" y="160">Φ = 3π</text>  
<text x="560" y="180">one and a half turns</text>  
<text x="560" y="200">I/I₀ = 0.045</text>  
</g>  
</svg>

Intensity goes as the **square** of the total arrow's length. $I_0$ is the intensity at the center. For the half circle, the arc length $E_0$ equals $\pi R$, so the total arrow is $2R = 2E_0/\pi$, and $I/I_0 = (2/\pi)^2 \approx 0.41$.

#### Run the experiment

This script adds 1000 wavelet arrows using their horizontal and vertical components.

```python
import math

def brightness(x, pieces=1000):      # x = a*sin(theta)/wavelength
    east = 0.0
    north = 0.0
    for i in range(pieces):
        fraction = (i + 0.5) / pieces          # how far across the slit
        angle = 2 * math.pi * x * fraction     # this wavelet's phase
        east += math.cos(angle) / pieces
        north += math.sin(angle) / pieces
    return east**2 + north**2                  # equals 1 at the center

for x in [0, 0.5, 1, 1.5, 2, 2.5, 3]:
    print(f"x = {x:3.1f}   I/I0 = {brightness(x):.4f}")
```

> [!question] Predict before running  
> At which values of `x` will the output be zero?

> [!check]- Answer & Why  
> At $x = 1, 2, 3$. The output is `1.0000, 0.4053, 0.0000, 0.0450, 0.0000, 0.0162, 0.0000`. A whole number of wavelengths across the slit means a whole number of turns, so the arrow chain ends where it started. $x = 0$ has no turning at all, so it is the brightest.

#### Step 3: Abstract — the two rules

**Dark directions** (far screen, one slit):

$$
a\sin\theta = m\lambda,\qquad m = \pm1, \pm2, \pm3, \dots
$$

**Central maximum width** is the distance between the two $m = \pm 1$ darks. On a screen at distance $L$, each sits $y_1 = L\tan\theta_1$ from the center. When $\theta$ is small, $\tan\theta \approx \sin\theta = \lambda/a$, so:

$$
w = 2y_1 \approx \frac{2\lambda L}{a}
$$

Units check: m × m ÷ m = m.

#### Worked Example

**Find $w$ for $a = 0.10$ mm, $\lambda = 650$ nm, $L = 2.0$ m.**

1. **Convert to metres**, so the units cancel: $a = 1.0\times10^{-4}$ m and $\lambda = 6.50\times10^{-7}$ m.
2. **Locate the first dark**, because it marks the edge of the central band: $\sin\theta_1 = \lambda/a = 6.5\times10^{-3}$.
3. **Check the angle is small:** $0.0065$ rad is about $0.37^\circ$, so $\tan\theta_1 \approx \sin\theta_1$.
4. **Find one half-width:** $y_1 = (2.0)(6.5\times10^{-3}) = 0.013$ m.
5. **Double it**, because there is a first dark on each side: $w = 26$ mm.

> [!question] Faded Example  
> A green laser ($532$ nm) passes through an $a = 0.080$ mm slit to a screen $1.5$ m away. Find the distance from the center to the **second** dark.
>
> 1. $\sin\theta_2 = \underline{\qquad}$
> 2. Small angle, so $y_2 \approx \underline{\qquad}$
> 3. How does $y_2$ compare with the central width $w$?

> [!check]- Answer & Why
>
> 1. $\sin\theta_2 = 2\lambda/a = 0.0133$. The second dark needs two full turns of the arrow chain.
> 2. $y_2 \approx (1.5)(0.0133) = 0.020$ m, or $20$ mm.
> 3. They are equal. $w = 2y_1$, and for small angles $y_2 = 2y_1$.

### First-Principles Mechanism & Misconceptions

#### Why narrowing spreads the light

```mermaid
flowchart TD
  A["Slit width a gets smaller"] --> B["At a given angle, edge-to-edge path difference is smaller"]
  B --> C["Arrow chain curls less"]
  C --> D["A larger angle is needed to close the circle"]
  D --> E["First dark moves outward"]
  E --> F["Central maximum gets wider"]
```

Darkness requires the wavelets to disagree in phase. Disagreement comes from path differences, and a narrow slit can only produce large ones at large angles.

#### Misconception 1: "$a\sin\theta = m\lambda$ marks bright fringes, as in the double slit"

> [!question] Predict  
> At $a\sin\theta = \lambda$, the wavelets from the **two edges** differ by exactly one wavelength, so they are in phase. Is that spot bright?

> [!check]- Answer & Why  
> **Predicted by the misconception:** bright.  
> **Refute:** it is completely dark. The two edges are only two of the continuous set of sources. All the others have phases spread evenly from $0$ to $2\pi$, so the arrows form a closed circle.  
> **Repair:** $d\sin\theta$ compares **two sources**. $a\sin\theta$ measures the **spread of phases across many sources**. A spread of whole turns cancels.

**Why $m = 0$ is excluded:** at $\theta = 0$ the spread is zero, not a full turn. All arrows line up, giving the brightest spot.

#### Misconception 2: "A narrower slit gives a narrower pattern"

This is true for thrown paint or other straight-line particles, as long as spreading is ignored. It fails for waves.

> [!question] Predict  
> You halve $a$. What happens to the central band's width, and to its brightness at the center?

> [!check]- Answer & Why  
> **Width doubles**, because $w \approx 2\lambda L/a$.  
> **Center intensity falls to one quarter.** Half as many wavelet sources give half the amplitude, and intensity is amplitude squared. This agrees with energy conservation: half the power gets through and spreads over twice the width.

#### Where this model applies and where it breaks

| Condition | If it fails |
| --- | --- |
| **Far field:** $L \gg a^2/\lambda$ | Paths are not nearly parallel, and the pattern has a different shape |
| Single wavelength, coherent wave | Different colors put darks in different places, blurring them |
| Wave arrives head-on | The slit points do not start in phase, so the pattern shifts |
| Slit much longer than it is wide | Spreading in the second direction also matters |
| $a \ge \lambda$ for any dark to exist | $\sin\theta$ would need to exceed 1, so there is no dark |

The far-field test comes from geometry. From a point straight ahead, the slit's edge is farther than its middle by about $a^2/(8L)$. This must be tiny compared with $\lambda$. For $a = 5$ mm and $L = 2$ m, it is about $2.4\lambda$, so the rules above do **not** apply.

When $a$ is close to $\lambda$, this simple wavelet model also becomes only approximate, because the slit's edges affect the wave.

### Contrasting Cases

All rows use a distant screen.

| Case | Setup | Result | What it isolates |
| --- | --- | --- | --- |
| Baseline | $650$ nm, $a = 0.10$ mm, $L = 2$ m | $w = 26$ mm | Reference |
| Shorter wavelength | $450$ nm, same slit and screen | $w = 18$ mm | $w \propto \lambda$, so blue spreads less than red |
| Very narrow | $650$ nm, $a = 0.50$ µm | No dark at any angle | $a < \lambda$, so the central maximum fills the whole forward side |
| **Non-example** | Two very narrow slits, $d = 0.10$ mm | $d\sin\theta = m\lambda$ is **bright** | Two sources, so the single-slit dark rule does not apply |

Also compare the side bands with the center. For small angles, each side band is $\lambda L/a$ wide, **half** the central width. The first side band reaches only about $4.5\%$ of $I_0$. At $a\sin\theta \approx 1.5\lambda$, two thirds of the slit cancels itself and only one third is left partly uncancelled.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without quoting the formula first, explain why one slit produces darkness at certain angles. Then derive the first dark condition.

> [!check]- Answer & Why  
> Each point across the slit is a wavelet source, and all start in phase. At angle $\theta$, their paths differ, so their phases differ. Pair points $a/2$ apart. Every pair cancels when $(a/2)\sin\theta = \lambda/2$, which gives $a\sin\theta = \lambda$.

> [!question] 2. Discrimination  
> Setup X has two very narrow slits with $d = 0.10$ mm. Setup Y has one slit with $a = 0.10$ mm. Both use $650$ nm light. What does each show where $\sin\theta = 6.5\times10^{-3}$? What about $\theta = 0$?

> [!check]- Answer & Why  
> Here the length times $\sin\theta$ equals $\lambda$. **X is bright** (first-order fringe), because its two waves are in phase. **Y is dark**, because its phases cover one full turn. At $\theta = 0$, both are bright since all path differences vanish.

> [!question] 3. Novel transfer  
> Microwaves with $\lambda = 3.0$ cm pass through a $7.5$ cm gap in a metal sheet. A detector moves along a straight line $1.5$ m beyond the gap. Find all dark angles and the central width on that line. Can you use $w \approx 2\lambda L/a$?

> [!check]- Answer & Why  
> $\sin\theta = m\lambda/a = 0.40m$. So $m = \pm1$ gives $\pm23.6^\circ$, and $m = \pm2$ gives $\pm53.1^\circ$. $m = 3$ would need $\sin\theta = 1.2$, which is impossible.  
> Far-field check: $a^2/\lambda \approx 0.19$ m, well under $1.5$ m.  
> Width: $w = 2(1.5)\tan 23.6^\circ \approx 1.31$ m. The shortcut gives $1.20$ m, about 8% low, because this angle is not very small. Use the tangent.

> [!question] 4. Spiral link: refraction  
> The whole baseline apparatus ($w = 26$ mm) is placed under water, with refractive index $n = 1.33$. What is the new central width, and why?

> [!check]- Answer & Why  
> About **$20$ mm**. Frequency stays fixed while the wave slows, so the wavelength becomes $\lambda/n \approx 489$ nm. Shorter wavelets reach a full turn of phase at a smaller angle, so $w$ shrinks by the factor $1.33$.

### Retention Anchors

**Primitives**

- Every point across the aperture is an in-phase wavelet source.
- Phase spread across the slit: $\Phi = 2\pi a\sin\theta/\lambda$.
- Dark: $a\sin\theta = m\lambda$, with $m \ne 0$.
- Central width: $w \approx 2\lambda L/a$ (far field, small angle).

**Causal edges**

- Path difference → phase spread → arrow chain curls → total amplitude changes.
- Chain closes after whole turns → dark.
- Smaller $a$ or larger $\lambda$ → wider spreading.

**Refuted misconceptions**

- "$a\sin\theta = m\lambda$ is bright." It is dark for one slit.
- "Narrower slit, narrower pattern." The pattern gets wider and dimmer.

**Boundary:** these results describe the far-field pattern only, and $m = 0$ is the bright center.
