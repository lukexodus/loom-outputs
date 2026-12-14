---
deck: Learning::chemistry_02_thermodynamics_kinetics_equilibrium
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Microstates] A gas has 100 particles. How does stating "50 are on the left" differ from specifying a microstate?
A: "50 on the left" is a macrostate. A microstate specifies where every particle is.
Extra: Many microstates look identical at the macroscopic level, and their number is $W$.

---

Q: [Ch02 / Microstates] Four particles move independently between two equal halves of a box. What is the probability of a 2–2 split?
A: $6/16 = 3/8$
Extra: There are $2^4 = 16$ equally likely microstates, and 6 of them put exactly two particles on the left.

---

Q: [Ch02 / Spreading] Why does net flow into an empty half occur if no particle "seeks" empty space?
A: Random crossings go both ways, but the more crowded side has more particles available to cross.
Extra: For identical openings and random motion, headcount alone produces the net flow.

---

Q: [Ch02 / Spreading] Why does un-mixing never seem to happen in a macroscopic sample?
A: Unmixed arrangements are an astronomically tiny fraction of all reachable microstates.
Extra: It is allowed by the motion of the particles, but it is overwhelmingly improbable.

---

Q: [Ch02 / Equilibrium] One compartment has three times the volume of the other. About how are 400 ideal-gas particles divided at equilibrium?
A: About 300 in the larger compartment and 100 in the smaller.
Extra: Each particle's chance of being on a side follows its share of the volume, so equilibrium need not be 50/50.

---

Q: [Ch02 / Rate vs Destination] The opening between two gas compartments is widened. What changes: the equilibrium split, or the time taken to reach it?
A: The time taken. The gas equilibrates faster.
Extra: With volumes unchanged, the final arrangements available are essentially the same.

---

Q: [Ch02 / Energy Packets] Blocks A and B each have 2 particles and share 4 identical energy packets. Which split is most likely?
A: 2 packets in each block.
Extra: With $W = q+1$ per block, this split has $3 \times 3 = 9$ microstates, more than any other.

---

Q: [Ch02 / Combined Multiplicity] Why is the multiplicity of two blocks $W_AW_B$ rather than $W_A + W_B$?
A: Every microstate of A can be paired with every microstate of B.
Extra: This applies to a specified energy split, where the two blocks' arrangements are counted independently.

---

Q: [Ch02 / Boltzmann Entropy] Why does $S = k_B\ln W$ use a logarithm?
A: It turns multiplied multiplicities into added entropies.
Extra: $\ln(W_AW_B) = \ln W_A + \ln W_B$, so $S_{pair} = S_A + S_B$.

---

Q: [Ch02 / Entropy vs Messiness] An evenly shared energy distribution looks tidy. Why can it still have the highest entropy?
A: It corresponds to the most microstates.
Extra: Entropy counts arrangements, not how messy something looks.

---

Q: [Ch02 / Entropy vs Energy] Two blocks in an isolated pair move toward the most likely energy split. What happens to total energy and total entropy?
A: Total energy stays fixed while total entropy rises.
Extra: Entropy is not a form of energy; its units are J/K.

---

Q: [Ch02 / Fluctuations] Why can a very small system visibly move away from its most likely energy split?
A: Less likely splits still make up a substantial fraction of its microstates.
Extra: In large systems, noticeable departures become overwhelmingly improbable.

---

Q: [Ch02 / Phase Changes] Why is the entropy increase for boiling usually much larger than for melting the same substance?
A: Gas particles gain far more positional freedom than particles do on going from solid to liquid.
Extra: The usual ordering is $S_{solid} < S_{liquid} \ll S_{gas}$.

---

Q: [Ch02 / Predicting Signs] Predict the sign of $\Delta S_{sys}$ for $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$.
A: Positive.
Extra: Moles of gas increase from 0 to 1.

---

Q: [Ch02 / Gas Moles vs Total Moles] Predict the sign of $\Delta S_{sys}$ for $\text{C}_3\text{H}_8(g) + 5\text{O}_2(g) \rightarrow 3\text{CO}_2(g) + 4\text{H}_2\text{O}(l)$.
A: Negative.
Extra: Total moles rise from 6 to 7, but gas moles fall from 6 to 3.

---

Q: [Ch02 / Dissolving] Why does dissolving $\text{CO}_2(g)$ in water lower the system's entropy?
A: The gas loses a large amount of positional freedom on entering solution.
Extra: Dissolving does not always raise entropy.

---

Q: [Ch02 / Ions in Water] Why can the entropy change for dissolving an ionic solid be negative?
A: The ordering of water around the ions can outweigh the ions' gain in freedom.
Extra: This is most important for small or highly charged ions.

---

Q: [Ch02 / Shortcut Boundary] What can you conclude from $\Delta n_{gas} = 0$ about the sign of $\Delta S_{sys}$?
A: Nothing by itself; the sign is uncertain without other evidence or table values.
Extra: The change is often small, but it need not be zero.

---

