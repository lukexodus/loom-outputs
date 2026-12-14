## Molecular Polarity: Summing Bond Dipoles by Symmetry

### Advance Organizer

**Where you are:** Chapter 7, Molecular Geometry and Polarity, unit 46 of 50.

**What you bring:**

- **Bond polarity (ch07.it01):** when two bonded atoms differ in electronegativity, the shared electrons sit closer to the stronger puller, giving that end a partial negative charge (δ⁻) and the other a partial positive charge (δ⁺).
- **Five and six domains (ch07.it04):** electron domains spread as far apart as possible, and in five-domain shapes lone pairs take the equatorial (around-the-middle) sites.
- **Adding arrows (ch00.it08):** arrows add head to tail, and equal arrows in a symmetric arrangement add to zero.

**Problem solved here:** you can already tell whether each *bond* is lopsided. Now you will decide whether the *whole molecule* is lopsided.

Two terms to learn first:

- A **polar molecule** has one side that is δ⁻ overall and another that is δ⁺ overall. A **nonpolar molecule** does not.
- A **dipole** is a separation of positive and negative charge. We draw it as an arrow pointing toward the δ⁻ end.

> [!question] Entry Prediction  
> CO₂ and SO₂ each have one central atom and two oxygen atoms. All their bonds are polar (electronegativity differences: C–O = 0.89, S–O = 0.86).
>
> Are both molecules polar, both nonpolar, or one of each? Write your choice **and a one-sentence cause** before opening the answer.

> [!check]- Answer & Why  
> **One of each: CO₂ is nonpolar and SO₂ is polar.**
>
> Carbon in CO₂ has two electron domains and no lone pair, so the molecule is linear. The two bond arrows point in opposite directions and cancel.
>
> Sulfur in SO₂ has three domains, one of them a lone pair, so the molecule is bent (about 119°). The two bond arrows no longer point opposite ways, so something is left over.
>
> If you predicted from the pattern "XO₂" alone, you skipped the step that decides the answer: **shape**.

---

### Concrete-to-Abstract Model

#### 1. Concrete: a ring and two ropes

Put a ring on a table. Two people pull it with equal strength.

- **Pulling in exactly opposite directions:** the ring stays put. The pulls cancel.
- **Pulling at an angle to each other:** the ring slides along the middle line between the ropes. The sideways parts cancel, but the forward parts add.

Bond dipole arrows add the same way. They are not ropes, but both are **vectors** (quantities with a size and a direction).

#### 2. Representational: CO₂ versus H₂O

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" font-family="sans-serif" font-size="15" fill="currentColor" stroke="currentColor">  
 <title>Bond dipoles cancel in linear CO2 and add in bent water (svg_diagram)</title>  
 <g stroke="none" text-anchor="middle">  
 <text x="110" y="25">CO₂ (linear)</text>  
 <text x="40" y="105">O</text><text x="110" y="105">C</text><text x="180" y="105">O</text>  
 <text x="110" y="145">arrows cancel: net = 0</text>  
 <text x="320" y="25">H₂O (bent)</text>  
 <text x="320" y="85">O</text><text x="255" y="145">H</text><text x="385" y="145">H</text>  
 <text x="320" y="180">net arrow points to O</text>  
 <text x="530" y="25">Water, head to tail</text>  
 <text x="568" y="140">1</text><text x="568" y="85">2</text><text x="505" y="110">sum</text>  
 <text x="530" y="180">sideways parts cancel</text>  
 </g>  
 <g stroke-width="2" fill="none">  
 <path d="M52,97 H98 M52,103 H98 M122,97 H168 M122,103 H168" />  
 <path d="M310,87 L265,130 M330,87 L375,130" />  
 <path d="M100,75 H52" marker-end="url(#ah)" />  
 <path d="M120,75 H168" marker-end="url(#ah)" />  
 <path d="M248,118 L299,78" marker-end="url(#ah)" />  
 <path d="M392,118 L341,78" marker-end="url(#ah)" />  
 <path d="M320,150 V100" stroke-width="5" marker-end="url(#ah)" />  
 <path d="M530,150 L581,110" marker-end="url(#ah)" />  
 <path d="M581,110 L530,70" marker-end="url(#ah)" />  
 <path d="M530,150 V70" stroke-width="5" marker-end="url(#ah)" />  
 </g>  
