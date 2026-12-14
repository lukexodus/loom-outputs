---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Measuring Reaction Rate] Why do you divide each species' rate of change by its balanced-equation coefficient to get "the" reaction rate?
A: Coefficients set how fast each species changes relative to the others, so dividing removes that factor and leaves one shared number.
Extra: Mole ratios fix relative speeds, so $\Delta[\text{X}]/(\nu_X \Delta t)$ is identical for every species in the reaction.

---

Q: [Ch4 / Measuring Reaction Rate] Why does the reaction rate carry a minus sign when computed from a reactant?
A: A reactant's concentration falls, so $\Delta[\text{R}]/\Delta t$ is negative, and the minus sign keeps the reaction rate positive.
Extra: Rate describes how fast the reaction proceeds, not the direction a given species moves.

---

Q: [Ch4 / Measuring Reaction Rate] For $2\text{N}_2\text{O}_5 \to 4\text{NO}_2 + \text{O}_2$, NO$_2$ forms at 0.020 M/s. What is the reaction rate?
A: 0.0050 M/s ($0.020 \div 4$).
Extra: You divide by the product's coefficient. O$_2$ would appear at 0.0050 M/s and N$_2$O$_5$ would vanish at 0.010 M/s.

---

Q: [Ch4 / Measuring Reaction Rate] Contrast average, instantaneous, and initial rate on a concentration-versus-time graph.
A: Average is the secant slope over an interval, instantaneous is the tangent slope at one moment, and initial is the tangent slope at $t = 0$.
Extra: Because the curve bends, each gives a different number, so a quoted rate must name its interval or moment.

---

Q: [Ch4 / Measuring Reaction Rate] Why is there no single "speed" of a reaction over its whole course?
A: The concentration–time curve flattens as reactant is consumed, so the slope (the rate) keeps changing.
Extra: This is why initial-rate data is used to compare experiments fairly: every run is measured at the same point on its curve.

---

Q: [Ch4 / Measuring Reaction Rate] What two conditions must hold for $\Delta[\text{X}]/\Delta t$ to give a valid reaction rate?
A: The volume must be constant (or concentrations corrected for volume change), and no significant amount of a species absent from the balanced equation may build up.
Extra: A hidden intermediate that accumulates breaks the fixed mole-ratio link between species.

---

Q: [Ch4 / Measuring Reaction Rate] A reaction has a strongly negative $\Delta G$. What can you conclude about its speed?
A: Nothing. $\Delta G$ sets the direction (favored or not), while rate sets the speed.
Extra: Neither quantity is derived from the other, and favored does not mean fast.

---

Q: [Ch4 / The Collision Model] What three factors multiply to give the number of successful collisions per second?
A: Collisions per second × the fraction with enough energy (energy gate) × the fraction with suitable orientation (orientation gate).
Extra: A collision that fails either gate does not react, so most collisions are unsuccessful.

---

Q: [Ch4 / The Collision Model] Why does raising the temperature speed up a reaction in the collision model?
A: Average kinetic energy rises, so a larger share of collisions clears the energy gate (and collisions also happen somewhat more often).
Extra: The energy gate is the dominant effect: the share of collisions with enough energy grows sharply even for a modest rise in temperature.

---

Q: [Ch4 / The Collision Model] Why does a higher concentration of reactant increase the rate?
A: More particles per volume means more encounters per second, so more collisions attempt to clear both gates.
Extra: This explains why the rate falls as reactant is consumed over time.

---

Q: [Ch4 / The Collision Model] Refute: "Every collision between reactant particles produces products."
A: False. Most collisions fail the energy gate, the orientation gate, or both.
Extra: Only collisions with enough energy and suitable facing break the needed bonds.

---

Q: [Ch4 / The Collision Model] Refute: "Molecules react because they want to reach a lower-energy state."
A: Particles have no goals. Collisions either clear the gates or they don't, and $\Delta G < 0$ judges the outcome, not the path.
Extra: Thermodynamics asks which end state has lower $G$; kinetics asks which path is traveled faster.

---

Q: [Ch4 / The Collision Model] When does increasing surface area speed a reaction, and when does it not matter?
A: It speeds reactions involving a separate solid, because more particles are exposed to collisions. It doesn't matter for gases or dissolved species.
Extra: Surface area changes how many solid particles can be met, not the energy or orientation gates.

---

