## Titration Curves

### Advance Organizer

**Goal.** Given a new monoprotic acid or base (a particle that gives away or accepts exactly one proton) and a strong titrant, you will sketch the whole pH-versus-volume curve and compute its key points from moles and constants. You will also pick an indicator that signals the right moment.

**Words we will use, defined once:**

- **Titration:** adding a solution of known concentration (the **titrant**, dripped from a glass tube called a burette) to a measured sample (the **analyte**) in small portions, while tracking pH.
- **Equivalence point:** the moment when the moles of titrant added exactly match the moles that the balanced equation says the analyte can react with.
- **Half-equivalence point:** the moment when exactly half of that titrant volume has been added.
- **Indicator:** a dye added in a few drops that changes color at a particular pH.
- **Endpoint:** the moment you *see* the color change. This is a lab observation and is not automatically the same as the equivalence point.
- **mmol:** a thousandth of a mole. Since mL × mol/L = mmol, it keeps the arithmetic small.

**Quick refreshers.**

- *Buffers (ch07.it05):* a weak acid HA and its conjugate base A⁻ together resist pH change, and $\text{pH} = \text{p}K_a + \log\frac{[\text{A}^-]}{[\text{HA}]}$.
- *Concentration (ch00.it05):* moles = molarity × volume in liters. Moles are what get added and used up, and molarity only matters once you divide by the *total* volume.

**When this applies.** Use it for a strong acid or strong base titrant, a monoprotic analyte, and a fast reaction. **Defaults stated here:** 25 °C, $K_w = 1.0\times10^{-14}$, volumes simply add, and "steep region" means the pH range within ±0.1% of the equivalence volume.

**Concepts introduced:** equivalence and half-equivalence points, choosing the method by titration region, and indicator selection.

---

> [!question] Entry Prediction  
> Two flasks each hold 25.00 mL of a 0.100 M acid: one is hydrochloric acid (strong), the other is acetic acid (weak, $K_a = 1.8\times10^{-5}$). Both are titrated with 0.100 M NaOH.
>
> (a) Which flask needs more NaOH to reach its equivalence point?  
> (b) What is the pH at each equivalence point? (Use only your gut and what you know, no calculation.)

> [!check]- Answer & Why  
> **(a) Neither.** Both need exactly 25.00 mL. Each flask holds 2.500 mmol of acid, and each acid reacts 1:1 with OH⁻. Equivalence is a *mole-counting* statement, so acid strength does not enter. The weak acid is only about 1.3% ionized at the start, but base keeps pulling protons off the remaining HA, and the ionization equilibrium keeps refilling until all 2.500 mmol is gone.
>
> **(b) HCl: pH 7.00. Acetic acid: pH 8.72.** HCl ends as Na⁺ and Cl⁻, which do not react with water, so the solution is neutral. Acetic acid ends as acetate, A⁻, a *weak base*, which pulls a little H⁺ off water and leaves extra OH⁻. The equivalence point is therefore not "always pH 7."

---

### Conceptual Why + Worked Example

#### Why the steps work: stoichiometry first, then one equilibrium

Each drop of OH⁻ sets off the reaction

$$
\text{HA} + \text{OH}^- \rightarrow \text{A}^- + \text{H}_2\text{O}
$$

Add the two familiar equilibria $\text{HA} + \text{H}_2\text{O} \rightleftharpoons \text{H}_3\text{O}^+ + \text{A}^-$ (constant $K_a$) and $\text{H}_3\text{O}^+ + \text{OH}^- \rightleftharpoons 2\,\text{H}_2\text{O}$ (constant $1/K_w$). The constant of the sum is the product of the constants:

$$
K = \frac{K_a}{K_w} = \frac{1.8\times10^{-5}}{1.0\times10^{-14}} = 1.8\times10^{9}
$$

That is enormous, so we treat the reaction as going to completion. The *limiting reactant* is used up completely, and what is left is read off a mole ledger. Only then do we ask which single equilibrium governs the pH.

