## Ionic Formulas and Lattice Energy: Charge Neutrality and Coulomb Scaling

### Advance Organizer

**Goal.** Given two ions, you will (1) write the neutral formula of the compound they form, and (2) rank which of two similar ionic solids holds its ions together more strongly, using only ion charges and ion sizes.

**Prerequisites (one-line refreshers).**

- *Ionic bonding (ch06.it02):* a metal atom gives up electrons to become a positive ion (**cation**), a nonmetal atom gains them to become a negative ion (**anion**), and the ions stack in an extended alternating **lattice**.
- *Reading formulas (ch01.it04):* a subscript multiplies the atom just before it, and a subscript after parentheses multiplies everything inside, so Ca(OH)₂ contains 1 Ca, 2 O and 2 H.

**New ideas (three).**

1. **Charge-neutrality rule:** the positive and negative charge in a formula must add to zero.
2. **Formula unit:** the smallest repeating whole-number ratio of ions in an ionic solid.
3. **Lattice-energy scaling:** the attraction holding a lattice together scales as $q_1q_2/r$.

**When to use this.** Use it whenever you are told which ions are present, including polyatomic ions, which are supplied as ready-made charged units, and you must name the formula or compare attractions. It does not tell you *which* charges an element forms. That comes from valence configuration (ch06.it02), or from being told.

> [!question] Entry Prediction  
> A student combines Mg²⁺ with O²⁻ by "swapping the charges into subscripts" and writes **Mg₂O₂**. Separately, a second student combines Al³⁺ with O²⁻.
>
> 1. Is Mg₂O₂ electrically neutral? Is it still the formula you should write?
> 2. What is the smallest ratio of Al³⁺ to O²⁻ that is neutral?

> [!check]- Answer & Why
>
> 1. Mg₂O₂ is neutral: $2(+2) + 2(-2) = 0$. But it is not the right formula, because it is just MgO written twice over. The repeating pattern in the crystal is one Mg²⁺ per O²⁻, so the formula must show the **smallest** whole-number ratio: **MgO**. Neutral is necessary, but not sufficient.
> 2. Two Al³⁺ and three O²⁻ ($+6$ and $-6$), so **Al₂O₃**. No smaller pair of whole numbers balances. The swapped charges happen to give the smallest ratio here, which is why the shortcut seems to work until it hits Mg²⁺/O²⁻.

---

### Conceptual Why + Worked Example

#### Why the charges must cancel

A crystal you can hold is not measurably charged. A solid with leftover net charge would strongly repel its own surface and pull oppositely charged particles out of the air. Coulomb's law (like charges repel, unlike attract, force $\propto q_1q_2/r^2$) makes any imbalance very costly. A lower-energy solid is one where every positive charge is surrounded by enough negative charge to cancel it.

So the rule is signed addition of charge (net charge, from the earlier unit):

$$
a\,(q_+) + b\,(q_-) = 0 \quad\Longleftrightarrow\quad a\,|q_+| = b\,|q_-|
$$

where $a$ and $b$ are how many cations and anions appear in the formula, and the formula uses the **smallest whole numbers** that satisfy it. That smallest repeating ratio is the **formula unit**. NaCl is not a molecule. The crystal is a huge lattice, and "NaCl" only says that the ions come in a 1 : 1 ratio.

#### Concrete → representational → abstract

*Concrete (charge tokens):* Al³⁺ carries three "+" tokens and O²⁻ carries two "−" tokens. Pair them off.

```
Al³⁺ Al³⁺      →  + + +   + + +      (6 positive tokens)
O²⁻  O²⁻  O²⁻ →  − −   − −   − −     (6 negative tokens)   net = 0
```

*Representational (ledger):*

| Ion | Charge | Count | Contribution |
| --- | --- | --- | --- |
| Al³⁺ | +3 | 2 | +6 |
| O²⁻ | −2 | 3 | −6 |
| **Net** |  |  | **0** |

*Abstract:* find the smallest $a, b$ with $3a = 2b$. The least common multiple of 3 and 2 is 6, so $a = 2$ and $b = 3$, giving Al₂O₃.

