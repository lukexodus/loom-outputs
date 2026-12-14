## Standard Molar Entropies

### Advance Organizer

**Goal.** Calculate how much the entropy of a chemical system changes in a reaction, using a table of values, and check the sign against your picture of the particles.

**Two refreshers**

- **Sign prediction:** to guess the sign of the system's entropy change, look first at the change in moles of gas, then at phase changes, dissolving and mixing.
- **Formation enthalpies:** $\Delta H^\circ_{rxn}$ is found as products minus reactants using $\Delta H_f^\circ$, and an element in its reference form has $\Delta H_f^\circ = 0$.

**When this procedure applies.** You need a balanced equation and a table value for every substance, **with the correct phase**, at the same temperature. The small circle ° means **standard state**: each gas at 1 bar pressure, each dissolved substance at 1 mol/L, and each solid or liquid pure. The tables here are at 298 K (25 °C).

> [!question] Entry Prediction  
> **A.** A diamond is a very orderly crystal. Is its entropy at 25 °C equal to zero?
>
> **B.** For $\text{N}_2(g) + 3\text{H}_2(g) \rightarrow 2\text{NH}_3(g)$, a student writes: "N₂ and H₂ are elements, so they count as zero. The entropy change is just $2 \times S^\circ(\text{NH}_3)$, which is positive." What sign do the particles suggest, and what went wrong?

> [!check]- Answer & Why  
> **A.** No. At 25 °C the atoms are vibrating and sharing packets of energy. There are many ways to share them, so $W > 1$ and $S = k_B \ln W > 0$. The value is small, but not zero.
>
> **B.** The sign should be **negative**, because 4 moles of gas become 2. The student borrowed the "elements are zero" rule from formation enthalpy. That rule does not apply to entropy: N₂ and H₂ are gases whose particles can be arranged in a huge number of ways.

---

### Conceptual Why + Worked Example

#### 1. Entropy has a true zero

Picture a toy crystal of **three atoms** that can hold packets of energy. Count the ways ($W$) to share the packets.

| Energy packets | Ways to share them, $W$ | $S / k_B = \ln W$ |
| --- | --- | --- |
| 0 | 1 (every atom has none) | 0 |
| 1 | 3 | 1.10 |
| 2 | 6 | 1.79 |
| 3 | 10 | 2.30 |

Cooling removes packets. With none left, and every atom locked in its proper place, there is only **one** possible microstate:

$$
S = k_B \ln 1 = 0
$$

This is the **third law of thermodynamics**: the entropy of a **perfect crystal** at **0 K** is zero. "Perfect" means there is exactly one way to arrange it, with no misplaced or wrongly turned particles.

#### 2. $S^\circ$ is the total built up from that zero

Start at 0 K and warm one mole of a substance. Energy spreads in more and more ways, so $S$ climbs. It jumps when the solid melts, and jumps again, much further, when the liquid boils.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Entropy of water rising from zero at 0 K</title>  
<path d="M70 30 V300 H615" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M70 300 C120 298 190 265 260 240" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M260 240 V205" fill="none" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
<path d="M260 205 Q340 180 420 165" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M420 165 V75" fill="none" stroke="currentColor" stroke-width="3" stroke-dasharray="6 3" />  
<path d="M420 75 Q500 55 600 45" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M300 300 V193 H70" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<circle cx="300" cy="193" r="5" fill="currentColor" />  
<g fill="currentColor">  
<text x="12" y="24">entropy S (svg_diagram)</text>  
<text x="52" y="318">0 K</text>  
<text x="237" y="318">273 K</text>  
<text x="290" y="334">298 K</text>  
<text x="398" y="318">373 K</text>  
<text x="465" y="350">temperature (not to scale)</text>  
<text x="150" y="262">ice</text>  
<text x="345" y="200">liquid</text>  
<text x="500" y="40">vapor</text>  
<text x="176" y="218">melting: jump</text>  
<text x="430" y="125">boiling: bigger jump</text>  
<text x="80" y="185">S° at 298 K</text>  
<text x="80" y="292">zero: perfect crystal</text>  
</g>  
</svg>

The **standard molar entropy**, $S^\circ$, is the entropy of **one mole** of a substance in its standard state at the stated temperature. Its unit is J/(mol·K): joules, **not** kilojoules.

Scientists find these values by carefully tracking the heat a substance absorbs as it warms from near 0 K. You only need to read them from a table.

Because the starting point is a real zero, $S^\circ$ has **no Δ** in front of it. It is an amount. $\Delta H_f^\circ$ is a change, measured from the elements.

#### 3. Reading the patterns

