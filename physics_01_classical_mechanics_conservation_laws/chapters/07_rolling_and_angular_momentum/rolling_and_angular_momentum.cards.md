---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / Rolling energy · Causal] Why does a hollow cylinder lose a ramp race to a solid cylinder of the same mass and radius?
A: More of its mass sits far from the axis, so $c$ is larger. A larger spin share $c/(1+c)$ of the energy goes into rotation, leaving less for centre speed.
Extra: Both lose the same potential energy $Mgh$. Only the translation/spin split differs, since $v = \sqrt{2gh/(1+c)}$.

---

Q: [Ch7 / Rolling energy · Causal] Why do a heavy and a light solid sphere tie in a ramp race?
A: $M$ and $R$ cancel from $\tfrac12 Mv^2(1+c) = Mgh$, so only the shape number $c$ survives.
Extra: Race results depend on mass distribution, not on size or weight.

---

Q: [Ch7 / Rolling energy · Transfer] A solid sphere ($c = 2/5$) rolls without slipping from rest down a drop of height $h$. What is its speed at the bottom?
A: $v = \sqrt{2gh/(1+2/5)} = \sqrt{10gh/7}$.
Extra: A frictionless sliding block would reach $\sqrt{2gh}$. The rolling sphere is slower because part of the energy is spin.

---

Q: [Ch7 / Spin energy · Causal] Why is rotational kinetic energy $\tfrac12 I\omega^2$?
A: Each particle moves at speed $r_i\omega$, so summing $\tfrac12 m_i (r_i\omega)^2$ gives $\tfrac12(\Sigma m_i r_i^2)\omega^2$.
Extra: $I = \Sigma m_i r_i^2$ is just the bookkeeping sum, which is why $I$ depends on where the mass sits.

---

Q: [Ch7 / Rolling & friction · Causal] Why does static friction do no work on a body rolling without slipping on a fixed surface?
A: The contact point is instantaneously at rest, so the force acts through zero displacement.
Extra: That is why the energy chart for pure rolling has no thermal term.

---

Q: [Ch7 / Rolling & friction · Contrast] Static friction does no net work in pure rolling, yet the body needs it. What does it do to the energy accounts?
A: It transfers equal amounts of energy from the translation account to the spin account, leaving the total unchanged.
Extra: Its force slows the centre while its torque spins the body up, so the two effects cancel in total energy.

---

Q: [Ch7 / Rolling & friction · Boundary] On a ramp at angle $\theta$, what condition on $\mu_s$ keeps a body rolling without slipping?
A: $\mu_s \ge \tan\theta\,\dfrac{c}{1+c}$.
Extra: The needed friction is $Mg\sin\theta\,\tfrac{c}{1+c}$, which must not exceed $\mu_s Mg\cos\theta$. A steeper or slicker ramp means skidding.

---

Q: [Ch7 / Rolling vs skidding · Contrast] How does the energy bookkeeping of skidding differ from that of pure rolling?
A: Skidding breaks $v = R\omega$ and dissipates energy as $f_k \times$ sliding distance. Pure rolling dissipates nothing.
Extra: Kinetic friction acts at a point that is moving relative to the surface, so it does work and produces heat.

---

Q: [Ch7 / Rolling & friction · Boundary] When does the claim "friction does no work on a rolling body" fail?
A: When the surface itself moves (for example a ball rolling on an accelerating plank), because the contact point is then not at rest in the lab frame.
Extra: The claim needs a fixed surface, where the contact point is truly at rest.

---

Q: [Ch7 / Angular momentum · Contrast] Does a ball moving in a straight line without spinning have angular momentum?
A: Yes, about any point not on its line of motion: $L = mvd$.
Extra: $L$ is zero only when $d = 0$, so spin is not required for $L$.

---

Q: [Ch7 / Angular momentum · Causal] Why must you name a point when quoting $L$?
A: $L = \mathbf r \times \mathbf p$ depends on the position vector from the chosen point. One puck gave −24, −18, 0 and +12 for different origins.
Extra: Unlike mass, $L$ has no origin-free value.

---

Q: [Ch7 / Angular momentum · Contrast] In $L = mvd$, how does $d$ differ from the distance $r$ to the particle?
A: $d$ is the perpendicular distance from the reference point to the particle's line of motion, while $r$ is the straight-line distance to the particle.
Extra: Using $r$ gives the wrong lever arm unless $\mathbf r \perp \mathbf v$.

---

