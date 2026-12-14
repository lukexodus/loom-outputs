## Elementary Steps and Mechanisms

### Advance Organizer

**Where you are.** Chapter 5 asks *how* a reaction gets over its energy barrier. Two earlier ideas are all you need today:

- **Rate laws (ch04.it03):** in $\text{rate}=k[A]^m[B]^n$, the orders $m$ and $n$ must be found by experiment, for example with the method of initial rates.
- **Energy profiles (ch05.it01):** an energy profile plots energy against reaction progress. The peak is the transition state, and its height above the reactants is the activation energy $E_a$.

**The problem this unit solves.** A balanced equation such as $\text{NO}_2 + \text{CO} \rightarrow \text{NO} + \text{CO}_2$ is a bookkeeping summary. In ch00.it03 you learned that its coefficients are mole ratios. It does not say that one NO₂ particle really meets one CO particle in one collision. Many reactions happen as a chain of smaller events. This unit gives you words for the chain and three skills:

1. Check that a proposed chain adds up to the overall equation.
2. Flag species that exist only in the middle of the chain.
3. Write the rate law of each event in the chain.

**Conventions used here (defaults, since the unit is fixed in advance):** all species are gases at one fixed temperature, concentrations are in M (mol/L), and every step is drawn with a single forward arrow.

> [!question] Entry Prediction  
> A lab measures the **initial rate** (ch04.it03) of $\text{NO}_2 + \text{CO} \rightarrow \text{NO} + \text{CO}_2$. The numbers below are *illustrative*, chosen to show the pattern textbooks report for this reaction below about 500 K.
>
| Experiment | $[\text{NO}_2]$ (M) | $[\text{CO}]$ (M) | Initial rate (M/s) |
| --- | --- | --- | --- |
| 1 | 0.10 | 0.10 | 0.0050 |
| 2 | 0.20 | 0.10 | 0.020 |
| 3 | 0.10 | 0.20 | 0.0050 |
>
> **(a)** Suppose the overall equation described one collision of one NO₂ with one CO. What would doubling $[\text{NO}_2]$ do to the rate, and what would doubling $[\text{CO}]$ do?  
> **(b)** Compare with the table. In one sentence, what must be true about how this reaction actually happens? Commit to your guesses before opening the answer.

> [!check]- Answer & Why  
> **(a)** Collision frequency depends on concentration. In a one-NO₂-meets-one-CO event, doubling either concentration doubles the number of possible meetings. The rate would double in each case, giving first order in NO₂ and first order in CO.  
> **(b)** The table shows ×4 for NO₂ (order 2) and ×1 for CO (order 0). The one-collision picture is wrong, so the overall equation is not showing what collides. The reaction must run as more than one event, with two NO₂ particles involved in a single event. How CO enters the chain is spelled out below, and the next unit explains how step speeds combine into the measured law. Today you only build and check the steps.

### Concrete-to-Abstract Model

**Concrete: a road trip.** You buy one ticket, "Start → End." That is the overall equation. The real journey has a stopover town and two mountain passes. A stopover is a place where you can get out and rest. A pass is the highest point of a stretch, and you only cross it. The ticket tells you nothing about stopovers or passes. For that you need the itinerary, which in chemistry is called a **mechanism**: a proposed list of simple events that add up to the overall reaction.

**Representational: the NO₂ + CO itinerary.** An **elementary step** is one single event, either one collision or one particle rearranging, that crosses one barrier in one go. **Molecularity** is the number of reactant particles taking part in that one event.

| Step | Event | Particles in the event | Molecularity |
| --- | --- | --- | --- |
| 1 | $2\,\text{NO}_2 \rightarrow \text{NO}_3 + \text{NO}$ | two NO₂ | bimolecular (2) |
| 2 | $\text{NO}_3 + \text{CO} \rightarrow \text{NO}_2 + \text{CO}_2$ | one NO₃, one CO | bimolecular (2) |