Q: [Ch02 / Standard Entropy] What distinguishes $S^\circ$ from $\Delta S^\circ_{rxn}$?
A: $S^\circ$ is a substance's standard molar entropy; $\Delta S^\circ_{rxn}$ is the change for a reaction.
Extra: $\Delta S^\circ_{rxn} = \sum \nu S^\circ_{products} - \sum \nu S^\circ_{reactants}$.

---

Q: [Ch02 / Table Calculation] Find $\Delta S^\circ$ for $\text{N}_2(g) + 3\text{H}_2(g) \rightarrow 2\text{NH}_3(g)$, using $S^\circ$ in J/(mol·K): $\text{N}_2 = 192$, $\text{H}_2 = 131$, $\text{NH}_3 = 193$.
A: $-199$ J/K per mole of reaction as written.
Extra: $2(193) - [192 + 3(131)] = -199$; the negative sign matches the loss of 2 mol of gas.

---

Q: [Ch02 / Reversing Reactions] A reaction has $\Delta S^\circ = -199$ J/K. What is $\Delta S^\circ$ for the reverse reaction?
A: $+199$ J/K
Extra: Reversing a reaction swaps products and reactants under the same conditions.

---

Q: [Ch02 / Zero-Entropy Reference] Under what conditions is a crystal's entropy zero?
A: When it is a perfect crystal at 0 K.
Extra: With only one microstate, $S = k_B\ln 1 = 0$.

---

Q: [Ch02 / Elements] Why is $S^\circ$ of $\text{O}_2(g)$ at 298 K not zero, although its $\Delta H_f^\circ$ is zero?
A: $S^\circ$ is the gas's own entropy, while $\Delta H_f^\circ$ is a change from the element's reference state.
Extra: $\Delta H_f^\circ$ and $\Delta G_f^\circ$ are both zero for reference-state elements (so "only $\Delta H_f^\circ$" is too narrow).

---

Q: [Ch02 / Aqueous Ions] How can an aqueous ion have a negative tabulated $S^\circ$?
A: Ion entropies are measured relative to $S^\circ[\text{H}^+(aq)] = 0$.
Extra: A negative value means lower than the $\text{H}^+$ reference, not a negative microstate-based absolute entropy.

---

Q: [Ch02 / Phase Labels] A reaction forms $\text{H}_2\text{O}(l)$, but you use $S^\circ$ for $\text{H}_2\text{O}(g)$. Which way is the calculated $\Delta S^\circ_{rxn}$ wrong?
A: It is too high.
Extra: Water vapor has a much larger standard entropy than liquid water.

---

Q: [Ch02 / Second Law] How can a spontaneous process have $\Delta S_{sys} < 0$?
A: The surroundings' entropy rises by more than the system's entropy falls.
Extra: The second-law criterion is $\Delta S_{total} = \Delta S_{sys} + \Delta S_{surr} > 0$.

---

Q: [Ch02 / Surroundings] Why does an exothermic system raise the entropy of its surroundings?
A: Released heat gives the surroundings more energy to distribute among their microstates.
Extra: For large surroundings at constant $T$ and $P$, with expansion work only, $\Delta S_{surr} = -\Delta H_{sys}/T$.

---

Q: [Ch02 / Temperature Effect] Why does the same released heat raise the surroundings' entropy more at low $T$ than at high $T$?
A: Added energy increases $\ln W$ more in colder surroundings.
Extra: At constant temperature, $\Delta S_{surr} = q_{surr}/T$.

---

Q: [Ch02 / Total Entropy] For ammonia synthesis at 298 K, $\Delta H^\circ = -92$ kJ and $\Delta S^\circ_{sys} = -199$ J/K. What is $\Delta S_{total}$?
A: About $+110$ J/K, so it is spontaneous under standard conditions.
Extra: Convert kJ to J: $\Delta S_{surr} = +92{,}000/298 \approx +309$ J/K.

---

Q: [Ch02 / Freezing] Using $\Delta H = -6.01$ kJ/mol and $\Delta S_{sys} = -22.0$ J/(mol·K), is water's freezing spontaneous at 263 K and 1 atm?
A: Yes; $\Delta S_{total} \approx +0.85$ J/(mol·K).
Extra: The surroundings gain $6010/263 \approx 22.85$ J/(mol·K); the given values are treated as temperature-independent.

---

Q: [Ch02 / Phase Equilibrium] Ice and liquid water coexist at 273 K and 1 atm. What is $\Delta S_{total}$ for transferring a small amount from one phase to the other?
A: Zero.
Extra: Molecules still move between phases, but neither direction is favored.

---

Q: [Ch02 / Spontaneity vs Speed] Diamond turning into graphite is spontaneous at room conditions. Why do diamonds persist?
A: The conversion is extremely slow because it has a very large kinetic barrier.
Extra: $\Delta S_{total} > 0$ gives the allowed direction, not the rate.

---

Q: [Ch02 / System vs Total Entropy] What does $\Delta S^\circ_{rxn} < 0$ alone tell you about whether a reaction is spontaneous?
A: It does not settle it.
Extra: It describes only the system; the surroundings must also be included.
