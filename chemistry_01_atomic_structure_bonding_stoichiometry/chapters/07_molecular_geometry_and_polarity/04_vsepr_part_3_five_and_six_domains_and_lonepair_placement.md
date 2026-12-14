## VSEPR Part 3: Five and Six Domains and Lone-Pair Placement

### Advance Organizer

**Goal.** Starting from a formula such as ClF₃ or XeF₄, you will name the 3D arrangement of electrons and of atoms, explain where the lone pairs go, and give the bond angles.

**Two refreshers**

- **Lone-pair geometry (up to four domains):** you count all domains around the central atom, arrange them as far apart as possible, then name the shape using only the atom positions.
- **Formal charge and octet exceptions:** formal charge = valence electrons − nonbonding electrons − bonds, and some atoms from period 3 onward are drawn with more than eight electrons.

**Words used throughout**

| Term | Meaning |
| --- | --- |
| Domain | One region of electrons on the central atom: a bond (single, double or triple) or a lone pair |
| LP / BP | Lone pair / bonding pair (a bonding domain) |
| AXE | A = central atom, X = bonded atoms, E = lone pairs |
| Site | A position that a domain can occupy |

**When to use this procedure:** a single main-group central atom with five or six domains.

> [!question] Entry Prediction  
> PCl₅ has five chlorine atoms on one phosphorus atom, and no lone pair on P. All five bonds join the same two elements. Do you predict that all five P–Cl bonds have the same length? Write down your answer and a reason.

> [!check]- Answer & Why  
> No. In gaseous PCl₅, three bonds are about **202 pm** long and two are about **214 pm** long (1 pm = 10⁻¹² m). The atoms are identical, but the **positions** are not. Five points cannot be spread around a centre so that every point has the same surroundings in this shape. The next section shows the difference with arithmetic.

### Conceptual Why + Worked Example

#### 1. Five domains make two kinds of site

Five domains spread out into a **trigonal bipyramid**: two three-sided pyramids joined base to base.

- **Equatorial** sites are the three positions around the middle, like points on Earth's equator. They are 120° apart.
- **Axial** sites are the two positions at the top and bottom, on the axis. Each is 90° from all three equatorial sites.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 310" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
<title>Figure 1 (svg_diagram): PCl5 trigonal bipyramid with axial and equatorial sites</title>  
<rect width="420" height="310" fill="`#ffffff`" />  
<ellipse cx="200" cy="150" rx="120" ry="52" fill="none" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="200" y1="150" x2="200" y2="40" stroke="`#c0392b`" stroke-width="4" />  
<line x1="200" y1="150" x2="200" y2="260" stroke="`#c0392b`" stroke-width="4" />  
<line x1="200" y1="150" x2="80" y2="150" stroke="`#1f5fa8`" stroke-width="4" />  
<polygon points="200,150 264,189 256,201" fill="`#1f5fa8`" />  
<line x1="200" y1="150" x2="260" y2="105" stroke="`#1f5fa8`" stroke-width="4" stroke-dasharray="6 5" />  
<path d="M200 132 L182 132 L182 150" fill="none" stroke="`#222222`" />  
<g fill="`#ffffff`" stroke="`#222222`" stroke-width="2">  
<circle cx="200" cy="150" r="19" /><circle cx="200" cy="40" r="17" /><circle cx="200" cy="260" r="17" /><circle cx="80" cy="150" r="17" /><circle cx="260" cy="195" r="17" /><circle cx="260" cy="105" r="17" />  
</g>  
<g fill="`#222222`" font-size="14" text-anchor="middle">  
<text x="200" y="155">P</text><text x="200" y="45">Cl</text><text x="200" y="265">Cl</text><text x="80" y="155">Cl</text><text x="260" y="200">Cl</text><text x="260" y="110">Cl</text><text x="166" y="126">90°</text>  
</g>  
<g font-size="13">  
<text x="224" y="44" fill="`#c0392b`">axial</text><text x="224" y="265" fill="`#c0392b`">axial</text><text x="44" y="182" fill="`#1f5fa8`">equatorial</text><text x="283" y="200" fill="`#1f5fa8`">equatorial (front)</text><text x="283" y="110" fill="`#1f5fa8`">equatorial (back)</text><text x="12" y="298" fill="`#222222`">Equatorial–equatorial: 120°. Axial–axial: 180°.</text>  
</g>  
</svg>

