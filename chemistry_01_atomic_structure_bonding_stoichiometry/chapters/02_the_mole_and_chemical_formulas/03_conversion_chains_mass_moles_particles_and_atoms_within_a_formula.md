## Conversion Chains: Mass, Moles, Particles, and Atoms Within a Formula

### Advance Organizer

**Goal.** Start with a mass of a compound you can weigh. Finish with a count of one named kind of particle, such as the oxygen atoms inside it. Write every conversion factor with its units, and check that the final size makes sense.

**What you already have.**

- From ch02.it02: molar mass (grams per mole) comes from tallying atoms in the formula, and it lets you convert grams to moles and back.
- From ch02.it01: one mole is $6.022 \times 10^{23}$ of whatever you are counting, just as one dozen is 12.
- From ch01.it04: subscripts count atoms, and a subscript outside parentheses multiplies everything inside.

**New in this unit (three ideas).**

1. Moles ↔ particles, using Avogadro's constant as a conversion factor.
2. Atoms per formula as a multiplier that moves you from "moles of compound" to "moles of one kind of atom."
3. Longer chains of unit factors, with significant-figure discipline.

**Use this when** a question gives a mass (or a count) of a substance and asks for a different quantity: particles, atoms of one element, or grams.

---

> [!question] Entry Prediction  
> A learner wants the number of oxygen atoms in $25.0\ \text{g}$ of aluminum sulfate, $\text{Al}_2(\text{SO}_4)_3$. They compute $25.0 \times 12 \times 6.022 \times 10^{23}$ and get about $1.8 \times 10^{26}$. Before reading on, predict two things. (a) What is wrong with the setup, as seen from the units? (b) Is the answer too big or too small, and by roughly how much?
>
> > [!check]- Answer & Why  
> > (a) Avogadro's constant converts **moles** to particles. The learner multiplied it by **grams**, so the units do not cancel: $\text{g} \times \frac{\text{particles}}{\text{mol}}$ leaves "g·particles/mol", which is not a count of anything. Grams must first become moles, using the molar mass.
> >
> > (b) The result is too big. Skipping the step "divide by 342.14 g/mol" leaves the answer too large by a factor of 342.14. The correct value is about $5.28 \times 10^{23}$, and $1.8 \times 10^{26} \div 5.28 \times 10^{23} \approx 342$. A missing molar-mass step always shows up as a wrong-sized number as well as wrong units.

---

### Conceptual Why + Worked Example

#### Why each step works

**Concrete first: wheels on bicycles.** Suppose a shop has 5 bicycles and each bicycle has 2 wheels. You find the wheel count by multiplying: $5 \text{ bikes} \times \frac{2 \text{ wheels}}{1 \text{ bike}} = 10 \text{ wheels}$. The "2 wheels per bike" fact is exact, because you counted it. It works as a conversion factor equal to 1, since 1 bike and 2 wheels describe the same package.

A formula works the same way. One formula unit of $\text{Al}_2(\text{SO}_4)_3$ is a package containing 2 Al atoms, 3 S atoms, and 12 O atoms. The 12 comes from the parentheses: each $\text{SO}_4$ group has 4 O, and there are 3 groups, so $3 \times 4 = 12$.

**The same logic holds at mole scale.** A mole is just a very large dozen. If 1 formula unit contains 12 O atoms, then 1 *mole* of formula units contains 12 *moles* of O atoms. The ratio survives scaling up because both sides are multiplied by the same $6.022 \times 10^{23}$.

**Why grams cannot jump straight to particles.** A balance measures mass, and each kind of particle has a different mass. A mole of $\text{Al}_2(\text{SO}_4)_3$ weighs $342.14\ \text{g}$, while a mole of $\text{H}_2\text{O}$ weighs $18.02\ \text{g}$. Avogadro's constant knows nothing about mass, so molar mass must come first. Grams → moles → particles. There are no shortcuts.

#### The chain as a picture

```mermaid
flowchart LR
  A["grams of compound"] -->|"÷ molar mass (g/mol)"| B["moles of compound"]
  B -->|"× atoms per formula (exact, from subscripts)"| C["moles of one kind of atom"]
  C -->|"× 6.022×10^23 per mol"| D["number of those atoms"]
  B -->|"× 6.022×10^23 per mol"| E["number of formula units"]
```

Each arrow is one unit factor. Notice that grams connect only to moles, and only through molar mass.

---

#### Worked Example: Oxygen atoms in $25.0\ \text{g}$ of $\text{Al}_2(\text{SO}_4)_3$

