## Matrix Sums, Multiples, and Identity

### Advance Organizer

**Goal.** By the end you will be able to:

- read the shape of a matrix;
- add matrices and scale them by hand;
- build the identity matrix;
- show that for a square matrix $A$, a number $c$, and a vector $v$,

$$
(A - cI)\,v \;=\; Av - cv.
$$

**What you already have.**

- *Matrix-vector multiplication* (ch03.it02): $Av$ is the combination of $A$'s columns weighted by the components of $v$. Each column is where a basis vector lands.
- *Three dimensions and beyond* (ch02.it04): vectors can have $n$ components, and the add-and-scale rules work the same way in every size.

**When this applies.** Use these operations whenever you combine two motions of space into one matrix, or want a matrix that "does $A$, then pulls back by a multiple of the input." That second use is the key result above, and later units rely on it.

**New ideas (three).**

1. *Shape* $m \times n$.
2. *Entry-wise* addition and scaling.
3. The *identity matrix*.

> [!question] Entry Prediction  
> Let $A=\begin{bmatrix}3&1\quad 2&4\end{bmatrix}$ and $v=\begin{bmatrix}2\quad 1\end{bmatrix}$. A classmate wants to compute "$A-2I$" by **subtracting 2 from every entry** of $A$, giving $N=\begin{bmatrix}1&-1\quad 0&2\end{bmatrix}$.
>
> The goal is for $A-2I$ to act on $v$ exactly like $Av-2v$. Compute $Av-2v$, then compute $Nv$. Do they agree?

> [!check]- Answer & Why  
> $Av=\begin{bmatrix}3\cdot2+1\cdot1\quad 2\cdot2+4\cdot1\end{bmatrix}=\begin{bmatrix}7\quad 8\end{bmatrix}$ and $2v=\begin{bmatrix}4\quad 2\end{bmatrix}$, so $Av-2v=\begin{bmatrix}3\quad 6\end{bmatrix}$.
>
> But $Nv=\begin{bmatrix}1\cdot2+(-1)\cdot1\quad 0\cdot2+2\cdot1\end{bmatrix}=\begin{bmatrix}1\quad 2\end{bmatrix}$. **They disagree.**
>
> So "subtract $c$ from every entry" is not what $A-cI$ means. The rest of this unit shows what it does mean: $c$ comes off only some entries, and you will see why.

---

### Conceptual Why + Worked Example

#### Concrete: a table of numbers

Two stores record sales over three days. Rows are stores and columns are days:

$$
S=\begin{bmatrix}4&2&5\\1&3&2\end{bmatrix}\ \text{(week 1)},\qquad T=\begin{bmatrix}3&0&1\\2&2&2\end{bmatrix}\ \text{(week 2)}.
$$

The table $S$ has **2 rows and 3 columns**, so its **shape** is $2\times3$. The row count always comes first: an $m\times n$ matrix has $m$ rows and $n$ columns. A single entry is $a_{ij}$, the number in row $i$, column $j$ (the double subscript you already know).

- **Total sales over both weeks.** Add the numbers sitting in the *same position*: store 1, day 1 is $4+3=7$, and so on:

  $$
  S+T=\begin{bmatrix}7&2&6\\3&5&4\end{bmatrix}.
  $$
- **Value in pesos at ₱10 per sale.** Multiply *every* entry:

  $$
  10S=\begin{bmatrix}40&20&50\\10&30&20\end{bmatrix}.
  $$

In symbols, **entry-wise** rules mean $(A+B)_{ij}=a_{ij}+b_{ij}$ and $(cA)_{ij}=c\,a_{ij}$. This is exactly how you added and scaled vectors in ch01.it02, with a grid in place of a single column. Subtraction is addition of $(-1)$ times a matrix, so $A-B$ subtracts position by position.

Adding needs the two matrices to have the **same shape**, so that every entry has a partner.

#### Representational: what a sum does to a vector

Think of each matrix as a motion whose columns are where the basis vectors land. If $A$ has columns $\mathbf a_1,\mathbf a_2$ and $B$ has columns $\mathbf b_1,\mathbf b_2$, then $A+B$ has columns $\mathbf a_1+\mathbf b_1$ and $\mathbf a_2+\mathbf b_2$. For $v=(x,y)$, using "product as a combination of columns":

$$
(A+B)v = x(\mathbf a_1+\mathbf b_1)+y(\mathbf a_2+\mathbf b_2) = (x\mathbf a_1+y\mathbf a_2)+(x\mathbf b_1+y\mathbf b_2)=Av+Bv.
$$

In the same way, $(cA)v=c\,(Av)$. So adding matrices adds what they do, and scaling a matrix scales what it does.

#### Abstract: the identity matrix

Some motion should do *nothing*: every vector lands where it started. Its columns must be the standard unit vectors, because each basis vector stays put:

$$
I=\begin{bmatrix}1&0\\0&1\end{bmatrix}\quad(\text{columns } \mathbf e_1,\ \mathbf e_2).
$$

