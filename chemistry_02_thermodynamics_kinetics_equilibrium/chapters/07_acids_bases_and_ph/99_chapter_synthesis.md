## Chapter 7 Synthesis: Acids, Bases, and pH

### Cross-Unit Mental Model Map

```mermaid
graph TD
  PT["Proton transfer: acid donates H+, base accepts H+"]
  CP["Conjugate pairs: two species one H+ apart"]
  W["Water autoionization: Kw fixes the ion product"]
  PH["pH and pOH: log scale, pH + pOH = pKw"]
  STR["Strength: Ka, Kb, pKa (how far it goes)"]
  CONC["Concentration (how much is there)"]
  SALT["Salt in water: test each ion as spectator, acid, or base"]
  ONE["One weak species: ICE table and 5 percent check"]
  BUF["Buffer: both partners ample, stoichiometry then Henderson-Hasselbalch"]
  TIT["Titration curve: start, buffer region, equivalence, excess"]
  IND["Indicator choice: range must sit inside the steep region"]
  TD["Thermodynamics vs kinetics: K says how far, barrier says how fast"]

  PT -->|"every transfer involves two pairs"| CP
  CP -->|"Ka x Kb = Kw"| STR
  W -->|"links H3O+ and OH-"| PH
  W -->|"Kw is a how-far quantity"| TD
  STR -->|"with concentration"| ONE
  CONC --> ONE
  CP -->|"ions of a salt are conjugate partners"| SALT
  SALT -->|"derive Ka or Kb from Kw"| ONE
  ONE -->|"gives [H3O+]"| PH
  ONE -->|"add the conjugate partner"| BUF
  BUF -->|"pH = pKa + log ratio"| PH
  BUF -->|"is the region before equivalence"| TIT
  ONE -->|"start point"| TIT
  SALT -->|"equivalence pH set by leftover conjugate"| TIT
  TIT -->|"steep region"| IND
  TD -->|"fast transfer means every point is an equilibrium"| BUF
  TD -->|"same reason for titration snapshots"| TIT
```

**How to read it:** Start at proton transfer and follow the arrows downward. Two different ideas feed into pH: the water constant $K_w$ and the species you add. Buffers and titrations are what you get when you ask "what if both members of a conjugate pair are present?" and then "what if I add titrant continuously?"

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Failure mode if you swap them |
| --- | --- | --- | --- |
| **Strength** vs **concentration** | **Strength** ($K_a$, p$K_a$) asks how far one acid ionizes. | **Concentration** asks how much acid you put in. | Calling a dilute strong acid "more acidic" than a concentrated weak acid without calculating. Both matter for pH. |
| **Strong-acid shortcut** vs **ICE table** | Strong acid: $\text{pH} = -\log c$. | Weak acid or base: one ICE table with $K$, then the 5% check. | Using $-\log c$ for a weak acid gives a pH that is far too low. |
| **$K_a$** vs **$K_b$** | $K_a$ for the species that donates H⁺ (an acid, or a cation like NH₄⁺). | $K_b$ for the species that accepts H⁺ (a base, or an anion like acetate). Derive it: $K_b = K_w/K_a$. | Plugging a $K_a$ into a base problem, or declaring every salt neutral. |
| **Single weak species** vs **buffer** | Only one member of the pair is in the beaker: ICE table. | Both members are in the beaker in ample amounts: $\text{pH} = \text{p}K_a + \log\frac{[\text{A}^-]}{[\text{HA}]}$. | Running an ICE table on a buffer wastes time. Using Henderson–Hasselbalch when one partner is used up gives nonsense. |
| **Buffer capacity** vs **buffer range** | **Capacity** is how much acid or base it can absorb, set by moles of partners. | **Range** is where it works well, about p$K_a \pm 1$. | Thinking dilution shifts the pH. It keeps the ratio, so pH stays, but capacity drops. |
| **Equivalence** vs **equilibrium** vs **endpoint** | **Equivalence** is a mole match: $n_{\text{acid}} = n_{\text{base}}$ (1:1). | **Equilibrium** is a state the flask is always in. **Endpoint** is the color change you see. | Assuming equivalence means pH 7, or that an indicator change *is* equivalence. |
| **Equivalence pH** from the **conjugate left over** vs from "neutral" | Weak acid + strong base: leftover conjugate base, so pH above 7 (use $K_b$). Weak base + strong acid: leftover conjugate acid, so pH below 7 (use $K_a$). | Strong + strong: only spectators, pH 7.00 at 25 °C. | Using the original acid's $K_a$ at equivalence. |
| **$K$ / $K_w$** (how far) vs **rate** (how fast) | Use $K$ to say where equilibrium sits. | Use the barrier (activation energy) to say how fast it gets there. | Believing a big $K$ means a fast reaction, or that a catalyst can change $K_w$ or pH. |

### Interleaved Practice Set

*Try each problem on paper before opening the answer. Every constant you need is stated in the problem. Rounded answers may differ in the last digit.*

