## Isotopes, Ions, and Average Atomic Mass

### Advance Organizer

**Where you are:** Chapter 1 asks what atoms are made of and why mass is conserved. You already know the nuclear atom: a tiny, dense, positive nucleus holds protons and neutrons, and electrons surround it.

**Quick refreshers (one sentence each):**

- **Nuclear notation:** in $^{A}_{Z}\mathrm{X}$, $Z$ is the number of protons (it sets the element) and $A$ = protons + neutrons.
- **Percent and unknowns:** a percent is part ÷ whole × 100, and one unknown in one equation can be isolated by algebra.
- **Significant figures:** measured numbers carry uncertainty, so carry extra digits and round once at the end.

**The problem this unit solves:** Two puzzles remain from the last unit.

1. A periodic table lists chlorine's mass as 35.45. But every atom has a whole number of protons and neutrons, so how can a mass be 35.45?
2. Atoms in chemistry gain or lose electrons. What exactly changes, what never changes, and how do you count particles afterward?

> [!question] Entry Prediction  
> Two chlorine atoms are identical except that one has 18 neutrons and the other has 20 neutrons.  
> (a) Do you expect them to react differently with sodium metal?  
> (b) The table gives chlorine's mass as 35.45. Do you expect to find a single chlorine atom with that mass?  
> Commit to an answer and a reason for each before opening the key.
>
> > [!check]- Answer & Why  
> > (a) **No, essentially identical.** Chemistry is controlled by electrons, and electrons are pulled by the nucleus's *charge*. Neutrons have zero charge, so extra neutrons barely affect how the electrons behave.  
> > (b) **No.** An atom has a whole number of protons and neutrons, so 35.45 is not the mass of any single atom. It is an *average* over a mixture of atoms. The rest of the unit builds both ideas.

### Concrete-to-Abstract Model

#### Concrete case: two kinds of chlorine

Natural chlorine is a mixture of two kinds of atoms:

| Species | $Z$ (protons) | $A$ | Neutrons $= A - Z$ | Electrons | Net charge |
| --- | --- | --- | --- | --- | --- |
| $^{35}_{17}\mathrm{Cl}$ | 17 | 35 | 18 | 17 | 0 |
| $^{37}_{17}\mathrm{Cl}$ | 17 | 37 | 20 | 17 | 0 |

Atoms with the **same $Z$ but different neutron counts** are called **isotopes** of that element. Both rows are chlorine because $Z = 17$ in both. Reading the names: "chlorine-35" and "chlorine-37" mean $A = 35$ and $A = 37$.

**Why isotopes behave the same chemically.** By Coulomb's law, the force on an electron from the nucleus is proportional to (nuclear charge × electron charge) ÷ distance². Only protons contribute to the nuclear charge. A neutron has charge 0, so adding neutrons adds nothing to that product. Both chlorines pull on their 17 electrons with the same $+17$ attraction, and the electrons settle into the same arrangement. The same arrangement means the same chemistry. The neutrons only add mass (an electron is roughly 1/1800 the mass of a proton or neutron).

This also revises Dalton's model, which said all atoms of an element have identical mass. That claim is false, but the law of definite proportions still holds. Nearly every natural sample of chlorine contains the same mix of the two isotopes, so the mass ratio in a compound stays fixed.

#### Ions: changing electrons, never protons

An **ion** is an atom (or group of atoms) with unequal protons and electrons, so it carries a net charge. Net charge is signed addition (established earlier), so:

$$
\text{ion charge} = (\text{number of protons}) - (\text{number of electrons})
$$

In ordinary chemical change (heating, dissolving, burning), electrons move between atoms but the nucleus is untouched. $Z$ never changes, so the element's identity never changes. Gaining electrons makes the charge more negative. Losing electrons makes it more positive.

```mermaid
flowchart TD
  A["Atom of element X"] --> N["Nucleus: Z protons plus N neutrons"]
  A --> E["Electron cloud: e electrons"]
  N --> Z["Z: sets the element and the nuclear charge +Z"]
  N --> M["N: changes only the mass number A = Z + N"]
  E --> C["Ion charge = Z minus e"]
  Z --> CH["Chemistry: electrons feel the pull of +Z"]
  C --> CH
  M -.-> W["Almost no chemical effect"]
```

