## The Nernst Equation

### Advance Organizer

**Goal:** Predict a cell's voltage when concentrations are *not* the standard 1 M, and predict how that voltage drifts as the cell discharges until it reaches zero.

**Where this applies:** Any galvanic cell (a cell that makes electrical energy from a spontaneous reaction) whose solutions are not exactly 1 M, or a cell whose two halves are chemically identical.

**What you already have (one-line refreshers):**

- *Linking voltage, free energy, and K:* $\Delta G^\circ = -nFE^\circ$ and $\Delta G^\circ = -RT\ln K$, so a cell's standard voltage and its equilibrium constant describe the same thing.
- *Q versus K (Le Châtelier):* The reaction quotient $Q$ measures where the mixture is right now. If $Q < K$ the reaction runs forward, and if $Q > K$ it runs backward. Disturbing a mixture moves $Q$ while $K$ stays fixed.

**Three new ideas:** the Nernst equation, concentration cells, and why a cell's voltage is exactly zero at equilibrium.

---

> [!question] Entry Prediction  
> A zinc–copper cell, $\text{Zn}(s) + \text{Cu}^{2+}(aq) \rightarrow \text{Zn}^{2+}(aq) + \text{Cu}(s)$, reads $E^\circ = 1.10$ V when both ion solutions are 1.0 M. Now you dilute the $\text{Zn}^{2+}$ solution to 0.010 M and leave $\text{Cu}^{2+}$ at 1.0 M. Will the voltage be higher than, lower than, or equal to 1.10 V? Give a reason using $Q$ and $K$ only. Your first instinct may be "1.10 V, since $E^\circ$ is a property of zinc and copper."

> [!check]- Answer & Why  
> **Higher** (about 1.16 V, computed below). Diluting the product $\text{Zn}^{2+}$ makes $Q = [\text{Zn}^{2+}]/[\text{Cu}^{2+}]$ *smaller*, so the mixture sits farther from equilibrium ($Q$ moves further below $K$). A mixture further from equilibrium has more "downhill" left, meaning more free energy to release per mole of electrons, which shows up as more voltage. $E^\circ$ is the voltage at one special point ($Q = 1$), not a constant for the metal pair.

---

### Conceptual Why + Worked Example

#### Why the equation has this form

Start with a relation you already know, $\Delta G = \Delta G^\circ + RT\ln Q$. Here $\ln$ is the natural logarithm, the inverse of $e^x$.

Voltage is energy per unit charge, so the maximum electrical work per mole of reaction is the charge moved times the voltage. The charge is $nF$, where $n$ is the moles of electrons in the balanced equation and $F = 96485$ C/mol is the charge on one mole of electrons. This is the same link as $\Delta G^\circ = -nFE^\circ$, now applied to *actual* conditions:

$$
\Delta G = -nFE \qquad\text{and}\qquad \Delta G^\circ = -nFE^\circ
$$

Substitute both into the first equation and divide by $-nF$:

$$
-nFE = -nFE^\circ + RT\ln Q \;\;\Longrightarrow\;\; \boxed{E = E^\circ - \frac{RT}{nF}\ln Q}
$$

This is the **Nernst equation**. $E$ is the actual cell voltage, $E^\circ$ is the standard voltage, and $Q$ is the reaction quotient written exactly as in your equilibrium work (products over reactants, coefficients as exponents, solids and pure liquids left out).

At 298 K, $RT/F = (8.314)(298.15)/96485 = 0.02569$ V. Converting $\ln$ to $\log_{10}$ (multiply by 2.303) gives the working form:

$$
E = E^\circ - \frac{0.05916\ \text{V}}{n}\log_{10} Q \qquad (298\text{ K})
$$

#### What the sign of $\ln Q$ does

| Condition | $\ln Q$ | Result | Meaning |
| --- | --- | --- | --- |
| $Q < 1$ | negative | $E > E^\circ$ | more reactant-rich than standard, more drive |
| $Q = 1$ | 0 | $E = E^\circ$ | the standard-state point |
| $Q > 1$ | positive | $E < E^\circ$ | more product-rich, less drive |
| $Q = K$ | $\ln K$ | $E = 0$ | equilibrium, no net drive |

#### Worked Example (complete, with rationale)

**System:** $\text{Zn}(s)\,|\,\text{Zn}^{2+}(0.010\text{ M})\,\|\,\text{Cu}^{2+}(1.0\text{ M})\,|\,\text{Cu}(s)$ at 298 K. Reduction potentials: $\text{Cu}^{2+}/\text{Cu} = +0.34$ V and $\text{Zn}^{2+}/\text{Zn} = -0.76$ V.

