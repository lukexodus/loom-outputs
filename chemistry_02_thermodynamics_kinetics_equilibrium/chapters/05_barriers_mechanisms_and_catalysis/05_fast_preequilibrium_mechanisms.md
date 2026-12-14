## Fast Pre-Equilibrium Mechanisms

### Advance Organizer

**Goal:** Take a mechanism whose slow step uses up a species that is made in an earlier, fast, two-way step. Turn it into a rate law containing only species you can put in the flask. The result may contain inverse or fractional orders.

**Two ideas you already own (one-sentence refreshers):**

- *Rate-determining step (ch05.it04):* the slowest elementary step sets the speed of the whole reaction, because every molecule must pass through it.
- *Rearranging one equation:* you can multiply, divide, or take roots of both sides to isolate one unknown.

**Three new ideas, defined as we meet them:**

1. A **reversible elementary step** can run forward and backward. It is written with a double arrow, ⇌.
2. The **pre-equilibrium condition**: for that fast two-way step, forward rate = reverse rate.
3. **Eliminating an intermediate**: replacing an unmeasurable species in the rate law with reactant concentrations.

**When to use this procedure:** the slow step's rate law contains an **intermediate** (a species made in one step and used up in a later one, so it is not in the overall equation), and a fast reversible step makes that intermediate.

**Spiral link (ch05.it03):** an elementary step's rate law follows its molecularity. A step with two particles colliding gets a second-order rate law. A step with one particle falling apart gets a first-order rate law.

> [!question] Entry Prediction  
> A proposed mechanism for 2NO + O₂ → 2NO₂ is:
>
> - Step 1 (fast, reversible): 2NO ⇌ N₂O₂
> - Step 2 (slow): N₂O₂ + O₂ → 2NO₂
>
> Using only what you learned in the last unit, write the rate law from the slow step. Then say why a chemist could not test that rate law in the lab.

> [!check]- Answer & Why  
> From ch05.it04, you write the slow step's rate law from its molecularity: rate = k₂[N₂O₂][O₂].
>
> It cannot be tested directly because N₂O₂ is an intermediate. It starts at zero, exists only briefly, and cannot be measured or set by the experimenter. To test the proposal you would set [NO] and [O₂] and watch the rate. So the rate law must be rewritten in terms of [NO] and [O₂]. This unit teaches that rewriting step.

### Conceptual Why + Worked Example

#### Concrete picture first: a lobby, a waiting room, and a narrow exit

Imagine a busy **lobby** and a **waiting room** joined by a wide door. People stream through it in both directions, hundreds per minute each way. A narrow exit leads from the waiting room to the street, and only a few people per minute get through it.

- The number of people in the waiting room settles where arrivals through the wide door equal returns through the wide door.
- The narrow exit removes so few people that it barely disturbs that balance.
- The street-exit rate is (chance each person leaves) × (people in the waiting room). Headcount is set by the wide-door balance, not by the exit.
- If the lobby is bigger, more people cross, and the waiting room holds more.

Mapping to chemistry:

| Picture | Chemistry |
| --- | --- |
| Lobby | Reactants (2NO) |
| Waiting room | Intermediate (N₂O₂) |
| Wide two-way door | Fast reversible step 1 |
| Narrow exit | Slow step 2 |

```mermaid
flowchart LR
    R["2 NO (reactant)"] -->|"fast forward: k1 [NO]^2"| I["N2O2 (intermediate)"]
    I -->|"fast reverse: k-1 [N2O2]"| R
    I -->|"slow: k2 [N2O2][O2]"| P["2 NO2 (product)"]
```

The diagram shows the structure: two heavy fast arrows between R and I, and one thin slow arrow leaving I. Everything in this unit follows from that shape.

#### The procedure, with reasons

| Step | Action | Why it works |
| --- | --- | --- |
| 1 | Write the slow step's rate law from its molecularity. | The slow step sets the overall speed (ch05.it04). |
| 2 | Check for an intermediate in it. If none, you are done. | Only reactants and products can be controlled in an experiment. |
| 3 | Find the fast reversible step that makes the intermediate. Write its forward and reverse rates, and set them equal. | The slow step drains the intermediate very slowly, so fast forward and reverse traffic fixes its level. |
| 4 | Solve that one equation for the intermediate's concentration. | This is the "rearrange one equation" skill. |
| 5 | Substitute into Step 1's result. Merge constants into one $k_{obs}$. | Now only reactants remain. |
| 6 | Check that the step really is "much faster" in the reverse direction than the slow step's drain. | The approximation fails otherwise (see Boundary Conditions). |

#### Worked example: 2NO + O₂ → 2NO₂

*Model note:* we treat this mechanism as a given model for practice. Whether it matches the real molecules is a separate experimental question that this unit does not settle.