**Thermodynamic versus kinetic control.** $\Delta G^\circ = -RT\ln K = -(8.314)(298)(21.3) \approx -52.8\ \text{kJ/mol}$, so the reaction is strongly favored (thermodynamics). Proton transfers between water-based particles also have almost no energy barrier, so they finish faster than the solution can be stirred (kinetics). Because both hold, every point on a titration curve is a true equilibrium snapshot. That is **thermodynamic control**: the system reaches its lowest-G arrangement at each drop.

Favored does not mean fast, though. A mixture of hydrogen and oxygen gas at room temperature has a very negative $\Delta G$ yet can sit unchanged for years, because the barrier is high (metastable, **kinetic control**). A titration built on a reaction like that would give readings that lag behind the burette. This method assumes fast proton transfer.

**Term trap.** "Equivalence" is not "equilibrium." The flask is at equilibrium at *every* point, and even at equivalence it is dynamic. At equivalence, a little A⁻ keeps reacting with water to make HA and OH⁻ in equal amounts. Equivalence only says the mole counts matched.

#### Choosing the method by region

The titration splits into four regions. Compare moles of OH⁻ added ($n_{\text{OH}}$) with moles of acid originally present ($n_{\text{HA}}$):

```mermaid
flowchart TD
  A["Compute n_HA (acid moles) and n_OH (base moles added)"] --> B{"Compare n_OH with n_HA"}
  B -->|"n_OH = 0"| C["Only HA in water: Ka ICE table, small-x shortcut"]
  B -->|"n_OH between 0 and n_HA"| D["HA and A- both present, so a buffer: Henderson-Hasselbalch using MOLES"]
  B -->|"n_OH = n_HA"| E["Only A- left: Kb = Kw/Ka ICE table, using TOTAL volume"]
  B -->|"n_OH beyond n_HA"| F["Leftover OH- swamps everything: pOH from excess moles / total volume"]
  D --> G["Special case n_OH = n_HA / 2: ratio is 1, so pH = pKa"]
```

**Old ideas returning (spiral links):**

| Region | Limiting reactant (ch00.it03) | Earlier topic reused |
| --- | --- | --- |
| Start | none yet | pH of a weak acid (ch07.it04) |
| Before equivalence | OH⁻ is limiting, so it is all consumed | Buffer (ch07.it05) |
| Equivalence | both used up together | pH of a basic salt (ch07.it04) |
| Beyond | HA is limiting, so OH⁻ is in excess | pH of a strong base (ch07.it04) |

---

#### Worked example: 25.00 mL of 0.100 M acetic acid + 0.100 M NaOH

Data: $K_a = 1.8\times10^{-5}$, so $\text{p}K_a = 4.74$ and $K_b(\text{acetate}) = K_w/K_a = 5.6\times10^{-10}$.

**Step 0: Count moles first.**  
$n_{\text{HA}} = 25.00\ \text{mL} \times 0.100\ \text{M} = 2.500\ \text{mmol}$.  
The 1:1 ratio means $V_{eq} = 2.500\ \text{mmol} \div 0.100\ \text{M} = 25.00\ \text{mL}$. *Why:* coefficients are mole ratios, so only moles and the 1:1 ratio matter here.

**Step 1: Start, V = 0 (weak acid alone).**  
$x = [\text{H}_3\text{O}^+] = \sqrt{K_a C} = \sqrt{(1.8\times10^{-5})(0.100)} = 1.34\times10^{-3}\ \text{M}$.  
The shortcut check passes, because 1.34% is under 5%. So pH = 2.87. *Why:* only HA is present, so the HA ionization equilibrium is the only source of H₃O⁺.

**Step 2: V = 20.00 mL (buffer region).**  
OH⁻ added = 2.000 mmol, so HA left = 2.500 − 2.000 = 0.500 mmol and A⁻ formed = 2.000 mmol.  
$\text{pH} = 4.74 + \log\frac{2.000}{0.500} = 4.74 + 0.60 = 5.34$.  
*Why:* with both HA and A⁻ present, the ratio of moles is the ratio of concentrations. Both share one volume, so the volume cancels and you can use mmol directly.

