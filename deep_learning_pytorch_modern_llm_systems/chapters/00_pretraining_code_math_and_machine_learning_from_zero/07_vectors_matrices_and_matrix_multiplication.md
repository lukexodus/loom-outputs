## Vectors, Matrices, and Matrix Multiplication

### Advance Organizer

**Goal.** By the end, you can multiply a $2 \times 3$ grid of numbers by a $3 \times 2$ grid by hand and with Python loops. You can also predict the size of the result, or that it will fail, before running anything.

**Refresher (ch00.it05).** $\sum_{k=1}^{3} x_k$ means $x_1 + x_2 + x_3$, where the index $k$ says which item you are on.

**When this procedure applies.** Use it when each answer is built by pairing two lists item by item, multiplying each pair, and adding the results, and you need many such answers at once. Neural networks, which you will meet later, do this constantly.

**Scope.** This unit uses plain Python lists and no extra libraries.

> [!question] Entry Prediction  
> Ana orders 2 breads, 1 egg and 3 milks. Ben orders 1 bread, 4 eggs and 0 milks.
>
| Item | Cost (coins) | Protein (grams) |
| --- | --- | --- |
| bread | 5 | 4 |
| egg | 2 | 6 |
| milk | 3 | 8 |
>
> You want each person's total cost and total protein.
>
> 1. How many answer numbers will there be?
> 2. Can you get them by writing the orders as one grid and the item facts as another, then multiplying the numbers that sit in the same position?

> [!check]- Answer & Why
>
> 1. **Four:** 2 people × 2 totals.
> 2. **No.** The orders grid has 2 rows and 3 columns. The facts grid has 3 rows and 2 columns, so their positions do not even line up. Ana's cost needs **all three** of her order counts paired with **all three** item costs: $2\cdot5 + 1\cdot2 + 3\cdot3 = 21$.
>
> The pairing follows the **items**, not the positions on the page.

### Conceptual Why + Worked Example

#### Step 1: A vector, and the dot product

A **vector** is an ordered list of numbers. Each number is an **entry**, and the order carries meaning.

- Ana's order, in the order (bread, egg, milk): $u = (2, 1, 3)$
- Item costs, in the same order: $v = (5, 2, 3)$

The **dot product** pairs entries at the same index, multiplies each pair, and adds everything into **one number**.

| Index $k$ | Item | $u_k$ | $v_k$ | $u_k v_k$ | Running total |
| --- | --- | --- | --- | --- | --- |
| 1 | bread | 2 | 5 | 10 | 10 |
| 2 | egg | 1 | 2 | 2 | 12 |
| 3 | milk | 3 | 3 | 9 | **21** |

**Why multiply, then add?** "Count × cost per item" gives the money spent on one item. Adding across items gives the whole bill.

In general, for two vectors with $n$ entries each:

$$
u \cdot v = \sum_{k=1}^{n} u_k v_k
$$

The two vectors **must have the same number of entries**. Otherwise some entry has no partner.

**Link to means.** The mean of $(3, 6, 9)$ is the dot product of $(3, 6, 9)$ with $(\tfrac13, \tfrac13, \tfrac13)$, which is $1 + 2 + 3 = 6$.

#### Step 2: A matrix and its shape

A **matrix** is a rectangular grid of numbers. Its **shape** is written **rows × columns**, always rows first.

$$
A = \begin{bmatrix} 2 & 1 & 3 \\ 1 & 4 & 0 \end{bmatrix} \qquad B = \begin{bmatrix} 5 & 4 \\ 2 & 6 \\ 3 & 8 \end{bmatrix}
$$

An **axis** is one direction of the grid, rows or columns, together with what it counts.

| Matrix | Shape | Rows count | Columns count |
| --- | --- | --- | --- |
| $A$ (orders) | $2 \times 3$ | people: Ana, Ben | items: bread, egg, milk |
| $B$ (item facts) | $3 \times 2$ | items: bread, egg, milk | facts: cost, protein |

$A_{ik}$ means the entry of $A$ in row $i$, column $k$. For example, $A_{22} = 4$ is Ben's egg count.

A vector can also be written as a matrix with one row ($1 \times n$) or one column ($n \times 1$).

#### Step 3: The matrix product is a grid of dot products

The **matrix product** $C = AB$ is built one entry at a time:

> Entry $C_{ij}$ = (row $i$ of $A$) · (column $j$ of $B$)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 235" width="440" role="img" aria-label="Row 1 of A combines with column 1 of B to give the top-left entry of C (svg_diagram)">  
<rect x="0" y="0" width="440" height="235" fill="`#ffffff`" />  
<text x="220" y="24" text-anchor="middle" font-size="14" fill="`#111111`">One row meets one column (svg_diagram)</text>  
<rect x="20" y="70" width="108" height="32" fill="`#ffd54f`" />  
<rect x="170" y="54" width="36" height="96" fill="`#81d4fa`" />  
<rect x="320" y="70" width="42" height="32" fill="`#a5d6a7`" />  
<g fill="none" stroke="`#555555`">  
<path d="M20 70H128M20 102H128M20 134H128M20 70V134M56 70V134M92 70V134M128 70V134" />  
<path d="M170 54H242M170 86H242M170 118H242M170 150H242M170 54V150M206 54V150M242 54V150" />  
<path d="M320 70H404M320 102H404M320 134H404M320 70V134M362 70V134M404 70V134" />  
</g>  
<g font-size="15" text-anchor="middle" fill="`#111111`">  
<text x="38" y="91">2</text><text x="74" y="91">1</text><text x="110" y="91">3</text>  
<text x="38" y="123">1</text><text x="74" y="123">4</text><text x="110" y="123">0</text>  
<text x="188" y="75">5</text><text x="224" y="75">4</text>  
<text x="188" y="107">2</text><text x="224" y="107">6</text>  
<text x="188" y="139">3</text><text x="224" y="139">8</text>  
<text x="341" y="91">21</text><text x="383" y="91">38</text>  
<text x="341" y="123">13</text><text x="383" y="123">28</text>  
<text x="149" y="107">×</text><text x="281" y="107">=</text>  
</g>  
<g font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="74" y="172">A: 2 × 3</text><text x="74" y="188">people × items</text>  
<text x="206" y="172">B: 3 × 2</text><text x="206" y="188">items × facts</text>  
<text x="362" y="172">C: 2 × 2</text><text x="362" y="188">people × facts</text>  
<text x="220" y="218">Top-left of C: 2·5 + 1·2 + 3·3 = 21</text>  
</g>  
</svg>

| Entry | Question it answers | Work | Result |
| --- | --- | --- | --- |
| $C_{11}$ | Ana's cost | $2\cdot5 + 1\cdot2 + 3\cdot3$ | 21 |
| $C_{12}$ | Ana's protein | $2\cdot4 + 1\cdot6 + 3\cdot8$ | 38 |
| $C_{21}$ | Ben's cost | $1\cdot5 + 4\cdot2 + 0\cdot3$ | 13 |
| $C_{22}$ | Ben's protein | $1\cdot4 + 4\cdot6 + 0\cdot8$ | 28 |

$$
C = AB = \begin{bmatrix} 21 & 38 \\ 13 & 28 \end{bmatrix}
$$

**Why this works.** $A$ links people to items, and $B$ links items to facts. The product links people directly to facts. The shared **items** axis gets added up, so it disappears from the answer.

#### Step 4: The inner-dimension shape rule

Write the two shapes side by side:

$$
(m \times \underbrace{n)\;(n}_{\text{must match}} \times p) \;\rightarrow\; m \times p
$$

- The **inner** numbers must be equal, because each row of $A$ must have the same number of entries as each column of $B$.
- The **outer** numbers give the shape of the answer.

In symbols, with $k$ walking along the shared axis:

$$
C_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj}
$$

Here $i$ and $j$ choose which answer you are computing. The index $k$ is summed over and disappears.

```mermaid
flowchart TD
    S["Write the shapes: A is m × n, B is r × p"] --> Q1{"Does n equal r?"}
    Q1 -- No --> F["Stop: AB does not exist"]
    Q1 -- Yes --> Q2{"Do A's columns and B's rows name the same things in the same order?"}
    Q2 -- No --> M["Shape is legal but the result is meaningless: fix the data"]
    Q2 -- Yes --> C["Compute AB: the result is m × p"]
```

#### Step 5: The same procedure in loops

In Python, a matrix can be stored as a list of rows. `A[i][k]` picks row `i`, then position `k` in that row. Python counts from 0, so the math entry $A_{11}$ is `A[0][0]`.

```python
def matmul(A, B):
    m = len(A)        # number of rows in A
    n = len(A[0])     # number of columns in A
    p = len(B[0])     # number of columns in B
    assert len(B) == n, "inner dimensions differ"

    C = []
    for i in range(m):              # pick a row of A
        row = []
        for j in range(p):          # pick a column of B
            total = 0               # fresh total for one dot product
            for k in range(n):      # walk along the shared axis
                total += A[i][k] * B[k][j]
            row.append(total)
        C.append(row)
    return C

A = [[2, 1, 3],
     [1, 4, 0]]
B = [[5, 4],
     [2, 6],
     [3, 8]]

assert matmul(A, B) == [[21, 38], [13, 28]]
print(matmul(A, B))   # [[21, 38], [13, 28]]
```

