## pH of Acid, Base, and Salt Solutions

### Advance Organizer

**Goal.** Take any solute dropped into water, whether a molecule or an ionic compound. Decide what it does to the water, write the one reaction that sets the pH, and compute both the pH and how much of the solute reacted.

**Prerequisites (one-sentence refreshers).**

- *Strong, weak, and acid constants (ch07.it03):* A strong acid ionizes essentially completely, while a weak acid ionizes only slightly, with $K_a = \frac{[\mathrm{H_3O^+}][\mathrm{A^-}]}{[\mathrm{HA}]}$ measuring how far, and $K_a \times K_b = K_w$ for a conjugate pair.
- *ICE tables (ch06.it04):* Write Initial, Change, and Equilibrium amounts, let one unknown $x$ carry the change (scaled by coefficients), and solve $K$ for $x$.
- *Water and the pH scale (ch07.it02):* $K_w = [\mathrm{H_3O^+}][\mathrm{OH^-}] = 1.0\times10^{-14}$ at 25 °C, and $\mathrm{pH} = -\log[\mathrm{H_3O^+}]$.

**Three new ideas in this unit.**

1. **The dominant equilibrium.** Of all the proton transfers that *could* happen in the beaker, one produces far more H₃O⁺ or OH⁻ than the rest, and it alone sets the pH.
2. **Percent ionization and dilution.** This is the share of the starting solute that actually reacted, and it behaves differently from pH when you dilute.
3. **Acidic and basic salts.** A *salt* is an ionic compound such as NaCl or NH₄Cl. Some of its ions react with water, so the solution need not sit at pH 7.

**Applies when:** one solute, 25 °C, a given $K_a$ or $K_b$, and concentration roughly $10^{-4}$ to 1 M. The last section marks where it stops applying.

---

> [!question] Entry Prediction  
> Use only what you already know and commit to answers before opening the key.  
> (a) What is the pH of 0.10 M acetic acid (CH₃COOH, $K_a = 1.8\times10^{-5}$)? Your first instinct is probably $-\log(0.10)$.  
> (b) Is a solution of sodium acetate (NaCH₃COO, 0.10 M) acidic, neutral, or basic?  
> (c) You dilute the acetic acid solution 100-fold. Does the pH rise by 2 units, as it would for a strong acid?

> [!check]- Answer & Why  
> (a) pH ≈ 2.88, not 1.00. The instinct $-\log c$ silently assumes every acid molecule ionizes. For a weak acid only about 1.3% does.  
> (b) Basic, with pH ≈ 8.87. Acetate is the conjugate base of a weak acid, so it takes protons from water and leaves OH⁻ behind. "Salts are neutral" is false.  
> (c) No. The pH rises by only about 1.0, and the *percent* ionized goes *up* (1.3% → 12.5%). Dilution favors the side with more dissolved particles.  
> Each of the three naive steps (assume complete reaction, assume salts are neutral, assume dilution works like a strong acid) fails for a different reason. The rest of the unit repairs all three.

---

### Conceptual Why + Worked Example

#### Idea 1: Find the dominant equilibrium

A beaker of acetic acid and water contains several possible proton transfers, and each has its own $K$:

| Possible reaction | $K$ |
| --- | --- |
| CH₃COOH + H₂O ⇌ CH₃COO⁻ + H₃O⁺ | $1.8\times10^{-5}$ |
| H₂O + H₂O ⇌ H₃O⁺ + OH⁻ | $1.0\times10^{-14}$ |

All reactions draw on the *same* pool of H₃O⁺. Once the large reaction fills that pool to about $10^{-3}$ M, Le Châtelier (Q versus K) pushes water's own ionization backward. Water's reaction quotient is $Q = (10^{-3})[\mathrm{OH^-}]$, and $Q > K_w$ until $[\mathrm{OH^-}]$ falls to about $10^{-11}$. Water's contribution to H₃O⁺ becomes negligible, so one equilibrium decides the pH.

**Quick ranking rule.** Compute a *strength score* $K \times c$ (the constant times the starting concentration) for each candidate. Since $x \approx \sqrt{Kc}$, the biggest score makes the most H₃O⁺ or OH⁻. Water's score is just $K_w = 10^{-14}$.

#### Worked Example 1: 0.10 M acetic acid