1. **Write the overall reaction.** $\text{Zn} + \text{Cu}^{2+} \rightarrow \text{Zn}^{2+} + \text{Cu}$. *Rationale:* Zinc is the anode (oxidized) and copper the cathode (reduced). $Q$ must be written for this exact equation.
2. **Find $E^\circ$.** $E^\circ = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}} = 0.34 - (-0.76) = 1.10$ V. *Rationale:* This is the voltage at $Q = 1$, the Nernst starting line.
3. **Find $n$.** Zn loses 2 electrons and Cu²⁺ gains 2, so $n = 2$. *Rationale:* $n$ is the electrons transferred in the equation as written. It sets how strongly concentration changes move the voltage, because more electrons per event means more charge carried per unit of free energy.
4. **Find $Q$.** $Q = [\text{Zn}^{2+}]/[\text{Cu}^{2+}] = 0.010/1.0 = 0.010$. *Rationale:* Solids (Zn, Cu) have activity 1 and drop out.
5. **Substitute.** $\log_{10}(0.010) = -2$, so  
   $E = 1.10 - \frac{0.05916}{2}(-2) = 1.10 + 0.0592 = 1.159\ \text{V}$.
6. **Sanity check.** $Q < 1$ should give $E > E^\circ$, and $1.16 > 1.10$. This matches the entry prediction.

---

### Drift During Discharge

As the cell runs, reactant is consumed and product is made, so $Q$ only grows. Every discharging cell therefore slides down the Nernst curve.

```mermaid
flowchart TD
    A["Cell delivers current:<br/>reactants used, products made"] --> B["Q increases"]
    B --> C["ln Q increases"]
    C --> D["E = E° − (RT/nF)·ln Q decreases"]
    D --> E{"Has Q reached K?"}
    E -->|"No"| A
    E -->|"Yes"| F["E = 0<br/>dynamic equilibrium, no net driving force"]
```

For the Zn–Cu cell ($E^\circ = 1.10$ V, $n = 2$) at 298 K:

| $Q$ | $\log_{10}Q$ | $E$ (V) |
| --- | --- | --- |
| 0.010 | −2 | 1.159 |
| 1 | 0 | 1.100 |
| 100 | 2 | 1.041 |
| $10^{10}$ | 10 | 0.804 |
| $10^{20}$ | 20 | 0.508 |
| $K \approx 10^{37}$ | 37.2 | 0.000 |

Notice that $K$ comes from $\log K = nE^\circ/0.05916 = 2.20/0.05916 = 37.2$. Setting $E = 0$ in the Nernst equation gives $E^\circ = \frac{RT}{nF}\ln K$, which is the same $\Delta G^\circ = -RT\ln K$ relation you already trust, so the two ideas agree.

> [!warning] Misconception refuted: "A dead battery has run out of electrons"  
> Electrons are not a fuel stored in the battery. The metal electrodes and wire are always full of electrons, and each half-reaction supplies or absorbs them as needed. What gets used up is the *chemical imbalance*: reactants shrink, products grow, and $Q$ climbs toward $K$. A "dead" cell is one where $E$ has fallen to or near 0, so there is no free energy left to turn into work.

---

### Concentration Cells

#### Concrete first

Build a cell with the *same* metal and the *same* ion on both sides, differing only in concentration:

$\text{Cu}(s)\,|\,\text{Cu}^{2+}(0.0010\text{ M})\,\|\,\text{Cu}^{2+}(1.0\text{ M})\,|\,\text{Cu}(s)$

Because both half-cells are $\text{Cu}^{2+}/\text{Cu}$, $E^\circ = 0.34 - 0.34 = 0$ V. A common guess is "zero standard voltage means no voltage." Test that guess with the Nernst equation.

**Which side is which?** The cell pushes toward equal concentrations, so the concentrated side loses ions by plating them onto the electrode (reduction, cathode) and the dilute side gains ions by dissolving copper (oxidation, anode).

|  | Dilute side (0.0010 M) | Concentrated side (1.0 M) |
| --- | --- | --- |
| Role | Anode | Cathode |
| Half-reaction | $\text{Cu} \rightarrow \text{Cu}^{2+} + 2e^-$ | $\text{Cu}^{2+} + 2e^- \rightarrow \text{Cu}$ |
| Effect | Ion concentration rises | Ion concentration falls |