**Why `total = 0` sits inside the `j` loop:** each entry of $C$ is its own dot product. If you set it once outside, earlier answers would leak into later ones.

**Work count:** $2 \times 2 = 4$ entries, each needing 3 multiplications, for 12 in total.

### Faded Example

Rows of $A$ are two days, and columns are drinks (tea, coffee, juice). Rows of $B$ are the same drinks, and columns are (cost, spoons of sugar).

$$
A = \begin{bmatrix} 1 & 0 & 2 \\ 3 & 1 & 1 \end{bmatrix} \qquad B = \begin{bmatrix} 4 & 1 \\ 2 & 5 \\ 3 & 2 \end{bmatrix}
$$

> [!question] Fill in the missing steps
>
> 1. Shapes: $(2 \times 3)(3 \times 2) \rightarrow$ ___ × ___
> 2. $C_{11} = 1\cdot4 + 0\cdot2 + 2\cdot3 = 10$ (done for you)
> 3. $C_{12} = 1\cdot1 + 0\cdot\_\_ + 2\cdot\_\_ =$ ___
> 4. $C_{21} =$ ___
> 5. $C_{22} =$ ___
> 6. Complete the loop line: `total += A[i][__] * B[__][j]`

> [!check]- Answer & Why
>
> 1. $2 \times 2$. The outer numbers survive: days × facts.
> 2. Given.
> 3. $1\cdot1 + 0\cdot5 + 2\cdot2 = 5$. You read **down** column 2 of $B$: 1, 5, 2.
> 4. $3\cdot4 + 1\cdot2 + 1\cdot3 = 17$. This is row 2 of $A$ with column 1 of $B$.
> 5. $3\cdot1 + 1\cdot5 + 1\cdot2 = 10$.
> 6. `A[i][k] * B[k][j]`. The shared index `k` is the column in $A$ and the row in $B$.
>
> $$
> C = \begin{bmatrix} 10 & 5 \\ 17 & 10 \end{bmatrix}
> $$

### Boundary Conditions & Failure Modes

#### Misconception 1: "Matrix multiplication is element-by-element"

Take two $2 \times 2$ matrices:

$$
P = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \qquad Q = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}
$$

| Operation | Result | Top-left entry |
| --- | --- | --- |
| Multiply matching positions | $\begin{bmatrix} 0 & 2 \quad  3 & 0 \end{bmatrix}$ | $1 \cdot 0 = 0$ |
| Matrix product $PQ$ | $\begin{bmatrix} 2 & 1 \quad  4 & 3 \end{bmatrix}$ | $1\cdot0 + 2\cdot1 = 2$ |

Element-by-element multiplication is a real operation, but it is a **different** one that needs identical shapes. In this course, "matrix product" and the written form $AB$ always mean rows dotted with columns.

#### Misconception 2: "$AB$ is the same as $BA$"

Even when both exist and have the same shape, they can differ:

$$
PQ = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix} \qquad QP = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix}
$$

Order matters here, just as $f(g(x))$ and $g(f(x))$ can differ in function composition.

With the food matrices, even the shape changes. $BA$ is $(3 \times 2)(2 \times 3) \rightarrow 3 \times 3$:

$$
BA = \begin{bmatrix} 14 & 21 & 15 \\ 10 & 26 & 6 \\ 14 & 35 & 9 \end{bmatrix}
$$

#### Failure 3: Legal shape, meaningless answer

Look at the top-left 14 in $BA$. It is $5\cdot2 + 4\cdot1$, which means "bread's **cost** × Ana's breads, plus bread's **protein** × Ben's breads." That adds coins-based and grams-based quantities into a number with no sensible meaning.

The inner sizes were both 2, but one axis counted **facts** and the other counted **people**.

A quieter version: list the rows of $B$ as (milk, egg, bread) while $A$'s columns stay (bread, egg, milk). The shapes still pass, but Ana's "cost" becomes $2\cdot3 + 1\cdot2 + 3\cdot5 = 23$ instead of 21. **No error message appears.**

#### Failure 4: Shape mismatch

$(2 \times 3)(2 \times 3)$ does not exist, because a row has 3 entries and a column has only 2. These two grids could be multiplied position by position, which is why the two operations are easy to confuse.

#### Failure 5: Limits of the code

