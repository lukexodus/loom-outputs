## Buffers

### Advance Organizer

**Where you are:** Chapter 7 gave you pH as a negative log and showed that strong acids ionize essentially completely while weak acids settle into an equilibrium set by $K_a$. This unit asks a practical question: how can a solution *defend* its pH when acid or base leaks in?

**Three refreshers you will reuse:**

- *pH of acid, base, and salt solutions:* find the dominant equilibrium, then solve for $[\mathrm{H_3O^+}]$.
- *Le Châtelier as Q versus K:* a disturbance changes $Q$ while $K$ stays fixed, and the reaction shifts until $Q = K$ again.
- *Limiting reactants:* coefficients are mole ratios, and the reactant that runs out sets how much reacts.

**The problem:** Pure water has no defense. Add 0.010 mol of HCl to 1.0 L of water and the pH falls from 7.00 to 2.00. Blood, cell cultures, and enzyme experiments need a pH that barely moves. A **buffer** is a solution engineered to do that, and this unit covers how to predict its pH and how to design one.

> [!question] Entry Prediction  
> Beaker 1 holds 1.0 L of pure water (pH 7.00). Beaker 2 holds 1.0 L containing 0.10 mol acetic acid ($\mathrm{CH_3COOH}$, $K_a = 1.8\times10^{-5}$) and 0.10 mol sodium acetate (which supplies $\mathrm{CH_3COO^-}$). Beaker 2 starts at pH 4.74. You add 0.010 mol HCl to each. Predict the pH change in Beaker 2:  
> (A) about −2 units, like water, (B) less than −0.2 units, (C) exactly zero.

> [!check]- Answer & Why  
> **(B).** The pH drops only from 4.74 to about 4.65, a change of −0.09. It is not zero, because some acetate is consumed and the ratio of acid to base partner shifts. It is not −2, because Beaker 2 contains a large supply of acetate ions that catch the added protons. Beaker 1 has nothing to catch them, so they stay as free $\mathrm{H_3O^+}$. The sections below build the exact arithmetic.

### Concrete-to-Abstract Model

**Concrete case.** Beaker 2 contains two particle types that work as a team:

| Particle | Role | Who it is |
| --- | --- | --- |
| $\mathrm{CH_3COOH}$ (call it HA) | **Proton reservoir**: donates a proton if base arrives | weak acid |
| $\mathrm{CH_3COO^-}$ (call it A⁻) | **Proton catcher**: accepts a proton if acid arrives | its conjugate base |

A **conjugate pair** is an acid and the base left after it donates a proton. A **buffer** is a solution containing a *weak* conjugate pair with both partners present in ample amounts.

**Why you need both partners.** Acetic acid alone ionizes only slightly. At 0.10 M it makes about $\sqrt{(1.8\times10^{-5})(0.10)} = 1.3\times10^{-3}$ M acetate, which is far too little to catch much acid. Adding the sodium acetate supplies the catcher.

**Why the defense is nearly complete.** Each partner reacts with an invader in a reaction that runs almost to completion:

| Invader | Reaction | K for this reaction | How K is built |
| --- | --- | --- | --- |
| Strong acid | $\mathrm{A^- + H_3O^+ \rightarrow HA + H_2O}$ | $1/K_a = 5.6\times10^{4}$ | reverse of the $K_a$ equation |
| Strong base | $\mathrm{HA + OH^- \rightarrow A^- + H_2O}$ | $K_a/K_w = 1.8\times10^{9}$ | $K_a$ equation plus the reverse of water autoionization (multiply the K values) |

Both $K$ values are enormous, so the first step of any buffer problem is **stoichiometry, exactly like a limiting-reactant problem.** The invader is used up, and one partner converts into the other. Then a new equilibrium is established with the new amounts.

