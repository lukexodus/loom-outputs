## From Chain to Function: Folding, Conditions, and Destination

### Advance Organizer

Chapter 4 followed information from gene to chain, and two earlier units supply what we need here.

- **The Ribosome Cycle (ch04.it03):** the ribosome moves along the mRNA codon by codon, adding one amino acid per codon, until a release factor at a stop codon frees the chain.
- **Proteins and Enzymes: Shape Does the Work (ch00.it03):** a chain's *folded* shape forms the active site, which binds its substrate by complementary shape and charge.

This unit covers the gap between "the chain is released" and "an enzyme is doing a job." Three ideas fill it:

1. **Folding with chaperone help:** how a floppy chain reaches its shape without clumping.
2. **Condition-dependent stability:** whether that shape *stays* folded at a given temperature or acidity.
3. **Protein modification and targeting:** finishing touches added after translation, and the address label that sends the protein to the right compartment.

The problem it solves is that identical sequences can work in one place and fail in another, and that one swapped amino acid can matter enormously or not at all. Chapter 5 asks where DNA changes *come from*. Here we take a one-letter change in a gene as given and follow it downstream.

```mermaid
flowchart LR
  A["mRNA read by ribosome"] --> B["Chain, with address label at its start"]
  B --> C["Folding, with chaperones preventing wrong sticking"]
  C --> D["Modification: cut, add sugars, add phosphate"]
  D --> E["Delivery to destination compartment"]
  E --> F["Working protein"]
  S["Sequence: oily core vs water-facing surface"] --> C
  T["Local conditions: temperature, acidity"] -.-> C
  T -.-> F
```

Solid arrows are steps the chain passes through. Dashed arrows are conditions that can push a step toward success or failure.

New term: a **residue** is one amino acid as it sits inside a chain.

---

### Entry Prediction

> [!question] Entry Prediction  
> A Siamese cat is born nearly white. As it grows, its ears, nose, paws, and tail darken while its body stays pale. Pigment is made by an enzyme called **tyrosinase**. Every cell in the cat carries the same genome, because mitosis makes identical copies. The cat's tyrosinase gene differs by one letter from that of a uniformly dark cat.
>
> Which explanation do you predict is correct? Commit before reading on.
>
> - **A.** Cold air changes the DNA in the ears and paws, so those cells gain a working pigment gene.
> - **B.** Only cells in the extremities have the tyrosinase gene.
> - **C.** Every cell has the same gene and makes the enzyme, but the enzyme works only where it is cool.
> - **D.** The enzyme works identically everywhere, but pigment is shipped only to the extremities.

> [!check]- Answer & Why  
> **C.** Mitosis copies the full genome into every cell, so B is out. Cold air does not rewrite DNA in skin cells, so A is out. Nothing about D fits a single-letter gene difference. The best-supported account is that the one-residue difference makes tyrosinase work at cooler temperatures but not at the cat's warmer core. Kittens are born pale because they develop in a warm womb. The exact structural reason the enzyme fails when warm is an **[Inference]**: reduced fold stability is the standard explanation for heat-sensitive enzymes of this kind. This unit builds the reasoning to predict such a pattern yourself.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one gene, two temperatures

The cat's *genotype* (its DNA) is identical in ear cells and belly cells, yet its *phenotype* (visible coat color) differs by location. The same pattern appears in Himalayan rabbits. If a patch of a rabbit's back is shaved and kept cool, the new fur grows in dark. It is the same animal with the same DNA, and only the local temperature changed.

Here is why that happens, one link at a time:

- The gene is copied into mRNA, and the ribosome builds a tyrosinase chain.
- The chain folds. The cat's version has one residue swapped from the dark cat's.
- That swap thins the fold's stability margin. At cooler skin most molecules hold their fold and make pigment. At warmer skin most unfold and make none.

#### Representational: what folding looks like

