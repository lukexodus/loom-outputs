## Mole Ratios and Mass-to-Mass Stoichiometry

### Advance Organizer

**Goal.** Given a balanced chemical equation and the mass of *one* substance in it, calculate the mass of *any other* substance in that equation by hand. Then prove the answer is right by showing that total reactant mass equals total product mass.

**Where this applies.** You can use this procedure whenever all three of these hold:

- You have a balanced equation.
- You know the mass of one species, such as a reactant you start with or a product you want.
- You want the mass of another species in the same equation.

**Prerequisites (one-sentence refreshers).**

- *Balancing by inspection (ch03.it01):* a balanced equation has the same number of each kind of atom on both sides, and the coefficients (the big numbers in front of formulas) tell you how many of each entity take part.
- *Conversion chains (ch02.it03, ch02.it02):* you can turn grams into moles by dividing by molar mass (the mass of one mole, in g/mol, found by adding up the atom tally), and moles into grams by multiplying, with every unit written so it cancels.

**Pre-trained term.** *Stoichiometry* (stoy-key-AHM-uh-tree) is the bookkeeping of how much of each substance is used or made in a reaction. It is the "recipe arithmetic" of chemistry.

**Three ideas this unit adds.**

1. Coefficients are **mole** ratios, not mass ratios.
2. A **four-step bridge** carries you from mass of A to mass of B.
3. A **whole-reaction mass check** audits your answer.

---

> [!question] Entry Prediction  
> The balanced equation for making water is
>
> $$
> 2\,\text{H}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{H}_2\text{O}(l)
> $$
>
> The coefficients say 2 : 1 : 2. Suppose $4.00\ \text{g}$ of hydrogen gas reacts completely. Using the 2 : 1 ratio of H₂ to O₂, a quick guess is "half as much O₂, so $2.00\ \text{g}$ of O₂." Is that right? If not, roughly how many grams of O₂ are needed, and what should the total mass of water formed be?

> [!check]- Answer & Why  
> $2.00\ \text{g}$ is **wrong**. About $31.7\ \text{g}$ of O₂ is needed, and about $35.7\ \text{g}$ of water forms.
>
> The 2 : 1 ratio counts *molecules* (and therefore moles), not grams. An O₂ molecule is about 16 times heavier than an H₂ molecule, so each O₂ molecule weighs far more than each H₂ molecule. The two reactants therefore weigh about $4.00 : 31.7$, roughly 1 : 8, even though they are used in a 2 : 1 ratio by count. The rest of this unit shows how to get these numbers and why the water mass equals $4.00 + 31.7$.

---

### Conceptual Why + Worked Example

#### Why coefficients count moles, not grams

Think of a sandwich recipe: **2 buns + 1 patty → 1 burger**. The ratio is 2 : 1 by *count*. A bun might weigh $50\ \text{g}$ and a patty $100\ \text{g}$. By *mass* the ratio is $100\ \text{g} : 100\ \text{g}$, or 1 : 1. A count ratio and a mass ratio are different things because the items weigh different amounts.

A chemical equation works the same way. In $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$, the coefficients count how many molecules take part: 2 H₂ molecules per 1 O₂ molecule. A mole is just a very large, fixed count ($6.022 \times 10^{23}$ entities). If you scale a recipe by a factor, every ingredient scales by the same factor, so "2 molecules : 1 molecule" becomes "2 mol : 1 mol" or "2 × 10²³ : 1 × 10²³." The ratio of counts never changes when you scale it up. The ratio of masses is different because each species has its own molar mass.

| Species | Coefficient | Moles (from the equation) | Molar mass (g/mol) | Mass for that many moles |
| --- | --- | --- | --- | --- |
| H₂ | 2 | 2 mol | 2.016 | $2 \times 2.016 = 4.032\ \text{g}$ |
| O₂ | 1 | 1 mol | 32.00 | $1 \times 32.00 = 32.00\ \text{g}$ |
| H₂O | 2 | 2 mol | 18.02 | $2 \times 18.02 = 36.04\ \text{g}$ |

The mole ratio is 2 : 1 : 2, but the mass ratio is $4.032 : 32.00 : 36.04$, about 1 : 8 : 9.