One particle reacting alone is **unimolecular**, two is **bimolecular**, and three is **termolecular**. Termolecular steps are rare. Three particles must arrive together, and by the multiplication rule for independent events, three small chances multiply to a much smaller one.

The commonly taught NO₂ + CO mechanism is shown here as a well-known proposal, not a proven certainty. No mechanism can be proven from the overall equation alone.

```mermaid
flowchart LR
  S1["Step 1<br/>NO₂ + NO₂"] --> I["NO₃<br/>INTERMEDIATE: made in step 1, used in step 2"]
  S1 --> N["NO<br/>final product"]
  I --> S2["Step 2<br/>NO₃ + CO"]
  CO["CO<br/>starting reactant"] --> S2
  S2 --> D["CO₂<br/>final product"]
  S2 --> B["NO₂<br/>one NO₂ given back"]
```

The same mechanism as an energy profile (schematic, heights not to scale). Each step has its own peak, and the valley between the peaks is where the intermediate sits.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 270" role="img" aria-labelledby="prof-title" font-family="sans-serif" font-size="13">  
<title id="prof-title">Energy profile of a two-step mechanism: two transition-state peaks, one intermediate valley (svg_diagram)</title>  
<line x1="50" y1="20" x2="50" y2="240" stroke="currentColor" stroke-width="1.5" />  
<line x1="50" y1="240" x2="540" y2="240" stroke="currentColor" stroke-width="1.5" />  
<text transform="rotate(-90 18 130)" x="18" y="130" text-anchor="middle" fill="currentColor">Energy</text>  
<text x="295" y="262" text-anchor="middle" fill="currentColor">Reaction progress</text>  
<line x1="105" y1="170" x2="520" y2="170" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<path d="M 60 170 L 105 170 C 140 170, 150 70, 190 70 C 230 70, 240 135, 280 135 C 320 135, 330 95, 370 95 C 410 95, 420 205, 455 205 L 520 205" fill="none" stroke="currentColor" stroke-width="2.5" />  
<circle cx="190" cy="70" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="370" cy="95" r="4" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="280" cy="135" r="5" fill="currentColor" />  
<text x="190" y="55" text-anchor="middle" fill="currentColor">Transition state 1 (peak)</text>  
<text x="370" y="80" text-anchor="middle" fill="currentColor">Transition state 2 (peak)</text>  
<text x="280" y="156" text-anchor="middle" fill="currentColor">Intermediate (valley)</text>  
<text x="82" y="192" text-anchor="middle" fill="currentColor">Reactants</text>  
<text x="470" y="226" text-anchor="middle" fill="currentColor">Products</text>  
<line x1="512" y1="172" x2="512" y2="203" stroke="currentColor" stroke-width="1.5" />  
<text x="506" y="192" text-anchor="end" fill="currentColor">overall ΔH &lt; 0</text>  
</svg>

**Abstract: three rules that hold for every mechanism.**

1. **Sum rule.** Add all the steps and cancel species that appear on both sides. The result must equal the overall equation exactly.
2. **Intermediate rule.** An **intermediate** is a species made in one step and used up in a later step. It appears inside the steps, but it cancels in the sum and is absent from the overall equation.
3. **Step rate-law rule.** For an elementary step, rate $= k \times$ (concentration of each reacting particle raised to the number of times it appears in that step).

Rule 3 follows from the collision picture, which you already know from ch04:

- **Unimolecular, $\text{A}\rightarrow$:** each A particle has its own chance per second to rearrange. Double the A particles and you double the events, so rate $=k[\text{A}]$.
- **Bimolecular, $\text{A}+\text{B}\rightarrow$:** doubling $[\text{A}]$ doubles the A particles available to meet B. Doubling $[\text{B}]$ does the same for the other particle. So rate $=k[\text{A}][\text{B}]$.
- **Bimolecular, $2\text{A}\rightarrow$:** doubling $[\text{A}]$ doubles the number of particles looking for a partner and also doubles each one's chance of finding one. That gives ×4, so rate $=k[\text{A}]^2$.

