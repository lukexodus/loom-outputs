## The Rate-Determining Step

### Advance Organizer

**Goal.** Given a proposed mechanism (a list of elementary steps) and experimental rate data, you will:

1. Decide which step sets the overall speed.
2. Write the rate law that mechanism predicts.
3. Keep or reject the mechanism by comparing that prediction with the data.

**Prerequisites (one-line refresher).** An *elementary step* is a single molecular event, and its rate law follows directly from its molecularity (how many particles collide in that step). *Intermediates* are species made in one step and used up in a later one, so they cancel when the steps are added to give the overall equation.

**Spiral links.** From ch04.it03, you can read a reaction order off initial-rate data. From ch05.it01, a taller barrier means a smaller rate constant, since $k = A e^{-E_a/RT}$.

**Use this procedure when** you have a candidate mechanism and an experimentally measured rate law.

**Simplifying assumption (stated, not assumed silently).** Every step here is treated as going forward only, and one step is much slower than all the others.

---

> [!question] Entry Prediction  
> The reaction $\text{NO}_2 + \text{CO} \to \text{NO} + \text{CO}_2$ was measured at one temperature. The numbers are illustrative.
>
| Experiment | $[\text{NO}_2]$ (M) | $[\text{CO}]$ (M) | Initial rate (M s⁻¹) |
| --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | $5.0\times10^{-3}$ |
| 2 | 0.20 | 0.10 | $2.0\times10^{-2}$ |
| 3 | 0.10 | 0.30 | $5.0\times10^{-3}$ |
>
> Before reading on, (a) guess the rate law from the balanced equation's coefficients, and (b) say what the table actually shows.

> [!check]- Answer & Why  
> (a) The coefficients are all 1, so a natural guess is $\text{rate} = k[\text{NO}_2][\text{CO}]$.
>
> (b) The table contradicts that guess. Tripling $[\text{CO}]$ (experiment 3) changes nothing, so the order in CO is 0. Doubling $[\text{NO}_2]$ (experiment 2) quadruples the rate, so the order in $\text{NO}_2$ is 2. The observed rate law is $\text{rate} = k[\text{NO}_2]^2$.
>
> The overall equation is a bookkeeping statement about atoms. It does not say how particles collide, so it cannot give the rate law. Only an elementary step's molecularity does that. A mechanism has to explain why CO does not appear in the rate law at all.

---

### Conceptual Why + Worked Example

#### Why one step controls the speed

Picture a two-station car wash. Station A soaps each car and takes 10 minutes. Station B rinses each car and takes 1 minute. Cars leave at one per 10 minutes. If you make the rinse twice as fast, nothing changes. If you slow the soaping station, the whole line slows. The slowest station is the bottleneck, and its speed is the line's speed.

A mechanism works the same way. The **rate-determining step** is the slowest elementary step. The overall rate cannot exceed the speed of that step, because products cannot appear faster than the bottleneck passes material along.

The energy picture shows why one step is slow. Each step has its own barrier (activation energy, from ch05.it01). A taller barrier means a smaller $k$ in $k = Ae^{-E_a/RT}$, so that step is slower. This assumes the steps have similar $A$ values, which is the usual case.

