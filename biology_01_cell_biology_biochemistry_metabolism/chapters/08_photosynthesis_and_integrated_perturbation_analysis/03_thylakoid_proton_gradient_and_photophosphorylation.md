## Thylakoid Proton Gradient and Photophosphorylation

### Advance Organizer

**Where this fits.** The last three units gave you the pieces. Light reactions (ch08.it02) pass electrons along the Z-scheme and move H⁺ into the thylakoid lumen (the sealed, fluid-filled interior of the thylakoid sacs). The proton-motive force Δp (ch07.it05) is a combined voltage-plus-pH form of stored energy that ATP synthase spends to make ATP. Secondary active transport (ch05.it06) showed that a gradient can be a currency spent on other work.

**The problem this unit solves.** The new word is **photophosphorylation**, meaning *making ATP from ADP and phosphate, powered by light through a gradient*. It is one more instance of chemiosmotic coupling, but the machinery is built differently from the mitochondrion's.

By the end you should be able to:

- compute Δp from a thylakoid pH difference;
- explain why the thylakoid's Δp is mostly *chemical* while the mitochondrion's is mostly *electrical*;
- say on which side of the membrane each reaction takes up or releases H⁺;
- predict what an uncoupler or a PSII inhibitor does to ATP, NADPH, and lumen pH.

The next unit (ch08.it04) covers what the stroma does with the ATP and NADPH made here.

---

> [!question] Entry Prediction  
> Thylakoids are isolated from a leaf and kept in the **dark** the whole time. They are soaked in a pH 4 acid bath until the lumen reaches pH 4. They are then rapidly moved into a pH 8 solution containing ADP and phosphate. No light and no electron transport occur. Do they make ATP? Commit to an answer and a reason before opening the key.
>
> > [!check]- Answer & Why  
> > **Yes, they make a burst of ATP in the dark.** This is the classic acid-to-base jump experiment (Jagendorf, 1966). ATP synthase does not read light. It reads a proton gradient. The soak leaves the lumen at pH 4 and the new outside at pH 8, so H⁺ pours out through ATP synthase and the enzyme makes ATP until the gradient runs down. Light is only the *usual* way to build the gradient.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — the acid jump as a reservoir

Think of a reservoir behind a dam, with a turbine in the dam wall. The turbine does not care whether rain, a pump, or a bucket brigade filled the reservoir. It only cares about the height difference. In the jump experiment we filled the "reservoir" (the lumen) with H⁺ by soaking, not by light, and the turbine (ATP synthase) still spun.