```mermaid
flowchart TD
    A["Write each ion with its charge"] --> B["Find smallest whole numbers a, b with a x |q+| = b x |q-|"]
    B --> C{"Polyatomic ion needed more than once?"}
    C -->|"yes"| D["Put the whole ion in parentheses, subscript outside"]
    C -->|"no"| E["Write the count as a subscript; omit a subscript of 1"]
    D --> F["Verify: total positive = total negative"]
    E --> F
```

#### Worked example 1: Mg²⁺ with O²⁻ (refuting "swap without reducing")

1. **Charges:** $+2$ and $-2$.
2. **Balance:** $2a = 2b$, so the smallest whole numbers are $a = 1,\ b = 1$.
3. **Write:** MgO (a subscript of 1 is never written).
4. **Why not Mg₂O₂?** Swapping gives subscripts 2 and 2. They balance, but they share a common factor of 2, and a formula unit is the *smallest* repeating ratio. **Always reduce.**

#### Worked example 2: Ca²⁺ with OH⁻ (polyatomic ion supplied)

1. Treat OH⁻ as **one unit with charge −1**. Its internal makeup is not needed here.
2. **Balance:** $2a = 1b$, so $a = 1,\ b = 2$.
3. Two OH⁻ units are needed, so wrap the unit: **Ca(OH)₂**. Without parentheses, "CaOH₂" would mean 2 H and only 1 O, which breaks the ion apart.
4. **Check:** $+2 + 2(-1) = 0$. Atom tally: 1 Ca, 2 O, 2 H, so 5 atoms per formula unit.

#### Worked example 3: from formula to grams (mole bridge)

How much aluminium is in 25.0 g of Al₂O₃?

1. **Molar mass of one formula unit:** $2(26.98) + 3(16.00) = 101.96$ g/mol.
2. **Mass → moles of formula units:** $25.0\ \text{g} \times \dfrac{1\ \text{mol Al}_2\text{O}_3}{101.96\ \text{g}} = 0.2452$ mol (carry extra digits).
3. **Formula → ion ratio:** each formula unit has 2 Al, so $0.2452 \times 2 = 0.4904$ mol Al.
4. **Moles → grams:** $0.4904\ \text{mol} \times 26.98\ \text{g/mol} = 13.2$ g Al (3 significant figures).
5. **Sanity check:** Al is $\dfrac{53.96}{101.96} \approx 53\%$ of the mass, and half of 25 g is 12.5 g, so 13.2 g is reasonable.

---

### Why Lattice Energy Scales as $q_1q_2/r$

**Lattice energy** is the energy released when separated gaseous ions come together to form one mole of solid lattice. Equivalently, it is the energy you must supply to pull the lattice apart into free ions (kJ/mol of formula units). It is the *depth of the potential-energy well* from the energy-versus-separation curve, scaled up to a whole crystal. A deeper well means a more stable, harder-to-break solid.

For one pair of opposite charges, the stored-energy form of Coulomb's law gives

$$
\text{depth of well} \;\propto\; \frac{q_1\,q_2}{r}
$$

(force goes as $1/r^2$, but the stored energy goes as $1/r$). Here $q_1$ and $q_2$ are the ion charges in units of $e$ (1, 2, 3, …), and $r$ is the distance between the ion centres. For a touching pair, $r = r_{\text{cation}} + r_{\text{anion}}$. Two facts from ch05.it03 feed $r$: a cation is smaller than its parent atom, and ionic radius grows going down a group.

> [!question] Mid-unit Prediction  
> NaF and NaI have the same charges (+1 and −1). I⁻ is much larger than F⁻. Which solid has the larger lattice energy, and why?

> [!check]- Answer & Why  
> **NaF.** The charge product is identical, so only $r$ differs. The smaller F⁻ lets the ions sit closer, which makes $1/r$ larger and the well deeper. Bigger ions are *farther apart*, so the attraction is weaker, not stronger.

#### Worked example 4: MgO vs NaCl, and NaF vs NaI

Reference ionic radii (approximate, from standard tables): Na⁺ 102 pm, Mg²⁺ 72 pm, Cl⁻ 181 pm, O²⁻ 140 pm, F⁻ 133 pm, I⁻ 220 pm.