1. **List species.** CH₃COOH (can donate a proton) and H₂O (can accept or donate). Nothing else is present.
2. **Rank scores.** Acetic acid scores $1.8\times10^{-5}\times0.10 = 1.8\times10^{-6}$ and water scores $10^{-14}$, so acetic acid dominates by a factor of about $10^{8}$.
3. **Write the dominant reaction** and its expression: $K_a = \dfrac{[\mathrm{H_3O^+}][\mathrm{CH_3COO^-}]}{[\mathrm{CH_3COOH}]}$.
4. **ICE table**, with water omitted because it is the solvent:

|  | CH₃COOH | H₃O⁺ | CH₃COO⁻ |
| --- | --- | --- | --- |
| I | 0.10 | ≈0 | 0 |
| C | −x | +x | +x |
| E | 0.10 − x | x | x |

Initial H₃O⁺ is set to about 0 because water supplies only $10^{-7}$ M, which is negligible next to what comes next.

5. **Small-x shortcut.** Assume $x \ll 0.10$, so $\dfrac{x^2}{0.10} = 1.8\times10^{-5}$ and $x = \sqrt{1.8\times10^{-6}} = 1.34\times10^{-3}$ M.
6. **Check the assumption.** $x/c_0 = 1.34\%$, which is below the 5% line, so dropping $x$ from $0.10 - x$ was fair.
7. **Convert.** $\mathrm{pH} = -\log(1.34\times10^{-3}) = 2.87$. The exact quadratic gives 2.88, and the gap is immaterial.
8. **Sanity check.** A strong acid at 0.10 M would give 1.00, and ours is higher because only 1.3% of the molecules gave up a proton.

**Energy link.** $\Delta G^\circ = -RT\ln K_a = +27.1$ kJ/mol, which is positive, yet the acid still ionizes a little. At the start $Q \approx 0$, so $\Delta G = \Delta G^\circ + RT\ln Q$ is strongly negative, and the reaction runs until $Q = K$ and $\Delta G = 0$.

---

#### Idea 2: Percent ionization and dilution

**Percent ionization** is the share of the starting solute that reacted:

$$
\text{percent ionization} = \frac{x}{c_0}\times 100
$$

Here $x$ is the amount per liter that reacted and $c_0$ is the starting concentration. pH tracks the *concentration* of H₃O⁺, while percent ionization tracks the *fraction* ionized. Dilution changes the two differently. Combining $x = \sqrt{K c_0}$ with the definition gives $\dfrac{x}{c_0} = \sqrt{K/c_0}$, so a lower $c_0$ means a larger fraction. Exact values for acetic acid:

| $c_0$ (M) | $[\mathrm{H_3O^+}]$ (M) | % ionized | pH | pH of strong acid, same $c_0$ |
| --- | --- | --- | --- | --- |
| 0.10 | $1.33\times10^{-3}$ | 1.3% | 2.88 | 1.00 |
| 0.010 | $4.15\times10^{-4}$ | 4.2% | 3.38 | 2.00 |
| 0.0010 | $1.25\times10^{-4}$ | 12.5% | 3.90 | 3.00 |
| 0.00010 | $3.44\times10^{-5}$ | 34.4% | 4.46 | 4.00 |

Each tenfold dilution moves the weak acid's pH by about 0.5 (because $x\propto\sqrt{c_0}$) instead of 1.0.

> [!warning] Misconception: "Diluting a weak acid lowers its percent ionization"  
> It does the opposite. Take the equilibrium mixture and dilute it 100-fold. Every concentration divides by 100, so $Q = \dfrac{[\mathrm{H_3O^+}][\mathrm{A^-}]}{[\mathrm{HA}]}$ becomes $K/100$. Since $Q < K$, the reaction shifts forward ($\Delta G = RT\ln(Q/K) \approx -11.4$ kJ/mol at the moment of dilution). The particle view agrees: one dissolved particle (HA) becomes two (H₃O⁺ and A⁻), and more room favors the side with more particles, which is the entropy of mixing from ch04.

Also note that the shortcut breaks at the bottom of the table. For 0.0010 M the shortcut predicts 13.4% (above 5%), so the exact 12.5% needed the quadratic or successive approximation. *Successive approximation* means plugging your $x$ back into $0.0010 - x$, re-solving, and repeating: $1.34\times10^{-4} \to 1.25\times10^{-4} \to 1.255\times10^{-4}$.

---

#### Idea 3: Acidic and basic salts

