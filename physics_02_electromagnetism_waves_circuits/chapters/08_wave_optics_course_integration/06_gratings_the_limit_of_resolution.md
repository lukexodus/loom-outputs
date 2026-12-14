## Gratings & the Limit of Resolution

### Advance Organizer

**Where you are.** This is the second-to-last unit of wave optics. Every result in this chapter comes from one idea: waves add, and the sum depends on the **path difference** between them (how much farther one wave travels than another).

**Two facts you already own:**

- **Young's double slit (ch08.it03):** two narrow slits a distance $d$ apart give bright fringes where $d\sin\theta = m\lambda$, with $m = 0, 1, 2, \dots$ Here $\theta$ is the angle measured from straight ahead.
- **Single-slit diffraction (ch08.it05):** one slit of width $a$ gives dark spots where $a\sin\theta = m\lambda$ (with $m = 1, 2, \dots$) and a wide bright central maximum between the first two.

**Two problems this unit solves:**

1. What happens when the screen has thousands of slits instead of two? This is the physics of the rainbow on a DVD.
2. When light must pass through an opening such as your pupil or a telescope, how close can two distant sources be before they blur into one?

**New terms,** each defined where it first appears: *principal maximum*, *order*, *envelope*, *aperture*, *Rayleigh criterion*.

---

> [!question] Entry Prediction  
> A green laser ($\lambda = 532$ nm) shines through a card with **2 slits** spaced $0.10$ mm apart. You note where the bright spots land on a far wall. You then swap in a card with **1000 slits**, still spaced $0.10$ mm apart, same laser and same wall. Which happens to the bright spots?
>
> (a) They move farther apart. (b) They move closer together. (c) They stay at the same angles but change in sharpness and brightness. (d) They disappear, because the slits now crowd each other.
>
> Commit to one choice, with a one-sentence reason, before opening the answer.

> [!check]- Answer & Why  
> **(c).** The condition for a bright spot compares light from *neighbouring* slits: their path difference must be a whole number of wavelengths. That condition involves only the spacing $d$ and the wavelength $\lambda$. It does not contain the number of slits. Adding slits does not change where waves line up. It changes how sharply the pattern is defined away from those angles, as the next section shows.

---

### Concrete-to-Abstract Model

#### Step 1: Concrete case, a DVD's rainbow

A DVD stores data along a spiral groove whose turns are $d = 0.74\ \mu\text{m} = 740$ nm apart. Over a small patch the turns look like parallel straight lines. A surface with many equally spaced lines that each scatter light is a **grating**. Light scattered from neighbouring lines interferes just as light from neighbouring slits does.

Each bright direction is a **principal maximum** (a strong, sharp bright line). Its label $m$ is its **order**. Order $m = 0$ goes straight ahead, and $m = \pm1$ are the first pair on either side.

Shine light at the disc head-on and use $\sin\theta = m\lambda/d$ with $m = 1$:

| Colour | $\lambda$ (nm) | $\sin\theta = \lambda/740$ | $\theta$ |
| --- | --- | --- | --- |
| Violet | 400 | 0.541 | 32.7° |
| Green | 550 | 0.743 | 48.0° |
| Red | 650 | 0.878 | 61.4° |

Because $\sin\theta$ grows with $\lambda$, each colour leaves at its own angle, and white light fans into a rainbow. A prism bends violet the most. A grating bends **red** the most.

No second order exists. Even for violet, $2\lambda/d = 800/740 > 1$, and a sine cannot exceed 1. So a disc shows one clean rainbow band per side.

#### Step 2: Representational, why $N$ slits make the same angles but sharper lines

Take the first slit and its neighbour. If their path difference is $d\sin\theta = m\lambda$, their waves arrive in step. The second and third slits have the same path difference, so they arrive in step too. The condition therefore puts **all $N$ waves** in step at once. $N$ never enters the equation:

$$
d\sin\theta = m\lambda \qquad (m = 0, \pm1, \pm2, \dots)
$$

