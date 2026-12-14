## Formal Charge, Resonance, and Octet Exceptions

### Advance Organizer

**Position:** Chapter 6, chemical bonding as energy minimization (unit 41 of 50).

**Prerequisite refresher:** To draw a Lewis structure, you count the valence (outer-shell) electrons, adjust for ion charge, join the atoms with single bonds, place lone pairs (unshared pairs), and turn lone pairs into multiple bonds where an atom is short of electrons.

**The problem:** That procedure can leave you with three kinds of trouble.

| Trouble | Tool in this unit |
| --- | --- |
| Two or more different structures use the right number of electrons | **Formal charge** helps you choose |
| Several equally good structures exist, and none matches experiment alone | **Resonance** combines them |
| No sensible structure gives every atom eight electrons | **Octet exceptions** tell you when that is acceptable |

> [!question] Entry Prediction  
> A Lewis structure of ozone, O₃, shows one O=O double bond and one O–O single bond. Typical lengths are about 121 pm for the double bond and 148 pm for the single bond (1 pm = 10⁻¹² m).
>
> What will an experiment find? Commit to one answer and write your reason.
>
> - **A.** One bond near 121 pm and one near 148 pm
> - **B.** Two identical bonds with a length in between
> - **C.** Two identical bonds, both near 121 pm

> [!check]- Answer & Why  
> **B.** Both bonds measure about 128 pm. The two ends of O–O–O are equivalent, and nothing makes the left side the "double" side. A single Lewis drawing has to put the second shared pair somewhere, but the real molecule spreads it over both sides. If you chose A, you trusted the drawing as a picture of the molecule, which is the habit this unit repairs.

---

### Concrete-to-Abstract Model

#### 1. Formal charge: who gets which electron?

**Concrete case.** Carbon dioxide has 4 + 6 + 6 = 16 valence electrons. Both drawings below use all 16 and give every atom an octet (eight electrons around it).

```text
        ..          ..                              ..
 P:     O  =  C  =  O             Q:     : O  ≡  C  -  O :
        ··          ··                              ··
```

To compare them, do some bookkeeping. **Pretend every bond is shared exactly equally.** Each atom keeps all of its own lone electrons, plus one electron from each bond.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 180" role="img" style="max-width:420px;width:100%">  
<title>Splitting a bond to find formal charge (svg_diagram)</title>  
<text x="180" y="20" text-anchor="middle" font-size="12" fill="currentColor">Cut each shared pair down the middle (svg_diagram)</text>  
<circle cx="90" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="90" y="85" text-anchor="middle" font-size="16" fill="currentColor">C</text>  
<circle cx="240" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="240" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<circle cx="148" cy="80" r="4" fill="currentColor" />  
<circle cx="182" cy="80" r="4" fill="currentColor" />  
<line x1="165" y1="38" x2="165" y2="120" stroke="currentColor" stroke-dasharray="5 4" />  
<circle cx="233" cy="50" r="4" fill="currentColor" />  
<circle cx="247" cy="50" r="4" fill="currentColor" />  
<circle cx="233" cy="110" r="4" fill="currentColor" />  
<circle cx="247" cy="110" r="4" fill="currentColor" />  
<circle cx="270" cy="73" r="4" fill="currentColor" />  
<circle cx="270" cy="87" r="4" fill="currentColor" />  
<text x="180" y="145" text-anchor="middle" font-size="12" fill="currentColor">Single-bonded O in Q keeps 6 lone + 1 from the bond = 7</text>  
<text x="180" y="165" text-anchor="middle" font-size="12" fill="currentColor">A free O atom has 6, so formal charge = 6 − 7 = −1</text>  
</svg>

**The invariant.** *Formal charge* (FC) is the charge an atom would have if all bonds were shared equally:

$$
\text{FC} = V - N_{\text{nb}} - B
$$

- $V$ = valence electrons of the free atom
- $N_{\text{nb}}$ = nonbonding electrons on the atom (count electrons, not pairs)
- $B$ = number of bonds (bond lines) to the atom; a double bond counts as 2

