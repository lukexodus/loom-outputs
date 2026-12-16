## Secondary Active Transport and the Proton-Motive Force

### Advance Organizer

In this chapter, free energy (the energy available to drive a change) gets passed from one "account" to another:

**ATP → ion gradient → something else moved or made**

The last unit covered the first arrow. This unit covers the second: **how a gradient, once built, pays for other uphill work.**

**Three refreshers**

- **Electrochemical gradient:** an ion's push across a membrane is its concentration term ($RT\ln$ of the ratio) plus its voltage term ($zF\Delta\psi$).
- **Na⁺/K⁺ pump:** it spends one ATP to send 3 Na⁺ out and 2 K⁺ in, keeping Na⁺ low inside the cell.
- **pH:** $\text{pH}=-\log_{10}[\text{H}^+]$, so one pH unit is a tenfold difference in H⁺.

**New words**

- A **cotransporter** is a carrier protein that moves two different things in one coupled cycle.
- In a **symport**, both move the same way.
- In an **antiport**, they move opposite ways.
- **Primary** active transport uses ATP (or another direct energy source). **Secondary** active transport uses a gradient that something else built.

**Sign convention used throughout:** $\Delta\psi=\psi_{in}-\psi_{out}$. A negative $\Delta G$ means the stated movement is favorable.

> [!question] Entry Prediction  
> A gut cell has 140 mM Na⁺ outside, 14 mM inside, and a membrane voltage of −60 mV (inside negative). The gut contents hold 0.1 mM glucose. A carrier moves **1 Na⁺ and 1 glucose inward together** and never touches ATP.
>
> What is the highest glucose concentration it could build inside?  
> (a) 0.1 mM (b) 1 mM (c) about 9 mM (d) no limit
>
> Then guess: if the carrier used **2 Na⁺** per glucose, would that limit double?

> [!check]- Answer & Why  
> **(c), about 9.4 mM**, roughly 94 times the outside level.
>
> - (a) treats the carrier as facilitated diffusion, but coupling lets glucose go uphill.
> - (b) counts the tenfold Na⁺ concentration ratio and forgets the voltage.
> - (d) ignores that the Na⁺ gradient offers only a finite amount of energy per ion.
>
> With 2 Na⁺, the limit does not double. It is **squared**: 94-fold becomes about 8,900-fold.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A, concrete: a revolving door with a rule

Picture a revolving door that turns only when it holds **both** a Na⁺ and a glucose, or **nothing at all**.

Na⁺ is crowded outside and attracted to the negative inside, so loaded trips happen mostly inward. Each inward trip drags a glucose along, even when glucose is already more concentrated inside.

The door picture has a limit: a real carrier does not spin. It switches shape so that its binding sites face one side, then the other. This is the **alternating access** cycle you met with uniporters.

#### Part A, representational: the state machine

```mermaid
flowchart LR
    A["1: Faces OUTSIDE, empty"] -->|"Na+ and glucose bind"| B["2: Faces OUTSIDE, both bound"]
    B -->|"loaded switch"| C["3: Faces INSIDE, both bound"]
    C -->|"Na+ and glucose leave"| D["4: Faces INSIDE, empty"]
    D -->|"empty switch"| A
    E["Only ONE cargo bound"] -.-x F["Shape switch not allowed"]
```

Every solid arrow can also run backward. The **net** direction comes from the energy ledger below.

| Carrier type | Cargo | When it can switch shape | Can it push something uphill? |
| --- | --- | --- | --- |
| Uniport | one solute | empty or loaded | No |
| Symport | two, same direction | empty, or both bound | Yes |
| Antiport | two, opposite directions | only when carrying one or the other | Yes |

**Tight coupling** means the rule in the third column is never broken.

> [!question] Check the rule  
> Suppose a damaged symporter can switch shape with only Na⁺ bound. What happens to the two gradients?

> [!check]- Answer & Why  
> Na⁺ now flows downhill **without** carrying glucose, so stored energy is lost as heat. This is called **slip**. The glucose ratio the cell can hold falls, because glucose that leaks out is no longer being matched by enough paid-for inward trips. The shape-switch rule is what does the coupling.

---

#### Worked Example 1: one Na⁺ per glucose

Use the Entry Prediction values at 37 °C, where $RT = 2.58$ kJ/mol and $F = 96.5$ kJ per volt per mole.

**Step 1. Find what one mole of Na⁺ pays by entering.** This is the energy source, so price it first.

