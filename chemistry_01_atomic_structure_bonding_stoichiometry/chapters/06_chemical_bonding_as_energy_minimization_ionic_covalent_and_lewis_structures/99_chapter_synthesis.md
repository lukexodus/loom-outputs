## Chapter 6 Synthesis: Chemical Bonding as Energy Minimization: Ionic, Covalent, and Lewis Structures

**[Unverified] This label covers the entire response.** I built it from your unit anchors and my background chemistry knowledge, without checking it against an external source. The practice scenarios are newly written.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Charges: unlike attract, like repel"] --> B["Net energy curve between atoms or ions"]
    B --> C["Minimum: position = bond length, depth = bond energy"]
    V["Valence electrons (Lewis dots)"] --> D{"Which arrangement lowers energy?"}
    C --> D
    D -->|"Typical metal + nonmetal"| E["Electron transfer makes ions"]
    D -->|"Typical nonmetal + nonmetal"| F["Electron sharing makes covalent bonds"]
    E --> G["Extended lattice pays back the cost of making ions"]
    G --> H["Charge neutrality gives the formula ratio"]
    G --> I["Lattice strength scales with q1 q2 / r"]
    F --> J["Count V, build skeleton, fill octets"]
    J --> K["Bond order affects length and strength"]
    J --> L["Formal charge ranks candidate structures"]
    L --> M["Equivalent candidates: resonance hybrid"]
    J --> N["Octet exceptions"]
    H --> S["Subscripts and coefficients give mole ratios"]
    F --> S
    S --> T["grams to moles to grams or kJ"]
