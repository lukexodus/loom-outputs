## Recursion trees and the three regimes

### Advance Organizer

In the last unit you solved recurrences by **unrolling**: substitute the formula into itself, spot the pattern, stop when the base case is reached. Unrolling works, but for recurrences that call themselves more than once, the algebra gets messy.

A **recursion tree** is the same unrolling drawn as a picture. Each recursive call is a box (a *node*). Each node's children are the calls it makes. Each node is labelled with its *local work*, the cost of that call excluding its recursive calls. Total cost is the sum of every label, which you can add up one row (level) at a time.

This unit answers one question: **in which row does the cost pile up?** The answer decides how big $T(n)$ is, and you can find it before doing any heavy algebra.

Throughout, we assume $n$ is a power of $b$ so every split is exact, and the base case is $T(1) = 1$. These are the defensible defaults for reading the tree.

> [!question] Entry Prediction  
> Consider $T(n) = 2T(n/2) + n^2$ with $n = 16$. The top call does $16^2 = 256$ units of local work and makes two calls on size 8. Before computing anything: as you go down the tree row by row, do you expect the total work in each row to **stay the same, shrink, or grow**? Commit to a guess.
>
> > [!check]- Answer & Why  
> > It shrinks. Going down one row doubles the number of nodes, but each node's input halves, and the local work is the *square* of the input, so each node's work drops to a quarter. Doubling the nodes while quartering the work per node cuts the row's cost in half. The rows cost 256, 128, 64, 32, 16. If you guessed "same", you were treating the work per node as fixed, which is exactly the misconception we refute below.

### Intuition to Formalism (Concreteness Fading)

**Concrete: one tree, built by hand.** Take $T(n) = 2T(n/2) + n^2$ with $n = 16$. Each call splits its input in half, so the sizes go 16, 8, 4, 2, 1, which is 5 rows (rows numbered $0$ to $4$).

| Row $i$ | Nodes in row | Size of each node | Work per node | Row cost |
| --- | --- | --- | --- | --- |
| 0 | 1 | 16 | $16^2 = 256$ | 256 |
| 1 | 2 | 8 | $8^2 = 64$ | 128 |
| 2 | 4 | 4 | $4^2 = 16$ | 64 |
| 3 | 8 | 2 | $2^2 = 4$ | 32 |
| 4 | 16 | 1 | $1^2 = 1$ | 16 |

Total: $256 + 128 + 64 + 32 + 16 = 496$.

**Representational: the same shape, small.** Here is the tree for $n = 4$. Every box shows the size of its input and its local work.

```mermaid
graph TD
  R["Row 0: size 4, work 16"] --> A1["Row 1: size 2, work 4"]
  R --> A2["Row 1: size 2, work 4"]
  A1 --> B1["Row 2: size 1, work 1"]
  A1 --> B2["Row 2: size 1, work 1"]
  A2 --> B3["Row 2: size 1, work 1"]
  A2 --> B4["Row 2: size 1, work 1"]
```

The row costs are $16$, $4 + 4 = 8$, and $1 + 1 + 1 + 1 = 4$. The tree has three rows, and cost per row shrinks as you descend.

**Abstract: the general rule.** Now do the same bookkeeping for $T(n) = a\,T(n/b) + n^d$, where $a$ is the number of recursive calls per node, $b$ is the factor by which the input shrinks, and $n^d$ is the local work (a power of the input size).

- **Nodes in row $i$:** each node has $a$ children, so row $i$ has $a^i$ nodes.
- **Size of each node in row $i$:** the input has been divided by $b$ a total of $i$ times, giving $n/b^i$.
- **Work per node in row $i$:** $(n/b^i)^d = n^d / b^{id}$.
- **Cost of row $i$:** multiply the two.

$$
\text{row } i \text{ costs } a^i \cdot \frac{n^d}{b^{id}} = n^d \left(\frac{a}{b^d}\right)^i
$$

Call the fraction $r = a/b^d$. It is **the factor by which each row's cost is multiplied to get the next row's cost**. The rows form a geometric series with first term $n^d$ and ratio $r$.

The tree stops when the size reaches 1: $n/b^L = 1$ gives depth $L = \log_b n$, so there are $L + 1$ rows. Total cost is the sum of the row costs:

$$
T(n) = \sum_{i=0}^{L} n^d\, r^i
$$

For the tree above, $a = 2$, $b = 2$, $d = 2$, so $r = 2/4 = 1/2$. Check: $256 \cdot (1/2)^1 = 128$ ✓.

### Worked Example: reading the tree for $T(n) = 4T(n/2) + n$

Every step has a reason; follow the reasons, not just the arithmetic.

