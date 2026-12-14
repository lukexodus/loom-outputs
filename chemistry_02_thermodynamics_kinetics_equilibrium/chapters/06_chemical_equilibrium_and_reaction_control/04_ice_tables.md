## ICE Tables

### Advance Organizer

**Goal.** Given a reaction, its equilibrium constant $K$, and the starting concentrations, find the concentration of every species once the system settles. Then prove your answer by putting it back into $K$.

**What you already have (one-line refreshers):**

- **Reaction quotient and direction (ch06.it03):** $Q$ is the $K$-expression evaluated with the *current* concentrations. If $Q < K$ the mixture makes more products, and if $Q > K$ it makes more reactants.
- **Balanced equations and limiting reactants (ch00.it03):** Coefficients are mole ratios, and a reactant cannot be used up past zero.
- **Rearranging one equation:** Isolate the unknown by doing the same operation to both sides.
- **Repeated update rule:** Apply the same formula over and over, feeding each output back in as the next input. You will use this once, near the end.

**When this applies.** Use this procedure when *one* balanced equation describes the change, the system is closed, and you know $K$ for the equation exactly as written. Concentrations are in mol/L, written $[\,\text{species}\,]$. By convention $K$ is written without units.

**What this unit does not tell you.** It finds where a system ends up, not how fast it gets there. Speed is a rate-law question. Comparing *speed-controlled* and *stability-controlled* outcomes comes later in this chapter, once the tools for it exist.

> [!question] Entry Prediction  
> Consider $\text{H}_2(g) + \text{I}_2(g) \rightleftharpoons 2\,\text{HI}(g)$ with $K = 49$. You start with $[\text{H}_2] = 1.00$ M, $[\text{I}_2] = 1.00$ M, and $[\text{HI}] = 0$. Two students begin:
>
> - **Student A** writes $K = \dfrac{[\text{HI}]^2}{[\text{H}_2][\text{I}_2]}$ and plugs in the starting numbers to solve for something.
> - **Student B** says "the system changes by an amount $x$," so $[\text{H}_2] = 1.00 - x$, $[\text{I}_2] = 1.00 - x$, and $[\text{HI}] = 0 + x$.
>
> What does Student A's calculation give, and what does it contradict? Using only atom conservation, what is wrong with Student B's third entry?

> [!check]- Answer & Why  
> **Student A:** the starting values give $0^2/(1.00 \times 1.00) = 0$, not 49. This is a $Q$, not a $K$ (here $Q = 0$), and $K$ is only true when the system has *finished* changing, so starting values cannot go straight into $K$.
>
> **Student B:** the $\text{HI}$ entry is wrong. Each unit of reaction uses one $\text{H}_2$ and one $\text{I}_2$ and makes **two** $\text{HI}$. If $\text{H}_2$ drops by $x$, then $2x$ mol/L of H atoms left $\text{H}_2$, but only $x$ mol/L of H atoms appear in $\text{HI}$. Atoms have vanished. The coefficient 2 forces $[\text{HI}]$ to rise by $2x$.
>
> Both fixes are what this unit builds.

### Conceptual Why + Worked Example

**Why a single variable is enough.** A balanced equation is a set of mole ratios. For $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\,\text{HI}$, every time $1$ mol/L of $\text{H}_2$ reacts, exactly $1$ mol/L of $\text{I}_2$ reacts and $2$ mol/L of $\text{HI}$ forms. The three changes are locked together, so one number, $x$, describes all of them.

**Define $x$ as the amount of "reaction events"** in mol/L, so each species changes by $(\text{its coefficient}) \times x$. The sign is minus for what is used up and plus for what is made.

An **ICE table** has three rows that keep this bookkeeping honest:

| Row | Meaning |
| --- | --- |
| **I**nitial | concentrations at the start |
| **C**hange | coefficient × $x$, with sign |
| **E**quilibrium | I + C, the values that go into $K$ |

Only the **E** row goes into $K$. The procedure:

```mermaid
flowchart TD
A["1. Balanced equation, then write K expression"] --> B["2. Compute Q from starting values and compare with K to find direction"]
B --> C["3. Fill I row; fill C row as coefficient times x with signs from direction"]
C --> D["4. E row equals I plus C; substitute E row into K"]
D --> E{"5. Is the algebra easy?"}
E -->|"perfect squares"| F["Take square root of both sides and solve"]
E -->|"K tiny compared with start"| G["Drop x inside subtractions, solve, then check x over start"]
G -->|"x over start above 5 percent"| H["Put x back in and iterate until x stops changing"]
G -->|"x over start below 5 percent"| I
F --> I["6. Verify: E row back into K; atom totals unchanged"]
H --> I
```

#### Worked Example A: perfect squares

**System:** $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\,\text{HI}$, $K = 49$, start $[\text{H}_2] = [\text{I}_2] = 1.00$ M, $[\text{HI}] = 0$.

**Step 1: K expression.** $K = \dfrac{[\text{HI}]^2}{[\text{H}_2][\text{I}_2]} = 49$. The coefficient 2 becomes the exponent.

**Step 2: direction.** $Q = 0^2/(1.00)(1.00) = 0 < 49$. $Q < K$, so the system makes products, and $x > 0$ means forward progress.

**Step 3: ICE table.**

|  | $[\text{H}_2]$ | $[\text{I}_2]$ | $[\text{HI}]$ |
| --- | --- | --- | --- |
| **I** | 1.00 | 1.00 | 0 |
| **C** | $-x$ | $-x$ | $+2x$ |
| **E** | $1.00 - x$ | $1.00 - x$ | $2x$ |

*Rationale:* the coefficients are $1, 1, 2$, so the changes are $1x, 1x, 2x$. This is the correction to Student B.

**Step 4: substitute the E row into $K$.**

$$
49 = \frac{(2x)^2}{(1.00 - x)(1.00 - x)} = \frac{(2x)^2}{(1.00 - x)^2}
$$

**Step 5: solve.** Numerator and denominator are both perfect squares, so take the square root of both sides:

$$
7 = \frac{2x}{1.00 - x} \;\Rightarrow\; 7(1.00 - x) = 2x \;\Rightarrow\; 7.00 = 9x \;\Rightarrow\; x = 0.778
$$

The negative root ($-7$) would give $x = -1.4$, which makes $[\text{HI}]$ negative, so we discard it.

**Step 6: sanity bound.** The limiting-reactant idea says $x$ cannot exceed $1.00$, because $\text{H}_2$ would go below zero. $0.778 < 1.00$ ✓.

**Step 7: E values.** $[\text{H}_2] = [\text{I}_2] = 1.00 - 0.778 = 0.222$ M and $[\text{HI}] = 2(0.778) = 1.556$ M.

**Step 8: verify.**

- *Into K:* $\dfrac{(1.556)^2}{(0.222)^2} = (7.0)^2 = 49$ ✓
- *Atoms:* H atoms are $2(0.222) + 1.556 = 2.00$ M, the same as the start ($2 \times 1.00$) ✓

#### Worked Example B: the small-x shortcut

When $K$ is tiny, very little reacts, so $x$ is tiny compared with what you started with. Then $0.200 - x$ is practically $0.200$, and we can drop the $x$ and skip the hard algebra.

**System:** $\text{I}_2(g) \rightleftharpoons 2\,\text{I}(g)$, $K = 4.0 \times 10^{-5}$ (given). Start $[\text{I}_2] = 0.200$ M, $[\text{I}] = 0$.

**Steps 1-2.** $K = \dfrac{[\text{I}]^2}{[\text{I}_2]}$. $Q = 0 < K$, so the reaction runs forward.

**Step 3: table.**

|  | $[\text{I}_2]$ | $[\text{I}]$ |
| --- | --- | --- |
| **I** | 0.200 | 0 |
| **C** | $-x$ | $+2x$ |
| **E** | $0.200 - x$ | $2x$ |

