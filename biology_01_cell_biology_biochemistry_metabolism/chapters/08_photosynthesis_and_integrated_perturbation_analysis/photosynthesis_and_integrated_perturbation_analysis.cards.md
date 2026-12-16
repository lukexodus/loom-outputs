---
deck: Learning::biology_01_cell_biology_biochemistry_metabolism
tags: [weave, ch08]
status: draft
---

Q: [Photosynthesis / Energy Overview] Contrast the job of the antenna pigments with the job of the reaction center.
A: Antenna pigments move excitation **energy** to the reaction center. The reaction center moves an **electron** (charge separation).
Extra: Energy transfer is passive hopping between pigments; only the reaction center converts excitation into a redox event.

---

Q: [Photosynthesis / Energy Overview] Label-tracing experiments show the O₂ released in photosynthesis carries the label of H₂¹⁸O, not C¹⁸O₂. Why is this the expected result?
A: O₂ comes from oxidizing water, which is the electron source replacing what the reaction center gives away.
Extra: CO₂'s oxygens end up in sugar and water, not in O₂.

---

Q: [Photosynthesis / Energy Overview] Why does a carbon-reactions bottleneck (for example, low CO₂ or Calvin cycle inhibition) eventually slow O₂ release even though the light reactions are intact?
A: The Calvin cycle stops consuming NADPH, so NADP⁺ runs short, electrons back up at the end of the chain, and flow from water slows.
Extra: The chain needs an oxidized acceptor at its end; no NADP⁺ means no place to put electrons.

---

Q: [Photosynthesis / Light Reactions] Why can PSII pull electrons from water while PSI cannot?
A: PSII's oxidized state P680⁺ is a very strong oxidant (~+1.1 V ground state), enough to drive water oxidation; PSI's special pair is tuned instead to be a very strong reductant when excited (~−1.3 V).
Extra: Each photosystem is optimized at opposite ends of the voltage climb, which is why two boosts in series are needed.

---

Q: [Photosynthesis / Light Reactions] PSI and PSII are sometimes pictured as two parallel, independent electron chains. Why is that wrong in linear flow?
A: They act in series on the same electrons: PSII boosts the electron from water to PQ, and after the downhill b₆f stretch, PSI boosts it again to ferredoxin and NADP⁺.
Extra: One electron needs two photon boosts, which is the origin of the 8 photons per O₂ accounting.

---

Q: [Photosynthesis / Light Reactions] Why does the b₆f complex pump protons?
A: The electron's downhill fall through b₆f releases free energy, which is coupled to moving H⁺ into the lumen.
Extra: Light supplies the electron's energy at the photosystems; b₆f harvests part of it as a proton gradient.

---

