---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Layer printing] Why does projecting through a mask scale to billions of features, when drawing them one by one would not?
A: All the shapes in one field are exposed together, in parallel.
Extra: A whole chip still needs dozens of patterned layers, so this is not a single flash.

---

Q: [Ch3 / Layer cycle] Contrast the two jobs of resist: during exposure and during the following etch or doping step.
A: During exposure it records the light pattern. After development, what remains shields the material beneath.
Extra: This handoff turns a pattern of light into a physical change in the chip.

---

Q: [Ch3 / Overlay] Every line on a layer has the right shape, but the chip is dead. What placement failure could explain this?
A: The layer is shifted relative to another, causing a short, an open or a wrong connection.
Extra: Good shapes are not enough, because connections between layers depend on position.

---

Q: [Ch3 / Overlay] Why can a small overlay error leave a die working but slow?
A: It shrinks the contact area, which raises electrical resistance.
Extra: A larger shift can turn this performance loss into a functional failure.

---

Q: [Ch3 / Overlay correction] Why can a shared offset be corrected more readily than random scatter?
A: The offset is the same predictable shift, so alignment can cancel it. One common correction cannot cancel scatter.
Extra: Sensor noise also limits how well the offset itself can be estimated.

---

Q: [Ch3 / Thermal overlay] Overlay error is near zero at the wafer centre and grows steadily outward. What thermal cause fits?
A: The wafer changed size with temperature between patterning steps.
Extra: Silicon expands about 2.6 parts per million per kelvin, or roughly 39 nm at a 150 mm radius for only 0.1 K.

---

Q: [Ch3 / Diffraction] Why does shrinking a repeating pattern's pitch eventually make its stripes disappear?
A: The diffracted beams spread to wider angles until the lens catches fewer than two.
Extra: Stripes come from interference, which needs at least two beams. For straight-on light, $\sin\theta_1=\lambda/p$.

---

Q: [Ch3 / Diffraction] Straight-on 193 nm light in air hits a 300 nm pitch grating. Can a lens with NA 0.5 image the stripes?
A: No. $\sin\theta_1=193/300\approx0.64$, which exceeds 0.5, so the first-order beams miss the lens.
Extra: This sharp verdict assumes light from exactly one direction.

---

Q: [Ch3 / Tilted light] Why can tilting the illumination allow a finer dense pitch with the same lens?
A: Two beams can enter near opposite edges of the lens, using its full width.
Extra: This lets $k_1$ approach 0.25, compared with 0.5 for straight-on light.

---

Q: [Ch3 / Resolution floor] A plan calls for 28 nm half-pitch dense lines in one water-immersion exposure (193 nm, NA 1.35). Is it possible?
A: No. The floor is $0.25\times193/1.35\approx36$ nm.
Extra: Multiple patterning could change the verdict, since the floor applies to one exposure.

---

Q: [Ch3 / Resolution boundary] Why does the $k_1=0.25$ floor not rule out an isolated line narrower than $0.25\lambda/\text{NA}$?
A: The floor limits the half-pitch of dense repeating patterns, not the width of one isolated line.
Extra: Line width and pitch are different measurements.

---

Q: [Ch3 / Optics versus manufacturing] A feature passes the resolution calculation. What verdict is justified?
A: "Not ruled out by optics", not "ready to manufacture".
Extra: Alignment, randomness, output and cost can each still stop the plan.

---

Q: [Ch3 / Water immersion] How does putting water between lens and wafer allow finer printing?
A: It raises NA, so the optics can use a wider range of diffracted beams.
Extra: $\text{NA}=n\sin\theta$, so it can exceed 1 in water. The price includes wet-process complexity and defect risk.

---

Q: [Ch3 / EUV scaling] EUV's 13.5 nm light is about 14 times shorter than 193 nm. Why is its single-exposure resolution gain only about 3.5 times at equal $k_1$?
A: NA also fell, from 1.35 in water immersion to 0.33.
Extra: Compare $\lambda/\text{NA}$: about 143 nm versus 41 nm.

---

Q: [Ch3 / Multiple patterning] Why can splitting one layer into two exposures beat the one-exposure pitch limit?
A: Each exposure prints a looser pitch, and the process combines them into a denser pattern.
Extra: The first pattern must be preserved by processing, and the added steps bring alignment, cost and yield burdens.

---