**Step 0: Name the target entity.** We want *oxygen atoms*, not formula units and not $\text{O}_2$ molecules. This choice decides which factor appears in step 3.

**Step 1: Molar mass from the atom tally.** Use table masses: Al $26.98$, S $32.06$, O $16.00$ g/mol.

| Element | Atoms per formula | Mass contribution |
| --- | --- | --- |
| Al | 2 | $2 \times 26.98 = 53.96$ |
| S | 3 | $3 \times 32.06 = 96.18$ |
| O | $3 \times 4 = 12$ | $12 \times 16.00 = 192.00$ |

$$
M = 53.96 + 96.18 + 192.00 = 342.14\ \text{g/mol}
$$

*Why:* the molar mass of a compound is the sum over every atom in one formula unit, with the parenthesis multiplier applied.

**Step 2: Grams → moles of compound.**

$$
25.0\ \text{g} \times \frac{1\ \text{mol Al}_2(\text{SO}_4)_3}{342.14\ \text{g}} = 0.07307\ \text{mol Al}_2(\text{SO}_4)_3
$$

*Why:* the factor is written with grams on the bottom so grams cancel. I am carrying four digits here (the true value is $0.0730696\ldots$) and will round only at the end.

**Step 3: Moles of compound → moles of O atoms.**

$$
0.07307\ \text{mol Al}_2(\text{SO}_4)_3 \times \frac{12\ \text{mol O atoms}}{1\ \text{mol Al}_2(\text{SO}_4)_3} = 0.8768\ \text{mol O atoms}
$$

*Why:* each formula unit contains 12 O atoms, so each mole of formula units contains 12 mol of O atoms.

**Step 4: Moles of O atoms → number of O atoms.**

$$
0.8768\ \text{mol O atoms} \times \frac{6.022 \times 10^{23}\ \text{O atoms}}{1\ \text{mol O atoms}} = 5.280 \times 10^{23}\ \text{O atoms}
$$

**Step 5: Significant figures.**

- $25.0\ \text{g}$ has 3 significant figures, and it is the limiting measurement.
- The molar mass (5 digits) and $6.022 \times 10^{23}$ (4 digits) are more precise than that.
- The 12 and the 1 are counted or defined, so they are exact.

Round once, to 3 significant figures: $\boxed{5.28 \times 10^{23}\ \text{O atoms}}$.

**Step 6: Magnitude check.** $25\ \text{g}$ is much less than one molar mass ($342\ \text{g}$), so we have about $\tfrac{1}{14}$ mol of compound, roughly $0.07$ mol. Times 12 gives about $0.9$ mol of O atoms. That is just under one mole, so the count should be just under $6 \times 10^{23}$. $5.28 \times 10^{23}$ fits.

**All in one line** (every factor visible, every unit cancelling):

$$
25.0\ \text{g} \times \frac{1\ \text{mol compound}}{342.14\ \text{g}} \times \frac{12\ \text{mol O atoms}}{1\ \text{mol compound}} \times \frac{6.022 \times 10^{23}\ \text{O atoms}}{1\ \text{mol O atoms}}
$$

---

#### Misconception check: "formula unit" does not mean "atom"

The same $0.07307\ \text{mol}$ of compound holds many different counts, depending on what you name:

| Entity counted | Per formula unit | Number in $25.0\ \text{g}$ |
| --- | --- | --- |
| Formula units of $\text{Al}_2(\text{SO}_4)_3$ | 1 | $4.40 \times 10^{22}$ |
| Al atoms | 2 | $8.80 \times 10^{22}$ |
| S atoms | 3 | $1.32 \times 10^{23}$ |
| O atoms | 12 | $5.28 \times 10^{23}$ |
| **All atoms together** | **17** | $7.48 \times 10^{23}$ |

Each row is the formula-units count times that row's multiplier. The atom rows add up: $0.880 + 1.320 + 5.280 = 7.480$ (in units of $10^{23}$). One formula unit is a package of **17 atoms**, so "number of formula units" and "number of atoms" differ by a factor of 17. Always write the entity name next to every number and every mole.

---

### Faded Example

**Problem.** How many nitrogen atoms are in $8.50\ \text{g}$ of magnesium nitrate, $\text{Mg}(\text{NO}_3)_2$? Use Mg $24.31$, N $14.01$, O $16.00$ g/mol.

**Step 0 (given).** Target entity: N atoms. Atoms per formula unit: 1 Mg, $1 \times 2 = 2$ N, $3 \times 2 = 6$ O.

**Step 1 (given, with one blank).** Molar mass: $24.31 + 2(14.01) + 6(16.00) = $ **______** g/mol.

