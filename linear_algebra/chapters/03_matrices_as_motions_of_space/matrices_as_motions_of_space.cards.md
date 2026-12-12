---
deck: Learning::linear_algebra
tags: [weave, ch03]
status: draft
---

[Ch3 / Linear Transformations]  
Q: Why must every linear transformation satisfy $T(\vec 0)=\vec 0$?
A: Take the scalar rule with $c=0$: $T(0\cdot\vec u)=0\cdot T(\vec u)=\vec 0$.
Extra: The pinned origin is a consequence of the scalar rule, not a separate assumption.

---

[Ch3 / Linear Transformations]  
Q: Why do the two landing spots $T(\vec e_1)$ and $T(\vec e_2)$ determine $T$ on the entire plane?
A: Every vector is $a\vec e_1+b\vec e_2$, and the sum and scalar rules give $T(a\vec e_1+b\vec e_2)=a\,T(\vec e_1)+b\,T(\vec e_2)$.
Extra: Once the two landing spots are known, every other output is a weighted combination of them.

---

[Ch3 / Linear Transformations]  
Q: Why does a linear map send a straight grid line to a straight line, and keep parallel lines evenly spaced?
A: A grid line is "start + multiples of one direction", so its image is "image of start + multiples of one image direction".
Extra: Parallel lines share a direction, so their images share an image direction, and equal steps stay equal.

---

[Ch3 / Linear Transformations]  
Q: Why is the slide $T(\vec v)=\vec v+\vec s$ (with $\vec s\neq\vec 0$) not linear?
A: The sum rule fails: $T(\vec u+\vec v)=\vec u+\vec v+\vec s$, but $T(\vec u)+T(\vec v)=\vec u+\vec v+2\vec s$.
Extra: The constant $\vec s$ is counted twice on the right. It also moves the origin.

---

[Ch3 / Linear Transformations]  
Q: The map $T(x,y)=(x^2,y)$ fixes the origin. Why is it still not linear?
A: It breaks the scalar rule: $T(2,0)=(4,0)$, but $2\,T(1,0)=(2,0)$.
Extra: A fixed origin is necessary but not sufficient, because this map warps the grid spacing.

---

[Ch3 / Linear Transformations]  
Q: Contrast: which is the definition of linearity and which is a consequence, "respects addition and scaling" or "straight lines stay straight"?
A: Respecting addition and scaling is the definition. Straight lines staying straight is one consequence.
Extra: The converse fails, since a map can keep lines straight and still break the sum or scalar rule (a slide does).

---

[Ch3 / Linear Transformations]  
Q: Why does the image of the plane collapse to a line or a point when $T(\vec e_1)$ and $T(\vec e_2)$ are dependent?
A: Every output is $a\,T(\vec e_1)+b\,T(\vec e_2)$, which lies in the span of two dependent vectors, and that span is a line or a point.
Extra: This uses span from Chapter 2.

---

[Ch3 / Matrix-Vector Multiplication]  
Q: Why are two columns enough to define a 2×2 matrix's action on every vector?
A: Linearity means the landing places of $\vec e_1$ and $\vec e_2$ determine every output, and the columns are exactly those landing places.
Extra: $A\vec v = x\,(\text{col }1)+y\,(\text{col }2)$ is the prediction formula from linearity written in matrix form.

---

[Ch3 / Matrix-Vector Multiplication]  
Q: Compute $A\vec v$ for $A$ with columns $(2,1)$ and $(-1,3)$ and $\vec v=(3,2)$ using the column method.
A: $3(2,1)+2(-1,3)=(6-2,\;3+6)=(4,9)$.
Extra: The row-dot-column check gives the same result: $(2,-1)\cdot(3,2)=4$ and $(1,3)\cdot(3,2)=9$.

---

[Ch3 / Matrix-Vector Multiplication]  
Q: Why must the column method and the row-dot-column method always agree?
A: Both sum the same four products, grouped differently.
Extra: If they disagree, look for an arithmetic slip, not a conceptual difference.

---

[Ch3 / Matrix-Vector Multiplication]  
Q: Contrast: what do the columns of $A$ represent, and what do its rows produce?
A: Columns are landing arrows for $\vec e_1$ and $\vec e_2$. Rows produce the output components of $A\vec v$, via dot products.
Extra: Dotting a row with $\vec e_1$ returns that row's first entry, and these first entries make up column 1.

---

[Ch3 / Matrix-Vector Multiplication]  
Q: For $A=\begin{bmatrix}1&2\quad 2&4\end{bmatrix}$, where do all outputs $A\vec v$ land, and why?
A: On the line through the origin along $(1,2)$, since the second column is twice the first.
Extra: Outputs always lie in the span of the columns, and dependent columns make that span a line.

---

[Ch3 / Gallery of Motions]  
Q: Why does the unit square's image become the parallelogram on the matrix's columns, with $(1,1)$ landing at their sum?
A: The square's edges are $\vec e_1$ and $\vec e_2$, which land on the columns, and $(1,1)=\vec e_1+\vec e_2$ lands at $T(\vec e_1)+T(\vec e_2)$ by linearity.
Extra: Two columns determine the whole motion, so the unit square is a complete probe.

---

[Ch3 / Gallery of Motions]  
Q: Why is the second column of $R_\theta$ equal to $(-\sin\theta,\cos\theta)$?
A: $\vec e_2$ sits a quarter turn counterclockwise from $\vec e_1$, so its image sits a quarter turn from $(\cos\theta,\sin\theta)$. The quarter-turn rule $(p,q)\mapsto(-q,p)$ gives $(-\sin\theta,\cos\theta)$.
Extra: This assumes counterclockwise angles measured from the positive $x$-axis and column vectors.