| Solid | $q_1q_2$ | $r = r_+ + r_-$ (pm) | $q_1q_2 / r$ (per pm) | Observed lattice energy (≈ kJ/mol) |
| --- | --- | --- | --- | --- |
| MgO | $2 \times 2 = 4$ | $72 + 140 = 212$ | 0.0189 | 3795 |
| NaCl | $1 \times 1 = 1$ | $102 + 181 = 283$ | 0.00353 | 787 |
| NaF | 1 | $102 + 133 = 235$ | 0.00426 | 923 |
| NaI | 1 | $102 + 220 = 322$ | 0.00311 | 704 |

- **MgO > NaCl.** The prediction is a ratio of $0.0189/0.00353 \approx 5.3$, and the observed ratio is about 4.8. Doubling both charges quadruples the numerator, while the smaller $r$ adds further. Charge dominates.
- **NaF > NaI.** The prediction is $322/235 \approx 1.37$, and the observed ratio is about 1.31. The ranking is correct, and the size of the gap is close.

This refutes the second misconception directly: **larger ions give weaker, not stronger, ionic attraction**, because $r$ sits in the denominator.

---

### Faded Example

**Part A.** Ba²⁺ with PO₄³⁻ (a supplied polyatomic ion). Fill the blanks.

1. Charges: Ba is ___, PO₄ is ___.
2. Smallest whole numbers with $2a = 3b$: $a = $ ___, $b = $ ___.
3. PO₄³⁻ is needed more than once, so the formula is ___.
4. Verify: $a(+2) + b(-3) = $ ___.
5. Molar mass: 3(137.33) + 2(\text{___}) + 8(\text{___}) = ___ g/mol, using P = 30.97 and O = 16.00.

> [!question] Faded Example, Part A  
> Complete steps 1–5 on paper before opening the key.

> [!check]- Answer & Why
>
> 1. $+2$ and $-3$.
> 2. $a = 3,\ b = 2$. The least common multiple of 2 and 3 is 6: three Ba²⁺ give $+6$, and two PO₄³⁻ give $-6$.
> 3. **Ba₃(PO₄)₂.** The parentheses keep the phosphate as one unit, and the 2 outside multiplies P and all four O.
> 4. $3(+2) + 2(-3) = +6 - 6 = 0$.
> 5. $3(137.33) + 2(30.97) + 8(16.00) = 411.99 + 61.94 + 128.00 = 601.93$ g/mol. The atom tally is 3 Ba, 2 P and 8 O, which gives 13 atoms per formula unit. Atoms per formula multiply the same way when counting.

**Part B.** Rank LiF and NaF. Li⁺ = 76 pm, Na⁺ = 102 pm, F⁻ = 133 pm. Fill the blanks.

1. $q_1q_2$ for both: ___.
2. $r$(LiF) = ___ pm; $r$(NaF) = ___ pm.
3. The larger lattice energy belongs to ___ because ___.

> [!question] Faded Example, Part B  
> Complete the three blanks before opening the key.

> [!check]- Answer & Why
>
> 1. Both are $1 \times 1 = 1$, so charge cannot separate them.
> 2. $76 + 133 = 209$ pm for LiF, and $102 + 133 = 235$ pm for NaF.
> 3. **LiF**, because the smaller $r$ gives a larger $q_1q_2/r$. Observed values (about 1037 vs 923 kJ/mol) agree.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| **Metal with more than one possible charge** (Fe, Cu) | Neutrality fixes the *ratio* only once the charge is known. FeO and Fe₂O₃ are both neutral, with Fe²⁺ and Fe³⁺ respectively. | Use the charge stated in the problem, for example Fe³⁺ with O²⁻ gives Fe₂O₃. |
| **Forgetting parentheses** | CaOH₂ shows the wrong atom counts. | Parenthesize a polyatomic ion whenever its count is above 1. |
| **Not reducing** | Mg₂O₂ or Ca₂O₂ are not formula units. | Divide the subscripts by their common factor. |
| **Calling NaCl a molecule** | The crystal has no isolated NaCl pairs. | Count in *formula units*; molar mass is per formula unit. |
| **Comparing unlike lattices with $q_1q_2/r$** | The simple ranking holds for **similar simple binary lattices**: the same ion-count ratio and the same crystal arrangement (NaCl and MgO are both 1 : 1). A 1 : 2 solid like MgCl₂ has a different geometry, so the pair-only estimate is unreliable. | Compare like with like. |
| **Charge and size pull opposite ways** | Ranking by "charge only" or "size only" can be wrong. | Compute $q_1q_2/r$ for both and compare the numbers. |
| **Assuming neutrality chooses the charges** | A formula can balance on paper for ions that do not form. | Take charges from valence configuration or from the problem statement. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> (a) Write the formula for each combination, with charges as given:  
> (i) Al³⁺ with SO₄²⁻; (ii) Mg²⁺ with NO₃⁻; (iii) Fe³⁺ with O²⁻.  
> (b) Rank KCl, NaCl and CaO from **lowest to highest** lattice energy, given Na⁺ 102 pm, K⁺ 138 pm, Ca²⁺ 100 pm, Cl⁻ 181 pm, O²⁻ 140 pm.

