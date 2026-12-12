## Transpose and Symmetry

### Advance Organizer

**Where you are.** Chapter 4 builds the algebra of matrices. You can already add matrices, scale them, and multiply compatible shapes. This unit adds one new operation, flipping a matrix so that its rows become its columns, and then asks how that flip interacts with multiplication.

**Two one-line refreshers.**

- *Products of compatible shapes (ch04.it02):* an $m\times n$ matrix times an $n\times p$ matrix gives an $m\times p$ matrix, and entry $(i,j)$ of $AB$ is row $i$ of $A$ dotted with column $j$ of $B$, so $(AB)_{ij}=\sum_{k} A_{ik}B_{kj}$.
- *Component formula (ch01.it06):* $u\cdot v = u_1v_1+u_2v_2+\dots+u_nv_n$. You multiply matching components and add the results.

**The problems this unit solves.**

1. The dot product combines two vectors and the matrix product combines two matrices. Transpose lets you write the dot product *as* a matrix product, so you work in a single language.
2. Some matrices come out unchanged when you flip them. These **symmetric** matrices show up constantly, for example in distance tables and in products like $A^{\mathsf T}A$.
3. When you flip a *product*, the factors have to come back in some order. The answer is the reverse order, and this unit derives why.

**Convention used here.** Every vector is written as a column, which is an $n\times 1$ matrix. The symbol $A^{\mathsf T}$ is read "$A$ transpose."

> [!question] Entry Prediction  
> $A$ is $2\times 3$ and $B$ is $3\times 4$, so $AB$ is $2\times 4$. Flipping $AB$ (rows ↔ columns) gives a $4\times 2$ matrix. Flipping $A$ gives a $3\times 2$ matrix, and flipping $B$ gives a $4\times 3$ matrix.  
> Which product could possibly equal the flipped $AB$: $A^{\mathsf T}B^{\mathsf T}$ or $B^{\mathsf T}A^{\mathsf T}$? Commit to an answer, and say what it suggests about order.

> [!check]- Answer & Why  
> $A^{\mathsf T}B^{\mathsf T}$ is $(3\times 2)(4\times 3)$. Its inner sizes are $2$ and $4$, which don't match, so the product **isn't even defined**. $B^{\mathsf T}A^{\mathsf T}$ is $(4\times 3)(3\times 2) = 4\times 2$, which is exactly the shape the flipped $AB$ has. Shape bookkeeping alone forces the **reversed** order. The rest of this unit shows that the entries agree as well, not just the shapes.

---

### Concrete-to-Abstract Model

#### Concrete: a gradebook turned sideways

A teacher's gradebook lists students as rows and quizzes as columns:

|  | Quiz 1 | Quiz 2 | Quiz 3 |
| --- | --- | --- | --- |
| Ana | 1 | 2 | 3 |
| Ben | 4 | 5 | 6 |

A colleague wants the same data with quizzes as rows:

|  | Ana | Ben |
| --- | --- | --- |
| Quiz 1 | 1 | 4 |
| Quiz 2 | 2 | 5 |
| Quiz 3 | 3 | 6 |

Nothing was computed and nothing was lost. Ana's *row* became Ana's *column*. Every number kept its meaning ("Ana's Quiz 2 score is 2") and only its address changed.

#### Representational: a mirror across the main diagonal

As matrices:

$$
A=\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix}\qquad A^{\mathsf T}=\begin{bmatrix}1&4\\2&5\\3&6\end{bmatrix}
$$

The **main diagonal** is the set of entries whose row number equals their column number ($A_{11}, A_{22}, \dots$). Transposing reflects every entry across that diagonal like a mirror. The entry in row $i$, column $j$ moves to row $j$, column $i$, and diagonal entries stay where they are. Trace two of them: the $2$ at position $(1,2)$ lands at $(2,1)$, and the $6$ at $(2,3)$ lands at $(3,2)$.

#### Abstract: the definition

$$
\boxed{(A^{\mathsf T})_{ij} = A_{ji}}\qquad\text{an } m\times n \text{ matrix becomes } n\times m.
$$

Three **consequences** follow from applying the definition entry by entry:

- $(A^{\mathsf T})^{\mathsf T}=A$, because flipping twice returns every entry to its original seat.
- $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$.
- $(cA)^{\mathsf T}=cA^{\mathsf T}$.

