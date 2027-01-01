---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch04]
status: draft
---

Q: [Ch4 · High Voltage / Mechanism] Delivered power and wire are unchanged. Why does raising the line voltage cut losses so sharply?
A: The same power needs less current, and wire loss depends on current squared.
Extra: $I = P/V$, so $\text{loss} = (P/V)^2R$. Doubling $V$ quarters the loss.

---

Q: [Ch4 · High Voltage / Which Voltage] To find wire loss with $V^2/R$, which voltage must $V$ be?
A: The voltage drop along the wire, not the line's operating voltage.
Extra: Operating voltage sets the current through $I = P/V$, and that current creates the drop $IR$.

---

Q: [Ch4 · High Voltage / Transfer] A line loses 4 MW while delivering 200 MW. The same wire then delivers 300 MW at 1.5 times the voltage. What is the new loss?
A: Still 4 MW.
Extra: Power and voltage both rose by 1.5, so current is unchanged. The loss share falls from 2% to about 1.33%.

---

Q: [Ch4 · High Voltage / Losses Over Time] At fixed voltage, a line loses 1 MW at 100 MW and 9 MW at 300 MW. It spends half the time at each load. What is its average loss?
A: 5 MW.
Extra: Using the average load of 200 MW gives only 4 MW. Find each period's loss first, because loss rises with the square of power.

---

Q: [Ch4 · Flow Paths / Contract vs Physical] A sale is booked over one line, but other connected paths join seller and buyer. Where does the power flow?
A: Over all the connected paths, with more on the easier ones.
Extra: A contract path records the deal and does not steer the physical flow.

---

Q: [Ch4 · Flow Paths / Thermal Delay] A line picks up extra flow. Why might it fail only minutes later?
A: The wire takes time to heat and sag until its clearance becomes too small.
Extra: This delay can give operators a window to act. A flashover then makes protection open the line.

---

Q: [Ch4 · Redistribution / Transfer] A line carrying 500 MW trips. Line B (300 MW, rated 450) picks up 40% of the lost flow. Line C (200 MW, rated 500) picks up 60%. Which line overloads?
A: Line B, which reaches 500 MW against a 450 MW rating.
Extra: C takes the larger share but only reaches its 500 MW rating. Check $F_i + s_iF_{\text{lost}}$ against each line's own limit.

---

Q: [Ch4 · Congestion / Local Shortage] A system has ample total generation. Why might it still have to shed load in one city?
A: The import limit plus local generating capability is less than local demand.
Extra: Idle plants on the far side of a constraint cannot make up the gap.

---

Q: [Ch4 · Congestion / Local Requirement] A city's demand is 900 MW and its import limit is 600 MW. What is the minimum local generation needed?
A: 300 MW.
Extra: This is $D - L$. If a contingency would lower the limit, a secure plan must use the lower value.

---

Q: [Ch4 · Congestion / Value of Relief] A limit binds for 500 hours a year. Relieving it would let 200 MW at USD 20/MWh replace power at USD 70/MWh in those hours. What running cost is saved each year?
A: USD 5 million.
Extra: $500 \times 200 \times 50$. Compare this with the fix's annual cost, and count other benefits separately.

---

Q: [Ch4 · Utility Economics / Incentive] Why might a utility under rate-of-return regulation favor building a line over a cheaper non-capital fix?
A: It earns a return on the money it invests, so owning more capital can raise its earnings.
Extra: This is an incentive, not proof that a given project is wasteful. Test it against the alternatives.

---

Q: [Ch4 · Congestion / LCOE Boundary] Two plants have equal LCOE, but one sits behind a constrained line. Why may they differ in cost to the system?
A: LCOE can miss the curtailment, wires and local backup that location brings.
Extra: A low cost to generate does not guarantee low-cost delivery.

---

Q: [Ch4 · Congestion / Battery MW vs MWh] A full 100 MW, 400 MWh battery faces a 100 MW local shortfall lasting 6 hours. Can it cover the whole event?
A: No. It lasts at most 4 hours.
Extra: MW limits the rate and MWh limits the duration. Losses would shorten the time, and the battery must be refilled.

---

Q: [Ch4 · Voltage vs Frequency] Why can a grid with steady frequency still be heading for a blackout?
A: Voltage can run out of its band in one area while real power remains balanced.
Extra: Frequency tracks the real-power balance. Voltage is local and depends heavily on reactive power.

---

Q: [Ch4 · Voltage / Control Direction] Local voltage is climbing. Should a capable plant nearby supply or absorb reactive power?
A: Absorb it.
Extra: Supplying Mvar raises voltage, while absorbing Mvar lowers it.

