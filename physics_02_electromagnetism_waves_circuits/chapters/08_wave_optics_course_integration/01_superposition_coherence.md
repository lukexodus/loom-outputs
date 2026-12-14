## Superposition & Coherence

### Advance Organizer

**Where this fits.** Chapter 7 gave you single traveling waves, $f(x - vt)$, and the energy they carry (intensity). Chapter 6 gave you phasors, which describe a sinusoid with a rotating arrow. This unit asks what happens when two waves arrive at the same point at the same time. Every later unit in this chapter builds on that answer, including the next one, which covers what waves do at boundaries.

**Quick refreshers (one line each):**

- **Phasor** (ch06.it02): a sinusoid is the shadow of an arrow spinning at angular frequency $\omega$. The arrow's length is the amplitude and its angle is the phase.
- **Traveling wave** (ch07.it03): at distance $r$ from a source the phase is $kr - \omega t$, with $k = 2\pi/\lambda$ and $v = \lambda f$.
- **Intensity** (ch07.it06): power per unit area, proportional to the (time-averaged) amplitude squared, $I \propto A^2$.

**New terms, defined as we go.** *Phase* is where a wave is in its up-down cycle, measured as an angle (one full cycle is $2\pi$ rad, or $360^\circ$). *Interference* is the net result of waves overlapping.

**Problem solved.** Given two sources and a point $P$, predict how strong the wave is at $P$ using only geometry and arrows.

> [!question] Entry Prediction  
> Two identical dippers (small paddles that tap a water surface) tap a ripple tank together at the same rate. Alone, either dipper makes ripples of intensity $I_0$ at a spot $P$. Predict:
>
> 1. At a spot where every crest from dipper 1 arrives together with a crest from dipper 2, what is the intensity, compared with $I_0$?
> 2. At a spot where each crest from dipper 1 arrives together with a trough from dipper 2, what is the intensity?
> 3. Is the answer to (1) simply $2I_0$ ("two sources, twice the effect")?

> [!check]- Answer & Why
>
> 1. **$4I_0$.** The heights add, so the amplitude doubles. Intensity goes as amplitude squared, so $2^2 = 4$. This is why "two sources give twice the intensity" is the wrong default.
> 2. **About $0$.** A crest (up) plus a trough (down) of equal size sum to a flat surface at that spot.
> 3. No. $4I_0$ at best, $0$ at worst, depending on where $P$ is. The rest of the unit explains how to find the value at any spot.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — the ripple tank

Two dippers, 1 and 2, tap in step (they are *in phase*: they push the water up at the same instant). Ripples spread in circles. Pick a spot $P$ with these measurements:

- Distance from dipper 1: $r_1 = 10.0$ cm
- Distance from dipper 2: $r_2 = 13.0$ cm
- Ripple wavelength: $\lambda = 2.0$ cm

**Superposition** means that at each point the water height is the sum of the heights each ripple would make alone. This works because small ripples barely disturb one another: the medium responds linearly, so one wave doesn't change how the other behaves. The electric fields of light add the same way, as vectors, just as the fields in ch01.it05 did.

The two waves at $P$ are

$$
y_1 = A\cos(kr_1 - \omega t), \qquad y_2 = A\cos(kr_2 - \omega t).
$$

*Default assumption (stated, not hidden):* $P$ is far enough from the dippers that the two amplitudes at $P$ are nearly equal, both $A$.

#### Step 2: Representational — path difference becomes phase difference

The two phases are $kr_1 - \omega t$ and $kr_2 - \omega t$. The $\omega t$ part is identical, so it cancels in the difference. What remains is

$$
\Delta\varphi = k(r_2 - r_1) = \frac{2\pi}{\lambda}\,\Delta r, \qquad \Delta r = r_2 - r_1 .
$$

Why the $2\pi/\lambda$? One wavelength of extra travel is one full cycle of extra phase, $2\pi$ rad, so the factor is $2\pi$ rad per $\lambda$. This is the radian idea again: a fraction of a cycle becomes a fraction of $2\pi$.

| $\Delta r$ | $\Delta\varphi$ | What the arrows do |
| --- | --- | --- |
| $0$ | $0$ | point the same way |
| $\lambda/4$ | $\pi/2$ | 90° apart |
| $\lambda/2$ | $\pi$ | point opposite ways |
| $\lambda$ | $2\pi$ | the same again as $0$ |

