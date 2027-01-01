---
deck: Learning::materials_manufacturing_industrial_safety
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Material limits] A hook breaks under less than its design load. Why doesn't the break itself prove it was overloaded?
A: A break shows only that the load exceeded what that part could carry that day. Its capacity may have been below what was intended.
Extra: Flaws, damage, repeated loading or harsh surroundings can lower capacity, while overload needs its own evidence.

---

Q: [Ch01 / Warning] What makes a failure "announced" rather than "sudden" in a safety sense?
A: A changing sign appears early enough for someone to act.
Extra: A sign that comes too late to unload the part or get clear gives no usable warning.

---

Q: [Ch01 / Failure reasoning] You have compared the loads on a broken part and looked for a warning. What should you state next?
A: What you still cannot explain.
Extra: Naming the gap keeps a guess from being reported as the cause.

---

Q: [Ch01 / Stress] Two rods carry the same force, but one has twice the cross-sectional area. How do their stresses compare?
A: The thicker rod has half the stress.
Extra: $\sigma = F/A$ spreads the force over area, and doubling a round rod's *diameter* would quarter the stress.

---

Q: [Ch01 / Strain] Two wires each stretch by 2 mm, one 1 m long and one 4 m long. Which has the larger strain?
A: The 1 m wire, with four times the strain.
Extra: $\varepsilon = \Delta L/L_0$ measures fractional change, so starting length matters.

---

Q: [Ch01 / Stiffness] A thick bar and a thin wire are made of the same material. What differs: their elastic modulus or their stretch under the same force and length?
A: Their stretch. The elastic modulus is essentially the same.
Extra: $E$ describes the material, while $\Delta L = FL_0/(AE)$ also depends on the part's shape.

---

Q: [Ch01 / Elastic stretch] A 2 m steel rod with area 100 mm² carries 10 kN in its elastic range. Using $E = 200$ GPa, how much does it stretch?
A: 1 mm.
Extra: $\sigma = 100$ MPa and $\varepsilon = 0.0005$; the formula holds only on the straight part of the curve.

---

Q: [Ch01 / Yield] Why can't $\varepsilon = \sigma/E$ give the total strain of a bar loaded well past yield?
A: The stress-strain graph is no longer straight, and part of the strain is permanent.
Extra: $\sigma/E$ still estimates the elastic part that is recovered on unloading.

---

Q: [Ch01 / Unloading] A steel strip at 3.0% strain and 400 MPa is unloaded. With $E = 200$ GPa, what strain remains?
A: 2.8%.
Extra: It recovers $400/200{,}000 = 0.2\%$ elastically and keeps the rest.

---

Q: [Ch01 / Yield] Why does a metal stay longer after being stretched past yield?
A: Atoms have shifted to new neighbors and do not automatically move back.
Extra: Below yield they keep the same neighbors, so the material springs back.

---

Q: [Ch01 / Strength] How do yield strength and tensile strength differ?
A: Yield strength marks the start of permanent stretch; tensile strength is the peak stress on the original area.
Extra: A ductile metal can have considerable load-carrying rise between the two, so yielding is not breaking.

---

Q: [Ch01 / Necking] Why does a ductile bar begin to neck at the peak of its stress-strain curve?
A: Loss of area from thinning starts to outrun the material's rising resistance.
Extra: Stretch then concentrates in one region until it breaks.

---

Q: [Ch01 / Ductility] A rubber band stretches several times its length and springs back. Why is that stretch not ductility?
A: Ductility is permanent stretch before breaking, and this stretch is recovered.
Extra: A large stretch counts toward ductility only if it stays.

---

Q: [Ch01 / Toughness] Why can a weaker metal absorb more energy before breaking than a stronger one?
A: It may stretch much farther, giving a larger area under its stress-strain curve.
Extra: Strength is the curve's height, while toughness is its area in energy per volume.

---

