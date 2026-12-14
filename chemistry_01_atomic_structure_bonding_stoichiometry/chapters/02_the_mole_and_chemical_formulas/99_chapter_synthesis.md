## Chapter 2 Synthesis: The Mole and Chemical Formulas

This chapter is one idea used four ways. The **mole** is a count, **molar mass** is the bridge from grams to that count, **conversion chains** carry you to any kind of particle, and **formulas** tell you which particles you are counting. The practice below mixes these on purpose, so you have to pick the right tool each time.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Atoms differ in mass<br/>protons + neutrons, in u"] --> B["Atomic mass<br/>isotope-weighted average"]
  C["Mole = a count<br/>6.022 x 10^23 entities"] --> D["Molar mass M in g/mol<br/>same number as u"]
  B --> D
  D --> E["Formula tally<br/>sum of count x atomic molar mass"]
  E --> F["Mass and mole bridge<br/>n = m / M"]
  C --> G["Moles and particles<br/>multiply or divide by N_A"]
  F --> H["Conversion chains<br/>grams to moles to particles"]
  G --> H
  H --> I["Atoms-per-formula factor<br/>count one element inside a compound"]
  E --> J["Percent composition<br/>element mass in 1 mol / M"]
  J --> K["Empirical formula<br/>100 g, grams to moles, simplest ratio"]
  F --> K
  K --> L["Molecular formula<br/>n = M / empirical formula mass"]
  L --> E
