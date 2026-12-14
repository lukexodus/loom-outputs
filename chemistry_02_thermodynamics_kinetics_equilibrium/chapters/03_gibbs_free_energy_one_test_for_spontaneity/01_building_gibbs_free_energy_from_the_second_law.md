## Building Gibbs Free Energy from the Second Law

*Defaults used throughout: temperature is 298 K (25 °C) unless stated, and the quantities are for 1 mol of the change as written. ΔH and ΔS values are rounded from reference tables.*

### Advance Organizer

**Where this fits.** Chapter 1 gave you ΔH, the heat a change exchanges at constant pressure. Chapter 2 gave you entropy, and the second law, which says a change happens on its own only if the **total** entropy of system plus surroundings rises. That test works, but it needs two calculations every time: one for the system and one for the surroundings.

**The problem this unit solves.** We want a single number, computed from the system's own data, whose sign gives the direction. We will build it from the second law instead of memorizing it.

**Refresher (ch02.it05).** The second law says $\Delta S_{total} = \Delta S_{sys} + \Delta S_{surr} > 0$ for a spontaneous change. *Spontaneous* means "happens on its own, with no continuous outside push". It says nothing about how fast. The surroundings' share is $\Delta S_{surr} = -\Delta H_{sys}/T$.

**Skill used.** Rearranging one equation to isolate an unknown. Here we multiply an equation through by a factor and watch what it does to an inequality.

**Three new ideas (budget):** $G = H - TS$, $\Delta G = \Delta H - T\Delta S$, and $\Delta G < 0$ as the direction test.

> [!question] Entry Prediction  
> A "instant cold pack" holds solid ammonium nitrate and a bag of water. When you break the bag, the solid dissolves and the pack gets cold. Cold means the mixture is *taking in* heat from its surroundings, an energy "uphill" step (ΔH is positive, +25.7 kJ per mole).
>
> Before reading further, commit to a prediction. Does dissolving happen on its own, or would it need a continuous energy push? What is your reason?
>
> > [!check]- Answer & Why  
> > It happens on its own. The energy cost is real, because the surroundings lose heat and their entropy drops. But the ions leaving a rigid crystal and spreading through water add a larger amount of system entropy. The total entropy rises, so the second law allows it. If you predicted "uphill, so no", you were counting only the energy half of the ledger. This unit builds a tool that counts both halves at once.

### Intuition to Formalism (Concreteness Fading)

#### Step 1. Concrete: the cold pack, done the long way

**Worked Example 1** (1 mol NH₄NO₃ dissolving at 298 K).  
Given: $\Delta H = +25.7$ kJ and $\Delta S_{sys} = +108.7$ J/K.

1. **Surroundings' entropy change.** By conservation of energy, the heat the system absorbs is exactly the heat the surroundings lose. At constant pressure that heat is $\Delta H$. Convert to joules first, because entropy is in J/K: $\Delta S_{surr} = -\dfrac{25{,}700\ \text{J}}{298\ \text{K}} = -86.2$ J/K. *Why negative:* the surroundings lost heat, so their entropy fell.
2. **Total.** $\Delta S_{total} = +108.7 + (-86.2) = +22.5$ J/K. *Why this matters:* it is positive, so the second law says the change is spontaneous.

Two calculations were needed. Now look for the shortcut.

#### Step 2. Representational: derive the single number

The diagram shows the chain from the second law to the new quantity. Each arrow is something you already know.

```mermaid
flowchart TD
  A["Second law: spontaneous if ΔS_total = ΔS_sys + ΔS_surr is positive"] --> B["Energy conservation: heat gained by surroundings = −ΔH_sys (constant P)"]
  B --> C["ΔS_surr = −ΔH_sys / T"]
  C --> D["ΔS_total = ΔS_sys − ΔH_sys / T"]
  D --> E["Multiply both sides by −T (T in kelvin is positive, so −T is negative and flips the inequality)"]
  E --> F["−T · ΔS_total = ΔH_sys − T · ΔS_sys"]
  F --> G["Name it: ΔG = ΔH − TΔS"]
  G --> H{"ΔG negative?"}
  H -- "yes" --> I["ΔS_total positive: change as written is spontaneous"]
  H -- "no (ΔG positive)" --> J["The reverse change is the spontaneous one"]
```

Everything on the right of the equals sign in the second-to-last box uses only **system** quantities. The surroundings are already folded in. That is the whole trick.

Back to the cold pack, now with the shortcut:

| Term | What it represents | Cold-pack value (298 K) |
| --- | --- | --- |
| $\Delta H$ | energy "cost": heat the surroundings must supply | +25.7 kJ |
| $-T\Delta S$ | disorder "payoff", converted to energy units | −(298)(0.1087) = −32.4 kJ |
| $\Delta G$ | cost minus payoff | **−6.7 kJ** |

