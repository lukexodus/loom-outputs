## Proteins and Enzymes: Shape Does the Work

### Advance Organizer

**Where this fits.** Unit ch00.it01 showed that strong (covalent) bonds hold atoms together while weak interactions (hydrogen bonds, the hydrophobic effect, charge attraction) let molecules recognize each other. Unit ch00.it02 showed that living things build long chains from repeating small parts (monomers into polymers), and that every chain has a direction. This unit joins the two ideas: a chain of amino-acid monomers folds into a specific shape held by weak interactions, and that shape lets it recognize and transform other molecules.

**The problem it solves.** Later units ask how DNA changes lead to changes in organisms. The link runs through proteins. A change in the information for a chain changes which amino acid sits at one position. That change alters the fold, and the altered fold alters what the protein does. Without this unit, "a mutation changes a trait" is just a slogan.

**Scope note.** Later units will trace codons and DNA sequences. That needs nucleic-acid chemistry not yet introduced, so this unit traces the amino-acid sequence residue by residue. That is the output end of the later codon trace.

**Terms to pre-train:**

- **Amino acid:** a small molecule with a central carbon bearing an amino group, a carboxyl group, and a variable **side chain**.
- **Residue:** one amino acid once it is part of a chain.
- **Protein:** a chain of residues that folds into a working shape.
- **Enzyme:** a protein that speeds up one specific chemical reaction.

---

> [!question] Entry Prediction  
> An egg white is mostly protein dissolved in water, and it is clear. Cook it and it turns solid white. Nobody cuts or breaks the chain into pieces by cooking. Before reading on, predict: **(a)** what kind of bond could change at cooking temperature but not the chain's backbone, and **(b)** would an enzyme in that egg white still work after cooking?
>
> > [!check]- Answer & Why  
> > **(a)** The weak interactions change. They are individually feeble, so heat shakes them loose first. The covalent bonds along the chain need far harsher conditions to break. **(b)** No. The enzyme's work depended on a precise shape held together by those weak interactions. Once the shape is scrambled, the specific recognition is gone, even though every residue is still attached in the same order.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: build the chain

Recall from ch00.it02 that a condensation reaction joins two monomers and releases a water molecule. For amino acids, the carboxyl group of one joins the amino group of the next. The new covalent link is a **peptide bond**.

Because every link joins a carboxyl end to an amino end, the chain has a direction. One end has a free amino group (the **N-terminus**), and the other has a free carboxyl group (the **C-terminus**). We always read from N to C.

Each residue contributes the same repeating backbone, but its side chain is different. Side chains fall into four working classes:

| Class | Side-chain character | Examples | Behavior in water |
| --- | --- | --- | --- |
| **Oily** (nonpolar) | carbon and hydrogen only | Leu, Val, Ile, Phe | Avoids water (hydrophobic effect) |
| **Polar, uncharged** | has hydroxyl-type groups | Ser, Thr | Hydrogen-bonds with water |
| **Positive** | carries a + charge | Lys, Arg | Attracts − charges |
| **Negative** | carries a − charge | Asp, Glu | Attracts + charges |

#### Stage 2 — Representational: an 8-residue toy chain

Our anchor is a simplified chain. Real proteins have hundreds of residues, but the logic is identical.

| Position (N → C) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Residue | Leu | Lys | Val | Asp | Ile | Ser | Phe | Glu |
| Class | Oily | + | Oily | − | Oily | Polar | Oily | − |

**Worked Example 1 — trace the fold.**

