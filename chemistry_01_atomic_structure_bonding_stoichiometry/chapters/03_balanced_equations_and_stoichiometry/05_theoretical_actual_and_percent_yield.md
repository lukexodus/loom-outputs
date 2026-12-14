## Theoretical, Actual, and Percent Yield

### Advance Organizer

**Goal.** After this unit you can take a recipe-style chemistry problem and do three things, unaided:

1. Compute the **theoretical yield**, the most product the reaction could possibly make, from the limiting reagent.
2. Compute the **percent yield** from a measured result, or the actual mass implied by a stated percent yield.
3. Explain what a result *below* or *above* 100% tells you.

**You already have these tools.**

- *Limiting reagent (ch03.it04):* the reactant that runs out first, found by comparing moles ÷ coefficient for each reactant. The smallest value is the limiting reagent.
- *Percent and isolating an unknown (ch00.it03):* percent is part ÷ whole × 100, and you can rearrange one formula to solve for whichever quantity is missing.
- *The four-step bridge:* mass A → moles A → moles B → mass B.

**When this procedure applies.** Use it whenever a problem gives starting amounts and then asks "how much product *should* form?" or "how efficient was the experiment?" It assumes **one reaction path to the stated product**. When competing reactions exist, yields below 100% are normal rather than a mistake.

**Three terms, defined now.**

- **Theoretical yield:** the maximum mass of product the balanced equation allows, calculated on paper.
- **Actual yield:** the mass of product you really collected and weighed. It is measured, never calculated from the equation.
- **Percent yield:** how much of the possible product you really got, as a percent.

---

> [!question] Entry Prediction  
> A sandwich recipe is: **2 slices of bread + 1 slice of cheese → 1 sandwich.** You have 10 slices of bread and 3 slices of cheese.
>
> (a) What is the most sandwiches you could possibly make, and which ingredient decides that?  
> (b) You drop one sandwich on the floor and end up with 2 intact sandwiches. What fraction of the possible sandwiches did you get?  
> (c) A friend says, "I made 4 sandwiches from those ingredients." What must be true about that claim?

> [!check]- Answer & Why  
> (a) **3 sandwiches.** Bread alone could make 10 ÷ 2 = 5 sandwiches, but cheese allows only 3 ÷ 1 = 3. The ingredient that allows the *fewest* sandwiches (cheese) is limiting and sets the ceiling. Using the bread count to say "5" would be impossible, because you would run out of cheese first.  
> (b) 2 ÷ 3 = 0.667, so **66.7%**. The "possible" amount is the ceiling from the limiting ingredient, and what you got is the measured result.  
> (c) The claim cannot be correct as stated. Four sandwiches would need 4 cheese slices and you only had 3. Something else must have been added (extra cheese from somewhere, or a miscount). Chemistry has exactly the same logic, and we will see it again below.

---

### Conceptual Why + Worked Example

#### Why the steps work

The sandwich ceiling and the chemical ceiling come from the same fact: **atoms are rearranged, never created** (conservation of mass). Once the limiting reagent is used up, no more product can form, no matter how much of the other reactant is left over. So the theoretical yield must be computed *from the limiting reagent* and from nothing else.

| Sandwich idea | Chemistry idea |
| --- | --- |
| Recipe: 2 bread + 1 cheese → 1 sandwich | Balanced equation: coefficients are **mole** ratios |
| Cheese is the ingredient that runs out | Limiting reagent |
| 3 sandwiches is the ceiling | Theoretical yield |
| 2 sandwiches actually made | Actual yield |
| 2 ÷ 3 × 100 = 66.7% | Percent yield |

The procedure (the steps below are what the worked example follows):

```mermaid
flowchart TD
  A["1. Balanced equation: coefficients are mole ratios"] --> B["2. Convert each reactant: grams to moles"]
  B --> C["3. Divide each reactant's moles by its coefficient"]
  C --> D["Smallest value = limiting reagent"]
  D --> E["4. Moles of limiting reagent to moles of product using the coefficient ratio"]
  E --> F["5. Moles of product to grams = THEORETICAL yield"]
  F --> G["6. Weigh what you really collected = ACTUAL yield"]
  G --> H["7. Percent yield = actual / theoretical x 100"]
```

