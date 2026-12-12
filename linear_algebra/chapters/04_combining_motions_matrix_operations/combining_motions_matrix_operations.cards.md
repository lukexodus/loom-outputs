---
deck: Learning::linear_algebra
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Multiplication as Composition] Why can one matrix $AB$ replace the pair of machines $B$ then $A$?
A: Both machines fix the origin and keep the grid even, so their composition does too, and any such machine is fully described by one matrix.
Extra: A machine is pinned down by where $\mathbf e_1$ and $\mathbf e_2$ land, so tracking those two arrows builds the single product matrix.

---

Q: [Ch4 / Multiplication as Composition] What are the columns of $AB$ in terms of $A$ and the columns $\mathbf b_1, \mathbf b_2$ of $B$?
A: $A\mathbf b_1$ and $A\mathbf b_2$.
Extra: The columns of $B$ are where $B$ sends $\mathbf e_1$ and $\mathbf e_2$, and $A$ then moves those landing places.

---

Q: [Ch4 / Multiplication as Composition] Why does swapping the order of two motions usually change the result of the product?
A: The first motion's output is the second motion's input, so a different order feeds different inputs into each machine and the landing places differ.
Extra: Socks-then-shoes is not shoes-then-socks. Swap-safe pairs (turn with turn, uniform scaling with anything) exist but are special cases.

---

Q: [Ch4 / Multiplication as Composition] A student reads $AB$ as "do $A$ first, then $B$." What is the quickest way to expose the error?
A: Write $AB\mathbf v = A(B\mathbf v)$ and see that $B\mathbf v$ is computed inside the brackets, so $B$ goes first.
Extra: Reading right to left matches how function composition is written.

---

Q: [Ch4 / Multiplication as Composition] Contrast: a stretch $D$ followed by a turn $R$ versus a turn followed by a stretch. Does $DR = RD$ in general, and what does this show?
A: No, they generally differ, and one counterexample is enough to refute "$AB = BA$ always."
Extra: Stretching then turning treats the grid differently from turning then stretching, because a non-uniform stretch favours particular directions.

---

Q: [Ch4 / Products of Compatible Shapes] You see $AB$ with $A$ being $m\times n$ and $B$ being $n\times p$. What is the shape of $AB$, and what decides whether the product is defined?
A: $AB$ is $m\times p$, and it is defined only if the inner numbers match.
Extra: The outer numbers give the result's shape, and the inner $n$ is consumed by the sum.

---

Q: [Ch4 / Products of Compatible Shapes] Why is each entry of $AB$ a sum of exactly $n$ products when $A$ is $m\times n$?
A: Each entry pairs one row of $A$ (length $n$) with one column of $B$ (length $n$), multiplying along the shared index $k$ and summing over it.
Extra: $(AB)_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj}$, where $k$ is the repeated, moving index.

---

Q: [Ch4 / Products of Compatible Shapes] To compute the single entry $(AB)_{ij}$, which row and which column do you use?
A: Row $i$ of the left matrix $A$ and column $j$ of the right matrix $B$.
Extra: Rows of the left meet columns of the right, so taking the row from $B$ is a common slip.

---

Q: [Ch4 / Products of Compatible Shapes] Contrast: $A$ and $B$ are both $3\times 3$ versus $A$ is $2\times 3$ and $B$ is $2\times 3$. Which product $AB$ is defined, and what does this show about "same shape"?
A: Only the $3\times 3$ pair gives a defined $AB$. Same shape does not make a product defined, because only the inner numbers decide.
Extra: For the $2\times 3$ pair the inner numbers are $3$ and $2$, which mismatch.

---

Q: [Ch4 / Products of Compatible Shapes] Transfer: $A$ is $4\times 2$, $B$ is $2\times 5$. Is $BA$ defined, and what does this say about commutativity?
A: $BA$ is a $(2\times5)(4\times2)$ product, so it is undefined (inner numbers $5$ and $4$). $AB$ exists but $BA$ does not, so the two can't be equal.
Extra: Commutativity can fail before any arithmetic, purely at the level of shapes.

---

Q: [Ch4 / Which Algebra Rules Survive] Why does matrix multiplication satisfy associativity, $(AB)C = A(BC)$?
A: A product is a composition, and three steps in a row form one chain, so brackets only choose how to group the steps, not their order.
Extra: Both sides do $C$ first, then $B$, then $A$.

---

Q: [Ch4 / Which Algebra Rules Survive] Why does multiplication distribute over addition, $A(B+C) = AB + AC$?
A: Matrix addition adds columns, and a matrix respects vector addition, so $A$ applied to a sum of landing places is the sum of $A$ applied to each.
Extra: Left and right distributivity are separate statements, since order must be preserved.

---

