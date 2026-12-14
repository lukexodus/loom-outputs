## Capacitance: Holding Separated Charge

### Advance Organizer

**Where you are:** Chapter 2, unit 28. You can already turn charge into a field, and a field into a potential difference. Here you chain those two steps to answer a design question: **for a given voltage, how much charge can two pieces of metal hold apart?**

**Three refreshers:**

- **Planar symmetry (ch01.it09):** near the middle of a large, evenly charged flat sheet, the field points straight out and has the same strength at nearby distances.
- **Field and potential (ch02.it02):** sum the field forward to get potential difference, $\Delta V=-\int \vec E\cdot d\vec l$, and take the slope back to get field, $E_x=-dV/dx$.
- **Conductors at rest (ch02.it04):** inside the metal $E=0$, excess charge sits on surfaces, and each connected piece of metal is at one potential.

**Two everyday terms:**

- A **voltage supply** is a device that holds a chosen potential difference between its two metal terminals.
- An object is **isolated** when no conducting path lets charge enter or leave it.

> [!question] Entry Prediction  
> Two flat metal plates face each other, 2 mm apart. You connect them to a 100 V supply, then remove both wires. Next, holding the plates by insulating handles, you pull them to 4 mm apart. Nothing leaks.
>
> Does the voltage between the plates fall to 50 V, stay at 100 V, or rise to 200 V? Write down your choice and one reason.

> [!check]- Answer & Why  
> **It rises to 200 V.** The charge on each plate is trapped. The plate area is unchanged, so the charge per area is unchanged, and therefore so is the field in the gap. The same field now stretches over twice the distance, so the potential difference doubles.
>
> If you chose "stays at 100 V", note that the supply held that value only while it was connected.

### Concrete-to-Abstract Model

#### The concrete case

Take two square plates, each 20 cm × 20 cm, so the area is $A=0.040\ \text{m}^2$. The gap is $d=2.0$ mm, with vacuum between them (dry air behaves almost identically). This two-conductor arrangement is called a **capacitor**.

Connect the supply. Electrons are pulled off one plate, pushed through the supply, and delivered to the other. One plate ends up with charge $+Q$ and the other with $-Q$. Charge is conserved: it has been **separated**, not created.

Movement stops when the potential difference between the plates equals that of the supply. Each plate, its wire and its terminal then form one equipotential conductor.

Here is what this setup holds at three supply settings (values are derived below):

| Potential difference $V$ | Charge $Q$ on the positive plate | Ratio $Q/V$ |
| --- | --- | --- |
| 50 V | 8.85 nC | 177 pF |
| 100 V | 17.7 nC | 177 pF |
| 200 V | 35.4 nC | 177 pF |

The ratio does not change. That constant is the **capacitance**:

$$
C=\frac{Q}{V}
$$

- $Q$ is the size of the charge on **one** plate.
- $V$ is the size of the potential difference **between** the plates.
- The unit is the **farad**: $1\ \text{F}=1\ \text{C/V}$. Here pF means $10^{-12}$ F.

Watch the letters: italic $C$ is capacitance, while upright C is the coulomb.

> [!question] Quick check  
> A different pair of conductors holds $\pm 6.0$ nC at 12 V. What is its capacitance, and what charge does it hold at 30 V?