#### Procedure: particle counts from a symbol

1. **Read $Z$** from the symbol or the periodic table (protons).
2. **Neutrons** $= A - Z$.
3. **Electrons** $= Z - \text{charge}$ (rearranged from charge $= Z - e$; subtracting a negative charge adds electrons).

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: $^{37}\mathrm{Cl}^{-}$ and $^{27}\mathrm{Al}^{3+}$

**$^{37}_{17}\mathrm{Cl}^{-}$**

1. $Z = 17$, so 17 protons. The nucleus never changes in chemistry, so this number is fixed.
2. Neutrons $= 37 - 17 = 20$.
3. Electrons $= 17 - (-1) = 18$. The ion is negative, so it has *one more* electron than protons.
4. Check: $17 - 18 = -1$. ✓

**$^{27}_{13}\mathrm{Al}^{3+}$**

1. Aluminium has $Z = 13$, so 13 protons.
2. Neutrons $= 27 - 13 = 14$.
3. Electrons $= 13 - 3 = 10$. The ion is $3+$, so it has *three fewer* electrons than protons.
4. Check: $13 - 10 = +3$. ✓

#### Faded example 1: your turn

> [!question]  
> Complete the counts for (i) $^{32}_{16}\mathrm{S}^{2-}$ and (ii) $^{56}_{26}\mathrm{Fe}^{3+}$: protons, neutrons, electrons. Check each with charge $= Z - e$.
>
> > [!check]- Answer & Why  
> > (i) Protons 16; neutrons $32 - 16 = 16$; electrons $16 - (-2) = 18$. Check: $16 - 18 = -2$ ✓.  
> > (ii) Protons 26; neutrons $56 - 26 = 30$; electrons $26 - 3 = 23$. Check: $26 - 23 = +3$ ✓.  
> > Why: the charge sign tells you the direction of the electron change, and $Z$ and $A$ are untouched by it. Only the electron count moves.

#### Concrete first: weighted average

Take a bag of 4 marbles: three weigh 10 g and one weighs 12 g. A plain average of the two *types* gives $(10 + 12)/2 = 11$ g, which is wrong because the types are not equally common. Counting each marble:

$$
\frac{3}{4}(10) + \frac{1}{4}(12) = 7.5 + 3.0 = 10.5\ \text{g}
$$

The answer sits closer to the more common marble, and no marble weighs 10.5 g. Natural elements work the same way: each isotope is a "marble type", and its **abundance** is the percent of atoms of that type (percent as part ÷ whole × 100, from ch00). Isotope masses are measured in **atomic mass units (u)**, a unit sized so that a proton or neutron is about 1 u.

**Abundance-weighted average atomic mass:**

$$
\bar m = f_1 m_1 + f_2 m_2 + \cdots, \qquad f = \frac{\text{percent}}{100}
$$

The fractions $f$ must add to 1, which is a built-in check.

An isotope's measured mass (such as 34.969 u) is close to its mass number $A$ but not exactly equal to it. $A$ is a count and measured masses are not, and the small difference comes from the energy that holds the nucleus together, which is beyond this unit.

#### Worked example 2: average mass of chlorine

Data: $^{35}\mathrm{Cl}$: 34.969 u, 75.76%. $^{37}\mathrm{Cl}$: 36.966 u, 24.24%.

1. **Fractions:** $0.7576$ and $0.2424$. Check: sum $= 1.0000$ ✓.
2. **Weighted terms:** $34.969 \times 0.7576 = 26.4925\ldots$ and $36.966 \times 0.2424 = 8.9606\ldots$. Keep the extra digits.
3. **Add:** $26.4925 + 8.9606 = 35.4531$.
4. **Round once:** the abundances have 4 significant figures, so the answer has 4: $\bar m = 35.45$ u. ✓ This matches the table.
5. **Sense check:** 35.45 lies between 34.969 and 36.966 and is closer to the more abundant isotope.

