## Balancing with Half-Reactions

### Advance Organizer

**Goal.** Given the main reactants and products of a redox reaction in water, you will write an equation in which both atoms and charge are conserved.

**What you bring** (from [ch08.it01], [ch07.it01] and [ch00.it03]):

- **Oxidation numbers** are bookkeeping charges: a number going up means oxidation (electron loss), and a number going down means reduction (electron gain).
- **Proton transfer:** acids donate $H^+$ and bases accept it, and in this unit $H^+$ is shorthand for $H_3O^+$.
- **Balanced equations** conserve atoms and charge, and their coefficients are mole ratios.

**When this procedure applies.** Use it when electrons move between species in an **aqueous** (water-based) solution that is **acidic** (plenty of $H^+$) or **basic** (plenty of $OH^-$). This acidic or basic setting is called the **medium**. A **species** means any particular formula in the equation, such as $Fe^{2+}$, $H_2O$ or $MnO_4^-$.

> [!question] Entry Prediction  
> A copper wire sits in silver nitrate solution. Silver crystals grow on the wire and the solution slowly turns blue ($Cu^{2+}$). A student writes:
>
> $$
> Cu(s) + Ag^+(aq) \rightarrow Cu^{2+}(aq) + Ag(s)
> $$
>
> There is one Cu and one Ag on each side. Is the equation balanced? Commit to yes or no, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **No.** The total charge is $+1$ on the left and $+2$ on the right.
>
> Each Cu atom gives up **two** electrons, but each $Ag^+$ can accept only **one**. So one Cu must supply two silver ions:
>
> $$
> Cu(s) + 2Ag^+(aq) \rightarrow Cu^{2+}(aq) + 2Ag(s)
> $$
>
> Balancing atoms alone is not enough. Charge is a second, separate count.
>
> Nitrate, $NO_3^-$, is left out because it is a **spectator ion**: it is present but unchanged.

### Conceptual Why + Worked Example

#### Start concrete: split the copper reaction in two

A **half-reaction** is an equation that shows only the electron loss, or only the electron gain, with the electrons ($e^-$) written out.

| Half | Half-reaction | Charge check |
| --- | --- | --- |
| Oxidation (loss) | $Cu \rightarrow Cu^{2+} + 2e^-$ | $0 = (+2) + (-2)$ |
| Reduction (gain) | $Ag^+ + e^- \rightarrow Ag$ | $(+1) + (-1) = 0$ |

Electrons are neither created nor destroyed, and they do not build up loose in the water. Every electron lost must be gained. So you double the silver half, add the two halves, and the $2e^-$ on each side cancel.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 240" width="100%" role="img" aria-label="Electron matching (svg_diagram)" style="max-width:520px">  
<title>Electron matching (svg_diagram)</title>  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="currentColor">Electron matching (svg_diagram)</text>  
<circle cx="100" cy="115" r="34" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="100" y="120" text-anchor="middle" font-size="16" fill="currentColor">Cu</text>  
<circle cx="400" cy="70" r="28" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="400" y="75" text-anchor="middle" font-size="16" fill="currentColor">Ag⁺</text>  
<circle cx="400" cy="160" r="28" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="400" y="165" text-anchor="middle" font-size="16" fill="currentColor">Ag⁺</text>  
<line x1="135" y1="105" x2="368" y2="72" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<line x1="135" y1="125" x2="368" y2="158" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<text x="250" y="78" text-anchor="middle" font-size="13" fill="currentColor">1 e⁻</text>  
<text x="250" y="163" text-anchor="middle" font-size="13" fill="currentColor">1 e⁻</text>  
<text x="260" y="215" text-anchor="middle" font-size="13" fill="currentColor">one Cu loses 2 e⁻ = two Ag⁺ gain 1 e⁻ each</text>  
</svg>

#### Then generalize: the recipe

Many reactions also involve oxygen and hydrogen that must come from somewhere. In water, the solution itself can supply or absorb them.

```mermaid
flowchart TD
    A["Skeleton: main reactants and products, plus the medium"] --> B["Split into two half-reactions"]
    B --> C["Each half: balance atoms other than O and H"]
    C --> D["Balance O by adding H2O"]
    D --> E["Balance H by adding H+"]
    E --> F["Balance charge by adding electrons"]
    F --> G["Scale halves so electrons lost equal electrons gained"]
    G --> H["Add halves and cancel repeated species"]
    H --> I{"Medium?"}
    I -->|Acidic| K["Verify atoms AND charge"]
    I -->|Basic| J["Add one OH- per H+ to both sides, form H2O, cancel water"]
    J --> K
```