*Figure 1 (svg_diagram). Solid wedge: toward you. Dashed line: away from you.*

#### 2. Why the two sites differ: distance

Treat each domain as a point of negative charge at distance $r$ from the centre. Geometry gives the distance between two domains:

| Angle apart | Distance apart | Repulsion by Coulomb's law, $1/d^2$ (relative) |
| --- | --- | --- |
| 90° | $1.41r$ | $1/2 = 0.50$ |
| 120° | $1.73r$ | $1/3 = 0.33$ |
| 180° | $2r$ | $1/4 = 0.25$ |

Now add up the pushes felt at each site:

$$
\text{axial: } 3(0.50) + 1(0.25) = 1.75
$$

$$
\text{equatorial: } 2(0.50) + 2(0.33) = 1.67
$$

An axial site is **more crowded**, which fits the longer axial bonds in PCl₅.

This point-charge model understates the effect. The Pauli exclusion principle also keeps electrons of the same spin out of the same region. That extra repulsion grows very sharply as domains get close. So, as a shortcut, **count the 90° contacts first**.

**Misconception to drop:** "All five sites are equivalent." An axial site has **three** neighbours at 90°. An equatorial site has only **two**.

#### 3. Where lone pairs go

A lone pair is attracted by only one nucleus, so it spreads wider than a bonding pair. The strength of repulsion therefore ranks:

$$
\text{LP–LP} > \text{LP–BP} > \text{BP–BP}
$$

With five domains, a lone pair takes an **equatorial** site, where it has fewer close neighbours.

#### 4. Six domains make one kind of site

Six domains spread into an **octahedron**: four sites in a square, one above and one below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 280" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
<title>Figure 2 (svg_diagram): octahedron showing six equivalent sites</title>  
<rect width="420" height="280" fill="`#ffffff`" />  
<polygon points="120,160 240,170 280,100 160,90" fill="none" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="200" y1="130" x2="200" y2="30" stroke="`#222222`" stroke-width="4" />  
<line x1="200" y1="130" x2="200" y2="230" stroke="`#222222`" stroke-width="4" />  
<polygon points="200,130 117,154 123,167" fill="`#222222`" />  
<polygon points="200,130 245,165 235,175" fill="`#222222`" />  
<line x1="200" y1="130" x2="280" y2="100" stroke="`#222222`" stroke-width="4" stroke-dasharray="6 5" />  
<line x1="200" y1="130" x2="160" y2="90" stroke="`#222222`" stroke-width="4" stroke-dasharray="6 5" />  
<g fill="`#ffffff`" stroke="`#222222`" stroke-width="2">  
<circle cx="200" cy="130" r="18" /><circle cx="200" cy="30" r="16" /><circle cx="200" cy="230" r="16" /><circle cx="120" cy="160" r="16" /><circle cx="240" cy="170" r="16" /><circle cx="280" cy="100" r="16" /><circle cx="160" cy="90" r="16" />  
</g>  
<g fill="`#222222`" font-size="14" text-anchor="middle">  
<text x="200" y="135">A</text><text x="200" y="35">T</text><text x="200" y="235">B</text><text x="120" y="165">1</text><text x="240" y="175">2</text><text x="280" y="105">3</text><text x="160" y="95">4</text>  
<text x="210" y="268">T touches 1, 2, 3, 4 at 90° and faces B at 180°</text>  
</g>  
</svg>

