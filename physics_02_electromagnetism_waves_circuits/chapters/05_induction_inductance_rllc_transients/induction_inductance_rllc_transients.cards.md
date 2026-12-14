---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch05]
status: draft
---

<!-- Review flags on two source anchors (cards below avoid or correct them):  
1. Lenz: "opposition cannot cancel the change" is not general. A superconducting loop holds its flux constant.  
2. Mutual inductance: M = N2Φ21/i1 holds for any coupling. Full flux linkage is only needed if you take Φ21 to equal coil 1's own flux per turn. -->

Q: [Ch05 / Faraday] Coil A sits in a steady 2 T field. Identical coil B sits in a weak field that is slowly rising. Both are at rest. Which has an EMF?
A: Only coil B.
Extra: EMF depends on $d\Phi/dt$, not on how large $\Phi$ is.

---

Q: [Ch05 / Faraday] At the instant the flux through a loop reaches a smooth maximum, what is the induced EMF?
A: Zero.
Extra: EMF is set by the slope of the $\Phi(t)$ graph, and the slope is zero at a smooth peak.

---

Q: [Ch05 / Faraday] A flexible wire loop is squeezed flat in a steady, uniform field perpendicular to its plane. Why is there an EMF?
A: Its area shrinks, so the flux through it changes.
Extra: A change in $B$, $A$ or $\theta$ can each produce $d\Phi/dt$.

---

Q: [Ch05 / Faraday] A 200-turn coil of area $0.010\ \text{m}^2$ faces a field that falls uniformly from 0.50 T to 0.10 T in 0.20 s. What is $|\mathcal E|$?
A: 4.0 V.
Extra: $|\mathcal E| = NA\,|\Delta B/\Delta t|$; the average equals the instantaneous value here because the change is uniform.

---

Q: [Ch05 / Lenz] The field through a loop points into the page and is decreasing. Which way does the induced current flow, as you view the page?
A: Clockwise.
Extra: The induced field points into the page to oppose the loss of flux, not the external field itself.

---

Q: [Ch05 / Lenz] Why can't the force from an induced current speed up the magnet motion that caused it?
A: Motion would reinforce itself and create energy with no source.
Extra: Opposing the motion means mechanical energy must be spent to produce the $I^2R$ heat.

---

Q: [Ch05 / Lenz] A magnet falls through a thin metal ring with a narrow cut in it. Why is there essentially no magnetic braking?
A: There is an EMF, but no closed path for a sustained current.
Extra: Braking force acts through current; an intact ring would provide the path.

---

Q: [Ch05 / Eddy braking] A magnet falls in a conducting tube with drag $F = kv$. Nonmagnetic mass is added, doubling $m$. What happens to terminal speed?
A: It doubles.
Extra: $v_t = mg/k$ because the braking force must equal the weight; this assumes $F \propto v$.

---

Q: [Ch05 / Motional EMF] A bar of length $\ell$ moves at $v$ across field $B$, all three mutually perpendicular. What force on the carriers produces the EMF $B\ell v$?
A: The magnetic force $q\vec v \times \vec B$ along the bar.
Extra: Work per unit charge is $vB$ times length $\ell$; other orientations need the perpendicular components.

---

Q: [Ch05 / Motional EMF] A bar is pushed at constant speed along closed rails in a magnetic field. If magnetic force does no net work, where does the electrical energy come from?
A: From the external agent pushing against the magnetic drag.
Extra: $Fv = \mathcal E I = I^2R$ when there is no friction.

---

Q: [Ch05 / Motional EMF] A rigid loop translates without rotating, entirely inside a uniform, steady field. Why is its net EMF zero even though its sides cut field lines?
A: The motional EMFs on opposite parts of the loop cancel.
Extra: Equivalently, the flux through the loop is not changing.

---

Q: [Ch05 / Generator] At what orientation of a rotating coil is the EMF at its peak?
A: When the coil's plane is parallel to $\vec B$ (flux is zero).
Extra: Flux goes as $\cos\omega t$, so its rate of change, $\sin\omega t$, peaks where flux crosses zero.

---

Q: [Ch05 / Generator] A 100-turn coil of area $0.050\ \text{m}^2$ spins at 5.0 rev/s in a 0.20 T field, about an axis perpendicular to $\vec B$. What is the peak EMF?
A: About 31 V.
Extra: $NBA\omega$ with $\omega = 2\pi(5.0)$ rad/s; using 5.0 directly is the classic error.

---

Q: [Ch05 / Induced E field] A loop is at rest while the field through it changes. What drives the charges around it?
A: An induced electric field.
Extra: The magnetic force $q\vec v\times\vec B$ cannot start charges that are at rest.

---

Q: [Ch05 / Induced E field] A long solenoid's field is changing. Why can there be an electric field outside it, where $B \approx 0$?
A: A circular path out there still encloses changing flux.
Extra: $E = \dfrac{a^2}{2r}\left|\dfrac{dB}{dt}\right|$ for $r>a$, with or without a wire present.

---

