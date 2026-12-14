## Dielectrics: Matter Inside the Gap

### Advance Organizer

You can already find the capacitance $C = Q/V$ of two plates with empty space between them, and the energy stored in them. Real capacitors almost always have an insulating material in that space. Such a material is called a **dielectric**.

This unit answers one question: **when a slab of insulator slides into a charged capacitor, what happens to the field $E$, the voltage $V$, the charge $Q$ and the energy $U$?** ("Voltage" means the potential difference $V$ between the plates.)

You need three new ideas:

1. A polarized material weakens the field inside itself.
2. A number $\kappa$ (Greek "kappa") measures how much.
3. The outcome depends on what is **held fixed**: the charge or the voltage.

Two refreshers:

- **Conductors and insulators:** charges in a metal can travel until the field inside is zero, while charges in an insulator stay attached to their molecules and can only shift slightly.
- **Field energy:** a charged capacitor stores $U = \tfrac12 CV^2 = Q^2/2C$, and in empty space each cubic metre of field holds $\tfrac12\varepsilon_0E^2$.

> [!question] Entry Prediction  
> A capacitor is charged, then **disconnected** so that no charge can reach or leave its plates. You slide a glass slab into the gap.
>
> 1. Does the stored energy rise, fall, or stay the same?
> 2. Does the capacitor pull the slab in, or push it out?
>
> Write down both answers and one reason before opening the key.

> [!check]- Answer & Why  
> **The energy falls, and the slab is pulled in.**
>
> The glass weakens the field between the plates while the charge on them stays the same. A weaker field means a smaller voltage, and $U = \tfrac12 QV$ therefore drops. The missing energy is the work the electric force does in pulling the slab in. The sections below build each link.

### Intuition to Formalism (Concreteness Fading)

#### Concrete scene: the voltage drops

Take an empty capacitor with $C_0 = 200\text{ pF}$ and plate gap $d = 1.00\text{ mm}$. The subscript $0$ means "before the slab". (1 pF $= 10^{-12}$ F.)

A **battery** is a device that keeps a fixed potential difference between its two metal ends, supplying or taking back whatever charge that requires. Connect a $100$ V battery, then disconnect it. The plates now hold

$$
Q_0 = C_0V_0 = (200\text{ pF})(100\text{ V}) = 20\text{ nC}
$$

Now slide in a glass slab that fills the gap. An ideal voltmeter (one that reads $V$ without taking any charge off the plates) falls from $100$ V to $20$ V.

The charge had nowhere to go, yet the voltage is five times smaller. Since $V = Ed$ and $d$ did not change, **the field inside must be five times weaker**.

#### Picture: where the weakening comes from

Each molecule in the glass becomes a slightly stretched or turned **dipole** (a $+$ and a $-$ separated by a tiny distance). Its negative end leans toward the positive plate.

Inside the slab, the $+$ end of one molecule sits next to the $-$ end of its neighbor, and they cancel on average. Only the two faces are left with uncancelled charge. This is **bound charge**: it belongs to the molecules and cannot leave the glass. The charge on the metal plates is **free charge**.

