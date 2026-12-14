## Chapter 5 Synthesis: Barriers, Mechanisms, and Catalysis

This chapter has one storyline: **a reaction must climb a barrier, and everything else is about how high the barrier is and how it is built.** Temperature changes how many particles can climb. Mechanisms break one big climb into smaller hills. Catalysts offer a different, lower path. None of these change where the reaction starts or ends.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EP["Energy profile: peak height sets Ea, plateau levels set ΔH"]
    EA["Higher Ea fwd: fewer collisions clear the barrier, smaller k"]
    ARR["Arrhenius: k = A e^(-Ea/RT)"]
    T["Higher T: larger fraction of collisions at or above Ea, larger k"]
    DG["ΔG: tells direction, does NOT tell speed"]
    ES["Elementary steps: one barrier each, n steps give n peaks"]
    MECH["Mechanism: steps must sum to the overall equation"]
    INT["Intermediate: made in one step, used in a later one"]
    RDS["Rate-determining step: the slowest step caps the overall rate"]
    RL["Rate law from the slow step's molecularity"]
    PRE["Intermediate in the slow step: use fast pre-equilibrium, forward = reverse"]
    FINAL["Final rate law contains only species you can load into the flask"]
    CAT["Catalyst: new route with lower effective Ea, regenerated at the end"]
    SAME["Same start and end: same ΔH and ΔG"]
    KC["Kinetic control: the faster route decides the product"]

    EP --> EA
    EA --> ARR
    T --> ARR
    ARR --> KC
    EP -.->|"separate question"| DG
    DG -.->|"does not predict"| EA
    EP --> ES
    ES --> MECH
    MECH --> INT
    ES --> RDS
    RDS --> RL
    RL -->|"intermediate appears"| PRE
    PRE --> FINAL
    RL -->|"only reactants appear"| FINAL
    CAT -->|"lowers"| EA
    CAT --> SAME
    CAT -->|"adds new steps and intermediates"| MECH
    CAT --> KC
