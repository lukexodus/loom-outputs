## Writing and Transforming K

### Advance Organizer

**Where you are.** Chapter 6 is about chemical equilibrium. In the last unit you saw that in a closed container a reversible reaction reaches a *dynamic equilibrium*: forward and reverse rates are equal, so concentrations stop changing even though molecules keep reacting.

**What you already have.** A square bracket like $[\text{NH}_3]$ means *molarity* (moles of that species per litre of solution). For gases we can use *partial pressure* $P$ (the pressure that gas would exert alone) in place of molarity. For a single elementary reaction, the earlier result was $K = k_f/k_r$, the ratio of the forward and reverse rate constants.

**The problem this unit solves.** Equilibrium mixtures of the same reaction at the same temperature can contain very different amounts of each species, yet one number, $K$, stays fixed. You need to be able to:

1. Write the expression for $K$ from *any* balanced equation, including ones that contain solids and pure liquids.
2. Compute the $K$ of a rewritten equation (reversed, scaled, or added to another) without redoing any experiment.

This is the same bookkeeping game you played with $\Delta H$ and Hess's law, with a twist: $\Delta H$ values *add*, while $K$ values *multiply*.

> [!question] Entry Prediction  
> Two identical sealed flasks are heated to the same temperature, $800\,^\circ\text{C}$. Flask 1 starts with 1 g of solid $\text{CaCO}_3$ and flask 2 starts with 10 g. Both are evacuated first, so the only gas that can appear is the $\text{CO}_2$ from
>
> $$
> \text{CaCO}_3(s) \rightleftharpoons \text{CaO}(s) + \text{CO}_2(g)
> $$
>
> Some solid remains in both flasks when each reaches equilibrium. Predict: is the equilibrium $\text{CO}_2$ pressure in flask 2 about the same as, about 10 times, or less than in flask 1? Commit to an answer and a reason before opening the key.

> [!check]- Answer & Why  
> **About the same.** At a fixed temperature, the equilibrium $\text{CO}_2$ pressure is a property of the reaction, not of how much solid is present. More solid gives the reaction a larger reservoir to draw from, but not a different balance point. Once solid is there, only the gas has a pressure to talk about. The rest of this unit shows why the solids drop out of $K$.

---

### Concrete-to-Abstract Model

#### Step 1 — A grounded case: ammonia

Take $\text{N}_2(g) + 3\,\text{H}_2(g) \rightleftharpoons 2\,\text{NH}_3(g)$. In sealed vessels at $25\,^\circ\text{C}$, chemists measure the equilibrium partial pressures (each in bars) from several different starting mixtures. The individual values differ from vessel to vessel. But if you compute the ratio

$$
\frac{P_{\text{NH}_3}^{\,2}}{P_{\text{N}_2}\,P_{\text{H}_2}^{\,3}}
$$

using each vessel's equilibrium values, the result is the same number every time, about $6\times10^{5}$. That constant is $K$.

Notice the pattern in the ratio:

- Products go on top, reactants on the bottom.
- Each species is raised to the power of its **coefficient** in the balanced equation.

#### Step 2 — The general rule (the abstraction)

For $a\,\text{A} + b\,\text{B} \rightleftharpoons c\,\text{C} + d\,\text{D}$, at equilibrium:

$$
K = \frac{[\text{C}]^{c}\,[\text{D}]^{d}}{[\text{A}]^{a}\,[\text{B}]^{b}}
$$

Use molarity for dissolved species and partial pressure for gases. Two points need care:

- **The exponents come from the balanced equation, not from experiments.** In the rate-law unit, the exponents $m$ and $n$ had to be measured and could not be read off the equation. For $K$, the equation as written fixes the exponents. This is true even when the actual mechanism is different.
- **$K$ describes the equation as you wrote it.** Change the equation and you change $K$. Step 4 shows exactly how.

*Default adopted here:* $K$ is quoted as a unitless number. Each concentration is understood as "relative to a 1 M reference" and each pressure as "relative to 1 bar." The reason for this is next.

#### Step 3 — Solids and pure liquids count as 1