The key relation, with the same "isolate one unknown" skill you used before:

$$
\%\text{ yield} = \frac{\text{actual yield}}{\text{theoretical yield}} \times 100 \qquad\Longleftrightarrow\qquad \text{actual yield} = \frac{\%\text{ yield}}{100} \times \text{theoretical yield}
$$

#### Worked Example

**Problem.** Magnesium burns in pure oxygen: $2\,\text{Mg(s)} + \text{O}_2\text{(g)} \rightarrow 2\,\text{MgO(s)}$. A student burns **6.00 g Mg** in **8.00 g O₂** and collects **8.60 g MgO**. Find the theoretical yield and the percent yield.

Molar masses: Mg = 24.31 g/mol, O₂ = 32.00 g/mol, MgO = 40.31 g/mol.

**Step 1: The equation is balanced.** Tally: left has 2 Mg and 2 O, right has 2 Mg and 2 O. ✓ The coefficients say 2 mol Mg : 1 mol O₂ : 2 mol MgO.

**Step 2: Grams to moles for each reactant.** We convert because the equation counts particles in moles, not grams.

- Mg: $6.00\ \text{g} \times \dfrac{1\ \text{mol}}{24.31\ \text{g}} = 0.2468\ \text{mol Mg}$
- O₂: $8.00\ \text{g} \times \dfrac{1\ \text{mol}}{32.00\ \text{g}} = 0.2500\ \text{mol O}_2$

**Step 3: Find the limiting reagent.** Divide each by its coefficient, which puts both on a "how many recipe-batches can I make" scale.

- Mg: 0.2468 ÷ 2 = **0.1234** batches
- O₂: 0.2500 ÷ 1 = 0.2500 batches

Mg gives the smaller number, so **Mg is limiting**. O₂ is in excess.

**Step 4: Moles of product from the limiting reagent.** The equation gives 2 mol MgO per 2 mol Mg, so the factor is 2/2 = 1:

$$
0.2468\ \text{mol Mg} \times \frac{2\ \text{mol MgO}}{2\ \text{mol Mg}} = 0.2468\ \text{mol MgO}
$$

**Step 5: Moles to grams.**

$$
0.2468\ \text{mol MgO} \times \frac{40.31\ \text{g}}{1\ \text{mol}} = 9.95\ \text{g MgO} \quad(\textbf{theoretical yield})
$$

**Step 6 and 7: Compare with what was collected.** The actual yield is the measured 8.60 g.

$$
\%\text{ yield} = \frac{8.60\ \text{g}}{9.95\ \text{g}} \times 100 = \mathbf{86.4\%}
$$

We carried extra digits through the steps and rounded once at the end, to three significant figures, matching the data.

**Mass-conservation check.** Mg consumed = 6.00 g. O₂ consumed = $0.1234\ \text{mol} \times 32.00 = 3.95$ g. Total = 9.95 g, which equals the theoretical MgO. ✓ Leftover O₂ = 8.00 − 3.95 = 4.05 g.

---

#### Refuting the two traps

**Trap 1: "Theoretical yield can come from any reactant."** Suppose you started from the O₂ instead:

$$
0.2500\ \text{mol O}_2 \times \frac{2\ \text{mol MgO}}{1\ \text{mol O}_2} \times 40.31\ \text{g/mol} = 20.2\ \text{g MgO}
$$

But you only *started* with 6.00 + 8.00 = 14.00 g of everything combined. Making 20.2 g of product would create mass from nothing. The O₂ route describes a world where Mg never runs out, and in this experiment it does. **The limiting reagent is the only reactant whose count actually caps the product.**

**Trap 2: "A yield above 100% means extra product formed."** Product mass cannot exceed the theoretical yield, because that would need more Mg atoms than were in the crucible. Mass is conserved, so the surplus on the balance did not come from the reaction. If the student had read 10.3 g, the extra 0.35 g is something else sitting in the product: moisture, leftover reactant, or a different compound. A mis-calibrated or unzeroed balance is another candidate.

---

### Why Actual Yield Falls Short

Your 86.4% is typical. The shortfall comes from three families of causes:

| Cause | What happens | Example in this experiment |
| --- | --- | --- |
| **Incomplete reaction** | The reaction stops, or runs only partly, before the limiting reagent is gone | Some Mg in the middle of the ribbon never reaches the oxygen |
| **Side reactions** | Some limiting reagent turns into a *different* product | In air, Mg also reacts with nitrogen, making Mg₃N₂ instead of MgO |
| **Physical losses** | Product is made but not collected | White MgO smoke escapes; powder sticks to the crucible or tongs |

Because each cause removes product and none adds MgO beyond the ceiling, percent yield from one reaction path normally falls between 0% and 100%.

---

### Faded Example

**Problem.** $2\,\text{Na(s)} + \text{Cl}_2\text{(g)} \rightarrow 2\,\text{NaCl(s)}$. A chemist reacts **4.60 g Na** with **10.0 g Cl₂** and collects **10.5 g NaCl**. Molar masses: Na = 22.99, Cl₂ = 70.90, NaCl = 58.44 g/mol.

Steps 1 and 2 are done for you; complete Steps 3 to 7.

1. Balanced? Na: 2 = 2; Cl: 2 = 2. ✓
2. Moles: Na = $4.60 \div 22.99 = 0.2001$ mol; Cl₂ = $10.0 \div 70.90 = $ **____** mol.
3. Moles ÷ coefficient: Na → **____**; Cl₂ → **____**. Limiting reagent: **____**.
4. Moles NaCl from the limiting reagent: **____** mol.
5. Theoretical yield in grams: **____** g.
6. Actual yield: **____** g.
7. Percent yield: **____** %.

> [!question] Faded Example: Fill in Steps 2 (Cl₂ part) through 7  
> Complete the blanks above by hand, with units, before opening the key.

> [!check]- Answer & Why
>
> - Step 2: Cl₂ = 10.0 ÷ 70.90 = **0.1410 mol**.
> - Step 3: Na: 0.2001 ÷ 2 = **0.1000**; Cl₂: 0.1410 ÷ 1 = **0.1410**. **Na is limiting** (smaller value). *Why:* Na would be gone after 0.1000 batches, but Cl₂ could support 0.1410 batches. Cl₂ is the one left over.
> - Step 4: $0.2001\ \text{mol Na} \times \dfrac{2\ \text{mol NaCl}}{2\ \text{mol Na}} = 0.2001$ mol NaCl.
> - Step 5: $0.2001 \times 58.44 = 11.7$ g NaCl (theoretical).
> - Step 6: Actual = 10.5 g (measured, given).
> - Step 7: $\dfrac{10.5}{11.69} \times 100 = 89.8\%$.
>
> *Why this works:* every number in the product calculation traces back to the Na count, since Na is what runs out. Starting from Cl₂ would give $0.1410 \times 2 \times 58.44 = 16.5$ g, more than the 14.6 g of total starting material, which is impossible. Mass check: Na 4.60 g + Cl₂ consumed ($0.1000 \times 70.90 = 7.09$ g) = 11.69 g. ✓

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| **Competing reactions** (Mg + N₂ also happens) | Equation gives the ceiling for *one* product; yield is normally below 100% | Compute theoretical yield for the product you named. Don't expect 100% |
| **Impure reactant** (e.g., "90% pure" sample) | Moles you compute are too high | Convert to mass of *pure* substance first, then start the steps |
| **Mixing up the numerator and denominator** | A theoretical-over-actual ratio gives >100% for a normal experiment | Actual (what you got) always goes on top |
| **Using the wrong species for molar mass** | Product mass uses the reactant's molar mass | Last step uses the *product's* molar mass |
| **Treating coefficients as mass ratios** | Wrong by the ratio of molar masses | Convert to moles *before* using coefficients |
| **Percent yield > 100%** | Not extra product | Suspect water or solvent still in the product (not fully dried), leftover reactant, impurities, or a weighing error; dry and reweigh |
| **Reaction that runs partly backwards** | Even a very patient experiment never reaches 100% | Percent yield is still actual ÷ theoretical; the shortfall is a real property of that reaction |

