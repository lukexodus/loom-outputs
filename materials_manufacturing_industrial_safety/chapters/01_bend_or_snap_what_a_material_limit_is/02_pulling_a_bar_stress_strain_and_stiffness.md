## Pulling a Bar: Stress, Strain and Stiffness

### Advance Organizer

**Where you are:** Chapter 1 asks what a material limit is. The last unit showed parts breaking when they seemed to be within their limits. Before you can judge any limit, you need numbers that describe the **material**, whatever the size of the part.

**What you already have:**

- **Load shared over area:** the same force on a smaller area gives a larger load on each mm².
- **Reading a curve:** the slope of a straight line is its rise divided by its run.
- **Broken below the limit:** a part can fail under a load below what it was designed to take.

**Problem solved here:** you test a short rod in a workshop and want to predict how far a long, thick one will stretch on site.

> [!question] Entry Prediction  
> Two rods have the same size and carry the same modest pull. One is ordinary steel. The other is a special steel that can take five times as much before it breaks. Both spring back when unloaded.
>
> Does the special steel stretch about one fifth as much, the same amount, or more? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **About the same amount.** How much load a material survives and how much it stretches under a smaller load are separate properties. Both steels are mostly iron, so the pull is stretching much the same iron-to-iron atomic "springs". The rest of this unit turns that into numbers.

### Concrete-to-Abstract Model

#### A sagging canopy

Picture a canopy over a loading bay, held up by steel **tie rods** (rods that support something by being pulled). Nothing snaps, but the rods stretch, the outer edge drops, and rainwater runs toward the building instead of away. The design has failed even though nothing broke.

So how far does a rod stretch? Suppose you pull three rods of the same steel with the same 10,000 N:

| Rod | Original length | Cross-sectional area | Measured stretch |
| --- | --- | --- | --- |
| A | 1,000 mm | 100 mm² | 0.50 mm |
| B | 2,000 mm | 100 mm² | 1.00 mm |
| C | 1,000 mm | 200 mm² | 0.25 mm |

- **Twice the length, twice the stretch.** Every millimetre of rod stretches a little, and B has twice as many millimetres.
- **Twice the area, half the stretch.** C has twice as many atomic springs side by side to share the force.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 190" role="img" aria-label="A bar fixed at the left and pulled to the right, showing original length, stretch, force and cross-sectional area" style="max-width:100%;height:auto;color:inherit">  
<title>A bar in tension (svg_diagram)</title>  
<line x1="40" y1="30" x2="40" y2="120" stroke="currentColor" stroke-width="6" />  
<rect x="43" y="55" width="260" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="303" y="55" width="40" height="40" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="180" y1="55" x2="180" y2="95" stroke="currentColor" stroke-width="5" />  
<text x="180" y="44" text-anchor="middle" font-size="13" fill="currentColor">cut face: area A</text>  
<line x1="345" y1="75" x2="420" y2="75" stroke="currentColor" stroke-width="3" />  
<polygon points="432,75 418,68 418,82" fill="currentColor" />  
<text x="440" y="80" font-size="15" fill="currentColor">F</text>  
<line x1="43" y1="125" x2="303" y2="125" stroke="currentColor" />  
<line x1="43" y1="118" x2="43" y2="132" stroke="currentColor" />  
<line x1="303" y1="118" x2="303" y2="132" stroke="currentColor" />  
<line x1="343" y1="118" x2="343" y2="132" stroke="currentColor" />  
<line x1="303" y1="125" x2="343" y2="125" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="173" y="146" text-anchor="middle" font-size="13" fill="currentColor">original length L₀</text>  
<text x="323" y="146" text-anchor="middle" font-size="13" fill="currentColor">stretch ΔL</text>  
<text x="240" y="178" text-anchor="middle" font-size="12" fill="currentColor">Stretch is hugely exaggerated</text>  
</svg>

#### Removing the size of the rod

**Stress** is the force divided by the cross-sectional area that carries it. It is written $\sigma$ ("sigma"):

$$
\sigma = \frac{F}{A}
$$

It is the load-per-area arithmetic from the stiletto unit, now applied *inside* the bar, across an imaginary cut. The unit is MPa, which means N/mm².

**Strain** is the stretch divided by the original length. It is written $\varepsilon$ ("epsilon"), and $\Delta L$ means "change in length":

$$
\varepsilon = \frac{\Delta L}{L_0}
$$

Millimetres divided by millimetres cancel, so strain has no unit. A strain of 0.001 means each millimetre grew by 0.001 mm, or 0.1%.