The phase repeats every $2\pi$, so only $\Delta\varphi$ *modulo* $2\pi$ matters. If the sources have a built-in offset, it simply shifts $\Delta\varphi$ by a fixed amount.

```mermaid
flowchart LR
  A["Two sources: same frequency, fixed phase link (coherent)"] --> B["Different path lengths r1, r2 to point P"]
  B --> C["Path difference Δr = r2 − r1"]
  C --> D["Phase difference Δφ = 2π·Δr/λ"]
  D --> E["Add the two phasors tip to tail"]
  E --> F["Net amplitude between 0 and 2A"]
  F --> G["Intensity ∝ amplitude²: between 0 and 4·I0"]
```

#### Step 3: Abstract — add the arrows

Draw wave 1 as an arrow of length $A$ along angle $0$. Draw wave 2 as an arrow of length $A$ at angle $\Delta\varphi$ from it. Both spin at the same $\omega$, so the pair spins as a rigid shape. The sum's length never changes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 180" role="img" aria-label="(svg_diagram) Two equal phasors added tip to tail with 60 degrees between them; the resultant is the dashed arrow">  
 <title>(svg_diagram) Phasor addition: two arrows of length A, angle Δφ between them, dashed resultant</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" color="#444">  
 <line x1="40" y1="140" x2="138" y2="140" marker-end="url(#ah)" />  
 <line x1="140" y1="140" x2="188" y2="56" marker-end="url(#ah)" />  
 <line x1="40" y1="140" x2="186" y2="58" stroke-dasharray="6 4" marker-end="url(#ah)" />  
 <path d="M170,140 A30,30 0 0 0 155,114" stroke-width="1.2" />  
 </g>  
 <g fill="currentColor" font-family="sans-serif" font-size="13">  
 <text x="82" y="158">A (wave 1)</text>  
 <text x="196" y="100">A (wave 2)</text>  
 <text x="176" y="136">Δφ</text>  
 <text x="62" y="92">resultant</text>  
 <text x="62" y="107">(dashed)</text>  
 </g>  
</svg>

Use vector components. Wave 1 is $(A, 0)$. Wave 2 is $(A\cos\Delta\varphi,\; A\sin\Delta\varphi)$. The sum is $\big(A(1+\cos\Delta\varphi),\; A\sin\Delta\varphi\big)$, so

$$
A_{\text{tot}}^2 = A^2\big[(1+\cos\Delta\varphi)^2 + \sin^2\Delta\varphi\big] = A^2\,(2 + 2\cos\Delta\varphi).
$$

Since $I \propto A^2$, and a single source gives $I_0 \propto A^2$:

$$
\boxed{\,I = 2I_0\,(1 + \cos\Delta\varphi)\,}
$$

- **Constructive interference** means the arrows align, $\Delta\varphi = 0, \pm 2\pi, \dots$, which gives $I = 4I_0$. In path terms, $\Delta r$ is a whole number of wavelengths.
- **Destructive interference** means the arrows oppose, $\Delta\varphi = \pm\pi, \pm 3\pi, \dots$, which gives $I = 0$. In path terms, $\Delta r$ is a half-odd number of wavelengths.

---

### Worked Example (complete)

**Task:** Find $I/I_0$ at $P$ from Step 1: $r_1 = 10.0$ cm, $r_2 = 13.0$ cm, $\lambda = 2.0$ cm, dippers in phase.

1. **Path difference.** $\Delta r = 13.0 - 10.0 = 3.0$ cm. *Why:* only the difference matters, because both waves share the same $\omega t$.
2. **Count wavelengths.** $\Delta r/\lambda = 3.0/2.0 = 1.5$. *Why:* this tells us the fraction of a cycle by which wave 2 is out of step.
3. **Convert to phase.** $\Delta\varphi = 2\pi \times 1.5 = 3\pi$ rad. *Why:* each wavelength contributes $2\pi$.
4. **Reduce modulo $2\pi$.** $3\pi - 2\pi = \pi$, so the arrows point in opposite directions. *Why:* full extra cycles don't change where the arrow points.
5. **Intensity.** $I = 2I_0(1 + \cos 3\pi) = 2I_0(1 - 1) = 0$. *Why:* equal arrows pointing opposite ways cancel.