> [!check]- Answer & Why  
> $C=6.0\ \text{nC}/12\ \text{V}=0.50$ nF. At 30 V, $Q=CV=15$ nC. The capacitance belongs to the arrangement of conductors, so you find it once and reuse it at another voltage.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title>(svg_diagram) Side view of charged parallel plates with a Gaussian box</title>  
<text x="320" y="22" text-anchor="middle" fill="currentColor" font-weight="bold">(svg_diagram) Side view of charged parallel plates</text>  
<rect x="180" y="60" width="40" height="220" fill="`#ef4444`" fill-opacity="0.18" stroke="currentColor" />  
<rect x="420" y="60" width="40" height="220" fill="`#3b82f6`" fill-opacity="0.18" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle" font-size="18">  
<text x="211" y="95">+</text><text x="211" y="135">+</text><text x="211" y="186">+</text><text x="211" y="230">+</text><text x="211" y="268">+</text>  
<text x="429" y="95">−</text><text x="429" y="135">−</text><text x="429" y="186">−</text><text x="429" y="230">−</text><text x="429" y="268">−</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="224" y1="90" x2="406" y2="90" /><line x1="224" y1="130" x2="406" y2="130" /><line x1="224" y1="180" x2="406" y2="180" /><line x1="224" y1="240" x2="406" y2="240" />  
</g>  
<g fill="currentColor">  
<polygon points="416,90 404,85 404,95" /><polygon points="416,130 404,125 404,135" /><polygon points="416,180 404,175 404,185" /><polygon points="416,240 404,235 404,245" />  
<text x="330" y="80">field E</text>  
</g>  
<rect x="198" y="158" width="102" height="44" fill="none" stroke="`#d97706`" stroke-width="2.5" stroke-dasharray="6 4" />  
<text x="262" y="218" text-anchor="middle" fill="`#d97706`">Gaussian box</text>  
<g fill="currentColor" text-anchor="middle">  
<text x="185" y="50">+Q (higher V)</text><text x="455" y="50">−Q (lower V)</text>  
<text x="90" y="174">E ≈ 0 outside</text><text x="550" y="174">E ≈ 0 outside</text>  
<text x="320" y="322">gap d</text>  
<text x="320" y="355">Inside the metal E = 0. Each facing surface has area A.</text>  
</g>  
<path d="M220 300 H420 M220 292 V308 M420 292 V308" stroke="currentColor" fill="none" />  
</svg>

Opposite charges attract, so the charge gathers on the **facing** surfaces. Its charge per area is $\sigma=Q/A$.

#### Step 1: the field between the plates

Draw the dashed Gaussian box with end faces of area $a$. One end is buried in the positive plate and the other sits in the gap. Count the flux through each part:

| Part of the box | Flux | Why |
| --- | --- | --- |
| End inside the metal | $0$ | $E=0$ in a conductor at rest |
| Side walls in the gap | $0$ | The field runs along them, not through them |
| Side walls in the metal | $0$ | $E=0$ there |
| End in the gap | $Ea$ | The field passes straight through |

The box encloses charge $\sigma a$. Gauss's law gives $Ea=\sigma a/\varepsilon_0$, so the **parallel-plate field** is

$$
E=\frac{\sigma}{\varepsilon_0}=\frac{Q}{\varepsilon_0 A}
$$

Here $\varepsilon_0=8.854\times10^{-12}$ F/m. The box's area $a$ cancels, and so does any dependence on where the gap end sits. The field is **uniform** (the same everywhere in the gap).

**Cross-check by superposition:** each sheet of charge alone makes $\sigma/(2\varepsilon_0)$. Between the plates the two fields point the same way and add to $\sigma/\varepsilon_0$. Outside, they point opposite ways and cancel.

#### Step 2: from field to voltage

Let $x$ run from the positive plate ($x=0$) to the negative plate ($x=d$):

$$
V(d)-V(0)=-\int_0^d E\,dx=-Ed
$$

The minus sign says potential falls as you move along the field. The size of the difference is $V=Ed$.

#### Step 3: take the ratio

$$
C=\frac{Q}{V}=\frac{\sigma A}{(\sigma/\varepsilon_0)\,d}\quad\Longrightarrow\quad \boxed{C=\frac{\varepsilon_0 A}{d}}
$$

The charge cancels. **Only geometry and $\varepsilon_0$ remain.**

- **Larger area:** at the same voltage and gap, the field and $\sigma$ are the same, but they cover more surface. $Q$ rises, so $C$ rises.
- **Smaller gap:** the same voltage over a shorter distance means a stronger field, which requires more charge per area. $C$ rises.

For our plates:

$$
C=\frac{(8.854\times10^{-12})(0.040)}{0.0020}=1.77\times10^{-10}\ \text{F}=177\ \text{pF}
$$

**Dimension check:** $(\text{F/m})(\text{m}^2)/\text{m}=\text{F}$.

#### Causal map of the two phases

