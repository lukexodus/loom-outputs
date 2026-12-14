## Rate Laws from Initial-Rate Experiments

### Advance Organizer

**Goal.** You will take a table of experimental data for a reaction you have not seen, find how its rate depends on each concentration, and predict a rate nobody measured.

**We need three earlier ideas first**, because the procedure is built from them:

- **Rate (ch04.it01):** reaction rate is the change in concentration per unit time, divided by the substance's coefficient (with a minus sign for reactants), and the *initial* rate is its value right at the start.
- **Collisions (ch04.it02):** particles react when they collide with enough energy and a suitable orientation, and concentration affects how often they collide.
- **Exponents and logs (ch00.it06):** logarithms undo exponentiation, so $\ln(f^m) = m\ln f$.

**When this procedure applies.** You have several experiments on the same reaction, run at the same temperature, each listing starting concentrations and an initial rate.

> [!question] Entry Prediction  
> Dinitrogen pentoxide decomposes: $2\,\text{N}_2\text{O}_5 \rightarrow 4\,\text{NO}_2 + \text{O}_2$.
>
> You double the starting concentration of $\text{N}_2\text{O}_5$ at the same temperature. Does the initial rate double, quadruple, or is it impossible to tell from the equation? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It is impossible to tell from the equation.** Experiments show that the rate **doubles**.
>
> The tempting reasoning is "the coefficient is 2, so the rate goes as concentration squared, so it quadruples." The balanced equation is a before-and-after tally of atoms. It does not record the route the particles take in between, and the route controls the speed. You have to measure.

### Conceptual Why + Worked Example

#### Start with a pattern

Suppose you change **one** concentration, keep everything else fixed, and watch the initial rate.

| You double [A] and the rate... | As a power of 2 | We say the order in A is |
| --- | --- | --- |
| stays the same | $2^0 = 1$ | 0 |
| doubles | $2^1 = 2$ | 1 |
| quadruples | $2^2 = 4$ | 2 |

#### Now name the pattern

A **rate law** is an equation giving the rate from the concentrations:

$$
\text{rate} = k[\text{A}]^m[\text{B}]^n
$$

- $[\text{A}]$ is the concentration of A in mol/L, written M.
- $m$ is the **order** in A: the power that matches what experiment shows.
- $m + n$ is the **overall order**.
- $k$ is the **rate constant**: the number that turns the concentration terms into the actual rate. It is fixed for a given reaction at a given temperature.

Finding these from starting rates is called the **method of initial rates**. We use the start because the concentrations are then the ones you prepared, and products have not yet built up enough to interfere.

> [!question] Checkpoint  
> A rate law is $\text{rate} = k[\text{A}]^2$. You triple $[\text{A}]$. What happens to the rate, and what happens to $k$?

> [!check]- Answer & Why  
> The rate becomes $3^2 = 9$ times larger. $k$ does not change. The concentration change is carried entirely by the $[\text{A}]^2$ term, and $k$ is the part that stays the same.

#### Why dividing two experiments works

Take two experiments in which only $[\text{A}]$ differs, and divide one rate law by the other:

$$
\frac{\text{rate}_2}{\text{rate}_1} = \frac{k[\text{A}]_2^m[\text{B}]^n}{k[\text{A}]_1^m[\text{B}]^n} = \left(\frac{[\text{A}]_2}{[\text{A}]_1}\right)^m
$$

The unknown $k$ cancels, and so does everything involving B. One unknown, $m$, is left.

#### The procedure as a map

```mermaid
flowchart TD
    A["Data table: starting concentrations and initial rates"] --> B["Pick two rows where only one concentration changes"]
    B --> C["Find concentration factor f and rate factor r"]
    C --> D["Solve f^m = r, so m = ln r / ln f"]
    D --> E{"Order known for every reactant?"}
    E -- No --> B
    E -- Yes --> F["Put one row into the rate law and solve for k with units"]
    F --> G{"Does another row give the same k?"}
    G -- No --> B
    G -- Yes --> H["Predict the unmeasured rate"]
```

#### Worked example

$$
2\,\text{NO}(g) + 2\,\text{H}_2(g) \rightarrow \text{N}_2(g) + 2\,\text{H}_2\text{O}(g)
$$

The numbers below are idealized values constructed for practice, all at one temperature.

| Experiment | [NO] (M) | [H₂] (M) | Initial rate (M/s) |
| --- | --- | --- | --- |
| 1 | 0.0050 | 0.0020 | $1.25 \times 10^{-5}$ |
| 2 | 0.0100 | 0.0020 | $5.00 \times 10^{-5}$ |
| 3 | 0.0100 | 0.0040 | $1.00 \times 10^{-4}$ |

**Step 1: order in NO.** Use experiments 1 and 2, *because* only [NO] changes.  
[NO] is multiplied by 2 and the rate by 4. So $2^m = 4$ and $m = 2$.

**Step 2: order in H₂.** Use experiments 2 and 3, *because* only [H₂] changes.  
[H₂] is multiplied by 2 and the rate by 2. So $2^n = 2$ and $n = 1$.

