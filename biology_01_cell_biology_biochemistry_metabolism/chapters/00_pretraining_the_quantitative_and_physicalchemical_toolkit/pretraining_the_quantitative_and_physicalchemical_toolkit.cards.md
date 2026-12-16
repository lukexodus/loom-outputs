---
deck: Learning::biology_01_cell_biology_biochemistry_metabolism
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Logs & Concentration] A dot sits at 2 µM on a log₁₀ axis. Why does it move by exactly one gridline gap whether the concentration goes to 20 µM or from 0.2 mM to 2 mM?
A: Both changes are ×10, and a ×10 change adds 1 to log₁₀ wherever you start.
Extra: A log counts multiplications by the base, so the shift depends only on the ratio, never on the starting value.

---

Q: [Ch0 / Logs & Concentration] Two dots on a log₁₀ axis are 2.5 gridline gaps apart. What is the fold-change in concentration between them?
A: About 300-fold ($10^{2.5} = 10^2 \times 10^{0.5} \approx 100 \times 3$).
Extra: Distance $d$ on a log₁₀ axis means a fold-change of $10^{d}$. The anchor $\log_{10} 3 \approx 0.5$ gives the fractional part.

---

Q: [Ch0 / Logs & Concentration] A concentration rises 6-fold. Using only $\log_{10}2\approx0.3$ and $\log_{10}3\approx0.5$, how far does its dot move on a log₁₀ axis?
A: Up about 0.8 gridline gaps, since $\log 6 = \log 2 + \log 3 \approx 0.3 + 0.5$.
Extra: Logs turn products into sums, so you can build most fold-changes from a few anchors.

---

Q: [Ch0 / Logs & Concentration] Why is $\log(a+b)$ not $\log a + \log b$, and what does $\log a + \log b$ equal?
A: $\log a + \log b = \log(ab)$, so a sum of logs corresponds to a product. Adding two concentrations has no log shortcut.
Extra: Logs convert multiplication into addition and division into subtraction. They do nothing special for addition.

---

Q: [Ch0 / Logs & Concentration] Gridlines on a log axis sit at 1, 10 and 100 µM and are equally spaced. What is equal between neighbouring gridlines, and what is not?
A: The ratios are equal (each ×10). The differences are not (9 µM versus 90 µM).
Extra: Reading equal spacing as equal differences is the classic misread of a log axis.

---

Q: [Ch0 / Logs & Concentration] Why can zero or a negative concentration never be plotted on a log axis?
A: No exponent turns a positive base into zero or a negative number. As the value approaches zero, the log goes to −∞.
Extra: Log axes show ratios, so "none" has no position on them.

---

Q: [Ch0 / Logs & Concentration] Why is "the log of 5 mM" ill-defined until you state a reference unit?
A: A log needs a pure number. In mM it is $\log 5 \approx 0.7$, but in M it is $\log 0.005 \approx -2.3$.
Extra: Changing units shifts every log by a constant, so state the unit before taking the log.

---

Q: [Ch0 / Rates & Saturation] Contrast proportional and linear. Which one does not have to pass through zero, and what does doubling $x$ do in each?
A: Linear ($y = mx + c$) can have an offset. Proportional ($y = mx$) passes through zero. Doubling $x$ doubles $y$ only for proportional.
Extra: Both have equal steps in $x$ giving equal steps in $y$. Only proportional also preserves ratios.

---

Q: [Ch0 / Rates & Saturation] In the toy transporter, why does uptake level off at high outside glucose?
A: Each transporter already has glucose waiting, so the wait is very short and passing time dominates. More glucose barely shortens the cycle.
Extra: The ceiling is set by the transporter's cycling speed and number, not by supply.

---

Q: [Ch0 / Rates & Saturation] For $y = y_{max}x/(K+x)$, what does $K$ mean, and what fraction of $y_{max}$ is reached at $x = K$?
A: $K$ is the $x$ that gives half of $y_{max}$. At $x=K$ the response is 50%.
Extra: Landmarks: $0.1K \to$ ~9%, $K \to$ 50%, $10K \to$ ~91%.

---

Q: [Ch0 / Rates & Saturation] Why does a hyperbola need a ~100-fold change in $x$ (0.1K to 10K) to go from ~9% to ~91% of its ceiling?
A: The response is S-shaped on a log axis and does most of its change within about two decades centred on $K$.
Extra: This is why a saturating response looks switch-like on a log scale. It ties the log-scale skills to saturation.