**Invariant:** transposing never changes a number, only its address. Keep this in mind for the product rule below.

---

#### Symmetric matrices

A matrix is **symmetric** when flipping it changes nothing: $A^{\mathsf T}=A$. Entry by entry, that means $A_{ij}=A_{ji}$ for every $i, j$. A symmetric matrix must be **square**, because an $m\times n$ matrix can only equal its $n\times m$ flip when $m=n$.

*Concrete case:* a road-distance chart between towns P, Q, and R. The distance from P to Q equals the distance from Q to P, so the chart mirrors across its diagonal of zeros:

$$
S=\begin{bmatrix}0&5&8\\5&0&3\\8&3&0\end{bmatrix}
$$

*Non-example:* the shear $\begin{bmatrix}1&2\quad 0&1\end{bmatrix}$ has a $2$ above the diagonal but a $0$ in the mirrored spot below it.

> [!question] Quick Sort  
> Which of these are symmetric?  
> (a) $\begin{bmatrix}2&-4\quad -4&7\end{bmatrix}$ (b) $\begin{bmatrix}1&2&3\quad 2&1&2\end{bmatrix}$ (c) $\begin{bmatrix}0&1\quad -1&0\end{bmatrix}$

> [!check]- Answer & Why  
> **Only (a).** In (a), the $-4$ above the diagonal matches the $-4$ below it.  
> (b) is $2\times 3$, and its transpose is $3\times 2$. Different shapes can never be equal.  
> (c) has $1$ above the diagonal and $-1$ below. The *sizes* match but the *signs* don't, and symmetry needs exact equality.

#### Dot product as a matrix product (spiral to ch01.it06)

Treat a column vector $u$ as an $n\times 1$ matrix. Then $u^{\mathsf T}$ is a $1\times n$ row, and

$$
u^{\mathsf T}v:\ (1\times n)(n\times 1)\ \to\ 1\times 1.
$$

That single entry is the row of $u^{\mathsf T}$ dotted with the column $v$, which is $\sum_k u_kv_k$, exactly the component formula. Agreeing to treat a $1\times 1$ matrix as the number inside it gives:

$$
\boxed{u\cdot v = u^{\mathsf T}v}
$$

*Example:* with $u=\begin{bmatrix}2\quad -1\quad 3\end{bmatrix}$ and $v=\begin{bmatrix}4\quad 0\quad 1\end{bmatrix}$:

$$
u^{\mathsf T}v=\begin{bmatrix}2&-1&3\end{bmatrix}\begin{bmatrix}4\\0\\1\end{bmatrix}=8+0+3=11.
$$

**Boundary:** $uv^{\mathsf T}$ is $(n\times 1)(1\times n)=n\times n$. That is a whole table of products, not a number, so the placement of the $\mathsf T$ matters.

---

#### Structural derivation: $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$

Let $A$ be $m\times n$ and $B$ be $n\times p$. Pick any position $(i,j)$ and compute both sides.

**Left side.**

1. Definition of transpose: $\big((AB)^{\mathsf T}\big)_{ij}=(AB)_{ji}$.
2. Entry formula: $(AB)_{ji}=\sum_{k=1}^{n}A_{jk}B_{ki}$. This is row $j$ of $A$ dotted with column $i$ of $B$.

**Right side.**

3. Entry formula: $(B^{\mathsf T}A^{\mathsf T})_{ij}=\sum_{k}(B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj}$.
4. Definition of transpose, applied twice: $=\sum_k B_{ki}A_{jk}$.

**Close.** Each term $B_{ki}A_{jk}$ equals $A_{jk}B_{ki}$ because *ordinary numbers* commute. The two sums match term for term at every position $(i,j)$, so the matrices are equal.

```mermaid
flowchart LR
  L1["Entry (i,j) of (AB)ᵀ"] -->|"definition of transpose"| L2["Entry (j,i) of AB"]
  L2 -->|"row-by-column rule"| M["Σ_k A_jk · B_ki<br/>row j of A · column i of B"]
  R1["Entry (i,j) of BᵀAᵀ"] -->|"row-by-column rule"| R2["Σ_k (Bᵀ)_ik · (Aᵀ)_kj"]
  R2 -->|"definition of transpose, twice"| R3["Σ_k B_ki · A_jk"]
  R3 -->|"numbers commute"| M
```