Q: [Ch7 / Angular momentum · Causal] Why does $\tau = \Delta L/\Delta t$ have no extra "motion" term?
A: The rate of change of $\mathbf r \times \mathbf p$ includes $\mathbf v \times \mathbf p$, which vanishes because $\mathbf v \parallel \mathbf p$. That leaves $\mathbf r \times \mathbf F$.
Extra: Crossing $F = \Delta p/\Delta t$ with position gives the torque law directly.

---

Q: [Ch7 / Angular momentum · Causal] Why do internal forces not change a system's total $L$?
A: Each action-reaction pair gives equal and opposite torques about the same point, so they cancel and only external torques remain.
Extra: This holds when the pair forces act along the line joining the two particles.

---

Q: [Ch7 / Angular momentum · Contrast] Does $\mathbf p_{\text{total}} = 0$ imply $L_{\text{total}} = 0$?
A: No. Two equal and opposite momenta along different lines give zero $p$ but nonzero $L$.
Extra: The momenta cancel as vectors, but their lever arms differ, so their torques do not cancel.

---

Q: [Ch7 / Conservation of $L$ · Transfer] A hinge exerts an unknown force on a pivoted body. Where do you put the axis, and why?
A: At the hinge, because the hinge force then has zero lever arm and drops out of the torque.
Extra: An axis at the centre of mass would make the hinge torque appear as an unknown.

---

Q: [Ch7 / Conservation of $L$ · Causal] A skater pulls her arms in. What is conserved, and why does $K$ rise?
A: $L$ is conserved. Since $K = L^2/2I$, a smaller $I$ at fixed $L$ means larger $K$.
Extra: The extra energy comes from the work her arms do pulling inward. "K stays constant" is the wrong rule.

---

Q: [Ch7 / Conservation of $L$ · Transfer] Clay of mass $m$ and speed $v$ (perpendicular to the rod) sticks to a hinged rod, at distance $\ell$ from the hinge. How do you find the angular speed just after impact?
A: Conserve $L$ about the hinge: $mv\ell = (I_{\text{rod}} + m\ell^2)\,\omega$.
Extra: The final $I$ must include the clay's own $m\ell^2$.

---

Q: [Ch7 / Conservation of $L$ · Contrast] In the clay-on-hinged-rod collision, why is $L$ about the hinge conserved but $p$ not?
A: The hinge exerts a large impulse, which changes $p$, but its torque about the hinge is zero, so $L$ is untouched.
Extra: Choosing the axis at the hinge is what removes the unknown force.

---

Q: [Ch7 / Conservation of $L$ · Boundary] Why can't you apply $L$ conservation across the whole swing after a pivoted collision?
A: Gravity exerts a net torque about the pivot during the swing, so the external-torque-is-zero condition fails.
Extra: Use $L$ for the brief collision, then switch to the energy ledger for the swing.

---

Q: [Ch7 / Conservation of $L$ · Contrast] Does an object falling straight down have angular momentum about a vertical axis?
A: No. Its motion is parallel to the axis, so $L_z = x p_y - y p_x = 0$.
Extra: Vertical motion has zero lever arm about a vertical axis.

---

Q: [Ch7 / Three ledgers · Contrast] A hinge force can do zero work, have a large impulse, and exert zero torque. How does each ledger see it?
A: Energy: zero work, so no effect on $K$. Momentum: large impulse, so $p$ changes. Angular momentum: zero torque about the hinge, so $L$ is conserved.
Extra: Each ledger has its own channel (work, impulse, angular impulse), so a force can be invisible to one and decisive for another.

---

Q: [Ch7 / Three ledgers · Transfer] Clay sticks to a hinged rod. Which of $K$, $p$, $L_{\text{hinge}}$ are conserved through the collision?
A: Only $L$ about the hinge. $K$ is lost because the clay sticks, and $p$ changes because of the hinge impulse.
Extra: Sticking, squashing and sliding always cost mechanical energy, but not necessarily $p$ or $L$.

---

Q: [Ch7 / Three ledgers · Causal] What does the clay actually hand over to the rod in a sticky collision?
A: A share of angular momentum, not its speed.
Extra: "Handing over speed" is an impetus idea. The clay's $L$ about the pivot is redistributed over the larger combined $I$.

---

Q: [Ch7 / Three ledgers · Boundary] Why is "the hinge force just equals $Mg$" the wrong way to find it in a collision?
A: The hinge force is set by what the bookkeeping demands (the impulse needed to change $p$ correctly), not by a fixed weight-balancing rule.
Extra: This is the same family of error as assuming "normal force = $mg$" always.
