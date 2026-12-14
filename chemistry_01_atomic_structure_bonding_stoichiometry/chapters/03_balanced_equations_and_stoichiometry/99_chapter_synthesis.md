## Chapter 3 Synthesis: Balanced Equations and Stoichiometry

This chapter is one pipeline. A balanced equation (ch03.it01, ch03.it02) gives mole ratios (ch03.it03). Those ratios identify the limiting reagent (ch03.it04), which sets the theoretical yield. A measured product mass then turns that ceiling into a percent yield (ch03.it05). Conservation of mass checks every stage.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Unbalanced equation with correct formulas"] --> B["Atom ledger: count every element, add net charge row if ions"]
  B --> C{"Does inspection resolve it?"}
  C -->|"yes"| D["Inspection: start with most complex formula, free element last"]
  C -->|"stalls or fractions appear"| E["Algebra: one unknown per species, one equation per element, anchor one coefficient at 1"]
  D --> F["Balanced equation: smallest whole-number coefficients"]
  E --> F
  F --> G["Coefficients are MOLE ratios, never mass ratios"]
  G --> H["Four-step bridge: g to mol, mol to mol, mol to g"]
  H --> I["Mass conserved: total reactant mass equals total product mass"]
  H --> J{"How many reactant amounts are given?"}
  J -->|"one, others assumed plentiful"| M["Theoretical yield from that reactant"]
  J -->|"two or more"| L["Limiting reagent: smallest moles divided by coefficient"]
  L --> M2["Theoretical yield from the LIMITING reagent only"]
  L --> X["Excess left over = initial minus consumed"]
  M --> N["Actual yield: always measured"]
  M2 --> N
  N --> O["Percent yield = actual divided by theoretical times 100"]
  I -.->|"final sanity check"| O
  X -.->|"mass check"| I