*Figure 2 (svg_diagram). Turn the shape and any site can become "the top".*

Every site has four neighbours at 90° and one at 180°. So the **first** lone pair can go anywhere. A second lone pair has a real choice, which you will work out in Faded Example B.

SF₆ is the case with no lone pairs: six bonds, an octahedral shape, and angles of 90° and 180°.

#### 5. Shape names

Name the shape traced by the **atoms**. Lone pairs affect it but are not part of the name.

| Name | What the atoms look like |
| --- | --- |
| See-saw | A plank (two atoms in a near-straight line) on two legs |
| T-shaped | The letter T |
| Linear | Three atoms in a straight line |
| Square pyramidal | A square base with one atom on top |
| Square planar | Four atoms at the corners of a flat square around the centre |

#### 6. The procedure

```mermaid
flowchart TD
    A["Count valence electrons, adjust for charge"] --> B["Draw Lewis structure"]
    B --> C["Count domains on central atom: X + E"]
    C -->|5| D["Trigonal bipyramid"]
    C -->|6| F["Octahedron"]
    D --> G["Put lone pairs in equatorial sites"]
    F --> H["First lone pair anywhere, second opposite or adjacent: compare"]
    G --> I["Name the shape from atoms only"]
    H --> I
    I --> J["State ideal angles, then how lone pairs distort them"]
```

#### Worked Example: ClF₃

**Step 1. Count electrons.** Each atom has 7 valence electrons: $4 \times 7 = 28$.  
*Why: the structure must account for every outer electron, no more and no fewer.*

**Step 2. Draw the Lewis structure.** Three Cl–F bonds use 6 electrons. Three lone pairs on each F use 18. The remainder is $28 - 6 - 18 = 4$, giving **2 lone pairs on Cl**.  
*Check: formal charge on Cl is $7 - 4 - 3 = 0$. Cl holds 10 electrons, which is allowed in the Lewis convention because Cl is in period 3.*

**Step 3. Count domains.** 3 bonds + 2 lone pairs = 5 (AX₃E₂). The electron geometry is **trigonal bipyramidal**.  
*Why: lone pairs take up space, so they must be counted.*

**Step 4. Test the placements.** Count each type of 90° contact.

| Placement of the two lone pairs | LP–LP | LP–BP | BP–BP |
| --- | --- | --- | --- |
| Both equatorial | 0 | 4 | 2 |
| One axial, one equatorial | **1** | 3 | 2 |
| Both axial | 0 | **6** | 0 |

*Why: reject the LP–LP contact first, because it is the strongest repulsion. Of the other two, "both equatorial" has fewer LP–BP contacts (4 against 6).*

**Step 5. Name the shape.** The atoms left are two axial F and one equatorial F: **T-shaped**.

**Step 6. Angles.** The ideal angles are 90° and 180°. The measured F(axial)–Cl–F(equatorial) angle is about 87.5°.  
*Why: the broad lone pairs push the axial bonds toward the third F.*

**Mass link.** How much F₂ is needed to make 5.00 g of ClF₃?

$$
\mathrm{Cl_2(g) + 3F_2(g) \rightarrow 2ClF_3(g)}
$$

Molar masses: ClF₃ = $35.45 + 3(19.00) = 92.45$ g/mol; F₂ = 38.00 g/mol.

$$
5.00\ \mathrm{g\ ClF_3} \times \frac{1\ \mathrm{mol\ ClF_3}}{92.45\ \mathrm{g}} \times \frac{3\ \mathrm{mol\ F_2}}{2\ \mathrm{mol\ ClF_3}} \times \frac{38.00\ \mathrm{g\ F_2}}{1\ \mathrm{mol\ F_2}} = 3.08\ \mathrm{g\ F_2}
$$

### Faded Example