#### Step 2: Representational — the spatial map

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" role="img" aria-labelledby="t1" font-family="sans-serif" font-size="12">  
<title id="t1">(svg_diagram) Proton traffic across the thylakoid membrane: H+ released into the lumen, H+ taken from the stroma, and H+ returned through ATP synthase</title>  
<rect x="5" y="5" width="630" height="125" fill="`#fde8e4`" stroke="#999" />  
<rect x="5" y="130" width="630" height="40" fill="`#d8c7a0`" stroke="#999" />  
<rect x="5" y="170" width="630" height="205" fill="`#e3eefa`" stroke="#999" />  
<text x="15" y="22" fill="#222" font-weight="bold">LUMEN: H+ accumulates (pH about 5 in strong light)</text>  
<text x="15" y="366" fill="#222" font-weight="bold">STROMA: H+ is removed (pH about 8)</text>  
<rect x="30" y="118" width="100" height="64" rx="8" fill="`#7fb36b`" stroke="#333" />  
<text x="80" y="155" text-anchor="middle" fill="#111">PSII</text>  
<rect x="190" y="118" width="100" height="64" rx="8" fill="`#e0a458`" stroke="#333" />  
<text x="240" y="155" text-anchor="middle" fill="#111">b6f</text>  
<rect x="330" y="118" width="100" height="64" rx="8" fill="`#6fa8dc`" stroke="#333" />  
<text x="380" y="155" text-anchor="middle" fill="#111">PSI</text>  
<rect x="520" y="122" width="70" height="48" rx="6" fill="`#b39ddb`" stroke="#333" />  
<text x="555" y="150" text-anchor="middle" fill="#111">CF0</text>  
<circle cx="555" cy="205" r="30" fill="`#9575cd`" stroke="#333" />  
<text x="555" y="209" text-anchor="middle" fill="#111">CF1</text>  
<text x="440" y="154" font-size="11" fill="#222">membrane</text>  
<text x="30" y="78" fill="#222">2 H2O → O2 + 4 H+</text>  
<line x1="80" y1="116" x2="80" y2="90" stroke="`#b22222`" stroke-width="2" marker-end="url(#ah)" />  
<text x="190" y="58" fill="#222">b6f: 2 H+ into lumen per e−</text>  
<line x1="240" y1="116" x2="240" y2="70" stroke="`#b22222`" stroke-width="2" marker-end="url(#ah)" />  
<text x="295" y="105" font-size="11" fill="#222">plastocyanin carries e−</text>  
<text x="535" y="40" text-anchor="end" fill="#222">H+ returns, lumen → stroma</text>  
<line x1="555" y1="50" x2="555" y2="174" stroke="`#b22222`" stroke-width="2" marker-end="url(#ah)" />  
<line x1="80" y1="215" x2="80" y2="185" stroke="`#b22222`" stroke-width="2" marker-end="url(#ah)" />  
<text x="30" y="232" fill="#222">PQ + 2e− + 2H+ (from stroma) → PQH2</text>  
<text x="330" y="205" fill="#222">NADP+ + 2e− + H+ → NADPH</text>  
<text x="330" y="222" fill="#222">(net: removes 1 H+ from stroma)</text>  
<text x="555" y="262" text-anchor="middle" fill="#222">ADP + Pi → ATP</text>  
<text x="555" y="278" text-anchor="middle" fill="#222">made in the stroma</text>  
<text x="15" y="330" fill="#222">Net effect of light: lumen gains H+ (acidic), stroma loses H+ (alkaline).</text>  
<text x="15" y="348" fill="#222">ATP synthase lets H+ fall back down, and the CF1 head sits where ATP is used.</text>  
</svg>

| Event | Side that **gains** H⁺ | Side that **loses** H⁺ |
| --- | --- | --- |
| Water splitting at PSII | Lumen (+4 H⁺ per O₂) | — |
| Plastoquinone (PQ) reduction | — | Stroma (2 H⁺ per PQ) |
| Cytochrome b6f (via Q-cycle) | Lumen (2 H⁺ per electron) | — |
| NADP⁺ → NADPH | — | Stroma (net 1 H⁺) |
| ATP synthase turning | Stroma | Lumen |

#### Step 3: Abstract — the invariant rule

Use the two-term electrochemical potential from ch05.it03 (a chemical term plus an electrical term). For H⁺ leaving the lumen:

$$
\Delta p = \Delta\psi + \frac{2.303\,RT}{F}\,\Delta pH \;\approx\; \Delta\psi + 59\ \text{mV}\times\Delta pH
$$

Here $\Delta\psi$ is the voltage of the lumen relative to the stroma, and $\Delta pH = pH_{\text{stroma}} - pH_{\text{lumen}}$. The 59 mV comes from $2.303 \times 8.314 \times 298 / 96485 \approx 0.059$ V. Assumption used throughout: 25 °C. Both terms are positive when they push H⁺ out of the lumen.

> **Boundary:** the ratios below assume steady light. In fluctuating light, ΔpH rises and falls with the light, so the balance shifts.

---

### Worked Example 1: Δp and energy in a lit thylakoid

**Given:** lumen pH 5.0, stroma pH 8.0, $\Delta\psi = 10$ mV.

1. $\Delta pH = 8.0 - 5.0 = 3.0$. This is the maximum the target model allows.
2. Chemical term: $59 \times 3.0 = 177$ mV.
3. Total: $\Delta p = 10 + 177 = 187$ mV. The chemical term is about 95% of the total.
4. Energy per mole of H⁺ is $\Delta G = F\,\Delta p = 96.5 \times 0.187 \approx 18.0$ kJ/mol.
5. The chloroplast ATP synthase has a 14-subunit c-ring (measured in spinach, so it may differ in other species). It needs 14 H⁺ per 3 ATP, which is about 4.67 H⁺ per ATP.
6. Energy supplied per ATP is $4.67 \times 18.0 \approx 84$ kJ/mol.
7. A cell must pay about 50–60 kJ/mol to make ATP, so 84 > 55 and the synthase runs forward. The surplus is the margin that keeps it going.