---

Q: [Ch0 / Rates & Saturation] You double $x$ at $x = 0.1K$, then double it at $x = 10K$. Compare the gain in response.
A: At $0.1K$ the response rises ~1.8× (about 9% to 17%). At $10K$ it rises ~1.05× (about 91% to 95%).
Extra: Near-proportional behaviour holds only when $x \ll K$. Near the ceiling, extra input is mostly wasted.

---

Q: [Ch0 / Rates & Saturation] Half of a cell's glucose transporters are removed. In $y = y_{max}x/(K+x)$, what changes and what stays?
A: $y_{max}$ roughly halves and $K$ stays the same.
Extra: The ceiling scales with the number of working transporters. $K$ reflects how each transporter operates.

---

Q: [Ch0 / Rates & Saturation] A graph shows uptake flattening at high concentration. Why can't you conclude there is a true ceiling or a hyperbola?
A: A plateau has to be read with its axes (range, scale and units). Some curves flatten without a ceiling, and not every saturating curve is a hyperbola.
Extra: Check how far $x$ was sampled and which model actually fits before claiming saturation.

---

Q: [Ch0 / Barriers & Reaction Rate] Why can a strongly downhill reaction still be extremely slow?
A: Speed is set by the barrier height $E_a$, not by the net energy released. A deep valley can sit behind a high hill.
Extra: The energy-vs-progress diagram has two separate numbers, the barrier and the net change.

---

Q: [Ch0 / Barriers & Reaction Rate] Warming a solution speeds the average molecule by only a few percent, yet rates can jump several-fold. Why?
A: Warming mostly enlarges the thin high-energy tail, and only tail molecules clear the barrier.
Extra: Temperature is an average kinetic energy with a spread. The fraction above $E_a$ is exponentially sensitive to the tail.

---

Q: [Ch0 / Barriers & Reaction Rate] At 25 °C, how much barrier change corresponds to a factor of ten in rate, and what does a 40 kJ/mol barrier drop do?
A: 5.7 kJ/mol per factor of ten, so a 40 kJ/mol drop gives about $10^7$ (40 ÷ 5.7 ≈ 7).
Extra: This comes from $10^{-E_a/(2.303RT)}$. The rate is exponential in the barrier.

---

Q: [Ch0 / Barriers & Reaction Rate] A catalyst lowers one barrier by 17 kJ/mol at 25 °C. Roughly how much faster does the step run?
A: About $10^3$ (17 ÷ 5.7 ≈ 3 factors of ten).
Extra: Modest barrier changes give large speed changes, and the net energy change is untouched.

---

Q: [Ch0 / Barriers & Reaction Rate] Contrast how concentration and barrier height each affect a step's rate. Which is more powerful per "unit" change?
A: Rate is linear in concentration (encounters) but exponential in barrier height. Lowering $E_a$ by 5.7 kJ/mol gives ×10, while doubling concentration gives only ×2.
Extra: Rate ∝ (encounters) × $10^{-E_a/(2.303RT)}$.

---

Q: [Ch0 / Barriers & Reaction Rate] Why does the single-barrier rate rule not directly give the speed of a real multistep reaction?
A: It describes one elementary step. A real reaction chains several barriers, and each has its own factor.
Extra: This unit sets aside whether a reaction goes at all, which the free-energy unit takes up.

---

Q: [Ch0 / Entropy & ΔG] Why is a macrostate with more microstates the one you expect to observe?
A: Each microstate is equally accessible, so the macrostate containing overwhelmingly more of them is overwhelmingly more probable.
Extra: $S = k_B\ln W$ counts arrangements of matter and energy. This is probability, not a drive toward disorder.

---

Q: [Ch0 / Entropy & ΔG] Why does heat released by a reaction raise total entropy, and why more so when the surroundings are cold?
A: Released heat adds energy arrangements to the surroundings, raising their count by $-\Delta H/T$. A smaller $T$ makes the same heat count for more.
Extra: This is the $\Delta H$ term of $\Delta G = \Delta H - T\Delta S$, viewed from the surroundings' side.

---

Q: [Ch0 / Entropy & ΔG] Why is $\Delta G < 0$ equivalent to $\Delta S_{\text{total}} > 0$ at constant $T$ and $P$?
A: $\Delta G$ is $-T\Delta S_{\text{total}}$, which folds the surroundings' entropy change into the system's enthalpy term.
Extra: You can judge a system by $\Delta G$ alone, without tracking the surroundings.

