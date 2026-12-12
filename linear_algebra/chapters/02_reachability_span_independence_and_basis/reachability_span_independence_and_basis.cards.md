---
deck: Learning::linear_algebra
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Span] Why can two plane arrows $\mathbf u,\mathbf v$ with different directions reach every target $\mathbf t$?
A: The line through the origin along $\mathbf u$ and the line through $\mathbf t$ along $\mathbf v$ cross exactly once, which fixes both weights.
Extra: If the arrows are parallel, the two lines are parallel or identical, so this unique crossing disappears.

---

Q: [Ch02 / Span] Is $(1,0)$ in the span of $(1,2)$ and $(-2,-4)$?
A: No. Every combination has the form $(m,2m)$, which would require both $m=1$ and $2m=0$.
Extra: $(-2,-4)=-2(1,2)$, so the second arrow adds no new direction.

---

Q: [Ch02 / Span] Do the very unequal arrows $(0.01,0)$ and $(0,500)$ span the plane?
A: Yes: $(x,y)=100x\,(0.01,0)+\frac{y}{500}\,(0,500)$.
Extra: Weights can compensate for any nonzero length, so direction decides the span.

---

Q: [Ch02 / Span] Why can the line $y=x+1$ never be the span of any set of vectors?
A: It misses the origin, and setting every weight to zero always produces the origin.
Extra: A shifted line or plane is not a span.

---

Q: [Ch02 / Independence] Why does checking that $c_1=c_2=0$ solves $c_1\mathbf v_1+c_2\mathbf v_2=\mathbf 0$ tell you nothing about independence?
A: It solves the equation for every pair. Independence requires it to be the only solution.
Extra: One nonzero solution is enough to prove dependence.

---

Q: [Ch02 / Independence] If $c_1\mathbf v_1+c_2\mathbf v_2=\mathbf 0$ with $c_1\neq0$, why is $\mathbf v_1$ redundant?
A: $\mathbf v_1=-\frac{c_2}{c_1}\mathbf v_2$, so anything built with $\mathbf v_1$ can be built from $\mathbf v_2$ alone.
Extra: The nonzero coefficient matters because you must divide by it.

---

Q: [Ch02 / Independence] Why is any pair $\{\mathbf v,\mathbf 0\}$ dependent?
A: $0\,\mathbf v+1\cdot\mathbf 0=\mathbf 0$ is a solution with a nonzero weight.
Extra: This holds even when $\mathbf v$ is nonzero.

---

Q: [Ch02 / Independence] $(1,0)$ and $(1,1)$ are not perpendicular. Does that make them dependent?
A: No. Neither is a scalar multiple of the other, so they are independent.
Extra: Nonzero perpendicular vectors are always independent, but independent vectors need not be perpendicular.

---

Q: [Ch02 / Independence] Give a zero-combination that certifies $(3,-6)$ and $(-1,2)$ are dependent.
A: $1\,(3,-6)+3\,(-1,2)=(0,0)$.
Extra: Opposite arrows still lie on one line through the origin.

---

Q: [Ch02 / Basis] Why does independence force coordinates relative to a basis to be unique?
A: Subtracting two recipes for the same vector gives a zero-combination, so independence forces each pair of weights to match.
Extra: Spanning gives existence of a recipe, while independence gives uniqueness.

---

Q: [Ch02 / Basis] With the dependent pair $(1,2),(2,4)$, why can't you find weights for the target $(1,0)$?
A: The equations $c_1+2c_2=1$ and $2c_1+4c_2=0$ contradict each other.
Extra: A reachable target such as $(3,6)$ has infinitely many recipes, so coordinates still fail to be defined.

---

Q: [Ch02 / Coordinates] Find $[\mathbf v]_B$ for $\mathbf v=(5,1)$ and $B=\big((1,1),(1,-1)\big)$.
A: $(3,2)$
Extra: Check by substitution: $3(1,1)+2(1,-1)=(5,1)$.

---

Q: [Ch02 / Coordinates] For $B=\big((1,0),(1,1)\big)$ and $\mathbf v=(2,1)$, why does $\mathbf v\cdot\mathbf b_1$ give the wrong first coordinate?
A: The basis vectors are not perpendicular, so the dot product with $\mathbf b_1$ also picks up part of the $\mathbf b_2$ contribution.
Extra: The true coordinates are $(1,1)$, and the dot-product shortcut requires perpendicular unit vectors.

---

Q: [Ch02 / Coordinates] If $[\mathbf v]_B=(3,2)$ for $B=(\mathbf b_1,\mathbf b_2)$, what are its coordinates for $B'=(\mathbf b_2,\mathbf b_1)$?
A: $(2,3)$
Extra: A basis is ordered, so the coordinate list changes while the arrow stays put.

---

Q: [Ch02 / Length in 3D] Why does the length of $(x,y,z)$ equal $\sqrt{x^2+y^2+z^2}$?
A: Pythagoras gives the floor diagonal $\sqrt{x^2+y^2}$, then applies again with that diagonal and the height $z$.
Extra: For $n\ge4$, the extended formula is a definition that preserves $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$.

---

Q: [Ch02 / Span in 3D] Without solving equations, name a vector outside the span of $(1,2,0),(3,-1,0),(4,5,0)$.
A: $(0,0,1)$
Extra: Every combination keeps the shared zero in the third slot, trapping the span in that coordinate plane.

---

Q: [Ch02 / Span in 3D] Three vectors in 3D satisfy $\mathbf v_3=\mathbf v_1+\mathbf v_2$. Why can't they span all of 3D?
A: $\mathbf v_3$ adds no new direction, leaving at most two directions.
Extra: This relies on having only three vectors; with four or more, one redundancy alone does not rule out spanning 3D.

---

Q: [Ch02 / Span in 3D] If no vector among three in 3D is a multiple of another, must they span all of 3D?
A: No. For example, $(1,0,0),(0,1,0),(1,1,0)$ span only a plane.
Extra: Redundancy can involve a combination of several vectors, which pairwise checks miss.

---

Q: [Ch02 / Dimension] What can you conclude about the independence of any four vectors in 3D?
A: They are dependent.
Extra: There are at most three independent directions, but having four vectors does not guarantee they span 3D.

---

Q: [Ch02 / Keep-or-drop] What is the dimension of the span of $(1,0,1),(2,0,2),(0,1,0),(1,1,1)$?
A: $2$: keep the first and third, since the second is twice the first and the fourth is their sum.
Extra: Dimension counts new directions, not the number of vectors listed.

---

Q: [Ch02 / Perpendicular witness] If $\mathbf w$ is perpendicular to every basis vector, why does $\mathbf w\cdot\mathbf t\neq0$ prove $\mathbf t$ is outside the span?
A: Every vector in the span is a combination of the basis, so its dot product with $\mathbf w$ must be $0$.
Extra: The dot product distributes over the weighted sum.

---

Q: [Ch02 / Perpendicular witness] Use $\mathbf w=(1,1,-1)$ to decide whether $(1,1,1)$ is in the span of $(1,0,1)$ and $(0,1,1)$.
A: It is not: $\mathbf w$ has dot product $0$ with both spanning vectors but $1$ with the target.
Extra: These three dot products form a complete, checkable certificate.

---

Q: [Ch02 / Perpendicular witness] If one perpendicular witness gives $\mathbf w\cdot\mathbf t=0$, is $\mathbf t$ proven reachable?
A: No. For the span of $(1,0,0)$, $\mathbf w=(0,0,1)$ gives zero with $\mathbf t=(0,1,0)$, which is still unreachable.
Extra: A nonzero result rules a target out, but a single zero result may miss another direction.
