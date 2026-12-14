---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Inclines] A block rests on a tilted surface and nothing else pushes on it perpendicular to the surface. Why is $N = mg\cos\theta$ and not $mg$?
A: The perpendicular equation has $a_\perp = 0$, so $N - mg\cos\theta = 0$. Only the into-surface part of the weight is balanced by $N$.
Extra: $N$ is always solved from the perpendicular $\Sigma F = ma$, never assumed equal to $mg$.

---

Q: [Ch03 / Inclines] A hand presses a block into a slope with a force $P$ perpendicular to the surface. What is $N$?
A: $N = mg\cos\theta + P$.
Extra: Any extra force with a perpendicular component changes the perpendicular equation, so $N$ must be re-solved.

---

Q: [Ch03 / Inclines] A free-body diagram shows weight $mg$ plus a separate "downhill force $mg\sin\theta$." What is wrong?
A: It double-counts. $mg\sin\theta$ is a component of the weight, not an additional force.
Extra: Draw either the weight vector or its two components, never both as separate forces.

---

Q: [Ch03 / Inclines] When is $a = g\sin\theta$ valid for a block on an incline?
A: Only for a smooth, non-accelerating incline with no other force along the slope.
Extra: Friction, a rope or push along the slope, or an accelerating ramp changes the parallel equation, so rebuild it.

---

Q: [Ch03 / Inclines] For $\theta$ measured from the horizontal, why does the along-slope weight piece equal $mg\sin\theta$ and not $mg\cos\theta$? Give a check that doesn't need memorising.
A: Check the limits. At $\theta = 0$ (flat) nothing pulls along the surface, so the along-slope piece must vanish, which matches $\sin 0 = 0$. At $\theta = 90°$ (wall) nothing presses into the surface, so the into-surface piece must vanish, which matches $\cos 90° = 0$.
Extra: Draw the triangle and test the two extreme angles rather than memorising which piece gets sine.

---

Q: [Ch03 / Inclines] A block slides up a slope after being shoved. Which forces act along the slope, and which way do they point?
A: Only downhill ones: the weight component, plus kinetic friction if present. There is no uphill force.
Extra: Motion is not a force. Uphill velocity with a downhill net force means the block is decelerating.

---

Q: [Ch03 / Inclines] Two bodies on an incline: $m_1$ on a frictionless slope at angle $\theta$, tied over a pulley to hanging $m_2$. Write the single equation for the common acceleration $a$ (positive = $m_2$ falling).
A: $m_2 g - m_1 g\sin\theta = (m_1 + m_2)a$.
Extra: Adding the two body equations cancels $T$, leaving net driving force over total mass.

---

Q: [Ch03 / Friction] A 10 N horizontal push fails to move a block on a floor. What is the static friction force, and why isn't it $\mu_s N$?
A: 10 N, because $\Sigma F = 0$ sets $f_s$. The quantity $\mu_s N$ is only the maximum available.
Extra: Static friction adjusts to whatever is needed, up to the cap $|f_s| \le \mu_s N$.

---

Q: [Ch03 / Friction] Contrast static and kinetic friction: which one is an equation for the force and which only a bound?
A: Kinetic friction is $f_k = \mu_k N$ (a fixed value). Static friction is only bounded: $|f_s| \le \mu_s N$.
Extra: Usually $\mu_k < \mu_s$, so sliding takes less force to maintain than to start.

---

Q: [Ch03 / Friction] What is the procedure to decide whether a loaded object sticks or slides?
A: Assume $a = 0$ and solve for the friction needed. If it is $\le \mu_s N$, it sticks. If it is larger, it slides, so replace $f$ by $\mu_k N$ and solve the parallel $\Sigma F = ma$.
Extra: $N$ must come first, from the perpendicular equation, since both the cap and $f_k$ depend on it.

---

Q: [Ch03 / Friction] A block on an incline has $\mu_s = 0.5$. Does it stay put at $30°$?
A: No. $\tan 30° \approx 0.58 > 0.5$, so the needed friction exceeds the cap and it slides.
Extra: Needed $mg\sin\theta$ against cap $\mu_s mg\cos\theta$ gives $\tan\theta$ vs $\mu_s$, and the mass cancels.

---

Q: [Ch03 / Friction] A block slides down a slope with kinetic friction $\mu_k$. What is its acceleration?
A: $a = g(\sin\theta - \mu_k\cos\theta)$, directed down the slope.
Extra: $N = mg\cos\theta$ comes from the perpendicular equation. Mass cancels, so $a$ is independent of $m$.

