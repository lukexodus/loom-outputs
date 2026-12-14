## Dipole–Dipole Forces and Hydrogen Bonding

### Advance Organizer

**Where this fits.** Chapter 8 asks one question: *what holds separate molecules to each other, and how much heat does it take to pull them apart?* Last unit (ch08.it01) gave you **dispersion**, a flickering, temporary charge imbalance that every molecule has, larger when the electron cloud is larger and more polarizable. Before that (ch07.it05) you learned to add bond dipoles as vectors, so you can tell whether a whole molecule is polar.

**The problem this unit solves.** H₂O has 10 electrons and H₂S has 18. Dispersion says the larger cloud of H₂S should hold its molecules together *more* tightly. Yet water boils at **100 °C** and H₂S at **−60 °C**. Something besides dispersion is acting in water.

**Terms we will use, defined once:**

| Term | Meaning |
| --- | --- |
| Intramolecular / intermolecular | *Inside* one molecule (covalent bonds) / *between* separate molecules |
| Partial charge, δ⁺ and δ⁻ | A fraction of a full charge left on an atom when shared electrons sit closer to its partner |
| Permanent dipole | A molecule whose net dipole is not zero, so it has a δ⁺ end and a δ⁻ end *all the time* (dispersion dipoles are temporary) |
| Lone pair | A pair of valence electrons not shared in any bond |
| Boiling | Molecules gaining enough energy to leave their neighbours; stronger attractions mean more energy needed, so a higher boiling temperature |

**By the end you can:** (1) decide whether a molecule has permanent-dipole attractions; (2) decide whether it has a hydrogen-bond *donor* and *acceptor*; (3) count donors and acceptors to explain why water outdoes HF.

> [!question] Entry Prediction  
> Commit to an answer before reading on. H₂S (34 u, 18 electrons) is heavier than H₂O (18 u, 10 electrons), and both are bent, polar molecules. Dispersion grows with electron-cloud size. **Which should boil higher, H₂S or H₂O? By roughly how much do you expect them to differ, and what single feature of water might be responsible?** Write your guess, then open the answer.

> [!check]- Answer & Why  
> Dispersion alone predicts H₂S boils higher, since its cloud is bigger and more polarizable. Reality is reversed: water boils about **160 °C higher**. So water must have a *stronger extra attraction* that dispersion cannot supply. The feature is the hydrogen atoms bonded directly to oxygen, which the rest of this unit builds up. If you guessed "H₂O is more polar", you were partly right, since polarity helps, but polarity alone is too small an effect to explain 160 °C.

### Intuition to Formalism (Concreteness Fading)

#### Part A. Dipole–dipole attraction

**Concrete.** Three liquids of nearly equal mass, so dispersion is roughly the same:

| Liquid | Formula | Molar mass (u) | Boiling point (°C) |
| --- | --- | --- | --- |
| Butane | C₄H₁₀ | 58.1 | −1 |
| Acetone | (CH₃)₂C=O | 58.1 | 56 |

Same mass and similar size, but acetone needs about **57 °C more** heat to boil. Something other than dispersion holds acetone molecules together.

**Representational.** Butane has only C–H and C–C bonds (electronegativity difference, ΔEN, about 0.35 or less), so it is essentially nonpolar. Acetone has a C=O bond (C 2.55, O 3.44, ΔEN ≈ 0.89). The oxygen end carries δ⁻ and the carbon end δ⁺. Acetone's three groups around the carbon (O, CH₃, CH₃) are unlike, so by your symmetry rules the bond dipoles do **not** cancel. Acetone has a permanent dipole.

Two permanent dipoles can meet in two ways:

```plaintext
Attractive (unlike ends adjacent):  (δ−  δ+) ··· (δ−  δ+)
Repulsive  (like ends adjacent):    (δ−  δ+) ··· (δ+  δ−)
```

**Abstract rule.** In a liquid, molecules tumble and jostle, but arrangements with unlike ends nearer have *lower potential energy* (Coulomb: unlike charges attract), so the molecules spend more time in them. The average is a net attraction between neighbours, called **dipole–dipole attraction**. It requires a permanent net dipole, and it falls off steeply with distance, so only near neighbours feel it.

**Worked Example 1. CO₂ or SO₂: which has dipole–dipole attraction?**