| Atom | $V - N_{\text{nb}} - B$ | FC |
| --- | --- | --- |
| P: each O | 6 − 4 − 2 | 0 |
| P: C | 4 − 0 − 4 | 0 |
| Q: triple-bonded O | 6 − 2 − 3 | +1 |
| Q: C | 4 − 0 − 4 | 0 |
| Q: single-bonded O | 6 − 6 − 1 | −1 |

**Check every time:** the formal charges must add up to the overall charge, because each electron has been given to exactly one atom. P gives 0, and Q gives (+1) + 0 + (−1) = 0.

#### 2. Choosing the best candidate

| Guideline, in usual order | Physical reason |
| --- | --- |
| C, N, O, F never exceed 8 electrons | Their outer shell (n = 2) has one s and three p orbitals: 4 orbitals × 2 electrons = 8 |
| Prefer octets | A filled s and p set is usually a low-energy arrangement |
| Prefer the smallest formal charges | Separating + from − costs energy (Coulomb attraction) |
| Put negative FC on the more electronegative atom | That atom pulls harder on electrons, because of a higher $Z_{\text{eff}}/r^2$ |

For CO₂, **P wins**: all its formal charges are zero. Q puts +1 on oxygen, a strongly electron-attracting atom.

> [!question] Quick check  
> In the ammonium ion, NH₄⁺, nitrogen has four single bonds and no lone pairs. Find the FC on N and on each H, then verify the total.

> [!check]- Answer & Why  
> N: 5 − 0 − 4 = **+1**. Each H: 1 − 0 − 1 = **0**. The total is +1, matching the ion. Nitrogen brought 5 electrons, but equal sharing gives it only 4.

#### 3. Resonance: one structure, several drawings

**Concrete case.** Ozone has 18 valence electrons. There are two equally good ways to draw it.

```text
      ..     ..     ..                  ..     ..     ..
      O  =   O  -   O :               : O  -   O  =   O
      ··            ··                  ··            ··
              I                                 II
```

In I, the formal charges from left to right are 0, +1, −1. In II they are −1, +1, 0. Neither predicts two equal bonds.

The real molecule is a **resonance hybrid**: a single structure with features of both drawings. Each drawing is called a **contributor**. We write I ↔ II. The double-headed arrow means "these drawings together describe one thing." It is not a reaction arrow.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 150" role="img" style="max-width:420px;width:100%">  
<title>Ozone resonance hybrid (svg_diagram)</title>  
<text x="180" y="18" text-anchor="middle" font-size="12" fill="currentColor">The one real hybrid (svg_diagram)</text>  
<circle cx="60" cy="80" r="20" fill="none" stroke="currentColor" />  
<circle cx="180" cy="80" r="20" fill="none" stroke="currentColor" />  
<circle cx="300" cy="80" r="20" fill="none" stroke="currentColor" />  
<text x="60" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<text x="180" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<text x="300" y="85" text-anchor="middle" font-size="16" fill="currentColor">O</text>  
<line x1="81" y1="75" x2="159" y2="75" stroke="currentColor" stroke-width="2" />  
<line x1="81" y1="85" x2="159" y2="85" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<line x1="201" y1="75" x2="279" y2="75" stroke="currentColor" stroke-width="2" />  
<line x1="201" y1="85" x2="279" y2="85" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<text x="120" y="55" text-anchor="middle" font-size="12" fill="currentColor">order 1.5</text>  
<text x="240" y="55" text-anchor="middle" font-size="12" fill="currentColor">order 1.5</text>  
<text x="60" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC −½</text>  
<text x="180" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC +1</text>  
<text x="300" y="125" text-anchor="middle" font-size="12" fill="currentColor">FC −½</text>  
<text x="180" y="145" text-anchor="middle" font-size="11" fill="currentColor">Lone pairs omitted. Lines show connections, not 3D shape.</text>  
</svg>

The shared pair that moves between drawings is **delocalized**, meaning it is spread over more than two atoms.

**Why this lowers energy.** A longer guitar string can sound a lower note. In a similar way (this is an analogy), an electron wave with more room can settle into a lower-energy state. Spreading electrons out also reduces how strongly they crowd and repel each other.

**Invariant for equivalent contributors:**

$$
\text{bond order} = \frac{\text{total bonds across the equivalent links}}{\text{number of equivalent links}}
$$

