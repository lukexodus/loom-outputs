## Voltage: Electric Energy per Unit Charge

### Advance Organizer

A battery says "9 V" and a wall outlet says "230 V". This unit explains what that number counts.

**Where you are.** In ch01 you gave each point in space a property, the **electric field** $\vec E$: the force per unit positive test charge, so that $\vec F=q\vec E$. (A *test charge* is a charge small enough not to disturb the charges creating the field.)

In ch00 you learned that **work** is the sum of $\vec F\cdot\Delta\vec l$ (force along each small step) along a path. **Kinetic energy** $K=\tfrac12mv^2$ changes by the net work. A **conservative** force also has a **potential energy** $U$, with $\Delta U=-W_{\text{by that force}}$.

**The problem this solves.** Following forces step by step is slow. An energy bookkeeping number for each location can give you a particle's final speed in a line or two.

```mermaid
flowchart LR
    S["Source charges at rest"] --> E["Field E at each point (ch01)"]
    E -->|"F = qE"| W["Work done on charge q (ch00)"]
    W -->|"change in U = minus W"| U["Change in potential energy"]
    U -->|"divide by q"| V["Potential difference (voltage)"]
    V -.->|"next unit"| N["Linking potential and field"]
```

> [!question] Entry Prediction  
> Two metal plates face each other, one charged positive and one negative. A **proton** (charge $+e$) is released from rest at the positive plate. Separately, an **electron** (charge $-e$, about 1836 times lighter) is released from rest at the negative plate. Each crosses to the other plate.
>
> 1. Which arrives with more kinetic energy?
> 2. Which arrives with more speed?
>
> Write down both answers and one reason before continuing.

> [!check]- Answer & Why
>
> 1. **Equal kinetic energy.** The charges have the same size and cross the same gap in the same field, so the forces have equal size and act over equal distances. Equal work gives equal $K$.
> 2. **The electron is far faster.** From $K=\tfrac12mv^2$, equal $K$ means $v\propto 1/\sqrt m$, so the electron is about $\sqrt{1836}\approx 43$ times faster.
>
> If you said the lighter particle gets more energy, you mixed up energy (set here by charge and field) with speed (which also depends on mass).

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: One proton, real numbers

The gap is $d=0.010$ m wide. Take as given that the field in it is **uniform** (same size and direction everywhere), with $E=2.0\times10^4$ N/C, pointing from the positive plate to the negative plate. Call the starting point **A** (at the positive plate) and the end point **B** (at the negative plate).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" width="100%" role="img" aria-label="(svg_diagram) Proton and electron in the gap between two charged plates" style="max-width:640px" fill="currentColor" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Proton and electron in the gap between two charged plates</title>  
<text x="320" y="20" text-anchor="middle" font-weight="bold">(svg_diagram) One gap, two charges</text>  
<rect x="100" y="55" width="14" height="180" />  
<rect x="526" y="55" width="14" height="180" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="107" y="47" text-anchor="middle">+ + +</text>  
<text x="533" y="47" text-anchor="middle">− − −</text>  
<g stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5"><line x1="122" y1="80" x2="506" y2="80" /><line x1="122" y1="210" x2="506" y2="210" /></g>  
<polygon points="518,80 504,74 504,86" /><polygon points="518,210 504,204 504,216" />  
<text x="320" y="72" text-anchor="middle">field E = 2.0 × 10⁴ N/C (uniform)</text>  
<circle cx="138" cy="122" r="14" fill="none" stroke="currentColor" stroke-width="2" /><text x="138" y="127" text-anchor="middle">p⁺</text>  
<line x1="156" y1="122" x2="262" y2="122" stroke="currentColor" stroke-width="3" /><polygon points="276,122 260,115 260,129" />  
<text x="286" y="127">force on proton: toward B</text>  
<circle cx="502" cy="170" r="14" fill="none" stroke="currentColor" stroke-width="2" /><text x="502" y="175" text-anchor="middle">e⁻</text>  
<line x1="484" y1="170" x2="378" y2="170" stroke="currentColor" stroke-width="3" /><polygon points="364,170 380,163 380,177" />  
<text x="354" y="175" text-anchor="end">force on electron: toward A</text>  
<text x="107" y="256" text-anchor="middle" font-weight="bold">A</text><text x="533" y="256" text-anchor="middle" font-weight="bold">B</text>  
<text x="107" y="276" text-anchor="middle">+ plate</text><text x="533" y="276" text-anchor="middle">− plate</text>  
<line x1="116" y1="296" x2="524" y2="296" stroke="currentColor" /><line x1="116" y1="289" x2="116" y2="303" stroke="currentColor" /><line x1="524" y1="289" x2="524" y2="303" stroke="currentColor" />  
<text x="320" y="290" text-anchor="middle">gap d = 1.0 cm</text>  
</svg>