**Step 3: V = 12.50 mL (half-equivalence).**  
HA = 1.250 mmol and A⁻ = 1.250 mmol. The ratio is 1 and $\log 1 = 0$, so **pH = pKa = 4.74**. *Why:* this is the cleanest way to read a pKa off an experimental curve.

**Step 4: V = 25.00 mL (equivalence).**  
Only A⁻ remains: 2.500 mmol in 50.00 mL, which is 0.0500 M.  
$x = [\text{OH}^-] = \sqrt{K_b C} = \sqrt{(5.6\times10^{-10})(0.0500)} = 5.3\times10^{-6}\ \text{M}$.  
pOH = 5.28, so **pH = 8.72**.  
*Why:* A⁻ is a weak base, and the total volume doubled (25 + 25), which halves the concentration. At this point $[\text{HA}] = [\text{OH}^-] = x$, which is the dynamic equilibrium noted above.

**Step 5: V = 30.00 mL (beyond equivalence).**  
Excess OH⁻ = 3.000 − 2.500 = 0.500 mmol in 55.00 mL, which is $9.09\times10^{-3}$ M.  
pOH = 2.04, so pH = 11.96.  
*Why:* the A⁻ contributes only about $10^{-6}$ M of OH⁻, which is negligible next to $10^{-3}$ M, so leftover strong base decides the pH.

| V (mL) | OH⁻ added (mmol) | HA left (mmol) | A⁻ (mmol) | Region | pH |
| --- | --- | --- | --- | --- | --- |
| 0.00 | 0 | 2.500 | 0 | start | 2.87 |
| 5.00 | 0.500 | 2.000 | 0.500 | buffer | 4.14 |
| 12.50 | 1.250 | 1.250 | 1.250 | half-equivalence | 4.74 |
| 20.00 | 2.000 | 0.500 | 2.000 | buffer | 5.34 |
| 25.00 | 2.500 | ≈0 | 2.500 | equivalence | 8.72 |
| 30.00 | 3.000 | 0 (OH⁻ excess 0.500) | 2.500 | beyond | 11.96 |

(svg_diagram) The curve below shows these points plotted. Notice the near-vertical jump around 25 mL and where the two key points sit.

<svg viewBox="0 0 500 340" width="100%" role="img" aria-label="Titration curve of acetic acid with NaOH, showing half-equivalence at pH 4.74, equivalence at pH 8.72, and indicator transition bands">  
<title>(svg_diagram) pH versus mL NaOH: 25.00 mL of 0.100 M acetic acid titrated with 0.100 M NaOH</title>  
<rect x="60" y="100" width="400" height="36" fill="currentColor" opacity="0.12" />  
<rect x="60" y="212" width="400" height="26" fill="currentColor" opacity="0.12" />  
<line x1="60" y1="300" x2="460" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="20" x2="60" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="160" x2="460" y2="160" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.6" />  
<polyline points="60,242.6 100,217.2 160,205.2 220,193.2 252,177.6 259.8,145.2 260,125.6 260.2,106 268,74.2 300,60.8 380,52.8 460,49.6" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="160" cy="205.2" r="4.5" fill="currentColor" />  
<circle cx="260" cy="125.6" r="4.5" fill="currentColor" />  
<g font-family="sans-serif" font-size="11" fill="currentColor">  
<text x="52" y="304" text-anchor="end">0</text>  
<text x="52" y="164" text-anchor="end">7</text>  
<text x="52" y="24" text-anchor="end">14</text>  
<text x="60" y="316" text-anchor="middle">0</text>  
<text x="160" y="316" text-anchor="middle">12.5</text>  
<text x="260" y="316" text-anchor="middle">25</text>  
<text x="460" y="316" text-anchor="middle">50</text>  
<text x="260" y="334" text-anchor="middle">mL NaOH added</text>  
<text transform="rotate(-90 14 160)" x="14" y="160" text-anchor="middle">pH</text>  
<text x="66" y="156">neutral (pH 7)</text>  
<text x="170" y="252">half-equivalence: 12.50 mL, pH 4.74 = pKa</text>  
<text x="252" y="121" text-anchor="end">equivalence: 25.00 mL, pH 8.72</text>  
<text x="456" y="121" text-anchor="end">phenolphthalein 8.2–10.0</text>  
<text x="456" y="229" text-anchor="end">methyl orange 3.1–4.4</text>  
</g>  
</svg>

