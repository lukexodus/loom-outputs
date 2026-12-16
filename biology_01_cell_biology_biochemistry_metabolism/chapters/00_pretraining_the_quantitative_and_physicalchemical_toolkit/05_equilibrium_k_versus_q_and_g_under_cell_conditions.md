## Equilibrium, K versus Q, and ΔG Under Cell Conditions

### Advance Organizer

**Where this sits.** This is the last unit of the physical-chemistry toolkit's thermodynamics thread. The next unit moves to open systems. Everything after that (membrane transport, enzymes, glycolysis, photosynthesis) asks "which way does this go, and what happens if I perturb it?" This unit gives you the tool for the first half of that question.

**What you already have (one line each):**

- **Logs and concentration scales (it01):** a log counts how many tens separate two numbers, so equal steps on a log axis are equal ratios.
- **Thermal motion and barriers (it03):** rate depends exponentially on barrier height and linearly on concentration.
- **The ΔG ledger (it04):** $\Delta G = \Delta H - T\Delta S$ includes the surroundings, and its **sign sets direction, never speed**.
- **Moles and balanced equations (Chemistry 01):** concentration in mol/L (M) counts molecules per volume, and coefficients say how many of each molecule react.

**The problem this unit solves.** Biochemistry tables list a number called ΔG°′ for each reaction, and many are strongly positive (+20 kJ/mol or more). Your it04 rule says positive ΔG means "not spontaneous." Yet cells run many such reactions forward every second. Either the rule is wrong or the table number doesn't mean what it looks like. It's the second one, and this unit shows why.

**Three ideas to introduce:**

1. Dynamic equilibrium, and the constant $K$.
2. The reaction quotient $Q$, which you compare with $K$ to call direction.
3. $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$ as a plug-in rule.

> [!question] Entry Prediction  
> A sealed flask holds a reaction $A \rightleftharpoons B$ at constant temperature. You start with pure $A$. Over time the amount of $B$ rises, then levels off and stops changing. **Predict:** once the amount of $B$ stops changing, have the molecules stopped converting between $A$ and $B$? And would you expect the final amounts of $A$ and $B$ to be equal? Commit to both answers before opening the key.

> [!check]- Answer & Why  
> **No, conversion has not stopped.** Individual molecules keep crossing the barrier in both directions (it03: thermal motion keeps kicking molecules over). The *amount* of $B$ stops changing because $A \to B$ events and $B \to A$ events now happen at the same rate, so each cancels the other.
>
> **No, the amounts need not be equal.** The two directions have different rate constants, so equal *rates* need unequal *amounts*. The next section shows this with numbers. If you predicted "everything stops" or "50/50," those are the two misconceptions this unit repairs.

### Concrete-to-Abstract Model

**Concrete case: a toy flask.**

The numbers below are **constructed for teaching, not measured from a real reaction.**

Take $A \rightleftharpoons B$ with two rules from it03:

- Each $A$ molecule has a chance per second of crossing the barrier to become $B$. We write this chance as the **rate constant** $k_f$ (forward).
- Each $B$ molecule has its own chance per second of crossing back. We call it $k_r$ (reverse).

Because rate scales linearly with concentration:

$$
\text{forward rate} = k_f[A] \qquad \text{reverse rate} = k_r[B]
$$

Let $k_f = 1\ \text{s}^{-1}$ and $k_r = 4\ \text{s}^{-1}$. $B$ molecules escape back four times as easily as $A$ molecules convert. Start with 100 units of $A$ and 0 of $B$, and update in small time steps of $\Delta t = 0.1$ s. Read this short loop, then check the trace table against it.

```python
A, B = 100.0, 0.0
kf, kr, dt = 1.0, 4.0, 0.1
for step in range(6):
    forward = kf * A * dt   # amount of A turning into B this tick
    reverse = kr * B * dt   # amount of B turning into A this tick
    A += reverse - forward
    B += forward - reverse
```

