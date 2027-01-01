## Why fine lines blur

### Advance Organizer

**Where you are:** Chapter 3, *Printing with Light: Where Lithography Binds*. Lithography is the step that prints a chip's patterns with light.

**What you already have:**

- **Waves (ch00.it07):** two waves arriving in step add up, and two arriving half a wavelength apart cancel.
- **Printing (ch03.it01):** light passes through a patterned mask, a lens focuses that pattern onto light-sensitive resist on the wafer, and pattern, etch and deposit cycles build the chip layer by layer.

**The problem solved here:** why a printer cannot shrink its pattern as far as you like, and how to check a claim that says it can.

Throughout, **pitch** ($p$) means the distance from one stripe to the same point on the next. All sizes are as printed on the wafer. Real printers usually shrink the mask pattern on the way down (commonly 4×), and measuring everything at wafer size gives the same result.

> [!question] Entry Prediction  
> A printer uses light of wavelength 248 nm, hitting the mask straight on. Stripes with a 600 nm pitch print clearly. You change to a mask with a 250 nm pitch and keep the same lens. What reaches the resist?
>
> - **A.** The same clear stripes, only smaller
> - **B.** Slightly blurrier stripes
> - **C.** Even light with no stripes
>
> Commit to an answer and a reason before opening the block below.

> [!check]- Answer & Why  
> **C**, for a typical lens with the strength used below. The striped mask splits the light into separate beams. At 600 nm pitch, the side beams leave at about 24° and enter the lens. At 250 nm pitch, they leave at about 83° and miss it. The one beam left carries no stripe information. The rest of the unit shows why, and how tilting the light changes the answer.

### Concrete-to-Abstract Model

#### Step 1: A striped mask splits light into beams

Picture a mask with many equal, evenly spaced slits. Light passing through does not leave as a simple shadow. It leaves in a few distinct directions. This spreading and splitting is called **diffraction from a repeating pattern**, and each direction is a **diffracted beam**.

The reason is ch00.it07. Each slit sends light out over many angles. At most angles, light from the many slits arrives out of step and cancels. At a few angles, neighbouring slits differ by a whole number of wavelengths, so their light adds.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 250" width="100%" fill="none" stroke="currentColor" stroke-width="2" role="img">  
<title>Why neighbouring slits add only at certain angles (svg_diagram)</title>  
<line x1="30" y1="80" x2="92" y2="80" stroke-width="6" />  
<line x1="108" y1="80" x2="212" y2="80" stroke-width="6" />  
<line x1="228" y1="80" x2="320" y2="80" stroke-width="6" />  
<line x1="100" y1="20" x2="100" y2="68" />  
<path d="M94 58 L100 70 L106 58" />  
<line x1="220" y1="20" x2="220" y2="68" />  
<path d="M214 58 L220 70 L226 58" />  
<line x1="100" y1="80" x2="186" y2="203" />  
<line x1="220" y1="80" x2="306" y2="203" />  
<line x1="220" y1="80" x2="139.5" y2="136.4" stroke-dasharray="5 4" />  
<line x1="100" y1="80" x2="139.5" y2="136.4" stroke-width="6" />  
<line x1="100" y1="80" x2="100" y2="190" stroke-dasharray="2 4" />  
<path d="M100 120 A40 40 0 0 0 123 113" />  
<g fill="currentColor" stroke="none" font-family="sans-serif" font-size="13">  
<text x="232" y="30">light arrives straight on</text>  
<text x="152" y="70">pitch p</text>  
<text x="106" y="138">θ</text>  
<text x="8" y="220">thick segment = extra path = p × sin θ</text>  
<text x="328" y="85">mask</text>  
</g>  
</svg>

The thick segment is how much farther the left ray travels. The light adds when that extra distance is 0, 1, 2 … wavelengths ($\lambda$):

$$
p \sin\theta = m\lambda \qquad m = 0, \pm1, \pm2, \dots
$$

- $m = 0$ is the **straight beam**, which carries on undeflected.
- $m = \pm 1$ are the first **side beams**, at $\sin\theta_1 = \lambda / p$.

**A smaller pitch gives a larger $\sin\theta_1$, so the side beams fan out wider.**

#### Step 2: Put numbers on it (248 nm light)

| Pitch $p$ | $\lambda / p$ | First side beam angle |
| --- | --- | --- |
| 1000 nm | 0.25 | about 14° |
| 600 nm | 0.41 | about 24° |
| 300 nm | 0.83 | about 56° |
| 200 nm | 1.24 | none exists (a sine cannot exceed 1) |