</svg>

**Figure 1 (svg_diagram).** Thin arrows are bond dipoles, each pointing toward δ⁻. Thick arrows are their sum.

The adding-up of all these arrows is called the **molecular dipole** (or net dipole).

#### 3. Why this works: where the charge is centred

Think of two "balance points": the average position of all the positive charge (nuclei) and the average position of all the negative charge (electrons).

- In CO₂, both oxygens pull electron density outward equally, in opposite directions. The negative balance point stays on the carbon, on top of the positive one. Neither side of the molecule is δ⁻ overall.
- In H₂O, both pulls have a part aimed toward the oxygen side. The negative balance point shifts that way, away from the positive one. The molecule has a δ⁻ side (O) and a δ⁺ side (the H's).

The net arrow is a record of that separation.

#### 4. The procedure

```mermaid
flowchart TD
    A["Formula"] --> B["Lewis structure: count valence electrons"]
    B --> C["3D shape: count domains, place lone pairs"]
    C --> D["Bond arrows: point to the more electronegative atom"]
    D --> E["Add arrows in 3D, noting lone pairs on the centre"]
    E --> F{"Anything left over?"}
    F -- "No" --> G["Nonpolar"]
    F -- "Yes" --> H["Polar: net arrow points to the δ− side"]
```

#### 5. The invariant

$$
\vec{\mu}_{\text{molecule}} = \vec{\mu}_1 + \vec{\mu}_2 + \vec{\mu}_3 + \dots
$$

Here $\vec{\mu}$ ("mu") means a dipole arrow. A nonpolar molecule has $\vec{\mu}_{\text{molecule}} = 0$.

A **lone pair** on the central atom is negative charge sitting off to one side of that nucleus. In our model it gets its own arrow, pointing from the nucleus toward the pair.

#### 6. When symmetry gives exactly zero

If all outer atoms are the **same element** and sit in one of these arrangements, the arrows cancel:

| Shape | Example | Why the sum is zero |
| --- | --- | --- |
| Linear | CO₂ | two opposite arrows |
| Trigonal planar | BF₃ | three equal arrows 120° apart |
| Tetrahedral | CCl₄ | four equal arrows toward the corners (proof below) |
| Trigonal bipyramidal | PCl₅ | an opposite pair, plus a 120° set of three |
| Octahedral | SF₆ | three opposite pairs |
| Square planar | XeF₄ | two opposite pairs; its two lone pairs are also opposite |

**The tetrahedron, checked by hand.** Point one C–Cl arrow straight up, with length 1. The other three tilt downward. On a 3D model, each has a downward part equal to ⅓ of its length.

$$
\text{up: } 1 \qquad \text{down: } \tfrac13 + \tfrac13 + \tfrac13 = 1
$$

Up and down cancel. The three sideways parts are equal and 120° apart, so they cancel too.

**What breaks the symmetry:**

1. **A lone pair** that leaves the atoms arranged unevenly (H₂O, NH₃, SF₄).
2. **Unlike outer atoms** (substituents) that give unequal arrows with nothing equal to oppose them (CHCl₃).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: CHCl₃ compared with CCl₄

| Step | CHCl₃ | Cause or reason |
| --- | --- | --- |
| 1. Valence electrons | 4 + 1 + 3(7) = **26** | C gives 4, H gives 1, each Cl gives 7 |
| 2. Lewis structure | C bonded to 1 H and 3 Cl; 3 lone pairs on each Cl | 8 electrons in bonds, 18 in lone pairs |
| 3. Shape | AX₄, **tetrahedral** | four domains repel to the corners; no lone pair on C |
| 4. C–Cl arrows | point **C → Cl** | Cl (3.16) pulls harder than C (2.55) |
| 5. C–H arrow | points **H → C** | C (2.55) pulls harder than H (2.20) |

**Step 6, add the arrows.** Put H at the top. Let each C–Cl arrow have length $c$ and the C–H arrow length $h$.

- The three C–Cl sideways parts cancel.
- Their downward parts give $\tfrac13 c + \tfrac13 c + \tfrac13 c = c$.
- The C–H arrow runs from H down to C, so it adds another $h$ downward.

$$
\text{net} = c + h \text{ (downward)} \neq 0
$$

**Verdict:** CHCl₃ is **polar**. The net arrow runs from the H side toward the three-Cl face.

**CCl₄ for contrast:** the top atom is now Cl, so the top arrow points *up* with length $c$. It exactly cancels the $c$ downward from the other three. CCl₄ is **nonpolar**, although all four of its bonds are polar.

#### Faded example 1: NH₃

Given: 8 valence electrons, three N–H bonds, one lone pair on N. Electronegativities: N = 3.04, H = 2.20.

> [!question] Complete steps 3 to 6  
> Put the lone pair at the top. State the shape, the direction of each bond arrow, the direction of the lone-pair arrow, and the verdict.

> [!check]- Answer & Why
>
> - **Shape:** AX₃E, trigonal pyramidal. Four domains, one of them a lone pair.
> - **Bond arrows:** H → N, because N pulls harder. All three tilt **upward**.
> - **Lone-pair arrow:** from N toward the pair, also **upward**.
> - **Sum:** sideways parts cancel; all upward parts add.
> - **Verdict:** **polar**, with δ⁻ on the lone-pair side of N.
>
> Three identical atoms did not give cancellation, because they all sit on the same side of N.

#### Faded example 2: SF₄ (less support)

> [!question] Run the whole procedure  
> Find the Lewis structure, the shape, and whether SF₄ is polar. Name the line the net arrow must lie along.

> [!check]- Answer & Why
>
> - **Electrons:** 6 + 4(7) = 34. Four bonds use 8, the F lone pairs use 24, and 2 remain as **one lone pair on S**.
> - **Shape:** AX₄E, **see-saw**. The lone pair takes an equatorial site, where it has more room.
> - **Arrows:** all S–F bond arrows point toward F. The two axial arrows point almost opposite ways and nearly cancel; their small leftover lies on the symmetry line. The two equatorial arrows add to an arrow pointing away from the lone pair. The lone-pair arrow points the opposite way.
> - **Verdict:** **polar**. The net arrow lies on the line through S that splits the equatorial F–S–F angle in half.
>
> Bond arrows and the lone-pair arrow compete along that line. Symmetry gives you the line, but not the size of the result.

#### Misconception repair

**Misconception 1: "Polar bonds always make a polar molecule."**

False. BF₃ has very polar bonds (difference 1.94) and is nonpolar. The arrows are large, but their sum is zero.

A related trap is "a lone pair always means polar." XeF₄ has two lone pairs on Xe and is nonpolar, because they sit opposite each other and the F arrows cancel in pairs.

**Misconception 2: "The formula pattern tells you the polarity."**

False. Compare pairs with matching patterns:

| Pattern | Nonpolar | Polar | What differs |
| --- | --- | --- | --- |
| XO₂ | CO₂ (linear) | SO₂ (bent) | lone pair on S |
| XF₃ | BF₃ (flat) | NF₃ (pyramid) | lone pair on N |
| XY₄ | CCl₄ (tetrahedral) | SF₄ (see-saw) | lone pair on S |

#### Boundary conditions

**Symmetry decides zero or nonzero, not how big.** Dipole size is measured in **debye (D)**; a larger number means a more lopsided molecule.

| Molecule | Measured dipole | Arrows in the model |
| --- | --- | --- |
| NH₃ | about 1.47 D | bond arrows and lone pair **reinforce** |
| NF₃ | about 0.23 D | bond arrows and lone pair **oppose** |

The two have the same shape, and N–F bonds are slightly more polar than N–H bonds (0.94 against 0.84). Yet NF₃ has a much smaller dipole. You cannot get this from bond polarity alone.

**Unlike atoms do not guarantee polarity.** If matching atoms still sit opposite each other, their arrows can cancel (see the exit check).

**Bond arrows from electronegativity are a simplified model.** Ozone, O₃, has bonds between identical atoms, yet it is polar (about 0.53 D). Its central and end atoms carry different formal charges, which electronegativity differences alone miss.

---

### Exit Check (Production & Transfer)

Work on paper, without looking back.

> [!question] 1. Causal explanation  
> CCl₄ and CH₂Cl₂ are both tetrahedral. Explain, using arrows and charge position, why only one is polar.

> [!check]- Answer & Why  
> In **CCl₄**, four equal arrows point to the corners and sum to zero. The centres of positive and negative charge coincide, so it is **nonpolar**.
>
> In **CH₂Cl₂**, the two C–Cl arrows point from C toward the Cl side. The two C–H arrows point from H toward C, which is also toward the Cl side, since the H's lie opposite. All four reinforce along that direction, and the sideways parts cancel in pairs. It is **polar**, with δ⁻ toward the Cl atoms.
>
> A flat drawing with the Cl atoms "across" from each other is misleading: in a tetrahedron, no two positions are 180° apart.

> [!question] 2. Unseen formulas  
> For BCl₃, PCl₃ and XeF₂, give the shape and decide polar or nonpolar.

> [!check]- Answer & Why
>
| Molecule | Electrons | Shape | Verdict and cause |
| --- | --- | --- | --- |
| BCl₃ | 24 | AX₃, trigonal planar | **Nonpolar:** three equal arrows 120° apart |
| PCl₃ | 26 | AX₃E, trigonal pyramidal | **Polar:** the three bond arrows share a direction; the lone pair opposes them but does not cancel them exactly |
| XeF₂ | 22 | AX₂E₃, linear | **Nonpolar:** two F arrows are opposite; three equatorial lone pairs are 120° apart |

> [!question] 3. Transfer: same formula, two arrangements  
> SF₄Cl₂ is octahedral. In arrangement A the two Cl atoms are opposite each other. In arrangement B they are next to each other (90° apart). Which is polar, and which way does its net arrow point?

> [!check]- Answer & Why  
> **A is nonpolar.** The Cl arrows cancel each other, and the four F arrows form two opposite pairs.
>
> **B is polar.** Of the three opposite pairs, one is F/F and cancels. The other two are each F opposite Cl. The S–F arrow is larger (difference 1.40 against 0.58), so each of these pairs leaves a piece pointing toward F. The net arrow points between those two F atoms, away from the two Cl atoms.
>
> The formula is identical; **position** decides the sum.

> [!question] 4. By hand: mass, limiting reagent, then polarity  
> 12.4 g of P₄ reacts with 35.5 g of Cl₂ to form PCl₃. Balance the equation. Find the limiting reagent, the theoretical yield of PCl₃, and the mass of excess reactant left. Is the product polar?
>
> Molar masses (g/mol): P₄ = 123.90, Cl₂ = 70.90, PCl₃ = 137.32.

> [!check]- Answer & Why  
> **Balance:**
>
> $$
> \text{P}_4 + 6\,\text{Cl}_2 \rightarrow 4\,\text{PCl}_3
> $$
>
> **Moles:**
>
> $$
> n(\text{P}_4) = \frac{12.4}{123.90} = 0.10008 \text{ mol} \qquad n(\text{Cl}_2) = \frac{35.5}{70.90} = 0.50071 \text{ mol}
> $$
>
> **Limiting reagent** (moles ÷ coefficient): P₄ gives 0.1001 and Cl₂ gives 0.0835. **Cl₂ is limiting.**
>
> **Yield:**
>
> $$
> 0.50071 \times \frac{4}{6} \times 137.32 = 45.8 \text{ g PCl}_3
> $$
>
> **Excess P₄:**
>
> $$
> 12.4 - \left(\frac{0.50071}{6} \times 123.90\right) = 12.4 - 10.34 = 2.1 \text{ g}
> $$
>
> **Mass check:** 35.5 g + 10.34 g = 45.84 g, which matches the product.
>
> **Polarity:** PCl₃ is **polar**. The lone pair on P makes it a pyramid, so the three P–Cl arrows cannot cancel.

---

### Retention Anchors

**Core primitives**

- Bond dipole: an arrow toward the atom that pulls electrons harder.
- Molecular dipole: the vector sum over the 3D molecule.
- Nonpolar: the sum is zero. Polar: the sum is not zero.

**Causal chain**

Valence electrons → Lewis structure → domain repulsion → shape → arrow directions → sum → polarity

**Symmetry shortcuts**

- Identical outer atoms in a linear, trigonal planar, tetrahedral, trigonal bipyramidal, octahedral or square planar arrangement: **nonpolar**.
- An uneven lone pair or an unopposed unlike atom: **check for a leftover arrow**.

**Boundaries**

- Symmetry tells you zero or nonzero, not magnitude.
- Lone pairs can reinforce the bond arrows (NH₃) or oppose them (NF₃).
- Never judge from the formula alone or from a flat drawing.
