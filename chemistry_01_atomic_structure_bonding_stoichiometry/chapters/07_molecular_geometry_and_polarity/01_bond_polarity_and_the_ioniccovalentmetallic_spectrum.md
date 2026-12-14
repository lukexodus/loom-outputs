## Bond Polarity and the Ionic–Covalent–Metallic Spectrum

### Advance Organizer

**Where this fits.** Chapter 7 is about predicting the shape of whole molecules and, later, the forces between them. A molecule's behavior is built from its individual bonds, so before anything else you need a verdict on each bond. Given any two atoms, you should be able to say what kind of bond they form, which end is slightly negative, and how that bond ranks against others.

**Quick refreshers (the three ideas this unit connects):**

- **Electronegativity (ch05.it05):** the relative pull an atom has on electrons it shares, highest toward the upper right of the table (fluorine) and lowest toward the lower left (cesium).
- **Ionic bonding (ch06.it02):** a metal's electrons end up on a nonmetal, and the resulting ions are held in an alternating lattice by Coulomb attraction.
- **Covalent bonding (ch06.it04):** two nuclei both attract a shared electron pair, and that sharing lowers the energy of the system.

**The gap this unit closes.** "Ionic" says electrons are transferred and "covalent" says they are shared, but real bonds do not always fit one box. Metals such as sodium fit neither box.

**New ideas (three):**

1. **Bond dipole:** a bond whose shared pair sits off-center, marked with δ⁺/δ⁻ and an arrow.
2. **The continuum:** nonpolar covalent → polar covalent → ionic is one dial, not three separate bond types.
3. **Metallic bonding:** valence electrons shared among many nuclei at once.

> [!question] Entry Prediction  
> In Cl₂ two identical atoms share a pair. In HCl a hydrogen atom and a chlorine atom share a pair, and chlorine is the more electronegative atom. Commit to answers before reading on:  
> (a) Is the shared pair centered between H and Cl?  
> (b) Does either atom end up with a slight charge? If so, which atom and what sign?  
> (c) Is HCl better called "covalent" or "ionic"?

> [!check]- Answer & Why  
> (a) No. Chlorine pulls harder, so the pair is shifted toward Cl. (b) Cl gets a slight negative charge and H a slight positive one, because the pair's negative charge sits mostly near Cl. (c) Neither label fits perfectly: HCl is *polar covalent*, a point between the extremes. The rest of the unit makes each of these answers precise.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a knot on a tug-of-war rope

Picture two people pulling on a rope with a knot in the middle. The knot stands for the shared electron pair.

- **Equal pullers:** the knot stays in the center. This is Cl–Cl.
- **One person stronger:** the knot slides toward the stronger puller but is still on the rope, so both people still hold it. This is H–Cl.
- **One person overwhelmingly stronger:** the knot ends up in that person's hands. This is Na–Cl.

Nothing switches from "sharing" to "transfer" at a particular strength. The knot just moves further as the mismatch grows.

#### Representational: the pair's position and a table of pulls

(svg_diagram) Position of the bonding pair as the electronegativity difference grows:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 200" role="img" aria-label="(svg_diagram) Shared-pair position in Cl–Cl, H–Cl and Na–Cl" width="100%">  
<title>(svg_diagram) Where the bonding pair sits as the electronegativity difference grows</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor" stroke="currentColor" stroke-width="1.5">  
<circle cx="70" cy="70" r="36" fill="none" /><circle cx="150" cy="70" r="36" fill="none" />  
<ellipse cx="110" cy="70" rx="30" ry="14" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="70" y="75" text-anchor="middle" stroke="none">Cl</text><text x="150" y="75" text-anchor="middle" stroke="none">Cl</text>  
<text x="110" y="135" text-anchor="middle" stroke="none">Cl–Cl, ΔEN = 0</text>  
<text x="110" y="153" text-anchor="middle" stroke="none">pair centered</text>  
<circle cx="270" cy="70" r="22" fill="none" /><circle cx="350" cy="70" r="36" fill="none" />  
<ellipse cx="322" cy="70" rx="34" ry="14" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="270" y="75" text-anchor="middle" stroke="none">H</text><text x="350" y="75" text-anchor="middle" stroke="none">Cl</text>  
<text x="270" y="35" text-anchor="middle" stroke="none">δ⁺</text><text x="350" y="25" text-anchor="middle" stroke="none">δ⁻</text>  
<line x1="270" y1="112" x2="350" y2="112" marker-end="url(#ah)" />  
<text x="310" y="135" text-anchor="middle" stroke="none">H–Cl, ΔEN = 0.96</text>  
<text x="310" y="153" text-anchor="middle" stroke="none">pair shifted toward Cl</text>  
<circle cx="490" cy="70" r="16" fill="none" /><circle cx="575" cy="70" r="40" fill="none" />  
<ellipse cx="578" cy="70" rx="30" ry="26" fill="currentColor" fill-opacity="0.3" stroke="none" />  
<text x="490" y="75" text-anchor="middle" stroke="none">Na⁺</text><text x="575" y="75" text-anchor="middle" stroke="none">Cl⁻</text>  
<text x="532" y="135" text-anchor="middle" stroke="none">Na–Cl, ΔEN = 2.23</text>  
<text x="532" y="153" text-anchor="middle" stroke="none">pair almost entirely on Cl</text>  
</g>  
</svg>

