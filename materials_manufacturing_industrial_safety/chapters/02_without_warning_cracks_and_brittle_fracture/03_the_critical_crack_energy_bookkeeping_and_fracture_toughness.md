## The Critical Crack: Energy Bookkeeping and Fracture Toughness

### Advance Organizer

**Position:** Chapter 2 of 9, *Without Warning: Cracks and Brittle Fracture*. Unit 16 of 51.

**You already have:**

- **Square and square root:** doubling a number multiplies its square by 4, and taking a square root undoes squaring.
- **Stored elastic energy:** work done stretching something elastically is held in it, like energy in a stretched spring, and can be released.
- **Strong is not tough:** strength is the stress a material can carry, while toughness is the energy it absorbs before breaking.
- **Cracks start at corners and holes:** force flow crowds around sharp features, raising the local stress far above the average.

**The problem this unit solves:** a part has a crack. Will it sit there, or will it run across the part and break it?

A crack is so sharp that a "peak ÷ average" stress factor becomes huge and stops being a useful guide. This unit uses a different tool: an energy budget.

> [!question] Entry Prediction  
> A plate is safe with cracks up to 8 mm deep when stretched at 100 MPa (100 newtons on each square millimetre). The load is doubled to 200 MPa. What is the largest safe crack now?
>
> **A)** 8 mm **B)** 4 mm **C)** 2 mm **D)** Cracks do not matter while the stress is below yield strength.
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **C, 2 mm.** The energy available to drive a crack depends on stress *squared*. Doubling the stress must be offset by a crack one quarter as deep.
>
> **B** assumes a straight trade between stress and crack size. **A** and **D** ignore that a crack can run while most of the part is well below yield.

### Concrete-to-Abstract Model

#### Grounded case: one pin, two balloons

|  | Slack balloon | Inflated balloon |
| --- | --- | --- |
| Pin and rubber | Same | Same |
| Stored elastic energy | Very little | A lot |
| Result of pricking | A small hole | A rip that runs across the balloon |

The pin only makes a starting flaw. The **stored energy** decides whether the flaw grows.

A glass cutter uses the same idea. A shallow scratch is made first, then a gentle bend snaps the sheet along it.

#### The structural picture

A stretched plate stores energy throughout. Next to a crack, the material can no longer pull across the gap, so it relaxes and gives up some of that energy. A deeper crack relaxes a region that is both **taller and wider**, so the region's area grows with the square of the depth.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 360" role="img" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Crack energy budget (svg_diagram)</title>  
<desc>Left: a stretched plate with an edge crack of depth a and a relaxed triangular zone. Right: cost rises in a straight line, release rises as a curve, and cost minus release peaks at the critical crack depth.</desc>  
<rect x="60" y="70" width="240" height="220" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M60 100 L140 180 L60 260 Z" fill="`#f39c12`" opacity="0.35" />  
<path d="M60 173 L140 180 L60 187 Z" fill="currentColor" />  
<path d="M120 68 V35 M113 45 L120 35 L127 45 M240 68 V35 M233 45 L240 35 L247 45 M120 292 V325 M113 315 L120 325 L127 315 M240 292 V325 M233 315 L240 325 L247 315" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="180" y="40" text-anchor="middle" fill="currentColor">stress σ</text>  
<path d="M60 205 H140 M60 199 V211 M140 199 V211" stroke="currentColor" fill="none" />  
<text x="100" y="222" text-anchor="middle" fill="currentColor">depth a</text>  
<text x="148" y="178" fill="currentColor">crack tip</text>  
<path d="M95 125 L150 110" stroke="currentColor" fill="none" />  
<text x="154" y="108" fill="currentColor">relaxed zone</text>  
<text x="154" y="124" fill="currentColor">(area grows as a²)</text>  
<text x="180" y="270" text-anchor="middle" fill="currentColor">rest stays loaded</text>  
<path d="M440 40 V300 M440 270 H720" stroke="currentColor" fill="none" stroke-width="1.5" />  
<text x="440" y="30" text-anchor="middle" fill="currentColor">energy</text>  
<text x="720" y="320" text-anchor="end" fill="currentColor">crack depth a</text>  
<path d="M440 270 L704 72" stroke="`#e74c3c`" stroke-width="3" fill="none" />  
<path d="M440 270 Q572 270 704 52.2" stroke="`#2e86de`" stroke-width="3" fill="none" />  
<path d="M440 270 Q572 171 704 289.8" stroke="`#8e44ad`" stroke-width="3" fill="none" stroke-dasharray="8 4" />  
<path d="M560 270 V180" stroke="currentColor" stroke-dasharray="3 3" fill="none" />  
<text x="560" y="287" text-anchor="middle" fill="currentColor">critical depth</text>  
<text x="525" y="180" text-anchor="end" fill="`#e74c3c`">cost (∝ a)</text>  
<text x="670" y="48" text-anchor="end" fill="`#2e86de`">release (∝ a²)</text>  
<text x="640" y="210" fill="`#8e44ad`">cost − release</text>  
</svg>

