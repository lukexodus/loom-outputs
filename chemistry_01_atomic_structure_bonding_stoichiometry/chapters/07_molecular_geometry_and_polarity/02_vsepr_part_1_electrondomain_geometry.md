## VSEPR Part 1: Electron-Domain Geometry

### Advance Organizer

**Where you are:** Chapter 7 of 9, unit 43 of 50. A Lewis structure tells you *which* atoms are bonded and where the lone pairs sit. It is flat bookkeeping and does not tell you the directions in 3D space.

**What you need (quick refreshers):**

- **Lewis structures:** count valence electrons (adjusted for charge), join the skeleton with single bonds, place lone pairs, then form multiple bonds if needed.
- **Arrows and angles:** an arrow has a length and a direction, and equal arrows arranged symmetrically can add to zero.

**The problem this unit solves:** given a Lewis structure, where do the electrons around one atom point, and what are the angles between them?

The model is called **VSEPR** (Valence-Shell Electron-Pair Repulsion). The *valence shell* is the atom's outer shell. A **geometry** is an arrangement in space.

> [!question] Entry Prediction  
> Methane, CH₄, is usually drawn on paper as a flat cross, with 90° between neighbouring C–H bonds. Is the real H–C–H angle smaller than 90°, equal to 90°, or larger? Write your choice and one reason before opening.

> [!check]- Answer & Why  
> **Larger: 109.5°.** The four bonding pairs repel one another and are not restricted to the flat page. Moving two of them above and below a plane lets all four get farther apart than a flat cross allows.

### Concrete-to-Abstract Model

#### Concrete: tied balloons

Picture identical long balloons tied together at their knots. Each one needs its own space, so they push one another apart:

| Balloons tied | How they settle |
| --- | --- |
| 2 | Point in opposite directions |
| 3 | A flat, three-way Y |
| 4 | Spread into 3D, not a flat cross |

The knot stands for the central atom's nucleus and inner electrons. Each balloon stands for a region of valence electrons.

The analogy has a limit: balloons push by touching. Electrons stay apart because like charges repel and because the **Pauli exclusion principle** restricts electrons of the same spin from crowding into the same region.

#### The new unit of counting: the electron domain

An **electron domain** is one region of valence electrons around a central atom. It is either:

- **one bonding region** to a neighbouring atom (single, double, *or* triple bond), or
- **one lone pair** on the central atom.

A double bond holds four electrons, but all of them are shared between the same two nuclei. They point the same way, so they form **one** domain.

#### Why maximum separation: an energy check by hand

The nucleus keeps the domains close, but they can still move *around* it. Treat four domains as four equal charges on a ball of radius 1. Potential energy from repulsion is proportional to $1/r$ for each pair, where $r$ is their separation. There are six pairs.

| Arrangement | Pair separations | Sum of $1/r$ |
| --- | --- | --- |
| Flat cross | 4 pairs at 1.414, 2 pairs at 2.000 | $4/1.414 + 2/2.000 = 3.83$ |
| Tetrahedron | 6 pairs at 1.633 | $6/1.633 = 3.67$ |

The **tetrahedron** (a solid with four triangular faces and four corners) has the lower repulsion energy. Systems tend toward lower energy, so four domains point to its corners.

**Invariant:** the domains around a central atom take the directions that keep them as far apart as possible, which lowers their repulsion energy.

#### Reading 3D drawings

