## Capstone: From an Unseen Formula or Reaction to Structure and Yield

### Advance Organizer

**Where you are:** This is the last unit of the course. Everything so far has been one of two toolkits:

- **Structure toolkit:** valence electrons → Lewis structure → shape → polarity → intermolecular forces.
- **Quantity toolkit:** atom tally → molar mass → mole ratios → limiting reagent → yield.

**The problem this unit solves:** Real questions use both toolkits at once. For example: *"I mix 10.0 g of ammonia with 20.0 g of fluorine. What forms, what are those substances like, and how much should I get?"* Here you answer that kind of question from the formulas alone, unaided.

**Two refreshers you need first (one sentence each):**

- *Forces (ch08.it03):* Dispersion acts between all molecules, dipole–dipole adds to it for polar molecules, and hydrogen bonding (an H on N, O, or F attracted to a lone pair on a nearby N, O, or F) is stronger still. Ion–dipole attraction is what dissolves ionic solids in polar solvents.
- *Yield (ch03.it05):* Percent yield is actual ÷ theoretical × 100, and it falls below 100% because of incomplete reaction, side reactions, and losses.

**Earlier units this one reuses:** the closed-system mass ledger (ch01.it01), formula → composition (ch02.it04), the Lewis procedure (ch06.it05), polarity by symmetry (ch07.it05), and mole ratios (ch03.it03).

**Three new ideas (all about how the pieces connect):**

1. One end-to-end workflow from formula to yield.
2. A self-audit built on conservation of atoms, charge, and mass.
3. Flagging species and reactions that fall outside the model, instead of forcing an answer.

**Defaults used here:** Atomic masses (g/mol) are H 1.008, C 12.01, N 14.01, F 19.00, Cl 35.45, Xe 131.3. Carry extra digits and round once, at the end.

---

> [!question] Entry Prediction  
> Ammonia (NH₃, molar mass 17.03 g/mol) and nitrogen trifluoride (NF₃, molar mass 71.01 g/mol) have the same basic shape: a pyramid with a lone pair on the nitrogen. Predict which has the higher boiling point, and name the one intermolecular force that decides it.

> [!check]- Answer & Why  
> **NH₃ boils higher** (about −33 °C, versus about −129 °C for NF₃), even though NF₃ is more than four times heavier. NH₃ has N–H bonds and a lone pair on N, so its molecules hydrogen-bond to each other. NF₃ has no H atom, so it cannot hydrogen-bond. Its dipole is also small (the reason is in Part A below), so it has only weak dipole–dipole attraction plus dispersion. Mass raises dispersion but does not automatically win. Getting this right requires the structure toolkit (shape, polarity, forces). Mass requires the quantity toolkit. The two toolkits meet in one formula.

---

### Concrete-to-Abstract Model

**The grounded case.** Ammonia and fluorine react to make nitrogen trifluoride (a gas) and ammonium fluoride (a solid):

$$
\text{NH}_3(g) + \text{F}_2(g) \rightarrow \text{NF}_3(g) + \text{NH}_4\text{F}(s)\quad\text{(coefficients to be found)}
$$

Treat it as unseen: you are given only the formulas and the reagent masses.

**The structure of the workflow.** In the diagram, the formula is the single source for both branches. Dashed lines show where the audit checks your work.

```mermaid
flowchart TD
  F["Formula and atom tally"] --> V["Valence electrons → Lewis structure"]
  F --> MM["Molar mass"]
  F --> BAL["Balanced equation: atoms and charge conserved"]
  V --> G["Electron domains → molecular geometry"]
  G --> P["Bond dipoles plus symmetry → polarity"]
  P --> IMF["Force ranking → state, boiling point, solubility"]
  MM --> STO["Moles → limiting reagent → theoretical yield"]
  BAL --> STO
  STO --> PY["Percent yield"]
  AUD["Audit: atoms, charge, mass"] -.-> V
  AUD -.-> BAL
  AUD -.-> STO
```