**Step 2 (partly given).** Grams → moles of compound: $8.50\ \text{g} \times \dfrac{1\ \text{mol}}{\text{______ g}} = $ **______** mol $\text{Mg}(\text{NO}_3)_2$.

**Step 3 (yours).** Write the factor that gives moles of N atoms, then compute.

**Step 4 (yours).** Write the factor that gives the number of N atoms, then compute.

**Step 5 (yours).** Decide how many significant figures to keep, and do a magnitude check.

> [!question] Complete steps 1–5 by hand, then open the key.
>
> > [!check]- Answer & Why  
> > **Step 1:** $24.31 + 28.02 + 96.00 = 148.33\ \text{g/mol}$.
> >
> > **Step 2:** $8.50\ \text{g} \times \dfrac{1\ \text{mol}}{148.33\ \text{g}} = 0.05730\ \text{mol Mg(NO}_3)_2$.
> >
> > **Step 3:** $0.05730\ \text{mol compound} \times \dfrac{2\ \text{mol N atoms}}{1\ \text{mol compound}} = 0.1146\ \text{mol N atoms}$. The 2 comes from the subscript outside the parentheses applied to the single N inside.
> >
> > **Step 4:** $0.1146\ \text{mol} \times \dfrac{6.022 \times 10^{23}\ \text{N atoms}}{1\ \text{mol}} = 6.902 \times 10^{22}\ \text{N atoms}$.
> >
> > **Step 5:** $8.50\ \text{g}$ has 3 significant figures, so the answer is $\boxed{6.90 \times 10^{22}\ \text{N atoms}}$. Magnitude check: $8.5\ \text{g}$ is a bit more than $\tfrac{1}{20}$ of the $148\ \text{g}$ molar mass, so about $0.06$ mol of compound and about $0.12$ mol of N. That is about a tenth of a mole, giving roughly $7 \times 10^{22}$. This matches.
> >
> > **Common slip:** using 1 N per formula unit because the N has no visible subscript. The $2$ outside the parentheses multiplies the N inside.

---

### Boundary Conditions & Failure Modes

**1. Only count entities the formula contains.** $\text{Al}_2(\text{SO}_4)_3$ is an *ionic solid*. Its particles are charged ions packed in a repeating three-dimensional array called a **lattice**. The reason is Coulomb's law (opposite charges attract, force $\propto q_1 q_2 / r^2$): every $\text{Al}^{3+}$ attracts all the $\text{SO}_4^{2-}$ groups around it, and every sulfate group attracts the aluminum ions around it. The attractions run in all directions, so no particular small group is separated from the rest. The formula gives only the *simplest ratio* of ions that makes the total charge zero: $2 \times (+3) + 3 \times (-2) = 0$. So the countable entity is the **formula unit**, and "one molecule of aluminum sulfate" does not exist. A covalent substance such as water *is* made of separate molecules, because its atoms share electrons in small clusters, and each cluster is a real, countable entity. Say "molecules" only for those.

**2. Atoms inside a compound are not free elements.** "12 mol of O atoms" does not mean 6 mol of $\text{O}_2$ gas. The oxygen in sulfate is bonded to sulfur. Count atoms, because that is what the subscripts tell you.

**3. Grams never meet Avogadro's constant directly.** If you see grams and particles in the same factor, stop. Insert molar mass.

**4. Subscript arithmetic.** Multiply a parenthesis subscript through every element inside it. Read $\text{Al}_2(\text{SO}_4)_3$ as 2 Al, 3 S, $3 \times 4 = 12$ O.

**5. Significant figures.** Counted numbers (subscripts, "1 mol") and defined numbers are exact and never limit precision. The measured mass usually does. Do not round between steps. Round once, at the end. We use $6.022 \times 10^{23}$ as a four-digit approximation of a number that is now defined exactly.

