---
deck: Learning::physics_02_electromagnetism_waves_circuits
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Magnetic Force on a Moving Charge] Why can a magnetic field change a charge's direction but never its speed?
A: The force is perpendicular to the velocity, so $\vec F_B\cdot\vec v=0$ and the field does zero work.
Extra: With no work done, $\Delta K=0$ and $|\vec v|$ is constant. Only the $q\vec E$ term of the Lorentz force can change kinetic energy.

---

Q: [Ch4 / Magnetic Force on a Moving Charge] A proton sits at rest in a strong, steady, uniform $\vec B$. Does it feel a magnetic force, and why?
A: No. $\vec F_B=q\vec v\times\vec B=0$ when $v=0$.
Extra: A steady $\vec B$ acts only on motion relative to the frame in which $\vec B$ is measured.

---

Q: [Ch4 / Magnetic Force on a Moving Charge] Contrast: does the magnetic force push a charge along $\vec B$ toward a pole, as an electric force would push along $\vec E$?
A: No. $\vec F_B\perp\vec B$, so it has no component along $\vec B$.
Extra: A velocity component parallel to $\vec B$ feels no force and is unchanged.

---

Q: [Ch4 / Magnetic Force on a Moving Charge] An electron moves in $+\hat x$ through $\vec B$ in $+\hat z$. Which way is the force?
A: $+\hat y$.
Extra: $\hat x\times\hat z=-\hat y$ for a positive charge, and $q<0$ flips it to $+\hat y$.

---

Q: [Ch4 / Magnetic Force on a Moving Charge] A charge $q\neq0$ is in a region where $B\neq0$. Name the two cases where $\vec F_B=0$ anyway.
A: $v=0$, or $\vec v$ parallel or antiparallel to $\vec B$ (so $\sin\theta=0$).
Extra: Only the component of $\vec v$ perpendicular to $\vec B$ contributes to the force.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] Why is the orbit radius of a charge moving perpendicular to $\vec B$ equal to $r=mv/(qB)$?
A: The magnetic force is the only force toward the center, so $qvB=mv^2/r$.
Extra: This holds for $v\perp\vec B$ and $v\ll c$.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] Why does the orbital period $T=2\pi m/(qB)$ not depend on the particle's speed?
A: Radius grows in proportion to $v$, so the longer circle is covered at a proportionally higher speed and $v$ cancels in $T=2\pi r/v$.
Extra: This is why a cyclotron's fixed-frequency drive stays in step as particles speed up.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] Two singly charged ions are accelerated through the same $\Delta V$ and enter the same $\vec B$. One is 4 times heavier. What is the ratio of their orbit radii?
A: The heavier ion's radius is 2 times larger.
Extra: $v=\sqrt{2q\Delta V/m}$ gives $r=\frac1B\sqrt{2m\Delta V/q}$, so $r\propto\sqrt m$.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] Why does a charge pass through crossed $\vec E$ and $\vec B$ undeflected only if $v=E/B$?
A: Then the electric and magnetic forces cancel: $qE=qvB$.
Extra: This also requires the two forces to point in opposite directions. Reversing either field direction breaks the cancellation.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] A velocity selector is tuned so a proton passes straight through. Does an electron with the same speed also pass straight through?
A: Yes.
Extra: Flipping the sign of $q$ reverses both $q\vec E$ and $q\vec v\times\vec B$, and the cancellation $qE=qvB$ has no dependence on $q$ or $m$.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] A charge enters a uniform $\vec B$ with velocity at angle $\theta$ to $\vec B$. What sets the helix radius and what sets the pitch?
A: Radius uses $v_\perp=v\sin\theta$: $r=mv\sin\theta/(qB)$. Pitch is $v_\parallel T=v\cos\theta\,(2\pi m/qB)$.
Extra: The parallel component is unchanged because the force has no component along $\vec B$.

---

Q: [Ch4 / Circles, Helices & Crossed Fields] Contrast: in a region with both $\vec E$ and $\vec B$, which field can change a particle's kinetic energy?
A: Only $\vec E$.
Extra: The magnetic force is always perpendicular to $\vec v$ and does no work, so $\vec B$ only redirects.

---

Q: [Ch4 / Forces & Torques on Current Loops] A closed current loop in a uniform $\vec B$ feels zero net force but a nonzero torque. Why?
A: Forces on opposite sides are equal and opposite, but their lines of action are separated.
Extra: This needs a closed loop in a uniform field. A non-uniform field gives unequal side forces and a net push.

---

Q: [Ch4 / Forces & Torques on Current Loops] A 100-turn coil of area $0.02\ \text{m}^2$ carries $0.5\ \text{A}$ in $B=0.4\ \text{T}$ with its normal perpendicular to $\vec B$. What torque acts on it?
A: $0.4\ \text{N·m}$.
Extra: $\mu=NIA=1\ \text{A·m}^2$, and $\tau=\mu B\sin 90^\circ$ is the maximum torque.

---

Q: [Ch4 / Forces & Torques on Current Loops] Contrast: loop with $\vec\mu$ parallel to $\vec B$ versus antiparallel. Which equilibrium is stable?
A: Parallel is stable and antiparallel is unstable.
Extra: Both have $\vec\tau=\vec\mu\times\vec B=0$. For a small tilt from parallel, $\vec\tau$ turns the loop back toward $\vec B$. From antiparallel, it turns the loop further away.

---

Q: [Ch4 / Forces & Torques on Current Loops] Why does a DC motor need a commutator?
A: Past alignment with $\vec B$ a fixed current would reverse the torque, and the commutator reverses the coil current each half turn to keep the torque in one sense.
Extra: Without it the coil would just oscillate about the aligned position.