**Worked Example: proton from A to B**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Force | $F=qE=(1.60\times10^{-19})(2.0\times10^4)=3.2\times10^{-15}$ N | The field tells us the force on any charge placed in it. |
| 2. Is gravity relevant? | $mg\approx1.6\times10^{-26}$ N | It is about $10^{11}$ times smaller, so ignore it. |
| 3. Work by the field | $W=Fd=(3.2\times10^{-15})(0.010)=3.2\times10^{-17}$ J | Force is constant and along the motion. |
| 4. Kinetic energy gained | $\Delta K=W=+3.2\times10^{-17}$ J | Work-energy theorem. |
| 5. Potential energy change | $\Delta U=U_B-U_A=-W=-3.2\times10^{-17}$ J | $K+U$ stays constant, so $U$ drops as $K$ rises. |
| 6. Final speed | $v=\sqrt{2K/m}=2.0\times10^5$ m/s, with $m=1.67\times10^{-27}$ kg | It started from rest. |

The symbol $\Delta$ always means **end value minus start value**.

#### Stage 2: Change the object, watch what stays fixed

Move different particles along the same route, from A to B.

| Particle | Charge $q$ | Work by field | $\Delta U$ | $\Delta U/q$ |
| --- | --- | --- | --- | --- |
| Proton | $+e$ | $+3.2\times10^{-17}$ J | $-3.2\times10^{-17}$ J | $-200$ J/C |
| Alpha particle (helium nucleus) | $+2e$ | $+6.4\times10^{-17}$ J | $-6.4\times10^{-17}$ J | $-200$ J/C |
| Electron (pushed or coasting from A to B) | $-e$ | $-3.2\times10^{-17}$ J | $+3.2\times10^{-17}$ J | $-200$ J/C |

The work and energy columns change with the particle. The last column does not. It describes **the two points A and B** in this field.

#### Stage 3: The general rule

The **potential difference** between two points, also called **voltage**, is the change in electric potential energy per unit charge:

$$
\Delta V = V_B - V_A = \frac{\Delta U}{q}\qquad\text{so}\qquad \Delta U = q\,\Delta V
$$

Its unit is the **volt**: $1\text{ V}=1\text{ J/C}$. In our gap, $V_B-V_A=-200$ V, so A is 200 V higher than B.

If the electric force is the only force doing work, then $\Delta K+\Delta U=0$:

$$
\boxed{\Delta K = -q\,\Delta V}
$$

Two names look alike, so keep them apart:

| Name | Symbol | Unit | Belongs to |
| --- | --- | --- | --- |
| Electric potential **energy** | $U$ | joule (J) | a charge together with the charges making the field |
| Electric **potential** | $V$ | volt (V) | a location in the field |

**The electron-volt.** One **electron-volt** (eV) is the size of the energy change when a charge of size $e$ moves through 1 V:

$$
1\text{ eV}=(1.602\times10^{-19}\text{ C})(1\text{ V})=1.602\times10^{-19}\text{ J}
$$

It is a unit of **energy**, not of voltage. Through 200 V, a proton's energy changes by 200 eV and an alpha particle's by 400 eV.

#### Potential is like height, with one twist

| Gravity | Electricity |
| --- | --- |
| Height is a property of a place | Potential is a property of a place |
| Energy change $=m\,(g\,\Delta h)$ | Energy change $=q\,\Delta V$ |
| Mass is only positive | Charge can be positive **or negative** |