> [!question] Faded Example A: SF₄  
> Given: S has 6 valence electrons and each F has 7, for a total of 34.
>
> 1. How many lone pairs are on S, and what is the electron geometry?
> 2. Fill in the 90° contact counts.
>
| Lone-pair site | LP–BP | BP–BP |
| --- | --- | --- |
| Equatorial | ___ | ___ |
| Axial | ___ | ___ |
>
> 3. Choose a site, name the molecular shape, and give the ideal angles.

> [!check]- Answer & Why
>
> 1. Four bonds use 8 electrons and the F lone pairs use 24. $34 - 8 - 24 = 2$, so there is **one lone pair**. Five domains give a **trigonal bipyramidal** electron geometry.
> 2. Equatorial: LP–BP = **2**, BP–BP = **4**. Axial: LP–BP = **3**, BP–BP = **3**. Each row totals 6 contacts.
> 3. **Equatorial** wins, because it has fewer of the stronger LP–BP contacts. The shape is **see-saw**, with ideal angles of 90°, 120° and 180°. The measured angles are about 102° (between the equatorial F atoms, down from 120°) and 173° (between the axial F atoms, down from 180°). Both shrink because the lone pair pushes the bonds away from itself.

> [!question] Faded Example B: XeF₄  
> Given: Xe has 8 valence electrons, and the total is 36.
>
> 1. Find the lone pairs on Xe and the formal charge on Xe.
> 2. Name the electron geometry.
> 3. Compare two lone pairs placed **adjacent** (90° apart) with two placed **opposite** (180° apart).
> 4. Name the molecular shape and give the angles.