---

Q: [Ch4 / Currents Make Fields: Biot–Savart] How does the direction of $\vec B$ around a long straight wire differ from $\vec E$ around a long line of charge?
A: $\vec B$ circles the wire (perpendicular to both the current and the radial direction), while $\vec E$ points radially.
Extra: $d\vec B\propto I\,d\vec\ell\times\hat r$ is perpendicular to both factors, so it cannot be radial.

---

Q: [Ch4 / Currents Make Fields: Biot–Savart] Why do two parallel wires with currents in the same direction attract?
A: The field of wire 1 at wire 2 points so that $I_2\vec L\times\vec B_1$ points toward wire 1.
Extra: This is opposite to "like repels like" for charges. Antiparallel currents repel.

---

Q: [Ch4 / Currents Make Fields: Biot–Savart] Two long parallel wires are $0.1\ \text{m}$ apart and carry $10\ \text{A}$ and $20\ \text{A}$ in the same direction. What is the force per unit length?
A: $4\times10^{-4}\ \text{N/m}$, attractive.
Extra: $F/L=\mu_0I_1I_2/(2\pi D)$ with $D$ the wire separation, which here plays the role of $s$ in the single-wire field.

---

Q: [Ch4 / Currents Make Fields: Biot–Savart] Why does a straight wire segment pointing directly at the field point contribute nothing to $\vec B$ there?
A: $d\vec\ell\parallel\hat r$ makes $d\vec\ell\times\hat r=0$.
Extra: In a bent-wire problem, only the arcs and the segments not aimed at the point contribute.

---

Q: [Ch4 / Currents Make Fields: Biot–Savart] What is $B$ at the center of a semicircular arc of radius $R$ carrying current $I$?
A: $\mu_0I/(4R)$.
Extra: The arc formula $\mu_0I\phi/(4\pi R)$ with $\phi=\pi$. A full loop ($\phi=2\pi$) gives $\mu_0I/(2R)$, with no $\pi$ in the denominator.

---

Q: [Ch4 / Ampère's Law & Solenoids] Ampère's law holds for every current configuration. Why can't you use it to find $B$ near a single square current loop?
A: There is no symmetry that lets $B$ be pulled out of $\oint\vec B\cdot d\vec\ell$ as a constant.
Extra: Use Ampère only when symmetry fixes the field's shape, and Biot–Savart otherwise.

---

Q: [Ch4 / Ampère's Law & Solenoids] How does a rectangular Ampère loop show that $B=\mu_0nI$ inside a long ideal solenoid?
A: With one side of length $L$ inside and the rest outside where $B\approx0$, $BL=\mu_0(nL)I$.
Extra: $n$ is turns per metre. Using the total turn count $N$ in its place gives the wrong units.

---

Q: [Ch4 / Ampère's Law & Solenoids] A solenoid has 500 turns over $25\ \text{cm}$ and carries $2\ \text{A}$. What is $B$ inside?
A: About $5\times10^{-3}\ \text{T}$.
Extra: $n=500/0.25=2000\ \text{m}^{-1}$, so $B=\mu_0nI\approx5.0\ \text{mT}$.

---

Q: [Ch4 / Ampère's Law & Solenoids] Inside a solid cylindrical wire of radius $R$ carrying uniform total current $I$, what is $B$ at radius $r<R$?
A: $B=\mu_0Ir/(2\pi R^2)$.
Extra: The circle encloses only $I(r^2/R^2)$, not the total $I$. Using the total is the usual error.

---

Q: [Ch4 / Ampère's Law & Solenoids] Why is the steady-current form of Ampère's law inadequate for a wire that charges a capacitor?
A: A loop around the wire can bound one surface that the current pierces and another that passes through the gap, giving different $I_{\text{enc}}$ for the same circulation.
Extra: This inconsistency signals that the law is incomplete for time-varying situations.

---

Q: [Ch4 / Magnetic Flux, No Monopoles & Magnets] Why is $\oint\vec B\cdot d\vec A=0$ for every closed surface, unlike $\oint\vec E\cdot d\vec A$ around a charge?
A: There is no free magnetic charge, and $\vec B$ lines close on themselves, so whatever enters a closed surface also leaves.
Extra: Net electric flux is nonzero only because isolated $\vec E$ sources exist. The zero result applies to closed surfaces only.

---

Q: [Ch4 / Magnetic Flux, No Monopoles & Magnets] What happens when you cut a bar magnet in half?
A: You get two complete magnets, each with its own N and S faces.
Extra: A ferromagnet is aligned atomic dipoles, so cutting separates groups of dipoles and cannot isolate a pole.

---

Q: [Ch4 / Magnetic Flux, No Monopoles & Magnets] A flat coil of area $0.05\ \text{m}^2$ sits in a uniform $0.2\ \text{T}$ field, with $\vec B$ at $60^\circ$ to the area normal. What is the flux?
A: $5\times10^{-3}\ \text{Wb}$.
Extra: $\Phi_B=BA\cos\theta=0.2\times0.05\times0.5$. The angle is measured to the normal, not to the surface.

---

Q: [Ch4 / Magnetic Flux, No Monopoles & Magnets] Contrast: do magnetic field lines start at a magnet's N pole and end at its S pole?
A: No. Outside the magnet they run N to S, but inside it they continue S to N, forming closed loops.
Extra: Closed loops are the pictorial form of $\oint\vec B\cdot d\vec A=0$.