The bracket really stands for **activity**: how strongly a species "counts" in the balance, measured against a reference state. For a dilute solute or a near-ideal gas, activity is numerically about the same as molarity or bar, so we use those. A **pure solid or pure liquid** is different: its density, and hence its amount per unit volume, is fixed by what it is. A second gram of solid carries along its own extra volume, so the "concentration" of the solid does not change. By convention its activity is **1**, and it multiplies the expression by 1.

So for $\text{CaCO}_3(s) \rightleftharpoons \text{CaO}(s) + \text{CO}_2(g)$:

$$
K = P_{\text{CO}_2}
$$

Both solids vanish from the expression. That is why your entry flasks agree: the pressure of $\text{CO}_2$ must equal $K$ in both, and $K$ depends only on temperature. Likewise, for $\text{Br}_2(l) \rightleftharpoons \text{Br}_2(g)$, $K = P_{\text{Br}_2}$, the vapor pressure of bromine.

A reaction with species in more than one phase (solid with gas, say) is called **heterogeneous**; one with everything in a single phase is **homogeneous**.

**Boundary condition:** a solid has to be *present* at equilibrium. If all the $\text{CaCO}_3$ has already been used up, there is no equilibrium to describe, and $P_{\text{CO}_2}$ is no longer fixed at $K$.

#### Step 4 — How K transforms (structure)

```mermaid
flowchart TD
    E["Equation as written<br/>constant = K"]
    R["Reverse the equation<br/>new constant = 1/K"]
    S["Multiply all coefficients by n<br/>new constant = K^n"]
    A["Add equation 1 + equation 2<br/>new constant = K1 × K2"]
    E --> R
    E --> S
    E --> A
    R -.->|"ΔH analogue: flips sign"| H1["Hess: reverse → −ΔH"]
    S -.->|"ΔH analogue: scales"| H2["Hess: scale → n·ΔH"]
    A -.->|"ΔH analogue: adds"| H3["Hess: add → ΔH1 + ΔH2"]
```

Why each rule holds:

| Operation | What happens to the expression | Result |
| --- | --- | --- |
| **Reverse** | Products and reactants swap places, so the fraction flips | $K_{\text{new}} = 1/K$ |
| **Multiply by $n$** | Every exponent is multiplied by $n$ | $K_{\text{new}} = K^{\,n}$ |
| **Add two equations** | Species that appear on opposite sides cancel when you multiply the two expressions | $K_{\text{new}} = K_1 K_2$ |

The "add" row deserves one fully traced case, since it relies on one more fact: at equilibrium, *every* step is at balance at the same moment, with the same concentrations.

$$
\text{N}_2 + \text{O}_2 \rightleftharpoons 2\,\text{NO} \qquad K_1 = \frac{[\text{NO}]^2}{[\text{N}_2][\text{O}_2]}
$$

$$
2\,\text{NO} + \text{O}_2 \rightleftharpoons 2\,\text{NO}_2 \qquad K_2 = \frac{[\text{NO}_2]^2}{[\text{NO}]^2[\text{O}_2]}
$$

Multiply them: $[\text{NO}]^2$ is on top of one and underneath the other and cancels, leaving

$$
K_1K_2 = \frac{[\text{NO}_2]^2}{[\text{N}_2][\text{O}_2]^2},
$$

which is exactly $K$ for the sum $\text{N}_2 + 2\,\text{O}_2 \rightleftharpoons 2\,\text{NO}_2$.

**A link to the logs you know.** Reversing, scaling, and adding act on $\ln K$ in exactly the way they act on $\Delta H$: flip the sign, multiply by $n$, add. That follows from the log rules (products add, powers multiply). A later unit will show that this parallel is no accident.

The invariant you can carry forward: **$K$ is a function of the *equation as written* at a given temperature; $K$ values of related equations are tied together by reciprocal, power, and product.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A — Writing K for a heterogeneous reaction

Write $K$ for $\text{Fe}_3\text{O}_4(s) + 4\,\text{H}_2(g) \rightleftharpoons 3\,\text{Fe}(s) + 4\,\text{H}_2\text{O}(g)$.

