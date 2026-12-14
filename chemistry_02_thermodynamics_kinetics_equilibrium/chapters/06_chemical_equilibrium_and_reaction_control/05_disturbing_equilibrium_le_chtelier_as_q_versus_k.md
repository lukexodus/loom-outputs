## Disturbing Equilibrium: Le Châtelier as Q versus K

### Advance Organizer

**Where this fits.** Unit ch06.it03 gave you the **reaction quotient Q**. It is the same fraction as the equilibrium constant $K$, filled in with the concentrations present *right now*. The rule: $Q < K$ means net change runs forward, $Q > K$ means it runs in reverse, and $Q = K$ means no net change. Unit ch06.it04 gave you the ICE table, which finds the new amounts after a shift. This unit asks what happens when someone reaches into a system at equilibrium and **disturbs** it: adds a species, removes one, squeezes the container, or dilutes it. A **shift** is the net change in composition that follows.

**Problem solved.** Instead of memorizing a list of rules ("add reactant, shift right"), you will predict the direction and the new amounts from one comparison, $Q$ against $K$.

**Two refreshers from earlier units:**

- *Concentration* is $c = n/V$ (moles per liter). Squeezing the same moles into half the volume doubles $c$.
- The *partial pressure* of a gas is the pressure it alone would exert: $P_i = n_iRT/V$.

**Defaults for this unit (stated, not asked):**

- Temperature is held fixed. Changing temperature changes the rate constants themselves, which is a separate question for a later unit.
- Gases behave ideally.
- An added amount is injected instantly, and the injection itself does not noticeably change the volume.
- Enough time passes to reach the new equilibrium. How *fast* the system gets there is a rate question, separate from where it ends up.
- Numerical $K$ values are teaching values, not lab data. $K$ is written without units.

> [!question] Entry Prediction  
> A sealed flask holds the gas-phase reaction A ⇌ B at equilibrium: $[\text{A}] = 0.20$ M, $[\text{B}] = 0.80$ M, so $K = [\text{B}]/[\text{A}] = 4.0$. A syringe injects extra A so that $[\text{A}]$ instantly becomes $0.80$ M. Commit to answers *before* reading on:
>
> 1. Which way does the net change run, forward (A → B) or reverse?
> 2. Does $K$ become larger, smaller, or stay the same?
> 3. When the flask settles, is $[\text{A}]$ back to $0.20$ M, below it, or above it?

> [!check]- Answer & Why  
> **(1) Forward. (2) $K$ stays $4.0$. (3) $[\text{A}]$ ends *above* $0.20$ M, at $0.32$ M.**  
> Right after the injection, $Q = 0.80/0.80 = 1.0$, which is below $K = 4.0$, so the mixture has too little B and the net change runs forward. $K$ describes the reaction at a given temperature, and nothing in the injection touched that. $[\text{A}]$ cannot return to $0.20$ M because atoms are conserved. The flask now holds $0.80 + 0.80 = 1.60$ M of A plus B, while the old equilibrium $(0.20,\ 0.80)$ only totals $1.00$ M.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: one disturbance, traced number by number

**Worked Example 1: adding a reactant.** Same flask: A ⇌ B, $Q = [\text{B}]/[\text{A}]$, $K = 4.0$. Start at equilibrium with $[\text{A}] = 0.20$ M and $[\text{B}] = 0.80$ M. Inject $0.60$ M of A.

| Step | Action | Causal reason |
| --- | --- | --- |
| 1 | Confirm the start: $Q = 0.80/0.20 = 4.0 = K$ | $Q = K$ means forward and reverse changes cancel. |
| 2 | Edit only the disturbed number: $[\text{A}] = 0.20 + 0.60 = 0.80$; $[\text{B}]$ stays $0.80$ | The syringe added A and nothing else. $K$ is not an input here. |
| 3 | Recompute $Q = 0.80/0.80 = 1.0$ | $Q$ is the fraction evaluated with what is in the flask *now*. |
| 4 | Compare: $1.0 < 4.0$, so the net change is **forward** | The product-to-reactant ratio is too small, so the system makes B. |
| 5 | Let $x$ be the amount of A converted. A changes by $-x$, B by $+x$ (coefficients are both 1) | Coefficients scale the change; one change variable covers both species. |

**Representational: the ICE table.**

|  | $[\text{A}]$ (M) | $[\text{B}]$ (M) | $Q$ |
| --- | --- | --- | --- |
| Old equilibrium | 0.20 | 0.80 | 4.0 |
| Right after injection (initial) | 0.80 | 0.80 | 1.0 |
| Change | $-x$ | $+x$ |  |
| New equilibrium | $0.80 - x$ | $0.80 + x$ | must equal 4.0 |