**Step 4: substitute.** $4.0 \times 10^{-5} = \dfrac{(2x)^2}{0.200 - x}$

**Step 5: shortcut.** *Assume* $0.200 - x \approx 0.200$:

$$
4x^2 = (4.0 \times 10^{-5})(0.200) = 8.0 \times 10^{-6} \;\Rightarrow\; x^2 = 2.0 \times 10^{-6} \;\Rightarrow\; x = 1.4 \times 10^{-3}
$$

**Step 6: check the assumption (not optional).**

$$
\frac{x}{\text{initial}} = \frac{1.4 \times 10^{-3}}{0.200} = 0.71\% < 5\% \;✓
$$

**Step 7: E values.** $[\text{I}] = 2x = 2.8 \times 10^{-3}$ M and $[\text{I}_2] = 0.200 - 0.0014 = 0.1986 \approx 0.199$ M.

**Step 8: verify.** $\dfrac{(2.83 \times 10^{-3})^2}{0.1986} = 4.0 \times 10^{-5}$ ✓. The shortcut's error is under 1%.

#### Worked Example C: shortcut fails, so iterate

**System:** $\text{N}_2\text{O}_4(g) \rightleftharpoons 2\,\text{NO}_2(g)$, $K = 0.0050$ (a tidy value near the real room-temperature one). Start $[\text{N}_2\text{O}_4] = 0.100$ M, $[\text{NO}_2] = 0$. Same table shape as B, so the substituted equation is:

$$
0.0050 = \frac{(2x)^2}{0.100 - x}
$$

**Try the shortcut.** $4x^2 \approx 0.0050 \times 0.100 \Rightarrow x = 0.0112$. **Check:** $0.0112/0.100 = 11\%$, which is above $5\%$, so the assumption failed.

**Prove it is bad.** Substitute the shortcut's answer back into $K$: $\dfrac{(0.0224)^2}{0.100 - 0.0112} = 5.6 \times 10^{-3}$, which is $13\%$ above $0.0050$. Verification catches the error.

**Successive approximation** is a repeated update rule. Solve the equation for $x$, keeping the "$-x$" in the denominator: $x_{\text{next}} = \sqrt{0.00125\,(0.100 - x_{\text{old}})}$. Start with $x_{\text{old}} = 0$ (that *is* the shortcut) and feed each result back in:

| Round | $x_{\text{old}}$ | $0.100 - x_{\text{old}}$ | $x_{\text{next}}$ |
| --- | --- | --- | --- |
| 1 | 0 | 0.1000 | 0.01118 |
| 2 | 0.01118 | 0.08882 | 0.01054 |
| 3 | 0.01054 | 0.08946 | 0.01058 |
| 4 | 0.01058 | 0.08942 | 0.01057 |
| 5 | 0.01057 | 0.08943 | 0.01057 |

The value stops changing at $x = 0.0106$, so we are done. Then $[\text{NO}_2] = 2x = 0.0211$ M and $[\text{N}_2\text{O}_4] = 0.0894$ M. **Verify:** $\dfrac{(0.02114)^2}{0.08943} = 5.0 \times 10^{-3}$ ✓.

### Faded Example

Run the reverse reaction from Example A. Reversing an equation inverts $K$, so $2\,\text{HI} \rightleftharpoons \text{H}_2 + \text{I}_2$ has $K = 1/49$. Start with $[\text{HI}] = 1.00$ M and $[\text{H}_2] = [\text{I}_2] = 0$.

> [!question]  
> Complete each blank before opening the key.
>
> 1. **Direction.** $Q = \underline{\ \ ?\ \ }$, so the reaction runs $\underline{\ \ ?\ \ }$.
> 2. **C row.** $[\text{HI}]$: $\underline{\ ?\ }$; $[\text{H}_2]$: $\underline{\ ?\ }$; $[\text{I}_2]$: $\underline{\ ?\ }$.
> 3. **Substitute:** $\dfrac{1}{49} = \dfrac{(\underline{\ ?\ })(\underline{\ ?\ })}{(\underline{\ ?\ })^2}$
> 4. **Solve** for $x$ (square root both sides), then state the **limiting bound** on $x$.
> 5. **E values and verification** using $K$.
> 6. Could the small-$x$ shortcut have been used here? Why or why not?

