---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / Superposition] Why can two equal coherent sources of intensity $I_0$ produce $4I_0$ at a point rather than $2I_0$?
A: In phase, their amplitudes add to $2A$, and intensity scales as amplitude squared.
Extra: Energy is redistributed from dark regions, so the average over the pattern remains $2I_0$.

---

Q: [Ch08 / Coherence] Why do two equal incoherent sources give a steady average of $2I_0$ with no fringes?
A: $\Delta\varphi$ wanders, so the $\cos\Delta\varphi$ term in $I=2I_0(1+\cos\Delta\varphi)$ averages to zero.
Extra: A steady pattern needs a phase relationship that stays fixed over the observation time.

---

Q: [Ch08 / Phase difference] Two equal, in-phase coherent sources each give $I_0$ at $P$, and their path difference is $\lambda/3$. What is the total intensity?
A: $I_0$
Extra: $\Delta\varphi=2\pi/3$, so $\cos\Delta\varphi=-1/2$ and the two arrows add to the length of one.

---

Q: [Ch08 / Source phase] Two equal coherent sources are driven in antiphase. Is a point equidistant from them bright or dark?
A: Dark.
Extra: The source offset of $\pi$ remains even though the path difference is zero.

---

Q: [Ch08 / Refraction] Why does wavelength, but not frequency, change when light enters glass?
A: Crests cannot accumulate at the boundary, so $f$ is unchanged, while the lower speed makes $\lambda=v/f$ shorter.
Extra: For vacuum wavelength $\lambda_{\text{vac}}$, the wavelength in the material is $\lambda_{\text{vac}}/n$.

---

Q: [Ch08 / Wavefronts] What causes a ray to bend when light enters a slower medium at an angle?
A: One end of the wavefront slows first, which swivels the front and turns the ray toward the normal.
Extra: At normal incidence the whole front slows together, so there is no bend.

---

Q: [Ch08 / Total internal reflection] Why can total internal reflection occur going from glass to air but not from air to glass?
A: It requires passage into a faster, lower-index medium, where the refracted angle can reach $90^\circ$.
Extra: The conditions are $n_1>n_2$ and $\theta_1>\theta_c$, with $\sin\theta_c=n_2/n_1$.

---

Q: [Ch08 / Critical angle] Light in glass ($n=1.50$) meets water ($n=1.33$) at $70^\circ$ from the normal. What happens?
A: It is totally internally reflected.
Extra: $\theta_c=\arcsin(1.33/1.50)\approx62.5^\circ$, and $70^\circ$ exceeds it.

---

