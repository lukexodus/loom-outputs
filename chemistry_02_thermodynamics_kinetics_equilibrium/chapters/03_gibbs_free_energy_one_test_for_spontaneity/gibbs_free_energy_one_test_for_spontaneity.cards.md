---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Gibbs from the Second Law] Why is the entropy change of the surroundings equal to $-\Delta H_{sys}/T$ at constant T and P?
A: Energy conservation: the heat the surroundings gain equals $-\Delta H_{sys}$, and dividing that heat by $T$ gives $\Delta S_{surr}$.
Extra: This converts a system-only quantity ($\Delta H$) into a statement about the surroundings' entropy, which is what lets the second law be checked from the system alone.

---

Q: [Ch03 / Gibbs from the Second Law] Why does $\Delta S_{total} > 0$ turn into $\Delta G < 0$?
A: Multiplying $\Delta S_{total} = \Delta S - \Delta H/T$ by $-T$ gives $-T\Delta S_{total} = \Delta H - T\Delta S = \Delta G$. Since $-T$ is negative, the inequality flips.
Extra: So $\Delta G < 0$ is the second law restated using only system properties, valid at constant T and P.

---

Q: [Ch03 / Misconceptions] Freezing water at 25 °C is exothermic, yet $\Delta G = +0.55$ kJ. Why is it not spontaneous?
A: The system's entropy loss ($-T\Delta S$ term) outweighs the entropy the surroundings gain from the released heat.
Extra: Exothermicity only counts the surroundings' side of the entropy ledger, so $\Delta H < 0$ alone never decides spontaneity.

---

Q: [Ch03 / Thermodynamic vs kinetic control] H₂ and O₂ ($\Delta G = -474$ kJ) can sit mixed indefinitely. What does that show about what $\Delta G$ tells you?
A: $\Delta G$ gives only direction, not speed. A large negative value says the reaction is allowed, not that it is fast.
Extra: Speed is set by kinetic control (the activation barrier); direction and stability are set by thermodynamic control. Diamond → graphite ($\Delta G = -2.9$ kJ) shows the same thing.

---

Q: [Ch03 / Sign of ΔG] If $\Delta G > 0$ for a reaction as written, what does that say about the reverse reaction under the same conditions?
A: The reverse reaction is spontaneous, because reversing flips the sign of $\Delta G$.
Extra: $\Delta G = 0$ means no net direction, so the system is at equilibrium.

---

Q: [Ch03 / Temperature and sign cases] On a plot of $\Delta G$ against $T$, what do the slope and intercept represent, and why?
A: Slope $= -\Delta S$ and intercept $= \Delta H$, because $\Delta G = \Delta H - T\Delta S$ is a straight line in $T$.
Extra: This assumes $\Delta H$ and $\Delta S$ stay constant over the range, which is reasonable for small ranges and weaker over large ones.

---

Q: [Ch03 / Temperature and sign cases] A reaction has $\Delta H = +30$ kJ and $\Delta S = +100$ J/K. Above what temperature is it favored?
A: Above $T_{cross} = \Delta H/\Delta S = 30{,}000 \text{ J} / 100 \text{ J/K} = 300$ K.
Extra: Convert kJ to J (or J/K to kJ/K) before dividing. Mismatched units give a crossover off by a factor of 1000.

---

Q: [Ch03 / Temperature and sign cases] A reaction has $\Delta H = -92$ kJ and $\Delta S = -199$ J/K. Is it favored at high or low temperature, and where is the crossover?
A: It is favored below $T_{cross} \approx 462$ K, since $(-92{,}000)/(-199) \approx 462$ K.
Extra: With both signs negative, the positive $-T\Delta S$ term grows with $T$ and eventually beats the favorable $\Delta H$.

---

Q: [Ch03 / Temperature and sign cases] Why is a reaction with $\Delta H > 0$ and $\Delta S < 0$ never spontaneous, at any temperature?
A: Both terms push $\Delta G$ positive: $\Delta H$ is positive and $-T\Delta S$ is also positive, so the sum cannot go negative.
Extra: The mirror case, $\Delta H < 0$ and $\Delta S > 0$, is favored at all temperatures for the same reason.

---

Q: [Ch03 / Temperature and sign cases] Contrast the temperature behavior of reactions where $\Delta H$ and $\Delta S$ have the same sign versus opposite signs.
A: Same sign: the favored direction flips at $T_{cross}$ (positive: favored above, negative: favored below). Opposite signs: no flip, always favored ($\Delta H < 0$) or never ($\Delta H > 0$).
Extra: Higher $T$ increases the weight of $T\Delta S$, so entropy gains more influence as temperature rises.

