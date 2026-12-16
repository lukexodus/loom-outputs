## Glycolysis II: The Payoff Phase and Substrate-Level Phosphorylation

### Advance Organizer

**Where you are.** Glycolysis is a ten-step chain that turns one glucose (6 carbons) into two pyruvate (3 carbons each). You have finished steps 1–5. This unit covers steps 6–10.

**What you bring:**

- **Investment phase:** the cell spent 2 ATP and split the sugar into two copies of **glyceraldehyde-3-phosphate (G3P)**, a three-carbon sugar carrying one phosphate.
- **ATP:** the cell holds ATP far from equilibrium, so splitting it releases much free energy and *making* it costs much free energy.

**The problem this unit solves.** The cell is 2 ATP in debt. How can a three-carbon sugar repay that debt and leave a profit, using only enzymes dissolved in the cytosol?

**Words to know first:**

| Term | Plain meaning |
| --- | --- |
| Phosphoryl group | The $-PO_3^{2-}$ piece that moves from one molecule to another |
| $P_i$ | Inorganic phosphate, free in water and not attached to any carbon |
| Hydride ($H^-$) | One proton plus two electrons, moving together |
| Acyl group | A carbon double-bonded to O, with its attached chain ($R-C{=}O$) |
| Acyl phosphate | An acyl group joined to a phosphate |
| Thioester | An acyl group joined to a sulfur atom |

> [!question] Entry Prediction  
> A sealed tube contains the glycolytic enzymes, G3P, NAD⁺, ADP and $P_i$. It contains **no oxygen**.
>
> 1. Can G3P be oxidized?
> 2. The investment phase used 2 ATP, and the payoff phase will make 4 ATP per glucose. ATP needs phosphate. Where could the two *extra* phosphates come from?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Yes.** Oxidation means losing electrons. It does not require O₂. Here NAD⁺ accepts the electrons.
> 2. **From $P_i$.** One free phosphate is attached to each G3P during its oxidation. The sugar is then carrying two phosphates, and both can later be handed to ADP.
>
> If you answered "from other ATP," notice that this would only move phosphate around and could not produce a net gain.

---

### Concrete-to-Abstract Model

#### Case: follow one G3P molecule

```
C1   H–C=O              aldehyde (this carbon will be oxidized)
C2   H–C–OH
C3   H₂C–O–PO₃²⁻        phosphate from the investment phase
```

**Step 6** is run by **glyceraldehyde-3-phosphate dehydrogenase (GAPDH)**. A *dehydrogenase* removes hydrogen along with electrons. The overall change is:

$$
\text{G3P} + \text{NAD}^+ + P_i \rightleftharpoons \text{1,3-bisphosphoglycerate} + \text{NADH} + H^+
$$

The product, **1,3-BPG**, has two phosphates ("bis"), one on C1 and one on C3.

#### Why two jobs must happen on one enzyme

Split step 6 into two imaginary reactions. $\Delta G^{\circ\prime}$ values here are rounded textbook figures.

| Imaginary half | $\Delta G^{\circ\prime}$ (kJ/mol) |
| --- | --- |
| Aldehyde is oxidized to an acid; NAD⁺ becomes NADH | about −43 (strongly downhill) |
| Acid joins $P_i$ to form an acyl phosphate | about +49 (strongly uphill) |
| **Sum** | **about +6** |

If these ran as **separate events**, the first would release its free energy as heat. Heat spread through water at one temperature cannot then push the second reaction. The second would have an equilibrium constant of only about $10^{-9}$, so almost no acyl phosphate would form.

GAPDH avoids this by never letting the free acid form. A sulfur atom on a cysteine side chain in the active site holds the carbon throughout.

```mermaid
flowchart TD
    A["State A: free enzyme<br/>Cys–SH, NAD+ bound"] -->|"G3P binds; sulfur bonds to C1"| B["State B: sugar tethered<br/>to the sulfur"]
    B -->|"OXIDATION: hydride moves to NAD+"| C["State C: thioester<br/>enzyme–S–C=O, NADH bound"]
    C -->|"NADH leaves; fresh NAD+ binds"| D["State D: thioester waiting<br/>NAD+ bound"]
    D -->|"Pi attacks the carbonyl carbon"| E["1,3-BPG released"]
    E -->|"enzyme restored"| A
```