1. **Classify each position.** Oily: 1, 3, 5, 7. Surface-liking (charged or polar): 2, 4, 6, 8.
2. **Ask what water does.** Water molecules bond strongly to each other and to charged or polar groups. Oily side chains cannot join in, so water pushes them together. This is the hydrophobic effect from ch00.it01.
3. **Find the lowest-conflict arrangement.** Positions 1, 3, 5, 7 gather in a compact **core**, hidden from water. Positions 2, 4, 6, 8 stay on the **surface**, facing water.
4. **Add the lock-in.** Lys (+) at 2 and Asp (−) at 4 sit near each other on the surface and attract. That is one more weak interaction stabilizing the shape.
5. **Count what changed.** The 7 peptide bonds (8 residues − 1) are untouched, and no covalent bond was made or broken. Only the shape changed, driven by weak interactions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 240" role="img" aria-labelledby="t1 d1">  
<title id="t1">Toy 8-residue chain, unfolded versus folded (svg_diagram)</title>  
<desc id="d1">Left: unfolded chain of 8 residues in a line. Right: folded chain with oily residues 1,3,5,7 inside a dashed core and charged or polar residues 2,4,6,8 outside.</desc>  
<text x="20" y="22" font-size="13" font-family="sans-serif">Unfolded (N → C)</text>  
<line x1="40" y1="60" x2="400" y2="60" stroke="#555" stroke-width="2" />  
<g font-family="sans-serif" font-size="12" text-anchor="middle">  
<circle cx="40" cy="60" r="17" fill="`#f5a35c`" /><text x="40" y="64">1</text>  
<circle cx="90" cy="60" r="17" fill="`#7aa7e0`" /><text x="90" y="64">2 +</text>  
<circle cx="140" cy="60" r="17" fill="`#f5a35c`" /><text x="140" y="64">3</text>  
<circle cx="190" cy="60" r="17" fill="`#e07a7a`" /><text x="190" y="64">4 −</text>  
<circle cx="240" cy="60" r="17" fill="`#f5a35c`" /><text x="240" y="64">5</text>  
<circle cx="290" cy="60" r="17" fill="`#cfcfcf`" /><text x="290" y="64">6 P</text>  
<circle cx="340" cy="60" r="17" fill="`#f5a35c`" /><text x="340" y="64">7</text>  
<circle cx="390" cy="60" r="17" fill="`#e07a7a`" /><text x="390" y="64">8 −</text>  
</g>  
<text x="20" y="100" font-size="11" font-family="sans-serif">Orange = oily. Blue = positive. Red = negative. Grey = polar.</text>  
<text x="20" y="215" font-size="12" font-family="sans-serif">Folded: oily 1,3,5,7 hidden in core (dashed); water touches 2,4,6,8</text>  
<rect x="415" y="105" width="110" height="75" rx="14" fill="none" stroke="#555" stroke-dasharray="5 4" />  
<polyline points="440,160 395,145 440,125 470,85 500,125 550,145 500,160 470,200" fill="none" stroke="#555" stroke-width="2" />  
<g font-family="sans-serif" font-size="11" text-anchor="middle">  
<circle cx="440" cy="160" r="13" fill="`#f5a35c`" /><text x="440" y="164">1</text>  
<circle cx="395" cy="145" r="13" fill="`#7aa7e0`" /><text x="395" y="149">2</text>  
<circle cx="440" cy="125" r="13" fill="`#f5a35c`" /><text x="440" y="129">3</text>  
<circle cx="470" cy="85" r="13" fill="`#e07a7a`" /><text x="470" y="89">4</text>  
<circle cx="500" cy="125" r="13" fill="`#f5a35c`" /><text x="500" y="129">5</text>  
<circle cx="550" cy="145" r="13" fill="`#cfcfcf`" /><text x="550" y="149">6</text>  
<circle cx="500" cy="160" r="13" fill="`#f5a35c`" /><text x="500" y="164">7</text>  
<circle cx="470" cy="200" r="13" fill="`#e07a7a`" /><text x="470" y="204">8</text>  
</g>  
</svg>

#### Stage 3 — Abstract invariant rule

> **Sequence determines fold; fold determines function.** The order of side-chain classes decides which weak interactions are possible. Those interactions set the shape, and the shape sets which molecules the protein can recognize and change.

---

### First-Principles Mechanism & Misconceptions

#### Why shape equals function: the enzyme active site

Many proteins carry a small pocket on their surface called an **active site**. The molecule an enzyme acts on is its **substrate**. The active site matches the substrate by complementary shape and charge (recall specific binding from ch00.it01). Substrate binds by weak interactions, so binding is reversible.

**Catalysis** means making a reaction go faster without being permanently changed. An enzyme does this in three ways:

- It **holds** the substrate in an orientation where the reaction can occur.
- It **strains** the bond to be changed, so less push is needed.
- It **supplies** a reactive side chain at the right spot.

The final step releases the product, and the enzyme is ready for another substrate.

**Worked Example 2 — a toy hydrolase.** Suppose an enzyme splits a bond in a substrate that carries a + group near that bond. The enzyme's active site has an Asp (−) positioned next to where the + group lands.