This matches $-T\Delta S_{total} = -(298)(22.5\ \text{J/K}) = -6.7$ kJ from the long way.

#### Step 3. Abstract: the invariant rule

**Gibbs energy** is the bookkeeping quantity $G = H - TS$, where $H$ is enthalpy, $S$ is the **system's** entropy, and $T$ is the temperature in kelvin. For a change at constant temperature:

$$
\Delta G = G_{final} - G_{initial} = (H_f - TS_f) - (H_i - TS_i) = \Delta H - T\Delta S
$$

**The direction test:**

- $\Delta G < 0$: the change as written is spontaneous (total entropy rises).
- $\Delta G > 0$: the change as written is not spontaneous. The **reverse** change is.
- $\Delta G = 0$: no net direction. Neither way lowers $G$.

**Boundary conditions.** The derivation used $\Delta S_{surr} = -\Delta H/T$. That is valid only if the system's heat is exchanged at constant pressure, with surroundings that stay at the same constant temperature $T$. So the test applies at **constant T and P**. Also, $T$ must be in kelvin, so $-T$ is reliably negative and the inequality flips as the diagram shows.

**Unit trap:** $\Delta H$ is usually in kJ and $\Delta S$ in J/K. Convert one before combining.

#### Step 4. Faded Example (you finish it)

**Faded Example 1.** Ice melts: $\text{H}_2\text{O(s)} \rightarrow \text{H}_2\text{O(l)}$ at 298 K. $\Delta H = +6.01$ kJ and $\Delta S = +22.0$ J/K. Steps 1 and 2 are done for you.

1. Convert $\Delta S$ to kJ/K: $0.0220$ kJ/K.
2. Compute $T\Delta S = (298)(0.0220) = 6.56$ kJ.

> [!question] Step 3  
> Finish: compute $\Delta G$ and state whether ice melts on its own at 298 K.
>
> > [!check]- Answer & Why  
> > $\Delta G = 6.01 - 6.56 = -0.55$ kJ. Negative, so melting is spontaneous at 25 °C. Melting absorbs heat, which is an energy cost, yet it goes because the disorder payoff (6.56 kJ) beats the cost (6.01 kJ).

> [!question] Step 4 (cross-check by the long way)  
> Compute $\Delta S_{surr}$ and $\Delta S_{total}$. Then check that $-T\Delta S_{total}$ equals your $\Delta G$.
>
> > [!check]- Answer & Why  
> > $\Delta S_{surr} = -6010/298 = -20.2$ J/K. $\Delta S_{total} = 22.0 - 20.2 = +1.8$ J/K. Then $-(298)(1.83) \approx -545$ J $\approx -0.55$ kJ. The two routes agree because $\Delta G$ is $-T\Delta S_{total}$ by construction. This is why a negative $\Delta G$ always means the total entropy rose.

### First-Principles Mechanism & Misconceptions

**Why one sign decides everything.** $\Delta G = -T\Delta S_{total}$, and $T$ is always positive. So $\Delta G$ is a rescaled copy of the second law's quantity with the sign flipped. Negative $\Delta G$ and positive $\Delta S_{total}$ are the same statement in two units.

#### Misconception 1: "Every exothermic reaction is spontaneous"

> [!question] Predict  
> Freezing water releases heat ($\Delta H = -6.01$ kJ/mol), so it is exothermic. Will a dish of liquid water at 25 °C freeze on its own?
>
> > [!check]- Answer & Why  
> > No. Everyday experience says so, which is the point. If "exothermic means spontaneous" were true, water would freeze at any temperature.

**Refute.** Freezing is the reverse of melting, so both $\Delta H$ and $\Delta S$ flip sign: $\Delta H = -6.01$ kJ and $\Delta S = -22.0$ J/K.

$$
\Delta G = -6.01 - (298)(-0.0220) = -6.01 + 6.56 = +0.55\ \text{kJ}
$$

Positive, so freezing at 25 °C is **not** spontaneous. The reverse (melting) is.

**Repair.** $\Delta H$ is only the surroundings' half of the ledger. Releasing heat raises the surroundings' entropy, but if the system itself becomes more ordered by a large enough amount, the total can still fall. The sign of $\Delta H$ alone cannot call the direction. Only $\Delta G$ counts both halves.

#### Misconception 2: "ΔG < 0 means the reaction is fast"