Now redo the table:

| Rod | Stress $F/A$ | Strain $\Delta L/L_0$ | Stress ÷ strain |
| --- | --- | --- | --- |
| A | 100 MPa | 0.0005 | 200,000 MPa |
| B | 100 MPa | 0.0005 | 200,000 MPa |
| C | 50 MPa | 0.00025 | 200,000 MPa |

#### The invariant: stiffness

The last column does not change. It is the **elastic modulus**, written $E$, the measure of a material's **stiffness**. "Elastic" means the part springs back to its original length when unloaded.

$$
E = \frac{\sigma}{\varepsilon}
$$

On a graph of stress against strain, $E$ is the slope of the straight part that starts at zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 300" role="img" aria-label="Stress against strain: the steel line is much steeper than the aluminium line" style="max-width:100%;height:auto;color:inherit">  
<title>Stiffness is the slope (svg_diagram)</title>  
<line x1="70" y1="250" x2="400" y2="250" stroke="currentColor" />  
<line x1="70" y1="250" x2="70" y2="30" stroke="currentColor" />  
<line x1="70" y1="250" x2="370" y2="50" stroke="currentColor" stroke-width="3" />  
<line x1="70" y1="250" x2="370" y2="180" stroke="currentColor" stroke-width="3" stroke-dasharray="7 4" />  
<polyline points="220,150 370,150 370,50" fill="none" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="295" y="166" text-anchor="middle" font-size="12" fill="currentColor">run 0.0005</text>  
<text x="378" y="104" font-size="12" fill="currentColor">rise 100 MPa</text>  
<text x="370" y="42" text-anchor="middle" font-size="13" fill="currentColor">steel</text>  
<text x="378" y="184" font-size="13" fill="currentColor">aluminium</text>  
<text x="62" y="54" text-anchor="end" font-size="12" fill="currentColor">200</text>  
<text x="62" y="254" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="370" y="266" text-anchor="middle" font-size="12" fill="currentColor">0.001</text>  
<text x="220" y="286" text-anchor="middle" font-size="13" fill="currentColor">strain (no unit)</text>  
<text x="76" y="24" font-size="13" fill="currentColor">stress (MPa)</text>  
</svg>

For steel, rise over run is $100 / 0.0005 = 200{,}000$ MPa. Because such numbers are large, they are usually given in **GPa** (gigapascals), where 1 GPa = 1,000 MPa.

| Material | Typical $E$ (rounded) |
| --- | --- |
| Steel | 200 GPa |
| Copper | 120 GPa |
| Aluminium | 70 GPa |
| Window glass | 70 GPa |
| Nylon fishing line | 3 GPa |

The chain for predicting a stretch is:

```mermaid
flowchart LR
    F["Force F"] --> S["Stress = F ÷ A"]
    A["Area A"] --> S
    S --> EPS["Strain = stress ÷ E"]
    MOD["Material stiffness E"] --> EPS
    EPS --> D["Stretch = strain × L₀"]
    L["Original length L₀"] --> D
```

**Boundary condition:** $E$ works only on the straight part of the graph. Push far enough and the line bends or the part breaks. The next unit deals with that edge.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a steel tie rod

A round steel rod, 16 mm in diameter and 3 m long, carries 30 kN (kilonewtons; 1 kN = 1,000 N). Test data show its graph is straight up to at least 200 MPa. $E = 200$ GPa. How far does it stretch?

**Step 1: Match the units.** $F = 30{,}000$ N, $L_0 = 3{,}000$ mm, $E = 200{,}000$ MPa.  
*Why:* using N and mm throughout makes stress come out in MPa.

**Step 2: Find the area.**

$$
A = \pi \times 8^2 = 201.1 \text{ mm}^2
$$

*Why:* the circle formula uses the radius, which is half the 16 mm diameter.

**Step 3: Find the stress.**

$$
\sigma = \frac{30{,}000}{201.1} = 149.2 \text{ MPa}
$$

*Why:* this is what each mm² of the steel experiences. It is below 200 MPa, so $E$ may be used.

**Step 4: Find the strain.**

$$
\varepsilon = \frac{149.2}{200{,}000} = 0.000746
$$

*Why:* rearranging $E = \sigma/\varepsilon$ gives the fraction by which each millimetre grows.

**Step 5: Scale up to the whole length.**

$$
\Delta L = 0.000746 \times 3{,}000 = 2.24 \text{ mm}
$$