```

**How to read it:** Everything on the left (different atom masses and a fixed count per mole) produces molar mass. Molar mass feeds the bridge $n = m/M$. The bridge feeds both the conversion chains (formula → counts) and the formula-finding path (counts → formula). The loop at the bottom shows that a molecular formula gives you a new molar mass to check against.

### Side-by-Side Discrimination Table

| Pair that gets confused | A | B | Use A when... / Use B when... | Failure mode |
| --- | --- | --- | --- | --- |
| **Mole vs. mass** | Mole: a *count* ($6.022\times10^{23}$ entities) | Mass: grams on a balance | A: you want "how many." B: you want "how heavy." Molar mass converts between them. | Thinking 1 mol of everything weighs the same. |
| **Atomic mass vs. molar mass** | Atomic mass: mass of *one* atom, in u | Molar mass: mass of *one mole*, in g/mol | A: talking about a single particle. B: weighing real samples. The numbers match; the units differ. | Using u when you need g/mol, or forgetting that they match numerically. |
| **Entity: atoms vs. molecules vs. formula units vs. ions** | Molecules (covalent) | Formula units and ions (ionic) | Name the entity before you count. 1 mol O₂ is $N_A$ molecules but $2N_A$ atoms. | Saying "molecules of NaCl," or mixing up O and O₂. |
| **Moles of compound vs. moles of one element in it** | mol of the whole formula | mol of one kind of atom | Insert the **atoms-per-formula factor** (e.g., 6 O per Ca(NO₃)₂) when asked about one element. | Forgetting to multiply the parenthesis subscript through. |
| **Percent by mass vs. atom ratio** | Mass percent (grams per 100 g) | Mole ratio (subscripts) | Percentages → convert to moles first, then take the ratio. | Reading 40% C, 53% O as "C₄₀O₅₃" or as a 1:1.3 atom ratio. |
| **Empirical vs. molecular formula** | Simplest whole-number ratio | Actual atoms per molecule | If a molar mass is given, find $n = M / M_{\text{empirical}}$. | Stopping at CH₂O when the molar mass says C₆H₁₂O₆. |
| **Grams → moles vs. moles → particles** | Divide by $M$ | Multiply by $N_A$ | You can't multiply grams by $N_A$ directly. Go grams → moles → particles. | Answer too large by a factor of $M$. |

### Interleaved Practice Set

> [!question] Problem 1: Which has more atoms?  
> Before calculating, **predict**: does 10.0 g of H₂O or 10.0 g of CO₂ contain more *atoms*? Then calculate the number of atoms in each to check. Use molar masses H₂O = 18.02 g/mol and CO₂ = 44.01 g/mol.

> [!check]- Answer & Why  
> **Prediction:** H₂O. Each H₂O molecule weighs less than a CO₂ molecule, so 10.0 g holds more molecules, and both have 3 atoms per molecule.
>
> **H₂O:** $\dfrac{10.0\ \text{g}}{18.02\ \text{g/mol}} = 0.555\ \text{mol}$ → $0.555 \times 3 = 1.665\ \text{mol atoms}$ → $1.665 \times 6.022\times10^{23} \approx 1.00\times10^{24}$ atoms
>
> **CO₂:** $\dfrac{10.0}{44.01} = 0.227\ \text{mol}$ → $\times 3 = 0.682\ \text{mol atoms}$ → $\approx 4.10\times10^{23}$ atoms
>
> **Why:** Equal masses do not mean equal counts. The same mass of a lighter entity gives more entities. Estimating first (18 is much smaller than 44) caught this in seconds.

> [!question] Problem 2: Oxygen atoms in a salt  
> A sample of calcium nitrate, Ca(NO₃)₂, has a mass of 25.0 g. How many **oxygen atoms** does it contain? (Ca 40.08, N 14.01, O 16.00 g/mol.)

> [!check]- Answer & Why  
> **Molar mass:** $40.08 + 2(14.01) + 6(16.00) = 164.10\ \text{g/mol}$ (the 2 outside the parentheses multiplies N *and* all 3 O, so 6 O)
>
> **Chain:**
>
> $$
> 25.0\ \text{g} \times \frac{1\ \text{mol}}{164.10\ \text{g}} \times \frac{6\ \text{mol O}}{1\ \text{mol Ca(NO}_3)_2} \times \frac{6.022\times10^{23}\ \text{atoms}}{1\ \text{mol O}} \approx 5.50\times10^{23}\ \text{O atoms}
> $$
>
> **Why:** Grams → moles first, then the atoms-per-formula factor (6), then $N_A$. Magnitude check: 25 g is about 0.15 of one mole of formula units, so you expect well under $6\times10^{23}$ formula units, but 6 O each brings you near $5\times10^{23}$ O atoms. ✔

> [!question] Problem 3: Diagnose the student's work  
> A student is asked, "How many molecules and how many atoms are in 32.0 g of O₂?" They write:
>
> $\dfrac{32.0\ \text{g}}{16.00\ \text{g/mol}} = 2.00\ \text{mol O}_2 \;\to\; 2.00 \times 6.022\times10^{23} = 1.20\times10^{24}\ \text{molecules}$
>
> Find the error and give the correct answers for both questions.

> [!check]- Answer & Why  
> **Error:** The student used 16.00 g/mol, the molar mass of an O *atom*, for O₂ *molecules*. The molar mass of O₂ is $2(16.00) = 32.00\ \text{g/mol}$.
>
> **Correct:**
>
> - $\dfrac{32.0}{32.00} = 1.00\ \text{mol O}_2$ → $6.02\times10^{23}$ **molecules**
> - Each molecule has 2 atoms → $1.20\times10^{24}$ **atoms**
>
> **Why it matters:** The student's number happens to equal the correct *atom* count, but it is labelled "molecules." That is the "name the entity" rule at work. A right-looking number with the wrong label is still a wrong answer.

> [!question] Problem 4: From percentages to a count  
> A compound is 40.0% C, 6.7% H, and 53.3% O by mass, and its molar mass is 180 g/mol. (a) Find its empirical formula. (b) Find its molecular formula. (c) How many molecules, and how many atoms in total, are in a 9.00 g sample?

> [!check]- Answer & Why  
> **(a)** Assume 100 g: $\dfrac{40.0}{12.01} = 3.33\ \text{mol C}$, $\dfrac{6.7}{1.008} = 6.65\ \text{mol H}$, $\dfrac{53.3}{16.00} = 3.33\ \text{mol O}$. Divide by 3.33 → **C : H : O = 1 : 2 : 1**, so the empirical formula is **CH₂O**.
>
> **(b)** Empirical formula mass $= 12.01 + 2(1.008) + 16.00 = 30.03$. $n = \dfrac{180}{30.03} \approx 6$ → **C₆H₁₂O₆**.
>
> **(c)** $\dfrac{9.00\ \text{g}}{180\ \text{g/mol}} = 0.0500\ \text{mol}$ → $0.0500 \times 6.022\times10^{23} = 3.01\times10^{22}$ **molecules**. Each has $6+12+6 = 24$ atoms → $24 \times 3.01\times10^{22} \approx 7.23\times10^{23}$ **atoms**.
>
> **Why:** This path runs grams → moles → simplest ratio → scale to size, then a conversion chain. The 16.00 for O is correct here because we are counting O *atoms* in the formula.

### Novel Transfer Challenge

> [!question] The mystery fertilizer  
> A garden-supply lab analyzes a white crystalline fertilizer salt and reports: **21.2% N, 6.10% H, 24.3% S, 48.4% O** by mass. A separate measurement gives its formula mass as about 132 g/mol. The salt is ionic and is made of ammonium ions (NH₄⁺) and sulfate ions (SO₄²⁻).
>
> (a) Find the empirical and molecular formulas. (b) For a **50.0 g** bag sample (use M = 132.14 g/mol), how many **formula units**, how many **NH₄⁺ ions**, and how many **SO₄²⁻ ions** does it contain? (c) Which is the better source of nitrogen *per kilogram*: this salt, or urea, CO(NH₂)₂ (M = 60.06 g/mol)? Support your answer with mass percent of N.

> [!check]- Answer & Why  
> **(a)** Assume 100 g:
>
> - N: $21.2/14.01 = 1.513$ mol
> - H: $6.10/1.008 = 6.052$ mol
> - S: $24.3/32.06 = 0.7579$ mol
> - O: $48.4/16.00 = 3.025$ mol
>
> Divide by 0.7579 → N ≈ 2.00, H ≈ 7.99, S = 1, O ≈ 3.99. Empirical formula: **N₂H₈SO₄**. Its formula mass is about 132 g/mol, so $n = 1$ and the molecular (formula) unit is the same. Because the salt is made of NH₄⁺ and SO₄²⁻ ions, we write it as **(NH₄)₂SO₄**. The mass data fix only the atom ratio, and the ion grouping comes from the extra information given.
>
> **(b)** $\dfrac{50.0\ \text{g}}{132.14\ \text{g/mol}} = 0.3784\ \text{mol}$ of (NH₄)₂SO₄
>
> - Formula units: $0.3784 \times 6.022\times10^{23} \approx 2.28\times10^{23}$ formula units
> - NH₄⁺ ions: 2 per formula unit → $2 \times 2.28\times10^{23} \approx 4.56\times10^{23}$ ions
> - SO₄²⁻ ions: 1 per formula unit → $\approx 2.28\times10^{23}$ ions
>
> The ionic compound is counted in **formula units and ions**, never "molecules." The atoms-per-formula factor (2 and 1) does the same job here as in Problem 2.
>
> **(c)** Mass percent of N:
>
> - (NH₄)₂SO₄: $\dfrac{2(14.01)}{132.14} = \dfrac{28.02}{132.14} \approx 21.2\%$ (matches the lab data, which is a good consistency check)
> - Urea: $\dfrac{2(14.01)}{60.06} = \dfrac{28.02}{60.06} \approx 46.7\%$
>
> Per kilogram, urea supplies about 467 g of N versus about 212 g for ammonium sulfate, so **urea is the better nitrogen source by mass**.
>
> **Why:** This uses the full chapter in one problem: percent composition → empirical formula → molar mass check → mass → moles → counts of formula units and ions → percent composition again as the comparison tool. The key habit across all of it is to convert to moles before comparing anything, and to name the entity you are counting.
