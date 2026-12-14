## Standard Enthalpies of Formation

### Advance Organizer

**Goal:** compute the standard enthalpy change of a reaction from a table, and explain why the subtraction works.

**Refresher (State Functions and Hess's Law):** enthalpy $H$ depends only on the current state, so $\Delta H$ between two states is the same by any route, and when equations add, their $\Delta H$ values add.

**When to use this procedure:** you have a balanced equation with phase labels, and a table value for every substance in it.

**The idea in one picture:** map makers measure every mountain from sea level. Chemists measure the enthalpy of every substance from one shared "sea level", which is the elements it is made of.

> [!question] Entry Prediction  
> Methane burns: $\text{CH}_4(g) + 2\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\text{H}_2\text{O}(l)$
>
> A table lists, in kJ/mol: $\text{CH}_4$ = −74.6, $\text{O}_2$ = 0, $\text{CO}_2$ = −393.5, $\text{H}_2\text{O}(l)$ = −285.8.
>
> A student adds the four numbers and gets −753.9 kJ. Predict what is wrong.

> [!check]- Answer & Why  
> There are two errors.
>
> 1. Water has a coefficient of 2, so its value must count twice.
> 2. Reactants must be **subtracted**, not added. They are where you start, and a change is always *final minus initial*.
>
> The correct value is −890.5 kJ. The zero for $\text{O}_2$ is not an error, and the next section explains it.

### Conceptual Why + Worked Example

#### Standard state: agreeing on the conditions

The enthalpy of a substance depends on its conditions, so tables fix them. The **standard state**, marked by the symbol $^\circ$, means:

| Kind of substance | Its standard state |
| --- | --- |
| Solid or liquid | The pure substance at 1 bar |
| Gas | The pure gas at 1 bar, treated as ideal |
| Dissolved substance | A concentration of 1 mol/L, treated as ideal |

A **bar** is a pressure unit equal to 100 kPa, close to 1 atmosphere. Some older tables use 1 atm.

**Temperature is not part of the definition.** It must be stated separately, and most tables use 298 K (25 °C).

> **Misconception: "Standard state is the same as STP."**  
> STP (standard temperature and pressure) is a gas-law reference condition at **0 °C**. Standard state is about **pressure and concentration**, at whatever temperature is stated. Using 273 K with a 298 K table mixes two different conventions.

#### Formation enthalpy: one mole, built from elements

The **standard enthalpy of formation**, $\Delta H_f^\circ$, is the enthalpy change when **1 mole** of a substance is made from its elements, each in its **reference form**. The reference form is normally the element's most stable form at 1 bar and the stated temperature.

For liquid water:

$$
\text{H}_2(g) + \tfrac{1}{2}\text{O}_2(g) \rightarrow \text{H}_2\text{O}(l) \qquad \Delta H_f^\circ = -285.8 \text{ kJ/mol}
$$

The ½ is allowed because the equation must produce exactly 1 mole of product. It means half a mole of $\text{O}_2$, not half a molecule.

An element already in its reference form needs no change to "make" it, so its $\Delta H_f^\circ$ is **zero by definition**.

> **Misconception: "$\Delta H_f^\circ = 0$ means the element contains no energy."**  
> $\text{O}_2$ molecules move, and they are held together by a bond. They certainly have energy. The zero only marks where measuring starts, just as sea level does not mean "no height above the centre of the Earth".

> [!question] Quick Check  
> Which have $\Delta H_f^\circ = 0$ at 298 K: $\text{O}_2(g)$, $\text{O}_3(g)$ (ozone), C(graphite), C(diamond), $\text{Br}_2(l)$, $\text{Br}_2(g)$?

> [!check]- Answer & Why  
> Only $\text{O}_2(g)$, C(graphite) and $\text{Br}_2(l)$. These are the reference forms. Ozone, diamond and bromine vapour are pure elements too, but each takes an enthalpy change to make from the reference form. Being an element is not enough: **form and phase** matter.

#### The table used in this unit

Values are at 298 K and standard pressure. Different tables may differ by a few tenths.

| Substance | $\Delta H_f^\circ$ (kJ/mol) |
| --- | --- |
| $\text{CH}_4(g)$ | −74.6 |
| $\text{C}_2\text{H}_5\text{OH}(l)$ (ethanol) | −277.6 |
| $\text{CO}_2(g)$ | −393.5 |
| $\text{H}_2\text{O}(l)$ | −285.8 |
| $\text{H}_2\text{O}(g)$ | −241.8 |
| $\text{CaCO}_3(s)$ | −1207.6 |
| $\text{CaO}(s)$ | −634.9 |
| Any element in its reference form | 0 |

#### Why "products minus reactants" works

Because $H$ is a state function, we may choose any route from reactants to products, even an imaginary one:

1. **Take the reactants apart** into elements in their reference forms. This is formation run backwards, so each sign flips.
2. **Build the products** from those same elements. This is formation run forwards.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Hess cycle for methane combustion (svg_diagram)">  
 <title>Hess cycle for methane combustion (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="14" fill="`#111827`">  
 <text x="320" y="22" text-anchor="middle" font-weight="bold">Hess cycle for methane combustion (svg_diagram)</text>  
 <text x="320" y="56" text-anchor="middle">Elements: C(graphite) + 2H₂(g) + 2O₂(g) · level = 0</text>  
 <line x1="40" y1="70" x2="600" y2="70" stroke="`#111827`" stroke-width="3" />  
 <line x1="40" y1="125" x2="260" y2="125" stroke="`#2563eb`" stroke-width="3" />  
 <text x="40" y="146">Reactants: CH₄ + 2O₂ · −74.6</text>  
 <line x1="370" y1="282" x2="600" y2="282" stroke="`#dc2626`" stroke-width="3" />  
 <text x="600" y="303" text-anchor="end">Products: CO₂ + 2H₂O(l) · −965.1</text>  
 <line x1="90" y1="123" x2="90" y2="73" stroke="`#1f2937`" stroke-width="2" marker-end="url(#hess-arrow)" />  
 <text x="102" y="102">step 1: +74.6</text>  
 <line x1="550" y1="72" x2="550" y2="279" stroke="`#1f2937`" stroke-width="2" marker-end="url(#hess-arrow)" />  
 <text x="540" y="180" text-anchor="end">step 2: −965.1</text>  
 <line x1="220" y1="127" x2="400" y2="279" stroke="`#1f2937`" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#hess-arrow)" />  
 <text x="296" y="228" text-anchor="end">direct: −890.5</text>  
 <text x="40" y="320" font-size="12">Values in kJ. Heights are not to scale.</text>  
 </g>  
</svg>

Adding the two steps gives the general rule:

$$
\Delta H^\circ_{rxn} = \sum n\,\Delta H_f^\circ(\text{products}) - \sum n\,\Delta H_f^\circ(\text{reactants})
$$

Here $\Sigma$ means "add up", $n$ is each coefficient, and "rxn" means reaction. The minus sign **is** step 1, the reversal.

#### Worked Example: burning methane

$$
\text{CH}_4(g) + 2\text{O}_2(g) \rightarrow \text{CO}_2(g) + 2\text{H}_2\text{O}(l)
$$

| Step | Working | Why |
| --- | --- | --- |
| 1. Check the balance | 1 C, 4 H, 4 O on each side | Both routes must use the same elements |
| 2. Sum the products | $(1)(-393.5) + (2)(-285.8) = -965.1$ | Table values are per mole, so multiply by moles |
| 3. Sum the reactants | $(1)(-74.6) + (2)(0) = -74.6$ | $\text{O}_2$ is already at the element level |
| 4. Subtract | $-965.1 - (-74.6) = -890.5$ kJ | Final minus initial |
| 5. Read the sign | Negative, so exothermic | The products sit lower than the reactants |

The answer is **−890.5 kJ for the equation as written**, that is, per 1 mole of $\text{CH}_4$ burned.

Compare this with average bond enthalpies, which give only an estimate because a bond's strength varies between molecules. Formation values belong to the actual substances, in their actual phases.

### Faded Example

Ethanol burns completely:

$$
\text{C}_2\text{H}_5\text{OH}(l) + 3\text{O}_2(g) \rightarrow 2\text{CO}_2(g) + 3\text{H}_2\text{O}(l)
$$

> [!question] Fill the blanks
>
> 1. Products: $(\_\_)(-393.5) + (\_\_)(-285.8) = \_\_\_\_$
> 2. Reactants: $(1)(\_\_\_\_) + (3)(\_\_\_\_) = \_\_\_\_$
> 3. $\Delta H^\circ_{rxn} = \_\_\_\_ - \_\_\_\_ = \_\_\_\_$ kJ
> 4. Write the formation equation for liquid ethanol.

> [!check]- Answer & Why
>
> 1. $(2)(-393.5) + (3)(-285.8) = -1644.4$. The coefficients count the moles of each product.
> 2. $(1)(-277.6) + (3)(0) = -277.6$. Oxygen gas is a reference form.
> 3. $-1644.4 - (-277.6) = -1366.8$ kJ. Subtracting a negative adds 277.6, which is the cost of taking ethanol apart.
> 4. $2\text{C(graphite)} + 3\text{H}_2(g) + \tfrac{1}{2}\text{O}_2(g) \rightarrow \text{C}_2\text{H}_5\text{OH}(l)$. It makes exactly 1 mole, using only reference forms.

### Boundary Conditions & Failure Modes

#### Limits of the numbers

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Wrong phase chosen | With $\text{H}_2\text{O}(g)$, methane gives −802.5 kJ, not −890.5 kJ | Match every phase label |
| Temperature far from 298 K | $\Delta H$ changes with temperature | Do not treat the 298 K value as exact |
| Non-standard pressure or concentration | The $^\circ$ value no longer describes your states exactly | State that it is an approximation |
| Only part of the reactant reacts | Less heat is transferred than the full equation suggests | Scale by the moles that actually react |
| Constant-volume container | Heat measured equals $\Delta U$, not $\Delta H$ | Use heat = $\Delta H$ only at constant pressure |

A flame is far hotter than 298 K, yet the value still applies if the products end up cooled back to 298 K. Only the start and end states count.

#### What $\Delta H^\circ$ cannot tell you

**How fast.** $\Delta H^\circ$ compares the two ends and says nothing about the path actually travelled.

- Diamond → graphite has $\Delta H^\circ = -1.9$ kJ/mol, yet diamonds persist. Strong bonds must first be disrupted, and at room temperature this is immeasurably slow.
- Methane and oxygen can sit mixed without noticeable reaction until a spark starts it.

This is the contrast between two kinds of control:

|  | Kinetic control | Thermodynamic control |
| --- | --- | --- |
| What decides the outcome | Which change happens fastest | Which end state is favoured, given time and a route to reach it |
| Question asked | How quickly? | Where does it settle? |

**How far.** An exothermic reaction need not go to completion. In a closed container, $\text{N}_2(g) + 3\text{H}_2(g) \rightleftharpoons 2\text{NH}_3(g)$ settles with all three gases present. This settled state is called **equilibrium**.

- "Equilibrium means the reaction has stopped" is **false**. Forward and reverse reactions continue at equal rates, so the amounts stay steady.
- "Equilibrium means equal amounts" is also **false**. The amounts are constant, not necessarily equal.

**Which direction.** The sign of $\Delta H^\circ$ alone does not decide this. Ice melts at room temperature even though melting absorbs heat.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back at the examples. You may use the table.

> [!question] Problem 1: unassisted  
> Limestone decomposes: $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$
>
> (a) Find $\Delta H^\circ_{rxn}$. (b) How much heat is needed to decompose 250 g of $\text{CaCO}_3$ (molar mass 100.09 g/mol), using the 298 K value? (c) Justify your subtraction as a two-step cycle.

> [!check]- Answer & Why  
> (a) $[(-634.9) + (-393.5)] - (-1207.6) = +179.2$ kJ. It is positive, so the reaction is endothermic.
>
> (b) $250 / 100.09 = 2.50$ mol, and $2.50 \times 179.2 \approx 448$ kJ. The table value is per mole of reaction, so convert mass to moles first.
>
> (c) Take $\text{CaCO}_3$ apart into Ca(s), C(graphite) and $\tfrac{3}{2}\text{O}_2(g)$: +1207.6 kJ. Then build CaO and $\text{CO}_2$: −1028.4 kJ. The sum is +179.2 kJ, and it is valid because $H$ is a state function.

> [!question] Problem 2: transfer  
> Burning 1 mole of liquid benzene, $\text{C}_6\text{H}_6(l)$, to $\text{CO}_2(g)$ and $\text{H}_2\text{O}(l)$ has $\Delta H^\circ = -3267.6$ kJ.
>
> (a) Find $\Delta H_f^\circ$ of liquid benzene. (b) A classmate says, "Such a negative value means a bottle of benzene in air must burst into flame at once." Evaluate this.

> [!check]- Answer & Why  
> (a) Balance first: $\text{C}_6\text{H}_6 + \tfrac{15}{2}\text{O}_2 \rightarrow 6\text{CO}_2 + 3\text{H}_2\text{O}$.
>
> Products: $6(-393.5) + 3(-285.8) = -3218.4$.
>
> So $-3267.6 = -3218.4 - x$, which gives $x = +49.2$ kJ/mol. The same rule works backwards: with one unknown, rearrange for it. The positive sign means benzene sits **above** its elements.
>
> (b) The claim is wrong. $\Delta H^\circ$ gives the energy difference between start and finish, not the rate. Benzene is flammable, but it needs ignition to get the reaction going.

### Retention Anchors

**Decision triggers**

- Table of $\Delta H_f^\circ$ values → products minus reactants.
- A list of other equations with their $\Delta H$ → Hess's law directly.
- Only bond enthalpies → broken minus formed, as an estimate. Note that this order runs reactants first.

**Invariants**

- Reference-form elements have $\Delta H_f^\circ = 0$.
- Formation equations make exactly 1 mole of product.
- The route does not change $\Delta H$.

**Error traps**

- Forgetting a coefficient.
- Losing a sign when subtracting a negative.
- Using the gas value for a liquid.
- Reading zero as "no energy".
- Confusing standard state with STP.
- Reading $\Delta H^\circ$ as a statement about speed or completeness.

**Coming next:** if heat release does not settle which way a change goes, something else must matter. The next chapter starts with why things spread out.
