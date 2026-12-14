## Molar Mass and the Mass ↔ Mole Bridge

### Advance Organizer

**Goal.** From a formula such as CaCO₃, Al₂(SO₄)₃ or C₆H₁₂O₆, you will work out by hand the mass of one mole, then convert grams to moles and moles to grams with the units shown cancelling.

**Prerequisite refreshers**

- **The mole (ch02.it01):** a mole is a counting unit (6.022 × 10²³ of a named thing), and an element's atomic mass in u has the same number as its molar mass in g/mol.
- **Reading formulas (ch01.it04):** a subscript counts what is just before it, and a subscript after parentheses multiplies everything inside them.
- **Unit factors (ch00.it02):** a unit factor is a fraction equal to 1, turned so that the unwanted unit cancels.
- **Significant figures (ch00.it04):** counts such as subscripts are exact; a sum keeps the fewest decimal places, and a product or quotient keeps the fewest significant figures.

**Terms used here**

| Term | Symbol | Meaning | Unit |
| --- | --- | --- | --- |
| Molar mass | $M$ | mass of one mole of a stated substance | g/mol |
| Mass | $m$ | what a balance reads | g |
| Amount | $n$ | how many moles you have | mol |

A **formula unit** is the bundle of atoms written by the formula. It is the usual name for that bundle in ionic compounds such as CaCO₃.

**Use this procedure when** you know the substance's formula and need to get from mass to moles, or from moles to mass.

**Atomic molar masses used in this unit (g/mol)**

| H | C | N | O | Na | Mg | Al | S | Cl | K | Ca |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.008 | 12.01 | 14.01 | 16.00 | 22.99 | 24.31 | 26.98 | 32.06 | 35.45 | 39.10 | 40.08 |

> [!question] Entry Prediction  
> CaCO₃ has a molar mass of about 100 g/mol. A student has 50.0 g of it and writes $50.0 \times 100.09 = 5005$ mol.  
> Before reading on, predict: should the answer be bigger or smaller than 1 mol? What unit does the student's multiplication really produce?

> [!check]- Answer & Why  
> It should be **smaller than 1 mol**, about half. One mole weighs about 100 g, and you only have 50 g.
>
> The student's units are $\text{g} \times \dfrac{\text{g}}{\text{mol}} = \dfrac{\text{g}^2}{\text{mol}}$, which is not moles. "Multiply by molar mass" is not a rule for getting moles. The units decide which way the fraction goes.

### Conceptual Why + Worked Example

#### A concrete picture first

Suppose a kit holds 1 bolt (10 g) and 3 washers (2 g each).

- One kit weighs $10 + 3(2) = 16$ g.
- A pile weighing 80 g therefore holds $80 \div 16 = 5$ kits.

You counted the kits by weighing them. You needed only the mass of **one kit**, found by adding up all its parts.

A formula works the same way. One CaCO₃ formula unit holds 1 Ca, 1 C and 3 O, so its average mass is:

$$
40.08 + 12.01 + 3(16.00) = 100.09 \text{ u}
$$

Because the number in u equals the number in g/mol, one mole of CaCO₃ formula units has a mass of **100.09 g**.

#### The structure of the bridge

```mermaid
flowchart LR
    F["Formula"] --> T["Atom tally"]
    T --> M["Molar mass M in g/mol"]
    G["Mass m in grams"] -->|"multiply by 1 mol / M grams"| N["Amount n in moles"]
    N -->|"multiply by M grams / 1 mol"| G
    M -.->|"supplies the number in both unit factors"| N
```

For CaCO₃, the statement "1 mol has a mass of 100.09 g" gives two unit factors:

$$
\frac{1 \text{ mol CaCO}_3}{100.09 \text{ g CaCO}_3} \qquad \text{or} \qquad \frac{100.09 \text{ g CaCO}_3}{1 \text{ mol CaCO}_3}
$$

Choose the one that has your **starting unit on the bottom**.

#### The procedure

1. **Tally** the atoms of each element.
2. **Sum** (count × atomic molar mass) to get $M$.
3. **Estimate** the size of the answer.
4. **Convert** with one unit factor, cancel the units, then round once.

#### Worked Example 1: CaCO₃

**Tally and sum.** This turns the formula into the mass of one mole.

| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| Ca | 1 | 40.08 | 40.08 |
| C | 1 | 12.01 | 12.01 |
| O | 3 | 16.00 | 48.00 |
| **Total** |  |  | **100.09** |

**(a) How many moles are in 50.0 g?**

*Estimate:* 50 g is half of about 100 g, so expect about 0.5 mol.

*Convert:* grams must cancel, so grams go on the bottom.