Q: [Ch4 / Which Algebra Rules Survive] Why can't you cancel $A$ from $AB = AC$ to conclude $B = C$ when $A\neq 0$?
A: A matrix like $P$ sends different vectors to the same place, so its output cannot reveal which input produced it.
Extra: The example $PB = PC$ with $B\neq C$ refutes cancellation.

---

Q: [Ch4 / Which Algebra Rules Survive] Contrast: for numbers, $ab = 0$ forces $a = 0$ or $b = 0$. What is true for matrices?
A: Only the reverse direction holds: if $A = 0$ or $B = 0$ then $AB = 0$. But $AB = 0$ does not force either to be zero.
Extra: Counterexamples are $PQ = 0$ and $NN = 0$ with nonzero factors.

---

Q: [Ch4 / Which Algebra Rules Survive] How do you decide that two matrices are equal without comparing every entry blindly?
A: Check that they agree on every vector, equivalently on $\mathbf e_1$ and $\mathbf e_2$.
Extra: A machine is determined by where the basis arrows land, so matching columns means matching machines.

---

Q: [Ch4 / Transpose and Symmetry] What does transposing do to the entries of $A$, and what happens to an $m\times n$ shape?
A: $(A^{\mathsf T})_{ij}=A_{ji}$: the matrix is mirrored across its main diagonal, turning $m\times n$ into $n\times m$.
Extra: Numbers are moved, never changed.

---

Q: [Ch4 / Transpose and Symmetry] Why does $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ reverse the order?
A: Whoever supplies the columns in $AB$ (that is, $B$) supplies the rows after flipping, so $B^{\mathsf T}$ must go on the left.
Extra: The only commuting step in the derivation is between numbers, $A_{jk}B_{ki}=B_{ki}A_{jk}$, never between matrices.

---

Q: [Ch4 / Transpose and Symmetry] Contrast: is $A^{\mathsf T}B^{\mathsf T}$ equal to $(AB)^{\mathsf T}$?
A: Generally no. $A^{\mathsf T}B^{\mathsf T}$ may be undefined or have the wrong shape, and even when defined it usually differs.
Extra: The correct form is $B^{\mathsf T}A^{\mathsf T}$, and for three factors $(ABC)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}A^{\mathsf T}$.

---

Q: [Ch4 / Transpose and Symmetry] Why is $M^{\mathsf T}M$ always symmetric?
A: $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}(M^{\mathsf T})^{\mathsf T}=M^{\mathsf T}M$, so it equals its own transpose.
Extra: Its entries are dot products of the columns of $M$, and the dot product of columns $i,j$ equals that of $j,i$.

---

Q: [Ch4 / Transpose and Symmetry] Contrast: for column vectors $u, v$ of length $n$, what are the shapes of $u^{\mathsf T}v$ and $uv^{\mathsf T}$?
A: $u^{\mathsf T}v$ is $1\times 1$ (a single number, the dot product), while $uv^{\mathsf T}$ is an $n\times n$ table.
Extra: Both are valid products, but the inner numbers are $n$ in the first case and $1$ in the second, so they give very different outputs.

---

Q: [Ch4 / Transpose and Symmetry] Why can a non-square matrix never be symmetric?
A: Symmetry requires $A^{\mathsf T}=A$, but transposing an $m\times n$ matrix gives $n\times m$, so the shapes agree only when $m=n$.
Extra: Symmetry means $A_{ij}=A_{ji}$, which also needs those mirrored seats to exist.

---

Q: [Ch4 / Unaided Workshop] You see a matrix expression you must evaluate. What do you do before any arithmetic, and why?
A: Write the shapes under the expression.
Extra: This catches undefined products and tells you the result's shape before you invest effort.

---

Q: [Ch4 / Unaided Workshop] Transfer: you must compute $ABC\mathbf v$ where $A, B, C$ are matrices and $\mathbf v$ is a vector. How can you reduce the work, and why is it legal?
A: Apply the matrices to the vector one at a time: $A(B(C\mathbf v))$, so you only do matrix-vector products.
Extra: Associativity makes regrouping safe, but you must keep the order of factors.

---

Q: [Ch4 / Unaided Workshop] You have computed a final matrix for an expression. How do you check it, and what does a passing test not prove?
A: Send a test vector through the final matrix and, separately, through the original expression, and compare. One passing test is evidence, not proof.
Extra: A proof needs every standard basis vector, and the zero vector is a useless test because every matrix sends it to zero.

---

Q: [Ch4 / Unaided Workshop] Contrast: "the shapes still fit after swapping $A$ and $B$, so $AB=BA$." What is wrong with this reasoning?
A: Defined shapes say the product exists, not that its value is unchanged.
Extra: Swapping factors changes which machine acts first, so the answer generally changes even when both products are defined.