The twist gives the prediction rule for a charge released from rest:

| Sign of $q$ | Speeds up toward | $U$ | $K$ |
| --- | --- | --- | --- |
| Positive | **lower** $V$ ("falls downhill") | decreases | increases |
| Negative | **higher** $V$ ("falls uphill") | decreases | increases |

Both signs move toward lower **energy** $U$. They do not both move toward lower **potential** $V$.

#### Faded Example A: you supply the steps

An electron ($m=9.11\times10^{-31}$ kg) is released from rest at B and reaches A.

> [!question] Fill in the blanks
>
> 1. $\Delta V=V_{\text{end}}-V_{\text{start}}=\;?$
> 2. $\Delta U=q\,\Delta V=\;?$ (in J and in eV)
> 3. $K$ at A $=\;?$
> 4. Speed at A $=\;?$

> [!check]- Answer & Why
>
> 1. $\Delta V=V_A-V_B=+200$ V. The trip now **ends** at A, the higher point.
> 2. $\Delta U=(-e)(+200\text{ V})=-200$ eV $=-3.2\times10^{-17}$ J. A negative charge going up in potential goes down in energy.
> 3. $K=200$ eV $=3.2\times10^{-17}$ J, because $\Delta K=-\Delta U$.
> 4. $v=\sqrt{2(3.2\times10^{-17})/(9.11\times10^{-31})}=8.4\times10^6$ m/s, about 43 times the proton's speed.
>
> Use joules, not eV, inside $v=\sqrt{2K/m}$ when $m$ is in kilograms.

#### Faded Example B: less support

> [!question] Does it get there?  
> An alpha particle (charge $+2e$) is fired from B straight toward A with 300 eV of kinetic energy. Only the electric force acts. Does it reach A? What happens?

> [!check]- Answer & Why  
> **No.** Climbing from B to A needs $\Delta U=q\,\Delta V=(+2e)(+200\text{ V})=400$ eV. It has only 300 eV. It slows, stops partway, and is pushed back, returning to B with 300 eV.
>
> The voltage is 200 V, but the energy "height" for this particle is 400 eV because it carries two units of charge.

#### Run it: small steps, same answer

This script adds up $\vec F\cdot\Delta\vec l$ over 1000 small steps for three particles.

```python
e = 1.602e-19                 # elementary charge, C
E, d, N = 2.0e4, 0.010, 1000  # field (N/C), gap (m), number of small steps

particles = {                 # name: (charge in C, mass in kg)
    "proton":   (+e,   1.673e-27),
    "alpha":    (+2*e, 6.645e-27),
    "electron": (-e,   9.109e-31),
}

for name, (q, m) in particles.items():
    step = d/N if q > 0 else -d/N   # each moves the way the force pushes it
    W = 0.0
    for i in range(N):
        W += q * E * step           # F . dl for one small step
    dV = -W / q                     # (change in U) / q
    v = (2 * W / m) ** 0.5          # starts from rest, so K = W
    print(f"{name:8s}  dV = {dV:+.0f} V   K = {W/e:.0f} eV   v = {v:.2e} m/s")
```

> [!question] Before reading the output  
> Which of `dV`, `K`, and `v` will have the same **size** for all three particles?

> [!check]- Answer & Why
>
> 
>
```text
proton    dV = -200 V   K = 200 eV   v = 1.96e+05 m/s
alpha     dV = -200 V   K = 400 eV   v = 1.39e+05 m/s
electron  dV = +200 V   K = 200 eV   v = 8.39e+06 m/s
```
>
> Only `dV` has the same size every time, since it depends on the endpoints and the field. `K` also depends on charge, and `v` on charge and mass. The electron's sign is opposite because it travels the other way, from B to A.

### First-Principles Mechanism & Misconceptions

#### Why dividing by $q$ works

At every small step, the force is $q\vec E$. So every term in the work sum carries the same factor $q$:

$$
W=\sum (q\vec E)\cdot\Delta\vec l = q\sum \vec E\cdot\Delta\vec l
$$