$$
50.0 \ \cancel{\text{g CaCO}_3} \times \frac{1 \text{ mol CaCO}_3}{100.09 \ \cancel{\text{g CaCO}_3}} = 0.49955\ldots \text{ mol} \rightarrow \mathbf{0.500 \text{ mol CaCO}_3}
$$

*Round:* 50.0 has three significant figures, so the answer has three.

**(b) What is the mass of 0.250 mol?**

*Estimate:* a quarter of about 100 g is about 25 g.

*Convert:* now moles must cancel, so the factor flips.

$$
0.250 \ \cancel{\text{mol CaCO}_3} \times \frac{100.09 \text{ g CaCO}_3}{1 \ \cancel{\text{mol CaCO}_3}} = 25.02\ldots \text{ g} \rightarrow \mathbf{25.0 \text{ g CaCO}_3}
$$

#### The magnitude sanity check

Compare your mass with $M$ **before** you touch the calculator.

| If the mass is... | then the moles are... |
| --- | --- |
| less than $M$ | less than 1 |
| equal to $M$ | exactly 1 |
| more than $M$ | more than 1 |

#### Worked Example 2: Al₂(SO₄)₃ (parentheses)

**Tally.** The outer 3 multiplies *everything* inside the parentheses. There are three SO₄ groups, so there are $1 \times 3 = 3$ S atoms and $4 \times 3 = 12$ O atoms.

| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| Al | 2 | 26.98 | 53.96 |
| S | 3 | 32.06 | 96.18 |
| O | 12 | 16.00 | 192.00 |
| **Total** |  |  | **342.14** |

**Misconception to drop: "the outside subscript can wait, or be skipped."** Ignoring it gives Al 2, S 1, O 4 and $M = 150.02$ g/mol. That is the mass of a different, incorrect bundle, and every later answer inherits the error.

**(a) Convert 17.1 g to moles.** *Estimate:* 17 out of about 340 is one twentieth, or 0.05 mol.

$$
17.1 \ \cancel{\text{g}} \times \frac{1 \text{ mol Al}_2(\text{SO}_4)_3}{342.14 \ \cancel{\text{g}}} = \mathbf{0.0500 \text{ mol Al}_2(\text{SO}_4)_3}
$$

With the wrong $M$ you would get 0.114 mol, more than double the correct amount.

**(b) Convert 0.125 mol to grams.** *Estimate:* one eighth of about 340 g is a little over 40 g.

$$
0.125 \ \cancel{\text{mol}} \times \frac{342.14 \text{ g Al}_2(\text{SO}_4)_3}{1 \ \cancel{\text{mol}}} = \mathbf{42.8 \text{ g Al}_2(\text{SO}_4)_3}
$$

### Faded Example

The substance is glucose, **C₆H₁₂O₆**. Write each step on paper before opening its key.

> [!question] Step 1: Tally and molar mass
>
| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| C | 6 | 12.01 | ______ |
| H | ______ | 1.008 | ______ |
| O | ______ | ______ | ______ |
| **Total** |  |  | ______ |

> [!check]- Answer & Why
>
| Element | Count | × g/mol | Contribution (g/mol) |
| --- | --- | --- | --- |
| C | 6 | 12.01 | 72.06 |
| H | 12 | 1.008 | 12.096 |
| O | 6 | 16.00 | 96.00 |
| **Total** |  |  | **180.16** |
>
> The raw sum is 180.156. The counts are exact, and the sum is kept to two decimal places because 72.06 and 96.00 are known only that far.

> [!question] Step 2: 27.0 g of glucose to moles  
> Estimate first, then complete:

> [!check]- Answer & Why  
> *Estimate:* 27 out of 180 is a bit less than one sixth, about 0.15 mol.
>
> $$
> 27.0 \ \cancel{\text{g}} \times \frac{1 \text{ mol glucose}}{180.16 \ \cancel{\text{g}}} = \mathbf{0.150 \text{ mol glucose}}
> $$
>
> Grams sit on the bottom so that they cancel and leave moles.

> [!question] Step 3: 0.0750 mol of glucose to grams  
> Write the whole line yourself: estimate, unit factor, cancellation, rounded answer.

