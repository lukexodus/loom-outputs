## Electrolysis

### Advance Organizer

**Where you are.** A galvanic cell lets a spontaneous reaction push electrons through a wire. This unit runs the process the other way: an outside source pushes electrons so that a reaction with $\Delta G > 0$ happens anyway.

**What you bring:**

- **Moles:** 1 mol is $6.022\times10^{23}$ particles, and molar mass converts moles to grams.
- **Charge, current, voltage:** current is coulombs per second (1 ampere = 1 A = 1 C/s), and voltage is joules per coulomb (1 V = 1 J/C).
- **Nernst equation:** a cell's potential depends on concentrations, $E = E^\circ - (RT/nF)\ln Q$.

**Problem solved.** Given a solution or melt, a current and a time, you will predict what forms at each metal or graphite contact and how many grams.

**Three new words:**

- **Electrolysis:** using electrical energy to force a chemical change.
- **Electrolyte:** a liquid containing ions that can move, either a solution or a melted salt.
- **Inert electrode:** a conductor, such as graphite or platinum, that carries electrons but is not itself used up.

> [!question] Entry Prediction  
> Two graphite rods sit in copper(II) chloride solution, $\text{CuCl}_2(aq)$.
>
> 1. You connect a 3 V battery pack. Does copper appear on the rod wired to **+** or to **−**?
> 2. Would a 0.5 V source do the same job?
>
> Commit to both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **The − rod.** The source pushes electrons into that rod, and $\text{Cu}^{2+}$ ions need electrons to become Cu atoms.
> 2. **No** (at standard concentrations). Splitting $\text{CuCl}_2$ requires at least 1.02 V. The calculation follows below.

---

### Concrete-to-Abstract Model

#### The concrete case

Switch on the supply. A reddish-brown copper coat grows on one rod, and pale green chlorine gas bubbles from the other.

$$
\text{CuCl}_2(aq) \rightarrow \text{Cu}(s) + \text{Cl}_2(g)
$$

```mermaid
flowchart LR
    A["ANODE (+)<br/>oxidation<br/>2Cl⁻ → Cl₂ + 2e⁻"]
    P["Power supply<br/>acts as an electron pump"]
    C["CATHODE (−)<br/>reduction<br/>Cu²⁺ + 2e⁻ → Cu"]
    S["Solution<br/>Cu²⁺ and Cl⁻"]
    A -- "electrons pulled out" --> P
    P -- "electrons pushed in" --> C
    S -- "Cl⁻ moves" --> A
    S -- "Cu²⁺ moves" --> C
```

Electrons travel only through the wires. Ions travel only through the liquid. The two paths together make a complete circuit.

#### Why a supply is needed

Use the reduction potentials: $\text{Cu}^{2+}/\text{Cu} = +0.34$ V and $\text{Cl}_2/\text{Cl}^- = +1.36$ V.

$$
E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}} = 0.34 - 1.36 = -1.02\ \text{V}
$$

$$
\Delta G^\circ = -nFE^\circ = -(2)(96485)(-1.02) \approx +197\ \text{kJ}
$$

A positive $\Delta G^\circ$ means the reaction will not go this way on its own. The supply must provide **more than 1.02 V** to drive it.

- **Below 1.02 V:** no sustained electrolysis.
- **Exactly 1.02 V:** the push from the supply balances the push from the reaction, so there is no net change.
- **Above 1.02 V:** products form.

The supply does **not** change the equilibrium constant $K$. It does electrical work on the system. If you disconnect it while the products can still reach each other, the spontaneous direction is back toward $\text{CuCl}_2$.

#### Signs: compare with the galvanic cell

| Feature | Galvanic cell | Electrolytic cell |
| --- | --- | --- |
| Overall reaction | $\Delta G < 0$ | $\Delta G > 0$ |
| Energy flow | chemical to electrical | electrical to chemical |
| Anode does | oxidation | oxidation |
| Cathode does | reduction | reduction |
| **Anode sign** | **−** | **+** |
| **Cathode sign** | **+** | **−** |

The names follow the **chemistry**. The signs follow **who is pushing**. In a galvanic cell the reaction releases electrons at the anode, making it the negative terminal. In electrolysis the supply pulls electrons out of the anode, so the anode is wired to +.

#### From current to grams

An ammeter counts charge per second, and the half-reaction tells you how many electrons each product particle costs. That gives a chain of conversions.

```mermaid
flowchart LR
    I["current I (A)<br/>and time t (s)"] -- "multiply" --> Q["charge (C)"]
    Q -- "divide by F" --> E["moles of electrons"]
    E -- "divide by electrons<br/>per product particle" --> N["moles of product"]
    N -- "multiply by<br/>molar mass" --> M["mass (g)"]
```

Here $F = 96485$ C per mole of electrons. Write $Q_e$ for charge, to keep it separate from the reaction quotient $Q$:

$$
Q_e = It \qquad m = \frac{It}{zF}\times M
$$

$M$ is molar mass, and $z$ is the number of electrons per particle of product ($z=2$ for Cu).