**Causal picture.** In $AB$, $A$ supplies the *rows* and $B$ supplies the *columns*. Transposing turns columns into rows, so the material that used to supply columns (from $B$) must now supply rows. That means $B^{\mathsf T}$ has to stand on the **left**.

Notice where commutativity entered: only between the *numbers* $A_{jk}$ and $B_{ki}$, never between the matrices themselves.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: verify $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ by hand

$$
A=\begin{bmatrix}1&0&2\\-1&3&1\end{bmatrix}\ (2\times 3),\qquad B=\begin{bmatrix}2&1\\0&-1\\1&4\end{bmatrix}\ (3\times 2)
$$

| Step | Computation | Why |
| --- | --- | --- |
| 1. Shapes | $AB$: $(2\times3)(3\times2)=2\times2$ | Inner sizes match, so the product exists. |
| 2. $AB$ | $(1,0,2)\cdot(2,0,1)=4$; $(1,0,2)\cdot(1,-1,4)=9$; $(-1,3,1)\cdot(2,0,1)=-1$; $(-1,3,1)\cdot(1,-1,4)=0$ | Row-by-column rule. |
| 3. Result | $AB=\begin{bmatrix}4&9\quad -1&0\end{bmatrix}$, so $(AB)^{\mathsf T}=\begin{bmatrix}4&-1\quad 9&0\end{bmatrix}$ | Mirror across the diagonal: the $9$ and the $-1$ swap. |
| 4. Flip factors | $B^{\mathsf T}=\begin{bmatrix}2&0&1\quad 1&-1&4\end{bmatrix}$, $A^{\mathsf T}=\begin{bmatrix}1&-1\quad 0&3\quad 2&1\end{bmatrix}$ | Each row of the original becomes a column. |
| 5. $B^{\mathsf T}A^{\mathsf T}$ | $(2,0,1)\cdot(1,0,2)=4$; $(2,0,1)\cdot(-1,3,1)=-1$; $(1,-1,4)\cdot(1,0,2)=9$; $(1,-1,4)\cdot(-1,3,1)=0$ | $(2\times3)(3\times2)=2\times2$. |
| 6. Compare | $B^{\mathsf T}A^{\mathsf T}=\begin{bmatrix}4&-1\quad 9&0\end{bmatrix}=(AB)^{\mathsf T}$ ✓ | Every entry matches, as the derivation predicted. |

Look at step 5: the dot products are **the same pairs of lists** as in step 2, just landing in mirrored positions. That is the invariant at work, since transposing moves numbers without changing them.

#### Faded Example

$$
A=\begin{bmatrix}1&2\\3&0\end{bmatrix},\qquad B=\begin{bmatrix}0&1\\-1&4\end{bmatrix}
$$

The following steps are already done:

- $AB=\begin{bmatrix}-2&9\quad 0&3\end{bmatrix}$, so $(AB)^{\mathsf T}=\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$.
- $B^{\mathsf T}=\begin{bmatrix}0&-1\quad 1&4\end{bmatrix}$ and $A^{\mathsf T}=\begin{bmatrix}1&3\quad 2&0\end{bmatrix}$.
- The top row of $B^{\mathsf T}A^{\mathsf T}$ is $(0,-1)\cdot(1,2)=-2$ and $(0,-1)\cdot(3,0)=0$.

> [!question] Your Step  
> Compute the **bottom row** of $B^{\mathsf T}A^{\mathsf T}$ and decide whether it matches $(AB)^{\mathsf T}$.

> [!check]- Answer & Why  
> The bottom row of $B^{\mathsf T}$ is $(1,4)$.
>
> - Against column 1 of $A^{\mathsf T}$: $(1,4)\cdot(1,2)=1+8=9$.
> - Against column 2 of $A^{\mathsf T}$: $(1,4)\cdot(3,0)=3+0=3$.
>
> So $B^{\mathsf T}A^{\mathsf T}=\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$, which matches $(AB)^{\mathsf T}$. The $9$ came from the same pairing ($(1,2)$ with $(1,4)$) that produced the $9$ in $AB$, only moved to the mirrored seat.

> [!question] Your Step (tempting shortcut)  
> Using the same $A$ and $B$, compute $A^{\mathsf T}B^{\mathsf T}$. Does it equal $(AB)^{\mathsf T}$?