Now slide slightly away from a principal maximum. Each wave falls a little further out of step with its neighbour. Picture each wave as an arrow (a phasor, from the unit on adding sinusoids as vectors). At the maximum, $N$ equal arrows point the same way and the total has length $N$. Slightly off the peak, each arrow is turned a bit more than the last. When the extra turn per slit reaches $360°/N$, the $N$ arrows close into a loop like a regular polygon, and the total is **zero**. More slits means a smaller extra turn is enough to kill the light, so the peak is narrower.

| Slits $N$ | Dark points between neighbouring bright lines | Weak bumps between them | Peak intensity vs one slit | Line width vs line spacing |
| --- | --- | --- | --- | --- |
| 2 | 1 | 0 | $4\times$ | about $1/2$ |
| 5 | 4 | 3 | $25\times$ | about $1/5$ |
| 1000 | 999 | 998 | $10^6\times$ | about $1/1000$ |

The **positions** of the bright lines are identical in every row. Amplitude adds up to $N$ times one slit's amplitude, so intensity scales as $N^2$. The width in $\sin\theta$ is about $\lambda/(Nd)$.

---

#### Step 3: Abstract structure, the single-slit envelope

Real slits have width $a$, so each slit sends light into the single-slit bump you know from the last unit. The multi-slit lines can be no brighter than that bump allows at their angle. The bump acts as an **envelope**, an outline curve that caps the heights of the lines under it.

```mermaid
flowchart TD
  A["Light of wavelength λ hits N slits (spacing d, width a)"]
  A --> B["Between-slit factor: where do all N slit waves arrive in step?"]
  A --> C["Within-slit factor: how much light does one slit send to angle θ?"]
  B --> D["Principal maxima at d sinθ = mλ (set by d and λ only)"]
  B --> E["Sharpness: line width about 1/N, peak intensity about N²"]
  C --> F["Envelope: single-slit bump, zeros at a sinθ = nλ"]
  D --> G["Observed pattern: bright lines at the D angles, heights capped by the envelope"]
  E --> G
  F --> G
  D --> H["Missing order where a line lands on an envelope zero: m = (d/a)·n"]
  F --> H
```

**Missing orders.** Suppose a principal maximum $d\sin\theta = m\lambda$ lands exactly on an envelope zero $a\sin\theta = n\lambda$. Dividing the two equations gives $m = n\,(d/a)$. The line is then **missing**: the geometry says "bright" but each slit sends no light that way. For $d = 2a$, orders $m = 2, 4, 6, \dots$ vanish. For $d = 3a$, orders $3, 6, \dots$ vanish.

If $a \ll \lambda$, the envelope is very wide and nearly flat, so all orders look about equally bright. That is the Young's double-slit situation you met earlier.

---

#### Step 4: Resolution, the same blur applied to two sources

An **aperture** is any opening that limits a beam: a slit, your pupil, a telescope's mirror. Light from a distant point source passing through an aperture does not focus to a perfect point. It spreads into a small bump, the same diffraction you saw for a slit. Two sources make two bumps. Two headlights are separate sources with no fixed phase relation (they are not coherent), so their bumps add as *intensities*.

The **Rayleigh criterion** is a rule for "just resolved": the centre of one bump sits on the first dark point of the other.

- Slit of width $a$: $\theta_{\min} = \lambda/a$ (this is the first dark condition $a\sin\theta = \lambda$ at small angle).
- Round aperture of diameter $D$: $\theta_{\min} = 1.22\,\lambda/D$. The 1.22 comes from circular geometry, and we take it as given.

