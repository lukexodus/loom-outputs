## Percent Composition, Empirical Formulas, and Molecular Formulas

### Advance Organizer

**Goal.** By the end, you can do these by hand:

- Start from a formula and find what share of its mass each element supplies.
- Start from measured masses or percentages and recover the formula.

**Three new terms**

| Term | Plain meaning | Example (hydrogen peroxide) |
| --- | --- | --- |
| **Percent composition** | The grams of each element in every 100 g of a compound | about 5.9% H and 94.1% O |
| **Empirical formula** | The *simplest* whole-number ratio of atoms ("empirical" means found from measurement) | HO |
| **Molecular formula** | The *actual* number of each atom in one molecule | H₂O₂ |

**What you build on**

- **Conversion chains:** dividing an element's grams by its molar mass (grams per mole) gives moles of its atoms, and a mole is a fixed count of 6.022 × 10²³.
- **Definite proportions:** a pure compound has the same mass ratio of elements in every sample, whether it is a drop or a bucket.

**When the procedure applies.** You have composition data for one pure compound, not a mixture. To get the molecular formula, you also need the compound's molar mass.

**Atomic molar masses used in this unit (g/mol)**

| H | C | N | O | P | Fe |
| --- | --- | --- | --- | --- | --- |
| 1.008 | 12.01 | 14.01 | 16.00 | 30.97 | 55.85 |

> [!question] Entry Prediction  
> A compound contains **1.00 mol of iron atoms for every 1.50 mol of oxygen atoms**. A classmate rounds 1.50 up to 2 and writes FeO₂.
>
> What formula would you write? How could a mass calculation expose the classmate's error? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **Fe₂O₃.** Multiply *both* amounts by 2: 1.00 : 1.50 becomes 2 : 3. The ratio is unchanged and both numbers are now whole.
>
> Rounding changes the ratio itself, so it describes a different substance:
>
> - FeO₂ would be 55.85 ÷ 87.85 × 100 = **63.57% Fe**.
> - Fe₂O₃ is 111.70 ÷ 159.70 × 100 = **69.94% Fe**.
>
> A sample with a 1 : 1.5 atom ratio would measure about 69.94% iron, which does not fit FeO₂.

### Conceptual Why + Worked Example

#### Formula to mass shares (the forward direction)

Start with one mole of water, H₂O. It holds 2 mol of H atoms and 1 mol of O atoms.

| Element | Moles of atoms × molar mass | Mass | Share of total |
| --- | --- | --- | --- |
| H | 2 mol × 1.008 g/mol | 2.016 g | 2.016 ÷ 18.016 × 100 = 11.19% |
| O | 1 mol × 16.00 g/mol | 16.00 g | 16.00 ÷ 18.016 × 100 = 88.81% |
| **Total** |  | **18.016 g** | **100.00%** |

Hydrogen supplies two of the three atoms but only about 11% of the mass, because each H atom is very light. **A formula counts atoms. It does not compare grams.**

The general pattern is:

$$
\%\text{ of element} = \frac{\text{subscript} \times \text{element's molar mass}}{\text{compound's molar mass}} \times 100
$$

#### Mass shares to formula (the reverse direction)

A laboratory measures mass, but subscripts count atoms. Moles are the bridge between them.

```mermaid
flowchart TD
    A["Percent of each element"] -->|"assume a 100 g sample"| B["Grams of each element"]
    B -->|"divide each by its own molar mass"| C["Moles of each kind of atom"]
    C -->|"divide all by the smallest"| D["Atom ratio"]
    D --> E{"All close to whole numbers?"}
    E -->|"no"| F["Multiply ALL by 2, then try 3, 4, 5"]
    F --> E
    E -->|"yes"| G["Empirical formula"]
    G -->|"n = molar mass ÷ empirical formula mass"| H["Molecular formula"]
    H -->|"check: recompute percentages"| A
```

#### Worked example: vitamin C

**Given:** 40.92% C, 4.58% H, 54.50% O by mass. Molar mass = 176.12 g/mol. Find both formulas.

**Step 1: Choose a 100 g sample.**  
This gives 40.92 g C, 4.58 g H and 54.50 g O.  
*Why this is allowed:* by definite proportions, every sample size has the same percentages. We pick 100 g because each percent then reads directly as grams.

**Step 2: Convert each mass to moles of atoms.**

- C: 40.92 g ÷ 12.01 g/mol = 3.407 mol
- H: 4.58 g ÷ 1.008 g/mol = 4.544 mol
- O: 54.50 g ÷ 16.00 g/mol = 3.406 mol

*Why:* atoms of different elements have different masses. Only moles compare them as *counts*.

**Step 3: Divide every amount by the smallest (3.406).**

- C: 1.000
- H: 1.334
- O: 1.000

*Why:* dividing all parts by the same number keeps the ratio and sets one element to 1, which makes the pattern easy to see.

**Step 4: Scale to whole numbers.**  
1.334 is close to 1⅓, so multiply **all three** by 3. This gives C 3.00, H 4.00, O 3.00.  
The empirical formula is **C₃H₄O₃**.  
*Why:* a formula counts whole atoms, so a subscript of 1⅓ has no meaning.