$$
\Delta G_{Na}=RT\ln\frac{14}{140}+F(-0.060)=-5.94-5.79=-11.73\ \text{kJ/mol}
$$

**Step 2. Write what glucose costs.** Glucose has no charge, so voltage does nothing to it directly. Let $R=[\text{glc}]_{in}/[\text{glc}]_{out}$.

$$
\Delta G_{glc}=RT\ln R
$$

**Step 3. Add them.** The two movements happen as one event, so only their sum decides the direction.

$$
\Delta G_{total}=-11.73+RT\ln R
$$

**Step 4. Find the stall point.** Net transport stops when $\Delta G_{total}=0$. That gives the largest possible $R$.

$$
R_{max}=e^{11.73/2.58}\approx 94
$$

So 0.1 mM outside can become at most **9.4 mM** inside.

**Step 5. Read the structure of the answer.**

| Source of push | Energy (kJ/mol) | Factor it contributes to $R_{max}$ |
| --- | --- | --- |
| Na⁺ concentration ratio | 5.94 | 10 |
| Membrane voltage | 5.79 | 9.4 |
| Both together | **11.73** (energies add) | **94** (factors multiply) |

#### Worked Example 2: two Na⁺ per glucose

**Step 1.** Two ions enter per cycle, so the payment doubles: $2\times(-11.73)=-23.46$ kJ.

**Step 2.** Glucose still costs $RT\ln R$, because one glucose moves.

**Step 3.** At stall, $RT\ln R=23.46$.

**Step 4.** $R_{max}=e^{23.46/2.58}=94^2\approx 8{,}900$.

**Why squared:** $R$ sits inside a logarithm. Doubling the energy doubles $\ln R$, which squares $R$. The price is that each glucose now costs two Na⁺ that the pump must later remove.

---

#### Faded Example

> [!question] You complete the ledger  
> A neutral amino acid enters with **1 Na⁺**. Na⁺ is 150 mM outside and 10 mM inside, $\Delta\psi=-90$ mV, at 37 °C. The amino acid is 0.2 mM outside.
>
> 1. $\Delta G_{Na}=RT\ln(\_\_\_/\_\_\_)+F(\_\_\_)=\_\_\_$
> 2. Cost of the amino acid $=\_\_\_$
> 3. $R_{max}=\_\_\_$
> 4. Highest inside concentration $=\_\_\_$

> [!check]- Answer & Why
>
> 1. $2.58\ln(10/150)+96.5(-0.090)=-6.98-8.69=-15.67$ kJ/mol. The ratio is destination over origin (inside over outside) because Na⁺ is moving in.
> 2. $RT\ln R$. A neutral solute has no voltage term.
> 3. $R_{max}=e^{15.67/2.58}\approx 435$. Cross-check: the concentration factor 15 times the voltage factor 29 gives 435.
> 4. $0.2\ \text{mM}\times 435\approx 87$ mM.

#### Part A, abstract: the invariant rule

For any tightly coupled carrier:

$$
\Delta G_{cycle}=\sum_i n_i\,\Delta G_i
$$

Here $n_i$ is how many of cargo $i$ move per cycle. The cycle runs forward only if $\Delta G_{cycle}<0$.

For a neutral solute $S$ driven inward by $n$ Na⁺:

$$
\frac{[S]_{in}}{[S]_{out}}\le\left(\frac{[\text{Na}^+]_{out}}{[\text{Na}^+]_{in}}\right)^{n}e^{-nF\Delta\psi/RT}
$$

If the solute is charged or moves outward, do not reuse this formula. Write the ledger again, one line per cargo.

---

#### Part B, concrete: protons as the shared currency

A **mitochondrion** has an inner membrane enclosing a space called the **matrix**. Pumps in that membrane push H⁺ out of the matrix. What powers those pumps comes in a later chapter.

This leaves two separate reasons for H⁺ to return:

1. **Voltage:** the matrix is negative, which attracts H⁺.
2. **Concentration:** the matrix has less H⁺ (higher pH).

The **proton-motive force**, $\Delta p$, is the sum of both pushes, expressed in volts.

#### Part B, representational to abstract

Start with the free energy for one mole of H⁺ moving in:

$$
\Delta G_{H}=F\Delta\psi+RT\ln\frac{[\text{H}^+]_{in}}{[\text{H}^+]_{out}}
$$

Convert the natural log to pH, with $\Delta \text{pH}=\text{pH}_{in}-\text{pH}_{out}$, then divide by $F$:

$$
\Delta p=\frac{\Delta G_H}{F}=\Delta\psi-\frac{2.303\,RT}{F}\,\Delta \text{pH}
$$

At 25 °C, $2.303RT/F\approx 59$ mV per pH unit:

$$
\boxed{\Delta p\approx \Delta\psi-59\,\text{mV}\times\Delta \text{pH}}
$$

With this convention, a **negative** $\Delta p$ drives H⁺ **inward**. Some books flip the sign and report a positive size, so check which is being used.

#### Worked Example 3: a mitochondrion

Illustrative values: $\Delta\psi=-150$ mV, matrix pH 7.75, outside pH 7.00, 25 °C.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. pH difference | $7.75-7.00=+0.75$ | inside minus outside |
| 2. pH term | $-59\times0.75=-44$ mV | fewer H⁺ inside favors entry |
| 3. Add voltage | $-150+(-44)=-194$ mV | both push inward |
| 4. Energy per mole H⁺ | $96.5\times(-0.194)=-18.8$ kJ | converts volts to the ATP currency |

**What it can buy.** **ATP synthase** is a membrane enzyme that makes ATP as H⁺ flows through it. If making ATP costs about 50 kJ/mol in the cell, at least $50/18.8\approx 2.7$ H⁺ must pass per ATP on average. Real synthases use about 2.7 to 5, depending on the species.

The same currency also turns many bacterial **flagella** (rotating tails used for swimming) and drives many transporters.

> [!question] Faded Example: a bacterium  
> $\Delta\psi=-120$ mV, pH 7.5 inside and 6.0 outside, 25 °C.
>
> 1. $\Delta \text{pH}=\_\_\_$
> 2. $\Delta p=\_\_\_$
> 3. $\Delta G$ per mole H⁺ entering $=\_\_\_$
> 4. A carrier imports **1 H⁺ with 1 lactose** (a neutral sugar). What is the maximum lactose ratio, inside to outside?

> [!check]- Answer & Why
>
> 1. $7.5-6.0=+1.5$.
> 2. $-120-59(1.5)\approx -209$ mV. The pH part supplies over 40% of the total.
> 3. $96.5\times(-0.209)\approx -20.1$ kJ/mol.
> 4. Every 59 mV of $\Delta p$ supports one factor of ten at 25 °C, so $R_{max}=10^{209/59}\approx 3{,}400$. This is a ceiling, and a real cell may build much less.

---

### First-Principles Mechanism & Misconceptions

#### Why an uphill movement can happen

Glucose never receives a separate "packet" of energy. The carrier's shape-switch rule ties its movement to Na⁺ movement, so the two have **one combined $\Delta G$**. This is the same logic as coupled reactions, where the shared intermediate is now the loaded carrier.

```mermaid
flowchart LR
    ATP["ATP hydrolysis"] -->|"powers"| P["Na+/K+ pump"]
    P -->|"builds and maintains"| G["Na+ gradient and voltage"]
    G -->|"spent by"| S["Na+ and glucose symporter"]
    S -->|"builds"| Q["Glucose gradient"]
    G -->|"also drained by"| L["Ion leaks and other carriers"]
```

#### Misconception 1: "Secondary active transport uses no energy"

> [!question] Predict  
> **Ouabain** blocks the Na⁺/K⁺ pump. You add it to gut cells. The glucose symporter itself is untouched and binds no ATP. What happens to glucose uptake: nothing, an instant stop, or something else?

> [!check]- Answer & Why  
> **Something else: uptake declines gradually.** At first, the stored Na⁺ gradient and voltage are still there, so uptake continues. Na⁺ then accumulates inside and the voltage decays. Both terms shrink, so $R_{max}$ falls. If the cell's glucose ratio ends up above the new $R_{max}$, the symporter runs **backward** and exports glucose.

**Refute:** "no ATP on this protein" does not mean "no energy."

**Repair:** secondary transport spends **stored** energy. The ATP bill was paid earlier, at the pump.

#### Misconception 2: "Δp is really just the pH difference" (or just the voltage)

> [!question] Predict  
> Take the mitochondrion above. A drug erases $\Delta\text{pH}$, and $\Delta\psi$ stays at −150 mV. An ATP synthase needs 3 H⁺ per ATP, and ATP costs 50 kJ/mol. Can it still make ATP at that moment?

