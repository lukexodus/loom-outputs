## Chapter 0 Synthesis: Pre-training: The Quantitative and Physical-Chemical Toolkit

This chapter keeps asking two separate questions: **which way can a change go?** and **how fast does it go?** When you meet a new problem, decide which one you are being asked before you calculate.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  LOG["Log scales: ratios become differences"]

  STR["Molecular structure: functional groups"] --> PKA["pH compared with pKa"]
  PKA --> CHG["Protonation and charge z"]
  CHG --> ELEC["Electrical term for ions crossing a membrane"]
  VOLT["Membrane voltage"] --> ELEC

  HS["Enthalpy and entropy"] --> STD["Standard free energy change"]
  REDOX["Gap in reduction potentials"] -->|"minus nF times gap"| STD
  STD <-->|"minus RT ln K"| K["Equilibrium constant K"]
  STD --> DG["Actual free energy change"]
  Q["Current concentrations: Q"] --> DG
  ELEC --> DG
  DG --> DIR["DIRECTION of net change"]

  TEMP["Temperature"] --> FRAC["Fraction of molecules able to cross the barrier"]
  BAR["Activation barrier, lowered by a catalyst"] --> FRAC
  FRAC --> RATE["SPEED of a step"]
  ENC["Concentration sets encounters"] --> RATE
  RATE --> SAT["With limited helpers: speed saturates"]

  DIR --> FLUX["Flux through a chain"]
  SAT --> FLUX
  FLUX --> SS["Steady state: inflow equals outflow"]
  SS -->|"removing product holds Q below K"| Q

  LOG -.-> PKA
  LOG -.-> DG
  LOG -.-> FRAC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **$\Delta G$ vs $E_a$** | Asking which direction is favorable | Asking how fast a step goes | "Very negative $\Delta G$, so it is fast" |
| **$\Delta G^{\circ\prime}$ vs $\Delta G$** | Comparing reactions at a shared reference | Predicting direction at actual concentrations | Calling a reaction impossible in cells because $\Delta G^{\circ\prime} > 0$ |
| **$K$ vs $Q$** | Describing where the reaction would stop | Describing where the mixture is now | Putting current concentrations into the formula for $K$ |
| **Equilibrium vs steady state** | No net flux, $Q = K$ | Constant level with net flux through it | "The concentration is constant, so it is at equilibrium" |
| **Equilibrium $K$ vs half-saturation $K$** | Finding the final product-to-reactant ratio | Finding the input that gives half of $y_{max}$ | Treating the two as the same number because they share a letter |
| **Flux vs concentration** | Counting amount passing per time | Counting amount present per volume | "A big pool means a fast pathway" |
| **pH vs pKa** | Describing the surroundings | Describing how tightly a particular group holds H⁺ | Assigning charge from pH alone |
| **Acid–base vs redox** | H⁺ moves between donor and acceptor | Electrons move (in carbon compounds, often seen as changing C–H or C–O bonds) | Calling every loss of H⁺ an oxidation |
| **Concentration term vs electrical term** | Any particle differs in concentration | A charged particle crosses a voltage difference | Ignoring voltage for ions, or applying it to neutral molecules |
| **$\Delta E^{\circ\prime}$ vs $\Delta G^{\circ\prime}$** | Ranking which pair holds electrons more tightly | Finding the energy change for $n$ transferred electrons | Multiplying $E^{\circ\prime}$ by $n$ |

### Interleaved Practice Set

Useful values: $2.303RT$ is about 5.7 kJ/mol at 25 °C and 5.9 kJ/mol at 37 °C. $F \approx 96.5$ kJ·V⁻¹·mol⁻¹. All scenario numbers are simplified for practice.

> [!question] 1. A little more supply  
> A one-way enzyme stage has $V_{max} = 10$ µM/s and half-saturation constant $K = 0.5$ mM. Its substrate pool is fed at a constant rate $J$.
>
> a) Find the steady-state pool level for $J = 5$ µM/s and for $J = 9$ µM/s.  
> b) How far apart are those two levels on a $\log_{10}$ axis?  
> c) What happens at $J = 12$ µM/s? Would speeding up the *next* stage help?

> [!check]- Answer & Why  
> **a)** Use $L = JK/(V_{max} - J)$.
>
> - $J = 5$: $L = (5 \times 0.5)/5 = 0.5$ mM.
> - $J = 9$: $L = (9 \times 0.5)/1 = 4.5$ mM.
>
> **b)** The fold-change is 9, and $\log_{10} 9 = 2\log_{10} 3 \approx 1.0$. That is almost one full gridline gap.
>
> **c)** Supply exceeds the ceiling, so there is no steady state. The pool keeps rising, by at least 2 µM each second. Speeding up the next stage does not raise this stage's $V_{max}$, so it does not help.
>
> **Why it matters:** supply rose only 1.8-fold, but the pool rose 9-fold. Near saturation, there is little spare capacity, so levels become very sensitive to supply.

> [!question] 2. Two pushes on one ion  
> Lactic acid is $\text{CH}_3\text{–CH(OH)–COOH}$, with a carboxyl pKa of about 3.9.
>
> a) At pH 6.9, what is the ratio of lactate to lactic acid, and what is the main form's charge?  
> b) Lactate is 10 mM outside a cell and 1 mM inside. The inside is at −60 mV relative to outside. Imagine a channel that passes only lactate ions. Which way is the net movement at 37 °C?