> [!question] Predict  
> For $2\text{H}_2\text{(g)} + \text{O}_2\text{(g)} \rightarrow 2\text{H}_2\text{O(l)}$, $\Delta H = -571.6$ kJ and $\Delta S = -326.5$ J/K. Compute $\Delta G$ at 298 K. Then predict: a sealed container of H₂ and O₂ at room temperature has an extremely negative $\Delta G$. What do you expect to see over the next minute?
>
> > [!check]- Answer & Why  
> > $\Delta G = -571.6 - (298)(-0.3265) = -571.6 + 97.3 = -474.3$ kJ. Hugely negative. Yet the mixture sits unchanged for years until a spark or a catalyst arrives. If you predicted instant action, you equated "strongly downhill" with "fast".

**Refute.** $\Delta G$ compares only the **start state** and the **end state**. It never looks at the path between them. Picture a boulder on a ledge with a small rock in front of it, and a deep valley below. The valley is lower, so rolling there is "spontaneous". But the boulder stays put until something pushes it over the small obstacle. Diamond turning into graphite has $\Delta G = -2.9$ kJ/mol, so graphite is the lower-$G$ form. Diamonds nonetheless last for geological ages.

**Repair.** $\Delta G < 0$ means **downhill exists**. How quickly anything moves downhill is a separate question about the path, taken up in the reaction-rates chapters. This contrast has names:

|  | Thermodynamic control | Kinetic control |
| --- | --- | --- |
| Question asked | Which end state has lower $G$? | Which end state does the available path reach first? |
| Decided by | $\Delta G$ (this unit) | The height of the obstacle on the path |
| H₂ + O₂ at 25 °C | Says: water | Says: wait |

When a system has several possible outcomes, the lowest-$G$ one wins only if the system has the time and the means to get there. A well-known organic example (HBr adding to butadiene) gives different main products at low versus high temperature for exactly this reason. You will meet it later.

#### Boundary note on equilibrium

"Spontaneous" does not mean "goes until every reactant is used up", and "balanced" does not mean "frozen". $\Delta G$ here is a direction test for the change as written. When $\Delta G$ for a change is exactly zero, the test gives neither direction. That is the thermodynamic meaning of equilibrium, and it is not a stopped process. The equilibrium chapter returns to how far a reaction goes.

### Contrasting Cases

All at 298 K, per mole of the change as written.

| Case | $\Delta H$ (kJ) | $\Delta S$ (J/K) | $T\Delta S$ (kJ) | $\Delta G$ (kJ) | Observed? |
| --- | --- | --- | --- | --- | --- |
| A. NH₄NO₃ dissolving | +25.7 | +108.7 | +32.4 | **−6.7** | Yes, spontaneous |
| B. Ice melting | +6.01 | +22.0 | +6.56 | **−0.55** | Yes, spontaneous |
| C. Water freezing | −6.01 | −22.0 | −6.56 | **+0.55** | No (reverse happens) |
| D. 2H₂ + O₂ → 2H₂O(l) | −571.6 | −326.5 | −97.3 | **−474.3** | Spontaneous, yet no visible change without a trigger |
| E. (non-example) diamond → graphite | −1.9 | +3.4 | +1.0 | **−2.9** | $\Delta G < 0$ but nothing seen |

> [!question] Compare  
> Cases A and B are endothermic yet spontaneous. Case C is exothermic yet not spontaneous. Case D has a *negative* $\Delta S$ yet a very negative $\Delta G$. What single feature of the formula explains all of these? And what do D and E show that the formula cannot?
>
> > [!check]- Answer & Why  
> > The formula weighs two terms, $\Delta H$ and $-T\Delta S$, so neither sign alone decides the outcome. In D, the $\Delta H$ term (−571.6) overwhelms a small payoff penalty (+97.3). D and E show the limit of the formula: $\Delta G$ calls the *direction* of the change, not whether you will *see* it happen. Seeing it also depends on the path, which is kinetic control.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Starting from $\Delta S_{total} = \Delta S_{sys} - \Delta H_{sys}/T$, show in two lines why $\Delta S_{total} > 0$ becomes $\Delta G < 0$. State where the inequality flips and why.
>
> > [!check]- Answer & Why  
> > Multiply both sides by $-T$: $-T\Delta S_{total} = \Delta H - T\Delta S_{sys}$, and define the right side as $\Delta G$. Because $T$ (in kelvin) is positive, $-T$ is negative, so $\Delta S_{total} > 0$ becomes $\Delta G < 0$. The flip happens at the multiplication by a negative number. The derivation holds only at constant T and P, because $\Delta S_{surr} = -\Delta H/T$ relies on heat exchanged at constant pressure with surroundings at the same constant temperature.

