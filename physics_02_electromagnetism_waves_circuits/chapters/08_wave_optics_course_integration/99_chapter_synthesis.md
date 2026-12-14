## Chapter 8 Synthesis: Wave Optics & Course Integration

This chapter has one core idea: **waves add, and the size of the extra path, counted in wavelengths, decides what you see.** The rest is the same idea in different geometries, plus a habit of first checking which regime you are in.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  W["Wave: wavefront and ray"] --> H["Huygens wavelets"]
  H --> RR["Reflection and refraction: n = c/v, Snell's law"]
  RR --> FIX["Frequency fixed, wavelength inside = lambda0 / n"]
  FIX --> OPL["Optical path: counts cycles inside the material"]
  W --> SUP["Superposition: signed amplitudes add"]
  SUP --> COH{"Coherent?"}
  COH -- "no fixed phase" --> INC["Intensities add, I = 2 I0, no steady pattern"]
  COH -- "fixed phase" --> PD["Path difference gives phase difference"]
  OPL --> PD
  PD --> DS["Double slit: d sin(theta) = m lambda is bright"]
  PD --> TF["Thin film: count flips, then count 2nt cycles"]
  PD --> SS["Single slit: a sin(theta) = m lambda is dark"]
  DS --> GR["Grating: N slits give sharp bright lines"]
  SS --> ENV["Single-slit envelope caps line heights, causes missing orders"]
  ENV --> GR
  SS --> AP["Aperture diffraction blurs every point source"]
  AP --> RAY["Rayleigh limit: 1.22 lambda / D"]
  DS --> EN["Energy is moved around, never destroyed"]
  TF --> EN
  REG{"Regime check: size d vs wavelength"} -- "d much smaller than lambda" --> LUMP["Lumped circuit: L, C, R, induced EMF"]
  REG -- "d comparable to or larger than lambda" --> W
  CONS["Always true: charge conserved, energy conserved, f fixed in new material"] --> REG
