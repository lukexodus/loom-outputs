## Waves that add and cancel

### Advance Organizer

You are building a toolkit for judging chip and factory proposals. This unit adds waves, which matter in two places you will meet later:

- **Printing chips.** Light carries a pattern from a stencil onto the chip, and light is a wave, so it spreads and overlaps.
- **Measuring position.** Some precision machines track movement by watching two light waves add and cancel.

Two refreshers:

- **From millimeters to nanometers:** $1\ \text{µm} = 1000\ \text{nm}$, and $1\ \text{nm} = 10^{-9}\ \text{m}$.
- **Reading curves without calculus:** read the axes first, then the trend, then the slope (how much the curve changes per step).

The one skill to take away: **predict whether two waves reinforce or cancel from how much farther one traveled, counted in wave-lengths.**

> [!question] Entry Prediction  
> **A.** Two fingers tap a pan of water at exactly the same moments, making ripples whose crests (high points) are 4 cm apart. A spot P is 20 cm from one finger and 26 cm from the other. Compared with using one finger, does the water at P move more, less, or about the same?
>
> **B.** You shine a laser pointer through a slit and keep narrowing the slit. Does the bright patch on a far wall keep getting narrower?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> **A. Much less, nearly still.** One ripple travels 6 cm farther, which is one and a half crest spacings. Its crest arrives just as the other ripple's trough (low point) arrives.
>
> **B. Only at first.** Once the slit is narrow enough, the patch gets *wider* as you narrow further. Both results are explained below.

---

### Intuition to Formalism

#### Step 1: The concrete scene

Watch a cork floating on water. One ripple pushes it up, then down, then up. With two ripples arriving, the cork gets both pushes at once:

| Ripple 1 pushes | Ripple 2 pushes | Cork does |
| --- | --- | --- |
| up 1 mm | up 1 mm | rises 2 mm |
| up 1 mm | down 1 mm | stays put |
| down 1 mm | down 1 mm | drops 2 mm |

The rule is plain addition, with up counted as positive and down as negative. To use it at every moment, we need a way to describe the up-and-down shape.

#### Step 2: Sine, a ratio from a triangle

Picture a straight ramp. It is 10 m long *measured along the slope* and rises 5 m. It meets the ground at an angle of 30 degrees (30°), where a square corner is 90°.

The **sine** of an angle in a right triangle (one with a square corner) is:

$$
\sin(\text{angle}) = \frac{\text{side facing the angle}}{\text{longest side}}
$$

For the ramp, $\sin 30^\circ = 5/10 = 0.5$. A ramp twice as long at the same angle rises twice as high, so the ratio stays 0.5. Sine depends on the angle, not on the size of the triangle.

To go past 90°, picture a dot going around a wheel. Its sine is **its height above the center divided by the wheel's radius**. Below the center, the height counts as negative.

| Angle | 0° | 30° | 90° | 150° | 180° | 270° | 360° |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sine | 0 | 0.5 | 1 | 0.5 | 0 | −1 | 0 |

The values rise, fall, go negative and return, then repeat. That is the shape of a smooth wave. On your calculator, set degree mode (often shown as DEG) and check that $\sin 30$ gives 0.5.

#### Step 3: Wavelength and phase

<svg viewBox="0 0 500 220" width="100%" role="img" aria-label="A smooth wave showing two full cycles, with one wavelength marked from crest to crest and phase angles marked below">  
 <title>Wavelength and phase (svg_diagram)</title>  
 <line x1="50" y1="100" x2="460" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
 <path d="M50 100 C86.4 20 113.6 20 150 100 C186.4 180 213.6 180 250 100 C286.4 20 313.6 20 350 100 C386.4 180 413.6 180 450 100" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <line x1="100" y1="25" x2="300" y2="25" stroke="`#d9480f`" stroke-width="2" />  
 <line x1="100" y1="18" x2="100" y2="40" stroke="`#d9480f`" stroke-width="2" />  
 <line x1="300" y1="18" x2="300" y2="40" stroke="`#d9480f`" stroke-width="2" />  
 <text x="200" y="18" text-anchor="middle" font-size="13" fill="currentColor">one wavelength λ</text>  
 <text x="100" y="55" text-anchor="middle" font-size="12" fill="currentColor">crest</text>  
 <text x="200" y="154" text-anchor="middle" font-size="12" fill="currentColor">trough</text>  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="50" y="192">0°</text><text x="100" y="192">90°</text><text x="150" y="192">180°</text><text x="200" y="192">270°</text><text x="250" y="192">360°</text>  
 </g>  
 <text x="250" y="212" text-anchor="middle" font-size="12" fill="currentColor">distance along the wave → (phase of first cycle shown)</text>  