---

[Ch3 / Gallery of Motions]  
Q: Apply the 90° counterclockwise rotation matrix to $(3,1)$.
A: $R_{90^\circ}$ has columns $(0,1)$ and $(-1,0)$, so $3(0,1)+1(-1,0)=(-1,3)$.
Extra: The quarter-turn rule $(p,q)\mapsto(-q,p)$ gives the same result.

---

[Ch3 / Gallery of Motions]  
Q: Why do unit-length, perpendicular columns preserve all lengths and angles?
A: The unit square lands on a unit square, so the grid keeps its spacing and right angles.
Extra: Rotations and reflections both have such columns.

---

[Ch3 / Gallery of Motions]  
Q: Contrast: does rotation imply length-preserving, and does length-preserving imply rotation?
A: Rotation implies length-preserving, but not the reverse, because reflections preserve lengths too.
Extra: Length-preserving is a broader class that contains both rotations and reflections.

---

[Ch3 / Gallery of Motions]  
Q: Is preserving lengths and angles a property of all linear transformations? Give a counterexample.
A: No. Scaling by $s\neq 1$ stretches lengths, a shear tilts the right angle of the unit square, and a projection flattens the plane.
Extra: Linearity only guarantees an evenly spaced grid and a fixed origin.

---

[Ch3 / Gallery of Motions]  
Q: What does the shear $\begin{bmatrix}1&k\quad 0&1\end{bmatrix}$ do to the unit square?
A: It fixes $\vec e_1$ and sends $\vec e_2$ to $(k,1)$, tilting the square into a parallelogram whose horizontal shift grows with height.
Extra: The base keeps its length, but the right angle does not survive.

---

[Ch3 / Gallery of Motions]  
Q: Why does a projection matrix such as $\begin{bmatrix}1&0\quad 0&0\end{bmatrix}$ flatten the plane?
A: Its columns $(1,0)$ and $(0,0)$ are dependent, so every output lies on the $x$-axis.
Extra: This is the dependent-landing-spots case, so the map cannot be undone.

---

[Ch3 / Matrix Sums, Multiples, Identity]  
Q: Why does $A-cI$ subtract $c$ only from the diagonal entries?
A: $cI$ has $c$ on the diagonal and zeros elsewhere, because $(cI)\vec v=c\vec v$, which scales each component by itself.
Extra: Subtracting $c$ from every entry would build the wrong matrix, since it would not equal $c\vec v$.

---

[Ch3 / Matrix Sums, Multiples, Identity]  
Q: Contrast: $I$ versus the all-ones matrix $J$. What does each do to $\vec v=(x,y)$?
A: $I\vec v=(x,y)$, but $J\vec v=(x+y,\,x+y)$.
Extra: $I$ has 1s on the diagonal only. The all-ones matrix is not the identity and flattens the plane.

---

[Ch3 / Matrix Sums, Multiples, Identity]  
Q: For $A=\begin{bmatrix}3&1\quad 0&2\end{bmatrix}$, $c=2$, $\vec v=(1,1)$: check $(A-cI)\vec v=A\vec v-c\vec v$.
A: $A-2I=\begin{bmatrix}1&1\quad 0&0\end{bmatrix}$ gives $(2,0)$. And $A\vec v-2\vec v=(4,2)-(2,2)=(2,0)$.
Extra: Testing one vector this way is a quick check of any matrix-combination result.

---

[Ch3 / Matrix Sums, Multiples, Identity]  
Q: Why is adding a 2×2 matrix to a 2×3 matrix undefined?
A: Sums work position by position, and the extra column has no partner entry.
Extra: An $m\times n$ matrix has $m$ rows and $n$ columns, so shapes must match before adding.

---

[Ch3 / Unaided: Motion to Matrix and Back]  
Q: Why is no 2×2 matrix able to represent a motion that moves the origin?
A: Any matrix sends $\vec 0$ to $\vec 0$, since $A\vec 0=\vec 0$.
Extra: The same holds for any motion that bends or unevenly spaces the grid, because it is not linear.

---

[Ch3 / Unaided: Motion to Matrix and Back]  
Q: A linear map sends $(1,1)\mapsto(3,1)$ and $(1,-1)\mapsto(1,3)$. Find its matrix.
A: $T(\vec e_1)=\tfrac12[(3,1)+(1,3)]=(2,2)$ and $T(\vec e_2)=\tfrac12[(3,1)-(1,3)]=(1,-1)$, so $A=\begin{bmatrix}2&1\quad 2&-1\end{bmatrix}$.
Extra: Any two independent inputs fix the matrix. $\vec e_1$ and $\vec e_2$ are just the most convenient, since their outputs are the columns.

---

[Ch3 / Unaided: Motion to Matrix and Back]  
Q: Contrast: why does knowing $T$ on two independent inputs fix the matrix, while knowing $T$ on one input, or on two inputs along the same line through the origin, does not?
A: Independent inputs span the plane, so every vector's image follows by linearity. A single input, or two on one line, span only a line, so part of the matrix stays undetermined.
Extra: On a shared line, the second input is redundant: $T(2\vec u)=2T(\vec u)$ adds no new information.

---

[Ch3 / Unaided: Motion to Matrix and Back]  
Q: Why should you predict a test vector's landing place from the verbal description before using the matrix?
A: It gives an independent check that catches swapped columns, sign errors, and a wrong angle convention.
Extra: If the prediction and $A\vec v$ disagree, recheck the columns first.
