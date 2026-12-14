---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch01]
status: draft
---

Q: [Ch01 Enthalpy / First Law] Why is the work $w$ negative when a gas pushes a piston outward (receding wall)?
A: Particles rebound off a receding wall with less speed than they arrived, so the gas loses kinetic energy to the surroundings.
Extra: Signs are written from the system's viewpoint, so energy leaving the system is negative.

---

Q: [Ch01 Enthalpy / First Law] A gas expands from 2.00 L to 5.00 L. Compare the work done (a) into a vacuum and (b) against a constant external pressure of 1.00 atm.
A: (a) $w = 0$. (b) $w = -(1.00\ \text{atm})(3.00\ \text{L}) = -3.00\ \text{L·atm} \approx -304\ \text{J}$.
Extra: Work is set by the pushing-back pressure $P_{ext}$, not by $\Delta V$ alone ($1\ \text{L·atm} = 101.325\ \text{J}$).

---

Q: [Ch01 Enthalpy / First Law] A reaction in a rigid, sealed vessel releases 50 kJ of heat. What is $\Delta U$, and why?
A: $\Delta U = -50\ \text{kJ}$.
Extra: A rigid vessel has $\Delta V = 0$, so $w = 0$ and $\Delta U = q$, which is negative because heat left the system.

---

Q: [Ch01 Enthalpy / First Law] A system absorbs 300 J of heat and does 120 J of work on its surroundings. What is $\Delta U$?
A: $\Delta U = q + w = +300 + (-120) = +180\ \text{J}$.
Extra: Work done *by* the system is negative because it carries energy out of the system.

---

Q: [Ch01 Enthalpy / First Law] Why is "exothermic reactions create energy" wrong?
A: The reaction lowers the potential energy stored in the particle arrangement, and that energy moves to the surroundings as heat. The system's $U$ drops by what the surroundings gain.
Extra: Energy is conserved, so exothermic reactions transfer it and never create it.

---

Q: [Ch01 Enthalpy / First Law] A student says "$q = +200\ \text{J}$ means the system gave off 200 J." What is the error?
A: Positive $q$ means 200 J of energy *entered* the system. Giving off heat would be $q = -200\ \text{J}$.
Extra: The sign convention is always the system's viewpoint, with positive meaning energy in.

---

Q: [Ch01 Enthalpy / Calorimetry] In a coffee-cup experiment the solution's temperature changes. Which equation do you start with, and which mass goes in it?
A: Start with $q = mc\,\Delta T$ using the total mass of the solution, then set $q_{\text{rxn}} = -q_{\text{water}}$.
Extra: The whole solution is what changed temperature, and an insulated cup gives $q_{\text{rxn}} + q_{\text{surr}} = 0$.

---

Q: [Ch01 Enthalpy / Calorimetry] Why is using only the solute's mass as $m$ in $q = mc\,\Delta T$ an error?
A: The solute is a tiny fraction of the material whose temperature changed. Using it undercounts the heat absorbed or released by the whole solution.
Extra: This assumes the solution's specific heat is about that of water.

---

Q: [Ch01 Enthalpy / Calorimetry] 100.0 g of water in an insulated cup warms from 22.0 °C to 27.5 °C ($c = 4.18\ \text{J/(g·°C)}$). What are $q_{\text{water}}$ and $q_{\text{rxn}}$?
A: $q_{\text{water}} = (100.0)(4.18)(5.5) \approx +2.30\ \text{kJ}$, so $q_{\text{rxn}} \approx -2.30\ \text{kJ}$ (exothermic).
Extra: $\Delta T$ is final minus initial. The water's sign is the opposite of the reaction's sign.

---

Q: [Ch01 Enthalpy / Calorimetry] The reaction above ($q_{\text{rxn}} = -2.30\ \text{kJ}$) used 0.0250 mol of its limiting reactant. What is the molar enthalpy change?
A: $\Delta H \approx -2.30\ \text{kJ} / 0.0250\ \text{mol} = -92.0\ \text{kJ/mol}$.
Extra: Convert J to kJ before dividing, so the result is in kJ/mol.

---

Q: [Ch01 Enthalpy / Calorimetry] Why must you divide by the moles of the *limiting* reactant, not the excess one, to get a per-mole value?
A: Only the limiting reactant is fully consumed, so it sets how much reaction actually occurred and produced the measured heat.
Extra: Dividing by leftover reactant makes the per-mole value too small.

---

