---
deck: Learning::materials_manufacturing_industrial_safety
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Reading the Break] Why does a ductile fracture absorb more energy than a brittle one?

A: Atoms slip and the metal flows before separating, and that deformation takes energy.

Extra: With little slip, bonds separate with little flow, so little energy is absorbed.

---

Q: [Ch2 / Reading the Break] A broken bar has a clear neck but some glinting patches. Which should you read first, the neck or the glint?

A: [Inference] The neck, because shape comes first and points to substantial ductile deformation.

Extra: Shine can mislead, and a single break can be mixed.

---

Q: [Ch2 / Fracture Origin] Chevrons cross a fracture face. Which way do you trace them to find the origin?

A: Backwards, toward the tips of the Vs.

Extra: The crack spreads from its starting place and leaves marks that point back to it.

---

Q: [Ch2 / Limits of Fractography] A fracture face is clearly brittle. Why can't you yet state the root cause?

A: The face shows how the part broke, not by itself what load or underlying fault caused it.

Extra: [Inference] Service history, loading and material evidence are needed to go further.

---

Q: [Ch2 / Stress Concentration] Why can a small hole raise stress far more than the lost material suggests?

A: Force has to detour around the hole and crowds beside it.

Extra: The result is a high local peak, not only a higher average stress.

---

Q: [Ch2 / $K_t$] A plate has an average stress of 80 MPa and $K_t = 3$ at a hole. What is the peak stress, assuming it stays elastic?

A: [Inference] $3 \times 80 = 240$ MPa.

Extra: $K_t$ is peak stress divided by average stress, so check which average area it is defined on.

---

Q: [Ch2 / Notch Sharpness] Why does enlarging the radius of an inside corner lower the peak stress?

A: The force path turns more gently, so it crowds less.

Extra: Notch severity depends on depth compared with tip radius, $a/\rho$.

---

Q: [Ch2 / Notch Behaviour] When a notch peak exceeds a material's limit, what does yielding change?

A: Local yielding spreads the load, whereas without yielding a crack can start at the peak.

Extra: [Inference] This relief does not guarantee the part is safe under every kind of loading.

---

Q: [Ch2 / Strength vs Toughness] A notched part is changed to a stronger but much less tough steel. Why might it become less safe?

A: [Inference] It may lose the ability to yield at the notch and resist a crack, outweighing the added strength.

Extra: Stronger does not mean tougher.

---

Q: [Ch2 / Design Requirements] A part passed every dimensional check but failed at a sharp inside corner whose radius was never specified. What was the gap?

A: [Inference] The drawing lacked a corner-radius requirement, so inspection had nothing to check it against.

Extra: Passing all checks shows only that the written requirements were met.

---

Q: [Ch2 / Energy Bookkeeping] Why is there a crack size beyond which growth can sustain itself?

A: Released elastic energy scales as $\sigma^2a^2$ while the cost scales as $a$, so eventually the next step pays for itself.

Extra: That turning point is the critical crack size, $a_c$.

---

Q: [Ch2 / $K_t$ vs $K_{Ic}$] How do the roles of $K_t$ and $K_{Ic}$ differ?

A: $K_t$ says how much a feature raises local stress, while $K_{Ic}$ is the crack loading at which a sharp crack runs.

Extra: [Inference] $K_t$ is a dimensionless ratio, whereas $K_{Ic}$ is a material property with units such as MPa√m.

---

Q: [Ch2 / Critical Crack] With toughness and $Y$ unchanged, what happens to $a_c$ if stress doubles?

A: [Inference] It falls to one quarter.

Extra: $a_c = \frac{1}{\pi}\left(\frac{K_{Ic}}{Y\sigma}\right)^2$, an inverse-square dependence on stress.

---

Q: [Ch2 / Crack Size Scaling] A part with a 4 mm crack fails at 200 MPa. At what stress would it fail with a 16 mm crack, taking the same material and $Y$?

A: [Inference] 100 MPa, because four times the crack length halves the failure stress.

Extra: $\sigma_f\sqrt{a}$ stays roughly constant only while the mostly elastic assumption and geometry factor hold.

---

Q: [Ch2 / Thickness Boundary] Why is it risky to use thin-sheet cracking data for a thick part?

A: Thin sheet often resists cracking more, so its data can overstate the thick part's resistance.

Extra: $K_{Ic}$ is the thick-section value, and test data must match the part.

---

Q: [Ch2 / Yield vs Fracture] In which case might a cracked part yield before the crack runs?

A: [Inference] When the crack is very small or the material is very tough.

Extra: The simple elastic fracture calculation assumes only a small yielded zone at the crack tip.

---

Q: [Ch2 / Transition Temperature] Why can cooling make a structural steel fracture in a brittle way?

A: Slip needs a higher stress when cold, so cleavage wins more easily.

Extra: This applies to steels with a ductile-to-brittle transition, not automatically to every metal.

---

Q: [Ch2 / Cold Service] Cooling halves a steel's $K_c$. At the same stress and $Y$, what happens to the critical crack size?

A: [Inference] It falls to one quarter.

Extra: $a_c \propto K_c^2$, so a flaw tolerated when warm may be critical when cold.

---

Q: [Ch2 / Charpy vs $K_{Ic}$] How does a Charpy result differ from $K_{Ic}$?

A: Charpy gives energy absorbed by a struck notched bar, while $K_{Ic}$ gives the loading at which a sharp crack runs.

Extra: [Inference] A Charpy energy cannot be put directly into the critical-crack equation in place of $K_{Ic}$.

---

Q: [Ch2 / Material Qualification] A steel is tough at room temperature but will serve in freezing seas. What test condition should you ask for?

A: [Inference] Toughness data at or below the lowest expected service temperature.

Extra: "Tough when warm" does not establish "tough in service."

---

Q: [Ch2 / Welded vs Riveted Hulls] Why can a crack travel farther in a welded hull than in a riveted one?

A: Welding makes a continuous metal path, while a riveted plate edge tends to interrupt the crack.

Extra: Welding alone did not sink the ships; consider toughness, temperature, flaws and stress too.