1. *Count valence electrons.* CO₂: 4 + 2(6) = 16. SO₂: 6 + 2(6) = 18. *Why:* the shape depends on how many electron domains surround the centre.
2. *Count domains on the central atom.* CO₂: carbon has two double bonds, no lone pairs, so 2 domains and **linear**. SO₂: sulfur has two S=O bonds and one lone pair, so 3 domains, trigonal planar electrons, **bent** molecule.
3. *Add bond dipoles as vectors.* CO₂: two equal arrows point opposite ways, so they cancel and the net dipole is zero. SO₂: two arrows point from S toward O at an angle, so they add to a nonzero sum.
4. *Conclude.* SO₂ has dipole–dipole attraction. CO₂ has dispersion only.

**Faded Example 1.** Do CH₂Cl₂ and CCl₄. Steps 1 and 2 are given. Complete steps 3 and 4.

1. Both are tetrahedral around carbon (4 domains, no lone pairs on C).
2. C–Cl bonds are polar (C 2.55, Cl 3.16), with the arrow toward Cl.
3. *You:* decide whether the four arrows in each molecule cancel.
4. *You:* state which molecule has dipole–dipole attraction.

> [!question] Faded Example 1: your turn  
> Complete steps 3 and 4 for CH₂Cl₂ and CCl₄ before opening the answer.

> [!check]- Answer & Why  
> **CCl₄:** four identical C–Cl arrows point to the corners of a regular tetrahedron, an equal-arrow symmetric arrangement, so the vector sum is zero. It is nonpolar, with dispersion only. **CH₂Cl₂:** two H and two Cl are *unlike* substituents, so the pull toward the Cl side is not balanced by the weakly polar C–H bonds. It has a nonzero net dipole and therefore dipole–dipole attraction (plus dispersion).

#### Part B. Hydrogen bonding

**Concrete.** Two molecules with the *same formula*, C₂H₆O, and the same mass, 46.1 u:

| Liquid | Structure | Boiling point (°C) |
| --- | --- | --- |
| Dimethyl ether | CH₃–O–CH₃ | −24 |
| Ethanol | CH₃CH₂–O–H | 78 |

Both are polar (polar C–O bonds, bent at oxygen). The difference is **about 100 °C**, far more than ordinary dipole–dipole attraction explains. The one structural difference is that ethanol has a hydrogen bonded to oxygen.

**Representational.** Look at the diagram. It shows two water molecules and the attraction between them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 245" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Hydrogen bond between two water molecules: solid lines are covalent O–H bonds inside a molecule, the dotted line is the hydrogen bond between molecules</title>  
<line x1="100" y1="140" x2="180" y2="140" stroke="currentColor" stroke-width="3" />  
<line x1="100" y1="140" x2="80" y2="63" stroke="currentColor" stroke-width="3" />  
<line x1="330" y1="140" x2="379" y2="77" stroke="currentColor" stroke-width="3" />  
<line x1="330" y1="140" x2="379" y2="203" stroke="currentColor" stroke-width="3" />  
<line x1="191" y1="140" x2="300" y2="140" stroke="currentColor" stroke-width="2.5" stroke-dasharray="3 6" />  
<ellipse cx="310" cy="140" rx="11" ry="8" fill="currentColor" opacity="0.3" />  
<circle cx="100" cy="140" r="18" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="180" cy="140" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="80" cy="63" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="330" cy="140" r="18" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="379" cy="77" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="379" cy="203" r="11" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="100" y="145" text-anchor="middle" fill="currentColor">O</text>  
<text x="180" y="145" text-anchor="middle" fill="currentColor">H</text>  
<text x="80" y="68" text-anchor="middle" fill="currentColor">H</text>  
<text x="330" y="145" text-anchor="middle" fill="currentColor">O</text>  
<text x="379" y="82" text-anchor="middle" fill="currentColor">H</text>  
<text x="379" y="208" text-anchor="middle" fill="currentColor">H</text>  
<text x="180" y="120" text-anchor="middle" fill="currentColor">δ⁺</text>  
<text x="100" y="178" text-anchor="middle" fill="currentColor">δ⁻</text>  
<text x="330" y="178" text-anchor="middle" fill="currentColor">δ⁻</text>  
<text x="252" y="128" text-anchor="middle" fill="currentColor">H-bond</text>  
<text x="300" y="112" text-anchor="middle" fill="currentColor">lone pair</text>  
<text x="10" y="222" fill="currentColor" font-size="12">Solid line = covalent bond inside a molecule (about 460 kJ/mol).</text>  
<text x="10" y="238" fill="currentColor" font-size="12">Dotted line = hydrogen bond between molecules (about 20 kJ/mol). Schematic, flat.</text>  
</svg>