1. **Label each phase.** $\text{Fe}_3\text{O}_4$ is a solid, $\text{H}_2$ is a gas, $\text{Fe}$ is a solid, $\text{H}_2\text{O}$ is a gas. *Reason:* only gases and dissolved species have an amount-dependent activity.
2. **Set the two solids to 1.** $\text{Fe}_3\text{O}_4$ and $\text{Fe}$ contribute a factor of 1 and are omitted.
3. **Products over reactants, gases only.** Products on top: $\text{H}_2\text{O}$. Reactants on the bottom: $\text{H}_2$.
4. **Apply coefficients as exponents.** Both gases have coefficient 4.

$$
K = \frac{P_{\text{H}_2\text{O}}^{\,4}}{P_{\text{H}_2}^{\,4}}
$$

*Check:* the coefficient 3 on $\text{Fe}$ does **not** appear, because Fe is a solid. Only what is in the expression gets an exponent.

#### Faded Example A′ — Your turn on one step

Write $K$ for $\text{C}(s) + \text{CO}_2(g) \rightleftharpoons 2\,\text{CO}(g)$. The first three steps are done for you: carbon is a solid and is omitted; $\text{CO}$ is the only product; $\text{CO}_2$ is the only gas reactant.

> [!question]  
> Complete the last step: write $K$ with the correct exponents.

> [!check]- Answer & Why  
> $K = \dfrac{P_{\text{CO}}^{\,2}}{P_{\text{CO}_2}}$. The coefficient 2 on $\text{CO}$ becomes its exponent, and the coefficient of $\text{CO}_2$ is 1, so it is not shown. Carbon is not in the expression because it is a pure solid and its activity is 1.

#### Worked Example B — Transforming K

Given (at $25\,^\circ\text{C}$): $\text{N}_2 + 3\,\text{H}_2 \rightleftharpoons 2\,\text{NH}_3$, $K \approx 6\times10^{5}$. Find $K'$ for $\text{NH}_3 \rightleftharpoons \tfrac12\text{N}_2 + \tfrac32\text{H}_2$.

1. **Compare the target to the given.** The target has $\text{NH}_3$ on the left, so it is the **reverse** of the given. It also has coefficients half as large, so it is **scaled by $\tfrac12$**.
2. **Reverse first.** $2\,\text{NH}_3 \rightleftharpoons \text{N}_2 + 3\,\text{H}_2$ has $K_{\text{rev}} = 1/(6\times10^{5}) \approx 1.7\times10^{-6}$.
3. **Scale by $\tfrac12$.** $K' = (K_{\text{rev}})^{1/2} = (1.7\times10^{-6})^{1/2} \approx 1.3\times10^{-3}$.

*Check on sizes:* the original equation strongly favored $\text{NH}_3$ ($K \gg 1$). Its reverse favors the elements ($K \ll 1$), and so does the target. The sign of the effect matches.

#### Faded Example B′ — Add the equations

Illustrative round numbers (not measured data) at a fixed temperature:

- (1) $\text{C}(s) + \text{H}_2\text{O}(g) \rightleftharpoons \text{CO}(g) + \text{H}_2(g)$, $K_1 = 1\times10^{-16}$
- (2) $\text{CO}(g) + \text{H}_2\text{O}(g) \rightleftharpoons \text{CO}_2(g) + \text{H}_2(g)$, $K_2 = 1\times10^{5}$

> [!question]  
> Write the sum equation (cancel the species that appear on both sides), write its $K$ expression, and compute its $K$.

> [!check]- Answer & Why  
> Sum: $\text{C}(s) + 2\,\text{H}_2\text{O}(g) \rightleftharpoons \text{CO}_2(g) + 2\,\text{H}_2(g)$, since $\text{CO}$ cancels. Expression: $K = \dfrac{P_{\text{CO}_2}\,P_{\text{H}_2}^{\,2}}{P_{\text{H}_2\text{O}}^{\,2}}$ (carbon omitted). Value: $K = K_1K_2 = (10^{-16})(10^{5}) = 10^{-11}$. Multiplying the two expressions cancels $P_{\text{CO}}$ and one $P_{\text{H}_2\text{O}}$ factor against... in detail, $\dfrac{P_{\text{CO}}P_{\text{H}_2}}{P_{\text{H}_2\text{O}}} \times \dfrac{P_{\text{CO}_2}P_{\text{H}_2}}{P_{\text{CO}}P_{\text{H}_2\text{O}}}$ leaves exactly the expression above. With exponents on the powers of ten you simply add them: $-16 + 5 = -11$.