Q: [Photosynthesis / Light Reactions] Predict the redox state of the PQ pool when DCMU (blocking PSII's electron donation to PQ) is added, versus when b₆f is blocked.
A: DCMU: PQ pool becomes **oxidized** (no electrons arriving, PSI keeps removing them). b₆f block: PQ pool becomes **reduced** (electrons arrive from PSII but cannot leave).
Extra: A block makes upstream carriers reduced and downstream carriers oxidized; PQ sits upstream of b₆f but downstream of PSII.

---

Q: [Photosynthesis / Light Reactions] Under a b₆f block, what happens to the carriers downstream (plastocyanin, PSI) and to NADPH production?
A: Downstream carriers become oxidized, and NADPH production falls, with flux set by the new bottleneck.
Extra: Cyclic flow can partially rescue ATP, so this prediction assumes linear flow.

---

Q: [Photosynthesis / Proton Gradient] Why is the thylakoid proton-motive force mostly a ΔpH while the mitochondrial one is mostly Δψ, even though total Δp is similar (~190 mV)?
A: Counter-ions (such as Mg²⁺ and Cl⁻) move across the thylakoid membrane and cancel the charge, so the energy sits in ΔpH (up to ~3 units); mitochondrial inner membranes lack this dissipation and keep a large Δψ (~150 mV).
Extra: Δp = Δψ + 59 mV × ΔpH; the two terms are interchangeable energetically.

---

Q: [Photosynthesis / Proton Gradient] Why does the thylakoid ATP synthase need about 4.7 H⁺ per ATP while the mitochondrial one needs about 2.7?
A: The thylakoid synthase has a larger c-ring (more c-subunits), so more protons pass per full rotation, and each rotation makes 3 ATP.
Extra: A larger ring trades efficiency for tolerance of a lower, ΔpH-dominated Δp.

---

Q: [Photosynthesis / Proton Gradient] In the classic dark acid-jump experiment, thylakoids pre-equilibrated at pH 4 and then moved to pH 8 with ADP + Pi make ATP in the dark. What does this show?
A: ATP synthesis requires only a proton gradient (Δp), not light itself.
Extra: Light's role is to generate Δp; the synthase only reads the gradient.

---

Q: [Photosynthesis / Proton Gradient] Which side of the thylakoid membrane does the CF₁ head sit on, and why does that matter?
A: It sits on the **stromal** side, so ATP is made where the Calvin cycle consumes it; protons flow lumen → stroma through CF₀.
Extra: Orientation couples proton exit to ATP release directly into the compartment that needs it.

---

Q: [Photosynthesis / Proton Gradient] Predict what an uncoupler does to lumen pH, ATP synthesis, and electron flow in illuminated thylakoids.
A: Lumen pH rises (gradient dissipated), ATP synthesis falls, and electron flow **increases**.
Extra: With no back-pressure from Δp, the chain runs freely, which is why electron flow and ATP output decouple.

---

Q: [Photosynthesis / Proton Gradient] Contrast the effect of a PSII inhibitor with an uncoupler on O₂ evolution.
A: A PSII inhibitor stops O₂ evolution (no water oxidation), whereas an uncoupler does not stop it and typically speeds electron flow and O₂ release.
Extra: PSII inhibitors cut the supply of electrons and Δp; uncouplers only remove the gradient.

---

Q: [Photosynthesis / Proton Gradient] Why can linear flow alone not match the Calvin cycle's demand, and how does cyclic flow help?
A: Linear flow gives ATP:NADPH ≈ 1.29, below the cycle's 3:2 = 1.5 requirement. Cyclic flow around PSI pumps protons and adds ATP without NADPH, raising the ratio.
Extra: Cyclic flow bypasses PSII, so it makes no O₂ and no NADPH.

---

Q: [Photosynthesis / Calvin Cycle] What are the three phases of the Calvin cycle, and what does each do to carbon?
A: Fix: Rubisco joins CO₂ to RuBP and the product splits into two 3-PGA. Reduce: ATP and NADPH convert 3-PGA to G3P. Regenerate: most G3P is reshuffled into RuBP.
Extra: Only the reduce phase consumes NADPH; fix consumes neither ATP nor NADPH.

---

Q: [Photosynthesis / Calvin Cycle] Why does fixing 3 CO₂ into one net G3P cost 9 ATP and 6 NADPH?
A: Each of 3 CO₂ needs 2 ATP and 2 NADPH to reduce its 3-PGA, and regenerating RuBP costs 1 more ATP per RuBP (3 total): 6 + 3 = 9 ATP, 6 NADPH.
Extra: This counts the cycle only; photorespiration's extra cost and sugar export are excluded.

---

Q: [Photosynthesis / Calvin Cycle] If Rubisco is blocked, what happens to the RuBP and 3-PGA pools? What if ATP and NADPH are cut instead?
A: Rubisco block: RuBP rises, 3-PGA falls. ATP/NADPH cut: 3-PGA rises, RuBP falls.
Extra: A block piles up the substrate just upstream and starves the product downstream.

---

Q: [Photosynthesis / Calvin Cycle] A student says "light directly drives CO₂ fixation." Why is that wrong?
A: Light never acts on CO₂; it makes ATP and NADPH, and the Calvin cycle uses those to reduce fixed carbon.
Extra: In a brief dark period, the cycle continues only until its ATP and NADPH pools run down.

---

Q: [Photosynthesis / Calvin Cycle] Why is the Calvin cycle's reduction step described as glycolysis run backward?
A: 3-PGA is converted to G3P using ATP and NADPH, reversing glycolysis's G3P → 3-PGA step that generated ATP and NADH.
Extra: The same chemistry runs uphill when powered by light-derived carriers.

---

Q: [Photosynthesis / Calvin Cycle] If ATP supply is the scarcer carrier relative to NADPH, what sets sugar output?
A: The scarcest carrier (here ATP) sets throughput; extra NADPH sits unused.
Extra: This is why cyclic flow, which adds ATP only, can raise output when the ratio is short on ATP.

---

Q: [Photosynthesis / Photorespiration] Why does Rubisco's oxygenase activity cause photorespiration rather than being a separate pathway?
A: One active site binds either CO₂ or O₂; the oxygenation reaction (with O₂) is photorespiration's first step.
Extra: Lowering O₂ raises net carbon uptake in C₃ leaves, showing the two reactions compete.

---

Q: [Photosynthesis / Photorespiration] Why does raising temperature increase the fraction of Rubisco events that are oxygenations?
A: Dissolved CO₂ falls relative to O₂ as temperature rises, and Rubisco's specificity S for CO₂ over O₂ also drops, so f_o rises.
Extra: f_o = 1/(1 + S[CO₂]/[O₂]); quantitative use needs a measured S for that species and temperature.

---

Q: [Photosynthesis / Photorespiration] Why does closing stomata on a hot, dry day increase photorespiration even though it protects the plant?
A: CO₂ inside the leaf falls while O₂ holds or rises, raising the O₂:CO₂ ratio at Rubisco.
Extra: Stomatal closure saves water at the cost of carbon.

---

Q: [Photosynthesis / Photorespiration] Why does adding more Rubisco not fix a high oxygenation fraction?
A: More enzyme means more events of both types, but the CO₂:O₂ competition at each active site is unchanged, so the mix stays the same.
Extra: The mix depends on the CO₂:O₂ ratio and S, not on enzyme amount.

---

Q: [Photosynthesis / Photorespiration] How do C₄ and CAM plants reduce oxygenation without changing Rubisco's chemistry?
A: They concentrate CO₂ around Rubisco, C₄ by spatial separation and CAM by temporal separation, raising [CO₂]/[O₂] and lowering f_o.
Extra: The fix is in the delivery of substrate, not in the enzyme.

---

Q: [Photosynthesis / Photorespiration] Using net gain ≈ v_c − 0.5 v_o, what happens to net carbon gain when oxygenation rises with v_c held fixed?
A: Net gain falls, because each oxygenation makes 2PG whose salvage returns only part of its carbon, at an energy cost.
Extra: The 0.5 factor reflects roughly half a carbon lost per oxygenation after salvage.

---

Q: [Photosynthesis / Shared Pools] Contrast "supply-limited" and "demand-limited" states in terms of carrier ratios, ATP:ADP, and Δp.
A: Demand-limited: reduced carriers, high ATP:ADP, high Δp. Supply-limited: oxidized carriers, low ATP:ADP, low Δp.
Extra: Reading the pool ratios tells you which side of the flux is holding things back.

---

Q: [Photosynthesis / Shared Pools] In respiration, why does a sudden rise in ATP demand speed up glycolysis and the citric acid cycle even though neither makes ATP's signal directly?
A: ADP rises, so the synthase runs faster and drains Δp, the chain speeds up and lowers NADH:NAD⁺, and the cycle and glycolysis then accelerate.
Extra: Matter flows downstream; the signal travels upstream through shared pools.

---

Q: [Photosynthesis / Shared Pools] Why does the light-saturation plateau of a photosynthesis curve usually reflect demand rather than light supply?
A: At the plateau, extra photons cannot be used because the Calvin cycle (or CO₂ delivery) cannot consume ATP and NADPH any faster, so carriers stay reduced and Δp high.
Extra: Capacity ceilings such as V_max of Rubisco override added supply.

---

Q: [Photosynthesis / Shared Pools] In the light, water plus photons supply electrons and Δp. What supplies them at night in the same plant cell?
A: Stored sugar, oxidized through glycolysis, the citric acid cycle, and mitochondria.
Extra: The same pool logic applies, but the electron source and the membrane doing the work have swapped.

---

Q: [Photosynthesis / Shared Pools] Why is "the pathways are independent machines" wrong for predicting a block in one pathway?
A: Pathways share carrier and adenylate pools, so a block shifts pool ratios and changes flux in every user of those pools.
Extra: Example: Calvin cycle arrest raises NADPH:NADP⁺, which backs up the light reactions.

---

Q: [Photosynthesis / Perturbation Method] A compound "binds" Rubisco's active site. What is the first question to ask, and what does it predict if the answer is yes?
A: Can more substrate displace it? If yes, it is competitive, and raising CO₂ (or RuBP) relieves inhibition without changing V_max.
Extra: A non-displaceable binder lowers V_max instead.

---

Q: [Photosynthesis / Perturbation Method] A compound makes the thylakoid membrane permeable to H⁺. Which variable do you touch first, and what is the sequence of effects?
A: The proton gradient: lumen pH rises, ATP synthesis falls, electron flow rises initially, and NADPH can still form while ATP is short.
Extra: The synthase was the gradient's user, so it loses its supply first; the chain loses back-pressure.

---

Q: [Photosynthesis / Perturbation Method] A leaf is moved to darkness. Which supply stops first, and what is the time order of the main consequences?
A: Electron supply from water stops immediately; Δp and ATP/NADPH pools drain within seconds; the Calvin cycle runs briefly on stored carriers, then stalls.
Extra: Order by time scale: electron flow, gradient, carrier pools, then carbon flux.

---

Q: [Photosynthesis / Perturbation Method] Why is writing "ATP ↓" an incomplete prediction for a perturbation in a plant cell?
A: ATP lives in several compartments (stroma, cytosol, mitochondria); you must say which pool falls and why.
Extra: A thylakoid uncoupler drops stromal ATP, but mitochondrial ATP can partly compensate.

---

Q: [Photosynthesis / Perturbation Method] Why does a faster pathway not prove more ATP is being made?
A: Speed may come from lost back-pressure (such as an uncoupler dissipating Δp), so electron flow rises while ATP output falls.
Extra: Check the gradient and ATP:ADP, not just flux.

---

Q: [Photosynthesis / Perturbation Method] You meet an unfamiliar inhibitor name. What is the first step of the one-line method that lets you predict its effects?
A: Identify which state variable it changes first (the touched variable), then apply the local rule and propagate.
Extra: Method: inventory, touch, local rule, propagate, time-order, check.

---

Q: [Photosynthesis / Perturbation Method] What does the invariant "no uphill process runs without a large enough energy source" rule out in a proposed prediction?
A: It rules out answers where ATP or NADPH rises while the photon, electron, or Δp supply is cut or insufficient.
Extra: Pair it with carbon, electron, and charge balance as a final check.