```
(svg_diagram)
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" role="img" aria-label="Energy profile with two barriers; the first is taller">  
<title>Energy profile of a two-step mechanism: step 1 has the taller barrier (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<line x1="40" y1="20" x2="40" y2="250" />  
<line x1="40" y1="250" x2="500" y2="250" />  
<path d="M40,200 L90,200 C120,200 130,60 170,60 C210,60 220,150 250,150 C280,150 290,110 330,110 C370,110 380,225 430,225 L480,225" stroke-width="2.5" />  
<line x1="90" y1="200" x2="175" y2="200" stroke-dasharray="4 4" />  
<line x1="250" y1="150" x2="335" y2="150" stroke-dasharray="4 4" />  
<line x1="175" y1="200" x2="175" y2="64" />  
<line x1="335" y1="150" x2="335" y2="114" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="45" y="192">Reactants</text>  
<text x="150" y="48">Transition state 1</text>  
<text x="180" y="135">Ea1 (tall)</text>  
<text x="215" y="172">Intermediate</text>  
<text x="297" y="100">Transition state 2</text>  
<text x="331" y="140" text-anchor="end">Ea2</text>  
<text x="400" y="215">Products</text>  
<text x="270" y="272" text-anchor="middle">Reaction progress</text>  
<text x="14" y="140" transform="rotate(-90 14 140)" text-anchor="middle">Potential energy</text>  
</g>  
</svg>

Step 1 has the taller barrier ($E_{a1} > E_{a2}$), so step 1 is the rate-determining step in this picture.

#### Worked example: testing a mechanism against data

**Proposed Mechanism A** for $\text{NO}_2 + \text{CO} \to \text{NO} + \text{CO}_2$:

- Step 1 (slow): $\text{NO}_2 + \text{NO}_2 \to \text{NO}_3 + \text{NO}$
- Step 2 (fast): $\text{NO}_3 + \text{CO} \to \text{NO}_2 + \text{CO}_2$

**Step 0. Check that the steps sum to the overall equation.** A mechanism that fails this is not a mechanism for this reaction at all.  
Adding the two steps gives $2\text{NO}_2 + \text{NO}_3 + \text{CO} \to \text{NO}_3 + \text{NO} + \text{NO}_2 + \text{CO}_2$. Cancel $\text{NO}_3$ (the intermediate) from both sides and one $\text{NO}_2$ from both sides. That leaves $\text{NO}_2 + \text{CO} \to \text{NO} + \text{CO}_2$, which matches. ✓

**Step 1. Identify the slow step.** The problem states step 1 is slow. *Why this matters:* the overall rate equals the rate of this step, because step 2 is fast enough to use up $\text{NO}_3$ as quickly as step 1 makes it.

**Step 2. Write the slow step's rate law from its molecularity.** Step 1 is a collision of two $\text{NO}_2$ particles, so

$$
\text{rate} = k[\text{NO}_2][\text{NO}_2] = k[\text{NO}_2]^2
$$

*Why this is allowed:* for an elementary step, the exponents equal the number of particles colliding. This differs from an overall equation, where exponents must come from experiment.

**Step 3. Check for intermediates.** The expression contains only $\text{NO}_2$, a reactant, which we can measure. ✓ If an intermediate had appeared, we could not compare with data yet.

**Step 4. Compare with the data.** Predicted: second order in $\text{NO}_2$, zero order in CO. Observed (entry prediction): exactly that. The mechanism survives. We can even get the constant: $k = \dfrac{5.0\times10^{-3}\ \text{M s}^{-1}}{(0.10\ \text{M})^2} = 0.50\ \text{M}^{-1}\text{s}^{-1}$.

**Why CO is missing from the rate law:** CO only enters at the fast step. The line is already limited by the slow step, so it never matters how much CO is waiting. This is the "faster rinse changes nothing" idea from the car wash.

```mermaid
flowchart TD
  A["Candidate mechanism"] --> B{"Steps sum to overall equation?"}
  B -- No --> X["Reject: not a mechanism for this reaction"]
  B -- Yes --> C["Identify the slow step"]
  C --> D["Write slow-step rate law from molecularity"]
  D --> E{"Only measurable reactants appear?"}
  E -- "No: intermediate appears" --> F["Cannot compare yet: needs a later technique"]
  E -- Yes --> G{"Matches experimental rate law?"}
  G -- No --> H["Reject mechanism"]
  G -- Yes --> I["Survives: supported, not proven"]