---

Q: [Ch03 / Friction] A box rides on a truck bed without slipping while the truck speeds up. Which way does friction on the box point, and why?
A: Forward, the same direction as the acceleration. It is the only horizontal force on the box.
Extra: Friction opposes relative or attempted sliding between the surfaces, not motion in general, so it can drive an object forward.

---

Q: [Ch03 / Friction] Why is "$f = \mu N$" not a fundamental law?
A: It is an empirical approximation that works for dry solid surfaces and fails for fluids and for very soft or adhesive surfaces.
Extra: Treat the coefficients as measured values for a given surface pair, not constants of nature.

---

Q: [Ch03 / Tension] A block on a frictionless table is pulled by a rope over a pulley to a hanging mass $m_2$ that is accelerating down. Why is $T \ne m_2 g$?
A: The hanger accelerates, so $m_2 g - T = m_2 a$ and $T = m_2(g - a) < m_2 g$.
Extra: $T = m_2 g$ holds only when the hanger has zero acceleration.

---

Q: [Ch03 / Tension] For a frictionless table block $m_1$ tied over a pulley to hanger $m_2$, what are $a$ and $T$?
A: $a = \dfrac{m_2 g}{m_1 + m_2}$ and $T = \dfrac{m_1 m_2 g}{m_1 + m_2}$.
Extra: Take each body's positive axis along the rope's direction of travel so both share $a$, then add the equations to eliminate $T$.

---

Q: [Ch03 / Tension] Why do connected bodies on an ideal rope use one shared symbol $a$?
A: An inextensible rope keeps the separation fixed, so all bodies have the same acceleration magnitude.
Extra: Choose each body's axis along the rope's travel so the signs also agree.

---

Q: [Ch03 / Tension] Why is the tension the same at both ends of an ideal rope over an ideal pulley?
A: Because the rope (and pulley) is massless: a massless segment with a net force would have infinite acceleration, so the forces on it must balance.
Extra: This is not Newton's third law, which only pairs each end's pull with a reaction on the rope.

---

Q: [Ch03 / Tension] Two people each pull a rope's ends with 100 N, with the rope at rest. What is the tension?
A: 100 N, not 200 N.
Extra: Each person plays the role the wall would play for the other. The tension is the force each end transmits.

---

Q: [Ch03 / Tension] Solving a two-body rope problem gives $T < 0$. What does that mean and what do you do?
A: The rope-taut assumption is violated, since a rope cannot push. Set $T = 0$ and treat the bodies as moving independently.
Extra: $T \ge 0$ is a constraint, and the equations alone don't enforce it.

---

Q: [Ch03 / Circular Motion] Why must $mv^2/r$ never be drawn as a force arrow on the free-body diagram?
A: It is what the net inward force must equal, not a force. Every arrow needs a named agent (gravity, normal, tension, friction).
Extra: Write real inward components minus outward ones $= mv^2/r$.

---

Q: [Ch03 / Circular Motion] A car crosses the top of a circular hill crest (radius $r$) at speed $v$. What is $N$, and when does the car leave the road?
A: $N = mg - mv^2/r$. It leaves the surface when $N = 0$, at $v = \sqrt{gr}$.
Extra: The centre is below, so inward means down: $mg - N = mv^2/r$.

---

Q: [Ch03 / Circular Motion] Contrast the normal force at the top of a crest with that at the bottom of a dip, both at speed $v$ and radius $r$.
A: Crest: $N = mg - mv^2/r$ (smaller than $mg$). Dip: $N = mg + mv^2/r$ (larger than $mg$).
Extra: The centre lies on opposite sides, so the same $mv^2/r$ is subtracted on a crest and added in a dip.

---

Q: [Ch03 / Circular Motion] What is the maximum speed on a flat circular bend of radius $r$ and static friction $\mu_s$, and why is mass irrelevant?
A: $v_{max} = \sqrt{\mu_s g r}$. Friction is the only inward force, so $\mu_s mg = mv^2/r$ and $m$ cancels.
Extra: "Just skids" means friction is at its cap $\mu_s N$, with $N = mg$ here because the road is flat.

---