Divide by $q$ and what remains depends only on the field and the route's endpoints. This is the same move as ch01: force divided by $q$ gave a property of a point (the field). Now energy change divided by $q$ gives a property of a pair of points (the voltage).

#### When the model applies, and when it breaks

- **Static field required for one value per point.** Charges at rest produce a conservative electric force, so $U$ exists and each point can be given one value of $V$.
- **It breaks for induced fields.** In ch05, a changing magnetic field creates an electric field that can do net work on a charge carried around a closed loop. You would return to the starting point with a different energy tally, so no single number could label that point.
- **$\Delta K=-q\Delta V$ needs the electric force to be the only one doing work.** With other forces, $\Delta K+q\,\Delta V=W_{\text{other}}$.
- **The moving charge must not disturb the source charges**, or the field you are describing changes as it moves.

#### Misconception 1: "Voltage and potential energy are the same thing"

> [!question] Predict  
> Which transfer releases more energy: **(X)** $5.0$ C of charge dropping through $12$ V, or **(Y)** $1.0\times10^{-6}$ C dropping through $10\,000$ V?

> [!check]- Answer & Why: Refute and Repair  
> **X, by a factor of 6000.** X releases $(5.0)(12)=60$ J. Y releases $(1.0\times10^{-6})(10^4)=0.010$ J.
>
> **Refute:** the far larger voltage goes with the far smaller energy, so the two cannot be the same quantity.
>
> **Repair:** voltage is like a price (joules **per** coulomb). Energy is the total bill: price times the amount of charge.

#### Misconception 2: "A point has a voltage all by itself"

> [!question] Predict  
> Point M is halfway between A and B. What is the potential at M?

> [!check]- Answer & Why: Refute and Repair  
> **It cannot be answered until you choose a zero.** From M to B the field does half the work it does from A to B, so M is 100 V above B and 100 V below A. Three equally valid choices:
>
| Point | Zero at B | Zero at A | Zero at M |
| --- | --- | --- | --- |
| A | 200 V | 0 V | +100 V |
| M | 100 V | −100 V | 0 V |
| B | 0 V | −200 V | −100 V |
>
> **Refute:** M has three different values. **Repair:** only differences affect the motion, and $V_A-V_B=200$ V in every column. "The voltage at M is 100 V" is shorthand for "M is 100 V above the chosen reference." Choose one reference and keep it for the whole problem.

### Contrasting Cases

Same gap in every row, with $V_A-V_B=200$ V.

| Case | What happens | $\Delta V$ (end − start) | $\Delta U$ | $\Delta K$ |
| --- | --- | --- | --- | --- |
| 1. Proton released at A, goes to B | speeds up | $-200$ V | $-200$ eV | $+200$ eV |
| 2. Electron released at B, goes to A | speeds up | $+200$ V | $-200$ eV | $+200$ eV |
| 3. Proton fired from B to A with 500 eV | slows, arrives with 300 eV | $+200$ V | $+200$ eV | $-200$ eV |
| **Non-example:** neutron (no charge) crosses A to B | speed unchanged by the field | $-200$ V | $0$ | $0$ |
| **Non-example for $\Delta K=-q\Delta V$:** an outside pusher moves a proton slowly from B to A | speed stays steady | $+200$ V | $+200$ eV | $\approx0$ |

- **Cases 1 and 2:** opposite directions and opposite $\Delta V$, yet both gain kinetic energy.
- **Cases 2 and 3:** the same $\Delta V$, yet the sign of $q$ decides between speeding up and slowing down.
- **Neutron:** the voltage is still there. It is a property of the points, whether or not anything charged makes the trip.
- **Outside pusher:** it supplies $W_{\text{other}}=+200$ eV, which becomes potential energy instead of kinetic energy.

### Exit Check (Unassisted Production)

Close the notes above. Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Explain why a proton and an alpha particle have different $\Delta U$ but the same $\Delta V$ between two points. What must be true of the field for each point to have a single potential?

> [!check]- Answer & Why  
> The force at every step is $q\vec E$, so the work, and therefore $\Delta U$, is proportional to $q$. Dividing by $q$ removes the particle and leaves something set by the field and the two points. For one value per point, the field must be static (from charges at rest), so that its force is conservative.

