---
deck: Learning::biology_01_cell_biology_biochemistry_metabolism
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Carriers: Causal] When fuel carbon is oxidized, why does the carrier ratio shift toward the reduced form?
A: The electrons released by the carbon go onto the carrier, converting NAD⁺ to NADH, so the NADH/NAD⁺ ratio rises.
Extra: Carbon oxidation and carrier reduction are two halves of one redox event.

---

Q: [Ch6 / Carriers: Contrast] How does NAD⁺/NADH differ from FAD/FADH₂ in what it carries and how it moves?
A: NAD⁺/NADH is a diffusible two-electron (hydride) shuttle with E°′ about −0.32 V. FAD/FADH₂ carries two electrons and two protons and is usually bound to its enzyme.
Extra: E°′ values and binding behavior are approximate and vary by compartment and enzyme.

---

Q: [Ch6 / Carbon bookkeeping: Transfer] Using C–H = −1, C–O = +1, C–C = 0, is converting a primary alcohol carbon (R–CH₂OH) to an aldehyde carbon (R–CHO) an oxidation or a reduction?
A: Oxidation. The alcohol carbon scores −2 + 1 = −1, and the aldehyde carbon scores −1 + 2 = +1, so the carbon moves up and releases electrons.
Extra: Oxidation states are bookkeeping, not literal charges.

---

Q: [Ch6 / Carriers: Causal] Why does a higher NADH/NAD⁺ ratio push a dehydrogenase in the reducing direction?
A: A higher ratio makes Q larger, which makes ΔG less negative (or more positive), so the reaction is pushed toward reducing the substrate.
Extra: ΔG = ΔG°′ + 5.93 log₁₀Q kJ/mol at 310 K.

---

Q: [Ch6 / Carriers: Transfer] At 310 K, by about how much does ΔG shift when Q rises tenfold?
A: About +5.9 kJ/mol, because log₁₀(10) = 1 and the coefficient is 5.93.
Extra: This is a single-step simplification.

---

Q: [Ch6 / Reversibility: Boundary] Is a step "near-equilibrium" or "one-way" because of its reaction type or its ΔG°′?
A: Neither. It is a ΔG judgment under cell conditions, which includes Q.
Extra: ΔG°′ is a standard-state number, and actual ΔG depends on Q.

---

Q: [Ch6 / Pathway direction: Causal] What carries a pathway's direction: most steps, or a few?
A: A few strongly downhill steps carry the direction, while most steps are level and track their neighbors.
Extra: In the investment phase, steps 1 and 3 fix direction and steps 2, 4, and 5 stay reversible.

---

Q: [Ch6 / Investment phase: Causal] Why does hexokinase's phosphorylation of glucose trap it inside the cell?
A: Phosphorylation adds charge, so the product cannot leak back out through the membrane.
Extra: This is the "trap" step of the investment phase.

---

Q: [Ch6 / Investment phase: Causal] Why does phosphorylating glucose keep the GLUT gradient pointing inward?
A: It lowers the concentration of free glucose inside the cell, so the passive gradient stays inward.
Extra: GLUT itself is passive, and ATP acts through hexokinase's chemistry, not the carrier.

---

Q: [Ch6 / Investment phase: Contrast] What role does ATP play at GLUT versus at hexokinase?
A: GLUT is a passive carrier and uses no ATP. ATP acts only through hexokinase's phosphorylation chemistry.
Extra: Confusing the two leads to the false belief that ATP pumps glucose in.

---

Q: [Ch6 / Investment phase: Causal] Why must glucose-6-phosphate be isomerized before aldolase can cleave it?
A: Isomerization moves the carbonyl to C2, which lets aldolase cut the six-carbon sugar in the middle into two three-carbon pieces.
Extra: The step order comes from chemistry (isomerize before cleaving).

---

Q: [Ch6 / Investment phase: Contrast] Which investment-phase steps fix direction, and which stay reversible?
A: Steps 1 (hexokinase) and 3 (PFK-1) are strongly downhill and fix direction. Steps 2, 4, and 5 are near-equilibrium and stay reversible.
Extra: The judgment is ΔG under cell conditions, not ΔG°′.

---

Q: [Ch6 / Investment phase: Causal] Steps 4 and 5 are uphill under standard conditions, so why do they still proceed in the cell?
A: Removing their products keeps Q below K, so the actual ΔG is favorable.
Extra: ΔG°′ describes standard conditions only, and a downstream pull changes Q.

---

Q: [Ch6 / Investment phase: Transfer] PFK-1 is blocked. Which metabolites pile up and which fall?
A: The metabolite just before PFK-1 (fructose-6-phosphate) piles up, and near-equilibrium neighbors such as glucose-6-phosphate back up with it. Fructose-1,6-bisphosphate and the later intermediates fall.
Extra: The pile-up traces back through near-equilibrium steps to the nearest one-way step.

---

Q: [Ch6 / Payoff phase: Causal] Why does every payoff-phase step count twice per glucose?
A: Splitting and interconverting the six-carbon sugar yields 2 G3P per glucose, so each step downstream runs twice.
Extra: Two P_i captured at step 6 corresponds to the 2 net ATP.