</svg>

- **Wavelength**, written λ (the Greek letter lambda), is the distance after which the shape repeats, for example crest to next crest.
- **Phase** is *where in its cycle* a wave is, written as an angle. 0° is the start going up, 90° is a crest, 270° is a trough.

One wavelength of travel equals 360° of phase. So half a wavelength is 180°, and it turns a crest into a trough.

#### Step 4: Add two waves

Take two waves of equal **peak height** 1 (the most each rises above the middle). Wave B lags behind wave A. Add them moment by moment:

| Phase of A | 0° | 45° | 90° | 135° | 180° | Biggest size of sum |
| --- | --- | --- | --- | --- | --- | --- |
| A alone | 0 | 0.71 | 1 | 0.71 | 0 | 1 |
| A + B, in step | 0 | 1.41 | 2 | 1.41 | 0 | **2** |
| A + B, B lags ¼ wavelength | −1 | 0 | 1 | 1.41 | 1 | **1.41** |
| A + B, B lags ½ wavelength | 0 | 0 | 0 | 0 | 0 | **0** |

The second half of the cycle repeats these sizes with the signs flipped.

#### Step 5: The invariant rule

Let Δ (the Greek letter delta, here "difference") be the extra distance one wave traveled. Count it in wavelengths:

$$
N = \frac{\Delta}{\lambda}
$$

- $N = 0, 1, 2, 3, \dots$: **constructive interference**. Crests meet crests and the waves reinforce.
- $N = 0.5, 1.5, 2.5, \dots$: **destructive interference**. Crests meet troughs and the waves cancel.
- Anything between gives a partial result.

"Interference" is the name for this adding of overlapping waves. It does not mean something is jamming something else.

The rule as written needs three things:

1. Both waves have the **same wavelength**.
2. They **start in step** (same phase at the source) and stay that way.
3. For *complete* cancellation, they arrive with **equal peak height**. In the pan, ripples shrink as they travel, so P is nearly still rather than perfectly still.

```mermaid
flowchart TD
    A["Two waves, same wavelength, steady timing"] --> B["Find extra distance Δ"]
    B --> C["Compute N = Δ ÷ λ"]
    C --> D["Add any head start at the source, in cycles"]
    D --> E{"Leftover fraction of a cycle?"}
    E -->|"0"| F["Crest meets crest: reinforce"]
    E -->|"0.5"| G["Crest meets trough: cancel"]
    E -->|"Other"| H["Partial result"]
```

---

### Where the sine earns its place: two openings

Send one laser wave onto a barrier with two narrow openings a distance $d$ apart. Each opening acts as a new source, and the two start in step. Look at a direction tilted by angle θ (theta) from straight ahead, toward a screen very far away compared with $d$. The two paths are then almost parallel.

<svg viewBox="0 0 470 265" width="100%" role="img" aria-label="Two openings separated by d send parallel paths at angle theta; a right triangle shows the lower path is longer by d times sine theta">  
 <title>Extra distance from two openings (svg_diagram)</title>  
 <line x1="120" y1="20" x2="120" y2="70" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="90" x2="120" y2="210" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="230" x2="120" y2="260" stroke="currentColor" stroke-width="6" />  
 <line x1="120" y1="80" x2="250" y2="5" stroke="currentColor" stroke-width="2" />  
 <line x1="120" y1="220" x2="310" y2="110" stroke="currentColor" stroke-width="2" />  
 <line x1="120" y1="80" x2="180.6" y2="185" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <line x1="120" y1="220" x2="180.6" y2="185" stroke="`#d9480f`" stroke-width="5" />  
 <polyline points="171.9,190 166.9,181.3 175.6,176.3" fill="none" stroke="currentColor" stroke-width="1.2" />  
 <line x1="120" y1="220" x2="230" y2="220" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
 <path d="M120 115 A35 35 0 0 0 137.5 110.3" fill="none" stroke="currentColor" />  
 <path d="M155 220 A35 35 0 0 0 150.3 202.5" fill="none" stroke="currentColor" />  
 <g font-size="14" fill="currentColor">  
 <text x="126" y="133">θ</text>  
 <text x="162" y="214">θ</text>  
 <text x="96" y="155">d</text>  
 <text x="60" y="84">top</text>  
 <text x="42" y="224">bottom</text>  
 <text x="240" y="205">thick side = extra distance</text>  
 <text x="240" y="224">Δ = d × sin θ</text>  
 <text x="300" y="100">to far screen</text>  
 </g>  