#### Mass is still conserved even though the mole total changes

Reactants: $2 + 1 = 3$ mol of molecules. Products: $2$ mol of molecules. The mole total dropped, but the masses are $4.032 + 32.00 = 36.03\ \text{g}$ going in and $36.04\ \text{g}$ coming out (equal within rounding). This is the closed-system mass ledger from Chapter 1 applied to a reaction. Atoms are only rearranged, so atoms of H and O are all still there afterward. Mass belongs to the atoms (almost all of it sits in the nuclei), and atoms are never lost, so the *number of molecules* can change while the *total mass* cannot.

---

#### The four-step bridge

You cannot jump straight from grams of A to grams of B. Grams of different substances are not in the equation's ratio. Moles are. So you convert to moles, switch species using the coefficients, and convert back.

```mermaid
flowchart LR
  A["Step 1: mass of A (g)"] -->|"÷ molar mass of A (g/mol)"| B["Step 2: moles of A"]
  B -->|"× coefficient of B ÷ coefficient of A (mole ratio)"| C["Step 3: moles of B"]
  C -->|"× molar mass of B (g/mol)"| D["Step 4: mass of B (g)"]
```

Only the middle arrow switches from species A to species B. The two outer arrows are the grams ↔ moles conversions you already know.

---

#### Worked example: burning methane

Natural gas is mostly methane, CH₄. It burns completely in oxygen:

$$
\text{CH}_4(g) + 2\,\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\,\text{H}_2\text{O}(g)
$$

**Question.** If $10.0\ \text{g}$ of CH₄ burns completely, what mass of O₂ is used, and what masses of CO₂ and H₂O form?

**Step 0 — Check the equation is balanced.** Left side: C 1, H 4, O 4. Right side: C 1, H $2 \times 2 = 4$, O $2 + 2 = 4$. Balanced. If the atom tally did not match, every ratio below would be wrong, so this check comes first.

**Step 0.5 — Molar masses (from atom tallies).** Use C = 12.01, H = 1.008, O = 16.00 g/mol.

- CH₄: $12.01 + 4(1.008) = 16.04\ \text{g/mol}$
- O₂: $2(16.00) = 32.00\ \text{g/mol}$
- CO₂: $12.01 + 2(16.00) = 44.01\ \text{g/mol}$
- H₂O: $2(1.008) + 16.00 = 18.02\ \text{g/mol}$

**Step 1 → 2: grams of CH₄ to moles of CH₄.** We divide by the molar mass because molar mass is "grams per one mole," so grams ÷ (g/mol) leaves mol.

$$
10.0\ \text{g CH}_4 \times \frac{1\ \text{mol CH}_4}{16.04\ \text{g CH}_4} = 0.62344\ \text{mol CH}_4
$$

(Extra digits are kept on purpose and rounded once at the end.)

**Step 2 → 3: moles of CH₄ to moles of each other species.** The coefficients are the mole ratio. Write each as a fraction with the *wanted* species on top and the *given* species on the bottom so that "mol CH₄" cancels.

$$
0.62344\ \text{mol CH}_4 \times \frac{2\ \text{mol O}_2}{1\ \text{mol CH}_4} = 1.2469\ \text{mol O}_2
$$

$$
0.62344\ \text{mol CH}_4 \times \frac{1\ \text{mol CO}_2}{1\ \text{mol CH}_4} = 0.62344\ \text{mol CO}_2
$$

$$
0.62344\ \text{mol CH}_4 \times \frac{2\ \text{mol H}_2\text{O}}{1\ \text{mol CH}_4} = 1.2469\ \text{mol H}_2\text{O}
$$

The coefficients 1 and 2 are exact counted numbers, so they never limit significant figures.

**Step 3 → 4: moles back to grams.**

$$
1.2469\ \text{mol O}_2 \times \frac{32.00\ \text{g}}{1\ \text{mol O}_2} = 39.9\ \text{g O}_2
$$

$$
0.62344\ \text{mol CO}_2 \times \frac{44.01\ \text{g}}{1\ \text{mol CO}_2} = 27.4\ \text{g CO}_2
$$