**Abstract rule.** A **hydrogen bond** is an attraction between

- a **donor**: a hydrogen atom covalently bonded to **N, O, or F**, and
- an **acceptor**: a **lone pair on N, O, or F** of a *neighbouring* molecule.

Two checks decide it. *Is there an H bonded directly to N, O, or F? Is there an N, O, or F lone pair available?* Dimethyl ether has the acceptor (oxygen lone pairs) but no donor, because every H is on carbon. Ethanol has both.

### First-Principles Mechanism & Misconceptions

**Why N, O, F, and why H?** Three electrostatic facts combine. Coulomb's law says force ∝ q₁q₂/r², so the attraction is large when charges are large *and* close.

1. **H is almost a bare nucleus.** Hydrogen has one electron and no inner shell. When N, O, or F pulls that electron toward itself, almost nothing shields the proton. The charge is large and concentrated.
2. **H is tiny, so the acceptor gets very close.** The H···O distance in water is about 180 pm. Because force scales as 1/r², small *r* boosts the attraction a lot.
3. **The acceptor is a concentrated δ⁻.** A lone pair on a small, high-Zeff atom like N, O, or F packs negative charge into a small space, pointing outward and not shared with any other nucleus.

```mermaid
flowchart LR
  A["N, O or F bonded to H<br/>(high ΔEN, small atom)"] --> B["Bond pulls electron<br/>density off H"]
  B --> C["H is nearly a bare nucleus:<br/>strong exposed δ+"]
  C --> D["H is tiny, so acceptor<br/>can approach very close"]
  E["Lone pair on N, O or F:<br/>concentrated δ−"] --> D
  D --> F["Large Coulomb attraction<br/>(q1·q2 / r², small r)"]
  F --> G["Hydrogen bond:<br/>roughly 10-25 kJ/mol,<br/>far below a covalent bond"]
```

**Why not C–H or S–H?** The ΔEN for C–H is 0.35 and for S–H is 0.38, so the H is barely exposed. **Why not Cl–H?** Cl has an electronegativity (3.16) close to N (3.04), but its atom is much larger, so a Cl lone pair is spread over more space and attracts δ⁺ weakly. That is why HCl (−85 °C) has no anomaly. **Direction matters too:** the bond is strongest when O–H···O is nearly in a straight line, with H directly between the two heavy atoms.

#### Misconception 1: "A hydrogen bond is a covalent bond to hydrogen"

**Predict.** When liquid water boils to steam, what separates: the O–H bonds inside molecules, or the attachments between molecules? Decide, then compare numbers.

**Refute with numbers.**

- Boiling 1.00 mol of water costs about **40.7 kJ**.
- Breaking both O–H covalent bonds in 1.00 mol H₂O would cost 2 × 463 kJ ≈ **926 kJ**.
- Steam is still H₂O. If O–H bonds had broken, you would have new substances (H₂, O₂), a chemical change, not boiling.

**Repair.** Each H stays attached to its *own* oxygen by a shared pair. The hydrogen bond is a purely electrostatic attraction *between* molecules with no shared pair, at a longer distance (about 180 pm versus 96 pm for the covalent O–H) and about **20 times weaker**.

#### Misconception 2: "Any molecule containing hydrogen can hydrogen-bond"

**Predict.** CH₄ has four hydrogens. Does it hydrogen-bond?

**Refute.** CH₄ boils at **−162 °C**, essentially a dispersion-only value. Its H atoms are bonded to carbon (ΔEN 0.35), so they are not exposed. Likewise H₂S contains H and boils at −60 °C.

**Repair.** The H must be **bonded to N, O, or F**. In this model C–H is never a donor. [Inference: extremely weak C–H···O contacts are detected in special cases such as chloroform, but they are far too weak to matter for boiling points, so we set them aside.]

> [!question] Check on the mechanism  
> Acetone, (CH₃)₂C=O, has an oxygen with two lone pairs and six hydrogens. Can acetone molecules hydrogen-bond *with each other*? Decide using the two-check rule.

> [!check]- Answer & Why  
> No. Acetone has acceptors (oxygen lone pairs) but **no donor**: all six H atoms are on carbon, and a C–H is never a donor. A hydrogen bond needs both a donor and an acceptor. Acetone's attraction to its own kind is dipole–dipole plus dispersion, which is why it boils at 56 °C, not near 97 °C like an alcohol of the same size.

### Counting Donors and Acceptors: Why Water Beats HF

