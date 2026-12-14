---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Alternating Sources & RMS] Why is RMS defined as root of the mean of the square, rather than just the mean of the waveform?
A: Heating power goes as $v^2$, so you average the square to get average power, then take the root to return to volts.
Extra: The plain mean of a sinusoid over a whole cycle is zero, so it says nothing about heating.

---

Q: [Ch06 / Alternating Sources & RMS] Current in a resistor reverses every half cycle. Why does the resistor keep heating?
A: Voltage and current reverse together, so $p = vi$ stays positive at every instant.
Extra: Heating depends on $i^2R$, which has no sign.

---

Q: [Ch06 / Alternating Sources & RMS] Contrast: when does $V_\text{rms} = V_\text{peak}/\sqrt2$ hold, and what is the RMS of a symmetric square wave of amplitude $V_p$?
A: The $1/\sqrt2$ factor holds only for pure sinusoids. A symmetric square wave has $V_\text{rms} = V_p$.
Extra: The definition (root of mean square over whole cycles) works for any repeating waveform, but the factor depends on the shape.

---

Q: [Ch06 / Alternating Sources & RMS] Mains is labelled 230 V. What is the peak voltage, and why isn't it 230 V?
A: About 325 V, since 230 V is the RMS value and $230\sqrt2 \approx 325$ V.
Extra: Labelled mains values are RMS, the DC-equivalent heating voltage, not the peak.

---

Q: [Ch06 / Phasors] Two same-frequency sinusoids of amplitude 3 V and 4 V are $90^\circ$ apart. What is the amplitude of their sum, and why not 7 V?
A: 5 V. The phasors are perpendicular, so the amplitude is $\sqrt{3^2+4^2}$.
Extra: Peaks add directly only when the phase gap is $0^\circ$. In general $R^2 = A^2 + B^2 + 2AB\cos\Delta\varphi$.

---

Q: [Ch06 / Phasors] Why is the sum of two same-frequency sinusoids with a fixed phase gap another sinusoid at the same $\omega$?
A: Both phasors rotate at the same rate, so the angle between them stays constant and their vector sum rotates rigidly at $\omega$.
Extra: The vertical shadow of the rotating sum is the sum of the two shadows.

---

Q: [Ch06 / Phasors] On a phasor diagram, how do you decide which of two waves leads?
A: The arrow that is ahead in the counter-clockwise direction leads, because it reaches its peak earlier in time.
Extra: The angle is a timing offset within the cycle, not a spatial direction.

---

Q: [Ch06 / Phasors] Under what conditions does the phasor method fail?
A: It needs one common frequency, a linear sum, and steady state. Products, powers and beat patterns (different frequencies) are outside it.
Extra: Different frequencies make the angle between the arrows change with time, so the sum is no longer a single sinusoid.

---

Q: [Ch06 / Phasors] What quick check confirms a phasor-sum answer?
A: Evaluate at $\omega t = 0$ and compare with the sum of the original waves at that instant.
Extra: It catches mixed degrees and radians, peak versus RMS, and sine versus cosine errors.

---

Q: [Ch06 / Reactance] Why does a capacitor's current lead its voltage by $90^\circ$?
A: $i = C\,dv/dt$, and $dv/dt$ is largest at the voltage's zero-crossing, a quarter cycle before the voltage peak.
Extra: Current follows the slope of $v$, and the slope of a sine is a cosine, which is the same wave turned $90^\circ$ forward.

---

Q: [Ch06 / Reactance] Why does an inductor's current lag its voltage by $90^\circ$?
A: $v = L\,di/dt$, so the voltage tracks the rate of change of current. Current builds up only after the voltage has pushed on it, a quarter cycle later.
Extra: In an inductor, the voltage leads the current ("ELI"). Derive the sign first, then use the mnemonic.

---

Q: [Ch06 / Reactance] Contrast: how do $X_C$ and $X_L$ each change as frequency rises, and why?
A: $X_C = 1/(\omega C)$ falls, because faster voltage change means more capacitor current. $X_L = \omega L$ rises, because faster current change means more opposing EMF.
Extra: The opposite trends are what make a resonance crossing possible in an RLC circuit.

---

Q: [Ch06 / Reactance] A capacitor "blocks AC" — why is this a misconception?
A: It blocks constant (DC) voltage after charging, but it passes more current the faster the voltage changes.
Extra: Limits: at $\omega \to 0$ it acts as an open circuit, and at $\omega \to \infty$ as a wire.

---