$$
1.2469\ \text{mol H}_2\text{O} \times \frac{18.02\ \text{g}}{1\ \text{mol H}_2\text{O}} = 22.5\ \text{g H}_2\text{O}
$$

Each is rounded to 3 significant figures, matching the 3 in $10.0\ \text{g}$.

**Step 5 — Whole-reaction mass check.** Add up everything that goes in and everything that comes out:

|  | Mass (g) |
| --- | --- |
| Reactants: $10.0 + 39.9$ | **49.9** |
| Products: $27.4 + 22.5$ | **49.9** |

The totals match, so the arithmetic and the balancing are consistent. This check is independent of the calculation: it uses conservation of mass, not molar-mass conversions. It would fail if you used a wrong coefficient, an unbalanced equation, or a wrong molar mass.

**Sanity check on magnitudes.** The mole ratio of CH₄ : O₂ is 1 : 2, but the mass ratio is $10.0 : 39.9$, about 1 : 4. That is what we expect because O₂ (32.00 g/mol) is twice as heavy per mole as CH₄ (16.04 g/mol), so $2 \times 2 = 4$.

---

### Faded Example

Ammonia (NH₃), the raw material for most fertilizers, is made from nitrogen and hydrogen gas:

$$
\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)
$$

Use N = 14.01, H = 1.008. Molar masses: N₂ = $28.02\ \text{g/mol}$, H₂ = $2.016\ \text{g/mol}$, NH₃ = $17.03\ \text{g/mol}$.

**Question.** If $50.0\ \text{g}$ of N₂ reacts completely, find (a) the mass of NH₃ formed and (b) the mass of H₂ used. Then (c) run the whole-reaction mass check.

**Given (Step 1 → 2, done for you):**

$$
50.0\ \text{g N}_2 \times \frac{1\ \text{mol N}_2}{28.02\ \text{g N}_2} = 1.7844\ \text{mol N}_2
$$

**Your turn.**

- Step 2 → 3 for NH₃: $1.7844\ \text{mol N}_2 \times \dfrac{\boxed{\ \ }\ \text{mol NH}_3}{\boxed{\ \ }\ \text{mol N}_2} = \boxed{\ \ }\ \text{mol NH}_3$
- Step 3 → 4 for NH₃: multiply by the molar mass of NH₃ → $\boxed{\ \ }\ \text{g NH}_3$
- (b) Repeat Steps 2 → 3 → 4 for H₂ → $\boxed{\ \ }\ \text{g H}_2$
- (c) Compare $\text{mass N}_2 + \text{mass H}_2$ with mass NH₃.

> [!question] Faded Example: complete (a), (b), and (c) on paper  
> Fill in every box, write all units so they cancel, and then check your totals against each other.

> [!check]- Answer & Why  
> **(a)** The ratio is $\dfrac{2\ \text{mol NH}_3}{1\ \text{mol N}_2}$ (wanted species on top, given on the bottom).
>
> $$
> 1.7844\ \text{mol N}_2 \times \frac{2\ \text{mol NH}_3}{1\ \text{mol N}_2} = 3.5688\ \text{mol NH}_3
> $$
>
>
>
> $$
> 3.5688\ \text{mol NH}_3 \times \frac{17.03\ \text{g}}{1\ \text{mol NH}_3} = 60.8\ \text{g NH}_3
> $$
>
> **(b)** The ratio is $\dfrac{3\ \text{mol H}_2}{1\ \text{mol N}_2}$.
>
> $$
> 1.7844\ \text{mol N}_2 \times \frac{3\ \text{mol H}_2}{1\ \text{mol N}_2} = 5.3532\ \text{mol H}_2
> $$
>
>
>
> $$
> 5.3532\ \text{mol H}_2 \times \frac{2.016\ \text{g}}{1\ \text{mol H}_2} = 10.8\ \text{g H}_2
> $$
>
> **(c)** Reactants: $50.0 + 10.8 = 60.8\ \text{g}$. Product: $60.8\ \text{g}$. They match.
>
> **Why this works.** Mass drops from 4 mol of gas molecules to 2, yet the grams balance, because the same N and H atoms are present on both sides. Notice that H₂ is "3 parts" by mole but only about one-fifth as much by mass as N₂ ($10.8$ vs $50.0$), because each H₂ is about 14 times lighter than an N₂. If you got about $50.0 \times 3 = 150\ \text{g}$ of H₂ by using the coefficient 3 as a mass multiplier, the mass check would have flagged it immediately: $200\ \text{g}$ in would not equal $60.8\ \text{g}$ out.

