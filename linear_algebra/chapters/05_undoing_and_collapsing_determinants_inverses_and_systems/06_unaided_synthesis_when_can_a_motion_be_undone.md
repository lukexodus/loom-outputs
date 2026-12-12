## Unaided Synthesis: When Can a Motion Be Undone?

### Advance Organizer

**Where this fits.** This chapter has given you four tools for looking at a square matrix $A$:

- the determinant, which tells you how $A$ scales area or volume,
- the inverse, which undoes $A$,
- the null space, which holds the inputs that $A$ sends to the zero vector, and
- the column space, which holds every output $A$ can produce.

This unit shows that these are four views of one fact about $A$. After it, a single computation (a determinant, or a row reduction) answers many questions at once.

**The problem it solves.** You are given a machine $A$ (a matrix acting on vectors) and a target vector $b$. You want an input $x$ with $Ax = b$. Two questions follow:

1. **Reachability:** is $b$ among the outputs $A$ can produce at all?
2. **Count:** if it is, how many inputs lead there?

**Two words, defined now.**

- A vector $b$ is **reachable** by $A$ if some input $x$ gives $Ax = b$. Reachable vectors are exactly the column space.
- A matrix is **square** if it has as many rows as columns ($n \times n$). Everything here is about square matrices, and the final section shows what breaks otherwise.

---

### Entry Prediction

> [!question] Commit before you read on  
> Let $A = \begin{pmatrix} 1 & 2 \quad  2 & 4 \end{pmatrix}$. Its determinant is $1\cdot 4 - 2\cdot 2 = 0$. Predict how many solutions $Ax = b$ has for each target:  
> (a) $b = (3, 6)$ (b) $b = (3, 5)$  
> Choose from "none", "exactly one", or "infinitely many" for each.

> [!check]- Answer & Why  
> (a) **Infinitely many.** (b) **None.** A zero determinant does not mean "no solution ever". It means $A$ flattens the plane onto a line. Targets on that line are reachable in many ways, and targets off it are not reachable. The next section shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a machine that flattens

Feed $x = (x_1, x_2)$ into the machine $A$ from above. The output is a combination of its columns:

$$
Ax = x_1\begin{pmatrix}1\\2\end{pmatrix} + x_2\begin{pmatrix}2\\4\end{pmatrix} = (x_1 + 2x_2)\begin{pmatrix}1\\2\end{pmatrix}.
$$

Every output is a multiple of $(1,2)$. The machine takes the whole plane and squashes it onto one line. Two things follow:

- Many inputs share an output. Both $(1,1)$ and $(3,0)$ give $(3,6)$.
- Most targets cannot be hit, because anything off the line is out of reach.

#### Representational: table and picture

Compare $A$ with an invertible machine $B = \begin{pmatrix} 2 & 1 \quad  1 & 3 \end{pmatrix}$ (determinant $2\cdot3 - 1\cdot1 = 5$).

| Input $x$ | $Ax$ (flattening) | $Bx$ (invertible) |
| --- | --- | --- |
| $(1,0)$ | $(1,2)$ | $(2,1)$ |
| $(0,1)$ | $(2,4)$ | $(1,3)$ |
| $(1,1)$ | $(3,6)$ | $(3,4)$ |
| $(3,0)$ | $(3,6)$ | $(6,3)$ |
| $(2,-1)$ | $(0,0)$ | $(3,-1)$ |

Reading the table: $A$ sends different inputs, $(1,1)$ and $(3,0)$, to the same output $(3,6)$. It also sends a nonzero input, $(2,-1)$, to the zero vector. $B$ never repeats an output in this table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" role="img" aria-label="Column space of A is the line y equals 2x">  
<title>(svg_diagram) Column space of A is the line y = 2x: b = (3,6) lies on it, b = (3,5) does not</title>  
<line x1="40" y1="250" x2="260" y2="250" stroke="#888" stroke-width="1" />  
<line x1="60" y1="270" x2="60" y2="20" stroke="#888" stroke-width="1" />  
<text x="262" y="254" font-size="12" fill="#888">x₁</text>  
<text x="64" y="20" font-size="12" fill="#888">x₂</text>  
<line x1="60" y1="250" x2="165" y2="40" stroke="`#2563eb`" stroke-width="1" stroke-dasharray="4 3" />  
<text x="168" y="40" font-size="12" fill="`#2563eb`">column space: line y = 2x</text>  
<line x1="60" y1="250" x2="88" y2="194" stroke="`#2563eb`" stroke-width="2" marker-end="url(#ah)" />  
<line x1="60" y1="250" x2="118" y2="134" stroke="`#2563eb`" stroke-width="2" marker-end="url(#ah)" />  
<text x="98" y="200" font-size="12" fill="`#2563eb`">(1,2)</text>  
<text x="128" y="140" font-size="12" fill="`#2563eb`">(2,4)</text>  
<circle cx="150" cy="70" r="4" fill="`#16a34a`" />  
<text x="158" y="74" font-size="12" fill="`#16a34a`">b = (3,6) reachable</text>  
<circle cx="150" cy="100" r="4" fill="`#dc2626`" />  
<text x="158" y="104" font-size="12" fill="`#dc2626`">b = (3,5) not reachable</text>  
</svg>

