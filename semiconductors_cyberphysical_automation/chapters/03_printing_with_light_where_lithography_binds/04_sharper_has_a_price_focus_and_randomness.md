## Sharper has a price: focus and randomness

### Advance Organizer

A chip team moves one layer to a much finer pattern. The mask has been checked and is flawless, yet yield falls from about 90% to under 40%. Some failures sit where the wafer surface is slightly uneven. Others are a single missing hole, in a **different place on each die**.

Finer printing caused both. This unit explains how, so you can question any roadmap that promises sharper features for free.

**What you are building on**

- **Chances and averages:** independent chances multiply, and averages over many events are steadier than averages over few.
- **Waves:** waves add where their peaks line up and cancel where peaks meet troughs.
- **Yield curve:** if a die has area $A$ and killer defects occur at density $D$, yield is about $e^{-DA}$.
- **Printing smaller:** water immersion (larger numerical aperture, NA), extreme ultraviolet or EUV (shorter wavelength) and multiple patterning each shrink what can be printed.

**Three new ideas:** depth of focus, randomness from counting photons, and the trade between exposure dose and speed.

> [!question] Entry Prediction  
> A fab halves the width of the lines it prints by doubling NA. Nothing else about the process changes. Commit to an answer for each:
>
> 1. Must the wafer surface height now be controlled more tightly, less tightly, or the same? By roughly what factor?
> 2. Will two dies printed from the same mask with the same settings come out identical?

> [!check]- Answer & Why
>
> 1. **More tightly, by about 4 times** in the simple model below. The light converges more steeply, and the finer lines also tolerate less blur.
> 2. **No.** Light arrives in separate packets, and the number landing on any tiny spot varies by chance. The smaller the spot, the larger that variation is compared with the average.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A: Why sharp focus is shallow

**Concrete.** Focus sunlight to a dot with a magnifying glass. Move the paper slightly nearer or farther and the dot smears into a disc. A wide lens held close, which makes a steep cone of light, smears much faster than a narrow one.

In a chip printer the "paper" is the resist, the light-sensitive film on the wafer. A larger NA means light arrives in a wider cone. The half-angle of that cone is $\theta$, and in air or vacuum $\text{NA} = \sin\theta$.