```mermaid
flowchart TB
    subgraph P1["Phase 1: connected to the supply"]
        A["Supply sets V"] -->|"E = V / d"| B["Field E"]
        B -->|"Gauss: sigma = epsilon0 E"| C["Charge per area sigma"]
        C -->|"Q = sigma A"| D["Plates hold +Q and -Q"]
    end
    subgraph P2["Phase 2: isolated"]
        F["Q is trapped"] -->|"sigma = Q / A"| G["Charge per area sigma"]
        G -->|"E = sigma / epsilon0"| H["Field E"]
        H -->|"V = E d"| I["Voltage V"]
    end
    D -->|"remove both wires"| F
```

#### Run it yourself

This script follows the field chain without using $C=\varepsilon_0A/d$:

```python
eps0 = 8.854e-12                     # F/m

for V, A, d in [(50, 0.04, 0.002), (100, 0.04, 0.002), (200, 0.04, 0.002),
                (100, 0.08, 0.002), (100, 0.04, 0.004)]:
    E = V / d                        # uniform field
    Q = eps0 * E * A                 # Gauss's law, then Q = sigma * A
    print(f"V={V:3d}  A={A:.2f}  d={d*1000:.0f} mm  "
          f"Q={Q*1e9:5.2f} nC  C={Q/V*1e12:5.1f} pF")
```

The first three rows give 177.1 pF. Doubling the area gives 354.2 pF. Doubling the gap gives 88.5 pF.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: isolate, then widen

**Problem:** The 177 pF plates are charged to 100 V and isolated. The gap is then increased from 2.0 mm to 5.0 mm. Find the new charge, capacitance, voltage and field.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Charge before isolating | $Q=CV=(177\ \text{pF})(100\ \text{V})=17.7$ nC | The supply set $V$, so start there |
| 2. Charge afterward | $Q'=17.7$ nC | No path exists, and charge is conserved |
| 3. New capacitance | $C'=177\times\frac{2.0}{5.0}=70.8$ pF | $C\propto 1/d$ |
| 4. New voltage | $V'=Q'/C'=250$ V | Rearrange $C=Q/V$ |
| 5. New field | $E'=V'/d'=250/0.0050=5.0\times10^4$ V/m | Check against the old field |

**Sense check:** the old field was $100/0.0020=5.0\times10^4$ V/m. It is unchanged, as it should be with the same $Q$ and $A$. The new gap is still 40 times smaller than the plate width, so the model still applies.

#### Faded example: your turn

> [!question] Complete steps 3 to 5  
> Two round plates of radius 0.10 m are 1.0 mm apart. They are charged to 60 V, isolated, and then separated to 3.0 mm.
>
> **Step 1 (done):** $A=\pi r^2=0.0314\ \text{m}^2$
>
> **Step 2 (done):** $C=\varepsilon_0A/d=278$ pF
>
> **Step 3:** Find $Q$.
>
> **Step 4:** Find the new capacitance $C'$.
>
> **Step 5:** Find the new voltage $V'$, then check the field before and after.

> [!check]- Answer & Why  
> **Step 3:** $Q=CV=(278\ \text{pF})(60\ \text{V})=16.7$ nC. This amount is trapped once the plates are isolated.
>
> **Step 4:** The gap tripled, so $C'=278/3=92.7$ pF.
>
> **Step 5:** $V'=Q/C'=180$ V. The field is $60/0.001=6.0\times10^4$ V/m before and $180/0.003=6.0\times10^4$ V/m after. Voltage triples because the same field spans three times the distance.

#### Misconception 1: "A charged capacitor holds a large net charge"

**Repair:** the net charge is $(+Q)+(-Q)=0$. In the 100 V example, about $1.1\times10^{11}$ electrons ($Q/e$) moved from one plate to the other. None were added to the device as a whole.

Gauss's law agrees: a closed surface around **both** plates encloses zero charge, so the net flux through it is zero. When someone says a capacitor "holds 17.7 nC", they mean $+17.7$ nC on one plate **and** $-17.7$ nC on the other.

#### Misconception 2: "More voltage means more capacitance"

**Repair:** more voltage means more **charge**. Going from 100 V to 200 V takes $Q$ from 17.7 nC to 35.4 nC, and $Q/V$ stays at 177 pF.

Think of a straight-walled water tank. Pouring in more water raises the level but does not widen the tank. Capacitance is like the width: it says how much you get per unit of level. The formula $C=Q/V$ is how you **measure** $C$; for these plates, $C=\varepsilon_0A/d$ shows what **sets** it.