#### Misconception Repair 1 — "A large K means the reaction is fast"

$K$ answers *how far the balance lands*. It says nothing on its own about *how long it takes to get there*. These two questions are controlled by different features of the energy picture, shown below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 330 230" role="img" aria-label="(svg_diagram) Energy profile: barrier height sets speed, energy drop shows where it ends up" font-family="sans-serif" font-size="11">  
 <title>(svg_diagram) Barrier height versus overall energy change</title>  
 <line x1="30" y1="10" x2="30" y2="205" stroke="currentColor" />  
 <line x1="30" y1="205" x2="315" y2="205" stroke="currentColor" />  
 <text x="8" y="110" transform="rotate(-90 8,110)">energy</text>  
 <text x="150" y="222">reaction progress</text>  
 <path d="M30,140 L90,140 C120,140 130,40 160,40 C190,40 200,190 230,190 L295,190" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="38" y="132">reactants</text>  
 <text x="235" y="182">products</text>  
 <line x1="108" y1="140" x2="108" y2="42" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="60" y="30">barrier: sets speed</text>  
 <line x1="268" y1="140" x2="268" y2="190" stroke="currentColor" stroke-dasharray="4 3" />  
 <text x="196" y="132">energy drop: part of</text>  
 <text x="196" y="145">what sets position</text>  
</svg>

For the ammonia reaction, $K \approx 6\times10^{5}$ says the equilibrium mixture would be mostly $\text{NH}_3$. Yet a room-temperature mix of $\text{N}_2$ and $\text{H}_2$ sits for years without producing noticeable ammonia, because the very strong $\text{N}{\equiv}\text{N}$ bond gives a huge activation energy. The Arrhenius factor $e^{-E_a/RT}$ is then tiny, so $k_f$ is tiny.

The relation $K = k_f/k_r$ makes the point exactly. A ratio can be large when both numbers are small: $k_f = 10^{-9}$ with $k_r = 10^{-15}$ gives $K = 10^{6}$, and the reaction is still slow. A large $K$ only says that $k_f$ is large *compared to* $k_r$.

*Boundary:* the picture shows only the energy side. The balance point depends on both energy and entropy (through $\Delta G$), and a later unit makes the exact link to $K$. Later units also give names to the two regimes, where either the barrier or the final balance decides what you see.

#### Misconception Repair 2 — "Adding more solid shifts the equilibrium"

Return to your entry flasks. The 10 g flask is just the 1 g flask with more solid added. Both must settle at $P_{\text{CO}_2} = K$, and $K$ has no solid in it. Extra solid changes *how long the supply lasts*, not the pressure it supports. The only way a solid affects the result is by running out entirely (the boundary from Step 3).

> [!question]  
> A student says: "$\text{PbCl}_2(s) \rightleftharpoons \text{Pb}^{2+}(aq) + 2\,\text{Cl}^-(aq)$. Dropping in more $\text{PbCl}_2$ crystals will dissolve more of it, so $[\text{Pb}^{2+}]$ will be higher at the new equilibrium." Write the $K$ expression, then say what is right and wrong with the student's claim.

> [!check]- Answer & Why  
> $K = [\text{Pb}^{2+}][\text{Cl}^-]^2$ (the solid is omitted, activity 1). The student is wrong: as long as some solid remains in contact with the solution, the dissolved concentrations are set by $K$ at that temperature, regardless of how many crystals are present. More crystals just means more undissolved reserve. (If *no* crystals remained, the solution would no longer be at this equilibrium.)

---

### Exit Check (Production & Transfer)