**Step 6, solve.** Set $Q = K$ at the new equilibrium:

$$
\frac{0.80 + x}{0.80 - x} = 4.0 \;\Rightarrow\; 0.80 + x = 3.20 - 4.0x \;\Rightarrow\; 5.0x = 2.40 \;\Rightarrow\; x = 0.48
$$

**Step 7, results and check.** New $[\text{A}] = 0.32$ M and $[\text{B}] = 1.28$ M. Check: $1.28/0.32 = 4.0$, so $K$ is unchanged. Of the $0.60$ M of A you added, $0.48$ M (80%) was used up. The shift offset *most* of the disturbance, not all of it.

(svg_diagram) *The picture below shows what the disturbance moved and what stayed put.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-labelledby="qk-title qk-desc" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px;color:inherit">  
<title id="qk-title">Q slides toward a fixed K after two disturbances (svg_diagram)</title>  
<desc id="qk-desc">A number line from 0 to 6 with K fixed at 4.0. After adding A, Q jumps to 1.0 and moves right toward 4.0. After removing B, Q jumps to 2.0 and moves right toward 4.0.</desc>  
<line x1="40" y1="190" x2="600" y2="190" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1"><line x1="40" y1="186" x2="40" y2="194" /><line x1="130" y1="186" x2="130" y2="194" /><line x1="220" y1="186" x2="220" y2="194" /><line x1="310" y1="186" x2="310" y2="194" /><line x1="400" y1="186" x2="400" y2="194" /><line x1="490" y1="186" x2="490" y2="194" /><line x1="580" y1="186" x2="580" y2="194" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="40" y="210">0</text><text x="130" y="210">1</text><text x="220" y="210">2</text><text x="310" y="210">3</text><text x="400" y="210">4</text><text x="490" y="210">5</text><text x="580" y="210">6</text><text x="615" y="210">Q</text></g>  
<line x1="400" y1="34" x2="400" y2="190" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="400" y="24" fill="currentColor" text-anchor="middle">K = 4.0 (never moves)</text>  
<text x="40" y="62" fill="currentColor">after adding A: Q = 1.0</text>  
<circle cx="130" cy="80" r="6" fill="currentColor" />  
<line x1="142" y1="80" x2="390" y2="80" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
<text x="266" y="100" fill="currentColor" text-anchor="middle">net forward: Q rises</text>  
<text x="40" y="127" fill="currentColor">after removing B: Q = 2.0</text>  
<circle cx="220" cy="145" r="6" fill="currentColor" />  
<line x1="232" y1="145" x2="390" y2="145" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr)" />  
<text x="312" y="165" fill="currentColor" text-anchor="middle">net forward: Q rises</text>  
</svg>

The disturbance moved $Q$. The system's own reaction then moved $Q$ back to the fixed target $K$.

---

#### Stage 2 — Faded Example: removing a species

> [!question] Faded Example 1: remove a product  
> Start again from the old equilibrium: $[\text{A}] = 0.20$ M, $[\text{B}] = 0.80$ M, $K = 4.0$. A pump removes $0.40$ M of B.
>
> **Step 1 (given):** the edited numbers are $[\text{A}] = 0.20$ M, $[\text{B}] = 0.80 - 0.40 = 0.40$ M.
>
> **Your turn:**  
> (a) Compute $Q$ and name the direction.  
> (b) Set up the ICE change row, with $x$ as the amount of A converted, and solve for $x$.  
> (c) Report the new $[\text{A}]$ and $[\text{B}]$.  
> (d) What percent of the removed B was replaced?

> [!check]- Answer & Why  
> (a) $Q = 0.40/0.20 = 2.0 < 4.0$, so the net change is **forward** (A → B). Removing a product leaves too little B for the ratio $K$ demands.  
> (b) $[\text{A}] = 0.20 - x$ and $[\text{B}] = 0.40 + x$. Then $0.40 + x = 4.0(0.20 - x) = 0.80 - 4.0x$, so $5.0x = 0.40$ and $x = 0.08$.  
> (c) $[\text{A}] = 0.12$ M, $[\text{B}] = 0.48$ M. Check: $0.48/0.12 = 4.0$ ✓.  
> (d) $0.08/0.40 = 20\%$. Only a fifth of the loss was replaced, so the offset is partial. A shortcut confirms this: $K = 4.0$ splits any total into B:A = 4:1, so B holds 80% of the new total, and $0.80 \times 0.60 = 0.48$ ✓.