---

Q: [Ch0 / Entropy & ΔG] Water freezing is an ordering process, so how can it be spontaneous below 0 °C?
A: Freezing releases heat, which raises the surroundings' entropy by more than the water's entropy falls, so total entropy rises.
Extra: Entropy is a count of arrangements of matter and energy, so "messiness" is the wrong picture.

---

Q: [Ch0 / Entropy & ΔG] A process has $\Delta H = +40$ kJ/mol and $\Delta S = +0.10$ kJ/mol·K. At what temperature does $\Delta G$ change sign, and in which direction?
A: At $T = \Delta H/\Delta S = 400$ K. It is non-spontaneous below this and spontaneous above.
Extra: Higher $T$ enlarges the entropy credit $T\Delta S$ until it beats $\Delta H$.

---

Q: [Ch0 / Entropy & ΔG] A reaction has $\Delta G < 0$ but doesn't visibly proceed. What distinguishes direction from speed here?
A: $\Delta G$ compares start and finish and says only that the reaction is permitted. The barrier between them sets how fast it goes.
Extra: A catalyst lowers the barrier and never changes $\Delta G$.

---

Q: [Ch0 / Equilibrium, K vs Q] At equilibrium, why is "nothing happens" the wrong description?
A: Forward and reverse reactions both continue at equal rates, so there is no net change.
Extra: Dynamic equilibrium means $k_f[A] = k_r[B]$, which gives $K = k_f/k_r$.

---

Q: [Ch0 / Equilibrium, K vs Q] Contrast $K$ and $Q$. Which one depends on the starting amounts?
A: $Q$ uses the concentrations you have right now and depends on the starting amounts. $K$ is the $Q$ value at equilibrium and is fixed by the reaction and temperature.
Extra: The reaction moves until $Q = K$.

---

Q: [Ch0 / Equilibrium, K vs Q] For $Q > K$, which way does the reaction go, and what is the sign of $\Delta G$?
A: Toward reactants, with $\Delta G > 0$ for the forward direction. The reverse rate wins.
Extra: $Q < K$ is the mirror: net forward, $\Delta G < 0$. $\Delta G$ is positive or negative according to whether $Q$ is above or below $K$.

---

Q: [Ch0 / Equilibrium, K vs Q] What exactly is $\Delta G^{\circ\prime}$, and why is it not "the $\Delta G$ in a cell"?
A: It is $\Delta G$ at $Q = 1$ (all species 1 M, pH 7), a reference value. Cell concentrations give a different $Q$ and so a different $\Delta G$.
Extra: $\Delta G^{\circ\prime} = -RT\ln K$ holds the same information as $K$.

---

Q: [Ch0 / Equilibrium, K vs Q] By how much does $\Delta G$ change for each tenfold change in $Q$ at 37 °C, and where does this number come from?
A: About 5.9 kJ/mol per tenfold change, from $RT\ln 10 \approx 8.314 \times 310 \times 2.303$.
Extra: The factor 2.3 comes from $\ln x \approx 2.3\log_{10}x$.

---

Q: [Ch0 / Equilibrium, K vs Q] A reaction $A \rightleftharpoons B$ has $K = 0.01$ ($\Delta G^{\circ\prime} \approx +11.8$ kJ/mol at 37 °C). A cell keeps $[B]/[A] = 10^{-4}$. What is $\Delta G$, and which way does it go?
A: $\Delta G = 5.9 \times \log_{10}(Q/K) = 5.9 \times (-2) \approx -11.8$ kJ/mol, so net forward.
Extra: Holding $Q$ far below $K$ lets a positive-$\Delta G^{\circ\prime}$ reaction run, if product is continually removed.

---

Q: [Ch0 / Equilibrium, K vs Q] Why does a catalyst leave $K$ unchanged?
A: It lowers the barrier for both directions, so $k_f$ and $k_r$ rise by the same factor and $k_f/k_r$ is the same.
Extra: A catalyst changes how fast equilibrium is approached, never where it lies.

---

Q: [Ch0 / Equilibrium, K vs Q] When is using a table value of $\Delta G^{\circ\prime}$ at 37 °C in a cell only approximate?
A: Tabulated values are usually near 25 °C, and real crowded solutions deviate from the ideal concentrations the formula assumes (activities).
Extra: $K$, $Q$ and $\Delta G$ always tell you direction and stopping point, never speed.