**Figure: wedge-and-dash key (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 100" width="100%" role="img">  
<title>Wedge-and-dash key (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="40" y1="35" x2="140" y2="35" />  
<line x1="452" y1="33" x2="452" y2="37" />  
<line x1="466" y1="31.5" x2="466" y2="38.5" />  
<line x1="480" y1="30" x2="480" y2="40" />  
<line x1="494" y1="28.5" x2="494" y2="41.5" />  
<line x1="508" y1="27" x2="508" y2="43" />  
<line x1="522" y1="25.5" x2="522" y2="44.5" />  
<line x1="536" y1="24" x2="536" y2="46" />  
</g>  
<polygon points="250,35 350,25 350,45" fill="currentColor" />  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="90" y="80">line: in the page</text>  
<text x="300" y="80">solid wedge: toward you</text>  
<text x="495" y="80">hashed wedge: away from you</text>  
</g>  
</svg>

The narrow end of a wedge sits at the central atom. In this unit, a lone pair is drawn as two dots at the end of its direction.

#### The five arrangements

In the figure, **A** is the central atom and each **X** is one domain.

**Figure: electron-domain geometries for 2 to 6 domains (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 460" width="100%" role="img">  
<title>Electron-domain geometries, 2 to 6 domains (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="98" y1="110" x2="58" y2="110" /><line x1="122" y1="110" x2="162" y2="110" />  
<line x1="330" y1="98" x2="330" y2="60" /><line x1="340" y1="116" x2="374" y2="136" /><line x1="320" y1="116" x2="286" y2="136" />  
<line x1="550" y1="98" x2="550" y2="56" /><line x1="539" y1="114" x2="498" y2="130" />  
<path d="M563.7 113.6L562.1 117.2 M573.3 116.4L571.1 122 M582.9 119.3L579.9 126.7 M592.6 122.3L588.8 131.5 M602.2 125.2L597.6 136.2" />  
<line x1="190" y1="328" x2="190" y2="284" /><line x1="190" y1="352" x2="190" y2="398" /><line x1="178" y1="340" x2="134" y2="340" />  
<path d="M201.2 331.4L203.2 334.8 M209.4 325.6L212.4 330.8 M217.6 319.8L221.6 326.8 M226 314L230.8 322.8 M234.2 308.3L240 318.7" />  
<line x1="470" y1="328" x2="470" y2="284" /><line x1="470" y1="352" x2="470" y2="398" />  
<path d="M481.2 331.4L483.2 334.8 M489.4 325.6L492.4 330.8 M497.6 319.8L501.6 326.8 M506 314L510.8 322.8 M514.2 308.3L520 318.7" />  
<path d="M458.8 331.4L456.8 334.8 M450.6 325.6L447.6 330.8 M442.4 319.8L438.4 326.8 M434 314L429.2 322.8 M425.8 308.3L420 318.7" />  
</g>  
<g fill="currentColor">  
<polygon points="555,120 585,158 572,166" />  
<polygon points="200,346 242,363 235,375" />  
<polygon points="480,346 521,361 514,373" />  
<polygon points="460,346 419,361 426,373" />  
</g>  
<g fill="currentColor" font-size="16" text-anchor="middle" dominant-baseline="middle">  
<text x="110" y="110">A</text><text x="46" y="110">X</text><text x="174" y="110">X</text>  
<text x="330" y="110">A</text><text x="330" y="48">X</text><text x="386" y="143">X</text><text x="274" y="143">X</text>  
<text x="550" y="110">A</text><text x="550" y="44">X</text><text x="487" y="135">X</text><text x="586" y="173">X</text><text x="613" y="137">X</text>  
<text x="190" y="340">A</text><text x="190" y="272">X</text><text x="190" y="411">X</text><text x="123" y="340">X</text><text x="249" y="376">X</text><text x="249" y="308">X</text>  
<text x="470" y="340">A</text><text x="470" y="272">X</text><text x="470" y="411">X</text><text x="529" y="374">X</text><text x="411" y="374">X</text><text x="529" y="308">X</text><text x="411" y="308">X</text>  
<text x="110" y="205">2: linear</text>  
<text x="330" y="205">3: trigonal planar</text>  
<text x="550" y="205">4: tetrahedral</text>  
<text x="190" y="442">5: trigonal bipyramidal</text>  
<text x="470" y="442">6: octahedral</text>  
</g>  
</svg>

| Domains | Electron-domain geometry | Ideal angles | How to draw it |
| --- | --- | --- | --- |
| 2 | Linear | 180° | 2 lines, opposite |
| 3 | Trigonal planar (flat triangle) | 120° | 3 lines in a Y |
| 4 | Tetrahedral | 109.5° | 2 lines, 1 wedge, 1 hash |
| 5 | Trigonal bipyramidal | 90° and 120° | 3 lines, 1 wedge, 1 hash |
| 6 | Octahedral | 90° | 2 lines, 2 wedges, 2 hashes |

A **bipyramid** is two pyramids joined base to base. Here, three domains form a flat triangle, one points straight up and one straight down. An **octahedron** has eight faces but *six corners*, which is why it goes with six domains. In the 5 and 6 arrangements, directly opposite domains are also 180° apart.

**Arrow check:** draw equal arrows from A toward every domain. In all five arrangements they add to zero. This checks balance, but it does not prove maximum separation: a flat cross also adds to zero and still loses to the tetrahedron.

#### The procedure

```mermaid
flowchart TD
    A["Formula or ion"] --> B["Draw the Lewis structure"]
    B --> C["Choose ONE central atom"]
    C --> D["Count bonded neighbours: single, double or triple = 1 each"]
    C --> E["Count lone pairs on that atom: 1 each"]
    D --> F["Add to get the number of domains"]
    E --> F
    F --> G["Name the geometry and its ideal angles"]
    G --> H["Draw with lines, wedges and hashes"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: ammonia, NH₃

**Step 1. Count valence electrons.** N gives 5 and three H give 3, for a total of 8. *Why:* only these electrons are available to form domains.

**Step 2. Build the Lewis structure.** Three N–H bonds use 6 electrons. The remaining 2 form a lone pair on N, because each H already has its duet.

```
    ..
H — N — H
|
    H
```

**Step 3. Count domains on N.** 3 bonded neighbours + 1 lone pair = **4**. *Why:* the lone pair is negative charge in N's valence shell, so it repels the bonding pairs and needs its own direction.

**Step 4. Name it.** Four domains are **tetrahedral**, with an ideal angle of **109.5°**.

**Step 5. Draw it.** Use two lines, one wedge and one hash, with the lone pair in one of the four directions.

**Figure: the four domains of NH₃ (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 220 180" width="55%" role="img">  
<title>NH3 electron domains (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="2" fill="none">  
<line x1="110" y1="78" x2="110" y2="36" /><line x1="99" y1="94" x2="58" y2="110" />  
<path d="M123.7 93.6L122.1 97.2 M133.3 96.4L131.1 102 M142.9 99.3L139.9 106.7 M152.6 102.3L148.8 111.5 M162.2 105.2L157.6 116.2" />  
</g>  
<g fill="currentColor">  
<polygon points="115,100 145,138 132,146" />  
<circle cx="104" cy="25" r="3" /><circle cx="116" cy="25" r="3" />  
</g>  
<g fill="currentColor" font-size="16" text-anchor="middle" dominant-baseline="middle">  
<text x="110" y="90">N</text><text x="47" y="115">H</text><text x="146" y="155">H</text><text x="173" y="117">H</text>  
</g>  
</svg>

> [!question] Faded Example 1: methanal, CH₂O  
> The Lewis structure has C in the middle, a double bond to O, two single bonds to H, and two lone pairs on O. Find (a) the number of domains on **C**, (b) the geometry and ideal angle, and (c) a drawing.

> [!check]- Answer & Why  
> (a) **3 domains:** C=O counts once, plus two C–H bonds. C has no lone pairs. O's lone pairs belong to O, so they do not count around C.  
> (b) **Trigonal planar, 120°**, because three directions are farthest apart in a flat Y.  
> (c) Three lines from C at about 120°: one double line to O and one single line to each H. No wedges are needed because everything lies in one plane.

> [!question] Faded Example 2: ozone, O₃  
> Draw the Lewis structure yourself. Then give the domain count, geometry and ideal angle for the **central** O.

> [!check]- Answer & Why  
> There are $3 \times 6 = 18$ valence electrons. One valid structure is O=O–O, with two lone pairs on the double-bonded end O, three on the single-bonded end O and **one on the central O**.  
> Central O: 2 bonded neighbours + 1 lone pair = **3 domains**, so **trigonal planar** with an ideal angle of **120°**.  
> The other resonance contributor swaps the double bond to the other side, and the count is still 3.

> [!question] Faded Example 3: sulfur hexafluoride, SF₆  
> Starting from the formula only, find the domain count on S, name the geometry, give the angle and draw it.

> [!check]- Answer & Why  
> There are $6 + 6(7) = 48$ valence electrons. Six S–F bonds use 12, and the other 36 give three lone pairs to each F, leaving none on S.  
> **6 domains: octahedral, 90°** (opposite pairs 180°). Draw F straight up and down with lines, two F on wedges and two on hashes. S has an expanded octet, which is why six domains are possible.

#### Misconception repair

**Wrong idea 1: "A double bond is two domains, and a triple bond is three."**

CO₂ (O=C=O) would then have four domains on C and be tetrahedral. In fact it is **linear**. C has two bonding regions, so two domains. In HCN (H–C≡N), C also has two domains and a 180° angle. The pairs within a multiple bond are held between the same two nuclei, so they cannot swing off in separate directions.

**Wrong idea 2: "The geometry follows the number of attached atoms."**

| Molecule | Atoms attached to centre | Lone pairs on centre | Domain geometry | Ideal angle |
| --- | --- | --- | --- | --- |
| CO₂ | 2 | 0 | Linear | 180° |
| H₂O | 2 | 2 | Tetrahedral | 109.5° |
| BF₃ | 3 | 0 | Trigonal planar | 120° |
| NH₃ | 3 | 1 | Tetrahedral | 109.5° |

Equal numbers of atoms can give different geometries. **Count domains, lone pairs included.**

### Exit Check (Production & Transfer)

Answer all four on paper before opening any key.

> [!question] 1. Explain the cause  
> A classmate says, "CO₂ has four shared pairs on carbon, so its angle is 109.5°." Correct this in two or three sentences using charge and energy.

> [!check]- Answer & Why  
> The four pairs are grouped into two double bonds, and each group is confined between C and one O, giving only **two domains**. Two negative regions have the lowest repulsion energy when they are farthest apart, on opposite sides of carbon. The angle is **180°**.

> [!question] 2. Transfer: more than one central atom  
> Ethanoic acid gives vinegar its sour taste. Name the domain geometry and ideal angle at each of the two carbons and at the O that carries the H.
>
> 
>
> ```
>       H      :O:
|       ‖      ..
>   H — C ————— C ———— O — H
|              ..
>       H
> ```

> [!check]- Answer & Why
>
> - **Left C:** 4 bonding regions, so **tetrahedral, 109.5°**.
> - **Middle C:** 3 bonding regions (C, double-bonded O, single-bonded O), so **trigonal planar, 120°**.
> - **O of O–H:** 2 bonds + 2 lone pairs, so **tetrahedral**, with an ideal C–O–H angle of **109.5°**.
>
> VSEPR handles one central atom at a time, so one molecule can contain several geometries.

> [!question] 3. Transfer: an unfamiliar formula  
> Xenon difluoride, XeF₂, has two F atoms bonded to Xe. Find the domain count on Xe and name the domain geometry.

> [!check]- Answer & Why  
> There are $8 + 2(7) = 22$ valence electrons. Two bonds use 4 and the lone pairs on F use 12, leaving 6, or **three lone pairs**, on Xe.  
> $2 + 3 = 5$ domains, so **trigonal bipyramidal** (ideal angles 90° and 120°). Counting only the two atoms would miss three of the five domains.

> [!question] 4. Connect to stoichiometry  
> $6.87\ \text{g}$ of PCl₃ reacts with excess Cl₂: PCl₃ + Cl₂ → PCl₅ (all gases at reaction temperature).  
> (a) By hand, find the theoretical mass of PCl₅. Use P = 30.97 and Cl = 35.45 g/mol.  
> (b) How does the domain geometry on P change?

> [!check]- Answer & Why  
> **(a)** The equation is balanced (1 P and 5 Cl on each side), so the mole ratio PCl₃ : PCl₅ is 1 : 1. Molar masses are 137.32 and 208.22 g/mol.
>
> $$
> 6.87\ \text{g PCl}_3 \times \frac{1\ \text{mol PCl}_3}{137.32\ \text{g PCl}_3} \times \frac{1\ \text{mol PCl}_5}{1\ \text{mol PCl}_3} \times \frac{208.22\ \text{g PCl}_5}{1\ \text{mol PCl}_5} = 10.4\ \text{g PCl}_5
> $$
>
> **(b)** In PCl₃, P has 3 bonds + 1 lone pair = 4 domains (**tetrahedral**). In PCl₅ it has 5 bonds = 5 domains (**trigonal bipyramidal**). The lone pair's electrons become part of the new bonding.

### Retention Anchors

**Core primitives**

- One **domain** = one bonding region (single, double or triple) **or** one lone pair on the central atom.
- 2 linear (180°), 3 trigonal planar (120°), 4 tetrahedral (109.5°), 5 trigonal bipyramidal (90°, 120°), 6 octahedral (90°).
- Line = in the page; solid wedge = toward you; hashed wedge = away from you.

**Causal chain**

Valence electrons are negative and obey Pauli exclusion → domains repel → they move as far apart as they can around the nucleus → lower energy → a predictable geometry.

**Boundary conditions**

- Apply VSEPR to **one central atom at a time**.
- The angles here are **ideal** values that treat all domains as alike. Measured angles can differ.
- It is **least reliable for transition-metal and heavy centres**. For example, [PtCl₄]²⁻ is a flat cross, and [TeCl₆]²⁻ is a regular octahedron even though counting predicts seven domains.
- It does not describe the packing of ions in a solid such as NaCl.
- Species with an unpaired electron, such as NO₂, need more care than this counting rule gives.