#### When the model applies, and when it breaks

| Condition | If it fails |
| --- | --- |
| Gap much smaller than plate width | The field bulges at the edges (**fringing**) and is no longer uniform; $\varepsilon_0A/d$ becomes inaccurate |
| Field below **breakdown**, about $3\times10^6$ V/m for dry air at millimetre-scale gaps | The air starts conducting, a spark jumps, and the charge does not stay separated |
| Vacuum or dry air in the gap | Another material in the gap needs a model not covered here |
| Flat, rigid, parallel plates | Other shapes need their own field calculation |

$C=Q/V$ applies to other conductor shapes too. $C=\varepsilon_0A/d$ is only for parallel plates.

### Exit Check (Production & Transfer)

Answer all three on paper before opening any key.

> [!question] 1. Explain the cause  
> Two capacitors have the same gap and the same applied voltage, but the second has twice the plate area. Without starting from $C=\varepsilon_0A/d$, explain why it has twice the capacitance.

> [!check]- Answer & Why  
> Same $V$ and $d$ means the same field, $E=V/d$. By Gauss's law, the same field means the same charge per area, $\sigma=\varepsilon_0E$. Twice the area at the same $\sigma$ holds twice the charge, $Q=\sigma A$. So $Q/V$ doubles.
>
> A complete answer goes through field, then charge per area, then total charge.

> [!question] 2. New setting: a microphone  
> A microphone has a thin metal sheet (the diaphragm) facing a fixed metal plate. Each has area $1.0\ \text{cm}^2$, and the gap is $25\ \mu$m. The pair is charged to 48 V, and no charge can enter or leave during a sound wave.
>
> A sound pushes the diaphragm $0.50\ \mu$m closer, keeping it flat and parallel. Find the charge, the new voltage, and explain how motion becomes an electrical signal.

> [!check]- Answer & Why  
> $A=1.0\times10^{-4}\ \text{m}^2$, so $C=\varepsilon_0A/d=35.4$ pF and $Q=CV=1.70$ nC.
>
> With $Q$ fixed, the field is unchanged, so $V=Ed$ is proportional to $d$:
>
> $$
> V'=48\times\frac{24.5}{25.0}=47.0\ \text{V}
> $$
>
> The voltage drops by about 0.96 V. As the diaphragm vibrates, the gap varies, so the voltage varies in step with it.
>
> The field is $1.9\times10^6$ V/m, below the breakdown value used here, and the gap is far smaller than the plate width.

> [!question] 3. Find the limits  
> For the original 20 cm × 20 cm plates in dry air:
>
> (a) At a 2.0 mm gap, roughly what are the largest voltage and charge before breakdown?
>
> (b) A student uses $\varepsilon_0A/d$ for a 30 cm gap. Is this justified?

> [!check]- Answer & Why  
> **(a)** $V_{\max}\approx E_{\max}d=(3\times10^6)(0.0020)=6$ kV. Then $Q_{\max}=CV_{\max}\approx(177\ \text{pF})(6000\ \text{V})\approx1.1\ \mu$C. This is an estimate: sharp edges concentrate the field and can cause sparking earlier.
>
> **(b)** No. The gap is larger than the 20 cm plate width, so the plates do not act like large sheets. The field is far from uniform, and both $E=\sigma/\varepsilon_0$ and $V=Ed$ fail.

### Retention Anchors

**Core primitives**

- $C=Q/V$: charge separated per volt. $Q$ is on one plate; the net charge is zero.
- $E=\sigma/\varepsilon_0$: field between oppositely charged parallel plates.
- $C=\varepsilon_0A/d$: set by geometry.

**Causal edges**

- Supply connected: $V$ and $d$ set $E$, which sets $\sigma$, which with $A$ sets $Q$.
- Isolated: trapped $Q$ and $A$ set $\sigma$, which sets $E$, which with $d$ sets $V$.
- Area up means $C$ up. Gap up means $C$ down.

**Boundaries**

- Gap much smaller than plate width.
- Field below breakdown.
- Vacuum or dry air between flat, parallel conducting plates.

**One-line recall:** *Gauss gives the field, the field gives the voltage, and charge divided by voltage gives the capacitance.*
