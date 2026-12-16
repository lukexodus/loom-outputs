## Pyruvate to Acetyl-CoA: Entering the Mitochondrion

### Advance Organizer

**Where you are.** Glycolysis has split one glucose into two pyruvate molecules in the **cytosol** (the fluid of the cell outside its organelles). Pyruvate still holds much of glucose's extractable energy. In eukaryotes, the machinery that continues taking it apart is in the mitochondrial **matrix**, the innermost compartment.

**Three refreshers:**

- **Glycolysis payoff:** each glucose gives 2 pyruvate, a net 2 ATP and 2 NADH, and the NAD⁺ used must be regenerated.
- **Secondary active transport:** the downhill movement of one solute, such as H⁺, can drive another solute across a membrane.
- **Compartments:** a sealed space has its own concentrations, pH and voltage, so the cytosol and matrix must be tracked separately.

**The problem this unit solves:** how does a charged 3-carbon molecule get through a sealed membrane and become a form the next pathway can use?

**Words you need:**

| Term | Plain meaning |
| --- | --- |
| Porin | A wide protein pore that lets small molecules through |
| Decarboxylation | Removal of a carboxyl group (–COO⁻), which leaves as CO₂ |
| Acetyl group | The two-carbon piece CH₃–C=O |
| Thiol | An –SH group |
| Enzyme complex | Several enzymes held together as one machine |

> [!question] Entry Prediction  
> A compound completely blocks the matrix enzyme that converts pyruvate to acetyl-CoA. The cell keeps breaking down glucose. Predict whether each of these rises or falls: **pyruvate**, **lactate**, and **acetyl-CoA made from glucose**. Write down your reason before opening the answer.

> [!check]- Answer & Why  
> Pyruvate **rises**, lactate **rises**, and acetyl-CoA made from glucose **falls**.
>
> The block removes pyruvate's main exit toward the matrix. Material before a blocked step piles up and material after it runs short (the crossover rule). Lactate is made directly from pyruvate by a reversible reaction, so extra pyruvate spills into lactate.

---

### Concrete-to-Abstract Model

Follow **one pyruvate** in a muscle cell.

#### Station 1: At the door, pyruvate is charged

Pyruvate is CH₃–CO–COO⁻. Its acid form has a pKa of about 2.5, far below the cytosol's pH of about 7.2. Using Henderson–Hasselbalch:

$$
\frac{[\text{pyruvate}^-]}{[\text{pyruvic acid}]} = 10^{\,7.2-2.5} = 10^{4.7} \approx 50{,}000
$$

Almost every molecule carries a negative charge. A charge is very unwelcome in the oily core of a membrane.

#### Station 2: Two membranes, two different crossings

1. **Outer membrane:** pyruvate passes through porins into the **intermembrane space**, the gap between the two membranes.
2. **Inner membrane:** this one is tightly sealed. Pyruvate needs the **mitochondrial pyruvate carrier (MPC)**, which moves **one pyruvate⁻ and one H⁺ into the matrix together**.

The matrix has a lower H⁺ concentration than the space outside it. H⁺ moving down that difference pulls pyruvate along. This is secondary active transport.

```mermaid
flowchart TB
    subgraph CYT["Cytosol"]
        G["Glucose, 6 C"] -->|"glycolysis, gives 2"| P1["Pyruvate, 3 C"]
        P1 <-->|"NADH to NAD+ (forward)"| L["Lactate, 3 C"]
    end
    subgraph IMS["Intermembrane space"]
        P2["Pyruvate"]
    end
    subgraph MAT["Matrix"]
        P3["Pyruvate, 3 C"] ==>|"PDH complex, one way"| A["Acetyl-CoA, acetyl part 2 C"]
        S["CoA-SH + NAD+"] --> A
        A --> O["CO2 (1 C) + NADH"]
    end
    P1 <-->|"outer membrane: porin"| P2
    P2 <-->|"inner membrane: MPC, with 1 H+"| P3
```

#### Station 3: One machine, three outcomes

In the matrix, pyruvate meets the **pyruvate dehydrogenase complex (PDH)**:

$$
\text{pyruvate}^- + \text{CoA-SH} + \text{NAD}^+ \rightarrow \text{acetyl-CoA} + \text{CO}_2 + \text{NADH}
$$

| Event | What happens | Why it matters |
| --- | --- | --- |
| Decarboxylation | The –COO⁻ carbon leaves as CO₂ | 3 carbons become 2 |
| Oxidation | 2 electrons move to NAD⁺, forming NADH | Energy is kept on a carrier |
| Attachment | The acetyl group joins coenzyme A | The carbon is ready for the next reaction |

The first two together are called **oxidative decarboxylation**: CO₂ comes off and electrons are removed in the same overall process.

PDH passes the partly processed piece from one active site to the next without releasing it. It uses several bound helpers, many made from B vitamins. One, **thiamine pyrophosphate** (from vitamin B1), is needed to remove the CO₂. Another is FAD, which relays electrons inside the complex to NAD⁺, so **no net FADH₂ comes out**.

