## Subscripts and Summation

> **Refresher (ch00.it02, Variables, Powers, and Distribution):** a variable is a placeholder for one number, a raised exponent like $x^2$ means repeated multiplication ($x \cdot x$), and distribution means $c(p+q) = cp + cq$.

### Advance Organizer

Linear algebra works with many numbers at once: lists of measurements, and grids of coefficients like the ones you used in the elimination method. Giving every number its own letter ($a, b, c, d, \dots$) stops working after about 26 numbers. This unit adds three tools that let one letter name a whole family of numbers, and that let you write "add all of these" in a single symbol.

| You already know | This unit extends it to |
| --- | --- |
| **Variable as placeholder:** $x$ stands for one number | **Indexed name:** $x_1, x_2, x_3$ are one family that holds many numbers |
| **Ordered pair:** $(3, 2)$, where order matters | **Double subscript:** $a_{32}$, where order also matters, but it means *row* 3, *column* 2 |
| **Integer powers:** $x^2$, a small number written *high*, means arithmetic | **Subscript:** $x_2$, a small number written *low*, is only a label and means no arithmetic |
| **Distributive property:** $2(p+q) = 2p + 2q$ | Pulling a common factor out of a long sum written with $\Sigma$ |

> [!question] Entry Prediction  
> (a) You record three daily temperatures and want to call all of them "$t$". How could you tell them apart in writing?  
> (b) A grid of numbers has rows (horizontal lines) and columns (vertical lines). Someone writes $a_{23}$ for one number in it. Before reading on, predict which of the two small numbers picks the row.

> [!check]- Answer & Why  
> (a) Attach a small position number below and to the right: $t_1, t_2, t_3$. The letter names the family and the small number says which member you mean.  
> (b) The **first** small number, 2, picks the **row**, and the second, 3, picks the column. If you guessed the opposite, that is common, because the ordered pair $(x, y)$ trained you to read "across first." Grids reverse that habit, and this unit returns to that clash directly in the Discriminative Contrast section.

### Chunked Structure & Dual Coding

#### Chunk 1: Indexed names

An **indexed name** is a letter plus a **subscript**, a small number written low that says *which one*. The number in the subscript is called the **index**.

| Written | Read aloud | Means |
| --- | --- | --- |
| $x_1$ | "x sub one" | the 1st member of family $x$ |
| $x_3$ | "x sub three" | the 3rd member of family $x$ |
| $x_i$ | "x sub i" | member number $i$, with $i$ not yet chosen (a placeholder for a position) |

Example: scores 72, 85, 90 become $x_1 = 72,\ x_2 = 85,\ x_3 = 90$. Here $x_2$ is just the name of 85. It is **not** $x \cdot x$.

#### Chunk 2: Row–column double subscript

A rectangular grid of numbers is called a **matrix**. This unit encloses matrices in round brackets and counts from 1 at the top-left. Each entry gets **two** subscripts:

$$
A = \begin{pmatrix} 4 & -1 & 7 \\ 0 & 3 & 5 \end{pmatrix}
$$

| Symbol | Meaning |
| --- | --- |
| $a_{ij}$ | the entry of $A$ in row $i$, column $j$ (a lowercase letter names an entry of the matching capital-letter matrix) |
| $i$ (first) | **row** number, counted **down** from the top |
| $j$ (second) | **column** number, counted **across** from the left |
| size $2 \times 3$ | 2 rows × 3 columns, in the same order as the subscripts |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 210" role="img" aria-labelledby="svgt"><title id="svgt">(svg_diagram) Locating a_23 in matrix A: row 2 first, then column 3</title><rect x="95" y="110" width="210" height="50" fill="`#3b82f6`" fill-opacity="0.15" /><rect x="235" y="60" width="70" height="100" fill="`#f59e0b`" fill-opacity="0.2" /><g fill="none" stroke="currentColor" stroke-width="1"><rect x="95" y="60" width="210" height="100" /><line x1="165" y1="60" x2="165" y2="160" /><line x1="235" y1="60" x2="235" y2="160" /><line x1="95" y1="110" x2="305" y2="110" /></g><rect x="235" y="110" width="70" height="50" fill="none" stroke="currentColor" stroke-width="3" /><g fill="currentColor" font-family="sans-serif" font-size="15" text-anchor="middle"><text x="130" y="45">j = 1</text><text x="200" y="45">j = 2</text><text x="270" y="45">j = 3</text><text x="55" y="90">i = 1</text><text x="55" y="140">i = 2</text><text x="130" y="90">4</text><text x="200" y="90">−1</text><text x="270" y="90">7</text><text x="130" y="140">0</text><text x="200" y="140">3</text><text x="270" y="140" font-weight="bold">5</text><text x="180" y="190" font-size="13">a₂₃ = 5: go DOWN to row 2, then ACROSS to column 3</text></g></svg>

