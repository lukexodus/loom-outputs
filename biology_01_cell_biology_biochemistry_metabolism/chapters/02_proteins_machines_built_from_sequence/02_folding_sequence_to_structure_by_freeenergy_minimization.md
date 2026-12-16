## Folding: Sequence to Structure by Free-Energy Minimization

### Advance Organizer

A protein is built as a **linear chain**, but it usually works as a **3D shape**. This unit explains how one becomes the other. No sculptor is needed: the chain and its surrounding water settle toward the arrangement with the lowest free energy (G). The next unit uses the folded surface to explain how proteins recognize other molecules.

**Three refreshers**

- **Polypeptide chain:** amino acids share a backbone, differ in their side chains (R groups), and are joined by covalent peptide bonds in a set order from the N end to the C end.
- **Hydrophobic effect:** nonpolar surfaces force nearby water into ordered cages, so clustering those surfaces frees water and raises total entropy.
- **ΔG ledger:** $\Delta G = \Delta H - T\Delta S$, and a negative ΔG gives the favored direction but says nothing about speed.

**New words for this unit**

| Term | Plain meaning |
| --- | --- |
| Residue | One amino acid unit inside a chain |
| Conformation | A 3D shape reached by rotating single bonds, with no covalent bond broken |
| Fold | The compact conformation the chain settles into |
| Native state | The working, folded form |
| Denaturation | Loss of the fold |

**The residues named below**

| Behavior | Residues | Symbol |
| --- | --- | --- |
| Nonpolar | Ala, Val, Leu, Ile, Phe | ● |
| Polar, uncharged | Ser, Thr, Asn, Gln | ○ |
| Positive at pH 7 | Lys, Arg | ○ (+) |
| Negative at pH 7 | Asp, Glu | ○ (−) |
| Special backbone behavior | Gly, Pro | explained below |

> [!question] Entry Prediction  
> A chain with a mix of oily and water-loving side chains is placed in water, and it folds. Later you boil it. Commit to answers before reading on:
>
> 1. Which side chains end up inside?
> 2. What breaks on boiling?
> 3. Does the chain need an outside mold to find its shape?

> [!check]- Answer & Why
>
> 1. Mostly the **nonpolar** ones, because hiding them from water frees caged water molecules.
> 2. Mostly **weak non-covalent contacts**. The peptide bonds stay intact, because they are far stronger.
> 3. Usually **no**. For many proteins the sequence in water is enough. The rest of the unit shows the evidence.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete chain collapses

Picture 12 beads on a string in water. Orange beads are oily and blue beads are water-loving. The string can bend, but it cannot be cut or reordered.