---

#### Stage 3 — Concrete again: volume changes

A **piston** is a movable lid, so squeezing it changes the volume $V$ while the number of moles $n$ stays the same. Squeezing multiplies every concentration by the same factor, so the effect on $Q$ depends on how many concentrations appear in the numerator versus the denominator.

**Worked Example 2: compressing N₂O₄(g) ⇌ 2 NO₂(g).** Here $Q = [\text{NO}_2]^2/[\text{N}_2\text{O}_4]$, with teaching value $K = 0.20$. Start at equilibrium with $[\text{N}_2\text{O}_4] = 0.20$ M and $[\text{NO}_2] = 0.20$ M, so $Q = 0.04/0.20 = 0.20 = K$. Push the piston until the volume is halved.

| Step | Action | Causal reason |
| --- | --- | --- |
| 1 | Halved $V$ doubles every $c = n/V$: both become $0.40$ M | The moles did not change, only the room they occupy. |
| 2 | $Q = 0.40^2/0.40 = 0.40$ | The numerator has the square, so it grows $\times 4$. The denominator grows $\times 2$. Net: $Q$ doubles. |
| 3 | $0.40 > 0.20$, so **reverse** | Too many NO₂ particles for the ratio $K$. |
| 4 | Reverse change: N₂O₄ changes by $+x$, NO₂ by $-2x$ | The coefficient 2 means 2 NO₂ vanish per N₂O₄ formed. |

**ICE and solve.** Setting $Q = K$ gives $(0.40 - 2x)^2 = 0.20(0.40 + x)$, which rearranges to $4x^2 - 1.8x + 0.08 = 0$. This is a quadratic equation with roots $x = 0.05$ and $x = 0.40$. The second root would make $[\text{NO}_2]$ negative, so it is rejected. Take $x = 0.05$.

New equilibrium: $[\text{N}_2\text{O}_4] = 0.45$ M, $[\text{NO}_2] = 0.30$ M. Check: $0.30^2/0.45 = 0.20$ ✓.

**Reading the result.** Total particles per liter was $0.40$ before, would be $0.80$ with no shift, and is $0.75$ after the shift. Since $P = cRT$, pressure rose to $0.75/0.40 \approx 1.9$ times its old value instead of $2$ times. The shift (toward fewer gas particles) offset the pressure rise only partially. Notice also that $[\text{NO}_2]$ ended *higher* ($0.30$) than where it started ($0.20$), even though the shift was in reverse. The slogan "counteract" applies to the *total* squeeze, not to each concentration.

---

#### Stage 4 — Faded Example: an inert gas

An **inert gas** (such as argon) does not take part in the reaction.

> [!question] Faded Example 2: argon at constant pressure  
> The N₂O₄ ⇌ 2 NO₂ system ($K = 0.20$) sits at equilibrium with $[\text{N}_2\text{O}_4] = [\text{NO}_2] = 0.20$ M under a free-moving piston, so the total pressure stays constant. Argon is pumped in until the piston has doubled the volume.
>
> **Step 1 (given):** the reacting moles did not change, and $V$ doubled.
>
> **Your turn:** (a) New $[\text{N}_2\text{O}_4]$ and $[\text{NO}_2]$? (b) $Q$? (c) Direction? (d) How does this compare with the compression in Worked Example 2?

> [!check]- Answer & Why  
> (a) Both halve to $0.10$ M, because $c = n/V$ with the same $n$ and twice the $V$.  
> (b) $Q = 0.10^2/0.10 = 0.10$.  
> (c) $0.10 < 0.20$, so the net change is **forward**, toward more NO₂.  
> (d) It is the mirror image: compression pushed toward fewer gas particles, and this expansion pushes toward more. The argon did nothing chemical. It only enlarged the volume the reacting gases spread through, which lowered their concentrations. What matters is what happens to the *reacting species'* concentrations.

---

#### Stage 5 — Abstract: the invariant rule

**Scaling rule.** If a disturbance multiplies every concentration in $Q$ by the same factor $f$ (for example $f = 2$ for halving the volume), then

$$
Q_{\text{new}} = Q_{\text{old}} \times f^{\,\Delta n}
$$

where $\Delta n$ = (sum of product coefficients) − (sum of reactant coefficients), counting only gases and dissolved species. This follows from the power rule: each concentration is raised to its coefficient, so the exponents add. Check with Worked Example 2: $f = 2$, $\Delta n = 2 - 1 = +1$, so $Q$ goes $\times 2$ ✓.

