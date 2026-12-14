---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Current] Why does a bulb light almost instantly when the switch closes, even though the electron drift speed is only about mm/s?
A: The field change travels through the wire very fast and sets the carriers already present everywhere into motion nearly at once.
Extra: Drift speed is how fast carriers move, not how fast the signal propagates; electrons do not race from switch to bulb.

---

Q: [Ch03 / Current] A wire carries steady current I and narrows to half its cross-sectional area. Why does the drift velocity in the narrow section double?
A: Charge conservation fixes the same I at every slice, so J = I/A doubles, and with $J = nqv_d$ this means $v_d$ doubles.
Extra: Same I through smaller A forces a larger J, and with fixed n only a faster drift can supply it.

---

Q: [Ch03 / Current vs Electrostatics] Contrast the field inside a conductor in electrostatic equilibrium with the field inside a wire carrying a steady current.
A: In equilibrium $E = 0$ inside; in a current-carrying wire $E = \rho J \neq 0$ and drives the drift.
Extra: "E = 0 in every conductor" holds only when charges are not being pushed along.

---

Q: [Ch03 / Resistance] A wire's length is doubled and its diameter is doubled, with the same material. What happens to R?
A: R is halved.
Extra: $R = \rho L/A$, so doubling L doubles R, and doubling the diameter quadruples A, which divides R by 4 (net factor 1/2).

---

Q: [Ch03 / Resistance] Why does a longer wire at fixed voltage carry less current?
A: The same V spread over a greater length gives a weaker field $E = V/L$, which gives a smaller J and so a smaller I.
Extra: This is why R grows with L, while larger A lets more carriers share the push and lowers R.

---