**Worked Example 1: locate $a_{23}$ and $a_{12}$ in $A$.**

1. Read the first subscript of $a_{23}$, which is 2. It is the row, so count down to the second horizontal line: $0, 3, 5$. *Why: the first index always selects the row.*
2. Read the second subscript, which is 3. Count across that row to the third entry: $5$. So $a_{23} = 5$.
3. For $a_{12}$: row 1 is $4, -1, 7$, and its 2nd entry is $-1$. So $a_{12} = -1$.

#### Chunk 3: The summation sign $\Sigma$

$\Sigma$ is the Greek capital letter sigma, the Greek "S," which stands for **S**um. It is an instruction: *add up copies of a pattern.*

| Part of $\displaystyle\sum_{i=1}^{4} x_i$ | Role |
| --- | --- |
| $\Sigma$ | add up |
| $i = 1$ (below) | the index's name and its **start** value |
| $4$ (above) | the **stop** value; the index rises by 1 each time until it reaches this |
| $x_i$ (right) | the **body**, the pattern each term follows |

**Expansion recipe:** (1) list the index values, (2) substitute each one into the body, (3) join the results with $+$, (4) compute.

$$
\sum_{i=1}^{4} x_i = x_1 + x_2 + x_3 + x_4
$$

**Worked Example 2: $\displaystyle\sum_{i=1}^{4} (2i - 1)$.**

1. The index values are $1, 2, 3, 4$.
2. Substituting each one gives $(2\cdot1-1), (2\cdot2-1), (2\cdot3-1), (2\cdot4-1)$, which is $1, 3, 5, 7$. *Why: the body is a function of $i$, so each term is that rule's output for one input.*
3. Joining and computing: $1 + 3 + 5 + 7 = 16$.

**Worked Example 3: $\displaystyle\sum_{j=1}^{3} a_{2j}$ for matrix $A$.**

1. Only $j$ changes, and the row number stays at 2. *Why: the index named under $\Sigma$ is the one that moves, and every other number stays fixed.*
2. Expanding gives $a_{21} + a_{22} + a_{23}$, which is a walk **across row 2**.
3. Computing: $0 + 3 + 5 = 8$.

**Worked Example 4 (spiral to distribution): $\displaystyle\sum_{i=1}^{3} 2x_i$ with $x_1 = 1,\ x_2 = 4,\ x_3 = -2$.**

1. Expanding gives $2x_1 + 2x_2 + 2x_3 = 2 + 8 - 4 = 6$.
2. Distribution run backwards gives $2(x_1 + x_2 + x_3) = 2(1 + 4 - 2) = 6$. Both routes agree, which shows that a factor shared by every term can be pulled outside the sum.

#### Faded practice

> [!question] Faded 1: one step is left for you  
> $\displaystyle\sum_{k=1}^{3} k^2$. The index values are $1, 2, 3$, and they are substituted into the body. Write the three terms and the total.

> [!check]- Answer & Why  
> The terms are $1^2 + 2^2 + 3^2 = 1 + 4 + 9 = 14$. The exponent 2 is real arithmetic here because it is written **high**. The index $k$ supplies the number being squared.

> [!question] Faded 2: two steps are left for you  
> $\displaystyle\sum_{i=1}^{2} a_{i3}$ for matrix $A$. Which index moves, what is the expansion, and what is the total?

> [!check]- Answer & Why  
> Here $i$ (the row) moves and the column stays at 3, so the expansion is $a_{13} + a_{23} = 7 + 5 = 12$. This is a walk **down column 3**, because the moving index sits in the row position.

> [!question] Faded 3: work it unassisted  
> $\displaystyle\sum_{i=3}^{6} 2$

> [!check]- Answer & Why  
> The index values are $3, 4, 5, 6$, which gives 4 terms. The body contains no $i$, so every term is 2, and the total is $2 + 2 + 2 + 2 = 8$. The number of terms is stop − start + 1, which is $6 - 3 + 1 = 4$, not 6.

### Discriminative Contrast

| Twin A | Twin B | How to tell them apart |
| --- | --- | --- |
| $a_{23} = 5$ in $A$ | $a_{32}$ in $A$ | $a_{32}$ would need a 3rd row, and $A$ has only 2, so **$a_{32}$ does not exist in $A$**. Swapping the subscripts gives a different entry, or no entry at all. |
| Ordered pair $(3, 2)$ | Entry $a_{32}$ | The pair means 3 **across**, then 2 **up**. The entry means row 3 (counted **down**), then column 2 (counted **across**). The first number does a different job in each. |
| $x_2$ (low) | $x^2$ (high) | Low means a label with no arithmetic. High means a power, $x \cdot x$. |
| $\sum_{j} a_{2j}$ (row 2 sum $= 8$) | $\sum_{i} a_{i2}$ (column 2 sum $= -1 + 3 = 2$) | Look at which position the moving index occupies. In the first slot it walks down a column, and in the second slot it walks across a row. |
| $\sum_{i=1}^{4} i = 10$ | $\sum_{i=1}^{4} 1 = 4$ | If the body contains the index, the terms change from one to the next. If it doesn't, the same number is repeated. |