**Step 1: slow-step rate law.** Step 2 is bimolecular (two particles collide), so rate = $k_2[\mathrm{N_2O_2}][\mathrm{O_2}]$.

**Step 2: intermediate check.** N₂O₂ is made in step 1 and used up in step 2. It is not in the overall equation, so it is an intermediate. It must go.

**Step 3: set forward = reverse for step 1.**

- Forward, 2NO → N₂O₂, is bimolecular: rate = $k_1[\mathrm{NO}]^2$.
- Reverse, N₂O₂ → 2NO, is unimolecular: rate = $k_{-1}[\mathrm{N_2O_2}]$.

Pre-equilibrium condition:

$$
k_1[\mathrm{NO}]^2 = k_{-1}[\mathrm{N_2O_2}]
$$

**Step 4: solve.** Divide both sides by $k_{-1}$:

$$
[\mathrm{N_2O_2}] = \frac{k_1}{k_{-1}}[\mathrm{NO}]^2
$$

**Step 5: substitute.**

$$
\text{rate} = k_2\cdot\frac{k_1}{k_{-1}}[\mathrm{NO}]^2[\mathrm{O_2}] = k_{obs}[\mathrm{NO}]^2[\mathrm{O_2}],\qquad k_{obs}=\frac{k_2k_1}{k_{-1}}
$$

Orders: 2 in NO, 1 in O₂, 3 overall. The units of $k_{obs}$ are M⁻² s⁻¹, matching third order. The ratio $k_1/k_{-1}$ has units of M⁻¹, so it converts [NO]² into a concentration.

*Note:* the overall equation makes 2NO₂ per slow-step event. If you track NO₂ directly, the rate differs by a constant factor of 2, which folds into the constant.

#### Numbers, to see it happening

Take $k_1 = 50\ \mathrm{M^{-1}s^{-1}}$, $k_{-1}=1000\ \mathrm{s^{-1}}$, $k_2 = 0.20\ \mathrm{M^{-1}s^{-1}}$, $[\mathrm{NO}]=[\mathrm{O_2}]=0.10$ M.

| Quantity | Calculation | Value |
| --- | --- | --- |
| Forward step 1 | $50\times(0.10)^2$ | 0.50 M/s |
| [N₂O₂] from balance | $0.50/1000$ | $5.0\times10^{-4}$ M |
| Reverse step 1 | $1000\times5.0\times10^{-4}$ | 0.50 M/s (matches) |
| Slow step 2 | $0.20\times5.0\times10^{-4}\times0.10$ | $1.0\times10^{-5}$ M/s |
| Formula check | $\frac{0.20\times50}{1000}\times(0.10)^2\times0.10$ | $1.0\times10^{-5}$ M/s |

The wide-door traffic (0.50 M/s each way) is 50,000 times the narrow-exit flow ($1.0\times10^{-5}$ M/s). That gap is what makes "forward = reverse" a good approximation.

> [!question]  
> Keeping $[\mathrm{O_2}]=0.10$ M, you double [NO] to 0.20 M. By what factor does [N₂O₂] change? By what factor does the overall rate change? Use the balance, not the final formula, for [N₂O₂].

> [!check]- Answer & Why  
> From $k_1[\mathrm{NO}]^2 = k_{-1}[\mathrm{N_2O_2}]$, doubling [NO] multiplies the left side by $2^2=4$, so [N₂O₂] rises 4×, to $2.0\times10^{-3}$ M. The slow step is proportional to [N₂O₂] (with [O₂] fixed), so the rate also rises 4×: $0.20\times2.0\times10^{-3}\times0.10 = 4.0\times10^{-5}$ M/s. This matches the second-order dependence on NO in the final rate law, and it shows the intermediate's level carries NO's squared dependence into the rate.

#### Two ideas that feel right but are wrong

**Misconception 1: "The intermediate can stay in the final rate law."**  
It cannot. An intermediate starts at zero and cannot be loaded into the flask. A rate law has to be a recipe you can test by choosing starting concentrations. The balance in step 3 lets you replace the intermediate with reactants, as you just did.

**Misconception 2: "A fast reversible step stops once its rates balance."**  
Balanced does not mean stopped. In our numbers, step 1 runs at 0.50 M/s in each direction, continuously. What is constant is the *concentration* of N₂O₂, because it is made as fast as it is destroyed. Each N₂O₂ molecule lasts only about $1/k_{-1}\approx 1$ millisecond before falling apart. The traffic never stops. And because step 2 slowly leaks intermediate away, the balance is an approximation, not an exact stop.

#### Kinetic control versus thermodynamic control, made explicit

Two different questions are easy to confuse:

| Question | Tool | What decides it |
| --- | --- | --- |
| *Can* the overall change go? | Sign of ΔG for the overall reaction | Stability of products versus reactants |
| *How fast*, and by what route? | Rate law and barrier heights | Height of the highest barrier on the route |

**Kinetic control** means the route with the lowest barrier decides what happens in the time available. **Thermodynamic control** means that when competing outcomes can convert back and forth quickly enough, the lowest-G (most stable) outcome wins. This unit uses reversibility only inside a mechanism. The first step has time to balance its forward and reverse traffic. Overall progress is controlled by the slow step's barrier, which is kinetic control.

This is why "ΔG is very negative" never implies "fast". A reaction can be strongly spontaneous and still crawl because its slow step has a high barrier. The pre-equilibrium step itself is fast because its barriers are low, not because it is downhill. Its intermediate can be scarce (5.0×10⁻⁴ M against 0.10 M of NO).

### Faded Example

Same procedure, new reaction, now with an **inverse order** (a negative exponent).

*Model note:* treat this mechanism as given for practice.

- Step 1 (fast, reversible): O₃ ⇌ O₂ + O (forward $k_1$, reverse $k_{-1}$)
- Step 2 (slow): O + O₃ → 2O₂ ($k_2$)

Adding the steps and cancelling O gives 2O₃ → 3O₂.

**Step A (done for you):** the slow step is bimolecular, so rate = $k_2[\mathrm{O}][\mathrm{O_3}]$. O is an intermediate, so it must be eliminated.

> [!question]  
> **Step B:** Write the forward and reverse rates of step 1 from their molecularity, and set them equal. (Hint: the forward step has one particle, the reverse has two.)  
> **Step C:** Solve for [O].  
> **Step D:** Substitute into Step A. State the order in O₃, the order in O₂, and the overall order.  
> **Step E:** Find the units of $k_{obs}$ and confirm they match the overall order.  
> **Step F (in words):** Explain why adding O₂ should slow this reaction.

> [!check]- Answer & Why  
> **B:** Forward (one particle falls apart): $k_1[\mathrm{O_3}]$. Reverse (two particles collide): $k_{-1}[\mathrm{O_2}][\mathrm{O}]$. Balance: $k_1[\mathrm{O_3}] = k_{-1}[\mathrm{O_2}][\mathrm{O}]$.
>
> **C:** Divide by $k_{-1}[\mathrm{O_2}]$: $[\mathrm{O}] = \dfrac{k_1}{k_{-1}}\dfrac{[\mathrm{O_3}]}{[\mathrm{O_2}]}$.
>
> **D:** rate $= k_2\cdot\dfrac{k_1}{k_{-1}}\dfrac{[\mathrm{O_3}]^2}{[\mathrm{O_2}]} = k_{obs}\dfrac{[\mathrm{O_3}]^2}{[\mathrm{O_2}]}$. The order in O₃ is 2, in O₂ is −1, and overall is $2-1=1$.
>
> **E:** rate (M/s) $= k_{obs}\cdot M^2/M = k_{obs}\cdot M$, so $k_{obs}$ has units s⁻¹, which is first-order units. Check: $k_1$ is s⁻¹, $k_{-1}$ is M⁻¹s⁻¹, so $k_1/k_{-1}$ is M, and times $k_2$ (M⁻¹s⁻¹) gives s⁻¹.
>
> **F:** More O₂ speeds up the reverse of step 1, which re-forms O₃ from O and O₂. That lowers [O], and since the slow step needs O, the overall rate falls. A product of the reaction slows the reaction, and that is what a negative order means here.

### Boundary Conditions & Failure Modes

The whole procedure rests on one condition: **the intermediate must fall back to reactants far more often than it moves forward to product.** Written for our first mechanism, that means $k_{-1} \gg k_2[\mathrm{O_2}]$. There is no sharp cutoff, and the larger the ratio, the better the approximation.

| Regime | What happens to the intermediate | Rate law |
| --- | --- | --- |
| Reverse much faster than forward-to-product ($k_{-1}\gg k_2[\mathrm{O_2}]$) | Almost always returns to reactants, so its level is set by the balance | Pre-equilibrium result: $\frac{k_2k_1}{k_{-1}}[\mathrm{NO}]^2[\mathrm{O_2}]$ |
| Forward-to-product much faster ($k_2[\mathrm{O_2}]\gg k_{-1}$) | Almost every intermediate formed goes on to product | Step 1 is the bottleneck: rate $\approx k_1[\mathrm{NO}]^2$ (the ch05.it04 case) |
| Comparable | Neither shortcut is valid | Not covered here |

**Failure modes:**