Q: [Ch4 / The Collision Model] Can the balanced equation's coefficients tell you how the rate depends on concentration?
A: No. The collision model describes single encounters, while concentration dependence must be measured experimentally.
Extra: This sets up the need for initial-rate experiments to find the rate law.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] Given a table of starting concentrations and initial rates, how do you find the order in A?
A: Pick two rows where only [A] differs, then match the rate ratio to the concentration ratio raised to the order: $\text{rate ratio} = (\text{[A] ratio})^m$.
Extra: Changing only one concentration isolates that species' effect on the rate.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] Doubling [A] (only) raises the initial rate by a factor of 2.83. What is the order in A?
A: $m = \ln 2.83/\ln 2 \approx 1.5$.
Extra: When the rate factor isn't a neat power of the concentration factor, solve with $m = \ln r/\ln f$.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] Why is it wrong to copy the balanced equation's coefficients into the rate-law exponents?
A: Orders come from experiment, not from stoichiometry.
Extra: The equation shows overall mole ratios, but the rate law reflects how the reaction actually proceeds.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] You compare two runs at the same temperature that differ only in starting concentrations. Should you expect a different $k$?
A: No. The same reaction, temperature, and route gives the same $k$.
Extra: $k$ depends on temperature and pathway, not concentration.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] Two rows differ in both [A] and [B]. How can you still use them?
A: Account for both changes: the rate ratio equals the [A] factor to the $m$ times the [B] factor to the $n$, and you can solve if one order is already known.
Extra: Comparing such rows as if only one species changed will misattribute the rate change.

---

Q: [Ch4 / Rate Laws from Initial-Rate Experiments] A rate law has overall order $p$. What are the units of $k$?
A: $\text{M}^{1-p}\text{s}^{-1}$.
Extra: Units must make the rate come out in M/s, so a second-order law gives $\text{M}^{-1}\text{s}^{-1}$.

---

Q: [Ch4 / Concentration over Time and Half-Life] The units of $k$ are 1/time. What is the overall order?
A: First order.
Extra: Zeroth order gives M/time, first gives 1/time, and second gives 1/(M·time).

---

Q: [Ch4 / Concentration over Time and Half-Life] You have a table of $t$ and $[\text{A}]$. How do you identify the order graphically?
A: Plot $[\text{A}]$, $\ln[\text{A}]$, and $1/[\text{A}]$ against $t$. The one that is a straight line gives the order (zeroth, first, second respectively).
Extra: Each integrated law is linear in a different transformation of $[\text{A}]$.

---

Q: [Ch4 / Concentration over Time and Half-Life] What is the slope of each linear plot: $[\text{A}]$ vs $t$, $\ln[\text{A}]$ vs $t$, $1/[\text{A}]$ vs $t$?
A: Slope is $-k$ for zeroth and first order, and $+k$ for second order.
Extra: Second-order $1/[\text{A}]$ grows as A is used up, so its slope is positive.

---

Q: [Ch4 / Concentration over Time and Half-Life] What stays constant over equal time intervals for zeroth, first, and second order?
A: Zeroth: the same amount of A is lost. First: the same fraction of A is lost. Second: $1/[\text{A}]$ gains the same amount.
Extra: These invariants are what make each order's graph linear in its own transformation.

---

Q: [Ch4 / Concentration over Time and Half-Life] Why is first order the only one with a constant half-life?
A: A constant fraction is lost per unit time, so the time to halve is independent of the starting amount ($t_{1/2} = \ln 2/k$).
Extra: Zeroth and second order depend on the current concentration, so their half-lives change as A is consumed.

---

Q: [Ch4 / Concentration over Time and Half-Life] How do successive half-lives behave for zeroth, first, and second order?
A: Zeroth: each is half the previous. First: all equal. Second: each is double the previous.
Extra: Lower concentration means slower rate for second order, so each halving takes longer.

---

Q: [Ch4 / Concentration over Time and Half-Life] A first-order reaction has $k = 0.0693\ \text{min}^{-1}$. What is $t_{1/2}$, and what fraction of A remains after two half-lives?
A: $t_{1/2} = \ln 2/0.0693 \approx 10$ min, and 25% remains after two half-lives.
Extra: Two half-lives is not "all gone": each one halves what remains, giving $\tfrac12 \times \tfrac12 = \tfrac14$.

---

Q: [Ch4 / Concentration over Time and Half-Life] When the time gaps in a data table are unequal, how do you test whether $[\text{A}]$ vs $t$ is linear?
A: Compare slopes, $\Delta y/\Delta t$, between successive points rather than raw differences in $y$.
Extra: Equal $y$ differences only signal linearity when the $t$ gaps are equal.

---

Q: [Ch4 / Concentration over Time and Half-Life] A reaction mixture has reactant added or removed partway through. How do you use the integrated rate law?
A: Time-step it: apply the integrated law to each stretch separately, restarting from the adjusted concentration.
Extra: The integrated law assumes concentration changes only by reaction, so an outside addition or removal breaks it.
