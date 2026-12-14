---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Displacement Current] Why does Ampère's law without the $I_d$ term fail for a charging capacitor, and what does adding $I_d$ restore?
A: Two surfaces spanning the same loop (one cut by the wire, one bulging through the gap) would give different $I_{enc}$; $I_d$ makes the total $I+I_d$ the same for any spanning surface.
Extra: Wire current charges the plates, so $E$ in the gap grows and $\varepsilon_0\,d\Phi_E/dt$ equals the wire current, closing the gap in the bookkeeping.

---

Q: [Ch7 / Displacement Current] In an ideal circular-plate capacitor, how does $B$ vary with distance $r$ from the axis inside versus outside the plate radius?
A: $B\propto r$ inside the plate radius and $B\propto 1/r$ outside.
Extra: Inside, the loop encloses only a fraction of the flux ($I_d\propto r^2$, circumference $\propto r$); outside, the loop encloses all of it, so $B$ falls as $1/r$ like a wire.

---

Q: [Ch7 / Displacement Current] A capacitor holds a very strong but perfectly steady $E$ in its gap. What is $I_d$, and why?
A: Zero.
Extra: $I_d$ depends on the rate of change $d\Phi_E/dt$, not on the strength of $E$.

---

Q: [Ch7 / Maxwell's Four Laws] Which source term does each circulation law add: what produces circulation of $\vec E$ and what produces circulation of $\vec B$?
A: $\vec E$ circulation is produced by the rate of change of $B$ flux; $\vec B$ circulation is produced by current plus the rate of change of $E$ flux.
Extra: Both laws are statements about the same instant, tying a loop integral to a flux rate, not a sequence of one field "taking a turn" creating the other.

---

Q: [Ch7 / Maxwell's Four Laws] Why does Gauss's law for $\vec B$ (zero net flux) not mean $\vec B$ is zero on a closed surface?
A: Zero net flux means field lines entering and leaving cancel, not that the field vanishes anywhere.
Extra: This is the general lesson that zero flux or circulation means the sum cancels, not that the field is absent.

---

Q: [Ch7 / Maxwell's Four Laws] Which two of Maxwell's laws combine to give charge conservation?
A: Gauss's law for $\vec E$ (law 1) and the Ampère-Maxwell law (law 4).
Extra: Taking the divergence of the Ampère-Maxwell law and substituting $\nabla\cdot\vec E=\rho/\varepsilon_0$ gives $\nabla\cdot\vec J+\partial\rho/\partial t=0$; this is exactly what $I_d$ was added to guarantee.

---

Q: [Ch7 / Maxwell's Four Laws] How does Faraday's law reduce to Kirchhoff's voltage law in a circuit, and under what condition?
A: When the $B$ flux through the circuit is steady, $d\Phi_B/dt=0$, so $\oint\vec E\cdot d\vec l=0$ and the voltage drops around a loop sum to zero.
Extra: KVL is a special case; with a changing $B$ flux through the loop (e.g. an inductor's field), it gets a nonzero EMF term.

---

Q: [Ch7 / Maxwell's Four Laws] A highly symmetric charge distribution lets you solve Gauss's law easily. Does symmetry make the law true?
A: No; symmetry only lets you extract $E$ from the integral, while the law holds for every closed surface regardless.
Extra: All four laws hold everywhere at all times, and symmetry is a solving shortcut, not a condition for validity.

---

Q: [Ch7 / Traveling Waves] What is the effect of replacing $x$ by $x-vt$ in a shape function $f(x)$?
A: The shape slides rightward at speed $v$ without changing form.
Extra: The value of $f$ at the position $x=x_0+vt$ at time $t$ equals its original value at $x_0$, so every feature moves rigidly; $x+vt$ slides it leftward.

---

Q: [Ch7 / Traveling Waves] A wave with fixed phase $kx-\omega t$: why is the crest speed $\omega/k$?
A: A crest sits at constant phase, so $k\,dx=\omega\,dt$, giving $dx/dt=\omega/k$.
Extra: Using $k=2\pi/\lambda$ and $\omega=2\pi\nu$ turns this into $v=\lambda\nu$.

---

Q: [Ch7 / Traveling Waves] If you double a rope-wave source's frequency while the rope is unchanged, what happens to speed and wavelength?
A: Speed is unchanged and wavelength halves.
Extra: The medium (tension, mass per length) sets $v$; the source sets $\nu$; then $\lambda=v/\nu$ follows.

---

Q: [Ch7 / Traveling Waves] Contrast what $\lambda$ and $T$ each measure in a traveling wave.
A: $\lambda$ is crest-to-crest distance in a snapshot at fixed time; $T$ is the time for one full oscillation of a single piece of medium at a fixed spot.
Extra: One is spatial, one temporal; they connect through $v=\lambda/T$.

---

Q: [Ch7 / Traveling Waves] Does the rope itself travel along with a pulse moving down it?
A: No; each piece oscillates in place and only the pattern travels.
Extra: For $f(x-vt)$, a piece's up-down velocity is $-v$ times the local slope, so pieces move only vertically while the shape moves horizontally.

---

Q: [Ch7 / Traveling Waves] When does the "unchanging shape" picture $f(x-vt)$ fail to describe a real wave?
A: In dispersive or lossy media, where different frequencies travel at different speeds or the amplitude decays.
Extra: The rigid-slide form requires one speed for every component of the shape and negligible loss.

---

Q: [Ch7 / From Maxwell to Light] Why must $E_0=vB_0$ and $B_0=\mu_0\varepsilon_0 vE_0$ both hold for a front moving at $v$, and what does that force?
A: The moving front changes $\Phi_B$ through one loop (Faraday) and $\Phi_E$ through another (Ampère-Maxwell); both conditions together force $v^2=1/\mu_0\varepsilon_0$, so $v=c$.
Extra: Combining them eliminates $E_0/B_0$, leaving one allowed speed, which is a prediction from purely electric and magnetic constants.

---

Q: [Ch7 / From Maxwell to Light] In a vacuum EM plane wave, do $E$ and $B$ alternate (one peaks as the other vanishes), or peak together?
A: They peak and vanish together, in phase.
Extra: With $E=cB$ and equal energy density in each field, the two share the same shape at every point; the mutual-creation picture of alternating fields is wrong.

---

Q: [Ch7 / From Maxwell to Light] What gives the propagation direction of a vacuum EM wave in terms of its fields?
A: The direction of $\vec E\times\vec B$.
Extra: This is the direction of energy flow; $\vec E$, $\vec B$, and travel direction are mutually perpendicular.

---

Q: [Ch7 / From Maxwell to Light] What is the relation between $E$ and $B$ magnitudes in a vacuum wave, and how does $c$ follow from the constants?
A: $E=cB$, with $c=1/\sqrt{\mu_0\varepsilon_0}\approx3.00\times10^8$ m/s.
Extra: This holds for flat-front waves in vacuum far from sources, and it is not a general relation between $E$ and $B$ in circuits or near sources.

---

Q: [Ch7 / Sources of Radiation] Why does a charge moving at constant velocity not radiate, while a circling charge does?
A: Radiation requires acceleration; constant velocity involves no acceleration, whereas circular motion continuously changes the velocity's direction.
Extra: The same rule explains why steady current does not radiate and oscillating current does.

---

Q: [Ch7 / Sources of Radiation] A charge oscillates at 100 MHz. What is the frequency and wavelength of the wave it emits, and why does the frequency match?
A: 100 MHz and $\lambda=c/f=3$ m.
Extra: The emitted field follows the charge's motion cycle by cycle, so the wave frequency equals the oscillation frequency.

---

Q: [Ch7 / Sources of Radiation] Transfer: What rod length does an efficient FM antenna at 100 MHz use for each half of a dipole, and why?
A: About 0.75 m per rod, since the dipole should be about $\tfrac12\lambda=1.5$ m total.
Extra: An antenna radiates efficiently when its length is comparable to $\tfrac12\lambda$.

---

Q: [Ch7 / Sources of Radiation] Contrast radio waves and visible light: what differs and what is the same?
A: Both are the same kind of EM wave traveling at $c$; they differ only in frequency (and thus wavelength).
Extra: Higher $f$ means shorter $\lambda$ since $\lambda=c/f$; the spectrum is one continuum.

---

Q: [Ch7 / Sources of Radiation] Why is the spectrum order by frequency the reverse of the order by wavelength?
A: Since $\lambda=c/f$, increasing $f$ decreases $\lambda$.
Extra: Low-to-high $f$ runs Radio, Microwave, Infrared, Visible, Ultraviolet, X-ray, Gamma.

---

Q: [Ch7 / Sources of Radiation] What phenomena does classical radiation from accelerating charges fail to explain?
A: Atomic line spectra and photon effects.
Extra: Classical theory handles antennas and macroscopic radiation; discrete emission and absorption require quantum treatment.

---

Q: [Ch7 / Energy Flow] Which way does EM energy flow, and how do you find it?
A: Along $\vec E\times\vec B$ (Poynting direction), found by the right-hand rule.
Extra: It matches the propagation direction for a wave in vacuum.

---

Q: [Ch7 / Energy Flow] If the electric-field amplitude $E_0$ of a wave doubles, what happens to its intensity, and why?
A: It quadruples.
Extra: $I\propto E_0^2$, since energy density scales as the square of the fields.

---

Q: [Ch7 / Energy Flow] Transfer: How do you get $E_0$ and $B_0$ from a given intensity $I$?
A: $E_{rms}=\sqrt{\mu_0cI}$, then $E_0=\sqrt2\,E_{rms}$, then $B_0=E_0/c$.
Extra: Mixing up $E_{rms}$ and $E_0$ is the usual factor-of-2 error in intensity problems.

---

Q: [Ch7 / Energy Flow] How does the intensity from an isotropic point source vary with distance, and how does the field amplitude vary?
A: Intensity falls as $1/r^2$ and amplitude falls as $1/r$.
Extra: With no absorption, the same total power $P$ crosses every enclosing sphere, so $I=P/4\pi r^2$ spreads over area $4\pi r^2$, and $I\propto E_0^2$ forces $E_0\propto1/r$.

---

Q: [Ch7 / Energy Flow] A beam of intensity $I$ hits area $A$. What force results if it is absorbed versus reflected, and why do they differ?
A: $IA/c$ if absorbed; $2IA/c$ if perfectly reflected.
Extra: Reflection reverses the light's momentum, so the momentum change is double that of absorption.

---

Q: [Ch7 / Energy Flow] In a circuit delivering power to a load, what actually carries the energy, and is $E=cB$ the way to find the fields?
A: The fields around the conductors carry it (Poynting flow), not electrons ferrying energy; and no, $E$ and $B$ must be found separately because $E=cB$ holds only for vacuum waves.
Extra: Energy flowing into a region is either stored in the fields or handed to charges there.

---

Q: [Ch7 / Polarization] Unpolarized light of intensity $I_u$ passes through one ideal polarizer. What is the transmitted intensity and why?
A: $I=\tfrac12 I_u$.
Extra: Averaged over all random polarization directions, $\cos^2\theta$ averages to $\tfrac12$.

---

Q: [Ch7 / Polarization] Why is Malus's law $I=I_0\cos^2\theta$ and not $I_0\cos\theta$?
A: The polarizer projects the field, giving $E=E_0\cos\theta$; intensity goes as the square of the field.
Extra: Malus's law needs linearly polarized input and ideal polarizers.

---

Q: [Ch7 / Polarization] Two crossed polarizers block all light. How can inserting a third polarizer between them at 45° let light through?
A: The middle sheet re-polarizes the light along 45°, giving a nonzero projection onto the last axis; the intensity becomes $\tfrac14$ of the intensity after the first polarizer.
Extra: At each sheet, the new direction is the sheet's axis, so each step applies $\cos^2$ to the angle from the previous sheet, not from the original.

---

Q: [Ch7 / Polarization] Contrast the claim "adding a polarizer can only dim light" with what actually happens.
A: Adding a polarizer in the middle of a crossed pair raises the transmission from zero to nonzero.
Extra: Each added sheet re-aligns the field direction, so the output depends on the angle chain, not just the number of sheets.