**6. Name the entity every time.** "0.877 mol" is incomplete. Is it moles of O atoms, or moles of compound? The label decides the next factor.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1 (unassisted)  
> How many hydrogen atoms are in $6.00\ \text{g}$ of glucose, $\text{C}_6\text{H}_{12}\text{O}_6$? Use C $12.01$, H $1.008$, O $16.00$ g/mol. Write every unit factor, round once, and check the magnitude.
>
> > [!check]- Answer & Why  
> > **Molar mass:** $6(12.01) + 12(1.008) + 6(16.00) = 72.06 + 12.096 + 96.00 = 180.16\ \text{g/mol}$.
> >
> > **Chain:**
> >
> > $$
> > 6.00\ \text{g} \times \frac{1\ \text{mol C}_6\text{H}_{12}\text{O}_6}{180.16\ \text{g}} \times \frac{12\ \text{mol H atoms}}{1\ \text{mol C}_6\text{H}_{12}\text{O}_6} \times \frac{6.022 \times 10^{23}\ \text{H atoms}}{1\ \text{mol H atoms}}
> > $$
> >
> > $= 0.03330\ \text{mol glucose} \to 0.3996\ \text{mol H atoms} \to 2.407 \times 10^{23}$, which rounds to $\boxed{2.41 \times 10^{23}\ \text{H atoms}}$ (3 significant figures, from $6.00\ \text{g}$).
> >
> > **Why it is right:** glucose is a molecular (covalent) substance, so counting molecules would also be valid. Here we count atoms, using the 12 H atoms per molecule. Magnitude: $6\ \text{g}$ is about $\tfrac{1}{30}$ of $180\ \text{g}$, giving about $0.033$ mol. Times 12 is about $0.4$ mol of H, which is a bit under half of $6 \times 10^{23}$, so about $2.4 \times 10^{23}$.

> [!question] Problem 2 (transfer: run the chain backwards, and test the boundary)  
> (a) What mass of $\text{Al}_2(\text{SO}_4)_3$ contains $1.00 \times 10^{23}$ sulfur atoms?  
> (b) A student asks for "the number of NaCl molecules in $10.0\ \text{g}$ of table salt." Explain what is wrong with the question and what quantity can be asked for instead.
>
> > [!check]- Answer & Why  
> > **(a)** Reverse the chain, with the same factors inverted so units still cancel:
> >
> > $$
> > 1.00 \times 10^{23}\ \text{S atoms} \times \frac{1\ \text{mol S atoms}}{6.022 \times 10^{23}\ \text{S atoms}} \times \frac{1\ \text{mol compound}}{3\ \text{mol S atoms}} \times \frac{342.14\ \text{g}}{1\ \text{mol compound}}
> > $$
> >
> > $= 0.1661\ \text{mol S} \to 0.05535\ \text{mol compound} \to 18.94\ \text{g}$, so $\boxed{18.9\ \text{g}}$. Why the 3 is on the bottom: we are going from S atoms back to compound, and each compound unit contributes 3 S atoms. Magnitude: $10^{23}$ is about $\tfrac{1}{6}$ mol of S, about $\tfrac{1}{18}$ mol of compound, and $342/18 \approx 19\ \text{g}$.
> >
> > **(b)** NaCl is an ionic solid, a lattice of $\text{Na}^+$ and $\text{Cl}^-$ ions attracting each other in every direction, with no separate two-atom unit. The valid entity is the **formula unit** NaCl (one $\text{Na}^+$ and one $\text{Cl}^-$ in the ratio the formula gives). With $M = 22.99 + 35.45 = 58.44\ \text{g/mol}$, we get $10.0\ \text{g} \to 0.1711\ \text{mol} \to 1.03 \times 10^{23}$ formula units. You could also ask for ions: $1.03 \times 10^{23}\ \text{Na}^+$ ions and the same number of $\text{Cl}^-$ ions, giving $2.06 \times 10^{23}$ ions in total.

---

### Retention Anchors

**Decision triggers**

- Given grams and asked for any count → **grams → moles first** (÷ molar mass), then moles → count.
- Asked about *one kind of atom* inside a compound → insert the **atoms-per-formula factor** between moles of compound and the count.
- Count of formula units vs. atoms → they differ by the formula's total atom count (17 for $\text{Al}_2(\text{SO}_4)_3$).
- Ionic compound → say **formula units** and **ions**. Never "molecules."

**Invariants**

- The mole is a counting unit, like a dozen: $6.022 \times 10^{23}$ per mol, for any entity.
- Every factor equals 1 (the numerator and denominator describe the same amount), and all units cancel except the target.
- The ratio "12 O atoms : 1 formula unit" is the same at every scale, from one unit to one mole.
- Counted numbers are exact. The measured number with the fewest significant figures sets the answer's precision.

**Error traps**

- ✗ Multiplying grams by Avogadro's constant (the answer comes out too large by a factor of the molar mass).
- ✗ Forgetting to multiply a parenthesis subscript through every atom inside it.
- ✗ Reading "mol O atoms" as "mol $\text{O}_2$."
- ✗ Rounding in the middle of the chain.
- ✗ Skipping the magnitude check: compare the sample's mass to the molar mass first, to see whether you have a fraction of a mole or many moles.