$$
\text{rate} = k[\text{NO}]^2[\text{H}_2]
$$

The coefficient of H₂ is 2, but its order is **1**. The data decide.

**Step 3: solve for $k$.** Any row will do, *because* all share one temperature. Using experiment 1:

$$
k = \frac{1.25 \times 10^{-5}}{(0.0050)^2(0.0020)} = 250
$$

**Step 4: get the units.** Carry them through the same division:

$$
\frac{\text{M s}^{-1}}{\text{M}^2 \cdot \text{M}} = \text{M}^{-2}\,\text{s}^{-1}
$$

So $k = 250\ \text{M}^{-2}\text{s}^{-1}$.

**Step 5: check another row.** Experiment 3 has different concentrations:

$$
k = \frac{1.00 \times 10^{-4}}{(0.0100)^2(0.0040)} = 250\ \text{M}^{-2}\text{s}^{-1}
$$

The concentrations and the rate changed, but **$k$ did not**. This refutes the idea that $k$ changes with concentration.

**Step 6: predict.** For [NO] = 0.0080 M and [H₂] = 0.0060 M:

$$
\text{rate} = 250\,(0.0080)^2(0.0060) = 9.6 \times 10^{-5}\ \text{M/s}
$$

This is the reaction rate. Since H₂ has coefficient 2, H₂ is used up at twice this value, $1.9 \times 10^{-4}$ M/s.

#### Units follow the overall order

Rate is always in M/s, so $k$ must supply whatever units make the two sides match. For overall order $p$, the units of $k$ are $\text{M}^{1-p}\,\text{s}^{-1}$.

| Overall order | Units of $k$ |
| --- | --- |
| 0 | M s⁻¹ |
| 1 | s⁻¹ |
| 2 | M⁻¹ s⁻¹ |
| 3 | M⁻² s⁻¹ |

#### When the factor is not a neat power

Use logs: $m = \ln r / \ln f$. If doubling a concentration multiplies the rate by 3.9, then $m = \ln 3.9/\ln 2 = 1.96$. With ordinary measurement scatter, that supports an order of 2. A value such as 1.5 should not be rounded away, because fractional orders exist.

### Faded Example

$$
2\,\text{NO}(g) + \text{O}_2(g) \rightarrow 2\,\text{NO}_2(g)
$$

The data are again constructed for practice, at one temperature.

| Experiment | [NO] (M) | [O₂] (M) | Initial rate (M/s) |
| --- | --- | --- | --- |
| 1 | 0.0010 | 0.0010 | $7.0 \times 10^{-6}$ |
| 2 | 0.0010 | 0.0030 | $2.1 \times 10^{-5}$ |
| 3 | 0.0030 | 0.0030 | $1.89 \times 10^{-4}$ |

> [!question] Fill in the missing steps  
> **Step 1 (done for you).** Experiments 1 and 2: [O₂] is multiplied by 3 and the rate by 3, so the order in O₂ is 1.
>
> **Step 2.** Order in NO: which two rows, and why? ____
>
> **Step 3.** Rate law and value of $k$: ____
>
> **Step 4.** Units of $k$: ____
>
> **Step 5.** Rate when [NO] = 0.0020 M and [O₂] = 0.0050 M: ____

> [!check]- Answer & Why  
> **Step 2.** Rows 2 and 3, because only [NO] changes. The concentration factor is 3 and the rate factor is 9, so $3^m = 9$ and $m = 2$.
>
> **Step 3.** $\text{rate} = k[\text{NO}]^2[\text{O}_2]$. From row 1: $k = 7.0 \times 10^{-6} / [(0.0010)^2(0.0010)] = 7.0 \times 10^3$.
>
> **Step 4.** Overall order is 3, so the units are $\text{M}^{-2}\text{s}^{-1}$.
>
> **Step 5.** $7.0 \times 10^3 \times (0.0020)^2 \times 0.0050 = 1.4 \times 10^{-4}$ M/s.
>
> Here the orders happen to match the coefficients. That **can** happen, but you learned it from the data. The NO and H₂ reaction shows why you cannot assume it.

### Boundary Conditions & Failure Modes

#### Where the procedure or the law breaks

- **Temperature changes.** $k$ depends on temperature. Rows measured at different temperatures cannot be divided to cancel $k$.
- **Outside the tested range.** The route a reaction takes (its *mechanism*) can change with conditions, and the rate law can change with it. For $\text{NO}_2 + \text{CO} \rightarrow \text{NO} + \text{CO}_2$, the law is $k[\text{NO}_2]^2$ below roughly 500 K, but $k[\text{NO}_2][\text{CO}]$ at higher temperatures.
- **No row pair isolates one reactant.** First find the orders you can. Then include their effect when comparing the remaining rows.
- **Other forms exist.** Some orders are fractional or negative, and some rate laws cannot be written as a simple product of powers.

#### Speed is a different question from direction

|  | Thermodynamics | Kinetics |
| --- | --- | --- |
| Question | Which direction can the change go? | How fast does it go? |
| Tool | $\Delta G$ | Rate law |
| Depends on | Starting and final states | The route between them |