**Refuting the misconception "the first subscript names the column."** [Inference] This error probably carries over from $(x, y)$ coordinates, where the horizontal direction comes first. Test the misconception on $A$. Reading $a_{23}$ as "column 2, row 3" sends you to a third row that $A$ does not have, so it fails. The size label shows the same order: $A$ is $2 \times 3$, meaning **rows first**. The subscripts follow the same rule: **row, then column**, every time.

### Exit Check (Retrieval & Discrimination)

Use $B = \begin{pmatrix} 2 & 9 \quad  -4 & 1 \quad  6 & 0 \end{pmatrix}$ for Q1–Q3.

> [!question] Q1: Locate  
> Give $b_{21}$ and $b_{32}$. Is $b_{23}$ defined?

> [!check]- Answer & Why  
> $b_{21} = -4$ (row 2, then column 1), and $b_{32} = 0$ (row 3, then column 2). $b_{23}$ is **not** defined: $B$ is $3 \times 2$, so there is no column 3. Swapping the subscripts doesn't give the same entry back.

> [!question] Q2: Which index moves?  
> Compute $\displaystyle\sum_{i=1}^{3} b_{i1}$ and $\displaystyle\sum_{j=1}^{2} b_{3j}$.

> [!check]- Answer & Why  
> In the first sum, $i$ sits in the row slot, so the walk goes down column 1: $2 + (-4) + 6 = 4$. In the second sum, $j$ sits in the column slot, so the walk goes across row 3: $6 + 0 = 6$.

> [!question] Q3: Diagnose the error  
> A student says: "In matrix $A$, $a_{31} = 7$, because 7 is in column 3, row 1." What is wrong?

> [!check]- Answer & Why  
> The student read the first subscript as the column. The number 7 sits at row 1, column 3, so it is $a_{13}$. $a_{31}$ would need a 3rd row, and $A$ has only 2, so $a_{31}$ does not exist.

> [!question] Q4: Expand and count  
> Expand $\displaystyle\sum_{k=2}^{5} k$. How many terms are there?

> [!check]- Answer & Why  
> The sum is $2 + 3 + 4 + 5 = 14$. It has $5 - 2 + 1 = 4$ terms. The start value is 2, so 1 is not included.

> [!question] Q5: Subscript versus power  
> Let $x_1 = 3,\ x_2 = -2,\ x_3 = 5$. Compute $\displaystyle\sum_{i=1}^{3} x_i^2$.

> [!check]- Answer & Why  
> The sum is $3^2 + (-2)^2 + 5^2 = 9 + 4 + 25 = 38$. The low subscript chooses **which** number, and the high exponent **squares** it. $(-2)^2 = 4$ because the sign is inside the bracket that gets squared.

> [!question] Q6: Constant body  
> Compute $\displaystyle\sum_{i=1}^{5} 4$.

> [!check]- Answer & Why  
> The sum has 5 terms and each one is 4, because the body has no $i$ in it. The total is $5 \times 4 = 20$.

> [!question] Q7: Produce a Σ  
> Write $3 + 6 + 9 + 12$ using $\Sigma$.

> [!check]- Answer & Why  
> $\displaystyle\sum_{k=1}^{4} 3k$. Each term is 3 times its position, so the body is $3k$, with $k$ running from 1 to 4. Any index letter works, so $\sum_{i=1}^{4} 3i$ is the same instruction.

### Retention Anchors

- **Low = label, high = power:** $x_2$ is a name, and $x^2$ means $x \cdot x$.
- **$a_{ij}$ means row, then column:** count **down** to the row, then **across** to the column.
- **Size order equals subscript order:** $m \times n$ means $m$ rows and $n$ columns.
- **Clash to remember:** $(x, y)$ goes across first, but $a_{ij}$ goes down first.
- **$a_{23} \neq a_{32}$:** swapping the subscripts changes the entry, or points outside the grid.
- **Reading a $\Sigma$:** start (below) → stop (above) → body (right), then substitute each value and add.
- **Number of terms** = stop − start + 1.
- **No index in the body:** $\sum_{i=1}^{n} c = n \cdot c$.
- **The moving index's slot sets the direction:** $\sum_j a_{2j}$ walks across row 2, and $\sum_i a_{i2}$ walks down column 2.
- **A shared factor can be pulled out of a sum:** $\sum 2x_i = 2\sum x_i$ (distribution, run backwards).

*Up next (ch00.it11, From Examples to Derivations):* worked examples like the ones in this unit become the starting point for deriving results step by step.