Q: [Ch03 / Circular Motion] A car takes a $50\ \text{m}$ flat bend with $\mu_s = 0.8$. What is its maximum speed?
A: $v = \sqrt{0.8 \times 9.8 \times 50} \approx 20\ \text{m/s}$.
Extra: Wet roads lower $\mu_s$, which lowers the safe speed by a square root.

---

Q: [Ch03 / Circular Motion] $\sqrt{gr}$ appears at the top of a vertical loop on a string and at a hilltop crest. Is it a minimum or a maximum speed in each?
A: Loop on a string: minimum, because slower and $T$ would be negative (slack). Crest: maximum, because faster and the car leaves the surface.
Extra: Always check which constraint ($T \ge 0$ or $N \ge 0$) the speed is protecting.

---

Q: [Ch03 / Circular Motion] In a conical pendulum, why is the radial axis horizontal and not along the string?
A: The circle's centre lies on the vertical axis, level with the bob. Inward means horizontal, so $T\sin\theta = mv^2/r$ and $T\cos\theta = mg$.
Extra: Point the radial axis at the circle's centre, not along a string or slope.

---

Q: [Ch03 / Springs] A spring with $L_0 = 0.25\ \text{m}$ and $k = 200\ \text{N/m}$ is held at $0.30\ \text{m}$. What is the force it exerts?
A: $x = +0.05\ \text{m}$, so $F = -kx = -10\ \text{N}$: a 10 N pull back toward natural length.
Extra: Subtract $L_0$ first to get signed $x$, multiply by $k$, and point the force toward $x = 0$.

---

Q: [Ch03 / Springs] What does the minus sign in $F = -kx$ communicate?
A: The force is restoring: it points opposite to the displacement, toward natural length.
Extra: The magnitude is $k|x|$. The sign only encodes direction.

---

Q: [Ch03 / Springs] A spring is at its natural length. Why is its force zero even though its length isn't?
A: The force depends on displacement $x = L - L_0$ from natural length, not on $L$ itself.
Extra: Mixing up $L$ and $x$ is the standard setup error.

---

Q: [Ch03 / Springs] A mass hangs at rest from a vertical spring. How do you find the stretch?
A: $\Sigma F = 0$ gives $kx = mg$, so $x = mg/k$.
Extra: A spring at rest in this setup acts like a scale: it reads the weight it supports.

---

Q: [Ch03 / Springs] When does $F = -kx$ stop being valid?
A: When the spring leaves its elastic range, shown by the force-stretch graph curving away from a straight line. It also assumes a negligible-mass spring.
Extra: $k$ is the slope of the straight region, so reading it from a graph is rise over run.

---

Q: [Ch03 / Drag] Why does a falling object reach a terminal velocity?
A: Higher speed gives larger drag, which shrinks net force and so acceleration, until drag equals weight and $a = 0$.
Extra: This is a balancing loop: $cv^2 = mg$ gives $v_t = \sqrt{mg/c}$.

---

Q: [Ch03 / Drag] True or false, with correction: "At terminal velocity no forces act on the object."
A: False. Weight and drag both act and are equal and opposite, so the net force is zero.
Extra: Zero net force means constant velocity, not zero forces.

---

Q: [Ch03 / Drag] If a skydiver's mass doubles with the same shape and $c$ unchanged, how does $v_t$ change?
A: It increases by a factor of $\sqrt{2}$.
Extra: $v_t \propto \sqrt{m}$ and $v_t \propto 1/\sqrt{c}$ for the $cv^2$ law.

---

Q: [Ch03 / Drag] A skydiver at terminal speed opens a parachute. Describe velocity and acceleration just after.
A: Velocity is still downward, but acceleration is upward. Drag now exceeds weight, so the speed shrinks toward a new, lower $v_t$.
Extra: "Thrown upward" confuses acceleration direction with velocity direction.

---

Q: [Ch03 / Drag] Why can't you use $v = v_0 + at$ for a falling object with drag?
A: Those relations require constant $a$, but here $a$ depends on $v$, which keeps changing.
Extra: Instead loop: compute $a$ from the current $v$, set $v_{new} = v + a\Delta t$, and repeat.

---

Q: [Ch03 / Drag] Which resisting force produces no terminal speed: constant kinetic friction or drag from air? Why?
A: Constant kinetic friction. A terminal speed needs a resisting force that grows with speed; a constant one never catches up to a constant driving force or stays balanced by speed alone.
Extra: In a vacuum there is no speed-dependent resistance either, so a falling object keeps accelerating.