```

**How to read it:** solid arrows are cause and effect. Dotted arrows mark things that are *not* linked, so don't treat them as connected.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when the question asks… | Use B when the question asks… | Typical failure mode |
| --- | --- | --- | --- |
| **$E_a$** vs **$\Delta H$** | **$E_a$:** how hard is the start, and how fast will it go? (peak − starting level) | **$\Delta H$:** how much energy is released or absorbed overall? (products − reactants) | "More exothermic means faster." Heat is released *after* the peak, but speed depends on the climb *before* it. |
| **$\Delta G$** vs **$E_a$** | **$\Delta G$:** will the change go in this direction at all? | **$E_a$:** how quickly does it go? | Reading a very negative $\Delta G$ as "fast." Neither one predicts the other. |
| **Transition state** vs **intermediate** | **Transition state:** the peak of one barrier, lasting about one vibration, never isolable | **Intermediate:** a valley between two peaks, made in one step and used in a later one | Calling a peak "a substance you could bottle." |
| **Intermediate** vs **catalyst** | **Intermediate:** made first, used up later | **Catalyst:** used first, regenerated later | Mixing them up. Check which comes first, the making or the using. |
| **Elementary step** vs **overall equation** | **Elementary step:** coefficients (molecularity) give the rate-law exponents | **Overall equation:** gives only the bookkeeping, never the exponents | Reading orders from the overall coefficients. |
| **Consistent** vs **proven** | **Consistent:** the mechanism sums correctly and the rate law matches data | **Proven:** can never come from matching alone | Saying "it matches, so it's proven." A mismatch rejects a mechanism, but a match only fails to reject it. |
| **Slow-step rate law** vs **fast pre-equilibrium** | **Slow-step rate law:** the slow step's reactants are all things you can load | **Fast pre-equilibrium:** the slow step uses an intermediate made by a fast reversible step | Leaving the intermediate in the final answer, or applying the shortcut when the reverse step is *not* much faster than the slow step's drain. |
| **Kinetic control** vs **thermodynamic control** | **Kinetic control:** products cannot undo, so the lowest barrier wins | **Thermodynamic control:** products can undo and settle, so the lowest energy wins | Assuming the most downhill product always forms. |

### Interleaved Practice Set

> [!question] **Problem 1: Reading a profile, then adding a catalyst**  
> A one-step reaction $\text{A} \to \text{B}$ has these energy levels: reactants at 50 kJ/mol, peak at 130 kJ/mol, products at 20 kJ/mol.  
> (a) Find $E_{a,\text{fwd}}$, $E_{a,\text{rev}}$ and $\Delta H$.  
> (b) A catalyst lowers the peak to 100 kJ/mol. What are the new values of the same three quantities?  
> (c) The catalyzed route is warmed by 10 K. Is that route more or less sensitive to warming than the original route? Explain briefly.

> [!check]- Answer & Why  
> **(a)** $E_{a,\text{fwd}} = 130 - 50 = 80$ kJ/mol. $E_{a,\text{rev}} = 130 - 20 = 110$ kJ/mol. $\Delta H = 20 - 50 = -30$ kJ/mol (exothermic). Check: $80 - 110 = -30$ ✓.
>
> **(b)** $E_{a,\text{fwd}} = 100 - 50 = 50$ kJ/mol. $E_{a,\text{rev}} = 100 - 20 = 80$ kJ/mol. $\Delta H$ is still $-30$ kJ/mol.
>
> **(c)** *Less* sensitive. A smaller $E_a$ gives a shallower Arrhenius line (slope $-E_a/R$), so the same warming changes $k$ by a smaller factor. The catalyzed route is still faster in absolute terms.
>
> **Why:** the catalyst lowers the peak, so both barriers shrink by the same amount. The plateaus did not move, so $\Delta H$ is unchanged. This is the same endpoints, same $\Delta H$ rule.

> [!question] **Problem 2: Check a mechanism and find the rate law**  
> A proposed mechanism for $2\,\text{NO}_2 + \text{F}_2 \to 2\,\text{NO}_2\text{F}$:  
> Step 1 (slow): $\text{NO}_2 + \text{F}_2 \to \text{NO}_2\text{F} + \text{F}$  
> Step 2 (fast): $\text{F} + \text{NO}_2 \to \text{NO}_2\text{F}$  
> (a) Do the steps sum to the overall equation? Which species is an intermediate?  
> (b) Write the rate law this mechanism predicts.  
> (c) A student sees the overall equation has "2 NO₂" and claims rate $= k[\text{NO}_2]^2[\text{F}_2]$. Explain the error.  
> (d) Experiments show the rate doubles when either $[\text{NO}_2]$ or $[\text{F}_2]$ is doubled. Does this prove the mechanism?  
> (e) The overall $\Delta G$ is very negative. Does that tell you Step 1 is fast?

> [!check]- Answer & Why  
> **(a)** Adding the steps gives $2\,\text{NO}_2 + \text{F}_2 + \text{F} \to 2\,\text{NO}_2\text{F} + \text{F}$. F appears on both sides and cancels, leaving the overall equation ✓. F is the intermediate (made in Step 1, used in Step 2).
>
> **(b)** The slow step sets the rate, and its rate law follows its molecularity (one NO₂ and one F₂ colliding): rate $= k_1[\text{NO}_2][\text{F}_2]$. No intermediate appears, so it can be compared with data directly.
>
> **(c)** Overall-equation coefficients do not give orders. Exponents come from the elementary step (or from experiment), not from the overall equation.
>
> **(d)** No. The data are *consistent* with the mechanism, but another mechanism could give the same rate law. Matching only fails to reject. A contradiction would have rejected it.
>
> **(e)** No. $\Delta G$ speaks to direction, not speed. Step 1's barrier controls how fast things go.

> [!question] **Problem 3: Fast pre-equilibrium with a catalyst twist**  
> A mechanism for $2\,\text{NO} + \text{O}_2 \to 2\,\text{NO}_2$:  
> Step 1 (fast, reversible): $2\,\text{NO} \rightleftharpoons \text{N}_2\text{O}_2$ (forward constant $k_1$, reverse constant $k_{-1}$)  
> Step 2 (slow): $\text{N}_2\text{O}_2 + \text{O}_2 \to 2\,\text{NO}_2$ (constant $k_2$)  
> (a) Write the slow step's rate law. Why can't you use it as your final answer?  
> (b) Get a final rate law containing only $[\text{NO}]$ and $[\text{O}_2]$.  
> (c) Check that the units of the combined constant fit the overall order.  
> (d) Someone finds a catalyst that speeds up *only Step 1*, in both directions equally. Will the overall rate change much? Why?

> [!check]- Answer & Why  
> **(a)** Rate $= k_2[\text{N}_2\text{O}_2][\text{O}_2]$. N₂O₂ is an intermediate, so you can't load it into a flask and can't compare the expression with data yet.
>
> **(b)** In the fast step, forward rate = reverse rate (each follows its own molecularity): $k_1[\text{NO}]^2 = k_{-1}[\text{N}_2\text{O}_2]$. So $[\text{N}_2\text{O}_2] = \dfrac{k_1}{k_{-1}}[\text{NO}]^2$. Substituting:
>
> $$
> \text{rate} = \frac{k_2 k_1}{k_{-1}}[\text{NO}]^2[\text{O}_2]
> $$
>
> **(c)** Overall order is $2 + 1 = 3$, so the constant needs units M⁻² s⁻¹. Using $k_1$ and $k_2$ in M⁻¹ s⁻¹ and $k_{-1}$ in s⁻¹: $\dfrac{(\text{M}^{-1}\text{s}^{-1})(\text{M}^{-1}\text{s}^{-1})}{\text{s}^{-1}} = \text{M}^{-2}\text{s}^{-1}$ ✓.
>
> **(d)** Very little. The overall rate is capped by the slow step, and Step 2 is unchanged. Speeding Step 1 in both directions equally leaves the ratio $k_1/k_{-1}$ the same, so $[\text{N}_2\text{O}_2]$ stays about where it was. A catalyst helps only if it speeds up the step that is actually in charge.
>
> **Why:** "balanced rates" in Step 1 does not mean the reaction has stopped. Traffic keeps flowing at equal, non-zero speed. The shortcut also assumes Step 1's reverse is much faster than Step 2's drain.

> [!question] **Problem 4: Two routes, temperature, and a crowded surface**  
> A substance X can irreversibly form product P or product Q. Route to P: $E_a = 60$ kJ/mol, $\Delta G = -20$ kJ/mol. Route to Q: $E_a = 90$ kJ/mol, $\Delta G = -50$ kJ/mol. Assume the two routes have equal $A$.  
> (a) A student says Q forms because it is "more downhill." Which product mainly forms, and why?  
> (b) Using $k_P/k_Q = e^{(E_{a,Q} - E_{a,P})/RT}$, estimate $k_P/k_Q$ at 300 K and at 350 K. Use $R = 8.314$ J/(mol·K).  
> (c) What does the comparison in (b) say about heating?  
> (d) The P route is run on a metal surface catalyst with a limited number of sites. Raising $[\text{X}]$ tenfold barely changes the rate. Give two possible reasons, one about sites and one about poisoning.

> [!check]- Answer & Why  
> **(a)** P mainly forms. The products cannot undo, so the lower-barrier route (kinetic control) wins. $\Delta G$ says Q is lower in energy, but not that it is reached faster.
>
> **(b)** $E_{a,Q} - E_{a,P} = 30{,}000$ J/mol.  
> At 300 K: $30{,}000 / (8.314 \times 300) \approx 12.0$, so $k_P/k_Q \approx e^{12.0} \approx 1.7 \times 10^5$.  
> At 350 K: $30{,}000 / (8.314 \times 350) \approx 10.3$, so $k_P/k_Q \approx e^{10.3} \approx 3 \times 10^4$.
>
> **(c)** Heating narrows P's lead because the higher-barrier route (Q) responds more to warming. It does not erase the lead, since P is still about 30,000 times faster at 350 K.
>
> **(d)** *Saturation:* at high $[\text{X}]$ the sites are nearly full, so the rate is near $V_{max}$ and adding more X cannot help. *Poisoning:* if some sites are blocked, fewer sites work and $V_{max}$ itself is lower.

### Novel Transfer Challenge

> [!question] **Chlorine in the upper atmosphere**  
> A simplified model of how chlorine atoms destroy ozone in the stratosphere:  
> Step 1: $\text{Cl} + \text{O}_3 \to \text{ClO} + \text{O}_2$  
> Step 2: $\text{ClO} + \text{O} \to \text{Cl} + \text{O}_2$
>
> (a) Add the steps to find the overall equation.  
> (b) Which species is the catalyst and which is the intermediate? Explain how you can tell.  
> (c) Suppose, for this exercise only, that Step 1 is the slow step. Write the rate law, and say whether the answer needs any extra algebra.  
> (d) A small amount of Cl destroys a very large amount of ozone. Use the idea of regeneration to explain why.  
> (e) Does Cl change the overall $\Delta G$ for $\text{O}_3 + \text{O} \to 2\,\text{O}_2$? What *does* it change?  
> (f) Step 1 has a small $E_a$. How would you expect its rate to respond to the stratosphere's cold temperatures, compared with a step with a large $E_a$?  
> (g) A researcher says, "Our measured rate law matches Step 1 as the slow step, so the mechanism is proven." Respond in one or two sentences.

> [!check]- Answer & Why  
> **(a)** Adding gives $\text{Cl} + \text{O}_3 + \text{ClO} + \text{O} \to \text{ClO} + \text{O}_2 + \text{Cl} + \text{O}_2$. Cancel Cl and ClO from both sides: $\text{O}_3 + \text{O} \to 2\,\text{O}_2$.
>
> **(b)** Cl is the catalyst: it is *used* in Step 1 and *regenerated* in Step 2. ClO is the intermediate: it is *made* in Step 1 and *used* in Step 2. Both vanish from the overall equation, so the order of use and make is what separates them.
>
> **(c)** Rate $= k_1[\text{Cl}][\text{O}_3]$. The slow step's reactants are Cl and O₃, and neither is an intermediate, so no pre-equilibrium algebra is needed. Cl is a catalyst, which is fine here. It can be loaded or measured.
>
> **(d)** Each Cl atom is returned at the end of Step 2, so it can start the cycle again and again. One catalyst particle works through many ozone molecules.
>
> **(e)** No. The start (O₃ + O) and end (2 O₂) are the same, so $\Delta H$, $\Delta S$ and $\Delta G$ are unchanged. What the catalyst changes is the *route*: it offers a path with lower effective barriers, so the reaction goes faster.
>
> **(f)** A small $E_a$ means a shallow Arrhenius line, so $k$ changes only a little as temperature drops. A step with a large $E_a$ would slow down much more in the cold.
>
> **(g)** Matching data only fails to reject the mechanism. Other mechanisms could give the same rate law, so the mechanism is *consistent*, not *proven*.
>
> **Why:** this problem uses the energy-barrier ideas (what a catalyst changes and what it leaves alone), the Arrhenius ideas (small $E_a$, weak temperature response), and the mechanism ideas (intermediate vs. catalyst, slow step, rate law from molecularity, consistent vs. proven).