---

Q: [Ch0 / Open Systems & Flux] Contrast steady state with equilibrium. How can you tell them apart when a concentration is constant?
A: Steady state has constant level because inflow = outflow with net flux, and $Q \ll K$. Equilibrium has no net flux, $Q = K$ and $\Delta G = 0$.
Extra: Constant concentration alone does not imply equilibrium. Check net flux and compare $Q$ with $K$.

---

Q: [Ch0 / Open Systems & Flux] Two pools carry the same flux but one holds 100× more material. How is that possible?
A: Flux is amount per time and concentration is amount per volume. A pool can pass material through quickly at low level or slowly at high level.
Extra: Level reflects how fast the pool's outflow handles the flux. It is not a measure of the flux itself.

---

Q: [Ch0 / Open Systems & Flux] Why does a steady state on the sloping part of an outflow curve correct itself after a disturbance?
A: If the level rises, outflow rises with it and drains the excess. If it falls, outflow falls and refills it.
Extra: This works only where outflow rises with level. On the plateau it cannot.

---

Q: [Ch0 / Open Systems & Flux] Supply exceeds the ceiling of a one-way stage. Why does the pool before it pile up?
A: At the plateau, outflow cannot rise any further, so the surplus accumulates.
Extra: A bottleneck is the one-way stage with the smallest ceiling when supply exceeds it.

---

Q: [Ch0 / Open Systems & Flux] With $L = JK/(V_{max}-J)$, what is the pool level when flux $J$ is 90% of $V_{max}$, and what does that say about spare capacity?
A: $L = 0.9K/0.1 = 9K$. Little spare capacity means a large pile.
Extra: At $J = V_{max}/2$, $L = K$. As $J \to V_{max}$, the level blows up.

---

Q: [Ch0 / Open Systems & Flux] Speeding up a non-bottleneck stage in a chain of one-way stages does what to total flow, and why?
A: Nothing noticeable. Flow is limited by the stage with the smallest ceiling.
Extra: Only the bottleneck's ceiling matters, until another stage becomes the new limit.

---

Q: [Ch0 / Open Systems & Flux] If a one-way stage is blocked, what happens to the pools after it, and why?
A: They empty. Their own outflows continue while supply from the blocked stage stops.
Extra: Because the stages are one-way, effects spread downstream only.

---

Q: [Ch0 / Open Systems & Flux] Why does a steady state keep $\Delta G < 0$ for a step while a closed flask does not?
A: Continual inflow and removal hold $Q \ll K$. A closed flask drifts to $Q = K$ and $\Delta G = 0$.
Extra: Keeping $Q$ below $K$ is what lets unfavourable-looking reactions proceed in cells.

---

Q: [Ch0 / Open Systems & Flux] When does the "slowest step limits flow" rule fail?
A: For near-equilibrium reversible steps. They merely adjust pool ratios (set by $K$) and do not limit flow.
Extra: The rule needs one-way stages. Piles are also not unlimited in real cells, and regulation is covered later.

---

Q: [Ch0 / pH & pKa] Why does a 2-unit pH drop mean 100× more H⁺, and what is neutral pH at 25 °C?
A: pH is $-\log_{10}[\text{H}^+]$, so each unit is ×10 and 2 units is ×100. Neutral is pH 7 because $K_w = 10^{-14}$.
Extra: "Neutral" depends on temperature because $K_w$ does.

---

Q: [Ch0 / pH & pKa] A carboxylic acid has pKa 4. What is $[\text{A}^-]/[\text{HA}]$ at pH 7, and at pH = pKa?
A: At pH 7 the ratio is $10^{3} = 1000{:}1$ (almost entirely A⁻). At pH = pKa it is 1:1.
Extra: $\text{pH} = \text{pKa} + \log([\text{A}^-]/[\text{HA}])$, so the ratio is $10^{\text{pH}-\text{pKa}}$.

---

Q: [Ch0 / pH & pKa] Why does the surrounding pH fix the ratio $[\text{A}^-]/[\text{HA}]$?
A: pH sets H⁺ availability. The pair shifts until $Q = K_a$, which fixes the ratio.
Extra: This is the Q-versus-K logic from equilibrium, applied to H⁺.

---

Q: [Ch0 / pH & pKa] Why does a buffer's pH change much less than the added H⁺ or OH⁻ would suggest?
A: With both forms plentiful, added H⁺ or OH⁻ is converted from one form to the other, so the ratio changes little. The log compresses that small change further.
Extra: Buffer range is about pKa ± 1, and capacity is limited by total amounts.

