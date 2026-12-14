---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Impulse · Causal] Why does lengthening the contact time reduce the average force when $\Delta p$ is fixed?
A: Because $J = F_{avg}\,\Delta t = \Delta p$, so for a fixed $\Delta p$ the product $F_{avg}\Delta t$ is fixed and a larger $\Delta t$ means a smaller $F_{avg}$.
Extra: This is the airbag/crumple-zone principle: same momentum change, spread over more time.

---

Q: [Ch5 / Impulse · Transfer] A force rises linearly from 0 to 100 N and back to 0 over 0.02 s (a triangle on the F–t graph). What impulse does it deliver?
A: $J = \tfrac12(0.02)(100) = 1\ \text{N·s}$.
Extra: Impulse is the area under the F–t curve, so a triangle is $\tfrac12 \times \text{base} \times \text{height}$.

---

Q: [Ch5 / Impulse · Contrast] Two identical balls hit a wall at the same speed. One sticks, one bounces back at the same speed. Which receives the larger impulse, and why?
A: The bouncing ball, with $|\Delta p| = 2mv$ against $mv$ for the sticking ball (e.g. $-2.4$ vs $-1.2$ N·s).
Extra: A reversal changes momentum from $+mv$ to $-mv$, which is twice the change of stopping alone.

---

Q: [Ch5 / Impulse · Boundary] What does $J = \Delta p$ tell you about a collision force, and what can it never tell you?
A: It gives the *average* force, $F_{avg} = \Delta p/\Delta t$. It never gives the peak force.
Extra: The peak depends on the shape of the F–t curve, which the impulse integral hides.

---

Q: [Ch5 / Impulse · Contrast] Two objects have equal momentum $p = 4$ kg·m/s, with masses 1 kg and 4 kg. Are their kinetic energies equal?
A: No: $K = p^2/2m$ gives 8 J for the 1 kg object and 2 J for the 4 kg object.
Extra: Momentum is linear in $v$ and a signed vector, while $K$ is quadratic in $v$ and a non-negative scalar.

---

Q: [Ch5 / Conservation from 3rd Law · Causal] Why do the internal forces inside a system leave its total momentum unchanged?
A: Third-law partners are equal and opposite and act for the same contact time, so their impulses are equal and opposite and the two $\Delta p$ cancel in the sum.
Extra: Hence $\Delta p_{total} = J_{ext}$ only, because internal impulses always cancel in pairs.

---

Q: [Ch5 / Conservation from 3rd Law · Contrast] Two skaters at rest push apart. Which is conserved: each skater's momentum or the total?
A: Only the total, which stays 0. Each skater individually goes from $0$ to a nonzero momentum.
Extra: Conservation is a statement about the system sum, never about individual bodies.

---

Q: [Ch5 / Conservation from 3rd Law · Boundary] Why does a falling ball alone gain momentum, and how do you restore conservation?
A: Gravity from the Earth is an external force, so $J_{ext} \neq 0$. Include the Earth in the system and the gravity pair becomes internal, so the total is conserved.
Extra: Whether momentum is conserved depends on where you draw the system boundary.

---

Q: [Ch5 / Conservation from 3rd Law · Causal] Why can momentum be treated as conserved during a brief collision even when friction or gravity acts?
A: The external impulse is $F_{ext}\Delta t$, and with $\Delta t$ tiny it is negligible next to the huge internal collision forces.
Extra: This is the impulse approximation, valid only while the interaction is short compared with the external force's effect.

---