> [!check]- Answer & Why  
> Rows of $A^{\mathsf T}$: $(1,3)$ and $(2,0)$. Columns of $B^{\mathsf T}$: $(0,1)$ and $(-1,4)$.
>
> - $(1,3)\cdot(0,1)=3$
> - $(1,3)\cdot(-1,4)=11$
> - $(2,0)\cdot(0,1)=0$
> - $(2,0)\cdot(-1,4)=-2$
>
> So $A^{\mathsf T}B^{\mathsf T}=\begin{bmatrix}3&11\quad 0&-2\end{bmatrix}\neq\begin{bmatrix}-2&0\quad 9&3\end{bmatrix}$. Keeping the original order pairs the wrong rows with the wrong columns, so even the individual dot products come out different.

---

#### Misconception Repair: "$(AB)^{\mathsf T}=A^{\mathsf T}B^{\mathsf T}$"

**Why it's tempting.** Transpose passes straight through sums, $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$, and through scaling. It feels natural to extend that pattern to products and keep the order.

**Refutation 1: shape.** In the worked example, $A^{\mathsf T}B^{\mathsf T}$ is $(3\times2)(2\times3)=3\times 3$, while $(AB)^{\mathsf T}$ is $2\times 2$. Matrices of different shapes cannot be equal.

**Refutation 2: a square counterexample**, where both products exist. Take $A=\begin{bmatrix}1&1\quad 0&1\end{bmatrix}$ and $B=\begin{bmatrix}1&0\quad 1&1\end{bmatrix}$. Then

$$
AB=\begin{bmatrix}2&1\\1&1\end{bmatrix}\ \Rightarrow\ (AB)^{\mathsf T}=\begin{bmatrix}2&1\\1&1\end{bmatrix},\qquad A^{\mathsf T}B^{\mathsf T}=\begin{bmatrix}1&0\\1&1\end{bmatrix}\begin{bmatrix}1&1\\0&1\end{bmatrix}=\begin{bmatrix}1&1\\1&2\end{bmatrix}.
$$

These differ at position $(1,1)$, where one has $2$ and the other has $1$. A single counterexample is enough to kill a general claim.

**Refutation 3: the entry formula.** Compare the two at position $(i,j)$:

- $(A^{\mathsf T}B^{\mathsf T})_{ij}=\sum_k A_{ki}B_{jk}$ pairs *column* $i$ of $A$ with *row* $j$ of $B$. Those are the wrong pieces.
- $\big((AB)^{\mathsf T}\big)_{ij}=\sum_k A_{jk}B_{ki}$ pairs row $j$ of $A$ with column $i$ of $B$. Those are the pieces a product actually uses.

**Repair rule:** transposing a product **reverses the order**, just as the shapes in the Entry Prediction demanded.

---

### Exit Check (Production & Transfer)

> [!question] 1 · Causal Explanation  
> In your own words, explain *why* the order must reverse in $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, using the idea of which factor supplies rows and which supplies columns. Then predict $(ABC)^{\mathsf T}$.

> [!check]- Answer & Why  
> In $AB$, every entry is a row of $A$ dotted with a column of $B$. Transposing turns the result's columns into rows. The columns of $AB$ were built from $B$'s columns, so after flipping, $B$'s material supplies the rows. A row-supplier must sit on the left of a product, so $B^{\mathsf T}$ goes first.
>
> For three factors, group them as $(AB)C$ using associativity. Then
>
> $$
> \big((AB)C\big)^{\mathsf T}=C^{\mathsf T}(AB)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}A^{\mathsf T}.
> $$
>
> The full list reverses.

> [!question] 2 · Novel Application: $M^{\mathsf T}M$  
> (a) Use the product rule to show that $M^{\mathsf T}M$ is symmetric for **any** matrix $M$.  
> (b) Check this by computing $M^{\mathsf T}M$ for $M=\begin{bmatrix}1&2\quad 0&1\quad 3&-1\end{bmatrix}$.