Overall, $\text{Cu}^{2+}(\text{conc}) \rightarrow \text{Cu}^{2+}(\text{dilute})$, so $Q = [\text{dilute}]/[\text{conc}] = 0.0010/1.0 = 10^{-3}$ and $n = 2$.

$$
E = 0 - \frac{0.05916}{2}\log_{10}(10^{-3}) = +0.0887\ \text{V} \approx 0.089\ \text{V}
$$

> [!warning] Misconception refuted: "$E^\circ = 0$ means a concentration cell gives no voltage"  
> $E^\circ$ is the voltage *at $Q = 1$*. Here $Q = 10^{-3}$, so the $-\frac{RT}{nF}\ln Q$ term supplies the whole voltage. The driving force is the entropy gained when ions spread from concentrated to dilute (recall $\Delta S$ from mixing and dissolving), not a difference in metals.

#### Zero voltage at equilibrium

As this cell runs, the dilute side rises and the concentrated side falls until both reach the same concentration (assuming equal volumes, the average). Then $Q = 1 = K$ (for a concentration cell $\Delta G^\circ = 0$, so $K = 1$) and $E = 0$. This is a **dynamic** equilibrium: electrons still exchange at each electrode, but the forward and reverse rates are equal, so the net current is zero.

---

### Faded Example

**System (298 K):** $\text{Cu}(s) + 2\text{Ag}^+(aq) \rightarrow \text{Cu}^{2+}(aq) + 2\text{Ag}(s)$ with $[\text{Cu}^{2+}] = 0.10$ M and $[\text{Ag}^+] = 0.010$ M. Given $E^\circ(\text{Ag}^+/\text{Ag}) = +0.80$ V and $E^\circ(\text{Cu}^{2+}/\text{Cu}) = +0.34$ V.

1. **$E^\circ$:** $0.80 - 0.34 = 0.46$ V *(done for you)*.
2. **$n$:** The balanced equation transfers ____ electrons.
3. **$Q$:** Write $Q$ with the correct exponent, then evaluate it: ____.
4. **Substitute** into $E = E^\circ - \frac{0.05916}{n}\log_{10}Q$: ____.
5. **Check:** Is $E$ above or below $E^\circ$, and does that match $Q$ versus 1?

> [!question] Fill in steps 2–5 before opening the key.

> [!check]- Answer & Why  
> 2. $n = 2$: $\text{Cu} \rightarrow \text{Cu}^{2+} + 2e^-$ and $2\text{Ag}^+ + 2e^- \rightarrow 2\text{Ag}$. Each silver ion carries one electron, but the equation as written has *two* silver ions, so $n$ counts electrons in the whole balanced equation.  
> 3. $Q = [\text{Cu}^{2+}]/[\text{Ag}^+]^2 = 0.10/(0.010)^2 = 0.10/(1.0\times10^{-4}) = 1.0\times10^{3}$. The coefficient 2 on $\text{Ag}^+$ becomes an exponent, and the solids are omitted.  
> 4. $\log_{10}Q = 3$, so $E = 0.46 - (0.05916/2)(3) = 0.46 - 0.0887 = 0.371$ V ($\approx 0.37$ V).  
> 5. $E < E^\circ$ because $Q = 10^3 > 1$. The cell is product-heavy relative to its dilute reactant, so there is less drive than at standard conditions. A common slip is using $n = 1$ because "silver is +1," which would double the drop. Another is forgetting the square on $[\text{Ag}^+]$.

---

### Boundary Conditions & Failure Modes

**1. It describes voltage at essentially zero current.** The Nernst voltage is what a voltmeter that draws almost no current reads. When a real battery powers a device, resistance inside the battery wastes some energy as heat, so the voltage across its terminals reads lower. [Inference] This is also part of why real batteries stop being useful before the ideal $E$ reaches 0.

**2. Accuracy fades in concentrated solutions.** The equation assumes each ion acts independently, so its effective concentration (its *activity*) equals its molarity. In concentrated solutions, ions crowd and attract each other, so effective concentrations differ from molarities and predicted voltages drift from measured ones. Treat $Q$ built from molarities as trustworthy in dilute solutions.

**3. $Q$ includes only dissolved species and gases.** Solid electrodes and pure liquids contribute 1.

**4. Rewriting the equation must not change $E$.** Double the Zn–Cu equation and $n$ becomes 4 while $Q$ becomes $Q^2$. The factor $\frac{1}{4}\ln Q^2 = \frac{1}{2}\ln Q$ cancels, so $E$ is unchanged. Potential does not scale with coefficients, but $n$ and the exponents in $Q$ must be consistent with each other.