**Representational.** Both surfaces below are the same distance $z$ away from perfect focus.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 250" width="100%" role="img" aria-label="Two light cones with the same focus error; the wider cone produces a much larger blur">  
<title>Narrow and wide light cones at the same focus error (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M115.2 30 L150 160 L160.7 200 M184.8 30 L150 160 L139.3 200" />  
<path d="M341 30 L450 160 L483.6 200 M559 30 L450 160 L416.4 200" />  
<path d="M60 160 H240 M330 160 H570" stroke-dasharray="6 5" />  
<path d="M60 200 H240 M330 200 H570" stroke-width="1" />  
<path d="M150 30 V200 M450 30 V200" stroke-dasharray="2 4" stroke-width="1" />  
<path d="M220 160 V200 M540 160 V200" />  
</g>  
<path d="M139.3 200 H160.7 M416.4 200 H483.6" stroke="currentColor" stroke-width="7" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="150" y="18">Small NA: narrow cone</text>  
<text x="450" y="18">Large NA: wide cone</text>  
<text x="160" y="80">θ</text>  
<text x="472" y="100">θ</text>  
<text x="232" y="185">z</text>  
<text x="552" y="185">z</text>  
<text x="150" y="220">small blur</text>  
<text x="450" y="220">large blur</text>  
<text x="300" y="243">dashed = focus plane, solid = actual surface</text>  
</g>  
</svg>

**Abstract.** The small triangle below the focus point has the same shape as the big cone above it. Triangles with the same shape (**similar triangles**) have the same side ratios. That ratio, sideways distance divided by height, is called the **tangent** of the angle, $\tan\theta$. So the blur radius $r$ is:

$$
r = z \times \tan\theta
$$

If the largest blur you can accept is $b$, the largest focus error you can accept is:

$$
z_{max} = \frac{b}{\tan\theta}
$$

A larger NA hurts **twice**:

1. The cone is steeper, so $\tan\theta$ is larger and blur grows faster.
2. The lines are finer, so the acceptable blur $b$ is smaller. It shrinks in step with wavelength ÷ NA.

For gentle cones, $\tan\theta \approx \sin\theta = \text{NA}$. Combining the two effects gives the **depth of focus (DOF)**, the range of surface heights that still prints acceptably:

$$
\text{DOF} \approx k_2 \frac{\lambda}{\text{NA}^2}
$$

Here $\lambda$ is the wavelength and $k_2$ is a constant that depends on the process and on how much blur you accept. Ray drawings give the trend, not an exact value. A wave calculation, asking when the centre and edge light drift too far out of step to add well, gives the same $\lambda/\text{NA}^2$ form.

#### Worked example: EUV at NA 0.33 versus NA 0.55

Wavelength stays at 13.5 nm.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Line width change | $0.33/0.55 = 0.60$ | Width scales with $1/\text{NA}$, so acceptable blur does too |
| 2. Cone angles | $\sin\theta = 0.33$ and $0.55$, so $\tan\theta \approx 0.35$ and $0.66$ | Steeper cone, faster blur |
| 3. Window change, triangles | $0.60 \times (0.35/0.66) \approx 0.32$ | Both penalties multiply |
| 4. Window change, shortcut | $(0.33/0.55)^2 = 0.36$ | Quick estimate, close to step 3 |

Lines get 1.67 times finer, while the focus window shrinks to roughly **one third**.

With an illustrative $k_2 = 1$, the window goes from about 124 nm to 45 nm. Suppose surface heights across a wafer span 60 nm, from unevenness and earlier layers. The old window covers that span. The new one cannot, so some spots print blurred.

> [!question] Faded example: your turn  
> At 193 nm in air, NA rises from 0.60 to 0.90. Use the shortcut with $k_2 = 1$.
>
> 1. How much finer can the lines be?
> 2. Old DOF $= 193 / \underline{\quad} = \underline{\quad}$ nm
> 3. New DOF $= 193 / \underline{\quad} = \underline{\quad}$ nm

> [!check]- Answer & Why
>
> 1. $0.90/0.60 = 1.5$ times finer.
> 2. $193/0.36 \approx 536$ nm.
> 3. $193/0.81 \approx 238$ nm.
>
> The window falls to 44% of its old size, because NA enters **squared**. These cones are steep, so treat the shortcut as a rough estimate.

#### Part B: Why identical settings give different results

**Concrete.** Light delivers energy in separate packets called **photons**. Picture light rain on paving tiles. After a short shower, large tiles all look about equally wet. Among tiny tiles, some catch several drops and others almost none, although the rain fell evenly on average.

<!-- tapestry-visual:start id=ch03.it04.v1 -->
![Left panel: large tiles with similar numbers of raindrops. Right panel: tiny tiles with very uneven numbers, some with none.](Attachments/ch03_it04_v1.jpg)
*Same average, different reliability: small targets collect few drops and vary more.*
<!-- tapestry-visual:end id=ch03.it04.v1 -->

In this analogy, drops are photons, tiles are small patches of resist, and the length of the shower is the amount of light given. The analogy breaks in one way: resist is not a passive tile. Each absorbed photon sets off chemical reactions that have randomness of their own.

The amount of light given is the **dose**: energy per area, usually in millijoules (thousandths of a joule) per square centimetre, mJ/cm².

**Representational.** For independently arriving photons, a standard counting result says that if the average count is $N$, the typical spread around it is about $\sqrt{N}$. The square root $\sqrt{N}$ is the number that gives $N$ when multiplied by itself.

| Average count $N$ | Typical spread $\sqrt{N}$ | Spread as a share of average |
| --- | --- | --- |
| 25 | 5 | 20% |
| 100 | 10 | 10% |
| 400 | 20 | 5% |
| 10,000 | 100 | 1% |

**Abstract.**

$$
\text{relative spread} \approx \frac{1}{\sqrt{N}}
$$

More photons give a steadier result. Cutting the relative spread in half takes **four times** as many.

#### Worked example: from photon count to yield

At EUV, a dose of 30 mJ/cm² delivers about 20 photons to each square nanometre. Assume, for illustration, that the resist absorbs 20% of them, and that a patch fails if it gets less than 70% of its average.

| Step | 10 nm square patch | 5 nm square patch |
| --- | --- | --- |
| Photons arriving | $100 \times 20 = 2000$ | $25 \times 20 = 500$ |
| Photons absorbed ($N$) | 400 | 100 |
| Typical spread | 20 | 10 |
| Shortfall needed to fail | $400 - 280 = 120$ | $100 - 70 = 30$ |
| Shortfall in spreads | 6 | 3 |
| Approximate chance of failure | 1 in a billion | 1 in 700 |

The last row comes from standard statistics tables: a count rarely lands many spreads below its average. Halving the patch width cuts the photons to a quarter and makes failure about a **million times** more likely.

Such random failures are called **stochastic defects** ("stochastic" means governed by chance). Examples are a hole that never opens, a line that breaks, or two lines that join.

A die holds enormous numbers of these spots. Let $M$ be the number of spots and $p$ the failure chance of each. Every spot must survive, and independent chances multiply, so for tiny $p$:

$$
Y_{random} = (1-p)^M \approx e^{-pM}
$$

This is your yield curve, with $pM$ playing the part of $DA$. For $M$ = 100 million:

- $p$ = 1 in a billion gives $pM = 0.1$, so yield from this cause is about **90%**.
- $p$ = 1 in 100 million gives $pM = 1$, so yield is about **37%**.

A change in an extremely rare event can wreck a die, because the die takes that risk 100 million times. These are the figures behind the opening story.

#### Part C: Buying steadiness with time

You can collect more photons by giving a higher dose. In practice this means using a resist designed to need more light. Simply overexposing the same resist would change the size of the printed features.

The cost is time:

$$
\text{light-on time} = \frac{\text{dose} \times \text{area}}{\text{light power reaching the wafer}}
$$

**Worked example.** A 300 mm wafer has an area of about 707 cm². Assume 2 watts (2 joules each second) of light reach it.

| Dose | Energy per wafer | Light-on time |
| --- | --- | --- |
| 30 mJ/cm² | 21.2 J | 10.6 s |
| 60 mJ/cm² | 42.4 J | 21.2 s |
| 120 mJ/cm² | 84.8 J | 42.4 s |

To give a 5 nm patch the same 400 absorbed photons that the 10 nm patch had, dose must rise from 30 to 120 mJ/cm². At the same power, light-on time becomes **four times longer**. These times exclude moving and measuring the wafer.

> [!question] Faded example: your turn  
> Raise the dose for the 5 nm patch from 30 to only 60 mJ/cm². Find the absorbed count, the spread, the number of spreads to the 70% failure line, and the light-on time.

> [!check]- Answer & Why
>
> - Absorbed count: $100 \times 2 = 200$.
> - Spread: $\sqrt{200} \approx 14$.
> - Failure line: $200 \times 0.3 = 60$ photons below average, so $60/14 \approx 4.2$ spreads.
> - Light-on time: 21.2 s, double the original.
>
> Statistics tables put the failure chance near 1 in 90,000. That is much better than 1 in 700 and still far worse than 1 in a billion. Doubling the dose narrows the relative spread only by a factor of $\sqrt{2}$.

---

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    A["Want finer features"] --> B["Raise NA"]
    A --> C["Shorten wavelength"]
    B --> D["Wider light cone"]
    D -->|"window falls with NA squared"| E["Shallower depth of focus"]
    C -->|"window falls with wavelength"| E
    A --> F["Smaller patches of resist"]
    C --> G["More energy in each photon"]
    F --> H["Fewer photons per patch at a given dose"]
    G --> H
    H --> I["Larger relative spread in counts"]
    I --> J["More stochastic defects"]
    E --> K["Uneven spots print blurred"]
    J --> L["Lower die yield"]
    K --> L
    J -.->|"remedy: more dose"| M["Longer light-on time"]
```

**Why shorter wavelength worsens the count.** A photon's energy rises as wavelength falls. A 13.5 nm photon carries about 14 times the energy of a 193 nm photon. The same dose therefore contains about **14 times fewer** photons.

**Where the simple rules stop**

- The focus shortcut assumes a gentle cone. In water immersion, the same NA means a narrower cone inside the water, which buys back some focus depth.
- The $\sqrt{N}$ rule covers only photon counting. Uneven resist molecules and random chemistry also cause failures, so more dose cannot remove all of them.
- The two prices can interact. A shallow focus window favours thinner resist, and a thinner film generally absorbs fewer photons.

#### Misconception 1: "Better resolution has no downside"

> [!question] Predict  
> Two options each make lines 2 times finer: double NA, or halve the wavelength. Do they cost the same focus depth?

> [!check]- Answer & Why  
> **Refute:** Neither is free, and they are not equal. With $\text{DOF} \propto \lambda/\text{NA}^2$ (where $\propto$ means "scales with"), doubling NA leaves **one quarter** of the window. Halving $\lambda$ leaves **one half**.
>
> **Repair:** Ask of any resolution gain, "Which knob was turned, and what happens to focus depth and photon count?" Halving $\lambda$ also doubles each photon's energy, so a given dose holds half as many.

#### Misconception 2: "The same mask prints identically every time"

> [!question] Predict  
> Two dies get the same mask, tool, resist and dose. One has a missing hole. Must something have been set wrong?

> [!check]- Answer & Why  
> **Refute:** No. The settings fix the **average** number of photons per patch, not the actual number. One patch can receive an unusually low count by chance.
>
> **Repair:** A mask defines the intended pattern. Each exposure is a fresh random draw around it, so reliability is stated as a failure chance per feature.

---

### Contrasting Cases

| Case | What you see | Cause | Does more dose help? |
| --- | --- | --- | --- |
| **Focus failure** | Blur where the surface is too high or low | Focus error exceeds the window | No. It adds photons without flattening the surface |
| **Photon-count failure** | Isolated missing holes or joined lines, differing from die to die | Too few photons in small patches | Yes, partly, at the cost of time |
| **Non-example: mask flaw** | The same fault at the same position in every copy of the mask pattern | A repeatable error in the pattern itself | No. Repair or replace the mask |

**A claim to resist: "A smaller node label means a faster, cheaper chip."** The label is a product name, not a measurement of speed or cost. Even a real gain in printed detail can require more dose, more light-on time and tighter focus control, and may lower yield. Cheaper or faster has to be shown separately, with a stated baseline.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without notes, sketch a light cone and explain why raising NA shrinks depth of focus **twice over**.

> [!check]- Answer & Why  
> A focus error $z$ makes a blur of radius $z \tan\theta$, by similar triangles. Raising NA widens the cone, so blur grows faster with $z$. It also makes the features finer, so less blur is acceptable. Together these give roughly $\lambda/\text{NA}^2$.

> [!question] 2. Discrimination  
> Holes are missing at different positions on each die. A higher-dose resist cuts the rate sharply but does not eliminate the fault. Is this a mask flaw, a focus problem or photon-count randomness?

> [!check]- Answer & Why  
> Mainly **photon-count randomness**. Changing positions argue against a mask flaw, and strong improvement with dose points to counting. The remaining failures could come from resist chemistry, particles or other causes, so further tests are needed.

> [!question] 3. Novel transfer  
> A pitch says: "Our new tool doubles NA at the same wavelength. Lines are half as wide, and with the same dose and light power, yield and exposure speed are unchanged." What is wrong or missing?

> [!check]- Answer & Why
>
> - Exposure light-on time can indeed stay the same at equal dose, power and area.
> - A patch half as wide has a quarter of the area, so it gets a quarter of the photons. Its relative spread **doubles**, and unchanged yield is not credible without evidence.
> - Depth of focus falls to about a quarter. Ask how flatness and resist thickness will be handled.
> - Restoring the photon count would take about 4 times the dose, and so 4 times the light-on time at the same power.
> - Ask for measured failure rates per feature, the dose at which they were measured and the feature size.

> [!question] 4. Spiral link  
> A die has 500 million critical spots, each failing randomly with a chance of 2 in a billion. Other defects give $DA = 0.2$. Assuming the causes are independent, what is the die yield?

> [!check]- Answer & Why  
> $pM = (2 \times 10^{-9}) \times (5 \times 10^{8}) = 1$.
>
> Independent survival chances multiply, so the exponents add:
>
> $$
> Y = e^{-0.2} \times e^{-1} = e^{-1.2} \approx 30\%
> $$
>
> Without the random printing failures, yield would be about 82%.

---

### Retention Anchors

**Primitives**

- **Depth of focus:** the range of surface heights that still prints acceptably.
- **Dose:** light energy delivered per area.
- **Stochastic defect:** a failure caused by chance variation at tiny scales.

**Causal edges**

- Higher NA → wider cone and finer lines → focus window falls roughly as $1/\text{NA}^2$.
- Smaller patch or fewer photons → relative spread rises as $1/\sqrt{N}$ → more random failures.
- Rare failure per spot × huge number of spots → real yield loss, $e^{-pM}$.
- Higher dose → fewer photon-count failures, but longer light-on time at the same power.

**Refuted**

- ~~Better resolution is free.~~ It can cost focus depth, photons per feature and time.
- ~~The same mask prints identically.~~ Each exposure varies by chance around the intended pattern.