---

### Boundary Conditions & Failure Modes

The procedure is only as good as its inputs. Here is when it breaks.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Equation not balanced** | The mole ratio is wrong, so every answer is wrong. | Balance first and verify the atom tally. |
| **Using coefficients as mass ratios** | You skip the molar-mass conversions and get answers off by large factors. | Always go through moles: grams → mol → mol → grams. |
| **Ratio fraction upside down** | The answer is off by the ratio squared. | Put the *wanted* species' coefficient on top, the *given* species' on the bottom. Check that "mol of given" cancels. |
| **Mass given is not pure substance** | $10\ \text{g}$ of a solution contains less than $10\ \text{g}$ of the dissolved substance. | Use only the mass of the actual reacting species. |
| **Reaction does not go all the way** | The numbers describe a reaction that runs to completion. A run that stops partway gives less product than calculated. | This unit assumes complete reaction. Later units treat what happens when it does not. |
| **Amounts of two reactants both given** | This unit tells you the amount of *one* species and treats all others as available as needed. When two amounts are given, you need a new decision rule. | That is the next unit (ch03.it04). Do not guess here. |

**An unbalanced equation shows up in the mass check.** Suppose someone uses the unbalanced $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}$ (1 : 1 : 1) with $4.00\ \text{g}$ H₂. They get $1.984\ \text{mol}$ of each species: $63.5\ \text{g}$ O₂ and $35.7\ \text{g}$ H₂O. Reactants: $4.00 + 63.5 = 67.5\ \text{g}$, but only $35.7\ \text{g}$ of product. About $31.8\ \text{g}$ has vanished, which the closed-system mass ledger forbids. The failed check tells you the equation is the problem.

**One invariance to trust.** If you double every coefficient (e.g., $4\,\text{H}_2 + 2\,\text{O}_2 \rightarrow 4\,\text{H}_2\text{O}$), the mole *ratios* are identical (4 : 2 = 2 : 1) and your final grams are identical. If your answer changes when you scale the equation, you made an error.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Magnesium burns in oxygen with a bright white flame:
>
> $$
> 2\,\text{Mg}(s) + \text{O}_2(g) \rightarrow 2\,\text{MgO}(s)
> $$
>
> Use Mg = 24.31, O = 16.00. If $6.00\ \text{g}$ of Mg burns completely, find the mass of O₂ used and the mass of MgO formed. Write the four-step bridge with every unit factor, then do the whole-reaction mass check.

> [!check]- Answer & Why  
> Molar masses: Mg = $24.31$, O₂ = $32.00$, MgO = $24.31 + 16.00 = 40.31\ \text{g/mol}$. The equation is balanced (Mg 2 = 2, O 2 = 2).
>
> $$
> 6.00\ \text{g Mg} \times \frac{1\ \text{mol Mg}}{24.31\ \text{g Mg}} = 0.24681\ \text{mol Mg}
> $$
>
>
>
> $$
> 0.24681\ \text{mol Mg} \times \frac{1\ \text{mol O}_2}{2\ \text{mol Mg}} = 0.12341\ \text{mol O}_2 \quad\Rightarrow\quad 0.12341 \times 32.00 = 3.95\ \text{g O}_2
> $$
>
>
>
> $$
> 0.24681\ \text{mol Mg} \times \frac{2\ \text{mol MgO}}{2\ \text{mol Mg}} = 0.24681\ \text{mol MgO} \quad\Rightarrow\quad 0.24681 \times 40.31 = 9.95\ \text{g MgO}
> $$
>
> **Mass check:** $6.00 + 3.95 = 9.95\ \text{g}$ in, and $9.95\ \text{g}$ out. ✔
>
> **Why.** The O₂ ratio is $\frac{1}{2}$ because the equation uses 1 O₂ for every 2 Mg. The MgO ratio is 1 because 2 Mg give 2 MgO. The solid gains mass ($6.00 \to 9.95\ \text{g}$) because oxygen atoms from the gas join the metal, which is the closed-system ledger at work.