**The invariant (true for every problem in this unit):**

1. Everything is read from the formula. The same atom tally gives you the molar mass (quantity branch) and the valence-electron count (structure branch).
2. Nothing is finished until it passes three audits:
   - atoms in = atoms out;
   - net charge in = net charge out;
   - mass consumed = mass produced, with no reactant consumed in more than the amount supplied.

**Boundary conditions.** The toolkit has limits. A good chemist says so instead of forcing a number.

| Situation | Inside the toolkit? | What to do |
| --- | --- | --- |
| Main-group molecules and ions (NH₃, XeF₄, NH₄⁺) | Yes | Full workflow |
| Simple ionic compounds (NH₄F, CaCl₂) | Yes | Charge neutrality, formula unit, lattice and ion–dipole ideas |
| Transition-metal complexes, e.g. [Fe(CN)₆]³⁻ | **Flag** | Atom and charge tally still work; the shape rules do not |
| Redox equations that need electron bookkeeping | **Flag** | Run the atom and charge audit to detect imbalance; do not force a fix |
| Aqueous equilibria (pH, how much dissolves) | **Flag** | The toolkit assumes reactions go to completion |
| Network solids (SiO₂), three-center bonds (B₂H₆) | **Flag** | Atom tally and molar mass still work |
| Whether the reaction actually occurs, how fast, what catalyst | **Flag** | Rates and conditions are outside the model; you take the reaction as written |

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example, Part A: Structure of Every Species

**Step A1: valence electrons.** Count the outer-shell electrons of each atom, because those are the ones that bond. N has 5 (2s²2p³), H has 1, and F has 7 (2s²2p⁵).

**Step A2: Lewis structure, domains, shape.** Follow the procedure from ch06: total electrons, skeleton, lone pairs, formal charge. Then count electron domains (each bonding region or lone pair is one domain). Domains spread out to maximize separation, and lone pairs take more room than bonding pairs.

| Species | Valence e⁻ | Bonds and lone pairs | Domains (AXE) | Shape | Polarity | Strongest force |
| --- | --- | --- | --- | --- | --- | --- |
| NH₃ | 5 + 3 = 8 | N–3H; 1 lone pair on N | 4 (AX₃E) | Trigonal pyramidal (about 107°) | Polar | Hydrogen bonding |
| F₂ | 7 + 7 = 14 | F–F; 3 lone pairs on each F | Diatomic | Linear | Nonpolar | Dispersion |
| NF₃ | 5 + 21 = 26 | N–3F; 1 lone pair on N, 3 on each F | 4 (AX₃E) | Trigonal pyramidal (about 102°) | Weakly polar | Dispersion plus weak dipole–dipole |
| NH₄⁺ (in NH₄F) | 5 + 4 − 1 = 8 | N–4H; no lone pair | 4 (AX₄) | Tetrahedral | Ion | Ionic bonding to F⁻ |
| F⁻ (in NH₄F) | 7 + 1 = 8 | 4 lone pairs | Single ion | None | Ion | Ionic bonding to NH₄⁺ |