The order matters. Water fixes O without changing charge. $H^+$ then fixes H. Electrons come last because they change charge without disturbing any atom.

#### Worked Example 1: acidic solution

Purple permanganate ($MnO_4^-$) reacts with iron(II). The skeleton (unbalanced) equation is:

$$
MnO_4^- + Fe^{2+} \rightarrow Mn^{2+} + Fe^{3+}
$$

**Split.** Mn goes from $+7$ to $+2$ (reduced). Fe goes from $+2$ to $+3$ (oxidized).

**Build the permanganate half:**

| Step | Equation | Why |
| --- | --- | --- |
| Mn atoms | $MnO_4^- \rightarrow Mn^{2+}$ | Already one Mn on each side |
| O | $MnO_4^- \rightarrow Mn^{2+} + 4H_2O$ | Four O atoms leave as water |
| H | $8H^+ + MnO_4^- \rightarrow Mn^{2+} + 4H_2O$ | Acid supplies the 8 H |
| Charge | $5e^- + 8H^+ + MnO_4^- \rightarrow Mn^{2+} + 4H_2O$ | Left was $+7$ and right $+2$, so add $5e^-$ to the left |

Cross-check: 5 electrons gained matches the change from $+7$ to $+2$.

**Iron half:** $Fe^{2+} \rightarrow Fe^{3+} + e^-$

**Match electrons.** Multiply the iron half by 5: $5Fe^{2+} \rightarrow 5Fe^{3+} + 5e^-$

**Add and cancel** the $5e^-$:

$$
MnO_4^- + 8H^+ + 5Fe^{2+} \rightarrow Mn^{2+} + 5Fe^{3+} + 4H_2O
$$

**Verify:**

| Count | Left | Right |
| --- | --- | --- |
| Mn | 1 | 1 |
| Fe | 5 | 5 |
| O | 4 | 4 |
| H | 8 | 8 |
| Charge | $-1+8+10=+17$ | $+2+15=+17$ |

#### Worked Example 2: basic solution

$$
MnO_4^- + I^- \rightarrow MnO_2(s) + I_2
$$

A basic solution has almost no $H^+$. In 1 M $OH^-$ at 25 °C, $K_w$ gives $[H^+] = 10^{-14}$ M. So $H^+$ cannot appear in your final answer. You may still use it as a temporary bookkeeping tool and then convert it.

**Halves**, built exactly as for acid:

$$
MnO_4^- + 4H^+ + 3e^- \rightarrow MnO_2 + 2H_2O
$$

$$
2I^- \rightarrow I_2 + 2e^-
$$

Iodine atoms are balanced first, which is why the 2 appears before you count charge.

**Match electrons.** The smallest number that both 3 and 2 divide into is 6. Multiply the first half by 2 and the second by 3, then add:

$$
2MnO_4^- + 8H^+ + 6I^- \rightarrow 2MnO_2 + 4H_2O + 3I_2
$$

**Convert to base.** Add $8OH^-$ to **both** sides, which keeps the equation balanced. On the left, $8H^+ + 8OH^-$ become $8H_2O$. Then cancel $4H_2O$ from each side:

$$
2MnO_4^- + 6I^- + 4H_2O \rightarrow 2MnO_2 + 3I_2 + 8OH^-
$$

**Verify:** Mn 2 = 2, I 6 = 6, O 12 = 12, H 8 = 8, charge $-8 = -8$.

### Faded Example

> [!question] Part A (acidic): you finish it  
> Orange dichromate oxidizes iodide: $Cr_2O_7^{2-} + I^- \rightarrow Cr^{3+} + I_2$
>
> 1. Balance Cr: $Cr_2O_7^{2-} \rightarrow \_\_\,Cr^{3+}$
> 2. Add $\_\_\,H_2O$ and $\_\_\,H^+$, each on the correct side.
> 3. Add $\_\_\,e^-$ to the ______ side.
> 4. Iodide half (given): $2I^- \rightarrow I_2 + 2e^-$. Multiply it by $\_\_$.
> 5. Write the overall equation and check the charge on both sides.