</svg>

Drop a line from the top opening that meets the bottom path at a square corner. In that small triangle, $d$ is the longest side and the extra distance faces angle θ. From the sine definition:

$$
\sin\theta = \frac{\Delta}{d} \quad\Rightarrow\quad \Delta = d \sin\theta
$$

#### Worked example

**Given:** $\lambda = 500$ nm and $d = 2000$ nm. Is the direction $\theta = 30^\circ$ bright or dark?

1. **Find the extra distance**, because only the *difference* in travel changes the relative phase. $\Delta = 2000 \times \sin 30^\circ = 1000$ nm.
2. **Count it in wavelengths**, because 1000 nm means nothing until compared with the repeat length. $N = 1000/500 = 2$.
3. **Read the leftover.** A whole number means crest meets crest, so this direction is **bright**.

For a direction with $\sin\theta = 0.125$ (about 7°), $\Delta = 250$ nm and $N = 0.5$, so it is **dark**. Sweeping across the screen therefore gives alternating bright and dark stripes.

#### Faded example

> [!question] Your turn  
> $\lambda = 600$ nm, $d = 3000$ nm, $\theta = 30^\circ$.
>
> 1. $\Delta = 3000 \times \sin 30^\circ =$ ____
> 2. $N =$ ____
> 3. Bright or dark, and why?

> [!check]- Answer & Why  
> $\Delta = 1500$ nm and $N = 2.5$. The leftover half cycle puts a crest on a trough, so the direction is **dark**. The 2 whole cycles make no difference because the wave shape repeats after each one.

---

### First-Principles Mechanism & Misconceptions

#### Why waves can cancel

A wave is a disturbance that goes above *and below* an undisturbed level. Where two overlap, the disturbances add, signs included. In water that is height. In sound it is air pressure above and below normal. In light it is an electric push that alternates in direction.

#### Misconception 1: "Adding two waves always makes a bigger wave"

> [!question] Predict  
> Two equal waves in step at the source arrive with $N = 0.4$. Is the combined wave bigger or smaller than **one** wave alone?

> [!check]- Answer & Why  
> **Smaller**, about 0.6 of one wave. $N = 0.4$ is close to the cancelling value 0.5, so the two mostly push in opposite directions.

**Refute it with the curve.**

<svg viewBox="0 0 500 230" width="100%" role="img" aria-label="Combined peak height against extra distance in wavelengths: 2 at whole numbers, 0 at half numbers, with a reference line at one wave alone">  
 <title>Combined peak height versus N (svg_diagram)</title>  
 <line x1="60" y1="180" x2="470" y2="180" stroke="currentColor" />  
 <line x1="60" y1="30" x2="60" y2="180" stroke="currentColor" />  
 <line x1="60" y1="110" x2="460" y2="110" stroke="currentColor" stroke-dasharray="4 4" />  
 <polyline points="60,40 85,50.6 110,81 135,126.4 160,180 185,126.4 210,81 235,50.6 260,40 285,50.6 310,81 335,126.4 360,180 385,126.4 410,81 435,50.6 460,40" fill="none" stroke="`#d9480f`" stroke-width="2.5" />  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="60" y="196">0</text><text x="160" y="196">0.5</text><text x="260" y="196">1</text><text x="360" y="196">1.5</text><text x="460" y="196">2</text>  
 <text x="48" y="184">0</text><text x="48" y="114">1</text><text x="48" y="44">2</text>  
 <text x="260" y="218">N = extra distance ÷ wavelength</text>  
 </g>  
 <text x="66" y="22" font-size="12" fill="currentColor">combined peak height (dashed line = one wave alone)</text>  
</svg>

The curve drops below the dashed line for part of every cycle. At $N = 1/3$ the sum is exactly as big as one wave, and between $1/3$ and $2/3$ it is smaller.

**Repair:** waves do not pile up like sand. They add like positive and negative numbers.