#### Station 4: Coenzyme A, a carrier for groups

**Coenzyme A** (written **CoA-SH**) is a large molecule, built partly from vitamin B5, with a reactive thiol at one end. NAD⁺ carries electrons; CoA carries **acyl groups** (acetyl is the smallest one you will meet here).

The acetyl group attaches through a **thioester**: C(=O)–S–CoA. This bond has **high group-transfer potential**, meaning that handing the acetyl group to another molecule is strongly favorable.

- **Why:** in an ordinary oxygen ester, the neighboring O shares electrons with the C=O, which stabilizes the molecule. Sulfur is larger and shares poorly, so a thioester gets less of this stabilization.
- **How much:** hydrolysis of acetyl-CoA has ΔG°′ of about −31 kJ/mol, similar to ATP and more negative than a typical oxygen ester (about −20 kJ/mol).

Like ATP, acetyl-CoA is favorable to break but does not fall apart quickly on its own. An enzyme decides where the acetyl group goes.

**The invariant.** Carbon and electrons are never lost, only relocated: 3 C becomes 2 C on CoA plus 1 C in CO₂, and the 2 electrons removed from carbon arrive on NADH.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: The full ledger for one pyruvate

**Step 1. How hard can the carrier push?**  
The MPC moves a −1 charge and a +1 charge together, so **no net charge crosses**. The membrane voltage therefore cancels out, and only the pH difference drives uptake. Assume pH 7.2 outside and 7.8 in the matrix. At equilibrium:

$$
\frac{[\text{pyruvate}]_\text{matrix}}{[\text{pyruvate}]_\text{outside}} = \frac{[H^+]_\text{outside}}{[H^+]_\text{matrix}} = 10^{0.6} \approx 4
$$

*Why this matters:* the carrier can concentrate pyruvate up to about fourfold. Because PDH keeps consuming matrix pyruvate, the ratio stays below that limit and pyruvate keeps flowing in.

**Step 2. Count carbons.**  
Pyruvate has 3. CO₂ takes 1 and the acetyl group keeps 2. Check: 3 = 1 + 2.

**Step 3. Count electrons using oxidation states.**

|  | Carbon oxidation states | Sum |
| --- | --- | --- |
| Pyruvate | CH₃ (−3), C=O (+2), COO⁻ (+3) | +2 |
| Acetyl group | CH₃ (−3), C(=O)–S (+3) | 0 |
| CO₂ | C (+4) | +4 |

The carbon total goes from +2 to 0 + 4 = +4. A rise of 2 means **2 electrons were removed**, exactly what NAD⁺ accepts.

**Step 4. State the ledger.**  
One pyruvate gives 1 acetyl-CoA, 1 CO₂ and 1 NADH (in the matrix). PDH directly makes **no ATP**.

#### Faded Example 1: Now you finish it

> [!question] Complete the ledger  
> Start from **one glucose** and follow both pyruvates through PDH.
>
> 1. How many CO₂ and NADH come from PDH?
> 2. How many of glucose's 6 carbons are now in acetyl groups?
> 3. Counting glycolysis too, how many NADH have been made, and in which compartments?
> 4. If only pyruvate's **carboxyl** carbon were radioactively labeled, which product would be radioactive?

> [!check]- Answer & Why
>
> 1. **2 CO₂ and 2 NADH**, because PDH acts once per pyruvate and each glucose gives two.
> 2. **4 carbons**, two in each acetyl group. The other 2 left as CO₂.
> 3. **4 NADH**: 2 in the cytosol from glycolysis and 2 in the matrix from PDH. The compartment matters because each has its own NAD pool.
> 4. **CO₂**. PDH removes the carboxyl carbon, so none of that label reaches acetyl-CoA. You may exhale it.

#### Worked Example 2: PDH is blocked

The numbers below are illustrative. Before the block, pyruvate is 0.1 mM and lactate 1 mM.

1. **At the block:** matrix pyruvate is no longer consumed, so it rises.
2. **Upstream:** the MPC is reversible. As the matrix fills, net import slows and pyruvate backs up into the cytosol.
3. **Side branch:** the enzyme **lactate dehydrogenase** runs near equilibrium:

$$
\frac{[\text{lactate}]}{[\text{pyruvate}]} = K \times \frac{[\text{NADH}]}{[\text{NAD}^+]}
$$

4. **Result:** if pyruvate triples to 0.3 mM and the NADH/NAD⁺ ratio is unchanged, lactate also triples to 3 mM. **Both rise, and lactate:pyruvate stays at 10.**
5. **Downstream:** less acetyl-CoA is made from glucose. Other fuels, such as fats, can still supply some.

#### Faded Example 2: NAD⁺ is scarce

> [!question] Predict a different perturbation  
> PDH is intact, but the respiratory chain stops accepting electrons from NADH (for example, when oxygen runs short). NADH builds up and NAD⁺ falls.
>
> 1. What happens to PDH flux, and why?
> 2. Does the lactate:pyruvate ratio rise, fall or stay the same?
> 3. What does making lactate accomplish?