#### Abstract: the invariant rule

For any matrix $A$ and target $b$:

1. $Ax = b$ is solvable **exactly when $b$ is a combination of the columns of $A$**, because $Ax$ is a combination of the columns with weights $x_1, \dots, x_n$.
2. If it is solvable, the full solution set is **one particular solution plus anything from the null space**.

Fact 2 holds because $A(x_p + n) = Ax_p + An = b + 0 = b$ whenever $An = 0$. So the count of solutions is decided by the null space: a null space of only $\{0\}$ gives one solution, and any nonzero null vector gives infinitely many.

---

#### Worked Example 1 (fully explained): row-reducing the flattening machine

We solve $Ax = b$ for general $b = (b_1, b_2)$ with $A = \begin{pmatrix} 1 & 2 \quad  2 & 4 \end{pmatrix}$. Write the **augmented matrix** (the matrix with $b$ attached as an extra column):

$$
\left(\begin{array}{cc|c} 1 & 2 & b_1 \\ 2 & 4 & b_2 \end{array}\right)
$$

**Step 1.** Replace row 2 by row 2 minus 2 times row 1. *Why:* this row operation keeps the same solutions and clears the entry below the first pivot.

$$
\left(\begin{array}{cc|c} 1 & 2 & b_1 \\ 0 & 0 & b_2 - 2b_1 \end{array}\right)
$$

**Step 2.** Read the bottom row: $0 = b_2 - 2b_1$. *Why:* no choice of $x$ can change $0$, so a solution exists only if $b_2 = 2b_1$. That is exactly "$b$ lies on the line $y = 2x$", the column space.

**Step 3.** Count solutions when $b_2 = 2b_1$. Column 2 has no pivot, so $x_2$ is a free variable, say $x_2 = t$. Then $x_1 = b_1 - 2t$.

**Step 4.** Test with $b = (3,6)$. The condition $6 = 2\cdot 3$ holds, so the solutions are $(3 - 2t, t)$, infinitely many. With $b = (3,5)$, the bottom row says $0 = 5 - 6 = -1$, which is impossible, so there are none. This matches the entry prediction.

#### Worked Example 2 (fully explained): the invertible machine

Solve $Bx = (4,7)$ with $B = \begin{pmatrix} 2 & 1 \quad  1 & 3 \end{pmatrix}$.

**Step 1.** Augment, then replace row 2 by row 2 minus $\tfrac12$ row 1:

$$
\left(\begin{array}{cc|c} 2 & 1 & 4 \\ 1 & 3 & 7 \end{array}\right) \to \left(\begin{array}{cc|c} 2 & 1 & 4 \\ 0 & \tfrac52 & 5 \end{array}\right).
$$

*Why:* now both columns have pivots, so there are no free variables and no condition on $b$.

**Step 2.** Back-substitute: $\tfrac52 x_2 = 5$ gives $x_2 = 2$, and $2x_1 + 2 = 4$ gives $x_1 = 1$.

**Step 3.** Check by substitution: $2(1) + 1(2) = 4$ ✓ and $1(1) + 3(2) = 7$ ✓.

**Step 4.** Cross-check with the inverse formula. $B^{-1} = \tfrac15\begin{pmatrix} 3 & -1 \quad  -1 & 2\end{pmatrix}$, and $B^{-1}(4,7) = \tfrac15(12 - 7,\,-4 + 14) = (1,2)$ ✓. The pivots multiply to $2\cdot\tfrac52 = 5 = \det B$, as the triangular shortcut predicts.

---

#### Faded Example A: you do the last steps

Let $C = \begin{pmatrix} 1 & 2 \quad  3 & 4 \end{pmatrix}$ and $b = (5,6)$.

> [!question] Step 1  
> Compute $\det C$. What does it tell you about the number of solutions of $Cx = b'$ for **any** target $b'$?