**Reference values** (Pauling scale, a relative scale with no units; use this table for every problem in this unit):

| Atom | EN | Atom | EN | Atom | EN |
| --- | --- | --- | --- | --- | --- |
| Cs | 0.79 | Be | 1.57 | N | 3.04 |
| K | 0.82 | Al | 1.61 | Br | 2.96 |
| Na | 0.93 | Si | 1.90 | Cl | 3.16 |
| Li | 0.98 | P | 2.19 | O | 3.44 |
| Mg | 1.31 | H | 2.20 | F | 3.98 |
|  |  | C | 2.55 | S | 2.58 |

#### Abstract: the invariant rule

Define the **electronegativity difference** of a bond:

$$
\Delta\text{EN} = |\text{EN}_A - \text{EN}_B|
$$

Two new terms come with it:

- **Dipole:** "di" means two and "pole" means an end with a charge, so a dipole has two oppositely charged ends.
- **δ (lowercase delta):** "a small fraction of a full charge." δ⁻ is read "delta minus."

A **bond dipole** is drawn as an arrow with its tail (marked +) at the δ⁺ atom and its head at the δ⁻ atom, so the arrow points toward the atom the pair is pulled to. Each arrow belongs to one bond.

```mermaid
flowchart TD
  A["Two bonded atoms"] --> B{"Both metals?"}
  B -- yes --> M["Metallic: valence electrons delocalized over many nuclei"]
  B -- no --> C{"One metal, one nonmetal?"}
  C -- yes --> D{"ΔEN above about 1.7?"}
  D -- yes --> I["Ionic: nearly full transfer, lattice"]
  D -- no --> E["Polar covalent despite the metal: AlCl3, BeCl2"]
  C -- no --> F{"ΔEN below about 0.4?"}
  F -- yes --> G["Nonpolar covalent"]
  F -- no --> H["Polar covalent: mark δ+ and δ-, arrow toward δ-"]
```

*Stated default:* textbooks vary, and this unit uses 0.4 and 1.7 as the rule-of-thumb cut-offs. They are fuzzy guides to where a dial reads, not walls between kinds of bond.

#### Worked Example: classify C–O, then rank four bonds

**Task:** Classify the C–O bond, mark its δ labels, then rank C–H, C–O, O–H and Na–Cl from least to most polar.

1. **Look up EN.** C = 2.55 and O = 3.44. We need the numbers because the shift of the pair depends on how unequal the two pulls are.
2. **Subtract.** ΔEN = 3.44 − 2.55 = 0.89.
3. **Classify.** Carbon and oxygen are both nonmetals, so the pair is shared, not handed over. Since 0.89 is between 0.4 and 1.7, the bond is polar covalent.
4. **Find the direction.** Oxygen has the larger EN, so the pair's density is lopsided toward O. That puts extra negative charge near O (δ⁻) and leaves C with less (δ⁺).
5. **Draw it.** C +→ O, with the arrowhead at the δ⁻ end.

**Ranking.** Repeat steps 1–2 for the other bonds:

| Bond | Calculation | ΔEN | Verdict |
| --- | --- | --- | --- |
| C–H | 2.55 − 2.20 | 0.35 | nonpolar (borderline, just under 0.4) |
| C–O | 3.44 − 2.55 | 0.89 | polar covalent |
| O–H | 3.44 − 2.20 | 1.24 | polar covalent |
| Na–Cl | 3.16 − 0.93 | 2.23 | ionic (metal + nonmetal, above 1.7) |

**Result:** C–H < C–O < O–H < Na–Cl. Larger ΔEN means a larger shift of the pair, so the ranking is the ΔEN ranking.

#### Faded Example 1 (you finish the steps)

Steps 1–2 are done. For H–Br: H = 2.20, Br = 2.96, so ΔEN = 0.76.

> [!question] Faded Example 1  
> Complete steps 3–5: (3) classify the bond, (4) say which atom is δ⁻, (5) say where the arrow's tail and head go.

> [!check]- Answer & Why  
> (3) Both atoms are nonmetals and 0.76 lies between 0.4 and 1.7, so the bond is polar covalent. (4) Br has the larger EN, so the pair shifts toward Br and Br is δ⁻, leaving H as δ⁺. (5) The tail (+) is on H and the head is on Br, which gives H +→ Br. The head always marks the δ⁻ end, because that is where the pair's density has moved.

#### Faded Example 2 (you do more)

> [!question] Faded Example 2  
> Rank from least to most polar: Cl–Cl, C–H, N–H, F–H. Show each ΔEN, and say whether F–H counts as ionic.

> [!check]- Answer & Why  
> Cl–Cl: 3.16 − 3.16 = 0. C–H: 0.35. N–H: 3.04 − 2.20 = 0.84. F–H: 3.98 − 2.20 = 1.78. The order is Cl–Cl < C–H < N–H < F–H. F–H exceeds 1.7, but both atoms are nonmetals, so the pair is still shared and F–H is polar covalent. HF boils at about 20 °C because it forms separate molecules, not a lattice. The 1.7 cut-off only decides ionic versus covalent for metal–nonmetal pairs.

### First-Principles Mechanism & Misconceptions

#### Why does the pair shift?

A shared pair feels two attractions, one from each nucleus. By Coulomb's law (force ∝ q₁q₂ / r²), the stronger net attraction wins. Electronegativity packages that idea. From ch05.it05, the pull on an outer electron scales as Zeff / r², so it rises with effective nuclear charge and falls with distance. That is why fluorine (large Zeff, small atom) sits at the top of the scale and cesium near the bottom.

Because systems drift toward lower potential energy, the pair's density settles closer to the nucleus that attracts it more. An atom's net charge is its core charge minus the share of electrons near it, so the atom where the density piles up becomes δ⁻.

**Why it is a continuum.** The shift grows smoothly with ΔEN, and there is no threshold where sharing flips to transfer. For HCl, experiments put the shift at roughly one-fifth of a full electron charge (an approximate value). Even gas-phase Na–Cl, the textbook ionic pair, shows about 80% of a full transfer, not 100% [approximate]. "Ionic" is the name we give the far end of the dial, where the ions' mutual attraction dominates and the lattice from ch06.it02 forms.

#### Metallic bonding: where ΔEN stops being the right tool

Consider two sodium atoms. Their ΔEN is 0, but they do not form a "nonpolar covalent pair" like Cl₂, for two reasons:

- Sodium's EN is low, so each atom holds its single valence electron loosely.
- In a solid, each Na atom has many nearest neighbors, and the electron lowers its energy by being attracted to several nuclei at once.

The valence electrons therefore **delocalize**, meaning they spread over many nuclei instead of staying between one pair. The result is a lattice of positive cores sharing a common electron cloud. This is **metallic bonding**.

Coulomb's law explains two familiar metal properties:

- **Conduction:** the electrons are not tied to any one atom, so they can move.
- **Bending without shattering:** the electron "glue" has no fixed direction, so layers of cores can slide and the attraction persists. In an ionic crystal, a one-ion slip lines up like charges, which repel and crack the crystal.

*Model limit:* the "shared cloud" picture is a simplification, and it only describes the trends here.

#### Misconception 1: "A bond is either ionic or covalent"

> [!question] Predict  
> Is the bond in HCl (ΔEN = 0.96) ionic or covalent? And does Na–Cl, at 2.23, involve a *complete* transfer?