### Worked Example 2: the mitochondrial contrast

**Given:** $\Delta\psi = 150$ mV, $\Delta pH = 0.7$ (matrix alkaline).

- Chemical term: $59 \times 0.7 \approx 41$ mV.
- $\Delta p = 150 + 41 = 191$ mV, about 79% electrical.
- Thylakoid and mitochondrion arrive at **almost the same total Δp** by different routes.

> [!question] Faded Example  
> A thylakoid has lumen pH 5.5, stroma pH 7.9, and $\Delta\psi = 10$ mV. Compute $\Delta p$ (mV). Then find the energy per mole H⁺ and the energy available per ATP (4.67 H⁺ per ATP). Decide whether ATP synthesis can proceed at a cost of about 55 kJ/mol.
>
> > [!check]- Answer & Why  
> > $\Delta pH = 7.9 - 5.5 = 2.4$. Chemical term: $59 \times 2.4 \approx 142$ mV. $\Delta p = 10 + 142 = 152$ mV. Energy per mole H⁺ is $96.5 \times 0.152 \approx 14.7$ kJ/mol. Per ATP: $4.67 \times 14.7 \approx 68.5$ kJ/mol. Since 68.5 > 55, synthesis can proceed, but the margin is smaller than in Example 1. This is why a weaker ΔpH (dimmer light) can limit ATP output.

---

### First-Principles Mechanism & Misconceptions

#### Why the thylakoid's Δp is mostly ΔpH

Every H⁺ pumped into the lumen carries one positive charge. If nothing else moved, the lumen would become positive and the growing voltage would resist further pumping. In the thylakoid, other ions move to cancel the charge. A **counter-ion** is an ion whose movement neutralizes the charge of the pumped ion. Mg²⁺ and K⁺ leave the lumen and Cl⁻ enters, through channels that the thylakoid membrane has. With the electrical term erased, the pumps keep working against only the concentration difference, and the stored energy sits in the pH difference. The lumen is also tiny, so few H⁺ change its pH a lot [Inference].

The mitochondrial inner membrane has almost no such leaks to ions, so its charge stays unneutralized. The voltage builds to about 150 mV and caps pumping, which keeps ΔpH small.

#### Why ATP appears in the stroma

ATP synthase is a rotary machine in both organelles, with H⁺ turning the membrane c-ring and a shaft forcing F1 through ATP-making shape changes (binding-change mechanism). **Rule: the F1 head faces the low-H⁺ compartment that H⁺ flows *into*.** In the chloroplast that compartment is the stroma, where the carbon reactions use ATP. In the mitochondrion it is the matrix. Stroma and matrix are topological equivalents, as are lumen and intermembrane space, because both organelles descend from bacteria that pumped protons *out* of their own cell.

#### Misconception 1: "ATP formation needs light itself"

> [!question] Predict  
> A learner who believes photons directly drive ATP synthase predicts no ATP in the dark. Which observation from the Entry Prediction refutes this?
>
> > [!check]- Answer & Why  
> > The acid-to-base jump makes ATP in total darkness. The enzyme obeys Δp, so any Δp, however made, can drive it. If light itself were required, no dark burst could occur.

**Repair:** light → electron flow → H⁺ pumped and released → Δp → ATP. Light is upstream of Δp, not of the synthase.

#### Misconception 2: "Chloroplast and mitochondrial ATP synthases work differently"

> [!question] Predict  
> Predict which features of the two enzymes are the *same* and which *differ*.
>
> > [!check]- Answer & Why  
> > **Same:** the rotary binding-change mechanism, and the rule that H⁺ flow turns the c-ring. **Differ:** (1) the dominant Δp term the enzyme sees (ΔpH versus Δψ); (2) c-ring size, about 14 subunits in spinach chloroplasts versus about 8 in mammalian mitochondria, so about 4.7 versus 2.7 H⁺ per ATP; (3) which named compartment the F1 head faces. Features (2) and (3) are details, not new physics.

**Repair:** the two enzymes are one design with different tuning. The chloroplast spends more H⁺ per ATP, and it can afford to because its Δp is comparable.

