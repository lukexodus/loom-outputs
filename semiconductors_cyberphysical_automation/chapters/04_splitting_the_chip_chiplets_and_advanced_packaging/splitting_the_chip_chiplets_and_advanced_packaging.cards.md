---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Die yield] Why does a smaller die have higher yield per die on the same process?
A: It is a smaller target, so it is less likely to contain a fatal defect.
Extra: This is yield per die, not yield of the assembled package.

---

Q: [Ch4 / Known good die] Why can splitting a chip into tested chiplets use less silicon per working product?
A: A defective chiplet is thrown away alone, before it can ruin the other silicon.
Extra: A "known good die" has passed testing before being joined. Test escapes and failed joins still cause losses.

---

Q: [Ch4 / Testing boundary] A large die is split into four chiplets that are assembled without testing. What happens to the yield advantage?
A: It disappears, because one bad chiplet still spoils the whole package.
Extra: With independent random defects, four untested quarters are no better than one die, even before link area and join losses.

---

Q: [Ch4 / Split penalty] A small die already yields very well. Why might splitting it raise its cost?
A: There is little defect waste to recover, while link circuits, testing and assembly all add cost.
Extra: Chiplets are cheaper only when the gains exceed the added costs.

---

Q: [Ch4 / Reticle limit] With a 26 mm × 33 mm exposure field, can a 20 mm × 40 mm die be printed in one exposure?
A: No. Its 40 mm side is too long, even though its area (800 mm²) is below 858 mm².
Extra: Check both sides as well as area. A larger design needs splitting or a specialized technique.

---

Q: [Ch4 / Substrate vs interposer] What does a silicon interposer provide that the substrate underneath does not?
A: Much finer wiring between the dies.
Extra: The interposer sits between the dies and the substrate.

---

Q: [Ch4 / 2.5D vs 3D] What is the key geometric difference between 2.5D and 3D packaging?
A: 2.5D places dies side by side; 3D stacks them on top of each other.
Extra: Stacking shortens links but puts more heat under each mm² of cooler area.

---

Q: [Ch4 / Connection pitch] Connection pitch in an area array shrinks from 40 µm to 10 µm. By what factor can connection density rise?
A: 16 times.
Extra: Density scales with 1/pitch² over an area. A single row along an edge would gain only 4 times.

---

Q: [Ch4 / Choosing 3D] Someone says "3D is better." What thermal question should you ask first?
A: Which die is hot, and where is it relative to the cooler?
Extra: Shorter links do not help a design that cannot remove its heat.

---

Q: [Ch4 / Latency vs bandwidth] A program makes a million small memory reads, each needing the previous result. Why does doubling bandwidth barely help?
A: The reads are limited by latency, since each must wait for the one before it.
Extra: At 100 ns per step, the waiting alone is 0.1 s.

---

Q: [Ch4 / Memory wall] A job takes 2 s to move its data and 0.5 s to compute, fully overlapped. What does a twice-as-fast processor do to run time?
A: Almost nothing: it stays about 2 s.
Extra: With overlap, run time ≈ the larger time. Without overlap, add them (2.5 s falls to 2.25 s).

---

Q: [Ch4 / Wire energy] Why does moving a bit over a longer electrical wire usually cost more energy?
A: The longer wire has more capacitance to charge and discharge.
Extra: This is why short, dense in-package links can lower the toll on each bit.

---

Q: [Ch4 / Link power] A die-to-die link carries 2 TB/s at 0.5 pJ per bit. How much power does the traffic use?
A: 8 W.
Extra: 16 × 10¹² bit/s × 0.5 × 10⁻¹² J/bit. Convert bytes to bits first.

---

Q: [Ch4 / Heat path] A cooler (0.2 °C/W) sits on a two-die stack with a 0.1 °C/W bond between the dies. Air is 30 °C, and the 80 W die is farthest from the cooler, below a 20 W die. How hot is the 80 W die?
A: 58 °C.
Extra: All 100 W crosses the cooler (+20 °C), but only 80 W crosses the bond (+8 °C). Other layers and sideways heat flow are ignored.

---

Q: [Ch4 / Die order] Why does placing the hungrier die nearer the cooler lower the stack's peak temperature?
A: Less heat has to cross the bond between the dies.
Extra: The total heat through the cooler is unchanged.

---

Q: [Ch4 / Assembly yield] Eight chiplets each have a 0.99 chance of being good and a 0.99 chance of joining successfully. What is the approximate package yield?
A: About 85%.
Extra: (0.99 × 0.99)⁸. Small losses compound with chiplet count.

---

Q: [Ch4 / Independence boundary] Why can a warped base make the estimate (q × j)ⁿ misleading?
A: It can make several joins fail together, so failures are no longer independent.
Extra: q = chance a die is good, j = chance its join succeeds. A faulty bonder can also correlate failures.

---

Q: [Ch4 / Waste vs business case] One design puts less silicon into each working package. Why does that not prove it is the better business choice?
A: It measures silicon waste only, not total cost or whether the product brief is met.
Extra: Testing, assembly, links and one-time costs can outweigh the silicon saved.

---

Q: [Ch4 / Packaged cost] One package attempt uses USD 90 of parts and work, package yield is 90%, and USD 20M of one-time cost is spread over 1M good units. What is the total cost per unit?
A: USD 120.
Extra: 90 / 0.9 + 20. Failed attempts are paid for by the good ones.

---

Q: [Ch4 / Chiplet reuse] How can reusing one chiplet design make a product line cheaper even if each part costs slightly more?
A: Several products share the design bill, and that saving can exceed the extra cost per part.
Extra: Compare both over the expected volumes.

---

Q: [Ch4 / Scarcest input] You have 8,000 compute dies (2 per package), 18,000 memory stacks (6 per package) and 3,500 substrates (1 per package). Package yield is 90%. How many good packages can you ship?
A: 2,700.
Extra: The inputs support 4,000, 3,000 and 3,500 attempts, so memory binds: 3,000 × 0.9.

---

Q: [Ch4 / Moving bottleneck] Memory limits a product to 3,000 package attempts and substrates to 3,500. Memory supply rises 50%. What limits shipments now?
A: Substrates, at 3,500 attempts.
Extra: Relieving one constraint exposes the next, so output rises only about 17%, not 50%.

---

Q: [Ch4 / Supply claims] Why can adding leading-edge wafer capacity fail to increase packaged-chip shipments?
A: Another input or step, such as memory, packaging, substrates or test, may be the binding constraint.
Extra: Demand can also be the limit.

---

Q: [Ch4 / Product brief] When comparing package options, why check the must-have requirements before scoring them?
A: A high score cannot make up for failing a requirement.
Extra: Check and price each option with its own numbers.

---

Q: [Ch4 / Flip point] A single die costs USD 10M one-time plus USD 200 per good unit. Chiplets cost USD 16M plus USD 170. Above what volume are chiplets cheaper?
A: Above 200,000 units.
Extra: Extra one-time cost / saving per unit = 6,000,000 / 30.

---

Q: [Ch4 / No flip point] Chiplets have both a higher one-time cost and a higher cost per good unit than a single die. At what volume do they become cheaper?
A: At no volume.
Extra: Volume dilutes one-time cost but cannot reverse a per-unit disadvantage. Reuse would change the inputs.

---

Q: [Ch4 / Verdict] Besides the choice and its supporting numbers, what should a package recommendation state?
A: What would reverse it.
Extra: Examples include a different volume, yield, supply limit or requirement.