> [!question] 2. Discrimination  
> Sort into "voltage" or "energy": $12$ V, $12$ eV, $12$ J/C, $12$ J. Then state what is missing from the sentence "Point P is at 50 V."

> [!check]- Answer & Why  
> **Voltage:** 12 V and 12 J/C, which are identical. **Energy:** 12 eV and 12 J, which differ hugely in size, since 1 eV is only $1.6\times10^{-19}$ J.
>
> The sentence is missing its **reference**: 50 V above what?

> [!question] 3. Novel transfer: will it get through?  
> A proton ($m=1.67\times10^{-27}$ kg) moving at $3.0\times10^5$ m/s enters a region where the potential rises by 400 V. Only the electric force acts. Does it get through, and if so, at what speed?

> [!check]- Answer & Why  
> Initial energy: $K=\tfrac12mv^2=7.5\times10^{-17}$ J $\approx470$ eV.
>
> Cost of the climb: $q\,\Delta V=(+e)(400\text{ V})=400$ eV. Since $470>400$, **it gets through** with about $70$ eV $=1.1\times10^{-17}$ J.
>
> $v=\sqrt{2K/m}\approx1.2\times10^5$ m/s. You cannot subtract speeds; the conserved bookkeeping is in energy.

> [!question] 4. Novel transfer: across a cell wall  
> The inside of a living cell is typically at a lower potential than the outside. Take $V_{\text{in}}-V_{\text{out}}=-70$ mV. Considering only the electric force, find $\Delta U$ for (a) a calcium ion, charge $+2e$, moving inward and (b) a chloride ion, charge $-e$, moving inward. Which one does the field help?

> [!check]- Answer & Why  
> (a) $\Delta U=(+2e)(-0.070\text{ V})=-0.14$ eV $=-2.2\times10^{-20}$ J. Energy is released, so the field **helps** it in.
>
> (b) $\Delta U=(-e)(-0.070\text{ V})=+0.070$ eV $=+1.1\times10^{-20}$ J. Energy is required, so the field **opposes** it.
>
> Real ions are also affected by differences in concentration on the two sides, which this question leaves out.

> [!question] 5. Spiral link: path sum, field, and voltage  
> A uniform static field of 500 N/C points east. A $+3.0\ \mu$C charge is moved 4.0 cm east, then 3.0 cm north. Find the work done by the field, $\Delta U$, and $\Delta V$ (end − start). Then finish the sentence: "Field is to force as potential difference is to ___."

> [!check]- Answer & Why  
> $F=qE=1.5\times10^{-3}$ N, pointing east.
>
> East leg: $W=(1.5\times10^{-3})(0.040)=6.0\times10^{-5}$ J. North leg: $W=0$, because the force is perpendicular to the step (dot product).
>
> So $W=6.0\times10^{-5}$ J, $\Delta U=-6.0\times10^{-5}$ J, and $\Delta V=\Delta U/q=-20$ V. The 5.0 cm straight-line distance is not what enters; only the part of each step along the force does work.
>
> "...**potential energy change**." Both are obtained by dividing by $q$.

### Retention Anchors

**Primitives**

- $\Delta U=-W_{\text{field}}$ (joules).
- $\Delta V=\Delta U/q$ (volts, meaning J/C).
- $\Delta K=-q\,\Delta V$, when only the electric force does work.
- $1\text{ eV}=1.602\times10^{-19}$ J, an energy.

**Causal edges**

- Source charges at rest → field → force $q\vec E$ → work → change in $U$.
- Divide by $q$ → the moving particle drops out → a property of the two points.
- Released $+q$ speeds up toward lower $V$; released $-q$ speeds up toward higher $V$.
- Same $|q\,\Delta V|$ → same kinetic energy change in size; a smaller mass gives a greater speed from rest.

**Refuted**

- ✗ "Voltage is energy." ✓ It is energy **per unit charge**.
- ✗ "A point has a voltage by itself." ✓ It needs a chosen reference.

**Boundary**

- One potential per point holds for static fields. Induced fields (ch05) break it.

**Next:** ch02.it02 connects potential and field in both directions.
