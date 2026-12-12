---
deck: Learning::linear_algebra
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / Determinant] Why does $\lvert\det M\rvert$ scale the area of *every* region, not just the unit square?
A: A linear map keeps the grid evenly spaced, so every region is stretched by the same factor as the unit square.
Extra: Columns are where the basis arrows land, so the unit square's image shows the factor for the whole plane.

---

Q: [Ch5 / Determinant] Where does $ad-bc$ come from geometrically for columns $(a,c)$ and $(b,d)$?
A: Take the bounding box of the image parallelogram and subtract the leftover corner pieces; what remains is $ad-bc$.
Extra: "Box minus leftovers" is the one-line rebuild when you forget the formula.

---

Q: [Ch5 / Determinant] A matrix has $\det=-3$. What does the $-3$ tell you, split into magnitude and sign?
A: Areas grow by a factor of 3, and orientation is flipped (a mirror image).
Extra: Area is $\lvert\det\rvert$; the sign only records the flip.

---

Q: [Ch5 / Determinant] Why does a 2×2 matrix whose columns lie on one line have $\det=0$?
A: The unit square lands on a segment with no height, so its image has zero area.
Extra: Zero determinant means collapse onto a line or point.

---

Q: [Ch5 / Determinant] Contrast: for $M=\begin{bmatrix}2&1\quad 4&2\end{bmatrix}$, what is $\det M$ and what does $M$ do to the plane?
A: $\det M=4-4=0$, so $M$ squashes the whole plane onto the line through $(1,2)$.
Extra: The columns $(2,4)$ and $(1,2)$ are parallel, so the image has no area.

---

Q: [Ch5 / Determinant] Is $\det(A+B)=\det A+\det B$? Give a counterexample.
A: No. $A=\mathrm{diag}(1,0)$ and $B=\mathrm{diag}(0,1)$ both have $\det 0$, but $A+B=I$ has $\det 1$.
Extra: Determinant measures area scaling, which is not additive over matrix sums.

---

Q: [Ch5 / Determinant] Habit check: before computing a 2×2 determinant, what should you do first?
A: Sketch the columns and call the sign (flip or not, collapsed or not), then compute.
Extra: The sketch catches sign errors and tells you in advance whether the answer should be 0.

---

Q: [Ch5 / Inverse] Why can a matrix with $\det=0$ have no inverse?
A: It collapses space, so different inputs share the same output, and no rule can tell which input to return.
Extra: Zero determinant ⇒ collapse ⇒ shared outputs ⇒ no undo.

---

Q: [Ch5 / Inverse] Why does $\det$ appear in the denominator of the 2×2 inverse formula?
A: Solving $AB=I$ column by column by elimination produces $ad-bc$ in every answer.
Extra: This is also why the formula fails exactly when $ad-bc=0$.

---

Q: [Ch5 / Inverse] Why does $AB=I$ split into two smaller problems?
A: Each column of $B$ solves $A\,b_j=e_j$, which is a separate "two equations, two unknowns" system.
Extra: Both systems share the same coefficient matrix, so elimination gives the same $ad-bc$ in each.

---

Q: [Ch5 / Inverse] Compute $\begin{pmatrix}2&1\quad 5&3\end{pmatrix}^{-1}$ using swap, negate, divide.
A: $\det=1$, so the inverse is $\begin{pmatrix}3&-1\quad -5&2\end{pmatrix}$.
Extra: Check by multiplying; you should get $I$.

---

Q: [Ch5 / Inverse] Contrast: is $A^{-1}$ the matrix of entry-by-entry reciprocals $1/a_{ij}$?
A: No. $A^{-1}$ is the matrix satisfying $A^{-1}A=AA^{-1}=I$, the undo transformation.
Extra: The notation does not mean $1/A$; entrywise reciprocals do not undo anything.

---

Q: [Ch5 / Inverse] Boundary: a matrix has a negative determinant. Can it still be inverted?
A: Yes. A negative determinant flips orientation but loses no information, so it can be undone.
Extra: Only $\det=0$ blocks the inverse.

---

Q: [Ch5 / Inverse] Boundary: when does the swap-negate-divide recipe apply?
A: Only to 2×2 matrices.
Extra: Larger matrices need a systematic method such as Gaussian elimination.

---

Q: [Ch5 / Gaussian Elimination] Why do row operations never change the solution set?
A: Each operation can be undone by another row operation, so no solutions are gained or lost.
Extra: The equations change but the solution set is invariant.

---

Q: [Ch5 / Gaussian Elimination] Contrast: what do the rows $0=0$ and $0=5$ each mean in echelon form?
A: $0=0$ is harmless redundancy; $0=5$ is a contradiction, so there is no solution.
Extra: Check for a contradiction first, then look for free variables.

---

Q: [Ch5 / Gaussian Elimination] You want a pivot but the entry is zero. What do you do?
A: Swap with a row below that has a nonzero entry there; if every candidate is zero, move to the next column.
Extra: A column with no available pivot is where a free variable will appear.

---

Q: [Ch5 / Gaussian Elimination] Why is the column to the right of the bar never a "free" column?
A: It holds the constants, not an unknown, so it cannot be assigned freely.
Extra: Free variables correspond only to coefficient columns without pivots.

---

Q: [Ch5 / Gaussian Elimination] After elimination you reach $\left[\begin{smallmatrix}1&2&0&|&3\quad 0&0&1&|&4\end{smallmatrix}\right]$ in $x,y,z$. What is the full solution?
A: $y=t$ is free, so $(x,y,z)=(3-2t,\;t,\;4)$ for any $t$.
Extra: Report every free variable; one sample solution is not the answer.

---