#### Step 3: The lens catches only a cone

A lens has a finite width, so it can collect light only up to some angle from straight ahead. Its **numerical aperture (NA)** is the sine of that widest angle:

$$
\text{NA} = \sin\theta_{\text{max}}
$$

In this unit there is air between lens and wafer, so NA is below 1. A lens with NA 0.6 catches beams up to about 37°. In the table, the 14° and 24° side beams get in, and the 56° beam misses.

#### Step 4: Stripes need at least two beams

One beam alone lights the wafer **evenly**. When two beams cross, their relative timing changes from place to place across the wafer: in step here (bright), half a wavelength apart there (dark). That rebuilds stripes with the mask's pitch.

So if only the straight beam gets through, the pattern's information never reaches the wafer.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![Left: a coarse striped mask sends three beams into a lens, producing stripes on the wafer. Right: a fine striped mask sends side beams outside the lens, and the wafer receives even grey light.](Attachments/ch03_it02_v1.jpg)
*Same lens, two masks: the fine pattern's side beams miss, leaving only the straight beam and no stripes.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

```mermaid
flowchart TD
    A["Smaller pitch p"] --> B["Larger λ ÷ p: side beams fan wider"]
    B --> C{"At least two beams inside the lens cone?"}
    C -- Yes --> D["Beams cross at the wafer: stripes appear"]
    C -- No --> E["One beam only: even light, no stripes"]
```

#### Step 5: The invariant, or resolution limit

**Light straight on.** The lens must catch the straight beam and the side beams, so $\lambda/p \le \text{NA}$:

$$
p_{\min} = \frac{\lambda}{\text{NA}}
$$

**Light tilted.** Tilting the incoming light swings the whole set of beams sideways. Now the straight beam can enter at one edge of the lens and one side beam at the other edge. The other side beam is lost, but two are enough. The full width of the cone is now usable:

$$
p_{\min} = \frac{\lambda}{2\,\text{NA}}
$$

Engineers quote the **half-pitch** ($p/2$), which is the line width when lines and gaps are equal. The **resolution limit** $R$, the smallest printable half-pitch, is written:

$$
R = k_1 \frac{\lambda}{\text{NA}}
$$

Here $k_1$ records how cleverly, and how close to the edge, you are printing:

| $k_1$ | Meaning for dense repeating lines, one exposure (one pass of light through the mask) |
| --- | --- |
| 0.5 or more | Straight-on light can work |
| 0.25 to 0.5 | Needs help such as tilted light; harder as it nears 0.25 |
| Below 0.25 | No stripes: two beams cannot both fit |

#### Step 6: What moves the limit

| Change | Effect on $R$ | What you pay |
| --- | --- | --- |
| Shorter wavelength $\lambda$ | All beam angles narrow; $R$ shrinks in proportion | New light source, lens materials and resist |
| Wider NA | Bigger catching cone; $R$ shrinks as $1/\text{NA}$ | A larger, harder-to-make lens |
| Lower $k_1$ | $R$ shrinks | Fainter stripes and less room for error, which threatens yield. A tilt tuned for one pattern may not suit another |

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Claim:** "Our 248 nm printer with a 0.80 NA lens prints dense lines at 100 nm half-pitch in one exposure."

1. **Convert to pitch:** $2 \times 100 = 200$ nm. *Why:* beam angles depend on the repeat distance.
2. **Test straight-on light:** $248 / 0.80 = 310$ nm. Since 200 is below 310, straight-on light fails. *Why:* the side beams miss.
3. **Test tilted light:** $248 / (2 \times 0.80) = 155$ nm. Since 200 is above 155, two beams can fit.
4. **Find $k_1$:** $k_1 = R \times \text{NA} / \lambda = 100 \times 0.80 / 248 \approx 0.32$.
5. **Judge:** optics allows it, but only with help, and fairly near the floor. *Why this is not yet a yes:* the claim gives no evidence about yield. Ask what was measured, on which pattern, compared with what baseline, and under what conditions.

#### Faded step

> [!question] Finish the audit  
> **Claim:** "Our 365 nm printer with a 0.60 NA lens prints dense lines at 140 nm half-pitch in one exposure."
>
> - Step 1 (done): pitch $= 280$ nm.
> - Step 2 (done): straight-on limit $= 365/0.60 \approx 608$ nm, so straight-on light fails.
> - **Step 3 (yours):** test tilted light.
> - **Step 4 (yours):** find $k_1$ and give a verdict.
> - **Step 5 (yours):** keeping NA at 0.60, would switching to 248 nm light rescue the claim?

