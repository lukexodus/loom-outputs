---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Dynamic Equilibrium] For elementary A ⇌ B in a closed system starting with pure A, why does the net rate shrink toward zero?
A: $[\text{A}]$ falls, lowering $r_f$, while $[\text{B}]$ rises, raising $r_r$, until the two rates are equal.
Extra: Both reactions continue at equilibrium; only the net change is zero.

---

Q: [Ch6 / Steady vs Equilibrium] A flow reactor shows constant concentrations of A and B. Why is this not enough to show that A ⇌ B is at equilibrium?
A: Flow can hold concentrations steady while $r_f \neq r_r$. Equilibrium requires $r_f = r_r$.
Extra: In a steady flow system, inflow and outflow can balance a nonzero net reaction.

---

Q: [Ch6 / Ratio vs Sum of Rate Constants] For elementary A ⇌ B, both $k_f$ and $k_r$ become 10 times larger at the same temperature (a catalyst). What changes?
A: Equilibrium is approached 10 times faster, but the equilibrium composition is unchanged.
Extra: $k_f/k_r$ sets the destination; $k_f + k_r$ sets the speed of approach.

---

Q: [Ch6 / Equilibrium from Rate Constants] Elementary A ⇌ B has $k_f = 3\ \text{s}^{-1}$ and $k_r = 1\ \text{s}^{-1}$. A closed system holds 1.0 M total. What is $[\text{B}]$ at equilibrium?
A: $K = 3$, so $[\text{B}] = 0.75$ M.
Extra: Starting from pure A or pure B gives the same result because the total is fixed.

---

Q: [Ch6 / Pure Solids in K] Why does adding more solid $\text{CaCO}_3$ to equilibrated $\text{CaCO}_3(s) \rightleftharpoons \text{CaO}(s) + \text{CO}_2(g)$ leave $P_{\text{CO}_2}$ unchanged?
A: The activity of a pure solid stays 1 however much is present, so neither $Q$ nor $K$ changes.
Extra: This assumes some of each solid is present.

---

Q: [Ch6 / K Exponents vs Rate-Law Exponents] Where do the exponents in $K$ come from, compared with those in a rate law?
A: $K$ exponents are the balanced-equation coefficients; rate-law exponents are in general found by experiment.
Extra: Coefficients match rate orders automatically only for an elementary step.

---

Q: [Ch6 / Transforming K] A ⇌ B has $K = 4$. What is $K$ for 2B ⇌ 2A at the same temperature?
A: $(1/4)^2 = 1/16$.
Extra: Reversing inverts $K$; multiplying the coefficients by $n$ raises it to the power $n$.

---

Q: [Ch6 / Adding Equations] Why does adding two reaction equations multiply their equilibrium constants?
A: Multiplying the two $K$ expressions cancels the shared species, leaving the expression for the overall reaction.
Extra: $\ln K$ therefore adds, like $\Delta H$ in Hess's law.

---

Q: [Ch6 / Size of K vs Speed] A reaction has $K = 10^{20}$. Why can it still show no observable change for years?
A: $K$ gives where equilibrium lies, not how fast it is reached; a high barrier can make the reaction extremely slow.
Extra: A large $K$ means $k_f \gg k_r$ for an elementary step, not that $k_f$ is large in absolute terms.

---

Q: [Ch6 / Reaction Quotient] For $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\text{HI}$ (all gases), $K = 50$. Current values are $[\text{H}_2] = [\text{I}_2] = 0.10$ M and $[\text{HI}] = 1.0$ M. Which way is the net change?
A: $Q = 100 > K$, so the net change is in reverse and $\text{H}_2$ and $\text{I}_2$ build up.
Extra: $Q$ has the form of $K$ but uses current values.

---

Q: [Ch6 / Limits of Q vs K] What two things does knowing $Q < K$ fail to tell you about a mixture heading forward?
A: How fast it will move and, from the inequality alone, what the final concentrations will be.
Extra: Speed is a kinetics question; final amounts need the stoichiometry plus $K$.

---

Q: [Ch6 / Solids as Limiting Reactant] In a sealed vessel, all the $\text{CaCO}_3(s)$ decomposes while $P_{\text{CO}_2}$ is still below $K_p$ (in bar). Why is equilibrium not reached?
A: No $\text{CaCO}_3$ remains to produce more $\text{CO}_2$, so $Q$ stays below $K$.
Extra: A solid is omitted from $Q$, but it must still be present for the equilibrium to hold.