1. Substrate enters the pocket. The + group is attracted to Asp (−), so the substrate lands in a fixed orientation.
2. Water, the second reactant in hydrolysis, is positioned beside the target bond.
3. The bond is strained and splits. The two products leave.
4. The enzyme, unchanged, binds a new substrate.

Now **mutate Asp to Lys** (− becomes +). The pocket now repels the substrate's + group. Binding is poor, the substrate rarely lands correctly, and activity falls. Say the normal enzyme makes 200 product molecules per minute and the mutant makes 2. The mutant retains $\frac{2}{200} = 1\%$ of normal activity.

```mermaid
flowchart LR
  A["Residue order<br/>(side-chain classes)"] -->|"which weak interactions<br/>are possible"| B["Fold<br/>(core hidden, surface exposed)"]
  B --> C["Active-site pocket<br/>(shape + charge)"]
  C -->|"binds by weak interactions"| D["Substrate held, strained,<br/>reacts"]
  D --> E["Product released,<br/>enzyme unchanged"]
  E -->|"reuse"| C
  H["Heat or harsh chemistry"] -->|"breaks weak interactions only"| X["Fold lost"]
  X -->|"pocket destroyed"| F["Activity lost<br/>(chain still intact)"]
```

#### Temperature, quantitatively

Heating has two opposing effects. Molecules move faster, so reactions speed up. Heat also breaks weak interactions, so the fold starts to fail. The values below are **illustrative** for a hypothetical enzyme, not measured data.

| Temperature | Relative activity |
| --- | --- |
| 20 °C | 25% |
| 37 °C | 100% |
| 50 °C | 40% |
| 60 °C | 2% |

Activity rises to a peak where the fold is intact and motion is fast. It then collapses as the fold is lost. A **denatured** protein is one whose fold has been lost.

#### Misconception refutations (Predict → Refute → Repair)

> [!question] Misconception 1: Enzymes are used up  
> **Predict.** A learner says: "The enzyme did the reaction, so after making product it is spent, like a match." Use Worked Example 2 to find the flaw.
>
> > [!check]- Answer & Why  
> > **Refute.** In step 4 the enzyme is unchanged: nothing in the mechanism removes or alters it. Binding is by reversible weak interactions, and products leave because they no longer fit as well. **Repair.** The substrate is consumed and the enzyme is not. One enzyme molecule can process very many substrates in sequence. **Boundary.** Enzymes do not last forever. Heat or damage can denature them, but that is loss of shape, not consumption by the reaction.

> [!question] Misconception 2: Denaturation chops the protein into amino acids  
> **Predict.** After boiling, are the 7 peptide bonds in the toy chain broken?
>
> > [!check]- Answer & Why  
> > **Refute.** No. Peptide bonds are covalent, which ch00.it01 showed to be much stronger than weak interactions. Ordinary heating breaks the weak interactions that held the fold, so the chain unfolds and its oily residues are exposed. Exposed oily residues from many chains clump together, which is why egg white turns solid and opaque. **Repair.** Denaturation means loss of shape, not loss of sequence. **Boundary.** Very harsh or prolonged conditions can eventually hydrolyze peptide bonds, but that is a different process from denaturation.

#### Boundary conditions

- **Chaperones.** Some chains fold wrongly or clump on their own. **Chaperones** are helper proteins that give a chain a protected space or guide to fold correctly. The sequence still sets the target shape, but folding can need assistance.
- **Disordered regions.** Some stretches of protein never settle into one fixed shape. They still function, often by flexibly binding partners. So "one sequence, one rigid shape" is a strong rule of thumb, not a universal law.

---

### Contrasting Cases

Using the toy hydrolase from Worked Example 2, compare mutations.

| Case | Change | What it does to the fold | What it does to the active site | Predicted activity |
| --- | --- | --- | --- | --- |
| **A** | Asp → Glu in the active site | Little change (both −) | Charge kept, pocket nearly same | Mostly kept |
| **B** | Asp → Lys in the active site | Little change | Charge reversed, substrate repelled | Near zero |
| **C** | Ile (core) → Asp | A charge now buried among oily residues, destabilizing the fold | Pocket distorted indirectly | Strongly reduced, though the active-site residue is untouched |
| **D** | Ser (surface) → Thr | Little change (both polar) | Far from the site | About normal |
| **Non-example** | Heat to 60 °C | Weak interactions break, fold lost | Pocket lost | Near zero; no residue changed |