*Why:* all 3,000 mm stretch by that same fraction.

#### Faded practice: swap in aluminium

> [!question] Complete the missing steps  
> Use the same size of rod and the same 30 kN, but in aluminium ($E = 70$ GPa), with a graph that is straight to at least 200 MPa.
>
> 1. Area = 201.1 mm² (given).
> 2. Stress = ?
> 3. Strain = ?
> 4. Stretch = ?
> 5. What diameter would the aluminium rod need to stretch only as much as the steel one?

> [!check]- Answer & Why  
> 2. **149.2 MPa.** Stress depends only on force and area, so changing the material does not change it.  
> 3. $149.2 / 70{,}000 =$ **0.00213**. The less stiff material strains more at the same stress.  
> 4. $0.00213 \times 3{,}000 =$ **6.39 mm**, about 2.9 times the steel stretch, matching $200/70$.  
> 5. The area must be $200/70 = 2.86$ times larger. Area grows with diameter squared, so diameter grows with the square root: $16 \times \sqrt{2.86} =$ **27.0 mm**. A less stiff material can still make an equally stiff *part* if the part is thicker.

#### Misconception repair: "stiffer means stronger"

It does not. Here "stronger" means able to take more stress before breaking. The values below are rounded and typical, and real products vary. Glass in particular depends heavily on surface scratches.

| Material | Stiffness $E$ | Rough breaking stress |
| --- | --- | --- |
| Window glass | 70 GPa | 50 MPa |
| Nylon fishing line | 3 GPa | 700 MPa |
| Ordinary structural steel | 200 GPa | 400 MPa |
| Piano wire (steel) | 200 GPa | 2,000 MPa |

- **Glass against nylon:** glass is over 20 times stiffer, yet the fishing line takes far more stress before breaking.
- **Steel against steel:** the stiffness is the same, but the breaking stress differs about fivefold.

**Stiffness** answers "how much does it stretch under this stress?" **Strength** answers "how much stress can it take?" The slope of the straight part does not tell you the second answer.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Why can a test on a short, thin rod predict the stretch of a 20 m, thick rod of the same material? Use the words *stress*, *strain* and *stiffness*.

> [!check]- Answer & Why  
> Dividing force by area gives **stress**, which removes the effect of thickness. Dividing stretch by original length gives **strain**, which removes the effect of length. Their ratio is the **stiffness** $E$, which belongs to the material. For the 20 m rod, calculate its stress, divide by $E$ to get strain, then multiply by 20,000 mm. This holds only while the stress stays on the straight part of the graph.

> [!question] Judge a proposed fix  
> An ordinary steel hanger rod is 12 mm in diameter and 4 m long, and carries 15 kN. It must stretch no more than 2 mm. Assume both steels below have $E = 200$ GPa and straight graphs to at least 200 MPa.
>
> - **Fix 1:** same size, in a steel five times as strong.
> - **Fix 2:** ordinary steel, 14 mm in diameter.
>
> Which fix meets the requirement? What does your calculation *not* tell you?

> [!check]- Answer & Why  
> **Current rod and Fix 1:** $A = 113.1$ mm², $\sigma = 132.6$ MPa, $\varepsilon = 0.000663$, $\Delta L = 2.65$ mm. Fix 1 changes none of the inputs (force, area, length or $E$), so it **fails**. The extra strength buys no reduction in stretch.
>
> **Fix 2:** $A = 153.9$ mm², $\sigma = 97.4$ MPa, $\varepsilon = 0.000487$, $\Delta L = 1.95$ mm. It **passes**, though with little to spare.
>
> **What is not settled:** this checks stretch only. It does not show that the end fittings will hold, or how the rod behaves after damage or many repeated loadings. A stretch limit and a breaking limit need separate checks.

### Retention Anchors

**Core primitives**

- **Stress** $\sigma = F/A$: force per area inside the material, in MPa.
- **Strain** $\varepsilon = \Delta L/L_0$: fractional change in length, with no unit.
- **Elastic modulus** $E = \sigma/\varepsilon$: stiffness, the slope of the straight part.

**Causal edges**

- More force means more stress; more area means less.
- For a given stress, a higher $E$ means less strain.
- For a given strain, a longer part stretches more.
- Combined: $\Delta L = \dfrac{F L_0}{A E}$

**Boundary conditions**

- Use $E$ only where the stress-strain graph is straight.
- $E$ describes the **material**. How much a **part** stretches also depends on its area and length.
- Stiffer does not mean stronger.