---

### Indicator Selection

#### How an indicator works

An indicator is a weak acid dye, HIn, whose acid form and base form (In⁻) have different colors. Its own buffer equation says $\frac{[\text{In}^-]}{[\text{HIn}]} = 10^{\,\text{pH}-\text{p}K_{In}}$. When the ratio is below about 1/10, you see the acid color. When it is above about 10, you see the base color. In between, you see a blend. That is why every indicator has a **transition range** of roughly 2 pH units around its $\text{p}K_{In}$. Only a few drops are added, so the dye consumes a negligible amount of titrant.

**The rule:** the indicator's transition range must fall *inside the steep region*, so that one drop moves the solution from one color to the other.

For our curve, the steep region lies between $V = 24.975$ mL (0.1% short) and $V = 25.025$ mL (0.1% over):

- At 24.975 mL: $\text{pH} = 4.74 + \log\frac{2.4975}{0.0025} = 7.74$.
- At 25.025 mL: excess OH⁻ = 0.0025 mmol in 50.025 mL, which gives $5.0\times10^{-5}$ M, so pOH = 4.30 and pH = 9.70.

So the steep region is about **pH 7.7 to 9.7**.

| Indicator | Transition range | Where it changes on this curve | Verdict |
| --- | --- | --- | --- |
| Methyl orange | 3.1–4.4 | completes by roughly 8 mL, about one-third of the way | fails badly |
| Bromothymol blue | 6.0–7.6 | fades gradually from about 23.7 to 25.0 mL, ending just before the jump | marginal (about 1% error) |
| Phenolphthalein | 8.2–10.0 | begins near 24.99 mL, fully pink by about 25.05 mL | good fit |

Indicator ranges vary slightly between reference tables, so treat them as approximate.

**Contrast with HCl + NaOH (same concentrations).** Its steep region runs about pH 4.3 to 9.7. Bromothymol blue and phenolphthalein both fit, and methyl orange nearly fits. The weak-acid curve is therefore *pickier* about indicators, because its jump is shorter and sits higher.

---

### Faded Example

Titrate **50.00 mL of 0.100 M formic acid** ($K_a = 1.8\times10^{-4}$, $\text{p}K_a = 3.74$) with **0.250 M NaOH**.

**Step 0 (done for you).** $n_{\text{HA}} = 50.00 \times 0.100 = 5.000$ mmol, and $V_{eq} = 5.000 \div 0.250 = 20.00$ mL.

**Step 1 (partly done).** Half-equivalence needs half the base, so $V = \underline{\ \ ?\ \ }$ mL. At that point the ratio $[\text{A}^-]/[\text{HA}]$ is $\underline{\ \ ?\ \ }$, so $\text{pH} = \underline{\ \ ?\ \ }$.

> [!question]  
> Complete the remaining steps on paper:  
> (a) Step 1 above.  
> (b) pH after 15.00 mL of NaOH (which region is this? which tool?).  
> (c) pH at equivalence (what is in the flask? what is the total volume? which constant?).  
> (d) Is bromothymol blue (6.0–7.6) or phenolphthalein (8.2–10.0) the better indicator?

