---
deck: Learning::linear_algebra
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Eigenvector vs eigenvalue] If $A\mathbf{v}=\lambda\mathbf{v}$, what exactly is preserved, the vector or the line?
A: The line (direction) is preserved. The vector itself is unchanged only when $\lambda=1$.
Extra: For other $\lambda$ the arrow is scaled along the same line; $\lambda<0$ flips it to the opposite side but it stays on the line.

---

Q: [Ch6 / Reading $\lambda$] What happens geometrically to an eigenvector when $\lambda<0$ versus $0<\lambda<1$?
A: $\lambda<0$ flips it to the opposite side of the line (and scales it by $|\lambda|$). $0<\lambda<1$ shrinks it without flipping.
Extra: The sign of $\lambda$ controls direction along the line, and $|\lambda|$ controls the stretch.

---

Q: [Ch6 / Eigenvalue zero] Can $\lambda=0$ be an eigenvalue, and what does it do to the eigenvector?
A: Yes. The eigenvector is crushed to the origin, so $A$ collapses that direction.
Extra: Eigenvectors must be nonzero, but eigenvalues may be zero; this is equivalent to $\det A=0$.

---

Q: [Ch6 / Existence boundary] Why does a 90° rotation of the plane have no real eigenvectors?
A: Every nonzero arrow is turned off its line, so no line is preserved.
Extra: Algebraically, its characteristic polynomial has negative discriminant, so there are no real eigenvalues.

---

Q: [Ch6 / Causal edge] Why does an arrow stay on its line only if all its components are scaled by the same factor?
A: Unequal scaling of the components changes their ratio, and the ratio fixes the direction.
Extra: This is why axis scalings bend every arrow that is not on an axis (when the two scale factors differ).

---

Q: [Ch6 / Characteristic equation derivation] Why does $A\mathbf{v}=\lambda\mathbf{v}$ with $\mathbf{v}\neq\mathbf{0}$ force $\det(A-\lambda I)=0$?
A: It rewrites as $(A-\lambda I)\mathbf{v}=\mathbf{0}$ with a nonzero solution, so $A-\lambda I$ is not invertible, so its determinant is zero.
Extra: An invertible matrix would force $\mathbf{v}=\mathbf{0}$, which is excluded.

---

Q: [Ch6 / Characteristic equation] Why do we set $\det(A-\lambda I)=0$ rather than $\det A=0$?
A: $\det A=0$ only detects whether $0$ is an eigenvalue. Subtracting $\lambda I$ tests whether a specific $\lambda$ makes the matrix singular.
Extra: $\det A=0$ is just the special case $\lambda=0$.

---

Q: [Ch6 / Building $A-\lambda I$] What is the common error when forming $A-\lambda I$, and what is the correct operation?
A: The error is subtracting $\lambda$ from every entry. The correct operation subtracts $\lambda$ from the diagonal entries only.
Extra: $\lambda I$ has zeros off the diagonal, so off-diagonal entries are unchanged.

---

Q: [Ch6 / Boundary of the method] Why must $A$ be square for the eigenvalue equation to make sense?
A: $A\mathbf{v}$ must land in the same space as $\mathbf{v}$ to be compared with $\lambda\mathbf{v}$, which requires equal input and output dimensions.
Extra: Only then is $A-\lambda I$ even defined.

---

Q: [Ch6 / Finding eigenvectors] Given an eigenvalue $\lambda$, how do you find all its eigenvectors?
A: Find the null space of $A-\lambda I$ and keep the nonzero vectors.
Extra: Row-reduce $A-\lambda I$, never $A$; row operations on $A$ do not preserve its eigenvalues.

---

Q: [Ch6 / Elimination diagnostic] After row-reducing $A-\lambda I$ for a 2×2 matrix, what does having two pivots (no zero row) tell you?
A: Something is wrong: either $\lambda$ is not an eigenvalue or the diagonal subtraction was botched.
Extra: A true eigenvalue makes $A-\lambda I$ singular, which guarantees a zero row and a free variable.