```

**How to read it:** everything on the left (wavefronts, Huygens, refraction) gives you *how phase builds up along a path*. Everything on the right uses that phase to decide *how waves add*. The regime check at the bottom is how you decide whether wave thinking is needed at all.

### Side-by-Side Discrimination Table

| Pair | Use the first when... | Use the second when... | Typical failure mode |
| --- | --- | --- | --- |
| **Double slit** vs **single slit** | Two narrow openings, two coherent sources. Bright when $d\sin\theta = m\lambda$. | One opening of width $a$ with many in-phase wavelets. Dark when $a\sin\theta = m\lambda$, $m\neq 0$. | Using the single-slit formula as "bright". Using $d$ and $a$ interchangeably. |
| **Double slit** vs **grating** | Two sources: broad fringes, $I = 4I_0\cos^2(\cdot)$-style smooth variation. | $N \gg 2$ slits: same line positions, but lines are narrow ($\sim 1/N$) and bright ($\sim N^2$). | Expecting grating lines to move when $N$ changes. They do not. Only sharpness and brightness change. |
| **Grating lines** vs **single-slit envelope** | Where the lines sit: $d\sin\theta = m\lambda$. | How bright they are, and which are missing: $a\sin\theta = n\lambda$ zeros. Order $m$ is missing when $m = n\,d/a$. | Forgetting that a predicted order can be absent, or that high orders are dim. |
| **Double slit path** vs **thin film path** | Path difference comes from geometry: $d\sin\theta$. | Path difference comes from extra travel inside the film: $2nt$, **plus** reflection flips. | Skipping the flip count. Using the air wavelength inside the film. |
| **Coherent** vs **incoherent sources** | Fixed phase link: $I = 2I_0(1+\cos\Delta\varphi)$, steady fringes. | No fixed link: intensities simply add, $I = 2I_0$, no steady pattern. | Saying "two sources always give double" or "interference always happens". |
| **Diffraction limit** vs **magnification** | Asking how finely detail can be separated: $\theta_{\min} = 1.22\lambda/D$. | Asking how big the image looks. | Thinking more magnification can recover detail the aperture already blurred. |
| **Ray optics** vs **wave optics** | Features much larger than $\lambda$: Snell's law, straight rays. | Features comparable to $\lambda$: slits, films, gratings, apertures. | Using rays for a slit a few wavelengths wide. |
| **Lumped circuit** vs **wave regime** | $d \ll \lambda$: one voltage, one current for the whole component. | $d$ comparable to or larger than $\lambda$: phase changes along the structure. | Assuming low frequency alone guarantees lumped behaviour. Always compare $d$ with $\lambda = c/f$. |

### Interleaved Practice Set

Problems are deliberately mixed. For each one, first say **which regime or tool applies**, then solve.

> [!question] **Problem 1: A plastic film in sunlight**  
> A thin plastic film in air has $n = 1.50$ and thickness $t = 100\ \text{nm}$. It is lit from nearly straight on by light of air wavelength $600\ \text{nm}$.  
> (a) What is the light's frequency inside the film?  
> (b) What is its wavelength inside the film?  
> (c) Does the reflected light look bright or dark at this wavelength?

> [!check]- Answer & Why  
> **(a)** Frequency does not change when light enters a new material, so $f = c/\lambda_0 = (3.0\times10^8)/(600\times10^{-9}) = 5.0\times10^{14}\ \text{Hz}$ inside the film too.
>
> **(b)** $\lambda_{\text{film}} = \lambda_0/n = 600/1.50 = 400\ \text{nm}$.
>
> **(c)** Use the three steps in order:
>
> 1. Top surface (air → film, going to higher $n$): **flip**.
> 2. Bottom surface (film → air, going to lower $n$): **no flip**.
> 3. Extra travel: $2nt = 2(1.50)(100) = 300\ \text{nm} = 0.5\lambda_0$, a half cycle.
>
> The beams have **different** flips, and a half cycle of extra path is added on top, so the two flip-or-no-flip effects and the half cycle combine to line the waves up: **bright**. (Memory aid: different flips, half cycles are bright.)
>
> *Why it matters:* (a) and (b) come from refraction, and (c) uses them to count cycles. Note the correct rule uses $2nt$ with the **air** wavelength, which is the same as using $2t$ with the film wavelength.

> [!question] **Problem 2: A grating with a fat slit**  
> A grating has $500$ lines per mm. Each slit is $a = 1.0\ \mu\text{m}$ wide. Light of wavelength $500\ \text{nm}$ hits it head-on and falls on a far screen.  
> (a) Find the grating spacing $d$.  
> (b) At what angle is the first-order line?  
> (c) Which orders actually appear on the screen? Include any that are missing or too dim to see well.

> [!check]- Answer & Why  
> **(a)** $d = 1/(500\ \text{lines/mm}) = 2.0\ \mu\text{m}$.
>
> **(b)** $\sin\theta_1 = \lambda/d = 0.50/2.0 = 0.25$, so $\theta_1 \approx 14.5^\circ$. This is not a tiny angle, so use $\sin\theta$ directly and do not use small-angle shortcuts.
>
> **(c)** Possible orders: $|m|\le\lfloor d/\lambda\rfloor = 4$.
>
> - Single-slit zeros: $a\sin\theta = n\lambda$ gives $\sin\theta = 0.5$ ($30^\circ$) for $n=1$, and $\sin\theta = 1$ for $n=2$.
> - Missing order: $m = n\,d/a = 2n$, so **$m = \pm2$ is missing**, because order 2 lands exactly at $\sin\theta = 0.5$, a zero of the envelope.
> - Order $\pm4$ would sit at $\sin\theta = 1$ ($90^\circ$), grazing the screen and also on an envelope zero, so it is not seen.
> - Order $\pm3$ is at $\sin\theta = 0.75$, in the first side lobe of the envelope, so it appears but is **dimmer**.
>
> **Seen:** $m = 0, \pm1, \pm3$ (with $\pm3$ faint).
>
> *Why it matters:* the grating equation fixes **where** lines can be, and the single-slit envelope controls **how bright** they are.

> [!question] **Problem 3: Taillights and the eye**  
> Two car taillights are $1.5\ \text{m}$ apart and emit light of about $550\ \text{nm}$. Treat your pupil as a round aperture of diameter $4.0\ \text{mm}$.  
> (a) What is the smallest angle your eye can resolve, by the Rayleigh criterion?  
> (b) About how far away can the car be before the lights blur into one?  
> (c) Would wearing magnifying glasses with the same $4.0\ \text{mm}$ aperture help? What would?

> [!check]- Answer & Why  
> **(a)** $\theta_{\min} = 1.22\lambda/D = 1.22(550\times10^{-9})/(4.0\times10^{-3}) \approx 1.7\times10^{-4}\ \text{rad}$.
>
> **(b)** Angle $\approx$ separation / distance, so distance $\approx 1.5/(1.7\times10^{-4}) \approx 8.9\times10^{3}\ \text{m}$, about **9 km** (in ideal conditions; real eyes and air do worse).
>
> **(c)** Magnification does not help. Each light is already blurred by the aperture's diffraction, and enlarging a blurry image keeps the blur. A **larger aperture** $D$ or a **shorter wavelength** would help, because $\theta_{\min}$ shrinks.
>
> *Why it matters:* the two taillights are independent (incoherent) sources, so their blur patterns add in intensity, which is exactly the situation the Rayleigh criterion assumes. It ties single-slit-style diffraction to a practical limit.

> [!question] **Problem 4: Two antennas, two regimes**  
> Two identical antennas, $0.25\ \text{m}$ apart, are driven in step by the **same** $2.4\ \text{GHz}$ oscillator. A receiver is far away.  
> (a) Compare the antenna spacing with the wavelength. Is a lumped-circuit picture safe for this pair? Compare with a $20\ \text{m}$ run of household wiring at $60\ \text{Hz}$.  
> (b) In what directions is the signal strongest?  
> (c) If the antennas were instead two **independent** phones, each with its own oscillator, what would change?

> [!check]- Answer & Why  
> **(a)** $\lambda = c/f = (3.0\times10^8)/(2.4\times10^9) = 0.125\ \text{m}$. The spacing is $0.25\ \text{m} = 2\lambda$, which is **larger** than $\lambda$, so phase varies with position: **wave regime**, not lumped.  
> For the wiring: $\lambda = (3.0\times10^8)/60 = 5\times10^{6}\ \text{m}$, so $d/\lambda \approx 4\times10^{-6}$, and a **lumped** treatment is fine.
>
> **(b)** Same oscillator means fixed phase, so this is a double-slit-style setup. Strongest where $d\sin\theta = m\lambda$, so $\sin\theta = m\lambda/d = m/2$:  
> $m = 0$: $\theta = 0^\circ$. $m=\pm1$: $\theta = \pm30^\circ$. $m=\pm2$: $\theta = \pm90^\circ$ (along the line joining them).  
> (Weakest at $\sin\theta = \pm0.25,\ \pm0.75$, about $\pm14.5^\circ$ and $\pm48.6^\circ$.)
>
> **(c)** Independent oscillators have no fixed phase link, so $\Delta\varphi$ wanders, $\cos\Delta\varphi$ averages to zero, and intensities simply add: $I = 2I_0$ with **no steady pattern** and no stable nulls.
>
> *Why it matters:* "low frequency does not guarantee lumped" is the flip side of "high frequency forces wave thinking". The test is always $d$ versus $\lambda$, and the interference pattern only exists if coherence does.

### Novel Transfer Challenge

> [!question] **Measuring a hair with an air wedge**  
> Two flat glass plates ($n_{\text{glass}} = 1.5$) touch along one edge. At the other end a thin hair holds them slightly apart, leaving a thin wedge of air between them. Light of wavelength $600\ \text{nm}$ shines straight down. Looking from above, you see a series of dark and bright stripes along the wedge.
>
> You count **40 dark stripes**, counting the one at the touching edge as the first, and a dark stripe sits exactly at the hair. (Treat only the two surfaces bounding the air gap as producing the pattern. The outer faces of the thick plates give no steady pattern.)
>
> (a) Is the stripe at the touching edge dark or bright? Explain.  
> (b) How thick is the hair?  
> (c) If the air wedge is filled with water ($n = 1.33$), would you expect more or fewer stripes? Roughly how many gaps?

> [!check]- Answer & Why  
> **Apply the same three steps (flips, flips, $2nt$ vs $\lambda$):**
>
> **(a)** Beam A reflects at the glass → air boundary (going to lower $n$): **no flip**. Beam B reflects at the air → glass boundary (going to higher $n$): **flip**. Exactly **one flip** of difference, so the rows of the table are swapped: whole cycles of extra path are **dark**, half cycles are bright. At the touching edge $t \approx 0$, so the extra path is zero cycles, and the stripe is **dark**. This is the same logic as a very thin soap film, and it shows that "equal path means bright" is wrong when one surface flips.
>
> **(b)** Dark when $2t = m\lambda$, so successive dark stripes differ in thickness by $\lambda/2 = 300\ \text{nm}$. Forty dark stripes (first at $m=0$) span **39 gaps**, not 40 (the "$N$ in a row span $N-1$ spacings" trap). So  
> $t = 39\times300\ \text{nm} = 11{,}700\ \text{nm} \approx 11.7\ \mu\text{m}$.
>
> **(c)** Water changes the optical path: the condition becomes $2nt = m\lambda_0$, so each new dark stripe needs only $\lambda_0/(2n) = 600/(2\times1.33) \approx 226\ \text{nm}$ of added thickness. The flip pattern is the same (glass → water: no flip, water → glass: flip), so dark still means whole cycles. Number of gaps $\approx 11{,}700/226 \approx 52$ instead of 39, so **more stripes, packed closer together by a factor of about $n$**.
>
> *Why it matters:* this scenario is new, but nothing in it is new. It uses the thin-film procedure (flips, then cycles), the fact that frequency is fixed while wavelength shrinks by $n$, and the counting trap from the double slit. The limit check (zero thickness is dark, and more index means tighter spacing) confirms the answer is sensible.