> [!question]  
> **1. Causal explanation.** Explain in your own words, using the idea of activity, why the expression for $K$ for $\text{CaCO}_3(s) \rightleftharpoons \text{CaO}(s) + \text{CO}_2(g)$ contains only $P_{\text{CO}_2}$, and what that implies for the $\text{CO}_2$ pressure over 2 g versus 200 g of solid at the same temperature (some solid left in both).

> [!check]- Answer & Why  
> A pure solid's amount per unit volume is fixed by what it is, so its activity is 1 and it multiplies the expression by 1. Only the gas appears: $K = P_{\text{CO}_2}$. At fixed $T$, $K$ is a constant, so both samples give the same $\text{CO}_2$ pressure. The amount of solid affects only how much $\text{CO}_2$ *could* be released before the solid is gone.

> [!question]  
> **2. Novel application.** At a certain temperature, $\text{Fe}_3\text{O}_4(s) + 4\,\text{H}_2(g) \rightleftharpoons 3\,\text{Fe}(s) + 4\,\text{H}_2\text{O}(g)$ has $K = 0.10$ (illustrative value). **(a)** Find $K$ for $3\,\text{Fe}(s) + 4\,\text{H}_2\text{O}(g) \rightleftharpoons \text{Fe}_3\text{O}_4(s) + 4\,\text{H}_2(g)$. **(b)** Find $K$ for $\tfrac14\text{Fe}_3\text{O}_4(s) + \text{H}_2(g) \rightleftharpoons \tfrac34\text{Fe}(s) + \text{H}_2\text{O}(g)$. **(c)** A student claims that since the original $K$ is small, the forward reaction must be slow. Evaluate the claim.

> [!check]- Answer & Why  
> **(a)** This is the reverse, so $K = 1/0.10 = 10$. Its expression is $P_{\text{H}_2}^{\,4}/P_{\text{H}_2\text{O}}^{\,4}$, the reciprocal of the original.  
> **(b)** Every coefficient is multiplied by $\tfrac14$, so $K = (0.10)^{1/4} \approx 0.56$. The expression is $P_{\text{H}_2\text{O}}/P_{\text{H}_2}$, the fourth root of the original.  
> **(c)** The claim is not supported. $K$ says how far the balance lands (small $K$ here means the mixture at equilibrium is mostly reactants, with a small yield of products). Speed depends on the activation energy and on $k_f$ itself, which $K$ alone does not reveal. $K = k_f/k_r$ is small if $k_r$ is large, even when $k_f$ is also large.

---

### Retention Anchors

**Core primitives**

- $K$ for $a\text{A} + b\text{B} \rightleftharpoons c\text{C} + d\text{D}$ is $\dfrac{[\text{C}]^c[\text{D}]^d}{[\text{A}]^a[\text{B}]^b}$ at equilibrium: products over reactants, coefficients as exponents.
- Pure solids and pure liquids have activity 1 and are left out of the expression.
- Reverse: $1/K$. Multiply coefficients by $n$: $K^n$. Add equations: $K_1K_2$.

**Causal edges**

- Coefficient exponents come from the balanced equation, not from experiment (unlike rate-law exponents).
- A pure solid's amount per volume is fixed, so more of it does not change its activity or the equilibrium pressures or concentrations of the other species.
- Adding equations multiplies $K$ because shared species cancel in the product of the two expressions, and all steps are at equilibrium at the same moment.
- $K = k_f/k_r$: a large $K$ means $k_f$ is large *relative to* $k_r$, not that $k_f$ is large in absolute terms.
- $\ln K$ combines like $\Delta H$ does in Hess's law (flip sign, scale, add); products become sums and powers become multiples.

**Boundary conditions**

- Concentrations and pressures stand in for activities only in dilute solutions and near-ideal gases.
- $K$ is tied to a specific temperature and a specific written equation.
- A pure solid or liquid must actually be present for its omission to be valid.
- $K$ tells you where equilibrium lies, not how fast it is reached.

**Looking ahead:** the next unit asks what happens when a mixture has *not yet* reached equilibrium, and how $K$ lets you tell which way it will move.