**Le Châtelier view of the same event.** Adding $\mathrm{H_3O^+}$ to $\mathrm{HA + H_2O \rightleftharpoons H_3O^+ + A^-}$ makes $Q > K_a$. The reaction shifts left, converting A⁻ into HA and removing most of the added $\mathrm{H_3O^+}$. Stoichiometry gives the amounts, and equilibrium gives the final pH.

### The Two-Stage Procedure

```mermaid
flowchart TD
    A["Strong acid or base added"] --> B{"Which partner can react with it?"}
    B -->|"strong acid"| C["Stage 1 stoichiometry: A- + H3O+ gives HA<br/>A- decreases, HA increases"]
    B -->|"strong base"| D["Stage 1 stoichiometry: HA + OH- gives A-<br/>HA decreases, A- increases"]
    C --> E["Stage 2 equilibrium: new amounts of HA and A-<br/>re-establish Ka"]
    D --> E
    E --> F["pH = pKa + log of A- over HA"]
    C --> G{"Did the invader exceed the partner available?"}
    D --> G
    G -->|"yes"| H["Partner is gone: buffer has failed.<br/>Solve as plain weak acid, weak base, or excess strong species"]
    G -->|"no"| E
```

### The Henderson–Hasselbalch Equation

Start from the $K_a$ expression and rearrange for $[\mathrm{H_3O^+}]$:

$$
K_a = \frac{[\mathrm{H_3O^+}][\mathrm{A^-}]}{[\mathrm{HA}]} \quad\Rightarrow\quad [\mathrm{H_3O^+}] = K_a\,\frac{[\mathrm{HA}]}{[\mathrm{A^-}]}
$$

Take $-\log_{10}$ of both sides. The log of a product is a sum, and flipping a fraction flips the sign of its log:

$$
\boxed{\mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[\mathrm{A^-}]}{[\mathrm{HA}]}}
$$

This is the **Henderson–Hasselbalch equation**. It is $K_a$ rewritten, not a new law. Two consequences:

1. **Only the ratio matters.** Both partners sit in the same volume, so the volume cancels and you can use *moles* directly: $\log(\text{mol A}^-/\text{mol HA})$.
2. **The ratio sets the pH relative to pKa.**

| $[\mathrm{A^-}]/[\mathrm{HA}]$ | $\log$ ratio | pH |
| --- | --- | --- |
| 0.1 | −1 | $\mathrm{p}K_a - 1$ |
| 1 | 0 | $\mathrm{p}K_a$ |
| 10 | +1 | $\mathrm{p}K_a + 1$ |

> **Equilibrium misconception check:** "At equilibrium the amounts are equal" is false. Equilibrium means forward and reverse *rates* match. At a ratio of 1, the pH happens to equal pKa, but a buffer at ratio 3 or 0.4 is just as much at equilibrium.

### Capacity and Range

These are two different questions about a buffer.

- **Buffer capacity** is *how much* strong acid or base the buffer can absorb before failing. Added acid can use up at most the moles of A⁻. Added base can use up at most the moles of HA. More moles of partners means more capacity.
- **Buffer range** is *where* the buffer works well. Beyond a 10:1 ratio, one partner is under 10% of the mixture, so that direction has almost no capacity left. The useful window is therefore **pH ≈ pKa ± 1**.

**Same pH, different capacity.** Buffer X is 0.10 mol HA + 0.10 mol A⁻ in 1.0 L, and buffer Y is 0.010 mol of each in 1.0 L. Both have pH = 4.74. Now add 0.010 mol HCl:

- Buffer X: A⁻ = 0.090 mol, HA = 0.110 mol, so pH = 4.65.
- Buffer Y: all 0.010 mol of A⁻ is used. There is only 0.020 mol HA left and no catcher. Solving as a weak acid, $x = \sqrt{(1.8\times10^{-5})(0.020)} = 6.0\times10^{-4}$, so pH = 3.22.

**Dilution:** diluting a buffer 10× leaves the ratio, and so the Henderson–Hasselbalch pH, unchanged, but the capacity drops 10×.