When a salt dissolves, it separates into ions. Each ion is then either a **spectator ion** (it does nothing to water's pH) or a proton transfer participant:

- **Cation:** NH₄⁺ is the conjugate acid of the weak base NH₃, so it can donate a proton. Na⁺, K⁺, and Ca²⁺ come from strong bases, have no protons to donate, and are spectators.
- **Anion:** CH₃COO⁻, F⁻, and CN⁻ are conjugate bases of weak acids, so they accept protons from water. Cl⁻, Br⁻, and NO₃⁻ are conjugate bases of strong acids and are too weak as bases to matter, so they are spectators.

The strength of the reacting ion comes from the pair relationship $K_a \times K_b = K_w$. For example, $K_a(\mathrm{NH_4^+}) = \dfrac{K_w}{K_b(\mathrm{NH_3})} = \dfrac{1.0\times10^{-14}}{1.8\times10^{-5}} = 5.6\times10^{-10}$. The *weaker* the parent acid, the *stronger* its conjugate base.

| Salt | Cation | Anion | Result |
| --- | --- | --- | --- |
| NaCl | spectator | spectator | neutral, pH ≈ 7 |
| NH₄Cl | acts as acid | spectator | acidic |
| NaCH₃COO | spectator | acts as base | basic |
| NaCN | spectator | acts as base | basic |
| NH₄CH₃COO | acts as acid | acts as base | both react; here $K_a(\mathrm{NH_4^+}) = K_b(\mathrm{CH_3COO^-}) = 5.6\times10^{-10}$, so pH ≈ 7 by coincidence |

```mermaid
flowchart TD
  S["Unseen solute in water"] --> Q1{"Ionic salt?"}
  Q1 -- "no" --> Q2{"Strong acid or strong base?"}
  Q2 -- "yes" --> R1["Complete ionization: H3O+ or OH- concentration equals c"]
  Q2 -- "no" --> R2["Weak acid HA or weak base B: one ICE table with Ka or Kb"]
  Q1 -- "yes" --> Q3["Split into cation and anion, test each ion separately"]
  Q3 --> Q4{"Cation is conjugate acid of a weak base, like NH4+?"}
  Q3 --> Q5{"Anion is conjugate base of a weak acid, like CH3COO-?"}
  Q4 -- "yes" --> R3["Acidic: use Ka of cation = Kw divided by Kb of the base"]
  Q4 -- "no" --> R5["Cation is a spectator"]
  Q5 -- "yes" --> R4["Basic: use Kb of anion = Kw divided by Ka of the acid"]
  Q5 -- "no" --> R6["Anion is a spectator"]
```

> [!warning] Misconception: "Every salt solution is neutral"  
> Neutrality needs *both* ions to be spectators. The neutralization that makes a salt does not make its ions inert. Acetate keeps its appetite for protons, and that appetite is exactly what the example below measures.

#### Worked Example 2: 0.10 M sodium acetate

1. **Split:** NaCH₃COO → Na⁺ + CH₃COO⁻.
2. **Classify.** Na⁺ comes from the strong base NaOH and is a spectator. CH₃COO⁻ is the conjugate base of weak acetic acid, so it is the only ion that reacts: CH₃COO⁻ + H₂O ⇌ CH₃COOH + OH⁻.
3. **Get $K_b$.** $K_b = \dfrac{K_w}{K_a} = \dfrac{1.0\times10^{-14}}{1.8\times10^{-5}} = 5.6\times10^{-10}$. Its score is $5.6\times10^{-11}$, which beats water's $10^{-14}$ by about $10^{3}$.
4. **ICE:** I: 0.10, 0, 0. C: −x, +x, +x. E: 0.10 − x, x, x, with $x = [\mathrm{OH^-}]$.
5. **Shortcut:** $x = \sqrt{5.6\times10^{-10}\times0.10} = 7.5\times10^{-6}$ M. The check $x/c_0 = 0.0075\%$ passes easily.
6. **Convert.** The unknown here is OH⁻, not H₃O⁺, so $\mathrm{pOH} = -\log(7.5\times10^{-6}) = 5.13$ and $\mathrm{pH} = 14.00 - 5.13 = 8.87$.

The solution is basic because the reaction produces OH⁻ and no matching H₃O⁺. It is only mildly basic because $K_b$ is tiny.

---

#### Why equilibrium math is allowed here: thermodynamic control

Everything above assumes the beaker sits at equilibrium. That assumption is itself a claim about control:

|  | Kinetic control | Thermodynamic control |
| --- | --- | --- |
| Decided by | the lowest barrier, meaning the fastest route | the lowest $G$, meaning the most stable mixture |
| Requires | high barriers or too little time to climb back | reversible routes and enough time or temperature |
| Examples | dissolved CO₂ becoming H₂CO₃ takes seconds to tens of seconds | O–H and N–H proton transfers to or from water |

Proton transfers between O–H or N–H groups and water have tiny barriers (rate constants near the diffusion limit, $10^{10}$ M⁻¹ s⁻¹ or faster), so within microseconds the composition has slid to the minimum of $G$. That is why $K$ alone predicts the pH. Slow steps such as CO₂ hydration are the exceptions where speed, not $K$, can matter.

Two equilibrium misconceptions are worth refuting here:

- *"Equilibrium means equal concentrations."* In Example 1 the equilibrium mixture is 98.7% CH₃COOH. Equilibrium means $Q = K$, not equal amounts.
- *"A big $K$ means a fast reaction."* $K$ says *where* the mixture ends up and the barrier says *how fast* it gets there. Acid–base transfers are fast *and* have modest $K$ values, but those are separate facts.

---

### Faded Example

> [!question] Fill in Steps 3 to 6 for 0.25 M NH₄Cl ($K_b$ of NH₃ = $1.8\times10^{-5}$).  
> **Step 1 (given).** Split: NH₄Cl → NH₄⁺ + Cl⁻. Cl⁻ is the conjugate base of the strong acid HCl, so it is a spectator.  
> **Step 2 (given).** NH₄⁺ is the conjugate acid of the weak base NH₃, so it donates: NH₄⁺ + H₂O ⇌ NH₃ + H₃O⁺.  
> **Step 3.** $K_a(\mathrm{NH_4^+}) = $ ______.  
> **Step 4.** Set up the ICE table with $x = [\mathrm{H_3O^+}]$ and apply the shortcut: $x = $ ______.  
> **Step 5.** Check percent ionization: ______. Check against water, with strength score $K_a c$ ______ compared with $K_w$.  
> **Step 6.** $\mathrm{pH} = $ ______.

> [!check]- Answer & Why  
> **Step 3.** $K_a = \dfrac{K_w}{K_b} = \dfrac{1.0\times10^{-14}}{1.8\times10^{-5}} = 5.6\times10^{-10}$. We need $K_a$ for the *acid* that is actually reacting, and NH₄⁺ has no $K_b$ in this role.  
> **Step 4.** $\dfrac{x^2}{0.25} = 5.56\times10^{-10}$ gives $x^2 = 1.39\times10^{-10}$ and $x = 1.18\times10^{-5}$ M.  
> **Step 5.** $x/c_0 = 4.7\times10^{-5}$, or 0.0047%, which is far below 5%. The score $K_a c = 1.4\times10^{-10}$ is about $10^4$ times $K_w$, so water cannot compete.  
> **Step 6.** $\mathrm{pH} = -\log(1.18\times10^{-5}) = 4.93$.  
> The solution is acidic, as predicted for a salt with a weak-base cation and a spectator anion. If you got pH 7, you treated the salt as neutral, and if you got 1.60, you treated NH₄⁺ as a strong acid.

---

### Boundary Conditions & Failure Modes

The one-equilibrium method is only as good as its assumptions. Check these *after* every calculation:

| Failure | Test | What to do |
| --- | --- | --- |
| **Shortcut fails** (too much ionized) | $x/c_0 > 5\%$ | Solve the quadratic or use successive approximation (Idea 2, dilute acetic acid). |
| **Water competes** (very dilute or very weak) | Strength score $Kc$ is within about 100× of $K_w$, i.e. $x \lesssim 10^{-6}$ M | Add water's own H₃O⁺ or OH⁻ to the proton count (below). |
| **Polyprotic acids** (H₂CO₃, H₃PO₄, H₂SO₄) | More than one ionizable H | Treat the first and second ionizations as separate steps. Step 1 alone suffices only when $K_{a1} \gg K_{a2}$. H₂SO₄ fails this test because its second ionization is substantial. |
| **Both ions react** (NH₄CN) | Compare $K_a$(cation) with $K_b$(anion) | The larger one sets the direction (CN⁻: $K_b = 1.6\times10^{-5}$ beats NH₄⁺: $K_a = 5.6\times10^{-10}$, so basic). Computing the number needs coupled equilibria, beyond this method. |
| **Temperature ≠ 25 °C** | $K_w$ and $K_a$ both change | Water's ionization is endothermic, so $K_w$ rises with temperature and neutral pH falls below 7 when hot. |

**Water competing, worked once.** For $1.0\times10^{-7}$ M HCl the naive answer is pH 7, but the solution is clearly not basic. Every H₃O⁺ comes from HCl or from water, and water makes one H₃O⁺ for each OH⁻, so $[\mathrm{H_3O^+}] = 1.0\times10^{-7} + \dfrac{10^{-14}}{[\mathrm{H_3O^+}]}$. This rearranges to $[\mathrm{H_3O^+}]^2 - 10^{-7}[\mathrm{H_3O^+}] - 10^{-14} = 0$, which gives $1.62\times10^{-7}$ M and pH 6.79. The same bookkeeping for $10^{-4}$ M of an acid with $K_a = 10^{-10}$ gives $[\mathrm{H_3O^+}]^2 = K_a c + K_w = 2\times10^{-14}$ and pH ≈ 6.85, whereas the plain shortcut would say pH 7.00, which is wrong.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A 0.15 M solution of ammonia (NH₃, $K_b = 1.8\times10^{-5}$) is prepared.  
> (a) Write the dominant reaction, then compute the pH and the percent ionization.  
> (b) Check your approximations.  
> (c) The solution is diluted to 0.0015 M. Does percent ionization rise or fall? Justify with $Q$ versus $K$ and state the direction only.

> [!check]- Answer & Why  
> (a) NH₃ + H₂O ⇌ NH₄⁺ + OH⁻. The score $K_b c = 2.7\times10^{-6}$ beats water's $10^{-14}$. $x = \sqrt{1.8\times10^{-5}\times0.15} = 1.64\times10^{-3}$ M $= [\mathrm{OH^-}]$. Percent ionization is $x/0.15 = 1.1\%$. $\mathrm{pOH} = 2.78$, so $\mathrm{pH} = 11.22$.  
> (b) 1.1% is below 5%, and $x \gg 10^{-6}$, so water does not compete. Both checks pass.  
> (c) It rises. A 100-fold dilution takes $Q$ to $K_b/100$, which is below $K_b$, so the reaction shifts forward and more NH₃ ionizes. Percent ionization *rises*, and this follows the same rule as the acid case.  
> A common slip is using $-\log(0.15) = 0.82$ for the pH. That misreads a weak base as a strong acid.

> [!question] Transfer: an unfamiliar salt  
> Sodium cyanide, NaCN, is dissolved at 0.010 M. HCN is a very weak acid with $K_a = 6.2\times10^{-10}$.  
> (a) Without calculating, predict acidic, neutral, or basic, and say which ion acts.  
> (b) Compute the pH.  
> (c) NaCN comes from a "strong base plus weak acid." Explain in one sentence why a very weak parent acid yields a conjugate base strong enough to matter.

> [!check]- Answer & Why  
> (a) Basic. Na⁺ is a spectator (conjugate of the strong base NaOH), while CN⁻ is the conjugate base of a weak acid and accepts protons from water.  
> (b) $K_b = \dfrac{10^{-14}}{6.2\times10^{-10}} = 1.6\times10^{-5}$. The shortcut gives $x = \sqrt{1.6\times10^{-5}\times0.010} = 4.0\times10^{-4}$ M $= [\mathrm{OH^-}]$. The check $x/c_0 = 4.0\%$ passes just inside 5%, and the score $1.6\times10^{-7}$ is far above $K_w$. $\mathrm{pOH} = 3.40$, so $\mathrm{pH} = 10.60$.  
> (c) Because $K_a K_b = K_w$, a tiny $K_a$ forces a larger $K_b$. An acid that barely lets go of its proton means its conjugate base holds that proton tightly, which is why the cyanide solution is quite basic.

---

### Retention Anchors

**Decision triggers**

- **A salt appears:** split it into ions, then test each ion as spectator, acid, or base. Never write "neutral" before testing.
- **A weak acid or base appears:** pick the dominant equilibrium by strength score $K \times c$, then run one ICE table.
- **The word "diluted" appears:** expect pH to move less than for a strong acid, and percent ionization to *rise*.

**Invariants**

- $K_a K_b = K_w$ for every conjugate pair, so you only need one constant per pair.
- $x$ means "amount reacted per liter" and the percent test is $x/c_0$, never $x$ alone.
- At 25 °C, $\mathrm{pH} + \mathrm{pOH} = 14.00$, so a base needs the extra conversion from pOH.

**Error traps**

- Using $-\log c$ for a weak acid.
- Declaring every salt neutral.
- Using $K_a$ for an anion or $K_b$ for a cation, when you must derive the matching constant from $K_w$.
- Skipping the 5% check, or the water check for very dilute or very weak solutes.
- Believing percent ionization falls on dilution.
- Reading "equilibrium" as "equal amounts" or "big $K$" as "fast."

**Bridge.** This unit had one weak species reacting with water. The next unit asks what changes when both members of a conjugate pair are already in the beaker.