Q: [Ch06 / Reactance] Why does an ideal capacitor or inductor dissipate no average power under AC?
A: With a $90^\circ$ shift, $p = vi$ is positive for half of each quarter-cycle pair and negative for the other half, so it averages to zero.
Extra: Energy sloshes between the source and the field. Only the in-phase (resistive) part dissipates.

---

Q: [Ch06 / Series RLC] In a series RLC circuit, why take current as the reference phasor at $0^\circ$?
A: The elements share the same current, so measuring every voltage angle from it makes $V_R$ at $0^\circ$, $V_L$ at $+90^\circ$ and $V_C$ at $-90^\circ$.
Extra: In a parallel circuit the shared quantity is voltage, so voltage becomes the reference instead.

---

Q: [Ch06 / Series RLC] Why is series impedance $Z = \sqrt{R^2 + (X_L - X_C)^2}$ and not $R + X_L + X_C$?
A: $X_L$ and $X_C$ are $180^\circ$ apart, so they subtract, and their net is perpendicular to $R$, so it combines with $R$ by Pythagoras.
Extra: The impedance triangle is the voltage triangle divided by the common current.

---

Q: [Ch06 / Series RLC] $R = 30\,\Omega$, $X_L = 80\,\Omega$, $X_C = 40\,\Omega$. Find $Z$ and say whether source voltage leads or lags the current.
A: $Z = \sqrt{30^2 + 40^2} = 50\,\Omega$. $\varphi = \arctan(40/30) \approx +53^\circ$, so the voltage leads (the circuit is inductive).
Extra: A positive $X_L - X_C$ gives positive $\varphi$. $Z$ ignores the sign but $\varphi$ needs it.

---

Q: [Ch06 / Series RLC] Can $V_L$ or $V_C$ exceed the source voltage in a series RLC circuit? Why doesn't this break the loop rule?
A: Yes. $V_L$ and $V_C$ are $180^\circ$ apart and largely cancel, so each can be larger than the source.
Extra: The loop rule holds for instantaneous voltages, and the arrows add as vectors, not as bare magnitudes.

---

Q: [Ch06 / Parallel AC] For parallel R, L, C branches, what is the reference phasor and how are the branch current arrows placed?
A: Voltage is the reference at $0^\circ$, since the branches share two nodes. $I_R$ points at $0^\circ$, $I_C$ points up (leads), and $I_L$ points down (lags).
Extra: The junction rule holds at every instant, and the arrow addition is its sinusoid form.

---

Q: [Ch06 / Parallel AC] $V = 10$ V rms across $R = 10\,\Omega$, $X_L = 5\,\Omega$, $X_C = 2.5\,\Omega$ in parallel. What is the source current?
A: $I_R = 1$ A, $I_L = 2$ A, $I_C = 4$ A. $I_s = \sqrt{1^2 + (4-2)^2} \approx 2.24$ A.
Extra: This is less than $1 + 2 + 4 = 7$ A. Plain addition of branch currents would be wrong.

---

Q: [Ch06 / Resonance] Why does current peak in a series RLC circuit at $\omega_0 = 1/\sqrt{LC}$?
A: There $X_L = X_C$, so the reactances cancel, $Z = R$ is at its minimum, and only $R$ limits the current.
Extra: The voltage and current are in phase at resonance ($\varphi = 0$).

---

Q: [Ch06 / Resonance] $L = 10$ mH and $C = 100$ nF in series. What is the resonant frequency?
A: $\omega_0 = 1/\sqrt{10^{-2}\times10^{-7}} \approx 3.16\times10^4$ rad/s, so $f_0 \approx 5.0$ kHz.
Extra: Divide $\omega_0$ by $2\pi$ to get Hz.

---

Q: [Ch06 / Resonance] Why does lowering the series resistance raise $Q$, and what happens to $V_L$ and $V_C$ at resonance?
A: $Q = X_0/R$, so smaller $R$ gives larger $Q$. The current is larger, so $V_L = V_C = QV$ can be far above the source voltage.
Extra: A high $Q$ also means a taller, narrower current peak.

---

Q: [Ch06 / Resonance] A series circuit resonates at 5 kHz with $Q = 50$. What is the bandwidth between half-power points?
A: $\Delta f = f_0/Q = 100$ Hz.
Extra: Half-power points are where the current falls to $I_{max}/\sqrt2$.

---

Q: [Ch06 / Resonance] Contrast: how does adding resistance change $Q$ in a series RLC versus a parallel RLC (resistor across $L$ and $C$)?
A: Series $R$ lowers $Q$ ($Q = X_0/R$) and broadens the peak. Parallel $R$ raises $Q$ ($Q = R/X_0$), so a larger parallel $R$ sharpens it.
Extra: In the parallel circuit the resistor is a leak that competes with the circulating $L$–$C$ current, and a larger $R$ leaks less.