Q: [Ch3 / Multiple patterning] In placing the final lines, contrast the main control burden of two separate litho-etch passes with that of a spacer-based method.
A: Separate passes depend on aligning the exposures. Spacer methods depend strongly on controlling film thickness.
Extra: In spacer patterning, a deposited film on a sidewall sets the spacing without a second exposure for those lines.

---

Q: [Ch3 / Depth of focus] Moving from NA 0.33 to 0.55 at the same wavelength, roughly what happens to the focus window?
A: It falls to about 36% of its old value, since $(0.33/0.55)^2=0.36$.
Extra: The $1/\text{NA}^2$ rule is approximate. Resolution improves by only about 1.7 times.

---

Q: [Ch3 / Photon randomness] Feature width and height are both halved at the same dose. What happens to relative photon-count spread?
A: It doubles, because area and photon count $N$ fall to one quarter.
Extra: Spread scales as $1/\sqrt{N}$, so restoring it takes four times the dose.

---

Q: [Ch3 / Stochastic yield] A die has $10^{10}$ spots, each failing independently with probability $10^{-10}$. About what fraction of dies escape all such failures?
A: About 37%, from $e^{-pM}=e^{-1}$.
Extra: Spare circuits can save some dies, and correlated failures break the independence assumption.

---

Q: [Ch3 / Dose tradeoff] Why can raising dose improve yield while reducing scanner output?
A: More photons reduce random count failures, but delivering them takes longer at the same source power.
Extra: Higher dose does not remove every source of chance variation.

---

Q: [Ch3 / Dose and throughput] A pass has 10 s of exposure and 8 s of handling. Dose doubles at the same power. What is the new pass time?
A: 28 s: $2\times10+8$.
Extra: Dose stretches exposing time only, so output falls from 200 to about 129 wafers per hour, not to 100.

---

Q: [Ch3 / Scanner claims] A vendor quotes "200 wafers per hour". Why ask at what dose?
A: A process needing more dose than the quoted test will expose more slowly.
Extra: Field count and uptime must also match before the figure predicts real output.

---

Q: [Ch3 / Compounding losses] Capacity loses 10% to downtime, then 20% of what remains to a higher dose. What fraction is left?
A: 72%, from $0.9\times0.8$.
Extra: Successive percentage losses multiply, so the total loss is 28%, not 30%.

---

Q: [Ch3 / Passes per wafer] A scanner fleet supplies 600,000 passes a month. A process change raises passes per wafer from 15 to 20. What happens to capacity?
A: It drops from 40,000 to 30,000 wafers a month.
Extra: Extra patterning passes consume scanner capacity even when no machine is lost.

---

Q: [Ch3 / Bottleneck] Lithography can handle 40,000 wafers a month and etch 35,000. Why will another scanner not raise line output?
A: Etch is the bottleneck, so output stays capped at 35,000.
Extra: Recheck after any process change, because the bottleneck can move.

---

Q: [Ch3 / Cost per good die] Illustratively, route A costs $10,000 per wafer for 400 good dies; route B costs $12,000 for 500. Which is cheaper per good die?
A: Route B: $24, against $25 for route A.
Extra: Wafer cost alone misses differences in yield and usable output.

---

Q: [Ch3 / Roadmap translation] Why is a node label such as "2 nm" not enough to judge a lithography plan?
A: It is a product name, not a specified printed dimension, volume or date.
Extra: Translate the claim into measurable targets before applying any limit.

---

Q: [Ch3 / Roadmap verdicts] A roadmap gives no overlay measurement. Should alignment be marked pass, fail or unknown?
A: Unknown.
Extra: Missing evidence shows neither success nor failure. Name the measurement that would settle it.

---

Q: [Ch3 / Roadmap fixes] After a proposed fix solves resolution, why recheck alignment, randomness, output and cost?
A: The fix can move the binding constraint to another limit.
Extra: For example, extra patterning passes use more scanner time and add alignment burden.

---

Q: [Ch3 / Evidence ladder] A lab demo prints the target pitch. What does it not yet establish about volume production?
A: That the result can be repeated at the required yield, output and cost.
Extra: The ladder runs from lab demo to trial production to volume production.

---

Q: [Ch3 / Evidence scope] A process is in volume production for one product. Why is that not proof for a tighter layer in a new design?
A: Production evidence covers only the scope that is actually shipping.
Extra: New dimensions, patterns or loads need their own evidence.

---

Q: [Ch3 / Failed check] A roadmap fails the output check. How should the verdict be worded?
A: "Not achievable as planned", not "impossible forever".
Extra: More capacity, fewer passes or a lower validated dose could change the result.