```

**How to read the map:** The atom ledger is the arbiter at the top of the chain, and the mass-conservation check is the arbiter at the bottom. Every number in between rests on one fact: the balanced coefficients are exact mole ratios.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Typical failure mode |
| --- | --- | --- | --- |
| **Inspection** vs **Algebra** | **Inspection:** few elements, small formulas, quick ledger passes work | **Algebra:** inspection stalls, fractions such as $\tfrac{7}{2}$ appear, or many species are involved | Forcing inspection until you edit a subscript; or clearing a fraction in only one coefficient |
| **Coefficient** vs **Subscript** | **Coefficient:** changes how *many* of a species there are | **Subscript:** defines *what* the species is, so it never changes while balancing | Changing H₂O to H₂O₂ to "make it balance"; forgetting a subscript outside parentheses multiplies everything inside |
| **Mole ratio** vs **Mass ratio** | **Mole ratio:** coefficients compare counted amounts of particles | **Mass ratio:** comes only from mole ratio × molar masses | Reading "2 H₂ : 1 O₂" as 2 g : 1 g (the real ratio is about 4.032 g : 32.00 g) |
| **Mole count** vs **Mass** | **Mole count:** can change in a reaction (3 mol in, 2 mol out) | **Mass:** is conserved, because atoms are only rearranged | Claiming mass was lost because molecules were lost |
| **Limiting reagent** vs **Smallest mass** | **Limiting reagent:** smallest moles ÷ coefficient | **Smallest mass:** just the lightest sample, which says nothing about which runs out first | Choosing the reactant with the smaller gram value; computing product from the excess reactant |
| **Theoretical** vs **Actual** yield | **Theoretical:** calculated from the limiting reagent, so it is a ceiling | **Actual:** measured in the lab, never derived from the equation | Putting theoretical on top of the percent-yield fraction; treating 104% as "made more than possible" instead of "extra material in the sample" |
| **Consumed** vs **Remaining** | **Consumed:** set by the limiting reagent and the mole ratio | **Remaining:** initial − consumed, for the *same* substance | Reporting consumed mass as leftover mass; skipping the total-mass check |
| **Exact counts** vs **Measured values** | **Exact counts:** coefficients never limit significant figures | **Measured values:** the given masses and molar masses set significant figures | Rounding mid-chain, or rounding to 1 sig fig because a coefficient is "2" |

### Interleaved Practice Set

> [!question] **Problem 1.**  
> Aluminum burns in oxygen to form aluminum oxide: Al + O₂ → Al₂O₃. A sample of $5.40\ \text{g}$ of Al reacts completely with plenty of oxygen.  
> (a) Balance the equation and verify with an atom ledger.  
> (b) Find the mass of Al₂O₃ formed.  
> (c) Show that the total mass is conserved, even though the reaction goes from 7 "particles" to 2 formula units.  
> (Molar masses: Al $26.98$, O $16.00$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Start with the most complex formula, Al₂O₃, at coefficient 1. That fixes Al = 2 and O = 3. Put 2 Al on the left and $\tfrac{3}{2}$ O₂ on the left. A fraction appeared, so multiply *all* coefficients by 2:
>
> $$
> 4\,\text{Al} + 3\,\text{O}_2 \rightarrow 2\,\text{Al}_2\text{O}_3
> $$
>
> Ledger: Al 4 | 4; O 6 | 6. ✓ Formulas are unchanged.
>
> **(b)** Run g → mol → mol → g:
>
> $$
> 5.40\ \text{g Al}\times\frac{1\ \text{mol Al}}{26.98\ \text{g}}\times\frac{2\ \text{mol Al}_2\text{O}_3}{4\ \text{mol Al}}\times\frac{101.96\ \text{g}}{1\ \text{mol Al}_2\text{O}_3}\approx 10.2\ \text{g}
> $$
>
> (Molar mass of Al₂O₃ = $2(26.98)+3(16.00)=101.96$ g/mol.)
>
> **(c)** O₂ consumed: $0.2001\ \text{mol Al}\times\tfrac{3}{4}=0.1501\ \text{mol O}_2\approx 4.80\ \text{g}$. Then $5.40+4.80=10.20\ \text{g}$, which matches the product. Mole counts changed (7 → 2 in coefficient terms), but mass tracks atoms, and the atoms were only rearranged.
>
> **Why:** This blends inspection (with the fraction trigger), the four-step bridge, and the closed-system mass check.

> [!question] **Problem 2.**  
> $4.00\ \text{g}$ of H₂ and $16.0\ \text{g}$ of O₂ are sealed together and react completely to form water: 2 H₂ + O₂ → 2 H₂O.  
> (a) Which reactant is limiting? A classmate says "H₂, because $4.00\ \text{g}$ is not the smallest mass, so O₂ must be," so first say what is wrong with that reasoning.  
> (b) What is the theoretical yield of water?  
> (c) The chemist collects $15.3\ \text{g}$ of water. What is the percent yield?  
> (d) How many grams of the excess reactant remain?  
> (Molar masses: H₂ $2.016$, O₂ $32.00$, H₂O $18.02$ g/mol.)

> [!check]- Answer & Why  
> **(a)** The classmate's rule (smallest mass) is not the test. Convert to moles and divide by coefficients:
>
> - H₂: $4.00/2.016=1.984\ \text{mol}$, and $1.984/2=0.992$
> - O₂: $16.0/32.00=0.500\ \text{mol}$, and $0.500/1=0.500$
>
> The smallest value is O₂'s, so **O₂ is limiting**. It also has the *larger* mass, so the smallest-mass shortcut gives the wrong answer here.
>
> **(b)** Start from the limiting reagent only:
>
> $$
> 0.500\ \text{mol O}_2\times\frac{2\ \text{mol H}_2\text{O}}{1\ \text{mol O}_2}\times 18.02\ \tfrac{\text{g}}{\text{mol}}=18.0\ \text{g H}_2\text{O}
> $$
>
> **(c)** $\dfrac{15.3}{18.02}\times100\approx 84.9\%$ (actual on top, theoretical on the bottom).
>
> **(d)** H₂ consumed: $0.500\times2=1.000\ \text{mol}=2.016\ \text{g}$. Remaining: $4.00-2.02\approx 1.98\ \text{g H}_2$.  
> Mass check on the theoretical run: $16.0+2.02=18.0\ \text{g}$ ✓.
>
> **Why:** The limiting-reagent test must use moles ÷ coefficient. The ceiling comes from the limiting reagent, and percent yield compares a measured value to that ceiling.

> [!question] **Problem 3.**  
> Propane burns: C₃H₈ + O₂ → CO₂ + H₂O.  
> (a) Balance it with algebra (set the coefficient of C₃H₈ to 1).  
> (b) A chemist wants to *collect* $10.0\ \text{g}$ of CO₂ and expects only an $80.0\%$ yield, with plenty of O₂ available. How many grams of propane should be burned?  
> (Molar masses: C₃H₈ $44.10$, CO₂ $44.01$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Let $a\,\text{C}_3\text{H}_8 + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$.
>
> - C: $3a=c$
> - H: $8a=2d$
> - O: $2b=2c+d$
>
> With $a=1$: $c=3$, $d=4$, so $2b=6+4=10$ and $b=5$. Each equation gives a one-species-per-element start, and O (appearing in two product species) came last. No fractions arose.
>
> $$
> \text{C}_3\text{H}_8+5\,\text{O}_2\rightarrow 3\,\text{CO}_2+4\,\text{H}_2\text{O}
> $$
>
> Ledger: C 3 | 3; H 8 | 8; O 10 | 10 ✓.
>
> **(b)** The $10.0\ \text{g}$ is an *actual* yield, so work backwards through the yield first:
>
> $$
> \text{theoretical}=\frac{10.0\ \text{g}}{0.800}=12.5\ \text{g CO}_2
> $$
>
> Then the bridge:
>
> $$
> 12.5\ \text{g CO}_2\times\frac{1\ \text{mol}}{44.01\ \text{g}}\times\frac{1\ \text{mol C}_3\text{H}_8}{3\ \text{mol CO}_2}\times\frac{44.10\ \text{g}}{1\ \text{mol}}\approx 4.18\ \text{g C}_3\text{H}_8
> $$
>
> **Why:** Algebra gave the ratio, and the percent-yield "work backwards" trigger says to divide the wanted actual yield by the fractional yield *before* running the mole bridge. Multiplying by $0.800$ instead would make you start with too little propane.

> [!question] **Problem 4.**  
> A student writes the following for burning magnesium:  
> "Mg + O₂ → MgO. To balance, I changed the product to MgO₂, so it's Mg + O₂ → MgO₂. Coefficients 1:1:1, so $6.00\ \text{g}$ of Mg gives $6.00\ \text{g}$ of MgO₂."  
> (a) Identify at least two errors.  
> (b) Correctly balance the reaction and find the theoretical yield of MgO from $6.00\ \text{g}$ of Mg.  
> (c) The student actually collects $10.3\ \text{g}$ of solid product and reports it as "104% yield, so the reaction made more than possible." Evaluate that claim.  
> (Molar masses: Mg $24.31$, O₂ $32.00$, MgO $40.31$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Errors:
>
> 1. **Changed a subscript.** Magnesium oxide is MgO, and rewriting it as MgO₂ describes a different substance.
> 2. **Treated coefficients as a mass ratio.** A 1:1 *mole* ratio would never imply 6.00 g in = 6.00 g out.
> 3. **Skipped the mole step** (g → mol → mol → g).
>
> **(b)** Correct balance: $2\,\text{Mg}+\text{O}_2\rightarrow 2\,\text{MgO}$ (Mg 2 | 2; O 2 | 2 ✓).
>
> $$
> 6.00\ \text{g Mg}\times\frac{1\ \text{mol}}{24.31\ \text{g}}\times\frac{2\ \text{mol MgO}}{2\ \text{mol Mg}}\times\frac{40.31\ \text{g}}{1\ \text{mol}}\approx 9.95\ \text{g MgO}
> $$
>
> Mass check: O₂ consumed $=0.2468\times\tfrac12\times32.00\approx3.95\ \text{g}$, and $6.00+3.95=9.95\ \text{g}$ ✓.
>
> **(c)** $\dfrac{10.3}{9.95}\times100\approx 104\%$. A percent yield above 100% does not mean the reaction broke the ceiling. The theoretical yield is a ceiling set by the limiting reagent, and mass is conserved, so the extra mass is **something other than the product you want** in the sample. Examples are moisture, or other products formed from air. The correct conclusion is "the sample is not pure MgO," not "more than possible formed."
>
> **Why:** This combines the subscript trap, the coefficient-as-mass-ratio trap, and the above-100% interpretation.

### Novel Transfer Challenge

> [!question] **The Airbag Cartridge.**  
> Many airbag inflators work by decomposing solid sodium azide, NaN₃, into solid sodium metal and nitrogen gas, which fills the bag. You have not seen this reaction before, so start from the unbalanced description NaN₃ → Na + N₂.
>
> A designer needs the bag to receive $35.0\ \text{g}$ of N₂ and knows from testing that this cartridge design only delivers **90.0%** of the nitrogen the equation allows.
>
> (a) Balance the equation.  
> (b) How many grams of NaN₃ must the cartridge contain?  
> (c) A prototype cartridge holds only $50.0\ \text{g}$ of NaN₃. How many grams of N₂ will it actually deliver?  
> (d) For the cartridge in (b), the reaction runs to completion in a sealed test chamber. Show that the total mass is unchanged, even though the nitrogen ends up as a gas.  
> (Molar masses: NaN₃ $65.02$, Na $22.99$, N₂ $28.02$ g/mol.)

> [!check]- Answer & Why  
> **(a)** Start with NaN₃ at coefficient 1. Na: 1 and N: 3 on the left. Put 1 Na on the right, and N₂ must supply 3 N atoms, so $\tfrac{3}{2}$ N₂. Clear the fraction by multiplying **all** coefficients by 2:
>
> $$
> 2\,\text{NaN}_3\rightarrow 2\,\text{Na}+3\,\text{N}_2
> $$
>
> Ledger: Na 2 | 2; N 6 | 6 ✓. (This is a single-reactant case, so the "one reactant" ratio chain still applies; there is no limiting-reagent comparison.)
>
> **(b)** The $35.0\ \text{g}$ is the *actual* yield, so convert it to the theoretical yield first:
>
> $$
> \frac{35.0\ \text{g}}{0.900}=38.9\ \text{g N}_2\ \text{(theoretical)}
> $$
>
> Then the bridge:
>
> $$
> 38.9\ \text{g N}_2\times\frac{1\ \text{mol}}{28.02\ \text{g}}\times\frac{2\ \text{mol NaN}_3}{3\ \text{mol N}_2}\times\frac{65.02\ \text{g}}{1\ \text{mol}}\approx 60.2\ \text{g NaN}_3
> $$
>
> **(c)** Run the bridge forward from $50.0\ \text{g}$ to get the theoretical yield, then apply the 90.0% factor:
>
> $$
> 50.0\ \text{g NaN}_3\times\frac{1\ \text{mol}}{65.02\ \text{g}}\times\frac{3\ \text{mol N}_2}{2\ \text{mol NaN}_3}\times 28.02\ \tfrac{\text{g}}{\text{mol}}\approx 32.3\ \text{g N}_2\ \text{(theoretical)}
> $$
>
>
>
> $$
> \text{actual}=0.900\times32.3\ \text{g}\approx 29.1\ \text{g N}_2
> $$
>
> That falls short of the required $35.0\ \text{g}$, so the prototype cartridge is **too small**. This matches (b), which required about $60.2\ \text{g}$.
>
> **(d)** For the full-yield decomposition of $60.2\ \text{g}$ NaN₃: moles NaN₃ $=0.9253\ \text{mol}$, Na formed $=0.9253\times22.99\approx21.3\ \text{g}$, and N₂ formed (theoretical) $=38.9\ \text{g}$. Then $21.3+38.9=60.2\ \text{g}$, equal to the reactant mass. The mole count changed (2 mol of solid → 5 mol of products), and the nitrogen became a gas, but mass is conserved because the same atoms are only rearranged. In a sealed chamber nothing escapes, so the balance reads the same before and after.
>
> **Why:** This needs the balance with a fraction trigger (ch03.it01–it02), the g → mol → mol → g bridge in both directions (ch03.it03), and the "actual to theoretical" backward step plus percent-yield logic (ch03.it05). The mass-conservation check ties it together, and no new rule was needed for an unfamiliar reaction.