> [!check]- Answer & Why  
> **a)** $\text{pH} - \text{pKa} = 3$, so lactate : lactic acid is about 1000 : 1. The main form has charge −1 (the carboxylate). The hydroxyl stays neutral.
>
> **b)** Add the two terms for moving lactate **inward**:
>
> - Concentration: $5.9 \times \log_{10}(1/10) = -5.9$ kJ/mol.
> - Electrical: $zF\Delta\psi = (-1)(96.5)(-0.060) = +5.8$ kJ/mol.
> - Total: about $-0.1$ kJ/mol, which is essentially **zero**.
>
> There is almost no net movement. The concentration difference pushes lactate in, while the negative interior pushes the anion out. Looking at concentrations alone would give the wrong prediction.

> [!question] 3. Which way does the carrier push?  
> In a cell at 37 °C, pyruvate ($\text{CH}_3\text{–CO–COO}^-$) and lactate ($\text{CH}_3\text{–CH(OH)–COO}^-$) interconvert using NADH and NAD⁺.
>
> $E^{\circ\prime}$: pyruvate/lactate = −0.19 V; NAD⁺/NADH = −0.32 V.
>
> a) Which way do electrons move under standard conditions, and what is $\Delta G^{\circ\prime}$?  
> b) Now [lactate]/[pyruvate] = 10 and [NAD⁺]/[NADH] = 500. Find $\Delta G$ for pyruvate → lactate.  
> c) What happens if [lactate]/[pyruvate] rises to 100?

> [!check]- Answer & Why  
> **a)** Electrons move toward the more positive pair, from NADH to pyruvate. The ketone carbon gains a C–H bond and becomes a hydroxyl-bearing carbon, so pyruvate is **reduced**.
>
> $\Delta E^{\circ\prime} = -0.19 - (-0.32) = +0.13$ V, and $\Delta G^{\circ\prime} = -2(96.5)(0.13) \approx -25$ kJ/mol.
>
> **b)** $Q = 10 \times 500 = 5000$, and $\log_{10} 5000 \approx 3.7$.  
> $\Delta G \approx -25.1 + 5.9(3.7) \approx -3.3$ kJ/mol. It still runs toward lactate, but it is much closer to equilibrium.
>
> **c)** A tenfold rise in $Q$ adds 5.9, giving $\Delta G \approx +2.6$ kJ/mol. **The direction reverses**, so lactate is converted to pyruvate.
>
> **Why it matters:** a large negative $\Delta G^{\circ\prime}$ can be mostly offset by concentration ratios. The table value alone does not give the direction in a cell.

> [!question] 4. An enzyme joins the flask  
> For A ⇌ B, $\Delta H^\circ = +30$ kJ/mol and $\Delta S^\circ = +0.120$ kJ·mol⁻¹·K⁻¹.
>
> a) Find $\Delta G^\circ$ and $K$ at 25 °C (298 K).  
> b) An enzyme lowers the barrier by 28.5 kJ/mol. By what factor does the forward reaction speed up? What happens to $K$?  
> c) With the enzyme present, a flask starts with [B]/[A] = 1000. Which way does it go?

> [!check]- Answer & Why  
> **a)** $\Delta G^\circ = 30 - 298(0.120) \approx -5.8$ kJ/mol. This is about one factor of ten, so $K \approx 10$. The reaction absorbs heat but is favorable at standard conditions because the entropy term is larger.
>
> **b)** $28.5 / 5.7 = 5$ factors of ten, so about $10^5$ times faster. **$K$ stays about 10**, because the reverse reaction speeds up by the same factor.
>
> **c)** $Q = 1000$ is greater than $K$, so B converts to A until [B]/[A] is about 10. In numbers: $\Delta G \approx -5.8 + 5.7(3) = +11.3$ kJ/mol for A → B.
>
> **Why it matters:** the enzyme changes how soon the flask gets there. It does not change where "there" is.

### Novel Transfer Challenge

> [!question] The drug that gets stuck  
> A drug has one amine group. Its protonated form, BH⁺, has a pKa of 8.4. The neutral form B crosses membranes freely, but BH⁺ cannot cross.
>
> The fluid of the cell (cytosol) is at pH 7.4. A small compartment inside the cell, the lysosome, is kept at pH 5.4.
>
> a) Once B has equilibrated across the lysosome membrane, how does **total** drug (B + BH⁺) inside compare with total drug outside?  
> b) No pump moves the drug. So what pays for the accumulation?  
> c) Does the voltage across the lysosome membrane add an electrical term for the form that crosses?  
> d) So much drug enters that the lysosome's pH rises to 6.4. Predict the new accumulation.

> [!check]- Answer & Why  
> **a)** Because B crosses freely, [B] is the same on both sides. Call it $b$.
>
| Place | BH⁺ : B | Total drug |
| --- | --- | --- |
| Cytosol, pH 7.4 | $10^{1} = 10$ | $11b$ |
| Lysosome, pH 5.4 | $10^{3} = 1000$ | $1001b$ |
>
> The ratio is $1001/11 \approx 91$, so the drug is about **90-fold more concentrated** in the lysosome.
>
> **b)** The pH difference does. In the acidic compartment, B picks up H⁺ and becomes BH⁺, which is trapped. That uses up H⁺. To hold the pH at 5.4, the cell must keep pumping H⁺ in, and this costs energy.
>
> **c)** No. B has $z = 0$, so $zF\Delta\psi = 0$. BH⁺ is charged, but it has no path across, so it does not equilibrate with the voltage.
>
> **d)** At pH 6.4, BH⁺ : B = 100, so the total is $101b$. The ratio becomes $101/11 \approx 9$. One pH unit of lost acidity cuts accumulation about tenfold.
>
> **What you combined:** structure (spotting a group that accepts H⁺), pH and pKa (the two forms), charge (who can cross), equilibrium (equal [B]), and open systems (energy input is needed to maintain the difference).