**Step A3: why the polarities come out this way.** Electronegativity is the pull on shared electrons, and it scales as Zeff / r². N and F are both in shell n = 2, so their outer electrons sit at similar distances. F has two more protons, and the two 1s core electrons shield both atoms about equally. A crude estimate (Zeff ≈ Z − core electrons) gives roughly 5 for N and 7 for F. This estimate ignores the weaker shielding among same-shell electrons, but it captures the direction: F pulls harder, and its smaller radius makes the pull harder still. The usual relative scale puts F at 3.98, N at 3.04, and H at 2.20. So the N–H bond dipoles point *toward* N, and the N–F bond dipoles point *away from* N, toward F.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 860 300" width="100%" role="img" aria-label="(svg_diagram) Dipole directions in NH3 and NF3">  
<title>(svg_diagram) Dipole directions in NH3 versus NF3</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5" font-family="sans-serif">  
<text x="170" y="24" text-anchor="middle" fill="currentColor" stroke="none" font-size="16">NH₃</text>  
<ellipse cx="170" cy="66" rx="22" ry="14" />  
<line x1="161" y1="121" x2="107" y2="190" />  
<line x1="179" y1="121" x2="233" y2="190" />  
<circle cx="170" cy="110" r="14" />  
<text x="170" y="115" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">N</text>  
<circle cx="100" cy="200" r="11" />  
<text x="100" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">H</text>  
<circle cx="240" cy="200" r="11" />  
<text x="240" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">H</text>  
<line x1="118" y1="176" x2="146" y2="141" stroke-width="3" marker-end="url(#ah)" />  
<line x1="222" y1="176" x2="194" y2="141" stroke-width="3" marker-end="url(#ah)" />  
<line x1="330" y1="190" x2="330" y2="90" stroke-width="3" marker-end="url(#ah)" />  
<text x="330" y="212" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">all contributions point up:</text>  
<text x="330" y="228" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">they add, large net dipole</text>  
<text x="600" y="24" text-anchor="middle" fill="currentColor" stroke="none" font-size="16">NF₃</text>  
<ellipse cx="600" cy="66" rx="22" ry="14" />  
<line x1="591" y1="121" x2="537" y2="190" />  
<line x1="609" y1="121" x2="663" y2="190" />  
<circle cx="600" cy="110" r="14" />  
<text x="600" y="115" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">N</text>  
<circle cx="530" cy="200" r="11" />  
<text x="530" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">F</text>  
<circle cx="670" cy="200" r="11" />  
<text x="670" y="205" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">F</text>  
<line x1="582" y1="134" x2="554" y2="169" stroke-width="3" marker-end="url(#ah)" />  
<line x1="618" y1="134" x2="646" y2="169" stroke-width="3" marker-end="url(#ah)" />  
<line x1="740" y1="100" x2="740" y2="170" stroke-width="3" marker-end="url(#ah)" />  
<text x="740" y="192" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">bond dipoles</text>  
<line x1="815" y1="170" x2="815" y2="100" stroke-width="3" marker-end="url(#ah)" />  
<text x="815" y="192" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">lone pair</text>  
<text x="780" y="228" text-anchor="middle" fill="currentColor" stroke="none" font-size="12">opposed: largely cancel, small net</text>  
</g>  
<text x="430" y="275" text-anchor="middle" fill="currentColor" font-family="sans-serif" font-size="12">Arrows point toward the δ⁻ end. Third bond in each molecule omitted for clarity.</text>  
</svg>

In NH₃ the bond dipoles and the lone pair point the same way, so they add. In NF₃ they oppose, so they largely cancel. Measured dipole moments (in debye, D, a unit of molecular dipole size) are about 1.47 D for NH₃ and about 0.23 D for NF₃. That explains the entry prediction.

**Step A4: the ionic product.** F⁻ has 9 protons and 10 electrons (2s²2p⁶, the same configuration as the nearest noble gas, neon), so its charge is −1. In NH₄⁺, the formal charge on N is 5 − 0 − 4 = +1. Charge neutrality at 1:1 gives the formula unit NH₄F. Inside the ion the bonds are covalent. Between ions, the bonding is ionic, in an extended lattice. Solid NH₄F is not made of separate NH₄F molecules. If you dissolved it in water, ion–dipole attraction would pull the ions apart.

> [!question] Checkpoint A  
> N, O, and F are the three atoms that enable hydrogen bonding, and NF₃ contains both N and F. Why doesn't NF₃ hydrogen-bond?

> [!check]- Answer & Why  
> Hydrogen bonding requires an **H atom bonded to N, O, or F** (the donor) and a lone pair on a nearby N, O, or F (the acceptor). NF₃ has acceptors (lone pairs on N and F) but no H, so it has no donor. NH₃ has both, which is why it hydrogen-bonds. Counting donors and acceptors, rather than checking whether N, O, or F appears in the formula, is what keeps this prediction correct.