> [!check]- Refute  
> Neither question has a clean either/or answer. HCl has a measurable shift of about a fifth of an electron, so it is neither a perfectly even share nor a full transfer. NaCl, the model ionic bond, still shows roughly 80% transfer, not 100%. If bonds really came in two pure types, no intermediate cases like HCl and AlCl₃ could exist.

**Repair:** treat the bond type as a reading on a dial. ΔEN is the dial, and the labels "nonpolar covalent," "polar covalent" and "ionic" mark regions along it.

#### Misconception 2: "The more electronegative atom becomes partially positive"

> [!question] Predict  
> In H–F, fluorine has the larger EN. Which atom is δ⁺: the one that "wins" the pair, or the one that loses it?

> [!check]- Refute  
> Fluorine is δ⁻. Winning the pair means the pair's negative charge sits near F. Since F's nucleus has not changed, the extra electron density makes F's net charge more negative. The mistake comes from reading "pulling" as "giving away." Pulling on the pair increases the electrons near that atom.

**Repair:** the arrowhead and the δ⁻ always sit on the same atom, the one with the larger EN.

#### Boundary conditions (where the model bends)

- **The cut-offs are rules of thumb.** Metal–nonmetal pairs with modest ΔEN are strongly covalent. AlCl₃ has ΔEN = 3.16 − 1.61 = 1.55 and sublimes near 180 °C, while NaCl melts at 801 °C. BeCl₂ (ΔEN = 1.59) behaves similarly.
- **Nonmetal–nonmetal pairs above 1.7 are still covalent,** as in HF.
- **Noble gases are excluded,** because EN is not assigned to atoms that do not bond in these ways.
- **ΔEN describes one bond at a time.** What a whole molecule's polarity is, given all its bonds, is a separate question for later in the chapter.

### Contrasting Cases

| Case | ΔEN | Where the pair/electrons are | Verdict | Bulk signature |
| --- | --- | --- | --- | --- |
| Cl–Cl | 0 | centered | nonpolar covalent, no δ, no arrow | separate molecules, gas |
| H–Cl | 0.96 | shifted toward Cl | polar covalent, H δ⁺ → Cl δ⁻ | separate molecules, gas |
| Na–Cl | 2.23 | almost entirely on Cl | ionic | alternating lattice, melts at 801 °C |
| Al–Cl (in AlCl₃) | 1.55 | substantially shared | polar covalent despite the metal | sublimes near 180 °C |
| Na–Na (solid Na) | not the right tool | delocalized over many nuclei | metallic | conducts as a solid, soft, bends |
| Ne···Ne (**non-example**) | no EN assigned | not bonded | none | monatomic gas |

**What to notice.** Reading left to right across the first three rows, the pair slides from centered to nearly gone. Row 4 shows that "contains a metal" does not guarantee "ionic." Row 5 shows that "ΔEN = 0" does not guarantee "covalent," since metals are a separate category. The non-example shows what the ΔEN dial cannot describe: atoms that form no bond.

### Exit Check (Unassisted Production)

> [!question] Q1. Mechanism recall  
> In H–F, explain from nuclear charge and distance why the pair shifts toward F. Say which atom is δ⁻ and where the arrowhead goes.

> [!check]- Answer & Why  
> F's outer electrons feel a much larger effective nuclear charge than hydrogen's single electron does, at a similarly small bonding distance, because F has 9 protons and only 2 inner-core electrons plus weak same-shell shielding. The pair is therefore pulled harder toward F, so its density sits near F. F is δ⁻, H is δ⁺, and the arrowhead points at F. The shift comes from a stronger Zeff / r² pull, not from F "owning" the pair.

> [!question] Q2. Discrimination  
> Using the reference table, rank from least to most polar and classify each: Br–Br, C–F, H–F, K–Br.

> [!check]- Answer & Why  
> Br–Br: 0, nonpolar covalent. C–F: 3.98 − 2.55 = 1.43, polar covalent (C δ⁺, F δ⁻). H–F: 1.78, polar covalent because both atoms are nonmetals. K–Br: 2.96 − 0.82 = 2.14, ionic because it is a metal–nonmetal pair above 1.7. The order is Br–Br < C–F < H–F < K–Br.