Q: [Ch03 / Ohm's Law Boundary] Why does a heated filament bulb fail to give a straight-line I–V graph?
A: Heating raises ρ (more scattering), so R rises as V and I increase, and the curve bends.
Extra: "Ohmic" means constant R. $R = V/I$ is a definition that works at any operating point, but it is not a constant.

---

Q: [Ch03 / EMF & Internal Resistance] Why does the terminal voltage of a real battery sag when it feeds a heavier load?
A: Larger current produces a larger drop $Ir$ across the internal resistance, so $V_t = \mathcal{E} - Ir$ falls.
Extra: Lower $V_t$ across the load then reduces its current and power, which is why a bulb dims.

---

Q: [Ch03 / EMF Calculation] A 12 V battery with $r = 0.5\,\Omega$ drives a 5.5 Ω load. What is the terminal voltage?
A: 11 V.
Extra: $I = \mathcal{E}/(R + r) = 12/6 = 2$ A, so $V_t = 12 - 2(0.5) = 11$ V, which is also $IR$ across the load.

---

Q: [Ch03 / Sources & Power] How can you tell whether a source in a circuit is delivering or absorbing power?
A: Look at where the current crosses it: current leaving the high-potential (+) terminal means it delivers; current entering the + terminal means it absorbs.
Extra: $P = VI$ is positive for delivery only if current runs from − to + inside the source, as in a battery being charged versus discharging.

---

Q: [Ch03 / Junction Rule] Why is the junction rule "current in = current out" justified?
A: Conservation of charge, $dq_{inside}/dt = \sum I_{in} - \sum I_{out}$, with no storage at a node, gives $dq/dt = 0$.
Extra: It fails as stated around a boundary that stores charge, such as a charging capacitor plate, unless you include $dq/dt$.

---

Q: [Ch03 / Junction Rule Misconception] A junction splits current into two branches. Why is "each branch gets half" wrong in general?
A: The junction rule only guarantees that the branch currents sum to the incoming current; how they split depends on the branch resistances.
Extra: An equal split occurs only when both branches have equal resistance across the same voltage.

---

Q: [Ch03 / Loop Rule] Why does the sum of voltage changes around any closed loop in steady DC equal zero?
A: The electric field in the circuit is conservative in steady DC, so returning to the starting point gives zero net potential change.
Extra: The rule breaks when changing magnetic flux threads the loop (ch05).

---

Q: [Ch03 / Loop Rule Signs] When you walk around a loop against the assumed current direction through a resistor, what is the sign of the voltage change?
A: +IR.
Extra: Walking against the current climbs potential; the resistor is not "always −IR."

---

Q: [Ch03 / Loop Rule Signs] What determines the sign of a battery's contribution in a loop equation?
A: Which terminal you enter first: − to + gives $+\mathcal{E}$, + to − gives $-\mathcal{E}$.
Extra: The assumed current direction sets resistor signs, not battery signs.

---

Q: [Ch03 / Loop Rule Transfer] You move the ground symbol to a different node in a circuit. What changes and what doesn't?
A: Every node voltage shifts by the same amount; all voltage differences and currents stay the same.
Extra: Ground is just the 0 V reference, and a dead-end ground connection carries no current.

---

Q: [Ch03 / Series vs Parallel] What is the node-based test for series versus parallel, instead of judging by how the drawing looks?
A: Series: the node between two elements touches nothing else, so they share one current. Parallel: both elements span the same two nodes, so they share one voltage.
Extra: Resistors drawn side by side can still be neither if their nodes differ.

---

Q: [Ch03 / Parallel Resistance] Why does adding another parallel branch lower the equivalent resistance?
A: It gives charge another path across the same V, so total current rises, and $R_{eq} = V/I_{total}$ falls.
Extra: Parallel $R_{eq}$ is below the smallest branch; series $R_{eq}$ is above the largest resistor.

---

Q: [Ch03 / Dividers Boundary] When does the simple voltage-divider formula give the wrong answer?
A: When the middle node also feeds a third branch (a load), because the two divider resistors no longer carry the same current.
Extra: Combine the load in parallel with the lower resistor first, then divide.

---

Q: [Ch03 / Current Divider] In a parallel pair, current through $R_1$ is $I_1 = I\,R_2/(R_1+R_2)$. Why is the *other* resistor on top?
A: Current favors the lower-resistance path, so a larger $R_2$ pushes more current into $R_1$.
Extra: Ten-second test: set $R_1 = 0$ and the formula gives $I_1 = I$, matching a wire that takes all the current.

---

Q: [Ch03 / Multi-Loop Strategy] Why can series-parallel reduction fail on a bridge circuit?
A: A bridge has no pair of elements that is purely in series or purely in parallel, so reduction stalls and you must write Kirchhoff equations.
Extra: Sources in several branches cause the same trouble.

---

Q: [Ch03 / Multi-Loop Counting] Why does a loop built by combining two earlier loops add no new equation?
A: Its voltage equation is a linear combination of the earlier ones, so it carries no independent information.
Extra: Independent equations number $(N-1) + (B-N+1) = B$, matching the $B$ branch currents.

---

Q: [Ch03 / Multi-Loop Checking] Your branch currents balance total delivered and absorbed power. Why is that not proof they are correct?
A: Power balance is a necessary check, not a sufficient one; a wrong solution can still satisfy it, so junction balances must be checked as well.
Extra: A negative current is not an error; it simply points opposite to your arrow.

---

Q: [Ch03 / Thévenin] When finding $R_{th}$, why does an ideal voltage source become a wire rather than an open circuit?
A: Setting its EMF to zero leaves zero voltage across it while it still passes any current, which is a wire.
Extra: An open circuit would instead model a zero-current source.

---

Q: [Ch03 / Thévenin Boundary] What is a Thévenin equivalent valid for, and what can it not tell you?
A: It reproduces the behavior seen at the chosen terminals, but not the currents or power inside the original network.
Extra: The load must be removed first to find $V_{th}$ and $R_{th}$.

---

Q: [Ch03 / Real Meters] A 10 MΩ voltmeter measures a node with $V_{th} = 5$ V and $R_{th} = 1$ MΩ. What does it read?
A: About 4.55 V.
Extra: $V_{read} = V_{th}R_m/(R_{th}+R_m) = 5\cdot10/11$; the meter loads the circuit when $R_m$ is not much greater than $R_{th}$.

---

Q: [Ch03 / RC Charging] Why does an RC capacitor charge quickly at first and then more slowly?
A: As $v$ rises, the resistor voltage $V - v$ falls, so the current falls and charge accumulates ever more slowly.
Extra: This feedback gives $dv/dt = (V-v)/RC$ and the exponential solution.

---

Q: [Ch03 / RC Boundary Behavior] How does an ideal capacitor behave at the start and at the end of a step-charging transient?
A: An uncharged capacitor initially acts like a wire (it passes current with $v = 0$); at steady state, with $v$ constant, it acts like an open circuit.
Extra: $i = C\,dv/dt$ is zero once $v$ stops changing.

---

Q: [Ch03 / RC Transfer] $R = 10$ kΩ, $C = 100\ \mu$F, uncharged, stepped to 5 V. What is $v$ at $t = 1$ s?
A: About 3.16 V.
Extra: $\tau = RC = 1$ s, so $v = 5(1 - e^{-1}) \approx 3.16$ V (63% of final).

---

Q: [Ch03 / Switching] Why is capacitor voltage continuous at a switch event while resistor voltages and currents can jump?
A: A sudden jump in $v_C$ would need infinite current via $i = C\,dv/dt$, so stored charge cannot change instantly.
Extra: Take $v(0^+) = v(0^-)$ from the old circuit, then solve the new circuit.

---

Q: [Ch03 / Switching Mistake] After you connect a discharge resistor across a charged capacitor, why is $v(0^+) = 0$ wrong?
A: The stored charge, and thus the voltage, is still there at that instant and drains only as current flows.
Extra: Use $v = v_f + (v_i - v_f)e^{-t/\tau}$ with $v_i = v(0^-)$.

---

Q: [Ch03 / Time Constant] After a switch changes the circuit, how do you find the new τ?
A: Set the sources to zero in the *new* circuit, find $R_{th}$ seen by the capacitor, then $\tau = R_{th}C$.
Extra: Reusing the original resistor's $RC$ ignores the rewired network.

---

Q: [Ch03 / Energy Accounting] When a capacitor charges from rest through a resistor from a battery V, where does the battery's energy $CV^2$ go, and does R matter?
A: Half is stored in the capacitor ($\tfrac12CV^2$) and half is dissipated as heat in the resistor, for any value of R.
Extra: R only sets how long it takes, and discharging dissipates $\tfrac12CV^2$ regardless of R.

---

Q: [Ch03 / RC Delay in Logic] Why does a gate's delay increase as its fan-out grows?
A: Each connected input adds capacitance in parallel, so the load $C_L = C_0 + NC_{in}$ increases, and $\tau = RC_L$ grows.
Extra: More charge must pass through the driver's resistance before the threshold is reached.

---

Q: [Ch03 / RC Delay Calculation] A driver with $R = 2\ \text{k}\Omega$ charges $C_L = 50$ fF. What is the 50% crossing delay?
A: About 69 ps.
Extra: $\tau = RC_L = 100$ ps and $t_{1/2} = \tau\ln2 \approx 0.69\tau$.

---

Q: [Ch03 / RC Delay Boundary] Why is gate delay linear in fan-out but not proportional to it?
A: The fixed term $C_0$ (wire and output capacitance) makes the delay line have a nonzero intercept: $t \propto R(C_0 + NC_{in})$.
Extra: Proportionality would require $C_0 = 0$.

---

Q: [Ch03 / RC Threshold] Why does raising the logic threshold from 50% to 90% lengthen the delay?
A: The exponential approaches V ever more slowly, so crossing a higher level takes longer: $t = -\tau\ln(1 - V_{th}/V)$.
Extra: The $\tau\ln2$ rule applies only to a 50% threshold with a single RC pair and a sharp input step.
