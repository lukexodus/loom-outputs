---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Angular Kinematics] Why does a point on a rigid spinning disc move faster at larger r, even though ω is shared?
A: Because v = rω: the same angular rate carries the point around a bigger circle in the same time.
Extra: This needs a rigid body (one shared ω) and θ in radians.

---

Q: [Ch06 / Angular Kinematics] Contrast: for v = rω, what goes wrong if ω is given in rev/min and plugged in without conversion?
A: The result is off by a factor of 2π/60, because s = rθ, v = rω and a_t = rα only hold when θ is in radians.
Extra: The radian is a ratio of lengths (s/r), which is what lets r multiply cleanly into the angular quantity.

---

Q: [Ch06 / Angular Kinematics] A disc is speeding up. Why does a point on its rim have both an inward and a tangential acceleration component?
A: The inward part a_c = rω² changes the direction of velocity, while the tangential part a_t = rα changes its speed.
Extra: The two components are perpendicular, so the total magnitude is √(a_c² + a_t²).

---

Q: [Ch06 / Angular Kinematics] Transfer: a flywheel slows down while still spinning counterclockwise (taken as positive). What are the signs of ω and α, and why?
A: ω is positive and α is negative.
Extra: Signs follow one chosen turning direction, and a slowing body has α opposite to ω, exactly like a decelerating cart in 1D.

---

Q: [Ch06 / Angular Kinematics] Why does ω = ω₀ + αt hold, and when does it fail?
A: It holds because it is the same constant-slope graph argument that gave v = v₀ + at; it fails if α is not constant (the ω–t graph is not straight).
Extra: Slope = rate and area = change carry over directly from linear kinematics.

---

Q: [Ch06 / Torque] Why does only the component of F perpendicular to r contribute to torque?
A: Only that part can swing the rigid tip around the axis; the component along r just pushes toward or away from the axis.
Extra: This is why |τ| = rF sinθ = rF_⊥.

---

Q: [Ch06 / Torque] Why does sliding a force along its line of action leave its torque unchanged?
A: Torque depends only on the lever arm d (perpendicular distance from axis to the line of action), and sliding along the line does not change d.
Extra: Equivalently, r sinθ is the same for every point on the line.

---

Q: [Ch06 / Torque] Contrast: why can a very large force have zero torque?
A: If its line of action passes through the axis, d = 0, so τ = Fd = 0 no matter how large F is.
Extra: Torque depends on force size, direction and position together, not on force size alone.

---

Q: [Ch06 / Torque] The same force acts on a body, but the axis is moved. Why can the torque change?
A: Moving the axis changes r (and hence the lever arm d), so τ changes even though F is unchanged.
Extra: Torque is meaningful only about a stated axis.

---

Q: [Ch06 / Torque] Contrast: torque and work are both measured in N·m. Why must torque never be quoted in joules?
A: Torque needs no displacement and uses the part of F perpendicular to r; work needs displacement and uses the part of F parallel to it.
Extra: Same dimensions, different physical quantities, so use N·m for torque and J for work.

---

Q: [Ch06 / Torque] What does the signed form τ = r_xF_y − r_yF_x encode that |τ| = Fd does not?
A: The turning sense: positive means counterclockwise, negative means clockwise.
Extra: It equals the signed area of the parallelogram built from r and F.

---

Q: [Ch06 / Static Equilibrium] Transfer: a problem says an object is "at rest" with forces acting at different points. Which tool should you reach for first, and why?
A: An extended free-body diagram, showing where each force acts.
Extra: Position matters for torque, so a point-particle diagram loses the information you need.

---

Q: [Ch06 / Static Equilibrium] Contrast: why is ΣF = 0 not enough to guarantee a body stays at rest?
A: Equal and opposite forces applied at different points can still produce a net torque and spin the body.
Extra: Equilibrium needs ΣF_x = 0, ΣF_y = 0 and Στ = 0 together (steering wheel example).

---

Q: [Ch06 / Static Equilibrium] Why are you free to pick any pivot point (even empty space) when writing Στ = 0?
A: If forces balance and torques vanish about one point, they vanish about every point, so the choice is purely for convenience.
Extra: Pick the pivot where an unknown force acts to eliminate it from the equation.

---

Q: [Ch06 / Static Equilibrium] Transfer: a loaded beam rests on two supports and you have too many unknowns in one torque equation. What should you do?
A: Move the pivot to the line of action of one unknown force, which removes it from that equation.
Extra: Each support's load depends on where the load sits, so never assume each takes half.

---