The dashed purple curve is the net energy bill. Before its peak, growing the crack needs extra energy from outside. **After its peak, growth pays for itself**, and the crack runs.

#### Step 1: Count the energy on offer

Under a straight-line (elastic) stress–strain graph, stored energy per unit volume is the triangle's area. With strain $\varepsilon = \sigma/E$, where $E$ is the elastic modulus:

$$
\text{energy per volume}=\tfrac12\,\sigma\,\varepsilon=\frac{\sigma^2}{2E}
$$

For a plate of thickness $t$, full elasticity analysis shows that a crack of depth $a$ releases about as much energy as fully relaxing an area $\pi a^2$:

$$
\text{Release}\approx\frac{\sigma^2}{2E}\times\pi a^2 t
$$

The triangle in the drawing is a simplified picture. Real relaxation fades out gradually. The part to remember is $\sigma^2 a^2$.

#### Step 2: Count the price

Let $R$ be the **energy needed to extend the crack**, per square metre of new crack (J/m²). It pays for breaking atomic bonds and for any dislocation slip (permanent deformation) near the tip.

$$
\text{Cost}=R\times a\,t
$$

| Crack depth | Cost, relative | Release at fixed stress, relative |
| --- | --- | --- |
| $a$ | 1 | 1 |
| $2a$ | 2 | 4 |
| $4a$ | 4 | 16 |

#### Step 3: Test the next small step

The existing crack is already there. The only question is whether the **next** small extension $\Delta a$ pays for itself.

- Extra cost: $R\,t\,\Delta a$
- Extra release: $\dfrac{\sigma^2\pi t}{2E}\left[(a+\Delta a)^2-a^2\right]\approx\dfrac{\sigma^2\pi a}{E}\,t\,\Delta a$

The term $(\Delta a)^2$ is dropped because a tiny number squared is far tinier. Set release at least equal to cost and cancel $t\,\Delta a$:

$$
\frac{\sigma^2\pi a}{E}\ge R
$$

The depth at which the two sides are equal is the **critical crack size**, $a_c$:

$$
a_c=\frac{ER}{\pi\sigma^2}\qquad\Longleftrightarrow\qquad \boxed{\sigma_f\sqrt{a}=\sqrt{\frac{ER}{\pi}}=\text{constant}}
$$

Here $\sigma_f$ is the failure stress for a crack of depth $a$. For one material and geometry, $E$ and $R$ are fixed, so **doubling the stress quarters the tolerable crack**.

#### Step 4: Package it as a material property

Engineers combine the loading on a crack into one number, $K$:

$$
K=Y\sigma\sqrt{\pi a}
$$

- $\sigma$: stress in the part, away from the crack.
- $a$: depth of an edge crack, or **half** the length of a crack buried inside. Use **metres**.
- $Y$: a shape correction. It is 1.0 for a small crack through the middle of a wide plate, and about 1.12 for a shallow edge crack.

The crack runs when $K$ reaches $K_{Ic}$, the **fracture toughness**: the material's resistance to a sharp crack running, in $\text{MPa}\sqrt{\text{m}}$. It connects directly to the energy budget: $K_{Ic}\approx\sqrt{ER}$.

