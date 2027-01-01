---
deck: Learning::materials_manufacturing_industrial_safety
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Variation] Why does a correctly set machine still need size limits on its parts?
A: Process events never repeat exactly, so parts vary even when the setting is correct.
Extra: The setting aims the process; limits say how far from that aim a part may land.

---

Q: [Ch6 / Specification] A drawing says only "20.00 mm". What is missing before any part can be judged?
A: The limits: the smallest and largest acceptable sizes.
Extra: 20.00 mm is a nominal size (a named target), and no real part can be shown to match it exactly.

---

Q: [Ch6 / Tolerance vs Uncertainty] How does tolerance differ from measurement uncertainty?
A: Tolerance is the permitted width between limits; uncertainty is the remaining doubt about one part's true size.
Extra: Tolerance comes from what the design will accept, uncertainty from how well you can measure.

---

Q: [Ch6 / Uncertainty] Limits are 19.95–20.05 mm, a reading is 20.04 mm and $u = 0.02$ mm. What is the verdict?
A: Undecided: it cannot be judged a pass or a fail.
Extra: The range 20.02–20.06 mm crosses the upper limit, even though the reading itself is inside.

---

Q: [Ch6 / Accept Zone] Why does a larger measurement uncertainty shrink the zone of readings you can accept?
A: The whole range $R \pm u$ must lie inside the limits, so each limit is effectively pulled inward by $u$.
Extra: Better measurement can recover accept zone without changing the part or its tolerance.

---

Q: [Ch6 / Size vs Soundness] A casting passes every dimensional check. Why is it not yet proven sound?
A: Size checks do not detect internal flaws.
Extra: A correctly sized part can still be cracked or brittle, so those properties need their own checks.

---

Q: [Ch6 / Fits] A hole is 20.00–20.03 mm and its shaft is 19.96–19.99 mm. What is the tightest clearance?
A: $20.00 - 19.99 = 0.01$ mm.
Extra: The tightest pairing is the smallest hole with the largest shaft.

---

Q: [Ch6 / Fits] A hole is 20.00–20.03 mm and its shaft is 19.96–19.99 mm. What is the loosest clearance?
A: $20.03 - 19.96 = 0.07$ mm.
Extra: The loosest pairing is the largest hole with the smallest shaft.

---

Q: [Ch6 / Fits] A design's tightest clearance is negative but its loosest is positive. What will assembly be like?
A: Some random pairs will slide together with a gap, while others will overlap and need force.
Extra: Negative clearance means interference, and here the outcome depends on which two parts meet.

---

Q: [Ch6 / Tolerance vs Fit] How does a "tight tolerance" differ from a "tight fit"?
A: A tight tolerance is a narrow size band on a part; a tight fit is a small gap or an overlap between mating parts.
Extra: Precisely made parts can still be designed to have a generous clearance.

---

Q: [Ch6 / Thermal Growth] When a plate with a hole is heated evenly and can expand freely, what happens to the hole and why?
A: It gets larger, because every dimension grows as average atomic spacing widens.
Extra: The hole expands as though it were filled with the same material, not inward into the empty space.

---

Q: [Ch6 / Thermal Growth] A 50 mm steel shaft $(\alpha = 12 \times 10^{-6}/\text{K})$ warms by 100 K. How much does its diameter grow?
A: $\alpha D \Delta T = 0.06$ mm.
Extra: This assumes free expansion and an $\alpha$ that stays about constant over the temperature range.

---

Q: [Ch6 / Thermal Fit] Why can a steel shaft seize in a steel housing even though both have the same $\alpha$?
A: If the shaft runs hotter than the housing, it grows more and uses up the clearance.
Extra: Matching materials protects the fit only when the temperature changes also match.

---

Q: [Ch6 / Thermal Fit] A steel shaft in an aluminium housing is heated evenly with it. Which way does the clearance change?
A: It increases.
Extra: Aluminium has the larger $\alpha$, so the hole grows more than the steel shaft.

---

Q: [Ch6 / Thermal Stress] When is calculating free thermal growth not enough to predict what happens to a heated part?
A: When the part is restrained and cannot expand freely.
Extra: Blocked growth turns into stress, which can distort or damage the parts.

---

Q: [Ch6 / Interference] Why can't an interference fit be made ever tighter to get a more secure joint?
A: Too much overlap can permanently deform a ductile part or crack a brittle one.
Extra: The overlap has to be absorbed by strain in the parts themselves.

---

Q: [Ch6 / Stack-Up] A 30.00 mm slot holds spacers of 10.00, 10.00 and 9.80 mm. What is the nominal leftover gap?
A: $30.00 - (10.00 + 10.00 + 9.80) = 0.20$ mm.
Extra: In the chain, the slot adds to the gap and each spacer subtracts from it.

---

Q: [Ch6 / Stack-Up] In a worst-case stack, why is the tolerance of a subtracting part still added to the total variation?
A: Its direction affects the nominal sum, but its uncertainty in size still widens the possible results.
Extra: Sizes carry plus or minus signs in the chain; tolerance widths all accumulate.

---