> [!question]  
> **Problem 1 (strong vs weak, concentration, the pH scale, dilution).** Solution X is 0.0010 M HCl. Solution Y is 1.0 M acetic acid, with $K_a = 1.8\times10^{-5}$ at 25 °C.  
> (a) Which has the lower pH, and by how much?  
> (b) How many times more H₃O⁺ is in the solution with the lower pH?  
> (c) Each solution is diluted 100-fold with pure water. Find the new pH of each. Does the percent ionization of the acetic acid rise or fall?

> [!check]- Answer & Why  
> (a) **X:** HCl is strong, so $[\text{H}_3\text{O}^+] = 1.0\times10^{-3}$ M and pH = 3.00.  
> **Y:** Acetic acid is weak, so use an ICE table. $x = \sqrt{K_a c} = \sqrt{(1.8\times10^{-5})(1.0)} = 4.2\times10^{-3}$ M, giving pH ≈ 2.37. The 5% check passes ($x/c_0 = 0.42\%$).  
> **Y has the lower pH, by about 0.63 units**, even though it is the "weak" acid. It has a thousand times more acid in the beaker, so concentration beat strength here.  
> (b) The ratio is $4.2\times10^{-3}/1.0\times10^{-3} \approx 4.2$ times. A 0.63 pH difference means a factor of $10^{0.63} \approx 4.3$, not "0.63 times" (the rounding explains the small mismatch).  
> (c) **X:** 1.0×10⁻⁵ M, pH = 5.00. This is still above $10^{-6}$ M, so water's own ions can be ignored. The pH moved by 2 units.  
> **Y:** 0.010 M. $x = \sqrt{(1.8\times10^{-5})(0.010)} = 4.2\times10^{-4}$ M, so pH ≈ 3.37. The pH moved by only 1 unit, because $x \propto \sqrt{c}$.  
> Percent ionization rises from 0.42% to $4.2\%$ (just under the 5% limit). More dilute means a larger fraction of molecules ionize, because the reaction shifts toward making more ions.

> [!question]  
> **Problem 2 (salts, conjugate pairs, $K_w$).** At 25 °C, $K_a$ for acetic acid is $1.8\times10^{-5}$.  
> (a) Identify the conjugate pair in sodium acetate and decide which ion reacts with water.  
> (b) Find the pH of 0.10 M sodium acetate.  
> (c) Without calculating, predict whether 0.10 M NH₄Cl is acidic, basic, or neutral, and explain which ion decides it.

> [!check]- Answer & Why  
> (a) Na⁺ is a spectator. Acetate (CH₃COO⁻) is the conjugate *base* of acetic acid, since the two differ by one H⁺. Acetate can accept H⁺ from water, so it is the reacting ion.  
> (b) The table gives $K_a$ of the *acid*, but the reacting species is the base, so derive $K_b = K_w/K_a = (1.0\times10^{-14})/(1.8\times10^{-5}) = 5.6\times10^{-10}$.  
> ICE: $x = [\text{OH}^-] = \sqrt{(5.6\times10^{-10})(0.10)} = 7.5\times10^{-6}$ M. The 5% check passes, since $x/c_0$ is under 0.01%.  
> pOH = 5.13, so pH = 14.00 − 5.13 = **8.87** (basic, so the salt is not "neutral").  
> (c) **Acidic.** Cl⁻ is the conjugate base of a strong acid, so it is a spectator. NH₄⁺ is a weak acid (the conjugate acid of a weak base), so it donates H⁺ to water and makes H₃O⁺. Always test each ion before writing "neutral."

> [!question]  
> **Problem 3 (buffer vs plain water, capacity).** A buffer is made from 10.0 mmol acetic acid and 10.0 mmol sodium acetate in about 100 mL of solution ($K_a = 1.8\times10^{-5}$, so p$K_a$ = 4.745).  
> (a) What is its pH?  
> (b) You add 2.0 mmol HCl (as 2.0 mL of 1.0 M). Find the new pH, and compare with adding the same HCl to 100 mL of pure water.  
> (c) What if 12.0 mmol HCl is added instead of 2.0 mmol? Explain why the buffer approach fails.

> [!check]- Answer & Why  
> (a) The partners are equal, so the log term is zero and pH = p$K_a$ ≈ **4.74**.  
> (b) **Stoichiometry first.** HCl is a strong acid, so it reacts almost completely with the base partner: A⁻ drops from 10.0 to 8.0 mmol and HA rises from 10.0 to 12.0 mmol.  
> **Then equilibrium.** $\text{pH} = 4.745 + \log(8.0/12.0) = 4.745 - 0.176 \approx$ **4.57**. Moles can be used because both partners share one volume.  
> Pure water: 2.0 mmol in about 102 mL is 0.0196 M H₃O⁺, so pH ≈ 1.71, a drop of more than 5 units from 7.00. The buffer dropped by only about 0.18 units. It *resists* change but does not freeze the pH.  
> (c) 12.0 mmol of H⁺ is more than the 10.0 mmol of A⁻ available. All the A⁻ is used up, and 2.0 mmol of strong acid is left over (in about 112 mL). It is no longer a buffer, because only one partner remains. The excess strong acid controls the pH: 0.0179 M gives pH ≈ 1.75. Capacity was exceeded, even though the buffer was *within* its range before.