---

Q: [Ch6 / Free variable choice] Why shouldn't you always take $y$ as the free variable when solving $(A-\lambda I)\mathbf{v}=\mathbf{0}$?
A: The free variable belongs to the column with no pivot, which depends on the reduced matrix.
Extra: Choosing the wrong variable can force a division or a zero vector.

---

Q: [Ch6 / Eigenspace structure] Why is "one eigenvalue, one eigenvector" wrong, and what is the right statement?
A: Any nonzero multiple of an eigenvector is also an eigenvector, so each eigenvalue owns a whole line (at least).
Extra: $A(c\mathbf{v})=cA\mathbf{v}=\lambda(c\mathbf{v})$ for any nonzero $c$.

---

Q: [Ch6 / Verification] Transfer: you found $\mathbf{v}$ for an eigenvalue $\lambda$. What single check catches nearly every arithmetic slip?
A: Compute $A\mathbf{v}$ and $\lambda\mathbf{v}$ separately and confirm they are equal.
Extra: It catches wrong subtractions, wrong free variables, and mismatched $\lambda$.

---

Q: [Ch6 / Trace and determinant] For a 2×2 matrix, what do the sum and product of the eigenvalues equal?
A: The sum equals $\operatorname{tr}(A)$ and the product equals $\det A$.
Extra: They come from $p(\lambda)=\lambda^2-\operatorname{tr}(A)\lambda+\det A$ and the quadratic formula's $\pm\sqrt{D}$ cancelling in the sum.

---

Q: [Ch6 / Why product equals determinant] Geometrically, why does $\lambda_1\lambda_2=\det A$?
A: Area is stretched by $\lambda_1$ along one eigen-direction and $\lambda_2$ along the other, and $\det A$ is the area scale factor.
Extra: A negative product means opposite-sign eigenvalues, i.e. an orientation flip.

---

Q: [Ch6 / Sum vs product check] Which error does the sum check miss that the product check catches, and why?
A: Guessing the diagonal entries as eigenvalues passes the sum check (diagonal sums to the trace) but usually fails the product check.
Extra: The diagonal entries are the eigenvalues only when $bc=0$, i.e. the matrix is triangular.

---

Q: [Ch6 / Check blindness] Which error does the product check miss, and why should you run both checks?
A: A double sign flip leaves the product unchanged but flips the sum.
Extra: Each check alone is blind to some mistakes; together they catch most.

---

Q: [Ch6 / Check hygiene] Why must you compute trace and determinant from the matrix entries rather than from your own characteristic polynomial?
A: If the polynomial is wrong, checking against its own coefficients just confirms the error.
Extra: The check is only independent if its inputs come straight from $A$.

---

Q: [Ch6 / Discriminant sorting] For a 2×2 matrix, what does the sign of $\Delta=(\operatorname{tr}A)^2-4\det A$ tell you about real eigenvalues?
A: $\Delta>0$ gives two distinct real eigenvalues, $\Delta=0$ gives one repeated eigenvalue, and $\Delta<0$ gives none.
Extra: $\Delta<0$ is the rotation signature.

---

Q: [Ch6 / Distinct eigenvalues] Why does $\Delta>0$ guarantee two independent eigen-directions in 2×2?
A: One arrow cannot be scaled by two different numbers, so the eigenvectors for $\lambda_1\neq\lambda_2$ lie on different lines.
Extra: Different eigenvalues own different lines.

---

Q: [Ch6 / Repeated eigenvalue contrast] A 2×2 matrix has a repeated eigenvalue $\lambda$. When does it still have two independent eigenvectors?
A: Exactly when $A=\lambda I$ (uniform scaling), so $A-\lambda I=0$ and every direction works.
Extra: Otherwise $A-\lambda I\neq 0$ gives a single line, and the matrix is defective (shear).

---

Q: [Ch6 / Three motions] Contrast rotation, uniform scaling, and shear by how many eigen-directions each has in 2×2.
A: Rotation has none, uniform scaling has all directions, and shear has exactly one.
Extra: This refutes both "every 2×2 matrix has two eigenvectors" and "repeated eigenvalue means one direction."