---

#### Worked Example, Part B: Balance, Limiting Reagent, Yield

**Problem:** 10.0 g NH₃ is mixed with 20.0 g F₂. The collected NF₃ weighs 8.1 g. Find the limiting reagent, the theoretical yield of NF₃, the leftover excess, and the percent yield.

**Step B1: balance by unknown coefficients.** Write $a\,\text{NH}_3 + b\,\text{F}_2 \rightarrow c\,\text{NF}_3 + d\,\text{NH}_4\text{F}$. Each element gives one equation (atoms left = atoms right):

$$
\text{N: } a = c + d \qquad \text{H: } 3a = 4d \qquad \text{F: } 2b = 3c + d
$$

Anchor $c = 1$. Then $a = 1 + d$, so $3(1 + d) = 4d$, which gives $d = 3$ and $a = 4$. Then $2b = 3 + 3 = 6$, so $b = 3$. All are whole numbers, so no clearing of fractions is needed:

$$
4\,\text{NH}_3 + 3\,\text{F}_2 \rightarrow \text{NF}_3 + 3\,\text{NH}_4\text{F}
$$

**Verify by recounting:**

| Element | Left | Right |
| --- | --- | --- |
| N | 4 | 1 + 3 = 4 |
| H | 4 × 3 = 12 | 3 × 4 = 12 |
| F | 3 × 2 = 6 | 3 + 3 = 6 |
| Net charge | 0 | 0 (each NH₄F is +1 and −1) |

**Step B2: molar masses from the atom tally.**

- NH₃: 14.01 + 3(1.008) = 17.03 g/mol
- F₂: 2(19.00) = 38.00 g/mol (the entity is a *molecule* of two atoms, not one atom)
- NF₃: 14.01 + 3(19.00) = 71.01 g/mol
- NH₄F: 14.01 + 4(1.008) + 19.00 = 37.04 g/mol

**Step B3: grams to moles.**

$$
n_{\text{NH}_3} = 10.0\ \text{g}\times\frac{1\ \text{mol}}{17.03\ \text{g}} = 0.5872\ \text{mol}\qquad n_{\text{F}_2} = 20.0\ \text{g}\times\frac{1\ \text{mol}}{38.00\ \text{g}} = 0.5263\ \text{mol}
$$

Magnitude check: 10 is a little over half of 17, and 20 is a little over half of 38. ✓

**Step B4: limiting reagent.** Coefficients are *mole* ratios. One "batch" of the reaction uses 4 NH₃ and 3 F₂, so divide each amount by its coefficient:

- NH₃: 0.5872 ÷ 4 = 0.1468 batches
- F₂: 0.5263 ÷ 3 = 0.1754 batches

NH₃ supports fewer batches, so **NH₃ is limiting**. Why: after 0.1468 batches the NH₃ is gone, and the reaction stops.

**Step B5: theoretical yield (the four-step bridge: mass A → mol A → mol B → mass B).**

$$
10.0\ \text{g NH}_3\times\frac{1\ \text{mol NH}_3}{17.03\ \text{g NH}_3}\times\frac{1\ \text{mol NF}_3}{4\ \text{mol NH}_3}\times\frac{71.01\ \text{g NF}_3}{1\ \text{mol NF}_3} = 10.4\ \text{g NF}_3
$$

Cross-check from the other reagent: $0.5263 \times \tfrac{1}{3} \times 71.01 = 12.5\ \text{g}$. The limiting reagent gives the *smaller* theoretical yield, so 10.4 g stands.

**Step B6: percent yield.**

$$
\frac{8.1\ \text{g}}{10.424\ \text{g}}\times 100 = 78\%
$$

Two significant figures, because the 8.1 g is the least precise input.

**Step B7: audit.**