---

Q: [Ch6 / ICE Change Row] Why must the change row of an ICE table use coefficient × $x$ rather than the same $x$ for every species?
A: Species are consumed and formed in the mole ratios of the balanced equation.
Extra: Check the finished table by confirming that atoms of each element are conserved.

---

Q: [Ch6 / ICE with Perfect Squares] $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\text{HI}$ (all gases) has $K = 49$. Starting with 1.0 M each of $\text{H}_2$ and $\text{I}_2$ and no HI, what is $[\text{HI}]$ at equilibrium?
A: $2x/(1.0-x) = 7$, so $x = 7/9$ and $[\text{HI}] \approx 1.56$ M.
Extra: Taking the square root works because the whole expression is a perfect square.

---

Q: [Ch6 / 5% Check] For A ⇌ B + C with $K = 1.0 \times 10^{-2}$ and $[\text{A}]_0 = 0.10$ M, neglecting $x$ gives $x \approx 0.032$ M. Should you accept it?
A: No. $x$ is 32% of $[\text{A}]_0$, far above 5%; solving fully gives $x \approx 0.027$ M.
Extra: Use the quadratic formula or iterate when the shortcut fails.

---

Q: [Ch6 / Q vs K After Adding Reactant] Why does adding reactant to an equilibrium mixture at fixed temperature cause a net forward change without changing $K$?
A: The addition lowers $Q$ below $K$; the reaction runs forward until $Q$ returns to the same $K$.
Extra: The new composition differs from the old one even though the ratio $Q$ is restored.

---

Q: [Ch6 / Partial Offset] A ⇌ B has $K = 4$ and is at equilibrium. You add 1.0 M of A. How much of the added A is converted to B?
A: 0.80 M, so only 80% of the addition is offset.
Extra: The new total splits B:A = 4:1; the system does not remove the whole disturbance.

---

Q: [Ch6 / Full vs Partial Restoration] Why can added $\text{CO}_2$ be fully removed in the limestone equilibrium, unlike an added reactant in A ⇌ B?
A: $Q$ contains only $P_{\text{CO}_2}$, so restoring $Q = K$ restores that pressure exactly.
Extra: Requires fixed temperature and enough CaO to absorb the excess.

---

Q: [Ch6 / Compression] An equilibrium mixture for $\text{N}_2 + 3\text{H}_2 \rightleftharpoons 2\text{NH}_3$ (all gases) is squeezed to half its volume at constant temperature. What is $Q/K$ immediately afterward, and which way does it shift?
A: $Q/K = 2^{-2} = 1/4$, so it shifts forward.
Extra: $Q_{\text{new}} = Q_{\text{old}} f^{\Delta n}$, with concentration factor $f = 2$ and $\Delta n = -2$.

---

Q: [Ch6 / Compression with No Change in Moles of Gas] Why does compressing $\text{H}_2 + \text{I}_2 \rightleftharpoons 2\text{HI}$ (all gases) cause no shift?
A: $\Delta n = 0$, so the concentration factor cancels and $Q$ still equals $K$.
Extra: All concentrations and both reaction rates can rise while the composition stays in balance.

---

Q: [Ch6 / Inert Gas] Argon is added to equilibrated $\text{N}_2 + 3\text{H}_2 \rightleftharpoons 2\text{NH}_3$. How does the effect differ at constant volume and at constant pressure?
A: Constant volume: no shift. Constant pressure: expansion dilutes the gases and the reaction shifts in reverse.
Extra: Only changes to the reacting species' concentrations or partial pressures affect $Q$.

---

Q: [Ch6 / ΔG vs ΔG°] At equilibrium, which is zero, $\Delta G$ or $\Delta G^\circ$, and why?
A: $\Delta G$, because it describes the current mixture and vanishes when $Q = K$.
Extra: $\Delta G^\circ$ is the standard-state value fixed at a given temperature; it is zero only if $K = 1$.

---

Q: [Ch6 / Free-Energy Minimum] Why is the equilibrium composition at the bottom of the $G$ versus reaction-progress curve?
A: The slope there is zero ($\Delta G = 0$), so moving in either direction would raise $G$.
Extra: At constant temperature and pressure, minimum $G$ corresponds to maximum total entropy.