---

Q: [Ch6 / Defective matrix] Why does "repeated eigenvalue" not determine how many independent eigenvectors there are?
A: The count of independent eigenvectors equals the free variables in $A-\lambda I$, and that can be fewer than the multiplicity.
Extra: Uniform scaling gets all directions, shear gets one, with the same repeated eigenvalue.

---

Q: [Ch6 / 3×3 strategy] When expanding $\det(A-\lambda I)$ for a 3×3 matrix, what should you do after getting a product of factors?
A: Stop and set each factor to zero rather than multiplying out the cubic.
Extra: Expanding hides the roots and turns an easy factored problem into root-guessing.

---

Q: [Ch6 / 3×3 setup] Why expand the determinant along a row or column with zeros?
A: Zero entries kill cofactor terms, and often leave a common factor of $(\text{something}-\lambda)$.
Extra: Write the sign grid first; a single wrong cofactor sign changes the whole polynomial.

---

Q: [Ch6 / 3×3 quadratic factor] If a 3×3 characteristic polynomial leaves a quadratic factor with negative discriminant, what do you report?
A: Only the surviving real eigenvalues, since the quadratic contributes none.
Extra: This is not an arithmetic mistake; it is the rotation signature embedded in a 3×3.

---

Q: [Ch6 / 3×3 eigenspace dimension] A factor $(\lambda-\mu)^k$ appears in a 3×3 characteristic polynomial. What range can the eigenspace dimension for $\mu$ take?
A: Between 1 and $k$, found by counting free variables in the row reduction of $A-\mu I$.
Extra: A repeated factor does not guarantee a plane; the eigenspace may be only a line (defective).

---

Q: [Ch6 / Eigenspace geometry] In 3D, what shapes can an eigenspace take, and what determines which?
A: A line, a plane, or all of 3D through the origin, according to whether $A-\lambda I$ row-reduces to 2, 1, or 0 pivots (1, 2, or 3 free variables).
Extra: Eigenspace dimension equals the number of free variables.

---

Q: [Ch6 / Eigenspace vs eigenvector] The zero vector lies in every eigenspace. Why is it still not an eigenvector?
A: The eigenspace is the null space of $A-\lambda I$, which is a subspace and must contain $\mathbf{0}$, but eigenvectors are only the nonzero members.
Extra: Eigenspace = eigenvectors plus $\mathbf{0}$.

---

Q: [Ch6 / Workshop procedure] Transfer: you are handed a square matrix and asked for its eigen-directions. What is the correct order of attack?
A: Compute trace and determinant, solve $\det(A-\lambda I)=0$, check the eigenvalues against trace and determinant, then row-reduce $A-\lambda I$ for each $\lambda$ and verify $A\mathbf{v}=\lambda\mathbf{v}$.
Extra: Checks come before the eigenvector work so a bad $\lambda$ is caught early.

---

Q: [Ch6 / Row reduction trap] Why is row-reducing $A$ and reading the diagonal as eigenvalues invalid?
A: Row operations do not preserve eigenvalues of $A$; they only preserve the null space of the matrix being reduced.
Extra: Reduce $A-\lambda I$ to find eigenvectors, and use $\det(A-\lambda I)=0$ to find eigenvalues.

---

Q: [Ch6 / Verification trap] Why is it unsafe to accept an eigenvector just because its eigenvalue was correct?
A: A slip in elimination or the free-variable choice can give a vector that is not in the null space of $A-\lambda I$.
Extra: Only $A\mathbf{v}=\lambda\mathbf{v}$ confirms the pair.

---

Q: [Ch6 / Missing direction check] After finding eigenvalues for a repeated root, what step exposes a missing eigen-direction?
A: Counting the free variables (independent solutions) of $A-\lambda I$ and comparing to the multiplicity of $\lambda$.
Extra: Fewer free variables than multiplicity means the matrix is defective.