> [!check]- Answer & Why  
> **No, though most of the force remains.**
>
> - Before: $3\times 18.8=56$ kJ, which is more than 50, so synthesis runs.
> - After: $3\times 14.5=43$ kJ, which is less than 50, so synthesis stalls and the enzyme tends to run in reverse, splitting ATP.
>
> Losing the "smaller" term can still change the direction. In a living mitochondrion, the pumps may then raise $\Delta\psi$ to compensate, but that is a later adjustment.

**Refute:** neither term alone is $\Delta p$.

**Repair:** always compute both, keep their signs, then add.

#### Boundary conditions: when the model breaks

| Assumption | If it fails |
| --- | --- |
| Tight coupling | Slip or leak means the real ratio is below the ceiling |
| Driving gradient is held constant | Without pump activity, the ceiling drops over time |
| Solute only enters by this carrier | Another exit route lowers the steady level |
| We ask only about direction and limit | $\Delta G$ says nothing about speed, which depends on carrier number and saturation |

In a gut cell, glucose also leaves through a uniporter on the opposite face, toward the blood. So the cell normally sits well below the symporter's ceiling.

---

### Contrasting Cases

#### Examples and non-examples

| Transporter | What moves | Energy source | Classification |
| --- | --- | --- | --- |
| SGLT2 (kidney) | 1 Na⁺ and 1 glucose in | Na⁺ gradient and voltage | Secondary, symport |
| SGLT1 (gut, late kidney tubule) | 2 Na⁺ and 1 glucose in | Same, counted twice | Secondary, symport |
| Na⁺/H⁺ exchanger | 1 Na⁺ in, 1 H⁺ out | Na⁺ concentration gradient | Secondary, antiport |
| *Non-example:* glucose uniporter | glucose only | its own gradient | Facilitated diffusion |
| *Non-example:* Na⁺ channel | Na⁺ through a pore | its own gradient | Passive flux, no coupling |
| *Non-example:* Na⁺/K⁺ pump | 3 Na⁺ out, 2 K⁺ in | ATP directly | Primary active transport |

**Why the kidney uses two versions.** The kidney recovers glucose from fluid flowing along a tube. Early on, glucose is plentiful and the cheaper 1 Na⁺ carrier (SGLT2) is enough. Further along, little glucose remains, and the stronger 2 Na⁺ carrier (SGLT1) collects what is left.

#### Contrast: when voltage drops out

For the Na⁺/H⁺ exchanger, one positive charge enters and one leaves. It is **electroneutral** (no net charge moves), so the voltage terms cancel:

$$
\Delta G=RT\ln\frac{[\text{Na}^+]_{in}}{[\text{Na}^+]_{out}}+RT\ln\frac{[\text{H}^+]_{out}}{[\text{H}^+]_{in}}
$$

A tenfold Na⁺ gradient can therefore hold at most a tenfold H⁺ ratio. The inside can be up to **1 pH unit** higher than the outside, whatever the voltage.

#### Contrast: similar Δp, different make-up

A **chloroplast** has internal sacs called thylakoids. H⁺ is pumped into their interior (the lumen) and returns to the surrounding fluid (the stroma) through ATP synthase.

| Membrane (illustrative values) | Voltage term | pH term | Total size |
| --- | --- | --- | --- |
| Mitochondrial inner membrane | 150 mV | 44 mV | 194 mV |
| Thylakoid membrane | about 0 mV | 177 mV ($\Delta\text{pH}=3$) | 177 mV |

The thylakoid row is a simplified textbook case. The actual split between voltage and pH in living leaves is still being studied.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain, using carrier states, how a symporter can move a sugar uphill without binding ATP.

> [!check]- Answer & Why  
> The carrier alternates between facing outside and facing inside. It can switch only when empty or when **both** cargoes are bound. So net sugar movement is locked to net ion movement. The ion's large negative $\Delta G$ outweighs the sugar's positive $\Delta G$. The ion gradient, built earlier by a pump, is the energy source.

> [!question] 2. Discrimination  
> Classify each:
>
> - (i) A protein swaps one Cl⁻ outward for one HCO₃⁻ inward, using no ATP.
> - (ii) A protein splits ATP to push H⁺ out.
> - (iii) A protein lets urea move either way, only down its gradient, and saturates.

> [!check]- Answer & Why
>
> - (i) **Antiport.** Two solutes move in coupled, opposite directions. The one moving downhill can drive the other. If both are moving downhill, it is simply exchange.
> - (ii) **Primary active transport.** ATP is used directly.
> - (iii) **Uniport.** Saturation shows it is a carrier, but with one solute and no coupling it cannot go uphill.