---

Q: [Ch06 / Power Factor] Why can a circuit with large $V_{rms}I_{rms}$ still deliver little average power?
A: Only the resistive part dissipates, $P = V_{rms}I_{rms}\cos\varphi$. A large phase angle makes $\cos\varphi$ small.
Extra: The power factor is $\cos\varphi = R/Z = P/S$.

---

Q: [Ch06 / Power Factor] A load draws $S = 2$ kVA at a power factor of 0.8. What is the real power?
A: $P = S\cos\varphi = 1.6$ kW.
Extra: The formula assumes a single sinusoidal frequency and ideal reactive elements.

---

Q: [Ch06 / RC & RL Filters] For an RC circuit, which output gives a low-pass filter and which a high-pass? What about RL?
A: RC: across $C$ is low-pass, across $R$ is high-pass. RL: across $R$ is low-pass, across $L$ is high-pass.
Extra: The reasoning is the same in each case: which element's share of the voltage grows as frequency changes.

---

Q: [Ch06 / RC & RL Filters] What are the cutoff frequency and the output ratio, power and phase shift at cutoff for an RC low-pass?
A: $f_c = 1/(2\pi RC)$, ratio $0.707$, output power half of the passband value, phase shift $45^\circ$.
Extra: $\omega_c = 1/RC$. The $2\pi$ appears only in $f_c$.

---

Q: [Ch06 / RC & RL Filters] $R = 1.6\,\text{k}\Omega$ and $C = 100$ nF as a low-pass. What is $f_c$?
A: $f_c = 1/(2\pi\times1.6\times10^3\times10^{-7}) \approx 1.0$ kHz.
Extra: First compute $\tau = RC = 0.16$ ms, then $f_c = 1/(2\pi\tau)$.

---

Q: [Ch06 / RC & RL Filters] Why does $H_{LP}^2 + H_{HP}^2 = 1$ for an RC pair at every frequency?
A: The $V_C$ and $V_R$ phasors are perpendicular and sum to the source phasor, so their squares add by Pythagoras to the source squared.
Extra: Using $X_C/(R+X_C)$ for the ratio is the classic mistake, since it ignores the $90^\circ$ phase.

---

Q: [Ch06 / RC & RL Filters] A first-order RC low-pass is driven at $10f_c$. How strongly is it attenuated, and why isn't the output zero?
A: The ratio is $1/\sqrt{1+100} \approx 0.1$. It falls roughly as $f_c/f$ and never reaches zero.
Extra: A low-pass attenuates gradually. It does not "remove" everything above cutoff.

---

Q: [Ch06 / RC & RL Filters] What goes wrong with a filter formula if the load current is not negligible?
A: The load adds to the effective resistance (the Thévenin resistance is $R$ in parallel with the load). The cutoff shifts and the passband level drops.
Extra: A heavy load or a high source resistance invalidates the simple ratio formulas.

---

Q: [Ch06 / Transformers] Why is $V_2/V_1 = N_2/N_1$ for an ideal transformer?
A: The same changing flux threads every turn of both coils, so each turn has the same EMF and the voltage is proportional to the number of turns.
Extra: This is Faraday's law applied to both windings.

---

Q: [Ch06 / Transformers] When a load is connected to the secondary, why does the primary draw more current?
A: The secondary current produces flux opposing the original flux (Lenz), so the primary current must increase to restore the net flux, keeping $V_1I_1 = V_2I_2$.
Extra: It is an ideal-model power balance, so $I_2/I_1 = N_1/N_2$.

---

Q: [Ch06 / Transformers] Why does transmitting power at a tenfold higher voltage cut line losses a hundredfold?
A: For the same power $P$, the current is $I = P/V$ and falls tenfold. Loss is $I^2R_{line} = (P/V)^2R_{line}$, so it falls by $10^2$.
Extra: The limit is practical, not physical: very high voltage needs heavier insulation and larger clearances, so it is stepped down near homes.

---

Q: [Ch06 / Transformers] Why does a transformer not work on steady DC?
A: A steady flux has $d\Phi_B/dt = 0$, so no steady EMF is induced in the secondary.
Extra: It works only on a changing source, which is why AC mains are used for long-distance distribution.

---

Q: [Ch06 / Transformers] Name two real-transformer losses and one design fix for core heating.
A: Winding resistance ($I^2R$ heating) and core losses (eddy currents and domain flipping). Laminating the core into thin insulated sheets reduces eddy currents.
Extra: Leakage flux also makes the turns ratio only approximate. So $P_{in} > P_{out}$ strictly, even when efficiency is very high.