Q: [Ch08 / Young's double slit] Why do fringes spread apart when the slit separation $d$ is reduced?
A: A larger angle is needed to build the same path difference $d\sin\theta$.
Extra: In the small-angle, far-screen limit, $\Delta y=\lambda L/d$.

---

Q: [Ch08 / Young's large angle] In-phase slits have $d=1.5\ \mu\text{m}$, $\lambda=600$ nm and $L=2.0$ m. How far from the center is the first-order bright fringe?
A: About $0.87$ m.
Extra: $\sin\theta=0.40$ is too large for $\lambda L/d$ (which gives $0.80$ m), so use $y=L\tan\theta$.

---

Q: [Ch08 / Young's dark orders] What path difference produces the third dark fringe from the center for in-phase slits?
A: $5\lambda/2$
Extra: In $d\sin\theta=(m+\tfrac12)\lambda$ counting starts at $m=0$, so the third dark fringe has $m=2$.

---

Q: [Ch08 / Young's in water] What happens to fringe spacing when a whole double-slit setup is immersed in water?
A: It shrinks by a factor of about $n$.
Extra: The wavelength between slits and screen becomes $\lambda_{\text{air}}/n$ (small-angle case, taking $n_{\text{air}}\approx1$).

---

Q: [Ch08 / Thin film] Why does a very thin soap film in air look dark in reflection?
A: Only the top reflection flips phase, so the two reflected waves cancel when the extra travel is negligible.
Extra: "Equal path means bright" fails whenever the two reflections differ by one flip.

---

Q: [Ch08 / Reflection shifts] How does the relative phase flip differ between a soap film in air and an $n=1.38$ coating on $n=1.52$ glass?
A: The soap film has a relative flip; the coating does not, because both of its reflections flip.
Extra: A flip occurs on reflection from a higher-index medium, and only the difference between the two beams matters.

---

Q: [Ch08 / Antireflection coating] At normal incidence, what is the minimum coating thickness ($n=1.38$, on $n=1.52$ glass) that minimizes reflection of 550 nm light?
A: About 100 nm.
Extra: Both reflections flip, so cancellation needs $2nt=\lambda/2$, with $\lambda$ measured in air.

---

Q: [Ch08 / Single slit] Why is $a\sin\theta=\lambda$ a dark direction for one slit?
A: Contributions span a full $2\pi$ of phase, so their arrow chain closes to zero.
Extra: Equivalently, each point in one half cancels its partner $a/2$ away in the other half.

---

Q: [Ch08 / Single vs double slit] What does $m\lambda$ path difference signify across one slit of width $a$, compared with between two narrow slits separated by $d$?
A: Across one slit it gives a dark direction ($m\ne0$); between two in-phase slits it gives a bright one.
Extra: $a$ compares the edges of a continuum of sources, while $d$ compares two matching sources.

---

Q: [Ch08 / Slit width] Why does narrowing a single slit widen its far-field pattern?
A: A larger angle is needed to build a full wavelength of path difference across the smaller width.
Extra: The pattern also gets dimmer because less light passes through.

---

Q: [Ch08 / Central maximum] For $\lambda=600$ nm, $a=0.20$ mm and $L=1.5$ m, how wide is the central bright band?
A: $9.0$ mm
Extra: The width is $2\lambda L/a$, measured between the first dark points on both sides.

---

Q: [Ch08 / Grating sharpness] Why does illuminating more slits narrow the principal maxima without moving them?
A: A smaller phase drift per slit now closes the phasor loop, while the in-step condition $d\sin\theta=m\lambda$ is unchanged.
Extra: At fixed slit design and incident intensity per slit, width scales as $1/N$ and peak intensity as $N^2$.

---

Q: [Ch08 / Grating orders] A 500 line/mm grating is lit head-on with 600 nm light. How many principal maxima directions are possible, including the center?
A: Seven.
Extra: $d/\lambda\approx3.33$, so $m$ runs from $-3$ to $+3$.

---

Q: [Ch08 / Missing orders] In a grating with $d=4a$, why is the fourth order missing?
A: The grating maximum falls on the first zero of the single-slit envelope.
Extra: Each slit sends no light there, so adding the slits in step still gives zero.

---

Q: [Ch08 / Resolution] Why can't extra magnification separate two stars whose diffraction blurs are unresolved?
A: It enlarges the overlapping blurs without adding angular separation relative to their width.
Extra: For a diffraction-limited circular aperture, a larger $D$ or shorter $\lambda$ reduces $\theta_{\min}\approx1.22\lambda/D$.

---

Q: [Ch08 / Regime diagnosis] Why can a 3000 km power line at 60 Hz not be treated as a simple lumped circuit?
A: Its length is comparable to the roughly 5000 km wavelength, so phase varies along it.
Extra: The test is size relative to wavelength, not whether the frequency sounds low.

---

Q: [Ch08 / Quasi-static boundary] Why doesn't $d\ll\lambda$ justify ignoring induced EMF?
A: It makes propagation delay negligible, but changing magnetic flux can still induce an EMF.
Extra: Quasi-static circuits are not static, so inductance may still matter.

---

Q: [Ch08 / Switching transient] A battery is connected by a switch to a series RL circuit with no initial current. What is the current just after closing?
A: Zero.
Extra: Inductor current cannot jump with finite voltage; it then rises toward $V/R$ with $\tau=L/R$.

---

Q: [Ch08 / Answer audit] A student writes $\Delta y=dL/\lambda$, which has units of length. Which limit in $\lambda$ exposes the error?
A: As $\lambda\to0$ the formula diverges, although the fringe spacing should shrink to zero.
Extra: Correct units cannot detect an inverted dimensionless ratio such as $d/\lambda$.