For ozone this is $3/2 = 1.5$, which fits a length between single and double.

**Rules for legal contributors:** the atoms stay in the same places and the total electron count stays the same. Only lone pairs and the extra pairs in multiple bonds are reassigned.

#### 4. Octet exceptions

| Type | Example | Electrons around the central atom | FC on central atom | Cause |
| --- | --- | --- | --- | --- |
| **Incomplete** | BF₃ (24 valence e⁻) | B has 6 | 3 − 0 − 3 = 0 | B brings only 3 electrons |
| **Expanded** | SF₆ (48 valence e⁻) | S has 12 | 6 − 0 − 6 = 0 | S is in period 3, large enough for six neighbours |
| **Odd-electron** | NO (11 valence e⁻) | N has 7 | 5 − 3 − 2 = 0 | An odd total cannot all be paired |

```text
        ..                                  ..
      : F :                           .     ..
|                              N  =  O
  ..    |    ..                       ··     ··
: F  -  B  -  F :
  ··         ··                     NO: one unpaired electron on N
```

**BF₃: why not make a double bond?** A B=F bond would give boron an octet, but FC would become −1 on B and **+1 on F**, the most electronegative element. The usual choice is therefore six electrons on B. Its shortage explains why BF₃ readily accepts a lone pair: BF₃ + NH₃ → F₃B–NH₃.

**SF₆: why can sulfur do this when oxygen cannot?** Sulfur's outer electrons are in a larger shell, so more atoms fit around it. Older explanations rely heavily on sulfur's 3d orbitals, but calculations indicate that they contribute little. Simple Lewis drawings do not fully explain this bonding.

**NO: the leftover electron.** A species with an unpaired electron is called a **radical**, and many radicals are very reactive.

**Worked mass calculation.** What mass of SF₆ can form from 8.00 g of sulfur with excess fluorine?

1. Balance: S(s) + 3 F₂(g) → SF₆(g). There is 1 S and 6 F on each side.
2. Find moles of S: $8.00\ \text{g} \times \dfrac{1\ \text{mol}}{32.06\ \text{g}} = 0.2495\ \text{mol S}$
3. Use the mole ratio (1 SF₆ : 1 S), then the molar mass:

$$
0.2495\ \text{mol SF}_6 \times \frac{146.06\ \text{g}}{1\ \text{mol}} = 36.4\ \text{g SF}_6
$$

4. Check conservation: the F₂ used is $3 \times 0.2495 \times 38.00 = 28.45$ g, and 8.00 + 28.45 = 36.45 g, which agrees.

> [!question] Quick check  
> Classify CH₃, NH₃, and SF₄ as octet-obeying, incomplete, expanded, or odd-electron. Show the count around the central atom.

> [!check]- Answer & Why
>
> - **CH₃:** 7 valence electrons in total; C has 3 bonds and 1 unpaired electron, so 7 around it. **Odd-electron.**
> - **NH₃:** 3 bonds and 1 lone pair give 8. **Obeys the octet.**
> - **SF₄:** 34 valence electrons; S has 4 bonds and 1 lone pair, so 10 around it. **Expanded**, possible because S is in period 3.
>
> Counting the total first matters: after placing the F lone pairs in SF₄, two electrons remain, and they belong on S.

---

### Worked → Faded Practice + Misconception Repair

```mermaid
graph TD
    A["Draw a structure with the correct electron total"] --> B["Calculate FC on every atom"]
    B --> C{"Does the FC sum equal the overall charge?"}
    C -- "No" --> A
    C -- "Yes" --> D["Compare candidates: octets, small FC, negative FC on the more electronegative atom"]
    D --> E{"Are there several equivalent best structures?"}
    E -- "Yes" --> F["One hybrid: average bond order and FC"]
    E -- "No" --> G["Favor the best one; unequal contributors need unequal weight"]
```

#### Worked example: nitrate, NO₃⁻

