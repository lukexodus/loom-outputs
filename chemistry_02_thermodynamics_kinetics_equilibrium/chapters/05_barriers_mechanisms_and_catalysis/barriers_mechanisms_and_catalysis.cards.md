---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Activation Energy] Why does the energy of a reacting system typically rise to a peak during an elementary step, even when the products end up lower than the reactants?
A: Bond breaking runs ahead of bond forming, so energy must be invested before it is paid back.
Extra: The release from new bonds arrives largely after the peak, so it does not remove the initial climb.

---

Q: [Ch5 / Energy Profiles] A one-step reaction has $E_{a,\text{fwd}} = 80$ kJ/mol and $\Delta H = -30$ kJ/mol. What is $E_{a,\text{rev}}$?
A: 110 kJ/mol.
Extra: $E_{a,\text{rev}} = E_{a,\text{fwd}} - \Delta H$, because the reverse climb starts from the lower product level.

---

Q: [Ch5 / Energy Profiles] Reaction X is far more exothermic than reaction Y. Why does this not show that X is faster?
A: Rate depends on the climb to the transition state, whereas $\Delta H$ only compares the start and end levels.
Extra: The peak height can change while both plateaus stay where they are.

---

Q: [Ch5 / Transition State vs Intermediate] On an energy profile, what feature distinguishes an intermediate from a transition state?
A: An intermediate sits in a valley between peaks, while a transition state sits at a peak.
Extra: A valley has a barrier on each side, so an intermediate has a finite lifetime; a transition state lasts about one vibration.

---

Q: [Ch5 / Arrhenius] What does $e^{-E_a/RT}$ represent physically?
A: The fraction of collisions with enough energy to clear the barrier.
Extra: It lies between 0 and 1 and scales down the ceiling value $A$.

---

Q: [Ch5 / Arrhenius] Why does warming a reaction increase $k$ when $E_a$ is unchanged?
A: A larger share of collisions has energy of at least $E_a$.
Extra: Raising $T$ shrinks $E_a/RT$, which enlarges the exponential factor.

---

Q: [Ch5 / Arrhenius Plot] A plot of $\ln k$ against $1/T$ has a slope of $-6.0\times10^{3}$ K. What is $E_a$?
A: About 50 kJ/mol.
Extra: $E_a = -\text{slope}\times R$, with $R = 8.314$ J mol⁻¹ K⁻¹.

---

Q: [Ch5 / Two-Temperature Form] For $E_a = 50$ kJ/mol, by about what factor does $k$ rise from 300 K to 310 K?
A: About 1.9 times.
Extra: $\ln(k_2/k_1) = (E_a/R)(1/T_1 - 1/T_2)$; the "doubles every 10 K" rule holds only for certain values of $E_a$ and $T$.

---

Q: [Ch5 / Temperature Sensitivity] Two reactions are warmed over the same range. One has a larger $E_a$. Which has the larger fractional increase in $k$?
A: The one with the larger $E_a$.
Extra: Its Arrhenius line is steeper; this is about relative change, not which reaction is faster.

---

Q: [Ch5 / Kinetic Control] Two irreversible routes have equal $A$ but different $E_a$. What does heating do to the lower-barrier route's advantage?
A: It narrows the advantage but does not reverse it.
Extra: $k_{\text{low}}/k_{\text{high}} = e^{\Delta E_a/RT}$ approaches 1 as $T$ rises but stays above 1.

---

Q: [Ch5 / Kinetic vs Thermodynamic Control] P forms over a lower barrier, but Q is lower in free energy. If both reactions are reversible and given ample time, which product dominates?
A: Q.
Extra: Reversibility lets P return and repopulate the deeper product; without reversal, the faster route decides.

---

Q: [Ch5 / Rate vs Favorability] Diamond turning into graphite has $\Delta G<0$ at room conditions. Why do diamonds persist?
A: The activation barrier is very high, so the rate is negligible.
Extra: $\Delta G$ gives direction and $E_a$ governs speed.

---

Q: [Ch5 / Elementary Steps] $\mathrm{NO + O_3 \to NO_2 + O_2}$ is stated to be elementary. What is its rate law?
A: $\text{rate} = k[\mathrm{NO}][\mathrm{O_3}]$
Extra: Coefficients give orders here only because the equation describes a single collision event.

---

Q: [Ch5 / Molecularity] Why are termolecular elementary steps rare?
A: Three particles must meet at the same moment with suitable energy and orientation.
Extra: Such encounters are far less frequent than two-particle collisions.

---

Q: [Ch5 / Multistep Profiles] A mechanism has three elementary steps. How many intermediate valleys lie between the reactant and product levels on its profile?
A: Two.
Extra: Each step has its own peak, and $n$ peaks in sequence enclose $n-1$ valleys.

---

Q: [Ch5 / Mechanism Evidence] A proposed mechanism sums to the overall equation and predicts the measured rate law. What can you conclude?
A: It is consistent with the data, but not proven.
Extra: A different mechanism can predict the same rate law; a contradiction can reject, but agreement cannot confirm uniquely.