Each hydrogen bond uses **one donor H** and **one acceptor lone pair**. In a sample of *N* molecules, with *D* donor hydrogens and *A* acceptor lone pairs per molecule, there are *D·N* donors and *A·N* acceptors. The number of bonds cannot exceed the smaller supply:

$$
\text{maximum H-bonds per molecule} = \min(D, A)
$$

(Each bond is shared by two molecules and is counted once.)

**Worked Example 2. Count for H₂O, HF, and NH₃.**

1. *H₂O.* Oxygen has 6 valence electrons: two used in bonds, four left as 2 lone pairs. **D = 2, A = 2, min = 2.** Every donor H and every lone pair finds a partner.
2. *HF.* Fluorine has 7 valence electrons: one used in the bond, six left as 3 lone pairs. **D = 1, A = 3, min = 1.** Two of the three lone pairs on each F have no H to receive.
3. *NH₃.* Nitrogen has 5 valence electrons: three used in bonds, two left as 1 lone pair. **D = 3, A = 1, min = 1.** Two of the three N–H hydrogens have no lone pair to reach.

| Molecule | Donors D | Acceptors A | Max H-bonds per molecule | Boiling point (°C) |
| --- | --- | --- | --- | --- |
| H₂O | 2 | 2 | **2** | 100 |
| HF | 1 | 3 | 1 | 20 |
| NH₃ | 3 | 1 | 1 | −33 |

**Reading the result.** HF's F–H bond is the *most* polar (ΔEN 1.78 versus 1.24 for O–H), and each F–H···F bond is comparable in strength to a water bond. Yet HF is limited by donors, with only one per molecule, so it forms chains. NH₃ is limited by acceptors. Water is balanced, so up to twice as many bonds are formed per molecule and a three-dimensional network results. The counts are maxima. In real liquids bonds constantly break and re-form, and molecular size and shape also matter (later units).

**Faded Example 2.** Count for methanol, CH₃OH. Step 1 is given.

1. Oxygen is bonded to one C and one H, so it has 2 lone pairs.
2. *You:* count D (only H atoms on N, O, or F count).
3. *You:* count A, and state min(D, A).

> [!question] Faded Example 2: your turn  
> Finish steps 2 and 3 for CH₃OH. Then predict whether its liquid has H-bonds as extensive as water's.

> [!check]- Answer & Why  
> D = **1**, because only the O–H hydrogen counts and the three C–H hydrogens do not. A = **2** (the two lone pairs on O). min(D, A) = **1**. Methanol hydrogen-bonds, but with one bond per molecule it forms chains, not water's fuller network. Its boiling point (65 °C) is far above same-mass nonpolar molecules but below water's.

#### Resolving the opening puzzle: H₂O versus H₂S

| Factor | H₂S | H₂O | Favours |
| --- | --- | --- | --- |
| Dispersion (18 vs 10 electrons) | larger | smaller | H₂S |
| Dipole–dipole | smaller | larger | H₂O (modestly) |
| N/O/F–H donor and acceptor? | no (S–H, ΔEN 0.38; S is large) | **yes** (D = 2, A = 2) | **H₂O** |
| Energy to vaporize 1 mol | about 19 kJ | **40.7 kJ** | H₂O |

The hydrogen bonds supply an attraction that outweighs H₂S's dispersion advantage, so water needs more energy to separate and a higher temperature to boil.

**Group trend in boiling points (°C, approximate):**

| Group 14 |  | Group 15 |  | Group 16 |  | Group 17 |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CH₄ | −162 | NH₃ | **−33** | H₂O | **100** | HF | **20** |
| SiH₄ | −112 | PH₃ | −88 | H₂S | −60 | HCl | −85 |
| GeH₄ | −89 | AsH₃ | −62 | H₂Se | −41 | HBr | −67 |
| SnH₄ | −52 | SbH₃ | −17 | H₂Te | −2 | HI | −35 |

Going down any column, boiling points rise as electron clouds grow (dispersion). Only NH₃, H₂O, and HF break the pattern, and they are the three hydrogen-bonding hydrides. Group 14 (carbon, no N/O/F–H) follows dispersion all the way up.

### Contrasting Cases