> [!check]- Answer & Why  
> $\det C = 1\cdot4 - 2\cdot3 = -2 \ne 0$. A nonzero determinant means the columns are independent, so $C$ does not flatten the plane. Every target is reachable, and each one in exactly one way.

> [!question] Step 2  
> Solve $Cx = (5,6)$ and check your answer.

> [!check]- Answer & Why  
> Using $C^{-1} = \tfrac{1}{-2}\begin{pmatrix} 4 & -2 \quad  -3 & 1\end{pmatrix}$:  
> $x = -\tfrac12(20 - 12,\,-15 + 6) = -\tfrac12(8,-9) = (-4,\ \tfrac92)$.  
> Check: $-4 + 2\cdot\tfrac92 = 5$ ✓ and $3(-4) + 4\cdot\tfrac92 = -12 + 18 = 6$ ✓.

#### Faded Example B: a $3\times3$ machine

Let $M = \begin{pmatrix} 1 & 0 & 1 \quad  0 & 1 & 1 \quad  1 & 1 & 2 \end{pmatrix}$. Its columns are $u = (1,0,1)$, $v = (0,1,1)$, $w = (1,1,2)$.

> [!question] Step 1  
> Spot a relationship among $u, v, w$. Use it to predict $\det M$, and name a nonzero vector in the null space.

> [!check]- Answer & Why  
> $w = u + v$, so $u + v - w = 0$ is a zero-combination with nonzero weights. The columns are dependent, so $\det M = 0$. The weights give a null vector, $(1,1,-1)$. Check: $M(1,1,-1) = (1+0-1,\ 0+1-1,\ 1+1-2) = (0,0,0)$ ✓. Cofactor expansion along row 1 agrees: $1(2-1) - 0 + 1(0-1) = 0$.

> [!question] Step 2  
> Row-reduce the augmented matrix $\left(M \mid b\right)$ and state which $b = (b_1,b_2,b_3)$ are reachable.

> [!check]- Answer & Why  
> Row 3 minus row 1 gives $(0,1,1 \mid b_3 - b_1)$. Subtracting row 2 then gives $(0,0,0 \mid b_3 - b_1 - b_2)$. A solution exists only when $b_3 = b_1 + b_2$. That is the plane spanned by $u$ and $v$, the column space.

> [!question] Step 3  
> How many solutions does $Mx = (2,3,5)$ have? And $Mx = (2,3,6)$?

> [!check]- Answer & Why  
> For $(2,3,5)$: $5 = 2 + 3$, so it is reachable, and $x_3$ is free. The solutions are $(2 - t,\ 3 - t,\ t)$, infinitely many. For $(2,3,6)$: $6 \ne 5$, so the bottom row reads $0 = 1$ and there are no solutions.

---

### First-Principles Mechanism & Misconceptions

#### The chain of links, each justified

For a **square** $n \times n$ matrix $A$, these statements stand or fall together:

| # | Statement |
| --- | --- |
| (a) | $\det A \neq 0$ |
| (b) | the columns are independent |
| (c) | the null space contains only $0$ |
| (d) | there are $n$ pivots (no free variables) |
| (e) | every $b$ is reachable (column space is everything, rank $n$) |
| (f) | each $b$ has at most one solution |
| (g) | $A^{-1}$ exists |

```mermaid
flowchart TD
  a["(a) det A is nonzero: the box of columns has area or volume"] <--> b["(b) columns independent"]
  b <--> c["(c) null space is only the zero vector"]
  c <--> d["(d) n pivots, no free variables"]
  d <--> e["(e) every b reachable"]
  c <--> f["(f) at most one solution per b"]
  e --> g["(g) A inverse exists"]
  f --> g
  g --> e
  g --> f
```

**Why each link holds**

- **(a)⇔(b), via area scaling.** The determinant is the signed area (or volume) of the box that the columns span. Dependent columns lie in a line or plane, so the box is flat and its area is zero. Independent columns give a box with real area.
- **(b)⇔(c), via the definition of $Ax$.** $Ax = x_1\,\text{col}_1 + \dots + x_n\,\text{col}_n$. A null-space vector is a list of weights making that combination zero. The zero-combination test says the columns are independent exactly when the only such weights are all zero.
- **(c)⇔(d), via free variables.** A free variable can be chosen at will, which produces a nonzero null vector. With no free variables, every column holds a pivot.
- **(d)⇔(e), via counting.** A square matrix has $n$ rows. If there are $n$ pivots, every row has one, so echelon form has no all-zero row and no leftover "$0 = \text{something}$" condition on $b$. If a zero row exists, it imposes a condition on $b$ (Example 1), so some $b$ are unreachable.
- **(c)⇔(f), via the difference argument.** If $Ax = b$ and $Ay = b$, then $A(x - y) = 0$, so $x - y$ lies in the null space. With only $0$ there, $x = y$. Conversely, a nonzero null vector $n$ gives infinitely many solutions $x + tn$.
- **(e) and (f) ⇔ (g).** Together they say every $b$ has exactly one $x$, and "give me $b$, return that $x$" is an undo rule. It respects addition and scaling: if $Ax = b$ and $Ay = c$, then $A(x+y) = b + c$, and scaling works the same way. So the undo rule is a linear map, which is a matrix, namely $A^{-1}$. Conversely, if $A^{-1}$ exists, then $x = A^{-1}b$ solves the system and is forced.