Q: [Ch5 / Conservation from 3rd Law · Transfer] A shell explodes in mid-air at the top of its flight. Which momentum component is conserved through the burst, and why only that one?
A: Horizontal momentum (and vertical too if the burst is brief enough that gravity's impulse is negligible). The conservation check is made axis by axis, only along axes with no external impulse.
Extra: Over a long interval, gravity's vertical impulse is not negligible, so the vertical axis fails first.

---

Q: [Ch5 / 1D Collisions · Transfer] A 2 kg cart at $+3$ m/s hits a 1 kg cart at $-3$ m/s and they stick. What is the common final velocity?
A: $V = (6 - 3)/3 = +1$ m/s.
Extra: The sign on the $-3$ m/s velocity is the classic error trap; dropping it gives $+3$ m/s.

---

Q: [Ch5 / 1D Collisions · Causal] An object at rest bursts into two pieces. Why is the lighter piece faster?
A: Total momentum stays 0, so $m_1v_1 = -m_2v_2$ and $|v_1|/|v_2| = m_2/m_1$. The smaller mass must carry the larger speed.
Extra: Equal and opposite momenta do not mean equal and opposite speeds.

---

Q: [Ch5 / 1D Collisions · Contrast] Rank kinetic energy before vs after for elastic collisions, inelastic collisions and explosions.
A: Elastic: unchanged. Inelastic: decreases. Explosion: increases.
Extra: Momentum is conserved in all three; kinetic energy changes only because internal energy converts to or from it.

---

Q: [Ch5 / 1D Collisions · Causal] Why is momentum conservation alone not enough to solve a general 1D two-body collision, and what extra equation does "elastic" supply?
A: There are two unknown final velocities but one equation. "Elastic" adds the relative-velocity reversal $u_1 - u_2 = v_2 - v_1$.
Extra: For a perfectly inelastic collision the extra fact is $v_1 = v_2$ instead.

---

Q: [Ch5 / 1D Collisions · Boundary] Why can you not conserve a ball's momentum when it bounces off a fixed wall?
A: The wall exerts an external impulse on the ball, so the ball alone is not a closed system. Momentum is conserved only if the wall and Earth are included.
Extra: The enormous mass of the Earth makes its recoil velocity negligible, so it looks as if momentum vanished.

---

Q: [Ch5 / 1D Collisions · Boundary] A solution gives final velocities where the rear object ends up ahead of the front one without ever colliding. What does this tell you?
A: The answer is physically impossible: the objects would pass through each other, so there is an algebra or sign error.
Extra: Always check that the post-collision velocities are consistent with the objects having separated.

---

Q: [Ch5 / 2D Momentum · Causal] Why do two momentum equations (one per axis) govern a 2D collision, and when does each hold?
A: Momentum is a vector, so $\Delta p_x = J_{ext,x}$ and $\Delta p_y = J_{ext,y}$ are independent. Each holds only on an axis with no external impulse.
Extra: A wall or other outside force destroys conservation along its own axis only.

---

Q: [Ch5 / 2D Momentum · Contrast] Why can't you add the magnitudes of the momenta of two bodies moving in different directions?
A: Momentum is a signed vector, so only components add. Two equal cars heading toward each other have total momentum 0, not $2p$.
Extra: Directions that differ mean components must be summed, not magnitudes.

---

Q: [Ch5 / 2D Momentum · Transfer] Two 1000 kg cars, one heading east at 20 m/s and one heading north at 20 m/s, lock together. Find the final speed and direction.
A: $v_x = v_y = 10$ m/s, so the speed is $\sqrt{200} \approx 14.1$ m/s at $45°$ north of east.
Extra: Compute $(v_x, v_y)$ first, then speed $=\sqrt{v_x^2+v_y^2}$ and angle $=\tan^{-1}(|v_y|/|v_x|)$ relative to a named axis.

---

Q: [Ch5 / 2D Momentum · Boundary] A 2D collision problem has four unknown final velocity components but only two conservation equations. What do you do?
A: Stop and ask which extra fact is given (the objects stick, the collision is elastic, or an angle is specified).
Extra: Two equations cannot pin down four unknowns, and guessing a missing condition invents data.

---

Q: [Ch5 / Centre of Mass · Contrast] Must the centre of mass lie inside the material of an object?
A: No. It is a calculated mass-weighted average $\vec r_{cm} = \sum m_i\vec r_i / M$ and can lie in empty space (a ring has it at its centre, a boomerang at $(1,1)$).
Extra: It is the point where the object balances, not a point that is necessarily occupied.

---

Q: [Ch5 / Centre of Mass · Causal] How does $M\vec a_{cm} = \vec F_{ext,total}$ follow from the definition of $\vec r_{cm}$?
A: Differentiating $M\vec r_{cm} = \sum m_i\vec r_i$ once gives $\vec P = M\vec v_{cm}$, and differentiating again gives $M\vec a_{cm} = \sum \vec F_i$. The internal third-law pairs sum to zero, leaving only external forces.
Extra: Valid for constant total mass and with all interacting parts included in the system.

---

Q: [Ch5 / Centre of Mass · Transfer] A person walks 4 m toward the shore on a raft (twice the person's mass) floating on still water, with no external horizontal force. How far does the raft move, and what happens to the centre of mass?
A: The raft moves $-2$ m (opposite the person) and the centre of mass stays fixed.
Extra: $m(4) = 2m(2)$: internal forces rearrange the parts but never move the centre of mass.

---

Q: [Ch5 / Centre of Mass · Transfer] A projectile explodes mid-flight. Where does the centre of mass of the fragments go until the first one lands?
A: It continues along the original parabola, because the only external force is gravity, so $\vec a_{cm} = \vec g$.
Extra: The prediction fails once a fragment hits the ground or anything external, or if air drag matters.

---

Q: [Ch5 / Chaining · Transfer] A 0.01 kg bullet at 400 m/s embeds in a 1.99 kg block hanging from strings. How high does the block swing?
A: Collision: $V = (0.01)(400)/2 = 2$ m/s. Swing: $h = V^2/2g = 4/19.6 \approx 0.20$ m.
Extra: Momentum applies to the impact and energy to the swing, and $V$ is the handoff between them.

---

Q: [Ch5 / Chaining · Causal] In a ballistic pendulum, why is the bullet's initial kinetic energy $\tfrac12 mv^2$ not the energy that lifts the block?
A: The embedding collision is perfectly inelastic, so most of the kinetic energy has already been dissipated as heat and deformation before the swing starts.
Extra: Only the fraction $m/(m+M)$ of the bullet's kinetic energy survives into the swing.

---

Q: [Ch5 / Chaining · Transfer] A 10 g bullet embeds in a 1 kg block initially at rest. What fraction of the bullet's kinetic energy survives the impact?
A: $m/(m+M) = 0.01/1.01 \approx 1\%$.
Extra: A heavy target soaks up almost all the energy, even though momentum is perfectly conserved.

---

Q: [Ch5 / Chaining · Contrast] Which law applies to the impact stage and which to the swing stage of a ballistic pendulum, and why not use the same law for both?
A: Impact: momentum (brief, internal forces dominate). Swing: energy (only gravity does work). Momentum fails in the swing because tension is an external force, and energy fails in the impact because the collision dissipates it.
Extra: Choose the conservation law per event by asking which quantity has no external or dissipative loss during it.

---

Q: [Ch5 / Chaining · Boundary] After the bullet embeds, which mass goes into the swing equation, and why?
A: $m + M$, because the bullet is now part of the moving body.
Extra: Using the block's mass alone gives the wrong $V$ and the wrong inertia in the swing.
