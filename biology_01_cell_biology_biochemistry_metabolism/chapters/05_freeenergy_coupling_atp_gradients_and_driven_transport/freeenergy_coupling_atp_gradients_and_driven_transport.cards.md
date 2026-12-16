---
deck: Learning::biology_01_cell_biology_biochemistry_metabolism
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / ATP reservoir] Why is ΔG of ATP hydrolysis in a cell (−50 to −60 kJ/mol) much more negative than ΔG°′ (about −30 kJ/mol)?
A: Continuous regeneration keeps Q = [ADP][Pi]/[ATP] far below what it would be under standard conditions, and therefore very far below K.
Extra: ΔG = RT ln(Q/K), so the usable free energy depends on distance from equilibrium.

---

Q: [Ch05 / ATP hydrolysis] Why is "breaking the phosphate bond releases energy" wrong?
A: Breaking a bond costs energy. The favorability belongs to the whole reaction, including the stability of its products and its distance from equilibrium.
Extra: Stabilized products raise K, while the cell's low Q supplies additional negative ΔG.

---

Q: [Ch05 / ATP kinetics] Hydrolysis of ATP is strongly favorable, so why does ATP persist in water long enough to be useful?
A: A high activation barrier makes uncatalyzed hydrolysis slow.
Extra: ΔG sets direction, while enzymes control which favorable reactions happen quickly.

---

Q: [Ch05 / ATP reaction quotient] At 37 °C, Q for ATP hydrolysis rises 100-fold. How does ΔG change?
A: It rises by about 11.9 kJ/mol, becoming less negative.
Extra: Each 10-fold change in Q changes ΔG by 5.9 kJ/mol.

---

Q: [Ch05 / ATP calculation boundary] What error results from entering ADP, Pi and ATP in mM instead of M when calculating Q?
A: Q is 1000 times too large, so ΔG at 37 °C comes out about 17.8 kJ/mol less negative than it should.
Extra: Q has one more concentration term above than below, so the unit factor does not cancel.

---

Q: [Ch05 / ATP turnover] A cell has a 3 mM ATP pool and consumes 1 mM per second. What does this imply if regeneration stops?
A: The pool turns over in about 3 seconds, so ATP cannot sustain consumption for long.
Extra: τ = pool/flux is a timescale; actual depletion need not stay linear as ATP falls.

---

Q: [Ch05 / Energy coupling] Glucose + Pi → G6P has ΔG°′ = +13.8 kJ/mol, and ATP hydrolysis has −30.5. What is ΔG°′ for glucose + ATP → G6P + ADP?
A: −16.7 kJ/mol.
Extra: ΔG is a state function, so reaction values add after shared species cancel.

---

Q: [Ch05 / Coupling vs proximity] ATP is hydrolyzed by water right beside glucose. Why does this not drive G6P formation?
A: No shared intermediate or mechanism links the two reactions, so hydrolysis releases its free energy as heat.
Extra: In hexokinase, ATP's phosphoryl group goes to glucose instead of to water.

---

Q: [Ch05 / Coupling boundary] A proposed coupled reaction has a negative summed ΔG. What must still exist for it to proceed usefully?
A: A catalytic mechanism that links the steps at an adequate rate.
Extra: Thermodynamic permission establishes neither coupling nor speed.

---

Q: [Ch05 / ATP stoichiometry] A process costs +70 kJ/mol under cellular conditions. With ATP supplying 50 to 60 kJ/mol, what is the minimum whole number of ATP per event?
A: Two.
Extra: The summed ΔG must be negative; n ATP can pay at most about n × |ΔG_ATP|.

---

Q: [Ch05 / Electrochemical equilibrium] Why can net diffusion of an ion across a selective membrane stop while its concentrations remain unequal?
A: Charge movement creates a voltage whose electrical push cancels the concentration term.
Extra: At this point ΔG = 0, although ions continue crossing equally in both directions.

---

Q: [Ch05 / Nernst, anion] At 37 °C, Cl⁻ is 110 mM outside and 10 mM inside. What is E_Cl?
A: About −64 mV.
Extra: z = −1 reverses the sign of 61.5 mV × log₁₀([out]/[in]).

---

Q: [Ch05 / Driving force] E_K = −95 mV and V_m = −70 mV. Which way is net K⁺ movement through an open channel?
A: Outward.
Extra: ΔG_in = zF(V_m − E_K) is positive, so inward movement is uphill.

---

Q: [Ch05 / Electrochemical boundary] E_K = −95 mV and V_m is held at −110 mV. Can K⁺ enter through a channel despite being more concentrated inside?
A: Yes. The inward electrical pull exceeds the outward concentration push.
Extra: Channels permit downhill movement on the combined electrochemical gradient.

---

Q: [Ch05 / V_m vs E_X] With ion concentrations and temperature fixed, V_m changes. What changes: E_X, the driving force, or both?
A: Only the driving force, V_m − E_X.
Extra: E_X is set by z, temperature and the concentration ratio, not by the present membrane voltage.