This is the **identity matrix**. Then $Iv=x\mathbf e_1+y\mathbf e_2=v$. It must be **square** ($n\times n$), with 1s exactly where row number equals column number (the *diagonal*) and 0s elsewhere. In 3D it is the $3\times3$ matrix with $\mathbf e_1,\mathbf e_2,\mathbf e_3$ as columns.

Scaling it by $c$ gives

$$
cI=\begin{bmatrix}c&0\\0&c\end{bmatrix},\qquad (cI)v=c\,v,
$$

a motion that stretches everything by $c$. Now **$A-cI$** means $A+(-1)(cI)$. Because $cI$ has zeros off the diagonal, the subtraction changes only the diagonal entries:

$$
A-cI=\begin{bmatrix}a_{11}-c & a_{12}\\ a_{21} & a_{22}-c\end{bmatrix}.
$$

This is exactly why the classmate's version failed: it also changed $a_{12}$ and $a_{21}$.

#### Why the key result holds

Take $A=\begin{bmatrix}a&b\quad d&e\end{bmatrix}$ and $v=\begin{bmatrix}x\quad y\end{bmatrix}$. Then

$$
(A-cI)v=\begin{bmatrix}(a-c)x+by\\ dx+(e-c)y\end{bmatrix}
=\begin{bmatrix}ax+by-cx\\ dx+ey-cy\end{bmatrix}
=Av-cv.
$$

Both routes land in the same place:

```mermaid
flowchart LR
  v["v"] -->|"apply A - cI"| R1["(A - cI)v"]
  v -->|"apply A"| Av["Av"]
  v -->|"scale by c"| cv["cv"]
  Av -->|"subtract"| R2["Av - cv"]
  cv -->|"subtract"| R2
  R1 -. "same vector" .- R2
```

#### Worked example (every step explained)

Let $A=\begin{bmatrix}3&1\quad 2&4\end{bmatrix}$, $c=2$, $v=\begin{bmatrix}2\quad 1\end{bmatrix}$ (the entry-prediction numbers).

1. **Build $2I$.** Scale the identity: $2I=\begin{bmatrix}2&0\quad 0&2\end{bmatrix}$. *Why:* the 1s become 2s and the zeros stay zero.
2. **Subtract entry by entry.** $A-2I=\begin{bmatrix}3-2&1-0\quad 2-0&4-2\end{bmatrix}=\begin{bmatrix}1&1\quad 2&2\end{bmatrix}$. *Why:* only the diagonal meets a nonzero entry of $2I$.
3. **Apply to $v$** (row-dot-column): $(A-2I)v=\begin{bmatrix}1\cdot2+1\cdot1\quad 2\cdot2+2\cdot1\end{bmatrix}=\begin{bmatrix}3\quad 6\end{bmatrix}$.
4. **Cross-check with the other route.** $Av-2v=\begin{bmatrix}7\quad 8\end{bmatrix}-\begin{bmatrix}4\quad 2\end{bmatrix}=\begin{bmatrix}3\quad 6\end{bmatrix}$. ✓ *Why:* this is the check by substitution, and it matches the prediction answer.

A second sum-and-multiple drill: with $B=\begin{bmatrix}1&-2\quad 0&5\end{bmatrix}$,

$$
A+B=\begin{bmatrix}4&-1\\2&9\end{bmatrix},\qquad 2A-B=\begin{bmatrix}6-1&2-(-2)\\4-0&8-5\end{bmatrix}=\begin{bmatrix}5&4\\4&3\end{bmatrix}.
$$

Scale first, then subtract, and watch the signs.

---

### Faded Example

Let $A=\begin{bmatrix}5&2\quad 1&4\end{bmatrix}$, $c=3$, $v=\begin{bmatrix}1\quad 2\end{bmatrix}$. Show that $(A-3I)v=Av-3v$.

> [!question] Fill in the blanks  
> **Step 1 (done).** $3I=\begin{bmatrix}3&0\quad 0&3\end{bmatrix}$.
>
> **Step 2.** $A-3I=\begin{bmatrix}\ ?&\ ?\quad \ ?&\ ?\end{bmatrix}$.
>
> **Step 3.** $(A-3I)v=\ ?$
>
> **Step 4.** $Av=\ ?$, $3v=\ ?$, so $Av-3v=\ ?$
>
> **Step 5.** Do Steps 3 and 4 agree?

