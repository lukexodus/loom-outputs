## Standard Free Energy and Its Limits

### Advance Organizer

**Where you are.** You know that $\Delta G = \Delta H - T\Delta S$, and that $\Delta G < 0$ means a change can proceed in the direction written, at constant temperature and pressure. This unit shows how to get $\Delta G$ from data tables, what that table number does *not* say, and how much useful work a reaction can deliver.

**Three refreshers**

- **Four sign cases:** the signs of $\Delta H$ and $\Delta S$ determine whether temperature can change the sign of $\Delta G$.
- **Formation enthalpy, $\Delta H_f^\circ$:** the enthalpy change for making 1 mol of a substance from its elements in their reference forms (their usual stable forms, such as $\text{O}_2$ gas or graphite). For those elements it is zero.
- **Standard molar entropy, $S^\circ$:** the entropy of 1 mol of a substance in its standard state. It is **not** zero for elements.

**Defaults used here.** Tables are at $298.15\ \text{K}$ unless stated. Values are rounded, so two methods may differ by a few tenths of a kJ. In "kJ/mol" for a reaction, "per mol" means *per one round of the balanced equation as written*.

> [!question] Entry Prediction  
> For $\text{H}_2\text{O}(l) \rightarrow \text{H}_2\text{O}(g)$ at 25 °C, the table-based value is $\Delta G^\circ = +8.5\ \text{kJ/mol}$. A puddle sits in a fairly dry room at 25 °C. Will it evaporate? Commit to yes or no, and give a reason.

> [!check]- Answer & Why  
> **Yes, it evaporates.** The $+8.5$ describes water vapor at a partial pressure of $1\ \text{bar}$. A dry room holds far less water vapor than that, so the actual $\Delta G$ for evaporation is negative. The small circle in $\Delta G^\circ$ carries this whole distinction.

---

### Concrete-to-Abstract Model

#### Case 1: one reaction, three different rooms

Put liquid water at 25 °C under three different gas mixtures.

| Partial pressure of water vapor above the liquid | What you observe | Actual $\Delta G$ for $l \rightarrow g$ |
| --- | --- | --- |
| $0.016\ \text{bar}$ (about 50% humidity) | net evaporation | negative |
| $0.032\ \text{bar}$ (saturated air) | no net change | zero |
| $1\ \text{bar}$ (the standard state) | net condensation | **$+8.5$ kJ/mol, which is $\Delta G^\circ$** |

The temperature and the reaction are identical in all three rows. Only the amount of vapor differs.

- **$\Delta G$** (no circle) is for the conditions you **actually have**. Its sign gives the direction.
- **$\Delta G^\circ$** is for one **reference condition**, with every species in its standard state.
- **Equilibrium** (the balance point, with no net change) is where the actual $\Delta G = 0$. Here that happens at $0.032\ \text{bar}$, even though $\Delta G^\circ$ is not zero.

| Species type | Standard state |
| --- | --- |
| Gas | partial pressure of $1\ \text{bar}$ |
| Dissolved substance | $1\ \text{mol/L}$, treated as ideally behaving |
| Liquid or solid | the pure substance at $1\ \text{bar}$ |

Temperature is not fixed by the standard state, so it must be stated separately.

#### Case 2: two ways to get the same $\Delta G^\circ$

**Route A** uses $\Delta G_f^\circ$, the **standard free energy of formation**: $\Delta G^\circ$ for making 1 mol of a substance from its elements in reference forms. For water:

$$
\Delta G^\circ = (-228.6) - (-237.1) = +8.5\ \text{kJ/mol}
$$

**Route B** builds it from enthalpy and entropy:

- $\Delta H^\circ = (-241.8) - (-285.8) = +44.0\ \text{kJ/mol}$
- $\Delta S^\circ = 188.8 - 70.0 = +118.8\ \text{J/(mol·K)} = 0.1188\ \text{kJ/(mol·K)}$
- $\Delta G^\circ = 44.0 - (298.15)(0.1188) = +8.6\ \text{kJ/mol}$

The routes agree within rounding.

