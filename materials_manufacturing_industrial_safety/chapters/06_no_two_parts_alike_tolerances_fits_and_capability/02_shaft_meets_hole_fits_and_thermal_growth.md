## Shaft Meets Hole: Fits and Thermal Growth

### Advance Organizer

**Where you are:** You can already judge whether **one** part is acceptable. Now you will judge what happens when **two** parts are put together.

**Two quick refreshers**

- **Atoms on springs:** Atoms in a solid are held by bonds that act like tiny springs, and a higher temperature means the atoms jiggle more.
- **Variation and tolerance:** No two parts are identical, so a drawing gives a target (**nominal**) size plus a smallest and largest allowed size (the **limits**).

**Words used here**

- A **shaft** is any round part that goes inside another.
- A **hole** (or **bore**) is the round opening that receives it.
- **Diameter** is the distance straight across a circle, through its centre.

**The problem this solves:** Will these two parts slide, spin or grip? Will that change when the machine gets hot or cold?

**Learning path**

1. We need limits first, because every size is a range.
2. Then we find the gap between two ranges.
3. Then we let temperature change the sizes, and so the gap.

All part sizes below are invented practice numbers.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A shaft and a hole are both specified as 19.98 to 20.02 mm, and both pass inspection. Will the shaft always slide into the hole?
> 2. A flat steel ring is heated evenly. Does its central hole get **bigger**, **smaller**, or stay the **same**?

> [!check]- Answer & Why
>
> 1. **No.** A 20.02 mm shaft can meet a 19.98 mm hole. The shaft is then 0.04 mm too big, although both parts are "good".
> 2. **Bigger.** Every distance in the ring grows by the same fraction, including the distance across the hole. It is tempting to think the metal swells inward, and the model below shows why it does not.

### Concrete-to-Abstract Model

#### Step 1: Start with two real joints

An axle turning in a sleeve needs a little room, or it cannot spin. A railway wheel on its axle must **not** turn on it, so the axle is made slightly larger than the hole and forced in.

Both joints are described by one number:

$$
\text{clearance} = \text{hole diameter} - \text{shaft diameter}
$$

| Sign of clearance | Physical meaning | Name |
| --- | --- | --- |
| Positive | There is a gap | **Clearance fit** |
| Negative | The shaft is bigger than the hole | **Interference fit** |

The size of a negative clearance is called the **interference**, or overlap. The two metals do not occupy the same space. The hole stretches a little and the shaft squeezes a little. Their atomic springs push back, and that push grips the joint.

This clearance is measured across the diameter. If the shaft sits in the centre, the gap on each side is half of it.

#### Step 2: Two ranges give two extremes

One pair of parts has one clearance. A production batch has many possible pairs, so check the two extremes:

$$
\text{tightest} = \text{smallest hole} - \text{largest shaft}
$$

$$
\text{loosest} = \text{largest hole} - \text{smallest shaft}
$$