**Boundary condition.** Rule 3 works only for elementary steps. The overall equation is a *sum* of steps, so its coefficients are totals, not orders.

**Kinetic versus thermodynamic: two different questions about the same reaction.**

|  | Thermodynamic question | Kinetic question |
| --- | --- | --- |
| Asks | Is the overall change downhill, $\Delta G<0$? | How quickly, and by which steps? |
| Tools | $\Delta G=\Delta H-T\Delta S$ | Energy profile, $E_a$, mechanism, rate law |
| Depends on the route? | No. $G$ and $H$ are state functions (Hess's law). | Yes. Steps and barriers belong to the route. |
| Fixed by | Reactants and products only | The mechanism |

Energy conservation makes the step enthalpies add up to the overall $\Delta H$. For NO₂ + CO, rounded standard formation values ($\Delta H_f^\circ$: NO₂ +33, CO −111, NO +90, CO₂ −394 kJ/mol) give $\Delta H^\circ \approx -226$ kJ per mole of the equation as written. That number says the overall change is strongly downhill. It says nothing about how many steps there are or how high their barriers are. Likewise, diamond → graphite has $\Delta G^\circ \approx -3$ kJ/mol at 298 K, yet diamonds persist because the barrier is enormous. Spontaneous does not mean quick.

> [!note] Two phrases you will meet later  
> When two different products could form from the same reactants, **kinetic control** means the product reached over the lower barrier dominates. **Thermodynamic control** means the lower-$G$ product dominates. Which regime applies depends on a condition this unit has not introduced, and a later unit supplies it.

### Worked -> Faded Practice + Misconception Repair

**Worked example.** Check the proposed mechanism for $\text{NO}_2 + \text{CO} \rightarrow \text{NO} + \text{CO}_2$, flag its intermediate, and write each step's rate law.

**Step A. Check each step conserves atoms.** Each event must be a real rearrangement of atoms, so each one must balance by itself (ch00.it03).

- Step 1: left $\text{N}_2\text{O}_4$, right $\text{NO}_3+\text{NO}=\text{N}_2\text{O}_4$ ✓
- Step 2: left $\text{NO}_3+\text{CO}$ gives N, C, O₄. Right $\text{NO}_2+\text{CO}_2$ gives N, C, O₄ ✓

**Step B. Add the steps and cancel (sum rule).** The cancelled terms are the species that appear on both sides.

|  | Reactant side | Product side |
| --- | --- | --- |
| Step 1 + Step 2 | $2\,\text{NO}_2 + \text{NO}_3 + \text{CO}$ | $\text{NO}_3 + \text{NO} + \text{NO}_2 + \text{CO}_2$ |
| After cancelling $\text{NO}_3$ and one $\text{NO}_2$ | $\text{NO}_2 + \text{CO}$ | $\text{NO} + \text{CO}_2$ |

This matches the overall equation ✓.

**Step C. Flag intermediates.** NO₃ is made in step 1, used in step 2, and absent from the overall equation, so it is the intermediate. NO₂ is *not* an intermediate. It is an overall reactant (two are used in step 1 and one is made in step 2, so net use is one).

**Step D. Molecularity and rate laws (step rate-law rule).**

- Step 1 has two identical particles, so it is bimolecular: $\text{rate}_1=k_1[\text{NO}_2]^2$.
- Step 2 has two different particles, so it is bimolecular: $\text{rate}_2=k_2[\text{NO}_3][\text{CO}]$.

**Step E. Sanity-check the units of $k$.** For a bimolecular step, M/s = $k\cdot$M², so $k$ has units M⁻¹ s⁻¹. This matches ch04's rule that the units of $k$ follow the overall order.

Step 2's law contains $[\text{NO}_3]$, an intermediate. How to relate that to the reactants is a later problem. Leave it as written.

> [!question] Faded Practice  
> Overall: $2\,\text{NO}_2\text{Cl} \rightarrow 2\,\text{NO}_2 + \text{Cl}_2$. Proposed mechanism:  
> Step 1: $\text{NO}_2\text{Cl} \rightarrow \text{NO}_2 + \text{Cl}$ (given: unimolecular, $\text{rate}_1=k_1[\text{NO}_2\text{Cl}]$, $k_1$ in s⁻¹)  
> Step 2: $\text{NO}_2\text{Cl} + \text{Cl} \rightarrow \text{NO}_2 + \text{Cl}_2$
>
> **(a)** Does step 2 conserve atoms? **(b)** Add the steps and cancel. Does the result equal the overall equation? **(c)** Name the intermediate and say why NO₂ is not one. **(d)** Give step 2's molecularity, rate law, and units of $k_2$.

> [!check]- Answer & Why  
> **(a)** Left: N, O₂, Cl₂ in total ($\text{NO}_2\text{Cl}$ plus $\text{Cl}$). Right: $\text{NO}_2$ plus $\text{Cl}_2$ gives N, O₂, Cl₂ ✓. Each step must balance on its own because each is a real atom rearrangement.  
> **(b)** Reactants: $\text{NO}_2\text{Cl}+\text{NO}_2\text{Cl}+\text{Cl}$. Products: $\text{NO}_2+\text{Cl}+\text{NO}_2+\text{Cl}_2$. Cancel one Cl from each side to leave $2\,\text{NO}_2\text{Cl}\rightarrow 2\,\text{NO}_2+\text{Cl}_2$ ✓. The 2 in the overall equation counts NO₂Cl used in *two different steps*, one per step. It is not two NO₂Cl particles colliding.  
> **(c)** Cl (a chlorine atom) is made in step 1, used in step 2, and absent from the overall equation, so it is the intermediate. NO₂ appears in the overall equation's products, so it is a final product, not a mid-chain species.  
> **(d)** Step 2 is bimolecular (one NO₂Cl plus one Cl): $\text{rate}_2=k_2[\text{NO}_2\text{Cl}][\text{Cl}]$. The units of $k_2$ are M⁻¹ s⁻¹, as for any bimolecular step.

**Misconception repair 1: "The balanced overall equation shows what actually collides."**

- *Why it is tempting:* the equation is the only picture you have been shown, so it looks like a movie of the reaction.
- *Why it fails:* the NO₂ + CO equation has coefficient 1 on each reactant. A literal single collision would give first order in each, yet the experiments show order 2 in NO₂ and order 0 in CO. The NO₂Cl case shows the same gap: the "2" in the overall equation counts one NO₂Cl in each of two *different* steps.
- *Boundary:* if a reaction truly happens in a single step, the overall equation *is* that step and the coefficients do give the orders. You cannot know that from the equation alone. It takes experiment.

**Misconception repair 2: "An intermediate and a transition state are the same thing."**

|  | Intermediate | Transition state |
| --- | --- | --- |
| Location on profile | Valley between two peaks | Peak (top of one barrier) |
| What it is | A real species with finished bonds that lives for a measurable time | A momentary arrangement with old bonds partly broken and new bonds partly formed |
| Can it be collected? | In principle detectable, and sometimes isolable | No, it is not a substance |
| Counting | $n$ steps give $n-1$ intermediates | $n$ steps give $n$ transition states |

Back on the road trip, the stopover town is where you can stand, and the pass is only the point you cross.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Explain  
> In two or three sentences, explain why a step's rate-law exponents can be read straight from its equation but the exponents of an overall rate law cannot be read from the overall equation. Then state one structural difference between an intermediate and a transition state.

> [!check]- Answer & Why  
> An elementary step *is* the collision event, so how many particles of each kind take part sets how the event's rate responds to concentration. The overall equation is the sum of several steps, so its coefficients are totals across steps and can include particles used in different events. Orders for the overall reaction come from experiment (ch04.it03), not from coefficients.  
> Structural difference: an intermediate is a real species in an energy *valley* with finished bonds. A transition state is a fleeting arrangement at an energy *peak*. With $n$ steps there are $n$ transition states and $n-1$ intermediates.

> [!question] Exit 2: Catch the flaw  
> A classmate proposes this mechanism for $\text{NO}_2 + \text{CO} \rightarrow \text{NO} + \text{CO}_2$: Step 1: $2\,\text{NO}_2 \rightarrow \text{NO}_3 + \text{NO}$. Step 2: $\text{NO}_3 + \text{NO} \rightarrow 2\,\text{NO}_2$. Each step balances. Does the mechanism work? Show your reasoning.

> [!check]- Answer & Why  
> It fails the sum rule. Adding gives $2\,\text{NO}_2+\text{NO}_3+\text{NO}\rightarrow\text{NO}_3+\text{NO}+2\,\text{NO}_2$, and everything cancels, so the net change is nothing. CO is never used and CO₂ is never made. Balancing each step is necessary but not sufficient. The sum must reproduce the overall equation.

> [!question] Exit 3: Transfer  
> **[Speculation]**: a hypothetical mechanism built for practice, not claimed to be the accepted one. Overall: $2\,\text{NO}+\text{O}_2\rightarrow 2\,\text{NO}_2$. Proposed: Step 1: $\text{NO}+\text{O}_2\rightarrow\text{NO}_3$. Step 2: $\text{NO}_3+\text{NO}\rightarrow 2\,\text{NO}_2$.  
> **(a)** Does it sum to the overall equation? **(b)** Name the intermediate. **(c)** Give each step's molecularity and rate law. **(d)** The overall coefficients are 2 (NO) and 1 (O₂). Can you conclude $\text{rate}=k[\text{NO}]^2[\text{O}_2]$ for the overall reaction?

> [!check]- Answer & Why  
> **(a)** $\text{NO}+\text{O}_2+\text{NO}_3+\text{NO}\rightarrow\text{NO}_3+2\,\text{NO}_2$. Cancel $\text{NO}_3$ to get $2\,\text{NO}+\text{O}_2\rightarrow 2\,\text{NO}_2$ ✓.  
> **(b)** NO₃ is made in step 1 and used in step 2, so it is the intermediate.  
> **(c)** Both steps are bimolecular: $\text{rate}_1=k_1[\text{NO}][\text{O}_2]$ and $\text{rate}_2=k_2[\text{NO}_3][\text{NO}]$.  
> **(d)** No. The coefficients are totals across two steps, and the step rule applies only to elementary steps. Even if an experiment happened to give orders equal to the coefficients, that would be a measurement, not something the equation guaranteed.

### Retention Anchors

**Core primitives**

- Elementary step: one event crossing one barrier. Molecularity: the number of reactant particles in that event (1, 2, or rarely 3).
- Mechanism: a proposed list of elementary steps that sum to the overall equation.
- Intermediate: made in one step and used in a later one, absent from the overall equation. Transition state: the peak of a single barrier.

**Causal edges**

- Collision frequency depends on concentration, so an elementary step's rate law follows its molecularity.
- Each step balances and each step has its own barrier, so $n$ steps give $n$ peaks and $n-1$ valleys.
- $H$ is a state function and energy is conserved, so step enthalpies add to the overall $\Delta H$, while the mechanism changes only the kinetics.

**Boundary conditions**

- Coefficients give orders only for elementary steps, never for an overall equation (unless the reaction really is one step, which only experiment can show).
- A mechanism that sums correctly is *consistent* with the overall equation. It is not *proven* by it.
- $\Delta G<0$ says the overall change is downhill. It says nothing about how quickly the steps proceed.

**Bridge to ch05.it04:** you can now write each step's rate law. The next unit asks how the separate step rates combine into the rate you measure for the whole reaction (The Rate-Determining Step).