**Pattern.** Predict a mutation's effect by asking two questions: did it change the *charge or shape at the active site*, and did it put a *wrong class in the wrong place for folding*? Heat produces a loss of activity with no change in sequence, which shows that sequence and fold are linked but not identical.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from the amino-acid sequence, explain in 3–4 sentences why a chain folds the way it does and how that creates an enzyme's activity. Name the interaction type that holds the fold.
>
> > [!check]- Answer & Why  
> > Oily side chains avoid water, so they cluster in a core (hydrophobic effect), while charged and polar side chains stay on the surface, with charge attractions adding stability. These are weak interactions. The resulting shape includes a pocket whose shape and charge match a substrate, so the enzyme holds, strains, and reacts it. The order of side-chain classes is what makes this arrangement possible.

> [!question] 2. Discrimination  
> A new 8-residue chain reads N→C: **Val – Glu – Phe – Lys – Leu – Thr – Ile – Asp**. **(a)** Classify each position. **(b)** Which positions go to the core? **(c)** How many peptide bonds and how many water molecules released when it was built? **(d)** Which end is the N-terminus?
>
> > [!check]- Answer & Why  
> > **(a)** 1 oily, 2 negative, 3 oily, 4 positive, 5 oily, 6 polar, 7 oily, 8 negative. **(b)** Positions 1, 3, 5, 7. **(c)** 7 peptide bonds and 7 water molecules, since each condensation joins two residues and releases one water (8 − 1 = 7). **(d)** The Val end, position 1. The chain is read N to C and the other end is the C-terminus. Applying the same classify-then-hide-the-oily rule from Worked Example 1 gives the fold.

> [!question] 3. Novel transfer  
> An enzyme works best at 37 °C. A researcher swaps one *core* Leu for Asp, far from the active site, and finds activity at 37 °C drops to 5% of normal. Another lab finds that a *surface* Lys → Arg change (both +) leaves activity at about 100%. Explain both results and predict what happens if the first mutant is heated to 50 °C.
>
> > [!check]- Answer & Why  
> > The core Asp puts a charge among oily residues, which destabilizes the fold and indirectly distorts the pocket, so activity falls even though the active site is untouched. The surface Lys → Arg keeps the same class (+) in a non-critical place, so shape and function are preserved. The mutant is already less stable, so at 50 °C it should lose its fold faster than the normal enzyme and fall even further. This is a prediction from the mechanism and is `[Inference]`, not a measured result.

> [!question] 4. Spiral link  
> **(a)** In one sentence, state why heating breaks the fold but not the chain, using the strong-versus-weak bond distinction. **(b)** Using chain directionality, explain why swapping the order of residues in the chain is not "the same protein."
>
> > [!check]- Answer & Why  
> > **(a)** Weak interactions have small energies that heat overcomes easily, while covalent peptide bonds are much stronger and survive. **(b)** The chain has direction (N to C) and the side-chain classes occur in a specific order along it. Reversing or shuffling the order changes which residues are neighbors and which end of the chain they sit near, so the possible weak interactions, and therefore the fold, change.

---

### Retention Anchors

**Primitives**

- Amino acid = central carbon + amino group + carboxyl group + variable side chain. Four side-chain classes: oily, polar, positive, negative.
- Chain of $n$ residues has $n-1$ peptide bonds. It runs from N-terminus to C-terminus.
- Active site = pocket matching the substrate by shape and charge. Catalysis = holds, strains, supplies a reactive group.

**Causal edges**

- Sequence of side-chain classes → which weak interactions are possible → fold.
- Fold → active-site shape and charge → specific substrate binding → faster reaction.
- Heat or core-damaging mutation → weak interactions lost or wrong → fold lost → activity lost, with the chain intact.
- Active-site charge swap → substrate repelled → activity collapses.

**Refuted misconceptions**

- ❌ Enzymes are used up → ✅ the substrate is consumed, the enzyme is released unchanged and reused.
- ❌ Denaturation chops proteins into amino acids → ✅ it breaks weak interactions only, leaving every peptide bond intact.

**Boundaries.** Chaperones assist some folding. Some regions stay disordered and still function.

**Next:** ch00.it04, Cells and the Copy-then-Split Cycle.
