---
deck: Learning::biology_01_cell_biology_biochemistry_metabolism
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Random Walk] If no particle is pushed toward the dilute side, why is there net diffusion down a concentration gradient?
A: The crowded side has more particles taking unbiased steps, so more cross from it than return.
Extra: Net flux is a population imbalance and needs no directed force on any particle.

---

Q: [Ch3 / Diffusion Equilibrium] Concentrations on two sides are equal and net flux is zero. What are individual particles doing?
A: They are still moving and crossing, with equal average traffic in both directions.
Extra: Zero net flux is dynamic equilibrium, and small particle counts visibly fluctuate around it.

---

Q: [Ch3 / Diffusion Time] A molecule typically takes 0.5 ms to diffuse 1 µm. About how long does 10 µm take under the same conditions?
A: About 50 ms.
Extra: $t \approx L^2/(2D)$ in one dimension, so 10× the distance costs 100× the time.

---

Q: [Ch3 / Fick's Law] What does the minus sign in $J = -D(\Delta c/\Delta x)$ tell you physically?
A: Net flux points down the gradient, opposite to the direction in which concentration increases.
Extra: This form assumes dilute, uncharged solutes, an unobstructed medium and no bulk flow.

---

Q: [Ch3 / Osmosis] Why does water move net toward the side with more dissolved particles across a selective membrane?
A: That side has the lower effective water concentration, so fewer water molecules leave it than enter it.
Extra: This particle-level picture is an idealization, and pressure from a wall can oppose or stop the net flow.

---

Q: [Ch3 / Osmolarity] Ideally, which has the higher osmolarity: 100 mM CaCl₂ or 250 mM glucose?
A: 100 mM CaCl₂, at about 300 mOsm versus 250 mOsm.
Extra: Osmolarity is $\sum i \times c$, and ideal dissociation becomes less accurate at higher concentrations.

---

Q: [Ch3 / Osmolarity vs Tonicity] Why can a solution that is isosmotic with a red blood cell still be hypotonic?
A: Its solute can cross the membrane, so it does not provide a lasting opposing concentration outside.
Extra: Isosmotic urea enters the cell, water follows, and the cell bursts.

---

Q: [Ch3 / Tonicity Transfer] A cell with 300 mOsm of impermeant solute enters a solution of 300 mOsm impermeant solute plus 300 mM urea. What is its final volume relative to the start?
A: Unchanged.
Extra: It may shrink transiently, but urea equilibrates and cancels from the final water balance.

---

Q: [Ch3 / Pumps and Cell Volume] Why does an animal cell swell when its Na⁺ pumps stop?
A: Leaking Na⁺ is no longer expelled, so it stops acting as an impermeant outside solute and water follows the cell's trapped contents inward.
Extra: The pump uses energy to control solute distribution, while water itself still moves passively.

---

Q: [Ch3 / Channel vs Carrier] What structural behavior separates a carrier from an open channel?
A: A carrier exposes its binding site to one side at a time, while an open channel provides a continuous pore.
Extra: Alternating access requires a conformational cycle for transport, which generally makes carriers much slower than channels.

---

Q: [Ch3 / Channel Selectivity] Why can a K⁺ channel reject Na⁺ even though Na⁺ is smaller?
A: The filter cannot surround dehydrated Na⁺ closely enough to repay the energy cost of removing its water.
Extra: Selectivity depends on the energy exchange between water and filter contacts, not just on whether an ion fits through.

---

Q: [Ch3 / Carrier Direction] A glucose uniporter faces a higher free glucose concentration inside than outside. Which way is net transport?
A: Outward.
Extra: Every step of the carrier cycle is reversible, and the gradient sets the net direction.

---

Q: [Ch3 / Facilitated Diffusion] Why does adding more uniporters not change the equilibrium concentration ratio of an uncharged solute?
A: They speed movement in both directions without supplying energy, so equilibrium is only reached sooner.
Extra: For ions, equilibrium depends on the electrochemical gradient, so membrane voltage also matters.

---

Q: [Ch3 / Blocked Transport] A blocker stops a carrier while the solute gradient remains. What happens to $\Delta G$ for moving that solute across?
A: It is unchanged.
Extra: The blocker removes a route and changes the rate, not the energy difference between the two sides.

---

Q: [Ch3 / Glucose Trapping] How can continued uptake through a passive glucose uniporter build up a large internal store of glucose-derived molecules?
A: Phosphorylating incoming glucose keeps free internal glucose low, preserving the inward gradient.
Extra: The uniporter does not concentrate free glucose; ATP-dependent phosphorylation converts it into a form the carrier does not transport.

---

Q: [Ch3 / Linear vs Saturable] In initial-influx data, what behavior of $J/C$ distinguishes simple linear transport from a one-site carrier?
A: $J/C$ stays constant for linear transport but falls as $C$ rises for a carrier.
Extra: A narrow range far below $K_t$ can make carrier transport look linear.

---

Q: [Ch3 / Saturation] Why does carrier flux plateau at high solute concentration even though the gradient keeps increasing?
A: Nearly all carriers are busy, so their conformational cycle rate limits transport.
Extra: Saturation is a limit of carrier capacity, not the arrival of equilibrium.

---

Q: [Ch3 / Kt Transfer] A carrier has $K_t = 2$ mM. What external concentration gives 75% of $J_{max}$?
A: 6 mM.
Extra: $J/J_{max} = C/(K_t + C)$, so 75% occurs at $3K_t$.

---

Q: [Ch3 / Low-Concentration Flux] A carrier has $J_{max} = 100$ units and $K_t = 5$ mM. Approximately what is its flux at 0.05 mM?
A: About 1 unit.
Extra: When $C \ll K_t$, $J \approx (J_{max}/K_t)C$.

---

Q: [Ch3 / Carrier Number] If half the carriers are removed and the rest behave normally, how do $J_{max}$ and $K_t$ change?
A: $J_{max}$ halves and $K_t$ stays the same.
Extra: Carrier number sets total capacity, not the concentration needed to reach half of that capacity.

---

Q: [Ch3 / Competition] Why can a high substrate concentration overcome the effect of a competitive inhibitor on a carrier?
A: Substrate wins a larger share of the binding opportunities as its concentration rises relative to the competitor's.
Extra: In the simple competitive model, apparent $K_t$ rises while $J_{max}$ is unchanged.

---

Q: [Ch3 / Competitor vs Carrier Loss] Transport is reduced at low substrate concentration but nearly normal at very high concentration. Is competition or carrier loss more likely?
A: Competition.
Extra: Carrier loss lowers $J_{max}$, so added substrate cannot restore the original plateau.

---

Q: [Ch3 / Mixed Transport] Influx first curves, then keeps rising along a nearly straight line at high concentration. What simple model explains this?
A: A saturable carrier operating alongside a linear diffusion pathway.
Extra: $J = J_{max}C/(K_t + C) + PC$, although multiple carriers with different affinities can also complicate the curve.

---

Q: [Ch3 / Kt vs Kd] Why should a measured transport $K_t$ not automatically be called the binding $K_d$?
A: $K_t$ comes from flux through the whole transport cycle, whereas $K_d$ describes binding equilibrium alone.
Extra: The two can differ because translocation and release rates can influence $K_t$.