#### When there is more than one candidate

Water can also gain or lose electrons:

- At the cathode: $2\text{H}_2\text{O} + 2e^- \rightarrow \text{H}_2 + 2\text{OH}^-$, with $E^\circ = -0.83$ V.
- At the anode: $2\text{H}_2\text{O} \rightarrow \text{O}_2 + 4\text{H}^+ + 4e^-$, where the reduction potential of this couple is $+1.23$ V.

So each electrode hosts a **competition**.

```mermaid
flowchart TD
    S["List all candidates:<br/>dissolved ions, water, electrode metal"]
    S --> C["Cathode<br/>favored: HIGHEST reduction potential"]
    S --> A["Anode<br/>favored: LOWEST reduction potential"]
    C --> K["Then check overpotential and concentration:<br/>they can reverse a close contest"]
    A --> K
```

**Overpotential** is the extra voltage, beyond the value calculated from potentials, needed to make an electrode reaction run at a useful rate. Its cause is a kinetic barrier. It is often large for making $\text{O}_2$, where four electrons must be removed and an O=O bond built.

In concentrated $\text{CuCl}_2$, water ($+1.23$ V) should be oxidized more easily than chloride ($+1.36$ V). Yet mainly chlorine forms, because oxygen's overpotential is much larger than chlorine's.

| Question | Thermodynamic control | Kinetic control |
| --- | --- | --- |
| What decides? | which products need less energy | which reaction has the lower barrier |
| Anode prediction | $\text{O}_2$ | $\text{Cl}_2$ |
| What is observed in concentrated chloride |  | mainly $\text{Cl}_2$ ✔ |

**Invariant:** electrons are conserved. Every electron entering the cathode is matched by one leaving the anode.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

**A current of 2.00 A passes through concentrated $\text{CuCl}_2(aq)$ with graphite electrodes for 30.0 min. What forms, and how much?**

| Step | Work | Why |
| --- | --- | --- |
| 1. List candidates | cathode: $\text{Cu}^{2+}$ or water; anode: $\text{Cl}^-$ or water | Water is always present in a solution. |
| 2. Cathode | $+0.34 > -0.83$, so Cu | The higher reduction potential takes electrons more readily. |
| 3. Anode | $\text{Cl}_2$ | The values are close and oxygen has the larger overpotential. |
| 4. Charge | $2.00 \times 1800 = 3600$ C | Amperes are per **second**, so convert minutes. |
| 5. Electrons | $3600/96485 = 0.03731$ mol | $F$ converts coulombs to moles of electrons. |
| 6. Copper | $0.03731/2 = 0.01866$ mol; $\times 63.55 = 1.19$ g | Each Cu atom costs 2 electrons. |
| 7. Chlorine | $0.03731/2 = 0.01866$ mol; $\times 70.90 = 1.32$ g | Each $\text{Cl}_2$ releases 2 electrons. |

**Check:** $0.01866$ mol of $\text{CuCl}_2$ (134.45 g/mol) is 2.51 g, which equals $1.19 + 1.32$ g. Mass is conserved.

#### Faded example

**A current of 1.50 A passes through $\text{AgNO}_3(aq)$ with platinum electrodes for 20.0 min.**

Given to you:

- Cathode candidates are $\text{Ag}^+$ ($+0.80$ V) and water ($-0.83$ V), so **silver** plates: $\text{Ag}^+ + e^- \rightarrow \text{Ag}$.
- Nitrogen in $\text{NO}_3^-$ is already at its highest oxidation number, $+5$, so nitrate is not oxidized here.
- $Q_e = 1.50 \times 1200 = 1800$ C.

> [!question] Faded Step  
> Finish it: (a) name the anode product, (b) find the minimum standard voltage, and (c) calculate the mass of each product.

> [!check]- Answer & Why  
> **(a)** Water is the only practical candidate, so **$\text{O}_2$** forms: $2\text{H}_2\text{O} \rightarrow \text{O}_2 + 4\text{H}^+ + 4e^-$.
>
> **(b)** $E^\circ_{\text{cell}} = 0.80 - 1.23 = -0.43$ V, so more than **0.43 V** is needed. Oxygen's overpotential raises the practical value.
>
> **(c)** Moles of electrons $= 1800/96485 = 0.01866$ mol.
>
> - Ag: $0.01866 \times 107.87 = $ **2.01 g**, because $z = 1$.
> - $\text{O}_2$: $(0.01866/4) \times 32.00 = $ **0.149 g**, because $z = 4$.
>
> The same electrons pass through both electrodes, but the mole amounts differ because each product has a different electron cost.

#### Misconception repair 1: "The anode is always negative"

**Why it tempts:** you learned it that way for galvanic cells.

**Repair:** "anode" means *where oxidation happens*. Its sign depends on the kind of cell. Under electrolysis, the supply's + terminal pulls electrons out of the anode. Negative ions move toward it, and positive ions move toward the − cathode.

#### Misconception repair 2: "Electrolyzing a salt solution plates out its metal"

