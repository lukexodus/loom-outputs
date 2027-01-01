---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Instant balance] A grid has weeks of coal on site, but every running unit is at maximum output. A plant trips. Why doesn't the fuel stock close the gap?
A: Security depends on power that can be delivered now, and stored fuel can't become extra output without spare, ready conversion capacity.
Extra: Fuel is a stock measured in energy. The shortfall is a flow measured in power.

---

Q: [Ch3 / Instant balance] Demand suddenly rises before any turbine changes its input. Where does the extra power come from in that first moment?
A: From the kinetic energy of the synchronous spinning machines, which slow as they give it up.
Extra: The wires carry power but offer no meaningful reserve to draw down.

---

Q: [Ch3 / Surplus] At midday, available solar output exceeds what demand can absorb. What must happen to the surplus?
A: It must be prevented, curtailed or converted, for example by charging storage.
Extra: The grid can't simply hold it. Unremoved surplus pushes frequency up.

---

Q: [Ch3 / Frequency] Frequency has fallen and is now steady at 49.8 Hz on a 50 Hz grid. Is supply still smaller than demand?
A: No. Steady frequency means they are currently balanced, although at a level below nominal.
Extra: The direction of change shows the present imbalance. The level reflects what happened earlier.

---

Q: [Ch3 / Frequency] A two-pole generator turns at 3,000 rpm and a four-pole one at 1,500 rpm. How can they be locked in step?
A: Both produce 50 Hz electrically, because the four-pole machine completes two electrical cycles per revolution.
Extra: Synchronism means a shared electrical frequency, not equal shaft speeds.

---

Q: [Ch3 / Grid split] A link fails while region A is exporting to region B, separating them. Which way does each region's frequency initially move?
A: A rises and B falls.
Extra: A is left with surplus and B with a shortfall, and each island now follows its own balance.

---

Q: [Ch3 / Inertia] A 50 Hz system with 200,000 MW·s of stored rotational energy loses 1,000 MW. What is the initial RoCoF magnitude?
A: 0.125 Hz/s.
Extra: $50 \times 1000 / (2 \times 200{,}000)$. This is the starting slope, before other responses reduce the gap.

---

Q: [Ch3 / Inertia] Why does doubling inertia not remove the need for reserves?
A: It halves the initial rate of fall but adds no sustained power to close the gap.
Extra: Inertia buys time. Something else must use that time to add supply or cut demand.

---

Q: [Ch3 / Fast power] How does a battery that injects power very quickly after a trip reduce RoCoF, even without adding inertia?
A: It shrinks the power gap $\Delta P$.
Extra: This requires suitable controls, spare power capacity and enough charge.

---

Q: [Ch3 / Inertia] A synchronous condenser and an inverter-connected flywheel both spin. Which provides inertia automatically?
A: The synchronous condenser, because its rotation is locked to grid frequency.
Extra: The inverter decouples the flywheel's speed from the grid, so any response has to come from its controls.

---

Q: [Ch3 / Droop] A 500 MW unit has 4% droop on a 50 Hz grid and ample headroom. Frequency falls by 0.2 Hz. How much output does droop add (ignoring deadband)?
A: 50 MW.
Extra: $k = C/(R f_0) = 500/(0.04 \times 50) = 250$ MW/Hz.

---

Q: [Ch3 / Droop sharing] Two generators have the same droop percentage, but one has twice the capacity of the other. How do they share a small loss if both have headroom?
A: The larger one supplies twice as much additional power.
Extra: Both see the same frequency change, and response strength scales with capacity.

---

Q: [Ch3 / Droop boundary] Why can't primary droop response alone restore 50 Hz after a generator is lost?
A: Its extra output is proportional to the frequency deviation, so removing the deviation would remove the extra output.
Extra: Secondary control must change the generators' power targets to restore nominal frequency.

---

Q: [Ch3 / Decentralized control] Why can generators start arresting a frequency fall without instructions from a control room?
A: Each one measures the shared frequency locally and follows a pre-agreed droop rule.
Extra: This avoids waiting for central communication and decisions.

---

Q: [Ch3 / Primary vs secondary] What distinguishes the job of secondary control from that of primary response?
A: Primary response arrests the frequency fall, while secondary control brings frequency back to normal.
Extra: Primary acts locally in seconds. Secondary is centrally coordinated and slower.

---

Q: [Ch3 / Reserve layers] Frequency is already back to normal using fast reserves. Why bring on replacement reserve?
A: To free the faster reserves so they can respond to another event.
Extra: Normal frequency does not mean the system has regained its security margin.

---

Q: [Ch3 / Reserve test] A system has 850 MW of spare headroom, including 100 MW on its largest unit, which is producing 800 MW. Does it cover the loss of that unit?
A: No. Only 750 MW of headroom survives, leaving it 50 MW short.
Extra: Reserve located on the lost unit disappears with it. The surviving reserve must also be fast and durable enough.

---

Q: [Ch3 / Reserve cost] Why can one very large generating unit raise system costs beyond its own operating cost?
A: If it is the largest plausible single loss, the system must hold more reserve to cover it.
Extra: The requirement depends on what could be lost now, so running that unit at lower output can reduce it.

---

Q: [Ch3 / Load shedding vs trips] Both load shedding and a generator under-frequency trip disconnect equipment. Why do they have opposite effects on a supply shortage?
A: Shedding removes demand and narrows the gap, while a generator trip removes supply and widens it.
Extra: This is why shedding thresholds are set to act before generator trip points are reached.

---

Q: [Ch3 / Net relief] An operator disconnects a feeder with 100 MW of demand and 30 MW of local generation. How much does the grid's supply gap shrink?
A: By 70 MW.
Extra: Disconnecting the feeder removes its generation along with its demand.

---

Q: [Ch3 / Frequency model] After a loss, at what moment does frequency reach its low point in the simple model?
A: When the added response has caught up with the lost power.
Extra: While response is below the loss, rotors are still giving up energy and frequency keeps falling.

---

Q: [Ch3 / Response delay] With the same loss and droop strength, why can a delayed governor produce a dip below the final settled frequency?
A: The response lags its droop target, so rotors lose extra energy before the added power catches up with the loss.
Extra: With enough headroom and no secondary control, the model settles at a deviation of $\Delta P / K$.

---

Q: [Ch3 / Model diagnosis] You double stored energy in the model but leave loss and droop unchanged. Should the settled frequency change, assuming enough spare capacity?
A: No. It still depends on the loss and total droop strength $K$.
Extra: Inertia changes the path, including the initial slope and dip, but supplies no lasting power.

---

Q: [Ch3 / Model validation] A frequency simulation runs without errors. What numerical check tests whether its time step is small enough?
A: Halve the time step and confirm that the results barely change.
Extra: This checks numerical accuracy only. Headroom limits, stored energy and model assumptions need separate checks.