**Boundary condition: squareness.** The counting step (d)⇔(e) needs rows $=$ columns. Without it, "every $b$ is reachable" and "at most one solution" can come apart (see the non-example below).

#### Misconception refutation

> [!question] Predict  
> A classmate says: "$\det A = 0$ means the system $Ax = b$ is broken, so it never has a solution." Using $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, find a $b$ that makes the claim false. Then say what a zero determinant really removes.

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** Take $b = (3,6)$, which is $3\times$ column 1. Then $x = (3,0)$ works: $A(3,0) = (3,6)$ ✓. So solutions can exist.  
> **Repair.** A zero determinant takes away two guarantees, not all solutions:
>
> - the guarantee of reachability for every $b$, since the column space shrinks to a line or plane, and
> - the guarantee of uniqueness, since the null space is nonzero.
>
> What survives is a test: $b$ must lie in the column space. If it does, there are infinitely many solutions. If not, there are none. "Never" is never the right word, and "always exactly one" is only right when $\det A \ne 0$.

> [!question] Predict  
> Another student says: "$Ax = 0$ always has the solution $x = 0$, so every matrix has a unique solution to $Ax = 0$." What is wrong?

> [!check]- Answer & Why  
> $x = 0$ is always *a* solution, since $A0 = 0$. The real question is whether it is the *only* one. For the flattening $A$, the vector $(2,-1)$ also gives $A(2,-1) = 0$. "Null space is only $\{0\}$" is a strong condition, and it is equivalent to nonzero $\det A$ for square matrices.

---

### Contrasting Cases

| Case | Matrix and target | $\det$ | Null space | Is $b$ reachable? | Solutions |
| --- | --- | --- | --- | --- | --- |
| 1. Invertible | $B = \begin{pmatrix}2&1\quad 1&3\end{pmatrix}$, $b = (4,7)$ | $5$ | $\{0\}$ | yes, for every $b$ | exactly one: $(1,2)$ |
| 2. Collapse, on target | $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$, $b = (3,6)$ | $0$ | line through $(2,-1)$ | yes (on line $y=2x$) | infinitely many |
| 3. Collapse, off target | same $A$, $b = (3,5)$ | $0$ | line through $(2,-1)$ | no | none |
| 4. 3D collapse | $M$ from Example B, $b = (2,3,5)$ | $0$ | line through $(1,1,-1)$ | yes (plane $b_3 = b_1 + b_2$) | infinitely many |

**What to notice.** Cases 2 and 3 share one matrix and one determinant. They differ only in whether $b$ is on the column space. The determinant alone decides the *guarantees*. The target decides *which* outcome occurs when the guarantees fail.

**Non-example: the equivalence needs a square matrix.** Let $P = \begin{pmatrix}1&0&1\quad 0&1&1\end{pmatrix}$ ($2$ rows, $3$ columns).

- Its first two columns are $(1,0)$ and $(0,1)$, which span the whole plane. So **every** $b$ in 2D is reachable.
- The vector $(1,1,-1)$ gives $P(1,1,-1) = (0,0)$, so the null space is nonzero. Solutions are **never** unique.

Here "every $b$ reachable" is true while "unique solutions" is false. For non-square matrices these separate. Only for square matrices does the count of pivots tie them together. A determinant is not even defined for $P$.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Explain in your own words why a null space of only $\{0\}$ guarantees that $Ax = b$ has *at most one* solution. Then explain why, for a square matrix, it also guarantees that a solution *exists* for every $b$.

> [!check]- Answer & Why  
> **At most one:** if $x$ and $y$ both solve $Ax = b$, then $A(x - y) = b - b = 0$. So $x - y$ is in the null space. If that space is $\{0\}$, then $x = y$.  
> **Existence:** no nonzero null vector means no free variables, so all $n$ columns have pivots. A square matrix has only $n$ rows, so every row has a pivot. No row reduces to $0 = (\text{condition on } b)$, which means no target is blocked.