For a hole of 25.000 to 25.021 mm and a shaft of 24.959 to 24.980 mm:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 215" role="img" aria-label="Tightest and loosest clearance on a diameter scale (svg_diagram)" style="max-width:100%;height:auto">  
<title>Tightest and loosest clearance on a diameter scale (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor" text-anchor="middle">  
<text x="340" y="20">Diameter in mm, increasing to the right</text>  
<line x1="40" y1="90" x2="640" y2="90" stroke="currentColor" />  
<rect x="107.5" y="60" width="157.5" height="30" fill="`#3b82f6`" fill-opacity="0.45" stroke="`#3b82f6`" />  
<rect x="415" y="60" width="157.5" height="30" fill="`#f59e0b`" fill-opacity="0.45" stroke="`#f59e0b`" />  
<text x="186" y="50">SHAFT 24.959 to 24.980</text>  
<text x="494" y="50">HOLE 25.000 to 25.021</text>  
<g stroke="currentColor" stroke-dasharray="4 4" stroke-opacity="0.6">  
<line x1="265" y1="90" x2="265" y2="135" />  
<line x1="415" y1="90" x2="415" y2="135" />  
<line x1="107.5" y1="90" x2="107.5" y2="185" />  
<line x1="572.5" y1="90" x2="572.5" y2="185" />  
</g>  
<line x1="265" y1="135" x2="415" y2="135" stroke="currentColor" stroke-width="2" />  
<polygon points="265,135 275,130 275,140" />  
<polygon points="415,135 405,130 405,140" />  
<text x="340" y="126">tightest 0.020</text>  
<line x1="107.5" y1="185" x2="572.5" y2="185" stroke="currentColor" stroke-width="2" />  
<polygon points="107.5,185 117.5,180 117.5,190" />  
<polygon points="572.5,185 562.5,180 562.5,190" />  
<text x="340" y="176">loosest 0.062</text>  
</g>  
</svg>

The **tightest** case uses the two sizes closest together here. The **loosest** uses the two farthest apart. Both results are positive, so every acceptable pair has a gap.

If the tightest result is negative but the loosest is positive, some pairs overlap and others have a gap. This mixed case is called a **transition fit**.

> [!question] Checkpoint 1  
> Hole: 12.000 to 12.018 mm. Shaft: 12.001 to 12.012 mm. Find both extremes and name the fit.

> [!check]- Answer & Why  
> Tightest: $12.000 - 12.012 = -0.012$ mm. Loosest: $12.018 - 12.001 = +0.017$ mm. The signs differ, so it is a transition fit. Whether a joint grips depends on which shaft meets which hole.

#### Step 3: Why heat changes size

Think of one bond as a lopsided spring that is **harder to squash than to stretch**. When the atoms swing more strongly, they move farther outward than inward, so their **average spacing increases**. This growth with temperature is **thermal expansion**.

Every spacing grows by the same fraction. A heated ring therefore becomes a slightly enlarged copy of itself. The circle of atoms around the hole gets longer, so the hole gets wider.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" role="img" aria-label="A heated ring grows, including its hole (svg_diagram)" style="max-width:100%;height:auto">  
<title>A heated ring grows, including its hole (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<circle cx="150" cy="120" r="57.5" fill="none" stroke="currentColor" stroke-opacity="0.25" stroke-width="45" />  
<circle cx="150" cy="120" r="96" fill="none" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="150" cy="120" r="42" fill="none" stroke="`#ef4444`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="218" y1="52" x2="280" y2="52" stroke="currentColor" />  
<text x="288" y="57">hot outer edge: larger</text>  
<line x1="192" y1="120" x2="280" y2="120" stroke="currentColor" />  
<text x="288" y="125">hot hole edge: also larger</text>  
<text x="288" y="180">grey = cold ring</text>  
<text x="288" y="202">dashed = hot (exaggerated)</text>  
</g>  
</svg>

The change in a diameter $D$ is:

$$
\Delta D = \alpha \times D \times \Delta T
$$

- $\Delta D$ means "change in diameter".
- $\Delta T$ means "change in temperature" in °C (negative when cooling).
- $\alpha$ (alpha) is the **expansion coefficient**: the fraction by which a length grows for each 1 °C of warming.

| Material | Rounded typical $\alpha$, per °C, near room temperature |
| --- | --- |
| Steel (plain carbon) | $12 \times 10^{-6}$ |
| Brass | $19 \times 10^{-6}$ |
| Aluminium | $23 \times 10^{-6}$ |

Here $10^{-6}$ means one millionth. Alloys differ, so a real design uses the value on the material's datasheet.

> [!question] Checkpoint 2  
> A brass ring with a 100 mm hole warms by 50 °C. How much wider is the hole?

> [!check]- Answer & Why  
> $\Delta D = 19 \times 10^{-6} \times 100 \times 50 = 0.095$ mm. The hole expands like a solid brass disc of the same diameter would.

#### The invariant: compare the two growths

The rule that always applies to freely expanding parts is:

$$
\text{new clearance} = \text{old clearance} + \Delta D_{\text{hole}} - \Delta D_{\text{shaft}}
$$

- If the hole grows **more** than the shaft, the joint **loosens**.
- If the shaft grows **more** than the hole, the joint **tightens**. A moving joint may **seize**, meaning it jams and can no longer turn or slide.

```mermaid
flowchart TD
    A["Write both pairs of limits"] --> B["Tightest = smallest hole − largest shaft"]
    B --> C["Loosest = largest hole − smallest shaft"]
    C --> D{"Tightest zero or more?"}
    D -- "Yes" --> E["Clearance fit"]
    D -- "No" --> F{"Loosest zero or less?"}
    F -- "Yes" --> G["Interference fit"]
    F -- "No" --> H["Transition fit"]
    E --> I["If temperature changes: add hole growth, subtract shaft growth"]
    G --> I
    H --> I
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: an aluminium plunger that jams

A plunger (the shaft) slides in a steel bore. Limits are given at 20 °C. Both parts then warm to 100 °C.

- Bore: 50.000 to 50.025 mm
- Aluminium plunger: 49.950 to 49.975 mm

**1. Find the cold fit**, because heating changes a starting gap.

- Tightest: $50.000 - 49.975 = 0.025$ mm
- Loosest: $50.025 - 49.950 = 0.075$ mm

It is a clearance fit.

**2. Find each growth separately**, because the materials differ. Here $\Delta T = 80$ °C. Using 50 mm for both is accurate enough, since the small size differences barely affect growth.

- Bore: $12 \times 10^{-6} \times 50 \times 80 = 0.048$ mm
- Plunger: $23 \times 10^{-6} \times 50 \times 80 = 0.092$ mm

**3. Update the gap.** The change is $0.048 - 0.092 = -0.044$ mm.

- Tightest hot: $0.025 - 0.044 = -0.019$ mm
- Loosest hot: $0.075 - 0.044 = +0.031$ mm

**4. Judge.** Some accepted pairs now overlap and will jam, while others still slide. Inspection at 20 °C alone would not reveal this.

**5. Find where trouble starts.** The tightest pair reaches zero gap when the extra plunger growth equals 0.025 mm:

$$
\Delta T = \frac{0.025}{(23-12)\times 10^{-6}\times 50} \approx 45\ ^\circ\text{C}
$$

That is about **65 °C**. A real sliding joint can have trouble earlier, because a lubricating oil film also needs room.

#### Faded practice 1: finish the fit

> [!question] Your turn  
> Hole: 30.000 to 30.021 mm. Pin: 30.028 to 30.041 mm.  
> The first line is started: tightest = smallest hole − largest pin = 30.000 − ___.  
> Complete it, find the loosest case, and name the fit.

> [!check]- Answer & Why  
> Tightest: $30.000 - 30.041 = -0.041$ mm. Loosest: $30.021 - 30.028 = -0.007$ mm. Both are negative, so every pair overlaps: an **interference fit**, with 0.007 to 0.041 mm of interference. Even the loosest pair must be forced or temperature-assisted together.

#### Faded practice 2: heat a ring to fit it

> [!question] Your turn  
> A steel ring has a hole of 80.000 to 80.030 mm. A steel shaft measures 80.051 to 80.070 mm. The shaft stays at 20 °C.  
> To what temperature must the ring be heated so that **every** pair has at least 0.020 mm clearance during assembly?

> [!check]- Answer & Why  
> The hardest pair has $80.000 - 80.070 = -0.070$ mm. The hole must remove that overlap **and** add 0.020 mm, so it must grow 0.090 mm.
>
> $$
> \Delta T = \frac{0.090}{12\times10^{-6}\times 80} \approx 94\ ^\circ\text{C}
> $$
>
> Heat the ring to at least about **114 °C**. Design for the tightest pair, because if it goes on, all the others will. The ring must go on quickly: heat passing into the shaft makes the shaft grow too. On cooling, the ring shrinks and grips. This is often called a **shrink fit**, a way of assembling an interference fit.

#### Misconception repair: "A tolerance only concerns its own part"

Keep **one** shaft drawing, 19.980 to 20.000 mm, and change only its partner:

| Hole limits | Tightest | Loosest | What the same shaft does |
| --- | --- | --- | --- |
| 20.010 to 20.030 | +0.010 | +0.050 | Always has a gap |
| 19.960 to 19.975 | −0.040 | −0.005 | Always grips |
| 19.990 to 20.010 | −0.010 | +0.030 | Depends on the pair |

The shaft's tolerance alone cannot tell you how the joint behaves. **Fit belongs to the pair**, and temperature and material can change it after both parts have passed inspection.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A learner says, "Heating a ring pushes metal into the hole, so the hole shrinks." Correct this using atoms and bonds.

> [!check]- Answer & Why  
> Heating makes atoms swing more on their lopsided bond springs, so average spacing increases in every direction. That includes the spacing **around** the rim of the hole. A longer rim means a wider hole. The ring scales up as a whole.

> [!question] B. New situation  
> An aluminium pulley is held on a steel shaft by interference. At 20 °C:
>
> - Pulley hole: 39.970 to 39.986 mm
> - Shaft: 40.002 to 40.013 mm
>
> Both run at 90 °C. Does the pulley stay gripped? At what temperature does the weakest joint stop gripping? Ignore any effects of spinning.

> [!check]- Answer & Why  
> **Cold:** tightest $= 39.970 - 40.013 = -0.043$ mm. Loosest $= 39.986 - 40.002 = -0.016$ mm. It is an interference fit.
>
> **Growth over 70 °C:**
>
> - Hole: $23\times10^{-6}\times40\times70 = 0.064$ mm
> - Shaft: $12\times10^{-6}\times40\times70 = 0.034$ mm
>
> The clearance rises by about 0.031 mm.
>
> **Hot:** the extremes become about $-0.012$ mm and $+0.015$ mm. The tightest pair still grips, though less strongly. The loosest has a gap, so its pulley can slip.
>
> **Grip is lost** in the weakest joint when the growth difference reaches 0.016 mm:
>
> $$
> \Delta T = \frac{0.016}{11\times10^{-6}\times40} \approx 36\ ^\circ\text{C}
> $$
>
> That is about **56 °C**. The hole is in the faster-growing material, so heating loosens the joint. A design needs enough interference at its **hottest** temperature, without overstressing the parts when cold.

### Retention Anchors

**Core primitives**

- Clearance = hole − shaft.
- Tightest = smallest hole − largest shaft.
- Loosest = largest hole − smallest shaft.
- Growth $= \alpha D \Delta T$.

**Causal chain**

Hotter → stronger atomic swinging → wider average spacing → every dimension grows → the difference in growth changes the fit.

**Boundary conditions**

- **Same material, same temperature change:** the gap or overlap changes only by a tiny proportional amount, so the fit is essentially unchanged.
- **Same material, different temperatures:** the fit **can** change. A hot shaft in a cool housing tightens.
- **Parts that cannot expand freely:** blocked growth produces stress, so the free-growth rule alone is not enough.
- **Large interference:** it can permanently deform a ductile part or crack a brittle one.
- **Wide temperature ranges and plastics:** $\alpha$ can vary with temperature, and common plastics usually expand several times more than steel.