1. **Identify the pieces.** Here $a = 4$, $b = 2$, $d = 1$.
2. **Count nodes per row.** Each call makes 4 calls, so row $i$ has $4^i$ nodes (1, 4, 16, 64, ...).
3. **Find the work per node.** Row $i$ inputs have size $n/2^i$ and the local work is the input size itself, so each node does $n/2^i$ work.
4. **Multiply for the row cost.** $4^i \cdot n/2^i = n \cdot 2^i$. Check against the formula: $r = 4/2^1 = 2$, so $n \cdot 2^i$ ✓. The rows cost $n, 2n, 4n, 8n, \dots$. They **grow** as you go down: nodes multiply by 4 but work per node only halves.
5. **Find the depth.** The size hits 1 when $n/2^L = 1$, so $L = \log_2 n$.
6. **Sum the rows.** $T(n) = n(1 + 2 + 4 + \dots + 2^L) = n(2^{L+1} - 1)$. Since $2^L = n$, this is $n(2n - 1) = 2n^2 - n$.

With $n = 16$ that is $512 - 16 = 496$, matching the table you could build row by row. The last row alone costs $n \cdot 2^L = n^2$, which is already more than half the total. This is the "ratio above 1: the last term controls" fact from geometric series.

### Faded Example 1: your turn for $T(n) = 8T(n/2) + n^2$

> [!question] Fill in each blank. (a) Nodes in row $i$. (b) Work per node in row $i$. (c) Row cost and the factor $r$. (d) Which row dominates?
>
> > [!check]- Answer & Why  
> > (a) $8^i$, since each call makes 8 calls. (b) The input is $n/2^i$ and local work is its square, so $n^2/4^i$. (c) $8^i \cdot n^2/4^i = n^2 \cdot 2^i$, so $r = 8/4 = 2$: row costs double each level. (d) Costs grow, so the **last row** dominates. It has $L = \log_2 n$ as depth, and the row cost there is $n^2 \cdot 2^L = n^2 \cdot n = n^3$. The whole sum is $n^2(2^{L+1} - 1) = 2n^3 - n^2$, less than twice the last row. The last row dominates because the node count (8 per call) outruns the shrinkage of work per node (a quarter per level).

### First-Principles Mechanism & Misconceptions

**Why the tree dominates in one place.** Each row's cost is the previous row's cost times the same factor $r$. A sequence that multiplies by the same factor every step is a geometric series, and you already know which term wins:

- If each row costs *less* than the one above it ($r$ below 1), the series is controlled by its first term, so the **top row** dominates. Call this **root-dominated**.
- If every row costs the *same* ($r$ equal to 1), nothing dominates. Cost is (row cost) × (number of rows), so this is **balanced**.
- If each row costs *more* than the one above it ($r$ above 1), the series is controlled by its last term, so the **bottom row** (the leaves) dominates. Call this **leaf-dominated**.

Later units will turn this into a rule you can apply without drawing anything. Here we only read it from the tree.

**Misconception 1: "Work per row is the same in every recursion tree."**

*Predict:* For $T(n) = 2T(n/2) + n^2$, someone says "each row does $n^2$ work, there are $\log_2 n$ rows, so $T(n) \approx n^2 \log_2 n$." What does the $n = 16$ table say?

*Refute:* Row 1 costs 128, not 256; row 4 costs 16. The claim assumes work per node stays $n^2$ at every depth, but nodes deeper down have smaller inputs, so their local work is smaller. The estimate $16^2 \cdot 4 = 1024$ is also more than double the true total of 496.

*Repair:* Row cost is nodes times work per node, and **both change with depth**. Equal row costs are one special case (here, when $a$ calls of size $n/b$ exactly cancel the shrinkage), not the default.

**Misconception 2: "The number of leaves equals $n$."**

*Predict:* How many leaves does the tree for $T(n) = 4T(n/2) + n$ have at $n = 16$?

*Refute:* Row 4 has $4^4 = 256$ nodes, and these are the leaves. That is $n^2$, not $n$. For $T(n) = T(n/2) + n$ the tree is a single chain with $1$ leaf, also not $n$. The count is $a^L$ with $L = \log_2 n$ here: for $a = 4$, $4^L = (2^L)^2 = n^2$.

*Repair:* The leaf count depends on how many calls each node makes, not on $n$ alone. It equals $n$ only when each call splits into two halves ($a = 2$, $b = 2$), because then $2^L = n$. That is a coincidence of this particular shape.

### Contrasting Cases

All trees use $b = 2$, $n = 16$, and $T(1) = 1$.

| Recurrence | Row costs (row 0 to row 4) | Pattern | Dominant row | Leaves |
| --- | --- | --- | --- | --- |
| $2T(n/2) + n^2$ | 256, 128, 64, 32, 16 | shrinks, $r = 1/2$ | top (root-dominated) | 16 |
| $4T(n/2) + n^2$ | 256, 256, 256, 256, 256 | constant, $r = 1$ | none (balanced) | 256 |
| $4T(n/2) + n$ | 16, 32, 64, 128, 256 | grows, $r = 2$ | bottom (leaf-dominated) | 256 |
| $2T(n/2) + 1$ | 1, 2, 4, 8, 16 | grows, $r = 2$ | bottom (leaf-dominated) | 16 |

For the balanced case, the total is $n^2 \cdot (\log_2 n + 1) = 256 \cdot 5 = 1280$, the number of rows times the common row cost.