Q: [Ch5 / Null Space & Rank] Contrast: for a 2×3 matrix $A$, where do the null space and column space each live?
A: The null space lies in the input space $\mathbb{R}^3$; the column space lies in the output space $\mathbb{R}^2$.
Extra: So $(1,2)$ cannot be a null vector of a 2×3 matrix; it has the wrong number of entries.

---

Q: [Ch5 / Null Space & Rank] A 3×5 matrix has rank 2. What is its nullity, and why?
A: Nullity is 3, because rank + nullity equals the number of columns, 5.
Extra: Pivots count the rank and free variables count the nullity, and every column is one or the other.

---

Q: [Ch5 / Null Space & Rank] Why does a nonzero null vector imply the columns are dependent?
A: Its entries are weights that combine the columns to $\mathbf 0$, which is exactly a dependence.
Extra: Example: $(-2,1)$ in the null space means $-2\cdot\text{col}_1+\text{col}_2=\mathbf 0$.

---

Q: [Ch5 / Null Space & Rank] Why must you read a basis for the column space from the *original* matrix's pivot columns?
A: Row operations keep the null space but change the column space, so the reduced columns are not in the original span.
Extra: The pivot positions identify which original columns to keep.

---

Q: [Ch5 / Null Space & Rank] Is it true that a nonzero matrix sends only $\mathbf 0$ to $\mathbf 0$?
A: No. A nonzero matrix can have a nonzero null space, e.g. $A(-2,1)=\mathbf 0$ when $\text{col}_2=2\,\text{col}_1$.
Extra: What matters is whether the columns are dependent, not whether the entries are zero.

---

Q: [Ch5 / 3×3 Determinants] You must find a 3×3 determinant. What is the order of shortcuts to try?
A: First check whether a column is built from the others (answer 0), then whether it is triangular (multiply the diagonal), otherwise expand down the column with the most zeros.
Extra: Fewer nonzero entries mean fewer 2×2 determinants to compute.

---

Q: [Ch5 / 3×3 Determinants] Why does cofactor expansion work?
A: Split one column into basis arrows; each piece contributes a signed 2×2 area from the remaining columns.
Extra: Every column choice gives the same value because the underlying volume is the same.

---

Q: [Ch5 / 3×3 Determinants] Contrast: what is a position sign versus an entry's own sign in a cofactor expansion?
A: The position sign comes from the checkerboard pattern; the entry sign belongs to the number itself, and both multiply the 2×2 determinant.
Extra: Forgetting the checkerboard is the most common expansion error.

---

Q: [Ch5 / 3×3 Determinants] Why is $\det(2A)=8\det A$ for a 3×3 matrix, not $2\det A$?
A: Doubling the matrix doubles all three columns, so volume scales by $2\cdot2\cdot2=2^3$.
Extra: For an $n\times n$ matrix, $\det(cA)=c^n\det A$.

---

Q: [Ch5 / 3×3 Determinants] Why does swapping two columns flip the sign of a determinant?
A: Swapping the columns mirrors the orientation of the box while its volume stays the same.
Extra: The magnitude $\lvert\det\rvert$ is unchanged.

---

Q: [Ch5 / Synthesis] What question does $Ax=b$ ask in terms of the columns of $A$?
A: Whether $b$ is a combination of the columns of $A$, i.e. whether $b$ lies in the column space.
Extra: The entries of $x$ are the weights of that combination.

---

Q: [Ch5 / Synthesis] Why is every solution of $Ax=b$ of the form "one particular solution plus a null vector"?
A: Any two solutions differ by a vector $v$ with $Av=\mathbf 0$, so $v$ is in the null space.
Extra: Hence a null space of $\{0\}$ means at most one solution.

---

Q: [Ch5 / Synthesis] Why does a square matrix with $n$ pivots make every $b$ reachable?
A: No free variables means $n$ pivots, and squareness puts a pivot in every row, so no row can force a condition on $b$.
Extra: A pivot-free row would produce $0=$ (something in $b$), which is a contradiction for some $b$.

---

Q: [Ch5 / Synthesis] Why does a square matrix with $\det\ne0$ have an inverse?
A: Every $b$ is reachable and each solution is unique, so each output has exactly one input, and that rule is $A^{-1}$.
Extra: Existence plus uniqueness is precisely what an undo rule needs.

---

Q: [Ch5 / Synthesis] Boundary: does $\det A=0$ mean $Ax=b$ has no solution?
A: No. It only means a solution is not guaranteed; if $b$ is in the column space, there are infinitely many.
Extra: Reachable $b$ lie in the column space, and the null space gives the infinite family.

---

Q: [Ch5 / Synthesis] Does $Ax=\mathbf 0$ always have a unique solution because $x=\mathbf 0$ works?
A: No. $x=\mathbf 0$ always works, but uniqueness requires the null space to be only $\{\mathbf 0\}$.
Extra: A nonzero null vector gives infinitely many solutions to $Ax=\mathbf 0$.

---

Q: [Ch5 / Synthesis] Third column of a 3×3 matrix $A$ equals col₁ + col₂. Give a null vector and the consequence for $\det A$.
A: $(1,1,-1)$ is a null vector, so $\det A=0$ and $A$ is not invertible.
Extra: The weights $1\cdot c_1+1\cdot c_2-1\cdot c_3=\mathbf 0$ show the box is flat.

---

Q: [Ch5 / Synthesis] Boundary: does the equivalence "det≠0 ⇔ independent columns ⇔ every $b$ reachable ⇔ unique solutions" hold for a 2×3 matrix?
A: No. With independent rows it reaches every $b\in\mathbb{R}^2$, but it always has free variables, so solutions are never unique.
Extra: The equivalence needs a square matrix, so that "a pivot in every row" and "a pivot in every column" coincide.