Q: [Ch01 Enthalpy / Calorimetry] A reaction's water bath cools. What is the sign of the reaction's $q$, and what is the reaction called?
A: The reaction's $q$ is positive (it absorbed energy from the water), so it is endothermic.
Extra: Water cooling means $q_{\text{water}} < 0$, so $q_{\text{rxn}} = -q_{\text{water}} > 0$.

---

Q: [Ch01 Enthalpy / Enthalpy] Why does $q_p$ equal $\Delta H$ at constant pressure with only expansion work?
A: $\Delta U = q_p - P\Delta V$, so $q_p = \Delta U + P\Delta V = \Delta H$.
Extra: $H = U + PV$, so $\Delta H$ is the heat that also accounts for the volume-change work.

---

Q: [Ch01 Enthalpy / Enthalpy] Contrast: in a rigid sealed vessel, does the heat released equal $\Delta H$ or $\Delta U$?
A: It equals $\Delta U$.
Extra: With $\Delta V = 0$ and $w = 0$, $q = \Delta U$. $q = \Delta H$ requires constant pressure.

---

Q: [Ch01 Enthalpy / Enthalpy] Name a case where heat at constant pressure does *not* equal $\Delta H$.
A: A process with non-expansion work, such as electrical work in a battery or cell.
Extra: $q_p = \Delta H$ assumes expansion work is the only work.

---

Q: [Ch01 Enthalpy / Enthalpy] Why does reversing a reaction flip the sign of $\Delta H$?
A: Running forward then backward is a round trip that returns to the starting state, so the net enthalpy change must be zero.
Extra: It follows because $H$ is a property of the state, so only start and end matter.

---

Q: [Ch01 Enthalpy / Enthalpy] Given $2\text{H}_2(g) + \text{O}_2(g) \to 2\text{H}_2\text{O}(l)$, $\Delta H = -572\ \text{kJ}$, how much heat is released when 1.00 mol H₂ reacts completely with excess O₂?
A: 286 kJ released ($\Delta H = -286\ \text{kJ}$).
Extra: The written $\Delta H$ is for one batch as written (2 mol H₂), so scale by moles reacted divided by 2.

---

Q: [Ch01 Enthalpy / Enthalpy] Contrast: what does a high activation barrier change about a reaction, and what does it leave unchanged?
A: It slows the rate but leaves $\Delta H$ unchanged.
Extra: $\Delta H$ depends only on the start and end states, while the barrier is a feature of the path between them.

---

Q: [Ch01 Enthalpy / Enthalpy] Why can't $\Delta H < 0$ alone tell you a reaction will actually occur?
A: $\Delta H$ only reports the energy difference between states. It says nothing about whether the change is favored, how fast it goes, or how far it proceeds.
Extra: This gap is why the next chapter introduces another factor that governs direction, starting with spreading out.

---

Q: [Ch01 Enthalpy / Enthalpy] Describe an endothermic reaction in terms of enthalpy levels and the surroundings.
A: Products sit at higher enthalpy than reactants ($\Delta H > 0$), so the system absorbs heat and the surroundings cool.
Extra: Exothermic is the mirror image: products lower, $\Delta H < 0$, surroundings warm.

---

Q: [Ch01 Enthalpy / Bond Enthalpies] Why is breaking a bond endothermic while forming the same bond is exothermic?
A: Bonded atoms sit in a potential-energy valley. Pulling them apart requires energy input, and letting them fall back in releases the same amount.
Extra: Bond enthalpy is therefore a positive number defined for breaking.

---

Q: [Ch01 Enthalpy / Bond Enthalpies] Estimate $\Delta H$ for $\text{H}_2 + \text{Cl}_2 \to 2\text{HCl}$ (H–H 436, Cl–Cl 243, H–Cl 431 kJ/mol).
A: $\Delta H \approx (436 + 243) - 2(431) = -183\ \text{kJ}$.
Extra: Formed bonds release more than broken bonds cost, so the reaction is exothermic.

---

Q: [Ch01 Enthalpy / Bond Enthalpies] Why can't you judge a fuel's heat release from the fuel's own bond energies alone?
A: The heat depends on the full trade: breaking the fuel *and* O₂ bonds, then forming the strong product bonds (in CO₂ and H₂O).
Extra: Combustion is exothermic mainly because the product bonds are so strong.

---

Q: [Ch01 Enthalpy / Bond Enthalpies] Why would a bond-enthalpy estimate be off for a reaction whose product is liquid water?
A: Bond enthalpies describe gas-phase molecules. They do not include the intermolecular attractions released when a gas condenses to a liquid, so the estimate corresponds to gaseous products.
Extra: Averaged bond values also carry typical errors of about 5–10%.

---