> [!check]- Answer & Why
>
> 1. $2Cr^{3+}$. Balance Cr first, because water and $H^+$ cannot supply chromium.
> 2. $14H^+ + Cr_2O_7^{2-} \rightarrow 2Cr^{3+} + 7H_2O$. Seven O atoms need seven waters, which need 14 H.
> 3. Add $6e^-$ to the **left**. Before adding them, the left is $+12$ and the right is $+6$. This agrees with two Cr atoms each going from $+6$ to $+3$.
> 4. Multiply by **3**, so that 6 electrons are lost and 6 are gained.
> 5. $Cr_2O_7^{2-} + 14H^+ + 6I^- \rightarrow 2Cr^{3+} + 3I_2 + 7H_2O$
>
> Charge: $-2+14-6 = +6$ on the left and $+6$ on the right.

> [!question] Part B (basic): fewer hints  
> Balance $MnO_4^- + SO_3^{2-} \rightarrow MnO_2 + SO_4^{2-}$ in basic solution. The permanganate half is the one from Worked Example 2. Build the sulfite ($SO_3^{2-}$) half, combine, and convert.

> [!check]- Answer & Why  
> **Sulfite half:** $SO_3^{2-} + H_2O \rightarrow SO_4^{2-} + 2H^+ + 2e^-$. S goes from $+4$ to $+6$, so it loses 2 electrons.
>
> **Scale:** permanganate $\times 2$ and sulfite $\times 3$, giving 6 electrons each way. After canceling $H^+$ and $H_2O$:
>
> $$
> 2MnO_4^- + 3SO_3^{2-} + 2H^+ \rightarrow 2MnO_2 + 3SO_4^{2-} + H_2O
> $$
>
> **Convert:** add $2OH^-$ to both sides, form $2H_2O$ on the left, and cancel one water:
>
> $$
> 2MnO_4^- + 3SO_3^{2-} + H_2O \rightarrow 2MnO_2 + 3SO_4^{2-} + 2OH^-
> $$
>
> O is 18 on each side, H is 2 on each side, and charge is $-8$ on each side.

### Boundary Conditions & Failure Modes

#### Where the recipe breaks or misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| No water, such as a molten salt or a gas-phase reaction | There is no solvent to justify adding $H_2O$, $H^+$ or $OH^-$ | Balance using only species actually present; electron matching still works |
| Wrong medium | $H^+$ left in a basic answer, or $OH^-$ in an acidic one | Re-read the medium and convert |
| Products unknown | The recipe cannot predict them | Get them from data: permanganate typically gives $Mn^{2+}$ in strong acid but $MnO_2$ in neutral or mildly basic solution |
| Species unstable in the medium | The arithmetic still balances a chemically unrealistic equation | Check the chemistry: in base, dichromate converts to chromate, $CrO_4^{2-}$ |
| O or H itself changes oxidation number, as in $H_2O_2$ | Easy to mistake $H_2O_2$ for ordinary water | Keep it as its own species and confirm electrons with oxidation numbers |

#### "Balanced" does not mean "happens"

A balanced equation is conservation bookkeeping. It answers neither of these separate questions:

| Question | Tool | Example |
| --- | --- | --- |
| Is this direction favored? (**thermodynamics**) | Sign of $\Delta G$ | $Cu + 2Ag^+$ has $\Delta G^\circ \approx -89$ kJ. The reverse equation balances equally well but has $\Delta G^\circ \approx +89$ kJ |
| How fast? (**kinetics**) | Rate law, $E_a$, catalysts | Permanganate with oxalate is strongly favored, yet starts slowly at room temperature |

In **thermodynamic control**, the reaction has had enough time and a workable pathway, so the lowest-$G$ state dominates. In **kinetic control**, the lowest barrier decides what you actually observe.

Two related traps:

- **Coefficients are not reaction orders.** The $8H^+$ in Worked Example 1 does not mean rate depends on $[H^+]^8$. An overall equation is not a single elementary step.
- **Coefficients are not equilibrium amounts.** They give the ratio in which amounts *change*. What remains at equilibrium depends on $K$ and on the starting amounts.

### Exit Check (Unassisted Problem & Transfer)

Work on paper with the recipe hidden.