Smaller $\theta_{\min}$ means finer detail can be separated. Two things help: a **larger** aperture or a **shorter** wavelength.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 270" role="img" aria-label="Rayleigh criterion for a slit (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Rayleigh criterion for a slit (svg_diagram)</title>  
<line x1="40" y1="200" x2="500" y2="200" stroke="currentColor" stroke-width="1" />  
<line x1="200" y1="45" x2="200" y2="206" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 4" />  
<line x1="340" y1="45" x2="340" y2="206" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 4" />  
<polyline fill="none" stroke="`#2563eb`" stroke-width="2" points="60,200 77.5,197.1 95,186.5 112.5,166.8 130,139.2 147.5,107.8 165,78.4 182.5,57.6 200,50 217.5,57.6 235,78.4 252.5,107.8 270,139.2 287.5,166.8 305,186.5 322.5,197.1 340,200" />  
<polyline fill="none" stroke="`#ea580c`" stroke-width="2" points="200,200 217.5,197.1 235,186.5 252.5,166.8 270,139.2 287.5,107.8 305,78.4 322.5,57.6 340,50 357.5,57.6 375,78.4 392.5,107.8 410,139.2 427.5,166.8 445,186.5 462.5,197.1 480,200" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="6 4" points="200,50 217.5,54.7 235,64.9 252.5,74.5 270,78.4 287.5,74.5 305,64.9 322.5,54.7 340,50" />  
<text x="200" y="38" text-anchor="middle" font-size="13" fill="`#2563eb`">Source 1</text>  
<text x="340" y="38" text-anchor="middle" font-size="13" fill="`#ea580c`">Source 2</text>  
<text x="270" y="108" text-anchor="middle" font-size="12" fill="currentColor">sum dips to about 81%</text>  
<text x="200" y="218" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="270" y="218" text-anchor="middle" font-size="12" fill="currentColor">0.5</text>  
<text x="340" y="218" text-anchor="middle" font-size="12" fill="currentColor">1</text>  
<text x="270" y="238" text-anchor="middle" font-size="12" fill="currentColor">angle from straight ahead, in units of λ/a</text>  
<text x="270" y="258" text-anchor="middle" font-size="12" fill="currentColor">Source 2's peak sits on Source 1's first dark point (slit case, side lobes under 5% omitted)</text>  
</svg>

**Boundary conditions.**

- $1.22\lambda/D$ is a **convention** for diffraction-limited round apertures. It is not a cliff. At exactly this separation the blend still has a visible dip, and slightly closer pairs can sometimes be told apart.
- Real eyes and telescopes also suffer lens imperfections, air turbulence and detector pixel size, which make the practical limit worse.
- Methods that beat the convention exist, but they use extra knowledge about the sources, not magnification.
- A grating narrows its lines with $N$, so it can separate two close wavelengths by the same "peak on the other's first dark point" logic.
- $d\sin\theta = m\lambda$ as written assumes light arrives head-on and the screen is far away (or a lens collects parallel rays).

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: a grating with a single-slit envelope

**Problem.** A grating has 500 lines per mm and slits of width $a = 1.0\ \mu$m. Red light of $\lambda = 600$ nm hits it head-on. Find every visible bright order, its angle, and its brightness relative to the central line.

**Step 1: spacing.** "Lines per mm" is a count, so the spacing is its reciprocal: $d = \dfrac{1}{500}$ mm $= 0.0020$ mm $= 2.0\ \mu$m.

**Step 2: principal maxima.** From $d\sin\theta = m\lambda$:

$$
\sin\theta = \frac{m(0.60\ \mu\text{m})}{2.0\ \mu\text{m}} = 0.30\,m
$$

A sine cannot exceed 1, so $m \le 3$ (equivalently $m_{\max} = \lfloor d/\lambda \rfloor = \lfloor 3.33 \rfloor = 3$). The angles are $17.5°$, $36.9°$ and $64.2°$ for $m = 1, 2, 3$. These are equal steps in $\sin\theta$, not in $\theta$. Young's small-angle shortcut fails at these large angles.

**Step 3: envelope zeros.** $a\sin\theta = n\lambda$ gives $\sin\theta = 0.60\,n$. The first zero, $n=1$ at $\sin\theta = 0.60$, is exactly where $m = 2$ sits. Equivalently, $d/a = 2$, so even orders are missing.

**Step 4: brightness.** Take the single-slit bump as the given curve $\left(\dfrac{\sin\beta}{\beta}\right)^2$ with $\beta = \dfrac{\pi a\sin\theta}{\lambda}$. (Check: $\beta=\pi$ gives $a\sin\theta=\lambda$, the first dark point.) Every principal maximum has the same underlying multi-slit height, so only the envelope factor differs:

| Order $m$ | $\sin\theta$ | $\theta$ | $\beta$ | Envelope factor | Verdict |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0° | 0 | 1 | brightest |
| ±1 | 0.30 | 17.5° | $\pi/2$ | 0.405 | visible |
| ±2 | 0.60 | 36.9° | $\pi$ | 0 | **missing** |
| ±3 | 0.90 | 64.2° | $3\pi/2$ | 0.045 | faint but visible |

**Result:** five bright lines, at $0$, $\pm17.5°$ and $\pm64.2°$, with relative brightness $1 : 0.41 : 0.045$.

**Runnable check.** This script repeats the same steps:

```python
import math

lam = 600e-9   # wavelength, m
d   = 2.0e-6   # slit spacing, m (500 lines/mm)
a   = 1.0e-6   # slit width, m

m = 0
while m * lam / d <= 1:                  # an order exists only if sin(theta) <= 1
    s = m * lam / d                      # sin(theta) from d sin(theta) = m lambda
    beta = math.pi * a * s / lam
    env = 1.0 if beta == 0 else (math.sin(beta) / beta) ** 2
    print(f"m={m}  theta={math.degrees(math.asin(s)):5.1f} deg  envelope={env:.3f}")
    m += 1
```

It prints four lines: $m=0$ (0.0°, 1.000), $m=1$ (17.5°, 0.405), $m=2$ (36.9°, 0.000) and $m=3$ (64.2°, 0.045).

---

#### Faded Example A

> [!question]  
> A grating has slit spacing $d = 3.0\ \mu$m and slit width $a = 1.0\ \mu$m. Green light of $\lambda = 550$ nm hits it head-on.
>
> **Step 1 (given):** $d/\lambda = 5.45$, so orders up to $m = 5$ can exist.
>
> **Your steps:** (2) Which orders are missing, and why? (3) List the bright orders that appear. (4) Find the angle of the $m = 4$ line.

> [!check]- Answer & Why  
> **(2)** Dividing the two conditions gives $m = n\,d/a = 3n$. The envelope zero $n=1$ lands on $m=3$, so $m = \pm3$ are missing. The next one, $m=6$, does not exist because $6 > 5.45$.
>
> **(3)** Visible orders: $m = 0, \pm1, \pm2, \pm4, \pm5$, which is 9 bright lines.
>
> **(4)** $\sin\theta = \dfrac{4(0.55)}{3.0} = 0.733$, so $\theta \approx 47.2°$. For $m=5$, $\sin\theta = 0.917$ and $\theta \approx 66.4°$.
>
> The reason to use $\sin\theta$ and not the small-angle shortcut: these angles are large, so $\theta \ne \sin\theta$.

---

#### Worked Example B: two headlights and the eye

**Problem.** Two headlights are $s = 1.5$ m apart. Treat the eye as a diffraction-limited round aperture with pupil $D = 4.0$ mm, and use $\lambda = 550$ nm. Beyond what distance $L$ do they merge into one blob?

**Step 1: criterion.** They are just resolved when their angular separation equals $\theta_{\min}$. Farther away, the angle is smaller than $\theta_{\min}$ and the blurs overlap.

**Step 2: minimum angle.**

$$
\theta_{\min} = \frac{1.22\,\lambda}{D} = \frac{1.22\,(550\times10^{-9})}{4.0\times10^{-3}} = 1.68\times10^{-4}\ \text{rad}
$$

**Step 3: turn angle into distance.** A radian is arc length over radius, so for small angles $\theta = s/L$:

$$
L = \frac{s}{\theta_{\min}} = \frac{1.5}{1.68\times10^{-4}} \approx 8.9\times10^{3}\ \text{m} \approx 8.9\ \text{km}
$$

**Step 4: interpret.** This is a best-case number. A real eye typically resolves about 1 arcminute ($2.9\times10^{-4}$ rad), which gives $L \approx 5$ km. The diffraction formula sets a floor that real eyes can only match or miss.

#### Faded Example B

> [!question]  
> A telescope has mirror diameter $D = 0.10$ m. You observe at $\lambda = 550$ nm. Two stars are $3.0\times10^{-6}$ rad apart.
>
> **Step 1 (given):** $\theta_{\min} = 1.22\lambda/D$.
>
> **Your steps:** (2) Compute $\theta_{\min}$ and decide whether the stars are resolved. (3) A friend says "use a 500× eyepiece." Would that change your answer? (4) What mirror diameter would just resolve them?

> [!check]- Answer & Why  
> **(2)** $\theta_{\min} = 1.22(5.5\times10^{-7})/0.10 = 6.7\times10^{-6}$ rad. The stars are $3.0\times10^{-6}$ rad apart, which is smaller, so they are **not** resolved.
>
> **(3)** No. The blur width is fixed by diffraction at the mirror, before any eyepiece. An eyepiece enlarges the blur along with everything else, so the two overlapping blobs are just bigger blobs.
>
> **(4)** $D = \dfrac{1.22\lambda}{\theta} = \dfrac{6.7\times10^{-7}}{3.0\times10^{-6}} \approx 0.22$ m. You need a mirror about 2.2 times wider.

---

#### Misconception Repair

**Misconception 1: "Adding more slits moves the principal maxima."**  
*Why it feels true:* going from 2 slits to 1000 changes the picture dramatically.  
*Why it fails:* the position condition $d\sin\theta = m\lambda$ contains no $N$. Neighbouring slits line up at the same angles however many other slits are present. What changes with $N$ is the width and brightness of each line. The dial that moves the lines is $d$ (or $\lambda$), as the table shows.

| Change | Line positions | Line width | Envelope |
| --- | --- | --- | --- |
| $N$ up | unchanged | narrower (about $1/N$) | unchanged |
| $d$ up | move inward | narrower ($\lambda/Nd$) | unchanged, but more orders fit under it |
| $a$ up | unchanged | unchanged | narrower (zeros at $\sin\theta=\lambda/a$) |
| $\lambda$ up | move outward | wider | wider |

**Misconception 2: "Enough magnification reveals arbitrarily fine detail."**  
*Why it feels true:* zooming into a sharp photo does show more detail.  
*Why it fails:* the blur is created at the aperture, by diffraction, before any magnifier acts. Magnifying enlarges the blurred image, blur included. It cannot separate two bumps that already overlap, which is why Faded Example B's 500× eyepiece fails. What helps is a larger $D$ or a shorter $\lambda$, and the criterion is a convention with the boundaries stated in Step 4.

---

### Exit Check (Production & Transfer)

> [!question]  
> **Q1 (causal explanation).** Two gratings share the same spacing $d = 1.6\ \mu$m. Both are lit head-on by a 532 nm laser. Grating P has 100 slits, and grating Q has 10,000. (a) Where is the first-order line for each? (b) How do the two patterns differ, and by roughly what factors? Explain why in terms of waves.

> [!check]- Answer & Why  
> **(a)** Both give $\sin\theta = 0.532/1.6 = 0.3325$, so $\theta \approx 19.4°$. The angle depends only on $d$ and $\lambda$.
>
> **(b)** Q's lines are about $100\times$ narrower, since width scales as $1/N$. Each of Q's peaks is about $(10{,}000/100)^2 = 10^4$ times more intense than P's, since peak intensity scales as $N^2$.
>
> The reason: at the peak all $N$ waves arrive in step. Amplitudes add to $N$ times one slit's, and intensity goes as amplitude squared. Away from the peak, more slits means a smaller phase drift per slit is enough to close the phasor loop to zero, so the peak is narrower.

> [!question]  
> **Q2 (novel grating).** A grating has 800 lines per mm, and each slit is exactly half as wide as the spacing ($a = d/2$). Blue light of $\lambda = 450$ nm hits it head-on. List every bright order that appears and the angle of each.

> [!check]- Answer & Why  
> $d = 1/800$ mm $= 1.25\ \mu$m, so $\sin\theta = m(0.45)/1.25 = 0.36\,m$.
>
> - $m=1$: $\sin\theta = 0.36$, so $\theta \approx 21.1°$.
> - $m=2$: $\sin\theta = 0.72$ would be $46.1°$, but $d/a = 2$ puts it on an envelope zero, so it is **missing**.
> - $m=3$: $\sin\theta = 1.08 > 1$, so it does not exist.
>
> Visible lines: $m = 0$ and $m = \pm1$ (at $\pm21.1°$). Only three lines appear, for two different reasons: one order is missing and another is geometrically impossible.

> [!question]  
> **Q3 (novel resolution, plus the magnification trap).** A satellite camera has a lens of diameter $D = 0.50$ m, looks straight down from $L = 400$ km, and images at $\lambda = 550$ nm. (a) What is the smallest ground separation it can resolve? (b) An engineer proposes "digital zoom" to read objects only 0.20 m apart. Will it work?

> [!check]- Answer & Why  
> **(a)** $\theta_{\min} = 1.22(550\times10^{-9})/0.50 = 1.34\times10^{-6}$ rad, so $s = \theta_{\min}L = (1.34\times10^{-6})(4.0\times10^{5}) \approx 0.54$ m.
>
> **(b)** No. Two points 0.20 m apart subtend a smaller angle than $\theta_{\min}$, so their blurs already overlap at the lens. Zooming enlarges the overlapped blob. Needed instead: a larger lens, $D \approx 1.22\lambda L/s = 1.3$ m, or a lower orbit. The figure 0.54 m is the diffraction-limited best case. Real optics and atmosphere can only do worse.

---

### Retention Anchors

**Core primitives**

- Grating principal maxima: $d\sin\theta = m\lambda$, with $|m| \le \lfloor d/\lambda \rfloor$ and $d = 1/(\text{lines per unit length})$.
- Envelope: single-slit bump with zeros at $a\sin\theta = n\lambda$. Order $m$ is missing when $m = n\,d/a$.
- Rayleigh criterion: just resolved when one blur's centre sits on the other's first dark point. Slit: $\theta_{\min} = \lambda/a$. Round aperture: $\theta_{\min} = 1.22\lambda/D$.

**Causal edges**

- Neighbouring-slit path difference equal to $m\lambda$ puts all $N$ waves in step, which gives the same positions for any $N$.
- More slits means a smaller phase drift per slit closes the phasor loop, so lines narrow ($\sim 1/N$) and brighten ($\sim N^2$).
- Each slit's own diffraction spread sets the envelope, which caps the line heights.
- Aperture diffraction blurs each point source, so the angular limit is set before any magnification.
- Larger $D$ or shorter $\lambda$ improves resolution. Magnification does not.

**Boundary conditions**

- Grating equation as written: head-on light, far screen (parallel rays). Use $\sin\theta$, not small-angle shortcuts, for large angles.
- $1.22\lambda/D$ is a convention for diffraction-limited round apertures. Real systems do worse, and some methods do better by using extra knowledge of the sources.
- Rayleigh logic assumes incoherent sources whose intensities add.

**Next unit:** ch08.it07 is the capstone. You will meet unlabelled problems drawn from the whole course and decide what physics each one needs before solving it.
