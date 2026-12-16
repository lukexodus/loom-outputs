## Oxidation-Reduction: Electron Transfer and Reduction Potential

### Advance Organizer

**Where you are.** This is the last tool in the pre-training kit that this unit needs to connect chemistry to cell energy. Glycolysis, the citric acid cycle, oxidative phosphorylation and photosynthesis all involve moving electrons from one molecule to another.

**What you bring.**

- **ΔG and Q:** a negative ΔG gives the direction of net change, and concentrations can shift ΔG away from ΔG°'.
- **Structures:** in skeletal formulas each vertex is a carbon, and hydroxyl, carbonyl and carboxyl are reactive groups.
- **Voltage:** moving charge across a voltage difference costs or releases energy.
- **Electronegativity:** in a polar bond, the more electronegative atom pulls the shared electrons harder.

**The problem solved.** Given two molecules, which one hands electrons to the other, and how much free energy does that release?

> [!question] Entry Prediction  
> A strip of zinc metal is dipped into a blue solution of copper ions ($\text{Cu}^{2+}$). All oxygen has been removed and the container is sealed.
>
> 1. Does a reaction happen?
> 2. Can anything be "oxidized" here?
>
> Commit to both answers and one reason before opening.

> [!check]- Answer & Why
>
> 1. **Yes.** Reddish copper metal coats the zinc, and the blue color fades.
> 2. **Yes, the zinc is oxidized.** It loses two electrons and becomes $\text{Zn}^{2+}$. Copper ions gain them and become copper metal.
>
> **Why:** oxidation is defined by electron loss. Oxygen is not required. If you predicted "nothing happens", the word *oxidation* was probably pointing you toward oxygen.

### Concrete-to-Abstract Model

#### 1. The grounded case: one reaction, two halves

$$
\text{Zn} + \text{Cu}^{2+} \rightarrow \text{Zn}^{2+} + \text{Cu}
$$

Split it into two **half-reactions**, each showing one side of the electron trade:

| Half-reaction | What happens | Name | Role |
| --- | --- | --- | --- |
| $\text{Zn} \rightarrow \text{Zn}^{2+} + 2e^-$ | loses electrons | **oxidation** | Zn is the **reducing agent** (electron donor) |
| $\text{Cu}^{2+} + 2e^- \rightarrow \text{Cu}$ | gains electrons | **reduction** | $\text{Cu}^{2+}$ is the **oxidizing agent** (electron acceptor) |

A memory aid is **OIL RIG**: Oxidation Is Loss, Reduction Is Gain (of electrons).

The halves always come in pairs. Free electrons do not build up in the solution, so every electron lost by one species is gained by another.

The two forms of one substance, such as $\text{Cu}^{2+}$ and $\text{Cu}$, are called a **redox pair**, written oxidized/reduced: $\text{Cu}^{2+}/\text{Cu}$.

#### 2. Bookkeeping when electrons are shared

Zinc visibly changes charge. Carbon compounds share electrons in covalent bonds, so we need an accounting rule called the **oxidation state**:

1. In each bond, assign both shared electrons to the more electronegative atom.
2. Split bonds between identical atoms equally.
3. Oxidation state = (valence electrons of the free atom) − (electrons assigned to it).

The electronegativity order is O > C > H. So carbon **wins** the electrons in a C–H bond and **loses** them in a C–O bond.

For methane, $\text{CH}_4$, carbon is assigned all 8 bonding electrons: $4 - 8 = -4$. Repeat this along a series:

| Molecule | Formula | Carbon's bonds | Oxidation state of C |
| --- | --- | --- | --- |
| Methane | $\text{CH}_4$ | 4 C–H | **−4** (most reduced) |
| Methanol | $\text{CH}_3\text{OH}$ | 3 C–H, 1 C–O | **−2** |
| Formaldehyde | $\text{CH}_2\text{O}$ | 2 C–H, C=O | **0** |
| Formic acid | $\text{HCOOH}$ | 1 C–H, 3 bonds to O | **+2** |
| Carbon dioxide | $\text{CO}_2$ | 4 bonds to O | **+4** (most oxidized) |

Each step down the table removes 2 electrons from carbon. **More C–H means more reduced; more C–O means more oxidized.** Oxidation states are a counting device, not the actual charge on the atom.

#### 3. A reusable electron carrier

Cells often move electrons using **NAD⁺** (nicotinamide adenine dinucleotide). Its structure is not needed here. Think of it as a shuttle with two states:

$$
\text{NAD}^+ + 2e^- + \text{H}^+ \rightleftharpoons \text{NADH}
$$