(svg_diagram) Weighted average of chlorine: the bars are isotopes (height = abundance) and the dashed line is the average, pulled toward the taller bar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 250" role="img" aria-label="Chlorine isotope bars at 34.969 and 36.966 u with the average at 35.45 u" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
 <line x1="50" y1="200" x2="330" y2="200" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="50" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="200" x2="50" y2="204" stroke="currentColor" /><text x="50" y="216" text-anchor="middle" fill="currentColor">34</text>  
 <line x1="120" y1="200" x2="120" y2="204" stroke="currentColor" /><text x="120" y="216" text-anchor="middle" fill="currentColor">35</text>  
 <line x1="190" y1="200" x2="190" y2="204" stroke="currentColor" /><text x="190" y="216" text-anchor="middle" fill="currentColor">36</text>  
 <line x1="260" y1="200" x2="260" y2="204" stroke="currentColor" /><text x="260" y="216" text-anchor="middle" fill="currentColor">37</text>  
 <line x1="330" y1="200" x2="330" y2="204" stroke="currentColor" /><text x="330" y="216" text-anchor="middle" fill="currentColor">38</text>  
 <text x="190" y="236" text-anchor="middle" fill="currentColor">isotope mass (u)</text>  
 <text x="14" y="115" text-anchor="middle" fill="currentColor" transform="rotate(-90 14 115)">abundance (%)</text>  
 <rect x="110" y="79" width="16" height="121" fill="currentColor" fill-opacity="0.55" />  
 <text x="118" y="72" text-anchor="middle" fill="currentColor">³⁵Cl 75.76%</text>  
 <rect x="250" y="161" width="16" height="39" fill="currentColor" fill-opacity="0.55" />  
 <text x="258" y="154" text-anchor="middle" fill="currentColor">³⁷Cl 24.24%</text>  
 <line x1="151.5" y1="200" x2="151.5" y2="100" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
 <text x="156" y="108" fill="currentColor">average 35.45 u</text>  
 <text x="156" y="121" fill="currentColor">(no atom has this mass)</text>  
</svg>

#### Faded example 2: boron

> [!question]  
> Boron: $^{10}\mathrm{B}$ is 10.013 u at 19.9%, and $^{11}\mathrm{B}$ is 11.009 u at 80.1%.  
> (1) Write the fractions and check they sum to 1.  
> (2) Compute each weighted term, keeping extra digits.  
> (3) Add, then round once, with the significant-figure rule stated.
>
> > [!check]- Answer & Why  
> > (1) $0.199$ and $0.801$; sum $= 1.000$ ✓.  
> > (2) $10.013 \times 0.199 = 1.9926$ and $11.009 \times 0.801 = 8.8182$.  
> > (3) Sum $= 10.8108$. The abundances have 3 significant figures, so they limit the result: $\bar m = 10.8$ u.  
> > Why: the masses are known to 5 figures but the abundances only to 3, so the average cannot be more precise than its least precise input. Rounding once at the end avoids piling up rounding errors.

#### Misconception repair

**Misconception 1: "Isotopes are different elements with different chemistry."**  
*Refutation:* An element is defined by $Z$. Chlorine-35 and chlorine-37 both have $Z = 17$, the same nuclear charge, and therefore the same electron arrangement and the same reactions. They differ in mass only.  
*Boundary:* The mass difference is tiny relative to the whole atom for heavy elements, but for hydrogen, deuterium ($^{2}\mathrm{H}$) has twice the mass of $^{1}\mathrm{H}$. That is enough to give small, measurable differences in rates and boiling point. "Almost identical" is the accurate statement, not "exactly identical."