| Species | Molar mass (u) | Net dipole? | N/O/F–H donor? | N/O/F lone-pair acceptor? | Strongest attraction | Boiling point (°C) |
| --- | --- | --- | --- | --- | --- | --- |
| Butane, C₄H₁₀ | 58.1 | No | No | No | Dispersion only | −1 |
| Acetone, (CH₃)₂CO | 58.1 | Yes | **No** (all H on C) | Yes (O) | Dipole–dipole | 56 |
| Propan-1-ol, C₃H₇OH | 60.1 | Yes | **Yes** (O–H) | Yes (O) | **Hydrogen bonding** | 97 |
| Dimethyl ether, CH₃OCH₃ | 46.1 | Yes | No | Yes | Dipole–dipole | −24 |
| Ethanol, C₂H₅OH | 46.1 | Yes | **Yes** | Yes | **Hydrogen bonding** | 78 |
| Chloroform, CHCl₃ (**non-example**) | 119.4 | Yes | **No** (C–H) | No (Cl is not an acceptor in this model) | Dipole–dipole | 61 |

**What to notice.**

- Rows 1–3 hold mass nearly constant, so the boiling-point ladder (−1, 56, 97 °C) isolates what each added feature contributes: a permanent dipole, then a donor plus acceptor.
- Rows 4–5 have the *same formula*. Moving one H from carbon to oxygen turns a donor on and adds about 100 °C.
- The **non-example** (chloroform) contains hydrogen and is polar, but its H is on carbon. Containing H, being polar, and having lone pairs are all *insufficient* alone. The N/O/F–H donor is the deciding feature.
- Acetone has a lone-pair acceptor yet no donor, so a molecule needs **both** to hydrogen-bond with its own kind.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a hydrogen attached to oxygen attracts a neighbouring molecule's lone pair strongly, but a hydrogen attached to carbon does not. Use the three electrostatic ingredients and Coulomb's law. Then state why the hydrogen bond is much weaker than the O–H covalent bond.

> [!check]- Answer & Why  
> (i) O pulls the one electron off H (ΔEN 1.24 versus 0.35 for C–H), leaving a nearly unshielded proton with concentrated δ⁺. (ii) H is tiny, so the acceptor can approach to a small distance *r*, and force ∝ q₁q₂/r² grows rapidly as *r* shrinks. (iii) The acceptor lone pair on a small N, O, or F is a concentrated δ⁻. C–H fails at (i), because its H stays shielded and weakly charged. The hydrogen bond is weaker than the covalent bond because the covalent bond shares an electron pair between two nuclei at short range (about 96 pm), while the hydrogen bond is only an electrostatic attraction at longer range (about 180 pm) with partial charges, about 20 versus about 460 kJ/mol.

> [!question] 2. Discrimination  
> For each species, state whether its own molecules can hydrogen-bond with each other, and name the strongest attraction between its molecules: **(a)** CH₃NH₂ **(b)** H₂C=O (formaldehyde) **(c)** CHCl₃ **(d)** CF₄

> [!check]- Answer & Why  
> **(a)** Yes. Donors: two N–H (D = 2). Acceptor: N lone pair (A = 1), so min = 1. Hydrogen bonding. **(b)** No. It has O lone pairs but both H are on C (no donor). It is polar (C=O, planar but unlike substituents), so dipole–dipole. **(c)** No. Its H is on C, so no donor, but it is polar (tetrahedral with unlike substituents), so dipole–dipole. **(d)** No. It has F lone pairs but **no H at all**, so no donor. It is tetrahedral with identical C–F dipoles that cancel, so it is nonpolar and has dispersion only. The F in CF₄ shows that having N/O/F is not enough without an H on it.

> [!question] 3. Novel transfer (stoichiometry plus counting)  
> Ammonia is made by N₂ + 3 H₂ → 2 NH₃. **(a)** Verify the equation is balanced. **(b)** From 3.00 g H₂ with excess N₂, calculate the mass of NH₃ formed. Show the chain mass H₂ → mol H₂ → mol NH₃ → mass NH₃. **(c)** How many N–H hydrogens (potential donors) and how many N lone pairs (potential acceptors) are in that NH₃? Which supply limits the number of hydrogen bonds? Use M(H) = 1.008 and M(N) = 14.007 g/mol.