**Choosing a pair for a target pH:**

| Weak acid (HA) | Base partner (A⁻) | pKa |
| --- | --- | --- |
| HF | F⁻ | 3.17 |
| Formic acid | formate | 3.74 |
| Acetic acid | acetate | 4.74 |
| Hypochlorous acid | OCl⁻ | 7.54 |
| Ammonium, $\mathrm{NH_4^+}$ | $\mathrm{NH_3}$ | 9.25 |

> **Why K alone is enough (kinetic versus thermodynamic control).** Proton transfers between O or N atoms have almost no barrier and are limited only by how fast particles meet. The buffer therefore reaches its lowest-Gibbs-energy state, set by $K_a$, essentially instantly. This is **thermodynamic control**. Compare $\mathrm{H_2 + O_2 \rightarrow H_2O}$ at room temperature: its $\Delta G$ is very negative, but the barrier is so high that nothing happens, a *kinetically* controlled, metastable mixture. Henderson–Hasselbalch assumes the fast-proton-transfer case, which holds for the pairs above.

### Worked → Faded Practice + Misconception Repair

**Worked example.** A 1.0 L buffer holds 0.20 mol $\mathrm{NH_4^+}$ and 0.30 mol $\mathrm{NH_3}$. Find the pH, then the pH after adding 0.050 mol NaOH. Assume the volume stays 1.0 L.

**Step 0: get pKa.** The table lists $\mathrm{NH_4^+}$ at pKa 9.25. You can also derive it: $K_b(\mathrm{NH_3}) = 1.8\times10^{-5}$ and $K_aK_b = K_w$ give $K_a = 5.6\times10^{-10}$, so pKa = 9.25. $\mathrm{NH_4^+}$ is the proton donor (HA) and $\mathrm{NH_3}$ is the catcher (A⁻).

**Step 1: initial pH.**

$$
\mathrm{pH} = 9.25 + \log\frac{0.30}{0.20} = 9.25 + 0.18 = 9.43
$$

**Step 2: stoichiometry first.** $\mathrm{OH^-}$ steals protons, and the only proton donor available is $\mathrm{NH_4^+}$. The reaction is $\mathrm{NH_4^+ + OH^- \rightarrow NH_3 + H_2O}$, with $K = K_a/K_w = 5.6\times10^{4}$, which is effectively complete. $\mathrm{OH^-}$ (0.050 mol) is the limiting reactant, so all of it is consumed:

|  | $\mathrm{NH_4^+}$ | $\mathrm{OH^-}$ | $\mathrm{NH_3}$ |
| --- | --- | --- | --- |
| Before (mol) | 0.20 | 0.050 | 0.30 |
| Change | −0.050 | −0.050 | +0.050 |
| After | 0.15 | ≈ 0 | 0.35 |

**Step 3: equilibrium second.** In the new mixture, $\mathrm{NH_4^+ + H_2O \rightleftharpoons NH_3 + H_3O^+}$ re-settles. The shift needed is about $[\mathrm{H_3O^+}] \approx 10^{-9.6}$ M, utterly negligible next to 0.15 mol, so the stoichiometric amounts serve as equilibrium amounts:

$$
\mathrm{pH} = 9.25 + \log\frac{0.35}{0.15} = 9.25 + 0.37 = 9.62
$$

**Step 4: sanity check.** Base was added, so the pH should rise, and it did, by 0.19. The same amount of NaOH in plain water would raise the pH from 7 to 13.

> [!question] Faded Step: you finish it  
> Same starting buffer (0.20 mol $\mathrm{NH_4^+}$, 0.30 mol $\mathrm{NH_3}$, 1.0 L). Now add **0.040 mol HCl**. (a) Which partner reacts, and what is the reaction? (b) What are the amounts afterward? (c) What is the pH?