> [!question] Discrimination  
> For $b = (1,2)$, say how many solutions $Mx = b$ has for each matrix, without solving fully:  
> (i) $M_1 = \begin{pmatrix}3&1\quad 6&2\end{pmatrix}$ (ii) $M_2 = \begin{pmatrix}0&1\quad 1&0\end{pmatrix}$ (iii) $M_3 = \begin{pmatrix}2&0\quad 0&5\end{pmatrix}$  
> Also: how many solutions does $M_1 x = (1,3)$ have?

> [!check]- Answer & Why  
> (i) $\det M_1 = 6 - 6 = 0$. The columns $(3,6)$ and $(1,2)$ both lie on $y = 2x$, and $b = (1,2)$ is on that line, so there are **infinitely many** solutions: $x_2 = 1 - 3x_1$.  
> (ii) $\det M_2 = -1 \ne 0$, so there is **exactly one**: $M_2 x = (x_2, x_1)$, so $x = (2,1)$.  
> (iii) $\det M_3 = 10 \ne 0$, so there is **exactly one**: $x = (\tfrac12, \tfrac25)$.  
> For $M_1$ with $b = (1,3)$: $3 \ne 2\cdot 1$, so $b$ is off the line, and there are **none**.

> [!question] Novel transfer  
> Let $A_k = \begin{pmatrix}1&2\quad 3&k\end{pmatrix}$.  
> (a) For which $k$ is $A_k$ invertible?  
> (b) For the bad value of $k$, which targets $b = (b_1,b_2)$ are reachable, and how many solutions does each have?

> [!check]- Answer & Why  
> (a) $\det A_k = k - 6$, so $A_k$ is invertible exactly when $k \ne 6$.  
> (b) For $k = 6$, row 2 minus $3\times$ row 1 gives $(0,\ 0 \mid b_2 - 3b_1)$. A solution exists only if $b_2 = 3b_1$, which is the line through the column $(1,3)$. On that line there is a free variable, so there are infinitely many solutions. Off it there are none. This is the same structure as Example 1, with a different line.

> [!question] Spiral link  
> The unit square (corners $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$) is sent by $A = \begin{pmatrix}1&2\quad 2&4\end{pmatrix}$ to a shape. What is the shape, what is its area, and how does this single picture connect the zero determinant, the zero-combination test, and the unreachable targets?

> [!check]- Answer & Why  
> The square goes to the parallelogram spanned by the columns $(1,2)$ and $(2,4)$. Since $(2,4) = 2(1,2)$, that parallelogram is a **segment on the line $y = 2x$**, with area $0 = \det A$ (area scaling, ch05.it01).  
> Dependence shows up as a zero-combination: $2\cdot\text{col}_1 - \text{col}_2 = 0$ with nonzero weights, so $(2,-1)$ is in the null space (ch05.it04, ch02.it02).  
> All outputs sit on one line, so any $b$ off that line is unreachable. The three ideas are one fact seen three ways.

---

### Retention Anchors

**Lean primitives**

- $Ax = b$ asks: *is $b$ a combination of the columns of $A$?* (reachability)
- The solutions are one particular solution $+$ the null space.
- For a square matrix, these are equivalent: $\det \ne 0$, independent columns, null space $=\{0\}$, $n$ pivots, every $b$ reachable, unique solutions, and an inverse exists.

**Causal edges**

- Flat box $\Rightarrow$ zero area $\Rightarrow$ $\det = 0$; independent columns $\Rightarrow$ a box with real area.
- A null vector is a zero-combination of the columns, so it exists exactly when the columns are dependent.
- No free variable $\Rightarrow$ $n$ pivots $\Rightarrow$ a pivot in every row (squareness) $\Rightarrow$ no condition on $b$ $\Rightarrow$ every $b$ reachable.
- Two solutions differ by a null vector, so a null space of $\{0\}$ means at most one solution.
- Unique solution plus guaranteed existence $\Rightarrow$ an undo rule, which is the inverse matrix.

**Refuted misconceptions**

- ✗ "$\det A = 0$ means $Ax = b$ never has a solution." ✓ It means no *guarantee*: solutions exist only for $b$ in the column space, and then there are infinitely many.
- ✗ "$Ax = 0$ always has a unique solution because $x = 0$ works." ✓ $x = 0$ always works, but the question is whether it is the only one.
- ✗ "The equivalence list holds for any matrix." ✓ It needs square shape; a $2\times3$ matrix reaches everything yet never gives unique solutions.