**Non-example (a tree built wrongly).** Someone draws $T(n) = 2T(n/2) + n^2$ but writes $n^2$ in every node, forgetting that the input has shrunk. Row $i$ then costs $2^i \cdot 256$, which *grows*, and they conclude "leaf-dominated". The claim flips because the work-per-node entry was copied rather than recomputed from the node's own size. Each node's label must use its own input size, $n/b^i$, not the original $n$.

Notice also that rows 2 and 3 above share a total (496 for both $2T(n/2) + n^2$ and $4T(n/2) + n$) while having opposite shapes. Matching totals say nothing about the regime; the shape of the row costs does.

### Faded Example 2: your turn for $T(n) = 3T(n/3) + n^2$

> [!question] Using $n = 27$ and $T(1) = 1$: (a) Fill in the row costs for rows 0 through 3 (sizes 27, 9, 3, 1). (b) Which regime is this, and how much of the total do you expect the top row to account for?
>
> > [!check]- Answer & Why  
> > (a) Row 0: $1 \cdot 27^2 = 729$. Row 1: $3 \cdot 9^2 = 243$. Row 2: $9 \cdot 3^2 = 81$. Row 3: $27 \cdot 1^2 = 27$. Each row costs a third of the one above it, so $r = a/b^d = 3/9 = 1/3$. (b) Root-dominated: costs shrink geometrically, so the first term controls. The total is $729 + 243 + 81 + 27 = 1080$, and the top row is about two thirds of it. In general the sum is less than the first term times $1/(1 - 1/3) = 3/2$.

### Exit Check (Unassisted Production)

> [!question] **Mechanism recall.** For $T(n) = a\,T(n/b) + n^d$, state without notes: how many nodes are in row $i$, what is the work per node there, and what is the cost of the row?
>
> > [!check]- Answer & Why  
> > Nodes: $a^i$ (each node has $a$ children). Work per node: $(n/b^i)^d$ (the input has been divided by $b$, $i$ times). Row cost: $a^i (n/b^i)^d = n^d (a/b^d)^i$. Each row cost is the previous one times $r = a/b^d$, which is why the sum is a geometric series.

> [!question] **Discrimination.** Without summing anything, classify each as root-dominated, balanced, or leaf-dominated by computing the factor $r$ by which row cost changes: (i) $T(n) = 2T(n/2) + n$, (ii) $T(n) = 8T(n/2) + n^3$, (iii) $T(n) = 4T(n/2) + n^3$.
>
> > [!check]- Answer & Why  
> > (i) $r = 2/2 = 1$: row costs are all $n$, so balanced. (ii) $r = 8/8 = 1$: row costs are all $n^3$, so balanced. (iii) $r = 4/8 = 1/2$: costs halve each row, so root-dominated. The shortcut is to compute how the row cost changes from one row to the next and see whether it shrinks, stays, or grows; no full table needed.

> [!question] **Novel transfer.** Draw (mentally or on paper) the tree for $T(n) = 9T(n/3) + n$ with $n = 9$ and $T(1) = 1$. Give the row costs, the number of leaves, and the regime. Then say whether "leaves $= n$" holds.
>
> > [!check]- Answer & Why  
> > Sizes are 9, 3, 1, so rows 0, 1, 2. Row 0: $1 \cdot 9 = 9$. Row 1: $9$ nodes of size 3, work 3 each, so $27$. Row 2: $81$ nodes of size 1, work 1 each, so $81$. Row costs 9, 27, 81 grow by a factor of 3 ($r = 9/3 = 3$), so leaf-dominated, total $117$. There are $81$ leaves, but $n = 9$, so "leaves $= n$" fails. Here the leaves are $n^2$, because each of the two levels of splitting multiplied the node count by 9.

> [!question] **Spiral link (unrolling and geometric series).** In the unit on unrolling you wrote $T(n) = T(n/2) + n$ as $n + n/2 + n/4 + \dots$. Which part of the recursion tree does each term correspond to, and which geometric-series fact tells you which term dominates?
>
> > [!check]- Answer & Why  
> > Each unrolling step is one row of the tree. Here $a = 1$, so each row has a single node, and the row costs are $n, n/2, n/4, \dots$ with $r = 1/2$. With ratio below 1, the first term (the top row) controls the sum, so the total stays within a constant factor of $n$ (it is less than $2n$). The tree and the unrolled expansion are the same computation; the tree just shows *why* each term has the size it has.

### Retention Anchors

- **Primitives:** a recursion tree has one node per call, labelled with its local work. Row $i$ has $a^i$ nodes, each of size $n/b^i$.
- **Row cost:** $n^d (a/b^d)^i$, the first row's cost times $r = a/b^d$ per step down. Depth is $L = \log_b n$, so there are $L + 1$ rows.
- **Causal edge:** more calls per node raises the node count; smaller inputs lower the work per node. Which effect wins sets whether row costs shrink, stay level, or grow.
- **Three regimes:** shrinking rows mean the top dominates; equal rows mean cost is row cost times number of rows; growing rows mean the leaves dominate.
- **Refuted:** work per row is *not* the same in every tree. The number of leaves is *not* $n$ in general; it is $a^L$, which equals $n$ only when $a = b = 2$.
- **Habit:** always recompute each node's work from *its own* input size, never copy the top label down.