| Material (room temperature, typical) | Yield strength (MPa) | $K_{Ic}$ ($\text{MPa}\sqrt{\text{m}}$) |
| --- | --- | --- |
| Window glass | No yielding | about 0.75 |
| Aluminium alloy 7075-T651 | 495 | 24 |
| Aluminium alloy 2024-T3 | 345 | 44 |
| Steel 4340, tempered at 260 °C | 1640 | 50 |
| Steel 4340, tempered at 425 °C | 1420 | 87 |

The labels after each alloy name identify its composition and heat treatment. Actual values vary with processing and with direction in the material.

This is **not** the same measurement as the toughness in the earlier unit:

| Toughness | Fracture toughness |
| --- | --- |
| Energy absorbed per volume before breaking | Resistance to an existing sharp crack running |
| Area under the stress–strain curve | $K$ value at which the crack runs |
| Describes material that starts uncracked | Describes material that is already cracked |

#### The judgment procedure

```mermaid
flowchart TD
    A["Gather stress, crack size a, shape factor Y, toughness"] --> B["Compute K = Y × stress × √(π × a)"]
    B --> C{"K at or above fracture toughness?"}
    C -- "Yes" --> D["Crack runs: sudden brittle fracture"]
    C -- "No" --> E{"Stress on the uncracked remainder at or above yield?"}
    E -- "Yes" --> F["Remaining section yields: overload failure"]
    E -- "No" --> G["Holds for this load and this crack size"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a high-strength steel strap

**Given:** 4340 steel tempered at 260 °C, so $\sigma_y=1640$ MPa and $K_{Ic}=50\ \text{MPa}\sqrt{\text{m}}$. The working stress is 820 MPa, half of yield. Inspection finds a shallow edge crack 1.5 mm deep ($Y=1.12$). Assume the strap is thick and wide compared with the crack.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert units | $a=0.0015$ m | $K_{Ic}$ contains metres. |
| 2. Find crack loading | $K=1.12\times820\times\sqrt{\pi\times0.0015}\approx63$ | This is what the load and crack demand. |
| 3. Compare | $63>50$ | Demand exceeds resistance, so the crack runs. |
| 4. Find the critical depth | $a_c=\dfrac1\pi\left(\dfrac{50}{1.12\times820}\right)^2\approx0.94$ mm | This shows how far past the limit the crack is. |
| 5. Find the failure stress | $\sigma_f=\dfrac{50}{1.12\sqrt{\pi\times0.0015}}\approx650$ MPa | The strap breaks before reaching its working stress. |

**Verdict:** remove the strap from service. It would fail at about **40% of its yield strength**.

**The square law on this strap:**

| Stress (MPa) | Critical depth $a_c$ (mm) |
| --- | --- |
| 205 | 15 |
| 410 | 3.8 |
| 820 | 0.94 |

Each doubling of stress divides $a_c$ by four.

#### Faded practice: choosing an aluminium alloy

> [!question] Complete steps 2 to 4  
> A panel carries 250 MPa and may develop a shallow edge crack ($Y=1.12$) 4 mm deep. Candidates are 7075-T651 (stronger) and 2024-T3 (weaker).
>
> **Step 1, done for you:** $Y\sigma=1.12\times250=280$ MPa.
>
> **Step 2:** find $a_c$ for 7075-T651.
>
> **Step 3:** find $a_c$ for 2024-T3.
>
> **Step 4:** state which panel survives the 4 mm crack, and why.

> [!check]- Answer & Why  
> **Step 2:** $a_c=\dfrac1\pi\left(\dfrac{24}{280}\right)^2=0.0023$ m, or **2.3 mm**.
>
> **Step 3:** $a_c=\dfrac1\pi\left(\dfrac{44}{280}\right)^2=0.0079$ m, or **7.9 mm**.
>
> **Step 4:** 7075-T651 fails, because 4 mm exceeds 2.3 mm. 2024-T3 holds, because 4 mm is below 7.9 mm.
>
> **Why:** toughness is squared in $a_c$. An alloy with about 1.8 times the toughness tolerates about 3.4 times the crack depth, despite its lower yield strength.

#### Misconception 1: "A tiny flaw is harmless whatever the stress"

**Repair:** "tiny" has meaning only when compared with $a_c$, and $a_c$ shrinks with stress squared.

For window glass, an edge scratch 0.1 mm deep gives a failure stress of about 38 MPa. A scratch 0.01 mm deep gives about 120 MPa. In the steel strap, raising the stress shrinks the limit from 15 mm to under 1 mm.

#### Misconception 2: "High yield strength guarantees crack tolerance"

**Repair:** yield strength and fracture toughness answer different questions.

- **Yield strength:** at what stress does the material start to deform permanently?
- **Fracture toughness:** at what crack loading does an existing crack run?

Compare the two 4340 steels at the same 820 MPa:

| Tempering temperature | Yield strength (MPa) | Critical depth (mm) |
| --- | --- | --- |
| 260 °C | 1640 | 0.94 |
| 425 °C | 1420 | 2.9 |

The steel with about 13% **less** yield strength tolerates about **three times** the crack depth. This is the strength–toughness trade-off, set here by quench-and-temper treatment. A stronger material is not automatically a tougher one.

High strength can also tempt a designer to raise the working stress, which shrinks $a_c$ further.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the boxed formula, explain why doubling the stress cuts the critical crack size to one quarter.

> [!check]- Answer & Why  
> Stored energy per volume depends on stress squared, so doubling the stress makes four times as much energy available from each relaxed volume.
>
> The size of the region relaxed by the next crack step is proportional to crack depth. The price of that step stays the same. So the crack needs only one quarter of the depth for the step to pay for itself.

> [!question] 2. Judge a design change  
> A clamp arm is made from 4340 tempered at 425 °C and works at 700 MPa. A proposal switches to 4340 tempered at 260 °C, makes the arm thinner, and raises the stress to 810 MPa. The proposer says: "The margin against yield is unchanged, so safety is unchanged."
>
> The shop can reliably detect edge cracks only if they are at least 2 mm deep ($Y=1.12$). Accept or reject?

> [!check]- Answer & Why  
> **Reject.**
>
|  | Current | Proposed |
| --- | --- | --- |
| Yield ÷ working stress | about 2.0 | about 2.0 |
| Critical depth | about 4.0 mm | about 0.97 mm |
| Compared with the 2 mm detection limit | Detectable before critical | Can be critical yet missed |
>
> **Why:** the claim checks only yielding. Lower toughness and higher stress each shrink $a_c$, and both act as squares. The current arm holds with a 2 mm crack. The proposed arm does not.

> [!question] 3. Find the limit of the rule  
> A plate with a 9 mm crack fractures at 100 MPa. Its yield strength is 400 MPa. A colleague predicts that with a 0.09 mm crack it will fracture at 1000 MPa. Evaluate this, assuming the same geometry factor.

> [!check]- Answer & Why  
> The arithmetic follows the square-root rule: the crack is 100 times smaller, so the calculated fracture stress is 10 times larger.
>
> The physical prediction is **wrong**. The plate reaches its 400 MPa yield strength long before 1000 MPa. The energy budget assumed that the plate stays almost entirely elastic, and widespread yielding breaks that assumption. Check both crack fracture and yielding, and take whichever comes first.

### Retention Anchors

**Core primitives**

| Primitive | Meaning |
| --- | --- |
| Energy released | Stored elastic energy freed as a crack grows; scales as $\sigma^2a^2$ |
| Energy to extend | Price of new crack; scales as $a$ |
| Critical crack size $a_c$ | Depth at which the next step pays for itself |
| Fracture toughness $K_{Ic}$ | Crack loading at which a sharp crack runs |

**Causal edges**

- Higher stress → more stored energy → smaller $a_c$ (inverse square).
- Higher fracture toughness → larger $a_c$ (square).
- $Y\sigma\sqrt{\pi a}\ge K_{Ic}$ → the crack runs.
- Same material and geometry → $\sigma_f\sqrt a$ stays roughly constant.

**Boundary conditions**

- The material near the crack is mostly elastic, with only a small zone of yielding at the tip.
- Very small cracks or very tough materials may lead to yielding first.
- $K_{Ic}$ is the value for thick sections. Thin sheet often resists cracking more, so test data must match the part.
- $K_{Ic}\approx\sqrt{ER}$ omits a correction of about 10% or less for thick sections.
- $Y$ changes with crack shape and with crack size relative to part width.
- Real designs keep a safety margin below $a_c$, because stress, crack size and toughness are all uncertain.