> [!question] Q3. Boundary case  
> Compute ΔEN for Mg–Cl and Al–Cl. Classify each with the rule from this unit and say how confident you are in each verdict.

> [!check]- Answer & Why  
> Mg–Cl: 3.16 − 1.31 = 1.85, which is above 1.7 and metal–nonmetal, so ionic. Al–Cl: 3.16 − 1.61 = 1.55, below 1.7, so polar covalent. Both verdicts match real behavior (MgCl₂ is a lattice solid that melts near 714 °C; AlCl₃ sublimes near 180 °C). The two ΔEN values are only about 0.3 apart, so the sorting depends on the rule-of-thumb cut-off and neither verdict is certain from ΔEN alone.

> [!question] Q4. Novel transfer  
> An unknown solid is made of a single element, bends under a hammer without shattering, and conducts electricity as a solid. Name the bond type and explain every observation from the electrons' behavior. Why does ΔEN not help?

> [!check]- Answer & Why  
> It is metallic bonding. Delocalized valence electrons can move, which explains conduction. The electron "glue" is not directional, so layers of positive cores slide past each other without losing attraction, which explains bending. An ionic crystal would shatter, because a slip puts like charges next to each other and they repel. ΔEN = 0 for a single element, which would suggest "nonpolar covalent," but that scale describes sharing between a pair of atoms, not electrons spread over many nuclei.

> [!question] Q5. Spiral link (ch05.it05 and ch06.it02, with stoichiometry)  
> Sodium burns in chlorine: 2 Na + Cl₂ → 2 NaCl.  
> (a) Label the bonding in Na, Cl₂ and NaCl, and use ΔEN to say why chlorine takes sodium's electron.  
> (b) For 4.60 g of Na, derive by hand the mass of NaCl formed, then check conservation of mass. Use molar masses Na 22.99, Cl₂ 70.90, NaCl 58.44 g/mol.

> [!check]- Answer & Why  
> (a) Na is metallic. Cl₂ is nonpolar covalent (ΔEN = 0). NaCl is ionic, a lattice of Na⁺ and Cl⁻ with neutral formula unit NaCl. Chlorine takes the electron because ΔEN = 3.16 − 0.93 = 2.23 is large, so the pair ends up almost entirely on Cl, giving a Cl⁻ ion.  
> (b) 4.60 g Na × (1 mol / 22.99 g) = 0.2001 mol Na. By the coefficients (2 mol NaCl per 2 mol Na), that gives 0.2001 mol NaCl. Then 0.2001 mol × 58.44 g/mol = 11.69 g, so **11.7 g NaCl** to three significant figures (extra digits carried, rounded once). Check: Cl₂ used = 0.2001 mol Na × (1 mol Cl₂ / 2 mol Na) = 0.1000 mol × 70.90 g/mol = 7.09 g, and 4.60 g + 7.09 g = 11.69 g, which equals the product mass. The coefficients are mole ratios, which is why the mole bridge was needed.

### Retention Anchors

**Primitives**

- ΔEN = |EN_A − EN_B|, and a bigger ΔEN means a bigger shift of the shared pair.
- δ⁻ sits where the pair's density is, which is the more electronegative atom; the arrow tail (+) is on δ⁺ and the head is on δ⁻.
- Rule-of-thumb cut-offs: below 0.4 nonpolar, 0.4 to 1.7 polar covalent, above 1.7 ionic (metal–nonmetal only).
- Metallic bonding is valence electrons delocalized over many nuclei.

**Causal edges**

- Larger Zeff / r² at bonding distance → stronger pull on the pair → pair shifts → larger bond dipole.
- Very large shift → nearly separate ions → lattice attraction dominates → ionic.
- Delocalized electrons → mobile (conduct) and non-directional (layers slide, metals bend).

**Refuted misconceptions**

- "Bonds are either ionic or covalent": they lie on one continuum, and HCl and AlCl₃ are in between.
- "The more electronegative atom becomes δ⁺": it pulls the pair toward itself, so it becomes δ⁻.

**Next Steps**

- Next unit (ch07.it02, VSEPR Part 1: Electron-Domain Geometry) uses these bond verdicts as inputs while working out how atoms are arranged in space around a central atom.
- Before moving on, redo Faded Example 2 and Exit Check Q2 from a blank page, without the table's answers visible.
