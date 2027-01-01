---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Length Units] A feature is 5 µm wide. What is its width in nm, and why does the number get larger?
A: 5,000 nm, because a smaller unit needs more copies to cover the same length.
Extra: Each µm contains 1,000 nm, and the physical width does not change.

---

Q: [Ch00 / Area Scaling] In a neat grid, each side of the small squares is cut to one tenth. By what factor does the number of squares in the same area grow?
A: 100 times.
Extra: You get 10 times as many per row and 10 times as many rows.

---

Q: [Ch00 / Area Scaling: Boundary] Rectangles shrink to one tenth in width but keep their height. Why does their count in the same area grow only 10 times?
A: Only the number per row changes, while the number of rows stays the same.
Extra: The $n^2$ rule requires both directions to shrink by $n$, with no gaps or unused edges.

---

Q: [Ch00 / Generation Labels] A process label changes from "3 nm" to "2 nm". Why can't you calculate the density gain as $(3/2)^2$?
A: A generation label is not a measured side length.
Extra: The area rule needs actual dimensions and the direction in which each one changed.

---

Q: [Ch00 / Compounding] A square's sides each shrink by 20%. By what percentage does its area shrink?
A: 36%.
Extra: The remaining area is $0.8 \times 0.8 = 0.64$ of the original.

---

Q: [Ch00 / Recovering a Drop] Output falls by 20%. What percentage rise restores it?
A: 25%.
Extra: The recovery factor is $1 \div 0.8 = 1.25$, applied to the smaller base.

---

Q: [Ch00 / Repeated Factors] Why is three repeated 90% retention stages written as $0.9^3$ rather than $0.9 \times 3$?
A: Each stage keeps 90% of what the previous stage left, so the factors multiply.
Extra: $0.9^3 = 72.9\%$, assuming the same retention at every stage.

---

Q: [Ch00 / Curves: Adding vs Multiplying] Over equal steps, a quantity reads 5, 10, 20, 40. Is this steady adding or steady multiplying?
A: Steady multiplying, by 2 at each step.
Extra: The differences change (5, 10, 20), but the ratios stay equal.

---

Q: [Ch00 / Log Axes] A graph has a log vertical axis and an evenly spaced horizontal axis. What does a straight rising line mean?
A: The quantity is multiplied by the same factor over each equal horizontal step.
Extra: It does not mean that equal amounts are being added.

---

Q: [Ch00 / Height vs Slope] Why might the highest point on a curve not be where the quantity changes fastest?
A: Height shows how much there is, while slope shows how fast it is changing.
Extra: A curve can be very high and nearly flat.

---

Q: [Ch00 / Noisy Signals] A sensor trace jumps sharply between two neighboring readings. What should you check before reacting?
A: The slope over longer stretches.
Extra: A short jump may be noise, although it can also be a real event.

---

Q: [Ch00 / Extrapolation] A curve has risen across all measured data. What must you ask before saying it will keep rising?
A: How far the data go compared with how far you are predicting.
Extra: Data alone do not show behavior outside the measured range.

---

Q: [Ch00 / Chains of Chances] Two independent steps succeed 90% and 80% of the time. What fraction of items is expected to pass both?
A: 72%.
Extra: $0.9 \times 0.8 = 0.72$, and one batch may differ from this expected value.

---

Q: [Ch00 / Long Chains] Across 50 independent must-succeed steps, why does improving each from 98% to 99% matter so much?
A: The gain compounds, raising overall success from about 36% to about 61%.
Extra: Compare $0.98^{50}$ with $0.99^{50}$, assuming no repairs or retries.

---

Q: [Ch00 / Dependent Failures] Why can multiplying separate failure chances mislead when two machines share one power supply?
A: One power fault can make both fail together, so their failures are not independent.
Extra: Use chances that account for the shared cause or condition on what has already happened.

---

Q: [Ch00 / Averaging: Boundary] A scale always reads 2 g too high. Why won't averaging many readings remove this error?
A: The same offset is present in every reading, so it remains in the average.
Extra: Averaging usually reduces independent random scatter, not a consistent offset.

---

Q: [Ch00 / Current] In a steady single loop with one resistor, how does the current leaving the resistor compare with the current entering it?
A: They are equal.
Extra: Charge is not used up, although energy is transferred in the resistor.