---

Q: [Ch03 / Temperature and sign cases] A crossover computed from one set of $\Delta H$, $\Delta S$ values is applied across a boiling point of a reactant. Why can that fail?
A: A phase change alters $\Delta H$ and $\Delta S$, so the $\Delta G$-vs-$T$ line gets a new slope and intercept at that point.
Extra: "Always" or "never" spontaneous only holds within the range where the constant $\Delta H$, $\Delta S$ values describe the system.

---

Q: [Ch03 / Standard free energy] What condition does $\Delta G^\circ$ assume, and why does it generally differ from the actual $\Delta G$?
A: $\Delta G^\circ$ assumes every species is in its standard state (e.g. gases at 1 bar). Real mixtures differ, so the actual $\Delta G$ differs.
Extra: Before using $\Delta G^\circ$, state which temperature and which mixture it describes.

---

Q: [Ch03 / Standard free energy] You need $\Delta G^\circ$ for a reaction at 600 K. Why is using the 298 K $\Delta G_f^\circ$ table a mistake?
A: The tabulated $\Delta G_f^\circ$ values hold at 298 K only. At 600 K, compute $\Delta G^\circ \approx \Delta H^\circ - T\Delta S^\circ$ instead, assuming $\Delta H^\circ$ and $\Delta S^\circ$ change little.
Extra: Changing the temperature changes $\Delta G^\circ$; changing the composition changes the actual $\Delta G$.

---

Q: [Ch03 / Maximum work] A hydrogen fuel cell has $\Delta H \approx -572$ kJ but $\Delta G = -474$ kJ for $2\text{H}_2 + \text{O}_2 \to 2\text{H}_2\text{O(l)}$. Why can't it deliver all 572 kJ as work?
A: The system loses entropy (gases to liquid), so the surroundings must receive about $T|\Delta S|$ of heat, leaving at most $-\Delta G = 474$ kJ for work.
Extra: Real devices create extra entropy and fall below this ceiling, and the ceiling itself shifts as the composition changes during operation.

---

Q: [Ch03 / Maximum work] If the actual $\Delta G > 0$ for a change, what does that imply about work, and what is the minimum input required?
A: The forward change delivers no work. It needs at least $\Delta G$ of non-expansion work supplied to proceed.
Extra: $w_{out,max} = -\Delta G$ applies at constant T and P, so a positive $\Delta G$ flips the sign: work in, not out.

---

Q: [Ch03 / Coupled reactions] Why can you simply add $\Delta G$ values when summing reaction equations?
A: $G$ is a state function, so $\Delta G$ depends only on initial and final states and adds, just as $\Delta H$ does in Hess's law.
Extra: Reversing a step flips the sign of its $\Delta G$, and scaling the coefficients scales it by the same factor.

---

Q: [Ch03 / Coupled reactions] Step 1 has $\Delta G = +30$ kJ and step 2 has $\Delta G = -50$ kJ. Is the net $\Delta G$ negative, and is that enough for step 1 to be driven?
A: The net is $-20$ kJ, but that is only necessary. The steps must also share an intermediate that passes between them.
Extra: A negative sum says the combination is allowed; without a shared species there is no path to transfer the free energy.

---

Q: [Ch03 / Coupled reactions] Contrast "a nearby favorable reaction" with a truly coupled one. Why does proximity not drive an unfavorable reaction?
A: Coupling needs a shared intermediate (the "rope") linking the two. A nearby reaction with no common species cannot pass free energy to the other.
Extra: Free energy is exchanged through species that appear in both reactions, not through physical closeness.

---

Q: [Ch03 / Coupled reactions] "ATP releases energy by breaking its bond." What is the flaw?
A: Breaking a bond absorbs energy. ATP's usefulness comes from the net $\Delta G$ of the whole before-and-after change, not from the bond break itself.
Extra: The net $\Delta G$ depends on the products formed and the mixture, so it must be assessed for the full reaction.

---

Q: [Ch03 / Coupled reactions] A reaction mixture starts with $\Delta G < 0$. Why does it not proceed to completion at that same $\Delta G$ forever?
A: As the composition shifts, the actual $\Delta G$ drifts toward 0, where no net direction remains.
Extra: $\Delta G < 0$ means "allowed now", not "fast" and not "complete".