**Result:** $I = 0$. The water at $P$ stays flat even though both dippers are tapping.

#### Run it: Python check

```python
import math
lam = 2.0  # cm
I0 = 1.0
for dr in [0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0]:
    dphi = 2*math.pi*dr/lam
    I = 2*I0*(1+math.cos(dphi))
    print(f"dr={dr:3.1f} cm  dphi/pi={dphi/math.pi:4.2f}  I/I0={I:4.2f}")
```

> [!question] Predict the printout  
> Before running it, predict the last column of the printed table (seven values). Hint: $\lambda = 2.0$ cm, so $\Delta r = 0.5$ cm is $\lambda/4$.

> [!check]- Answer & Why
>
> 
>
```
dr=0.0 cm  dphi/pi=0.00  I/I0=4.00
dr=0.5 cm  dphi/pi=0.50  I/I0=2.00
dr=1.0 cm  dphi/pi=1.00  I/I0=0.00
dr=1.5 cm  dphi/pi=1.50  I/I0=2.00
dr=2.0 cm  dphi/pi=2.00  I/I0=4.00
dr=2.5 cm  dphi/pi=2.50  I/I0=2.00
dr=3.0 cm  dphi/pi=3.00  I/I0=0.00
```
>
> The pattern $4, 2, 0, 2, 4, 2, 0, \dots$ repeats every $\Delta r = \lambda = 2.0$ cm, because the phase repeats every $2\pi$. The last row ($\Delta r = 3.0$ cm) matches our hand result of $0$.

---

### Faded Examples

> [!question] Faded Example A (steps 1 and 2 given)  
> $\lambda = 4.0$ cm, $r_1 = 20.0$ cm, $r_2 = 21.0$ cm, dippers in phase.  
> Step 1: $\Delta r = 1.0$ cm. Step 2: $\Delta r/\lambda = 0.25$.  
> **Your turn:** Find $\Delta\varphi$, then $I/I_0$.

> [!check]- Answer & Why  
> $\Delta\varphi = 2\pi \times 0.25 = \pi/2$. The arrows are at 90°, so $I = 2I_0(1 + \cos\tfrac{\pi}{2}) = 2I_0$. Check with components: $(A, 0) + (0, A) = (A, A)$ has length $\sqrt2\,A$, so the intensity is $2A^2 \to 2I_0$. A spot in between full strength and zero gives an in-between answer, and $2I_0$ is the same as if the intensities had simply added.

> [!question] Faded Example B (only the setup given)  
> $\lambda = 5.0$ cm, $r_1 = 30.0$ cm, $r_2 = 45.0$ cm, dippers in phase.  
> **Your turn:** Find $\Delta r$, $\Delta r/\lambda$, $\Delta\varphi$, and $I/I_0$.

> [!check]- Answer & Why  
> $\Delta r = 15.0$ cm, so $\Delta r/\lambda = 3$ and $\Delta\varphi = 6\pi$. That is three full cycles, so the arrows point the same way. $I = 2I_0(1 + 1) = 4I_0$. A large path difference doesn't matter by itself. Only whether it is a whole number of wavelengths does.

---

### First-Principles Mechanism & Misconceptions

#### Why the pattern is steady (and when it isn't): coherence

At $P$, the sum of two arrows has a fixed length *only if* $\Delta\varphi$ stays fixed. That happens when:

1. both waves have exactly the same frequency (so the arrows spin together), and
2. the sources keep a constant phase relationship for as long as you watch.

Sources that satisfy both are **coherent**. Two dippers on one bar driven by one motor are coherent.

If the sources are **incoherent**, $\Delta\varphi$ wanders randomly (two separate motors drifting, or two ordinary light bulbs whose atoms emit independent bursts). The arrow sum changes length constantly. A detector that averages over time sees $\cos\Delta\varphi$ average to $0$, so

$$
I_{\text{incoherent}} = 2I_0 \quad(\text{average intensities add}).
$$

Everywhere is then the same, so there is no stable pattern.

|  | Coherent | Incoherent |
| --- | --- | --- |
| Phase link | fixed | drifting or random |
| Add | amplitudes (arrows) | intensities |
| $I$ at $P$ | $2I_0(1+\cos\Delta\varphi)$, varies from point to point | $2I_0$ everywhere |