> [!check]- Answer & Why
>
> 1. $36 - 8 - 24 = 4$ electrons, so there are **2 lone pairs**. Formal charge is $8 - 4 - 4 = 0$.
> 2. Six domains: **octahedral**.
> 3. Adjacent placement creates one LP–LP contact at 90°. Opposite placement creates none. The lone pairs go **opposite**.
> 4. The four F atoms remain in one flat square: **square planar**, with angles of 90° and 180°. The angles stay ideal because the lone pairs above and below push equally in opposite directions.
>
> **Misconception to drop:** "The two lone pairs sit side by side." Side by side is the most crowded choice for them.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to remember |
| --- | --- | --- |
| Period 2 central atom (C, N, O, F) | It cannot take five or six domains as described here | The second shell has only one s and three p orbitals, and the atom is small |
| "Expanded octet" read literally | It suggests that d orbitals do much of the bonding | It is a Lewis bookkeeping convention; quantum calculations show d orbitals contribute little in these molecules |
| Heavy central atoms | A lone pair may not distort the shape | [TeCl₆]²⁻ is a regular octahedron, although counting predicts seven domains |
| Solid instead of gas | The species itself can change | Solid PCl₅ consists of [PCl₄]⁺ and [PCl₆]⁻ ions |
| Molecules in motion | Axial and equatorial atoms can trade places | In PF₅ the swap is so fast that NMR (a method that probes each nucleus's surroundings) records only an average F |
| Transition-metal (d-block) centres | Simple counting is often unreliable | Keep this procedure for main-group centres |

VSEPR is a rule of thumb that predicts many shapes well. It does not calculate energies or exact angles.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work by hand.

> [!question] Problem 1: BrF₅, shape and mass  
> Liquid bromine (Br₂) reacts with fluorine gas (F₂) to form liquid BrF₅.
>
> 1. Name the electron geometry and molecular geometry of BrF₅, and give the ideal angles. Justify the lone-pair position.
> 2. Balance the equation. Find the masses of F₂ and Br₂ needed to make 10.0 g of BrF₅.
>
> Molar masses of atoms (g/mol): F = 19.00, Br = 79.90.

> [!check]- Answer & Why  
> **Shape.** Total electrons: $7 + 5(7) = 42$. Then $42 - 10 - 30 = 2$, so Br has one lone pair and six domains. The electron geometry is **octahedral** and the molecular geometry is **square pyramidal**. All six sites are equivalent, so the lone pair can be drawn in any one. The ideal angles are 90° (and 180° across the base). Measured angles are near 85°, because the lone pair pushes the four base F atoms toward the top F.
>
> **Equation.**
>
> $$
> \mathrm{Br_2(l) + 5F_2(g) \rightarrow 2BrF_5(l)}
> $$
>
> **Masses.** BrF₅ = 174.90 g/mol, so $10.0/174.90 = 0.05718$ mol.
>
> F₂: $0.05718 \times \tfrac{5}{2} = 0.1429$ mol, and $0.1429 \times 38.00 = \mathbf{5.43\ g}$.
>
> Br₂: $0.05718 \times \tfrac{1}{2} = 0.02859$ mol, and $0.02859 \times 159.80 = \mathbf{4.57\ g}$.
>
> **Why check:** $5.43 + 4.57 = 10.00$ g, so mass is conserved.

> [!question] Problem 2: XeF₂  
> Predict both geometries and the bond angle. Use 90° contacts to explain why your lone-pair placement beats putting one lone pair in an axial site.

> [!check]- Answer & Why  
> Total electrons: $8 + 14 = 22$. Then $22 - 4 - 12 = 6$, so there are **3 lone pairs** and 5 domains. The electron geometry is **trigonal bipyramidal**.
>
> All three lone pairs go **equatorial**. They are then 120° apart, with no LP–LP contact at 90°. Moving one to an axial site puts it at 90° to the two lone pairs still on the equator, creating two LP–LP contacts.
>
> The F atoms occupy the axial sites, so the molecule is **linear** (180°). The three equatorial pushes balance, so the angle is not bent.

> [!question] Transfer: unfamiliar cases
>
> 1. Predict the shape of the triiodide ion, I₃⁻ (a chain of three iodine atoms).
> 2. A student says: "N is in the same group as P, so NF₅ is a trigonal bipyramid just like PCl₅." Evaluate the claim.

> [!check]- Answer & Why
>
> 1. Total electrons: $3(7) + 1 = 22$. The extra 1 comes from the negative charge. Two bonds use 4 and the outer I atoms hold 12 as lone pairs, leaving 6, or **3 lone pairs** on the central I. This is AX₂E₃: trigonal bipyramidal electron geometry and a **linear** ion. It has the same domain pattern as XeF₂, although it uses different elements and carries a charge.
> 2. The claim fails. Sharing a group gives N and P the same number of valence electrons, but not the same size or available orbitals. N is in period 2: its outer shell has four orbitals, and the atom is too small for five neighbours in this arrangement. NF₅ is not known as a molecule. NF₃ is.

### Retention Anchors

**Decision triggers**

- Central atom from period 3 or later, with many F or Cl neighbours or a noble-gas centre: check for five or six domains.
- Five domains: lone pairs go equatorial.
- Six domains with two lone pairs: place them opposite.

**Invariants**

- Electron geometry depends on the total number of domains.
- Molecular shape names only the atom positions.
- Every Lewis structure must use exactly the counted electrons.

**Shape map**

| Domains | Lone pairs | Molecular shape | Example |
| --- | --- | --- | --- |
| 5 | 0 | Trigonal bipyramidal | PCl₅ |
| 5 | 1 | See-saw | SF₄ |
| 5 | 2 | T-shaped | ClF₃ |
| 5 | 3 | Linear | XeF₂ |
| 6 | 0 | Octahedral | SF₆ |
| 6 | 1 | Square pyramidal | BrF₅ |
| 6 | 2 | Square planar | XeF₄ |

**Error traps**

- Treating axial and equatorial sites as the same.
- Forgetting the lone pairs on the central atom.
- Naming the electron geometry when asked for the molecular shape.
- Placing two octahedral lone pairs next to each other.

**Next:** Molecular Polarity builds directly on these 3D shapes.