```

**How to read it:** energy explains *why* a bond forms. Lewis structures and formulas are the *bookkeeping* for what forms. Moles connect that bookkeeping to amounts you can weigh.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Ionic lattice **B:** Covalent molecule | Ions are held in an extended alternating array (NaCl) | Atoms share pairs within a distinct unit (H₂O) | Calling NaCl a molecule |
| **A:** Bond energy **B:** Lattice energy | You are separating two covalently bonded atoms | You are dealing with a whole ionic solid and its separated gaseous ions | Treating one Na–Cl "bond" as the whole story |
| **A:** Ionic charge **B:** Formal charge | You are describing an ion (Mg²⁺) | You are comparing Lewis drawings (N in NO₃⁻) | Reading formal charge as measured charge |
| **A:** q₁q₂/r comparison **B:** Bond-order comparison | Ionic solids have the same ion ratio and structure | You compare bonds between the same two elements (C–C, C=C, C≡C) | Using either rule outside its limits |
| **A:** Resonance **B:** Different compounds | Only electron positions differ between drawings | Atoms are connected differently | Picturing the molecule flipping between drawings |
| **A:** Nitride, N³⁻ **B:** Azide, N₃⁻ | One N atom has gained three electrons | Three bonded N atoms share an overall 1− charge | Confusing a charge with a subscript |
| **A:** Breaking a bond **B:** Forming a bond | Energy goes in | Energy comes out | Saying that breaking releases energy |

### Interleaved Practice Set

Try each one before opening the answer. After answering, say *why* in your own words. If you can't, use the "Stuck?" pointer to go back one step.

> [!question] Problem 1: Two claims in a lab notebook  
> A student writes: (i) "Breaking the bonds in 1.00 g of H₂ releases energy." (ii) "Pushing two H atoms closer than 74 pm keeps lowering the energy."  
> Correct both claims. Then calculate the energy involved in (i), and the energy per single H–H bond. Use H–H = 436 kJ/mol and H₂ = 2.016 g/mol.

> [!check]- Answer & Why  
> **(i)** Breaking bonds *absorbs* energy.
>
> - Moles of H₂: 1.00 g ÷ 2.016 g/mol = 0.496 mol
> - Energy absorbed: 0.496 mol × 436 kJ/mol = **216 kJ**
> - Per bond: 436,000 J/mol ÷ 6.022 × 10²³ /mol = **7.24 × 10⁻¹⁹ J**
>
> **(ii)** 74 pm is the energy minimum. Closer than that, repulsion grows faster than attraction, so the energy *rises*.
>
> **Stuck?** Sketch the energy curve first and mark the minimum.

> [!question] Problem 2: A fertilizer ingredient  
> Calcium nitrate contains Ca²⁺ and NO₃⁻ ions.  
> (a) Write its formula.  
> (b) Draw NO₃⁻ and assign formal charges.  
> (c) Are the three N–O bonds different lengths?  
> (d) How many moles of oxygen atoms are in 0.50 mol of calcium nitrate?

> [!check]- Answer & Why  
> **(a)** Ca(NO₃)₂. One 2+ ion balances two 1− ions.
>
> **(b)** V = 5 + 3(6) + 1 = **24 electrons**. N is central, with one N=O and two N–O bonds. Complete every octet.
>
> - N: 5 − 0 − 4 = **+1**
> - Double-bonded O: 6 − 4 − 2 = **0**
> - Each single-bonded O: 6 − 6 − 1 = **−1**
> - Sum: +1 + 0 − 1 − 1 = −1, which matches the ion.
>
> **(c)** No. The double bond can be placed on any of the three O atoms. The real ion is one hybrid with three equal bonds, each of average order 4/3.
>
> **(d)** Each formula unit has 2 × 3 = 6 O atoms, so 0.50 × 6 = **3.0 mol O atoms**.
>
> **Note:** this one compound has covalent bonds *inside* nitrate and ionic attraction *between* nitrate and calcium.
>
> **Stuck?** For (a), balance charges. For (b), count V before drawing anything.

> [!question] Problem 3: Burning magnesium in nitrogen  
> Magnesium reacts with N₂ to form an ionic solid.  
> (a) Predict the formula.  
> (b) Draw N₂ and explain why its bond is hard to break.  
> (c) What mass of Mg reacts with 14.0 g of N₂, and what mass of product forms? Use Mg = 24.31 g/mol and N = 14.01 g/mol.

> [!check]- Answer & Why  
> **(a)** Mg²⁺ and N³⁻ give **Mg₃N₂** (+6 and −6).
>
> **(b)** V = 10, giving :N≡N:. Three shared pairs make a short, strong bond.
>
> **(c)** The balanced equation is 3 Mg + N₂ → Mg₃N₂.
>
> - N₂: 14.0 ÷ 28.02 = 0.500 mol
> - Mg: 3 × 0.500 = 1.50 mol, and 1.50 × 24.31 = **36.4 g**
> - Product: 0.500 mol × 100.95 g/mol = **50.4 g**
> - Check: 14.0 g + 36.4 g = 50.4 g, so mass is conserved.
>
> **Stuck?** Get the formula right, then balance the equation, then convert to moles.

> [!question] Problem 4: Same partner, different behavior  
> (a) Rank NaF, MgO, and KBr by lattice strength. All three have the same 1:1 structure type. Approximate values of r₊ + r₋ are: NaF 235 pm, MgO 212 pm, KBr 334 pm.  
> (b) CO also has a 1:1 formula. Why doesn't it belong in this ranking? Draw it and assign formal charges.

> [!check]- Answer & Why  
> **(a)** **MgO > NaF > KBr**
>
> - MgO: (2 × 2)/212 = 0.0189
> - NaF: (1 × 1)/235 = 0.0043
> - KBr: (1 × 1)/334 = 0.0030
>
> These numbers are for comparison only. They are not energies in kJ/mol.
>
> **(b)** CO is a covalent molecule, not an ionic lattice. V = 10, giving :C≡O:.
>
> - C: 4 − 2 − 3 = **−1**
> - O: 6 − 2 − 3 = **+1**
>
> This drawing keeps both octets even though the formal charges look unfavorable. It does not mean that O carries a measured +1 charge.
>
> **Stuck?** First ask whether you have ions in a lattice or atoms sharing electrons.

### Novel Transfer Challenge

> [!question] Inside an airbag  
> Some airbag designs have used sodium azide, NaN₃, which rapidly decomposes:
>
> 2 NaN₃(s) → 2 Na(s) + 3 N₂(g)
>
> The azide ion, N₃⁻, has its three N atoms in a row.  
> (a) What kinds of bonding or attraction are present in solid NaN₃?  
> (b) Compare the drawings [N=N=N]⁻ and [N≡N−N]⁻, with lone pairs added to complete the octets. Which contributes more?  
> (c) What mass of N₂ forms from 65.0 g of NaN₃ (65.02 g/mol)?  
> (d) The reaction releases energy. What does that tell you about the energy spent compared with the energy recovered?

> [!check]- Answer & Why  
> **(a)** There is ionic attraction between Na⁺ and N₃⁻, and covalent bonding within N₃⁻.
>
> **(b)** V = 3(5) + 1 = **16 electrons**.
>
| Drawing | Formal charges, left to right | Assessment |
| --- | --- | --- |
| [N=N=N]⁻ | −1, +1, −1 | Less charge separation, so it contributes more |
| [N≡N−N]⁻ | 0, +1, −2 | Contributes less |
>
> The mirror image, [N−N≡N]⁻, is also a contributor. The ion is a single hybrid of these drawings.
>
> **(c)**
>
> - NaN₃: 65.0 ÷ 65.02 = 1.00 mol
> - N₂: 1.00 × 3/2 = 1.50 mol
> - Mass: 1.50 × 28.02 = **42.0 g of N₂**
>
> **(d)** More energy is released in forming the products than is spent pulling the reactant apart. Breaking still costs energy.
>
> **Boundary:** this chapter's tools don't tell you *how much* energy is released or *how fast* the reaction goes. Those need more data and later ideas.
>
> **Stuck?** Work in this order: identify the ions, count electrons, compare formal charges, then use mole ratios.

**Ready to move on?** You should be able to explain, without notes, why NaCl, H₂, and NO₃⁻ each need a somewhat different description even though energy lowering underlies all three.
