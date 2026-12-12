---
deck: Learning::linear_algebra
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Change of Basis] In $A_B=P^{-1}AP$, why is $P$ the rightmost factor?
A: $A$ only understands standard addresses, so a $B$-recipe must pass through $P$ before $A$ can act on it.
Extra: Products act right to left, so the first translation applied to the input sits closest to the input.

---

Q: [Ch07 / Change of Basis] Why does $P^{-1}$ come last, on the left, in $A_B=P^{-1}AP$?
A: $A$'s output is a standard address, but we want a $B$-recipe, and $P^{-1}$ reads a recipe off a standard vector.
Extra: $P$ builds vectors from recipes, so undoing it converts the output back into recipes.

---

Q: [Ch07 / Change of Basis] Contrast: which direction does $P=[\mathbf b_1\ \mathbf b_2]$ convert, and what does $P(2,1)$ tell you?
A: $P$ converts $B$-recipes to standard coordinates, so $P(2,1)=2\mathbf b_1+\mathbf b_2=(5,3)$, not $(1,0)$.
Extra: Reading a recipe from a standard vector is the job of $P^{-1}$.

---

Q: [Ch07 / Change of Basis] Contrast: why does $PAP^{-1}$ fail as the matrix of $A$ in the $B$ basis, even though it uses the same three matrices?
A: The translators are applied in the wrong order, so the test vector gives $(3,2)$ instead of $(-3,5)$.
Extra: $P^{-1}AP$ is correct because the input is a recipe, so $P$ must act first.

---

Q: [Ch07 / Change of Basis] Transfer: how can you compute $A_B$ column by column without multiplying $P^{-1}AP$?
A: Column $j$ of $A_B$ is the $B$-recipe of $A\mathbf b_j$.
Extra: This is an independent check on the triple product, and $\operatorname{tr}A_B=\operatorname{tr}A$ and $\det A_B=\det A$ give a quick arithmetic sanity check.

---

Q: [Ch07 / Change of Basis] Why must $\det P\ne 0$ for a valid change of basis?
A: A true basis makes $P$ invertible, so $P^{-1}$ exists and every vector has a unique recipe.
Extra: A zero determinant means the columns are dependent, so recipes are non-unique and some vectors have none.

---

Q: [Ch07 / Diagonalization] Why do the columns of $P$ have to be eigenvectors for $AP=PD$ to hold?
A: Column $j$ of $AP$ is $A\mathbf v_j$ and column $j$ of $PD$ is $d_j\mathbf v_j$, so equality demands $A\mathbf v_j=d_j\mathbf v_j$.
Extra: Right-multiplying by $D$ scales columns, which is why column $j$ pairs with entry $d_j$.

---

Q: [Ch07 / Diagonalization] How do you get from $AP=PD$ to $A=PDP^{-1}$, and what does it require?
A: Multiply on the right by $P^{-1}$, which requires $P$ to be invertible.
Extra: Invertibility holds exactly when the $n$ eigenvector columns are independent.

---

Q: [Ch07 / Diagonalization] How should you read $A=PDP^{-1}$ as a motion?
A: Right to left: $P^{-1}$ translates into eigen-coordinates, $D$ scales each coordinate independently, and $P$ translates back out.
Extra: $D\mathbf e_j=d_j\mathbf e_j$ is why the scaling step is so simple.

---

Q: [Ch07 / Diagonalization] What is the exact condition for an $n\times n$ matrix to be diagonalizable?
A: It must have $n$ linearly independent eigenvectors.
Extra: Distinct eigenvalues are sufficient but not necessary, since a repeated eigenvalue can still supply enough eigenvectors.

---

Q: [Ch07 / Diagonalization] Contrast: a repeated eigenvalue can either keep a matrix diagonalizable or break it. What single quantity decides which?
A: The dimension of the eigenspace $\operatorname{null}(A-\lambda I)$ compared with the multiplicity of $\lambda$.
Extra: The matrix is diagonalizable only if every eigenvalue's eigenspace dimension equals its multiplicity.

---

Q: [Ch07 / Diagonalization] Transfer: why is $\begin{bmatrix}3&1\quad 0&3\end{bmatrix}$ not diagonalizable?
A: The eigenvalue 3 is repeated, but $\operatorname{null}(A-3I)$ is one-dimensional, so there are only 1 of the 2 needed independent eigenvectors.
Extra: $A-3I=\begin{bmatrix}0&1\quad 0&0\end{bmatrix}$ has rank 1, so only the line spanned by $(1,0)$ survives.

---

Q: [Ch07 / Diagonalization] Why is a 90° rotation of the plane not diagonalizable over the reals?
A: It sends every nonzero vector off its own line, so it has no real eigenvector at all.
Extra: The characteristic equation has no real roots, so there is no real $P$ to build.

---

Q: [Ch07 / Diagonalization] If you swap columns 1 and 2 of $P$, what must you do to $D$, and why?
A: Swap $d_1$ and $d_2$ as well, so each eigenvalue stays beside its own eigenvector.
Extra: Order is free only when the columns of $P$ and the entries of $D$ are permuted together.

