---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / SHM: Restoring Pattern] In the loop x → F → a → v → x, what feature makes the motion repeat instead of running away?
A: The force's sign opposes the displacement, so it always pushes back toward equilibrium.
Extra: Growth or decay of x would need a force with the same sign as x; here F = -kx closes the loop with a minus sign.

---

Q: [Ch8 / SHM: Restoring Pattern] Why is speed at its peak at the equilibrium point even though the net force there is zero?
A: Force pointed toward the centre during the whole approach, so v kept growing; at the centre the force vanishes and v stops changing, leaving it at its maximum.
Extra: Zero force means "v is not changing right now", not "v is zero".

---

Q: [Ch8 / SHM: Restoring Pattern] At a turning point of a spring-block oscillator, what are v and |a|, and why does this refute "zero velocity means zero force"?
A: v = 0 and |a| is at its maximum. The restoring force is largest where |x| is largest.
Extra: Velocity is zero only for an instant; the strong force is what reverses the motion.

---

Q: [Ch8 / SHM: Restoring Pattern] Why does doubling the amplitude of a spring-block oscillator leave the period unchanged?
A: The force doubles with the displacement, so the block covers twice the distance in the same time.
Extra: Valid only for a force proportional to x and negligible damping.

---

Q: [Ch8 / Circular-Motion Shadow] In the reference-circle picture, why does the shadow of the tip obey a = -ω²x?
A: The tip accelerates toward the circle's centre with magnitude ω²A. The horizontal shadow of that inward acceleration is -ω² times the shadow of the position.
Extra: Inward acceleration and outward position are always opposite, so their shadows are opposite.

---

Q: [Ch8 / Circular-Motion Shadow] In the reference-circle picture of x = A cos(ωt + φ), does the oscillating mass actually travel in a circle?
A: No. It moves on a straight line, and the circle is a construction whose shadow reproduces the motion.
Extra: A, ω and φ are the arrow's length, turning rate and starting angle.

---

Q: [Ch8 / Circular-Motion Shadow] Relative to the position arrow at angle θ, where do the velocity and acceleration arrows point, and how long are they?
A: Velocity is at θ + 90° with length Aω; acceleration is at θ + 180° with length Aω².
Extra: Their shadows on the axis are v and a, so v peaks where x = 0 and |a| peaks where |x| is largest.

---

Q: [Ch8 / Deriving the Period] You are asked for the period of a mass hanging on a spring in gravity. What is the first move, and why?
A: Find the new equilibrium (where weight balances the spring force) and measure x from there. The net force becomes -kx with no leftover constant.
Extra: Gravity only shifts the centre of oscillation, as long as the spring stays linear; T = 2π√(m/k) is unchanged.

---

Q: [Ch8 / Deriving the Period] Given a = -(coefficient)·x for any oscillator, how do you get the period?
A: The coefficient equals ω², so T = 2π/ω = 2π/√(coefficient).
Extra: For a spring-block the coefficient is k_eff/m.

---

Q: [Ch8 / Deriving the Period] A student writes T = 2π√(k/m). What quick sanity check exposes the error?
A: A stiffer spring must oscillate faster, so T must fall as k rises; k belongs under the root, giving T = 2π√(m/k).
Extra: Always test a formula against a limiting case (stiffer, heavier) before trusting it.

---

Q: [Ch8 / Deriving the Period] The same spring carries a block four times heavier. What happens to the period, and why?
A: It doubles, because T ∝ √m and √4 = 2.
Extra: Same spring force with more inertia gives a smaller acceleration, hence slower oscillation.

---

Q: [Ch8 / Deriving the Period] Contrast ω and f: which one is in cycles per second, and how are they related?
A: f is in cycles per second (Hz), f = 1/T. ω is in rad/s, ω = 2πf.
Extra: Confusing them produces answers off by a factor of 2π.

---

Q: [Ch8 / Energy in Oscillation] Why do K and U trade off in a frictionless spring-block while K + U stays constant?
A: No outside work and no heat cross the system boundary, so total energy is fixed; each form peaks when the other is zero.
Extra: Total E = ½kA² is set at a turning point where v = 0.