---

Q: [Ch6 / Payoff phase: Causal] What three things happen together in step 6 (GAPDH)?
A: The aldehyde is oxidized, NAD⁺ is reduced to NADH, and inorganic phosphate (P_i) is captured.
Extra: The chain runs aldehyde oxidation → thioester → 1,3-BPG → ATP.

---

Q: [Ch6 / Payoff phase: Causal] Why does the 3-PG → 2-PG → PEP sequence matter for ATP production?
A: It builds PEP, a strong phosphate donor, which can then transfer phosphate to ADP, giving ATP and pyruvate.
Extra: The rearrangements set up the donor; the ATP is made by direct transfer.

---

Q: [Ch6 / Payoff phase: Contrast] Does the ATP made in glycolysis depend on O₂ or on a respiratory chain? What is the mechanism?
A: No. No step of glycolysis uses O₂. ATP is made by substrate-level phosphorylation, where an enzyme moves phosphate directly from a donor to ADP.
Extra: The aerobic route is a separate destination for NADH's electrons.

---

Q: [Ch6 / Payoff phase: Boundary] When is "net 2 ATP per glucose" accurate?
A: When free glucose enters and all carbon completes the normal route.
Extra: Diversions for biosynthesis or side routes lower real yields.

---

Q: [Ch6 / NAD⁺ regeneration: Causal] With plentiful glucose but no NAD⁺ regeneration, why does glycolysis stall?
A: NAD⁺ + NADH is constant, so GAPDH drains the oxidized pool and the dehydrogenase step stalls, even though fuel is not limiting.
Extra: The limit is carrier availability, not fuel.

---

Q: [Ch6 / NAD⁺ regeneration: Causal] Trace the chain from "no regeneration" to "ATP-making steps starve."
A: No regeneration → NADH/NAD⁺ rises → Q for GAPDH rises → ΔG becomes less negative → flux falls → the ATP-making steps downstream are starved.
Extra: Each tenfold rise in NADH/NAD⁺ costs about 5.9 kJ/mol at 37 °C.

---

Q: [Ch6 / Fermentation: Contrast] Does fermentation make ATP, or what does it do?
A: It makes 0 ATP. It regenerates NAD⁺ by putting NADH's electrons onto pyruvate (lactate) or acetaldehyde (ethanol), which lets glycolysis's net 2 ATP continue.
Extra: Fermentation makes ATP-production possible but does not itself make ATP.

---

Q: [Ch6 / Fermentation: Contrast] Is lactate a dead-end waste product?
A: No. LDH is reversible, and lactate is a redox-balancing product that can be reused.
Extra: It stores the electrons taken from NADH.

---

Q: [Ch6 / Fermentation: Transfer] A cell relies on glycolysis for ATP and its LDH is blocked. Predict NADH/NAD⁺, flux, and pyruvate.
A: NAD⁺ is not regenerated, so NADH/NAD⁺ rises, GAPDH's Q rises, and flux falls, with less ATP made. Pyruvate, the metabolite just before the blocked step, accumulates.
Extra: This assumes glycolysis is the main ATP source, and cells with strong mitochondrial supply respond differently.

---

Q: [Ch6 / Flux control: Contrast] Which signals push PFK-1 toward lower flux, and which toward higher flux?
A: ATP and citrate inhibit it. AMP, ADP, and F2,6BP activate it.
Extra: Activators and inhibitors shift flux through the one-way commitment step.

---

Q: [Ch6 / Flux control: Causal] Trace the chain from increased ATP use to increased glycolytic flux.
A: ATP use rises → ATP dips → AMP rises sharply → PFK-1 is activated → flux rises.
Extra: Each level changes by (rate made − rate used).

---

Q: [Ch6 / Flux control: Contrast] When ATP demand rises, which of these changes: ATP per glucose, ATP per second, or ATP concentration?
A: ATP per second (flux) rises. ATP concentration only dips, then feedback restores it. ATP per glucose is unchanged.
Extra: Yield, rate, and level are three different quantities and must be kept apart.

---

Q: [Ch6 / Flux control: Transfer] F2,6BP activates PFK-1. Predict its substrate, its product, and the flux.
A: Fructose-6-phosphate (substrate) falls, fructose-1,6-bisphosphate (product) rises, and flux rises.
Extra: This is the "activate step k" crossover and describes the early response, before compensation.

---

Q: [Ch6 / Flux control: Boundary] What does the crossover rule ("before the hit ↑, after it ↓") describe, and when does it not apply?
A: It describes the early response to a block, before feedback and compensation. A weak inhibitor on a step with spare capacity may barely change flux.
Extra: The last step of the prediction routine is to ask how feedback changes the picture.

---

Q: [Ch6 / Flux control: Boundary] Is "the rate-limiting enzyme" a law of glycolysis?
A: No. It is a shortcut. Control is shared among steps and depends on conditions.
Extra: This is why the prediction routine traces effects step by step instead of assuming one controlling enzyme.