| Substance | $S^\circ$, J/(mol·K) | What to notice |
| --- | --- | --- |
| C (diamond) | 2.4 | Rigid network, few ways |
| C (graphite) | 5.7 | Layers can move a little more |
| NaCl(s) | 72.1 | A solid, yet higher than liquid water |
| H₂O(l) | 70.0 | Particles held close together |
| H₂O(g) | 188.8 | Same molecule as a gas: far higher |
| H₂(g) | 130.7 | An element, clearly not zero |
| N₂(g) | 191.6 | An element, clearly not zero |
| NH₃(g) | 192.8 | A compound gas |

"Solid < liquid < gas" is reliable for the **same substance**. Across **different** substances it can fail, as NaCl(s) and H₂O(l) show.

#### 4. From single substances to a reaction

Entropy is a **state function**: it depends only on the current state, not on the route taken. Entropies of separate samples also **add**. So total the entropy at the end, total it at the start, and subtract:

$$
\Delta S^\circ_{rxn} = \sum n\,S^\circ(\text{products}) - \sum n\,S^\circ(\text{reactants})
$$

Here $\sum$ means "add them all up", and $n$ is the coefficient in the balanced equation.

```mermaid
flowchart TD
    A["Balanced equation with phases"] --> B["Predict sign from particles"]
    B --> C["Look up S° for each species and phase"]
    C --> D["Multiply each by its coefficient"]
    D --> E["Sum of products minus sum of reactants"]
    E --> F{"Sign matches prediction?"}
    F -->|yes| G["Report value with units"]
    F -->|no| H["Recheck phases, coefficients, subtraction order, ions"]
```

#### Worked example: making ammonia

$$
\text{N}_2(g) + 3\text{H}_2(g) \rightarrow 2\text{NH}_3(g)
$$

| Step | Work | Why |
| --- | --- | --- |
| 1. Predict | Gas moles: $4 \rightarrow 2$, so negative | Fewer free gas particles means fewer arrangements |
| 2. Products | $2(192.8) = 385.6$ | Two moles, so twice the entropy |
| 3. Reactants | $191.6 + 3(130.7) = 583.7$ | Elements are included at their full values |
| 4. Subtract | $385.6 - 583.7 = -198.1$ | Final minus initial |
| 5. Check | Negative, as predicted | An independent test of the arithmetic |

$$
\Delta S^\circ_{rxn} = -198.1\ \text{J/(mol·K)}
$$

"Per mol" here means per **one run of the equation as written**: 1 mol N₂ with 3 mol H₂. If you double every coefficient, the answer doubles.

---

### Faded Example

Limestone breaks down when heated. Find $\Delta S^\circ_{rxn}$ at 298 K:

$$
\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)
$$

| Species | $S^\circ$, J/(mol·K) |
| --- | --- |
| CaCO₃(s) | 92.9 |
| CaO(s) | 39.7 |
| CO₂(g) | 213.8 |

> [!question] Fill in the missing steps
>
> 1. Predicted sign, with a particle reason: ______
> 2. Sum for products: ______
> 3. Sum for reactants: ______
> 4. $\Delta S^\circ_{rxn}$, with units: ______
> 5. Does it match step 1? ______

> [!check]- Answer & Why
>
> 1. **Positive.** Gas moles go from 0 to 1. The released CO₂ molecules can move through a large volume.
> 2. $39.7 + 213.8 = 253.5$
> 3. $92.9$
> 4. $253.5 - 92.9 = +160.6$ J/(mol·K)
> 5. Yes. Most of the increase comes from creating a gas.

---

### Boundary Conditions & Failure Modes

#### Aqueous ions use a different reference point

You cannot make a beaker containing only positive ions or only negative ions, so one ion's entropy is not measured alone this way. Chemists therefore **define** $S^\circ(\text{H}^+, aq) = 0$ and list every other ion relative to it. This is why **some ions have negative values**. It means "lower than the H⁺(aq) reference", not "lower than a perfect crystal at 0 K".

The arbitrary choice does no harm. Shifting the H⁺ value by $x$ would shift a $+1$ ion by $+x$ and a $-1$ ion by $-x$. A balanced equation conserves charge, so the shifts cancel.

For table salt dissolving, $\text{NaCl}(s) \rightarrow \text{Na}^+(aq) + \text{Cl}^-(aq)$:

$$
\Delta S^\circ = (59.0 + 56.5) - 72.1 = +43.4\ \text{J/(mol·K)}
$$

#### Where the quick particle prediction weakens