Q: [Ch06 / Static Equilibrium] What condition on the support force identifies the "about to tip" case?
A: The normal force at the lifting support is zero.
Extra: Tipping starts exactly when that support stops carrying load.

---

Q: [Ch06 / Static Equilibrium] Contrast: at the "about to slip" limit versus below it, what is static friction?
A: At the limit f = μₛN; below it, friction is only as large as needed to hold equilibrium (f ≤ μₛN).
Extra: μₛN is a ceiling, not a value that friction always takes.

---

Q: [Ch06 / Static Equilibrium] Why is the distance along a leaning ladder the wrong lever arm for a force on it?
A: The lever arm must be perpendicular to the force's line of action, and the distance along the ladder generally is not.
Extra: Use d = r sinθ, or resolve the force into components perpendicular to r.

---

Q: [Ch06 / Moment of Inertia] Why does a single ball on a massless arm satisfy τ = mr²α?
A: Combining F = ma_t, a_t = rα and τ = Fr gives τ = (mrα)r = mr²α.
Extra: The r² is one factor of r from converting α to a_t and one from the lever arm.

---

Q: [Ch06 / Moment of Inertia] Why does moving mass farther from the axis raise I as r² rather than r?
A: A piece at larger r needs more force for the same α (∝ r) and applies it at a larger lever arm (∝ r), so doubling r quadruples its contribution.
Extra: Mass on the axis (r = 0) contributes nothing.

---

Q: [Ch06 / Moment of Inertia] Contrast: why is "a body has one moment of inertia" wrong?
A: I = Σmᵢrᵢ² depends on the axis, so a body has a different I for each axis.
Extra: A uniform rod has ML²/12 about its centre but ML²/3 about its end.

---

Q: [Ch06 / Moment of Inertia] Contrast: two discs have equal mass and radius, but one has its mass concentrated near the rim. Which has the larger I, and why?
A: The rim-concentrated one, because its mass sits at larger r and each piece contributes mr².
Extra: Equal mass does not imply equal I; the distribution matters.

---

Q: [Ch06 / Moment of Inertia] Why must the shape factor k in I = kMR² satisfy k ≤ 1 when all the mass lies within R of the axis?
A: Every piece has r ≤ R, so Σmr² ≤ MR²; the hoop (k = 1) puts all its mass at R and is the maximum.
Extra: This offers a quick sanity check: disc 1/2, solid sphere 2/5, hollow sphere 2/3, hoop 1.

---

Q: [Ch06 / Rotational Dynamics] Why does a massive pulley force T₁ ≠ T₂ on the two sides of the rope?
A: The pulley is speeding up, so it needs a net torque (T₁ − T₂)R = Iα, which requires different tensions.
Extra: An ideal massless pulley has I = 0, so equal tensions are allowed.

---

Q: [Ch06 / Rotational Dynamics] Contrast: when is Στ = 0 valid for a pulley, and when must you use Στ = Iα?
A: Στ = 0 only if α = 0 (static or constant ω); a pulley that is speeding up needs Στ = Iα.
Extra: Στ = Iα is the general law, and Στ = 0 is its special case.

---

Q: [Ch06 / Rotational Dynamics] Why can the pulley's effect be treated as an extra inertia I/R² in a straight-line equation?
A: Substituting α = a/R into (T₁ − T₂)R = Iα gives T₁ − T₂ = (I/R²)a, which looks like Newton's second law with mass I/R².
Extra: I/R² has units of kg, so a heavier-rimmed wheel acts like extra hanging mass.

---

Q: [Ch06 / Rotational Dynamics] Which link equation is easy to forget in a massive-pulley problem, and what goes wrong without it?
A: The no-slip link a = Rα; without it you have more unknowns than equations and α stays unsolved.
Extra: Write it as the last equation, with sign conventions matched to the actual motion.

---

Q: [Ch06 / Rotational Dynamics] Transfer: a hanging mass m accelerates downward on a rope wound around a solid disc pulley. Why is T = mg wrong, and what replaces it?
A: Because m is accelerating, the net force is nonzero; use mg − T = ma.
Extra: T = mg holds only when a = 0.

---

Q: [Ch06 / Rotational Dynamics] On a massive pulley driven by two hanging masses, which side has the larger tension?
A: The side the wheel is being driven from (the heavier mass's side) has the larger tension.
Extra: That excess tension supplies the net torque that spins up the wheel.

---

Q: [Ch06 / Synthesis] Transfer: how does a_c = v²/r from Chapter 1 become a_c = rω² here?
A: Substitute v = rω: a_c = (rω)²/r = rω².
Extra: This lets you find the centripetal acceleration of any point on a rigid body from the one shared ω.