**Step 5: Find how many empirical units make one molecule.**

Mass of one mole of C₃H₄O₃ units:  
3(12.01) + 4(1.008) + 3(16.00) = 88.06 g/mol

$$
n = \frac{176.12\ \text{g/mol}}{88.06\ \text{g/mol}} = 2.000
$$

The molecular formula is 2 × (C₃H₄O₃) = **C₆H₈O₆**.  
*Why:* percentages reveal only the ratio. The molar mass reveals the size.

**Step 6: Close the mass ledger.**  
One mole of C₆H₈O₆ contains 72.06 g C + 8.064 g H + 96.00 g O = 176.12 g. This matches the given molar mass. Carbon's share is 72.06 ÷ 176.12 × 100 = 40.91%, which agrees with 40.92% within rounding.

#### Why percentages cannot tell you the size

NO₂ and N₂O₄ are two different compounds with the same empirical formula, NO₂.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" width="100%" role="img">  
 <title>Same mass fractions, different molar mass (svg_diagram)</title>  
 <text x="10" y="18" font-size="14" fill="currentColor">NO₂: one unit, 46.01 g/mol, 30.45% N (svg_diagram)</text>  
 <rect x="10" y="28" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="101" y="28" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <text x="55" y="51" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="205" y="51" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <text x="10" y="98" font-size="14" fill="currentColor">N₂O₄: two units, 92.02 g/mol, still 30.45% N</text>  
 <rect x="10" y="108" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="101" y="108" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <rect x="310" y="108" width="91" height="36" fill="`#9ecbff`" stroke="#333" />  
 <rect x="401" y="108" width="209" height="36" fill="`#ffc9a3`" stroke="#333" />  
 <text x="55" y="131" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="205" y="131" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <text x="355" y="131" font-size="13" text-anchor="middle" fill="#111">N 14.01 g</text>  
 <text x="505" y="131" font-size="13" text-anchor="middle" fill="#111">O 32.00 g</text>  
 <line x1="310" y1="102" x2="310" y2="152" stroke="currentColor" stroke-width="3" />  
</svg>

Doubling the unit doubles the nitrogen mass *and* the total mass, so the fraction stays the same.

This corrects a common mistake: **the empirical formula is not automatically the molecular formula.** The molecular formula is a whole-number multiple, $n$, of the empirical one. Sometimes $n = 1$, but you must find that out from the molar mass.

### Faded Example

An oxide of phosphorus is **43.64% P and 56.36% O** by mass. Its molar mass is **283.9 g/mol**.

> [!question] Fill in (a) to (f) by hand
>
| Step | P | O |
| --- | --- | --- |
| Grams in a 100 g sample | 43.64 g | 56.36 g |
| Moles of atoms | 43.64 ÷ 30.97 = 1.409 mol | **(a)** ______ |
| Divide by smallest | 1.000 | **(b)** ______ |
| Multiply by **(c)** ____ | ______ | ______ |
>
> **(d)** Empirical formula and the mass of one mole of it: ______
>
> **(e)** Value of $n$ and molecular formula: ______
>
> **(f)** Mass ledger: grams of P + grams of O in one mole = ______

> [!check]- Answer & Why  
> **(a)** 56.36 g ÷ 16.00 g/mol = **3.523 mol**. Use oxygen *atoms* (16.00), because a subscript counts atoms.
>
> **(b)** 3.523 ÷ 1.409 = **2.500**.
>
> **(c)** **× 2**, giving P 2 and O 5. A value ending in .5 is a half, and doubling clears it. Rounding to 2 or 3 would change the compound.
>
> **(d)** **P₂O₅**: 2(30.97) + 5(16.00) = **141.94 g/mol**.
>
> **(e)** $n$ = 283.9 ÷ 141.94 = **2.000**, so the molecule is **P₄O₁₀**. Multiply *every* subscript by $n$.
>
> **(f)** 4(30.97) + 10(16.00) = 123.88 + 160.00 = **283.88 g**, which matches 283.9 g/mol. Phosphorus is 123.88 ÷ 283.88 × 100 = 43.64%.

### Boundary Conditions & Failure Modes

#### Deciding whether to round or multiply

| Ratio ends near | Fraction | Multiply all by |
| --- | --- | --- |
| .50 | halves | 2 |
| .33 or .67 | thirds | 3 |
| .25 or .75 | quarters | 4 |
| .20, .40, .60, .80 | fifths | 5 |

- A value such as 2.98 or 1.02 can reasonably be read as a whole number. Being within about 0.05 is a rule of thumb, not a law.
- Larger multipliers occur. C₇H₁₆ has 2.286 H per C and needs × 7.
- Keep at least four digits until the ratio step. Early rounding can disguise a fraction.
- If no small multiplier works, check your arithmetic, the data and the purity of the sample.

#### What the method cannot tell you

**No molar mass, no molecular formula.** Composition data alone stop at the empirical formula.

**A molecular formula does not show how atoms are connected.** Compounds with the same molecular formula but different connections are called **isomers**. Each line below marks a connection between atoms:

| Compound | Connections | Molecular formula |
| --- | --- | --- |
| Ethanol | CH₃–CH₂–O–H | C₂H₆O |
| Dimethyl ether | CH₃–O–CH₃ | C₂H₆O |

Their percent compositions and molar masses are identical, so these calculations cannot separate them.

**Ionic compounds have no separate molecules.** Table salt is an extended collection of ions, and NaCl names its *formula unit* (the repeating ratio). Do not look for an $n$ there. Formula units are usually in lowest terms, with exceptions such as Na₂O₂.

**"Oxygen by difference" has a condition.** You may calculate %O as 100 minus the other percentages only if you know that no other element is present.

### Exit Check (Unassisted Problem & Transfer)

Work on paper with no notes except the molar mass table. Write units on each conversion and close the mass ledger.

> [!question] Problem 1: full derivation  
> A pure compound contains only C, H and O. It is 49.31% C and 6.90% H by mass, and its molar mass is 146.14 g/mol. Find its empirical and molecular formulas.

> [!check]- Answer & Why  
> **Oxygen by difference:** 100 − 49.31 − 6.90 = 43.79%. This works because only C, H and O are present.
>
| Step (100 g sample) | C | H | O |
| --- | --- | --- | --- |
| Moles | 49.31 ÷ 12.01 = 4.106 | 6.90 ÷ 1.008 = 6.85 | 43.79 ÷ 16.00 = 2.737 |
| ÷ 2.737 | 1.50 | 2.50 | 1.00 |
| × 2 | 3 | 5 | 2 |
>
> **Empirical formula: C₃H₅O₂**, with 73.07 g per mole of units.
>
> $n$ = 146.14 ÷ 73.07 = 2.000, so the **molecular formula is C₆H₁₀O₄**.
>
> **Ledger:** 72.06 g C + 10.08 g H + 64.00 g O = 146.14 g.
>
> **Why × 2:** both 1.5 and 2.5 are halves. Doubling clears both at once, and oxygen must be doubled too.

> [!question] Transfer A: which supplies nitrogen more efficiently?  
> Two fertilizers are urea, CO(NH₂)₂, and ammonium nitrate, NH₄NO₃. What mass of ammonium nitrate supplies the same mass of nitrogen as 1.000 kg of urea?

> [!check]- Answer & Why  
> **Urea:** the subscript 2 outside the parentheses doubles both N and H, giving 1 C, 1 O, 2 N and 4 H. Its molar mass is 60.06 g/mol, so it is 28.02 ÷ 60.06 = 46.65% N.
>
> **Ammonium nitrate:** count *both* N atoms, giving 2 N, 4 H and 3 O. Its molar mass is 80.05 g/mol, so it is 28.02 ÷ 80.05 = 35.00% N.
>
> 1.000 kg of urea carries 0.4665 kg of N. The ammonium nitrate needed is 0.4665 kg ÷ 0.3500 = **1.333 kg**.
>
> **Why:** both have 2 N atoms per formula, but ammonium nitrate spreads them over more total mass.

> [!question] Transfer B: same fingerprint, same compound?  
> Samples X and Y are each 40.00% C, 6.71% H and 53.29% O. The molar mass of X is 60.05 g/mol and that of Y is 180.16 g/mol. A student says, "Definite proportions proves they are the same compound." Evaluate this claim and find both molecular formulas.

> [!check]- Answer & Why  
> **The claim is false.** Definite proportions says that one compound always has one composition. It does not say that one composition belongs to only one compound.
>
> Moles in 100 g are C 3.331, H 6.66 and O 3.331. The ratio is 1 : 2 : 1, so both have the empirical formula **CH₂O**, with 30.03 g per mole of units.
>
> - X: $n$ = 60.05 ÷ 30.03 = 2, giving **C₂H₄O₂**.
> - Y: $n$ = 180.16 ÷ 30.03 = 6, giving **C₆H₁₂O₆**.
>
> Different molar masses prove that the molecules differ. Even a matching molecular formula would not prove identity, because of isomers.

### Retention Anchors

**Decision triggers**

| You are given | You want | First move |
| --- | --- | --- |
| A formula | Percent composition | Find each element's mass in 1 mol |
| Percentages | Empirical formula | Assume 100 g, then convert to moles |
| Element masses | Empirical formula | Convert each mass to moles |
| Empirical formula and molar mass | Molecular formula | Calculate $n$ |

**Invariants (what stays true)**

- Subscripts compare moles of atoms, not grams.
- Element masses add up to the compound's mass, and percentages add up to about 100%.
- Multiplying every subscript by $n$ changes the molar mass but not the percent composition.

**Error traps**

- Treating the percent ratio as the atom ratio. Convert to moles first.
- Rounding 1.5 to 2 or 1.33 to 1. Multiply all the ratios instead.
- Stopping at the empirical formula when a molar mass is given.
- Using 32.00 for oxygen when counting O atoms. Use 16.00.

**One line to recall:** grams → moles → simplest ratio → scale to size → check the masses.