> [!check]- Answer & Why  
> (a) The acid donates protons, so the proton *catcher* reacts: $\mathrm{NH_3 + H_3O^+ \rightarrow NH_4^+ + H_2O}$.  
> (b) $\mathrm{NH_3}$ = 0.30 − 0.040 = 0.26 mol. $\mathrm{NH_4^+}$ = 0.20 + 0.040 = 0.24 mol. The two partners always sum to 0.50 mol, because the reaction just converts one into the other.  
> (c) $\mathrm{pH} = 9.25 + \log(0.26/0.24) = 9.25 + 0.035 = 9.28$.  
> The pH fell about 0.14 from 9.43, as expected for added acid. The ratio moved toward 1, which is where pH = pKa.

**Misconception 1: "A buffer holds pH perfectly constant."** It only slows the change. Take the 0.10 mol HA / 0.10 mol A⁻ acetic buffer and add HCl in steps:

| mol HCl added | A⁻ left | HA now | pH |
| --- | --- | --- | --- |
| 0 | 0.100 | 0.100 | 4.74 |
| 0.010 | 0.090 | 0.110 | 4.65 |
| 0.050 | 0.050 | 0.150 | 4.26 |
| 0.080 | 0.020 | 0.180 | 3.79 |
| 0.090 | 0.010 | 0.190 | 3.46 |
| 0.100 | 0.000 | 0.200 | 2.72 |

The pH drifts at every step, and the drift speeds up as one partner runs out. At 0.100 mol the catcher is exhausted and the solution is just 0.20 M weak acid, with pH 2.72. This is the boundary condition: the model works while **both partners are ample** and fails once either is used up.

**Misconception 2: "Any acid mixed with any base makes a buffer."** What counts is what is left *after* the reaction between them:

| Mixture (1.0 L) | After stoichiometry | Buffer? |
| --- | --- | --- |
| 0.10 mol HCl + 0.10 mol NaOH | only water and salt | No: both consumed |
| 0.10 mol acetic acid + 0.10 mol NaOH | 0.10 mol A⁻, no HA | No: no reservoir for added base |
| 0.10 mol acetic acid + 0.05 mol NaOH | 0.05 mol HA + 0.05 mol A⁻ | **Yes**, pH = pKa = 4.74 |
| 0.10 mol HCl + 0.10 mol NaCl | $\mathrm{H_3O^+}$ and $\mathrm{Cl^-}$ | No: $\mathrm{Cl^-}$ is too weak a base to catch protons |

The rule: the pair must be **conjugate**, **weak**, and **both present in meaningful amounts after the reaction finishes**. Stoichiometry sometimes *creates* the pair, as in the third row.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Explain  
> In 2–3 sentences, explain why adding 0.010 mol NaOH to the acetic acid/acetate buffer (0.10 mol of each, 1.0 L) changes the pH much less than adding it to pure water. Include the reaction. Then say what happens to the buffer's protection as the NaOH added approaches 0.10 mol.

> [!check]- Answer & Why  
> The hydroxide reacts almost completely with the proton reservoir: $\mathrm{CH_3COOH + OH^- \rightarrow CH_3COO^- + H_2O}$ ($K = K_a/K_w \approx 10^9$). So the $\mathrm{OH^-}$ is converted into a little extra acetate and never accumulates as free base. The ratio moves only from 1.00 to 0.110/0.090 ≈ 1.22, which shifts the pH by $\log(1.22) = 0.09$. In water, the $\mathrm{OH^-}$ stays free and sets $[\mathrm{OH^-}] = 0.010$ M (pH 12).  
> As the added NaOH approaches 0.10 mol, HA is used up, the ratio blows up, and the pH starts to jump. Once HA is gone, there is no reservoir left and the buffer has failed.

> [!question] Exit Check 2: Calculate  
> A 1.0 L buffer contains 0.10 mol HF and 0.15 mol $\mathrm{F^-}$ (pKa 3.17, $K_a = 6.8\times10^{-4}$). Find (a) the starting pH, (b) the pH after adding 0.030 mol HCl, and (c) the pH after adding 0.15 mol HCl instead. Comment on (c).