> [!check]- Answer & Why  
> *Estimate:* 0.075 of about 180 g is about 14 g.
>
> $$
> 0.0750 \ \cancel{\text{mol}} \times \frac{180.16 \text{ g glucose}}{1 \ \cancel{\text{mol}}} = \mathbf{13.5 \text{ g glucose}}
> $$
>
> Moles sit on the bottom this time. 0.0750 has three significant figures (leading zeros do not count), so the answer has three.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **One specific isotopic molecule** | A tabulated $M$ is an average over natural isotopes. For example, no single Cl atom has a mass of 35.45 u. | Treat $M$ as describing a large natural sample. |
| **Isotopically enriched sample** | Heavy water, D₂O, is made with hydrogen-2 (D, about 2.014 g/mol). Its $M$ is about 20.03, not 18.02 g/mol. | Use the isotope masses actually present. |
| **Entity not named** | "1 mol of oxygen" could mean O atoms (16.00 g) or O₂ molecules (32.00 g). | Write the formula after "mol". |
| **Mixtures** | Air or salt water has no fixed formula, so this tally method does not apply. | Find the mass of each pure substance first. |
| **Volume given instead of mass** | 25 mL of a liquid is not automatically 25 g. | Start from a mass in grams. |
| **Molar mass rounded too early** | Using 180 instead of 180.16 can shift the third significant figure. | Carry at least one more significant figure than your data, and round at the end. |

A state label does not change $M$: H₂O(l) and H₂O(g) are both 18.02 g/mol.

### Exit Check (Unassisted Problem & Transfer)

Close the worked examples. Use only the atomic molar mass table, paper and a calculator.

> [!question] Exit 1: Magnesium nitrate, Mg(NO₃)₂  
> a. Find the molar mass, showing the atom tally.  
> b. Convert 37.1 g to moles.  
> c. Convert 0.0400 mol to grams.

> [!check]- Answer & Why  
> **a.** The outer 2 multiplies both N and O: Mg 1, N 2, O 6.
>
> $$
> M = 24.31 + 2(14.01) + 6(16.00) = \mathbf{148.33 \text{ g/mol}}
> $$
>
> **b.** *Estimate:* 37 out of about 148 is one quarter.
>
> $$
> 37.1 \ \cancel{\text{g}} \times \frac{1 \text{ mol}}{148.33 \ \cancel{\text{g}}} = \mathbf{0.250 \text{ mol Mg(NO}_3)_2}
> $$
>
> **c.** *Estimate:* 0.04 × 150 is about 6 g.
>
> $$
> 0.0400 \ \cancel{\text{mol}} \times \frac{148.33 \text{ g}}{1 \ \cancel{\text{mol}}} = \mathbf{5.93 \text{ g Mg(NO}_3)_2}
> $$
>
> If you got $M = 86.32$, you left out the outer subscript.

> [!question] Exit 2 (Transfer): The torn label  
> A jar holds a white solid that is NaCl, KCl or CaCl₂. A 0.150 mol sample has a mass of 11.18 g. Which is it? Justify your answer with a calculation.

> [!check]- Answer & Why  
> Molar mass is grams **per** mole, so divide the mass by the amount:
>
> $$
> M = \frac{11.18 \text{ g}}{0.150 \text{ mol}} = 74.5 \text{ g/mol}
> $$
>
| Candidate | $M$ (g/mol) |
| --- | --- |
| NaCl | 22.99 + 35.45 = 58.44 |
| **KCl** | 39.10 + 35.45 = **74.55** |
| CaCl₂ | 40.08 + 2(35.45) = 110.98 |
>
> It is consistent with **KCl**. The same relationship that converts mass and moles can also identify which of a set of known candidates you have. A molar mass match alone would not prove identity for a completely unknown solid, since different substances can have similar values.

> [!question] Exit 3 (Transfer): Name the entity  
> How many moles are in 8.00 g of oxygen **gas**? A classmate answers 0.500 mol. Find the correct value and the classmate's error.

> [!check]- Answer & Why  
> Oxygen gas consists of O₂ molecules, so $M = 2(16.00) = 32.00$ g/mol.
>
> $$
> 8.00 \ \cancel{\text{g}} \times \frac{1 \text{ mol O}_2}{32.00 \ \cancel{\text{g}}} = \mathbf{0.250 \text{ mol O}_2}
> $$
>
> The classmate divided by 16.00, the molar mass of O **atoms**. The arithmetic was fine, but the entity was wrong.

### Retention Anchors

**Decision triggers**

| You see... | You do... |
| --- | --- |
| a formula and need $M$ | tally, then sum count × atomic molar mass |
| grams, and want moles | use $\dfrac{1 \text{ mol}}{M \text{ g}}$ |
| moles, and want grams | use $\dfrac{M \text{ g}}{1 \text{ mol}}$ |
| mass and moles, and want $M$ | divide grams by moles |

**Invariants**

$$
n = \frac{m}{M} \qquad m = nM
$$

- The unit you start with cancels, and only the unit you want remains.
- $M$ depends on the formula (and isotope makeup), not on how much you have.

**Error traps**

- Multiplying by $M$ by habit. Check the units.
- Skipping the subscript outside parentheses. Multiply it through.
- Using O when the substance is O₂.
- Skipping the estimate. It takes seconds and catches an upside-down factor.
- Rounding $M$ early.