Q: [Ch6 / Stack-Up] A gap is nominally 0.20 mm. Its chain is a slot at ±0.10 mm and three spacers at ±0.05 mm each. Can it fail to assemble with every part in tolerance?
A: Yes: the worst-case gap is $0.20 - 0.25 = -0.05$ mm.
Extra: Passing each part individually does not guarantee that the assembly works.

---

Q: [Ch6 / Statistical Stack-Up] Why does a shared cause, such as one temperature shift affecting all parts, undermine the claim that errors will cancel?
A: The errors are no longer independent and can all lean the same way.
Extra: Cancellation arguments also weaken when a process drifts off centre.

---

Q: [Ch6 / Risk] The absolute worst-case stack is extremely unlikely. Why is that not the assembly's probability of failure?
A: Many less extreme combinations may also cross the functional limit.
Extra: The risk is the total share of assemblies beyond that limit, judged alongside volume and consequence.

---

Q: [Ch6 / Capability vs Centering] What separate question does centering answer that capability does not?
A: Whether the process is actually placed so that its spread lies within the limits.
Extra: Capability compares widths only, asking whether the spread could fit at all.

---

Q: [Ch6 / Centering] Limits are 19.95–20.05 mm, process spread is 0.08 mm and its middle is 20.03 mm. What should be changed first?
A: Shift the process middle down, toward 20.00 mm.
Extra: Room to the upper limit is 0.02 mm, less than the 0.04 mm half-spread, although the capability ratio is 1.25.

---

Q: [Ch6 / Capability] A process spread is 0.12 mm and the tolerance width is 0.10 mm. Why can't re-aiming eliminate rejects?
A: The spread is wider than the permitted band, wherever it is placed.
Extra: The remedy is to reduce spread, change process or add an operation, or revise limits if function allows.

---

Q: [Ch6 / Rework vs Scrap] Why is an oversize machined shaft usually reworkable while an undersize one is usually scrap?
A: More material can be cut from the oversize shaft, but cutting cannot put material back.
Extra: A hole is the reverse: too small can usually be opened up, too large usually cannot.

---

Q: [Ch6 / Drift] A lathe starts well centred, but its shaft diameters creep upward as the tool wears. Why can rejects appear later?
A: One-sided drift steadily uses up the margin to the upper limit.
Extra: A capability check describes the process only while its spread and middle stay as measured.

---

Q: [Ch6 / Sampling] A trial of 100 parts has zero rejects. Why should you still keep some margin for a run of 100,000?
A: A small sample may simply not contain the rare out-of-limit parts.
Extra: Zero observed rejects is not proof of a zero reject rate.

---

Q: [Ch6 / Histogram] A histogram has two humps, perhaps from two machines. How should you judge it against the limits?
A: Check each limit directly against the bars.
Extra: One overall middle and spread can misdescribe a mixed distribution, so also try separating the sources.

---

Q: [Ch6 / Cost of Precision] Why does narrowing a tolerance usually raise cost?
A: It demands slower work, better measurement, more rejects or extra operations.
Extra: Precision that serves no function adds cost without benefit.

---

Q: [Ch6 / Tolerancing] In function-driven tolerancing, what should determine the size limits?
A: The part's function, such as the worst pairing its fit can tolerate.
Extra: Work from function to limits to process, not from whatever a machine happens to achieve.

---

Q: [Ch6 / Finishing] A printed bracket meets its general shape requirements, but one bore has a narrow tolerance. Why might it need machining?
A: The printing route may not hold the bore's limits, so that critical feature must be cut afterwards.
Extra: Only the features that need the precision have to be finished.

---

Q: [Ch6 / Crossover] Tooling costs 6,000, moulded parts cost 1 each and printed parts 4 each. If moulded parts need finishing at 1 each, where does the crossover move?
A: From 2,000 parts up to 3,000 parts.
Extra: The saving per moulded part falls from 3 to 2, so more parts are needed to recover the tooling.

---

Q: [Ch6 / Process Screening] Why should must-meet requirements be written before looking at prices?
A: A process that fails one is out, and savings cannot buy the failure back.
Extra: Compare cost only among survivors, at a stated quantity.

---

Q: [Ch6 / Process Change] A cheaper production route is proposed. In what condition should its parts be screened?
A: In their delivered condition, after that route's actual processing and finishing.
Extra: Changing route can change properties, surfaces and achievable tolerance.

---

Q: [Ch6 / Strength vs Toughness] Why might the strongest candidate material fail a requirement to survive impact?
A: High strength does not guarantee high toughness, the ability to absorb energy before fracturing.
Extra: Screen each must-meet property separately.

---

Q: [Ch6 / Verdict] The crossover is 2,000 parts and the forecast is "about 2,100". What must the process verdict state besides the choice and reasons?
A: The flip condition: the choice changes if quantity falls below 2,000.
Extra: A forecast this close to the crossover makes the cost ranking fragile.

---

Q: [Ch6 / Verdict] Why does "passed our must-meet list" not mean "cannot fail"?
A: The screen covers only the requirements that were listed and checked.
Extra: An omitted load, environment or flaw can still cause failure.