- NH₃ consumed: all 10.0 g (it is limiting).
- F₂ consumed: $0.5872\times\tfrac{3}{4} = 0.4404$ mol × 38.00 = 16.7 g. Excess F₂ remaining: 20.0 − 16.7 = **3.3 g**.
- NH₄F made: $0.4404$ mol × 37.04 = 16.3 g.
- Mass ledger: consumed 10.0 + 16.7 = 26.7 g. Produced 10.4 + 16.3 = 26.7 g. ✓
- Availability: 16.7 g F₂ used ≤ 20.0 g supplied. ✓

**Flag.** The reaction as written involves electrons shifting toward the more electronegative F. We balanced it by atom count, which is valid. Explaining *why* this reaction goes, and the conditions it needs, is outside the toolkit.

---

#### Faded Example: A New Species and a New Reaction

Xenon reacts with fluorine: Xe(g) + 2 F₂(g) → XeF₄(s). Start with 5.00 g Xe and 5.00 g F₂. (The equation is balanced; verify it yourself.)

> [!question] Faded Step 1: structure of XeF₄  
> XeF₄ has 8 + 4(7) = 36 valence electrons. Xe is the central atom with four single bonds to F, and each F has 3 lone pairs. (a) How many electrons remain for Xe, and where do they go? (b) Give the number of domains, the AXE label, the shape, and the polarity. (c) Name the strongest intermolecular force.

> [!check]- Answer & Why  
> (a) 36 − 8 (four bonds) − 24 (four F with three lone pairs each) = **4 electrons = 2 lone pairs on Xe**. (b) Domains = 4 bonds + 2 lone pairs = **6** (AX₄E₂, electron geometry octahedral). Lone pairs repel more strongly than bonding pairs, so they sit opposite each other, 180° apart. The four F atoms then lie in one plane: **square planar**. The four equal Xe–F bond dipoles are symmetric and cancel, so the molecule is **nonpolar**. (c) Only **dispersion** acts, and Xe is large with a polarizable cloud. Xe also has 12 electrons around it (four bonding pairs and two lone pairs), which is an expanded octet. That is an exception the model already handles.

> [!question] Faded Step 2: quantities for XeF₄  
> Using the Xe + 2 F₂ equation and 5.00 g of each reagent, find the limiting reagent, the theoretical yield of XeF₄, the mass of excess reagent left, and the percent yield if 6.20 g of XeF₄ is collected. Finish with a mass audit.

> [!check]- Answer & Why  
> Molar masses: Xe 131.3; F₂ 38.00; XeF₄ = 131.3 + 4(19.00) = 207.3 g/mol.  
> Moles: Xe = 5.00 ÷ 131.3 = 0.03808 mol; F₂ = 5.00 ÷ 38.00 = 0.1316 mol.  
> Moles ÷ coefficient: Xe 0.03808 ÷ 1 = 0.03808; F₂ 0.1316 ÷ 2 = 0.0658. **Xe is limiting.**  
> Theoretical yield: 0.03808 mol × (1 mol XeF₄ / 1 mol Xe) × 207.3 g/mol = **7.89 g**.  
> F₂ used: 2 × 0.03808 = 0.07616 mol × 38.00 = 2.89 g, so **2.11 g F₂ remains**.  
> Percent yield: 6.20 ÷ 7.894 × 100 = **78.5%**.  
> Audit: consumed 5.00 + 2.894 = 7.894 g = mass of XeF₄ produced. ✓ F₂ used (2.89 g) ≤ 5.00 g supplied. ✓  
> Why Xe, even though it has fewer moles of "stuff": the coefficient of F₂ is 2, so each unit of reaction needs two F₂ per Xe. Comparing raw moles without dividing by coefficients would mislead you.

---

#### Misconception Repair