---

Q: [Ch4 · Voltage / Light Loading] Why can voltage rise when flow on transmission lines falls?
A: The lines absorb less reactive power.
Extra: Line capacitance keeps producing Mvar while the current-driven absorption shrinks, leaving a surplus.

---

Q: [Ch4 · Voltage / Overvoltage Cascade] Why can one overvoltage trip of a generating plant lead to more?
A: If the plant was absorbing reactive power, losing it pushes voltage even higher.
Extra: Protection that saves one unit can worsen conditions for the rest.

---

Q: [Ch4 · Voltage / Collapse] In a heavily loaded area with many motors, why can a voltage sag deepen itself?
A: Motors draw more current at low voltage, which pulls voltage down further.
Extra: Higher line current also increases reactive absorption.

---

Q: [Ch4 · N−1 / Transfer] Two identical parallel lines, each rated 600 MW, are a city's only supply. What is the largest N−1 secure import, considering thermal limits only?
A: 600 MW.
Extra: Either line must be able to carry the whole import after the other trips. The second line's headroom is not waste.

---

Q: [Ch4 · N−1 / Promise Boundary] A grid passes N−1, then loses two lines at once and blacks out. Does this show the N−1 study was wrong?
A: No. N−1 covers the loss of one element at a time.
Extra: The result also holds only for the contingencies and conditions tested.

---

Q: [Ch4 · N−1 / Survived vs Secure] A grid rides through a line trip with every limit still met. Why might operators still need to act?
A: It may no longer be able to survive the next loss.
Extra: Test again from the new state, and restore margin if a contingency now fails.

---

Q: [Ch4 · N−1 / Voltage Blind Spot] Every line loading passes the N−1 test. Why is the system not yet shown to be secure?
A: Voltage after each loss has not been checked.
Extra: A line outage can push voltage out of its band even when every flow is within rating.

---

Q: [Ch4 · Cascades / Protection] How can a line relay that operates correctly make a cascade worse?
A: By opening its line, it shifts that flow onto other paths.
Extra: A line relay protects its own line, not the security of the whole system.

---

Q: [Ch4 · Cascades / Tree Contact] A line trips on tree contact. Can you conclude that it was overloaded?
A: No. A tall tree can reach a line that is within its limit.
Extra: The first three lines to fall in the 2003 cascade tripped while within their limits.

---

Q: [Ch4 · Cascades / Situational Awareness] Why is losing sight of the grid especially costly during a cascade's slow phase?
A: That is when timely human action can still break the chain.
Extra: In the fast phase, events outrun operators even if their displays work.

---

Q: [Ch4 · Islands / Separation] A region importing 300 MW over its only link is cut off. Which way does its frequency move first?
A: Down, because it is suddenly 300 MW short.
Extra: The former exporting side has a surplus, so its frequency tends to rise.

---

Q: [Ch4 · Islands / Speed of Collapse] Why is the same power shortfall more dangerous on a small island than on a large interconnection?
A: With less spinning mass, frequency falls faster.
Extra: If it falls fast enough, load shedding may act too late.

---

Q: [Ch4 · Interconnection / Trade-off] Why is more interconnection not automatically safer?
A: A link that brings help can also pass on trouble.
Extra: It can also create dependence, so losing the link leaves a sudden shortage.

---

Q: [Ch4 · Black Start / Auxiliaries] Why can't a large shut-down power station simply restart by itself to begin restoration?
A: It first needs outside electricity to run its auxiliary equipment.
Extra: A black-start unit or a live neighbor supplies that power.

---

Q: [Ch4 · Black Start / Load Pickup] Why is load reconnected in blocks during restoration?
A: A large load step can collapse the frequency of a small, weak island.
Extra: Each block must fit what the running generation can absorb.

---

Q: [Ch4 · Post-Mortem / Removal Test] You claim event A caused event B. What question does the removal test ask?
A: Would B still have happened in the same way without A?
Extra: Order and mechanism must also hold. An event can have several necessary causes.

---

Q: [Ch4 · Post-Mortem / Timing] Two trips are both logged only as "16:05". Can you say which caused the other from the log?
A: No. Their order is not established.
Extra: A plausible mechanism is not enough without timing fine enough to order the events.

---

Q: [Ch4 · Post-Mortem / Initiating Class] Voltage rises, plants trip on overvoltage, then frequency collapses. Which class started the chain?
A: Voltage.
Extra: The frequency collapse followed from the lost generation. The final symptom need not be the initiating class.