A freshly made chain is a string of beads of three broad kinds (from the side-chain classes you know): *oily*, *charged*, and *polar* (uncharged but water-friendly). In water, folding is driven by the weak interactions you already know. The hydrophobic effect pushes oily residues together into the interior, away from water. Charged and polar residues tend to face the water on the surface. Hydrogen bonds and charge pairs add small stabilizing contributions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 360" role="img" aria-label="Folded protein cross-section (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Folded protein cross-section: oily core, water-facing surface (svg_diagram)</title>  
<text x="280" y="16" text-anchor="middle" fill="currentColor">water surrounds the protein</text>  
<ellipse cx="280" cy="130" rx="150" ry="105" fill="`#9ecae1`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<ellipse cx="280" cy="130" rx="70" ry="50" fill="`#fdae6b`" fill-opacity="0.45" stroke="currentColor" stroke-dasharray="5 4" />  
<circle cx="280" cy="118" r="9" fill="`#e6550d`" />  
<text x="280" y="152" text-anchor="middle" fill="currentColor">oily core</text>  
<circle cx="160" cy="100" r="9" fill="`#3182bd`" />  
<text x="20" y="104" fill="currentColor">surface Lys (+)</text>  
<path d="M420 100 Q385 130 420 160" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="436" y="134" fill="currentColor">active site</text>  
<circle cx="30" cy="268" r="7" fill="`#e6550d`" />  
<text x="46" y="272" fill="currentColor">Oily residue (e.g. Leu): packs into the core, away from water</text>  
<circle cx="30" cy="292" r="7" fill="`#3182bd`" />  
<text x="46" y="296" fill="currentColor">Charged residue (e.g. Lys): sits on the surface, touching water</text>  
<text x="30" y="324" fill="currentColor">Dashed region = interior. The pocket on the right is formed by the whole fold.</text>  
</svg>

#### Abstract: the invariant rule

A protein does its job only if it passes **three gates**:

1. **Sequence gate:** the sequence favors the right fold.
2. **Conditions gate:** the fold *stays* folded under the local temperature and acidity.
3. **Destination gate:** the finished protein carries its finishing touches and arrives in the compartment where its substrate is.

If any gate fails, no function results, even though the gene is "there."

---

### Folding With Chaperone Help

Two facts can look contradictory. For many small proteins, purified and refolded in a test tube, the sequence alone is enough to reach the working shape. Inside a cell, though, the chain emerges from the ribosome one end at a time. The finished part has oily patches exposed while the rest is still being made, and the cytoplasm is crowded with other molecules. Exposed oily patches stick to neighbors, and chains clump into useless aggregates.

A **chaperone** is a helper protein that solves this. It binds exposed oily patches temporarily, or encloses the chain in a protected chamber. It then releases it, using energy from ATP (a triphosphate nucleotide, as in replication), so the chain gets another chance to fold properly. Many chaperones are called *heat-shock proteins* because they were first noticed in heat-stressed cells.

> [!question] Check mid-unit  
> A student says, "Chaperones carry the instructions for the final shape, so the gene only has to specify the chain roughly." Predict what is wrong with this claim.

> [!check]- Answer & Why  
> The final fold is still set by the sequence. A chaperone does not choose a different shape. It *prevents wrong sticking* and gives repeated attempts, so more molecules reach the shape the sequence already favors. The shape information lives in the amino-acid order, which the gene specified codon by codon.

---

### Condition-Dependent Stability

A fold is held together by *many weak* interactions, so its stability margin is thin: the folded form is only somewhat favored over the unfolded one. Heat makes molecules jostle harder, and weak interactions break more often. This is the same logic as DNA melting. In any population of enzyme molecules, some fraction $f$ is folded at a given moment, and that fraction falls as temperature rises. (We treat each molecule as either folded or unfolded, a simplification. Real proteins also have partly folded states.)

Only folded molecules work, so by the expected-count rule (opportunities × rate):

$$
A = N \times f \times k
$$

where $A$ is the number of working molecules (activity), $N$ is the total number of molecules, $f$ is the fraction folded, and $k$ is the activity per folded molecule. We assume the same $k$ for normal and variant enzymes. Acidity matters too, because it changes which side chains carry charge.

---

### First-Principles Mechanism & Misconceptions

#### Worked Example 1: tracing codons, then predicting two temperatures

A toy mRNA (read 5'→3', as in Chapter 4):

`5'-AUG GGC UUU CUG GAG AAA GCC UAA-3'`

Codon excerpt for this unit:

| Codon | Amino acid | Class |
| --- | --- | --- |
| AUG | Met (start) | oily |
| GGC | Gly | tiny, neutral |
| UUU | Phe | oily |
| CUG, CUC | Leu | oily |
| GUG | Val | oily |
| GCC | Ala | small, oily |
| CGG, CGC, AGA | Arg | positive |
| AAA, AAG | Lys | positive |
| GAG, GAA | Glu | negative |
| GAC | Asp | negative |
| UCU | Ser | polar |
| AAU | Asn | polar |
| UAA | stop | none |

**Step 1: start and read.** AUG sets the reading frame. Triplets then read: AUG-GGC-UUU-CUG-GAG-AAA-GCC-UAA. The chain is Met–Gly–Phe–Leu–Glu–Lys–Ala, and UAA stops it. That is 7 residues.

**Step 2: assign positions.** *Assumption:* in the folded toy protein, residues 3–4 (Phe, Leu) are in the core and residues 5–6 (Glu, Lys) are on the surface.

**Step 3: apply two one-letter changes.**

- **Swap A:** codon 4 CUG→CGG gives Leu→Arg, an oily residue replaced by a positive one.
- **Swap B:** codon 6 AAA→AGA gives Lys→Arg, positive replaced by positive.

The stop codon is untouched, so both chains are still 7 residues long.

**Step 4: reason about each.**

- Swap A puts a charged group inside an oily interior. It cannot pair with water or an opposite charge there, so the core's stability drops. Because the margin was already thin, this can matter a lot.
- Swap B changes the shape slightly but keeps the charge, and the residue still faces water. Stability barely changes.

**Step 5: compute at two temperatures.** The fractions folded below are *illustrative, not measured*. Take $N = 1000$ and a fixed $k$:

| Enzyme | $f$ at 30 °C | $f$ at 38 °C | Working molecules at 30 °C | Working molecules at 38 °C |
| --- | --- | --- | --- | --- |
| Normal | 0.98 | 0.95 | 980 | 950 |
| Swap A (core) | 0.90 | 0.10 | 900 | 100 |
| Swap B (surface) | 0.98 | 0.94 | 980 | 940 |

Relative to normal, swap A gives $900/980 \approx 92\%$ at 30 °C but $100/950 \approx 11\%$ at 38 °C. This is the cat's pattern: nearly normal where cool, nearly absent where warm. Swap B gives $940/950 \approx 99\%$ at 38 °C, so it behaves almost like normal.

#### Faded Example 1

**Swap C:** codon 3 UUU→UCU. Fractions folded are $0.60$ at 30 °C and $0.05$ at 38 °C. The normal enzyme gives 980 and 950 working molecules out of 1000.

> [!question] Steps 1–2 (you do these)  
> (a) Which amino acid replaces Phe, and what class change is it? (b) Compute the relative activity versus normal at each temperature.

> [!check]- Answer & Why  
> (a) UCU is Ser, so an oily core residue becomes polar. (b) At 30 °C: $600/980 \approx 61\%$. At 38 °C: $50/950 \approx 5\%$. Why: a polar residue in an oily interior lowers stability, and here the margin collapses even at the cooler temperature.

> [!question] Step 3 (you do this)  
> Would a cat carrying swap C show the Siamese pattern, dark cool extremities and pale body? Explain.

> [!check]- Answer & Why  
> No, not cleanly. At 30 °C the enzyme still works at only about 61% of normal, and at 38 °C it is nearly absent. The cat would be paler *everywhere*, with little contrast between cool and warm regions. A sharp cool/warm contrast needs a fold that holds well at the cool temperature and fails at the warm one. Swap A's numbers fit that pattern much better.

---

#### Misconception 1: "A given sequence works identically under all conditions"

**Predict.** The cat's belly and ear cells have identical DNA, so the enzyme should work identically in both.

**Refute.** It does not. The belly is pale and the ears are dark. Cooling a shaved rabbit patch makes it grow dark fur, with no change to the DNA.

**Repair.** Function depends on sequence *and* conditions *and* destination. A sequence does not deterministically fix a trait. It fixes the chain, and the outcome is set by what that chain does where it is.

This also refutes a Lamarckian reading, in which the cold "taught" the cells to make pigment and the lesson is passed on. The cold never altered the gene. A kitten of a cat with a dark patch gets the same gene, not a "learned" one.

**Boundary.** For many proteins the stability margin is wide across the usual temperature range, so the dependence is small and hard to see. It is always present and shows up when the margin is thin.

#### Misconception 2: "Any single amino-acid change destroys function"

**Predict.** Changing even one residue must wreck a protein, since the sequence is so precise.

**Refute.** Swap B changes a residue and leaves behavior almost unchanged. Swap A is nearly normal at 30 °C.

**Repair.** The effect depends on *where* the residue sits, how *chemically different* the new one is, and *under what conditions* you measure.

**Boundary.** Some swaps are catastrophic: swap C, a swap inside the active site, or a swap in the address label (below). Judging severity by hand from sequence is a **hypothesis**, not a fact. Local rearrangement can rescue a swap that looks bad, and a swap that looks harmless can matter. The test is a controlled comparison: the normal and variant enzymes, everything held equal except temperature, activity measured.

---

### Protein Modification and Targeting

Folding is not the end. Tyrosinase's journey shows both remaining ideas.

#### Worked Example 2: from ribosome to pigment factory

New terms: the **endoplasmic reticulum (ER)** is a maze of membrane-bound channels beside the nucleus where many proteins are made and processed. A **melanosome** is the small compartment inside pigment cells where melanin is built.

**Step 1: the address label.** The first ~20 residues of the tyrosinase chain form a **signal sequence**, a short stretch (largely oily) that works as an address label. As it emerges from the ribosome, the cell's machinery recognizes it. The ribosome docks on the ER membrane, and the chain is threaded into the ER interior as it is made. The label is part of the chain, so the *gene* encodes the address too.

**Step 2: modification inside the ER.** A scissors enzyme cuts off the signal sequence by hydrolysis of one peptide bond, a *modification by cutting*. Sugar chains are attached to certain asparagine side chains. ER chaperones help the chain fold.

**Step 3: delivery.** Membrane-wrapped packages carry the finished protein onward until it reaches the melanosome, where it makes pigment.

#### What modification means

A **modification** is a chemical change made *after* the chain exists: cutting the chain, attaching sugars, or attaching a phosphate group to a side chain bearing a hydroxyl (Ser, Thr, Tyr). Adding or removing phosphate can switch a protein on or off by changing local charge and shape.

**Boundary.** Not all proteins have a signal sequence. Many stay in the cytoplasm, and others carry different labels, such as one that sends proteins into the nucleus.

---

### Contrasting Cases

| Case | Where is the change? | Effect on fold stability | Effect on destination | Cool skin (~30 °C) | Warm skin (~38 °C) | Predicted look |
| --- | --- | --- | --- | --- | --- | --- |
| Swap A: Leu→Arg | Core | Strongly lowered | Normal | Mostly works | Mostly fails | Siamese-like: dark cool extremities |
| Swap B: Lys→Arg | Surface, same charge | About unchanged | Normal | Works | Works | Normal coat |
| Swap in signal sequence (oily→charged) | Address label | Fold fine | Mis-sent, never reaches melanosome | Enzyme present but in the wrong place | Same | Pale everywhere |
| Surface swap *in the active-site pocket* (boundary case) | Surface, but part of the pocket | Fold fine | Normal | Fold holds but substrate no longer binds | Same | Pale everywhere |
| **Non-example:** "cold rewrote the DNA" | None, since DNA is unchanged | N/A | N/A | N/A | N/A | Not a mechanism; same gene, different local conditions |

Two cases stand out. "Surface" does not mean "safe": position matters relative to function. A *folding* problem (temperature-dependent) and an *address* problem (condition-independent) both reduce pigment, but they predict different patterns.

---

### Exit Check (Unassisted Production)

> [!question] Q1 · Mechanism recall  
> (a) Name the three gates a protein must pass. (b) State one thing a chaperone does and one thing it cannot do.

> [!check]- Answer & Why  
> (a) Sequence favors the right fold, the fold stays folded under local conditions, and the protein is modified and delivered to the right compartment. (b) A chaperone binds exposed oily patches or encloses the chain, giving it protected, repeated chances to fold using ATP. It cannot change which shape the sequence favors. The sequence still sets the fold, and the chaperone only keeps the chain from wrong sticking and clumping.

> [!question] Q2 · Discrimination (codon tracing)  
> mRNA: `5'-AUG GUG CUC GAC AAG GCC UAA-3'`. Assume codons 2–3 are in the core and codons 4–5 are on the surface. For each change, translate the affected codon, name the chemical change, and predict behavior at 30 °C and 38 °C: (a) codon 3 CUC→CGC; (b) codon 4 GAC→GAA; (c) codon 5 AAG→AAU.

> [!check]- Answer & Why  
> The chain is Met–Val–Leu–Asp–Lys–Ala. (a) CGC is Arg: Leu→Arg puts a charge in the core, so the prediction is near normal when cool and poor when warm. (b) GAA is Glu: Asp→Glu is negative to negative on the surface, so near normal at both temperatures. (c) AAU is Asn: Lys→Asn on the surface loses the positive charge but stays polar and water-friendly. It is probably mild, unless that Lys pairs with a nearby charge or sits in the pocket, so this is a **hypothesis** to test with a controlled activity assay. The stop codon is unchanged in all three.

> [!question] Q3 · Novel transfer (conditions)  
> Two cats carry the same Siamese-type tyrosinase gene. One lives in a 24 °C apartment and the other in an unheated winter barn. Predict how their dark regions compare. What gene will their kittens inherit?

> [!check]- Answer & Why  
> The barn cat's skin is cooler over a larger area, so more of its enzyme stays folded and active, giving darker and larger dark regions. The apartment cat has paler, smaller points. Fur color is set as hair grows, so changes show only in new growth. Both cats carry the *same* DNA, so their kittens inherit the same gene. The temperature-driven coat difference is not passed on, which is the refutation of the Lamarckian reading.

> [!question] Q4 · Novel transfer (destination)  
> A change swaps an oily residue in tyrosinase's signal sequence for a charged one. Purified enzyme from this cat, tested in a tube at 30 °C, shows normal activity. Yet the cat's coat is pale everywhere. Explain.

> [!check]- Answer & Why  
> The enzyme itself folds and works, so the tube assay is normal. In the cell, however, the damaged address label means the ribosome is not docked on the ER and the protein never reaches the melanosome where pigment is built. The enzyme is fine but in the wrong place, so no pigment is made at any temperature. This is a destination-gate failure, not a conditions-gate failure.

> [!question] Q5 · Spiral link (Proteins and Enzymes: Shape Does the Work)  
> Swap A is on the far side of the protein from the active site, and no active-site residue is changed. Use shape–function reasoning to explain why activity still drops at 38 °C.

> [!check]- Answer & Why  
> The active site is a pocket whose exact shape and charge arrangement come from the *whole* fold, not just its own residues. A weakened core lets the structure distort or unfold more often at higher temperature. When the pocket loses its shape, it stops binding the substrate by complementary shape and charge, even though its own residues are unchanged. At 30 °C more molecules keep the fold, so more pockets stay intact.

---

### Retention Anchors

**Lean primitives**

- Residue: one amino acid within a chain.
- Fold: oily residues pack into the core, and charged or polar residues face the water.
- Chaperone: a helper that shields exposed oily patches and allows retries, using ATP.
- Working molecules: $A = N \times f \times k$.
- Modification: a chemical change after the chain exists (cut, sugars, phosphate).
- Signal sequence: a short address label that is part of the chain.

**Causal edges**

- Sequence → fold, via the hydrophobic effect and weak interactions.
- Many weak interactions → thin stability margin → heat lowers $f$.
- Lower $f$ → fewer working molecules → less pigment.
- Core change (oily→charged or polar) → lower stability, so condition-sensitive.
- Surface change that keeps charge → small effect.
- Damaged address label → protein in the wrong place → no function at any temperature.

**Refuted misconceptions**

- "A sequence works the same under all conditions": refuted by the cat's cool-dark and warm-pale coat from one gene.
- "Any single amino-acid change destroys function": refuted by the surface Lys→Arg swap.
- "Cold rewrites the gene": refuted because the DNA is unchanged and the effect is not inherited.

**Boundary:** severity judged by hand from sequence is a hypothesis, not a fact, and is tested by a controlled comparison.

**Next:** ch05.it01 asks where one-letter changes in DNA come from: errors, damage, and repair.