---

Q: [Ch0 / pH & pKa] Why is buffering effective only about pKa ± 1?
A: That range keeps the ratio between 1:10 and 10:1, so both forms stay plentiful.
Extra: Outside it, one form is scarce and cannot absorb added acid or base.

---

Q: [Ch0 / pH & pKa] Why can an acid group's charge flip look "gradual" over about ±2 pH units, though one form dominates beyond ±1?
A: The ratio changes tenfold per unit. Dominance (≥10:1) needs a 1-unit gap, but the flip itself is spread out.
Extra: Dominant form needs at least 1 unit gap. Treat "charged" at pH 7 as shorthand, not an absolute.

---

Q: [Ch0 / pH & pKa] Why can you not assume a textbook pKa for a group inside a protein?
A: The local environment shifts it, and neighbouring charges and surroundings change how readily a proton leaves.
Extra: The same shift applies to neighbouring atoms in small molecules (next unit's boundary).

---

Q: [Ch0 / Reading Structures] A skeletal vertex has two single bonds drawn and no label. How many hydrogens does it carry, and why?
A: Two, since an unlabelled vertex is carbon and hidden H = 4 − bonds drawn.
Extra: A carbon with a C=O and one single bond has $4 - 3 = 1$ hidden H, so this is an aldehyde-type carbon.

---

Q: [Ch0 / Reading Structures] What makes a carbonyl (C=O) an amide, a carboxylic acid, or a thioester?
A: What else sits on the carbonyl carbon: N (amide), OH (carboxylic acid), S (thioester).
Extra: Name a C=O by what else is on its carbon.

---

Q: [Ch0 / Reading Structures] Why is a carboxyl group about −1 and an amino group about +1 at pH 7?
A: The carboxyl pKa is well below 7, so it has lost H⁺ (COO⁻). The amino pKa is well above 7, so it has gained H⁺ (NH₃⁺).
Extra: Charge follows pH compared with pKa. Losing H⁺ lowers charge by one.

---

Q: [Ch0 / Reading Structures] Contrast the charge of free phosphate with an attached phosphate (as in a phosphorylated molecule) at pH 7.
A: Free phosphate (second pKa near 7) is a mix of −1 and −2. An attached phosphate is mostly −2.
Extra: pKa values shift with neighbouring atoms, so charges are pH-dependent approximations.

---

Q: [Ch0 / Reading Structures] Contrast an amine and an amide nitrogen at pH 7.
A: The amine is protonated and about +1. The amide (N attached to a C=O) is about 0 and does not carry that charge.
Extra: The neighbouring carbonyl changes the nitrogen's behaviour. Hydroxyl, carbonyl, amide and thioester are all roughly neutral at pH 7.

---

Q: [Ch0 / Reading Structures] Why can't a catalyst make condensation (building a link by removing water) favourable?
A: Water tends to favour hydrolysis (splitting these links), and a catalyst only speeds the approach to the same equilibrium.
Extra: Building links needs coupling to a favourable reaction. This sets up energy-coupling later.

---

Q: [Ch0 / Reading Structures] What can a flat structural drawing hide that matters for biochemistry?
A: Three-dimensional differences. Some distinct sugars look identical without wedge/3-D information.
Extra: This vocabulary is for reading biomolecules, not a full organic chemistry course.

---

Q: [Ch0 / Charge, Voltage, Ions] Contrast voltage and current. Why is "voltage flows" wrong?
A: Voltage is a difference in energy per unit charge ($1\ \text{V} = 1\ \text{J/C}$). Current is the charge actually moving.
Extra: $\Delta G$ sets direction, but a path (such as a channel) is needed for any current.

---

Q: [Ch0 / Charge, Voltage, Ions] A K⁺ ion moves to a region 0.1 V more positive. What is $\Delta G$ per mole, and which sign convention does $\Delta G = zF\Delta\psi$ use?
A: About +9.65 kJ/mol (uphill). $\Delta\psi$ is the final potential minus the starting potential.
Extra: Rule of thumb: 0.1 V ≈ 9.65 kJ/mol per unit charge ($F \approx 96.5$ kJ·V⁻¹·mol⁻¹).

---

Q: [Ch0 / Charge, Voltage, Ions] The same 0.1 V step is taken by Ca²⁺ and by Cl⁻. What are the two $\Delta G$ values?
A: Ca²⁺ ($z = +2$): about +19.3 kJ/mol. Cl⁻ ($z = -1$): about −9.65 kJ/mol.
Extra: $|\Delta G|$ scales with $|z|$, and the sign follows sign($z$) × sign($\Delta\psi$).

---

Q: [Ch0 / Charge, Voltage, Ions] A cation is moved across a membrane from a side with 10× higher concentration to a side 0.1 V more positive. Is the move favourable at 37 °C?
A: No. The concentration term is about −5.9 kJ/mol (downhill) and the electrical term is +9.65. The total is about +3.7 kJ/mol (uphill).
Extra: The total ledger is the sum of a concentration term and an electrical term, both in kJ/mol.

---

Q: [Ch0 / Charge, Voltage, Ions] Why is a 0.1 V membrane potential not negligible, even though 0.1 V is small?
A: It acts across only ~5 nm, giving a field near $2\times10^{7}$ V/m. It is worth ~9.65 kJ/mol per unit charge, comparable to a ~40-fold concentration ratio.
Extra: 9.65 ÷ 5.9 ≈ 1.6 decades ≈ 40-fold.

---

Q: [Ch0 / Charge, Voltage, Ions] Why does a net-neutral particle feel no electrical term across a membrane?
A: The term is $zF\Delta\psi$ and $z = 0$, so there is nothing for the field to push on.
Extra: The electrical term also exists only across the thin barrier where the voltage difference lies, and screening in salty water shortens the reach of fields.

---

Q: [Ch0 / Charge, Voltage, Ions] By Coulomb's law, what happens to the force between two charges if their separation doubles?
A: It falls to a quarter, since $F \propto q_1q_2/r^2$.
Extra: Like charges repel, opposite charges attract. This is why charged groups act mostly at short range.

---

Q: [Ch0 / Redox & Reduction Potential] Why do oxidation and reduction always occur as a pair?
A: Electrons are conserved. Whatever one species loses, another must gain.
Extra: Donor = reducing agent, acceptor = oxidizing agent. The donor is oxidized.

---

Q: [Ch0 / Redox & Reduction Potential] Ethanol → acetaldehyde → acetic acid: is carbon being oxidized or reduced, and how can you tell from the structures?
A: Oxidized. Each step swaps C–H bonds for C–O bonds.
Extra: More C–H means more reduced carbon, and more C–O means more oxidized.

---

Q: [Ch0 / Redox & Reduction Potential] Between two redox pairs, which way do electrons move, and what does a more positive $E^{\circ\prime}$ mean?
A: Toward the pair with the more positive $E^{\circ\prime}$, which holds electrons more tightly.
Extra: The difference in $E^{\circ\prime}$ sets $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$.

---

Q: [Ch0 / Redox & Reduction Potential] NADH ($E^{\circ\prime} \approx -0.32$ V) passes 2 electrons to O₂/H₂O ($+0.82$ V). What is $\Delta G^{\circ\prime}$?
A: $\Delta E^{\circ\prime} = 1.14$ V, so $\Delta G^{\circ\prime} = -2 \times 96.5 \times 1.14 \approx -220$ kJ/mol.
Extra: Electron count $n$ goes into $\Delta G^{\circ\prime}$, never into $E^{\circ\prime}$.

---

Q: [Ch0 / Redox & Reduction Potential] Contrast $E^{\circ\prime}$ and $\Delta G^{\circ\prime}$ for a 2-electron versus a 1-electron transfer with the same pair. What changes?
A: $E^{\circ\prime}$ is unchanged because it is a per-electron property. $\Delta G^{\circ\prime}$ doubles because it scales with $n$.
Extra: A common error is multiplying $E^{\circ\prime}$ by $n$.

---

Q: [Ch0 / Redox & Reduction Potential] If the final electron acceptor is lost, why does upstream oxidation stop?
A: The loaded carrier cannot unload, so empty carrier runs out and the upstream reaction has no acceptor.
Extra: This is an open-system bottleneck. Electron flow needs a continual sink.

---

Q: [Ch0 / Redox & Reduction Potential] Why might a reaction predicted favourable by $E^{\circ\prime}$ run backward in a cell?
A: $E^{\circ\prime}$ and $\Delta G^{\circ\prime}$ describe standard conditions. Real concentration ratios change the actual values and can reverse the direction.
Extra: Neither value says how fast the reaction goes.