```mermaid
flowchart TD
    D["Disturbance at fixed temperature"] --> W{"Does it change any concentration or pressure that appears in Q?"}
    W -- "No" --> N["Q still equals K: no shift"]
    W -- "Yes" --> C["Recompute Q with the new values"]
    C --> Cmp{"Compare Q with K"}
    Cmp -- "Q below K" --> F["Net forward: products grow"]
    Cmp -- "Q above K" --> R["Net reverse: reactants grow"]
    Cmp -- "Q equals K" --> N
    F --> E["Stops when Q equals K again: only a partial offset"]
    R --> E
```

---

### First-Principles Mechanism & Misconceptions

#### Why the shift happens

For an elementary reaction, $K = k_f/k_r$ (the ratio of forward and reverse rate constants), and the rates are $\text{rate}_f = k_f[\text{A}]$ and $\text{rate}_r = k_r[\text{B}]$. Take $k_r = 1.0\ \text{s}^{-1}$ and $k_f = 4.0\ \text{s}^{-1}$, so $K = 4.0$.

| Moment | $[\text{A}]$ | $[\text{B}]$ | forward rate (M/s) | reverse rate (M/s) | Net |
| --- | --- | --- | --- | --- | --- |
| Old equilibrium | 0.20 | 0.80 | 0.80 | 0.80 | none |
| Right after injection | 0.80 | 0.80 | 3.2 | 0.80 | forward |
| New equilibrium | 0.32 | 1.28 | 1.28 | 1.28 | none |

Adding A speeds up only the forward process, because the forward rate depends on $[\text{A}]$. Forward then outruns reverse, A converts to B, $[\text{A}]$ falls (slowing forward) and $[\text{B}]$ rises (speeding reverse), until the rates tie again. Throughout, $k_f$ and $k_r$ stayed fixed numbers, which is why $K$ cannot have changed. The rate constants depend on temperature (the Arrhenius equation), not on concentrations.

#### Boundary conditions

| Situation | What happens | Why |
| --- | --- | --- |
| Typical case | Shift offsets only **part** of the disturbance | Shifting stops at $Q = K$, not at the old amounts. |
| Rigid container, inert gas added | **No shift** | The reacting species' $n$ and $V$ are unchanged, so each $c$, $P_i$, and $Q$ is unchanged. |
| $\Delta n = 0$ and a volume change | **No shift** | $f^0 = 1$, so $Q$ is unchanged. |
| Pure solid or liquid added or removed | **No shift** (while some remains) | Its activity is 1, so it is not in $Q$. |
| CaCO₃(s) ⇌ CaO(s) + CO₂(g) | **Full restoration** of $P_{\text{CO}_2}$ | See below. |

**Special case: limestone.** For CaCO₃(s) ⇌ CaO(s) + CO₂(g), the solids drop out, so $K = P_{\text{CO}_2}$ (pressure in atm, treated as a pure number; for a gas $P = cRT$, so the same logic applies). Say $K = 0.50$. Inject CO₂ to reach $1.50$ atm: $Q = 1.50 > 0.50$, so the net change runs in reverse, and CO₂ is consumed forming CaCO₃. It stops at exactly $P_{\text{CO}_2} = 0.50$ atm, a *complete* restoration, provided both solids remain. In the A ⇌ B example, atom conservation tied $[\text{A}]$ and $[\text{B}]$ together. Here the solids act as bottomless reservoirs, and only one value of $P_{\text{CO}_2}$ satisfies $Q = K$.

#### Misconception 1: "Adding reactant changes $K$"

> [!question] Predict  
> Without recomputing, a classmate says: "I injected more A and the system shifted forward, so the equilibrium constant must have gotten bigger." Using only the Worked Example 1 numbers, find the evidence that refutes this.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** Compute $K$ at both equilibria. Before: $0.80/0.20 = 4.0$. After: $1.28/0.32 = 4.0$. It did not move. What the classmate saw changing was $Q$ (from $4.0$ down to $1.0$ at the injection, then back to $4.0$). **Repair:** concentration changes move $Q$; $K = k_f/k_r$ moves only if the rate constants move, and at fixed temperature they do not. The shift *is* $Q$ chasing a fixed $K$.

#### Misconception 2: "The system always shifts until the disturbance is completely undone"

