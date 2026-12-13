---
deck: Learning::algorithms
tags: [weave, ch12]
status: draft
---

Q: [Ch12 / P and pseudo-polynomial time] Why is a Θ(nW) algorithm not a polynomial-time algorithm when W is a numeric input value?
A: Input size is measured in bits, and adding one bit to W doubles its value, so the running time grows exponentially in the bit length of W.
Extra: This is why such algorithms are called pseudo-polynomial: polynomial in the numeric value, not in the encoding length.

---

Q: [Ch12 / NP definition] What two conditions must hold for a problem to be in NP, and which part makes it a claim about verification rather than solving?
A: Every yes-instance has a short certificate that a polynomial-time verifier accepts, and no-instance has any certificate the verifier accepts. The verifier check is the part about verification.
Extra: Nothing requires finding the certificate quickly, which is why membership in NP is about checking, not solving.

---

Q: [Ch12 / P vs NP] Why does P ⊆ NP hold?
A: A polynomial-time solver can simply ignore the certificate and decide the instance itself, so it serves as a valid verifier.
Extra: The open question is the reverse containment: whether easy verification always implies easy solving.

---

Q: [Ch12 / Misconceptions] Someone says "NP means not polynomial, so NP problems are hard." What is wrong with this?
A: NP contains P, so it includes easy problems, and the name comes from nondeterministic polynomial time (a machine model), not from "not polynomial".
Extra: Hardness requires a separate argument (reductions), not mere membership in NP.

---

Q: [Ch12 / Reductions] What three obligations must a proof of A ≤ₚ B discharge?
A: The map f runs in polynomial time, yes-instances of A map to yes-instances of B, and a yes-instance f(x) of B pulls back to a yes-instance x of A.
Extra: Skipping the pull-back direction is the classic error, since f could map everything to a yes-instance of B.

---

Q: [Ch12 / Reductions] Why does A ≤ₚ B let you conclude that A is hard when B is known to be easy? Wait, which way does it go, and why?
A: It goes the other way: B easy implies A easy, because f plus a fast solver for B gives a fast solver for A. Contrapositively, A hard implies B hard.
Extra: A reduction transfers hardness forward from the known-hard problem to the new one, so you reduce known-hard to yours.

---

Q: [Ch12 / Reductions] To prove your new problem X is hard, which direction should the reduction go, and what is the common mistake?
A: Reduce a known-hard problem to X (known-hard ≤ₚ X). The common mistake is reducing X to the known-hard problem, which only shows X is no harder than it.
Extra: Hardness flows along the reduction arrow, from source to target.

---

Q: [Ch12 / Reductions] Why must the translation function f be restricted to polynomial time?
A: With exponential time, f could solve A itself (when A is solvable in that time) and then output a fixed yes- or no-instance of B, making the reduction meaningless.
Extra: The polynomial bound is what keeps f from doing all the work, so hardness transfers instead of being trivially destroyed.

---

Q: [Ch12 / Reductions] Does the reduction function f need to know whether x is a yes-instance?
A: No. f only has to preserve the answer: x is yes for A exactly when f(x) is yes for B.
Extra: If f could determine the answer, it would be solving A, not translating it.

---

Q: [Ch12 / Reductions] In the backward direction of a reduction proof, why must you start from an arbitrary solution of f(x) rather than the one built in the forward proof?
A: The solver for B may return any valid solution, not the one your forward construction produced, so the pull-back must work for all of them.
Extra: A backward proof that only handles your own constructed solution does not establish that f(x) yes implies x yes.

---

Q: [Ch12 / Independent set and clique] Why does complementing the graph turn independent sets into cliques?
A: Complementation swaps adjacent and non-adjacent pairs of distinct vertices, so a set with no internal edges in G has all internal edges in the complement.
Extra: This gives Independent Set ≤ₚ Clique with the same k and the same vertex set.

---

Q: [Ch12 / Vertex cover] Why is S independent in G exactly when V \ S is a vertex cover, and what reduction follows?
A: Every edge must have at most one endpoint in S, equivalently at least one endpoint outside S, so V \ S touches every edge. This gives (G, k) ↦ (G, n − k).
Extra: The same graph is reused, so the map is trivially polynomial-time and works in both directions.

---

Q: [Ch12 / NP-completeness] What two separate obligations make a problem NP-complete, and why is neither sufficient alone?
A: It must be in NP (has a certificate and verifier) and every NP problem must reduce to it (NP-hard). Membership alone includes easy problems, and hardness alone can hold for problems outside NP.
Extra: Membership is proved with a verifier, hardness with a reduction, and they are independent arguments.

---

Q: [Ch12 / NP-completeness] Why does a problem being in NP not make it NP-complete?
A: Every problem in P is also in NP, so membership says nothing about hardness. Hardness requires a reduction from a known NP-complete problem.
Extra: Both the verifier and the reduction appear in every NP-completeness proof.

---

Q: [Ch12 / Transfer lemma] Why can hardness of one NP-complete problem be pushed to a new problem through a single reduction?
A: Every NP problem reduces to the known NP-complete problem, and composing that reduction with yours is still polynomial, so every NP problem reduces to the new problem too.
Extra: Polynomial maps compose into polynomial maps, which is what makes chains of reductions valid.

---

Q: [Ch12 / Gadget reduction] In the 3-SAT to Independent Set reduction, what does each gadget component enforce?
A: Triangles force at most one pick per clause, conflict edges between a literal and its negation force a consistent assignment, and k = m forces every clause to have exactly one pick.
Extra: Each component removes one way an independent set of size m could fail to encode a satisfying assignment.

---

Q: [Ch12 / Gadget reduction] Why do the triangle, conflict edges, and k = m together make "independent set of size m" equivalent to "satisfiable"?
A: Forward: pick one true literal per clause, which is independent since true literals never conflict. Backward: m picks across m triangles must hit each clause once, and no conflict edges means the chosen literals define a consistent assignment.
Extra: Each direction of the equivalence needs its own argument.

---

Q: [Ch12 / Proof checklist] Name the proof structure for showing a new problem B is NP-complete.
A: Show B ∈ NP with a certificate and polynomial verifier, pick a known NP-complete C, map C-instances to B-instances, prove both directions of correctness, show the map is polynomial, and invoke the transfer lemma.
Extra: Forgetting the NP membership step is the most common omission.

---

Q: [Ch12 / Boundary] Does NP-complete mean every instance of the problem is intractable?
A: No. NP-completeness is a statement about worst-case growth over all inputs, and many individual instances or restricted families can be solved quickly.
Extra: This is why SAT solvers handle huge practical instances despite SAT being NP-complete.

---

Q: [Ch12 / Verification vs solving] Why does easy verification not obviously imply easy solving?
A: Verifying checks one candidate, while brute-force solving must try up to 2ⁿ candidates, and whether a fundamentally better search exists is open.
Extra: This gap is exactly the P vs NP question.