**The causal key is the shared intermediate.** The thioester keeps much of the oxidation's free energy in a chemical bond arrangement instead of losing it as heat. $P_i$ then breaks the thioester, and the result is an acyl phosphate. This is the same rule you used for coupling: two processes connect only through a shared intermediate.

The net $\Delta G^{\circ\prime}$ of +6.3 is slightly uphill, yet the step still runs forward in cells. Recall $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$. The next enzyme keeps removing 1,3-BPG, which keeps $Q$ small. As an illustration, at $Q = 0.01$ and 37 °C, $\Delta G \approx -6$ kJ/mol.

#### Cashing in: the first ATP

**Step 7** uses **phosphoglycerate kinase** (a *kinase* moves phosphate to or from ATP):

$$
\text{1,3-BPG} + \text{ADP} \rightleftharpoons \text{3-phosphoglycerate} + \text{ATP}
$$

This is **substrate-level phosphorylation**: an enzyme passes a phosphoryl group *directly* from a donor molecule to ADP. No membrane or ion gradient is involved.

To see whether a donor can do this, compare **phosphoryl-transfer potential**, which is how much free energy is released when water removes the phosphate.

| Compound | $\Delta G^{\circ\prime}$ of hydrolysis (kJ/mol) |
| --- | --- |
| Phosphoenolpyruvate (PEP) | about −62 |
| 1,3-BPG (the C1 phosphate) | about −49 |
| ATP → ADP + $P_i$ | about −31 |

A donor higher on this list (more negative) can pass phosphate to ADP under standard conditions. For step 7:

$$
-49 - (-31) \approx -18 \text{ kJ/mol}
$$

Steps 6 and 7 together give about $+6 - 18 = -12$ kJ/mol. The shared intermediate 1,3-BPG lets the downhill step pull the uphill one. (These are standard-state comparisons. Actual cell values depend on concentrations, and step 7 runs close to equilibrium.)

#### Building a second donor, then cashing in again

The product, 3-phosphoglycerate (3-PG), is a weak phosphate donor. Two steps reshape it.

- **Step 8, phosphoglycerate mutase** (a *mutase* moves a group within a molecule): the phosphate moves from C3 to C2, giving 2-PG.
- **Step 9, enolase:** water is removed, giving PEP. An **enol** is a carbon–carbon double bond with an oxygen on one of those carbons. Here the phosphate holds that oxygen in place.

**Step 10, pyruvate kinase:**

$$
\text{PEP} + \text{ADP} \rightarrow \text{pyruvate} + \text{ATP}
$$

Why is PEP such a strong donor? Once the phosphate leaves, the enol is free to rearrange into the far more stable **keto** form, with a C=O double bond. That rearrangement supplies a large part of the free energy. Step 10 has $\Delta G^{\circ\prime} \approx -31$ kJ/mol even *after* paying for ATP, so it is strongly downhill and effectively one-way.

#### The whole machine

```mermaid
flowchart TD
    G["1 glucose (6 C)"] -->|"Steps 1 to 5: spend 2 ATP"| T["2 G3P<br/>1 phosphate each"]
    T -->|"Step 6: add 2 Pi; make 2 NADH"| B["2 1,3-BPG<br/>2 phosphates each"]
    B -->|"Step 7: make 2 ATP"| C["2 3-PG<br/>phosphate on C3"]
    C -->|"Step 8: move phosphate"| D["2 2-PG<br/>phosphate on C2"]
    D -->|"Step 9: remove 2 water"| E["2 PEP<br/>strong donor"]
    E -->|"Step 10: make 2 ATP"| F["2 pyruvate<br/>0 phosphates"]
```

**Invariant to carry away:** substrate-level phosphorylation requires a strong enough donor. Glycolysis builds one in two ways: by **oxidation plus phosphate capture** (1,3-BPG) and by **internal rearrangement** (PEP).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the ledger for one glucose