---

### Linear versus Cyclic Electron Flow

**Linear flow** (water → PSII → b6f → PSI → NADPH) is the default. Ledger per 4 electrons (2 H₂O split):

| Item | Count |
| --- | --- |
| NADPH made | 2 |
| H⁺ into lumen from water splitting | 4 |
| H⁺ into lumen at b6f (2 per electron × 4) | 8 |
| **Total H⁺ in** | **12** |
| ATP made (12 ÷ 4.67) | ≈ 2.57 |
| **ATP : NADPH** | ≈ 1.29 |

The stroma's sugar-making needs a ratio somewhat higher than this. The exact demand is derived next unit.

**Cyclic flow** reroutes electrons from the PSI side (ferredoxin) back into the plastoquinone pool and through b6f again. It makes no NADPH and no O₂, but b6f still pumps 2 H⁺ per electron. Adding $n$ cyclic electrons per 4 linear ones changes the ratio:

$$
\frac{\text{ATP}}{\text{NADPH}} = \frac{12 + 2n}{4.67 \times 2}
$$

The molecular routes for cyclic return are still being worked out [Unverified for full detail]. The ratio-tuning logic does not depend on them.

> [!question] Faded Example  
> Compute the ATP:NADPH ratio when $n = 2$ cyclic electrons are added to the 4 linear ones.
>
> > [!check]- Answer & Why  
> > $(12 + 2 \times 2) / 9.33 = 16 / 9.33 \approx 1.71$. Cyclic flow adds ATP without adding NADPH, so the ratio rises from 1.29. Turning cyclic flow up or down lets the chloroplast match its ATP supply to demand.

---

### Worked Example 3: Perturbation prediction (uncoupler)

An **uncoupler** is a molecule that carries H⁺ across the membrane, leaking Δp away. Add one (for example CCCP) to illuminated thylakoids that have NADP⁺ available.

1. Light and electron flow continue, since the uncoupler does not touch the photosystems.
2. H⁺ leak back to the stroma, so the **lumen pH rises** and ΔpH shrinks.
3. Δp falls, so the synthase has little drive: **ATP falls**.
4. In normal operation a very acidic lumen slows the plastoquinol step at b6f (photosynthetic control, like respiratory control). Relieving that brake makes electron flow *faster*, so **NADPH production rises**.

**Boundary:** in an intact chloroplast, downstream consumption eventually limits NADPH. That feedback is a later unit's topic.

> [!question] Faded Example  
> Now add a **PSII inhibitor** (such as DCMU, which blocks the passage of electrons from PSII to plastoquinone) to illuminated thylakoids. Predict the effects on O₂, lumen pH, ATP, and NADPH.
>
> > [!check]- Answer & Why  
> > PSII can no longer pass electrons or reset itself, so **water splitting stops and O₂ stops**. With no electrons arriving, b6f pumps essentially no H⁺ and the 4 H⁺ per O₂ release stops. Existing gradient leaks away through the synthase and the membrane, so **lumen pH rises**. ATP falls and NADPH falls (PSI is starved of electrons). Cyclic flow around PSI can still run at a reduced level, so ATP may not reach zero, but linear flow is gone.

---

### Contrasting Cases

|  | Case A: lit thylakoid | Case B: mitochondrion | Case C: dark acid-jump thylakoid | **Non-example**: lit thylakoid + uncoupler |
| --- | --- | --- | --- | --- |
| Source of Δp | Light-driven electron flow | NADH-driven electron flow | Artificial pH difference | Electron flow runs, but Δp is leaked away |
| Δψ | ≈ 10 mV | ≈ 150 mV | ≈ 0 | ≈ 0 |
| ΔpH | ≈ 3 (≈ 177 mV) | ≈ 0.7 (≈ 41 mV) | 4 (≈ 236 mV) | ≈ 0 |
| Δp | ≈ 187 mV | ≈ 191 mV | ≈ 236 mV | ≈ 0 |
| H⁺ per ATP | ≈ 4.7 | ≈ 2.7 | ≈ 4.7 | n/a |
| ATP made? | Yes | Yes | Yes (brief burst) | **No** |