> [!check]- Answer & Why
>
> 1. PDH flux **falls**. NAD⁺ is one of its substrates, and the accumulating NADH, a product, also inhibits it.
> 2. The ratio **rises**. A higher cytosolic NADH/NAD⁺ pushes the lactate dehydrogenase equilibrium toward lactate. Lactate therefore rises much more than pyruvate.
> 3. It **regenerates cytosolic NAD⁺**, so the GAPDH step and glycolysis can continue making ATP. It does not directly restore matrix NAD⁺.

#### Misconception Repair

**❌ "Pyruvate is small, so it just diffuses into the matrix."**

Size is not the only test; charge matters greatly. About 1 molecule in 50,000 is in the neutral acid form and can leak across, but barely permeable is not fast enough. Normal uptake across the inner membrane depends on the MPC. Blocking that carrier sharply limits pyruvate oxidation even when PDH is healthy.

**❌ "An animal can turn acetyl-CoA back into pyruvate, then into glucose."**

It cannot. The PDH reaction has ΔG°′ of about −33 kJ/mol, an equilibrium constant near 10⁶. CO₂ is also carried away, and animals have no enzyme route that drives the reverse.

PDH obeys the rule that catalysts do not change K. It is one-way **in practice** because the equilibrium lies so far toward products under cell conditions. The consequence is that **animals cannot make net glucose from acetyl-CoA**. This step *commits* the carbon: it can go on to other fates, but it does not return to pyruvate.

#### Boundary Conditions

- **PDH flux is not constant.** A PDH kinase adds a phosphate that switches the complex off, and a phosphatase removes it to switch it on. Its products, NADH and acetyl-CoA, also slow it.
- **The location applies to eukaryotes.** Bacteria have no mitochondria and run PDH in the cytosol.
- **Some cells lack this route.** Mature red blood cells have no mitochondria, so they make lactate even with plenty of oxygen.
- **"Irreversible" is not a law for all life.** Some anaerobic microbes use a different enzyme and a much stronger electron donor to build pyruvate from acetyl-CoA and CO₂.

---

### Exit Check (Production & Transfer)

Answer all three from memory before opening any key.

> [!question] 1. Causal explanation  
> Trace one pyruvate from cytosol to acetyl-CoA. Name each membrane and how it is crossed, account for every carbon, and explain why the last step does not run backward in your cells.

> [!check]- Answer & Why
>
> - **Outer membrane:** through a porin, because it is permeable to small molecules.
> - **Inner membrane:** on the MPC with one H⁺, because pyruvate is charged and the membrane is sealed. The pH difference drives uptake.
> - **PDH in the matrix:** the carboxyl carbon leaves as CO₂, 2 electrons form NADH, and the 2-carbon acetyl group joins CoA by a thioester.
> - **One-way:** the reaction has a large negative ΔG, CO₂ is carried away, and animals have no alternative enzyme to drive the reverse.

> [!question] 2. Novel application  
> A new drug blocks the **MPC** only. PDH is healthy. Predict what happens to cytosolic pyruvate, matrix pyruvate and lactate. How does this differ from blocking PDH?

> [!check]- Answer & Why  
> Cytosolic pyruvate **rises**, matrix pyruvate **falls**, and lactate **rises**.
>
> The block is now at the doorway. PDH keeps consuming what is already inside but receives little new supply. With a PDH block, matrix pyruvate would **rise** instead. Both blocks raise lactate and reduce acetyl-CoA made from glucose, so lactate alone cannot tell them apart.

> [!question] 3. Work backward from data  
> Two cell samples both make excess lactate. In sample A, lactate:pyruvate is normal. In sample B, it is much higher than normal. One has weak PDH and the other a stalled respiratory chain. Which is which, and why?

> [!check]- Answer & Why  
> **A has weak PDH; B has the stalled chain.**
>
> Weak PDH raises the pyruvate supply to lactate dehydrogenase without directly changing NADH/NAD⁺, so pyruvate and lactate rise together. A stalled chain raises NADH/NAD⁺, which shifts the equilibrium itself toward lactate. The ratio therefore reports the redox state, while the absolute amounts reflect how much material has backed up.

---

### Retention Anchors

**Core primitives**

- **MPC:** pyruvate⁻ + H⁺ move in together, with no net charge.
- **PDH:** 1 pyruvate gives 1 acetyl-CoA + 1 CO₂ + 1 NADH.
- **CoA:** an acyl-group carrier; its thioester makes transfer of the group favorable.

**Causal edges**

- Charged pyruvate → needs a carrier at the inner membrane.
- PDH blocked → pyruvate and lactate rise; acetyl-CoA from glucose falls.
- MPC blocked → pyruvate is stuck outside the matrix; lactate rises.
- NADH/NAD⁺ rises → PDH slows and lactate:pyruvate rises.

**Boundaries**

- PDH is switched by phosphorylation and slowed by its products.
- Acetyl-CoA can come from fuels other than glucose.
- Animals cannot run PDH backward.

**Next:** the acetyl group enters the **citric acid cycle**, where its carbon is oxidized further and more electrons are loaded onto carriers.