NAD⁺ is the empty, oxidized form. NADH is the loaded, reduced form. Electrons often travel together with protons ($\text{H}^+$), so count electrons, not just hydrogens.

```mermaid
stateDiagram-v2
    Empty: NAD+ (empty, oxidized)
    Loaded: NADH (loaded, reduced)
    Empty --> Loaded: takes 2 electrons from a fuel molecule
    Loaded --> Empty: gives 2 electrons to an acceptor
```

A cell has a limited supply of this carrier. It must be unloaded before it can be loaded again.

#### 4. Reduction potential: who holds electrons more tightly?

The **standard reduction potential**, $E^{\circ\prime}$, is a voltage that scores how strongly the oxidized member of a pair pulls in electrons.

- The prime (′) means biochemical standard conditions: pH 7, with other dissolved substances at 1 M and gases at standard pressure, here at 25 °C.
- Tables write every half-reaction **as a reduction**.
- The numbers are measured relative to a hydrogen reference electrode.

**More positive $E^{\circ\prime}$ means electrons are held more tightly.** It helps to picture **electron pressure**, the tendency to push electrons away. Pressure is *high* when $E^{\circ\prime}$ is *low* (negative). Electrons move from high pressure to low pressure, which means toward the more positive $E^{\circ\prime}$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 490" width="100%" role="img" aria-label="Redox ladder (svg_diagram)">  
<title>Redox ladder (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="490" fill="`#ffffff`" />  
<text x="20" y="24" font-family="sans-serif" font-size="15" font-weight="bold" fill="`#111111`">Redox ladder (svg_diagram): electrons fall downward</text>  
<text x="20" y="46" font-family="sans-serif" font-size="12" fill="`#444444`">E°′ in volts (oxidized / reduced)</text>  
<line x1="90" y1="60" x2="90" y2="455" stroke="`#111111`" stroke-width="2" />  
<g stroke="`#2563eb`" stroke-width="2">  
<line x1="90" y1="70" x2="350" y2="70" />  
<line x1="90" y1="97" x2="350" y2="97" />  
<line x1="90" y1="136" x2="350" y2="136" />  
<line x1="90" y1="202" x2="350" y2="202" />  
<line x1="90" y1="268" x2="350" y2="268" />  
<line x1="90" y1="439" x2="350" y2="439" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="30" y="74">−0.41</text>  
<text x="30" y="101">−0.32</text>  
<text x="30" y="140">−0.19</text>  
<text x="30" y="206">+0.03</text>  
<text x="30" y="272">+0.25</text>  
<text x="30" y="443">+0.82</text>  
<text x="105" y="65">2H⁺ / H₂</text>  
<text x="105" y="92">NAD⁺ / NADH</text>  
<text x="105" y="131">pyruvate / lactate</text>  
<text x="105" y="197">fumarate / succinate</text>  
<text x="105" y="263">cytochrome c, Fe³⁺ / Fe²⁺</text>  
<text x="105" y="434">½O₂ / H₂O</text>  
</g>  
<line x1="380" y1="97" x2="380" y2="427" stroke="`#dc2626`" stroke-width="4" />  
<polygon points="380,439 372,423 388,423" fill="`#dc2626`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="400" y="240">NADH → O₂</text>  
<text x="400" y="262">gap ΔE°′ = 1.14 V</text>  
<text x="400" y="284">ΔG°′ ≈ −220 kJ/mol</text>  
<text x="400" y="306">(per 2 electrons)</text>  
<text x="200" y="465">bottom: holds electrons tightly</text>  
<text x="400" y="80">top: gives electrons readily</text>  
</g>  
</svg>

Cytochrome c is a carrier molecule with an iron atom that accepts **one** electron at a time. Pyruvate, lactate, fumarate and succinate are small carbon molecules that you will meet again.

#### 5. From voltage gap to free energy

You already know that charge moving through a voltage difference changes free energy. Electrons are negative, so moving toward a more positive potential **releases** energy:

$$
\Delta G^{\circ\prime} = -nF\,\Delta E^{\circ\prime}
$$

$$
\Delta E^{\circ\prime} = E^{\circ\prime}_{\text{acceptor}} - E^{\circ\prime}_{\text{donor}}
$$

- $n$ is the number of electrons transferred in the balanced reaction.
- $F \approx 96.5$ kJ per volt per mole of electrons.
- A positive $\Delta E^{\circ\prime}$ gives a negative $\Delta G^{\circ\prime}$, so the reaction is favorable under standard conditions.

**Invariant:** under standard conditions, electrons flow from the reduced form of the lower-$E^{\circ\prime}$ pair to the oxidized form of the higher-$E^{\circ\prime}$ pair.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: NADH passes electrons to oxygen

**Step 1: Compare the potentials.** NAD⁺/NADH is −0.32 V and O₂/H₂O is +0.82 V.  
*Why:* the more positive pair receives the electrons, so O₂ is the acceptor and NADH is the donor.

**Step 2: Flip the donor's half-reaction.**

$$
\text{NADH} \rightarrow \text{NAD}^+ + \text{H}^+ + 2e^-
$$

*Why:* tables list reductions, but the donor is being oxidized.

**Step 3: Write the acceptor's half-reaction with the same number of electrons.**

$$
\tfrac{1}{2}\text{O}_2 + 2\text{H}^+ + 2e^- \rightarrow \text{H}_2\text{O}
$$

**Step 4: Add them and cancel the electrons.**

$$
\text{NADH} + \text{H}^+ + \tfrac{1}{2}\text{O}_2 \rightarrow \text{NAD}^+ + \text{H}_2\text{O}
$$

**Step 5: Find the gap.** $\Delta E^{\circ\prime} = 0.82 - (-0.32) = +1.14$ V.  
*Why:* subtracting the donor's table value already accounts for flipping it. Do not change the sign a second time.

**Step 6: Convert to energy.**

$$
\Delta G^{\circ\prime} = -(2)(96.5)(1.14) \approx -220 \text{ kJ/mol}
$$

**Connecting back to the ΔG ledger:** this large negative value gives the direction, not the speed. NADH exposed to air reacts only very slowly, because there is still an activation barrier.

```mermaid
flowchart LR
    D["NADH<br/>donor"] -->|"is oxidized"| DO["NAD+ and H+"]
    D -->|"2 electrons"| A["half O2 and 2 H+<br/>acceptor"]
    A -->|"is reduced"| AR["H2O"]
```

#### Faded practice: succinate passes electrons to oxygen

Succinate is $^-\text{OOC–CH}_2\text{–CH}_2\text{–COO}^-$. Fumarate is $^-\text{OOC–CH=CH–COO}^-$.

> [!question] Complete the missing steps
>
> - **Given:** fumarate/succinate is +0.03 V and ½O₂/H₂O is +0.82 V.
> - **Given:** each middle carbon in succinate has oxidation state −2.
> - **(a)** Find the oxidation state of each middle carbon in fumarate. How many electrons left the molecule?
> - **(b)** Name what is oxidized and what is reduced.
> - **(c)** Compute $\Delta E^{\circ\prime}$ and $\Delta G^{\circ\prime}$.

> [!check]- Answer & Why  
> **(a)** Each middle carbon is assigned 2 electrons from C–H, 2 from its half of C=C and 1 from C–C, for a total of 5. Its oxidation state is $4 - 5 = -1$. Each carbon rose from −2 to −1, so **2 electrons** left in total.
>
> **(b)** Succinate is oxidized to fumarate. O₂ is reduced to water. O₂ has the more positive $E^{\circ\prime}$, so it takes the electrons.
>
> **(c)** $\Delta E^{\circ\prime} = 0.82 - 0.03 = 0.79$ V, and $\Delta G^{\circ\prime} = -(2)(96.5)(0.79) \approx -152$ kJ/mol.
>
> **Why it is less than for NADH:** succinate's electrons start lower on the ladder, so they have a shorter distance to fall.

#### Misconception repair

**"Oxidation always involves oxygen."** Zinc was oxidized by copper ions with no oxygen present. Lactate can be oxidized to pyruvate by NAD⁺, again without O₂. The carbon carrying the hydroxyl goes from 0 to +2 as it becomes a carbonyl. Oxygen is a common and strong electron taker, but the definition is **loss of electrons**.

**"Electrons flow toward the more negative potential."** They flow toward the **more positive** $E^{\circ\prime}$, where they are held more tightly. If you reverse the NADH example, $\Delta E^{\circ\prime} = -1.14$ V and $\Delta G^{\circ\prime} = +220$ kJ/mol. That would mean water spontaneously handing electrons to NAD⁺ under standard conditions, which it does not.

#### Boundary: standard values are not cell values

Consider lactate giving electrons to NAD⁺:

$$
\Delta E^{\circ\prime} = -0.32 - (-0.19) = -0.13 \text{ V}, \qquad \Delta G^{\circ\prime} \approx +25 \text{ kJ/mol}
$$

It is unfavorable at standard conditions. Now use your rule $\Delta G = \Delta G^{\circ\prime} + RT \ln Q$. Suppose NADH/NAD⁺ = 0.001 and pyruvate/lactate = 0.01, so $Q = 10^{-5}$. With $RT \approx 2.48$ kJ/mol:

$$
\Delta G \approx 25 + 2.48 \ln(10^{-5}) \approx 25 - 28.5 = -3.5 \text{ kJ/mol}
$$

The direction has flipped. These ratios are illustrative, not measurements. The ladder predicts direction reliably at standard conditions. In a cell, concentration ratios shift the real potentials, and small gaps are the easiest to reverse.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> A classmate says, "NADH contains 220 kJ/mol of energy." Explain what is wrong with this, using donor, acceptor and $E^{\circ\prime}$.

> [!check]- Answer & Why  
> The 220 kJ/mol belongs to the **transfer from NADH to O₂**, not to NADH alone. Free energy depends on the gap between the donor's and the acceptor's $E^{\circ\prime}$. With a different acceptor, the gap and the energy change. For example, NADH to pyruvate gives only about −25 kJ/mol under standard conditions.

> [!question] 2. Novel application: a different acceptor  
> Some bacteria use nitrate instead of oxygen. The nitrate/nitrite pair has $E^{\circ\prime} = +0.42$ V.
>
> - **(a)** For NADH and nitrate, name what is oxidized and reduced, give the electron direction and compute $\Delta G^{\circ\prime}$ for 2 electrons.
> - **(b)** Compare the result with using O₂.

> [!check]- Answer & Why  
> **(a)** NADH is oxidized to NAD⁺ and nitrate is reduced to nitrite. Electrons go from NADH to nitrate. $\Delta E^{\circ\prime} = 0.42 - (-0.32) = 0.74$ V, so $\Delta G^{\circ\prime} = -(2)(96.5)(0.74) \approx -143$ kJ/mol.
>
> **(b)** It releases about 77 kJ/mol less than O₂. Nitrate sits higher on the ladder than O₂, so the fall is shorter. It is still strongly favorable, with no O₂ involved.

> [!question] 3. Count carefully  
> NADH donates to cytochrome c (+0.25 V), which accepts one electron per molecule. How many cytochrome c molecules are needed per NADH? What are $\Delta E^{\circ\prime}$ and $\Delta G^{\circ\prime}$?

> [!check]- Answer & Why  
> **Two** cytochrome c molecules are needed, because NADH donates two electrons. $\Delta E^{\circ\prime} = 0.25 - (-0.32) = 0.57$ V. **Do not double the voltage.** Voltage is energy per unit charge and does not depend on how many molecules react. The electron count enters through $n = 2$: $\Delta G^{\circ\prime} = -(2)(96.5)(0.57) \approx -110$ kJ/mol.

> [!question] 4. Rank the carbons  
> Rank acetaldehyde ($\text{CH}_3\text{CHO}$), ethane ($\text{CH}_3\text{CH}_3$), acetate ($\text{CH}_3\text{COO}^-$) and ethanol ($\text{CH}_3\text{CH}_2\text{OH}$) from most reduced to most oxidized. Justify the order.

> [!check]- Answer & Why  
> **Ethane > ethanol > acetaldehyde > acetate** (most reduced first). The left-hand CH₃ stays at −3 in all four. The other carbon changes: −3, then −1, then +1, then +3. Each step trades bonding to H for bonding to O and removes 2 electrons.

> [!question] 5. Perturbation  
> A cell oxidizes fuel by loading NAD⁺, and unloads NADH onto O₂. O₂ is suddenly removed and no other acceptor is available. Predict what happens to NADH, NAD⁺ and fuel oxidation.

> [!check]- Answer & Why  
> NADH can no longer unload, so **NADH rises and NAD⁺ falls**. Fuel oxidation steps that need NAD⁺ slow and then stop.
>
> **Why:** the carrier is a limited pool cycling between two states. Blocking the unloading step traps it in the loaded state. The blockage therefore spreads backward, like a pile-up before a bottleneck.

### Retention Anchors

**Core primitives**

- Oxidation is electron loss. Reduction is electron gain. They always occur as a pair.
- The donor is the reducing agent. The acceptor is the oxidizing agent.
- For carbon, more C–H means more reduced and more C–O means more oxidized.
- A more positive $E^{\circ\prime}$ means a tighter hold on electrons.

**Causal edges**

- Difference in $E^{\circ\prime}$ → electrons move toward the more positive pair → $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$.
- Lost acceptor → loaded carrier accumulates → empty carrier runs out → upstream oxidation stops.

**Boundary conditions**

- $E^{\circ\prime}$ and $\Delta G^{\circ\prime}$ describe standard conditions. Concentration ratios change the real values and can reverse a direction.
- Neither value tells you how fast a reaction goes.
- Multiply by the electron count in $\Delta G^{\circ\prime}$, never in $E^{\circ\prime}$.