#### Misconception 1: "Destructive interference destroys energy"

> [!question] Predict  
> At a "dead" spot the water is flat. The dippers are still tapping. Where did their energy go? Check by averaging over four sample spots with $\Delta\varphi = 0, \pi/2, \pi, 3\pi/2$.

> [!check]- Answer & Why  
> From $I = 2I_0(1+\cos\Delta\varphi)$ the four values are $4, 2, 0, 2$ (in units of $I_0$). The average is $(4+2+0+2)/4 = 2I_0$, exactly what two incoherent sources would give everywhere. Interference **moves** energy between locations. It doesn't create or destroy it. The zero spots are paid for by the $4I_0$ spots.
>
> *Parallel from ch01.it05:* at the midpoint between two equal positive charges, $\vec E = \vec 0$. No charge vanished and no field energy was deleted. The fields from the two charges cancel at that one point and add up elsewhere. Zero at a point means the contributions cancel there, not that anything has been removed.
>
> *Boundary:* this energy bookkeeping assumes each source's output isn't affected by the other source's presence (an idealization that holds well when the sources are weakly coupled).

#### Misconception 2: "Two sources always give twice the intensity of one"

> [!question] Predict  
> Name three different intensities you can get from two coherent equal sources at three different points, and one situation where "twice" is correct overall.

> [!check]- Answer & Why  
> You can get $4I_0$ (arrows aligned), $2I_0$ (arrows at 90°), and $0$ (arrows opposed). "Twice" is correct (a) as the pattern average for coherent sources, and (b) everywhere for incoherent sources. At any single point of a coherent pair it is not generally correct. The error comes from adding intensities when the thing that adds is the amplitude, which is a signed quantity that can cancel.

#### Boundary conditions: when this model applies

- Valid when the medium responds linearly (small ripples, ordinary sound, light in vacuum).
- Needs the same frequency and a fixed phase link (coherence).
- Assumes both waves have nearly equal amplitude at $P$ and the same polarization direction for light. Waves polarized at right angles do not cancel each other, so the $I = 2I_0(1+\cos\Delta\varphi)$ pattern would not appear.
- Breaks if the sources' frequencies differ: $\Delta\varphi$ then drifts steadily and the pattern moves.

---

### Contrasting Cases

| Case | Setup at $P$ | $\Delta\varphi$ | Result | Why |
| --- | --- | --- | --- | --- |
| **A** (example) | in-phase dippers, equal distances, $\Delta r = 0$ | $0$ | $I = 4I_0$ | arrows aligned, amplitude doubles |
| **B** (example) | in-phase dippers, $\Delta r = \lambda/2$ | $\pi$ | $I = 0$ | arrows opposed, complete cancellation |
| **C** (example) | in-phase dippers, $\Delta r = 3\lambda$ | $6\pi \equiv 0$ | $I = 4I_0$ | big path difference, but still a whole number of wavelengths |
| **D** (non-example) | two bulbs, independent emission | wanders | $I = 2I_0$ everywhere | incoherent, so intensities add; no stable pattern |
| **E** (non-example) | two dippers, slightly different tap rates | drifts steadily | $I$ cycles over time between $0$ and $4I_0$ at each spot; the pattern moves | frequencies not equal, so there is no fixed phase link |

**What to notice:** A, B and C all use the same formula, and only $\Delta\varphi \bmod 2\pi$ changed the answer. D and E fail for the same reason, a missing fixed phase relationship, and that is what defines coherence.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why two in-phase coherent waves of equal amplitude give $4I_0$ and not $2I_0$ at a point where the arrows align.

> [!check]- Answer & Why  
> Superposition adds the *amplitudes*: $A + A = 2A$. Intensity is proportional to amplitude squared, so $(2A)^2 = 4A^2 \to 4I_0$. Adding intensities ($I_0 + I_0$) would skip the step where the signed waves add first.

> [!question] 2. Discrimination  
> Which of these gives a stable interference pattern?  
> (a) Two dippers on one bar driven by one motor.  
> (b) Two dippers on separate motors, tapping at 5.00 Hz and 5.02 Hz.  
> (c) Two separate flashlight bulbs side by side.  
> For each non-stable case, say what happens to $\Delta\varphi$.