Percent yield also does **not** change which reactant is limiting. That decision is made from the starting amounts before any product is weighed.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem A (unassisted).** $\text{N}_2\text{(g)} + 3\,\text{H}_2\text{(g)} \rightarrow 2\,\text{NH}_3\text{(g)}$. A reactor receives **28.0 g N₂** and **8.00 g H₂**. The process runs at a **72.0% yield**. How many grams of NH₃ are actually collected? Molar masses: N₂ = 28.02, H₂ = 2.016, NH₃ = 17.03 g/mol.

> [!question] Exit Check A: Actual mass from a stated percent yield  
> Work by hand, with units, and check mass conservation on your theoretical yield before opening the key.

> [!check]- Answer & Why  
> **24.5 g NH₃**
>
> - Moles: N₂ = 28.0 ÷ 28.02 = 0.9993 mol; H₂ = 8.00 ÷ 2.016 = 3.968 mol.
> - Moles ÷ coefficient: N₂: 0.9993 ÷ 1 = **0.9993**; H₂: 3.968 ÷ 3 = 1.323. **N₂ is limiting.**
> - Theoretical NH₃: $0.9993 \times \dfrac{2}{1} = 1.9986$ mol; $\times 17.03 = 34.04$ g.
> - Check: 34.04 g ≤ 28.0 + 8.00 = 36.0 g of starting material. ✓
> - Actual = $0.720 \times 34.04 = 24.5$ g.
>
> *Why:* the 72.0% describes losses *relative to the ceiling*, so it multiplies the theoretical yield. Using H₂ as the starting point would give $3.968 \times \tfrac{2}{3} \times 17.03 = 45.1$ g, more than the total mass present, which flags the wrong reactant.

**Problem B (transfer: working backwards, then interpreting an odd result).**  
(i) With the same reaction, same 72.0% yield, and plenty of H₂, how many grams of N₂ must you start with to *collect* 25.0 g NH₃?  
(ii) A different student precipitates a solid and reports **104%** yield. Is this evidence that the reaction made extra product? What is the most likely explanation, and what would you do?

> [!question] Exit Check B: Reverse yield and a >100% result  
> Answer both parts by hand before opening the key.

> [!check]- Answer & Why  
> **(i) 28.6 g N₂.**
>
> - Percent yield means only 72.0% of the ceiling is collected, so the ceiling must be bigger than 25.0 g: theoretical NH₃ = $25.0 \div 0.720 = 34.7$ g.
> - Moles NH₃ = $34.72 \div 17.03 = 2.039$ mol.
> - Moles N₂ = $2.039 \times \tfrac{1}{2} = 1.019$ mol.
> - Mass N₂ = $1.019 \times 28.02 = 28.6$ g.
>
> *Why:* you plan from the *theoretical* amount, because losses are taken out after the reaction. Starting from only 25.0 g NH₃ would leave you short of your target.
>
> **(ii) No, it does not mean extra product formed.** Mass is conserved, so the solid cannot contain more product than the limiting reagent allows. The most likely cause is that the solid is still *wet* (water adds mass) or contains leftover reactant or impurities. The fix is to dry it thoroughly (heat gently, weigh, repeat until the mass stops changing) and re-weigh. A weighing or unit error is the other suspect.

---

### Retention Anchors

**Decision triggers**

- Problem says "how much *should* form" → theoretical yield, computed from the **limiting reagent**.
- Problem gives a measured product mass → percent yield = **actual ÷ theoretical × 100**.
- Problem gives a percent yield and asks for the mass collected → actual = % ÷ 100 × theoretical.
- Problem asks how much reactant to *start with* for a wanted amount → divide the wanted actual yield by the fractional yield to get the theoretical amount, then work backwards.

**Invariants**

- Theoretical yield is a ceiling set by the limiting reagent; it can never be larger than the total starting mass.
- Actual yield is always measured, never derived from the equation.
- Mass is conserved: if a result exceeds the ceiling, the "extra" is not the product you want.

**Common error traps**

- ✗ Starting the product calculation from the *excess* reactant.
- ✗ Putting theoretical on top of the percent-yield fraction.
- ✗ Using reactant molar mass in the final step instead of the product's.
- ✗ Reading 104% as "the reaction made more than possible" instead of "something extra is in the sample."
- ✗ Rounding in the middle of the chain instead of once at the end.