---

Q: [Ch8 / Energy in Oscillation] Why does doubling the amplitude quadruple the total energy of a spring oscillator?
A: E = ½kA², and the F–x triangle doubles in both base and height, so its area (the stored energy) quadruples.
Extra: Compare the period, which does not change with A.

---

Q: [Ch8 / Energy in Oscillation] A spring-block of amplitude A passes x = A/2. What fraction of its maximum speed does it have?
A: v = ω√(A² − A²/4) = (√3/2)ωA, about 87% of the maximum.
Extra: The energy ledger gives only speed; the direction comes from the motion itself.

---

Q: [Ch8 / Energy in Oscillation] Why does a simulation that updates with old values (explicit step) gain energy every step?
A: Each step moves along the tangent to the constant-energy circle and lands outside it, multiplying energy by 1 + (k/m)Δt².
Extra: A smaller Δt shrinks the drift but never removes it; use the energy check as an audit.

---

Q: [Ch8 / Energy in Oscillation] How does the energy ledger change when drag acts on an oscillator?
A: Energy moves into thermal energy, so a thermal bar must be added; E and the amplitude decay.
Extra: A single undamped sinusoid describes only the ideal no-drag case.

---

Q: [Ch8 / Energy in Oscillation] Before using U = ½kx² for a spring stretched far from equilibrium, what must you check?
A: That the spring is still in the range where F = -kx holds.
Extra: The formula is the area under a linear F–x line; beyond the linear range the area differs.

---

Q: [Ch8 / Pendulums] Why does tension not appear in the tangential equation of motion for a pendulum bob?
A: The string is perpendicular to the path, so tension has no component along the motion and does not change the speed.
Extra: Only -mg sinθ acts along the arc.

---

Q: [Ch8 / Pendulums] Why is the small-angle pendulum period independent of the bob's mass?
A: The restoring force (mg sinθ) and the inertia (m) are both proportional to m, so m cancels and ω² = g/L.
Extra: A heavier bob does not swing faster.

---

Q: [Ch8 / Pendulums vs Springs] Why does mass matter for a spring-block's period but not for a pendulum's?
A: The spring force does not depend on m, so more mass means more inertia and slower motion. The pendulum's restoring force is gravity, which scales with m, so the extra inertia is cancelled.
Extra: Compare T = 2π√(m/k) with T = 2π√(L/g).

---

Q: [Ch8 / Pendulums: Small-Angle Boundary] Why does a pendulum released from 90° have a longer period than 2π√(L/g)?
A: At large angles sinθ < θ, so the restoring force is weaker than linear and the swing is slower; the period is about 18% longer at 90° (about 1.7% at 30°).
Extra: The result needs small swings, a point bob, a light taut string and negligible drag.

---

Q: [Ch8 / Pendulums] A pendulum clock is moved to a planet where g is one quarter of Earth's. What happens to its period?
A: It doubles, since T ∝ 1/√g and √4 = 2.
Extra: Valid for small swings; the mass of the bob is irrelevant.

---

Q: [Ch8 / Cold-Scenario Synthesis] Why is "choose the system and its boundary" the first step in a cold scenario?
A: Work and heat are counted only when they cross the boundary, and momentum conservation needs the external forces to be identified; both depend on where the boundary is drawn.
Extra: Choosing the boundary first lets you justify each ledger before solving.

---

Q: [Ch8 / Cold-Scenario Synthesis] A bullet embeds in a block, which then slides up a rough-free ramp. Which conservation law do you use for each stage, and why?
A: Collision: momentum (internal forces dominate, but kinetic energy is not conserved). Sliding: mechanical energy (no friction, so only gravity does work), while momentum is not conserved because the ramp's normal force is external.
Extra: Check each law's condition separately for each stage.

---

Q: [Ch8 / Cold-Scenario Synthesis] Why can't one constant-acceleration formula be applied to a whole scenario with several stages?
A: The acceleration changes between stages (for example, a collision or a change of surface), and the formulas hold only while it is constant.
Extra: Rebuild the problem stage by stage, with its own snapshots and unknown.