> [!check]- Answer & Why  
> Only **(a)**. It shares one drive, so frequency is identical and $\Delta\varphi$ at each point is fixed. In **(b)** the frequencies differ, so $\Delta\varphi$ drifts steadily and the pattern at each spot cycles over time. In **(c)** the emission phases change randomly, so $\Delta\varphi$ wanders and the averaged intensity is $2I_0$ everywhere.

> [!question] 3. Novel transfer  
> Two loudspeakers are fed the *same* 680 Hz signal, so they are in phase. Sound speed is 340 m/s. A listener is 5.000 m from speaker 1 and 5.375 m from speaker 2. One speaker alone gives $0.30\ \text{W/m}^2$ at the listener. Find the intensity with both on. (Assume equal amplitude and ignore reflections.)

> [!check]- Answer & Why  
> $\lambda = v/f = 340/680 = 0.50$ m. $\Delta r = 0.375$ m $= 0.75\lambda$. $\Delta\varphi = 2\pi \times 0.75 = 1.5\pi$. The arrows are 270° apart, i.e. 90° apart when reduced. $I = 2I_0(1 + \cos 1.5\pi) = 2I_0 = 0.60\ \text{W/m}^2$. A tempting wrong answer is $0$, from seeing "0.75" and thinking "almost a half"; but destructive needs $\Delta r = (m+\tfrac12)\lambda$, such as $0.25\lambda$ or $0.5\lambda$ steps away, not $0.75\lambda$.

> [!question] 4. Misconception repair  
> A classmate says: "At a quiet spot the two waves destroy each other, so total energy drops." Write a two-sentence rebuttal that uses the pattern average.

> [!check]- Answer & Why  
> Across the pattern, intensity runs from $0$ to $4I_0$ and averages $2I_0$, the same total as incoherent sources, so energy is redistributed, not lost. The quiet spots are where the arrows cancel, and the loud spots have the energy that was "missing" from them.

> [!question] 5. Spiral link (ch06.it02 and ch01.it05)  
> (a) Two parallel branches carry currents with amplitudes 3 A and 4 A, the second leading by 90° (phasor form of the junction rule from AC circuits). What is the amplitude of the total current? (b) How is this the same math as the wave problem, and how does it echo adding electric fields from two charges?

> [!check]- Answer & Why  
> (a) Arrows at 90° add by components: $\sqrt{3^2 + 4^2} = 5$ A, not $7$ A. (b) It's the same arrow addition, with a phase angle between two same-frequency sinusoids. For waves we simply add equal arrows at angle $\Delta\varphi$. Electric fields from two point charges add as vectors too (ch01.it05), and like the wave case the sum depends on the angle between the contributions and can cancel to zero at a point, as at the midpoint of two equal like charges.

---

### Retention Anchors

**Primitives**

- **Superposition:** at each point the net wave is the sum of the individual waves (signed amplitudes add).
- **Phase difference from path difference:** $\Delta\varphi = 2\pi\,\Delta r/\lambda$; only $\Delta\varphi \bmod 2\pi$ matters.
- **Constructive / destructive:** arrows aligned ($\Delta\varphi = 2\pi m$, $I = 4I_0$) or opposed ($\Delta\varphi = (2m+1)\pi$, $I = 0$).
- **Coherence:** same frequency plus a fixed phase relationship over the observation time.
- **Two equal coherent sources:** $I = 2I_0(1 + \cos\Delta\varphi)$.

**Causal edges**

- Different path lengths $\to$ different travel phase $\to$ $\Delta\varphi$ at $P$ $\to$ arrow angle $\to$ net amplitude $\to$ $I \propto A^2$.
- No fixed phase link $\to$ $\Delta\varphi$ wanders $\to$ $\cos\Delta\varphi$ averages to $0$ $\to$ intensities add, $I = 2I_0$, no steady pattern.

**Refuted misconceptions**

- "Destructive interference destroys energy" is false: it moves energy, and the pattern average stays at $2I_0$.
- "Two sources always give twice the intensity" is false: coherent sources give anything from $0$ to $4I_0$, and "twice" only holds as an average or for incoherent sources.

**Boundary:** a steady pattern needs coherent sources; for incoherent sources, average intensities add.