**Misconception 1: "Structure and stoichiometry are separate toolkits."** The diagram showed the repair: both branches start from the same formula and atom tally. In NF₃ the tally gave 71.01 g/mol for the quantity branch and 26 valence electrons for the structure branch. Their conclusions also meet. The structure branch says NF₃ is a gas of weakly attracting molecules and NH₄F is an ionic solid. That is exactly why the equation carries the labels (g) and (s). A gas product leaves the mixture and can be lost. An ionic solid stays behind, and that affects how product is collected and where percent-yield losses occur. Treating the toolkits separately also invites entity errors, such as using F (19.00) where the reagent is F₂ (38.00).

**Misconception 2: "A plausible final number proves the setup is right."** Suppose a student compares raw moles (0.5872 for NH₃ against 0.5263 for F₂), picks F₂ as "limiting", and computes $0.5263\times\tfrac{1}{3}\times 71.01 = 12.5$ g. This number has the correct units, sits below the 30.0 g total input, and gives a believable 65% yield from 8.1 g. Nothing about it looks wrong. The audit catches it. If F₂ really ran out, the reaction would need $0.5263\times\tfrac{4}{3} = 0.7018$ mol NH₃, which is 11.95 g, and only 10.0 g exists. A wrong setup can produce a believable number, and two errors can even offset each other and land on the right answer by coincidence. So the audit checks each constraint of the *process*, never the size of the answer.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation  
> A classmate answers the NH₃ + F₂ problem with a theoretical yield of 12.5 g NF₃ and writes "reasonable, less than 30.0 g total input." (a) Identify the most likely slip. (b) Write the single audit line that shows 12.5 g is impossible. (c) State which two things the formula NF₃ supplied to this problem, one for each toolkit.

> [!check]- Answer & Why  
> (a) The classmate chose F₂ as limiting by comparing raw moles instead of moles ÷ coefficient. (b) Using up all 0.5263 mol F₂ requires $0.5263\times\tfrac{4}{3} = 0.7018$ mol NH₃ = 11.95 g, but only 10.0 g was supplied, so a reactant would be consumed in more than the supplied amount. (c) NF₃'s formula gave the molar mass 71.01 g/mol (quantity branch) and the 26 valence electrons that fix its Lewis structure (structure branch). The size check "less than 30.0 g" is too loose to catch any error smaller than a factor of about two.

> [!question] Exit Check 2: unaided transfer  
> Chlorination of methane (given, balanced): CH₄(g) + 4 Cl₂(g) → CCl₄(l) + 4 HCl(g). You have 8.00 g CH₄ and 40.0 g Cl₂, and you collect 18.2 g CCl₄. Use C 12.01, H 1.008, Cl 35.45. (a) Give the shape and polarity of all four species, and name each one's strongest force. (b) Which species has the highest boiling point, and how can a nonpolar molecule win? (c) Verify the balance by atom tally. (d) Find the limiting reagent, the theoretical yield of CCl₄, the excess CH₄ remaining, and the percent yield. (e) Run the mass audit.

> [!check]- Answer & Why  
> **(a)** CH₄: 8 e⁻, AX₄, tetrahedral, nonpolar (the small C–H dipoles cancel by symmetry), dispersion. Cl₂: diatomic, identical atoms, nonpolar, dispersion. CCl₄: 32 e⁻, AX₄, tetrahedral. The four polar C–Cl dipoles cancel by symmetry, so it is nonpolar, with dispersion only. HCl: diatomic, linear, polar (the bond dipole points toward Cl), dipole–dipole. It does **not** hydrogen-bond, because Cl is not N, O, or F.  
> **(b)** CCl₄ has the highest boiling point (about 77 °C; the other three are gases at room temperature). Dispersion grows with the number of electrons and the size of the cloud, and CCl₄ has by far the most. Polarity is not the only thing that matters, and size can outweigh a weak dipole.  
> **(c)** C: 1 = 1. H: 4 = 4 (in 4 HCl). Cl: 8 = 4 + 4. ✓ All species are neutral, so charge is 0 = 0. ✓  
> **(d)** Molar masses: CH₄ = 12.01 + 4(1.008) = 16.04; Cl₂ = 70.90; CCl₄ = 12.01 + 4(35.45) = 153.8; HCl = 36.46 g/mol. Moles: CH₄ = 8.00 ÷ 16.04 = 0.4988; Cl₂ = 40.0 ÷ 70.90 = 0.5642. Moles ÷ coefficient: CH₄ 0.4988 ÷ 1 = 0.4988; Cl₂ 0.5642 ÷ 4 = 0.1410. **Cl₂ is limiting.** Theoretical CCl₄ = 0.5642 × ¼ × 153.8 = **21.7 g**. CH₄ used = 0.1410 mol × 16.04 = 2.26 g, so **5.74 g CH₄ remains**. Percent yield = 18.2 ÷ 21.69 × 100 = **83.9%**.  
> **(e)** Consumed: 40.0 + 2.26 = 42.3 g. Produced: CCl₄ 21.7 g + HCl (0.5642 mol × 36.46 = 20.6 g) = 42.3 g. ✓ CH₄ used (2.26 g) ≤ 8.00 g supplied. ✓