For $\text{H}_2(g) + \tfrac{1}{2}\text{O}_2(g) \rightarrow \text{H}_2\text{O}(l)$, $\Delta G^\circ$ is about $-237$ kJ/mol at 298 K, which strongly favors water. Yet the two gases can sit mixed at room temperature, with no spark or flame, without measurably reacting.

The same split matters when one starting material R can give two products. Take a hypothetical case:

- **P** forms quickly and is only a little lower in $G$ than R.
- **Q** forms slowly and is much lower in $G$.

Under **kinetic control**, speed decides what you collect, so you get mostly P. Under **thermodynamic control**, stability decides, so you get mostly Q. Thermodynamic control requires enough time and a workable way for P to convert onward, for instance by turning back into R.

> [!question] Misconception Check  
> A sealed mixture has shown no measurable change for a year. A classmate says, "It must be at equilibrium." Is that justified?

> [!check]- Answer & Why  
> **No.** "Not visibly changing" can mean the reaction is extremely slow. The hydrogen and oxygen mixture looks unchanged although its $\Delta G$ for forming water is strongly negative, so it is far from equilibrium. Equilibrium is a statement about having no remaining drive to change, and slowness alone does not show that.
>
> For the same reason, a very negative $\Delta G$ does not imply a large $k$.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Unassisted Problem  
> For the hypothetical reaction $\text{X} + 2\,\text{Y} + \text{Z} \rightarrow \text{products}$, at one temperature:
>
| Experiment | [X] (M) | [Y] (M) | [Z] (M) | Initial rate (M/s) |
| --- | --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | 0.10 | $4.0 \times 10^{-4}$ |
| 2 | 0.20 | 0.10 | 0.10 | $8.0 \times 10^{-4}$ |
| 3 | 0.20 | 0.30 | 0.10 | $8.0 \times 10^{-4}$ |
| 4 | 0.10 | 0.20 | 0.30 | $3.6 \times 10^{-3}$ |
>
> (a) Find the rate law.  
> (b) Find $k$ with units.  
> (c) Predict the rate at [X] = 0.30 M, [Y] = 0.50 M, [Z] = 0.20 M.  
> (d) At the conditions in (c), how fast is Y consumed?

> [!check]- Answer & Why  
> **(a)** Rows 1 and 2: [X] doubles and the rate doubles, so the order in X is 1. Rows 2 and 3: [Y] triples and the rate is unchanged, so the order in Y is 0. Rows 1 and 4: both [Y] and [Z] change, but Y has no effect on the rate. So the ninefold increase comes from tripling [Z], and the order in Z is 2.
>
> $$
> \text{rate} = k[\text{X}][\text{Z}]^2
> $$
>
> **(b)** $k = 4.0 \times 10^{-4} / [(0.10)(0.10)^2] = 0.40\ \text{M}^{-2}\text{s}^{-1}$. The overall order is 3.
>
> **(c)** $0.40 \times 0.30 \times (0.20)^2 = 4.8 \times 10^{-3}$ M/s.
>
> **(d)** Y has coefficient 2, so it is consumed at $2 \times 4.8 \times 10^{-3} = 9.6 \times 10^{-3}$ M/s. Order 0 means the rate does not respond to [Y] over the tested range. It does **not** mean Y is not used up.

> [!question] Transfer Problem  
> **Part 1.** A gas reaction follows $\text{rate} = k[\text{NO}]^2[\text{O}_2]$. You compress the mixture to half its volume at constant temperature. By what factor do the rate and $k$ change? Assume the rate law still holds.
>
> **Part 2.** In a different reaction with one reactant, multiplying its concentration by 4 multiplies the initial rate by 8. Find the order and the units of $k$.

> [!check]- Answer & Why  
> **Part 1.** Halving the volume with the same moles doubles **both** concentrations. The rate changes by $2^2 \times 2^1 = 8$. $k$ is unchanged (factor of 1) because the temperature is the same.
>
> **Part 2.** $4^m = 8$, so $m = \ln 8/\ln 4 = 1.5$. The units are $\text{M}^{1-1.5}\text{s}^{-1} = \text{M}^{-1/2}\text{s}^{-1}$.

### Retention Anchors

**Decision triggers**

- A table of starting concentrations and initial rates means: compare rows by ratios.
- Only one concentration differs between two rows: solve for that order.
- The rate factor is not a neat power: use $m = \ln r/\ln f$.

**Invariants**

- Orders come from experiment.
- Same reaction, same temperature, same route: same $k$.
- Units of $k$ are $\text{M}^{1-p}\text{s}^{-1}$ for overall order $p$.

**Error traps**

- Copying coefficients into the exponents.
- Recalculating a "new $k$" after changing only concentrations.
- Comparing rows where two influential concentrations changed, without accounting for both.
- Reading a negative $\Delta G$ as "fast," or "no visible change" as "equilibrium."

**Next:** ch04.it04 follows how concentration changes as time passes.