> [!check]- Answer & Why  
> **Step 2.** Only the diagonal changes: $A-3I=\begin{bmatrix}2&2\quad 1&1\end{bmatrix}$ (the off-diagonal 2 and 1 stay).
>
> **Step 3.** $(A-3I)v=\begin{bmatrix}2\cdot1+2\cdot2\quad 1\cdot1+1\cdot2\end{bmatrix}=\begin{bmatrix}6\quad 3\end{bmatrix}$.
>
> **Step 4.** $Av=\begin{bmatrix}5+4\quad 1+8\end{bmatrix}=\begin{bmatrix}9\quad 9\end{bmatrix}$ and $3v=\begin{bmatrix}3\quad 6\end{bmatrix}$, so $Av-3v=\begin{bmatrix}6\quad 3\end{bmatrix}$.
>
> **Step 5.** Yes, both give $\begin{bmatrix}6\quad 3\end{bmatrix}$. This is not luck: the general argument above shows it for any $A$, $c$, $v$.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Adding a $2\times2$ to a $2\times3$ | Some entries have no partner, so the sum is **undefined** | Check shapes first; only same-shape matrices add |
| Writing "$A-c$" with $c$ a plain number | A matrix minus a number is not defined | Write $A-cI$; the $I$ turns $c$ into a matrix |
| Treating $I$ as a grid of all 1s | $Iv$ would mix components instead of leaving $v$ alone | 1s on the diagonal **only**, 0s elsewhere |
| $A$ not square (e.g. $2\times3$) | $cI$ is square, so its entries cannot pair up with $A$'s | Use $A-cI$ only when $A$ is $n\times n$ |
| Computing $Av-c$ | Subtracting a number from a vector is undefined | It is $Av-c\,v$: scale the **vector**, then subtract vectors |

[Inference] A common slip is subtracting $c$ from the *whole* matrix because "$I$ is just 1." The test vector from the entry prediction catches this in one line.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $A=\begin{bmatrix}1&-2\quad 3&0\end{bmatrix}$, $B=\begin{bmatrix}-1&4\quad 2&5\end{bmatrix}$, $v=\begin{bmatrix}2\quad -1\end{bmatrix}$.  
> (a) State the shape of $A$ and compute $2A-B$.  
> (b) Compute $A-3I$ and then $(A-3I)v$.  
> (c) Confirm (b) by computing $Av-3v$.

> [!check]- Answer & Why  
> (a) Shape $2\times2$. $2A=\begin{bmatrix}2&-4\quad 6&0\end{bmatrix}$, so $2A-B=\begin{bmatrix}3&-8\quad 4&-5\end{bmatrix}$. (Note $-4-4=-8$ and $0-5=-5$.)
>
> (b) $A-3I=\begin{bmatrix}-2&-2\quad 3&-3\end{bmatrix}$, so $(A-3I)v=\begin{bmatrix}-4+2\quad 6+3\end{bmatrix}=\begin{bmatrix}-2\quad 9\end{bmatrix}$.
>
> (c) $Av=\begin{bmatrix}2+2\quad 6+0\end{bmatrix}=\begin{bmatrix}4\quad 6\end{bmatrix}$, $3v=\begin{bmatrix}6\quad -3\end{bmatrix}$, so $Av-3v=\begin{bmatrix}-2\quad 9\end{bmatrix}$ ✓.
>
> Only the diagonal entries ($1\to-2$ and $0\to-3$) changed in $A$; the off-diagonal $-2$ and $3$ stayed.

> [!question] Transfer: three dimensions  
> Let $A=\begin{bmatrix}2&1&0\quad 0&2&1\quad 1&0&2\end{bmatrix}$, $c=2$, $v=\begin{bmatrix}1\quad 2\quad 3\end{bmatrix}$.  
> Write the $3\times3$ identity, compute $A-2I$, and check that $(A-2I)v=Av-2v$.

> [!check]- Answer & Why  
> $I=\begin{bmatrix}1&0&0\quad 0&1&0\quad 0&0&1\end{bmatrix}$, so $A-2I=\begin{bmatrix}0&1&0\quad 0&0&1\quad 1&0&0\end{bmatrix}$. All three diagonal 2s become 0, and every other entry is untouched.
>
> $(A-2I)v=\begin{bmatrix}2\quad 3\quad 1\end{bmatrix}$. On the other route, $Av=\begin{bmatrix}2+2\quad 4+3\quad 1+6\end{bmatrix}=\begin{bmatrix}4\quad 7\quad 7\end{bmatrix}$ and $2v=\begin{bmatrix}2\quad 4\quad 6\end{bmatrix}$, so $Av-2v=\begin{bmatrix}2\quad 3\quad 1\end{bmatrix}$ ✓.
>
> The argument did not depend on size: one $-c$ lands on each diagonal slot, and the matching component of $cv$ is what it removes.

---

### Retention Anchors

**Decision triggers**

- Two matrices to combine: check that the shapes match, then work position by position.
- "$A-cI$" appears: build $cI$ first (diagonal $c$, zeros elsewhere), then subtract.
- Unsure of a result: test it on one vector and compare with $Av-cv$.

**Invariants**

- An $m\times n$ matrix has $m$ rows and $n$ columns, in that order.
- $Iv=v$ for every $v$. $I$ is square, with 1s on the diagonal only.
- $(A-cI)v=Av-cv$ for every square $A$, number $c$, and vector $v$.

**Error traps**

- ✗ Subtracting $c$ from every entry. Subtract it from the **diagonal** only.
- ✗ Reading $I$ as all 1s.
- ✗ Writing $Av-c$ instead of $Av-cv$.
- ✗ Adding matrices of different shapes.

Next, in ch03.it05, you will practice going unaided between a described motion and its matrix.