> [!check]- Answer & Why  
> (a) $\mathrm{pH} = 3.17 + \log(0.15/0.10) = 3.17 + 0.18 = 3.35$.  
> (b) Stoichiometry first: HCl reacts with $\mathrm{F^-}$. $\mathrm{F^-}$ = 0.12 mol and HF = 0.13 mol. $\mathrm{pH} = 3.17 + \log(0.12/0.13) = 3.14$. The pH moved only 0.21.  
> (c) 0.15 mol HCl uses up exactly all 0.15 mol $\mathrm{F^-}$, leaving 0.25 mol HF and no catcher. Henderson–Hasselbalch no longer applies, so solve the weak-acid equilibrium: $x^2/(0.25 - x) = 6.8\times10^{-4}$. The small-x shortcut is marginal here (x/0.25 ≈ 5%), so refine by successive approximation, giving $x \approx 0.0127$ M and pH ≈ 1.90. The 0.15 mol of acid cost about 1.45 pH units, with almost all of that drop in the last stretch before the catcher ran out.

> [!question] Exit Check 3: Design  
> Design 1.0 L of a buffer with pH 7.30 and 0.200 mol total partners, using the table. Choose the pair, find the ratio, and give the moles of each partner. Why is your pair better than acetic acid/acetate?

> [!check]- Answer & Why  
> Pick the pKa closest to 7.30: **hypochlorous acid/OCl⁻** (pKa 7.54, only 0.24 away).  
> Ratio: $[\mathrm{OCl^-}]/[\mathrm{HOCl}] = 10^{7.30 - 7.54} = 10^{-0.24} = 0.575$.  
> With total 0.200 mol: $n_{\mathrm{HOCl}} = 0.200/1.575 = 0.127$ mol and $n_{\mathrm{OCl^-}} = 0.073$ mol. Check: $7.54 + \log(0.073/0.127) = 7.30$. ✓  
> Acetic acid (pKa 4.74) is 2.56 units away, which means a ratio of about 0.003. Almost no acetic acid would remain as the catcher for added acid, so the buffer would have almost no capacity and sit far outside the pKa ± 1 window. Staying within ±1 of pKa keeps both partners ample.  
> This approach would also fail if the design needed to hold up against a huge amount of added acid or base, since 0.200 mol total sets the capacity ceiling.

### Retention Anchors

**Core primitives**

- A buffer is a *weak conjugate pair* with both partners ample: HA donates protons and A⁻ catches them.
- $\mathrm{pH} = \mathrm{p}K_a + \log\dfrac{[\mathrm{A^-}]}{[\mathrm{HA}]}$, which is $K_a$ rearranged. In a single volume you can use moles.
- Procedure: **stoichiometry first, then equilibrium.**
- Capacity is *how much* the buffer can absorb (set by moles of partners). Range is *where* it works (pKa ± 1).

**Causal edges**

- Strong acid or base → reacts almost completely with one partner (large $K$) → ratio changes slightly → pH changes slightly.
- Same events seen through Le Châtelier: $Q$ is pushed away from $K_a$ and the reaction shifts to restore it.
- Fast proton transfer → the system sits at the Gibbs-energy minimum at once → $K_a$ alone sets pH (thermodynamic control).
- Larger total moles of partners → larger capacity; dilution keeps the ratio (and pH) but lowers capacity.

**Boundary conditions**

- Works near pKa ± 1 with ample amounts of both partners.
- Fails when either partner is used up: solve as a plain weak acid or base instead.
- A buffer *resists* pH change but never holds it constant.
- Not every acid + base mixture is a buffer: check what remains after the reaction.
- Very dilute solutions (partner concentrations approaching $[\mathrm{H_3O^+}]$ itself) are outside this model.

The next unit tracks pH continuously as base is added to an acid drop by drop, and the buffer region you just met will appear as a flat stretch of that curve.