Q: [Ch05 / Induced E field] For a solenoid of radius $a$ with changing field, how does $E$ at $r=a/2$ compare with $E$ at $r=2a$?
A: They are equal.
Extra: $E \propto r$ inside and $\propto 1/r$ outside; both points give $\frac{a}{4}\left|dB/dt\right|$.

---

Q: [Ch05 / Induced E field] Why can't a single-valued potential $V$ describe an induced electric field?
A: The work per charge around a closed loop is not zero.
Extra: A single-valued $V$ would have to return to the same value after one lap.

---

Q: [Ch05 / Non-conservative circuits] A ring of $100\ \Omega$ and $900\ \Omega$ in series surrounds a solenoid with loop EMF 1.0 V. A voltmeter routed beside the $100\ \Omega$ side reads $+0.10$ V between the two junctions. What does one with the same lead polarity, routed beside the $900\ \Omega$ side, read?
A: $-0.90$ V.
Extra: The two routes enclose the changing flux between them, so the readings differ by the full 1.0 V.

---

Q: [Ch05 / Inductance] An ideal inductor carries a large, steady current. What is the voltage across it?
A: Zero.
Extra: $v = L\,di/dt$; an inductor opposes changes in current, not current itself.

---

Q: [Ch05 / Inductance] A long solenoid's turns are doubled at the same length and area. Why does $L$ become 4 times as large?
A: Each amp makes twice the flux, and that flux links twice as many turns.
Extra: $L = \mu_0N^2A/\ell$ assumes a long air-core coil.

---

Q: [Ch05 / Inductance] The current through an ideal inductor is decreasing. Which end is at higher potential: where current enters or where it leaves?
A: Where it leaves.
Extra: The coil acts to keep the current going, so potential rises along the current direction.

---

Q: [Ch05 / Magnetic energy] The current in a constant inductance doubles. By what factor does its stored energy grow?
A: 4.
Extra: $U = \tfrac12LI^2$; a saturating core breaks the constant-$L$ assumption.

---

Q: [Ch05 / Mutual inductance] Why does moving a second coil farther from the first usually reduce $M$?
A: Less of the first coil's flux threads the second.
Extra: $M = N_2\Phi_{21}/i_1$, where $\Phi_{21}$ is only the flux that actually passes through coil 2.

---

Q: [Ch05 / RL transients] Why can't an inductor's current jump when a switch changes state?
A: A jump would require infinite $di/dt$, hence infinite voltage.
Extra: So $i(0^+) = i(0^-)$, while the inductor's voltage may jump.

---

Q: [Ch05 / RL transients] An uncharged ideal inductor and a resistor are switched in series onto a battery $V$. What is the inductor voltage at $0^+$?
A: $V$.
Extra: The current is still zero, so the resistor drops nothing.

---

Q: [Ch05 / RL vs intuition] In a series RL circuit, what does increasing $R$ do to the transient's duration?
A: Shortens it.
Extra: $\tau = L/R$, where $R$ is the resistance seen by the coil.

---

Q: [Ch05 / Inductive kick] A 12 V supply drives 0.50 A through a coil with a low-side switch. A $200\ \Omega$ resistor is connected across the coil. What is the switch voltage just after opening?
A: 112 V.
Extra: The switch sees the 12 V supply plus the $I_0R = 100$ V kick.

---

Q: [Ch05 / Flyback diode] A flyback diode across a coil is installed backwards. What goes wrong when the switch closes?
A: The diode conducts and shorts the supply.
Extra: Correctly oriented, it is reverse-biased while the supply drives the coil and conducts only after opening.

---

Q: [Ch05 / RL energy] A charged-up coil decays through two series resistors with no source. Why does the larger resistor receive more of the energy?
A: Both carry the same current, so power $i^2R$ is proportional to $R$.
Extra: The energy from $\tfrac12LI_0^2$ therefore splits in the ratio $R_1:R_2$.

---

Q: [Ch05 / LC oscillation] In an ideal LC loop, why is the current at its maximum when the capacitor is empty?
A: All the energy is then in the inductor.
Extra: The coil's current cannot stop abruptly, so it goes on to recharge the capacitor with reversed polarity.

---

Q: [Ch05 / LC timing] A charged $1.0\ \mu\text F$ capacitor is connected to an ideal 10 mH coil. How long until the current first peaks?
A: About 0.16 ms.
Extra: This is a quarter period, $\frac{\pi}{2}\sqrt{LC}$.

---

Q: [Ch05 / Damped RLC] In a lightly damped series RLC, why does the energy envelope decay twice as fast as the charge amplitude?
A: Energy goes as amplitude squared.
Extra: Squaring $e^{-Rt/2L}$ gives $e^{-Rt/L}$.

---

Q: [Ch05 / Damped RLC] A series circuit has $L = 10$ mH, $C = 1.0\ \mu\text F$ and $R = 500\ \Omega$. Does the discharging capacitor's voltage oscillate?
A: No.
Extra: $R$ exceeds the series threshold $2\sqrt{L/C} = 200\ \Omega$.