| Step | Forward (A→B) | Reverse (B→A) | Net to B | A after | B after |
| --- | --- | --- | --- | --- | --- |
| start | — | — | — | 100 | 0 |
| 1 | 10.0 | 0.0 | +10.0 | 90.0 | 10.0 |
| 2 | 9.0 | 4.0 | +5.0 | 85.0 | 15.0 |
| 3 | 8.5 | 6.0 | +2.5 | 82.5 | 17.5 |
| 4 | 8.25 | 7.0 | +1.25 | 81.25 | 18.75 |
| 5 | 8.125 | 7.5 | +0.625 | 80.625 | 19.375 |
| 6 | 8.0625 | 7.75 | +0.3125 | 80.31 | 19.69 |

Three things to notice:

- The net change halves each step.
- The curve flattens toward a plateau. This is the same plateau shape you met in it02, though here it appears over *time* rather than over concentration.
- The plateau is where the two rate columns match. That happens at $A = 80$, $B = 20$: forward $= 1 \times 80 = 80$ per second, reverse $= 4 \times 20 = 80$ per second. **Both flows are large, and they are not stopped.** The amounts are 80 versus 20, **not** equal.

**Representational step: the invariant.**

At the plateau the two rates are equal, which lets us solve for the ratio:

$$
k_f[A] = k_r[B] \;\Rightarrow\; \frac{[B]}{[A]} = \frac{k_f}{k_r} = \frac{1}{4} = 0.25
$$

That ratio is the **equilibrium constant**, $K$. It is fixed by the two rate constants (and so by temperature), and it does not depend on where you started. Starting from pure $B$ would slide to the same 80/20 split.

**Abstract step: $Q$ asks "where are we right now?"**

Define the **reaction quotient** $Q$ as the same ratio, but computed from whatever concentrations are present at this moment:

$$
Q = \frac{[B]}{[A]}
$$

For a reaction with several products or reactants, multiply the product concentrations together and divide by the reactant concentrations multiplied together, with each raised to its coefficient from the balanced equation.

Now compare the two numbers:

- $Q < K$: there is too little $B$ relative to equilibrium, so the forward rate beats the reverse rate and net change goes toward $B$.
- $Q > K$: too much $B$, so the reverse rate wins.
- $Q = K$: the rates match and there is no net change.

```mermaid
flowchart TD
    S["Measure current concentrations"] --> Q["Compute Q from them"]
    Q --> C{"Compare Q with K"}
    C -->|"Q less than K"| F["Forward rate wins: net change toward products, G below 0"]
    C -->|"Q equals K"| E["Rates equal: no net change, G equals 0"]
    C -->|"Q greater than K"| R["Reverse rate wins: net change toward reactants, G above 0"]
```

**Connecting to the ΔG ledger.** The ΔG ledger from it04 gives the same answer in energy units:

$$
\Delta G = \Delta G^{\circ\prime} + RT\ln Q
$$

Each symbol:

- **$R$** is the gas constant, $8.314\ \text{J mol}^{-1}\text{K}^{-1}$.
- **$T$** is absolute temperature. This unit uses body temperature, 37 °C = 310 K, so $RT \approx 2.58$ kJ/mol.
- **$\ln Q$** is the natural log of $Q$. It is the same idea as $\log_{10}$ with a different base. Each factor of 10 in $Q$ changes $\ln Q$ by $\ln 10 = 2.303$, so each tenfold change in $Q$ shifts $\Delta G$ by $RT \ln 10 \approx 5.9$ kJ/mol.
- **$\Delta G^{\circ\prime}$** is the value of $\Delta G$ under a defined reference condition: every reactant and product at **1 M**, at pH 7. (pH is a way of stating acidity, defined in a later unit. For now treat "pH 7" as part of the reference label.) At those conditions $Q = 1$, so $\ln Q = 0$ and $\Delta G = \Delta G^{\circ\prime}$. **$\Delta G^{\circ\prime}$ is the value of $\Delta G$ at $Q = 1$, not the value in a cell.** Cells keep most molecules at millimolar or lower concentrations, so the real $Q$ is rarely 1.