> [!question] 1. Unassisted problem  
> In **basic** solution, hypochlorite ($ClO^-$) reacts with chromite ($CrO_2^-$):
>
> $$
> ClO^- + CrO_2^- \rightarrow Cl^- + CrO_4^{2-}
> $$
>
> (a) Balance it, and verify atoms and charge.  
> (b) With 0.30 mol $ClO^-$, 0.25 mol $CrO_2^-$ and excess base, which reactant is limiting, and how many moles of $CrO_4^{2-}$ can form?

> [!check]- Answer & Why  
> **(a)** Halves, written first as if in acid:
>
> $$
> ClO^- + 2H^+ + 2e^- \rightarrow Cl^- + H_2O
> $$
>
>
>
> $$
> CrO_2^- + 2H_2O \rightarrow CrO_4^{2-} + 4H^+ + 3e^-
> $$
>
> Scale by 3 and 2 so that 6 electrons move. Add, cancel, then convert with $2OH^-$:
>
> $$
> 3ClO^- + 2CrO_2^- + 2OH^- \rightarrow 3Cl^- + 2CrO_4^{2-} + H_2O
> $$
>
> Cl 3 = 3, Cr 2 = 2, O 9 = 9, H 2 = 2, charge $-7 = -7$.
>
> **(b)** The ratio is $3:2$. Using all 0.30 mol $ClO^-$ needs 0.20 mol $CrO_2^-$, and you have 0.25 mol. So $ClO^-$ is **limiting**, and 0.20 mol $CrO_4^{2-}$ can form (taking the reaction as complete).

> [!question] 2. Transfer: one reactant, two fates  
> Chlorine gas bubbled into cold basic solution gives both chloride and hypochlorite: $Cl_2 \rightarrow Cl^- + ClO^-$. There is only one reactant containing chlorine. Balance the equation.

> [!check]- Answer & Why  
> $Cl_2$ is **both** oxidized ($0 \rightarrow +1$) and reduced ($0 \rightarrow -1$). This is called **disproportionation**. Use $Cl_2$ as the starting species in both halves:
>
> $$
> Cl_2 + 2e^- \rightarrow 2Cl^-
> $$
>
>
>
> $$
> Cl_2 + 2H_2O \rightarrow 2ClO^- + 4H^+ + 2e^-
> $$
>
> Add them, convert with $4OH^-$, cancel water, and divide every coefficient by 2:
>
> $$
> Cl_2 + 2OH^- \rightarrow Cl^- + ClO^- + H_2O
> $$
>
> Charge is $-2$ on each side. The procedure follows electron changes, so the two halves may begin with the same substance.

> [!question] 3. Transfer: judge the claim  
> A student correctly balances $2MnO_4^- + 5C_2O_4^{2-} + 16H^+ \rightarrow 2Mn^{2+} + 10CO_2 + 8H_2O$. They then say: "$\Delta G^\circ$ is very negative, so it must be fast. At equilibrium, permanganate and oxalate will be left in a $2:5$ ratio."
>
> Identify both errors.

> [!check]- Answer & Why  
> **Error 1:** $\Delta G^\circ$ describes how favorable the reaction is, not how fast. This reaction is slow at first at room temperature. Warming speeds it up, and so does the $Mn^{2+}$ product, which acts as a catalyst.
>
> **Error 2:** $2:5$ is the ratio in which they are **consumed**. The leftover amounts depend on the starting amounts and on $K$. If you start with excess oxalate, essentially no permanganate remains while a substantial amount of oxalate does.

### Retention Anchors

**Decision triggers**

- Electrons transferred in water: split into half-reactions.
- Extra O needed: add $H_2O$. Extra H needed: add $H^+$.
- Basic medium: add equal $OH^-$ to both sides at the end.

**Invariants (check every time)**

- Each element has the same atom count on both sides.
- Net charge is the same on both sides (it does not need to be zero).
- Electrons lost equal electrons gained.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The atoms match, so I am done." | Count charge separately |
| An $e^-$ remains in the overall equation | The halves were not scaled to equal electrons |
| Multiplying only the electrons | Multiply **every** term in that half |
| Adding $OH^-$ to one side only | Add it to both sides |
| "It balances, so it occurs quickly and completely." | Check direction, extent and rate separately |

**One-line memory:** split, fix atoms, fix O, fix H, fix charge, match electrons, add, verify.

**Next:** Galvanic Cells, which builds directly on the two half-reactions you can now write.