The non-example has light and electron flow but no ATP. Case C has ATP but no light and no electron flow. Together they show that **Δp is the only thing ATP synthesis requires**.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> Trace one proton from water splitting to ATP. State the side of the membrane at each step and where the CF1 head sits.
>
> > [!check]- Answer & Why  
> > Water splitting at PSII releases the H⁺ into the **lumen**. Electron flow through b6f pumps more H⁺ into the lumen. The proton then flows **down its gradient, lumen → stroma**, through the CF0 channel and c-ring. The CF1 head faces the **stroma**, so ATP is made there, where the carbon reactions use it. The route works because the CF1 head sits on the *low-H⁺* side, the compartment that H⁺ flows into.

> [!question] Discrimination  
> Two membranes have these measurements. System X: $\Delta\psi = 140$ mV, $\Delta pH = 0.8$. System Y: $\Delta\psi = 15$ mV, $\Delta pH = 2.8$. Compute each Δp, state which term dominates, and say which is more likely thylakoid and which mitochondrial.
>
> > [!check]- Answer & Why  
> > X: $140 + 59 \times 0.8 = 140 + 47 = 187$ mV, electrical term dominates, so **mitochondrion**. Y: $15 + 59 \times 2.8 = 15 + 165 = 180$ mV, chemical term dominates, so **thylakoid**. Totals are nearly equal, so the *composition*, not the size, identifies the membrane.

> [!question] Novel Transfer  
> Nigericin is a molecule that swaps K⁺ for H⁺ across a membrane, which collapses the ΔpH term but not the voltage. Predict which is hurt more in ATP production: a lit thylakoid or a mitochondrion, and give the numbers that justify your answer.
>
> > [!check]- Answer & Why  
> > The **thylakoid** is hurt far more. About 177 of its 187 mV (≈ 95%) is ΔpH, so removing it leaves only about 10 mV of Δp. The mitochondrion loses only about 41 of 191 mV, and the cell can compensate by raising Δψ somewhat [Inference]. Remember to apply the 59 mV-per-unit rule to each membrane's own ΔpH.

> [!question] Spiral Link (ch05.it03)  
> In ch05.it03 the driving force on an ion was $V - E_{ion}$. Take $V = \Delta\psi$ = lumen relative to stroma = +10 mV. Compute the Nernst potential $E_H$ for the ΔpH = 3 case in Worked Example 1, then compute $V - E_H$ and check it against Δp.
>
> > [!check]- Answer & Why  
> > $E_H = 59 \times (pH_{\text{lumen}} - pH_{\text{stroma}}) = 59 \times (5 - 8) = -177$ mV (the lumen would need to be 177 mV *negative* to hold the H⁺ in). Then $V - E_H = 10 - (-177) = 187$ mV. This equals Δp, since Δp is the driving force on H⁺ outward through ATP synthase. Both terms push H⁺ out of the lumen.

---

### Retention Anchors

**Primitives**

- $\Delta p \approx \Delta\psi + 59\ \text{mV}\times\Delta pH$ (25 °C), and energy per mole H⁺ is $F\,\Delta p$.
- Thylakoid: Δψ ≈ 10 mV, ΔpH up to about 3, so Δp ≈ 187 mV, mostly chemical. Mitochondrion: Δψ ≈ 150 mV, ΔpH ≈ 0.7, so Δp ≈ 191 mV, mostly electrical.
- Thylakoid synthase uses about 4.7 H⁺ per ATP; the mitochondrial one about 2.7.

**Causal edges**

- Water splitting and b6f put H⁺ into the lumen; PQ reduction and NADP⁺ reduction take H⁺ from the stroma.
- Counter-ion flow cancels Δψ → energy sits in ΔpH.
- H⁺ flows lumen → stroma through CF0 → the CF1 head (in the stroma) makes ATP.
- Linear flow gives ATP:NADPH ≈ 1.29; cyclic flow adds ATP only, raising the ratio.
- Uncoupler: lumen pH ↑, ATP ↓, electron flow ↑. PSII inhibitor: O₂ stops, lumen pH ↑, ATP ↓, NADPH ↓.

**Refuted misconceptions**

- ATP formation does not need light; it needs Δp (the dark acid jump proves it).
- The two ATP synthases are the same rotary machine; they differ in the dominant Δp term, c-ring size, and orientation.