---

Q: [Ch07 / Matrix Powers] Why does $A^n=PD^nP^{-1}$ need the translators only once?
A: In $(PDP^{-1})(PDP^{-1})\cdots$ every inner $P^{-1}P$ cancels to $I$, leaving $P$ at one end and $P^{-1}$ at the other.
Extra: $D^n$ is then just each diagonal entry raised to the $n$th power.

---

Q: [Ch07 / Matrix Powers] Why can't you compute $A^n$ by raising each entry of $A$ to the $n$th power?
A: Matrix multiplication takes row-by-column sums, so cross terms appear that entry-wise powering ignores.
Extra: Only the diagonal $D$ has no cross terms, so entry-wise powering is valid there and nowhere else.

---

Q: [Ch07 / Matrix Powers] Why does the dominant eigenvalue's eigenvector end up controlling the direction of $A^n\mathbf x_0$?
A: Each eigen-coordinate scales by its own $\lambda_i^n$, and the ratios $(\lambda_2/\lambda_1)^n\to0$, so the dominant piece swamps the others.
Extra: The coordinates never interact, so the comparison is only between the pieces' growth rates.

---

Q: [Ch07 / Matrix Powers] Boundary: what goes wrong if $\mathbf x_0$ has no component along the dominant eigenvector ($c_1=0$)?
A: The dominant piece is absent from the start, so the next-largest eigenvalue takes over the long-run behavior.
Extra: The dominant eigenvalue wins only among the pieces actually present in $\mathbf x_0$.

---

Q: [Ch07 / Matrix Powers] Boundary: why is there no single settling direction when the eigenvalues are $2$ and $-2$?
A: Both have the same absolute value, so neither piece dominates and the ratio of the two does not go to 0.
Extra: The mix of the two pieces keeps oscillating, so there is no guarantee of a single limiting direction.

---

Q: [Ch07 / Matrix Powers] Transfer: eigenvalues are $1$ and $0.4$ and $c_1\ne0$. What happens to $A^n\mathbf x_0$ as $n\to\infty$?
A: It settles onto the fixed vector $c_1\mathbf v_1$ on the dominant line, with the $0.4^n$ piece vanishing.
Extra: $|\lambda_1|=1$ means steady size, while $|\lambda_1|>1$ would grow and $|\lambda_1|<1$ would decay.

---

Q: [Ch07 / Matrix Powers] What does a negative dominant eigenvalue do to the long-run behavior?
A: The vector stays on the steady line but flips to the opposite side every step.
Extra: Direction as a line settles, but orientation alternates because $\lambda_1^n$ changes sign.

---

Q: [Ch07 / Orthonormal Bases] Why does $Q^TQ=I$ exactly capture "orthonormal columns"?
A: Entry $(i,j)$ of $Q^TQ$ is $\mathbf u_i\cdot\mathbf u_j$, so unit columns make the diagonal 1 and perpendicular columns make the off-diagonal 0.
Extra: Both conditions are needed, and each fixes one part of the identity matrix.

---

Q: [Ch07 / Orthonormal Bases] Why can you read coordinates in an orthonormal basis as $c_k=\mathbf v\cdot\mathbf u_k$?
A: Dotting $\mathbf v=\sum c_j\mathbf u_j$ with $\mathbf u_k$ kills every term with $j\ne k$ by orthogonality and leaves $c_k$ by unit length.
Extra: Equivalently $\mathbf c=Q^{-1}\mathbf v=Q^T\mathbf v$, and row $k$ of $Q^T$ is $\mathbf u_k$.

---

Q: [Ch07 / Orthonormal Bases] Boundary: if the columns are perpendicular but have lengths $\ell_k\ne1$, how does the coordinate formula change?
A: It becomes $c_k=\dfrac{\mathbf v\cdot\mathbf u_k}{\ell_k^2}$.
Extra: $Q^TQ$ is then diagonal with $\ell_k^2$ on the diagonal, and dividing each column by its length restores the clean formula.

---

Q: [Ch07 / Orthonormal Bases] Why must the rows of an orthogonal matrix also be orthonormal?
A: $Q^TQ=I$ means $Q^T=Q^{-1}$, so $QQ^T=I$ as well, and that product is the row-by-row dot products.
Extra: Orthogonality is a two-sided property of a square matrix.

---

Q: [Ch07 / Orthonormal Bases] Why do orthonormal coordinates preserve length?
A: $\mathbf v\cdot\mathbf v=\sum c_k^2$, because every cross term $c_ic_j(\mathbf u_i\cdot\mathbf u_j)$ vanishes.
Extra: This is why orthogonal changes of basis never distort distances.

---

Q: [Ch07 / Orthonormal Bases] Boundary: orthonormal columns that do not form a full basis (a non-square $Q$) satisfy $Q^TQ=I$. Why is $Q^T$ still not an inverse?
A: Inverses exist only for square matrices, and an incomplete set of columns cannot recover every vector.
Extra: The definition of orthogonal matrix requires a square $Q$.