The drawing uses a material that halves the field, so the lines are easy to count. The thin gaps beside the slab are drawn only to make the faces visible.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 265" width="100%" role="img" aria-label="Field lines through a dielectric slab (svg_diagram)">  
<title>Isolated capacitor with a slab that halves the field (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="260" y="17" font-size="14">Isolated capacitor, κ = 2 (svg_diagram)</text>  
<text x="98" y="40">gap: E₀</text>  
<text x="260" y="40">inside slab: E₀/2</text>  
<text x="422" y="40">gap: E₀</text>  
<rect x="135" y="50" width="250" height="180" fill="currentColor" fill-opacity="0.08" stroke="currentColor" />  
<rect x="50" y="50" width="12" height="180" />  
<rect x="458" y="50" width="12" height="180" />  
<path d="M62 75H458 M62 155H458 M62 115H139 M62 195H139 M381 115H458 M381 195H458" stroke="currentColor" stroke-width="1.5" fill="none" />  
<path d="M94 71l8 4-8 4z M94 111l8 4-8 4z M94 151l8 4-8 4z M94 191l8 4-8 4z M256 71l8 4-8 4z M256 151l8 4-8 4z M418 71l8 4-8 4z M418 111l8 4-8 4z M418 151l8 4-8 4z M418 191l8 4-8 4z" />  
<g font-size="18">  
<text x="36" y="81">+</text><text x="36" y="121">+</text><text x="36" y="161">+</text><text x="36" y="201">+</text>  
<text x="484" y="81">−</text><text x="484" y="121">−</text><text x="484" y="161">−</text><text x="484" y="201">−</text>  
<text x="148" y="121">−</text><text x="148" y="201">−</text>  
<text x="372" y="121">+</text><text x="372" y="201">+</text>  
</g>  
<text x="56" y="252">free +Q</text>  
<text x="150" y="252">bound −</text>  
<text x="370" y="252">bound +</text>  
<text x="464" y="252">free −Q</text>  
</g>  
</svg>

Four field lines leave the positive plate. Two end on bound negative charge, so only two cross the slab. Fewer lines through the same area means a weaker field.

#### Naming the ratio

The **dielectric constant** $\kappa$ is the factor by which the material weakens the field, **compared at the same free charge**:

$$
\kappa = \frac{E_0}{E} \qquad (\text{same free charge on the plates})
$$

It is a pure number with no units. When the slab fills the gap, $V = Ed = V_0/\kappa$, so

$$
C = \frac{Q}{V} = \frac{Q}{V_0/\kappa} = \kappa C_0 = \frac{\kappa\varepsilon_0 A}{d}
$$

Capacitance depends only on geometry and material. **$C \to \kappa C_0$ whether or not a battery is attached.** For our glass, $\kappa = 5$.

#### Worked Example A: isolated capacitor (charge held fixed)

Start: $C_0 = 200$ pF, $V_0 = 100$ V, $d = 1.00$ mm, $\kappa = 5$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Before | $Q_0 = 20$ nC, $E_0 = V_0/d = 1.0\times10^5$ V/m, $U_0 = \tfrac12C_0V_0^2 = 1.0\ \mu$J | Record the starting state |
| Frozen | $Q = 20$ nC | No path for charge to reach or leave the plates |
| Material | $C = \kappa C_0 = 1000$ pF | The slab changes $C$ |
| Voltage | $V = Q/C = 20$ V | $Q$ fixed, $C$ up, so $V$ down |
| Field | $E = V/d = 2.0\times10^4$ V/m | Same gap, smaller voltage |
| Energy | $U = Q^2/2C = 0.20\ \mu$J | Use the formula containing the frozen quantity |

**Where did $0.80\ \mu$J go?** Near the plate edges, the field bulges outward (the **fringing field**). It tugs on the bound charges of the entering slab and pulls the slab inward. If your hand lets it in slowly, the slab does $0.80\ \mu$J of work on your hand. Energy is conserved: $1.0 = 0.20 + 0.80$.

#### Worked Example B: battery stays connected (voltage held fixed)

Same capacitor and slab, but the $100$ V battery remains attached.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Frozen | $V = 100$ V | The battery enforces it |
| Material | $C = 1000$ pF | Same change as in Example A |
| Charge | $Q = CV = 100$ nC | The battery moves $80$ nC more through the wires |
| Field | $E = V/d = 1.0\times10^5$ V/m | **Unchanged**: same $V$, same $d$ |
| Energy | $U = \tfrac12CV^2 = 5.0\ \mu$J | It rose by $4.0\ \mu$J |
| Battery's work | $W_{\text{batt}} = V\,\Delta Q = 8.0\ \mu$J | $\Delta V = \Delta U/q$, applied to the added charge |

The battery supplied $8.0\ \mu$J. Of this, $4.0\ \mu$J is newly stored, and the other $4.0\ \mu$J is work done by the slab on your hand as it is pulled in. (We assume slow insertion, with negligible heating of the wires.)

**Why is $E$ unchanged if glass weakens fields?** The free charge became $5$ times larger, and the glass divides the resulting field by $5$. The bound charge is $80$ nC, leaving a net $100 - 80 = 20$ nC, exactly the original charge.

#### The invariant rule

| Quantity | Isolated: $Q$ fixed | Battery connected: $V$ fixed |
| --- | --- | --- |
| $C$ | $\times\kappa$ | $\times\kappa$ |
| $Q$ | unchanged | $\times\kappa$ |
| $V$ | $\div\kappa$ | unchanged |
| $E = V/d$ | $\div\kappa$ | unchanged |
| $U$ | $\div\kappa$ | $\times\kappa$ |

This table assumes a slab that **fills the whole gap**. The procedure behind it is more useful than the table: **freeze, change $C$, then propagate.**

```mermaid
flowchart TD
    A["Slab fills the gap: C becomes κC₀"] --> B{"Can free charge reach or leave the plates?"}
    B -- "No: isolated" --> C["Q is frozen"]
    C --> D["V = Q/C falls"]
    D --> E["E = V/d falls"]
    E --> F["U = Q²/2C falls"]
    B -- "Yes: battery connected" --> G["V is frozen"]
    G --> H["E = V/d is unchanged"]
    H --> I["Q = CV rises"]
    I --> J["U = CV²/2 rises"]
```

#### Faded Example 1

> [!question] Finish the trace  
> $C_0 = 50$ pF is charged to $12$ V and **disconnected**. A slab with $\kappa = 3$ fills the gap.
>
> Given: $Q_0 = 600$ pC and $U_0 = 3.6$ nJ.
>
> Find: the frozen quantity, then $C$, $V$, $U$, and the work done on the slab.

> [!check]- Answer & Why
>
> - **Frozen:** $Q = 600$ pC, because the plates are isolated.
> - $C = 3 \times 50 = 150$ pF, because the material sets $C$.
> - $V = Q/C = 4.0$ V, because the same charge on a larger capacitance needs less voltage.
> - $U = Q^2/2C = 1.2$ nJ, one third of the start.
> - **Work on slab:** $3.6 - 1.2 = 2.4$ nJ. The lost field energy is the work done in pulling the slab in.

#### Faded Example 2: now pull a slab out

> [!question] Less scaffolding  
> A capacitor **with** its slab ($\kappa = 4$) has $C = 400$ pF and stays connected to a $50$ V battery. You pull the slab completely out.
>
> Find the change in $Q$, the change in $U$, and the work your hand does.

> [!check]- Answer & Why
>
> - **Frozen:** $V = 50$ V. Removing the slab gives $C = 400/4 = 100$ pF.
> - **Charge:** $Q$ goes from $20$ nC to $5$ nC, so $15$ nC returns to the battery.
> - **Energy:** $U$ goes from $0.50\ \mu$J to $0.125\ \mu$J, so $\Delta U = -0.375\ \mu$J.
> - **Battery:** it receives $V|\Delta Q| = 0.75\ \mu$J.
> - **Hand:** $0.75 - 0.375 = 0.375\ \mu$J.
>
> Your hand must do positive work because the capacitor pulls the slab back inward. That work and the released field energy both go into the battery.

### First-Principles Mechanism & Misconceptions

#### Why the field weakens but does not vanish

Call the free charge per area $\sigma_f$ and the bound charge per area $\sigma_b$ (both taken as positive amounts). Draw a Gaussian box with one flat face inside the positive metal plate, where $E = 0$, and the other inside the slab. It encloses both charges, which have opposite signs. Gauss's law gives

$$
E = \frac{\sigma_f - \sigma_b}{\varepsilon_0} = E_0 - \frac{\sigma_b}{\varepsilon_0}
$$

Molecules respond to the field that **actually exists** inside the material. In a **linear** material, doubling that field doubles the bound charge: $\sigma_b = s\,\varepsilon_0E$, where $s$ is a number describing how easily the molecules polarize. Substituting,

$$
E = E_0 - sE \quad\Rightarrow\quad E = \frac{E_0}{1+s}
$$

So $\kappa = 1 + s$, and therefore $\sigma_b = \sigma_f\left(1 - \dfrac1\kappa\right)$.

The causal point is that the bound charge needs a surviving field to hold it in place. If $E$ fell to zero, the molecules would relax, and the bound charge would disappear. Here $E$ means the average over many molecules, since the field very close to a single molecule is much more complicated.

**Energy density inside the material.** Dividing $U = \tfrac12CV^2$ by the gap volume $Ad$ gives $\tfrac12\kappa\varepsilon_0E^2$. The extra factor $\kappa$ accounts for energy stored in stretching and aligning the molecules, much like energy in springs.

#### Misconception 1: "A dielectric always increases stored energy"

> [!question] Predict  
> A student argues: "$U = \tfrac12CV^2$ and $C$ goes up by $\kappa$, so $U$ goes up." Where does this fail?

> [!check]- Answer & Why  
> **Refute:** the argument silently holds $V$ fixed. In Example A, $V$ fell from $100$ V to $20$ V, and $U$ fell from $1.0$ to $0.20\ \mu$J. Because $V$ appears squared, its drop outweighs the rise in $C$.
>
> **Repair:** name the frozen quantity **before** choosing a formula. Use $Q^2/2C$ when $Q$ is fixed and $\tfrac12CV^2$ when $V$ is fixed.

#### Misconception 2: "Polarization means charge flows across the gap"

> [!question] Predict  
> In Example A, the voltage fell to $20$ V. A student says charge leaked through the glass from one plate to the other. Now you pull the slab out again. What would each explanation predict for $V$?

> [!check]- Answer & Why  
> **Refute:** if charge had crossed, the plates would hold less than $20$ nC, and $V$ would stay **below** $100$ V after removal. For an ideal insulator, $V$ returns to exactly $100$ V, so the plates kept all $20$ nC.
>
> **Repair:** bound charges shift by less than the size of an atom or rotate in place. No charge travels from face to face. The face charges appear because many tiny shifts fail to cancel at the ends. The bound charge offsets part of the plates' field without removing any plate charge.

#### When the model applies and when it breaks

A constant $\kappa$ assumes a **linear** material below breakdown. **Breakdown** is the point where a very strong field tears charges loose and the insulator suddenly conducts (for dry air, about $3\times10^6$ V/m).

| Situation | What goes wrong |
| --- | --- |
| Field beyond breakdown | Charge really does cross, so $Q$ is no longer fixed on an isolated capacitor |
| Ferroelectrics, such as barium titanate | $\kappa$ depends on field strength and past history |
| Very rapidly reversing fields | Molecules cannot keep up, so $\kappa$ changes. Water has $\kappa \approx 80$ for steady fields but about $1.8$ for the fields in visible light |

Typical steady-field values are: vacuum $1$ exactly, air about $1.0006$, glass roughly $5$ to $10$.

### Contrasting Cases

All four cases start from $C_0 = 200$ pF, $V_0 = 100$ V, $Q_0 = 20$ nC, $U_0 = 1.0\ \mu$J.

| Change made | Held fixed | $C$ | Field in gap | $U$ |
| --- | --- | --- | --- | --- |
| Glass fills gap ($\kappa=5$), isolated | $Q$ | $1000$ pF | $E_0/5$ | $0.20\ \mu$J |
| Glass fills gap, battery on | $V$ | $1000$ pF | $E_0$ | $5.0\ \mu$J |
| **Non-example:** metal sheet of thickness $d/2$, touching neither plate, isolated | $Q$ | $400$ pF | $0$ in metal, $E_0$ elsewhere | $0.50\ \mu$J |
| **Non-example:** empty gap widened to $2d$, isolated | $Q$ | $100$ pF | $E_0$ | $2.0\ \mu$J |

- **Glass, rows 1 and 2:** identical material and identical $C$, but opposite energy changes.
- **Metal:** its mobile charges travel across the sheet until the field inside it is exactly zero. Only the remaining distance $d/2$ contributes to $V = \int E\,dl$, so $V$ halves. It behaves like an unlimited $\kappa$ in the space it occupies.
- **Wider gap:** $C$ changes through geometry alone. No material polarizes, so no $\kappa$ enters.

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> Without formulas, explain the chain from "slab inserted" to "weaker field" at fixed charge. Then explain why the field cannot drop to zero in an ordinary dielectric.

> [!check]- Answer & Why  
> The plates' field stretches or turns the molecules. Neighboring charges cancel inside the slab, leaving opposite bound charges on its faces. Their field opposes the plates' field, so the total inside is smaller.
>
> It cannot reach zero because a remaining field is what keeps the molecules polarized. With no field, the bound charge would vanish, and nothing would be opposing the plates.

> [!question] 2. Discrimination  
> For each case, state what is fixed and whether a constant-$\kappa$ analysis applies.
>
> - (a) A charged capacitor is removed from all wires, then its gap is filled with insulating oil.
> - (b) A capacitor wired to a $9$ V battery is filled with the same oil.
> - (c) A capacitor wired to a battery has its empty gap squeezed to half.
> - (d) An isolated capacitor sparks through its insulator.

> [!check]- Answer & Why
>
> - **(a)** $Q$ is fixed and $\kappa$ applies: $V$, $E$ and $U$ divide by $\kappa$.
> - **(b)** $V$ is fixed and $\kappa$ applies: $Q$ and $U$ multiply by $\kappa$, while $E$ is unchanged.
> - **(c)** $V$ is fixed, but this is a geometry change with no $\kappa$. $C$, $Q$, $E$ and $U$ all double.
> - **(d)** $Q$ is **not** fixed, since charge crosses during breakdown. The model fails.

> [!question] 3. Novel transfer: a half-filled gap  
> An isolated capacitor has $C_0 = 100$ pF and $V_0 = 120$ V. A slab with $\kappa = 3$ and thickness $d/2$ is inserted flat against one plate. Find $V$, $C$ and $U$. Start from the field, not from the table.

> [!check]- Answer & Why  
> $Q = 12$ nC stays fixed. Half the distance has field $E_0$ and half has $E_0/3$. Adding $E \times$ distance:
>
> $$
> V = E_0\frac d2 + \frac{E_0}{3}\frac d2 = \frac{V_0}{2} + \frac{V_0}{6} = 80\text{ V}
> $$
>
> Then $C = Q/V = 150$ pF and $U = Q^2/2C = 0.48\ \mu$J, down from $0.72\ \mu$J.
>
> Note that $C$ is **not** $3C_0$. The factor $\kappa$ weakens the field only where the material is.

> [!question] 4. Novel transfer: the condition changes midway  
> $C_0 = 100$ pF is connected to $10$ V. With the battery attached, a $\kappa = 4$ slab fills the gap. The battery is **then** disconnected, and **then** the slab is removed. Find the final $V$ and $U$, and the work done by your hand during removal.

> [!check]- Answer & Why  
> **Insertion, $V$ fixed:** $C = 400$ pF, $Q = 4.0$ nC, $U = 20$ nJ.
>
> **Removal, $Q$ fixed:** $C = 100$ pF, so $V = Q/C = 40$ V and $U = Q^2/2C = 80$ nJ.
>
> **Hand's work:** $80 - 20 = 60$ nJ.
>
> The frozen quantity belongs to each **step**, not to the whole problem. Voltage can end up four times the battery's value because you do work pulling the slab away from the charges attracting it.

> [!question] 5. Spiral link: induced charge and dipoles  
> A metal slab and a glass slab both develop opposite charges on their faces in a capacitor.
>
> - (a) How do the charges get there in each?
> - (b) Using the dipole field picture, why does an aligned molecule oppose the applied field in the region between its two charges?

> [!check]- Answer & Why  
> **(a)** In metal, mobile charges travel across the slab until the interior field is zero. In glass, bound charges only shift or rotate, so the cancellation is partial.
>
> **(b)** The aligned molecule has its $-$ end toward the positive plate and its $+$ end toward the negative plate. Field runs from $+$ to $-$, so between those two charges it points **backward** relative to the applied field. Superposing the two gives a smaller total.

### Retention Anchors

**Primitives**

- **Dielectric:** an insulator that polarizes in a field.
- **$\kappa$:** $E_0/E$ at the same free charge.
- **Full filling:** $C = \kappa C_0$, with or without a battery.
- **Bound face charge:** $\sigma_b = \sigma_f(1 - 1/\kappa)$.

**Causal edges**

- Applied field → molecules polarize → bound face charge → weaker internal field.
- Isolated: $Q$ fixed → $V$ falls → $U$ falls.
- Battery connected: $V$ fixed → $Q$ rises → $U$ rises.
- In both cases, fringing field → slab pulled inward.
- Partial filling → add $E \times$ distance region by region.

**Refuted**

- "A dielectric always raises $U$." It lowers $U$ at fixed $Q$.
- "Polarization carries charge across the gap." Bound charge stays in its molecules.

**Boundary:** constant $\kappa$ requires a linear material, below breakdown, in steady or slowly changing fields.