**Misconception 2: "The table's atomic mass is the mass of one typical atom."**  
*Refutation:* It is a weighted average over the natural isotope mix, so it is rarely a whole number and often matches no real atom (chlorine's 35.45 u). Whole-number mass numbers belong to individual isotopes. Averages belong to elements.

**Scope boundary:** Chemical change never alters $Z$. Processes that do change $Z$ (nuclear processes) are outside this unit, and we do not use them here.

### Exit Check (Production & Transfer)

> [!question]  
> **Q1 (causal explanation).** In your own words, explain why $^{35}\mathrm{Cl}$ and $^{37}\mathrm{Cl}$ react the same way with sodium, using Coulomb's law and the role of neutrons. Then say why this does not conflict with Dalton's idea that compounds have fixed mass ratios.
>
> > [!check]- Answer & Why  
> > Both isotopes have 17 protons, so each electron feels the same attraction ($\propto$ nuclear charge × electron charge ÷ distance²). Neutrons carry zero charge and add nothing to the force, so both atoms have the same electron arrangement and the same chemistry. Fixed mass ratios survive because natural chlorine contains the same isotope mix almost everywhere, so a given compound's mass ratio is consistent. Dalton's "identical masses" was wrong, but the observation the law describes is still true.

> [!question]  
> **Q2 (novel counts).** A species has 20 protons, 20 neutrons, and 18 electrons. Give its charge, its symbol in the form $^{A}_{Z}\mathrm{X}^{\text{charge}}$ (use the periodic table), and state which of the three particle counts could change in a chemical reaction.
>
> > [!check]- Answer & Why  
> > Charge $= 20 - 18 = +2$. $Z = 20$ is calcium and $A = 20 + 20 = 40$, so the species is $^{40}_{20}\mathrm{Ca}^{2+}$. Only the electron count can change in chemistry. Protons and neutrons sit in the nucleus, which chemical change does not alter. Cancelling the charge by adding two electrons would give a neutral calcium atom of the same element.

> [!question]  
> **Q3 (transfer: find an abundance).** Copper has two isotopes: $^{63}\mathrm{Cu}$ (62.930 u) and $^{65}\mathrm{Cu}$ (64.928 u). The table's average atomic mass is 63.546 u. Let $x$ be the fraction of $^{63}\mathrm{Cu}$ and find its percent abundance. Predict first, from where 63.546 sits between the two masses, whether $^{63}\mathrm{Cu}$ should be more or less than half.
>
> > [!check]- Answer & Why  
> > **Prediction:** 63.546 is closer to 62.930 than to 64.928, so the lighter isotope is more abundant (over 50%).  
> > **Solve:** the fractions sum to 1, so $^{65}\mathrm{Cu}$ is $1 - x$.  
> > $62.930x + 64.928(1 - x) = 63.546$  
> > $64.928 - 1.998x = 63.546$ (combine the $x$ terms: $62.930 - 64.928 = -1.998$)  
> > $1.998x = 1.382$, so $x = 0.6917$.  
> > **Result:** $^{63}\mathrm{Cu}$ is about **69.17%** abundant (and $^{65}\mathrm{Cu}$ about 30.83%). This matches the prediction. Why this works: the weighted-average equation is one equation with one unknown once you use "fractions sum to 1" to eliminate the second abundance, the same isolating-one-unknown skill from ch00.

### Retention Anchors

**Core primitives**

- **Isotopes:** same $Z$, different neutron count, so different $A$ and different mass.
- **Neutrons** $= A - Z$. **Ion charge** $= Z - e$, so $e = Z - \text{charge}$.
- **Average atomic mass** $= \sum (\text{fraction} \times \text{isotope mass})$, with fractions summing to 1 and the answer rounded once to the least precise input.

**Causal edges**

- Chemistry is set by electrons, and electron arrangement is set by nuclear charge $+Z$ (Coulomb's law), so same $Z$ means same chemistry.
- Neutrons contribute mass but zero charge, so they change mass without changing chemistry.
- Chemical change moves electrons only, so ion formation changes charge but never changes the element.
- An element's table mass is an average over a mixture, so it is pulled toward the more abundant isotope and need not match any real atom.

**Boundary conditions**

- "Same chemistry" means *almost* the same. Light atoms such as hydrogen show small but measurable isotope effects.
- Nuclear processes, which change $Z$, are out of scope.
- Natural abundances differ slightly between sources, so tabulated averages are standard typical values.
- Next, you will use these averages to count atoms by weighing a sample.