---

Q: [Ch05 / Na⁺/K⁺-ATPase] How does phosphorylation of the pump's aspartate make uphill Na⁺ export possible?
A: It drives the shift to E2-P, which faces outward and has low Na⁺ affinity.
Extra: Coordinated changes in orientation and affinity let Na⁺ be released into a high-Na⁺ solution.

---

Q: [Ch05 / Na⁺/K⁺-ATPase reset] What does K⁺ binding to E2-P trigger?
A: Dephosphorylation, which allows the return to E1 and release of K⁺ inside.
Extra: Cargo binding gates the chemical step, which keeps ATP use linked to transport.

---

Q: [Ch05 / Pump vs channel] Why must a pump avoid being open to both sides at once?
A: An open path would let ions run downhill and dissipate the gradient the pump is building.
Extra: Alternating access is what allows energy input to produce directional uphill transport.

---

Q: [Ch05 / Pump energetics] One Na⁺/K⁺ pump cycle costs about +44 kJ/mol. Why does using ATP's ΔG°′ of −30 kJ/mol give the wrong verdict for a cell?
A: Cellular ATP hydrolysis supplies about −50 to −60 kJ/mol, enough to make the summed ΔG negative.
Extra: Feasibility in a cell requires actual ΔG values, not standard-state ones.

---

Q: [Ch05 / Pump stall] A pump cycle costs +44 kJ/mol. Q rises 100-fold and ATP's ΔG changes from −55 to about −43 kJ/mol. What happens thermodynamically?
A: Forward pumping becomes slightly uphill (about +1 kJ/mol), so it stalls with a tendency to reverse.
Extra: This assumes the ion gradients and voltage have not yet changed.

---

Q: [Ch05 / Equilibrium vs steady state] Both can show a constant membrane voltage. What distinguishes a pump–leak steady state from equilibrium?
A: The steady state has ongoing nonzero leaks that the pump cancels at an energy cost.
Extra: An ion at equilibrium has V_m = E_X and needs no energy to stay there.

---

Q: [Ch05 / Membrane potential] Outside K⁺ rises from 4 to 8 mM, with 140 mM inside. What happens to a K⁺-permeable resting cell at 37 °C?
A: It depolarizes as E_K shifts from about −95 to −76 mV.
Extra: V_m usually shifts less than E_K because other ion conductances also help set it.

---

Q: [Ch05 / Pump blockade] Why does blocking the Na⁺/K⁺ pump cause only a small immediate change in V_m?
A: The large ion gradients still exist; blocking removes only the pump's small direct current at first.
Extra: Larger depolarization follows slowly as leaks run the gradients down.

---

Q: [Ch05 / Pump and cell volume] Why can prolonged pump blockade make an animal cell swell?
A: NaCl accumulates inside and water follows it.
Extra: The pump normally offsets the inward Na⁺ leak that would otherwise add to the cell's trapped solutes.

---

Q: [Ch05 / Secondary active transport] Why can a Na⁺–glucose symporter fail after the Na⁺/K⁺ pump is blocked, even though the symporter uses no ATP?
A: The stored Na⁺ gradient decays, lowering the maximum glucose ratio it can sustain.
Extra: Glucose may move out if its own gradient exceeds the remaining Na⁺ driving force.

---

Q: [Ch05 / Cotransport stoichiometry] One Na⁺ can sustain a 100-fold solute ratio. What is the ideal ceiling with two Na⁺ per solute under the same conditions?
A: 10,000-fold.
Extra: Free energies add, so concentration ratios multiply: 100².

---

Q: [Ch05 / Transport ceiling] Why might a real cotransporter accumulate less solute than its stoichiometric maximum?
A: Slip or leak pathways dissipate part of the gradient's energy.
Extra: The stall equation gives the ideal tightly coupled limit, not a guaranteed result.

---

Q: [Ch05 / Electrogenic vs electroneutral] Why does depolarization directly weaken a 2Na⁺–glucose symporter's driving force but not that of a 1Na⁺/1H⁺ exchanger?
A: The symporter moves net charge; the exchanger's equal opposite charge movements cancel the voltage term.
Extra: Voltage may still affect kinetics or ion gradients indirectly.

---

Q: [Ch05 / Proton-motive force] At 25 °C, Δψ = ψ_in − ψ_out = −150 mV and ΔpH = pH_in − pH_out = +0.5. What is Δp?
A: About −180 mV.
Extra: Δp ≈ Δψ − 59 mV × ΔpH; under this convention, negative favors H⁺ entry.

---

Q: [Ch05 / PMF boundary] Can protons still have an inward driving force if Δψ = 0?
A: Yes, if pH inside is higher than outside.
Extra: A concentration difference alone contributes to Δp; voltage and ΔpH are signed, additive terms.
