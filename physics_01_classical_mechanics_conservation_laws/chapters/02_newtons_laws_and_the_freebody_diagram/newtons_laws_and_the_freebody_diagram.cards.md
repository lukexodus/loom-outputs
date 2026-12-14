---
deck: Learning::physics_01_classical_mechanics_conservation_laws
tags: [weave, ch02]
status: draft
---

[Ch02 / Force as Interaction]  
Q: What two things must you be able to name before drawing a force arrow?
A: The agent exerting the force and the object it acts on.
Extra: A "force of motion" has no agent, so it is not a force and gets no arrow.

---

[Ch02 / First Law]  
Q: A car cruises at steady velocity. Why is the net force zero rather than forward?
A: Drive force and resistance cancel, so the vector sum is zero.
Extra: Constant velocity means Δv = 0, which requires ΣF = 0 (the contrapositive of the first law).

---

[Ch02 / First Law vs Impetus]  
Q: Why does a puck travel farther on smoother ice, and what does that say about what stops real pucks?
A: Less resisting force acts, so velocity changes more slowly; a resisting agent stops the puck, not a used-up internal "force."
Extra: Extrapolating to zero resistance gives constant velocity, which is the first law.

---

[Ch02 / Inertial Frames]  
Q: Why does the first law fail in a frame that accelerates relative to an inertial frame?
A: Objects appear to change velocity with no agent acting on them.
Extra: The apparent velocity change comes from the frame's own acceleration, not from any force.

---

[Ch02 / Second Law]  
Q: Trace the chain from a nonzero net force to a new position.
A: ΣF → a = ΣF/m → Δv = aΔt → new v → new position, then repeat.
Extra: Each step feeds the next, which is why the second law lets you predict motion.

---

[Ch02 / Second Law: Contrast]  
Q: How does a net force along the velocity differ in effect from one across it?
A: Along it changes the speed; across it bends the path.
Extra: Δv always points along the net force, so the force's angle to v decides which kind of change you get.

---

[Ch02 / Second Law Misconception]  
Q: A ball is rising after being thrown. Which way does the net force point, and why?
A: Downward, the whole time.
Extra: Net force sets the direction of the change in velocity, not the direction of motion.

---

[Ch02 / Second Law: Why Not F ∝ v]  
Q: A steady net force acts on an object. How does Δv per second compare at low speed and at high speed?
A: It is the same at both.
Extra: Δv = (ΣF/m)Δt does not depend on the current v, so force is tied to acceleration, not velocity.

---

[Ch02 / Second Law: Transfer]  
Q: A 2 kg cart accelerates at 3 m/s² along +x. What is ΣFx, and what does it tell you about the forces?
A: ΣFx = 6 N in +x, the vector sum of all x-forces on the cart.
Extra: It is a net value. Individual forces can be larger if some oppose each other.

---

[Ch02 / Second Law: Boundary]  
Q: Why can't ΣF = ma be applied as written to a rocket burning fuel?
A: The rocket's mass changes, and the form assumes constant mass.
Extra: With changing mass the law must be reformulated, so check the constant-m assumption first.

---

[Ch02 / Third Law]  
Q: A truck hits a mosquito. How do the two contact forces compare?
A: They are equal in size and opposite in direction.
Extra: One interaction yields two forces, so neither body "pushes harder."

---

[Ch02 / Third Law: Contrast]  
Q: What separates a third-law pair from a pair of balanced forces?
A: A pair acts on two different bodies in one interaction. Balanced forces act on one body and sum to zero.
Extra: Pair forces can never cancel each other, because they sit on different bodies.

---

[Ch02 / Third Law: Why Motion Is Possible]  
Q: If action and reaction are equal and opposite, why can anything accelerate?
A: Each force acts on a different body, so neither cancels on either body.
Extra: A body's acceleration depends only on the forces acting on that body.

---

[Ch02 / Third Law: Finding Partners]  
Q: What is the partner of the table's normal force on a book resting on it?
A: The book's push on the table, which is the same type (contact) with agent and target swapped.
Extra: Swap agent and target and keep the type. The partner of the book's weight is the book's gravitational pull on Earth.

---

[Ch02 / Third Law: Transfer]  
Q: Equal-size forces act on a 1 kg and a 100 kg body, with no other unbalanced forces. How do their accelerations compare?
A: The 1 kg body accelerates 100 times more.
Extra: Same F with different m gives a = F/m, so equal forces do not mean equal accelerations.

---

[Ch02 / Free-Body Diagrams]  
Q: What question should you ask just before drawing each force arrow?
A: "By what, on what?"
Extra: It checks that the agent exists and that the force acts on the body you looped.

---

[Ch02 / Free-Body Diagrams: Boundary]  
Q: Object A pushes on object B. On whose free-body diagram does that force appear?
A: B's diagram only.
Extra: Only outside forces acting on the system appear, so what your object exerts belongs to the other body.

---

[Ch02 / Free-Body Diagrams: Equation Setup]  
Q: After drawing a free-body diagram, where do the forces and the term ma go in ΣF = ma?
A: The forces go on the left as components, and ma goes on the right.
Extra: ma is the result of the net force, so it never appears as an extra arrow.

---

[Ch02 / Free-Body Diagrams: Transfer]  
Q: A coin is rising after being tossed up (ignore drag). Which arrows belong on its diagram?
A: Only gravity, pointing down.
Extra: The toss has no agent once the coin leaves the hand, so an upward arrow is a "force of motion" error.

---

[Ch02 / Free-Body Diagrams: Limits]  
Q: What can a dot (point-particle) diagram not tell you?
A: Whether the object will spin.
Extra: A dot drops where on the body each force acts, and that placement is what produces rotation.

---

[Ch02 / Weight vs Normal Force: Contrast]  
Q: Why are weight and the normal force not a third-law pair?
A: They act on the same body, differ in type (gravity vs contact) and can be unequal.
Extra: N is solved from ΣF = ma. It equals W only when a_y = 0 and no other vertical forces act.

---

[Ch02 / Scale Readings]  
Q: Why does a scale read N rather than W?
A: A scale reads the size of your push on it, which by the third law equals the normal force on you.
Extra: Anything that changes N changes the reading, even though your weight stays the same.

---

[Ch02 / Scale Readings: Transfer]  
Q: A 60 kg person stands on a scale in a lift accelerating downward at 2 m/s² (g ≈ 9.8 m/s²). What does it read?
A: About 468 N, from N = m(g + a_y) = 60 × (9.8 − 2).
Extra: Take up as positive, so a_y = −2. A downward acceleration lowers N.

---

[Ch02 / Scale Readings: Direction vs Acceleration]  
Q: A lift is moving upward but slowing down. Does the scale read more or less than W?
A: Less than W.
Extra: Slowing while moving up means a_y < 0. Only the sign of a_y matters, not the direction of motion.

---

[Ch02 / Normal Force: Boundary]  
Q: Solving ΣF = ma gives a negative N. What does that mean, and what do you do?
A: Contact has been lost. Re-solve the problem with N = 0.
Extra: A surface can only push, so N ≥ 0.

---

[Ch02 / Free Fall Misconception]  
Q: In free fall, a scale reads zero. Does that mean gravity has vanished?
A: No. Gravity is the only force acting, and only N goes to zero.
Extra: With a_y = −g, N = m(g + a_y) = 0.

---

[Ch02 / Normal Force: Transfer]  
Q: You pull upward with a rope on a box resting on the floor, without lifting it. What happens to N?
A: N decreases.
Extra: ΣFy = 0 gives N + T − W = 0, so N = W − T. An upward extra force lowers N.