> [!check]- Answer & Why
>
> 1. $Q = \dfrac{0 \times 0}{(1.00)^2} = 0 < \dfrac{1}{49}$, so the reaction runs **forward** (toward $\text{H}_2$ and $\text{I}_2$).
> 2. HI: $-2x$; H₂: $+x$; I₂: $+x$. **The coefficient 2 on the reactant side makes its change $-2x$.** The equation says two HI are consumed per $\text{H}_2$ made.
> 3. $\dfrac{1}{49} = \dfrac{(x)(x)}{(1.00 - 2x)^2}$
> 4. $\dfrac{1}{7} = \dfrac{x}{1.00 - 2x} \Rightarrow 1.00 - 2x = 7x \Rightarrow x = 0.111$. **Bound:** $1.00 - 2x > 0$, so $x < 0.500$; $0.111$ passes.
> 5. $[\text{HI}] = 1.00 - 0.222 = 0.778$ M; $[\text{H}_2] = [\text{I}_2] = 0.111$ M. **Verify:** $\dfrac{(0.111)^2}{(0.778)^2} = 0.0204 = 1/49$ ✓. H atoms: $0.778 + 2(0.111) = 1.00$ ✓.
> 6. **No.** $x/\text{initial} = 0.111/1.00 = 11\%$, above 5%. $K$ is small but not small enough compared with the starting amount. (Here the perfect-square route was the easy one.)
>
> Notice that these E values are exactly half those of Example A. Example A started with twice the material, and because $K$ has two concentration factors on top and two on the bottom, doubling everything scales the whole equilibrium by 2.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $x$ over about 5% of the starting amount | Dropping $x$ from "$c_0 - x$" is no longer a small error. Example C was off by 13% in $K$ | Put $x$ back and iterate, or solve exactly |
| Using $K$ for the wrong equation | Reversing gives $1/K$. Doubling the equation squares $K$ | Match $K$ to the equation as written (Example: $K = 1/49$ above) |
| Roots that break physics | A root can make a concentration negative or make $x$ exceed the limiting-reactant bound | Reject it, using the bound from ch00 |
| Quantities in moles, not mol/L | $K$ needs concentrations | Divide moles by volume *before* filling the I row |
| Pure solids or liquids | They have activity 1 and no place in $K$ | Leave them out of $K$ |
| $Q$ already equals $K$ | Nothing needs to change | $x = 0$; do not force a table |
| One reaction assumed | ICE bookkeeping tracks a *single* equation | Systems with several linked reactions need more variables |

**Small-x boundary, stated sharply.** The shortcut is trustworthy only when $x$ is below roughly 5% of the starting amount of the species you subtracted from. The 5% figure is a convention. $K$ values themselves are usually known to two or three significant figures, so a few percent of error is acceptable.

**Misconception refuted: "large $K$ means fast."** $K$ compares *where* the system ends up. The rate laws you learned earlier decide how long the trip takes.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted).** For $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\,\text{HI}$ with $K = 49$, start with $[\text{H}_2] = [\text{I}_2] = 0.20$ M and $[\text{HI}] = 0.60$ M.  
> Find the direction (via $Q$), build the ICE table, solve for all three equilibrium concentrations, and verify with $K$ and with atom counting.