> [!check]- Answer & Why  
> **(a)** N: 2 = 2. H: 3 × 2 = 6 = 2 × 3. ✓ Balanced.  
> **(b)** M(H₂) = 2.016 g/mol; M(NH₃) = 14.007 + 3(1.008) = 17.031 g/mol.  
> mol H₂ = 3.00 g ÷ 2.016 g/mol = 1.4881 mol.  
> mol NH₃ = 1.4881 mol H₂ × (2 mol NH₃ / 3 mol H₂) = 0.99206 mol. *The coefficients are mole ratios, not mass ratios, so the conversion goes through moles.*  
> mass NH₃ = 0.99206 mol × 17.031 g/mol = 16.896 g → **16.9 g** (rounded once, to 3 significant figures).  
> *Check:* N₂ needed = 1.4881 ÷ 3 = 0.49603 mol × 28.014 = 13.9 g, and 3.00 g + 13.9 g = 16.9 g. ✓ Mass is conserved.  
> **(c)** Molecules = 0.99206 × 6.022 × 10²³ = 5.97 × 10²³. Donor hydrogens = 3 × 5.97 × 10²³ = **1.79 × 10²⁴**. Lone pairs = **5.97 × 10²³**. The lone pairs are the scarcer supply, so they limit the network to at most about one hydrogen bond per molecule (min(D, A) = 1). About two-thirds of the N–H hydrogens have no lone pair to reach, which is why NH₃ boils (−33 °C) so far below water.

> [!question] 4. Spiral link (dispersion, ch08.it01)  
> Using the hydride table, explain why boiling points rise smoothly from CH₄ to SnH₄. Then say what a dispersion-only trend would predict for NH₃ relative to PH₃ (−88 °C), and what the actual value tells you.

> [!check]- Answer & Why  
> From CH₄ to SnH₄ the electron count and cloud size grow, so polarizability and dispersion grow. None of these molecules has a permanent dipole or an N/O/F–H, so dispersion is the only trend-setting force. Extending that trend upward, NH₃ (the smallest, fewest electrons) should boil *below* PH₃, at less than −88 °C. The actual −33 °C is more than 55 °C higher, which measures the extra attraction from hydrogen bonding.

> [!question] 5. Spiral link (bond polarity, ch07.it01)  
> Rank the bonds C–H, N–H, O–H, and F–H by electronegativity difference (C 2.55, N 3.04, O 3.44, F 3.98, H 2.20). Which leaves H most exposed? Does any of them make HF a pair of separate ions in liquid HF?

> [!check]- Answer & Why  
> ΔEN: C–H 0.35 < N–H 0.84 < O–H 1.24 < F–H 1.78. F–H leaves H the most exposed. Even 1.78 is a **polar covalent** bond, not a full electron transfer. HF is still a molecule with a shared pair and partial charges, and the hydrogen bond is an attraction *between* such molecules. Only the nonpolar-to-polar-to-ionic continuum's far end, with much larger differences, gives separate ions.

### Retention Anchors

**Lean primitives**

- **Dipole–dipole attraction:** a permanent net dipole (δ⁺ and δ⁻ ends) lines up unlike ends near each other, lowering potential energy on average. Needs a net dipole; short range.
- **Hydrogen bond:** donor (H on **N, O, or F**) plus acceptor (**lone pair on N, O, or F** of a neighbour). Strength roughly 10–25 kJ/mol versus about 460 kJ/mol for O–H.
- **Counting:** each bond uses one donor H and one lone pair, so the maximum is min(D, A) per molecule. H₂O: 2, 2 → **2**. HF: 1, 3 → 1. NH₃: 3, 1 → 1.

**Causal edges**

- High ΔEN on a small atom → H nearly bare → strong δ⁺, plus a concentrated lone pair → small *r* → large q₁q₂/r² → hydrogen bond.
- Stronger intermolecular attraction → more energy to separate molecules → higher boiling point.
- Water outdoes HF because water's supply of donors and acceptors is balanced (2, 2), while HF wastes two of its three lone pairs.
- Dispersion still acts in every molecule, but N/O/F–H hydrides add a large extra term that breaks the size trend.

**Refuted misconceptions**

- ✗ "A hydrogen bond is a covalent bond to H." ✓ It is an *intermolecular* electrostatic attraction, about 20 times weaker, with O–H bonds staying intact when water boils (40.7 kJ versus about 926 kJ per mole).
- ✗ "Any molecule with H can hydrogen-bond." ✓ The H must sit on **N, O, or F**. C–H and S–H never qualify (CH₄: −162 °C; H₂S: −60 °C), and a molecule needs both a donor and an acceptor.

**Boundary conditions**

- Hydrogen bonds are far weaker than covalent bonds, and in a liquid they constantly break and re-form.
- The donor–acceptor count is a *maximum*; molecular size and shape also affect attraction (developed in later units).
- Only N, O, and F qualify in this model, because the atom must be both highly electronegative and small. Cl is similar in electronegativity but too large.

**Next:** ch08.it03 adds one more type of attraction and shows how to compare all the forces to predict properties.