**Where does the energy go?** For a given kind of wave, the power it delivers grows with the *square* of peak height. A bright stripe from two equal openings is therefore 4 times as bright as one opening alone at that spot, and a dark stripe gets 0. Averaged over the stripes it is 2 times, so the light is redistributed, not destroyed.

#### Misconception 2: "Light casts a sharp shadow through a gap of any size"

> [!question] Predict  
> A red laser ($\lambda = 650$ nm) passes through a gap 1300 nm wide. Does the light continue as a 1300 nm-wide beam?

> [!check]- Answer & Why  
> **No.** It fans out widely. Its main bright fan reaches about 30° to each side of straight ahead.

**Why it spreads.** A useful and well-tested model treats every point across the gap as a tiny source, all in step. Now split a gap of width $w$ into a top half and a bottom half:

1. Pair the top point of the top half with the top point of the bottom half. They are $w/2$ apart.
2. In direction θ, their extra distance is $(w/2)\sin\theta$.
3. If that equals $\lambda/2$, the pair cancels.
4. Every other matching pair is also $w/2$ apart, so **all** pairs cancel together.

This gives the first dark direction on each side of the bright center:

$$
\frac{w}{2}\sin\theta = \frac{\lambda}{2} \quad\Rightarrow\quad \sin\theta = \frac{\lambda}{w}
$$

Note that the two *edges* of the gap differ by a whole wavelength here, yet the result is dark. The whole-number rule is for **two** sources. A wide gap is many sources, so you must pair them up.

To get θ from its sine, use the calculator's $\sin^{-1}$ key, which runs sine backwards.

| Gap width $w$ (red light, 650 nm) | $\lambda/w$ | First dark direction θ |
| --- | --- | --- |
| 65,000 nm (65 µm) | 0.01 | about 0.6° |
| 6500 nm | 0.1 | about 6° |
| 1300 nm | 0.5 | 30° |
| 650 nm | 1 | 90° (spreads over the whole far side) |

Even the 65 µm gap spreads: on a wall 1 m away, the central patch is about 2 cm wide, roughly 300 times the gap.

**Repair:** compare the gap with the wavelength. A gap far wider than λ gives a *nearly* sharp beam over short distances. A gap near λ in size spreads the wave strongly. This is why you can hear someone around a doorway but not see them: many speech sounds have wavelengths comparable to the doorway, while the doorway is over a million light wavelengths wide.

The result $\sin\theta = \lambda/w$ assumes a single wavelength, a straight-on wave and a screen far away compared with $w$. For gaps narrower than λ, there is no dark direction, and this simple picture says little about how much light gets through.

#### A caution about "nanometer" chip names

Chip printing uses ultraviolet light (wavelengths shorter than visible light), such as 193 nm, and extreme ultraviolet at 13.5 nm. Spreading is one reason shorter wavelengths help draw finer patterns.

But a product generation called "3 nm" is a **name**, not a ruler measurement of one part of the chip. Do not put it into $\lambda/w$, and do not treat a smaller label as proof of a proportionally faster or cheaper chip.

---

### Contrasting Cases

| Case | What sets the phase difference | Result | Lesson |
| --- | --- | --- | --- |
| Two-finger ripples | Unequal path lengths | Fixed still lines and lively lines | Position decides reinforce or cancel |
| Noise-cancelling headphones | Electronics make an opposite wave, equivalent to half a cycle shift | Steady hum gets much quieter | A shift can be built in at the source |
| Laser position sensor | A moving mirror changes one path | Brightness cycles as the machine moves | Tiny movements become countable |
| **Non-example:** two desk lamps | Timing jumps randomly, far faster than the eye follows | Brightness adds, with no stripes | Overlap alone does not give a steady pattern |

#### Case study: the factory sensor that was precisely wrong

A laser beam is split in two. One part bounces off a fixed mirror and the other off a mirror on a moving machine table, then they are recombined. Moving the table by $x$ changes the **round trip** by $2x$. So one full bright → dark → bright cycle means $2x = \lambda$, or $x = \lambda/2$.

With a 633 nm laser, each cycle is about 316 nm of movement.

The controlling software multiplies the number of cycles by the wavelength it *assumes*. But the wavelength in air depends on the air. Warming by 1 °C stretches it by about one part in a million. Over 300 mm of travel, that is about 300 nm of error, nearly one full cycle.