```

---

### Faded Example

The reaction $\text{H}_2 + 2\,\text{ICl} \to \text{I}_2 + 2\,\text{HCl}$ gives these illustrative data:

| Experiment | $[\text{H}_2]$ (M) | $[\text{ICl}]$ (M) | Initial rate (M s⁻¹) |
| --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | $1.5\times10^{-3}$ |
| 2 | 0.20 | 0.10 | $3.0\times10^{-3}$ |
| 3 | 0.10 | 0.20 | $3.0\times10^{-3}$ |

Two candidate mechanisms:

- **Mechanism X.** Step 1 (slow): $\text{H}_2 + \text{ICl} \to \text{HI} + \text{HCl}$. Step 2 (fast): $\text{HI} + \text{ICl} \to \text{I}_2 + \text{HCl}$.
- **Mechanism Y.** Step 1 (slow): $\text{ICl} + \text{ICl} \to \text{I}_2 + \text{Cl}_2$. Step 2 (fast): $\text{H}_2 + \text{Cl}_2 \to 2\,\text{HCl}$.

Both sum correctly to the overall equation (Step 0 is done for you). **Fill in the blanks.**

1. Observed orders: in $\text{H}_2$ = ___, in ICl = ___.
2. Mechanism X: slow step is a collision of ___ with ___, so rate = ___.
3. Mechanism Y: slow step is a collision of ___ with ___, so rate = ___.
4. Which mechanism survives? ___ Give $k$ with units for the survivor.

> [!question] Fill in the four steps above, then open the key.

> [!check]- Answer & Why
>
> 1. Doubling $[\text{H}_2]$ doubles the rate: first order. Doubling $[\text{ICl}]$ also doubles the rate: first order. Observed: $\text{rate} = k[\text{H}_2][\text{ICl}]$.
> 2. X: slow step collides $\text{H}_2$ with ICl, so rate $= k[\text{H}_2][\text{ICl}]$. This matches.
> 3. Y: slow step collides two ICl, so rate $= k[\text{ICl}]^2$. This predicts zero order in $\text{H}_2$ and second order in ICl, which contradicts experiments 2 and 3.
> 4. Mechanism Y is rejected. X survives, meaning it is *consistent with* the data. $k = \dfrac{1.5\times10^{-3}\ \text{M s}^{-1}}{(0.10\ \text{M})(0.10\ \text{M})} = 0.15\ \text{M}^{-1}\text{s}^{-1}$. The units follow from overall order 2.
>
> *Why Y fails even though it is balanced:* both mechanisms add up to the correct equation, so balancing alone cannot choose between them. Only the slow step's molecularity gives a testable prediction.

---

### Boundary Conditions & Failure Modes

#### Failure mode 1: "A match proves the mechanism"

It does not. Consider a made-up rival to Mechanism A, which we call **Mechanism B** (chemically less plausible, but useful for logic):

|  | Step 1 (slow) | Later steps (fast) | Intermediates |
| --- | --- | --- | --- |
| A | $2\text{NO}_2 \to \text{NO}_3 + \text{NO}$ | $\text{NO}_3 + \text{CO} \to \text{NO}_2 + \text{CO}_2$ | $\text{NO}_3$ |
| B | $2\text{NO}_2 \to \text{NO}_3 + \text{NO}$ | $\text{NO}_3 \to \text{NO}_2 + \text{O}$, then $\text{O} + \text{CO} \to \text{CO}_2$ | $\text{NO}_3$, O |

B also sums to $\text{NO}_2 + \text{CO} \to \text{NO} + \text{CO}_2$. Both have the same slow step, so both predict $k[\text{NO}_2]^2$. The rate data cannot tell them apart.

The logic is one-directional. A wrong prediction rejects a mechanism for certain, because the data are what they are. A right prediction only fails to reject it. Chemists gain confidence by also *detecting* a predicted intermediate by other means and by running more tests. Even then, the mechanism remains the best-supported explanation, not a proven fact. [Inference: this is the standard scientific-evidence pattern applied to mechanisms, not a rule peculiar to chemistry.]

#### Failure mode 2: "The first step is always rate-determining"

It is not. The slow step can be any step. Suppose a mechanism has a fast step 1 ($\text{A} + \text{B} \to \text{I}$) and a slow step 2 ($\text{I} + \text{C} \to \text{P}$).

> [!question] Using the procedure, write the slow-step rate law and say whether you can compare it with data yet.

> [!check]- Answer & Why  
> From molecularity, $\text{rate} = k[\text{I}][\text{C}]$. This contains $[\text{I}]$, the concentration of an intermediate. An intermediate is made and consumed quickly, stays at tiny concentrations, and is not something we set up in an experiment. We therefore cannot compare this expression with a table of reactant concentrations yet.
>
> Do not "fix" this by deleting I or by replacing it with a guess. Converting $[\text{I}]$ into measurable quantities needs an extra idea that is the subject of the next unit. For now the procedure's flowchart stops at "cannot compare yet", and that is the correct outcome.

#### Failure mode 3: "Slow step" is a speed claim, not a direction claim

Speed and favorability are different questions:

- **Kinetic control** is about speed. It is set by barriers, and the rate-determining step is where the tallest barrier sits.
- **Thermodynamic control** is about stability. It is set by $\Delta G$, which says which direction is downhill, not how fast the trip is.

Diamond turning into graphite has $\Delta G < 0$ (spontaneous) but is unmeasurably slow, because the barrier is enormous. Conversely, a small barrier tells you nothing about whether $\Delta G$ is favorable. The slowest-step idea says how fast; $\Delta G = \Delta H - T\Delta S$ says whether. When a reaction can lead to different products, the fastest-forming one (lowest barrier) and the most stable one (lowest energy) can differ. How to decide which is collected is for the equilibrium chapter.

#### Where the procedure breaks

| Condition | What goes wrong |
| --- | --- |
| No step is much slower than the others | There is no single bottleneck, and the simple "slow step = rate law" shortcut is not valid |
| Slow step contains an intermediate | Rate law cannot yet be compared with data |
| Steps don't sum to the overall equation | Candidate is not a mechanism for this reaction |
| Using exponents from the overall equation | Order must come from experiment or from an *elementary step* |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] **Unassisted problem.** For $(\text{CH}_3)_3\text{CBr} + \text{OH}^- \to (\text{CH}_3)_3\text{COH} + \text{Br}^-$, call the first reactant RBr. Illustrative initial-rate data:
>
| Experiment | $[\text{RBr}]$ (M) | $[\text{OH}^-]$ (M) | Initial rate (M s⁻¹) |
| --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | $2.0\times10^{-4}$ |
| 2 | 0.20 | 0.10 | $4.0\times10^{-4}$ |
| 3 | 0.10 | 0.30 | $2.0\times10^{-4}$ |
>
> Two candidate mechanisms:
>
> - **M1:** one elementary step, $\text{RBr} + \text{OH}^- \to \text{ROH} + \text{Br}^-$.
> - **M2:** step 1 (slow) $\text{RBr} \to \text{R}^+ + \text{Br}^-$; step 2 (fast) $\text{R}^+ + \text{OH}^- \to \text{ROH}$.
>
> (a) Find the experimental rate law and $k$ with units. (b) State which mechanism each result supports or rejects. (c) A classmate says, "M2 matches, so M2 is proven." Respond in one or two sentences.

> [!check]- Answer & Why  
> (a) Doubling $[\text{RBr}]$ doubles the rate (first order). Tripling $[\text{OH}^-]$ changes nothing (zero order). So $\text{rate} = k[\text{RBr}]$ and $k = \dfrac{2.0\times10^{-4}}{0.10} = 2.0\times10^{-3}\ \text{s}^{-1}$. The units are s⁻¹ because the overall order is 1.
>
> (b) M1 is a single elementary step, so its rate is $k[\text{RBr}][\text{OH}^-]$, which predicts first order in $\text{OH}^-$. Experiment 3 contradicts that, so M1 is rejected. M2's slow step involves only RBr, so it predicts $k[\text{RBr}]$. It matches, and it contains no intermediate, so the comparison is valid. M2 survives.
>
> (c) Agreement shows that M2 is *consistent* with the rate data, not that it is the only possible mechanism. Another mechanism with the same slow step would predict the same rate law, so independent evidence, such as detecting the intermediate $\text{R}^+$, would be needed to raise confidence.

> [!question] **Transfer.** A proposed mechanism for $2\text{NO} + \text{O}_2 \to 2\text{NO}_2$ is step 1 (fast): $2\text{NO} \to \text{N}_2\text{O}_2$; step 2 (slow): $\text{N}_2\text{O}_2 + \text{O}_2 \to 2\text{NO}_2$. A student writes $\text{rate} = k[\text{NO}]^2$ "because the first step is the important one." Find two errors in the student's reasoning, and say what you can and cannot conclude with the tools of this unit.

> [!check]- Answer & Why  
> **Error 1:** the student assumed the first step controls the rate. The problem says step 2 is slow, so step 2 is rate-determining, and the first step is not necessarily the bottleneck.
>
> **Error 2:** the student ignored the slow step's molecularity. Step 2 is a collision of $\text{N}_2\text{O}_2$ with $\text{O}_2$, so the predicted expression is $\text{rate} = k[\text{N}_2\text{O}_2][\text{O}_2]$.
>
> With this unit's tools, you can verify that the steps sum correctly. Adding them and cancelling $\text{N}_2\text{O}_2$ leaves $2\text{NO} + \text{O}_2 \to 2\text{NO}_2$. ✓ You can also see that the predicted expression contains the intermediate $\text{N}_2\text{O}_2$, so you cannot yet compare it with a table of measured $[\text{NO}]$ and $[\text{O}_2]$. Rewriting it in measurable terms needs an idea from the next unit, and guessing at it would not be a valid substitute.

---

### Retention Anchors

**Decision triggers**

- You are given a mechanism and data: first check that the steps sum to the overall equation, then identify the slow step.
- Rate law from the slow step: exponents come from the number of particles colliding in *that* step.
- An intermediate appears in your expression: stop, because you cannot compare with data yet.

**Invariants**

- The overall rate cannot exceed the rate of the slowest step.
- Overall-equation coefficients never give the rate law; experiment or elementary-step molecularity does.
- A taller barrier gives a smaller $k$, which gives a slower step.

**Common error traps**

- ❌ "Matches the data, so it's proven." Matching only fails to reject; contradiction rejects.
- ❌ "Step 1 is always the slow one." The slow step can be anywhere.
- ❌ "Large negative $\Delta G$ means fast." $\Delta G$ speaks to direction, not speed; barriers speak to speed.
- ❌ Deleting an intermediate from a rate law by hand. It needs a method that comes in the next unit.

**Next:** ch05.it05 treats the case where a fast step comes first and the slow step uses its product.