```mermaid
flowchart TD
    R["Balanced equation with phase labels"] --> Q{"Is T the table temperature?"}
    Q -->|"Yes"| A["Route A: ΔGf° products minus reactants"]
    Q -->|"Yes"| B["Route B: ΔH° − TΔS°"]
    Q -->|"No"| C["Route B only, as an estimate"]
    A --> G["ΔG° at that T: all species in standard states"]
    B --> G
    C --> G
```

**General rule.** Because $G = H - TS$ is built from state quantities, you can use the same "products minus reactants" bookkeeping as for formation enthalpies:

$$
\Delta G^\circ = \sum n\,\Delta G_f^\circ(\text{products}) - \sum n\,\Delta G_f^\circ(\text{reactants})
$$

$$
\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ
$$

Here $n$ is each coefficient in the balanced equation.

#### Case 3: how much work can a reaction deliver?

A **fuel cell** is a device that runs $\text{H}_2 + \tfrac{1}{2}\text{O}_2 \rightarrow \text{H}_2\text{O}(l)$ without a flame and delivers electric current. Feed it each gas at $1\ \text{bar}$ and $298.15\ \text{K}$:

- $\Delta H^\circ = -285.8\ \text{kJ/mol}$
- $\Delta S^\circ = -163.3\ \text{J/(mol·K)}$
- $\Delta G^\circ = -237.1\ \text{kJ/mol}$

Why can't all $285.8\ \text{kJ}$ come out as electricity?

1. The reacting system **loses** $163.3\ \text{J/K}$ of entropy, because gas turns into liquid.
2. Total entropy cannot decrease, so the surroundings must **gain** at least $163.3\ \text{J/K}$.
3. The way to give them that entropy here is heat: at least $298.15 \times 163.3 \approx 48{,}700\ \text{J} = 48.7\ \text{kJ}$.
4. That leaves at most $285.8 - 48.7 = 237.1\ \text{kJ}$ for work. This equals $-\Delta G^\circ$.

**Non-expansion work** means any work other than pushing back the surroundings by changing volume ($-P\Delta V$). Electrical work is the main example.

**The general argument.** Let $w_\text{out}$ be the non-expansion work delivered *by* the system, counted as positive. At constant $T$ and $P$, the first law gives $\Delta H = q_\text{sys} - w_\text{out}$. So the surroundings receive heat $-\Delta H - w_\text{out}$, and

$$
\Delta S_\text{total} = \Delta S_\text{sys} + \frac{-\Delta H - w_\text{out}}{T} \ge 0 \quad\Rightarrow\quad w_\text{out} \le -(\Delta H - T\Delta S) = -\Delta G
$$

Your earlier rule $\Delta S_\text{surr} = -\Delta H_\text{sys}/T$ is the special case $w_\text{out} = 0$.