A detailed computer copy of the machine (often sold as a "digital twin") that keeps the old wavelength will report the wrong position very consistently. The repair is physical knowledge: measure the air's temperature and pressure and correct λ, or control the air.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each answer.

> [!question] 1. Mechanism recall  
> Explain to a friend how light plus light can give darkness. Name the three things needed for complete, steady cancellation using the path-difference rule.

> [!check]- Answer & Why  
> A wave swings both ways around an undisturbed level, and overlapping swings add with their signs. Equal and opposite swings sum to zero at every moment.
>
> You need the same wavelength, a steady timing relationship (in step at the source for the rule as written) and equal peak heights. The extra distance must be 0.5, 1.5, 2.5, … wavelengths.

> [!question] 2. Discrimination  
> $\lambda = 500$ nm and all waves have equal peak height. Classify each:  
> (a) in step, $\Delta = 1500$ nm  
> (b) in step, $\Delta = 1750$ nm  
> (c) in step, $\Delta = 2125$ nm  
> (d) sources **half a cycle out of step**, $\Delta = 1000$ nm

> [!check]- Answer & Why
>
> - (a) $N = 3$: reinforce, since whole cycles keep crest on crest.
> - (b) $N = 3.5$: cancel, since the leftover half cycle puts crest on trough.
> - (c) $N = 4.25$: partial, 1.41 times one wave, like the quarter-wavelength row.
> - (d) $N = 2$ plus a 0.5 head start: cancel. Path difference is only part of the phase difference.

> [!question] 3. Transfer: the printing pitch  
> A presenter says: "We use 193 nm light, so a 386 nm opening in our stencil casts an exact 386 nm copy on a surface far behind it, with no lenses needed." Evaluate this.

> [!check]- Answer & Why  
> It is false. $\sin\theta = 193/386 = 0.5$, so the first dark direction is at 30° on each side. The light fans out, and the patch grows wider with distance. A short wavelength reduces spreading only *relative to the opening size*, and here the opening is just two wavelengths wide. Real printing tools need carefully designed optics to form an image.

> [!question] 4. Transfer: the position sensor  
> The 633 nm sensor counts 1000 full brightness cycles. How far did the mirror move? What would you check before trusting the last few hundred nanometers?

> [!check]- Answer & Why  
> $1000 \times 316.5\ \text{nm} = 316{,}500\ \text{nm}$, about 0.317 mm. Dividing λ by 2 accounts for the beam traveling there **and** back.
>
> Check that the assumed wavelength matches the actual air temperature and pressure, and that vibration of the "fixed" mirror is not being counted as table movement. The sensor only knows the *difference* between the two paths.

> [!question] 5. Spiral link: reading a curve  
> A light detector reads brightness, not peak height. For two equal waves (one wave alone = 1):
>
| $N$ | 0 | 0.125 | 0.25 | 0.375 | 0.5 |
| --- | --- | --- | --- | --- | --- |
| Brightness | 4 | 3.41 | 2 | 0.59 | 0 |
>
> Where does a tiny change in $N$ show up most clearly, and where is it hardest to see?

> [!check]- Answer & Why  
> It is clearest around $N = 0.25$, where the slope is steepest: each 0.125 step changes brightness by about 1.41. It is hardest near 0 and 0.5, where the curve flattens and a step changes it by only about 0.59 (and even less for smaller steps right at the peak or bottom).
>
> So a sensor working halfway between bright and dark responds best to small movements. Near a flat part, the same electrical noise can hide a larger movement.

---

### Retention Anchors

**Primitives**

- **Sine:** side facing the angle ÷ longest side (extended past 90° with the wheel).
- **Wavelength λ:** distance after which the wave repeats.
- **Phase:** position within the cycle, where 360° is one wavelength.
- **Constructive / destructive:** overlapping waves reinforce or cancel.

**Causal edges**

- Extra distance ÷ λ → phase difference → reinforce, cancel or partial.
- Two openings: $\Delta = d\sin\theta$ → stripes.
- One gap: first dark at $\sin\theta = \lambda/w$ → narrower gap, wider spread.
- Mirror moves $\lambda/2$ → one brightness cycle.
- Wrong assumed λ → wrong reported position.

**Refuted**

- "Two waves always make a bigger wave." Heights add with signs.
- "Gaps always cast sharp shadows." Compare gap width with wavelength.