**1. Count the three-carbon units.** Aldolase and triose phosphate isomerase yield 2 G3P. Everything from step 6 onward therefore happens **twice**.

**2. Run the ledger as a state update.**

| After | ATP (running net) | NADH | Pyruvate |
| --- | --- | --- | --- |
| Steps 1–5 | −2 | 0 | 0 |
| Step 6 (×2) | −2 | 2 | 0 |
| Step 7 (×2) | 0 (debt repaid) | 2 | 0 |
| Steps 8–9 (×2) | 0 | 2 | 0 |
| Step 10 (×2) | **+2** | **2** | **2** |

**3. Audit carbon.** 6 carbons enter and $2 \times 3 = 6$ leave. No CO₂ is released.

**4. Audit phosphate.** 2 phosphates came from the invested ATP and 2 came from $P_i$. All $2 + 2 = 4$ are handed to ADP. **The net gain of 2 ATP matches the 2 $P_i$ captured at step 6.**

**5. Audit electrons.** Add the oxidation states of the three carbons:

| Molecule | C1 | C2 | C3 | Total |
| --- | --- | --- | --- | --- |
| G3P | +1 | 0 | −1 | 0 |
| Pyruvate | +3 | +2 | −3 | +2 |

A rise of 2 means 2 electrons lost per G3P, which equals one NADH. Step 6 accounts for all of it. Steps 8–10 redistribute electrons *within* the molecule without any net loss.

**Net equation:**

$$
\text{Glucose} + 2\,\text{ADP} + 2\,P_i + 2\,\text{NAD}^+ \rightarrow 2\,\text{pyruvate} + 2\,\text{ATP} + 2\,\text{NADH} + 2\,H^+ + 2\,H_2O
$$

> [!question] Faded step 1: a different starting point  
> A cell extract is given **5 molecules of fructose-1,6-bisphosphate**, the sugar that exists *after* both ATP investments. All of it runs to pyruvate.
>
> Given: each molecule splits into two trioses, so there are 10 G3P.
>
> Find: $P_i$ consumed, NADH made, ATP made, **net** ATP, and pyruvate formed.

> [!check]- Answer & Why
>
> - $P_i$ consumed: **10** (one per G3P at step 6)
> - NADH: **10** (one oxidation per G3P)
> - ATP made: **20** (one at step 7 and one at step 10 per triose)
> - Net ATP: **20**, because this extract spent no ATP
> - Pyruvate: **10**
>
> Per starting molecule the net is 4, not 2. The "net 2" figure belongs to a starting point of free glucose, where the cell pays for both phosphates.

> [!question] Faded step 2: the electron push  
> For G3P oxidation by NAD⁺, $\Delta G^{\circ\prime} \approx -43$ kJ/mol, two electrons move, and NAD⁺/NADH has $E^{\circ\prime} = -0.32$ V.
>
> Use $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$ to estimate $E^{\circ\prime}$ for the acid/aldehyde pair that donates the electrons.

> [!check]- Answer & Why
>
> $$
> \Delta E^{\circ\prime} = \frac{43}{2 \times 96.5} \approx 0.22 \text{ V}
> $$
>
> $\Delta E^{\circ\prime}$ is acceptor minus donor, so the donor is $-0.32 - 0.22 \approx$ **−0.54 V**.
>
> The donor pair sits well below NAD⁺, so electrons flow from the aldehyde to NAD⁺. That voltage gap is the source of the free energy GAPDH captures.

#### Misconception repair

**"Glycolysis needs oxygen."** It does not. Read the net equation: O₂ appears nowhere. The electron acceptor is NAD⁺. Mature red blood cells show this well. They carry O₂ in bulk, have no mitochondria (the organelles where cells consume O₂), and rely on glycolysis for ATP. Oxygen can affect what happens to NADH afterward, which belongs to the next unit, but none of the ten steps uses it.

**"Glycolysis yields 4 ATP per glucose."** Four is the **gross** output. Two were spent first, so the **net** is $4 - 2 = 2$. When a question says "yield," check which starting molecule it uses and whether investment has been subtracted.

#### Where the ledger breaks

The "2 ATP, 2 NADH, 2 pyruvate" result assumes every carbon completes the pathway. Real cells divert intermediates:

- **3-PG** can leave to make the amino acid serine. That carbon never becomes pyruvate, so its step 10 ATP is never made.
- **Dihydroxyacetone phosphate** (the other product of the aldolase split) can leave to make the glycerol backbone of lipids before becoming G3P.
- **Red blood cells** send some 1,3-BPG through a side route (via 2,3-BPG, which helps hemoglobin release O₂). It rejoins at 3-PG but skips the step 7 ATP.

---

### Exit Check (Production & Transfer)

Answer aloud or on paper without looking back.

> [!question] Exit 1: explain the cause  
> A classmate says: "GAPDH could just oxidize G3P first, and a second enzyme could use the released energy to attach phosphate later." Explain why this fails and what GAPDH does differently.

> [!check]- Answer & Why  
> Free oxidation to the acid would release about 43 kJ/mol as heat. A later reaction cannot collect heat from water at a uniform temperature, so attaching $P_i$ to the free acid (about +49 kJ/mol) would barely occur.
>
> GAPDH keeps the oxidized carbon bonded to its own sulfur as a **thioester**. This shared intermediate retains much of the free energy. $P_i$ then displaces the sulfur and forms 1,3-BPG, which can phosphorylate ADP.
>
> A full answer names both the **problem** (energy lost as heat) and the **mechanism** (covalent intermediate).

> [!question] Exit 2: a new perturbation  
> Arsenate resembles $P_i$ and can take its place at step 6. The product, 1-arseno-3-phosphoglycerate, is so unstable that water splits it on its own into 3-PG and arsenate.
>
> In an extract where arsenate **completely replaces** $P_i$ at step 6 (ADP and the other components are present), predict net ATP, NADH and pyruvate per glucose. Does the pathway stop?

> [!check]- Answer & Why  
> **Net ATP 0, NADH 2, pyruvate 2. The pathway does not stop.**
>
> - Oxidation still happens, so NADH is still made.
> - The unstable product becomes 3-PG without passing through step 7. Its free energy is lost as heat.
> - Step 10 still makes 2 ATP, which only repays the 2 invested.
>
> Arsenate **uncouples** oxidation from phosphate capture instead of blocking carbon flow. Since it competes with $P_i$ for the same role, in a mixture more $P_i$ would send a larger fraction down the ATP-producing route.

> [!question] Exit 3: test the boundary  
> A red blood cell takes in 10 glucose. Of the twenty 1,3-BPG molecules formed, 4 take the 2,3-BPG side route, return as 3-PG, and continue to pyruvate. Find net ATP, NADH and pyruvate.

> [!check]- Answer & Why
>
> - ATP spent: $10 \times 2 = 20$
> - ATP at step 7: $20 - 4 = 16$
> - ATP at step 10: $20$
> - **Net ATP:** $16 + 20 - 20 =$ **16**, not 20
> - **NADH: 20**, because all carbon still passed step 6
> - **Pyruvate: 20**, because all carbon still finished
>
> The diversion changes only the ledger entry for the step it skips. Locate where a side route leaves and rejoins before applying the standard totals.

---

### Retention Anchors

**Core primitives**

- Step 6: oxidize the aldehyde, reduce NAD⁺, capture $P_i$.
- Substrate-level phosphorylation: an enzyme moves phosphate directly from a donor to ADP.
- Per glucose: 2 ATP spent, 4 made, **net 2**, plus **2 NADH** and **2 pyruvate**.

**Causal edges**

- Aldehyde oxidation → thioester → 1,3-BPG → ATP
- 3-PG → 2-PG → PEP (a strong donor is built) → ATP + pyruvate
- 2 G3P per glucose → every payoff step counts twice
- 2 $P_i$ captured → 2 net ATP

**Boundary conditions**

- "Net 2 ATP" assumes free glucose enters and all carbon completes the normal route.
- Diversions for biosynthesis or side routes lower real yields.
- No step of glycolysis uses O₂.
- $\Delta G^{\circ\prime}$ compares reactions under standard conditions. Actual direction in a cell depends on $\Delta G$, which includes $Q$.