> [!question] Transfer Problem (reverse direction)  
> Heating potassium chlorate decomposes it and releases oxygen gas:
>
> $$
> 2\,\text{KClO}_3(s) \rightarrow 2\,\text{KCl}(s) + 3\,\text{O}_2(g)
> $$
>
> Use K = 39.10, Cl = 35.45, O = 16.00. A student wants to collect $4.80\ \text{g}$ of O₂. What mass of KClO₃ must decompose completely, and how much KCl is left behind? Check your totals. Note that here you start from a *product*, not a reactant.

> [!check]- Answer & Why  
> Molar masses: KClO₃ = $39.10 + 35.45 + 3(16.00) = 122.55\ \text{g/mol}$; KCl = $39.10 + 35.45 = 74.55\ \text{g/mol}$; O₂ = $32.00\ \text{g/mol}$. The equation is balanced (K 2 = 2, Cl 2 = 2, O 6 = 6).
>
> $$
> 4.80\ \text{g O}_2 \times \frac{1\ \text{mol O}_2}{32.00\ \text{g O}_2} = 0.1500\ \text{mol O}_2
> $$
>
>
>
> $$
> 0.1500\ \text{mol O}_2 \times \frac{2\ \text{mol KClO}_3}{3\ \text{mol O}_2} = 0.1000\ \text{mol KClO}_3 \quad\Rightarrow\quad 0.1000 \times 122.55 = 12.3\ \text{g KClO}_3
> $$
>
>
>
> $$
> 0.1500\ \text{mol O}_2 \times \frac{2\ \text{mol KCl}}{3\ \text{mol O}_2} = 0.1000\ \text{mol KCl} \quad\Rightarrow\quad 0.1000 \times 74.55 \approx 7.46\ \text{g KCl}
> $$
>
> **Mass check:** products $7.455 + 4.80 = 12.255 \approx 12.3\ \text{g}$, equal to the reactant mass. ✔
>
> **Why.** The bridge runs in any direction. The "given" species is simply the one you start with, and the ratio fraction is always (wanted coefficient) ÷ (given coefficient). Here that gives $\frac{2}{3}$ for KClO₃ because 3 O₂ come from 2 KClO₃. Mass is conserved even though $2$ mol of solid becomes $2$ mol of solid plus $3$ mol of gas: the mole total changed from 2 to 5, but the atoms (and so the grams) did not.

---

### Retention Anchors

**Decision triggers**

- "Balanced equation + one mass, want another mass" → run the four-step bridge: **g → mol → mol → g**.
- Before any math, verify the atom tally balances.
- After the math, add up reactant masses and product masses and compare.

**Invariants (always true)**

- Coefficients give **mole** ratios (and molecule-count ratios), never mass ratios.
- Total mass of reactants = total mass of products for a complete reaction in a closed system, even when the number of moles of gas or molecules changes.
- The mole-ratio fraction is $\dfrac{\text{coefficient of wanted species}}{\text{coefficient of given species}}$, and the "given" unit cancels.
- Coefficients are exact counted numbers. Significant figures come from the measured mass and the molar masses.

**Common error traps**

- ❌ *Coefficient as mass ratio:* "2 H₂ : 1 O₂ means $2\ \text{g}$ : $1\ \text{g}$." No: that is $4.032\ \text{g} : 32.00\ \text{g}$, about 1 : 8.
- ❌ *"Mole count changed, so mass changed."* Mass tracks atoms, not molecule count; atoms are only rearranged.
- ❌ *Skipping the middle arrow:* multiplying grams of A directly by the coefficient ratio.
- ❌ *Inverting the mole ratio:* check that "mol of given" cancels.
- ❌ *Rounding early:* carry extra digits, round once at the end.

**Spiral links.** This unit is the Chapter 1 closed-system mass ledger (ch01.it01) applied to a reaction, powered by the grams ↔ moles bridge from ch02.it02. **Next:** ch03.it04 asks what changes when you are given masses of *two* reactants at once.