> [!check]- Answer & Why  
> **(a)** $V = 10.00$ mL, the ratio is 1, and pH = pKa = **3.74**.
>
> **(b)** This is the buffer region. OH⁻ added = 15.00 × 0.250 = 3.750 mmol, so HA left = 1.250 mmol and A⁻ = 3.750 mmol. $\text{pH} = 3.74 + \log 3 = 3.74 + 0.48 = \mathbf{4.22}$. Moles go directly into the ratio because the volume cancels.
>
> **(c)** Only formate remains: 5.000 mmol in 50.00 + 20.00 = 70.00 mL, which is 0.0714 M. $K_b = 10^{-14}/1.8\times10^{-4} = 5.6\times10^{-11}$. $x = \sqrt{(5.6\times10^{-11})(0.0714)} = 2.0\times10^{-6}$ M. pOH = 5.70, so pH = **8.30**. Using $K_a$ here would be wrong, because the species present is a base.
>
> **(d)** Phenolphthalein. The equivalence pH is 8.30, and the steep region is roughly pH 6.7 to 9.7, since 24.975-style logic gives $3.74 + 3 = 6.74$ on the low side. Phenolphthalein's range (8.2–10.0) sits inside the jump. Bromothymol blue (6.0–7.6) starts and mostly finishes below it, so it changes early and gradually.

---

### Boundary Conditions & Failure Modes

- **Polyprotic acids** (acids that can give away more than one proton) have several equivalence points and are out of scope here. Each region's method repeats, but the bookkeeping is larger.
- **Very weak acids or very dilute solutions.** If pKa is near 10 or higher, or concentrations are around $10^{-4}$ M, water's own autoionization competes and the steep region shrinks. No indicator then gives a sharp endpoint.
- **Weak acid titrated with weak base** gives no sharp jump, and the Henderson–Hasselbalch step loses reliability. Use a strong titrant.
- **The small-x shortcut can fail.** Always check that $x$ is under 5% of the starting concentration.
- **Henderson–Hasselbalch near equivalence.** Within a few hundredths of a mL of equivalence, hydrolysis of A⁻ adds HA of its own, so the mole ratio is slightly off. Use the $K_b$ treatment at exactly equivalence.
- **Neutral pH depends on temperature.** "Neutral" means $[\text{H}_3\text{O}^+] = [\text{OH}^-]$. That is pH 7.00 only at 25 °C, because $K_w$ changes with T.
- **Kinetic control breaks the method.** If the titrant reacts slowly, the pH or color lags behind the burette and you overshoot. Proton transfer is fast, so ordinary acid-base titrations are safe.
- **Endpoint versus equivalence.** They match only if the indicator's range sits inside the steep region.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** You titrate **20.00 mL of 0.100 M benzoic acid** ($K_a = 6.3\times10^{-5}$, $\text{p}K_a = 4.20$) with **0.0800 M NaOH**.  
> (a) Find the equivalence volume.  
> (b) Find the pH after 10.00 mL of NaOH.  
> (c) Find the pH at equivalence.  
> (d) Choose the best of methyl orange (3.1–4.4), bromothymol blue (6.0–7.6), and phenolphthalein (8.2–10.0). Justify it with the steep region.

> [!check]- Answer & Why  
> **(a)** $n_{\text{HA}} = 2.000$ mmol, so $V_{eq} = 2.000 \div 0.0800 = \mathbf{25.00}$ mL. The acid strength is irrelevant to this count.
>
> **(b)** OH⁻ added = 0.800 mmol, so HA = 1.200 mmol and A⁻ = 0.800 mmol. $\text{pH} = 4.20 + \log(0.800/1.200) = 4.20 - 0.18 = \mathbf{4.02}$. This is the buffer region, and moles go directly into the ratio.
>
> **(c)** A⁻ = 2.000 mmol in 45.00 mL, which is 0.0444 M. $K_b = 10^{-14}/6.3\times10^{-5} = 1.6\times10^{-10}$. $x = \sqrt{(1.6\times10^{-10})(0.0444)} = 2.7\times10^{-6}$ M. pOH = 5.58, so pH = **8.42**. It is above 7 because the solution contains a weak base.
>
> **(d)** **Phenolphthalein.** The steep region runs from $4.20 + 3 = 7.20$ at 0.1% short to about 9.65 at 0.1% over (excess OH⁻ is 0.0020 mmol in 45.025 mL, so pOH = 4.35 and pH = 9.65). Phenolphthalein's range starts at 8.2, well inside the jump. Bromothymol blue sits mostly below pH 7.6 and changes too gradually, and methyl orange changes in the buffer region long before equivalence.