---

Q: [Ch07 / Symmetric Matrices] How does symmetry force eigenvectors for different eigenvalues to be perpendicular?
A: $A^T=A$ gives $\mathbf v^TA\mathbf w=(A\mathbf v)^T\mathbf w$, so $\mu\,\mathbf v\!\cdot\!\mathbf w=\lambda\,\mathbf v\!\cdot\!\mathbf w$, giving $(\lambda-\mu)(\mathbf v\!\cdot\!\mathbf w)=0$ and hence $\mathbf v\!\cdot\!\mathbf w=0$ when $\lambda\ne\mu$.
Extra: The proof needs $\lambda\neq\mu$, so it says nothing about two eigenvectors sharing one eigenvalue.

---

Q: [Ch07 / Symmetric Matrices] Why are the eigenvalues of a real symmetric $2\times2$ matrix always real?
A: The discriminant is $(a-d)^2+4bc$, and symmetry makes $c=b$, giving $(a-d)^2+4b^2\ge0$.
Extra: A non-symmetric matrix can make $4bc$ negative enough to give complex roots.

---

Q: [Ch07 / Symmetric Matrices] Contrast: what does $C=\begin{pmatrix}1&1\quad 0&2\end{pmatrix}$ show about perpendicular eigenvectors?
A: Its eigenvectors $(1,0)$ and $(1,1)$ are not perpendicular, because the matrix is not symmetric.
Extra: Perpendicular eigenvectors is a consequence of symmetry, not a property of all diagonalizable matrices.

---

Q: [Ch07 / Symmetric Matrices] Why does $A=QDQ^T$ cost less to build than $A=PDP^{-1}$?
A: Perpendicular unit eigenvectors make $Q$ orthogonal, so $Q^{-1}=Q^T$ and the inverse is just a transpose.
Extra: Read right to left, this is coordinates by dot products, then stretch, then rebuild.

---

Q: [Ch07 / Symmetric Matrices] Transfer: what does $A=\begin{pmatrix}2&1\quad 1&2\end{pmatrix}$ do to the unit circle?
A: It maps it to an ellipse with semi-axis 3 along $(1,1)/\sqrt2$ and semi-axis 1 along $(1,-1)/\sqrt2$.
Extra: The area scales by $\det A=3$, the product of the semi-axes.

---

Q: [Ch07 / Symmetric Matrices] Boundary: what does a repeated eigenvalue mean for a symmetric $2\times2$ matrix?
A: The discriminant is zero, which forces $b=0$ and $a=d$, so $A=aI$ and any perpendicular pair of unit vectors works.
Extra: Here the eigenvectors are not forced, so you must choose a perpendicular pair yourself.

---

Q: [Ch07 / Symmetric Matrices] How does a negative eigenvalue change the ellipse picture?
A: The outline is the same as for $|\lambda|$, but orientation flips along that axis, so $\det A<0$.
Extra: Semi-axes use $|\lambda_i|$, and the sign shows up only in orientation and in the sign of the determinant.

---

Q: [Ch07 / Capstone] Given a matrix, when do you use $PDP^{-1}$ and when $QDQ^T$?
A: $PDP^{-1}$ needs $n$ independent eigenvectors, while $QDQ^T$ needs symmetry.
Extra: Symmetry guarantees real eigenvalues and perpendicular eigenvectors, so $Q^T=Q^{-1}$.

---

Q: [Ch07 / Capstone] What is the two-step procedure for finding an eigenpair from a blank page?
A: Solve $\det(A-\lambda I)=0$ for $\lambda$, then take a nonzero vector in the null space of $A-\lambda I$.
Extra: An eigenvector must be nonzero by definition, so the null space of $A-\lambda I$ must be nontrivial.

---

Q: [Ch07 / Capstone] Which two independent checks verify a finished decomposition?
A: Check $AP=PD$ (or an eigenpair test), then a second check such as $\det A=\prod\lambda_i$ or a small power of $A$.
Extra: A single check can pass by coincidence, while two independent ones rarely do.

---

Q: [Ch07 / Capstone] Why is a correct calculation not the finish line of a diagonalization?
A: You should end with a geometric sentence naming the directions, the stretch factors, and the area scale $\det A$.
Extra: That sentence is what shows you understand what the motion does, not just what the numbers are.

---

Q: [Ch07 / Capstone] Boundary: for a repeated eigenvalue, why look at the eigenspace size rather than the root alone?
A: The root only gives multiplicity, but diagonalizability needs that many independent eigenvectors, which only the null space shows.
Extra: One matrix with the same repeated root can pass while another fails, depending on that dimension.

---

Q: [Ch07 / Capstone] Transfer: a matrix is non-symmetric and diagonalizable. Why must you avoid $Q^T$ in place of $P^{-1}$?
A: Its stretch directions need not be perpendicular, so $P$ is not orthogonal and $P^{-1}\ne P^T$.
Extra: Using $Q^T$ would silently give a wrong factorization, which the $AP=PD$ check would catch.