> [!question] 2. Discrimination  
> At 298 K, reaction X has $\Delta H = -40$ kJ and $\Delta S = -200$ J/K. Reaction Y has $\Delta H = +30$ kJ and $\Delta S = +150$ J/K. Which is spontaneous as written? Explain why the exothermic one is not the obvious winner.
>
> > [!check]- Answer & Why  
> > X: $\Delta G = -40 - (298)(-0.200) = -40 + 59.6 = +19.6$ kJ, **not** spontaneous. Y: $\Delta G = +30 - (298)(0.150) = 30 - 44.7 = -14.7$ kJ, **spontaneous**. X releases heat, but it also loses system entropy by a large amount, so the $-T\Delta S$ term is a large positive penalty. Y costs energy but gains more disorder payoff than it costs.

> [!question] 3. Novel transfer  
> Heating limestone: $\text{CaCO}_3\text{(s)} \rightarrow \text{CaO(s)} + \text{CO}_2\text{(g)}$ has $\Delta H = +178.3$ kJ and $\Delta S = +160.5$ J/K. (a) Compute $\Delta G$ at 298 K. (b) Is limestone expected to decompose at room temperature? (c) What is the sign of $\Delta G$ for the reverse reaction, and what does it say? (d) Does your answer to (b) tell you how fast anything happens?
>
> > [!check]- Answer & Why  
> > (a) $\Delta G = 178.3 - (298)(0.1605) = 178.3 - 47.8 = +130.5$ kJ. (b) Positive, so no, it is not spontaneous. A gas is released, which boosts entropy, but the large energy cost dominates. [Inference: a margin of 130 kJ is large enough that modest changes in conditions would not flip the call.] (c) The reverse reaction flips both $\Delta H$ and $\Delta S$, so its $\Delta G$ is **−130.5 kJ**, and the reverse direction is the spontaneous one. (d) No. $\Delta G$ gives direction only. Whether CaO takes up CO₂ quickly or slowly is a kinetic-control question.

> [!question] 4. Spiral link (ch01.it03 and ch02.it05)  
> For $\text{N}_2\text{(g)} + 3\text{H}_2\text{(g)} \rightarrow 2\text{NH}_3\text{(g)}$ at 298 K, $\Delta H = -92.2$ kJ and $\Delta S_{sys} = -198.7$ J/K. (a) Compute $\Delta S_{surr}$. (b) Compute $\Delta S_{total}$. (c) Compute $\Delta G$ by $-T\Delta S_{total}$. (d) Reverse the equation: what are the new $\Delta H$ and the sign of $\Delta G$?
>
> > [!check]- Answer & Why  
> > (a) $\Delta S_{surr} = +92{,}200/298 = +309.4$ J/K. (b) $\Delta S_{total} = -198.7 + 309.4 = +110.7$ J/K. (c) $\Delta G = -(298)(110.7) = -33{,}000$ J $= -33.0$ kJ. As a check, $-92.2 - (298)(-0.1987) = -92.2 + 59.2 = -33.0$ kJ. (d) From ch01.it03, reversing flips the sign of $\Delta H$, giving $+92.2$ kJ. $\Delta S$ flips too, so $\Delta G$ becomes $+33.0$ kJ, and the reverse is not spontaneous at 298 K. This reaction is exothermic with a negative $\Delta S_{sys}$, and still spontaneous. The second-law ledger is why: the surroundings gain more entropy than the system loses.

### Retention Anchors

**Lean primitives**

- $G = H - TS$, with $S$ the **system's** entropy and $T$ in kelvin.
- $\Delta G = \Delta H - T\Delta S$ at constant T and P. Check units: kJ with kJ.
- $\Delta G < 0$: the change as written is spontaneous. $\Delta G > 0$: the reverse is spontaneous. $\Delta G = 0$: no net direction.

**Causal edges**

- Energy conservation → heat gained by surroundings $= -\Delta H_{sys}$ → $\Delta S_{surr} = -\Delta H/T$.
- Second law ($\Delta S_{total} > 0$) × ($-T$, a negative factor) → $\Delta G < 0$. $\Delta G = -T\Delta S_{total}$.
- Boundary: constant T and P; direction only, silent about speed.

**Refuted misconceptions**

- "Every exothermic reaction is spontaneous": false. Freezing water at 25 °C is exothermic with $\Delta G = +0.55$ kJ, because system entropy loss outweighs the surroundings' gain.
- "ΔG < 0 means fast": false. H₂ + O₂ ($\Delta G = -474$ kJ) and diamond → graphite ($-2.9$ kJ) both sit unchanged. $\Delta G$ is thermodynamic control, and speed belongs to kinetic control.

**Next:** ch03.it02 takes the same formula and asks how temperature changes the call.