The "equals" case is an ideal limit called **reversible** operation: infinitely gentle, creating no extra total entropy. Real devices create extra entropy and deliver less. The lower bar below uses an illustrative figure of $140\ \text{kJ}$ of work.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 215" role="img" font-family="sans-serif" font-size="13">  
<title>Fuel cell energy split per mole of hydrogen (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="215" fill="`#ffffff`" />  
<text x="30" y="22" fill="`#111111`" font-weight="bold">Where 285.8 kJ per mol H₂ goes (svg_diagram)</text>  
<text x="30" y="50" fill="`#111111`">Ideal limit: total entropy change is zero</text>  
<rect x="30" y="58" width="414.8" height="36" fill="`#b7dfb9`" stroke="`#222222`" />  
<rect x="444.8" y="58" width="85.2" height="36" fill="`#f6c6a8`" stroke="`#222222`" />  
<text x="237" y="81" text-anchor="middle" fill="`#111111`">work = 237.1 kJ</text>  
<text x="487" y="81" text-anchor="middle" fill="`#111111`">heat 48.7</text>  
<text x="30" y="125" fill="`#111111`">Illustrative real cell: total entropy increases</text>  
<rect x="30" y="133" width="244.9" height="36" fill="`#b7dfb9`" stroke="`#222222`" />  
<rect x="274.9" y="133" width="255.1" height="36" fill="`#f6c6a8`" stroke="`#222222`" />  
<text x="152" y="156" text-anchor="middle" fill="`#111111`">work = 140.0 kJ</text>  
<text x="360" y="156" text-anchor="middle" fill="`#111111`">heat = 145.8 kJ</text>  
<line x1="444.8" y1="52" x2="444.8" y2="182" stroke="`#b00020`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="444.8" y="200" text-anchor="middle" fill="`#b00020`">work ceiling, −ΔG°</text>  
</svg>

#### Boundary: "can happen" is not "will happen soon"

| Question | What answers it |
| --- | --- |
| **Thermodynamic:** which direction is downhill? | sign of actual $\Delta G$ |
| **Kinetic:** does the change happen fast enough to notice? | **not** $\Delta G$; this needs separate evidence |

For diamond $\rightarrow$ graphite, $\Delta G^\circ = -2.9\ \text{kJ/mol}$, yet a diamond ring stays diamond over any human lifetime. The product you find is under **kinetic control** when it is set by which changes are fast enough. It is under **thermodynamic control** when the system can readily reach its lowest-$G$ state, so that $G$ decides the outcome.

So "nothing is visibly changing" does **not** prove a system is at equilibrium.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: making ammonia

$$
\text{N}_2(g) + 3\text{H}_2(g) \rightarrow 2\text{NH}_3(g)
$$

| Substance | $\Delta H_f^\circ$ (kJ/mol) | $S^\circ$ [J/(mol·K)] | $\Delta G_f^\circ$ (kJ/mol) |
| --- | --- | --- | --- |
| $\text{N}_2(g)$ | 0 | 191.6 | 0 |
| $\text{H}_2(g)$ | 0 | 130.7 | 0 |
| $\text{NH}_3(g)$ | −45.9 | 192.8 | −16.4 |

**Step 1: Route A.** Elements in reference form contribute zero because "making" them from themselves is no change.

$$
\Delta G^\circ = 2(-16.4) - [0 + 3(0)] = -32.8\ \text{kJ/mol}
$$

**Step 2: Route B, enthalpy.** $\Delta H^\circ = 2(-45.9) - 0 = -91.8\ \text{kJ/mol}$

**Step 3: Route B, entropy.** Elements have nonzero $S^\circ$, so they must be included.

$$
\Delta S^\circ = 2(192.8) - [191.6 + 3(130.7)] = -198.1\ \text{J/(mol·K)}
$$

The negative sign makes sense: 4 mol of gas become 2 mol.

**Step 4: Match units, then combine.** Convert J to kJ, because $\Delta H^\circ$ is in kJ.

$$
\Delta G^\circ = -91.8 - (298.15)(-0.1981) = -32.7\ \text{kJ/mol}
$$

**Step 5: Name the mixture.** At $298.15\ \text{K}$, with $\text{N}_2$, $\text{H}_2$ and $\text{NH}_3$ **each** at $1\ \text{bar}$ partial pressure, forming more ammonia is downhill. This says nothing about speed. In fact, $\text{N}_2$ and $\text{H}_2$ left alone at room temperature give no measurable ammonia.

**Step 6: Change the temperature.** The $-16.4$ table entry is invalid at $700\ \text{K}$. Route B gives an estimate, *assuming* $\Delta H^\circ$ and $\Delta S^\circ$ change little with temperature:

$$
\Delta G^\circ_{700} \approx -91.8 - (700)(-0.1981) = +46.9\ \text{kJ/mol}
$$

The sign has flipped. Data tabulated at $700\ \text{K}$ give roughly $+54\ \text{kJ/mol}$, so trust the estimate for sign and rough size, not for precision.

#### Faded example: your turn

> [!question] Complete the missing steps  
> For $2\text{SO}_2(g) + \text{O}_2(g) \rightarrow 2\text{SO}_3(g)$ at $298.15\ \text{K}$:
>
| Substance | $\Delta H_f^\circ$ | $S^\circ$ | $\Delta G_f^\circ$ |
| --- | --- | --- | --- |
| $\text{SO}_2(g)$ | −296.8 | 248.2 | −300.1 |
| $\text{O}_2(g)$ | 0 | 205.2 | 0 |
| $\text{SO}_3(g)$ | −395.7 | 256.8 | −371.1 |
>
> (Energies in kJ/mol, entropies in J/(mol·K).)
>
> 1. Route A: $\Delta G^\circ = 2(-371.1) - [\,\_\_\_\,] = \_\_\_$
> 2. Route B: $\Delta H^\circ = \_\_\_$ and $\Delta S^\circ = \_\_\_$
> 3. Route B: $\Delta G^\circ = \_\_\_$
> 4. Which exact mixture does your answer describe?

> [!check]- Answer & Why
>
> 1. $2(-371.1) - [2(-300.1) + 0] = -142.0\ \text{kJ/mol}$. Each value is multiplied by its coefficient.
> 2. $\Delta H^\circ = 2(-395.7) - 2(-296.8) = -197.8\ \text{kJ/mol}$. $\Delta S^\circ = 2(256.8) - [2(248.2) + 205.2] = -188.0\ \text{J/(mol·K)}$.
> 3. $-197.8 - (298.15)(-0.1880) = -141.7\ \text{kJ/mol}$, matching Route A within rounding.
> 4. $\text{SO}_2$, $\text{O}_2$ and $\text{SO}_3$ **each** at $1\ \text{bar}$ partial pressure, at $298.15\ \text{K}$. There, forming $\text{SO}_3$ is downhill. It is not a claim about other pressures, other temperatures or speed.

#### Misconception repair 1

> ❌ "$\Delta G^\circ$ decides the direction at any concentrations."

**Why it tempts:** it is the number you can look up and calculate.

**Why it fails:** water has $\Delta G^\circ = +8.5\ \text{kJ/mol}$ for evaporation, yet it evaporates in dry air, stays balanced in saturated air and condenses at $1\ \text{bar}$ of vapor. One $\Delta G^\circ$ goes with three behaviors.

**Repair:** direction comes from the **actual** $\Delta G$. Two related errors fall with this one:

- A negative $\Delta G^\circ$ does **not** mean every reactant is used up.
- Equilibrium does **not** require $\Delta G^\circ = 0$. It requires $\Delta G = 0$.

#### Misconception repair 2

> ❌ "A real device can extract all of $-\Delta G$ as useful work."

**Why it fails:** $-\Delta G$ is a **ceiling**, reached only in the reversible limit. In the illustrative cell above, the surroundings receive $145.8\ \text{kJ}$ of heat, so

$$
\Delta S_\text{total} = -163.3 + \frac{145{,}800}{298.15} = +325.7\ \text{J/K}
$$

That positive total reflects the lost opportunity: the cell delivered $140.0$ of a possible $237.1\ \text{kJ}$, about 59% of the ceiling. A spark-lit flame with no work-collecting device delivers none of it as non-expansion work.

---

### Exit Check (Production & Transfer)

Answer all four on paper before opening any key.

> [!question] 1. Explain the cause  
> A fuel-cell reaction releases $285.8\ \text{kJ}$ of enthalpy. Explain, using entropy, why even a perfect cell cannot turn all of it into electricity, and why a real cell delivers less than the perfect one.

> [!check]- Answer & Why  
> The system's entropy falls, so the surroundings must gain at least as much entropy. They gain it by receiving heat, at least $T|\Delta S_\text{sys}| = 48.7\ \text{kJ}$, which is then unavailable as work. A perfect cell stops at this minimum ($\Delta S_\text{total} = 0$). A real cell creates extra total entropy, releases more heat and therefore delivers less work.

> [!question] 2. New system: a classmate's claim  
> For $\text{N}_2\text{O}_4(g) \rightarrow 2\text{NO}_2(g)$ at $298.15\ \text{K}$, $\Delta G_f^\circ$ is $99.8\ \text{kJ/mol}$ for $\text{N}_2\text{O}_4$ and $51.3\ \text{kJ/mol}$ for $\text{NO}_2$. A flask starts with only $\text{N}_2\text{O}_4$ at $1\ \text{bar}$. Your classmate says, "$\Delta G^\circ$ is positive, so no $\text{NO}_2$ can form." Calculate $\Delta G^\circ$ and judge the claim.

> [!check]- Answer & Why  
> $\Delta G^\circ = 2(51.3) - 99.8 = +2.8\ \text{kJ/mol}$.
>
> **The claim is wrong.** $\Delta G^\circ$ describes both gases present, each at $1\ \text{bar}$. In *that* mixture, the net change is $\text{NO}_2$ turning into $\text{N}_2\text{O}_4$. The flask starts with no $\text{NO}_2$, so forming some is downhill. It forms until the actual $\Delta G$ reaches zero. How quickly this happens is a separate question.

> [!question] 3. New system: an inventor's device  
> An inventor claims a device delivers $850\ \text{kJ}$ of electrical work per mole of methane at $298.15\ \text{K}$, under standard-state conditions:
>
> $$
> \text{CH}_4(g) + 2\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\text{H}_2\text{O}(l)
> $$
>
> $\Delta G_f^\circ$ in kJ/mol: $\text{CH}_4(g)$ $-50.5$; $\text{CO}_2(g)$ $-394.4$; $\text{H}_2\text{O}(l)$ $-237.1$. The inventor notes that $\Delta H^\circ = -890.5\ \text{kJ/mol}$, so "there is enough energy." Is the claim possible?

> [!check]- Answer & Why  
> $\Delta G^\circ = [-394.4 + 2(-237.1)] - [-50.5 + 0] = -818.1\ \text{kJ/mol}$.
>
> **Impossible.** The work ceiling is $818.1\ \text{kJ}$, and $850$ exceeds it. Conserving energy is not enough: delivering $850\ \text{kJ}$ would leave too little heat to keep total entropy from decreasing.

> [!question] 4. New temperature: a limestone kiln  
> For $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$: $\Delta H^\circ = +179.2\ \text{kJ/mol}$, $\Delta S^\circ = +160.2\ \text{J/(mol·K)}$, and the table value of $\Delta G^\circ$ at $298.15\ \text{K}$ is $+131.4\ \text{kJ/mol}$. Estimate $\Delta G^\circ$ at $1200\ \text{K}$. State your assumption and the mixture described.

> [!check]- Answer & Why  
> $\Delta G^\circ_{1200} \approx 179.2 - (1200)(0.1602) = -13.0\ \text{kJ/mol}$.
>
> **Assumption:** $\Delta H^\circ$ and $\Delta S^\circ$ stay roughly constant from $298$ to $1200\ \text{K}$, so this is an estimate. **Mixture:** pure solid $\text{CaCO}_3$, pure solid $\text{CaO}$ and $\text{CO}_2$ at $1\ \text{bar}$. There, decomposition is downhill. The $+131.4$ value applies only at $298.15\ \text{K}$.

---

### Retention Anchors

**Core primitives**

- $\Delta G^\circ = \sum n\Delta G_f^\circ(\text{products}) - \sum n\Delta G_f^\circ(\text{reactants})$
- $\Delta G^\circ = \Delta H^\circ - T\Delta S^\circ$, with matching energy units and $T$ in kelvin
- $w_\text{out,max} = -\Delta G$ (non-expansion work)

**Causal edges**

- Change the composition → actual $\Delta G$ changes, while $\Delta G^\circ$ at that $T$ does not.
- Change the temperature → $\Delta G^\circ$ changes, so the old $\Delta G_f^\circ$ table no longer applies.
- System loses entropy → the surroundings must receive heat → less energy is available as work.
- Real operation creates extra entropy → work falls below the ceiling.

**Boundary conditions**

- $\Delta G^\circ$ assumes **every species** is in its standard state.
- The direction test and the work ceiling here assume constant $T$ and $P$.
- If the composition changes as a device runs, actual $\Delta G$ changes too, and so does the ceiling.
- If actual $\Delta G > 0$, the forward change delivers no work. It needs at least $\Delta G$ of non-expansion work to be supplied.
- $\Delta G$ tells you direction and the work limit, **never speed**.

**One sentence to carry forward:** before using $\Delta G^\circ$, say out loud which temperature and which mixture it describes.