**5. Temperature.** The $0.05916$ shortcut holds only near 298 K. At other temperatures use $RT/nF$ directly.

#### Thermodynamic versus kinetic control

The Nernst equation is a **thermodynamic** statement: it says how far downhill the reaction is and in which direction. It says nothing about *speed*. A new battery on a shelf may read 1.5 V yet barely change for years. The reaction is downhill, but the half-cells are separated and no electron path exists, so it is *metastable*: kinetically blocked, not thermodynamically finished. Only when you connect a wire do the electrons get a low-barrier route, and then the **lowest barrier wins** the race. Equilibrium ($E = 0$) is where the Gibbs energy along the reaction is at its minimum. It is a balance, not a halt, which is why "dead" cannot mean "nothing is happening."

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A (unassisted)  
> A Zn–Cu cell at 298 K has $[\text{Zn}^{2+}] = 0.50$ M and $[\text{Cu}^{2+}] = 0.0020$ M. Using $E^\circ = 1.10$ V and $n = 2$, find $E$ and say whether it is above or below $E^\circ$ and why.
>
> **Part B (transfer)**  
> Two silver electrodes dip into $\text{Ag}^+$ solutions of 0.0010 M and 0.10 M, joined by a salt bridge and a wire. Assume equal volumes.  
> (i) What is $E^\circ$?  
> (ii) Which side is the cathode?  
> (iii) Find the initial voltage.  
> (iv) What are the concentrations and the voltage after the cell has fully equalized, and what is $K$?

> [!check]- Answer & Why  
> **Part A.** $Q = 0.50/0.0020 = 250$, $\log_{10}Q = 2.398$.  
> $E = 1.10 - (0.05916/2)(2.398) = 1.10 - 0.0709 = 1.029$ V ($\approx 1.03$ V).  
> It is below $E^\circ$ because $Q = 250 > 1$: the mixture is product-rich, so less drive remains.
>
> **Part B.**  
> (i) $E^\circ = 0$ V, since both half-cells are $\text{Ag}^+/\text{Ag}$.  
> (ii) The cathode is the 0.10 M side. Reduction consumes $\text{Ag}^+$ there, pushing concentrations toward each other. The 0.0010 M side is the anode.  
> (iii) The overall change is $\text{Ag}^+(\text{conc}) \rightarrow \text{Ag}^+(\text{dilute})$, so $Q = 0.0010/0.10 = 0.010$, and $n = 1$ (one electron per silver). $E = 0 - 0.05916\log_{10}(0.010) = +0.118$ V. This also refutes the idea that $E^\circ = 0$ means no voltage.  
> (iv) Equal volumes give $(0.0010 + 0.10)/2 = 0.0505$ M on both sides. Then $Q = 1$, and since $\Delta G^\circ = 0$, $K = 1$. $E = 0$ because the cell has reached equilibrium, even though plenty of silver and silver ion remain. Nothing "ran out"; the concentration difference was used up.

---

### Retention Anchors

**Decision triggers**

- Concentrations are not 1 M, or a cell is described "after running for a while" → use $E = E^\circ - \frac{RT}{nF}\ln Q$.
- Same metal and same ion on both sides → $E^\circ = 0$, a concentration cell. The *more concentrated* side is the cathode, and the voltage comes entirely from $\ln Q$.
- A cell reads 0 V after long use → $Q = K$, equilibrium reached.

**Invariants**

- $E^\circ$ never depends on concentration. $E$ depends on $Q$, $n$, and $T$.
- $Q < 1$ raises $E$ above $E^\circ$, $Q > 1$ lowers it, and $Q = K$ gives exactly 0.
- Changing the coefficients changes $n$ and the exponents in $Q$ together, and $E$ stays the same.

**Common error traps**

- Using $\ln$ with 0.05916. That constant pairs with $\log_{10}$. Use $RT/nF$ with $\ln$.
- Flipping $Q$ (reactants over products) and getting the wrong sign of the shift.
- Taking $n$ from an ion's charge instead of from the balanced equation.
- Leaving out exponents, or including solids in $Q$.
- Saying "no electrons left" about a dead cell, or "$E^\circ = 0$ so no voltage" about a concentration cell.
- Confusing "large positive $E$" with "fast." $E$ speaks to direction and extent, and speed belongs to kinetics.