Q: [Ch01 Enthalpy / Hess's Law] Why does Hess's law let you add up an imagined route and still get the true $\Delta H$?
A: $\Delta H$ is a change in a state function, so it depends only on the initial and final states and not on the path.
Extra: The steps are bookkeeping, and they need not match the real mechanism.

---

Q: [Ch01 Enthalpy / Hess's Law] Is heat $q$ a state function? What *is* path-independent?
A: No, $q$ and $w$ individually depend on the path. Their sum $\Delta U = q + w$ does not, and neither does $q_P$, which equals $\Delta H$ at constant pressure.
Extra: Hess's law works because we sum $\Delta H$, not arbitrary heats.

---

Q: [Ch01 Enthalpy / Hess's Law] Given (1) C(s) + O₂(g) → CO₂(g), $\Delta H = -394\ \text{kJ}$ and (2) CO(g) + ½O₂(g) → CO₂(g), $\Delta H = -283\ \text{kJ}$, find $\Delta H$ for C(s) + ½O₂(g) → CO(g).
A: Reverse (2) (flip to $+283$) and add it to (1): $\Delta H = -394 + 283 = -111\ \text{kJ}$.
Extra: CO appeared on the reactant side in (2) but must be a product in the target, so (2) must be reversed.

---

Q: [Ch01 Enthalpy / Hess's Law] Why can't you cancel H₂O(l) in one equation against H₂O(g) in another?
A: They are different states with different enthalpies. The gap is the enthalpy of vaporization (about +44 kJ/mol), so the species do not cancel.
Extra: Phases must match exactly for species to cancel in a Hess's-law sum.

---

Q: [Ch01 Enthalpy / Hess's Law] A student claims the equations in a Hess's-law solution must be the real mechanism. Why is that false?
A: They are an accounting path: intermediates cancel in the sum and may never actually form.
Extra: Only the start and end states matter for a state function.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Why is $\Delta H^\circ_{rxn} = \sum n\,\Delta H_f^\circ(\text{products}) - \sum n\,\Delta H_f^\circ(\text{reactants})$?
A: Imagine reactants decomposing into their elements (reverse of formation, sign flipped), then the elements forming products. The elements are a common waypoint and cancel.
Extra: This is Hess's law with elements as the intermediate step.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Contrast the order of subtraction for formation enthalpies with the order for bond enthalpies.
A: Formation enthalpies: products minus reactants. Bond enthalpies: broken (reactants) minus formed (products).
Extra: Bond values are costs to break bonds (so formed bonds enter with a minus). Formation values are signed energies of the substances themselves.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Why is $\Delta H_f^\circ(\text{O}_2(g)) = 0$ but $\Delta H_f^\circ(\text{O}_3(g)) \neq 0$?
A: Zero is defined for an element in its most stable reference form at standard state. O₃ requires energy to make from O₂, so its value is nonzero.
Extra: Zero is a chosen reference point, not "no energy".

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Why must a formation equation produce exactly 1 mol of the compound?
A: $\Delta H_f^\circ$ is defined per mole of compound, so values are comparable and can be scaled by coefficients. Fractional coefficients on elements are allowed.
Extra: Example: ½N₂ + 3/2 H₂ → NH₃ is the formation equation for ammonia.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Compute $\Delta H^\circ$ for CH₄(g) + 2O₂(g) → CO₂(g) + 2H₂O(l), given $\Delta H_f^\circ$ of CH₄ = −74.8, CO₂ = −393.5, H₂O(l) = −285.8 kJ/mol.
A: $[-393.5 + 2(-285.8)] - [-74.8 + 0] = -890.3\ \text{kJ}$.
Extra: Keep the coefficient 2 on water and watch the sign when subtracting the negative reactant value. O₂ is a reference element, so it contributes 0.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] In the methane combustion above, what happens if you use $\Delta H_f^\circ(\text{H}_2\text{O}(g)) = -241.8$ instead of the liquid value?
A: You get $-802.3\ \text{kJ}$, about 88 kJ less negative, which is the answer for gaseous water, not liquid.
Extra: The gap is 2 mol × about 44 kJ/mol vaporization enthalpy, so match the phase to the equation.

---

Q: [Ch01 Enthalpy / Formation Enthalpies] Contrast "standard state" with "STP". Why does the difference matter for $\Delta H^\circ$?
A: Standard state means a substance in a specified phase at 1 bar and a stated temperature (usually 25 °C). STP is a separate gas-law convention (0 °C) and is not what $\Delta H^\circ$ tables use.
Extra: Mixing them up leads to using the wrong temperature or conditions for tabulated values.