> [!question]  
> **Novel case (a base this time).** 25.00 mL of 0.100 M ammonia, NH₃ ($K_b = 1.8\times10^{-5}$), is titrated with 0.100 M HCl. The reaction is $\text{NH}_3 + \text{H}_3\text{O}^+ \rightarrow \text{NH}_4^+ + \text{H}_2\text{O}$.  
> (a) Predict *without calculating* whether the equivalence pH is above, at, or below 7, and why.  
> (b) Find the pH at half-equivalence and at equivalence.  
> (c) Pick an indicator from methyl red (4.4–6.2) and phenolphthalein (8.2–10.0).

> [!check]- Answer & Why  
> **(a) Below 7.** At equivalence only NH₄⁺ remains, which is a weak acid (the conjugate partner of a weak base), so it pushes H₃O⁺ up. The equivalence point is not always at 7 for weak-base titrations either.
>
> **(b)** The volume of HCl needed is 25.00 mL, because 2.500 mmol of NH₃ reacts 1:1. At half-equivalence, $[\text{NH}_3] = [\text{NH}_4^+]$, so $\text{pH} = \text{p}K_a(\text{NH}_4^+) = 14.00 - 4.74 = \mathbf{9.26}$. At equivalence, NH₄⁺ = 2.500 mmol in 50.00 mL, which is 0.0500 M. $K_a = K_w/K_b = 5.6\times10^{-10}$. $x = \sqrt{(5.6\times10^{-10})(0.0500)} = 5.3\times10^{-6}$ M, so pH = **5.28**.
>
> **(c) Methyl red.** The steep region runs from about pH 6.3 (0.1% short: $9.26 - 3$) to about 4.3 (0.1% over: excess H₃O⁺ of $5.0\times10^{-5}$ M). Methyl red's 4.4–6.2 range sits inside it. Phenolphthalein would turn color near the very start of the titration (the starting NH₃ solution is already around pH 11), so it signals nothing useful.

---

### Retention Anchors

**Decision triggers**

- Always compute $n_{\text{acid}}$ and $n_{\text{OH}}$ (or the base equivalents) in mmol first. Then compare them: zero, between, equal, or beyond.
- Each region has one tool: $K_a$ at the start, Henderson–Hasselbalch before equivalence, $K_b$ of the conjugate base at equivalence, excess strong base after.
- To choose an indicator, compute the steep region (±0.1% of $V_{eq}$) and check that the indicator's range falls inside it.

**Invariants**

- $V_{eq} = n_{\text{analyte}} \div M_{\text{titrant}}$ for a 1:1 reaction, whatever the acid strength.
- At half-equivalence, $\text{pH} = \text{p}K_a$.
- The equivalence-point pH is set by the conjugate species left over. A weak acid gives above 7, a weak base gives below 7, and strong with strong gives 7.00 at 25 °C.
- Every point on the curve is an equilibrium snapshot, because proton transfer is fast (thermodynamic control).

**Common error traps**

- Assuming equivalence means pH 7, or that a weak acid needs fewer moles of base.
- Dividing by the starting volume instead of the *total* volume after the flask has been diluted.
- Using $K_a$ of the acid at equivalence instead of $K_b$ of its conjugate base.
- Choosing an indicator by its color or by "closest to 7" instead of by the steep region.
- Mixing up "equivalence" (mole match) with "equilibrium" (a state the flask is always in) and with "endpoint" (the color you see).