> [!question] Predict  
> After injecting $0.60$ M of A, would a complete undoing mean $[\text{A}]$ returning to $0.20$ M? Test that against atom conservation and $K = 4.0$.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute:** The flask holds $1.60$ M of A plus B in total. Splitting $1.60$ M at $\text{B}:\text{A} = 4:1$ gives $0.32$ M of A and $1.28$ M of B, so $[\text{A}] = 0.20$ M is impossible. Removing B showed the same thing: only 20% was replaced. **Repair:** equilibrium restores the *ratio* $Q = K$, not the old amounts. The new composition sits at a new point on the same $K$ line. A full restoration occurs only when the expression has a single variable term, as with the limestone case.

---

### Contrasting Cases

Every row asks the same question: **what happens to $Q$?**

| Case | Disturbance | Effect on $Q$ | Net change | $K$ changes? |
| --- | --- | --- | --- | --- |
| A ⇌ B, add A | $[\text{A}]\uparrow$ | $Q$ falls below $K$ | Forward | No |
| A ⇌ B, remove B | $[\text{B}]\downarrow$ | $Q$ falls below $K$ | Forward | No |
| N₂O₄ ⇌ 2 NO₂, halve $V$ | all $c \times 2$ | $Q \times 2^{+1}$: above $K$ | Reverse | No |
| N₂ + 3 H₂ ⇌ 2 NH₃, halve $V$ | all $c \times 2$ | $Q \times 2^{-2} = Q/4$: below $K$ | Forward | No |
| **Non-example:** H₂ + I₂ ⇌ 2 HI, halve $V$ | all $c \times 2$ | $Q \times 2^{0}$: unchanged | **None** | No |
| **Non-example:** Ar added, rigid container | no reacting $c$ changes | unchanged | **None** | No |
| Ar added, free piston | all $c$ fall | $Q \times f^{\Delta n}$ with $f < 1$ | Toward more gas moles | No |
| **Non-example:** extra solid CaCO₃ added | not in $Q$ | unchanged | **None** | No |
| CaCO₃(s) ⇌ CaO(s) + CO₂(g), add CO₂ | $P_{\text{CO}_2}\uparrow$ | $Q$ above $K$ | Reverse, **fully** restoring $P_{\text{CO}_2}$ | No |

**What varies and what stays fixed.** The surface details differ (concentration versus volume versus inert gas), but the test is identical: *does a quantity inside $Q$ change, and by how much?* Squeezing a container can shift an equilibrium (row 3) or do nothing (row 5), and what separates them is $\Delta n$, not the squeezing. The last column never changes. Every disturbance in this unit moves $Q$, and $K$ is untouched.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (a) why adding reactant to a system at equilibrium causes a net forward change, using both $Q$ and rates, and (b) why $K$ is unchanged. Then state when the shift stops.

> [!check]- Answer & Why  
> (a) The added reactant raises the forward rate ($\text{rate}_f = k_f[\text{reactant}]$) but not the reverse rate, and it lowers $Q$ below $K$. Both say "too little product for the ratio $K$," so the net change runs forward. (b) $K = k_f/k_r$, and these rate constants depend on temperature, not concentration, so with temperature fixed $K$ is fixed. The shift stops when $Q$ has climbed back to equal $K$, which happens at a *new* composition, so the disturbance is only partly offset.

> [!question] 2. Discrimination  
> For each, say "shifts forward," "shifts in reverse," or "no shift," and give the reason in one line.  
> (a) Neon added at constant volume to N₂ + 3 H₂ ⇌ 2 NH₃.  
> (b) Volume halved for H₂ + I₂ ⇌ 2 HI.  
> (c) Neon added at constant pressure to N₂O₄ ⇌ 2 NO₂.  
> (d) Extra solid CaO added to the limestone system CaCO₃(s) ⇌ CaO(s) + CO₂(g).

> [!check]- Answer & Why  
> (a) **No shift.** Each gas's $n$, $V$, and $T$ are unchanged, so every partial pressure and $Q$ are unchanged. (b) **No shift.** $\Delta n = 2 - 2 = 0$, so $Q \times f^0 = Q$. (c) **Forward.** The volume grows, so every $c$ falls with $f < 1$. For $\Delta n = +1$, $Q$ drops below $K$. (d) **No shift.** A pure solid has activity 1 and does not appear in $K = P_{\text{CO}_2}$, so $Q$ is unchanged.

