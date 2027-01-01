---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Switches / Semiconductor] What separates a semiconductor from a merely poor conductor?
A: The number of movable charges in a semiconductor can be set over a huge range.
Extra: That controllability, not middling conductivity, is what makes a switch with no moving parts possible.

---

Q: [Ch02 / Switches / Gate] A transistor's gate sits behind an insulator. How can it switch current between source and drain?
A: Charge on the gate pulls across the insulator and forms a channel once the threshold voltage is reached.
Extra: The source and drain supply the channel's electrons; gate current does not feed it.

---

Q: [Ch02 / Switches / Logic] A path must conduct when either switch A or switch B is on. Series or parallel?
A: Parallel.
Extra: Parallel gives two alternative paths (any), while series needs every switch in the one path to be on (all).

---

Q: [Ch02 / Switches / Defects] Switches A and B are in parallel, and a defect leaves A stuck open. Which input exposes the fault?
A: A on, B off.
Extra: A killer defect causes a wrong result only when the outcome depends on the stuck switch, so some tests miss it.

---

Q: [Ch02 / Flip cost / Delay] Lowering supply voltage saves switching energy. Why can it also force a slower clock?
A: Less voltage gives less drive current, so charging the load takes longer.
Extra: $t \approx CV/I$; delay rises when $I$ falls by a larger proportion than $V$.

---

Q: [Ch02 / Flip cost / Switching power] Supply voltage drops from 1.0 V to 0.8 V with $\alpha$, $C$ and $f$ unchanged. What happens to switching power?
A: It falls to 64%, a 36% saving.
Extra: $P_{\text{sw}} = \alpha CV^2f$ scales with $V^2$; the saving assumes the circuit still meets timing at that clock.

---

Q: [Ch02 / Flip cost / Overclocking] A 20% faster clock needs 10% more voltage. By what factor does switching power rise?
A: About 1.45 times.
Extra: $1.2 \times 1.1^2 = 1.452$, so power rises faster than the clock.

---

Q: [Ch02 / Flip cost / Idle] A chip is powered but no transistors are flipping. Which power cost remains?
A: Leakage power, $P_{\text{leak}} = V I_{\text{leak}}$.
Extra: Switching power pays for activity; leakage pays for being powered, and rises noticeably with temperature.

---

Q: [Ch02 / Flip cost / Energy per job] A fixed job runs at half the clock and the same voltage, then power is cut. Which energy cost grows?
A: Leakage energy.
Extra: The number of flips is unchanged, so switching energy stays about the same while the powered time doubles.

---

Q: [Ch02 / Dennard / Principle] Under ideal Dennard scaling, why can smaller, faster switches be packed more densely without more heat per area?
A: Voltage falls along with the dimensions, cutting the energy of each flip enough to offset the higher density and clock.
Extra: This depends on voltage scaling; shrinking lengths alone does not guarantee it.

---

Q: [Ch02 / Dennard / Voltage floor] What stopped supply voltage from continuing to fall with each shrink?
A: Keeping enough current at lower voltage needs a lower threshold, which multiplies leakage.
Extra: The floor comes from the switch failing to turn off well enough, so voltage nearly stalls.

---

Q: [Ch02 / Dennard / Ratio rule] Lengths shrink to 0.7×, voltage stays at 1× and clock rises to 1.4×. What happens to switching heat per area?
A: It doubles.
Extra: $v^2f/s = 1^2 \times 1.4 / 0.7 = 2$, where each symbol is new ÷ old, $s$ is the length ratio and activity is unchanged.

---

Q: [Ch02 / Power wall] Why did the heat limit push designers toward more cores instead of ever-faster clocks?
A: Extra cores can add throughput at a restrained clock, avoiding the power cost of pushing frequency and voltage up.
Extra: The gain needs work that can run in parallel, and if heat still binds, some parts must sit idle.

---

Q: [Ch02 / Wires / Cross-section] A wire gets thinner but stays the same length. Why does its delay rise?
A: Resistance rises while capacitance stays about the same.
Extra: $R = \rho L/(w \times h)$ and $t_{\text{wire}} \approx RC$.