- **No change in gas moles.** For $\text{N}_2(g) + \text{O}_2(g) \rightarrow 2\text{NO}(g)$, the table gives a small value, $+24.8$ J/(mol·K). The gas-mole rule alone could not predict it.
- **Dissolving.** Ions spread out, which raises entropy. They also attract water molecules and hold them in place, which lowers it. Either effect can win.

#### Where the numbers themselves need care

- **Other temperatures.** $S^\circ$ rises as temperature rises. Values at 298 K are only approximations elsewhere, and a phase change in between makes them quite wrong.
- **Imperfect crystals.** A CO molecule can freeze into a crystal pointing either of two ways. With $N$ molecules that allows up to $2^N$ arrangements, so $W > 1$ even near 0 K. The leftover amount is called **residual entropy**.
- **Real mixtures.** Table values describe each substance in its standard state, not at whatever pressures or concentrations your flask actually has.

#### What the sign does not tell you

$\Delta S^\circ_{rxn}$ compares the system's start and end. It is **not**, on its own, a verdict on whether a reaction happens. Liquid water's entropy **falls** when it freezes, yet your freezer makes ice.

It also contains **no information about speed**. Changing diamond into graphite has a positive $\Delta S^\circ$ ($5.7 - 2.4 = +3.3$), but you will not see a diamond turn grey on your shelf. "What differs between start and end?" and "How fast does the change occur?" are separate questions.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> Predict the sign, then calculate $\Delta S^\circ_{rxn}$ for
>
> $$
> 2\text{H}_2(g) + \text{O}_2(g) \rightarrow 2\text{H}_2\text{O}(l)
> $$
>
> Values in J/(mol·K): H₂(g) 130.7, O₂(g) 205.2, H₂O(l) 70.0, H₂O(g) 188.8.
>
> Then explain how and why the answer changes if the product is water vapor.

> [!check]- Answer & Why  
> **Prediction:** negative, since 3 mol of gas become 0 mol of gas.
>
> **Liquid product:** $2(70.0) - [2(130.7) + 205.2] = 140.0 - 466.6 = -326.6$ J/(mol·K).
>
> **Vapor product:** $2(188.8) - 466.6 = -89.0$ J/(mol·K).
>
> **Why they differ:** the vapor case goes from 3 mol gas to 2, a much smaller loss. The liquid case loses all the gas. The difference, $237.6$, is the entropy given up by 2 mol of water on condensing at these standard-state values. Phase labels change the answer greatly.

> [!question] Problem 2: Transfer  
> A student says, "A solid dissolving always increases entropy, and no $S^\circ$ can be negative because of the third law." Test both claims using
>
> $$
> \text{MgCl}_2(s) \rightarrow \text{Mg}^{2+}(aq) + 2\text{Cl}^-(aq)
> $$
>
> Values in J/(mol·K): MgCl₂(s) 89.6, Mg²⁺(aq) −138.1, Cl⁻(aq) 56.5.
>
> Calculate $\Delta S^\circ_{rxn}$ and explain the result.

> [!check]- Answer & Why
>
> $$
> \Delta S^\circ = [-138.1 + 2(56.5)] - 89.6 = -25.1 - 89.6 = -114.7\ \text{J/(mol·K)}
> $$
>
> **First claim is false.** The system's entropy falls. Mg²⁺ is small and carries a $+2$ charge, so it strongly attracts nearby water molecules and restricts how they can be arranged. That loss outweighs the gain from separating the ions.
>
> **Second claim is false as stated.** The third law sets a zero for perfect crystals. Aqueous ions are listed relative to H⁺(aq), so $-138.1$ is a comparison with that reference.

**Gate:** you are ready to move on if you got both signs, both values and both explanations without looking back. If not, redo the ammonia table from a blank page, then retry.

---

### Retention Anchors

**Decision triggers**

- "Find $\Delta S^\circ_{rxn}$ from a table" → predict the sign, then take products minus reactants.
- "Change in gas moles is zero" → expect a smaller change and rely on the table.
- "Ions in water" → expect the H⁺ reference, possible negative values and ordering of water.

**Invariants**

- A perfect crystal at 0 K has $S = 0$.
- $S^\circ$ is an amount, and $\Delta S^\circ_{rxn}$ is a change.
- Coefficients multiply the values, and reversing the equation flips the sign.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Elements have $S^\circ = 0$" | Only $\Delta H_f^\circ$ is zero for reference elements |
| "An orderly crystal has zero entropy" | Only a **perfect** one at **0 K** |
| Mixing J with kJ | $S^\circ$ is usually in J, $\Delta H$ in kJ |
| Using H₂O(g) for H₂O(l) | Match every phase label |
| "Negative $\Delta S^\circ$ means it cannot happen" | It describes only the system's entropy change |
