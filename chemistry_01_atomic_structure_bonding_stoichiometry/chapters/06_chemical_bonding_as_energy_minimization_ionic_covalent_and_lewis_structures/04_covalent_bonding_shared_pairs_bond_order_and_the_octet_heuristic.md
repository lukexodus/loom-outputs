## Covalent Bonding: Shared Pairs, Bond Order, and the Octet Heuristic

### Advance Organizer

**Where this fits.** Earlier in this chapter you saw that a bond is a *potential-energy minimum*: a separation at which attraction and repulsion balance and the system sits lower in energy than the separated atoms (ch06.it01). You also saw that **electronegativity** (how strongly an atom pulls on electrons it shares) rises toward the upper right of the periodic table (ch05.it05). Ionic bonding was the first answer to "how do atoms lower their energy?": a metal hands electrons to a nonmetal and the ions attract.

**The problem this unit solves.** Many familiar substances, such as O₂ and N₂ in air, H₂O, and the carbon chains in fuels and plastics, are made only of nonmetals. Two nonmetal atoms both hold their electrons tightly, so neither will hand electrons over. This unit explains what happens instead, how to predict *how many* bonds an atom forms, and why some bonds are shorter and stronger than others.

**Four ideas, in order.**

1. A shared pair of electrons lowers energy because it attracts both nuclei.
2. Single, double, and triple bonds differ in how many pairs are shared (the **bond order**), which sets length and strength.
3. The octet and duet rules are shortcuts, not laws.
4. How to turn bond energies per mole into energies for a *mass* of substance, by hand.

---

> [!question] Entry Prediction  
> Two fluorine atoms meet. Fluorine's first ionization energy (energy to remove one electron from an atom) is about **1681 kJ/mol**. Adding an electron to a fluorine atom *releases* about **328 kJ/mol** (its electron affinity).
>
> (a) Would it lower energy for one F atom to give an electron to the other, making F⁺ and F⁻? Estimate the net energy cost per mole.  
> (b) F₂ nevertheless exists as a stable molecule, with 159 kJ/mol needed to pull it apart. Predict, in one sentence, what lowers the energy *if* electrons are not transferred.
>
> Commit to answers before opening the key.

> [!check]- Answer & Why  
> (a) No. The transfer costs about $1681 - 328 = +1353$ kJ/mol. Only one ion pair forms, not an extended lattice, so there is nowhere near enough attraction to repay that cost. Neither atom will give up an electron for nothing.  
> (b) The two atoms **share** electrons. Each nucleus attracts electrons that also belong, in part, to the other atom. Sharing costs no ionization energy and still puts negative charge between two positive nuclei, which lowers the energy.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (two hydrogen atoms)