---

Q: [Ch00 / Voltage vs Current] Why can a battery have voltage across its terminals while no current flows through an external circuit?
A: Voltage is a difference between two points, while current needs charge to be moving.
Extra: An open circuit provides no complete external path for a steady current.

---

Q: [Ch00 / Series Resistance] A fixed 12 V source drives 2 Ω and 4 Ω in series. What is the current?
A: 2 A.
Extra: Series resistances add to 6 Ω, and $I = V/R$.

---

Q: [Ch00 / Voltage Source vs Current Source] Resistance rises while a source holds current fixed. What must happen to the voltage across the resistance?
A: It must rise.
Extra: $V = IR$; with a fixed-voltage source, the current would fall instead.

---

Q: [Ch00 / Capacitor Energy] Why is the energy stored in an initially empty, constant capacitor $\tfrac{1}{2}CV^2$ rather than $CV^2$?
A: Its voltage rises from 0 to $V$ during charging, so the average is $V/2$.
Extra: The charge moved is $Q = CV$, and stored energy is that charge times the average voltage.

---

Q: [Ch00 / Charging Loss] A fixed-voltage supply fills an empty, constant capacitor through a resistive path. Where does the supplied energy that is not stored go?
A: It becomes heat in the charging path.
Extra: The supply spends $CV^2$, and after a full fill half is stored and half is heat.

---

Q: [Ch00 / Energy vs Power] Two tasks use the same energy, but one finishes in half the time. How do their average powers compare?
A: The faster task has twice the average power.
Extra: Energy is the total, while power is energy per unit time.

---

Q: [Ch00 / Switching Power] With $C$ and $f$ fixed, voltage is halved. What happens to switching power in the $CV^2f$ model?
A: It falls to one quarter.
Extra: This assumes a full fill and empty every cycle and counts only switching power.

---

Q: [Ch00 / Resistive Heating] Current through a fixed resistance doubles. Why does heating power become four times as large?
A: The current and the voltage across the resistance both double.
Extra: $P = VI = I^2R$.

---

Q: [Ch00 / Interference] Two equal waves start in step, and one travels 1.5 wavelengths farther. Do they reinforce or cancel?
A: They cancel.
Extra: The extra half-wavelength puts them 180° out of phase; unequal heights would cancel only partly.

---

Q: [Ch00 / Diffraction] A single gap is narrowed while wavelength stays fixed and remains smaller than the gap. What happens to the central spread?
A: It becomes wider.
Extra: In the far-field model, the first dark direction satisfies $\sin\theta = \lambda/w$.

---

Q: [Ch00 / Mirror Interferometer] Why does moving the mirror by only $\lambda/2$ produce one full brightness cycle?
A: The light travels to the mirror and back, so its path changes by $\lambda$.
Extra: This applies when light strikes the mirror head-on and the other path stays fixed.

---

Q: [Ch00 / Wavelength Calibration] An interferometer assumes a wavelength 1% larger than the true value. How is the reported displacement affected?
A: It is 1% too large.
Extra: Reported displacement is cycle count times assumed $\lambda/2$.

---

Q: [Ch00 / All-in Unit Cost] In the model $F + vn$, why does all-in cost per unit fall as volume rises?
A: The one-time cost $F$ is shared across more units.
Extra: $F/n$ falls while $v$ stays fixed, within the capacity limit and with no new one-time costs.

---

Q: [Ch00 / Break-even] Automation adds $10,000 in one-time cost and saves $2 per unit. How many units are needed to break even?
A: 5,000 units.
Extra: Divide the extra one-time cost by the saving per unit, assuming both estimates hold.

---

Q: [Ch00 / Break-even: Boundary] One option has both a lower one-time cost and a lower per-unit cost. Is there a volume where the other becomes cheaper?
A: No, not in the simple $F + vn$ model.
Extra: A break-even trade-off needs higher one-time cost in exchange for lower per-unit cost.

---

Q: [Ch00 / Automation Decisions] A product redesign would require new tooling. Why can this overturn an earlier case for automation?
A: It adds a one-time cost that may have to be recovered over fewer units.
Extra: Frequent redesigns can shorten the period over which each investment earns its savings.