> [!check]- Answer & Why
>
> - **Step 3:** $365 / (2 \times 0.60) \approx 304$ nm. The claimed 280 nm is below it, so even tilted light cannot fit two beams into the lens.
> - **Step 4:** $k_1 = 140 \times 0.60 / 365 \approx 0.23$, below 0.25. The claim fails as stated. The smallest half-pitch at the floor is about 152 nm.
> - **Step 5:** $k_1 = 140 \times 0.60 / 248 \approx 0.34$. Optics now allows it with help, because the shorter wavelength narrows the beam angles. Yield still needs evidence.

#### Misconception repair

**"A good enough lens can print any size."** A lens cannot collect a beam that passes outside its edge. The beam's angle is set at the mask by $\lambda$ and $p$, before the light reaches the lens. A flawless lens in air still has NA below 1, so at 248 nm it can never reach even $0.25 \times 248 = 62$ nm half-pitch. Better lens quality sharpens what gets through, but cannot recover what was missed.

**"Nothing smaller than the light's wavelength can be printed."** Take 248 nm light, NA 0.80 and $k_1 = 0.35$. The half-pitch is $0.35 \times 248 / 0.80 \approx 109$ nm, less than half the wavelength. Even the full 217 nm pitch is below 248 nm. A single isolated line can also be made narrower than this half-pitch, for example by trimming it during etching. The limit above is about how **closely lines repeat**.

**"A smaller nanometre label means a proportionally faster, cheaper chip."** A node name is a product label, so a "5 nm" chip does not have lines repeating at anything like that spacing. Speed still depends on switching and wire delay, and cost per transistor on yield, wafer cost and design and mask cost. Audit the printed pitch and measured results, not the label.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In four sentences or fewer, explain to a colleague why very fine stripes disappear altogether instead of printing as tiny, faint copies. Then say what a shorter wavelength changes.

> [!check]- Answer & Why  
> A repeating mask splits light into beams, and finer pitch sends the side beams to wider angles. The lens catches only a limited cone. Stripes are created by at least two beams crossing, so when only one gets in, the wafer is lit evenly. A shorter wavelength narrows every side beam's angle, letting a finer pitch fit through the same lens.
>
> A good answer contains the whole chain: **pitch → angle → lens cone → number of beams → image**. "The light is too big to fit through the slits" misses it.

> [!question] Apply it to new claims
>
> 1. A startup says its flawless NA 0.90 lens will print dense memory lines at 90 nm half-pitch with 365 nm light in one exposure. Do you fund it on this claim?
> 2. A factory prints at 365 nm, NA 0.60, $k_1 = 0.35$. It can move to **either** 248 nm light **or** an NA 0.80 lens. Assuming $k_1$ stays the same, which prints finer?
> 3. A press release says: "We printed one 90 nm line with 365 nm light, so the resolution limit is broken." What do you ask?

> [!check]- Answer & Why
>
> 1. **No.** $k_1 = 90 \times 0.90 / 365 \approx 0.22$, below the floor. The best this setup could approach is about 101 nm. Flawlessness does not widen the cone.
> 2. **248 nm light.** Today: $0.35 \times 365 / 0.60 \approx 213$ nm. New light: $0.35 \times 248 / 0.60 \approx 145$ nm. New lens: $0.35 \times 365 / 0.80 \approx 160$ nm. The assumption that $k_1$ stays fixed needs checking, since a new wavelength brings a new resist and new problems.
> 3. **Ask for the pitch of a dense repeating pattern.** One narrow line does not show that lines can be packed closely. Also ask how the line was made (etch trimming?), the baseline, and the yield.

### Retention Anchors

**Core primitives**

- **Diffraction:** a repeating pattern splits light into beams, with $\sin\theta_1 = \lambda/p$ for straight-on light.
- **NA:** the sine of the widest angle the lens can catch.
- **Resolution limit:** smallest half-pitch $R = k_1 \lambda / \text{NA}$.

**Causal edges**

- Smaller pitch → wider beams → fewer caught.
- Fewer than two beams → no stripes.
- Shorter $\lambda$ → narrower beam angles → finer pitch.
- Wider NA → larger cone → finer pitch.
- Tilted light → two beams can use the full lens width → $k_1$ can approach 0.25.

**Boundary conditions**

- The 0.25 floor applies to **dense repeating patterns in one exposure**, not to the width of an isolated line.
- The sharp cut-off describes light arriving from exactly one direction. Real printers light the mask from a range of directions, so stripes fade more gradually near the limit.
- Passing the optics test means "not ruled out", not "ready to manufacture at good yield".