Each hydrogen atom is one proton with one electron. Bring two of them together slowly and follow the electrostatic forces (Coulomb's law: like charges repel, unlike attract, force $\propto q_1 q_2 / r^2$):

| Separation | What happens | Net effect |
| --- | --- | --- |
| Far apart | Each atom is neutral overall; forces are negligible | Energy ≈ 0 (reference) |
| Closer | Each electron begins to feel the *other* proton's pull; the electron clouds overlap | Energy falls |
| At 74 pm | Gains from attraction are balanced by proton–proton and electron–electron repulsion | **Energy minimum**, 436 kJ/mol below separated atoms |
| Closer than 74 pm | The two positive nuclei repel steeply | Energy rises sharply |

At the minimum, the two electrons are most likely to be found in the region **between** the nuclei. There, each electron is attracted to *both* protons at once, a bigger lowering of energy than either electron achieves near only one proton.

**Why a pair?** An orbital (a region where an electron is likely to be found) holds at most two electrons, and Pauli exclusion says they must have opposite spins. The overlap region between two nuclei therefore holds a **pair**. A **shared pair** is this two-electron region attracted to both nuclei, and the link it forms is a **covalent bond**.

#### Stage 2: Representational

```mermaid
flowchart TD
  A["Two nonmetal atoms: both hold electrons tightly"] --> B{"Transfer an electron?"}
  B -->|"Ionization cost is large, little attraction to repay it"| C["No ions form"]
  A --> D["Each nucleus attracts electrons of the other atom"]
  D --> E["Electron density builds up between the nuclei"]
  E --> F["Attraction balances nuclear repulsion at one separation: the bond length"]
  F --> G["Energy is lower than for separate atoms: the bond energy"]
  G --> H["More shared pairs mean more density between nuclei, so shorter and stronger"]
```

Lewis dot symbols show the sharing. A dot is a valence electron, and a shared pair is written between the symbols:

- H· + ·H → **H:H** (written H–H, one shared pair)

#### Stage 3: Abstract rule

> **Covalent bond:** two atoms lower their energy by sharing electron pairs located between their nuclei. **Bond order** = number of shared pairs between the two atoms (1 = single, 2 = double, 3 = triple).

---

### First-Principles Mechanism & Misconceptions

#### Why more shared pairs means shorter and stronger

Take carbon atoms joined by one, two, or three shared pairs. Each added pair puts more negative charge between the two positive nuclei. That has two effects:

- **More attraction** pulling the nuclei together, so more energy is needed to separate them (a deeper well).
- **Better screening** of the nucleus–nucleus repulsion, so the nuclei can sit closer before repulsion balances attraction (a minimum shifted inward).

Measured average values for carbon–carbon bonds:

| Bond | Bond order | Length (pm) | Bond energy (kJ/mol) |
| --- | --- | --- | --- |
| C–C | 1 | 154 | 347 |
| C=C | 2 | 134 | 614 |
| C≡C | 3 | 120 | 839 |

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 420" role="img" aria-labelledby="wells-title" width="100%" style="max-width:600px">  
 <title id="wells-title">Schematic potential energy versus nuclear separation for C–C, C=C, and C≡C: higher bond order gives a deeper well at a shorter separation (svg_diagram)</title>  
 <line x1="60" y1="20" x2="60" y2="380" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="380" x2="520" y2="380" stroke="currentColor" stroke-width="1.5" />  
 <line x1="60" y1="100" x2="520" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" opacity="0.5" />  
 <text x="66" y="94" font-size="11" fill="currentColor">0 = separated atoms</text>  
 <text x="14" y="200" font-size="12" fill="currentColor" transform="rotate(-90 14 200)">Potential energy</text>  
 <text x="200" y="412" font-size="12" fill="currentColor">Separation between nuclei (pm)</text>  
 <path d="M130,40 Q140,352 150,352 Q185,352 260,100 L510,100" fill="none" stroke="`#2f855a`" stroke-width="2.5" />  
 <path d="M193,40 Q203,284 213,284 Q248,284 323,100 L510,100" fill="none" stroke="`#c05621`" stroke-width="2.5" />  
 <path d="M283,40 Q293,204 303,204 Q338,204 413,100 L510,100" fill="none" stroke="`#2b6cb0`" stroke-width="2.5" />  
 <line x1="150" y1="380" x2="150" y2="374" stroke="currentColor" /><text x="130" y="396" font-size="11" fill="currentColor">120</text>  
 <line x1="213" y1="380" x2="213" y2="374" stroke="currentColor" /><text x="194" y="396" font-size="11" fill="currentColor">134</text>  
 <line x1="303" y1="380" x2="303" y2="374" stroke="currentColor" /><text x="284" y="396" font-size="11" fill="currentColor">154</text>  
 <line x1="345" y1="262" x2="375" y2="262" stroke="`#2b6cb0`" stroke-width="3" /><text x="382" y="266" font-size="12" fill="currentColor">C–C: 154 pm, 347 kJ/mol</text>  
 <line x1="345" y1="287" x2="375" y2="287" stroke="`#c05621`" stroke-width="3" /><text x="382" y="291" font-size="12" fill="currentColor">C=C: 134 pm, 614 kJ/mol</text>  
 <line x1="345" y1="312" x2="375" y2="312" stroke="`#2f855a`" stroke-width="3" /><text x="382" y="316" font-size="12" fill="currentColor">C≡C: 120 pm, 839 kJ/mol</text>  
</svg>

The curves are schematic but the minimum positions and depths are the measured values. Notice that the triple bond is not three times the single bond (839 vs 3 × 347 = 1041): each added pair helps, but by a little less.

#### Misconception 1: "Covalent bonds always share electrons equally"

**Predict.** In H–F, hydrogen has electronegativity about 2.20 and fluorine about 3.98 (the scale from ch05.it05). Do you expect the shared pair to sit exactly midway?

**Refute.** In H₂ and F₂ the two atoms are identical, so their pull on the pair is identical and the sharing is equal. In H–F the pair is still shared, because there is still density between the nuclei, but fluorine's nucleus pulls on it far more strongly (higher effective nuclear charge acting at a short distance). The pair spends more of its time near fluorine.

**Repair.** *Shared* does not mean *shared equally*. Equal sharing happens when the two atoms have the same electronegativity. Otherwise the pair is pulled toward the more electronegative atom. A later unit puts numbers on this.

#### Misconception 2: "The octet rule is a law every atom obeys"

**Predict.** Boron has 3 valence electrons and forms three bonds in BF₃. Each shared pair counts toward boron's shell, so boron ends up with only 6 electrons around it. Do you expect nature to force a stop at 8?

**Refute.** Nothing forces it. The only "law" is that the arrangement with the lowest energy is the one that occurs. BF₃ exists, is stable, and has 6 electrons counted around boron. Other counterexamples are NO (it has an odd total number of electrons, so they cannot all be paired) and SF₆ (12 electrons counted around sulfur).

**Repair.** The octet and duet rules are **heuristics**: quick rules of thumb that are usually right but have no guarantee. The next section explains why they often work and where they stop working.

---

### Octet and Duet: Why the Heuristic Works

Valence electrons fill the outermost shell. For period-2 atoms the outer shell has one 2s orbital and three 2p orbitals, four orbitals holding two electrons each, so the shell is "full" at **8**. Hydrogen and helium have only the 1s orbital, so their shell is full at **2**. When atoms share a pair, each atom *counts* that pair toward its own shell.

#### Worked Example: counting for F₂

1. Fluorine has 7 valence electrons (group 17).
2. Two F atoms share **one** pair, so each F counts that pair as 2 electrons.
3. The other 6 valence electrons on each F stay with that atom and also count.
4. Each F counts $6 + 2 = 8$, a full shell.

The same logic gives a quick prediction for how many bonds an atom forms:

$$
\text{bonds} \approx (\text{shell capacity}) - (\text{valence electrons})
$$

with capacity 8 (octet) for C, N, O, F and 2 (duet) for H.

| Atom | Valence e⁻ | Capacity | Predicted bonds | Seen in |
| --- | --- | --- | --- | --- |
| H | 1 | 2 | 1 | H₂, HF |
| F | 7 | 8 | 1 | F₂, HF |
| O | 6 | 8 | 2 | O₂ (double), H₂O |
| N | 5 | 8 | 3 | N₂ (triple), NH₃ |
| C | 4 | 8 | 4 | CH₄, C₂H₄, C₂H₂ |

**Boundary conditions.** The heuristic is most reliable for the period-2 atoms C, N, O, and F. They are small, and their outer shell has only four orbitals, so 8 acts as a ceiling. It fails for BF₃ (too few electrons), NO (odd number of electrons), and SF₆ (more than 8). The reasons for those exceptions come in later units. For now, use the rule as a first guess and keep it humble.

---

### Worked Example: From Bond Energy to a Mass of Substance

Bond energy is given **per mole of bonds**. To find the energy for a real sample you must convert mass to moles with a unit factor, since a balance measures grams and not bonds.

**Problem.** How much energy is needed to break all the N≡N bonds in **14.0 g of N₂**? (Bond energy of N≡N ≈ 945 kJ/mol.)

**Step 1: Molar mass.** $M(\text{N}_2) = 2 \times 14.007 = 28.014$ g/mol. *Why:* molar mass converts between a mass on a scale and a count of molecules.

**Step 2: Moles of N₂.**

$$
14.0\ \text{g} \times \frac{1\ \text{mol}}{28.014\ \text{g}} = 0.49975\ \text{mol}
$$

*Why:* the grams cancel, leaving moles. *Sanity check:* 14.0 is half of 28, so about half a mole is right.

**Step 3: Moles of bonds.** Each N₂ molecule has exactly **one** N≡N link, so mol of bonds = 0.49975 mol. (Triple means three shared *pairs*, but still one bond between the two atoms, and bond energy is per bond.)

**Step 4: Energy.**

$$
0.49975\ \text{mol} \times 945\ \frac{\text{kJ}}{\text{mol}} = 472.3\ \text{kJ} \approx 472\ \text{kJ}
$$

Three significant figures follow from 14.0 g. We carried extra digits and rounded once.

**Per bond (optional).** Dividing by Avogadro's constant gives the energy of a single bond:

$$
\frac{945\,000\ \text{J/mol}}{6.022\times10^{23}\ \text{mol}^{-1}} = 1.57\times10^{-18}\ \text{J}
$$

#### Faded Example

**Problem.** How much energy is needed to break all the O=O bonds in **16.0 g of O₂**? (O=O ≈ 498 kJ/mol; each O₂ has one O=O link.)

Step 1 is done for you: $M(\text{O}_2) = 2 \times 15.999 = 31.998$ g/mol.

> [!question] Step 2  
> Convert 16.0 g of O₂ to moles. Then do a magnitude sanity check.

> [!check]- Answer & Why  
> $16.0\ \text{g} \times \frac{1\ \text{mol}}{31.998\ \text{g}} = 0.50003\ \text{mol}$. The grams cancel. Check: 16.0 is half of about 32, so about 0.5 mol is right.

> [!question] Step 3 and 4  
> How many moles of O=O bonds are there, and how much energy is needed?

> [!check]- Answer & Why  
> Each O₂ molecule has one O=O link, so mol of bonds = 0.50003 mol. Energy = $0.50003 \times 498 = 249.0$ kJ, so **249 kJ** (3 significant figures). The units mol × kJ/mol leave kJ.

---

### Worked Example: A Balanced Equation as a Mass Bridge

Nitrogen's three bonds (from the table above) are why ammonia is NH₃: N makes three single bonds, one to each H. Ammonia forms by

$$
\text{N}_2 + 3\,\text{H}_2 \rightarrow 2\,\text{NH}_3
$$

**Check the balance.** N: 2 = 2 (1 × 2 on the left, 2 × 1 on the right). H: 3 × 2 = 6 and 2 × 3 = 6. Balanced.

**Problem.** How many grams of H₂ react with 14.0 g of N₂, and how many grams of NH₃ form?

The coefficients are **mole ratios, not mass ratios**, so we use the four-step bridge: mass A → mol A → mol B → mass B.

1. **mass N₂ → mol N₂:** $14.0\ \text{g}/28.014\ \text{g/mol} = 0.49975$ mol.
2. **mol N₂ → mol H₂:** $0.49975\ \text{mol N}_2 \times \frac{3\ \text{mol H}_2}{1\ \text{mol N}_2} = 1.49925$ mol H₂.
3. **mol H₂ → mass H₂:** $1.49925 \times 2.016\ \text{g/mol} = 3.0225$ g → **3.02 g**.
4. **mol N₂ → mol NH₃ → mass NH₃:** $0.49975 \times \frac{2}{1} = 0.9995$ mol; $M(\text{NH}_3) = 14.007 + 3(1.008) = 17.031$ g/mol; $0.9995 \times 17.031 = 17.02$ g → **17.0 g**.

**Mass-conservation check:** reactants $14.0 + 3.02 = 17.02$ g, product 17.0 g. They agree, as conservation of mass requires.

---

### Contrasting Cases

| Case | Atoms | Energetics | Result | Bond order / bonds |
| --- | --- | --- | --- | --- |
| **F₂** | F + F | Ionization too costly; sharing lowers energy | Covalent, equal sharing | 1 pair; each F counts 8 |
| **O₂** | O + O | O needs 2 bonds, so shares two pairs | Covalent, shorter and stronger than a single bond | 2 pairs (498 kJ/mol) |
| **N₂** | N + N | N needs 3 bonds, so shares three pairs | Very short, very strong (945 kJ/mol); N₂ is hard to break, which is why air is mostly unreactive N₂ | 3 pairs |
| **H–F** | H + F | Sharing still lowers energy | Covalent, but pair pulled toward F | 1 pair; unequal sharing |
| **Non-example: NaCl** | Na (metal) + Cl (nonmetal) | Na's ionization cost is repaid by Cl's electron gain *and* the lattice attraction | Ionic: transfer and an extended lattice, not molecules | No shared pair |
| **Non-example: BF₃** (heuristic fails) | B + 3 F | Stable anyway | Boron counts 6, not 8 | Octet rule is not a law |

**What varies, what stays fixed.** Across F₂, O₂, N₂ the *number of shared pairs* changes (1, 2, 3), and with it the length and strength. Across the covalent cases, the common feature is that no ions form, because sharing costs nothing in ionization energy. NaCl differs because a metal's low ionization energy makes transfer affordable.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why two chlorine atoms (both nonmetals) bond by sharing electrons and not by transferring one. Include what the shared pair does to the energy.

> [!check]- Answer & Why  
> Each Cl has a high ionization energy and no strongly electropositive partner, so transferring an electron would cost a lot of energy without enough attraction between a single ion pair to repay it. Sharing a pair puts negative charge between the nuclei, where it is attracted to both, and this lowers the energy below that of separated atoms. The energy minimum is the bond length and its depth is the bond energy.

> [!question] 2. Discrimination: bond order  
> Predict the order of **length** (shortest to longest) and **strength** (weakest to strongest) for N–N, N=N, and N≡N. Then choose which of the following matches the measured data: (i) N–N 145 pm, N=N 125 pm, N≡N 110 pm; (ii) N–N 110 pm, N=N 125 pm, N≡N 145 pm.

> [!check]- Answer & Why  
> Option (i). More shared pairs put more negative charge between the nuclei, increasing attraction and screening repulsion, so the bond is shorter and needs more energy to break: N≡N is shortest and strongest, N–N longest and weakest.

> [!question] 3. Discrimination: octet as heuristic  
> A student writes: "Since carbon needs 4 bonds by the octet rule, any carbon compound must have four bonds on every carbon, or it cannot exist." Give one reason this overstates the rule, using a case from this unit.

> [!check]- Answer & Why  
> The octet rule is a heuristic, not a law. It works well for C, N, O, F, but BF₃ exists with only 6 electrons counted around boron, NO has an odd number of electrons, and SF₆ has more than 8 around sulfur. Which arrangement occurs is decided by energy minimization, not by the rule.

> [!question] 4. Novel transfer: mole-to-mass derivation by hand  
> Water forms by $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$. (a) Check that it is balanced. (b) For **4.00 g of H₂**, find the grams of O₂ needed and the grams of H₂O formed. (c) Verify conservation of mass. Use $M(\text{H}_2) = 2.016$, $M(\text{O}_2) = 31.998$, $M(\text{H}_2\text{O}) = 18.015$ g/mol.

> [!check]- Answer & Why  
> (a) H: 2 × 2 = 4 and 2 × 2 = 4; O: 2 = 2. Balanced.  
> (b) mol H₂ = $4.00/2.016 = 1.984$. mol O₂ = $1.984 \times \frac{1}{2} = 0.9921$; mass O₂ = $0.9921 \times 31.998 = 31.7$ g. mol H₂O = $1.984 \times \frac{2}{2} = 1.984$; mass = $1.984 \times 18.015 = 35.7$ g.  
> (c) $4.00 + 31.7 = 35.7$ g reactants = 35.7 g product. Coefficients give mole ratios, so we convert through moles and not directly between grams.

> [!question] 5. Novel transfer: bond energy for a sample  
> The H–H bond energy is 436 kJ/mol. How much energy is needed to break every H–H bond in 5.00 g of H₂?

> [!check]- Answer & Why  
> mol H₂ = $5.00\ \text{g} / 2.016\ \text{g/mol} = 2.480$ mol. Each H₂ has one H–H bond, so mol of bonds = 2.480. Energy = $2.480 \times 436 = 1081$ kJ ≈ **1.08 × 10³ kJ**. Units: mol × kJ/mol = kJ.

> [!question] 6. Spiral link (ch05.it05 and ch06.it01)  
> (a) In H–Cl (electronegativities about 2.20 and 3.16), which atom does the shared pair sit nearer, and why? (b) Sketch in words what the energy-versus-separation curve for H₂ looks like and where the minimum is.

> [!check]- Answer & Why  
> (a) Chlorine. Its higher electronegativity means a stronger pull on the shared pair (greater effective nuclear charge acting on the pair), so sharing is unequal.  
> (b) At large separation the energy is about 0. As the atoms approach, energy falls as attraction wins, reaches a minimum at about 74 pm (436 kJ/mol below separated atoms), then rises steeply at closer distances as nuclear repulsion dominates.

---

### Retention Anchors

- **Why share:** two nonmetals cannot pay the ionization cost, and sharing lowers energy at no such cost.
- **Mechanism:** a shared pair puts negative charge between two nuclei, so each nucleus is attracted to it. The energy minimum is the bond length and its depth is the bond energy.
- **Bond order:** number of shared pairs (1, 2, 3). More pairs means shorter and stronger, but less than proportional (C–C 154 pm/347, C=C 134/614, C≡C 120/839).
- **Bonds from the shell:** bonds ≈ capacity − valence electrons (8 for C, N, O, F; 2 for H).
- **Octet/duet:** a heuristic from filled valence shells. It is most reliable for C, N, O, F and fails for BF₃, NO, SF₆.
- **Refuted:** "covalent means equal sharing" (the pair is pulled toward the more electronegative atom) and "the octet rule is a law" (energy minimization is the law).
- **Mole-to-mass:** coefficients are mole ratios. Use mass → mol → mol → mass, and check conservation of mass.
- **Next:** ch06.it05 turns these ideas into a deterministic procedure for drawing Lewis structures.