---

Q: [Ch6 / ΔG° to K] At 298 K a reaction has $\Delta G^\circ = +11.4$ kJ/mol. Estimate $K$.
A: About $10^{-2}$.
Extra: Each 5.7 kJ/mol is a factor of 10; a positive $\Delta G^\circ$ means small $K$, not zero product.

---

Q: [Ch6 / ΔG from Q/K] At 298 K a mixture has $Q = 10K$. What are $\Delta G$ and the direction of net change?
A: $\Delta G \approx +5.7$ kJ/mol, so the net change is in reverse.
Extra: $\Delta G = RT\ln(Q/K)$ makes the $\Delta G$ sign test and the $Q$ versus $K$ test identical.

---

Q: [Ch6 / Temperature vs Composition Disturbance] In terms of $Q$ and $K$, how does heating differ from adding a reactant?
A: Heating changes $K$ while $Q$ is momentarily unchanged; adding reactant changes $Q$ while $K$ is unchanged.
Extra: Heating at constant volume is assumed, so concentrations do not change at the first instant.

---

Q: [Ch6 / Why Heating Shifts K] Heating speeds both directions of an elementary reaction. Why does $K$ still change?
A: The direction with the higher barrier speeds up by a larger factor, changing $k_f/k_r$.
Extra: Heating therefore favors the endothermic direction.

---

Q: [Ch6 / Van 't Hoff Slope] A plot of $\ln K$ versus $1/T$ has a positive slope. Is the reaction exothermic or endothermic?
A: Exothermic.
Extra: The slope is $-\Delta H^\circ/R$, so a positive slope means $\Delta H^\circ < 0$.

---

Q: [Ch6 / Two-Point Van 't Hoff] $K$ doubles between 300 K and 310 K. Estimate $\Delta H^\circ$.
A: About $+54$ kJ/mol.
Extra: $\ln 2 = -(\Delta H^\circ/R)(1/310 - 1/300)$, assuming $\Delta H^\circ$ is constant over the range.

---

Q: [Ch6 / Catalyst and Yield] Why can a catalyst shorten the time to reach equilibrium but not raise the equilibrium yield?
A: It lowers the forward and reverse barriers equally, so both rate constants rise by the same factor and $K$ is unchanged.
Extra: $\Delta G^\circ$ of the reactants and products is not altered by the pathway.

---

Q: [Ch6 / Kinetic Product Ratio] Two irreversible parallel routes have activation energies differing by 5.7 kJ/mol at 298 K. What product ratio do you expect?
A: About 10:1 in favor of the lower-barrier product.
Extra: Ratio ≈ $e^{\Delta E_a/RT}$, assuming similar pre-exponential factors and the same reactant orders.

---

Q: [Ch6 / Temperature and Control] Why can raising the temperature switch the major product from the fast-forming one to the more stable one?
A: It speeds up reversal enough for the products to interconvert and equilibrate within the experiment time.
Extra: The more stable product dominates only if it also has the lower $G$ at that higher temperature.

---

Q: [Ch6 / Diagnosing the Regime] The major product is P at 5 minutes but R after 2 days at the same temperature, with the products interconverting. Which is the likely kinetic product and which is thermodynamically favored?
A: P is the kinetic product; R is favored thermodynamically.
Extra: The regime depends on experiment time compared with the reversal half-life.

---

Q: [Ch6 / Why the Stable Product Resists Reversal] In a case where the more stable product also has the higher forward barrier, why does the kinetic product revert first?
A: The kinetic product has the smaller reverse barrier because it starts higher in $G$ and has a lower transition state.
Extra: This lets material drain from the kinetic product into the more stable one over time.

---

Q: [Ch6 / Metastability vs Equilibrium] A mixture has not changed for a week. How can you tell metastability from equilibrium?
A: Compare $Q$ with $K$ at that temperature; $Q \neq K$ means it is not at equilibrium.
Extra: A suitable catalyst can also expose metastability by letting the mixture move toward $Q = K$.

---

Q: [Ch6 / Catalyst Selectivity] How can a catalyst change which product is major without changing any $K$?
A: It can speed up one route more than another, changing the ratio under kinetic control.
Extra: If the products fully equilibrate, the final ratio is still set by $\Delta G^\circ$.