At equilibrium $Q = K$ and $\Delta G = 0$. Putting that in the formula gives $\Delta G^{\circ\prime} = -RT\ln K$. So a table value of $\Delta G^{\circ\prime}$ is a disguised $K$:

$$
K = e^{-\Delta G^{\circ\prime}/RT}
$$

### Worked → Faded Practice + Misconception Repair

**Worked example.** The reaction is a generic $A \rightleftharpoons B$ with $\Delta G^{\circ\prime} = +20$ kJ/mol at 37 °C. This is an illustrative value, not a measured reaction. In a cell, $[A] = 1\times10^{-3}$ M and $[B] = 1\times10^{-7}$ M. Does the reaction run forward?

1. **Convert the table value to $K$.** $K = e^{-20/2.58} = e^{-7.76} \approx 4.3\times10^{-4}$.  
   *Why:* a large positive $\Delta G^{\circ\prime}$ means the equilibrium sits far toward $A$. Here equilibrium has about 1 molecule of $B$ per 2,300 of $A$.
2. **Compute $Q$ from the cell's concentrations.** $Q = \dfrac{[B]}{[A]} = \dfrac{10^{-7}}{10^{-3}} = 1\times10^{-4}$.  
   *Why:* $Q$ uses what is actually present, not the 1 M reference.
3. **Compare.** $Q = 1\times10^{-4} < K = 4.3\times10^{-4}$, so the forward rate beats the reverse rate.  
   *Why:* there is less $B$ than equilibrium would hold, so few $B$ molecules are available to run backward.
4. **Plug into the ledger as a check.** $\ln(10^{-4}) = -9.21$, so $RT\ln Q = 2.58 \times (-9.21) = -23.7$ kJ/mol, and $\Delta G = +20 - 23.7 = -3.7$ kJ/mol.  
   *Why:* $Q$ is four tenfold steps below 1, so $\Delta G$ is four steps of 5.9 kJ/mol more negative than $\Delta G^{\circ\prime}$.
5. **Check agreement.** $Q < K$ and $\Delta G < 0$ both say forward. They must agree, because they are the same statement in two units.

**Representational view.** On a log scale, equal steps in $Q$ are equal steps in $\Delta G$:

| $Q$ | $\ln Q$ | $RT\ln Q$ (kJ/mol) | $\Delta G$ (kJ/mol) | Direction |
| --- | --- | --- | --- | --- |
| 1 (reference) | 0 | 0 | +20.0 | reverse |
| $10^{-1}$ | −2.30 | −5.9 | +14.1 | reverse |
| $10^{-2}$ | −4.61 | −11.9 | +8.1 | reverse |
| $10^{-3}$ | −6.91 | −17.8 | +2.2 | reverse |
| $4.3\times10^{-4}$ ($=K$) | −7.76 | −20.0 | 0 | none |
| $10^{-4}$ | −9.21 | −23.7 | −3.7 | forward |
| $10^{-5}$ | −11.51 | −29.7 | −9.7 | forward |

To run this reaction forward, $Q$ must fall about 3.4 tenfold steps below 1 (since $20/5.9 \approx 3.4$). **The reaction is pulled forward by keeping product low, not by changing $\Delta G^{\circ\prime}$.** In a closed flask $B$ would pile up and $Q$ would rise back to $K$. A cell can hold $Q$ low only if something keeps removing $B$, which is the subject of the next unit.

> [!question] Faded Step  
> Same reaction ($\Delta G^{\circ\prime} = +20$ kJ/mol, $K \approx 4.3\times10^{-4}$, 37 °C). A different cell compartment has $[A] = 2\times10^{-3}$ M and $[B] = 2\times10^{-6}$ M.
>
> 1. Compute $Q$. *(Given: $K$ is already known.)*
> 2. Compare $Q$ with $K$ and call the direction.
> 3. Compute $\Delta G$ using the plug-in rule (or the table above) and confirm it agrees with step 2.