> [!check]- Answer & Why  
> (a) (i) **Al₂(SO₄)₃**: $3a = 2b$ gives $a = 2,\ b = 3$ ($+6$, $-6$), and the sulfate is parenthesized because there are 3 of them.  
> (ii) **Mg(NO₃)₂**: $2a = 1b$ gives $a = 1,\ b = 2$.  
> (iii) **Fe₂O₃**: the stated charge Fe³⁺ gives $3a = 2b$, so $a = 2,\ b = 3$.
>
> (b) **KCl < NaCl < CaO.** KCl and NaCl share $q_1q_2 = 1$, but $r$(KCl) $= 138 + 181 = 319$ pm is larger than $r$(NaCl) $= 283$ pm. CaO has $q_1q_2 = 4$ and $r = 240$ pm, so $4/240 = 0.0167$ against $1/283 = 0.00353$. Charge dominates. Observed values are about 715, 787 and 3414 kJ/mol.

> [!question] Transfer  
> (a) Ca²⁺ combines with N³⁻. Write the formula.  
> (b) Rank MgO and SrO (Sr²⁺ = 118 pm; use the radii above for Mg²⁺ and O²⁻).  
> (c) Calculate the mass of calcium in 50.0 g of Ca(OH)₂, with molar masses Ca 40.08, O 16.00, H 1.008 g/mol, showing the mass → mol → mol → mass chain.

> [!check]- Answer & Why  
> (a) **Ca₃N₂**: $2a = 3b$ gives $a = 3,\ b = 2$ ($+6$, $-6$). No parentheses are needed, because N³⁻ is a single-atom ion.
>
> (b) **MgO > SrO.** The charges are identical ($2 \times 2 = 4$). $r$(MgO) $= 72 + 140 = 212$ pm and $r$(SrO) $= 118 + 140 = 258$ pm, so the smaller $r$ wins. Observed values are about 3795 vs 3217 kJ/mol.
>
> (c) Molar mass of Ca(OH)₂ $= 40.08 + 2(16.00 + 1.008) = 74.10$ g/mol.
>
> - Mass → mol of formula units: $50.0\ \text{g} \div 74.10\ \text{g/mol} = 0.6748$ mol.
> - Formula → ratio: 1 Ca per formula unit, so 0.6748 mol Ca.
> - Mol → mass: $0.6748 \times 40.08 = 27.0$ g Ca.
> - Check: Ca is $40.08/74.10 \approx 54\%$ of the mass, and $0.54 \times 50.0 \approx 27$ g.

---

### Retention Anchors

**Decision triggers**

- Two ions given → write both charges → find the smallest whole numbers with total positive = total negative.
- Polyatomic ion needed more than once → parentheses, subscript outside.
- "Which solid is more stable or has the higher lattice energy?" → compare $q_1q_2/r$, with $r = r_+ + r_-$.

**Invariants**

- The net charge of a formula unit is **zero**, and the ratio is always in **smallest whole numbers**.
- Larger charge product → deeper well. Larger $r$ → shallower well.
- Subscripts count atoms per formula unit, so they set the mole ratios used in mass calculations.

**Error traps**

- ✗ Mg₂O₂, Ca₂O₂: not reduced.
- ✗ CaOH₂: missing parentheses.
- ✗ "Bigger ions bond more strongly": $r$ is in the denominator.
- ✗ Applying $q_1q_2/r$ to lattices with different ion ratios or structures.
- ✗ Guessing the charge of a variable-charge metal instead of using the stated one.