- Applying the balance when step 2 is *not* slower. This gives a wrong rate law that looks plausible.
- Setting forward = reverse for the **slow** step. The balance applies only to the fast reversible step.
- Using the overall equation's coefficients as exponents. Exponents come from the elementary steps.
- Leaving the intermediate in the answer.
- Forgetting that steps *after* the slow step (such as a fast final step) do not appear in the rate law.
- Treating a rate law that matches the data as proof of the mechanism. Agreement supports a mechanism but cannot prove it, since other mechanisms can give the same rate law. Disagreement rules a mechanism out.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem 1 (unassisted).** A proposed mechanism for CHCl₃ + Cl₂ → CCl₄ + HCl is:
>
> - Step 1 (fast, reversible): Cl₂ ⇌ 2Cl ($k_1$ forward, $k_{-1}$ reverse)
> - Step 2 (slow): Cl + CHCl₃ → HCl + CCl₃ ($k_2$)
> - Step 3 (fast): CCl₃ + Cl → CCl₄ ($k_3$)
>
> (a) Confirm the steps sum to the overall equation. (b) Derive the rate law in terms of reactants only. (c) If [Cl₂] is raised 4-fold and [CHCl₃] 2-fold, by what factor does the rate change?
>
> **Problem 2 (transfer).** Consider X + Y ⇌ I (fast, $k_1$, $k_{-1}$), then I + Z → P (slow, $k_2$). Two lab conditions: (i) $k_{-1}=3.0\times10^{3}\ \mathrm{s^{-1}}$ and $k_2[\mathrm{Z}]=4.0\ \mathrm{s^{-1}}$; (ii) $k_{-1}=3.0\ \mathrm{s^{-1}}$ and $k_2[\mathrm{Z}]=4.0\times10^{3}\ \mathrm{s^{-1}}$. For each, state which regime applies and give the rate law.

> [!check]- Answer & Why  
> **Problem 1(a):** Add the steps. Cl₂ + Cl + CHCl₃ + CCl₃ + Cl → 2Cl + HCl + CCl₃ + CCl₄. Cancelling two Cl and one CCl₃ from both sides leaves Cl₂ + CHCl₃ → HCl + CCl₄. ✓
>
> **1(b):** Slow step 2: rate = $k_2[\mathrm{Cl}][\mathrm{CHCl_3}]$. Cl is an intermediate. Step 1 balance (forward unimolecular, reverse bimolecular): $k_1[\mathrm{Cl_2}] = k_{-1}[\mathrm{Cl}]^2$. Divide by $k_{-1}$ and take the square root: $[\mathrm{Cl}] = \left(\dfrac{k_1}{k_{-1}}\right)^{1/2}[\mathrm{Cl_2}]^{1/2}$. Substituting gives rate $= k_2\left(\dfrac{k_1}{k_{-1}}\right)^{1/2}[\mathrm{CHCl_3}][\mathrm{Cl_2}]^{1/2}$. This has **order ½** in Cl₂, order 1 in CHCl₃, and overall order 1.5. Step 3 comes after the slow step, so it does not enter. The ½ arises because the reverse step needs *two* Cl particles, so [Cl] depends on the square root of [Cl₂].
>
> **1(c):** $4^{1/2}\times 2^{1} = 2\times2 = 4$, so the rate rises 4-fold.
>
> **Problem 2(i):** Reverse return (3000 s⁻¹) is far greater than forward drain (4 s⁻¹), so the pre-equilibrium regime applies. From $k_1[\mathrm X][\mathrm Y]=k_{-1}[\mathrm I]$, rate $=\dfrac{k_1k_2}{k_{-1}}[\mathrm X][\mathrm Y][\mathrm Z]$ (first order in each reactant).
>
> **2(ii):** Forward drain (4000 s⁻¹) is far greater than reverse return (3 s⁻¹), so almost every I proceeds to P. The bottleneck is *making* I: rate $\approx k_1[\mathrm X][\mathrm Y]$, with **zero order in Z**. This shows the same mechanism can give different rate laws under different conditions, which is why Step 6 of the procedure matters.

### Retention Anchors

**Decision triggers**

- The slow step's rate law contains an intermediate → find the fast reversible step that makes it.
- Two-way fast step plus slow follow-up → set forward = reverse for the fast step only.
- Final rate law must contain only species you can load into the flask.

**Invariants**

- Each elementary rate law follows its own molecularity, including the *reverse* step.
- The constant in the answer is a combination such as $k_2k_1/k_{-1}$. Check that its units match the overall order.
- Inverse or fractional orders come from the algebra of the balance, not from the overall equation.

**Error traps**

- "Balanced rates means stopped." No. Traffic continues at equal, non-zero speed.
- "Intermediate stays in the answer." Never.
- "Very negative ΔG means fast." No. The slow step's barrier controls speed.
- Applying the shortcut without checking that the reverse of step 1 is much faster than the slow step's drain.
- Including steps after the slow step in the rate law.