> [!check]- Answer & Why
>
> 1. $Q = \dfrac{2\times10^{-6}}{2\times10^{-3}} = 1\times10^{-3}$. The concentrations are 2× bigger each, but only their *ratio* enters $Q$.
> 2. $Q = 10^{-3} > K = 4.3\times10^{-4}$, so the **reverse** direction wins: net conversion of $B$ back into $A$. Even though $Q$ is small, it isn't small enough.
> 3. $\Delta G = 20 + 2.58\ln(10^{-3}) = 20 - 17.8 = +2.2$ kJ/mol. This is positive, which agrees with the reverse call.
>
> The lesson is that "low product" is not enough. $Q$ must be below the specific $K$ set by $\Delta G^{\circ\prime}$.

**A real case.** The glycolysis enzyme aldolase splits fructose 1,6-bisphosphate into two 3-carbon pieces, so its $Q$ is $[\text{DHAP}][\text{G3P}]/[\text{FBP}]$. Its ΔG°′ is about +23.9 kJ/mol, yet under physiological conditions in red blood cells its ΔG falls close to zero, reported as −0.23 kJ/mol. Tabulated ΔG°′ values differ slightly between sources (+23.8 versus +23.9), and the in-cell ΔG also varies between tables, so treat these as approximate. One source illustrates the dilution effect: at the 1 M standard state $Q = 1$, but diluting each species 1000-fold drops $Q$ to $10^{-3}$ for this reaction. By the plug-in rule that alone moves $\Delta G$ from about +23.8 to about +6 kJ/mol (my arithmetic: $23.8 - 17.8$). Further shift comes from the real ratio of product to reactant. The mechanism is the one in the worked example: **$\Delta G^{\circ\prime}$ is a reference point, and the cell's $Q$ moves you away from it.** [Wikipedia](https://en.wikipedia.org/wiki/Aldolase_B)[chem.fsu.edu](https://chem.fsu.edu/~rlight/4053s01/Lectures/Chapter19.pdf)

**Misconception repair.**

| Misconception | What the evidence in this unit shows |
| --- | --- |
| "At equilibrium nothing happens, or the concentrations are equal." | The trace table ends with forward and reverse flows of 8 units per tick each, so both directions continue. The amounts are 80 versus 20 because $K = k_f/k_r = 0.25$ fixes the *ratio*, not equality. |
| "A positive ΔG°′ means the reaction can never go forward." | $\Delta G^{\circ\prime}$ is $\Delta G$ at $Q = 1$ (everything at 1 M). In the worked example, $Q = 10^{-4}$ gives $\Delta G = -3.7$ kJ/mol, so the reaction runs forward. Aldolase is the real-world version. |

**Boundary conditions (when this model works and when it breaks):**