> [!question] Exit Check 3: flagging  
> Which of these should you flag instead of forcing with this toolkit, and what, if anything, can you still do? (i) The shape of [Fe(CN)₆]³⁻. (ii) Balancing MnO₄⁻ + Fe²⁺ → Mn²⁺ + Fe³⁺ in acid. (iii) The pH of 0.10 M HF(aq). (iv) The mass of CaCl₂ from 5.00 g Ca and excess Cl₂ (Ca + Cl₂ → CaCl₂).

> [!check]- Answer & Why  
> **(i), (ii), (iii) are flagged; (iv) is inside.** (i) The complex has a transition-metal center, so the main-group shape rules are not reliable. You can still do the atom and charge tally. (ii) The atoms balance in the skeleton, but the charge audit fails: left = −1 + 2 = +1, right = +2 + 3 = +5. Fixing it needs electron bookkeeping and acid species, which are outside the toolkit. The audit's value here is detecting that the skeleton is *unbalanced*. (iii) HF is a weak acid, so only part of it reacts, and the extent depends on an equilibrium constant. The toolkit assumes complete reactions. (iv) Ca forms Ca²⁺ and Cl forms Cl⁻, charge neutrality gives CaCl₂, the equation balances by inspection, and the bridge applies directly. Saying "flagged" is a correct answer, not a failure.

---

### Retention Anchors

**Core primitives**

- The formula is the single source: the atom tally gives both the molar mass and the valence-electron count.
- Structure chain: valence e⁻ → Lewis structure → electron domains → shape → bond dipoles + symmetry → polarity → force ranking.
- Quantity chain: balanced equation → moles ÷ coefficient → limiting reagent → mass A → mol A → mol B → mass B → percent yield.
- Three audits: atoms, charge, and mass (including consumed ≤ supplied for every reactant).

**Causal edges**

- Electronegativity differences come from Zeff / r² within a shell: F pulls harder than N because it has more protons and a smaller radius with similar core shielding.
- Lone pairs and unlike substituents break symmetry. In NH₃ the lone pair and bond dipoles add; in NF₃ they oppose.
- Hydrogen bonding needs an N/O/F–H donor and a lone-pair acceptor. Mass alone does not set boiling points.
- Coefficients are mole ratios, so you divide moles by the coefficient to find the limiting reagent. The reagent that gives the smaller product amount limits the reaction.
- A plausible number is never proof of a correct setup. Only the audits check the process.

**Boundary conditions**

- The toolkit covers main-group molecular and simple ionic species, with expanded octets, incomplete octets, and odd-electron molecules treated as known exceptions.
- Flag, do not force: transition-metal complexes, redox balancing that needs electrons, aqueous equilibria, network solids, and questions of rate, catalysis, or whether a reaction occurs.
- When you flag something, say what you can still do (usually the atom tally, the molar mass, and the charge audit).