| Step | Action | Why |
| --- | --- | --- |
| 1 | Count 5 + 3(6) + 1 = **24** electrons | The −1 charge means one extra electron |
| 2 | Put N in the center with three N–O bonds (6 used) | Atoms must be connected |
| 3 | Give each O three lone pairs (18 used) | All 24 are now placed |
| 4 | N has only 6, so convert one O lone pair into an N=O bond | N reaches 8 without new electrons |
| 5 | N: 5 − 0 − 4 = **+1** | Four bond lines |
| 6 | Double-bonded O: 6 − 4 − 2 = **0**; each single-bonded O: 6 − 6 − 1 = **−1** | Equal-sharing count |
| 7 | Sum: +1 + 0 − 1 − 1 = **−1** | Matches the ion |
| 8 | Draw three contributors, one with the double bond to each O | The three O atoms are equivalent |
| 9 | Bond order = 4/3 ≈ **1.33**; average FC on each O = −2/3 | Four bonds and −2 of charge are spread over three O atoms |

Could a second N=O bond remove the +1 on N? No. Nitrogen would need 10 electrons, but its n = 2 shell has room for only 8. All three measured N–O bonds are equal, about 124 pm.

#### Faded example: carbonate, CO₃²⁻

The setup is done for you: 4 + 18 + 2 = **24** electrons, C in the center, one C=O bond and two C–O bonds, with all octets complete.

> [!question] Finish it
>
> 1. Find the FC on C and on both kinds of O. Check the sum.
> 2. State the number of contributors, the C–O bond order, and the average FC on each O.
> 3. Heating calcium carbonate gives CaCO₃(s) → CaO(s) + CO₂(g). By hand, find the mass of CO₂ from 25.0 g CaCO₃. Molar masses in g/mol: CaCO₃ 100.09, CO₂ 44.01, CaO 56.08. Check mass conservation.

> [!check]- Answer & Why
>
> 1. C: 4 − 0 − 4 = **0**. Double-bonded O: **0**. Each single-bonded O: **−1**. The sum is −2, matching the ion.
> 2. **Three** contributors, because any of the three equivalent O atoms can hold the double bond. Bond order is **4/3**, and each O averages **−2/3**.
> 3. The equation is already balanced (1 Ca, 1 C, 3 O on each side).
>
>    $$
>    25.0\ \text{g} \times \frac{1\ \text{mol CaCO}_3}{100.09\ \text{g}} \times \frac{1\ \text{mol CO}_2}{1\ \text{mol CaCO}_3} \times \frac{44.01\ \text{g}}{1\ \text{mol CO}_2} = 11.0\ \text{g CO}_2
>    $$
>
>    The CaO formed is 0.2498 mol × 56.08 g/mol = 14.0 g, and 11.0 + 14.0 = 25.0 g.

#### Misconception repair

**Misconception 1: "Ozone flips back and forth between I and II."**

It does not. I and II are not molecules that exist, even briefly. A molecule that only switched between them would have, at each instant, one long bond and one short bond, with the energy of a single contributor. The real molecule has two equal bonds and lower energy than either drawing represents. A mule is a comparison: it has horse and donkey ancestry, but it does not alternate between being a horse and a donkey.

**Misconception 2: "Formal charge is the real charge on the atom."**

Formal charge assumes equal sharing. Real atoms with different electronegativities share unequally. In NH₄⁺, N has FC = +1, but N pulls the shared electrons toward itself more strongly than H does. The real positive charge is therefore not sitting entirely on N; much of it is on the H atoms. Use FC to **compare drawings**, not to report measured charge.

---

### Exit Check (Production & Transfer)

Work on paper with notes closed. Write your full answer before opening each key.

> [!question] 1. Explain the cause  
> A classmate says, "The two ozone bonds only look equal because the molecule switches too fast to catch." Correct this, and explain why the hybrid is favored in energy.

> [!check]- Answer & Why  
> Ozone is one unchanging hybrid, not two alternating molecules. The second bonding pair is delocalized over both O–O links, so each has order 1.5. Spreading those electrons over a larger region lowers their energy and reduces crowding. Speed of measurement is not the issue, because there is no switching to catch.

> [!question] 2. New species: formate, HCO₂⁻  
> C is central and bonded to H and both O atoms. Draw the best structures, give all formal charges, and find the C–O and C–H bond orders.