> [!question] 3. Novel transfer: clearing calcium  
> A Na⁺/Ca²⁺ exchanger brings **3 Na⁺ in** and sends **1 Ca²⁺ out**. Use $\Delta G_{Na,in}=-11.73$ kJ/mol, $\Delta\psi=-60$ mV, 37 °C, and 1.2 mM Ca²⁺ outside.
>
> (a) What is the lowest Ca²⁺ level it can reach inside?  
> (b) What happens to that limit if the voltage falls to 0, with Na⁺ concentrations unchanged?

> [!check]- Answer & Why  
> **(a)**
>
> - Na⁺ pays $3\times(-11.73)=-35.19$ kJ.
> - Moving Ca²⁺ out costs voltage energy $2\times 5.79=11.58$ kJ, plus $RT\ln R$, where $R=[\text{Ca}]_{out}/[\text{Ca}]_{in}$.
> - At stall, $RT\ln R=23.61$, so $R\approx 9{,}400$.
> - Inside Ca²⁺ $=1.2\ \text{mM}/9{,}400\approx 130$ **nM**.
>
> **(b)** Each Na⁺ now pays only 5.94 kJ, for 17.8 kJ in total, and Ca²⁺ has no voltage cost. So $R=10^3$ and the lowest level rises to about **1.2 µM**. The voltage helps because one net positive charge enters per cycle (3 in, 2 out).

> [!question] 4. Novel transfer: opposing terms  
> A bacterium lives at pH 10.0 and keeps its inside at pH 8.3, with $\Delta\psi=-180$ mV. Find $\Delta p$ at 25 °C. Can 3 H⁺ pay for one ATP at 50 kJ/mol?

> [!check]- Answer & Why  
> $\Delta\text{pH}=8.3-10.0=-1.7$, so $\Delta p=-180-59(-1.7)\approx -80$ mV.
>
> The pH term now **opposes** entry, because H⁺ is more concentrated inside. Three H⁺ give only $3\times96.5\times0.080\approx23$ kJ, far short of 50.
>
> Such bacteria do make ATP, so this simple ledger, using whole-compartment values, is missing something. How they manage it is a long-discussed question. Proposals include more H⁺ per ATP and local proton routes along the membrane.

> [!question] 5. Spiral link and perturbation  
> Like a uniporter, a Na⁺/glucose symporter saturates, with a $J_{max}$ and a $K_t$. **Phlorizin** competes with glucose for its binding site. Compare phlorizin with ouabain: which changes $K_t$, $J_{max}$, or the maximum accumulation ratio?

> [!check]- Answer & Why
>
> - **Phlorizin** raises the apparent $K_t$ and leaves $J_{max}$ unchanged, since enough glucose can outcompete it. It does not change either gradient, so the symporter's thermodynamic ceiling is unchanged. It slows uptake. A cell with another glucose exit could still settle at a lower level.
> - **Ouabain** does not compete at the glucose site. It lets the Na⁺ gradient and voltage run down, which **lowers the ceiling** over time. Uptake rate also falls as the driving conditions weaken.
>
> The principle: a competitor at the carrier changes speed, while losing the energy source changes how far transport can go.

---

### Retention Anchors

**Lean primitives**

- Cotransport means two cargoes, one shape-switch rule, and one combined $\Delta G$.
- Stall condition: $\sum n_i\Delta G_i=0$.
- Energies add, so concentration ratios multiply.
- $n$ driving ions raise the one-ion ceiling to the $n$th power.
- $\Delta p\approx\Delta\psi-59\,\text{mV}\times\Delta\text{pH}$ at 25 °C.

**Causal edges**

- ATP → pump → Na⁺ gradient → solute gradient.
- Pump blocked → gradient decays → ceiling falls → transport may reverse.
- Slip or leak → energy lost → less accumulation.
- Net charge moved → voltage matters. No net charge → voltage cancels.
- H⁺ gradient and voltage → $\Delta p$ → ATP synthase, flagella, transporters.

**Refuted misconceptions**

- ✗ "Secondary transport is free." ✓ It spends a stored gradient.
- ✗ "$\Delta p$ is just pH (or just voltage)." ✓ It is the signed sum of both.
- ✗ "Twice the ions gives twice the ratio." ✓ It gives the ratio squared.