---

Q: [Ch02 / Wires / Scaled length] A wire's length, width and height all shrink by the same factor. What happens to its delay in the simple model?
A: It stays about the same.
Extra: Resistance rises as capacitance falls, so a shorter local wire still does not speed up like the transistors.

---

Q: [Ch02 / Wires / Length] Why does doubling an unbroken wire roughly quadruple its delay?
A: Both its resistance and its capacitance double.
Extra: Delay follows their product, so it grows roughly with length squared.

---

Q: [Ch02 / Wires / Boosters] A wire of length $L$ has delay $t$. It is extended to $2L$ with one booster in the middle. What is the new delay?
A: About $2t$ plus the booster's own delay.
Extra: Two segments of delay $t$ replace one unbroken delay of about $4t$.

---

Q: [Ch02 / Wires / Path delay] A path is 60% switching time and 40% wire time. Switching becomes twice as fast and wire time is unchanged. What is the path speed-up?
A: About 1.43 times.
Extra: The new delay is $0.3 + 0.4 = 0.7$ of the old, because only the switching share improved.

---

Q: [Ch02 / Die area] A die has 50 mm² logic, 30 mm² SRAM and 20 mm² analog, with area factors of 0.6, 0.8 and 1.0. What is the new area?
A: 74 mm².
Extra: Scale each block separately, then add; the logic factor alone would wrongly predict 60 mm².

---

Q: [Ch02 / Node names / Meaning] What does the "3 nm" in a node name tell you about the chip's physical dimensions?
A: No specific measured dimension; it is a generation label.
Extra: To compare processes, ask for actual spacings and density on a stated circuit type.

---

Q: [Ch02 / Node names / Pitch] Two processes draw lines of equal width but with different gaps. How do their pitches compare?
A: The one with the wider gap has the larger pitch.
Extra: Pitch is width plus gap, so line width alone does not show how tightly lines repeat.

---

Q: [Ch02 / Node names / Density] A vendor quotes one transistor density for a new node. What must you know before applying it to your chip?
A: Which circuit type was measured.
Extra: Logic, SRAM and analog have different densities and shrink by different amounts.

---

Q: [Ch02 / Node audit / Speed versus power] A node is advertised as "15% faster or 30% less power". Can you budget for both gains in full?
A: No, they describe two alternative settings.
Extra: One takes the improvement as speed at the same power, the other as power saving at the same speed.

---

Q: [Ch02 / Node audit / Model boundary] A speed-power table predicts a saving for a chip that is powered but mostly idle. Which omitted cost could change the result?
A: Leakage power.
Extra: A simplified switching model cannot settle the gain when being powered matters more than flipping.

---

Q: [Ch02 / Node audit / Unit cost] A new die costs 20% more per good die but holds 50% more transistors. What happens to cost per transistor?
A: It falls by 20%.
Extra: $1.2/1.5 = 0.8$, so a cheaper transistor does not mean a cheaper chip.

---

Q: [Ch02 / Node audit / Yield] With wafer price and die size fixed, how does higher defect density affect cost per good die?
A: It raises it.
Extra: The same wafer cost is shared among fewer good dies.

---

Q: [Ch02 / Node audit / Break-even] A move has USD 100 million in extra one-time cost. Each die costs USD 3 more, but each chip sells for USD 8 more. How many chips break even?
A: 20 million.
Extra: The net gain is USD 5 per chip; a dearer die can still pay off if that gain is positive and sales are large enough.

---

Q: [Ch02 / Node audit / Negative gain] A move loses money on every chip compared with staying put. Can higher volume repay its extra one-time cost?
A: No.
Extra: Break-even needs a positive gain per chip; more volume only adds to a per-chip loss.

---

Q: [Ch02 / Node audit / Baseline] Why does an already-paid-for old design raise the bar for moving to a new node?
A: The whole new design and mask bill counts as extra cost.
Extra: Staying put requires no repeat of the old bill, so it cannot be subtracted from the new one.