> [!question] 3. Novel transfer (solution)  
> Fe³⁺(aq) + SCN⁻(aq) ⇌ FeSCN²⁺(aq) has $K = [\text{FeSCN}^{2+}]/([\text{Fe}^{3+}][\text{SCN}^-]) = 200$. At equilibrium, $[\text{Fe}^{3+}] = 0.020$ M, $[\text{SCN}^-] = 0.010$ M, $[\text{FeSCN}^{2+}] = 0.040$ M. Water is added to double the solution volume. (a) New concentrations, (b) $Q$, (c) direction, (d) which side gains *particles in solution*?

> [!check]- Answer & Why  
> (a) All halve: $0.010$, $0.0050$, and $0.020$ M. (b) $Q = 0.020/(0.010 \times 0.0050) = 400$. (c) $400 > 200$, so the net change is **reverse**. (d) The reactant side gains dissolved particles (2 ions replace 1). Dilution acts like a gas expansion, and the scaling rule agrees: $f = \tfrac12$, $\Delta n = 1 - 2 = -1$, so $Q \times (\tfrac12)^{-1} = Q \times 2$. Check: $200 \times 2 = 400$ ✓.

> [!question] 4. Novel transfer (numbers, ICE)  
> Return to A ⇌ B with $K = 4.0$ and the original equilibrium $[\text{A}] = 0.20$ M, $[\text{B}] = 0.80$ M. This time $0.30$ M of **B** is injected. Find the direction, the new equilibrium concentrations, and the percent of the added B that was consumed.

> [!check]- Answer & Why  
> After injection: $[\text{A}] = 0.20$, $[\text{B}] = 1.10$, so $Q = 5.5 > 4.0$, and the net change is **reverse**. ICE: $[\text{A}] = 0.20 + x$, $[\text{B}] = 1.10 - x$. Then $1.10 - x = 4.0(0.20 + x) = 0.80 + 4.0x$, so $5.0x = 0.30$ and $x = 0.06$. New $[\text{A}] = 0.26$ M, $[\text{B}] = 1.04$ M. Check: $1.04/0.26 = 4.0$ ✓. Consumed: $0.06/0.30 = 20\%$, a partial offset. Total check: $1.30$ M split 4:1 is $0.26$ and $1.04$ ✓.

> [!question] 5. Spiral link (partial pressure, $Q$, ICE)  
> A rigid $2.0$ L flask at fixed temperature holds N₂O₄ ⇌ 2 NO₂ at equilibrium with $P_{\text{N}_2\text{O}_4} = 0.50$ atm and $P_{\text{NO}_2} = 0.30$ atm. Argon is added until the *total* pressure rises by $1.00$ atm. (a) What are the new partial pressures of N₂O₄ and NO₂? (b) What is the change in $Q$? (c) What would the ICE "Change" row be? (d) Why does total pressure rising here not imply a shift, while compression did?

> [!check]- Answer & Why  
> (a) Unchanged: $0.50$ and $0.30$ atm. $P_i = n_iRT/V$, and $n_i$, $T$, and $V$ are all the same. (b) None, because $Q$ is built from the reacting partial pressures, which did not move. (c) All zeros, since $Q = K$ still holds. (d) Compression raised the *reacting* pressures, and by different factors because the numerator has the square, so $Q$ moved. Argon raised only the total. A bigger total from an inert spectator is not a change in the reacting species.

---

### Retention Anchors

**Primitives**

- $K$ is fixed by the reaction and the temperature. $Q$ is today's fraction.
- A disturbance edits $Q$'s inputs. Compare $Q$ with $K$: $Q < K$ forward, $Q > K$ reverse.
- Volume factor $f$ on concentrations: $Q_{\text{new}} = Q_{\text{old}} \times f^{\Delta n}$ ($\Delta n$ counts gas or dissolved species only).

**Causal edges**

- Adding reactant raises the forward rate, so $Q$ falls below $K$ and the net change runs forward until the rates match.
- Squeezing raises all $c$; fewer coefficient-counted particles on one side means $Q$ moves toward that side's disadvantage, and the system shifts to fewer gas particles.
- Inert gas changes nothing at constant volume. At constant pressure it expands the volume and acts like dilution.
- The shift stops at $Q = K$, which is a new composition. Atom conservation fixes the total, and $K$ splits it.

**Refuted misconceptions**

- ✗ "Adding reactant changes $K$": $K$ was $4.0$ before and after, and only $Q$ moved.
- ✗ "The system undoes the whole disturbance": A ⇌ B offset 80% or 20%, compression offset only part of the pressure rise, and only the limestone case ($Q$ with one variable term) restores fully.

**Boundaries:** fixed temperature, ideal gases, no solids or pure liquids in $Q$, and enough time to equilibrate.