- **Concentrations stand in for activities.** In dilute solutions, concentration is a good proxy for how "available" a molecule is. In crowded or concentrated solutions, including parts of the inside of a cell, this approximation can fail [Inference: how large the error is in a given compartment depends on the system].
- **Tabulated ΔG°′ values are usually reported near 25 °C**, where each 5.7 kJ/mol corresponds to a tenfold change (about 5.7 kJ/mol per factor of ten in K at 25 °C). Applying them at 37 °C, as this unit does, is a small approximation [Inference]. [scribd](https://www.scribd.com/document/292141985/5690090404-ftp)
- **Direction only.** $K$, $Q$ and $\Delta G$ say where a reaction is headed and where it would stop, not how fast it gets there. Lowering the barrier lowers it for both directions, so $k_f$ and $k_r$ both grow and $K = k_f/k_r$ does not change.
- **Closed flask versus cell.** The equilibrium in this unit is a closed-flask result. A cell holds $Q$ low only by continually removing product, which is a different kind of system (next unit).

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A different reaction, $C \rightleftharpoons D$, has $\Delta G^{\circ\prime} = -10$ kJ/mol at 37 °C ($RT \approx 2.58$ kJ/mol). In some compartment, $[C] = 1\times10^{-4}$ M and $[D] = 1\times10^{-2}$ M.
>
> 1. Compute $K$ for this reaction.
> 2. Compute $Q$ and call the direction by comparing it with $K$.
> 3. Compute $\Delta G$ and confirm it agrees with step 2.
> 4. In your own words, explain why the flask table in this unit ended at 80/20 with both rate columns equal, rather than at 50/50 or with the flows stopped. Then say whether a molecule that lowers the shared barrier would change the final 80/20 split.

> [!check]- Answer & Why
>
> 1. $K = e^{10/2.58} = e^{3.88} \approx 48$. A negative $\Delta G^{\circ\prime}$ means the equilibrium favors $D$, by about 48 to 1.
> 2. $Q = \dfrac{10^{-2}}{10^{-4}} = 100$. Since $Q = 100 > K \approx 48$, there is too much $D$ relative to equilibrium, so the **reverse** direction wins, converting $D$ back into $C$.
> 3. $\Delta G = -10 + 2.58\ln(100) = -10 + 2.58 \times 4.605 = -10 + 11.9 = +1.9$ kJ/mol. This is positive, which agrees with the reverse call.
>
> **Why this matters:** the misconception repair works in both directions. A negative $\Delta G^{\circ\prime}$ doesn't guarantee forward motion either, because $Q$ decides, not the reference value alone.
>
> 4. Each $A \to B$ event and each $B \to A$ event is a molecule crossing the same barrier. Their rates are $k_f[A]$ and $k_r[B]$. Net change continues until those two rates are equal, which happens at $[B]/[A] = k_f/k_r = K = 0.25$, or 80/20 for 100 total units. At that point both flows are still running, at 8 units per tick each, so the conversions never stop. They just cancel. A shared lower barrier speeds up both $k_f$ and $k_r$ equally, so their ratio $K$, and hence the final split, is unchanged. Only the time to reach it shrinks.

### Retention Anchors

**Core primitives**

- **Dynamic equilibrium:** forward rate $=$ reverse rate, with both still running. It is not "nothing happens."
- **$K$:** the ratio $k_f/k_r$ (for $A \rightleftharpoons B$, $[B]/[A]$ at equilibrium). It is fixed by temperature and the reaction, not by the starting amounts.
- **$Q$:** the same ratio computed from the concentrations you have right now.
- **$\Delta G^{\circ\prime}$:** $\Delta G$ at $Q = 1$ (all species at 1 M, pH 7). It is a reference value, not what a cell experiences.

**Causal edges**

- $Q < K$ → forward rate wins → $\Delta G < 0$ → net change toward products.
- $Q > K$ → reverse rate wins → $\Delta G > 0$ → net change toward reactants.
- Keeping product low pushes $Q$ below $K$, so a positive-$\Delta G^{\circ\prime}$ reaction can run forward.
- Each tenfold change in $Q$ shifts $\Delta G$ by about 5.9 kJ/mol at 37 °C.
- $\Delta G^{\circ\prime} = -RT\ln K$: the table value and $K$ carry the same information.

**Boundary conditions**

- Concentrations substitute for activities, which fails in crowded or concentrated solutions.
- Tabulated $\Delta G^{\circ\prime}$ values are usually near 25 °C, so using them at 37 °C is approximate.
- $K$, $Q$ and $\Delta G$ give direction and the stopping point, never speed. Lowering the barrier leaves $K$ unchanged.
- A closed flask drifts to $Q = K$. Holding $Q$ below $K$ in a cell requires continual removal of product, which the next unit treats.