Q: [Ch01 / Selection] A guard must survive a sudden blow and may dent permanently. Which property matters more than peak strength alone: toughness or stiffness?
A: Toughness.
Extra: A blow delivers energy, but real impact behavior also depends on speed, temperature and notches.

---

Q: [Ch01 / Elastic energy] Two spring materials have the same $E$, but one has twice the yield strength. How much more energy per volume can it store and return?
A: About four times as much.
Extra: The elastic triangle has area $\sigma_y^2/(2E)$, assuming the curve is straight up to yield.

---

Q: [Ch01 / Hardness] Why doesn't a high hardness reading show that a part is hard to break?
A: Hardness measures resistance to surface denting or scratching, not energy absorbed before fracture.
Extra: A very hard quenched steel can still be brittle.

---

Q: [Ch01 / Dislocations] Why can a metal change shape without all the bonds across a plane breaking at once?
A: Dislocations travel through it, shifting only a few bonds at a time.
Extra: This makes slip possible at far lower stress than moving a whole layer together.

---

Q: [Ch01 / Grain boundaries] Why does refining the grain size usually raise a metal's yield strength at ordinary temperatures?
A: It creates more boundaries that obstruct dislocations.
Extra: At very high temperatures, boundaries can instead become weak points.

---

Q: [Ch01 / Brittleness] How does "brittle" differ from "weak"?
A: Brittle means breaking with little or no permanent shape change; weak means failing at a low stress.
Extra: A brittle solid can carry high stress and still give no permanent bend as warning.

---

Q: [Ch01 / Stiffness vs strength] A steel shelf sags too much but springs back fully. Why won't hardening the same steel fix it?
A: Hardening raises yield strength but barely changes $E$.
Extra: Change the shape, span, load or material family to reduce elastic bending.

---

Q: [Ch01 / Work hardening] Why does cold-bending a metal make it stronger in the worked region?
A: Dislocations multiply and tangle, obstructing further slip.
Extra: The usual cost is less remaining ductility.

---

Q: [Ch01 / Quench] Why would quenching a very low-carbon steel fail to make it very hard?
A: It has too little carbon to trap for strong quench hardening.
Extra: The rule for hardening carbon steel does not transfer to all metals.

---

Q: [Ch01 / Tempering] A quenched steel tool is too brittle. What does tempering trade to improve it?
A: Some hardness and strength for more toughness.
Extra: Hotter tempering generally shifts further this way, although some steels have temperature ranges that embrittle them.

---

Q: [Ch01 / Heat damage] Why can welding or harsh grinding weaken a work-hardened or tempered part?
A: The heat can undo the internal obstacles that gave it strength.
Extra: The effect depends on the alloy, the temperature reached and the time spent there.

---

Q: [Ch01 / Glass transition] Why does many a polymer become stiffer and more likely to snap when cooled below $T_g$?
A: Sections of its chains can no longer move and rearrange easily.
Extra: This is a tendency; polycarbonate can remain tough far below its $T_g$.

---

Q: [Ch01 / Loading rate] A plastic clip survives slow flexing but snaps when struck at the same temperature. What polymer effect could explain this?
A: Fast loading leaves chain sections too little time to move, so the polymer acts as if colder.
Extra: Check flaws, aging and impact data before settling on this explanation.

---

Q: [Ch01 / Plasticizers] Why is flexible PVC more bendable than rigid PVC?
A: Softening additives let the chains move more easily.
Extra: These plasticizers lower $T_g$.

---

Q: [Ch01 / Composites] Why is a unidirectional composite much weaker across its fibers than along them?
A: Across them, it can split through the matrix or the fiber-matrix bond without breaking the fibers.
Extra: This direction dependence is called anisotropy.

---

Q: [Ch01 / Composite estimate] Why shouldn't a long-fiber, lengthwise strength estimate be used for a bracket loaded at an angle?
A: The estimate assumes the load runs along long, straight, well-bonded fibers.
Extra: Angled loads bring in matrix and interface failure, so use direction-specific data and testing.
