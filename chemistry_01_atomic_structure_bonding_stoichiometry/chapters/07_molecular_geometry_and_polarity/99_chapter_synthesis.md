## Chapter 7 Synthesis: Molecular Geometry and Polarity

### Cross-Unit Mental Model Map

Read the map from top to bottom. Each arrow means "this determines that."

```mermaid
flowchart TD
    A["Effective nuclear charge and distance set each atom's pull on shared electrons"] --> B["Electronegativity difference"]
    B --> C["Bonding spectrum: nonpolar covalent, polar covalent, ionic"]
    A --> M["Weakly held valence electrons in metals delocalize: metallic bonding"]
    C --> D["Bond dipole: size and direction"]
    E["Valence electron count, adjusted for charge"] --> F["Lewis structure"]
    F --> G["Electron domains on the central atom"]
    G --> H["Repulsion and Pauli exclusion push domains apart"]
    H --> I["Electron-domain geometry"]
    I --> J["Lone-pair placement: equatorial for five, opposite for two in six"]
    J --> K["Molecular shape: atom positions only"]
    D --> L["Vector sum of dipoles in three dimensions"]
    K --> L
    J --> L
    L --> N["Sum is zero: nonpolar"]
    L --> P["Sum is not zero: polar"]
```

The chapter has two branches that meet at the end. **Electronegativity** tells you which way each arrow points. **Geometry** tells you how the arrows are arranged. You need both to decide polarity.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Bond polarity** vs **molecular polarity** | Judging one pair of bonded atoms | Judging the whole 3D molecule | "It has polar bonds, so it is polar" (CO₂ is not) |
| **Electron-domain geometry** vs **molecular geometry** | Counting bonding regions and lone pairs | Naming where the atoms are | Calling water "tetrahedral" |
| **Domain** vs **bond** | Predicting shape: a double bond is one domain | Counting shared pairs: a double bond is two | Giving CO₂ four domains |
| **AX₂E** vs **AX₂E₂** (both bent) | Three domains, ideal angle 120° | Four domains, ideal angle 109.5° | Assigning 104.5° to every bent molecule |
| **AX₂** vs **AX₂E₃** (both linear) | Two domains, no central lone pairs | Five domains, three equatorial lone pairs | Assuming linear means two domains |
| **AX₄**, **AX₄E**, **AX₄E₂** | AX₄ is tetrahedral | AX₄E is see-saw; AX₄E₂ is square planar | Deciding shape from the formula XY₄ |
| **Axial** vs **equatorial** (five domains) | Axial: three neighbours at 90° | Equatorial: two neighbours at 90° | Putting a lone pair axial, where it is more crowded |
| **Polar covalent** vs **ionic** | Electrons are shared unequally | A metal and nonmetal are close to fully charge-separated | Treating the 1.7 cut-off as a law |

### Interleaved Practice Set

Draw each Lewis structure before naming a shape. Pauling electronegativities: B 2.04, C 2.55, N 3.04, O 3.44, F 3.98, S 2.58, Cl 3.16, I 2.66, Xe 2.60.

> [!question] Problem 1: Similar bonds, different outcomes  
> CO₂ and SO₂ each have two oxygen atoms on a central atom. Compare their bond polarities, then decide which molecule is polar. Explain the difference in terms of electron repulsion.

> [!check]- Answer & Why  
> **Bonds:** ΔEN is 0.89 for C–O and 0.86 for S–O. Both are polar covalent, with δ⁻ on O.
>
> **CO₂:** Carbon has two domains and no lone pair. The domains repel to opposite sides (180°). Two equal arrows point in opposite directions, so the molecule is **nonpolar**.
>
> **SO₂:** Sulfur has three domains: two bonding regions and one lone pair. The lone pair repels the bonding electrons, so the molecule is **bent** (near 120°). The two arrows no longer cancel, so it is **polar**.
>
> **Why:** The bonds are almost equally polar. The difference comes from the geometry.

> [!question] Problem 2: Three trifluorides  
> For BF₃, NF₃ and ClF₃:
>
> 1. Give each molecular shape.
> 2. Decide whether each molecule is polar.
> 3. Identify which has the most polar bonds. Is it also the most polar molecule?