**Figure 1: Hydrophobic collapse (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 220" role="img" width="100%">  
<title>Hydrophobic collapse (svg_diagram)</title>  
<rect width="540" height="220" fill="`#ffffff`" />  
<polyline points="25,90 47,130 69,90 91,130 113,90 135,130 157,90 179,130 201,90 223,130 245,90 267,130" fill="none" stroke="`#374151`" stroke-width="2" />  
<g fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2"><circle cx="25" cy="90" r="11" /><circle cx="69" cy="90" r="11" /><circle cx="91" cy="130" r="11" /><circle cx="135" cy="130" r="11" /><circle cx="157" cy="90" r="11" /><circle cx="201" cy="90" r="11" /><circle cx="223" cy="130" r="11" /><circle cx="267" cy="130" r="11" /></g>  
<g fill="`#f59e0b`" stroke="`#92400e`" stroke-width="2"><circle cx="47" cy="130" r="11" /><circle cx="113" cy="90" r="11" /><circle cx="179" cy="130" r="11" /><circle cx="245" cy="90" r="11" /></g>  
<line x1="290" y1="110" x2="355" y2="110" stroke="`#111827`" stroke-width="3" />  
<polygon points="355,103 370,110 355,117" fill="`#111827`" />  
<polyline points="403,70 432,95 450,50 497,70 466,95 512,112 496,155 466,128 450,172 404,155 432,128 388,112" fill="none" stroke="`#374151`" stroke-width="2" />  
<g fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2"><circle cx="403" cy="70" r="11" /><circle cx="450" cy="50" r="11" /><circle cx="497" cy="70" r="11" /><circle cx="512" cy="112" r="11" /><circle cx="496" cy="155" r="11" /><circle cx="450" cy="172" r="11" /><circle cx="404" cy="155" r="11" /><circle cx="388" cy="112" r="11" /></g>  
<g fill="`#f59e0b`" stroke="`#92400e`" stroke-width="2"><circle cx="432" cy="95" r="11" /><circle cx="466" cy="95" r="11" /><circle cx="466" cy="128" r="11" /><circle cx="432" cy="128" r="11" /></g>  
<text x="145" y="200" text-anchor="middle" font-size="14" fill="`#111827`">Unfolded: oily beads meet water</text>  
<text x="450" y="200" text-anchor="middle" font-size="14" fill="`#111827`">Folded: oily beads inside</text>  
</svg>

This inward clustering is **hydrophobic collapse**. It resembles micelle formation, with one difference: the oily parts here are tied into a single chain, so the chain must bend to bring them together.

#### Step 2: Keep the ledger

Collapse is not free. A loose chain can take an enormous number of conformations, while a folded chain takes very few. Losing those arrangements lowers entropy and opposes folding.

The numbers below are **invented for illustration**, for a protein of about 100 residues. A negative value favors folding.

| Entry | ΔG contribution (kJ/mol) |
| --- | --- |
| Water freed from nonpolar side chains | −300 |
| Tight packing (London dispersion forces) | −170 |
| Hydrogen bonds and ion pairs, net | −70 |
| Chain loses conformations | +500 |
| **Total** | **−40** |

An **ion pair** is a positive and a negative side chain held together by Coulomb attraction. Hydrogen bonds count only as a net value because the unfolded chain was already hydrogen-bonded to water.

#### Step 3: The invariant rule

> **A chain in water tends toward the conformations that give the lowest G for chain plus water.** The winner is a small difference between large favorable and unfavorable terms.

#### Step 4: Why helices and sheets appear

Every ordinary residue's backbone has an N–H (hydrogen-bond donor) and a C=O (acceptor). Collapse drags stretches of backbone into the oily interior, away from water. A polar group stranded there with no partner is costly. Two repeating shapes let the backbone **partner with itself**. These are called **secondary structure**.

| Feature | α-helix | β-sheet |
| --- | --- | --- |
| Shape | Coil, 3.6 residues per turn | Stretched strands lying side by side |
| Backbone H-bonds | C=O of residue $i$ to N–H of residue $i+4$ | Between neighboring strands |
| Partners in the sequence | Close together | Can be far apart |
| Side chains | Point outward from the coil | Alternate above and below the sheet |
| Buried-face clue | Nonpolar every 3 or 4 residues | Nonpolar every 2nd residue |

The **tertiary fold** is the packing of these helices, strands, and the connecting loops into one 3D shape.

Two residues change the odds. **Pro** has a side chain that loops back onto its own backbone nitrogen, leaving no N–H and little freedom, so it disrupts the middle of a helix. **Gly** has only H as its side chain, so it is very flexible and common in turns.

#### Worked Example 1: Read a sequence pattern

Sequence (N to C): Leu–Lys–Glu–Leu–Leu–Ser–Lys–Leu, in a water-soluble protein.

1. **Classify each residue:** ● ○ ○ ● ● ○ ○ ●. Burial depends on side-chain behavior, so this comes first.
2. **Find the spacing:** nonpolar residues sit at positions 1, 4, 5, 8. The gaps are 3, 1, 3.
3. **Test a helix:** each residue turns 100° around the axis (360° ÷ 3.6). Positions 1, 4, 5, 8 land at 0°, 300°, 40°, 340°, all on one side.

**Figure 2: Helix viewed down its axis (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 340" role="img" width="340">  
<title>Helical wheel (svg_diagram)</title>  
<rect width="340" height="340" fill="`#ffffff`" />  
<polyline points="170,70 268,187 136,264 83,120 234,93 234,247 83,220 136,76" fill="none" stroke="`#9ca3af`" stroke-width="1.5" />  
<line x1="35" y1="152" x2="305" y2="152" stroke="`#6b7280`" stroke-width="1.5" stroke-dasharray="6 5" />  
<g fill="`#f59e0b`" stroke="`#92400e`" stroke-width="2"><circle cx="170" cy="70" r="16" /><circle cx="83" cy="120" r="16" /><circle cx="234" cy="93" r="16" /><circle cx="136" cy="76" r="16" /></g>  
<g fill="`#bfdbfe`" stroke="`#1d4ed8`" stroke-width="2"><circle cx="268" cy="187" r="16" /><circle cx="136" cy="264" r="16" /><circle cx="234" cy="247" r="16" /><circle cx="83" cy="220" r="16" /></g>  
<g font-size="14" text-anchor="middle" fill="`#111827`"><text x="170" y="75">1</text><text x="268" y="192">2</text><text x="136" y="269">3</text><text x="83" y="125">4</text><text x="234" y="98">5</text><text x="234" y="252">6</text><text x="83" y="225">7</text><text x="136" y="81">8</text><text x="170" y="32">Nonpolar face (packs inward)</text><text x="170" y="315">Polar face (meets water)</text></g>  
</svg>

4. **Conclude:** a helix is plausible, with one oily face against the core and one polar face toward water. Such a two-faced helix is called **amphipathic**, the same split personality as an amphiphile.
5. **State the limit:** the pattern makes this structure *plausible*, not certain. Contacts with the rest of the chain also matter.

#### Faded Example 1

> [!question] Your turn  
> Sequence: Ser–Val–Thr–Ile–Ser–Phe.  
> Step 1 is done: ○ ● ○ ● ○ ●.  
> Complete step 2 (spacing), step 3 (which secondary structure), and step 4 (which residues are buried).

> [!check]- Answer & Why  
> **Spacing:** nonpolar at positions 2, 4, 6, so every 2nd residue.  
> **Structure:** a β-strand is plausible, because side chains in a strand alternate between its two sides.  
> **Burial:** Val, Ile, Phe face the core and Ser, Thr, Ser face water. The strand still needs a neighboring strand to satisfy its backbone hydrogen bonds.

---

### First-Principles Mechanism & Misconceptions

#### Stability is a tug-of-war between two states

For many small proteins, a useful simplification has just two states in dynamic equilibrium:

$$
\text{Unfolded (U)} \rightleftharpoons \text{Folded (F)}, \qquad K = \frac{[F]}{[U]}
$$

At equilibrium ΔG = 0 and Q = K, so the plug-in rule gives $\Delta G^\circ = -RT\ln K$. At 37 °C, **every −5.9 kJ/mol multiplies K by 10**. The fraction folded is $K/(1+K)$.

A total of −40 kJ/mol gives $K \approx 5 \times 10^6$, or about one unfolded molecule in five million.

The **native state** is **marginally stable**, typically by only tens of kJ/mol, which is less than a single covalent bond. It is also not one frozen shape. It is an **ensemble**: a crowd of very similar conformations that jiggle with thermal motion.

#### Worked Example 2: Swap a buried Leu for Asp

Asp is negative at pH 7. Assume the swap costs +25 kJ/mol (illustrative).

1. **What changes?** In water (unfolded), Asp is comfortable. In the oily core (folded), its charge loses its water partners. The folded state is penalized far more than the unfolded one.
2. **Update the ledger:** add +25 to ΔG of folding.
3. **Convert to populations:**

| Protein | Before | After | Folded after swap |
| --- | --- | --- | --- |
| Sturdy | −40 | −15 | about 99.7% |
| Fragile | −20 | +5 | about 13% |

4. **Interpret:** the same swap barely dents one protein and wrecks the other. The outcome depends on the **starting margin**.

#### Faded Example 2

> [!question] Your turn  
> A protein has ΔG of folding = −30 kJ/mol at 37 °C. A buried Phe is swapped for Lys, costing +22 kJ/mol.  
> Find the new ΔG, estimate K, and give the fraction folded.

> [!check]- Answer & Why  
> New ΔG = −30 + 22 = **−8 kJ/mol**.  
> $K = 10^{8/5.9} \approx 23$.  
> Fraction folded = 23/24 ≈ **96%**.  
> Most molecules remain folded, but about 1 in 24 is now unfolded, far more than before. The protein has also lost most of its safety margin against heat or a second change.

#### Heat and pH

Take another illustrative protein with ΔH = −340 kJ/mol and ΔS = −1.00 kJ/(mol·K) for folding. Both values are net totals that include water.

| Temperature | ΔG = ΔH − TΔS (kJ/mol) | Folded |
| --- | --- | --- |
| 310 K (37 °C) | −30 | over 99.9% |
| 330 K (57 °C) | −10 | about 97% |
| 340 K (67 °C) | 0 | 50% |
| 350 K (77 °C) | +10 | about 3% |

As T rises, the $-T\Delta S$ penalty grows until it cancels ΔH. The half-unfolded point is the **melting temperature**. This table holds ΔH and ΔS constant, a simplification; in real proteins both shift with temperature, and some proteins also unfold in the cold.

**Extreme pH** works through charge. At pH 2, Asp and Glu gain a proton and become neutral, while Lys and Arg stay positive. Ion pairs are lost and the leftover positive charges repel one another.

#### Misconception 1: "Boiling breaks the protein chain"

> [!question] Predict  
> You boil a protein solution at neutral pH for 5 minutes. Is the sequence the same afterward?

> [!check]- Answer & Why  
> **Essentially yes.**  
> **Refute:** hydrolysis of a peptide bond has a very high activation barrier. At neutral pH and room temperature, its half-life is on the order of hundreds of years. Boiling speeds it up, but minutes are far too short to cut a meaningful share of ordinary peptide bonds.  
> **Repair:** heat disrupts the many weak contacts holding the *shape*. The *sequence* survives.

#### Misconception 2: "A template or helper tells the chain how to fold"

> [!question] Predict  
> Ribonuclease A (124 residues, cuts RNA) is unfolded in concentrated urea, a compound that disrupts the weak contacts. Its four **disulfide bonds** (covalent links between pairs of sulfur-containing side chains) are also opened by a second chemical. Both chemicals are then removed in air, with no cell and no helper. Does its activity return?

> [!check]- Answer & Why  
> **Yes, nearly all of it.** This is Anfinsen's classic experiment.  
> **Refute:** nothing outside the chain could have supplied the shape. There are 105 ways to pair eight sulfur sites into four links, yet the chain recovered the working set. When the links were instead re-formed while urea was still present, only about 1% of activity returned, close to the 1 in 105 expected from random pairing.  
> **Repair:** the sequence, in suitable conditions, encodes the fold. Helper proteins called **chaperones** mainly cover exposed oily patches so that unfinished chains do not stick to one another. They do not supply the blueprint.

#### Boundary conditions

- **Membrane proteins:** the surface touching lipid tails is largely **nonpolar**. A helix of about 20 nonpolar residues rises about 3 nm (0.15 nm each), enough to cross the oily core of a bilayer. Its backbone is already hydrogen-bonded within the helix.
- **Disordered proteins:** some proteins, or regions of them, have no single stable fold in their normal working conditions.
- **Aggregation:** unfolded chains can stick together through exposed nonpolar patches. Cooling then may not restore the fold, as with a cooked egg.
- **Prions:** a few proteins can hold an alternative, misfolded shape that pushes other copies into the same shape. This is an exception to "one sequence, one fold."
- **Tendencies, not laws:** some nonpolar residues sit on the surface, and some polar ones are buried with hydrogen-bond or ion-pair partners.

**Figure 3: Causal map**

```mermaid
flowchart TD
    S["Sequence: fixed by covalent bonds"] --> H["Nonpolar side chains leave water"]
    S --> B["Backbone pairs N-H with C=O: helices and sheets"]
    H --> N["Native ensemble: low G for chain plus water"]
    B --> N
    N -->|"heat, extreme pH, urea"| U["Unfolded chains, sequence intact"]
    U -->|"gentle conditions restored"| N
    U -->|"oily patches stick together"| A["Aggregate: hard to reverse"]
    U -->|"hydrolysis: very high barrier"| P["Chain cut into pieces"]
```

---

### Contrasting Cases

| Case | What changes | Covalent backbone | Lesson |
| --- | --- | --- | --- |
| Water-soluble compact protein | Nothing; it is native | Intact | Nonpolar mostly inside |
| Membrane-spanning helix | Its surroundings are lipid | Intact | Nonpolar faces **outward** |
| Protein in concentrated urea | Weak contacts are disrupted | Intact | Denaturation, often reversible |
| Cooked egg white | Unfolds, then aggregates | Essentially intact | Denaturation, practically irreversible |
| **Non-example:** protein digested into amino acids | Peptide bonds are hydrolyzed | **Broken** | This is degradation, not just denaturation |

---

### Exit Check (Unassisted Production)

Answer each from memory before opening its key.

> [!question] 1. Mechanism recall  
> A folding chain loses a great deal of conformational entropy. Explain why it can still fold spontaneously, and why the result is only marginally stable.

> [!check]- Answer & Why  
> Burying nonpolar side chains frees caged water, which raises the water's entropy. Packing, hydrogen bonds, and ion pairs also contribute. Together these slightly outweigh the chain's lost conformations. Stability is marginal because ΔG is the small remainder of large opposing terms, so a modest change to either side can flip its sign.

> [!question] 2. Discrimination  
> Which treatments denature, and which also cut the chain?  
> (a) 8 M urea at room temperature  
> (b) pH 2 at room temperature, briefly  
> (c) 6 M HCl at 110 °C for 24 hours

> [!check]- Answer & Why  
> (a) **Denatures only:** it disrupts non-covalent contacts.  
> (b) **Denatures many proteins:** charge states change, ion pairs are lost, and like charges repel. There is too little time and heat for significant hydrolysis.  
> (c) **Both:** strong acid plus prolonged high heat gets peptide bonds over their hydrolysis barrier.

> [!question] 3. Novel transfer  
> A protein contains Lys–Arg, then 22 residues that are all Leu, Ile, Val, Ala, or Phe, then Asp–Glu.  
> Predict where the 22-residue stretch sits and its likely secondary structure. Then predict the effect of changing its middle Leu to Asp.

> [!check]- Answer & Why  
> It is likely a **membrane-spanning α-helix**. The long nonpolar run suits the lipid core, the helix satisfies the backbone hydrogen bonds there, and the charged flanks suit the watery surroundings on either side.  
> Placing Asp in the middle puts a charge among lipid tails, which is very unfavorable. The helix would be less stable in the membrane and might fail to insert or settle differently. The exact outcome depends on whether the Asp can find a polar or positive partner.

> [!question] 4. Prediction with numbers  
> A water-soluble protein has ΔG of folding = −25 kJ/mol at 37 °C. A buried Val is replaced by Arg, costing +31 kJ/mol. What fraction stays folded?

> [!check]- Answer & Why  
> New ΔG = +6 kJ/mol, so $K = 10^{-6/5.9} \approx 0.1$. Fraction folded = 0.1/1.1 ≈ **9%**. The sequence is complete, but the unfolded state is now favored, because burying the charge costs more than the original margin.

> [!question] 5. Spiral link: thermal motion and barriers  
> Using barrier heights and molecular energy spread, explain why warming a protein can unfold it quickly while leaving peptide bonds intact. Does the faster rate by itself explain why the unfolded state is favored?

> [!check]- Answer & Why  
> Warming raises the share of molecules with enough energy to cross a barrier. Unfolding means disrupting weak contacts, and enough of these events occur on an observable timescale near the melting temperature. Peptide hydrolysis has its own high barrier that very few molecular encounters clear in that time.  
> **No:** rate does not set the favored state. The unfolded state is favored above the melting temperature because ΔG of folding has become positive.

---

### Retention Anchors

**Primitives**

- Sequence is covalent; shape is held mainly by non-covalent contacts (plus disulfide links in some proteins).
- Hydrophobic collapse: oily in, polar and charged out, in water.
- Helix and sheet: the backbone hydrogen-bonding to itself.
- Native state: a jiggling ensemble, stable by only tens of kJ/mol.

**Causal edges**

- Nonpolar every 3–4 residues → one-faced helix is plausible.
- Nonpolar every 2nd residue → one-faced β-strand is plausible.
- Buried nonpolar → charged: folding becomes less favorable, and the effect depends on the starting margin.
- Heat, extreme pH, or urea → ΔG of folding rises → more unfolded molecules.
- Lipid surroundings → the outer face is nonpolar.

**Refuted**

- ✗ Boiling cuts the backbone. ✓ It disrupts weak contacts.
- ✗ A template dictates the fold. ✓ The sequence usually encodes it, and chaperones mainly prevent aggregation.