---

Q: [Ch5 / Catalyst vs Intermediate] In $\mathrm{Cl + O_3 \to ClO + O_2}$ followed by $\mathrm{ClO + O \to Cl + O_2}$, what role does $\mathrm{Cl}$ play?
A: Catalyst.
Extra: It is consumed first and regenerated later.

---

Q: [Ch5 / Catalyst vs Intermediate] In $\mathrm{Cl + O_3 \to ClO + O_2}$ followed by $\mathrm{ClO + O \to Cl + O_2}$, what role does $\mathrm{ClO}$ play?
A: Intermediate.
Extra: It is made first and consumed later, the reverse order of a catalyst.

---

Q: [Ch5 / Rate-Determining Step] Why can a sequential reaction go no faster than its slow step?
A: Material must pass through that step to become product, so it limits the flow.
Extra: Speeding up a fast step after the bottleneck leaves the overall rate essentially unchanged.

---

Q: [Ch5 / Rate-Determining Step] For $\mathrm{2NO_2 \to NO_3 + NO}$ (slow), then $\mathrm{NO_3 + CO \to NO_2 + CO_2}$ (fast), what is the order in $\mathrm{CO}$?
A: Zero.
Extra: $\mathrm{CO}$ reacts only after the slow step, so changing its concentration does not change the bottleneck rate.

---

Q: [Ch5 / Pre-Equilibrium] The slow step's rate law contains an intermediate made in a fast reversible step. What relation lets you eliminate it?
A: Set the fast step's forward rate equal to its reverse rate, then solve for the intermediate.
Extra: The result is written in species you can control experimentally.

---

Q: [Ch5 / Pre-Equilibrium] For $\mathrm{2NO \rightleftharpoons N_2O_2}$ (fast), then $\mathrm{N_2O_2 + O_2 \to 2NO_2}$ (slow), what is the rate law?
A: $\text{rate} = (k_2k_1/k_{-1})[\mathrm{NO}]^2[\mathrm{O_2}]$
Extra: The balance gives $[\mathrm{N_2O_2}] = (k_1/k_{-1})[\mathrm{NO}]^2$; a third-order law need not mean a three-body collision.

---

Q: [Ch5 / Inverse Order] For $\mathrm{O_3 \rightleftharpoons O_2 + O}$ (fast), then $\mathrm{O + O_3 \to 2O_2}$ (slow), why does added $\mathrm{O_2}$ slow the reaction?
A: It speeds the reverse of step 1, which lowers the concentration of the $\mathrm{O}$ intermediate.
Extra: Solving the balance puts $[\mathrm{O_2}]$ in the denominator: $\text{rate} \propto [\mathrm{O_3}]^2/[\mathrm{O_2}]$.

---

Q: [Ch5 / Pre-Equilibrium Validity] For $\mathrm{A \rightleftharpoons I}$ (constants $k_1$, $k_{-1}$), then $\mathrm{I + B \to P}$ (constant $k_2$), what condition justifies the pre-equilibrium shortcut?
A: $k_{-1} \gg k_2[\mathrm{B}]$
Extra: The intermediate must return to $\mathrm{A}$ far more often than it drains to product.

---

Q: [Ch5 / Dynamic Balance] In a fast pre-equilibrium, what does "forward rate equals reverse rate" say about molecular activity?
A: Both reactions continue at equal, generally non-zero rates.
Extra: Balance means no net change from that step, not that collisions stop.

---

Q: [Ch5 / Catalysis] How does a catalyst increase a reaction's rate?
A: It provides a different mechanism with a lower effective activation energy.
Extra: The catalyst takes part in the steps and is regenerated.

---

Q: [Ch5 / Catalysis Profiles] With $\Delta H = -40$ kJ/mol, a catalyst lowers $E_{a,\text{fwd}}$ from 100 to 60 kJ/mol in a one-barrier model. What is the catalyzed $E_{a,\text{rev}}$?
A: 100 kJ/mol.
Extra: The endpoints are unchanged, so $E_{a,\text{rev}} = E_{a,\text{fwd}} - \Delta H$; the reverse barrier drops by the same 40 kJ/mol.

---

Q: [Ch5 / Catalysis vs Equilibrium] A catalyst is added to a mixture already at equilibrium. What happens to the composition?
A: It stays the same.
Extra: Forward and reverse reactions are both accelerated, and $\Delta G^\circ$, hence $K$, is unchanged.

---

Q: [Ch5 / Saturation] Why does doubling substrate concentration barely change an enzyme's rate when $[S]$ is already very high?
A: The active sites are nearly all occupied.
Extra: The rate is then limited by how fast the occupied sites turn over, close to $V_{max}$.

---

Q: [Ch5 / Poisoning] A catalyst poison permanently blocks some surface sites. Why can't adding more reactant restore the original $V_{max}$?
A: Fewer working sites remain, which lowers the ceiling itself.
Extra: More reactant helps fill available sites but cannot reopen permanently blocked ones.