> [!check]- Answer & Why  
> There are 1 + 4 + 12 + 1 = **18** electrons. There are two contributors: C=O to one oxygen and C–O to the other, then swapped. The double-bonded O has two lone pairs (FC 0), the single-bonded O has three (FC −1), and C and H are 0.
>
> The **C–O order is 3/2 = 1.5**, with an average FC of −½ on each O. The **C–H order stays 1**. H can hold only two electrons, so it cannot take part in a double bond.

> [!question] 3. Unequal candidates: N₂O (connected N–N–O)  
> Rank these, using formal charges. All lone pairs are implied by octets.
>
> - **A:** N≡N–O
> - **B:** N=N=O
> - **C:** N–N≡O
>
> Can you find the N–N bond order by taking a simple average?

> [!check]- Answer & Why
>
| Structure | FC (end N, middle N, O) |
| --- | --- |
| A | 0, +1, −1 |
| B | −1, +1, 0 |
| C | −2, +1, +1 |
>
> The ranking is **A > B ≫ C**. A and B have equally small charges, but A puts the negative charge on O, the more electronegative atom. C has large charges and positive charge on O.
>
> **No simple average:** A and B are not equivalent, so they need not contribute equally. You can say that the N–N order lies between 2 and 3. The measured length, about 113 pm, fits between typical triple (about 110 pm) and double (about 125 pm) bonds.

> [!question] 4. Exception plus stoichiometry  
> Phosphorus reacts as P₄(s) + Cl₂(g) → PCl₅(s).
>
> 1. Balance the equation.
> 2. Draw PCl₅ with five P–Cl bonds. Classify the octet behavior and find the FC on P.
> 3. Starting with 12.4 g P₄ and 60.0 g Cl₂, find the limiting reagent, theoretical yield, and mass of excess left.
>
> Molar masses in g/mol: P₄ 123.88, Cl₂ 70.90, PCl₅ 208.22.

> [!check]- Answer & Why
>
> 1. **P₄ + 10 Cl₂ → 4 PCl₅** (4 P and 20 Cl on each side).
> 2. There are 40 valence electrons: 10 in bonds and 30 as lone pairs on Cl. P has 10 around it, an **expanded octet** allowed for this period-3 atom. FC on P = 5 − 0 − 5 = **0**.
> 3. Moles: P₄ = 12.4 / 123.88 = 0.1001 mol; Cl₂ = 60.0 / 70.90 = 0.8463 mol.
>    - Divide by coefficients: P₄ gives 0.1001 and Cl₂ gives 0.0846, so **Cl₂ is limiting**.
>    - Yield: 0.8463 mol Cl₂ × (4/10) × 208.22 g/mol = **70.5 g PCl₅**.
>    - P₄ used: 0.08463 mol × 123.88 g/mol = 10.48 g, so **1.9 g P₄ remains**.
>    - Conservation: 70.48 + 1.92 = 72.40 g = 12.4 + 60.0 g.
>
> Dividing by coefficients matters because one P₄ needs ten Cl₂; having more moles of Cl₂ than P₄ does not make it sufficient.

---

### Retention Anchors

**Core primitives**

- $\text{FC} = V - N_{\text{nb}} - B$, and the sum of FCs equals the overall charge.
- A resonance hybrid is **one** species drawn as several contributors.
- The octet exceptions are incomplete, expanded, and odd-electron.

**Causal chains**

- Less charge separation → usually lower energy → a better contributor.
- Higher electronegativity → stronger pull on electrons → a better home for negative FC.
- Delocalization → lower energy and intermediate bond lengths.
- Four orbitals in the n = 2 shell → a maximum of 8 electrons for C, N, O, and F.

**Boundary conditions**

- FC is equal-sharing accounting, not measured atomic charge.
- Simple bond-order averaging works only for **equivalent** contributors.
- The selection guidelines can conflict. CO is drawn C≡O, keeping both octets despite FC −1 on C and +1 on O, while BF₃ is usually drawn with an incomplete octet.
- For period-3 cases such as SO₄²⁻, textbooks differ on whether to expand the octet to reduce formal charges.
- Lewis structures can miss measured behavior. NO's bond length suggests an order above the 2 in its drawing.
- A Lewis structure shows connections and electron bookkeeping, not 3D shape.