> [!check]- Answer & Why  
> **Direction.** $Q = \dfrac{(0.60)^2}{(0.20)(0.20)} = 9.0 < 49$, so the reaction runs forward. Starting products are not zero, so they go in the I row.
>
> **Table.** $[\text{H}_2]$ and $[\text{I}_2]$: $0.20 - x$; $[\text{HI}]$: $0.60 + 2x$.
>
> **Solve.** $\dfrac{(0.60 + 2x)^2}{(0.20 - x)^2} = 49 \Rightarrow \dfrac{0.60 + 2x}{0.20 - x} = 7 \Rightarrow 0.60 + 2x = 1.40 - 7x \Rightarrow x = 0.0889$. The bound $x < 0.20$ is satisfied.
>
> **Equilibrium.** $[\text{H}_2] = [\text{I}_2] = 0.111$ M and $[\text{HI}] = 0.778$ M.
>
> **Verify.** $0.778/0.111 = 7.0$, and $7.0^2 = 49$ ✓. H atoms: $2(0.111) + 0.778 = 1.00$, which equals the start $2(0.20) + 0.60 = 1.00$ ✓.

> [!question]  
> **Problem 2 (transfer).** $\text{Br}_2(g) \rightleftharpoons 2\,\text{Br}(g)$ with $K = 1.0 \times 10^{-6}$ (given). Start with $[\text{Br}_2] = 0.250$ M and no Br.
>
> (a) Use the small-$x$ shortcut, check it, and report $[\text{Br}]$ and $[\text{Br}_2]$.  
> (b) A classmate changes only $K$ to $1.0 \times 10^{-2}$. Without solving fully, decide whether the shortcut still works, and if not, find $x$ to two significant figures.

> [!check]- Answer & Why  
> **(a)** Table: $\text{Br}_2$: $0.250 - x$; $\text{Br}$: $2x$. Shortcut: $4x^2 = (1.0 \times 10^{-6})(0.250) = 2.5 \times 10^{-7}$, so $x^2 = 6.25 \times 10^{-8}$ and $x = 2.5 \times 10^{-4}$. **Check:** $2.5 \times 10^{-4}/0.250 = 0.1\% < 5\%$ ✓. So $[\text{Br}] = 2x = 5.0 \times 10^{-4}$ M and $[\text{Br}_2] \approx 0.250$ M. **Verify:** $(5.0 \times 10^{-4})^2/0.2498 = 1.0 \times 10^{-6}$ ✓.
>
> **(b)** Shortcut: $4x^2 = (1.0 \times 10^{-2})(0.250) = 2.5 \times 10^{-3}$, so $x^2 = 6.25 \times 10^{-4}$ and $x = 0.025$. **Check:** $0.025/0.250 = 10\% > 5\%$, so the shortcut fails. **Iterate:** $x_{\text{next}} = \sqrt{0.0025\,(0.250 - x_{\text{old}})}$ gives $0.025 \to 0.0237 \to 0.0238 \to 0.0238$, so $x \approx 0.024$ M. Then $[\text{Br}] = 0.048$ M and $[\text{Br}_2] = 0.226$ M. **Why it changed:** a bigger $K$ means a bigger $x$ relative to the start, which breaks the "$x$ is negligible" assumption.

### Retention Anchors

**Decision triggers**

- Given $K$ and starting amounts, find the direction with $Q$ vs $K$ first, then build the table.
- Both sides perfect squares, so take the square root. $K$ tiny compared with the start, so try the shortcut. Shortcut check above 5%, so iterate.

**Invariants (always true, so use them to check yourself)**

- The C row is always *coefficient × $x$*, never the same $x$ for every species.
- Only the **E** row goes into $K$. Initial values give $Q$, not $K$.
- Atoms of each element are the same at start and finish.
- $x$ cannot exceed the limiting-reactant bound, and no concentration can be negative.

**Common error traps**

| Trap | Fix |
| --- | --- |
| Writing $+x$ for every product regardless of coefficient | Multiply $x$ by the coefficient |
| Forgetting to *square* ($2x$)² when the product has coefficient 2 | The exponent applies to the entire concentration, $(2x)^2 = 4x^2$ |
| Skipping the 5% check | The check is part of the shortcut, not an extra |
| Using $K$ from the opposite equation | Reverse gives $1/K$ |
| Trusting an answer without substituting back | Always verify with $K$ and atom totals |