**Test it** with concentrated $\text{NaCl}(aq)$. At the cathode, $\text{Na}^+$ has $E^\circ = -2.71$ V and water has $-0.83$ V. Water wins by nearly 1.9 V, so you get **$\text{H}_2$ gas, not sodium metal**. Chlorine forms at the anode:

$$
2\text{NaCl} + 2\text{H}_2\text{O} \rightarrow \text{H}_2 + \text{Cl}_2 + 2\text{NaOH}
$$

**Contrast:** *melted* NaCl contains no water, so $\text{Na}^+$ is the only thing to reduce, and sodium metal does form.

#### Where the model breaks

| Assumption | When it fails |
| --- | --- |
| Standard potentials pick the product | Overpotential or unusual concentrations can reverse close contests. Very dilute chloride gives mostly $\text{O}_2$. |
| Electrodes are inert | A copper anode can itself dissolve: $\text{Cu} \rightarrow \text{Cu}^{2+} + 2e^-$. |
| All charge makes the intended product | Side reactions lower the **current efficiency**, the fraction of charge that makes what you wanted. Actual mass = ideal mass × efficiency. |

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> A student electrolyzes concentrated $\text{MgCl}_2(aq)$ with graphite electrodes, expecting magnesium metal. Given $E^\circ(\text{Mg}^{2+}/\text{Mg}) = -2.37$ V, what forms at each electrode, which electrode is positive, and why? What change would give magnesium?

> [!check]- Answer & Why
>
> - **Cathode (−): $\text{H}_2$.** Water ($-0.83$ V) is far easier to reduce than $\text{Mg}^{2+}$ ($-2.37$ V). The $\text{OH}^-$ produced can combine with $\text{Mg}^{2+}$ to give solid $\text{Mg(OH)}_2$.
> - **Anode (+): mainly $\text{Cl}_2$.** Chloride is concentrated, and oxygen has a large overpotential.
> - **The anode is positive** because the supply pulls electrons out of it.
> - **To get Mg:** electrolyze *melted* $\text{MgCl}_2$, which removes the competing water.

> [!question] 2. New system  
> A current of 0.800 A passes through $\text{KI}(aq)$ for 45.0 min with graphite electrodes. Use $E^\circ(\text{K}^+/\text{K}) = -2.93$ V and $E^\circ(\text{I}_2/\text{I}^-) = +0.54$ V. Predict both products, their masses and the minimum standard voltage. Assume full efficiency and that the products stay apart. Molar masses: $\text{H}_2 = 2.016$ and $\text{I}_2 = 253.8$ g/mol.

> [!check]- Answer & Why  
> **Products:** water ($-0.83$ V) beats $\text{K}^+$, so **$\text{H}_2$** forms at the cathode. Iodide ($+0.54$ V) is oxidized more easily than water ($+1.23$ V), so **$\text{I}_2$** forms at the anode, seen as a brown color.
>
> **Voltage:** $E^\circ_{\text{cell}} = -0.83 - 0.54 = -1.37$ V, so more than **1.37 V** is needed.
>
> **Masses:** $Q_e = 0.800 \times 2700 = 2160$ C, giving $0.02239$ mol of electrons. Both products have $z = 2$, so each is $0.01119$ mol.
>
> - $\text{H}_2$: **0.0226 g**
> - $\text{I}_2$: **2.84 g**

> [!question] 3. Work backward and check the boundary  
> You plate 0.500 g of copper from $\text{CuSO}_4(aq)$ at 1.00 A, using a **copper** anode. Current efficiency is 95% at both electrodes. How long does it take? What happens to the anode's mass and to the $\text{Cu}^{2+}$ concentration?

> [!check]- Answer & Why  
> **Moles:** $0.500/63.55 = 0.007868$ mol Cu, which needs $0.01574$ mol of electrons, or $1518$ C.
>
> **Allow for efficiency:** you must supply *more* charge, $1518/0.95 = 1598$ C. At 1.00 A this is **1598 s, about 26.6 min**.
>
> **Anode:** copper dissolves instead of water being oxidized, because $+0.34$ V is much lower than $+1.23$ V. It loses about **0.500 g**.
>
> **Concentration:** essentially **unchanged**, since each $\text{Cu}^{2+}$ removed at the cathode is replaced at the anode.

---

### Retention Anchors

**Core primitives**

- Oxidation happens at the anode and reduction at the cathode, in every cell.
- In electrolysis the anode is **+** and the cathode is **−**.
- $Q_e = It$, moles of electrons $= Q_e/F$, then use the half-reaction and molar mass.

**Causal edges**

- $\Delta G > 0$ → an external voltage greater than $-E_{\text{cell}}$ is required.
- More charge → more moles of electrons → proportionally more product.
- More electrons per particle → fewer moles of product from the same charge.
- Large kinetic barrier → large overpotential → the energetically favored product may lose.

**Boundary conditions**

- Always list water and the electrode itself as candidates.
- $E^\circ$ alone can mispredict products when contests are close or concentrations are far from standard.
- Calculated masses are for 100% current efficiency unless stated otherwise.