> [!check]- Answer & Why
>
| Molecule | Valence electrons | Domains (bonding + lone) | Shape | Polarity | Bond ΔEN |
| --- | --- | --- | --- | --- | --- |
| BF₃ | 24 | 3 + 0 | Trigonal planar | Nonpolar | 1.94 |
| NF₃ | 26 | 3 + 1 | Trigonal pyramidal | Polar | 0.94 |
| ClF₃ | 28 | 3 + 2 | T-shaped | Polar | 0.82 |
>
> BF₃ has the **most polar bonds** but **no molecular dipole**, because three equal arrows at 120° sum to zero.
>
> In NF₃, the lone pair's contribution opposes the N–F bond arrows, so the dipole is small but not zero.
>
> In ClF₃, the two lone pairs sit equatorially. The two axial Cl–F arrows nearly cancel, leaving the equatorial Cl–F arrow and the lone-pair effects unbalanced.
>
> **Boundary check:** B–F exceeds the 1.7 cut-off, yet BF₃ is a covalent molecule. That ionic rule of thumb is for metal–nonmetal pairs, and boron is not a metal.

> [!question] Problem 3: Find the error  
> A student writes: "CF₄, SF₄ and XeF₄ are all AX₄, so all three are tetrahedral and nonpolar." Correct the claim.

> [!check]- Answer & Why  
> The formula counts only outer atoms. It misses lone pairs on the central atom.
>
| Molecule | Lone pairs on centre | Shape | Polarity |
| --- | --- | --- | --- |
| CF₄ | 0 | Tetrahedral | Nonpolar |
| SF₄ | 1 (equatorial) | See-saw | Polar |
| XeF₄ | 2 (opposite) | Square planar | Nonpolar |
>
> **Why:** A lone pair occupies space because it is a region of negative charge that repels the bonds. In SF₄, one lone pair leaves an uneven arrangement. In XeF₄, two lone pairs sit 180° apart, which keeps them as far from each other as possible. The four Xe–F arrows then cancel in a plane.
>
> Having lone pairs therefore does **not** automatically make a molecule polar.

> [!question] Problem 4: One electron pair changes the shape  
> Compare [ICl₂]⁺ and [ICl₂]⁻. For each, find the electron count, domain count and shape. Do the I–Cl bond dipoles cancel?

> [!check]- Answer & Why
>
| Ion | Valence electrons | Domains on I | Shape | Bond dipoles |
| --- | --- | --- | --- | --- |
| [ICl₂]⁺ | 7 + 14 − 1 = 20 | 2 bonding + 2 lone = 4 | Bent | Do not cancel |
| [ICl₂]⁻ | 7 + 14 + 1 = 22 | 2 bonding + 3 lone = 5 | Linear | Cancel |
>
> Each I–Cl bond is polar covalent (ΔEN = 0.50), with δ⁻ on Cl.
>
> **Why:** Adding two electrons going from the cation to the anion adds one lone pair. With five domains, all three lone pairs sit equatorially, leaving the Cl atoms axial and opposite.
>
> For [ICl₂]⁺, the 109.5° value is only ideal. Real angles around heavy centres such as iodine can be noticeably smaller.

### Novel Transfer Challenge

> [!question] The silent xenon compounds  
> A chemist models four xenon compounds: **XeF₂, XeF₄, XeO₄ and XeOF₄**. A microwave spectrometer detects the rotation of a gas molecule only if the molecule has a **permanent dipole moment**. The oscillating electric field needs uneven charge to push on.
>
> 1. Which of the four should give a signal?
> 2. Does your verdict on XeOF₄ depend on knowing exactly where the O atom sits?

> [!check]- Answer & Why  
> **Only XeOF₄ should give a signal.**
>
| Molecule | Valence electrons | Domains on Xe (bonding + lone) | Shape | Signal? |
| --- | --- | --- | --- | --- |
| XeF₂ | 22 | 2 + 3 | Linear | No |
| XeF₄ | 36 | 4 + 2 | Square planar | No |
| XeO₄ | 32 | 4 + 0 | Tetrahedral | No |
| XeOF₄ | 42 | 5 + 1 | Square pyramidal | **Yes** |
>
> **Placement of O:** The verdict does not depend on it.
>
> - If O is opposite the lone pair, the four F arrows cancel in the square base. The Xe–O bond and the lone pair lie on one axis but are unlike, so they are not expected to cancel.
> - If O were next to the lone pair, the arrangement would be even less balanced.
>
> The observed structure has **O opposite the lone pair**. This fits the electrostatic picture: the lone pair and the electron-rich double bond are the two bulkier domains, so they stay farthest apart.
>
> **Why this works:** You linked electron counting, domain repulsion, shape, dipole addition and a physical measurement. An electric field exerts a turning force on separated δ⁺ and δ⁻ charge. When the dipoles cancel by symmetry, there is no net handle for the field to turn.