- **Removing the `assert` is risky.** If $B$ has too many rows, the loop silently ignores the extras. If it has too few, Python stops with an `IndexError`.
- **Every row must have the same length.** The function does not check this.
- **Decimals are rounded.** With floating-point numbers, compare results using a small allowed gap such as `abs(x - y) < 1e-9`, not `==`. Very large values can also overflow.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem
>
> $$
> A = \begin{bmatrix} 2 & 0 & 1 \\ 1 & 3 & 2 \end{bmatrix} \qquad B = \begin{bmatrix} 1 & 4 \\ 2 & 0 \\ 5 & 3 \end{bmatrix}
> $$
>
> 1. Before calculating, give the output shape, or write "fails", for $AB$, $BA$, $AA$ and $BB$.
> 2. Compute $AB$ by hand.
> 3. From a blank file, write `matmul(A, B)` with loops, and add an `assert` that checks your hand result.

> [!check]- Answer & Why  
> **1. Shapes**
>
| Product | Shapes | Outcome | Why |
| --- | --- | --- | --- |
| $AB$ | $(2 \times 3)(3 \times 2)$ | $2 \times 2$ | inner 3 = 3 |
| $BA$ | $(3 \times 2)(2 \times 3)$ | $3 \times 3$ | inner 2 = 2 |
| $AA$ | $(2 \times 3)(2 \times 3)$ | fails | 3 ≠ 2 |
| $BB$ | $(3 \times 2)(3 \times 2)$ | fails | 2 ≠ 3 |
>
> **2. Values**
>
> - $C_{11} = 2\cdot1 + 0\cdot2 + 1\cdot5 = 7$
> - $C_{12} = 2\cdot4 + 0\cdot0 + 1\cdot3 = 11$
> - $C_{21} = 1\cdot1 + 3\cdot2 + 2\cdot5 = 17$
> - $C_{22} = 1\cdot4 + 3\cdot0 + 2\cdot3 = 10$
>
> So the check is `assert matmul(A, B) == [[7, 11], [17, 10]]`.
>
> **3. Code checklist:** three nested loops (`i` over rows of `A`, `j` over columns of `B`, `k` over the shared axis); `total = 0` inside the `j` loop; the line `total += A[i][k] * B[k][j]`; and an inner-size check, `len(A[0]) == len(B)`.

> [!question] Transfer: a new situation  
> $S$ holds scores. Its rows are students (Kim, Lee, Mo) and its columns are **(exam, quiz)**.
>
> $$
> S = \begin{bmatrix} 80 & 60 \\ 40 & 100 \\ 92 & 76 \end{bmatrix} \qquad G = \begin{bmatrix} 0.25 \\ 0.75 \end{bmatrix}
> $$
>
> $G$ holds each test's share of the final grade. Its rows are in the order **(quiz, exam)**.
>
> 1. Is $SG$ shape-legal?
> 2. Is it correct as written? If not, fix it and compute the final grades.
> 3. Does $GS$ exist?

> [!check]- Answer & Why
>
> 1. **Yes.** $(3 \times 2)(2 \times 1) \rightarrow 3 \times 1$, one grade per student.
> 2. **No.** The columns of $S$ are (exam, quiz), but the rows of $G$ are (quiz, exam). As written, Kim gets $80\cdot0.25 + 60\cdot0.75 = 65$, which gives the exam the quiz's share. Reorder $G$ so that 0.75 comes first:
>    - Kim: $80\cdot0.75 + 60\cdot0.25 = 75$
>    - Lee: $40\cdot0.75 + 100\cdot0.25 = 55$
>    - Mo: $92\cdot0.75 + 76\cdot0.25 = 88$
> 3. **No.** $(2 \times 1)(3 \times 2)$ has inner sizes 1 and 3.
>
> The key idea is that a shape check catches wrong **sizes**, but only your labels can catch wrong **meaning** or **order**.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Two lists, one combined total | Dot product: pair, multiply, add |
| Many such totals at once | Matrix product |
| Any $AB$ | Write both shapes first |
| A legal shape | Name the shared axis on **both** sides |

**Invariants (always true)**

- $(m \times n)(n \times p) \rightarrow m \times p$
- $C_{ij}$ uses row $i$ of the left matrix and column $j$ of the right matrix.
- The shared index $k$ is summed over and disappears.

**Error traps**

- Multiplying matching positions instead of rows with columns.
- Swapping the order and expecting the same result.
- Treating "it ran" or "the shapes fit" as proof that the answer means something.

**One sentence to keep:** *Row meets column; inner sizes must match, outer sizes remain, and the shared axis must mean the same thing on both sides.*