> [!check]- Answer & Why  
> **(a)** $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}(M^{\mathsf T})^{\mathsf T}=M^{\mathsf T}M$. The product rule reverses the factors, and flipping twice gives back $M$. A matrix equal to its own transpose is symmetric by definition.
>
> **(b)** $M^{\mathsf T}=\begin{bmatrix}1&0&3\quad 2&1&-1\end{bmatrix}$, and $M^{\mathsf T}M$ is $(2\times3)(3\times2)=2\times2$:
>
> - Position $(1,1)$: $1+0+9=10$.
> - Position $(1,2)$: $(1,0,3)\cdot(2,1,-1)=2+0-3=-1$.
> - Position $(2,1)$: also $-1$, from the same two lists in the other order.
> - Position $(2,2)$: $4+1+1=6$.
>
> So $M^{\mathsf T}M=\begin{bmatrix}10&-1\quad -1&6\end{bmatrix}$, which is symmetric.
>
> **Deeper why:** entry $(i,j)$ of $M^{\mathsf T}M$ is column $i$ of $M$ dotted with column $j$ of $M$. Since the dot product is symmetric, $u\cdot v = v\cdot u$, the table mirrors across its diagonal.

> [!question] 3 · Transfer: Moving a Matrix Across a Dot Product  
> Rewrite $(Au)\cdot v$ using $u^{\mathsf T}v$ notation, and show that it equals $u\cdot(A^{\mathsf T}v)$.  
> Then check it with $A=\begin{bmatrix}1&2\quad 0&3\end{bmatrix}$, $u=\begin{bmatrix}1\quad 1\end{bmatrix}$, $v=\begin{bmatrix}2\quad -1\end{bmatrix}$.

> [!check]- Answer & Why  
> **General argument:**
>
> $$
> (Au)\cdot v=(Au)^{\mathsf T}v=(u^{\mathsf T}A^{\mathsf T})v=u^{\mathsf T}(A^{\mathsf T}v)=u\cdot(A^{\mathsf T}v).
> $$
>
> The steps are, in order: the dot product as $u^{\mathsf T}v$, the product rule (a vector is an $n\times1$ matrix, so the rule applies to it), associativity, and the dot product as $u^{\mathsf T}v$ again.
>
> **Numeric check:**
>
> - Left side: $Au=\begin{bmatrix}3\quad 3\end{bmatrix}$, so $(Au)\cdot v=6-3=3$.
> - Right side: $A^{\mathsf T}=\begin{bmatrix}1&0\quad 2&3\end{bmatrix}$, so $A^{\mathsf T}v=\begin{bmatrix}2\quad 1\end{bmatrix}$ and $u\cdot(A^{\mathsf T}v)=2+1=3$. ✓
>
> A matrix can "hop" to the other side of a dot product, but it arrives transposed.

---

### Retention Anchors

| Type | Anchor |
| --- | --- |
| **Core primitive** | $(A^{\mathsf T})_{ij}=A_{ji}$. The matrix is mirrored across its main diagonal, so $m\times n$ becomes $n\times m$. |
| **Core primitive** | A matrix is symmetric when $A^{\mathsf T}=A$, which means $A_{ij}=A_{ji}$ and the matrix is square. |
| **Core primitive** | $u\cdot v=u^{\mathsf T}v$, a $(1\times n)(n\times 1)$ product that gives a single number. |
| **Core primitive** | $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, and more generally $(ABC)^{\mathsf T}=C^{\mathsf T}B^{\mathsf T}A^{\mathsf T}$. |
| **Causal edge** | Transposing moves numbers without changing them, so the same dot products reappear in mirrored seats. |
| **Causal edge** | Whoever supplies columns in $AB$ (that is, $B$) supplies rows after flipping, so $B^{\mathsf T}$ goes on the left. |
| **Causal edge** | The only commuting step in the derivation is between *numbers* ($A_{jk}B_{ki}=B_{ki}A_{jk}$), never between matrices. |
| **Causal edge** | Because $(M^{\mathsf T}M)^{\mathsf T}=M^{\mathsf T}M$, the matrix $M^{\mathsf T}M$ is always symmetric, and its entries are dot products of the columns of $M$. |
| **Boundary** | $A^{\mathsf T}B^{\mathsf T}$ may be undefined or have the wrong shape, and even when it is defined it generally differs from $(AB)^{\mathsf T}$. |
| **Boundary** | $u^{\mathsf T}v$ is a number, but $uv^{\mathsf T}$ is an $n\times n$ table. |
| **Boundary** | A non-square matrix can never be symmetric. |

**Next:** ch04.it05, the *Unaided Matrix Operations Workshop*, where you'll combine sums, products, and transposes on your own without worked scaffolds.