> [!question]  
> **Problem 4 (temperature, $K_w$, kinetics).** Suppose that at a higher temperature $K_w = 1.0\times10^{-12}$.  
> (a) What is the pH of pure water there, and is it acidic, neutral, or basic?  
> (b) What is the pH of 0.010 M NaOH at this temperature? Show why "14 − pOH" would be wrong.  
> (c) A student adds a catalyst to speed up the autoionization of water. Does the pH change?

> [!check]- Answer & Why  
> (a) In pure water, each ionization makes one H₃O⁺ and one OH⁻, so the two are equal: $[\text{H}_3\text{O}^+] = \sqrt{K_w} = 1.0\times10^{-6}$ M, giving pH = **6.00**. It is still **neutral**, because the ions are equal. "Neutral is 7" holds only when $K_w = 1.0\times10^{-14}$ (near 25 °C). This also fits the idea that autoionization is endothermic, so heating raises $K_w$ and lowers the neutral pH.  
> (b) NaOH is a strong base: $[\text{OH}^-] = 0.010$ M, so pOH = 2.00. Now use this temperature's constant: pH + pOH = $-\log K_w$ = 12.00, so pH = **10.00**. The shortcut "14 − pOH" would give 12.00, which is wrong. The shortcut needs $K_w = 1.0\times10^{-14}$.  
> (c) **No.** $K_w$ is a thermodynamic quantity (how far). A catalyst lowers the barrier (how fast) but cannot change where equilibrium sits, so the ion concentrations and the pH stay the same.

### Novel Transfer Challenge

> [!question]  
> A technician has an unfamiliar weak base **B** (hypothetical, for this exercise). Its conjugate acid BH⁺ has p$K_a$ = 9.25 at 25 °C. She titrates 20.00 mL of 0.100 M B with 0.100 M HCl. The reaction is $\text{B} + \text{H}_3\text{O}^+ \rightarrow \text{BH}^+ + \text{H}_2\text{O}$.  
> (a) Find $V_{eq}$ and the starting pH.  
> (b) Find the pH after 10.00 mL of HCl.  
> (c) Find the pH at equivalence. Is it 7? Explain.  
> (d) Use the pH at 99.9% and 100.1% of $V_{eq}$ (6.25 and 4.30, respectively, already computed for you) to choose among these indicators, whose transition ranges are given: phenolphthalein 8.2–10.0, bromothymol blue 6.0–7.6, methyl red 4.4–6.2. Explain why the others are poor.  
> (e) In one sentence, why can every point be treated as an equilibrium?

> [!check]- Answer & Why  
> **Prerequisites to name first.** This is the weak-acid titration pattern *mirrored*. The base is the analyte, the strong acid is the titrant, and the conjugate acid BH⁺ plays the role the conjugate base played before. Region tools: $K_b$ at the start, Henderson–Hasselbalch before equivalence, $K_a$ of BH⁺ at equivalence, excess strong acid after.  
> (a) $V_{eq} = n_B/M_{HCl} = (20.00\times0.100)\ \text{mmol}/0.100\ \text{M} = $ **20.00 mL**. For the start, $K_b = K_w/K_a = 10^{-14}/10^{-9.25} = 1.8\times10^{-5}$. ICE: $x = \sqrt{(1.8\times10^{-5})(0.100)} = 1.3\times10^{-3}$ M, which is 1.3% of 0.100 M (the 5% check passes). pOH = 2.88, so pH ≈ **11.12**.  
> (b) After 10.00 mL, 1.00 mmol HCl has converted half of B to BH⁺, leaving 1.00 mmol B and 1.00 mmol BH⁺. The ratio is 1, so pH = p$K_a$ = **9.25** (the half-equivalence point).  
> (c) At 20.00 mL all B has become BH⁺: 2.00 mmol in 40.00 mL is 0.0500 M. Now BH⁺ is a weak acid, with $K_a = 10^{-9.25} = 5.6\times10^{-10}$. $x = [\text{H}_3\text{O}^+] = \sqrt{(5.6\times10^{-10})(0.0500)} = 5.3\times10^{-6}$ M, so pH ≈ **5.28**. It is not 7, because the leftover species is a weak *acid*, not a spectator. A weak base titrated with a strong acid ends below 7.  
> (d) The steep region runs from about pH 6.25 down to pH 4.30. **Methyl red (4.4–6.2)** sits inside it, so it is the best choice. Bromothymol blue (6.0–7.6) would finish changing at about 98% of the way to equivalence, since by pH 7.6 only about 2% of B remains unreacted, giving a small but avoidable error. Phenolphthalein (8.2–10.0) changes color near the buffer region, well before equivalence. Picking it because "the base starts at pH 11" or because it is a familiar indicator ignores the steep region.  
> (e) Proton transfer is fast, so the flask settles to its Gibbs-energy minimum almost instantly after each drop (thermodynamic control), and $K_a$ or $K_b$ alone decides each pH.

*Note on verification: every constant, volume, and indicator range used above is stated inside the problem as a given value (this includes the transfer challenge's hypothetical base). All answers are computed directly from those givens, so none rely on recalled data.*
